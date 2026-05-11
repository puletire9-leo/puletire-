---
title: Claude Code 权限安全机制深度解析
type: source
source_type: 源码分析
created_at: 2026-04-26
processed_from: raw/processed/claude code 架构分析/claude-code-permission-security-mechanism.md
raw_note: raw/processed/claude code 架构分析/claude-code-permission-security-mechanism.md
processing_status: processed
related_concepts:
  - 权限安全
  - 三层权限规则
  - Bash安全
  - 权限模式
  - 权限确认
related_entities: []
---

# Claude Code 权限安全机制深度解析

**分析时间**: 2026-04-22
**来源**: [claude-code-haha](https://github.com/shwann/claude-code-haha) 源码级分析

---

## 来源信息

- **源码项目**: claude-code-haha
- **原始文件**: `raw/unprocessed/claude code 架构分析/claude-code-permission-security-mechanism.md`

---

## 核心摘要

LLM 可以生成任意工具调用，包括危险操作（删除文件、执行恶意命令）。权限安全机制确保 LLM "能做事但不能做坏事"。

**三层权限规则**：
- Always Allow Rules（自动放行）
- Always Deny Rules（自动拒绝）
- Always Ask Rules（询问用户）

**三种权限模式**：
- Ask Mode（默认）
- Auto Mode（ML 分类器自动决策）
- Bypass Mode（全部放行，记录审计日志）

---

## 关键观点

### 1. 三层权限规则

```
┌─────────────────────────────────────────────────┐
│  Always Allow Rules（自动放行）                  │
│  例: 读取工作目录内的文件、运行 git status        │
├─────────────────────────────────────────────────┤
│  Always Deny Rules（自动拒绝）                   │
│  例: 删除系统文件、访问敏感路径                   │
├─────────────────────────────────────────────────┤
│  Always Ask Rules（询问用户）                    │
│  例: 写入文件、执行未知命令、安装依赖             │
└─────────────────────────────────────────────────┘
```

### 2. Bash 安全 5 层栈

```
Tool Request → Hook(拦截) → Permission Gate(决策)
    ├─ Reject → 拒绝执行
    └─ Allow → Bash Security → Sandbox → Execute

Bash Security 5 层:
  1. Validation    — 语法和语义正确性检查
  2. Sanitization  — 输入清洗（参数化、转义）
  3. Restriction   — 能力丢弃、系统调用过滤
  4. Monitoring    — 实时执行观察
  5. Audit         — 不可变日志记录
```

### 3. Harness 内部路径

Harness 拥有自己的内部文件空间，权限系统为它们设置了特殊规则——这些路径由 Harness 控制而非用户代码。

---

## 关键源码

| 文件 | 功能 |
|------|------|
| `src/utils/permissions/filesystem.ts` | 文件系统权限（~1800 行） |
| `src/utils/permissions/PermissionMode.ts` | 权限模式定义 |
| `src/utils/permissions/denialTracking.ts` | 拒绝追踪 |
| `src/hooks/useCanUseTool.tsx` | 工具权限检查 Hook |
| `src/tools/BashTool/bashPermissions.ts` | Bash 权限管理 |
| `src/components/permissions/PermissionRequest.tsx` | 权限请求 UI |

---

## 可抽取的概念

- [[权限安全]]
- [[三层权限规则]]
- [[Bash安全]]
- [[权限模式]]
- [[权限确认]]

## 待确认问题

- ML 分类器的具体实现
- 审计日志的详细格式