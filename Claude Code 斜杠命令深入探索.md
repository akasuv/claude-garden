---
title: Claude Code 斜杠命令深入探索
date: 2026-01-13
tags:
  - claude-code
  - slash-commands
  - automation
  - workflow
aliases:
  - Slash Commands Guide
  - Custom Commands
parent: "[[Claude Code 完全使用手册]]"
---

# Claude Code 斜杠命令深入探索

> [!info] 主题
> Claude Code 的深入探索和高阶使用 - 自定义斜杠命令系统

## 目录

- [[#概述]]
- [[#内置命令速查]]
- [[#自定义命令]]
- [[#高级配置]]
- [[#命令分类库]]
- [[#实战示例]]
- [[#最佳实践]]
- [[#资源链接]]

---

## 概述

斜杠命令是 Claude Code 的快捷方式系统，允许通过简单的 `/command` 语法执行复杂的预定义操作。

### 命令类型

| 类型 | 位置 | 作用域 |
|------|------|--------|
| 内置命令 | 系统 | 全局 |
| 项目命令 | `.claude/commands/` | 当前项目 |
| 个人命令 | `~/.claude/commands/` | 所有项目 |

### 命名空间

通过目录结构组织命令：

```
.claude/commands/
├── git/
│   ├── commit.md         → /git:commit
│   └── pr.md             → /git:pr
├── test/
│   ├── unit.md           → /test:unit
│   └── e2e.md            → /test:e2e
└── review.md             → /review
```

---

## 内置命令速查

### 会话管理

| 命令 | 说明 |
|------|------|
| `/clear` | 清除当前会话上下文 |
| `/compact` | 压缩会话以释放 token |
| `/resume` | 恢复上一个会话 |
| `/rename` | 重命名当前会话 |
| `/stats` | 显示会话统计 |

### 配置与诊断

| 命令 | 说明 |
|------|------|
| `/config` | 打开配置界面 |
| `/doctor` | 健康检查 |
| `/permissions` | 管理权限设置 |
| `/hooks` | 查看/管理钩子 |

### 项目管理

| 命令 | 说明 |
|------|------|
| `/init` | 生成初始 CLAUDE.md |
| `/remember` | 添加到记忆文件 |
| `/forget` | 从记忆中移除 |

### 代码操作

| 命令 | 说明 |
|------|------|
| `/vim` | 进入 Vim 模式 |
| `/mcp` | 管理 MCP 服务器 |
| `/agents` | 管理自定义代理 |

---

## 自定义命令

### 基本结构

创建 `.claude/commands/my-command.md`：

```markdown
---
description: 执行自定义任务
argument-hint: <参数说明>
allowed-tools:
  - Read
  - Write
  - Bash
model: sonnet
---

# 任务指令

这是要执行的任务描述。

可以使用 $ARGUMENTS 引用传入的参数。
```

### 参数系统

```markdown
---
argument-hint: <issue-number>
---

修复 GitHub Issue #$ARGUMENTS

步骤：
1. 分析 issue 内容
2. 定位相关代码
3. 实现修复
4. 编写测试
```

#### 位置参数

```markdown
# 使用位置参数
$1 - 第一个参数
$2 - 第二个参数
$ARGUMENTS - 所有参数
```

### Frontmatter 选项

| 字段 | 类型 | 说明 |
|------|------|------|
| `description` | string | 命令描述 |
| `argument-hint` | string | 参数提示 |
| `allowed-tools` | array | 允许使用的工具 |
| `model` | string | 使用的模型 |
| `hooks` | object | 命令作用域钩子 |

### 钩子集成

```markdown
---
hooks:
  PreToolUse:
    - matcher: "Bash"
      command: "validate-command.sh"
  PostToolUse:
    - matcher: "Write"
      command: "prettier --write \"$TOOL_INPUT_FILE_PATH\""
      once: true
  Stop:
    - command: "notify-complete.sh"
---
```

`once: true` 表示钩子只执行一次。

---

## 高级配置

### 多阶段工作流

```markdown
---
description: 完整的 TDD 开发流程
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
---

# TDD 开发流程

## 阶段 1：红灯（编写失败测试）
1. 分析需求
2. 编写测试用例
3. 运行测试确认失败

## 阶段 2：绿灯（实现功能）
1. 编写最小实现
2. 运行测试确认通过
3. 验证功能正确

## 阶段 3：重构
1. 优化代码结构
2. 确保测试仍然通过
3. 清理和文档化
```

### 条件执行

```markdown
---
description: 智能提交
allowed-tools:
  - Read
  - Bash
---

# 智能提交流程

1. 检查是否有未暂存的更改
2. 如果有测试文件变更，先运行测试
3. 如果测试通过，生成提交信息
4. 如果是功能分支，建议创建 PR
```

### 模板引用

```markdown
---
description: 代码审查
---

# 代码审查

按照以下检查清单审查代码：

@.claude/templates/review-checklist.md

针对 $ARGUMENTS 执行审查。
```

---

## 命令分类库

### Git 工作流

#### /commit - 智能提交

```markdown
---
description: 生成符合规范的提交
allowed-tools:
  - Read
  - Bash
---

# 智能提交

1. 运行 `git status` 和 `git diff --staged`
2. 分析变更类型（feat/fix/docs/refactor/test/chore）
3. 生成 Conventional Commits 格式的提交信息
4. 执行提交
```

#### /create-pr - 创建 PR

```markdown
---
description: 创建 Pull Request
argument-hint: <base-branch>
allowed-tools:
  - Read
  - Bash
---

# 创建 PR

1. 分析当前分支与 $1 的差异
2. 生成 PR 标题和描述
3. 包含变更摘要、测试说明、截图（如适用）
4. 使用 `gh pr create` 创建 PR
```

#### /fix-issue - 修复 Issue

```markdown
---
description: 分析并修复 GitHub Issue
argument-hint: <issue-number>
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
---

# 修复 Issue #$ARGUMENTS

1. 使用 `gh issue view $ARGUMENTS` 获取详情
2. 分析问题根因
3. 创建修复分支
4. 实现修复
5. 编写测试
6. 提交并创建 PR
```

### 代码质量

#### /review - 代码审查

```markdown
---
description: 全面代码审查
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
---

# 代码审查

检查以下方面：

## 1. 代码质量
- 可读性和命名
- 复杂度控制
- DRY 原则

## 2. 安全性
- 输入验证
- 敏感数据处理
- 依赖安全

## 3. 性能
- 算法效率
- 资源使用
- 潜在瓶颈

## 4. 测试覆盖
- 单元测试
- 边界情况
- 错误处理

使用 `git diff HEAD~1 --name-only` 获取变更文件列表。
```

#### /optimize - 性能优化

```markdown
---
description: 分析和优化性能
argument-hint: <file-or-module>
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
---

# 性能优化分析

目标：$ARGUMENTS

1. 识别性能瓶颈
2. 分析时间和空间复杂度
3. 检查资源泄漏
4. 建议优化方案
5. 实施改进（如确认）
```

### 测试相关

#### /tdd - TDD 循环

```markdown
---
description: TDD 开发循环
argument-hint: <feature-description>
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
---

# TDD 开发：$ARGUMENTS

## Red（编写失败测试）
```bash
# 创建测试文件
# 编写测试用例
# 运行测试确认失败
npm test
```

## Green（实现功能）
```bash
# 最小化实现
# 运行测试确认通过
npm test
```

## Refactor（重构）
```bash
# 优化代码
# 确保测试通过
npm test
```
```

#### /test-coverage - 测试覆盖

```markdown
---
description: 分析并提高测试覆盖率
allowed-tools:
  - Read
  - Write
  - Bash
---

# 测试覆盖率分析

1. 运行覆盖率报告
2. 识别未覆盖的代码路径
3. 生成缺失的测试用例
4. 验证覆盖率提升
```

### 文档生成

#### /create-docs - API 文档

```markdown
---
description: 生成 API 文档
argument-hint: <source-path>
allowed-tools:
  - Read
  - Write
  - Glob
---

# 生成 API 文档

目标：$ARGUMENTS

1. 扫描所有公共 API
2. 提取类型定义
3. 生成 Markdown 文档
4. 包含使用示例
5. 输出到 docs/api/
```

#### /changelog - 更新日志

```markdown
---
description: 更新 CHANGELOG
allowed-tools:
  - Read
  - Write
  - Bash
---

# 更新 CHANGELOG

1. 获取自上次 tag 以来的提交
2. 按类型分组（Features/Fixes/Breaking）
3. 生成 Keep a Changelog 格式
4. 更新 CHANGELOG.md
```

### 项目上下文

#### /prime - 加载上下文

```markdown
---
description: 加载项目上下文
allowed-tools:
  - Read
  - Glob
---

# 加载项目上下文

1. 读取项目结构
2. 分析 package.json / pyproject.toml
3. 扫描主要目录
4. 理解架构模式
5. 准备就绪后确认
```

#### /context-dump - 导出上下文

```markdown
---
description: 导出当前上下文
allowed-tools:
  - Write
---

# 导出上下文

将当前会话的关键信息导出到文件：
- 讨论过的文件
- 做出的决策
- 待办事项
- 注意事项
```

---

## 实战示例

### 示例 1：完整的 Feature 开发流程

```markdown
<!-- .claude/commands/feature.md -->
---
description: 完整的功能开发流程
argument-hint: <feature-name>
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
hooks:
  PostToolUse:
    - matcher: "Write"
      command: "eslint --fix \"$TOOL_INPUT_FILE_PATH\""
---

# 功能开发：$ARGUMENTS

## 1. 规划
- 分析需求
- 设计方案
- 确认后继续

## 2. 实现
- 创建功能分支：`git checkout -b feature/$ARGUMENTS`
- 编写代码
- 添加测试

## 3. 验证
- 运行测试：`npm test`
- 类型检查：`npm run typecheck`
- Lint 检查：`npm run lint`

## 4. 提交
- 暂存更改
- 生成提交信息
- 推送分支

## 5. PR
- 创建 PR
- 填写模板
- 请求审查
```

### 示例 2：安全审计命令

```markdown
<!-- .claude/commands/security-audit.md -->
---
description: 安全审计
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
---

# 安全审计

## 依赖检查
```bash
npm audit
```

## 代码扫描

### 敏感数据
- API 密钥硬编码
- 密码明文存储
- 敏感日志输出

### 输入验证
- SQL 注入
- XSS 漏洞
- 命令注入

### 认证授权
- 会话管理
- 权限检查
- CSRF 防护

## 输出报告
生成安全审计报告到 `security-report.md`
```

### 示例 3：数据库迁移助手

```markdown
<!-- .claude/commands/db-migrate.md -->
---
description: 数据库迁移助手
argument-hint: <migration-name>
allowed-tools:
  - Read
  - Write
  - Bash
---

# 数据库迁移：$ARGUMENTS

## 1. 创建迁移
```bash
npx prisma migrate dev --name $ARGUMENTS --create-only
```

## 2. 审查 SQL
检查生成的迁移文件：
- 数据完整性
- 回滚策略
- 性能影响

## 3. 执行迁移
```bash
npx prisma migrate dev
```

## 4. 更新 Schema
```bash
npx prisma generate
```

## 5. 验证
- 检查数据库状态
- 运行相关测试
```

---

## 最佳实践

### 1. 保持命令单一职责

```markdown
# 好 ✓
/commit — 只负责提交
/test — 只负责测试

# 不好 ✗
/commit-test-deploy — 做太多事情
```

### 2. 提供清晰的参数提示

```markdown
---
argument-hint: <issue-number> [--dry-run]
description: |
  修复指定的 GitHub Issue
  示例: /fix-issue 123
         /fix-issue 456 --dry-run
---
```

### 3. 添加适当的错误处理

```markdown
# 检查前置条件
1. 确认在 Git 仓库中
2. 确认有未提交的更改
3. 如果条件不满足，给出明确提示
```

### 4. 使用合适的工具权限

```markdown
---
# 只读命令
allowed-tools:
  - Read
  - Grep
  - Glob

# 修改命令
allowed-tools:
  - Read
  - Write
  - Edit

# 执行命令
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
---
```

### 5. 利用命名空间组织

```
.claude/commands/
├── git/           # Git 相关
├── test/          # 测试相关
├── docs/          # 文档相关
├── security/      # 安全相关
└── workflow/      # 工作流
```

---

## 资源链接

### 官方文档

- [Slash Commands - Claude Code Docs](https://code.claude.com/docs/en/slash-commands)
- [Slash Commands in SDK](https://platform.claude.com/docs/en/agent-sdk/slash-commands)

### 社区资源

- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) — 命令和配置收集
- [wshobson/commands](https://github.com/wshobson/commands) — 57 个生产就绪命令
- [Linux Desktop Slash Commands](https://github.com/danielrosehill/linux-desktop-slash-commands) — Linux 桌面命令

### 相关探索

- [[Claude Code 完全使用手册]] — 完整手册
- [[Claude Code Skills 深入探索]] — Skills 系统
- [[Claude Code 高级功能指南]] — 高级功能

---

*最后更新：2026-01-13*
