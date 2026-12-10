---
title: "Déploiement"
description: "Découvrez où chaque projet ChurchApps est déployé, des API AWS Lambda et des applications web S3 aux builds mobiles Expo, en passant par B1 Admin auto-hébergé sur Railway ou Docker."
---

# Déploiement

<div class="article-intro">

ChurchApps utilise différentes stratégies de déploiement selon le type de projet : les API sont déployées sur AWS Lambda, les applications web sont déployées comme sites statiques sur S3 avec CloudFront, et les applications mobiles sont compilées et distribuées via Expo EAS et les boutiques d'applications.

</div>

## Déploiement par type de projet

| Type de projet | Cible de déploiement | Outils |
|-------------|-------------------|---------|
| [API](./apis.md) | AWS Lambda | Modèle CloudFormation + `deploy/deploy.mjs` (runtime Node.js 24.x) |
| [Applications web](./web-apps.md) | S3 + CloudFront | Build statique, synchronisation S3, invalidation CloudFront |
| [Applications mobiles](./mobile.md) | Boutiques d'applications | Expo EAS Build + mises à jour OTA |
| [Auto-hébergement (Railway)](./railway-template.md) | Railway | Modèle en un clic : MySQL + Api + B1Admin + B1App |
| [Auto-hébergement (Docker)](./docker.md) | Tout hôte Docker | Installateur en une ligne ; images GHCR précompilées + Caddy, `./deploy/b1` pour la mise à niveau, la sauvegarde et le retour en arrière |
| [Proxy Caddy pour domaine personnalisé](./caddy-proxy.md) | EC2 Windows (IP élastique `3.23.251.61`) | Caddyfile statique + service WinSW + synchronisation planifiée des certificats |
| FreeShow | Téléchargement direct | Electron Builder (binaires multiplateformes) |

## Environnements

| Environnement | Rôle |
|-------------|---------|
| `dev` | Développement local |
| `demo` | Instance de démonstration publique ; déployée à chaque push sur `main`, elle sert donc aussi de test de préproduction |
| `prod` | Production |

:::info
Chaque environnement possède son propre jeu de points de terminaison d'API, de bases de données et de configuration. Les paramètres propres à chaque environnement sont gérés via des fichiers `.env` en local et AWS SSM Parameter Store dans les environnements déployés.
:::
