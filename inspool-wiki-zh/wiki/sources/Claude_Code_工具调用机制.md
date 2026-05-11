---
title: Claude Code 工具调用机制深度解析
type: source
source_type: 源码分析
created_at: 2026-04-26
processed_from: raw/processed/claude code 架构分析/claude-code-tool-use-mechanism.md
raw_note: raw/processed/claude code 架构分析/claude-code-tool-use-mechanism.md
processing_status: processed
related_concepts:
  - 工具调用
  - 工具注册表
  - 工具池
  - 沙箱隔离
  - MCP工具
  - MCP协议
related_entities: []
---

# Claude Code 工具调用机制深度解析

**分析时间**: 2026-04-22
**来源**: [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 来源信息

- **源码项目**: claude-code-haha
- **原始文件**: `raw/unprocessed/claude code 架构分析/claude-code-tool-use-mechanism.md`

---

## 核心摘要

LLM 只能生成文本，无法直接操作文件系统、执行命令、访问网络。工具调用机制赋予 LLM "行动能力"。

**工具调用循环**：
- 用户输入 → API 调用 → LLM 返回工具调用 → 执行工具 → 结果回填 → 再次 API 调用

---

## 关键观点

### 1. 工具调用循环

```
用户: "帮我写个 hello.py"
    │
    ▼
API 调用（带工具定义）
    │
    ▼
LLM 返回: "好的" + tool_use: FileWriteTool{path:"hello.py", content:"print('hello')"}
    │
    ▼
Claude Code 解析工具调用
    │
    ├─ Input: 验证参数格式
    ├─ Permission Gate: 权限检查
    ├─ Sandbox: 沙箱隔离
    ├─ Execute: 执行工具 → 得到结果
    └─ Render: 渲染输出到 TUI
    │
    ▼
结果回填到 mutableMessages → 再次调用 API（多轮循环）
```

### 2. 30+ 工具分类

| 类别 | 工具 | 功能 |
|------|------|------|
| **文件** | FileReadTool | 读取文件 |
| | FileEditTool | 编辑文件（搜索替换） |
| | FileWriteTool | 写入文件 |
| | GlobTool | 文件模式匹配 |
| | GrepTool | 内容搜索 |
| **命令** | BashTool | Shell 命令执行 |
| | PowerShellTool | PowerShell 执行 |
| **智能体** | AgentTool | 子 Agent 执行 |
| | TaskCreateTool | 任务创建 |
| | TaskListTool | 任务列表 |
| **外部** | WebFetchTool | 网页抓取 |
| | WebSearchTool | 网页搜索 |
| | MCPTool | MCP 工具代理 |

### 3. 工具池组装

```typescript
export function assembleToolPool(permissionContext, mcpTools): Tools {
  const builtInTools = getTools(permissionContext)        // 内置工具
  const allowedMcpTools = filterToolsByDenyRules(mcpTools) // MCP 工具
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

---

## 关键源码

| 文件 | 功能 |
|------|------|
| `src/Tool.ts` | 工具类型定义 |
| `src/tools.ts` | 工具注册表 + 工具池组装 |
| `src/tools/BashTool/` | Bash 命令执行 |
| `src/tools/FileReadTool/` | 文件读取 |
| `src/tools/FileEditTool/` | 文件编辑 |
| `src/tools/AgentTool/` | 子 Agent 系统 |

---

## 可抽取的概念

- [[工具调用]]
- [[工具注册表]]
- [[工具池]]
- [[沙箱隔离]]
- [[MCP工具]]

## 待确认问题

- 工具执行超时处理
- 工具结果缓存策略