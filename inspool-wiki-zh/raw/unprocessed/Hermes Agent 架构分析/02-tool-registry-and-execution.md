---
processing_status: pending_review
processed_into: ../wiki/sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配.md
---

# 工具注册与执行机制深度分析：Claude Code vs Hermes Agent

> 基于 Claude Code (TypeScript) 与 Hermes Agent (Python) 源码级对比分析

---

## 目录

1. [Tool 接口定义](#1-tool-接口定义)
2. [工具注册机制](#2-工具注册机制)
3. [工具分组与过滤](#3-工具分组与过滤)
4. [工具执行管线](#4-工具执行管线)
5. [参数验证与类型转换](#5-参数验证与类型转换)
6. [Hook 机制](#6-hook-机制)
7. [动态 Schema 重建](#7-动态-schema-重建)
8. [MCP 工具集成](#8-mcp-工具集成)
9. [影子防护](#9-影子防护)
10. [核心对比总结](#10-核心对比总结)
11. [附录](#附录)

---

## 1. Tool 接口定义

### 1.1 Claude Code — `src/Tool.ts`

Claude Code 的 Tool 类型定义极为丰富，包含 **50+ 方法/属性**，覆盖身份标识、Schema 定义、执行逻辑、生命周期管理、UI 渲染、结果映射和行为控制等全生命周期。

```typescript
// src/Tool.ts — 核心类型定义（简化）

type Tool = {
  // ── 身份标识 ──
  name: string
  aliases?: string[]
  searchHint?: string
  isMcp?: boolean
  isLsp?: boolean
  mcpInfo?: { serverName: string; protocolVersion?: string }

  // ── Schema 定义 ──
  inputSchema: () => z.ZodType          // Zod schema（延迟创建）
  inputJSONSchema: () => JSONSchema7     // JSON Schema 输出
  outputSchema?: () => z.ZodType

  // ── 执行核心 ──
  call: (input: ToolInput, context: ToolUseContext) => Promise<ToolResult>
  description: () => string
  prompt?: (input: ToolInput) => string

  // ── 生命周期检查 ──
  isEnabled?: (ctx: PermissionContext) => boolean
  isReadOnly?: () => boolean
  isDestructive?: () => boolean
  isConcurrencySafe?: () => boolean
  validateInput?: (input: unknown) => ValidationResult
  checkPermissions?: (input: ToolInput, ctx: PermissionContext) => PermissionDecision

  // ── UI 渲染（10+ 方法） ──
  renderToolUseMessage?: (input: ToolInput) => React.ReactNode
  renderToolResultMessage?: (result: ToolResult) => React.ReactNode
  renderToolConfirmationMessage?: (input: ToolInput) => React.ReactNode
  renderToolError?: (error: Error) => React.ReactNode
  // ... 更多渲染方法

  // ── 结果映射 ──
  mapToolResultToToolResultBlockParam?: (result: ToolResult) => ToolResultBlockParam

  // ── 行为控制 ──
  interruptBehavior?: 'allow' | 'deny' | 'ask'
  requiresUserInteraction?: boolean
  isOpenWorld?: boolean
  shouldDefer?: boolean
  alwaysLoad?: boolean
  strict?: boolean
  maxResultSizeChars?: number
}
```

**`buildTool()` 工厂函数**负责填充安全默认值，确保每个工具在未显式配置时仍具有合理的行为：

```typescript
// src/Tool.ts — buildTool() 工厂函数
function buildTool(partial: Partial<Tool>): Tool {
  return {
    // 安全默认值
    isEnabled: () => true,
    isReadOnly: () => false,
    isDestructive: () => false,
    isConcurrencySafe: () => true,
    interruptBehavior: 'allow',
    requiresUserInteraction: false,
    isOpenWorld: false,
    shouldDefer: false,
    alwaysLoad: false,
    strict: false,
    maxResultSizeChars: DEFAULT_MAX_RESULT_SIZE,
    ...partial,
  }
}
```

### 1.2 Hermes Agent — `tools/registry.py`

Hermes Agent 采用极简的 `ToolEntry` 数据类，仅保留 **10 个核心字段**，体现 Python 的"够用即可"哲学。

```python
# tools/registry.py — ToolEntry 定义

@dataclass
class ToolEntry:
    name: str                    # 工具唯一标识
    toolset: str                 # 所属工具集（如 "terminal", "file"）
    schema: dict                 # 标准 OpenAI function calling JSON Schema
    handler: Callable            # 执行函数（sync 或 async）
    check_fn: Callable | None    # 运行时可用性检查
    requires_env: list[str]      # 依赖的环境变量
    is_async: bool               # 是否异步执行
    description: str             # 工具描述（注入到 system prompt）
    emoji: str                   # UI 显示用 emoji
    max_result_size_chars: int   # 结果最大字符数
```

**Schema 格式**采用标准 OpenAI function calling JSON Schema，与 Claude Code 的 Zod + JSON Schema 双轨制形成鲜明对比：

```python
# 示例: Hermes Agent 工具 Schema
{
    "name": "execute_code",
    "description": "在沙箱中执行代码",
    "input_schema": {
        "type": "object",
        "properties": {
            "language": {"type": "string", "enum": ["python", "javascript"]},
            "code": {"type": "string"},
            "timeout": {"type": "integer", "default": 30}
        },
        "required": ["language", "code"]
    }
}
```

### 1.3 接口设计哲学对比

```
┌─────────────────────────────────────────────────────────────────┐
│                    Tool 接口设计哲学                             │
│                                                                 │
│  Claude Code (TypeScript)           Hermes Agent (Python)       │
│  ┌───────────────────────┐          ┌───────────────────────┐   │
│  │ 50+ 方法/属性          │          │ 10 个核心字段          │   │
│  │ Zod + JSON Schema     │          │ JSON Schema           │   │
│  │ 10+ UI 渲染方法       │          │ emoji + CLI 文本      │   │
│  │ 丰富的行为控制标记     │          │ 简洁的 check_fn       │   │
│  │ buildTool() 工厂填充   │          │ dataclass 直接定义     │   │
│  │ React 组件渲染         │          │ 终端文本输出           │   │
│  └───────────────────────┘          └───────────────────────┘   │
│                                                                 │
│  设计取向: "全面覆盖"                  设计取向: "最小可用"       │
│  优势: 类型安全、UI 集成深             优势: 简洁、易扩展        │
│  劣势: 学习曲线陡峭                   劣势: 缺少运行时保障      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. 工具注册机制

### 2.1 Claude Code — 硬编码集中注册

Claude Code 采用**集中式硬编码注册**，所有工具在 `src/tools.ts` 的 `getAllBaseTools()` 函数中统一导入和管理。

```typescript
// src/tools.ts — getAllBaseTools()（简化）

function getAllBaseTools(): Tool[] {
  const tools: Tool[] = []

  // ── 无条件加载的核心工具 ──
  tools.push(buildTool(ReadTool))
  tools.push(buildTool(WriteTool))
  tools.push(buildTool(EditTool))
  tools.push(buildTool(BashTool))
  tools.push(buildTool(GlobTool))
  tools.push(buildTool(GrepTool))

  // ── Feature Flag 条件加载 ──
  if (feature('AGENT_SWARMS')) {
    tools.push(buildTool(SendMessageTool))
    tools.push(buildTool(TeamCreateTool))
  }

  if (feature('COORDINATOR_MODE')) {
    tools.push(buildTool(CoordinatorAgentTool))
  }

  // ── 环境变量条件加载 ──
  if (process.env.CLAUDE_CODE_ENABLE_LSP) {
    tools.push(buildTool(LspTool))
  }

  // ── 延迟导入解决循环依赖 ──
  if (feature('NOTEBOOK_SUPPORT')) {
    const { NotebookEditTool } = require('./tools/NotebookEditTool')
    tools.push(buildTool(NotebookEditTool))
  }

  return tools
}
```

**关键特征**：

| 特征 | 说明 |
|------|------|
| 注册位置 | `src/tools.ts` 单一入口 |
| 导入方式 | 显式 `import` / `require()` |
| 条件控制 | `feature()` (Statsig GrowthBook) + `process.env` |
| 循环依赖 | 通过 `require()` 延迟导入解决 |
| 工厂包装 | 所有工具经过 `buildTool()` 填充默认值 |

### 2.2 Hermes Agent — 自注册分散模式

Hermes Agent 采用**去中心化的自注册模式**，每个工具文件在模块加载时自动注册自身。

```python
# tools/registry.py — 核心注册表

class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, ToolEntry] = {}

    def register(
        self,
        name: str,
        toolset: str = "default",
        schema: dict | None = None,
        handler: Callable | None = None,
        check_fn: Callable | None = None,
        requires_env: list[str] | None = None,
        is_async: bool = False,
        description: str = "",
        emoji: str = "",
        max_result_size_chars: int = 50000,
    ) -> None:
        """注册一个工具到全局注册表"""
        if name in self._tools:
            # 影子防护: 非 MCP 工具不允许覆盖
            raise ValueError(f"Tool '{name}' already registered")

        self._tools[name] = ToolEntry(
            name=name,
            toolset=toolset,
            schema=schema or {},
            handler=handler,
            check_fn=check_fn,
            requires_env=requires_env or [],
            is_async=is_async,
            description=description,
            emoji=emoji,
            max_result_size_chars=max_result_size_chars,
        )

    def dispatch(self, name: str, args: dict) -> Any:
        """分派工具调用"""
        entry = self._tools.get(name)
        if entry is None:
            raise ToolNotFoundError(name)
        if entry.check_fn and not entry.check_fn():
            raise ToolNotAvailableError(name)
        return entry.handler(**args)


# 全局单例
registry = ToolRegistry()
```

**工具文件自注册示例**：

```python
# tools/bash.py — 模块级自注册

from tools.registry import registry

async def _handle_bash(command: str, timeout: int = 120) -> str:
    """执行 Bash 命令"""
    # ... 实际执行逻辑
    return result

def _check_bash_available() -> bool:
    """检查 Bash 是否可用"""
    import shutil
    return shutil.which("bash") is not None

# 模块加载时自动注册
registry.register(
    name="bash",
    toolset="terminal",
    schema={
        "type": "object",
        "properties": {
            "command": {"type": "string"},
            "timeout": {"type": "integer", "default": 120}
        },
        "required": ["command"]
    },
    handler=_handle_bash,
    check_fn=_check_bash_available,
    is_async=True,
    description="Execute a bash command in the terminal",
    emoji="> ",
)
```

**AST 自动发现机制**：

```python
# tools/__init__.py — 自动发现与加载

import ast
import importlib
from pathlib import Path

def _module_registers_tools(filepath: Path) -> bool:
    """通过 AST 检查模块是否包含 registry.register() 调用"""
    source = filepath.read_text()
    tree = ast.parse(source)
    for node in ast.walk(tree):
        if isinstance(node, ast.Call):
            func = node.func
            # 匹配 registry.register(...) 模式
            if (isinstance(func, ast.Attribute)
                and func.attr == "register"
                and isinstance(func.value, ast.Name)
                and func.value.id == "registry"):
                return True
    return False

def discover_tools(tools_dir: Path) -> None:
    """扫描 tools/ 目录，自动发现并加载所有工具模块"""
    for py_file in tools_dir.glob("*.py"):
        if py_file.name.startswith("_"):
            continue
        if _module_registers_tools(py_file):
            module_name = f"tools.{py_file.stem}"
            importlib.import_module(module_name)  # 触发模块级 register()
```

### 2.3 注册机制对比

```
┌─────────────────────────────────────────────────────────────────┐
│                    工具注册机制对比                               │
│                                                                 │
│  Claude Code                    Hermes Agent                    │
│  ┌─────────────────────┐        ┌─────────────────────┐        │
│  │  getAllBaseTools()  │        │  AST 扫描发现        │        │
│  │       │             │        │       │             │        │
│  │       ▼             │        │       ▼             │        │
│  │  显式 import        │        │  importlib 动态导入  │        │
│  │       │             │        │       │             │        │
│  │       ▼             │        │       ▼             │        │
│  │  feature() 条件     │        │  模块级 register()   │        │
│  │       │             │        │       │             │        │
│  │       ▼             │        │       ▼             │        │
│  │  buildTool() 包装   │        │  ToolEntry 存储      │        │
│  └─────────────────────┘        └─────────────────────┘        │
│                                                                 │
│  集中式 | 编译时确定               分散式 | 运行时发现           │
│  依赖图明确                       插件友好                      │
│  新增工具需改 tools.ts            新增工具只需添加 .py 文件      │
└─────────────────────────────────────────────────────────────────┘
```

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 注册方式 | 硬编码集中 (`tools.ts`) | 自注册分散 (模块级 `register()`) |
| 发现机制 | 手动 `import` | AST 自动扫描 + `importlib` |
| 新增工具 | 修改 `tools.ts` + 导入 | 添加 `.py` 文件即可 |
| 条件加载 | `feature()` + `process.env` | `check_fn` 运行时检查 |
| 循环依赖 | `require()` 延迟导入 | 天然隔离（独立模块） |
| 插件友好度 | 低（需改核心代码） | 高（约定优于配置） |

---

## 3. 工具分组与过滤

### 3.1 Claude Code — 三层过滤管线

Claude Code 通过三层渐进式过滤，从全量工具集中筛选出当前上下文可用的工具池。

```
┌─────────────────────────────────────────────────────────────────┐
│  第一层: getAllBaseTools()                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  全量工具集 (~40 个)                                     │   │
│  │  Read, Write, Edit, Bash, Glob, Grep, WebSearch, ...    │   │
│  │  AgentTool, SendMessage, NotebookEdit, Lsp, ...         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            │                                    │
│                            ▼                                    │
│  第二层: getTools(permissionCtx)                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  deny rule 过滤                                          │   │
│  │  Simple 模式: 仅 Bash + Read + Edit                     │   │
│  │  REPL 模式: 隐藏原始工具名                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            │                                    │
│                            ▼                                    │
│  第三层: assembleToolPool(ctx, mcpTools)                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Agent 级过滤                                           │   │
│  │  ALL_AGENT_DISALLOWED_TOOLS                             │   │
│  │  Agent 定义中的 disallowedTools                          │   │
│  │  MCP 工具合并                                           │   │
│  │  deny rules 支持 mcp__server 前缀匹配                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            │                                    │
│                            ▼                                    │
│                    最终工具池 (API 请求)                         │
└─────────────────────────────────────────────────────────────────┘
```

```typescript
// src/tools.ts — 三层过滤核心逻辑（简化）

// 第一层: 获取全量基础工具
function getAllBaseTools(): Tool[] { /* ... */ }

// 第二层: 权限上下文过滤
function getTools(permissionCtx: PermissionContext): Tool[] {
  let tools = getAllBaseTools()

  // deny rule 过滤
  tools = tools.filter(t => !isDenied(t.name, permissionCtx.denyRules))

  // Simple 模式: 仅保留核心工具
  if (permissionCtx.mode === 'simple') {
    tools = tools.filter(t =>
      ['Bash', 'Read', 'Edit'].includes(t.name)
    )
  }

  // REPL 模式: 隐藏原始工具名
  if (permissionCtx.isRepl) {
    tools = tools.filter(t => !t.name.startsWith('_'))
  }

  return tools
}

// 第三层: 组装最终工具池
function assembleToolPool(
  ctx: ToolUseContext,
  mcpTools: Tool[]
): Tool[] {
  let tools = getTools(ctx.permissionCtx)

  // Agent 级过滤
  if (ctx.agentConfig?.disallowedTools) {
    const disallowed = new Set(ctx.agentConfig.disallowedTools)
    tools = tools.filter(t => !disallowed.has(t.name))
  }

  // 合并 MCP 工具
  tools = [...tools, ...mcpTools]

  // 最终去重
  return uniqBy(tools, t => t.name)
}
```

### 3.2 Hermes Agent — Toolset 系统

Hermes Agent 实现了完善的 **Toolset 工具集系统**，支持 30+ 预定义工具集，通过组合和递归解析实现灵活的工具分组。

```python
# tools/toolsets.py — 工具集定义（简化）

TOOLSETS = {
    "web": {
        "description": "Web 搜索和获取",
        "tools": ["web_search", "web_fetch", "web_scrape"],
        "includes": [],  # 不包含其他工具集
    },
    "terminal": {
        "description": "终端和命令行操作",
        "tools": ["bash", "python", "node"],
        "includes": [],
    },
    "file": {
        "description": "文件系统操作",
        "tools": ["read_file", "write_file", "edit_file", "glob", "grep"],
        "includes": [],
    },
    "browser": {
        "description": "浏览器自动化",
        "tools": ["browser_navigate", "browser_click", "browser_screenshot"],
        "includes": ["web"],  # 浏览器工具集包含 web 工具集
    },
    "debugging": {
        "description": "调试和诊断",
        "tools": ["execute_code", "inspect_process", "read_logs"],
        "includes": ["terminal", "file"],
    },
    "safe": {
        "description": "只读安全操作",
        "tools": ["read_file", "glob", "grep", "web_search"],
        "includes": [],
    },
    "full": {
        "description": "全部可用工具",
        "tools": [],
        "includes": ["web", "terminal", "file", "browser", "debugging"],
    },
    # ... 30+ 工具集
}


def resolve_toolset(name: str, _visited: set | None = None) -> set[str]:
    """
    递归解析工具集，返回包含的所有工具名称。
    使用 _visited 集合防止钻石依赖导致的无限递归。
    """
    if _visited is None:
        _visited = set()

    if name in _visited:
        return set()  # 钻石安全: 已访问的集合不再展开
    _visited.add(name)

    toolset = TOOLSETS.get(name)
    if toolset is None:
        raise ValueError(f"Unknown toolset: {name}")

    tools = set(toolset["tools"])

    for included in toolset.get("includes", []):
        tools |= resolve_toolset(included, _visited.copy())

    return tools
```

**运行时过滤机制**：

```python
# tools/registry.py — 运行时过滤

class ToolRegistry:
    def get_tools(
        self,
        enabled_toolsets: list[str] | None = None,
        disabled_toolsets: list[str] | None = None,
        disabled_tools: list[str] | None = None,
    ) -> list[ToolEntry]:
        """
        根据工具集和工具级别的启用/禁用配置，返回可用工具列表。
        """
        # 1. 解析启用的工具集
        enabled = set()
        if enabled_toolsets:
            for ts in enabled_toolsets:
                enabled |= resolve_toolset(ts)

        # 2. 解析禁用的工具集
        disabled = set()
        if disabled_toolsets:
            for ts in disabled_toolsets:
                disabled |= resolve_toolset(ts)

        # 3. 工具级别禁用
        tool_disabled = set(disabled_tools or [])

        # 4. 过滤
        result = []
        for name, entry in self._tools.items():
            # 跳过禁用的工具
            if name in disabled or name in tool_disabled:
                continue
            # 如果指定了启用集，只保留启用的
            if enabled and name not in enabled:
                continue
            # 运行时可用性检查
            if entry.check_fn and not entry.check_fn():
                continue
            result.append(entry)

        return result
```

### 3.3 分组机制对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 分组方式 | 无显式分组 | Toolset 系统 (30+ 组) |
| 过滤层级 | 3 层（全量 → 权限 → Agent） | 2 层（工具集 → 运行时） |
| 组合支持 | 无 | `includes` 递归组合 |
| 钻石依赖 | 不适用 | `_visited` 集合防护 |
| Simple 模式 | 仅 Bash + Read + Edit | `safe` 工具集 |
| Agent 过滤 | `disallowedTools` 黑名单 | 工具集白名单 |

---

## 4. 工具执行管线

### 4.1 Claude Code 执行管线

```
┌─────────────────────────────────────────────────────────────────┐
│                  Claude Code 工具执行管线                        │
│                                                                 │
│  API Response (tool_use)                                        │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────────────┐                                        │
│  │ executePreToolUse   │  ← Settings.json PreToolUse hooks      │
│  │ Hooks               │    permissionDecision / updatedInput   │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ validateInput()     │  ← Zod schema 运行时验证               │
│  │                     │    semanticBoolean / semanticNumber     │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ checkPermissions()  │  ← 权限上下文检查                      │
│  │                     │    deny rules / allow rules             │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ canUseTool()        │  ← Agent 级工具可用性检查               │
│  │                     │    disallowedTools / tool scope         │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ tool.call()         │  ← 实际执行工具逻辑                    │
│  │                     │    返回 ToolResult                      │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ executePostToolUse  │  ← Settings.json PostToolUse hooks     │
│  │ Hooks               │    additionalContext / preventCont.     │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ mapToolResultTo     │  ← 结果格式化映射                      │
│  │ ToolResultBlockParam│    转换为 API 请求格式                  │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│       API Request                                                │
└─────────────────────────────────────────────────────────────────┘
```

```typescript
// src/tools/executeTool.ts — 核心执行逻辑（简化）

async function executeTool(
  tool: Tool,
  input: ToolInput,
  context: ToolUseContext,
): Promise<ToolResultBlockParam> {

  // 1. Pre-tool-use hooks
  const preResult = await executePreToolUseHooks(tool.name, input, context)
  if (preResult.permissionDecision === 'deny') {
    return { type: 'tool_result', tool_use_id: context.toolUseId, content: 'Denied by hook' }
  }
  const finalInput = preResult.updatedInput ?? input

  // 2. Validate input
  const validation = tool.validateInput?.(finalInput)
  if (validation && !validation.success) {
    return { type: 'tool_result', tool_use_id: context.toolUseId,
             content: `Validation error: ${validation.error}` }
  }

  // 3. Check permissions
  const permission = tool.checkPermissions?.(finalInput, context.permissionCtx)
  if (permission?.decision === 'deny') {
    return { type: 'tool_result', tool_use_id: context.toolUseId, content: 'Permission denied' }
  }

  // 4. Check agent-level availability
  if (!canUseTool(tool.name, context.agentConfig)) {
    return { type: 'tool_result', tool_use_id: context.toolUseId, content: 'Tool not available for this agent' }
  }

  // 5. Execute
  const result = await tool.call(finalInput, context)

  // 6. Post-tool-use hooks
  const postResult = await executePostToolUseHooks(tool.name, result, context)
  if (postResult.preventContinuation) {
    context.shouldStop = true
  }

  // 7. Map result
  const mapper = tool.mapToolResultToToolResultBlockParam ?? defaultResultMapper
  return mapper(result)
}
```

### 4.2 Hermes Agent 执行管线

```
┌─────────────────────────────────────────────────────────────────┐
│                  Hermes Agent 工具执行管线                       │
│                                                                 │
│  API Response (tool_call)                                       │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────────────┐                                        │
│  │ coerce_tool_args()  │  ← JSON Schema 类型强制转换            │
│  │                     │    string→int/float/boolean             │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ Agent Loop 拦截     │  ← 检查工具是否在允许列表              │
│  │                     │    拒绝未知工具调用                     │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ pre_tool_call hook  │  ← Python Plugin Hook                  │
│  │                     │    可修改参数 / 阻止执行                │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ registry.dispatch() │  ← 查找 ToolEntry → check_fn → handler │
│  │                     │    同步/异步自动分派                    │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ post_tool_call hook │  ← Python Plugin Hook                  │
│  │                     │    可修改结果 / 记录日志                │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│  ┌─────────────────────┐                                        │
│  │ transform_tool      │  ← 结果后处理 Hook                     │
│  │ _result hook        │    格式化 / 截断 / 脱敏                │
│  └─────────┬───────────┘                                        │
│            │                                                     │
│            ▼                                                     │
│       API Request                                                │
└─────────────────────────────────────────────────────────────────┘
```

```python
# agent/loop.py — Agent Loop 工具执行（简化）

async def handle_tool_call(
    tool_name: str,
    raw_args: dict,
    context: AgentContext,
) -> str:
    """处理 LLM 返回的工具调用"""

    # 1. 参数类型强制转换
    args = coerce_tool_args(tool_name, raw_args)

    # 2. Agent Loop 拦截: 检查工具是否可用
    if tool_name not in context.available_tools:
        return f"Error: Tool '{tool_name}' is not available"

    # 3. pre_tool_call hook
    hook_result = await context.hooks.emit("pre_tool_call", {
        "tool_name": tool_name,
        "args": args,
    })
    if hook_result.blocked:
        return f"Error: Tool call blocked by hook: {hook_result.reason}"

    # 4. 分派执行
    try:
        entry = context.registry.get(tool_name)
        if entry.is_async:
            result = await entry.handler(**args)
        else:
            result = entry.handler(**args)
    except Exception as e:
        result = f"Error: {type(e).__name__}: {e}"

    # 5. post_tool_call hook
    hook_result = await context.hooks.emit("post_tool_call", {
        "tool_name": tool_name,
        "args": args,
        "result": result,
    })
    if hook_result.modified_result is not None:
        result = hook_result.modified_result

    # 6. transform_tool_result hook
    result = await context.hooks.emit("transform_tool_result", {
        "tool_name": tool_name,
        "result": result,
    })

    # 7. 截断保护
    entry = context.registry.get(tool_name)
    if len(str(result)) > entry.max_result_size_chars:
        result = str(result)[:entry.max_result_size_chars] + "\n... [truncated]"

    return str(result)
```

### 4.3 执行管线对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 参数预处理 | `validateInput()` (Zod) | `coerce_tool_args()` (JSON Schema) |
| 权限检查 | `checkPermissions()` + `canUseTool()` | Agent Loop 拦截 + `check_fn` |
| Hook 位置 | Pre/Post 各一层 | Pre/Post + Transform 三层 |
| 执行分派 | `tool.call()` 直接调用 | `registry.dispatch()` 查表分派 |
| 同步/异步 | 统一 `async` | `is_async` 标记自动分派 |
| 结果映射 | `mapToolResultToToolResultBlockParam` | `transform_tool_result` hook |
| 截断保护 | `maxResultSizeChars` | `max_result_size_chars` |

---

## 5. 参数验证与类型转换

### 5.1 Claude Code — Zod Schema 运行时验证

Claude Code 使用 Zod 进行严格的运行时类型验证，并通过 `lazySchema()` 延迟创建 Schema 实例以优化启动性能。

```typescript
// src/Tool.ts — lazySchema 延迟创建

function lazySchema(builder: () => z.ZodType): () => z.ZodType {
  let cached: z.ZodType | null = null
  return () => {
    if (!cached) {
      cached = builder()
    }
    return cached
  }
}

// 示例: BashTool 的 Schema
const BashTool: Tool = {
  name: 'Bash',
  inputSchema: lazySchema(() => z.object({
    command: z.string(),
    timeout: z.number().optional(),
    cwd: z.string().optional(),
  })),
  // ...
}
```

**语义化类型处理**：Claude Code 实现了 `semanticBoolean()` 和 `semanticNumber()` 来处理 LLM 输出的语义化表达。

```typescript
// src/utils/semanticTypes.ts — 语义化类型转换

function semanticBoolean(): z.ZodType<boolean> {
  return z.unknown().transform((val) => {
    if (typeof val === 'boolean') return val
    if (typeof val === 'string') {
      const lower = val.toLowerCase().trim()
      if (['true', 'yes', '1', 'on', 'enabled'].includes(lower)) return true
      if (['false', 'no', '0', 'off', 'disabled'].includes(lower)) return false
    }
    if (typeof val === 'number') return val !== 0
    throw new Error(`Cannot convert '${val}' to boolean`)
  })
}

function semanticNumber(): z.ZodType<number> {
  return z.unknown().transform((val) => {
    if (typeof val === 'number') return val
    if (typeof val === 'string') {
      const cleaned = val.replace(/[^0-9.\-]/g, '')
      const num = parseFloat(cleaned)
      if (!isNaN(num)) return num
    }
    throw new Error(`Cannot convert '${val}' to number`)
  })
}
```

### 5.2 Hermes Agent — `coerce_tool_args()`

Hermes Agent 基于工具 Schema 中的 JSON Schema `type` 字段进行轻量级类型强制转换。

```python
# tools/coerce.py — 参数类型强制转换

def coerce_tool_args(tool_name: str, raw_args: dict) -> dict:
    """
    根据 JSON Schema type 字段，将 LLM 输出的字符串参数
    强制转换为目标类型。
    """
    entry = registry.get(tool_name)
    if entry is None:
        return raw_args

    schema = entry.schema.get("input_schema", entry.schema)
    properties = schema.get("properties", {})
    coerced = {}

    for key, value in raw_args.items():
        if key not in properties:
            coerced[key] = value
            continue

        prop_schema = properties[key]
        prop_type = prop_schema.get("type")

        coerced[key] = _coerce_value(value, prop_type, prop_schema)

    return coerced


def _coerce_value(value: Any, target_type: str | list, schema: dict) -> Any:
    """单值类型强制转换"""

    # Union types: ["string", "null"] 或 ["integer", "string"]
    if isinstance(target_type, list):
        for t in target_type:
            try:
                return _coerce_single(value, t)
            except (ValueError, TypeError):
                continue
        return value  # 所有类型都失败，返回原值

    return _coerce_single(value, target_type)


def _coerce_single(value: Any, target_type: str) -> Any:
    """单类型转换"""
    if target_type == "integer":
        if isinstance(value, str):
            return int(float(value))  # "3.0" → 3
        return int(value)
    elif target_type == "number":
        if isinstance(value, str):
            return float(value)
        return float(value)
    elif target_type == "boolean":
        if isinstance(value, str):
            return value.lower() in ("true", "yes", "1")
        return bool(value)
    # string 类型无需转换
    return value
```

### 5.3 验证策略对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 验证库 | Zod (运行时) | 手写 JSON Schema 解析 |
| Schema 延迟加载 | `lazySchema()` | 无（直接 dict） |
| 语义化处理 | `semanticBoolean()` / `semanticNumber()` | 基础 `str→int/float/bool` |
| Union 类型 | Zod `z.union()` | 遍历 `type` 列表逐个尝试 |
| 错误处理 | Zod `ZodError` 结构化错误 | 静默回退到原值 |
| 性能优化 | Schema 实例缓存 | 无缓存 |

---

## 6. Hook 机制

### 6.1 Claude Code — 三层 Hook 系统

Claude Code 的 Hook 系统基于 `settings.json` 配置，支持 PreToolUse 和 PostToolUse 两类事件。

```json
// .claude/settings.json — Hook 配置示例
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'About to run bash'"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Tool finished'"
          }
        ]
      }
    ]
  }
}
```

**Hook 返回值能力**：

```typescript
// src/hooks/types.ts — Hook 返回值定义

type PreToolUseHookResult = {
  permissionDecision?: 'allow' | 'deny' | 'ask'  // 权限决策
  updatedInput?: Record<string, unknown>           // 修改后的输入
  additionalContext?: string                       // 附加上下文
}

type PostToolUseHookResult = {
  preventContinuation?: boolean                    // 阻止后续工具调用
  updatedMCPToolOutput?: string                    // 修改 MCP 工具输出
  additionalContext?: string                       // 附加上下文
}
```

**Hook 执行流程**：

```
PreToolUse Hook 执行:
    │
    ├─ 遍历所有匹配的 hook
    │   ├─ permissionDecision = 'deny' → 立即终止，返回拒绝结果
    │   ├─ permissionDecision = 'ask'  → 弹出用户确认对话框
    │   ├─ updatedInput 非空 → 替换原始输入，继续执行
    │   └─ additionalContext → 附加到工具结果中
    │
    └─ 所有 hook 执行完毕 → 继续工具执行

PostToolUse Hook 执行:
    │
    ├─ 遍历所有匹配的 hook
    │   ├─ preventContinuation = true → 中断 Agent 循环
    │   ├─ updatedMCPToolOutput → 替换 MCP 工具输出
    │   └─ additionalContext → 附加到结果中
    │
    └─ 所有 hook 执行完毕 → 继续结果处理
```

### 6.2 Hermes Agent — 双轨 Hook 系统

Hermes Agent 实现了**双轨 Hook 系统**：Python Plugin Hooks（编程接口）和 Shell Script Hooks（配置接口）。

**Python Plugin Hooks — 11 种事件**：

```python
# plugins/hooks.py — Hook 事件定义

HOOK_EVENTS = [
    # 工具生命周期
    "pre_tool_call",       # 工具调用前
    "post_tool_call",      # 工具调用后

    # LLM 生命周期
    "pre_llm_call",        # LLM 请求前
    "post_llm_call",       # LLM 响应后

    # API 生命周期
    "pre_api_request",     # API 请求前
    "post_api_request",    # API 响应后

    # 会话生命周期
    "on_session_start",    # 会话启动
    "on_session_end",      # 会话结束
    "on_session_reset",    # 会话重置
    "on_session_finalize", # 会话终结（含清理）

    # 子 Agent
    "subagent_stop",       # 子 Agent 停止
]
```

```python
# plugins/hooks.py — Hook 管理器

class HookManager:
    def __init__(self):
        self._handlers: dict[str, list[Callable]] = {
            event: [] for event in HOOK_EVENTS
        }

    def on(self, event: str, handler: Callable) -> None:
        """注册事件处理器"""
        if event not in self._handlers:
            raise ValueError(f"Unknown hook event: {event}")
        self._handlers[event].append(handler)

    async def emit(self, event: str, data: dict) -> HookResult:
        """触发事件，返回聚合结果"""
        result = HookResult()
        for handler in self._handlers[event]:
            handler_result = await handler(data)
            result.merge(handler_result)
            if result.blocked:
                break  # 短路: 一旦阻止，不再执行后续 handler
        return result


@dataclass
class HookResult:
    blocked: bool = False
    reason: str | None = None
    modified_args: dict | None = None
    modified_result: Any = None
    additional_context: str | None = None

    def merge(self, other: 'HookResult') -> None:
        if other.blocked:
            self.blocked = True
            self.reason = other.reason
        if other.modified_args is not None:
            self.modified_args = other.modified_args
        if other.modified_result is not None:
            self.modified_result = other.modified_result
```

**Shell Script Hooks — 配置式**：

```yaml
# config.yaml — Shell Script Hook 配置
hooks:
  pre_tool_call:
    - command: "scripts/check_security.sh"
      allowlist: ["bash", "execute_code"]  # 仅对这些工具生效
      timeout: 5000  # 毫秒
  post_tool_call:
    - command: "scripts/log_result.sh"
      allowlist: ["*"]
      timeout: 3000
```

```python
# plugins/shell_hooks.py — Shell Hook 执行器

class ShellHookExecutor:
    def __init__(self, config: dict):
        self._hooks = self._load_hooks(config)
        self._mtimes: dict[str, float] = {}  # mtime 缓存

    def _load_hooks(self, config: dict) -> dict:
        """加载并验证 hook 脚本"""
        hooks = {}
        for event, hook_list in config.get("hooks", {}).items():
            for hook in hook_list:
                script_path = Path(hook["command"])
                if not script_path.exists():
                    raise FileNotFoundError(f"Hook script not found: {script_path}")
                # 记录 mtime 用于运行时校验
                self._mtimes[str(script_path)] = script_path.stat().st_mtime
                hooks.setdefault(event, []).append(hook)
        return hooks

    async def execute(self, event: str, tool_name: str, data: dict) -> HookResult:
        """执行匹配的 shell hook"""
        for hook in self._hooks.get(event, []):
            # allowlist 检查
            allowlist = hook.get("allowlist", ["*"])
            if "*" not in allowlist and tool_name not in allowlist:
                continue

            # mtime 校验（防止脚本被篡改）
            script_path = Path(hook["command"])
            current_mtime = script_path.stat().st_mtime
            if current_mtime != self._mtimes.get(str(script_path)):
                raise SecurityError(f"Hook script modified: {script_path}")

            # 执行
            proc = await asyncio.create_subprocess_shell(
                hook["command"],
                stdin=asyncio.subprocess.PIPE,
                stdout=asyncio.subprocess.PIPE,
                stderr=asyncio.subprocess.PIPE,
            )
            stdout, stderr = await asyncio.wait_for(
                proc.communicate(input=json.dumps(data).encode()),
                timeout=hook.get("timeout", 5000) / 1000,
            )

            if proc.returncode != 0:
                return HookResult(blocked=True, reason=stderr.decode())

        return HookResult()
```

### 6.3 Hook 机制对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| Hook 类型 | Settings.json 配置 | Python Plugin + Shell Script |
| 事件数量 | 6 种 (Pre/Post ToolUse 等) | 11 种 (含 LLM/API/Session) |
| 阻止执行 | `permissionDecision: 'deny'` | `blocked: true` |
| 修改输入 | `updatedInput` | `modified_args` |
| 修改输出 | `updatedMCPToolOutput` | `modified_result` |
| 中断循环 | `preventContinuation` | `blocked` |
| 安全校验 | 无 | mtime 校验 + allowlist |
| 短路执行 | 无 | `blocked` 后立即停止 |

---

## 7. 动态 Schema 重建

### 7.1 Claude Code — 不做动态重建

Claude Code 的工具 Schema 在注册时确定，运行时不会根据环境变化进行重建。工具的可用性通过 `isEnabled()` 和 `checkPermissions()` 控制，但 Schema 本身保持不变。

### 7.2 Hermes Agent — 三种动态重建场景

Hermes Agent 支持在运行时根据环境状态动态重建工具 Schema，确保 LLM 只看到当前可用的参数和描述。

**场景 1: `execute_code` — 根据可用沙箱工具重建描述**

```python
# tools/execute_code.py — 动态 Schema 重建

def rebuild_execute_code_schema() -> dict:
    """
    根据当前可用的沙箱工具，动态重建 execute_code 的描述。
    如果 Python 沙箱不可用，从描述中移除 Python 相关内容。
    """
    base_schema = {
        "type": "object",
        "properties": {
            "language": {"type": "string"},
            "code": {"type": "string"},
            "timeout": {"type": "integer", "default": 30}
        },
        "required": ["language", "code"]
    }

    # 检查可用语言
    available_languages = []
    if shutil.which("python3"):
        available_languages.append("python")
    if shutil.which("node"):
        available_languages.append("javascript")

    # 动态更新 enum
    base_schema["properties"]["language"]["enum"] = available_languages

    # 动态生成描述
    lang_list = ", ".join(available_languages) if available_languages else "none"
    description = f"Execute code in sandbox. Available languages: {lang_list}"

    return {
        "name": "execute_code",
        "description": description,
        "input_schema": base_schema,
    }
```

**场景 2: `discord_server` — 根据 Bot Intents 和 Allowlist 动态调整**

```python
# tools/discord_server.py — 动态 Schema 重建

def rebuild_discord_schema(bot_intents: set, allowlist: list[str]) -> dict:
    """
    根据 Discord Bot 的 intents 配置和频道 allowlist，
    动态调整可用操作和参数约束。
    """
    base_schema = deepcopy(DISCORD_BASE_SCHEMA)
    properties = base_schema["input_schema"]["properties"]

    # 根据 intents 移除不可用的操作
    if "SEND_MESSAGES" not in bot_intents:
        properties.pop("message", None)
    if "MANAGE_CHANNELS" not in bot_intents:
        properties.pop("create_channel", None)

    # 根据 allowlist 限制频道选择
    if allowlist:
        properties["channel_id"]["enum"] = allowlist

    return base_schema
```

**场景 3: `browser_navigate` — 移除不可用 Web 工具引用**

```python
# tools/browser_navigate.py — 动态 Schema 重建

def rebuild_browser_schema(available_tools: set[str]) -> dict:
    """
    如果 web 相关工具不可用，从 browser_navigate 的描述中
    移除对这些工具的引用，避免 LLM 生成无效的工具调用链。
    """
    description = "Navigate browser to a URL"

    if "browser_click" not in available_tools:
        description += ". Note: browser_click is not available."
    if "browser_screenshot" not in available_tools:
        description += ". Note: browser_screenshot is not available."

    return {
        "name": "browser_navigate",
        "description": description,
        "input_schema": BROWSER_NAVIGATE_SCHEMA,
    }
```

### 7.3 动态重建触发时机

```
┌─────────────────────────────────────────────────────────────────┐
│               动态 Schema 重建触发时机                            │
│                                                                 │
│  会话启动                                                       │
│    └─ 扫描所有标记了 rebuild_fn 的工具                           │
│       └─ 调用 rebuild_fn() 生成当前环境的 Schema                 │
│                                                                 │
│  MCP 工具变更                                                   │
│    └─ 收到 tools/list_changed 通知                              │
│       └─ 重新评估依赖 MCP 的工具 Schema                         │
│                                                                 │
│  环境变化检测                                                   │
│    └─ 定期检查（如沙箱进程存活、Discord 连接状态）               │
│       └─ 环境变化时触发重建                                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. MCP 工具集成

### 8.1 Claude Code — 注入式集成

Claude Code 通过 `appState.mcp.tools` 注入 MCP 工具，在 `assembleToolPool()` 阶段统一合并到工具池中。

```typescript
// src/mcp/assembleToolPool.ts — MCP 工具合并（简化）

function assembleToolPool(
  ctx: ToolUseContext,
  mcpTools: Tool[],
): Tool[] {
  let tools = getTools(ctx.permissionCtx)

  // Agent 级过滤
  tools = filterByAgentConfig(tools, ctx.agentConfig)

  // 合并 MCP 工具
  tools = [...tools, ...mcpTools]

  // deny rules 支持 mcp__server 前缀匹配
  // 例如: "mcp__github__*" 拒绝 github 服务器的所有工具
  const denyPatterns = ctx.permissionCtx.denyRules
    .filter(r => r.startsWith('mcp__'))
  if (denyPatterns.length > 0) {
    tools = tools.filter(t => {
      if (!t.isMcp) return true
      return !denyPatterns.some(p => matchMcpPattern(t.name, p))
    })
  }

  return uniqBy(tools, t => t.name)
}
```

**MCP 工具注入流程**：

```
┌─────────────────────────────────────────────────────────────────┐
│  Claude Code MCP 集成流程                                       │
│                                                                 │
│  .claude/settings.json                                          │
│    └─ mcpServers 配置                                          │
│         │                                                       │
│         ▼                                                       │
│  MCP Client Manager                                            │
│    ├─ 初始化 MCP Client 连接                                    │
│    ├─ 调用 tools/list 获取工具列表                              │
│    └─ 将 MCP 工具转换为 Tool 类型                               │
│         │                                                       │
│         ▼                                                       │
│  appState.mcp.tools                                            │
│    └─ 存储所有 MCP 工具                                        │
│         │                                                       │
│         ▼                                                       │
│  assembleToolPool()                                            │
│    ├─ 合并 built-in + MCP 工具                                 │
│    ├─ deny rules 过滤（支持 mcp__ 前缀）                       │
│    └─ uniqBy 去重（built-in 优先）                              │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 Hermes Agent — 自动发现与动态刷新

Hermes Agent 实现了更完整的 MCP 集成方案，支持多种传输协议、自动重连和动态工具刷新。

```python
# mcp/client.py — MCP 客户端管理器（简化）

class MCPClientManager:
    def __init__(self):
        self._clients: dict[str, MCPClient] = {}
        self._event_loop: asyncio.AbstractEventLoop | None = None

    async def connect(self, server_config: dict) -> None:
        """连接 MCP 服务器，支持多种传输协议"""
        server_name = server_config["name"]

        # 为每个 MCP 服务器创建专用事件循环（线程安全）
        loop = asyncio.new_event_loop()
        self._event_loop = loop

        if server_config.get("transport") == "streamable_http":
            client = StreamableHTTPClient(server_config)
        else:
            # 默认 stdio 传输
            client = StdioClient(server_config)

        # 自动重连 + 指数退避
        client.set_retry_policy(
            max_retries=5,
            backoff_base=2.0,
            backoff_max=60.0,
        )

        await client.connect()
        self._clients[server_name] = client

        # 注册 tools/list_changed 通知处理器
        client.on_notification("tools/list_changed", self._on_tools_changed)

    async def _on_tools_changed(self, server_name: str) -> None:
        """MCP 服务器通知工具列表变更，动态刷新"""
        client = self._clients[server_name]
        new_tools = await client.list_tools()

        # include/exclude 过滤
        config = client.config
        includes = config.get("include_tools", [])
        excludes = config.get("exclude_tools", [])

        filtered = []
        for tool in new_tools:
            if excludes and tool.name in excludes:
                continue
            if includes and tool.name not in includes:
                continue
            filtered.append(tool)

        # 碰撞保护: MCP 工具不覆盖 built-in 工具
        for tool in filtered:
            prefixed_name = f"mcp__{server_name}__{tool.name}"
            if not registry.is_registered(prefixed_name):
                registry.register_mcp(
                    name=prefixed_name,
                    server_name=server_name,
                    schema=tool.input_schema,
                    handler=partial(client.call_tool, tool.name),
                    is_async=True,
                    description=tool.description,
                )

    async def disconnect_all(self) -> None:
        """断开所有 MCP 连接"""
        for client in self._clients.values():
            await client.disconnect()
        self._clients.clear()
```

**MCP 传输协议支持**：

```
┌─────────────────────────────────────────────────────────────────┐
│              Hermes Agent MCP 传输协议                           │
│                                                                 │
│  ┌─────────────────┐   ┌──────────────────┐   ┌─────────────┐ │
│  │  Stdio 传输      │   │  HTTP 传输        │   │ Streamable  │ │
│  │                 │   │                  │   │ HTTP 传输    │ │
│  │  stdin/stdout   │   │  HTTP POST       │   │             │ │
│  │  JSON-RPC 2.0   │   │  JSON-RPC 2.0    │   │ SSE + POST  │ │
│  │                 │   │                  │   │             │ │
│  │  适用: 本地进程  │   │  适用: 远程服务   │   │ 适用: 云服务│ │
│  └─────────────────┘   └──────────────────┘   └─────────────┘ │
│                                                                 │
│  线程安全: 每个 MCP 服务器使用专用 event loop                    │
│  自动重连: 指数退避 (base=2, max=60s, retries=5)                │
│  动态刷新: tools/list_changed 通知触发工具列表更新               │
└─────────────────────────────────────────────────────────────────┘
```

### 8.3 MCP 集成对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 传输协议 | Stdio | Stdio + HTTP + StreamableHTTP |
| 工具注入 | `appState.mcp.tools` 注入 | `register_mcp()` 注册到全局表 |
| 动态刷新 | 无（启动时加载） | `tools/list_changed` 通知 |
| 自动重连 | 无 | 指数退避重连 |
| 线程安全 | 单线程（Node.js） | 专用 event loop |
| 过滤机制 | deny rules (`mcp__` 前缀) | include/exclude 列表 |
| 碰撞保护 | `uniqBy` 保留首次出现 | `register_mcp` 检查覆盖 |

---

## 9. 影子防护

影子防护（Shadow Protection）确保工具名称冲突时，内置工具不被外部工具（MCP 或插件）意外覆盖。

### 9.1 Claude Code — `uniqBy` 保留首次出现

Claude Code 在工具池组装阶段使用 `uniqBy` 按工具名称去重，由于内置工具先于 MCP 工具加入列表，内置工具自然优先。

```typescript
// src/tools.ts — uniqBy 去重

import { uniqBy } from 'lodash-es'

function assembleToolPool(ctx: ToolUseContext, mcpTools: Tool[]): Tool[] {
  // 内置工具先加入
  let tools = getTools(ctx.permissionCtx)

  // MCP 工具后加入
  tools = [...tools, ...mcpTools]

  // uniqBy 保留第一个（即内置工具优先）
  return uniqBy(tools, t => t.name)
}
```

```
┌─────────────────────────────────────────────────────────────────┐
│  Claude Code 影子防护: uniqBy 保留首次出现                      │
│                                                                 │
│  合并前:                                                        │
│    [Read(built-in), Edit(built-in), ..., Read(mcp__fs), ...]   │
│                                                                 │
│  uniqBy(tools, t => t.name):                                   │
│    [Read(built-in), Edit(built-in), ...]  ← MCP Read 被丢弃    │
│                                                                 │
│  特点: 静默丢弃，无警告                                         │
└─────────────────────────────────────────────────────────────────┘
```

### 9.2 Hermes Agent — 显式拒绝非 MCP 覆盖

Hermes Agent 在注册阶段就进行显式的冲突检测，区分"非 MCP 覆盖 built-in"（拒绝）和"MCP 覆盖 MCP"（允许）两种情况。

```python
# tools/registry.py — 影子防护

class ToolRegistry:
    def register(self, name: str, **kwargs) -> None:
        """注册工具（非 MCP）"""
        if name in self._tools:
            existing = self._tools[name]
            if not existing.is_mcp:
                # 非 MCP 工具不允许覆盖已有的非 MCP 工具
                raise ValueError(
                    f"Cannot register non-MCP tool '{name}': "
                    f"already registered as built-in tool"
                )
            # 非 MCP 可以覆盖 MCP 工具（built-in 优先）
            logger.warning(f"Non-MCP tool '{name}' overriding MCP tool")
        super().register(name, is_mcp=False, **kwargs)

    def register_mcp(self, name: str, server_name: str, **kwargs) -> None:
        """注册 MCP 工具"""
        if name in self._tools:
            existing = self._tools[name]
            if not existing.is_mcp:
                # MCP 工具不允许覆盖 built-in 工具
                logger.warning(
                    f"MCP tool '{name}' from server '{server_name}' "
                    f"conflicts with built-in tool, skipping"
                )
                return
            # MCP 可以覆盖 MCP（来自不同服务器的同名工具）
            logger.info(
                f"MCP tool '{name}' from '{server_name}' "
                f"overriding existing MCP tool from '{existing.server_name}'"
            )
        super().register(name, is_mcp=True, server_name=server_name, **kwargs)
```

```
┌─────────────────────────────────────────────────────────────────┐
│  Hermes Agent 影子防护: 显式冲突检测                             │
│                                                                 │
│  注册决策矩阵:                                                  │
│  ┌──────────────┬────────────────┬────────────────┐             │
│  │              │ 已有: built-in │ 已有: MCP      │             │
│  ├──────────────┼────────────────┼────────────────┤             │
│  │ 新增: built-in│  REJECT (报错) │  ALLOW (覆盖)  │             │
│  │ 新增: MCP    │  SKIP (警告)   │  ALLOW (覆盖)  │             │
│  └──────────────┴────────────────┴────────────────┘             │
│                                                                 │
│  特点: 显式决策，有日志记录                                     │
└─────────────────────────────────────────────────────────────────┘
```

### 9.3 影子防护对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 检测时机 | 工具池组装时 | 注册时 |
| 检测方式 | `uniqBy` 去重 | 显式名称冲突检查 |
| built-in vs built-in | 不会重复注册 | `ValueError` 报错 |
| built-in vs MCP | built-in 优先（静默） | 跳过 MCP（警告日志） |
| MCP vs MCP | 先到先得 | 后到覆盖（含日志） |
| 通知机制 | 无 | `logger.warning/info` |

---

## 10. 核心对比总结

### 10.1 全景对比表

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| **语言** | TypeScript | Python |
| **注册方式** | 硬编码集中 (`tools.ts`) | 自注册分散 (模块级 `register()`) |
| **发现机制** | 手动 `import` | AST 自动扫描 + `importlib` |
| **Schema 类型** | Zod + JSON Schema 双轨 | 标准 JSON Schema |
| **分组系统** | 无显式分组 | Toolset (30+ 组，支持组合) |
| **过滤层级** | 3 层 (全量→权限→Agent) | 2 层 (工具集→运行时) |
| **动态 Schema** | 无 | 3 种场景 (沙箱/Discord/Browser) |
| **参数验证** | Zod 运行时 + 语义化类型 | JSON Schema 类型强制转换 |
| **Hook 事件** | 6 种 | 11 种 |
| **Hook 类型** | Settings.json 配置 | Python Plugin + Shell Script |
| **MCP 传输** | Stdio | Stdio + HTTP + StreamableHTTP |
| **MCP 动态刷新** | 无 | `tools/list_changed` 通知 |
| **MCP 自动重连** | 无 | 指数退避重连 |
| **影子防护** | `uniqBy` 保留首次 | 显式冲突检测 + 日志 |
| **UI 渲染** | 10+ React 渲染方法 | emoji + CLI 文本 |
| **工具数量** | ~40 | ~60+ |
| **工厂函数** | `buildTool()` 填充默认值 | `dataclass` 直接定义 |

### 10.2 设计哲学对比

```
┌─────────────────────────────────────────────────────────────────┐
│                    设计哲学对比                                   │
│                                                                 │
│  Claude Code                         Hermes Agent               │
│  ┌───────────────────────┐          ┌───────────────────────┐   │
│  │ "企业级全栈框架"       │          │ "插件化工具平台"       │   │
│  │                       │          │                       │   │
│  │ + 类型安全 (Zod)      │          │ + 约定优于配置         │   │
│  │ + UI 深度集成 (React) │          │ + 运行时灵活性         │   │
│  │ + 权限体系完善         │          │ + 插件生态友好         │   │
│  │ + Feature Flag 控制   │          │ + 动态 Schema 重建     │   │
│  │                       │          │ + MCP 协议完整         │   │
│  │ - 新增工具成本高       │          │ - 类型保障较弱         │   │
│  │ - 缺少动态能力         │          │ - UI 渲染能力有限      │   │
│  │ - MCP 集成较简单       │          │                       │   │
│  └───────────────────────┘          └───────────────────────┘   │
│                                                                 │
│  适用场景:                           适用场景:                   │
│  - 需要强类型保障的企业级应用         - 需要快速扩展工具集        │
│  - 需要 Rich UI 集成的 IDE 场景      - 需要动态环境适应          │
│  - 工具集相对稳定的场景              - 需要完整 MCP 协议支持     │
└─────────────────────────────────────────────────────────────────┘
```

### 10.3 工具执行管线完整对比

```
┌─────────────────────────────────────────────────────────────────┐
│              工具执行管线完整对比                                 │
│                                                                 │
│  Claude Code                                                    │
│  ═══════════                                                   │
│  API Response                                                   │
│    → PreToolUse Hooks (permissionDecision / updatedInput)       │
│    → validateInput() [Zod]                                      │
│    → checkPermissions() [deny/allow rules]                      │
│    → canUseTool() [Agent-level filter]                          │
│    → tool.call() [async execution]                              │
│    → PostToolUse Hooks (preventContinuation / context)          │
│    → mapToolResultToToolResultBlockParam()                      │
│  API Request                                                    │
│                                                                 │
│  Hermes Agent                                                   │
│  ═══════════                                                   │
│  API Response                                                   │
│    → coerce_tool_args() [JSON Schema type coercion]             │
│    → Agent Loop intercept [availability check]                  │
│    → pre_tool_call hook [Python Plugin]                         │
│    → registry.dispatch() [lookup → check_fn → handler]          │
│    → post_tool_call hook [Python Plugin]                        │
│    → transform_tool_result hook [formatting / truncation]       │
│  API Request                                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 附录

### A. 关键源码文件索引

**Claude Code (TypeScript)**:

| 文件 | 功能 |
|------|------|
| `src/Tool.ts` | Tool 类型定义 + `buildTool()` 工厂函数 |
| `src/tools.ts` | `getAllBaseTools()` 集中注册入口 |
| `src/tools/executeTool.ts` | 工具执行管线核心逻辑 |
| `src/hooks/types.ts` | Hook 类型定义 |
| `src/hooks/executeHooks.ts` | Hook 执行引擎 |
| `src/mcp/assembleToolPool.ts` | 工具池组装 + MCP 合并 |
| `src/utils/semanticTypes.ts` | 语义化类型转换 |

**Hermes Agent (Python)**:

| 文件 | 功能 |
|------|------|
| `tools/registry.py` | `ToolRegistry` + `ToolEntry` 定义 |
| `tools/toolsets.py` | 30+ 工具集定义 + `resolve_toolset()` |
| `tools/__init__.py` | AST 自动发现 + 模块加载 |
| `tools/coerce.py` | `coerce_tool_args()` 类型强制转换 |
| `agent/loop.py` | Agent Loop 工具执行拦截 |
| `plugins/hooks.py` | `HookManager` + 11 种事件 |
| `plugins/shell_hooks.py` | Shell Script Hook 执行器 |
| `mcp/client.py` | MCP 客户端管理器 |

### B. 术语表

| 术语 | 说明 |
|------|------|
| Toolset | Hermes Agent 的工具分组机制，支持组合和递归解析 |
| 影子防护 | 防止外部工具覆盖内置工具的机制 |
| 动态 Schema 重建 | 运行时根据环境变化重新生成工具 Schema |
| `coerce_tool_args` | 将 LLM 输出的字符串参数强制转换为目标类型 |
| `buildTool()` | Claude Code 的工具工厂函数，填充安全默认值 |
| `uniqBy` | Lodash 工具函数，按指定键去重，保留首次出现 |
| `tools/list_changed` | MCP 协议通知，表示服务器端工具列表已变更 |
| 钻石依赖 | 多个工具集通过 `includes` 间接包含同一工具集 |
| mtime 校验 | 通过文件修改时间检测脚本是否被篡改 |
| StreamableHTTP | MCP 传输协议，基于 SSE + HTTP POST |

### C. Hook 事件完整列表

| 事件 | Claude Code | Hermes Agent | 触发时机 |
|------|:-----------:|:------------:|---------|
| PreToolUse | Y | Y (`pre_tool_call`) | 工具执行前 |
| PostToolUse | Y | Y (`post_tool_call`) | 工具执行后 |
| PreLLMCall | - | Y (`pre_llm_call`) | LLM 请求前 |
| PostLLMCall | - | Y (`post_llm_call`) | LLM 响应后 |
| PreAPIRequest | - | Y (`pre_api_request`) | API 请求前 |
| PostAPIRequest | - | Y (`post_api_request`) | API 响应后 |
| SessionStart | - | Y (`on_session_start`) | 会话启动 |
| SessionEnd | - | Y (`on_session_end`) | 会话结束 |
| SessionReset | - | Y (`on_session_reset`) | 会话重置 |
| SessionFinalize | - | Y (`on_session_finalize`) | 会话终结 |
| SubagentStop | - | Y (`subagent_stop`) | 子 Agent 停止 |
| TransformResult | - | Y (`transform_tool_result`) | 结果后处理 |

---

*本文档基于 Claude Code (TypeScript) 与 Hermes Agent (Python) 源码级对比分析生成，涵盖工具注册、分组过滤、执行管线、参数验证、Hook 机制、动态 Schema、MCP 集成及影子防护等核心机制。*
