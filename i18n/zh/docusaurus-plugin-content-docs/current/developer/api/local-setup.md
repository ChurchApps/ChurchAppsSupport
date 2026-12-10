---
title: "本地 API 设置"
description: "在本地设置 ChurchApps API：克隆仓库，配置六个 MySQL 模块数据库，初始化架构，并启动支持热重载的开发服务器。"
---

# 本地 API 设置

<div class="article-intro">

本指南将引导你完成 ChurchApps API 的本地开发环境设置。你将克隆仓库、配置数据库连接、初始化架构，并以热重载模式启动开发服务器。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 安装 **Node.js 24+**、**Git** 和 **MySQL 8.0+**——参见[前置条件](../setup/prerequisites.md)
- 创建一个具有创建数据库权限的 MySQL 用户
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
yarn install
```

### 3. 配置环境变量

```bash
cp .env.sample .env
```

打开 `.env`，配置你的 MySQL 连接字符串。每个模块都需要使用以下格式配置各自的数据库连接：

```
mysql://root:password@localhost:3306/dbname
```

你需要为全部六个模块数据库（membership、attendance、content、giving、messaging、doing）提供连接字符串。

### 4. 初始化数据库

```bash
npm run initdb
```

该命令会自动创建全部六个数据库及其数据表。

:::tip
你可以使用 `npm run initdb -- --module=membership` 初始化单个模块的数据库（或将 `membership` 替换为 `attendance`、`content`、`giving`、`messaging`、`doing`）。
:::

### 5. 启动开发服务器

```bash
npm run dev
```

API 将以热重载模式启动，地址为 [http://localhost:8084](http://localhost:8084)。

## 常用命令

| 命令 | 说明 |
|---------|-------------|
| `npm run dev` | 以热重载模式启动开发服务器（tsx watch） |
| `npm run build` | 清理、编译 TypeScript 并复制资源文件 |
| `npm run test` | 使用内置的 Node 测试运行器（`node:test`）运行测试 |
| `npm run test:watch` | 以监视模式运行测试 |
| `npm run test:coverage` | 运行测试并生成覆盖率报告 |
| `npm run lint` | 运行 ESLint 并自动修复（ESLint 是唯一的格式化工具） |

## 部署

staging 环境已经停用。API 会在每次推送到 `main` 分支时部署到演示环境，并通过手动触发的 **Deploy Prod** 工作流部署到生产环境；该工作流还会应用待执行的数据库迁移。详情请参阅 [API 部署](../deployment/apis.md)。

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

- **[数据库](./database.md)**——了解每个模块一个数据库的架构
- **[模块结构](./module-structure.md)**——了解控制器、仓储和模型的组织方式
- **[共享库](../shared-libraries/index.md)**——使用 `@churchapps/helpers` 和 `@churchapps/apihelper`
