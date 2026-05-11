# Agent 核心循环机制深度分析：Claude Code vs Hermes Agent

> 源码级对比分析 — 从架构分层到核心循环的完整解构

---

## 流程元数据

- **processing_status**: processed
- **reviewed_at**: 2026-04-28
- **processed_at**: 2026-04-28
- **processed_into**: wiki/sources/Claude_Code_vs_Hermes_Agent_核心循环对比.md

## 目录

1. [项目概览](#1-项目概览)
2. [Claude Code 完整执行流程](#2-claude-code-完整执行流程)
   - 2.1 [架构分层](#21-架构分层)
   - 2.2 [QueryEngine.submitMessage() 完整流程](#22-queryenginesubmitmessage-完整流程)
   - 2.3 [query() 核心循环](#23-query-核心循环)
   - 2.4 [流式输出](#24-流式输出)
   - 2.5 [中断控制](#25-中断控制)
   - 2.6 [错误处理](#26-错误处理)
   - 2.7 [Token/费用预算](#27-token费用预算)
3. [Hermes Agent 完整执行流程](#3-hermes-agent-完整执行流程)
   - 3.1 [架构分层](#31-架构分层)
   - 3.2 [AIAgent 核心类](#32-aiagent-核心类)
   - 3.3 [run_conversation() 主入口](#33-run_conversation-主入口)
   - 3.4 [_invoke_tool() 工具分发](#34-_invoke_tool-工具分发)
   - 3.5 [并发工具执行](#35-并发工具执行)
   - 3.6 [流式输出](#36-流式输出)
   - 3.7 [中断控制](#37-中断控制)
   - 3.8 [错误分类和重试](#38-错误分类和重试)
   - 3.9 [速率限制追踪](#39-速率限制追踪)
4. [核心对比](#4-核心对比)
5. [关键设计差异](#5-关键设计差异)
6. [附录：关键源码文件索引](#6-附录关键源码文件索引)

---

## 1. 项目概览

### 1.1 基本维度对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 语言 | TypeScript (Bun) | Python 3 |
| 核心文件 | `QueryEngine.ts` (1295行), `query.ts` (1729行) | `run_agent.py` (11988行), `error_classifier.py` (829行), `rate_limit_tracker.py` (246行) |
| 核心类 | `QueryEngine` + `query()` | `AIAgent` |
| API 模式 | Anthropic Messages API (流式) | 多模式: `chat_completions` / `anthropic_messages` / `codex_responses` / `bedrock_converse` |
| 设计模式 | AsyncGenerator 流式管道 | 同步 while 循环 + 线程池 |

### 1.2 代码规模对比

```
Claude Code (核心 2 文件)          Hermes Agent (核心 4 文件)
┌──────────────────────┐          ┌──────────────────────────┐
│ QueryEngine.ts  1295 │          │ run_agent.py        11988│
│ query.ts        1729 │          │ error_classifier.py   829│
│ ──────────────────── │          │ rate_limit_tracker.py 246│
│ 合计            ~3024│          │ + 其他辅助文件            │
│                      │          │ ──────────────────────── │
│                      │          │ 合计              ~13000│
└──────────────────────┘          └──────────────────────────┘
```

### 1.3 设计哲学差异

```
Claude Code                              Hermes Agent
┌──────────────────────────┐            ┌──────────────────────────┐
│ 极简核心 + 模块化扩展     │            │ 巨石类 + 全功能内置       │
│ AsyncGenerator 原生异步   │            │ 同步循环 + ThreadPool    │
│ 单一 API 提供商           │            │ 4 种 API 模式兼容        │
│ 精细的 5 层上下文压缩     │            │ 16 种错误分类 + 7 级管道  │
│ ~3000 行核心代码          │            │ ~13000 行核心代码         │
└──────────────────────────┘            └──────────────────────────┘
```

---

## 2. Claude Code 完整执行流程

### 2.1 架构分层

```
用户输入
  │
  ▼
┌─────────────────────────────────────────────────────────────────┐
│ QueryEngine.submitMessage()                                     │
│   ├─ 初始化配置、解析模型                                        │
│   ├─ fetchSystemPromptParts() — 构建系统提示                     │
│   ├─ processUserInput() — 处理斜杠命令、附件                     │
│   ├─ recordTranscript() — 会话持久化                            │
│   └─ yield buildSystemInitMessage()                             │
├─────────────────────────────────────────────────────────────────┤
│ query() / queryLoop() — 核心循环                                │
│   ├─ 上下文压缩链                                                │
│   │   └─ applyToolResultBudget → snipCompactIfNeeded            │
│   │       → microcompact → contextCollapse → autocompact        │
│   ├─ deps.callModel() — API 调用（支持 Fallback）               │
│   ├─ StreamingToolExecutor — 流式工具执行                       │
│   ├─ runTools() — 工具运行                                      │
│   ├─ handleStopHooks() — 停止钩子                               │
│   └─ yield SDKMessage — 输出结果                                │
└─────────────────────────────────────────────────────────────────┘
  │
  ▼
SDK 调用方（AsyncGenerator 消费）
```

### 2.2 QueryEngine.submitMessage() 完整流程

**文件**: `src/QueryEngine.ts`

```typescript
// 签名
async *submitMessage(
  prompt: string,
  options: SubmitMessageOptions
): AsyncGenerator<SDKMessage>
```

**完整步骤分解**:

```
submitMessage(prompt, options)
  │
  ├─ 步骤 1: 初始化
  │   ├─ 解构配置 (model, tools, abortController, ...)
  │   ├─ 包装 canUseTool 权限检查函数
  │   └─ 解析模型名称 (getAgentModel)
  │
  ├─ 步骤 2: 系统提示构建
  │   ├─ fetchSystemPromptParts() — 收集所有提示词片段
  │   └─ coordinator 上下文注入（如果启用）
  │
  ├─ 步骤 3: 用户输入处理
  │   ├─ processUserInput() — 处理斜杠命令
  │   ├─ 附件解析（图片、文件）
  │   └─ 消息格式化
  │
  ├─ 步骤 4: 会话持久化
  │   └─ recordTranscript() — 写入对话记录
  │
  ├─ 步骤 5: 技能/插件加载
  │   ├─ 加载预配置 Skills
  │   └─ 初始化 MCP 服务器
  │
  ├─ 步骤 6: 系统初始化消息
  │   └─ yield buildSystemInitMessage()
  │
  ├─ 步骤 7: 进入核心循环
  │   └─ for await (const message of query({...}))
  │
  ├─ 步骤 8: 消息分发
  │   └─ 按 message.type 分发处理
  │       ├─ assistant → 转发助手消息
  │       ├─ user → 转发用户消息
  │       ├─ stream_event → 转发流事件
  │       ├─ result → 处理最终结果
  │       ├─ system → 系统消息
  │       └─ tool_use_summary → 工具使用摘要
  │
  ├─ 步骤 9: 预算检查
  │   ├─ USD 预算检查 (maxBudgetUsd)
  │   └─ maxTurns 检查
  │
  └─ 步骤 10: 结果生成
      └─ yield 最终 SDKMessage
```

### 2.3 query() 核心循环

**文件**: `src/query.ts`

```typescript
// 签名
export async function* query(
  params: QueryParams
): AsyncGenerator<StreamEvent | Message, Terminal>
```

**循环状态对象**:

```typescript
type State = {
  messages: Message[]                    // 对话消息列表
  toolUseContext: ToolUseContext         // 工具使用上下文
  autoCompactTracking: AutoCompactTracking  // 自动压缩追踪
  maxOutputTokensRecoveryCount: number   // 最大输出 token 恢复计数
  hasAttemptedReactiveCompact: boolean   // 是否已尝试响应式压缩
  maxOutputTokensOverride: number | null // 最大输出 token 覆盖值
  pendingToolUseSummary: string | null   // 待处理的工具使用摘要
  stopHookActive: boolean                // 停止钩子是否激活
  turnCount: number                      // 当前轮次计数
  transition: Transition | null          // 状态转换标记
}
```

**主循环 while(true) 完整流程**:

```
query() — while(true) 主循环
  │
  ├─ 阶段 1: 上下文压缩链
  │   ├─ applyToolResultBudget()  — 工具结果预算裁剪
  │   ├─ snipCompactIfNeeded()    — 按需片段压缩
  │   ├─ microcompact()           — 微压缩（移除冗余）
  │   ├─ contextCollapse()        — 上下文折叠
  │   └─ autocompact()            — 自动压缩
  │
  ├─ 阶段 2: API 调用
  │   └─ deps.callModel()
  │       ├─ 正常调用 → 返回流式响应
  │       └─ FallbackTriggeredError → 自动切换 fallbackModel
  │
  ├─ 阶段 3: 中止检查
  │   └─ abortController.signal.aborted → 抛出中断
  │
  ├─ 阶段 4: 恢复路径（错误恢复）
  │   ├─ prompt-too-long 错误:
  │   │   ├─ context collapse drain → 清理上下文
  │   │   └─ reactive compact → 响应式压缩后重试
  │   │
  │   └─ max_output_tokens 错误:
  │       ├─ 升级到 64k 输出限制
  │       ├─ 注入恢复消息（提示模型继续）
  │       └─ 最多重试 3 次
  │
  ├─ 阶段 5: 停止钩子
  │   └─ handleStopHooks() — 执行注册的停止回调
  │
  ├─ 阶段 6: Token 预算
  │   └─ checkTokenBudget() — 检查是否超预算
  │
  ├─ 阶段 7: 工具执行
  │   ├─ StreamingToolExecutor — 流式工具执行器
  │   └─ runTools() — 标准工具运行
  │
  ├─ 阶段 8: maxTurns 检查
  │   └─ turnCount >= maxTurns → 终止循环
  │
  └─ 阶段 9: 递归继续
      └─ yield 当前消息 → 继续下一轮循环
```

### 2.4 流式输出

Claude Code 采用 **AsyncGenerator 全链路流式** 架构，从 API 到最终消费者全程无缓冲:

```
┌──────────────────────────────────────────────────────────────────┐
│                    流式输出全链路                                  │
│                                                                  │
│  Anthropic API (SSE)                                             │
│       │                                                          │
│       ▼                                                          │
│  deps.callModel()  ── yields ──▶  StreamEvent                   │
│       │                                                          │
│       ▼                                                          │
│  query()           ── yields ──▶  StreamEvent | Message          │
│       │                                                          │
│       ▼                                                          │
│  QueryEngine       ── yields ──▶  SDKMessage                    │
│       │                                                          │
│       ▼                                                          │
│  SDK 调用方        ── for await ─▶  实时消费                      │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**SDKMessage 类型体系**:

| 类型 | 说明 |
|------|------|
| `assistant` | 助手文本消息 |
| `user` | 用户消息（含工具结果） |
| `stream_event` | 流式事件（文本增量、工具调用开始/结束） |
| `result` | 最终结果（含 usage 统计） |
| `system` | 系统消息（初始化、压缩通知等） |
| `tool_use_summary` | 工具使用摘要 |

### 2.5 中断控制

Claude Code 使用 Web 标准的 **AbortController** 实现中断传播:

```
用户触发中断 (Ctrl+C / UI 取消)
  │
  ▼
AbortController.abort()
  │
  ├─▶ API 流式调用 — 中止 SSE 读取
  ├─▶ 工具执行 — 中止 StreamingToolExecutor
  ├─▶ 停止钩子 — 中止 handleStopHooks()
  └─▶ 子 Agent — 传播到子 Agent 的 AbortController
```

```typescript
// 中止检查点（散布在 query() 循环中）
if (abortController.signal.aborted) {
  throw new AbortError('User aborted');
}
```

### 2.6 错误处理

Claude Code 的错误处理采用**简单分类 + 模型降级**策略:

```
┌──────────────────────────────────────────────────────────────────┐
│                      错误恢复路径                                 │
│                                                                  │
│  FallbackTriggeredError                                         │
│  └─ 触发条件: 主模型不可用                                       │
│  └─ 恢复策略: 自动切换到 fallbackModel                           │
│                                                                  │
│  prompt-too-long 错误                                            │
│  └─ 触发条件: 上下文超出模型窗口                                  │
│  └─ 恢复策略: context collapse drain → reactive compact → 重试  │
│                                                                  │
│  max_output_tokens 错误                                          │
│  └─ 触发条件: 模型输出达到上限                                   │
│  └─ 恢复策略: 升级到 64k → 注入恢复消息（最多 3 次）            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 2.7 Token/费用预算

```
预算控制三层体系:
  │
  ├─ maxBudgetUsd — 美元费用上限
  │   └─ 每次工具调用后检查累计费用
  │
  ├─ taskBudget — 单任务预算
  │   └─ 限制单个任务的资源消耗
  │
  └─ TOKEN_BUDGET — Token 特性开关
      └─ 精细化 token 使用控制
```

---

## 3. Hermes Agent 完整执行流程

### 3.1 架构分层

```
用户输入
  │
  ▼
┌─────────────────────────────────────────────────────────────────┐
│ AIAgent.run_conversation()                                      │
│   ├─ 安全 stdio 初始化、surrogate 清理                          │
│   ├─ _build_system_prompt() — 构建系统提示（带缓存）             │
│   ├─ 预飞行压缩 — 检查 token 阈值                               │
│   ├─ memory_manager.prefetch_all() — 预取记忆                   │
│   └─ 插件钩子: pre_llm_call                                     │
├─────────────────────────────────────────────────────────────────┤
│ while(api_call_count < max_iterations) — 主循环                 │
│   ├─ _drain_pending_steer() — 处理待处理的引导消息               │
│   ├─ 消息准备 — 格式化、截断、注入                               │
│   ├─ _interruptible_streaming_api_call() — API 调用             │
│   │   └─ 支持 4 种 API 模式                                     │
│   ├─ _execute_tool_calls_concurrent() — 并发工具执行            │
│   │   └─ ThreadPoolExecutor (最多 8 worker)                     │
│   └─ 返回: {"final_response", "messages", "api_calls", ...}     │
└─────────────────────────────────────────────────────────────────┘
  │
  ▼
Dict 结果返回
```

### 3.2 AIAgent 核心类

**文件**: `run_agent.py`

```python
class AIAgent:
    def __init__(
        self,
        base_url: str,
        api_key: str,
        provider: str,
        api_mode: str,              # chat_completions / anthropic_messages / codex_responses / bedrock_converse
        model: str,
        max_iterations: int = 90,   # 最大迭代次数
        tool_delay: float = 1.0,    # 工具调用延迟
        stream_delta_callback: Callable = None,   # 流式文本回调
        reasoning_callback: Callable = None,       # 推理过程回调
        # ... 50+ 参数
    ):
        self._interrupt_requested = False
        self._steer_messages = []
        self.api_call_count = 0
        self.iteration_budget = IterationBudget(max_iterations)
        # ...
```

**构造函数参数规模对比**:

```
Claude Code QueryEngine          Hermes Agent AIAgent
┌─────────────────────┐         ┌─────────────────────┐
│ ~15 个核心参数       │         │ ~50+ 个参数          │
│ 通过 options 对象    │         │ 全部平铺在 __init__  │
│ 传递，模块化拆分     │         │ 巨石构造函数         │
└─────────────────────┘         └─────────────────────┘
```

### 3.3 run_conversation() 主入口

**文件**: `run_agent.py`

```python
def run_conversation(
    self,
    user_message: str,
    conversation_id: str = None,
) -> Dict:
```

**完整步骤分解**:

```
run_conversation(user_message)
  │
  ├─ 步骤 1: 初始化
  │   ├─ 安全 stdio 配置
  │   ├─ surrogate 字符清理
  │   └─ 重置重试计数器 (retry_count = 0)
  │
  ├─ 步骤 2: 系统提示
  │   ├─ 检查缓存 → 命中则复用
  │   └─ 未命中 → _build_system_prompt() 构建
  │
  ├─ 步骤 3: 预飞行压缩
  │   ├─ 计算 token 数
  │   └─ 超过阈值 → 执行压缩
  │
  ├─ 步骤 4: 插件钩子
  │   └─ pre_llm_call — LLM 调用前钩子
  │
  ├─ 步骤 5: 主循环
  │   └─ while (api_call_count < max_iterations
  │             and iteration_budget.remaining > 0):
  │       │
  │       ├─ 5.1: _drain_pending_steer() — 处理引导消息
  │       ├─ 5.2: 消息准备 — 格式化、截断
  │       │
  │       ├─ 5.3: API 调用（内层重试循环）
  │       │   └─ while retry_count < max_retries:
  │       │       ├─ _interruptible_streaming_api_call()
  │       │       ├─ 错误分类 → FailoverReason
  │       │       ├─ 可重试 → jittered_backoff 等待
  │       │       └─ 不可重试 → 抛出异常
  │       │
  │       ├─ 5.4: 工具执行
  │       │   └─ _execute_tool_calls_concurrent()
  │       │       ├─ ThreadPoolExecutor (max_workers=8)
  │       │       ├─ 线程 ID 注册
  │       │       ├─ 5 秒超时轮询
  │       │       └─ 路径作用域工具按路径去重
  │       │
  │       └─ 5.5: api_call_count++
  │
  └─ 步骤 6: 返回结果
      └─ {
            "final_response": str,
            "messages": List[Dict],
            "api_calls": int,
            "completed": bool
          }
```

### 3.4 _invoke_tool() 工具分发

**文件**: `run_agent.py`

```python
def _invoke_tool(self, tool_name: str, tool_input: Dict) -> Dict:
    """工具调用分发中心"""
```

**分发策略**:

```
_invoke_tool(tool_name, tool_input)
  │
  ├─ "todo"          → 内置 TODO 管理
  │   └─ 创建/更新/查询待办事项
  │
  ├─ "session_search" → 会话搜索
  │   └─ 在历史会话中搜索相关内容
  │
  ├─ "memory"         → 记忆操作
  │   └─ 读写长期记忆存储
  │
  ├─ "clarify"        → 交互式澄清
  │   └─ 向用户请求额外信息
  │
  ├─ "delegate_task"  → 子代理委托
  │   └─ 创建子 AIAgent 执行子任务
  │
  └─ 其他             → handle_function_call()
      └─ 通用工具调用处理
```

### 3.5 并发工具执行

**文件**: `run_agent.py`

Hermes Agent 使用 **ThreadPoolExecutor** 实现并发工具执行:

```
_execute_tool_calls_concurrent(tool_calls)
  │
  ├─ 创建 ThreadPoolExecutor(max_workers=8)
  │
  ├─ 工具分类:
  │   ├─ 路径作用域工具 → 按路径去重（同一文件只执行一次）
  │   └─ 只读工具 → 安全并行执行
  │
  ├─ 线程注册:
  │   └─ 每个线程注册 thread_id → 用于日志追踪
  │
  ├─ 超时控制:
  │   └─ 5 秒超时轮询 → 超时工具标记为失败
  │
  └─ 结果收集:
      ├─ 成功 → 返回工具结果
      └─ 失败 → 返回错误信息（不中断整体流程）
```

**与 Claude Code 的工具执行对比**:

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 执行器 | `StreamingToolExecutor` | `ThreadPoolExecutor(8)` |
| 并发模型 | 异步并发 (async/await) | 线程池并发 |
| 超时控制 | AbortController 传播 | 5 秒轮询超时 |
| 去重策略 | 无内置去重 | 路径作用域工具按路径去重 |
| 流式支持 | 原生流式 | 回调函数模拟 |

### 3.6 流式输出

Hermes Agent 支持**流式/非流式双模式**:

```
┌──────────────────────────────────────────────────────────────────┐
│                    流式输出架构                                    │
│                                                                  │
│  _interruptible_streaming_api_call()                             │
│       │                                                          │
│       ├─ chat_completions 模式                                   │
│       │   └─ OpenAI 兼容 SSE 流                                  │
│       │                                                          │
│       ├─ anthropic_messages 模式                                 │
│       │   └─ Anthropic SSE 流                                    │
│       │                                                          │
│       ├─ codex_responses 模式                                    │
│       │   └─ Codex 响应流                                        │
│       │                                                          │
│       └─ bedrock_converse 模式                                   │
│           └─ AWS Bedrock 流                                      │
│       │                                                          │
│       ▼                                                          │
│  回调函数分发:                                                   │
│       ├─ stream_delta_callback(text)     — 文本增量              │
│       ├─ reasoning_callback(thinking)     — 推理过程             │
│       └─ tool_gen_callback(tool_call)     — 工具调用生成         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 3.7 中断控制

Hermes Agent 实现了**双层控制机制** — 中断 + 引导:

```
┌──────────────────────────────────────────────────────────────────┐
│                    双层控制机制                                    │
│                                                                  │
│  interrupt() — 硬中断                                            │
│  ├─ 设置 _interrupt_requested = True                             │
│  ├─ 线程级信号传播                                               │
│  ├─ 子代理递归传播                                               │
│  └─ 效果: 立即停止当前操作                                       │
│                                                                  │
│  steer(message) — 软引导（Claude Code 无此功能）                 │
│  ├─ 注入引导消息到 _steer_messages 队列                          │
│  ├─ _drain_pending_steer() 在下一轮消费                          │
│  ├─ 引导消息注入到工具结果中                                      │
│  └─ 效果: 非中断式改变 Agent 行为方向                             │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**与 Claude Code 中断机制对比**:

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 中断方式 | `AbortController.abort()` | `_interrupt_requested` + 线程信号 |
| 标准化 | Web 标准API | 自定义实现 |
| 引导机制 | 无 | `steer()` 非中断式注入 |
| 子代理传播 | AbortController 继承 | 递归调用 `interrupt()` |
| 粒度 | 信号级（可监听 abort 事件） | 标志位轮询 |

### 3.8 错误分类和重试

**文件**: `error_classifier.py`

Hermes Agent 实现了**工业级错误分类系统**:

**FailoverReason 枚举（16 种）**:

```python
class FailoverReason(Enum):
    AUTH                = "auth"                # 认证失败
    AUTH_PERMANENT      = "auth_permanent"       # 永久认证失败
    BILLING             = "billing"             # 计费问题
    RATE_LIMIT          = "rate_limit"          # 速率限制
    OVERLOADED          = "overloaded"          # 服务过载
    SERVER_ERROR        = "server_error"        # 服务器错误
    TIMEOUT             = "timeout"             # 请求超时
    CONTEXT_OVERFLOW    = "context_overflow"    # 上下文溢出
    PAYLOAD_TOO_LARGE   = "payload_too_large"   # 载荷过大
    MODEL_NOT_FOUND     = "model_not_found"     # 模型不存在
    FORMAT_ERROR        = "format_error"        # 格式错误
    THINKING_SIGNATURE  = "thinking_signature"  # 思维签名错误
    LONG_CONTEXT_TIER   = "long_context_tier"   # 长上下文层级
    UNKNOWN             = "unknown"             # 未知错误
```

**7 级分类管道**:

```
原始错误
  │
  ▼
┌─ 级别 1: Provider 特定分类 ──────────────────────────────┐
│  Anthropic / OpenAI / AWS 各自的特定错误码映射            │
└──────────────────────────────────────────────────────────┘
  │ 未识别
  ▼
┌─ 级别 2: HTTP 状态码分类 ────────────────────────────────┐
│  401 → AUTH, 402 → BILLING, 429 → RATE_LIMIT,           │
│  500 → SERVER_ERROR, 503 → OVERLOADED, ...              │
└──────────────────────────────────────────────────────────┘
  │ 未识别
  ▼
┌─ 级别 3: 错误码分类 ────────────────────────────────────┐
│  "rate_limit_error" → RATE_LIMIT,                        │
│  "context_length_exceeded" → CONTEXT_OVERFLOW, ...       │
└──────────────────────────────────────────────────────────┘
  │ 未识别
  ▼
┌─ 级别 4: 消息模式分类 ──────────────────────────────────┐
│  正则匹配错误消息文本                                     │
│  "quota exceeded" → BILLING, "timeout" → TIMEOUT, ...    │
└──────────────────────────────────────────────────────────┘
  │ 未识别
  ▼
┌─ 级别 5: 服务器断连分类 ────────────────────────────────┐
│  Connection reset / EOF → OVERLOADED 或 SERVER_ERROR     │
└──────────────────────────────────────────────────────────┘
  │ 未识别
  ▼
┌─ 级别 6: 传输超时分类 ──────────────────────────────────┐
│  Read timeout / Connect timeout → TIMEOUT                │
└──────────────────────────────────────────────────────────┘
  │ 未识别
  ▼
┌─ 级别 7: 兜底 ──────────────────────────────────────────┐
│  → UNKNOWN                                               │
└──────────────────────────────────────────────────────────┘
```

**重试策略**:

```
重试决策树:
  │
  ├─ 可重试错误: RATE_LIMIT, OVERLOADED, SERVER_ERROR, TIMEOUT
  │   └─ 最多 3 次重试
  │       ├─ jittered_backoff — 抖动退避（避免惊群）
  │       ├─ 凭证轮换 — 多 API Key 轮换
  │       └─ fallback 链 — 切换到备用 Provider
  │
  └─ 不可重试错误: AUTH_PERMANENT, BILLING, MODEL_NOT_FOUND, FORMAT_ERROR
      └─ 立即失败，向上抛出异常
```

### 3.9 速率限制追踪

**文件**: `rate_limit_tracker.py`

```python
class RateLimitState:
    """解析 x-ratelimit-* 响应头，追踪速率限制状态"""

    def __init__(self):
        self.requests_min: int = 0      # 每分钟请求限制
        self.requests_hour: int = 0     # 每小时请求限制
        self.tokens_min: int = 0        # 每分钟 token 限制
        self.tokens_hour: int = 0       # 每小时 token 限制
        self.remaining_requests: int = 0  # 剩余请求数
        self.remaining_tokens: int = 0    # 剩余 token 数
        self.reset_at: float = 0         # 重置时间戳
```

**速率限制处理流程**:

```
API 响应头解析:
  │
  ├─ x-ratelimit-limit-requests-min   → requests_min
  ├─ x-ratelimit-limit-requests-hour  → requests_hour
  ├─ x-ratelimit-limit-tokens-min     → tokens_min
  ├─ x-ratelimit-limit-tokens-hour    → tokens_hour
  ├─ x-ratelimit-remaining-requests   → remaining_requests
  ├─ x-ratelimit-remaining-tokens     → remaining_tokens
  └─ x-ratelimit-reset                → reset_at
  │
  ▼
使用率计算:
  │
  ├─ 使用率 < 80% → 正常继续
  ├─ 使用率 >= 80% → 发出警告，考虑降速
  └─ 使用率 = 100% → 触发 RATE_LIMIT 重试
  │
  ▼
Nous Portal 守卫:
  └─ 在发起请求前检查速率限制状态
      └─ 预防性等待，避免触发 429 错误
```

---

## 4. 核心对比

### 4.1 核心循环对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 循环结构 | `while(true)` + AsyncGenerator | `while(api_call_count < max_iterations)` 同步 |
| 终止条件 | maxTurns + 预算 + 中止 | max_iterations(90) + IterationBudget |
| 状态管理 | 不可变 State 对象 | 类属性可变状态 |
| 返回方式 | `yield` 流式消息 | `return Dict` 批量返回 |

### 4.2 流式输出对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 架构 | AsyncGenerator 全链路 | 回调函数 + 线程 |
| 原生支持 | 是（语言级） | 否（模拟实现） |
| 背压控制 | 自动（Generator 惰性求值） | 手动（回调缓冲） |
| 事件类型 | SDKMessage 6 种类型 | 3 种回调函数 |

### 4.3 中止机制对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 实现 | AbortController (Web 标准) | `_interrupt_requested` + 线程信号 |
| 引导机制 | 无 | `steer()` 非中断式注入 |
| 传播方式 | 信号冒泡 | 递归调用 |
| 取消粒度 | 任意异步操作 | 线程级 + 轮询检查点 |

### 4.4 工具执行对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 执行器 | StreamingToolExecutor | ThreadPoolExecutor(8) |
| 并发模型 | async/await | 多线程 |
| 去重 | 无内置 | 路径作用域按路径去重 |
| 超时 | AbortController | 5 秒轮询 |
| 只读优化 | 无 | 只读工具安全并行 |

### 4.5 上下文压缩对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 压缩层数 | 5 层 | 2 层 |
| 压缩链 | snip → microcompact → collapse → autocompact → reactive | 预飞行 + 运行时 |
| 触发方式 | 自动 + 响应式 | 阈值触发 |

**Claude Code 5 层上下文压缩详解**:

```
消息列表
  │
  ▼
┌─ 第 1 层: applyToolResultBudget ─────────────────────────┐
│  裁剪过大的工具结果（保留首尾，中间省略）                   │
└──────────────────────────────────────────────────────────┘
  │
  ▼
┌─ 第 2 层: snipCompactIfNeeded ───────────────────────────┐
│  按需片段压缩：移除不重要的中间对话轮次                     │
└──────────────────────────────────────────────────────────┘
  │
  ▼
┌─ 第 3 层: microcompact ─────────────────────────────────┐
│  微压缩：移除冗余的确认消息、重复内容                      │
└──────────────────────────────────────────────────────────┘
  │
  ▼
┌─ 第 4 层: contextCollapse ──────────────────────────────┐
│  上下文折叠：将旧消息压缩为摘要                            │
└──────────────────────────────────────────────────────────┘
  │
  ▼
┌─ 第 5 层: autocompact ──────────────────────────────────┐
│  自动压缩：基于 token 阈值自动触发全面压缩                │
└──────────────────────────────────────────────────────────┘
  │
  ▼
压缩后的消息列表 → 发送给 API
```

### 4.6 错误处理对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 错误分类 | 简单分类（3 种） | 16 种 FailoverReason |
| 分类管道 | 无 | 7 级分类管道 |
| 重试策略 | Fallback + 模型降级 | 3 次 + jittered_backoff + 凭证轮换 + fallback 链 |
| 速率限制 | SDK 内部处理 | RateLimitState + Nous Portal 守卫 |

### 4.7 API 兼容性对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 支持的 API | Anthropic Messages | 4 种模式 |
| chat_completions | 不支持 | 支持 (OpenAI 兼容) |
| anthropic_messages | 支持 | 支持 |
| codex_responses | 不支持 | 支持 |
| bedrock_converse | 不支持 | 支持 (AWS Bedrock) |

### 4.8 预算控制对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 费用预算 | `maxBudgetUsd` + `taskBudget` + `TOKEN_BUDGET` | 上下文压缩阈值 + 费用估算 |
| Token 预算 | 精细化 TOKEN_BUDGET 特性 | 基于阈值触发压缩 |
| 迭代限制 | `maxTurns` 参数 | `max_iterations`(90) + `IterationBudget` |

### 4.9 代码组织对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 架构风格 | 模块化（多文件协作） | 巨石类（单文件集中） |
| 核心代码量 | ~3000 行（2 文件） | ~13000 行（4 文件） |
| 最大单文件 | query.ts (1729 行) | run_agent.py (11988 行) |
| 错误处理独立 | 内嵌在 query() 中 | 独立 error_classifier.py |
| 速率限制独立 | SDK 内部 | 独立 rate_limit_tracker.py |

---

## 5. 关键设计差异

### 5.1 异步模型差异

```
Claude Code — AsyncGenerator 流式管道
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  async function* query() {                              │
│    while (true) {                                       │
│      const response = await callModel();                │
│      for await (const chunk of response) {              │
│        yield chunk;  // 实时流式输出                    │
│      }                                                  │
│    }                                                    │
│  }                                                      │
│                                                         │
│  优势:                                                   │
│  ├─ 零缓冲延迟                                          │
│  ├─ 自动背压控制                                        │
│  ├─ 原生取消支持 (AbortController)                      │
│  └─ 优雅的资源管理 (try/finally)                         │
│                                                         │
└─────────────────────────────────────────────────────────┘

Hermes Agent — 同步 while 循环 + 线程池
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  def run_conversation(self):                            │
│    while self.api_call_count < self.max_iterations:     │
│      response = self._streaming_api_call()              │
│      if callback: callback(delta)  # 回调模拟流式       │
│      self._execute_tools_concurrent()  # 线程池执行     │
│    return result_dict                                   │
│                                                         │
│  优势:                                                   │
│  ├─ 简单直观，易于调试                                  │
│  ├─ 线程池成熟稳定                                      │
│  ├─ 回调机制灵活                                        │
│  └─ 同步代码更容易理解                                  │
│                                                         │
│  劣势:                                                   │
│  ├─ 回调地狱风险                                        │
│  ├─ 手动背压管理                                        │
│  └─ 线程安全复杂度                                      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 5.2 中止粒度差异

```
Claude Code — AbortController (Web 标准)
  ├─ 信号传播: abort() → 所有监听器同时收到
  ├─ 取消粒度: 单个异步操作级别
  ├─ 资源清理: 自动触发 finally 块
  └─ 生态兼容: 浏览器/Node.js/Bun 原生支持

Hermes Agent — 手动线程信号
  ├─ 信号传播: _interrupt_requested → 轮询检查
  ├─ 取消粒度: 检查点级别（两次检查之间可能继续执行）
  ├─ 资源清理: 需要手动 try/except
  └─ 线程安全: 需要锁和同步原语
```

### 5.3 错误恢复差异

```
Claude Code — 简单分类 + 模型降级
  ├─ 错误种类: ~3 种（fallback / prompt-too-long / max-tokens）
  ├─ 恢复策略: 直接重试或切换模型
  └─ 适用场景: 单一 API 提供商，错误类型有限

Hermes Agent — 16 种错误 + 7 级管道 + 多维恢复
  ├─ 错误种类: 16 种 FailoverReason
  ├─ 分类管道: 7 级逐级细化
  ├─ 恢复策略: 重试 + 退避 + 凭证轮换 + Provider 切换
  └─ 适用场景: 多 API 提供商，错误类型复杂多样
```

### 5.4 API 兼容性差异

```
Claude Code — 仅 Anthropic
  └─ 优势: 深度集成，充分利用 Anthropic 特性
  └─ 劣势: 提供商锁定

Hermes Agent — 4 种 API 模式
  ├─ chat_completions    — OpenAI 兼容（最广泛）
  ├─ anthropic_messages  — Anthropic 原生
  ├─ codex_responses     — Codex 专用
  └─ bedrock_converse    — AWS Bedrock
  └─ 优势: 提供商无关，灵活切换
  └─ 劣势: 只能使用各 API 的公共特性子集
```

### 5.5 上下文压缩差异

```
Claude Code — 5 层渐进式压缩
  ├─ 粒度: 从工具结果裁剪到全量自动压缩
  ├─ 触发: 自动 + 响应式（prompt-too-long 后 reactive compact）
  └─ 效果: 精细化控制，最大限度保留有用信息

Hermes Agent — 2 层压缩
  ├─ 预飞行压缩: API 调用前检查阈值
  ├─ 运行时压缩: context_overflow 错误后触发
  └─ 效果: 简单高效，但粒度较粗
```

### 5.6 代码组织差异

```
Claude Code — 模块化
├─ QueryEngine.ts    — 编排层（1295 行）
├─ query.ts          — 核心循环（1729 行）
├─ error handling    — 内嵌在 query() 中
└─ rate limiting     — SDK 内部处理

Hermes Agent — 巨石类
├─ run_agent.py           — 核心类（11988 行）
├─ error_classifier.py    — 错误分类（829 行）
├─ rate_limit_tracker.py  — 速率限制（246 行）
└─ 其他辅助文件
```

### 5.7 独有能力对比

| 能力 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 非中断式引导 | 无 | `steer()` 注入消息改变方向 |
| 凭证轮换 | 无 | 多 API Key 轮换 |
| Provider Fallback 链 | 仅模型级 | Provider 级 + 模型级 |
| 速率限制预检 | 无 | Nous Portal 守卫 |
| Prompt Cache 共享 | Fork 子代理支持 | 无 |
| 5 层上下文压缩 | 支持 | 仅 2 层 |
| AsyncGenerator 流式 | 原生支持 | 回调模拟 |

---

## 6. 附录：关键源码文件索引

### 6.1 Claude Code

| 文件 | 行数 | 功能 |
|------|------|------|
| `src/QueryEngine.ts` | 1295 | 查询引擎编排层，submitMessage() 入口 |
| `src/query.ts` | 1729 | 核心循环 query()，上下文压缩，工具执行 |
| `src/tools/AgentTool/AgentTool.tsx` | — | AgentTool 主入口（多智能体） |
| `src/tools/AgentTool/runAgent.ts` | — | Agent 运行器 |
| `src/tools/AgentTool/forkSubagent.ts` | — | Fork 子代理 |

### 6.2 Hermes Agent

| 文件 | 行数 | 功能 |
|------|------|------|
| `run_agent.py` | 11988 | AIAgent 核心类，主循环，工具执行 |
| `error_classifier.py` | 829 | 16 种 FailoverReason + 7 级分类管道 |
| `rate_limit_tracker.py` | 246 | RateLimitState 速率限制追踪 |

### 6.3 核心文件规模总览

```
Claude Code                          Hermes Agent
──────────────                       ──────────────
QueryEngine.ts        1,295          run_agent.py         11,988
query.ts              1,729          error_classifier.py     829
──────────────                       rate_limit_tracker.py   246
合计                  3,024          ─────────────
                                     合计                 13,063

规模比: Hermes Agent ≈ 4.3x Claude Code（核心文件）
```

---

*本文档基于 Claude Code (claude-code-haha) 与 Hermes Agent 源码的深度对比分析生成。*
