# 06 - 上下文压缩系统深度解析

> **Hermes Agent vs Claude Code：双系统压缩机制源码级对比分析**

---

## 目录

- [1. 概述](#1-概述)
  - [1.1 问题背景](#11-问题背景)
  - [1.2 两大系统定位](#12-两大系统定位)
- [2. Hermes Agent 5阶段压缩管线](#2-hermes-agent-5阶段压缩管线)
  - [2.1 触发机制与反抖动](#21-触发机制与反抖动)
  - [2.2 阶段1：本地工具结果修剪](#22-阶段1本地工具结果修剪)
  - [2.3 阶段2：边界确定](#23-阶段2边界确定)
  - [2.4 阶段3：LLM摘要生成](#24-阶段3llm摘要生成)
  - [2.5 阶段4：压缩消息组装](#25-阶段4压缩消息组装)
  - [2.6 阶段5：工具对清理](#26-阶段5工具对清理)
  - [2.7 冷却期与脱敏](#27-冷却期与脱敏)
  - [2.8 可插拔架构](#28-可插拔架构)
- [3. Claude Code 5层压缩策略](#3-claude-code-5层压缩策略)
  - [3.1 策略A：Auto Compact](#31-策略aauto-compact)
  - [3.2 策略B：Microcompact](#32-策略bmicrocompact)
  - [3.3 策略C：Snip](#33-策略csnip)
  - [3.4 策略D：Reactive Compact](#34-策略dreactive-compact)
  - [3.5 策略E：Session Memory Compact](#35-策略esession-memory-compact)
  - [3.6 Post-Compact 附件重建](#36-post-compact-附件重建)
- [4. 核心对比分析](#4-核心对比分析)
  - [4.1 多维对比表](#41-多维对比表)
  - [4.2 设计哲学差异](#42-设计哲学差异)
  - [4.3 压缩效果与权衡](#43-压缩效果与权衡)
- [5. 架构全景图](#5-架构全景图)
  - [5.1 Hermes 压缩管线架构](#51-hermes-压缩管线架构)
  - [5.2 Claude Code 分层压缩架构](#52-claude-code-分层压缩架构)
  - [5.3 双系统决策流对比](#53-双系统决策流对比)
- [6. 摘要模板对比](#6-摘要模板对比)
  - [6.1 Hermes 13段结构化模板](#61-hermes-13段结构化模板)
  - [6.2 Claude Code 9段摘要模板](#62-claude-code-9段摘要模板)
- [7. 关键代码片段](#7-关键代码片段)
  - [7.1 Hermes 触发与反抖动](#71-hermes-触发与反抖动)
  - [7.2 Hermes 本地修剪三遍扫描](#72-hermes-本地修剪三遍扫描)
  - [7.3 Hermes 边界确定算法](#73-hermes-边界确定算法)
  - [7.4 Hermes LLM摘要生成](#74-hermes-llm摘要生成)
  - [7.5 Claude Code Auto Compact 触发](#75-claude-code-auto-compact-触发)
  - [7.6 Claude Code Microcompact](#76-claude-code-microcompact)
  - [7.7 Claude Code Snip 策略](#77-claude-code-snip-策略)
  - [7.8 Claude Code 附件重建](#78-claude-code-附件重建)
- [8. 高级特性](#8-高级特性)
  - [8.1 Hermes 焦点压缩](#81-hermes-焦点压缩)
  - [8.2 Hermes 迭代增量摘要](#82-hermes-迭代增量摘要)
  - [8.3 Claude Code Prompt Cache Sharing](#83-claude-code-prompt-cache-sharing)
  - [8.4 Claude Code 部分压缩](#84-claude-code-部分压缩)
- [9. 附录](#9-附录)
  - [附录A：Hermes 工具结果专用摘要格式(20+种)](#附录ahermes-工具结果专用摘要格式20种)
  - [附录B：Hermes ContextEngine ABC 接口定义](#附录bhermes-contextengine-abc-接口定义)
  - [附录C：Claude Code 压缩错误恢复策略](#附录cclaude-code-压缩错误恢复策略)
  - [附录D：术语表](#附录d术语表)
  - [附录E：参考资料](#附录e参考资料)

---

## 1. 概述

### 1.1 问题背景

LLM Agent 在长时间对话中面临一个根本性挑战：**上下文窗口有限，但对话历史无限增长**。随着工具调用、文件读取、搜索结果不断累积，prompt tokens 迅速膨胀，最终触及模型上下文窗口上限，导致：

- API 调用失败（`prompt_too_long` 错误）
- 响应质量下降（注意力稀释）
- 成本线性增长（按 token 计费）

上下文压缩（Context Compaction）是解决这一问题的核心技术手段：在保留关键信息的前提下，将历史对话压缩为更紧凑的表示。

### 1.2 两大系统定位

| 系统 | 定位 | 核心文件 | 代码量 |
|------|------|----------|--------|
| **Hermes Agent** | 可插拔、企业级压缩框架 | `agent/context_compressor.py` | 1229行 |
| **Claude Code** | 内置、多层渐进式压缩 | 内置于 Claude Code 运行时 | 分散多文件 |

两者代表了两种截然不同的设计哲学：

- **Hermes**：保护头尾 + 摘要中间，保证最近上下文完整性
- **Claude Code**：全量摘要 + 附件重建，更激进的压缩策略

---

## 2. Hermes Agent 5阶段压缩管线

### 2.1 触发机制与反抖动

压缩由 `should_compress()` 方法驱动，基于 token 阈值判断：

```
文件: agent/context_compressor.py
```

```python
def should_compress(self) -> bool:
    """判断是否需要触发上下文压缩。

    触发条件: prompt_tokens >= threshold_tokens
    默认阈值: 上下文窗口的 50%
    """
    prompt_tokens = self._count_prompt_tokens()
    threshold_tokens = self.context_window * self.compression_threshold  # 默认 0.5

    if prompt_tokens >= threshold_tokens:
        return True
    return False
```

**反抖动机制**：防止压缩无效时反复触发，浪费 LLM 调用：

```python
def _check_anti_bounce(self) -> bool:
    """反抖动检查：连续压缩无效时跳过。

    当 _ineffective_compression_count >= 2 时，
    认为压缩无法有效减少 token，跳过本次压缩。
    """
    if self._ineffective_compression_count >= 2:
        logger.warning(
            f"Skipping compression: {_ineffective_compression_count} "
            f"ineffective attempts"
        )
        return False  # 跳过压缩
    return True
```

**触发阈值对比**：

```
┌─────────────────────────────────────────────────┐
│              上下文窗口 (Context Window)           │
│                                                   │
│  Hermes 触发线 (50%)                              │
│  ├──────────────────────┤                         │
│                         │                         │
│                         │  Claude Code 触发线 (~93%)│
│                         │  ├────────────────────┤ │
│                         │                        ││
│                         │                        ││
│  ████████████████████████████████████████████████│
│  0%                  50%                  93%  100%│
└─────────────────────────────────────────────────┘
```

### 2.2 阶段1：本地工具结果修剪

**无 LLM 调用，纯本地处理**，三遍扫描逐步精简：

```
┌──────────────────────────────────────────────────────┐
│           阶段1: 本地工具结果修剪 (无LLM)               │
│                                                        │
│  ┌─────────┐    ┌──────────┐    ┌───────────┐         │
│  │ Pass 1  │───>│  Pass 2  │───>│  Pass 3   │         │
│  │ MD5去重 │    │ 摘要替换  │    │ JSON截断  │         │
│  └─────────┘    └──────────┘    └───────────┘         │
│                                                        │
│  输入: 完整工具结果列表                                  │
│  输出: 精简后的工具结果列表                              │
└──────────────────────────────────────────────────────┘
```

#### Pass 1：MD5 去重

```python
def _prune_old_tool_results(self, messages: list[dict]) -> list[dict]:
    """修剪旧工具结果，三遍扫描。"""

    # ═══════════════════════════════════════════
    # Pass 1: MD5 去重 —— 相同内容只保留最新
    # ═══════════════════════════════════════════
    seen_hashes: dict[str, int] = {}
    for i, msg in enumerate(messages):
        if msg.get("role") == "tool" and "content" in msg:
            content_hash = hashlib.md5(
                msg["content"].encode()
            ).hexdigest()
            if content_hash in seen_hashes:
                # 标记旧副本为待删除
                messages[seen_hashes[content_hash]]["_pruned"] = True
            seen_hashes[content_hash] = i

    messages = [m for m in messages if not m.get("_pruned")]
```

#### Pass 2：摘要替换

```python
    # ═══════════════════════════════════════════
    # Pass 2: 摘要替换 —— 长内容替换为单行描述
    # ═══════════════════════════════════════════
    for msg in messages:
        if msg.get("role") == "tool" and len(msg.get("content", "")) > 200:
            msg["content"] = self._summarize_tool_result(msg)

    # _summarize_tool_result 内部支持 20+ 种工具专用格式:
    # - file_read: "[Read] path/to/file.py (L1-50, 1234 chars)"
    # - web_search: "[Search] query → 5 results"
    # - code_exec: "[Exec] exit=0, stdout=150chars, stderr=0"
    # - glob: "[Glob] pattern → 12 files"
    # - grep: "[Grep] pattern in dir → 8 matches"
    # ... 等 20+ 种格式
```

#### Pass 3：JSON 安全截断

```python
    # ═══════════════════════════════════════════
    # Pass 3: JSON 安全截断 —— 截断 tool_call 参数
    # ═══════════════════════════════════════════
    for msg in messages:
        if msg.get("role") == "assistant" and "tool_calls" in msg:
            for tc in msg["tool_calls"]:
                if "function" in tc and "arguments" in tc["function"]:
                    args_str = tc["function"]["arguments"]
                    if len(args_str) > 500:
                        # 安全截断 JSON，保持结构完整
                        tc["function"]["arguments"] = self._safe_truncate_json(
                            args_str, max_length=500
                        )

    return messages
```

### 2.3 阶段2：边界确定

确定哪些消息被压缩（中间），哪些被保留（头尾）：

```
┌──────────────────────────────────────────────────────────────┐
│                    消息序列边界确定                             │
│                                                                │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │
│  │ M0  │ │ M1  │ │ M2  │ │ M3  │ │ ... │ │ Mn-2│ │ Mn-1│   │
│  │     │ │     │ │     │ │     │ │     │ │     │ │     │   │
│  └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘   │
│     │       │       │       │       │       │       │       │
│  ───┼───────┼───────┼───────┼───────┼───────┼───────┼───    │
│     │<── 头部保护 ──>│       │       │<── 尾部保护 ──>│       │
│     │  protect_first_n│       │       │  token_budget  │       │
│     │  (默认3条)      │       │       │  (动态计算)    │       │
│     │                 │       │       │               │       │
│     │                 │<── 压缩区域 (被摘要替换) ──>│       │
│                                                                │
└──────────────────────────────────────────────────────────────┘
```

```python
def _determine_boundaries(self, messages: list[dict]) -> tuple[int, int]:
    """确定压缩边界 (compress_start, compress_end)。

    Returns:
        (compress_start, compress_end): 被压缩的消息范围 [start, end)
    """
    total = len(messages)

    # 1. 头部保护: 前 N 条消息不压缩
    compress_start = self.protect_first_n  # 默认 3

    # 2. 前向对齐: 跳过孤立的 tool_result
    compress_start = self._align_boundary_forward(
        messages, compress_start
    )

    # 3. 尾部保护: 基于 token 预算
    compress_end = self._find_tail_cut_by_tokens(
        messages, self.tail_token_budget  # 1.5x soft ceiling
    )

    # 4. 确保最后一条用户消息在尾部保护区内
    compress_end = self._ensure_last_user_message_in_tail(
        messages, compress_end
    )

    return compress_start, compress_end
```

**边界对齐算法**：

```python
def _align_boundary_forward(self, messages: list[dict], start: int) -> int:
    """前向对齐：跳过孤立的 tool_result。

    如果 compress_start 指向一条 tool_result 消息，
    而其对应的 tool_call 在压缩区域内，
    则需要将边界前移以保持工具调用对的完整性。
    """
    while start < len(messages):
        msg = messages[start]
        if msg.get("role") == "tool" and "tool_call_id" in msg:
            # 查找对应的 tool_call
            tool_call_id = msg["tool_call_id"]
            for i in range(start - 1, -1, -1):
                if (messages[i].get("role") == "assistant"
                        and "tool_calls" in messages[i]):
                    for tc in messages[i]["tool_calls"]:
                        if tc.get("id") == tool_call_id:
                            # tool_call 在保护区内，tool_result 也应保留
                            start += 1
                            break
                    break
            else:
                break  # 未找到对应 tool_call，保持当前位置
        else:
            break
    return start


def _find_tail_cut_by_tokens(
    self, messages: list[dict], budget: int
) -> int:
    """基于 token 预算确定尾部保护边界。

    从消息序列末尾向前累加 token 数，
    直到达到预算上限 (1.5x soft ceiling)。
    """
    total_tokens = 0
    for i in range(len(messages) - 1, -1, -1):
        msg_tokens = self._estimate_tokens(messages[i])
        if total_tokens + msg_tokens > budget:
            return i + 1
        total_tokens += msg_tokens
    return 0


def _ensure_last_user_message_in_tail(
    self, messages: list[dict], end: int
) -> int:
    """确保最后一条用户消息在尾部保护区内。

    如果最后一条 user 消息在压缩区域内，
    将压缩边界前移到该消息之前。
    """
    for i in range(len(messages) - 1, -1, -1):
        if messages[i].get("role") == "user":
            if i < end:
                return i  # 将压缩区域截止到用户消息之前
            return end
    return end
```

### 2.4 阶段3：LLM 摘要生成

这是压缩管线的核心——调用 LLM 生成结构化摘要：

```
┌──────────────────────────────────────────────────────────────┐
│                  阶段3: LLM 摘要生成                          │
│                                                                │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐  │
│  │  序列化截断   │────>│  构建摘要请求  │────>│  LLM 调用    │  │
│  │  每条6000char │     │  结构化模板   │     │  生成摘要    │  │
│  │  头4000+尾1500│     │  13个section │     │              │  │
│  └──────────────┘     └──────────────┘     └──────┬───────┘  │
│                                                     │          │
│                                                     v          │
│                                              ┌──────────────┐  │
│                                              │ 摘要后处理   │  │
│                                              │ 添加前缀标记  │  │
│                                              │ 迭代更新缓存  │  │
│                                              └──────────────┘  │
│                                                                │
│  摘要预算: 20% 被压缩内容, 2000-12000 token                    │
└──────────────────────────────────────────────────────────────┘
```

```python
def _generate_summary(
    self,
    messages: list[dict],
    compress_start: int,
    compress_end: int,
    topic: str | None = None,
) -> str:
    """生成压缩区域的结构化摘要。

    Args:
        messages: 完整消息列表
        compress_start: 压缩区域起始索引
        compress_end: 压缩区域结束索引
        topic: 焦点压缩主题 (来自 /compress <topic>)

    Returns:
        结构化摘要文本
    """
    compress_region = messages[compress_start:compress_end]

    # 1. 计算摘要预算
    compressed_tokens = self._estimate_tokens_for_region(compress_region)
    summary_budget = max(
        2000,
        min(12000, int(compressed_tokens * 0.2))
    )

    # 2. 焦点压缩: 如果指定了 topic，分配 60-70% 预算给相关内容
    if topic:
        focus_ratio = 0.65
        general_budget = int(summary_budget * (1 - focus_ratio))
        focus_budget = summary_budget - general_budget
    else:
        general_budget = summary_budget
        focus_budget = 0

    # 3. 序列化截断: 每条消息最多 6000 chars (头 4000 + 尾 1500)
    serialized = self._serialize_with_truncation(
        compress_region, max_chars_per_msg=6000
    )

    # 4. 构建摘要请求
    summary_prompt = self._build_summary_prompt(
        serialized=serialized,
        budget=general_budget,
        topic=topic,
        focus_budget=focus_budget,
        previous_summary=self._previous_summary,  # 迭代增量更新
    )

    # 5. LLM 调用生成摘要
    summary = self._call_llm(summary_prompt, max_tokens=summary_budget)

    # 6. 添加前缀标记
    summary = f"[CONTEXT COMPACTION — REFERENCE ONLY]\n\n{summary}"

    # 7. 缓存摘要用于下次增量更新
    self._previous_summary = summary

    return summary
```

**序列化截断策略**：

```python
def _serialize_with_truncation(
    self, messages: list[dict], max_chars_per_msg: int = 6000
) -> str:
    """序列化消息列表，长消息采用头尾保留策略。

    保留策略: 前 4000 chars + "..." + 后 1500 chars
    总计: 5500 chars + 省略标记 < 6000 chars 限制
    """
    parts = []
    for msg in messages:
        role = msg.get("role", "unknown")
        content = msg.get("content", "")

        if len(content) > max_chars_per_msg:
            head = content[:4000]
            tail = content[-1500:]
            content = f"{head}\n\n... [truncated {len(content)} chars] ...\n\n{tail}"

        parts.append(f"[{role.upper()}] {content}")

    return "\n\n".join(parts)
```

### 2.5 阶段4：压缩消息组装

将摘要替换到原始消息序列中：

```python
def _assemble_compressed_messages(
    self,
    messages: list[dict],
    compress_start: int,
    compress_end: int,
    summary: str,
) -> list[dict]:
    """组装压缩后的消息列表。

    关键: 角色交替保护 —— 避免连续相同角色的消息。
    """
    head = messages[:compress_start]       # 头部保护区域
    tail = messages[compress_end:]         # 尾部保护区域

    # 构建摘要消息
    summary_msg = {
        "role": "user",
        "content": summary,
    }

    # 角色交替保护
    compressed = [summary_msg]

    # 检查边界角色冲突
    if head and head[-1]["role"] == "user":
        # 头部最后一条是 user，摘要也是 user → 插入 assistant 桥接
        bridge = {
            "role": "assistant",
            "content": "Understood. I'll continue based on this context summary.",
        }
        compressed = [bridge, summary_msg]

    if tail and tail[0]["role"] == "user" and compressed[-1]["role"] == "user":
        # 摘要是 user，尾部第一条也是 user → 插入 assistant 桥接
        bridge = {
            "role": "assistant",
            "content": "I'll proceed with the above context.",
        }
        compressed.append(bridge)

    return head + compressed + tail
```

```
组装前:
  [user] [assistant] [user] [assistant] [user] [assistant] [tool] [assistant] [user]
  ├──── 头部(3) ────┤<────────── 压缩区域 ──────────>├──── 尾部 ────┤

组装后:
  [user] [assistant] [user] [assistant] [bridge] [summary_user] [user]
  ├──── 头部(3) ────┤              ├──── 摘要 ────┤├──── 尾部 ────┤
```

### 2.6 阶段5：工具对清理

```python
def _sanitize_tool_pairs(self, messages: list[dict]) -> list[dict]:
    """清理工具调用对，确保结构完整性。

    1. 移除孤立的 tool_result (无对应 tool_call)
    2. 为缺少 tool_result 的 tool_call 插入 stub
    """
    tool_call_ids = set()
    tool_result_ids = set()

    # 第一遍: 收集所有 tool_call 和 tool_result 的 ID
    for msg in messages:
        if msg.get("role") == "assistant" and "tool_calls" in msg:
            for tc in msg["tool_calls"]:
                if "id" in tc:
                    tool_call_ids.add(tc["id"])
        elif msg.get("role") == "tool" and "tool_call_id" in msg:
            tool_result_ids.add(msg["tool_call_id"])

    # 移除孤立的 tool_result
    orphan_results = tool_result_ids - tool_call_ids
    messages = [
        m for m in messages
        if not (m.get("role") == "tool"
                and m.get("tool_call_id") in orphan_results)
    ]

    # 为缺少 tool_result 的 tool_call 插入 stub
    missing_results = tool_call_ids - tool_result_ids
    if missing_results:
        stub = {
            "role": "tool",
            "tool_call_id": next(iter(missing_results)),
            "content": "[Result compacted — original tool output removed during context compression]",
        }
        # 在对应 tool_call 之后插入 stub
        # ... (插入逻辑省略)

    return messages
```

### 2.7 冷却期与脱敏

```python
class ContextCompressor:
    # 冷却期配置
    COOLDOWN_TRANSIENT = 60    # 瞬态冷却: 60秒
    COOLDOWN_NO_PROVIDER = 600  # 无 provider 冷却: 600秒 (10分钟)

    def _check_cooldown(self) -> bool:
        """检查冷却期，防止频繁压缩。"""
        elapsed = time.time() - self._last_compress_time
        cooldown = (
            self.COOLDOWN_TRANSIENT
            if self._has_provider
            else self.COOLDOWN_NO_PROVIDER
        )
        return elapsed >= cooldown


    def _redact_sensitive_text(self, text: str) -> str:
        """双重脱敏: 输入 + 输出均执行敏感信息检测。"""
        # 第一重: 正则匹配常见敏感模式
        patterns = [
            r'(?:api[_-]?key|secret|token|password)\s*[=:]\s*["\']?\S+',
            r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b',  # email
            r'\b\d{3}[-.]?\d{3}[-.]?\d{4}\b',  # phone
            r'(?:sk|pk|rk)-[a-zA-Z0-9]{20,}',  # API keys
        ]
        for pattern in patterns:
            text = re.sub(pattern, '[REDACTED]', text)

        # 第二重: 自定义脱敏规则 (可扩展)
        for rule in self._custom_redact_rules:
            text = rule(text)

        return text
```

### 2.8 可插拔架构

Hermes 采用 ABC（抽象基类）+ 插件系统实现可插拔压缩引擎：

```python
from abc import ABC, abstractmethod

class ContextEngine(ABC):
    """上下文引擎抽象基类。

    所有压缩策略必须实现此接口，
    支持运行时切换不同的压缩实现。
    """

    @abstractmethod
    def should_compress(self, messages: list[dict]) -> bool:
        """判断是否需要压缩。"""
        ...

    @abstractmethod
    def compress(
        self,
        messages: list[dict],
        topic: str | None = None,
    ) -> list[dict]:
        """执行压缩，返回压缩后的消息列表。"""
        ...

    @abstractmethod
    def get_stats(self) -> dict:
        """返回压缩统计信息。"""
        ...


class PluginContextEngine(ContextEngine):
    """插件式上下文引擎，支持动态加载压缩策略。"""

    def __init__(self, plugin_dir: str = "plugins/compression/"):
        self._plugins: dict[str, ContextEngine] = {}
        self._load_plugins(plugin_dir)

    def _load_plugins(self, plugin_dir: str):
        """从指定目录加载压缩插件。"""
        for path in Path(plugin_dir).glob("*.py"):
            module = importlib.import_module(str(path))
            for attr_name in dir(module):
                attr = getattr(module, attr_name)
                if (isinstance(attr, type)
                        and issubclass(attr, ContextEngine)
                        and attr is not ContextEngine):
                    instance = attr()
                    self._plugins[attr_name] = instance
                    logger.info(f"Loaded compression plugin: {attr_name}")
```

---

## 3. Claude Code 5层压缩策略

Claude Code 采用分层渐进式压缩，从最轻量到最重量，逐层升级：

```
┌──────────────────────────────────────────────────────────────┐
│              Claude Code 5层压缩策略金字塔                      │
│                                                                │
│                        ┌──────────┐                           │
│                        │ Reactive │  ← prompt_too_long 错误   │
│                        │ Compact  │     触发                  │
│                      ┌─┴──────────┴─┐                         │
│                      │ Auto Compact │  ← 93% 上下文阈值       │
│                      │  (全量摘要)   │     触发                │
│                    ┌─┴──────────────┴─┐                       │
│                    │ Session Memory   │  ← 实验性              │
│                    │ Compact (无LLM)  │     无LLM调用          │
│                  ┌─┴──────────────────┴─┐                     │
│                  │ Microcompact         │  ← 时间触发           │
│                  │ (Cache Editing)      │     清除旧工具结果    │
│                ┌─┴──────────────────────┴─┐                   │
│                │ Snip                    │  ← 持续运行         │
│                │ (删除旧工具结果组)        │     最轻量          │
│                └─────────────────────────┘                    │
│                                                                │
│  轻量 ───────────────────────────────────────> 重量           │
│  低成本 ──────────────────────────────────────> 高成本        │
└──────────────────────────────────────────────────────────────┘
```

### 3.1 策略A：Auto Compact

最重量级的压缩策略，执行完整 LLM 摘要：

```typescript
// 触发条件: effectiveContextWindow - 13K tokens (~93%)
function shouldAutoCompact(
  currentTokens: number,
  effectiveContextWindow: number
): boolean {
  const THRESHOLD = effectiveContextWindow - 13_000;
  return currentTokens >= THRESHOLD;
}
```

**电路断路器模式**：

```typescript
class CompactCircuitBreaker {
  private consecutiveFailures = 0;
  private readonly MAX_FAILURES = 3;

  canAttempt(): boolean {
    return this.consecutiveFailures < this.MAX_FAILURES;
  }

  recordSuccess(): void {
    this.consecutiveFailures = 0;
  }

  recordFailure(): void {
    this.consecutiveFailures++;
    if (this.consecutiveFailures >= this.MAX_FAILURES) {
      logger.warn(
        `Compact circuit breaker OPEN: ${this.MAX_FAILURES} consecutive failures`
      );
    }
  }
}
```

**优先 Session Memory Compact**：在执行完整 LLM 摘要之前，优先尝试无 LLM 的 Session Memory Compact：

```typescript
async function autoCompact(messages: Message[]): Promise<Message[]> {
  // 优先尝试 Session Memory Compact (无 LLM)
  if (sessionMemoryCompactAvailable) {
    try {
      const result = await sessionMemoryCompact(messages);
      if (isEffective(result)) {
        return result;
      }
    } catch (e) {
      logger.debug("Session Memory Compact failed, falling back to full compact");
    }
  }

  // 回退到完整 LLM 摘要
  return await fullCompact(messages);
}
```

### 3.2 策略B：Microcompact

时间触发的轻量压缩，利用 API 缓存编辑能力：

```typescript
interface MicrocompactConfig {
  /** 距上次 assistant 消息的时间阈值 */
  idleThresholdMs: number;
}

function shouldMicrocompact(
  messages: Message[],
  config: MicrocompactConfig
): boolean {
  // 找到最后一条 assistant 消息
  const lastAssistant = findLastAssistantMessage(messages);
  if (!lastAssistant) return false;

  // 如果距上次 assistant 消息超过阈值，触发 microcompact
  const elapsed = Date.now() - lastAssistant.timestamp;
  return elapsed > config.idleThresholdMs;
}

async function microcompact(messages: Message[]): Promise<CacheEdit[]> {
  // Cache Editing: 通过 API cache_edits 删除旧工具结果
  // 关键: 不修改本地消息，仅编辑 API 缓存
  const edits: CacheEdit[] = [];

  for (const msg of messages) {
    if (msg.role === "tool" && isOldToolResult(msg)) {
      edits.push({
        type: "delete",
        target: msg.cacheId,
      });
    }
  }

  return edits;
}
```

**Cache Editing 的关键优势**：

```
┌────────────────────────────────────────────────────┐
│              Cache Editing 工作原理                   │
│                                                      │
│  本地消息存储:                                        │
│  ┌──────────────────────────────────────────────┐   │
│  │ [user] [assistant] [tool] [assistant] [tool] │   │
│  │  (完整保留，不修改)                            │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  API Prompt Cache:                                   │
│  ┌──────────────────────────────────────────────┐   │
│  │ [user] [assistant] [tool] [assistant] [tool] │   │
│  │         ↑ 删除旧工具结果缓存                   │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  效果: 减少发送给 API 的 token 数，                    │
│        但本地仍保留完整历史供回溯                      │
└────────────────────────────────────────────────────┘
```

### 3.3 策略C：Snip

最轻量的压缩——直接删除旧的工具结果组：

```typescript
function snip(messages: Message[]): Message[] {
  """删除旧 read/search 工具结果组。

  策略: 保留最近的工具结果，删除较旧的。
  仅针对 read_file / search 等工具的结果。
  """
  const result: Message[] = [];
  const toolResultGroups: ToolResultGroup[] = groupToolResults(messages);

  for (const group of toolResultGroups) {
    if (isOldReadOrSearchGroup(group)) {
      // 跳过旧的 read/search 工具结果组
      continue;
    }
    result.push(...group.messages);
  }

  return result;
}

interface ToolResultGroup {
  toolCall: Message;       // assistant 的 tool_call
  toolResult: Message;     // 对应的 tool_result
  timestamp: number;
  toolName: string;
}

function isOldReadOrSearchGroup(group: ToolResultGroup): boolean {
  const OLD_THRESHOLD_MS = 30 * 60 * 1000; // 30分钟
  const isTargetTool = ["read_file", "search", "glob", "grep"].includes(
    group.toolName
  );
  const isOld = Date.now() - group.timestamp > OLD_THRESHOLD_MS;
  return isTargetTool && isOld;
}
```

### 3.4 策略D：Reactive Compact

被动触发的压缩——仅在 API 返回错误时执行：

```typescript
async function handleApiError(error: ApiError): Promise<Message[]> {
  if (error.type === "prompt_too_long") {
    logger.warn("Prompt too long error received, triggering reactive compact");

    // 紧急压缩: 尝试最激进的压缩策略
    return await fullCompact(currentMessages, {
      urgency: "high",
      targetReduction: 0.4,  // 目标减少 40%
    });
  }

  throw error;
}
```

### 3.5 策略E：Session Memory Compact（实验性）

**无 LLM 调用**，使用预提取的会话记忆：

```typescript
async function sessionMemoryCompact(
  messages: Message[]
): Promise<Message[]> {
  """使用预提取的会话记忆进行压缩，无需 LLM 调用。

  关键特性:
  - 零 LLM 成本
  - 使用会话中已提取的结构化记忆
  - 适合频繁执行的轻量压缩
  """
  // 从会话记忆存储中获取预提取的记忆
  const memories = await sessionMemoryStore.getRelevantMemories(
    messages,
    { maxCount: 50 }
  );

  // 将记忆组装为摘要格式
  const summary = formatMemoriesAsSummary(memories);

  // 替换原始消息
  return [
    {
      role: "user",
      content: summary,
    },
    // 保留最近的消息...
    ...messages.slice(-RECENT_MESSAGES_COUNT),
  ];
}
```

### 3.6 Post-Compact 附件重建

Claude Code 在压缩后执行附件重建，恢复关键上下文：

```typescript
async function rebuildAttachments(
  messages: Message[],
  compactedMessages: Message[]
): Promise<Message[]> {
  """Post-compact 附件重建。

  在压缩后重新附加关键上下文信息:
  - 最近 5 个文件的快照
  - 当前 plan
  - 当前 skill
  - 当前 agent 状态
  - delta (变更差异)
  - hooks 配置
  """
  const attachments: Attachment[] = [];

  // 1. 最近 5 个文件的快照
  const recentFiles = getRecentFiles(5);
  for (const file of recentFiles) {
    attachments.push({
      type: "file_snapshot",
      path: file.path,
      content: await readFile(file.path),
    });
  }

  // 2. Plan
  const plan = getCurrentPlan();
  if (plan) {
    attachments.push({ type: "plan", content: plan });
  }

  // 3. Skill
  const skill = getCurrentSkill();
  if (skill) {
    attachments.push({ type: "skill", content: skill });
  }

  // 4. Agent 状态
  const agentState = getAgentState();
  attachments.push({ type: "agent_state", content: agentState });

  // 5. Delta (变更差异)
  const delta = await getWorkingDelta();
  if (delta) {
    attachments.push({ type: "delta", content: delta });
  }

  // 6. Hooks
  const hooks = getActiveHooks();
  if (hooks.length > 0) {
    attachments.push({ type: "hooks", content: hooks });
  }

  // 将附件注入到压缩后的消息中
  return injectAttachments(compactedMessages, attachments);
}
```

```
┌──────────────────────────────────────────────────────────────┐
│                Post-Compact 附件重建                          │
│                                                                │
│  压缩后消息:                                                   │
│  ┌──────────────────────────────────────────────┐             │
│  │ [summary] [recent messages...]               │             │
│  └──────────────────────────────────────────────┘             │
│                       +                                       │
│  附件注入:                                                     │
│  ┌──────────────────────────────────────────────┐             │
│  │ 最近5文件 │ Plan │ Skill │ Agent │ Delta │ Hooks│          │
│  └──────────────────────────────────────────────┘             │
│                       =                                       │
│  重建后消息:                                                   │
│  ┌──────────────────────────────────────────────┐             │
│  │ [summary] [attachments] [recent messages...] │             │
│  └──────────────────────────────────────────────┘             │
└──────────────────────────────────────────────────────────────┘
```

---

## 4. 核心对比分析

### 4.1 多维对比表

| 维度 | Hermes Agent | Claude Code |
|------|-------------|-------------|
| **压缩层级** | 1层（完整摘要） | 5层（snip → MC → cacheMC → auto → full） |
| **触发阈值** | 50% 上下文 | ~93% 上下文（effectiveContextWindow - 13K） |
| **尾部保护** | Token 预算（动态计算，1.5x soft ceiling） | 无显式尾部保护（依赖附件重建） |
| **头部保护** | 前 N 条消息（默认 3 条） | 无头部保护 |
| **工具结果处理** | 3 遍扫描（MD5去重 → 摘要替换 → JSON截断） | 2 层处理（microcompact + snip） |
| **迭代摘要** | 增量更新（`_previous_summary`） | 每次全量重新生成 |
| **焦点压缩** | `/compress <topic>`，60-70% 预算分配 | `/compact <instructions>` |
| **部分压缩** | 不支持（全量压缩） | 支持（`from`/`up_to` 参数指定范围） |
| **可插拔架构** | ContextEngine ABC + 插件系统 | 硬编码，不可扩展 |
| **脱敏机制** | 双重 `redact_sensitive_text`（输入+输出） | 无内置脱敏 |
| **缓存策略** | 无 | Prompt Cache Sharing + Cache Editing |
| **冷却期** | 60s（瞬态）/ 600s（无 provider） | 电路断路器（3 次连续失败停止） |
| **LLM 依赖** | 阶段 3 必须调用 LLM | Session Memory Compact 无需 LLM |
| **摘要预算** | 20% 被压缩内容，2000-12000 token | 未公开具体预算 |
| **消息序列化** | 头尾保留（4000+1500 chars） | 未公开具体策略 |
| **角色交替保护** | 自动插入 bridge 消息 | 未公开 |
| **错误恢复** | 反抖动（2 次无效跳过） | 电路断路器 + Reactive Compact |
| **附件重建** | 无 | Post-compact 重建（文件+plan+skill+agent+delta+hooks） |
| **实验性功能** | 无 | Session Memory Compact |

### 4.2 设计哲学差异

```
┌──────────────────────────────────────────────────────────────────┐
│                     设计哲学对比                                   │
│                                                                    │
│  Hermes: "保护头尾 + 摘要中间"                                     │
│  ═══════════════════════════════                                    │
│                                                                    │
│  ┌──────┐ ┌────────────────────────┐ ┌──────┐                    │
│  │ 头部 │ │     摘要 (中间区域)      │ │ 尾部 │                    │
│  │ 保护 │ │  结构化 13-section 摘要  │ │ 保护 │                    │
│  │(3条) │ │  保留关键决策和状态      │ │(动态)│                    │
│  └──────┘ └────────────────────────┘ └──────┘                    │
│                                                                    │
│  优势: 最近上下文完整保留，对话连贯性强                              │
│  劣势: 压缩率受限（头尾不压缩）                                    │
│                                                                    │
│  ─────────────────────────────────────────────────────────────    │
│                                                                    │
│  Claude Code: "全量摘要 + 附件重建"                                │
│  ═══════════════════════════════════                                │
│                                                                    │
│  ┌──────────────────────────────────────┐ ┌──────────────────┐    │
│  │        全量摘要 (9-section)           │ │  附件重建        │    │
│  │  Primary Request / Key Concepts /    │ │  最近5文件       │    │
│  │  Files and Code / Errors / ...       │ │  Plan + Skill    │    │
│  └──────────────────────────────────────┘ │  Agent + Delta   │    │
│                                           │  + Hooks         │    │
│                                           └──────────────────┘    │
│                                                                    │
│  优势: 压缩率更高，多层策略灵活应对不同场景                        │
│  劣势: 压缩后上下文可能丢失细节，依赖附件重建质量                  │
└──────────────────────────────────────────────────────────────────┘
```

### 4.3 压缩效果与权衡

| 权衡维度 | Hermes 选择 | Claude Code 选择 | 分析 |
|----------|------------|-----------------|------|
| **压缩激进度** | 保守（50%触发） | 激进（93%触发） | Hermes 更早介入，保留更多上下文 |
| **压缩粒度** | 粗粒度（全量） | 细粒度（5层渐进） | Claude Code 可根据场景选择最轻策略 |
| **信息保留** | 结构化13段 | 9段 + 附件重建 | Hermes 摘要更结构化，Claude Code 附件更丰富 |
| **成本控制** | 冷却期 + 反抖动 | 电路断路器 + 无LLM选项 | Claude Code 有更多零成本选项 |
| **安全性** | 双重脱敏 | 无内置 | Hermes 更适合处理敏感数据 |
| **扩展性** | 可插拔 ABC | 硬编码 | Hermes 更适合定制化需求 |
| **缓存利用** | 无 | Prompt Cache Sharing | Claude Code 在 API 层面更高效 |

---

## 5. 架构全景图

### 5.1 Hermes 压缩管线架构

```
┌──────────────────────────────────────────────────────────────────────┐
│                    Hermes Agent 压缩管线完整架构                       │
│                                                                       │
│  ┌─────────────┐                                                     │
│  │ 新消息到达   │                                                     │
│  └──────┬──────┘                                                     │
│         │                                                             │
│         v                                                             │
│  ┌─────────────┐     No     ┌──────────────────┐                     │
│  │should_compress│─────────>│  继续正常对话     │                     │
│  │ tokens>=50%? │           └──────────────────┘                     │
│  └──────┬──────┘                                                     │
│         │ Yes                                                         │
│         v                                                             │
│  ┌─────────────┐     Skip    ┌──────────────────┐                     │
│  │ 反抖动检查   │───────────>│  等待冷却期结束   │                     │
│  │ count>=2?   │            └──────────────────┘                     │
│  └──────┬──────┘                                                     │
│         │ Pass                                                        │
│         v                                                             │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    阶段1: 本地修剪                            │    │
│  │  ┌─────────┐    ┌──────────┐    ┌───────────┐               │    │
│  │  │ MD5去重 │───>│ 摘要替换  │───>│ JSON截断  │               │    │
│  │  │(Pass 1) │    │(Pass 2)  │    │(Pass 3)  │               │    │
│  │  └─────────┘    └──────────┘    └───────────┘               │    │
│  └──────────────────────────┬───────────────────────────────────┘    │
│                             │                                        │
│                             v                                        │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    阶段2: 边界确定                            │    │
│  │  protect_first_n → align_forward → tail_cut → last_user_msg  │    │
│  └──────────────────────────┬───────────────────────────────────┘    │
│                             │                                        │
│                             v                                        │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    阶段3: LLM 摘要                            │    │
│  │  序列化截断 → 构建请求 → LLM调用 → 后处理 → 缓存              │    │
│  │  预算: 20% 被压缩内容 (2000-12000 token)                      │    │
│  └──────────────────────────┬───────────────────────────────────┘    │
│                             │                                        │
│                             v                                        │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    阶段4: 消息组装                            │    │
│  │  head + [bridge?] + summary + [bridge?] + tail               │    │
│  │  角色交替保护                                                  │    │
│  └──────────────────────────┬───────────────────────────────────┘    │
│                             │                                        │
│                             v                                        │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    阶段5: 工具对清理                          │    │
│  │  移除孤立 tool_result → 插入 stub tool_result                 │    │
│  └──────────────────────────┬───────────────────────────────────┘    │
│                             │                                        │
│                             v                                        │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                    后处理                                     │    │
│  │  双重脱敏 (redact_sensitive_text)                             │    │
│  │  更新冷却期计时器                                              │    │
│  │  记录压缩统计                                                  │    │
│  └──────────────────────────┬───────────────────────────────────┘    │
│                             │                                        │
│                             v                                        │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │              ContextEngine ABC (可插拔接口)                    │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │    │
│  │  │ 默认引擎  │ │ 插件A    │ │ 插件B    │ │ 自定义   │       │    │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │    │
│  └──────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────┘
```

### 5.2 Claude Code 分层压缩架构

```
┌──────────────────────────────────────────────────────────────────────┐
│                 Claude Code 5层压缩架构                               │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐     │
│  │                    消息流入口                                 │     │
│  └──────────────────────────┬──────────────────────────────────┘     │
│                             │                                        │
│              ┌──────────────┼──────────────┐                         │
│              │              │              │                         │
│              v              v              v                         │
│  ┌───────────────┐ ┌──────────────┐ ┌───────────────┐               │
│  │  策略C: Snip  │ │  Token计数   │ │  时间监控     │               │
│  │  持续运行      │ │  每轮检查    │ │  空闲检测     │               │
│  └───────┬───────┘ └──────┬───────┘ └───────┬───────┘               │
│          │                │                 │                         │
│          v                v                 v                         │
│  ┌───────────────┐ ┌──────────────┐ ┌───────────────┐               │
│  │ 删除旧read/   │ │ 策略A检查    │ │ 策略B检查     │               │
│  │ search结果组   │ │ >=93%?      │ │ 空闲>阈值?   │               │
│  └───────┬───────┘ └──────┬───────┘ └───────┬───────┘               │
│          │                │                 │                         │
│          │         Yes    │          Yes    │                         │
│          │                v                 v                         │
│          │     ┌──────────────────────────────────┐                  │
│          │     │  优先: Session Memory Compact     │                  │
│          │     │  (策略E, 无LLM)                   │                  │
│          │     └──────────────┬───────────────────┘                  │
│          │                    │                                      │
│          │            成功?   │   失败?                              │
│          │           ┌────────┴────────┐                             │
│          │           v                 v                             │
│          │     ┌──────────┐    ┌──────────────────┐                 │
│          │     │ 返回结果  │    │ Auto Compact     │                 │
│          │     └──────────┘    │ (策略A, LLM摘要) │                 │
│          │                     └────────┬─────────┘                 │
│          │                              │                            │
│          │                     ┌────────┴────────┐                   │
│          │                     v                 v                   │
│          │              ┌──────────┐    ┌──────────────┐            │
│          │              │ 成功     │    │ 失败(计数++) │            │
│          │              │ 附件重建  │    │ >=3次?停止   │            │
│          │              └──────────┘    └──────┬───────┘            │
│          │                                     │                    │
│          │                              ┌──────┴──────┐             │
│          │                              v             v             │
│          │                     ┌──────────┐  ┌──────────────┐      │
│          │                     │ 继续     │  │ Reactive     │      │
│          │                     │ (重试)   │  │ Compact(策略D)│      │
│          │                     └──────────┘  └──────────────┘      │
│          │                                                          │
│          v                                                          │
│  ┌──────────────────────────────────────────────────────────┐       │
│  │  策略B: Microcompact (Cache Editing)                     │       │
│  │  通过 API cache_edits 删除旧工具结果 (不修改本地)         │       │
│  └──────────────────────────────────────────────────────────┘       │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────┐       │
│  │  Post-Compact 附件重建                                    │       │
│  │  最近5文件 + Plan + Skill + Agent + Delta + Hooks         │       │
│  └──────────────────────────────────────────────────────────┘       │
└──────────────────────────────────────────────────────────────────────┘
```

### 5.3 双系统决策流对比

```
┌──────────────────────────────────────────────────────────────────────┐
│                    双系统压缩决策流对比                                │
│                                                                       │
│  Hermes 决策流:                                                       │
│  ═══════════════                                                     │
│                                                                       │
│  新消息 → Token计数 → >=50%? → 反抖动? → 本地修剪 → 边界确定         │
│                                    │                                  │
│                                    No → 跳过                          │
│                                                                       │
│  → LLM摘要 → 组装消息 → 工具对清理 → 脱敏 → 完成                     │
│                                                                       │
│  特点: 线性管线，单次决策，全量压缩                                    │
│                                                                       │
│  ────────────────────────────────────────────────────────────────    │
│                                                                       │
│  Claude Code 决策流:                                                  │
│  ═══════════════════                                                  │
│                                                                       │
│  新消息 ─┬─→ Snip (持续) ──────────────────────────┬─→ 发送          │
│           │                                          │                │
│           ├─→ Token检查 ─→ >=93%? ─┬─Yes─→ SMC ──┬─→ 发送          │
│           │                          │         │    │                │
│           │                          │      失败   │                │
│           │                          │         v    │                │
│           │                          │     AutoCompact ─→ 附件重建  │
│           │                          │              │    │           │
│           │                          │         失败   │                │
│           │                          │             v   │                │
│           │                          │      电路断路器  │                │
│           │                          No            │    │                │
│           │                          └─────────────┘    │                │
│           │                                              │                │
│           ├─→ 空闲检查 ─→ 超时? ──Yes─→ Microcompact ──┘                │
│           │                          No                                   │
│           │                                                               │
│           └─→ API错误 ─→ prompt_too_long? ─→ Reactive Compact           │
│                                                                       │
│  特点: 多路径并行决策，分层渐进，可部分压缩                            │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 6. 摘要模板对比

### 6.1 Hermes 13段结构化模板

Hermes 的摘要模板包含 13 个结构化 section，确保信息分类清晰：

```
┌──────────────────────────────────────────────────────────────────┐
│              Hermes 摘要模板 (13 Sections)                        │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ 1.  Active Task      - 当前正在执行的任务                   │  │
│  │ 2.  Goal             - 对话的总体目标                       │  │
│  │ 3.  Constraints      - 已知的约束和限制                     │  │
│  │ 4.  Completed Actions - 已完成的操作列表                    │  │
│  │ 5.  Active State     - 当前的系统/应用状态                   │  │
│  │ 6.  In Progress      - 正在进行中的操作                     │  │
│  │ 7.  Blocked          - 被阻塞的操作及原因                   │  │
│  │ 8.  Key Decisions    - 已做出的关键决策                     │  │
│  │ 9.  Resolved Questions - 已解决的问题                       │  │
│  │ 10. Pending User Asks - 用户待回答的问题                    │  │
│  │ 11. Relevant Files   - 相关文件列表及用途                   │  │
│  │ 12. Remaining Work   - 剩余待完成的工作                     │  │
│  │ 13. Critical Context - 必须保留的关键上下文                 │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  输出格式: [CONTEXT COMPACTION — REFERENCE ONLY]                   │
│            后跟 13 个 section 的结构化文本                          │
└──────────────────────────────────────────────────────────────────┘
```

**摘要 Prompt 模板**：

```python
SUMMARY_PROMPT_TEMPLATE = """\
[CONTEXT COMPACTION — REFERENCE ONLY]

Please summarize the following conversation context into a structured format.
Focus on preserving information critical for continuing the task.

## Structure:
1. **Active Task**: What is currently being worked on
2. **Goal**: The overall objective of this conversation
3. **Constraints**: Any known constraints or limitations
4. **Completed Actions**: List of actions already taken
5. **Active State**: Current state of the system/application
6. **In Progress**: What is currently in progress
7. **Blocked**: Any blocked operations and why
8. **Key Decisions**: Important decisions that have been made
9. **Resolved Questions**: Questions that have been answered
10. **Pending User Asks**: Questions still awaiting user response
11. **Relevant Files**: Files that are relevant to the current task
12. **Remaining Work**: What still needs to be done
13. **Critical Context**: Any context that MUST be preserved

{previous_summary_section}

## Conversation to summarize:
{serialized_messages}

Budget: ~{budget} tokens
{focus_section}
"""
```

### 6.2 Claude Code 9段摘要模板

Claude Code 的摘要模板包含 9 个 section，输出格式使用 XML 标签：

```
┌──────────────────────────────────────────────────────────────────┐
│              Claude Code 摘要模板 (9 Sections)                    │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ 1.  Primary Request  - 用户的主要请求                       │  │
│  │ 2.  Key Concepts     - 关键概念和术语                       │  │
│  │ 3.  Files and Code   - 涉及的文件和代码                     │  │
│  │ 4.  Errors and Fixes - 遇到的错误及修复方法                 │  │
│  │ 5.  Problem Solving  - 问题解决过程                         │  │
│  │ 6.  All User Messages - 所有用户消息的记录                  │  │
│  │ 7.  Pending Tasks    - 待完成的任务                         │  │
│  │ 8.  Current Work     - 当前正在进行的工作                   │  │
│  │ 9.  Next Step        - 下一步计划                           │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  输出格式: <analysis>...</analysis><summary>...</summary>          │
└──────────────────────────────────────────────────────────────────┘
```

**摘要模板对比**：

| 维度 | Hermes (13段) | Claude Code (9段) |
|------|--------------|-------------------|
| **格式** | Markdown 标题 | XML 标签 (`<analysis>`/`<summary>`) |
| **任务追踪** | Active Task + In Progress + Blocked | Current Work + Next Step |
| **决策记录** | Key Decisions (独立 section) | 融合在 Problem Solving 中 |
| **用户意图** | Pending User Asks | All User Messages (完整记录) |
| **文件信息** | Relevant Files | Files and Code (含代码片段) |
| **错误处理** | 无独立 section | Errors and Fixes (独立 section) |
| **上下文保护** | Critical Context (独立 section) | 无独立 section |
| **约束记录** | Constraints (独立 section) | 无独立 section |
| **增量更新** | 支持 (`_previous_summary`) | 不支持 |

---

## 7. 关键代码片段

### 7.1 Hermes 触发与反抖动

```python
# 文件: agent/context_compressor.py

class ContextCompressor:
    def __init__(
        self,
        context_window: int = 200_000,
        compression_threshold: float = 0.5,  # 50% 触发
        protect_first_n: int = 3,
        tail_token_budget: int | None = None,
    ):
        self.context_window = context_window
        self.compression_threshold = compression_threshold
        self.protect_first_n = protect_first_n
        self.tail_token_budget = tail_token_budget or int(
            context_window * 0.15  # 默认 15% 尾部保护
        )
        self._ineffective_compression_count = 0
        self._last_compress_time = 0
        self._previous_summary = None

    def check_and_compress(
        self, messages: list[dict]
    ) -> list[dict]:
        """主入口: 检查并执行压缩。"""
        if not self.should_compress():
            return messages

        if not self._check_anti_bounce():
            return messages

        if not self._check_cooldown():
            return messages

        return self.compress(messages)
```

### 7.2 Hermes 本地修剪三遍扫描

```python
# 文件: agent/context_compressor.py

def _prune_old_tool_results(
    self, messages: list[dict]
) -> list[dict]:
    """三遍扫描修剪旧工具结果。"""

    # ═══ Pass 1: MD5 去重 ═══
    seen_hashes: dict[str, int] = {}
    pruned_indices: set[int] = set()

    for i, msg in enumerate(messages):
        if msg.get("role") == "tool" and "content" in msg:
            content = msg["content"]
            if isinstance(content, list):
                # 处理多部分内容
                content = json.dumps(content, sort_keys=True)
            content_hash = hashlib.md5(
                content.encode("utf-8")
            ).hexdigest()

            if content_hash in seen_hashes:
                pruned_indices.add(seen_hashes[content_hash])
            seen_hashes[content_hash] = i

    if pruned_indices:
        messages = [
            m for i, m in enumerate(messages)
            if i not in pruned_indices
        ]

    # ═══ Pass 2: 摘要替换 ═══
    for msg in messages:
        if msg.get("role") == "tool":
            content = msg.get("content", "")
            content_len = len(content) if isinstance(content, str) else len(
                json.dumps(content)
            )
            if content_len > 200:
                msg["content"] = self._summarize_tool_result(msg)

    # ═══ Pass 3: JSON 安全截断 ═══
    for msg in messages:
        if msg.get("role") == "assistant" and "tool_calls" in msg:
            for tc in msg["tool_calls"]:
                func = tc.get("function", {})
                args = func.get("arguments", "{}")
                if len(args) > 500:
                    func["arguments"] = self._safe_truncate_json(
                        args, max_length=500
                    )

    return messages
```

### 7.3 Hermes 边界确定算法

```python
# 文件: agent/context_compressor.py

def _determine_boundaries(
    self, messages: list[dict]
) -> tuple[int, int]:
    """确定压缩边界。

    算法步骤:
    1. 头部保护: 前 protect_first_n 条消息
    2. 前向对齐: 跳过孤立的 tool_result
    3. 尾部保护: 基于 token 预算 (1.5x soft ceiling)
    4. 用户消息保护: 确保最后 user 消息在尾部
    """
    n = len(messages)
    if n <= self.protect_first_n + 5:
        # 消息太少，不值得压缩
        return (0, 0)  # 不压缩

    # Step 1: 头部保护
    start = self.protect_first_n

    # Step 2: 前向对齐
    start = self._align_boundary_forward(messages, start)

    # Step 3: 尾部保护 (token 预算)
    # soft ceiling = tail_token_budget * 1.5
    soft_ceiling = int(self.tail_token_budget * 1.5)
    end = self._find_tail_cut_by_tokens(messages, soft_ceiling)

    # Step 4: 确保最后用户消息在尾部
    end = self._ensure_last_user_message_in_tail(messages, end)

    # 验证: 压缩区域必须有效
    if end <= start:
        return (0, 0)  # 无有效压缩区域

    return (start, end)
```

### 7.4 Hermes LLM 摘要生成

```python
# 文件: agent/context_compressor.py

def _generate_summary(
    self,
    messages: list[dict],
    start: int,
    end: int,
    topic: str | None = None,
) -> str:
    """生成结构化摘要。"""

    region = messages[start:end]

    # 计算预算
    region_tokens = sum(
        self._estimate_tokens(m) for m in region
    )
    budget = max(2000, min(12000, int(region_tokens * 0.2)))

    # 序列化 (头尾保留)
    serialized_parts = []
    for msg in region:
        role = msg.get("role", "unknown")
        content = self._extract_content(msg)

        if len(content) > 6000:
            content = (
                content[:4000]
                + "\n\n... [truncated] ...\n\n"
                + content[-1500:]
            )

        serialized_parts.append(f"[{role.upper()}] {content}")

    serialized = "\n\n".join(serialized_parts)

    # 构建增量更新 section
    prev_section = ""
    if self._previous_summary:
        prev_section = (
            "\n## Previous Summary (for incremental update):\n"
            f"{self._previous_summary}\n"
            "\nPlease UPDATE the previous summary with new information, "
            "not rewrite from scratch."
        )

    # 焦点压缩 section
    focus_section = ""
    if topic:
        focus_budget = int(budget * 0.65)
        focus_section = (
            f"\n## Focus Topic: {topic}\n"
            f"Allocate ~{focus_budget} tokens ({int(0.65*100)}% of budget) "
            f"to information related to '{topic}'.\n"
            f"The remaining ~{budget - focus_budget} tokens should cover "
            "other important context."
        )

    # 构建完整 prompt
    prompt = SUMMARY_PROMPT_TEMPLATE.format(
        previous_summary_section=prev_section,
        serialized_messages=serialized,
        budget=budget,
        focus_section=focus_section,
    )

    # LLM 调用
    response = self._call_llm(prompt, max_tokens=budget)

    # 后处理
    summary = f"[CONTEXT COMPACTION — REFERENCE ONLY]\n\n{response}"
    self._previous_summary = summary

    return summary
```

### 7.5 Claude Code Auto Compact 触发

```typescript
// Claude Code 运行时内部

const CONTEXT_RESERVE_TOKENS = 13_000;

function checkAutoCompact(
  messages: Message[],
  model: ModelInfo
): { shouldCompact: boolean; reason: string } {
  const effectiveWindow = model.contextWindow - CONTEXT_RESERVE_TOKENS;
  const currentTokens = countTokens(messages);

  if (currentTokens >= effectiveWindow) {
    return {
      shouldCompact: true,
      reason: `Token count ${currentTokens} exceeds effective window ${effectiveWindow}`,
    };
  }

  return { shouldCompact: false, reason: "" };
}

async function executeAutoCompact(
  messages: Message[],
  circuitBreaker: CompactCircuitBreaker
): Promise<Message[]> {
  if (!circuitBreaker.canAttempt()) {
    logger.warn("Circuit breaker open, skipping auto compact");
    return messages;
  }

  try {
    // 优先尝试 Session Memory Compact
    if (sessionMemoryAvailable) {
      const result = await sessionMemoryCompact(messages);
      if (tokenReduction(result) > MIN_EFFECTIVE_REDUCTION) {
        circuitBreaker.recordSuccess();
        return result;
      }
    }

    // 回退到完整 LLM 摘要
    const compacted = await fullLLMCompact(messages);
    circuitBreaker.recordSuccess();

    // Post-compact 附件重建
    return await rebuildAttachments(messages, compacted);
  } catch (error) {
    circuitBreaker.recordFailure();
    logger.error(`Auto compact failed: ${error}`);
    return messages;
  }
}
```

### 7.6 Claude Code Microcompact

```typescript
// Claude Code 运行时内部

interface MicrocompactResult {
  cacheEdits: CacheEdit[];
  estimatedSavings: number;
}

function executeMicrocompact(
  messages: Message[],
  lastAssistantTime: number
): MicrocompactResult | null {
  const IDLE_THRESHOLD = 5 * 60 * 1000; // 5分钟
  const idleTime = Date.now() - lastAssistantTime;

  if (idleTime < IDLE_THRESHOLD) {
    return null;
  }

  const cacheEdits: CacheEdit[] = [];
  let savings = 0;

  for (const msg of messages) {
    if (
      msg.role === "tool" &&
      msg.timestamp < lastAssistantTime &&
      msg.cacheId
    ) {
      cacheEdits.push({
        type: "delete",
        target: msg.cacheId,
      });
      savings += estimateTokenCount(msg);
    }
  }

  if (savings < MIN_MICROCOMPACT_SAVINGS) {
    return null;
  }

  return { cacheEdits, estimatedSavings: savings };
}
```

### 7.7 Claude Code Snip 策略

```typescript
// Claude Code 运行时内部

function executeSnip(messages: Message[]): Message[] {
  const SNIPPABLE_TOOLS = new Set([
    "Read", "Search", "Glob", "Grep", "LS"
  ]);
  const MAX_AGE_MS = 30 * 60 * 1000; // 30分钟
  const KEEP_RECENT_GROUPS = 3;

  // 按工具调用对分组
  const groups = groupByToolCallPair(messages);
  const now = Date.now();

  // 标记可删除的组
  const snippableIndices = new Set<number>();
  const toolGroups = groups.filter(g =>
    SNIPPABLE_TOOLS.has(g.toolName)
  );

  // 保留最近的 N 组
  const toSnip = toolGroups
    .filter(g => now - g.timestamp > MAX_AGE_MS)
    .slice(0, -KEEP_RECENT_GROUPS);

  for (const group of toSnip) {
    for (const idx of group.messageIndices) {
      snippableIndices.add(idx);
    }
  }

  return messages.filter((_, i) => !snippableIndices.has(i));
}
```

### 7.8 Claude Code 附件重建

```typescript
// Claude Code 运行时内部

interface Attachment {
  type: "file_snapshot" | "plan" | "skill" | "agent_state"
       | "delta" | "hooks";
  content: string;
  path?: string;
}

async function rebuildAttachments(
  original: Message[],
  compacted: Message[]
): Promise<Message[]> {
  const attachments: Attachment[] = [];

  // 最近 5 个文件
  const recentFiles = trackRecentFiles(original, { limit: 5 });
  for (const file of recentFiles) {
    try {
      const content = await fs.readFile(file.path, "utf-8");
      attachments.push({
        type: "file_snapshot",
        path: file.path,
        content: content.slice(0, 3000), // 限制大小
      });
    } catch {
      // 文件可能已被删除
    }
  }

  // Plan
  const plan = extractPlan(original);
  if (plan) attachments.push({ type: "plan", content: plan });

  // Skill
  const skill = detectActiveSkill(original);
  if (skill) attachments.push({ type: "skill", content: skill });

  // Agent 状态
  const agent = extractAgentState(original);
  if (agent) attachments.push({ type: "agent_state", content: agent });

  // Delta
  const delta = await computeWorkingDelta();
  if (delta) attachments.push({ type: "delta", content: delta });

  // Hooks
  const hooks = getActiveHooks();
  if (hooks.length > 0) {
    attachments.push({
      type: "hooks",
      content: JSON.stringify(hooks),
    });
  }

  // 注入到压缩消息中
  if (attachments.length === 0) return compacted;

  const attachmentContent = attachments
    .map(a => formatAttachment(a))
    .join("\n\n");

  const attachmentMsg: Message = {
    role: "user",
    content: `[COMPACT ATTACHMENTS]\n${attachmentContent}`,
  };

  // 插入到摘要之后、最近消息之前
  const insertIdx = findInsertionPoint(compacted);
  return [
    ...compacted.slice(0, insertIdx),
    attachmentMsg,
    ...compacted.slice(insertIdx),
  ];
}
```

---

## 8. 高级特性

### 8.1 Hermes 焦点压缩

Hermes 支持通过 `/compress <topic>` 命令进行焦点压缩，将大部分摘要预算分配给指定主题：

```python
# 用户输入: /compress authentication
# 解析 topic = "authentication"

def compress_with_topic(
    self, messages: list[dict], topic: str
) -> list[dict]:
    """焦点压缩: 集中保留与 topic 相关的信息。

    预算分配:
    - 焦点内容: 60-70% 摘要预算
    - 其他内容: 30-40% 摘要预算
    """
    # 确定边界
    start, end = self._determine_boundaries(messages)
    if end <= start:
        return messages

    # 生成焦点摘要
    summary = self._generate_summary(
        messages, start, end, topic=topic
    )

    # 组装
    return self._assemble_compressed_messages(
        messages, start, end, summary
    )
```

**焦点压缩 vs 普通压缩**：

```
┌──────────────────────────────────────────────────────────┐
│              焦点压缩预算分配                               │
│                                                            │
│  普通压缩 (/compress):                                     │
│  ┌────────────────────────────────────────────┐           │
│  │          100% 预算均匀分配                  │           │
│  │  Active Task | Goal | Files | ... | Context │           │
│  └────────────────────────────────────────────┘           │
│                                                            │
│  焦点压缩 (/compress authentication):                      │
│  ┌──────────────────────┬─────────────────┐              │
│  │   65% 焦点预算        │  35% 其他预算    │              │
│  │  authentication 相关  │  其余上下文      │              │
│  │  - auth flow         │  - Active Task   │              │
│  │  - token handling    │  - Goal          │              │
│  │  - session mgmt      │  - Other Files   │              │
│  │  - auth files        │  - ...           │              │
│  └──────────────────────┴─────────────────┘              │
└──────────────────────────────────────────────────────────┘
```

### 8.2 Hermes 迭代增量摘要

Hermes 的摘要支持增量更新，而非每次从头生成：

```python
def _build_summary_prompt(
    self,
    serialized: str,
    budget: int,
    topic: str | None,
    focus_budget: int,
    previous_summary: str | None,
) -> str:
    """构建摘要 prompt，支持增量更新。"""

    # 增量更新 section
    incremental_section = ""
    if previous_summary:
        incremental_section = f"""
## Previous Summary (for incremental update):

{previous_summary}

IMPORTANT: UPDATE the previous summary with new information.
Do NOT rewrite from scratch. Preserve information from the
previous summary that is still relevant. Add new information
and remove information that is no longer relevant.
"""

    # 如果是第一次摘要，使用完整生成指令
    if not previous_summary:
        incremental_section = """
IMPORTANT: Generate a comprehensive summary from scratch.
This is the first compression for this conversation.
"""

    return f"""
{incremental_section}

## New conversation context to incorporate:
{serialized}

Budget: ~{budget} tokens
"""
```

**增量更新 vs 全量重写**：

```
第1次压缩 (全量生成):
  对话历史 [M0...M50] → 生成摘要 S1

第2次压缩 (增量更新):
  对话历史 [M0...M100]
  ├── 旧摘要 S1 (作为参考)
  └── 新内容 [M51...M100] (需要合并)
  → 更新摘要 S2 (基于 S1 增量更新)

第3次压缩 (增量更新):
  对话历史 [M0...M150]
  ├── 旧摘要 S2 (作为参考)
  └── 新内容 [M101...M150] (需要合并)
  → 更新摘要 S3 (基于 S2 增量更新)

优势:
- 信息连续性更好 (不会因重写丢失旧信息)
- LLM prompt 更短 (只需处理增量)
- 摘要质量更稳定 (基于已有结构更新)
```

### 8.3 Claude Code Prompt Cache Sharing

Claude Code 利用 Anthropic API 的 Prompt Caching 特性优化压缩后的 token 使用：

```
┌──────────────────────────────────────────────────────────────┐
│              Prompt Cache Sharing 工作原理                     │
│                                                                │
│  压缩前 (无缓存):                                              │
│  ┌──────────────────────────────────────────────┐             │
│  │ [system] [user] [assistant] [tool] ... [user]│             │
│  │  全部 token 需要重新计算                      │             │
│  │  成本: 100% tokens                           │             │
│  └──────────────────────────────────────────────┘             │
│                                                                │
│  压缩后 (启用缓存):                                            │
│  ┌──────────────────────────────────────────────┐             │
│  │ [system+summary] (缓存命中) │ [recent msgs]  │             │
│  │  ~70% tokens (缓存)         │ ~30% (新token) │             │
│  │  成本: 30% tokens + 缓存读取费                │             │
│  └──────────────────────────────────────────────┘             │
│                                                                │
│  效果: 压缩后的 system+summary 部分可跨轮次缓存复用            │
│        显著降低每轮 API 调用的 token 成本                      │
└──────────────────────────────────────────────────────────────┘
```

### 8.4 Claude Code 部分压缩

Claude Code 支持通过 `from`/`up_to` 参数指定压缩范围，实现部分压缩：

```typescript
interface CompactOptions {
  /** 从第几条消息开始压缩 (默认: 0) */
  from?: number;
  /** 压缩到第几条消息 (默认: 倒数第N条) */
  up_to?: number;
  /** 自定义压缩指令 */
  instructions?: string;
}

async function compact(
  messages: Message[],
  options: CompactOptions = {}
): Promise<Message[]> {
  const {
    from = 0,
    up_to = messages.length - RECENT_KEEP_COUNT,
    instructions,
  } = options;

  // 仅压缩指定范围
  const compactRegion = messages.slice(from, up_to);
  const head = messages.slice(0, from);
  const tail = messages.slice(up_to);

  // 生成摘要
  const summary = await generateSummary(
    compactRegion,
    instructions
  );

  // 组装
  return [...head, summaryMessage(summary), ...tail];
}
```

---

## 9. 附录

### 附录A：Hermes 工具结果专用摘要格式（20+种）

```python
# 文件: agent/context_compressor.py

TOOL_RESULT_FORMATS = {
    # 文件操作类
    "file_read": (
        lambda msg: (
            f"[Read] {msg['metadata']['path']} "
            f"(L{msg['metadata'].get('start_line', '?')}"
            f"-L{msg['metadata'].get('end_line', '?')}, "
            f"{len(msg['content'])} chars)"
        )
    ),
    "file_write": (
        lambda msg: (
            f"[Write] {msg['metadata']['path']} "
            f"({len(msg['content'])} chars written)"
        )
    ),
    "file_edit": (
        lambda msg: (
            f"[Edit] {msg['metadata']['path']} "
            f"({msg['metadata'].get('changes', 0)} changes)"
        )
    ),
    "glob": (
        lambda msg: (
            f"[Glob] {msg['metadata'].get('pattern', '?')} "
            f"→ {msg['metadata'].get('match_count', 0)} files"
        )
    ),
    "grep": (
        lambda msg: (
            f"[Grep] '{msg['metadata'].get('pattern', '?')}' "
            f"in {msg['metadata'].get('path', '?')} "
            f"→ {msg['metadata'].get('match_count', 0)} matches"
        )
    ),

    # 搜索类
    "web_search": (
        lambda msg: (
            f"[Search] {msg['metadata'].get('query', '?')} "
            f"→ {msg['metadata'].get('result_count', 0)} results"
        )
    ),
    "web_fetch": (
        lambda msg: (
            f"[Fetch] {msg['metadata'].get('url', '?')[:80]} "
            f"({len(msg['content'])} chars)"
        )
    ),

    # 代码执行类
    "code_exec": (
        lambda msg: (
            f"[Exec] exit={msg['metadata'].get('exit_code', '?')}, "
            f"stdout={msg['metadata'].get('stdout_len', 0)}chars, "
            f"stderr={msg['metadata'].get('stderr_len', 0)}chars"
        )
    ),
    "shell": (
        lambda msg: (
            f"[Shell] {msg['metadata'].get('command', '?')[:60]} "
            f"→ exit={msg['metadata'].get('exit_code', '?')}"
        )
    ),

    # LLM 类
    "llm_call": (
        lambda msg: (
            f"[LLM] model={msg['metadata'].get('model', '?')}, "
            f"tokens={msg['metadata'].get('total_tokens', '?')}, "
            f"latency={msg['metadata'].get('latency_ms', '?')}ms"
        )
    ),

    # 系统类
    "ls": (
        lambda msg: (
            f"[LS] {msg['metadata'].get('path', '?')} "
            f"→ {msg['metadata'].get('item_count', 0)} items"
        )
    ),
    "stat": (
        lambda msg: (
            f"[Stat] {msg['metadata'].get('path', '?')} "
            f"({msg['metadata'].get('size', 0)} bytes)"
        )
    ),

    # Git 类
    "git_status": (
        lambda msg: (
            f"[Git Status] "
            f"{msg['metadata'].get('modified', 0)}M "
            f"{msg['metadata'].get('added', 0)}A "
            f"{msg['metadata'].get('deleted', 0)}D"
        )
    ),
    "git_diff": (
        lambda msg: (
            f"[Git Diff] {msg['metadata'].get('file', '?')} "
            f"({msg['metadata'].get('changes', 0)} lines changed)"
        )
    ),
    "git_log": (
        lambda msg: (
            f"[Git Log] {msg['metadata'].get('count', 0)} commits"
        )
    ),

    # 数据库类
    "db_query": (
        lambda msg: (
            f"[DB Query] {msg['metadata'].get('table', '?')} "
            f"→ {msg['metadata'].get('rows', 0)} rows"
        )
    ),

    # HTTP 类
    "http_request": (
        lambda msg: (
            f"[HTTP] {msg['metadata'].get('method', '?')} "
            f"{msg['metadata'].get('url', '?')[:60]} "
            f"→ {msg['metadata'].get('status', '?')}"
        )
    ),

    # 其他
    "screenshot": (
        lambda msg: (
            f"[Screenshot] {msg['metadata'].get('dimensions', '?')} "
            f"({msg['metadata'].get('size_bytes', 0)} bytes)"
        )
    ),
    "memory_store": (
        lambda msg: (
            f"[Memory Store] key={msg['metadata'].get('key', '?')}"
        )
    ),
    "memory_recall": (
        lambda msg: (
            f"[Memory Recall] "
            f"→ {msg['metadata'].get('result_count', 0)} results"
        )
    ),
    "todo_update": (
        lambda msg: (
            f"[Todo] {msg['metadata'].get('action', '?')} "
            f"item={msg['metadata'].get('item_id', '?')}"
        )
    ),
}
```

### 附录B：Hermes ContextEngine ABC 接口定义

```python
# 文件: agent/context_engine.py

from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from typing import Any


@dataclass
class CompressionStats:
    """压缩统计信息。"""
    original_tokens: int = 0
    compressed_tokens: int = 0
    reduction_ratio: float = 0.0
    compression_time_ms: float = 0.0
    llm_calls: int = 0
    llm_tokens_used: int = 0
    strategy_used: str = ""
    messages_before: int = 0
    messages_after: int = 0
    metadata: dict[str, Any] = field(default_factory=dict)

    @property
    def is_effective(self) -> bool:
        """压缩是否有效 (至少减少 10%)。"""
        return self.reduction_ratio >= 0.10


class ContextEngine(ABC):
    """上下文引擎抽象基类。

    所有压缩策略必须实现此接口。
    支持运行时切换不同的压缩实现。
    """

    @abstractmethod
    def should_compress(self, messages: list[dict]) -> bool:
        """判断当前消息列表是否需要压缩。

        Args:
            messages: 当前消息列表

        Returns:
            True 表示需要压缩
        """
        ...

    @abstractmethod
    async def compress(
        self,
        messages: list[dict],
        topic: str | None = None,
    ) -> tuple[list[dict], CompressionStats]:
        """执行上下文压缩。

        Args:
            messages: 当前消息列表
            topic: 可选的焦点压缩主题

        Returns:
            (压缩后的消息列表, 压缩统计)
        """
        ...

    @abstractmethod
    def get_stats(self) -> CompressionStats:
        """获取最近一次压缩的统计信息。"""
        ...

    @abstractmethod
    def reset(self) -> None:
        """重置压缩器状态 (清除缓存、计数器等)。"""
        ...

    @property
    @abstractmethod
    def name(self) -> str:
        """引擎名称。"""
        ...

    @property
    @abstractmethod
    def description(self) -> str:
        """引擎描述。"""
        ...


class ContextEngineRegistry:
    """上下文引擎注册表，管理可用的压缩引擎。"""

    def __init__(self):
        self._engines: dict[str, ContextEngine] = {}
        self._active_engine: str | None = None

    def register(self, engine: ContextEngine) -> None:
        """注册压缩引擎。"""
        self._engines[engine.name] = engine
        if self._active_engine is None:
            self._active_engine = engine.name

    def get(self, name: str | None = None) -> ContextEngine:
        """获取压缩引擎。"""
        key = name or self._active_engine
        if key not in self._engines:
            raise ValueError(f"Unknown engine: {key}")
        return self._engines[key]

    def set_active(self, name: str) -> None:
        """设置活跃引擎。"""
        if name not in self._engines:
            raise ValueError(f"Unknown engine: {name}")
        self._active_engine = name

    def list_engines(self) -> list[str]:
        """列出所有可用引擎。"""
        return list(self._engines.keys())
```

### 附录C：Claude Code 压缩错误恢复策略

```
┌──────────────────────────────────────────────────────────────────┐
│              Claude Code 压缩错误恢复策略                          │
│                                                                    │
│  错误类型              │ 恢复策略                                 │
│  ─────────────────────┼────────────────────────────────────────  │
│  LLM 调用失败          │ 电路断路器计数 +1, 重试 (最多3次)       │
│  prompt_too_long      │ Reactive Compact 紧急压缩               │
│  压缩后仍然超长        │ 递归压缩 (最多2层)                      │
│  Session Memory 失败   │ 回退到 Auto Compact                     │
│  Cache Edit 失败       │ 回退到本地 Snip                         │
│  附件重建失败          │ 跳过附件，仅保留摘要                    │
│  电路断路器打开        │ 停止自动压缩, 等待用户手动 /compact     │
│                                                                    │
│  递归压缩保护:                                                     │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  第1次压缩失败 → 尝试更激进的压缩参数                     │    │
│  │  第2次压缩失败 → 尝试删除更多消息                         │    │
│  │  第3次压缩失败 → 电路断路器打开, 停止自动压缩             │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

### 附录D：术语表

| 术语 | 英文 | 说明 |
|------|------|------|
| 上下文压缩 | Context Compaction / Compression | 将长对话历史压缩为更紧凑的表示 |
| 摘要 | Summary | LLM 生成的对话历史结构化摘要 |
| 工具结果 | Tool Result | LLM 调用工具后返回的结果消息 |
| 工具调用对 | Tool Call Pair | assistant 的 tool_call + tool 的 tool_result |
| 孤立工具结果 | Orphan Tool Result | 没有对应 tool_call 的 tool_result |
| 头部保护 | Head Protection | 保留消息序列开头的若干条消息 |
| 尾部保护 | Tail Protection | 保留消息序列末尾的若干条消息 |
| 反抖动 | Anti-bounce | 防止压缩无效时反复触发的机制 |
| 冷却期 | Cooldown | 两次压缩之间的最小时间间隔 |
| 电路断路器 | Circuit Breaker | 连续失败达到阈值后停止尝试的模式 |
| 焦点压缩 | Focus Compression | 集中保留与特定主题相关信息的压缩 |
| 增量摘要 | Incremental Summary | 基于前一次摘要进行更新的摘要方式 |
| 缓存编辑 | Cache Editing | 通过 API 修改 prompt 缓存而不修改本地数据 |
| 附件重建 | Attachment Rebuild | 压缩后重新注入关键上下文信息 |
| Snip | Snip | 删除旧工具结果组的轻量压缩策略 |
| Microcompact | Microcompact | 基于时间触发的轻量压缩，使用缓存编辑 |
| 脱敏 | Redaction | 移除或替换敏感信息的过程 |
| 可插拔 | Pluggable | 支持运行时替换实现组件的架构特性 |
| 序列化截断 | Serialization Truncation | 长消息保留头尾、截断中间的序列化策略 |
| 角色交替保护 | Role Alternation Protection | 避免连续相同角色消息的机制 |

### 附录E：参考资料

| 资源 | 说明 |
|------|------|
| Hermes `agent/context_compressor.py` | Hermes Agent 上下文压缩器源码（1229行） |
| Claude Code Runtime | Claude Code 内置压缩策略实现 |
| Anthropic Prompt Caching | Anthropic API Prompt Caching 文档 |
| Anthropic Cache Editing | Anthropic API Cache Editing 功能文档 |
| Circuit Breaker Pattern | 电路断路器设计模式 |

---

> **文档版本**: v1.0
> **生成日期**: 2026-04-22
> **分析范围**: Hermes Agent `context_compressor.py` + Claude Code 内置压缩系统
> **对比维度**: 触发机制、压缩策略、摘要模板、错误恢复、架构设计
