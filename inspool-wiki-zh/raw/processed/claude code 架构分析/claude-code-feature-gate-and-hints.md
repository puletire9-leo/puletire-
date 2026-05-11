---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_Feature_Gate_与_Hints]]
ingest_group: claude-code-架构分析
---

# Claude Code Feature Gate 与 Hints 侧信道机制深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 目录

1. [Feature Gate 机制](#1-feature-gate-机制)
2. [Hints 侧信道机制](#2-hints-侧信道机制)
3. [总结](#3-总结)

---

## 1. Feature Gate 机制

### 1.1 核心问题

Claude Code 需要同时支持内部版(ant)和外部版、不同功能实验、A/B 测试、产品分层等，需要一套灵活的功能开关系统，既能**编译时消除未启用代码**（零运行时开销），又能**运行时动态控制**（远程配置）。

### 1.2 双层门控架构

```
┌─────────────────────────────────────────────────────────────┐
│  第一层: feature() — 编译时死代码消除 (DCE)                 │
│  ─────────────────────────────────────────────────────────  │
│  来源: bun:bundle                                           │
│  时机: Bun 打包时静态求值                                   │
│  效果: flag=false 时，整个代码块从产物中完全移除             │
│  用途: 内部版 vs 外部版、大功能模块的完全排除               │
│                                                             │
│  const WebBrowserTool = feature('WEB_BROWSER_TOOL')         │
│    ? require('./WebBrowserTool.js').WebBrowserTool          │
│    : null  // ← 编译时完全移除，产物中不存在这个模块        │
├─────────────────────────────────────────────────────────────┤
│  第二层: GrowthBook — 运行时动态配置                         │
│  ─────────────────────────────────────────────────────────  │
│  来源: src/services/analytics/growthbook.ts                 │
│  时机: 运行时，支持远程更新                                 │
│  效果: flag=false 时，代码存在但不执行                       │
│  用途: A/B 测试、功能实验、灰度发布、用户分组               │
│                                                             │
│  if (getFeatureValue('tengu_lapis_finch', false)) {         │
│    // 代码已加载，但只有 flag=true 时才执行                  │
│  }                                                          │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 feature() 函数详解

**来源**: `bun:bundle`（Bun 打包器内置模块）

**核心特征**:
- 在 Bun 打包时被**静态求值**
- 如果 flag 为 `false`，整个代码块（包括 `require()` 调用）从产物中完全移除
- 外部构建中根本不存在被门控的代码
- 代码库中被超过 **100 个文件**引用

**典型用法**:
```typescript
// 模式一：编译时 DCE + 条件 require
const SleepTool =
  feature('PROACTIVE') || feature('KAIROS')
    ? require('./tools/SleepTool/SleepTool.js').SleepTool
    : null  // ← 编译时移除

// 模式二：环境变量门控
const VerifyPlanExecutionTool =
  process.env.CLAUDE_CODE_VERIFY_PLAN === 'true'
    ? require('./tools/VerifyPlanExecutionTool.js').VerifyPlanExecutionTool
    : null

// 模式三：USER_TYPE 门控（Ant-only）
const REPLTool =
  process.env.USER_TYPE === 'ant'
    ? require('./tools/REPLTool/REPLTool.js').REPLTool
    : null

// 模式四：运行时函数门控
const getPowerShellTool = () => {
  if (!isPowerShellToolEnabled()) return null
  return require('./tools/PowerShellTool/PowerShellTool.js').PowerShellTool
}
```

### 1.4 GrowthBook Feature Flags

#### 初始化

```typescript
// src/services/analytics/growthbook.ts
const getGrowthBookClient = memoize(() => {
  if (!isGrowthBookEnabled()) return null;  // 依赖 1P 事件日志

  const client = new GrowthBook({
    apiHost: 'https://api.anthropic.com/',
    clientKey: getGrowthBookClientKey(),
    attributes: getUserAttributes(),  // 设备ID、会话ID、平台、组织UUID
    remoteEval: true,                  // 服务端预求值模式
    cacheKeyAttributes: ['id', 'organizationUUID'],
  });

  // 5秒超时初始化，超时降级到磁盘缓存
  const initialized = client.init({ timeout: 5000 })
    .then(async () => {
      await processRemoteEvalPayload(client);
      syncRemoteEvalToDisk();  // 同步到磁盘缓存
    });

  return { client, initialized };
});
```

#### 多层级 API

**推荐 API（同步，非阻塞）**:
```typescript
getFeatureValue_CACHED_MAY_BE_STALE<T>(feature, defaultValue): T
// 优先级链:
// 1. 环境变量覆盖 (CLAUDE_INTERNAL_FC_OVERRIDES) — ant-only
// 2. 配置覆盖 (/config Gates tab) — ant-only
// 3. 内存缓存 (remoteEvalFeatureValues)
// 4. 磁盘缓存 (cachedGrowthBookFeatures)
// 5. 默认值
```

**阻塞 API（异步，关键路径）**:
```typescript
checkGate_CACHED_OR_BLOCKING(gate): Promise<boolean>
// 快速: 磁盘缓存已为 true → 直接返回
// 慢速: 磁盘为 false/缺失 → 等待 GrowthBook init
```

**安全门控 API**:
```typescript
checkSecurityRestrictionGate(gate): Promise<boolean>
// 等待重初始化完成（如登录后），确保安全限制最新
```

#### 环境变量覆盖机制

```bash
# ant-only，JSON 格式
CLAUDE_INTERNAL_FC_OVERRIDES='{"my_feature": true, "my_config": {"key": "val"}}'
```

**三层覆盖优先级**（从高到低）:
1. 环境变量覆盖 — ant-only，确保 eval 测试精确控制
2. 配置覆盖 — `/config` Gates tab，运行时可修改
3. 远程求值 + 磁盘缓存 — 正常路径

**Eval harness 确定性保证**:
- 环境变量覆盖优先级最高
- `hasGrowthBookEnvOverride()` 允许跳过 `await init`
- 配置覆盖也跳过网络请求

#### 刷新机制

| 用户类型 | 刷新频率 |
|---------|---------|
| Ant 内部 | 每 20 分钟 |
| 外部用户 | 每 6 小时 |
| 认证变更 | 立即销毁并重建 |

#### 实验曝光日志

```typescript
// 每个 feature 每个会话最多记录一次曝光
const loggedExposures = new Set<string>();

function logExposureForFeature(feature: string): void {
  if (loggedExposures.has(feature)) return;
  loggedExposures.add(feature);
  logGrowthBookExperimentTo1P({...});  // 发送到 1P 事件日志
}
```

### 1.5 消融实验

**源码**: `src/entrypoints/cli.tsx` 第 21-26 行

```typescript
// Harness-science L0 ablation baseline
// 必须在 cli.tsx 顶层执行，因为 BashTool/AgentTool/PowerShellTool
// 在模块加载时就捕获了这些环境变量
if (feature('ABLATION_BASELINE') && process.env.CLAUDE_CODE_ABLATION_BASELINE) {
  for (const k of [
    'CLAUDE_CODE_SIMPLE',              // 简化模式
    'CLAUDE_CODE_DISABLE_THINKING',    // 禁用思考
    'DISABLE_INTERLEAVED_THINKING',    // 禁用交错思考
    'DISABLE_COMPACT',                 // 禁用压缩
    'DISABLE_AUTO_COMPACT',            // 禁用自动压缩
    'CLAUDE_CODE_DISABLE_AUTO_MEMORY', // 禁用自动记忆
    'CLAUDE_CODE_DISABLE_BACKGROUND_TASKS' // 禁用后台任务
  ]) {
    process.env[k] ??= '1';  // 不覆盖已有显式设置
  }
}
```

**双重门控**:
- `feature('ABLATION_BASELINE')` — 编译时 DCE（外部构建中完全移除）
- `process.env.CLAUDE_CODE_ABLATION_BASELINE` — 运行时开关

### 1.6 完整 Feature Flag 列表（82 个）

#### 权限/安全

| Flag | 说明 |
|------|------|
| `TRANSCRIPT_CLASSIFIER` | 转录分类器（auto-mode 核心） |
| `BASH_CLASSIFIER` | Bash 命令分类器 |
| `POWERSHELL_AUTO_MODE` | PowerShell 自动模式 |

#### 代理系统

| Flag | 说明 |
|------|------|
| `COORDINATOR_MODE` | 协调者模式 |
| `AGENT_TRIGGERS` | 代理触发器（Cron 工具） |
| `AGENT_TRIGGERS_REMOTE` | 远程代理触发器 |
| `FORK_SUBAGENT` | 分叉子代理 |
| `AGENT_MEMORY_SNAPSHOT` | 代理内存快照 |
| `BUILTIN_EXPLORE_PLAN_AGENTS` | 内置探索/计划代理 |
| `VERIFICATION_AGENT` | 验证代理 |

#### Kairos 系列

| Flag | 说明 |
|------|------|
| `KAIROS` | Kairos 核心功能集 |
| `KAIROS_BRIEF` | Kairos Brief 工具 |
| `KAIROS_CHANNELS` | Kairos 频道 |
| `KAIROS_DREAM` | Kairos Dream |
| `KAIROS_GITHUB_WEBHOOKS` | Kairos GitHub Webhooks |
| `KAIROS_PUSH_NOTIFICATION` | Kairos 推送通知 |

#### Proactive / 会话管理

| Flag | 说明 |
|------|------|
| `PROACTIVE` | 主动功能集 |
| `BG_SESSIONS` | 后台会话 |
| `BRIDGE_MODE` | Bridge 远程控制 |
| `DAEMON` | 守护进程模式 |
| `DIRECT_CONNECT` | 直连模式 |
| `SSH_REMOTE` | SSH 远程 |

#### 工具

| Flag | 说明 |
|------|------|
| `MONITOR_TOOL` | 监控工具 |
| `TERMINAL_PANEL` | 终端面板 |
| `WEB_BROWSER_TOOL` | Web 浏览器 |
| `WORKFLOW_SCRIPTS` | 工作流脚本 |
| `HISTORY_SNIP` | 历史裁剪 |
| `CONTEXT_COLLAPSE` | 上下文折叠 |
| `TOKEN_BUDGET` | Token 预算 |
| `CACHED_MICROCOMPACT` | 缓存微压缩 |
| `REACTIVE_COMPACT` | 响应式压缩 |

#### UI/交互

| Flag | 说明 |
|------|------|
| `VOICE_MODE` | 语音模式 |
| `ULTRAPLAN` | 超级计划 |
| `TORCH` | Torch 功能 |
| `BUDDY` | Buddy 伴侣 |
| `AUTO_THEME` | 自动主题 |
| `HISTORY_PICKER` | 历史选择器 |
| `MESSAGE_ACTIONS` | 消息操作 |
| `QUICK_SEARCH` | 快速搜索 |

#### MCP / 记忆

| Flag | 说明 |
|------|------|
| `MCP_SKILLS` | MCP 技能 |
| `MCP_RICH_OUTPUT` | MCP 富输出 |
| `TEAMMEM` | 团队记忆 |
| `EXTRACT_MEMORIES` | 提取记忆 |

#### 分析/遥测

| Flag | 说明 |
|------|------|
| `ENHANCED_TELEMETRY_BETA` | 增强遥测 |
| `PERFETTO_TRACING` | Perfetto 追踪 |
| `SHOT_STATS` | Shot 统计 |
| `SLOW_OPERATION_LOGGING` | 慢操作日志 |

#### 平台

| Flag | 说明 |
|------|------|
| `CHICAGO_MCP` | Computer Use MCP |
| `TEMPLATES` | 模板系统 |
| `UDS_INBOX` | UDS 收件箱 |
| `ULTRATHINK` | 超级思考 |

#### 内部/测试

| Flag | 说明 |
|------|------|
| `ABLATION_BASELINE` | 消融基线 |
| `DUMP_SYSTEM_PROMPT` | 转储系统提示词 |
| `HARD_FAIL` | 硬失败模式 |
| `ANTI_DISTILLATION_CC` | 反蒸馏 |
| `BUILDING_CLAUDE_APPS` | 构建 Claude 应用 |

### 1.7 工具/命令的条件加载

**工具组装** (`getAllBaseTools()`):
```typescript
return [
  AgentTool, BashTool, FileReadTool,  // 始终加载
  ...(feature('WEB_BROWSER_TOOL') ? [WebBrowserTool] : []),
  ...(feature('WORKFLOW_SCRIPTS') ? [WorkflowTool] : []),
  ...(feature('AGENT_TRIGGERS') ? [CronCreateTool, CronDeleteTool, CronListTool] : []),
  ...(feature('FORK_SUBAGENT') ? [ForkTool] : []),
  ...(isPowerShellToolEnabled() ? [PowerShellTool] : []),
  ...(isEnvTruthy(process.env.ENABLE_LSP_TOOL) ? [LSPTool] : []),
  // ...
]
```

**命令组装** (`COMMANDS()`):
```typescript
return [
  ...builtInCommands,
  ...(feature('BRIDGE_MODE') ? [bridgeCmd] : []),
  ...(feature('VOICE_MODE') ? [voiceCommand] : []),
  ...(feature('BUDDY') ? [buddyCmd] : []),
  ...(feature('PROACTIVE') || feature('KAIROS') ? [proactiveCmd] : []),
  ...(process.env.USER_TYPE === 'ant' ? INTERNAL_ONLY_COMMANDS : []),
]
```

### 1.8 isEnvTruthy 工具函数

```typescript
// src/utils/envUtils.ts
export function isEnvTruthy(envVar: string | boolean | undefined): boolean {
  if (!envVar) return false
  if (typeof envVar === 'boolean') return envVar
  const normalized = envVar.toLowerCase().trim()
  return ['1', 'true', 'yes', 'on'].includes(normalized)
}

// 代码库中被超过 100 个文件使用
```

---

## 2. Hints 侧信道机制

### 2.1 核心问题

工具和 Harness 需要向用户传递信息（如安装提示、插件推荐），但这些信息不应被 LLM 看到，否则会干扰推理。Hints 侧信道建立了一个**模型不可见的秘密通信通道**。

### 2.2 完整数据流

```
外部 CLI/SDK
  │
  │ (stderr 输出 <claude-code-hint v="1" type="plugin" value="eslint@anthropic" />)
  ▼
BashTool/PowerShellTool.execute()
  │
  ├─ extractClaudeCodeHints(stdout, command)
  │   ├─ 正则匹配 + 属性解析 + 版本/类型验证
  │   ├─ 返回 { hints: [...], stripped: "干净输出" }
  │   └─ 折叠多余空行
  │
  ├─ stripped 输出 → 发送给模型（零 token 侧信道）
  │
  └─ [仅主线程] maybeRecordPluginHint(hint)
       ├─ 9 重门控检查
       └─ setPendingHint(hint) → 写入模块级 store
             │
             ▼
       useClaudeCodeHintRecommendation (React hook)
             ├─ useSyncExternalStore 订阅
             ├─ resolvePluginHint() → marketplace 异步查询
             ├─ 展示安装对话框
             └─ 用户选择 yes/no/disable
                  └─ markHintPluginShown() → 持久化到 GlobalConfig
```

### 2.3 Hint 标签格式

```xml
<claude-code-hint v="1" type="plugin" value="name@marketplace" />
```

**属性**:
- `v`: 版本号（当前仅支持 `1`）
- `type`: 提示类型（当前仅支持 `plugin`）
- `value`: 提示载荷（plugin 类型为 `name@marketplace` 格式）

### 2.4 扫描和解析

```typescript
// src/utils/claudeCodeHints.ts

// 行级锚定正则 — 只匹配独立行
const HINT_TAG_RE = /^[ \t]*<claude-code-hint\s+([^>]*?)\s*\/>[ \t]*$/gm

// 属性解析正则 — 支持 key="value" 和 key=value
const ATTR_RE = /(\w+)=(?:"([^"]*)"|([^\s/>]+))/g

export function extractClaudeCodeHints(output, command) {
  // 快速路径：不包含标签开头 → 无需处理
  if (!output.includes('<claude-code-hint')) {
    return { hints: [], stripped: output }
  }

  const hints: ClaudeCodeHint[] = [];
  const stripped = output.replace(HINT_TAG_RE, rawLine => {
    const attrs = parseAttrs(rawLine);
    const v = Number(attrs.v);

    // 验证：版本号、类型、值
    if (!SUPPORTED_VERSIONS.has(v)) return '';   // 丢弃未知版本
    if (!SUPPORTED_TYPES.has(type)) return '';   // 丢弃未知类型
    if (!value) return '';                        // 丢弃空值

    hints.push({ v, type, value, sourceCommand });
    return '';  // 从输出中移除
  });

  // 折叠多余空行
  const collapsed = stripped.replace(/\n{3,}/g, '\n\n');
  return { hints, stripped: collapsed };
}
```

### 2.5 剥离位置

Hint 在**工具层**被剥离，不经过 query engine 或 tool execution 中间层：

**BashTool** (`src/tools/BashTool/BashTool.tsx`):
```typescript
const extracted = extractClaudeCodeHints(strippedStdout, input.command);
strippedStdout = extracted.stripped;  // 模型只看到 stripped 输出
if (isMainThread && extracted.hints.length > 0) {
  for (const hint of extracted.hints) maybeRecordPluginHint(hint);
}
```

**PowerShellTool** (`src/tools/PowerShellTool/PowerShellTool.tsx`):
```typescript
const extracted = extractClaudeCodeHints(stdout, input.command);
stdout = extracted.stripped;
if (isMainThread && extracted.hints) {
  for (const hint of extracted.hints) maybeRecordPluginHint(hint);
}
```

**关键设计**:
- 剥离在**所有线程**执行（包括子代理），确保子代理输出不泄露标签
- 记录（`maybeRecordPluginHint`）仅在**主线程**执行，避免重复提示
- PowerShellTool 有两个提取点：后台任务返回路径和正常返回路径

### 2.6 预存储门控（9 重检查）

```typescript
// src/utils/plugins/hintRecommendation.ts
export function maybeRecordPluginHint(hint: ClaudeCodeHint): void {
  // 1. GrowthBook 运行时门控
  if (!getFeatureValue('tengu_lapis_finch', false)) return;
  // 2. 本次会话已展示过对话框
  if (hasShownHintThisSession()) return;
  // 3. 用户已禁用 hint 推荐
  if (state?.disabled) return;
  // 4. 已展示插件数达到上限 (100)
  if (shown.length >= MAX_SHOWN_PLUGINS) return;
  // 5. 插件标识符格式无效
  if (!name || !marketplace) return;
  // 6. 非官方 marketplace
  if (!isOfficialMarketplaceName(marketplace)) return;
  // 7. 插件已安装
  if (isPluginInstalled(pluginId)) return;
  // 8. 插件被策略阻止
  if (isPluginBlockedByPolicy(pluginId)) return;
  // 9. 本次会话已尝试过该插件
  if (triedThisSession.has(pluginId)) return;

  setPendingHint(hint);  // 通过所有门控
}
```

### 2.7 UI 展示

**React Hook** (`src/hooks/useClaudeCodeHintRecommendation.tsx`):
```typescript
export function useClaudeCodeHintRecommendation() {
  // 订阅 hint store
  const pendingHint = React.useSyncExternalStore(
    subscribeToPendingHint, getPendingHintSnapshot
  );

  // 异步解析为可展示的推荐
  React.useEffect(() => {
    if (!pendingHint) return;
    tryResolve(async () => {
      const resolved = await resolvePluginHint(pendingHint);
      if (resolved) markShownThisSession();
      if (getPendingHintSnapshot() === pendingHint) clearPendingHint();
      return resolved;
    });
  }, [pendingHint]);

  // 用户响应
  const handleResponse = (response: 'yes' | 'no' | 'disable') => {
    switch (response) {
      case 'yes': installPluginAndNotify(...); break;
      case 'disable': disableHintRecommendations(); break;
      case 'no': break;
    }
    clearRecommendation();
  };
}
```

### 2.8 持久化配置

```typescript
// src/utils/config.ts
claudeCodeHints?: {
  plugin?: string[]    // 已展示的插件 ID 列表
  disabled?: boolean   // 用户选择"不再显示"
}
// 注释: "Nested by hint type so future types (docs, mcp, ...) slot in
//        without new top-level keys."
```

已为未来扩展预留了结构：`docs`、`mcp` 等类型可无缝加入。

### 2.9 零 Token 侧信道

```
┌─────────────────────────────────────────────────────────────┐
│  为什么是"零 token"侧信道？                                  │
│                                                             │
│  模型看到的输出:                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ $ ls -la                                              │    │
│  │ total 128                                             │    │
│  │ drwxr-xr-x  5 user staff  160 Apr 22 10:00 .claude  │    │
│  │ $ echo "done"                                         │    │
│  └─────────────────────────────────────────────────────┘    │
│  （hint 标签已被完全移除，模型看不到）                       │
│                                                             │
│  用户看到的界面:                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ 💡 建议安装 eslint 插件以获得更好的代码检查体验          │    │
│  │ [安装] [不再显示] [忽略]                               │    │
│  └─────────────────────────────────────────────────────┘    │
│  （hint 被解析后展示为安装提示）                            │
│                                                             │
│  模型 token 消耗: 0（hint 不占用任何上下文空间）             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 总结

### 3.1 Feature Gate vs Hints 对比

| 维度 | Feature Gate | Hints 侧信道 |
|------|-------------|--------------|
| **目的** | 控制功能可用性 | 传递模型不可见的信息 |
| **时机** | 编译时 + 运行时 | 运行时 |
| **机制** | DCE + GrowthBook | 正则扫描 + 剥离 |
| **模型感知** | 模型感知（系统提示词变化） | 模型不可见 |
| **Token 影响** | 可能减少（移除工具定义） | 零 token |
| **Flag 数量** | 82 个 | 1 个类型（plugin） |
| **用户交互** | 无直接交互 | 安装提示对话框 |

### 3.2 两大机制的设计哲学

```
Feature Gate: "控制可见性"
  └─ 决定哪些代码存在、哪些功能可用
  └─ 从编译时到运行时的多层控制
  └─ 支持产品分层、A/B 测试、消融实验

Hints 侧信道: "控制不可见性"
  └─ 确保某些信息对模型永远不可见
  └─ 在工具输出层完成剥离，不经过 query engine
  └─ 零 token 侧信道，不影响模型推理
```

---

## 附录：关键源码文件索引

| 文件 | 功能 |
|------|------|
| `src/services/analytics/growthbook.ts` | GrowthBook Feature Flags（初始化、获取、覆盖、刷新） |
| `src/entrypoints/cli.tsx` | 消融实验入口（ABLATION_BASELINE） |
| `src/tools.ts` | 工具条件加载（82 个 feature flag） |
| `src/commands.ts` | 命令条件加载 |
| `src/utils/envUtils.ts` | `isEnvTruthy` 工具函数 |
| `src/utils/claudeCodeHints.ts` | Hints 标签解析和剥离 |
| `src/utils/plugins/hintRecommendation.ts` | Hint 预存储门控（9 重检查） |
| `src/hooks/useClaudeCodeHintRecommendation.tsx` | Hint UI 展示 React Hook |
| `src/hooks/usePluginRecommendationBase.tsx` | 共享推荐状态机 |
| `src/tools/BashTool/BashTool.tsx` | Bash 工具中的 hint 剥离 |
| `src/tools/PowerShellTool/PowerShellTool.tsx` | PowerShell 工具中的 hint 剥离 |
| `src/utils/config.ts` | Hint 持久化配置 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
