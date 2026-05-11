---
title: Claude Code
type: entity
category: tool
related_sources:
  - sources/安全存储模块学习笔记
  - sources/Claude_Code_vs_Hermes_Agent_核心循环对比
---

# Claude Code

Anthropic 官方 CLI 工具。

## 安全存储模块

在 `auth.ts` 中实现了凭证存储功能，作为本学习笔记的参考来源之一。

## 核心循环

- TypeScript (Bun) 实现
- `QueryEngine.submitMessage()` + `query()` 核心循环
- AsyncGenerator 全链路流式
- AbortController 中断传播
- StreamingToolExecutor 工具执行
- 5 层上下文压缩链

## 错误处理

简单分类 + 模型降级（约 3 种错误类型）

## 相关概念

- [[安全存储]]
- [[异步模型]]
- [[流式输出]]
- [[工具执行]]
- [[错误恢复]]
- [[速率限制]]
- [[上下文压缩]]
