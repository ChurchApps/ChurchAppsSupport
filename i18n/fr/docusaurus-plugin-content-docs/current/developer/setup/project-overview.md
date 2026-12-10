---
title: "Vue d'ensemble du projet"
description: "Parcourez chaque dépôt ChurchApps par catégorie, avec les frameworks, les ports de développement, les bases de données et la façon dont les paquets @churchapps partagés relient les projets, dans la documentation de configuration pour développeurs."
---

# Vue d'ensemble du projet

<div class="article-intro">

ChurchApps compte environ 20 dépôts indépendants, publiés sous l'organisation GitHub [ChurchApps](https://github.com/ChurchApps). Cette page fournit un inventaire complet de tous les projets, classés par catégorie, avec leurs frameworks, leurs ports et leurs relations.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez les [prérequis](./prerequisites.md) de la catégorie de projets sur laquelle vous souhaitez travailler

</div>

## APIs backend

Toutes les API sont construites avec Node.js, Express et TypeScript, et sont déployées sur AWS Lambda à l'aide d'un modèle CloudFormation et d'un script de déploiement.

| Projet | Rôle | Port de développement | Base de données |
|---------|---------|----------|----------|
| **[Api](https://github.com/ChurchApps/Api)** | Monolithe modulaire principal couvrant l'adhésion, la présence, le contenu, les dons, la messagerie et les tâches | 8084 | Une base MySQL distincte par module (6 au total) |
| **[LessonsApi](https://github.com/ChurchApps/LessonsApi)** | Backend de Lessons.church | -- | Une seule base MySQL `lessons` |
| **[AskApi](https://github.com/ChurchApps/AskApi)** | Outil de requêtes IA propulsé par OpenAI | -- | -- |

:::info
Le projet principal **Api** est un monolithe modulaire. Chaque module (adhésion, présence, contenu, dons, messagerie, tâches) possède sa propre base de données et est accessible à un sous-chemin comme `/membership` ou `/giving`. En production, ils sont exposés comme des fonctions Lambda distinctes derrière API Gateway.
:::

## Applications web

| Projet | Framework | Port de développement | Rôle |
|---------|-----------|----------|---------|
| **[B1Admin](https://github.com/ChurchApps/B1Admin)** | React 19 + Vite + MUI 7 | 3101 | Tableau de bord d'administration d'église |
| **[B1App](https://github.com/ChurchApps/B1App)** | Next.js 16 + React 19 + MUI 7 | 3301 | Application publique pour les membres de l'église |
| **[LessonsApp](https://github.com/ChurchApps/LessonsApp)** | Next.js 16 | 3501 | Frontend de Lessons.church |
| **[B1Transfer](https://github.com/ChurchApps/B1Transfer)** | React + Vite | -- | Utilitaire d'import/export de données |
| **[BrochureSites](https://github.com/ChurchApps/BrochureSites)** | Statique | -- | Sites web de brochures statiques pour églises |

## Applications mobiles

Toutes les applications mobiles utilisent React Native avec Expo.

| Projet | Rôle | Versions clés |
|---------|---------|--------------|
| **[B1Checkin](https://github.com/ChurchApps/B1Checkin)** | Application de borne d'enregistrement | Expo |
| **[LessonsScreen](https://github.com/ChurchApps/LessonsScreen)** | Affichage de leçons pour Android TV | Expo |
| **[FreePlay](https://github.com/ChurchApps/FreePlay)** | Lecture de contenu (y compris pour les systèmes d'exploitation TV) | Expo |
| **[FreeShowRemote](https://github.com/ChurchApps/FreeShowRemote)** | Télécommande mobile pour FreeShow | Expo |

## Bureau

| Projet | Pile | Rôle |
|---------|---------|---------|
| **[FreeShow](https://github.com/ChurchApps/FreeShow)** | Electron 37 + Svelte 3 + Vite | Logiciel de présentation et de culte |

## Bibliothèques partagées

Le code partagé est publié sur npm sous la portée `@churchapps` et utilisé comme dépendances npm classiques par les projets ci-dessus. Tous les paquets partagés se trouvent dans un seul dépôt -- [Packages](https://github.com/ChurchApps/Packages) -- géré comme un workspace Yarn et publié avec changesets.

| Paquet | Rôle | Utilisé par |
|---------|---------|---------|
| `@churchapps/helpers` | Utilitaires de base et interfaces TypeScript partagées (DateHelper, ApiHelper, CurrencyHelper, etc.) | Tous les projets |
| `@churchapps/apihelper` | Utilitaires de serveur Express (authentification, contrôleurs de base, accès aux bases de données, intégrations AWS) | Toutes les API |
| `@churchapps/apphelper` | Bibliothèque de composants React avec des sous-modules pour la connexion, les dons, les formulaires, le markdown et la création de sites web | Toutes les applications web |
| `@churchapps/content-providers` | Abstraction des fournisseurs de contenu tiers (Lessons.church, Planning Center, Dropbox, et d'autres) | Api, B1Admin, B1App, FreePlay |
| `@churchapps/integration-sdk` | Boîte à outils d'intégration B1.church : webhooks, client REST, OAuth | Développeurs d'intégrations externes |
| `@churchapps/texting` | Abstraction des fournisseurs de SMS | Api |

Voir [Bibliothèques partagées](../shared-libraries/index.md) pour la configuration du workspace et le flux de publication.

## Relations entre projets

```
Applications frontend      Bibliothèques partagées    APIs backend
--------------             ----------------           ------------
B1Admin      ──────┐
B1App        ──────┤       @churchapps/helpers ◄───── Api
LessonsApp   ──────┼──►    @churchapps/apphelper      LessonsApi
FreeShow     ──────┘                                   AskApi
                           @churchapps/apihelper ◄────┘
```

Toutes les applications frontend dépendent de `@churchapps/helpers`. Les applications web dépendent en plus des paquets `@churchapps/apphelper`. Toutes les API backend dépendent à la fois de `@churchapps/helpers` et de `@churchapps/apihelper`.

## Étapes suivantes

- **[Variables d'environnement](./environment-variables.md)** -- Configurez vos fichiers `.env` pour vous connecter aux API
- **[Configuration locale de l'API](../api/local-setup.md)** -- Configurez l'API backend en local
