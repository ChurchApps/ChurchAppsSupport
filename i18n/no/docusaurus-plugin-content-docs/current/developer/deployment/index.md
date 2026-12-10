---
title: "Distribusjon"
description: "Finn hvor hvert ChurchApps-prosjekt distribueres, fra AWS Lambda-API-er og S3-web-apper til Expo-mobilbygg og selvhostet B1 Admin på Railway eller Docker."
---

# Distribusjon

<div class="article-intro">

ChurchApps bruker ulike distribusjonsstrategier avhengig av prosjekttype: API-er distribueres til AWS Lambda, web-apper distribueres som statiske nettsteder til S3 med CloudFront, og mobilapper bygges og distribueres gjennom Expo EAS og appbutikkene.

</div>

## Distribusjon etter prosjekttype

| Prosjekttype | Distribusjonsmål | Verktøy |
|-------------|-------------------|---------|
| [API-er](./apis.md) | AWS Lambda | CloudFormation-mal + `deploy/deploy.mjs` (Node.js 24.x-kjøretid) |
| [Web-apper](./web-apps.md) | S3 + CloudFront | Statisk bygg, S3-synkronisering, CloudFront-invalidering |
| [Mobilapper](./mobile.md) | Appbutikker | Expo EAS Build + OTA-oppdateringer |
| [Selvhosting (Railway)](./railway-template.md) | Railway | Malen med ett klikk: MySQL + Api + B1Admin + B1App |
| [Selvhosting (Docker)](./docker.md) | Enhver Docker-vert | Installasjonsprogram med én linje; ferdigbygde GHCR-images + Caddy, `./deploy/b1` for oppgradering/sikkerhetskopi/tilbakerulling |
| [Caddy-proxy for egendefinert domene](./caddy-proxy.md) | Windows EC2 (Elastic IP `3.23.251.61`) | Statisk Caddyfile + WinSW-tjeneste + planlagt kartsynkronisering |
| FreeShow | Direkte nedlasting | Electron Builder (plattformuavhengige binærfiler) |

## Miljøer

| Miljø | Formål |
|-------------|-------------|
| `dev` | Lokal utvikling |
| `demo` | Offentlig demo-instans; distribueres ved hver push til `main`, så den fungerer også som testing før produksjon |
| `prod` | Produksjon |

:::info
Hvert miljø har sitt eget sett med API-endepunkter, databaser og konfigurasjon. Miljøspesifikke innstillinger administreres gjennom `.env`-filer lokalt og AWS SSM Parameter Store i distribuerte miljøer.
:::
