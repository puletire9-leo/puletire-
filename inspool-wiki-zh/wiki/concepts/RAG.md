---
type: concept
status: pending_review
topic: AI 技术
updated: 2026-05-05

supports:
  - "[[sources/Claude_三层记忆系统]]"

contradicts: []

related_concepts:
  - "[[知识库]]"
  - "[[向量数据库]]"
  - "[[长期记忆]]"

related_entities:
  - "[[Pinecone]]"
  - "[[Obsidian]]"
  - "[[Firecrawl]]"

related_sources:
  - "[[sources/Claude_三层记忆系统]]"

---

# RAG

定义：检索增强生成（Retrieval-Augmented Generation），一种让 AI 访问外部知识库的技术方案。

## 核心机制

RAG 结合检索系统和生成模型：
1. 从知识库中检索相关信息
2. 将检索结果作为上下文注入 prompt
3. 生成更准确的回答

## RAG 工作流程

```
用户问题 → 向量检索 → 知识库查询 → 相关文档 → 注入上下文 → LLM 生成 → 最终回答
```

## 与记忆系统的关系

RAG 是长期记忆的技术基础：
- [[向量数据库]] 提供语义搜索能力
- [[知识库]] 存储结构化信息
- [[长期记忆]] 通过 RAG 实现跨会话检索

## 支持证据

见 [[sources/Claude_三层记忆系统]]

## 相关概念

- [[知识库]]：RAG 检索的知识来源
- [[向量数据库]]：RAG 的底层技术
- [[长期记忆]]：RAG 的应用场景

## 相关实体

- [[Pinecone]]：RAG 常用向量数据库
- [[Obsidian]]：可作为本地 RAG 工具
- [[Firecrawl]]：RAG 数据来源

## 相关来源

- [[sources/Claude_三层记忆系统]]