---
title: "Points de terminaison de contenu"
description: "Référence de l’API Content de ChurchApps : pages de site web, articles de blog, sermons, événements, inscriptions, réservation de salles et de ressources, fichiers, stockage, recherches bibliques et chansons."
---

# Points de terminaison de contenu

<div class="article-intro">

Le module Contenu gère les pages de site web, les sections, les éléments, les blocs, les articles de blog, les redirections, les sermons, les listes de lecture, les services de diffusion en continu, les événements, les RSVP, les inscriptions aux événements et leurs paiements, les réservations de salles et de ressources avec leur flux d'approbation, les calendriers sélectionnés, les fichiers, les fournisseurs de stockage apportés par l'église, les galeries, les traductions de la Bible et les recherches de versets, les chansons, les arrangements, les styles globaux, les photos d'archive et les paramètres. C'est le plus grand module de l'API. Il alimente le CMS, les fonctions multimédias et de diffusion, le calendrier et les inscriptions aux événements, la planification du culte et les fonctionnalités bibliques de toutes les applications ChurchApps.

</div>

**Chemin de base :** `/content`

## Pages

Chemin de base : `/content/pages`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:churchId/tree?url=&id=` | Public | — | Charger l'arborescence complète de la page (sections, éléments, blocs) par URL ou par ID. Supprime les ID internes lorsque la page est récupérée par URL. Les récupérations par URL appliquent `pages.visibility` : une page restreinte renvoie `{ restricted: true, visibility }`, sauf si le JWT (facultatif) satisfait la condition |
| GET | `/public/:churchId` | Public | — | Lister les pages publiques (`url`, `title`, `metaDescription`) ; uniquement `visibility = everyone` |
| GET | `/:id` | JWT | — | Obtenir une page par son ID |
| GET | `/` | JWT | — | Lister toutes les pages de l'église |
| POST | `/duplicate/:id` | JWT | Content.Edit | Dupliquer une page avec toutes ses sections et tous ses éléments |
| POST | `/temp/ai` | JWT | Content.Edit | Enregistrer une page générée par l'IA (page, sections et éléments en un seul appel) |
| POST | `/importTree` | JWT | Content.Edit | Créer une page à partir d'une arborescence imbriquée (`title`, `url`, `sections[].elements[]…`). Insère toujours sous l'église de l'appelant ; les ID du corps sont ignorés. Les lignes doivent inclure leurs enfants `column`. Maximum 30 sections / 500 éléments |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des pages (par lot) |
| POST | `/:id/publish` | JWT | Content.Edit | Publier une page : enregistre un instantané de ses sections et éléments actuels. Les requêtes publiques de l'arborescence servent alors cet instantané, tandis que les éditeurs continuent de voir la copie de travail. Renvoie `{ publishedAt }`. `404` si la page n'existe pas |
| POST | `/:id/discard` | JWT | Content.Edit | Abandonner les modifications non publiées : remplace les sections et éléments de travail de la page par l'instantané publié. Renvoie `{ success: true }`. `400` si la page n'a pas de version publiée |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer une page |
| DELETE | `/:id/published` | JWT | Content.Edit | Retirer l'instantané publié d'une page (efface `publishedAt`), afin que les requêtes publiques de l'arborescence servent de nouveau la copie de travail |

### Exemple : charger l'arborescence d'une page

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## Sections

Chemin de base : `/content/sections`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir une section par son ID |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | Dupliquer une section ou la convertir en bloc réutilisable |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des sections (par lot). Met à jour automatiquement l'ordre de tri |
| POST | `/tree` | JWT | Content.Edit | Créer une section avec son arborescence complète d'éléments imbriqués en un seul appel. Corps : `{ section }`, où `section` porte un `pageId` ou un `blockId` ainsi que des `elements[]` imbriqués. Insère toujours de nouvelles lignes sous l'église de l'appelant ; les ID du corps sont ignorés. Renvoie la section enregistrée et met à jour automatiquement l'ordre de tri. `400` avec `errors[]` lorsque `pageId` et `blockId` manquent tous les deux, qu'une valeur `answersJSON`, `stylesJSON` ou `animationsJSON` n'est pas du JSON valide, ou que les réponses d'un élément échouent à la validation |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer une section (met à jour automatiquement l'ordre de tri) |

## Éléments

Chemin de base : `/content/elements`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un élément par son ID |
| POST | `/duplicate/:id` | JWT | Content.Edit | Dupliquer un élément avec tous ses enfants |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des éléments (par lot). Gère automatiquement les colonnes de ligne et les diapositives du carrousel |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un élément |

## Blocs

Chemin de base : `/content/blocks`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un bloc par son ID |
| GET | `/` | JWT | — | Lister tous les blocs |
| GET | `/:churchId/tree/:id` | Public | — | Charger l'arborescence complète du bloc avec sections et éléments |
| GET | `/blockType/:blockType` | JWT | — | Charger les blocs par type (par ex. footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | Charger l'arborescence du bloc de pied de page d'une église |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des blocs |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un bloc |

## Liens

Chemin de base : `/content/links`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — (People.View for person links) | Obtenir un lien par son ID. Un lien de la catégorie `personLink` (un lien sur la fiche d'une personne) renvoie `401` sans People.View |
| GET | `/` | JWT | — (People.View for person links) | Lister tous les liens. Filtre facultatif `?category=`. Les liens de personne sont exclus, sauf si `?category=personLink&linkData=` (l'ID de la personne) est demandé, ce qui exige People.View |
| GET | `/church/:churchId/filtered?category=` | JWT | — | Charger les liens filtrés par visibilité (everyone, visitors, members, staff, groups) |
| GET | `/church/:churchId?category=` | Public | — | Charger les liens d'une église par catégorie (public) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | Créer ou mettre à jour des liens (par lot). Tri automatique par catégorie. Un lot de liens `personLink` exige plutôt People.Edit, et chaque lien doit porter un `linkData` (l'ID de la personne). Les liens de personne ne peuvent pas être mélangés avec d'autres liens dans un même lot, et un lien existant ne peut pas être déplacé vers la catégorie `personLink` ou en sortir (`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | Supprimer un lien |

## Styles globaux

Chemin de base : `/content/globalStyles`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/church/:churchId` | Public | — | Charger les styles globaux d'une église (renvoie les valeurs par défaut si aucun n'est défini) |
| GET | `/:id` | JWT | — | Obtenir un enregistrement de styles globaux par son ID |
| GET | `/` | JWT | — | Charger les styles globaux de l'église authentifiée |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour les styles globaux |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer les styles globaux |

## Historique des pages

Chemin de base : `/content/pageHistory`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/page/:pageId` | JWT | Content.Edit | Lister les entrées d'historique d'une page |
| GET | `/block/:blockId` | JWT | Content.Edit | Lister les entrées d'historique d'un bloc |
| GET | `/:id` | JWT | Content.Edit | Obtenir une entrée d'historique par son ID |
| POST | `/` | JWT | Content.Edit | Enregistrer un instantané de page ou de bloc. Nettoie périodiquement les entrées de plus de 30 jours |
| POST | `/restore/:id` | JWT | Content.Edit | Restaurer une page ou un bloc à partir d'un instantané de l'historique (supprime le contenu actuel et le recrée à partir de l'instantané) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | Restaurer à partir d'un objet d'instantané intégré. Corps : `{ pageId, blockId, snapshot }` |

## Articles (blog)

Chemin de base : `/content/posts`

Les articles de blog sont des lignes autonomes : `title`, `slug` (unique par église), `excerpt`, `content` (corps en markdown), `authorId`, `photoUrl`, `publishDate`, `category` et `tags`. `category` est nettoyé des espaces en début et en fin lors de l'enregistrement d'un article. Un article est publié dès que `publishDate` est définie et se situe dans le passé. Les points de terminaison de lecture enrichissent chaque article avec `authorName`, résolu à partir de `authorId`. Voir [Architecture du générateur de site web](../../architecture/website-builder.md#blog).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Public | — | Lister les articles publiés, avec pagination (50 au maximum par page). Répétez `category` (`?category=A&category=B`, jusqu'à 50) pour renvoyer les articles de l'une quelconque des catégories listées ; la correspondance ignore les espaces en début et en fin |
| GET | `/public/:churchId/categories` | Public | — | Catégories distinctes des articles publiés, nettoyées des espaces et triées par ordre alphabétique |
| GET | `/public/:churchId/slug/:slug` | Public | — | Obtenir un article publié par son slug |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Flux RSS 2.0 des articles publiés (liens construits sous la forme `{siteUrl}/blog/{slug}`) |
| GET | `/:id` | JWT | — | Obtenir un article par son ID. Renvoie `null` pour un article brouillon ou programmé, sauf si l'appelant a Content.Edit |
| GET | `/` | JWT | — | Lister tous les articles de l'église. Les appelants sans Content.Edit ne reçoivent que les articles publiés qu'ils peuvent lire |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des articles (par lot) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un article |

## Redirections

Chemin de base : `/content/redirects`

Redirections d'URL par église (`fromPath` → `toPath`), limitées à 200 par église. Les chemins sont normalisés (en minuscules, avec une barre oblique initiale et sans barre oblique finale) et `fromPath` est unique par église. B1App résout ces redirections lorsqu'une réponse 404 est sur le point d'être renvoyée, et émet un HTTP 308.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/public/:churchId?path=` | Public | — | Résoudre un chemin (ou lister toutes les redirections si `path` est omis) |
| GET | `/:id` | JWT | — | Obtenir une redirection par son ID |
| GET | `/` | JWT | — | Lister toutes les redirections de l'église |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des redirections. Rejette `fromPath = toPath` et applique la limite de 200 lignes |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer une redirection |

## Sermons

Chemin de base : `/content/sermons`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/public/freeshowSample` | JWT | — | Obtenir un exemple de structure de liste de lecture FreeShow |
| GET | `/public/tvWrapper/:churchId` | JWT | — | Obtenir l'enveloppe de l'application TV avec les sources sermon, leçon et FreeShow |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | Obtenir un sermon unique sous forme de liste de lecture de flux TV |
| GET | `/public/tvFeed/:churchId` | Public | — | Obtenir toutes les listes de lecture ou tous les sermons publics sous forme de flux TV |
| GET | `/public/:churchId` | Public | — | Lister tous les sermons publics d'une église |
| GET | `/public/download/:churchId/:sermonId` | Public | — | Redirection `302` vers le fichier multimédia d'un sermon publié : son `audioUrl`, ou son `videoUrl` lorsqu'il pointe directement vers un fichier `.mp3`, `.m4a` ou `.mp4`. Un fichier téléversé dans les fichiers de sermons de l'église sur le stockage S3 de la plateforme reçoit un lien signé de courte durée qui se télécharge sous le titre du sermon. `404` lorsque le sermon n'existe pas, n'est pas encore publié, ou n'a pas d'URL multimédia directe |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Flux de balados RSS 2.0 (`application/rss+xml`, avec balises iTunes) des sermons publiés de l'église qui ont un fichier multimédia direct (même règle que la route de téléchargement). Les liens des éléments sont construits sous la forme `{siteUrl}/sermons/{id}`. Le titre provient du paramètre `podcastTitle` (nom de l'église si vide) et l'image de `podcastImage` (logo de l'église si vide) |
| GET | `/timeline?sermonIds=` | JWT | — | Charger les données de chronologie des sermons |
| GET | `/lookup?videoType=&videoData=` | Public | — | Rechercher les métadonnées d'un sermon sur YouTube ou Vimeo |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | Générer des suggestions de publications pour les réseaux sociaux par IA à partir des sous-titres du sermon |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | Générer un plan de leçon par IA à partir d'une URL |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | Importer des vidéos d'une chaîne YouTube. Les entités HTML que l'API de recherche YouTube place dans les titres et les descriptions (comme `&amp;` et `&#39;`) sont décodées |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Importer des vidéos d'une chaîne Vimeo |
| GET | `/:id` | JWT | — | Obtenir un sermon par son ID |
| GET | `/` | JWT | — | Lister tous les sermons |
| POST | `/` | JWT | StreamingServices.Edit | Créer ou mettre à jour des sermons. Accepte un tableau ou un seul objet sermon (renvoie toujours un tableau) ; un corps vide renvoie 400. Prend en charge le téléversement de vignette en base64 |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Supprimer un sermon |

### Exemple : rechercher un sermon YouTube

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## Listes de lecture

Chemin de base : `/content/playlists`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir une liste de lecture par son ID |
| GET | `/` | JWT | — | Lister toutes les listes de lecture |
| GET | `/public/:churchId` | Public | — | Lister toutes les listes de lecture publiques d'une église |
| POST | `/` | JWT | StreamingServices.Edit | Créer ou mettre à jour des listes de lecture (par lot, prend en charge le téléversement de vignette en base64) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Supprimer une liste de lecture |

## Services de diffusion en continu

Chemin de base : `/content/streamingServices`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id/hostChat` | JWT | Chat.Host | Obtenir l'ID chiffré du salon de chat de l'animateur pour un service |
| GET | `/` | JWT | — | Lister tous les services de diffusion en continu. Nettoie automatiquement les services non récurrents expirés et fait avancer les services récurrents |
| POST | `/` | JWT | StreamingServices.Edit | Créer ou mettre à jour des services de diffusion en continu (par lot) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Supprimer un service de diffusion en continu (efface aussi les adresses IP bloquées) |

## Flux de balados

Chemin de base : `/content/podcast`

Lit le flux d'un balado tiers pour l'élément balado du site web. Le flux de balados de sermons de l'église est `GET /content/sermons/rss/:churchId`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/feed?url=` | Public | — | Récupérer un flux RSS de balado et le renvoyer en JSON : `{ title, description, image, link, author, episodes }`, chaque épisode étant `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }` (`duration` en secondes ; 200 premiers épisodes). Les résultats sont mis en cache pendant 15 minutes. `400` lorsque `url` manque, n'est pas `http`/`https`, ou pointe vers un hôte bloqué ou privé ; `422` lorsque la réponse n'est pas un flux RSS ; `502` lorsque le flux ne peut pas être chargé |

## Événements {#events}

Chemin de base : `/content/events`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | Charger la chronologie des événements d'un groupe (inclut les dates d'exception, afin que les occurrences supprimées puissent être ignorées) |
| GET | `/timeline?eventIds=` | JWT | — | Charger la chronologie des événements des groupes de l'utilisateur actuel (inclut les dates d'exception) |
| GET | `/registerable` | JWT | — | Lister les événements de l'église pour lesquels `registrationEnabled` est défini, par date de début |
| GET | `/requests/mine` | JWT | — | Lister les demandes d'événement soumises par l'appelant (événements dont `requestedBy` est la personne de l'appelant), la date de début la plus récente en premier. Chaque événement porte un tableau `bookings` avec ses réservations de salles et de ressources (`roomName` / `resourceName`, `status`) |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | Identique à `/requests/mine`, pour une autre personne |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | Lister les demandes d'événement en attente d'approbation (`approvalStatus` = `pending`), par date de début |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | Lister les demandes d'événement approuvées et refusées, la date de début la plus récente en premier |
| GET | `/subscribe/mine` | JWT | — | Obtenir les identifiants de flux de calendrier personnel de l'appelant : `{ churchId, personId, token }`. Transmettre les trois à `GET /subscribe` (`?churchId=&personId=&token=`) renvoie le flux ICS de cette personne ; un mauvais jeton reçoit `401`. Le jeton est une signature liée à l'église et à la personne, sans date d'expiration. `400` lorsque l'utilisateur n'a pas de fiche de personne |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | S'abonner aux événements sous forme de flux de calendrier ICS (`text/calendar`). `churchId` est obligatoire (`400` sans lui), avec l'un des paramètres suivants : `groupId` (les événements publics du groupe) ; `roomId` (les événements ayant une réservation approuvée de cette salle, où les événements non publics sont listés comme « Reserved » sans description ni lieu) ; `curatedCalendarId` (les événements publics de ce calendrier sélectionné) ; ou `personId` avec le `token` de `/subscribe/mine` (les événements à venir et récurrents des groupes de la personne, plus les événements publics des calendriers sélectionnés de l'église ; `401` lorsque le jeton manque ou est erroné). Lorsque plusieurs sont envoyés, le premier dans cet ordre est utilisé |
| GET | `/group/:groupId` | JWT | — | Obtenir les événements d'un groupe (inclut les dates d'exception) |
| GET | `/public/tag/:churchId/:tag` | Public | — | Lister les événements publics dont `tags` contient l'étiquette donnée, par date de début. `confirmationMessage` est exclu |
| GET | `/public/registerable/:churchId` | Public | — | Lister les événements de l'église pour lesquels `registrationEnabled` est défini, par date de début. `confirmationMessage` est exclu |
| GET | `/public/group/:churchId/:groupId` | Public | — | Obtenir les événements publics d'un groupe |
| GET | `/public/:churchId/:id` | Public | — | Obtenir un événement pour sa page publique, avec `roomNames` (salles issues des réservations non refusées). Renvoie `null` pour les événements en attente ou refusés, et pour les événements privés qui n'acceptent pas d'inscriptions |
| GET | `/public/:churchId/:id/ical` | Public | — | Télécharger cet événement unique sous forme de fichier `.ics` (`text/calendar`, dates d'exception appliquées). `404` lorsque l'événement est masqué selon les mêmes règles |
| GET | `/holidays?start=&end=` | JWT | — | Lister les jours fériés d'une plage de dates sous la forme `[{ date, name }]` (`date` au format `YYYY-MM-DD`), à partir d'un ensemble fixe de jours fériés américains. `start` vaut aujourd'hui par défaut et `end` un an après `start` |
| GET | `/:id` | JWT | — | Obtenir un événement par son ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Créer ou mettre à jour des événements (par lot). Sans Content.Edit ni Calendars.Admin, chaque événement du lot doit porter le `groupId` d'un groupe que l'appelant dirige, et un événement en cours de mise à jour doit déjà appartenir à un groupe que l'appelant dirige (`401` sinon) |
| POST | `/conflicts` | JWT | — | Vérifier qu'un événement proposé et ses réservations de salles et de ressources n'entrent pas en conflit avant l'enregistrement. Corps : `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`. Renvoie un tableau de `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }`, où `type` vaut `room` (déjà réservée), `resource` (quantité insuffisante restante) ou `blockout` ; un tableau vide signifie qu'il n'y a aucun conflit. Les réservations refusées et les réservations de `eventId` lui-même sont ignorées, et les événements récurrents sont vérifiés environ un an à l'avance |
| POST | `/request` | JWT | — | Soumettre une demande d'événement. Corps : `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`. Crée un événement privé avec `approvalStatus` = `pending` et `requestedBy` défini sur l'appelant, ainsi qu'une réservation par salle et par ressource (jusqu'à 50 de chaque ; les ID inconnus sont ignorés). `groupId` n'est conservé que si l'appelant appartient à ce groupe ou a Content.Edit. Renvoie `{ event, bookings }`. `401` lorsque l'utilisateur n'a pas de fiche de personne |
| POST | `/ical` | JWT | Content.Edit | Créer en lot des événements à partir d'un fichier iCalendar. Corps : `{ ics, groupId, visibility? }`, où `ics` est le texte du fichier et `visibility` vaut `public` par défaut. Crée un événement dans le groupe par `VEVENT` (jusqu'à 500), avec son titre, sa description, son lieu, ses dates de début et de fin, l'indicateur de journée entière et la règle de récurrence ; les heures sans `TZID` utilisable sont lues dans le fuseau horaire de l'église. Renvoie les événements créés. `400` lorsque `ics` ou `groupId` manque |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | Approuver une demande d'événement : définit `approvalStatus` à `approved`, enregistre `resolvedBy` et `resolvedDate`, rend l'événement public et avertit le demandeur. `404` si l'événement n'existe pas |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | Refuser une demande d'événement : définit `approvalStatus` à `rejected`, rend l'événement privé et avertit le demandeur. Corps : `{ reason? }` (facultatif, les 500 premiers caractères sont ajoutés à la notification). `404` si l'événement n'existe pas |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | Réattribuer une demande à une autre personne. Corps : `{ personId }`. Définit `requestedBy` sur chaque réservation de l'événement et, lorsque l'événement est lui-même une demande (il a un `approvalStatus`), sur l'événement. Renvoie `{ event, bookings }`. `404` si l'événement n'existe pas ; `400` lorsque `personId` manque ou n'est pas une personne de l'église |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Supprimer un événement et ses réservations. Les responsables du groupe de l'événement peuvent le supprimer, et un demandeur peut retirer sa propre demande en attente |

Les enregistrements d'événements incluent `photoUrl` (la photo d'événement au format 16:9 affichée sur la page publique de l'événement et dans les vignettes des événements à venir), `tags` (séparés par des virgules, utilisés par le filtre par étiquette de l'élément Calendrier du site web) et `notesViewRole` / `notesPostRole` (`staff` lorsque la valeur est `null`, `leaders` ou `members`), qui contrôlent la conversation `eventNote` de l'événement. Voir [Contrôle d'accès aux notes de groupe et d'événement](./messaging.md#group-and-event-notes-access-control). Les réponses publiques d'événements sélectionnés incluent également le `photoUrl` et les `tags` de chaque événement.

Une demande d'événement (`POST /request`) est un événement dont `approvalStatus` vaut `pending` et qui a une personne `requestedBy`. Elle reste dans `GET /pending` jusqu'à ce qu'une personne ayant Content.Edit ou Calendars.Admin l'approuve ou la refuse. Approuver ou refuser l'événement ne modifie pas ses réservations de salles et de ressources, qui ont leur propre statut : voir [Réservations d'événements](#event-bookings).

## RSVP aux événements

Chemin de base : `/content/events`

Les RSVP concernent les événements de groupe et sont stockés par occurrence : une réponse (`yes`, `no` ou `maybe`) par personne pour chaque `occurrenceStart`. « Membre du groupe » ci-dessous désigne un membre du groupe de l'événement.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | Nombre de RSVP des événements du groupe dans une fenêtre de dates (par défaut : de maintenant à 90 jours). Renvoie une entrée par occurrence ayant des réponses : `{ eventId, occurrenceStart, yes, no, maybe, mine }`, où `mine` est la réponse de l'appelant ou `null` |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | Lister les réponses d'une occurrence : `[{ id, personId, response, occurrenceStart }]`. `400` sans `occurrenceStart` ; `404` si l'événement n'existe pas |
| POST | `/:eventId/rsvp` | JWT | Group member | Définir la réponse de l'appelant pour une occurrence. Corps : `{ occurrenceStart, response }`. Une nouvelle sauvegarde remplace la réponse précédente. `400` lorsque l'événement a `rsvpDisabled` défini, que `occurrenceStart` manque, ou que `response` n'est pas `yes`, `no` ou `maybe` ; `404` si l'événement n'existe pas |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | Retirer la réponse de l'appelant pour une occurrence. `400` sans `occurrenceStart` ; `404` si l'événement n'existe pas |

## Exceptions d'événements

Chemin de base : `/content/eventExceptions`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir une exception d'événement par son ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Créer ou mettre à jour des exceptions d'événements (par lot). Les responsables ne peuvent ajouter des exceptions que pour les événements des groupes qu'ils dirigent |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Supprimer une exception d'événement |

## Réservations d'événements {#event-bookings}

Chemin de base : `/content/eventBookings`

Une réservation réserve une salle, ou une quantité d'une ressource, pour un événement, et a un `status` de `pending`, `approved` ou `rejected`. Les réservations relient les routes de demande d'événement décrites sous [Événements](#events) aux sections [Salles](#rooms), [Ressources](#resources), [Blocages de calendrier](#calendar-blockouts) et [Modèles d'événement](#event-templates) ci-dessous. Une nouvelle réservation est approuvée immédiatement lorsque sa salle ou sa ressource n'a pas de `approvalGroupId`, ou lorsque la personne qui la fait appartient à ce groupe ; sinon elle reste `pending` jusqu'à ce qu'un membre du groupe d'approbation, ou une personne ayant Content.Edit ou Calendars.Admin, l'approuve ou la refuse. Une tâche planifiée envoie par courriel, sous forme de résumé, les nouvelles réservations en attente aux membres du groupe d'approbation. Les blocages marquent les périodes pendant lesquelles une salle, une ressource ou l'ensemble de l'établissement est indisponible, et la vérification de conflit (`POST /content/events/conflicts`) les signale avec les réservations qui se chevauchent. Les modèles sont des préréglages enregistrés pour les nouveaux événements (titre, description, durée, visibilité, salles et ressources) ; l'API se contente de les stocker.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | — | Lister les réservations d'un événement, chacune avec `roomName` ou `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | Lister les réservations non refusées, pour un calendrier de disponibilité. Chaque ligne ajoute `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName` et `resourceName`. Les événements ponctuels sont renvoyés lorsqu'ils chevauchent la fenêtre (par défaut : de maintenant à un an) ; les événements récurrents sont toujours renvoyés, et le client les développe. `roomId` et `resourceId` sont des filtres facultatifs |
| GET | `/pending` | JWT | — | Boîte de réception des approbations : réservations en attente, la demande la plus ancienne en premier, avec les détails de l'événement, de la salle et de la ressource, et un tableau `conflicts` (même forme que `POST /content/events/conflicts`). Les appelants ayant Content.Edit ou Calendars.Admin voient toutes les réservations en attente ; les autres ne voient que celles dont la salle ou la ressource a un groupe d'approbation auquel ils appartiennent |
| GET | `/resolved` | JWT | — | Historique des approbations : réservations approuvées et refusées, les plus récemment tranchées en premier, limité aux mêmes réservations que `/pending` |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Créer ou mettre à jour des réservations (par lot). Chaque élément a un `eventId`, un `roomId` ou un `resourceId` (`400` si les deux sont envoyés), une `quantity` (1 par défaut), et éventuellement `setupMinutes` / `teardownMinutes` (marge autour de chaque occurrence) ou `startTime` / `endTime` (une fenêtre absolue utilisée à la place des heures de l'événement). Les responsables ne peuvent réserver que pour les événements des groupes qu'ils dirigent. Une nouvelle réservation enregistre l'appelant comme `requestedBy` et reçoit son statut selon la règle du groupe d'approbation ci-dessus. Une mise à jour n'enregistre que `quantity`, `status`, les minutes de préparation et de rangement, et `startTime` / `endTime` : l'événement, la salle et la ressource d'une réservation sont fixés à sa création, et seuls les appelants ayant Content.Edit ou Calendars.Admin peuvent définir `status` (pour un responsable, il est conservé, ou recalculé lorsque la quantité, les minutes de préparation ou de rangement, ou `startTime` / `endTime` changent, de sorte qu'une réservation approuvée peut repasser à `pending`). `404` lorsqu'un `id` n'existe pas |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | Approuver une réservation : définit `status` à `approved`, enregistre `resolvedBy` et `resolvedDate`, et avertit le demandeur. Corps facultatif : `{ publish?, curatedCalendarId? }`. `publish: true` rend en outre public l'événement de la réservation et exige Content.Edit ou Calendars.Admin ; avec `curatedCalendarId`, l'événement est aussi ajouté à ce calendrier sélectionné, ce qui exige Content.Edit (`400` si le calendrier n'existe pas). `404` si la réservation n'existe pas |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | Refuser une réservation : définit `status` à `rejected`, enregistre `resolvedBy` et `resolvedDate`, et avertit le demandeur. Corps : `{ reason? }` (facultatif, les 500 premiers caractères sont ajoutés à la notification). `404` si la réservation n'existe pas |
| DELETE | `/:id` | JWT | Content.Edit or own request | Supprimer une réservation. Les appelants sans Content.Edit ne peuvent supprimer que les réservations qu'ils ont demandées. `404` si la réservation n'existe pas |

## Salles {#rooms}

Chemin de base : `/content/rooms`

Salles que les événements peuvent réserver. Champs : `name`, `description`, `capacity`, `categoryName`, `active` et `approvalGroupId` (le groupe dont les membres approuvent les réservations de la salle ; vide signifie que les réservations n'exigent aucune approbation).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir une salle par son ID |
| GET | `/` | JWT | — | Lister toutes les salles, par nom |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des salles (par lot) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer une salle. Les réservations et blocages qui la référencent sont laissés en place |

## Ressources {#resources}

Chemin de base : `/content/resources`

Articles que les événements peuvent réserver par quantité. Champs : `name`, `description`, `quantity` (le nombre que possède l'église ; la vérification de conflit signale un conflit lorsque des réservations qui se chevauchent en demanderaient davantage), `categoryName`, `active` et `approvalGroupId` (même signification que pour les salles).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir une ressource par son ID |
| GET | `/` | JWT | — | Lister toutes les ressources, par nom |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des ressources (par lot) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer une ressource. Les réservations et blocages qui la référencent sont laissés en place |

## Blocages de calendrier {#calendar-blockouts}

Chemin de base : `/content/calendarBlockouts`

Un blocage marque une plage horaire (de `startTime` à `endTime`, avec une `reason` facultative) comme indisponible pour une salle (`roomId`), une ressource (`resourceId`), ou toutes les salles et ressources lorsque aucune des deux n'est définie. Les blocages n'empêchent pas l'enregistrement d'une réservation ; ils sont signalés par la vérification de conflit.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un blocage par son ID |
| GET | `/` | JWT | — | Lister tous les blocages, par heure de début |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des blocages (par lot) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un blocage |

## Modèles d'événement {#event-templates}

Chemin de base : `/content/eventTemplates`

Préréglages enregistrés pour créer des événements. Champs : `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds` et `resourcesJson` (tous deux stockés sous forme de chaînes, exactement comme envoyés).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un modèle d'événement par son ID |
| GET | `/` | JWT | — | Lister tous les modèles d'événement, par nom |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des modèles d'événement (par lot) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un modèle d'événement |

## Calendriers sélectionnés

Chemin de base : `/content/curatedCalendars`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un calendrier sélectionné par son ID |
| GET | `/` | JWT | — | Lister tous les calendriers sélectionnés |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des calendriers sélectionnés (par lot) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un calendrier sélectionné |

## Événements sélectionnés

Chemin de base : `/content/curatedEvents`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | Obtenir les événements sélectionnés d'un calendrier (inclut les détails des événements et les dates d'exception, sauf si `?withoutEvents` est défini) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | Obtenir les événements publics sélectionnés d'un calendrier |
| GET | `/:id` | JWT | — | Obtenir un événement sélectionné par son ID |
| GET | `/` | JWT | — | Lister tous les événements sélectionnés |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des événements sélectionnés. Accepte un tableau `eventIds` pour ajouter des événements de groupe précis |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un événement sélectionné |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | Retirer un événement précis d'un calendrier sélectionné |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | Retirer tous les événements d'un groupe d'un calendrier sélectionné |

## Inscriptions

Chemin de base : `/content/registrations`

Inscription aux événements avec types de participants tarifés, options supplémentaires, codes de réduction, paiements et liste d'attente. [Inscriptions aux événements](../../architecture/registrations.md) décrit en détail le modèle de données et les flux. Règles valables pour l'ensemble des sections d'inscription :

- Une inscription a un `status` de `pending` (en attente de paiement), `confirmed`, `waitlisted` ou `cancelled`. Seules les inscriptions `pending` et `confirmed` comptent dans la `capacity` de l'événement, dans la `capacity` d'un type de participant ou d'une sélection, et dans le `maxUses` d'un code de réduction.
- Les prix sont calculés sur le serveur à partir des ID de types, des ID de sélections et des quantités de la requête. `totalAmount` est le prix après réduction, `amountPaid` correspond aux paiements moins les remboursements, et le solde dû est la différence.
- Le formulaire d'inscription est utilisé sans être connecté ; les routes publiques prennent donc `churchId` dans la chaîne de requête ou dans le corps.
- L'inscrit (la personne à laquelle appartient une inscription) peut consulter, modifier, payer et annuler sa propre inscription. Toute autre personne a besoin de Registrations.View pour la lire et de Registrations.Edit pour la modifier.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | Lister toutes les inscriptions d'un événement (tous statuts), la plus ancienne en premier, chacune avec ses `members`. Les responsables du groupe de l'événement peuvent aussi l'appeler |
| GET | `/event/:eventId/count?churchId=` | Public | — | Renvoie `{ count }` : le nombre d'inscriptions `pending` et `confirmed` de l'événement (inscriptions, et non participants). `400` sans `churchId` |
| GET | `/event/:eventId/household` | JWT | — | Renvoie `{ personIds }` : l'appelant et les membres de son foyer qui figurent déjà sur une inscription à l'événement non annulée, en tant qu'inscrit ou participant. Vide lorsque l'utilisateur n'a pas de fiche de personne |
| GET | `/person/:personId` | JWT | Registrations.View or own record | Lister les inscriptions faites par une personne (en tant qu'inscrit), les plus récentes en premier, chacune avec son `event` et ses `members` |
| GET | `/:id` | JWT | Registrations.View or own registration | Obtenir une inscription avec ses `members`, `selectionChoices`, `payments` et `event`. Renvoie un objet vide lorsqu'elle n'existe pas |
| POST | `/register` | Public | — | Soumettre une inscription en tant qu'invité, en tant que membre connecté, ou en tant que membre du personnel ajoutant quelqu'un d'autre. Corps : `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`, plus les champs de paiement lorsqu'un montant est dû. Renvoie l'inscription avec ses `members` (`personId` et `householdId` sont omis pour les appelants sans fiche de personne). Les règles et les codes d'état figurent sous [Fonctionnement de l'inscription](#registering) |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | Modifier une inscription. Corps : `{ notes?, formSubmissionId?, members?, selections? }`. Lorsqu'ils sont envoyés, `members` et `selections` remplacent ceux qui sont stockés, avec les mêmes vérifications que `POST /register` (`400` pour un type, une sélection ou une quantité invalide ; `409` `type-full` ou `selection-full`, qui laisse l'inscription inchangée ; `409` `already-registered`), et un inscrit ne peut rattacher que des participants de son propre foyer. `totalAmount` est alors recalculé, en conservant le code de réduction de l'inscription tant que son `minMembers` est toujours atteint. Rien n'est débité ni remboursé : un total modifié apparaît donc comme un solde. `404` si l'inscription n'existe pas |
| POST | `/:id/promote` | JWT | Registrations.Edit | Retirer une inscription de la liste d'attente si l'événement a de la place. Elle passe à `pending` lorsqu'un solde est dû, et à `confirmed` sinon, et l'inscrit reçoit un courriel. `409` lorsqu'il n'y a pas de place ou que l'inscription n'est pas en liste d'attente ; `404` si elle n'existe pas |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | Annuler une inscription : définit `status` à `cancelled` et `cancelledDate`, émet le webhook `registration.cancelled`, envoie un courriel à l'inscrit, puis fait passer l'inscription en liste d'attente la plus ancienne à l'état confirmé si l'événement a de la place. Les paiements sont conservés et rien n'est remboursé. `403` lorsqu'un inscrit annule et que `allowSelfCancel` est désactivé pour l'événement ; `400` si elle est déjà annulée ; `404` si elle n'existe pas |
| POST | `/:id/restore` | JWT | Registrations.Edit | Rétablir une inscription annulée à `pending` (un solde est dû) ou à `confirmed`. `400` si elle n'est pas annulée. `409` avec un `code` lorsqu'elle ne tient plus : `already-registered` (une personne inscrite figure sur une autre inscription ; `personIds` les liste), `event-full`, `type-full` (avec `registrationTypeId`) ou `coupon-max-uses`. `404` si elle n'existe pas |
| DELETE | `/:id` | JWT | Registrations.Edit | Supprimer définitivement une inscription avec ses participants et ses choix de sélection, puis faire passer la liste d'attente la plus ancienne à l'état confirmé si l'événement a de la place. `409` avec `code: "registration-has-payments"` lorsqu'elle comporte un paiement ou un remboursement enregistré ; l'annuler à la place |

### Fonctionnement de l'inscription {#registering}

`POST /register` applique ces règles. Sauf indication contraire, un échec n'enregistre rien.

- **Événement.** `404` si l'événement n'existe pas. `400` si l'inscription n'est pas activée, n'est pas encore ouverte (`registrationOpenDate`) ou est fermée (`registrationCloseDate`).
- **Invités.** Un appelant qui n'est pas connecté, ou qui est connecté à une autre église, est traité comme un invité dans les règles ci-dessous.
- **Limite de débit.** Les invités reçoivent `429` après 30 inscriptions par heure depuis une même adresse IP, ou 5 par heure pour un même courriel d'invité. Les débits échoués sont aussi limités : `429` après 15 par heure, comptés par identifiant de connexion pour un membre connecté et par adresse IP pour un invité.
- **Inscrit.** Avec `guestInfo`, l'inscrit est la personne de l'église qui possède ce courriel, ou une nouvelle personne créée avec le statut de membre `Guest`. Sans `guestInfo`, un membre connecté s'inscrit lui-même en envoyant son propre `personId`. Un appelant ayant Registrations.Edit dans cette église qui envoie le `personId` d'une autre personne l'ajoute comme membre du personnel (`404` si la personne n'existe pas), et cette inscription n'est jamais facturée. `409` si l'inscrit a déjà une inscription non annulée à l'événement.
- **Participants et sélections.** `400` pour un type de participant ou une sélection qui n'est pas actif pour cet événement, pour une quantité qui n'est pas un nombre entier égal ou supérieur à 1, et, lorsque l'événement a un type de participant tarifé, pour une demande sans participant ou avec un participant sans type. Le `personId` d'un participant n'est conservé que pour les personnes du foyer de l'inscrit ; les ajouts par le personnel ne sont pas limités, et une soumission d'invité faite par un appelant sans fiche de personne ne peut rattacher personne. Sauf si `guestInfo` a été envoyé, l'appel renvoie `409` avec `status: "already-registered"` et `personIds` lorsque l'inscrit ou un participant rattaché figure déjà sur une autre inscription non annulée.
- **Prix.** Le total est le `price` du type de chaque participant, plus le `price` de chaque sélection multiplié par sa quantité. Un `couponCode` est validé à nouveau ici et sa réduction est appliquée ; un code invalide renvoie `400` avec une `reason` (listée sous [Coupons d'inscription](#registration-coupons)).
- **Capacité.** Lorsque l'événement est complet, l'inscription est enregistrée comme `waitlisted` si l'événement a `waitlistEnabled` (aucun paiement n'est prélevé et la réponse a `status: "waitlisted"`) ; sinon l'appel renvoie `409` avec `status: "full"`. Un type de participant complet renvoie `409` avec `status: "type-full"` et `registrationTypeId`, et une sélection complète renvoie `409` avec `status: "selection-full"` et `selectionId`.
- **Paiement.** Un total de zéro passe immédiatement à `confirmed`. Toute autre inscription commence à `pending` et est débitée dans le même appel, sauf lorsqu'elle a été ajoutée par le personnel, que l'église n'a pas de passerelle de paiement, ou lorsque `payLater: true` a été envoyé et que l'événement autorise `allowPayLater` (`400` lorsque l'événement ne l'autorise pas). Le montant débité est le montant dû maintenant : le `depositAmount` des types de participants qui en ont un, le plein prix de tout le reste, et jamais plus que le total réduit. Les champs de paiement sont `provider` ou `gatewayId` (l'un des deux est requis), `type` (par défaut `card`), `token` ou `id`, `customerId`, `paymentMethodId` et `currency`. Un débit réussi est enregistré comme paiement et confirme l'inscription, le reliquat restant étant un solde. Un débit échoué renvoie `400`. Lorsque l'application du captcha est activée, un invité doit aussi envoyer un `captchaPass` provenant de `POST /giving/donate/captcha-verify`, sinon l'appel renvoie `403`.
- **Ensuite.** Une inscription enregistrée émet le webhook `registration.created` et envoie une confirmation par courriel à l'inscrit. Une inscription en liste d'attente reçoit le courriel mais aucun webhook. Si la passerelle demande une authentification supplémentaire du client, l'appel renvoie l'inscription encore `pending` avec un objet `payment` ; aucun paiement n'est enregistré et aucun webhook ni courriel n'est envoyé.

## Paiements d'inscription

Chemin de base : `/content/registrations`

Chaque mouvement d'argent sur une inscription est une ligne de son journal des paiements, avec un `kind` : `charge` (un paiement en ligne passant par la passerelle de paiement de l'église), `payment` (enregistré par le personnel) ou `refund` (remboursement). Les débits et les paiements augmentent `amountPaid`. Les remboursements le diminuent et ne modifient jamais le `status` de l'inscription.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | Lister les lignes du journal d'une inscription, les plus anciennes en premier : `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`. `404` si l'inscription n'existe pas |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | Débiter la totalité du solde dû par la passerelle de paiement de l'église. Corps : les champs de paiement de `POST /register` (`provider` ou `gatewayId`, `type`, `token` ou `id`, `customerId`, `paymentMethodId`, `currency`). Enregistre une ligne `charge` et confirme une inscription `pending` une fois entièrement payée ; renvoie l'inscription. `429` après 15 débits échoués par heure (partagé avec `POST /register`), sauf pour les appelants disposant de Registrations.Edit. Si la passerelle demande une authentification supplémentaire du client, l'inscription est renvoyée avec un objet `payment` et rien n'est enregistré. `409` pendant qu'elle est `waitlisted` ; `400` lorsqu'il n'y a aucun solde ou que le débit échoue ; `404` si l'inscription n'existe pas |
| POST | `/:id/payments` | JWT | Registrations.Edit | Enregistrer un paiement hors ligne. Corps : `{ amount, method, checkNumber? }`, avec `method` valant `cash`, `check` ou `other` (`checkNumber` n'est conservé que pour les chèques). `400` sauf si `amount` est supérieur à zéro, comporte au plus deux décimales et ne dépasse pas le solde dû. Confirme une inscription `pending` une fois entièrement payée. `409` pour une inscription annulée ou en liste d'attente, pour le même paiement saisi de nouveau dans les 60 secondes, ou lorsque l'inscription a changé pendant l'enregistrement. Renvoie `{ registration, payments }` |
| POST | `/:id/refunds` | JWT | Registrations.Edit | Enregistrer un remboursement hors ligne ; aucune passerelle n'est appelée. Même corps que `/:id/payments`. `400` lorsque `amount` est invalide ou supérieur à `amountPaid` ; `409` pour le même remboursement saisi de nouveau dans les 60 secondes, ou lorsque l'inscription a changé pendant l'enregistrement. Renvoie `{ registration, payments }` |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | Rembourser un débit en ligne, en totalité ou en partie, par la passerelle de paiement. Corps : `{ amount }`. `400` lorsque le paiement n'est pas un débit en ligne, que `amount` dépasse ce qui reste de ce débit après les remboursements antérieurs ou dépasse le `amountPaid` de l'inscription, que la passerelle ne prend pas en charge les remboursements, ou que la passerelle refuse. `409` lorsqu'un autre remboursement de l'inscription est en cours. `404` si le paiement n'existe pas. Renvoie `{ registration, payments }` |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | Envoyer un courriel à chaque inscrit `pending` ou `confirmed` de l'événement qui doit encore un solde et qui a une adresse courriel : son total, le montant payé et le solde, avec un lien pour payer. Renvoie `{ sent }`. `404` si l'événement n'existe pas |

## Types d'inscription

Chemin de base : `/content/registrations/types`

Les types de participants (par exemple Adulte et Enfant) fixent le prix par participant. Champs : `eventId`, `name`, `description`, `price`, `depositAmount` (facultatif ; facturé par participant lors de l'inscription, au lieu du plein prix), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort` et `active`. Les limites d'âge sont stockées pour que les clients les appliquent ; l'API ne les impose pas.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Lister les types de participants actifs d'un événement, par `sort`, chacun avec `used` (participants de ce type sur les inscriptions `pending` ou `confirmed`) et `remainingCapacity` (`null` lorsque le type n'a pas de `capacity`). `400` sans `churchId` |
| POST | `/` | JWT | Registrations.Edit | Créer ou mettre à jour des types de participants (par lot). `400` lorsqu'un `depositAmount` est égal ou inférieur à zéro, ou supérieur au `price` |
| DELETE | `/:id` | JWT | Registrations.Edit | Supprimer un type de participant |

## Sélections d'inscription

Chemin de base : `/content/registrations/selections`

Les sélections sont des options supplémentaires tarifées, choisies par quantité. Champs : `eventId`, `name`, `description`, `price`, `capacity` (quantité totale disponible pour l'ensemble des inscriptions), `maxQuantity`, `sort` et `active`. `maxQuantity` est stocké pour que les clients l'appliquent ; l'API ne l'impose pas.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Lister les sélections actives d'un événement, par `sort`, chacune avec `used` (quantité totale choisie sur les inscriptions `pending` ou `confirmed`) et `remainingCapacity` (`null` lorsque la sélection n'a pas de `capacity`). `400` sans `churchId` |
| POST | `/` | JWT | Registrations.Edit | Créer ou mettre à jour des sélections (par lot) |
| DELETE | `/:id` | JWT | Registrations.Edit | Supprimer une sélection |

## Coupons d'inscription {#registration-coupons}

Chemin de base : `/content/registrations/coupons`

Codes de réduction pour un événement. Champs : `eventId`, `code` (comparé sans tenir compte de la casse), `discountType` (`percent` ou `amount`), `value`, `startDate`, `endDate`, `minMembers` (plus petit nombre de participants), `maxUses` et `active`. Une réduction en pourcentage retire `value` pour cent du total, et une réduction en montant soustrait `value` ; le total ne descend jamais sous zéro. Un code est refusé pour l'une de ces raisons : `not-found`, `inactive`, `not-started`, `expired`, `min-members` ou `max-uses`.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | Lister les codes de réduction d'un événement, chacun avec `uses` (les inscriptions `pending` et `confirmed` qui l'ont utilisé) |
| POST | `/validate` | Public | — | Vérifier un code de réduction avant le paiement. Corps : `{ churchId, eventId, code, memberCount? }` (`memberCount` vaut 1 par défaut). Renvoie `{ valid: true, discountType, value }` ou `{ valid: false, reason }`. `400` sans `churchId` ; `429` après 30 vérifications par heure depuis une même adresse IP |
| POST | `/` | JWT | Registrations.Edit | Créer ou mettre à jour des codes de réduction (par lot) |
| DELETE | `/:id` | JWT | Registrations.Edit | Supprimer un code de réduction |

## Fichiers

Chemin de base : `/content/files`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | Obtenir les fichiers selon le type de contenu et l'ID de contenu. Le type de contenu `person` (fichiers de la fiche d'une personne, avec l'ID de la personne comme `contentId`) exige People.View (`401`) |
| GET | `/` | JWT | — | Lister tous les fichiers du site web de l'église |
| GET | `/:id` | JWT | — (People.View for person files) | Obtenir un fichier par son ID. Un fichier de personne (type de contenu `person`) exige People.View (`401`) |
| GET | `/download/:id` | Public | — | Télécharger un fichier par son ID. La réponse est normalement une redirection `302` vers l'emplacement où le contenu est stocké ; pour un fichier situé dans un compte Google Drive, Dropbox ou OneDrive connecté, il s'agit d'un lien de fournisseur de courte durée, réutilisé pendant 30 minutes au plus. Les fichiers de type de contenu `website` ou `arrangement` sont accessibles à tous. Les autres fichiers exigent un JWT pour l'église du fichier (`401`). Les fichiers de personne (type de contenu `person`) exigent les valeurs de requête signées `exp` et `sig` délivrées par `/download/:id/link` (`401` lorsqu'elles manquent, sont erronées ou expirées). `404` si le fichier n'existe pas |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | Obtenir une URL de téléchargement d'un fichier : `{ url }`. Pour la plupart des fichiers, c'est le `contentPath` du fichier. Pour un fichier de personne, c'est un lien signé `/download/:id` valide 5 minutes, et l'appelant doit avoir People.View (`401`). `404` si le fichier n'existe pas |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | Trouver où est stockée l'archive de synchronisation FreeShow d'une équipe. `teamId` est l'ID du groupe et `fileName` doit valoir `current.zip` ou `previous.zip` (`400` sinon). Renvoie `{ external: false }` lorsque l'archive se trouve sur l'hôte de contenu de la plateforme, à son chemin habituel, ou `{ external: true, url, md5, modified, size }` lorsque le Google Drive connecté de l'église la détient (seul `external` est renvoyé jusqu'au premier téléversement) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | Téléverser des fichiers (en base64). *Autorisé aussi si l'utilisateur est membre du groupe correspondant au `contentId` (type de contenu `group` uniquement). Le contenu base64 ne peut pas se décoder en plus de 25 Mo (`400` `file_too_large`). Un lot qui contient un fichier de personne (type de contenu `person`) exige plutôt People.Edit : chaque fichier du lot doit être un fichier de personne dont le `contentId` est l'ID de la personne et qui a un `fileName` (`400` `invalid_file`), chacun est toujours enregistré comme nouveau fichier, et les fichiers d'une même personne ne peuvent totaliser plus de 100 Mo (`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | Obtenir une URL de téléversement S3 pré-signée. *Autorisé aussi pour les membres du groupe. 100 Mo au maximum par élément de contenu. Pour un fichier de personne (type de contenu `person`), l'appelant doit plutôt avoir People.Edit, le `contentId` doit être l'ID de la personne et `fileName` est obligatoire (`400` `invalid_file`), et les fichiers d'une même personne ne peuvent totaliser plus de 100 Mo (`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | Supprimer un fichier et le retirer du stockage. *Autorisé aussi pour les membres du groupe. La suppression d'un fichier de personne (type de contenu `person`) exige plutôt People.Edit. `404` si le fichier n'existe pas |

## Fournisseurs de stockage {#storage-providers}

Chemin de base : `/content/storage`

Une église peut connecter son propre stockage pour les fichiers téléversés par `/content/files` : `googledrive`, `dropbox`, `onedrive`, ou un compartiment compatible S3 (`s3`). Un seul fournisseur est activé à la fois ; sans fournisseur activé, les fichiers vont vers le stockage par défaut de la plateforme. Voir [Stockage apporté par l'église](../../architecture/byos-storage.md) pour les flux de téléversement et de téléchargement.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | Lister les enregistrements de fournisseurs de stockage de l'église sous la forme `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }`. Les secrets ne sont jamais renvoyés : `apiKey` et `apiSecret` affichent `********` lorsqu'ils sont définis, et `connected` indique si des jetons OAuth sont stockés |
| GET | `/status` | JWT | — | Obtenir le stockage qu'utilisent actuellement les téléversements de l'église : `{ provider }` (`churchapps` est le stockage par défaut de la plateforme), plus `usedBytes` et `quotaBytes` lorsque le fournisseur signale un quota, ou `error: "unavailable"` lorsque la consultation du quota échoue |
| POST | `/providers` | JWT | Content.Edit | Créer ou mettre à jour des enregistrements de fournisseurs (par lot). Champs : `provider`, `enabled`, `apiKey`, `apiSecret` et `settings` (une chaîne JSON ; pour `s3`, elle contient `endpoint`, `region`, `bucket` et `publicBase`). Un élément sans `id` met à jour l'enregistrement existant de l'église pour le même `provider`. Envoyer `********` conserve la clé ou le secret stocké, et les jetons OAuth ne peuvent pas être définis par cette route. Activer un enregistrement désactive les autres enregistrements de l'église. `400` lorsque `settings` n'est pas du JSON valide, ou que son `endpoint` n'est pas une URL `https` ou pointe vers un hôte bloqué ou privé |
| POST | `/exchange` | JWT | Content.Edit | Terminer une connexion OAuth. Corps : `{ provider, code, codeVerifier, redirectUri }`, avec `provider` valant `googledrive`, `dropbox` ou `onedrive`. Échange le code d'autorisation contre des jetons, les stocke chiffrés dans l'enregistrement de l'église pour ce fournisseur, l'active et désactive les autres. Renvoie l'enregistrement masqué. `400` pour un fournisseur inconnu ou un échange échoué |
| DELETE | `/providers/:id` | JWT | Content.Edit | Déconnecter un fournisseur. Lorsque des fichiers sont encore stockés chez lui, l'enregistrement est conservé mais désactivé, afin que les téléchargements et les suppressions continuent de fonctionner, et la réponse est `{ disabled: true, fileCount }`. Sinon l'enregistrement est supprimé |

## Galerie

Chemin de base : `/content/gallery`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/stock/:folder` | Public | — | Lister les photos d'archive d'un dossier |
| GET | `/:folder` | JWT | Content.Edit or group leader | Lister les images de galerie d'un dossier. Les responsables de n'importe quel groupe peuvent l'appeler sans Content.Edit |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | Obtenir une URL de téléversement S3 pré-signée pour une image de galerie. Corps : `{ folder, fileName, contentType?, size? }`. Les responsables de n'importe quel groupe peuvent l'appeler sans Content.Edit, mais seulement pour les fichiers `.jpg`, `.jpeg`, `.png`, `.webp` ou `.gif` dont `contentType`, lorsqu'il est envoyé, vaut `image/jpeg`, `image/png`, `image/webp` ou `image/gif` (`400` sinon) ; leur image est stockée sous un nom de fichier aléatoire. Renvoie un objet vide lorsque l'API ne stocke pas les fichiers dans S3 |
| POST | `/upload` | JWT | Content.Edit or group leader | Téléverser une image de galerie dans le corps de la requête, pour les installations auto-hébergées qui conservent les fichiers sur disque ; lorsque l'API stocke les fichiers dans S3, elle renvoie `400` et `/requestUpload` doit être utilisé. Corps : `{ folder, fileName, contentType, fileContents }`, avec `fileContents` en base64 (25 Mo au maximum, sinon `400`). Renvoie `{ key }`. Les responsables de n'importe quel groupe peuvent téléverser sans Content.Edit, mais seulement des images `.jpg`, `.jpeg`, `.png`, `.webp` ou `.gif` (`400` sinon), enregistrées sous un nom de fichier aléatoire |
| DELETE | `/:folder/:image` | JWT | Content.Edit | Supprimer une image de galerie |

## Bibles

Chemin de base : `/content/bibles`

Tous les points de terminaison de la Bible sont publics (aucune authentification requise). Les données sont récupérées auprès de sources externes et mises en cache localement. Les requêtes vers api.bible expirent après 15 secondes ; un délai dépassé renvoie **504**.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Lister toutes les traductions de la Bible (les récupère depuis la source si le cache est vide) |
| GET | `/stats?startDate=&endDate=` | Public | — | Obtenir les statistiques de consultation de la Bible pour une plage de dates |
| GET | `/availableTranslations/:source` | Public | — | Lister les traductions disponibles d'une source (par ex. api.bible) |
| GET | `/updateTranslations` | Public | — | Synchroniser toutes les traductions de toutes les sources |
| GET | `/updateTranslations/:source` | Public | — | Synchroniser les traductions d'une source précise |
| GET | `/updateCopyrights` | Public | — | Mettre à jour les informations de droits d'auteur des traductions qui en sont dépourvues |
| GET | `/:translationKey/updateCopyright` | Public | — | Mettre à jour le droit d'auteur d'une traduction précise |
| GET | `/:translationKey/search?query=&limit=` | Public | — | Rechercher des versets dans une traduction |
| GET | `/:translationKey/books` | Public | — | Obtenir les livres d'une traduction (mise en cache locale) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | Obtenir les chapitres d'un livre (mise en cache locale) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | Obtenir les versets d'un chapitre (mise en cache locale) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | Obtenir le texte d'une plage de versets. Journalise les consultations. Certaines traductions contournent le cache pour des raisons de licence |

### Exemple : obtenir le texte de versets

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## Chansons

Chemin de base : `/content/songs`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/search?q=` | JWT | — | Rechercher des chansons par requête |
| GET | `/categories` | JWT | — | Les noms des catégories de chansons de l'église, les plus utilisées en premier |
| GET | `/:id` | JWT | — | Obtenir une chanson par son ID |
| GET | `/` | JWT | Content.Edit | Lister toutes les chansons |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des chansons (par lot). `categoryName` est nettoyé et tronqué à 50 caractères ; une valeur vide le supprime |
| POST | `/import` | JWT | — | Importer des chansons depuis FreeShow (par lot) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer une chanson |

## Détails des chansons

Chemin de base : `/content/songDetails`

Les détails des chansons sont globaux (non limités à une église). Ils représentent les métadonnées canoniques des chansons, partagées entre les églises.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir le détail d'une chanson par son ID (global) |
| GET | `/` | JWT | — | Lister les détails des chansons de l'église. Avec `?limit=&offset=&search=&category=` (l'un ou l'autre), renvoie `{ songDetails, count }`, une page de lignes avec le `songId` et le `categoryName` de chaque chanson ; `category` ne garde que les chansons de cette catégorie |
| POST | `/create` | JWT | — | Créer un détail de chanson à partir d'un ID PraiseCharts (renvoie l'existant s'il a déjà été créé). Récupère automatiquement les métadonnées depuis PraiseCharts et MusicBrainz |
| POST | `/` | JWT | — | Créer ou mettre à jour des détails de chansons (par lot) |

## Liens des détails de chanson

Chemin de base : `/content/songDetailLinks`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un lien de détail de chanson par son ID |
| GET | `/songDetail/:songDetailId` | JWT | — | Obtenir tous les liens d'un détail de chanson |
| GET | `/church/:service` | JWT | Content.Edit | Lister les liens d'un service (la valeur `service` du lien, comme `CCLI` ou `Spotify`) pour chaque chanson de la bibliothèque de l'église |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des liens de détails de chansons (par lot). Récupère automatiquement les données MusicBrainz si un lien est défini. `400` lorsque le `serviceKey` d'un lien `MusicBrainz` n'est pas un identifiant d'enregistrement (un UUID). Les détails des chansons sont partagés entre les églises ; pour les appelants sans Server.Admin, un lien existant ne peut être modifié que tant qu'aucune chanson d'une autre église n'utilise son détail de chanson (`403` sinon, et aussi lorsque l'`id` est inconnu ou que le `songDetailId` ne correspond pas au lien enregistré) ; `url` est reconstruit côté serveur à partir de `service` et de `serviceKey` pour les services que l'API connaît (comme `CCLI`, `Spotify` et `YouTube`) ; et un lien pour tout autre service, ou dont le `serviceKey` est vide ou contient des espaces, n'est accepté que sur un détail de chanson qu'aucune autre église n'utilise (`400` sinon) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un lien de détail de chanson. Sans Server.Admin, `403` lorsque le lien n'existe pas ou que son détail de chanson est utilisé par les chansons d'une autre église |

## Arrangements

Chemin de base : `/content/arrangements`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un arrangement par son ID |
| GET | `/song/:songId` | JWT | Content.Edit | Obtenir les arrangements d'une chanson |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | Obtenir les arrangements d'un détail de chanson |
| GET | `/` | JWT | Content.Edit | Lister tous les arrangements. Ajoutez `?summary=1` pour omettre les paroles (utilisé par les exports de la page Chansons, car la liste complète d'une grande bibliothèque peut dépasser la limite de réponse de 6 Mo) |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des arrangements (par lot) |
| POST | `/freeShow/missing` | JWT | — | Trouver les ID FreeShow qui n'existent pas dans l'église. Corps : `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer un arrangement (supprime aussi ses tonalités ; supprime la chanson s'il ne reste aucun arrangement) |

## Tonalités d'arrangement

Chemin de base : `/content/arrangementKeys`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:id` | Public | — | Obtenir une tonalité d'arrangement avec les données complètes de la chanson pour la vue présentateur |
| GET | `/:id` | JWT | — | Obtenir une tonalité d'arrangement par son ID |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | Obtenir les tonalités d'un arrangement |
| GET | `/` | JWT | Content.Edit | Lister toutes les tonalités d'arrangement |
| POST | `/` | JWT | Content.Edit | Créer ou mettre à jour des tonalités d'arrangement (par lot) |
| DELETE | `/:id` | JWT | Content.Edit | Supprimer une tonalité d'arrangement |

## Paramètres

Chemin de base : `/content/settings`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Obtenir les paramètres de l'utilisateur actuel |
| GET | `/` | JWT | Settings.Edit | Obtenir tous les paramètres de l'église |
| GET | `/public/:churchId` | Public | — | Obtenir les paramètres publics d'une église (renvoyés sous forme de paires clé-valeur) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | Lister les paramètres d'importation automatique des sermons de l'église. Chaque paramètre `autoImportSermons` est renvoyé sous la forme `{ id, churchId, keyName, playlistId }`, plus sa chaîne sous forme de `youtubeChannelId` ou `vimeoChannelId`. Avec `playlistId` et `channelId` tous deux fournis, seule l'importation de cette liste et de cette chaîne est renvoyée (tableau vide s'il n'y en a pas) ; `type` indique alors si `channelId` est une chaîne `youtube`, sinon il est traité comme une chaîne Vimeo |
| POST | `/my` | JWT | — | Enregistrer les paramètres au niveau de l'utilisateur (prend en charge le téléversement d'image en base64) |
| POST | `/` | JWT | Settings.Edit | Enregistrer les paramètres au niveau de l'église (prend en charge le téléversement d'image en base64). Un lot qui inclut le paramètre `blogFooterHtml` exige aussi Content.Edit (`401`) |
| DELETE | `/my/:id` | JWT | — | Supprimer un paramètre utilisateur |

## Aperçu

Chemin de base : `/content/preview`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/data/:key` | Public | — | Charger les données d'aperçu de diffusion d'une église à partir de sa clé de sous-domaine (onglets, liens, services, sermons) |

## Galerie (photos d'archive)

Chemin de base : `/content/stock`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/search` | Public | — | Rechercher des photos d'archive sur Pexels. Corps : `{ term: "church" }` |

## PraiseCharts

Chemin de base : `/content/praiseCharts`

Intégration avec PraiseCharts pour la découverte de chansons de louange et le téléchargement de partitions.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/raw/:id` | JWT | — | Obtenir les données brutes PraiseCharts d'une chanson. Renvoie `{}` lorsque PraiseCharts ne trouve aucune correspondance |
| GET | `/hasAccount` | JWT | — | Vérifier si l'utilisateur a un compte PraiseCharts lié |
| GET | `/search?q=` | JWT | — | Rechercher dans le catalogue PraiseCharts |
| GET | `/products/:id?keys=` | JWT | — | Obtenir les produits d'une chanson (depuis la bibliothèque si authentifié, sinon depuis le catalogue). Renvoie `[]` lorsqu'il n'y a aucune correspondance |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | Obtenir les données brutes d'un arrangement depuis la bibliothèque |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | Télécharger un fichier depuis PraiseCharts (PDF ou ZIP). Renvoie `{ redirectUrl }` |
| GET | `/authUrl?returnUrl=` | Public | — | Obtenir l'URL d'autorisation OAuth pour PraiseCharts |
| GET | `/access?verifier=&token=&secret=` | JWT | — | Échanger le vérificateur OAuth contre un jeton d'accès et l'enregistrer dans les paramètres de l'utilisateur |
| GET | `/library` | JWT | — | Parcourir la bibliothèque PraiseCharts de l'utilisateur |

## Assistance

Chemin de base : `/content/support`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/createAudio` | Public | — | Convertir du SSML en audio MP3 avec AWS Polly. Corps : `{ ssml: "<speak>...</speak>" }` |

## Pages connexes

- [Architecture du générateur de site web](../../architecture/website-builder.md) -- Comment les pages, sections, éléments, articles et redirections s'articulent entre les applications
- [Inscriptions aux événements](../../architecture/registrations.md) -- Modèle de données, tarification, capacité, paiement, remboursement et liste d'attente derrière les points de terminaison d'inscription
- [Stockage apporté par l'église](../../architecture/byos-storage.md) -- Les fournisseurs de stockage derrière `/content/storage` et les flux de téléversement et de téléchargement des fichiers
- [Points de terminaison Membership](./membership.md) -- Personnes, églises, groupes, rôles, autorisations
- [Points de terminaison de présence](./attendance.md) -- Suivi des services et des visites
- [Authentification et autorisations](./authentication.md) -- Flux de connexion, JWT, modèle d'autorisations
- [Structure du module](../module-structure.md) -- Organisation du code
