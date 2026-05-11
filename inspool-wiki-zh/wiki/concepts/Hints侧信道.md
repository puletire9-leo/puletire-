---
title: Hints侧信道
type: concept
category: communication
related_sources:
  - sources/Claude_Code_Feature_Gate_与_Hints
  - sources/Claude_Code_八大核心机制
related_concepts:
  - Feature Gate
---

# Hints 侧信道

Claude Code 的模型不可见通信通道。

## 工作原理

1. 子进程在 stderr 输出 `<claude-code-hint />` 标签
2. Harness 扫描工具输出，检测并拦截
3. 标签被剥离，不会进入 mutableMessages

## 设计要点

- **模型不可见**：Hints 标签在输出到达模型之前被剥离
- **用户可见**：Claude Code 解析标签后向用户展示
- **侧信道**：Harness 独有的通信通道，不经过 LLM

## 相关文档

- [[sources/Claude_Code_Feature_Gate_与_Hints]]