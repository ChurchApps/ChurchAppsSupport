---
title: "环境变量"
description: "为 ChurchApps 项目设置 .env 文件，选择共享演示 API 或本地 API，并填写 B1 Admin、B1.church、B1 Checkin 等项目的变量。"
---

# 环境变量

<div class="article-intro">

每个 ChurchApps 项目都使用 `.env` 文件进行本地配置。每个项目都附带一个示例文件，您需要复制并根据需要进行修改。本页介绍 API、Web 应用和移动应用的环境变量，以及如何在演示 API 和本地 API 之间进行选择。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 安装您所用项目的[前置条件](./prerequisites.md)
- 克隆您要参与的项目代码库
- 查看[项目概览](./project-overview.md)，了解您的项目需要哪些 API 模块

</div>

## 通用模式

1. 在项目根目录中查找 `dotenv.sample.txt` 或 `.env.sample`。
2. 将其复制为 `.env`。
3. 根据需要编辑其中的值。

```bash
# Example for a project with .env.sample
cp .env.sample .env

# Example for a project with dotenv.sample.txt
cp dotenv.sample.txt .env
```

:::warning
**切勿将 `.env` 文件提交到版本控制系统。** 它们包含数据库凭据、API 密钥和 JWT 密钥等机密信息。所有 ChurchApps 项目都已在 `.gitignore` 中包含 `.env`，但提交前请务必再次确认。
:::

## 选择 API 目标

最重要的决定是前端 API 调用指向何处。有两个选项：

### 选项一：演示 API（推荐用于前端开发）

使用共享演示环境。无需设置本地 API 或数据库。它运行 `main` 分支的最新代码，其示例数据每晚重新填充。

```bash
# Base URL pattern
https://api.demo.churchapps.org/{module}

# Example module URLs
https://api.demo.churchapps.org/membership
https://api.demo.churchapps.org/attendance
https://api.demo.churchapps.org/content
https://api.demo.churchapps.org/giving
https://api.demo.churchapps.org/messaging
https://api.demo.churchapps.org/doing
```

:::warning
预发布环境（`api.staging.churchapps.org`、`api.staging.lessons.church` 及相关主机）已停用。部分示例 `.env` 文件可能仍包含预发布 URL；请将其替换为本页所示的演示或本地值。目前没有共享的非生产环境 Lessons API——如需使用，请在本地运行 [LessonsApi](https://github.com/ChurchApps/LessonsApi)（监听端口 `8090`）。
:::

### 选项二：本地 API

在您的计算机上运行 Api 项目。它会自行建立 SQLite 数据库，因此无需安装其他任何组件。请参阅 [API 本地设置](../api/local-setup.md)指南。

```bash
# Base URL pattern
http://localhost:8084/{module}

# Example module URLs
http://localhost:8084/membership
http://localhost:8084/attendance
http://localhost:8084/content
http://localhost:8084/giving
http://localhost:8084/messaging
http://localhost:8084/doing
```

---

## API 环境变量

核心 **Api** 项目无需任何设置即可在本地运行。`.env.sample` 列出了可选设置。`yarn dev` 不会读取 `.env` 文件，因此请在启动前，于 shell 中导出所需的变量。以下是关键变量：

### 共享设置

| 变量 | 说明 | 示例 |
|----------|-------------|---------|
| `SERVER_PORT` | 本地开发服务器的 HTTP 端口 | `8084` |
| `CORS_ORIGIN` | 允许的 CORS 来源（本地开发使用 `*`） | `*` |

API 会在首次启动时生成其 JWT 密钥与加密密钥，并与其数据一同保存。上传的文件则存放在磁盘上。

### 数据库储存 {#database-storage}

本地开发不需要任何数据库设置。文件位于 Api 文件夹内的 `.storage/development` 中（参见[数据库](../api/database.md)）。

在您自行托管的服务器上，以下设置决定数据的存放位置：

| 变量 | 说明 | 示例 |
|----------|-------------|---------|
| `API_SQLITE_HOME` | 数据库文件的文件夹 | `/data` |
| `API_KEYS_DIR` | 生成的密钥的文件夹 | `/keys` |

请勿为 `yarn dev` 设置这两项，否则它会拒绝启动。

:::warning
不再支持 MySQL。只要设置了 `DATABASE_URL`、任何 `*_CONNECTION_STRING` 变量，或任何以 `MYSQL_` 开头的变量，API 便无法启动。
:::

### WebSocket 设置

| 变量 | 说明 | 示例 |
|----------|-------------|---------|
| `SOCKET_URL` | 客户端连接的 WebSocket 地址 | `ws://localhost:8084` |

WebSocket 连接与 HTTP 共用同一个端口。网页应用仍会在端口 `8087` 上寻找本地 WebSocket，因此当您针对本地 API 运行它们时，请将其指向 `8084`，否则聊天及其他实时功能将无法连接：

```bash
# B1Admin (with REACT_APP_STAGE=dev)
REACT_APP_MESSAGING_API_SOCKET=ws://localhost:8084

# B1App
NEXT_PUBLIC_MESSAGING_API_SOCKET=ws://localhost:8084
```

---

## Web 应用环境变量

### B1Admin（React + Vite）

示例文件：`.env.sample`

| 变量 | 说明 | 示例（演示） |
|----------|-------------|----------------|
| `REACT_APP_STAGE` | 环境名称 | `demo` |
| `PORT` | 开发服务器端口 | `3101` |
| `REACT_APP_API_BASE` | 所有 ChurchApps API 的单一基础 URL（会自动追加 `/membership`、`/attendance`、`/content`、`/giving`、`/messaging`、`/doing`、`/reporting`） | `https://api.demo.churchapps.org` |
| `REACT_APP_CONTENT_ROOT` | 内容分发地址 | `https://democontent.churchapps.org` |
| `REACT_APP_GOOGLE_ANALYTICS` | Google Analytics ID（可选） | `UA-123456789-1` |

对于本地 API 开发，请将基础 URL 指向您的本地服务：

```bash
REACT_APP_API_BASE=http://localhost:8084
```

### B1App（Next.js）

示例文件：`.env.sample`

| 变量 | 说明 | 示例（演示） |
|----------|-------------|----------------|
| `NEXT_PUBLIC_API_BASE` | 所有 ChurchApps API 的单一基础 URL（会自动追加 `/membership`、`/attendance`、`/content`、`/giving`、`/messaging`、`/doing`、`/reporting`） | `https://api.demo.churchapps.org` |
| `NEXT_PUBLIC_CONTENT_ROOT` | 内容分发地址 | `https://democontent.churchapps.org` |
| `NEXT_PUBLIC_GOOGLE_ANALYTICS` | Google Analytics ID（可选） | `UA-123456789-1` |

:::info
Next.js 要求任何需要在浏览器中可用的环境变量都带有 `NEXT_PUBLIC_` 前缀。仅服务端使用的变量无需此前缀。
:::

### LessonsApp（Next.js）

示例文件：`dotenv.sample.txt`

| 变量 | 说明 | 示例（本地 LessonsApi） |
|----------|-------------|----------------------------|
| `STAGE` | 环境阶段（本地开发时保持未设置或设为 `dev`） | `dev` |
| `NEXT_PUBLIC_LESSONS_API` | Lessons API 地址 | `http://localhost:8090` |
| `NEXT_PUBLIC_CONTENT_ROOT` | 内容分发地址 | `http://localhost:8090/content` |
| `NEXT_PUBLIC_API_BASE` | 用于登录的 ChurchApps API 基础地址（仅在 `STAGE` 未设置或为 `dev` 时生效） | `https://api.demo.churchapps.org` |

---

## 移动应用环境变量

### B1Checkin（React Native / Expo） {#b1checkin-react-native--expo}

示例文件：`dotenv.sample.txt`

| 变量 | 说明 | 示例 |
|----------|-------------|---------|
| `EXPO_PUBLIC_STAGE` | 选择应用连接的 API 集：`dev`（本地 API 位于 `http://127.0.0.1:8084`）、`staging`、`selfhost`，或留空以连接正式环境 | `dev` |
| `EXPO_PUBLIC_API_ROOT` | 仅 `selfhost`：您的 API 基础地址 | `https://church.example.org/api` |
| `EXPO_PUBLIC_CONTENT_ROOT` | 仅 `selfhost`：上传文件的基础地址 | `https://church.example.org/api/content` |
| `EXPO_PUBLIC_APP_ROOT` | 仅 `selfhost`：教会 B1App 网站的地址 | `https://church.example.org` |

B1Checkin 仅使用会员（Membership）和考勤（Attendance）API 模块以及内容分发地址；各环境对应的地址在 `src/helpers/EnvironmentHelper.ts` 中设置。在平板电脑上输入的服务器地址（`src/helpers/ServerHelper.ts`）会覆盖该环境的设置。

:::info
Expo 只会将以 `EXPO_PUBLIC_` 为前缀的变量注入应用包中。修改 `.env` 后，请使用 `yarn start --clear` 重启开发服务器。
:::

---

## 快速参考：示例文件位置

| 项目 | 示例文件 |
|---------|-------------|
| Api | `.env.sample` |
| B1Admin | `.env.sample` |
| B1App | `.env.sample` |
| B1Checkin | `dotenv.sample.txt` |
| LessonsApp | `dotenv.sample.txt` |
| AskApi | `dotenv.sample.txt` |
