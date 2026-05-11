# Claude Code (claude-code-haha) vs Hermes Agent 源码级对比

> 基于实际源码分析，为从零构建通用型 Harness（小说 / 日常助手 / 代码）提供学习指南

---

## 一、硬数据对比

### 1.1 代码规模

| 指标 | Claude Code (claude-code-haha) | Hermes Agent |
|------|-------------------------------|-------------|
| **源码文件数** | **1,894** 个 .ts/.tsx 文件 | **357** 个 .py 文件（不含测试） |
| **总代码行数** | **513,063 行** | **258,358 行**（不含测试） |
| **工具模块** | 45 个目录 | 64 个文件 |
| **命令模块** | 101 个目录 | —（集成在 CLI 中） |
| **UI 组件** | 144 个组件 | —（TUI 用 curses） |
| **Hooks** | 85 个 | — |
| **工具函数** | 329 个文件 | — |
| **Agent 模块** | — | 42 个文件 |
| **Gateway 模块** | — | 17 个文件 |
| **CLI 模块** | — | 51 个文件 |
| **测试文件** | 未单独统计 | ~500+ 测试文件 |

### 1.2 关键发现

> **Claude Code 的代码量是 Hermes Agent 的 2 倍**（51 万行 vs 26 万行），但 Hermes Agent 的功能广度更大（20+ 平台、70+ 工具、可插拔记忆等）。
>
> **原因**：Claude Code 大量代码在 UI 层（144 个 React/Ink 组件 + 85 个 Hooks + 329 个工具函数），而 Hermes Agent 更注重后端逻辑。

---

## 二、架构对比

### 2.1 整体架构图

**Claude Code（垂直深度型）**：
```
┌──────────────────────────────────────────────────────┐
│  CLI 入口 (cli.tsx → main.tsx → setup.ts)            │
├──────────────────────────────────────────────────────┤
│  TUI 层 (Ink/React) — 144 组件 + 85 Hooks            │
│  App → REPL → Message → Markdown → Permission...     │
├──────────────────────────────────────────────────────┤
│  QueryEngine — 核心对话循环 (~600 行)                 │
│  submitMessage() → AsyncGenerator 流式输出             │
├──────────────────────────────────────────────────────┤
│  工具系统 — 45 个工具目录                              │
│  AgentTool / BashTool / FileEdit / MCP / LSP...      │
├──────────────────────────────────────────────────────┤
│  权限安全 — filesystem.ts 1800 行                      │
│  三层信任 + Bash 5层安全 + 沙箱                        │
├──────────────────────────────────────────────────────┤
│  服务层 — MCP(7传输) / Memory / OAuth / LSP / Compact │
├──────────────────────────────────────────────────────┤
│  Bridge — 远程控制 (25+ 文件)                          │
├──────────────────────────────────────────────────────┤
│  状态 — AppState (100+ 字段) + sessionStorage          │
└──────────────────────────────────────────────────────┘
```

**Hermes Agent（水平广度型）**：
```
┌──────────────────────────────────────────────────────┐
│  CLI 入口 (cli.py → hermes_cli/)                      │
├──────────────────────────────────────────────────────┤
│  Agent 核心 — run_agent.py (12,000 行巨石类)           │
│  AIAgent: 多Provider适配 + 对话循环 + 工具调度          │
├──────────────────────────────────────────────────────┤
│  工具系统 — ToolRegistry(482行) + 64个工具 + toolsets  │
│  自注册 + Toolset分组 + MCP + 插件                     │
├──────────────────────────────────────────────────────┤
│  记忆系统 — MemoryProvider 抽象 + 多后端               │
│  内置MEMORY.md + Honcho + Mem0 + 向量DB               │
├──────────────────────────────────────────────────────┤
│  上下文压缩 — 5阶段管线 (1,229 行)                     │
│  工具剪枝 → 头尾保护 → LLM摘要 → 完整性修复            │
├──────────────────────────────────────────────────────┤
│  Gateway — 20+ 平台适配器 (11,075 行)                  │
│  Telegram/Discord/Slack/WhatsApp/Signal/飞书/企微...   │
├──────────────────────────────────────────────────────┤
│  权限安全 — approval.py (994行) + file_safety.py       │
│  40+危险模式 + LLM智能审批 + 反混淆                     │
├──────────────────────────────────────────────────────┤
│  Skills — skill_commands.py + Hub + agentskills.io     │
├──────────────────────────────────────────────────────┤
│  子Agent — delegate_tool.py (1,672行) + 并行委派        │
├──────────────────────────────────────────────────────┤
│  Cron — 定时调度 + 跨平台投递                           │
└──────────────────────────────────────────────────────┘
```

### 2.2 技术栈对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|-------------|
| **语言** | TypeScript | Python |
| **运行时** | Bun | uv (Python) |
| **UI 框架** | React + Ink v6 (fork) | curses + Textual |
| **LLM SDK** | Anthropic SDK v0.80+ | OpenAI SDK（兼容格式） |
| **模型支持** | 仅 Anthropic | 200+ 模型（OpenRouter 等） |
| **协议** | MCP + LSP | MCP |
| **数据库** | 文件系统 | SQLite + JSONL |
| **包管理** | bun | uv + pip |
| **构建** | bun:bundle（Feature Gate） | pyproject.toml |

---

## 三、核心模块逐项对比

### 3.1 Agent 核心循环

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **核心文件** | `QueryEngine.ts` ~600 行 | `run_agent.py` ~12,000 行 |
| **设计模式** | 精简引擎 + 外部组合 | 巨石类（所有逻辑内聚） |
| **流式输出** | `AsyncGenerator<SDKMessage>` | OpenAI 流式 + 回调 |
| **Provider** | 仅 Anthropic | 6 种适配器 |
| **中断** | `AbortController` | `interrupt()` + `steer()` |
| **Token 预算** | `maxBudgetUsd` | `BudgetConfig` |

**代码对比**：

Claude Code 的 QueryEngine 精简清晰：
```typescript
// QueryEngine.ts — ~600 行，职责单一
export class QueryEngine {
  async *submitMessage(prompt, options): AsyncGenerator<SDKMessage> {
    // 1. 构建系统提示
    // 2. 调用 API（流式）
    // 3. 处理工具调用
    // 4. 循环直到完成
  }
}
```

Hermes 的 AIAgent 是 12,000 行的巨石：
```python
# run_agent.py — ~12,000 行，包含一切
class AIAgent:
    def _build_system_prompt(self): ...    # 系统提示构建
    def _invoke_tool(self): ...            # 工具调用
    def _persist_session(self): ...        # 会话持久化
    def interrupt(self): ...               # 中断
    def steer(self): ...                   # 重定向
    # ... 100+ 方法
```

**优劣**：
- Claude Code：✅ 模块化好，易维护 | ❌ 扩展需要改多处
- Hermes：✅ 自包含，改一处即可 | ❌ 12,000 行难以维护

### 3.2 工具系统

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **工具数量** | 30+ 内置 | 70+ 内置 |
| **注册方式** | `getAllBaseTools()` 硬编码列表 | `ToolRegistry` 单例 + 自注册 |
| **分组** | 无显式分组 | **Toolset 系统**（30+ 工具集） |
| **动态 Schema** | Feature Gate 编译时消除 | 运行时动态重建 |
| **外部工具** | MCP 协议 | MCP + 插件系统 |
| **参数转换** | 依赖模型 | **自动 coerce** |
| **影子防护** | 无 | 非MCP工具不允许覆盖 |

**Claude Code 的工具注册（硬编码）**：
```typescript
// tools.ts — 每个工具手动 import
import { BashTool } from './tools/BashTool/BashTool.js'
import { FileEditTool } from './tools/FileEditTool/FileEditTool.js'
import { AgentTool } from './tools/AgentTool/AgentTool.js'
// ... 30+ 手动 import
```

**Hermes 的工具注册（自注册）**：
```python
# 每个工具文件在模块级别自注册
# tools/web_search.py
from tools.registry import registry
registry.register(
    name="web_search",
    schema={...},
    handler=handle_web_search,
    toolset="web"
)
```

### 3.3 权限安全

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **文件权限** | `filesystem.ts` **1,800 行** | `file_safety.py` 111 行 |
| **命令审批** | 较简单 | `approval.py` **994 行** |
| **危险模式** | 基础列表 | **40+ 正则模式** |
| **智能审批** | 无 | **LLM 风险评估（smart mode）** |
| **Bash 安全** | **5 层栈** | 基础检查 |
| **沙箱** | **进程级隔离** | 无 |
| **反混淆** | 无 | **ANSI + Unicode NFKC** |
| **持久化** | 会话级 | **config.yaml 跨会话** |

**Claude Code 的 Bash 5 层安全（独有）**：
```
1. Validation — 语法和语义正确性
2. Sanitization — 输入清洗
3. Restriction — 能力丢弃、系统调用过滤
4. Monitoring — 实时执行观察
5. Audit — 不可变日志
```

**Hermes 的 LLM 智能审批（独有）**：
```python
# smart 模式：用辅助 LLM 评估命令风险
if approval_mode == "smart":
    risk = auxiliary_llm.evaluate_risk(command, context)
    if risk == "low": auto_approve()
    elif risk == "medium": ask_user()
    else: deny()
```

### 3.4 记忆系统

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **存储** | CLAUDE.md 文件 | **可插拔 Provider** |
| **后端** | 仅文件 | 内置 + Honcho + Mem0 + 向量DB |
| **跨会话** | 手动管理 | **FTS5 全文搜索 + LLM 摘要** |
| **预取** | 无 | **后台 prefetch** |
| **用户建模** | 无 | **Honcho 辩证法** |
| **工具暴露** | 硬编码 | **Provider 动态注册** |

**Hermes 的记忆系统远超 Claude Code**，这是构建通用 Harness 最需要学的模块。

### 3.5 上下文压缩

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **策略** | auto/reactive/snip（3 种） | **5 阶段管线** |
| **引擎** | 硬编码 | **可插拔（ContextEngine 抽象）** |
| **工具输出** | 简单截断 | **MD5 去重 + 智能摘要** |
| **焦点压缩** | 无 | **`/compress <topic>`** |
| **反抖动** | 无 | **节省率 <10% 停止** |
| **迭代更新** | 无 | **增量摘要** |

### 3.6 多平台支持

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **平台数** | **仅 CLI** | **20+ 平台** |
| **消息平台** | 无 | Telegram/Discord/Slack/WhatsApp/Signal/飞书/企微/邮件 |
| **会话隔离** | 单用户 | **按 chat_id/user_id 隔离** |
| **PII 保护** | 无 | **自动哈希脱敏** |
| **语音** | 有（Voice Mode） | **语音备忘录转录** |
| **Agent 缓存** | 无 | **LRU 128 个** |

### 3.7 UI 系统

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **TUI 组件** | **144 个 React/Ink 组件** | curses（较简单） |
| **Hooks** | **85 个** | — |
| **自定义渲染** | **fork Ink 引擎**（40+ 文件） | 标准库 |
| **虚拟滚动** | **VirtualMessageList** | 无 |
| **Vim 模式** | **完整 Vim 键绑定** | 无 |
| **Markdown** | **自定义 Markdown 渲染器** | 基础 |

**Claude Code 的 UI 是工业级水准**，Hermes 的 UI 相对简陋。

### 3.8 多 Agent / 子 Agent

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **模式** | Hub-and-Spoke | 扁平 + 可配置深度（1-3层） |
| **内置 Agent** | **6 个**（Explore/Plan/General/Verify/Guide/Setup） | 无内置 |
| **隔离** | **Git Worktree** | 全新对话历史 |
| **并行** | Fork + Teammate | **ThreadPoolExecutor + 批量** |
| **凭证** | 共享 | **独立凭证池** |
| **通信** | **SendMessage 双向** | 回调中继 |

### 3.9 Skills / 插件系统

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **格式** | CLAUDE.md 约定 | **SKILL.md + YAML frontmatter** |
| **发现** | 手动放置 | **自动扫描 + Hub** |
| **平台过滤** | 无 | **frontmatter platforms** |
| **动态内容** | 静态 | **模板变量 + 内联 shell** |
| **开放标准** | 无 | **agentskills.io** |
| **插件** | 动态加载 | 动态加载 |

### 3.10 Feature Gate / 可配置性

| | Claude Code | Hermes Agent |
|---|-------------|-------------|
| **Feature Gate** | **bun:bundle 编译时消除** | 运行时配置 |
| **消融实验** | **系统关闭模块评估** | 无 |
| **Hints 侧信道** | **模型不可见通信** | 无 |
| **零开销** | **未启用功能编译时移除** | 所有功能都加载 |

---

## 四、优劣总结

### Claude Code 的 10 大优势

| # | 优势 | 代码体现 |
|---|------|---------|
| 1 | **模块化架构** | QueryEngine 600 行 vs Hermes 12,000 行巨石 |
| 2 | **工业级 TUI** | 144 组件 + 85 Hooks + fork Ink 引擎 |
| 3 | **Bash 5 层安全** | filesystem.ts 1,800 行 |
| 4 | **沙箱隔离** | 进程级隔离 + 网络策略 |
| 5 | **Feature Gate** | bun:bundle 编译时死代码消除 |
| 6 | **LSP 集成** | 代码补全/诊断/跳转定义 |
| 7 | **Worktree 隔离** | Git 分支级文件隔离 |
| 8 | **Hints 侧信道** | 模型不可见的 Harness 通信 |
| 9 | **消融实验** | 系统性关闭模块评估贡献 |
| 10 | **Bridge 远程控制** | 25+ 文件的远程控制框架 |

### Hermes Agent 的 10 大优势

| # | 优势 | 代码体现 |
|---|------|---------|
| 1 | **多平台网关** | gateway/run.py 11,075 行，20+ 平台 |
| 2 | **可插拔记忆** | MemoryProvider 抽象 + 多后端 |
| 3 | **5 阶段压缩** | context_compressor.py 1,229 行 |
| 4 | **Toolset 分组** | 30+ 工具集，运行时组合 |
| 5 | **LLM 智能审批** | smart 模式风险评估 |
| 6 | **多 Provider** | 6 种适配器，200+ 模型 |
| 7 | **Skills Hub** | 开放标准 + 在线市场 |
| 8 | **Cron 调度** | 定时任务 + 跨平台投递 |
| 9 | **反混淆** | ANSI + Unicode NFKC |
| 10 | **子 Agent 凭证隔离** | 独立凭证池 |

---

## 五、构建通用 Harness 的学习路线

### 你的 3 个 Harness 需求映射

| 需求 | 学 Claude Code | 学 Hermes Agent |
|------|---------------|----------------|
| **📖 小说 Harness** | Worktree 隔离（章节版本管理） | 可插拔记忆（角色/世界观一致性） |
| | 多 Agent 编排（大纲/写作/审校） | 5 阶段压缩（长篇生成） |
| | | 子 Agent 并行（多章节同时写） |
| **🤖 日常助手 Harness** | | **20+ 平台网关**（核心需求） |
| | | 可插拔记忆（用户偏好/习惯） |
| | | Cron 调度（定时提醒） |
| | | Skills Hub（技能扩展） |
| | Voice Mode（语音交互） | 语音转录 |
| **💻 代码 Harness** | **Bash 5 层安全**（核心需求） | 70+ 工具分类 |
| | **LSP 集成**（核心需求） | LLM 智能审批 |
| | **沙箱隔离**（核心需求） | ToolRegistry 分组 |
| | **工业级 TUI**（核心需求） | 多 Provider 适配 |
| | Feature Gate | 反混淆 |

### 推荐学习优先级

```
Phase 1: 基础框架（3 周）
  ├── Week 1: Agent Loop + Tool System
  │   ├── 学 Claude Code: QueryEngine 精简设计（600 行）
  │   ├── 学 Hermes: ToolRegistry + Toolset 分组
  │   ├── 学 Hermes: 多 Provider 适配（6 种后端）
  │   └── 学 Hermes: 自动参数类型转换
  │
  ├── Week 2: 安全 + 记忆
  │   ├── 学 Claude Code: Bash 5 层安全 + 沙箱
  │   ├── 学 Claude Code: filesystem.ts 1,800 行权限
  │   ├── 学 Hermes: approval.py 40+ 危险模式 + LLM 智能审批
  │   ├── 学 Hermes: MemoryProvider 可插拔设计
  │   └── 学 Hermes: FTS5 全文搜索 + LLM 摘要
  │
  └── Week 3: 上下文 + 子 Agent
      ├── 学 Hermes: 5 阶段压缩管线（1,229 行）
      ├── 学 Hermes: delegate_tool.py 子 Agent（1,672 行）
      ├── 学 Claude Code: Worktree 隔离
      └── 学 Claude Code: 上下文压缩 3 策略

Phase 2: 场景实现（每个 2-3 周）
  ├── Week 4-5: 💻 代码 Harness
  │   ├── 工具系统（学 Hermes 70+ 工具 + Claude Code 安全管线）
  │   ├── TUI（学 Claude Code 144 组件 + fork Ink）
  │   ├── LSP（学 Claude Code）
  │   └── Feature Gate（学 Claude Code bun:bundle）
  │
  ├── Week 6-7: 🤖 日常助手 Harness
  │   ├── 多平台网关（学 Hermes gateway/ 11,075 行）
  │   ├── 记忆系统（学 Hermes MemoryProvider）
  │   ├── Cron（学 Hermes cron/）
  │   └── Skills（学 Hermes skill_commands.py + Hub）
  │
  └── Week 8-9: 📖 小说 Harness
      ├── 状态机工作流
      ├── 角色管理 + 世界观一致性（学 Hermes 记忆）
      ├── 多 Agent 并行（学 Hermes delegate + Claude Code AgentTool）
      └── Web 预览 UI

Phase 3: 通用层抽象（1-2 周）
  └── Week 10: 抽取公共 SDK
      ├── 定义 Harness SDK 接口
      ├── 可插拔模块（工具/安全/记忆/压缩）
      └── 文档 + 测试
```

### 技术选型

| 组件 | 推荐 | 理由 |
|------|------|------|
| **语言** | **Python** | Hermes 生态更成熟，AI/ML 库丰富 |
| **Agent 循环** | 自建（参考 Hermes AIAgent 模式） | 不用 LangChain |
| **工具注册** | **学 Hermes ToolRegistry** | 自注册 + Toolset 分组 |
| **安全** | **学 Claude Code + Hermes 结合** | 5 层 Bash + 40+ 模式 + LLM 审批 |
| **记忆** | **学 Hermes MemoryProvider** | 可插拔多后端 |
| **压缩** | **学 Hermes 5 阶段** | 最完善的实现 |
| **多平台** | **学 Hermes gateway/** | 20+ 平台适配器 |
| **TUI** | Textual (Python) | Python 生态的 Ink 替代 |
| **测试** | pytest + VCR | 学 Hermes 测试 + OpenHarness VCR |

---

## 六、最终结论

```
                    通用性
                      ↑
                      │
        Hermes Agent ●│  ← 最接近你的目标
        (多平台通用)   │
                      │
                      │
    Claude Code ●─────│─────● OpenHarness
    (编程专用深度)     │      (框架引擎)
                      │
                      └──────────→ 专用性
```

> **Claude Code 是"深而窄"**：51 万行代码，深度绑定编程场景，UI 和安全做到了极致。
>
> **Hermes Agent 是"广而浅"**：26 万行代码，覆盖 20+ 平台，记忆/压缩/工具系统更通用。
>
> **你要做 3 个垂直 Harness，最佳策略是**：
> - **基础框架**学 Hermes（广度够，通用性强）
> - **安全深度**学 Claude Code（Bash 5 层 + 沙箱）
> - **UI 质量**学 Claude Code（144 组件工业级 TUI）
> - **可测试性**学 OpenHarness（VCR 模式）
> - **代码组织**学 Claude Code（避免 Hermes 的 12,000 行巨石）

---

*报告生成时间: 2026-04-22*
*源码版本: claude-code-haha (2026-03 泄露修复版) / Hermes Agent v0.10.0*
