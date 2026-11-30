---
title: "Importation en masse"
description: "Importez en masse des vidéos de prédication depuis une chaîne YouTube ou une chaîne Vimeo, ou des épisodes de balado depuis un flux RSS, dans B1 Admin, puis classez-les dans une playlist."
---

# Importation en masse

<div class="article-intro">

La page Importation en masse vous permet de remplir rapidement votre bibliothèque de prédications en important des vidéos depuis YouTube ou Vimeo, ou des épisodes d'un flux RSS de balados. C'est le moyen le plus rapide d'intégrer vos contenus de prédication existants, plutôt que d'ajouter chaque prédication une à une.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les services** dans la section **Contenu** de votre rôle. Voir [Rôles et autorisations](../settings/roles-permissions.md) si vous n'y avez pas accès.
- Créez au moins une [playlist](./playlists.md) dans laquelle importer vos prédications ; l'importation ne s'exécutera pas sans playlist
- Ayez à portée de main l'identifiant de votre chaîne YouTube, le nom de votre chaîne Vimeo ou l'adresse de votre flux de balado

</div>

## Choisir votre source {#choosing-your-source}

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Prédications** et cliquez sur **Prédications**. Cliquez sur **Ajouter une prédication** et choisissez **Importation en masse** dans le menu. La page s'ouvre à l'adresse **/sermons/bulk**.
2. Sous **Choisir la source d'importation**, vous verrez trois options :
   - **YouTube** -- « Importer des vidéos de votre chaîne ou de vos playlists YouTube »
   - **Vimeo** -- « Importer des vidéos de votre compte Vimeo ou de vos vitrines »
   - **Flux RSS de balado** -- Importer des épisodes d'un balado comme prédications audio
3. Cliquez sur l'option de la plateforme où sont hébergées vos prédications (ou cliquez sur **Importer depuis YouTube**, **Importer depuis Vimeo** ou **Importer depuis le flux de balado** sous sa description). Cliquez sur **Retour** en haut de la page pour revenir au choix de la source.

:::tip
Vous pouvez revenir en arrière et changer de source à tout moment si vos vidéos se trouvent sur plusieurs plateformes.
:::

## Avant d'importer {#before-you-import}

Avant d'importer des vidéos, vous avez besoin d'au moins une playlist pour les organiser. Si vous n'avez encore créé aucune playlist :

1. Retournez à la page **Prédications** et repérez le panneau **Playlists**.
2. Cliquez sur **Créer la première playlist** et renseignez le titre, la description, la date de publication et la miniature.
3. Cliquez sur **Enregistrer**, puis revenez à l'importation en masse en cliquant sur **Ajouter une prédication** et en choisissant **Importation en masse**.

Voir [Playlists](./playlists.md) pour des instructions détaillées sur la création et la gestion des playlists.

## Importer depuis YouTube {#importing-from-youtube}

1. Choisissez **YouTube** et saisissez votre **identifiant de chaîne YouTube** -- l'identifiant qui commence par `UC`, comme `UCfiDl90gAfZMkgbeCqX1WiA`. Ce n'est ni le nom, ni l'identifiant personnalisé (handle), ni l'URL de votre chaîne. Dans YouTube Studio, ouvrez **Paramètres > Chaîne > Paramètres avancés** et copiez l'**identifiant de chaîne**.
2. Cliquez sur **Récupérer** (le bouton affiche **Récupération...** pendant le traitement). B1 lit les vidéos de la chaîne, les plus récentes en premier, jusqu'à 250 vidéos. Si les vidéos ne peuvent pas être chargées ou si la chaîne n'en contient aucune, le message « Impossible de charger les vidéos. Vérifiez l'identifiant de la chaîne et réessayez. » ou « Aucune vidéo n'a été trouvée pour cette chaîne. » s'affiche.
3. Un tableau liste les vidéos avec une case à cocher **Importer** et le **Titre** de chacune. Cochez la case de chaque vidéo que vous souhaitez importer.
4. Choisissez une playlist dans la liste déroulante **Importer dans la playlist**.
5. Cliquez sur **Importer**. Vous revenez au choix de la source à la fin de l'opération, et les prédications apparaissent dans votre bibliothèque.

Chaque vidéo importée devient une prédication avec son titre, sa description, sa date de publication et sa miniature, reliée à YouTube par son identifiant vidéo. Les caractères spéciaux présents dans les titres et descriptions, comme `&`, les apostrophes et les guillemets, sont conservés tels quels plutôt que sous forme de codes comme `&amp;`.

:::note
L'importation YouTube ne récupère pas la durée de chaque vidéo ; ces prédications n'ont donc pas de **Durée totale de la prédication** tant que vous ne les ouvrez pas pour en définir une. Utilisez **Récupérer** dans le formulaire **Modifier la prédication** de la prédication pour la remplir, ou saisissez-la.
:::

## Importer depuis Vimeo {#importing-from-vimeo}

1. Choisissez **Vimeo** et saisissez votre **identifiant de chaîne Vimeo**. L'importation lit une *chaîne* Vimeo : saisissez la dernière partie de l'adresse de la chaîne ; ainsi, pour `vimeo.com/channels/staffpicks`, saisissez `staffpicks`. Les vidéos qui ne se trouvent que dans votre compte ou dans une vitrine, et non dans une chaîne, ne sont pas trouvées ; ajoutez-les d'abord à une chaîne sur Vimeo.
2. Cliquez sur **Récupérer**. B1 lit chaque page de la chaîne, les plus récentes en premier. Si la chaîne ne peut pas être chargée ou ne contient aucune vidéo, un message l'indique.
3. Cochez les vidéos que vous voulez sous **Importer**, choisissez une playlist dans **Importer dans la playlist**, puis cliquez sur **Importer**.

Chaque vidéo importée devient une prédication avec son titre, sa description, sa date de publication, sa miniature et sa durée, reliée à Vimeo par son identifiant vidéo.

## Après l'importation d'une vidéo {#what-to-expect-after-a-video-import}

Si vous cliquez sur **Importer** sans avoir choisi de playlist, le message « Veuillez sélectionner une playlist » apparaît ; sans aucune vidéo cochée, c'est « Cochez au moins une vidéo à importer. ». Cliquez sur **Annuler** pour quitter sans importer.

Les importations YouTube et Vimeo ne vérifient pas si une vidéo se trouve déjà dans votre bibliothèque. Relancer la même importation crée une deuxième copie de chaque vidéo cochée ; lors d'une nouvelle exécution, cochez donc uniquement les nouvelles vidéos, ou supprimez ensuite les copies en trop avec [Supprimer la sélection](./managing-sermons.md#deleting-several-sermons-at-once).

:::info
L'importation en masse est idéale pour démarrer lorsque vous migrez depuis une autre plateforme. Pour ajouter des prédications individuelles par la suite, utilisez plutôt la page [Gérer les prédications](./managing-sermons.md).
:::

## Importer des épisodes de balado {#importing-podcast-episodes}

Si vos prédications sont publiées sous forme de balado (Spotify pour les créateurs / Anchor, Buzzsprout, Podbean, etc.), vous pouvez importer les épisodes comme prédications audio.

1. Choisissez **Flux RSS de balado** et collez l'adresse de votre flux dans **URL du flux de balado**. Où la trouver :
   - **Spotify pour les créateurs (Anchor)** -- **Paramètres** > **Disponibilité** > **Diffusion RSS**. L'adresse ressemble à `https://anchor.fm/s/…/podcast/rss`.
   - **Buzzsprout** -- le lien **Flux RSS** sur le tableau de bord de votre balado.
   - La plupart des autres hébergeurs affichent l'adresse du flux RSS dans les paramètres ou la page de diffusion du balado.
2. Cliquez sur **Récupérer**. Le nom et l'image du balado apparaissent au-dessus d'un tableau de ses épisodes (**Importer**, **Titre**, **Date de publication**), jusqu'aux 200 plus récents. Si le flux ne peut pas être chargé, n'est pas un flux RSS de balado, ou dépasse 5 Mo, le message « Impossible de charger le flux. Vérifiez l'adresse et réessayez. » apparaît ; si les épisodes du flux n'ont aucun fichier média, c'est « Aucun épisode n'a été trouvé dans ce flux. ».
3. Les nouveaux épisodes sont cochés pour vous. Les épisodes dont le fichier audio figure déjà sur une prédication de votre bibliothèque sont marqués **Déjà importé** et ne peuvent pas être cochés, afin de ne rien ajouter deux fois.
4. Décochez les épisodes que vous ne voulez pas, choisissez une playlist sous **Importer dans la playlist**, puis cliquez sur **Importer**. Sans playlist, vous voyez « Veuillez sélectionner une playlist » ; sans épisode coché, « Cochez au moins un épisode à importer. ».

Chaque épisode devient une prédication audio : son titre, sa description, sa date de publication, son image (celle de l'épisode, ou celle du balado) et sa durée sont copiés, et le fichier média de l'épisode devient l'**URL du fichier audio** de la prédication. La prédication n'a pas de fournisseur vidéo. Les membres voient **Écouter** et **Télécharger l'audio** sur ces prédications dans l'application B1, et elles sont incluses dans votre propre [flux de balado](./podcast-feed.md).

L'importation est une copie ponctuelle, et non un lien en direct vers le flux. Lorsque vous publiez de nouveaux épisodes, revenez exécuter l'importation avec la même adresse de flux ; seuls les nouveaux épisodes sont cochés.

:::note
L'importation reprend le fichier média joint à chaque épisode comme audio de la prédication, sans le convertir. Si les épisodes de votre balado sont des fichiers vidéo, il est préférable d'ajouter ces messages via YouTube, Vimeo ou [Gérer les prédications](./managing-sermons.md) pour qu'ils soient lus dans le lecteur vidéo.
:::

:::tip
Vous voulez une liste sur votre site web ou dans votre application qui reflète toujours votre balado sans réimporter ? Ajoutez l'élément **Balado** à une page de l'[éditeur de pages](../website/page-editor.md) du site web, puis ajoutez cette page comme onglet **Page** dans votre [application mobile](../settings/mobile-app.md).
:::

## Articles connexes {#related-articles}

- [Gérer les prédications](./managing-sermons.md) -- Modifier les détails des prédications importées
- [Playlists](./playlists.md) -- Créer et gérer les séries de prédications
- [Balado RSS](./podcast-feed.md) -- Publier vos prédications sous forme de balado
- [Diffusion en direct](./live-streaming.md) -- Configurer la diffusion en direct de vos services
