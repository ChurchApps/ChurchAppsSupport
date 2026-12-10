---
title: "Implantação"
description: "Descubra onde cada projeto da ChurchApps é implantado, desde APIs no AWS Lambda e aplicações web no S3 até builds móveis com Expo e o B1 Admin auto-hospedado no Railway ou Docker."
---

# Implantação

<div class="article-intro">

A ChurchApps usa diferentes estratégias de implantação conforme o tipo de projeto: as APIs são implantadas no AWS Lambda, as aplicações web são implantadas como sites estáticos no S3 com CloudFront, e os aplicativos móveis são compilados e distribuídos pelo Expo EAS e pelas lojas de aplicativos.

</div>

## Implantação por tipo de projeto

| Tipo de projeto | Destino de implantação | Ferramentas |
|-------------|-------------------|---------|
| [APIs](./apis.md) | AWS Lambda | Template do CloudFormation + `deploy/deploy.mjs` (runtime Node.js 24.x) |
| [Aplicações web](./web-apps.md) | S3 + CloudFront | Build estático, sincronização com S3, invalidação do CloudFront |
| [Aplicativos móveis](./mobile.md) | Lojas de aplicativos | Expo EAS Build + atualizações OTA |
| [Auto-hospedagem (Railway)](./railway-template.md) | Railway | Template de um clique: MySQL + Api + B1Admin + B1App |
| [Auto-hospedagem (Docker)](./docker.md) | Qualquer host Docker | Instalador de uma linha; imagens GHCR pré-compiladas + Caddy, `./deploy/b1` para atualização/backup/reversão |
| [Proxy Caddy para domínio personalizado](./caddy-proxy.md) | EC2 Windows (IP elástico `3.23.251.61`) | Caddyfile estático + serviço WinSW + sincronização agendada do mapa |
| FreeShow | Download direto | Electron Builder (binários para várias plataformas) |

## Ambientes

| Ambiente | Finalidade |
|-------------|-------------------|
| `dev` | Desenvolvimento local |
| `demo` | Instância pública de demonstração; implantada a cada push na `main`, então também serve como teste de pré-produção |
| `prod` | Produção |

:::info
Cada ambiente tem seu próprio conjunto de endpoints de API, bancos de dados e configurações. As configurações específicas de cada ambiente são gerenciadas por arquivos `.env` localmente e pelo AWS SSM Parameter Store nos ambientes implantados.
:::
