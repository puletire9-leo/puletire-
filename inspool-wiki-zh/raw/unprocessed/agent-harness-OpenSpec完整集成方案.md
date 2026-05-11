# agent-harness + OpenSpec 完整集成方案 v1.0

> **版本**: 1.0
> **日期**: 2026-04-24
> **状态**: 设计文档
> **涉及项目**: [agent-harness](https://github.com/madebywild/agent-harness) (madebywild) + [OpenSpec](https://github.com/Fission-AI/OpenSpec) (Fission-AI)

---

## 目录

1. [概述](#1-概述)
2. [架构设计](#2-架构设计)
3. [集成方案 - 三个层次](#3-集成方案---三个层次)
4. [配置文件清单](#4-配置文件清单)
5. [工作流示例](#5-工作流示例)
6. [与 Claude-Code-OpenSpec v4.0 的关系](#6-与-claude-code-openspec-v40-的关系)
7. [优缺点分析](#7-优缺点分析)
8. [实施路线图](#8-实施路线图)
9. [总结](#9-总结)

---

## 1. 概述

### 1.1 什么是 agent-harness + OpenSpec 集成

本方案将两个互补的 AI 开发工具框架进行深度集成:

- **agent-harness** (by madebywild): "AI Agent Harness 的 Shadcn" -- 统一的 AI Agent 配置管理工具。从 `.harness/` 单一数据源出发，为 Claude Code、Codex、Copilot、Cursor 等多个 AI 编码助手生成各自的原生配置。
- **OpenSpec** (by Fission-AI): 规范驱动开发 (SDD) 框架。通过 Delta Spec、Change 隔离目录和 Archive 机制，确保人类与 AI 在编写代码前达成一致，让 AI 辅助开发可预测、可审查。

集成的核心目标是: **让 OpenSpec 的规范驱动能力自动同步到所有 AI Agent 提供商**，无需为每个提供商单独维护规范文件和技能定义。

### 1.2 为什么这个组合很强大

| 维度 | agent-harness 单独使用 | OpenSpec 单独使用 | 两者集成 |
|------|----------------------|------------------|---------|
| 多 Agent 配置 | 统一管理，一处修改处处生效 | 需要为每个 Agent 手动配置 skills | agent-harness 自动分发 OpenSpec skills 到所有提供商 |
| 规范驱动开发 | 无内建规范机制 | 完整的 SDD 工作流 | OpenSpec 提供规范层，agent-harness 负责配置分发 |
| 团队协作 | Registry 共享配置 | specs 同步 + onboard 机制 | Registry 分发 OpenSpec 预设，团队一键启动 |
| 配置漂移 | Watch 模式自动检测 | 无配置管理能力 | Watch + Spec 验证双重保障 |
| 提供商迁移 | U-Haul 迁移工具 | 无 | 迁移时自动携带 OpenSpec 工作流 |

### 1.3 "1+1>2" 的协同效应

```
agent-harness 解决的问题: "我有 5 个 AI Agent，每个都要单独配置，太痛苦了"
OpenSpec 解决的问题:     "AI 写代码没规矩，需求靠聊天，改来改去不可控"

两者结合:
  agent-harness 负责 "配置分发" -- 写一次 OpenSpec skill，自动同步到 Claude/Codex/Copilot/Cursor
  OpenSpec 负责 "质量保障" -- 所有 Agent 都遵循同一套规范流程
  Registry 负责 "团队共享" -- 组织级 OpenSpec 预设，新项目一键启动
  Watch 负责 "持续同步" -- 修改 OpenSpec 配置，所有 Agent 配置实时更新
```

---

## 2. 架构设计

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           用户工作区 (Workspace)                             │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    配置层 (Config Layer)                             │    │
│  │                                                                     │    │
│  │  .harness/                    openspec/                             │    │
│  │  ├── manifest.json            ├── specs/        ← 规范真相源         │    │
│  │  ├── src/                     ├── changes/      ← 变更隔离区         │    │
│  │  │   ├── prompts/             ├── config.yaml   ← 项目配置           │    │
│  │  │   ├── skills/              └── schemas/      ← 自定义工作流       │    │
│  │  │   │   └── openspec-*/                                           │    │
│  │  │   ├── mcp/                                                     │    │
│  │  │   ├── subagents/              ← spec-writer, spec-reviewer      │    │
│  │  │   ├── hooks/                  ← pre_tool_use spec guard         │    │
│  │  │   ├── commands/               ← /generate-spec, /verify-spec    │    │
│  │  │   └── settings/               ← 各提供商特定设置                 │    │
│  │  ├── presets/                                                  │    │
│  │  │   └── openspec/              ← OpenSpec 一键启动预设            │    │
│  │  └── .env                                                     │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                        │
│                    ┌───────────────┼───────────────┐                        │
│                    │               │               │                        │
│                    ▼               ▼               ▼                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    规范层 (Spec Layer)                               │    │
│  │                                                                     │    │
│  │  OpenSpec Engine:                                                   │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │    │
│  │  │ /opsx:   │  │ /opsx:   │  │ /opsx:   │  │ /opsx:   │            │    │
│  │  │ propose  │→ │ apply    │→ │ verify   │→ │ archive  │            │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │    │
│  │                                                                     │    │
│  │  Delta Spec: ADDED / MODIFIED / REMOVED                             │    │
│  │  3D 验证: Completeness + Correctness + Coherence                    │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                    │                                        │
│                    ┌───────────────┼───────────────┐                        │
│                    │               │               │                        │
│                    ▼               ▼               ▼                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                    执行层 (Execution Layer)                          │    │
│  │                                                                     │    │
│  │  agent-harness engine (apply)                                       │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │    │
│  │  │ Claude   │  │ Codex    │  │ Copilot  │  │ Cursor   │            │    │
│  │  │ Code     │  │          │  │          │  │          │            │    │
│  │  │ .claude/ │  │ .codex/  │  │ .github/ │  │ .cursor/ │            │    │
│  │  │ CLAUDE.md│  │ AGENTS.md│  │ copilot- │  │ rules/   │            │    │
│  │  │ skills/  │  │ skills/  │  │ instruc. │  │ mcp.json │            │    │
│  │  │ agents/  │  │ config.  │  │ skills/   │  │          │            │    │
│  │  │ settings │  │ toml     │  │ agents/   │  │          │            │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.2 agent-harness 与 OpenSpec 的契合点

agent-harness 的 7 种实体类型与 OpenSpec 的工作流存在天然的映射关系:

| agent-harness 实体 | OpenSpec 对应 | 说明 |
|-------------------|-------------|------|
| **Skill** | `/opsx:*` 命令 | 每个 OpenSpec 操作命令可封装为一个 Skill |
| **Command** | `/opsx:propose` 等 | OpenSpec 的斜杠命令映射为 agent-harness Command |
| **Hook** | 规范守卫 | `pre_tool_use` 钩子检查操作是否符合规范 |
| **Subagent** | spec-writer/reviewer | 专门的规范编写和审查子代理 |
| **MCP Config** | OpenSpec CLI 工具 | 将 `openspec` CLI 注册为 MCP 服务器 |
| **Prompt** | 系统提示词 | 在系统提示中注入 OpenSpec 工作流指引 |
| **Settings** | 各提供商设置 | 按提供商调整 OpenSpec 行为 |

### 2.3 数据流

```
.harness/src/ (单一数据源)
    │
    ├── prompts/system.md          ← 包含 OpenSpec 工作流指引
    ├── skills/openspec-propose/   ← /opsx:propose 技能
    ├── skills/openspec-apply/     ← /opsx:apply 技能
    ├── skills/openspec-verify/    ← /opsx:verify 技能
    ├── skills/openspec-archive/   ← /opsx:archive 技能
    ├── commands/spec-workflow.md  ← 规范工作流命令
    ├── hooks/spec-guard.json      ← 规范守卫钩子
    ├── subagents/spec-writer.md   ← 规范编写子代理
    └── mcp/openspec.json          ← OpenSpec MCP 配置
    │
    ▼
agent-harness engine (loader.ts → planner.ts → engine.ts)
    │
    ├── claude.ts  adapter → .claude/skills/openspec-*/SKILL.md
    │                    → .claude/settings.json (hooks)
    │                    → .claude/agents/spec-writer.md
    │                    → .mcp.json (openspec server)
    │
    ├── codex.ts   adapter → .codex/skills/openspec-*/
    │                    → .codex/config.toml (hooks + agents)
    │
    ├── copilot.ts adapter → .github/skills/openspec-*/
    │                    → .github/hooks/harness.generated.json
    │                    → .github/agents/spec-writer.agent.md
    │
    └── cursor.ts  adapter → .cursor/rules/openspec-*.mdc
                         → .cursor/mcp.json
    │
    ▼
openspec/ (规范真相源，独立于 agent-harness 管理)
    ├── specs/       ← 系统行为规范
    ├── changes/     ← 变更提案
    └── config.yaml  ← 项目配置
```

### 2.4 三层模型

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  配置层 (Config Layer)                                          │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ .harness/                                               │    │
│  │ • 定义 OpenSpec 相关的 Skill/Hook/Subagent/Command      │    │
│  │ • 管理各提供商的 Override                                 │    │
│  │ • Registry 共享和 Preset 启动                            │    │
│  │ • Watch 模式自动重新生成                                  │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                  │
│                              ▼ apply                            │
│                                                                 │
│  规范层 (Spec Layer)                                            │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ openspec/                                               │    │
│  │ • specs/ — 系统行为真相源                                 │    │
│  │ • changes/ — 变更隔离（Delta Spec）                       │    │
│  │ • config.yaml — 项目级 OpenSpec 配置                     │    │
│  │ • schemas/ — 自定义工作流定义                             │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                  │
│                              ▼ 指导                             │
│                                                                 │
│  执行层 (Execution Layer)                                       │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ AI Agents (Claude Code / Codex / Copilot / Cursor)      │    │
│  │ • 读取各自目录下的 skills/hooks/commands                  │    │
│  │ • 执行 /opsx:* 命令进行规范驱动开发                       │    │
│  │ • Hook 在工具调用时自动检查规范一致性                      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. 集成方案 - 三个层次

### 3.1 轻量级方案（零代码修改，立即可用）

#### 3.1.1 方案概述

利用 agent-harness 现有的 7 种实体类型，将 OpenSpec 的工作流封装为标准实体，无需修改 agent-harness 源码。这是**今天就可以使用**的方案。

#### 3.1.2 OpenSpec 作为 Skill 实体

将每个 OpenSpec 命令封装为 agent-harness Skill:

```bash
# 创建 OpenSpec 相关 Skills
npx harness add skill openspec-propose
npx harness add skill openspec-apply
npx harness add skill openspec-verify
npx harness add skill openspec-archive
npx harness add skill openspec-explore
npx harness add skill openspec-new
npx harness add skill openspec-ff
npx harness add skill openspec-continue
```

每个 Skill 的 `SKILL.md` 内容示例 (`.harness/src/skills/openspec-propose/SKILL.md`):

```markdown
---
description: Create an OpenSpec change proposal with specs, design, and tasks
triggers:
  - /opsx:propose
  - /opsx propose
---

# OpenSpec: Propose Change

Create a new OpenSpec change with all planning artifacts.

## Steps

1. Ask the user what they want to build/change
2. Create a new change directory: `openspec/changes/<change-name>/`
3. Generate the following artifacts:
   - `proposal.md` — Intent, scope, and approach
   - `specs/<domain>/spec.md` — Delta specs with ADDED/MODIFIED/REMOVED requirements
   - `design.md` — Technical approach and architecture decisions
   - `tasks.md` — Implementation checklist with checkboxes
4. Use the project's OpenSpec config (`openspec/config.yaml`) for context

## Delta Spec Format

Use the standard OpenSpec delta format:

```markdown
## ADDED Requirements
### Requirement: <name>
The system SHALL/MUST/SHOULD <behavior>.

#### Scenario: <name>
- GIVEN <precondition>
- WHEN <action>
- THEN <expected outcome>
```

## Context

Read `openspec/config.yaml` for project-specific context and rules.
Read existing `openspec/specs/` to understand current system behavior.
```

#### 3.1.3 OpenSpec 工作流命令作为 Command 实体

```bash
npx harness add command spec-workflow
```

`.harness/src/commands/spec-workflow.md`:

```markdown
# Spec Workflow

Run the full OpenSpec spec-driven development workflow.

## Usage
/spec-workflow <change-name>

## Steps
1. Check if `openspec/` is initialized. If not, run `openspec init`.
2. Create change: `/opsx:propose <change-name>`
3. Review generated artifacts with user
4. Implement: `/opsx:apply`
5. Verify: `/opsx:verify` (if expanded profile enabled)
6. Archive: `/opsx:archive`

## Bypass
For quick fixes and trivial changes, the user can skip the spec workflow.
Use judgment: if the change touches >3 files or modifies behavior, use spec workflow.
```

#### 3.1.4 MCP 配置

`.harness/src/mcp/openspec.json`:

```json
{
  "mcpServers": {
    "openspec": {
      "command": "npx",
      "args": ["-y", "@fission-ai/openspec@latest"],
      "env": {}
    }
  }
}
```

#### 3.1.5 Hook 集成

`.harness/src/hooks/spec-guard.json`:

```json
{
  "mode": "best_effort",
  "events": {
    "session_start": [
      {
        "type": "command",
        "command": "echo '[spec-guard] OpenSpec workflow active. Use /opsx:propose for new features.'",
        "timeoutSec": 5
      }
    ],
    "post_tool_use": [
      {
        "type": "command",
        "matcher": "Write|Edit",
        "command": "if [ -d 'openspec/changes' ]; then echo '[spec-guard] Reminder: ensure changes align with active OpenSpec specs'; fi",
        "timeoutSec": 5
      }
    ]
  }
}
```

#### 3.1.6 系统提示词集成

在 `.harness/src/prompts/system.md` 中追加 OpenSpec 工作流指引:

```markdown
## Spec-Driven Development (OpenSpec)

This project uses OpenSpec for spec-driven development.

### Key Commands
- `/opsx:propose` — Create a new change with planning artifacts
- `/opsx:apply` — Implement tasks from the current change
- `/opsx:archive` — Archive completed changes

### When to Use Specs
- New features (>3 files or behavior changes)
- API modifications
- Cross-component changes
- Anything that modifies system behavior

### When to Skip Specs
- Typo fixes
- Comment updates
- Formatting changes
- Single-line bug fixes with obvious solution

### Spec Location
- Base specs: `openspec/specs/`
- Active changes: `openspec/changes/`
- Project config: `openspec/config.yaml`
```

#### 3.1.7 设置步骤

```bash
# 1. 初始化 agent-harness (如果尚未初始化)
npx harness init

# 2. 启用所有需要的提供商
npx harness provider enable claude
npx harness provider enable codex
npx harness provider enable copilot

# 3. 初始化 OpenSpec (如果尚未初始化)
npx openspec init

# 4. 添加 OpenSpec Skills (参见 3.1.2)
npx harness add skill openspec-propose
npx harness add skill openspec-apply
npx harness add skill openspec-verify
npx harness add skill openspec-archive

# 5. 添加 OpenSpec Command
npx harness add command spec-workflow

# 6. 添加 OpenSpec MCP
npx harness add mcp openspec

# 7. 添加 Spec Guard Hook
npx harness add hook spec-guard

# 8. 编辑系统提示词，添加 OpenSpec 指引 (参见 3.1.6)
# 编辑 .harness/src/prompts/system.md

# 9. 生成所有提供商配置
npx harness apply

# 10. (可选) 启用 Watch 模式
npx harness watch
```

#### 3.1.8 生成的文件映射

执行 `npx harness apply` 后，各提供商将获得:

| 实体 | Claude Code | Codex | Copilot |
|------|------------|-------|---------|
| openspec-propose Skill | `.claude/skills/openspec-propose/SKILL.md` | `.codex/skills/openspec-propose/SKILL.md` | `.github/skills/openspec-propose/SKILL.md` |
| openspec-apply Skill | `.claude/skills/openspec-apply/SKILL.md` | `.codex/skills/openspec-apply/SKILL.md` | `.github/skills/openspec-apply/SKILL.md` |
| spec-workflow Command | `.claude/commands/spec-workflow.md` | `.codex/commands/spec-workflow.md` | `.github/commands/spec-workflow.md` |
| openspec MCP | `.mcp.json` | `.codex/config.toml` | `.vscode/mcp.json` |
| spec-guard Hook | `.claude/settings.json` | `.codex/config.toml` | `.github/hooks/harness.generated.json` |
| System Prompt | `.claude/CLAUDE.md` | `AGENTS.md` | `.github/copilot-instructions.md` |

#### 3.1.9 局限性

- **手动维护 Skill 内容**: OpenSpec 更新时需要手动同步 Skill 文件内容
- **无 Spec 实体类型**: 规范文件 (`openspec/specs/`) 不在 agent-harness 管理范围内
- **无自动验证**: Hook 只能做简单提醒，无法深度验证代码与规范的一致性
- **无 Provider 特定优化**: 所有提供商使用相同的 OpenSpec Skill 内容
- **无 Registry 分发**: OpenSpec Skill 需要手动复制到每个项目

---

### 3.2 中级方案（扩展实体类型）

#### 3.2.1 方案概述

Fork agent-harness，新增 `spec` 实体类型，让 agent-harness 原生理解和管理 OpenSpec 规范文件。需要修改 agent-harness 源码。

#### 3.2.2 新增 `spec` 实体类型

**Spec 实体 Schema** (扩展 `packages/manifest-schema/src/schema.ts`):

```typescript
// 新增实体类型
export type EntityType = 'prompt' | 'skill' | 'mcp_config' | 'subagent' | 'hook' | 'settings' | 'command' | 'spec';

// Spec 实体定义
export interface SpecEntity {
  type: 'spec';
  id: string;                    // e.g., "auth", "payments", "ui"
  domain: string;                // 规范领域
  sourcePath: string;            // .harness/src/specs/<id>/spec.md
  registry?: string;             // 来源 Registry
  options?: {
    strict?: boolean;            // 严格模式 (默认 true)
    verificationLevel?: 'lite' | 'full';  // 验证级别
    autoArchive?: boolean;       // 自动归档
  };
}
```

**Spec 实体源文件格式** (`.harness/src/specs/<id>/spec.md`):

```markdown
---
domain: auth
strict: true
verificationLevel: full
---

# Auth Specification

## Purpose
Authentication and session management for the application.

## Requirements

### Requirement: User Authentication
The system SHALL issue a JWT token upon successful login.

#### Scenario: Valid credentials
- GIVEN a user with valid credentials
- WHEN the user submits login form
- THEN a JWT token is returned
- AND the user is redirected to dashboard

#### Scenario: Invalid credentials
- GIVEN invalid credentials
- WHEN the user submits login form
- THEN an error message is displayed
- AND no token is issued

### Requirement: Session Expiration
The system MUST expire sessions after 30 minutes of inactivity.
```

#### 3.2.3 Provider Adapter 扩展

为每个 Provider Adapter 新增 `renderSpec` 方法:

**Claude Adapter** (`packages/toolkit/src/adapters/claude.ts`):

```typescript
// 新增 spec 渲染方法
renderSpec(entity: SpecEntity, source: string, overrides?: ClaudeOverrides): RenderResult {
  const targetPath = overrides?.targetPath ?? `.claude/specs/${entity.id}/spec.md`;
  return {
    targetPath,
    content: source,  // 直接复制 Markdown
    mode: 'file',
  };
}
```

**Codex Adapter** (`packages/toolkit/src/adapters/codex.ts`):

```typescript
renderSpec(entity: SpecEntity, source: string, overrides?: CodexOverrides): RenderResult {
  // Codex 将 spec 渲染为 AGENTS.md 中的引用段落
  const targetPath = overrides?.targetPath ?? `.codex/specs/${entity.id}/spec.md`;
  return {
    targetPath,
    content: source,
    mode: 'file',
  };
}
```

**Copilot Adapter** (`packages/toolkit/src/adapters/copilot.ts`):

```typescript
renderSpec(entity: SpecEntity, source: string, overrides?: CopilotOverrides): RenderResult {
  const targetPath = overrides?.targetPath ?? `.github/specs/${entity.id}/spec.md`;
  return {
    targetPath,
    content: source,
    mode: 'file',
  };
}
```

#### 3.2.4 CLI 命令扩展

```bash
# 新增 spec 相关命令
npx harness add spec auth              # 添加规范实体
npx harness add spec payments          # 添加规范实体
npx harness remove spec auth           # 移除规范实体
npx harness spec validate              # 验证所有规范
npx harness spec check <change-name>   # 检查变更是否符合规范
```

**需要修改的文件**:

| 文件路径 | 修改内容 |
|---------|---------|
| `packages/manifest-schema/src/schema.ts` | 新增 `spec` 实体类型定义 |
| `packages/manifest-schema/src/zod.ts` | 新增 Spec Zod schema |
| `packages/toolkit/src/loader.ts` | 加载 spec 实体源文件 |
| `packages/toolkit/src/planner.ts` | 规划 spec 实体的渲染操作 |
| `packages/toolkit/src/engine.ts` | 执行 spec 实体的 apply |
| `packages/toolkit/src/adapters/claude.ts` | 新增 `renderSpec()` |
| `packages/toolkit/src/adapters/codex.ts` | 新增 `renderSpec()` |
| `packages/toolkit/src/adapters/copilot.ts` | 新增 `renderSpec()` |
| `packages/toolkit/src/adapters/cursor.ts` | 新增 `renderSpec()` |
| `packages/toolkit/src/cli.ts` | 新增 `add spec` / `remove spec` 子命令 |
| `packages/toolkit/src/cli/add.ts` | 处理 spec 类型脚手架 |
| `packages/toolkit/src/cli/remove.ts` | 处理 spec 类型删除 |

#### 3.2.5 Registry 集成: OpenSpec 作为 Git Registry

创建一个组织级的 OpenSpec Registry:

```bash
# 添加 OpenSpec Registry
npx harness registry add openspec \
  --gitUrl git@github.com:your-org/openspec-harness-registry.git \
  --ref main

# 设为默认 Registry
npx harness registry default set openspec

# 从 Registry 拉取 OpenSpec 预设的 spec 实体
npx harness registry pull spec auth
npx harness registry pull spec payments
npx harness registry pull spec ui
```

Registry 目录结构:

```
openspec-harness-registry/
├── specs/
│   ├── auth/
│   │   └── spec.md
│   ├── api/
│   │   └── spec.md
│   ├── ui/
│   │   └── spec.md
│   └── security/
│       └── spec.md
├── skills/
│   ├── openspec-propose/
│   │   └── SKILL.md
│   ├── openspec-apply/
│   │   └── SKILL.md
│   ├── openspec-verify/
│   │   └── SKILL.md
│   └── openspec-archive/
│       └── SKILL.md
├── hooks/
│   └── spec-guard.json
├── subagents/
│   ├── spec-writer.md
│   └── spec-reviewer.md
├── commands/
│   └── spec-workflow.md
└── presets/
    └── openspec/
        └── preset.json
```

#### 3.2.6 Preset: 一键 OpenSpec 工作区启动

`.harness/presets/openspec/preset.json`:

```json
{
  "name": "openspec",
  "description": "OpenSpec spec-driven development with multi-agent support",
  "version": "1.0.0",
  "operations": [
    {
      "type": "provider_enable",
      "provider": "claude"
    },
    {
      "type": "provider_enable",
      "provider": "codex"
    },
    {
      "type": "provider_enable",
      "provider": "copilot"
    },
    {
      "type": "add_skill",
      "id": "openspec-propose",
      "source": "skills/openspec-propose/SKILL.md"
    },
    {
      "type": "add_skill",
      "id": "openspec-apply",
      "source": "skills/openspec-apply/SKILL.md"
    },
    {
      "type": "add_skill",
      "id": "openspec-verify",
      "source": "skills/openspec-verify/SKILL.md"
    },
    {
      "type": "add_skill",
      "id": "openspec-archive",
      "source": "skills/openspec-archive/SKILL.md"
    },
    {
      "type": "add_hook",
      "id": "spec-guard",
      "source": "hooks/spec-guard.json"
    },
    {
      "type": "add_command",
      "id": "spec-workflow",
      "source": "commands/spec-workflow.md"
    },
    {
      "type": "add_subagent",
      "id": "spec-writer",
      "source": "subagents/spec-writer.md"
    },
    {
      "type": "add_mcp",
      "id": "openspec",
      "source": "mcp/openspec.json"
    }
  ]
}
```

使用方式:

```bash
# 初始化时直接使用 OpenSpec 预设
npx harness init --preset openspec

# 或在已有项目中应用预设
npx harness preset apply openspec
```

---

### 3.3 完整方案（规范驱动工作流）

#### 3.3.1 方案概述

在中级方案基础上，实现完整的规范驱动工作流: 规范生命周期钩子、自动验证、规范子代理、Watch 模式联动和 CI/CD 集成。

#### 3.3.2 规范生命周期钩子

**pre_tool_use 规范守卫** (`.harness/src/hooks/spec-lifecycle.json`):

```json
{
  "mode": "strict",
  "events": {
    "pre_tool_use": [
      {
        "type": "command",
        "matcher": "Write|Edit",
        "command": "node scripts/spec-guard.mjs pre-write",
        "timeoutSec": 10
      }
    ],
    "post_tool_use": [
      {
        "type": "command",
        "matcher": "Write|Edit",
        "command": "node scripts/spec-guard.mjs post-write",
        "timeoutSec": 15
      }
    ],
    "session_start": [
      {
        "type": "command",
        "command": "node scripts/spec-guard.mjs session-init",
        "timeoutSec": 10
      }
    ],
    "turn_complete": [
      {
        "type": "command",
        "command": "node scripts/spec-guard.mjs turn-review",
        "timeoutSec": 30
      }
    ]
  }
}
```

**规范守卫脚本** (`scripts/spec-guard.mjs`):

```javascript
#!/usr/bin/env node
import { readFileSync, existsSync } from 'fs';
import { execSync } from 'child_process';

const action = process.argv[2];

function getActiveChanges() {
  const changesDir = 'openspec/changes';
  if (!existsSync(changesDir)) return [];
  return execSync('ls -1', { cwd: changesDir, encoding: 'utf-8' })
    .split('\n')
    .filter(Boolean)
    .filter(name => !name.startsWith('archive'));
}

function checkSpecCoverage(filePath) {
  // 检查被修改的文件是否有对应的活跃 spec
  const activeChanges = getActiveChanges();
  if (activeChanges.length === 0) return { covered: true, message: 'No active changes' };

  // 读取 tasks.md 检查文件是否在任务范围内
  for (const change of activeChanges) {
    const tasksPath = `openspec/changes/${change}/tasks.md`;
    if (existsSync(tasksPath)) {
      const tasks = readFileSync(tasksPath, 'utf-8');
      if (tasks.includes(filePath)) {
        return { covered: true, message: `Covered by change: ${change}` };
      }
    }
  }

  return {
    covered: false,
    message: `Warning: ${filePath} not covered by any active spec. Consider creating a change with /opsx:propose.`
  };
}

switch (action) {
  case 'session-init': {
    const activeChanges = getActiveChanges();
    if (activeChanges.length > 0) {
      console.log(`[spec-guard] Active changes: ${activeChanges.join(', ')}`);
      console.log('[spec-guard] Use /opsx:apply to implement, /opsx:archive when done.');
    } else {
      console.log('[spec-guard] No active changes. Use /opsx:propose for new features.');
    }
    break;
  }
  case 'pre-write': {
    const filePath = process.env.HARNESS_TOOL_INPUT_FILE || '';
    if (filePath && !filePath.startsWith('openspec/')) {
      const result = checkSpecCoverage(filePath);
      if (!result.covered) {
        console.log(`[spec-guard] ${result.message}`);
      }
    }
    break;
  }
  case 'post-write': {
    // 写入后验证文件格式
    const filePath = process.env.HARNESS_TOOL_INPUT_FILE || '';
    if (filePath && filePath.endsWith('.md') && filePath.includes('openspec/')) {
      console.log(`[spec-guard] Spec file modified: ${filePath}`);
      console.log('[spec-guard] Consider running /opsx:verify to validate.');
    }
    break;
  }
  case 'turn-review': {
    const activeChanges = getActiveChanges();
    if (activeChanges.length > 0) {
      console.log(`[spec-guard] Turn complete. Active changes: ${activeChanges.join(', ')}`);
      console.log('[spec-guard] Reminder: keep implementation aligned with specs.');
    }
    break;
  }
}
```

#### 3.3.3 规范生成命令

**生成规范命令** (`.harness/src/commands/generate-spec.md`):

```markdown
# Generate Spec

Analyze current codebase changes and generate an OpenSpec spec.

## Usage
/generate-spec <domain> [--from-diff] [--from-code <path>]

## Modes

### From Diff (default)
1. Run `git diff` to detect unstaged/staged changes
2. Analyze changed files to identify affected domains
3. Generate delta spec with ADDED/MODIFIED/REMOVED requirements
4. Create or update the change in `openspec/changes/`

### From Code
1. Analyze the specified code path
2. Extract behavioral requirements from code comments and structure
3. Generate a full spec for the domain
4. Save to `openspec/specs/<domain>/spec.md`

## Output Format
Follow OpenSpec delta spec format with:
- ADDED Requirements (new behavior)
- MODIFIED Requirements (changed behavior)
- REMOVED Requirements (deprecated behavior)

Each requirement MUST have at least one Scenario in Given/When/Then format.
```

**验证规范命令** (`.harness/src/commands/verify-spec.md`):

```markdown
# Verify Spec

Verify implementation against OpenSpec specs using 3D verification.

## Usage
/verify-spec [--change <name>] [--all]

## 3D Verification

### 1. Completeness (完整性)
- Check all requirements in active changes have corresponding implementation
- Verify all scenarios have test coverage
- Ensure no orphaned tasks remain in tasks.md

### 2. Correctness (正确性)
- Verify implementation matches spec requirements
- Check edge cases are handled
- Validate error conditions match spec scenarios

### 3. Coherence (一致性)
- Check for contradictions between specs
- Verify cross-spec references are valid
- Ensure terminology consistency across all specs

## Process
1. Read all active change specs
2. Read corresponding source code
3. Run completeness check
4. Run correctness check
5. Run coherence check
6. Generate verification report
```

#### 3.3.4 规范驱动子代理

**规范编写子代理** (`.harness/src/subagents/spec-writer.md`):

```markdown
# Spec Writer Subagent

You are a spec-writing specialist. Your job is to translate user intent into
structured OpenSpec specifications.

## Capabilities
- Write behavior-first requirements using RFC 2119 keywords (SHALL, MUST, SHOULD)
- Create testable scenarios in Given/When/Then format
- Generate delta specs (ADDED/MODIFIED/REMOVED)
- Maintain consistency with existing specs

## Guidelines
- Focus on observable behavior, not implementation details
- Each requirement needs at least one scenario
- Use the lightest spec level that still makes the change verifiable
- Read existing specs before writing new ones to avoid contradictions

## Input
- User's description of desired behavior
- Existing specs in `openspec/specs/`
- Project config in `openspec/config.yaml`

## Output
- Delta spec in OpenSpec format
- Saved to `openspec/changes/<change-name>/specs/<domain>/spec.md`
```

**规范审查子代理** (`.harness/src/subagents/spec-reviewer.md`):

```markdown
# Spec Reviewer Subagent

You are a spec quality reviewer. Your job is to ensure specs are clear,
complete, and verifiable.

## Review Criteria

### Structure
- [ ] Purpose section present and clear
- [ ] Requirements use RFC 2119 keywords correctly
- [ ] Each requirement has at least one scenario
- [ ] Scenarios follow Given/When/Then format

### Quality
- [ ] Requirements are behavior-focused (not implementation-focused)
- [ ] Scenarios are testable
- [ ] Edge cases are covered
- [ ] No ambiguity in requirement language

### Consistency
- [ ] No contradictions with existing specs
- [ ] Terminology consistent across specs
- [ ] Cross-references are valid

## Process
1. Read the spec to review
2. Read related existing specs
3. Evaluate against criteria above
4. Generate review report with pass/fail for each criterion
5. Suggest improvements
```

**规范归档子代理** (`.harness/src/subagents/spec-archiver.md`):

```markdown
# Spec Archiver Subagent

You are responsible for archiving completed OpenSpec changes.

## Archive Process
1. Verify all tasks in tasks.md are checked
2. Verify implementation passes /opsx:verify
3. Merge delta specs into base specs:
   - ADDED → append to main spec
   - MODIFIED → replace existing requirement
   - REMOVED → delete from main spec
4. Move change folder to `openspec/changes/archive/<date>-<name>/`
5. Generate archive summary

## Safety Checks
- Never archive a change with incomplete tasks
- Warn if verification has not been run
- Create backup before merging specs
```

#### 3.3.5 Watch 模式 + 规范自动验证

扩展 agent-harness 的 Watch 模式，增加对 `openspec/` 目录的监控:

**需要修改的文件**: `packages/toolkit/src/watch.ts`

```typescript
// 扩展 watch 路径
const watchPaths = [
  '.harness/manifest.json',
  '.harness/src/**/*.md',
  '.harness/src/**/*.json',
  '.harness/src/**/*.overrides.*.yaml',
  '.harness/src/**/OVERRIDES.*.yaml',
  '.harness/.env',
  '.env.harness',
  // 新增: OpenSpec 目录监控
  'openspec/specs/**/*.md',
  'openspec/changes/**/*.md',
  'openspec/config.yaml',
];
```

Watch 模式联动行为:

```
openspec/specs/ 变更
    │
    ├─→ agent-harness apply (重新生成各提供商配置中的 spec 引用)
    │
    └─→ 运行 spec validate (验证规范格式完整性)

openspec/changes/ 变更
    │
    ├─→ agent-harness apply (更新各提供商的活跃变更状态)
    │
    └─→ 检查 tasks.md 完成度 (可选)
```

#### 3.3.6 跨提供商规范一致性

确保所有 AI Agent 看到相同的规范内容:

```typescript
// packages/toolkit/src/adapters/base.ts
// 新增 spec 同步验证
interface SpecSyncResult {
  consistent: boolean;
  differences: Array<{
    provider: string;
    path: string;
    expected: string;
    actual: string;
  }>;
}

function verifySpecConsistency(): SpecSyncResult {
  // 对比各提供商目录下的 spec 文件内容
  // 确保与 .harness/src/specs/ 源文件一致
  // 报告任何漂移
}
```

#### 3.3.7 CI/CD 集成

**GitHub Actions 工作流** (`.github/workflows/spec-check.yml`):

```yaml
name: Spec Check

on:
  pull_request:
    paths:
      - 'openspec/**'
      - 'src/**'
      - '.harness/**'

jobs:
  spec-verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install OpenSpec
        run: npm install -g @fission-ai/openspec@latest

      - name: Validate Spec Format
        run: openspec validate --all

      - name: Check Active Changes
        run: |
          CHANGES=$(openspec list --json | jq '.active | length')
          if [ "$CHANGES" -gt 0 ]; then
            echo "::warning::$CHANGES active change(s) in PR"
          fi

      - name: Verify Harness Apply
        run: |
          npm install --save-dev @madebywild/agent-harness-framework
          npx harness validate
          npx harness plan

      - name: Check Spec Coverage
        run: |
          # 检查 PR 中修改的文件是否被活跃 spec 覆盖
          CHANGED_FILES=$(git diff --name-only origin/main...HEAD)
          for file in $CHANGED_FILES; do
            if [[ ! "$file" =~ ^(openspec/|\.harness/|\.github/) ]]; then
              echo "Checking spec coverage for: $file"
              # 这里可以调用自定义脚本检查覆盖度
            fi
          done
```

---

## 4. 配置文件清单

### 4.1 轻量级方案

| 文件路径 | 类型 | 说明 |
|---------|------|------|
| `.harness/manifest.json` | agent-harness | 实体清单和 Registry 配置 |
| `.harness/src/prompts/system.md` | Prompt | 系统提示词 (含 OpenSpec 指引) |
| `.harness/src/skills/openspec-propose/SKILL.md` | Skill | OpenSpec 提案技能 |
| `.harness/src/skills/openspec-apply/SKILL.md` | Skill | OpenSpec 实施技能 |
| `.harness/src/skills/openspec-verify/SKILL.md` | Skill | OpenSpec 验证技能 |
| `.harness/src/skills/openspec-archive/SKILL.md` | Skill | OpenSpec 归档技能 |
| `.harness/src/commands/spec-workflow.md` | Command | 规范工作流命令 |
| `.harness/src/hooks/spec-guard.json` | Hook | 规范守卫钩子 |
| `.harness/src/mcp/openspec.json` | MCP | OpenSpec CLI MCP 配置 |
| `openspec/config.yaml` | OpenSpec | OpenSpec 项目配置 |
| `openspec/specs/*/spec.md` | OpenSpec | 基础规范文件 |

### 4.2 中级方案 (在轻量级基础上新增)

| 文件路径 | 类型 | 说明 |
|---------|------|------|
| `.harness/src/specs/*/spec.md` | Spec (新) | agent-harness 管理的规范实体 |
| `.harness/src/specs/*/spec.overrides.claude.yaml` | Override | Claude 特定规范覆盖 |
| `.harness/src/specs/*/spec.overrides.codex.yaml` | Override | Codex 特定规范覆盖 |
| `.harness/src/specs/*/spec.overrides.copilot.yaml` | Override | Copilot 特定规范覆盖 |
| `.harness/presets/openspec/preset.json` | Preset | OpenSpec 一键启动预设 |
| `.harness/presets/openspec/skills/*/SKILL.md` | Preset 内嵌 | 预设内嵌的 Skill |
| `.harness/presets/openspec/hooks/*.json` | Preset 内嵌 | 预设内嵌的 Hook |
| `.harness/presets/openspec/subagents/*.md` | Preset 内嵌 | 预设内嵌的 Subagent |
| `.harness/presets/openspec/commands/*.md` | Preset 内嵌 | 预设内嵌的 Command |

### 4.3 完整方案 (在中级基础上新增)

| 文件路径 | 类型 | 说明 |
|---------|------|------|
| `.harness/src/hooks/spec-lifecycle.json` | Hook | 完整规范生命周期钩子 |
| `.harness/src/commands/generate-spec.md` | Command | 规范生成命令 |
| `.harness/src/commands/verify-spec.md` | Command | 规范验证命令 |
| `.harness/src/subagents/spec-writer.md` | Subagent | 规范编写子代理 |
| `.harness/src/subagents/spec-reviewer.md` | Subagent | 规范审查子代理 |
| `.harness/src/subagents/spec-archiver.md` | Subagent | 规范归档子代理 |
| `scripts/spec-guard.mjs` | Script | 规范守卫脚本 |
| `.github/workflows/spec-check.yml` | CI/CD | 规范检查 GitHub Action |
| `openspec/schemas/spec-driven/schema.yaml` | OpenSpec | 自定义工作流 Schema |

---

## 5. 工作流示例

### 5.1 示例一: 新功能完整规范流程

**场景**: 为电商平台添加优惠券功能

```bash
# Step 1: 用户启动规范流程
You: /opsx:propose add-coupon-system

# AI (Claude Code) 执行:
# 1. 读取 openspec/config.yaml 获取项目上下文
# 2. 读取 openspec/specs/ 了解现有系统行为
# 3. 创建 openspec/changes/add-coupon-system/
# 4. 生成以下文件:
#    - proposal.md (意图: 用户可以使用优惠券获得折扣)
#    - specs/payments/spec.md (Delta: ADDED 优惠券相关需求)
#    - specs/ui/spec.md (Delta: ADDED 优惠券 UI 需求)
#    - design.md (技术方案: 优惠券引擎 + 结算集成)
#    - tasks.md (实现清单: 14 个子任务)

AI: Created openspec/changes/add-coupon-system/
     ✓ proposal.md — 优惠券系统意图和范围
     ✓ specs/payments/spec.md — 支付领域 Delta Spec
     ✓ specs/ui/spec.md — UI 领域 Delta Spec
     ✓ design.md — 技术方案
     ✓ tasks.md — 14 个实现任务
     Ready for review!

# Step 2: 用户审查后开始实施
You: /opsx:apply

# AI 逐步执行 tasks.md 中的任务:
AI: Working through tasks...
     ✓ 1.1 Create Coupon model and database migration
     ✓ 1.2 Implement coupon validation service
     ✓ 1.3 Add coupon redemption logic to checkout
     ✓ 2.1 Create coupon entry form component
     ✓ 2.2 Add coupon display to cart summary
     ...
     All 14 tasks complete!

# Step 3: 验证实现
You: /opsx:verify

AI: Running 3D verification...
     Completeness: ✓ All requirements have implementation
     Correctness: ✓ Implementation matches spec scenarios
     Coherence: ✓ No contradictions with existing specs
     Verification passed!

# Step 4: 归档
You: /opsx:archive

AI: Archiving add-coupon-system...
     ✓ Merged specs into openspec/specs/payments/spec.md
     ✓ Merged specs into openspec/specs/ui/spec.md
     ✓ Moved to openspec/changes/archive/2026-04-24-add-coupon-system/
     Done!
```

**agent-harness 在此流程中的角色**:

```
用户在 Claude Code 中执行 /opsx:propose
    │
    ├─ Claude Code 读取 .claude/skills/openspec-propose/SKILL.md
    │  (由 agent-harness apply 从 .harness/src/skills/ 自动生成)
    │
    ├─ Claude Code 通过 .mcp.json 中的 openspec MCP 调用 CLI
    │  (由 agent-harness apply 从 .harness/src/mcp/ 自动生成)
    │
    └─ spec-guard hook 在 session_start 时提醒活跃变更
       (由 agent-harness apply 从 .harness/src/hooks/ 自动生成)

# 如果用户切换到 Codex:
# Codex 自动拥有相同的 skills 和 hooks (通过 .codex/ 目录)
# 无需任何额外配置!
```

### 5.2 示例二: 快速修复 (绕过规范)

**场景**: 修复登录页面的 CSS 错位问题

```bash
# Step 1: 用户直接描述问题
You: 登录按钮在移动端错位了，修复一下

# AI 判断: 这是一个单文件 CSS 修复，不需要走规范流程
# (根据系统提示中的 "When to Skip Specs" 指引)

AI: 我来看一下登录页面的 CSS...
    找到问题了: .login-button 缺少 @media 查询的响应式样式。
    修复中...

    ✓ 修改 src/components/LoginForm.css
    ✓ 添加移动端响应式样式

# spec-guard hook (post_tool_use) 检测到文件修改:
# [spec-guard] src/components/LoginForm.css modified
# [spec-guard] This is a trivial fix, spec workflow not required.

# Step 2: 直接提交
You: 提交这个修复

AI: ✓ Committed: fix: correct login button alignment on mobile
```

### 5.3 示例三: 团队协作共享规范

**场景**: 团队成员 A 创建规范，成员 B 在不同 Agent 中实施

```bash
# === 成员 A (使用 Claude Code) ===

# 从组织 Registry 拉取最新规范模板
npx harness registry pull spec auth --registry org-openspec

# 创建新变更
You: /opsx:propose upgrade-auth-to-oauth2

AI: Created openspec/changes/upgrade-auth-to-oauth2/
     ✓ proposal.md
     ✓ specs/auth/spec.md (MODIFIED: OAuth2 requirements)
     ✓ design.md
     ✓ tasks.md

# 提交并推送
git add . && git commit -m "spec: propose OAuth2 upgrade"
git push

# === 成员 B (使用 Codex, 在不同机器上) ===

# 拉取最新代码
git pull

# agent-harness watch 已自动重新生成 .codex/ 配置
# Codex 自动拥有最新的 OpenSpec skills

# 查看活跃变更
You: /opsx:apply upgrade-auth-to-oauth2

AI: Reading change: upgrade-auth-to-oauth2
     Working through tasks...
     ✓ 1.1 Install OAuth2 client library
     ✓ 1.2 Configure OAuth2 provider settings
     ...

# === agent-harness apply 生成的文件对比 ===
#
# Claude Code 看到:
# .claude/skills/openspec-apply/SKILL.md  (从 .harness/src/skills/openspec-apply/)
# .claude/settings.json                   (包含 spec-guard hooks)
# .mcp.json                               (包含 openspec MCP server)
#
# Codex 看到:
# .codex/skills/openspec-apply/SKILL.md   (从 .harness/src/skills/openspec-apply/)
# .codex/config.toml                      (包含 hooks + agents 配置)
#
# 两者内容一致，来自同一数据源!
```

---

## 6. 与 Claude-Code-OpenSpec v4.0 的关系

### 6.1 v4.0 方案回顾

Claude-Code-OpenSpec v4.0 是一个专门针对 Claude Code 的集成方案，包含:

| 组件 | v4.0 内容 |
|------|----------|
| 架构 | 6 层: Memory ← Rules ← Hooks ← Skills ← Agent ← MCP |
| Skills | 12 个 (spec-creator, spec-reviewer, spec-archiver 等) |
| Hooks | 5 个 (session_start, pre_tool_use, post_tool_use 等) |
| Rules | 4 个 (规范触发规则、原子提交规则等) |
| Scripts | 5 个 (history-logic, spec-guard 等) |
| Memory | 3 种 (session, project, spec) |
| 流程 | 双层: 默认直接执行 + "规范一下" 触发 OpenSpec |

### 6.2 agent-harness 带来的改进

| 维度 | v4.0 方案 | agent-harness 方案 | 改进 |
|------|----------|-------------------|------|
| **提供商支持** | 仅 Claude Code | Claude + Codex + Copilot + Cursor | 4x 提供商覆盖 |
| **配置管理** | 手动维护 `.claude/` 下的文件 | `harness apply` 自动生成 | 零手动维护 |
| **配置漂移** | 无检测机制 | Watch 模式 + managed-index.json | 实时检测 |
| **团队共享** | 手动复制文件 | Registry + Preset | 一键分发 |
| **新项目启动** | 手动配置所有文件 | `harness init --preset openspec` | 一键启动 |
| **提供商迁移** | 不支持 | U-Haul 迁移工具 | 无缝迁移 |
| **Override** | 不支持 | 每提供商 YAML 覆盖 | 灵活定制 |
| **版本管理** | 无 | Schema version + doctor + migrate | 安全升级 |

### 6.3 可以简化的部分

v4.0 中许多手动管理的工作，agent-harness 可以自动处理:

```
v4.0 需要手动维护的文件:
  .claude/CLAUDE.md              ← agent-harness: .harness/src/prompts/system.md → apply
  .claude/skills/spec-creator/   ← agent-harness: .harness/src/skills/ → apply
  .claude/settings.json          ← agent-harness: .harness/src/hooks/ → apply
  .claude/commands/spec-*.md     ← agent-harness: .harness/src/commands/ → apply
  .mcp.json                      ← agent-harness: .harness/src/mcp/ → apply

v4.0 需要手动编写的逻辑:
  多提供商配置同步               ← agent-harness: 自动处理
  配置文件格式适配               ← agent-harness: Provider Adapter 自动处理
  文件所有权管理                 ← agent-harness: managed-index.json 自动管理
```

### 6.4 v4.0 中需要保留的部分

以下 v4.0 概念在 agent-harness 方案中仍然需要，但实现方式不同:

| v4.0 概念 | agent-harness 方案中的实现 |
|----------|-------------------------|
| CLAUDE.md 作为项目宪法 | `.harness/src/prompts/system.md` (通过 apply 生成到各提供商) |
| 关键词触发 ("规范一下") | Skill triggers 机制 |
| 会话生命周期钩子 | `.harness/src/hooks/` 实体 |
| 原子提交规则 | 系统提示词中的指引 + Hook 强制 |
| History Logic 深度分析 | Subagent 实体 (spec-reviewer) |
| 双层流程 (默认 + 规范) | 系统提示词中的条件判断指引 |

### 6.5 迁移路径

从 v4.0 迁移到 agent-harness 方案的步骤:

```bash
# Step 1: 安装 agent-harness
npm install --save-dev @madebywild/agent-harness-framework

# Step 2: 使用 U-Haul 迁移现有配置
npx harness init --force
# agent-harness 会检测现有的 .claude/ 文件并导入

# Step 3: 手动迁移 v4.0 的 Skills
# 将 .claude/skills/spec-*/ 内容复制到 .harness/src/skills/openspec-*/
for skill in .claude/skills/spec-*/; do
  skill_name=$(basename "$skill")
  npx harness add skill "openspec-${skill_name#spec-}"
  cp -r "$skill"* ".harness/src/skills/openspec-${skill_name#spec-}/"
done

# Step 4: 迁移 Hooks
# 将 v4.0 的 hook 逻辑转换为 agent-harness hook 格式
# 参见 .harness/src/hooks/spec-lifecycle.json

# Step 5: 迁移 Commands
npx harness add command spec-workflow
# 编辑 .harness/src/commands/spec-workflow.md

# Step 6: 验证并生成
npx harness validate
npx harness plan    # 预览变更
npx harness apply   # 生成所有提供商配置

# Step 7: 对比验证
# 确认生成的 .claude/ 文件与 v4.0 手动维护的文件内容一致
diff -r .claude/ .claude.backup/

# Step 8: 清理
rm -rf .claude.backup/
```

---

## 7. 优缺点分析

### 7.1 优势

| 优势 | 说明 |
|------|------|
| **多提供商统一管理** | 一处编写 OpenSpec 配置，自动同步到 Claude/Codex/Copilot/Cursor |
| **零配置漂移** | Watch 模式 + managed-index.json 确保生成文件与源文件一致 |
| **团队级分发** | Registry + Preset 实现组织级 OpenSpec 工作流标准化 |
| **快速启动** | `harness init --preset openspec` 新项目 30 秒内完成配置 |
| **灵活覆盖** | 每个提供商可以有特定的 OpenSpec 行为调整 |
| **安全迁移** | U-Haul 工具支持从现有配置无缝迁移 |
| **版本管理** | Schema version + doctor + migrate 确保配置升级安全 |
| **规范质量** | OpenSpec 的 Delta Spec + 3D 验证确保开发质量 |

### 7.2 劣势和风险

| 劣势/风险 | 说明 | 缓解措施 |
|----------|------|---------|
| **学习曲线** | 需要同时理解 agent-harness 和 OpenSpec 两个框架 | 提供详细的 Preset 和文档 |
| **中级/完整方案需要 Fork** | 扩展实体类型需要修改 agent-harness 源码 | 先从轻量级方案开始，逐步升级 |
| **两个工具的版本兼容** | agent-harness 和 OpenSpec 各自独立迭代，可能产生兼容问题 | 锁定版本，定期测试兼容性 |
| **配置复杂度** | 完整方案的配置文件数量较多 | 使用 Preset 简化，分层实施 |
| **性能开销** | Watch 模式同时监控 `.harness/` 和 `openspec/` 目录 | 合理设置 debounce 间隔 |
| **上游合并风险** | Fork 的修改可能与 agent-harness 上游更新冲突 | 积极贡献上游，减少 Fork 差异 |
| **OpenSpec CLI 依赖** | MCP 配置依赖全局安装的 openspec CLI | 使用 `npx` 确保可用性 |
| **Hook 执行延迟** | 规范守卫 Hook 在每次工具调用时执行，可能影响性能 | 使用 `best_effort` 模式，设置合理超时 |

### 7.3 各层次适用场景

| 方案 | 适用场景 | 团队规模 | 实施成本 |
|------|---------|---------|---------|
| **轻量级** | 个人项目、小团队、快速验证 | 1-3 人 | 低 (1-2 小时) |
| **中级** | 中型团队、需要规范实体管理 | 3-10 人 | 中 (2-5 天开发) |
| **完整** | 大型团队、企业级规范驱动开发 | 10+ 人 | 高 (1-2 周开发) |

**决策树**:

```
是否需要多提供商支持?
├── 否 → 直接使用 OpenSpec (无需 agent-harness)
└── 是 → 是否需要团队级配置共享?
    ├── 否 → 轻量级方案 (Skill + Hook + Command)
    └── 是 → 是否需要原生 spec 实体管理?
        ├── 否 → 轻量级方案 + Registry
        └── 是 → 中级方案 (Fork + 扩展实体)
            └── 是否需要 CI/CD + 自动验证?
                ├── 否 → 中级方案
                └── 是 → 完整方案
```

---

## 8. 实施路线图

### Phase 1: 轻量级方案 (今天，零代码修改)

**时间估计**: 1-2 小时

**步骤**:

| # | 任务 | 预计时间 |
|---|------|---------|
| 1 | `npx harness init` 初始化 agent-harness | 5 分钟 |
| 2 | `npx openspec init` 初始化 OpenSpec | 5 分钟 |
| 3 | 创建 4 个 OpenSpec Skill 实体 | 30 分钟 |
| 4 | 创建 spec-workflow Command | 10 分钟 |
| 5 | 创建 spec-guard Hook | 15 分钟 |
| 6 | 创建 openspec MCP 配置 | 5 分钟 |
| 7 | 编辑系统提示词添加 OpenSpec 指引 | 15 分钟 |
| 8 | `npx harness apply` 生成所有提供商配置 | 2 分钟 |
| 9 | 验证各提供商的 OpenSpec 功能 | 15 分钟 |

**交付物**:
- `.harness/` 目录完整配置
- 各提供商目录下的 OpenSpec skills/hooks/commands
- 可工作的 `/opsx:propose` → `/opsx:apply` → `/opsx:archive` 流程

### Phase 2: 中级方案 (Fork + 扩展 agent-harness)

**时间估计**: 2-5 个工作日

**步骤**:

| # | 任务 | 预计时间 |
|---|------|---------|
| 1 | Fork agent-harness 仓库 | 30 分钟 |
| 2 | 在 manifest-schema 中新增 `spec` 实体类型 | 2 小时 |
| 3 | 为 4 个 Provider Adapter 实现 `renderSpec()` | 4 小时 |
| 4 | 扩展 CLI 支持 `add spec` / `remove spec` | 3 小时 |
| 5 | 创建 OpenSpec Preset | 2 小时 |
| 6 | 创建组织级 Registry 仓库 | 2 小时 |
| 7 | 编写测试用例 | 4 小时 |
| 8 | 文档更新 | 2 小时 |

**交付物**:
- Fork 的 agent-harness 支持 `spec` 实体类型
- OpenSpec Preset (`npx harness init --preset openspec`)
- 组织级 Registry 仓库
- 完整的测试覆盖

### Phase 3: 完整方案 (贡献上游或维护 Fork)

**时间估计**: 1-2 周

**步骤**:

| # | 任务 | 预计时间 |
|---|------|---------|
| 1 | 实现规范生命周期 Hook 系统 | 1 天 |
| 2 | 编写 spec-guard.mjs 守卫脚本 | 1 天 |
| 3 | 创建规范子代理 (writer/reviewer/archiver) | 1 天 |
| 4 | 扩展 Watch 模式监控 openspec/ 目录 | 0.5 天 |
| 5 | 实现跨提供商规范一致性验证 | 1 天 |
| 6 | 创建 CI/CD GitHub Actions | 0.5 天 |
| 7 | 创建 /generate-spec 和 /verify-spec 命令 | 1 天 |
| 8 | 端到端测试和文档 | 2 天 |
| 9 | (可选) 提交 PR 到 agent-harness 上游 | 1 天 |

**交付物**:
- 完整的规范驱动工作流
- CI/CD 集成
- 规范子代理
- 自动验证系统
- (可选) agent-harness 上游 PR

### 里程碑时间线

```
Week 1          Week 2          Week 3          Week 4
├───────────────┼───────────────┼───────────────┤
│               │               │               │
│ Phase 1       │ Phase 2       │ Phase 3       │
│ (轻量级)      │ (中级)        │ (完整)        │
│ 1-2 小时      │ 2-5 天        │ 1-2 周        │
│               │               │               │
│ ✓ 立即可用    │ ✓ Fork 开发   │ ✓ 生产就绪    │
│ ✓ 验证价值    │ ✓ 团队共享    │ ✓ CI/CD       │
│               │ ✓ Preset      │ ✓ 自动验证    │
│               │               │ ✓ 上游贡献    │
└───────────────┴───────────────┴───────────────┘
```

---

## 9. 总结

### 核心价值

agent-harness + OpenSpec 的集成实现了 **"配置一次，处处规范"** 的目标:

1. **agent-harness 解决了"配置分发"问题**: OpenSpec 的 Skills、Hooks、Commands、Subagents 从 `.harness/` 单一数据源自动生成到所有 AI Agent 提供商
2. **OpenSpec 解决了"质量保障"问题**: Delta Spec + 3D 验证确保所有 Agent 的输出符合规范
3. **Registry + Preset 解决了"团队标准化"问题**: 组织级 OpenSpec 工作流一键分发到所有项目

### 推荐路径

- **个人开发者**: 从 Phase 1 轻量级方案开始，30 分钟内即可获得多提供商的 OpenSpec 支持
- **小团队**: Phase 1 + Registry，实现团队级配置共享
- **中大型团队**: Phase 2 中级方案，获得原生 spec 实体管理和 Preset 启动
- **企业级**: Phase 3 完整方案，获得 CI/CD 集成和自动验证

### 与 v4.0 的关系

本方案是 Claude-Code-OpenSpec v4.0 的**多提供商演进版**。v4.0 的核心概念 (规范驱动、生命周期钩子、双层流程) 全部保留，但通过 agent-harness 的配置管理能力，消除了手动维护多提供商配置的负担。

### 下一步行动

1. **立即**: 执行 Phase 1 轻量级方案，验证 agent-harness + OpenSpec 的协同效果
2. **短期**: 根据实际使用反馈，决定是否需要 Phase 2 的 spec 实体类型
3. **中期**: 考虑向 agent-harness 上游贡献 spec 实体类型支持
4. **长期**: 探索 OpenSpec 的 Requirement Fingerprinting (SHA-256) 和 Change Stacking (dependsOn) 与 agent-harness 的集成可能性

---

> **附录: 关键项目链接**
> - agent-harness: https://github.com/madebywild/agent-harness
> - OpenSpec: https://github.com/Fission-AI/OpenSpec
> - agent-harness 架构文档: `docs/architecture.md`
> - OpenSpec 概念文档: `docs/concepts.md`
> - OpenSpec 工作流文档: `docs/opsx.md`
