---
title: "Points de terminaison de présence"
description: "Référence de l’API de présence dans B1 Admin et B1 Checkin : services, horaires de service, sessions, visites, enregistrement et sortie, effectifs et modèles d’étiquettes."
---

# Points de terminaison de présence

<div class="article-intro">

Le module Présence gère les services, les horaires de service, les sessions de présence, les visites et les sessions de visite, ainsi que les effectifs et les modèles d'étiquettes d'enregistrement. Il fournit l'infrastructure permettant de suivre qui a assisté à quel service ou à quelle réunion de groupe, prend en charge les flux d'enregistrement et de sortie (y compris l'envoi d'un texto aux adultes du foyer d'une personne enregistrée), et propose des rapports sur les tendances et les synthèses de présence. Les campus sont désormais gérés dans le module Membres ; les routes de campus de cette page sont en lecture seule.

</div>

**Chemin de base :** `/attendance`

## Campus

Chemin de base : `/attendance/campuses`

Déprécié et en lecture seule. Les campus sont désormais gérés dans le module Membres : créez, mettez à jour et supprimez-les via `/membership/campuses` (Settings.Edit), documenté sur la page [Points de terminaison Membership](./membership.md). Les deux routes ci-dessous lisent la copie figée de la liste des campus du module Présence, appelée à être supprimée ; les nouvelles intégrations devraient donc aussi lire les campus depuis `/membership/campuses`. `POST /attendance/campuses` et `DELETE /attendance/campuses/:id` n'existent plus.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister tous les campus de l'église |
| GET | `/:id` | JWT | — | Obtenir un campus par son ID |

## Services

Chemin de base : `/attendance/services`

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister tous les services (avec les informations de campus) |
| GET | `/:id` | JWT | — | Obtenir un service par son ID |
| GET | `/search?campusId=` | JWT | — | Rechercher des services par ID de campus |
| POST | `/` | JWT | Services.Edit | Créer ou mettre à jour des services |
| DELETE | `/:id` | JWT | Services.Edit | Supprimer un service |

### Exemple : rechercher des services par campus

```
GET /attendance/services/search?campusId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "svc-001",
    "churchId": "church-123",
    "campusId": "abc-123",
    "name": "Sunday Morning"
  }
]
```

## Horaires de service {#service-times}

Chemin de base : `/attendance/servicetimes`

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister tous les horaires de service. Filtrer avec `?serviceId=`. Ajouter `?include=groups` pour inclure les données de groupe. Chaque ligne comprend un booléen calculé `checkinOpen` (faux uniquement lorsque l'horaire de service dispose d'un calendrier d'enregistrement dont la fenêtre est actuellement fermée). La fenêtre est mesurée dans le fuseau horaire du campus du service, puis dans celui de l'église, puis dans celui du premier campus qui en dispose, et enfin `America/New_York` |
| GET | `/:id` | JWT | — | Obtenir un horaire de service par son ID |
| GET | `/search?campusId=&serviceId=` | JWT | — | Rechercher des horaires de service par campus et par service |
| GET | `/public/:churchId` | Public | — | Obtenir l'arborescence campus → service → horaire pour une église. Alimente l'élément `serviceTimes` du générateur de sites web |
| POST | `/` | JWT | Services.Edit | Créer ou mettre à jour des horaires de service. Champs de planning facultatifs : `dayOfWeek` (0 = dimanche … 6), `startTime` / `endTime` (`HH:mm`), `checkinOpenMinutes` (avant le début), `checkinCloseMinutes` (après la fin). L'enregistrement n'est limité dans le temps que lorsque `dayOfWeek` et `startTime` sont tous deux définis |
| DELETE | `/:id` | JWT | Services.Edit | Supprimer un horaire de service |

## Horaires de service des groupes

Chemin de base : `/attendance/groupservicetimes`

Associe des groupes à des horaires de service spécifiques.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister toutes les associations groupe-horaire de service. Filtrer avec `?groupId=` pour obtenir les associations avec les noms des services |
| GET | `/:id` | JWT | — | Obtenir une association groupe-horaire de service par son ID |
| POST | `/` | JWT | Services.Edit | Créer ou mettre à jour des associations groupe-horaire de service |
| DELETE | `/:id` | JWT | Services.Edit | Supprimer une association groupe-horaire de service |

## Enregistrements de présence

Chemin de base : `/attendance/attendancerecords`

Fournit des vues agrégées en lecture seule des données de présence, pour les rapports et l'affichage.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Charger les enregistrements de présence d'une personne. `?personId=` est requis |
| GET | `/my` | JWT | — | Limité à l'utilisateur : les enregistrements de présence du membre connecté pour les 12 derniers mois, les plus récents en premier. Renvoie `401` si l'utilisateur n'est pas lié à une personne. Alimente la section **Ma présence** de la page B1 Me |
| GET | `/tree` | JWT | — | Charger l'arborescence complète de présence (campus, services, horaires de service, groupes) |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | Charger les données de tendance de présence avec des filtres facultatifs |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | Charger la présence des groupes pour un service, une semaine donnée |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | Résumé de présence par groupe pour les sessions datées des `weeks` dernières semaines (13 par défaut, minimum 1) : `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`. `averageAttendance` correspond aux visites par session, arrondi à une décimale. Les groupes sans session dans cette période ne sont pas inclus |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | Pour chaque groupe affecté à l'horaire de service, renvoie `{ groupId, sessionId, attendanceCount }` pour cette date (`date` au format `YYYY-MM-DD` ; `sessionId` vaut null lorsque le groupe n'a pas de session). Alimente la boîte de dialogue **Qui doit encore saisir la présence** de B1Admin |
| GET | `/engagement?start=&end=` | JWT | Attendance.View et People.View | Résumé de l'engagement pour une plage de dates (`start`/`end` sont au format `YYYY-MM-DD`, bornes incluses), comparé à la période de même durée qui la précède. Renvoie `{ dates, people, groups, ministries, hasServing, households: { first, returned }, weeks }`. Les données de bénévolat (`ministries`, l'indicateur `volunteer` de chaque personne) ne sont remplies que si l'appelant dispose aussi de Plans.Edit ; sinon `hasServing` vaut `false` et `volunteer` vaut `null`. Une date absente ou invalide, ou une plage hors de 1 à 366 jours, renvoie `400` ; les autorisations manquantes renvoient `403`. Alimente l'onglet **Engagement** de B1Admin |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | Rechercher des enregistrements de présence avec des filtres (campus, service, horaire de service, groupe, plage de dates) |

### Exemple : tendance de présence

```
GET /attendance/attendancerecords/trend?serviceId=svc-001
Authorization: Bearer <token>
```

```json
[
  { "week": "2025-01-05", "count": 142 },
  { "week": "2025-01-12", "count": 156 },
  { "week": "2025-01-19", "count": 138 }
]
```

## Sessions

Chemin de base : `/attendance/sessions`

Les chefs de groupe peuvent créer et mettre à jour les sessions des groupes qu'ils dirigent, et les membres d'un groupe ainsi que ses chefs peuvent lister les sessions de ce groupe sans détenir d'autorisation de présence.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or group member | Lister toutes les sessions. Filtrer avec `?groupId=` (inclut les noms), ou avec `?serviceTimeId=&date=` pour un horaire de service à une date donnée (`date` au format `YYYY-MM-DD`, sinon `400` ; ignoré lorsque `groupId` est envoyé). Sans Attendance.View, l'appelant doit passer le `groupId` d'un groupe dont il est membre ou qu'il dirige |
| GET | `/:id` | JWT | Attendance.View | Obtenir une session par son ID |
| POST | `/` | JWT | Attendance.Edit or Group Leader | Créer ou mettre à jour des sessions. Les chefs de groupe peuvent enregistrer des sessions pour leurs propres groupes |
| DELETE | `/:id` | JWT | Attendance.Edit | Supprimer une session |

## Visites

Chemin de base : `/attendance/visits`

Gère les enregistrements de visite individuels (une personne présente à une date précise) et fournit le flux d'enregistrement à l'arrivée.

Une tablette B1Checkin enregistrée comme poste géré s'authentifie avec une clé de poste `b1s_` au lieu d'un JWT d'utilisateur (voir [Postes d'enregistrement gérés](../../architecture/check-ins.md#managed-check-in-stations)). Une clé de poste n'est acceptée que sur les routes de la borne qu'autorise son mode : `GET /checkin`, `/active`, `/code/:code` et `/availability`, ainsi que `POST /checkin` et `/checkout`. Les routes `/station`, `/move`, `/correct`, `/attendance/checkin/page` et `/broadcast` la refusent toujours.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Lister toutes les visites. Filtrer avec `?personId=` |
| GET | `/:id` | JWT | Attendance.View | Obtenir une visite par son ID. `404` lorsqu'elle n'existe pas |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Charger les données d'enregistrement de personnes à un service. Renvoie les visites avec leurs sessions de visite, à partir de la dernière date enregistrée |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Visites en cours (voir [ci-dessous](#current-visits)) qui n'ont pas été enregistrées à la sortie, pour une liste d'ID de personnes séparés par des virgules. Chaque visite comprend ses `visitSessions`, chacune avec sa `session`. `400` lorsque `peopleIds` est vide |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | Visites en cours (voir [ci-dessous](#current-visits)) qui n'ont pas été enregistrées à la sortie et portent le code de sécurité `code` (insensible à la casse), avec leurs `visitSessions` et leur `session`. Utilisé à la sortie pour retrouver toutes les personnes enregistrées sous un même code |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | Les adultes du foyer de la personne de la visite (membres du foyer dont le rôle n'est pas `Child`) : `[{ personId, name, mobilePhone }]`. Renvoie `[]` lorsque la visite n'est pas trouvée |
| POST | `/` | JWT | Attendance.Edit | Créer ou mettre à jour des visites |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | Envoyer les données d'enregistrement. Met à jour sur place les visites du foyer pour la journée, en ajoutant, modifiant et supprimant les sessions de visite pour correspondre à ce qui a été envoyé. Les visites déjà enregistrées à la sortie ne sont jamais modifiées. `attendance.recorded` n'est émis que pour une nouvelle présence. Renvoie `{ streaks, securityCode }` : `streaks` associe chaque ID de personne de `peopleIds` à son nombre de semaines consécutives de présence, jusqu'à cette semaine incluse, et `securityCode` est le code de 4 caractères de ce lot (un nouvel enregistrement conserve le code que ces personnes détiennent déjà aujourd'hui lorsque la requête le renvoie) |
| GET | `/availability?serviceId=` | JWT ou clé de poste | Attendance.Checkin ou Attendance.Edit | État des salles pour chaque groupe programmé aux horaires du service : `[{ id, closed, full }]`. `full` vaut true lorsque le groupe a une capacité et que les enregistrements actifs du jour, tous services confondus, l'atteignent. Le sélecteur de salles de la borne interroge cette route toutes les 30 secondes. `400` sans `serviceId` |
| GET | `/station?serviceId=&date=` | JWT | Attendance.View ou Attendance.Edit | Données de supervision en direct pour un service un jour donné (`date` est au format `YYYY-MM-DD`, par défaut aujourd'hui) : `{ rooms, times, visits, date, today }`. Chaque salle est `{ id, name, times, closed, capacity, total, volunteers, minVolunteers, volunteerRatio }`, où `total` et `volunteers` comptent les enregistrements actifs du jour dans ce groupe, tous services confondus. `visits` contient toutes les visites du service ce jour-là, sorties ou non, les plus récentes en premier, avec `id, personId, checkinTime, checkoutTime, checkedOutBy, checkinType` et leurs `visitSessions` ; les codes de sécurité ne sont jamais inclus. Alimente **Enregistrement en direct** de B1Admin. `400` sans `serviceId` ou avec une date mal formée |
| POST | `/correct` | JWT | Attendance.Edit | Modifie le type d'enregistrement d'une visite active du jour. Corps : `{ visitId, personId, from, to }`, où `from` et `to` sont des valeurs différentes de `member`, `guest` ou `volunteer` (une visite sans type compte comme `member`). Renvoie `{ corrected: true }`. `409` lorsque la visite n'est plus active ou que son type n'est pas `from` |
| POST | `/move` | JWT | Attendance.Edit | Déplace la session d'une visite active vers un autre groupe au même horaire de service. Corps : `{ personId, visitId, linkId, sessionId, groupId }` (`linkId` est l'identifiant de la visitSession). Applique le contrôle de capacité et de ratio uniquement pour la destination (les avertissements de ratio en mode alerte ne sont pas acquittés, de sorte qu'ils refusent le déplacement), puis réaffecte la visitSession à la session du jour du groupe de destination, en la créant si nécessaire. La visite et son code de sécurité ne changent pas. Renvoie `{ moved: true }`. `400` lorsque le groupe de destination n'est pas programmé à cet horaire de service ; `409` lorsque la visite n'existe plus, que la personne est déjà dans ce groupe, ou que le contrôle refuse le déplacement |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | Enregistre la sortie des visites. Corps : `{ visitIds, checkedOutBy?, checkedOutById? }`. Définit `checkoutTime` sur l'heure actuelle pour chaque visite et enregistre qui les a récupérées (une valeur `checkedOutBy` qui commence par `OVERRIDE: ` est tronquée à ses 210 premiers caractères et suivie de ` [station <apiKeyId>]` ou de ` [staff <userId>]`), émet un webhook `attendance.checkout` par visite, et renvoie les visites mises à jour. Un `visitIds` vide renvoie `[]`. `409` avec `{ error, notAuthorized: true }` lorsque `checkedOutBy` ou `checkedOutById` correspond à une personne que le foyer a marquée comme non autorisée à récupérer un enfant, et que `checkedOutBy` ne commence pas par `OVERRIDE: `; aucune sortie n'est enregistrée |
| DELETE | `/:id` | JWT | Attendance.Edit | Supprimer une visite |

### Exemple : flux d'enregistrement

**Étape 1 -- Charger les données d'enregistrement existantes :**

```
GET /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>
```

```json
[
  {
    "id": "visit-001",
    "personId": "person-1",
    "visitDate": "2025-01-19T00:00:00.000Z",
    "visitSessions": [
      {
        "id": "vs-001",
        "sessionId": "sess-001",
        "visitId": "visit-001",
        "session": {
          "id": "sess-001",
          "groupId": "group-001",
          "serviceTimeId": "st-001",
          "sessionDate": "2025-01-19T00:00:00.000Z"
        }
      }
    ]
  }
]
```

**Étape 2 -- Envoyer l'enregistrement :**

```
POST /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>

[
  {
    "personId": "person-1",
    "visitSessions": [
      {
        "session": { "serviceTimeId": "st-001", "groupId": "group-001" }
      }
    ]
  }
]
```

Si un horaire de service ciblé dispose d'un calendrier d'enregistrement et que sa fenêtre est fermée (mesurée dans le même ordre de fuseaux horaires, en privilégiant le campus, que pour `checkinOpen`), rien n'est enregistré et la réponse est `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`. Les dépassements de capacité et de ratio de bénévoles renvoient également un 409 (`error: "capacity"` ou `"ratio"`). Les sessions qu'une personne détient déjà aujourd'hui (renvoyées à chaque enregistrement) ne sont pas soumises au contrôle de fenêtre, ce qui permet à un foyer d'ajouter un horaire de service encore ouvert alors que la fenêtre d'un horaire précédent est fermée.

### Quelles visites comptent comme en cours {#current-visits}

« Aujourd'hui » dans les routes d'enregistrement correspond à la date civile où se tient le service (le fuseau horaire du campus, puis celui de l'église), et non à la date du serveur. Une visite encore ouverte compte aussi comme en cours pendant 12 heures après l'enregistrement, afin que les enfants puissent être récupérés à la sortie d'un événement qui se prolonge après minuit.

## Sessions de visite

Chemin de base : `/attendance/visitsessions`

Gère l'association entre les visites et les sessions (la session précise qu'une personne a fréquentée pendant une visite). Fournit aussi un point d'enregistrement rapide et un point de téléchargement ou d'export.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | Lister les sessions de visite. Filtrer avec `?sessionId=`. Les chefs de groupe peuvent consulter les sessions de visite de leurs propres groupes |
| GET | `/:id` | JWT | Attendance.View | Obtenir une session de visite par son ID |
| GET | `/download/:sessionId` | JWT | Attendance.View | Télécharger la présence pour une session (renvoie les noms des personnes avec leur statut présent ou absent) |
| POST | `/` | JWT | Attendance.Edit | Créer ou mettre à jour des sessions de visite |
| POST | `/log` | JWT | Attendance.Edit ou Group Leader | Enregistre rapidement la présence d'une personne à une session. N'ajoute rien lorsque la personne a déjà un enregistrement pour cette session sur l'une de ses visites du jour ; sinon crée la visite si nécessaire. Les chefs de groupe peuvent enregistrer la présence pour leurs propres groupes |
| DELETE | `/:id` | JWT | Attendance.Edit | Supprimer une session de visite par son ID |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit ou Group Leader | Retire une personne d'une session. Supprime chaque visitSession de la personne pour cette session (doublons compris) et toute visite qui ne contient plus aucune session. Les chefs de groupe peuvent retirer la présence pour leurs propres groupes |

### Exemple : enregistrement rapide de présence

```
POST /attendance/visitsessions/log
Authorization: Bearer <token>

{
  "personId": "person-001",
  "visitSessions": [
    { "sessionId": "sess-001" }
  ]
}
```

```json
{}
```

### Exemple : télécharger la présence d'une session

```
GET /attendance/visitsessions/download/sess-001
Authorization: Bearer <token>
```

```json
[
  {
    "id": "vs-001",
    "personId": "person-001",
    "visitId": "visit-001",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "John Smith",
    "status": "present"
  },
  {
    "id": "",
    "personId": "person-002",
    "visitId": "",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "Jane Doe",
    "status": "absent"
  }
]
```

## Enregistrement

Chemin de base : `/attendance/checkin`

Routes d'appui pour l'enregistrement : les paramètres de l'église dont une borne a besoin, et les textos envoyés aux adultes des personnes enregistrées. Les routes de textos sont appelées depuis **Enregistrement en direct** de B1Admin (appel du parent, diffusion d'urgence) ; la borne B1Checkin n'envoie plus de textos, et les clés de poste ne peuvent appeler que `GET /settings`. Les textos sont envoyés par le fournisseur de messagerie texte de l'église au téléphone mobile de chaque adulte du foyer de la personne (membres du foyer dont le rôle n'est pas `Child`). Les adultes sans téléphone mobile ou ayant refusé les textos sont ignorés, un numéro partagé par plusieurs adultes ne reçoit qu'un seul texto, et une requête atteint au plus 500 numéros. Chaque envoi est enregistré comme texto envoyé, avec des journaux de livraison par destinataire. Voir [Enregistrements](../../architecture/check-ins.md) pour le fonctionnement d'ensemble de l'enregistrement.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | Les paramètres de l'église dont une borne a besoin : `{ gradePromotionDate, checkinAnnouncement }`. `gradePromotionDate` vaut `null` et `checkinAnnouncement` vaut `""` lorsqu'ils ne sont pas définis |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | Envoyer un texto aux adultes du foyer d'une personne enregistrée. Corps : `{ visitId, message }` (`message` jusqu'à 480 caractères). Renvoie `{ sent, failed, skippedOptedOut, skippedNoPhone }`. `400` lorsqu'un champ manque, que le message est trop long ou que l'église n'a pas de fournisseur de messagerie texte ; `404` lorsque la visite n'est pas trouvée |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | Envoyer un texto aux adultes de toutes les personnes encore enregistrées à un service (visites d'aujourd'hui pour `serviceId` sans heure de sortie). Corps : `{ serviceId, message }` (`message` jusqu'à 480 caractères). Renvoie `{ sent, failed, skippedOptedOut, skippedNoPhone }`, avec `sent: 0` lorsque personne n'est enregistré. Limité à 10 diffusions par église et par heure (`429`) ; `400` pour les mêmes raisons que `/page` |

## Effectifs

Chemin de base : `/attendance/headcounts`

Effectifs saisis manuellement : un nombre de personnes pour un service, un horaire de service ou un groupe à une date donnée.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Lister les effectifs, les plus récents en premier. Filtrer avec `?serviceTimeId=` ou `?groupId=`. La liste non filtrée inclut aussi `serviceName` et `serviceTimeName` |
| GET | `/:id` | JWT | Attendance.View | Obtenir un effectif par son ID |
| POST | `/` | JWT | Attendance.Edit | Créer ou mettre à jour des effectifs (lot). Chaque élément exige `headcountDate`, une `value` entière égale ou supérieure à zéro, et au moins un de `serviceId`, `serviceTimeId` ou `groupId` (`campusId` est facultatif) ; sinon `400`. Les nouvelles lignes enregistrent l'appelant comme `enteredBy` |
| DELETE | `/:id` | JWT | Attendance.Edit | Supprimer un effectif |

## Modèles d'étiquettes

Chemin de base : `/attendance/labeltemplates`

Mises en page d'étiquettes d'enregistrement configurables. Chaque modèle possède un `name`, un `labelType`, une `width`, une `height`, un `content` et un indicateur `isDefault` ; une église ne peut avoir qu'un seul modèle par défaut pour chaque `labelType`.

| Méthode | Chemin | Authentification | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | Lister les modèles d'étiquettes de l'église, triés par nom |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | Obtenir un modèle d'étiquette par son ID |
| POST | `/` | JWT | Attendance.Edit | Créer ou mettre à jour des modèles d'étiquettes (lot). Enregistrer un modèle avec `isDefault` activé retire `isDefault` aux autres modèles de l'église pour le même `labelType` |
| DELETE | `/:id` | JWT | Attendance.Edit | Supprimer un modèle d'étiquette |

## Pages connexes

- [Enregistrements](../../architecture/check-ins.md) — Fonctionnement de l'enregistrement sur la borne, dans l'application membre et dans l'application d'administration
- [Points de terminaison Membership](./membership.md) — Personnes, groupes, rôles et gestion de l'église
- [Authentification et autorisations](./authentication.md) — Flux de connexion, JWT, modèle d'autorisations
- [Structure du module](../module-structure.md) — Organisation du code
