---
type: concept
status: pending_review
topic: AI 模型
updated: 2026-05-05

supports:
  - "[[sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配]]"

contradicts: []

related_concepts:
  - "[[模型路由]]"
  - "[[多模型支持]]"
  - "[[自动降级机制]]"

related_entities:
  - "[[Claude_Code]]"
  - "[[Hermes_Agent]]"

related_sources:
  - "[[sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配]]"

---

# Provider

定义：为 AI Agent 提供模型 API 调用能力的外部服务提供商。

## 核心机制

Provider 是 AI Agent 与外部模型服务之间的抽象层，负责：
- API 连接管理
- 模型调用
- 响应处理
- 错误处理

## Claude Code 的 Provider

- **数量**：4 个（均为 Anthropic 协议）
- **特点**：零抽象，直接 SDK 调用
- **支持模型**：Claude 系列

## Hermes Agent 的 Provider

- **数量**：20+ 个（4 种协议）
- **特点**：抽象基类 + 注册表
- **支持模型**：Claude / GPT / Gemini / DeepSeek / Qwen / Llama / Grok / Kimi / GLM / MiniMax / Nova 等

## 对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| Provider 数量 | 4 | 20+ |
| 抽象层 | 无 | ProviderTransport ABC |
| 协议 | Anthropic | 4 种协议 |

## 支持证据

见 [[sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配]]

## 相关概念

- [[模型路由]]：模型选择和切换
- [[多模型支持]]：多 Provider 支持
- [[自动降级机制]]：Provider 失败时自动切换

## 相关实体

- [[Claude_Code]]
- [[Hermes_Agent]]

## 相关来源

- [[sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配]]