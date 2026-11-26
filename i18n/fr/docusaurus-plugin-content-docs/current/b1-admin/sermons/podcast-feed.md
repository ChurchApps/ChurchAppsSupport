---
title: "Flux de balado"
description: "Publiez vos sermons sous forme de balado depuis B1 Admin : trouvez l'adresse de votre flux, ajoutez des fichiers audio aux sermons, découvrez ce que contient le flux, et soumettez-le à Apple Podcasts ou Spotify."
---

# Flux de balado

<div class="article-intro">

B1 Admin génère automatiquement un flux RSS de balado pour votre église. Tout sermon auquel est joint un fichier audio ou vidéo direct devient un épisode, afin que les membres puissent suivre vos sermons dans Apple Podcasts, Spotify ou toute autre application de balado. Il n'y a rien à activer ; il vous suffit de joindre de l'audio à vos sermons et de transmettre l'adresse du flux aux répertoires dans lesquels vous voulez figurer.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les services** dans la section **Contenu** de votre rôle. Voir [Rôles et autorisations](../settings/roles-permissions.md) si vous n'y avez pas accès.
- Au moins un sermon avec une **URL du fichier audio** (ou un lien direct vers un fichier `.mp3`, `.m4a` ou `.mp4`). Un flux sans épisode est refusé par la plupart des répertoires.
- Téléversez votre **Logo pour fond clair** dans [Apparence](../website/appearance.md#logo-and-branding) ; il sert d'image du balado.

</div>

## Trouver l'adresse de votre flux {#finding-your-feed-url}

1. Dans B1 Admin, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Sermons** et cliquez sur **Sermons**.
2. Dans la colonne de droite, sous le panneau **Playlists**, repérez le panneau **Flux de balado**. Il affiche l'adresse de votre flux, qui se termine par `/sermons/rss/` suivi de l'identifiant de votre église, ainsi que l'indication « Soumettez cette adresse à Apple Podcasts / Spotify. Seuls les sermons avec un fichier audio ou vidéo sont inclus. »
3. Cliquez sur l'icône de copie à côté de l'adresse. Le message « Adresse du flux de balado copiée » confirme qu'elle se trouve dans votre presse-papiers.

Le flux est public et ne nécessite aucune connexion ; vous pouvez donc le coller dans n'importe quelle application de balado pour le prévisualiser avant de le soumettre quelque part.

## Quels sermons sont inclus {#which-sermons-are-included}

Le flux est construit à partir de votre bibliothèque publique de sermons chaque fois qu'une application de balado le demande ; il est donc toujours à jour. Un sermon devient un épisode lorsque :

- Il possède une **URL du fichier audio**, ou son lien vidéo est un fichier média direct se terminant par `.mp3`, `.m4a` ou `.mp4`. Les sermons qui n'intègrent qu'un lecteur YouTube, Vimeo ou Facebook sont exclus, car les applications de balado ont besoin d'un fichier téléchargeable.
- Sa **Date de publication** est aujourd'hui ou antérieure, ou il n'a pas de date de publication. Un sermon programmé pour une date future rejoint le flux à cette date.

Chaque épisode reprend le **Titre**, la **Description**, la **Date de publication**, la **Durée totale du sermon** (affichée comme durée de l'épisode) et la **Miniature** (utilisée comme image de l'épisode) du sermon. Les épisodes sont listés du plus récent au plus ancien.

:::info
Les URL de diffusion en direct permanentes pointent vers un lecteur en direct plutôt que vers un fichier ; elles sont donc exclues du flux.
:::

## Titre et image du flux {#feed-title-and-artwork}

Le titre et l'auteur du balado sont le nom de votre église tel qu'il est défini dans les [Paramètres de l'église](../settings/church-settings.md). L'image du balado est votre **Logo pour fond clair** de **Site web > Apparence** ; les répertoires de balados attendent une image carrée d'au moins 1400 x 1400 pixels, de sorte qu'un logo large peut être refusé ou recadré par certains répertoires. Le flux est publié en anglais, dans la catégorie **Religion et spiritualité > Christianisme**.

## Ajouter de l'audio à un sermon {#adding-audio-to-a-sermon}

Il existe trois façons de placer un fichier lisible sur un sermon :

- **Coller un lien.** Ouvrez le sermon avec **Modifier** et collez un lien direct vers un seul fichier MP3 ou M4A dans **URL du fichier audio (pour le balado)**, puis cliquez sur **Enregistrer**. Le lien doit pointer vers le fichier lui-même (il se termine généralement par `.mp3` ou `.m4a`), et non vers une page de balado ou une adresse de flux. Voir [Détails du sermon](./managing-sermons.md#sermon-details).
- **Téléverser un fichier.** Ouvrez un sermon déjà enregistré, cliquez sur **Téléverser l'audio** sous la case **URL du fichier audio**, choisissez un fichier MP3 ou M4A (jusqu'à 25 Mo), et l'URL est remplie pour vous. Cliquez sur **Enregistrer**.
- **Importer un balado existant.** Si vos sermons sont déjà publiés sous forme de balado ailleurs, choisissez **Ajouter une prédication > Importation en masse > Flux RSS de balado** pour importer les épisodes comme sermons audio en une seule fois. Voir [Importer des épisodes de balado](./bulk-import.md#importing-podcast-episodes).

Un sermon peut avoir à la fois une vidéo (pour votre site web et votre application) et un fichier audio (pour le flux) ; le flux utilise le fichier audio.

## Soumettre votre flux {#submitting-your-feed}

Chaque répertoire vous demande l'adresse du flux une seule fois, puis vérifie ensuite les nouveaux épisodes selon son propre calendrier.

1. **Apple Podcasts** -- Connectez-vous à Apple Podcasts Connect, ajoutez une nouvelle émission avec un flux RSS et collez l'adresse de votre flux. Apple examine les nouvelles émissions avant de les répertorier.
2. **Spotify** -- Dans Spotify pour les créateurs, choisissez d'ajouter un balado que vous hébergez déjà et collez l'adresse de votre flux ; vous confirmez la propriété par courriel.
3. **Autres applications et répertoires** (Amazon Music, Pocket Casts, Overcast, etc.) -- Chacun propose une option « ajouter un balado par RSS » qui accepte la même adresse.

Une fois répertoriés, les nouveaux sermons apparaissent dans chaque application dès qu'elle relit votre flux, habituellement quelques heures après la date de publication du sermon.

:::tip
Renseignez la **Durée totale du sermon** et une **Miniature** de forme plutôt carrée sur chaque sermon avant publication. Les applications de balado affichent la durée dans leurs listes d'épisodes et utilisent la miniature comme image de l'épisode.
:::

## Flux de balado, importation de balado et élément Balado {#podcast-feed-podcast-import-and-the-podcast-element}

B1 propose trois fonctions liées aux balados faciles à confondre :

- **Flux de balado** (cette page) publie *vos* sermons *vers* les applications de balado.
- **Importation d'un flux RSS de balado** dans [Importation en masse](./bulk-import.md#importing-podcast-episodes) copie les épisodes d'un balado que vous exploitez déjà *dans* votre bibliothèque de sermons sous forme de sermons audio.
- L'élément **Balado** de l'[éditeur de pages du site web](../website/page-editor.md) affiche les épisodes de n'importe quel flux externe sur une page de votre site web, sans les ajouter à votre bibliothèque.

## Articles connexes {#related-articles}

- [Gérer les prédications](./managing-sermons.md) -- Ajouter des sermons et joindre des fichiers audio
- [Importation en masse](./bulk-import.md) -- Importer les épisodes d'un balado existant
- [Apparence](../website/appearance.md) -- Téléverser le logo utilisé comme image du balado
- [Sermons (membres)](../../b1-church/content/sermons.md) -- Comment les membres écoutent les sermons audio dans l'application
