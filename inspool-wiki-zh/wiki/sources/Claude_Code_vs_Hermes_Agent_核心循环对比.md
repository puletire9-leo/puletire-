# Claude Code vs Hermes Agent 核心循环对比

> 源码级对比分析 — Agent 核心循环、流式输出、中断控制、工具执行、错误处理等完整解构

## 基本信息

- **raw_note**: [[../raw/processed/Hermes Agent 架构分析/01-agent-core-loop.md]]
- **type**: source
- **date**: 2026-04-27
- **related_concepts**: [[concepts/上下文压缩]], [[concepts/多智能体]], [[concepts/异步模型]], [[concepts/中断控制]], [[concepts/工具执行]], [[concepts/错误恢复]], [[concepts/速率限制]]
- **related_entities**: [[entities/Claude_Code]], [[entities/Hermes_Agent]]

## 核心循环对比

| 特性 | Claude Code | Hermes Agent |
|------|-------------|--------------|
| 循环结构 | `while(true)` + AsyncGenerator | `while(api_call_count < max_iterations)` 同步 |
| 终止条件 | maxTurns + 预算 + 中止 | max_iterations(90) + IterationBudget |
| 状态管理 | 不可变 State 对象 | 类属性可变状态 |
| 返回方式 | `yield` 流式消息 | `return Dict` 批量返回 |

## Claude Code 核心循环

`QueryEngine.submitMessage()` → `query()` while(true) 循环：
- 5 层上下文压缩链：snip → microcompact → collapse → autocompact → reactive
- AsyncGenerator 全链路流式
- AbortController 中断传播
- StreamingToolExecutor 工具执行

## Hermes Agent 核心循环

`AIAgent.run_conversation()` while 循环：
- 2 层压缩（预飞行 + 运行时）
- 回调函数模拟流式
- `_interrupt_requested` + 线程信号中断
- ThreadPoolExecutor(8) 并发工具执行
- 16 种 FailoverReason + 7 级分类管道

## 关键差异

1. **异步模型**：Claude Code 原生 AsyncGenerator vs Hermes 同步循环 + 线程池
2. **错误处理**：Claude Code 简单 3 种 vs Hermes 16 种 + 多维恢复策略
3. **上下文压缩**：Claude Code 5 层渐进式 vs Hermes 2 层
4. **独有能力**：Hermes 有 `steer()` 非中断式引导、凭证轮换、Provider Fallback 链
