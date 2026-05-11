---
title: Feature Gate
type: entity
category: feature
related_sources:
  - sources/Claude_Code_Feature_Gate_与_Hints
  - sources/Claude_Code_八大核心机制
related_concepts:
  - 死代码消除
  - 消融实验
---

# Feature Gate

Claude Code 的功能开关系统，用于控制功能的启用/禁用。

## 核心特性

- **编译时 DCE**: 通过 `feature()` 函数，未启用的功能在编译阶段完全移除
- **运行时动态控制**: GrowthBook 远程配置
- **消融实验**: 系统性关闭功能模块评估贡献

## 相关文档

- [[sources/Claude_Code_Feature_Gate_与_Hints]]
- [[sources/Claude_Code_八大核心机制]]