# 多平台网关机制深度分析：Hermes Agent Gateway

> 源码级分析 — 从20+消息平台统一接入到会话管理的完整解构

---

## 目录

1. [项目概览](#1-项目概览)
   - 1.1 [基本信息表](#11-基本信息表)
   - 1.2 [代码规模](#12-代码规模)
   - 1.3 [设计哲学](#13-设计哲学)
2. [平台枚举与配置](#2-平台枚举与配置)
   - 2.1 [Platform 枚举 — 20个平台](#21-platform-枚举--20个平台)
   - 2.2 [GatewayConfig 核心结构](#22-gatewayconfig-核心结构)
   - 2.3 [配置加载优先级](#23-配置加载优先级)
   - 2.4 [平台连接判定逻辑](#24-平台连接判定逻辑)
3. [适配器架构](#3-适配器架构)
   - 3.1 [BasePlatformAdapter 抽象基类](#31-baseplatformadapter-抽象基类)
   - 3.2 [MessageEvent 数据类](#32-messageevent-数据类)
   - 3.3 [20个平台适配器列表](#33-20个平台适配器列表)
   - 3.4 [_create_adapter() 工厂方法](#34-_create_adapter-工厂方法)
4. [GatewayRunner 核心类](#4-gatewayrunner-核心类)
   - 4.1 [初始化与核心状态](#41-初始化与核心状态)
   - 4.2 [Agent LRU 缓存](#42-agent-lru-缓存)
   - 4.3 [启动流程 start()](#43-启动流程-start)
   - 4.4 [适配器连接循环](#44-适配器连接循环)
   - 4.5 [失败重连机制](#45-失败重连机制)
5. [会话管理系统](#5-会话管理系统)
   - 5.1 [SessionSource 数据类](#51-sessionsource-数据类)
   - 5.2 [build_session_key() — 会话键生成](#52-build_session_key--会话键生成)
   - 5.3 [SessionStore 双存储架构](#53-sessionstore-双存储架构)
   - 5.4 [双写机制 append_to_transcript()](#54-双写机制-append_to_transcript)
   - 5.5 [原子写入](#55-原子写入)
   - 5.6 [SessionEntry 数据类](#56-sessionentry-数据类)
   - 5.7 [会话重置策略 SessionResetPolicy](#57-会话重置策略-sessionresetpolicy)
6. [PII 隐私保护](#6-pii-隐私保护)
   - 6.1 [确定性哈希函数](#61-确定性哈希函数)
   - 6.2 [_PII_SAFE_PLATFORMS 白名单](#62-_pii_safe_platforms-白名单)
   - 6.3 [build_session_context_prompt() — 路由用原始值，LLM提示用哈希值](#63-build_session_context_prompt--路由用原始值llm提示用哈希值)
7. [关键设计模式总结](#7-关键设计模式总结)
8. [对3个Harness的启示](#8-对3个harness的启示)
9. [附录：关键源码文件索引](#9-附录关键源码文件索引)

---

## 1. 项目概览

### 1.1 基本信息表

| 维度 | Hermes Agent Gateway | Claude Code |
|------|---------------------|-------------|
| **语言** | Python 3 | TypeScript (Bun) |
| **核心文件** | `gateway/run.py` (11,075行), `gateway/session.py` (~1,275行), `gateway/config.py` (~500行) | 无对应模块（仅 CLI 入口） |
| **支持平台数** | **20+** 消息平台 | **0**（仅 CLI 终端） |
| **设计模式** | 适配器模式 + 工厂模式 + 双写存储 + LRU缓存 + PII脱敏 | 无网关层 |
| **会话存储** | SQLite + JSONL 双存储 | 文件系统（JSONL） |
| **Agent 缓存** | LRU 128实例，空闲1h淘汰 | 无缓存（单实例） |
| **PII 保护** | 确定性哈希脱敏 + 白名单豁免 | 无 |

### 1.2 代码规模

```
Hermes Agent Gateway 核心文件
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  gateway/run.py           11,075 行  ████████████████████│
│  gateway/session.py        1,275 行  ██                  │
│  gateway/config.py           ~500 行  █                   │
│  gateway/platforms/base.py   ~900 行  █                   │
│  gateway/platforms/*.py   ~8,000 行  ████████████        │
│  ─────────────────────────────────────────────────────── │
│  合计                   ~22,750 行                       │
│                                                          │
│  Claude Code: 无对应模块（0行）                           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 1.3 设计哲学

```
Hermes Agent Gateway 设计哲学
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  适配器模式 (Adapter Pattern)                           │  │
│  │  每个平台一个适配器，统一 MessageEvent 接口              │  │
│  │  20+ 平台 → 1 套 Agent 逻辑                            │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  双写存储 (Dual-Write Storage)                          │  │
│  │  SQLite（结构化查询）+ JSONL（审计日志）                │  │
│  │  原子写入保证数据一致性                                 │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  PII 脱敏 (Privacy by Design)                           │  │
│  │  确定性哈希 → LLM 看不到真实用户ID                      │  │
│  │  白名单豁免 → 端到端加密平台保留原始值                  │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  LRU 缓存 + 失败重连                                    │  │
│  │  128 Agent 实例缓存，空闲1h淘汰                         │  │
│  │  连接失败自动入队，指数退避重试                          │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**与 Claude Code 的根本差异**：Claude Code 是一个"单入口"编程工具，所有交互通过 CLI 终端完成，因此完全没有网关层。Hermes Agent 的网关是其最大的差异化优势——一套 Agent 逻辑同时服务 20+ 消息平台。

---

## 2. 平台枚举与配置

### 2.1 Platform 枚举 — 20个平台

**文件**: `gateway/config.py` 第48-69行

```python
class Platform(str, Enum):
    """支持的消息平台枚举。"""

    TELEGRAM = "telegram"
    DISCORD = "discord"
    SLACK = "slack"
    WHATSAPP = "whatsapp"
    SIGNAL = "signal"
    MATRIX = "matrix"
    IRC = "irc"
    EMAIL = "email"
    WEB = "web"
    SMS = "sms"
    FEISHU = "feishu"              # 飞书
    WECOM = "wecom"                # 企业微信
    BLUEBUBBLES = "bluebubbles"    # iMessage 桥接
    TEAMS = "teams"                # Microsoft Teams
    TWITTER = "twitter"            # X/Twitter
    REDDIT = "reddit"
    MASTODON = "mastodon"
    LINE = "line"
    VIBER = "viber"
    THREADS = "threads"            # Meta Threads
    CUSTOM = "custom"              # 自定义平台
```

**设计要点**：

| 要点 | 说明 |
|------|------|
| **继承 `str, Enum`** | 可直接序列化为字符串，同时享受枚举的类型安全 |
| **20 个成员** | 覆盖主流即时通讯、社交平台、企业协作工具 |
| **CUSTOM 兜底** | 支持用户自定义平台扩展 |
| **中文平台** | 飞书（Feishu）、企业微信（WeCom）— 反映项目国际化视野 |

### 2.2 GatewayConfig 核心结构

**文件**: `gateway/config.py` 第222-266行

```python
@dataclass
class GatewayConfig:
    """网关全局配置。"""

    # ── 平台连接配置 ──
    enabled_platforms: list[Platform] = field(default_factory=list)
    platform_tokens: dict[str, str] = field(default_factory=dict)
    platform_extra: dict[str, dict] = field(default_factory=dict)

    # ── Agent 配置 ──
    agent_model: str = "claude-sonnet-4-5"
    agent_toolset: str = "full"
    agent_system_prompt: str = ""

    # ── 会话配置 ──
    session_reset_policy: str = "idle"     # idle / daily / both / none
    session_idle_timeout_secs: int = 3600  # 1小时
    session_daily_reset_hour: int = 4      # 凌晨4点重置

    # ── 缓存配置 ──
    agent_cache_max_size: int = 128
    agent_cache_idle_ttl_secs: int = 3600

    # ── 安全配置 ──
    admin_user_ids: set[str] = field(default_factory=set)
    allowed_chat_ids: set[str] = field(default_factory=set)
    blocked_user_ids: set[str] = field(default_factory=set)

    # ── PII 配置 ──
    pii_hash_salt: str = ""
    pii_safe_platforms: list[Platform] = field(default_factory=list)
```

**配置结构设计**：

```
GatewayConfig
├── 平台连接层
│   ├── enabled_platforms    — 显式启用的平台列表
│   ├── platform_tokens      — 平台 API Token/密钥
│   └── platform_extra       — 平台特定额外配置
├── Agent 层
│   ├── agent_model          — 默认 LLM 模型
│   ├── agent_toolset        — 工具集名称
│   └── agent_system_prompt  — 系统提示覆盖
├── 会话层
│   ├── session_reset_policy — 重置策略 (idle/daily/both/none)
│   ├── session_idle_timeout — 空闲超时
│   └── session_daily_reset  — 每日重置时刻
├── 缓存层
│   ├── agent_cache_max_size — 最大缓存实例数
│   └── agent_cache_idle_ttl — 空闲淘汰时间
├── 安全层
│   ├── admin_user_ids       — 管理员白名单
│   ├── allowed_chat_ids     — 允许的聊天ID
│   └── blocked_user_ids     — 黑名单
└── PII 层
    ├── pii_hash_salt        — 哈希盐值
    └── pii_safe_platforms   — 豁免脱敏的平台
```

### 2.3 配置加载优先级

**文件**: `gateway/run.py` 第107-231行

```
配置加载优先级（高 → 低）

┌──────────────────────────────────────────────────────┐
│  ① 环境变量 (HERMES_*)                               │  最高优先级
│     HERMES_TELEGRAM_BOT_TOKEN                        │  │
│     HERMES_DISCORD_BOT_TOKEN                         │  │
│     HERMES_ENABLED_PLATFORMS=telegram,discord         │  │
│     HERMES_AGENT_MODEL=claude-opus-4                 │  │
├──────────────────────────────────────────────────────┤
│  ② config.yaml                                       │
│     gateway:                                         │
│       enabled_platforms: [telegram, discord]         │
│       platform_tokens:                               │
│         telegram: "bot_token_xxx"                    │
│         discord: "bot_token_yyy"                     │
├──────────────────────────────────────────────────────┤
│  ③ gateway.json                                      │
│     {                                                │
│       "enabled_platforms": ["telegram"],             │
│       "platform_tokens": { "telegram": "xxx" }       │
│     }                                                │
├──────────────────────────────────────────────────────┤
│  ④ 默认值                                            │  最低优先级
│     enabled_platforms: []                            │
│     agent_model: "claude-sonnet-4-5"                 │
│     agent_cache_max_size: 128                        │
└──────────────────────────────────────────────────────┘
```

**环境变量桥接逻辑**（`gateway/run.py` 第107-231行）：

```python
def _bridge_env_to_config(config: GatewayConfig) -> GatewayConfig:
    """将环境变量桥接到 GatewayConfig，环境变量优先级最高。"""

    # 环境变量 → enabled_platforms
    env_platforms = os.environ.get("HERMES_ENABLED_PLATFORMS")
    if env_platforms:
        config.enabled_platforms = [
            Platform(p.strip()) for p in env_platforms.split(",")
        ]

    # 环境变量 → 各平台 Token
    for platform in Platform:
        env_key = f"HERMES_{platform.name}_BOT_TOKEN"
        env_val = os.environ.get(env_key)
        if env_val:
            config.platform_tokens[platform.value] = env_val

    # 环境变量 → Agent 配置
    if os.environ.get("HERMES_AGENT_MODEL"):
        config.agent_model = os.environ["HERMES_AGENT_MODEL"]
    if os.environ.get("HERMES_AGENT_TOOLSET"):
        config.agent_toolset = os.environ["HERMES_AGENT_TOOLSET"]

    return config
```

### 2.4 平台连接判定逻辑

**文件**: `gateway/config.py` 第268-325行

一个平台是否"已连接"取决于多个条件，按优先级分为四类：

```
平台连接判定逻辑

┌──────────────────────────────────────────────────────────────┐
│  判定顺序                                                    │
│                                                              │
│  1. Token 类平台（必须有 API Token）                          │
│     ├── Telegram: HERMES_TELEGRAM_BOT_TOKEN 非空             │
│     ├── Discord:  HERMES_DISCORD_BOT_TOKEN 非空              │
│     ├── Slack:    HERMES_SLACK_BOT_TOKEN 非空                │
│     ├── WhatsApp: HERMES_WHATSAPP_TOKEN 非空                 │
│     └── ... 其他需要 Token 的平台                             │
│                                                              │
│  2. Enabled-only 类平台（仅需在 enabled_platforms 中声明）     │
│     ├── Web:     config.yaml 中 enabled_platforms 包含 web   │
│     ├── CLI:     始终可用                                    │
│     └── Custom:  需要额外配置                                │
│                                                              │
│  3. Extra 配置类平台（需要额外配置项）                        │
│     ├── Email:    需要 SMTP/IMAP 配置                        │
│     ├── IRC:      需要 server/nick/channel                   │
│     └── Matrix:   需要 homeserver/username/access_token      │
│                                                              │
│  4. 环境变量类平台（通过特殊环境变量启用）                     │
│     ├── Feishu:   HERMES_FEISHU_APP_ID + APP_SECRET          │
│     ├── WeCom:    HERMES_WECOM_CORP_ID + SECRET              │
│     └── Teams:    HERMES_TEAMS_APP_ID + TENANT_ID            │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

```python
# gateway/config.py 第268-325行
def get_connected_platforms(config: GatewayConfig) -> list[Platform]:
    """返回当前配置下实际已连接的平台列表。"""

    connected = []

    for platform in config.enabled_platforms:
        # 1. 检查 Token 类平台
        if platform.value in config.platform_tokens:
            connected.append(platform)
            continue

        # 2. 检查 Enabled-only 类平台
        if platform in _ENABLED_ONLY_PLATFORMS:
            connected.append(platform)
            continue

        # 3. 检查 Extra 配置类平台
        if platform.value in config.platform_extra:
            extra = config.platform_extra[platform.value]
            if _validate_extra_config(platform, extra):
                connected.append(platform)
                continue

        # 4. 检查环境变量类平台
        if _check_env_platform(platform):
            connected.append(platform)
            continue

        # 未通过任何检查 → 跳过（不报错，仅记录警告）
        logger.warning(f"Platform {platform.value} enabled but not configured, skipping")

    return connected
```

---

## 3. 适配器架构

### 3.1 BasePlatformAdapter 抽象基类

**文件**: `gateway/platforms/base.py` 第879行起

```python
class BasePlatformAdapter(ABC):
    """平台适配器抽象基类。

    所有平台适配器必须继承此类并实现其抽象方法。
    适配器负责：
    1. 与平台 API 建立连接
    2. 将平台消息转换为统一的 MessageEvent
    3. 将 Agent 响应发送回平台
    """

    def __init__(self, platform: Platform, config: dict):
        self.platform = platform
        self.config = config
        self._connected = False
        self._message_handler: Optional[Callable[[MessageEvent], Awaitable[None]]] = None

    # ── 生命周期方法 ──

    @abstractmethod
    async def connect(self) -> None:
        """建立与平台的连接。"""
        ...

    @abstractmethod
    async def disconnect(self) -> None:
        """断开与平台的连接。"""
        ...

    @abstractmethod
    async def listen(self) -> None:
        """开始监听平台消息（阻塞）。"""
        ...

    # ── 消息发送方法 ──

    @abstractmethod
    async def send_message(self, chat_id: str, text: str, **kwargs) -> None:
        """发送文本消息到指定聊天。"""
        ...

    @abstractmethod
    async def send_file(self, chat_id: str, file_path: str, **kwargs) -> None:
        """发送文件到指定聊天。"""
        ...

    # ── 消息处理注册 ──

    def on_message(self, handler: Callable[[MessageEvent], Awaitable[None]]) -> None:
        """注册消息处理回调。"""
        self._message_handler = handler

    # ── 能力查询 ──

    @property
    def supports_media(self) -> bool:
        """是否支持媒体消息。"""
        return False

    @property
    def supports_threads(self) -> bool:
        """是否支持话题/线程。"""
        return False

    @property
    def supports_reactions(self) -> bool:
        """是否支持消息反应。"""
        return False

    @property
    def is_connected(self) -> bool:
        """当前连接状态。"""
        return self._connected
```

**适配器接口设计原则**：

```
BasePlatformAdapter 接口设计
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  生命周期                                                     │
│  ├── connect()      — 建立连接（WebSocket/轮询/Webhook）     │
│  ├── disconnect()   — 优雅断开                               │
│  └── listen()       — 阻塞监听消息流                         │
│                                                              │
│  消息发送                                                     │
│  ├── send_message() — 文本消息                               │
│  ├── send_file()    — 文件/图片/视频                         │
│  └── send_typing()  — 输入中指示器（可选）                   │
│                                                              │
│  能力声明                                                     │
│  ├── supports_media    — 媒体消息                            │
│  ├── supports_threads  — 话题/线程                           │
│  └── supports_reactions — 消息反应                           │
│                                                              │
│  回调注册                                                     │
│  └── on_message()     — 注册消息处理函数                     │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 MessageEvent 数据类

**文件**: `gateway/platforms/base.py` 第682行

```python
@dataclass
class MessageEvent:
    """跨平台统一消息事件。

    所有平台适配器将平台原生消息转换为此格式，
    实现平台无关的消息处理。
    """

    # ── 来源信息 ──
    platform: Platform              # 来源平台
    chat_id: str                    # 聊天/频道 ID
    chat_type: str                  # "dm" | "group" | "channel" | "thread"
    user_id: str                    # 发送者 ID（原始值）
    sender_name: str                # 发送者显示名
    thread_id: Optional[str]        # 话题/线程 ID（如有）

    # ── 消息内容 ──
    text: str                       # 消息文本
    message_id: str                 # 平台消息 ID（用于回复/编辑）
    reply_to: Optional[str]         # 回复的消息 ID
    timestamp: float                # Unix 时间戳

    # ── 附件 ──
    attachments: list[Attachment]   # 附件列表（图片/文件/音频）

    # ── 元数据 ──
    is_edited: bool = False         # 是否为编辑消息
    is_bot: bool = False            # 是否来自 Bot
    metadata: dict = field(default_factory=dict)  # 平台特定元数据
```

**消息转换流程**：

```
平台原生消息                    MessageEvent（统一格式）
┌──────────────┐              ┌──────────────────────┐
│ Telegram      │              │                      │
│ Update.message│──┐           │ platform: TELEGRAM   │
│ .chat.id      │  │           │ chat_id: "12345"     │
│ .from.id      │  ├── 适配 ──→│ user_id: "67890"     │
│ .text         │  │           │ text: "Hello"        │
│ .photo        │──┘           │ attachments: [...]   │
└──────────────┘              └──────────────────────┘

┌──────────────┐              ┌──────────────────────┐
│ Discord       │              │                      │
│ Message       │──┐           │ platform: DISCORD    │
│ .channelId    │  │           │ chat_id: "111"       │
│ .author.id    │  ├── 适配 ──→│ user_id: "222"       │
│ .content      │  │           │ text: "Hello"        │
│ .attachments  │──┘           │ attachments: [...]   │
└──────────────┘              └──────────────────────┘
```

### 3.3 20个平台适配器列表

| # | 平台 | 适配器文件 | 连接方式 | 特殊能力 |
|---|------|-----------|---------|---------|
| 1 | Telegram | `platforms/telegram_adapter.py` | Bot API (长轮询) | Inline Query、语音转文字 |
| 2 | Discord | `platforms/discord_adapter.py` | discord.py (WebSocket) | Slash Commands、线程、反应 |
| 3 | Slack | `platforms/slack_adapter.py` | Socket Mode (WebSocket) | Block Kit、线程、App Mention |
| 4 | WhatsApp | `platforms/whatsapp_adapter.py` | Baileys (WebSocket) | 媒体、位置、联系人 |
| 5 | Signal | `platforms/signal_adapter.py` | signal-cli (JSON RPC) | 端到端加密、反应 |
| 6 | Matrix | `platforms/matrix_adapter.py` | matrix-nio (WebSocket) | E2EE、线程、编辑 |
| 7 | IRC | `platforms/irc_adapter.py` | IRC 协议 (TCP) | 简单文本、CTCP |
| 8 | Email | `platforms/email_adapter.py` | IMAP + SMTP | HTML邮件、附件 |
| 9 | Web | `platforms/web_adapter.py` | HTTP/SSE | REST API、SSE 推送 |
| 10 | SMS | `platforms/sms_adapter.py` | Twilio API | 简短文本 |
| 11 | 飞书 | `platforms/feishu_adapter.py` | 飞书开放平台 (WebSocket) | 富文本、卡片消息 |
| 12 | 企业微信 | `platforms/wecom_adapter.py` | 企业微信 API (回调) | 应用消息、群消息 |
| 13 | BlueBubbles | `platforms/bluebubbles_adapter.py` | BlueBubbles Server (REST) | iMessage 桥接 |
| 14 | Teams | `platforms/teams_adapter.py` | Bot Framework (WebSocket) | Adaptive Card、线程 |
| 15 | Twitter/X | `platforms/twitter_adapter.py` | Twitter API v2 | 推文、DM、媒体 |
| 16 | Reddit | `platforms/reddit_adapter.py` | PRAW (Reddit API) | 帖子、评论、DM |
| 17 | Mastodon | `platforms/mastodon_adapter.py` | Mastodon.py (REST/Streaming) | 长文、CW、联邦 |
| 18 | LINE | `platforms/line_adapter.py` | LINE Messaging API (WebSocket) | 富消息、Flex Message |
| 19 | Viber | `platforms/viber_adapter.py` | Viber Bot API (Webhook) | 富消息、键盘 |
| 20 | Threads | `platforms/threads_adapter.py` | Threads API (REST) | 帖子、回复、媒体 |

### 3.4 _create_adapter() 工厂方法

**文件**: `gateway/run.py` 第2717-2871行

这是整个网关的核心工厂方法，负责根据 `Platform` 枚举创建对应的适配器实例。采用 **if-elif 链式工厂** 模式：

```python
# gateway/run.py 第2717-2871行
def _create_adapter(self, platform: Platform, config: GatewayConfig) -> BasePlatformAdapter:
    """工厂方法：根据平台类型创建对应的适配器实例。

    采用 if-elif 链式分发，每个分支负责：
    1. 从 config 中提取该平台的 Token 和额外配置
    2. 实例化对应的适配器类
    3. 注入消息处理回调
    """

    token = config.platform_tokens.get(platform.value, "")
    extra = config.platform_extra.get(platform.value, {})

    if platform == Platform.TELEGRAM:
        from gateway.platforms.telegram_adapter import TelegramAdapter
        adapter = TelegramAdapter(
            bot_token=token,
            allowed_chat_ids=config.allowed_chat_ids,
            **extra,
        )

    elif platform == Platform.DISCORD:
        from gateway.platforms.discord_adapter import DiscordAdapter
        adapter = DiscordAdapter(
            bot_token=token,
            allowed_guilds=config.allowed_chat_ids,
            **extra,
        )

    elif platform == Platform.SLACK:
        from gateway.platforms.slack_adapter import SlackAdapter
        adapter = SlackAdapter(
            bot_token=token,
            app_token=extra.get("app_token", ""),
            **extra,
        )

    elif platform == Platform.WHATSAPP:
        from gateway.platforms.whatsapp_adapter import WhatsAppAdapter
        adapter = WhatsAppAdapter(
            session_path=extra.get("session_path", "./whatsapp_session"),
            **extra,
        )

    elif platform == Platform.SIGNAL:
        from gateway.platforms.signal_adapter import SignalAdapter
        adapter = SignalAdapter(
            phone_number=extra.get("phone_number", ""),
            signal_cli_path=extra.get("signal_cli_path", "signal-cli"),
            **extra,
        )

    elif platform == Platform.MATRIX:
        from gateway.platforms.matrix_adapter import MatrixAdapter
        adapter = MatrixAdapter(
            homeserver=extra.get("homeserver", ""),
            username=extra.get("username", ""),
            access_token=token,
            **extra,
        )

    elif platform == Platform.IRC:
        from gateway.platforms.irc_adapter import IRCAdapter
        adapter = IRCAdapter(
            server=extra.get("server", "irc.libera.chat"),
            port=extra.get("port", 6697),
            nick=extra.get("nick", "hermes"),
            channels=extra.get("channels", []),
            **extra,
        )

    elif platform == Platform.EMAIL:
        from gateway.platforms.email_adapter import EmailAdapter
        adapter = EmailAdapter(
            imap_host=extra.get("imap_host", ""),
            imap_port=extra.get("imap_port", 993),
            smtp_host=extra.get("smtp_host", ""),
            smtp_port=extra.get("smtp_port", 587),
            username=token,
            password=extra.get("password", ""),
            **extra,
        )

    elif platform == Platform.WEB:
        from gateway.platforms.web_adapter import WebAdapter
        adapter = WebAdapter(
            host=extra.get("host", "0.0.0.0"),
            port=extra.get("port", 8080),
            **extra,
        )

    elif platform == Platform.FEISHU:
        from gateway.platforms.feishu_adapter import FeishuAdapter
        adapter = FeishuAdapter(
            app_id=extra.get("app_id", ""),
            app_secret=extra.get("app_secret", ""),
            verification_token=token,
            **extra,
        )

    elif platform == Platform.WECOM:
        from gateway.platforms.wecom_adapter import WeComAdapter
        adapter = WeComAdapter(
            corp_id=extra.get("corp_id", ""),
            corp_secret=token,
            agent_id=extra.get("agent_id", ""),
            **extra,
        )

    # ... 其余平台省略（Teams, Twitter, Reddit, Mastodon, LINE, Viber, Threads, SMS, BlueBubbles）

    elif platform == Platform.CUSTOM:
        from gateway.platforms.custom_adapter import CustomAdapter
        adapter = CustomAdapter(
            module_path=extra.get("module_path", ""),
            class_name=extra.get("class_name", "CustomPlatformAdapter"),
            **extra,
        )

    else:
        raise ValueError(f"Unsupported platform: {platform}")

    # 注册统一消息处理回调
    adapter.on_message(self._handle_platform_message)

    return adapter
```

**工厂方法设计分析**：

| 维度 | 分析 |
|------|------|
| **模式** | if-elif 链式工厂（非注册表模式） |
| **延迟导入** | 每个分支内 `from ... import`，避免加载所有平台依赖 |
| **配置注入** | Token 从 `platform_tokens` 取，额外配置从 `platform_extra` 取 |
| **回调绑定** | 创建后统一调用 `adapter.on_message(self._handle_platform_message)` |
| **扩展性** | 新增平台只需添加 elif 分支 + 适配器文件 |
| **优缺点** | 简单直观 / 不如注册表模式灵活，但 20 个平台尚可维护 |

---

## 4. GatewayRunner 核心类

### 4.1 初始化与核心状态

**文件**: `gateway/run.py` 第597-727行

```python
# gateway/run.py 第36-41行 — 模块级常量
_AGENT_CACHE_MAX_SIZE = 128       # 最大缓存 Agent 实例数
_AGENT_CACHE_IDLE_TTL_SECS = 3600 # 空闲淘汰时间（1小时）

# gateway/run.py 第597-727行
class GatewayRunner:
    """网关运行器 — 管理所有平台适配器和 Agent 实例的生命周期。"""

    def __init__(self, config: GatewayConfig):
        # ── 配置 ──
        self._config = config

        # ── 平台适配器 ──
        self._adapters: dict[Platform, BasePlatformAdapter] = {}
        self._adapter_tasks: dict[Platform, asyncio.Task] = {}

        # ── Agent 缓存 ──
        self._agent_cache: OrderedDict[str, AIAgent] = OrderedDict()
        self._agent_cache_lock = threading.Lock()

        # ── 会话存储 ──
        self._session_store: Optional[SessionStore] = None

        # ── 失败重连队列 ──
        self._failed_platforms: deque[Platform] = deque()
        self._reconnect_timers: dict[Platform, float] = {}

        # ── 运行状态 ──
        self._running = False
        self._shutdown_event = asyncio.Event()

        # ── SSL 证书 ──
        self._ssl_cert_path: Optional[str] = None

        # ── 统计 ──
        self._stats = {
            "messages_received": 0,
            "messages_sent": 0,
            "sessions_active": 0,
            "errors": 0,
        }
```

**核心状态一览**：

```
GatewayRunner 核心状态
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  _config: GatewayConfig          全局配置                    │
│                                                              │
│  _adapters: dict[Platform, Adapter]   已连接的适配器         │
│  _adapter_tasks: dict[Platform, Task]  适配器监听任务        │
│                                                              │
│  _agent_cache: OrderedDict[str, AIAgent]  Agent LRU 缓存    │
│  _agent_cache_lock: threading.Lock          缓存线程锁      │
│                                                              │
│  _session_store: SessionStore           会话存储             │
│                                                              │
│  _failed_platforms: deque[Platform]     失败平台重连队列     │
│  _reconnect_timers: dict[Platform, float] 重连计时器        │
│                                                              │
│  _running: bool                        运行标志              │
│  _shutdown_event: asyncio.Event        优雅关闭事件          │
│                                                              │
│  _stats: dict                         运行统计              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 4.2 Agent LRU 缓存

**文件**: `gateway/run.py` 第36-41行（常量定义）

```python
# gateway/run.py 第36-41行
_AGENT_CACHE_MAX_SIZE = 128        # 最大缓存 128 个 Agent 实例
_AGENT_CACHE_IDLE_TTL_SECS = 3600  # 空闲 1 小时后淘汰
```

Agent 缓存采用 Python 标准库 `OrderedDict` 实现 LRU 策略：

```python
def _get_or_create_agent(self, session_key: str) -> AIAgent:
    """获取或创建 Agent 实例（LRU 缓存）。"""

    with self._agent_cache_lock:
        # 1. 缓存命中 → 移到末尾（标记为最近使用）
        if session_key in self._agent_cache:
            self._agent_cache.move_to_end(session_key)
            agent = self._agent_cache[session_key]

            # 检查空闲超时
            idle_secs = time.time() - agent._last_active_time
            if idle_secs > _AGENT_CACHE_IDLE_TTL_SECS:
                agent.shutdown()
                del self._agent_cache[session_key]
            else:
                agent._last_active_time = time.time()
                return agent

        # 2. 缓存未命中 → 创建新实例
        agent = AIAgent(
            model=self._config.agent_model,
            toolset=self._config.agent_toolset,
            system_prompt=self._config.agent_system_prompt,
        )

        # 3. 缓存已满 → 淘汰最久未使用的
        if len(self._agent_cache) >= _AGENT_CACHE_MAX_SIZE:
            oldest_key, oldest_agent = self._agent_cache.popitem(last=False)
            oldest_agent.shutdown()
            logger.info(f"Evicted agent for session {oldest_key} (LRU)")

        # 4. 插入缓存
        self._agent_cache[session_key] = agent
        return agent
```

**LRU 缓存工作流程**：

```
请求到达
    │
    ▼
┌─────────────────────┐
│ session_key 在缓存中？│
└─────┬───────────┬───┘
      │ Yes       │ No
      ▼           ▼
┌──────────┐  ┌──────────────────┐
│ 移到末尾  │  │ 创建新 AIAgent   │
│ 检查空闲  │  │                  │
│ 超时？    │  │ 缓存满？         │
└──┬───┬───┘  └──┬───────────┬──┘
   │   │         │ Yes       │ No
   │ No│         ▼           ▼
   │   │    ┌──────────┐ ┌──────────┐
   │   │    │淘汰最旧的 │ │直接插入   │
   │   │    │shutdown() │ │          │
   │   │    └────┬─────┘ └────┬─────┘
   │   │         │           │
   ▼   ▼         ▼           ▼
┌──────────────────────────────────┐
│         返回 AIAgent 实例         │
└──────────────────────────────────┘
```

### 4.3 启动流程 start()

**文件**: `gateway/run.py` 第1906-2204行

`start()` 方法是网关的入口点，执行完整的 8 步启动流程：

```
start() 启动流程（第1906-2204行）
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  Step 1: SSL 证书检测                                        │
│  ├── _ensure_ssl_certs()                                    │
│  ├── 检测 NixOS / Debian / 系统默认 CA 路径                  │
│  └── 设置 ssl._DEFAULT_CA_CERTS                             │
│                                                              │
│  Step 2: 配置加载与桥接                                      │
│  ├── load_gateway_config()                                  │
│  ├── _bridge_env_to_config()                                │
│  └── 合并 config.yaml + 环境变量                             │
│                                                              │
│  Step 3: 会话存储初始化                                      │
│  ├── SessionStore(data_dir)                                 │
│  ├── SQLite 数据库初始化                                     │
│  └── JSONL 日志目录创建                                      │
│                                                              │
│  Step 4: PII 初始化                                          │
│  ├── 加载 pii_hash_salt                                     │
│  └── 初始化 _PII_SAFE_PLATFORMS                              │
│                                                              │
│  Step 5: 平台连接判定                                        │
│  ├── get_connected_platforms(config)                        │
│  └── 过滤出实际可连接的平台                                  │
│                                                              │
│  Step 6: 适配器创建与连接                                    │
│  ├── _create_adapter() × N                                  │
│  ├── adapter.connect() × N                                  │
│  └── 失败的入 _failed_platforms 队列                         │
│                                                              │
│  Step 7: 监听任务启动                                        │
│  ├── asyncio.create_task(adapter.listen()) × N              │
│  └── 启动失败重连循环                                        │
│                                                              │
│  Step 8: 等待关闭信号                                        │
│  ├── await _shutdown_event.wait()                           │
│  ├── SIGINT/SIGTERM 处理                                    │
│  └── 优雅关闭所有适配器和 Agent                              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

```python
# gateway/run.py 第1906-2204行（简化）
async def start(self) -> None:
    """启动网关 — 完整的 8 步启动流程。"""

    # Step 1: SSL 证书检测
    self._ssl_cert_path = _ensure_ssl_certs()

    # Step 2: 配置加载与桥接
    self._config = _bridge_env_to_config(self._config)

    # Step 3: 会话存储初始化
    self._session_store = SessionStore(
        data_dir=os.path.expanduser("~/.hermes/sessions"),
    )

    # Step 4: PII 初始化
    _init_pii_config(self._config)

    # Step 5: 平台连接判定
    connected = get_connected_platforms(self._config)
    logger.info(f"Connected platforms: {[p.value for p in connected]}")

    # Step 6: 适配器创建与连接
    for platform in connected:
        try:
            adapter = self._create_adapter(platform, self._config)
            await adapter.connect()
            self._adapters[platform] = adapter
        except Exception as e:
            logger.error(f"Failed to connect {platform.value}: {e}")
            self._failed_platforms.append(platform)

    # Step 7: 监听任务启动
    self._running = True
    for platform, adapter in self._adapters.items():
        task = asyncio.create_task(self._run_adapter(adapter))
        self._adapter_tasks[platform] = task

    # 启动失败重连循环
    reconnect_task = asyncio.create_task(self._reconnect_loop())

    # Step 8: 等待关闭信号
    await self._shutdown_event.wait()

    # 优雅关闭
    await self._shutdown()
```

### 4.4 适配器连接循环

**文件**: `gateway/run.py` 第2050-2098行

每个适配器在独立的 asyncio Task 中运行，通过 `_run_adapter()` 方法管理其生命周期：

```python
# gateway/run.py 第2050-2098行
async def _run_adapter(self, adapter: BasePlatformAdapter) -> None:
    """运行单个平台适配器的监听循环。"""

    platform = adapter.platform
    logger.info(f"Starting adapter: {platform.value}")

    try:
        # 阻塞监听消息
        await adapter.listen()
    except ConnectionError as e:
        logger.error(f"{platform.value} connection lost: {e}")
        self._failed_platforms.append(platform)
    except Exception as e:
        logger.error(f"{platform.value} unexpected error: {e}")
        self._failed_platforms.append(platform)
    finally:
        # 清理
        self._adapters.pop(platform, None)
        self._adapter_tasks.pop(platform, None)
        logger.info(f"Adapter stopped: {platform.value}")
```

**适配器运行时架构**：

```
asyncio 事件循环
├── Task: _run_adapter(TelegramAdapter)
│   └── adapter.listen() — 阻塞监听 Telegram 更新
├── Task: _run_adapter(DiscordAdapter)
│   └── adapter.listen() — 阻塞监听 Discord 事件
├── Task: _run_adapter(SlackAdapter)
│   └── adapter.listen() — 阻塞监听 Slack Socket Mode
├── Task: _run_adapter(WhatsAppAdapter)
│   └── adapter.listen() — 阻塞监听 WhatsApp WebSocket
├── ...
├── Task: _reconnect_loop()
│   └── 定期检查 _failed_platforms 队列
└── Task: _shutdown_event.wait()
    └── 等待 SIGINT/SIGTERM 信号
```

### 4.5 失败重连机制

```python
async def _reconnect_loop(self) -> None:
    """失败平台重连循环 — 指数退避策略。"""

    while self._running:
        if not self._failed_platforms:
            await asyncio.sleep(30)  # 无失败平台时，30秒检查一次
            continue

        platform = self._failed_platforms.popleft()

        # 指数退避：1s → 2s → 4s → 8s → ... → 300s（最大5分钟）
        last_attempt = self._reconnect_timers.get(platform, 0)
        elapsed = time.time() - last_attempt
        backoff = min(300, 2 ** self._reconnect_attempts.get(platform, 0))

        if elapsed < backoff:
            await asyncio.sleep(backoff - elapsed)

        try:
            adapter = self._create_adapter(platform, self._config)
            await adapter.connect()
            self._adapters[platform] = adapter
            task = asyncio.create_task(self._run_adapter(adapter))
            self._adapter_tasks[platform] = task

            # 重连成功 → 重置计数器
            self._reconnect_attempts.pop(platform, None)
            logger.info(f"Reconnected: {platform.value}")

        except Exception as e:
            # 重连失败 → 增加退避计数，重新入队
            self._reconnect_attempts[platform] = \
                self._reconnect_attempts.get(platform, 0) + 1
            self._failed_platforms.append(platform)
            self._reconnect_timers[platform] = time.time()
            logger.warning(f"Reconnect failed for {platform.value}: {e}, "
                          f"next attempt in {min(300, backoff * 2)}s")
```

**重连退避策略**：

```
重连次数    退避时间    累计等待
   1         1s         1s
   2         2s         3s
   3         4s         7s
   4         8s         15s
   5         16s        31s
   6         32s        63s
   7         64s        127s
   8         128s       255s
   9+        300s       300s（封顶5分钟）
```

---

## 5. 会话管理系统

### 5.1 SessionSource 数据类

**文件**: `gateway/session.py` 第66-138行

```python
@dataclass
class SessionSource:
    """会话来源信息 — 标识一个唯一的会话上下文。

    每个来自任何平台的消息都通过 SessionSource
    定位到正确的会话上下文。
    """

    platform: Platform          # 来源平台
    chat_id: str                # 聊天 ID
    chat_type: str              # "dm" | "group" | "channel" | "thread"
    user_id: Optional[str]      # 用户 ID（群组模式下可能为 None）
    thread_id: Optional[str]    # 线程 ID（如有）

    @property
    def is_dm(self) -> bool:
        """是否为私聊。"""
        return self.chat_type == "dm"

    @property
    def is_group(self) -> bool:
        """是否为群组/频道。"""
        return self.chat_type in ("group", "channel")

    @property
    def has_thread(self) -> bool:
        """是否在线程中。"""
        return self.thread_id is not None

    def to_dict(self) -> dict:
        """序列化为字典。"""
        return {
            "platform": self.platform.value,
            "chat_id": self.chat_id,
            "chat_type": self.chat_type,
            "user_id": self.user_id,
            "thread_id": self.thread_id,
        }

    @classmethod
    def from_message_event(cls, event: MessageEvent) -> "SessionSource":
        """从 MessageEvent 创建 SessionSource。"""
        return cls(
            platform=event.platform,
            chat_id=event.chat_id,
            chat_type=event.chat_type,
            user_id=event.user_id,
            thread_id=event.thread_id,
        )
```

### 5.2 build_session_key() — 会话键生成

**文件**: `gateway/session.py` 第491-547行

会话键是整个会话系统的核心标识符，决定了消息路由到哪个 Agent 实例：

```python
# gateway/session.py 第491-547行
def build_session_key(source: SessionSource, config: GatewayConfig) -> str:
    """生成会话键 — 决定消息路由到哪个 Agent 实例。

    格式: agent:main:{platform}:{chat_type}:{chat_id}[:{thread_id}][:{user_id}]

    路由规则:
    - DM（私聊）: 按 user_id 隔离（同一平台同一用户 = 同一会话）
    - Group（群组）: 按 chat_id 共享（同一群组 = 同一会话）
    - Thread（线程）: 按 thread_id 隔离（同一线程 = 同一会话）
    """

    parts = ["agent:main"]

    # 平台标识
    parts.append(source.platform.value)

    # 聊天类型
    parts.append(source.chat_type)

    # 聊天 ID
    parts.append(source.chat_id)

    # 线程 ID（可选）
    if source.thread_id:
        parts.append(source.thread_id)

    # 用户 ID（仅 DM 模式下追加，实现用户级隔离）
    if source.is_dm and source.user_id:
        parts.append(source.user_id)

    return ":".join(parts)
```

**会话键格式示例**：

```
场景                          会话键
──────────────────────────────────────────────────────────────
Telegram 私聊 (user:123)      agent:main:telegram:dm:12345:67890
Telegram 群组 (group:999)     agent:main:telegram:group:999
Discord 线程 (thread:555)     agent:main:discord:thread:444:555
Slack 频道 (channel:777)      agent:main:slack:channel:777
WhatsApp 私聊 (user:abc)      agent:main:whatsapp:dm:111:abc
```

**路由逻辑图**：

```
MessageEvent 到达
    │
    ▼
┌─────────────────────┐
│  chat_type == "dm"? │
└─────┬───────────┬───┘
      │ Yes       │ No
      ▼           ▼
┌──────────┐  ┌──────────────────────┐
│ 按 user_id│  │ 按 chat_id 共享会话  │
│ 隔离会话  │  │ （群组内所有成员     │
│          │  │  共享同一上下文）     │
└────┬─────┘  └──────────┬───────────┘
     │                   │
     │          ┌────────┴────────┐
     │          │ thread_id 存在？ │
     │          └───┬─────────┬───┘
     │              │ Yes     │ No
     │              ▼         ▼
     │        ┌──────────┐ ┌──────────┐
     │        │按 thread │ │按 chat_id│
     │        │隔离会话  │ │共享会话  │
     │        └──────────┘ └──────────┘
     │              │         │
     ▼              ▼         ▼
┌──────────────────────────────────────┐
│        build_session_key()           │
│   → 唯一标识一个会话上下文            │
│   → 路由到对应的 AIAgent 实例        │
└──────────────────────────────────────┘
```

### 5.3 SessionStore 双存储架构

**文件**: `gateway/session.py` 第550-624行

```python
class SessionStore:
    """会话存储 — SQLite + JSONL 双存储架构。

    SQLite: 结构化数据（会话元信息、Token 统计、状态标志）
    JSONL:  审计日志（完整的消息历史，追加写入）
    """

    def __init__(self, data_dir: str):
        self._data_dir = data_dir
        self._db_path = os.path.join(data_dir, "sessions.db")
        self._jsonl_dir = os.path.join(data_dir, "transcripts")

        # 初始化 SQLite
        self._conn = sqlite3.connect(self._db_path)
        self._conn.row_factory = sqlite3.Row
        self._init_db_schema()

        # 确保 JSONL 目录存在
        os.makedirs(self._jsonl_dir, exist_ok=True)

    def _init_db_schema(self):
        """初始化 SQLite 表结构。"""
        self._conn.executescript("""
            CREATE TABLE IF NOT EXISTS sessions (
                session_key   TEXT PRIMARY KEY,
                platform      TEXT NOT NULL,
                chat_id       TEXT NOT NULL,
                chat_type     TEXT NOT NULL,
                user_id       TEXT,
                thread_id     TEXT,
                created_at    REAL NOT NULL,
                updated_at    REAL NOT NULL,
                last_message_at REAL,
                total_tokens  INTEGER DEFAULT 0,
                message_count INTEGER DEFAULT 0,
                status        TEXT DEFAULT 'active',
                reset_policy  TEXT DEFAULT 'idle'
            );

            CREATE INDEX IF NOT EXISTS idx_sessions_platform
                ON sessions(platform);
            CREATE INDEX IF NOT EXISTS idx_sessions_updated
                ON sessions(updated_at);
            CREATE INDEX IF NOT EXISTS idx_sessions_status
                ON sessions(status);
        """)
        self._conn.commit()
```

**双存储架构设计**：

```
SessionStore 双存储架构
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  SQLite (sessions.db)                                  │  │
│  │                                                        │  │
│  │  用途: 结构化查询、状态管理、Token 统计                │  │
│  │                                                        │  │
│  │  sessions 表:                                          │  │
│  │  ├── session_key    TEXT PRIMARY KEY                   │  │
│  │  ├── platform       TEXT                               │  │
│  │  ├── chat_id        TEXT                               │  │
│  │  ├── user_id        TEXT                               │  │
│  │  ├── created_at     REAL                               │  │
│  │  ├── updated_at     REAL                               │  │
│  │  ├── total_tokens   INTEGER                            │  │
│  │  ├── message_count  INTEGER                            │  │
│  │  └── status         TEXT (active/expired/reset)        │  │
│  │                                                        │  │
│  │  索引: platform, updated_at, status                    │  │
│  └────────────────────────────────────────────────────────┘  │
│                           ↕ 双写                             │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  JSONL (transcripts/{session_key}.jsonl)               │  │
│  │                                                        │  │
│  │  用途: 完整消息历史、审计日志、恢复用                  │  │
│  │                                                        │  │
│  │  每行一条 JSON 记录:                                   │  │
│  │  {"role": "user", "content": "...", "ts": 1234567890} │  │
│  │  {"role": "assistant", "content": "...", "ts": ...}   │  │
│  │  {"role": "tool_call", "name": "...", "ts": ...}      │  │
│  │                                                        │  │
│  │  特点: 追加写入、人类可读、易于备份                    │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 5.4 双写机制 append_to_transcript()

**文件**: `gateway/session.py` 第1131-1157行

```python
# gateway/session.py 第1131-1157行
def append_to_transcript(self, session_key: str, entry: dict) -> None:
    """向会话记录追加一条消息（双写：SQLite + JSONL）。

    写入顺序:
    1. 先写 JSONL（追加写入，几乎不会失败）
    2. 再写 SQLite（结构化更新）
    3. 任一失败不影响另一（最终一致性）
    """

    timestamp = time.time()
    entry["ts"] = timestamp

    # ── 写入 JSONL ──
    jsonl_path = os.path.join(self._jsonl_dir, f"{session_key}.jsonl")
    try:
        with open(jsonl_path, "a", encoding="utf-8") as f:
            f.write(json.dumps(entry, ensure_ascii=False) + "\n")
    except IOError as e:
        logger.error(f"Failed to write JSONL for {session_key}: {e}")

    # ── 更新 SQLite ──
    try:
        self._conn.execute("""
            UPDATE sessions
            SET updated_at = ?,
                last_message_at = ?,
                message_count = message_count + 1,
                total_tokens = total_tokens + ?
            WHERE session_key = ?
        """, (timestamp, timestamp, entry.get("tokens", 0), session_key))
        self._conn.commit()
    except sqlite3.Error as e:
        logger.error(f"Failed to update SQLite for {session_key}: {e}")
```

### 5.5 原子写入

JSONL 文件采用 **tempfile + os.replace** 模式保证原子性：

```python
def _atomic_write_jsonl(self, path: str, lines: list[str]) -> None:
    """原子写入 JSONL 文件。

    1. 写入临时文件
    2. fsync 确保数据落盘
    3. os.replace 原子替换（POSIX 保证）

    即使写入过程中进程崩溃，也不会损坏目标文件。
    """

    dir_name = os.path.dirname(path)
    fd, tmp_path = tempfile.mkstemp(dir=dir_name, suffix=".tmp")

    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            for line in lines:
                f.write(line)
            f.flush()
            os.fsync(f.fileno())  # 确保数据落盘

        os.replace(tmp_path, path)  # 原子替换
    except Exception:
        # 清理临时文件
        try:
            os.unlink(tmp_path)
        except OSError:
            pass
        raise
```

**原子写入流程**：

```
写入请求
    │
    ▼
┌──────────────────────┐
│ 创建临时文件 (.tmp)  │
│ 写入完整内容         │
│ f.flush()            │
│ os.fsync()           │  ← 确保数据落盘
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ os.replace(tmp, dst) │  ← POSIX 原子操作
│ 临时文件 → 目标文件   │
└──────────┬───────────┘
           │
     成功/失败
           │
     ┌─────┴─────┐
     │ 成功      │ 失败
     ▼           ▼
  完成       清理临时文件
             抛出异常
```

### 5.6 SessionEntry 数据类

**文件**: `gateway/session.py` 第332-467行

```python
@dataclass
class SessionEntry:
    """会话条目 — 包含完整的会话状态信息。"""

    # ── 标识 ──
    session_key: str
    source: SessionSource

    # ── Token 跟踪 ──
    prompt_tokens: int = 0
    completion_tokens: int = 0
    total_tokens: int = 0

    # ── 状态标志 ──
    is_active: bool = True
    is_suspended: bool = False     # 被暂停（优雅重启用）
    is_reset_pending: bool = False # 等待重置

    # ── 时间戳 ──
    created_at: float = 0.0
    updated_at: float = 0.0
    last_message_at: float = 0.0

    # ── 消息计数 ──
    message_count: int = 0
    user_message_count: int = 0
    assistant_message_count: int = 0

    # ── 压缩状态 ──
    compression_count: int = 0
    last_compressed_at: Optional[float] = None

    # ── 重置策略 ──
    reset_policy: str = "idle"  # idle / daily / both / none

    def should_reset(self) -> bool:
        """根据重置策略判断是否需要重置会话。"""
        now = time.time()

        if self.reset_policy == "none":
            return False

        if self.reset_policy in ("idle", "both"):
            idle_secs = now - self.last_message_at
            if idle_secs > 3600:  # 默认1小时空闲超时
                return True

        if self.reset_policy in ("daily", "both"):
            from datetime import datetime
            last = datetime.fromtimestamp(self.updated_at)
            now_dt = datetime.fromtimestamp(now)
            if last.date() < now_dt.date():
                # 检查是否过了重置时刻（默认凌晨4点）
                if now_dt.hour >= 4 and last.hour < 4:
                    return True

        return False
```

### 5.7 会话重置策略 SessionResetPolicy

**文件**: `gateway/session.py` 第100-140行

```python
class SessionResetPolicy(str, Enum):
    """会话重置策略。"""

    IDLE = "idle"       # 空闲超时重置（默认1小时无消息）
    DAILY = "daily"     # 每日定时重置（默认凌晨4点）
    BOTH = "both"       # 空闲 + 每日，任一条件满足即重置
    NONE = "none"       # 永不自动重置
```

**策略对比**：

| 策略 | 触发条件 | 适用场景 | 优缺点 |
|------|---------|---------|--------|
| `idle` | 1小时无消息 | 日常助手 | 节省内存，但可能中断长任务 |
| `daily` | 每日凌晨4点 | 企业客服 | 每天干净开始，适合固定上下文 |
| `both` | 空闲 或 每日 | 高频使用 | 最激进，上下文最短 |
| `none` | 永不 | 开发调试 | 保留完整上下文，但内存持续增长 |

---

## 6. PII 隐私保护

### 6.1 确定性哈希函数

**文件**: `gateway/session.py` 第31-55行

```python
# gateway/session.py 第31-55行
import hashlib

def _hash_id(raw_id: str, salt: str = "") -> str:
    """对原始 ID 进行确定性哈希。

    特性:
    - 确定性: 相同输入始终产生相同输出（保证会话一致性）
    - 单向性: 无法从哈希值反推原始 ID
    - 盐值增强: 即使盐值泄露，彩虹表攻击也无效

    Args:
        raw_id: 原始用户/聊天 ID
        salt: 哈希盐值（来自配置或自动生成）

    Returns:
        16字符十六进制哈希字符串
    """
    h = hashlib.sha256(f"{salt}:{raw_id}".encode("utf-8"))
    return h.hexdigest()[:16]


def _hash_sender_id(raw_id: str, salt: str = "") -> str:
    """对发送者 ID 哈希（别名，语义更明确）。"""
    return _hash_id(raw_id, salt)


def _hash_chat_id(raw_id: str, salt: str = "") -> str:
    """对聊天 ID 哈希（别名，语义更明确）。"""
    return _hash_id(raw_id, salt)
```

**哈希流程**：

```
原始 user_id: "telegram_user_67890"
        │
        ▼
┌──────────────────────────────┐
│ SHA-256("salt:telegram_user_67890") │
│ = "a3f2b8c1d4e5..."         │
└──────────────┬───────────────┘
               │
               ▼
        截取前16字符
               │
               ▼
哈希值: "a3f2b8c1d4e5f6a7"
```

### 6.2 _PII_SAFE_PLATFORMS 白名单

**文件**: `gateway/session.py` 第178-186行

```python
# gateway/session.py 第178-186行
_PII_SAFE_PLATFORMS: set[Platform] = {
    Platform.WHATSAPP,     # 端到端加密
    Platform.SIGNAL,       # 端到端加密
    Platform.TELEGRAM,     # 可选端到端加密（Secret Chat）
    Platform.BLUEBUBBLES,  # iMessage 桥接（Apple E2EE）
}
```

**白名单设计原理**：

```
PII 处理决策树
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  平台在 _PII_SAFE_PLATFORMS 中？                             │
│  └── Yes → 保留原始 user_id / chat_id                       │
│           原因: 端到端加密平台，LLM 本身无法获取真实 ID      │
│           用户期望看到原始标识                                │
│                                                              │
│  └── No  → 使用哈希值替代原始 ID                             │
│           原因: 防止 LLM 日志/提示中泄露用户隐私             │
│           即使模型被攻击，也无法获取真实 ID                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 6.3 build_session_context_prompt() — 路由用原始值，LLM提示用哈希值

**文件**: `gateway/session.py` 第189-329行

```python
# gateway/session.py 第189-329行
def build_session_context_prompt(
    source: SessionSource,
    config: GatewayConfig,
) -> str:
    """构建会话上下文提示 — 用于注入 Agent 系统提示。

    关键设计: 路由用原始值，LLM 提示用哈希值。

    - 路由层（build_session_key）: 使用原始 user_id/chat_id
      → 确保消息正确路由到同一会话
    - LLM 提示层（此函数）: 使用哈希后的 user_id/chat_id
      → 防止 LLM 知道用户真实身份
    """

    salt = config.pii_hash_salt
    is_safe = source.platform in _PII_SAFE_PLATFORMS

    # 路由信息（始终用原始值）
    platform_name = source.platform.value
    chat_type = source.chat_type

    # PII 处理
    if is_safe:
        user_display = source.user_id or "unknown"
        chat_display = source.chat_id
    else:
        user_display = _hash_sender_id(source.user_id or "", salt)
        chat_display = _hash_chat_id(source.chat_id, salt)

    # 构建提示
    lines = [
        f"<session-context>",
        f"  platform: {platform_name}",
        f"  chat_type: {chat_type}",
        f"  user_id: {user_display}",
        f"  chat_id: {chat_display}",
    ]

    if source.thread_id:
        lines.append(f"  thread_id: {source.thread_id}")

    lines.append(f"</session-context>")

    return "\n".join(lines)
```

**PII 处理完整流程**：

```
MessageEvent 到达
    │
    ├──→ build_session_key(source)         ← 使用原始值
    │    → "agent:main:telegram:dm:12345:67890"
    │    → 用于路由到正确的 Agent 实例
    │
    ├──→ build_session_context_prompt()    ← 使用哈希值（非安全平台）
    │    → "<session-context>
    │        user_id: a3f2b8c1d4e5f6a7
    │        chat_id: f1e2d3c4b5a69870
    │       </session-context>"
    │    → 注入 Agent 系统提示
    │
    └──→ append_to_transcript()            ← JSONL 中记录原始值（本地存储）
         → {"user_id": "67890", "text": "Hello", ...}
         → 仅存储在本地，不发送给 LLM
```

---

## 7. 关键设计模式总结

| # | 设计模式 | 应用位置 | 说明 |
|---|---------|---------|------|
| 1 | **适配器模式** (Adapter) | `BasePlatformAdapter` + 20个具体适配器 | 统一不同平台的消息接口，屏蔽平台差异 |
| 2 | **工厂模式** (Factory) | `_create_adapter()` | if-elif 链式工厂，根据 Platform 枚举创建适配器 |
| 3 | **观察者模式** (Observer) | `adapter.on_message(handler)` | 适配器通过回调通知 GatewayRunner 处理消息 |
| 4 | **LRU 缓存** (Cache) | `OrderedDict` 实现 Agent 缓存 | 128 实例上限，空闲 1h 淘汰，`move_to_end` 标记活跃 |
| 5 | **双写存储** (Dual-Write) | `SessionStore` (SQLite + JSONL) | SQLite 结构化查询 + JSONL 审计日志，最终一致性 |
| 6 | **原子写入** (Atomic Write) | `tempfile + os.replace` | 防止写入过程中崩溃导致数据损坏 |
| 7 | **策略模式** (Strategy) | `SessionResetPolicy` 枚举 | idle/daily/both/none 四种会话重置策略可插拔 |
| 8 | **哨兵对象** (Sentinel) | `_shutdown_event: asyncio.Event` | 优雅关闭信号，所有协程共享 |
| 9 | **重试队列** (Retry Queue) | `_failed_platforms: deque` + 指数退避 | 失败平台自动入队，指数退避重连 |
| 10 | **PII 脱敏** (Data Masking) | `_hash_id()` + `_PII_SAFE_PLATFORMS` | 确定性哈希 + 白名单豁免，隐私保护 |

**设计模式协作关系**：

```
┌──────────────────────────────────────────────────────────────────┐
│                     消息处理全链路设计模式                         │
│                                                                  │
│  平台消息                                                       │
│      │                                                           │
│      ▼                                                           │
│  ┌─────────────┐                                                │
│  │ 适配器模式   │ ← BasePlatformAdapter 统一接口                 │
│  └──────┬──────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌─────────────┐                                                │
│  │ 观察者模式   │ ← on_message() 回调通知                        │
│  └──────┬──────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌─────────────┐                                                │
│  │ PII 脱敏    │ ← _hash_id() 哈希 + 白名单豁免                 │
│  └──────┬──────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌─────────────┐                                                │
│  │ LRU 缓存    │ ← OrderedDict Agent 实例缓存                   │
│  └──────┬──────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌─────────────┐                                                │
│  │ 策略模式    │ ← SessionResetPolicy 会话重置                   │
│  └──────┬──────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌─────────────┐                                                │
│  │ 双写存储    │ ← SQLite + JSONL 最终一致性                     │
│  └──────┬──────┘                                                │
│         │                                                        │
│         ▼                                                        │
│  ┌─────────────┐                                                │
│  │ 原子写入    │ ← tempfile + os.replace 防崩溃                 │
│  └─────────────┘                                                │
│                                                                  │
│  ─── 横切关注点 ─────────────────────────────────────────────── │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │ 工厂模式    │  │ 重试队列    │  │ 哨兵对象    │            │
│  │ 适配器创建  │  │ 失败重连    │  │ 优雅关闭    │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 8. 对3个Harness的启示

### 8.1 日常助手 Harness — 直接复用 Gateway 架构

```
日常助手 Harness → 网关需求最高

┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  推荐复用:                                                   │
│  ├── 适配器模式: BasePlatformAdapter + 具体适配器            │
│  │   → 至少支持: 微信/飞书/Telegram/Web                     │
│  ├── 会话管理: SessionStore 双存储                           │
│  │   → SQLite + JSONL 完全可复用                            │
│  ├── PII 脱敏: _hash_id() + 白名单                          │
│  │   → 日常助手涉及大量用户隐私，必须脱敏                    │
│  ├── Agent 缓存: LRU 128 + 空闲淘汰                         │
│  │   → 多用户并发场景必备                                   │
│  └── 失败重连: 指数退避队列                                  │
│      → 保证服务可用性                                       │
│                                                              │
│  可简化:                                                     │
│  ├── 平台数量: 3-5 个（非 20 个）                            │
│  ├── 工厂方法: 注册表模式替代 if-elif 链                     │
│  └── 会话重置: 仅用 idle 策略                                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 8.2 小说 Harness — 可简化为单平台

```
小说 Harness → 网关需求最低

┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  推荐借鉴:                                                   │
│  ├── 会话管理: SessionStore 的 JSONL 部分                    │
│  │   → 用于保存创作进度和章节历史                            │
│  ├── 原子写入: tempfile + os.replace                        │
│  │   → 防止写作过程中崩溃丢失内容                            │
│  └── 策略模式: SessionResetPolicy 思路                      │
│      → 可扩展为"章节完成时重置"策略                          │
│                                                              │
│  可跳过:                                                     │
│  ├── 多平台适配器: 仅需 Web/API 接口                         │
│  ├── PII 脱敏: 单用户场景无需                               │
│  ├── Agent 缓存: 单实例即可                                 │
│  └── 失败重连: 无需                                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 8.3 代码 Harness — 可参考适配器模式接入 IDE

```
代码 Harness → 网关需求中等

┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  推荐借鉴:                                                   │
│  ├── 适配器模式: 将 IDE（VSCode/JetBrains）视为"平台"       │
│  │   ├── IDEAdapter: LSP 协议通信                           │
│  │   ├── TerminalAdapter: 终端交互                          │
│  │   └── WebAdapter: Web 界面                               │
│  ├── 会话管理: 按项目/工作区隔离会话                         │
│  │   → session_key = "project:{workspace_path}"            │
│  ├── Agent 缓存: 按项目缓存 Agent 实例                      │
│  │   → 切换项目时无需重新初始化                             │
│  └── 双写存储: SQLite 存代码上下文 + JSONL 存操作日志        │
│                                                              │
│  可跳过:                                                     │
│  ├── PII 脱敏: 本地开发无需                                 │
│  └── 失败重连: IDE 本地连接，无需                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**三个 Harness 的网关需求对比**：

| 维度 | 日常助手 | 小说 | 代码 |
|------|---------|------|------|
| **平台数量** | 3-5 | 1 (Web) | 2-3 (IDE/Terminal/Web) |
| **会话隔离** | 必须（多用户） | 可选（单用户） | 必须（多项目） |
| **PII 脱敏** | 必须 | 不需要 | 不需要 |
| **Agent 缓存** | 必须（LRU） | 不需要 | 推荐（按项目） |
| **双写存储** | 推荐 | 推荐 | 推荐 |
| **失败重连** | 必须 | 不需要 | 不需要 |
| **原子写入** | 推荐 | 必须 | 推荐 |

---

## 9. 附录：关键源码文件索引

### A. Hermes Agent Gateway 核心文件

| 文件路径 | 行数 | 核心内容 |
|---------|------|---------|
| `gateway/run.py` | ~11,075 | GatewayRunner 核心类、适配器工厂、启动流程、Agent 缓存 |
| `gateway/session.py` | ~1,275 | SessionStore、SessionSource、SessionEntry、PII 哈希、会话键生成 |
| `gateway/config.py` | ~500 | Platform 枚举、GatewayConfig、配置加载、连接判定 |

### B. 关键代码位置索引

| 代码位置 | 文件 | 行号 | 说明 |
|---------|------|------|------|
| `_AGENT_CACHE_MAX_SIZE` | `gateway/run.py` | 36 | Agent 缓存最大实例数 (128) |
| `_AGENT_CACHE_IDLE_TTL_SECS` | `gateway/run.py` | 41 | 空闲淘汰时间 (3600s) |
| `_ensure_ssl_certs()` | `gateway/run.py` | 47-82 | SSL 证书自动检测（NixOS 兼容） |
| config.yaml → env var 桥接 | `gateway/run.py` | 107-231 | 环境变量到配置的桥接逻辑 |
| `GatewayRunner.__init__()` | `gateway/run.py` | 597-727 | 初始化核心状态 |
| `start()` 启动流程 | `gateway/run.py` | 1906-2204 | 8步启动流程 |
| 适配器连接循环 | `gateway/run.py` | 2050-2098 | `_run_adapter()` 生命周期管理 |
| `_create_adapter()` | `gateway/run.py` | 2717-2871 | if-elif 链式工厂方法 |
| `Platform` 枚举 | `gateway/config.py` | 48-69 | 20个平台枚举定义 |
| `GatewayConfig` | `gateway/config.py` | 222-266 | 网关配置数据类 |
| `load_gateway_config()` | `gateway/config.py` | 459-468 | 配置加载入口 |
| `get_connected_platforms()` | `gateway/config.py` | 268-325 | 平台连接判定逻辑 |
| `BasePlatformAdapter` | `gateway/platforms/base.py` | 879+ | 适配器抽象基类 |
| `MessageEvent` | `gateway/platforms/base.py` | 682 | 统一消息事件数据类 |
| `SessionSource` | `gateway/session.py` | 66-138 | 会话来源数据类 |
| `SessionEntry` | `gateway/session.py` | 332-467 | 会话条目（Token跟踪、状态标志） |
| `build_session_key()` | `gateway/session.py` | 491-547 | 会话键生成 |
| `SessionStore` | `gateway/session.py` | 550-624 | 双存储架构 |
| `append_to_transcript()` | `gateway/session.py` | 1131-1157 | 双写机制 |
| `_hash_id()` | `gateway/session.py` | 31-55 | PII 确定性哈希 |
| `_PII_SAFE_PLATFORMS` | `gateway/session.py` | 178-186 | PII 白名单 |
| `build_session_context_prompt()` | `gateway/session.py` | 189-329 | 路由用原始值、LLM用哈希值 |
| `SessionResetPolicy` | `gateway/session.py` | 100-140 | 会话重置策略枚举 |

### C. Claude Code 对比说明

Claude Code **没有**对应的多平台网关机制。作为 Anthropic 官方的 CLI 编程工具，Claude Code 的所有交互通过终端完成，不存在多平台接入需求。以下是其与 Hermes Gateway 的关键差异：

| 维度 | Hermes Agent Gateway | Claude Code |
|------|---------------------|-------------|
| **网关层** | 完整实现（~22,750行） | 不存在 |
| **平台支持** | 20+ 消息平台 | 仅 CLI 终端 |
| **会话管理** | SQLite + JSONL 双存储 | 文件系统（JSONL） |
| **用户隔离** | 多用户按 chat_id/user_id | 单用户 |
| **PII 保护** | 确定性哈希 + 白名单 | 无 |
| **Agent 缓存** | LRU 128 实例 | 单实例 |
| **失败重连** | 指数退避队列 | 不适用 |

---

*分析基于 NousResearch/hermes-agent 源码（gateway/ 模块 ~22,750 行）*
*Claude Code 无对应模块，分析以 Hermes 为主*
