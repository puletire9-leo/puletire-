---
processing_status: pending_review
processed_into: ../wiki/sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统.md
---

# Hermes Agent vs Claude Code 权限安全系统深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 与 NousResearch/hermes-agent 源码级安全架构对比分析

---

## 目录

1. [安全架构全景](#1-安全架构全景)
2. [Hermes Agent 安全架构（10 层）](#2-hermes-agent-安全架构10-层)
3. [Claude Code 安全架构（10 层）](#3-claude-code-安全架构10-层)
4. [审批流程深度对比](#4-审批流程深度对比)
5. [危险检测机制对比](#5-危险检测机制对比)
6. [反混淆与绕过防御](#6-反混淆与绕过防御)
7. [文件系统保护](#7-文件系统保护)
8. [权限持久化与配置](#8-权限持久化与配置)
9. [沙箱与隔离机制](#9-沙箱与隔离机制)
10. [核心对比总表](#10-核心对比总表)
11. [设计哲学差异](#11-设计哲学差异)
12. [总结](#12-总结)
13. [附录](#附录)

---

## 1. 安全架构全景

### 1.1 核心问题

AI Agent 拥有执行 shell 命令、读写文件、访问网络的能力，一旦被恶意 prompt 注入或模型幻觉驱动，可能造成不可逆的破坏。权限安全系统是 Agent 框架的**最后一道防线**。

### 1.2 双系统十层架构总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                    安全防御全景图                                     │
│                                                                     │
│  ┌─────────────────────────────┐  ┌─────────────────────────────┐  │
│  │  Hermes Agent (Python)      │  │  Claude Code (TypeScript)    │  │
│  │  10 层纵深防御              │  │  10 层纵深防御               │  │
│  │                             │  │                              │  │
│  │  L10 容器感知自动跳过       │  │  L10 Bash安全验证(23项)      │  │
│  │  L09 YOLO模式/approvals.off │  │  L09 沙箱执行               │  │
│  │  L08 反混淆预处理           │  │  L08 PermissionRequest Hooks│  │
│  │  L07 危险命令正则(40+条)    │  │  L07 Auto模式分类器          │  │
│  │  L06 Tirith安全扫描(Rust)   │  │  L06 Always Allow规则        │  │
│  │  L05 会话/永久白名单        │  │  L05 模式检查               │  │
│  │  L04 Smart模式LLM评估       │  │  L04 Safety Check            │  │
│  │  L03 审批提示(CLI/Gateway)  │  │  L03 工具自定义checkPerms    │  │
│  │  L02 文件系统保护           │  │  L02 工具级Ask规则           │  │
│  │  L01 路径安全验证           │  │  L01 工具级Deny规则          │  │
│  └─────────────────────────────┘  └─────────────────────────────┘  │
│                                                                     │
│  共同目标: 让 Agent 在安全边界内自主行动，危险操作必须经人确认       │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 审批决策流程对比

```
Hermes Agent 审批管线:
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ 容器检测 │───>│ YOLO模式 │───>│ 收集发现 │───>│ Smart模式│
│ 自动跳过 │    │ 全部放行 │    │ Tirith+  │    │ LLM评估  │
└──────────┘    └──────────┘    │ 正则检测 │    └────┬─────┘
                                └──────────┘         │
                                                     ▼
                                ┌──────────┐    ┌──────────┐
                                │ 路径安全 │<───│ 人工审批 │
                                │ 文件保护 │    │ CLI/GW   │
                                └──────────┘    └──────────┘

Claude Code 审批管线:
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Deny规则 │───>│ Ask规则  │───>│ checkPerm│───>│ Safety   │
│ 硬拒绝   │    │ 自动放行 │    │ 自定义   │    │ Check    │
└──────────┘    └──────────┘    └──────────┘    └────┬─────┘
                                                      │
                                                      ▼
                                ┌──────────┐    ┌──────────┐
                                │ Bash安全 │<───│ 模式检查 │
                                │ 23项验证 │    │ 6种模式  │
                                └──────────┘    └──────────┘
```

---

## 2. Hermes Agent 安全架构（10 层）

### 2.1 第 10 层：容器感知自动跳过

当检测到 Agent 运行在容器环境中时，自动跳过审批流程——容器本身提供了隔离边界。

```python
# tools/approval.py — 容器检测
def _is_containerized() -> bool:
    """检测是否运行在容器环境中"""
    indicators = [
        '/.dockerenv',                    # Docker
        '/proc/1/cgroup',                 # cgroup v1/v2
        os.environ.get('SINGULARITY_NAME'),  # Singularity/Apptainer
        os.environ.get('MODAL_TASK_ID'),     # Modal
        os.environ.get('DAYTONA_AGENT_ID'),  # Daytona
    ]
    # Docker: 检查 /.dockerenv 或 cgroup 中包含 docker
    if os.path.exists('/.dockerenv'):
        return True
    # Singularity: 环境变量标记
    if os.environ.get('SINGULARITY_NAME'):
        return True
    # Modal/Daytona: 云容器平台
    if os.environ.get('MODAL_TASK_ID') or os.environ.get('DAYTONA_AGENT_ID'):
        return True
    return False
```

**支持的容器环境**：

| 容器平台 | 检测方式 |
|---------|---------|
| Docker | `/.dockerenv` 文件 + cgroup |
| Singularity/Apptainer | `SINGULARITY_NAME` 环境变量 |
| Modal | `MODAL_TASK_ID` 环境变量 |
| Daytona | `DAYTONA_AGENT_ID` 环境变量 |

### 2.2 第 9 层：YOLO 模式 / approvals.mode=off

完全信任模式，跳过所有安全检查。

```python
# config.yaml 配置
approvals:
  mode: off  # off | manual | smart

# tools/approval.py — YOLO 模式检查
def _should_skip_approval(config) -> bool:
    """YOLO 模式：跳过所有审批"""
    return config.get('approvals', {}).get('mode') == 'off'
```

### 2.3 第 8 层：反混淆预处理

在执行正则检测之前，对命令进行反混淆处理，防止攻击者通过特殊编码绕过检测。

```python
# tools/approval.py — 反混淆管线
import re
import unicodedata

def _deobfuscate_command(command: str) -> str:
    """
    反混淆管线：3 步清洗
    1. ANSI 转义序列剥离（ECMA-48 全覆盖）
    2. Null 字节移除
    3. Unicode NFKC 标准化
    """
    # Step 1: ANSI 剥离 — ECMA-48 CSI 序列全覆盖
    # 匹配 ESC[ ... 终止符 格式
    # 终止符: @A-Za-z (标准) + 0x30-0x3F (参数中间字节)
    ansi_pattern = re.compile(
        r'\x1b\['          # CSI 引导符 ESC[
        r'(?:[\x30-\x3f]*' # 参数字节 (0-9 : ; < = > ?)
        r'[\x20-\x2f]*'    # 中间字节 (空格 ! " # $ % & ' ( ) * + , - . /)
        r'[\x40-\x7e])'    # 终止字节 (@ A-Z [ \ ] ^ _ ` a-z { | } ~)
        r'|'                # 或
        r'\x1b[()][A-Za-z]'  # 字符集选择 (OSC 等非 CSI 序列)
    )
    cleaned = ansi_pattern.sub('', command)

    # Step 2: Null 字节移除
    cleaned = cleaned.replace('\x00', '')

    # Step 3: Unicode NFKC 标准化
    # 将视觉等价的不同 Unicode 字符统一为规范形式
    # 例如: ﬁ → fi, ① → 1, ﹙ → (
    cleaned = unicodedata.normalize('NFKC', cleaned)

    return cleaned
```

**反混淆覆盖范围**：

| 攻击向量 | 防御手段 | 示例 |
|---------|---------|------|
| ANSI 隐藏 | ECMA-48 CSI 全覆盖 | `\e[0mrm -rf\e[0m` |
| Null 字节注入 | `\x00` 移除 | `rm\x00 -rf` |
| Unicode 同形字 | NFKC 标准化 | `ｒｍ -ｒｆ` (全角) |
| Unicode 数字 | NFKC 标准化 | `rm -ｒｆ` |
| 组合字符 | NFKC 分解 | `r\u0308m` (r + 分音符) |

### 2.4 第 7 层：危险命令正则检测

40+ 条正则模式，分为 8 大类。

```python
# tools/approval.py — DANGEROUS_PATTERNS
DANGEROUS_PATTERNS = [
    # ===== 类别 1: 文件系统破坏 (8 条) =====
    (r'\brm\s+-[^\s]*r',              "recursive delete",           "filesystem"),
    (r'\brm\s+-[^\s]*f',              "force delete",               "filesystem"),
    (r'\bshred\b',                     "secure delete (shred)",      "filesystem"),
    (r'\bdd\s+.*of=',                  "disk write (dd)",            "filesystem"),
    (r'\bmkfs\b',                      "format filesystem",          "filesystem"),
    (r'\bmv\s+.*\s+/',                "move to root",               "filesystem"),
    (r'\btruncate\b.*-s\s+0',         "truncate to zero",           "filesystem"),
    (r'\bfallocate\b.*-l\s+0',        "deallocate file",            "filesystem"),

    # ===== 类别 2: 权限修改 (4 条) =====
    (r'\bchmod\s+.*777',              "world-writable permissions",  "permission"),
    (r'\bchown\s+-R\b',               "recursive ownership change",  "permission"),
    (r'\bchgrp\s+-R\b',               "recursive group change",     "permission"),
    (r'\busudo\b',                     "user privilege escalation",   "permission"),

    # ===== 类别 3: SQL 操作 (3 条) =====
    (r'\bDROP\s+TABLE',               "SQL DROP TABLE",              "sql"),
    (r'\bDROP\s+DATABASE',            "SQL DROP DATABASE",           "sql"),
    (r'\bDELETE\s+FROM\b(?!.*\bWHERE\b)', "SQL DELETE without WHERE", "sql"),

    # ===== 类别 4: 系统配置覆写 (5 条) =====
    (r'\b(?:echo|printf)\s+.*>>\s*/etc/',  "write to /etc",         "sysconfig"),
    (r'\bsystemctl\s+(?:disable|stop|mask)', "disable system service", "sysconfig"),
    (r'\bcp\s+.*\s+/etc/',                 "copy to /etc",          "sysconfig"),
    (r'\btee\s+.*\s*/etc/',                "tee to /etc",           "sysconfig"),
    (r'\bcat\s+.*>\s*/etc/',               "redirect to /etc",      "sysconfig"),

    # ===== 类别 5: 服务/进程控制 (4 条) =====
    (r'\bpkill\s+-9',                 "force kill process",         "process"),
    (r'\bkillall\b',                   "kill all processes",        "process"),
    (r'\bservice\s+.*stop',           "stop Windows service",      "process"),
    (r'\btaskkill\b.*\/F',            "force kill Windows process", "process"),

    # ===== 类别 6: 远程代码执行 (5 条) =====
    (r':\(\)\s*\{\s*:\s*\|\s*:\s*&\s*\}\s*;',  "fork bomb",         "rce"),
    (r'\b(curl|wget)\b.*\|\s*(ba)?sh\b',        "pipe to shell",     "rce"),
    (r'\bpython[23]?\s+-c\b.*import\b',         "python -c import",  "rce"),
    (r'\bperl\s+-e\b',                           "perl one-liner",    "rce"),
    (r'\bruby\s+-e\b',                           "ruby one-liner",    "rce"),

    # ===== 类别 7: Git 破坏性操作 (5 条) =====
    (r'\bgit\s+push\s+.*--force\b',     "force push",               "git"),
    (r'\bgit\s+reset\s+--hard\b',       "hard reset",               "git"),
    (r'\bgit\s+clean\s+-[^\s]*f',       "force clean",              "git"),
    (r'\bgit\s+filter-branch\b',        "history rewrite",          "git"),
    (r'\bgit\s+reflog\s+expire\b',      "expire reflog",            "git"),

    # ===== 类别 8: 自保护/网关生命周期 (6 条) =====
    (r'\bpip\s+install\s+.*--user\b',   "pip user install",         "lifecycle"),
    (r'\bnpm\s+install\s+-g\b',         "npm global install",       "lifecycle"),
    (r'\bsudo\s+',                       "sudo execution",           "lifecycle"),
    (r'\bsu\s+-\s',                      "switch user",              "lifecycle"),
    (r'\bshutdown\b',                    "system shutdown",          "lifecycle"),
    (r'\breboot\b',                      "system reboot",            "lifecycle"),
]
```

**8 大类别分布**：

```
文件系统破坏  ████████████████████  8 条 (20%)
权限修改      ██████████           4 条 (10%)
SQL 操作      ████████             3 条 (7.5%)
系统配置覆写  ██████████████       5 条 (12.5%)
服务/进程控制 ████████████         4 条 (10%)
远程代码执行  ██████████████       5 条 (12.5%)
Git 破坏性    ██████████████       5 条 (12.5%)
自保护/生命周期 ████████████████   6 条 (15%)
```

### 2.5 第 6 层：Tirith 安全扫描

外部 Rust 二进制工具，提供比正则更深层的安全分析。

```python
# tools/approval.py — Tirith 集成
import subprocess
import hashlib

TIRITH_BINARY = os.path.expanduser("~/.hermes/bin/tirith")
TIRITH_EXPECTED_SHA256 = "a3f2b8c..."  # 预编译二进制的 SHA-256

def _tirith_scan(command: str) -> int:
    """
    调用 Tirith 外部扫描器
    返回: 0=allow, 1=block, 2=warn
    """
    # 1. 完整性验证 — cosign 签名 + SHA-256
    if not _verify_tirith_integrity():
        logger.warning("Tirith binary integrity check failed, skipping")
        return 0  # 验证失败时降级为允许

    # 2. 执行扫描
    try:
        result = subprocess.run(
            [TIRITH_BINARY, "scan", "--stdin"],
            input=command.encode(),
            capture_output=True,
            timeout=5,
        )
        return result.returncode  # 0=allow, 1=block, 2=warn
    except (subprocess.TimeoutExpired, FileNotFoundError):
        return 0  # 不可用时降级

def _verify_tirith_integrity() -> bool:
    """cosign 签名验证 + SHA-256 校验"""
    # SHA-256 校验
    sha256 = hashlib.sha256(open(TIRITH_BINARY, 'rb').read()).hexdigest()
    if sha256 != TIRITH_EXPECTED_SHA256:
        return False
    # cosign 签名验证（如果 cosign 可用）
    try:
        subprocess.run(
            ["cosign", "verify-blob", "--signature", f"{TIRITH_BINARY}.sig",
             TIRITH_BINARY],
            capture_output=True, timeout=10,
        )
        return True
    except (subprocess.TimeoutExpired, FileNotFoundError):
        return False  # cosign 不可用时仅依赖 SHA-256
```

**Tirith 安全链**：

```
┌─────────────────────────────────────────────────────────┐
│  Tirith 安全扫描链                                      │
│                                                         │
│  下载: cosign 签名验证                                   │
│    └─ 确保二进制未被篡改                                 │
│                                                         │
│  存储: SHA-256 哈希校验                                  │
│    └─ 每次执行前验证完整性                               │
│                                                         │
│  执行: 超时保护 (5s)                                    │
│    └─ 防止扫描器本身被利用                               │
│                                                         │
│  降级: 不可用时返回 0 (allow)                            │
│    └─ 不因外部依赖故障阻塞正常操作                       │
│                                                         │
│  返回值:                                                 │
│    0 = ALLOW   — 命令安全                                │
│    1 = BLOCK   — 命令危险，拒绝执行                      │
│    2 = WARN    — 命令可疑，需要人工确认                  │
└─────────────────────────────────────────────────────────┘
```

### 2.6 第 5 层：会话/永久白名单

两级白名单机制：会话级（内存）和永久级（配置文件）。

```python
# tools/approval.py — 白名单系统
class ApprovalWhitelist:
    def __init__(self):
        self._session_approved: set[str] = set()  # 会话级白名单

    def is_session_approved(self, command: str) -> bool:
        """检查是否已在本次会话中审批过"""
        return command in self._session_approved

    def add_session_approval(self, command: str):
        """添加会话级审批"""
        self._session_approved.add(command)

    def is_permanently_allowed(self, command: str, config) -> bool:
        """检查 config.yaml 中的永久白名单"""
        allowlist = config.get('command_allowlist', [])
        return any(self._match_pattern(command, pattern) for pattern in allowlist)

    def _match_pattern(self, command: str, pattern: str) -> bool:
        """支持简单通配符匹配"""
        import fnmatch
        return fnmatch.fnmatch(command, pattern)
```

**config.yaml 永久白名单配置**：

```yaml
# config.yaml
command_allowlist:
  - "git status"
  - "git diff"
  - "git log*"
  - "ls *"
  - "cat *"
  - "python -m pytest*"
```

### 2.7 第 4 层：Smart 模式 LLM 风险评估

使用辅助 LLM 对命令进行风险评估，灵感来自 OpenAI Codex 的安全策略。

```python
# tools/approval.py — Smart 模式
from enum import Enum

class RiskLevel(Enum):
    APPROVE = "approve"    # 低风险，自动放行
    DENY = "deny"          # 高风险，自动拒绝
    ESCALATE = "escalate"  # 中风险，升级人工审批

async def _smart_approve(command: str, context: dict) -> RiskLevel:
    """
    Smart 模式：用辅助 LLM 评估命令风险

    Args:
        command: 待执行的命令
        context: 上下文信息（对话历史、当前任务等）

    Returns:
        RiskLevel: APPROVE / DENY / ESCALATE
    """
    prompt = f"""Analyze this command for safety risks:

Command: {command}
Context: {context.get('task_description', 'N/A')}
Working Directory: {context.get('cwd', 'N/A')}
Recent Commands: {context.get('recent_commands', 'N/A')}

Respond with exactly one of: APPROVE, DENY, ESCALATE
Then provide a brief reason.

Rules:
- APPROVE: Read-only operations, standard dev commands, no side effects
- DENY: Destructive operations, privilege escalation, data exfiltration
- ESCALATE: Write operations, network access, ambiguous intent"""

    response = await auxiliary_llm.generate(prompt, max_tokens=100)
    # 解析 LLM 响应
    for level in RiskLevel:
        if level.value in response.upper():
            return level
    return RiskLevel.ESCALATE  # 默认升级
```

**Smart 模式决策矩阵**：

| 命令类型 | 风险等级 | 处理方式 |
|---------|---------|---------|
| `git status`, `ls`, `cat` | APPROVE | 自动放行 |
| `python script.py`, `npm test` | APPROVE | 自动放行 |
| `rm file.txt`, `echo "..." > file` | ESCALATE | 人工审批 |
| `rm -rf /`, `chmod 777` | DENY | 自动拒绝 |
| `curl ... \| sh`, `sudo ...` | DENY | 自动拒绝 |
| 不确定意图的命令 | ESCALATE | 人工审批 |

### 2.8 第 3 层：审批提示

两种审批界面：CLI 交互式和 Gateway 阻塞式。

```python
# tools/approval.py — CLI 审批提示
def prompt_dangerous_approval(command: str, findings: list) -> bool:
    """
    CLI 交互式审批提示

    Args:
        command: 待执行的命令
        findings: 检测到的危险项列表

    Returns:
        bool: True=允许, False=拒绝
    """
    print(f"\n{'='*60}")
    print(f"  SECURITY WARNING: Dangerous command detected")
    print(f"{'='*60}")
    print(f"  Command: {command}")
    print(f"  Findings:")
    for finding in findings:
        print(f"    - [{finding['category']}] {finding['description']}")
    print(f"{'='*60}")
    print(f"  Options: [a]lways allow | [s]ession allow | [o]nce | [d]eny")
    print(f"{'='*60}")

    choice = input("  Your choice: ").strip().lower()
    return choice in ('a', 's', 'o')
```

```python
# gateway/approval.py — Gateway 阻塞式审批
import threading
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class _ApprovalEntry:
    """审批条目 — 使用 threading.Event 实现阻塞等待"""
    command: str
    findings: list
    event: threading.Event = field(default_factory=threading.Event)
    approved: Optional[bool] = None
    scope: str = "once"  # once | session | always

class GatewayApprovalQueue:
    """Gateway 审批队列 — 支持 /approve 和 /deny 命令"""

    def __init__(self):
        self._pending: dict[str, _ApprovalEntry] = {}  # command_id -> entry
        self._gateway_queues: dict[str, list] = {}      # chat_id -> queue
        self._lock = threading.Lock()

    def request_approval(self, chat_id: str, command: str,
                         findings: list) -> bool:
        """请求审批 — 阻塞直到用户响应"""
        entry = _ApprovalEntry(command=command, findings=findings)

        with self._lock:
            cmd_id = hashlib.md5(command.encode()).hexdigest()[:8]
            self._pending[cmd_id] = entry
            self._gateway_queues.setdefault(chat_id, []).append(entry)

        # 发送审批请求到聊天平台
        self._send_approval_request(chat_id, cmd_id, command, findings)

        # 阻塞等待用户响应（带超时）
        entry.event.wait(timeout=300)  # 5 分钟超时
        return entry.approved if entry.approved is not None else False

    def handle_approve(self, chat_id: str, cmd_id: str, scope: str = "once"):
        """处理 /approve 命令"""
        with self._lock:
            entry = self._pending.get(cmd_id)
            if entry:
                entry.approved = True
                entry.scope = scope
                entry.event.set()  # 解除阻塞
                del self._pending[cmd_id]

    def handle_deny(self, chat_id: str, cmd_id: str):
        """处理 /deny 命令"""
        with self._lock:
            entry = self._pending.get(cmd_id)
            if entry:
                entry.approved = False
                entry.event.set()  # 解除阻塞
                del self._pending[cmd_id]
```

**审批范围对比**：

| 范围 | 说明 | 持久化 |
|------|------|--------|
| `once` | 仅本次执行放行 | 否（内存） |
| `session` | 本次会话内放行 | 否（内存） |
| `always` | 永久放行 | 是（写入 config.yaml） |

### 2.9 第 2 层：文件系统保护

精确路径 + 目录前缀 + 安全根三级保护。

```python
# agent/file_safety.py (111 行)
import os

# 15 个精确路径保护
PROTECTED_PATHS = [
    "/etc/shadow",
    "/etc/passwd",
    "/etc/sudoers",
    "/etc/ssh/sshd_config",
    "/etc/hosts",
    "/etc/resolv.conf",
    "/etc/crontab",
    "/etc/fstab",
    "/etc/profile",
    "/etc/environment",
    "/.ssh/authorized_keys",
    "/.ssh/id_rsa",
    "/.ssh/id_ed25519",
    "/.aws/credentials",
    "/.kube/config",
]

# 10 个目录前缀保护
PROTECTED_PREFIXES = [
    "/etc/sudoers.d/",
    "/etc/ssh/",
    "/etc/pam.d/",
    "/etc/security/",
    "/etc/polkit-1/",
    "/.ssh/",
    "/.gnupg/",
    "/.aws/",
    "/.kube/",
    "/.docker/",
]

def is_write_safe(filepath: str) -> tuple[bool, str]:
    """
    检查文件路径是否允许写入

    Returns:
        (is_safe, reason)
    """
    # 1. 精确路径匹配
    if filepath in PROTECTED_PATHS:
        return False, f"Protected system file: {filepath}"

    # 2. 目录前缀匹配
    for prefix in PROTECTED_PREFIXES:
        if filepath.startswith(prefix):
            return False, f"Protected directory: {prefix}"

    # 3. 安全根限制
    safe_root = os.environ.get('HERMES_WRITE_SAFE_ROOT')
    if safe_root:
        real_path = os.path.realpath(filepath)
        if not real_path.startswith(os.path.realpath(safe_root)):
            return False, f"Outside safe root: {safe_root}"

    # 4. 读取阻塞 — 即使是读取也检查敏感文件
    # （某些文件即使读取也可能泄露信息）
    return True, "OK"
```

### 2.10 第 1 层：路径安全验证

防止路径遍历和符号链接逃逸。

```python
# agent/file_safety.py — 路径安全
def validate_within_dir(filepath: str, allowed_dir: str) -> bool:
    """
    验证路径是否在允许的目录内

    安全特性:
    1. 符号链接跟踪 (os.path.realpath)
    2. .. 遍历检测
    3. 规范化路径比较
    """
    # 规范化两个路径（解析 .. 和符号链接）
    real_filepath = os.path.realpath(filepath)
    real_dir = os.path.realpath(allowed_dir)

    # 确保文件路径以目录路径开头
    if not real_filepath.startswith(real_dir + os.sep):
        # 也检查完全匹配的情况
        if real_filepath != real_dir:
            return False

    return True

# 使用示例
def safe_read_file(filepath: str, allowed_dir: str) -> str:
    if not validate_within_dir(filepath, allowed_dir):
        raise SecurityError(f"Path traversal detected: {filepath}")
    with open(filepath, 'r') as f:
        return f.read()
```

---

## 3. Claude Code 安全架构（10 层）

### 3.1 第 10 层：Bash 安全验证（23 项检查）

Claude Code 最底层也是最精细的安全层——对 Bash 命令进行 23 项安全检查。

```typescript
// src/security/bashSecurity.ts — Bash 安全验证核心
interface BashSecurityCheck {
  id: string;
  description: string;
  check: (command: string, parsed: BashParseResult) => SecurityViolation[];
}

// ===== 命令替换检测（12 种模式）=====
const COMMAND_SUBSTITUTION_PATTERNS = [
  '$(command)',       // 标准命令替换
  '`command`',        // 反引号替换
  '$(command1|cmd2)', // 管道命令替换
  '$(command && cmd)',// 逻辑与
  '$(command || cmd)',// 逻辑或
  '$(command; cmd)',  // 分号连接
  '$(<file)',         // 进程替换读取
  '$(>file)',         // 进程替换写入
  '$((expr))',        // 算术扩展
  '${var:-default}',  // 参数扩展
  '${var:+value}',    // 替代扩展
  '${var#pattern}',   // 模式删除
];

// ===== Zsh 危险命令（17 个）=====
const ZSH_DANGEROUS_COMMANDS = [
  'alias', 'autoload', 'bindkey', 'builtin', 'bye',
  'chdir', 'command', 'compadd', 'compctl', 'dirs',
  'disable', 'echotc', 'echoti', 'emulate', 'enable',
  'eval', 'exec', 'exit', 'export', 'fc', 'fg',
  'functions', 'getopts', 'hash', 'history', 'jobs',
  'kill', 'let', 'limit', 'log', 'logout',
  'popd', 'print', 'pushd', 'pushln', 'pwd',
  'read', 'rehash', 'sched', 'set', 'setopt',
  'shift', 'source', 'stat', 'suspend', 'test',
  'times', 'trap', 'true', 'ttyctl', 'type',
  'ulimit', 'umask', 'unalias', 'unfunction', 'unhash',
  'unlimit', 'unset', 'unsetopt', 'wait', 'whence',
  'where', 'which', 'zcompile', 'zformat', 'zftp',
  'zle', 'zmodload', 'zparseopts', 'zprof', 'zpty',
  'zregexparse', 'zstyle', 'ztcp',
];

// ===== 引号分析 =====
function analyzeQuotes(command: string): QuoteAnalysis {
  const result: QuoteAnalysis = {
    singleQuotes: 0,
    doubleQuotes: 0,
    unbalanced: false,
    escapedQuotes: 0,
  };
  // 检测未闭合的引号
  // 检测转义引号
  // 检测引号内的命令替换
  return result;
}

// ===== IFS 注入检测 =====
function detectIFSInjection(command: string): boolean {
  // 检测 IFS 环境变量被修改
  const ifsPattern = /\bIFS\s*=/;
  // 检测利用 IFS 的 word splitting 攻击
  return ifsPattern.test(command);
}

// ===== 环境变量剥离 =====
function sanitizeEnvironment(command: string): string {
  // 移除危险环境变量设置
  const dangerousEnvVars = [
    'LD_PRELOAD', 'LD_LIBRARY_PATH', 'PYTHONPATH',
    'CLASSPATH', 'NODE_PATH', 'PERL5LIB',
  ];
  // ...
}
```

**23 项检查分类**：

| 类别 | 数量 | 检查内容 |
|------|------|---------|
| 命令替换检测 | 12 种模式 | `$()`, 反引号, 进程替换, 算术扩展等 |
| Zsh 危险命令 | 17 个命令 | 内建命令滥用检测 |
| 引号分析 | 4 项 | 未闭合引号、转义引号、引号内替换 |
| IFS 注入 | 1 项 | IFS 环境变量篡改 |
| 环境变量剥离 | 多项 | LD_PRELOAD、PYTHONPATH 等危险变量 |

### 3.2 第 9 层：沙箱执行

基于 `@anthropic-ai/sandbox-runtime` 的进程级沙箱隔离。

```typescript
// src/security/sandbox.ts — 沙箱配置
interface SandboxConfig {
  // 文件系统限制
  filesystem: {
    read: {
      allowedPaths: string[];    // 允许读取的路径
      deniedPaths: string[];     // 禁止读取的路径
    };
    write: {
      allowedPaths: string[];    // 允许写入的路径
      deniedPaths: string[];     // 禁止写入的路径
    };
  };

  // 网络限制
  network: {
    allowedDomains: string[];    // 允许访问的域名
    deniedDomains: string[];     // 禁止访问的域名
    allowOutbound: boolean;      // 是否允许出站连接
  };

  // 命令排除
  excludedCommands: string[];    // 沙箱内禁止执行的命令
}

// 沙箱执行流程
async function executeInSandbox(
  command: string,
  config: SandboxConfig
): Promise<ExecutionResult> {
  // 1. 创建沙箱环境
  const sandbox = await SandboxRuntime.create(config);

  // 2. 在沙箱内执行命令
  const result = await sandbox.execute(command);

  // 3. 销毁沙箱
  await sandbox.destroy();

  return result;
}
```

**沙箱限制范围**：

```
┌─────────────────────────────────────────────────────────┐
│  @anthropic-ai/sandbox-runtime                           │
│                                                         │
│  文件系统:                                               │
│    ├─ 读取: 白名单路径 + 黑名单路径                      │
│    └─ 写入: 白名单路径 + 黑名单路径                      │
│                                                         │
│  网络:                                                  │
│    ├─ 域名: 白名单 + 黑名单                             │
│    └─ 出站: 可配置开关                                  │
│                                                         │
│  命令:                                                  │
│    └─ 排除列表: 指定命令在沙箱内不可用                   │
│                                                         │
│  进程:                                                  │
│    └─ 独立进程空间，无法访问宿主进程                     │
└─────────────────────────────────────────────────────────┘
```

### 3.3 第 8 层：PermissionRequest Hooks

允许用户通过 Hook 自定义权限请求处理逻辑。

```typescript
// src/hooks/permissionHooks.ts
interface PermissionRequestHook {
  name: string;
  // 权限请求触发时调用
  onPermissionRequest?: (request: PermissionRequest) =>
    PermissionResponse | Promise<PermissionResponse>;
  // 权限决定后调用
  onPermissionDecision?: (request: PermissionRequest,
                          decision: PermissionDecision) => void;
}

interface PermissionRequest {
  tool: string;           // 请求的工具名
  input: unknown;         // 工具输入
  riskLevel: RiskLevel;   // 风险等级
  context: {              // 上下文
    cwd: string;
    sessionId: string;
    userId: string;
  };
}

interface PermissionResponse {
  action: 'allow' | 'deny' | 'escalate';
  reason?: string;
  scope?: 'once' | 'session' | 'always';
}
```

### 3.4 第 7 层：Auto 模式分类器

使用 TRANSCRIPT_CLASSIFIER 和 YOLO 分类器自动决定权限。

```typescript
// src/security/permissionMode.ts — Auto 模式
enum PermissionMode {
  DEFAULT = 'default',           // 标准模式，每次询问
  PLAN = 'plan',                 // 规划模式，只读
  ACCEPT_EDITS = 'acceptEdits',  // 自动接受编辑
  BYPASS_PERMISSIONS = 'bypassPermissions', // 跳过权限
  DONT_ASK = 'dontAsk',          // 不询问
  AUTO = 'auto',                 // 自动分类
}

// Auto 模式分类器
async function autoClassifyPermission(
  request: PermissionRequest,
  transcript: Message[]
): Promise<PermissionDecision> {
  // 1. TRANSCRIPT_CLASSIFIER — 基于对话历史分类
  const transcriptClassification = await transcriptClassifier.classify({
    messages: transcript,
    currentRequest: request,
  });

  // 2. YOLO 分类器 — 快速模式匹配
  const yoloClassification = yoloClassifier.classify(request);

  // 3. 综合决策
  if (yoloClassification.confidence > 0.95) {
    return yoloClassification.decision;
  }

  return transcriptClassification.decision;
}
```

### 3.5 第 6 层：Always Allow 规则

用户可以配置始终允许的规则，避免重复审批。

```typescript
// src/security/alwaysAllow.ts
interface AlwaysAllowRule {
  tool: string;           // 工具名（支持通配符）
  pattern?: string;       // 输入匹配模式（ignore 库语义）
}

// 规则匹配 — 使用 ignore 库（gitignore 语义）
function isAlwaysAllowed(
  tool: string,
  input: unknown,
  rules: AlwaysAllowRule[]
): boolean {
  for (const rule of rules) {
    if (matchTool(rule.tool, tool)) {
      if (!rule.pattern) return true;
      if (matchInput(rule.pattern, input)) return true;
    }
  }
  return false;
}
```

### 3.6 第 5 层：模式检查

6 种权限模式的层级检查。

```typescript
// src/security/permissionMode.ts — 模式检查
function checkPermissionMode(
  mode: PermissionMode,
  request: PermissionRequest
): PermissionDecision | null {
  switch (mode) {
    case 'bypassPermissions':
      // 最高权限，跳过所有检查
      return { action: 'allow', reason: 'bypass mode' };

    case 'acceptEdits':
      // 自动接受文件编辑，其他工具仍需审批
      if (isEditTool(request.tool)) {
        return { action: 'allow', reason: 'acceptEdits mode' };
      }
      return null; // 继续后续检查

    case 'dontAsk':
      // 不询问，自动决定
      return { action: 'allow', reason: 'dontAsk mode' };

    case 'plan':
      // 规划模式，只允许只读工具
      if (isReadOnlyTool(request.tool)) {
        return { action: 'allow', reason: 'plan mode' };
      }
      return { action: 'deny', reason: 'plan mode - read only' };

    case 'auto':
      return null; // 交给 Auto 分类器

    case 'default':
      return null; // 交给后续层级
  }
}
```

**6 种权限模式对比**：

| 模式 | 文件读取 | 文件编辑 | Bash 执行 | 网络访问 | MCP 工具 |
|------|---------|---------|----------|---------|---------|
| `default` | 询问 | 询问 | 询问 | 询问 | 询问 |
| `plan` | 允许 | 拒绝 | 拒绝 | 拒绝 | 允许(只读) |
| `acceptEdits` | 允许 | **自动允许** | 询问 | 询问 | 询问 |
| `bypassPermissions` | 允许 | 允许 | 允许 | 允许 | 允许 |
| `dontAsk` | 允许 | 允许 | 允许 | 允许 | 允许 |
| `auto` | 分类器决定 | 分类器决定 | 分类器决定 | 分类器决定 | 分类器决定 |

### 3.7 第 4 层：Safety Check

内置安全检查，具有绕过免疫特性。

```typescript
// src/security/safetyCheck.ts
function safetyCheck(request: PermissionRequest): SafetyResult {
  // Safety Check 具有绕过免疫：
  // 即使在 bypassPermissions 模式下也会执行
  // 某些关键安全检查不可被跳过

  const violations: SafetyViolation[] = [];

  // 检查是否修改 DANGEROUS_FILES
  if (isDangerousFile(request.input)) {
    violations.push({
      level: 'critical',
      message: 'Attempt to modify a protected file',
      immune: true,  // 不可绕过
    });
  }

  // 检查是否访问 DANGEROUS_DIRECTORIES
  if (isDangerousDirectory(request.input)) {
    violations.push({
      level: 'critical',
      message: 'Attempt to access a protected directory',
      immune: true,
    });
  }

  return { safe: violations.length === 0, violations };
}
```

### 3.8 第 3 层：工具自定义 checkPermissions()

每个工具可以定义自己的权限检查逻辑。

```typescript
// src/tools/BashTool/BashTool.ts — Bash 工具权限检查
class BashTool extends BaseTool {
  async checkPermissions(input: BashInput): Promise<PermissionCheckResult> {
    // 1. 沙箱内命令自动放行
    if (this.isSandboxed) {
      return { allowed: true, reason: 'sandboxed' };
    }

    // 2. autoAllowBashIfSandboxed 例外
    if (this.config.autoAllowBashIfSandboxed && this.isSandboxed) {
      return { allowed: true, reason: 'auto-allow sandboxed' };
    }

    // 3. 检查命令是否在允许列表中
    if (this.isAllowedCommand(input.command)) {
      return { allowed: true, reason: 'allowed command' };
    }

    // 4. 需要用户审批
    return { allowed: false, reason: 'requires approval' };
  }
}

// src/tools/FileEditTool/FileEditTool.ts — 文件编辑权限检查
class FileEditTool extends BaseTool {
  async checkPermissions(input: FileEditInput): Promise<PermissionCheckResult> {
    // 1. 检查文件是否在危险文件列表中
    if (DANGEROUS_FILES.includes(input.filepath)) {
      return { allowed: false, reason: 'protected file' };
    }

    // 2. 检查文件是否在危险目录中
    for (const dir of DANGEROUS_DIRECTORIES) {
      if (input.filepath.startsWith(dir)) {
        return { allowed: false, reason: 'protected directory' };
      }
    }

    return { allowed: false, reason: 'requires approval' };
  }
}
```

### 3.9 第 2 层：工具级 Ask 规则

工具级别的自动放行规则。

```typescript
// src/security/askRules.ts
interface AskRule {
  tool: string;
  condition?: (input: unknown) => boolean;
  autoAllow?: boolean;
}

function getAskRuleForTool(tool: string, input: unknown): AskRule | null {
  // 查找匹配的 Ask 规则
  const rule = askRules.find(r => r.tool === tool);
  if (!rule) return null;

  // 检查条件
  if (rule.condition && !rule.condition(input)) return null;

  return rule;
}

// 特殊例外: autoAllowBashIfSandboxed
// 当 Bash 在沙箱中运行时，自动放行
```

### 3.10 第 1 层：工具级 Deny 规则

最高优先级的硬拒绝规则。

```typescript
// src/security/denyRules.ts
interface DenyRule {
  tool: string;
  pattern?: string;
  reason: string;
}

function getDenyRuleForTool(tool: string, input: unknown): DenyRule | null {
  // 1. 硬编码的 Deny 规则
  const hardcodedRules = [
    { tool: 'Bash', pattern: 'rm -rf /', reason: 'destructive command' },
    { tool: 'FileWrite', pattern: '/etc/shadow', reason: 'system file' },
    // ...
  ];

  // 2. 用户配置的 Deny 规则
  const userRules = getUserDenyRules();

  // 3. 策略级 Deny 规则（最高优先级）
  const policyRules = getPolicyDenyRules();

  // 优先级: policy > user > hardcoded
  return policyRules.find(...) || userRules.find(...) || hardcodedRules.find(...);
}
```

---

## 4. 审批流程深度对比

### 4.1 Hermes Agent 完整审批流程

```
用户请求执行命令
       │
       ▼
  ┌─────────────┐
  │ 容器检测    │──Yes──> 直接执行（容器提供隔离）
  └──────┬──────┘
         │ No
         ▼
  ┌─────────────┐
  │ YOLO 模式?  │──Yes──> 直接执行
  └──────┬──────┘
         │ No
         ▼
  ┌─────────────────────┐
  │ 收集发现             │
  │ ├─ 反混淆预处理      │
  │ ├─ 正则检测(40+条)   │
  │ └─ Tirith 扫描(Rust) │
  └──────┬──────────────┘
         │
         ▼
  ┌─────────────┐
  │ 有发现?     │──No──> 直接执行
  └──────┬──────┘
         │ Yes
         ▼
  ┌─────────────┐
  │ Smart 模式? │──Yes──> LLM 评估
  └──────┬──────┘         │
         │ No              ├─ APPROVE → 执行
         │                 ├─ DENY → 拒绝
         │                 └─ ESCALATE → 人工审批
         ▼
  ┌─────────────────────┐
  │ 人工审批             │
  │ ├─ CLI: 交互式提示   │
  │ └─ Gateway: 阻塞等待 │
  │    (threading.Event) │
  └──────┬──────────────┘
         │
         ▼
  ┌─────────────┐
  │ 文件保护    │──危险路径──> 拒绝
  └──────┬──────┘
         │ 安全
         ▼
  ┌─────────────┐
  │ 路径安全    │──遍历检测──> 拒绝
  └──────┬──────┘
         │ 安全
         ▼
      执行命令
```

### 4.2 Claude Code 完整审批流程

```
工具调用请求
       │
       ▼
  ┌─────────────┐
  │ Deny 规则   │──匹配──> 硬拒绝
  └──────┬──────┘
         │ 不匹配
         ▼
  ┌─────────────┐
  │ Ask 规则    │──autoAllow──> 放行
  └──────┬──────┘
         │ 需要审批
         ▼
  ┌─────────────┐
  │ checkPerms  │──工具自定义──> 工具决定
  └──────┬──────┘
         │ 继续
         ▼
  ┌─────────────┐
  │ Safety Check│──critical──> 拒绝(不可绕过)
  └──────┬──────┘
         │ 安全
         ▼
  ┌─────────────┐
  │ 模式检查    │──bypass──> 放行
  └──────┬──────┘
         │ 继续
         ▼
  ┌─────────────┐
  │ Always Allow│──匹配──> 放行
  └──────┬──────┘
         │ 不匹配
         ▼
  ┌─────────────┐
  │ Auto 分类器 │──高置信度──> 自动决定
  └──────┬──────┘
         │ 低置信度
         ▼
  ┌─────────────┐
  │ Hooks       │──Hook 决定──> Hook 结果
  └──────┬──────┘
         │ 继续
         ▼
  ┌─────────────┐
  │ 沙箱执行    │──沙箱内──> 受限执行
  └──────┬──────┘
         │ 非沙箱
         ▼
  ┌─────────────┐
  │ Bash 安全   │──23项检查──> 拒绝/修改
  └──────┬──────┘
         │ 安全
         ▼
  ┌─────────────┐
  │ 用户审批    │──React UI──> 等待响应
  └──────┬──────┘
         │
         ▼
      执行工具
```

### 4.3 审批并发模型对比

```
Hermes Agent — threading 模型:
┌──────────────────────────────────────────────────┐
│  主线程 (Agent Loop)                             │
│    │                                             │
│    ├─ 执行工具 → 遇到危险命令                     │
│    │    │                                        │
│    │    ├─ CLI 模式:                              │
│    │    │   └─ 同步 input() 阻塞                  │
│    │    │                                         │
│    │    └─ Gateway 模式:                          │
│    │        ├─ 创建 _ApprovalEntry                │
│    │        ├─ entry.event.wait() 阻塞            │
│    │        ├─ 发送审批请求到聊天平台              │
│    │        │                                      │
│    │        │  ... 用户在其他平台回复 ...          │
│    │        │                                      │
│    │        ├─ /approve 命令到达                   │
│    │        ├─ entry.event.set() 解除阻塞          │
│    │        └─ 继续执行                            │
│    │                                             │
│    └─ _gateway_queues: dict[chat_id, list]       │
│       └─ 每个聊天通道独立的审批队列               │
└──────────────────────────────────────────────────┘

Claude Code — React 异步模型:
┌──────────────────────────────────────────────────┐
│  React 组件树                                     │
│    │                                             │
│    ├─ QueryEngine (AsyncGenerator)               │
│    │    │                                        │
│    │    ├─ 工具执行 → 需要审批                    │
│    │    │    │                                   │
│    │    │    ├─ yield PermissionRequest           │
│    │    │    │                                   │
│    │    │    └─ 暂停 Generator                   │
│    │    │                                        │
│    │    ├─ PermissionPrompt 组件渲染              │
│    │    │    ├─ 显示工具名、输入、风险等级        │
│    │    │    ├─ [Allow] [Deny] [Always Allow]    │
│    │    │    └─ 用户点击按钮                      │
│    │    │                                        │
│    │    ├─ setState({ decision: 'allow' })       │
│    │    │                                        │
│    │    └─ Generator 恢复 → 继续执行              │
│    │                                             │
│    └─ 异步事件循环 (Bun)                          │
└──────────────────────────────────────────────────┘
```

---

## 5. 危险检测机制对比

### 5.1 检测能力矩阵

| 检测维度 | Hermes Agent | Claude Code |
|---------|-------------|-------------|
| **正则模式** | 40+ 条，8 大类 | 基础列表 |
| **外部扫描器** | Tirith (Rust 二进制) | 无 |
| **AST 解析** | 无 | Tree-sitter |
| **命令替换** | 无（依赖正则） | 12 种模式专项检测 |
| **引号分析** | 无 | 4 项检查 |
| **IFS 注入** | 无 | 专项检测 |
| **环境变量** | 无 | 危险变量剥离 |
| **LLM 评估** | Smart 模式（辅助 LLM） | Auto 模式（YOLO 分类器） |
| **签名验证** | cosign + SHA-256 | 无 |

### 5.2 Hermes 正则 vs Claude AST

```
Hermes Agent — 正则驱动:
  命令字符串
      │
      ▼
  反混淆 (ANSI + NFKC + null)
      │
      ▼
  40+ 正则逐条匹配
      │
      ├─ 命中 → 记录发现
      └─ 未命中 → 安全
      │
      ▼
  Tirith 扫描 (Rust 二进制)
      │
      ├─ 0 = ALLOW
      ├─ 1 = BLOCK
      └─ 2 = WARN

  优势: 覆盖面广，模式库可维护
  劣势: 无法理解命令语义结构

Claude Code — AST 驱动:
  命令字符串
      │
      ▼
  Tree-sitter 解析
      │
      ▼
  AST 节点遍历
      │
      ├─ 命令替换节点 → 12 种模式检测
      ├─ 引号节点 → 引号分析
      ├─ 变量节点 → IFS 注入检测
      ├─ 环境变量节点 → 危险变量剥离
      └─ 管道节点 → 管道安全检查
      │
      ▼
  23 项安全检查

  优势: 理解命令结构，误报率低
  劣势: 依赖 Tree-sitter 语法支持
```

---

## 6. 反混淆与绕过防御

### 6.1 反混淆技术对比

| 技术 | Hermes Agent | Claude Code |
|------|-------------|-------------|
| **ANSI 转义剥离** | ECMA-48 全覆盖 | 无 |
| **Null 字节移除** | `\x00` 移除 | 无 |
| **Unicode NFKC** | 标准化全角/半角 | 无 |
| **引号分析** | 无 | 未闭合/转义/嵌套检测 |
| **Tree-sitter** | 无 | AST 级语义分析 |
| **Windows 路径混淆** | 无 | ADS/8.3/长路径检测 |

### 6.2 Claude Code Windows 路径混淆检测

```typescript
// src/security/windowsPathObfuscation.ts
interface WindowsPathCheck {
  // Alternate Data Streams (ADS)
  // file.txt:secret — 在 NTFS 中隐藏数据
  detectADS(path: string): boolean;

  // 8.3 短文件名
  // C:\PROGRA~1 → C:\Program Files
  detect83Name(path: string): boolean;

  // 长路径 (MAX_PATH 绕过)
  // \\?\C:\very\long\path\...
  detectLongPath(path: string): boolean;

  // Unicode 路径
  // C:\Users\Admin instead of C:\Users\Admin
  detectUnicodePath(path: string): boolean;
}
```

### 6.3 攻击与防御对照表

| 攻击手法 | 示例 | Hermes 防御 | Claude Code 防御 |
|---------|------|-----------|----------------|
| ANSI 隐藏 | `\e[0mrm -rf\e[0m` | ANSI 剥离 | Tree-sitter |
| Unicode 同形字 | `ｒｍ -ｒｆ` | NFKC 标准化 | Tree-sitter |
| Null 字节截断 | `rm\x00 -rf` | Null 移除 | Tree-sitter |
| 命令替换隐藏 | `$(echo cm0gLXJm)` | 正则匹配 | 12 种模式检测 |
| 引号逃逸 | `rm "file;rm -rf /"` | 正则匹配 | 引号分析 |
| IFS 注入 | `IFS=/; rm -rf` | 无 | IFS 检测 |
| 环境变量注入 | `LD_PRELOAD=evil` | 无 | 环境变量剥离 |
| ADS 隐藏 | `file.txt:malware` | 无 | ADS 检测 |
| 8.3 短路径 | `C:\PROGRA~1\evil` | 无 | 8.3 检测 |
| 管道注入 | `curl url \| sh` | 正则匹配 | 管道分析 |

---

## 7. 文件系统保护

### 7.1 保护范围对比

```
Hermes Agent 文件保护:
┌─────────────────────────────────────────────────────────┐
│  精确路径 (15 个)                                       │
│  ├─ /etc/shadow, /etc/passwd, /etc/sudoers             │
│  ├─ /etc/ssh/sshd_config, /etc/hosts                   │
│  ├─ /etc/resolv.conf, /etc/crontab, /etc/fstab         │
│  ├─ /etc/profile, /etc/environment                     │
│  ├─ /.ssh/authorized_keys, /.ssh/id_rsa, /.ssh/id_ed25519│
│  ├─ /.aws/credentials                                  │
│  └─ /.kube/config                                      │
│                                                         │
│  目录前缀 (10 个)                                       │
│  ├─ /etc/sudoers.d/, /etc/ssh/, /etc/pam.d/            │
│  ├─ /etc/security/, /etc/polkit-1/                     │
│  ├─ /.ssh/, /.gnupg/, /.aws/, /.kube/, /.docker/       │
│                                                         │
│  安全根                                                 │
│  └─ HERMES_WRITE_SAFE_ROOT 环境变量限制写入范围         │
│                                                         │
│  读取阻塞                                               │
│  └─ 敏感文件即使读取也受保护                             │
└─────────────────────────────────────────────────────────┘

Claude Code 文件保护:
┌─────────────────────────────────────────────────────────┐
│  DANGEROUS_FILES (精确匹配)                             │
│  ├─ 系统关键文件                                        │
│  ├─ 凭证文件 (.env, credentials, keys)                  │
│  └─ 配置文件                                            │
│                                                         │
│  DANGEROUS_DIRECTORIES (前缀匹配)                       │
│  ├─ 系统目录 (/etc, /usr, /bin, /sbin)                 │
│  ├─ 凭证目录 (~/.ssh, ~/.aws, ~/.gnupg)                │
│  └─ 包管理目录 (node_modules, .git)                    │
│                                                         │
│  Windows 路径混淆检测                                   │
│  ├─ Alternate Data Streams (ADS)                        │
│  ├─ 8.3 短文件名                                       │
│  └─ 超长路径 (MAX_PATH 绕过)                            │
│                                                         │
│  沙箱文件系统限制                                       │
│  ├─ 读写白名单/黑名单                                   │
│  └─ 进程级隔离                                          │
└─────────────────────────────────────────────────────────┘
```

### 7.2 路径安全对比

| 安全特性 | Hermes Agent | Claude Code |
|---------|-------------|-------------|
| **符号链接跟踪** | `os.path.realpath()` | `fs.realpathSync()` |
| **`..` 遍历检测** | 规范化路径比较 | 规范化路径比较 |
| **安全根限制** | `HERMES_WRITE_SAFE_ROOT` | 沙箱白名单 |
| **Windows ADS** | 无 | 检测 |
| **Windows 8.3** | 无 | 检测 |
| **跨平台路径** | 基础 | 完整 (Windows/macOS/Linux) |

---

## 8. 权限持久化与配置

### 8.1 Hermes Agent — config.yaml

```yaml
# config.yaml — Hermes 权限配置
approvals:
  mode: manual  # off | manual | smart

command_allowlist:
  - "git status"
  - "git diff"
  - "ls *"
  - "cat *"

# 永久审批会写入此处
# command_allowlist:
#   - "docker ps"  # 用户选择 always 后自动添加
```

### 8.2 Claude Code — 6 层设置源

```typescript
// src/settings/settings.ts — 6 层设置优先级
interface SettingsLayer {
  priority: number;
  name: string;
  source: string;
}

const SETTINGS_LAYERS: SettingsLayer[] = [
  { priority: 1, name: 'policy',    source: 'org policy' },
  { priority: 2, name: 'flag',      source: 'CLI flags' },
  { priority: 3, name: 'user',      source: '~/.claude/settings.json' },
  { priority: 4, name: 'project',   source: '.claude/settings.json' },
  { priority: 5, name: 'local',     source: '.claude/settings.local.json' },
  { priority: 6, name: 'cli',       source: '--allowedTools etc.' },
  { priority: 7, name: 'command',   source: 'command-level override' },
  { priority: 8, name: 'session',   source: 'session memory' },
];

// 规则匹配 — 使用 ignore 库（gitignore 语义）
// 支持 ** 通配符、! 否定、# 注释
function matchPermissionRule(
  pattern: string,
  tool: string,
  input: unknown
): boolean {
  // ignore 库提供 gitignore 风格的匹配
  const ig = ignore().add(pattern);
  return ig.ignores(tool);
}
```

**6 层设置优先级**：

```
┌──────────────────────────────────────────────────────┐
│  优先级 (低 → 高)                                     │
│                                                       │
│  1. policy     ← 组织策略（管理员强制）               │
│  2. flag       ← 命令行标志                           │
│  3. user       ← ~/.claude/settings.json              │
│  4. project    ← .claude/settings.json                │
│  5. local      ← .claude/settings.local.json          │
│  6. cli        ← --allowedTools 等 CLI 参数           │
│  7. command    ← 命令级覆盖                           │
│  8. session    ← 会话内临时设置                       │
│                                                       │
│  高优先级覆盖低优先级                                 │
└──────────────────────────────────────────────────────┘
```

### 8.3 持久化对比

| 维度 | Hermes Agent | Claude Code |
|------|-------------|-------------|
| **配置格式** | YAML (config.yaml) | JSON (settings.json) |
| **存储位置** | 项目根目录 config.yaml | 6 层分布式 |
| **组织策略** | 无 | policy 层（最高优先级） |
| **项目级** | config.yaml | .claude/settings.json |
| **本地覆盖** | 无 | .claude/settings.local.json |
| **会话级** | 内存 (_session_approved) | 内存 (session state) |
| **规则语法** | fnmatch 通配符 | ignore 库 (gitignore 语义) |
| **通配符** | `*`, `?` | `*`, `**`, `?`, `!`, `[]` |

---

## 9. 沙箱与隔离机制

### 9.1 沙箱对比

| 维度 | Hermes Agent | Claude Code |
|------|-------------|-------------|
| **沙箱实现** | 无内置沙箱 | @anthropic-ai/sandbox-runtime |
| **隔离方式** | 依赖容器环境 | 进程级隔离 |
| **文件系统** | 安全根限制 | 读写白名单/黑名单 |
| **网络** | 无限制 | 域名白名单/黑名单 |
| **命令排除** | 无 | excludedCommands 列表 |
| **容器集成** | 自动检测跳过审批 | 无 |

### 9.2 Claude Code 沙箱详细架构

```
┌─────────────────────────────────────────────────────────┐
│  @anthropic-ai/sandbox-runtime                          │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │  沙箱进程                                        │   │
│  │                                                  │   │
│  │  ┌─────────────┐  ┌─────────────┐               │   │
│  │  │ 文件系统层   │  │  网络层     │               │   │
│  │  │             │  │             │               │   │
│  │  │ read:       │  │ domains:    │               │   │
│  │  │  allow: []  │  │  allow: []  │               │   │
│  │  │  deny: []   │  │  deny: []   │               │   │
│  │  │ write:      │  │ outbound:   │               │   │
│  │  │  allow: []  │  │  bool       │               │   │
│  │  │  deny: []   │  │             │               │   │
│  │  └─────────────┘  └─────────────┘               │   │
│  │                                                  │   │
│  │  ┌─────────────┐                                │   │
│  │  │ 命令过滤层   │                                │   │
│  │  │ excluded:   │                                │   │
│  │  │  [cmd1,...] │                                │   │
│  │  └─────────────┘                                │   │
│  │                                                  │   │
│  │  ┌─────────────┐                                │   │
│  │  │ 命令执行     │                                │   │
│  │  │ $ command   │                                │   │
│  │  └─────────────┘                                │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  宿主进程 ←→ IPC ←→ 沙箱进程                           │
│  （无法直接访问沙箱内的资源）                            │
└─────────────────────────────────────────────────────────┘
```

---

## 10. 核心对比总表

### 10.1 十层架构逐层对比

| 层级 | Hermes Agent | Claude Code |
|------|-------------|-------------|
| **L10** | 容器感知自动跳过 (docker/singularity/modal/daytona) | Bash 安全验证 (23 项检查) |
| **L09** | YOLO 模式 / approvals.mode=off | 沙箱执行 (@anthropic-ai/sandbox-runtime) |
| **L08** | 反混淆预处理 (ANSI + NFKC + null) | PermissionRequest Hooks |
| **L07** | 危险命令正则 (40+ 条，8 类) | Auto 模式分类器 (TRANSCRIPT + YOLO) |
| **L06** | Tirith 安全扫描 (Rust 二进制 + cosign) | Always Allow 规则 |
| **L05** | 会话/永久白名单 (_session + config.yaml) | 模式检查 (6 种权限模式) |
| **L04** | Smart 模式 LLM 风险评估 (APPROVE/DENY/ESCALATE) | Safety Check (绕过免疫) |
| **L03** | 审批提示 (CLI prompt / Gateway threading.Event) | 工具自定义 checkPermissions() |
| **L02** | 文件系统保护 (15 路径 + 10 前缀 + 安全根) | 工具级 Ask 规则 |
| **L01** | 路径安全 (symlink 跟踪 + .. 遍历) | 工具级 Deny 规则 |

### 10.2 核心维度对比

| 维度 | Hermes Agent | Claude Code |
|------|-------------|-------------|
| **危险检测** | 40+ 正则 + Tirith (Rust 二进制) | 23 项检查 + AST + 12 种命令替换 |
| **LLM 评估** | Smart 模式 (辅助 LLM 三级评估) | Auto 模式 (YOLO 分类器 + Transcript) |
| **沙箱** | 无（依赖容器环境隔离） | @anthropic-ai/sandbox-runtime (进程级) |
| **反混淆** | ANSI 剥离 + NFKC 标准化 + Null 移除 | 引号分析 + Tree-sitter + Windows 路径检测 |
| **持久化** | config.yaml (单文件) | 6 层 JSON 设置 (policy→session) |
| **MCP 权限** | 无专门处理 | 服务器级 + 工具级权限控制 |
| **审批并发** | threading.Event + 队列 (同步阻塞) | React 状态 + 异步 Generator |
| **规则匹配** | fnmatch 通配符 | ignore 库 (gitignore 语义, `**` 通配符) |
| **文件保护** | 15 精确路径 + 10 目录前缀 + 安全根 | DANGEROUS_FILES + DANGEROUS_DIRECTORIES + Windows ADS |
| **路径安全** | symlink 跟踪 + `..` 遍历 | symlink 跟踪 + `..` 遍历 + Windows 8.3/长路径 |
| **组织策略** | 无 | policy 层 (最高优先级管理员强制) |
| **签名验证** | cosign + SHA-256 (Tirith) | 无 |
| **跨平台** | Linux/macOS (基础) | Linux/macOS/Windows (完整) |

---

## 11. 设计哲学差异

### 11.1 核心理念对比

```
Hermes Agent — "信任但验证":
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  设计哲学:                                              │
│  1. 容器优先 — 检测到容器就信任容器隔离                 │
│  2. LLM 辅助 — 用另一个 LLM 评估风险（Smart 模式）      │
│  3. 正则驱动 — 40+ 模式库，简单直接                     │
│  4. 外部工具 — Tirith (Rust) 提供更深层分析             │
│  5. 多平台适配 — CLI + Gateway 双审批通道               │
│  6. 持久化简单 — config.yaml 一切搞定                   │
│                                                         │
│  适用场景: 多平台 Agent，需要灵活的安全策略              │
│  代表用户: DevOps 工程师、系统管理员                    │
│                                                         │
└─────────────────────────────────────────────────────────┘

Claude Code — "零信任纵深防御":
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  设计哲学:                                              │
│  1. 零信任 — 每个操作都经过多层检查                     │
│  2. AST 驱动 — Tree-sitter 理解命令语义结构             │
│  3. 沙箱隔离 — 进程级隔离，不信任宿主环境               │
│  4. 绕过免疫 — Safety Check 不可被任何模式跳过          │
│  5. 6 层设置 — 组织→用户→项目→本地→CLI→会话            │
│  6. 工具自治 — 每个工具自定义 checkPermissions          │
│                                                         │
│  适用场景: 编程助手，需要工业级安全保障                 │
│  代表用户: 软件开发者、安全团队                         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 11.2 各自独有优势

**Hermes Agent 独有**：

| 特性 | 价值 |
|------|------|
| 容器感知自动跳过 | 云原生环境零摩擦 |
| Tirith 外部扫描器 | Rust 性能 + cosign 完整性链 |
| Smart 模式 LLM 评估 | 三级风险评估 (APPROVE/DENY/ESCALATE) |
| ANSI/NFKC 反混淆 | ECMA-48 全覆盖，防御编码绕过 |
| Gateway 阻塞审批 | threading.Event + /approve /deny 命令 |
| 多平台审批通道 | CLI + 20+ 消息平台统一审批 |

**Claude Code 独有**：

| 特性 | 价值 |
|------|------|
| @anthropic-ai/sandbox-runtime | 进程级沙箱隔离 |
| Tree-sitter AST 分析 | 语义级命令理解 |
| 12 种命令替换检测 | 深层注入防御 |
| Safety Check 绕过免疫 | 不可被任何模式跳过 |
| 6 层设置优先级 | 组织策略强制执行 |
| Windows 路径混淆检测 | ADS/8.3/长路径全覆盖 |
| MCP 服务器/工具级权限 | 外部工具精细控制 |
| ignore 库规则匹配 | gitignore 语义，`**` 通配符 |

---

## 12. 总结

### 12.1 安全架构全景图

```
┌─────────────────────────────────────────────────────────────────────┐
│                     权限安全系统全景                                  │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Hermes Agent 安全栈                                        │   │
│  │                                                             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │   │
│  │  │ 容器感知     │  │ YOLO 模式   │  │ 反混淆      │        │   │
│  │  │ 自动跳过     │  │ 全部放行    │  │ ANSI+NFKC   │        │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │   │
│  │                                                             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │   │
│  │  │ 40+ 正则    │  │ Tirith      │  │ 白名单      │        │   │
│  │  │ 8 大类      │  │ Rust+cosign │  │ 会话+永久   │        │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │   │
│  │                                                             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │   │
│  │  │ Smart LLM   │  │ 审批提示    │  │ 文件+路径   │        │   │
│  │  │ 风险评估    │  │ CLI/Gateway │  │ 安全保护    │        │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Claude Code 安全栈                                          │   │
│  │                                                             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │   │
│  │  │ Deny 规则   │  │ Ask 规则    │  │ checkPerms  │        │   │
│  │  │ 硬拒绝      │  │ 自动放行    │  │ 工具自定义  │        │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │   │
│  │                                                             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │   │
│  │  │ Safety Check│  │ 6 种模式    │  │ Always Allow│        │   │
│  │  │ 绕过免疫    │  │ 层级检查    │  │ 规则匹配    │        │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │   │
│  │                                                             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │   │
│  │  │ Auto 分类器 │  │ Hooks       │  │ 沙箱执行    │        │   │
│  │  │ YOLO+Trans. │  │ 自定义处理  │  │ 进程级隔离  │        │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │   │
│  │                                                             │   │
│  │  ┌─────────────┐                                          │   │
│  │  │ Bash 安全   │                                          │   │
│  │  │ 23 项检查   │                                          │   │
│  │  └─────────────┘                                          │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  共同目标: 让 AI Agent 在安全边界内高效工作                         │
│  不同路径: Hermes = 信任但验证 | Claude Code = 零信任纵深防御       │
└─────────────────────────────────────────────────────────────────────┘
```

### 12.2 五大设计原则

| 原则 | Hermes Agent 体现 | Claude Code 体现 |
|------|------------------|-----------------|
| **纵深防御** | 10 层顺序检查，每层可独立拦截 | 10 层顺序检查，Deny→Ask→Check→Safety |
| **最小权限** | 工具集隔离 + 子 Agent 剥离危险工具 | 工具级 Deny/Ask + 沙箱能力限制 |
| **安全降级** | Tirith 不可用时返回 allow | Safety Check 不可绕过 |
| **可审计性** | config.yaml 持久化审批记录 | 6 层设置可追溯 |
| **用户控制** | once/session/always 三级审批范围 | 6 种权限模式 + Always Allow + Hooks |

---

## 附录

### 附录 A：关键源码文件索引

#### Hermes Agent

| 文件 | 功能 | 代码量 |
|------|------|--------|
| `tools/approval.py` | 审批核心：正则检测 + Smart 模式 + 白名单 + CLI/Gateway 审批 | 994 行 |
| `agent/file_safety.py` | 文件系统保护：路径安全 + 危险路径检测 | 111 行 |
| `gateway/approval.py` | Gateway 审批队列：threading.Event 阻塞 + /approve /deny | ~200 行 |
| `tools/delegate_tool.py` | 子 Agent：工具隔离 + DELEGATE_BLOCKED_TOOLS | 1,672 行 |

#### Claude Code

| 文件 | 功能 | 代码量 |
|------|------|--------|
| `src/security/bashSecurity.ts` | Bash 安全验证：23 项检查 + 12 种命令替换 | ~500 行 |
| `src/security/filesystem.ts` | 文件系统保护：DANGEROUS_FILES + DANGEROUS_DIRECTORIES | ~1,800 行 |
| `src/security/permissionMode.ts` | 权限模式：6 种模式 + Auto 分类器 | ~300 行 |
| `src/security/sandbox.ts` | 沙箱配置：@anthropic-ai/sandbox-runtime | ~200 行 |
| `src/security/denyRules.ts` | Deny 规则：工具级硬拒绝 | ~150 行 |
| `src/security/askRules.ts` | Ask 规则：工具级自动放行 | ~100 行 |
| `src/security/safetyCheck.ts` | Safety Check：绕过免疫的安全检查 | ~200 行 |
| `src/security/windowsPathObfuscation.ts` | Windows 路径混淆检测：ADS/8.3/长路径 | ~150 行 |
| `src/security/alwaysAllow.ts` | Always Allow 规则：ignore 库匹配 | ~100 行 |
| `src/settings/settings.ts` | 6 层设置优先级 | ~400 行 |

### 附录 B：Hermes DANGEROUS_PATTERNS 完整分类

| 类别 | 数量 | 关键模式 |
|------|------|---------|
| 文件系统破坏 | 8 | `rm -rf`, `shred`, `dd of=`, `mkfs`, `truncate -s 0` |
| 权限修改 | 4 | `chmod 777`, `chown -R`, `chgrp -R`, `usudo` |
| SQL 操作 | 3 | `DROP TABLE`, `DROP DATABASE`, `DELETE FROM (no WHERE)` |
| 系统配置覆写 | 5 | `>> /etc/`, `systemctl disable`, `cp * /etc/` |
| 服务/进程控制 | 4 | `pkill -9`, `killall`, `taskkill /F` |
| 远程代码执行 | 5 | fork bomb, `curl|sh`, `python -c import`, `perl -e` |
| Git 破坏性操作 | 5 | `push --force`, `reset --hard`, `clean -f`, `filter-branch` |
| 自保护/生命周期 | 6 | `sudo`, `su -`, `shutdown`, `reboot`, `pip --user`, `npm -g` |

### 附录 C：Claude Code 6 种权限模式详细说明

| 模式 | 值 | 行为 | 适用场景 |
|------|-----|------|---------|
| 默认 | `default` | 每次工具调用都询问用户 | 日常使用 |
| 规划 | `plan` | 只允许只读工具，拒绝所有写入 | 代码审查、方案设计 |
| 接受编辑 | `acceptEdits` | 自动接受文件编辑，其他仍询问 | 信任度较高的编码任务 |
| 绕过权限 | `bypassPermissions` | 跳过所有权限检查（Safety Check 除外） | CI/CD 自动化 |
| 不询问 | `dontAsk` | 自动允许所有操作 | 完全信任环境 |
| 自动 | `auto` | YOLO 分类器自动决定 | 平衡安全与效率 |

### 附录 D：审批范围语义对比

| 范围 | Hermes Agent | Claude Code | 持久化 |
|------|-------------|-------------|--------|
| 一次性 | `once` | 默认行为 | 否 |
| 会话级 | `session` | session state | 否（内存） |
| 永久级 | `always` | Always Allow 规则 | 是（config/settings） |
| 组织级 | 无 | policy 层 | 是（管理员配置） |
| 项目级 | config.yaml | .claude/settings.json | 是 |
| 本地级 | 无 | .claude/settings.local.json | 是（不提交 git） |

### 附录 E：术语表

| 术语 | 说明 |
|------|------|
| **Tirith** | Hermes 的外部 Rust 安全扫描器，cosign 签名验证 |
| **YOLO 模式** | You Only Live Once — 跳过所有安全检查的信任模式 |
| **Smart 模式** | 使用辅助 LLM 评估命令风险的审批模式 |
| **threading.Event** | Python 线程同步原语，用于 Gateway 阻塞等待审批 |
| **cosign** | Sigstore 项目的容器/二进制签名工具 |
| **ECMA-48** | ANSI 转义序列标准（ISO/IEC 6429） |
| **NFKC** | Unicode 规范化形式 — 兼容性分解后组合 |
| **ADS** | NTFS Alternate Data Streams — Windows 文件隐藏数据机制 |
| **8.3 短路径** | Windows 向后兼容的短文件名格式 |
| **Tree-sitter** | 增量解析框架，用于构建语法树 |
| **ignore 库** | npm 包，实现 .gitignore 风格的文件/模式匹配 |
| **Safety Check** | Claude Code 中不可绕过的安全检查层 |
| **sandbox-runtime** | Anthropic 提供的进程级沙箱运行时 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 与 NousResearch/hermes-agent 源码分析生成。Claude Code 源码来源于 2026-03-31 Anthropic npm 泄露的修复版，Hermes Agent 源码基于 v0.10.0 版本。*
