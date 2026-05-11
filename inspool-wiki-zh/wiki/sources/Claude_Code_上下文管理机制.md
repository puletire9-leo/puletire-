---
title: Claude Code 上下文管理机制深度分析报告
type: source
source_type: 源码分析
created_at: 2026-04-26
processed_from: raw/processed/claude code 架构分析/claude-code-context-management-report.md
raw_note: raw/processed/claude code 架构分析/claude-code-context-management-report.md
processing_status: processed
related_concepts:
  - 上下文管理
  - 上下文压缩
  - mutableMessages
  - 上下文窗口
  - 自动压缩
related_entities: []
---

# Claude Code 上下文管理机制深度分析报告

**分析时间**: 2026-04-22
**来源**: [claude-code-haha](https://github.com/shwann/claude-code-haha)（Claude Code 泄露源码修复版）的源码级分析

---

## 来源信息

- **源码项目**: claude-code-haha
- **原始文件**: `raw/unprocessed/claude code 架构分析/claude-code-context-management-report.md`

---

## 核心摘要

LLM 是无状态纯函数 `f(context) → token`，没有任何内部记忆。"多轮对话"完全是 Harness 的功劳。

Claude Code 的上下文管理核心：
- **mutableMessages**: 全部"记忆"就是一个 JS 数组
- **5级压缩策略**: Snip Compact、Microcompact、Context Collapse、Auto Compact、Reactive Compact
- **上下文窗口**: 200K tokens，固定开销 ≈23K tokens

---

## 关键观点

### 1. 上下文窗口组成

```
┌──────────────────────────────────────────────────┐
│  Context Window (200K tokens)                     │
│  ┌────────────┐ ┌────────────┐ ┌──────────────┐ │
│  │ System     │ │ Tool Defs  │ │ Conversation │ │
│  │ Prompt     │ │ 30+ 工具   │ │ History       │ │
│  │ ≈8K tokens │ │ ≈15K tok  │ │ 0~170K+ tok  │ │
│  └────────────┘ └────────────┘ └──────────────┘ │
│  固定开销: ≈23K tokens (每轮必带)                 │
└──────────────────────────────────────────────────┘
```

### 2. 五级压缩策略

- **Level 1: Snip Compact** — 历史裁剪
- **Level 2: Microcompact** — Cached (API cache_edits) + Time-Based (>60分钟替换为占位符)
- **Level 3: Context Collapse** — 折叠消息为紧凑表示
- **Level 4: Auto Compact** ★ 最主要 — 触发阈值: contextWindow - 20K(reserved) - 13K(buffer)
- **Level 5: Reactive Compact** — API 返回 413 错误时紧急压缩重试

### 3. 上下文组装管线

```typescript
messages = getMessagesAfterCompactBoundary(messages)  // 1. 取压缩边界后的消息
messages = applyToolResultBudget(messages)             // 2. 限制工具结果大小
messages = snipCompactIfNeeded(messages)               // 3. Snip 裁剪
messages = microCompact(messages)                      // 4. 微型压缩
messages = contextCollapse(messages)                   // 5. 上下文折叠
messages = prependUserContext(messages, userContext)    // 6. 注入用户上下文
systemPrompt = appendSystemContext(systemPrompt, ctx)   // 7. 追加系统上下文
```

---

## 关键源码

| 文件 | 功能 |
|------|------|
| `src/QueryEngine.ts` | `mutableMessages` 数组持有者 |
| `src/query.ts` | 查询循环，上下文组装主逻辑 |
| `src/services/compact/autoCompact.ts` | 主动式自动压缩 |
| `src/services/compact/microCompact.ts` | 微型压缩 |
| `src/services/compact/compact.ts` | 压缩核心（LLM 总结） |
| `src/services/compact/prompt.ts` | 压缩提示词（9 部分总结） |

---

## 可抽取的概念

- [[上下文管理]]
- [[上下文压缩]]
- [[mutableMessages]]
- [[上下文窗口]]
- [[自动压缩]]

## 待确认问题

- 具体压缩算法的性能开销
- 多轮对话中不同压缩策略的选择逻辑