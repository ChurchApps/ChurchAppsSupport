---
title: "使用 Docker 自托管"
description: "使用 Docker 与内置 SQLite 存储，在您自己的机器上安装私有的 B1 Admin、会员门户和 API，然后使用 b1 命令进行升级与备份。"
---

# 使用 Docker 自托管

<div class="article-intro">

在任何安装了 Docker 的机器上运行您自己的私有 B1 Admin、B1 会员门户与网站，以及 API——无论是家用服务器、小型 VPS 还是本地部署的机器。一条命令即可安装，一条命令即可升级，并且每次升级前都会先进行备份。数据储存于 SQLite 文件中，因此无需运行数据库服务器。自托管目前处于测试版阶段。

</div>

## 快速开始

<div class="prereqs">
<h4>你需要准备</h4>

- 一台 Linux 机器（或安装了 WSL 或 Git Bash 的 macOS / Windows——`b1` 辅助工具是一个 bash 脚本），并安装 [Docker Engine](https://docs.docker.com/engine/install/) 及 Compose v2.24.4 或更新版本（已包含在 Docker Desktop 中）
- 约 2 GB 内存与 5 GB 磁盘空间用于运行，执行映像建置时需要更多的内存与磁盘空间
- 对外的 HTTPS 访问权限。圣经阅读与搜索使用 ChurchApps API
- 如需公开网站：一个指向该机器的域名，并且 80 和 443 端口可以访问

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

省略 `--domain` 即可在 `http://localhost` 上运行。安装程序会创建一个 `b1church` 文件夹，写入 `.env` 文件，从 GitHub 上的源代码建置 API、B1 Admin 与 B1App 映像，并等待 API 报告健康状态。请在尚无 `b1church` 文件夹的目录中执行此操作。API 会在首次启动时建立其数据库文件与私有密钥。

当相符的 SQLite 版本发布后，您可以加上 `--version X.Y.Z` 来安装预先建置的映像，而无需自行建置。较旧的 `stable` 映像属于先前的 MySQL 版本，无法与此安装程序搭配使用。

完成后：

1. 打开 `https://church.example.org/admin`（或 http://localhost/admin），然后点击 **Register**（注册）。
2. 依照应用内的提示建立您的第一间教会。您即是该教会的拥有者。该教会的网站与会员门户会在建立后立即于 **https://church.example.org/** 上线。
3. 若您需要 **Server Admin** 工具，请[为自己授予服务器权限](#grant-server-admin-access)。

:::warning
在您设置[电子邮件](#configuration)之前，任何能访问该网站的人都可以使用任何电子邮件地址注册，因为服务器无法发送邮件进行验证。在设置邮件与访问权限期间，请将新服务器置于防火墙之后。
:::

所有内容都运行在同一个域名之后：

| 路径 | 服务 |
|------|------|
| `/` | B1App —— 教会网站和成员门户 |
| `/admin` | B1Admin —— 工作人员仪表板 |
| `/api` | API、上传的文件以及实时更新的 websocket |

HTTPS 为自动设置：内置的 [Caddy](https://caddyserver.com/) 代理会为 `.env` 中的网域获取并续订 Let's Encrypt 证书。仅开放 80 与 443 端口。`localhost` 安装仅接受来自同一台机器的连接。

### 授予服务器管理员权限 {#grant-server-admin-access}

注册永远不会使某人成为服务器管理员，即使是第一个账号也不例外。请在运行 Docker 的机器上，使用该人员的使用者 ID 与电子邮件地址授予权限。请先列出账号以找到 ID，并直接与该人员确认该账号确属其本人：

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

然后授予权限：

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

请其登出并重新登录。此后 **Server Admin** 页面便会出现在其画面上。

## `b1` 命令

安装程序会在 `docker-compose.yml` 旁边留下一个 `deploy/b1` 脚本。这是日常使用中你唯一需要的东西：

| 命令 | 作用 |
|---------|--------------|
| `./deploy/b1 upgrade` | 进行备份，建置最新的源代码（或拉取已设置的版本），重启，并验证 API 健康状态 |
| `./deploy/b1 upgrade X.Y.Z` | 同上，但针对特定已发布的版本。不适用于从源代码建置的安装 |
| `./deploy/b1 backup` | 将数据库、上传的文件、密钥与 `.env` 保存至 `backups/<timestamp>-<id>/`。API 会短暂停止 |
| `./deploy/b1 restore backups/<timestamp>-<id>` | 以备份替换所有现有数据、文件、密钥与设置 |
| `./deploy/b1 rollback` | 恢复最新的备份，包括备份时所在的版本 |
| `./deploy/b1 status` | 已安装的版本和容器健康状态 |
| `./deploy/b1 logs api` | 实时跟踪某个服务的日志 |

已发布的版本为单一带版本号的套件，因此三个映像始终保持匹配。发布说明位于 [B1Admin 版本发布](https://github.com/ChurchApps/B1Admin/releases)。

## 配置 {#configuration}

所有设置都位于 `docker-compose.yml` 旁边的 `.env` 中。安装程序会填写必填项：

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # Caddy 提供服务的地址；本地安装则为 http://localhost
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # 浏览器和电子邮件访问网站的地址

# 电子邮件——强烈推荐；没有它，成员将无法自行重置密码
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

编辑 `.env` 后，请使用 `docker compose up -d --no-build` 使其生效。网页应用会根据浏览器中的地址判断应与哪个 API 通信，因此更改网域只需更新 `SITE_ADDRESS` 和 `PUBLIC_URL` 并重启，无需重新建置。

:::warning
API 将其登录与加密密钥保存在 `api-keys` 卷中，而非 `.env` 中。加密密钥用于保护已储存的支付网关与存储凭据；若遗失，则无法解读这些凭据。`./deploy/b1 backup` 会同时包含密钥与您的 `.env`，因此请将每份备份都视为机密。
:::

### 以后迁移到域名

若您最初安装在 `localhost` 上，之后希望将其公开：请将 DNS 指向该机器，并在 `.env` 中设置 `DOMAIN`、`SITE_ADDRESS`（裸网域）、`PUBLIC_URL`（`https://` + 网域）以及 `B1_BIND_ADDRESS=0.0.0.0`，然后执行 `docker compose up -d --no-build`。Caddy 会在首次请求时获取证书。

## 电子邮件、奉献、多站点与集成

这些功能所使用的环境变量与 Railway 安装相同，只是在 `.env` 中设置，而非在 Railway 控制台中设置：

- **[电子邮件 / SMTP](./railway-template.md#1-email-highly-recommended)** —— Resend、Brevo 和 Gmail 的服务商配置指南
- **[多站点](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** —— 每个实例可以托管无限数量的教会。`/` 会提供 slug 为 `DEFAULT_CHURCH_SLUG` 的教会服务（第一个教会的 slug 为 `church`）；将额外的域名指向该主机，并在 B1Admin 的 **设置 → 域名** 中进行映射
- **[在线奉献](./railway-template.md#4-online-giving-stripe--paypal)** —— 在管理界面中为每个教会单独配置
- **[可选集成](./railway-template.md#6-optional-feature-integrations)** —— `OPENAI_API_KEY`、`OPENROUTER_API_KEY`、`YOUTUBE_API_KEY`、`PEXELS_KEY`、`VIMEO_TOKEN`、`GOOGLE_RECAPTCHA_SECRET_KEY`。圣经查询不需要密钥；服务器会从 ChurchApps API 读取。
- **[推送通知](#push-notifications)** —— `WEB_PUSH_*`；安装程序会将其留空，因此在你添加之前推送功能处于关闭状态

在自托管实例上，邀请函和教会发送的其他电子邮件会自动启用（托管服务则会将这些功能置于人工审核之后，以保护其发信信誉）。

## 推送通知 {#push-notifications}

在服务器拥有 VAPID 密钥对之前，浏览器和移动网页推送保持关闭状态。安装程序不会生成密钥对。在你添加之前，移动网页应用的通知页面会提示站点尚未开启推送功能。

1. 生成密钥对。这只需要 Docker：

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. 将这两个值添加到 `.env`。`WEB_PUSH_SUBJECT` 是可选的，它是推送服务所看到的联系地址：

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. 应用这些设置：

   ```bash
   docker compose up -d --no-build
   ```

4. 要确认，请在 B1Admin 中打开 **Server Admin → Server Health**（此操作需要[服务器管理员权限](#grant-server-admin-access)）。两个 Web Push 密钥都应显示为已配置。之后，成员即可在移动网页应用中开启通知。

:::warning
成员注册之后，请保持使用相同的密钥。更改密钥会使所有现有订阅失效，并且每台设备都必须重新注册。
:::

## 数据、备份与文件存储 {#data-backups-and-file-storage}

四个具名的 Docker 卷保存了全部状态：

| 卷 | 内容 |
|--------|----------|
| `b1church_api-data` | 共享数据库、每间教会的数据库文件，以及本地快照 |
| `b1church_api-keys` | 生成的登录与加密密钥 |
| `b1church_api-content` | 上传的文件——照片、文档、网站图片 |
| `b1church_caddy-data` | TLS 证书 |

`./deploy/b1 backup` 会将前三者以及 `.env` 的一致性副本写入 `backups/` 下的新文件夹，并附上校验和。执行期间 API 会暂停片刻。请使用 cron 排程：

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

请将备份文件夹复制到机器之外，并先加密。其中包含成员的数据，以及可解开已储存凭据的密钥。旧备份不会自动删除，因此请删除您不再需要的备份。

上传的文件一律储存在 `api-content` 卷中，因此请确保磁盘有足够空间存放媒体。

:::warning
切勿在正在运行的安装上执行 `docker compose down -v`。`-v` 会删除卷及其中的所有内容。
:::

### 在新机器上还原 {#restoring-on-a-new-machine}

将部署文件夹与备份复制到新机器，建置或拉取相同版本的映像，并使用相同的 Compose 项目名称执行 `./deploy/b1 restore backups/<timestamp>-<id>`。Caddy 会请求其自有的证书。然后确认您可以登录、选择教会，并开启一个上传的文件。请只还原您信任的备份。

## 更新

```bash
./deploy/b1 upgrade
```

执行顺序如下：建立备份、建置或拉取新映像、重新启动容器，并等待健康检查通过。若任何步骤失败，它会停止并提示您执行 `./deploy/b1 rollback`，该命令会还原该备份。回滚时，备份之后输入的所有内容都会遗失。

API 会自行升级其数据库文件。共享数据库会在 API 启动时升级，而每间教会的文件则会在为该教会提供服务之前升级。无需另行执行数据库指令。

若您从源代码建置，回滚时会使用机器上目前的映像。请记下您当时执行的源代码版本，以便在需要回退时重新建置。

## 若您安装的是 MySQL 版本 {#mysql-installations}

在 2026 年 12 月 16 日之前所做的安装，其数据仍保存在 MySQL 中。目前的版本无法读取，且没有自动转换功能。

- 请保留您现有的文件夹、Docker 卷与备份，维持原状。请勿以目前的文件替换 `docker-compose.yml` 或 `deploy` 文件夹。
- 若您这么做，新的 `b1` 指令会显示 "Legacy MySQL installation detected" 并停止，且不会做任何变更。
- 若要试用 SQLite 版本，请在另一台机器上以全新的空服务器安装。

## 从本地源代码建置 {#building-from-source}

若要从您自己的检出副本建置，而非从 GitHub 建置，请并排复制 B1Admin、Api 与 B1App，然后在 B1Admin 文件夹中执行：

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

随后请将 `API_CONTEXT` 和 `B1APP_CONTEXT` 加入生成的 `.env`，以便之后的升级使用相同的文件夹。两者也可以是 git 引用。若只想执行 API，请参见 [在您自己的服务器上运行 API](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md)。

## 故障排除

| 症状 | 可能原因 | 解决方法 |
|---------|--------------|--------------|
| `api` 容器不断重启 | 数据库升级失败、缺少密钥文件，或环境中存在旧的数据库设置 | `./deploy/b1 logs api` 会显示原因。在进行任何变更之前，请先保留原始文件与备份 |
| `api` 日志显示 "does not match the persistent key" | `JWT_SECRET` 或 `ENCRYPTION_KEY` 被以不同的值加入环境中 | 移除该设置；API 会使用其自行生成的密钥 |
| 浏览器显示证书警告 | DNS 尚未指向此处，或 80/443 端口被阻止 | 修复 DNS 或防火墙；Caddy 会自动重试 |
| `/` 显示仪表板而非网站 | 尚未创建教会，或 `DEFAULT_CHURCH_SLUG` 不匹配 | 创建教会，或在 **Settings → Church**（设置 → 教会）中设置 slug |
| 显示"请检查您的电子邮件"，但没有邮件到达 | `MAIL_SYSTEM=SMTP` 但凭据错误 | 修复凭据，或取消设置 `MAIL_SYSTEM` 以禁用电子邮件 |
| 移动网页应用提示推送通知未开启 | 服务器上没有 VAPID 密钥 | 按照[推送通知](#push-notifications)中的说明添加它们 |
| 聊天/实时功能无声 | 前面的其他代理阻止了 websocket | websocket 位于同一端口的 `/api/` 上；请允许 `Upgrade` 请求头 |
| `install` 拒绝执行："Existing SQLite data" | 先前的安装留下了其数据卷 | 放回相符的 `.env` 并使用 `./deploy/b1 upgrade`，或选择新的项目名称 |
| `b1` 拒绝执行："Legacy MySQL installation detected" | 该文件夹或项目属于 MySQL 安装 | 请参见[若您安装的是 MySQL 版本](#mysql-installations) |
| 圣经阅读或搜索失败 | 服务器无法连接 `api.churchapps.org` | 允许对外的 HTTPS |

仍然无法解决？请在 [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) 提交 issue，并附上 `./deploy/b1 logs` 的输出。

## 相关文章

- **[在 Railway 上自托管](./railway-template.md)** — 共享的电子邮件、网域、多网站与奉献指南
- **[初始设置](../../getting-started/initial-setup.md)** —— 创建教会之后的第一步
- **[本地 API 设置](../api/local-setup.md)** —— 直接运行整套环境以进行开发
