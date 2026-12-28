---
title: "ApiHelper"
description: "@churchapps/apihelper 包的参考文档。Packages 工作区中的 ChurchApps Express API 都使用该包，内容涵盖本地构建、通过 Yarn portal 测试以及 changeset 发布。"
---

# ApiHelper

<div class="article-intro">

`@churchapps/apihelper` 包为 ChurchApps Express.js API 提供服务端工具。它包含基础控制器类、JWT 认证、数据库工具和 AWS 集成。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 安装 **Node.js** 和 **Git** ——请参阅 [前提条件](../setup/prerequisites.md)
- 熟悉 [Packages 工作区](./index.md) 的设置和发布流程
- 此包依赖于 [`@churchapps/helpers`](./helpers.md)（作为对等依赖）并重新导出它

</div>

## 包含内容

- **CustomBaseController** ——API 控制器的基类，构建在 `inversify-express-utils` 之上
- **认证** ——通过 `CustomAuthProvider`、`AuthenticatedUser` 和 `Principal` 的 JWT 认证
- **数据库工具** —— `DB.query` / `DB.queryOne` 以及用于 MySQL 连接管理的 `Pool` 类，另有用于模式设置的 `MySqlHelper` 和 `DBCreator`。Api 将数据存储在 SQLite 中，不使用这些工具。自 2.0.0 起，`mysql2` 为可选的对等依赖：使用 `Pool`、`DB` 或 `DBCreator` 的应用必须在自身依赖中添加 `mysql2`，否则 `Pool.initPool()` 会抛出一条说明此事的错误
- **AWS 集成** —— 用于 S3 文件存储和 SSM Parameter Store 读取的 `AwsHelper`
- **电子邮件** —— `EmailHelper` 支持 SES 和 SMTP 传输
- **配置加载** —— `EnvironmentBase` 从环境变量或 Parameter Store 读取连接字符串和机密
- **日志** —— `LoggingHelper` 会将每条消息以一行 JSON 写入标准输出。在 Lambda 上，这些日志行进入该函数自己的 CloudWatch 日志组；2.0.0 之前，它们进入单独的 `<appName>_<appEnv>` 日志组
- **杂项** —— `EncryptionHelper`、`FileStorageHelper`、`BasePermissions`、`SlugHelper`

## 本地开发设置

此包位于 [Packages](https://github.com/ChurchApps/Packages) 工作区中，与其他共享库一起：

1. 克隆工作区：

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. 在工作区根目录安装依赖：

   ```bash
   cd Packages && yarn install
   ```

3. 构建（将 TypeScript 编译到 `dist/`）：

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   或在根目录运行 `yarn build` 以按依赖顺序构建工作区中的每个包。

要在使用该包的 API 内测试更改，请使用临时 Yarn 链接——参阅 [针对消费应用的本地开发](./index.md#local-development-against-a-consuming-app)。

## 发布

发布通过 changesets 进行：在工作区根目录为每个更改运行 `yarn changeset`，准备发布时运行 `yarn publish-all`。有关完整流程，请参阅 [共享库概览](./index.md#releasing-with-changesets)。

:::info
核心 Api 和 AskApi 依赖此包（AskApi 仍使用较旧的 0.x 版本）。LessonsApi 已不再使用此包，而是在 `src/shared/` 和 `src/http/` 中保留其自身的小型辅助函数。进行更改时，请在发布前对核心 Api 进行本地测试。
:::

## 相关文章

- **[Helpers](./helpers.md)** ——此包依赖的基础工具包
- **[模块结构](../api/module-structure.md)** ——控制器和认证中间件在 API 模块中的使用方式
- **[本地 API 设置](../api/local-setup.md)** ——为本地开发设置 API
