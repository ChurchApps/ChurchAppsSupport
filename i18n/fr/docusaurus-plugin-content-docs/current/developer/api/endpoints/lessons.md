---
title: "Points de terminaison de l'API Lessons"
description: "Référence des points de terminaison de l'API Lessons derrière Lessons.church : programmes, études, leçons, flux de lieux, playlists, fichiers, classes et horaires."
---

# Points de terminaison de l'API Lessons

<div class="article-intro">

La Lessons API (LessonsApi) est le backend de [Lessons.church](https://lessons.church). Elle contient la bibliothèque de programmes d'enseignement (programmes, études, leçons et leurs lieux), les fichiers et vidéos qui leur sont rattachés, ainsi que les classes et horaires de chaque église. C'est un service distinct de l'API principale de ChurchApps : il a sa propre URL de base et sa propre base de données, et ses routes ne portent aucun préfixe de module (`/programs`, et non `/lessons/programs`).

</div>

## URL de base

| Environnement | URL |
|-------------|-----|
| Développement local | `http://localhost:8090` |
| Production | `https://api.lessons.church` |

Les chemins de cette page sont ajoutés directement à l'URL de base, par exemple `https://api.lessons.church/programs/public`. Il n'existe pas d'instance de démonstration ou de préproduction hébergée de ce service.

L'API principale ne sert pas ces routes. Le seul pont est son [serveur MCP](../mcp.md) : un `api_call` dont le chemin commence par `/lessons/` est transmis à ce service avec ce préfixe retiré (`/lessons/programs/public` atteint `/programs/public`), en utilisant un JWT de 15 minutes signé pour l'utilisateur appelant.

## Authentification et permissions

Le service accepte le même JWT que celui émis par l'API principale. Il vérifie le jeton `Authorization: Bearer` avec le secret JWT partagé, et lit directement dans le jeton l'utilisateur, l'église, les IDs de groupes et les permissions. Il n'a pas de point de terminaison de connexion propre ; connectez-vous donc via l'API principale (voir [Authentification et permissions](./authentication.md)) et envoyez ici ce jeton. Les clés d'API (`cak_...`) ne sont pas acceptées directement ; pour celles-ci, utilisez le pont MCP ci-dessus.

La colonne **Auth** signifie :

- **Public** — le gestionnaire s'exécute de façon anonyme. Aucun jeton n'est nécessaire.
- **JWT** — envoyez le JWT comme jeton Bearer. Le gestionnaire identifie l'appelant à partir du jeton et limite son travail à l'église du jeton.

Deux permissions sont vérifiées. Toutes deux sont de simples correspondances de chaînes avec la liste de permissions du jeton ; il n'existe aucun raccourci d'administrateur de domaine, le jeton doit donc porter la permission elle-même.

| Permission | Stockée sous (API / type de contenu / action) | Utilisée pour |
|------------|------------------------------------------|----------|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | Rédaction du programme d'enseignement : programmes, études, leçons, lieux, sections, rôles, actions, paquets, ressources, fichiers, vidéos, add-ons, plans annuels, fournisseurs |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | Les classes, horaires, personnalisations et fournisseurs externes propres à une église. Affichée dans l'éditeur de rôles sous **Edit Schedules** dans le groupe **Lessons** |

Une vérification de permission échouée renvoie `401` avec un objet vide. Ce service n'utilise pas `403`.

## Conventions de requête

- **Content-Type :** les corps de requête et de réponse sont en `application/json`
- **Rattachement à l'église :** les routes authentifiées prennent l'église dans le jeton. Les routes `public` qui ont besoin d'une église la prennent dans le chemin (`/classrooms/public/church/:churchId`)
- **Enregistrements par lot :** chaque `POST` qui enregistre une ressource prend un **tableau**. Les éléments sans `id` sont créés et reçoivent un ID généré de 11 caractères ; les éléments avec un `id` sont mis à jour. Les mises à jour ne touchent que les lignes appartenant à l'église de l'appelant
- **Images :** le champ `image` des programmes, études, leçons et add-ons accepte une URL `data:image/...` lors de l'enregistrement. Le serveur stocke l'image (sous forme de fichier `.png`) et remplace le champ par son URL
- **Erreurs :** les erreurs non gérées et les routes inconnues renvoient `{ error: { message, status, timestamp, path } }`. Un gestionnaire qui lit un paramètre de requête obligatoire (comme `ids`) sans le trouver échoue ainsi avec un `500`

## Hiérarchie du contenu

Le programme d'enseignement est imbriqué. Un **fournisseur** (l'organisation qui publie, détenue par une église) possède des **programmes** ; un programme possède des **études** ; une étude possède des **leçons**. Une leçon possède des **lieux**, des variantes nommées de la leçon qui contiennent chacune leur propre contenu. Un lieu est divisé en **sections**, une section en **rôles** nommés, et un rôle en **actions** ordonnées. Une action a un `actionType` (le code traite de façon particulière `Say`, `Do`, `Play`, `Download` et `Add-on`) et peut pointer vers une ressource, un actif, une vidéo externe ou un add-on. Cette imbrication explique pourquoi la plupart des routes sont indexées par l'ID du parent : `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`.

Les médias se rattachent au même arbre. Un **paquet** est rattaché à un élément de contenu comme un programme, une étude ou une leçon (`contentType` plus `contentId`) et est compressé en un seul téléchargement. Un paquet contient des **ressources** ; une ressource a des **variantes** (d'autres versions de la ressource complète, comme la copie `WEBM` générée pour les lecteurs) et des **actifs** (des fichiers individuels ordonnés au sein de la ressource), chacun pointant vers un enregistrement de **fichier**. Les **vidéos externes** sont des vidéos hébergées par un fournisseur vidéo extérieur (le code s'intègre à Vimeo), et les **add-ons** forment un catalogue partagé d'éléments supplémentaires qu'une action peut référencer.

Côté consommateur, une église a des **classes** ; chaque classe a des **horaires** datés qui pointent vers un lieu, ou vers une leçon d'un **fournisseur externe** (un catalogue tiers dont l'URL a été enregistrée par l'église). Les **personnalisations** permettent à une église de masquer ou de réordonner les sections, rôles et actions d'un lieu sans toucher au contenu de l'éditeur. Les **plans annuels** sont une liste ordonnée de semaines d'un éditeur, chacune pointant vers une leçon.

## Ce que signifie « public »

Les routes qui contiennent `public` dans le chemin s'exécutent de façon anonyme et ignorent le filtre d'église. Qu'elles filtrent aussi sur un indicateur de publication dépend du niveau :

- **Programmes, études, leçons et plans annuels** ont un indicateur `live`, et leurs routes `public` ne renvoient que les lignes dont `live` est vrai (l'unique exception est signalée sur `GET /lessons/public/tree`). Les routes qui partent de la liste complète des programmes (la liste des programmes elle-même, les arbres de bibliothèque et de catalogue, et l'export de recherche) exigent aussi que le fournisseur du programme soit `live`.
- **Lieux, sections, rôles, actions, add-ons, vidéos externes, fournisseurs, classes, horaires et personnalisations** ne sont pas filtrés sur un indicateur de publication. Leurs routes `public` renvoient les lignes par ID ou par ID de parent telles quelles. Les routes de flux et de playlists font exception : elles vérifient que la leçon parente (et, pour les flux, l'étude) est `live`, comme indiqué sur chaque ligne.

Les sections ci-dessous commencent par les routes que les applications lisent anonymement (des programmes jusqu'aux actions, puis les add-ons, plans annuels, fournisseurs et recherche), poursuivent avec les ressources de rédaction (paquets, ressources, fichiers, vidéos, téléchargements), puis avec les ressources côté église (classes, horaires, personnalisations, fournisseurs externes), et se terminent par les routes internes et de maintenance.

## Programmes

Chemin de base : `/programs`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Lister les programmes `live` dont le fournisseur est aussi `live`, triés par `sort` |
| GET | `/public/:id` | Public | — | Obtenir un programme `live` par ID |
| GET | `/public/slug/:slug` | Public | — | Obtenir un programme `live` par slug. Renvoie `{}` lorsqu'aucun programme `live` n'a ce slug |
| GET | `/public/tree` | Public | — | Toute la bibliothèque `live` sous forme d'arbre pour les lecteurs : `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`. Chaque nœud est `{ id, name, description, image, children }` ; les nœuds de lieu en bas portent `apiUrl` (`/venues/playlistNew/:venueId`) au lieu d'enfants |
| GET | `/` | JWT | Lessons.Edit | Lister les programmes de l'église, qu'ils soient `live` ou non |
| GET | `/:id` | JWT | — | Obtenir un programme de l'église par ID |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | Lister les programmes de l'église pour un fournisseur |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des programmes (lot). Chaque élément : `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`. Un nouveau programme est rattaché automatiquement au fournisseur de l'église ; un `providerId` dans le corps est ignoré. 404 si un `id` existant envoyé avec une nouvelle image n'appartient pas à l'église |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un programme. 404 s'il n'appartient pas à l'église ; 400 avec `{ errors }` tant qu'il contient encore des études ou des fichiers. Renvoie `{ id }` |

### Exemple : lister les programmes publics

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## Études

Chemin de base : `/studies`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Lister toutes les études `live` |
| GET | `/public/:id` | Public | — | Obtenir une étude `live` par ID |
| GET | `/public/ids?ids=` | Public | — | Études `live` pour des IDs séparés par des virgules. `ids` est obligatoire |
| GET | `/public/program/:programId` | Public | — | Études `live` d'un programme, triées par `sort`. Chaque ligne a un `lessonCount`, qui compte chaque leçon de l'étude, qu'elle soit `live` ou non |
| GET | `/public/programs?ids=` | Public | — | Études `live` pour des IDs de programmes séparés par des virgules, triées par `sort`. Renvoie `[]` lorsque `ids` manque |
| GET | `/public/slug/:programId/:slug` | Public | — | Obtenir une étude `live` par ID de programme et slug. Renvoie `{}` lorsqu'aucune ne correspond |
| GET | `/` | JWT | Lessons.Edit | Lister les études de l'église, triées par `sort` |
| GET | `/:id` | JWT | — | Obtenir une étude de l'église par ID |
| GET | `/program/:programId` | JWT | Lessons.Edit | Les études de l'église d'un programme, `live` ou non, triées par `sort` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des études (lot). Chaque élément : `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`. 404 si `programId`, ou un `id` existant envoyé avec une nouvelle image, n'appartient pas à l'église. `programId` n'est enregistré qu'à la création ; une mise à jour ne déplace pas une étude |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une étude. 404 si elle n'appartient pas à l'église ; 400 avec `{ errors }` tant qu'elle contient encore des leçons ou des fichiers. Renvoie `{ id }` |

## Catégories d'études

Chemin de base : `/studyCategories`

Les lignes de catégorie regroupent les études d'un programme sous des intitulés nommés. Chaque ligne est `{ id, programId, studyId, categoryName, sort }`.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/program/:programId` | Public | — | Toutes les lignes de catégorie d'un programme, triées par `sort`. Aucun filtre `live` n'est appliqué |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | Les noms de catégories distincts utilisés dans un programme, sous forme de tableau trié de chaînes |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | Les lignes d'une catégorie dans un programme, triées par `sort` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des lignes de catégorie (lot). Chaque `programId` et `studyId` doit appartenir à l'église, sinon 404. Après l'enregistrement, la catégorie nommée dans le premier élément est renumérotée à partir de 0 selon son ordre actuel |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une ligne de catégorie. 404 si elle n'existe pas ou si son programme n'appartient pas à l'église |

## Leçons

Chemin de base : `/lessons`

Les « données de leçon développées » ci-dessous désignent `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`, où chaque lieu porte ses `sections`, chaque section ses `roles` et chaque rôle ses `actions` ; les paquets et les add-ons portent leur `file`, et les ressources portent leurs `variants` et `assets` avec leurs fichiers.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/tree?providerId=` | Public | — | Le catalogue sous forme de JSON imbriqué : `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`. Les noms de leçons sont `name: title` ; les leçons portent aussi `bottomLine`, `verse`, `parentQuestion` et `parentNote`, et l'`apiUrl` de chaque lieu est l'URL absolue de son `/venues/public/feed/:id`. Seules les études et leçons `live` sont incluses. Sans `providerId`, les programmes sont ceux qui sont `live` avec un fournisseur `live` ; avec `providerId`, tous les programmes de ce fournisseur sont renvoyés et l'indicateur `live` du programme n'est pas vérifié |
| GET | `/public/actionTree?providerId=` | Public | — | Le même arbre, descendu jusqu'aux actions : programmes, études, leçons, lieux, sections, puis `actions` sous la forme `{ id, name, actionType, roleName }` (`name` correspond aux 50 premiers caractères du contenu de l'action). Les branches sans action sont omises. `providerId` se comporte comme sur `/public/tree` |
| GET | `/public/:id` | Public | — | Données de leçon développées pour une leçon `live`. 404 si la leçon ou son étude n'est pas `live` |
| GET | `/public/ids?ids=` | Public | — | Leçons `live` pour des IDs séparés par des virgules. `ids` est obligatoire |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | Données de leçon développées, trouvées grâce aux trois slugs. Renvoie `{}` lorsque le programme, l'étude ou la leçon est absent ou n'est pas `live` |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | La même recherche, renvoyée sous la forme `{ venues }` avec chaque lieu au format de flux (voir `/venues/public/feed/:id`). Les liens vidéo expirés sont d'abord rafraîchis. Renvoie `{}` lorsque rien de `live` ne correspond |
| GET | `/public/studies?ids=` | Public | — | Leçons `live` pour des IDs d'études séparés par des virgules, triées par `sort`. Renvoie `[]` lorsque `ids` manque |
| GET | `/public/study/:studyId` | Public | — | Leçons `live` d'une étude, triées par `sort` |
| GET | `/` | JWT | Lessons.Edit | Lister les leçons de l'église, triées par `sort` |
| GET | `/:id` | JWT | — | Obtenir une leçon de l'église par ID |
| GET | `/study/:studyId` | JWT | Lessons.Edit | Les leçons de l'église d'une étude, `live` ou non, triées par `sort` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des leçons (lot). Chaque élément : `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`. 404 si `studyId`, ou un `id` existant envoyé avec une nouvelle image, n'appartient pas à l'église |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une leçon. 404 si elle n'appartient pas à l'église ; 400 avec `{ errors }` tant qu'elle contient encore des fichiers. Renvoie `{ id }` |

### Exemple : charger le catalogue public

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Lieux

Chemin de base : `/venues`

Les lieux portent les deux formats qu'utilisent les lecteurs. Le **flux** (`/public/feed/:id`) est le script d'enseignement complet avec ses fichiers. Les **playlists** (`/playlist/:venueId`, `/playlistNew/:venueId`) ne contiennent que ce qui est joué à l'écran : les actions `Play` et `Add-on`, dans l'ordre.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Un lieu avec ses `sections`, chacune avec ses `roles`, chacun avec ses `actions`. 404 si le lieu n'existe pas. L'indicateur `live` de la leçon n'est pas vérifié |
| GET | `/public/lesson/:lessonId` | Public | — | Chaque lieu d'une leçon, triés par `sort`, imbriqués de la même façon. L'indicateur `live` de la leçon n'est pas vérifié |
| GET | `/public/feed/:id` | Public | — | Le flux du lieu : `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`. Chaque section est `{ id, name, sort, materials, actions }` et chaque action `{ id, actionType, content, sort, roleId, role, files }`. Les types d'actions sont mis en minuscules, les actions `Download` sont omises des sections, et les actions `Add-on` sont signalées comme `play`. 404 si le lieu n'existe pas ou si sa leçon ou son étude n'est pas `live` |
| GET | `/public/actions/:id` | Public | — | Un résumé pour les sélecteurs : `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`. `name` correspond aux 50 premiers caractères du contenu de l'action, `seconds` est une durée estimée, et les sections sans action sont omises. 404 si le lieu n'existe pas |
| GET | `/public/planItems/:id` | Public | — | Le lieu sous forme d'éléments de plan de culte : `{ venueName, items }` avec un élément `header` dont les `children` sont un élément `lessonSection` par section, chacun avec une durée `seconds` estimée. 404 si le lieu n'existe pas |
| GET | `/public/images?ids=` | Public | — | `[{ venueId, lessonImage }]` pour des IDs de lieux séparés par des virgules. Renvoie `[]` lorsque `ids` manque |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | Playlist groupée par section : `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`. `resolution=1080` sélectionne les liens vidéo 1080p (720p sinon) ; `mode=web` renvoie les vidéos sous forme de références `provider:videoId` au lieu de liens de fichiers. Les fichiers en boucle et les fichiers dont la durée est inconnue reçoivent `seconds: 3600`. 404 si le lieu n'existe pas ou si sa leçon n'est pas `live`. Enregistre un téléchargement de playlist pour la leçon, une fois par adresse IP et par jour |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | Le même contenu au format de diapositives : `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`, un message par action jouable. Mêmes paramètres, mêmes règles de 404 et même journalisation des téléchargements que `/playlist/:venueId` |
| GET | `/` | JWT | Lessons.Edit | Lister les lieux de l'église, triés par `sort` |
| GET | `/:id` | JWT | — | Obtenir un lieu de l'église par ID |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | Les lieux de l'église d'une leçon, triés par `sort` |
| GET | `/names/classroom/:classroomId` | JWT | — | Les noms de lieux distincts des leçons programmées dans une des classes de l'église, sous forme de tableau trié de chaînes |
| GET | `/timeline?venueIds=` | JWT | — | Cartes de chronologie pour des IDs de lieux séparés par des virgules : `[{ postType: "venue", postId, studyName, name, description, image, slug }]`, où `slug` est le chemin `/programme/étude/leçon` de la leçon. Non limité à l'église de l'appelant. Renvoie `[]` lorsque `venueIds` manque |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des lieux (lot). Chaque élément : `{ id?, lessonId, name, sort }`. 404 si `lessonId` n'appartient pas à l'église |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un lieu avec ses sections, leurs rôles et leurs actions. Renvoie `{}` |

## Sections

Chemin de base : `/sections`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId` | Public | — | Les sections d'un lieu, triées par `sort` |
| GET | `/public/lesson/:lessonId` | Public | — | Les sections de chaque lieu d'une leçon, triées par `sort` |
| GET | `/public/feed/:id` | Public | — | Une section au format de flux : `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`, où `section` contient ses actions et leurs fichiers. Renvoie un corps vide lorsque la section n'existe pas. Échoue avec un `500` si la leçon, l'étude ou le programme de la section n'est pas `live` |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | Les sections de l'église pour un lieu, triées par `sort` |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | Copier une section, avec ses rôles et ses actions, dans un autre lieu. C'est un `GET` qui écrit. 401 avec `{ errors }` sauf si la section source et le lieu de destination appartiennent tous deux à l'église. Renvoie `[]` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des sections (lot). Chaque élément : `{ id?, lessonId, venueId, name, sort, materials }`. 404 si `venueId` ou `lessonId` n'appartient pas à l'église |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une section avec ses rôles et leurs actions. Renvoie `{}` |

## Rôles

Chemin de base : `/roles`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Les rôles de chaque section d'une leçon, triés par `sort` |
| GET | `/:id` | Public | — | Obtenir un rôle par ID. Cette route est anonyme et non limitée à une église, bien que son chemin ne comporte pas de segment `public` |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | Les rôles de l'église pour une section, triés par `sort` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des rôles (lot). Chaque élément : `{ id?, lessonId, sectionId, name, sort }`. 404 si `sectionId` ou `lessonId` n'appartient pas à l'église |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un rôle. Ses actions ne sont pas supprimées avec lui. Renvoie `{}` |

## Actions

Chemin de base : `/actions`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Chaque action d'une leçon, triée par `sort` |
| GET | `/public/feed/:id` | Public | — | Une action au format de flux : `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`, où `action` porte ses `files` jouables. Renvoie un corps vide lorsque l'action, son rôle ou sa section n'existe pas. Échoue avec un `500` si la leçon, l'étude ou le programme n'est pas `live` |
| GET | `/:id` | JWT | — | Obtenir une action par ID. 404 si elle n'existe pas ou appartient à une autre église |
| GET | `/role/:roleId` | JWT | Lessons.Edit | Les actions de l'église pour un rôle, triées par `sort` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des actions (lot). Chaque élément : `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`. 404 si `roleId`, `lessonId`, `resourceId`, `assetId` ou `externalVideoId` n'appartient pas à l'église. `addOnId` n'est pas vérifié, car les add-ons forment un catalogue partagé |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une action. Renvoie `{}` |

## Add-ons

Chemin de base : `/addOns`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Chaque add-on de chaque église, trié par `category` puis `name`. Les add-ons qui ont une vidéo portent aussi sa `seconds` |
| GET | `/public/:id` | Public | — | Un add-on avec sa `video` (l'enregistrement de la vidéo externe), sa `seconds` et son `file` lorsqu'il en a. Renvoie un corps vide lorsque l'add-on n'existe pas |
| GET | `/` | JWT | Lessons.Edit | Lister les add-ons de l'église, triés par `category` puis `name` |
| GET | `/:id` | JWT | — | Obtenir un add-on par ID. Non limité à l'église de l'appelant |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des add-ons (lot). Chaque élément : `{ id?, providerId, category, name, image, addOnType, fileId }`. 404 si un `id` existant envoyé avec une nouvelle image n'appartient pas à l'église |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un add-on. Renvoie `{}` |

## Plans annuels

Chemin de base : `/yearPlans`

Un plan annuel est `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`. Chaque semaine est `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`. À la lecture, les valeurs vides de `programId`, `studyId`, `studyName`, `lessonName`, `venueId` et `venueName` sont complétées à partir de la leçon. Un lieu vide est choisi parmi les lieux de la leçon : le premier dont le nom correspond à `venuePreference` (une liste de noms séparés par des virgules, essayée d'abord en correspondance exacte puis en correspondance partielle), ou à défaut le premier lieu de la leçon.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Les plans annuels `live` avec leurs semaines, triés par `sort` puis `name`. Les noms ne sont complétés qu'à partir des leçons et études `live` |
| GET | `/public/:id` | Public | — | Un plan annuel `live` avec ses semaines. 404 s'il n'existe pas ou n'est pas `live` |
| GET | `/` | JWT | Lessons.Edit | Les plans annuels de l'église avec leurs semaines, `live` ou non |
| GET | `/:id` | JWT | Lessons.Edit | Un plan annuel de l'église avec ses semaines. 404 s'il n'appartient pas à l'église |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des plans annuels (lot). Lorsqu'un élément inclut `weeks`, les semaines existantes du plan sont supprimées et remplacées par cette liste ; omettez `weeks` pour les conserver. 404 si un `id` existant n'appartient pas à l'église |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un plan annuel et ses semaines. Renvoie `{}` |

## Fournisseurs

Chemin de base : `/providers`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Lister chaque fournisseur. L'indicateur `live` du fournisseur n'est pas appliqué ici |
| GET | `/public/:id` | Public | — | Obtenir un fournisseur par ID. L'indicateur `live` du fournisseur n'est pas appliqué ici |
| GET | `/stats` | Public | — | Totaux de la bibliothèque : `{ providers, studies, lessons }`, en comptant tous les fournisseurs, les études `live` et les leçons `live` |
| GET | `/` | JWT | — | Lister les fournisseurs de l'église |
| GET | `/:id` | JWT | — | Obtenir un fournisseur de l'église par ID |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des fournisseurs (lot). Seul `name` est enregistré ; `live` ne peut pas être défini par cette route |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un fournisseur. Renvoie `{}` |

## Recherche

Chemin de base : `/search`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/export` | Public | — | Un tableau plat avec un document de recherche par programme `live` (dont le fournisseur est `live`), par étude `live` et par leçon `live`, pour construire un index de recherche côté client. Chaque document : `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`. `type` vaut `program`, `study` ou `lesson`, et `id` est préfixé par ce type (`lesson-...`). `categories` correspond aux noms de catégories de l'étude, séparés par des virgules |

## Paquets

Chemin de base : `/bundles`

Un paquet est rattaché à un élément de contenu (`contentType` plus `contentId`, comme un programme, une étude ou une leçon) et est livré sous forme d'un seul fichier zip. L'enregistrement d'un paquet, ou la modification de son contenu, le marque `pendingUpdate` ; une tâche planifiée, exécutée toutes les cinq minutes, reconstruit le zip des paquets marqués. Les routes de file ci-dessous permettent à un auteur d'inspecter cette tâche et de la relancer pour sa propre église.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Obtenir un paquet de l'église par ID |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | Les paquets de l'église rattachés au programme ou à l'étude donnés, pour choisir où placer une ressource. Les deux paramètres sont lus ; envoyez `studyId=` vide pour ne faire correspondre que le programme |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Les paquets de l'église rattachés à un élément de contenu, triés par `name` |
| GET | `/zip` | JWT | Lessons.Edit | Reconstruire maintenant le zip d'au plus cinq paquets marqués de l'église, au lieu d'attendre la tâche planifiée. Renvoie `[]` |
| GET | `/queue/health` | JWT | Lessons.Edit | État de la file de compression de l'église : `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`. `status` vaut `WARNING` lorsqu'un paquet marqué est considéré comme bloqué (son `dateModified` est absent ou date de plus d'une heure), `HIGH_LOAD` lorsque plus de 10 sont marqués, sinon `HEALTHY`. Examine jusqu'à 50 paquets marqués |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des paquets (lot). Chaque élément : `{ id?, contentType, contentId, name }`. Chaque paquet enregistré est marqué pour compression |
| POST | `/:id/rezip` | JWT | Lessons.Edit | Marquer un paquet de l'église pour compression. Renvoie `{ id, pendingUpdate: true }` |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | Effacer l'indicateur `pendingUpdate` des paquets bloqués de l'église (même test que `/queue/health`, jusqu'à 100 à la fois) sans les compresser. Renvoie `{ clearedCount, clearedBundleIds, timestamp }` |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un paquet avec ses ressources, leurs variantes et actifs, et les fichiers stockés. Renvoie `{}` |

## Ressources

Chemin de base : `/resources`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Obtenir une ressource de l'église par ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Les ressources des paquets de l'église rattachés à un élément de contenu, triées par `name` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des ressources (lot). Chaque élément : `{ id?, bundleId, name, category, loopVideo }`. 404 si `bundleId` n'appartient pas à l'église. Déplacer une ressource vers un paquet rattaché à un autre contenu déplace ses fichiers stockés, et les paquets concernés sont marqués pour compression |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une ressource avec ses variantes, ses actifs et leurs fichiers stockés, et marquer son paquet pour compression. Renvoie `{}` |

## Variantes

Chemin de base : `/variants`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Obtenir une variante de l'église par ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Les variantes de l'église pour chaque ressource d'un élément de contenu, triées par `name` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Les variantes de l'église pour une ressource, triées par `name` |
| GET | `/createWebms` | JWT | Lessons.Edit | Maintenance. Lance un transcodage WEBM pour chaque ressource, dans n'importe quelle église, qui a une variante MP4 et aucune variante `WEBM` pour l'instant. Renvoie `{}` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des variantes (lot). Chaque élément : `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`. 404 si `resourceId` n'appartient pas à l'église. Marque le paquet pour compression et lance un transcodage WEBM lorsque la ressource a un MP4 et aucune variante `WEBM` |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une variante et son fichier stocké, et marquer le paquet pour compression. Renvoie `{}` |

## Actifs

Chemin de base : `/assets`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Obtenir un actif de l'église par ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Les actifs de l'église pour chaque ressource d'un élément de contenu, triés par `sort` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Les actifs de l'église pour une ressource, triés par `sort` |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | Les actifs de l'église pour des IDs de ressources séparés par des virgules, triés par `sort`. `resourceIds` est obligatoire |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des actifs (lot). Chaque élément : `{ id?, resourceId, fileId, name, sort }`. 404 si `resourceId` n'appartient pas à l'église. Marque le paquet pour compression |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un actif et son fichier stocké, et marquer le paquet pour compression. Renvoie `{}` |

## Fichiers

Chemin de base : `/files`

Un enregistrement de fichier est `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`. `contentPath` est l'URL du fichier et est définie par le serveur. Il existe deux façons d'ajouter un fichier : envoyer son contenu en ligne vers `POST /`, ou demander une cible d'envoi avec l'une des routes `postUrl`, envoyer directement vers le stockage, puis faire un `POST /` de l'enregistrement sans `fileContents`.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister les enregistrements de fichiers de l'église |
| GET | `/:id` | JWT | — | Obtenir un enregistrement de fichier de l'église par ID |
| GET | `/cleanup` | JWT | Lessons.Edit | Maintenance. Supprime les enregistrements de fichiers de l'église que ni paquet, ni actif, ni variante ne pointe, puis supprime les objets stockés dans les dossiers de fichiers de l'église qu'aucun enregistrement restant ne pointe. Renvoie `{ paths }`, les chemins de stockage supprimés |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des enregistrements de fichiers (lot). Chaque élément : `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`. Avec `resourceId`, le fichier est classé sous cette ressource ; sinon sous `contentType` et `contentId`, qui doivent désigner un contenu que l'église possède (`program`, `study`, `lesson` ou `addOn`), sinon l'appel renvoie 401. `fileContents` est une URL de données `base64` facultative, écrite dans le stockage |
| POST | `/postUrl` | JWT | Lessons.Edit | Obtenir une cible d'envoi pré-signée pour un fichier qui appartient à une ressource. Corps : `{ resourceId, fileName }`. Renvoie `{ url, fields, key }`, valable une heure, ou `{}` lorsque le service stocke les fichiers sur le disque local |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | Identique, pour un fichier rattaché directement à un élément de contenu. Corps : `{ fileName }`. 401 si le contenu n'appartient pas à l'église |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un enregistrement de fichier. L'objet stocké n'est pas supprimé par cette route. Renvoie `{}` |

## Vidéos externes

Chemin de base : `/externalVideos`

Une vidéo externe est `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`. Les liens de lecture et de téléchargement proviennent du fournisseur vidéo et expirent ; les routes publiques les rafraîchissent donc lorsque `downloadsExpire` est dépassé.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Obtenir une vidéo externe par ID, avec des liens rafraîchis. 404 si elle n'existe pas |
| GET | `/download/:id` | Public | — | Redirige vers le lien de téléchargement 1080p de la vidéo, ou vers son lien 720p lorsqu'il n'y a pas de 1080p. 404 si la vidéo n'existe pas ou n'a aucun des deux liens. Les flux utilisent cette URL pour les téléchargements de vidéos |
| GET | `/:id` | JWT | Lessons.Edit | Obtenir une vidéo externe de l'église par ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Les vidéos externes de l'église pour un élément de contenu, triées par `name` |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des vidéos externes (lot). `contentType` et `contentId` doivent désigner un contenu que l'église possède (`program`, `study`, `lesson` ou `addOn`), sinon 404. Lorsque `videoId` est défini, la durée, les liens de lecture et de téléchargement, et la miniature sont chargés depuis le fournisseur vidéo et remplacent les valeurs envoyées |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une vidéo externe. Renvoie `{}` |

## Playlists d'add-ons

Chemin de base : `/addOnPlaylists`

Une liste nommée d'add-ons : `{ id, providerId, name }`. La source indique que ces routes, ainsi que les routes d'éléments de playlist ci-dessous, ne sont pas utilisées actuellement.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir une playlist d'add-ons par ID. Non limité à l'église de l'appelant |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des playlists d'add-ons (lot) |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer une playlist d'add-ons. Renvoie `{}` |

## Éléments de playlist d'add-ons

Chemin de base : `/addOnPlaylistItems`

La place d'un add-on dans une playlist : `{ id, playlistId, addOnId, sort }`.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtenir un élément de playlist d'add-ons par ID. Non limité à l'église de l'appelant |
| POST | `/` | JWT | Lessons.Edit | Créer ou mettre à jour des éléments de playlist d'add-ons (lot) |
| DELETE | `/:id` | JWT | Lessons.Edit | Supprimer un élément de playlist d'add-ons. Renvoie `{}` |

## Téléchargements

Chemin de base : `/downloads`

Le journal des téléchargements qui alimente les statistiques des éditeurs. Les routes de playlists l'alimentent aussi.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Enregistrer des téléchargements (lot). Chaque élément : `{ lessonId, fileId, fileName }`. Un jeton est facultatif : lorsqu'il est envoyé, l'église et l'utilisateur en proviennent ; sinon le téléchargement est enregistré sans église ni utilisateur. L'adresse IP et la date sont définies par le serveur. Lorsqu'il y a une église, ses totaux de téléchargements sont aussi transmis aux systèmes marketing que le service est configuré pour utiliser |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | Les églises distinctes ayant téléchargé depuis un programme dans la plage de dates, sous forme de `[{ churchId }]`. 401 avec `{ errors }` si le programme n'appartient pas à l'église de l'appelant. Les deux dates sont obligatoires et `endDate` est inclus |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | Nombre de téléchargements par lieu pour un programme : `[{ lat, lon, city, state, country, totalDownloads }]`. Seuls les téléchargements dont l'adresse IP a été géolocalisée sont comptés. Même règle d'accès et mêmes paramètres de date |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | Téléchargements par étude pour un programme : `[{ id, studyName, downloadCount }]`, où `downloadCount` est le nombre d'adresses IP distinctes. Même règle d'accès et mêmes paramètres de date |

## Classes

Chemin de base : `/classrooms`

Une classe est `{ id, name, recentGroupId, upcomingGroupId }`. Les deux IDs de groupes sont des IDs de groupes de l'API principale ; `GET /person` les compare aux groupes de l'appelant.

« Horaire en cours » désigne ci-dessous le premier horaire de la classe daté après la veille de `date`, c'est-à-dire la leçon du jour ou la prochaine à venir. `date` prend par défaut l'heure actuelle, au décalage fixe UTC-6.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | Public | — | Obtenir une classe par ID. Cette route est anonyme et non limitée à une église, bien que son chemin ne comporte pas de segment `public` |
| GET | `/public/church/:churchId` | Public | — | Les classes d'une église, triées par `name` |
| GET | `/public/tree/:churchId` | Public | — | Les classes d'une église sous forme de menu de lecteur : `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`. Chaque `apiUrl` est l'URL de production du `/playlistNew/:classroomId` de cette classe |
| GET | `/player/:churchId?classrooms=` | Public | — | Le même menu sans `description`, éventuellement limité aux IDs de classes séparés par des virgules dans `classrooms` |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | La playlist de l'horaire en cours de la classe, au format de section de `/venues/playlist/:venueId` (les fichiers n'ont pas de `thumbnail`), avec les personnalisations de l'église qui programme appliquées (éléments retirés écartés, ordre personnalisé utilisé). Un horaire qui pointe vers un fournisseur externe est construit à partir du flux de ce fournisseur. `resolution=1080` sélectionne les liens vidéo 1080p. 404 avec `{ error }` lorsque rien n'est programmé. Enregistre un téléchargement de playlist pour l'église, une fois par adresse IP et par jour |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | Le même contenu au format de diapositives de `/venues/playlistNew/:venueId`. 404 avec `{ error }` lorsque rien n'est programmé. Cette route ne gère pas les horaires qui pointent vers un fournisseur externe : la recherche du lieu échoue avec un `500` |
| GET | `/` | JWT | — | Lister les classes de l'église, triées par `name` |
| GET | `/person` | JWT | — | Les classes de l'église dont `recentGroupId` ou `upcomingGroupId` est l'un des groupes de l'appelant (pris dans le jeton). Renvoie `[]` lorsque l'appelant n'est dans aucun groupe |
| POST | `/` | JWT | Schedules.Edit | Créer ou mettre à jour des classes (lot) |
| DELETE | `/:id` | JWT | Schedules.Edit | Supprimer une classe. Ses horaires ne sont pas supprimés avec elle. Renvoie `{}` |

## Horaires

Chemin de base : `/schedules`

Un horaire est `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`. `scheduledDate` est stockée comme une date sans heure. Pour une leçon d'un fournisseur externe, `externalProviderId`, `programId`, `studyId`, `lessonId` et `venueId` contiennent les IDs de ce fournisseur.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/classroom/:classroomId` | Public | — | Chaque horaire d'une classe, trié par `scheduledDate` |
| GET | `/:id` | JWT | — | Obtenir un horaire par ID. 404 s'il n'existe pas ou appartient à une autre église |
| GET | `/classroom/:classroomId` | JWT | — | Les horaires de l'église pour une classe, triés par `scheduledDate` |
| POST | `/` | JWT | Schedules.Edit | Créer ou mettre à jour des horaires (lot). 404 si un `classroomId` ne correspond pas à une des classes de l'église. `venueId` n'est pas vérifié, car les classes programment des leçons publiées par d'autres églises |
| DELETE | `/:id` | JWT | Schedules.Edit | Supprimer un horaire. Renvoie `{}` |

## Personnalisations

Chemin de base : `/customizations`

Une personnalisation est `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`. `contentId` est l'ID d'une section, d'un rôle ou d'une action du lieu. Les routes de playlist lisent deux valeurs de `action` : `remove` retire cet élément, et `sort` utilise `actionContent` comme numéro de tri à la place de celui de l'éditeur.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | Les personnalisations d'une église pour un lieu. Avec `classroomId`, seules les lignes sans classe et les lignes de cette classe sont renvoyées |
| GET | `/:id` | JWT | — | Obtenir une personnalisation de l'église par ID |
| GET | `/venue/:venueId?classroomId=` | JWT | — | Les personnalisations de l'église pour un lieu, avec le même filtre facultatif `classroomId` |
| POST | `/` | JWT | Schedules.Edit | Créer ou mettre à jour des personnalisations (lot) |
| DELETE | `/:id` | JWT | Schedules.Edit | Supprimer une personnalisation. Renvoie `{}` |

## Fournisseurs externes

Chemin de base : `/externalProviders`

Un fournisseur externe est `{ id, name, apiUrl }` : un catalogue de leçons tiers qu'une église a enregistré. `apiUrl` doit renvoyer un catalogue au format de `GET /lessons/public/tree` (programmes, études, leçons, lieux), et l'`apiUrl` propre à chaque lieu doit renvoyer un flux de lieu au format de `GET /venues/public/feed/:id`. Les routes publiques ci-dessous récupèrent ces URL pour le compte de l'appelant. Les URL des fournisseurs doivent être en `https` sur un nom d'hôte public (ni adresses IP ni hôtes privés), un flux de lieu doit se trouver sur l'hôte du fournisseur lui-même (ou sur `lessons.church`), les redirections ne sont pas suivies, et chaque récupération expire après 10 secondes. Un ID de fournisseur inconnu, une récupération échouée ou un lieu absent du catalogue entraîne un `500`.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id/lessons` | Public | — | Le catalogue du fournisseur, récupéré depuis son `apiUrl` et renvoyé tel quel |
| GET | `/:id/venue/:venueId` | Public | — | Le flux d'un lieu, trouvé par ID n'importe où dans le catalogue. `bottomLine`, `verse`, `parentQuestion` et `parentNote` sont complétés à partir de la leçon du catalogue lorsque le flux les laisse vides |
| GET | `/:id/venue/:venueId/actions` | Public | — | Ce lieu sous forme de résumé d'actions, au format de `/venues/public/actions/:id` |
| GET | `/:id/venue/:venueId/planItems` | Public | — | Ce lieu sous forme d'éléments de plan de culte, au format de `/venues/public/planItems/:id` |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | Ce lieu sous forme de playlist : `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`. Seules les actions `play` sont incluses. Le lieu est trouvé en suivant les quatre IDs dans le catalogue |
| GET | `/` | JWT | — | Lister les fournisseurs externes de l'église |
| GET | `/:id` | JWT | — | Obtenir un fournisseur externe de l'église par ID |
| POST | `/` | JWT | Schedules.Edit | Créer ou mettre à jour des fournisseurs externes (lot). Chaque élément : `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | Supprimer un fournisseur externe. Renvoie `{}` |

## Routes internes et de maintenance

Ces routes existent pour l'exploitation, et non pour les applications clientes. Aucune d'elles n'est protégée par un secret partagé : les colonnes **Auth** et **Permission** constituent donc l'ensemble de leur protection. Les routes de maintenance qui appartiennent à une ressource sont listées avec elle : `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup` et `GET /variants/createWebms`.

### Santé

Chemin de base : `/`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Bannière du service : `{ name, version, status, timestamp }`. Ne touche pas à la base de données |
| GET | `/favicon.ico` | Public | — | Répond toujours `204` sans corps |
| GET | `/health` | Public | — | Contrôle de santé. Exécute une requête triviale sur la base de données et renvoie `{ status, environment, modules: { loaded }, timestamp }`. Le statut HTTP est toujours `200` ; `status` vaut `healthy` lorsque la requête fonctionne et `degraded` lorsqu'elle échoue, il faut donc lire le corps plutôt que le code de statut |

### Rappel de transcodage

Chemin de base : `/pingback`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Ne fait rien. Le gestionnaire est vide : il accepte n'importe quel corps, n'effectue aucun traitement et ne renvoie aucune donnée. Les résultats de transcodage vidéo parviennent au service sous forme d'événements de notification traités par une fonction d'arrière-plan distincte, et non par cette route |

### Détails IP

Chemin de base : `/ipDetails`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/lookup` | JWT | Lessons.Edit | Lance à la demande le rattrapage de géolocalisation des IP. Interroge jusqu'à 10 adresses IP de téléchargement qui n'ont pas encore de localisation, auprès d'un service de géolocalisation extérieur, et stocke la ville, la région, le pays, les coordonnées et le FAI que `GET /downloads/:programId/geo` présente. Agit sur toutes les églises, ne prend aucun corps et ne fait rien lorsqu'aucune clé de géolocalisation n'est configurée. Renvoie `{}` |

### Temp

Chemin de base : `/temp`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/venue/:venueId` | Public | — | Un export aplati d'un lieu, conservé dans un contrôleur que la source nomme `TempController` : `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`. Les actions `Download` sont omises et seules les actions `Play` portent des `files`. Il n'y a aucune gestion de l'absence : un lieu inconnu, ou dont la leçon, l'étude ou le programme n'est pas `live`, échoue avec un `500`. `/venues/public/feed/:id` couvre le même périmètre mais répond 404 dans ce cas |

## Pages connexes

- [Référence des points de terminaison](./index.md) — Conventions de requête et modules de l'API principale
- [Authentification et permissions](./authentication.md) — Flux de connexion et JWT accepté par ce service
- [Serveur MCP](../mcp.md) — Comment les chemins `/lessons/...` sont transmis à ce service
- [LessonsApp](../../web-apps/lessons-app.md) — L'application web Lessons.church qui appelle ces routes
