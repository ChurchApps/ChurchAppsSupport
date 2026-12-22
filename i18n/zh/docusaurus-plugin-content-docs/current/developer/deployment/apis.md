---
title: "API 部署"
description: "通过 CloudFormation 将 ChurchApps API 部署到 AWS Lambda，涵盖演示与正式环境的工作流、变更集预览、回滚、数据库架构升级，以及 SSM 配置。"
---

# API 部署

<div class="article-intro">

ChurchApps 的 API 由 Api 代码库中的 CloudFormation 模板与部署脚本，部署为 AWS Lambda 函数（`deploy/template.json` 与 `deploy/deploy.mjs`）。本页涵盖部署工作流、预览与回滚、基础架构变更，以及演示与正式环境的配置。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 设置本地 API——请参阅[本地 API 设置](../api/local-setup.md)
- 您必须有权限在 Api 代码库中运行 **Deploy Demo**、**Deploy Prod** 和 **Rollback Prod** 工作流。部署凭据存放在代码库的 GitHub Actions 密钥中

</div>

## 部署的运行方式

Api 仅通过 GitHub Actions 部署：**Deploy Demo** 会在每次推送到 `main` 时运行，**Deploy Prod** 则需手动启动（workflow dispatch）。目前没有预发布环境，而且您也不再需要在本机运行 `deploy-demo` 或 `deploy-prod` 脚本。

每个工作流会执行以下步骤：

1. 检查该版本是否变更数据库架构或存储代码；若有变更，则先更新 SQLite 工作节点（参见[数据库架构升级](#database-migrations)）。
2. 构建代码（`yarn build`）以及运行时依赖的 Lambda 层（`yarn build-layer`）。
3. 执行 `node deploy/deploy.mjs deploy --stage <demo|Prod>`。这会通过变更集，根据 `deploy/template.json` 更新 CloudFormation 堆栈 `api-<Stage>`。Serverless Framework 与 `serverless.yml` 已不再使用。
4. 检查每个函数是否都在运行，并且 API 报告为健康状态。

变更集会在执行前打印并检查。除 Lambda 代码与配置更新（以及通常的 Lambda 版本、层版本和 API Gateway 部署轮换）之外的任何变更，都会在任何内容改变之前停止作业。更新后，脚本会将每个函数的线上配置与模板进行比对。

- **预览**——手动运行工作流并勾选 `plan`，可从任何分支执行。它会建立、打印并删除变更集，并显示线上函数与构建结果的差异。不会有任何变更。
- **回滚**——每次部署都会记录 `recorded release <id>`，每个环境保留最近 10 个发布版本。对于正式环境，请运行 **Rollback Prod**（`releases_back`，默认为 1，或指定准确的 `release_id`；勾选 `plan` 可预览）。对于演示环境，请在 **Deploy Demo** 中设置 `rollback_release`。回滚会重新部署该发布版本的模板、代码与层。
- **不连接 AWS 打包**——`yarn deploy-package` 会构建并写出 zip 文件、模板，以及 `.deploy/resolved-template.json`（所有环境值都已填入，SSM 值显示为 `<ssm:/path>`），且不会连接 AWS。

## 变更基础架构

若要新增函数、定时器、REST 路由或 SSM 设置，请直接编辑 `deploy/template.json`，并复制现有的区块。Api 的 `README.md` 列出了每种变更所需的资源。

由于变更集闸门会阻止任何新增内容，请在您的分支上勾选 `plan` 运行该环境的工作流来测试变更。计划会列出新资源。合并后，部署时请将 `allow_changes` 设为恰好这些项目（以逗号分隔），格式为 `[Add|Modify|Remove:]<ResourceType>:<LogicalId>`（例如 `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`）。只有列出的变更会通过，而与任何变更都不相符的项目会导致运行失败。演示环境会在合并时部署，因此此类变更的第一次演示部署会在闸门处停止，且不会改变任何内容：请从 `main` 手动重新运行 **Deploy Demo**，并带上 `allow_changes`，然后以相同方式运行 **Deploy Prod**。

## 数据库架构升级 {#database-migrations}

正式环境与示范环境的数据存储在私有工作服务器上的 SQLite 文件中（参见[数据库](../api/database.md)）。工作节点会自行升级文件，因此部署时无需单独执行迁移步骤：

- 部署工作流会将存储代码与最后一个已验证的版本进行比较。若有变更，工作流会先更新并检查工作节点，然后再部署 API。其他版本则不会影响工作节点。
- **Deploy Prod** 只有在同一个提交已成功部署到示范环境后，才会发布存储变更。
- 在 API 为某教会提供服务之前，该教会的文件会先完成任何所需的升级。

**Rollback Prod** 只会还原 Lambda 代码。已升级的文件会保持升级状态，因此请进行先前 API 版本仍能正常运作的架构变更。使用勾选了 `plan` 的方式执行工作流，绝不会触及存储。

有关备份、检查与恢复等托管操作，请参见 Api 仓库中的[托管 SQLite 操作](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md)。

## 会建立哪些资源

每次 API 部署都会建立或更新以下 AWS Lambda 函数：

| 函数 | 用途 |
|----------|---------|
| `web` | 通过 API Gateway 处理 HTTP 请求 |
| `mcpAuthorizer` | `/mcp` 请求的令牌预检 |
| `socket` | WebSocket 连接处理 |
| `timer15Min` | 个别电子邮件通知，每 30 分钟一次（名称为历史遗留）|
| `timerMidnight` | 每日摘要电子邮件 |
| `timerScheduledTasks` | 每日排程任务 |
| `timerWebhooks` | Webhook 传送与排程推送，每分钟一次 |
| `migrate` | 确认 SQLite 目录已设置。它不再变更架构 |
| `sesFeedback` | 来自 SNS 的 SES 退信与投诉通知 |

## 环境配置

在已部署的环境中，配置来自 **AWS SSM Parameter Store**，而非 `.env` 文件。部署脚本会读取 `deploy/template.json` 中 `Metadata.SsmParameters` 列出的 SSM 值（路径如 `/demo/...` 与 `/prod/...`），并透过 NoEcho 堆栈参数将其以环境变量形式传给函数，因此这些值永远不会被打印出来。由于这些值是在部署时读取的，因此在您变更某个值后，请重新部署（或回滚，回滚会重新读取这些值）。

:::warning
切勿将正式环境的凭据提交到代码库。所有敏感配置都应存放在 AWS SSM Parameter Store 中，并在运行时存取。
:::

:::tip
每次合并到 `main` 都会先部署到演示环境。在运行 Deploy Prod 之前，请先在演示环境中检查您的变更（例如在 [demo.b1.church](https://demo.b1.church)）。
:::

## 相关文章

- **[本地 API 设置](../api/local-setup.md)**——为开发设置 API
- **[模块结构](../api/module-structure.md)**——了解 Lambda 函数的架构
- **[Web 应用程序部署](./web-apps.md)**——部署前端应用程序
