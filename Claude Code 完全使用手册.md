# Claude Code 完全使用手册

> Claude Code 是 Anthropic 官方推出的 AI 编程助手命令行工具，它能够理解你的代码库，通过自然语言命令帮助你更快地编写代码、执行日常任务、解释复杂代码以及处理 git 工作流。

---

## 目录

- [[#一、简介]]
- [[#二、安装与设置]]
- [[#三、认证与账户]]
- [[#四、订阅与定价]]
- [[#五、基础使用]]
- [[#六、@ 引用系统]]
- [[#七、模型选择与成本优化]]
- [[#八、会话管理与上下文]]
- [[#九、计划模式 (Plan Mode)]]
- [[#十、斜杠命令 (Slash Commands)]]
- [[#十一、Skills 技能系统]]
- [[#十二、键盘快捷键]]
- [[#十三、CLAUDE.md 记忆文件]]
- [[#十四、配置文件与权限]]
- [[#十五、沙盒与安全]]
- [[#十六、MCP (Model Context Protocol)]]
- [[#十七、Hooks 钩子系统]]
- [[#十八、内置工具参考]]
- [[#十九、IDE 集成]]
- [[#二十、子代理 (Subagents)]]
- [[#二十一、无头模式 (Headless Mode)]]
- [[#二十二、GitHub 集成]]
- [[#二十三、Claude Agent SDK]]
- [[#二十四、调试与日志]]
- [[#二十五、Git Worktrees 并行开发]]
- [[#二十六、远程会话与 Teleport]]
- [[#二十七、多代理编排]]
- [[#二十八、企业功能]]
- [[#二十九、最佳实践]]
- [[#三十、故障排除]]
- [[#三十一、环境变量参考]]
- [[#三十二、版本更新历史]]
- [[#三十三、实用技巧速查]]
- [[#三十四、常用资源链接]]

---

## 一、简介

### 什么是 Claude Code？

Claude Code 是一个 **代理式编程工具 (Agentic Coding Tool)**，运行在你的终端中。它能够：

- **理解代码库**：自动分析项目结构和代码逻辑
- **执行日常任务**：自动化重复性编程工作
- **解释复杂代码**：帮助理解难以阅读的代码
- **处理 Git 工作流**：提交、创建 PR、代码审查等
- **与 IDE 集成**：支持 VS Code、Cursor、JetBrains 等

### 使用场景

你可以通过以下方式使用 Claude Code：

1. **终端模式**：直接在命令行中运行
2. **IDE 集成**：在 VS Code 或 JetBrains IDE 中使用
3. **GitHub 集成**：在 PR 或 Issue 中 @claude 获取帮助
4. **自动化脚本**：通过 SDK 或无头模式实现自动化

---

## 二、安装与设置

### 系统要求

- **macOS**: 10.15+

### 安装方法

#### 推荐：原生安装器

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

> [!tip] 提示
> 原生安装器不需要 Node.js。只有旧版的 npm 安装方法才需要 Node.js 18.0+。

#### 旧版：npm 安装 (已弃用)

```bash
npm install -g @anthropic-ai/claude-code
```

### 验证安装

```bash
claude doctor
```

运行此命令检查安装状态和版本信息。

### 安装位置

安装完成后，Claude Code 通常位于：

- `~/.claude/bin/claude`
- 或 `~/.local/bin/claude`

### PATH 问题修复

如果出现 "command not found: claude" 错误：

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

对于 zsh 用户，替换 `.bashrc` 为 `.zshrc`。

---

## 三、认证与账户

### 认证方式

1. **Claude Pro/Max 订阅**（推荐）
   - 使用 claude.ai 账户登录
   - 运行 `claude` 后按提示进行 OAuth 认证

2. **API Key**
   - 设置环境变量 `ANTHROPIC_API_KEY`
   - 按 API 使用量付费

### 登录命令

```bash
# 交互式登录
claude
# 然后按提示完成认证

# 或在会话中使用
/login
```

### 注意事项

> [!warning] 计费说明
> 当设置了 `ANTHROPIC_API_KEY` 环境变量时，将按 API 按量付费计费，即使你已登录 Claude 订阅账户。要使用订阅额度，请确保未设置该环境变量。

### 查看状态

```bash
/status
```

在 Claude Code 会话中运行此命令查看当前认证方式。

---

## 四、订阅与定价

### 订阅计划概览

| 计划             | 价格          | 说明                       |
| -------------- | ----------- | ------------------------ |
| **Free**       | 免费          | 约 20 次搜索/天，基础功能          |
| **Pro**        | $20/月       | 5x Free 用量，含 Claude Code |
| **Max**        | $100-200/月  | 5-20x Pro 用量，最高优先级       |
| **Team**       | $25-30/用户/月 | 5 人起，共享用量池               |
| **Enterprise** | ~$60/用户/月   | 70 人起，年度合同               |

### 各计划详情

#### Free 计划
- 永久免费
- 每天约 20 次搜索
- 适合初学者和简单用例
- 使用限制最多

#### Pro 计划（$20/月）
- 约 5 倍于 Free 的用量
- 访问高端模型（Opus 4.x、长上下文 Sonnet）
- 包含 Claude Code 访问
- Projects 功能

#### Max 计划
- **$100/月**：5 倍于 Pro 的用量
- **$200/月**：20 倍于 Pro 的用量
- 最高优先级
- 高级 Claude Code 性能
- 可购买额外用量

#### Team 计划（$25-30/用户/月）
- 月付 $30/用户，年付 $25/用户
- 最少 5 个席位
- 用量池在团队成员间共享
- 基于 Pro 计划构建

#### Enterprise 计划
- 约 $60/用户（据用户报告）
- 最少 70 用户
- 仅年度合同
- SSO、审计日志、SCIM 等企业功能

### API 定价（2025 年末）

| 模型 | 输入（/百万token）| 输出（/百万token）|
|------|-------------------|-------------------|
| Opus 4.5 | $5.00 | $25.00 |
| Sonnet 4.5（≤200K）| $3.00 | $15.00 |
| Sonnet 4.5（>200K）| $6.00 | $22.50 |
| Haiku 4.5 | $1.00 | $5.00 |

### 速率限制

2025 年 8 月起实施每周速率限制：
- 主要影响不到 5% 的重度用户
- 旨在防止 24/7 持续使用
- Max 用户可以按 API 费率购买额外用量

### 5 小时滚动窗口

> [!warning] 使用配额机制
> Claude.ai 使用"5 小时滚动窗口"计算配额。从第一条消息开始计时，5 小时后发送新消息才会重置。

**各计划每 5 小时配额**：

| 计划 | 提示数/5小时 |
|------|-------------|
| Free | 2-5 次（仅 Sonnet 4）|
| Pro | 10-40 次 |
| Max 5× | 50-200 次 |
| Max 20× | 200-800 次 |

> [!info] 共享配额池
> Claude.ai 和 Claude Code 共享同一个配额池，Max 计划增加的是配额倍数而非独立配额。

### 省钱建议

1. **选择合适计划**：大多数个人用户 Pro 即可
2. **年付优惠**：Team 计划年付每月省 $5
3. **使用 Sonnet**：日常任务用 Sonnet 代替 Opus
4. **Batch API**：大批量请求可享 50% 折扣
5. **缓存提示**：重复使用的提示启用缓存

> [!info] 无季节折扣
> Claude 不提供新年折扣或季节性促销，价格全年稳定。

---

## 五、基础使用

### 启动 Claude Code

```bash
# 在当前目录启动
claude

# 在指定目录启动
claude /path/to/project

# 带初始提示启动
claude "解释这个项目的结构"

# 恢复上次会话
claude --resume
```

### 基本交互

启动后，你可以用自然语言与 Claude 对话：

```
> 这个项目是做什么的？
> 帮我找到处理用户认证的代码
> 修复 src/utils.ts 中的类型错误
> 为 login 函数添加单元测试
```

### 图片支持

Claude Code 支持图片输入：

- 使用 `Ctrl+V` 粘贴图片（macOS 上 Cmd+V 可能不工作时尝试）
- 直接引用图片文件路径

---

## 六、@ 引用系统

### 概述

@ 引用是 Claude Code 中强大的上下文管理功能，允许你直接将文件、文件夹或 MCP 资源内容引入对话。

### 文件引用

```
> @src/components/Button.tsx 这个组件有什么问题？
> 请比较 @old.js 和 @new.js 的区别
> 分析 @package.json 的依赖配置
```

**特点：**
- 自动获取并包含文件完整内容
- 支持相对路径和绝对路径
- 可在一条消息中引用多个文件

### 文件夹引用

```
> @src/components/ 这个目录的结构是怎样的？
```

引用文件夹时，Claude 会获取目录列表和文件信息，但不会自动读取所有文件内容。

### 便捷操作

| 操作 | 说明 |
|------|------|
| **Tab 补全** | 在 CLI 中输入 @ 后按 Tab 自动补全路径 |
| **拖放文件** | 直接拖动文件到 Claude Code 窗口自动插入路径 |
| **VS Code 快捷键** | 选中文本后按 `Alt+K` 插入带行号的 @-mention |

### MCP 资源引用

除本地文件外，@ 还可以引用 MCP 服务器暴露的资源：

```
> @github:issues/123 查看这个 issue
> @db:users 分析用户表结构
```

### 动态上下文加载

当使用 @ 引用文件时，Claude Code 会：
1. 包含文件内容
2. 自动加载该文件目录及父目录中的 CLAUDE.md 文件
3. 确保 Claude 获得最相关的本地上下文

### 批量引用

处理相关联的文件时，一次性引用所有相关文件：

```
> 请查看 @src/db/config.ts @src/utils/helpers.ts @docs/api.md
> 这些文件如何协同工作？
```

### 注意事项

> [!warning] 已知限制
> 使用 `/add-dir` 命令添加的新目录中的文件可能不会在 @ 补全列表中显示。

---

## 七、模型选择与成本优化

### 可用模型

Claude Code 支持多个模型，各有特点：

| 模型 | 输入价格 | 输出价格 | 适用场景 |
|------|----------|----------|----------|
| **Opus 4.5** | $5/百万token | $25/百万token | 复杂推理、大规模重构 |
| **Sonnet 4.5** | $3/百万token | $15/百万token | 日常开发（推荐默认）|
| **Haiku 4.5** | $1/百万token | $5/百万token | 代码审查、文档、高吞吐任务 |

### 模型选择策略

#### Haiku 4.5 适用场景
- 代码审查和 linting
- 文档生成
- 高吞吐量任务
- 速度优先于精度的场景

#### Sonnet 4.5 适用场景（推荐默认）
- 多文件修改
- 调试和问题排查
- 架构决策
- 通用编程任务

#### Opus 4.5 适用场景
- 大规模代码重构
- 多代理编排
- 新颖问题解决
- 高风险任务（错误代价高于 5 倍价格溢价）

### 切换模型

```bash
# 启动时指定模型
claude --model sonnet

# 会话中切换
/model opus
/model haiku
/model sonnet

# 查看可用模型选项
/model
```

#### 混合模式

使用 `/model` 命令选择第 4 项可启用混合模式：
> "Use Opus 4.5 in plan mode, Sonnet 4.5 otherwise"

在计划阶段使用 Opus，执行阶段使用 Sonnet，兼顾质量和成本。

### 性能基准 (SWE-bench)

> [!info] SWE-bench Verified
> SWE-bench Verified 是 500 个经人工验证的软件工程问题子集，是衡量编程能力的权威基准。

| 模型 | SWE-bench Verified | 备注 |
|------|-------------------|------|
| **Opus 4.5** | 80.9% | 首个突破 80% 的模型 |
| **Sonnet 4.5** | 77.2% | 200K 上下文，10 次平均 |
| **Sonnet 4.5** (1M) | 78.2% | 1M 上下文配置 |
| **Sonnet 4.5** (高计算) | 82.0% | 并行测试 + 拒绝采样 |

### 成本统计

**平均使用成本**：
- 每开发者每天约 $6
- 90% 用户日成本低于 $12

### 成本优化技巧

1. **将 Sonnet 设为默认**：节省约 40% 成本，满足 90% 开发需求
2. **策略性切换**：复杂任务临时切换到 Opus
3. **使用 Haiku 处理批量任务**：如代码审查、文档生成
4. **批量 API**：使用 Batch API 可享受 50% 折扣（Sonnet 降至 $1.50/$7.50）
5. **提示缓存**：缓存读取仅需 0.1 倍基础价格

### 高级省钱策略

| 策略 | 节省幅度 | 说明 |
|------|----------|------|
| 批量处理 | 50% | 24 小时内处理非紧急任务 |
| 提示缓存 | 90% | 缓存频繁使用的提示/文档 |
| 批量 + 缓存 | 最高 95% | 组合使用效果最佳 |

### 成本监控

```bash
# 查看当前会话成本
/cost

# 查看 token 使用详情
/context
```

> [!tip] 成本节省
> 策略性模型切换可以节省 60-80% 的使用成本。

---

## 八、会话管理与上下文

### 会话存储

所有对话自动保存在本地：
- 存储位置：`~/.claude/projects/`
- 按项目目录分组
- 保留完整消息历史和工具使用记录

### 恢复会话

```bash
# 继续当前目录最近的对话
claude --continue

# 打开会话选择器
claude --resume

# 通过会话 ID 恢复
claude -r "abc123"
claude --resume abc123
```

在会话中切换：

```
/resume
```

### 上下文窗口管理

#### 自动压缩

当上下文接近限制时，Claude Code 会自动压缩对话历史：
- 80% 容量时显示警告
- 95% 容量时自动压缩

#### 手动压缩

```
/compact
```

总结当前对话，用摘要开始新会话，减少 token 使用。

#### 清除上下文

```
/clear
```

完全重置对话，清除短期记忆。

### 上下文管理重要性

有效管理上下文可以：
- **降低成本**：减少 token 消耗
- **提高速度**：更快的响应时间
- **减少偏移**：避免旧信息干扰输出
- **防止泄露**：清理敏感信息

### 注意事项

> [!warning] 恢复会话的局限
> 使用 `--resume` 恢复会话时，所有上下文都会恢复，但长时间的会话可能导致上下文混乱，增加幻觉风险。
>
> 使用 `--continue` 或 `--resume` 时，`--system-prompt` 参数会被忽略。

---

## 九、计划模式 (Plan Mode)

### 概述

计划模式是 Claude Code 的特殊操作模式，创建只读的研究和规划阶段，在执行任何代码更改前先进行分析。

### 激活方式

**快捷键**：按 `Shift + Tab` 两次

- 第一次：切换到自动接受模式（显示 ⏵⏵）
- 第二次：进入计划模式

### 计划模式可用工具

在计划模式下，Claude 只能使用只读和研究工具：

| 工具 | 功能 |
|------|------|
| Read | 读取文件内容 |
| LS | 目录列表 |
| Glob | 文件模式搜索 |
| Grep | 内容搜索 |
| Task | 研究代理 |
| TodoRead/TodoWrite | 任务管理 |
| WebFetch | 网页内容分析 |
| WebSearch | 网络搜索 |

### 最佳使用场景

1. **多步骤实现**：需要修改多个文件的功能
2. **代码探索**：在修改前彻底了解代码库
3. **交互式开发**：与 Claude 迭代讨论方向
4. **复杂重构**：需要仔细规划的架构变更

### 工作流程

1. 按 `Shift + Tab` 两次进入计划模式
2. 描述你的需求
3. Claude 分析代码库、搜索相关文件
4. Claude 提出实现计划
5. 审查并调整计划
6. 批准后退出计划模式开始执行

### 与 Opus 配合使用

通过 `/model` 命令选择混合模式：
- 计划阶段使用 Opus 4.5（更强的推理能力）
- 执行阶段使用 Sonnet 4.5（更经济）

### 优势

- **零风险分析**：不会修改任何文件
- **全面理解**：探索架构模式和依赖关系
- **策略制定**：形成完整的实现策略
- **减少返工**：在执行前发现潜在问题

---

## 十、斜杠命令 (Slash Commands)

### 内置命令

| 命令 | 说明 |
|------|------|
| `/help` | 显示帮助信息和可用命令 |
| `/clear` | 清除当前对话上下文 |
| `/status` | 查看当前状态（认证、模型等）|
| `/config` | 打开配置界面 |
| `/login` | 登录账户 |
| `/logout` | 登出账户 |
| `/permissions` | 管理工具权限 |
| `/doctor` | 运行健康检查 |
| `/bug` | 报告问题 |
| `/terminal-setup` | 配置终端快捷键 |
| `/ide` | 连接到当前 IDE |
| `/install-github-app` | 安装 GitHub 应用进行 PR 审查 |

### 自定义斜杠命令

你可以创建自己的斜杠命令，存储为 Markdown 文件。

#### 存储位置

- **项目级命令**：`.claude/commands/`（仅当前项目可用）
- **个人级命令**：`~/.claude/commands/`（所有项目可用）

#### 创建命令

1. 创建目录：`mkdir -p .claude/commands`
2. 创建命令文件：`.claude/commands/my-command.md`
3. 用自然语言编写指令

#### 示例：创建 /push 命令

`.claude/commands/push.md`:

```markdown
请执行以下操作：
1. 暂存所有更改 (git add .)
2. 根据更改内容生成提交信息
3. 创建提交
4. 推送到远程仓库
```

#### 使用参数

在命令中使用 `$ARGUMENTS` 占位符：

`.claude/commands/review.md`:

```markdown
请审查 $ARGUMENTS 文件的代码，检查：
1. 代码质量和可读性
2. 潜在的 bug
3. 性能问题
4. 安全隐患
```

使用方式：`/review src/auth.ts`

#### 命名空间

使用子目录创建命名空间：

```
.claude/commands/
├── git/
│   ├── push.md      → /git:push
│   └── pr.md        → /git:pr
└── test/
    ├── unit.md      → /test:unit
    └── e2e.md       → /test:e2e
```

---

## 十一、Skills 技能系统

> [!tip] 深入探索
> 更多高级内容请参见 [[Claude Code Skills 深入探索]]

### 概述

Skills（技能）是模块化的能力扩展，通过指令、元数据和可选资源打包，Claude 会在相关时自动使用。

### Skills vs 斜杠命令

| 特性 | Skills | 斜杠命令 |
|------|--------|----------|
| **触发方式** | Claude 自动根据请求触发 | 需要用户显式输入 `/command` |
| **复杂度** | 可包含脚本、模板等资源 | 通常是简单的指令文件 |
| **用途** | 教 Claude 如何完成任务 | 快速执行常用操作 |

### Skills vs MCP

- **MCP**：提供工具（连接数据库、API等）
- **Skills**：教 Claude 如何使用工具（数据模型、查询模式等）

### Skill 目录结构

```
my-skill/
├── SKILL.md           # 主技能文件（必需）
├── scripts/           # 可选：可执行脚本
│   └── helper.py
└── resources/         # 可选：支持文件
    └── template.json
```

### SKILL.md 格式

```yaml
---
name: code-review
description: 执行代码审查，检查风格、安全和性能问题
model: sonnet                    # 可选：指定模型
allowed-tools: Read, Grep, Glob  # 可选：限制工具
version: 1.0.0                   # 可选：版本号
disable-model-invocation: false  # 可选：禁止自动触发
---

## 代码审查指南

1. 检查代码风格一致性
2. 查找潜在安全问题
3. 评估性能影响
...
```

### Frontmatter 字段

| 字段 | 必需 | 说明 |
|------|------|------|
| `name` | 是 | 技能名称 |
| `description` | 是 | 描述何时使用此技能 |
| `model` | 否 | 指定使用的模型 |
| `allowed-tools` | 否 | 限制可用工具 |
| `version` | 否 | 版本追踪 |
| `disable-model-invocation` | 否 | 设为 true 时只能手动触发 |
| `context` | 否 | `fork` 实现隔离上下文（v2.1.0+）|

### Skills 存储位置

**项目 Skills**（团队共享）：
```
.claude/skills/
├── code-review/
│   └── SKILL.md
└── testing/
    └── SKILL.md
```

提交到版本控制后，克隆仓库的人都能使用。

**个人 Skills**：
```
~/.claude/skills/
```

### 渐进式披露

Skills 使用智能加载机制：

1. **元数据扫描**：Claude 始终看到技能名称和描述（~100 tokens）
2. **按需加载**：相关时加载完整指令（<5k tokens）
3. **资源延迟加载**：执行时才加载脚本和模板

### 热重载（v2.1.0+）

新建或更新的 Skills 无需重启会话即可生效。

### 示例：数据库技能

```yaml
---
name: database-queries
description: 帮助编写和优化数据库查询
allowed-tools: Read, Bash(psql:*)
---

## 数据库架构

- users: id, email, created_at
- orders: id, user_id, total, status

## 查询规范

- 始终使用参数化查询
- 大表查询必须有索引
- 返回结果限制 1000 行
```

### 管理命令

```bash
# 查看可用技能
/skills

# 手动触发技能（如果设置了 disable-model-invocation）
/skill-name
```

### 社区资源

- [Anthropic Skills 仓库](https://github.com/anthropics/skills)
- [Awesome Claude Skills](https://github.com/travisvn/awesome-claude-skills)

### 插件系统 (Plugins)

> [!info] 发布时间
> 插件系统于 2025 年 10 月发布公开测试版。

> [!tip] 深入探索
> 更多高级内容请参见 [[Claude Code Plugins 深入探索]]

插件是可分享的扩展包，将斜杠命令、技能、代理、Hooks 和 MCP 服务器打包为一个可安装单元。

#### 插件目录结构

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json    # 插件清单（必需）
├── commands/          # 斜杠命令
├── agents/            # 专门代理
├── hooks/             # 自定义钩子
├── scripts/           # 脚本文件
└── .mcp.json          # MCP 服务器配置
```

#### 插件管理命令

```bash
# 添加插件市场
/plugin marketplace add anthropics/claude-code

# 浏览和安装插件
/plugin
/plugin install plugin-name

# 启用/禁用/移除
/plugin enable plugin-name
/plugin disable plugin-name
/plugin remove plugin-name
```

#### 插件市场

社区已建立多个插件市场：

- [Claude Plugin Ecosystem Hub](https://github.com/pluginagentmarketplace/claude-plugin-ecosystem-hub) - 500+ 插件索引
- [Claude Code Plugins Plus Skills](https://github.com/jeremylongshore/claude-code-plugins-plus-skills) - 80+ 专门代理

> [!tip] 无需手动配置
> 插件自动处理 MCP 服务器设置，消除跨项目的手动配置。

---

## 十二、键盘快捷键

### 基础控制

| 快捷键 | 功能 |
|--------|------|
| `Esc` | 停止当前操作 |
| `Esc Esc` (双击) | 调出历史消息列表 |
| `Shift + Enter` | 换行（不发送） |
| `Ctrl + V` | 粘贴图片 |
| `↑` / `↓` | 浏览历史命令 |
| `Tab` | 自动补全 |
| `Ctrl + C` | 取消当前操作 |
| `Ctrl + C Ctrl + C` | 强制退出 |
| `Ctrl + D` | 退出 Claude Code |
| `Ctrl + B` | 将命令移至后台运行 |
| `?` | 显示可用快捷键 |

### Bash 风格编辑

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + A` | 跳到行首 |
| `Ctrl + E` | 跳到行尾 |
| `Option + F` | 向前跳一个单词 |
| `Option + B` | 向后跳一个单词 |
| `Ctrl + W` | 删除前一个单词 |

### macOS 终端配置

要使用 Option 键快捷键，需要配置终端：

**iTerm2:**
Settings → Profiles → Keys → 将 Left/Right Option 设为 "Esc+"

**Terminal.app:**
Settings → Profiles → Keyboard → 勾选 "Use Option as Meta Key"

### Shift+Enter 设置

在 iTerm2、WezTerm、Ghostty、Kitty 中开箱即用。

其他终端（VS Code、Alacritty、Zed、Warp）需要运行：

```
/terminal-setup
```

### 状态栏自定义

状态栏显示当前模型、token 使用量、会话成本和连接状态。

#### 内置样式

通过 `/config` 命令设置状态栏样式：

| 样式 | 显示内容 |
|------|----------|
| Minimal | 仅模型名称 |
| Standard | 模型 + token |
| Detailed | 模型 + token + 成本 + 延迟 |
| Hidden | 隐藏状态栏 |

#### 主题设置

Claude Code 自动适应终端主题。强制指定主题：

```bash
export CLAUDE_CODE_THEME=dark
# 或
export CLAUDE_CODE_THEME=light
```

#### 第三方状态栏工具

社区开发了多个增强状态栏工具：

- **[ccstatusline](https://github.com/sirmalloc/ccstatusline)** - Powerline 风格，支持多行配置
- **[claude-code-statusline](https://github.com/rz1989s/claude-code-statusline)** - 实时成本追踪，内置主题
- **[Oh My Posh 集成](https://ohmyposh.dev/blog/oh-my-posh-claude-code-integration)** - 与 Oh My Posh 无缝集成

#### 自定义状态栏脚本

在 `~/.claude/settings.json` 中配置自定义脚本：

```json
{
  "statusLine": {
    "type": "command",
    "command": "your-script.sh",
    "padding": 0
  }
}
```

Claude Code 通过 stdin 传递 JSON 数据（模型信息、token 计数、成本等），脚本输出显示在状态栏。

---

## 十三、CLAUDE.md 记忆文件

### 概述

`CLAUDE.md` 是 Claude Code 自动读取的特殊文件，用于在每次会话开始时提供上下文信息。

### 文件层级

Claude Code 支持多层记忆文件，优先级从高到低：

1. **用户级**：`~/.claude/CLAUDE.md`
   - 全局偏好设置，所有项目共享

2. **项目级**：`./CLAUDE.md`
   - 团队共享的项目规则，可提交到版本控制

3. **本地项目级**：`./CLAUDE.local.md`
   - 个人的项目偏好，自动加入 .gitignore

### 最佳实践

#### 保持精简

记忆文件会占用上下文窗口，只包含每次会话都需要的信息：

```markdown
# 项目规范

## 代码风格
- 使用 2 空格缩进
- 优先使用 TypeScript
- 函数使用 camelCase 命名

## 测试
- 运行测试：`npm test`
- 测试文件放在 `__tests__` 目录

## 重要文件
- API 路由：`src/routes/`
- 数据库模型：`src/models/`
```

#### 具体化

```markdown
# 好的写法
- 使用 2 空格缩进
- 日期格式使用 ISO 8601

# 不好的写法
- 正确格式化代码
- 使用合适的日期格式
```

#### 渐进式披露

不要把所有信息都放在 CLAUDE.md 中，可以引用其他文档：

```markdown
# 架构

详细架构说明见 @docs/architecture.md

# API 设计

API 设计规范见 @docs/api-design.md
```

#### 使用导入

CLAUDE.md 支持导入其他文件：

```markdown
# 项目规范

@rules/code-style.md
@rules/testing.md
@rules/security.md
```

导入支持最多 5 层嵌套。

### 内容建议

一个好的 CLAUDE.md 应该包含：

- 项目简介和目的
- 技术栈和框架
- 代码风格规范
- 测试命令和约定
- 构建和部署流程
- 重要的项目特定规则

### 大小限制

建议核心记忆文件控制在 500 行以内。前沿模型可以较好地遵循约 150-200 条指令。

### 规则目录

对于大型项目，可以使用 `.claude/rules/` 目录组织规则文件：

```
.claude/
└── rules/
    ├── code-style.md
    ├── testing.md
    ├── security.md
    └── api-design.md
```

所有 `.md` 文件会自动加载为项目记忆，与 CLAUDE.md 同等优先级。

### 上下文腐烂 (Context Rot)

> [!warning] 注意
> 当上下文窗口过满时，模型输出质量会下降，这种现象称为"上下文腐烂"。

**预防措施：**

1. **按需加载**：临时性内容放在 `docs/` 文件夹，用 `@docs/filename.md` 按需引用
2. **定期清理**：使用 `/clear` 命令开始新任务
3. **精简记忆**：只在 CLAUDE.md 中保留每次会话都需要的内容

### 快速记忆模式

在提示中使用 `#` 前缀可以快速添加到记忆：

```
# 所有 API 响应必须使用 snake_case
```

这条信息会被保存到记忆文件中。

### Bootstrap 模式

对新项目使用 `/init` 命令，Claude 会分析代码库并生成全面的初始 CLAUDE.md：

```bash
# 在项目根目录
/init
```

这相当于让 Claude "采访"你的代码库并记录笔记。

### 深入探索

更多关于 CLAUDE.md 的高级配置和最佳实践，请参阅：
- [[Claude Code CLAUDE.md 配置指南]] — 完整的 CLAUDE.md 配置最佳实践指南

---

## 十四、配置文件与权限

### 配置文件位置

Claude Code 使用分层配置系统：

| 位置 | 作用 | 优先级 |
|------|------|--------|
| `~/.claude/settings.json` | 用户全局设置 | 最低 |
| `.claude/settings.json` | 项目设置（提交到版本控制）| 中 |
| `.claude/settings.local.json` | 本地项目设置（不提交）| 最高 |

### 配置示例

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
    "Bash(rm -rf:*)"
  ]
}
```

### 权限管理

#### 使用命令管理

```bash
# 查看权限列表
/permissions list

# 添加权限
/permissions add Edit
/permissions add Bash(git commit:*)

# 移除权限
/permissions remove Bash(rm:*)
```

#### CLI 参数

```bash
# 允许特定工具
claude --allowedTools Read,Write,Edit

# 禁止特定工具
claude --disallowedTools "Bash(rm:*)"
```

### 工具权限模式

权限支持通配符模式：

- `Read` - 允许所有读取操作
- `Bash(git:*)` - 允许所有 git 命令
- `Bash(npm test:*)` - 只允许 npm test 相关命令
- `WebFetch` - 允许网络请求

### 企业管理设置

企业版支持托管设置文件：

- **macOS**: `/Library/Application Support/ClaudeCode/managed-settings.json`

这些设置无法被用户或项目设置覆盖。

---

## 十五、沙盒与安全

### 概述

沙盒 (Sandboxing) 创建预定义的边界，让 Claude 在其中更自由地工作，无需每个操作都请求权限。

> [!success] 效率提升
> 在 Anthropic 内部使用中，沙盒模式安全地减少了 84% 的权限提示。

### 启用沙盒

```
/sandbox
```

打开菜单选择沙盒模式。

### 沙盒模式

#### 自动允许模式 (Auto-allow)

- Bash 命令尝试在沙盒内运行
- 自动允许，无需权限提示
- 无法沙盒化的命令（如需要网络访问）回退到常规权限流程

### 安全架构

沙盒基于操作系统级别的特性构建：

| 边界 | 功能 |
|------|------|
| **文件系统隔离** | Claude 只能访问/修改特定目录 |
| **网络隔离** | Claude 只能连接到批准的服务器 |

底层实现：
- **Linux**: bubblewrap
- **macOS**: seatbelt

### 安全最佳实践

#### 权限配置原则

1. **默认 = 询问**：未匹配规则时始终询问
2. **使用允许列表优先**：作为第一道防线
3. **拒绝列表仅作补充**：在允许列表基础上使用

#### 推荐安全设置

```json
{
  "allowedDirectories": ["./"],
  "deniedDirectories": [
    "~/.ssh",
    "~/.aws",
    "~/.config",
    "/etc",
    "/var"
  ],
  "allowedDomains": ["github.com", "npm.registry.org"]
}
```

#### 最小权限原则

- Claude Code 默认只能访问启动目录及其子文件夹
- 给 MCP 服务器只授予最小必需权限
- 对数据库使用只读访问（除非必需写入）

### 安全警告

> [!danger] 文件系统权限升级风险
> 过于宽松的写权限可能导致权限升级攻击。避免允许写入：
> - `$PATH` 中的可执行文件目录
> - 系统配置目录
> - 用户 shell 配置文件（`.bashrc`、`.zshrc`）

> [!warning] Linux 沙盒强度
> Linux 实现提供强文件系统和网络隔离，但包含用于 Docker 环境的 `enableWeakerNestedSandbox` 模式。此选项显著削弱安全性，仅在有其他隔离措施时使用。

### 高安全环境建议

处理不受信任代码时：

1. 禁用所有 hooks
2. 只批准安全的 MCP 服务器
3. 积极使用拒绝规则
4. 保持短期会话记录（7-14天）
5. 在 VM 或容器化开发环境中运行

### 主要安全威胁

> [!danger] 核心安全风险
> 使用 Claude Code 时需警惕以下威胁：

| 威胁类型 | 说明 |
|----------|------|
| **命令注入** | 恶意提示可能触发破坏性命令 |
| **数据泄露** | 无限制访问可能泄露 `.env`、凭证文件 |
| **持久化** | 恶意代码通过 hooks/MCP 重新注入 |
| **提示注入** | 隐藏在输入中的恶意指令覆盖预期行为 |

### 三层权限模型

```json
{
  "permissions": {
    "allow": ["Read", "Glob", "Grep"],
    "ask": ["git push", "docker run", "npm publish"],
    "deny": ["WebFetch(curl:*)", "./secrets/**", "rm -rf"]
  }
}
```

- **Allow（允许）**：无害的只读操作，自动批准
- **Ask（询问）**：有风险但有用的操作，需确认
- **Deny（拒绝）**：危险操作，完全阻止

### 防御措施清单

1. **运行环境隔离**
   - 使用 Docker 或 VM 运行 Claude Code
   - 创建专用用户账户限制文件访问

2. **敏感数据保护**
   - 使用密钥管理工具而非明文文件
   - 拒绝访问 `~/.ssh`、`~/.aws`、`~/.config`

3. **网络限制**
   - 默认阻止 `curl`、`wget` 等命令
   - 只允许访问必要的域名

4. **监控审计**
   - 监控异常文件修改和网络活动
   - 保留会话记录用于事后分析

### 安全核心原则

> [!tip] 黄金法则
> **像对待不受信任但能力强大的实习生一样对待 Claude Code**——只给予最小必要权限，沙盒化运行，定期审计。

---

## 十六、MCP (Model Context Protocol)

### 概述

MCP (Model Context Protocol) 允许通过外部服务器扩展 Claude Code 的功能，提供自定义工具和能力。

### 配置位置

- **项目级**：`.mcp.json`（版本控制）
- **项目本地**：`.claude/settings.local.json`
- **用户级**：`~/.claude/settings.local.json`

### 配置方法

#### 使用 CLI

```bash
# 添加服务器
claude mcp add <name> --scope user

# 列出服务器
claude mcp list

# 移除服务器
claude mcp remove <name>

# 测试服务器
claude mcp get <name>
```

#### 使用配置文件

在项目根目录创建 `.mcp.json`：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-filesystem"],
      "env": {
        "ALLOWED_PATHS": "/Users/me/projects"
      }
    },
    "database": {
      "command": "node",
      "args": ["./mcp-servers/database.js"],
      "env": {
        "DB_CONNECTION": "postgresql://localhost/mydb"
      }
    }
  }
}
```

### 传输类型

MCP 支持多种传输协议：

- **stdio**：标准输入/输出
- **SSE**：Server-Sent Events
- **HTTP**：HTTP 传输

### 环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `MCP_TIMEOUT` | 服务器启动超时（毫秒）| - |
| `MAX_MCP_OUTPUT_TOKENS` | 最大输出 token 数 | 25000 |

### 常用 MCP 服务器

- `@modelcontextprotocol/server-filesystem` - 文件系统访问
- `@modelcontextprotocol/server-github` - GitHub 集成
- `@modelcontextprotocol/server-postgres` - PostgreSQL 数据库
- `@modelcontextprotocol/server-sqlite` - SQLite 数据库

---

## 十七、Hooks 钩子系统

### 概述

Hooks 是用户定义的 shell 命令，在 Claude Code 生命周期的特定时刻执行，提供对行为的精确控制。

> [!warning] 风险提示
> Hooks 会在系统上自动执行任意 shell 命令。使用前请确保理解其影响，你需要对配置的命令负全责。

### Hook 类型

#### PreToolUse

在工具执行**之前**运行。

**功能：**
- 允许、拒绝或询问工具使用
- 修改工具输入参数（v2.0.10+）

**退出码：**
- 0: 继续执行
- 2: 阻止执行并显示错误给 Claude

**示例：** 阻止删除重要文件

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "command": "node ./hooks/protect-files.js"
      }
    ]
  }
}
```

#### PostToolUse

在工具执行**成功后**运行。

**功能：**
- 验证结果
- 格式化输出
- 清理和日志记录

**注意：** 无法阻止已执行的操作。

**示例：** 代码编辑后运行 linter

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": "npm run lint -- --fix"
      }
    ]
  }
}
```

#### Notification

当 Claude Code 发送通知时运行。

**常用 matcher：**
- `permission_prompt` - 权限请求通知

#### 其他 Hook 类型

| Hook | 触发时机 | 版本 |
|------|----------|------|
| `UserPromptSubmit` | 用户提交提示时 | - |
| `PermissionRequest` | Claude 请求权限时 | v2.0.45+ |
| `Stop` | Claude 完成响应时 | - |
| `SubagentStop` | 子代理完成时 | v1.0.41+ |
| `SessionEnd` | 会话终止时 | - |

### 配置示例

在 settings.json 中配置：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "echo '即将执行命令'"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit",
        "command": "./hooks/format-code.sh"
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt",
        "command": "notify-send 'Claude 需要权限'"
      }
    ]
  }
}
```

---

## 十八、内置工具参考

### 概述

Claude Code 代理可以使用以下内置工具来完成任务。了解每个工具的功能有助于更好地与 Claude 协作。

### 文件操作工具

| 工具 | 功能 | 说明 |
|------|------|------|
| **Read** | 读取文件 | 支持代码、图片、PDF、Jupyter notebook |
| **Write** | 创建新文件 | 需要先 Read 已存在的文件 |
| **Edit** | 编辑现有文件 | 精确字符串替换 |
| **MultiEdit** | 批量编辑 | 一次性修改多处 |
| **NotebookEdit** | 编辑 Jupyter | 修改 notebook 单元格 |

### 搜索工具

| 工具 | 功能 | 说明 |
|------|------|------|
| **Glob** | 文件模式匹配 | 按名称模式查找文件（如 `*.ts`）|
| **Grep** | 内容搜索 | 基于 ripgrep 的高性能文本搜索 |
| **LS** | 目录列表 | 查看目录结构 |

### 执行工具

| 工具 | 功能 | 说明 |
|------|------|------|
| **Bash** | 执行 shell 命令 | git、npm、docker 等终端操作 |
| **Task** | 启动子代理 | 复杂多步骤任务的自主处理 |

### 网络工具

| 工具 | 功能 | 说明 |
|------|------|------|
| **WebFetch** | 获取网页内容 | 获取并分析 URL 内容 |
| **WebSearch** | 网络搜索 | 搜索最新信息 |

### 任务管理工具

| 工具 | 功能 | 说明 |
|------|------|------|
| **TodoRead** | 读取待办列表 | 查看当前任务状态 |
| **TodoWrite** | 管理待办列表 | 创建和更新任务列表 |

### 权限配置建议

```json
{
  "allowedTools": [
    "Read",
    "Glob",
    "Grep",
    "LS",
    "WebFetch"
  ],
  "askTools": [
    "Write",
    "Edit",
    "MultiEdit",
    "Bash(git:*)",
    "Bash(npm:*)"
  ],
  "denyTools": [
    "Bash(rm -rf:*)",
    "Bash(sudo:*)",
    "Bash(curl:*)"
  ]
}
```

### 工具使用原则

1. **优先使用专用工具**
   - 读文件用 `Read`，不用 `cat`
   - 搜索用 `Grep`，不用 `grep` 命令
   - 编辑用 `Edit`，不用 `sed`

2. **Bash 保留用于真正的 shell 操作**
   - git 操作
   - 包管理（npm、pip）
   - 构建和测试命令

3. **搜索工具选择**
   - 按文件名搜索 → `Glob`
   - 按内容搜索 → `Grep`
   - 复杂探索任务 → `Task`（Explore 代理）

---

## 十九、IDE 集成

### 支持的 IDE

Claude Code 集成支持以下 IDE：

- VS Code
- Cursor
- Windsurf
- VSCodium
- JetBrains 系列（IntelliJ IDEA、WebStorm、PyCharm 等）

### VS Code 集成

#### 自动安装

1. 打开 VS Code 的集成终端
2. 运行 `claude`
3. 扩展会自动安装

#### 手动安装

1. 按 `Cmd+Shift+X`
2. 搜索 "Claude Code"
3. 点击安装

#### 功能特性

- 在接受前审查和编辑 Claude 的计划
- 自动接受编辑
- 使用 `@` 提及文件和行范围
- 访问对话历史
- 在多个标签页或窗口中打开对话

### Cursor 集成

1. 确保 `cursor` 命令可用
   - 运行命令面板中的 "Install 'cursor' to shell"
2. 从集成终端运行 `claude`
3. 扩展会自动安装

### JetBrains 集成

1. 打开 Settings → Plugins → Marketplace
2. 搜索 "Claude Code [Beta]"
3. 安装并重启 IDE
4. 在终端中运行 `claude`
5. 进入 Settings → Tools → Claude Code [Beta] 配置命令路径

#### 远程开发

对于 JetBrains Remote Dev，需要在远程主机上安装 Claude Code 插件。

### 通用配置

#### 使用 IDE Diff 视图

```
/config
```

将 Diff tool 设置为 "auto" 以使用 IDE 的差异视图。

#### 从外部终端连接

如果从外部终端启动 Claude Code：

```
/ide
```

此命令将 Claude Code 连接到当前打开的 IDE。

#### 会话共享

扩展和 CLI 共享同一对话历史。要在 CLI 中继续扩展会话：

```bash
claude --resume
```

---

## 二十、子代理 (Subagents)

### 概述

Claude Code 可以启动子代理来处理特定任务。子代理是独立的 Claude 实例，具有特定的工具和上下文。

### 内置子代理

#### Explore 代理

快速、只读的代理，专门用于搜索和分析代码库。

**用途：**
- 搜索文件和代码
- 理解代码结构
- 回答关于代码库的问题

**特点：**
- 只读，不修改文件
- 速度快，适合探索任务

#### Plan 代理

用于计划模式下的代码库研究。

**用途：**
- 收集实现计划所需的上下文
- 理解现有架构
- 识别受影响的文件

#### General-purpose 代理

通用代理，可处理复杂的多步骤任务。

**用途：**
- 需要探索和修改的任务
- 需要复杂推理的任务
- 多个依赖步骤的任务

### 自定义子代理

你可以在 `.claude/agents/` 目录下创建自定义子代理：

```
.claude/agents/
├── doc-reviewer.md
├── test-runner.md
└── security-checker.md
```

### 子代理限制

- 子代理不能生成或执行分步计划
- 没有交互式 "思考" 模式
- 无法产生其他子代理（防止无限嵌套）
- 中间输出不可见，直到执行完成

---

## 二十一、无头模式 (Headless Mode)

### 概述

无头模式用于非交互式场景，如 CI/CD、pre-commit hooks、构建脚本和自动化。

### 基本用法

```bash
# 简单查询
claude -p "这个项目有多少个文件？"

# 执行任务
claude -p "运行测试并报告结果"

# JSON 流输出
claude -p "分析代码质量" --output-format stream-json
```

### 常用参数

| 参数 | 说明 |
|------|------|
| `-p <prompt>` | 提供提示并启用无头模式 |
| `--output-format` | 输出格式：`text`、`json`、`stream-json` |
| `--allowedTools` | 允许的工具列表 |
| `--disallowedTools` | 禁止的工具列表 |
| `--max-turns` | 最大交互轮数 |

### 自动化示例

#### CI 中运行代码审查

```yaml
# .github/workflows/review.yml
- name: Code Review
  run: |
    claude -p "审查此 PR 的代码更改，检查潜在问题" \
      --output-format json > review.json
```

#### Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

claude -p "检查暂存的更改是否有安全问题" \
  --allowedTools Read,Grep \
  --output-format text
```

#### 批量处理

```bash
# 批量修复 lint 错误
for file in $(find src -name "*.ts"); do
  claude -p "修复 $file 中的 lint 错误"
done
```

### 注意事项

- 无头模式不会在会话间保持状态
- 适合单次任务执行
- 可以通过 SDK 实现更复杂的自动化

---

## 二十二、GitHub 集成

### 概述

Claude Code 提供深度 GitHub 集成，支持：

- PR 代码审查
- Issue 处理
- 自动化工作流
- @claude 提及

### 快速设置

在 Claude Code 中运行：

```
/install-github-app
```

按提示完成 GitHub App 安装和密钥配置。

### GitHub Actions

#### 安装

使用官方 Action：[anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)

#### 基本配置

```yaml
# .github/workflows/claude.yml
name: Claude Code Review

on:
  pull_request:
    types: [opened, synchronize]
  issue_comment:
    types: [created]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

#### 触发方式

1. **PR 自动审查**：每次 PR 打开或更新时
2. **评论触发**：在评论中 @claude
3. **Issue 处理**：在 Issue 中 @claude

### 功能

| 功能 | 说明 |
|------|------|
| 代码审查 | 分析 PR 更改并提供改进建议 |
| 代码实现 | 实现简单修复、重构和新功能 |
| 问题解答 | 回答关于代码、架构的问题 |
| 安全分析 | 检查潜在安全问题 |

### 配置选项

#### 使用 CLAUDE.md

在仓库根目录创建 `CLAUDE.md` 定义审查标准：

```markdown
# PR 审查规则

## 代码质量
- 检查代码是否遵循项目风格指南
- 确保有适当的错误处理
- 验证测试覆盖率

## 安全
- 检查 SQL 注入风险
- 验证输入验证
- 检查敏感数据处理
```

#### Workflow 参数

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
    prompt: "专注于安全和性能问题"
    model: "claude-sonnet-4-20250514"
```

### 安全最佳实践

- 始终使用 GitHub Secrets 存储 API 密钥
- 限制 Action 权限为最小必需
- 对外部贡献者使用额外审查

---

## 二十三、Claude Agent SDK

### 概述

Claude Agent SDK（原 Claude Code SDK）允许你以编程方式使用 Claude Code 的能力构建 AI 代理。

### 安装

```bash
npm install @anthropic-ai/claude-agent-sdk
```

> [!info] 迁移说明
> 如果你使用的是旧包 `@anthropic-ai/claude-code`，需要迁移：
> ```bash
> npm uninstall @anthropic-ai/claude-code
> npm install @anthropic-ai/claude-agent-sdk
> ```

### 基本用法

#### TypeScript 示例

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

// 基本查询（流式）
async function main() {
  for await (const message of query({ prompt: "分析这段代码" })) {
    console.log(message);
  }
}

main();
```

#### 配置选项

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

const result = await query({
  prompt: "重构这个函数",
  cwd: "/path/to/project",
  allowedTools: ["Read", "Write", "Edit"],
  maxTurns: 10,
});
```

### 多轮对话

SDK v2 提供了简化的 `send()` 和 `receive()` 接口：

```typescript
import { createSession } from "@anthropic-ai/claude-agent-sdk";

const session = createSession();

// 发送消息
await session.send("解释这个项目结构");

// 接收响应
for await (const message of session.receive()) {
  console.log(message);
}

// 继续对话
await session.send("现在添加一些测试");
```

### 社区 SDK

除官方 SDK 外，还有社区开发的 TypeScript SDK：

- `claude-code-js` - 非官方 JavaScript/TypeScript SDK
- `@instantlyeasy/claude-code-sdk-ts` - 链式 API 风格的 SDK

---

## 二十四、调试与日志

### 概述

Claude Code 提供多种调试和日志选项，帮助诊断问题和理解 AI 交互过程。

### Verbose 模式

```bash
# 启动时启用详细日志
claude --verbose

# 查看完整的交互生命周期
claude --verbose --mcp-debug
```

**Verbose 模式显示的内容：**
- 参数解析和验证检查
- 初始配置加载
- 项目结构扫描过程
- 上下文窗口构建
- 工具调用详情

### Debug 模式

```bash
# 使用 debug 标志
claude --debug

# 或设置环境变量
export ANTHROPIC_LOG=debug
```

### MCP 调试

```bash
# 调试 MCP 配置问题
claude --mcp-debug
```

### 常用调试别名

```bash
# 添加到 ~/.bashrc 或 ~/.zshrc
alias claude-debug='claude --verbose --disable-all-tools'
alias claude-trace='claude --verbose --mcp-debug'
```

### 实时思考过程查看

在会话中按 `Ctrl+O` 可以查看 Claude 的思考过程（Transcript 模式），显示实时的 thinking block。

### 注意事项

> [!warning] 生产环境
> 建议在生产环境关闭 verbose 模式以获得更简洁的输出。

> [!info] 已知问题
> 当项目 `.env` 文件中包含 `DEBUG=True` 时，Claude Code 可能自动启用 debug 模式。

---

## 二十五、Git Worktrees 并行开发

### 概述

Git worktrees 允许你同时检出同一仓库的多个分支到不同目录，配合 Claude Code 可以实现真正的并行开发。

### 基本概念

与多次克隆仓库不同，worktrees 共享单一的 `.git` 数据库，只创建必要的工作文件，节省空间和时间。

### 基本命令

```bash
# 创建新的 worktree
git worktree add ../project-feature-a feature-a

# 列出所有 worktrees
git worktree list

# 删除 worktree
git worktree remove ../project-feature-a
```

### 与 Claude Code 配合使用

```bash
# 在不同终端窗口启动 Claude Code
# 终端 1
cd ../project-feature-a
claude

# 终端 2
cd ../project-feature-b
claude
```

### 会话管理

`/resume` 选择器会显示来自同一 git 仓库的所有会话，包括 worktrees。

### 实用工作流

1. **创建 worktree**：`git worktree add ../feature-x feature-x`
2. **进入目录**：`cd ../feature-x`
3. **启动 Claude**：`claude`
4. **完成后清理**：`git worktree remove ../feature-x`

### 注意事项

> [!warning] 文件冲突
> 如果多个代理同时编辑同一个文件，可能会互相覆盖。确保不同 worktree 处理不同的文件集。

> [!tip] 权衡考虑
> - 设置 worktree 需要时间（复制未跟踪文件、安装依赖）
> - 对于 10 分钟就能完成的任务，可能不值得设置
> - 对于关键的大型重构，顺序执行可能更安全

### 相关工具

- **Crystal** - 桌面应用，管理多个 Claude Code 和 Codex 会话在并行 git worktrees 中运行

---

## 二十六、远程会话与 Teleport

### Claude Code on the Web

Claude Code 也可以在 web 端运行，地址是 `claude.ai/code`。

### Teleport 功能

Teleport 允许你在本地 CLI 和 web 之间迁移会话。

#### 从 Web 到本地

1. 在 web 界面点击 "Open in CLI"
2. 复制提供的命令
3. 在本地终端粘贴执行

执行 teleport 时，Claude 会：
- 验证你在正确的仓库
- 从远程获取并检出分支
- 加载完整的对话历史

#### 从本地到 Web

```bash
# 使用 & 前缀发送任务到 web 运行
& 运行测试并修复任何失败
```

### 当前限制

> [!warning] 单向传输
> 目前 teleport 只支持从 web 到本地，无法将本地会话推送到远程机器（如 AWS 实例）。

### 远程 SSH 访问方案

#### 使用 Tailscale

```bash
# Tailscale 创建设备间的 WireGuard 网格网络
# 每个设备获得稳定的 100.x.x.x IP

# 配合 tmux 使用，防止连接断开丢失会话
tmux
claude
```

#### 使用 ShellHub

ShellHub 是开源项目，提供简化的 SSH 访问：
- 无需端口转发
- 无需 VPN 设置
- 无需动态 DNS
- 可自托管

### 移动端访问

可以通过 SSH 客户端在手机上访问远程 Claude Code：

1. 在手机上用 SSH 连接到你的开发机
2. 运行 `tmux` 和 `claude`
3. 开始编码
4. 到达办公室后 "teleport" 会话到桌面继续

---

## 二十七、多代理编排

### 概述

多代理编排是指同时运行多个 Claude 实例协同工作，可以显著提高开发效率。

### 并行代理模式

#### 简单模式：分工协作

使用多个终端窗口，每个运行一个 Claude 实例：

| 终端 | 角色 | 任务 |
|------|------|------|
| 1 | 实现者 | 编写新功能 |
| 2 | 审查者 | 审查代码变更 |
| 3 | 测试者 | 编写和运行测试 |
| 4 | 文档者 | 更新文档 |

#### 共享计划文档

使用共享的 Markdown 文件作为通信中心：

```markdown
# development-plan.md

## 当前任务
- [ ] Agent 1: 实现用户认证
- [ ] Agent 2: 编写认证测试
- [ ] Agent 3: 更新 API 文档

## 完成的任务
- [x] 设计数据库 schema
```

### 社区编排工具

#### Claude-Flow

特性：
- 高级 Hooks 系统
- 84.8% SWE-Bench 解决率
- 32.3% token 减少
- 2.8-4.4x 速度提升

#### Claude Code Agentrooms

- 使用 @mentions 路由任务到专门代理
- 协调复杂工作流
- 开源，易于设置

#### Claude Code by Agents

- 多代理工作空间
- 支持本地和远程代理混合
- @agent-name 直接执行
- 自动任务分解

### 最佳实践

1. **明确分工**：每个代理负责不同的文件/模块
2. **避免冲突**：确保代理不同时编辑同一文件
3. **共享上下文**：使用计划文档保持同步
4. **顺序关键任务**：对于依赖性强的任务，按顺序执行

### 10x 工程师概念

理论上，一个人可以同时管理约 10 个 Claude 实例，每个都具有接近软件工程师的能力：

```
开发者
   ├── Claude Agent 1 (功能 A)
   ├── Claude Agent 2 (功能 B)
   ├── Claude Agent 3 (Bug 修复)
   ├── Claude Agent 4 (测试)
   └── ... (更多)
```

---

## 二十八、企业功能

### Team 和 Enterprise 计划

Claude Code 包含在 Team 和 Enterprise 计划的高级席位中。

### 席位管理

- 组织所有者可以购买高级席位
- 在 Admin settings > Organization 中管理席位分配
- 支持自助式席位管理

### 托管策略设置

组织可以部署和强制执行跨所有用户的设置：

```json
// managed-settings.json (系统级位置)
{
  "allowedTools": ["Read", "Write", "Edit"],
  "deny": ["Bash(rm -rf:*)"],
  "mcpServers": {},
  "allowManagedHooksOnly": true
}
```

**托管设置文件位置：**
- macOS: `/Library/Application Support/ClaudeCode/managed-settings.json`

### 企业安全功能

| 功能 | 说明 |
|------|------|
| **SSO** | 单点登录集成 |
| **Domain Capture** | 域名捕获 |
| **Audit Logs** | 审计日志 |
| **SCIM** | 用户配置自动化 |
| **自定义数据保留** | 自定义保留策略 |
| **RBAC** | 基于角色的权限管理 |

### Compliance API

企业组织可以使用 Compliance API：
- 实时程序化访问 Claude 使用数据
- 满足监管要求
- 替代手动导出和定期审查

### 使用限制

**平均用户限制（每 5 小时）：**
- 约 225 条消息
- 50-95 小时 Sonnet 4 使用
- 3-7 小时 Opus 4 使用

**额外使用：**
组织可以启用额外使用，允许团队成员在达到限制后继续工作。

### 费用控制

- 组织级别支出控制
- 个人用户级别支出控制
- 实时预算监控

---

## 二十九、最佳实践

### 提示技巧

#### 具体化

```markdown
# 好
"在 src/auth.ts 中的 login 函数添加输入验证，检查 email 格式和密码长度"

# 不好
"改进登录函数"
```

#### 研究-计划-编码工作流

对于复杂任务，让 Claude 先研究和计划：

```markdown
"首先分析现有的用户认证系统，然后制定添加 OAuth 支持的计划，最后再实现"
```

#### 测试驱动开发

```markdown
"根据以下输入输出示例编写测试，然后实现 parseDate 函数：
- '2024-01-15' → Date(2024, 0, 15)
- '2024/01/15' → Date(2024, 0, 15)
- 'invalid' → null"
```

### 触发深度思考

使用特定词汇触发扩展思考模式：

| 触发词 | Token 预算 | 适用场景 |
|--------|------------|----------|
| think | ~4,000 | 基础调试、简单问题 |
| megathink | ~10,000 | API 设计、中等复杂度 |
| ultrathink | ~32,000 | 架构决策、复杂分析 |

**触发短语（灵活，可放在提示中任何位置）**：
- think: "think about it", "think deeply", "think more"
- megathink: "think hard", "think harder", "megathink"
- ultrathink: "think really hard", "ultrathink"

**成本参考**：think ~$0.06 → ultrathink ~$0.48 每次任务

> [!warning] 仅限 CLI
> Extended Thinking 仅在 Claude Code 终端界面工作，不适用于网页版或 API。

示例：

```markdown
"analyze the codebase and recommend optimization opportunities ultrathink"
```

**最佳实践**：将 ultrathink 与 Plan Mode 结合，用于高风险决策。

### 并行实例

对于复杂项目，可以运行多个 Claude 实例：

- 一个写代码，另一个审查
- 一个实现功能，另一个写测试
- 使用无头模式进行并行任务

### 上下文管理

#### 保持清洁

定期使用 `/clear` 清除不需要的上下文。

#### 使用文件作为暂存区

Claude 4.x 模型可能使用文件作为临时暂存区：

```markdown
"将分析结果先写入 temp/analysis.md，完成后再整理到最终报告"
```

### 高级提示技巧

#### 上下文优先结构

传统提示先说需求，更有效的方式是先提供上下文：

```markdown
项目概述：Node.js Express API，每月处理 100k 请求
当前问题：频繁 500 错误影响用户体验
技术约束：必须使用 TypeScript，保持现有数据库 schema

[粘贴代码]

基于以上上下文，请改进错误处理。
```

#### 正向表述优于否定

> [!warning] "粉红大象"效应
> 告诉模型"不要做X"往往适得其反，会让它更关注X。

```markdown
# 不好
"不要写冗长的介绍"

# 好
"直接从核心论点开始，使用简洁有力的语言"
```

#### Few-Shot 示例

提供示例比描述更有效：

```markdown
按照以下格式生成 API 响应：

示例输入：{ "user": "alice", "action": "login" }
示例输出：{ "status": "success", "message": "User alice logged in" }

现在处理：{ "user": "bob", "action": "logout" }
```

> [!tip] 注意细节
> Claude 4.x 模型会非常关注示例中的细节。确保示例与期望行为一致。

#### 多方案生成

请求从不同角度提供方案：

```markdown
"提供 3 种不同的实现方案：
1. 优先考虑可维护性
2. 优先考虑性能
3. 优先考虑简洁性"
```

### 常见陷阱

1. **过早修复**：在调试时，先提供足够上下文再要求修复
2. **模糊指令**：避免 "修复这个"，详细说明问题和预期行为
3. **混合模式**：一个提示专注一种任务（学习/构建/调试/审查）
4. **忽略错误**：遇到错误时，提供日志、版本和最小复现代码

### 实际应用场景

> [!success] 核心理念
> 把 Claude Code 当作**思考伙伴**而非代码生成器——探索可能性、快速原型、跨团队分享发现。

#### 代码库导航

新入职的数据科学家可以让 Claude 分析整个代码库：
- 识别相关文件
- 解释数据管道依赖
- 显示哪些上游源供给仪表板

#### 测试与代码审查

- 通过 GitHub Actions 自动处理 PR 评论
- Claude 自动处理格式问题和测试用例重构
- 安全团队使用 TDD 工作流获得更可靠的代码

#### 调试与故障排除

- 原本需要 10-15 分钟手动扫描的问题，现在 3 倍速度解决
- 基础设施事故时，Claude 分析仪表板截图并指导操作

#### 非工程师应用

| 角色 | 应用 |
|------|------|
| 市场营销 | 批量处理广告 CSV，识别低效广告，生成新变体 |
| 法务 | 构建内部"电话树"系统连接正确的律师 |
| 产品设计 | 映射错误状态、逻辑流程，设计阶段发现边缘情况 |
| 数据科学 | 无需 TypeScript 知识即可构建 React 可视化应用 |

#### 快速应用开发

真实案例：
- 一周内构建完整嵌入式 IoT 应用 + AWS 数据湖后端
- 两周内完成 153 次提交，修改 500+ 文件，52,000+ 行代码

### 框架支持

Claude Code 理解现代前端框架，可生成：

| 框架 | 输出格式 |
|------|----------|
| React | JSX 组件，正确的 hooks 和状态管理 |
| Vue | `.vue` 单文件组件结构 |
| Angular | TypeScript + Angular 模板 |
| Next.js | App Router、Server Components、API Routes |

**社区配置模板**：[claude-code-configs](https://github.com/Matt-Dionis/claude-code-configs) 提供 Next.js 15 + React 19 + shadcn/ui 的生产就绪配置。

---

## 三十、故障排除

### 诊断命令

```bash
# 运行健康检查
claude doctor

# 查看状态
/status

# 报告 bug
/bug
```

### 常见问题

#### "command not found: claude"

**原因**：PATH 未正确配置

**解决方案**：

```bash
# Bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Zsh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

#### 权限问题

**原因**：npm 全局目录权限问题

**解决方案**：

```bash
claude migrate-installer
```

#### 搜索功能问题

**原因**：ripgrep 问题

**解决方案**：

```bash
# 安装系统 ripgrep
sudo apt install ripgrep

# 设置环境变量
export USE_BUILTIN_RIPGREP=0
```

#### 认证问题

**解决方案**：

```bash
# 在 Claude Code 中
/logout

# 退出后重新启动
claude
```

#### 性能问题

大型代码库可能遇到性能问题：

1. 经常使用 `/clear` 重置上下文
2. 使用更具体的提示减少文件扫描
3. 复杂重构使用 `--enable-architect` 标志

#### API 密钥无效

**验证步骤**：

```bash
# 检查密钥
echo $ANTHROPIC_API_KEY

# 重新配置
claude config set apiKey sk-ant-...
```

同时检查 [console.anthropic.com](https://console.anthropic.com) 上的密钥权限。

#### 服务器过载 (overloaded_error)

**原因**：服务器流量过高

**解决方案**：
- 切换到 Claude Sonnet：`claude --model claude-sonnet-4-20250514`
- 稍后重试
- 使用 `/compact` 压缩对话历史

#### 上下文超限

**原因**：对话 + 文件超过 token 限制

**解决方案**：
1. 使用 `/clear` 清除上下文
2. 使用 `/compact` 压缩历史
3. 避免长时间连续对话

#### WSL 特定问题

**问题**：OS/平台检测错误或 "node not found"

**解决方案**：

```bash
# 检查是否使用 Linux npm（而非 Windows）
which npm  # 应该是 /usr/ 开头，不是 /mnt/c/

# 强制安装
npm install -g @anthropic-ai/claude-code --force --no-os-check

# 如果 Node.js 路径错误，使用 nvm 安装 Linux 版本
```

#### 503 服务错误

**原因**：服务器临时问题

**解决方案**：
- 等待 2-5 分钟后重试
- 检查 status.anthropic.com
- 不需要重新安装或配置

#### 高内存使用

**原因**：长时间会话累积上下文

**解决方案**：
1. 定期使用 `/clear` 重置
2. 关闭其他内存密集型应用
3. 建议 16GB+ RAM

### 完全重装

> [!tip] 约 40% 的崩溃源于损坏的安装或权限错误

```bash
# 1. 卸载
npm uninstall -g @anthropic-ai/claude-code

# 2. 删除配置
rm ~/.claude.json
rm -rf ~/.claude/

# 3. 清除缓存
npm cache clean --force

# 4. 重新安装
npm install -g @anthropic-ai/claude-code
```

### 快速诊断清单

- [ ] 网络连接正常？
- [ ] API 密钥有效？
- [ ] Node.js 版本 ≥ 18？
- [ ] Claude Code 已更新到最新版？
- [ ] 文件权限正确？
- [ ] 上下文未饱和？
- [ ] Hooks 配置正确？

### 已知限制

| 限制 | 说明 |
|------|------|
| **上下文窗口** | 最大 200K tokens（标准），1M（扩展）|
| **文件大小** | 单文件建议 < 100KB |
| **并发会话** | 同一账户无法同时多个会话 |
| **配额共享** | Claude.ai 和 Claude Code 共享配额 |
| **第三方限制** | 未授权的第三方工具可能被限制 |

> [!warning] 配额调整
> Anthropic 可能随时调整使用配额，建议关注官方公告。

### 报告问题

```bash
# 在 Claude Code 中报告
/bug

# 或在 GitHub 提交 Issue
# https://github.com/anthropics/claude-code/issues
```

---

## 三十一、环境变量参考

### 认证相关

| 变量 | 说明 |
|------|------|
| `ANTHROPIC_API_KEY` | Anthropic API 密钥 |
| `ANTHROPIC_AUTH_TOKEN` | 认证令牌 |
| `ANTHROPIC_BASE_URL` | 自定义 API 端点 |

### 模型相关

| 变量 | 说明 |
|------|------|
| `ANTHROPIC_MODEL` | 指定使用的模型 |
| `ANTHROPIC_SMALL_FAST_MODEL` | 快速模型选择 |

### 超时和性能

| 变量 | 说明 |
|------|------|
| `API_TIMEOUT_MS` | API 超时时间（毫秒）|
| `MCP_TIMEOUT` | MCP 服务器启动超时 |
| `MAX_MCP_OUTPUT_TOKENS` | MCP 最大输出 token（默认 25000）|

### 其他

| 变量 | 说明 |
|------|------|
| `USE_BUILTIN_RIPGREP` | 设为 0 使用系统 ripgrep |
| `CLAUDE_CODE_DEBUG` | 启用调试模式 |

### 设置示例

```bash
# ~/.bashrc 或 ~/.zshrc

# API 认证（如果不使用订阅）
export ANTHROPIC_API_KEY="sk-ant-..."

# 使用系统 ripgrep
export USE_BUILTIN_RIPGREP=0

# MCP 超时设置（10秒）
export MCP_TIMEOUT=10000
```

---

## 三十二、版本更新历史

### Claude Code 发展历程

Claude Code 于 2025 年 2 月推出，最初是一个简单的终端工具。到 2025 年底，已发布 176 次更新。

### 重要里程碑

| 时间 | 版本/功能 | 说明 |
|------|-----------|------|
| 2025.02 | 首次发布 | 基础终端工具 |
| 2025.Q2 | CLAUDE.md | 记忆文件系统 |
| 2025.Q2 | Plan Mode | 只读研究模式 |
| 2025.Q3 | Subagents | 子代理系统 |
| 2025.Q3 | /context | 上下文命令 |
| 2025.Q4 | Skills | 技能系统 |
| 2025.Q4 | Opus 4.5 | 新模型支持 |
| 2025.12 | LSP 支持 | 实时诊断 |
| 2025.12 | 异步子代理 | 多任务处理 |
| 2025.12 | Ultrathink | 高级推理 |
| 2025.12 | Slack 集成 | 工作流桥接 |
| 2026.01 | v2.1.0 | 1,096 commits |

### Claude Code 2.1.x 新功能（2026.01）

v2.1.0 - 2.1.5 是自发布以来最大的生产力升级，包含 1,096 commits。

**核心功能**：

- **Skills 热重载**：新技能无需重启即可生效
- **分叉子代理上下文**：`context: fork` 实现隔离执行
- **通配符工具权限**：如 `Bash(npm *)`, `Bash(*-h*)`
- **语言特定输出**：支持多语言工作流
- **会话传送**：`/teleport` 和 `/remote-env` 命令
- **实时思考块显示**：`Ctrl+O` Transcript 模式
- **组件作用域钩子**：Skills、Subagents、Slash Commands 可定义作用域 Hooks
- **改进的终端 UX**：Shift+Enter 在多个终端中开箱即用
- **子代理恢复**：可以恢复中断的子代理会话

**新环境变量**：

- `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`：禁用后台任务
- `FORCE_AUTOUPDATE_PLUGINS`：强制插件自动更新
- `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS`：覆盖文件读取 token 限制
- `IS_DEMO`：隐藏邮箱/组织信息（用于演示）

**安全修复**：

- 修复命令注入漏洞
- 修复 tree-sitter WASM 内存泄漏
- 修复调试日志中暴露敏感信息（v2.1.0 之前版本）

### 2025 年 12 月更新亮点

- **PDF 阅读支持**：直接分析 PDF 文档
- **Opus 4.1 升级**：改进的推理和代码生成
- **自定义子代理**：`/agents` 命令创建专门代理
- **沙盒模式**：Linux & Mac 上的 BashTool 沙盒
- **动态模型选择**：子代理可动态选择模型

### 未来方向

据 Anthropic 开发者透露，正在探索的方向：

| 方向 | 说明 |
|------|------|
| **长时间运行** | 更持久的任务执行能力 |
| **群体智能** | 多代理协作和编排 |
| **移动端支持** | 2026 年移动端 AI 编程体验 |
| **开源可能** | 社区讨论 2026 年可能开源 |
| **Cowork** | 更易用的 Claude Code 替代版本 |

> [!quote] 2026 展望
> 2026 年被认为是"代理式编程成为主流"的一年，开源和商业解决方案都将蓬勃发展。

### 查看当前版本

```bash
claude --version
```

### 更新日志

完整更新日志请查看：
- [GitHub CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- [GitHub Releases](https://github.com/anthropics/claude-code/releases)

---

## 三十三、实用技巧速查

### 快捷键速查

| 快捷键 | 功能 |
|--------|------|
| `Esc Esc` | 回退到上一个检查点 |
| `Ctrl+R` | 搜索提示历史 |
| `Ctrl+S` | 暂存当前草稿 |
| `Ctrl+O` | 查看实时思考过程 |
| `Shift+Tab` ×2 | 进入计划模式 |

### 命令行技巧

```bash
# 快速执行 bash 命令（不消耗 token）
!git status

# 搜索提示历史
Ctrl+R

# 查看 token 使用情况
/context

# 快速添加到记忆
# 这条消息会被记住
```

### 效率提升技巧

1. **Plan Mode 优先**：90% 的任务建议先进入计划模式思考
2. **使用 @ 引用**：`@file` 或 `@directory/` 按需添加上下文
3. **定期清理**：`/clear` + `/catchup` 组合重启会话
4. **并行处理**：使用子代理并行执行独立任务

### 调试技巧

```bash
# 详细日志模式
claude --verbose

# MCP 调试
claude --mcp-debug

# 组合调试
claude --verbose --mcp-debug
```

### 成本优化技巧

1. **选择合适模型**：简单任务用 Haiku，复杂任务用 Opus
2. **精简 CLAUDE.md**：只包含必要信息
3. **使用 /compact**：压缩长对话历史
4. **按需加载**：使用 `@` 引用而非全量加载

### 工作流推荐

#### 日常开发流程

```
1. claude                    # 启动
2. 描述任务                   # 自然语言
3. Shift+Tab ×2              # 进入计划模式
4. 审查计划 → 批准           # 确认后执行
5. /clear                    # 完成后清理
```

#### 代码审查流程

```bash
# 审查 PR
gh pr diff 123 | claude -p "审查这个 PR，关注安全和性能问题"

# 审查最近提交
git diff HEAD~5 | claude -p "审查这些变更"
```

### 与其他工具配合

| 场景 | 推荐工具 |
|------|----------|
| 日常编码 | IDE + Cursor/Copilot |
| 大型重构 | Claude Code (CLI) |
| 代码审查 | Claude Code + GitHub |
| 自动化脚本 | Claude Code 无头模式 |
| 团队协作 | GitHub Copilot Enterprise |

---

## 三十四、常用资源链接

### 官方资源

- [官方文档](https://docs.anthropic.com/en/docs/claude-code/overview)
- [GitHub 仓库](https://github.com/anthropics/claude-code)
- [GitHub Action](https://github.com/anthropics/claude-code-action)
- [官方最佳实践](https://www.anthropic.com/engineering/claude-code-best-practices)
- [VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)

### 学习资源

- [ClaudeLog - 文档与教程](https://claudelog.com/)
- [Claude Code Cheatsheet](https://awesomeclaude.ai/code-cheatsheet)
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code)

### 社区资源

- [Claude Code GitHub Issues](https://github.com/anthropics/claude-code/issues)
- [NPM 包页面](https://www.npmjs.com/package/@anthropic-ai/claude-code)
- [Reddit r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/)

### 推荐插件与 MCP

> [!tip] 少即是多
> 上下文效率比功能丰富更重要。从必需工具开始，按需扩展。

**必备插件**：

| 插件 | 用途 |
|------|------|
| Language Server | 语言支持（Python/TypeScript/Rust/Go）|
| Superpowers | 20+ 生产级技能（TDD、调试等）|
| commit-commands | Git 自动化，智能提交信息 |
| pr-review-toolkit | 多代理代码审查 |

**推荐 MCP 服务器**：

| 服务器 | 用途 |
|--------|------|
| Context7 | 实时版本特定文档，无 token 开销 |
| Sequential Thinking | 复杂任务的结构化问题解决 |

### Awesome 列表

- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) - 斜杠命令和 CLAUDE.md
- [Awesome Claude Skills](https://github.com/travisvn/awesome-claude-skills) - AI 工作流定制
- [Awesome Claude](https://github.com/alvinunreal/awesome-claude) - Claude 相关资源汇总

---

## 附录：CLI 快速参考

```bash
# 启动
claude                      # 交互模式
claude "prompt"             # 带初始提示
claude -p "prompt"          # 无头模式
claude --resume             # 恢复上次会话

# 配置
claude config               # 打开配置
claude doctor               # 健康检查
claude migrate-installer    # 迁移安装器

# MCP
claude mcp add <name>       # 添加 MCP 服务器
claude mcp list             # 列出服务器
claude mcp remove <name>    # 移除服务器
claude mcp get <name>       # 测试服务器

# 常用标志
--allowedTools              # 允许的工具
--disallowedTools           # 禁止的工具
--output-format             # 输出格式
--max-turns                 # 最大轮数
--enable-architect          # 架构师模式
```

---

> [!info] 文档版本
> 本手册基于 2026 年 1 月的 Claude Code v2.1.0 版本编写，包含 34 个章节，约 2950 行内容。功能可能随版本更新而变化，请参考官方文档获取最新信息。

---

## 相关深入探索

- [[Claude Code Skills 深入探索]] — Skills 技能系统详解
- [[Claude Code Plugins 深入探索]] — Plugins 插件系统详解
- [[Claude Code CLAUDE.md 配置指南]] — CLAUDE.md 配置最佳实践
- [[Claude Code 高级功能指南]] — Hooks、MCP、Subagents、Headless 等高级功能
- [[Claude Agent SDK 深入探索]] — Claude Agent SDK (TypeScript/Python) 详解
- [[Claude Code 斜杠命令深入探索]] — 自定义斜杠命令系统详解
- [[Claude Code 工作流最佳实践]] — 专家工作流、TDD、代码审查和效率技巧
- [[Claude Code 企业部署与安全]] — AWS Bedrock、Vertex AI、安全与合规
- [[Claude Code 终端操作与高级技巧]] — Vim 模式、文件引用、调试和隐藏功能

#claude-code #ai-coding #anthropic #开发工具 #完全手册
