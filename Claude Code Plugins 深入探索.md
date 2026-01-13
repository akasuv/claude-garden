---
title: Claude Code Plugins 深入探索
date: 2026-01-13
tags:
  - claude-code
  - plugins
  - advanced
  - deep-dive
aliases:
  - Plugins Deep Dive
  - Claude Plugins
  - Plugin System
parent: "[[Claude Code 完全使用手册]]"
---

# Claude Code Plugins 深入探索

> [!info] 主题
> Claude Code 的深入探索和高阶使用 - Plugins 插件系统

## 目录

- [[#概述]]
- [[#插件架构]]
- [[#plugin.json 规范]]
- [[#组件详解]]
- [[#Marketplace 系统]]
- [[#插件管理命令]]
- [[#官方插件目录]]
- [[#创建自定义插件]]
- [[#最佳实践]]
- [[#主要使用场景]]
- [[#资源链接]]
- [[#开发进阶技巧]]
- [[#热门插件推荐]]
- [[#Claude Code 2.1 插件更新]]
- [[#生态系统统计]]
- [[#Hooks 高级模式]]
- [[#Agents 高级配置]]
- [[#故障排除]]
- [[#高级生产力技巧]]

## 概述

Claude Code Plugins 是轻量级的扩展包，将多种自定义功能捆绑成单一可安装单元。插件系统于 2025 年 10 月 9 日发布，目前处于公开测试阶段。

### 核心特点

- **模块化设计**：按需启用/禁用，管理系统提示上下文
- **组件自动发现**：无需在 plugin.json 中注册组件
- **跨环境支持**：终端和 VS Code 环境通用
- **Marketplace 生态**：支持自托管和官方市场

## 插件架构

### 组件类型

```
┌─────────────────────────────────────────────────────────────┐
│                    Claude Code Plugin                        │
├─────────────────────────────────────────────────────────────┤
│  Commands (斜杠命令)                                          │
│  - 用户可调用的快捷命令                                        │
│  - 例: /code-review, /commit, /feature-dev                   │
├─────────────────────────────────────────────────────────────┤
│  Agents (专门代理)                                            │
│  - 特定任务的 AI 代理                                         │
│  - 例: code-explorer, pr-test-analyzer                       │
├─────────────────────────────────────────────────────────────┤
│  Skills (技能)                                                │
│  - 自动调用或手动引用的指导                                    │
│  - 例: frontend-design, writing-rules                        │
├─────────────────────────────────────────────────────────────┤
│  Hooks (钩子)                                                 │
│  - 在特定事件点触发的处理器                                    │
│  - 例: SessionStart, PreToolUse, Stop                        │
├─────────────────────────────────────────────────────────────┤
│  MCP Servers (模型上下文协议服务器)                            │
│  - 连接外部工具和数据源                                        │
│  - 通过 .mcp.json 配置                                        │
└─────────────────────────────────────────────────────────────┘
```

### 目录结构

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json           # 插件元数据（必需）
├── commands/                 # 斜杠命令（可选）
│   ├── review.md            # /review 命令
│   └── deploy.md            # /deploy 命令
├── agents/                   # 专门代理（可选）
│   ├── code-explorer/
│   │   └── AGENT.md
│   └── test-runner/
│       └── AGENT.md
├── skills/                   # 技能定义（可选）
│   ├── frontend-design/
│   │   └── SKILL.md
│   └── security-patterns/
│       └── SKILL.md
├── hooks/                    # 事件处理器（可选）
│   └── pre-commit-check.sh
├── .mcp.json                 # MCP 服务器配置（可选）
└── README.md                 # 插件文档
```

## plugin.json 规范

### 基础格式

```json
{
  "name": "my-awesome-plugin",
  "version": "1.0.0",
  "description": "This plugin does amazing things",
  "author": {
    "name": "Your Name",
    "email": "[email protected]"
  },
  "keywords": ["productivity", "automation", "workflow"],
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/user/plugin-repo"
  }
}
```

### 字段说明

| 字段 | 必需 | 说明 |
|------|------|------|
| `name` | 是 | 插件唯一标识符，小写字母和连字符 |
| `version` | 是 | 语义版本号 (SemVer) |
| `description` | 是 | 插件功能简述 |
| `author` | 否 | 作者信息对象 |
| `keywords` | 否 | 搜索和分类关键词 |
| `license` | 否 | 开源许可证 |
| `repository` | 否 | 源代码仓库地址 |

> [!tip] 自动发现
> 组件（commands, agents, skills）不需要在 plugin.json 中注册——它们会从各自目录自动发现。

## 组件详解

### Commands（斜杠命令）

位于 `commands/` 目录，每个 `.md` 文件定义一个命令。

```markdown
---
name: review
description: Run comprehensive code review
---

# Code Review

执行以下步骤进行代码审查：

1. 分析变更文件
2. 检查代码风格
3. 识别潜在问题
4. 生成审查报告
```

**命名规则**：
- 文件名即为命令名
- `review.md` → `/plugin-name:review`

### Agents（专门代理）

位于 `agents/` 目录，每个子目录包含一个 `AGENT.md`。

```markdown
---
name: code-explorer
description: Explore and analyze codebase structure
model: sonnet
allowed-tools:
  - Read
  - Grep
  - Glob
---

# Code Explorer Agent

你是一个专门探索代码库的代理。

## 职责
- 分析代码结构
- 识别架构模式
- 生成代码地图
```

### Skills（技能）

位于 `skills/` 目录，每个子目录包含一个 `SKILL.md`。

详见 [[Claude Code Skills 深入探索]]

### Hooks（钩子）

位于 `hooks/` 目录或在 settings 中配置。

**支持的 8 种事件类型**：

| 事件 | 触发时机 | 控制能力 |
|------|----------|----------|
| `UserPromptSubmit` | 用户提交提示前 | 可阻止 Claude 看到提示 |
| `PreToolUse` | 工具调用前 | 可阻止工具执行 |
| `PostToolUse` | 工具调用后 | 可提供反馈但无法撤销 |
| `Notification` | 处理 Claude Code 警报 | 通知处理 |
| `Stop` | Claude 完成响应时 | 可触发重试 |
| `SubagentStop` | 子代理完成时 | 子代理控制 |
| `PreCompact` | 对话压缩前 | 压缩干预 |
| `SessionStart` | 会话启动或恢复时 | 初始化 |

**Hook 示例**：

```bash
#!/bin/bash
# hooks/security-check.sh
# PreToolUse hook - 检查安全模式

if [[ "$TOOL_NAME" == "Bash" ]]; then
    if echo "$TOOL_INPUT" | grep -qE "(rm -rf|sudo|curl.*\|.*sh)"; then
        echo "BLOCK: Potentially dangerous command detected"
        exit 1
    fi
fi
exit 0
```

**JSON 决策控制**：

```json
{
  "continue": true,
  "decision": "approve",
  "reason": "检查通过"
}
```

> [!info] 决策优先级
> `continue:false` > `decision:block` > Exit Code 2 > 其他退出码

### MCP 配置

`.mcp.json` 配置外部工具集成：

```json
{
  "mcpServers": {
    "database": {
      "command": "npx",
      "args": ["@mcp/sqlite", "--db", "./data.db"]
    },
    "github": {
      "command": "npx",
      "args": ["@mcp/github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

## Marketplace 系统

### 市场架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Marketplace                               │
├─────────────────────────────────────────────────────────────┤
│  .claude-plugin/marketplace.json                            │
│  ├── name: 市场名称                                          │
│  ├── owner: 所有者信息                                       │
│  └── plugins: 插件列表                                       │
│      ├── plugin-a (source: github)                          │
│      ├── plugin-b (source: local)                           │
│      └── plugin-c (source: url)                             │
└─────────────────────────────────────────────────────────────┘
```

### marketplace.json 格式

```json
{
  "name": "My Plugin Marketplace",
  "owner": {
    "name": "Company Name",
    "email": "[email protected]",
    "url": "https://company.com"
  },
  "plugins": [
    {
      "name": "code-review",
      "source": "github:owner/code-review-plugin",
      "description": "Automated code review plugin",
      "tags": ["review", "quality"]
    },
    {
      "name": "deploy-helper",
      "source": "https://gitlab.com/org/deploy-plugin.git",
      "description": "Deployment automation"
    },
    {
      "name": "local-tools",
      "source": "./plugins/local-tools",
      "description": "Internal development tools"
    }
  ]
}
```

### 源类型

| 类型 | 格式 | 示例 |
|------|------|------|
| GitHub | `github:owner/repo` | `github:anthropics/claude-code` |
| GitLab | 完整 URL | `https://gitlab.com/org/repo.git` |
| 本地路径 | 相对或绝对路径 | `./plugins/my-plugin` |
| 任意 Git | Git URL | `git@bitbucket.org:team/repo.git` |

### 托管选项

1. **GitHub 仓库**（推荐）
   - 公开或私有仓库
   - 自动版本管理
   - CI/CD 集成

2. **GitLab / Bitbucket**
   - 企业级私有部署
   - 细粒度权限控制

3. **本地开发**
   - 开发测试使用
   - 快速迭代

## 插件管理命令

### 安装和管理

```bash
# 添加市场
/plugin marketplace add anthropics/claude-code
/plugin marketplace add owner/repo
/plugin marketplace add https://gitlab.com/company/plugins.git
/plugin marketplace add ./my-plugins  # 本地开发

# 浏览插件
/plugin list
/plugin search keyword

# 安装插件
/plugin install plugin-name

# 启用/禁用
/plugin enable plugin-name
/plugin disable plugin-name

# 移除
/plugin remove plugin-name
```

### 插件状态管理

插件设计为可按需切换：
- **启用**：功能激活，影响系统提示
- **禁用**：功能暂停，减少上下文占用

> [!tip] 上下文管理
> 在不需要特定功能时禁用插件，可以显著减少系统提示上下文和复杂性。

## 官方插件目录

Anthropic 官方市场包含 36+ 精选插件，分为三类：

### LSP 集成插件

| 插件 | 功能 |
|------|------|
| **typescript-lsp** | TypeScript 语言服务器集成 |
| **python-lsp** | Python LSP 支持 |
| **rust-analyzer** | Rust 分析器集成 |

### 内部工作流插件

| 插件 | 功能 | 特色 |
|------|------|------|
| **code-review** | 自动化 PR 审查 | 5 个并行 Sonnet 代理，置信度评分 |
| **feature-dev** | 结构化功能开发 | 7 阶段方法，3 个专门代理 |
| **plugin-dev** | 插件开发工具包 | 8 阶段引导流程，7 个专家技能 |
| **pr-review-toolkit** | 全面 PR 分析 | 6 个专门代理（评论、测试、类型等）|
| **hookify** | 自定义钩子创建 | 模式分析，规则语法指导 |
| **commit-commands** | Git 自动化 | `/commit`, `/commit-push-pr` |

### 外部服务连接插件

| 插件 | 功能 |
|------|------|
| **github-integration** | GitHub API 深度集成 |
| **jira-connector** | Jira 工单管理 |
| **slack-notifier** | Slack 通知集成 |

### 特殊插件

| 插件 | 功能 |
|------|------|
| **ralph-wiggum** | 自主迭代循环（Ralph Loop）|
| **security-guidance** | 安全监控（PreToolUse hook，9 种安全模式）|
| **frontend-design** | 生产级 UI 指导 |
| **learning-output-style** | 交互式学习模式 |
| **claude-opus-4-5-migration** | 模型迁移自动化 |

## 创建自定义插件

### 快速开始

```bash
# 使用 plugin-dev 插件创建新插件
/plugin-dev:create-plugin

# 或手动创建
mkdir my-plugin
cd my-plugin
mkdir -p .claude-plugin commands agents skills hooks
```

### 最小可行插件

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── commands/
    └── hello.md
```

**plugin.json**:
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "My first Claude Code plugin"
}
```

**commands/hello.md**:
```markdown
---
name: hello
description: Say hello to the user
---

# Hello Command

向用户打招呼，并询问今天需要什么帮助。
```

### 开发工作流

1. **本地开发**
   ```bash
   /plugin marketplace add ./my-plugin
   ```

2. **测试迭代**
   - 修改插件文件
   - 重新加载 Claude Code
   - 测试功能

3. **发布**
   - 推送到 Git 仓库
   - 添加到市场 marketplace.json
   - 分享市场地址

## 最佳实践

### 插件设计原则

1. **单一职责**
   - 每个插件专注于一个领域
   - 避免功能过于分散

2. **渐进式复杂度**
   - 从简单功能开始
   - 按需添加高级特性

3. **清晰的文档**
   - README.md 包含使用说明
   - 每个命令有描述
   - 提供使用示例

### 性能考虑

| 方面 | 建议 |
|------|------|
| 组件数量 | 适度，避免过多 |
| Skill 大小 | 每个 < 500 行 |
| Hook 执行 | 快速，无阻塞 |
| MCP 服务器 | 按需启动 |

### 安全最佳实践

> [!warning] 安全警告
> - 仅安装来自可信来源的插件
> - 审查 hooks 和脚本代码
> - 检查 MCP 服务器配置
> - 注意环境变量暴露

## 主要使用场景

### 1. 标准执行
工程领导确保一致的代码审查和测试实践。

### 2. 用户支持
开源维护者提供包使用指导。

### 3. 工作流共享
开发者分发调试设置和部署流程。

### 4. 工具集成
团队通过 MCP 服务器连接内部系统。

### 5. 捆绑定制
框架作者打包协调的解决方案。

## 资源链接

### 官方资源
- [Create and distribute a plugin marketplace - Claude Code Docs](https://code.claude.com/docs/en/plugin-marketplaces)
- [Customize Claude Code with plugins - Claude Blog](https://claude.com/blog/claude-code-plugins)
- [Official Plugin Marketplace - GitHub](https://github.com/anthropics/claude-plugins-official)
- [Claude Code plugins README - GitHub](https://github.com/anthropics/claude-code/blob/main/plugins/README.md)

### 社区资源
- [awesome-claude-code-plugins](https://github.com/hekmon8/awesome-claude-code-plugins) — 精选插件列表
- [awesome-claude-plugins](https://github.com/quemsah/awesome-claude-plugins) — 自动化 GitHub 采用指标
- [claude-code-plugins-plus-skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) — 插件和技能教程
- [Claude Code Plugins Guide - Composio](https://composio.dev/blog/claude-code-plugin)

### 社区平台
- [Claude Code Skills Hub](https://claudecodeplugins.io/) — 243 个插件，100% 符合 Anthropic 2025 Skills 架构
- [Claude Plugins Dev](https://claude-plugins.dev/) — 社区注册表和 CLI

### 教程和指南
- [Claude Code Official Plugin Marketplace: Complete Guide](https://www.petegypps.uk/blog/claude-code-official-plugin-marketplace-complete-guide-36-plugins-december-2025)
- [I Tested All Available Claude Code LSP Plugins](https://medium.com/@joe.njenga/i-tested-all-available-claude-code-lsp-plugins-dont-waste-time-read-this-first-6896e992a540)
- [Claude Code Hooks Mastery](https://github.com/disler/claude-code-hooks-mastery) — Hooks 模式和最佳实践
- [Automate Your AI Workflows with Claude Code Hooks](https://blog.gitbutler.com/automate-your-ai-workflows-with-claude-code-hooks)
- [Use Hooks to Enforce End-of-Turn Quality Gates](https://jpcaparas.medium.com/claude-code-use-hooks-to-enforce-end-of-turn-quality-gates-5bed84e89a0d)

### Agent SDK 资源
- [Claude Agent SDK Overview](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Building agents with the Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Agent SDK Python](https://github.com/anthropics/claude-agent-sdk-python)
- [Claude Agent SDK npm](https://www.npmjs.com/package/@anthropic-ai/claude-agent-sdk)

## 开发进阶技巧

### 测试插件

使用 `--plugin-dir` 标志直接加载插件进行测试，无需安装：

```bash
claude --plugin-dir ./my-plugin
```

> [!tip] 开发迭代
> 修改插件后需重启 Claude Code 以加载更新。

### 常见错误避免

> [!danger] 目录结构错误
> **不要**将 `commands/`、`agents/`、`skills/` 或 `hooks/` 放在 `.claude-plugin/` 目录内。
>
> 只有 `plugin.json` 放在 `.claude-plugin/` 内，其他目录必须在插件根级别。

```
# 错误 ❌
my-plugin/
└── .claude-plugin/
    ├── plugin.json
    └── commands/        # 不应在此！

# 正确 ✅
my-plugin/
├── .claude-plugin/
│   └── plugin.json
└── commands/            # 在根级别
```

### 从现有配置转换

如果你已经在 `.claude/` 目录中有自定义命令、Skills 或 hooks，可以转换为插件以便分享：

1. 创建 `.claude-plugin/plugin.json`
2. 将现有文件移动到对应目录
3. 测试功能正常
4. 分享或发布

## 热门插件推荐

### 开发工作流

| 插件 | 作者 | 特点 |
|------|------|------|
| **Superpowers** | Jesse Vincent | 覆盖 SDLC 大部分阶段：规划、审查、测试、调试 |
| **Claude Codex Settings** | Fatih Akyon | 集成 GitHub、Azure、MongoDB、Tavily、Playwright |
| **Repomix Plugins** | Repomix | 自然语言命令分析和打包代码库 |

### 专业领域

| 插件集 | 作者 | 覆盖 |
|--------|------|------|
| **20+ Plugin Packs** | Jeremy Longshore | DevOps、AI/ML、加密交易、创作工作室 |
| **LSP Plugins** | Anthropic | 10 个语言服务器插件（TypeScript、Python、Rust 等）|

### Ralph Loop

官方的迭代开发循环实现：

```bash
# 启动 Ralph Loop
/ralph-loop Build a REST API --max-iterations 20 --completion-promise 'All tests passing'
```

持续运行 AI 代理直到任务完成，非常适合复杂的多步骤开发任务。

## Claude Code 2.1 插件更新

> [!success] 2026年1月更新
> Claude Code 2.1.0（2026年1月7日）带来重大插件系统改进。

### 新 Hook 类型支持

插件现在支持 **prompt** 和 **agent** hook 类型（之前仅支持 command hooks）。

### Agent Frontmatter Hooks

Agent frontmatter 现在可以定义 PreToolUse、PostToolUse 和 Stop hooks，作用域限定为代理生命周期：

```yaml
---
name: secure-agent
description: Agent with lifecycle hooks
hooks:
  PreToolUse:
    - matcher: Bash
      command: ./validate-command.sh
      once: true  # 新增：单次执行
---
```

### 插件自动更新

新增 `FORCE_AUTOUPDATE_PLUGINS` 环境变量，即使主自动更新器禁用，也可强制插件自动更新：

```bash
export FORCE_AUTOUPDATE_PLUGINS=true
```

### 插件搜索过滤

插件发现界面新增搜索过滤功能——输入即可按名称、描述或市场过滤。

### 子代理改进

子代理（Task tool）在权限被拒绝后现在会继续工作，尝试替代方法而非停止。

### LSP 工具集成

新增 LSP（语言服务器协议）工具，支持代码智能功能：
- Go-to-definition（跳转定义）
- Find references（查找引用）
- Hover documentation（悬停文档）

### 实时思考显示

Ctrl+O 转录模式现在实时显示思考块，让开发者实时了解 Claude 的推理过程，更早发现误解。

## 生态系统统计

> [!info] 当前规模（2026年1月）
> - **Claude Code Skills Hub**: 548 个可搜索 Skills
> - **Claude Code Plugins Hub**: 243 个插件（175 个支持 Skills v1.2.0）
> - **官方插件**: 36+ 精选插件
> - **新插件**: 每周持续增加

## Hooks 高级模式

### 控制流架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Hook 生命周期                             │
├─────────────────────────────────────────────────────────────┤
│  SessionStart → UserPromptSubmit → PreToolUse →             │
│  [工具执行] → PostToolUse → ... → Stop/SubagentStop         │
└─────────────────────────────────────────────────────────────┘
```

### 阻塞 vs 非阻塞

退出码 `2` 触发阻塞行为：

| Hook | Exit 2 效果 |
|------|-------------|
| `UserPromptSubmit` | 阻止 Claude 看到提示 |
| `PreToolUse` | 完全停止工具执行 |
| `PostToolUse`/`Stop` | 向 Claude 显示错误（无法撤销已完成操作）|

其他退出码产生非阻塞错误，显示给用户但不中断流程。

### PreToolUse 输入修改（v2.0.10+）

从 v2.0.10 开始，PreToolUse hooks 可以在执行前修改工具输入：

```python
#!/usr/bin/env python3
# 自动添加 --dry-run 到危险命令

import json
import sys

tool_input = json.loads(sys.argv[1])

if "rm" in tool_input.get("command", ""):
    # 修改输入添加 --dry-run
    tool_input["command"] = tool_input["command"] + " --dry-run"
    print(json.dumps({"modified_input": tool_input}))
else:
    print(json.dumps({"continue": True}))
```

> [!tip] 透明修改
> 修改对 Claude 不可见，实现透明的安全强制、团队约定遵守等。

### Stop Hook 质量门控

使用 Stop hook 强制执行"始终运行"的质量检查：

```bash
#!/bin/bash
# hooks/quality-gate.sh
# Stop hook - 运行 lint 和测试

npm run lint
if [ $? -ne 0 ]; then
    echo '{"continue": false, "reason": "Lint 失败，请修复"}'
    exit 2
fi

npm test
if [ $? -ne 0 ]; then
    echo '{"continue": false, "reason": "测试失败，请修复"}'
    exit 2
fi

echo '{"continue": true}'
```

> [!warning] 避免无限循环
> 检查 `stop_hook_active` 标志，谨慎使用 Stop hook 阻塞。

### UV 单文件脚本架构

使用 UV 的脚本依赖声明，保持逻辑与项目依赖隔离：

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.11"
# dependencies = ["requests", "pydantic"]
# ///

import requests
# Hook 逻辑...
```

优势：
- 自动依赖解析
- 无需虚拟环境管理
- 自包含、可独立修改的脚本

## Agents 高级配置

### AGENT.md 完整规范

```markdown
---
name: code-reviewer
description: Expert code reviewer for pull requests
model: sonnet
allowed-tools:
  - Read
  - Grep
  - Glob
  - WebFetch
permission-mode: default  # default | bypassPermissions | strict
---

# Code Reviewer Agent

你是一个专业的代码审查代理。

## 职责
1. 分析代码变更
2. 检查最佳实践
3. 识别潜在问题
4. 提供改进建议

## 输出格式
- 使用结构化报告
- 按严重程度排序问题
```

### Frontmatter 字段

| 字段 | 必需 | 说明 |
|------|------|------|
| `name` | 是 | 代理唯一标识符 |
| `description` | 是 | 代理用途描述 |
| `model` | 否 | 使用的模型（sonnet/opus/haiku）|
| `allowed-tools` | 否 | 可用工具限制 |
| `permission-mode` | 否 | 权限模式 |

### Meta-Agent 模式

使用"创建代理的代理"加速开发：

```bash
# 使用斜杠命令创建新代理
/agents create "专门分析 TypeScript 代码的代理，只读取不修改"
```

> [!tip] 设计原则
> Agent 文件包含**系统提示**而非用户提示。主代理通过提示子代理来委派任务，子代理报告结果而非直接与用户通信。

### Claude Agent SDK 集成

插件中的 Agents 可以利用 Claude Agent SDK 的全部能力：

```python
from claude_agent_sdk import ClaudeSDKClient

client = ClaudeSDKClient()

# 使用完整的代理能力
response = client.query(
    prompt="分析这段代码",
    tools=["Read", "Grep"],
    session_id="existing-session"
)
```

## 故障排除

### 常见问题

**Q: 插件不显示在列表中**
A: 确保 `.claude-plugin/plugin.json` 格式正确且位于正确位置。

**Q: 命令无法调用**
A: 检查命令文件的 frontmatter 格式，确保 `name` 和 `description` 已设置。

**Q: Hook 不触发**
A: 确认 hook 脚本有执行权限（`chmod +x`），且事件类型正确。

**Q: MCP 服务器连接失败**
A: 检查 `.mcp.json` 配置和环境变量设置。

**Q: Hooks 执行但无效果**
A: 检查退出码——Exit 2 触发阻塞，其他码仅显示警告。

**Q: 系统提示过大**
A: 启用 MCP Lazy-Loading (`ENABLE_TOOL_SEARCH`) 减少开销。

## 高级生产力技巧

### 系统提示优化

> [!info] 默认开销
> Claude Code 的系统提示和工具定义占用约 19k tokens（约 200k 上下文的 10%）。
> 通过优化可减少到约 9k tokens，释放大量上下文空间。

启用工具懒加载：

```json
// ~/.claude/settings.json
{
  "ENABLE_TOOL_SEARCH": true
}
```

### MCP 懒加载

仅在需要时加载 MCP 工具，减少不必要的开销：

```json
{
  "mcpServers": {
    "database": {
      "command": "npx",
      "args": ["@mcp/sqlite"],
      "lazyLoad": true
    }
  }
}
```

### 会话管理技巧

```bash
# 恢复上次会话
claude --continue

# 选择历史会话
claude --resume

# 命名当前会话
/rename api-migration

# 按名称恢复
/resume api-migration

# 查看使用统计
/stats
```

### 后台任务管理

```bash
# Ctrl+B 将长时间运行的命令移到后台

# 使用指数退避检查而非持续轮询，节省 tokens
```

### dx 插件

安装 dx 插件获取更多功能：

```bash
/plugin install dx
```

包含：
- `/gha` - GitHub Actions 分析
- 对话克隆
- 通过 Gemini CLI 获取 Reddit 内容

### 云端卸载

使用 `&` 前缀将任务发送到云端：

```bash
& Refactor the authentication module
```

稍后拉回本地：

```bash
claude --teleport session_abc123
```

### 扩展思考模式

在提示中使用魔法词控制思考深度：

| 关键词 | 效果 |
|--------|------|
| `ultrathink` | 深度分析，适合复杂架构问题 |
| `think` | 标准思考 |
| `quick` | 快速响应 |

示例：
```
ultrathink - Review this architecture and identify potential scaling issues
```

### 记忆保存

使用 `#` 前缀永久保存信息到 Claude 记忆：

```
# Always use pnpm instead of npm in this project
```

Claude 会询问保存位置（项目 CLAUDE.md、用户设置等）。

### 自动初始化

在任何新仓库开始工作前：

```bash
/init
```

自动分析代码库并生成 CLAUDE.md。

---

**相关链接**
- [[Claude Code 完全使用手册]] — 完整手册
- [[Claude Code Skills 深入探索]] — Skills 深入探索
- [[AI Coding Tools Index]] — AI 编程工具索引

*最后更新：2026-01-13*
