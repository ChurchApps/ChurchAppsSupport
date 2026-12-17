---
title: "Base de données"
description: "Découvrez comment l'API ChurchApps stocke les données dans SQLite : un répertoire partagé plus un fichier par église, comment les fichiers sont mis à niveau et comment les dépôts les interrogent."
---

# Base de données

<div class="article-intro">

L'API ChurchApps stocke tout dans **SQLite**. Un répertoire partagé contient les comptes et la liste des églises, et chaque église possède son propre fichier de base de données. Le développement local, les installations auto-hébergées, le site de démonstration et la production fonctionnent tous ainsi. Aucun serveur de base de données n'est à installer.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Installez **Node.js 24** -- voir [Prérequis](../setup/prerequisites.md). SQLite est intégré à Node, il n'y a donc rien d'autre à installer
- Configurez l'API -- voir [Configuration locale de l'API](./local-setup.md)

</div>

:::info
Avant décembre 2026, l'API utilisait une base MySQL par module. MySQL n'est plus pris en charge : les paramètres `*_CONNECTION_STRING`, `tools/migrations/` et les commandes `yarn migrate` ont disparu.
:::

## Vue d'ensemble de l'architecture

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

Dans le fichier d'une église, le nom de chaque table commence par son module :

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### Décisions de conception clés

- **Un fichier par église** -- Les données d'une église sont placées dans un fichier nommé d'après son identifiant d'église. Chaque table possède aussi une colonne `churchId`, et le fichier refuse les lignes appartenant à une autre église.
- **Un répertoire partagé** -- `shared.sqlite` contient ce qui doit être trouvé avant le choix d'une église, ou ce qui n'appartient à aucune église en particulier : utilisateurs et leurs liens avec les églises, églises, enregistrements de connexion et OAuth, routes de domaines et sous-domaines publics, catalogues bibliques et de cantiques, et le [Content Commons](../architecture/commons.md).
- **Propriété exclusive par module** -- Les tables d'un module ne sont lues et écrites que par le code de ce module. Lorsqu'un autre module a besoin de ces données, il appelle la passerelle du module propriétaire plutôt que d'interroger directement les tables -- voir [Communication inter-modules](./module-structure.md#cross-module-communication).
- **Motif dépôt (repository) sans ORM** -- Tous les accès aux données passent par des classes de dépôt qui construisent du SQL typé avec le générateur de requêtes Kysely.

### Comment une requête atteint son fichier {#how-a-query-reaches-its-file}

Les dépôts utilisent le nom de table simple (`people`, et non `membership_people`). La méthode `getDb()` du module renvoie une instance Kysely de `KyselyPool`, qui envoie la requête soit au répertoire partagé, soit au fichier de l'église courante, et ajoute au passage le préfixe du module.

Les dépôts écrivent encore du SQL de style MySQL, que l'API traduit en SQLite avant de l'exécuter. Lancez `yarn test:sqlite` puis `yarn test` après avoir modifié une requête, en particulier une requête contenant du SQL brut.

En production et en démonstration, l'API s'exécute sur AWS Lambda et un serveur de travail privé gère les fichiers. En local et sur un serveur auto-hébergé, un seul processus Node fait tout.

## Configurer les données locales {#set-up-local-data}

`yarn dev` crée une base de données vide dans `.storage/development` la première fois qu'il est lancé. Ces commandes la gèrent. Arrêtez d'abord le serveur de développement :

| Commande | Ce qu'elle fait |
|---------|--------------|
| `yarn initdb` | Crée les fichiers locaux, ou les met à niveau, sans démarrer le serveur |
| `yarn populateDemo` | Ajoute des exemples de données à un répertoire de développement vide |
| `yarn reset-demo` | Met les données actuelles de côté et repart à zéro avec de nouvelles données d'exemple |

`yarn reset-demo` ne supprime rien. Il renomme l'ancien dossier en `.storage/development.previous-<timestamp>`.

:::warning
Gardez le dossier entier ensemble, y compris ses clés. Un seul processus de l'API peut l'ouvrir à la fois.
:::

## Modifications du schéma {#schema-changes}

Il n'existe aucune commande de migration à lancer. L'API met elle-même les fichiers à jour :

- Le répertoire partagé est mis à niveau au démarrage de l'API.
- Le fichier d'une église est mis à niveau avant que l'API ne serve cette église.

Chaque mise à niveau s'exécute dans une transaction et est enregistrée dans le fichier ; l'API sauvegarde d'abord une copie du fichier d'une église. Si une mise à niveau échoue, les données d'origine restent en place.

Le changement à effectuer dépend de la table :

| Modification | Fichier dans le dépôt Api |
|--------|------|
| Tables dans le fichier d'une église | Ajoutez une entrée à `schemaMigrations` dans `deploy/church-store/lifecycle.cjs` |
| Tables dans le répertoire partagé | Ajoutez une étape dans `tools/shared-trial/schema.mjs` |
| Types TypeScript | Le fichier `src/modules/<module>/db/DatabaseTypes.ts` du module |

Ne modifiez jamais une étape, ni une disposition de référence, déjà publiée. Lisez [Déployer une modification de schéma d'église](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md) avant d'en écrire une. Ce document couvre le format des entrées, les tests, et la manière de renommer ou de convertir une colonne en toute sécurité.

## Motif d'accès aux données

Les dépôts construisent des requêtes avec le générateur de requêtes Kysely contre le schéma de base de données typé du module, obtenu via la fonction `getDb()` du module. Une méthode de dépôt typique ressemble à ceci :

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

Les dépôts sont obtenus via `RepoManager` :

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
Incluez toujours `churchId` dans vos requêtes pour maintenir l'isolation multi-tenant. Ne faites jamais de requête à travers les tenants sauf si vous avez une raison spécifique et autorisée de le faire.
:::

## Références inter-modules

Il n'existe aucune clé étrangère ni aucune jointure SQL entre les frontières des modules, même si les modules d'une église partagent un fichier. Un enregistrement lié aux données d'un autre module stocke l'id de cet enregistrement -- par exemple, un don dans le module giving porte le `personId` d'une personne du module membership -- et toute composition inter-modules se fait dans le code applicatif.

Cette contrainte rend les frontières de module réelles : le schéma de chaque module peut évoluer sans avoir à démêler des tables partagées ni des requêtes inter-modules.

## Articles connexes

- **[Structure des modules](./module-structure.md)** -- Comment les contrôleurs et les dépôts sont organisés au sein de chaque module
- **[Configuration locale de l'API](./local-setup.md)** -- Guide de configuration complet, étape par étape
- **[Auto-hébergement avec Docker](../deployment/docker.md#data-backups-and-file-storage)** -- Sauvegarder et restaurer les fichiers sur votre propre serveur
