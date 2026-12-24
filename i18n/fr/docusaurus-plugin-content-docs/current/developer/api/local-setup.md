---
title: "Configuration locale de l'API"
description: "Configurez l'API ChurchApps en local : clonez le dépôt, installez les dépendances, démarrez le serveur de développement avec rechargement à chaud et stockage SQLite intégré, puis chargez des données d'exemple."
---

# Configuration locale de l'API

<div class="article-intro">

Ce guide vous accompagne dans la configuration de l'API ChurchApps pour le développement local. Vous allez cloner le dépôt, installer ses dépendances et démarrer le serveur de développement avec rechargement à chaud. L'API crée sa propre base de données SQLite ; il n'y a donc aucun serveur de base de données à installer.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez **Node.js 24+** et **Git** -- voir [Prérequis](../setup/prerequisites.md)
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
corepack enable
yarn install
```

### 3. Démarrer le serveur de développement {#3-start-the-dev-server}

```bash
yarn dev
```

L'API démarre avec rechargement à chaud sur [http://localhost:8084](http://localhost:8084). Au premier lancement, elle crée des fichiers SQLite vides et ses propres clés dans `.storage/development`. Aucun fichier `.env` ni identifiant AWS n'est nécessaire.

### 4. Charger des données d'exemple (facultatif) {#4-load-sample-data-optional}

Arrêtez le serveur de développement, puis exécutez :

```bash
yarn reset-demo
yarn dev
```

Cette commande crée trois églises d'exemple. Connectez-vous avec `demo@b1.church` et le mot de passe `password`. Vos données locales précédentes sont conservées dans un dossier horodaté à côté du nouveau.

:::warning
Ces comptes sont réservés à un usage local. N'exposez jamais le serveur de développement sur Internet.
:::

### 5. Ajouter des paramètres facultatifs {#5-add-optional-settings}

`yarn dev` ne lit pas de fichier `.env`. Pour essayer une fonctionnalité qui nécessite une clé (par exemple `YOUTUBE_API_KEY`), exportez la variable dans votre shell avant de démarrer le serveur. `.env.sample` liste les paramètres disponibles. Les paramètres de base de données hérités d'une ancienne installation, comme `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL` ou toute variable commençant par `MYSQL_`, empêchent l'API de démarrer ; supprimez-les de votre shell.

## Commandes principales

| Commande | Description |
|---------|-------------|
| `yarn dev` | Démarrer le serveur de développement avec rechargement à chaud (tsx watch) |
| `yarn initdb` | Créer ou mettre à niveau les fichiers de base de données locaux sans démarrer le serveur |
| `yarn populateDemo` | Ajouter des données d'exemple à un répertoire de développement vide |
| `yarn reset-demo` | Mettre les données actuelles de côté et repartir à zéro avec des données d'exemple |
| `yarn build` | Nettoyer, compiler le TypeScript et copier les ressources |
| `yarn test` | Exécuter les tests avec le lanceur de tests intégré à Node (`node:test`) |
| `yarn test:sqlite` | Vérifier les routes de l'API contre un serveur temporaire et des données d'exemple |
| `yarn test:watch` | Exécuter les tests en mode surveillance |
| `yarn test:coverage` | Exécuter les tests avec la couverture de code |
| `yarn lint` | Exécuter ESLint avec correction automatique (ESLint est le seul formateur) |

Arrêtez le serveur de développement avant d'exécuter une commande qui ouvre les mêmes données. Un seul processus peut les utiliser à la fois.

## Obtenir un jeton pour les outils en ligne de commande {#cli-token}

Pour appeler l'API hébergée depuis un script ou un terminal, le dépôt Api contient un utilitaire autonome qui vous connecte via le navigateur et affiche un jeton d'accès. Il nécessite Node 20 ou une version ultérieure, et aucun paquet.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

Indiquez les [portées](./api-keys.md#scopes) dont votre outil a besoin, ou passez `--full-access` pour tout ce que vous pouvez faire dans cette église. Ajoutez `--no-browser` pour afficher le lien de connexion au lieu de l'ouvrir. Le jeton est un secret : ne l'écrivez ni dans un journal ni dans un fichier. Pour un processus sans surveillance, utilisez plutôt une [clé API](./api-keys.md).

## Déploiement

L'environnement de préproduction a été retiré. L'API est déployée sur l'environnement de démonstration à chaque push sur `main`, et en production via le workflow manuel **Deploy Prod**. Les deux mettent d'abord à jour les workers de base de données lorsqu'une version modifie le schéma. Voir [Déploiement de l'API](../deployment/apis.md) pour plus de détails.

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

- **[Base de données](./database.md)** -- Le répertoire partagé, les fichiers des églises et les modifications de schéma
- **[Structure des modules](./module-structure.md)** -- Comment les contrôleurs, les dépôts et les modèles sont organisés
- **[Bibliothèques partagées](../shared-libraries/index.md)** -- Travailler avec `@churchapps/helpers` et `@churchapps/apihelper`
