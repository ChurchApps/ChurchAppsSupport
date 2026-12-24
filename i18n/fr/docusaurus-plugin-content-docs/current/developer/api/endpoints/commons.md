---
title: "Points de terminaison Commons"
description: "Consultez chaque route de l'API Commons derrière WorshipCommons : parcourir les chansons et les ressources, soumettre des contributions pour examen, signaler des contenus et modérer la file d'attente."
---

# Points de terminaison Commons

<div class="article-intro">

Le module Commons est le backend de [WorshipCommons](https://worshipcommons.org), une bibliothèque partagée de chansons et d'autres ressources de louange. Il sert le catalogue public, la bibliothèque enregistrée et la page d'auteur de chaque utilisateur, le flux de soumission et d'examen, les signalements de contenus publiés et les outils de modération.

</div>

**Chemin de base :** `/commons`

## Authentification et accès {#authentication-and-access}

Commons fonctionne différemment des autres modules sur trois points.

**La bibliothèque n'est pas rattachée à une église.** Tout le monde voit le même catalogue. Les enregistrements appartiennent à l'utilisateur qui les a publiés ou soumis (l'`id` utilisateur du jeton), et non au `churchId` du jeton ; tout jeton ChurchApps valide identifie donc l'appelant. Les IDs Commons sont des chaînes de 11 caractères, et non des UUID.

**L'accès anonyme est décidé route par route.** Dans les tableaux de cette page :

- **Public** signifie qu'aucun jeton n'est nécessaire. Lorsqu'une description indique qu'un jeton est facultatif, en envoyer un ajoute des données pour cet appelant.
- **JWT** signifie qu'un utilisateur connecté est requis. Un jeton absent ou invalide reçoit un `401`.

**La modération n'est pas une permission d'église.** La colonne Permission utilise ces valeurs :

| Permission | Qui passe |
|------------|------------|
| — | Toute personne sur une route Public, tout utilisateur connecté sur une route JWT |
| Asset publisher | L'éditeur principal de l'actif ou l'un de ses co-éditeurs. Toute autre personne reçoit `404` |
| Submitter or reviewer | L'utilisateur qui a créé la soumission, ou un réviseur. Toute autre personne reçoit `404` |
| Reviewer | Un administrateur serveur ou un éditeur musical. Toute autre personne reçoit `401` |
| Server.Admin | Un administrateur serveur uniquement. Un éditeur musical reçoit `403` avec `{ errors: ["Server admin required"] }`, toute autre personne `401` |

- **L'administrateur serveur** correspond à la permission `Server.Admin` (voir [Authentification et permissions](./authentication.md#server-admin)), détenue par les personnes qui exploitent le serveur : le personnel de ChurchApps sur l'API hébergée. Ce n'est pas le rôle d'administrateur propre à une église, et il n'existe aucune permission Commons qu'une église puisse accorder. La vérification lit la liste des permissions contenue dans le JWT ; le jeton doit donc être un jeton rattaché à une église et portant `Server.Admin`, comme celui qu'utilise B1Admin. Le site WorshipCommons connecte les utilisateurs au niveau utilisateur, et ce jeton ne porte aucune permission d'église. Avec ce jeton, un administrateur serveur est traité comme un utilisateur ordinaire, à deux exceptions près, qui consultent plutôt la permission dans l'appartenance : `GET /commons/admin/status` renvoie `admin: true`, et `POST /commons/songs/:id/abc` ainsi que `POST /commons/submissions/:id/submit` appliquent l'exemption de réviseur pour les chansons fermées aux modifications de la communauté.
- **L'éditeur musical** est un utilisateur dont l'`id` ou l'adresse e-mail figure dans le réglage `COMMONS_MUSIC_EDITORS` du serveur. Les éditeurs musicaux peuvent traiter la file de révision et enregistrer le verrou d'écoute, mais une approbation qui modifie les droits exige un administrateur serveur : la première publication d'un nouvel actif, une modification de `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer` ou `detail.masterLicense`, ou l'ajout d'une démo, de stems, d'un master ou d'un enregistrement d'accompagnement.
- **Le réviseur** désigne l'un ou l'autre des deux.

Les erreurs de validation sont renvoyées sous la forme `{ errors: ["message"] }`, avec des chaînes simples. De nombreuses réponses « non trouvé » et « non autorisé » sont un objet vide accompagné du code de statut.

## Chansons

Chemin de base : `/commons/songs`

Vues au format chanson sur les tables d'actifs, utilisées par le site WorshipCommons et par la recherche de chansons dans B1Admin. `GET /library`, les deux routes `/:id/library`, `POST /:id/abc` et `POST /` sont des routes de compatibilité au-dessus des routes plus récentes [Actifs](#assets) et [Soumissions](#submissions), conservées pour les clients antérieurs à celles-ci.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | Lister les chansons publiées, les plus populaires en premier. `sundayReady=true` ne garde que les chansons prêtes pour le dimanche et remplace `confidence` (un palier de confiance exact) ; `language` est un nom de langue exact, comme `English` ; `q` correspond sans tenir compte de la casse au titre, à la première ligne ou à l'auteur. Les lignes sont compactes : les champs vides sont omis, et les fichiers apparaissent sous forme d'indicateurs (`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`) et d'un `packageDir`, et non d'URL |
| GET | `/lyric-index` | Public | — | Les paroles de chaque chant publié, pour la recherche côté client : `[{ id, lyrics }]`, sans les accords, les directives ni les libellés de section. Mis en cache pendant 5 minutes |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | Vérification de doublon avant une soumission : jusqu'à 5 chansons publiées dont le titre ou la première ligne chantée correspond, sous la forme `[{ id, title, writer }]`. Un `writer` correspondant ne fait que classer un résultat plus haut. Renvoie `[]` lorsque `title` et `firstLine` sont tous deux vides |
| GET | `/mine` | JWT | — | Les chansons que l'appelant publie (en tant qu'éditeur principal ou co-éditeur), tous statuts confondus, les plus récentes en premier, chacune avec `status` et `fileUrls` |
| GET | `/library` | JWT | — | Les chansons enregistrées de l'appelant (publiées seulement), les plus récemment enregistrées en premier. Vue au format chanson de `GET /commons/assets/saved` |
| GET | `/:id` | Public | — | Une chanson publiée : ses champs et son texte ChordPro, `fileUrls` (rôle du fichier vers URL publique), les droits (`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors`, et les champs du verrou d'écoute. 404 lorsque la chanson est absente ou non publiée |
| GET | `/:id/page` | Public | — | Tout ce dont la page d'une chanson a besoin en un seul appel : `{ song, history, family, similar }`. `song` est la charge utile de `GET /:id`, `history` la chronologie des soumissions approuvées, `family` les chansons parente, sœurs et enfants liées par `parentSongId`, et `similar` jusqu'à 6 chansons dans la même langue, chacune avec une `reason` d'une phrase. 404 lorsqu'elle n'est pas publiée |
| GET | `/:id/chordpro` | Public | — | Télécharger une chanson publiée sous forme de fichier texte ChordPro (une pièce jointe `.cho` nommée d'après le titre). Compte comme un téléchargement, au plus un par adresse IP et par jour. 404 lorsqu'elle n'est pas publiée |
| GET | `/:id/lyrics` | Public | — | Télécharger les paroles d'une chanson publiée, sans accords, sous forme de pièce jointe `.txt`. Compte comme un téléchargement, de la même façon. 404 lorsqu'elle n'est pas publiée |
| POST | `/` | JWT | — | Soumission d'une chanson en un seul appel (route de compatibilité). Corps : `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`, où `files` peut contenir `demoAudio`, `sheetPdf` et `stemsZip`, chacun sous la forme `{ name, contentType, base64 }`. `language` vaut par défaut `English` et `license` par défaut `WC`. Crée une soumission en brouillon, enregistre les fichiers et la soumet à l'examen ; si cela échoue, le brouillon est supprimé. Renvoie `{ id, submissionId, title, status: "pending" }`. 400 lorsque `title`, `chordPro` ou `certified` manque ou que la validation échoue ; 409 et 429 comme pour `POST /commons/submissions/:id/submit` |
| POST | `/:id/library` | JWT | — | Enregistrer une chanson publiée dans la bibliothèque de l'appelant (route de compatibilité pour `PUT /commons/assets/:id/saved`). Renvoie `{ inLibrary: true }`. 404 lorsque l'ID ne correspond pas à une chanson publiée |
| POST | `/:id/abc` | JWT | — | Proposer une transcription ABC de la mélodie d'une chanson publiée. Corps : `{ abc }` (texte, obligatoire, 100 000 caractères au maximum ; 400 sinon). Crée une soumission `additionalFile` contenant `tune.abc` et la soumet, en renvoyant `{ id, status: "pending" }` avec l'ID de la soumission. 403 lorsque la licence de la chanson réserve toutes les modifications à son auteur et que l'appelant n'est ni l'un de ses éditeurs ni un réviseur ; 404 lorsque l'ID ne correspond pas à une chanson publiée ; 409 et 429 comme pour `POST /commons/submissions/:id/submit` |
| DELETE | `/:id/library` | JWT | — | Retirer une chanson de la bibliothèque de l'appelant. Renvoie `{ inLibrary: false }`. 404 lorsque l'ID ne correspond pas à une chanson publiée |

## Actifs {#assets}

Chemin de base : `/commons/assets`

Un actif est l'enregistrement public d'un élément de la bibliothèque, quel que soit son type ; une chanson est un actif avec des champs supplémentaires. Le `status` d'un actif est `pending` (jamais publié), `published`, `unpublished` ou `removed`.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | Rechercher les actifs publiés. `tags` est une liste séparée par des virgules, et chaque étiquette doit correspondre ; `q` correspond au nom ou à la description ; `featured=true` ne garde que les actifs mis en avant ; `sort` vaut `downloads`, `saves` ou `featured` (par défaut : les publiés les plus récents en premier) ; `pageSize` vaut 50 par défaut (maximum 200). Renvoie `{ assets, total, page, pageSize }`. Chaque actif porte `publisherName`, `files` (chacun avec un `role`) et `fileUrls` (rôle du fichier vers URL publique) |
| GET | `/saved` | JWT | — | Les actifs enregistrés de l'appelant (publiés seulement), les plus récemment enregistrés en premier, dans la même forme que les résultats de recherche |
| GET | `/mine` | JWT | — | Les actifs que l'appelant publie (en tant qu'éditeur principal ou co-éditeur), tous statuts confondus, les plus récents en premier, chacun avec `hasPendingSubmission` |
| GET | `/:id` | Public | — | Obtenir un actif avec `version` (le nombre de soumissions approuvées), `hasPendingSubmission` et, pour une chanson, les champs de chanson dans `detail`. Un jeton est facultatif : avec un jeton, la réponse ajoute `mySaved`, et les éditeurs de l'actif ainsi que les Server.Admin peuvent aussi le lire pendant qu'il est `pending` ou `unpublished` (les autres reçoivent 404). Un actif `removed` renvoie 410 avec `{ removedReason }` |
| GET | `/:id/history` | Public | — | La chronologie des soumissions approuvées de l'actif, de la plus ancienne à la plus récente : `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`. 404 lorsque l'actif n'existe pas ou est encore `pending` |
| GET | `/:id/editable` | JWT | — | L'état à partir duquel commencer une modification, dans la forme d'une `payload` de soumission : `{ name, description, tags, language, license, detail }`. 404 pour un actif `pending` ou `removed` ; un actif `unpublished` n'est renvoyé qu'à ses éditeurs et aux réviseurs |
| POST | `/:id/download` | Public | — | Compter un téléchargement (au plus un par adresse IP et par jour) et renvoyer `{ url, downloadCount }`, où `url` est l'URL publique du fichier `content` de l'actif. Un actif sans fichier `content` renvoie seulement `{ downloadCount }`. 404 lorsqu'il n'est pas publié |
| POST | `/:id/files/:name/download` | Public | — | Compter un téléchargement de la même façon et renvoyer `{ url, downloadCount }` pour un fichier actif. `:name` est le nom de fichier enregistré (encoder les barres obliques en URL) ou seulement son nom de base. 404 lorsque l'actif n'est pas publié ou n'a pas ce fichier |
| POST | `/:id/unpublish` | JWT | Asset publisher | Masquer l'actif de l'appelant : `published` devient `unpublished`, les fichiers et l'historique étant conservés. Renvoie `{ status: "unpublished" }`. 404 lorsque l'actif est absent ou que l'appelant n'est pas l'un de ses éditeurs ; 400 lorsqu'il n'est pas `published` |
| POST | `/:id/republish` | JWT | Asset publisher | Remettre en ligne l'actif de l'appelant : `unpublished` devient `published`. Renvoie `{ status: "published" }`. 404 et 400 comme pour unpublish |
| PUT | `/:id/saved` | JWT | — | Enregistrer ou désenregistrer un actif publié pour l'appelant. Corps : `{ saved }` (booléen). Renvoie `{ saved }`. 404 lorsqu'il n'est pas publié |

## Auteurs

Chemin de base : `/commons/authors`

Un auteur est la page publique d'un parolier ou d'un compositeur. Un utilisateur peut modifier celle qui est liée à son compte.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/mine` | JWT | — | La page d'auteur liée à l'appelant : `{ id, name, bio, portraitUrl, links, supportLinks }`. Renvoie `{}` lorsque l'appelant n'en a pas |
| GET | `/by-name?name=` | Public | — | La page d'auteur portant ce nom exact, dans la même forme que `/mine`. Renvoie `{}` s'il n'y en a pas |
| GET | `/:id` | Public | — | Une page d'auteur plus `songs`, les chansons publiées de l'auteur sous la forme `[{ id, title, year, language, license }]`. 404 lorsque l'auteur n'existe pas |
| PUT | `/mine` | JWT | — | Remplacer la `bio` et les `links` de l'appelant. Corps : `{ bio, links, supportLinks }` ; `bio` compte au maximum 2 000 caractères, et `links` et `supportLinks` sont des listes d'au plus 5 entrées `{ label, url }` avec des URL `http` ou `https`. Omettez `supportLinks` pour conserver ceux qui sont enregistrés. Renvoie la page enregistrée. 400 en cas d'erreur de validation ; 404 lorsqu'aucune page d'auteur n'est liée à l'appelant |

## Soumissions {#submissions}

Chemin de base : `/commons/submissions`

Une soumission est une proposition portant sur un actif : un nouvel actif, ou une modification d'un actif publié, faite par son éditeur ou par toute autre personne. Son `type` est `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording` ou `removal`, pris dans `payload.type` ou déduit. Le cycle de vie implémenté par le code est le suivant :

1. **Brouillon.** `POST /` crée la soumission au statut `draft`. Pour un nouvel actif, il crée aussi l'actif au statut `pending`, avec l'appelant comme éditeur. `PUT /:id` modifie le brouillon.
2. **Envoi des fichiers.** Chaque fichier doit porter le nom conventionnel de son rôle dans le type d'actif, comme `demoAudio.mp3` ou `tune.abc`. Appelez `POST /:id/postUrl` avec ce nom. Lorsque le serveur utilise le stockage S3, la réponse est un formulaire d'envoi pré-signé : envoyez ses `fields` et le fichier à son `url`, puis enregistrez le fichier avec `POST /:id/files` (`name`, `sizeBytes`, `contentHash`). Lorsque le serveur stocke les fichiers sur disque, la réponse pointe vers `POST /:id/upload/:name` avec `authRequired: true` : envoyez le même formulaire multipart à cette adresse avec le jeton Bearer, et l'API stocke et enregistre le fichier en une seule étape. Un fichier allant jusqu'à 1 Mo peut se passer de ces deux étapes et être envoyé en ligne en `base64` dans `POST /:id/files`. Les envois restent privés jusqu'à l'approbation.
3. **Soumission.** `POST /:id/submit` valide la charge utile et les fichiers par rapport au type d'actif et fait passer la soumission à `pending`. Une seule soumission par actif peut être en attente, un utilisateur peut en avoir 5 en attente à la fois, et il peut envoyer 20 soumissions qui créent un nouvel actif (`new`, `translation`, `arrangement`) au total, sauf si le serveur fixe une autre limite pour cet utilisateur.
4. **Examen.** Un réviseur approuve, demande des modifications ou rejette (voir [Admin (Modération)](#admin-moderation)). L'approbation fait passer la soumission à `approved`, rend en ligne les champs et fichiers proposés, et publie l'actif ; une `removal` approuvée le dépublie à la place, et une modification d'un actif dépublié le laisse dépublié. La demande de modifications renvoie la soumission en `draft` avec la note du réviseur dans `reviewNote`, les fichiers étant conservés, pour être modifiée et soumise à nouveau. Le rejet fait passer la soumission à `rejected` et supprime les fichiers proposés, ainsi que l'actif s'il n'a jamais été publié.
5. **Retrait.** `POST /:id/withdraw` ramène une soumission en attente au statut `draft`, et `DELETE /:id` supprime un brouillon. Le statut `withdrawn` n'est attribué que par le système, aux soumissions ouvertes d'un actif retiré.

Le soumissionnaire reçoit un e-mail lorsque sa soumission est reçue, approuvée, renvoyée pour modifications ou rejetée. Une tâche nocturne supprime les brouillons créés il y a plus de 14 jours.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/mine?status=` | JWT | — | Les soumissions de l'appelant, les plus récentes en premier, filtrables par `status`. Chaque ligne ajoute `assetType`, `assetName` et `assetStatus` de l'actif, ainsi que `isNewAsset` et `isThirdParty` (l'appelant n'est pas l'un des éditeurs de l'actif) |
| GET | `/licenses` | JWT | — | Les identifiants de licence accordés à l'appelant en plus de la liste standard du type d'actif, sous forme de tableau de chaînes (`[]` lorsque l'appelant n'a aucune autorisation) |
| GET | `/:id` | JWT | Submitter or reviewer | Obtenir une soumission quel que soit son statut, avec `submittedByName`, le `assetType`, `assetName` et `assetStatus` de l'actif, `isNewAsset`, `isThirdParty`, `files` (les fichiers proposés, chacun avec une `url` signée valable 2 heures sauf s'il propose une suppression) et `live` (l'actif actuel avec ses `files`, `fileUrls` et sa `payload` modifiable). 404 lorsqu'elle n'existe pas ou appartient à quelqu'un d'autre |
| GET | `/:id/preview?token=` | Public | — | La même charge utile que `GET /:id`, pour l'aperçu du produit intégré à l'écran de révision, qui n'envoie aucune session. Exige le `token` signé de la `previewUrl` renvoyée par `GET /commons/admin/submissions/:id` (valable 2 heures) ; 404 sans jeton valide |
| POST | `/` | JWT | — | Démarrer un brouillon. Corps : `{ assetType, payload, note }` pour un nouvel actif, ou `{ assetId, payload, note }` pour proposer une modification d'un actif existant. `payload` est `{ name, description, tags, language, license, type, detail }`, où `detail` contient les champs propres au type d'actif. Renvoie `{ submissionId, assetId, status: "draft" }`. 400 lorsque ni `assetId` ni un `assetType` connu n'est envoyé ; 404 lorsque l'actif est absent ou supprimé |
| PUT | `/:id` | JWT | Submitter or reviewer | Mettre à jour un brouillon. Corps : `{ payload, note }` ; une `payload` envoyée remplace entièrement celle qui est stockée. Renvoie 204. 400 lorsque la soumission n'est pas un `draft` |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | Obtenir les instructions d'envoi pour un fichier d'un brouillon. Corps : `{ name, contentType }` ; `name` doit être un nom de fichier accepté par le type d'actif (400 sinon). Renvoie `{ url, fields, method: "POST" }` : avec le stockage S3, un formulaire d'envoi pré-signé expirant au bout d'une heure et plafonné à la taille maximale de ce fichier ; avec le stockage sur disque, l'URL `upload/:name` et `authRequired: true`. 400 lorsque la soumission n'est pas un `draft` |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | Envoyer un fichier d'un brouillon par l'API : données de formulaire multipart avec un seul champ `file`, jusqu'à 50 Mo (413 au-delà). Stocke le fichier en attente et l'enregistre, en renvoyant l'enregistrement du fichier. 400 lorsque `file` manque ou est vide, que `:name` n'est pas accepté pour le type d'actif, ou que la soumission n'est pas un `draft` |
| POST | `/:id/files` | JWT | Submitter or reviewer | Enregistrer un fichier proposé sur un brouillon. Corps : `{ name, sizeBytes, contentHash }` après un envoi pré-signé, `{ name, action: "remove" }` pour proposer la suppression d'un fichier actif, ou `{ name, contentType, base64 }` pour un envoi en ligne (limite de 1 Mo). L'`action` enregistrée est `replace` lorsqu'un fichier actif de ce nom existe, sinon `add`. Renvoie l'enregistrement du fichier `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }`. 400 pour un nom que le type d'actif n'accepte pas, une suppression d'un fichier qui n'est pas actif, ou une soumission qui n'est pas un `draft` |
| POST | `/:id/submit` | JWT | Submitter or reviewer | Envoyer un brouillon à l'examen : `draft` devient `pending`. Renvoie `{ status: "pending" }`. 400 avec chaque problème de validation listé dans `errors` (champs obligatoires, licence, attestations, règles sur les fichiers, un fichier enregistré jamais envoyé) ; 409 lorsqu'un fichier identique est déjà publié sous un autre actif, ou qu'une autre soumission du même actif est en attente ; 429 lorsque le soumissionnaire a déjà 5 soumissions en attente ou a atteint la limite de nouveaux actifs |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | Ramener une soumission en attente au statut `draft` pour qu'elle puisse être modifiée ou supprimée. Renvoie `{ status: "draft" }`. 400 lorsqu'elle n'est pas `pending` |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | Retirer un fichier proposé d'un brouillon, à la fois l'enregistrement et l'envoi en attente. Renvoie 204. 400 lorsque la soumission n'est pas un `draft` |
| DELETE | `/:id` | JWT | Submitter or reviewer | Supprimer un brouillon et ses fichiers proposés. Si l'actif n'a jamais été publié et n'a pas d'autre soumission ouverte, l'actif est supprimé aussi. Renvoie 204. 400 lorsque la soumission n'est pas un `draft` |

## Signalements

Chemin de base : `/commons/reports`

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Signaler un contenu de la bibliothèque. Un jeton est facultatif. Corps : `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`. `contentText` (ce qui est signalé) et `details` sont obligatoires ; `reason` vaut `copyright` (par défaut), `ai`, `policy`, `quality` ou `other` ; un signalement de droits d'auteur exige aussi `name`, `email`, `signature` et `reporterRole`. Un appelant connecté qui envoie `reporterRole: "writer"` dépose plutôt une demande d'auteur : seuls `assetId` et `details` sont requis, et `reason` vaut `copyright` sauf si `other` est envoyé. Renvoie `{ id }` et envoie un e-mail de confirmation à l'adresse du signalement. 400 lorsqu'un champ obligatoire manque ; 429 après 3 signalements en une heure depuis une même adresse IP ou une même adresse e-mail (non appliqué lorsque l'API fonctionne dans son environnement `dev`) |

Les administrateurs serveur listent, prennent en charge et résolvent les signalements avec les routes d'administration ci-dessous.

## Admin (Modération) {#admin-moderation}

Chemin de base : `/commons/admin`

L'API de modération derrière l'onglet Commons de la page Administrateur serveur de B1Admin. Les lignes sont regroupées comme sur cet écran : la file de révision, les signalements, les actifs, puis la maintenance. Voir [Authentification et accès](#authentication-and-access) pour ce que signifient Reviewer et Server.Admin, et pourquoi certaines routes de cette section sont Public.

| Méthode | Chemin | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/status` | Public | — | Indique à un client quels outils de modération afficher sans provoquer de 401. Renvoie `{ admin: false, musicEditor: false }` aux appelants anonymes et aux utilisateurs ordinaires, et `{ admin, musicEditor, pendingCount }` à un administrateur serveur ou à un éditeur musical |
| GET | `/types` | Public | — | Le registre des types d'actifs : `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | La file de révision pour tous les types d'actifs : les soumissions au `status` demandé (par défaut `pending`), avec le score de tri le plus élevé en premier puis les plus anciennes, 100 par page. Filtrable par `product` ou `assetType`. Les lignes omettent `payload` et ajoutent `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats` (`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate` et, pour les chansons, un résumé `song` |
| GET | `/submissions/:id` | JWT | Reviewer | Détail de révision d'une soumission : la soumission avec ses `files` proposés (URL signées), l'actif `live` (`files`, `fileUrls`, `payload`, `contributors`), `diff` (`{ fields, files }` par rapport à la version en ligne), `qualityDetail`, `submitterStats`, les `detailFields` et `attestations` du type d'actif, et une `previewUrl` lorsque le type dispose d'un aperçu produit. 404 lorsque la soumission ou son actif est absent |
| POST | `/submissions/:id/approve` | JWT | Reviewer | Approuver une soumission en attente et la publier. Corps facultatif : `{ note, declineFiles }`, où `declineFiles` est `[{ name, reason }]` et désigne les fichiers proposés à exclure. Renvoie `{ status: "approved", assetId, declined }`. 400 lorsque la soumission n'est pas `pending`, que l'actif a été supprimé ou que `declineFiles` est invalide ; 403 lorsqu'un éditeur musical approuve une modification de droits |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | Renvoyer une soumission en attente au statut `draft` avec une note pour le soumissionnaire. Corps : `{ note }` (obligatoire ; les 500 premiers caractères sont conservés). Rien n'est publié ni supprimé. Renvoie `{ status: "draft" }`. 400 sans note ; 404 pour une soumission inconnue ; 409 lorsqu'elle n'est pas `pending` |
| POST | `/submissions/:id/reject` | JWT | Reviewer | Rejeter une soumission en attente. Corps : `{ reason, note }`, les deux obligatoires ; `reason` vaut `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete` ou `other`. Supprime les fichiers proposés et, lorsque rien n'a jamais été publié, l'actif. Renvoie `{ status: "rejected" }`. 400 lorsqu'un champ manque ou que la soumission n'est pas `pending` |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | Servir un envoi en attente aux lecteurs de révision et aux balises image, qui n'envoient aucun jeton. Ne fonctionne qu'avec les valeurs `exp` et `sig` d'une `url` de fichier signée (émise lorsque le serveur stocke les fichiers sur disque, valable 2 heures) et tant que la soumission est `draft` ou `pending` ; sinon 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | Lister les signalements, les plus anciens en premier, filtrables par `status` (`open`, `reviewing`, `resolved`) et `reason`. Chaque ligne ajoute le `assetName` et l'`assetStatus` de l'actif lié |
| POST | `/reports/:id/claim` | JWT | Server.Admin | Prendre en charge un signalement ouvert : `open` devient `reviewing`, avec l'appelant comme `reviewedBy`. Renvoie `{ status: "reviewing" }`. 400 lorsque le signalement n'est pas `open` |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | Résoudre un signalement. Corps : `{ resolution, action, note }` ; `resolution` vaut `upheld`, `dismissed` ou `duplicate`, et `action` vaut `none` (par défaut), `unpublish` ou `remove`, appliqué à l'actif lié. Envoie un e-mail au signaleur, et aux éditeurs de l'actif lorsque celui-ci est retiré. Renvoie `{ status: "resolved" }`. 400 pour une valeur inconnue, un signalement déjà résolu, ou une action sur un signalement sans actif lié |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | Parcourir les actifs quel que soit leur statut, les plus récemment modifiés en premier, 100 par page. `q` correspond à une partie du nom ou à un ID d'actif exact. Chaque ligne ajoute `publishers` (`[{ id, name }]`), `publisherName` et `typeLabel` |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | Remplacer les éditeurs d'un actif. Corps : `{ userIds }`, une liste d'au plus 20 IDs d'utilisateurs ; le premier devient l'éditeur principal et les suivants des co-éditeurs. Renvoie `{ publishers: [{ id, name }] }`. 400 pour une liste mal formée |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | Masquer un actif publié : `published` devient `unpublished` avec la raison `policy`, les fichiers et l'historique étant conservés. Renvoie `{ status: "unpublished" }`. 400 lorsqu'il n'est pas `published` |
| POST | `/assets/:id/republish` | JWT | Server.Admin | Remettre en ligne un actif dépublié : `unpublished` devient `published`. Renvoie `{ status: "published" }`. 400 lorsqu'il n'est pas `unpublished` |
| POST | `/assets/:id/remove` | JWT | Server.Admin | Retirer définitivement un actif. Corps : `{ reason }`, `copyright` ou `policy`. Supprime ses fichiers, fait passer ses soumissions ouvertes à `withdrawn`, et fixe le statut à `removed` ; l'ID est conservé afin que `GET /commons/assets/:id` réponde 410 avec la raison. Renvoie `{ status: "removed" }`. 400 pour toute autre raison ou pour un actif déjà supprimé |
| POST | `/assets/:id/feature` | JWT | Server.Admin | Basculer l'indicateur `featured` de l'actif. Renvoie `{ featured }` avec la nouvelle valeur |
| GET | `/authors?q=` | JWT | Server.Admin | Rechercher des auteurs par nom : `[{ id, name, userId, userName }]`, où `userId` est le compte lié ou null. `q` doit comporter au moins 2 caractères, sinon `[]` |
| POST | `/authors/link` | JWT | Server.Admin | Lier un compte à un auteur afin que cette personne puisse modifier la page de l'auteur, ou le délier. Corps : `{ name, userId }`, avec `userId: null` pour délier. Renvoie `{ id, name, userId, userName }`. `400` pour un nom manquant ou un identifiant mal formé, `404` lorsque l'auteur ou le compte est introuvable, `409` lorsque le lien est en conflit avec un lien existant |
| POST | `/songs/:id/listen` | JWT | Reviewer | Enregistrer le verrou d'écoute d'une chanson. Corps : `{ keys }`, une liste d'au plus 12 noms de tonalité comme `G`, `Bb` ou `F#m`. La chanson passe à `sunday-ready` lorsque les tonalités couvrent chaque tonalité publiée et que la chanson fournit une partition, des accords et des diapositives ; une liste vide efface l'enregistrement et restaure le palier calculé. Renvoie le détail de la chanson. 400 pour une liste invalide ; 404 lorsque la chanson est absente ou supprimée |
| POST | `/sync-audio` | JWT | Server.Admin | Maintenance, sans corps. Pour chaque chanson publiée ayant déjà une sortie audio enregistrée, liste le dossier `output/audio` de la chanson dans le stockage et enregistre tout fichier `.zip` ou `.m4a` qui s'y trouve sans enregistrement de fichier. Renvoie `{ scanned, added }` |
| POST | `/sync-output` | JWT | Server.Admin | Maintenance, pour la tâche de publication du pipeline de contenu après qu'elle a envoyé les fichiers générés d'une chanson. Corps : `{ ids }`, de 1 à 20 IDs de chansons (400 sinon). Pour chaque chanson, enregistre les fichiers générés trouvés dans le dossier `output/` du paquet, supprime les enregistrements des fichiers générés qui n'existent plus, et remplit `scoreSource`, `confidence`, `singTimeSeconds`, ainsi qu'un `bpm` ou un `songKey` vide à partir de ces fichiers. Renvoie une table des ID de chansons vers `{ added, removed }`, ou `null` pour une chanson sans paquet à lire. La première fois que les fichiers générés d'une chanson sont enregistrés, le soumissionnaire reçoit l'e-mail d'approbation que l'approbation avait retenu |
| POST | `/score-missing` | JWT | Server.Admin | Maintenance, sans corps. Lance le notateur de qualité par LLM sur jusqu'à 8 chansons sans score de qualité, ou avec seulement un score heuristique d'exhaustivité, et enregistre le résultat comme score de triage réservé aux réviseurs. Renvoie `{ scored, remaining }` ; `remaining` vaut 1 tant que d'autres chansons attendent, donc répétez l'appel jusqu'à ce qu'il vaille 0. 503 lorsque le serveur n'a pas de clé d'API LLM configurée |

Les trois routes de maintenance réparent ou complètent des données et ne font pas partie de la modération courante. Seul un administrateur serveur peut les lancer, et un éditeur musical reçoit `403`. Rien dans l'API n'appelle `sync-audio` ou `score-missing` selon un calendrier ; les deux peuvent être répétées sans risque. `sync-output` s'exécute aussi sans appel : une minuterie applique la même synchronisation toutes les 30 minutes aux chansons publiées approuvées au cours des 7 derniers jours.

## Pages connexes

- [Contenu Commons](../../architecture/commons.md) — Le modèle de données des actifs, le cycle de vie des soumissions et l'emplacement de la modération
- [Référence des points de terminaison](./index.md) — URL de base, conventions de requête et index des modules
- [Authentification et permissions](./authentication.md) — Flux de connexion, JWT et modèle de permissions
- [Vue d'ensemble de WorshipCommons](../../../worship-commons/index.md) — À quoi ressemble la bibliothèque pour les églises et les auteurs
