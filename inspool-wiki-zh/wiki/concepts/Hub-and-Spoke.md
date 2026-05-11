---
title: Hub-and-Spoke
type: concept
category: architecture
related_sources:
  - sources/Claude_Code_多智能体机制
---

# Hub-and-Spoke (中心-辐射) 编排模式

多智能体系统的编排架构，主 Agent 作为中心，子 Agent 作为辐射节点。

## 架构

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
  └────────┘└────────┘└─────┘└──────┘└──────┘
```

## 特点

- 主 Agent 协调任务分发
- 子 Agent 独立执行子任务
- 通过 SendMessage 通信

## 相关文档

- [[sources/Claude_Code_多智能体机制]]