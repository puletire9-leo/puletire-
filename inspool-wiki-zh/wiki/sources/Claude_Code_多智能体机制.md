---
title: Claude Code 多智能体机制深度解析
type: source
source_type: 源码分析
created_at: 2026-04-26
processed_from: raw/processed/claude code 架构分析/claude-code-multi-agent-mechanism.md
raw_note: raw/processed/claude code 架构分析/claude-code-multi-agent-mechanism.md
processing_status: processed
related_concepts:
  - 多智能体
  - Hub-and-Spoke
  - Worktree隔离
  - 子Agent
  - Swarm
related_entities:
  - Explore_Agent
  - Plan_Agent
  - General_Purpose_Agent
  - Verification_Agent
  - Claude_Code_Guide_Agent
---

# Claude Code 多智能体机制深度解析

**分析时间**: 2026-04-22
**来源**: [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析 — **重点中的重点**

---

## 来源信息

- **源码项目**: claude-code-haha
- **原始文件**: `raw/unprocessed/claude code 架构分析/claude-code-multi-agent-mechanism.md`

---

## 核心摘要

单个 LLM 实例能力有限，复杂任务需要多个专业化 Agent 协作完成。

Claude Code 采用 **Hub-and-Spoke（中心-辐射）** 编排模式：
- **Main Agent**: Coordinator（协调器）
- **子 Agent**: Local Agent、Remote Agent、Fork、Team mate、Dream Task

---

## 关键观点

### 1. Hub-and-Spoke 编排模式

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

### 2. 6 个内置 Agent

| Agent | 源码文件 | 功能 |
|-------|---------|------|
| Explore Agent | `exploreAgent.ts` | 代码探索和研究 |
| Plan Agent | `planAgent.ts` | 实现规划 |
| General Purpose Agent | `generalPurposeAgent.ts` | 通用编码任务 |
| Verification Agent | `verificationAgent.ts` | 验证工作正确性 |
| Claude Code Guide Agent | `claudeCodeGuideAgent.ts` | 使用指南 |
| Statusline Setup Agent | `statuslineSetup.ts` | 状态栏配置 |

### 3. 子 Agent 执行机制

```typescript
// 子 Agent 通过 fork 机制创建，拥有独立的:
// - QueryEngine 实例
// - mutableMessages 数组
// - 工具子集（ALL_AGENT_DISALLOWED_TOOLS 排除危险工具）
// - 权限上下文（shouldAvoidPermissionPrompts: 后台 Agent 自动拒绝）
```

### 4. Worktree 隔离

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

### 5. 任务类型

```typescript
type TaskType =
  | 'local_bash'          // 本地 Bash 命令
  | 'local_agent'         // 本地 Agent
  | 'remote_agent'        // 远程 Agent
  | 'in_process_teammate' // 进程内队友
  | 'local_workflow'      // 本地工作流
  | 'monitor_mcp'         // MCP 监控
  | 'dream'               // 记忆整合任务
```

---

## 关键源码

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

## 可抽取的概念

- [[多智能体]]
- [[Hub-and-Spoke]]
- [[Worktree隔离]]
- [[子Agent]]
- [[Swarm]]

## 可抽取的实体

- [[Explore Agent]]
- [[Plan Agent]]
- [[General Purpose Agent]]
- [[Verification Agent]]
- [[Claude Code Guide Agent]]

## 待确认问题

- 自定义 Agent 的加载机制
- Swarm 模式的具体使用场景