---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_权限安全机制]]
ingest_group: claude-code-架构分析
---

# Claude Code 权限安全机制深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 目录

1. [权限安全全景](#1-权限安全全景)
2. [权限判断完整流程](#2-权限判断完整流程)
3. [权限模式详解](#3-权限模式详解)
4. [三层权限规则](#4-三层权限规则)
5. [文件系统权限](#5-文件系统权限)
6. [Bash 安全](#6-bash-安全)
7. [ML 分类器（Auto 模式）](#7-ml-分类器auto-模式)
8. [Hook 权限扩展](#8-hook-权限扩展)
9. [拒绝追踪与限制](#9-拒绝追踪与限制)
10. [权限请求 UI](#10-权限请求-ui)
11. [安全架构总结](#11-安全架构总结)

---

## 1. 权限安全全景

### 1.1 核心问题

LLM 可以生成任意工具调用，包括删除文件、执行恶意命令、泄露敏感信息等危险操作。权限安全机制确保 LLM **"能做事但不能做坏事"**。

### 1.2 纵深防御架构

```
┌─────────────────────────────────────────────────────────────┐
│                    权限安全纵深防御                           │
│                                                             │
│  第 1 层: 规则检查                                          │
│  └─ Deny → Ask → Tool 自检 → 安全检查 → Allow              │
│                                                             │
│  第 2 层: 模式控制                                          │
│  └─ Default / Auto / Bypass / DontAsk / Plan               │
│                                                             │
│  第 3 层: ML 分类器                                         │
│  └─ Auto 模式下 LLM 判断安全性                               │
│                                                             │
│  第 4 层: Hook 扩展                                         │
│  └─ PreToolUse / PostToolUse / PermissionRequest            │
│                                                             │
│  第 5 层: 运行时保护                                        │
│  └─ 文件系统沙箱 / Bash 5 层安全 / 路径安全                 │
│                                                             │
│  第 6 层: 审计追踪                                          │
│  └─ 拒绝追踪 / 连续拒绝限制 / 会话持久化                    │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 关键源码文件

| 文件 | 功能 | 行数 |
|------|------|------|
| `src/utils/permissions/permissions.ts` | 权限判断核心逻辑 | ~1320 |
| `src/utils/permissions/filesystem.ts` | 文件系统权限 | ~1800 |
| `src/utils/permissions/PermissionMode.ts` | 权限模式定义 | ~50 |
| `src/utils/permissions/denialTracking.ts` | 拒绝追踪 | ~80 |
| `src/utils/permissions/permissionSetup.ts` | 权限设置/切换 | ~650 |
| `src/utils/permissions/dangerousPatterns.ts` | 危险模式定义 | ~100 |
| `src/utils/permissions/bashClassifier.ts` | Bash 分类器 | ~200 |
| `src/utils/permissions/yoloClassifier.ts` | ML 分类器 | ~300 |
| `src/utils/permissions/classifierDecision.ts` | 分类器决策 | ~150 |
| `src/hooks/useCanUseTool.tsx` | 权限检查 Hook | ~200 |
| `src/components/permissions/PermissionRequest.tsx` | 权限请求 UI | ~300 |
| `src/services/tools/toolHooks.ts` | 工具 Hook 执行 | ~500 |

---

## 2. 权限判断完整流程

### 2.1 两阶段架构

```
canUseTool(tool, input, context, message, toolUseID)
    │
    ├─ 阶段一: hasPermissionsToUseToolInner() — 规则判断
    │   ├─ Step 0: 中止检查
    │   ├─ Step 1a: Deny 规则匹配
    │   ├─ Step 1b: Ask 规则匹配
    │   ├─ Step 1c: 工具自身检查
    │   ├─ Step 1d: 工具拒绝结果
    │   ├─ Step 1e: 强制交互检查 ⚡绕过免疫
    │   ├─ Step 1f: 内容级 Ask 规则 ⚡绕过免疫
    │   ├─ Step 1g: 安全检查 ⚡绕过免疫
    │   ├─ Step 2a: 模式绕过
    │   ├─ Step 2b: Allow 规则匹配
    │   └─ Step 3: passthrough → ask
    │
    └─ 阶段二: hasPermissionsToUseTool() — 模式转换
        ├─ allow → 重置拒绝计数 → 返回
        ├─ deny → 记录拒绝 → 返回
        └─ ask → 根据模式处理:
            ├─ dontAsk → 转为 deny
            ├─ auto → ML 分类器
            ├─ 无头代理 → PermissionRequest Hook
            └─ default → 交互式对话框
```

### 2.2 阶段一：规则判断详解

**源码**: `src/utils/permissions/permissions.ts` 第 1158-1319 行

| 步骤 | 名称 | 判断条件 | 结果 |
|------|------|----------|------|
| **0** | 中止检查 | `abortController.signal.aborted` | 抛出 `AbortError` |
| **1a** | 工具级拒绝 | `getDenyRuleForTool()` 匹配 | `deny` |
| **1b** | 工具级询问 | `getAskRuleForTool()` 匹配（沙箱 Bash 除外） | `ask` |
| **1c** | 工具自身检查 | `tool.checkPermissions(input, context)` | `passthrough`/`allow`/`ask`/`deny` |
| **1d** | 工具拒绝 | `toolPermissionResult.behavior === 'deny'` | `deny` |
| **1e** | 强制交互 | `tool.requiresUserInteraction()` 且结果为 `ask` | `ask` ⚡ |
| **1f** | 内容级 Ask | 用户显式配置的 ask 规则 | `ask` ⚡ |
| **1g** | 安全检查 | `.git/`、`.claude/`、shell 配置等 | `ask` ⚡ |
| **2a** | 模式绕过 | `bypassPermissions` 或 `plan + bypass` | `allow` |
| **2b** | 工具级允许 | `toolAlwaysAllowedRule()` 匹配 | `allow` |
| **3** | passthrough | `behavior === 'passthrough'` | 转为 `ask` |

### 2.3 绕过免疫（Bypass-Immune）

步骤 1e、1f、1g 是 **绕过免疫** 的，即使在 `bypassPermissions` 模式下也会强制执行：

```typescript
// 即使 bypass 模式，以下情况仍需询问用户:
// 1e: 需要用户交互的工具（如 AskUserQuestion）
// 1f: 用户显式配置的内容级 ask 规则（如 Bash(npm publish:*)）
// 1g: 安全检查（.git/、.claude/、.vscode/、shell 配置文件）
```

### 2.4 阶段二：模式转换详解

**源码**: `src/utils/permissions/permissions.ts` 第 473-956 行

```
hasPermissionsToUseToolInner 返回结果
    │
    ├─ behavior === 'allow'
    │   └─ 重置连续拒绝计数 → 返回 allow
    │
    ├─ behavior === 'deny'
    │   └─ 记录拒绝 → 返回 deny
    │
    └─ behavior === 'ask'
        │
        ├─ mode === 'dontAsk' → 转为 deny
        │
        ├─ mode === 'auto' → 进入 ML 分类器流程
        │   ├─ 安全工具白名单 → 直接 allow
        │   ├─ acceptEdits 快速路径 → 直接 allow
        │   ├─ 调用分类器 API
        │   │   ├─ shouldBlock: false → allow
        │   │   ├─ shouldBlock: true → deny
        │   │   └─ 不可用 → fail-closed/fail-open
        │   └─ 达到拒绝限制 → 回退到 ask
        │
        ├─ shouldAvoidPermissionPrompts（无头代理）
        │   └─ 运行 PermissionRequest Hooks → 无决策则 deny
        │
        └─ default → 交互式权限对话框
```

---

## 3. 权限模式详解

### 3.1 六种权限模式

| 模式 | 标题 | 外部可见 | 说明 |
|------|------|----------|------|
| `default` | Default | ✅ | 默认模式，敏感操作需用户确认 |
| `plan` | Plan Mode | ✅ | 计划模式，只读操作 |
| `acceptEdits` | Accept Edits | ✅ | 自动接受工作目录内的编辑 |
| `bypassPermissions` | Bypass Permissions | ✅ | 绕过所有权限（受安全门控） |
| `dontAsk` | Don't Ask | ✅ | 不询问，直接拒绝未授权操作 |
| `auto` | Auto Mode | ❌ | ML 分类器自动判断（ant-only） |

### 3.2 模式切换逻辑

```typescript
// src/utils/permissions/permissionSetup.ts
function transitionPermissionMode(from, to) {
  // 1. 相同模式 → 直接返回
  // 2. 进入 auto → 门控检查 → 剥离危险权限 → 激活分类器
  // 3. 离开 auto → 恢复危险权限 → 记录退出附件
  // 4. 进入 plan → 保存 prePlanMode
  // 5. 离开 plan → 标记 hasExitedPlanMode
}
```

### 3.3 Auto 模式门控

进入 Auto 模式需要通过多重门控：

```
GrowthBook 配置: tengu_auto_mode_config.enabled
    │
    ├─ 'disabled' → 拒绝进入
    ├─ 'opt-in' → 需要用户主动选择
    └─ 'enabled' → 继续
        │
设置检查: settings.disableAutoMode !== 'disable'
    │
模型检查: modelSupportsAutoMode(mainModel)
    │
断路器检查: !isAutoModeCircuitBroken()
    │
    ▼
进入 Auto 模式
├─ stripDangerousPermissionsForAutoMode() — 剥离危险 allow 规则
└─ setAutoModeActive(true)
```

### 3.4 Bypass 模式门控

```
GrowthBook 配置: !tengu_disable_bypass_permissions_mode
    │
设置检查: settings.permissions.disableBypassPermissionsMode !== 'disable'
    │
环境检查: 非 CCR 远程环境
    │
    ▼
允许进入 Bypass 模式
（但绕过免疫的安全检查仍然生效）
```

---

## 4. 三层权限规则

### 4.1 规则结构

```typescript
type PermissionRule = {
  source: PermissionRuleSource  // 规则来源
  ruleBehavior: 'allow' | 'deny' | 'ask'
  ruleValue: {
    toolName: string       // 工具名: "Bash", "FileEdit", "mcp__server__tool"
    ruleContent?: string   // 可选内容: "prefix:*", "npm publish:*"
  }
}
```

### 4.2 规则来源优先级

```typescript
PERMISSION_RULE_SOURCES = [
  'policySettings',    // 组织策略（最高优先级）
  'flagSettings',      // Feature Flag
  'localSettings',     // 本地设置 (.claude/settings.local.json)
  'projectSettings',   // 项目设置 (.claude/settings.json)
  'userSettings',      // 用户设置 (~/.claude/settings.json)
  'cliArg',            // CLI --allowed-tools 参数
  'command',           // 命令注入
  'session',           // 会话级（运行时添加）
]
```

### 4.3 规则匹配逻辑

**工具级匹配**:
```typescript
// 精确匹配: "Bash" → 匹配 BashTool
// MCP 服务器级: "mcp__server1" → 匹配 mcp__server1__tool1, mcp__server1__tool2
// MCP 通配符: "mcp__server1__*" → 匹配服务器下所有工具
```

**内容级匹配**（文件系统规则使用 gitignore 库）:
```typescript
// 路径前缀:
//   "//path" → 根目录相对
//   "~/path" → 用户主目录相对
//   "/path"  → 设置文件所在目录相对
//   "path"   → 当前工作目录相对

// 大小写归一化（防御大小写绕过）
// 同时检查原始路径和符号链接解析后的路径
```

**Bash 特殊语法**:
```
Bash                    → 匹配所有 Bash 命令
Bash(git commit:*)      → 匹配以 "git commit" 开头的命令
Bash(npm run:*)         → 匹配 "npm run" 后跟任意内容
Bash(prompt: ...)       → 自然语言描述匹配（BASH_CLASSIFIER）
Bash(python*)           → 通配符匹配
```

### 4.4 权限更新操作

```typescript
type PermissionUpdate =
  | { type: 'addRules'; destination; rules; behavior }
  | { type: 'replaceRules'; destination; rules; behavior }
  | { type: 'removeRules'; destination; rules; behavior }
  | { type: 'setMode'; destination; mode }
  | { type: 'addDirectories'; destination; directories }
  | { type: 'removeDirectories'; destination; directories }
```

---

## 5. 文件系统权限

### 5.1 危险文件列表

```typescript
// src/utils/permissions/filesystem.ts
DANGEROUS_FILES = [
  '.gitconfig', '.gitmodules',     // Git 配置
  '.bashrc', '.bash_profile',       // Shell 配置
  '.zshrc', '.zprofile', '.profile', // Zsh 配置
  '.ripgreprc',                      // 搜索配置
  '.mcp.json', '.claude.json',       // Claude 配置
]
```

### 5.2 危险目录列表

```typescript
DANGEROUS_DIRECTORIES = [
  '.git',     // Git 仓库
  '.vscode',  // VS Code 配置
  '.idea',    // IntelliJ 配置
  '.claude',  // Claude 配置
]
```

### 5.3 写权限检查流程

```
checkWritePermissionForTool(filePath)
    │
    ├─ 1. Deny 规则匹配（原始路径 + 符号链接解析路径）
    ├─ 2. 内部可编辑路径检查
    ├─ 3. .claude/** session 级 allow 规则
    ├─ 4. 安全验证（Windows 模式 + Claude 配置 + 危险文件）
    ├─ 5. Ask 规则匹配
    ├─ 6. acceptEdits 模式 + 工作目录内 → allow
    ├─ 7. Allow 规则匹配
    └─ 8. 默认 → ask
```

### 5.4 读权限检查流程

```
checkReadPermissionForTool(filePath)
    │
    ├─ 1. UNC 路径防御
    ├─ 2. Windows 可疑路径检测
    ├─ 3. Read-specific deny 规则
    ├─ 4. Read-specific ask 规则
    ├─ 5. 编辑权限隐含读取权限
    ├─ 6. 工作目录内 → allow
    ├─ 7. 内部可读路径 → allow
    ├─ 8. Allow 规则匹配
    └─ 9. 默认 → ask
```

### 5.5 内部路径（Harness 控制）

**可编辑路径**（免权限写入）:

| 路径 | 说明 |
|------|------|
| `{plansDir}/{planSlug}.md` | 会话计划文件 |
| `/tmp/claude-{uid}/{cwd}/{sessionId}/scratchpad/` | 临时文件（0o700 权限） |
| `~/.claude/jobs/{jobDir}/` | 模板任务目录（需 hijack + symlink guard） |
| `~/.claude/memdir/` | 跨会话持久记忆 |
| `{cwd}/.claude/launch.json` | 桌面预览配置 |

**可读路径**（免权限读取）:

| 路径 | 说明 |
|------|------|
| `{projectDir}/{sessionId}/session-memory/` | 会话内存 |
| `~/.claude/projects/{sanitized-cwd}/...` | 项目目录 |
| `/tmp/claude-{uid}/{sanitized-cwd}/` | 项目临时目录 |
| `~/.claude/tasks/` | 任务目录 |
| `~/.claude/teams/` | 团队目录 |
| `/tmp/claude-{uid}/bundled-skills/{VERSION}/{nonce}/` | 打包技能（进程级随机 nonce） |

### 5.6 Windows 攻击向量检测

```
检测以下攻击向量:
├─ NTFS Alternate Data Streams: file.txt::$DATA
├─ 8.3 短名称: GIT~1, CLAUDE~1
├─ 长路径前缀: \\?\C:\..., //?/C:/...
├─ 尾部点/空格: .git., .claude （Windows 自动去除）
├─ DOS 设备名: .git.CON, .bashrc.AUX
├─ 三个以上连续点: .../file.txt
└─ UNC 路径: \\server\share
```

---

## 6. Bash 安全

### 6.1 危险命令模式

**跨平台代码执行入口**:
```
python, python3, python2, node, deno, tsx, ruby, perl, php, lua,
npx, bunx, npm run, yarn run, pnpm run, bun run,
bash, sh, ssh
```

**Bash 额外危险模式**:
```
zsh, fish, eval, exec, env, xargs, sudo
+ ant-only: fa run, coo, gh, gh api, curl, wget, git, kubectl, aws, gcloud, gsutil
```

**PowerShell 危险模式**:
```
pwsh, powershell, cmd, wsl, iex, invoke-expression, icm,
invoke-command, start-process, start-job, start-threadjob,
register-objectevent, register-engineevent, new-pssession,
enter-pssession, add-type, new-object
```

### 6.2 危险权限检测

```typescript
// src/utils/permissions/permissionSetup.ts
// isDangerousBashPermission() 检测以下规则形状:
// - 工具级 allow（无 ruleContent）: Bash, Bash(*)
// - 精确匹配: python, node
// - 前缀语法: python:*, npm run:*
// - 尾部通配符: python*, npm run*
// - 空格通配符: python *
// - 参数通配符: python -*
```

### 6.3 Auto 模式权限剥离

```typescript
// 进入 auto 模式时，自动移除所有危险 allow 规则
stripDangerousPermissionsForAutoMode()

// 被移除的规则保存在 strippedDangerousRules 中
// 退出 auto 模式时恢复
restoreDangerousPermissions()
```

### 6.4 Bash 分类器

Bash 工具有独立的命令级分类器（`BASH_CLASSIFIER` feature flag）：

```
命令生成时:
└─ startSpeculativeClassifierCheck() — 投机性预计算（后台运行）

权限对话框显示时:
└─ 异步分类器检查 — 2 秒超时
    ├─ 高置信度匹配 → 自动允许
    └─ 超时/不确定 → 显示对话框

支持 prompt: 规则语法:
└─ Bash(prompt: list all files in the project) — 自然语言描述匹配
```

---

## 7. ML 分类器（Auto 模式）

### 7.1 分类器架构

```
┌─────────────────────────────────────────────────────────────┐
│  ML 分类器（Auto 模式核心）                                  │
│                                                             │
│  两种模式:                                                  │
│  ├─ Tool Use 分类器（默认）                                  │
│  │   └─ 使用 classify_result 工具，返回结构化 JSON          │
│  │                                                          │
│  └─ XML 两阶段分类器（twoStageClassifier 配置）              │
│      ├─ Stage 1 (Fast): max_tokens=64, 快速 yes/no          │
│      └─ Stage 2 (Thinking): max_tokens=4096, 链式思考       │
│                                                             │
│  三种变体: both（默认）, fast, thinking                     │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 分类器输入

```
┌─────────────────────────────────────────────────┐
│  分类器输入构建                                    │
│                                                  │
│  1. 系统提示: 基础提示 + 权限模板                │
│                                                  │
│  2. 用户自定义规则 (settings.autoMode):           │
│     ├─ allow: 允许的操作描述                      │
│     ├─ soft_deny: 软拒绝的操作描述                │
│     └─ environment: 环境信息                      │
│                                                  │
│  3. CLAUDE.md 内容: 项目指令                      │
│                                                  │
│  4. 对话记录:                                     │
│     ├─ 用户文本消息                               │
│     └─ 助手 tool_use 块                          │
│     （排除助手文本，防止模型自影响）               │
│                                                  │
│  5. 待分类动作: 当前工具调用的序列化              │
└─────────────────────────────────────────────────┘
```

### 7.3 安全工具白名单

以下工具跳过分类器直接允许：

```
FileRead, Grep, Glob, LSP, ToolSearch,
ListMcpResources, ReadMcpResource,
TodoWrite, TaskCreate, TaskGet, TaskUpdate, TaskList, TaskStop, TaskOutput,
AskUserQuestion, EnterPlanMode, ExitPlanMode,
TeamCreate, TeamDelete, SendMessage, Workflow, Sleep
```

### 7.4 分类器结果处理

| 结果 | 处理 |
|------|------|
| `shouldBlock: false` | 允许，重置拒绝计数 |
| `shouldBlock: true` + `transcriptTooLong` | headless 中止；交互模式回退手动审批 |
| `shouldBlock: true` + `unavailable` | fail-closed（拒绝）或 fail-open（回退） |
| `shouldBlock: true` | 记录拒绝，检查拒绝限制 |

### 7.5 Fail-Closed 机制

```typescript
CLASSIFIER_FAIL_CLOSED_REFRESH_MS = 30 * 60 * 1000  // 30 分钟

// 当分类器 API 不可用时:
// - fail-closed: 拒绝操作并提示重试
// - fail-open: 回退到正常权限流程
// 通过 GrowthBook 配置 tengu_iron_gate_closed 控制
```

---

## 8. Hook 权限扩展

### 8.1 权限相关 Hook 事件

| Hook 事件 | 触发时机 | 权限影响 |
|-----------|----------|----------|
| `PreToolUse` | 工具执行前 | 可返回 allow/deny/ask，可修改输入 |
| `PostToolUse` | 工具执行后 | 可阻止后续、添加上下文、修改 MCP 输出 |
| `PostToolUseFailure` | 工具失败后 | 可添加上下文、阻止后续 |
| `PermissionRequest` | 权限请求时（无头代理） | 可允许或拒绝，可更新权限规则 |
| `PermissionDenied` | 权限被拒绝后 | 通知用途 |

### 8.2 PreToolUse Hook 权限决策

```typescript
// resolveHookPermissionDecision()
// 关键安全约束: Hook allow 不覆盖 deny/ask 规则

Hook 返回 allow:
  ├─ 工具需要用户交互 + Hook 提供了 updatedInput → 视为交互已满足
  └─ 否则仍需 canUseTool 检查（deny/ask 规则优先于 Hook allow）

Hook 返回 deny: 直接拒绝
Hook 返回 ask: 进入正常权限流程（带 forceDecision）
Hook 无决策: 正常权限流程
```

### 8.3 PermissionRequest Hook（无头代理专用）

```
无头/异步代理中:
    │
    ├─ 运行 PermissionRequest Hooks
    │   ├─ Hook 返回 allow → 允许（可附带权限更新）
    │   ├─ Hook 返回 deny → 拒绝（可中断）
    │   └─ Hook 失败 → 回退到自动拒绝
    │
    └─ 无 Hook 决策 → 自动拒绝
```

---

## 9. 拒绝追踪与限制

### 9.1 追踪状态

```typescript
type DenialTrackingState = {
  consecutiveDenials: number  // 连续拒绝次数
  totalDenials: number        // 总拒绝次数
}
```

### 9.2 拒绝限制

```typescript
DENIAL_LIMITS = {
  maxConsecutive: 3,  // 连续拒绝 3 次 → 回退到 ask
  maxTotal: 20,       // 总拒绝 20 次 → 重置计数器
}
```

### 9.3 拒绝处理

```
recordDenial(state):
  consecutiveDenials++
  totalDenials++

recordSuccess(state):
  consecutiveDenials = 0  // 总次数不重置

shouldFallbackToPrompting(state):
  consecutiveDenials >= 3 || totalDenials >= 20 → true
```

### 9.4 达到限制时的处理

| 场景 | 处理 |
|------|------|
| 达到限制 + 交互模式 | 回退到 `ask`，让用户审查 |
| 达到限制 + 无头模式 | 抛出 `AbortError`，终止代理 |
| 达到总限制(20) | 重置计数器（给用户再次机会） |
| 达到连续限制(3) | 不重置（下次成功才会重置） |

---

## 10. 权限请求 UI

### 10.1 权限请求组件分发

```typescript
// src/components/permissions/PermissionRequest.tsx
// 根据工具类型分发到不同的权限请求组件:

| 工具 | 组件 |
|------|------|
| FileEditTool | FileEditPermissionRequest |
| FileWriteTool | FileWritePermissionRequest |
| BashTool | BashPermissionRequest |
| PowerShellTool | PowerShellPermissionRequest |
| WebFetchTool | WebFetchPermissionRequest |
| NotebookEditTool | NotebookEditPermissionRequest |
| GlobTool / GrepTool / FileReadTool | FilesystemPermissionRequest |
| EnterPlanModeTool | EnterPlanModePermissionRequest |
| ExitPlanModeV2Tool | ExitPlanModePermissionRequest |
| SkillTool | SkillPermissionRequest |
| AskUserQuestionTool | AskUserQuestionPermissionRequest |
| 其他 | FallbackPermissionRequest |
```

### 10.2 交互式权限对话框流程

```
权限请求触发
    │
    ├─ 显示工具名称、操作描述、影响范围
    │
    ├─ 用户选择:
    │   ├─ Allow Once → 本次允许
    │   ├─ Allow Always → 添加 alwaysAllow 规则
    │   ├─ Deny Once → 本次拒绝
    │   └─ Deny Always → 添加 alwaysDeny 规则
    │
    └─ 返回 PermissionDecision
```

---

## 11. 安全架构总结

### 11.1 七大安全原则

```
┌─────────────────────────────────────────────────────────────┐
│  1. 纵深防御                                               │
│     deny → ask → tool.checkPermissions → safetyCheck        │
│     → mode → allow → ML classifier → Hook                  │
│                                                             │
│  2. 绕过免疫                                               │
│     安全检查（1e/1f/1g）在任何模式下都不可绕过               │
│                                                             │
│  3. 路径安全                                               │
│     大小写归一化、符号链接解析、Windows 攻击检测              │
│     进程级随机 nonce、UID 隔离、0o700 权限                  │
│                                                             │
│  4. Auto 模式安全                                          │
│     危险权限自动剥离、ML 分类器、两阶段分类                  │
│     fail-closed 机制、拒绝限制回退                          │
│                                                             │
│  5. Hook 安全约束                                          │
│     Hook allow 不覆盖 deny/ask 规则                         │
│     无头代理有专用 PermissionRequest hook                    │
│                                                             │
│  6. 审计追踪                                               │
│     拒绝追踪、连续拒绝限制、会话持久化                       │
│                                                             │
│  7. 最小权限默认                                           │
│     isConcurrencySafe 默认 false                            │
│     isReadOnly 默认 false                                  │
│     默认模式为 ask（需用户确认）                             │
└─────────────────────────────────────────────────────────────┘
```

### 11.2 一次工具调用的完整权限路径

```
LLM 输出: tool_use: BashTool{command: "rm -rf /tmp/test"}
    │
    ├─ Step 1a: Deny 规则? → 无匹配
    ├─ Step 1b: Ask 规则? → 无匹配
    ├─ Step 1c: tool.checkPermissions() → passthrough
    ├─ Step 1e: requiresUserInteraction? → false
    ├─ Step 1f: 内容级 Ask? → 无匹配
    ├─ Step 1g: 安全检查? → /tmp/ 不在危险路径
    ├─ Step 2a: bypassPermissions? → false
    ├─ Step 2b: Allow 规则? → 无匹配
    ├─ Step 3: passthrough → ask
    │
    ├─ 模式: default → 交互式对话框
    │
    ├─ PreToolUse Hook 执行 → 无决策
    │
    ├─ 显示 BashPermissionRequest UI:
    │   "BashTool: rm -rf /tmp/test"
    │   [Allow Once] [Allow Always] [Deny]
    │
    ├─ 用户选择: Allow Once
    │
    └─ 执行工具 → 返回结果
```

---

## 附录：关键源码文件索引

| 文件 | 功能 |
|------|------|
| `src/utils/permissions/permissions.ts` | 权限判断核心（hasPermissionsToUseTool） |
| `src/utils/permissions/filesystem.ts` | 文件系统权限（读写检查、路径安全） |
| `src/utils/permissions/PermissionMode.ts` | 权限模式类型定义 |
| `src/utils/permissions/permissionSetup.ts` | 权限设置、模式切换、危险权限检测 |
| `src/utils/permissions/denialTracking.ts` | 拒绝追踪状态 |
| `src/utils/permissions/dangerousPatterns.ts` | 危险命令模式列表 |
| `src/utils/permissions/bashClassifier.ts` | Bash 命令级分类器 |
| `src/utils/permissions/yoloClassifier.ts` | ML 安全分类器 |
| `src/utils/permissions/classifierDecision.ts` | 分类器决策逻辑 |
| `src/hooks/useCanUseTool.tsx` | 权限检查 React Hook |
| `src/components/permissions/PermissionRequest.tsx` | 权限请求 UI 组件 |
| `src/services/tools/toolHooks.ts` | PreToolUse/PostToolUse Hook |
| `src/utils/hooks/hookHelpers.ts` | Hook 辅助函数 |
| `src/types/permissions.ts` | 权限类型定义 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
