---
title: Claude Code CLAUDE.md 配置指南
date: 2026-01-13
tags:
  - claude-code
  - configuration
  - CLAUDE.md
  - best-practices
aliases:
  - CLAUDE.md Guide
  - Claude Configuration
parent: "[[Claude Code 完全使用手册]]"
---

# Claude Code CLAUDE.md 配置指南

> [!info] 主题
> Claude Code 的深入探索和高阶使用 - CLAUDE.md 配置最佳实践

## 目录

- [[#什么是 CLAUDE.md]]
- [[#文件位置和层级]]
- [[#核心原则]]
- [[#三部分框架]]
- [[#最佳实践]]
- [[#常见错误]]
- [[#示例模板]]
- [[#渐进式披露架构]]
- [[#维护和迭代]]
- [[#资源链接]]

## 什么是 CLAUDE.md

CLAUDE.md 是 Claude Code 的配置文件，Claude 在每次对话开始时自动加载。它是代理的"宪法"——项目工作方式的首要真相来源。

> [!important] 关键理解
> LLM 是无状态的。模型不会在会话之间学习——它们只知道你在每次对话中包含的内容。CLAUDE.md 是你引导 Claude 了解代码库的主要工具。

### 核心功能

- 提供项目结构和技术栈信息
- 定义开发工作流和命令
- 设置编码规范和约定
- 建立测试和验证流程

## 文件位置和层级

Claude Code 会智能地查找和组合这些指令文件：

```
优先级（从高到低）
┌─────────────────────────────────────┐
│ ~/.claude/CLAUDE.md                 │ ← 全局个人偏好
├─────────────────────────────────────┤
│ your-repo/CLAUDE.md                 │ ← 项目根目录（推荐）
├─────────────────────────────────────┤
│ your-repo/feature/CLAUDE.md         │ ← 子目录特定上下文
└─────────────────────────────────────┘
```

### 文件命名

| 文件名 | 用途 | Git |
|--------|------|-----|
| `CLAUDE.md` | 团队共享配置 | 提交到仓库 |
| `CLAUDE.local.md` | 个人本地配置 | 添加到 .gitignore |

## 核心原则

### 关键约束：Claude 可能忽略 CLAUDE.md

> [!warning] 重要发现
> Claude Code 注入系统提醒，指出上下文"可能相关也可能不相关"，除非"与任务高度相关"否则不应遵循。

**原因**：Anthropic 发现许多用户将 CLAUDE.md 当作"热修复"文件，添加特定任务的变通方法，实际上在被忽略时会降低性能。

**影响**：
> "文件中包含的与你正在进行的任务不普遍适用的信息越多，Claude 就越可能忽略你的指令。"

### 指令数量限制

研究表明前沿 LLM 可以可靠地遵循 **150-200 条指令**。

- Claude Code 系统提示已包含约 50 条指令
- 你的 CLAUDE.md 应该只包含普遍适用的指导
- 随着指令数量增加，**所有指令**的遵循质量都会下降

## 三部分框架

### WHAT（是什么）

告诉 Claude 关于技术、栈和项目结构：

```markdown
## 架构
- 前端：Next.js 14 + React 18
- 后端：Node.js + Express
- 数据库：PostgreSQL + Prisma
- 测试：Vitest + Playwright
```

### WHY（为什么）

告诉 Claude 项目的目的和各部分功能：

```markdown
## 项目目标
这是一个 B2B SaaS 平台，帮助企业管理客户关系。

## 模块说明
- /apps/web - 主要 Web 应用
- /packages/ui - 共享 UI 组件库
- /packages/api - API 客户端
```

### HOW（怎么做）

告诉 Claude 如何在项目上工作：

```markdown
## 开发命令
- `pnpm dev` - 启动开发服务器
- `pnpm test` - 运行测试
- `pnpm build` - 构建生产版本

## 验证变更
运行 `pnpm typecheck && pnpm test` 确认变更正确
```

## 最佳实践

### 1. 最小化指令

> [!tip] 黄金法则
> CLAUDE.md 应该包含**尽可能少**的指令——理想情况下只有普遍适用于你任务的指令。

**推荐长度**：
- 理想：少于 300 行
- 优秀：少于 60 行（HumanLayer 的做法）

### 2. 保持简洁

每一行都必须在多数会话中广泛适用：

```markdown
# 好的示例 ✓
## 测试
运行 `pnpm test` 验证所有变更

# 不好的示例 ✗
## 数据库迁移
当创建新的数据库 schema 时，首先运行 `prisma migrate dev`...
（太具体，不是每个任务都需要）
```

### 3. 使用指针而非复制

```markdown
# 好的示例 ✓
代码风格参见 src/styles/README.md:10-50

# 不好的示例 ✗
## 代码风格
1. 使用 2 空格缩进
2. 函数命名使用 camelCase
3. ...（50 行代码片段）
```

> [!warning] 代码片段会过时
> 避免在 CLAUDE.md 中包含代码片段——它们很快会变得过时。使用 `file:line` 引用指向权威上下文。

### 4. 不要用作 Linter 配置

> "永远不要让 LLM 做 linter 的工作。"

| 方面 | LLM | Linter |
|------|-----|--------|
| 速度 | 慢 | 快 |
| 成本 | 高 | 低 |
| 一致性 | 变化 | 确定 |

**替代方案**：
- 依赖 LLM 从现有代码模式中的上下文学习
- 使用 linters/formatters（推荐 Biome）配合 Stop hooks
- 创建斜杠命令单独引用代码指南

### 5. 不要自动生成

> [!danger] 避免盲目使用 /init
> 由于 CLAUDE.md 影响每个工作流阶段，应将其视为"工具链的最高杠杆点"。每一行都会产生复合效应——糟糕的指导会级联到规划和实施中。

## 常见错误

### 错误 1：内容过多

```markdown
# 错误 ✗
（500+ 行的详细文档，包含每个可能的命令和场景）

# 正确 ✓
（60 行精炼的核心指导）
```

### 错误 2：任务特定指令

```markdown
# 错误 ✗
## 处理用户认证
当处理认证相关代码时，记得检查 JWT 过期...

# 正确 ✓
## 安全相关代码
参见 docs/security.md 了解安全实践
```

### 错误 3：重复工具功能

```markdown
# 错误 ✗
## 代码格式
- 使用单引号
- 行尾不加分号
- 缩进 2 空格
...

# 正确 ✓
# （让 ESLint/Prettier 处理格式问题）
```

### 错误 4：包含过时代码

```markdown
# 错误 ✗
## API 示例
```typescript
const response = await fetch('/api/users', {
  headers: { 'Authorization': `Bearer ${token}` }
})
```

# 正确 ✓
## API 用法
参见 src/lib/api.ts:15-30 了解标准 API 调用模式
```

## 示例模板

### 精简版（推荐）

```markdown
# CLAUDE.md — 项目配置

## 技术栈
Next.js 14, React 18, TypeScript, Prisma, PostgreSQL

## 结构
/apps/web - 主应用
/packages/ui - 组件库
/packages/api - API 客户端

## 命令
- `pnpm dev` - 开发
- `pnpm test` - 测试
- `pnpm build` - 构建

## 规则
- 小 diff，不做未请求的重构
- 变更逻辑时添加/修改测试
- 提交使用 conventional commits

## 验证
提交前运行：`pnpm typecheck && pnpm test`
```

### 详细版

```markdown
# CLAUDE.md — Web App 配置 (v1.0)

## 架构
Monorepo: /apps/web (Next.js), /packages/ui (React), /packages/config
测试: Vitest + Playwright
状态: Zustand
样式: Tailwind

## 编码规则
- 偏好小 diff；不做未请求的重构
- 为变更的逻辑添加/修改测试
- 可访问性：标记表单控件；需要键盘导航
- i18n：包装用户可见字符串

## Git 与审查
- Conventional commits；每个 PR 对应一个 issue
- 包含：摘要、理由、截图、测试说明

## DX 命令
- `pnpm dev`, `pnpm test`, `pnpm e2e`

## 完成定义
- 测试通过；覆盖率不降低
- 变更页面 Lighthouse 性能 ≥ 90

## 给 Claude 的提示
- 编码前：用要点提出计划；等待"OK"
- 如果不确定，先问再做
```

## 渐进式披露架构

### 文件结构

```
your-repo/
├── CLAUDE.md              # 核心配置（< 60 行）
├── agent_docs/            # 详细文档
│   ├── building.md        # 构建指南
│   ├── testing.md         # 测试指南
│   ├── conventions.md     # 编码约定
│   └── architecture.md    # 架构说明
└── .claude/
    ├── commands/          # 自定义命令
    └── skills/            # 技能定义
```

### 在 CLAUDE.md 中引用

```markdown
## 详细文档
- 构建：参见 agent_docs/building.md
- 测试：参见 agent_docs/testing.md
- 约定：参见 agent_docs/conventions.md

开始任务前，请先阅读相关文档。
```

## 维护和迭代

### 持续优化

> [!tip] 迭代思维
> 将定制视为持续实践而非一次性设置。项目会变化，团队会学习更好的模式，新工具会进入工作流。

1. **定期审查**：每月检查 CLAUDE.md 是否仍然准确
2. **收集反馈**：注意 Claude 何时不遵循指令
3. **测试变更**：像测试代码一样测试 CLAUDE.md 变更
4. **删除过时内容**：删除不再适用的指令

### 版本控制

```markdown
# CLAUDE.md — 项目配置 (v1.2)
# 最后更新：2026-01-13
# 变更：添加了新的测试命令
```

## 资源链接

### 官方资源
- [Claude Code: Best practices for agentic coding](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Using CLAUDE.MD files - Claude Blog](https://claude.com/blog/using-claude-md-files)

### 社区指南
- [Writing a good CLAUDE.md - HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [CLAUDE.md Best Practices - Arize](https://arize.com/blog/claude-md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning/)
- [Claude Skills and CLAUDE.md Guide - Gend](https://www.gend.co/blog/claude-skills-claude-md-guide)
- [What's a Claude.md File? - Apidog](https://apidog.com/blog/claude-md/)

### 示例仓库
- [claude-code-showcase](https://github.com/ChrisWiles/claude-code-showcase) — 完整配置示例

---

**相关链接**
- [[Claude Code 完全使用手册]] — 完整手册
- [[Claude Code Skills 深入探索]] — Skills 深入探索
- [[Claude Code Plugins 深入探索]] — Plugins 深入探索
- [[AI Coding Tools Index]] — AI 编程工具索引

*最后更新：2026-01-13*
