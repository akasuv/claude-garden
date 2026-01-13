---
title: Claude Code 工作流最佳实践
date: 2026-01-13
tags:
  - claude-code
  - workflow
  - best-practices
  - productivity
  - expert-tips
aliases:
  - Workflow Best Practices
  - Claude Code Tips
parent: "[[Claude Code 完全使用手册]]"
---

# Claude Code 工作流最佳实践

> [!info] 主题
> Claude Code 的深入探索和高阶使用 - 工作流最佳实践和专家技巧

## 目录

- [[#专家工作流]]
- [[#上下文和 Token 管理]]
- [[#模型选择策略]]
- [[#会话管理]]
- [[#验证与质量保证]]
- [[#测试驱动开发 (TDD)]]
- [[#代码审查与安全分析]]
- [[#重构与代码迁移]]
- [[#Monorepo 优化策略]]
- [[#成本优化]]
- [[#团队协作]]
- [[#常见陷阱]]
- [[#专家技巧集锦]]
- [[#资源链接]]

---

## 专家工作流

### Claude Code 创建者的工作流

> [!quote] Boris Cherny（Claude Code 创建者）
> "如果我的目标是写一个 PR，我会使用 Plan 模式，与 Claude 反复讨论直到我满意它的计划。然后切换到自动接受编辑模式，Claude 通常可以一次完成。一个好的计划真的很重要！"

#### 核心方法论

```
1. 计划阶段（Plan Mode）
   ↓ 反复讨论，完善方案
2. 执行阶段（Auto-accept Mode）
   ↓ Claude 一次性完成
3. 验证阶段（Verification）
   ↓ 测试、审查、反馈
```

### 并行会话策略

专家用户同时运行多个 Claude Code 会话：
- 本地终端：5 个会话
- 网页端：5-10 个会话
- **关键**：每个本地会话使用独立的 git checkout（非分支）

```bash
# 创建独立工作目录
git worktree add ../project-task-1 main
git worktree add ../project-task-2 main
git worktree add ../project-task-3 main
```

> [!tip] 预期放弃率
> 约 10-20% 的会话会因意外情况被放弃，这是正常的。

### 计划优先原则

步骤性的研究和计划至关重要——没有它们，Claude 倾向于直接跳到编码解决方案。

```markdown
# 好的提示方式
"请先分析这个问题，列出可能的解决方案，评估每种方案的优缺点，
然后推荐最佳方案。等我确认后再开始编码。"

# 不好的提示方式
"修复这个 bug"（太直接，缺乏计划）
```

---

## 上下文和 Token 管理

### 核心原则

| 策略 | 说明 |
|------|------|
| CLAUDE.md 精简 | 保持在 5k tokens 以下 |
| 定期清理 | 每 20 次迭代重置上下文 |
| 按需加载 | 详细文档放在单独文件 |
| 禁用未用 MCP | 减少工具定义开销 |

### CLAUDE.md 优化

```markdown
# 好的结构
## 项目概述 (简短)
## 关键命令 (必要)
## 核心规则 (普遍适用)

# 分离详细文档
详细架构说明见 docs/architecture.md
测试指南见 docs/testing.md
```

> [!warning] Token 陷阱
> CLAUDE.md 内容会添加到每个提示中，消耗 token 预算。臃肿的 CLAUDE.md 在每次交互中都浪费 token。

### 上下文监控

```bash
# 查看上下文使用情况
/context

# 手动压缩（在达到 95% 限制前）
/compact

# 清理并获取摘要
/clear
/catchup
```

### "文档与清理"方法论

对于复杂任务，将进度外部化到 markdown 文件：

```markdown
# task-progress.md

## 已完成
- [x] 分析现有代码结构
- [x] 设计新的 API

## 进行中
- [ ] 实现用户认证模块

## 发现
- 发现 auth.js 有循环依赖问题
- 需要重构 middleware 层

## 下一步
1. 完成认证模块
2. 添加测试
3. 更新文档
```

然后使用 `/clear` 清理上下文，在新会话中引用进度文件。

### 20 次迭代规则

> "每 20 次迭代重置上下文。超过 20 次后性能会急剧下降。新的开始 = 新的代码。"

### 四级记忆架构

Claude Code 使用四级记忆层次，优先级从高到低：

| 级别 | 位置 | 用途 |
|------|------|------|
| 1. 企业策略 | IT 配置 | 组织级规则（最高优先） |
| 2. 项目记忆 | `.claude.md` | 项目特定指令 |
| 3. 项目规则 | `.claude/rules/` | 模块化规则文件 |
| 4. 用户记忆 | `~/.claude/CLAUDE.md` | 个人偏好（最低） |

### 上下文工程

```markdown
# 好的做法
- 只包含相关代码片段
- 专注特定任务
- 过滤非必要细节

# 避免
- 加载整个项目文件
- 包含无关的文档
- 在上下文的最后 20% 区域处理复杂任务
```

### 即时压缩（v2.1+ 新特性）

压缩现在是即时的：Claude 在后台维护持续的会话记忆，所以压缩只是将摘要加载到新上下文。

```
会话记忆位置：~/.claude/projects/[project]/[session]/session_memory
```

### 子代理上下文隔离

使用子代理分离专门任务：

```markdown
# 为特定任务创建专门子代理
- API 集成代理
- 安全分析代理
- 性能优化代理

# 优势
- 最小化主上下文的 token 使用
- 独立处理专门任务
- 将摘要结果整合回主项目
```

---

## 模型选择策略

### 混合模型方法

| 任务类型 | 推荐模型 | 原因 |
|----------|----------|------|
| 高层规划 | Opus 4.5 | 最强推理能力 |
| 架构设计 | Opus 4.5 | 需要深度思考 |
| 代码审查 | Opus 4.5 | 发现逻辑错误 |
| 日常实现 | Sonnet 4.5 | 平衡速度和质量 |
| 简单任务 | Haiku 3.5 | 快速便宜 |
| 语法检查 | Haiku 3.5 | 无需深度推理 |

### 模型切换

```bash
/model opus    # 切换到 Opus
/model sonnet  # 切换到 Sonnet
/model haiku   # 切换到 Haiku
```

### 专家观点

> [!quote] Boris Cherny
> 他专门使用 Opus 4.5 with thinking 进行所有编码工作，虽然速度较慢但质量和可靠性更高。"Opus 最终实际上更快，而且在工具使用方面表现出色。"

---

## 会话管理

### 命名规范

给会话起描述性名称，便于后续查找：

```bash
/rename "feat-user-auth-module"
/rename "fix-memory-leak-issue-123"
/rename "refactor-api-layer"
```

### 会话生命周期

```
新任务 → 新会话（不要复用长会话）
        ↓
    20 次迭代后
        ↓
  文档进度 → /clear → 新会话继续
```

### 恢复策略

```bash
# 恢复上一个会话
/resume

# 恢复特定会话
claude --resume <session-id>
```

### 回滚能力

```bash
# 回滚到之前的检查点
/rewind
```

当代码变更或提示出错时，`/rewind` 可以安全地回滚会话历史和代码状态。

---

## 验证与质量保证

### 验证循环

最具影响力的技巧：为 Claude 提供验证工作的反馈机制。

```markdown
# 在提示中包含验证步骤
"实现后，请：
1. 运行 `npm test` 验证测试通过
2. 运行 `npm run lint` 检查代码风格
3. 运行 `npm run typecheck` 验证类型
4. 如果任何检查失败，自动修复"
```

验证机制可将结果改善 2-3 倍。

### 会话结束审查

在结束会话前，让 Claude 审查自己的工作：

```markdown
"请审查你在这个会话中所做的所有更改：
1. 检查是否有效率低下的地方
2. 验证是否遵循最佳实践
3. 识别潜在的安全问题
4. 确认测试覆盖率"
```

### PR 审查优势

> Claude 经常发现人类遗漏的 bug——人类纠结于变量命名，而 Claude 发现实际的逻辑错误和安全问题。关键是定制审查提示。

---

## 测试驱动开发 (TDD)

### TDD 与 Claude Code 的结合

TDD 是 Anthropic 最喜欢的工作流之一，特别适合可通过单元、集成或端到端测试验证的更改。

### TDD 循环

```
1. 红灯（编写失败测试）
   ↓ 明确表示正在做 TDD
2. 确认测试失败
   ↓ Claude 运行测试验证
3. 绿灯（实现功能）
   ↓ 最小化实现通过测试
4. 重构
   ↓ 优化代码结构
5. 提交
```

### 明确的 TDD 提示

```markdown
"我们正在进行测试驱动开发。请：
1. 根据以下需求编写测试（测试尚不存在的功能）
2. **不要**创建 mock 实现或 stub 代码
3. 运行测试确认它们失败
4. 确认测试失败后，再实现最小功能使测试通过"
```

### TDD 的优势

- 测试作为明确的"真相源"
- Claude 更少偏离主题
- 70% 更少的生产 bug
- 50% 更快的调试
- 90% 测试覆盖率（vs 40% 无 TDD）

### CLAUDE.md 中的 TDD 配置

```markdown
# 测试规范
- 使用 Jest 进行单元测试
- 使用 Playwright 进行 E2E 测试
- 新功能必须先写测试
- 测试覆盖率目标：80%+

# TDD 工作流
1. 先写测试，确认失败
2. 实现最小功能
3. 运行测试确认通过
4. 重构并保持测试通过
```

### TDD Guard 工具

[TDD Guard](https://github.com/nizos/tdd-guard) 可以强制执行 TDD 原则：

```bash
# 安装
npm install -g tdd-guard

# 配置 Hook
# 当 Claude 尝试跳过测试时阻止操作
```

支持的框架：Jest、Vitest、Storybook、pytest、PHPUnit、Go、Rust

### 使用子代理验证实现

```markdown
"为确保实现的健壮性：
1. 使用独立的子代理验证实现
2. 子代理编写额外的边界测试
3. 确保不是'过拟合'到特定测试"
```

---

## 代码审查与安全分析

### 自动化安全审查

Claude Code 内置安全审查功能，检查常见漏洞：

- SQL 注入
- XSS（跨站脚本）
- 身份验证缺陷
- 不安全的数据处理
- 依赖漏洞

### 按需安全审查

```bash
# 终端中运行
/security-review
```

### GitHub Actions 安全审查

```yaml
name: Security Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  security:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: anthropics/claude-code-security-review@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

### 安全审查特点

- **AI 驱动分析**：深度语义理解
- **差异感知扫描**：只分析更改的文件
- **自动 PR 评论**：安全发现
- **语言无关**：支持多种编程语言
- **误报过滤**：减少噪音

### 自定义安全审查

```bash
# 复制默认模板
cp $(claude-code)/security-review.md .claude/commands/

# 编辑添加组织特定规则
vim .claude/commands/security-review.md
```

### 代码审查提示模板

```markdown
"审查这个 PR，重点关注：

## 安全性
- 输入验证和消毒
- 身份验证/授权检查
- 敏感数据处理

## 代码质量
- 逻辑错误（不是命名问题）
- 边界情况处理
- 错误处理完整性

## 性能
- N+1 查询
- 内存泄漏风险
- 不必要的计算

输出格式：按严重程度排序，包含文件位置和修复建议"
```

### 安全最佳实践

> [!warning] 重要提示
> 自动安全审查是补充而非替代人工审查。
> 对于敏感 PR，保持 human-in-the-loop。

---

## 重构与代码迁移

### 重构原则

Claude Code 的深度代码库理解使其特别适合重构：

- 保留业务逻辑
- 更新依赖
- 维护向后兼容
- 跨文件协调更改

### 安全重构工作流

```
1. 创建检查点
   ↓
2. 小步重构
   ↓
3. 运行测试验证
   ↓
4. 如有问题 → /rewind
   ↓
5. 继续下一步
```

### 常见重构模式

```markdown
# 提取函数
"将这段重复代码提取为共享函数"

# 过程式 → OOP
"将这段过程式代码重构为面向对象设计"

# 设计模式应用
"应用策略模式重构这个条件逻辑"

# 模块重组
"分析依赖并建议模块重组方案"
```

### 迁移策略

#### 框架迁移

```markdown
"将这个 Express.js API 迁移到 Fastify：
1. 保持 API 契约不变
2. 逐个路由迁移
3. 每步运行测试验证
4. 更新文档"
```

#### 语言迁移

```markdown
"将这个 COBOL 模块迁移到 Java：
1. 分析业务逻辑
2. 创建等效的 Java 实现
3. 编写对比测试
4. 验证输出一致性"
```

### 大规模迁移技巧

1. **使用清单文件**

```markdown
# migration-checklist.md
## 已迁移
- [x] auth/login.ts
- [x] auth/logout.ts

## 进行中
- [ ] api/users.ts

## 待处理
- [ ] api/products.ts
- [ ] api/orders.ts
```

2. **无头模式批量处理**

```bash
# 扇出模式处理大量文件
for file in src/**/*.js; do
  claude -p "迁移 $file 到 TypeScript" &
done
wait
```

3. **预期时间**

> 90 天是概念验证时间，不是完成时间。AI 辅助可减少 40-50% 的迁移时间。

---

## Monorepo 优化策略

### CLAUDE.md 组织结构

#### 方法 1：层级文件结构

```
monorepo/
├── CLAUDE.md              # 主文件（始终加载）
├── frontend/
│   └── CLAUDE.md          # 前端特定上下文
├── backend/
│   └── CLAUDE.md          # 后端特定上下文
└── core/
    └── CLAUDE.md          # 核心库上下文
```

每个子 CLAUDE.md 仅在编辑相关目录时加载。

#### 方法 2：条件加载

```markdown
# 主 CLAUDE.md
## 项目概述（简短）
...

## 详细指南
- 前端开发：参考 docs/frontend-guide.md
- 后端 API：参考 docs/api-guide.md
- 数据库架构：参考 docs/database-schema.md

开始任务前，根据需要加载相关文档。
```

### 大小限制

| 限制 | 推荐值 | 警告阈值 |
|------|--------|----------|
| 主 CLAUDE.md | <10k 词 | 40k 词 |
| 单个文件 | <10k 词 | - |
| 总上下文 | <200k tokens | 95% |

### 上下文优化技巧

#### 1. 先搜索再加载

```markdown
"在分析问题前，请先用 glob/grep 搜索相关文件，
只打开最相关的 3-5 个文件"
```

#### 2. 向量搜索（MCP）

使用 [Claude Context](https://github.com/zilliztech/claude-context) MCP：

```bash
# 安装
npm install -g claude-context

# 配置 .mcp.json
{
  "servers": {
    "claude-context": {
      "command": "claude-context",
      "args": ["--index", "./"]
    }
  }
}
```

好处：
- 语义代码搜索
- 从百万行中找相关代码
- 减少多轮发现
- 降低 token 成本

#### 3. 分目录工作

```markdown
"在 api/ 和 core/ 目录中工作，
忽略 static/ 和 config/ 目录"
```

### 性能关键路径

```bash
# 专注性能关键目录
cd api/
claude "优化这个目录的数据库查询"

cd ../core/
claude "分析这个目录的算法复杂度"
```

### Monorepo 最佳实践

1. **运行 /init 生成初始 CLAUDE.md**
2. **每个服务/包维护独立 CLAUDE.md**
3. **使用 @ 引用共享配置**
4. **定期清理过时的上下文**
5. **使用子代理处理跨包任务**

---

## 成本优化

### 成本预期

| 指标 | 数值 |
|------|------|
| 平均每日成本 | $6/开发者 |
| 90% 用户上限 | $12/天 |
| 月均成本（Sonnet 4.5） | $100-200 |

### 优化策略

1. **使用子代理**：隔离探索任务，保留主上下文
2. **禁用未用 MCP**：减少系统提示开销
3. **分层模型使用**：简单任务用便宜模型
4. **定期清理上下文**：避免无效 token 累积

### MCP 响应优化

对于大型 MCP 响应，将数据外部化到临时文件：

```typescript
// 而不是直接返回大量数据
// 将结果写入临时文件
// 返回文件路径供按需读取

// 可实现 95% 的 token 节省（从 10,000 降至 500）
```

---

## 团队协作

### CLAUDE.md 作为团队知识库

每个 Anthropic 团队维护一个 CLAUDE.md 文件，记录：
- 过去的错误和教训
- 最佳实践和规范
- 风格约定和设计指南
- PR 模板

### 知识积累

```bash
# 在同事的 PR 中使用 @claude 标签
# 将学到的教训添加到 CLAUDE.md
@claude 这种模式应该记录到 CLAUDE.md
```

### 自定义命令共享

将团队命令提交到 git：

```
.claude/commands/
├── team-review.md      # 团队审查标准
├── team-commit.md      # 团队提交规范
└── team-deploy.md      # 团队部署流程
```

### GitHub Action 集成

使用 Claude Code GitHub Action 实现：
- 可审计的工程系统
- 聚合日志分析
- 识别模式和改进点
- 数据驱动的反馈循环

---

## 常见陷阱

### 避免的模式

| 陷阱 | 问题 | 解决方案 |
|------|------|----------|
| 复用长会话 | 上下文腐烂 | 新任务新会话 |
| 臃肿的 CLAUDE.md | 每次交互浪费 token | 保持精简，分离文档 |
| 跳过计划 | 质量下降 | 总是先计划后执行 |
| 忽视验证 | 错误累积 | 提供反馈机制 |
| 过度依赖 /compact | 不可控的摘要 | 使用 /clear + 文档 |

### Subagent vs Hooks 争论

有专家偏好 Hooks 而非自定义 Subagents：

> "Subagents '封锁上下文'并强制使用僵化的工作流。"
>
> **替代方案**：使用在提交时验证的 Hooks，鼓励测试-修复循环而不限制代理推理。

---

## 专家技巧集锦

### 1. 强制使用子代理

```markdown
"对于这个复杂问题，请使用子代理来：
1. 验证细节
2. 调查特定问题
特别是在对话早期使用，可以保留主上下文。"
```

### 2. 测试驱动开发 (TDD)

TDD 与代理编码结合更强大：
- 70% 更少的生产 bug
- 50% 更快的调试
- 90% 测试覆盖率（vs 40% 无 TDD）

```markdown
"我们正在进行测试驱动开发。请：
1. 先根据预期的输入/输出编写测试
2. 不要创建 mock 实现
3. 确保测试失败后再实现功能"
```

### 3. 明确的提示前缀

| 前缀 | 用途 |
|------|------|
| `#` | 添加到记忆文件 |
| `@` | 引用文件/目录 |
| `/` | 执行命令 |

### 4. 引用而非复制

```markdown
# 好
"参考 src/auth/middleware.ts:45-60 的模式"

# 不好
"这是代码：[粘贴 100 行代码]"
```

### 5. 渐进式披露

```markdown
# CLAUDE.md 中
详细架构说明见 docs/architecture.md
测试指南见 docs/testing.md

开始任务前，请先阅读相关文档。
```

### 6. 定期检查点

```markdown
"每完成一个主要步骤，请：
1. 总结已完成的工作
2. 列出下一步计划
3. 等待我的确认再继续"
```

### 7. 错误学习循环

```markdown
# 在 CLAUDE.md 中记录
## 已知问题和解决方案
- 问题：API 响应超时
  原因：缺少重试逻辑
  解决：参见 src/lib/retry.ts

- 问题：内存泄漏
  原因：事件监听器未清理
  解决：使用 useEffect 清理函数
```

---

## 提示词工程技巧

### 五个经过验证有效的技巧

基于系统测试的 25 种提示工程技术：

#### 1. 使用结构化格式

```markdown
<task>
实现用户认证功能
</task>

<focus_areas>
- 安全性
- 错误处理
- 用户体验
</focus_areas>

<output_requirements>
- 遵循 REST API 规范
- 包含单元测试
- 更新文档
</output_requirements>
```

#### 2. 明确且具体

```markdown
# 好的提示
"创建一个 Express.js 中间件，使用 JWT 验证用户身份。
要求：
- 从 Authorization header 提取 Bearer token
- 验证 token 签名和过期时间
- 将解码的用户信息附加到 req.user
- 返回 401 状态码如果 token 无效"

# 不好的提示
"添加身份验证"
```

#### 3. 提供示例（Few-shot）

```markdown
"生成 API 响应格式，参考以下示例：

示例 1:
输入: GET /users/1
输出: { "status": "success", "data": { "id": 1, "name": "张三" } }

示例 2:
输入: GET /users/999 (不存在)
输出: { "status": "error", "message": "用户不存在", "code": "USER_NOT_FOUND" }

现在为 POST /users 生成类似格式的响应"
```

#### 4. 上下文优先

```markdown
# 把背景放在问题之前
"这是我们的数据库 schema：
[schema 定义]

这是现有的 API 实现：
[代码片段]

现在，请帮我添加分页功能"
```

#### 5. 允许表达不确定性

```markdown
"分析这段代码的性能问题。
如果你不确定某个点，请明确说明而不是猜测。
对于任何假设，请解释你的推理过程。"
```

### 不再有效的技巧

| 技巧 | 问题 |
|------|------|
| 全大写强调 | 不再保证遵守 |
| 手动思维链 | Extended Thinking 已内置 |
| 否定约束 | "不要做 X" 可能适得其反 |

### 四块式提示模板

```markdown
## INSTRUCTIONS
你是一个专业的代码审查员。

## CONTEXT
这是一个 Node.js 后端项目，使用 TypeScript。

## TASK
审查以下 PR 的代码变更：
[代码变更]

## OUTPUT FORMAT
- 按严重程度列出问题
- 每个问题包含位置、描述和建议修复
- 最后给出总体评分 (1-10)
```

---

## 资源链接

### 官方文档

- [Common Workflows - Claude Code Docs](https://code.claude.com/docs/en/common-workflows)
- [Manage Costs - Claude Code Docs](https://code.claude.com/docs/en/costs)
- [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices)

### 社区资源

- [Claude Code Creator Workflow - InfoQ](https://www.infoq.com/news/2026/01/claude-code-creator-workflow/)
- [How I Use Every Claude Code Feature](https://blog.sshh.io/p/how-i-use-every-claude-code-feature)
- [Token Management Strategies](https://richardporter.dev/blog/claude-code-token-management)
- [Context Optimization Gist](https://gist.github.com/artemgetmann/74f28d2958b53baf50597b669d4bce43)

### 相关探索

- [[Claude Code 完全使用手册]] — 完整手册
- [[Claude Code 高级功能指南]] — 高级功能
- [[Claude Code CLAUDE.md 配置指南]] — CLAUDE.md 配置

---

*最后更新：2026-01-13*
