---
type: concept
status: pending_review
topic: AI 记忆系统
updated: 2026-05-06

supports:
  - "[[sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统]]"

contradicts: []

related_concepts:
  - "[[可插拔记忆系统]]"
  - "[[Provider]]"

related_entities:
  - "[[Hermes_Agent]]"

related_sources:
  - "[[sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统]]"

---

# MemoryProvider

定义：可插拔记忆系统的存储后端抽象接口。

## 核心机制

MemoryProvider 是记忆系统的抽象层，定义了存储后端的统一接口：
- `get()` — 获取记忆
- `set()` — 保存记忆
- `delete()` — 删除记忆
- `search()` — 搜索记忆

## 内置 Provider 类型

### 1. BuiltinMemoryProvider
基础内置记忆实现

### 2. Holographic Provider
- **技术**：SQLite + FTS5 + HRR（层次化路由检索）
- **用途**：语义检索

### 3. Honcho Provider
- **技术**：用户建模
- **用途**：学习用户偏好

### 4. Mem0 Provider
- **技术**：向量检索
- **用途**：语义记忆存储

### 5. Hindsight Provider
- **技术**：知识图谱
- **用途**：关系记忆

## 支持证据

见 [[sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统]]

## 相关概念

- [[可插拔记忆系统]]：完整架构
- [[Provider]]：模型提供商（类比）

## 相关实体

- [[Hermes_Agent]]

## 相关来源

- [[sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统]]