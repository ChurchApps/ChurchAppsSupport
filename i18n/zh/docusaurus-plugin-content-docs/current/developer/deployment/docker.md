---
title: "使用 Docker 自托管"
description: "在您自己的 Linux 服务器上安装并管理 B1Admin、会员门户和 API。"
---

# 使用 Docker 自托管

在您管理的 Linux 计算机上运行 B1Admin、会员门户和 API，例如家用服务器、办公室服务器或 VPS。安装程序会设置 Docker、应用程序、自动 HTTPS 以及每晚备份。该部署栈使用 SQLite，无需单独的数据库服务器。

## 安装 {#install}

简易安装方式支持 **Omarchy** 和 **Ubuntu 24.04**。请在服务器上打开终端并运行：

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

安装程序会检测操作系统，并安装 Docker 和 ChurchApps 服务。在任何其他 Linux 系统上，若使用 `sudo` 运行，将会停止并显示 **Automatic setup supports Omarchy and Ubuntu.**（自动设置仅支持 Omarchy 和 Ubuntu。）在这些系统上，请自行安装 Docker Engine 及 Compose v2.24.4 或更新版本，并按照 [B1Admin 指南](https://github.com/ChurchApps/B1Admin/blob/main/README.md) 中的手动步骤操作。安装文件会放置在 `/opt/b1church`。默认情况下，所有 IPv4 接口上的 80 和 443 端口都是开放的。请使用防火墙控制哪些设备可以访问服务器。

安装完成后，会打印一个私密的设置链接。请在运行安装程序的同一台计算机上的浏览器中打开该链接，然后在 30 分钟内完成注册。通过此链接创建的第一个账户将成为服务器管理员。请妥善保管完整链接，包括 `#` 之后的所有内容。如果链接在注册前过期，请在服务器上运行 `sudo b1 setup-link` 以创建新链接。

您无需配置邮件服务器，即可使用 `alex@gmail.com` 之类的电子邮件地址注册。该地址将用作登录名。若没有外发邮件功能，密码重置邮件、邀请函和地址验证将无法使用。应用内提醒仍可正常使用。如果您之后需要邮件发送功能，可以再设置自己的 SMTP 服务。

安装程序需要对外的互联网访问权限，以下载发行版和 Docker 映像。圣经阅读与搜索使用 ChurchApps API。安装时不需要 API 密钥或账户。

### 授予服务器管理员权限 {#grant-server-admin-access}

如果您是通过一般注册页面注册的，创建教会并不会赋予您服务器权限。若要授予所有教会的完整权限，请在预定管理员的 Profile 页面上确认其账户 ID 和登录邮箱地址。请替换下方命令中的两个占位符，并让该管理员重新登录。

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## 使用域名 {#use-a-domain}

您可以先在本地网络上使用该服务器。若要从互联网访问，请为其分配一个稳定的公网 IP 地址，创建一条指向该地址的 DNS **A** 记录（例如 `church.example.org`），并在路由器和防火墙中允许 TCP 80 和 443 端口。只有在已配置并可访问 IPv6 时才添加 AAAA 记录。一旦 DNS 指向服务器且端口可以访问，内置的 Caddy 服务就会自动获取并续订 HTTPS 证书。

**对于新安装**，请替换示例域名，并使用此命令代替基本安装命令。

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**对于现有安装**，请编辑 `/opt/b1church/.env` 中的以下条目。由于该文件包含机密信息，请妥善保管。

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

在 `/opt/b1church` 中运行 `sudo docker compose up -d --no-build` 以应用更改。然后在另一台设备上检查证书，并在 `https://church.example.org/admin/` 登录。

## 推送通知 {#push-notifications}

若要启用网页推送，请在服务器上生成一对 VAPID 密钥。

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

请将两个密钥都保存在 Web Push 设置中，并妥善保管私钥。客户端必须使用与之匹配的公钥。SMTP、Pexels、YouTube、Vimeo 和 reCAPTCHA 等其他集成均为可选。输入凭据时请使用 HTTPS 或 localhost。

## 数据、备份与文件存储 {#data-backups-and-file-storage}

安装程序会将应用数据、上传的文件、机密信息和备份保存在 Docker 卷与私有安装目录中。`sudo b1 backup` 命令会创建一个带校验和的快照，其中包含数据库、文件、密钥和设置。请将加密副本保存在服务器之外。备份与还原的说明请参见 [B1Admin 指南](https://github.com/ChurchApps/B1Admin/blob/main/README.md)。

## 管理服务器 {#manage-the-server}

在您自己的 B1Admin 站点中，打开 **Server Admin → Host management** 以检查状态、配置集成、安排或执行备份、还原快照、升级或回滚。如果在维护期间 Admin 断开连接，请重新连接并先检查状态，然后再重试。还原或回滚会丢弃快照之后所做的更改。

您也可以在服务器的终端中运行这些命令。

| 任务 | 命令 |
| --- | --- |
| 检查运行状况、磁盘空间和备份 | `sudo b1 doctor` |
| 检查版本与正在运行的服务 | `sudo b1 status` |
| 升级到当前稳定版本 | `sudo b1 update` |
| 重启服务 | `sudo b1 restart` |
| 在本地重置密码 | `sudo b1 reset-password` |
| 在任何人注册之前创建新的设置链接 | `sudo b1 setup-link` |
| 创建备份 | `sudo b1 backup` |
| 回滚到最新快照 | `sudo b1 rollback` |
| 还原备份 | `sudo b1 restore` |
| 卸载 ChurchApps 并保留数据 | `sudo b1 uninstall` |

升级前会先进行备份。默认情况下，每晚备份会在服务器时间凌晨 3 点运行。您可以使用 `sudo b1 doctor` 检查其状态。如需第二份副本，请挂载加密磁盘，并创建一个由 root 拥有、权限为 `700` 的私有目录。使用您的目录路径运行 `sudo b1 backup-target /mnt/backup/churchapps`，然后执行 `sudo b1 backup`。加密由目标位置提供。

卸载时会询问 `Continue with uninstall? [y/N]`。按 Enter 可取消，或输入 `y` 或 `yes` 以继续。它会停止 ChurchApps 并移除其容器与系统服务。您的数据、上传的文件、设置和备份都会保留。

### 在新服务器上还原 {#restore-on-a-new-server}

将可信的备份挂载到一台 Docker 存储为空的新服务器上。将示例路径替换为快照目录。请仅使用您信任的备份，因为它们包含可执行文件和凭据。

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

重新应用任何自定义的备份计划或外部目标。在将流量迁移到新服务器之前，请检查登录和上传的文件。

## 现有安装 {#mysql-installations}

**MySQL 安装**需要单独迁移。当前安装程序不会转换 MySQL 数据库。请保持旧的部署、卷与备份完好无损。

对于 `/opt/b1church` 中**较早的标准 SQLite 安装**，请在迁移之前先进行独立备份。自定义的 Compose 覆盖文件（overlay）需要单独的计划。

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## 可选的签到与转移站点 {#optional-clients}

源代码构建还可以在同一台服务器上，将 B1Checkin 网页自助机和 B1Transfer 导入/导出工具作为各自的站点运行。请在安装命令中添加 `--checkin`、`--transfer` 或两者。这些选项会将安装切换为源代码构建，这需要更多时间与内存（安装程序会在下方提醒内存低于约 6 GB），且不能与 `--version` 同时使用。

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| 选项 | 本地地址 | 使用 `--domain church.example.org` |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

请为您启用的每个子域名创建 DNS 记录，并指向同一台服务器。安装程序会在完成时打印每个站点的地址。在 B1Admin 中，**Settings** 随后会显示指向已启用站点的 **Import/Export** 和 **B1Checkin** 链接。每个站点都有各自的登录方式；链接不会携带您的 B1Admin 会话。所有数据都保留在现有的 API 卷中。若要将这些站点添加到现有安装，请参阅[可选客户端说明](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md)。

B1Transfer 也可以独立构建，并部署在任何 ChurchApps API 上。请参阅[自行托管 B1Transfer](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md)。

应用商店中的 B1 Church Checkin 应用也可以使用您的服务器，无需单独构建。请在平板电脑上输入您的 API 地址，例如 `https://church.example.org/api`。请参阅[使用您自己的 B1 服务器](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server)。应用的崩溃报告仍会发送至 ChurchApps，更新也仍来自应用商店和 ChurchApps，因此若某个站点必须只与您的网络通信，请使用 `--checkin` 站点或您自己的构建。

## Lessons.church API {#lessons-api}

安装程序不包含 Lessons.church。若要运行您自己的 LessonsApi，请从 [LessonsApi 仓库](https://github.com/ChurchApps/LessonsApi)构建其 Docker 映像，并为其提供与 ChurchApps API 使用的相同的 `jwt` 和 `encryption` 密钥文件，以便两者之间的登录可以互通。它将 SQLite 数据库和上传的文件存储在一个持久化的 `/data` 卷中：首次启动时会创建空数据库，之后启动时会进行升级。每个数据库运行一个容器，在复制卷进行备份之前先停止该容器；当它位于反向代理之后时，请将 `CONTENT_ROOT` 设置为其 `/content` 路径的公共 HTTPS 地址。该映像不包含课程或圣经数据；请上传已可播放的视频文件。命令说明请参阅该仓库的 README。

## 从本地源代码建置 {#building-from-source}

有关开发版本的构建，请参阅 [B1Admin 运维指南](https://github.com/ChurchApps/B1Admin/blob/main/README.md)和[可选客户端说明](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md)。请记录您所构建的源代码修订版本，以便在恢复时重新创建映像。

## 故障排除

- 如果安装程序报告端口已被占用，请使用 `sudo ss -ltnp` 找出占用 80 或 443 端口的服务。
- 如果 HTTPS 无法启动，请确认 DNS 记录指向服务器，并且 TCP 80 和 443 端口可以访问服务器。使用 `sudo b1 logs caddy` 查看日志。
- 使用 `sudo b1 doctor` 检查服务和备份状态，并使用 `sudo b1 logs` 查看最近的日志。
- 如果升级失败，请检查 `sudo b1 status`。如有需要，请使用 `sudo b1 rollback` 还原最新快照。
