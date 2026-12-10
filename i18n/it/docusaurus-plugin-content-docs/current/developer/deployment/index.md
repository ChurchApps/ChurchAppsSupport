---
title: "Distribuzione"
description: "Scopri dove viene distribuito ogni progetto ChurchApps, dalle API AWS Lambda e le app web S3 alle build mobili Expo e al B1 Admin self-hosted su Railway o Docker."
---

# Distribuzione

<div class="article-intro">

ChurchApps usa strategie di distribuzione diverse a seconda del tipo di progetto: le API vengono distribuite su AWS Lambda, le app web come siti statici su S3 con CloudFront, e le app mobili vengono compilate e distribuite tramite Expo EAS e gli store delle app.

</div>

## Distribuzione per tipo di progetto

| Tipo di progetto | Destinazione di distribuzione | Strumenti |
|-------------|-------------------|---------|
| [API](./apis.md) | AWS Lambda | Template CloudFormation + `deploy/deploy.mjs` (runtime Node.js 24.x) |
| [App web](./web-apps.md) | S3 + CloudFront | Build statica, sincronizzazione S3, invalidazione CloudFront |
| [App mobili](./mobile.md) | Store delle app | Expo EAS Build + aggiornamenti OTA |
| [Self-hosting (Railway)](./railway-template.md) | Railway | Template con un clic: MySQL + Api + B1Admin + B1App |
| [Self-hosting (Docker)](./docker.md) | Qualsiasi host Docker | Installer con una riga; immagini GHCR precompilate + Caddy, `./deploy/b1` per aggiornamento/backup/rollback |
| [Proxy Caddy per dominio personalizzato](./caddy-proxy.md) | EC2 Windows (Elastic IP `3.23.251.61`) | Caddyfile statico + servizio WinSW + sincronizzazione pianificata delle mappe |
| FreeShow | Download diretto | Electron Builder (binari multipiattaforma) |

## Ambienti

| Ambiente | Scopo |
|-------------|-------------------|
| `dev` | Sviluppo locale |
| `demo` | Istanza demo pubblica; distribuita a ogni push su `main`, quindi funge anche da test di pre-produzione |
| `prod` | Produzione |

:::info
Ogni ambiente ha il proprio insieme di endpoint API, database e configurazione. Le impostazioni specifiche dell'ambiente sono gestite tramite file `.env` in locale e AWS SSM Parameter Store negli ambienti distribuiti.
:::
