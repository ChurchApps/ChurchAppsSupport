---
title: "API"
description: "介绍 ChurchApps API 的模块化单体设计、六个数据模块、技术栈、端口和 Lambda 函数，并提供设置、数据库、认证和端点文档的链接，供开发者参考。"
---

# API

<div class="article-intro">

ChurchApps API 是一个**模块化单体**——单一代码库为六个数据模块提供服务，每个模块都有自己的数据表。这种架构既具备微服务的组织优势（边界清晰、数据所有权各自独立），又保持了单一部署的运维简便性。

</div>

## 模块

| 模块 | 用途 |
|--------|---------|
| **Membership** | 人员、小组、家庭、权限 |
| **Attendance** | 礼拜、场次、签到记录 |
| **Content** | 页面、区块、元素、直播 |
| **Giving** | 奉献、基金、支付处理 |
| **Messaging** | 对话、通知、电子邮件 |
| **Doing** | 任务、计划、分配 |

## 技术栈

- **运行时：**Node.js 24.x，使用 TypeScript（ES 模块）
- **框架：**Express
- **依赖注入：**Inversify（基于装饰器的路由）
- **数据库：** SQLite -- 每间教会一个文件，另加一个共享目录数据库（参见[数据库](./database.md)）
- **认证：**通过 `CustomAuthProvider` 实现基于 JWT 的认证
- **部署：**通过 CloudFormation 模板（`deploy/template.json`）部署到 AWS Lambda

## 端口

| 协议 | 端口 | 说明 |
|----------|------|-------------|
| HTTP | `8084` | 主 REST API |
| WebSocket | `8084` | 实时套接字连接，与 HTTP 使用相同端口 |

## Lambda 函数

部署到 AWS 时，API 以九个 Lambda 函数的形式运行：

- **`web`** -- 处理所有 HTTP 请求
- **`mcpAuthorizer`** -- 检查 `/mcp` 请求中的令牌
- **`socket`** -- 管理 WebSocket 连接
- **`timer15Min`** -- 每 30 分钟运行一次，用于发送电子邮件通知（名称是历史遗留的）
- **`timerMidnight`** -- 每天运行一次，用于发送摘要邮件和维护任务
- **`timerScheduledTasks`** -- 每天运行一次，用于处理到期的自动化任务和逾期的工作流
- **`timerWebhooks`** -- 每分钟运行一次，用于投递排队中的出站 Webhook
- **`migrate`** -- 确认 SQLite 目录已设置
- **`sesFeedback`** -- 处理电子邮件退回与投诉通知

## 共享库

API 依赖两个 ChurchApps 共享包：

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- 基础工具（DateHelper、ApiHelper 等）
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Express 服务器工具，包括认证、数据库辅助功能和 AWS 集成

:::info
API 使用 ES 模块（`package.json` 中的 `"type": "module"`）。请确保您的导入使用 ES 模块语法。
:::

## 本节内容

- **[本地设置](./local-setup.md)** -- 克隆、配置并在本地运行 API
- **[数据库](./database.md)** -- 共享目录、每间教会一个文件、架构变更，以及数据访问模式
- **[模块结构](./module-structure.md)** -- 控制器、仓储、模型和认证
- **[API 密钥](./api-keys.md)** -- 用于脚本和连接器的个人访问令牌
- **[已连接应用（OAuth）](./connected-apps.md)** -- 第三方应用的多租户 OAuth 流程
- **[Webhook](./webhooks.md)** -- 将事件通知推送到外部系统
- **[MCP 服务器](./mcp.md)** -- 将 API 暴露给 AI 助手的模型上下文协议端点
- **[自定义人员字段](./custom-fields.md)** -- 字段定义、每个人的字段值，以及按字段筛选人员和列表
- **[端点参考](./endpoints/index.md)** -- 所有模块的完整 REST API 文档
