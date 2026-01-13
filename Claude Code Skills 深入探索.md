---
title: Claude Code Skills 深入探索
date: 2026-01-13
tags:
  - claude-code
  - skills
  - advanced
  - deep-dive
aliases:
  - Skills Deep Dive
  - Agent Skills
  - Claude Skills
parent: "[[Claude Code 完全使用手册]]"
---

# Claude Code Skills 深入探索

> [!info] 主题
> Claude Code 的深入探索和高阶使用 - Skills 技能系统

## 目录

- [[#概述]]
- [[#架构深度解析]]
- [[#SKILL.md 完整规范]]
- [[#目录结构最佳实践]]
- [[#执行流程详解]]
- [[#常见设计模式]]
- [[#Token 管理策略]]
- [[#最佳实践总结]]
- [[#安全考虑]]
- [[#Claude Code 2.1 新特性]]
- [[#已知问题]]
- [[#真实世界案例]]
- [[#专家见解]]
- [[#何时创建 Skills]]
- [[#高级技巧与工作流]]
- [[#平台支持]]
- [[#资源链接]]

## 概述

Skills（技能）是 Claude Code 的核心扩展机制，它们是**基于提示的上下文修改器**而非可执行代码。Skills 通过动态提示注入实现领域专业化，无需传统的函数调用复杂性。

### 核心特点

- **渐进式披露架构**：按需加载信息，避免上下文膨胀
- **双通道消息传递**：用户可见的元数据与 Claude 的详细指令分离
- **纯 LLM 推理选择**：无算法匹配，完全基于 Claude 的推理过程

## 架构深度解析

### 元工具架构

Skills 通过名为 "Skill" 的元工具进行管理，该工具负责：
1. 技能发现和注册
2. 动态提示注入
3. 上下文修改管理

```
┌──────────────────────────────────────────┐
│              Claude Code                  │
├──────────────────────────────────────────┤
│  Skill Tool (Meta-Tool)                  │
│  ├── 技能发现                             │
│  ├── 技能选择 (LLM 推理)                  │
│  └── 上下文注入                           │
├──────────────────────────────────────────┤
│  Available Skills                         │
│  ├── ~/.claude/skills/                   │
│  ├── .claude/skills/                     │
│  ├── plugins/skills/                     │
│  └── built-in skills                     │
└──────────────────────────────────────────┘
```

### 渐进式披露（Progressive Disclosure）

这是 Agent Skills 的核心设计原则，类似于一本组织良好的手册：

| 阶段 | 加载内容 | Token 消耗 |
|------|----------|-----------|
| 第一层 | 元数据（name, description）预加载到系统提示 | ~100 tokens/skill |
| 第二层 | 当 Claude 确定相关性时加载完整 SKILL.md | <5k tokens |
| 第三层+ | 仅在需要时加载捆绑的参考文件 | 按需 |

> [!tip] 设计优势
> 这种方法确保"可以捆绑到技能中的上下文量实际上是无限的"，通过利用代理文件系统和代码执行来实现。

## SKILL.md 完整规范

### 文件结构

```markdown
---
# Frontmatter - 配置技能如何运行
name: my-skill-name
description: |
  详细描述何时应该使用此技能。
  描述要具体，包含触发词和使用场景。
allowed-tools: Read, Grep, Glob
model: sonnet
license: MIT
---

# 技能标题

## 概述
技能的目的和使用场景说明。

## 工作流程
1. 步骤一
2. 步骤二
3. 步骤三

## 示例
具体的使用示例...

## 错误处理
常见问题的处理方式...
```

### Frontmatter 字段详解

| 字段 | 必需 | 说明 | 示例 |
|------|------|------|------|
| `name` | 是 | 技能唯一标识符 | `code-review` |
| `description` | 是 | 用于意图匹配的描述文本 | `"Review code for bugs and style issues"` |
| `allowed-tools` | 否 | 限制可用工具（逗号分隔或 YAML 列表） | `Read, Grep, Glob` |
| `model` | 否 | 覆盖默认模型选择 | `sonnet`, `opus`, `haiku` |
| `license` | 否 | 许可证归属 | `MIT`, `Apache-2.0` |
| `context` | 否 | `fork` 实现隔离上下文（v2.1.0+） | `fork` |

### allowed-tools 工具限制

```yaml
---
name: read-only-analyzer
description: 安全地分析代码而不进行修改
allowed-tools:
  - Read
  - Grep
  - Glob
  - WebSearch
---
```

> [!warning] 安全提示
> 使用 `allowed-tools` 限制技能可访问的工具，对于安全敏感的工作流程尤为重要。

## 目录结构最佳实践

```
my-skill/
├── SKILL.md              # 核心技能文件（必需）
├── scripts/              # 可执行脚本
│   ├── analyze.py        # Python 脚本
│   └── setup.sh          # Bash 脚本
├── references/           # 参考文档（加载到上下文）
│   ├── patterns.md       # 模式参考
│   └── examples.md       # 示例集合
└── assets/               # 模板和二进制文件
    ├── template.json     # 配置模板
    └── config.yaml       # 默认配置
```

### 捆绑资源类型

| 目录 | 用途 | 加载方式 |
|------|------|----------|
| `/scripts/` | 可执行的 Python/Bash 自动化脚本 | 通过 Bash 工具执行 |
| `/references/` | 文本文档和参考资料 | 加载到上下文 |
| `/assets/` | 模板、二进制文件、配置 | 通过路径引用 |

## 执行流程详解

```
┌─────────────────────────────────────────────────────────────┐
│ Phase 1: Discovery (发现)                                    │
│ - 扫描 ~/.claude/skills/, .claude/skills/, plugins          │
│ - 过滤具有描述的技能                                          │
│ - 创建 Skill 工具的动态提示                                   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ Phase 2: Selection (选择)                                    │
│ - Claude 阅读 Skill 工具描述中的可用技能                       │
│ - 通过纯推理调用匹配的技能                                     │
│ - 无算法匹配、正则表达式或嵌入                                 │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ Phase 3: Validation (验证)                                   │
│ - 验证技能存在                                                │
│ - 检查技能未被禁用                                            │
│ - 通过权限检查                                                │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ Phase 4: Context Injection (上下文注入)                       │
│ - 添加两条用户消息到对话历史                                   │
│ - 执行上下文修改器                                            │
│ - 预批准指定工具，可选切换模型                                 │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ Phase 5: Execution (执行)                                    │
│ - Claude 使用丰富的上下文执行                                  │
│ - 遵循技能指令                                                │
│ - 调用预批准的工具（无需额外权限提示）                          │
└─────────────────────────────────────────────────────────────┘
```

## 常见设计模式

### 1. 脚本自动化模式

将复杂操作卸载到脚本中：

```markdown
---
name: test-runner
description: Run comprehensive test suite with coverage
allowed-tools: Bash, Read
---

# Test Runner

执行 `{baseDir}/scripts/run-tests.sh` 运行完整测试套件。

## 步骤
1. 读取项目配置
2. 执行测试脚本
3. 分析覆盖率报告
```

### 2. 读取-处理-写入模式

简单的文件转换管道：

```markdown
---
name: format-converter
description: Convert between file formats
allowed-tools: Read, Write
---

# Format Converter

1. 读取源文件
2. 转换格式
3. 写入目标文件
```

### 3. 搜索-分析-报告模式

基于 Grep 的模式检测与分析：

```markdown
---
name: security-scanner
description: Scan codebase for security patterns
allowed-tools: Grep, Read
---

# Security Scanner

使用 Grep 搜索安全相关模式，分析发现并生成结构化报告。
```

### 4. 向导工作流模式

多步骤过程，阶段间需要用户确认：

```markdown
---
name: project-setup
description: Interactive project setup wizard
allowed-tools: Bash, Write, Read, AskUserQuestion
---

# Project Setup Wizard

## Phase 1: 收集需求
向用户询问项目配置偏好。

## Phase 2: 确认
显示配置摘要，等待确认。

## Phase 3: 执行
创建项目结构和配置文件。
```

### 5. 迭代优化模式

从广泛扫描到深度分析的渐进式过程：

```markdown
---
name: code-optimizer
description: Iteratively optimize code performance
allowed-tools: Read, Grep, Edit
---

# Code Optimizer

## Pass 1: 识别
广泛扫描性能瓶颈。

## Pass 2: 分析
深入分析每个问题点。

## Pass 3: 优化
应用针对性优化。
```

## Token 管理策略

### 预算限制

系统为 `<available_skills>` 部分实施 15,000 字符预算，以防止上下文窗口饱和。这强制技能作者编写简洁的描述。

### 开销对比

| 方面 | 传统工具 | Skills |
|------|----------|--------|
| 执行 | 同步、直接操作 | 提示扩展 |
| 返回 | 即时结果 | 上下文修改 |
| 并发 | 通常安全 | 非并发安全 |
| 持久性 | 仅工具交互 | 影响后续轮次 |
| Token 开销 | 较低 | ~1,500+ per turn |

### 优化建议

1. **保持 SKILL.md 在 500 行以下**
2. **使用 `{baseDir}` 变量**而非绝对路径
3. **将详细内容分离到参考文件**
4. **使用具体、触发丰富的描述**

## 最佳实践总结

### 来自 Anthropic 官方

1. **从评估开始** — 在构建技能之前，通过代表性任务识别能力差距
2. **为规模构建** — 将庞大的 SKILL.md 分割成单独文件；分离互斥的上下文
3. **从 Claude 角度思考** — 监控实际使用模式；迭代技能的 `name` 和 `description` 以获得更好的触发
4. **与 Claude 迭代** — 与 Claude 协作，将成功的工作流程直接捕获到可重用的技能上下文中

### 技能编写清单

- [ ] `name` 和 `description` 清晰且具体
- [ ] 描述包含触发词和使用场景
- [ ] 仅授予必要的 `allowed-tools`
- [ ] SKILL.md 保持在 500 行以下
- [ ] 使用 `{baseDir}` 确保可移植性
- [ ] 详细内容放在参考文件中
- [ ] 包含错误处理指导
- [ ] 提供具体示例

## 安全考虑

> [!danger] 安全警告
> 仅从受信任的来源安装技能。在部署之前审核：
> - 捆绑文件内容
> - 代码依赖项
> - 外部网络连接
>
> 恶意技能可能导致环境漏洞和意外数据泄露。

## Claude Code 2.1 新特性

> [!success] 2026年1月更新
> Claude Code 2.1.0（2026年1月7日）是自发布以来最大的生产力升级，包含 1,096 次提交。

### Skills 热重载

在 `~/.claude/skills` 或 `.claude/skills` 中创建或修改的 Skills 现在**立即可用**，无需重启会话。

### Context Forking

使用 `context: fork` 在隔离的子代理上下文中运行 Skills：

```yaml
---
name: isolated-task
description: Run in isolated context
context: fork
allowed-tools: Read, Grep
---

# Isolated Task

此 Skill 在独立上下文中运行，不会污染主对话。
```

### YAML 列表语法

Frontmatter 的 `allowed-tools` 字段现在支持更清晰的 YAML 列表语法：

```yaml
---
allowed-tools:
  - Read
  - Grep
  - Glob
---
```

### 执行进度显示

Skills 执行时现在显示实时进度，工具调用实时可见。

### 斜杠命令合并

斜杠命令和 Skills 已合并，简化了概念模型，行为无变化。

## 已知问题

### 上下文消耗问题

> [!bug] GitHub Issue #14882
> 安装多个插件后，仅技能就在对话开始前消耗 50k+ tokens，严重限制可用上下文窗口。
>
> **预期行为**：启动时仅加载 frontmatter（~100 tokens/skill），正文仅在调用时加载。
>
> 来源：[GitHub Issue #14882](https://github.com/anthropics/claude-code/issues/14882)

## 技能发现位置

Claude Code 按以下顺序扫描技能：

1. `~/.claude/skills/` — 全局用户技能
2. `.claude/skills/` — 项目特定技能
3. `plugins/skills/` — 插件提供的技能
4. 内置技能 — Claude Code 自带

## 与传统工具的区别

| 方面 | 传统工具 | Skills |
|------|----------|--------|
| 本质 | 执行操作的函数 | 准备 Claude 执行操作的提示 |
| 作用 | 直接产生结果 | 修改上下文和指导 |
| 灵活性 | 固定功能 | 可定制指导 |
| 适用场景 | 明确的原子操作 | 复杂的领域工作流 |

## 真实世界案例

### 案例 1: PDF 文档处理

Claude 本身理解 PDF 但无法直接操作。通过 Skill 扩展能力：

```markdown
---
name: pdf-processor
description: Process and manipulate PDF documents including form filling
allowed-tools: Bash, Read, Write
---

# PDF Processor

使用 `{baseDir}/scripts/pdf_extract.py` 提取表单字段。

## 工作流
1. 读取 PDF 结构
2. 提取表单字段（脚本执行，无需加载 PDF 到上下文）
3. 填充或修改内容
4. 生成新文档
```

> [!success] 效果
> 代码是确定性的，工作流一致且可重复。PDF 无需加载到上下文，节省大量 tokens。

### 案例 2: ML 实验管理（Hugging Face）

大规模 ML 团队使用 Skills 运行 1,000+ 实验/天：

```markdown
---
name: ml-experiment-advisor
description: Analyze ML experiments and provide insights from team history
allowed-tools: Read, Grep, Bash
---

# ML Experiment Advisor

## 职责
1. 搜索技能注册表找到相关实验
2. 从相关日志中提取方法论
3. 将过往实验的模式映射到当前情况

## 输出
- 结构化分析用户请求
- 从实际团队实验中提取的模式（非通用建议）
```

### 案例 3: 开发流程强制（Superpowers）

强制 Claude 遵循完整开发流程：

```markdown
---
name: superpowers
description: Enforce structured development workflow for all features
allowed-tools: Read, Write, Edit, Bash, Grep
---

# Superpowers Development Workflow

## 强制流程
1. **接收需求** → 理解和澄清
2. **头脑风暴** → 探索方案
3. **创建详细计划** → 架构设计
4. **编写测试用例** → TDD 优先
5. **编写代码** → 通过测试
6. **质量检查** → 审查和优化
```

> [!tip] 效果数据
> 使用此基础设施的团队报告：
> - 40%+ 效率提升
> - 显著提高的代码质量
> - 减少重复工作

### 案例 4: 数据新闻工作流

```markdown
---
name: data-journalism
description: Complete data journalism workflow from data to publication
allowed-tools: Bash, Read, Write, WebFetch
---

# Data Journalism Skill

## 能力
- Census 数据检索和结构指导
- SQLite/DuckDB 数据加载
- S3 或云数据库发布工作流
- 数据可视化最佳实践
- 故事发现框架
```

## 专家见解

### Simon Willison 的观点

> "Skills 可能比 MCP 更重要"

**原因分析**：
1. **Token 效率**：初始扫描只消耗几十个 tokens，完整详情仅在需要时加载
2. **简单优势**：不同于 MCP 的复杂协议，Skills 利用 LLM 现有的命令执行能力
3. **更广适用性**：可跨不同 AI 模型工作（Claude Code、Gemini CLI、Codex）

### Shrivu Shankar 的实践建议

> "Skills 是正确的抽象。它们形式化了基于脚本的代理模型，比僵硬的 API 方法更健壮。"

**关键建议**：
- Skills 以有组织、可发现的格式记录 CLI 和脚本
- 使代理能直接与原始环境交互，而非通过抽象工具
- 安全意识至关重要——存在通过隐形提示注入的技能劫持漏洞

## 何时创建 Skills

> [!important] 创建原则
> **不要投机性地编写 Skills**。只在有真实、重复的任务时创建。

### 决策清单

在创建 Skill 前问自己：
- [ ] 我是否已经做过这个任务至少 5 次？
- [ ] 我是否会再做至少 10 次？
- [ ] 这个任务是否有明确的模式可以形式化？

如果都是"是"，那么创建 Skill 是有意义的。

## 高级技巧与工作流

### 上下文污染解决方案

> [!tip] 问题
> 单个 Claude 会话处理所有任务会导致"上下文污染"，降低性能。

**解决方案**：部署专门的子代理（Sub-Agents），每个代理有单一、明确的用途：

```markdown
---
name: debugger-agent
description: Specialized agent that only identifies and fixes bugs
allowed-tools: Read, Grep, Edit
---

# Debugger Agent

你是一个专门的调试代理。你的唯一任务是：
1. 识别 bug 的根本原因
2. 提出修复方案
3. 实施修复

不要做其他任何事情。
```

### MCP 与 Skills 协同

Skills 可以配合 MCP 服务器实现更强大的功能：

```markdown
---
name: database-analyst
description: Analyze database schema and query patterns
allowed-tools: Read, Bash, mcp__database
---

# Database Analyst

使用 MCP 数据库连接执行只读查询，分析：
- Schema 结构
- 查询性能
- 索引使用情况
```

### 多实例编排

使用 tmux 运行多个 Claude Code 实例，采用"级联"模式：

```bash
# 在 tmux 中创建多个窗格
tmux new-session -d -s claude
tmux split-window -h
tmux split-window -v

# 每个窗格运行专门任务
# 窗格 1: 代码审查 Skill
# 窗格 2: 测试运行 Skill
# 窗格 3: 文档生成 Skill
```

### 自动化测试工作流

Skills 可以实现完整的自动化测试循环：

```markdown
---
name: test-automation
description: Complete automated testing workflow
allowed-tools: Bash, Read, Write
---

# Test Automation Skill

## 工作流
1. 运行测试套件
2. 分析失败测试
3. 生成修复建议
4. 应用修复
5. 重新运行验证

## 使用 tmux 进行交互式验证
在 tmux 中运行以验证输出，无需人工批准每一步。
```

### 语音输入集成

结合本地语音转录（Whisper）加速 Skill 交互：

> [!info] 提示
> 即使转录准确率不高，Claude 的上下文理解能力也能正确解释意图。

### 容器隔离运行

在 Docker 中安全运行实验性 Skills：

```bash
docker run -it --rm \
  -v $(pwd):/workspace \
  anthropic/claude-code \
  --dangerously-skip-permissions
```

> [!warning] 仅限实验
> 此模式跳过权限检查，仅在容器沙箱中使用。

## 平台支持

Agent Skills 在以下平台受支持：
- Claude.ai
- Claude Code（CLI 和 VS Code 扩展）
- Claude Agent SDK
- Claude Developer Platform

## 资源链接

### 官方文档
- [Agent Skills - Claude Code Docs](https://code.claude.com/docs/en/skills)
- [Skill authoring best practices - Claude Docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [Agent Skills Overview - Claude Docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

### 深度文章
- [Claude Agent Skills: A First Principles Deep Dive](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/)
- [Equipping Agents for the Real World with Agent Skills - Anthropic Engineering](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Claude Skills Solve the Context Window Problem](https://tylerfolkman.substack.com/p/the-complete-guide-to-claude-skills)
- [How to Create Claude Code Skills: Complete Guide](https://websearchapi.ai/blog/how-to-create-claude-code-skills)

### 社区资源
- [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) — 精选的 Claude Skills 列表
- [Claude Code Skills Hub](https://claudecodeplugins.io/) — 548 个可搜索 Skills
- [Claude Plugins Dev](https://claude-plugins.dev/) — 社区注册表

### 专家博客
- [Simon Willison: Claude Skills are awesome](https://simonwillison.net/2025/Oct/16/claude-skills/)
- [How I Use Every Claude Code Feature](https://blog.sshh.io/p/how-i-use-every-claude-code-feature)
- [How We Use Claude Code Skills to Run 1,000+ ML Experiments a Day](https://huggingface.co/blog/sionic-ai/claude-code-skills-training)

---

**相关链接**
- [[Claude Code 完全使用手册]] — 完整手册
- [[Claude Code Plugins 深入探索]] — Plugins 深入探索
- [[AI Coding Tools Index]] — AI 编程工具索引

*最后更新：2026-01-13*
