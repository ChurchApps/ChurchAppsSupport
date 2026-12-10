---
title: "Bereitstellung"
description: "Finden Sie heraus, wohin jedes ChurchApps-Projekt bereitgestellt wird, von AWS-Lambda-APIs und S3-Web-Apps bis hin zu Expo-Mobile-Builds und selbst gehostetem B1 Admin auf Railway oder Docker."
---

# Bereitstellung

<div class="article-intro">

ChurchApps verwendet je nach Projekttyp unterschiedliche Bereitstellungsstrategien. APIs werden auf AWS Lambda bereitgestellt, Web-Apps als statische Websites auf S3 mit CloudFront, und mobile Apps werden über Expo EAS und die App-Stores gebaut und verteilt.

</div>

## Bereitstellung nach Projekttyp

| Projekttyp | Bereitstellungsziel | Werkzeuge |
|-------------|-------------------|---------|
| [APIs](./apis.md) | AWS Lambda | CloudFormation-Vorlage + `deploy/deploy.mjs` (Node.js-24.x-Laufzeit) |
| [Web-Apps](./web-apps.md) | S3 + CloudFront | Statischer Build, S3-Synchronisierung, CloudFront-Invalidierung |
| [Mobile Apps](./mobile.md) | App-Stores | Expo EAS Build + OTA-Updates |
| [Selbst gehostet (Railway)](./railway-template.md) | Railway | Ein-Klick-Vorlage: MySQL + Api + B1Admin + B1App |
| [Selbst gehostet (Docker)](./docker.md) | Jeder Docker-Host | Ein-Zeilen-Installer; vorgefertigte GHCR-Images + Caddy, `./deploy/b1` für Upgrade/Backup/Rollback |
| [Caddy-Proxy für eigene Domains](./caddy-proxy.md) | Windows-EC2 (Elastic IP `3.23.251.61`) | Statische Caddyfile + WinSW-Dienst + geplante Kartensynchronisierung |
| FreeShow | Direkter Download | Electron Builder (plattformübergreifende Binärdateien) |

## Umgebungen

| Umgebung | Zweck |
|-------------|-------------------|
| `dev` | Lokale Entwicklung |
| `demo` | Öffentliche Demo-Instanz; wird bei jedem Push auf `main` bereitgestellt, daher dient sie auch als Vorproduktionstest |
| `prod` | Produktion |

:::info
Jede Umgebung hat ihre eigenen API-Endpunkte, Datenbanken und Konfigurationen. Umgebungsspezifische Einstellungen werden lokal über `.env`-Dateien und in bereitgestellten Umgebungen über den AWS Systems Manager Parameter Store verwaltet.
:::
