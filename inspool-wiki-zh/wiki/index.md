# Wiki 索引

本页是 `inspool-wiki-zh/wiki/` 的内容索引。

建议代理在回答问题前先查看本页，用于定位相关页面。

## 总览

- [[meta/overview]]：本实验区的目标、范围与当前状态
- [[meta/workflow]]：完整工作流、状态机与 prompt/命令对照表
- [[meta/page-conventions]]：页面写作规范与推荐结构
- [[meta/graph-schema]]：证据节点、关系字段与图谱约定
- [raw/index](../raw/index.md)：素材处理队列与已处理记录

## 来源页

- [[sources/Claude_Code_vs_Hermes_Agent_权限安全与记忆系统]]：权限安全与可插拔记忆系统对比 (2026-05-06)
- [[sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配]]：工具系统与多模型适配机制对比 (2026-05-05)
- [[sources/Claude_三层记忆系统]]：Claude 三层记忆系统 — 跨应用 AI 第二大脑搭建指南 (2026-05-05)
- [[sources/Claude_Code_vs_Hermes_Agent_核心循环对比]]：Claude Code vs Hermes Agent 核心循环对比 (2026-04-27)
- [[sources/权限确认对话框流程]]：权限确认对话框流程详解 (2026-04-26)
- [[sources/Claude_Code_工具调用机制]]：工具调用机制深度解析 (2026-04-26)
- [[sources/Claude_Code_状态持久化机制]]：状态持久化机制深度解析 (2026-04-26)
- [[sources/Claude_Code_权限安全机制]]：权限安全机制深度解析 (2026-04-26)
- [[sources/Claude_Code_多智能体机制]]：多智能体机制深度解析 (2026-04-26)
- [[sources/Claude_Code_MCP_协议机制]]：MCP 协议机制深度解析 (2026-04-26)
- [[sources/Claude_Code_上下文管理机制]]：上下文管理机制深度分析 (2026-04-26)
- [[sources/Claude_Code_Harness_深度解析]]：Claude Code Harness 深度解析 (2026-04-26)
- [[sources/Claude_Code_Feature_Gate_与_Hints]]：Feature Gate 与 Hints 侧信道机制 (2026-04-26)
- [[sources/Claude_Code_八大核心机制]]：Claude Code 八大核心机制源码分析 (2026-04-26)
- [[sources/安全存储模块学习笔记]]：安全存储模块学习笔记 (2026-04-24)

## 实体页

- [[entities/Firecrawl]]：深度网页爬取工具
- [[entities/NotebookLM]]：Google AI 知识笔记本工具
- [[entities/Obsidian]]：本地 Markdown 知识管理工具
- [[entities/Pinecone]]：大规模向量数据库
- [[entities/GrowthBook]]：远程 Feature Flags 配置平台
- [[entities/Feature_Gate]]：Claude Code 功能开关系统
- [[entities/Verification_Agent]]：验证工作正确性的 Agent
- [[entities/General_Purpose_Agent]]：通用编码任务的 Agent
- [[entities/Plan_Agent]]：实现规划的 Agent
- [[entities/Explore_Agent]]：代码探索和研究的 Agent
- [[entities/Claude_Code_Guide_Agent]]：使用指南 Agent
- [[entities/OpenHarness]]：开源 Agent 框架项目
- [[entities/Claude_Code]]：Anthropic 官方 CLI 工具
- [[entities/Hermes_Agent]]：自研 Agent 框架项目

## 概念页

- [[concepts/MemoryProvider]]：可插拔记忆系统的存储后端抽象接口
- [[concepts/可插拔记忆系统]]：支持多种存储后端的模块化记忆架构
- [[concepts/多模型支持]]：Agent 能调用多个不同提供商模型的能力
- [[concepts/模型路由]]：根据请求特征动态选择最优模型
- [[concepts/Provider]]：为 AI Agent 提供模型 API 的外部服务
- [[concepts/向量数据库]]：专门用于存储和检索向量嵌入的数据库
- [[concepts/RAG]]：检索增强生成技术
- [[concepts/知识库]]：AI 系统的长期知识存储和检索
- [[concepts/长期记忆]]：回答"之前发生了什么"
- [[concepts/中期记忆]]：结构化的项目记忆
- [[concepts/短期记忆]]：身份操作手册
- [[concepts/异步模型]]：Agent 处理并发和 I/O 的编程模型
- [[concepts/流式输出]]：实时输出文本和事件的机制
- [[concepts/工具执行]]：调用和执行外部工具的机制
- [[concepts/错误恢复]]：API 调用失败时的分类和重试策略
- [[concepts/速率限制]]：API 调用频率和 Token 使用量控制
- [[concepts/会话恢复]]：会话状态恢复机制
- [[concepts/会话保存]]：对话状态持久化
- [[concepts/工具池]]：工具集合管理机制
- [[concepts/工具调用]]：LLM 生成工具调用执行实际操作
- [[concepts/工具注册表]]：30+ 内置工具的注册表
- [[concepts/工具集成]]：集成外部工具和服务的机制
- [[concepts/Bash安全]]：Bash 命令 5 层安全栈
- [[concepts/权限安全]]：确保 LLM 能做事但不能做坏事
- [[concepts/三层权限规则]]：Always Allow/Deny/Ask 权限系统
- [[concepts/权限模式]]：Ask/Auto/Bypass 三种权限控制模式
- [[concepts/权限对话框]]：请求用户确认权限的 UI 组件
- [[concepts/权限确认]]：用户对敏感操作的确认机制
- [[concepts/Permission_Gate]]：工具调用的权限检查拦截点
- [[concepts/MCP协议]]：外部工具和服务集成协议
- [[concepts/模型上下文协议]]：MCP 全称
- [[concepts/MCP_Client]]：Claude Code 内置 MCP 客户端
- [[concepts/MCP_Server]]：Claude Code 可作为 MCP 服务器
- [[concepts/MCP工具]]：通过 MCP 协议集成的外部工具
- [[concepts/Swarm]]：多 Agent 团队协作系统
- [[concepts/子Agent]]：主 Agent 创建的子代理
- [[concepts/Hub-and-Spoke]]：中心-辐射编排模式
- [[concepts/多智能体]]：多个专业化 Agent 协作
- [[concepts/消融实验]]：系统性关闭功能评估贡献
- [[concepts/死代码消除]]：编译时 DCE 优化
- [[concepts/Hints侧信道]]：模型不可见的通信通道
- [[concepts/Harness]]：包裹在 LLM 外围的控制平面
- [[concepts/上下文压缩]]：上下文窗口管理策略
- [[concepts/上下文管理]]：管理对话历史和上下文
- [[concepts/上下文窗口]]：LLM 可处理的最大 token 数量
- [[concepts/自动压缩]]：5级压缩策略中最主要的压缩方式
- [[concepts/对话历史数组]]：Claude Code 的对话历史数组（mutableMessages）
- [[concepts/沙箱隔离]]：工具执行时的安全隔离机制
- [[concepts/Worktree隔离]]：每个 Agent 在独立 git worktree 中运行
- [[concepts/状态持久化]]：跨会话保持状态
- [[concepts/跨会话记忆]]：跨会话保持记忆
- [[concepts/AppState]]：核心应用状态管理器
- [[concepts/安全存储]]：安全保存凭证的技术方案
- [[concepts/跨平台凭证存储]]：不同操作系统的凭证存储方案
- [[concepts/后端抽象]]：统一接口封装不同底层实现
- [[concepts/自动降级机制]]：首选失败时自动切换备选方案
- [[concepts/XOR混淆]]：简单数据变换防窥视技术

## 综合页

- 暂无

## 维护提示

- 新建或更新重要页面后，记得同步更新本索引。
- 每个条目尽量附带一句话说明。
- 素材处理状态请更新到 `raw/index.md`，不要把操作流水堆积到本页。
