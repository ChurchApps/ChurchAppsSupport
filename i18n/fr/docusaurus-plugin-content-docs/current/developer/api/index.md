---
title: "API"
description: "Présente la conception en monolithe modulaire de l'API ChurchApps, ses six modules de données, sa pile technique, ses ports et ses fonctions Lambda, avec des liens vers les documents d'installation, de base de données, d'authentification et de points de terminaison pour les développeurs."
---

# API

<div class="article-intro">

L'API ChurchApps est un **monolithe modulaire** -- une base de code unique qui sert six modules de données, chacun avec ses propres tables. Cette architecture offre les avantages organisationnels des microservices (frontières claires, propriété distincte des données) avec la simplicité opérationnelle d'un déploiement unique.

</div>

## Modules

| Module | Rôle |
|--------|---------|
| **Membership** | Personnes, groupes, foyers, permissions |
| **Attendance** | Services, sessions, enregistrements d'enregistrement à l'arrivée |
| **Content** | Pages, sections, éléments, diffusion en direct |
| **Giving** | Dons, fonds, traitement des paiements |
| **Messaging** | Conversations, notifications, courriel |
| **Doing** | Tâches, plans, affectations |

## Pile technique

- **Environnement d'exécution :** Node.js 24.x avec TypeScript (modules ES)
- **Framework :** Express
- **Injection de dépendances :** Inversify (routage basé sur les décorateurs)
- **Base de données :** SQLite -- un fichier par église, plus un répertoire de base de données partagé (voir [Base de données](./database.md))
- **Authentification :** authentification JWT via `CustomAuthProvider`
- **Déploiement :** AWS Lambda via un modèle CloudFormation (`deploy/template.json`)

## Ports

| Protocole | Port | Description |
|----------|------|-------------|
| HTTP | `8084` | API REST principale |
| WebSocket | `8084` | Connexions socket en temps réel, sur le même port que HTTP |

## Fonctions Lambda

Lorsqu'elle est déployée sur AWS, l'API fonctionne sous forme de neuf fonctions Lambda :

- **`web`** -- Traite toutes les requêtes HTTP
- **`mcpAuthorizer`** -- Vérifie le jeton des requêtes `/mcp`
- **`socket`** -- Gère les connexions WebSocket
- **`timer15Min`** -- S'exécute toutes les 30 minutes pour les notifications par courriel (le nom est historique)
- **`timerMidnight`** -- S'exécute chaque jour pour les courriels récapitulatifs et les tâches de maintenance
- **`timerScheduledTasks`** -- S'exécute chaque jour pour les automatisations arrivées à échéance et le traitement des workflows en retard
- **`timerWebhooks`** -- S'exécute chaque minute pour livrer les webhooks sortants en file d'attente
- **`migrate`** -- Confirme que le répertoire SQLite est configuré
- **`sesFeedback`** -- Traite les notifications de rebond et de plainte des courriels

## Bibliothèques partagées

L'API dépend de deux paquets partagés de ChurchApps :

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- Utilitaires de base (DateHelper, ApiHelper, etc.)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Utilitaires de serveur Express, y compris l'authentification, les aides de base de données et les intégrations AWS

:::info
L'API utilise les modules ES (`"type": "module"` dans `package.json`). Assurez-vous que vos imports utilisent la syntaxe des modules ES.
:::

## Dans cette section

- **[Installation locale](./local-setup.md)** -- Cloner, configurer et exécuter l'API en local
- **[Base de données](./database.md)** -- Le répertoire partagé, un fichier par église, les modifications de schéma et les modèles d'accès aux données
- **[Structure des modules](./module-structure.md)** -- Contrôleurs, dépôts, modèles et authentification
- **[Clés API](./api-keys.md)** -- Jetons d'accès personnels pour les scripts et les connecteurs
- **[Applications connectées (OAuth)](./connected-apps.md)** -- Flux OAuth multi-locataire pour les applications tierces
- **[Webhooks](./webhooks.md)** -- Envoyer des notifications d'événements à des systèmes externes
- **[Serveur MCP](./mcp.md)** -- Point de terminaison Model Context Protocol qui expose l'API aux assistants IA
- **[Champs personnalisés des personnes](./custom-fields.md)** -- Définitions de champs, valeurs de chaque personne, et filtrage des personnes et des listes selon ces champs
- **[Référence des points de terminaison](./endpoints/index.md)** -- Documentation REST complète de l'API pour tous les modules
