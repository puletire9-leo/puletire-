---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_多智能体机制]]
ingest_group: claude-code-架构分析
---

# Claude Code 多智能体机制深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析 — **重点中的重点**

---

## 目录

1. [多智能体全景](#1-多智能体全景)
2. [AgentTool 完整接口](#2-agenttool-完整接口)
3. [runAgent 执行引擎](#3-runagent-执行引擎)
4. [Fork 子代理机制](#4-fork-子代理机制)
5. [6 个内置 Agent](#5-6-个内置-agent)
6. [Coordinator 协调器模式](#6-coordinator-协调器模式)
7. [Swarm 团队协作系统](#7-swarm-团队协作系统)
8. [Agent 间通信协议](#8-agent-间通信协议)
9. [任务系统](#9-任务系统)
10. [Worktree 隔离](#10-worktree-隔离)
11. [权限差异：主 Agent vs 子 Agent](#11-权限差异主-agent-vs-子-agent)
12. [总结](#12-总结)

---

## 1. 多智能体全景

### 1.1 核心问题

单个 LLM 实例能力有限——上下文窗口有限、无法并行、容易丢失细节。多智能体机制将一个复杂任务分解为多个专业化子任务，由不同的 Agent 并行或串行执行。

### 1.2 四层架构

```
┌─────────────────────────────────────────────────────────────┐
│  第 4 层: Coordinator 协调器模式                             │
│  └─ 主 Agent 变为编排器，派遣 Worker 执行实际工作            │
│     工作流: Research → Synthesis → Implementation → Verify  │
├─────────────────────────────────────────────────────────────┤
│  第 3 层: Swarm 团队协作                                    │
│  └─ 多个持久化 Teammate 组成团队，通过邮箱系统通信          │
│     后端: In-Process / tmux / iTerm2                        │
├─────────────────────────────────────────────────────────────┤
│  第 2 层: AgentTool 子代理                                  │
│  └─ 通过 AgentTool 创建同步/异步子 Agent                    │
│     6 个内置 Agent + 自定义 Agent                           │
├─────────────────────────────────────────────────────────────┤
│  第 1 层: Fork 分叉                                        │
│  └─ 继承父级上下文，最大化 prompt cache 命中率              │
│     同进程上下文隔离，权限冒泡到父终端                       │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 渐进式复杂度

```
简单子 Agent（同步）
  └─ 共享父级 AbortController，结果直接返回
      │
      ▼
后台子 Agent（异步）
  └─ 独立 AbortController，通过 task-notification 通知
      │
      ▼
Fork 子代理
  └─ 继承上下文，prompt cache 共享，权限冒泡
      │
      ▼
Swarm Teammate
  └─ 持久化，邮箱通信，任务驱动协作
      │
      ▼
Coordinator 模式
  └─ 主 Agent 变编排器，Worker 并行执行
```

---

## 2. AgentTool 完整接口

### 2.1 输入 Schema

```typescript
// 基础 Schema
z.object({
  description: z.string()              // 任务简短描述（3-5 词）
  prompt: z.string()                    // 给 agent 的任务指令
  subagent_type: z.string().optional()  // 专用 agent 类型
  model: z.enum(['sonnet', 'opus', 'haiku']).optional()  // 模型覆盖
  run_in_background: z.boolean().optional()  // 后台运行
})

// 完整 Schema（多 Agent 扩展）
z.object({
  name: z.string().optional()           // Agent 名称（SendMessage 路由用）
  team_name: z.string().optional()      // 团队名称
  mode: permissionModeSchema().optional() // 权限模式覆盖
  isolation: z.enum(['worktree']).optional()  // 隔离模式
  cwd: z.string().optional()            // 工作目录覆盖
})
```

### 2.2 输出 Schema

```typescript
// 同步输出
{ status: 'completed', prompt: string, ...agentToolResult }

// 异步输出
{ status: 'async_launched', agentId, description, prompt, outputFile, canReadOutputFile }

// Teammate 生成输出
{ status: 'teammate_spawned', prompt, teammate_id, agent_id, agent_type, model, name, color, ... }

// 远程启动输出
{ status: 'remote_launched', taskId, sessionUrl, description, prompt, outputFile }
```

### 2.3 Agent 定义结构

```typescript
type BaseAgentDefinition = {
  agentType: string              // Agent 类型标识
  whenToUse: string              // 使用场景描述
  tools?: string[]               // 允许的工具（['*'] = 全部）
  disallowedTools?: string[]     // 禁止的工具
  skills?: string[]              // 预加载 Skill
  mcpServers?: AgentMcpServerSpec[]  // MCP 服务器
  hooks?: HooksSettings          // 会话级 Hook
  color?: AgentColorName         // UI 颜色
  model?: string                 // 模型（'inherit' = 继承父级）
  effort?: EffortValue           // 努力程度
  permissionMode?: PermissionMode // 权限模式
  maxTurns?: number              // 最大轮次
  background?: boolean           // 始终后台运行
  initialPrompt?: string         // 初始提示
  memory?: AgentMemoryScope      // 持久记忆范围
  isolation?: 'worktree' | 'remote'  // 隔离模式
  omitClaudeMd?: boolean         // 省略 CLAUDE.md（节省 token）
  omitGitStatus?: boolean        // 省略 gitStatus（节省 token）
  getSystemPrompt?: (ctx) => Promise<string>  // 系统提示词
}
```

### 2.4 Agent 来源优先级

```
1. built-in     → 内置 Agent（最高优先级）
2. plugin       → 插件 Agent
3. userSettings → 用户设置（~/.claude/agents/*.md）
4. projectSettings → 项目设置（.claude/agents/*.md）
5. flagSettings → 命令行标志
6. policySettings → 策略设置
```

---

## 3. runAgent 执行引擎

### 3.1 完整执行流程

```
runAgent(config) — AsyncGenerator<Message>
    │
    ├─ 阶段一: 初始化
    │   ├─ 1. 获取 AppState 和权限模式
    │   ├─ 2. 解析模型（getAgentModel）
    │   ├─ 3. 生成 AgentId
    │   ├─ 4. 注册 Perfetto 追踪
    │   ├─ 5. 处理 fork 上下文消息
    │   ├─ 6. 构建初始消息
    │   └─ 7. 创建文件状态缓存（克隆或新建）
    │
    ├─ 阶段二: 上下文优化
    │   ├─ 8. 获取 userContext 和 systemContext
    │   ├─ 9. CLAUDE.md 瘦身（omitClaudeMd: true 时移除）
    │   └─ 10. gitStatus 瘦身（omitGitStatus: true 时移除）
    │
    ├─ 阶段三: 权限处理
    │   ├─ 11. 覆盖权限模式（agent 定义 > 父级）
    │   ├─ 12. 设置 shouldAvoidPermissionPrompts
    │   ├─ 13. 设置 awaitAutomatedChecksBeforeDialog
    │   └─ 14. 工具权限范围限定
    │
    ├─ 阶段四: 工具解析
    │   └─ 15. 解析工具池（resolveAgentTools）
    │
    ├─ 阶段五: 系统提示词
    │   ├─ 16. 调用 getAgentSystemPrompt
    │   └─ 17. enhanceSystemPromptWithEnvDetails 增强
    │
    ├─ 阶段六: AbortController
    │   ├─ 异步 agent → 独立 AbortController
    │   └─ 同步 agent → 共享父级
    │
    ├─ 阶段七: Hooks
    │   ├─ 18. 执行 SubagentStart hooks
    │   └─ 19. 注册 frontmatter hooks（作用域限定）
    │
    ├─ 阶段八: Skills 预加载
    │   └─ 20. 并发加载所有有效 skill
    │
    ├─ 阶段九: MCP 服务器
    │   └─ 21. 初始化 agent 专用 MCP 服务器
    │
    ├─ 阶段十: 创建子 Agent 上下文
    │   └─ 22. createSubagentContext（隔离 messages/agentId/readFileState）
    │
    ├─ 阶段十一: 记录和元数据
    │   ├─ 23. 记录 sidechain transcript
    │   └─ 24. 写入 agent 元数据
    │
    ├─ 阶段十二: 主查询循环
    │   ├─ 25. 调用 query()（传入消息、系统提示词、工具等）
    │   ├─ 26. 处理流事件（message_start、attachment、compact_boundary）
    │   └─ 27. 检查 abort
    │
    └─ 阶段十三: 清理（finally 块）
        ├─ 28. 清理 MCP 服务器
        ├─ 29. 清理 session hooks
        ├─ 30. 释放文件状态缓存
        ├─ 31. 释放 transcript 映射
        ├─ 32. 释放 todos
        ├─ 33. 杀死后台 bash 任务
        └─ 34. 清理 MonitorMcp 任务
```

### 3.2 上下文优化（Token 节省）

```
omitClaudeMd: true（Explore/Plan Agent）
  └─ 移除 CLAUDE.md 内容 → 节省 ~5-15 Gtok/week

omitGitStatus: true（Explore/Plan Agent）
  └─ 移除过时的 gitStatus → 节省 ~1-3 Gtok/week

model: 'haiku'（Explore Agent 外部版）
  └─ 使用更便宜的模型 → 降低成本
```

---

## 4. Fork 子代理机制

### 4.1 核心概念

Fork 子代理**继承父级的完整对话上下文**，通过 prompt cache 共享实现高效并行。

### 4.2 Fork Agent 定义

```typescript
export const FORK_AGENT = {
  agentType: 'fork',
  tools: ['*'],               // 继承所有工具
  maxTurns: 200,
  model: 'inherit',           // 继承父级模型
  permissionMode: 'bubble',   // 权限冒泡到父终端
  source: 'built-in',
  getSystemPrompt: () => '',  // 不使用自己的系统提示词
}
```

### 4.3 Prompt Cache 共享原理

```
父级对话历史:
  [user] "帮我重构认证模块"
  [assistant] "好的..." + tool_use: [Read(file1), Read(file2), Grep(pattern)]
  [user] (工具结果...)

Fork 子代理 A 的 API 请求:
  [user] "帮我重构认证模块"
  [assistant] "好的..." + tool_use: [Read(file1), Read(file2), Grep(pattern)]
  [user] (占位符结果...) + "请分析 file1 中的认证逻辑"

Fork 子代理 B 的 API 请求:
  [user] "帮我重构认证模块"
  [assistant] "好的..." + tool_use: [Read(file1), Read(file2), Grep(pattern)]
  [user] (占位符结果...) + "请分析 file2 中的密码加密"
                    ↑
                    字节级相同的前缀 → prompt cache 命中
                    只有最后的 directive 不同
```

### 4.4 进程隔离机制

Fork 是**同进程内的上下文隔离**（不是真正的进程隔离）：

| 维度 | 隔离方式 |
|------|---------|
| AbortController | 异步 agent 独立，同步 agent 共享父级 |
| 文件状态缓存 | `cloneFileStateCache()` 克隆 |
| ToolUseContext | `createSubagentContext()` 创建新实例 |
| 消息上下文 | 独立的 mutableMessages |
| AppState | 异步通过 `setAppStateForTasks` 写入根 store |
| 权限 | bubble 模式冒泡到父终端 |

### 4.5 递归 Fork 防护

```typescript
// 双重检查防止递归 fork
export function isInForkChild(messages) {
  return messages.some(m => m.content?.includes('<fork-boilerplate>'))
}
// querySource 检查（抗 autocompact）+ 消息扫描回退
```

### 4.6 与 Coordinator 互斥

```typescript
export function isForkSubagentEnabled(): boolean {
  if (feature('FORK_SUBAGENT')) {
    if (isCoordinatorMode()) return false  // 互斥
    if (getIsNonInteractiveSession()) return false
    return true
  }
  return false
}
```

---

## 5. 6 个内置 Agent

### 5.1 General Purpose Agent

| 属性 | 值 |
|------|-----|
| agentType | `general-purpose` |
| whenToUse | 通用 agent，研究复杂问题、搜索代码、执行多步任务 |
| tools | `['*']`（全部工具） |
| model | 未指定（使用默认子 agent 模型） |
| 系统提示词 | "You are an agent for Claude Code... Given the user's message, you should use the tools available to complete the task." |

### 5.2 Explore Agent — 只读代码搜索

| 属性 | 值 |
|------|-----|
| agentType | `Explore` |
| whenToUse | 快速代码库搜索专用 |
| disallowedTools | `AgentTool, ExitPlanModeTool, FileEditTool, FileWriteTool, NotebookEditTool` |
| model | ant: `inherit`，外部: `haiku` |
| omitClaudeMd | `true`（节省 token） |
| omitGitStatus | `true` |
| 系统提示词 | 严格的只读模式，禁止任何文件修改 |

### 5.3 Plan Agent — 软件架构规划

| 属性 | 值 |
|------|-----|
| agentType | `Plan` |
| whenToUse | 软件架构和规划专家 |
| disallowedTools | 同 Explore（只读） |
| model | `inherit` |
| omitClaudeMd | `true` |
| 系统提示词 | 只读规划任务，输出必须以 "Critical Files for Implementation" 结尾 |

### 5.4 Verification Agent — 对抗性验证

| 属性 | 值 |
|------|-----|
| agentType | `verification` |
| whenToUse | 验证实现工作是否正确 |
| color | `red` |
| background | `true`（强制后台运行） |
| disallowedTools | `AgentTool, ExitPlanModeTool, FileEditTool, FileWriteTool, NotebookEditTool` |
| criticalSystemReminder | "CRITICAL: This is a VERIFICATION-ONLY task..." |
| 系统提示词 | 对抗性验证专家，必须运行命令验证，不能只读代码。输出必须以 `VERDICT: PASS/FAIL/PARTIAL` 结尾 |

### 5.5 Claude Code Guide Agent

| 属性 | 值 |
|------|-----|
| agentType | `claude-code-guide` |
| whenToUse | 帮助用户理解和使用 Claude Code |
| tools | `Glob, Grep, FileRead, WebFetch, WebSearch` |
| model | `haiku` |
| permissionMode | `dontAsk` |
| 系统提示词 | 动态生成，包含用户当前配置 |

### 5.6 Statusline Setup Agent

| 属性 | 值 |
|------|-----|
| agentType | `statusline-setup` |
| whenToUse | 配置状态栏设置 |
| tools | `['Read', 'Edit']` |
| model | `sonnet` |
| color | `orange` |
| 系统提示词 | 详细的 PS1 转换和 statusLine 配置指南 |

### 5.7 条件加载

```typescript
function getBuiltInAgents() {
  // 1. CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS + 非交互 → 空
  // 2. Coordinator 模式 → coordinator 专用 agents
  // 3. 始终加载: GeneralPurpose + StatuslineSetup
  // 4. BUILTIN_EXPLORE_PLAN_AGENTS → Explore + Plan
  // 5. 非 SDK 入口 → ClaudeCodeGuide
  // 6. VERIFICATION_AGENT + tengu_hive_evidence → Verification
}
```

---

## 6. Coordinator 协调器模式

### 6.1 启用条件

```typescript
// 两个条件同时满足:
// 1. Feature Flag: COORDINATOR_MODE
// 2. 环境变量: CLAUDE_CODE_COORDINATOR_MODE=1
```

### 6.2 核心概念

Coordinator 模式将 Claude Code 转变为**任务编排器**，不再直接执行工具操作，而是派遣 Worker Agent 执行实际工作。

### 6.3 Coordinator 的 4 个工具

| 工具 | 用途 |
|------|------|
| `Agent` | 派遣新的 Worker |
| `SendMessage` | 向已有 Worker 发送后续消息 |
| `TaskStop` | 停止正在运行的 Worker |
| `subscribe_pr_activity` | 订阅 GitHub PR 事件 |

### 6.4 四阶段工作流

```
┌─────────────────────────────────────────────────────────────┐
│  1. Research（研究）                                        │
│     执行者: Workers（并行）                                  │
│     目的: 调查代码库、查找文件、理解问题                     │
│                                                             │
│  2. Synthesis（综合）★ Coordinator 自己做                   │
│     执行者: Coordinator                                     │
│     目的: 阅读 Worker 发现、理解问题、制定实现规范           │
│     要求: 必须综合，不能懒惰委托                             │
│                                                             │
│  3. Implementation（实现）                                   │
│     执行者: Workers                                         │
│     目的: 按规范进行定向修改、提交                           │
│     要求: prompt 必须自包含（文件路径、行号、具体修改）      │
│                                                             │
│  4. Verification（验证）                                     │
│     执行者: Workers                                         │
│     目的: 测试修改是否有效                                   │
└─────────────────────────────────────────────────────────────┘
```

### 6.5 Worker 结果通知格式

```xml
<task-notification>
<task-id>{agentId}</task-id>
<status>completed|failed|killed</status>
<summary>{人类可读的状态摘要}</summary>
<result>{Agent 的最终文本响应}</result>
<usage>
  <total_tokens>N</total_tokens>
  <tool_uses>N</tool_uses>
  <duration_ms>N</duration_ms>
</usage>
</task-notification>
```

### 6.6 关键设计原则

- **并行是超能力**：独立任务应并发启动，不要串行化
- **必须综合**：Coordinator 最重要的工作是理解 Worker 的发现
- **Worker 看不到对话**：每个 prompt 必须自包含
- **Continue vs Spawn**：根据上下文重叠度决定继续还是新建

---

## 7. Swarm 团队协作系统

### 7.1 启用条件

```typescript
// Ant 内部: 始终启用
// 外部: 环境变量 + GrowthBook 开关
isAgentSwarmsEnabled()
```

### 7.2 三种执行后端

| 后端 | 说明 | 适用场景 |
|------|------|---------|
| `tmux` | tmux 面板管理 | 在 tmux 内运行 |
| `iterm2` | iTerm2 原生分屏 | macOS iTerm2 |
| `in-process` | 同进程 AsyncLocalStorage | 非 tmux 环境 |

**后端检测优先级**: tmux 内 → iTerm2 内 → tmux 可用 → in-process

### 7.3 团队文件结构

```
~/.claude/teams/{team-name}/
  config.json              # 团队配置
  inboxes/
    {agent-name}.json      # 每个 Agent 的邮箱
  permissions/
    pending/               # 待处理的权限请求
    resolved/              # 已解决的权限请求
```

### 7.4 TeamFile 数据结构

```typescript
type TeamFile = {
  name: string
  description?: string
  createdAt: number
  leadAgentId: string
  members: Array<{
    agentId: string       // 格式: "name@team"
    name: string
    agentType?: string
    model?: string
    prompt?: string
    color?: string
    joinedAt: number
    tmuxPaneId: string
    cwd: string
    worktreePath?: string
    sessionId?: string
    subscriptions: string[]
    backendType?: BackendType
    isActive?: boolean
    mode?: PermissionMode
  }>
}
```

### 7.5 In-Process Runner 核心循环

```
runInProcessTeammate():
  while (!aborted && !shouldExit):
    1. 检查是否需要 compaction
    2. 构建 promptMessages
    3. 运行 runAgent()
    4. 收集消息、更新进度
    5. 标记为 idle，发送 idle notification 到 leader
    6. 等待下一个 prompt 或 shutdown（轮询 mailbox，500ms 间隔）
       优先级: shutdown > leader 消息 > peer 消息 > 任务列表认领
```

### 7.6 Teammate 生成流程

```
AgentTool.call() 中 teamName && name 触发 spawnTeammate()
    │
    ├─ In-Process 路径:
    │   ├─ 创建 TeammateIdentity + TeammateContext + AbortController
    │   ├─ 注册 InProcessTeammateTaskState 到 AppState
    │   └─ startInProcessTeammate() 后台启动
    │
    └─ Tmux/iTerm2 路径:
        ├─ 构建 CLI 命令（继承权限、模型、插件）
        ├─ 在 tmux 窗格中启动新 Claude 进程
        └─ 通过环境变量传递 agent 身份
```

---

## 8. Agent 间通信协议

### 8.1 SendMessage 输入

```typescript
z.object({
  to: z.string(),          // 接收者: 名称 / "*" 广播 / "uds:<path>" / "bridge:<session>"
  summary: z.string().optional(),  // 5-10 词预览
  message: z.union([
    z.string(),            // 纯文本
    StructuredMessage()     // 结构化消息
  ])
})
```

### 8.2 路由优先级

```
1. UDS Socket (uds:<path>)     → Unix Domain Socket
2. Bridge (bridge:<session>)   → 跨机器（需用户审批）
3. 已注册子 Agent               → 直接投递或自动恢复
4. 广播 (to: "*")               → 遍历成员，逐个写入邮箱
5. 团队 mailbox                 → writeToMailbox()
```

### 8.3 结构化消息类型

| 类型 | 方向 | 用途 |
|------|------|------|
| `shutdown_request` | Leader → Teammate | 请求关闭 |
| `shutdown_response` | Teammate → Leader | 同意/拒绝 |
| `plan_approval_response` | Leader → Teammate | 审批计划 |
| `permission_request` | Worker → Leader | 请求权限 |
| `permission_response` | Leader → Worker | 权限决定 |
| `idle_notification` | Teammate → Leader | 空闲通知 |
| `team_permission_update` | Leader → All | 广播权限更新 |
| `mode_set_request` | Leader → Teammate | 设置模式 |

### 8.4 权限同步协议

```
Worker 需要权限:
    │
    ├─ 首选: leaderPermissionBridge
    │   └─ 在 Leader 的 UI 中显示 ToolUseConfirm 对话框（带 Worker 徽章）
    │
    └─ 回退: mailbox 权限请求
        ├─ Worker 发送 permission_request 到 Leader 邮箱
        ├─ Leader 处理 → 用户审批/拒绝
        ├─ Leader 发送 permission_response 到 Worker 邮箱
        └─ Worker 轮询邮箱（500ms）→ 获取结果
```

权限请求持久化到 `~/.claude/teams/{teamName}/permissions/`，使用文件锁保证原子性。

---

## 9. 任务系统

### 9.1 任务类型

```typescript
type TaskType =
  | 'local_bash'           // 本地 shell（前缀 'b'）
  | 'local_agent'          // 本地 agent（前缀 'a'）
  | 'remote_agent'         // 远程 agent（前缀 'r'）
  | 'in_process_teammate'  // 进程内队友（前缀 't'）
  | 'local_workflow'       // 本地工作流（前缀 'w'）
  | 'monitor_mcp'          // MCP 监控（前缀 'm'）
  | 'dream'                // Dream 任务（前缀 'd'）
```

### 9.2 任务状态

```typescript
type TaskStatus = 'pending' | 'running' | 'completed' | 'failed' | 'killed'
// 终态: completed | failed | killed
```

### 9.3 任务 ID 生成

```typescript
function generateTaskId(type: TaskType): string {
  const prefix = getTaskIdPrefix(type)  // 'b', 'a', 't', 'w', 'm', 'd'
  const bytes = randomBytes(8)
  return prefix + base36Encode(bytes)  // 36^8 ≈ 2.8 万亿组合
}
```

### 9.4 任务生命周期

```
创建: createTaskStateBase() → status = 'pending'
  │
注册: registerTask() → 写入 AppState
  │
运行: status → 'running'
  │
完成/失败/杀死: status → 终态, endTime, notified = true
  │
清理: evictTerminalTask() + evictTaskOutput()
```

### 9.5 任务存储

```
~/.claude/tasks/{taskListId}/
  └─ 每个任务一个 JSON 文件

支持: claimTask（认领）、updateTask（更新）、listTasks（列出）、deleteTask（删除）
In-process teammate 自动尝试认领未分配的任务
```

---

## 10. Worktree 隔离

### 10.1 创建流程

```
createAgentWorktree(slug)
    │
    ├─ 1. validateWorktreeSlug() — 防止路径遍历
    │
    ├─ 2. hook-based 创建（优先）
    │   └─ executeWorktreeCreateHook(slug)
    │
    └─ 3. Git worktree 创建
        ├─ 快速恢复: 已存在 → 直接返回
        ├─ 获取基础分支: origin/<defaultBranch>
        ├─ git worktree add -B <branch> <path> <base>
        └─ performPostCreationSetup():
            ├─ 复制 settings.local.json
            ├─ 配置 core.hooksPath
            ├─ 符号链接大目录（node_modules）
            ├─ 复制 .worktreeinclude 文件
            └─ 安装 commit attribution hook
```

### 10.2 清理机制

```
cleanupWorktreeIfNeeded():
  ├─ hook-based → 永久保留
  ├─ 有变更 → 保留（返回 worktreePath + worktreeBranch）
  └─ 无变更 → git worktree remove --force + git branch -D

cleanupStaleAgentWorktrees(cutoffDate):
  ├─ 只清理临时模式: agent-a<7hex>, wf_<runId>-<idx>, bridge-<id>
  ├─ 跳过当前会话的 worktree
  ├─ git status --porcelain -uno 无修改
  └─ git rev-list HEAD --not --remotes 无未推送提交
```

### 10.3 Slug 验证

```typescript
function validateWorktreeSlug(slug: string) {
  // 最大 64 字符
  // 每个 "/" 分隔的段必须匹配 /^[a-zA-Z0-9._-]+$/
  // 禁止 "." 和 ".." 段
}
```

---

## 11. 权限差异：主 Agent vs 子 Agent

### 11.1 工具访问权限

| 维度 | 主 Agent | 同步子 Agent | 异步子 Agent | Teammate |
|------|---------|-------------|-------------|----------|
| 工具池 | assembleToolPool(parent) | assembleToolPool(worker) | 同异步 | 继承父级 |
| AgentTool | 有 | 有（递归受限） | 有 | 有（不能嵌套） |
| 权限模式 | 用户配置 | agent 定义覆盖 | agent 定义覆盖 | default/plan |
| 权限提示 | 直接显示 | 共享父终端 | 自动拒绝（除非 bubble） | bridge/mailbox |

### 11.2 权限模式继承规则

```
agent 定义了 permissionMode:
  ├─ 父级是 bypassPermissions/acceptEdits/auto → 不覆盖（父级优先）
  └─ 其他 → 使用 agent 定义的 permissionMode

异步 agent:
  ├─ 默认 shouldAvoidPermissionPrompts = true（自动拒绝）
  ├─ bubble 模式 → 冒泡到父终端
  └─ canShowPermissionPrompts = true → 等待自动检查后显示

allowedTools:
  ├─ 替换 session 级别规则（防止父级审批泄漏）
  └─ 保留 CLI 参数权限（--allowedTools）
```

### 11.3 各 Agent 的权限限制

| Agent | 工具限制 | 权限模式 |
|-------|---------|---------|
| General Purpose | 全部工具 | 继承父级 |
| Explore | 禁止写操作 | 继承父级 |
| Plan | 禁止写操作 | 继承父级 |
| Verification | 禁止写操作（可在 /tmp 写临时脚本） | 继承父级 |
| Guide | Glob/Grep/Read/WebFetch/WebSearch | `dontAsk` |
| Fork | 全部工具 | `bubble`（冒泡到父终端） |

### 11.4 Teammate 特殊限制

```
1. Teammate 不能生成 teammate
   └─ isTeammate() && teamName && name → 抛出错误

2. In-process teammate 不能生成后台 agent
   └─ isInProcessTeammate() && teamName && run_in_background → 抛出错误

3. Teammate 强制注入团队工具
   └─ SendMessage, TeamCreate, TeamDelete, TaskCreate/Get/List/Update

4. Teammate 系统提示词追加
   └─ 必须使用 SendMessage 通信，纯文本输出对其他 teammate 不可见
```

### 11.5 上下文隔离对比

| 维度 | 同步子 Agent | 异步子 Agent | In-Process Teammate |
|------|-------------|-------------|-------------------|
| AbortController | 共享父级 | 独立 | 独立(lifecycle) + 每轮独立(work) |
| setAppState | 共享 | setAppStateForTasks 到根 | setAppStateForTasks |
| readFileState | 克隆 | 克隆 | 克隆 |
| 消息上下文 | 无 fork | 无 fork | 累积（带 compaction） |
| thinkingConfig | disabled | disabled | 继承父级 |

---

## 12. 总结

### 12.1 多智能体系统全景图

```
┌─────────────────────────────────────────────────────────────┐
│                    多智能体系统全景                            │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Coordinator 模式                                     │   │
│  │  4 个工具: Agent / SendMessage / TaskStop / PR       │   │
│  │  4 阶段: Research → Synthesis → Impl → Verify       │   │
│  │  核心: 并行派遣 + 综合分析                            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Swarm 团队协作                                       │   │
│  │  3 后端: In-Process / tmux / iTerm2                  │   │
│  │  通信: 文件邮箱 + 权限同步 + 结构化消息               │   │
│  │  任务: 共享任务列表 + 自动认领                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  AgentTool 子代理                                     │   │
│  │  6 内置: GeneralPurpose / Explore / Plan /           │   │
│  │         Verification / Guide / Statusline            │   │
│  │  自定义: ~/.claude/agents/*.md                       │   │
│  │  隔离: Worktree + AbortController + 文件缓存          │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Fork 分叉                                            │   │
│  │  继承上下文 + prompt cache 共享 + 权限冒泡            │   │
│  │  与 Coordinator 互斥                                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  任务系统                                             │   │
│  │  7 种类型: bash / agent / remote / teammate /        │   │
│  │           workflow / mcp / dream                     │   │
│  │  5 种状态: pending / running / completed / failed /   │   │
│  │           killed                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Worktree 隔离                                        │   │
│  │  创建: git worktree add + post-creation setup         │   │
│  │  清理: 无变更删除 / 有变更保留 / 过期清理              │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 12.2 五大设计原则

| 原则 | 体现 |
|------|------|
| **分层架构** | AgentTool → runAgent → query() → API，每层可复用组合 |
| **灵活隔离** | 同进程上下文隔离 → 文件系统隔离(worktree) → 进程隔离(tmux) |
| **Cache 优化** | Fork 子代理字节级相同前缀，最大化 prompt cache 命中 |
| **渐进复杂度** | 同步 → 异步 → Teammate → Coordinator |
| **权限冒泡** | 子 Agent 权限请求可冒泡到父终端，保持体验一致 |

---

## 附录：关键源码文件索引

| 文件 | 功能 |
|------|------|
| `src/tools/AgentTool/AgentTool.tsx` | AgentTool 主入口 |
| `src/tools/AgentTool/runAgent.ts` | Agent 运行器（完整执行流程） |
| `src/tools/AgentTool/forkSubagent.ts` | Fork 子代理（prompt cache 共享） |
| `src/tools/AgentTool/built-in/` | 6 个内置 Agent 定义 |
| `src/tools/AgentTool/loadAgentsDir.ts` | 自定义 Agent 加载 |
| `src/coordinator/coordinatorMode.ts` | Coordinator 模式 |
| `src/utils/swarm/` | Swarm 协作系统（10+ 文件） |
| `src/utils/swarm/backends/` | 3 种执行后端 |
| `src/utils/swarm/teammateMailbox.ts` | 邮箱通信系统 |
| `src/utils/swarm/permissionSync.ts` | 权限同步协议 |
| `src/tools/SendMessageTool/` | Agent 间消息通信 |
| `src/tools/TaskCreateTool/` | 任务创建 |
| `src/tools/TaskGetTool/` | 任务获取 |
| `src/tools/TaskUpdateTool/` | 任务更新 |
| `src/tools/TaskListTool/` | 任务列表 |
| `src/tools/TaskOutputTool/` | 任务输出 |
| `src/tools/TaskStopTool/` | 任务停止 |
| `src/Task.ts` | 任务类型和状态定义 |
| `src/utils/worktree.ts` | Worktree 管理 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
