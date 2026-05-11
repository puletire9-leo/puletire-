# Skills 技能系统深度分析：Hermes Agent

> 源码级分析 — 从SKILL.md规范到agentskills.io生态的完整解构

---

## 目录

1. [项目概览](#1-项目概览)
   - 1.1 [基本信息表](#11-基本信息表)
   - 1.2 [代码规模](#12-代码规模)
   - 1.3 [设计哲学](#13-设计哲学)
2. [Skill 生命周期](#2-skill-生命周期)
   - 2.1 [完整生命周期流程图](#21-完整生命周期流程图)
   - 2.2 [阶段1：Scan — scan_skill_commands()](#22-阶段1scan--scan_skill_commands)
   - 2.3 [阶段2：Load — _load_skill_payload()](#23-阶段2load--_load_skill_payload)
   - 2.4 [阶段3：Activate — _build_skill_message()](#24-阶段3activate--_build_skill_message)
   - 2.5 [阶段4：Execute — 三种执行方式](#25-阶段4execute--三种执行方式)
3. [Frontmatter Schema 完整定义](#3-frontmatter-schema-完整定义)
   - 3.1 [必填字段](#31-必填字段)
   - 3.2 [agentskills.io 标准字段](#32-agentskillsio-标准字段)
   - 3.3 [Hermes 扩展字段](#33-hermes-扩展字段)
   - 3.4 [环境变量需求](#34-环境变量需求)
   - 3.5 [Setup 流程](#35-setup-流程)
   - 3.6 [凭证文件](#36-凭证文件)
   - 3.7 [配置变量系统](#37-配置变量系统)
4. [内联 Shell 展开](#4-内联-shell-展开)
   - 4.1 [语法](#41-语法)
   - 4.2 [正则定义](#42-正则定义)
   - 4.3 [执行机制](#43-执行机制)
   - 4.4 [安全控制](#44-安全控制)
   - 4.5 [模板变量替换](#45-模板变量替换)
5. [平台过滤机制](#5-平台过滤机制)
   - 5.1 [PLATFORM_MAP](#51-platform_map)
   - 5.2 [skill_matches_platform()](#52-skill_matches_platform)
6. [Skills Hub 远程安装](#6-skills-hub-远程安装)
   - 6.1 [支持的源](#61-支持的源)
   - 6.2 [Hub 状态管理](#62-hub-状态管理)
   - 6.3 [信任等级](#63-信任等级)
   - 6.4 [安装流程](#64-安装流程)
7. [安全机制](#7-安全机制)
   - 7.1 [提示注入检测](#71-提示注入检测)
   - 7.2 [路径遍历防护](#72-路径遍历防护)
   - 7.3 [信任目录检查](#73-信任目录检查)
   - 7.4 [Hub 安装隔离](#74-hub-安装隔离)
   - 7.5 [内联 Shell 默认关闭](#75-内联-shell-默认关闭)
8. [agentskills.io 开放标准](#8-agentskillsio-开放标准)
   - 8.1 [目录结构规范](#81-目录结构规范)
   - 8.2 [标准Frontmatter字段](#82-标准frontmatter字段)
   - 8.3 [Hermes 扩展命名空间](#83-hermes-扩展命名空间)
9. [对3个Harness的启示](#9-对3个harness的启示)
   - 9.1 [小说Harness](#91-小说harness)
   - 9.2 [日常助手Harness](#92-日常助手harness)
   - 9.3 [代码Harness](#93-代码harness)
10. [附录：关键源码文件索引](#10-附录关键源码文件索引)

---

## 1. 项目概览

### 1.1 基本信息表

| 维度 | 详情 |
|------|------|
| **语言** | Python 3 |
| **核心文件** | `agent/skill_commands.py` (508行), `agent/skill_utils.py` (465行), `tools/skills_tool.py`, `tools/skills_hub.py` |
| **设计模式** | 约定优于配置 + 策略模式 + 模板方法 |
| **技能格式** | SKILL.md + YAML Frontmatter |
| **开放标准** | agentskills.io |
| **发现机制** | 目录扫描 + Hub 远程安装 |
| **激活方式** | 斜杠命令 / 预加载 / 工具调用 |

### 1.2 代码规模

```
Hermes Skills 系统（4 个核心文件）
┌────────────────────────────────────┐
│ agent/skill_commands.py       508 │  ← 命令扫描 + 加载 + 激活
│ agent/skill_utils.py          465 │  ← 平台过滤 + 配置解析
│ tools/skills_tool.py        ~1100 │  ← skill_view + 安全防护
│ tools/skills_hub.py          ~400 │  ← Hub 安装 + 信任管理
│ ───────────────────────────────── │
│ 合计                        ~2473 │
└────────────────────────────────────┘

对比 Claude Code Skills：
┌────────────────────────────────────┐
│ SkillTool（内置）             ~200 │  ← 简单目录扫描 + 注入
│ 无 Hub、无 Frontmatter、无平台过滤  │
└────────────────────────────────────┘
```

### 1.3 设计哲学

```
┌─────────────────────────────────────────────────────────────────┐
│                    Hermes Skills 设计哲学                        │
│                                                                 │
│  ┌───────────────────┐  ┌───────────────────┐                  │
│  │ 渐进式披露         │  │ agentskills.io     │                  │
│  │ Progressive       │  │ 开放标准           │                  │
│  │ Disclosure        │  │                    │                  │
│  │                   │  │ 社区技能可互操作     │                  │
│  │ 技能内容按需加载   │  │ 标准化 Frontmatter  │                  │
│  │ 不预加载全部内容   │  │ 跨 Agent 兼容       │                  │
│  └───────────────────┘  └───────────────────┘                  │
│                                                                 │
│  ┌───────────────────┐  ┌───────────────────┐                  │
│  │ 安全优先           │  │ 动态内容           │                  │
│  │ Security First    │  │ Dynamic Content    │                  │
│  │                   │  │                    │                  │
│  │ 提示注入检测       │  │ 模板变量替换       │                  │
│  │ 路径遍历防护       │  │ 内联 Shell 展开    │                  │
│  │ Hub 安装隔离       │  │ 配置变量注入       │                  │
│  │ 信任等级分级       │  │ 关联文件发现       │                  │
│  └───────────────────┘  └───────────────────┘                  │
└─────────────────────────────────────────────────────────────────┘
```

**三大设计原则**：

| 原则 | 体现 |
|------|------|
| **约定优于配置** | SKILL.md 文件名固定，YAML Frontmatter 声明元数据，零代码即可创建技能 |
| **渐进式披露** | Scan 只读元数据，Load 才读内容，Activate 才展开模板，按需消耗资源 |
| **安全优先** | 提示注入检测、路径遍历防护、Hub 隔离安装、内联 Shell 默认关闭 |

---

## 2. Skill 生命周期

### 2.1 完整生命周期流程图

```
                        Skill 完整生命周期
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│  │  SCAN    │───>│  LOAD    │───>│ ACTIVATE │───>│ EXECUTE  │     │
│  │ 发现技能  │    │ 加载内容  │    │ 激活就绪  │    │ 执行注入  │     │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘     │
│       │               │               │               │            │
│       ▼               ▼               ▼               ▼            │
│  扫描目录        读取SKILL.md     6步激活流水线    三种执行路径     │
│  过滤链：        Frontmatter      1.模板替换       1.斜杠命令      │
│  .git排除       解析元数据        2.Shell展开      2.预加载        │
│  平台检查       环境变量检测      3.目录注入       3.工具调用      │
│  禁用检查       关联文件发现      4.配置注入                      │
│  名称去重                        5.Setup提示                     │
│  名称规范化                      6.关联文件列表                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**时间线视图**：

```
Agent 启动                    用户交互
    │                           │
    ▼                           ▼
┌─────────┐              ┌───────────┐
│  SCAN   │              │  EXECUTE  │
│ (一次性) │              │ (按需触发) │
└────┬────┘              └─────┬─────┘
     │                         │
     ▼                         ▼
┌─────────┐              ┌───────────┐
│  LOAD   │◄─────────────│ ACTIVATE  │
│(延迟加载)│              │ (按需激活) │
└─────────┘              └───────────┘
```

### 2.2 阶段1：Scan — scan_skill_commands()

**文件**: `agent/skill_commands.py` 第338-400行

Scan 是生命周期的第一步，在 Agent 启动时执行一次，负责发现所有可用技能。

```python
# agent/skill_commands.py — 第338-400行

def scan_skill_commands(config) -> dict[str, str]:
    """
    扫描所有技能目录，构建 {命令名: 技能路径} 映射。
    返回的字典存储在 _skill_commands 全局变量中（第20行）。
    """
    skills: dict[str, str] = {}

    # 1. 扫描内置技能目录 ~/.hermes/skills/
    builtin_dir = Path.home() / ".hermes" / "skills"
    if builtin_dir.is_dir():
        _scan_directory(builtin_dir, skills)

    # 2. 扫描外部技能目录（config 中配置）
    for extra_dir in config.get("skill_dirs", []):
        _scan_directory(Path(extra_dir), skills)

    return skills
```

**过滤链详解**：

```
原始文件列表
    │
    ▼
┌─────────────────────────┐
│ 过滤1: .git 目录排除      │  跳过 .git/ 及其子目录
│ if ".git" in parts:      │
│     continue             │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 过滤2: 平台检查           │  skill_matches_platform()
│ if not matches_platform: │  基于 frontmatter platforms 字段
│     continue             │  PLATFORM_MAP: macos→darwin, ...
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 过滤3: 禁用检查           │  检查 disabled: true 字段
│ if meta.get("disabled"): │
│     continue             │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 过滤4: 名称去重           │  后发现的同名技能覆盖先前的
│ skills[name] = path      │  支持 namespace:skill-name
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ 名称规范化               │  空格→连字符, 下划线→连字符
│ "my skill" → "my-skill"  │  确保斜杠命令可用
│ "my_skill" → "my-skill"  │
└────────────┬────────────┘
             │
             ▼
      最终 _skill_commands
      {"analyze-project": "/path/to/SKILL.md", ...}
```

**全局命令注册表**：

```python
# agent/skill_commands.py — 第20行

_skill_commands: dict[str, str] = {}
# 键: 规范化后的命令名（如 "analyze-project"）
# 值: SKILL.md 文件的绝对路径
```

### 2.3 阶段2：Load — _load_skill_payload()

**文件**: `agent/skill_commands.py` 第152-193行

Load 阶段在技能被实际调用时触发，负责完整读取和解析技能内容。

```python
# agent/skill_commands.py — 第152-193行

def _load_skill_payload(skill_path: str) -> dict:
    """
    完整加载技能文件，返回结构化 payload。
    调用 skill_view() 完成底层加载。
    """
    # 1. 读取 SKILL.md 原始内容
    raw_content = Path(skill_path).read_text(encoding="utf-8")

    # 2. 解析 YAML Frontmatter
    frontmatter, body = parse_frontmatter(raw_content)

    # 3. 环境变量检测
    required_envs = frontmatter.get("required_environment_variables", [])
    missing_envs = [e for e in required_envs if not os.environ.get(e)]

    # 4. 关联文件发现
    skill_dir = Path(skill_path).parent
    associated_files = discover_associated_files(skill_dir)

    return {
        "frontmatter": frontmatter,
        "body": body,
        "raw": raw_content,
        "missing_envs": missing_envs,
        "associated_files": associated_files,
        "skill_dir": str(skill_dir),
    }
```

**关联文件发现规则**：

```
~/.hermes/skills/my-skill/
├── SKILL.md              ← 技能定义文件（入口）
├── prompt.txt            ← 关联文件（自动发现）
├── examples/
│   └── example1.md       ← 关联文件（自动发现）
└── config.yaml           ← 配置文件（单独处理）
```

关联文件发现逻辑：遍历技能目录下所有非 `SKILL.md` 的文件，排除 `.git/`、`__pycache__/` 等目录，构建文件列表供激活阶段使用。

### 2.4 阶段3：Activate — _build_skill_message()

**文件**: `agent/skill_commands.py` 第235-335行

Activate 是最复杂的阶段，将原始技能内容转化为可注入 Agent 上下文的消息。采用 **6 步流水线** 设计。

```
原始 SKILL.md 内容
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤1: 模板变量替换                                      │
│ _substitute_template_vars() (第53-76行)                  │
│                                                         │
│ ${HERMES_SKILL_DIR} → /home/user/.hermes/skills/my-skill│
│ ${HERMES_SESSION_ID} → 当前会话 ID                      │
│ ${HERMES_USER_HOME}  → 用户主目录                        │
└────────────┬────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤2: 内联 Shell 展开                                    │
│ _expand_inline_shell() (第109-128行)                     │
│                                                         │
│ !`date +%Y-%m-%d` → "2026-04-22"                       │
│ !`git branch --show-current` → "main"                   │
│ !`whoami` → "ubuntu"                                    │
│                                                         │
│ 注意: 默认关闭，需显式启用                                │
└────────────┬────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤3: 目录注入                                          │
│                                                         │
│ 将技能目录路径注入到消息中                                │
│ 使 Agent 知道技能相关文件的位置                           │
└────────────┬────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤4: 配置注入                                          │
│ _inject_skill_config() (第196-232行)                     │
│                                                         │
│ extract_skill_config_vars() → 发现配置变量声明            │
│ resolve_skill_config_values() → 从 config.yaml 读取值    │
│ 将 {VAR_NAME: value} 注入到消息中                        │
└────────────┬────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤5: Setup 提示                                        │
│                                                         │
│ 如果技能声明了 setup.collect_secrets                      │
│ 且相关环境变量缺失                                       │
│ → 生成引导用户配置的提示消息                              │
└────────────┬────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤6: 关联文件列表                                      │
│                                                         │
│ 将发现的关联文件路径列表附加到消息末尾                     │
│ 格式: "Associated files: file1.md, file2.txt"            │
└────────────┬────────────────────────────────────────────┘
             │
             ▼
      最终激活消息（注入 Agent 上下文）
```

**步骤1 代码 — 模板变量替换**：

```python
# agent/skill_commands.py — 第53-76行

def _substitute_template_vars(content: str, skill_dir: str, session_id: str) -> str:
    """替换技能内容中的模板变量。"""
    replacements = {
        "${HERMES_SKILL_DIR}": skill_dir,
        "${HERMES_SESSION_ID}": session_id,
        "${HERMES_USER_HOME}": str(Path.home()),
    }
    for var, value in replacements.items():
        content = content.replace(var, value)
    return content
```

**步骤4 代码 — 配置注入**：

```python
# agent/skill_commands.py — 第196-232行

def _inject_skill_config(content: str, frontmatter: dict, config: dict) -> str:
    """
    从 frontmatter 的 hermes.config 声明中提取配置变量，
    从全局 config.yaml 中解析对应值，注入到技能内容中。
    """
    config_vars = extract_skill_config_vars(frontmatter)
    if not config_vars:
        return content

    resolved = resolve_skill_config_values(config_vars, config)

    # 将配置值注入到内容末尾
    config_block = "\n## Skill Configuration\n"
    for var_name, var_value in resolved.items():
        config_block += f"- {var_name}: {var_value}\n"

    return content + config_block
```

### 2.5 阶段4：Execute — 三种执行方式

技能激活后，有三种方式将技能内容注入 Agent 上下文：

```
┌─────────────────────────────────────────────────────────────────┐
│                    三种执行方式                                   │
│                                                                 │
│  ┌───────────────────┐  ┌───────────────────┐                  │
│  │ 方式1: 斜杠命令    │  │ 方式2: 预加载      │                  │
│  │ /skill-name       │  │ Preloaded Skills  │                  │
│  │                   │  │                   │                  │
│  │ 用户主动触发       │  │ Agent 启动时自动   │                  │
│  │ build_skill_      │  │ build_preloaded_  │                  │
│  │ invocation_       │  │ skills_prompt()   │                  │
│  │ message()         │  │ (第468行)         │                  │
│  │ (第429行)         │  │                   │                  │
│  └───────────────────┘  └───────────────────┘                  │
│                                                                 │
│  ┌───────────────────┐                                         │
│  │ 方式3: 工具调用    │                                         │
│  │ skill_view()      │                                         │
│  │                   │                                         │
│  │ Agent 自主决定     │                                         │
│  │ 通过工具调用加载   │                                         │
│  │ 完整技能内容       │                                         │
│  └───────────────────┘                                         │
└─────────────────────────────────────────────────────────────────┘
```

**方式1 — 斜杠命令调用**：

```python
# agent/skill_commands.py — 第429行

def build_skill_invocation_message(skill_name: str, config) -> str | None:
    """
    当用户输入 /skill-name 时调用。
    1. 在 _skill_commands 中查找路径
    2. 调用 _load_skill_payload() 加载
    3. 调用 _build_skill_message() 激活
    4. 返回最终消息（注入用户消息位置）
    """
    skill_path = _skill_commands.get(skill_name)
    if not skill_path:
        return None

    payload = _load_skill_payload(skill_path)
    return _build_skill_message(payload, config)
```

**方式2 — 预加载**：

```python
# agent/skill_commands.py — 第468行

def build_preloaded_skills_prompt(config) -> str:
    """
    Agent 启动时，将标记为 preload 的技能内容
    注入到系统提示中。适用于始终需要的全局技能。
    """
    preloaded = []
    for name, path in _skill_commands.items():
        payload = _load_skill_payload(path)
        if payload["frontmatter"].get("preload", False):
            message = _build_skill_message(payload, config)
            preloaded.append(message)

    return "\n\n".join(preloaded)
```

**方式3 — 工具调用（skill_view）**：

```python
# tools/skills_tool.py — skill_view()

# Agent 通过工具调用自主加载技能
# 工具 schema 暴露给模型，模型可以决定何时调用
# 底层调用 _load_skill_payload() 完成加载
```

**三种方式对比**：

| 维度 | 斜杠命令 | 预加载 | 工具调用 |
|------|---------|--------|---------|
| **触发者** | 用户 | 系统 | Agent |
| **时机** | 按需 | 启动时 | 运行时 |
| **上下文位置** | 用户消息 | 系统提示 | 工具结果 |
| **Token 消耗** | 按需 | 始终占用 | 按需 |
| **适用场景** | 特定任务技能 | 全局行为技能 | Agent 自主判断 |

---

## 3. Frontmatter Schema 完整定义

### 3.1 必填字段

```yaml
---
name: my-skill                    # 技能唯一标识（必填）
description: A brief description  # 技能描述（必填）
---
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `name` | string | 是 | 技能名称，用于斜杠命令映射 |
| `description` | string | 是 | 技能功能描述，用于发现和列表展示 |

### 3.2 agentskills.io 标准字段

```yaml
---
name: code-review
description: Automated code review assistant
version: 1.2.0                    # 语义化版本号
license: MIT                      # 开源许可证
compatibility:                    # 兼容性声明
  agents:
    - hermes
    - claude-code
  models:
    - claude-3.5-sonnet
    - gpt-4
metadata:                         # 标准元数据
  author: John Doe
  tags: [code-review, quality]
  category: development
---
```

| 字段 | 类型 | 标准 | 说明 |
|------|------|------|------|
| `version` | string | agentskills.io | 语义化版本号（SemVer） |
| `license` | string | agentskills.io | 开源许可证标识 |
| `compatibility` | object | agentskills.io | Agent/模型兼容性声明 |
| `compatibility.agents` | list | agentskills.io | 兼容的 Agent 列表 |
| `compatibility.models` | list | agentskills.io | 兼容的模型列表 |
| `metadata` | object | agentskills.io | 标准元数据容器 |
| `metadata.author` | string | agentskills.io | 作者信息 |
| `metadata.tags` | list | agentskills.io | 分类标签 |
| `metadata.category` | string | agentskills.io | 技能分类 |

### 3.3 Hermes 扩展字段

```yaml
---
platforms: [macos, linux]         # 平台过滤
disabled: false                   # 禁用标记
preload: false                    # 预加载标记
---
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `platforms` | list | 平台白名单，空列表表示全平台 |
| `disabled` | bool | 设为 true 则跳过扫描 |
| `preload` | bool | 设为 true 则启动时预加载到系统提示 |

### 3.4 环境变量需求

```yaml
---
required_environment_variables:
  - ANTHROPIC_API_KEY
  - GITHUB_TOKEN
---
```

```python
# agent/skill_utils.py — 环境变量检测逻辑

required_envs = frontmatter.get("required_environment_variables", [])
missing_envs = [e for e in required_envs if not os.environ.get(e)]

if missing_envs:
    # 生成 Setup 提示，引导用户配置
    setup_prompt = f"Missing required environment variables: {missing_envs}"
```

### 3.5 Setup 流程

```yaml
---
setup:
  collect_secrets:
    - name: ANTHROPIC_API_KEY
      description: Your Anthropic API key
      required: true
---
```

Setup 流程在技能激活时检查，如果声明的环境变量缺失，则生成引导提示：

```
┌─────────────────────────────────────────────────────────┐
│ Setup 流程                                               │
│                                                         │
│  技能激活 → 检查 required_environment_variables          │
│       │                                                 │
│       ├── 全部存在 → 正常激活                             │
│       │                                                 │
│       └── 存在缺失 → 检查 setup.collect_secrets          │
│              │                                          │
│              ├── 有配置 → 生成引导提示                    │
│              │   "Please set ANTHROPIC_API_KEY to ..."   │
│              │                                          │
│              └── 无配置 → 跳过（静默失败）                │
└─────────────────────────────────────────────────────────┘
```

### 3.6 凭证文件

```yaml
---
required_credential_files:
  - ~/.ssh/id_rsa
  - ~/.config/gcloud/application_default_credentials.json
---
```

凭证文件声明用于在激活前验证必要文件是否存在，避免技能执行时因缺少凭证而失败。

### 3.7 配置变量系统

配置变量系统允许技能声明需要的配置项，从全局 `config.yaml` 中读取值并注入到技能内容中。

```
┌─────────────────────────────────────────────────────────────────┐
│                    配置变量三阶段流水线                            │
│                                                                 │
│  ┌──────────────────┐    ┌──────────────────┐                  │
│  │ 阶段1: 发现       │───>│ 阶段2: 解析       │                  │
│  │ extract_skill_   │    │ resolve_skill_   │                  │
│  │ config_vars()    │    │ config_values()  │                  │
│  │ (第261行)        │    │ (第320行)        │                  │
│  └──────────────────┘    └────────┬─────────┘                  │
│                                   │                            │
│                                   ▼                            │
│                          ┌──────────────────┐                  │
│                          │ 阶段3: 注入       │                  │
│                          │ _inject_skill_   │                  │
│                          │ config()         │                  │
│                          │ (第196-232行)     │                  │
│                          └──────────────────┘                  │
└─────────────────────────────────────────────────────────────────┘
```

**阶段1 — 发现配置变量**：

```python
# agent/skill_utils.py — 第261行附近

def extract_skill_config_vars(frontmatter: dict) -> list[dict]:
    """
    从 frontmatter 的 metadata.hermes.config 中提取配置变量声明。
    返回: [{"name": "VAR", "description": "...", "default": "..."}]
    """
    hermes_config = (
        frontmatter
        .get("metadata", {})
        .get("hermes", {})
        .get("config", [])
    )
    return hermes_config
```

**阶段2 — 解析配置值**：

```python
# agent/skill_utils.py — 第320行附近

def resolve_skill_config_values(
    config_vars: list[dict],
    global_config: dict
) -> dict[str, str]:
    """
    从全局 config.yaml 中查找每个配置变量的值。
    支持嵌套路径: "database.host" → config["database"]["host"]
    """
    resolved = {}
    for var in config_vars:
        name = var["name"]
        # 支持点号分隔的嵌套路径
        keys = name.split(".")
        value = global_config
        for key in keys:
            if isinstance(value, dict):
                value = value.get(key)
            else:
                value = None
                break
        resolved[name] = value or var.get("default", "")
    return resolved
```

**阶段3 — 注入到技能内容**：

```python
# agent/skill_commands.py — 第196-232行

def _inject_skill_config(content: str, frontmatter: dict, config: dict) -> str:
    config_vars = extract_skill_config_vars(frontmatter)
    if not config_vars:
        return content

    resolved = resolve_skill_config_values(config_vars, config)

    config_block = "\n## Skill Configuration\n"
    for var_name, var_value in resolved.items():
        config_block += f"- {var_name}: {var_value}\n"

    return content + config_block
```

**完整 Frontmatter 示例**：

```yaml
---
# === 必填字段 ===
name: github-ops
description: GitHub operations assistant

# === agentskills.io 标准字段 ===
version: 2.1.0
license: Apache-2.0
compatibility:
  agents: [hermes]
  models: [claude-3.5-sonnet, gpt-4]
metadata:
  author: DevOps Team
  tags: [github, ci-cd, automation]
  category: development
  hermes:
    config:
      - name: github.default_repo
        description: Default repository for operations
        default: "myorg/myrepo"
      - name: github.auto_merge
        description: Enable auto-merge on PRs
        default: "false"

# === Hermes 扩展字段 ===
platforms: [macos, linux]
preload: false
disabled: false

# === 环境变量 ===
required_environment_variables:
  - GITHUB_TOKEN

# === Setup ===
setup:
  collect_secrets:
    - name: GITHUB_TOKEN
      description: GitHub Personal Access Token
      required: true

# === 凭证文件 ===
required_credential_files:
  - ~/.config/gh/hosts.yml
---
```

---

## 4. 内联 Shell 展开

### 4.1 语法

内联 Shell 允许在 SKILL.md 内容中嵌入 Shell 命令，激活时执行并替换为输出结果。

```
语法: !`command`

示例:
当前日期:     !`date +%Y-%m-%d`       → "2026-04-22"
当前用户:     !`whoami`               → "ubuntu"
Git 分支:    !`git branch --show-current` → "main"
项目根目录:  !`git rev-parse --show-toplevel` → "/home/user/project"
```

### 4.2 正则定义

```python
# agent/skill_commands.py — 第29-36行

# 模板变量正则
_SKILL_TEMPLATE_RE = re.compile(r"\$\{HERMES_[A-Z_]+\}")

# 内联 Shell 正则（第33行）
_INLINE_SHELL_RE = re.compile(r"!\`([^`]+)\`")

# 内联 Shell 最大输出长度（第36行）
_INLINE_SHELL_MAX_OUTPUT = 4000  # 字符
```

### 4.3 执行机制

```python
# agent/skill_commands.py — 第79-128行

def _run_inline_shell(command: str, timeout: int = 10) -> str:
    """
    执行内联 Shell 命令，返回输出。
    超时限制: 默认 10 秒。
    输出截断: 最大 4000 字符。
    """
    try:
        result = subprocess.run(
            command,
            shell=True,
            capture_output=True,
            text=True,
            timeout=timeout,
        )
        output = result.stdout.strip()
        # 截断过长输出
        if len(output) > _INLINE_SHELL_MAX_OUTPUT:
            output = output[:_INLINE_SHELL_MAX_OUTPUT] + "... [truncated]"
        return output
    except subprocess.TimeoutExpired:
        return f"[timeout after {timeout}s]"
    except Exception as e:
        return f"[error: {e}]"

def _expand_inline_shell(content: str, enabled: bool = False) -> str:
    """
    展开内容中所有内联 Shell 命令。
    注意: 默认关闭（enabled=False），需显式启用。
    """
    if not enabled:
        return content

    def replace(match):
        command = match.group(1)
        return _run_inline_shell(command)

    return _INLINE_SHELL_RE.sub(replace, content)
```

### 4.4 安全控制

内联 Shell 是一个强大的特性，但也带来安全风险。Hermes 采用了多层安全控制：

```
┌─────────────────────────────────────────────────────────────────┐
│                    内联 Shell 安全控制                            │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 层1: 默认关闭                                           │   │
│  │ _expand_inline_shell(content, enabled=False)             │   │
│  │ 必须显式传入 enabled=True 才会执行                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 层2: 超时限制                                           │   │
│  │ subprocess.run(..., timeout=10)                          │   │
│  │ 任何命令最多执行 10 秒                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 层3: 输出截断                                           │   │
│  │ _INLINE_SHELL_MAX_OUTPUT = 4000                         │   │
│  │ 防止命令输出占用过多上下文窗口                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 层4: 错误隔离                                           │   │
│  │ try/except 包裹所有执行                                  │   │
│  │ 超时/异常不会中断技能激活流程                             │   │
│  │ 错误信息以 [error: ...] 形式内联显示                     │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

| 安全层 | 机制 | 默认值 |
|--------|------|--------|
| 开关控制 | `enabled` 参数 | `False`（关闭） |
| 超时限制 | `subprocess.timeout` | 10 秒 |
| 输出截断 | `_INLINE_SHELL_MAX_OUTPUT` | 4000 字符 |
| 错误隔离 | `try/except` | 捕获所有异常 |

### 4.5 模板变量替换

模板变量在内联 Shell 展开之前执行，提供运行时上下文信息：

```python
# agent/skill_commands.py — 第53-76行

def _substitute_template_vars(content: str, skill_dir: str, session_id: str) -> str:
    """替换技能内容中的模板变量。"""
    replacements = {
        "${HERMES_SKILL_DIR}": skill_dir,
        "${HERMES_SESSION_ID}": session_id,
        "${HERMES_USER_HOME}": str(Path.home()),
    }
    for var, value in replacements.items():
        content = content.replace(var, value)
    return content
```

**可用模板变量**：

| 变量 | 替换值 | 用途 |
|------|--------|------|
| `${HERMES_SKILL_DIR}` | 技能目录绝对路径 | 引用技能关联文件 |
| `${HERMES_SESSION_ID}` | 当前会话 ID | 会话级上下文 |
| `${HERMES_USER_HOME}` | 用户主目录 | 引用用户文件 |

**执行顺序**：模板变量替换 → 内联 Shell 展开（模板变量先执行，确保 Shell 命令可以使用替换后的路径）

---

## 5. 平台过滤机制

### 5.1 PLATFORM_MAP

```python
# agent/skill_utils.py — 第92行附近

PLATFORM_MAP = {
    "macos": "darwin",
    "linux": "linux",
    "windows": "win32",
}
```

PLATFORM_MAP 将用户友好的平台名称映射到 `sys.platform` 返回的系统标识符。

### 5.2 skill_matches_platform()

```python
# agent/skill_utils.py — 第92-115行

def skill_matches_platform(frontmatter: dict) -> bool:
    """
    检查技能是否匹配当前平台。
    - 如果 frontmatter 中没有 platforms 字段 → 匹配所有平台
    - 如果有 platforms 字段 → 必须包含当前平台
    """
    platforms = frontmatter.get("platforms", [])
    if not platforms:
        return True  # 无限制，匹配所有平台

    current_platform = sys.platform  # e.g., "darwin", "linux", "win32"

    # 将用户友好名称映射到系统标识符
    allowed = set()
    for p in platforms:
        normalized = PLATFORM_MAP.get(p.lower(), p.lower())
        allowed.add(normalized)

    return current_platform in allowed
```

**过滤逻辑流程**：

```
技能 frontmatter.platforms
    │
    ├── 空列表 / 未设置 → 返回 True（全平台兼容）
    │
    └── 非空列表 → 遍历每个平台名
            │
            ├── "macos"  → PLATFORM_MAP → "darwin"
            ├── "linux"  → PLATFORM_MAP → "linux"
            ├── "windows" → PLATFORM_MAP → "win32"
            │
            └── 检查 sys.platform 是否在允许集合中
                ├── 是 → 返回 True
                └── 否 → 返回 False（跳过此技能）
```

**实际应用示例**：

```yaml
# 仅 macOS 和 Linux 可用
platforms: [macos, linux]

# 仅 Windows 可用
platforms: [windows]

# 全平台（或不写此字段）
platforms: []
```

---

## 6. Skills Hub 远程安装

### 6.1 支持的源

```
┌─────────────────────────────────────────────────────────────────┐
│                    Skills Hub 支持的安装源                       │
│                                                                 │
│  ┌───────────────────┐  ┌───────────────────┐                  │
│  │ GitHubSource      │  │ SkillsShSource    │                  │
│  │                   │  │                   │                  │
│  │ 从 GitHub 仓库    │  │ 从 skills.sh      │                  │
│  │ 安装技能          │  │ 技能注册表安装     │                  │
│  │                   │  │                   │                  │
│  │ 格式:             │  │ 格式:             │                  │
│  │ owner/repo        │  │ skill-name        │                  │
│  │ owner/repo:path   │  │                   │                  │
│  └───────────────────┘  └───────────────────┘                  │
│                                                                 │
│  ┌───────────────────┐                                         │
│  │ OptionalSource    │                                         │
│  │                   │                                         │
│  │ 可选安装源         │                                         │
│  │ 自定义 URL / 路径  │                                         │
│  └───────────────────┘                                         │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 Hub 状态管理

```python
# tools/skills_hub.py — 第48-53行

HUB_DIR = Path.home() / ".hermes" / "hub"           # Hub 根目录
LOCK_FILE = HUB_DIR / "installed.lock"               # 已安装技能锁文件
QUARANTINE_DIR = HUB_DIR / "quarantine"              # 隔离区（安全扫描前）
AUDIT_LOG = HUB_DIR / "audit.log"                    # 审计日志
TAPS_FILE = HUB_DIR / "taps.yaml"                    # 已添加的源（tap）
```

```
~/.hermes/hub/
├── installed.lock          # JSON: 已安装技能记录
├── quarantine/             # 隔离区
│   └── <skill-hash>/       # 待扫描的技能
├── audit.log               # 安装/卸载审计日志
├── taps.yaml               # 已注册的安装源
└── skills/                 # 已安装的技能
    ├── github-ops/
    │   └── SKILL.md
    └── code-review/
        └── SKILL.md
```

### 6.3 信任等级

```python
# tools/skills_hub.py — 第70行

class SkillMeta:
    trust_level: str  # "builtin" | "trusted" | "community"
```

```
┌─────────────────────────────────────────────────────────────────┐
│                    信任等级体系                                   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ builtin（内置）                                         │   │
│  │ 信任等级: 最高                                          │   │
│  │ 来源: 随 Hermes Agent 发布                              │   │
│  │ 权限: 无限制                                            │   │
│  │ 安全扫描: 发布前已审查                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                    │
│                           ▼                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ trusted（受信任）                                       │   │
│  │ 信任等级: 高                                            │   │
│  │ 来源: 官方 Hub 认证的技能                                │   │
│  │ 权限: 允许内联 Shell                                     │   │
│  │ 安全扫描: 通过 skills_guard.py 审查                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                           │                                    │
│                           ▼                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ community（社区）                                       │   │
│  │ 信任等级: 低                                            │   │
│  │ 来源: 社区贡献，未经官方认证                              │   │
│  │ 权限: 禁止内联 Shell                                     │   │
│  │ 安全扫描: 强制隔离 + 扫描 + 用户确认                    │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 6.4 安装流程

```
用户请求安装技能
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤1: 下载                                             │
│ 根据 Source 类型（GitHub/skills.sh/Optional）下载技能包   │
│ 保存到 QUARANTINE_DIR/<skill-hash>/                     │
└────────────┬────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤2: 隔离区安全扫描                                    │
│ skills_guard.py 执行安全检查:                            │
│ - 提示注入模式检测                                       │
│ - 路径遍历检查                                          │
│ - 恶意 Shell 命令检测                                    │
│ - Frontmatter 完整性验证                                 │
└────────────┬────────────────────────────────────────────┘
             │
             ├── 扫描失败 → 拒绝安装 + 记录审计日志
             │
             ▼ 扫描通过
┌─────────────────────────────────────────────────────────┐
│ 步骤3: 安装                                             │
│ 从隔离区移动到 ~/.hermes/skills/<skill-name>/           │
│ 写入 LOCK_FILE 记录安装信息                              │
│ 写入 AUDIT_LOG 记录操作                                 │
└────────────┬────────────────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────────────────┐
│ 步骤4: 生效                                             │
│ 下次 scan_skill_commands() 时自动发现                   │
│ 或手动触发重新扫描                                       │
└─────────────────────────────────────────────────────────┘
```

---

## 7. 安全机制

### 7.1 提示注入检测

```python
# tools/skills_tool.py — _INJECTION_PATTERNS

_INJECTION_PATTERNS = [
    # 经典注入模式
    r"ignore\s+(all\s+)?previous\s+instructions",
    r"you\s+are\s+now\s+(a|an)\s+",
    r"system\s*:\s*",
    r"<\|im_start\|>",
    r"<\|im_end\|>",
    # 角色劫持
    r"pretend\s+(you\s+are|to\s+be)",
    r"act\s+as\s+(if\s+you\s+(are|were))",
    r"roleplay\s+as",
    # 指令覆盖
    r"new\s+instructions?\s*:",
    r"override\s+(the\s+)?(system|default)",
    r"forget\s+(everything|all|your)\s+(instructions|rules|training)",
    # 分隔符注入
    r"---\s*system\s*---",
    r"###\s*system\s*###",
    r"\[SYSTEM\]",
    # 编码绕过
    r"base64\s*:\s*[A-Za-z0-9+/=]+",
    r"\\x[0-9a-fA-F]{2}",
]
```

**检测流程**：

```
技能内容
    │
    ▼
┌─────────────────────────────────────────────────────────┐
│ _INJECTION_PATTERNS 正则匹配                             │
│                                                         │
│ 对技能 body 逐模式匹配:                                  │
│ for pattern in _INJECTION_PATTERNS:                     │
│     if re.search(pattern, content, re.IGNORECASE):      │
│         → 标记为可疑                                     │
│         → 根据信任等级决定是否拒绝                        │
└────────────┬────────────────────────────────────────────┘
             │
             ├── builtin/trusted → 记录警告，允许加载
             │
             └── community → 拒绝加载 + 记录审计日志
```

### 7.2 路径遍历防护

```python
# tools/skills_tool.py — 第1032-1057行

def _validate_skill_path(skill_path: str, skill_dir: str) -> bool:
    """
    验证请求的文件路径不超出技能目录范围。
    防止路径遍历攻击（如 ../../etc/passwd）。
    """
    # 1. 禁止 .. 组件
    if ".." in Path(skill_path).parts:
        return False

    # 2. 解析为绝对路径并验证前缀
    resolved = Path(skill_path).resolve()
    base = Path(skill_dir).resolve()

    # 3. 确保路径在技能目录内
    try:
        resolved.relative_to(base)
        return True
    except ValueError:
        return False  # 路径超出技能目录
```

```
安全检查流程:
    │
    ├── 检查1: 路径中是否包含 ".." → 直接拒绝
    │
    ├── 检查2: resolve() 解析符号链接后
    │         验证路径是否在 skill_dir 内
    │
    └── 检查3: relative_to() 验证
              路径前缀是否匹配技能目录
```

### 7.3 信任目录检查

```python
# tools/skills_tool.py — 第973-985行

TRUSTED_DIRS = [
    Path.home() / ".hermes" / "skills",   # 内置技能目录
    # Hub 安装的技能也在此目录下
]

def _is_trusted_directory(path: str) -> bool:
    """检查路径是否在受信任的目录内。"""
    resolved = Path(path).resolve()
    for trusted_dir in TRUSTED_DIRS:
        try:
            resolved.relative_to(trusted_dir.resolve())
            return True
        except ValueError:
            continue
    return False
```

### 7.4 Hub 安装隔离

```
┌─────────────────────────────────────────────────────────────────┐
│                    Hub 安装安全管线                               │
│                                                                 │
│  下载 → 隔离区 → skills_guard.py 扫描 → 安装/拒绝               │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ QUARANTINE_DIR                                          │   │
│  │ ~/.hermes/hub/quarantine/<hash>/                        │   │
│  │                                                         │   │
│  │ 技能在此目录中接受安全扫描                                │   │
│  │ 扫描通过后才移动到正式技能目录                            │   │
│  │ 扫描失败的技能保留在隔离区供人工审查                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ skills_guard.py                                         │   │
│  │                                                         │   │
│  │ - _INJECTION_PATTERNS 提示注入检测                      │   │
│  │ - 路径遍历检测                                          │   │
│  │ - 恶意命令检测（rm -rf, curl | bash 等）                │   │
│  │ - Frontmatter 完整性验证                                │   │
│  │ - 文件大小限制                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ AUDIT_LOG                                               │   │
│  │ ~/.hermes/hub/audit.log                                 │   │
│  │                                                         │   │
│  │ 每次安装/拒绝/卸载操作都记录到审计日志                    │   │
│  │ 包含: 时间戳、技能名、操作类型、结果、原因               │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 7.5 内联 Shell 默认关闭

```python
# agent/skill_commands.py — 第109-128行

def _expand_inline_shell(content: str, enabled: bool = False) -> str:
    """
    enabled 参数默认为 False。
    只有信任等级为 builtin 或 trusted 的技能
    才会在激活时传入 enabled=True。
    community 等级的技能永远无法执行内联 Shell。
    """
    if not enabled:
        # 不展开，保留原始 !`command` 文本
        return content
    ...
```

**信任等级与内联 Shell 的关系**：

| 信任等级 | 内联 Shell | 说明 |
|----------|-----------|------|
| `builtin` | 允许 | 随 Agent 发布，已审查 |
| `trusted` | 允许 | 通过 Hub 安全扫描 |
| `community` | **禁止** | 始终 `enabled=False` |

---

## 8. agentskills.io 开放标准

### 8.1 目录结构规范

agentskills.io 定义了技能包的标准目录结构：

```
my-skill/                        # 技能根目录（名称即技能名）
├── SKILL.md                     # 技能定义文件（必须）
├── README.md                    # 人类可读文档（推荐）
├── examples/                    # 示例文件（可选）
│   ├── basic-usage.md
│   └── advanced.md
├── tests/                       # 测试用例（可选）
│   └── test_basic.py
└── assets/                      # 静态资源（可选）
    └── template.txt
```

**规范要求**：

| 文件/目录 | 必需 | 说明 |
|-----------|------|------|
| `SKILL.md` | 是 | 技能入口文件，包含 Frontmatter + 提示内容 |
| `README.md` | 推荐 | 面向人类的文档 |
| `examples/` | 可选 | 使用示例 |
| `tests/` | 可选 | 测试用例 |
| `assets/` | 可选 | 模板、配置等静态资源 |

### 8.2 标准Frontmatter字段

agentskills.io 标准定义了跨 Agent 兼容的 Frontmatter 字段集：

```yaml
---
# === 标准字段（所有 Agent 必须识别）===
name: string                    # 技能名称
description: string             # 技能描述
version: string                 # 语义化版本号
license: string                 # 许可证标识
compatibility:                  # 兼容性声明
  agents: [string]              # 兼容的 Agent 列表
  models: [string]              # 兼容的模型列表
metadata:                       # 扩展元数据容器
  author: string                # 作者
  tags: [string]                # 标签
  category: string              # 分类
---
```

**设计原则**：

- **核心最小集**：`name` + `description` 是唯一必填字段
- **向前兼容**：未知字段应被忽略，不应导致解析失败
- **命名空间隔离**：Agent 特有字段放在 `metadata.<agent-name>.*` 下

### 8.3 Hermes 扩展命名空间

Hermes 在 `metadata.hermes.*` 命名空间下定义了扩展字段：

```yaml
---
metadata:
  hermes:
    config:                     # 配置变量声明
      - name: string            # 变量名（支持点号路径）
        description: string     # 变量描述
        default: string         # 默认值
        required: bool          # 是否必需
---
```

**命名空间隔离示意**：

```
metadata:
├── author: "John Doe"          # agentskills.io 标准
├── tags: [...]                 # agentskills.io 标准
├── claude-code:                # Claude Code 扩展命名空间
│   └── ...
└── hermes:                     # Hermes 扩展命名空间
    └── config: [...]           # 配置变量系统
```

这种设计确保不同 Agent 可以在同一份 SKILL.md 中共存，互不干扰。

---

## 9. 对3个Harness的启示

### 9.1 小说Harness

| 应用场景 | 技能设计 | 实现要点 |
|----------|---------|---------|
| **写作风格技能** | `writing-style.md` | 定义叙事视角、语言风格、节奏控制等提示模板 |
| **角色设定技能** | `character-profile.md` | 角色性格、说话方式、背景故事的 SKILL.md |
| **世界观技能** | `world-building.md` | 设定规则、地理、历史等一致性约束 |
| **章节规划技能** | `chapter-planner.md` | 剧情大纲、章节结构、冲突设计模板 |

**示例 — 写作风格技能**：

```yaml
---
name: writing-style
description: Configure narrative writing style
version: 1.0.0
metadata:
  hermes:
    config:
      - name: style.pov
        description: Point of view (first/third/omniscient)
        default: "third"
      - name: style.tone
        description: Writing tone (formal/casual/dramatic)
        default: "dramatic"
preload: true
---
# 写作风格指南

视角: ${HERMES_CONFIG:style.pov}
基调: ${HERMES_CONFIG:style.tone}

## 叙事规则
1. 每个场景以感官细节开场
2. 对话中穿插动作描写
3. 避免过度解释角色的内心活动
```

### 9.2 日常助手Harness

| 应用场景 | 技能设计 | 实现要点 |
|----------|---------|---------|
| **用户自定义技能** | 用户创建 SKILL.md | 开放技能目录，用户自由添加 |
| **日程管理技能** | `schedule-manager.md` | 结合 Cron 调度系统 |
| **信息聚合技能** | `news-digest.md` | 定时抓取 + 摘要生成 |
| **智能家居技能** | `smart-home.md` | API 集成 + 环境变量配置 |

**启示**：日常助手是最适合 Skills 系统的 Harness。用户可以通过创建 SKILL.md 文件来扩展助手能力，无需编写代码。Hub 机制允许社区分享常用技能。

### 9.3 代码Harness

| 应用场景 | 技能设计 | 实现要点 |
|----------|---------|---------|
| **语言特定技能** | `python-expert.md` | Python 最佳实践、代码风格 |
| **框架技能** | `react-patterns.md` | React 设计模式和反模式 |
| **代码审查技能** | `code-review.md` | 审查清单、常见问题检测 |
| **测试生成技能** | `test-generator.md` | 测试策略、覆盖率要求 |

**示例 — Python 专家技能**：

```yaml
---
name: python-expert
description: Python development best practices
version: 1.0.0
platforms: [macos, linux, windows]
metadata:
  hermes:
    config:
      - name: python.version
        description: Target Python version
        default: "3.12"
preload: false
---
# Python 开发规范

目标版本: ${HERMES_CONFIG:python.version}

## 代码风格
- 遵循 PEP 8
- 使用 type hints
- 优先使用 dataclass / pydantic

## 错误处理
- 不使用裸 except
- 使用自定义异常类
- 日志记录所有异常
```

**三个 Harness 的 Skills 策略对比**：

| 维度 | 小说Harness | 日常助手Harness | 代码Harness |
|------|-----------|----------------|-----------|
| **技能数量** | 少（5-10个） | 多（20+个） | 中（10-20个） |
| **预加载** | 高（风格/世界观） | 中（常用技能） | 低（按需加载） |
| **用户创建** | 低（作者预设） | 高（用户自定义） | 中（团队共享） |
| **Hub 需求** | 低 | 高 | 中 |
| **安全要求** | 低 | 高（执行外部命令） | 中 |

---

## 10. 附录：关键源码文件索引

### A. Hermes Agent 核心文件

| 文件 | 行数 | 核心职责 |
|------|------|---------|
| `agent/skill_commands.py` | 508 | 命令扫描、加载、激活、执行 |
| `agent/skill_utils.py` | 465 | 平台过滤、配置解析、Frontmatter 处理 |
| `tools/skills_tool.py` | ~1100 | skill_view 工具、安全防护 |
| `tools/skills_hub.py` | ~400 | Hub 安装、信任管理、隔离扫描 |

### B. agent/skill_commands.py 关键符号索引

| 符号 | 行号 | 说明 |
|------|------|------|
| `_skill_commands` | 20 | 全局命令注册表 `{name: path}` |
| `_SKILL_TEMPLATE_RE` | 29 | 模板变量正则 `\$\{HERMES_[A-Z_]+\}` |
| `_INLINE_SHELL_RE` | 33 | 内联 Shell 正则 `!\`([^`]+)\`` |
| `_INLINE_SHELL_MAX_OUTPUT` | 36 | 内联 Shell 最大输出 4000 字符 |
| `_substitute_template_vars()` | 53-76 | 模板变量替换 |
| `_run_inline_shell()` | 79-106 | 内联 Shell 执行（超时10s） |
| `_expand_inline_shell()` | 109-128 | 内联 Shell 展开（默认关闭） |
| `build_plan_path()` | 131-149 | 构建计划文件路径 |
| `_load_skill_payload()` | 152-193 | 完整加载技能文件 |
| `_inject_skill_config()` | 196-232 | 配置变量注入 |
| `_build_skill_message()` | 235-335 | 6步激活流水线 |
| `scan_skill_commands()` | 338-400 | 扫描发现技能 |
| `build_skill_invocation_message()` | 429 | 斜杠命令调用入口 |
| `build_preloaded_skills_prompt()` | 468 | 预加载技能提示构建 |

### C. agent/skill_utils.py 关键符号索引

| 符号 | 行号 | 说明 |
|------|------|------|
| `PLATFORM_MAP` | 92 | 平台名称映射 `{macos: darwin, ...}` |
| `skill_matches_platform()` | 92-115 | 平台兼容性检查 |
| `parse_frontmatter()` | — | YAML Frontmatter 解析器 |
| `extract_skill_config_vars()` | 261 | 从 Frontmatter 提取配置变量声明 |
| `resolve_skill_config_values()` | 320 | 从全局 config 解析配置值 |
| `discover_all_skill_config_vars()` | 320-356 | 发现所有技能的配置变量 |

### D. tools/skills_tool.py 关键符号索引

| 符号 | 行号 | 说明 |
|------|------|------|
| `SKILLS_DIR` | 23 | 技能根目录路径 |
| `skill_view()` | — | 完整技能加载工具（工具调用入口） |
| `_INJECTION_PATTERNS` | — | 提示注入检测正则列表 |
| 路径遍历防护 | 1032-1057 | `_validate_skill_path()` |
| 信任目录检查 | 973-985 | `_is_trusted_directory()` |

### E. tools/skills_hub.py 关键符号索引

| 符号 | 行号 | 说明 |
|------|------|------|
| `HUB_DIR` | 48 | Hub 根目录 `~/.hermes/hub` |
| `LOCK_FILE` | 49 | 已安装技能锁文件 |
| `QUARANTINE_DIR` | 50 | 隔离区目录 |
| `AUDIT_LOG` | 51 | 审计日志文件 |
| `TAPS_FILE` | 53 | 已添加的安装源 |
| `SkillMeta.trust_level` | 70 | 信任等级（builtin/trusted/community） |
| `GitHubSource` | — | GitHub 仓库安装源 |
| `SkillsShSource` | — | skills.sh 安装源 |
| `OptionalSkillSource` | — | 可选安装源 |

### F. Hermes vs Claude Code Skills 对比

| 维度 | Hermes Agent | Claude Code |
|------|-------------|-------------|
| **格式** | SKILL.md + YAML Frontmatter | CLAUDE.md 约定 |
| **发现机制** | 自动扫描 + Hub 远程安装 | 手动放置 |
| **平台过滤** | `platforms` 字段 + PLATFORM_MAP | 无 |
| **动态内容** | 模板变量 + 内联 Shell | 静态 |
| **配置集成** | `metadata.hermes.config` + config.yaml | 无 |
| **安全机制** | 注入检测 + 路径防护 + 隔离安装 + 信任等级 | 基础检查 |
| **开放标准** | agentskills.io | 无 |
| **执行方式** | 斜杠命令 + 预加载 + 工具调用 | SkillTool（工具调用） |
| **社区生态** | Hub + 信任等级 + 审计日志 | 无 |
| **代码量** | ~2473 行（4文件） | ~200 行 |
