---
title: "Référence des points de terminaison"
description: "Trouvez les points d’accès de l’API ChurchApps par module, avec méthode, chemin, authentification et permission pour chaque route, et les conventions d’enregistrement par lot et d’erreurs avant d’appeler l’API."
---

# Référence des points de terminaison

<div class="article-intro">

Cette section documente tous les points de terminaison REST exposés par l'API ChurchApps. Chaque page de module répertorie tous les parcours avec sa méthode HTTP, son chemin, ses exigences d'authentification et ses permissions requises.

</div>

## URL de base

| Environnement | URL |
|-------------|-----|
| Développement local | `http://localhost:8084` |
| Production | `https://api.churchapps.org` |

La [Lessons API](./lessons.md) est un service distinct avec sa propre URL de base (`https://api.lessons.church`) ; elle accepte le même JWT.

## Conventions de requête

- **Content-Type :** Tous les corps de requête et de réponse utilisent `application/json`
- **Multi-tenant :** Chaque requête authentifiée est limitée à un `churchId` extrait du jeton JWT — vous ne passez pas `churchId` dans l'URL
- **Enregistrements par lot :** La plupart des endpoints `POST` acceptent un **tableau d'objets**. L'API insérera les nouveaux enregistrements (sans champ `id`) et mettra à jour les enregistrements existants (avec champ `id`) en un seul appel
- **IDs :** Les IDs d'entité sont des chaînes de 11 caractères générées par l'API (lettres, chiffres, `-` et `_`). Omettez `id` pour créer un enregistrement ; envoyez-le pour en mettre un à jour

### Exemple : Enregistrement par lot

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

Le premier objet est créé (nouveau) ; le deuxième est mis à jour (a `id`).

## Format de réponse

Les réponses réussies retournent du JSON — soit un objet unique, soit un tableau. Les réponses d'erreur utilisent les codes de statut HTTP standard :

| Code | Signification |
|------|---------|
| `200` | Succès |
| `400` | Mauvaise requête (erreurs de validation) |
| `401` | Non autorisé (jeton manquant/invalide ou permissions insuffisantes) |
| `404` | Non trouvé |
| `500` | Erreur serveur |

Les erreurs de validation retournent :

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## Comment lire les tableaux de points de terminaison

Chaque page de module organise les points de terminaison par contrôleur. Les tableaux utilisent ces colonnes :

| Colonne | Description |
|--------|-------------|
| **Method** | Méthode HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Path** | Chemin d'accès relatif au chemin de base du contrôleur |
| **Auth** | **JWT** = nécessite un jeton Bearer dans l'en-tête `Authorization` (un JWT de connexion, un jeton d'accès OAuth ou une [clé d'API](../api-keys.md)), **Public** = aucune authentification requise, **Internal** = route serveur à serveur protégée par une clé partagée au lieu d'un jeton utilisateur |
| **Permission** | Permission requise (par exemple `People.Edit`). `—` signifie tout utilisateur authentifié |
| **Description** | Ce que fait le point de terminaison |

La plupart des ressources suivent la même structure en quatre routes : `GET /` (lister tout), `GET /:id` (obtenir par ID), `POST /` (créer ou mettre à jour, par lot), et `DELETE /:id` (supprimer). Chaque route est déclarée dans son propre contrôleur, donc la permission peut varier d'une ressource à l'autre ; les pages de module listent chaque route avec la vérification qu'elle applique.

## Module Reporting

Le module Reporting fonctionne différemment des autres modules. Au lieu de ressources sauvegardées par base de données, il charge les définitions de rapport à partir des fichiers JSON fournis avec l'API et exécute leurs requêtes SQL paramétrées.

| Méthode | Chemin | Authentification | Permission | Description |
|---------|--------|------------------|------------|-------------|
| GET | `/reporting/reports/:keyName` | JWT | — | Charger une définition de rapport (nom d'affichage, paramètres, requêtes, sorties) par nom de clé. `keyName` ne peut contenir que des lettres, des chiffres, `_` et `-` (400 sinon). 404 lorsqu'aucun rapport ne porte cette clé |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | Exécuter un rapport et retourner `{ displayName, description, outputs, table }`, où `table` contient les lignes de résultat. 401 lorsque l'appelant n'a pas la permission du rapport, 404 lorsqu'aucun rapport ne porte cette clé |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | Exécuter le téléchargement de la présence aux groupes. Même forme de réponse, mais `table` contient une ligne par membre de groupe ou personne pointée dans le groupe (`displayName`, `groupName`, `personId`, `groupId`) avec une colonne `present` / `absent` par session datée (un nom de session répété reçoit le suffixe ` #2`) |

Les paramètres du rapport sont passés en tant que valeurs de chaîne de requête (par exemple `?startDate=2024-01-01&endDate=2024-12-31`) ; un paramètre omis est envoyé à la requête sous forme de chaîne vide. Le paramètre `churchId` est injecté automatiquement à partir du jeton JWT.

### Rapports disponibles

| Nom de clé | Rapport | Permission | Paramètres de requête |
|----------|--------|------------|------------------|
| `activeChurches` | Églises actives | Server.Admin | `startDate`, `appName` |
| `anniversaries` | Anniversaires par mois | People.View | `month`, `groupId` |
| `attendanceTrend` | Tendance de fréquentation | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | Anniversaires par mois | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | Présence aux groupes par jour | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | Tableau de bord des dons, hebdomadaire | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | Tableau de bord des dons, mensuel | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | Tableau de bord des dons, trimestriel | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | Résumé des dons | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | Présence aux groupes | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | Téléchargement de la présence aux groupes | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | Tendance du nombre de présents | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | Donateurs inactifs | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | Tableau de bord | Server.Admin | — |
| `usageTrends` | Tendances d'utilisation (n'est plus utilisé par B1 Admin) | Server.Admin | — |

## Points de terminaison de la plateforme

Ces routes se situent en dehors des préfixes de module. Elles décrivent le service lui-même et prennent en charge le serveur MCP.

| Méthode | Chemin | Authentification | Permission | Description |
|---------|--------|------------------|------------|-------------|
| GET | `/` | Public | — | Descripteur du service : `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | Liste des modules : `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | Contrôle de vie : `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | Indique si la configuration de base de données de chaque module est chargée : `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`. `status` vaut `healthy` avec un 200, ou `degraded` avec un 503 lorsqu'un module n'a pas sa configuration |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | Point de terminaison du [serveur MCP](../mcp.md) (réponses JSON, sans état de session). Le jeton Bearer peut être un JWT ou une clé d'API `cak_`. Sans jeton valide, il retourne 401 avec un en-tête `WWW-Authenticate` pointant vers les métadonnées de ressource protégée ci-dessous |
| GET | `/.well-known/oauth-protected-resource` | Public | — | Métadonnées de ressource protégée OAuth pour le serveur MCP : `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | Même document que ci-dessus, à l'URL suffixée par le chemin que les clients MCP essaient en premier |
| GET | `/.well-known/oauth-authorization-server` | Public | — | Métadonnées du serveur d'autorisation OAuth : émetteur, points de terminaison d'autorisation, de jeton et d'enregistrement, portées prises en charge, types de subvention et méthode PKCE. Voir [découverte OAuth](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | L'icône ChurchApps, mise en cache pendant un jour. Les écrans de connecteur MCP affichent le favicon de l'hôte à côté de ses outils |

## Index des modules

| Module | Chemin de base | Description |
|--------|-----------|-------------|
| [Authentification](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | Connexion, codes de connexion, authentification unique, connexion en deux étapes, OAuth, clés d'API, permissions |
| [Membership](./membership.md) | `/membership/*` | Personnes, ménages, groupes, listes, champs personnalisés, rôles, formulaires, paramètres, domaines, webhooks, journaux d'audit |
| [Attendance](./attendance.md) | `/attendance/*` | Services, horaires de service, sessions, visites, check-in et check-out, nombres de présents, modèles d'étiquettes |
| [Content](./content.md) | `/content/*` | Pages, sermons, événements, inscriptions, réservation de salles et de ressources, fichiers, galeries, stockage, Bible, streaming |
| [Giving](./giving.md) | `/giving/*` | Dons, fonds, campagnes et promesses de dons, passerelles de paiement, abonnements |
| [Messaging](./messaging.md) | `/messaging/*` | Conversations, notifications, rappels, notifications push web, SMS, modèles d'e-mails, appareils |
| [Doing](./doing.md) | `/doing/*` | Plans, assignations, tâches, workflows, écrans de signalétique |
| [Commons](./commons.md) | `/commons/*` | Chants et ressources de WorshipCommons, soumissions, rapports, modération |
| [Lessons API](./lessons.md) | Service distinct | Programmes, études, leçons, flux de lieux, playlists, classes, plannings |

Les routes de reporting et de la plateforme sont listées sur cette page, ci-dessus.
