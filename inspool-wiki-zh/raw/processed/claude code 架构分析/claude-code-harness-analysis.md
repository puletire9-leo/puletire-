---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_Harness_深度解析]]
ingest_group: claude-code-架构分析
---

# Claude Code Harness 深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha)（Claude Code 泄露源码修复版）的源码级分析

---

## 目录

1. [Harness 的本质](#1-harness-的本质)
2. [Harness 的通用原理](#2-harness-的通用原理)
3. [Harness 的通用结构](#3-harness-的通用结构)
4. [Claude Code 中的 Harness](#4-claude-code-中的-harness)
5. [Claude Code 整体架构](#5-claude-code-整体架构)
6. [核心子系统详解](#6-核心子系统详解)
7. [Harness 在源码中的具体体现](#7-harness-在源码中的具体体现)
8. [总结：Harness 的本质重述](#8-总结harness-的本质重述)

---

## 1. Harness 的本质

### 1.1 一句话定义

**Harness（线束/脚手架）是包裹在核心逻辑外围的控制平面——它本身不产生业务价值，但让被控对象能够安全、可控、可观测地运行。**

### 1.2 类比理解

| 领域 | Harness 的角色 | 被控对象 |
|------|---------------|---------|
| **汽车工业** | 线束（Wire Harness）连接所有电子元件，传输信号和电力 | 发动机、传感器、仪表 |
| **软件测试** | Test Harness 提供桩/驱动、数据管理、结果验证 | 被测代码单元 |
| **AI Agent** | Agent Harness 提供工具调度、权限沙箱、状态管理 | LLM 大语言模型 |

### 1.3 核心洞察

> **Claude Code 本身就是一个 Harness。** 它不是"一个聊天机器人"，而是**一个让 Claude LLM 能够安全操作真实世界的控制框架**。LLM 是"大脑"，Claude Code 是"身体"——包含手（工具）、眼（搜索/读取）、神经系统（权限系统）、记忆（状态持久化）和骨骼（TUI 界面）。

---

## 2. Harness 的通用原理

### 2.1 控制平面 vs 数据平面

```
┌─────────────────────────────────────────────────┐
│              控制平面 (Control Plane)             │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ 执行调度  │  │ 权限控制  │  │ 状态管理     │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ 输入验证  │  │ 输出渲染  │  │ 通信协议     │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
├─────────────────────────────────────────────────┤
│              数据平面 (Data Plane)                │
│           被控对象（LLM / 被测代码）               │
└─────────────────────────────────────────────────┘
```

Harness 的原理就是**在数据平面外围构建一个完整的控制平面**，实现：

- **可控性**：决定何时执行、执行什么、如何执行
- **安全性**：限制执行范围，防止越界操作
- **可观测性**：捕获所有输入输出，支持审计和调试
- **可重复性**：确保相同输入产生相同结果

### 2.2 Harness 的六大能力

| 能力 | 说明 | Claude Code 对应 |
|------|------|-----------------|
| **执行控制** | 启动、调度、终止被控对象 | QueryEngine 多轮对话循环 |
| **输入/输出管理** | 准备输入、捕获输出、格式化展示 | 系统提示词构建 + Ink TUI 渲染 |
| **依赖模拟** | 桩(Stubs)和驱动(Drivers) | MCP 工具代理 + 内置工具 |
| **权限沙箱** | 隔离执行环境、限制资源访问 | 三层权限规则 + Bash 5层安全 |
| **状态持久化** | 管理会话状态、支持恢复 | AppState + sessionStorage |
| **通信协议** | 组件间通信、侧信道 | Hints 协议 + Bridge 远程控制 |

---

## 3. Harness 的通用结构

### 3.1 分层架构

```
┌─────────────────────────────────────────────┐
│           表现层 (Presentation)              │
│    用户界面、输入输出、交互反馈               │
├─────────────────────────────────────────────┤
│           编排层 (Orchestration)             │
│    任务调度、多轮循环、流程控制               │
├─────────────────────────────────────────────┤
│           能力层 (Capability)                │
│    工具注册、命令系统、插件扩展               │
├─────────────────────────────────────────────┤
│           安全层 (Security)                  │
│    权限校验、沙箱隔离、审计日志               │
├─────────────────────────────────────────────┤
│           基础设施层 (Infrastructure)         │
│    状态管理、服务集成、协议支持               │
├─────────────────────────────────────────────┤
│           运行时 (Runtime)                   │
│    执行环境、进程管理、资源分配               │
└─────────────────────────────────────────────┘
```

### 3.2 核心组件

```
                    ┌──────────────┐
                    │   入口/启动   │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │   初始化引导   │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │  工具注册 │ │ 权限配置  │ │ 状态加载  │
        └────┬─────┘ └────┬─────┘ └────┬─────┘
             │            │            │
             └────────────┼────────────┘
                          ▼
                   ┌─────────────┐
                   │  主循环引擎  │◄──── 多轮循环
                   └──────┬──────┘
                          │
             ┌────────────┼────────────┐
             ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ 输入处理  │ │ 执行调度  │ │ 输出渲染  │
        └──────────┘ └──────────┘ └──────────┘
```

---

## 4. Claude Code 中的 Harness

### 4.1 为什么 Claude Code 是一个 Harness？

传统软件中，Harness 包裹的是**被测代码**。在 AI Agent 领域，Harness 包裹的是**LLM 模型**：

| 传统 Test Harness | Claude Code (AI Agent Harness) |
|-------------------|-------------------------------|
| 被控对象：待测函数/模块 | 被控对象：Claude LLM |
| 桩(Stub)：模拟未完成的依赖 | 工具(Tool)：模拟人类操作能力 |
| 驱动(Driver)：调用被测代码 | QueryEngine：驱动 LLM 推理 |
| 测试用例：预定义输入 | 用户 Prompt：动态输入 |
| 验证器：检查输出正确性 | 权限系统：校验操作安全性 |
| 报告器：生成测试报告 | TUI：渲染交互界面 |

### 4.2 Claude Code Harness 的独特之处

1. **被控对象是不可预测的**：LLM 的输出无法完全预知，Harness 必须处理任意输出
2. **多轮循环**：不是一次执行，而是持续的对话-执行循环
3. **自我反思**：LLM 可以决定调用工具、修正错误、调整策略
4. **人机协作**：Harness 需要在自动执行和人类确认之间找到平衡

---

## 5. Claude Code 整体架构

### 5.1 技术栈

| 类别 | 技术 | 说明 |
|------|------|------|
| 运行时 | Bun | TypeScript/JavaScript 运行时 |
| 语言 | TypeScript | 类型安全开发 |
| 终端 UI | React + Ink v6 (fork) | 组件化终端界面 |
| CLI 解析 | Commander.js | 命令行参数解析 |
| API | Anthropic SDK v0.80+ | LLM API 调用 |
| 协议 | MCP, LSP | 工具集成、语言服务 |

### 5.2 分层架构图

```
┌─────────────────────────────────────────────────────────────┐
│                    CLI 入口层                                 │
│  bin/claude-haha → preload.ts → cli.tsx → main.tsx          │
├─────────────────────────────────────────────────────────────┤
│                    终端 UI 层 (Ink/React)                     │
│  App.tsx → REPL.tsx → PromptInput / Messages / StatusBar    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  自定义 Ink 引擎 (fork):                              │    │
│  │  VDOM → Yoga Layout → Render → Blit/Diff → Terminal │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│                    查询引擎 (QueryEngine)                     │
│  submitMessage() → AsyncGenerator 流式输出                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  请求生命周期:                                        │    │
│  │  用户输入 → 消息解析 → 上下文组装 → API调用(流式)      │    │
│  │       → 工具检测 → 权限校验 → 工具执行 → 终端渲染      │    │
│  │                    ↑_________多轮循环_________|        │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│                    工具系统 (30+ Tools)                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ 文件工具  │ │ 命令工具  │ │ 系统工具  │ │ 智能体   │      │
│  │ Read     │ │ Bash     │ │ Config   │ │ Agent    │      │
│  │ Edit     │ │ PowerShl │ │ Todo     │ │ Task     │      │
│  │ Write    │ │ REPL     │ │ PlanMode │ │ Team     │      │
│  │ Glob     │ │          │ │          │ │ SendMsg  │      │
│  │ Grep     │ │          │ │          │ │          │      │
│  ├──────────┤ ├──────────┤ ├──────────┤ ├──────────┤      │
│  │ 外部集成  │ │ 通信工具  │ │ 扩展工具  │ │          │      │
│  │ WebFetch │ │ AskUser  │ │ MCP      │ │          │      │
│  │ WebSearch│ │ Skill    │ │ LSP      │ │          │      │
│  │ Notebook │ │ Brief    │ │ Workflow │ │          │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│                                                             │
│  工具执行管线:                                               │
│  Input → Validate → Permission Gate → Sandbox → Execute     │
├─────────────────────────────────────────────────────────────┤
│                    权限安全层                                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  信任模型: 用户白名单 / 域名许可 / 行为分析 / 信誉评分  │    │
│  │  权限引擎: Ask模式 / Auto模式 / Bypass模式            │    │
│  │  沙箱系统: 沙箱环境 / 资源限制 / 网络策略 / 进程隔离    │    │
│  │  Bash安全(5层): 验证→清洗→限制→监控→审计              │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│                    服务层                                     │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐              │
│  │ Memory │ │ OAuth  │ │Analytics│ │  LSP   │              │
│  │ 记忆系统│ │ 认证   │ │ 分析   │ │语言服务│              │
│  ├────────┤ ├────────┤ ├────────┤ ├────────┤              │
│  │ MCP    │ │ API    │ │Compact │ │ Plugin │              │
│  │(7传输) │ │ Client │ │(3层压缩)│ │ 插件   │              │
│  └────────┘ └────────┘ └────────┘ └────────┘              │
├─────────────────────────────────────────────────────────────┤
│                    状态管理层                                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Custom Store (34行): getState / setState / subscribe│    │
│  │  AppState (100+ 字段): 单一数据源                     │    │
│  │  React Context: AppState / Stats / Fps / Modal / ... │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  数据流:                                                    │
│  User Input → processInput → QueryEngine → API Stream       │
│       → State Update → React Render → Terminal              │
├─────────────────────────────────────────────────────────────┤
│                    多智能体层                                 │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Main Agent (Coordinator)                            │    │
│  │    ├── LocalAgent (本地代理)                          │    │
│  │    ├── RemoteAgent (远程代理)                         │    │
│  │    ├── Fork (子代理/并行分支)                         │    │
│  │    ├── Teammate (队友/协作)                           │    │
│  │    └── DreamTask (记忆整合)                           │    │
│  │  通信: SendMessage 双向消息                           │    │
│  │  隔离: Worktree 独立环境                              │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│                    运行时 (Bun + Node.js)                     │
└─────────────────────────────────────────────────────────────┘
```

### 5.3 项目目录结构

```
claude-code-haha/
├── bin/claude-haha              # 入口 bash 脚本
├── preload.ts                   # Bun preload (MACRO 全局变量)
├── src/
│   ├── entrypoints/
│   │   ├── cli.tsx              # ★ Bootstrap 入口
│   │   ├── mcp.ts               # MCP 服务器入口
│   │   └── agentSdkTypes.ts     # SDK 类型定义
│   ├── main.tsx                 # ★ TUI 主逻辑 (Commander.js)
│   ├── setup.ts                 # ★ 启动初始化
│   ├── QueryEngine.ts           # ★ 查询引擎 (核心对话循环)
│   ├── query.ts                 # ★ 查询执行 (API 调用)
│   ├── Tool.ts                  # ★ 工具类型定义
│   ├── tools.ts                 # ★ 工具注册表
│   ├── commands.ts              # ★ 命令注册表 (60+ 命令)
│   ├── Task.ts                  # ★ 任务系统
│   ├── context.ts               # 系统上下文构建
│   ├── cost-tracker.ts          # 费用追踪
│   │
│   ├── screens/                 # 屏幕/页面
│   │   ├── REPL.tsx             # ★ 交互式 REPL 界面
│   │   └── Doctor.tsx           # 诊断页面
│   │
│   ├── components/              # UI 组件 (120+)
│   │   ├── App.tsx              # 应用根组件
│   │   ├── PromptInput/         # 输入框
│   │   ├── Message.tsx          # 消息渲染
│   │   ├── VirtualMessageList.tsx # 虚拟滚动
│   │   ├── Markdown.tsx         # Markdown 渲染
│   │   └── permissions/         # 权限 UI
│   │
│   ├── tools/                   # ★ Agent 工具系统 (30+ 工具)
│   │   ├── AgentTool/           # 子 Agent (6 个内置 Agent)
│   │   │   └── built-in/
│   │   │       ├── exploreAgent.ts
│   │   │       ├── planAgent.ts
│   │   │       ├── generalPurposeAgent.ts
│   │   │       └── verificationAgent.ts
│   │   ├── BashTool/            # Shell 命令执行
│   │   ├── FileReadTool/        # 文件读取
│   │   ├── FileEditTool/        # 文件编辑
│   │   ├── FileWriteTool/       # 文件写入
│   │   ├── GlobTool/            # 文件匹配
│   │   ├── GrepTool/            # 内容搜索
│   │   ├── WebFetchTool/        # 网页抓取
│   │   ├── WebSearchTool/       # 网页搜索
│   │   ├── MCPTool/             # MCP 工具代理
│   │   ├── LSPTool/             # LSP 语言服务
│   │   ├── TodoWriteTool/       # Todo 管理
│   │   ├── TaskCreateTool/      # 任务创建
│   │   └── ... (20+ 更多工具)
│   │
│   ├── commands/                # 斜杠命令 (60+)
│   │   ├── commit.ts            # /commit
│   │   ├── review.ts            # /review
│   │   ├── init.ts              # /init
│   │   ├── ultraplan.tsx        # /ultraplan
│   │   └── ... (50+ 更多命令)
│   │
│   ├── hooks/                   # React Hooks (100+)
│   ├── ink/                     # Ink 终端渲染引擎 (fork, 40+ 文件)
│   ├── state/                   # 状态管理
│   │   ├── AppState.tsx         # ★ 应用状态 Provider
│   │   └── AppStateStore.ts     # 状态 Store
│   ├── constants/
│   │   └── prompts.ts           # ★ 系统提示词模板
│   ├── utils/                   # 工具函数 (200+ 文件)
│   │   ├── systemPrompt.ts      # ★ 系统提示词构建
│   │   ├── permissions/         # ★ 权限系统
│   │   ├── claudeCodeHints.ts   # ★ Hints 侧信道协议
│   │   ├── swarm/               # Swarm 多 Agent 协作
│   │   └── ...
│   ├── services/                # 服务层
│   │   ├── api/                 # API 服务
│   │   ├── mcp/                 # MCP 服务
│   │   ├── compact/             # 上下文压缩 (3种策略)
│   │   └── analytics/           # 分析/GrowthBook
│   ├── bridge/                  # 远程控制 Bridge (25+ 文件)
│   ├── remote/                  # 远程会话管理
│   └── coordinator/             # 协调器模式
└── docs/                        # 架构图 (8 张)
    ├── 00runtime.png
    ├── 01-overall-architecture.png
    ├── 02-request-lifecycle.png
    ├── 03-tool-system.png
    ├── 04-multi-agent.png
    ├── 05-terminal-ui.png
    ├── 06-permission-security.png
    ├── 07-services-layer.png
    └── 08-state-data-flow.png
```

---

## 6. 核心子系统详解

### 6.1 启动链路

```
bin/claude-haha (bash 脚本)
  │
  ├─ preload.ts: 设置 MACRO 全局变量 (VERSION, PACKAGE_URL 等)
  │
  ├─ cli.tsx: Bootstrap 入口
  │   ├─ 快速路径: --version, --dump-system-prompt, remote-control, daemon
  │   └─ 默认路径 → main.tsx
  │
  ├─ main.tsx: Commander.js 解析参数
  │   └─ setup.ts: 初始化
  │       ├─ 环境检测 (Node.js >= 18)
  │       ├─ UDS 消息服务器启动
  │       ├─ CWD / ProjectRoot 设置
  │       ├─ Worktree 创建 (可选)
  │       ├─ Hooks 配置快照
  │       ├─ 插件预加载
  │       ├─ 权限模式验证
  │       └─ 遥测/分析初始化
  │
  ├─ --print 模式 (无头): QueryEngine → 流式输出 → 退出
  │
  └─ 交互 TUI 模式: REPL.tsx (Ink React)
```

**源码关键** — `cli.tsx` 中的 Harness 消融实验入口：
```typescript
// Harness-science L0 ablation baseline
if (feature('ABLATION_BASELINE') && process.env.CLAUDE_CODE_ABLATION_BASELINE) {
  for (const k of ['CLAUDE_CODE_SIMPLE', 'CLAUDE_CODE_DISABLE_THINKING',
    'DISABLE_INTERLEAVED_THINKING', 'DISABLE_COMPACT', 'DISABLE_AUTO_COMPACT',
    'CLAUDE_CODE_DISABLE_AUTO_MEMORY', 'CLAUDE_CODE_DISABLE_BACKGROUND_TASKS']) {
    process.env[k] ??= '1';
  }
}
```

### 6.2 查询引擎 (QueryEngine) — Harness 的核心循环

**源码位置**: `src/QueryEngine.ts`

```typescript
export class QueryEngine {
  private config: QueryEngineConfig
  private mutableMessages: Message[]      // 对话历史
  private abortController: AbortController
  private permissionDenials: SDKPermissionDenial[]
  private totalUsage: NonNullableUsage     // Token 用量统计

  async *submitMessage(
    prompt: string | ContentBlockParam[],
    options?: { uuid?: string; isMeta?: boolean },
  ): AsyncGenerator<SDKMessage, void, unknown>  // 流式输出
}
```

**配置接口**:
```typescript
export type QueryEngineConfig = {
  cwd: string
  tools: Tools
  commands: Command[]
  mcpClients: MCPServerConnection[]
  agents: AgentDefinition[]
  canUseTool: CanUseToolFn
  getAppState: () => AppState
  setAppState: (f: (prev: AppState) => AppState) => void
  maxTurns?: number
  maxBudgetUsd?: number
  thinkingConfig?: ThinkingConfig
  // ... 20+ 配置项
}
```

**工作流程**:
1. 接收用户 prompt
2. 构建系统提示词 (`fetchSystemPromptParts`)
3. 调用 Anthropic API (流式)
4. 处理响应：文本渲染 / 工具调用 / 继续循环
5. 上下文压缩（如需要）
6. 通过 `AsyncGenerator` 流式输出 `SDKMessage`

### 6.3 工具系统 — Harness 的能力接口

**源码位置**: `src/Tool.ts` + `src/tools.ts`

**工具类型定义**:
```typescript
export type ToolPermissionContext = {
  mode: PermissionMode                    // 'default' | 'bypassPermissions' | 'plan'
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  // ...
}

export type ToolUseContext = {
  options: {
    commands: Command[]
    tools: Tools
    mcpClients: MCPServerConnection[]
    agentDefinitions: AgentDefinitionsResult
    maxBudgetUsd?: number
    thinkingConfig: ThinkingConfig
    // ...
  }
  abortController: AbortController
  readFileState: FileStateCache
  getAppState(): AppState
  setAppState(f: (prev: AppState) => AppState): void
  // ...
}
```

**工具注册表** (`getAllBaseTools()` 返回的完整工具列表):

| 分类 | 工具名 | 功能 |
|------|--------|------|
| **文件** | FileReadTool | 文件读取 |
| | FileEditTool | 文件编辑 (搜索替换) |
| | FileWriteTool | 文件写入 |
| | GlobTool | 文件模式匹配 |
| | GrepTool | 内容搜索 |
| | NotebookEditTool | Jupyter Notebook 编辑 |
| **命令** | BashTool | Shell 命令执行 |
| | PowerShellTool | PowerShell 执行 |
| **智能体** | AgentTool | 子 Agent 执行 (6 个内置) |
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
| | ToolSearchTool | 工具搜索 |

**Feature Gate 条件加载**（源码中的死代码消除模式）:
```typescript
const WebBrowserTool = feature('WEB_BROWSER_TOOL')
  ? require('./tools/WebBrowserTool/WebBrowserTool.js').WebBrowserTool
  : null

const WorkflowTool = feature('WORKFLOW_SCRIPTS')
  ? (() => {
      require('./tools/WorkflowTool/bundled/index.js').initBundledWorkflows()
      return require('./tools/WorkflowTool/WorkflowTool.js').WorkflowTool
    })()
  : null
```

**工具池组装** (`assembleToolPool`):
```typescript
export function assembleToolPool(
  permissionContext: ToolPermissionContext,
  mcpTools: Tools,
): Tools {
  const builtInTools = getTools(permissionContext)       // 内置工具
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext) // MCP 工具
  // 内置工具排序在前（保证 prompt-cache 稳定性），MCP 工具在后
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

### 6.4 权限安全系统 — Harness 的安全边界

**三层架构**:

```
┌─────────────────────────────────────────┐
│            信任模型 (Trust Model)         │
│  用户白名单 / 域名许可 / 行为分析 / 信誉   │
├─────────────────────────────────────────┤
│            权限引擎 (Permission Engine)   │
│  ┌───────────┐ ┌───────────┐ ┌────────┐│
│  │ Ask 模式  │ │ Auto 模式 │ │ Bypass ││
│  │ (询问用户)│ │(自动决策) │ │(旁路)  ││
│  └───────────┘ └───────────┘ └────────┘│
├─────────────────────────────────────────┤
│            沙箱系统 (Sandbox)             │
│  沙箱环境 / 资源限制 / 网络策略 / 进程隔离 │
└─────────────────────────────────────────┘
```

**执行管线**:
```
Tool Request → Hook(拦截) → Permission Gate(决策)
    ├─ Reject → 拒绝执行
    └─ Allow → Bash Security(5层) → Sandbox → Execute
```

**Bash 安全 5 层栈**:
1. **Validation** — 语法和语义正确性检查
2. **Sanitization** — 输入清洗（参数化、转义）
3. **Restriction** — 能力丢弃、系统调用过滤
4. **Monitoring** — 实时执行观察
5. **Audit** — 不可变日志记录

**源码体现** — 文件系统权限中的 Harness 路径:
```typescript
// src/utils/permissions/filesystem.ts
// 7. Allow reads from internal harness paths (session-memory, plans, tool-results)
// this subtree is harness-controlled.
```

### 6.5 多智能体系统 — Harness 的扩展能力

**Hub-and-Spoke 编排模式**:

```
              ┌──────────────────┐
              │  Main Agent      │
              │  (Coordinator)   │
              └────────┬─────────┘
                       │ SendMessage
        ┌──────────┬───┴───┬──────────┬──────────┐
        ▼          ▼       ▼          ▼          ▼
  ┌──────────┐┌────────┐┌───────┐┌─────────┐┌──────────┐
  │  Local   ││ Remote ││ Fork  ││ Teammate││ Dream    │
  │  Agent   ││ Agent  ││       ││         ││ Task     │
  │ 本地代理  ││远程代理││子代理  ││ 队友    ││ 记忆整合 │
  └──────────┘└────────┘└───────┘└─────────┘└──────────┘
  Tool Pool:  Tool Pool:  Tool   Tool Pool: Tool Pool:
  Bash/Read  Antenna/   Pool:   Mic/Head-  DB/CPU/
  /Edit      Browser   Docs/   phones     Clock
                        Code
```

**6 个内置 Agent**:
| Agent | 文件 | 功能 |
|-------|------|------|
| Explore Agent | `exploreAgent.ts` | 代码探索和研究 |
| Plan Agent | `planAgent.ts` | 实现规划 |
| General Purpose Agent | `generalPurposeAgent.ts` | 通用编码任务 |
| Verification Agent | `verificationAgent.ts` | 验证工作正确性 |
| Claude Code Guide Agent | `claudeCodeGuideAgent.ts` | 使用指南 |
| Statusline Setup Agent | `statuslineSetup.ts` | 状态栏配置 |

**Worktree 隔离**: 每个 Agent 在独立的 git worktree 中运行，确保：
- 独立的文件系统环境
- 分支级别的状态管理
- 安全的执行上下文

### 6.6 命令系统 — Harness 的用户接口

**60+ 斜杠命令**，按类型分类：

| 类型 | 命令 | 说明 |
|------|------|------|
| **代码操作** | `/commit`, `/review`, `/init`, `/diff` | Git 和代码相关 |
| **会话管理** | `/clear`, `/compact`, `/cost`, `/session`, `/resume` | 对话和上下文 |
| **配置** | `/config`, `/model`, `/theme`, `/vim`, `/permissions` | 设置和偏好 |
| **诊断** | `/doctor`, `/status`, `/tasks`, `/files` | 系统状态 |
| **扩展** | `/mcp`, `/skills`, `/plugin`, `/hooks` | MCP/插件/Skill |
| **高级** | `/ultraplan`, `/security-review`, `/bughunter` | 专业功能 |
| **远程** | `/mobile`, `/desktop`, `/bridge`, `/teleport` | 远程控制 |

**命令加载机制**:
```typescript
// 多来源命令聚合
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [skills, pluginCommands, workflowCommands] = await Promise.all([
    getSkills(cwd),           // /skills/ 目录
    getPluginCommands(),      // 插件命令
    getWorkflowCommands(cwd), // 工作流命令
  ])
  return [...bundledSkills, ...pluginSkills, ...skillDirCommands,
          ...workflowCommands, ...pluginCommands, ...COMMANDS()]
})
```

### 6.7 服务层 — Harness 的基础设施

**Query Engine 为中心的 Hub-and-Spoke 架构**:

| 服务 | 说明 | 关键细节 |
|------|------|---------|
| **Memory** | 记忆系统 | CLAUDE.md 文件、会话记忆、自动记忆 |
| **OAuth** | 认证服务 | Anthropic 账号、API Key 管理 |
| **Analytics** | 分析服务 | GrowthBook Feature Flags、遥测 |
| **LSP** | 语言服务 | 代码补全、诊断、跳转定义 |
| **MCP** | 工具协议 | 7 种传输协议、MCP 服务器/客户端 |
| **API Client** | API 调用 | Anthropic SDK、流式响应、错误重试 |
| **Compact** | 上下文压缩 | 3 种策略：auto / reactive / snip |
| **Plugin** | 插件系统 | 内置插件、第三方插件、动态加载 |

### 6.8 状态管理 — Harness 的记忆

**极简 Store + 丰富 State**:
```
Custom Store (34行代码)
  ├─ getState()    → 获取当前状态
  ├─ setState()    → 更新状态
  └─ subscribe()   → 订阅变更

AppState (100+ 字段)
  ├─ messages: Message[]           // 对话历史
  ├─ toolPermissionContext         // 权限上下文
  ├─ mcp: { tools, commands }      // MCP 状态
  ├─ costTracking                  // 费用追踪
  ├─ sessionInfo                   // 会话信息
  └─ ... (100+ 字段)

React Context Providers
  ├─ AppStateProvider              // 核心状态
  ├─ StatsProvider                 // 统计数据
  ├─ FpsMetrics                    // 性能监控
  ├─ Modal                         // 弹窗状态
  ├─ Voice                         // 语音状态
  └─ Notification                  // 通知系统
```

**数据流**:
```
User Input → processInput → QueryEngine → API Stream
    → State Update → React Render → Terminal
```

### 6.9 终端 UI — Harness 的表现层

**Ink/React 组件层级**:
```
App.tsx
  └─ REPL.tsx (核心交互界面)
       ├─ StatusBar           — 状态栏
       ├─ VirtualMessageList  — 虚拟滚动消息列表
       │    └─ Message.tsx    — 单条消息渲染
       │         └─ Markdown.tsx — Markdown/代码高亮
       ├─ PromptInput         — 输入框
       ├─ PermissionRequest   — 权限对话框
       └─ ModelPicker         — 模型选择器

全局功能:
  ├─ Vim Mode (Vim 模式)
  ├─ Keybindings (快捷键系统)
  ├─ Selection (文本选区)
  └─ Focus Management (焦点管理)
```

**自定义 Ink 渲染管线**:
```
React Components
    ↓
Virtual DOM (VDOM)
    ↓
Yoga Layout (Flexbox 布局计算)
    ↓
Render (生成绘制命令)
    ↓
Blit/Diff (差异计算，仅更新变化区域)
    ↓
Terminal (ANSI 转义序列输出)
```

---

## 7. Harness 在源码中的具体体现

### 7.1 消融实验框架 (Ablation Baseline)

**位置**: `src/entrypoints/cli.tsx`

```typescript
// Harness-science L0 ablation baseline. Inlined here (not init.ts) because
// BashTool/AgentTool/PowerShellTool capture DISABLE_BACKGROUND_TASKS into
// module-level consts at import time — init() runs too late.
if (feature('ABLATION_BASELINE') && process.env.CLAUDE_CODE_ABLATION_BASELINE) {
  for (const k of ['CLAUDE_CODE_SIMPLE', 'CLAUDE_CODE_DISABLE_THINKING',
    'DISABLE_INTERLEAVED_THINKING', 'DISABLE_COMPACT', 'DISABLE_AUTO_COMPACT',
    'CLAUDE_CODE_DISABLE_AUTO_MEMORY', 'CLAUDE_CODE_DISABLE_BACKGROUND_TASKS']) {
    process.env[k] ??= '1';
  }
}
```

**含义**: Harness 作为实验框架，可以系统性地关闭各个功能模块，评估每个功能对整体表现的贡献。这是 Harness "可控性" 的最高体现。

### 7.2 Hints 侧信道协议

**位置**: `src/utils/claudeCodeHints.ts`

```typescript
// Harness-only side channel: CLI 和 SDK 可以在 stderr 中输出
// <claude-code-hint /> 标签，Harness 扫描工具输出中的这些标签，
// 在输出到达模型之前将其剥离。
// 这是一个 Harness 独有的通信通道——模型看不到这些标签。
```

**含义**: Harness 建立了一个**模型不可见的侧信道**，允许子进程（工具）与 Harness 通信，实现安装提示、插件推荐等功能。

### 7.3 内部路径权限

**位置**: `src/utils/permissions/filesystem.ts`

```typescript
// 7. Allow reads from internal harness paths (session-memory, plans, tool-results)
// this subtree is harness-controlled.
```

**含义**: Harness 拥有自己的**内部文件空间**（session-memory、plans、tool-results），这些路径由 Harness 控制而非用户代码，权限系统为它们设置了特殊规则。

### 7.4 评估确定性保证

**位置**: `src/services/analytics/growthbook.ts`

```typescript
// env-var overrides — env wins so eval harnesses remain deterministic.
// Check env var overrides first (for eval harnesses)
```

**含义**: Feature Flag 系统支持通过环境变量覆盖，确保**评估测试线束**的行为是确定性的，不受远程配置波动影响。

### 7.5 Bash 静默模式

**位置**: `src/tools/BashTool/bashPermissions.ts`

```typescript
'HARNESS_QUIET', // quiet mode flag
```

**含义**: Bash 工具识别 `HARNESS_QUIET` 环境变量，允许 Harness 控制工具的输出行为。

### 7.6 Memory 目录保证

**位置**: `src/memdir/memdir.ts`

```typescript
// Harness guarantees the directory exists via ensureMemoryDirExists().
// Harness guarantees these directories exist so the model can write
```

**含义**: Harness **预先保证**记忆目录存在，使模型可以直接写入而无需检查——这是 Harness 作为"基础设施提供者"的典型体现。

### 7.7 Feature Gate 死代码消除

**贯穿整个代码库**:

```typescript
const WebBrowserTool = feature('WEB_BROWSER_TOOL')
  ? require('./tools/WebBrowserTool/WebBrowserTool.js').WebBrowserTool
  : null

const coordinatorModeModule = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js')
  : null
```

**含义**: 使用 `feature()` 函数（来自 `bun:bundle`）实现**编译时死代码消除**。未启用的功能在编译阶段被完全移除，零运行时开销。这是 Harness "可配置性" 的极致体现。

---

## 8. 总结：Harness 的本质重述

### 8.1 Harness 的三层本质

```
┌─────────────────────────────────────────────────────┐
│                   第一层：控制                        │
│  Harness 决定了 LLM 何时执行、执行什么、如何执行       │
│  → QueryEngine 的多轮循环、工具调度、maxTurns 控制    │
├─────────────────────────────────────────────────────┤
│                   第二层：安全                        │
│  Harness 限制了 LLM 能做什么、不能做什么              │
│  → 三层权限规则、Bash 5层安全、沙箱隔离               │
├─────────────────────────────────────────────────────┤
│                   第三层：可观测                      │
│  Harness 捕获了 LLM 的所有行为，支持审计和调试        │
│  → 费用追踪、会话持久化、遥测分析、Hints 侧信道       │
└─────────────────────────────────────────────────────┘
```

### 8.2 一张图总结

```
                    ┌─────────────────────┐
                    │    用户 (Human)      │
                    └──────────┬──────────┘
                               │ Prompt
                    ┌──────────▼──────────┐
                    │                     │
                    │   Claude Code       │
                    │   = Harness         │
                    │                     │
                    │  ┌───────────────┐  │
                    │  │ 控制平面       │  │
                    │  │ • QueryEngine │  │
                    │  │ • Tool System │  │
                    │  │ • Permission  │  │
                    │  │ • State Mgmt  │  │
                    │  │ • Multi-Agent │  │
                    │  └───────┬───────┘  │
                    │          │          │
                    │  ┌───────▼───────┐  │
                    │  │ 数据平面       │  │
                    │  │ Claude LLM    │  │
                    │  └───────────────┘  │
                    │                     │
                    └──────────┬──────────┘
                               │ Tool Calls
                    ┌──────────▼──────────┐
                    │   真实世界 (World)    │
                    │ 文件 / Shell / Web   │
                    │ Git / MCP / LSP      │
                    └─────────────────────┘
```

### 8.3 最终定义

> **Claude Code Harness 是一个完整的 AI Agent 运行时框架。它的本质是在 LLM（数据平面）外围构建一个完整的控制平面，通过工具调度赋予 LLM 行动能力，通过权限系统约束 LLM 的行为边界，通过状态管理赋予 LLM 持久记忆，通过多 Agent 架构赋予 LLM 协作能力——最终将一个只会"说话"的语言模型，转变为一个能安全、可控、可观测地操作真实世界的智能 Agent。**

---

## 附录：关键源码文件索引

| 文件 | 功能 | 行数 |
|------|------|------|
| `src/QueryEngine.ts` | 查询引擎（核心对话循环） | ~600 |
| `src/query.ts` | 查询执行（API 调用） | ~500 |
| `src/Tool.ts` | 工具类型定义 | ~300 |
| `src/tools.ts` | 工具注册表 | ~400 |
| `src/commands.ts` | 命令注册表 | ~750 |
| `src/setup.ts` | 启动初始化 | ~300 |
| `src/screens/REPL.tsx` | 交互式 REPL 界面 | ~800 |
| `src/utils/systemPrompt.ts` | 系统提示词构建 | ~400 |
| `src/utils/permissions/filesystem.ts` | 文件系统权限 | ~1800 |
| `src/utils/claudeCodeHints.ts` | Hints 侧信道协议 | ~200 |
| `src/services/compact/` | 上下文压缩（3种策略） | ~600 |
| `src/tools/AgentTool/` | 子 Agent 系统 | ~800 |
| `src/ink/` | 自定义 Ink 渲染引擎 | ~2000 |
| `src/bridge/` | 远程控制 Bridge | ~1500 |
| `src/state/AppState.tsx` | 应用状态管理 | ~300 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
