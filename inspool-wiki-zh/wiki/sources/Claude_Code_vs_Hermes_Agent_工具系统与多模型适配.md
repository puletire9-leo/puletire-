---
type: source
status: pending_review
topic: Claude Code vs Hermes Agent 机制对比
updated: 2026-05-05
raw_note: ../raw/unprocessed/Hermes Agent 架构分析/02-tool-registry-and-execution.md
external_url: 

related_concepts:
  - "[[工具注册表]]"
  - "[[工具执行]]"
  - "[[工具池]]"
  - "[[工具调用]]"
  - "[[Provider]]"
  - "[[多模型支持]]"
  - "[[模型路由]]"

related_entities:
  - "[[Claude_Code]]"
  - "[[Hermes_Agent]]"

related_sources:
  - "[[sources/Claude_Code_vs_Hermes_Agent_核心循环对比]]"

---

# Claude Code vs Hermes Agent 工具系统与多模型适配机制

> 来源：Hermes Agent 架构分析 (02, 03)

## 核心摘要

本文对比 Claude Code 与 Hermes Agent 在工具系统和多模型适配两个维度的架构差异。

## 关键观点

### 1. 工具注册与执行机制

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 工具数量 | 30+ 内置 | 可配置 |
| 工具接口 | 50+ 方法/属性 | 简化接口 |
| 执行管线 | Hook 机制 | 直接调用 |
| Schema | Zod + JSON Schema | Python 类型 |

### 2. 多 Provider 适配机制

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| Provider 数量 | 4（Anthropic 协议） | 20+（4 种协议） |
| 抽象层 | 无（直接 SDK） | ProviderTransport ABC |
| 模型范围 | 仅 Claude 系列 | Claude/GPT/Gemini/DeepSeek 等 |
| 流式实现 | 1 种 | 4 种 |
| 费用数据源 | 硬编码 | 多源动态 |

### 3. 核心差异

- **Claude Code**：追求极致性能和官方支持，直接调用 Anthropic SDK
- **Hermes Agent**：追求灵活性和多模型支持，通过抽象层适配多种 Provider

## 证据摘录

> Claude Code 的 Tool 类型定义极为丰富，包含 50+ 方法/属性，覆盖身份标识、Schema 定义、执行逻辑、生命周期管理、UI 渲染、结果映射和行为控制等全生命周期。

> Claude Code 采用"零抽象、直接 SDK 调用"策略；Hermes Agent 采用"抽象基类 + 注册表"策略。

## 相关概念

- [[工具注册表]]：工具的定义和注册
- [[工具池]]：可用工具的集合
- [[工具调用]]：LLM 生成工具调用执行实际操作
- [[Provider]]：模型提供商

## 相关实体

- [[Claude_Code]]
- [[Hermes_Agent]]

## 相关来源

- [[sources/Claude_Code_vs_Hermes_Agent_核心循环对比]]