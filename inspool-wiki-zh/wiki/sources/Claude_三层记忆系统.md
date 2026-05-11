---
type: source
status: pending_review
updated: 2026-05-05
topic: AI 记忆系统架构
raw_note: ../raw/unprocessed/claude-memory-system-guide.md
external_url: 

related_concepts:
  - "[[短期记忆]]"
  - "[[中期记忆]]"
  - "[[长期记忆]]"
  - "[[知识库]]"
  - "[[RAG]]"
  - "[[向量数据库]]"

related_entities:
  - "[[Pinecone]]"
  - "[[Obsidian]]"
  - "[[NotebookLM]]"
  - "[[Firecrawl]]"
  - "[[Claude_Code]]"

related_sources: []

---

# Claude 三层记忆系统

> 来源：YouTube 视频字幕整理，作者 Jack Roberts

## 核心摘要

该文档介绍了一套跨应用的 AI "第二大脑"搭建方法论，通过三层记忆系统（短期、中期、长期）实现上下文连续性。

## 关键观点

### 1. 优秀记忆系统的四个标准
1. 记住一切对话 — 记住每次有意义的交流，并能随时提取查阅
2. 可随时修改 — 能修改重要信息（如关注策略 B），并忽略旧信息
3. 跨平台统一 — 无论在 Claude、ChatGPT 还是其他平台，都需要一个中央记忆系统
4. 上下文注入 — 每个回答都应自动获取历史上下文

### 2. 三层记忆架构

| 层级 | 名称 | 本质 | 实现方式 |
|------|------|------|----------|
| 第一层 | 短期记忆 | 身份操作手册 | Claude 自定义指令 / CLAUDE.md (全局) |
| 第二层 | 中期记忆 | 项目文件夹 | 每个项目一个 CLAUDE.md + memory/ |
| 第三层 | 长期记忆 | 知识库 | 存档层 + 知识层 |

### 3. 长期记忆工具对比

| 工具 | 适用场景 |
|------|----------|
| Pinecone | 大规模搜索、可扩展、跨平台 |
| Obsidian | 可读文件、手动管理、查看节点图谱 |

## 证据摘录

> 记忆不是保险库，而是一种导入机制。每次 prompt 都会静默地从你的信息站里提取内容。— Jack Roberts

> 优秀记忆系统的四个标准：记住一切对话、可随时修改、跨平台统一、上下文注入。

## 与现有 Wiki 的连接

本来源与现有的 [[Claude_Code_上下文管理机制]] 在上下文管理层面有关联，但侧重点不同：
- 现有文档侧重 Claude Code 内部机制
- 本来源侧重用户自定义的跨会话记忆系统

## 待确认问题

- 该方法论在团队协作场景下的适用性
- Pinecone 与 Obsidian 混合使用的最佳实践

## 相关来源

- 待对比 [[Claude_Code_状态持久化机制]]