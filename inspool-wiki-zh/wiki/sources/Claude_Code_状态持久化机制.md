---
title: Claude Code 状态持久化机制深度解析
type: source
source_type: 源码分析
created_at: 2026-04-26
processed_from: raw/processed/claude code 架构分析/claude-code-state-persistence-mechanism.md
raw_note: raw/processed/claude code 架构分析/claude-code-state-persistence-mechanism.md
processing_status: processed
related_concepts:
  - 状态持久化
  - 会话保存
  - 会话恢复
  - 跨会话记忆
  - AppState
related_entities: []
---

# Claude Code 状态持久化机制深度解析

**分析时间**: 2026-04-22
**来源**: [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 来源信息

- **源码项目**: claude-code-haha
- **原始文件**: `raw/unprocessed/claude code 架构分析/claude-code-state-persistence-mechanism.md`

---

## 核心摘要

对话状态需要在进程重启后恢复，跨会话的工作上下文需要保留。

**状态管理架构**：
- Custom Store（34行代码）
- AppState（100+字段）— 单一数据源
- React Context Providers

---

## 关键观点

### 1. 状态管理架构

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
└─────────────────────────────────────────────────┘
```

### 2. 会话持久化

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
│  └─ memdir/ → 记忆目录管理                      │
└─────────────────────────────────────────────────┘
```

---

## 关键源码

| 文件 | 功能 |
|------|------|
| `src/state/AppState.tsx` | 应用状态 Provider |
| `src/state/AppStateStore.ts` | 状态 Store |
| `src/utils/sessionStorage.ts` | 会话持久化 |
| `src/screens/ResumeConversation.tsx` | 会话恢复 |
| `src/memdir/memdir.ts` | 记忆目录管理 |
| `src/cost-tracker.ts` | 费用追踪 |

---

## 可抽取的概念

- [[状态持久化]]
- [[会话保存]]
- [[会话恢复]]
- [[跨会话记忆]]
- [[AppState]]

## 待确认问题

- 大型会话的恢复性能
- 状态冲突的处理机制