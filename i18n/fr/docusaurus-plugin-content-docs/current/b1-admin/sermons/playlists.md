---
title: "Playlists"
description: "Regroupez vos prédications en séries dans B1 Admin pour que les visiteurs de votre site web B1.church et de l'application membre puissent parcourir et suivre chaque série dans l'ordre."
---

# Playlists

<div class="article-intro">

Les playlists vous permettent d'organiser vos prédications en séries ou en collections. Lorsque les visiteurs parcourent votre bibliothèque de prédications sur votre site web B1.church ou dans l'application membre, les playlists les aident à trouver et à suivre une série complète de prédications dans le bon ordre. La miniature d'une playlist remplace aussi celle de toute prédication qui n'a pas sa propre image.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les services** dans la section **Contenu** de votre rôle. Voir [Rôles et autorisations](../settings/roles-permissions.md) si vous n'y avez pas accès.
- Ayez prêts un titre, une description et une image miniature au format 16:9 (1280x720 pixels recommandé) pour votre playlist

</div>

## Consulter les playlists {#viewing-playlists}

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Prédications** et cliquez sur **Prédications**.
2. Repérez le panneau **Playlists** dans la colonne de droite de la page **Prédications** (au-dessus du panneau **Flux de balado**).
3. Le panneau liste vos playlists par titre, la **Date de publication** la plus récente en premier, avec un compte à côté du titre **Playlists**. Lorsque vous en avez plus de cinq, une case **Rechercher des playlists...** apparaît au-dessus de la liste ; elle recherche dans le titre et dans la description. Si rien ne correspond, vous voyez « Aucune playlist ne correspond à votre recherche ».

Survolez une playlist pour afficher son bouton **Modifier**.

## Créer une playlist {#creating-a-playlist}

1. Cliquez sur **Ajouter une playlist** en haut du panneau **Playlists** ou, si vous n'avez encore aucune playlist, sur **Créer la première playlist** dans le panneau vide. Un formulaire **Créer une nouvelle playlist** s'ouvre au-dessus du panneau. (Si un formulaire de prédication était ouvert, il se ferme.)
2. Sous **Informations de base**, saisissez un **Titre de la playlist** -- par exemple, le titre de la série de prédications comme « Les fondations de la foi » ou « L'été dans les Psaumes » -- ainsi qu'une **Description** pour donner aux visiteurs un bref aperçu de la série.
3. Sous **Publication et calendrier**, définissez la **Date de publication**. Les nouvelles playlists commencent à la date du jour. Voir [Ce que fait la date de publication](#what-the-publish-date-does) ci-dessous.
4. Sous **Image miniature**, cliquez sur **Ajouter une miniature**. Un éditeur d'image s'ouvre au-dessus du formulaire : choisissez une image, recadrez-la en 16:9, puis cliquez sur son bouton d'enregistrement. Le formulaire affiche la nouvelle image et le bouton devient **Changer la miniature**. « Taille recommandée : 1280x720 pixels (rapport d'aspect 16:9) ».
5. Cliquez sur **Enregistrer** pour créer votre playlist, ou sur **Annuler** pour l'abandonner.

:::tip
Créez vos playlists avant d'ajouter des prédications. Vous pourrez ainsi affecter chaque prédication à la bonne playlist au fur et à mesure, sans avoir à tout réorganiser par la suite.
:::

## Modifier une playlist {#editing-a-playlist}

1. Survolez une playlist dans le panneau **Playlists** et cliquez sur **Modifier**. Le formulaire **Modifier la playlist** s'ouvre au-dessus du panneau.
2. Changez les champs souhaités. Utilisez **Changer la miniature** pour recadrer une nouvelle image.
3. Cliquez sur **Enregistrer**, ou sur **Annuler** pour laisser la playlist telle qu'elle était.

## Supprimer une playlist {#deleting-a-playlist}

1. Ouvrez la playlist avec **Modifier** et cliquez sur **Supprimer**.
2. Confirmez « Êtes-vous sûr de vouloir supprimer cette playlist ? ».

La suppression d'une playlist ne supprime pas les prédications qu'elle contient. Elles restent dans votre bibliothèque et affichent **Aucune playlist** dans la liste des prédications, afin que vous puissiez ouvrir chacune et l'affecter à une autre playlist. Supprimez les prédications elles-mêmes avec [Supprimer la sélection](./managing-sermons.md#deleting-several-sermons-at-once) si vous ne voulez pas les conserver.

## Ce que fait la date de publication {#what-the-publish-date-does}

La **Date de publication** de la playlist ordonne vos playlists (les plus récentes en premier, dans B1 Admin comme dans l'application membre) et s'affiche à côté de la série dans l'application. Elle ne masque pas la playlist : une playlist est listée dès que vous l'enregistrez. Pour retenir une série jusqu'au jour du lancement, donnez plutôt à ses *prédications* une **Date de publication** future -- une prédication reste absente de votre site web, de l'application et du flux de balado jusqu'à l'arrivée de sa propre date de publication. Voir [Détails de la prédication](./managing-sermons.md#sermon-details).

## Ajouter des prédications à une playlist {#adding-sermons-to-a-playlist}

Lorsque vous [ajoutez ou modifiez une prédication](./managing-sermons.md), vous l'affectez à une playlist à l'aide de la liste déroulante **Playlist** (ou laissez-la sur **Aucune**). Toutes les prédications affectées à la même playlist sont regroupées et affichées de la plus récente à la plus ancienne sur votre site web et dans l'application. Pour faire figurer une prédication dans une deuxième série également, ouvrez-la et utilisez **Ajouter à une autre playlist**, ce qui enregistre une copie de la prédication dans cette playlist.

:::info
Vous pouvez aussi affecter des prédications à des playlists pendant l'[importation en masse](./bulk-import.md). Choisissez une playlist dans la liste déroulante **Importer dans la playlist** avant de cliquer sur **Importer** ; une playlist est obligatoire à cet endroit.
:::

## Affichage des playlists pour les membres {#how-playlists-appear-to-members}

Les playlists sont affichées sur votre site web B1.church et dans l'application membre sous forme de collections consultables. Les visiteurs peuvent :

- Voir d'un coup d'œil toutes les séries de prédications disponibles, chacune avec sa miniature
- Cliquer sur une playlist pour afficher toutes les prédications de cette série, de la plus récente à la plus ancienne
- Regarder ou écouter les prédications dans l'ordre

Voir [Prédications (membres)](../../b1-church/content/sermons.md) pour la vue des membres.

## Articles connexes {#related-articles}

- [Gérer les prédications](./managing-sermons.md) -- Ajouter des prédications individuelles à vos playlists
- [Importation en masse](./bulk-import.md) -- Importer plusieurs prédications et les affecter à des playlists
- [Flux de balado](./podcast-feed.md) -- Publier vos prédications sous forme de balado
