---
title: Claude Code MCP 协议机制深度解析
type: source
source_type: 源码分析
created_at: 2026-04-26
processed_from: raw/processed/claude code 架构分析/claude-code-mcp-protocol-mechanism.md
raw_note: raw/processed/claude code 架构分析/claude-code-mcp-protocol-mechanism.md
processing_status: processed
related_concepts:
  - MCP协议
  - 模型上下文协议
  - 工具集成
  - MCP_Client
  - MCP_Server
related_entities: []
---

# Claude Code MCP 协议机制深度解析

**分析时间**: 2026-04-22
**来源**: [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 来源信息

- **源码项目**: claude-code-haha
- **原始文件**: `raw/unprocessed/claude code 架构分析/claude-code-mcp-protocol-mechanism.md`

---

## 核心摘要

Claude Code 需要连接任意外部工具和服务（GitHub、Slack、数据库等），需要一个标准化的工具集成协议。MCP（Model Context Protocol）应运而生。

**MCP 架构**：
- **MCP Client**: 7种传输协议、工具发现和自动注册、权限管理
- **MCP Server**: 暴露自身能力给其他客户端

---

## 关键观点

### 1. MCP 架构

```
┌─────────────────────────────────────────────┐
│  Claude Code                                │
│                                             │
│  MCP Client (内置)                           │
│  ├─ 7 种传输协议                             │
│  ├─ 工具发现和自动注册                        │
│  ├─ 权限管理（复用三层规则）                  │
│  ├─ 资源读取 (ListMcpResources)              │
│  └─ 认证 (McpAuthTool)                       │
│                                             │
│  MCP Server (自身可作为服务器)               │
│  ├─ 暴露自身能力给其他客户端                  │
│  └─ 入口: src/entrypoints/mcp.ts             │
│                                             │
├─────────────────────────────────────────────┤
│  外部 MCP 服务器                              │
│  ├─ GitHub MCP Server                       │
│  ├─ Slack MCP Server                       │
│  ├─ Database MCP Server                     │
│  ├─ Notion MCP Server                       │
│  └─ 任何第三方 MCP 服务                      │
└─────────────────────────────────────────────┘
```

### 2. MCP 工具集成

```typescript
// MCP 工具与内置工具统一管理
export function assembleToolPool(permissionContext, mcpTools): Tools {
  const builtInTools = getTools(permissionContext)
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)
  // 内置工具排序在前（保证 prompt-cache 稳定性）
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

### 3. MCP 相关工具

| 工具 | 功能 |
|------|------|
| MCPTool | 调用 MCP 服务器上的工具 |
| McpAuthTool | MCP 认证 |
| ListMcpResourcesTool | 列出 MCP 资源 |
| ReadMcpResourceTool | 读取 MCP 资源 |

---

## 关键源码

| 文件 | 功能 |
|------|------|
| `src/entrypoints/mcp.ts` | MCP 服务器入口 |
| `src/services/mcp/` | MCP 服务层 |
| `src/tools/MCPTool/` | MCP 工具代理 |
| `src/tools/McpAuthTool/` | MCP 认证 |
| `src/tools/ListMcpResourcesTool/` | MCP 资源列表 |
| `src/tools/ReadMcpResourceTool/` | MCP 资源读取 |

---

## 可抽取的概念

- [[MCP协议]]
- [[模型上下文协议]]
- [[工具集成]]
- [[MCP_Client]]
- [[MCP_Server]]

## 待确认问题

- 7种传输协议的具体实现
- MCP 在生产环境中的性能表现