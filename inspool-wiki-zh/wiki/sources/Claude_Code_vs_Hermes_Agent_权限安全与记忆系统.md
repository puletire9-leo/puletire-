---
type: source
status: pending_review
topic: Claude Code vs Hermes Agent 机制对比
updated: 2026-05-06
raw_note: ../raw/unprocessed/Hermes Agent 架构分析/04-permission-security-system.md
external_url: 

related_concepts:
  - "[[权限安全]]"
  - "[[三层权限规则]]"
  - "[[权限模式]]"
  - "[[权限确认]]"
  - "[[权限对话框]]"
  - "[[Bash安全]]"
  - "[[沙箱隔离]]"

related_entities:
  - "[[Claude_Code]]"
  - "[[Hermes_Agent]]"

related_sources:
  - "[[sources/Claude_Code_vs_Hermes_Agent_核心循环对比]]"

---

# Claude Code vs Hermes Agent 权限安全与可插拔记忆系统

> 来源：Hermes Agent 架构分析 (04, 05)

## 核心摘要

本文对比 Claude Code 与 Hermes Agent 在权限安全系统和可插拔记忆系统两个维度的架构差异。

## 关键观点

### 1. 权限安全系统（10 层安全架构）

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 安全层数 | 10 层 | 10 层 |
| 权限模式 | Ask/Auto/Bypass | 审批流程 |
| 危险检测 | 命令级别 | Prompt 注入检测 |
| 文件保护 | .gitignore 类规则 | 路径过滤 |

### 2. 可插拔记忆系统

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 架构 | 文件系统 + 工具 | MemoryManager 编排器 |
| Provider | 内置 | 6+ 种 Provider |
| 存储 | 简单文件 | SQLite/FTS5/向量/图谱 |
| 工具暴露 | 显式工具 | 自动注入 |

### 3. 核心差异

- **Claude Code**：三层权限规则 + 自动压缩
- **Hermes Agent**：可插拔记忆 + 多Provider架构

## 证据摘录

> AI Agent 拥有执行 shell 命令、读写文件、访问网络的能力，一旦被恶意 prompt 注入或模型幻觉驱动，可能造成不可逆的破坏。权限安全系统是 Agent 框架的最后一道防线。

> Hermes Agent 采用 MemoryManager 编排器 + MemoryProvider 抽象接口，支持 6+ 种记忆 Provider。

## 相关概念

- [[权限安全]]：确保 LLM 能做事但不能做坏事
- [[三层权限规则]]：Always Allow/Deny/Ask 权限系统
- [[沙箱隔离]]：工具执行时的安全隔离

## 相关实体

- [[Claude_Code]]
- [[Hermes_Agent]]

## 相关来源

- [[sources/Claude_Code_vs_Hermes_Agent_核心循环对比]]