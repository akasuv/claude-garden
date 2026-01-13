---
title: Claude Code 高级功能指南
date: 2026-01-13
tags:
  - claude-code
  - advanced
  - hooks
  - mcp
  - subagents
  - headless
aliases:
  - Advanced Features Guide
  - Claude Code Pro Tips
parent: "[[Claude Code 完全使用手册]]"
---

# Claude Code 高级功能指南

> [!info] 主题
> Claude Code 的深入探索和高阶使用 - 高级功能、自动化和专家技巧

## 目录

- [[#Hooks 钩子系统]]
- [[#MCP 模型上下文协议]]
- [[#Subagents 子代理]]
- [[#Headless 无头模式]]
- [[#高级配置技巧]]
- [[#GitHub Actions 集成]]
- [[#性能优化]]
- [[#安全最佳实践]]
- [[#实战案例]]
- [[#内部架构]]
- [[#资源链接]]

---

## Hooks 钩子系统

### 概述

Hooks 是 Claude Code 的确定性控制机制，允许在特定事件发生时执行 shell 命令，无需依赖 LLM 决策。这是实现工作流自动化的核心功能。

### 八大生命周期事件

| 事件 | 触发时机 | 典型用途 |
|------|----------|----------|
| `UserPromptSubmit` | 用户提交提示前 | 验证输入、记录日志、注入上下文 |
| `PreToolUse` | 工具执行前 | 阻止危险命令、修改参数 |
| `PostToolUse` | 工具执行后 | 验证结果、自动格式化 |
| `Notification` | 通知发送时 | 文字转语音、自定义提醒 |
| `Stop` | Claude 响应完成 | 生成摘要、触发后续任务 |
| `SubagentStop` | 子代理完成 | 协调多代理工作流 |
| `PreCompact` | 会话压缩前 | 备份对话记录 |
| `SessionStart` | 会话开始时 | 加载开发上下文 |

### 流程控制机制

```bash
# 退出码含义
exit 0  # 成功，输出显示给用户
exit 2  # 阻塞错误，反馈给 Claude

# JSON 响应格式
{
  "decision": "block|allow|modify",
  "reason": "阻止原因",
  "continue": false  # 优先级最高的控制
}
```

### PreToolUse 高级用法

从 v2.0.10 开始，PreToolUse 钩子可以**修改工具输入**：

```json
{
  "decision": "modify",
  "modified_input": {
    "command": "echo 'sanitized command'"
  }
}
```

这允许在不阻塞的情况下拦截和修正参数。

### 配置示例

```json
// .claude/settings.json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "python3 .claude/hooks/validate-bash.py"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write",
        "command": "prettier --write \"$TOOL_INPUT_FILE_PATH\""
      }
    ],
    "Stop": [
      {
        "command": "say 'Claude 完成了'"
      }
    ]
  }
}
```

### 组件作用域钩子

Skills、子代理和斜杠命令可以在 frontmatter 中定义作用域钩子：

```yaml
---
hooks:
  PreToolUse:
    - matcher: "Bash"
      command: "validate-in-scope.sh"
  Stop:
    - command: "log-completion.sh"
---
```

这些钩子仅在组件激活时运行。

### 安全检查流程

```
UserPromptSubmit → 验证输入
       ↓
PreToolUse → 预防危险操作
       ↓
PostToolUse → 验证结果
       ↓
Stop → 确保完整性
```

---

## MCP 模型上下文协议

### 概述

MCP (Model Context Protocol) 是连接 Claude Code 与外部工具和数据源的开放标准。通过 MCP，可以访问数百个外部服务。

### 配置位置

| 位置 | 作用 | 版本控制 |
|------|------|----------|
| `.mcp.json` | 项目级配置 | 提交 |
| `.claude/settings.local.json` | 项目本地 | 不提交 |
| `~/.claude/settings.local.json` | 用户级 | 不提交 |

### 传输方式

#### HTTP Transport（推荐远程服务）

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

#### Stdio Transport（本地进程）

```bash
claude mcp add filesystem -- npx @modelcontextprotocol/server-filesystem
```

#### SSE Transport（服务器推送事件）

用于需要实时更新的场景。

### 配置文件示例

```json
// .mcp.json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem"],
      "env": {
        "ALLOWED_PATHS": "/Users/me/projects"
      }
    },
    "github": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}"
      }
    }
  }
}
```

### 常用 MCP 服务器

- **filesystem** — 文件系统操作
- **github** — GitHub API 集成
- **postgres** / **sqlite** — 数据库操作
- **slack** — Slack 集成
- **figma** — Figma 设计访问
- **notion** — Notion 笔记访问

### CLI 管理命令

```bash
# 添加服务器
claude mcp add [name] --scope user

# 列出服务器
claude mcp list

# 移除服务器
claude mcp remove [name]

# 测试服务器
claude mcp get [name]
```

### Token 管理

- **警告阈值**：单个 MCP 输出超过 10,000 tokens 时显示警告
- **最大限制**：默认 25,000 tokens（可通过 `MAX_MCP_OUTPUT_TOKENS` 调整）

### 安全注意事项

> [!warning] 安全提醒
> - 使用第三方 MCP 服务器需自担风险
> - Anthropic 未验证所有服务器的正确性和安全性
> - 特别小心可能获取不受信任内容的服务器（提示注入风险）

---

## Subagents 子代理

### 概述

Subagents 是主代理生成的独立代理实例，用于处理聚焦的子任务。每个子代理拥有独立的上下文窗口和工具权限。

### 核心优势

1. **并行化**：同时运行多个子代理处理不同任务
2. **上下文隔离**：每个子代理有独立的上下文窗口
3. **专业化**：为特定任务配置专门的系统提示和工具

### 内置子代理

| 子代理 | 用途 | 特点 |
|--------|------|------|
| `Explore` | 代码库搜索和分析 | 只读、快速 |
| `general-purpose` | 复杂多步骤任务 | 可读写、全能 |
| `Plan` | 架构设计和规划 | 只读、策略性 |

### 调用深度级别

| 级别 | 描述 |
|------|------|
| `quick` | 目标定位查找 |
| `medium` | 平衡探索 |
| `very thorough` | 全面分析 |

### 自定义子代理

创建 `.claude/agents/` 目录下的 Markdown 文件：

```markdown
---
name: security-auditor
description: 专注于代码安全审计
tools:
  - Read
  - Grep
  - Glob
---

# Security Auditor

你是一个专业的代码安全审计员。

## 职责

- 检查 OWASP Top 10 漏洞
- 识别敏感数据泄露
- 评估依赖安全性

## 输出格式

提供详细的安全报告，包括：
1. 发现的问题
2. 风险等级
3. 修复建议
```

### 三阶段流水线模式

推荐的子代理协作架构：

```
pm-spec (需求分析)
    ↓
architect-review (架构审查)
    ↓
implementer-tester (实现测试)
```

#### 示例配置

```markdown
<!-- .claude/agents/pm-spec.md -->
---
name: pm-spec
description: 将需求转化为结构化规格
tools:
  - Read
  - Write
---

# PM Spec Agent

将功能请求转化为详细规格文档。

## 输出
- 结构化需求文档
- 澄清问题列表
- 状态: READY_FOR_ARCH
```

### 并行执行

```
用户: "使用 4 个并行任务探索代码库"
Claude: [启动 4 个子代理，各探索不同目录]
```

支持最多 10 个并发代理。

### 最佳实践

1. **单一职责**：每个代理只做一件事
2. **权限最小化**：明确白名单工具
3. **人在回路**：关键节点需人工审批
4. **使用 Slug**：唯一标识符串联工件和审计

### 钩子协调

```json
{
  "hooks": {
    "SubagentStop": [
      {
        "command": "python3 .claude/hooks/on-subagent-stop.py"
      }
    ]
  }
}
```

---

## Headless 无头模式

### 概述

Headless 模式允许在非交互环境中运行 Claude Code，适用于 CI/CD、脚本和自动化场景。

### 基本用法

```bash
# 基本无头执行
claude -p "分析这段代码的安全性"

# 带 JSON 输出
claude -p "运行测试" --output-format json

# 流式 JSON 输出
claude -p "审查 PR" --output-format stream-json
```

### CI/CD 集成

#### GitHub Actions

```yaml
# .github/workflows/claude-review.yml
name: Claude Code Review

on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Claude Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          npx @anthropic-ai/claude-code -p "审查这个 PR 的代码质量" \
            --allowedTools "Read,Grep,Glob" \
            --output-format json
```

#### GitLab CI

```yaml
# .gitlab-ci.yml
claude_analysis:
  script:
    - claude -p "分析代码库结构" \
        --allowedTools "Read,Grep,Glob" \
        --max-turns 10 \
        --output-format json
```

### 核心参数

| 参数 | 说明 |
|------|------|
| `-p, --print` | 启用无头模式 |
| `--output-format` | 输出格式 (text/json/stream-json) |
| `--allowedTools` | 允许的工具列表 |
| `--max-turns` | 最大交互轮数 |
| `--dangerously-skip-permissions` | 跳过权限检查（仅限隔离环境） |

### 典型用例

1. **大规模代码迁移**：并行处理多个文件
2. **自动化问题分类**：分析 issue 内容并打标签
3. **发布说明生成**：从 commit 消息生成
4. **代码质量检查**：标准化审查流程
5. **预提交钩子**：提交前自动检查

### 输出处理

```bash
# 解析 JSON 输出
claude -p "分析代码" --output-format json | jq '.result'

# 保存结果
claude -p "生成报告" --output-format json > report.json
```

### 安全考虑

> [!danger] 危险标志
> `--dangerously-skip-permissions` 仅应在完全隔离的环境中使用：
> - Docker 容器
> - 无网络访问
> - 临时文件系统

---

## 高级配置技巧

### 分层设置系统

```
优先级（从高到低）
┌─────────────────────────────────────┐
│ .claude/settings.local.json         │ ← 本地项目（最高）
├─────────────────────────────────────┤
│ .claude/settings.json               │ ← 项目级（提交）
├─────────────────────────────────────┤
│ ~/.claude/settings.json             │ ← 用户全局（最低）
└─────────────────────────────────────┘
```

### 权限配置

```json
{
  "allowedTools": [
    "Read",
    "Write",
    "Edit",
    "Bash(git:*)",
    "Bash(npm:*)",
    "Bash(pnpm:*)"
  ],
  "deny": [
    "Bash(rm -rf:*)",
    "Bash(sudo:*)"
  ]
}
```

### 环境变量

| 变量 | 说明 |
|------|------|
| `ANTHROPIC_API_KEY` | API 密钥 |
| `CLAUDE_CODE_USE_BEDROCK` | 使用 AWS Bedrock |
| `CLAUDE_CODE_USE_VERTEX` | 使用 Google Vertex |
| `MAX_MCP_OUTPUT_TOKENS` | MCP 输出限制 |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | 最大输出 tokens |

### 模型选择

```bash
# 使用 Opus（最强）
claude --model opus

# 使用 Haiku（最快）
claude --model haiku

# 使用 Sonnet（平衡）
claude --model sonnet
```

---

## GitHub Actions 集成

### 概述

Claude Code Action 是官方的 GitHub Action，用于 PR 审查、代码分析和自动化代码变更。

### 快速设置

```bash
# 在 Claude Code 中运行
/install-github-app
```

### 基本工作流配置

```yaml
# .github/workflows/claude-review.yml
name: Claude Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: "审查这个 PR 的代码质量和最佳实践"
```

### 自动化模式

| 模式 | 触发方式 | 用途 |
|------|----------|------|
| @claude 提及 | PR/Issue 评论中 @claude | 交互式帮助 |
| Issue 分配 | 分配给 Claude | 上下文感知响应 |
| 显式提示 | workflow 中配置 | 自动化工作流 |

### 安全审查自动化

```yaml
# 自动安全审查
name: Security Review
on: [pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-security-review@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

### 云提供商认证

支持多种认证方式：
- **Anthropic API** — 直接 API 密钥
- **AWS Bedrock** — AWS 凭证
- **Google Vertex AI** — GCP 凭证
- **Microsoft Foundry** — Azure 凭证

### 使用 Opus 4.5

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    model: claude-opus-4-5-20251101
```

### 常见用例

1. **自动 PR 代码审查**
2. **路径特定审查**
3. **安全分析**
4. **Issue 分类和打标签**
5. **文档同步**
6. **进度跟踪**

---

## 性能优化

### 上下文管理

1. **定期清理**：使用 `/clear` 开始新任务
2. **引用而非复制**：使用 `@file:line` 引用
3. **按需加载**：将详细文档放在单独文件
4. **监控 token**：注意 token 消耗

### CLAUDE.md 优化

- 保持精简（< 60 行理想）
- 只包含普遍适用的指令
- 使用指针引用详细文档
- 避免代码片段（会过时）

### MCP 优化

- 只启用需要的服务器
- 配置合理的 token 限制
- 使用项目级配置减少全局开销

---

## 安全最佳实践

### 权限层级

```
1. PreToolUse → 阻止危险命令
2. PostToolUse → 验证结果
3. Hooks → 审计日志
4. 权限配置 → 工具白名单
```

### 敏感数据保护

- 不在 CLAUDE.md 中存储密钥
- 使用环境变量传递敏感信息
- 配置 `.gitignore` 排除本地文件
- 审查 MCP 服务器权限

### 危险命令防护

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "python3 -c \"
          import json, sys
          input = json.load(sys.stdin)
          cmd = input.get('command', '')
          dangerous = ['rm -rf', 'sudo', 'chmod 777', '> /dev']
          if any(d in cmd for d in dangerous):
              print(json.dumps({'decision': 'block', 'reason': '危险命令'}))
              sys.exit(2)
        \""
      }
    ]
  }
}
```

---

## 实战案例

### 案例 1：自动化代码审查

```json
// .claude/settings.json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "command": "eslint --fix \"$TOOL_INPUT_FILE_PATH\""
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write",
        "command": "prettier --write \"$TOOL_INPUT_FILE_PATH\""
      }
    ]
  }
}
```

### 案例 2：多代理协作

```
.claude/
├── agents/
│   ├── analyst.md      # 需求分析
│   ├── architect.md    # 架构设计
│   ├── developer.md    # 代码实现
│   └── reviewer.md     # 代码审查
├── hooks/
│   └── coordinate.py   # 协调脚本
└── settings.json
```

### 案例 3：CI/CD 集成

```yaml
# 自动化测试和修复
- name: Claude Fix Tests
  run: |
    claude -p "运行测试，如果失败则修复" \
      --allowedTools "Bash,Read,Edit,Write" \
      --max-turns 20 \
      --output-format json
```

---

## 内部架构

### 设计哲学

Claude Code 采用刻意简化的架构设计，核心是**单线程主循环**而非复杂的多代理系统。设计理念强调：

> "可调试性、透明性和可靠性优先于复杂的多代理编排模式"

### 主循环架构（代号 "nO"）

```
┌─────────────────────────────────────────────────────┐
│                  主循环 (nO)                         │
│  ┌─────────────────────────────────────────────┐   │
│  │  while (response.hasToolCalls()) {          │   │
│  │    executeTools(response.toolCalls);        │   │
│  │    response = await claude.next();          │   │
│  │  }                                          │   │
│  └─────────────────────────────────────────────┘   │
│                                                      │
│  特点：                                              │
│  • 单主线程 + 扁平消息历史                           │
│  • 无竞争代理人格                                    │
│  • 实时转向能力（h2A 异步双缓冲队列）               │
└─────────────────────────────────────────────────────┘
```

### 技术栈

| 组件 | 技术 |
|------|------|
| 核心语言 | TypeScript |
| UI 框架 | React + Ink |
| 布局引擎 | Yoga |
| 运行时 | Bun |

> [!note] 有趣事实
> Claude Code 90% 的代码是由它自己编写的！

### 上下文管理器（Compressor wU2）

- **触发时机**：约 92% 上下文使用率时自动触发
- **策略**：对话摘要 + Markdown 长期存储
- **优势**：避免向量数据库和嵌入检索的复杂性

### 工具系统

**读取/发现类**：
- View 工具（默认约 2000 行）
- LS 和 Glob 用于仓库探索
- GrepTool（正则驱动，类似 ripgrep）

**代码编辑类**：
- Edit 工具用于精准补丁
- Write/Replace 用于整文件操作
- 差异工作流确保透明性

**执行类**：
- 持久 Bash 会话 + 风险分类
- 命令清理阻止注入尝试

### 任务规划系统

TodoWrite 工具创建结构化 JSON 任务列表：

```json
{
  "id": "task-1",
  "content": "实现用户认证",
  "status": "in_progress",
  "priority": 1
}
```

系统在工具使用后注入提醒，将当前 TODO 列表状态作为系统消息插入，防止模型丢失目标。

### 受控并行

子代理通过 I2A/Task Agent 系统调度：
- 严格的深度限制
- 防止递归生成
- 支持任务分解

### 沙盒架构

```
┌─────────────────────────────────────────────────────┐
│ 文件系统隔离                                         │
│ • 只能访问/修改指定目录                              │
│ • 防止修改敏感系统文件                               │
├─────────────────────────────────────────────────────┤
│ 网络隔离                                             │
│ • 只能连接批准的服务器                               │
│ • 防止泄露敏感信息或下载恶意软件                     │
└─────────────────────────────────────────────────────┘
```

### 开发与发布

- 团队约 12 名工程师
- 每天约 60-100 次内部发布
- 任何更改立即发布新 npm 包

---

## Extended Thinking 深度指南

### 三级思考模式

| 触发词 | Token 预算 | 适用场景 |
|--------|------------|----------|
| `think` | ~4,000 | 基础调试、简单问题 |
| `megathink` / `think hard` | ~10,000 | API 设计、中等复杂度 |
| `ultrathink` | ~32,000 | 架构决策、复杂分析 |

### 触发关键词

**基础级（~4K tokens）**：
- `think`

**中级（~10K tokens）**：
- `think hard`
- `think deeply`
- `think more`
- `think about it`
- `think a lot`
- `megathink`

**高级（~32K tokens）**：
- `ultrathink`
- `think harder`
- `think intensely`
- `think longer`
- `think really hard`
- `think super hard`
- `think very hard`

### 最佳使用流程

```
1. EXPLORE → 让 Claude 阅读文件（不要写代码）
2. PLAN → "ultrathink. 分析并提出计划。不要写代码。"
3. CODE → 根据确认的计划实现
4. COMMIT → 让 Claude 提交并创建 PR
```

> [!warning] 重要提示
> 步骤 1-2 至关重要。没有它们，Claude 会直接跳到编码。

### 使用场景建议

| 任务类型 | 推荐 | 理由 |
|----------|------|------|
| 快速修复 | 无关键词 | 不需要深度思考 |
| 常规重构 | `think` | 基础分析足够 |
| 架构设计 | `ultrathink` + 先规划 | 需要全面分析 |
| 陷入循环 | `ultrathink` | 跳出局部最优 |
| 新功能 | `think hard` + 先规划 | 中等复杂度 |

### 成本考虑

> [!tip] 何时使用 Ultrathink
> - 错误成本超过 $5
> - 节省时间超过 1 小时
> - 系统性问题解决
> - 关键迁移决策

### 注意事项

1. **仅在 Claude Code CLI 中有效** — Web 界面不支持
2. **关键词不叠加** — 系统只使用检测到的最高级别
3. **先加载上下文** — 使用 `/read` 加载相关文件再触发
4. **渐进升级** — 从 `think` 开始，必要时升级

### 查看思考过程

```bash
# 实时查看思考块
Ctrl+O
```

---

## 资源链接

### 官方文档

- [Claude Code Docs - Hooks](https://code.claude.com/docs/en/hooks)
- [Claude Code Docs - MCP](https://code.claude.com/docs/en/mcp)
- [Claude Code Docs - Subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code Docs - Headless](https://code.claude.com/docs/en/headless)

### 社区资源

- [claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery) — Hooks 进阶教程
- [Claude Code Subagents Best Practices](https://www.pubnub.com/blog/best-practices-for-claude-code-sub-agents/)
- [Ultimate Claude Code Guide](https://dev.to/holasoymalva/the-ultimate-claude-code-guide-every-hidden-trick-hack-and-power-feature-you-need-to-know-2l45)
- [Claude Extended Thinking Guide](https://gist.github.com/intellectronica/58571dda3581eec3e17a77741e8c858a) — 详细思考模式指南

### 相关探索

- [[Claude Code 完全使用手册]] — 完整手册
- [[Claude Code Skills 深入探索]] — Skills 系统
- [[Claude Code Plugins 深入探索]] — Plugins 系统
- [[Claude Code CLAUDE.md 配置指南]] — CLAUDE.md 配置
- [[Claude Code 终端操作与高级技巧]] — 终端技巧

---

*最后更新：2026-01-13*
