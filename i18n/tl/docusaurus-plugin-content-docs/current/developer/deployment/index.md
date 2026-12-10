---
title: "Deployment"
description: "Hanapin kung saan dine-deploy ang bawat ChurchApps project, mula sa AWS Lambda API at S3 web app hanggang sa Expo mobile build at self-hosted na B1 Admin sa Railway o Docker."
---

# Deployment

<div class="article-intro">

Gumagamit ang ChurchApps ng iba't ibang estratehiya sa deployment depende sa uri ng project: dine-deploy ang mga API sa AWS Lambda, dine-deploy ang mga web app bilang static site sa S3 kasama ang CloudFront, at ginagawa at ipinamamahagi ang mga mobile app sa pamamagitan ng Expo EAS at mga app store.

</div>

## Deployment ayon sa Uri ng Project

| Uri ng Project | Target ng Deployment | Mga Tool |
|-------------|-------------------|---------|
| [APIs](./apis.md) | AWS Lambda | CloudFormation template + `deploy/deploy.mjs` (Node.js 24.x runtime) |
| [Web Apps](./web-apps.md) | S3 + CloudFront | Static build, S3 sync, CloudFront invalidation |
| [Mobile Apps](./mobile.md) | App Stores | Expo EAS Build + OTA Updates |
| [Self-Hosting (Railway)](./railway-template.md) | Railway | One-click template: MySQL + Api + B1Admin + B1App |
| [Self-Hosting (Docker)](./docker.md) | Anumang Docker host | One-line installer; prebuilt GHCR images + Caddy, `./deploy/b1` upgrade/backup/rollback |
| [Caddy Custom-Domain Proxy](./caddy-proxy.md) | Windows EC2 (Elastic IP `3.23.251.61`) | Static Caddyfile + WinSW service + scheduled map sync |
| FreeShow | Direktang download | Electron Builder (cross-platform na binary) |

## Mga Environment

| Environment | Layunin |
|-------------|---------|
| `dev` | Lokal na development |
| `demo` | Pampublikong demo instance; dine-deploy sa bawat push sa `main`, kaya nagsisilbi rin itong pre-production testing |
| `prod` | Production |

:::info
May sariling hanay ng mga API endpoint, database, at konpigurasyon ang bawat environment. Ang mga setting na partikular sa environment ay pinamamahalaan sa pamamagitan ng mga `.env` file nang lokal at ng AWS SSM Parameter Store sa mga naka-deploy na environment.
:::
