---
title: "部署"
description: "了解每个 ChurchApps 项目的部署位置，从 AWS Lambda API、S3 Web 应用程序，到 Expo 移动版构建，以及在 Railway 或 Docker 上自托管的 B1 Admin。"
---

# 部署

<div class="article-intro">

ChurchApps 会依项目类型采用不同的部署策略：API 部署到 AWS Lambda，Web 应用程序以静态网站形式部署到 S3 与 CloudFront，移动应用程序则通过 Expo EAS 以及应用商店进行构建与分发。

</div>

## 依项目类型部署

| 项目类型 | 部署目标 | 工具 |
|-------------|-------------------|---------|
| [API](./apis.md) | AWS Lambda | CloudFormation 模板 + `deploy/deploy.mjs`（Node.js 24.x 运行时） |
| [Web 应用程序](./web-apps.md) | S3 + CloudFront | 静态构建、S3 同步、CloudFront 失效 |
| [移动应用程序](./mobile.md) | 应用商店 | Expo EAS Build + OTA 更新 |
| [自托管（Railway）](./railway-template.md) | Railway | 一键模板：MySQL + Api + B1Admin + B1App |
| [自托管（Docker）](./docker.md) | 任何 Docker 主机 | 一行安装指令；预先构建的 GHCR 映像 + Caddy，`./deploy/b1` 升级/备份/回滚 |
| [Caddy 自订网域代理](./caddy-proxy.md) | Windows EC2（Elastic IP `3.23.251.61`） | 静态 Caddyfile + WinSW 服务 + 定期映射同步 |
| FreeShow | 直接下载 | Electron Builder（跨平台二进制文件） |

## 环境

| 环境 | 用途 |
|-------------|-------------|
| `dev` | 本地开发 |
| `demo` | 公开的演示实例；每次推送到 `main` 时部署，因此也可作为预发布测试 |
| `prod` | 正式环境 |

:::info
每个环境都有自己的一组 API 端点、数据库与配置。环境专属设置在本地通过 `.env` 文件管理，在已部署的环境中则通过 AWS SSM Parameter Store 管理。
:::
