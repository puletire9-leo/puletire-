---
processing_status: processed
reviewed_at: 2026-04-26
processed_at: 2026-04-26
processed_into: [[sources/Claude_Code_MCP_协议机制]]
ingest_group: claude-code-架构分析
---

# Claude Code MCP 协议机制深度解析

> 基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 目录

1. [核心问题](#1-核心问题)
2. [整体架构](#2-整体架构)
3. [传输层（Transport Layer）](#3-传输层transport-layer)
4. [客户端管理与生命周期](#4-客户端管理与生命周期)
5. [工具桥接（Tool Bridging）](#5-工具桥接tool-bridging)
6. [资源与提示（Resources & Prompts）](#6-资源与提示resources--prompts)
7. [权限集成](#7-权限集成)
8. [配置系统](#8-配置系统)
9. [Elicitation（用户交互）](#9-elicitation用户交互)
10. [通知系统](#10-通知系统)
11. [MCP Skills 与 Rich Output](#11-mcp-skills-与-rich-output)
12. [日志与错误处理](#12-日志与错误处理)
13. [MCP Server 模式](#13-mcp-server-模式)
14. [完整数据流](#14-完整数据流)
15. [总结](#15-总结)

---

## 1. 核心问题

Claude Code 需要与外部工具和服务（GitHub、Slack、数据库、文件系统等）交互，但不能为每个服务硬编码专用工具。MCP（Model Context Protocol）提供了一套**标准化的协议**，让 Claude Code 能够：

- **动态发现**外部服务器提供的工具、资源和提示
- **统一调用**不同传输方式（本地进程、HTTP、WebSocket）的工具
- **安全控制**每个工具的访问权限
- **实时响应**服务器的能力变更通知

MCP 的核心价值是**将 Claude Code 从"封闭工具集"变为"开放工具平台"**。

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Claude Code (CLI)                              │
│                                                                         │
│  ┌──────────────┐    ┌────────────────────┐    ┌───────────────────┐   │
│  │  MCP Config   │───>│ MCPConnectionManager│───>│  MCP Client       │   │
│  │  (config.ts)  │    │ (useManageMCP      │    │  (client.ts)      │   │
│  │               │    │  Connections.ts)    │    │                   │   │
│  └──────────────┘    └────────────────────┘    └───────┬───────────┘   │
│                                                       │               │
│  ┌────────────────────────────────────────────────────┼───────────┐   │
│  │                    Transport Layer                   │           │   │
│  │  ┌─────────┐ ┌──────┐ ┌───────┐ ┌──────┐ ┌──────┐│ ┌───────┐ │   │
│  │  │ Stdio   │ │ SSE  │ │ HTTP  │ │  WS   │ │SDK   ││ │InProc │ │   │
│  │  │Transport│ │Trans.│ │Trans. │ │Trans. │ │Trans. ││ │Trans. │ │   │
│  │  └────┬────┘ └──┬───┘ └──┬────┘ └──┬───┘ └──┬───┘│ └──┬────┘ │   │
│  └───────┼─────────┼────────┼────────┼────────┼─────┼────┼──────┘   │
│          │         │        │        │        │     │    │          │
│  ────────┼─────────┼────────┼────────┼────────┼─────┼────┼────────── │
│          v         v        v        v        v     v    v          │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              MCP Servers (External / Internal)                │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

**核心文件清单：**

| 文件 | 职责 |
|------|------|
| `src/services/mcp/client.ts` | **核心**：连接管理、工具桥接、资源/提示获取 |
| `src/services/mcp/types.ts` | 类型定义、配置 Schema |
| `src/services/mcp/config.ts` | 配置加载、解析、策略过滤 |
| `src/services/mcp/MCPConnectionManager.tsx` | React Context 提供重连/切换能力 |
| `src/services/mcp/useManageMCPConnections.ts` | **核心**：生命周期管理、自动重连 |
| `src/services/mcp/InProcessTransport.ts` | 进程内传输 |
| `src/services/mcp/SdkControlTransport.ts` | SDK 控制传输桥 |
| `src/utils/mcpWebSocketTransport.ts` | WebSocket 传输 |
| `src/services/mcp/auth.ts` | OAuth 认证 |
| `src/services/mcp/elicitationHandler.ts` | Elicitation 处理 |
| `src/services/mcp/channelNotification.ts` | Channel 通知 |
| `src/services/mcp/channelPermissions.ts` | Channel 权限中继 |
| `src/services/mcp/normalization.ts` | 名称规范化 |
| `src/services/mcp/mcpStringUtils.ts` | 工具名解析/构建 |
| `src/services/mcp/headersHelper.ts` | 动态 Headers |
| `src/services/mcp/envExpansion.ts` | 环境变量展开 |
| `src/tools/MCPTool/MCPTool.ts` | MCPTool 基础定义 |
| `src/tools/MCPTool/UI.tsx` | MCP 工具 UI 渲染 |
| `src/entrypoints/mcp.ts` | MCP Server 入口（Claude Code 作为 Server） |
| `src/utils/mcpValidation.ts` | 输出截断/验证 |
| `src/utils/mcpOutputStorage.ts` | 二进制内容持久化 |

---

## 3. 传输层（Transport Layer）

### 3.1 支持的传输类型

**源码**: `src/services/mcp/types.ts` 第 23-26 行

```typescript
export const TransportSchema = lazySchema(() =>
  z.enum(['stdio', 'sse', 'sse-ide', 'http', 'ws', 'sdk']),
)
```

共 **8 种配置类型**（含内部类型）：

| 类型 | Schema | 用途 | 连接方式 |
|------|--------|------|---------|
| `stdio` | `McpStdioServerConfigSchema` | 本地子进程通信 | 子进程 stdin/stdout |
| `sse` | `McpSSEServerConfigSchema` | Server-Sent Events | HTTP 长连接 |
| `sse-ide` | `McpSSEIDEServerConfigSchema` | IDE 扩展 SSE | 内部专用 |
| `http` | `McpHTTPServerConfigSchema` | Streamable HTTP | HTTP 请求/响应 |
| `ws` | `McpWebSocketServerConfigSchema` | WebSocket | 全双工连接 |
| `ws-ide` | `McpWebSocketIDEServerConfigSchema` | IDE WebSocket | 内部专用 |
| `sdk` | `McpSdkServerConfigSchema` | SDK 进程内桥接 | 进程内消息 |
| `claudeai-proxy` | `McpClaudeAIProxyServerConfigSchema` | claude.ai 代理 | HTTP 代理 |

### 3.2 Stdio 传输

**源码**: `src/services/mcp/client.ts` 第 944-958 行

```typescript
transport = new StdioClientTransport({
  command: finalCommand,
  args: finalArgs,
  env: {
    ...subprocessEnv(),
    ...serverRef.env,
  } as Record<string, string>,
  stderr: 'pipe', // 防止 MCP server 的错误输出打印到 UI
})
```

**关键设计**：
- 使用 `@modelcontextprotocol/sdk` 的 `StdioClientTransport`
- 支持 `CLAUDE_CODE_SHELL_PREFIX` 环境变量作为命令前缀
- stderr 被管道化以捕获日志（上限 64MB）
- **进程清理**采用渐进式信号升级：`SIGINT` (100ms) → `SIGTERM` (400ms) → `SIGKILL`

### 3.3 SSE 传输

**源码**: `src/services/mcp/client.ts` 第 619-676 行

```typescript
const transportOptions: SSEClientTransportOptions = {
  authProvider,
  fetch: wrapFetchWithTimeout(
    wrapFetchWithStepUpDetection(createFetchWithInit(), authProvider),
  ),
  requestInit: {
    headers: {
      'User-Agent': getMCPUserAgent(),
      ...combinedHeaders,
    },
  },
}
// EventSource 使用不带超时的独立 fetch（长连接）
transportOptions.eventSourceInit = {
  fetch: async (url, init) => { /* 无超时包装 */ },
}
transport = new SSEClientTransport(new URL(serverRef.url), transportOptions)
```

**关键设计**：
- **OAuth 认证**：通过 `ClaudeAuthProvider` 自动处理
- **Step-up 检测**：`wrapFetchWithStepUpDetection` 检测 403 响应
- **双 fetch 策略**：普通请求有 60s 超时，EventSource 长连接无超时
- **Headers 组合**：静态 headers + 动态 headersHelper 脚本输出

### 3.4 Streamable HTTP 传输

**源码**: `src/services/mcp/client.ts` 第 784-864 行

```typescript
const transportOptions: StreamableHTTPClientTransportOptions = {
  authProvider,
  fetch: wrapFetchWithTimeout(
    wrapFetchWithStepUpDetection(createFetchWithInit(), authProvider),
  ),
  requestInit: {
    ...proxyOptions,
    headers: {
      'User-Agent': getMCPUserAgent(),
      ...(sessionIngressToken && !hasOAuthTokens && {
        Authorization: `Bearer ${sessionIngressToken}`,
      }),
      ...combinedHeaders,
    },
  },
}
transport = new StreamableHTTPClientTransport(new URL(serverRef.url), transportOptions)
```

**关键设计**：
- 自动附加 `Accept: application/json, text/event-stream`（MCP 规范要求）
- 支持 **Session Ingress** 代理路由（远程会话场景）
- OAuth token 存在时不覆盖为 session ingress token
- **Session 过期检测**：HTTP 404 + JSON-RPC -32001 触发自动重连

### 3.5 WebSocket 传输

**源码**: `src/utils/mcpWebSocketTransport.ts` 第 22-200 行

```typescript
export class WebSocketTransport implements Transport {
  constructor(private ws: WebSocketLike) {
    this.opened = new Promise((resolve, reject) => {
      // Bun 和 Node.js 使用不同的事件监听方式
      if (this.isBun) {
        nws.addEventListener('open', onOpen)
        nws.addEventListener('error', onError)
      } else {
        nws.on('open', () => resolve())
        nws.on('error', error => reject(error))
      }
    })
  }
  async send(message: JSONRPCMessage): Promise<void> {
    const json = jsonStringify(message)
    if (this.isBun) {
      this.ws.send(json) // Bun 的 send 是同步的
    } else {
      await new Promise<void>((resolve, reject) => {
        (this.ws as unknown as WsWebSocket).send(json, error => {
          error ? reject(error) : resolve()
        })
      })
    }
  }
}
```

**关键设计**：
- **跨运行时兼容**：同时支持 Bun 原生 WebSocket 和 Node.js `ws` 包
- 使用 `mcp` 作为 WebSocket 子协议
- 支持 TLS 选项和代理配置
- 消息通过 `JSONRPCMessageSchema` 验证

### 3.6 In-Process 传输

**源码**: `src/services/mcp/InProcessTransport.ts` 第 11-63 行

```typescript
class InProcessTransport implements Transport {
  private peer: InProcessTransport | undefined
  async send(message: JSONRPCMessage): Promise<void> {
    if (this.closed) throw new Error('Transport is closed')
    queueMicrotask(() => {
      this.peer?.onmessage?.(message)
    })
  }
}
export function createLinkedTransportPair(): [Transport, Transport] {
  const a = new InProcessTransport()
  const b = new InProcessTransport()
  a._setPeer(b)
  b._setPeer(a)
  return [a, b]
}
```

用于 **Claude-in-Chrome** 和 **Computer Use** MCP 服务器，避免启动 ~325MB 的子进程。消息通过 `queueMicrotask` 异步投递以避免栈溢出。

### 3.7 SDK Control 传输

**源码**: `src/services/mcp/SdkControlTransport.ts` 第 60-136 行

```
CLI Process                          SDK Process
┌──────────────────┐                ┌──────────────────┐
│ MCP Client       │                │ MCP Server       │
│     │            │                │     │            │
│ SdkControlClient │──stdout/stdin──>│ SdkControlServer │
│ Transport        │  control msg    │ Transport        │
└──────────────────┘                └──────────────────┘
```

- `SdkControlClientTransport`：CLI 端，将 JSONRPC 消息包装为控制请求发送
- `SdkControlServerTransport`：SDK 端，透传消息给 MCP Server
- 支持多个 SDK MCP 服务器同时运行

### 3.8 claude.ai Proxy 传输

**源码**: `src/services/mcp/client.ts` 第 868-903 行

```typescript
const fetchWithAuth = createClaudeAiProxyFetch(globalThis.fetch)
// fetchWithAuth 自动附加 OAuth Bearer token，并在 401 时重试一次
transport = new StreamableHTTPClientTransport(new URL(proxyUrl), {
  fetch: wrapFetchWithTimeout(fetchWithAuth),
  requestInit: {
    headers: {
      'User-Agent': getMCPUserAgent(),
      'X-Mcp-Client-Session-Id': getSessionId(),
    },
  },
})
```

### 3.9 传输类型对比

| 维度 | Stdio | SSE | HTTP | WebSocket | InProcess | SDK |
|------|-------|-----|------|-----------|-----------|-----|
| **方向** | 双向 | 请求+推送 | 请求/响应 | 全双工 | 全双工 | 双向 |
| **延迟** | 低 | 中 | 中 | 低 | 最低 | 低 |
| **适用场景** | 本地工具 | 远程服务 | 远程服务 | 实时通信 | 内嵌服务 | SDK 集成 |
| **重连** | 进程重启 | 自动 | 自动 | 自动 | N/A | N/A |
| **认证** | 环境变量 | OAuth | OAuth/Token | TLS | N/A | N/A |

---

## 4. 客户端管理与生命周期

### 4.1 状态机

**源码**: `src/services/mcp/types.ts` 第 180-227 行

```
                    ┌──────────┐
                    │ pending  │ (初始状态)
                    └────┬─────┘
                         │ connectToServer()
              ┌──────────┼──────────┐
              v          v          v
      ┌──────────┐ ┌──────────┐ ┌──────────────┐
      │connected │ │ failed   │ │ needs-auth   │
      └────┬─────┘ └──────────┘ └──────────────┘
           │
           │ onclose / toggle
           v
      ┌──────────┐
      │ disabled │
      └──────────┘
```

**五种状态**：
- `pending` — 初始状态，等待连接
- `connected` — 连接成功，工具/资源可用
- `failed` — 连接失败
- `needs-auth` — 需要 OAuth 认证
- `disabled` — 用户手动禁用

### 4.2 两阶段加载

**源码**: `src/services/mcp/useManageMCPConnections.ts` 第 143-1129 行

```
┌─────────────────────────────────────────────────────────────┐
│  Phase 1: 快速加载（本地配置）                               │
│  ────────────────────────────────────                       │
│  1. getClaudeCodeMcpConfigs()                               │
│     ├─ enterprise/ managed-mcp.json                         │
│     ├─ plugins/ 插件 MCP 服务器                              │
│     ├─ user/ ~/.claude.json                                 │
│     ├─ project/ .mcp.json (从根到 CWD)                      │
│     └─ local/ .claude/settings.local.json                   │
│  2. 策略过滤 + 去重 + 合并                                  │
│  3. getMcpToolsCommandsAndResources() → 立即开始连接         │
│                                                             │
│  Phase 2: 慢速加载（与 Phase 1 并行）                        │
│  ────────────────────────────────────                       │
│  1. fetchClaudeAIMcpConfigsIfEligible()                     │
│     └─ claude.ai 连接器（网络请求）                          │
│  2. 策略过滤 + 去重                                         │
│  3. getMcpToolsCommandsAndResources() → 连接远程服务器       │
└─────────────────────────────────────────────────────────────┘
```

**并发控制**：
- 本地服务器（stdio/sdk）：默认并发 **3**（`MCP_SERVER_CONNECTION_BATCH_SIZE`）
- 远程服务器：默认并发 **20**（`MCP_REMOTE_SERVER_CONNECTION_BATCH_SIZE`）
- 使用 `pMap` 实现滑动窗口并发

### 4.3 自动重连机制

**源码**: `src/services/mcp/useManageMCPConnections.ts` 第 356-464 行

```typescript
const MAX_RECONNECT_ATTEMPTS = 5
const INITIAL_BACKOFF_MS = 1000
const MAX_BACKOFF_MS = 30000

// 仅对远程传输自动重连（跳过 stdio 和 sdk）
if (configType !== 'stdio' && configType !== 'sdk') {
  const reconnectWithBackoff = async () => {
    for (let attempt = 1; attempt <= MAX_RECONNECT_ATTEMPTS; attempt++) {
      updateServer({ ...client, type: 'pending', reconnectAttempt: attempt })
      const result = await reconnectMcpServerImpl(client.name, client.config)
      if (result.client.type === 'connected') { return }
      const backoffMs = Math.min(
        INITIAL_BACKOFF_MS * Math.pow(2, attempt - 1),
        MAX_BACKOFF_MS
      )
      await new Promise(resolve => setTimeout(resolve, backoffMs))
    }
  }
}
```

**指数退避**：1s → 2s → 4s → 8s → 16s → 30s（上限）

**连接丢失检测增强**（`client.ts` 第 1217-1371 行）：
- 检测终端错误：`ECONNRESET`, `ETIMEDOUT`, `EPIPE`, `EHOSTUNREACH`, `ECONNREFUSED`
- 连续 3 次终端错误后主动关闭传输
- HTTP Session 过期检测（404 + JSON-RPC -32001）

### 4.4 缓存机制

```typescript
// 连接缓存（memoize）— key: "name-configJSON"
connectToServer = memoize(async (name, serverRef) => { ... }, getServerCacheKey)

// 工具/资源/命令缓存（LRU, 最大 20 个服务器）
const MCP_FETCH_CACHE_SIZE = 20
fetchToolsForClient = memoizeWithLRU(async (client) => { ... }, client => client.name, 20)
fetchResourcesForClient = memoizeWithLRU(...)
fetchCommandsForClient = memoizeWithLRU(...)
```

连接关闭时自动清除所有缓存，确保下次操作使用新连接。

### 4.5 Auth 缓存

**源码**: `src/services/mcp/client.ts` 第 257-316 行

```typescript
const MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000 // 15 分钟
// 缓存文件: ~/.claude/mcp-needs-auth-cache.json
// 避免每 15 分钟重复探测已知需要认证的服务器
```

---

## 5. 工具桥接（Tool Bridging）

### 5.1 工具名规范

**源码**: `src/services/mcp/mcpStringUtils.ts` 第 39-52 行

```typescript
// 格式: mcp__<serverName>__<toolName>
export function getMcpPrefix(serverName: string): string {
  return `mcp__${normalizeNameForMCP(serverName)}__`
}

export function buildMcpToolName(serverName: string, toolName: string): string {
  return `${getMcpPrefix(serverName)}${normalizeNameForMCP(toolName)}`
}
```

**名称规范化**（`normalization.ts` 第 17-23 行）：
```typescript
export function normalizeNameForMCP(name: string): string {
  let normalized = name.replace(/[^a-zA-Z0-9_-]/g, '_')
  if (name.startsWith('claude.ai ')) {
    normalized = normalized.replace(/_+/g, '_').replace(/^_|_$/g, '')
  }
  return normalized
}
```

示例：`mcp__github__create_issue`、`mcp__slack__send_message`

### 5.2 MCPTool 基础定义

**源码**: `src/tools/MCPTool/MCPTool.ts` 第 27-77 行

```typescript
export const MCPTool = buildTool({
  isMcp: true,
  isOpenWorld() { return false },
  name: 'mcp',                    // 占位名称，运行时被覆盖
  maxResultSizeChars: 100_000,
  async description() { return DESCRIPTION },
  async prompt() { return PROMPT },
  get inputSchema(): InputSchema { return inputSchema() },
  get outputSchema(): OutputSchema { return outputSchema() },
  async call() { return { data: '' } },  // 占位实现，运行时被覆盖
  async checkPermissions(): Promise<PermissionResult> {
    return {
      behavior: 'passthrough',
      message: 'MCPTool requires permission.',
    }
  },
  renderToolUseMessage,
  userFacingName: () => 'mcp',
  renderToolUseProgressMessage,
  renderToolResultMessage,
})
```

`MCPTool` 是一个**模板/骨架对象**，其 `name`、`description`、`call` 等方法在运行时被 `fetchToolsForClient` 动态覆盖。

### 5.3 工具发现与注册

**源码**: `src/services/mcp/client.ts` 第 1743-1998 行

```typescript
export const fetchToolsForClient = memoizeWithLRU(
  async (client: MCPServerConnection): Promise<Tool[]> => {
    if (client.type !== 'connected') return []
    if (!client.capabilities?.tools) return []

    // 1. 向 MCP 服务器发送 tools/list 请求
    const result = (await client.client.request(
      { method: 'tools/list' },
      ListToolsResultSchema,
    )) as ListToolsResult

    // 2. 对工具数据进行 Unicode 消毒
    const toolsToProcess = recursivelySanitizeUnicode(result.tools)

    // 3. 将每个 MCP 工具转换为 Claude Code 的 Tool 格式
    return toolsToProcess.map((tool): Tool => {
      const fullyQualifiedName = buildMcpToolName(client.name, tool.name)
      return {
        ...MCPTool,                              // 继承骨架属性
        name: skipPrefix ? tool.name : fullyQualifiedName,
        mcpInfo: { serverName: client.name, toolName: tool.name },
        isMcp: true,
        searchHint: tool._meta?.['anthropic/searchHint'],
        alwaysLoad: tool._meta?.['anthropic/alwaysLoad'] === true,
        async description() { return tool.description ?? '' },
        inputJSONSchema: tool.inputSchema as Tool['inputJSONSchema'],
        isConcurrencySafe() { return tool.annotations?.readOnlyHint ?? false },
        isReadOnly() { return tool.annotations?.readOnlyHint ?? false },
        isDestructive() { return tool.annotations?.destructiveHint ?? false },
        isOpenWorld() { return tool.annotations?.openWorldHint ?? false },
        async call(args, context, _canUseTool, parentMessage, onProgress) {
          // 实际调用逻辑（见 5.4）
        },
        userFacingName() {
          const displayName = tool.annotations?.title || tool.name
          return `${client.name} - ${displayName} (MCP)`
        },
      }
    }).filter(isIncludedMcpTool)
  },
  (client) => client.name,
  MCP_FETCH_CACHE_SIZE,  // LRU 缓存大小 20
)
```

### 5.4 MCP → Claude Code 属性映射

| MCP 属性 | Claude Code Tool 属性 | 说明 |
|----------|----------------------|------|
| `tool.description` | `description()` / `prompt()` | 工具描述（prompt 截断到 2048 字符） |
| `tool.inputSchema` | `inputJSONSchema` | Zod Schema |
| `tool.annotations.readOnlyHint` | `isReadOnly()` / `isConcurrencySafe()` | 只读工具可并发执行 |
| `tool.annotations.destructiveHint` | `isDestructive()` | 破坏性操作标记 |
| `tool.annotations.openWorldHint` | `isOpenWorld()` | 开放世界操作标记 |
| `tool._meta['anthropic/searchHint']` | `searchHint` | 搜索提示 |
| `tool._meta['anthropic/alwaysLoad']` | `alwaysLoad` | 始终加载（不延迟） |
| `tool.annotations.title` | `userFacingName()` | 用户可见名称 |

### 5.5 工具执行流程

```
Claude 模型发出 tool_use: { name: "mcp__github__create_issue", input: {...} }
        │
        v
Tool.call(args, context, parentMessage, onProgress)
        │
        ├─ 发出 started 进度事件
        │
        v
ensureConnectedClient(client)  // 确保连接有效（必要时重连）
        │
        v
callMCPToolWithUrlElicitationRetry()  // 处理 URL Elicitation 重试（最多 3 次）
        │
        v
callMCPTool()  // 底层 MCP 调用
        │
        ├─ 设置 30 秒间隔的进度日志
        ├─ 超时保护（默认 ~27.8 小时，可通过 MCP_TOOL_TIMEOUT 配置）
        │
        v
client.callTool({name, arguments, _meta}, CallToolResultSchema, {signal, timeout, onprogress})
        │
        v
Transport.send(JSONRPCMessage) → MCP Server 处理 → Transport.onmessage()
        │
        v
processMCPResult(result, tool, name)
        │
        ├─ 内容验证和截断（默认 25000 token 上限）
        ├─ 二进制内容持久化（PDF/DOCX/音频 → 磁盘文件）
        ├─ 图片压缩
        │
        v
返回 { data: content, mcpMeta: {...} }
        │
        ├─ 发出 completed/failed 进度事件
        │
        v
Claude Code 包装为 tool_result 发送给模型
```

### 5.6 callMCPTool 核心实现

**源码**: `src/services/mcp/client.ts` 第 3029-3245 行

```typescript
async function callMCPTool({ client: { client, name, config }, tool, args, meta, signal, onProgress }) {
  // 设置 30 秒间隔的进度日志
  progressInterval = setInterval(..., 30000, toolStartTime, name, tool)

  // 超时保护
  const timeoutMs = getMcpToolTimeoutMs()
  const timeoutPromise = new Promise<never>((_, reject) => {
    timeoutId = setTimeout(..., timeoutMs, ...)
  })

  // 核心: 调用 MCP SDK 的 callTool
  const result = await Promise.race([
    client.callTool(
      { name: tool, arguments: args, _meta: meta },
      CallToolResultSchema,
      {
        signal,
        timeout: timeoutMs,
        onprogress: onProgress ? sdkProgress => {
          onProgress({
            type: 'mcp_progress',
            status: 'progress',
            serverName: name,
            toolName: tool,
            progress: sdkProgress.progress,
            total: sdkProgress.total,
            progressMessage: sdkProgress.message,
          })
        } : undefined,
      },
    ),
    timeoutPromise,
  ])

  // 处理 isError 结果
  if ('isError' in result && result.isError) {
    throw new McpToolCallError(...)
  }

  // 处理结果内容（图片/音频/文本/资源）
  const content = await processMCPResult(result, tool, name)
  return { content, _meta: result._meta, structuredContent: result.structuredContent }
}
```

### 5.7 URL Elicitation 重试

**源码**: `src/services/mcp/client.ts` 第 2813-3027 行

当 MCP 工具返回 `-32042`（UrlElicitationRequired）错误时：

```
工具返回 -32042 错误
        │
        v
解析错误中的 elicitations 数组
        │
        v
运行 elicitation hooks（程序化处理）
        │
        ├─ hook 处理了 → 使用 hook 结果
        │
        └─ hook 未处理 → 展示给用户
             │
             ├─ 用户接受 → 重试工具调用（最多 3 次）
             └─ 用户拒绝 → 返回错误
```

### 5.8 会话过期重试

```typescript
const MAX_SESSION_RETRIES = 1
for (let attempt = 0; ; attempt++) {
  try {
    const connectedClient = await ensureConnectedClient(client)
    const mcpResult = await callMCPToolWithUrlElicitationRetry({...})
    return { data: mcpResult.content, ... }
  } catch (error) {
    if (error instanceof McpSessionExpiredError && attempt < MAX_SESSION_RETRIES) {
      continue  // 会话过期，重试一次
    }
    throw error
  }
}
```

---

## 6. 资源与提示（Resources & Prompts）

### 6.1 Resources

**源码**: `src/services/mcp/client.ts` 第 2000-2031 行

```typescript
export const fetchResourcesForClient = memoizeWithLRU(
  async (client: MCPServerConnection): Promise<ServerResource[]> => {
    if (!client.capabilities?.resources) return []
    const result = await client.client.request(
      { method: 'resources/list' },
      ListResourcesResultSchema,
    )
    return result.resources.map(resource => ({
      ...resource,
      server: client.name,  // 附加服务器名
    }))
  },
  (client) => client.name,
  MCP_FETCH_CACHE_SIZE,
)
```

当服务器声明 `resources` 能力时，Claude Code 自动添加：
- `ListMcpResourcesTool` — 列出服务器资源
- `ReadMcpResourceTool` — 读取指定资源内容

### 6.2 Prompts（作为 Commands）

**源码**: `src/services/mcp/client.ts` 第 2033-2107 行

```typescript
export const fetchCommandsForClient = memoizeWithLRU(
  async (client: MCPServerConnection): Promise<Command[]> => {
    if (!client.capabilities?.prompts) return []
    const result = await client.client.request(
      { method: 'prompts/list' },
      ListPromptsResultSchema,
    )
    return promptsToProcess.map(prompt => ({
      type: 'prompt',
      name: 'mcp__' + normalizeNameForMCP(client.name) + '__' + prompt.name,
      description: prompt.description ?? '',
      isMcp: true,
      argNames: Object.values(prompt.arguments ?? {}).map(k => k.name),
      async getPromptForCommand(args: string) {
        const connectedClient = await ensureConnectedClient(client)
        const result = await connectedClient.client.getPrompt({
          name: prompt.name,
          arguments: zipObject(argNames, argsArray),
        })
        return await Promise.all(
          result.messages.map(msg => transformResultContent(msg.content, connectedClient.name)),
        )
      },
    }))
  },
)
```

MCP Prompts 被转换为 Claude Code 的 `Command` 类型，通过 `/mcp__server__prompt` 格式的斜杠命令调用。

### 6.3 动态刷新

服务器可通过通知主动刷新已注册的能力：

| 通知 | 触发动作 |
|------|---------|
| `notifications/tools/list_changed` | 清除工具缓存 → 重新获取工具 |
| `notifications/prompts/list_changed` | 清除命令缓存 → 重新获取提示和 Skills |
| `notifications/resources/list_changed` | 清除资源缓存 → 重新获取资源和 Skills |

---

## 7. 权限集成

### 7.1 四层权限模型

```
┌─────────────────────────────────────────────────────────────┐
│  第一层: 工具级 checkPermissions()                           │
│  ─────────────────────────────────────────────────────────  │
│  MCPTool.checkPermissions() → behavior: 'passthrough'       │
│  委托给上层权限系统，附带建议规则                             │
├─────────────────────────────────────────────────────────────┤
│  第二层: 规则匹配 (permissions.ts)                           │
│  ─────────────────────────────────────────────────────────  │
│  支持三种粒度:                                               │
│  • 服务器级: mcp__slack → 匹配 slack 所有工具               │
│  • 通配符级: mcp__slack__* → 同上                           │
│  • 工具级: mcp__slack__send_message → 精确匹配              │
├─────────────────────────────────────────────────────────────┤
│  第三层: 企业策略 (config.ts)                                │
│  ─────────────────────────────────────────────────────────  │
│  • deniedMcpServers: 黑名单（优先级最高）                    │
│  • allowedMcpServers: 白名单（空列表 = 拒绝所有）            │
│  • allowManagedMcpServersOnly: 仅允许企业管理的服务器        │
├─────────────────────────────────────────────────────────────┤
│  第四层: 项目服务器审批                                       │
│  ─────────────────────────────────────────────────────────  │
│  .mcp.json 中的服务器需要用户确认:                           │
│  • approved: 用户已批准                                      │
│  • rejected: 用户已拒绝                                      │
│  • pending: 等待用户确认                                     │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 工具级权限

**源码**: `src/services/mcp/client.ts` 第 1814-1832 行

```typescript
async checkPermissions() {
  return {
    behavior: 'passthrough' as const,
    message: 'MCPTool requires permission.',
    suggestions: [{
      type: 'addRules',
      rules: [{ toolName: fullyQualifiedName, ruleContent: undefined }],
      behavior: 'allow',
      destination: 'localSettings',
    }],
  }
}
```

MCP 工具总是返回 `passthrough`，意味着权限决策完全委托给 Claude Code 的通用权限系统。

### 7.3 规则匹配

**源码**: `src/utils/permissions/permissions.ts` 第 258-268 行

```typescript
// MCP server-level permission:
// 规则 "mcp__server1" 匹配工具 "mcp__server1__tool1"
// 也支持通配符: 规则 "mcp__server1__*" 匹配 server1 的所有工具
const ruleInfo = mcpInfoFromString(rule.ruleValue.toolName)
const toolInfo = mcpInfoFromString(nameForRuleMatch)

return (
  ruleInfo !== null &&
  toolInfo !== null &&
  (ruleInfo.toolName === undefined || ruleInfo.toolName === '*') &&
  ruleInfo.serverName === toolInfo.serverName
)
```

### 7.4 企业策略过滤

**源码**: `src/services/mcp/config.ts` 第 364-508 行

```typescript
function isMcpServerAllowedByPolicy(serverName, config): boolean {
  if (isMcpServerDenied(serverName, config)) return false  // Denylist 优先
  if (!settings.allowedMcpServers) return true  // 无 allowlist = 全允许
  if (settings.allowedMcpServers.length === 0) return false  // 空 = 全拒绝
  // 检查名称/命令/URL 匹配...
}
```

### 7.5 项目服务器审批

**源码**: `src/services/mcp/utils.ts` 第 351-406 行

```typescript
export function getProjectMcpServerStatus(name): 'approved' | 'rejected' | 'pending' {
  if (disabledMcpjsonServers.has(name)) return 'rejected'
  if (enabledMcpjsonServers.has(name) || enableAllProjectMcpServers) return 'approved'
  if (bypassPermissions) return 'approved'
  if (!isInteractive) return 'approved'
  return 'pending'  // 需要用户确认
}
```

---

## 8. 配置系统

### 8.1 配置文件层级

**源码**: `src/services/mcp/config.ts` 第 888-1026 行

```
优先级（低 → 高）:

  enterprise/  managed-mcp.json        (企业级，排他控制)
       │
  plugin/     插件 MCP 服务器           (插件提供)
       │
  user/       ~/.claude.json [mcpServers]  (用户全局)
       │
  project/    .mcp.json                 (项目级，从根目录到 CWD 向上查找)
       │
  local/      .claude/settings.local.json [mcpServers]  (项目本地，不提交)
       │
  dynamic/    --mcp-config 命令行参数    (运行时)
       │
  claudeai/   claude.ai 连接器           (远程)
```

**合并优先级**：`plugin < user < project < local`

### 8.2 .mcp.json 格式

```json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path"],
      "env": { "API_KEY": "${API_KEY:-default}" }
    },
    "remote-api": {
      "type": "http",
      "url": "https://example.com/mcp",
      "headers": { "Authorization": "Bearer ${TOKEN}" },
      "headersHelper": "/path/to/script.sh",
      "oauth": {
        "clientId": "...",
        "callbackPort": 8080,
        "authServerMetadataUrl": "https://..."
      }
    }
  }
}
```

### 8.3 环境变量展开

**源码**: `src/services/mcp/envExpansion.ts`

支持 `${VAR}` 和 `${VAR:-default}` 语法：

```typescript
export function expandEnvVarsInString(value: string): { expanded: string; missingVars: string[] } {
  return value.replace(/\$\{([^}]+)\}/g, (match, varContent) => {
    const [varName, defaultValue] = varContent.split(':-', 2)
    return process.env[varName] ?? defaultValue ?? match
  })
}
```

### 8.4 去重机制

**源码**: `src/services/mcp/config.ts` 第 202-310 行

```typescript
// 基于签名的去重：stdio 比较命令数组，远程比较 URL
export function getMcpServerSignature(config: McpServerConfig): string | null {
  const cmd = getServerCommandArray(config)
  if (cmd) return `stdio:${jsonStringify(cmd)}`
  const url = getServerUrl(config)
  if (url) return `url:${unwrapCcrProxyUrl(url)}`
  return null
}
```

**去重优先级**：手动配置 > 插件配置 > claude.ai 连接器

### 8.5 动态 Headers

**源码**: `src/services/mcp/headersHelper.ts`

```typescript
export async function getMcpServerHeaders(serverName, config): Promise<Record<string, string>> {
  const staticHeaders = config.headers || {}
  const dynamicHeaders = await getMcpHeadersFromHelper(serverName, config) || {}
  return { ...staticHeaders, ...dynamicHeaders }  // 动态覆盖静态
}
```

`headersHelper` 脚本接收 `CLAUDE_CODE_MCP_SERVER_NAME` 和 `CLAUDE_CODE_MCP_SERVER_URL` 环境变量，输出 JSON headers。项目/本地配置需要先通过工作区信任检查。

---

## 9. Elicitation（用户交互）

### 9.1 核心概念

Claude Code 实现了 MCP 的 **Elicitation** 协议（而非 Sampling），允许 MCP 服务器请求用户交互。

**源码**: `src/services/mcp/elicitationHandler.ts`

```typescript
client.setRequestHandler(ElicitRequestSchema, async (request, extra) => {
  // 1. 先运行 hooks（可编程响应）
  const hookResponse = await runElicitationHooks(serverName, request.params, extra.signal)
  if (hookResponse) return hookResponse

  // 2. 排入 AppState.elicitation.queue 等待 UI 响应
  const response = new Promise<ElicitResult>(resolve => {
    setAppState(prev => ({
      ...prev,
      elicitation: { queue: [...prev.elicitation.queue, { respond: resolve, ... }] },
    }))
  })

  // 3. 运行结果 hooks
  return await runElicitationResultHooks(serverName, await response, ...)
})
```

### 9.2 两种 Elicitation 模式

| 模式 | 说明 | 示例 |
|------|------|------|
| **Form 模式** | 服务器请求用户填写表单 | OAuth 授权表单 |
| **URL 模式** | 服务器请求用户打开 URL | 第三方登录页面 |

### 9.3 URL Elicitation 重试流程

当工具返回错误码 `-32042`（UrlElicitationRequired）时：

```
工具返回 -32042 错误
        │
        v
解析 elicitations 数组
        │
        v
运行 elicitation hooks
        │
        ├─ hook 处理 → 使用 hook 结果重试
        │
        └─ hook 未处理 → 通过 handleElicitation 展示给用户
             │
             ├─ 用户接受 → 重试工具调用（最多 3 次）
             └─ 用户拒绝 → 返回错误
```

### 9.4 Sampling 状态

Claude Code **不实现 MCP Sampling**。MCP Client 的 capabilities 声明中只有 `roots` 和 `elicitation`：

```typescript
const client = new Client(
  { name: 'claude-code', ... },
  {
    capabilities: {
      roots: {},        // 支持 ListRoots
      elicitation: {},  // 支持 Elicitation
      // 注意: 没有 sampling!
    },
  },
)
```

Elicitation 在功能上部分替代了 Sampling，允许服务器通过结构化方式请求用户输入。

---

## 10. 通知系统

### 10.1 Progress Notification（进度通知）

MCP 工具执行支持两种进度通知机制：

**SDK 层进度**（`onprogress` 回调）：
```typescript
client.callTool({ name: tool, arguments: args, _meta: meta }, CallToolResultSchema, {
  signal,
  timeout: timeoutMs,
  onprogress: onProgress ? sdkProgress => {
    onProgress({
      type: 'mcp_progress',
      status: 'progress',
      serverName: name,
      toolName: tool,
      progress: sdkProgress.progress,
      total: sdkProgress.total,
      progressMessage: sdkProgress.message,
    })
  } : undefined,
})
```

**应用层进度事件**：
- `started` — 工具开始执行
- `progress` — SDK 上报的中间进度
- `completed` — 工具成功完成（含耗时）
- `failed` — 工具执行失败（含耗时）

### 10.2 List Changed 通知

**源码**: `src/services/mcp/useManageMCPConnections.ts` 第 618-751 行

```typescript
// tools/list_changed
client.client.setNotificationHandler(ToolListChangedNotificationSchema, async () => {
  fetchToolsForClient.cache.delete(client.name)
  const newTools = await fetchToolsForClient(client)
  updateServer({ ...client, tools: newTools })
})

// prompts/list_changed
client.client.setNotificationHandler(PromptListChangedNotificationSchema, async () => {
  fetchCommandsForClient.cache.delete(client.name)
  const [mcpPrompts, mcpSkills] = await Promise.all([
    fetchCommandsForClient(client),
    feature('MCP_SKILLS') ? fetchMcpSkillsForClient!(client) : Promise.resolve([]),
  ])
  updateServer({ ...client, commands: [...mcpPrompts, ...mcpSkills] })
  clearSkillIndexCache?.()
})

// resources/list_changed
client.client.setNotificationHandler(ResourceListChangedNotificationSchema, async () => {
  fetchResourcesForClient.cache.delete(client.name)
  if (feature('MCP_SKILLS')) {
    fetchMcpSkillsForClient!.cache.delete(client.name)
  }
})
```

### 10.3 Channel 通知

**源码**: `src/services/mcp/channelNotification.ts`

允许 MCP 服务器（如 Slack、Discord）向对话推送消息：

```typescript
// useManageMCPConnections.ts 第 504-531 行
case 'register':
  client.client.setNotificationHandler(
    ChannelMessageNotificationSchema(),
    async notification => {
      const { content, meta } = notification.params
      enqueue({
        mode: 'prompt',
        value: wrapChannelMessage(client.name, content, meta),
        priority: 'next',
        isMeta: true,
        origin: { kind: 'channel', server: client.name },
        skipSlashCommands: true,
      })
    },
  )
```

**Channel 安全检查**（6 层）：
1. **能力检查**：服务器必须声明 `experimental['claude/channel']`
2. **运行时开关**：`isChannelsEnabled()`
3. **认证检查**：仅限 OAuth 用户
4. **组织策略**：Teams/Enterprise 必须显式启用
5. **会话白名单**：服务器必须在 `--channels` 列表中
6. **市场验证**：插件来源必须匹配

### 10.4 Channel 权限中继

**源码**: `src/services/mcp/channelPermissions.ts` 第 62-95 行

```typescript
export const CHANNEL_PERMISSION_METHOD = 'notifications/claude/channel/permission'
// 服务器解析用户回复后发送 {request_id, behavior: 'allow'|'deny'}

// 生成 5 字母短 ID（排除 'l'，避免与 1/I 混淆）
export function shortRequestId(toolUseID: string): string {
  // 25^5 ≈ 9.8M 空间
}

// 回复格式: /^\s*(y|yes|n|no)\s+([a-km-z]{5})\s*$/i
export const PERMISSION_REPLY_RE = /^\s*(y|yes|n|no)\s+([a-km-z]{5})\s*$/i
```

### 10.5 stderr 捕获

stdio 传输的服务器会捕获 stderr 输出（上限 64MB）：

```typescript
if (serverRef.type === 'stdio' || !serverRef.type) {
  const stdioTransport = transport as StdioClientTransport
  if (stdioTransport.stderr) {
    stderrHandler = (data: Buffer) => {
      if (stderrOutput.length < 64 * 1024 * 1024) {
        stderrOutput += data.toString()
      }
    }
    stdioTransport.stderr.on('data', stderrHandler)
  }
}
```

---

## 11. MCP Skills 与 Rich Output

### 11.1 MCP Skills

**源码**: `src/services/mcp/client.ts` 第 117-121 行

```typescript
const fetchMcpSkillsForClient = feature('MCP_SKILLS')
  ? (require('../../skills/mcpSkills.js') as typeof import('../../skills/mcpSkills.js')).fetchMcpSkillsForClient
  : null
```

使用 `feature('MCP_SKILLS')` 编译时消除，未启用时完全不加载。

**Skills 发现流程**：
```
服务器连接成功
        │
        v
服务器声明 resources 能力？
        │
        ├─ 否 → 跳过 Skills
        │
        └─ 是 → fetchMcpSkillsForClient()
                  │
                  v
             从 skill:// 资源发现 Skills
                  │
                  v
             转换为 Command 对象
                  │
                  v
             合并到 commands 列表
```

**Skill Builder 注册**（`src/skills/mcpSkillBuilders.ts`）：
```typescript
export type MCPSkillBuilders = {
  createSkillCommand: typeof createSkillCommand
  parseSkillFrontmatterFields: typeof parseSkillFrontmatterFields
}

let builders: MCPSkillBuilders | null = null
export function registerMCPSkillBuilders(b: MCPSkillBuilders): void { builders = b }
export function getMCPSkillBuilders(): MCPSkillBuilders { ... }
```

使用写一次注册模式避免循环依赖。

### 11.2 MCP Rich Output

**源码**: `src/tools/MCPTool/UI.tsx`

`feature('MCP_RICH_OUTPUT')` 控制三个 UI 渲染行为：

1. **输入截断**：非 verbose 模式下，超过 `MAX_INPUT_VALUE_CHARS` 的输入被截断
2. **数组内容渲染**：使用 `MCPTextOutput` 替代标准 `OutputLine`
3. **字符串内容渲染**：同上

**MCPTextOutput 智能渲染**（三层策略）：

```
内容输入
    │
    v
检测 JSON 对象中是否有一个主导文本字段？
    │
    ├─ 是 → 解包后交给 OutputLine 处理
    │
    └─ 否 → 是小型扁平对象？
              │
              ├─ 是 → 渲染为对齐的 key: value 列表
              │
              └─ 否 → 交给标准 OutputLine (pretty-print + 截断)
```

还包含 **Slack 消息紧凑渲染**（`trySlackSendCompact`），检测 `message_link` 字段并显示为可点击链接。

---

## 12. 日志与错误处理

### 12.1 日志系统

**源码**: `src/utils/log.ts` 第 300-326 行

```typescript
export function logMCPError(serverName: string, error: unknown): void {
  if (errorLogSink === null) {
    errorQueue.push({ type: 'mcpError', serverName, error })
    return
  }
  errorLogSink.logMCPError(serverName, error)
}

export function logMCPDebug(serverName: string, message: string): void {
  if (errorLogSink === null) {
    errorQueue.push({ type: 'mcpDebug', serverName, message })
    return
  }
  errorLogSink.logMCPDebug(serverName, message)
}
```

- `logMCPError`：记录错误，始终输出
- `logMCPDebug`：仅 `--debug` 模式输出
- 支持日志 sink 延迟挂载（队列缓冲）

### 12.2 自定义错误类型

```typescript
class McpAuthError extends Error          // 认证失败（401）
class McpSessionExpiredError extends Error  // Session 过期（404 + -32001）
class McpToolCallError extends Error       // 工具返回 isError:true
```

### 12.3 输出验证和截断

**源码**: `src/utils/mcpValidation.ts`

```typescript
const DEFAULT_MAX_MCP_OUTPUT_TOKENS = 25000
// 可通过 MAX_MCP_OUTPUT_TOKENS 环境变量覆盖

export async function truncateMcpContentIfNeeded(content: MCPToolResult): Promise<MCPToolResult> {
  if (!(await mcpContentNeedsTruncation(content))) return content
  return await truncateMcpContent(content)
}
```

**截断策略**：
1. 先用启发式估算（`roughTokenCountEstimation`）快速判断
2. 超过 50% 阈值时调用 API 精确计算 token 数
3. 超过限制时截断并附加说明文本

### 12.4 二进制内容处理

**源码**: `src/utils/mcpOutputStorage.ts`

```typescript
export async function persistBinaryContent(bytes: Buffer, mimeType: string, persistId: string) {
  const ext = extensionForMimeType(mimeType)
  const filepath = join(getToolResultsDir(), `${persistId}.${ext}`)
  await writeFile(filepath, bytes)
  return { filepath, size: bytes.length, ext }
}
```

二进制内容（PDF、DOCX、音频等）自动保存到磁盘，返回文件路径给模型。

---

## 13. MCP Server 模式

### 13.1 Claude Code 作为 MCP Server

**源码**: `src/entrypoints/mcp.ts`

Claude Code 也可以作为 MCP Server 运行，通过 `claude mcp` 命令启动：

```typescript
export async function startMCPServer(cwd, debug, verbose) {
  const server = new Server(
    { name: 'claude/tengu', version: MACRO.VERSION },
    { capabilities: { tools: {} } },
  )

  // 暴露所有 Claude Code 工具给 MCP 客户端
  server.setRequestHandler(ListToolsRequestSchema, async () => {
    const tools = getTools(toolPermissionContext)
    return {
      tools: await Promise.all(tools.map(async tool => ({
        ...tool,
        description: await tool.prompt({...}),
        inputSchema: zodToJsonSchema(tool.inputSchema),
      })))
    }
  })

  server.setRequestHandler(CallToolRequestSchema, async ({ params }) => {
    // 调用对应的 Claude Code 工具
  })

  const transport = new StdioServerTransport()
  await server.connect(transport)
}
```

### 13.2 双向角色

```
┌─────────────────────────────────────────────────────────────┐
│  Claude Code 作为 MCP Client（默认模式）                     │
│  ─────────────────────────────────────────────────────────  │
│  • 连接外部 MCP 服务器                                       │
│  • 发现和使用外部工具                                        │
│  • 管理 MCP 服务器生命周期                                    │
│                                                             │
│  Claude Code 作为 MCP Server（claude mcp 模式）              │
│  ─────────────────────────────────────────────────────────  │
│  • 暴露自身工具给外部客户端                                   │
│  • 允许其他应用调用 Claude Code 的能力                        │
│  • 通过 stdio 传输通信                                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 14. 完整数据流

### 14.1 工具调用完整数据流

```
1. 模型生成 tool_use: { name: "mcp__github__create_issue", input: {...} }
2. Claude Code 匹配到 MCPTool.call()
3. ensureConnectedClient() — 确保连接有效（必要时重连）
4. callMCPToolWithUrlElicitationRetry() — 处理 elicitation
5. callMCPTool() — 实际调用
   5a. client.callTool({ name: "create_issue", arguments: {...} })
   5b. Transport.send(JSONRPCMessage) — 通过传输层发送
   5c. MCP Server 处理并返回结果
   5d. Transport.onmessage() — 接收响应
6. processMCPResult() — 处理结果
   6a. 内容验证和截断（默认 25000 token）
   6b. 二进制内容持久化
   6c. 图片压缩
7. 返回 { data: content, mcpMeta: {...} }
8. Claude Code 将结果包装为 tool_result 发送给模型
```

### 14.2 配置加载完整数据流

```
1. getClaudeCodeMcpConfigs()
   1a. getMcpConfigsByScope('enterprise') → managed-mcp.json
   1b. loadAllPluginsCacheOnly() → 插件 MCP 服务器
   1c. getMcpConfigsByScope('user') → ~/.claude.json
   1d. getMcpConfigsByScope('project') → .mcp.json (从根到 CWD)
   1e. getMcpConfigsByScope('local') → .claude/settings.local.json
   1f. 策略过滤 (allowedMcpServers / deniedMcpServers)
   1g. 去重 (手动 > 插件)
   1h. 合并 (plugin < user < project < local)

2. fetchClaudeAIMcpConfigsIfEligible()
   2a. claude.ai 连接器获取
   2b. 策略过滤
   2c. 去重 (手动 > claude.ai)

3. getMcpToolsCommandsAndResources()
   3a. 分离本地/远程服务器
   3b. 并发连接 (pMap)
   3c. 每个服务器: connectToServer → fetchTools → fetchCommands → fetchResources
   3d. 更新 AppState
```

### 14.3 AgentTool 中的 MCP 集成

**源码**: `src/tools/AgentTool/runAgent.ts` 第 95-218 行

```
Agent 定义中声明 mcpServers
        │
        v
initializeAgentMcpServers()
        │
        ├─ Plugin-only 模式检查
        │   └─ 非 admin-trusted 的用户 Agent 跳过 MCP
        │
        v
遍历 mcpServers 列表
        │
        ├─ 字符串引用 → 在现有配置中查找（共享连接）
        │
        └─ 内联定义 → 创建新连接（scope='dynamic'）
             │
             v
        connectToServer() → fetchToolsForClient()
        │
        v
合并到父级 MCP clients（叠加，不替换）
        │
        v
Agent 结束时 cleanup（只清理新创建的连接）
```

**requiredMcpServers 过滤**（`AgentTool.tsx` 第 369-408 行）：
- 检查必需的 MCP 服务器是否有工具可用
- 如果有 pending 的必需服务器，等待连接完成
- 如果连接失败，抛出错误提示用户配置 MCP

---

## 15. 总结

### 15.1 MCP 协议机制全景

```
┌─────────────────────────────────────────────────────────────────┐
│                    Claude Code MCP 实现                          │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │  8 种传输    │  │  5 种状态    │  │  4 层权限            │   │
│  │  stdio/sse/  │  │  pending →   │  │  passthrough →       │   │
│  │  http/ws/    │  │  connected → │  │  规则匹配 →          │   │
│  │  sdk/inproc/ │  │  disabled    │  │  企业策略 →          │   │
│  │  proxy       │  │              │  │  项目审批            │   │
│  └─────────────┘  └──────────────┘  └─────────────────────┘   │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │  工具桥接    │  │  通知系统    │  │  Feature Gate        │   │
│  │  MCP Tool → │  │  progress/   │  │  MCP_SKILLS          │   │
│  │  CC Tool    │  │  list_changed│  │  MCP_RICH_OUTPUT     │   │
│  │  属性映射    │  │  channel     │  │  编译时消除          │   │
│  └─────────────┘  └──────────────┘  └─────────────────────┘   │
│                                                                 │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │  配置系统    │  │  Elicitation │  │  双向角色            │   │
│  │  6 层优先级  │  │  Form/URL    │  │  Client（默认）      │   │
│  │  环境变量    │  │  Hook 扩展   │  │  Server（claude mcp）│   │
│  │  去重/合并   │  │  重试机制    │  │                      │   │
│  └─────────────┘  └──────────────┘  └─────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 15.2 关键设计决策

| 决策 | 原因 |
|------|------|
| 8 种传输类型 | 覆盖本地、远程、进程内、IDE、代理等所有场景 |
| passthrough 权限 | MCP 工具权限完全复用 Claude Code 现有权限系统 |
| LRU 缓存（20） | 平衡内存使用和响应速度 |
| 指数退避重连 | 避免雪崩，最多 5 次，上限 30s |
| 不实现 Sampling | Elicitation 已足够，避免复杂度 |
| 双向角色 | Claude Code 既是消费者也是提供者 |
| 编译时消除 | MCP_SKILLS/RICH_OUTPUT 未启用时零开销 |
| Unicode 消毒 | 防止 MCP 服务器注入恶意字符 |

### 15.3 与其他机制的关系

```
MCP 协议 ←→ 工具调用（机制二）
  └─ MCP 工具被桥接为标准 Tool 接口，复用工具调用流程

MCP 协议 ←→ 权限安全（机制三）
  └─ passthrough 委托 + 服务器级/工具级规则 + 企业策略

MCP 协议 ←→ 多智能体（机制四）
  └─ Agent 可声明 mcpServers，叠加到父级连接

MCP 协议 ←→ Feature Gate（机制五）
  └─ MCP_SKILLS、MCP_RICH_OUTPUT 编译时门控

MCP 协议 ←→ Hints 侧信道（机制六）
  └─ Channel 通知可作为 MCP 服务器的消息推送通道
```

---

## 附录：关键源码文件索引

| 文件 | 功能 |
|------|------|
| `src/services/mcp/client.ts` | **核心**：连接管理、工具桥接、资源/提示获取、工具执行 |
| `src/services/mcp/types.ts` | 类型定义、配置 Schema、状态枚举 |
| `src/services/mcp/config.ts` | 配置加载（6 层优先级）、策略过滤、去重合并 |
| `src/services/mcp/useManageMCPConnections.ts` | **核心**：生命周期管理、两阶段加载、自动重连、通知处理 |
| `src/services/mcp/MCPConnectionManager.tsx` | React Context 提供重连/切换能力 |
| `src/services/mcp/InProcessTransport.ts` | 进程内传输（避免 ~325MB 子进程） |
| `src/services/mcp/SdkControlTransport.ts` | SDK 控制传输桥（CLI ↔ SDK） |
| `src/utils/mcpWebSocketTransport.ts` | WebSocket 传输（Bun + Node.js 兼容） |
| `src/services/mcp/auth.ts` | OAuth 认证流程 |
| `src/services/mcp/elicitationHandler.ts` | Elicitation 处理（Form + URL 模式） |
| `src/services/mcp/channelNotification.ts` | Channel 通知（Slack/Discord 推送） |
| `src/services/mcp/channelPermissions.ts` | Channel 权限中继（短 ID + 正则匹配） |
| `src/services/mcp/normalization.ts` | 名称规范化（特殊字符替换） |
| `src/services/mcp/mcpStringUtils.ts` | 工具名解析/构建（`mcp__server__tool`） |
| `src/services/mcp/headersHelper.ts` | 动态 Headers（静态 + 脚本输出） |
| `src/services/mcp/envExpansion.ts` | 环境变量展开（`${VAR:-default}`） |
| `src/tools/MCPTool/MCPTool.ts` | MCPTool 骨架定义 |
| `src/tools/MCPTool/UI.tsx` | MCP 工具 UI 渲染（Rich Output） |
| `src/entrypoints/mcp.ts` | MCP Server 入口（Claude Code 作为 Server） |
| `src/utils/mcpValidation.ts` | 输出截断/验证（25000 token 上限） |
| `src/utils/mcpOutputStorage.ts` | 二进制内容持久化 |
| `src/skills/mcpSkillBuilders.ts` | MCP Skills Builder 注册 |
| `src/tools/AgentTool/runAgent.ts` | AgentTool 中的 MCP 集成 |
| `src/tools/AgentTool/loadAgentsDir.ts` | Agent MCP 服务器声明 |

---

*本文档基于 [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码分析生成，项目来源于 2026-03-31 Anthropic npm 泄露的 Claude Code 源码修复版。*
