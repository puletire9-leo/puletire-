---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_状态持久化机制]]
ingest_group: claude-code-架构分析
---

# Claude Code 状态持久化机制深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 目录

1. [核心问题](#1-核心问题)
2. [整体架构](#2-整体架构)
3. [Custom Store（状态容器）](#3-custom-store状态容器)
4. [AppState（应用状态）](#4-appstate应用状态)
5. [会话持久化（Session）](#5-会话持久化session)
6. [配置持久化（Config & Settings）](#6-配置持久化config--settings)
7. [权限规则持久化](#7-权限规则持久化)
8. [历史记录持久化](#8-历史记录持久化)
9. [MCP 配置持久化](#9-mcp-配置持久化)
10. [会话恢复（Resume）](#10-会话恢复resume)
11. [会话清理](#11-会话清理)
12. [onChange 自动持久化](#12-onchange-自动持久化)
13. [总结](#13-总结)

---

## 1. 核心问题

Claude Code 需要在多个维度上持久化状态：

- **会话连续性**：用户关闭终端后重新打开，能恢复之前的对话
- **配置持久化**：用户设置（模型、权限、主题等）跨会话保持
- **权限记忆**：已批准的工具权限不需要重复确认
- **审计追踪**：完整的对话历史用于回溯和调试
- **多项目隔离**：不同项目的配置和会话互不干扰

核心挑战是：**如何在 CLI 这种"启动-执行-退出"的生命周期中，实现类似 GUI 应用的状态连续性**。

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                   AppState (内存)                             │
│  createStore() + React useSyncExternalStore                  │
│  onChangeAppState → 自动持久化钩子                            │
├─────────────────────────────────────────────────────────────┤
│              Bootstrap State (进程级全局)                      │
│  src/bootstrap/state.ts — 单例 STATE 对象                    │
│  sessionId, cwd, cost, model, telemetry 等                   │
├──────────┬──────────┬──────────┬────────────────────────────┤
│ Settings │ Config   │ Session  │ History                     │
│ (JSON)   │ (JSON)   │ (JSONL)  │ (JSONL)                     │
├──────────┼──────────┼──────────┼────────────────────────────┤
│~/.claude/│~/.claude │~/.claude/│~/.claude/                   │
│ settings │.json     │projects/ │history.jsonl                │
│.json     │          │<proj>/   │                             │
│.claude/  │          │<id>.jsonl│                             │
│settings  │          │          │                             │
│.local.   │          │          │                             │
│json      │          │          │                             │
└──────────┴──────────┴──────────┴────────────────────────────┘
```

**存储路径总览**：

| 存储类型 | 路径 | 格式 |
|---------|------|------|
| 全局配置 | `~/.claude.json` | JSON |
| 用户设置 | `~/.claude/settings.json` | JSON |
| 项目设置 | `<project>/.claude/settings.json` | JSON |
| 本地设置 | `<project>/.claude/settings.local.json` | JSON |
| 企业策略 | `managed-settings.json` + `managed-settings.d/*.json` | JSON |
| 会话转录 | `~/.claude/projects/<proj>/<sessionId>.jsonl` | JSONL |
| 命令历史 | `~/.claude/history.jsonl` | JSONL |
| MCP 项目配置 | `<project>/.mcp.json` | JSON |
| MCP 企业配置 | `<managed-path>/managed-mcp.json` | JSON |

---

## 3. Custom Store（状态容器）

### 3.1 核心实现

**源码**: `src/state/store.ts` 第 1-34 行

```typescript
type Listener = () => void
type OnChange<T> = (args: { newState: T; oldState: T }) => void

export type Store<T> = {
  getState: () => T
  setState: (updater: (prev: T) => T) => void
  subscribe: (listener: Listener) => () => void
}

export function createStore<T>(
  initialState: T,
  onChange?: OnChange<T>,
): Store<T> {
  let state = initialState
  const listeners = new Set<Listener>()

  return {
    getState: () => state,
    setState: (updater: (prev: T) => T) => {
      const prev = state
      const next = updater(prev)
      if (Object.is(next, prev)) return  // 引用相等则跳过
      state = next
      onChange?.({ newState: next, oldState: prev })
      for (const listener of listeners) listener()
    },
    subscribe: (listener: Listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)  // 返回取消订阅函数
    },
  }
}
```

**仅 34 行代码**，但设计精妙：

| API | 功能 | 设计要点 |
|-----|------|---------|
| `getState()` | 返回当前状态引用 | 无拷贝，直接返回 |
| `setState(updater)` | 函数式更新 | `(prev) => next`，避免竞态 |
| `subscribe(listener)` | 订阅变化 | 返回取消函数，`Set` 去重 |
| `onChange` | 变化回调 | 用于副作用（如持久化到磁盘） |

**短路优化**：`Object.is(next, prev)` 确保引用未变时跳过所有通知。

### 3.2 与 React 集成

**源码**: `src/state/AppState.tsx`

```typescript
// 创建 Store 实例
const [store] = useState(() => createStore(initialState, onChangeAppState))

// 按需订阅（useSyncExternalStore）
function useAppState<T>(selector: (state: AppState) => T): T {
  return React.useSyncExternalStore(
    store.subscribe,
    () => selector(store.getState()),
  )
}

// 稳定的 setState 引用（不触发重渲染）
function useSetAppState(): (updater: (prev: AppState) => AppState) => void {
  return store.setState
}
```

**关键设计**：
- `useSyncExternalStore` 确保 React 渲染与外部状态同步
- `selector` 参数实现按需订阅，只有选中的字段变化才触发重渲染
- `useSetAppState` 返回稳定引用，调用不触发重渲染

---

## 4. AppState（应用状态）

### 4.1 类型定义

**源码**: `src/state/AppStateStore.ts` 第 89-452 行

`AppState` 是一个巨大的联合类型，分为**不可变部分**和**可变部分**：

#### 不可变部分（`DeepImmutable`）

| 字段 | 类型 | 说明 |
|------|------|------|
| `settings` | `SettingsJson` | 合并后的用户设置 |
| `verbose` | `boolean` | 详细模式 |
| `mainLoopModel` | `ModelSetting` | 主循环模型 |
| `mainLoopModelForSession` | `ModelSetting` | 会话级模型覆盖 |
| `statusLineText` | `string \| undefined` | 状态栏文本 |
| `expandedView` | `'none' \| 'tasks' \| 'teammates'` | 展开视图 |
| `toolPermissionContext` | `ToolPermissionContext` | 权限上下文 |
| `agent` | `string \| undefined` | Agent 名称 |
| `kairosEnabled` | `boolean` | Assistant 模式 |
| `remoteSessionUrl` | `string \| undefined` | 远程会话 URL |
| `remoteConnectionStatus` | `'connecting' \| 'connected' \| ...` | 远程连接状态 |
| `replBridge*` | 多个字段 | Bridge 连接状态（共 12 个字段） |
| `showRemoteCallout` | `boolean` | 远程控制提示 |

#### 可变部分

| 字段 | 类型 | 说明 |
|------|------|------|
| `tasks` | `{ [taskId: string]: TaskState }` | 任务状态 |
| `agentNameRegistry` | `Map<string, AgentId>` | Agent 名称注册表 |
| `mcp` | `{ clients, tools, commands, resources, pluginReconnectKey }` | MCP 连接状态 |
| `plugins` | `{ enabled, disabled, commands, errors, installationStatus, needsRefresh }` | 插件状态 |
| `agentDefinitions` | `AgentDefinitionsResult` | Agent 定义 |
| `fileHistory` | `FileHistoryState` | 文件历史快照 |
| `attribution` | `AttributionState` | 归因状态 |
| `todos` | `{ [agentId: string]: TodoList }` | Todo 列表 |
| `notifications` | `{ current, queue }` | 通知队列 |
| `thinkingEnabled` | `boolean \| undefined` | 思考模式 |
| `promptSuggestion` | `{ text, promptId, shownAt, ... }` | 提示建议 |
| `speculation` | `SpeculationState` | 推测执行状态 |
| `fastMode` | `boolean` | 快速模式 |
| `effortValue` | `EffortValue` | 努力程度 |
| `computerUseMcpState` | 对象 | Computer Use MCP 状态 |
| `replContext` | VM 上下文 | REPL 工具 VM |
| `teamContext` | 对象 | 团队上下文 |
| `inbox` | `{ messages: [...] }` | 收件箱 |
| `ultraplan*` | 多个字段 | Ultraplan 状态 |
| `authVersion` | `number` | 认证版本 |

### 4.2 默认值初始化

**源码**: `src/state/AppStateStore.ts` 第 456-569 行

```typescript
export function getDefaultAppState(): AppState {
  return {
    settings: getInitialSettings(),
    verbose: false,
    mainLoopModel: undefined,
    mainLoopModelForSession: undefined,
    tasks: {},
    agentNameRegistry: new Map(),
    mcp: {
      clients: [],
      tools: [],
      commands: [],
      resources: [],
      pluginReconnectKey: undefined,
    },
    plugins: {
      enabled: [],
      disabled: [],
      commands: [],
      errors: [],
      installationStatus: {},
      needsRefresh: false,
    },
    todos: {},
    notifications: { current: undefined, queue: [] },
    thinkingEnabled: undefined,
    fastMode: false,
    effortValue: undefined,
    // ...
  }
}
```

---

## 5. 会话持久化（Session）

### 5.1 存储路径

**源码**: `src/utils/sessionStorage.ts` 第 198-205 行

```
~/.claude/projects/<sanitized-project-path>/<session-uuid>.jsonl
```

**路径规范化**（`sessionStoragePortable.ts` 第 311-319 行）：
```typescript
export function sanitizePath(name: string): string {
  const sanitized = name.replace(/[^a-zA-Z0-9]/g, '-')
  if (sanitized.length <= MAX_SANITIZED_LENGTH) {
    return sanitized
  }
  const hash = typeof Bun !== 'undefined' ? Bun.hash(name).toString(36) : simpleHash(name)
  return `${sanitized.slice(0, MAX_SANITIZED_LENGTH)}-${hash}`
}
```

### 5.2 目录结构

```
~/.claude/
├── projects/
│   ├── -Users-username-my-project/              # 主项目目录
│   │   ├── {sessionId}.jsonl                     # 主会话文件
│   │   ├── {sessionId}/
│   │   │   ├── subagents/                        # 子代理会话
│   │   │   │   └── workflows/
│   │   │   │       └── {runId}/
│   │   │   │           └── agent-{agentId}.jsonl
│   │   │   └── remote-agents/                   # 远程代理元数据
│   │   │       └── remote-agent-{taskId}.meta.json
│   │   └── tool-results/                        # 工具结果存储
│   └── -Users-username-another-project/
```

### 5.3 JSONL 格式

会话文件使用 **JSONL (JSON Lines)** 格式，每行一个 JSON 对象：

**核心消息类型**：
```typescript
type Transcript = (
  | UserMessage        // 用户消息
  | AssistantMessage   // AI 助手消息
  | AttachmentMessage  // 附件消息
  | SystemMessage      // 系统消息（包括 compact_boundary）
)[]
```

**元数据消息类型**：
| 类型 | 说明 |
|------|------|
| `custom-title` | 用户自定义标题 |
| `ai-title` | AI 生成的标题 |
| `last-prompt` | 最后的用户提示 |
| `tag` | 会话标签 |
| `agent-name` | 代理名称 |
| `agent-color` | 代理颜色 |
| `agent-setting` | 代理设置 |
| `mode` | coordinator/normal 模式 |
| `worktree-state` | 工作树状态 |
| `pr-link` | PR 链接 |
| `file-history-snapshot` | 文件历史快照 |
| `attribution-snapshot` | 归因快照 |
| `content-replacement` | 内容替换记录 |
| `marble-origami-commit` | 上下文折叠提交 |
| `marble-origami-snapshot` | 上下文折叠快照 |

**消息序列化示例**：
```json
{"type":"user","uuid":"...","parentUuid":null,"timestamp":"2026-04-22T...","message":{"content":"Hello","type":"string"},"sessionId":"...","cwd":"/path/to/project","version":"unknown"}
{"type":"assistant","uuid":"...","parentUuid":"...","timestamp":"...","message":{"content":[{"type":"text","text":"Hi there!"}],"type":"array"},"sessionId":"..."}
{"type":"custom-title","customTitle":"My Session","sessionId":"..."}
{"type":"system","subtype":"compact_boundary","uuid":"...","compactMetadata":{"preservedSegment":{...}}}
```

### 5.4 写入机制

**源码**: `src/utils/sessionStorage.ts` 第 606-686 行

```
消息产生
    │
    v
UUID 去重检查（messageSet.has(entry.uuid)）
    │
    ├─ 已存在 → 跳过
    │
    └─ 不存在 → enqueueWrite(filePath, entry)
                    │
                    v
              写入队列（per-file）
                    │
                    v
              scheduleDrain()（延迟 100ms/10ms）
                    │
                    v
              drainWriteQueue()
                    │
                    ├─ 批量拼接 JSONL 行
                    ├─ 超过 100MB 块 → 分批写入
                    └─ appendToFile(filePath, content)
```

**批量写入优化**：
```typescript
private async drainWriteQueue(): Promise<void> {
  for (const [filePath, queue] of this.writeQueues) {
    if (queue.length === 0) continue
    const batch = queue.splice(0)

    let content = ''
    const resolvers: Array<() => void> = []

    for (const { entry, resolve } of batch) {
      const line = jsonStringify(entry) + '\n'

      if (content.length + line.length >= this.MAX_CHUNK_BYTES) {  // 100MB
        await this.appendToFile(filePath, content)
        for (const r of resolvers) r()
        resolvers.length = 0
        content = ''
      }

      content += line
      resolvers.push(resolve)
    }

    if (content.length > 0) {
      await this.appendToFile(filePath, content)
      for (const r of resolvers) r()
    }
  }
}
```

**写入延迟**：
- 本地模式：100ms（`FLUSH_INTERVAL_MS`）
- CCR（Claude Code Remote）模式：10ms

### 5.5 元数据写入

**源码**: `src/utils/sessionStorage.ts` 第 721-839 行

```typescript
reAppendSessionMetadata(skipTitleRefresh = false): void {
  if (!this.sessionFile) return
  const sessionId = getSessionId() as UUID

  // 从尾部刷新 SDK 可变字段
  const tail = readFileTailSync(this.sessionFile)
  const tailLines = tail.split('\n')

  if (!skipTitleRefresh) {
    const titleLine = tailLines.findLast(l =>
      l.startsWith('{"type":"custom-title"'),
    )
    if (titleLine) {
      const tailTitle = extractLastJsonStringField(titleLine, 'customTitle')
      if (tailTitle !== undefined) {
        this.currentSessionTitle = tailTitle || undefined
      }
    }
  }

  // 重新追加所有元数据到文件末尾
  if (this.currentSessionLastPrompt) {
    appendEntryToFile(this.sessionFile, {
      type: 'last-prompt',
      lastPrompt: this.currentSessionLastPrompt,
      sessionId,
    })
  }
  if (this.currentSessionTitle) {
    appendEntryToFile(this.sessionFile, {
      type: 'custom-title',
      customTitle: this.currentSessionTitle,
      sessionId,
    })
  }
  // ... 其他元数据（tag、agentName、agentColor、mode、worktree、pr 等）
}
```

**退出时清理**（第 449-462 行）：
```typescript
registerCleanup(async () => {
  await project?.flush()
  project?.reAppendSessionMetadata()  // 确保元数据在文件尾部
})
```

### 5.6 Compact Boundary 持久化

**源码**: `src/services/compact/compact.ts` 第 349-367 行

```typescript
export function annotateBoundaryWithPreservedSegment(
  boundary: SystemCompactBoundaryMessage,
  anchorUuid: UUID,
  messagesToKeep: readonly Message[] | undefined,
): SystemCompactBoundaryMessage {
  const keep = messagesToKeep ?? []
  if (keep.length === 0) return boundary
  return {
    ...boundary,
    compactMetadata: {
      ...boundary.compactMetadata,
      preservedSegment: {
        headUuid: keep[0]!.uuid,
        anchorUuid,
        tailUuid: keep.at(-1)!.uuid,
      },
    },
  }
}
```

**保留段重链**（`sessionStorage.ts` 第 1839-1956 行）：

当恢复包含 compact boundary 的会话时，需要重新链接消息链：

```
压缩前:  ... → A → B → C → [compact_summary] → D → E → F
                                    ↑
                              preservedSegment: {head: D, anchor: C, tail: F}

重链后:  ... → [compact_summary] → D → E → F
                              ↑
                         C 的其他子节点重链到 F
```

---

## 6. 配置持久化（Config & Settings）

### 6.1 全局配置（GlobalConfig）

**源码**: `src/utils/config.ts`

**存储路径**: `~/.claude.json`

```typescript
// src/utils/env.ts 第 14 行
export const getGlobalClaudeFile = memoize((): string => {
  if (existsSync(join(getClaudeConfigHomeDir(), '.config.json'))) {
    return join(getClaudeConfigHomeDir(), '.config.json')
  }
  return join(process.env.CLAUDE_CONFIG_DIR || homedir(), `.claude${fileSuffixForOauthConfig()}.json`)
})
```

**GlobalConfig 类型**（第 183 行起）包含：
- `projects: Record<string, ProjectConfig>` — 每个项目配置
- `mcpServers: Record<string, McpServerConfig>` — 用户级 MCP 服务器
- `theme`, `verbose`, `autoUpdates`, `env`, `oauthAccount`
- `bypassPermissionsModeAccepted`, `hasCompletedOnboarding`
- `tipsHistory`, `companion`, `feedbackSurveyState`
- `todoFeatureEnabled`, `showExpandedTodos`, `showSpinnerTree`
- `fileCheckpointingEnabled`, `terminalProgressBarEnabled`
- 各种通知和 UI 状态追踪字段

**读写机制**：
- `getGlobalConfig()` — 带内存缓存 + 文件新鲜度监视器
- `saveGlobalConfig(updater)` — 使用文件锁 + 原子写入

**原子写入**：
```typescript
const tempPath = `${filePath}.tmp.${process.pid}.${Date.now()}`
const handle = await open(tempPath, 'w', existingMode ?? 0o644)
await handle.writeFile(jsonStringify(config, null, 2))
await handle.datasync()  // 刷新到磁盘
await rename(tempPath, filePath)  // 原子重命名
```

### 6.2 Settings 系统

**源码**: `src/utils/settings/settings.ts`

**设置源优先级**（从低到高）：

```
userSettings → projectSettings → localSettings → flagSettings → policySettings
```

| 源 | 路径 | 说明 |
|---|------|------|
| `userSettings` | `~/.claude/settings.json` | 用户全局设置 |
| `projectSettings` | `<project>/.claude/settings.json` | 项目设置（可提交 VCS） |
| `localSettings` | `<project>/.claude/settings.local.json` | 项目本地（gitignored） |
| `policySettings` | `managed-settings.json` + `managed-settings.d/*.json` | 企业策略 |
| `flagSettings` | `--settings` CLI 参数 | 运行时覆盖 |

**读写机制**：
- `getInitialSettings()` — 合并所有源的设置，带会话级缓存
- `updateSettingsForSource(source, settings)` — 更新指定源的设置
- 使用 `lodash.mergeWith` 深度合并，数组字段进行去重拼接
- `parseSettingsFile(path)` — 解析并验证单个设置文件

### 6.3 ProjectConfig

**源码**: `src/utils/config.ts` 第 76 行

```typescript
type ProjectConfig = {
  allowedTools: string[]              // 允许的工具列表
  mcpServers?: Record<string, McpServerConfig>  // 项目级 MCP 服务器
  hasTrustDialogAccepted?: boolean    // 信任对话框
  enabledMcpjsonServers?: string[]    // MCP 服务器审批（启用）
  disabledMcpjsonServers?: string[]   // MCP 服务器审批（禁用）
  activeWorktreeSession?: ...         // Worktree 会话管理
  remoteControlSpawnMode?: ...        // 远程控制生成模式
}
```

通过 `getCurrentProjectConfig()` 和 `saveCurrentProjectConfig()` 读写。

---

## 7. 权限规则持久化

**源码**: `src/utils/settings/types.ts` 第 42-85 行

```typescript
export const PermissionsSchema = lazySchema(() =>
  z.object({
    allow: z.array(PermissionRuleSchema()).optional(),   // 允许规则
    deny: z.array(PermissionRuleSchema()).optional(),     // 拒绝规则
    ask: z.array(PermissionRuleSchema()).optional(),      // 总是询问规则
    defaultMode: z.enum(PERMISSION_MODES).optional(),     // 默认权限模式
    disableBypassPermissionsMode: z.enum(['disable']).optional(),
    disableAutoMode: z.enum(['disable']).optional(),
    additionalDirectories: z.array(z.string()).optional(),
  }).passthrough(),
)
```

**持久化路径**：权限规则可以保存在任何设置源中：

| 路径 | 作用域 |
|------|--------|
| `~/.claude/settings.json` | 用户级（所有项目） |
| `<project>/.claude/settings.json` | 项目级（可提交到 VCS，团队共享） |
| `<project>/.claude/settings.local.json` | 项目本地级（gitignored） |
| `managed-settings.json` | 企业策略级（强制执行） |

**allowedTools 旧机制**：存储在 `ProjectConfig.allowedTools` 中，通过 `saveCurrentProjectConfig()` 保存。

---

## 8. 历史记录持久化

**源码**: `src/history.ts`

**存储路径**: `~/.claude/history.jsonl`

### 8.1 数据结构

```typescript
type LogEntry = {
  display: string                                          // 显示文本
  pastedContents: Record<number, StoredPastedContent>     // 粘贴内容
  timestamp: number                                        // 时间戳
  project: string                                          // 项目路径
  sessionId?: string                                       // 会话 ID
}
```

### 8.2 写入机制

```
用户输入命令
    │
    v
addToHistory(command)
    │
    ├─ 小文本（≤1024 字符）→ 内联存储
    │
    └─ 大文本（>1024 字符）→ 哈希引用存储到外部 paste store
         │
         v
    添加到 pending 缓冲区
         │
         v
    flushPromptHistory()（异步批量写入）
         │
         ├─ 文件锁保证并发安全
         └─ 追加写入 ~/.claude/history.jsonl
```

### 8.3 读取机制

- `getHistory()` — 获取当前项目历史，当前会话优先
- `getTimestampedHistory()` — 带时间去重的 ctrl+r 搜索数据
- `makeHistoryReader()` — 底层异步生成器，从 pending + 磁盘逆序读取
- **最大 100 条**（`MAX_HISTORY_ITEMS`）

### 8.4 撤销机制

```typescript
removeLastFromHistory()
// 快速路径：从 pending 缓冲区弹出
// 慢速路径：通过时间戳跳过集过滤
```

---

## 9. MCP 配置持久化

### 9.1 配置作用域

| 作用域 | 路径 | 说明 |
|--------|------|------|
| `project` | `<cwd>/.mcp.json` | 项目级，可提交到 VCS |
| `user` | `~/.claude.json` 的 `mcpServers` 字段 | 用户级全局 |
| `local` | `~/.claude.json` 的 `projects.<path>.mcpServers` | 项目本地级 |
| `enterprise` | `<managed-path>/managed-mcp.json` | 企业级独占控制 |

### 9.2 写入机制

**项目级**（原子写入）：
```typescript
const tempPath = `${mcpJsonPath}.tmp.${process.pid}.${Date.now()}`
const handle = await open(tempPath, 'w', existingMode ?? 0o644)
await handle.writeFile(jsonStringify(config, null, 2))
await handle.datasync()  // 刷新到磁盘
await rename(tempPath, mcpJsonPath)  // 原子重命名
```

**用户级**：`saveGlobalConfig(current => ({ ...current, mcpServers: { ... } }))`

**本地级**：`saveCurrentProjectConfig(current => ({ ...current, mcpServers: { ... } }))`

### 9.3 启用/禁用状态

MCP 服务器的启用/禁用状态保存在 `ProjectConfig` 中：
- `disabledMcpServers: string[]` — 禁用的服务器列表
- `enabledMcpServers: string[]` — 启用的内置服务器列表

通过 `setMcpServerEnabled(name, enabled)` 修改，调用 `saveCurrentProjectConfig()` 持久化。

### 9.4 合并优先级

```
plugin < user < project < local
```

企业级 MCP 配置存在时具有独占控制权，屏蔽所有其他源。

---

## 10. 会话恢复（Resume）

### 10.1 恢复流程

**源码**: `src/utils/sessionRestore.ts` 第 409-551 行

```
用户选择恢复会话
        │
        v
processResumedConversation()
        │
        ├─ 1. 加载会话文件（loadTranscriptFile）
        │     ├─ 解析 JSONL 文件
        │     ├─ 提取消息、摘要、元数据
        │     └─ 对大文件（>5MB）使用预压缩跳过
        │
        ├─ 2. 恢复会话元数据（restoreSessionMetadata）
        │     ├─ 标题、标签
        │     ├─ Agent 名称/颜色/设置
        │     ├─ coordinator/normal 模式
        │     └─ Worktree 状态
        │
        ├─ 3. 恢复 Worktree（restoreWorktreeForResume）
        │     └─ 切换到会话退出时的工作目录
        │
        ├─ 4. 采用恢复的会话文件（adoptResumedSessionFile）
        │     └─ 重置文件指针，重新追加元数据
        │
        ├─ 5. 恢复 Agent（restoreAgentFromSession）
        │     ├─ 自定义 Agent 设置
        │     └─ 模型覆盖
        │
        └─ 6. 恢复状态（restoreSessionStateFromLog）
              ├─ 文件历史状态
              ├─ 归因状态
              ├─ 上下文折叠
              └─ TodoWrite 状态
```

### 10.2 预压缩跳过优化

**源码**: `src/utils/sessionStorage.ts` 第 3536-3555 行

```typescript
if (!isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_PRECOMPACT_SKIP)) {
  const { size } = await stat(filePath)
  if (size > SKIP_PRECOMPACT_THRESHOLD) {  // 5MB
    const scan = await readTranscriptForLoad(filePath, size)
    buf = scan.postBoundaryBuf
    hasPreservedSegment = scan.hasPreservedSegment
    if (scan.boundaryStartOffset > 0) {
      metadataLines = await scanPreBoundaryMetadata(
        filePath,
        scan.boundaryStartOffset,
      )
    }
  }
}
```

对于大于 5MB 的文件，直接跳过压缩边界前的内容，只读取边界后的消息和元数据。

### 10.3 转录加载返回值

**源码**: `src/utils/sessionStorage.ts` 第 3472-3704 行

```typescript
export async function loadTranscriptFile(filePath: string): Promise<{
  messages: Map<UUID, TranscriptMessage>      // 消息映射
  summaries: Map<UUID, string>                 // 摘要映射
  customTitles: Map<UUID, string>              // 自定义标题
  tags: Map<UUID, string>                      // 标签
  agentNames: Map<UUID, string>                // Agent 名称
  agentColors: Map<UUID, string>               // Agent 颜色
  agentSettings: Map<UUID, string>             // Agent 设置
  prNumbers: Map<UUID, number>                 // PR 编号
  prUrls: Map<UUID, string>                    // PR URL
  prRepositories: Map<UUID, string>            // PR 仓库
  modes: Map<UUID, string>                     // 模式
  worktreeStates: Map<UUID, PersistedWorktreeSession | null>  // Worktree
  fileHistorySnapshots: Map<UUID, FileHistorySnapshotMessage>  // 文件历史
  attributionSnapshots: Map<UUID, AttributionSnapshotMessage>  // 归因
  contentReplacements: Map<UUID, ContentReplacementRecord[]>  // 内容替换
  agentContentReplacements: Map<AgentId, ContentReplacementRecord[]>
  contextCollapseCommits: ContextCollapseCommitEntry[]         // 上下文折叠
  contextCollapseSnapshot: ContextCollapseSnapshotEntry | undefined
  leafUuids: Set<UUID>                       // 叶子节点 UUID
}>
```

---

## 11. 会话清理

### 11.1 清理配置

**源码**: `src/utils/cleanup.ts` 第 23-31 行

```typescript
const DEFAULT_CLEANUP_PERIOD_DAYS = 30

function getCutoffDate(): Date {
  const settings = getSettings_DEPRECATED() || {}
  const cleanupPeriodDays =
    settings.cleanupPeriodDays ?? DEFAULT_CLEANUP_PERIOD_DAYS
  const cleanupPeriodMs = cleanupPeriodDays * 24 * 60 * 60 * 1000
  return new Date(Date.now() - cleanupPeriodMs)
}
```

### 11.2 清理流程

```
cleanupOldSessionFiles()
        │
        v
遍历 ~/.claude/projects/ 下所有项目目录
        │
        v
对每个项目目录
        │
        ├─ 清理 .jsonl 文件（超过 30 天）
        ├─ 清理 .cast 文件（超过 30 天）
        ├─ 清理会话子目录中的 tool-results
        └─ 清空后删除空目录
```

### 11.3 会话列表

**源码**: `src/utils/listSessionsImpl.ts`

**轻量级会话信息**：
```typescript
type SessionInfo = {
  sessionId: string
  summary: string
  lastModified: number
  fileSize?: number
  customTitle?: string
  firstPrompt?: string
  gitBranch?: string
  cwd?: string
  tag?: string
  createdAt?: number
}
```

**高效读取策略**：

```
1. 候选发现 — 仅使用 stat 系统调用（不读取内容）
        │
        v
2. 排序过滤 — 按 mtime 降序排序
        │
        v
3. 轻量读取 — 只读取文件头尾 64KB
        │
        v
4. 解析元数据 — 从头尾提取标题、摘要、标签等
```

**跳过 sidechain 会话**：
```typescript
const firstLine = firstNewline >= 0 ? head.slice(0, firstNewline) : head
if (
  firstLine.includes('"isSidechain":true') ||
  firstLine.includes('"isSidechain": true')
) {
  return null  // 跳过子代理会话
}
```

---

## 12. onChange 自动持久化

### 12.1 onChangeAppState

**源码**: `src/state/onChangeAppState.ts` 第 43-171 行

当 AppState 变化时自动持久化到磁盘：

```typescript
export function onChangeAppState({ newState, oldState }) {
  // 权限模式变化 → 通知 CCR/SDK
  if (prevMode !== newMode) {
    notifySessionMetadataChanged(...)
    notifyPermissionModeChanged(...)
  }

  // 模型变化 → 保存到 userSettings
  if (newState.mainLoopModel !== oldState.mainLoopModel) {
    updateSettingsForSource('userSettings', { model: ... })
  }

  // 展开视图变化 → 保存到 GlobalConfig
  if (newState.expandedView !== oldState.expandedView) {
    saveGlobalConfig(current => ({
      ...current,
      showExpandedTodos,
      showSpinnerTree,
    }))
  }

  // verbose 变化 → 保存到 GlobalConfig
  if (newState.verbose !== oldState.verbose) {
    saveGlobalConfig(current => ({ ...current, verbose: newState.verbose }))
  }

  // 设置变化 → 清除认证缓存
  if (newState.settings !== oldState.settings) {
    clearAuthCache()
  }
}
```

### 12.2 持久化触发链

```
AppState.setState(updater)
        │
        v
Object.is(next, prev) 检查
        │
        ├─ 相等 → 跳过
        │
        └─ 不等 → onChange?.({ newState, oldState })
                      │
                      v
                onChangeAppState()
                      │
                      ├─ 权限模式变化 → notifySessionMetadataChanged()
                      ├─ 模型变化 → updateSettingsForSource('userSettings')
                      ├─ 展开视图变化 → saveGlobalConfig()
                      ├─ verbose 变化 → saveGlobalConfig()
                      └─ 设置变化 → clearAuthCache()
```

---

## 13. 总结

### 13.1 持久化机制全景

```
┌─────────────────────────────────────────────────────────────────┐
│                    Claude Code 状态持久化                         │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ Custom Store │  │  AppState    │  │  onChange 自动持久化  │   │
│  │ 34 行代码    │  │  100+ 字段   │  │  模型/视图/权限/设置  │   │
│  │ 闭包+Set    │  │ 不可变+可变   │  │ 变化即写入磁盘       │   │
│  └─────────────┘  └──────────────┘  └─────────────────────┘   │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ 会话持久化   │  │ 配置持久化    │  │ 历史记录持久化       │   │
│  │ JSONL 追加  │  │ 5 源合并     │  │ JSONL + 文件锁      │   │
│  │ 批量写入    │  │ 原子写入     │  │ 100 条上限          │   │
│  │ 预压缩跳过  │  │ 文件锁       │  │ 大文本哈希引用       │   │
│  └─────────────┘  └──────────────┘  └─────────────────────┘   │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ 权限持久化   │  │ MCP 持久化    │  │ 会话恢复            │   │
│  │ 4 层设置源  │  │ 4 层作用域   │  │ 6 步恢复流程        │   │
│  │ allow/deny  │  │ 原子写入     │  │ 预压缩跳过          │   │
│  │ 企业策略    │  │ 企业独占     │  │ 保留段重链          │   │
│  └─────────────┘  └──────────────┘  └─────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 13.2 关键设计决策

| 决策 | 原因 |
|------|------|
| 34 行 Store 实现 | 极简设计，无依赖，易于测试和推理 |
| 函数式 setState | `(prev) => next` 避免竞态条件 |
| JSONL 格式 | 追加写入，无需重写整个文件，支持流式解析 |
| 原子写入（temp+fsync+rename） | 防止写入过程中崩溃导致文件损坏 |
| 文件锁 | 防止多进程并发写入冲突 |
| 5 源设置合并 | 用户/项目/本地/策略/CLI 灵活覆盖 |
| 预压缩跳过（>5MB） | 大文件恢复时避免读取已压缩的旧内容 |
| 头尾 64KB 读取 | 会话列表只需元数据，无需读取完整文件 |
| 30 天自动清理 | 防止磁盘无限增长 |
| onChange 驱动持久化 | 状态变化自动触发写入，无需手动调用 |

### 13.3 与其他机制的关系

```
状态持久化 ←→ 上下文管理（机制一）
  └─ compact 结果写入 JSONL，恢复时跳过已压缩内容

状态持久化 ←→ 工具调用（机制二）
  └─ 工具结果存储在 tool-results/ 子目录

状态持久化 ←→ 权限安全（机制三）
  └─ 权限规则通过 Settings 系统持久化到 4 层配置源

状态持久化 ←→ 多智能体（机制四）
  └─ 子代理会话存储在 subagents/workflows/ 子目录

状态持久化 ←→ MCP 协议（机制七）
  └─ MCP 配置通过 4 层作用域持久化，启用/禁用状态保存在 ProjectConfig
```

### 13.4 数据流总结

```
┌─────────────────────────────────────────────────────────────────┐
│                        写入路径                                   │
│                                                                 │
│  用户操作 → AppState.setState() → onChangeAppState()             │
│                                      │                          │
│                    ┌─────────────────┼─────────────────┐        │
│                    v                 v                 v        │
│              saveGlobalConfig   updateSettings    recordTranscript│
│                    │                 │                 │        │
│                    v                 v                 v        │
│              ~/.claude.json    ~/.claude/        ~/.claude/     │
│                              settings.json     projects/        │
│                                                 <proj>/         │
│                                                 <id>.jsonl      │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                        读取路径                                   │
│                                                                 │
│  启动 → getInitialSettings() + getGlobalConfig()                │
│           + loadTranscriptFile() + getHistory()                  │
│                    │                                             │
│                    v                                             │
│              getDefaultAppState() → createStore()               │
│                    │                                             │
│                    v                                             │
│              processResumedConversation()（如果恢复会话）         │
│                    │                                             │
│                    v                                             │
│              AppState 就绪 → 主循环开始                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 附录：关键源码文件索引

| 文件 | 功能 |
|------|------|
| `src/state/store.ts` | Custom Store 实现（34 行） |
| `src/state/AppStateStore.ts` | AppState 类型定义（100+ 字段） |
| `src/state/AppState.tsx` | React 集成（useSyncExternalStore） |
| `src/state/onChangeAppState.ts` | onChange 自动持久化钩子 |
| `src/utils/sessionStorage.ts` | **核心**：会话写入/读取/元数据/compact |
| `src/utils/sessionStoragePortable.ts` | 跨平台路径规范化 |
| `src/utils/sessionRestore.ts` | **核心**：会话恢复流程 |
| `src/utils/config.ts` | GlobalConfig 读写（原子写入+文件锁） |
| `src/utils/settings/settings.ts` | Settings 5 源合并 |
| `src/utils/settings/types.ts` | Settings Schema 定义 |
| `src/utils/cleanup.ts` | 会话清理（30 天过期） |
| `src/utils/listSessionsImpl.ts` | 会话列表（头尾 64KB 读取） |
| `src/history.ts` | 命令历史（JSONL + 文件锁） |
| `src/services/mcp/config.ts` | MCP 配置持久化（4 层作用域） |
| `src/services/compact/compact.ts` | Compact Boundary 持久化 |
| `src/bootstrap/state.ts` | Bootstrap State（进程级全局） |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
