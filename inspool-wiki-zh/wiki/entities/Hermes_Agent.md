---
title: Hermes Agent
type: entity
category: project
related_sources:
  - sources/安全存储模块学习笔记
  - sources/Claude_Code_vs_Hermes_Agent_核心循环对比
---

# Hermes Agent

自研的 Agent 框架项目。

## 安全存储模块

在 `agent/credential_pool.py` 中实现了凭证池管理，作为本学习笔记的参考来源之一。

## 核心循环

- Python 3 实现
- `AIAgent.run_conversation()` 核心循环（11988 行）
- 同步 while 循环 + ThreadPoolExecutor(8) 并发
- 支持 4 种 API 模式（chat_completions, anthropic_messages, codex_responses, bedrock_converse）
- 16 种 FailoverReason + 7 级错误分类管道
- RateLimitState 速率限制追踪 + Nous Portal 守卫
- `steer()` 非中断式引导机制

## 错误处理

工业级错误分类（16 种错误 + 7 级管道 + 多维恢复策略）

## 相关概念

- [[安全存储]]
- [[异步模型]]
- [[流式输出]]
- [[工具执行]]
- [[错误恢复]]
- [[速率限制]]
- [[上下文压缩]]
