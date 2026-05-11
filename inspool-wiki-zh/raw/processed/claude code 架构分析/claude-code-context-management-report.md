---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_上下文管理机制]]
ingest_group: claude-code-架构分析
---

# Claude Code 上下文管理机制深度分析报告

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha)（Claude Code 泄露源码修复版）的源码级分析

---

## 目录

1. [核心问题：LLM 无记忆](#1-核心问题llm-无记忆)
2. [上下文窗口的组成](#2-上下文窗口的组成)
3. [上下文组装流程](#3-上下文组装流程)
4. [系统提示词构建](#4-系统提示词构建)
5. [Token 预算管理](#5-token-预算管理)
6. [五级压缩策略](#6-五级压缩策略)
7. [上下文不足的多层防御](#7-上下文不足的多层防御)
8. [警告阈值体系](#8-警告阈值体系)
9. [总结](#9-总结)

---

## 1. 核心问题：LLM 无记忆

### 1.1 LLM 的本质

LLM 是一个**无状态纯函数**：

```
f(context_window) → next_token
```

它没有任何内部记忆。每次 API 调用都是独立的——模型不知道你上一轮说了什么，也不知道你是谁。

### 1.2 "多轮对话"的真相

所谓的"多轮对话记忆"，完全是 **Harness（Claude Code）的功劳**：

```
┌─────────────────────────────────────────────────────┐
│  Claude Code (Harness)                              │
│                                                     │
│  mutableMessages: Message[]  ← 这就是全部"记忆"     │
│                                                     │
│  每轮对话:                                           │
│  1. 把新用户消息 push 到数组                          │
│  2. 把整个数组 + 系统提示词 + 工具定义 打包            │
│  3. 发送给 API                                       │
│  4. 把 API 响应也 push 到数组                         │
│  5. 如果有工具调用 → 执行 → 结果回填到数组 → 再次调用  │
│                                                     │
│  模型"记得"历史，是因为历史作为文本塞在了 prompt 里    │
└─────────────────────────────────────────────────────┘
```

### 1.3 这带来的核心矛盾

```
想要"记得多" → 历史消息多 → 上下文占用大 → 两个问题：
                                    ├─ 超出 200K tokens 窗口限制 → 必须压缩
                                    └─ 每个 token 都要花钱 → 对话越长越贵
```

---

## 2. 上下文窗口的组成

### 2.1 一次 API 调用的完整上下文

```
┌──────────────────────────────────────────────────────────┐
│  Context Window (200K tokens 上限)                        │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │ 1. System Prompt（系统提示词）        ≈ 8,000 tok  │  │
│  │    "你是 Claude Code，拥有 30+ 工具..."             │  │
│  ├────────────────────────────────────────────────────┤  │
│  │ 2. Tool Definitions（工具定义）       ≈ 15,000 tok │  │
│  │    30+ 工具的完整 JSON Schema                       │  │
│  ├────────────────────────────────────────────────────┤  │
│  │ 3. Conversation History（对话历史）   ≈ 变化很大   │  │
│  │    [user] 帮我写个 hello.py                           │  │
│  │    [assistant] 好的... + FileWriteTool 调用          │  │
│  │    [user] (工具结果)                                 │  │
│  │    [assistant] 文件已创建完成！                       │  │
│  │    ... (随对话轮次增长)                              │  │
│  ├────────────────────────────────────────────────────┤  │
│  │ 4. Current User Input（当前输入）     ≈ 50 tokens  │  │
│  │    "现在帮我运行一下"                                │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  固定开销: ≈ 23,000 tokens (每轮都要带)                   │
│  增长部分: 对话历史 (随轮次线性增长)                       │
│  输出空间: 200K - 输入 tokens                             │
└──────────────────────────────────────────────────────────┘
```

### 2.2 固定开销 vs 增长部分

| 组成部分 | Token 数量 | 特性 |
|---------|-----------|------|
| System Prompt | ~8,000 | 固定，每轮必带 |
| Tool Definitions | ~15,000 | 固定，每轮必带（30+ 工具） |
| Conversation History | 0 ~ 170,000+ | 随对话轮次线性增长 |
| Current Input | ~50 | 固定，当前轮次输入 |

> **关键洞察**：光系统提示词 + 工具定义就吃掉了 ~23K tokens（占 200K 的 11.5%）。这就是为什么 Claude Code 有 `ToolSearchTool`——当工具太多时，只发送部分工具定义，按需加载。

---

## 3. 上下文组装流程

### 3.1 每轮查询的组装顺序

在 `query.ts` 的查询循环中，上下文按以下优先级组装：

```
┌─────────────────────────────────────────────────────────────┐
│  上下文组装管线 (query.ts)                                    │
│                                                             │
│  Step 1: getMessagesAfterCompactBoundary(messages)           │
│          → 取压缩边界之后的消息（跳过已压缩的历史）            │
│                                                             │
│  Step 2: applyToolResultBudget()                             │
│          → 限制工具结果大小，防止单个工具结果占用过多空间      │
│                                                             │
│  Step 3: snipCompactIfNeeded()                               │
│          → Snip 裁剪（按标记裁剪历史中的特定段落）            │
│                                                             │
│  Step 4: microcompact()                                      │
│          → 微型压缩（缓存编辑 / 时间触发）                    │
│                                                             │
│  Step 5: contextCollapse.applyCollapsesIfNeeded()            │
│          → 上下文折叠（CONTEXT_COLLAPSE feature）             │
│                                                             │
│  Step 6: prependUserContext(messagesForQuery, userContext)    │
│          → 注入用户上下文（工作目录、环境信息等）              │
│                                                             │
│  Step 7: appendSystemContext(systemPrompt, systemContext)     │
│          → 追加系统上下文                                    │
│                                                             │
│  最终输出: 组装好的 messages 数组 → 发送给 API               │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 源码位置

```typescript
// query.ts — 查询循环中的上下文组装
let messagesForQuery = getMessagesAfterCompactBoundary(messages)
messagesForQuery = applyToolResultBudget(messagesForQuery)

// Snip 裁剪（在 microcompact 之前执行）
let snipTokensFreed = 0
if (feature('HISTORY_SNIP')) {
  const snipResult = snipModule!.snipCompactIfNeeded(messagesForQuery)
  messagesForQuery = snipResult.messages
  snipTokensFreed = snipResult.tokensFreed
}

// 微型压缩
const mcResult = await microCompact(messagesForQuery, querySource, ...)
messagesForQuery = mcResult.messages

// 上下文折叠
if (contextCollapse) {
  messagesForQuery = contextCollapse.applyCollapsesIfNeeded(messagesForQuery, ...)
}

// 注入上下文
messagesForQuery = prependUserContext(messagesForQuery, userContext)
systemPrompt = appendSystemContext(systemPrompt, systemContext)
```

---

## 4. 系统提示词构建

### 4.1 优先级顺序

系统提示词按以下优先级构建（高优先级覆盖低优先级）：

```
优先级 0: overrideSystemPrompt
  └─ 完全替换所有其他提示词（SDK 模式使用）

优先级 1: Coordinator 模式提示词
  └─ 当 COORDINATOR_MODE 启用时，使用协调器专用提示词

优先级 2: Agent 系统提示词
  └─ 子 Agent 运行时使用（如 Explore Agent、Plan Agent）

优先级 3: 自定义系统提示词
  └─ 用户通过 --system-prompt 指定

优先级 4: 默认系统提示词
  └─ 标准 Claude Code 提示词（包含工具说明、行为规范等）

始终追加: appendSystemPrompt
  └─ 无论哪种优先级，始终追加在末尾
```

### 4.2 源码实现

```typescript
// src/utils/systemPrompt.ts
export function buildEffectiveSystemPrompt({
  mainThreadAgentDefinition, toolUseContext,
  customSystemPrompt, defaultSystemPrompt,
  appendSystemPrompt, overrideSystemPrompt
}) {
  // 优先级 0: 完全覆盖
  if (overrideSystemPrompt) return asSystemPrompt([overrideSystemPrompt])

  // 优先级 1: Coordinator 模式
  if (coordinatorMode && !mainThreadAgentDefinition) {
    return asSystemPrompt([
      getCoordinatorSystemPrompt(),
      ...(appendSystemPrompt ? [appendSystemPrompt] : [])
    ])
  }

  // 优先级 2-4: Agent / Custom / Default
  return asSystemPrompt([
    ...(agentSystemPrompt ? [agentSystemPrompt]
      : customSystemPrompt ? [customSystemPrompt]
      : defaultSystemPrompt),
    ...(appendSystemPrompt ? [appendSystemPrompt] : []),
  ])
}
```

### 4.3 在 QueryEngine 中的完整组装

```typescript
// src/QueryEngine.ts — submitMessage 方法中
const { defaultSystemPrompt, userContext, systemContext } =
  await fetchSystemPromptParts({
    tools, mainLoopModel, additionalWorkingDirectories,
    mcpClients, customSystemPrompt
  })

const systemPrompt = asSystemPrompt([
  ...(customPrompt !== undefined ? [customPrompt] : defaultSystemPrompt),
  ...(memoryMechanicsPrompt ? [memoryMechanicsPrompt] : []),
  ...(appendSystemPrompt ? [appendSystemPrompt] : []),
])
```

---

## 5. Token 预算管理

### 5.1 用户指定预算

支持用户通过自然语言指定 token 预算：

```typescript
// src/utils/tokenBudget.ts
// 支持三种格式:
"+500k"                    // 简写开头
"完成这个任务 +500k"        // 简写结尾
"use 500k tokens"           // 详细格式

const MULTIPLIERS = { k: 1_000, m: 1_000_000, b: 1_000_000_000 }
```

### 5.2 预算执行机制

在查询循环中，通过 `createBudgetTracker` 和 `checkTokenBudget` 实现：

```typescript
// 当 token 使用达到预算百分比时，注入继续消息
export function getBudgetContinuationMessage(pct, turnTokens, budget): string {
  return `Stopped at ${pct}% of token target (${fmt(turnTokens)} / ${fmt(budget)}). Keep working — do not summarize.`
}
```

---

## 6. 五级压缩策略

Claude Code 实现了**五级**上下文压缩策略，按执行顺序排列：

```
┌─────────────────────────────────────────────────────────────┐
│                    压缩策略执行顺序                            │
│                                                             │
│  Level 1: Snip Compact（历史裁剪）                           │
│  ├─ 触发: 检测 <snip_boundary> 标记                         │
│  ├─ 执行: 裁剪标记之间的历史段落                             │
│  └─ 特点: 与 microcompact 不互斥，可同时运行                  │
│                                                             │
│  Level 2: Microcompact（微型压缩）                           │
│  ├─ 2a: Cached Microcompact（缓存编辑）                     │
│  │   ├─ 触发: 工具结果数量超过 GrowthBook 配置阈值           │
│  │   └─ 执行: 通过 API cache_edits 删除旧工具结果            │
│  ├─ 2b: Time-Based Microcompact（时间触发）                  │
│  │   ├─ 触发: 距上次 assistant 消息超过 60 分钟              │
│  │   └─ 执行: 替换旧工具结果为 "[Old tool result cleared]"  │
│  └─ 特点: 不修改本地消息，保持 prompt cache 有效              │
│                                                             │
│  Level 3: Context Collapse（上下文折叠）                     │
│  ├─ 触发: CONTEXT_COLLAPSE feature gate                     │
│  ├─ 执行: 将消息折叠为更紧凑的表示                           │
│  └─ 特点: 实验性功能                                         │
│                                                             │
│  Level 4: Auto Compact（主动式自动压缩）                     │
│  ├─ 触发: token 用量 ≥ effectiveContextWindow - 13,000      │
│  ├─ 执行: 调用 LLM 生成历史总结，替换原始消息                │
│  └─ 特点: 最主要的压缩手段，有熔断器保护                     │
│                                                             │
│  Level 5: Reactive Compact（被动式压缩）                     │
│  ├─ 触发: API 返回 413 prompt-too-long 错误                 │
│  ├─ 执行: 紧急压缩后重试 API 调用                           │
│  └─ 特点: 最后的兜底策略                                     │
└─────────────────────────────────────────────────────────────┘
```

### 6.1 Auto Compact — 主动式自动压缩

**源码**: `src/services/compact/autoCompact.ts`

#### 触发阈值

```
autocompactThreshold = modelContextWindow - min(modelMaxOutput, 20,000) - 13,000
```

以 Claude 200K 上下文窗口为例：
```
200,000 - 20,000 (预留输出) - 13,000 (缓冲) = 167,000 tokens
```

当对话历史 token 数 ≥ 167,000 时，触发自动压缩。

#### 压缩流程

```
shouldAutoCompact 判定需要压缩
  │
  ├─ 优先尝试: Session Memory Compact
  │   ├─ 条件: tengu_session_memory + tengu_sm_compact 启用
  │   ├─ 执行: 将历史写入 session memory 文件，而非 LLM 总结
  │   └─ 保留: 10K ~ 40K tokens 的最近消息
  │
  └─ 回退: 传统 LLM 总结压缩
      │
      ├─ 1. 执行 pre-compact hooks
      ├─ 2. 构建 compact prompt（要求 9 个部分的总结）
      ├─ 3. 调用 LLM 生成总结
      │   ├─ 优先: runForkedAgent（复用主线程 prompt cache）
      │   └─ 回退: queryModelWithStreaming（直接流式调用）
      ├─ 4. 清理 readFileState, loadedNestedMemoryPaths
      ├─ 5. 生成 post-compact attachments
      │   ├─ 最近访问的文件（最多 5 个，总预算 50K tokens）
      │   ├─ 当前计划文件
      │   ├─ 已调用技能（总预算 25K tokens）
      │   └─ 异步 Agent 状态
      ├─ 6. 执行 session start hooks
      ├─ 7. 创建 boundary marker + summary messages
      └─ 8. 执行 post-compact hooks
```

#### 压缩提示词要求（9 个部分）

```typescript
// src/services/compact/prompt.ts
const NO_TOOLS_PREAMBLE = `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.
- Tool calls will be REJECTED and will waste your only turn.
- Your entire response must be plain text: an <analysis> block followed by a <summary> block.`

// 总结必须包含的 9 个部分:
// 1. Primary Request and Intent     — 主要请求和意图
// 2. Key Technical Concepts          — 关键技术概念
// 3. Files and Code Sections         — 文件和代码段（含完整代码）
// 4. Errors and Fixes                — 错误和修复
// 5. Problem Solving                 — 问题解决过程
// 6. All User Messages               — 所有用户消息
// 7. Pending Tasks                   — 待完成任务
// 8. Current Work                    — 当前工作状态
// 9. Optional Next Step              — 下一步（需引用原文）
```

#### 熔断器机制

```typescript
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3

// 连续 3 次压缩失败后，停止重试，避免死循环
if (tracking?.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES) {
  return { wasCompacted: false }
}
```

#### Prompt-Too-Long 重试

当压缩请求本身也触发 prompt-too-long 时：

```typescript
for (;;) {
  summaryResponse = await streamCompactSummary({...})
  if (!summary?.startsWith(PROMPT_TOO_LONG_ERROR_MESSAGE)) break

  ptlAttempts++
  // 最多 3 次重试，每次从最旧的 API round 开始丢弃消息
  const truncated = ptlAttempts <= MAX_PTL_RETRIES
    ? truncateHeadForPTLRetry(messagesToSummarize, summaryResponse)
    : null
  if (!truncated) throw new Error(ERROR_MESSAGE_PROMPT_TOO_LONG)
  messagesToSummarize = truncated
}
```

### 6.2 Reactive Compact — 被动式压缩

**触发条件**: API 返回 **413 prompt-too-long** 错误

```
API 调用 → 返回 413 错误
  │
  ├─ 错误消息被 withheld（不立即暴露给用户）
  │
  ├─ 调用 tryReactiveCompact 进行紧急压缩
  │
  ├─ 成功 → 用压缩后的消息重建上下文 → 继续查询循环
  │
  └─ 失败 → 暴露错误并终止
```

### 6.3 Snip Compact — 历史裁剪

**触发条件**: 检测到 `<snip_boundary>` 标记

- 在 microcompact 之前执行
- 与 microcompact 不互斥，可同时运行
- `snipTokensFreed` 传递给 autocompact，因为 snip 删除了消息但 usage 统计仍反映裁剪前的上下文

### 6.4 Microcompact — 微型压缩

#### Cached Microcompact（缓存编辑）

通过 API 的 `cache_edits` 机制删除旧工具结果，**不修改本地消息内容**，保持 prompt cache 前缀有效。

**可压缩工具列表**:
```typescript
const COMPACTABLE_TOOLS = new Set([
  'Read',           // FileReadTool
  'Bash',           // BashTool
  'Grep',           // GrepTool
  'Glob',           // GlobTool
  'WebSearch',      // WebSearchTool
  'WebFetch',       // WebFetchTool
  'Edit',           // FileEditTool
  'Write',          // FileWriteTool
])
```

#### Time-Based Microcompact（时间触发）

```typescript
const TIME_BASED_MC_CONFIG_DEFAULTS = {
  enabled: false,
  gapThresholdMinutes: 60,  // 距上次 assistant 消息超过 60 分钟
  keepRecent: 5,             // 保留最近 5 个工具结果
}
```

直接将旧工具结果替换为 `[Old tool result content cleared]`，因为此时服务器缓存已过期。

### 6.5 Session Memory Compact — 会话记忆压缩

在 autoCompact 流程中**优先于传统 LLM 压缩**尝试：

```typescript
const DEFAULT_SM_COMPACT_CONFIG = {
  minTokens: 10_000,           // 最少保留 10K tokens
  minTextBlockMessages: 5,     // 最少保留 5 条消息
  maxTokens: 40_000,           // 最多保留 40K tokens
}
```

将历史写入 session memory 文件（如 `MEMORY.md`），而非调用 LLM 生成总结。

---

## 7. 上下文不足的多层防御

Claude Code 通过**五层防御**处理上下文窗口不足：

```
┌─────────────────────────────────────────────────────────────┐
│  第一层: 阻塞限制检查 (Preemptive Blocking)                  │
│  ─────────────────────────────────────────────────────────  │
│  阈值: effectiveContextWindow - 3,000 tokens                │
│  行为: 直接拒绝，返回 prompt-too-long 错误                   │
│  跳过条件:                                                   │
│    ├─ reactive compact 启用（让 reactive 处理）              │
│    ├─ context collapse 启用                                  │
│    └─ compact/session_memory 查询源                          │
│                                                             │
│  第二层: Auto Compact（主动压缩）                             │
│  ─────────────────────────────────────────────────────────  │
│  阈值: effectiveContextWindow - 13,000 tokens                │
│  行为: 在 API 调用之前，自动压缩历史                         │
│  优先: Session Memory > LLM 总结                             │
│                                                             │
│  第三层: Reactive Compact（被动压缩）                         │
│  ─────────────────────────────────────────────────────────  │
│  触发: API 返回 413 错误                                     │
│  行为: 紧急压缩后重试                                        │
│                                                             │
│  第四层: Context Collapse 恢复                               │
│  ─────────────────────────────────────────────────────────  │
│  触发: 上下文折叠检测到溢出                                  │
│  行为: drain 恢复后重试                                      │
│                                                             │
│  第五层: Max Output Tokens 恢复                              │
│  ─────────────────────────────────────────────────────────  │
│  触发: 输出 token 不足                                       │
│  行为: 升级到 64K 输出限制重试（最多 3 次）                  │
└─────────────────────────────────────────────────────────────┘
```

### Post-Compact 消息重建

压缩后，消息列表按以下顺序重建：

```typescript
// src/services/compact/compact.ts
export function buildPostCompactMessages(result: CompactionResult): Message[] {
  return [
    result.boundaryMarker,         // 1. 压缩边界标记
    ...result.summaryMessages,      // 2. 总结消息
    ...(result.messagesToKeep ?? []), // 3. 保留的消息
    ...result.attachments,          // 4. 附件
    ...result.hookResults,          // 5. Hook 结果
  ]
}
```

---

## 8. 警告阈值体系

```typescript
// src/services/compact/autoCompact.ts
AUTOCOMPACT_BUFFER_TOKENS      = 13,000  // auto compact 缓冲
WARNING_THRESHOLD_BUFFER_TOKENS = 20,000  // 警告缓冲
ERROR_THRESHOLD_BUFFER_TOKENS   = 20,000  // 错误缓冲
MANUAL_COMPACT_BUFFER_TOKENS   = 3,000   // 手动压缩阻塞缓冲
```

以 **200K 上下文窗口**为例的阈值分布：

```
0 ─────────────────────────────────────────── 200K tokens
│                                               │
│  Auto Compact 触发: ~167K ████████████████████│████░░░░
│  (200K - 20K reserved - 13K buffer)          │
│                                               │
│  警告阈值: ~160K     ████████████████████░░░░░│░░░░░░░
│                                               │
│  阻塞限制: ~177K     █████████████████████████│███░░░░
│  (200K - 20K reserved - 3K buffer)           │
│                                               │
│  硬上限: 200K        █████████████████████████│████████
│                                               │
└─ 可用空间 ────────────────────────────────────┘
```

---

## 9. 总结

### 9.1 上下文管理的本质

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  LLM 没有记忆                                                │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  "记忆" = mutableMessages 数组                       │    │
│  │  "回忆" = 每轮把整个数组塞进 prompt                   │    │
│  │  "遗忘" = 压缩策略（LLM 总结 / 裁剪 / 缓存编辑）     │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  Claude Code 的上下文管理 = 模拟记忆的完整工程               │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  组装: 7 步管线（边界→预算→裁剪→压缩→折叠→上下文）  │    │
│  │  压缩: 5 级策略（Snip→Micro→Collapse→Auto→Reactive）│    │
│  │  防御: 5 层保护（阻塞→主动→被动→折叠→输出升级）     │    │
│  │  预算: 用户可指定 token 花费上限                      │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 一句话总结

> **LLM 没有记忆，Claude Code 通过 `mutableMessages` 数组管理全部对话历史，每次全量塞入 prompt。当历史增长逼近 200K tokens 窗口限制时，五级压缩策略（Snip → Microcompact → Context Collapse → Auto Compact → Reactive Compact）层层防御，通过 LLM 总结、历史裁剪、缓存编辑等手段"遗忘"旧内容，在有限的上下文窗口内持续模拟出"有记忆"的对话体验。**

---

## 附录：关键源码文件索引

| 文件 | 功能 |
|------|------|
| `src/QueryEngine.ts` | 查询引擎，`mutableMessages` 数组的持有者 |
| `src/query.ts` | 查询循环，上下文组装管线的主逻辑 |
| `src/utils/queryContext.ts` | 上下文组装（系统提示词获取） |
| `src/utils/systemPrompt.ts` | 系统提示词构建（优先级逻辑） |
| `src/utils/tokenBudget.ts` | Token 预算管理 |
| `src/services/compact/autoCompact.ts` | 主动式自动压缩 |
| `src/services/compact/microCompact.ts` | 微型压缩（缓存编辑 + 时间触发） |
| `src/services/compact/compact.ts` | 压缩核心逻辑（LLM 总结） |
| `src/services/compact/prompt.ts` | 压缩提示词（9 部分总结要求） |
| `src/services/compact/sessionMemoryCompact.ts` | 会话记忆压缩 |
| `src/services/compact/snipCompact.ts` | 历史裁剪 |
| `src/services/compact/timeBasedMCConfig.ts` | 时间触发微型压缩配置 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
