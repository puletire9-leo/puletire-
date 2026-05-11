---
title: Bash安全
type: concept
category: security
related_sources:
  - sources/Claude_Code_权限安全机制
---

# Bash 安全 5 层栈

Claude Code 的 Bash 命令安全控制机制。

## 5 层安全栈

```
Tool Request → Hook(拦截) → Permission Gate(决策)
    ├─ Reject → 拒绝执行
    └─ Allow → Bash Security → Sandbox → Execute
```

| 层级 | 功能 |
|------|------|
| 1. Validation | 语法和语义正确性检查 |
| 2. Sanitization | 输入清洗（参数化、转义） |
| 3. Restriction | 能力丢弃、系统调用过滤 |
| 4. Monitoring | 实时执行观察 |
| 5. Audit | 不可变日志记录 |

## 相关文档

- [[sources/Claude_Code_权限安全机制]]