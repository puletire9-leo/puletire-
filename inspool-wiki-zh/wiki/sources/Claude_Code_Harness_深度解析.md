---
title: Claude Code Harness 深度解析
type: source
source_type: 源码分析
created_at: 2026-04-26
processed_from: raw/processed/claude code 架构分析/claude-code-harness-analysis.md
raw_note: raw/processed/claude code 架构分析/claude-code-harness-analysis.md
processing_status: processed
related_concepts:
  - Harness
  - 上下文管理
  - 工具调用
  - 权限安全
  - 多智能体
  - 状态持久化
related_entities:
  - Claude_Code
---

# Claude Code Harness 深度解析

**分析时间**: 2026-04-22
**来源**: [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 来源信息

- **源码项目**: claude-code-haha
- **原始文件**: `raw/unprocessed/claude code 架构分析/claude-code-harness-analysis.md`

---

## 核心摘要

**Harness（线束/脚手架）是包裹在核心逻辑外围的控制平面——它本身不产生业务价值，但让被控对象能够安全、可控、可观测地运行。**

### 类比理解

| 领域 | Harness 的角色 | 被控对象 |
|------|---------------|---------|
| **汽车工业** | 线束连接所有电子元件，传输信号和电力 | 发动机、传感器、仪表 |
| **软件工程** | Harness 提供测试环境、断言、报告 | 被测代码库 |
| **AI Agent** | Harness 提供上下文、工具、权限、记忆 | LLM 引擎 |

### Claude Code 中的 Harness

- **上下文管理**: mutableMessages + 5级压缩
- **工具调用**: 30+ 工具的执行管线
- **权限安全**: 三层规则 + Bash 5层安全栈
- **多智能体**: 6内置Agent + Worktree隔离
- **状态持久化**: 会话保存 + 恢复

---

## 关键观点

### 1. Harness 的通用原理

- **控制平面 vs 核心逻辑**: Harness 是"外层"，核心逻辑是"内层"
- **非侵入性**: 不修改被控对象本身
- **可观测性**: 监控、记录、调试
- **边界控制**: 安全检查、权限验证

### 2. Claude Code 整体架构

```
┌─────────────────────────────────────────────────────┐
│                    Claude Code                       │
│                    (Harness)                         │
│  ┌─────────────────────────────────────────────┐   │
│  │  QueryEngine (上下文管理)                    │   │
│  │  - mutableMessages                          │   │
│  │  - 5级压缩策略                              │   │
│  └─────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────┐   │
│  │  Tool System (工具调用)                     │   │
│  │  - 30+ 内置工具                             │   │
│  │  - 工具注册表 + 执行管线                    │   │
│  └─────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────┐   │
│  │  Permission System (权限安全)              │   │
│  │  - 三层规则                                  │   │
│  │  - Bash 5层安全栈                          │   │
│  └─────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────┐   │
│  │  Multi-Agent System (多智能体)              │   │
│  │  - 6内置Agent                               │   │
│  │  - Worktree 隔离                            │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
                      │
                      ▼
               ┌─────────────┐
               │ Claude LLM  │
               │ (核心逻辑)   │
               └─────────────┘
```

### 3. 核心子系统

| 子系统 | 职责 | 关键文件 |
|--------|------|---------|
| 上下文管理 | 记忆、压缩、上下文组装 | QueryEngine.ts, query.ts |
| 工具系统 | 工具注册、执行、结果处理 | tools.ts, Tool.ts |
| 权限系统 | 权限规则、执行控制 | permissions/ |
| 多智能体 | Agent创建、协作、通信 | AgentTool/ |
| 状态持久化 | 会话保存、恢复 | AppState.tsx |

---

## 关键源码

| 文件 | 功能 |
|------|------|
| `src/QueryEngine.ts` | 查询引擎 + 上下文管理 |
| `src/tools.ts` | 工具注册表 |
| `src/utils/permissions/` | 权限系统 |
| `src/tools/AgentTool/` | 多智能体系统 |
| `src/state/AppState.tsx` | 状态管理 |

---

## 可抽取的概念

- [[Harness]]
- [[上下文管理]]
- [[工具调用]]
- [[权限安全]]
- [[多智能体]]
- [[状态持久化]]

## 可抽取的实体

- [[Claude Code]]

## 待确认问题

- Claude Code 与其他 Harness 框架（如 LangChain、AutoGen）的架构对比
- 不同 AI 产品的 Harness 设计差异