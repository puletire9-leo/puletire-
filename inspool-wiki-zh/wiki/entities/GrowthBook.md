---
title: GrowthBook
type: entity
category: feature-platform
related_sources:
  - sources/Claude_Code_Feature_Gate_与_Hints
  - sources/Claude_Code_八大核心机制
related_concepts:
  - Feature Gate
  - 远程配置
---

# GrowthBook

远程 Feature Flags 配置平台，用于动态控制 Claude Code 的功能开关。

## 核心特性

- **服务端预求值模式**: `remoteEval: true`
- **多层 API**: 同步非阻塞 / 异步阻塞 / 安全门控
- **磁盘缓存**: 初始化成功后同步到磁盘供离线使用
- **5秒超时**: 初始化超时降级到磁盘缓存

## 相关文档

- [[sources/Claude_Code_Feature_Gate_与_Hints]]
- [[sources/Claude_Code_八大核心机制]]