---
title: Permission_Gate
type: concept
category: security
related_sources:
  - sources/权限确认对话框流程
related_concepts:
  - 权限确认
  - 权限对话框
  - 三层权限规则
---

# Permission Gate

工具调用的权限检查拦截点。

## 流程

```
Tool Request → Hook(拦截) → Permission Gate(决策) → 执行/拒绝
```

## 相关文档

- [[sources/权限确认对话框流程]]
- [[三层权限规则]]