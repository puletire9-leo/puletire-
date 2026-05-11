---
title: Harness
type: concept
category: architecture
related_sources:
  - sources/Claude_Code_Harness_深度解析
  - sources/Claude_Code_八大核心机制
related_concepts:
  - 上下文管理
  - 工具调用
  - 权限安全
  - 多智能体
  - 状态持久化
---

# Harness（线束/脚手架）

包裹在 LLM 外围的控制平面，赋予它行动能力、安全边界、持久记忆和协作能力。

## 定义

**Harness 是包裹在核心逻辑外围的控制平面——它本身不产生业务价值，但让被控对象能够安全、可控、可观测地运行。**

## Claude Code 中的子系统

| 子系统 | 职责 |
|--------|------|
| 上下文管理 | 记忆、压缩、上下文组装 |
| 工具系统 | 工具注册、执行、结果处理 |
| 权限系统 | 权限规则、执行控制 |
| 多智能体 | Agent创建、协作、通信 |
| 状态持久化 | 会话保存、恢复 |

## 相关文档

- [[sources/Claude_Code_Harness_深度解析]]