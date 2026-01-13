---
title: Claude Code 企业部署与安全
date: 2026-01-13
tags:
  - claude-code
  - enterprise
  - security
  - aws-bedrock
  - vertex-ai
  - deployment
aliases:
  - Enterprise Guide
  - Security Guide
parent: "[[Claude Code 完全使用手册]]"
---

# Claude Code 企业部署与安全

> [!info] 主题
> Claude Code 的深入探索和高阶使用 - 企业部署、安全配置和合规要求

## 目录

- [[#部署选项]]
- [[#AWS Bedrock 集成]]
- [[#Google Vertex AI 集成]]
- [[#企业身份认证]]
- [[#安全最佳实践]]
- [[#合规框架]]
- [[#监控与审计]]
- [[#团队管理]]
- [[#资源链接]]

---

## 部署选项

### 部署方案对比

| 方案 | 安全等级 | 复杂度 | 适用场景 |
|------|----------|--------|----------|
| Anthropic Cloud 直连 | 中 | 低 | 小团队、非敏感代码 |
| AWS Bedrock 公共 | 高 | 中 | 大多数企业（推荐） |
| AWS Bedrock VPC | 非常高 | 高 | 受监管行业 |
| Vertex AI | 高 | 中 | GCP 生态系统 |

### 核心安全权衡

Claude Code 以用户级权限运行，可以：
- 读取用户可访问的任何文件
- 执行 bash 命令
- 同时修改多个文件
- 通过 MCP 与外部工具集成

> [!warning] 安全意识
> 这些能力创造了显著的安全风险，企业部署必须实施适当的控制措施。

---

## AWS Bedrock 集成

### 配置方式

#### 环境变量配置

```bash
# 使用 AWS Bedrock
export CLAUDE_CODE_USE_BEDROCK=1

# 指定区域
export AWS_REGION=us-east-1

# 可选：自定义端点
export ANTHROPIC_BEDROCK_BASE_URL=https://your-gateway.example.com
```

#### 认证流程

```bash
# 使用 AWS SSO 登录
aws sso login

# 验证配置
aws sts get-caller-identity
```

### 企业认证方案

#### OIDC 联合身份

推荐用于生产环境：

1. **配置身份提供商**
   - Microsoft Entra ID
   - Okta
   - Auth0
   - AWS Cognito

2. **设置 IAM 角色**
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {
           "Federated": "arn:aws:iam::ACCOUNT:oidc-provider/your-idp"
         },
         "Action": "sts:AssumeRoleWithWebIdentity",
         "Condition": {
           "StringEquals": {
             "your-idp:aud": "your-client-id"
           }
         }
       }
     ]
   }
   ```

3. **配置 Claude Code**
   ```bash
   export AWS_ROLE_ARN=arn:aws:iam::ACCOUNT:role/ClaudeCodeRole
   export AWS_WEB_IDENTITY_TOKEN_FILE=/path/to/token
   ```

### IAM 权限策略

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-*"
      ]
    }
  ]
}
```

### VPC 部署

```
┌─────────────────────────────────────────────────────┐
│ VPC                                                  │
│  ┌─────────────┐     ┌─────────────┐               │
│  │ 开发者机器   │────→│ VPC Endpoint │────→ Bedrock │
│  └─────────────┘     └─────────────┘               │
│                                                      │
│  ✓ 流量不经过公共互联网                              │
│  ✓ 私有子网隔离                                      │
│  ✓ 安全组控制                                        │
└─────────────────────────────────────────────────────┘
```

### 成本优化：提示缓存

AWS Bedrock 支持提示缓存，可显著降低成本：

```bash
# 启用缓存
export ANTHROPIC_BEDROCK_PROMPT_CACHING=1
```

---

## Google Vertex AI 集成

### 配置方式

```bash
# 使用 Vertex AI
export CLAUDE_CODE_USE_VERTEX=1

# 指定项目和区域
export GOOGLE_CLOUD_PROJECT=your-project-id
export GOOGLE_CLOUD_REGION=us-central1

# 可选：自定义端点
export ANTHROPIC_VERTEX_BASE_URL=https://your-gateway.example.com
```

### 认证

```bash
# 使用 gcloud 认证
gcloud auth application-default login

# 或使用服务账号
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
```

### 区域端点

Vertex AI 支持全局和区域端点：

| 区域 | 端点 |
|------|------|
| 全局 | `us-central1-aiplatform.googleapis.com` |
| 欧洲 | `europe-west1-aiplatform.googleapis.com` |
| 亚洲 | `asia-northeast1-aiplatform.googleapis.com` |

---

## 企业身份认证

### SAML 2.0 / OIDC SSO

```json
// managed-settings.json
{
  "authentication": {
    "provider": "oidc",
    "issuer": "https://your-idp.example.com",
    "clientId": "your-client-id",
    "scopes": ["openid", "profile", "email"]
  }
}
```

### 角色管理

| 角色 | 权限 |
|------|------|
| Primary Owner | 完全控制、计费管理 |
| Admin | 配置管理、成员管理 |
| Member | 使用 Claude Code |

### 集中式配置

使用 `managed-settings.json` 实施组织级策略（开发者无法覆盖）：

```json
{
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_REGION": "us-east-1"
  },
  "permissions": {
    "deny": [
      "Bash(curl:*)",
      "Bash(wget:*)",
      "Read(~/.ssh/*)",
      "Read(~/.aws/*)"
    ]
  }
}
```

---

## 安全最佳实践

### 文件访问控制

```json
// settings.json
{
  "deny": [
    "Read(.env)",
    "Read(.env.*)",
    "Read(*.pem)",
    "Read(*.key)",
    "Read(~/.ssh/*)",
    "Read(~/.aws/credentials)",
    "Read(~/.config/gcloud/*)"
  ]
}
```

### 命令限制

```json
{
  "deny": [
    "Bash(curl:*)",
    "Bash(wget:*)",
    "Bash(nc:*)",
    "Bash(ssh:*)",
    "Bash(scp:*)",
    "Bash(rm -rf:*)",
    "Bash(sudo:*)"
  ]
}
```

### 沙盒模式

```bash
# 启用沙盒模式
/sandbox

# 效果：84% 减少权限提示，同时保持安全
```

### 网络隔离

通过 VPC 部署防止数据外泄：

```json
{
  "networkPolicy": {
    "allowedDestinations": [
      "*.amazonaws.com",
      "*.googleapis.com"
    ],
    "blockPublicInternet": true
  }
}
```

### 钩子安全检查

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "security-validator.sh"
      }
    ]
  }
}
```

---

## 合规框架

### SOC 2 Type II

- Anthropic 维护 SOC 2 Type II 认证
- 报告可在 NDA 下获取
- 涵盖安全性、可用性、处理完整性

### HIPAA

对于 PHI 数据处理：

1. **必需**：零数据保留 (ZDR) 附加协议
2. **必需**：强制人工审查
3. **推荐**：专用 VPC 隔离
4. **推荐**：审计日志保留 6 年+

```json
{
  "compliance": {
    "hipaa": true,
    "zdr": true,
    "humanReview": true
  }
}
```

### GDPR

- 数据驻留控制（选择欧洲区域）
- 文档化的删除工作流
- 数据处理协议 (DPA)

### FedRAMP High / DoD IL4-5

Claude 模型已获准用于：
- FedRAMP High 工作负载
- DoD 影响级别 4 和 5 工作负载
- 通过 AWS GovCloud (US) 区域的 Amazon Bedrock

---

## 监控与审计

### CloudTrail 集成

所有 Bedrock 请求自动记录到 AWS CloudTrail：

```json
{
  "eventSource": "bedrock.amazonaws.com",
  "eventName": "InvokeModel",
  "userIdentity": {...},
  "requestParameters": {...}
}
```

### 审计日志保留

| 时间范围 | 建议 |
|----------|------|
| 90 天+ | 最低要求 |
| 1 年 | 标准合规 |
| 6 年+ | HIPAA/金融监管 |

### 监控节奏

| 频率 | 活动 |
|------|------|
| 每日 | 安全警报审查 |
| 每周 | 使用模式分析 |
| 每月 | 配置漂移审计 |
| 每季 | 全面安全审查 |

### 异常检测

监控以下模式：

- 异常的 token 消耗
- 非工作时间的活动
- 对敏感文件的访问尝试
- 可疑的命令执行

---

## 团队管理

### 集中使用追踪

```bash
# 配置 LLM 网关
export ANTHROPIC_BASE_URL=https://llm-gateway.internal
```

### 预算和限流

```json
{
  "limits": {
    "dailyBudget": 100,
    "monthlyBudget": 2000,
    "maxTokensPerRequest": 100000,
    "maxRequestsPerHour": 100
  }
}
```

### 团队配置文件

```
企业配置目录结构：
.claude/
├── managed-settings.json  # IT 管理的配置
├── settings.json         # 项目级配置
└── commands/
    └── enterprise/
        ├── security-scan.md
        └── compliance-check.md
```

---

## 快速部署清单

### AWS Bedrock 企业部署

- [ ] 配置 AWS IAM 角色和策略
- [ ] 设置 OIDC 身份联合
- [ ] 创建 VPC 端点（如需要）
- [ ] 部署 managed-settings.json
- [ ] 配置 CloudTrail 日志
- [ ] 设置预算警报
- [ ] 培训开发团队

### 安全加固

- [ ] 阻止敏感文件访问
- [ ] 限制危险命令
- [ ] 启用沙盒模式
- [ ] 配置安全钩子
- [ ] 设置审计日志
- [ ] 定义告警规则

---

## 资源链接

### 官方文档

- [Enterprise Deployment - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/third-party-integrations)
- [AWS Bedrock Guidance](https://aws.amazon.com/solutions/guidance/claude-code-with-amazon-bedrock/)
- [Claude in Amazon Bedrock FedRAMP](https://www.anthropic.com/news/claude-in-amazon-bedrock-fedramp-high)

### AWS 资源

- [Claude Code with Bedrock - AWS Blog](https://aws.amazon.com/blogs/machine-learning/claude-code-deployment-patterns-and-best-practices-with-amazon-bedrock/)
- [Bedrock Prompt Caching](https://aws.amazon.com/blogs/machine-learning/supercharge-your-development-with-claude-code-and-amazon-bedrock-prompt-caching/)
- [GitHub Guidance Repository](https://github.com/aws-solutions-library-samples/guidance-for-claude-code-with-amazon-bedrock)

### 安全指南

- [Claude Code Security Best Practices](https://www.mintmcp.com/blog/claude-code-security)

### 相关探索

- [[Claude Code 完全使用手册]] — 完整手册
- [[Claude Code 高级功能指南]] — 高级功能
- [[Claude Code 工作流最佳实践]] — 工作流指南

---

*最后更新：2026-01-13*
