---
title: 子Agent
type: concept
category: multi-agent
related_sources:
  - sources/Claude_Code_多智能体机制
---

# 子Agent (Subagent)

由主 Agent 创建的子代理，拥有独立的执行上下文。

## 特性

- **独立 QueryEngine**: 独立的 mutableMessages 数组
- **受限工具集**: 排除危险工具 (ALL_AGENT_DISALLOWED_TOOLS)
- **独立权限上下文**: 后台 Agent 自动拒绝权限请求
- **Worktree 隔离**: 独立的 git worktree

## 创建方式

- Fork: 从当前上下文分支
- Spawn: 全新创建

## 相关文档

- [[sources/Claude_Code_多智能体机制]]