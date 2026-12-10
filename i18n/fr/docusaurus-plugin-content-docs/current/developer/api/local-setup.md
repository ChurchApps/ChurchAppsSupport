---
title: "Configuration locale de l'API"
description: "Configurez l'API ChurchApps en local : clonez le dépôt, configurez six bases de données MySQL de modules, initialisez le schéma et démarrez le serveur de développement avec rechargement à chaud."
---

# Configuration locale de l'API

<div class="article-intro">

Ce guide vous accompagne dans la configuration de l'API ChurchApps pour le développement local. Vous allez cloner le dépôt, configurer vos connexions à la base de données, initialiser le schéma et démarrer le serveur de développement avec rechargement à chaud.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez **Node.js 24+**, **Git** et **MySQL 8.0+** -- voir [Prérequis](../setup/prerequisites.md)
- Créez un utilisateur MySQL disposant du privilège de création de bases de données
- Consultez la référence des [Variables d'environnement](../setup/environment-variables.md) pour la configuration de l'API

</div>

## Configuration pas à pas

### 1. Cloner le dépôt

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. Installer les dépendances

Le projet utilise Yarn (un garde-fou bloque `npm install`) :

```bash
cd Api
yarn install
```

### 3. Configurer les variables d'environnement

```bash
cp .env.sample .env
```

Ouvrez `.env` et configurez vos chaînes de connexion MySQL. Chaque module a besoin de sa propre connexion à la base de données, au format suivant :

```
mysql://root:password@localhost:3306/dbname
```

Vous aurez besoin des chaînes de connexion des six bases de données de modules (membership, attendance, content, giving, messaging, doing).

### 4. Initialiser les bases de données

```bash
npm run initdb
```

Cette commande crée automatiquement les six bases de données et leurs tables.

:::tip
Vous pouvez initialiser la base de données d'un seul module avec `npm run initdb -- --module=membership` (ou `attendance`, `content`, `giving`, `messaging`, `doing`).
:::

### 5. Démarrer le serveur de développement

```bash
npm run dev
```

L'API démarre avec rechargement à chaud sur [http://localhost:8084](http://localhost:8084).

## Commandes principales

| Commande | Description |
|---------|-------------|
| `npm run dev` | Démarrer le serveur de développement avec rechargement à chaud (tsx watch) |
| `npm run build` | Nettoyer, compiler le TypeScript et copier les ressources |
| `npm run test` | Exécuter les tests avec le lanceur de tests intégré à Node (`node:test`) |
| `npm run test:watch` | Exécuter les tests en mode surveillance |
| `npm run test:coverage` | Exécuter les tests avec la couverture de code |
| `npm run lint` | Exécuter ESLint avec correction automatique (ESLint est le seul formateur) |

## Déploiement

L'environnement de préproduction a été retiré. L'API est déployée sur l'environnement de démonstration à chaque push sur `main`, et en production via le workflow manuel **Deploy Prod**, qui applique également les migrations de base de données en attente. Voir [Déploiement de l'API](../deployment/apis.md) pour plus de détails.

## Développement de bibliothèques locales

Si vous devez développer une bibliothèque partagée (`@churchapps/helpers` ou `@churchapps/apihelper`) en parallèle de l'API, compilez-la dans l'espace de travail [Packages](https://github.com/ChurchApps/Packages) et ajoutez un portail Yarn temporaire dans l'API :

```bash
# Dans l'espace de travail Packages
yarn build

# Dans le répertoire de l'API
yarn link ../Packages/helpers
# ... tests ...
yarn unlink ../Packages/helpers && yarn install
```

Cela vous permet de tester les modifications de la bibliothèque avec l'API sans publier sur npm. Voir [Bibliothèques partagées](../shared-libraries/index.md#local-development-against-a-consuming-app) pour plus de détails -- et ne committez jamais la résolution par portail que le lien écrit dans `package.json`.

## Articles connexes

- **[Base de données](./database.md)** -- Comprendre l'architecture avec une base de données par module
- **[Structure des modules](./module-structure.md)** -- Comment les contrôleurs, les dépôts et les modèles sont organisés
- **[Bibliothèques partagées](../shared-libraries/index.md)** -- Travailler avec `@churchapps/helpers` et `@churchapps/apihelper`
