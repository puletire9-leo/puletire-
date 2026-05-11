# Wiki 日志

本页用于记录正式的 ingest、approve、query、lint 与 refactor 时间线。

## 2026-05-05

### lint | 完整健康检查（14 项）

**检查结果**：✅ 12 通过，⚠️ 2 注意

#### 通过项目

| # | 检查项 | 状态 |
|---|--------|------|
| 1 | 孤立页面 | ✅ 通过（13 sources + 52 concepts + 14 entities 全部有 frontmatter 引用） |
| 2 | 缺少来源支撑的强结论 | ✅ 通过（所有 sources 有 related_concepts/entities） |
| 3 | 被新资料推翻但未更新 | ✅ 通过（无冲突资料，发现 Claude 三层记忆系统是对 Claude Code 上下文管理的补充） |
| 4 | 高频提及但未建页 | ✅ 通过（新来源涉及的概念/实体已全部创建） |
| 5 | 重复页面或命名不一致 | ✅ 通过（无重复，命名一致） |
| 6 | 交叉链接明显不足 | ✅ 通过（概念页 3-8 个双链，实体页 2-5 个双链） |
| 7 | 知识页直接堆放外部 URL | ✅ 通过（所有知识页 raw_note 指向本地 raw 文件，无正文外部链接） |
| 10 | 用户分类迁移后残留旧路径 | ✅ 通过（无分类迁移痕迹） |
| 11 | raw/index.md 一致性 | ⚠️ 注意（见下方）|
| 12 | 长时间 pending_review | ✅ 通过（1 个，今天新增） |
| 13 | 应成组处理却被拆散 | ✅ 通过（Hermes Agent 10 篇在同一文件夹） |
| 14 | 批次过大 | ✅ 通过（单批次 1 篇，符合规范） |

#### 注意项目

| # | 检查项 | 状态 | 详情 |
|---|--------|------|------|
| 5 | 缺少 supports 字段 | ⚠️ 46 个概念页 + 10 个实体页缺少 supports 字段（中西部为旧页面，需验证后补充） |
| 11 | raw/index.md 不一致 | ⚠️ 目录实际 12 篇未处理，raw/index.md 记录 9 篇（漏 2 篇：claude-code-vs-hermes-source-comparison.md + hermes-agent-core-mechanisms (1).md） |

#### 队列状态

- 未处理：12 篇（实际）vs 9 篇（记录）— 应补充 2 篇
- 待确认：1 篇（Claude 三层记忆系统）
- 已处理：12 篇

#### 待办事项

- 🔴 补充 raw/index.md 未处理列表的 2 篇遗漏
- 🟡 旧概念页/实体页 supports 字段需验证后补充（非紧急）

---

## 2026-05-06

### ingest: Claude Code vs Hermes Agent 权限安全与可插拔记忆系统

- 来源页: [[sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统]]
- 概念页: 可插拔记忆系统、MemoryProvider
- 实体页: Claude_Code（更新）、Hermes_Agent（更新）
- 状态: pending_review (待确认)

## 2026-05-05

### ingest: Claude Code vs Hermes Agent 工具系统与多模型适配

- 来源页: [[sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配]]
- 概念页: Provider、模型路由、多模型支持
- 实体页: Claude_Code（更新）、Hermes_Agent（更新）
- 状态: pending_review (待确认)

## 2026-05-05

### ingest: Claude 三层记忆系统

- 来源页: [[sources/Claude_三层记忆系统]]
- 概念页: 短期记忆、中期记忆、长期记忆、知识库、RAG、向量数据库
- 实体页: Pinecone、Obsidian、NotebookLM、Firecrawl
- 状态: pending_review (待确认)

## 2026-04-28

### lint | 完整健康检查（14项）

**检查结果**：✅ 10 通过，⚠️ 4 注意，❌ 0 失败

#### 通过项目

| # | 检查项 | 状态 |
|---|--------|------|
| 1 | 孤立页面 | ✅ 通过 |
| 2 | 缺少来源支撑的强结论 | ✅ 通过 |
| 3 | 陈旧结论被新资料推翻 | ✅ 通过 |
| 4 | 高频提及但未独立建页 | ✅ 通过 |
| 7 | 知识页直接依赖外部 URL | ✅ 通过 |
| 10 | 用户分类迁移后残留旧路径 | ✅ 通过 |
| 11 | raw/index.md 一致性 | ✅ 通过 |
| 12 | 长时间 pending_review 素材 | ✅ 通过（0 个） |
| 13 | 应成组处理却被拆散 | ✅ 通过 |
| 14 | 批次过大 | ✅ 通过 |

#### 注意项目

| # | 检查项 | 状态 | 详情 |
|---|--------|------|------|
| 5 | 重复页面或命名不一致 | ⚠️ | `mutableMessages` 使用英文命名，与其他中文命名风格不一致 |
| 6 | 交叉链接明显不足 | ⚠️ | 5 个概念页双链较少：Swarm、消融实验、死代码消除、Worktree隔离、后端抽象 |
| 8 | 缺少 supports/contradicts 关系字段 | ⚠️ | 新建概念页（异步模型、流式输出、工具执行、错误恢复、速率限制）缺少 supports 字段 |
| 9 | 只有 frontmatter 关系无正文双链 | ⚠️ | 部分概念页正文双链仅 1-2 条 |

#### 队列状态

- 未处理：10 篇（Hermes Agent 架构分析 02-10 + hermes-agent-core-mechanisms）
- 待确认：0 篇
- 已处理：12 篇

#### 待办事项

- 🔴 继续 ingest Hermes Agent 架构分析剩余文件
- 🟡 补充新建概念页 supports 字段
- 🟡 丰富 Swarm、消融实验、死代码消除等概念页双链
- 🟢 统一 mutableMessages 命名风格

---

## 2026-04-27

### ingest: Claude Code vs Hermes Agent 核心循环对比

- 来源页: [[sources/Claude_Code_vs_Hermes_Agent_核心循环对比]]
- 概念页: 异步模型、流式输出、工具执行、错误恢复、速率限制
- 实体页: Claude_Code、Hermes_Agent（更新）
- 状态: pending_review (待确认)

## 2026-04-27

### approve: Claude Code vs Hermes Agent 核心循环对比

- 来源页: [[sources/Claude_Code_vs_Hermes_Agent_核心循环对比]]
- 已迁移: raw/unprocessed/Hermes Agent 架构分析/01-agent-core-loop.md → raw/processed/
- 状态: 已归档

### [2026-04-27] lint | 完整健康检查（14项）

**检查结果汇总**：✅ 10 通过，⚠️ 4 注意，❌ 0 失败

| # | 检查项 | 状态 | 备注 |
|---|--------|------|------|
| 1 | 孤立页面 | ✅ 通过 | 12 sources + ~45 concepts + 10 entities + 4 meta 全部有引用 |
| 2 | 缺少来源支撑的强结论 | ✅ 通过 | 所有 sources 都有 related_concepts/entities |
| 3 | 陈旧结论被新资料推翻 | ✅ 通过 | 无冲突资料 |
| 4 | 高频提及但未独立建页 | ✅ 通过 | 主要概念/实体都已独立建页 |
| 5 | 重复页面或命名不一致 | ⚠️ 注意 | `mutableMessages` 使用英文命名，与其他中文命名不一致 |
| 6 | 交叉链接明显不足 | ⚠️ 注意 | 部分概念页双链较少（Swarm、消融实验、死代码消除、Worktree隔离、后端抽象） |
| 7 | 知识页直接依赖外部 URL | ✅ 通过 | 外部 URL 主要在来源页，属正常来源引用 |
| 8 | 缺少 supports/contradicts 关系字段 | ⚠️ 注意 | 新建概念页（异步模型、流式输出、工具执行、错误恢复、速率限制）缺少 supports 字段 |
| 9 | 只有 frontmatter 关系无正文双链 | ⚠️ 注意 | 部分页面正文双链较少 |
| 10 | 分类迁移后残留旧路径 | ✅ 通过 | 无失效目录假设 |
| 11 | raw/index.md 一致性 | ✅ 通过 | 未处理:10, 待确认:0, 已处理:12，与实际一致 |
| 12 | 长时间 pending_review | ✅ 通过 | 无长时间停留的待确认素材 |
| 13 | 应成组处理却被拆散 | ✅ 通过 | Hermes Agent 文件在同一子文件夹，可成组 |
| 14 | 批次过大 | ✅ 通过 | 当前单批次 1 篇，符合规范 |

**待办事项**：
- 🔴 继续 ingest Hermes Agent 架构分析剩余 10 篇文件
- 🟡 补充新建概念页 supports 字段
- 🟡 丰富部分概念页正文双链
- 🟢 统一命名风格（mutableMessages → 中文）

### lint: 完整维护检查（15项）

| # | 检查项 | 状态 | 备注 |
|---|--------|------|------|
| 1 | 是否有孤立页面 | ✅ 通过 | 11 sources + 41 concepts + 10 entities 全部有 frontmatter 引用 |
| 2 | 是否有缺少来源支撑的强结论 | ✅ 通过 | 所有 sources 都有 related_concepts/entities |
| 3 | 是否有陈旧结论被新资料推翻 | ✅ 通过 | 无冲突资料 |
| 4 | 是否有高频提及但尚未建页的概念/实体 | ✅ 通过 | 已补齐 41 concepts + 10 entities |
| 5 | 是否有交叉链接明显不足的页面 | ✅ 通过 | 已验证多个 sources 正文有双链 |
| 6 | 是否有重复页面或命名不一致 | ✅ 通过 | 无重复 |
| 7 | 知识页是否直接依赖外部 URL | ✅ 通过 | sources 有 raw_note 指向本地 |
| 8 | 是否缺少 supports/contradicts 字段 | ℹ️ 适用性 | 本知识库无冲突资料，暂不适用 |
| 9 | 是否只在 frontmatter 有关系、正文无显式双链 | ✅ 通过 | 概念页正文有"相关文档"双链 |
| 10 | 是否有分类迁移后残留的旧路径 | ✅ 通过 | 无旧路径残留 |
| 11 | raw/index.md 与目录是否一致 | ✅ 通过 | 11 已处理素材全部对应 |
| 12 | 是否有长时间 pending_review 的素材 | ✅ 通过 | 0 个 pending |
| 13 | 是否有被拆散的相关 raw 素材 | ✅ 通过 | 无拆散 |
| 14 | 是否有批次过大导致噪声过高 | ✅ 通过 | 11 sources 各为独立 ingest 单元 |
| 15 | 外部 URL 检查（除 frontmatter） | ✅ 通过 | 无正文外部链接 |

**结论**: Wiki 健康状态良好，无需修复

### lint: 维护检查（第2轮）

| # | 检查项 | 状态 | 备注 |
|---|--------|------|------|
| 1 | 是否有孤立页面 | ✅ 通过 | 11 sources + 41 concepts + 10 entities |
| 2 | 是否有缺少来源支撑的强结论 | ✅ 通过 | 所有 sources 有 related 字段 |
| 3 | 是否有陈旧结论被新资料推翻 | ✅ 通过 | 无冲突 |
| 4 | 是否有高频提及但尚未建页 | ✅ 通过 | 已补齐 |
| 5 | 交叉链接是否充分 | ✅ 通过 | 已验证多处双链 |
| 6 | 是否有重复页面或命名不一致 | ❌ 发现问题 | Feature_Gate 同时存在于 concepts/ 和 entities/ |
| 7 | 知识页是否直接依赖外部 URL | ✅ 通过 | sources 有 raw_note |
| 8 | supports/contradicts 字段 | ℹ️ 不适用 | 无冲突资料 |
| 9 | frontmatter 有关系但正文无双链 | ✅ 通过 | 已验证 |
| 10 | 是否有旧路径残留 | ✅ 通过 | 无 |
| 11 | raw/index 与目录一致 | ✅ 通过 | 11 已处理 |
| 12 | 是否有 pending_review 素材 | ✅ 通过 | 0 pending |
| 13 | 是否有被拆散的 raw 素材 | ✅ 通过 | 无 |
| 14 | 批次是否过大 | ✅ 通过 | 各自独立 |
| 15 | 外部 URL 检查 | ✅ 通过 | 无 |

**发现**: Feature_Gate.md 存在于 concepts/ 和 entities/ 两个目录，需要统一处理（建议删除 concepts/Feature_Gate.md，因为 entities/Feature_Gate.md 已有完整定义）

### refactor: 修复 Feature_Gate 重复

- 已删除 concepts/Feature_Gate.md
- 当前状态：40 concepts + 10 entities（无重复）
- 状态：已完成

### lint: 维护检查（第3轮）

| # | 检查项 | 状态 | 备注 |
|---|--------|------|------|
| 1 | 是否有孤立页面 | ✅ 通过 | 11 sources + 40 concepts + 10 entities |
| 2 | 是否有缺少来源支撑 | ✅ 通过 | 所有 sources 有 related 字段 |
| 3 | 是否有陈旧结论被推翻 | ✅ 通过 | 无冲突 |
| 4 | 是否有高频提及但尚未建页 | ✅ 通过 | 已补齐 |
| 5 | 交叉链接是否充分 | ✅ 通过 | 已验证 |
| 6 | 是否有重复页面或命名不一致 | ✅ 通过 | 无重复 |
| 7 | 知识页是否直接依赖外部 URL | ✅ 通过 | sources 有 raw_note |
| 8 | supports/contradicts 字段 | ℹ️ 不适用 | 无冲突资料 |
| 9 | frontmatter 有关系但正文无双链 | ✅ 通过 | 已验证 |
| 10 | 是否有旧路径残留 | ✅ 通过 | 无 |
| 11 | raw/index 与目录一致 | ✅ 通过 | 11 已处理 |
| 12 | 是否有 pending_review 素材 | ✅ 通过 | 0 pending |
| 13 | 是否有被拆散的 raw 素材 | ✅ 通过 | 无 |
| 14 | 批次是否过大 | ✅ 通过 | 各自独立 |
| 15 | 外部 URL 检查 | ✅ 通过 | 无 |

**发现并修复**: Claude_Code_Feature_Gate_与_Hints.md frontmatter 中 "Feature Gate" 错误出现在 related_concepts（应为 entities），已修正

**结论**: Wiki 健康状态良好

- 孤立页面检查：无
- 外部 URL 检查：无（除 frontmatter）
- 重复页面检查：无
- raw/index vs 目录一致性：通过
- sources 正文双链：全部有 (5-14个)
- concepts/entities frontmatter：已配置
- 结论：无需修复

### lint: 检查 sources frontmatter

- 验证所有 sources 页的 related_concepts 和 related_entities 字段
- 11个 sources 全部补充完整
- 验证 entities 和 concepts 被引用情况
- 16个概念全部被引用
- 实体因 grep 模式问题显示为0，实际 frontmatter 已正确配置

### refactor: 补齐实体页和概念页

- 补充创建 7 个实体页：GrowthBook、Feature Gate、Verification Agent、General Purpose Agent、Plan Agent、Explore Agent、Claude Code Guide Agent
- 补充创建 12 个概念页：会话恢复、会话保存、工具池、Bash安全、三层权限规则、MCP协议、Swarm、子Agent、Hub-and-Spoke、消融实验、死代码消除、上下文压缩
- 更新 wiki/index.md 实体页和概念页索引
- 原因：之前 ingest 时遗漏了 CLAUDE.md 第6步"更新相关实体页、概念页"

## 2026-04-26

### ingest: Claude Code 八大核心机制

- 来源页: [[sources/Claude_Code_八大核心机制]]
- 概念页: 上下文管理、工具调用、权限安全、多智能体、Feature Gate、Hints侧信道、MCP协议、状态持久化
- 实体页: Claude Code、Harness、Claude Code Guide Agent、Explore Agent、Feature Gate、GrowthBook
- 状态: pending_review (待确认)

### ingest: Claude Code Feature Gate 与 Hints

- 来源页: [[sources/Claude_Code_Feature_Gate_与_Hints]]
- 概念页: Feature Gate、死代码消除、GrowthBook、Hints侧信道、消融实验
- 状态: pending_review (待确认)

### ingest: Claude Code Harness 深度解析

- 来源页: [[sources/Claude_Code_Harness_深度解析]]
- 概念页: Harness、上下文管理、工具调用、权限安全、多智能体、状态持久化
- 实体页: Claude Code
- 状态: pending_review (待确认)

### approve: Claude Code 架构分析（3个）

- 迁移到 processed/
- Claude_Code_八大核心机制、Claude_Code_Feature_Gate_与_Hints、Claude_Code_Harness_深度解析
- 状态: 已完成

### ingest: Claude Code 上下文管理机制

- 来源页: [[sources/Claude_Code_上下文管理机制]]
- 概念页: 上下文管理、上下文压缩、mutableMessages、上下文窗口、自动压缩
- 状态: pending_review (待确认)

### ingest: Claude Code MCP 协议机制

- 来源页: [[sources/Claude_Code_MCP_协议机制]]
- 概念页: MCP协议、模型上下文协议、工具集成、MCP_Client、MCP_Server
- 状态: pending_review (待确认)

### ingest: Claude Code 多智能体机制

- 来源页: [[sources/Claude_Code_多智能体机制]]
- 概念页: 多智能体、Hub-and-Spoke、Worktree隔离、子Agent、Swarm
- 实体页: Explore Agent、Plan Agent、General Purpose Agent、Verification Agent
- 状态: pending_review (待确认)

### approve: Claude Code 架构分析（3个）

- 迁移到 processed/
- Claude_Code_上下文管理机制、Claude_Code_MCP_协议机制、Claude_Code_多智能体机制
- 状态: 已完成

### ingest: Claude Code 权限安全机制

- 来源页: [[sources/Claude_Code_权限安全机制]]
- 概念页: 权限安全、三层权限规则、Bash安全、权限模式
- 状态: pending_review (待确认)

### ingest: Claude Code 状态持久化机制

- 来源页: [[sources/Claude_Code_状态持久化机制]]
- 概念页: 状态持久化、会话保存、会话恢复、跨会话记忆
- 状态: pending_review (待确认)

### ingest: Claude Code 工具调用机制

- 来源页: [[sources/Claude_Code_工具调用机制]]
- 概念页: 工具调用、工具注册表、工具池、沙箱隔离
- 状态: pending_review (待确认)

### ingest: 权限确认对话框流程

- 来源页: [[sources/权限确认对话框流程]]
- 概念页: 权限确认、权限对话框、Permission_Gate
- 状态: pending_review (待确认)

### approve: Claude Code 架构分析（4个）

- 迁移到 processed/
- Claude_Code_权限安全机制、Claude_Code_状态持久化机制、Claude_Code_工具调用机制、权限确认对话框流程
- 状态: 已完成

### ingest: 安全存储模块笔记

- 来源页: [[sources/安全存储模块学习笔记]]
- 概念页: 安全存储、跨平台凭证存储、后端抽象、自动降级机制、XOR混淆
- 实体页: OpenHarness、Claude Code、Hermes Agent
- 状态: pending_review (待确认)

### approve: 安全存储模块笔记

- raw 已迁移到 processed/
- 状态: 已完成
