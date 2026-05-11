# Raw 索引

本页用于记录 `inspool-wiki-zh/raw/` 的处理队列与已处理记录。

这是流程视图，不是内容索引。内容导航请看 `inspool-wiki-zh/wiki/index.md`。

说明：默认处理单位不是固定“一篇”，而是一个 ingest 单元。该单元可以是单篇文件，也可以是一组明确相关的文件。

## 队列概览

- 未处理：7
- 待确认：5
- 已处理：12
- 最新完成：Claude Code vs Hermes Agent 权限安全与可插拔记忆系统 (2026-05-06)

## 未处理素材

- Hermes Agent 架构分析/06-context-compression-system.md
- Hermes Agent 架构分析/07-sub-agent-orchestration.md
- Hermes Agent 架构分析/08-multi-platform-gateway.md
- Hermes Agent 架构分析/09-skills-system.md
- Hermes Agent 架构分析/10-vcr-recording-playback.md
- Hermes Agent 架构分析/hermes-agent-core-mechanisms (1).md
- Hermes Agent 架构分析/claude-code-vs-hermes-source-comparison.md

## 待确认素材

- Claude 三层记忆系统 (2026-05-05) → [[sources/Claude_三层记忆系统]]
- Hermes Agent 架构分析/02-tool-registry-and-execution.md (2026-05-05) → [[sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配]]
- Hermes Agent 架构分析/03-multi-provider-adapter.md (2026-05-05) → [[sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配]]
- Hermes Agent 架构分析/04-permission-security-system.md (2026-05-06) → [[sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统]]
- Hermes Agent 架构分析/05-pluggable-memory-system.md (2026-05-06) → [[sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统]]

## 已处理素材

- Hermes Agent 架构分析/01-agent-core-loop.md (2026-04-28) → [[sources/Claude_Code_vs_Hermes_Agent_核心循环对比]]

## 已处理素材

- permission-dialog-flow.md (2026-04-26) → [[sources/权限确认对话框流程]]
- claude-code-tool-use-mechanism.md (2026-04-26) → [[sources/Claude_Code_工具调用机制]]
- claude-code-state-persistence-mechanism.md (2026-04-26) → [[sources/Claude_Code_状态持久化机制]]
- claude-code-permission-security-mechanism.md (2026-04-26) → [[sources/Claude_Code_权限安全机制]]
- claude-code-multi-agent-mechanism.md (2026-04-26) → [[sources/Claude_Code_多智能体机制]]
- claude-code-mcp-protocol-mechanism.md (2026-04-26) → [[sources/Claude_Code_MCP_协议机制]]
- claude-code-context-management-report.md (2026-04-26) → [[sources/Claude_Code_上下文管理机制]]
- claude-code-8-mechanisms .md (2026-04-26) → [[sources/Claude_Code_八大核心机制]]
- claude-code-feature-gate-and-hints.md (2026-04-26) → [[sources/Claude_Code_Feature_Gate_与_Hints]]
- claude-code-harness-analysis.md (2026-04-26) → [[sources/Claude_Code_Harness_深度解析]]
- 安全存储模块笔记.md (2026-04-24) → [[sources/安全存储模块学习笔记]]

## 维护规则

- 新素材进入 `unprocessed/`
- 每次 ingest 默认只处理一个 ingest 单元
- ingest 成功后先标记为 `pending_review`
- 只有用户确认后，才迁移到 `processed/`
- 如果 raw 文件正文未动，只更新了流程元数据，这仍然视为原始资料层
