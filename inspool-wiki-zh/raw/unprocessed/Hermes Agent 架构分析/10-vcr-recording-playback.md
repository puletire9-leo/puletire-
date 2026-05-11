# VCR 录制回放机制深度分析：OpenHarness ProviderRecorder

> 源码级分析 — 从SHA-256索引到Crash-Safe三阶段提交的完整解构

---

## 目录

1. [项目概览](#1-项目概览)
   - 1.1 [基本信息表](#11-基本信息表)
   - 1.2 [代码规模](#12-代码规模)
   - 1.3 [设计哲学](#13-设计哲学)
2. [核心类型定义](#2-核心类型定义)
   - 2.1 [ProviderMode — 双模式枚举](#21-providermode--双模式枚举)
   - 2.2 [ProviderModeContext — Effect 依赖注入](#22-providermodecontext--effect-依赖注入)
   - 2.3 [AgentStreamEvent — 10种流式事件联合类型](#23-agentstreamevent--10种流式事件联合类型)
   - 2.4 [AgentRunResult — 运行结果](#24-agentrunresult--运行结果)
3. [SHA-256 哈希索引机制](#3-sha-256-哈希索引机制)
   - 3.1 [hashProviderRequest() 完整实现](#31-hashproviderrequest-完整实现)
   - 3.2 [四要素组合](#32-四要素组合)
   - 3.3 [确定性保证](#33-确定性保证)
   - 3.4 [已知限制](#34-已知限制)
4. [ProviderRecorder 服务接口](#4-providerrecorder-服务接口)
   - 4.1 [ProviderRecorderService 接口定义](#41-providerrecorderservice-接口定义)
   - 4.2 [RecordingEntry 结构](#42-recordingentry-结构)
   - 4.3 [RecordingEntryMeta 摘要结构](#43-recordingentrymeta-摘要结构)
   - 4.4 [ProviderRecorder Context.Tag 依赖注入](#44-providerrecorder-contexttag-依赖注入)
5. [LibSQL 持久化 Schema](#5-libsql-持久化-schema)
   - 5.1 [recording_sessions 表](#51-recording_sessions-表)
   - 5.2 [recording_events 表](#52-recording_events-表)
   - 5.3 [旧版 provider_recordings 表](#53-旧版-provider_recordings-表)
   - 5.4 [表关系图](#54-表关系图)
6. [完整录制/回放流程 (runAgentDef)](#6-完整录制回放流程-runagentdef)
   - 6.1 [整体流程架构图](#61-整体流程架构图)
   - 6.2 [Playback 模式](#62-playback-模式)
   - 6.3 [Live 模式](#63-live-模式)
7. [Crash-Safe 三阶段提交](#7-crash-safe-三阶段提交)
   - 7.1 [Phase 1: startRecording](#71-phase-1-startrecording)
   - 7.2 [Phase 2: appendEvent](#72-phase-2-appendevent)
   - 7.3 [Phase 3: finalizeRecording](#73-phase-3-finalizerecording)
   - 7.4 [崩溃恢复语义](#74-崩溃恢复语义)
   - 7.5 [load() 安全过滤](#75-load-安全过滤)
8. [InMemory 实现（测试/开发）](#8-inmemory-实现测试开发)
   - 8.1 [makeInMemoryRecorderLayer()](#81-makeinmemoryrecorderlayer)
   - 8.2 [完整实现 6 个方法](#82-完整实现-6-个方法)
   - 8.3 [NO MOCKS policy](#83-no-mocks-policy)
9. [测试模式](#9-测试模式)
   - 9.1 [E2E 录制/回放测试](#91-e2e-录制回放测试)
   - 9.2 [崩溃安全测试](#92-崩溃安全测试)
   - 9.3 [幂等清理测试](#93-幂等清理测试)
   - 9.4 [确定性回放测试](#94-确定性回放测试)
   - 9.5 [VCR 路由集成测试](#95-vcr-路由集成测试)
   - 9.6 [录制脚本](#96-录制脚本)
10. [错误类型](#10-错误类型)
    - 10.1 [RecordingNotFound](#101-recordingnotfound)
    - 10.2 [StoreError](#102-storeerror)
    - 10.3 [AgentError](#103-agenterror)
    - 10.4 [ProviderError](#104-providererror)
11. [对 3 个 Harness 的启示](#11-对-3-个-harness-的启示)
12. [附录：关键源码文件索引](#12-附录关键源码文件索引)

---

## 1. 项目概览

### 1.1 基本信息表

| 维度 | 详情 |
|------|------|
| **所属项目** | OpenHarness (open-harness/open-harness) |
| **语言** | TypeScript 5.6+ |
| **运行时** | Bun 1.3+ |
| **函数式框架** | Effect 3.10+ |
| **持久化** | LibSQL (SQLite 兼容) |
| **核心文件** | `ProviderRecorder.ts`, `Hash.ts`, `provider.ts`, `LibSQL.ts` |
| **设计模式** | VCR (Video Cassette Recorder) 模式 + Effect Layer 依赖注入 |
| **测试框架** | Vitest |
| **ADR** | ADR-001 (VCR 模式) |

### 1.2 代码规模

```
VCR 录制回放系统（核心文件）
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  Domain 层                                               │
│  ├─ Provider.ts         ~120 行  类型定义 + 模式枚举      │
│  ├─ Hash.ts              ~75 行  SHA-256 哈希索引         │
│  ├─ ProviderMode.ts      ~55 行  模式上下文注入           │
│  └─ Errors.ts            ~85 行  错误类型层次             │
│                                                          │
│  Service 层                                              │
│  ├─ ProviderRecorder.ts  ~130 行  服务接口 + Tag 定义     │
│  └─ (接口实现)                                              │
│                                                          │
│  Engine 层                                               │
│  └─ provider.ts          ~200 行  runAgentDef 核心流程    │
│                                                          │
│  Persistence 层                                          │
│  └─ LibSQL.ts             ~200 行  Schema + CRUD + 录制  │
│                                                          │
│  Test 层                                                 │
│  ├─ recording-playback-e2e.test.ts  E2E 录制回放          │
│  ├─ provider-recording.test.ts      单元 + 崩溃安全       │
│  ├─ vcr-routes.test.ts              路由集成              │
│  └─ Server.ts (InMemory)            内存实现 ~90 行       │
│                                                          │
│  ─────────────────────────────────────────────────────── │
│  合计（不含测试）                    ~865 行              │
│  合计（含测试）                       ~1200+ 行           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 1.3 设计哲学

```
┌──────────────────────────────────────────────────────────────────┐
│                    VCR 设计哲学三角                                │
│                                                                  │
│              录制/回放 vs 缓存                                     │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  缓存 (Cache):  相同输入 → 返回缓存结果                      │  │
│  │  ├─ 目的: 性能优化                                          │  │
│  │  ├─ 语义: "这个结果和上次一样吗？"                           │  │
│  │  ├─ 失效: TTL / LRU / 手动清除                              │  │
│  │  └─ 问题: AI 输出天然不确定，缓存无意义                      │  │
│  │                                                             │  │
│  │  VCR (录制/回放):  相同输入 → 返回录制结果                    │  │
│  │  ├─ 目的: 确定性测试                                        │  │
│  │  ├─ 语义: "用第一次的真实响应重放"                           │  │
│  │  ├─ 失效: 手动删除录制 + 重新录制                            │  │
│  │  └─ 优势: 完全确定性，零 API 成本                            │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│              Effect 函数式编程                                     │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  ├─ Context.Tag: 依赖注入（不 new，不 mock）                 │  │
│  │  ├─ Layer: 服务组装（生产用 LibSQL，测试用 InMemory）        │  │
│  │  ├─ Effect<R, E, A>: 显式错误处理                           │  │
│  │  ├─ Stream: 流式事件管道                                    │  │
│  │  └─ Ref: 线程安全的可变状态（事件索引计数器）                │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│              Crash-Safe 设计                                      │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  ├─ 三阶段提交: start → append* → finalize                  │  │
│  │  ├─ 状态机: in_progress → complete                          │  │
│  │  ├─ 幂等性: 重复 startRecording 清理旧数据                  │  │
│  │  ├─ 安全过滤: load() 只返回 complete 状态                   │  │
│  │  └─ 容错: 录制失败不阻断主流程（catchAll + logWarning）     │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 2. 核心类型定义

### 2.1 ProviderMode — 双模式枚举

**文件**: `packages/core/src/Domain/Provider.ts` 第 28 行

```typescript
// packages/core/src/Domain/Provider.ts:28
export type ProviderMode = "live" | "playback"
```

这是整个 VCR 系统的总开关。两种模式的语义完全不同：

| 模式 | 行为 | API 调用 | 成本 | 确定性 |
|------|------|----------|------|--------|
| `"live"` | 调用真实 Provider API，同时录制响应 | 是 | 按量计费 | 不确定 |
| `"playback"` | 从录制存储中加载并回放，不调用 API | 否 | 零 | 完全确定 |

```
ProviderMode 切换示意:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  runtime: { mode: "live" }                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────┐  │
│  │ Request  │ →  │ Provider │ →  │ Record + Return  │  │
│  │ (请求)   │    │ (真实API)│    │ (录制并返回)      │  │
│  └──────────┘    └──────────┘    └──────────────────┘  │
│                                                         │
│  runtime: { mode: "playback" }                          │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │ Request  │ →  │ Hash Lookup  │ →  │ Replay       │  │
│  │ (请求)   │    │ (哈希查找)    │    │ (回放录制)    │  │
│  └──────────┘    └──────────────┘    └──────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 2.2 ProviderModeContext — Effect 依赖注入

**文件**: `packages/core/src/Services/ProviderMode.ts` 第 46 行

```typescript
// packages/core/src/Services/ProviderMode.ts:46
export class ProviderModeContext extends Context.Tag("oh/ProviderMode")<
  ProviderModeContext,
  ProviderMode
>() {
  static readonly Live = this.of("live")
  static readonly Playback = this.of("playback")
}
```

**Effect Context.Tag 模式解析**：

```
Context.Tag 依赖注入流程:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  1. 定义 Tag                                             │
│     class ProviderModeContext extends Context.Tag(...)   │
│                                                         │
│  2. 业务代码使用                                          │
│     Effect.gen(function*() {                             │
│       const mode = yield* ProviderModeContext            │
│       // mode: "live" | "playback"                      │
│     })                                                  │
│                                                         │
│  3. 运行时注入                                            │
│     program.pipe(                                        │
│       Effect.provide(ProviderModeContext.of("playback")) │
│     )                                                   │
│                                                         │
│  优势:                                                   │
│  ├─ 编译时类型安全                                       │
│  ├─ 无需 new / mock                                     │
│  ├─ Layer 可组合（生产 vs 测试）                          │
│  └─ Effect 运行时自动解析依赖                             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 2.3 AgentStreamEvent — 10种流式事件联合类型

**文件**: `packages/core/src/Domain/Provider.ts` 第 95-119 行

```typescript
// packages/core/src/Domain/Provider.ts:95-119
export type AgentStreamEvent =
  | { _tag: "TextDelta"; delta: string }
  | { _tag: "TextComplete"; text: string }
  | { _tag: "ThinkingDelta"; delta: string }
  | { _tag: "ThinkingComplete"; thinking: string }
  | { _tag: "ToolCall"; id: string; name: string; input: unknown }
  | { _tag: "ToolResult"; id: string; result: unknown }
  | { _tag: "Stop"; reason: string }
  | { _tag: "Usage"; inputTokens: number; outputTokens: number }
  | { _tag: "SessionInit"; sessionId: string }
  | { _tag: "Result"; output: unknown }
```

**10 种事件分类解析**：

| 分类 | 事件 | 说明 |
|------|------|------|
| **文本流** | `TextDelta` | 文本增量（流式输出的最小单位） |
| | `TextComplete` | 文本完成（累积全文） |
| **思考流** | `ThinkingDelta` | 思考过程增量（extended thinking） |
| | `ThinkingComplete` | 思考过程完成（累积全文） |
| **工具调用** | `ToolCall` | 工具调用请求（id + name + input） |
| | `ToolResult` | 工具执行结果（id + result） |
| **控制** | `Stop` | 停止信号（reason 字段说明原因） |
| **统计** | `Usage` | Token 使用量（inputTokens + outputTokens） |
| **会话** | `SessionInit` | 会话初始化（sessionId） |
| **结果** | `Result` | 最终输出（output 字段） |

```
AgentStreamEvent 生命周期:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  SessionInit ──→ TextDelta* ──→ TextComplete            │
│       │              │                                  │
│       │         ThinkingDelta* ──→ ThinkingComplete      │
│       │                                                   │
│       │         ToolCall ──→ ToolResult                  │
│       │              │                                  │
│       │         Usage ──→ Stop ──→ Result               │
│       │                                                   │
│  典型序列:                                               │
│  [SessionInit, TextDelta, TextDelta, ...,               │
│   TextComplete, Usage, Stop, Result]                    │
│                                                         │
│  含工具调用序列:                                          │
│  [SessionInit, TextDelta, ..., TextComplete,            │
│   ToolCall, ToolResult, TextDelta, ...,                 │
│   TextComplete, Usage, Stop, Result]                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 2.4 AgentRunResult — 运行结果

**文件**: `packages/core/src/Domain/Provider.ts` 第 80-90 行

```typescript
// packages/core/src/Domain/Provider.ts:80-90
export interface AgentRunResult {
  readonly text: string                    // 完整文本输出
  readonly thinking?: string               // 完整思考过程（可选）
  readonly toolCalls?: Array<{             // 工具调用记录（可选）
    readonly id: string
    readonly name: string
    readonly input: unknown
    readonly result?: unknown
  }>
  readonly usage?: {                       // Token 使用统计（可选）
    readonly inputTokens: number
    readonly outputTokens: number
  }
}
```

**与 AgentStreamEvent 的关系**：

```
AgentStreamEvent (流式)          AgentRunResult (聚合)
┌──────────────────────┐        ┌──────────────────────┐
│ TextDelta*           │  ──→   │ text: string         │
│ TextComplete         │  累积   │                      │
├──────────────────────┤        ├──────────────────────┤
│ ThinkingDelta*       │  ──→   │ thinking?: string    │
│ ThinkingComplete     │  累积   │                      │
├──────────────────────┤        ├──────────────────────┤
│ ToolCall + ToolResult│  ──→   │ toolCalls?: Array    │
│ (配对)               │  提取   │                      │
├──────────────────────┤        ├──────────────────────┤
│ Usage                │  ──→   │ usage?: { tokens }   │
└──────────────────────┘        └──────────────────────┘

录制时: 保存全部 AgentStreamEvent[] + 最终 AgentRunResult
回放时: 从 AgentStreamEvent[] 重建流式输出
```

---

## 3. SHA-256 哈希索引机制

### 3.1 hashProviderRequest() 完整实现

**文件**: `packages/core/src/Domain/Hash.ts` 第 33-72 行

```typescript
// packages/core/src/Domain/Hash.ts:33-72
import { createHash } from "node:crypto"
import { Schema } from "effect"

export function hashProviderRequest(params: {
  readonly prompt: string
  readonly schema: Schema.Schema.Any
  readonly providerOptions: Record<string, unknown>
  readonly tools?: ReadonlyArray<{ name: string; inputSchema: unknown }>
}): string {
  // 1. 序列化 Zod schema 内部定义（_def 属性）
  const schemaDef = (params.schema as any)._def

  // 2. 对 providerOptions 的 key 排序后序列化
  const sortedOptions = Object.keys(params.providerOptions)
    .sort()
    .reduce(
      (acc, key) => {
        acc[key] = params.providerOptions[key]
        return acc
      },
      {} as Record<string, unknown>
    )

  // 3. 对 tools 的 name 排序后序列化
  const sortedTools = params.tools
    ? [...params.tools].sort((a, b) => a.name.localeCompare(b.name))
    : undefined

  // 4. 组合四要素，JSON.stringify 后计算 SHA-256
  const payload = JSON.stringify({
    prompt: params.prompt,
    schema: schemaDef,
    providerOptions: sortedOptions,
    tools: sortedTools,
  })

  return createHash("sha256").update(payload).digest("hex")
}
```

### 3.2 四要素组合

```
hashProviderRequest() 四要素:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  ┌──────────────┐                                       │
│  │   prompt     │  用户输入的完整 prompt 字符串           │
│  │  (字符串)     │  例如: "Create tasks for: Build API"  │
│  └──────┬───────┘                                       │
│         │                                               │
│  ┌──────┴───────┐                                       │
│  │ schema._def  │  Zod schema 的内部定义对象             │
│  │ (对象)       │  例如: { type: "object", shape: {...}} │
│  └──────┬───────┘                                       │
│         │                                               │
│  ┌──────┴───────────────┐                               │
│  │ providerOptions      │  Provider 配置（排序后）        │
│  │ (排序后的对象)        │  例如: { model: "claude-...", │
│  │                      │         temperature: 0.7 }    │
│  └──────┬───────────────┘                               │
│         │                                               │
│  ┌──────┴───────┐                                       │
│  │   tools      │  工具列表（按 name 排序后）             │
│  │ (排序后数组)  │  例如: [{ name: "bash", ... },       │
│  │              │         { name: "read", ... }]        │
│  └──────┬───────┘                                       │
│         │                                               │
│         ▼                                               │
│  JSON.stringify({ prompt, schema, providerOptions, tools })│
│         │                                               │
│         ▼                                               │
│  SHA-256 → 64 字符十六进制字符串                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 3.3 确定性保证

哈希的确定性是 VCR 系统正确性的基石。以下措施确保相同输入始终产生相同哈希：

| 措施 | 说明 | 代码位置 |
|------|------|----------|
| **Object key 排序** | `providerOptions` 的 key 按字母序排列 | Hash.ts 第 42-48 行 |
| **Array 排序** | `tools` 按 `name` 字段 `localeCompare` 排序 | Hash.ts 第 50-52 行 |
| **JSON.stringify** | 标准 JSON 序列化，无额外空格 | Hash.ts 第 60 行 |
| **SHA-256** | 密码学哈希，抗碰撞 | Hash.ts 第 62 行 |

```
确定性保证链:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  输入 A: { b: 1, a: 2 }  ──排序──→  { a: 2, b: 1 }    │
│  输入 B: { a: 2, b: 1 }  ──排序──→  { a: 2, b: 1 }    │
│                                                         │
│  JSON.stringify(A) === JSON.stringify(B)                │
│       │                                                 │
│       ▼                                                 │
│  SHA-256(A) === SHA-256(B)                              │
│       │                                                 │
│       ▼                                                 │
│  同一录制命中 ✓                                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 3.4 已知限制

```
已知限制: Zod schema._def 不包含字段名
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  问题:                                                   │
│  z.object({ username: z.string(), age: z.number() })    │
│                                                         │
│  schema._def 的内容:                                     │
│  {                                                      │
│    typeName: "ZodObject",                               │
│    shape: {                                             │
│      username: { _def: { typeName: "ZodString" } },    │
│      age: { _def: { typeName: "ZodNumber" } }          │
│    }                                                    │
│  }                                                      │
│                                                         │
│  ⚠️ 如果两个字段类型相同:                                 │
│  z.object({ a: z.string(), b: z.string() })             │
│  z.object({ x: z.string(), y: z.string() })             │
│                                                         │
│  两者 _def 结构相同 → 哈希碰撞 → 错误匹配！              │
│                                                         │
│  影响:                                                   │
│  ├─ 仅在多个字段类型完全相同时触发                        │
│  ├─ 实际场景中概率较低（大多数 schema 类型多样）          │
│  └─ 可通过在 prompt 中包含字段名来缓解                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 4. ProviderRecorder 服务接口

### 4.1 ProviderRecorderService 接口定义

**文件**: `packages/core/src/Services/ProviderRecorder.ts` 第 50-101 行

```typescript
// packages/core/src/Services/ProviderRecorder.ts:50-101
import { Effect, Schema } from "effect"

export interface ProviderRecorderService {
  // ── 基础 CRUD ──

  /** 按 hash 加载完整录制 */
  load(hash: string): Effect.Effect<RecordingEntry | null, StoreError>

  /** 按 hash 删除录制 */
  delete(hash: string): Effect.Effect<void, StoreError>

  /** 列出所有录制摘要 */
  list(): Effect.Effect<ReadonlyArray<RecordingEntryMeta>, StoreError>

  // ── 增量录制 API（崩溃安全）──

  /**
   * Phase 1: 开始录制
   * - 创建 recording_session (status='in_progress')
   * - 幂等: 清理同 hash 的旧 in_progress 录制
   * - 返回 recording_id
   */
  startRecording(
    hash: string,
    metadata: { prompt: string; provider: string }
  ): Effect.Effect<string, StoreError>

  /**
   * Phase 2: 追加事件
   * - 原子递增事件索引
   * - 立即持久化到 recording_events 表
   */
  appendEvent(
    recordingId: string,
    event: AgentStreamEvent
  ): Effect.Effect<void, StoreError>

  /**
   * Phase 3: 完成录制
   * - 更新 status='complete'
   * - 存储 AgentRunResult
   * - 清理内存索引
   */
  finalizeRecording(
    recordingId: string,
    result: AgentRunResult
  ): Effect.Effect<void, StoreError>
}
```

**接口设计要点**：

```
ProviderRecorderService 接口分层:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  基础 CRUD (3 个方法)                                   │
│  ├─ load(hash)           → RecordingEntry | null        │
│  ├─ delete(hash)         → void                         │
│  └─ list()               → RecordingEntryMeta[]         │
│                                                         │
│  增量录制 API (3 个方法) — 三阶段提交                     │
│  ├─ startRecording(hash, meta) → recordingId            │
│  ├─ appendEvent(recordingId, event) → void              │
│  └─ finalizeRecording(recordingId, result) → void       │
│                                                         │
│  设计原则:                                               │
│  ├─ 所有方法返回 Effect.Effect — 显式错误处理            │
│  ├─ 错误类型统一为 StoreError — 可预测                   │
│  ├─ 增量 API 支持流式录制 — 不需要缓冲全部事件           │
│  └─ 三阶段提交保证崩溃安全 — 详见第 7 章                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 4.2 RecordingEntry 结构

**文件**: `packages/core/src/Services/ProviderRecorder.ts` 第 22-35 行

```typescript
// packages/core/src/Services/ProviderRecorder.ts:22-35
export interface RecordingEntry {
  /** SHA-256 请求哈希 */
  readonly hash: string
  /** 原始 prompt */
  readonly prompt: string
  /** Provider 名称（如 "claude-sonnet-4-5"） */
  readonly provider: string
  /** 完整流式事件序列 */
  readonly streamData: ReadonlyArray<AgentStreamEvent>
  /** 最终聚合结果 */
  readonly result: AgentRunResult
  /** 录制时间 */
  readonly recordedAt: Date
}
```

### 4.3 RecordingEntryMeta 摘要结构

**文件**: `packages/core/src/Services/ProviderRecorder.ts` 第 40-45 行

```typescript
// packages/core/src/Services/ProviderRecorder.ts:40-45
export interface RecordingEntryMeta {
  /** SHA-256 请求哈希 */
  readonly hash: string
  /** 原始 prompt（截断显示） */
  readonly prompt: string
  /** Provider 名称 */
  readonly provider: string
  /** 录制时间 */
  readonly recordedAt: Date
}
```

**RecordingEntry vs RecordingEntryMeta 对比**：

| 字段 | RecordingEntry (完整) | RecordingEntryMeta (摘要) |
|------|----------------------|--------------------------|
| `hash` | 有 | 有 |
| `prompt` | 有（完整） | 有（截断） |
| `provider` | 有 | 有 |
| `recordedAt` | 有 | 有 |
| `streamData` | 有（完整事件序列） | 无 |
| `result` | 有（完整结果） | 无 |

```
用途区分:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  RecordingEntry (完整)                                   │
│  └─ 用于: load() 回放 — 需要完整 streamData 重建流式输出 │
│                                                         │
│  RecordingEntryMeta (摘要)                               │
│  └─ 用于: list() 列表展示 — 只需要元信息，节省内存       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 4.4 ProviderRecorder Context.Tag 依赖注入

**文件**: `packages/core/src/Services/ProviderRecorder.ts` 第 125-128 行

```typescript
// packages/core/src/Services/ProviderRecorder.ts:125-128
export class ProviderRecorder extends Context.Tag("oh/ProviderRecorder")<
  ProviderRecorder,
  ProviderRecorderService
>() {}
```

**依赖注入架构**：

```
ProviderRecorder 依赖注入:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  core 包 (接口定义)                                      │
│  ┌──────────────────────────────────────────────────┐   │
│  │  ProviderRecorder Context.Tag                    │   │
│  │  └─ 类型: ProviderRecorderService                │   │
│  └──────────────────────────────────────────────────┘   │
│       │                                                 │
│       │ Effect.gen(function*() {                        │
│       │   const recorder = yield* ProviderRecorder      │
│       │   yield* recorder.load(hash)                   │
│       │ })                                              │
│       │                                                 │
│       ▼                                                 │
│  ┌──────────────────────────────────────────────────┐   │
│  │  Layer 提供（运行时选择）                          │   │
│  │                                                   │   │
│  │  生产环境:                                         │   │
│  │  └─ ProviderRecorderLibSQL (LibSQL.ts)            │   │
│  │     ├─ 持久化到 SQLite 数据库                      │   │
│  │     └─ 崩溃安全三阶段提交                          │   │
│  │                                                   │   │
│  │  测试环境:                                         │   │
│  │  └─ makeInMemoryRecorderLayer() (Server.ts)       │   │
│  │     ├─ 内存 Map 存储                               │   │
│  │     ├─ 无需数据库                                  │   │
│  │     └─ NO MOCKS — 真实实现                        │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 5. LibSQL 持久化 Schema

### 5.1 recording_sessions 表

**文件**: `packages/core/src/Layers/LibSQL.ts` 第 124-137 行

```sql
-- packages/core/src/Layers/LibSQL.ts:124-137
CREATE TABLE IF NOT EXISTS recording_sessions (
  recording_id   TEXT PRIMARY KEY,          -- UUID v4 录制会话 ID
  request_hash   TEXT NOT NULL,             -- SHA-256 请求哈希
  prompt         TEXT NOT NULL,             -- 原始 prompt
  provider       TEXT NOT NULL,             -- Provider 名称
  status         TEXT NOT NULL              -- 'in_progress' | 'complete'
                 DEFAULT 'in_progress',
  response       TEXT,                      -- AgentRunResult JSON
  created_at     TEXT NOT NULL              -- ISO 8601 创建时间
                 DEFAULT (datetime('now')),
  completed_at   TEXT,                      -- ISO 8601 完成时间
  UNIQUE(request_hash, status)              -- 同 hash 只允许一个 in_progress
);
```

**字段详解**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `recording_id` | TEXT PK | UUID v4，录制会话唯一标识 |
| `request_hash` | TEXT | SHA-256 哈希，用于查找匹配录制 |
| `prompt` | TEXT | 原始 prompt，便于调试和列表展示 |
| `provider` | TEXT | Provider 名称（如 `claude-sonnet-4-5`） |
| `status` | TEXT | 状态机：`in_progress` → `complete` |
| `response` | TEXT | AgentRunResult 的 JSON 序列化 |
| `created_at` | TEXT | 创建时间（SQLite datetime） |
| `completed_at` | TEXT | 完成时间（finalizeRecording 时设置） |

### 5.2 recording_events 表

**文件**: `packages/core/src/Layers/LibSQL.ts` 第 139-150 行

```sql
-- packages/core/src/Layers/LibSQL.ts:139-150
CREATE TABLE IF NOT EXISTS recording_events (
  id            INTEGER PRIMARY KEY AUTOINCREMENT,
  recording_id  TEXT NOT NULL,              -- 关联 recording_sessions
  event_index   INTEGER NOT NULL,           -- 事件顺序索引（从 0 开始）
  event_data    TEXT NOT NULL,              -- AgentStreamEvent JSON
  created_at    TEXT NOT NULL               -- ISO 8601
                DEFAULT (datetime('now')),
  UNIQUE(recording_id, event_index),        -- 同一录制内事件索引唯一
  FOREIGN KEY (recording_id)
    REFERENCES recording_sessions(recording_id)
);
```

**设计要点**：

| 设计决策 | 说明 |
|----------|------|
| `event_index` 显式索引 | 不依赖自增 `id`，保证事件顺序语义清晰 |
| `UNIQUE(recording_id, event_index)` | 防止同一位置重复写入 |
| `event_data` TEXT | JSON 序列化的 AgentStreamEvent |
| `FOREIGN KEY` | 引用完整性（SQLite 支持） |

### 5.3 旧版 provider_recordings 表

**文件**: `packages/core/src/Layers/LibSQL.ts` 第 111-122 行

```sql
-- packages/core/src/Layers/LibSQL.ts:111-122
-- 旧版表结构（兼容保留，不再写入）
CREATE TABLE IF NOT EXISTS provider_recordings (
  request_hash   TEXT PRIMARY KEY,
  prompt         TEXT NOT NULL,
  provider       TEXT NOT NULL,
  stream_data    TEXT NOT NULL,             -- AgentStreamEvent[] JSON
  result         TEXT NOT NULL,             -- AgentRunResult JSON
  recorded_at    TEXT NOT NULL
                DEFAULT (datetime('now'))
);
```

**新旧表对比**：

| 维度 | 旧版 `provider_recordings` | 新版 `recording_sessions` + `recording_events` |
|------|---------------------------|----------------------------------------------|
| 存储方式 | 单行存储全部事件 | 分行存储每个事件 |
| 崩溃安全 | 否（写入中途崩溃 = 数据丢失） | 是（三阶段提交） |
| 状态管理 | 无 | `in_progress` / `complete` |
| 增量写入 | 否（需要缓冲全部事件） | 是（逐事件 appendEvent） |
| 大响应支持 | 受 JSON 大小限制 | 无限制（分行存储） |
| 兼容性 | 保留用于读取旧数据 | 新录制全部使用新版 |

### 5.4 表关系图

```
LibSQL VCR 存储表关系:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  recording_sessions (录制会话)                           │
│  ┌─────────────────────────────────────────────────┐   │
│  │ recording_id  ◄──── PK                          │   │
│  │ request_hash  ───── SHA-256 索引                │   │
│  │ prompt        ───── 原始 prompt                 │   │
│  │ provider      ───── Provider 名称               │   │
│  │ status        ───── in_progress | complete       │   │
│  │ response      ───── AgentRunResult JSON         │   │
│  │ created_at    ───── 创建时间                    │   │
│  │ completed_at  ───── 完成时间                    │   │
│  └──────────┬──────────────────────────────────────┘   │
│             │ 1:N                                       │
│             │                                           │
│  recording_events (录制事件)                             │
│  ┌──────────┴──────────────────────────────────────┐   │
│  │ id            ───── 自增主键                     │   │
│  │ recording_id  ◄──── FK → recording_sessions     │   │
│  │ event_index   ───── 事件顺序 (UNIQUE with FK)   │   │
│  │ event_data    ───── AgentStreamEvent JSON       │   │
│  │ created_at    ───── 创建时间                    │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  provider_recordings (旧版，兼容保留)                     │
│  ┌─────────────────────────────────────────────────┐   │
│  │ request_hash  ◄──── PK (SHA-256)                │   │
│  │ stream_data   ───── 全部事件 JSON (单行)         │   │
│  │ result        ───── AgentRunResult JSON         │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  查询路径:                                               │
│  load(hash) → recording_sessions WHERE hash AND status  │
│            → recording_events WHERE recording_id        │
│            → ORDER BY event_index                       │
│            → 重建 AgentStreamEvent[]                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 6. 完整录制/回放流程 (runAgentDef)

### 6.1 整体流程架构图

**文件**: `packages/core/src/Engine/provider.ts` 第 156-352 行

```
runAgentDef() 完整流程:
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  runAgentDef(agentDef, state, ctx)                               │
│       │                                                          │
│       ├─ 1. 构建 prompt                                          │
│       │   └─ agentDef.prompt(state, ctx)                         │
│       │                                                          │
│       ├─ 2. 计算请求哈希                                        │
│       │   └─ hashProviderRequest({ prompt, schema, options, tools })│
│       │                                                          │
│       ├─ 3. 获取当前模式                                        │
│       │   └─ yield* ProviderModeContext                          │
│       │                                                          │
│       ├─ 4. 模式分支                                            │
│       │   │                                                      │
│       │   ├── "playback" ──────────────────────────────┐        │
│       │   │   │                                        │        │
│       │   │   ├─ recorder.load(hash)                   │        │
│       │   │   │   ├─ 命中 → 遍历 streamData            │        │
│       │   │   │   │       └─ yield* mapStreamEvent()   │        │
│       │   │   │   └─ 未命中 → RecordingNotFound 错误   │        │
│       │   │   │                                        │        │
│       │   │   └─ return result                         │        │
│       │   │                                            │        │
│       │   └── "live" ─────────────────────────────────┐│        │
│       │       │                                      ││        │
│       │       ├─ Phase 1: startRecording(hash, meta)  ││        │
│       │       │   └─ 创建录制会话 (status=in_progress)││        │
│       │       │                                      ││        │
│       │       ├─ Phase 2: 调用 Provider API           ││        │
│       │       │   └─ provider.stream(options)         ││        │
│       │       │       │                              ││        │
│       │       │       ├─ Stream.mapEffect:            ││        │
│       │       │       │   yield event                 ││        │
│       │       │       │   recorder.appendEvent(id, e) ││        │
│       │       │       │                              ││        │
│       │       ├─ Phase 3: finalizeRecording(id, result)││       │
│       │       │   └─ status='complete', 存储 result   ││        │
│       │       │                                      ││        │
│       │       └─ catchAll: logWarning (不阻断)        ││        │
│       │       │                                      ││        │
│       │       └─ return result                       ││        │
│       │       │                                      ││        │
│       └───────┴──────────────────────────────────────┘│        │
│                                                  ││        │
│       └─ 5. Zod schema 验证 output                ││        │
│           └─ Schema.parse(result.output)          ││        │
│                                                  ││        │
└──────────────────────────────────────────────────┴┴────────┘
```

### 6.2 Playback 模式

**文件**: `packages/core/src/Engine/provider.ts` 第 216-236 行

```typescript
// packages/core/src/Engine/provider.ts:216-236
// Playback 模式 — 从录制存储加载并回放
const recording = yield* recorder.load(requestHash)

if (recording === null) {
  // 未找到录制 → 抛出 RecordingNotFound 错误
  yield* Effect.fail(
    new RecordingNotFound({
      hash: requestHash,
      message: `No recording found for hash: ${requestHash}. ` +
              `Run in "live" mode first to record.`
    })
  )
}

// 遍历录制的流式事件，逐个 yield 回放
for (const event of recording.streamData) {
  yield* mapStreamEventToInternal(event)
}

// 返回录制的最终结果
return recording.result
```

**Playback 模式流程**：

```
Playback 模式详细流程:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  1. recorder.load(requestHash)                          │
│     │                                                   │
│     ├─ 查询 recording_sessions                          │
│     │   WHERE request_hash = hash                       │
│     │   AND status = 'complete'  ← 只返回完成的录制     │
│     │                                                   │
│     ├─ 查询 recording_events                            │
│     │   WHERE recording_id = ?                          │
│     │   ORDER BY event_index ASC                        │
│     │                                                   │
│     ├─ 重建 RecordingEntry                              │
│     │   ├─ streamData: AgentStreamEvent[]               │
│     │   └─ result: AgentRunResult                       │
│     │                                                   │
│     └─ 返回 RecordingEntry | null                       │
│                                                         │
│  2. null 检查                                           │
│     │                                                   │
│     ├─ recording === null                               │
│     │   └─ RecordingNotFound 错误                       │
│     │       └─ 提示: "Run in live mode first"           │
│     │                                                   │
│     └─ recording !== null                               │
│         └─ 继续回放                                     │
│                                                         │
│  3. 逐事件回放                                          │
│     │                                                   │
│     for (const event of recording.streamData) {         │
│       yield* mapStreamEventToInternal(event)            │
│     }                                                   │
│     │                                                   │
│     └─ 每个事件按原始顺序 yield，重建流式体验             │
│                                                         │
│  4. 返回结果                                            │
│     └─ return recording.result                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 6.3 Live 模式

**文件**: `packages/core/src/Engine/provider.ts` 第 240-298 行

```typescript
// packages/core/src/Engine/provider.ts:240-298
// Live 模式 — 调用真实 API 并录制
const recordingId = yield* recorder.startRecording(requestHash, {
  prompt,
  provider: agentDef.provider.name,
})

// 调用 Provider API 获取流式响应
const stream = agentDef.provider.stream({
  prompt,
  schema: agentDef.output,
  options: agentDef.options ?? {},
  tools: agentDef.tools,
})

// 逐事件处理：yield 给调用方 + 录制到存储
const events: AgentStreamEvent[] = []
const result = yield* stream.pipe(
  Stream.mapEffect((event) =>
    Effect.gen(function* () {
      events.push(event)
      yield* recorder.appendEvent(recordingId, event)
      return event
    })
  ),
  Stream.runCollect
)

// Phase 3: 标记录制完成
yield* recorder.finalizeRecording(recordingId, result)
```

**Live 模式三阶段详解**：

```
Live 模式三阶段:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  Phase 1: startRecording                                │
│  ┌───────────────────────────────────────────────────┐  │
│  │  recorder.startRecording(hash, { prompt, provider })│  │
│  │                                                   │  │
│  │  DB 操作:                                         │  │
│  │  1. DELETE recording_sessions                     │  │
│  │     WHERE request_hash = hash                     │  │
│  │     AND status = 'in_progress'  ← 幂等清理        │  │
│  │                                                   │  │
│  │  2. INSERT INTO recording_sessions                │  │
│  │     (recording_id, request_hash, prompt,          │  │
│  │      provider, status='in_progress')              │  │
│  │                                                   │  │
│  │  返回: recordingId (UUID v4)                      │  │
│  └───────────────────────────────────────────────────┘  │
│       │                                                 │
│       ▼                                                 │
│  Phase 2: appendEvent (流式循环)                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │  for each event from provider.stream():           │  │
│  │                                                   │  │
│  │    1. yield event (实时流式输出给调用方)            │  │
│  │    2. events.push(event) (内存缓冲)               │  │
│  │    3. recorder.appendEvent(recordingId, event)    │  │
│  │                                                   │  │
│  │       DB 操作:                                    │  │
│  │       INSERT INTO recording_events                │  │
│  │       (recording_id, event_index++, event_data)   │  │
│  │                                                   │  │
│  │  特点:                                            │  │
│  │  ├─ 逐事件持久化（不等全部完成）                    │  │
│  │  ├─ event_index 原子递增（内存 Ref）               │  │
│  │  └─ 每个事件立即落盘                               │  │
│  └───────────────────────────────────────────────────┘  │
│       │                                                 │
│       ▼                                                 │
│  Phase 3: finalizeRecording                             │
│  ┌───────────────────────────────────────────────────┐  │
│  │  recorder.finalizeRecording(recordingId, result)  │  │
│  │                                                   │  │
│  │  DB 操作:                                         │  │
│  │  UPDATE recording_sessions                        │  │
│  │  SET status = 'complete',                         │  │
│  │      response = JSON.stringify(result),           │  │
│  │      completed_at = datetime('now')               │  │
│  │  WHERE recording_id = ?                           │  │
│  │                                                   │  │
│  │  内存操作:                                        │  │
│  │  └─ 清理 event_index Ref                          │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
│  容错: catchAll + logWarning                             │
│  ┌───────────────────────────────────────────────────┐  │
│  │  如果录制过程出错:                                  │  │
│  │  ├─ catchAll 捕获所有错误                          │  │
│  │  ├─ logWarning 记录警告日志                        │  │
│  │  └─ 不阻断主流程（API 调用结果仍正常返回）          │  │
│  │                                                   │  │
│  │  设计理念: 录制是辅助功能，不应影响核心业务          │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 7. Crash-Safe 三阶段提交

### 7.1 Phase 1: startRecording

**文件**: `packages/core/src/Layers/LibSQL.ts` 第 466-511 行

```typescript
// packages/core/src/Layers/LibSQL.ts:466-511
startRecording(
  hash: string,
  metadata: { prompt: string; provider: string }
): Effect.Effect<string, StoreError> {
  return Effect.gen(function* () {
    const db = yield* LibSQLClient

    // 幂等性保证: 清理同 hash 的旧 in_progress 录制
    yield* db.execute(
      sql`DELETE FROM recording_sessions
          WHERE request_hash = ${hash}
          AND status = 'in_progress'`
    )

    const recordingId = crypto.randomUUID()

    // 创建新录制会话
    yield* db.execute(
      sql`INSERT INTO recording_sessions
          (recording_id, request_hash, prompt, provider, status)
          VALUES (${recordingId}, ${hash}, ${metadata.prompt},
                  ${metadata.provider}, 'in_progress')`
    )

    return recordingId
  })
}
```

**幂等性分析**：

```
startRecording 幂等性:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  场景 1: 首次录制（正常路径）                             │
│  ├─ DELETE: 无匹配行（无旧 in_progress）                 │
│  ├─ INSERT: 创建新录制会话                               │
│  └─ 返回 recordingId                                    │
│                                                         │
│  场景 2: 重复 startRecording（同 hash）                  │
│  ├─ DELETE: 删除旧的 in_progress 录制                    │
│  ├─ INSERT: 创建新录制会话                               │
│  └─ 返回新 recordingId（幂等，旧数据被清理）             │
│                                                         │
│  场景 3: 崩溃后重启                                     │
│  ├─ DELETE: 清理崩溃时遗留的 in_progress 录制            │
│  ├─ INSERT: 创建新录制会话                               │
│  └─ 返回新 recordingId（安全恢复）                       │
│                                                         │
│  关键: DELETE + INSERT 在同一事务中执行                   │
│  └─ SQLite 默认 autocommit，每个语句独立提交             │
│     但 DELETE 失败不会阻止 INSERT（容错优先）             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 7.2 Phase 2: appendEvent

**文件**: `packages/core/src/Layers/LibSQL.ts` 第 513-542 行

```typescript
// packages/core/src/Layers/LibSQL.ts:513-542
appendEvent(
  recordingId: string,
  event: AgentStreamEvent
): Effect.Effect<void, StoreError> {
  return Effect.gen(function* () {
    const db = yield* LibSQLClient

    // 原子递增事件索引（内存 Ref）
    const index = yield* eventIndexRef.updateAndGet((n) => n + 1)

    // 立即持久化到 DB
    yield* db.execute(
      sql`INSERT INTO recording_events
          (recording_id, event_index, event_data)
          VALUES (${recordingId}, ${index}, ${JSON.stringify(event)})`
    )
  })
}
```

**事件索引递增机制**：

```
appendEvent 索引递增:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  eventIndexRef (Effect.Ref<number>)                     │
│  ┌───────────────────────────────────────────────────┐  │
│  │  初始值: 0 (每次 startRecording 重置)              │  │
│  │                                                   │  │
│  │  appendEvent 调用 1:                               │  │
│  │  ├─ Ref.updateAndGet(n => n + 1) → 1              │  │
│  │  └─ INSERT event_index=1                          │  │
│  │                                                   │  │
│  │  appendEvent 调用 2:                               │  │
│  │  ├─ Ref.updateAndGet(n => n + 1) → 2              │  │
│  │  └─ INSERT event_index=2                          │  │
│  │                                                   │  │
│  │  appendEvent 调用 N:                               │  │
│  │  ├─ Ref.updateAndGet(n => n + 1) → N              │  │
│  │  └─ INSERT event_index=N                          │  │
│  │                                                   │  │
│  │  Effect.Ref 保证:                                  │  │
│  │  ├─ Fiber 安全（无竞态条件）                        │  │
│  │  ├─ 原子操作（updateAndGet）                       │  │
│  │  └─ 单录制会话隔离（每次 startRecording 重置）      │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 7.3 Phase 3: finalizeRecording

**文件**: `packages/core/src/Layers/LibSQL.ts` 第 544-566 行

```typescript
// packages/core/src/Layers/LibSQL.ts:544-566
finalizeRecording(
  recordingId: string,
  result: AgentRunResult
): Effect.Effect<void, StoreError> {
  return Effect.gen(function* () {
    const db = yield* LibSQLClient

    // 更新状态为 complete，存储最终结果
    yield* db.execute(
      sql`UPDATE recording_sessions
          SET status = 'complete',
              response = ${JSON.stringify(result)},
              completed_at = datetime('now')
          WHERE recording_id = ${recordingId}`
    )

    // 清理内存索引
    yield* eventIndexRef.set(0)
  })
}
```

### 7.4 崩溃恢复语义

```
崩溃恢复场景分析:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  场景 A: Phase 1 中崩溃（startRecording 执行中）         │
│  ├─ 可能状态: DELETE 已执行，INSERT 未执行               │
│  ├─ 后果: 无 in_progress 录制残留                       │
│  ├─ 恢复: 下次 startRecording 正常创建                  │
│  └─ 影响: 无数据丢失                                    │
│                                                         │
│  场景 B: Phase 2 中崩溃（appendEvent 执行中）            │
│  ├─ 可能状态: recording_sessions status='in_progress'   │
│  │           recording_events 有部分事件                 │
│  ├─ 后果: 录制不完整                                    │
│  ├─ load() 行为: 只查 status='complete' → 不可见 ✓      │
│  ├─ 恢复: 下次 startRecording 清理旧 in_progress        │
│  └─ 影响: 本次录制丢失，需重新录制                      │
│                                                         │
│  场景 C: Phase 3 前崩溃（所有事件已写入，但未 finalize）  │
│  ├─ 可能状态: status='in_progress', 所有事件完整         │
│  ├─ load() 行为: 只查 status='complete' → 不可见 ✓      │
│  ├─ 恢复: 下次 startRecording 清理旧 in_progress        │
│  └─ 影响: 完整录制被清理，需重新录制（保守策略）          │
│                                                         │
│  场景 D: Phase 3 中崩溃（finalizeRecording 执行中）      │
│  ├─ 可能状态: UPDATE 部分执行                            │
│  ├─ SQLite 保证: 单条 UPDATE 是原子的                   │
│  ├─ 恢复: status 要么仍是 in_progress，要么已是 complete │
│  └─ 影响: 取决于 UPDATE 是否完成                        │
│                                                         │
│  核心安全保证:                                           │
│  ┌───────────────────────────────────────────────────┐  │
│  │  load() 只返回 status='complete' 的录制            │  │
│  │  → 任何不完整的录制对回放完全不可见                 │  │
│  │  → 不会回放部分录制（避免静默错误）                 │  │
│  │  → 崩溃后的残留数据在下次录制时自动清理             │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 7.5 load() 安全过滤

**文件**: `packages/core/src/Layers/LibSQL.ts` 第 365-418 行

```typescript
// packages/core/src/Layers/LibSQL.ts:365-418
load(hash: string): Effect.Effect<RecordingEntry | null, StoreError> {
  return Effect.gen(function* () {
    const db = yield* LibSQLClient

    // 安全过滤: 只查询 status='complete' 的录制
    const sessionResult = yield* db.execute(
      sql`SELECT * FROM recording_sessions
          WHERE request_hash = ${hash}
          AND status = 'complete'
          LIMIT 1`
    )

    if (sessionResult.rows.length === 0) {
      return null  // 未找到完整录制
    }

    const session = sessionResult.rows[0]

    // 查询关联的事件（按顺序）
    const eventsResult = yield* db.execute(
      sql`SELECT event_data FROM recording_events
          WHERE recording_id = ${session.recording_id}
          ORDER BY event_index ASC`
    )

    // 重建 RecordingEntry
    return {
      hash,
      prompt: session.prompt,
      provider: session.provider,
      streamData: eventsResult.rows.map(
        (row) => JSON.parse(row.event_data as string)
      ),
      result: JSON.parse(session.response as string),
      recordedAt: new Date(session.created_at as string),
    }
  })
}
```

```
load() 安全过滤流程:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  load(hash)                                             │
│       │                                                 │
│       ├─ SELECT ... WHERE hash AND status='complete'    │
│       │   │                                             │
│       │   ├─ 0 行 → return null                        │
│       │   │   └─ 安全: in_progress 录制完全不可见       │
│       │   │                                             │
│       │   └─ 1 行 → 继续查询事件                       │
│       │       │                                         │
│       │       ├─ SELECT events ORDER BY event_index    │
│       │       │                                         │
│       │       └─ 重建 RecordingEntry                    │
│       │           ├─ streamData: 解析每个 event_data    │
│       │           └─ result: 解析 response JSON        │
│       │                                                 │
│       └─ return RecordingEntry                          │
│                                                         │
│  安全保证总结:                                           │
│  ├─ WHERE status='complete' — 过滤不完整录制            │
│  ├─ LIMIT 1 — 同 hash 只取最新完整录制                   │
│  ├─ ORDER BY event_index — 保证事件顺序                  │
│  └─ JSON.parse — 反序列化事件和结果                     │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 8. InMemory 实现（测试/开发）

### 8.1 makeInMemoryRecorderLayer()

**文件**: `packages/server/src/http/Server.ts` 第 53-144 行

```typescript
// packages/server/src/http/Server.ts:53-144
export function makeInMemoryRecorderLayer() {
  // 内存存储: Map<hash, RecordingEntry>
  const recordings = new Map<string, RecordingEntry>()

  // 事件缓冲: Map<recordingId, AgentStreamEvent[]>
  const eventBuffers = new Map<string, AgentStreamEvent[]>()

  return Layer.succeed(
    ProviderRecorder,
    ProviderRecorder.of({
      // ── load ──
      load: (hash) =>
        Effect.sync(() => recordings.get(hash) ?? null),

      // ── delete ──
      delete: (hash) =>
        Effect.sync(() => { recordings.delete(hash) }),

      // ── list ──
      list: () =>
        Effect.sync(() =>
          Array.from(recordings.values()).map((r) => ({
            hash: r.hash,
            prompt: r.prompt,
            provider: r.provider,
            recordedAt: r.recordedAt,
          }))
        ),

      // ── startRecording ──
      startRecording: (hash, meta) =>
        Effect.sync(() => {
          const recordingId = crypto.randomUUID()
          eventBuffers.set(recordingId, [])
          return recordingId
        }),

      // ── appendEvent ──
      appendEvent: (recordingId, event) =>
        Effect.sync(() => {
          const buffer = eventBuffers.get(recordingId)
          if (buffer) buffer.push(event)
        }),

      // ── finalizeRecording ──
      finalizeRecording: (recordingId, result) =>
        Effect.sync(() => {
          const buffer = eventBuffers.get(recordingId) ?? []
          // 注意: InMemory 实现简化了 hash 关联
          // 生产环境通过 LibSQL 维护 hash → recordingId 映射
          eventBuffers.delete(recordingId)
        }),
    })
  )
}
```

### 8.2 完整实现 6 个方法

| 方法 | InMemory 实现 | LibSQL 实现 | 差异 |
|------|--------------|-------------|------|
| `load(hash)` | `Map.get(hash)` | `SELECT ... WHERE hash AND status='complete'` | 无状态过滤 |
| `delete(hash)` | `Map.delete(hash)` | `DELETE ... WHERE hash` | 无级联删除 |
| `list()` | `Array.from(Map.values())` | `SELECT ... FROM recording_sessions` | 无分页 |
| `startRecording` | `Map.set(id, [])` | `INSERT INTO recording_sessions` | 无幂等清理 |
| `appendEvent` | `buffer.push(event)` | `INSERT INTO recording_events` | 无原子索引 |
| `finalizeRecording` | `Map.set(hash, entry)` | `UPDATE ... SET status='complete'` | 无状态转换 |

### 8.3 NO MOCKS policy

```
NO MOCKS policy 设计理念:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  传统测试方式:                                           │
│  ├─ jest.mock() / vi.mock()                             │
│  ├─ 手动 mock ProviderRecorder 接口                     │
│  ├─ mock 行为可能与真实实现不一致                        │
│  └─ 测试通过 ≠ 生产正确                                 │
│                                                         │
│  OpenHarness 方式:                                       │
│  ├─ InMemory 实现是 ProviderRecorderService 的真实实现   │
│  ├─ 使用 Effect.sync 而非 mock                          │
│  ├─ 行为与 LibSQL 实现语义一致                           │
│  ├─ 通过 Layer 切换，代码零修改                          │
│  └─ 测试通过 = 生产正确（语义等价）                      │
│                                                         │
│  Layer 切换示意:                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │  测试:                                            │  │
│  │  program.pipe(Effect.provide(makeInMemoryRecorderLayer()))│
│  │                                                   │  │
│  │  生产:                                            │  │
│  │  program.pipe(Effect.provide(ProviderRecorderLibSQL))│  │
│  │                                                   │  │
│  │  业务代码完全不变！                                 │  │
│  └───────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 9. 测试模式

### 9.1 E2E 录制/回放测试

**文件**: `packages/server/test/recording-playback-e2e.test.ts`

```
E2E 测试流程:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  测试 1: Live 模式录制                                   │
│  ├─ 设置 mode = "live"                                  │
│  ├─ 提供 InMemoryRecorderLayer                         │
│  ├─ 运行 runAgentDef()                                  │
│  ├─ 验证: API 被调用                                    │
│  ├─ 验证: recorder.startRecording 被调用                │
│  ├─ 验证: recorder.appendEvent 被多次调用               │
│  └─ 验证: recorder.finalizeRecording 被调用             │
│                                                         │
│  测试 2: Playback 模式回放                               │
│  ├─ 设置 mode = "playback"                              │
│  ├─ 使用同一 recorder（已有录制数据）                    │
│  ├─ 运行 runAgentDef()                                  │
│  ├─ 验证: API 未被调用                                  │
│  ├─ 验证: 输出与录制一致                                │
│  └─ 验证: 结果通过 Zod schema 验证                      │
│                                                         │
│  测试 3: 录制 → 回放一致性                               │
│  ├─ Live 模式运行，捕获输出                             │
│  ├─ Playback 模式运行，捕获输出                         │
│  └─ 断言: 两次输出完全一致                              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 9.2 崩溃安全测试

**文件**: `packages/server/test/provider-recording.test.ts` 第 299-331 行

```
崩溃安全测试:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  测试场景:                                               │
│                                                         │
│  1. startRecording 后崩溃（未 appendEvent）              │
│     ├─ 模拟: startRecording → 进程退出                  │
│     ├─ 验证: recording_sessions 有 in_progress 记录     │
│     ├─ 验证: load() 返回 null（不可见）                 │
│     └─ 验证: 重新 startRecording 清理旧记录              │
│                                                         │
│  2. appendEvent 中途崩溃                                 │
│     ├─ 模拟: startRecording → appendEvent x3 → 崩溃    │
│     ├─ 验证: recording_events 有 3 条记录               │
│     ├─ 验证: load() 返回 null（status 仍 in_progress）  │
│     └─ 验证: 重新 startRecording 清理旧数据              │
│                                                         │
│  3. finalizeRecording 前崩溃                             │
│     ├─ 模拟: 全部 appendEvent → 崩溃（未 finalize）     │
│     ├─ 验证: 所有事件已持久化                            │
│     ├─ 验证: load() 返回 null（status 仍 in_progress）  │
│     └─ 验证: 重新录制覆盖旧数据                         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 9.3 幂等清理测试

**文件**: `packages/server/test/provider-recording.test.ts` 第 333-378 行

```
幂等清理测试:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  测试场景:                                               │
│                                                         │
│  1. 同 hash 多次 startRecording                         │
│     ├─ startRecording(hash) → id1                       │
│     ├─ startRecording(hash) → id2                       │
│     ├─ 验证: id1 对应的 in_progress 被清理              │
│     └─ 验证: 只有 id2 是活跃的                          │
│                                                         │
│  2. 重复 startRecording 不影响 complete 录制             │
│     ├─ 完整录制: start → append → finalize              │
│     ├─ 再次 startRecording(hash)                        │
│     ├─ 验证: 旧的 complete 录制仍可通过 load() 访问      │
│     └─ 验证: 新的 in_progress 录制独立存在               │
│                                                         │
│  3. DELETE 只清理 in_progress                            │
│     ├─ 验证: startRecording 的 DELETE WHERE 条件         │
│     │   只包含 status='in_progress'                     │
│     └─ 验证: complete 录制不受影响                      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 9.4 确定性回放测试

**文件**: `packages/server/test/provider-recording.test.ts` 第 175-241 行

```
确定性回放测试:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  核心断言:                                               │
│                                                         │
│  1. 相同输入 → 相同哈希                                  │
│     ├─ hashProviderRequest({ prompt, schema, opts, tools })│
│     ├─ 多次调用，结果完全一致                             │
│     └─ 验证: hash 字符串 === hash 字符串                 │
│                                                         │
│  2. 排序确定性                                           │
│     ├─ providerOptions: { b: 1, a: 2 }                  │
│     ├─ providerOptions: { a: 2, b: 1 }                  │
│     └─ 验证: 两者产生相同哈希                            │
│                                                         │
│  3. tools 排序确定性                                     │
│     ├─ tools: [{ name: "z" }, { name: "a" }]           │
│     ├─ tools: [{ name: "a" }, { name: "z" }]           │
│     └─ 验证: 两者产生相同哈希                            │
│                                                         │
│  4. 回放输出一致性                                       │
│     ├─ 录制: live 模式捕获完整输出                       │
│     ├─ 回放: playback 模式获取输出                       │
│     └─ 验证: 逐事件对比，完全一致                        │
│                                                         │
│  5. 多次回放一致性                                       │
│     ├─ 同一录制回放 10 次                                │
│     └─ 验证: 10 次输出完全相同                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 9.5 VCR 路由集成测试

**文件**: `packages/server/test/vcr-routes.test.ts`

```
VCR 路由集成测试:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  HTTP API 端点测试:                                      │
│                                                         │
│  GET  /api/recordings                                    │
│  ├─ 返回所有录制摘要列表                                  │
│  └─ 验证: 响应格式、字段完整性                           │
│                                                         │
│  GET  /api/recordings/:hash                              │
│  ├─ 返回完整录制                                         │
│  └─ 验证: 包含 streamData 和 result                     │
│                                                         │
│  DELETE /api/recordings/:hash                            │
│  ├─ 删除指定录制                                         │
│  └─ 验证: 再次 GET 返回 404                             │
│                                                         │
│  POST /api/recordings/rerun                              │
│  ├─ 重新录制指定 hash                                    │
│  └─ 验证: 旧录制被替换                                  │
│                                                         │
│  集成测试特点:                                           │
│  ├─ 使用真实 HTTP 服务器                                 │
│  ├─ InMemoryRecorderLayer 作为后端                      │
│  └─ 验证完整请求-响应生命周期                            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 9.6 录制脚本

**文件**: `packages/testing/src/record.ts`

```
录制脚本工作流:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  packages/testing/src/record.ts                         │
│                                                         │
│  用途: 批量预录制 Agent 响应，生成共享测试数据库          │
│                                                         │
│  工作流:                                                 │
│  1. 定义测试用例列表                                     │
│     └─ [{ prompt, schema, tools, expectedOutput }]       │
│                                                         │
│  2. 设置 mode = "live"                                  │
│  3. 逐个运行测试用例                                     │
│     └─ runAgentDef() → 录制到 LibSQL                    │
│                                                         │
│  4. 导出录制数据库                                       │
│     └─ 复制 .db 文件到 packages/testing/                │
│                                                         │
│  5. CI/CD 中使用                                         │
│     └─ mode = "playback" + 共享 .db 文件                │
│                                                         │
│  优势:                                                   │
│  ├─ 一次录制，无限回放                                   │
│  ├─ CI/CD 零 API 成本                                    │
│  ├─ 完全确定性测试                                       │
│  └─ 共享录制数据库 → 团队协作                            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 10. 错误类型

### 10.1 RecordingNotFound

**文件**: `packages/core/src/Domain/Errors.ts` 第 78-81 行

```typescript
// packages/core/src/Domain/Errors.ts:78-81
export class RecordingNotFound extends Data.TaggedError("RecordingNotFound")<{
  readonly hash: string
  readonly message: string
}> {}
```

**触发场景**：

| 场景 | 原因 | 处理建议 |
|------|------|----------|
| Playback 模式，未找到录制 | 从未在 live 模式运行过该请求 | 切换到 live 模式录制 |
| 录制被手动删除 | `delete(hash)` 或 API 删除 | 重新录制 |
| 哈希不匹配 | prompt/schema/options 发生变化 | 重新录制 |

### 10.2 StoreError

**文件**: `packages/core/src/Domain/Errors.ts` 第 29-32 行

```typescript
// packages/core/src/Domain/Errors.ts:29-32
export class StoreError extends Data.TaggedError("StoreError")<{
  readonly message: string
  readonly cause?: unknown
}> {}
```

**触发场景**：LibSQL 数据库操作失败（磁盘满、权限错误、SQL 语法错误等）。

### 10.3 AgentError

**文件**: `packages/core/src/Domain/Errors.ts` 第 35-41 行

```typescript
// packages/core/src/Domain/Errors.ts:35-41
export class AgentError extends Data.TaggedError("AgentError")<{
  readonly agentName: string
  readonly message: string
  readonly cause?: unknown
}> {}
```

**触发场景**：Agent 执行过程中的通用错误（schema 验证失败、状态更新异常等）。

### 10.4 ProviderError

**文件**: `packages/core/src/Domain/Errors.ts` 第 44-50 行

```typescript
// packages/core/src/Domain/Errors.ts:44-50
export class ProviderError extends Data.TaggedError("ProviderError")<{
  readonly provider: string
  readonly message: string
  readonly cause?: unknown
}> {}
```

**触发场景**：Provider API 调用失败（网络错误、API 限流、认证失败等）。

**错误类型层次关系**：

```
错误类型层次:
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  Data.TaggedError (Effect 基类)                         │
│  │                                                      │
│  ├─ RecordingNotFound                                   │
│  │   └─ { hash: string, message: string }               │
│  │   └─ VCR 特有: 录制未找到                            │
│  │                                                      │
│  ├─ StoreError                                          │
│  │   └─ { message: string, cause?: unknown }            │
│  │   └─ 存储层: DB 操作失败                              │
│  │                                                      │
│  ├─ AgentError                                          │
│  │   └─ { agentName: string, message: string, ... }     │
│  │   └─ Agent 层: 执行错误                              │
│  │                                                      │
│  └─ ProviderError                                       │
│      └─ { provider: string, message: string, ... }      │
│      └─ Provider 层: API 调用错误                       │
│                                                         │
│  共同特性:                                               │
│  ├─ Data.TaggedError: 编译时 _tag 区分                   │
│  ├─ Effect.match: 模式匹配错误处理                       │
│  └─ cause?: unknown: 错误链追踪                         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 11. 对 3 个 Harness 的启示

```
VCR 机制对 3 个 Harness 的应用:
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  小说 Harness — 写作风格确定性测试                           │ │
│  │                                                             │ │
│  │  录制场景:                                                  │ │
│  │  ├─ 章节大纲生成 Agent: prompt + genre_schema → outline     │ │
│  │  ├─ 角色对话生成 Agent: context + character_schema → dialogue│ │
│  │  └─ 风格润色 Agent: draft + style_schema → polished         │ │
│  │                                                             │ │
│  │  回放价值:                                                  │ │
│  │  ├─ 验证 prompt 修改不影响已有场景的输出质量                 │ │
│  │  ├─ A/B 测试不同 prompt 模板（同一录制对比）                │ │
│  │  └─ 回归测试: 确保重构后输出风格一致                        │ │
│  │                                                             │ │
│  │  注意: 小说场景的 hash 可能需要包含章节上下文                │ │
│  │  └─ hash = SHA256(prompt + schema + chapter_state)          │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  日常助手 Harness — 对话流程回归测试                        │ │
│  │                                                             │ │
│  │  录制场景:                                                  │ │
│  │  ├─ 意图识别 Agent: user_input + intent_schema → intent     │ │
│  │  ├─ 任务规划 Agent: intent + plan_schema → steps            │ │
│  │  └─ 响应生成 Agent: context + response_schema → reply       │ │
│  │                                                             │ │
│  │  回放价值:                                                  │ │
│  │  ├─ 验证新增意图不影响已有意图的识别准确率                   │ │
│  │  ├─ 回归测试: 确保对话流程重构后行为一致                    │ │
│  │  └─ 性能基准: 回放速度作为响应时间基准                      │ │
│  │                                                             │ │
│  │  注意: 对话场景需要考虑多轮上下文                            │ │
│  │  └─ hash 应包含对话历史摘要，而非完整历史                    │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  代码 Harness — CI/CD 零成本 AI 测试                        │ │
│  │                                                             │ │
│  │  录制场景:                                                  │ │
│  │  ├─ 代码生成 Agent: spec + code_schema → code              │ │
│  │  ├─ 代码审查 Agent: diff + review_schema → review           │ │
│  │  ├─ 测试生成 Agent: code + test_schema → tests             │ │
│  │  └─ Bug 修复 Agent: error + fix_schema → patch             │ │
│  │                                                             │ │
│  │  回放价值:                                                  │ │
│  │  ├─ CI/CD 中零 API 成本运行 AI 测试                        │ │
│  │  ├─ 确定性: 同一 commit 始终产生相同 AI 输出                │ │
│  │  ├─ 回归测试: prompt 工程修改后验证输出质量                 │ │
│  │  └─ 快速迭代: 本地 playback 调试，无需等待 API              │ │
│  │                                                             │ │
│  │  最佳实践:                                                  │ │
│  │  ├─ 预录制常见场景，共享 .db 文件                           │ │
│  │  ├─ CI: mode="playback" + 共享录制数据库                    │ │
│  │  ├─ 开发: mode="live" + 本地录制                            │ │
│  │  └─ 定期重新录制（模型更新后）                              │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  3 个 Harness 共同的实施建议:                                    │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  1. 采用 Effect Context.Tag + Layer 模式                    │ │
│  │     └─ 生产用持久化实现，测试用 InMemory 实现               │ │
│  │                                                             │ │
│  │  2. 实现三阶段提交保证崩溃安全                               │ │
│  │     └─ start → append* → finalize + status 状态机           │ │
│  │                                                             │ │
│  │  3. SHA-256 哈希包含所有影响输出的因素                       │ │
│  │     └─ prompt + schema + options + tools（排序后）          │ │
│  │                                                             │ │
│  │  4. 录制失败不阻断主流程                                     │ │
│  │     └─ catchAll + logWarning                                │ │
│  │                                                             │ │
│  │  5. 定期重新录制（模型版本更新后）                           │ │
│  │     └─ 旧录制可能不匹配新模型行为                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 12. 附录：关键源码文件索引

### 12.1 OpenHarness VCR 系统

| 文件路径 | 关键行号 | 功能 |
|----------|----------|------|
| `packages/core/src/Services/ProviderRecorder.ts` | 22-35 | `RecordingEntry` 结构定义 |
| 同上 | 40-45 | `RecordingEntryMeta` 摘要结构 |
| 同上 | 50-101 | `ProviderRecorderService` 接口（6 个方法） |
| 同上 | 125-128 | `ProviderRecorder` Context.Tag 依赖注入 |
| `packages/core/src/Domain/Provider.ts` | 28 | `ProviderMode = "live" \| "playback"` |
| 同上 | 80-90 | `AgentRunResult` 运行结果结构 |
| 同上 | 95-119 | `AgentStreamEvent` 10 种流式事件联合类型 |
| `packages/core/src/Domain/Hash.ts` | 33-72 | `hashProviderRequest()` SHA-256 哈希索引 |
| `packages/core/src/Services/ProviderMode.ts` | 46 | `ProviderModeContext` Effect 依赖注入 |
| `packages/core/src/Engine/provider.ts` | 156-352 | `runAgentDef()` 完整录制/回放流程 |
| 同上 | 216-236 | Playback 模式实现 |
| 同上 | 240-298 | Live 模式 + 三阶段录制 |
| `packages/core/src/Layers/LibSQL.ts` | 111-122 | 旧版 `provider_recordings` 表 |
| 同上 | 124-137 | `recording_sessions` 表 Schema |
| 同上 | 139-150 | `recording_events` 表 Schema |
| 同上 | 365-418 | `load()` 安全过滤实现 |
| 同上 | 466-511 | `startRecording()` 幂等创建 |
| 同上 | 513-542 | `appendEvent()` 增量持久化 |
| 同上 | 544-566 | `finalizeRecording()` 完成标记 |
| `packages/core/src/Domain/Errors.ts` | 29-32 | `StoreError` 存储错误 |
| 同上 | 35-41 | `AgentError` Agent 错误 |
| 同上 | 44-50 | `ProviderError` Provider 错误 |
| 同上 | 78-81 | `RecordingNotFound` 录制未找到 |
| `packages/server/src/http/Server.ts` | 53-144 | `makeInMemoryRecorderLayer()` 内存实现 |
| `packages/server/test/recording-playback-e2e.test.ts` | — | E2E 录制/回放集成测试 |
| `packages/server/test/provider-recording.test.ts` | 175-241 | 确定性回放测试 |
| 同上 | 299-331 | 崩溃安全测试 |
| 同上 | 333-378 | 幂等清理测试 |
| `packages/server/test/vcr-routes.test.ts` | — | VCR HTTP 路由集成测试 |
| `packages/testing/src/record.ts` | — | 批量录制脚本 |

### 12.2 Hermes Agent 与 Claude Code — VCR 对比

| 维度 | OpenHarness | Claude Code | Hermes Agent |
|------|-------------|-------------|--------------|
| **VCR 系统** | 完整实现 | 无 | 无 |
| **录制机制** | SHA-256 哈希 + 三阶段提交 | — | — |
| **回放机制** | load() + 逐事件 yield | — | — |
| **持久化** | LibSQL (SQLite) | — | — |
| **崩溃安全** | 三阶段提交 + 状态机 | — | — |
| **测试支持** | InMemory Layer + 共享 .db | — | — |
| **确定性** | 完全确定（相同 hash = 相同输出） | 不确定 | 不确定 |
| **API 成本（测试）** | 零 | 按量计费 | 按量计费 |

### 12.3 术语表

| 术语 | 说明 |
|------|------|
| **VCR** | Video Cassette Recorder，录制回放模式，类比录像带 |
| **ProviderMode** | 运行模式：`live`（录制）或 `playback`（回放） |
| **RecordingEntry** | 完整录制条目，包含流式事件和最终结果 |
| **RecordingEntryMeta** | 录制摘要，用于列表展示 |
| **request_hash** | SHA-256 请求哈希，录制的唯一索引 |
| **三阶段提交** | startRecording → appendEvent* → finalizeRecording |
| **Crash-Safe** | 崩溃后系统仍能正确恢复，不会返回不完整数据 |
| **Context.Tag** | Effect 框架的依赖注入标签 |
| **Layer** | Effect 框架的服务组装层 |
| **InMemory** | 内存实现，用于测试，无需数据库 |
| **NO MOCKS** | 不使用 mock，而是提供真实的替代实现 |

---

*本文档基于 OpenHarness (open-harness/open-harness) 源码的深度分析生成。VCR 录制回放机制是 OpenHarness 的核心差异化特性，也是 Claude Code 和 Hermes Agent 均未实现的独特能力。*
