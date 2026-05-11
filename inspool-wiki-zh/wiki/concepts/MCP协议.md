---
title: MCP协议
type: concept
category: integration
related_sources:
  - sources/Claude_Code_MCP_协议机制
related_concepts:
  - 工具集成
  - MCP_Client
  - MCP_Server
---

# MCP 协议 (Model Context Protocol)

Claude Code 的外部工具和服务集成协议。

## 架构

- **MCP Client**: 7种传输协议、工具发现和自动注册
- **MCP Server**: 暴露自身能力给其他客户端

## 工具集成

```typescript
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

## 相关文档

- [[sources/Claude_Code_MCP_协议机制]]