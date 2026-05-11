---
title: AppState
type: concept
category: state-management
related_sources:
  - sources/Claude_Code_状态持久化机制
related_concepts:
  - 状态持久化
  - 会话保存
  - 会话恢复
---

# AppState

Claude Code 的核心应用状态管理器（100+字段）。

## 核心字段

```typescript
AppState {
  messages              // 对话历史
  toolPermissionContext // 权限状态
  mcp                   // MCP 连接状态
  costTracking          // 费用追踪
  sessionInfo           // 会话元信息
  // ... 100+ 字段
}
```

## 管理方式

- **Custom Store**：34行代码的轻量级状态管理
- **React Context**：UI 状态分发
- **订阅机制**：状态变更通知

## 相关文档

- [[sources/Claude_Code_状态持久化机制]]
- [[状态持久化]]