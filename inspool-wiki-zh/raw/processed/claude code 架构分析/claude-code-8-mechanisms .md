---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_八大核心机制]]
ingest_group: claude-code-架构分析
---

# Claude Code 八大核心机制深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha)（Claude Code 泄露源码修复版）的源码级分析

---

## 目录

1. [全景总览](#1-全景总览)
2. [机制一：上下文管理](#2-机制一上下文管理)
3. [机制二：工具调用](#3-机制二工具调用)
4. [机制三：权限安全](#4-机制三权限安全)
5. [机制四：多智能体](#5-机制四多智能体)
6. [机制五：Feature Gate](#6-机制五feature-gate)
7. [机制六：Hints 侧信道](#7-机制六hints-侧信道)
8. [机制七：MCP 协议](#8-机制七mcp-协议)
9. [机制八：状态持久化](#9-机制八状态持久化)
10. [八大机制协同全景](#10-八大机制协同全景)

---

## 1. 全景总览

Claude Code 本质上是一个 **Harness（线束/控制框架）**——包裹在 Claude LLM 外围，赋予它行动能力、安全边界、持久记忆和协作能力。

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Code 八大机制                       │
│                                                             │
│  ① 上下文管理  ── "记忆" ── mutableMessages + 5级压缩       │
│  ② 工具调用    ── "双手" ── 30+ 工具 + 执行管线            │
│  ③ 权限安全    ── "边界" ── 三层规则 + Bash 5层安全         │
│  ④ 多智能体    ── "团队" ── 6内置Agent + Worktree隔离      │
│  ⑤ Feature Gate ── "开关" ── 编译时DCE + 远程配置           │
│  ⑥ Hints侧信道 ── "暗号" ── 模型不可见的通信通道           │
│  ⑦ MCP协议    ── "接口" ── 7种传输 + 外部工具集成           │
│  ⑧ 状态持久化  ── "存档" ── 会话保存 + 恢复 + 跨会话记忆   │
│                                                             │
│  共同目标: 把无状态的 LLM 变成完整的 AI Agent                │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 机制一：上下文管理

### 2.1 核心问题

LLM 是无状态纯函数 `f(context) → token`，没有任何内部记忆。"多轮对话"完全是 Harness 的功劳。

### 2.2 实现原理

```typescript
// src/QueryEngine.ts
export class QueryEngine {
  private mutableMessages: Message[]  // ← 全部"记忆"就是一个 JS 数组

  async *submitMessage(prompt) {
    // 1. 把新消息 push 到数组
    this.mutableMessages.push(newUserMessage)

    // 2. 把整个数组打包，调用 API
    const response = await callAPI({
      system: systemPrompt,
      messages: this.mutableMessages,  // 全量发送
      tools: toolDefinitions
    })

    // 3. 把响应也 push 到数组
    this.mutableMessages.push(assistantMessage)
  }
}
```

### 2.3 上下文窗口组成

```
┌──────────────────────────────────────────────────┐
│  Context Window (200K tokens)                     │
│  ┌────────────┐ ┌────────────┐ ┌──────────────┐ │
│  │ System     │ │ Tool Defs  │ │ Conversation │ │
│  │ Prompt     │ │ 30+ 工具   │ │ History       │ │
│  │ ≈8K tokens │ │ ≈15K tok   │ │ 0~170K+ tok  │ │
│  └────────────┘ └────────────┘ └──────────────┘ │
│  固定开销: ≈23K tokens (每轮必带)                 │
└──────────────────────────────────────────────────┘
```

### 2.4 五级压缩策略

```
Level 1: Snip Compact（历史裁剪）
  └─ 按标记裁剪历史段落，与 microcompact 不互斥

Level 2: Microcompact（微型压缩）
  ├─ Cached: 通过 API cache_edits 删除旧工具结果
  └─ Time-Based: 超过 60 分钟的旧结果替换为占位符

Level 3: Context Collapse（上下文折叠）
  └─ 实验性功能，折叠消息为紧凑表示

Level 4: Auto Compact（主动压缩）★ 最主要
  ├─ 触发阈值: contextWindow - 20K(reserved) - 13K(buffer)
  ├─ 优先: Session Memory Compact（写入 MEMORY.md）
  └─ 回退: 调用 LLM 生成 9 部分总结

Level 5: Reactive Compact（被动压缩）
  └─ API 返回 413 错误时紧急压缩重试
```

### 2.5 上下文组装管线

```typescript
// src/query.ts — 每轮查询的 7 步组装
messages = getMessagesAfterCompactBoundary(messages)  // 1. 取压缩边界后的消息
messages = applyToolResultBudget(messages)             // 2. 限制工具结果大小
messages = snipCompactIfNeeded(messages)               // 3. Snip 裁剪
messages = microCompact(messages)                      // 4. 微型压缩
messages = contextCollapse(messages)                   // 5. 上下文折叠
messages = prependUserContext(messages, userContext)    // 6. 注入用户上下文
systemPrompt = appendSystemContext(systemPrompt, ctx)   // 7. 追加系统上下文
```

### 2.6 关键源码

| 文件 | 功能 |
|------|------|
| `src/QueryEngine.ts` | `mutableMessages` 数组持有者 |
| `src/query.ts` | 查询循环，上下文组装主逻辑 |
| `src/services/compact/autoCompact.ts` | 主动式自动压缩 |
| `src/services/compact/microCompact.ts` | 微型压缩 |
| `src/services/compact/compact.ts` | 压缩核心（LLM 总结） |
| `src/services/compact/prompt.ts` | 压缩提示词（9 部分总结） |

---

## 3. 机制二：工具调用

### 3.1 核心问题

LLM 只能生成文本，无法直接操作文件系统、执行命令、访问网络。工具调用机制赋予 LLM "行动能力"。

### 3.2 工具调用循环

```
用户: "帮我写个 hello.py"
    │
    ▼
API 调用（带工具定义）
    │
    ▼
LLM 返回: "好的" + tool_use: FileWriteTool{path:"hello.py", content:"print('hello')"}
    │
    ▼
Claude Code 解析工具调用
    │
    ├─ Input: 验证参数格式
    ├─ Permission Gate: 权限检查
    ├─ Sandbox: 沙箱隔离
    ├─ Execute: 执行工具 → 得到结果
    └─ Render: 渲染输出到 TUI
    │
    ▼
结果回填到 mutableMessages → 再次调用 API（多轮循环）
```

### 3.3 工具注册表

```typescript
// src/tools.ts — getAllBaseTools() 返回完整工具列表
export function getAllBaseTools(): Tools {
  return [
    AgentTool, TaskOutputTool, BashTool,
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    ExitPlanModeV2Tool, FileReadTool, FileEditTool, FileWriteTool,
    NotebookEditTool, WebFetchTool, TodoWriteTool, WebSearchTool,
    TaskStopTool, AskUserQuestionTool, SkillTool, EnterPlanModeTool,
    ...(isTodoV2Enabled() ? [TaskCreateTool, TaskGetTool, TaskUpdateTool, TaskListTool] : []),
    ...(isWorktreeModeEnabled() ? [EnterWorktreeTool, ExitWorktreeTool] : []),
    getSendMessageTool(),
    ...(isAgentSwarmsEnabled() ? [getTeamCreateTool(), getTeamDeleteTool()] : []),
    BriefTool, ListMcpResourcesTool, ReadMcpResourceTool,
    ...(isToolSearchEnabledOptimistic() ? [ToolSearchTool] : []),
    // + Feature Gate 条件加载的工具...
  ]
}
```

### 3.4 30+ 工具分类

| 类别 | 工具 | 功能 |
|------|------|------|
| **文件** | FileReadTool | 读取文件 |
| | FileEditTool | 编辑文件（搜索替换） |
| | FileWriteTool | 写入文件 |
| | GlobTool | 文件模式匹配 |
| | GrepTool | 内容搜索 |
| | NotebookEditTool | Jupyter Notebook 编辑 |
| **命令** | BashTool | Shell 命令执行 |
| | PowerShellTool | PowerShell 执行 |
| **智能体** | AgentTool | 子 Agent 执行（6 个内置） |
| | TaskCreateTool | 任务创建 |
| | TaskGetTool | 任务获取 |
| | TaskUpdateTool | 任务更新 |
| | TaskListTool | 任务列表 |
| | TaskOutputTool | 任务输出 |
| | TaskStopTool | 任务停止 |
| | TeamCreateTool | 创建团队 |
| | TeamDeleteTool | 删除团队 |
| | SendMessageTool | Agent 间消息 |
| **外部** | WebFetchTool | 网页抓取 |
| | WebSearchTool | 网页搜索 |
| | MCPTool | MCP 工具代理 |
| | LSPTool | LSP 语言服务 |
| **通信** | AskUserQuestionTool | 向用户提问 |
| | SkillTool | Skill 执行 |
| | BriefTool | 摘要生成 |
| **系统** | TodoWriteTool | Todo 管理 |
| | ConfigTool | 配置管理 |
| | EnterPlanModeTool | 进入计划模式 |
| | ExitPlanModeV2Tool | 退出计划模式 |
| | WorkflowTool | 工作流执行 |
| | ToolSearchTool | 工具搜索（按需加载） |

### 3.5 工具池组装

```typescript
// src/tools.ts — 内置工具 + MCP 工具统一管理
export function assembleToolPool(permissionContext, mcpTools): Tools {
  const builtInTools = getTools(permissionContext)        // 内置工具
  const allowedMcpTools = filterToolsByDenyRules(mcpTools) // MCP 工具
  // 内置工具排序在前（保证 prompt-cache 稳定性），MCP 工具在后
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

### 3.6 工具类型定义

```typescript
// src/Tool.ts
export type ToolPermissionContext = {
  mode: PermissionMode                    // 'default' | 'bypassPermissions' | 'plan'
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  shouldAvoidPermissionPrompts?: boolean  // 后台 Agent 自动拒绝
  awaitAutomatedChecksBeforeDialog?: boolean // Coordinator Worker 等待自动检查
}

export type ToolUseContext = {
  options: {
    commands: Command[]
    tools: Tools
    mcpClients: MCPServerConnection[]
    agentDefinitions: AgentDefinitionsResult
    maxBudgetUsd?: number
    thinkingConfig: ThinkingConfig
    refreshTools?: () => Tools  // 中途刷新工具列表
  }
  abortController: AbortController
  readFileState: FileStateCache
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
}
```

### 3.7 关键源码

| 文件 | 功能 |
|------|------|
| `src/Tool.ts` | 工具类型定义 |
| `src/tools.ts` | 工具注册表 + 工具池组装 |
| `src/tools/BashTool/` | Bash 命令执行 |
| `src/tools/FileReadTool/` | 文件读取 |
| `src/tools/FileEditTool/` | 文件编辑 |
| `src/tools/AgentTool/` | 子 Agent 系统 |
| `src/tools/ToolSearchTool/` | 工具按需搜索加载 |

---

## 4. 机制三：权限安全

### 4.1 核心问题

LLM 可以生成任意工具调用，包括危险操作（删除文件、执行恶意命令）。权限安全机制确保 LLM "能做事但不能做坏事"。

### 4.2 三层权限规则

```
┌─────────────────────────────────────────────────┐
│  Always Allow Rules（自动放行）                  │
│  例: 读取工作目录内的文件、运行 git status        │
├─────────────────────────────────────────────────┤
│  Always Deny Rules（自动拒绝）                   │
│  例: 删除系统文件、访问敏感路径                   │
├─────────────────────────────────────────────────┤
│  Always Ask Rules（询问用户）                    │
│  例: 写入文件、执行未知命令、安装依赖             │
└─────────────────────────────────────────────────┘
```

### 4.3 三种权限模式

```
Ask Mode（默认）
  └─ 每次敏感操作都弹窗询问用户

Auto Mode
  └─ ML 分类器自动决策（classifierApprovals.ts）
  └─ 基于命令特征、文件路径、操作类型判断风险

Bypass Mode
  └─ 全部放行，但记录审计日志
  └─ 仅在特定场景下可用
```

### 4.4 Bash 安全 5 层栈

```
Tool Request → Hook(拦截) → Permission Gate(决策)
    ├─ Reject → 拒绝执行
    └─ Allow → Bash Security → Sandbox → Execute

Bash Security 5 层:
  1. Validation    — 语法和语义正确性检查
  2. Sanitization  — 输入清洗（参数化、转义）
  3. Restriction   — 能力丢弃、系统调用过滤
  4. Monitoring    — 实时执行观察
  5. Audit         — 不可变日志记录
```

### 4.5 Harness 内部路径

```typescript
// src/utils/permissions/filesystem.ts
// Allow reads from internal harness paths (session-memory, plans, tool-results)
// this subtree is harness-controlled.
```

Harness 拥有自己的内部文件空间，权限系统为它们设置了特殊规则——这些路径由 Harness 控制而非用户代码。

### 4.6 关键源码

| 文件 | 功能 |
|------|------|
| `src/utils/permissions/filesystem.ts` | 文件系统权限（~1800 行） |
| `src/utils/permissions/PermissionMode.ts` | 权限模式定义 |
| `src/utils/permissions/denialTracking.ts` | 拒绝追踪 |
| `src/hooks/useCanUseTool.tsx` | 工具权限检查 Hook |
| `src/tools/BashTool/bashPermissions.ts` | Bash 权限管理 |
| `src/components/permissions/PermissionRequest.tsx` | 权限请求 UI |

---

## 5. 机制四：多智能体

### 5.1 核心问题

单个 LLM 实例能力有限，复杂任务需要多个专业化 Agent 协作完成。

### 5.2 Hub-and-Spoke 编排模式

```
              ┌──────────────────┐
              │  Main Agent      │
              │  (Coordinator)   │
              └────────┬─────────┘
         SendMessage │
      ┌──────┬───────┼───────┬──────┐
      ▼      ▼       ▼       ▼      ▼
  ┌────────┐┌────────┐┌─────┐┌──────┐┌──────┐
  │ Local  ││ Remote ││Fork ││Team  ││Dream │
  │ Agent  ││ Agent  ││     ││mate  ││Task  │
  │本地代理││远程代理││子代理││队友  ││记忆  │
  └────────┘└────────┘└─────┘└──────┘└──────┘
```

### 5.3 6 个内置 Agent

| Agent | 源码文件 | 功能 |
|-------|---------|------|
| Explore Agent | `exploreAgent.ts` | 代码探索和研究 |
| Plan Agent | `planAgent.ts` | 实现规划 |
| General Purpose Agent | `generalPurposeAgent.ts` | 通用编码任务 |
| Verification Agent | `verificationAgent.ts` | 验证工作正确性 |
| Claude Code Guide Agent | `claudeCodeGuideAgent.ts` | 使用指南 |
| Statusline Setup Agent | `statuslineSetup.ts` | 状态栏配置 |

### 5.4 子 Agent 执行机制

```typescript
// src/tools/AgentTool/runAgent.ts
// 子 Agent 通过 fork 机制创建，拥有独立的:
// - QueryEngine 实例
// - mutableMessages 数组
// - 工具子集（ALL_AGENT_DISALLOWED_TOOLS 排除危险工具）
// - 权限上下文（shouldAvoidPermissionPrompts: 后台 Agent 自动拒绝）
```

### 5.5 Worktree 隔离

每个 Agent 在独立的 **git worktree** 中运行：

```
主工作区: /project (main 分支)
  ├─ worktree-1: /project/.worktrees/agent-1 (feature/a 分支)
  ├─ worktree-2: /project/.worktrees/agent-2 (feature/b 分支)
  └─ worktree-3: /project/.worktrees/agent-3 (feature/c 分支)
```

确保：
- 独立的文件系统环境（互不干扰）
- 分支级别的状态管理
- 安全的执行上下文

### 5.6 任务类型

```typescript
// src/Task.ts — 7 种任务类型
type TaskType =
  | 'local_bash'          // 本地 Bash 命令
  | 'local_agent'         // 本地 Agent
  | 'remote_agent'        // 远程 Agent
  | 'in_process_teammate' // 进程内队友
  | 'local_workflow'      // 本地工作流
  | 'monitor_mcp'         // MCP 监控
  | 'dream'               // 记忆整合任务
```

### 5.7 关键源码

| 文件 | 功能 |
|------|------|
| `src/tools/AgentTool/AgentTool.tsx` | Agent 工具主入口 |
| `src/tools/AgentTool/runAgent.ts` | Agent 运行器 |
| `src/tools/AgentTool/forkSubagent.ts` | 子 Agent fork 机制 |
| `src/tools/AgentTool/built-in/` | 6 个内置 Agent 定义 |
| `src/tools/AgentTool/loadAgentsDir.ts` | 自定义 Agent 加载 |
| `src/utils/swarm/` | Swarm 多 Agent 协作 |
| `src/coordinator/coordinatorMode.ts` | 协调器模式 |
| `src/utils/worktree.ts` | Worktree 管理 |

---

## 6. 机制五：Feature Gate

### 6.1 核心问题

Claude Code 需要同时支持内部版(ant)和外部版、不同功能实验、A/B 测试等，需要一套灵活的功能开关系统。

### 6.2 编译时死代码消除

```typescript
// 使用 feature() 函数（来自 bun:bundle）
// 未启用的功能在编译阶段被完全移除，零运行时开销

const WebBrowserTool = feature('WEB_BROWSER_TOOL')
  ? require('./tools/WebBrowserTool/WebBrowserTool.js').WebBrowserTool
  : null  // ← 编译时完全移除

const WorkflowTool = feature('WORKFLOW_SCRIPTS')
  ? (() => {
      require('./tools/WorkflowTool/bundled/index.js').initBundledWorkflows()
      return require('./tools/WorkflowTool/WorkflowTool.js').WorkflowTool
    })()
  : null

const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js')
  : null
```

### 6.3 Feature Gate 控制的功能

| Feature Flag | 功能 | 说明 |
|-------------|------|------|
| `WEB_BROWSER_TOOL` | WebBrowserTool | 浏览器工具 |
| `WORKFLOW_SCRIPTS` | WorkflowTool | 工作流系统 |
| `COORDINATOR_MODE` | 协调器模式 | 多 Agent 协调 |
| `PROACTIVE` / `KAIROS` | 主动模式 | 主动执行任务 |
| `AGENT_TRIGGERS` | 定时任务 | ScheduleCronTool |
| `HISTORY_SNIP` | 历史裁剪 | Snip Compact |
| `CONTEXT_COLLAPSE` | 上下文折叠 | Context Collapse |
| `REACTIVE_COMPACT` | 被动压缩 | Reactive Compact |
| `VOICE_MODE` | 语音模式 | 语音交互 |
| `BRIDGE_MODE` | 远程桥接 | Bridge 远程控制 |
| `DAEMON` | 守护进程 | 后台服务 |
| `ULTRAPLAN` | 超级规划 | Ultraplan 命令 |
| `TORCH` | Torch 模式 | 高级功能 |
| `UDS_INBOX` | UDS 收件箱 | 进程间通信 |
| `FORK_SUBAGENT` | Fork 子代理 | 子代理分支 |
| `BUDDY` | 伴侣精灵 | UI 助手 |
| `MCP_SKILLS` | MCP 技能 | MCP 技能加载 |
| `EXPERIMENTAL_SKILL_SEARCH` | 技能搜索 | 实验性技能搜索 |
| `TERMINAL_PANEL` | 终端面板 | TerminalCaptureTool |
| `MONITOR_TOOL` | 监控工具 | MonitorTool |

### 6.4 消融实验

```typescript
// src/entrypoints/cli.tsx
// Harness-science L0 ablation baseline
if (feature('ABLATION_BASELINE') && process.env.CLAUDE_CODE_ABLATION_BASELINE) {
  for (const k of ['CLAUDE_CODE_SIMPLE', 'CLAUDE_CODE_DISABLE_THINKING',
    'DISABLE_INTERLEAVED_THINKING', 'DISABLE_COMPACT', 'DISABLE_AUTO_COMPACT',
    'CLAUDE_CODE_DISABLE_AUTO_MEMORY', 'CLAUDE_CODE_DISABLE_BACKGROUND_TASKS']) {
    process.env[k] ??= '1';
  }
}
```

系统性地关闭各个功能模块，评估每个功能对整体表现的贡献。

### 6.5 GrowthBook 远程配置

```typescript
// src/services/analytics/growthbook.ts
// env-var overrides — env wins so eval harnesses remain deterministic.
// 通过 GrowthBook 远程配置控制 feature flag
// 环境变量优先，确保评估测试线束行为确定性
```

### 6.6 关键源码

| 文件 | 功能 |
|------|------|
| `src/entrypoints/cli.tsx` | 消融实验入口 |
| `src/services/analytics/growthbook.ts` | GrowthBook Feature Flags |
| `src/tools.ts` | Feature Gate 条件加载 |
| `src/commands.ts` | 命令 Feature Gate |

---

## 7. 机制六：Hints 侧信道

### 7.1 核心问题

工具和 Harness 需要向用户传递信息（如安装提示、插件推荐），但这些信息不应被 LLM 看到，否则会干扰推理。

### 7.2 工作原理

```
子进程（工具）在 stderr 输出:
  <claude-code-hint type="install-plugin" name="github-app" />

        ↓ Harness 扫描 stderr，检测并拦截

Claude Code 展示给用户:
  💡 "建议安装 GitHub App 插件"

        ↓ 标签被剥离，不会进入 mutableMessages

LLM 看到的工具输出:
  （完全没有这个标签，模型不知道它的存在）
```

### 7.3 设计要点

- **模型不可见**：Hints 标签在输出到达模型之前被剥离
- **用户可见**：Claude Code 解析标签后向用户展示安装提示
- **侧信道**：这是 Harness 独有的通信通道，不经过 LLM

### 7.4 源码

```typescript
// src/utils/claudeCodeHints.ts
// Harness-only side channel: CLI 和 SDK 可以在 stderr 中输出
// <claude-code-hint /> 标签，Harness 扫描工具输出中的这些标签，
// 在输出到达模型之前将其剥离。
```

### 7.5 关键源码

| 文件 | 功能 |
|------|------|
| `src/utils/claudeCodeHints.ts` | Hints 侧信道协议实现 |

---

## 8. 机制七：MCP 协议

### 8.1 核心问题

Claude Code 需要连接任意外部工具和服务（GitHub、Slack、数据库等），需要一个标准化的工具集成协议。

### 8.2 MCP 架构

```
┌─────────────────────────────────────────────┐
│  Claude Code                                │
│                                             │
│  MCP Client (内置)                           │
│  ├─ 7 种传输协议                             │
│  ├─ 工具发现和自动注册                        │
│  ├─ 权限管理（复用三层规则）                  │
│  ├─ 资源读取 (ListMcpResources)              │
│  └─ 认证 (McpAuthTool)                       │
│                                             │
│  MCP Server (自身可作为服务器)                │
│  ├─ 暴露自身能力给其他客户端                  │
│  └─ 入口: src/entrypoints/mcp.ts             │
│                                             │
├─────────────────────────────────────────────┤
│  外部 MCP 服务器                              │
│  ├─ GitHub MCP Server                       │
│  ├─ Slack MCP Server                        │
│  ├─ Database MCP Server                     │
│  ├─ Notion MCP Server                       │
│  └─ 任何第三方 MCP 服务                      │
└─────────────────────────────────────────────┘
```

### 8.3 MCP 工具集成

```typescript
// src/tools.ts — MCP 工具与内置工具统一管理
export function assembleToolPool(permissionContext, mcpTools): Tools {
  const builtInTools = getTools(permissionContext)
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)
  // 内置工具排序在前（保证 prompt-cache 稳定性）
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

### 8.4 MCP 相关工具

| 工具 | 功能 |
|------|------|
| MCPTool | 调用 MCP 服务器上的工具 |
| McpAuthTool | MCP 认证 |
| ListMcpResourcesTool | 列出 MCP 资源 |
| ReadMcpResourceTool | 读取 MCP 资源 |

### 8.5 关键源码

| 文件 | 功能 |
|------|------|
| `src/entrypoints/mcp.ts` | MCP 服务器入口 |
| `src/services/mcp/` | MCP 服务层 |
| `src/tools/MCPTool/` | MCP 工具代理 |
| `src/tools/McpAuthTool/` | MCP 认证 |
| `src/tools/ListMcpResourcesTool/` | MCP 资源列表 |
| `src/tools/ReadMcpResourceTool/` | MCP 资源读取 |

---

## 9. 机制八：状态持久化

### 9.1 核心问题

对话状态需要在进程重启后恢复，跨会话的工作上下文需要保留。

### 9.2 状态管理架构

```
┌─────────────────────────────────────────────────┐
│  Custom Store (34行代码)                         │
│  ├─ getState()    → 获取当前状态                │
│  ├─ setState()    → 更新状态                    │
│  └─ subscribe()   → 订阅变更                    │
│                                                  │
│  AppState (100+ 字段) — 单一数据源               │
│  ├─ messages              → 对话历史             │
│  ├─ toolPermissionContext  → 权限状态            │
│  ├─ mcp                   → MCP 连接状态        │
│  ├─ costTracking          → 费用追踪            │
│  ├─ sessionInfo           → 会话元信息          │
│  └─ ... (100+ 字段)                              │
│                                                  │
│  React Context Providers                         │
│  ├─ AppStateProvider   → 核心状态                │
│  ├─ StatsProvider      → 统计数据                │
│  ├─ FpsMetrics         → 性能监控                │
│  ├─ Modal              → 弹窗状态                │
│  ├─ Voice              → 语音状态                │
│  └─ Notification       → 通知系统                │
└─────────────────────────────────────────────────┘
```

### 9.3 数据流

```
User Input → processInput → QueryEngine → API Stream
    → State Update → React Render → Terminal
```

### 9.4 会话持久化

```
┌─────────────────────────────────────────────────┐
│  会话保存                                        │
│  ├─ sessionStorage.ts → 保存完整对话到磁盘       │
│  └─ 格式: JSON 文件，包含 messages + metadata    │
│                                                  │
│  会话恢复                                        │
│  ├─ ResumeConversation.tsx → 恢复历史会话        │
│  └─ 恢复时自动触发压缩（受上下文窗口限制）        │
│                                                  │
│  跨会话记忆                                      │
│  ├─ CLAUDE.md → 项目级指令文件                   │
│  ├─ MEMORY.md → 会话记忆文件                     │
│  ├─ ~/.claude/ → 用户级配置                      │
│  └─ memdir/ → 记忆目录管理                       │
└─────────────────────────────────────────────────┘
```

### 9.5 关键源码

| 文件 | 功能 |
|------|------|
| `src/state/AppState.tsx` | 应用状态 Provider |
| `src/state/AppStateStore.ts` | 状态 Store |
| `src/utils/sessionStorage.ts` | 会话持久化 |
| `src/screens/ResumeConversation.tsx` | 会话恢复 |
| `src/memdir/memdir.ts` | 记忆目录管理 |
| `src/cost-tracker.ts` | 费用追踪 |

---

## 10. 八大机制协同全景

### 10.1 一次完整对话的机制协作

```
用户输入: "帮我重构这个项目的认证模块"
    │
    ├─ ① 状态持久化: 从 AppState 获取当前状态
    │
    ├─ ⑤ Feature Gate: 检查哪些功能已启用
    │
    ├─ ① 上下文管理: 组装上下文（7步管线）
    │   ├─ 取压缩边界后的消息
    │   ├─ 应用工具结果预算
    │   ├─ Snip 裁剪
    │   ├─ 微型压缩
    │   ├─ 上下文折叠
    │   └─ 注入用户/系统上下文
    │
    ├─ ⑦ MCP 协议: 组装 MCP 工具到工具池
    │
    ├─ API 调用（系统提示词 + 工具定义 + 对话历史 + 新输入）
    │
    ├─ LLM 返回: "我来分析代码..." + tool_use: AgentTool{type:"explore"}
    │
    ├─ ③ 权限安全: 检查 AgentTool 是否允许
    │
    ├─ ④ 多智能体: 启动 Explore Agent
    │   ├─ Fork 子进程
    │   ├─ 在独立 worktree 中运行
    │   └─ 通过 SendMessage 通信
    │
    ├─ ② 工具调用: Explore Agent 调用 FileRead, Grep, Glob
    │   ├─ 每个工具调用都经过权限检查
    │   └─ 工具结果回填到子 Agent 的 mutableMessages
    │
    ├─ ⑥ Hints 侧信道: 工具输出中的安装提示被拦截
    │
    ├─ ① 上下文管理: 主对话历史增长，检查是否需要压缩
    │
    ├─ ⑧ 状态持久化: 更新 AppState，保存会话到磁盘
    │
    └─ 渲染结果到 TUI
```

### 10.2 机制间依赖关系

```
                    ⑤ Feature Gate
                    （控制所有其他机制的可用性）
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
    ① 上下文管理    ② 工具调用     ③ 权限安全
    （记忆）        （行动）        （边界）
          │              │              │
          │         ┌────┴────┐         │
          │         ▼         ▼         │
          │    ④ 多智能体  ⑦ MCP协议    │
          │    （团队）    （扩展）      │
          │         │                   │
          │         ▼                   │
          │    ⑥ Hints侧信道            │
          │    （暗号）                  │
          │                              │
          └──────────┬───────────────────┘
                     ▼
               ⑧ 状态持久化
               （存档）
```

### 10.3 一句话总结

> **八大机制协同工作：Feature Gate 控制开关，上下文管理提供记忆，工具调用赋予行动能力，权限安全划定边界，多智能体实现团队协作，Hints 侧信道传递暗号，MCP 协议连接外部世界，状态持久化保证连续性——共同将一个无状态的 LLM 函数，塑造成一个安全、可控、可扩展的 AI Agent。**

---

## 附录：关键源码文件索引

| 文件 | 机制 | 功能 |
|------|------|------|
| `src/QueryEngine.ts` | ①② | 查询引擎 + mutableMessages |
| `src/query.ts` | ①② | 查询循环 + 上下文组装 |
| `src/Tool.ts` | ②③ | 工具类型 + 权限上下文 |
| `src/tools.ts` | ②⑤⑦ | 工具注册表 + Feature Gate + MCP |
| `src/commands.ts` | ⑤ | 命令注册表 + Feature Gate |
| `src/utils/permissions/` | ③ | 权限系统 |
| `src/tools/AgentTool/` | ④ | 多智能体系统 |
| `src/utils/swarm/` | ④ | Swarm 协作 |
| `src/entrypoints/cli.tsx` | ⑤⑥ | Feature Gate + 消融实验 |
| `src/services/analytics/growthbook.ts` | ⑤ | GrowthBook Feature Flags |
| `src/utils/claudeCodeHints.ts` | ⑥ | Hints 侧信道 |
| `src/services/mcp/` | ⑦ | MCP 服务层 |
| `src/state/AppState.tsx` | ⑧ | 状态管理 |
| `src/utils/sessionStorage.ts` | ⑧ | 会话持久化 |
| `src/services/compact/` | ① | 五级压缩策略 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
