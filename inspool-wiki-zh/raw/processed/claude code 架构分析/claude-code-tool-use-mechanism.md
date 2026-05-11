---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_工具调用机制]]
ingest_group: claude-code-架构分析
---

# Claude Code 工具调用机制深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 目录

1. [工具调用全景](#1-工具调用全景)
2. [Tool 接口完整定义](#2-tool-接口完整定义)
3. [工具调用完整流程](#3-工具调用完整流程)
4. [工具权限检查](#4-工具权限检查)
5. [典型工具实现](#5-典型工具实现)
6. [工具结果格式与回填](#6-工具结果格式与回填)
7. [工具进度系统](#7-工具进度系统)
8. [工具搜索与延迟加载](#8-工具搜索与延迟加载)
9. [工具注册表与池组装](#9-工具注册表与池组装)
10. [总结](#10-总结)

---

## 1. 工具调用全景

### 1.1 工具调用的本质

LLM 只能生成文本，无法直接操作文件系统、执行命令、访问网络。Claude Code 的工具调用机制赋予 LLM "行动能力"——模型通过生成结构化的 `tool_use` 块来表达"我想做什么"，Harness 负责解析、验证、授权、执行，并将结果回填到对话中。

```
┌─────────────────────────────────────────────────────────────┐
│  工具调用循环                                                │
│                                                             │
│  LLM 输出 tool_use 块                                       │
│       │                                                     │
│       ▼                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │ 1. 解析     │ →  │ 2. 验证     │ →  │ 3. 权限检查  │     │
│  │ 提取工具名   │    │ Zod Schema │    │ 三层规则    │     │
│  │ 和参数      │    │ + 值验证    │    │ + ML分类器  │     │
│  └─────────────┘    └─────────────┘    └──────┬──────┘     │
│                                               │             │
│                                    ┌──────────┴──────────┐ │
│                                    ▼                     ▼ │
│                              ┌──────────┐         ┌────────┐│
│                              │ 4. 执行  │         │ 拒绝   ││
│                              │ tool.call│         │ 返回   ││
│                              └────┬─────┘         └────────┘│
│                                   │                        │
│                                   ▼                        │
│                              ┌──────────┐                  │
│                              │ 5. 回填  │                  │
│                              │ 结果到   │                  │
│                              │ messages │                  │
│                              └────┬─────┘                  │
│                                   │                        │
│                                   ▼                        │
│                              再次调用 API ←────────────────┘│
│                              （带完整历史 + 工具结果）       │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 工具调用涉及的源码文件

| 文件 | 功能 |
|------|------|
| `src/Tool.ts` | Tool 接口定义、类型系统 |
| `src/tools.ts` | 工具注册表、工具池组装 |
| `src/query.ts` | 查询循环、工具调用触发 |
| `src/services/tools/toolExecution.ts` | 单个工具执行完整流程 |
| `src/services/tools/toolOrchestration.ts` | 工具批量编排（并发/串行） |
| `src/hooks/useCanUseTool.tsx` | 权限检查 Hook |
| `src/utils/permissions/permissions.ts` | 权限判断核心逻辑 |
| `src/tools/ToolSearchTool/` | 工具搜索与延迟加载 |
| `src/tools/*/` | 各工具的具体实现 |

---

## 2. Tool 接口完整定义

### 2.1 Tool 泛型接口

```typescript
// src/Tool.ts
type Tool<Input = z.ZodType, Output = unknown, P extends ToolProgressData = never> = {
  // ═══════════════════════════════════════════════
  // 核心字段
  // ═══════════════════════════════════════════════

  /** 工具主名称（如 "BashTool"） */
  name: string

  /** 向后兼容的别名列表 */
  aliases?: string[]

  /** 3-10词的搜索提示，供 ToolSearchTool 关键词匹配 */
  searchHint?: string

  /** 输入参数的 Zod schema */
  inputSchema: Input

  /** MCP 工具可直接用 JSON Schema 格式 */
  inputJSONSchema?: ToolInputJSONSchema

  /** 输出的 Zod schema */
  outputSchema?: z.ZodType<unknown>

  // ═══════════════════════════════════════════════
  // 核心方法
  // ═══════════════════════════════════════════════

  /**
   * 工具执行方法 — 核心中的核心
   * 接收输入、上下文、权限函数、父消息、进度回调
   * 返回 ToolResult<Output>
   */
  call(
    input: z.infer<Input>,
    toolUseContext: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: ToolCallProgress<P>,
  ): Promise<ToolResult<Output>>

  /** 根据输入动态生成描述 */
  description(input: z.infer<Input>): Promise<string>

  /** 工具的系统提示词 */
  prompt(input: z.infer<Input>): Promise<string>

  /** 用户可见的工具名称（默认等于 name） */
  userFacingName(): string

  /** 将工具输出映射为 API 格式的 tool_result */
  mapToolResultToToolResultBlockParam(
    data: Output, toolUseID: string
  ): ToolResultBlockParam

  // ═══════════════════════════════════════════════
  // UI 渲染方法
  // ═══════════════════════════════════════════════

  /** 渲染工具调用消息 UI */
  renderToolUseMessage(input: z.infer<Input>): React.ReactNode

  /** 渲染工具结果 UI */
  renderToolResultMessage?(result: Output, input: z.infer<Input>): React.ReactNode

  /** 渲染工具进度 UI */
  renderToolUseProgressMessage?(progress: P): React.ReactNode

  /** 渲染拒绝 UI */
  renderToolUseRejectedMessage?(input: z.infer<Input>): React.ReactNode

  /** 渲染错误 UI */
  renderToolUseErrorMessage?(error: string): React.ReactNode

  /** 渲染工具标签（超时、模型等） */
  renderToolUseTag?(input: z.infer<Input>): React.ReactNode

  /** 渲染排队消息 */
  renderToolUseQueuedMessage?(input: z.infer<Input>): React.ReactNode

  /** 分组渲染多个并行工具 */
  renderGroupedToolUse?(
    inputs: Array<{ input: z.infer<Input>; tool: Tool }>
  ): React.ReactNode | null

  /** 紧凑视图的摘要 */
  getToolUseSummary?(input: z.infer<Input>): string | null

  /** Spinner 活动描述 */
  getActivityDescription?(input: z.infer<Input>): string | null

  // ═══════════════════════════════════════════════
  // 权限与安全
  // ═══════════════════════════════════════════════

  /** 工具级权限检查（默认: allow） */
  checkPermissions(
    input: z.infer<Input>, toolUseContext: ToolUseContext
  ): Promise<PermissionResult>

  /** 输入值验证 */
  validateInput?(input: z.infer<Input>): Promise<ValidationResult>

  /** 是否可并发执行（默认: false，保守假设不安全） */
  isConcurrencySafe(): boolean

  /** 是否只读（默认: false） */
  isReadOnly(): boolean

  /** 是否执行不可逆操作（默认: false） */
  isDestructive?(): boolean

  /** 是否启用（默认: true） */
  isEnabled(): boolean

  /** 用户中断时的行为: 'cancel' | 'block'（默认: block） */
  interruptBehavior?(): 'cancel' | 'block'

  /** 是否需要用户交互 */
  requiresUserInteraction?(): boolean

  /** 自动模式分类器输入（默认: 空字符串，跳过分类器） */
  toAutoClassifierInput(input: z.infer<Input>): unknown

  /** 为 hook 权限模式准备匹配器 */
  preparePermissionMatcher?(
    input: z.infer<Input>
  ): Promise<(pattern: string) => boolean>

  // ═══════════════════════════════════════════════
  // 工具分类与元数据
  // ═══════════════════════════════════════════════

  /** 是否为搜索/读操作（影响 UI 折叠） */
  isSearchOrReadCommand?(): { isSearch: boolean; isRead: boolean; isList?: boolean }

  /** 是否为开放世界工具 */
  isOpenWorld?(): boolean

  /** 是否为 MCP 工具 */
  isMcp?: boolean

  /** 是否为 LSP 工具 */
  isLsp?: boolean

  /** 是否延迟加载（需 ToolSearch 先加载） */
  shouldDefer?: boolean

  /** 是否永远不延迟（初始 prompt 就包含） */
  alwaysLoad?: boolean

  /** MCP 工具的服务器和工具名 */
  mcpInfo?: { serverName: string; toolName: string }

  /** 工具结果最大字符数（超限持久化到磁盘） */
  maxResultSizeChars: number

  /** 是否启用严格模式 */
  strict?: boolean

  /** 获取工具操作的文件路径 */
  getPath?(input: z.infer<Input>): string

  /** 判断两个输入是否等价 */
  inputsEquivalent?(a: z.infer<Input>, b: z.infer<Input>): boolean

  /** 回填派生字段（如展开 ~ 路径） */
  backfillObservableInput?(input: z.infer<Input>): void

  /** 透明包装器（如 REPL） */
  isTransparentWrapper?(): boolean

  /** 转录搜索索引文本 */
  extractSearchText?(input: z.infer<Input>): string

  /** 非详细渲染是否被截断 */
  isResultTruncated?(result: Output): boolean
}
```

### 2.2 关键辅助类型

```typescript
/** 工具执行结果 */
type ToolResult<T> = {
  data: T                              // 工具输出数据
  newMessages?: Message[]              // 可选的附加消息（如图片元数据）
  contextModifier?: (ctx) => ToolUseContext  // 上下文修改器
  mcpMeta?: { _meta?, structuredContent? }   // MCP 协议元数据
}

/** 输入验证结果 */
type ValidationResult =
  | { result: true }
  | { result: false; message: string; errorCode: number }

/** 工具进度 */
type ToolProgress<P extends ToolProgressData> = {
  toolUseID: string
  data: P
}
type ToolCallProgress<P> = (progress: ToolProgress<P>) => void

/** 设置工具 JSX UI 的回调 */
type SetToolJSXFn = (args: {
  jsx: React.ReactNode | null
  shouldHidePromptInput: boolean
  shouldContinueAnimation?: true
  showSpinner?: boolean
  isLocalJSXCommand?: boolean
  isImmediate?: boolean
  clearLocalJSX?: boolean
} | null) => void
```

### 2.3 ToolUseContext — 工具执行上下文

```typescript
type ToolUseContext = {
  options: {
    commands: Command[]              // 所有可用命令
    tools: Tools                     // 所有可用工具
    mcpClients: MCPServerConnection[] // MCP 客户端列表
    agentDefinitions: AgentDefinitionsResult // Agent 定义
    maxBudgetUsd?: number            // 最大预算
    thinkingConfig: ThinkingConfig   // 思考配置
    refreshTools?: () => Tools       // 中途刷新工具列表
    // ... 更多配置
  }
  abortController: AbortController  // 中断控制器
  readFileState: FileStateCache     // 文件读取状态缓存（LRU）
  getAppState(): AppState           // 获取应用状态
  setAppState(f: (prev: AppState) => AppState): void  // 更新应用状态
  setToolJSX: SetToolJSXFn          // 设置工具 JSX UI
  messages: Message[]               // 当前消息列表
  setInProgressToolUseIDs: (ids: Set<string>) => void // 设置执行中工具 ID
  contentReplacementState: ContentReplacementState // 工具结果预算管理
  queryTracking: QueryChainTracking  // 查询链追踪
  requestPrompt: (...) => ...       // 交互式提示回调工厂
}
```

### 2.4 ToolPermissionContext — 权限上下文

```typescript
type ToolPermissionContext = {
  mode: PermissionMode              // 'default' | 'plan' | 'bypassPermissions' | 'auto' | 'dontAsk'
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource  // 自动放行规则
  alwaysDenyRules: ToolPermissionRulesBySource   // 自动拒绝规则
  alwaysAskRules: ToolPermissionRulesBySource    // 询问规则
  isBypassPermissionsModeAvailable: boolean
  isAutoModeAvailable?: boolean
  shouldAvoidPermissionPrompts?: boolean         // 后台 Agent 自动拒绝
  awaitAutomatedChecksBeforeDialog?: boolean     // 协调器等待自动检查
  prePlanMode?: PermissionMode
}
```

### 2.5 buildTool() 工厂函数

所有工具通过 `buildTool()` 构建，自动填充默认值：

```typescript
// src/Tool.ts
function buildTool<Input, Output, P>(definition: Partial<Tool<Input, Output, P>>): Tool<Input, Output, P> {
  return {
    isEnabled: () => true,              // 默认启用
    isConcurrencySafe: () => false,      // 保守假设不安全
    isReadOnly: () => false,             // 保守假设写操作
    isDestructive: () => false,
    checkPermissions: async () => ({ behavior: 'allow', updatedInput }), // 委托给通用权限
    toAutoClassifierInput: () => '',     // 跳过分类器
    userFacingName: () => definition.name,
    // ... 用户定义的字段覆盖默认值
    ...definition,
  }
}
```

---

## 3. 工具调用完整流程

### 3.1 四个阶段

```
┌─────────────────────────────────────────────────────────────┐
│  阶段一: API 流式响应收集 (query.ts)                         │
│  ─────────────────────────────────────────────────────────  │
│  1. 流式调用 API: for await (const msg of callModel({...})) │
│  2. 从 assistant 消息中提取 type === 'tool_use' 的内容块    │
│  3. backfillObservableInput() 回填派生字段                  │
│  4. 收集到 toolUseBlocks 数组                               │
│                                                             │
│  阶段二: 工具批量编排 (toolOrchestration.ts)                 │
│  ─────────────────────────────────────────────────────────  │
│  5. partitionToolCalls() 分批:                              │
│     ├─ 连续的并发安全工具 → 同一批次                         │
│     └─ 非并发安全工具 → 单独一批                            │
│  6. 并发批次: runToolsConcurrently() (最大并发 10)          │
│  7. 串行批次: runToolsSerially()                            │
│                                                             │
│  阶段三: 单个工具执行 (toolExecution.ts)                     │
│  ─────────────────────────────────────────────────────────  │
│  8.  findToolByName() 查找工具定义                          │
│  9.  Zod schema 类型验证                                    │
│  10. tool.validateInput() 值验证                            │
│  11. PreToolUse Hooks 执行                                  │
│  12. canUseTool() 权限检查                                  │
│  13. tool.call() 执行工具                                   │
│  14. mapToolResultToToolResultBlockParam() 结果映射         │
│  15. PostToolUse Hooks 执行                                 │
│                                                             │
│  阶段四: 结果回填 (query.ts)                                 │
│  ─────────────────────────────────────────────────────────  │
│  16. 工具结果包装为 UserMessage (type: 'user')              │
│  17. push 到 mutableMessages                                │
│  18. 再次调用 API（带完整历史 + 工具结果）                   │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 阶段一：API 流式响应收集

```typescript
// src/query.ts — 查询循环
for await (const message of deps.callModel({
  systemPrompt, messages: messagesForQuery, tools, ...
})) {
  // 提取 tool_use 块
  const toolUseBlocks = message.content
    .filter(block => block.type === 'tool_use')

  // 回填派生字段（如展开 ~ 路径）
  for (const toolUse of toolUseBlocks) {
    const tool = findToolByName(toolUse.name, tools)
    tool?.backfillObservableInput?.(toolUse.input)
  }

  // 收集工具调用
  allToolUseBlocks.push(...toolUseBlocks)
}
```

### 3.3 阶段二：工具批量编排

```typescript
// src/services/tools/toolOrchestration.ts

// 分批策略: 连续的并发安全工具归为同一批次
function partitionToolCalls(toolCalls, tools) {
  const batches = []
  let currentBatch = []

  for (const call of toolCalls) {
    const tool = findToolByName(call.name, tools)
    if (tool?.isConcurrencySafe() && currentBatch.length > 0
        && currentBatch.every(c => findToolByName(c.name, tools)?.isConcurrencySafe())) {
      currentBatch.push(call)  // 并发安全，加入当前批次
    } else {
      if (currentBatch.length) batches.push(currentBatch)
      currentBatch = [call]     // 新批次
    }
  }
  if (currentBatch.length) batches.push(currentBatch)
  return batches
}

// 并发执行（最大并发 10）
async function runToolsConcurrently(calls) {
  return all(calls.map(call => runToolUse(call)), { concurrency: 10 })
}

// 串行执行
async function runToolsSerially(calls) {
  const results = []
  for (const call of calls) {
    results.push(await runToolUse(call))
  }
  return results
}
```

### 3.4 阶段三：单个工具执行（核心）

```typescript
// src/services/tools/toolExecution.ts — runToolUse()

async function runToolUse(toolCall, toolUseContext) {
  const { name, input: rawInput, id: toolUseID } = toolCall

  // Step 1: 查找工具定义
  const tool = findToolByName(name, tools)

  // Step 2: Zod schema 类型验证
  const parseResult = tool.inputSchema.safeParse(rawInput)
  if (!parseResult.success) {
    return { error: 'InputValidationError', message: parseResult.error.message }
  }
  const validatedInput = parseResult.data

  // Step 3: 值验证
  if (tool.validateInput) {
    const validation = await tool.validateInput(validatedInput)
    if (!validation.result) {
      return { error: 'ValidationError', message: validation.message }
    }
  }

  // Step 4: PreToolUse Hooks
  const hookResult = await runPreToolUseHooks(tool, validatedInput, toolUseContext)
  if (hookResult?.stop) return { error: 'HookBlocked' }
  if (hookResult?.hookUpdatedInput) validatedInput = hookResult.hookUpdatedInput

  // Step 5: 权限检查
  const permissionResult = await canUseTool(
    tool, validatedInput, toolUseContext, parentMessage, toolUseID
  )
  if (permissionResult.behavior !== 'allow') {
    return { error: 'PermissionDenied', message: permissionResult.message }
  }

  // Step 6: 执行工具
  const result = await tool.call(
    validatedInput, toolUseContext, canUseTool, parentMessage,
    onProgress  // 进度回调
  )

  // Step 7: 结果映射
  const toolResultBlock = tool.mapToolResultToToolResultBlockParam(result.data, toolUseID)

  // Step 8: PostToolUse Hooks
  await runPostToolUseHooks(tool, result, toolUseContext)

  // Step 9: 组装结果消息
  return {
    message: {
      type: 'user',
      role: 'user',
      content: [{ type: 'tool_result', tool_use_id: toolUseID, ...toolResultBlock }],
      ...(result.newMessages ? { newMessages: result.newMessages } : {}),
    }
  }
}
```

### 3.5 阶段四：结果回填

```typescript
// src/query.ts — 结果回填到消息列表
for await (const update of toolUpdates) {
  if (update.message) {
    yield update.message  // yield 给消费者（TUI 渲染）

    // 工具结果作为 UserMessage 添加到消息列表
    toolResults.push(
      ...normalizeMessagesForAPI([update.message], tools)
        .filter(_ => _.type === 'user')  // 只保留 user 类型
    )
  }
  if (update.newContext) {
    updatedToolUseContext = update.newContext  // 更新上下文
  }
}

// 工具结果加入 mutableMessages，下一轮 API 调用时发送
messages.push(...toolResults)
```

### 3.6 中断处理

```typescript
// 当流被中断时，为所有未完成的 tool_use 块生成错误 tool_result
function yieldMissingToolResultBlocks(toolUseBlocks, tools) {
  for (const block of toolUseBlocks) {
    yield {
      type: 'user',
      role: 'user',
      content: [{
        type: 'tool_result',
        tool_use_id: block.id,
        content: 'Tool execution was interrupted.',
        is_error: true,
      }],
    }
  }
}
```

---

## 4. 工具权限检查

### 4.1 权限检查流程

```
canUseTool(tool, input, context, message, toolUseID)
    │
    ├─ 1. createPermissionContext() — 创建权限上下文
    │
    ├─ 2. resolveIfAborted() — 检查是否已中断
    │
    └─ 3. hasPermissionsToUseTool() — 核心权限判断
        │
        ├─ Step 1: 检查拒绝规则
        │   ├─ 1a. getDenyRuleForTool() — 整个工具被拒绝 → deny
        │   ├─ 1b. getAskRuleForTool() — 整个工具需要询问 → ask
        │   ├─ 1c. tool.checkPermissions() — 工具自身检查
        │   ├─ 1d. 安全检查 (.git/, .claude/ 等) → ask
        │   └─ 1e. requiresUserInteraction + ask → ask
        │
        ├─ Step 2: 检查允许规则
        │   ├─ 2a. bypassPermissions 模式 → allow
        │   └─ 2b. toolAlwaysAllowedRule() → allow
        │
        └─ Step 3: 转换为 ask
            └─ 返回 ask，附带建议规则

    ┌─ behavior === 'allow' → 直接返回允许
    │
    ├─ behavior === 'deny' → 记录拒绝，返回
    │
    └─ behavior === 'ask' → 需要用户交互
        ├─ dontAsk 模式 → 转换为 deny
        ├─ auto 模式 → ML 分类器自动决策
        │   ├─ 安全检查不可分类器批准的 → deny
        │   └─ acceptEdits 快速路径 → 安全编辑自动允许
        └─ default 模式 → 弹出交互式权限对话框
```

### 4.2 三层权限规则

```
┌─────────────────────────────────────────────────┐
│  Always Allow Rules（自动放行）                  │
│  例: 读取工作目录内的文件                         │
│  匹配: 工具名 + 可选的内容规则                    │
│                                                 │
│  Always Deny Rules（自动拒绝）                   │
│  例: 删除 /etc/ 下的文件                         │
│  匹配: 工具名 + 可选的内容规则                    │
│                                                 │
│  Always Ask Rules（询问用户）                    │
│  例: 写入文件、执行未知命令                       │
│  匹配: 工具名 + 可选的内容规则                    │
└─────────────────────────────────────────────────┘
```

### 4.3 三种权限模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **Ask（默认）** | 每次敏感操作弹窗询问用户 | 日常使用 |
| **Auto** | ML 分类器自动决策 | CI/CD、自动化 |
| **Bypass** | 全部放行，记录审计日志 | 高信任环境 |

---

## 5. 典型工具实现

### 5.1 FileReadTool — 文件读取

```typescript
// src/tools/FileReadTool/FileReadTool.ts

const inputSchema = lazySchema(() =>
  z.strictObject({
    file_path: z.string()
      .describe('The absolute path to the file to read'),
    offset: semanticNumber(z.number().int().nonnegative().optional())
      .describe('The line number to start reading from'),
    limit: semanticNumber(z.number().int().positive().optional())
      .describe('The number of lines to read'),
    pages: z.string().optional()
      .describe('Page range for PDF files (e.g., "1-5")'),
  })
)

// call() 方法: 读取文件，返回文本/图片/notebook/pdf
// mapToolResultToToolResultBlockParam(): 根据 data.type 分发
//   - text: 带行号的内容 + 网络风险提醒
//   - image: base64 图片块
//   - notebook: notebook cells
//   - pdf: PDF 元数据
//   - file_unchanged: 去重存根
```

### 5.2 FileEditTool — 文件编辑

```typescript
// src/tools/FileEditTool/FileEditTool.ts

// 输入: file_path, old_string, new_string, replace_all
// call() 方法: 搜索替换文件内容
// mapToolResultToToolResultBlockParam():
//   { content: `The file ${filePath} has been updated successfully.` }
```

### 5.3 BashTool — Shell 命令执行

```typescript
// src/tools/BashTool/BashTool.ts

// 输入: command, timeout?, cwd?, description?
// call() 方法:
//   1. Bash 5 层安全栈检查
//   2. 在子进程中执行命令
//   3. 捕获 stdout/stderr
//   4. 报告进度（命令输出实时流式）
//   5. 返回退出码 + 输出

// 特殊环境变量:
//   HARNESS_QUIET — 静默模式标志
```

### 5.4 AgentTool — 子 Agent 调用

```typescript
// src/tools/AgentTool/AgentTool.tsx

const baseInputSchema = lazySchema(() => z.object({
  description: z.string()
    .describe('A short (3-5 word) description of the task'),
  prompt: z.string()
    .describe('The task for the agent to perform'),
  subagent_type: z.string().optional()
    .describe('The type of specialized agent'),
  model: z.enum(['sonnet', 'opus', 'haiku']).optional()
    .describe('Optional model override'),
  run_in_background: z.boolean().optional()
    .describe('Set to true to run in background'),
}))

// call() 方法:
//   1. fork 子进程
//   2. 创建独立 QueryEngine
//   3. 在独立 worktree 中运行
//   4. 通过 SendMessage 通信
//   5. 返回子 Agent 的输出
```

### 5.5 WebSearchTool — 网页搜索

```typescript
// src/tools/WebSearchTool/WebSearchTool.ts

const inputSchema = lazySchema(() =>
  z.strictObject({
    query: z.string().min(2)
      .describe('The search query to use'),
    allowed_domains: z.array(z.string()).optional()
      .describe('Only include results from these domains'),
    blocked_domains: z.array(z.string()).optional()
      .describe('Never include results from these domains'),
  })
)

// call() 方法:
//   1. 调用搜索 API
//   2. 报告进度: query_update → search_results_received
//   3. 格式化结果
//   4. 返回搜索结果列表

// mapToolResultToToolResultBlockParam():
//   { content: `Web search results for: "${query}"\n\n${results}\n\nREMINDER: cite sources` }
```

### 5.6 ToolSearchTool — 工具搜索

```typescript
// src/tools/ToolSearchTool/ToolSearchTool.ts

const inputSchema = lazySchema(() =>
  z.object({
    query: z.string()
      .describe('Query to find deferred tools. Use "select:<name>" for direct selection.'),
    max_results: z.number().optional().default(5),
  })
)

// 两种查询模式:
//   1. 精确选择: "select:ToolName" 或 "select:A,B,C"
//   2. 关键词搜索: 评分系统匹配

// 返回 tool_reference 块 → API 自动展开为完整工具定义
```

---

## 6. 工具结果格式与回填

### 6.1 API 格式

```typescript
// 工具结果必须符合 Anthropic API 的 ToolResultBlockParam 格式
type ToolResultBlockParam = {
  tool_use_id: string
  type: 'tool_result'
  content: string | ContentBlockParam[]
  is_error?: boolean  // 标记为错误结果
}
```

### 6.2 结果回填到消息列表

工具结果作为 **UserMessage**（包含 `tool_result` 内容块）添加到消息列表：

```typescript
// 回填后的消息结构
mutableMessages = [
  { role: 'user',      content: '帮我写个 hello.py' },
  { role: 'assistant', content: '好的...', tool_use: [{ name: 'FileWriteTool', ... }] },
  { role: 'user',      content: [{ type: 'tool_result', tool_use_id: '...', content: '文件已写入' }] },
  // ↑ 工具结果以 user 角色回填
  { role: 'assistant', content: '文件已创建完成！' },
]
```

### 6.3 大结果持久化

当工具结果超过 `tool.maxResultSizeChars` 时：

```
结果过大（如读取 100MB 日志文件）
    │
    ├─ 将完整结果持久化到磁盘文件
    │
    └─ 模型收到:
       {
         content: '结果过大，已保存到文件。预览: [前 1000 字符]...',
         file_path: '/path/to/saved/result.txt'
       }
```

### 6.4 newMessages 机制

工具可通过 `ToolResult.newMessages` 返回额外消息：

```typescript
type ToolResult<T> = {
  data: T                    // 主要输出
  newMessages?: Message[]    // 额外消息（如图片元数据）
}
```

示例：
- FileReadTool 读取 PDF 时返回 `document` 类型元数据消息
- FileReadTool 读取图片时返回图片尺寸元数据消息
- AgentTool 返回子 Agent 的附加消息

---

## 7. 工具进度系统

### 7.1 进度类型

```typescript
// 进度数据联合类型
type ToolProgressData =
  | BashProgress          // Bash 命令执行进度
  | WebSearchProgress     // 网页搜索进度
  | MCPProgress           // MCP 工具调用进度
  | AgentToolProgress     // Agent 任务进度
  | REPLToolProgress      // REPL 执行进度
  | SkillToolProgress     // 技能工具进度
  | TaskOutputProgress    // 任务输出进度
  | ShellProgress         // Shell 进度

type ToolProgress<P> = {
  toolUseID: string
  data: P
}
```

### 7.2 进度更新机制

```
tool.call(input, context, canUseTool, message, onProgress)
                                                    │
                                                    ▼
                                          onProgress({
                                            toolUseID: '...',
                                            data: { type: 'search_results_received', count: 5 }
                                          })
                                                    │
                                                    ▼
                                    createProgressMessage(progress)
                                                    │
                                                    ▼
                                    Stream<MessageUpdateLazy> 实时推送
                                                    │
                                                    ▼
                                    TUI 渲染: renderToolUseProgressMessage(progress)
```

### 7.3 WebSearchTool 进度示例

```typescript
// 查询更新进度
onProgress({
  toolUseID: `search-progress-${counter}`,
  data: { type: 'query_update', query: 'claude code architecture' },
})

// 搜索结果进度
onProgress({
  toolUseID: toolUseId,
  data: { type: 'search_results_received', resultCount: 5, query: '...' },
})
```

---

## 8. 工具搜索与延迟加载

### 8.1 为什么需要延迟加载？

```
问题: 30+ 工具的 JSON Schema 定义 ≈ 15,000 tokens
      每轮 API 调用都要带，浪费大量上下文空间

解决: 大部分工具在单次对话中不会被用到
      → 初始 prompt 只包含核心工具
      → 其他工具延迟加载，按需获取
```

### 8.2 延迟加载判断

```typescript
// 工具被延迟加载的条件（按优先级）:

1. alwaysLoad === true → 永不延迟
2. isMcp === true       → 始终延迟（MCP 工具是工作流特定的）
3. name === 'ToolSearchTool' → 永不延迟（搜索工具自身必须可用）
4. shouldDefer === true → 延迟
5. 其他               → 不延迟
```

### 8.3 ToolSearchTool 搜索机制

```
模型需要使用某个延迟工具
    │
    ├─ 精确选择: "select:WebBrowserTool"
    │   └─ 直接返回指定工具的 tool_reference
    │
    └─ 关键词搜索: "browser web page"
        ├─ 工具名精确匹配 → +10 分
        ├─ 工具名部分匹配 → +5 分
        ├─ searchHint 匹配 → +4 分
        ├─ 描述匹配 → +2 分
        └─ 按分数排序，返回前 N 个
    │
    ▼
返回 tool_reference 块
    │
    ▼
API 自动将 tool_reference 展开为完整的工具定义
    │
    ▼
模型在下一轮可以直接调用该工具
```

### 8.4 初始 Prompt 中的延迟工具提示

```
<available-deferred-tools>
WebBrowserTool, ScheduleCronTool, MonitorTool, ...
(Use ToolSearch to load any of these tools)
</available-deferred-tools>
```

模型看到工具名列表但没有参数 schema，需要先调用 ToolSearch 加载。

---

## 9. 工具注册表与池组装

### 9.1 getAllBaseTools() — 完整工具列表

```typescript
// src/tools.ts
export function getAllBaseTools(): Tools {
  return [
    // 核心工具（始终加载）
    AgentTool, TaskOutputTool, BashTool,
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    ExitPlanModeV2Tool, FileReadTool, FileEditTool, FileWriteTool,
    NotebookEditTool, WebFetchTool, TodoWriteTool, WebSearchTool,
    TaskStopTool, AskUserQuestionTool, SkillTool, EnterPlanModeTool,
    BriefTool, ListMcpResourcesTool, ReadMcpResourceTool,

    // Feature Gate 条件加载
    ...(feature('WEB_BROWSER_TOOL') ? [WebBrowserTool] : []),
    ...(feature('WORKFLOW_SCRIPTS') ? [WorkflowTool] : []),
    ...(feature('COORDINATOR_MODE') ? [coordinatorTools] : []),
    ...(feature('AGENT_TRIGGERS') ? [cronTools] : []),
    ...(isTodoV2Enabled() ? [TaskCreateTool, TaskGetTool, ...] : []),
    ...(isWorktreeModeEnabled() ? [EnterWorktreeTool, ExitWorktreeTool] : []),
    ...(isAgentSwarmsEnabled() ? [TeamCreateTool, TeamDeleteTool] : []),
    ...(isToolSearchEnabled() ? [ToolSearchTool] : []),
    ...(isPowerShellToolEnabled() ? [PowerShellTool] : []),
    // ... 更多条件工具
  ]
}
```

### 9.2 assembleToolPool() — 工具池组装

```typescript
// src/tools.ts
export function assembleToolPool(permissionContext, mcpTools): Tools {
  // 1. 获取内置工具（经过权限过滤和 isEnabled 检查）
  const builtInTools = getTools(permissionContext)

  // 2. 过滤 MCP 工具（移除被 deny 的）
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)

  // 3. 合并：内置在前（保证 prompt-cache 稳定性），MCP 在后
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

**为什么内置工具排序在前？**
> 服务器的 prompt cache 策略在最后一个内置工具之后放置全局缓存断点。如果 MCP 工具穿插在内置工具之间，每次 MCP 工具变化都会使下游所有缓存键失效。

### 9.3 Simple 模式

```typescript
// CLAUDE_CODE_SIMPLE=true 时，只暴露 3 个核心工具
if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) {
  return [BashTool, FileReadTool, FileEditTool]
}
```

### 9.4 Agent 工具过滤

```typescript
// ALL_AGENT_DISALLOWED_TOOLS — 所有 Agent 都不能使用的工具
// CUSTOM_AGENT_DISALLOWED_TOOLS — 自定义 Agent 额外不能使用的工具
// COORDINATOR_MODE_ALLOWED_TOOLS — 协调器模式允许的工具
```

---

## 10. 总结

### 10.1 工具调用机制全景图

```
┌─────────────────────────────────────────────────────────────┐
│                    工具调用机制全景                            │
│                                                             │
│  ┌─────────────┐                                           │
│  │ Tool 接口    │  40+ 字段，定义工具的完整行为              │
│  │ (Tool.ts)    │  包括: 执行、权限、UI、进度、元数据       │
│  └──────┬──────┘                                           │
│         │                                                   │
│  ┌──────▼──────┐                                           │
│  │ 工具注册表   │  getAllBaseTools() + Feature Gate          │
│  │ (tools.ts)  │  30+ 内置工具，条件加载                    │
│  └──────┬──────┘                                           │
│         │                                                   │
│  ┌──────▼──────┐                                           │
│  │ 工具池组装   │  assembleToolPool()                       │
│  │             │  内置工具 + MCP 工具统一管理                │
│  └──────┬──────┘                                           │
│         │                                                   │
│  ┌──────▼──────────────────────────────────────────┐       │
│  │ 工具调用循环                                      │       │
│  │                                                   │       │
│  │  LLM 输出 tool_use                                │       │
│  │       ↓                                           │       │
│  │  批量编排 (并发/串行)                              │       │
│  │       ↓                                           │       │
│  │  单工具执行:                                       │       │
│  │    Zod 验证 → Hook → 权限 → call() → Hook        │       │
│  │       ↓                                           │       │
│  │  结果回填 → 再次 API 调用                          │       │
│  └───────────────────────────────────────────────────┘       │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ 权限安全    │  │ 进度系统    │  │ 延迟加载    │         │
│  │ 三层规则    │  │ 实时推送    │  │ ToolSearch  │         │
│  │ ML 分类器   │  │ UI 渲染    │  │ 按需获取    │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

### 10.2 关键设计原则

| 原则 | 体现 |
|------|------|
| **安全优先** | 默认不并发(isConcurrencySafe=false)、默认写操作(isReadOnly=false)、三层权限规则 |
| **渐进增强** | Feature Gate 条件加载、延迟加载、Simple 模式 |
| **可观测性** | 进度系统、newMessages 机制、审计日志 |
| **可扩展性** | MCP 协议集成、自定义 Agent、插件工具 |
| **性能优化** | prompt-cache 稳定性排序、大结果持久化、工具搜索按需加载 |

---

## 附录：关键源码文件索引

| 文件 | 功能 | 行数 |
|------|------|------|
| `src/Tool.ts` | Tool 接口定义、类型系统 | ~700 |
| `src/tools.ts` | 工具注册表、工具池组装 | ~400 |
| `src/query.ts` | 查询循环、工具调用触发 | ~1400 |
| `src/services/tools/toolExecution.ts` | 单个工具执行完整流程 | ~1750 |
| `src/services/tools/toolOrchestration.ts` | 工具批量编排 | ~200 |
| `src/hooks/useCanUseTool.tsx` | 权限检查 Hook | ~200 |
| `src/utils/permissions/permissions.ts` | 权限判断核心逻辑 | ~1320 |
| `src/tools/ToolSearchTool/ToolSearchTool.ts` | 工具搜索与延迟加载 | ~470 |
| `src/tools/ToolSearchTool/prompt.ts` | 延迟加载判断逻辑 | ~110 |
| `src/tools/BashTool/BashTool.ts` | Bash 工具实现 | ~500 |
| `src/tools/FileReadTool/FileReadTool.ts` | 文件读取工具 | ~700 |
| `src/tools/FileEditTool/FileEditTool.ts` | 文件编辑工具 | ~600 |
| `src/tools/AgentTool/AgentTool.tsx` | Agent 工具 | ~400 |
| `src/tools/WebSearchTool/WebSearchTool.ts` | 网页搜索工具 | ~450 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
