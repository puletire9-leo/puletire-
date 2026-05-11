---
type: entity
status: pending_review
topic: 本地知识管理工具
updated: 2026-05-05

supports:
  - "[[sources/Claude_三层记忆系统]]"

contradicts: []

related_concepts:
  - "[[知识库]]"
  - "[[RAG]]"
  - "[[长期记忆]]"

related_entities:
  - "[[Pinecone]]"

related_sources:
  - "[[sources/Claude_三层记忆系统]]"

---

# Obsidian

一句话定义：本地 Markdown 知识管理工具，可替代复杂 RAG 系统。

## 背景

Obsidian 是一款流行的双向链接笔记软件，被推荐作为长期记忆系统的本地替代方案。

## 关键属性

- **类型**：本地知识管理工具
- **核心能力**：双向链接、节点图谱、反向链接追踪
- **优点**：可手动读写、可查看策略和节点图谱

## 与 Pinecone 对比

| 特性 | Obsidian | Pinecone |
|------|----------|---------|
| 数据存储 | 本地文件 | 云端向量 |
| 搜索方式 | 关键词/语义 | 语义向量 |
| 图谱查看 | 原生支持 | 需额外配置 |
| 手动管理 | 支持 | 不支持 |

## 支持证据

> Obsidian 可手动读写记忆，可查看策略、节点图谱和反向链接。— 见 [[sources/Claude_三层记忆系统]]

## 相关概念

- [[知识库]]：存储在 Obsidian 中的专家知识
- [[长期记忆]]：Obsidian 作为长期记忆的实施方案

## 相关来源

- [[sources/Claude_三层记忆系统]]