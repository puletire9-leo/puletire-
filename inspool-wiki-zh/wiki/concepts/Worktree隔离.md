---
title: Worktree隔离
type: concept
category: multi-agent
related_sources:
  - sources/Claude_Code_多智能体机制
related_concepts:
  - 子Agent
  - 多智能体
---

# Worktree隔离

每个 Agent 在独立 git worktree 中运行的隔离机制。

## 架构

```
主工作区: /project (main 分支)
  ├─ worktree-1: /project/.worktrees/agent-1 (feature/a 分支)
  ├─ worktree-2: /project/.worktrees/agent-2 (feature/b 分支)
  └─ worktree-3: /project/.worktrees/agent-3 (feature/c 分支)
```

## 作用

- 独立的文件系统环境
- 分支级别的状态管理

## 相关文档

- [[sources/Claude_Code_多智能体机制]]
- [[concepts/多智能体]]
- [[concepts/子Agent]]
- [[concepts/沙箱隔离]]
- [[concepts/Swarm]]