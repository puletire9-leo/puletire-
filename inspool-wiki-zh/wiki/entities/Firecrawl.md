---
type: entity
status: pending_review
topic: 深度网页爬取工具
updated: 2026-05-05

supports:
  - "[[sources/Claude_三层记忆系统]]"

contradicts: []

related_concepts:
  - "[[RAG]]"
  - "[[知识库]]"

related_entities:
  - "[[NotebookLM]]"
  - "[[Pinecone]]"
  - "[[Claude_Code]]"

related_sources:
  - "[[sources/Claude_三层记忆系统]]"

---

# Firecrawl

一句话定义：深度网页爬取工具，用于研究特定主题并获取结构化数据。

## 背景

Firecrawl 是一个强大的网页爬取工具，可深度抓取网页内容，被推荐用于构建知识库的信息来源。

## 关键属性

- **类型**：网页爬取工具
- **核心能力**：深度爬取、结构化提取
- **优势**：省 80% 成本，让 AI 高效获取准确信息

## Claude Code 集成方法

1. 拿到 Firecrawl API Key
2. 在 Claude Code 中打开连接器 → 点击加号 → 添加自定义连接器
3. 输入 Firecrawl Remote MCP Server → 填入 API Key

## 支持证据

> 深度网页爬取工具，用于研究特定主题。让 AI 更高效获取准确信息，省 80% 成本。— 见 [[sources/Claude_三层记忆系统]]

## 相关概念

- [[RAG]]：Firecrawl 抓取的数据可用于 RAG 系统
- [[知识库]]：Firecrawl 构建知识库的原始数据来源

## 相关实体

- [[Claude_Code]]：Firecrawl 可通过 MCP 集成到 Claude Code

## 相关来源

- [[sources/Claude_三层记忆系统]]