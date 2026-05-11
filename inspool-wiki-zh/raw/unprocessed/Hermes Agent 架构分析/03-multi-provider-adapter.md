---
processing_status: pending_review
processed_into: ../wiki/sources/Claude_Code_vs_Hermes_Agent_工具系统与多模型适配.md
---

# 多 Provider 适配机制深度分析：Claude Code vs Hermes Agent

> 基于两个项目的源码级对比分析 — Provider 抽象、传输协议、模型路由与降级策略

---

## 目录

1. [项目概览](#1-项目概览)
2. [Provider 接口与抽象定义](#2-provider-接口与抽象定义)
3. [支持的 Provider 全景](#3-支持的-provider-全景)
4. [模型选择与切换逻辑](#4-模型选择与切换逻辑)
5. [流式响应处理](#5-流式响应处理)
6. [Token 计数与费用预算](#6-token-计数与费用预算)
7. [错误处理与模型降级](#7-错误处理与模型降级)
8. [辅助模型路由](#8-辅助模型路由)
9. [核心对比总结](#9-核心对比总结)
10. [附录](#附录)

---

## 1. 项目概览

### 1.1 设计哲学差异

Claude Code 和 Hermes Agent 在 Provider 适配上代表了两种截然不同的工程哲学：

- **Claude Code**：Anthropic 官方工具，采用"**零抽象、直接 SDK 调用**"策略。所有 Provider 均遵循 Anthropic 协议，通过环境变量切换后端，无需额外适配层。
- **Hermes Agent**：开源多模型 Agent，采用"**抽象基类 + 注册表**"策略。通过 `ProviderTransport` ABC 统一 4 种传输协议，支持 20+ Provider 和 200+ 模型。

### 1.2 全景对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| Provider 数量 | 4（均为 Anthropic 协议） | 20+（4 种协议） |
| 抽象层 | 无（直接 SDK 调用） | ProviderTransport ABC + 注册表 |
| 模型范围 | 仅 Claude 系列 | Claude / GPT / Gemini / DeepSeek / Qwen / Llama / Grok / Kimi / GLM / MiniMax / Nova 等 |
| 流式实现 | 1 种（Anthropic SDK stream） | 4 种（chat_completions / anthropic_messages / codex_responses / bedrock_converse） |
| Token 计数 | API 级精确（countTokens） | 粗略估算（~4 chars/token） |
| 费用数据源 | 硬编码分层定价 | 多源动态（OpenRouter API + models.dev + 官方文档 + 端点查询） |

### 1.3 架构总览

```
┌──────────────────────────────────────────────────────────────────┐
│                     Claude Code 架构                              │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    应用层（Agent/Tool）                      │  │
│  └──────────────────────────┬─────────────────────────────────┘  │
│                             │ 直接调用                            │
│  ┌──────────────────────────▼─────────────────────────────────┐  │
│  │              @anthropic-ai/sdk                              │  │
│  │  ┌──────────┬──────────┬──────────┬──────────┐             │  │
│  │  │firstParty│ Bedrock  │ Vertex   │ Foundry  │             │  │
│  │  └──────────┴──────────┴──────────┴──────────┘             │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  特点: 零抽象层，环境变量切换，仅 Anthropic 协议                  │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                     Hermes Agent 架构                             │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    应用层（Agent/Tool）                      │  │
│  └──────────────────────────┬─────────────────────────────────┘  │
│                             │ 统一接口                            │
│  ┌──────────────────────────▼─────────────────────────────────┐  │
│  │              ProviderTransport ABC                          │  │
│  │  convert_messages() │ convert_tools() │ build_kwargs()     │  │
│  │  normalize_response()                                       │  │
│  └────┬──────────┬──────────┬──────────┬──────────┬───────────┘  │
│       │          │          │          │          │               │
│  ┌────▼───┐ ┌───▼────┐ ┌──▼─────┐ ┌──▼──────┐ ┌▼──────────┐   │
│  │ChatComp│ │Anthropi│ │Responses│ │Bedrock  │ │自定义...  │   │
│  │Transpt │ │cTranspt│ │ApiTransp│ │Transpt  │ │           │   │
│  │~16个   │ │~4个    │ │~3个     │ │~1个     │ │           │   │
│  └────────┘ └────────┘ └─────────┘ └─────────┘ └───────────┘   │
│                                                                  │
│  特点: ABC 抽象 + 注册表自动发现，4 种传输协议，20+ Provider      │
└──────────────────────────────────────────────────────────────────┘
```

---

## 2. Provider 接口与抽象定义

### 2.1 Claude Code：无抽象层

Claude Code 不定义任何 Provider 接口或抽象基类，直接使用 `@anthropic-ai/sdk` 的 TypeScript 类型。Provider 切换通过环境变量实现：

```typescript
// Claude Code 的 Provider 类型定义（联合类型，非接口）
type APIProvider = 'firstParty' | 'bedrock' | 'vertex' | 'foundry';

// 通过环境变量确定 Provider
function getAPIProvider(): APIProvider {
  if (process.env.CLAUDE_CODE_USE_BEDROCK) return 'bedrock';
  if (process.env.CLAUDE_CODE_USE_VERTEX) return 'vertex';
  if (process.env.CLAUDE_CODE_USE_FOUNDRY) return 'foundry';
  return 'firstParty';
}
```

**关键设计决策**：由于 4 个 Provider 均实现 Anthropic Messages API（或其兼容变体），SDK 调用方式完全一致，因此无需抽象层。差异仅在：
- API 端点 URL
- 认证方式（API Key / AWS SigV4 / Google OAuth）
- 模型 ID 命名空间

```typescript
// 模型 ID 在不同 Provider 下的映射
const CLAUDE_SONNET_4_6_CONFIG = {
  firstParty: 'claude-sonnet-4-6',
  bedrock: 'us.anthropic.claude-sonnet-4-6-v1:0',
  vertex: 'claude-sonnet-4-6@20250527',
  foundry: 'claude-sonnet-4-6',
};
```

### 2.2 Hermes Agent：ProviderTransport 抽象基类

Hermes Agent 定义了完整的抽象层，核心位于 `agent/transports/base.py`：

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from typing import Any, Optional

@dataclass
class NormalizedResponse:
    """统一的响应格式，屏蔽各 Provider 的差异"""
    content: str                          # 文本内容
    tool_calls: list[dict]                # 工具调用列表
    finish_reason: str                    # 完成原因（stop/tool_use/max_tokens）
    reasoning: Optional[str] = None       # 推理内容（thinking models）
    usage: dict = field(default_factory=dict)  # Token 使用量
    provider_data: dict = field(default_factory=dict)  # Provider 特有数据


class ProviderTransport(ABC):
    """Provider 传输层抽象基类"""

    api_mode: str  # 标识传输协议类型

    @abstractmethod
    def convert_messages(self, messages: list[dict]) -> list[dict]:
        """将统一消息格式转换为 Provider 特定格式"""
        ...

    @abstractmethod
    def convert_tools(self, tools: list[dict]) -> list[dict]:
        """将统一工具定义转换为 Provider 特定格式"""
        ...

    @abstractmethod
    def build_kwargs(self, request: dict) -> dict:
        """构建 Provider 特定的 API 请求参数"""
        ...

    @abstractmethod
    def normalize_response(self, raw_response: Any) -> NormalizedResponse:
        """将 Provider 原始响应转换为统一格式"""
        ...
```

**设计优势**：
- `NormalizedResponse` 数据类提供统一的响应视图，上层代码无需关心 Provider 差异
- `convert_*` 系列方法实现双向适配（请求/响应）
- `api_mode` 字段标识传输协议类型，用于路由决策

### 2.3 抽象层对比

```
┌─────────────────────────────────────────────────────────────┐
│                    抽象层对比                                 │
│                                                             │
│  Claude Code:                                               │
│  ┌─────────┐     ┌──────────────────┐     ┌──────────┐     │
│  │ 应用层  │────▶│ @anthropic-ai/sdk│────▶│ Anthropic│     │
│  └─────────┘     │  (直接调用)       │     │ API      │     │
│                  └──────────────────┘     └──────────┘     │
│                  无中间抽象层，耦合度高但实现简单              │
│                                                             │
│  Hermes Agent:                                              │
│  ┌─────────┐     ┌──────────────────┐     ┌──────────┐     │
│  │ 应用层  │────▶│ProviderTransport │────▶│ Provider │     │
│  └─────────┘     │  ABC (抽象层)     │     │   API    │     │
│                  │  - convert_msgs  │     └──────────┘     │
│                  │  - convert_tools │                       │
│                  │  - normalize_rsp │     ┌──────────┐     │
│                  └──────────────────┘────▶│ Provider │     │
│                                            │   API    │     │
│                                            └──────────┘     │
│                  有中间抽象层，解耦但复杂度高                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. 支持的 Provider 全景

### 3.1 Claude Code：4 个 Provider

Claude Code 仅支持 Anthropic 生态内的 4 个 Provider，全部遵循 Anthropic Messages API 协议：

| Provider | 环境变量 | 认证方式 | 模型 ID 示例 |
|----------|---------|---------|-------------|
| `firstParty` | （默认） | Anthropic API Key | `claude-sonnet-4-6` |
| `bedrock` | `CLAUDE_CODE_USE_BEDROCK` | AWS SigV4 | `us.anthropic.claude-sonnet-4-6-v1:0` |
| `vertex` | `CLAUDE_CODE_USE_VERTEX` | Google OAuth | `claude-sonnet-4-6@20250527` |
| `foundry` | `CLAUDE_CODE_USE_FOUNDRY` | 内部认证 | `claude-sonnet-4-6` |

```typescript
// Claude Code 的模型配置映射
const MODEL_CONFIGS = {
  'claude-sonnet-4-6': {
    firstParty: { model: 'claude-sonnet-4-6' },
    bedrock:    { model: 'us.anthropic.claude-sonnet-4-6-v1:0' },
    vertex:     { model: 'claude-sonnet-4-6@20250527' },
    foundry:    { model: 'claude-sonnet-4-6' },
  },
  'claude-opus-4': {
    firstParty: { model: 'claude-opus-4' },
    bedrock:    { model: 'us.anthropic.claude-opus-4-v1:0' },
    vertex:     { model: 'claude-opus-4@20250515' },
    foundry:    { model: 'claude-opus-4' },
  },
  // ...
};
```

### 3.2 Hermes Agent：20+ Provider，4 种传输协议

Hermes Agent 通过 4 种传输协议覆盖 20+ Provider：

#### 3.2.1 传输协议与 Provider 映射

```
┌──────────────────────────────────────────────────────────────────┐
│                    传输协议与 Provider 映射                        │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ chat_completions (ChatCompletionsTransport)                │  │
│  │ OpenAI 兼容协议，覆盖最广泛的 Provider                      │  │
│  │                                                            │  │
│  │  OpenRouter │ Nous │ DeepSeek │ Qwen │ Kimi │ NVIDIA      │  │
│  │  xAI        │ Ollama│ Vercel  │ OpenCode │ ...            │  │
│  │  (~16 个 Provider)                                         │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ anthropic_messages (AnthropicTransport)                    │  │
│  │ Anthropic 原生协议                                         │  │
│  │                                                            │  │
│  │  Anthropic │ MiniMax │ MiniMax-CN │ Kimi(/coding)          │  │
│  │  (~4 个 Provider)                                          │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ codex_responses (ResponsesApiTransport)                    │  │
│  │ OpenAI Responses API 协议                                  │  │
│  │                                                            │  │
│  │  OpenAI Codex │ xAI │ GitHub Copilot                       │  │
│  │  (~3 个 Provider)                                          │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ bedrock_converse (BedrockTransport)                        │  │
│  │ AWS Bedrock Converse API 协议                              │  │
│  │                                                            │  │
│  │  AWS Bedrock（非 Claude 模型，如 Llama/Mistral）            │  │
│  │  (~1 个 Provider)                                          │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

#### 3.2.2 HERMES_OVERLAYS 注册表

```python
# Hermes Agent 的 Provider 注册表
HERMES_OVERLAYS = {
    'openrouter',          # OpenRouter 聚合平台
    'nous',                # Nous Research
    'openai-codex',        # OpenAI Codex
    'anthropic',           # Anthropic 直连
    'copilot-acp',         # GitHub Copilot
    'google-gemini-cli',   # Google Gemini CLI
    'xai',                 # xAI (Grok)
    'bedrock',             # AWS Bedrock
    'deepseek',            # DeepSeek
    'minimax',             # MiniMax
    'zai',                 # 智谱 AI (GLM)
    'kimi-for-coding',     # Kimi (Moonshot)
    'alibaba',             # 阿里云 (Qwen)
    'nvidia',              # NVIDIA NIM
    'ollama-cloud',        # Ollama Cloud
    'arcee',               # Arcee AI
    'xiaomi',              # 小米
    'vercel',              # Vercel AI
    'opencode',            # OpenCode
    'huggingface',         # Hugging Face
}
```

#### 3.2.3 自动发现机制

```python
# 传输模块自动发现
def _discover_transports() -> dict[str, type[ProviderTransport]]:
    """
    扫描 transports/ 目录，自动导入所有传输模块。
    每个模块底部调用 register_transport() 注册自身。
    """
    transports = {}
    transport_dir = Path(__file__).parent / 'transports'

    for module_file in transport_dir.glob('*.py'):
        if module_file.name.startswith('_'):
            continue
        module_name = f"agent.transports.{module_file.stem}"
        importlib.import_module(module_name)
        # 模块导入时执行 register_transport()，填充全局注册表

    return transports


# 各传输模块底部的注册调用示例
# transports/chat_completions.py
register_transport('chat_completions', ChatCompletionsTransport)

# transports/anthropic_messages.py
register_transport('anthropic_messages', AnthropicTransport)

# transports/bedrock_converse.py
register_transport('bedrock_converse', BedrockTransport)

# transports/codex_responses.py
register_transport('codex_responses', ResponsesApiTransport)
```

### 3.3 Provider 覆盖范围对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| Provider 总数 | 4 | 20+ |
| 传输协议数 | 1（Anthropic Messages） | 4 |
| 模型厂商 | Anthropic | Anthropic / OpenAI / Google / Meta / Mistral / DeepSeek / 阿里 / 智谱 / MiniMax / Moonshot / xAI / NVIDIA 等 |
| 可用模型数 | ~10 | 200+ |
| 自定义 Provider | 不支持 | `custom_providers` 配置 |
| Provider 发现 | 硬编码 | 自动发现 + 注册表 |

---

## 4. 模型选择与切换逻辑

### 4.1 Claude Code：基于订阅等级的简单路由

Claude Code 的模型选择逻辑相对简单，核心基于用户的订阅等级：

```
┌─────────────────────────────────────────────────────────────┐
│              Claude Code 模型选择优先级                       │
│                                                             │
│  优先级 1: 会话内 /model 命令                                │
│      │                                                      │
│      ▼                                                      │
│  优先级 2: --model 命令行标志                                 │
│      │                                                      │
│      ▼                                                      │
│  优先级 3: ANTHROPIC_MODEL 环境变量                           │
│      │                                                      │
│      ▼                                                      │
│  优先级 4: settings.model 配置                               │
│      │                                                      │
│      ▼                                                      │
│  优先级 5: 内置默认值（基于订阅等级）                          │
│      ├─ ANT 订阅 → Claude Opus                              │
│      ├─ Max 订阅 → Claude Opus                              │
│      └─ 其他订阅 → Claude Sonnet                            │
└─────────────────────────────────────────────────────────────┘
```

```typescript
// Claude Code 的默认模型选择
function getDefaultModel(subscription: SubscriptionTier): string {
  switch (subscription) {
    case 'ant':   return 'claude-opus-4';
    case 'max':   return 'claude-opus-4';
    default:      return 'claude-sonnet-4-6';
  }
}

// 不支持非 Anthropic 模型
// 模型 ID 必须在 MODEL_CONFIGS 中存在
```

### 4.2 Hermes Agent：多级解析链

Hermes Agent 的模型解析是一个 7 级链式过程，支持别名、聚合器搜索、自动检测等高级功能：

```
┌─────────────────────────────────────────────────────────────┐
│            Hermes Agent 模型解析链（7 级）                    │
│                                                             │
│  输入: model="sonnet", provider=None, base_url=None          │
│      │                                                      │
│      ▼                                                      │
│  ① DIRECT_ALIASES                                           │
│     精确匹配: model + provider + base_url 组合               │
│     例: "anthropic/claude-sonnet-4-6" + api_key             │
│      │ 未命中                                                │
│      ▼                                                      │
│  ② MODEL_ALIASES                                            │
│     别名展开: "sonnet" → "anthropic/claude-sonnet-4-6"      │
│                "gpt5" → "openai/gpt-5"                      │
│                "deepseek" → "deepseek/deepseek-chat"        │
│      │ 未命中                                                │
│      ▼                                                      │
│  ③ 聚合器目录搜索                                            │
│     OpenRouter vendor/model 格式: "anthropic/claude-sonnet"  │
│     查询聚合器的模型目录 API                                  │
│      │ 未命中                                                │
│      ▼                                                      │
│  ④ detect_provider_for_model()                              │
│     基于模型名称模式自动检测 Provider                        │
│     例: "gpt-*" → openai, "gemini-*" → google               │
│      │ 未命中                                                │
│      ▼                                                      │
│  ⑤ resolve_runtime_provider()                               │
│     运行时 Provider 解析（配置 + 环境变量）                   │
│      │                                                      │
│      ▼                                                      │
│  ⑥ normalize_model_for_provider()                           │
│     规范化模型 ID（Provider 特定格式）                        │
│      │                                                      │
│      ▼                                                      │
│  ⑦ validate_requested_model()                               │
│     最终验证模型是否可用                                      │
│      │                                                      │
│      ▼                                                      │
│  输出: provider="anthropic", model="claude-sonnet-4-6"       │
└─────────────────────────────────────────────────────────────┘
```

```python
# Hermes Agent 的模型别名配置
MODEL_ALIASES = {
    # Claude 系列
    'sonnet':    'anthropic/claude-sonnet-4-6',
    'opus':      'anthropic/claude-opus-4',
    'haiku':     'anthropic/claude-haiku-4-5',

    # GPT 系列
    'gpt5':      'openai/gpt-5',
    'gpt4':      'openai/gpt-4o',
    'o3':        'openai/o3',

    # Gemini 系列
    'gemini':    'google/gemini-2.5-pro',
    'flash':     'google/gemini-2.5-flash',

    # DeepSeek 系列
    'deepseek':  'deepseek/deepseek-chat',
    'coder':     'deepseek/deepseek-coder',

    # 国产模型
    'qwen':      'alibaba/qwen-max',
    'glm':       'zai/glm-4-plus',
    'kimi':      'kimi-for-coding/moonshot-v1',
    'minimax':   'minimax/MiniMax-M2.7',
}
```

### 4.3 模型选择策略对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 解析层级 | 5 级优先级 | 7 级解析链 |
| 别名支持 | 无 | 丰富（MODEL_ALIASES） |
| 自动检测 | 无 | 基于名称模式 |
| 聚合器搜索 | 无 | OpenRouter 目录 API |
| 运行时解析 | 无 | 配置 + 环境变量 |
| 非 Anthropic 模型 | 不支持 | 全面支持 |
| 用户自定义模型 | 不支持 | custom_providers |

---

## 5. 流式响应处理

### 5.1 Claude Code：Anthropic SDK 原生流

Claude Code 仅需处理一种流式协议——Anthropic Messages API 的 Server-Sent Events (SSE) 流：

```typescript
// Claude Code 的流式处理
async function* streamResponse(messages, model, tools) {
  const stream = anthropic.beta.messages.stream({
    model: getModelId(model),
    max_tokens: 16000,
    messages,
    tools,
    stream: true,
  });

  // 事件序列
  for await (const event of stream) {
    switch (event.type) {
      case 'message_start':
        // 消息开始，包含 message metadata
        yield { type: 'start', usage: event.message.usage };
        break;

      case 'content_block_start':
        // 内容块开始（text / tool_use）
        yield { type: 'block_start', index: event.index };
        break;

      case 'content_block_delta':
        // 增量内容（text_delta / input_json_delta）
        if (event.delta.type === 'text_delta') {
          yield { type: 'text', text: event.delta.text };
        } else if (event.delta.type === 'input_json_delta') {
          yield { type: 'tool_delta', json: event.delta.partial_json };
        }
        break;

      case 'content_block_stop':
        // 内容块结束
        yield { type: 'block_stop', index: event.index };
        break;

      case 'message_delta':
        // 消息级增量（stop_reason / usage）
        yield { type: 'delta', stopReason: event.delta.stop_reason };
        break;

      case 'message_stop':
        // 消息结束
        yield { type: 'stop' };
        break;
    }
  }
}
```

**流式降级机制**：

```typescript
// 流式 529 错误后降级为非流式
async function callWithStreamFallback(request) {
  try {
    return await anthropic.beta.messages.stream(request);
  } catch (error) {
    if (error.status === 529) {
      // 降级为非流式请求
      return await anthropic.beta.messages.create({
        ...request,
        stream: false,
      });
    }
    throw error;
  }
}
```

### 5.2 Hermes Agent：三路流式分发

Hermes Agent 需要处理 4 种不同的流式协议，每种协议的事件格式和回调机制不同：

```
┌──────────────────────────────────────────────────────────────────┐
│                Hermes Agent 流式分发架构                           │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    统一流式接口                              │  │
│  │  async def stream_response(request) -> AsyncGenerator       │  │
│  └──────────────────────┬─────────────────────────────────────┘  │
│                         │                                        │
│          ┌──────────────┼──────────────┬──────────────┐          │
│          │              │              │              │          │
│  ┌───────▼──────┐ ┌────▼────────┐ ┌──▼───────────┐ ┌▼────────┐ │
│  │chat_completio│ │anthropic_   │ │bedrock_      │ │codex_   │ │
│  │ns            │ │messages     │ │converse      │ │responses│ │
│  │              │ │             │ │              │ │         │ │
│  │stream=True   │ │client.      │ │client.       │ │内部流式  │ │
│  │+ 逐chunk回调 │ │messages.    │ │converse_     │ │         │ │
│  │              │ │stream()     │ │stream()      │ │         │ │
│  │OpenAI SSE:   │ │Anthropic    │ │AWS Event     │ │OpenAI   │ │
│  │choices[0].   │ │SSE:         │ │Stream:       │ │Events   │ │
│  │delta.content │ │content_block│ │outputMessage │ │         │ │
│  │              │ │_delta.text  │ │.content[0].  │ │         │ │
│  │              │ │             │ │text          │ │         │ │
│  └──────────────┘ └─────────────┘ └──────────────┘ └─────────┘ │
│                                                                  │
│  各协议事件格式不同，由 normalize_response() 统一输出             │
└──────────────────────────────────────────────────────────────────┘
```

```python
# Hermes Agent 的流式处理分发
class ChatCompletionsTransport(ProviderTransport):
    """OpenAI Chat Completions 协议流式处理"""

    api_mode = 'chat_completions'

    async def stream_response(self, request: dict) -> AsyncGenerator:
        response = await self.client.chat.completions.create(
            **self.build_kwargs(request),
            stream=True,
        )

        async for chunk in response:
            if chunk.choices and chunk.choices[0].delta.content:
                yield NormalizedResponse(
                    content=chunk.choices[0].delta.content,
                    finish_reason=chunk.choices[0].finish_reason,
                    usage={
                        'prompt_tokens': chunk.usage.prompt_tokens if chunk.usage else 0,
                        'completion_tokens': chunk.usage.completion_tokens if chunk.usage else 0,
                    },
                )


class AnthropicTransport(ProviderTransport):
    """Anthropic Messages 协议流式处理"""

    api_mode = 'anthropic_messages'

    async def stream_response(self, request: dict) -> AsyncGenerator:
        async with self.client.messages.stream(
            **self.build_kwargs(request),
        ) as stream:
            async for event in stream:
                if event.type == 'content_block_delta':
                    if event.delta.type == 'text_delta':
                        yield NormalizedResponse(content=event.delta.text)
                    elif event.delta.type == 'input_json_delta':
                        yield NormalizedResponse(
                            tool_calls=[{'partial_json': event.delta.partial_json}]
                        )


class BedrockTransport(ProviderTransport):
    """AWS Bedrock Converse 协议流式处理"""

    api_mode = 'bedrock_converse'

    async def stream_response(self, request: dict) -> AsyncGenerator:
        response = self.client.converse_stream(
            **self.build_kwargs(request),
        )

        for event in response['stream']:
            if 'contentBlockDelta' in event:
                delta = event['contentBlockDelta']['delta']
                if 'text' in delta:
                    yield NormalizedResponse(content=delta['text'])
```

### 5.3 流式实现对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 流式协议数 | 1 | 4 |
| 事件类型 | 5 种（Anthropic SSE） | 各协议不同，统一为 NormalizedResponse |
| 降级策略 | 529 → 非流式 | Provider 级降级 + fallback chain |
| 工具调用流式 | input_json_delta | 各协议独立实现 |
| Token 使用统计 | message_delta 事件 | 各协议 usage 字段 |
| 实现复杂度 | 低（单一协议） | 高（多协议适配） |

---

## 6. Token 计数与费用预算

### 6.1 Claude Code：API 级精确计数

Claude Code 利用 Anthropic SDK 的 `countTokens` API 实现精确的 Token 计数：

```typescript
// Claude Code 的精确 Token 计数
async function countTokens(messages: Message[], model: string): Promise<number> {
  const response = await anthropic.beta.messages.countTokens({
    model: getModelId(model),
    messages: messages,
  });
  return response.input_tokens;
}
```

**费用计算**：使用硬编码的分层定价表：

```typescript
// Claude Code 的费用分层
const COST_TIERS = {
  // 输入 / 输出（每百万 Token，美元）
  COST_TIER_3_15:    { input: 3,   output: 15 },   // Claude 3.5 Sonnet
  COST_TIER_15_75:   { input: 15,  output: 75 },   // Claude 3.5 Opus
  COST_TIER_5_25:    { input: 5,   output: 25 },   // Claude 4 Sonnet
  COST_TIER_30_150:  { input: 30,  output: 150 },  // Claude 4 Opus
  COST_HAIKU_45:     { input: 0.80, output: 4 },   // Claude Haiku
};

function calculateCost(usage: TokenUsage, model: string): number {
  const tier = getModelCostTier(model);
  const inputCost = (usage.input_tokens / 1_000_000) * tier.input;
  const outputCost = (usage.output_tokens / 1_000_000) * tier.output;
  return inputCost + outputCost;
}
```

**预算控制**：

```typescript
// Claude Code 的预算机制
interface BudgetConfig {
  maxBudgetUsd: number;       // 最大预算（美元）
  taskBudget: number;         // 单任务预算
  tokenBudget: number;        // Token 预算（TOKEN_BUDGET feature flag）
}

// 每次请求前检查预算
function checkBudget(usage: TokenUsage, budget: BudgetConfig): boolean {
  const cost = calculateCost(usage, currentModel);
  return cost <= budget.maxBudgetUsd;
}
```

### 6.2 Hermes Agent：粗略估算 + 多源动态费用

#### 6.2.1 Token 估算

```python
# Hermes Agent 的粗略 Token 估算
def estimate_tokens_rough(text: str) -> int:
    """
    经验公式：约 4 个字符 = 1 个 Token
    适用于英文为主的内容，中文约 1.5-2 字符/token
    """
    return (len(text) + 3) // 4
```

#### 6.2.2 多源动态费用解析

```
┌─────────────────────────────────────────────────────────────┐
│          Hermes Agent 费用数据源（多源动态）                   │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 优先级 1: OpenRouter /models API                      │   │
│  │ GET https://openrouter.ai/api/v1/models               │   │
│  │ 返回: pricing.input / pricing.output（每 Token 价格） │   │
│  └──────────────────────────────────────────────────────┘   │
│                        │ 未命中                              │
│                        ▼                                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 优先级 2: models.dev 数据库                           │   │
│  │ 模型元数据聚合平台，包含定价信息                       │   │
│  └──────────────────────────────────────────────────────┘   │
│                        │ 未命中                              │
│                        ▼                                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 优先级 3: Provider 官方文档                           │   │
│  │ 硬编码的官方定价表（定期更新）                         │   │
│  └──────────────────────────────────────────────────────┘   │
│                        │ 未命中                              │
│                        ▼                                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ 优先级 4: 端点元数据查询                               │   │
│  │ 查询 Provider API 端点获取模型信息                     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

#### 6.2.3 上下文窗口探测

```python
# Hermes Agent 的上下文窗口探测
CONTEXT_PROBE_TIERS = [128_000, 64_000, 32_000, 16_000, 8_000]

async def detect_context_window(provider: str, model: str) -> int:
    """
    10 级解析链探测模型的真实上下文窗口大小。
    从大到小尝试，找到模型实际支持的最大值。
    """
    for tier in CONTEXT_PROBE_TIERS:
        try:
            # 发送接近 tier 大小的请求
            result = await probe_model(provider, model, tier)
            if result.success:
                return tier
        except (ContextLengthExceeded, TokenLimitError):
            continue
    return 8_000  # 最小保底值
```

### 6.3 Token 计数与费用对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| Token 计数精度 | API 级精确（countTokens） | 粗略估算（~4 chars/token） |
| 计数延迟 | 网络往返（~100ms） | 即时（本地计算） |
| 费用数据源 | 硬编码分层定价 | 多源动态（4 级优先级） |
| 费用更新频率 | 版本发布时 | 运行时动态获取 |
| 上下文窗口 | 固定配置（已知模型参数） | 动态探测（10 级解析链） |
| 预算控制 | maxBudgetUsd + taskBudget + tokenBudget | Provider 级别限制 |
| 多币种支持 | 仅美元 | 取决于 Provider |

---

## 7. 错误处理与模型降级

### 7.1 Claude Code：简单重试 + 固定降级

```typescript
// Claude Code 的重试配置
const DEFAULT_MAX_RETRIES = 10;   // 最大重试次数
const MAX_529_RETRIES = 3;        // 529 错误最大重试
const BASE_DELAY_MS = 500;         // 基础延迟（毫秒）

// 指数退避重试
async function retryWithBackoff<T>(
  fn: () => Promise<T>,
  maxRetries: number = DEFAULT_MAX_RETRIES,
): Promise<T> {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (error.status === 529 && attempt >= MAX_529_RETRIES) {
        throw new FallbackTriggeredError(error);
      }
      const delay = BASE_DELAY_MS * Math.pow(2, attempt);
      await sleep(delay);
    }
  }
  throw new Error('Max retries exceeded');
}

// 固定降级模型（通常是 Haiku）
function getFallbackModel(currentModel: string): string {
  return getDefaultHaikuModel();
}
```

### 7.2 Hermes Agent：精细化错误分类 + 多级降级链

#### 7.2.1 FailoverReason 枚举（16 种）

```python
from enum import Enum

class FailoverReason(Enum):
    """精细化的错误分类，支持针对性的降级策略"""
    # 网络错误
    NETWORK_ERROR = 'network_error'
    TIMEOUT = 'timeout'
    CONNECTION_REFUSED = 'connection_refused'
    DNS_FAILURE = 'dns_failure'

    # API 错误
    RATE_LIMITED = 'rate_limited'
    SERVER_ERROR_5XX = 'server_error_5xx'
    AUTHENTICATION_FAILED = 'authentication_failed'

    # 模型错误
    MODEL_NOT_FOUND = 'model_not_found'
    CONTEXT_LENGTH_EXCEEDED = 'context_length_exceeded'
    INVALID_REQUEST = 'invalid_request'

    # 业务错误
    CONTENT_FILTERED = 'content_filtered'
    QUOTA_EXCEEDED = 'quota_exceeded'           # 402 信用耗尽
    PROVIDER_UNAVAILABLE = 'provider_unavailable'

    # 降级触发
    COST_TOO_HIGH = 'cost_too_high'
    LATENCY_TOO_HIGH = 'latency_too_high'
    USER_REQUESTED_FALLBACK = 'user_requested_fallback'
```

#### 7.2.2 Jittered 退避算法

```python
import random
import asyncio

async def jittered_backoff(
    attempt: int,
    base_delay: float = 5.0,
    max_delay: float = 120.0,
) -> None:
    """
    带抖动的指数退避，避免多个客户端同时重试（惊群效应）。
    delay = min(base_delay * 2^attempt + random_jitter, max_delay)
    """
    delay = min(base_delay * (2 ** attempt), max_delay)
    jitter = random.uniform(0, delay * 0.5)  # 0-50% 抖动
    await asyncio.sleep(delay + jitter)
```

#### 7.2.3 多级 Fallback 链

```python
# Hermes Agent 的多级降级配置
FALLBACK_CHAINS = {
    'anthropic': [
        # 第一降级：同 Provider 的更小模型
        {'provider': 'anthropic', 'model': 'claude-haiku-4-5',
         'reason': FailoverReason.RATE_LIMITED},
        # 第二降级：OpenRouter 聚合
        {'provider': 'openrouter', 'model': 'anthropic/claude-sonnet-4-6',
         'reason': FailoverReason.QUOTA_EXCEEDED},
        # 第三降级：替代 Provider
        {'provider': 'deepseek', 'model': 'deepseek-chat',
         'reason': FailoverReason.PROVIDER_UNAVAILABLE},
    ],
    'openrouter': [
        {'provider': 'nous', 'model': 'claude-sonnet-4-6',
         'reason': FailoverReason.RATE_LIMITED},
        {'provider': 'anthropic', 'model': 'claude-sonnet-4-6',
         'reason': FailoverReason.QUOTA_EXCEEDED},
    ],
    # ... 每个 Provider 可配置独立的降级链
}

async def execute_with_fallback(
    request: dict,
    provider: str,
    chain: list[dict] | None = None,
) -> NormalizedResponse:
    """执行请求，失败时沿 fallback chain 降级"""
    chain = chain or FALLBACK_CHAINS.get(provider, [])

    try:
        transport = get_transport(provider)
        return await transport.complete(request)
    except ProviderError as e:
        if not chain:
            raise  # 无降级选项，抛出原始错误

        # 查找匹配的降级目标
        for fallback in chain:
            if fallback['reason'] == e.reason or fallback['reason'] == '*':
                logger.warning(
                    f"Falling back from {provider} to {fallback['provider']}: {e.reason}"
                )
                return await execute_with_fallback(
                    request,
                    fallback['provider'],
                    FALLBACK_CHAINS.get(fallback['provider'], []),
                )

        raise
```

### 7.3 错误处理对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 错误分类 | 简单（HTTP 状态码） | 精细（16 种 FailoverReason） |
| 重试策略 | 固定指数退避 | Jittered 退避（防惊群） |
| 最大重试 | 10 次（529 限 3 次） | 可配置 |
| 降级目标 | 固定 Haiku | 多级 fallback chain |
| 降级粒度 | 模型级 | Provider + 模型级 |
| 402 处理 | 无特殊处理 | 自动降级到下一个 Provider |
| 上下文溢出 | 无特殊处理 | 自动截断 + 降级 |
| 用户自定义降级 | 不支持 | 配置文件自定义 chain |

---

## 8. 辅助模型路由

### 8.1 Claude Code：固定 Haiku

Claude Code 的辅助模型策略非常简单——始终使用 Haiku：

```typescript
// Claude Code 的辅助模型
function getSmallFastModel(): string {
  return process.env.ANTHROPIC_SMALL_FAST_MODEL
    || getDefaultHaikuModel();  // → 'claude-haiku-4-5'
}

// 使用场景：
// - 文件摘要
// - 搜索结果排序
// - 上下文压缩（compaction）
// - Explore Agent（外部版本）
```

### 8.2 Hermes Agent：独立辅助客户端路由链

Hermes Agent 为辅助任务设计了独立的路由系统，区分文本任务和视觉任务，每个 Provider 有专属辅助模型：

#### 8.2.1 文本任务路由链

```
┌─────────────────────────────────────────────────────────────┐
│          文本辅助任务路由链（7 级降级）                        │
│                                                             │
│  ① OpenRouter → gemini-3-flash（最快、最便宜）              │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ② Nous Portal → claude-haiku（备选聚合）                   │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ③ 自定义端点 → 用户配置的辅助端点                           │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ④ Codex OAuth → gpt-4o-mini（OAuth 免费额度）              │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ⑤ Anthropic → claude-haiku-4-5（官方直连）                 │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ⑥ API-key Provider → 用户配置的 Provider                   │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ⑦ 最终降级 → 主 Provider 的小模型                          │
└─────────────────────────────────────────────────────────────┘
```

#### 8.2.2 视觉任务路由链

```
┌─────────────────────────────────────────────────────────────┐
│          视觉辅助任务路由链（6 级降级）                        │
│                                                             │
│  ① 主 Provider → 使用当前 Provider 的视觉模型               │
│      │ 不支持视觉/失败                                       │
│      ▼                                                      │
│  ② OpenRouter → gemini-3-flash（支持视觉）                  │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ③ Nous Portal → claude-haiku（支持视觉）                   │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ④ Codex OAuth → gpt-4o（支持视觉）                         │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ⑤ Anthropic → claude-haiku-4-5（支持视觉）                 │
│      │ 不可用/失败                                           │
│      ▼                                                      │
│  ⑥ 自定义端点 → 用户配置的视觉端点                           │
└─────────────────────────────────────────────────────────────┘
```

#### 8.2.3 各 Provider 专属辅助模型

```python
# 每个 Provider 的专属辅助模型配置
PROVIDER_ASSISTANT_MODELS = {
    'anthropic':   'claude-haiku-4-5',       # Anthropic 官方
    'openrouter':  'google/gemini-3-flash',   # OpenRouter 聚合
    'nous':        'claude-haiku-4-5',        # Nous Portal
    'openai-codex':'gpt-4o-mini',            # OpenAI Codex
    'deepseek':    'deepseek-chat',           # DeepSeek
    'alibaba':     'qwen-turbo',              # 阿里云 Qwen
    'zai':         'glm-4.5-flash',           # 智谱 GLM
    'kimi-for-coding': 'kimi-k2-turbo',       # Kimi Moonshot
    'minimax':     'MiniMax-M2.7',            # MiniMax
    'xai':         'grok-3-mini',             # xAI Grok
    'nvidia':      'mistral-small',           # NVIDIA NIM
    'ollama-cloud':'llama-3.2-3b',            # Ollama
    'bedrock':     'anthropic.claude-haiku-4-5-v1:0',  # AWS Bedrock
}
```

#### 8.2.4 402 自动降级

```python
async def call_assistant_model(task: str, content: str, modality: str = 'text'):
    """
    调用辅助模型，402（信用耗尽）时自动降级。
    """
    chain = TEXT_ASSISTANT_CHAIN if modality == 'text' else VISION_ASSISTANT_CHAIN

    for provider_name, model_id in chain:
        try:
            transport = get_transport(provider_name)
            response = await transport.complete({
                'model': model_id,
                'messages': [{'role': 'user', 'content': content}],
            })
            return response
        except ProviderError as e:
            if e.status_code == 402:
                # 信用耗尽，自动降级到下一个 Provider
                logger.info(f"Provider {provider_name} quota exhausted (402), falling back")
                continue
            raise

    raise AllProvidersExhaustedError("All assistant model providers failed")
```

### 8.3 辅助模型策略对比

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 辅助模型数量 | 1（Haiku） | 每个 Provider 独立（13+） |
| 路由策略 | 固定选择 | 多级路由链（文本 7 级 / 视觉 6 级） |
| 视觉支持 | 使用主模型 | 独立视觉路由链 |
| 402 处理 | 无 | 自动降级 |
| 成本优化 | 无（始终 Haiku） | 优先选择最便宜的 Provider |
| 用户自定义 | 仅环境变量覆盖 | custom_providers 配置 |

---

## 9. 核心对比总结

### 9.1 全景对比表

| 维度 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| **Provider 数量** | 4 | 20+ |
| **抽象层** | 无 | ProviderTransport ABC |
| **模型范围** | 仅 Claude | 200+ 模型 |
| **流式实现** | 1 种 | 4 种 |
| **Token 计数** | API 精确 | 粗略估算 |
| **费用数据** | 硬编码 | 多源动态 |
| **错误分类** | 简单重试 | 16 种 FailoverReason |
| **辅助模型** | 固定 Haiku | 每 Provider 独立 + 7 级降级链 |
| **上下文探测** | 固定配置 | 10 级解析链 |
| **认证方式** | API Key / OAuth | API Key / OAuth / 设备码 / 外部进程 / 凭证池 |
| **用户自定义** | 不支持 | custom_providers 配置 |

### 9.2 设计权衡分析

```
┌──────────────────────────────────────────────────────────────────┐
│                      设计权衡光谱                                  │
│                                                                  │
│  简单 ◄──────────────────────────────────────────────────────► 复杂│
│                                                                  │
│  Claude Code          │              Hermes Agent                 │
│  ┌─────────────┐      │      ┌─────────────────────┐             │
│  │ 零抽象      │      │      │ ABC + 注册表         │             │
│  │ 4 Provider  │      │      │ 20+ Provider         │             │
│  │ 1 协议      │      │      │ 4 协议               │             │
│  │ 精确计数    │      │      │ 粗略估算             │             │
│  │ 固定降级    │      │      │ 多级降级链           │             │
│  └─────────────┘      │      └─────────────────────┘             │
│                                                                  │
│  优势:                          优势:                            │
│  · 实现简单，易于维护            · Provider 无限扩展              │
│  · API 精确，无估算误差          · 多源容错，高可用               │
│  · 类型安全（TypeScript）        · 成本优化（自动选最便宜）        │
│  · 官方支持，质量保证            · 用户可自定义 Provider           │
│                                                                  │
│  劣势:                          劣势:                            │
│  · 锁定 Anthropic 生态          · 实现复杂，维护成本高            │
│  · 无成本优化空间               · Token 估算不精确               │
│  · 单点故障风险                 · 类型安全较弱（Python）           │
│  · 不支持非 Anthropic 模型      · Provider 兼容性问题             │
└──────────────────────────────────────────────────────────────────┘
```

### 9.3 适用场景建议

| 场景 | 推荐方案 | 原因 |
|------|---------|------|
| Anthropic 内部使用 | Claude Code | 原生集成，API 精确，零配置 |
| 企业级多模型部署 | Hermes Agent | Provider 无限扩展，多级容错 |
| 成本敏感场景 | Hermes Agent | 自动选最便宜 Provider，多源费用对比 |
| 快速原型开发 | Claude Code | 零配置，开箱即用 |
| 需要国产模型支持 | Hermes Agent | 支持 Qwen/GLM/Kimi/MiniMax 等 |
| 高可用要求 | Hermes Agent | 16 种错误分类 + 多级降级链 |
| 精确 Token 计费 | Claude Code | API 级 countTokens，无估算误差 |

---

## 附录

### 附录 A：关键源码文件索引

#### Claude Code

| 文件 | 功能 |
|------|------|
| `src/api/provider.ts` | Provider 类型定义与切换逻辑 |
| `src/api/anthropic.ts` | Anthropic SDK 封装 |
| `src/api/model-configs.ts` | 模型 ID 映射配置 |
| `src/api/cost.ts` | 费用计算与分层定价 |
| `src/api/stream.ts` | 流式响应处理 |
| `src/api/retry.ts` | 重试与降级逻辑 |
| `src/utils/tokens.ts` | Token 计数（countTokens） |

#### Hermes Agent

| 文件 | 功能 |
|------|------|
| `agent/transports/base.py` | ProviderTransport ABC + NormalizedResponse |
| `agent/transports/chat_completions.py` | OpenAI Chat Completions 传输层 |
| `agent/transports/anthropic_messages.py` | Anthropic Messages 传输层 |
| `agent/transports/bedrock_converse.py` | AWS Bedrock Converse 传输层 |
| `agent/transports/codex_responses.py` | OpenAI Responses API 传输层 |
| `agent/transports/registry.py` | 传输层注册表与自动发现 |
| `agent/models/resolver.py` | 7 级模型解析链 |
| `agent/models/aliases.py` | MODEL_ALIASES 别名配置 |
| `agent/cost/pricing.py` | 多源动态费用解析 |
| `agent/cost/tokens.py` | Token 估算（estimate_tokens_rough） |
| `agent/failover/reasons.py` | FailoverReason 枚举（16 种） |
| `agent/failover/chain.py` | 多级 Fallback 链配置 |
| `agent/failover/backoff.py` | Jittered 退避算法 |
| `agent/assistant/router.py` | 辅助模型路由链 |
| `agent/context/probe.py` | 上下文窗口探测（10 级） |

### 附录 B：传输协议详细对比

| 协议 | SDK/库 | 认证方式 | 流式方式 | 工具调用格式 | 典型 Provider |
|------|--------|---------|---------|-------------|-------------|
| `chat_completions` | `openai` Python SDK | Bearer Token | SSE (`stream=True`) | `tool_calls[].function` | OpenRouter, DeepSeek, Qwen |
| `anthropic_messages` | `anthropic` Python SDK | x-api-key | SSE (`messages.stream()`) | `content[].type='tool_use'` | Anthropic, MiniMax |
| `codex_responses` | `openai` Responses API | Bearer Token / OAuth | 内部流式 | `function_call` | OpenAI Codex, GitHub Copilot |
| `bedrock_converse` | `boto3` | AWS SigV4 | `converse_stream()` | `toolUse[].input` | AWS Bedrock |

### 附录 C：FailoverReason 完整枚举

| 编号 | 枚举值 | 说明 | 典型 HTTP 状态码 |
|------|--------|------|-----------------|
| 1 | `NETWORK_ERROR` | 网络连接错误 | - |
| 2 | `TIMEOUT` | 请求超时 | 408 / - |
| 3 | `CONNECTION_REFUSED` | 连接被拒绝 | - |
| 4 | `DNS_FAILURE` | DNS 解析失败 | - |
| 5 | `RATE_LIMITED` | 速率限制 | 429 |
| 6 | `SERVER_ERROR_5XX` | 服务端错误 | 500-599 |
| 7 | `AUTHENTICATION_FAILED` | 认证失败 | 401 / 403 |
| 8 | `MODEL_NOT_FOUND` | 模型不存在 | 404 |
| 9 | `CONTEXT_LENGTH_EXCEEDED` | 上下文长度超限 | 400 |
| 10 | `INVALID_REQUEST` | 无效请求 | 400 |
| 11 | `CONTENT_FILTERED` | 内容被过滤 | 400 |
| 12 | `QUOTA_EXCEEDED` | 配额耗尽 | 402 |
| 13 | `PROVIDER_UNAVAILABLE` | Provider 不可用 | 503 |
| 14 | `COST_TOO_HIGH` | 成本过高 | - |
| 15 | `LATENCY_TOO_HIGH` | 延迟过高 | - |
| 16 | `USER_REQUESTED_FALLBACK` | 用户请求降级 | - |

### 附录 D：HERMES_OVERLAYS 注册表完整列表

| 编号 | Overlay 名称 | Provider | 传输协议 | 辅助模型 |
|------|-------------|----------|---------|---------|
| 1 | `openrouter` | OpenRouter | chat_completions | gemini-3-flash |
| 2 | `nous` | Nous Research | chat_completions | claude-haiku-4-5 |
| 3 | `openai-codex` | OpenAI Codex | codex_responses | gpt-4o-mini |
| 4 | `anthropic` | Anthropic | anthropic_messages | claude-haiku-4-5 |
| 5 | `copilot-acp` | GitHub Copilot | codex_responses | gpt-4o-mini |
| 6 | `google-gemini-cli` | Google Gemini | chat_completions | gemini-3-flash |
| 7 | `xai` | xAI (Grok) | chat_completions | grok-3-mini |
| 8 | `bedrock` | AWS Bedrock | bedrock_converse | claude-haiku-4-5 |
| 9 | `deepseek` | DeepSeek | chat_completions | deepseek-chat |
| 10 | `minimax` | MiniMax | anthropic_messages | MiniMax-M2.7 |
| 11 | `zai` | 智谱 AI | chat_completions | glm-4.5-flash |
| 12 | `kimi-for-coding` | Kimi (Moonshot) | anthropic_messages | kimi-k2-turbo |
| 13 | `alibaba` | 阿里云 (Qwen) | chat_completions | qwen-turbo |
| 14 | `nvidia` | NVIDIA NIM | chat_completions | mistral-small |
| 15 | `ollama-cloud` | Ollama Cloud | chat_completions | llama-3.2-3b |
| 16 | `arcee` | Arcee AI | chat_completions | - |
| 17 | `xiaomi` | 小米 | chat_completions | - |
| 18 | `vercel` | Vercel AI | chat_completions | - |
| 19 | `opencode` | OpenCode | chat_completions | - |
| 20 | `huggingface` | Hugging Face | chat_completions | - |

---

*本文档基于 Claude Code 和 Hermes Agent 源码级对比分析生成，聚焦于多 Provider 适配机制的设计差异与工程实现。*
