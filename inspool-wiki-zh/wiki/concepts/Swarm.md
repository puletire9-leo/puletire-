---
title: Swarm
type: concept
category: multi-agent
related_sources:
  - sources/Claude_Code_多智能体机制
---

# Swarm 团队协作系统

Claude Code 的多 Agent 团队协作功能。

## 启用条件

```typescript
// Ant 内部: 始终启用
// 外部: 环境变量 + GrowthBook 开关
isAgentSwarmsEnabled()
```

## 三种执行后端

| 后端 | 说明 | 适用场景 |
|------|------|---------|
| tmux | tmux 面板管理 | 在 tmux 内运行 |
| iterm2 | iTerm2 原生分屏 | macOS iTerm2 |
| in-process | 同进程 AsyncLocalStorage | 非 tmux 环境 |

## 团队文件结构

```
~/.claude/teams/{team-name}/
  config.json              # 团队配置
  inboxes/
    {agent-name}.json      # 每个 Agent 的邮箱
```

## 相关文档

- [[sources/Claude_Code_多智能体机制]]
- [[concepts/多智能体]]
- [[concepts/子Agent]]
- [[concepts/Hub-and-Spoke]]
- [[entities/Claude_Code]]