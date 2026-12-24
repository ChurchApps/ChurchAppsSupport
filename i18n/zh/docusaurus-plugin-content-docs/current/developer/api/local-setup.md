---
title: "本地 API 设置"
description: "了解如何在本地设置 ChurchApps API：克隆仓库、安装依赖项、以内置 SQLite 存储启动支持热重载的开发服务器，并载入范例数据。"
---

# 本地 API 设置

<div class="article-intro">

本指南将引导您完成 ChurchApps API 的本地开发环境设置。您将克隆仓库、安装其依赖项，并以热重载模式启动开发服务器。API 会自行建立 SQLite 数据库，因此无需安装数据库服务器。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 安装 **Node.js 24+** 与 **Git** -- 参见[前置条件](../setup/prerequisites.md)
- 查阅 [环境变量](../setup/environment-variables.md) 参考文档，了解 API 的配置方法

</div>

## 逐步设置

### 1. 克隆仓库

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. 安装依赖

本项目使用 Yarn（防护机制会阻止 `npm install`）：

```bash
cd Api
corepack enable
yarn install
```

### 3. 启动开发服务器 {#3-start-the-dev-server}

```bash
yarn dev
```

API 将以热重载模式启动，地址为 [http://localhost:8084](http://localhost:8084)。首次运行时，它会在 `.storage/development` 下建立空的 SQLite 文件及其自身的密钥。无需 `.env` 文件或 AWS 凭证。

### 4. 载入范例数据（可选） {#4-load-sample-data-optional}

停止开发服务器，然后执行：

```bash
yarn reset-demo
yarn dev
```

此操作会建立三个范例教会。以 `demo@b1.church` 登录，密码为 `password`。您先前的本地数据会保留在新数据旁一个带有时间戳的文件夹中。

:::warning
这些帐户仅供本地使用。切勿将开发服务器暴露于互联网。
:::

### 5. 添加可选设置 {#5-add-optional-settings}

`yarn dev` 不会读取 `.env` 文件。若要试用需要密钥的功能（例如 `YOUTUBE_API_KEY`），请在启动服务器之前，于 shell 中导出该变量。`.env.sample` 列出了可用的设置。若残留旧版设置中的数据库设置，例如 `MEMBERSHIP_CONNECTION_STRING`、`DATABASE_URL`，或任何以 `MYSQL_` 开头的变量，会导致 API 无法启动，因此请将其从 shell 中移除。

## 常用命令

| 命令 | 说明 |
|---------|-------------|
| `yarn dev` | 以热重载模式启动开发服务器（tsx watch） |
| `yarn initdb` | 在不启动服务器的情况下建立或升级本地数据库文件 |
| `yarn populateDemo` | 将范例数据加入空的开发目录 |
| `yarn reset-demo` | 将当前数据保留一旁，并以范例数据重新开始 |
| `yarn build` | 清理、编译 TypeScript 并复制资源 |
| `yarn test` | 使用内置的 Node 测试运行器（`node:test`）运行测试 |
| `yarn test:sqlite` | 针对临时服务器与范例数据检查 API 路由 |
| `yarn test:watch` | 以监视模式运行测试 |
| `yarn test:coverage` | 运行测试并生成覆盖率报告 |
| `yarn lint` | 运行 ESLint 并自动修复（ESLint 是唯一的格式化工具） |

在执行会开启相同数据的指令之前，请先停止开发服务器。同一时间只有一个进程可以使用它。

## 获取命令行工具的令牌 {#cli-token}

若要从脚本或终端调用托管的 API，Api 仓库提供了一个独立的辅助工具，它会通过浏览器让您登录，并输出访问令牌。该工具需要 Node 20 或更高版本，且无需安装任何软件包。

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

请指定工具所需的 [范围](./api-keys.md#scopes)，或传入 `--full-access`，以获得您在该教会中可执行的全部权限。添加 `--no-browser` 可输出登录链接，而不是直接打开。令牌属于机密信息，请勿将其写入日志或文件。对于无人值守运行的场景，请改用 [API 密钥](./api-keys.md)。

## 部署

staging 环境已停用。API 会在每次推送到 `main` 分支时部署到演示环境，并通过手动触发的 **Deploy Prod** 工作流部署到正式环境。当版本变更涉及架构时，两者都会先更新数据库工作节点。详情请参阅 [API 部署](../deployment/apis.md)。

## 本地库开发

如果你需要在 API 旁边开发共享库（`@churchapps/helpers` 或 `@churchapps/apihelper`），请在 [Packages](https://github.com/ChurchApps/Packages) 工作区中构建它，并在 API 中添加一个临时的 Yarn portal：

```bash
# 在 Packages 工作区中
yarn build

# 在 API 目录中
yarn link ../Packages/helpers
# ... 测试 ...
yarn unlink ../Packages/helpers && yarn install
```

这样你无需发布到 npm，即可在 API 中测试库的更改。详情请参阅[共享库](../shared-libraries/index.md#local-development-against-a-consuming-app)——并且切勿将 link 写入 `package.json` 的 portal 解析结果提交到仓库。

## 相关文章

- **[数据库](./database.md)** -- 共享目录、教会文件及架构变更
- **[模块结构](./module-structure.md)**——了解控制器、仓储和模型的组织方式
- **[共享库](../shared-libraries/index.md)**——使用 `@churchapps/helpers` 和 `@churchapps/apihelper`
