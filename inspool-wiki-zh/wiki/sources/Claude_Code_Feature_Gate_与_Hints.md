---
title: Claude Code Feature Gate 与 Hints 侧信道机制深度解析
type: source
source_type: 源码分析
created_at: 2026-04-26
processed_from: raw/processed/claude code 架构分析/claude-code-feature-gate-and-hints.md
raw_note: raw/processed/claude code 架构分析/claude-code-feature-gate-and-hints.md
processing_status: processed
related_concepts:
  - 死代码消除
  - 消融实验
  - Hints侧信道
related_entities:
  - Feature_Gate
  - GrowthBook
---

# Claude Code Feature Gate 与 Hints 侧信道机制深度解析

**分析时间**: 2026-04-22
**来源**: [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 来源信息

- **源码项目**: claude-code-haha
- **原始文件**: `raw/unprocessed/claude code 架构分析/claude-code-feature-gate-and-hints.md`

---

## 核心摘要

### Feature Gate 机制

Claude Code 需要同时支持内部版(ant)和外部版、不同功能实验、A/B 测试、产品分层等，需要一套灵活的功能开关系统。

**双层门控架构**：
- **第一层**: `feature()` — 编译时死代码消除 (DCE)，来自 bun:bundle
- **第二层**: 运行时动态控制，远程配置

**关键特性**：
- 编译时 DCE：未启用的功能在编译阶段完全移除，零运行时开销
- GrowthBook 远程配置：环境变量优先，确保评估测试行为确定性

**控制的功能**：
- WEB_BROWSER_TOOL、WORKFLOW_SCRIPTS、COORDINATOR_MODE
- PROACTIVE / KAIROS、AGENT_TRIGGERS、HISTORY_SNIP
- CONTEXT_COLLAPSE、REACTIVE_COMPACT、VOICE_MODE
- BRIDGE_MODE、DAEMON、ULTRAPLAN、TORCH
- UDS_INBOX、FORK_SUBAGENT、BUDDY、MCP_SKILLS

### Hints 侧信道机制

工具和 Harness 需要向用户传递信息（如安装提示），但这些信息不应被 LLM 看到。

**工作原理**：
1. 子进程在 stderr 输出 `<claude-code-hint />` 标签
2. Harness 扫描工具输出，检测并拦截
3. 标签被剥离，不会进入 mutableMessages

**设计要点**：
- 模型不可见：Hints 标签在输出到达模型之前被剥离
- 用户可见：Claude Code 解析标签后向用户展示
- 侧信道：Harness 独有的通信通道，不经过 LLM

---

## 关键观点

### 1. 编译时 DCE

使用 `feature()` 函数（来自 bun:bundle），未启用的功能在编译阶段被完全移除：

```typescript
const WebBrowserTool = feature('WEB_BROWSER_TOOL')
  ? require('./tools/WebBrowserTool/WebBrowserTool.js').WebBrowserTool
  : null  // ← 编译时完全移除
```

### 2. 消融实验

系统性地关闭各个功能模块，评估每个功能对整体表现的贡献：

```typescript
if (feature('ABLATION_BASELINE') && process.env.CLAUDE_CODE_ABLATION_BASELINE) {
  for (const k of ['CLAUDE_CODE_SIMPLE', 'CLAUDE_CODE_DISABLE_THINKING', ...]) {
    process.env[k] ??= '1';
  }
}
```

### 3. GrowthBook 远程配置

通过 GrowthBook 远程配置控制 feature flag，环境变量优先确保评估测试行为确定性。

### 4. Hints 侧信道协议

```typescript
// src/utils/claudeCodeHints.ts
// Harness-only side channel: CLI 和 SDK 可以在 stderr 中输出
// <claude-code-hint /> 标签，Harness 扫描工具输出中的这些标签，
// 在输出到达模型之前将其剥离。
```

---

## 关键源码

| 文件 | 功能 |
|------|------|
| `src/entrypoints/cli.tsx` | 消融实验入口 |
| `src/services/analytics/growthbook.ts` | GrowthBook Feature Flags |
| `src/utils/claudeCodeHints.ts` | Hints 侧信道协议实现 |

---

## 可抽取的概念

- [[Feature Gate]]
- [[死代码消除]]
- [[GrowthBook]]
- [[Hints侧信道]]
- [[消融实验]]

## 待确认问题

- GrowthBook 具体配置方式
- 实际生产环境的 feature flag 开关记录