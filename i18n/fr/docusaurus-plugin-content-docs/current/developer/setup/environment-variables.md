---
title: "Variables d'environnement"
description: "Configurez les fichiers .env des projets ChurchApps, choisissez l'API de démonstration partagée ou une API locale, et renseignez les variables pour B1 Admin, B1.church, B1 Checkin et d'autres."
---

# Variables d'environnement

<div class="article-intro">

Chaque projet ChurchApps utilise un fichier `.env` pour sa configuration locale. Chaque projet comprend un fichier exemple que vous copiez puis personnalisez. Cette page présente les variables d'environnement des API, des applications web et des applications mobiles, y compris la façon de choisir entre la cible de démonstration et la cible locale.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez les [prérequis](./prerequisites.md) de votre projet
- Clonez le dépôt du projet sur lequel vous souhaitez travailler
- Consultez l'[aperçu du projet](./project-overview.md) pour savoir quels modules d'API votre projet nécessite

</div>

## Principe général

1. Recherchez `dotenv.sample.txt` ou `.env.sample` à la racine du projet.
2. Copiez-le sous le nom `.env`.
3. Modifiez les valeurs selon vos besoins.

```bash
# Exemple pour un projet avec .env.sample
cp .env.sample .env

# Exemple pour un projet avec dotenv.sample.txt
cp dotenv.sample.txt .env
```

:::warning
**Ne versionnez jamais les fichiers `.env`.** Ils contiennent des secrets tels que les identifiants de base de données, les clés d'API et les secrets JWT. Tous les projets ChurchApps incluent `.env` dans `.gitignore`, mais vérifiez toujours avant de faire un commit.
:::

## Choisir une cible d'API

La décision la plus importante concerne l'adresse vers laquelle votre frontend envoie ses appels d'API. Vous avez deux options :

### Option 1 : API de démonstration (recommandée pour le développement frontend)

Utilisez l'environnement de démonstration partagé. Aucune API locale ni configuration de base de données n'est nécessaire. Il exécute le dernier code de `main`, et ses données d'exemple sont réinitialisées chaque nuit.

```bash
# Modèle d'URL de base
https://api.demo.churchapps.org/{module}

# Exemples d'URL de modules
https://api.demo.churchapps.org/membership
https://api.demo.churchapps.org/attendance
https://api.demo.churchapps.org/content
https://api.demo.churchapps.org/giving
https://api.demo.churchapps.org/messaging
https://api.demo.churchapps.org/doing
```

:::warning
L'environnement de préproduction (`api.staging.churchapps.org`, `api.staging.lessons.church` et les hôtes associés) a été retiré. Certains fichiers `.env` d'exemple peuvent encore contenir des URL de préproduction ; remplacez-les par les valeurs de démonstration ou locales indiquées sur cette page. Il n'existe pas d'API Lessons partagée hors production. Si vous en avez besoin, exécutez [LessonsApi](https://github.com/ChurchApps/LessonsApi) en local (il écoute sur le port `8090`).
:::

### Option 2 : API locale

Exécutez le projet Api sur votre machine. Il crée sa propre base de données SQLite, il n'y a donc rien d'autre à installer. Consultez le guide [configuration locale de l'API](../api/local-setup.md).

```bash
# Modèle d'URL de base
http://localhost:8084/{module}

# Exemples d'URL de modules
http://localhost:8084/membership
http://localhost:8084/attendance
http://localhost:8084/content
http://localhost:8084/giving
http://localhost:8084/messaging
http://localhost:8084/doing
```

---

## Variables d'environnement de l'API

Le projet principal **Api** fonctionne en local sans aucune configuration. `.env.sample` liste les paramètres facultatifs. `yarn dev` ne lit pas de fichier `.env` ; exportez donc ceux dont vous avez besoin dans votre shell avant de le démarrer. Voici les variables clés :

### Paramètres communs

| Variable | Description | Exemple |
|----------|-------------|---------|
| `SERVER_PORT` | Port HTTP du serveur de développement local | `8084` |
| `CORS_ORIGIN` | Origines CORS autorisées (`*` pour le développement local) | `*` |

L'API génère sa clé secrète JWT et sa clé de chiffrement au premier démarrage, et les conserve avec ses données. Les fichiers téléversés sont stockés sur le disque.

### Stockage de la base de données {#database-storage}

La base de données ne nécessite aucun paramètre pour le développement local. Les fichiers se trouvent dans `.storage/development` à l'intérieur du dossier Api (voir [Base de données](../api/database.md)).

Sur un serveur que vous hébergez vous-même, ces variables déterminent l'emplacement des données :

| Variable | Description | Exemple |
|----------|-------------|---------|
| `API_SQLITE_HOME` | Dossier des fichiers de base de données | `/data` |
| `API_KEYS_DIR` | Dossier des clés générées | `/keys` |

Ne définissez pas ces deux variables pour `yarn dev`, qui refuse de démarrer avec elles.

:::warning
MySQL n'est plus pris en charge. L'API ne démarre pas tant que `DATABASE_URL`, une variable `*_CONNECTION_STRING` ou une variable commençant par `MYSQL_` est définie.
:::

### Paramètres WebSocket

| Variable | Description | Exemple |
|----------|-------------|---------|
| `SOCKET_URL` | URL WebSocket à laquelle les clients se connectent | `ws://localhost:8084` |

Les connexions WebSocket partagent le port HTTP. Les applications web recherchent encore un WebSocket local sur le port `8087` ; donc, lorsque vous en lancez une sur une API locale, pointez-la vers `8084`, sinon le chat et les autres fonctionnalités en direct ne se connecteront pas :

```bash
# B1Admin (with REACT_APP_STAGE=dev)
REACT_APP_MESSAGING_API_SOCKET=ws://localhost:8084

# B1App
NEXT_PUBLIC_MESSAGING_API_SOCKET=ws://localhost:8084
```

---

## Variables d'environnement des applications web

### B1Admin (React + Vite)

Fichier exemple : `.env.sample`

| Variable | Description | Exemple (démonstration) |
|----------|-------------|-------------------------|
| `REACT_APP_STAGE` | Nom de l'environnement | `demo` |
| `PORT` | Port du serveur de développement | `3101` |
| `REACT_APP_API_BASE` | URL de base unique pour toutes les API ChurchApps (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` sont ajoutés automatiquement) | `https://api.demo.churchapps.org` |
| `REACT_APP_CONTENT_ROOT` | URL de diffusion du contenu | `https://democontent.churchapps.org` |
| `REACT_APP_GOOGLE_ANALYTICS` | Identifiant Google Analytics (facultatif) | `UA-123456789-1` |

Pour le développement avec une API locale, pointez l'URL de base vers votre pile locale :

```bash
REACT_APP_API_BASE=http://localhost:8084
```

### B1App (Next.js)

Fichier exemple : `.env.sample`

| Variable | Description | Exemple (démonstration) |
|----------|-------------|-------------------------|
| `NEXT_PUBLIC_API_BASE` | URL de base unique pour toutes les API ChurchApps (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting` sont ajoutés automatiquement) | `https://api.demo.churchapps.org` |
| `NEXT_PUBLIC_CONTENT_ROOT` | URL de diffusion du contenu | `https://democontent.churchapps.org` |
| `NEXT_PUBLIC_GOOGLE_ANALYTICS` | Identifiant Google Analytics (facultatif) | `UA-123456789-1` |

:::info
Next.js exige le préfixe `NEXT_PUBLIC_` pour toute variable d'environnement qui doit être disponible dans le navigateur. Les variables réservées au serveur n'ont pas besoin de ce préfixe.
:::

### LessonsApp (Next.js)

Fichier exemple : `dotenv.sample.txt`

| Variable | Description | Exemple (LessonsApi locale) |
|----------|-------------|-----------------------------|
| `STAGE` | Étape de l'environnement (à laisser non définie ou à `dev` pour le développement local) | `dev` |
| `NEXT_PUBLIC_LESSONS_API` | URL de l'API Lessons | `http://localhost:8090` |
| `NEXT_PUBLIC_CONTENT_ROOT` | URL de diffusion du contenu | `http://localhost:8090/content` |
| `NEXT_PUBLIC_API_BASE` | URL de base de l'API ChurchApps utilisée pour la connexion (prise en compte uniquement si `STAGE` n'est pas défini ou vaut `dev`) | `https://api.demo.churchapps.org` |

---

## Variables d'environnement des applications mobiles

### B1Checkin (React Native / Expo) {#b1checkin-react-native--expo}

Fichier exemple : `dotenv.sample.txt`

| Variable | Description | Exemple |
|----------|-------------|---------|
| `EXPO_PUBLIC_STAGE` | Détermine le jeu d'API auquel l'application se connecte : `dev` (API locale à `http://127.0.0.1:8084`), `staging`, `selfhost`, ou vide pour la production | `dev` |
| `EXPO_PUBLIC_API_ROOT` | `selfhost` uniquement : adresse de base de votre API | `https://church.example.org/api` |
| `EXPO_PUBLIC_CONTENT_ROOT` | `selfhost` uniquement : adresse de base des fichiers téléversés | `https://church.example.org/api/content` |
| `EXPO_PUBLIC_APP_ROOT` | `selfhost` uniquement : adresse du site B1App de l'église | `https://church.example.org` |

B1Checkin utilise uniquement les modules d'API Membership et Attendance, ainsi que l'URL de diffusion du contenu. Leurs adresses pour chaque étape sont définies dans `src/helpers/EnvironmentHelper.ts`. Une adresse de serveur saisie sur la tablette (`src/helpers/ServerHelper.ts`) remplace l'étape.

:::info
Expo n'intègre dans le bundle de l'application que les variables préfixées par `EXPO_PUBLIC_`. Redémarrez le serveur de développement avec `yarn start --clear` après avoir modifié `.env`.
:::

---

## Référence rapide : emplacements des fichiers exemples

| Projet | Fichier exemple |
|--------|-----------------|
| Api | `.env.sample` |
| B1Admin | `.env.sample` |
| B1App | `.env.sample` |
| B1Checkin | `dotenv.sample.txt` |
| LessonsApp | `dotenv.sample.txt` |
| AskApi | `dotenv.sample.txt` |
