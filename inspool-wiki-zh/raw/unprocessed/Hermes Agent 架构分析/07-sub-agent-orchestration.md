# 子Agent编排机制深度分析：Hermes Agent vs Claude Code

> 源码级对比分析 — 从任务拆解到并行执行的完整解构

---

## 目录

1. [项目概览](#1-项目概览)
   - 1.1 [基本维度对比](#11-基本维度对比)
   - 1.2 [代码规模对比](#12-代码规模对比)
   - 1.3 [设计哲学差异](#13-设计哲学差异)
2. [Hermes Agent 子Agent编排](#2-hermes-agent-子agent编排)
   - 2.1 [架构分层](#21-架构分层)
   - 2.2 [DELEGATE_BLOCKED_TOOLS — 5个禁止工具](#22-delegate_blocked_tools--5个禁止工具)
   - 2.3 [_build_child_agent() — 子Agent构建](#23-_build_child_agent--子agent构建)
   - 2.4 [_run_single_child() — 单任务执行](#24-_run_single_child--单任务执行)
   - 2.5 [_run_batch_children() — 批量并行执行](#25-_run_batch_children--批量并行执行)
   - 2.6 [DelegateEvent — 7种进度事件类型](#26-delegateevent--7种进度事件类型)
   - 2.7 [配置系统](#27-配置系统)
3. [Claude Code 子Agent编排](#3-claude-code-子agent编排)
   - 3.1 [架构分层](#31-架构分层)
   - 3.2 [AgentTool.buildTool — 工具定义](#32-agenttoolbuildtool--工具定义)
   - 3.3 [调度决策树](#33-调度决策树)
   - 3.4 [runAgent() — 13阶段AsyncGenerator执行引擎](#34-runagent--13阶段asyncgenerator执行引擎)
   - 3.5 [隔离机制](#35-隔离机制)
   - 3.6 [父子通信](#36-父子通信)
   - 3.7 [agentMemory — 三级记忆作用域](#37-agentmemory--三级记忆作用域)
4. [核心对比](#4-核心对比)
   - 4.1 [功能对比表](#41-功能对比表)
   - 4.2 [隔离策略对比](#42-隔离策略对比)
   - 4.3 [并发模型对比](#43-并发模型对比)
5. [关键设计差异](#5-关键设计差异)
   - 5.1 [递归深度控制](#51-递归深度控制)
   - 5.2 [凭证隔离](#52-凭证隔离)
   - 5.3 [上下文继承](#53-上下文继承)
6. [附录：关键源码文件索引](#6-附录关键源码文件索引)

---

## 1. 项目概览

### 1.1 基本维度对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 语言 | TypeScript (Bun) | Python 3 |
| 核心文件 | `AgentTool.tsx` (~1387行), `runAgent.ts` (~860行), `agentToolUtils.ts` (~116行), `forkSubagent.ts` | `tools/delegate_tool.py` (~1672行) |
| 核心类 | `AgentTool` (buildTool模式) + `runAgent()` (AsyncGenerator) | `DelegateTool` (工具类) + `AIAgent` (子Agent实例) |
| 并发模型 | AsyncGenerator 异步管道 | ThreadPoolExecutor 线程池 |
| 隔离机制 | Worktree文件隔离 + 上下文隔离 + 权限冒泡 | 上下文隔离 + 工具集裁剪 + 凭证隔离 |
| 通信方式 | 同步直接返回 / 异步task-notification / SendMessage路由 | 进度事件回调 / 最终结果返回 |
| 设计模式 | buildTool模式 + 四层渐进式复杂度 | 角色分离(leaf/orchestrator) + 批量并行 |

### 1.2 代码规模对比

```
Claude Code (子Agent 4 文件)       Hermes Agent (子Agent 1 文件)
┌──────────────────────────┐      ┌──────────────────────────┐
│ AgentTool.tsx       1387 │      │ delegate_tool.py     1672 │
│ runAgent.ts          860 │      │                          │
│ agentToolUtils.ts    ~116│      │                          │
│ forkSubagent.ts      ~80 │      │                          │
│ ──────────────────────── │      │ ──────────────────────── │
│ 合计              ~2443 │      │ 合计               ~1672 │
└──────────────────────────┘      └──────────────────────────┘

Claude Code 多智能体生态              Hermes Agent 子Agent生态
┌──────────────────────────┐      ┌──────────────────────────┐
│ Swarm 协作系统 (10+文件)  │      │                          │
│ Coordinator (协调器)      │      │                          │
│ SendMessage (通信)        │      │                          │
│ Task 系统 (7种类型)       │      │                          │
│ Worktree 隔离             │      │                          │
│ 6 个内置 Agent            │      │                          │
│ 自定义 Agent (.md)        │      │                          │
│ ──────────────────────── │      │ ──────────────────────── │
│ 生态总计          ~5000+ │      │ 生态总计           ~1672 │
└──────────────────────────┘      └──────────────────────────┘
```

### 1.3 设计哲学差异

```
Claude Code                              Hermes Agent
┌──────────────────────────┐            ┌──────────────────────────┐
│ 四层渐进式复杂度          │            │ 扁平默认 + 可配置深度    │
│ 同步 → 异步 → Team →     │            │ leaf(无委派) →            │
│ Coordinator              │            │ orchestrator(可递归1-3层) │
│                          │            │                          │
│ AsyncGenerator 原生异步   │            │ ThreadPoolExecutor 并行   │
│ Fork 继承上下文+缓存共享  │            │ 全新对话历史(隔离上下文)  │
│ 权限冒泡到父终端          │            │ 凭证隔离(子Agent无API Key)│
│ Feature Gate 控制递归     │            │ MAX_DEPTH 硬限制(1-3)    │
│ 多智能体生态(Swarm/Coord) │            │ 单文件自包含实现          │
└──────────────────────────┘            └──────────────────────────┘
```

---

## 2. Hermes Agent 子Agent编排

### 2.1 架构分层

```
父 Agent (AIAgent)
  │
  │ delegate_task(goal, toolsets, role, max_spawn_depth)
  ▼
┌─────────────────────────────────────────────────────────────────┐
│ DelegateTool — tools/delegate_tool.py (1,672行)                 │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  调度层                                                  │   │
│  │  ├─ _normalize_role()        — 角色规范化 (leaf/orchestrator)│
│  │  ├─ _get_max_concurrent_children() — 并发数配置读取       │   │
│  │  ├─ _get_child_timeout()    — 子Agent超时配置             │   │
│  │  ├─ _get_max_spawn_depth()  — 深度限制配置 [1,3]         │   │
│  │  └─ _get_orchestrator_enabled() — 编排器开关             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  构建层                                                  │   │
│  │  └─ _build_child_agent()                                 │   │
│  │      ├─ 创建独立 AIAgent 实例                             │   │
│  │      ├─ 裁剪工具集 (移除 DELEGATE_BLOCKED_TOOLS)         │   │
│  │      ├─ 构建专用系统提示 (_build_child_system_prompt)    │   │
│  │      └─ 凭证隔离 (子Agent不继承API Key)                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  执行层                                                  │   │
│  │  ├─ _run_single_child()  — 单任务执行                    │   │
│  │  │   ├─ ThreadPoolExecutor 提交                          │   │
│  │  │   ├─ 超时控制 (DEFAULT_CHILD_TIMEOUT=300s)            │   │
│  │  │   └─ 心跳检测 (_HEARTBEAT_INTERVAL=30s)               │   │
│  │  └─ _run_batch_children() — 批量并行执行                 │   │
│  │      ├─ as_completed() 收集结果                          │   │
│  │      ├─ MAX_DEPTH 深度限制检查                           │   │
│  │      └─ orchestrator 角色自动提升                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  通信层                                                  │   │
│  │  └─ DelegateEvent — 7种进度事件类型                      │   │
│  │      ├─ thinking    — 推理过程                           │   │
│  │      ├─ tool_call   — 工具调用                           │   │
│  │      ├─ tool_result — 工具结果                           │   │
│  │      ├─ text        — 文本输出                           │   │
│  │      ├─ error       — 错误                               │   │
│  │      ├─ complete    — 完成通知                           │   │
│  │      └─ heartbeat   — 心跳信号                           │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
  │
  ▼
子 Agent (AIAgent) — 独立实例，隔离运行
```

### 2.2 DELEGATE_BLOCKED_TOOLS — 5个禁止工具

**文件**: `tools/delegate_tool.py` (第35-41行)

子Agent自动剥离以下5个工具，防止危险操作和递归失控：

```python
DELEGATE_BLOCKED_TOOLS = [
    "delegate_task",  # 禁止递归委派 — 防止无限嵌套
    "clarify",        # 禁止用户交互 — 子Agent无法直接向用户提问
    "memory",         # 禁止写入共享记忆 — 防止上下文污染
    "send_message",   # 禁止跨平台消息 — 防止副作用扩散
    "execute_code",   # 禁止执行脚本 — 强制逐步推理而非直接执行
]
```

**设计意图分析**：

```
┌──────────────────────────────────────────────────────────────────┐
│                    禁止工具的安全逻辑                              │
│                                                                  │
│  delegate_task ──→ 递归防护                                      │
│  │  防止子Agent再创建子Agent，导致无限递归和资源耗尽              │
│  │  注: orchestrator角色可重新获得此工具                          │
│  │                                                               │
│  clarify ────────→ 交互隔离                                      │
│  │  子Agent不应直接向用户提问，所有交互通过父Agent中转             │
│  │  保证用户体验一致性，避免多个Agent同时请求用户输入              │
│  │                                                               │
│  memory ─────────→ 记忆保护                                      │
│  │  防止子Agent写入共享记忆存储，避免上下文污染                   │
│  │  父Agent负责决定哪些信息值得持久化                             │
│  │                                                               │
│  send_message ──→ 副作用隔离                                     │
│  │  防止子Agent向外部平台发送消息（Telegram/Discord等）            │
│  │  所有外部通信由父Agent统一管理                                 │
│  │                                                               │
│  execute_code ──→ 执行约束                                      │
│     子Agent应通过工具逐步推理，而非直接执行任意脚本                │
│     降低安全风险，增强可观测性                                    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 2.3 _build_child_agent() — 子Agent构建

**文件**: `tools/delegate_tool.py`

_build_child_agent() 负责创建一个完全隔离的子Agent实例，包含三个关键步骤：

```
_build_child_agent(goal, toolsets, role, parent_context)
  │
  ├─ 步骤 1: 凭证隔离
  │   ├─ 子Agent 不继承父Agent的 API Key
  │   ├─ 可配置独立凭证池
  │   └─ 防止子Agent消耗父Agent的API配额
  │
  ├─ 步骤 2: 工具集裁剪
  │   ├─ 基于 toolsets 参数选择工具子集
  │   ├─ 移除 DELEGATE_BLOCKED_TOOLS 中的5个工具
  │   └─ orchestrator 角色保留 delegate_task
  │
  └─ 步骤 3: 系统提示构建
      └─ _build_child_system_prompt() (第239-300行)
          ├─ 注入委派目标和上下文
          ├─ 设置角色约束（leaf: 不可委派 / orchestrator: 可递归）
          ├─ 指定输出格式要求
          └─ 限制交互方式（不可直接与用户对话）
```

**系统提示构建核心逻辑**：

```python
def _build_child_system_prompt(
    self,
    goal: str,
    role: str,           # "leaf" | "orchestrator"
    parent_context: str,  # 父Agent提供的上下文摘要
    toolsets: list,       # 允许的工具集
) -> str:
    """构建子Agent专用系统提示词"""
    # 基于角色注入不同的行为约束
    # leaf: 专注于完成分配的任务，不可再委派
    # orchestrator: 可以将任务拆分为子任务并委派
    # 包含: 任务目标、可用工具、输出格式、安全约束
```

**子Agent实例化参数**：

```
子Agent AIAgent 实例
├─ base_url: 继承父Agent
├─ api_key: 独立凭证池（不继承父Agent）
├─ provider: 继承父Agent
├─ model: 继承父Agent
├─ max_iterations: DEFAULT_MAX_ITERATIONS = 50
├─ tool_delay: 继承父Agent
├─ stream_delta_callback: 委托给 DelegateEvent.text
├─ reasoning_callback: 委托给 DelegateEvent.thinking
└─ 工具集: 裁剪后的子集
```

### 2.4 _run_single_child() — 单任务执行

**文件**: `tools/delegate_tool.py`

```python
def _run_single_child(
    self,
    child_agent: AIAgent,
    goal: str,
    timeout: float = DEFAULT_CHILD_TIMEOUT,  # 300秒
) -> Dict:
    """执行单个子Agent任务"""
```

**执行流程**：

```
_run_single_child(child_agent, goal, timeout=300)
  │
  ├─ 创建 ThreadPoolExecutor
  │
  ├─ 提交任务到线程池
  │   └─ future = executor.submit(child_agent.run_conversation, goal)
  │
  ├─ 心跳检测循环 (间隔 _HEARTBEAT_INTERVAL=30s)
  │   ├─ 检查 future 是否完成
  │   ├─ 未完成 → 发送 DelegateEvent.heartbeat
  │   ├─ 已完成 → 提取结果
  │   └─ 超时 → 取消任务，返回超时错误
  │
  ├─ 进度事件中继
  │   ├─ DelegateEvent.thinking   → 推理过程
  │   ├─ DelegateEvent.tool_call  → 工具调用
  │   ├─ DelegateEvent.tool_result→ 工具结果
  │   ├─ DelegateEvent.text       → 文本输出
  │   └─ DelegateEvent.error      → 错误信息
  │
  └─ 返回结果
      ├─ 成功: {"final_response": str, "completed": True}
      └─ 超时: {"error": "timeout", "completed": False}
```

**超时与心跳机制**：

```
时间轴:
  0s ──────── 30s ──────── 60s ──────── ... ──────── 300s
  │            │            │                      │
  ├─ 提交任务  ├─ 心跳检查  ├─ 心跳检查             ├─ 超时
  │            │            │                      │
  │            └─ 发送      └─ 发送                └─ 取消future
  │              heartbeat    heartbeat               返回错误
  │
  └─ future.done()?
      ├─ True → 立即返回结果
      └─ False → 继续等待下一个心跳周期
```

### 2.5 _run_batch_children() — 批量并行执行

**文件**: `tools/delegate_tool.py`

```python
def _run_batch_children(
    self,
    tasks: List[Dict],  # [{goal, toolsets, role}, ...]
    max_concurrent: int = _get_max_concurrent_children(),
) -> List[Dict]:
    """批量并行执行多个子Agent任务"""
```

**执行流程**：

```
_run_batch_children(tasks, max_concurrent)
  │
  ├─ 深度检查
  │   └─ current_depth >= MAX_DEPTH → 拒绝（防止递归过深）
  │
  ├─ 创建 ThreadPoolExecutor(max_workers=max_concurrent)
  │
  ├─ 提交所有任务
  │   └─ futures = {executor.submit(_run_single_child, t): t for t in tasks}
  │
  ├─ as_completed() 收集结果
  │   ├─ 每完成一个任务 → 立即处理结果
  │   ├─ 部分失败不影响其他任务
  │   └─ 所有任务完成或超时 → 返回汇总结果
  │
  └─ 结果汇总
      ├─ 成功任务: 收集 final_response
      ├─ 失败任务: 收集 error 信息
      └─ 超时任务: 标记为 timeout
```

**orchestrator 角色自动提升**：

```
角色提升逻辑:
  │
  ├─ 父Agent是 leaf 角色
  │   └─ 子Agent也是 leaf（不可递归）
  │
  └─ 父Agent是 orchestrator 角色
      ├─ 子Agent默认为 leaf
      └─ 子Agent需要委派时 → 自动提升为 orchestrator
          └─ 但深度计数器 +1，受 MAX_DEPTH 限制
```

**深度限制机制**：

```
MAX_DEPTH 限制 (默认=1, 可配范围 [1,3]):

深度 0: 根 Agent (orchestrator)
  │
  ├─ 深度 1: 子 Agent (leaf) ← MAX_DEPTH=1 时到此为止
  │   └─ delegate_task 被禁止，无法继续委派
  │
  ├─ 深度 2: 孙 Agent (leaf) ← MAX_DEPTH=2 时可达
  │   └─ delegate_task 被禁止
  │
  └─ 深度 3: 曾孙 Agent (leaf) ← MAX_DEPTH=3 时可达
      └─ delegate_task 被禁止（硬上限）
```

### 2.6 DelegateEvent — 7种进度事件类型

**文件**: `tools/delegate_tool.py` (第203-221行)

```python
class DelegateEvent(Enum):
    """子Agent进度事件类型"""
    thinking    = "thinking"      # 推理过程（模型思考链）
    tool_call   = "tool_call"     # 工具调用（开始执行工具）
    tool_result = "tool_result"   # 工具结果（工具执行完成）
    text        = "text"          # 文本输出（模型生成的文本）
    error       = "error"         # 错误（执行过程中出错）
    complete    = "complete"      # 完成通知（任务执行完毕）
    heartbeat   = "heartbeat"     # 心跳信号（定期存活检测）
```

**事件流生命周期**：

```
子Agent执行时间轴:
  │
  ├─ DelegateEvent.thinking("正在分析任务目标...")
  ├─ DelegateEvent.tool_call("read_file", {"path": "/src/main.py"})
  ├─ DelegateEvent.tool_result({"content": "..."})
  ├─ DelegateEvent.thinking("需要进一步检查...")
  ├─ DelegateEvent.tool_call("grep", {"pattern": "class Agent"})
  ├─ DelegateEvent.tool_result({"matches": [...]})
  ├─ DelegateEvent.text("分析完成，发现3个Agent类...")
  ├─ DelegateEvent.heartbeat()          ← 每30秒一次
  ├─ DelegateEvent.complete({"final_response": "..."})
  │
  └─ 任务结束
```

**与父Agent的集成方式**：

```
父Agent接收事件流:
  │
  ├─ thinking/tool_call/tool_result/text
  │   └─ 通过 stream_delta_callback / reasoning_callback 中继
  │   └─ 父Agent可选择性展示给用户（或静默处理）
  │
  ├─ heartbeat
  │   └─ 父Agent确认子Agent仍在运行
  │   └─ 超过 timeout 未收到 → 判定超时
  │
  └─ complete / error
      └─ 提取 final_response 作为委派结果
      └─ 返回给父Agent的对话上下文
```

### 2.7 配置系统

**文件**: `tools/delegate_tool.py`

Hermes Agent 的子Agent编排通过4个核心配置参数控制：

| 配置项 | 读取方法 | 行号 | 默认值 | 范围 | 说明 |
|--------|---------|------|--------|------|------|
| `max_concurrent_children` | `_get_max_concurrent_children()` | 86-112 | 3 | 1-10 | 最大并行子Agent数 |
| `child_timeout_seconds` | `_get_child_timeout()` | 115-137 | 300 | 60-600 | 单个子Agent超时(秒) |
| `max_spawn_depth` | `_get_max_spawn_depth()` | 140-172 | 1 | [1,3] | 最大递归深度 |
| `orchestrator_enabled` | `_get_orchestrator_enabled()` | 175-189 | false | bool | 编排器模式开关 |

**配置读取优先级**：

```python
def _get_max_spawn_depth(self) -> int:
    """读取最大递归深度配置 (第140-172行)
    优先级: 环境变量 > config.yaml > 默认值
    范围限制: clamp(value, 1, 3)
    """
    # 1. 检查环境变量 HERMES_MAX_SPAWN_DEPTH
    # 2. 检查 config.yaml 中的 max_spawn_depth
    # 3. 返回默认值 1
    # 4. 确保值在 [1, 3] 范围内
```

**角色规范化**：

```python
def _normalize_role(self, role: str) -> str:
    """角色规范化 (第69-83行)
    将输入的角色映射为标准化的 leaf/orchestrator
    """
    # 输入: "orchestrator" / "manager" / "coordinator" → "orchestrator"
    # 输入: "leaf" / "worker" / "executor" / None → "leaf"
    # 如果 orchestrator_enabled=False → 强制返回 "leaf"
```

**常量定义**：

```python
DEFAULT_MAX_ITERATIONS = 50        # 子Agent最大迭代次数
DEFAULT_CHILD_TIMEOUT = 300        # 子Agent默认超时(秒)
_HEARTBEAT_INTERVAL = 30           # 心跳检测间隔(秒)
```

---

## 3. Claude Code 子Agent编排

### 3.1 架构分层

```
父 Agent (QueryEngine / query)
  │
  │ AgentTool.call(description, prompt, subagent_type, ...)
  ▼
┌─────────────────────────────────────────────────────────────────┐
│ AgentTool — src/tools/AgentTool/AgentTool.tsx (~1387行)         │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  定义层 (buildTool模式)                                  │   │
│  │  ├─ baseInputSchema — 基础输入Schema (第82-155行)       │   │
│  │  │   ├─ description: 任务简短描述                        │   │
│  │  │   ├─ prompt: 给agent的任务指令                       │   │
│  │  │   ├─ subagent_type: 专用agent类型                    │   │
│  │  │   ├─ model: 模型覆盖 (sonnet/opus/haiku)             │   │
│  │  │   └─ run_in_background: 后台运行标志                 │   │
│  │  ├─ fullInputSchema — 完整输入Schema                     │   │
│  │  │   ├─ name: Agent名称(SendMessage路由用)               │   │
│  │  │   ├─ team_name: 团队名称                              │   │
│  │  │   ├─ mode: 权限模式覆盖                               │   │
│  │  │   ├─ isolation: 隔离模式 (worktree)                   │   │
│  │  │   └─ cwd: 工作目录覆盖                                │   │
│  │  └─ 6个内置Agent + 自定义Agent定义                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  调度层 (决策树)                                         │   │
│  │  ├─ team_name && name → Swarm Teammate 生成              │   │
│  │  ├─ forkSubagentEnabled → Fork 子代理                    │   │
│  │  ├─ subagent_type → 专用Agent路由                        │   │
│  │  └─ 默认 → General Purpose Agent                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  执行层                                                  │   │
│  │  └─ runAgent() — runAgent.ts (~860行)                    │   │
│  │      ├─ 13阶段初始化和执行流程                            │   │
│  │      ├─ AsyncGenerator<Message> 流式输出                 │   │
│  │      ├─ MCP服务器初始化                                   │   │
│  │      ├─ 权限隔离和工具过滤                                │   │
│  │      └─ 前台→后台转换支持                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  隔离层                                                  │   │
│  │  ├─ Worktree隔离 — 文件系统级别                          │   │
│  │  ├─ disallowedTools — 三层工具过滤                       │   │
│  │  ├─ 权限隔离 — bubble/dontAsk/bypass                     │   │
│  │  └─ Fork Prompt Cache — 上下文继承优化                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  通信层                                                  │   │
│  │  ├─ 同步: 直接返回结果给父Agent                          │   │
│  │  ├─ 异步: task-notification 通知父Agent                  │   │
│  │  ├─ 前台→后台: canReadOutputFile + outputFile            │   │
│  │  └─ SendMessage: 跨Agent消息路由                         │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
  │
  ▼
子 Agent (独立 query 循环)
```

### 3.2 AgentTool.buildTool — 工具定义

**文件**: `src/tools/AgentTool/AgentTool.tsx` (第196-1387行)

Claude Code 使用 **buildTool模式** 定义AgentTool，这是其独特的工具构建范式：

```typescript
// 输入Schema定义 (第82-155行)
const baseInputSchema = z.object({
  description: z.string(),              // 任务简短描述（3-5词）
  prompt: z.string(),                    // 给agent的任务指令
  subagent_type: z.string().optional(),  // 专用agent类型
  model: z.enum(['sonnet', 'opus', 'haiku']).optional(),
  run_in_background: z.boolean().optional(),
})

const fullInputSchema = z.object({
  ...baseInputSchema.shape,
  name: z.string().optional(),           // Agent名称
  team_name: z.string().optional(),      // 团队名称
  mode: permissionModeSchema().optional(),
  isolation: z.enum(['worktree']).optional(),
  cwd: z.string().optional(),
})
```

**buildTool模式核心特征**：

```
buildTool 模式 vs 传统工具定义:

传统工具:
  ┌─────────────────────────────┐
  │ name: "Agent"               │
  │ description: "..."          │
  │ inputSchema: z.object({...})│
  │ execute: async (input) => {}│
  └─────────────────────────────┘

buildTool 模式:
  ┌─────────────────────────────┐
  │ buildTool(ctx) {            │
  │   // 动态决定:              │
  │   // - lazySchema           │
  │   // - isReadOnly           │
  │   // - 条件性工具暴露       │
  │   return {                  │
  │     name, description,      │
  │     inputSchema,            │
  │     execute                 │
  │   }                         │
  │ }                           │
  └─────────────────────────────┘

优势:
  ├─ lazySchema: 按需计算Schema，减少token消耗
  ├─ isReadOnly: 动态标记只读工具
  └─ 条件性暴露: 根据上下文决定是否暴露工具
```

**6个内置Agent定义**：

| Agent | agentType | 工具 | 模型 | 特殊配置 |
|-------|-----------|------|------|---------|
| General Purpose | `general-purpose` | `['*']` | 默认子agent模型 | 全功能 |
| Explore | `Explore` | 禁止写操作 | ant:inherit, 外:haiku | omitClaudeMd, omitGitStatus |
| Plan | `Plan` | 禁止写操作 | inherit | omitClaudeMd |
| Verification | `verification` | 禁止写操作 | inherit | background=true, color=red |
| Claude Code Guide | `claude-code-guide` | 5个只读工具 | haiku | permissionMode=dontAsk |
| Statusline Setup | `statusline-setup` | `['Read','Edit']` | sonnet | color=orange |

### 3.3 调度决策树

**文件**: `src/tools/AgentTool/AgentTool.tsx` (第239-686行)

Claude Code 的子Agent调度遵循一个7步决策树：

```
AgentTool.call(input)
  │
  ├─ 步骤 1: 团队模式检查
  │   └─ input.team_name && input.name?
  │       ├─ Yes → spawnTeammate() → Swarm 团队成员
  │       └─ No  → 继续步骤 2
  │
  ├─ 步骤 2: Fork 子代理检查
  │   └─ isForkSubagentEnabled()?
  │       ├─ Yes (非Coordinator, 非非交互) → forkSubagent()
  │       │   ├─ 继承父级完整对话上下文
  │       │   ├─ Prompt Cache 共享
  │       │   └─ 权限冒泡到父终端
  │       └─ No → 继续步骤 3
  │
  ├─ 步骤 3: 专用Agent类型匹配
  │   └─ input.subagent_type?
  │       ├─ "Explore" → Explore Agent (只读搜索)
  │       ├─ "Plan" → Plan Agent (架构规划)
  │       ├─ "verification" → Verification Agent (对抗验证)
  │       ├─ "claude-code-guide" → Guide Agent
  │       ├─ "statusline-setup" → Statusline Agent
  │       └─ 自定义类型 → 用户/项目定义的Agent
  │
  ├─ 步骤 4: 后台运行检查
  │   └─ input.run_in_background?
  │       ├─ Yes → 独立AbortController
  │       │   ├─ 返回 {status: 'async_launched', agentId, outputFile}
  │       │   └─ 完成后发送 task-notification
  │       └─ No → 共享父级AbortController
  │
  ├─ 步骤 5: 隔离模式检查
  │   └─ input.isolation === 'worktree'?
  │       ├─ Yes → createAgentWorktree(slug)
  │       │   ├─ git worktree add
  │       │   ├─ post-creation setup
  │       │   └─ 子Agent在独立worktree中运行
  │       └─ No → 共享父级工作目录
  │
  ├─ 步骤 6: 权限模式覆盖
  │   └─ agent定义.permissionMode > 父级?
  │       ├─ bubble → 权限请求冒泡到父终端
  │       ├─ dontAsk → 自动批准只读操作
  │       └─ bypass → 跳过所有权限检查
  │
  └─ 步骤 7: 执行
      └─ runAgent(config) → AsyncGenerator<Message>
```

### 3.4 runAgent() — 13阶段AsyncGenerator执行引擎

**文件**: `src/tools/AgentTool/runAgent.ts` (第248-860行)

```typescript
async function* runAgent(
  config: RunAgentConfig
): AsyncGenerator<Message, void>
```

**完整13阶段执行流程**：

```
runAgent(config) — AsyncGenerator<Message>
  │
  ├─ 阶段一: 初始化 (步骤 1-7)
  │   ├─ 1. 获取 AppState 和权限模式
  │   ├─ 2. 解析模型 (getAgentModel)
  │   ├─ 3. 生成 AgentId
  │   ├─ 4. 注册 Perfetto 追踪
  │   ├─ 5. 处理 fork 上下文消息
  │   ├─ 6. 构建初始消息
  │   └─ 7. 创建文件状态缓存 (cloneFileStateCache)
  │
  ├─ 阶段二: 上下文优化 (步骤 8-10)
  │   ├─ 8. 获取 userContext 和 systemContext
  │   ├─ 9. CLAUDE.md 瘦身 (omitClaudeMd: true 时移除)
  │   └─ 10. gitStatus 瘦身 (omitGitStatus: true 时移除)
  │
  ├─ 阶段三: 权限处理 (步骤 11-14)
  │   ├─ 11. 覆盖权限模式 (agent定义 > 父级)
  │   ├─ 12. 设置 shouldAvoidPermissionPrompts
  │   ├─ 13. 设置 awaitAutomatedChecksBeforeDialog
  │   └─ 14. 工具权限范围限定
  │
  ├─ 阶段四: 工具解析 (步骤 15)
  │   └─ 15. resolveAgentTools — 解析工具池
  │       └─ filterToolsForAgent() 三层过滤
  │
  ├─ 阶段五: 系统提示词 (步骤 16-17)
  │   ├─ 16. getAgentSystemPrompt
  │   └─ 17. enhanceSystemPromptWithEnvDetails
  │
  ├─ 阶段六: AbortController (步骤 18)
  │   ├─ 异步 agent → 独立 AbortController
  │   └─ 同步 agent → 共享父级
  │
  ├─ 阶段七: Hooks (步骤 19)
  │   ├─ SubagentStart hooks
  │   └─ frontmatter hooks (作用域限定)
  │
  ├─ 阶段八: Skills 预加载 (步骤 20)
  │   └─ 并发加载所有有效 skill
  │
  ├─ 阶段九: MCP 服务器 (步骤 21)
  │   └─ 初始化 agent 专用 MCP 服务器
  │
  ├─ 阶段十: 子Agent上下文 (步骤 22)
  │   └─ createSubagentContext (隔离 messages/agentId/readFileState)
  │
  ├─ 阶段十一: 记录和元数据 (步骤 23-24)
  │   ├─ 23. 记录 sidechain transcript
  │   └─ 24. 写入 agent 元数据
  │
  ├─ 阶段十二: 主查询循环 (步骤 25-27)
  │   ├─ 25. 调用 query() (传入消息、系统提示词、工具等)
  │   ├─ 26. 处理流事件 (message_start、attachment、compact_boundary)
  │   └─ 27. 检查 abort
  │
  └─ 阶段十三: 清理 (finally块, 步骤 28-34)
      ├─ 28. 清理 MCP 服务器
      ├─ 29. 清理 session hooks
      ├─ 30. 释放文件状态缓存
      ├─ 31. 释放 transcript 映射
      ├─ 32. 释放 todos
      ├─ 33. 杀死后台 bash 任务
      └─ 34. 清理 MonitorMcp 任务
```

### 3.5 隔离机制

Claude Code 实现了**四层隔离体系**：

```
┌──────────────────────────────────────────────────────────────────┐
│                    四层隔离体系                                    │
│                                                                  │
│  ┌─ 第 1 层: Worktree 隔离 ────────────────────────────────────┐ │
│  │  文件: src/utils/worktree.ts                                │ │
│  │  ├─ git worktree add -B <branch> <path> <base>             │ │
│  │  ├─ 复制 settings.local.json                                │ │
│  │  ├─ 符号链接大目录 (node_modules)                           │ │
│  │  ├─ 安装 commit attribution hook                            │ │
│  │  └─ 清理: 无变更删除 / 有变更保留 / 过期清理                │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ 第 2 层: disallowedTools 三层过滤 ────────────────────────┐ │
│  │  文件: src/tools/AgentTool/agentToolUtils.ts (第70-116行)   │ │
│  │                                                             │ │
│  │  ALL_AGENT_DISALLOWED_TOOLS:                                │ │
│  │    Task, ExitPlanMode, EnterPlanMode, Agent,                │ │
│  │    AskUserQuestion, TaskStop                                │ │
│  │                                                             │ │
│  │  过滤流程:                                                  │ │
│  │    1. 全局禁止列表 (ALL_AGENT_DISALLOWED_TOOLS)             │ │
│  │    2. Agent定义的 disallowedTools                           │ │
│  │    3. ASYNC_AGENT_ALLOWED_TOOLS 白名单 (异步Agent)          │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ 第 3 层: 权限隔离 ───────────────────────────────────────┐ │
│  │  ├─ bubble 模式: 权限请求冒泡到父终端                      │ │
│  │  ├─ dontAsk 模式: 自动批准只读操作                         │ │
│  │  ├─ bypass 模式: 跳过所有权限检查                          │ │
│  │  └─ 异步Agent: shouldAvoidPermissionPrompts=true           │ │
│  │      └─ 默认自动拒绝，除非 bubble 模式                     │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ 第 4 层: Fork Prompt Cache ──────────────────────────────┐ │
│  │  文件: src/tools/AgentTool/forkSubagent.ts                 │ │
│  │  ├─ 继承父级完整对话上下文                                 │ │
│  │  ├─ 字节级相同前缀 → prompt cache 命中                    │ │
│  │  ├─ 递归fork防护: isInForkChild() 双重检查                │ │
│  │  │   ├─ querySource 检查 (抗 autocompact)                 │ │
│  │  │   └─ 消息内容扫描回退                                  │ │
│  │  └─ 与 Coordinator 互斥                                   │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**工具过滤三层机制详解**：

```typescript
// 文件: src/tools/AgentTool/agentToolUtils.ts (第70-116行)

function filterToolsForAgent(
  tools: Tool[],
  agentDef: AgentDefinition,
  isAsync: boolean
): Tool[] {
  // 第 1 层: 全局禁止列表
  const ALL_AGENT_DISALLOWED_TOOLS = [
    'Task',              // 禁止任务管理
    'ExitPlanMode',      // 禁止退出规划模式
    'EnterPlanMode',     // 禁止进入规划模式
    'Agent',             // 禁止递归创建Agent
    'AskUserQuestion',   // 禁止直接向用户提问
    'TaskStop',          // 禁止停止任务
  ]

  // 第 2 层: Agent定义的禁止工具
  // 例如 Explore Agent: AgentTool, FileEditTool, FileWriteTool, NotebookEditTool

  // 第 3 层: 异步Agent白名单 (ASYNC_AGENT_ALLOWED_TOOLS)
  // 异步Agent只能使用白名单中的工具
}
```

### 3.6 父子通信

Claude Code 支持**四种通信模式**，覆盖从简单到复杂的全部场景：

```
┌──────────────────────────────────────────────────────────────────┐
│                    四种通信模式                                    │
│                                                                  │
│  ┌─ 模式 1: 同步直接返回 ─────────────────────────────────────┐ │
│  │  适用: 简单子任务，结果立即可用                              │ │
│  │  流程: 父Agent调用 → 子Agent执行 → 结果直接返回             │ │
│  │  输出: {status: 'completed', prompt, ...agentToolResult}    │ │
│  │  AbortController: 共享父级                                  │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ 模式 2: 异步通知机制 ─────────────────────────────────────┐ │
│  │  适用: 耗时任务，不阻塞父Agent                              │ │
│  │  流程: 父Agent调用 → 立即返回agentId → 后台执行             │ │
│  │       → 完成后发送 task-notification                        │ │
│  │  输出: {status: 'async_launched', agentId, outputFile}      │ │
│  │  AbortController: 独立                                     │ │
│  │                                                             │ │
│  │  task-notification 格式:                                    │ │
│  │  <task-notification>                                        │ │
│  │    <task-id>{agentId}</task-id>                             │ │
│  │    <status>completed|failed|killed</status>                 │ │
│  │    <summary>{状态摘要}</summary>                            │ │
│  │    <result>{最终文本响应}</result>                          │ │
│  │    <usage>                                                  │ │
│  │      <total_tokens>N</total_tokens>                         │ │
│  │      <tool_uses>N</tool_uses>                               │ │
│  │      <duration_ms>N</duration_ms>                           │ │
│  │    </usage>                                                 │ │
│  │  </task-notification>                                       │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ 模式 3: 前台→后台转换 ───────────────────────────────────┐ │
│  │  文件: AgentTool.tsx (第868-1052行)                         │ │
│  │  适用: 任务开始时同步，运行时间过长后转为后台               │ │
│  │  流程: 同步执行 → 超时阈值 → 转为后台 → outputFile         │ │
│  │  触发: canReadOutputFile + outputFile 路径                  │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ 模式 4: SendMessage 路由 ────────────────────────────────┐ │
│  │  文件: src/tools/SendMessageTool/                          │ │
│  │  适用: Swarm 团队成员间通信                                 │ │
│  │  路由优先级:                                                │ │
│  │    1. UDS Socket (uds:<path>) → Unix Domain Socket         │ │
│  │    2. Bridge (bridge:<session>) → 跨机器通信               │ │
│  │    3. 已注册子Agent → 直接投递或自动恢复                    │ │
│  │    4. 广播 (to: "*") → 遍历成员逐个写入邮箱                │ │
│  │    5. 团队 mailbox → writeToMailbox()                      │ │
│  │                                                             │ │
│  │  结构化消息类型:                                            │ │
│  │    shutdown_request/response, plan_approval,                │ │
│  │    permission_request/response, idle_notification,          │ │
│  │    team_permission_update, mode_set_request                 │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 3.7 agentMemory — 三级记忆作用域

Claude Code 的子Agent支持**三级记忆作用域**，通过 `AgentMemoryScope` 控制：

```
┌──────────────────────────────────────────────────────────────────┐
│                    三级记忆作用域                                  │
│                                                                  │
│  ┌─ user 级 ──────────────────────────────────────────────────┐ │
│  │  范围: ~/.claude/ (用户全局)                                │ │
│  │  持久化: 跨项目、跨会话                                     │ │
│  │  用途: 用户偏好、通用知识                                   │ │
│  │  适合: 需要长期记忆的Agent                                  │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ project 级 ───────────────────────────────────────────────┐ │
│  │  范围: .claude/ (项目目录)                                  │ │
│  │  持久化: 跨会话，限当前项目                                 │ │
│  │  用途: 项目上下文、代码库知识                               │ │
│  │  适合: 项目专用Agent                                       │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  ┌─ local 级 ────────────────────────────────────────────────┐ │
│  │  范围: 当前Agent实例                                       │ │
│  │  持久化: 仅当前会话                                       │ │
│  │  用途: 临时上下文、任务状态                                 │ │
│  │  适合: 一次性子任务Agent                                   │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  记忆加载流程:                                                   │
│  loadMemoryPrompt(scope)                                         │
│    ├─ 扫描对应范围的 MEMORY.md 和主题文件                       │
│    ├─ findRelevantMemories() — LLM智能选择相关记忆             │
│    ├─ 注入到系统提示词中                                        │
│    └─ 新鲜度警告: 标记过时记忆                                 │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 4. 核心对比

### 4.1 功能对比表

| 维度 | Hermes Agent | Claude Code |
|------|-------------|-------------|
| **子Agent创建方式** | `delegate_task()` 工具调用 | `AgentTool.call()` + buildTool模式 |
| **并发模型** | ThreadPoolExecutor 线程池 | AsyncGenerator 异步管道 |
| **递归深度** | MAX_DEPTH 硬限制 [1,3] | 无硬限制 (Feature Gate控制) |
| **角色系统** | leaf / orchestrator 二元角色 | 6个内置Agent + 自定义Agent |
| **工具隔离** | 5个禁止工具 (DELEGATE_BLOCKED_TOOLS) | 三层过滤 (全局+Agent定义+白名单) |
| **文件隔离** | 无 (共享文件系统) | Worktree (git worktree隔离) |
| **凭证隔离** | 子Agent无API Key | 继承父级API Key |
| **上下文继承** | 全新对话历史 | Fork继承 + Prompt Cache共享 |
| **通信方式** | 7种DelegateEvent进度事件 | 4种模式 (同步/异步/转换/SendMessage) |
| **超时控制** | DEFAULT_CHILD_TIMEOUT=300s + 心跳30s | maxTurns + AbortController |
| **记忆系统** | 禁止子Agent写入共享记忆 | 三级作用域 (user/project/local) |
| **进度反馈** | thinking/tool_call/tool_result/text/error/complete/heartbeat | 流式消息 + task-notification |
| **批量执行** | _run_batch_children() + as_completed | 多个AgentTool并发调用 |
| **团队协作** | 无 | Swarm (tmux/iTerm2/in-process) |
| **协调器模式** | orchestrator角色 (简单) | Coordinator (4阶段工作流) |
| **自定义Agent** | 无 | ~/.claude/agents/*.md |

### 4.2 隔离策略对比

| 隔离维度 | Hermes Agent | Claude Code |
|---------|-------------|-------------|
| **上下文隔离** | 全新对话历史，完全隔离 | Fork继承父级上下文 + 独立上下文 |
| **文件系统隔离** | 无隔离，共享父级工作目录 | Worktree (git worktree add) |
| **工具隔离** | 5个禁止工具列表 | 三层过滤 (全局禁止 + Agent定义 + 白名单) |
| **凭证隔离** | 子Agent不继承API Key | 继承父级API Key |
| **权限隔离** | 无显式权限模式 | bubble/dontAsk/bypass 三种模式 |
| **进程隔离** | 线程级 (ThreadPoolExecutor) | 同进程上下文隔离 / tmux进程隔离 |
| **记忆隔离** | 禁止写入共享记忆 | 三级作用域控制 |
| **通信隔离** | 事件回调单向 | SendMessage双向路由 |

### 4.3 并发模型对比

```
Hermes Agent — ThreadPoolExecutor
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  父 Agent (主线程)                                       │
│  │                                                      │
│  ├─ delegate_task(task_1) ──┐                           │
│  ├─ delegate_task(task_2) ──┤                           │
│  ├─ delegate_task(task_3) ──┤                           │
│  │                          ▼                           │
│  │              ThreadPoolExecutor                       │
│  │              ┌──────────────────┐                    │
│  │              │ Thread-1: task_1 │                    │
│  │              │ Thread-2: task_2 │                    │
│  │              │ Thread-3: task_3 │                    │
│  │              └──────────────────┘                    │
│  │                          │                           │
│  │              as_completed() 收集                     │
│  │                          │                           │
│  │              ┌──────────────────┐                    │
│  │              │ 心跳: 每30s检查  │                    │
│  │              │ 超时: 300s       │                    │
│  │              └──────────────────┘                    │
│  │                                                      │
│  └─ 汇总结果                                            │
│                                                         │
│  特点:                                                   │
│  ├─ 真正的并行执行 (多线程)                               │
│  ├─ max_concurrent_children 控制并发数                   │
│  └─ as_completed() 先完成先处理                          │
│                                                         │
└─────────────────────────────────────────────────────────┘

Claude Code — AsyncGenerator 管道
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  父 Agent (AsyncGenerator)                               │
│  │                                                      │
│  ├─ AgentTool.call(task_1) ──┐                          │
│  ├─ AgentTool.call(task_2) ──┤  (await Promise.all)     │
│  ├─ AgentTool.call(task_3) ──┤                          │
│  │                          ▼                           │
│  │              Event Loop                            │
│  │              ┌──────────────────┐                    │
│  │              │ async task_1     │                    │
│  │              │ async task_2     │                    │
│  │              │ async task_3     │                    │
│  │              └──────────────────┘                    │
│  │                          │                           │
│  │              for await (message)                     │
│  │                          │                           │
│  │              ┌──────────────────┐                    │
│  │              │ 流式消息实时消费  │                    │
│  │              │ AbortController  │                    │
│  │              └──────────────────┘                    │
│  │                                                      │
│  └─ 汇总结果                                            │
│                                                         │
│  特点:                                                   │
│  ├─ 协程并发 (单线程, 非阻塞)                            │
│  ├─ 原生流式输出 (AsyncGenerator)                        │
│  └─ AbortController 精细取消                             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

| 并发特性 | Hermes Agent | Claude Code |
|---------|-------------|-------------|
| 执行模型 | 多线程 (ThreadPoolExecutor) | 协程 (async/await) |
| 并发控制 | max_concurrent_children | 无显式限制 |
| 结果收集 | as_completed() (先完成先处理) | for await (流式消费) |
| 取消机制 | future.cancel() | AbortController.abort() |
| 流式支持 | 回调函数模拟 | AsyncGenerator 原生 |
| 资源开销 | 线程栈 (~8MB/线程) | 协程 (~KB/协程) |

---

## 5. 关键设计差异

### 5.1 递归深度控制

```
Hermes Agent — 硬限制 [1,3]
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  MAX_DEPTH = 1 (默认)                                   │
│  ┌──────────────────────────────────────────────┐       │
│  │  根 Agent (orchestrator)                     │       │
│  │    └─ 子 Agent (leaf) ← 到此为止             │       │
│  │        └─ delegate_task 被禁止!              │       │
│  └──────────────────────────────────────────────┘       │
│                                                         │
│  MAX_DEPTH = 3 (最大)                                   │
│  ┌──────────────────────────────────────────────┐       │
│  │  根 Agent (orchestrator)                     │       │
│  │    └─ 子 Agent (orchestrator)                │       │
│  │        └─ 孙 Agent (orchestrator)            │       │
│  │            └─ 曾孙 Agent (leaf) ← 硬上限     │       │
│  └──────────────────────────────────────────────┘       │
│                                                         │
│  特点:                                                   │
│  ├─ 简单明确，易于理解和预测                              │
│  ├─ 硬上限防止资源耗尽                                   │
│  └─ 通过 _get_max_spawn_depth() 配置                    │
│                                                         │
└─────────────────────────────────────────────────────────┘

Claude Code — Feature Gate 控制
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  无硬限制，通过多层机制控制:                              │
│                                                         │
│  1. Fork 递归防护:                                       │
│     └─ isInForkChild() 双重检查                          │
│         ├─ querySource 检查 (抗 autocompact)             │
│         └─ 消息内容扫描回退 (<fork-boilerplate>)         │
│                                                         │
│  2. Agent 递归限制:                                      │
│     └─ ALL_AGENT_DISALLOWED_TOOLS 包含 'Agent'          │
│         └─ 子Agent无法再创建子Agent                       │
│                                                         │
│  3. Teammate 嵌套限制:                                   │
│     └─ isTeammate() && teamName && name → 抛出错误       │
│         └─ Teammate不能生成Teammate                      │
│                                                         │
│  4. Coordinator 互斥:                                    │
│     └─ isForkSubagentEnabled() 检查                      │
│         └─ Coordinator模式下禁用Fork                     │
│                                                         │
│  5. Feature Gate:                                        │
│     └─ FORK_SUBAGENT / COORDINATOR_MODE /               │
│         BUILTIN_EXPLORE_PLAN_AGENTS / VERIFICATION_AGENT │
│                                                         │
│  特点:                                                   │
│  ├─ 灵活，按功能开关控制                                  │
│  ├─ 多层防护，但无统一深度计数器                          │
│  └─ 依赖Feature Flag和运行时检查                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 5.2 凭证隔离

```
Hermes Agent — 子Agent无API Key
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  父 Agent                                               │
│  ├─ api_key: "sk-ant-xxx..."                            │
│  ├─ base_url: "https://api.anthropic.com"               │
│  │                                                      │
│  └─ delegate_task(...)                                  │
│      │                                                  │
│      ▼                                                  │
│  子 Agent                                               │
│  ├─ api_key: None (不继承!)                              │
│  ├─ base_url: 继承父Agent                               │
│  ├─ 使用独立凭证池 (如果配置)                            │
│  │                                                      │
│  优势:                                                   │
│  ├─ 安全: 子Agent无法消耗父Agent的API配额                │
│  ├─ 隔离: 子Agent的API错误不影响父Agent                  │
│  └─ 灵活: 可为子Agent配置不同Provider                    │
│                                                         │
│  劣势:                                                   │
│  ├─ 需要额外配置凭证池                                   │
│  └─ 子Agent默认无API访问权限                             │
│                                                         │
└─────────────────────────────────────────────────────────┘

Claude Code — 继承父级凭证
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  父 Agent                                               │
│  ├─ API Key: 通过Anthropic SDK管理                      │
│  ├─ model: "claude-sonnet-4-20250514"                   │
│  │                                                      │
│  └─ AgentTool.call(...)                                 │
│      │                                                  │
│      ▼                                                  │
│  子 Agent                                               │
│  ├─ API Key: 继承父级 (同一SDK实例)                     │
│  ├─ model: 可覆盖 (sonnet/opus/haiku/inherit)           │
│  │                                                      │
│  优势:                                                   │
│  ├─ 简单: 无需额外配置                                   │
│  ├─ 统一: 所有Agent使用同一认证                          │
│  └─ 便捷: 子Agent开箱即用                                │
│                                                         │
│  劣势:                                                   │
│  ├─ 子Agent消耗父Agent的API配额                          │
│  └─ 子Agent的API错误可能影响父Agent                      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 5.3 上下文继承

```
Hermes Agent — 全新对话历史
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  父 Agent 对话:                                         │
│  [user] "帮我重构认证模块"                               │
│  [assistant] "好的，让我先分析代码..."                    │
│  [tool_use] Read(auth.py)                               │
│  [tool_result] "class Auth: ..."                        │
│                                                         │
│  delegate_task("分析密码加密逻辑")                       │
│      │                                                  │
│      ▼                                                  │
│  子 Agent 对话 (全新!):                                  │
│  [system] "你是子Agent，任务: 分析密码加密逻辑..."       │
│  [user] "分析密码加密逻辑"                               │
│  [assistant] "让我先找到相关代码..."                      │
│  [tool_use] Grep("encrypt|hash|bcrypt")                 │
│  ...                                                    │
│                                                         │
│  特点:                                                   │
│  ├─ 完全隔离: 子Agent看不到父Agent的对话历史             │
│  ├─ 无缓存: 每次从头开始，无prompt cache优势             │
│  └─ 自包含: 子Agent需要自行发现上下文                    │
│                                                         │
└─────────────────────────────────────────────────────────┘

Claude Code — Fork继承 + Prompt Cache共享
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  父 Agent 对话:                                         │
│  [user] "帮我重构认证模块"                               │
│  [assistant] "好的，让我先分析代码..."                    │
│  [tool_use] Read(auth.py), Read(user.py), Grep(...)     │
│  [tool_result] ...                                      │
│                                                         │
│  forkSubagent("分析密码加密逻辑")                        │
│      │                                                  │
│      ▼                                                  │
│  Fork 子Agent 对话 (继承!):                              │
│  [user] "帮我重构认证模块"          ← 完全相同           │
│  [assistant] "好的..." + tool_use   ← 完全相同           │
│  [tool_result] (占位符结果...)      ← 占位符             │
│  [user] "请分析密码加密逻辑"       ← 新指令             │
│            ↑                                            │
│            字节级相同前缀 → prompt cache 命中!            │
│            只有最后的 directive 不同                      │
│                                                         │
│  特点:                                                   │
│  ├─ 继承上下文: 子Agent看到父Agent的完整历史             │
│  ├─ Cache共享: 字节级相同前缀，最大化cache命中           │
│  ├─ 高效: 减少重复token消耗                              │
│  └─ 递归防护: isInForkChild() 防止无限fork               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**上下文继承策略对比**：

| 维度 | Hermes Agent (全新对话) | Claude Code (Fork继承) |
|------|----------------------|----------------------|
| 上下文可见性 | 子Agent看不到父Agent历史 | 子Agent继承父Agent完整历史 |
| Token效率 | 低 (每次从头开始) | 高 (prompt cache共享) |
| 隔离程度 | 完全隔离 | 逻辑隔离 (共享前缀) |
| 信息泄漏风险 | 无 | 低 (子Agent可看到父Agent历史) |
| 适用场景 | 独立子任务 | 需要父Agent上下文的子任务 |

---

## 6. 附录：关键源码文件索引

### 6.1 Hermes Agent

| 文件 | 行数 | 功能 |
|------|------|------|
| `tools/delegate_tool.py` | ~1,672 | 子Agent编排核心：委托、构建、执行、通信 |
| `run_agent.py` | ~11,988 | AIAgent核心类，子Agent实例化基础 |

**`tools/delegate_tool.py` 关键行号索引**：

| 行号 | 内容 | 说明 |
|------|------|------|
| 35-41 | `DELEGATE_BLOCKED_TOOLS` | 5个禁止工具列表 |
| 69-83 | `_normalize_role()` | leaf/orchestrator角色规范化 |
| 86-112 | `_get_max_concurrent_children()` | 并发数配置读取 |
| 115-137 | `_get_child_timeout()` | 子Agent超时配置 |
| 140-172 | `_get_max_spawn_depth()` | 深度限制配置 [1,3] |
| 175-189 | `_get_orchestrator_enabled()` | 编排器开关 |
| 203-221 | `DelegateEvent` | 7种进度事件类型 |
| 239-300 | `_build_child_system_prompt()` | 子Agent系统提示构建 |

**关键常量**：

| 常量 | 值 | 说明 |
|------|-----|------|
| `DEFAULT_MAX_ITERATIONS` | 50 | 子Agent最大迭代次数 |
| `DEFAULT_CHILD_TIMEOUT` | 300 | 子Agent默认超时(秒) |
| `_HEARTBEAT_INTERVAL` | 30 | 心跳检测间隔(秒) |

### 6.2 Claude Code

| 文件 | 行数 | 功能 |
|------|------|------|
| `src/tools/AgentTool/AgentTool.tsx` | ~1,387 | AgentTool主入口：buildTool模式、调度决策树、Worktree隔离、前台→后台转换 |
| `src/tools/AgentTool/runAgent.ts` | ~860 | Agent运行器：13阶段AsyncGenerator执行引擎 |
| `src/tools/AgentTool/agentToolUtils.ts` | ~116 | 工具过滤：三层过滤机制 |
| `src/tools/AgentTool/forkSubagent.ts` | ~80 | Fork子代理：上下文继承、Prompt Cache共享、递归防护 |
| `src/tools/AgentTool/built-in/` | — | 6个内置Agent定义 |
| `src/constants/tools.ts` | — | 禁止工具常量 |
| `src/utils/worktree.ts` | — | Worktree管理：创建、清理、验证 |
| `src/tools/SendMessageTool/` | — | Agent间消息通信 |
| `src/coordinator/coordinatorMode.ts` | — | Coordinator协调器模式 |
| `src/utils/swarm/` | 10+文件 | Swarm团队协作系统 |

**`src/tools/AgentTool/AgentTool.tsx` 关键行号索引**：

| 行号 | 内容 | 说明 |
|------|------|------|
| 82-155 | `baseInputSchema` + `fullInputSchema` | 输入Schema定义 |
| 196-1387 | `buildTool()` | buildTool模式主逻辑 |
| 239-686 | 调度决策树 | team→fork→专用Agent→默认 |
| 582-685 | Worktree隔离 | 创建和管理Worktree |
| 868-1052 | 前台→后台转换 | 同步转异步执行 |

**`src/tools/AgentTool/agentToolUtils.ts` 关键行号索引**：

| 行号 | 内容 | 说明 |
|------|------|------|
| 70-116 | `filterToolsForAgent()` | 三层工具过滤 |

**`src/tools/AgentTool/forkSubagent.ts` 关键定义**：

| 内容 | 说明 |
|------|------|
| `FORK_AGENT` | Fork子代理定义: tools=['*'], model='inherit', permissionMode='bubble' |
| `isInForkChild()` | 递归fork防护: querySource检查 + 消息扫描回退 |
| `isForkSubagentEnabled()` | Feature Gate检查: FORK_SUBAGENT + 非Coordinator + 非非交互 |

### 6.3 核心文件规模总览

```
Hermes Agent 子Agent编排              Claude Code 子Agent编排
────────────────────                 ────────────────────
delegate_tool.py          1,672      AgentTool.tsx        ~1,387
                                      runAgent.ts           ~860
                                      agentToolUtils.ts     ~116
                                      forkSubagent.ts        ~80
────────────────────                 ────────────────────
合计                      1,672      合计               ~2,443

生态扩展:                                        生态扩展:
(无额外生态文件)                                Swarm (10+文件)
                                                Coordinator
                                                SendMessage
                                                Task 系统
                                                Worktree
                                                生态总计: ~5,000+
```

---

*本文档基于 Hermes Agent (`tools/delegate_tool.py`) 与 Claude Code (`src/tools/AgentTool/`) 源码的深度对比分析生成。*
