---
title: Claude Agent SDK 深入探索
date: 2026-01-13
tags:
  - claude-code
  - sdk
  - typescript
  - python
  - agent
  - api
aliases:
  - Agent SDK Guide
  - Claude SDK
parent: "[[Claude Code 完全使用手册]]"
---

# Claude Agent SDK 深入探索

> [!info] 主题
> Claude Code 的深入探索和高阶使用 - Claude Agent SDK (原 Claude Code SDK)

## 目录

- [[#概述]]
- [[#安装与配置]]
- [[#核心 API]]
- [[#TypeScript SDK]]
- [[#Python SDK]]
- [[#高级功能]]
- [[#自定义工具]]
- [[#权限管理]]
- [[#会话管理]]
- [[#成本跟踪]]
- [[#最佳实践]]
- [[#实战案例]]
- [[#资源链接]]

---

## 概述

Claude Agent SDK 允许你构建能够自主读取文件、运行命令、搜索网络、编辑代码等的 AI 代理。它提供了与 Claude Code 相同的工具、代理循环和上下文管理能力。

> [!note] 名称变更
> Claude Code SDK 已重命名为 Claude Agent SDK，反映了该 SDK 在构建 AI 代理方面更广泛的能力。

### 核心特性

- **双语言支持**：TypeScript 和 Python
- **流式输出**：用于交互式低延迟体验
- **单次执行**：用于批处理或确定性运行
- **内置工具**：Read、Write、Edit、Bash、Glob、Grep、WebSearch、WebFetch
- **MCP 集成**：通过 Model Context Protocol 扩展能力

### 架构组件

```
用户代码
    ↓
Claude Agent SDK
    ↓
Claude Code Runtime
    ↓
Claude API / 工具执行
```

---

## 安装与配置

### 前置条件

确保已安装并认证 Claude Code：

```bash
# 安装 Claude Code
npm install -g @anthropic-ai/claude-code

# 认证
claude
# 按提示完成认证
```

### TypeScript 安装

```bash
npm install @anthropic-ai/claude-agent-sdk
# 或
pnpm add @anthropic-ai/claude-agent-sdk
```

### Python 安装

```bash
pip install claude-agent-sdk
# 或
uv pip install claude-agent-sdk
```

> [!tip] Python SDK 特性
> Python SDK 自动捆绑了 Claude Code CLI，无需单独安装。

---

## 核心 API

### query() 函数

`query()` 是主要入口点，创建代理循环并返回异步迭代器：

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';

for await (const message of query({
  prompt: "分析这个项目的架构",
  options: {
    model: "sonnet",
    maxTurns: 50
  }
})) {
  console.log(message);
}
```

### 消息类型

| 类型 | 说明 |
|------|------|
| `system` | 初始化消息 |
| `assistant` | Claude 的响应或工具调用 |
| `user` | 用户输入 |
| `result` | 完成状态 |

### 基本选项

```typescript
interface QueryOptions {
  prompt: string;
  options?: {
    model?: "opus" | "sonnet" | "haiku";
    allowedTools?: string[];
    disallowedTools?: string[];
    maxTurns?: number;
    systemPrompt?: string;
    permissionMode?: "default" | "acceptEdits" | "bypassPermissions";
  };
}
```

---

## TypeScript SDK

### 基本用法

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';

async function main() {
  for await (const message of query({
    prompt: "创建一个 Express.js API 服务器",
    options: {
      model: "sonnet",
      allowedTools: ["Read", "Write", "Edit", "Bash"],
      maxTurns: 100
    }
  })) {
    if (message.type === 'assistant') {
      console.log('Claude:', message.content);
    } else if (message.type === 'result') {
      console.log('完成:', message.status);
    }
  }
}

main();
```

### V2 接口（预览）

新的 V2 接口使用 `send()` 和 `receive()` 模式，简化多轮对话：

```typescript
import { createAgent } from '@anthropic-ai/claude-agent-sdk/v2';

const agent = createAgent({
  model: "sonnet"
});

// 发送消息
agent.send("分析项目结构");

// 接收响应
for await (const response of agent.receive()) {
  console.log(response);
}

// 继续对话
agent.send("重构 main.ts 文件");
```

### 结构化输出

使用 JSON Schema 强制特定响应格式：

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';
import { z } from 'zod';

const AnalysisSchema = z.object({
  summary: z.string(),
  issues: z.array(z.object({
    severity: z.enum(['low', 'medium', 'high']),
    description: z.string(),
    file: z.string()
  })),
  recommendations: z.array(z.string())
});

for await (const message of query({
  prompt: "分析代码质量并返回结构化报告",
  options: {
    outputSchema: AnalysisSchema
  }
})) {
  // 响应将符合 schema
}
```

---

## Python SDK

### 基本用法

```python
from claude_agent_sdk import query

async def main():
    async for message in query(
        prompt="分析这个 Python 项目",
        model="sonnet",
        allowed_tools=["Read", "Glob", "Grep"],
        max_turns=50
    ):
        if message.type == "assistant":
            print(f"Claude: {message.content}")
        elif message.type == "result":
            print(f"完成: {message.status}")

import asyncio
asyncio.run(main())
```

### ClaudeSDKClient 高级用法

`ClaudeSDKClient` 支持自定义工具和钩子：

```python
from claude_agent_sdk import ClaudeSDKClient

client = ClaudeSDKClient()

# 定义自定义工具
@client.tool
def fetch_weather(city: str) -> str:
    """获取指定城市的天气信息"""
    # 实现逻辑
    return f"{city} 的天气: 晴朗，25°C"

# 定义钩子
@client.hook("PreToolUse")
def validate_tool(tool_name: str, params: dict) -> bool:
    """验证工具调用"""
    if tool_name == "Bash" and "rm" in params.get("command", ""):
        return False  # 阻止危险命令
    return True

# 执行查询
async for message in client.query("获取北京的天气"):
    print(message)
```

### 同步 API

```python
from claude_agent_sdk import query_sync

result = query_sync(
    prompt="列出项目中的所有 Python 文件",
    model="haiku"
)
print(result)
```

---

## 高级功能

### 子代理

通过定义特定提示和工具限制来委托专业任务：

```typescript
import { query, defineAgent } from '@anthropic-ai/claude-agent-sdk';

const securityAgent = defineAgent({
  name: "security-scanner",
  systemPrompt: "你是一个安全审计专家，专注于发现代码漏洞",
  allowedTools: ["Read", "Grep", "Glob"]
});

for await (const message of query({
  prompt: "使用安全扫描器检查代码",
  agents: [securityAgent]
})) {
  // ...
}
```

### 钩子

通过 `PreToolUse` 回调拦截工具执行：

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';

for await (const message of query({
  prompt: "重构代码",
  options: {
    hooks: {
      PreToolUse: async (toolName, params) => {
        console.log(`即将执行: ${toolName}`);
        if (toolName === "Bash" && params.command.includes("rm")) {
          return { decision: "block", reason: "不允许删除操作" };
        }
        return { decision: "allow" };
      }
    }
  }
})) {
  // ...
}
```

### MCP 服务器

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';

for await (const message of query({
  prompt: "从数据库获取用户列表",
  options: {
    mcpServers: {
      postgres: {
        command: "npx",
        args: ["@modelcontextprotocol/server-postgres"],
        env: {
          DATABASE_URL: process.env.DATABASE_URL
        }
      }
    }
  }
})) {
  // ...
}
```

---

## 自定义工具

### TypeScript 定义

```typescript
import { query, defineTool } from '@anthropic-ai/claude-agent-sdk';
import { z } from 'zod';

const weatherTool = defineTool({
  name: "get_weather",
  description: "获取指定城市的天气",
  inputSchema: z.object({
    city: z.string().describe("城市名称"),
    unit: z.enum(["celsius", "fahrenheit"]).default("celsius")
  }),
  handler: async ({ city, unit }) => {
    // 实现获取天气逻辑
    return `${city}: 25°${unit === 'celsius' ? 'C' : 'F'}`;
  }
});

for await (const message of query({
  prompt: "北京今天天气怎么样？",
  options: {
    tools: [weatherTool]
  }
})) {
  // ...
}
```

### Python 定义

```python
from claude_agent_sdk import ClaudeSDKClient

client = ClaudeSDKClient()

@client.tool
def search_database(query: str, table: str) -> list:
    """
    搜索数据库

    Args:
        query: 搜索查询
        table: 表名

    Returns:
        匹配的记录列表
    """
    # 实现数据库搜索
    return [{"id": 1, "name": "example"}]
```

---

## 权限管理

### 权限模式

| 模式 | 说明 |
|------|------|
| `default` | 默认，需要用户确认敏感操作 |
| `acceptEdits` | 自动接受文件编辑 |
| `bypassPermissions` | 跳过所有权限检查（仅限受控环境） |

### 细粒度控制

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';

for await (const message of query({
  prompt: "重构项目",
  options: {
    canUseTool: async (toolName, params) => {
      // 只允许读取特定目录
      if (toolName === "Read") {
        return params.path.startsWith("/safe/directory");
      }
      // 禁止所有 Bash 命令
      if (toolName === "Bash") {
        return false;
      }
      return true;
    }
  }
})) {
  // ...
}
```

---

## 会话管理

### 保持会话

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';

let sessionId: string | undefined;

// 第一轮对话
for await (const message of query({
  prompt: "分析项目结构"
})) {
  if (message.type === 'system') {
    sessionId = message.session_id;
  }
}

// 继续对话
for await (const message of query({
  prompt: "基于刚才的分析，建议重构方案",
  options: {
    sessionId  // 使用之前的会话 ID
  }
})) {
  // 保留之前的上下文
}
```

### 会话恢复

```typescript
// 恢复指定会话
for await (const message of query({
  prompt: "继续",
  options: {
    resume: "session-uuid-here"
  }
})) {
  // ...
}
```

---

## 成本跟踪

### 监控 Token 和成本

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';

let totalCost = 0;
let totalTokens = 0;

for await (const message of query({
  prompt: "执行复杂任务"
})) {
  if (message.type === 'result') {
    totalCost += message.total_cost_usd || 0;
    totalTokens += message.total_tokens || 0;
  }
}

console.log(`总成本: $${totalCost.toFixed(4)}`);
console.log(`总 Token: ${totalTokens}`);
```

### 成本分解

```typescript
interface CostBreakdown {
  input_tokens: number;
  output_tokens: number;
  cache_read_tokens: number;
  cache_write_tokens: number;
  cost_usd: number;
}

// 按模型跟踪成本
const costByModel: Record<string, CostBreakdown> = {};
```

---

## 最佳实践

### 1. 明确定义代理职责

```typescript
const agent = defineAgent({
  systemPrompt: `你是一个专业的代码审查员。

职责：
1. 检查代码质量
2. 识别潜在 bug
3. 建议优化方案

限制：
- 不修改代码
- 不执行命令
- 只提供建议`
});
```

### 2. 限制工具权限

```typescript
// 只允许必要的工具
allowedTools: ["Read", "Glob", "Grep"]

// 明确禁止危险工具
disallowedTools: ["Bash", "Write"]
```

### 3. 设置合理的轮数限制

```typescript
maxTurns: 50  // 防止无限循环
```

### 4. 实现错误处理

```typescript
try {
  for await (const message of query({ prompt })) {
    if (message.type === 'error') {
      console.error('错误:', message.error);
      break;
    }
  }
} catch (error) {
  console.error('查询失败:', error);
}
```

### 5. 使用结构化输出

```typescript
// 定义明确的输出 schema
outputSchema: z.object({
  status: z.enum(['success', 'failure']),
  results: z.array(z.object({...}))
})
```

---

## 实战案例

### 案例 1：自动化代码审查

```typescript
import { query } from '@anthropic-ai/claude-agent-sdk';

async function reviewPR(prNumber: number) {
  const results = [];

  for await (const message of query({
    prompt: `审查 PR #${prNumber}：
    1. 检查代码风格
    2. 识别潜在问题
    3. 评估测试覆盖率
    4. 提供改进建议`,
    options: {
      model: "sonnet",
      allowedTools: ["Read", "Glob", "Grep", "Bash"],
      mcpServers: {
        github: {
          command: "npx",
          args: ["@modelcontextprotocol/server-github"]
        }
      }
    }
  })) {
    if (message.type === 'assistant') {
      results.push(message.content);
    }
  }

  return results.join('\n');
}
```

### 案例 2：文档生成器

```python
from claude_agent_sdk import query

async def generate_docs(project_path: str):
    """为项目生成 API 文档"""

    async for message in query(
        prompt=f"""分析 {project_path} 中的代码并生成 API 文档：

        1. 扫描所有公共 API
        2. 提取函数签名和类型
        3. 生成 Markdown 格式文档
        4. 包含使用示例""",
        model="sonnet",
        allowed_tools=["Read", "Glob", "Grep", "Write"],
        max_turns=100
    ):
        if message.type == "result":
            return message.content
```

### 案例 3：安全扫描器

```typescript
import { query, defineAgent } from '@anthropic-ai/claude-agent-sdk';

const securityScanner = defineAgent({
  name: "security-scanner",
  systemPrompt: `你是安全专家，专注于：
  - OWASP Top 10 漏洞
  - 敏感数据泄露
  - 依赖安全性
  - 认证/授权问题`,
  allowedTools: ["Read", "Grep", "Glob"]
});

async function scanProject(path: string) {
  for await (const message of query({
    prompt: `扫描 ${path} 的安全问题`,
    agents: [securityScanner],
    options: {
      outputSchema: z.object({
        vulnerabilities: z.array(z.object({
          severity: z.enum(['critical', 'high', 'medium', 'low']),
          type: z.string(),
          location: z.string(),
          recommendation: z.string()
        }))
      })
    }
  })) {
    // 处理结构化安全报告
  }
}
```

---

## 多代理编排

### 编排模式

#### 1. 直接子代理委托

```typescript
// 主代理
const orchestrator = defineAgent({
  name: "orchestrator",
  systemPrompt: "你是项目协调者，负责分配任务给专家代理"
});

// 子代理
const codeWriter = defineAgent({
  name: "code-writer",
  systemPrompt: "你是代码实现专家",
  allowedTools: ["Read", "Write", "Edit", "Bash"]
});

const reviewer = defineAgent({
  name: "reviewer",
  systemPrompt: "你是代码审查专家",
  allowedTools: ["Read", "Grep", "Glob"]
});
```

#### 2. 动态任务分配

```typescript
for await (const message of query({
  prompt: "实现用户认证功能",
  agents: [orchestrator, codeWriter, reviewer],
  options: {
    orchestrationMode: "dynamic",
    maxDelegations: 5
  }
})) {
  // 编排器自动分配任务
}
```

### 并行执行

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

// 并行执行多个独立任务
const tasks = [
  query({ prompt: "实现登录 API", agents: [apiAgent] }),
  query({ prompt: "实现登录 UI", agents: [frontendAgent] }),
  query({ prompt: "编写登录测试", agents: [testAgent] })
];

const results = await Promise.all(tasks.map(async (task) => {
  const messages = [];
  for await (const msg of task) messages.push(msg);
  return messages;
}));
```

### 社区编排工具

| 工具 | 说明 |
|------|------|
| [wshobson/agents](https://github.com/wshobson/agents) | 99 个专家代理 + 15 个编排器 |
| [claude-flow](https://github.com/ruvnet/claude-flow) | 企业级蜂巢智能编排 |
| [awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | 100+ 专业子代理 |

### 子代理分类

| 类别 | 代理示例 | 工具配置 |
|------|----------|----------|
| 核心开发 | API、前端、后端 | Read, Write, Edit, Bash |
| 语言专家 | TypeScript、Python、Rust | Read, Write, Edit |
| 基础设施 | DevOps、K8s、云平台 | Read, Bash, Glob |
| 质量安全 | 测试、审查、渗透测试 | Read, Grep, Glob |
| 只读角色 | 审计、合规检查 | Read, Grep, Glob |
| 研究角色 | 市场分析、竞品研究 | Read, WebFetch, WebSearch |

---

## AI 配对编程模式

### 规划优先方法

```typescript
// 1. 先生成详细规划
const specMessages = [];
for await (const msg of query({
  prompt: `
    分析这个功能需求，生成详细规划：
    - 需求分析
    - 架构决策
    - 数据模型
    - 测试策略
    不要编写代码，只提供规划。
  `,
  agents: [planningAgent]
})) {
  specMessages.push(msg);
}

// 2. 分块实现
for (const task of extractTasks(specMessages)) {
  for await (const msg of query({
    prompt: `实现: ${task}`,
    agents: [implementationAgent]
  })) {
    // 小步迭代
  }
}
```

### 多模型审查

```typescript
// 模型 A 编写代码
const code = await generateCode(queryA);

// 模型 B 审查
for await (const review of query({
  prompt: `审查这段代码，找出潜在问题：\n${code}`,
  agents: [reviewerAgent],
  model: "claude-opus-4-5-20251101"  // 使用不同模型
})) {
  // 交叉审查
}
```

### 测试驱动循环

```typescript
async function tddLoop(requirement: string) {
  // 1. 生成测试
  const tests = await generateTests(requirement);

  // 2. 确认测试失败
  const testResult = await runTests();
  if (testResult.passed) throw new Error("测试应该失败");

  // 3. 实现功能
  await implementFeature(requirement);

  // 4. 确认测试通过
  const finalResult = await runTests();
  if (!finalResult.passed) {
    return tddLoop(requirement);  // 递归修复
  }

  return finalResult;
}
```

---

## 资源链接

### 官方文档

- [Agent SDK Overview](https://platform.claude.com/docs/en/agent-sdk/overview)
- [TypeScript SDK Reference](https://platform.claude.com/docs/en/agent-sdk/typescript)
- [Python SDK Reference](https://github.com/anthropics/claude-agent-sdk-python)
- [Quickstart Guide](https://platform.claude.com/docs/en/agent-sdk/quickstart)
- [Migration Guide](https://docs.claude.com/en/docs/claude-code/sdk/migration-guide)

### GitHub 仓库

- [claude-agent-sdk-typescript](https://github.com/anthropics/claude-agent-sdk-typescript)
- [claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python)

### 教程与指南

- [Complete Guide to Building Agents](https://nader.substack.com/p/the-complete-guide-to-building-agents)
- [Claude Agent SDK Tutorial (DataCamp)](https://www.datacamp.com/tutorial/how-to-use-claude-agent-sdk)
- [Building Agents - Anthropic Engineering](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk)

### 多代理编排

- [wshobson/agents](https://github.com/wshobson/agents) — 99 专家代理 + 15 编排器
- [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) — 100+ 专业子代理
- [ruvnet/claude-flow](https://github.com/ruvnet/claude-flow) — 企业级 AI 编排平台

### 相关探索

- [[Claude Code 完全使用手册]] — 完整手册
- [[Claude Code Skills 深入探索]] — Skills 系统
- [[Claude Code Plugins 深入探索]] — Plugins 系统
- [[Claude Code 高级功能指南]] — 高级功能
- [[Claude Code 工作流最佳实践]] — 工作流指南

---

*最后更新：2026-01-13*
