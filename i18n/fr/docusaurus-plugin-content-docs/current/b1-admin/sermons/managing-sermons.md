---
title: "Gérer les prédications"
description: "Gérez votre bibliothèque de prédications dans B1 Admin : ajoutez des prédications depuis YouTube, Vimeo ou Facebook, modifiez leurs détails et obtenez un flux de balados pour votre église."
---

# Gérer les prédications

<div class="article-intro">

La page Prédications affiche l'ensemble de votre bibliothèque de prédications. Vous pouvez y ajouter de nouvelles prédications, modifier les entrées existantes, organiser votre contenu par playlist et copier l'adresse de votre flux de balados. Chaque prédication peut renvoyer à une vidéo hébergée sur YouTube, Vimeo ou Facebook (ou à une URL d'intégration personnalisée) et comporter un fichier audio pour votre balado.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Modifier les services** dans la section **Contenu** de votre rôle. Voir [Rôles et autorisations](../settings/roles-permissions.md) si vous n'y avez pas accès.
- Créez au moins une [playlist](./playlists.md) pour y organiser vos prédications
- Ayez à portée de main les identifiants ou URL de vos vidéos provenant de YouTube, Vimeo ou Facebook

</div>

## Consulter votre bibliothèque de prédications {#viewing-your-sermon-library}

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Prédications** et cliquez sur **Prédications**. La page est aussi accessible à l'adresse **/sermons**.
2. La page Prédications affiche vos entrées dans un tableau avec la **Playlist** de chaque prédication (ou **Aucune playlist**), son titre (**Prédication**) et sa **Date de publication**, de la plus récente à la plus ancienne, avec un compte tel que « 11 prédications sur 11 ». Saisissez dans la case **Rechercher des prédications par titre ou playlist...** pour filtrer la liste ; le compte se met à jour pour indiquer le nombre de résultats, et « Aucune prédication trouvée » apparaît lorsqu'il n'y en a aucun. Vos playlists sont listées dans un panneau **Playlists** à côté du tableau (au-dessus sur téléphone), et le panneau **Flux de balados** se trouve sous celui-ci. Cliquez sur le nom d'une playlist pour n'afficher que ses prédications : la playlist est mise en évidence, une pastille portant son nom apparaît à côté du compte, et la case de recherche cherche alors dans cette playlist. Cliquez de nouveau sur la playlist, ou sur le **×** de la pastille, pour afficher toutes les prédications. Modifier le filtre efface les prédications que vous aviez cochées.
3. Survolez une ligne de prédication et cliquez sur **Modifier** pour afficher ou modifier ses détails.

Lorsque votre bibliothèque est vide, le tableau affiche « Aucune prédication pour l'instant » avec un bouton **Ajouter la première prédication** qui ouvre le même formulaire que **Ajouter une prédication**.

## Ajouter une prédication {#adding-a-sermon}

1. Cliquez sur le bouton **Ajouter une prédication** en haut à droite et sélectionnez **Ajouter une prédication** dans la liste déroulante. Un formulaire **Modifier la prédication** s'ouvre au-dessus de la liste, avec le titre **Nouvelle prédication**, **YouTube** comme fournisseur et une durée de 90 minutes déjà renseignée.
2. Sélectionnez une **Playlist** à laquelle rattacher la prédication (ou laissez **Aucune**).
3. Choisissez votre **fournisseur vidéo** -- **YouTube**, **Vimeo**, **Facebook** ou **URL d'intégration personnalisée**. Nous recommandons YouTube, qui fonctionne le mieux avec le système B1.
4. Saisissez l'**identifiant YouTube**, l'**identifiant Vimeo**, l'**identifiant de prédication** (Facebook) ou l'**URL d'intégration de la prédication** de la vidéo. Pour YouTube, Vimeo et Facebook, vous pouvez coller le lien complet de la vidéo ; B1 ne conserve que l'identifiant :
   - YouTube : les liens `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/embed/...` et les liens de YouTube Studio `studio.youtube.com/video/.../edit` fonctionnent tous. L'identifiant est la chaîne de caractères qui suit `v=`.
   - Vimeo : `vimeo.com/123456789` ou `player.vimeo.com/video/123456789`.
   - Facebook : `facebook.com/video.php?v=123456789`.
   - **URL d'intégration personnalisée** accepte l'adresse complète d'un lecteur intégrable et l'utilise telle quelle.
5. Pour YouTube et Vimeo, cliquez sur **Récupérer** à côté de la case de l'identifiant pour importer automatiquement les détails de la prédication : le titre, la description, la date de publication, la durée et la miniature. Si les détails ne peuvent pas être chargés, le message « Impossible de récupérer les détails de cette vidéo. Vérifiez l'identifiant ou renseignez-les vous-même. » apparaît. Facebook et les URL personnalisées n'ont pas de bouton Récupérer ; renseignez les détails vous-même.
6. Apportez les modifications souhaitées (voir [Détails d'une prédication](#sermon-details)) et cliquez sur **Enregistrer**. Le formulaire se ferme et la prédication apparaît dans la liste.

:::tip
Vous pouvez aussi ajouter une URL de diffusion en direct permanente en sélectionnant **Ajouter une URL de diffusion en direct permanente** dans la liste déroulante **Ajouter une prédication**. Cela crée une connexion permanente au direct de votre chaîne YouTube à partir de votre identifiant de chaîne. Voir [Configurer votre diffusion en direct YouTube](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Modifier une prédication {#editing-a-sermon}

1. Cliquez sur **Modifier** sur n'importe quelle ligne de prédication de votre bibliothèque pour ouvrir ses détails au-dessus de la liste. Les URL de diffusion en direct permanentes ouvrent plutôt un formulaire **Modifier l'URL de diffusion en direct permanente**, qui ne comporte ni playlist ni date de publication.
2. Mettez à jour le titre, la date, la description, la miniature, la durée, les liens média ou le fichier audio selon vos besoins.
3. Cliquez sur **Enregistrer** pour appliquer vos modifications, ou sur **Annuler** pour fermer le formulaire.

Pour supprimer une prédication, ouvrez-la, cliquez sur **Supprimer** et confirmez « Êtes-vous sûr de vouloir supprimer cette prédication ? ».

### Ajouter une prédication à une autre playlist {#adding-a-sermon-to-another-playlist}

Pour faire figurer la même prédication dans une deuxième playlist (par exemple, une prédication qui appartient à la fois à une série et à une collection « Meilleurs moments »), ouvrez la prédication, cliquez sur **Ajouter à une autre playlist**, choisissez la playlist dans la liste déroulante qui apparaît (la playlist actuelle de la prédication n'est pas proposée), puis cliquez sur **Ajouter**. Cela enregistre une copie de la prédication dans cette playlist ; les modifications apportées ultérieurement à une copie ne changent donc pas l'autre.

## Supprimer plusieurs prédications à la fois {#deleting-several-sermons-at-once}

Pour nettoyer votre bibliothèque en une seule fois -- par exemple après une importation en masse qui a ajouté des vidéos que vous ne voulez pas -- sélectionnez les prédications et supprimez-les ensemble :

1. Cochez la case au début de chaque ligne de prédication à retirer. Pour sélectionner toutes les prédications de la liste, cochez la case de la ligne d'en-tête. Si vous avez d'abord saisi du texte dans la case de recherche, seules les prédications affichées par la recherche sont sélectionnées.
2. Cliquez sur **Supprimer la sélection** au-dessus du tableau. Le bouton indique le nombre de prédications sélectionnées, par exemple **Supprimer la sélection (3)**.
3. Dans la fenêtre **Supprimer les prédications sélectionnées**, vérifiez le nombre et cliquez sur **Supprimer** pour confirmer, ou sur **Annuler** pour les conserver.

Une sélection peut mélanger des prédications de différentes playlists et des prédications sans playlist. Modifier le texte de recherche efface la sélection. Lorsqu'une prédication ou une playlist est ouverte pour modification, les cases à cocher sont désactivées.

Si certaines prédications ne peuvent pas être supprimées, le message « Certaines prédications n'ont pas pu être supprimées. Veuillez réessayer. » apparaît et ces prédications restent sélectionnées ; vous pouvez alors cliquer à nouveau sur **Supprimer la sélection** pour réessayer.

:::warning
La suppression de prédications est irréversible. Les URL de diffusion en direct permanentes n'ont pas de case à cocher et ne peuvent pas être supprimées en masse ; ouvrez-en une avec **Modifier** pour la retirer.
:::

## Déplacer plusieurs prédications vers une playlist {#moving-several-sermons-to-a-playlist}

Pour réorganiser votre bibliothèque en une seule fois -- par exemple après une importation en masse ou lorsque vous scindez une longue série en deux -- sélectionnez les prédications et déplacez-les ensemble :

1. Cochez la case au début de chaque ligne de prédication à déplacer, ou cochez la case de la ligne d'en-tête pour sélectionner toutes les prédications de la liste. Pour travailler avec les prédications d'une seule playlist, saisissez d'abord le nom de la playlist dans la case de recherche ; la liste n'affiche alors que les prédications de cette playlist.
2. Cliquez sur **Déplacer vers une playlist** au-dessus du tableau. Le bouton indique le nombre de prédications sélectionnées, par exemple **Déplacer vers une playlist (3)**.
3. Choisissez une playlist dans le menu. Pour retirer les prédications de leur playlist, choisissez **Aucune playlist**.

Un message tel que « 3 prédications déplacées vers Services de Pâques » confirme le déplacement, la colonne **Playlist** se met à jour et la sélection est effacée. Si le déplacement échoue, le message « Certaines prédications n'ont pas pu être déplacées. Veuillez réessayer. » apparaît et les prédications restent sélectionnées afin que vous puissiez réessayer. Les URL de diffusion en direct permanentes n'ont pas de case à cocher et ne peuvent pas être déplacées de cette façon.

## Détails d'une prédication {#sermon-details}

Chaque entrée de prédication peut comprendre :

- **Playlist** -- La série à laquelle appartient la prédication, ou **Aucune**. Une prédication conserve sa place dans la bibliothèque si vous supprimez plus tard sa playlist ; elle affiche alors **Aucune playlist**.
- **Fournisseur vidéo** et identifiant vidéo -- L'endroit où la vidéo est hébergée : YouTube, Vimeo, Facebook ou une URL d'intégration personnalisée.
- **Date de publication** -- Contrôle le moment où la prédication est visible. Une prédication dont la date de publication est aujourd'hui ou antérieure (ou qui n'a pas de date) apparaît immédiatement sur votre site web, dans l'application des membres et dans le flux de balados ; une prédication dont la date de publication est future reste masquée partout, sauf dans B1 Admin, jusqu'à cette date. C'est ainsi que vous planifiez une prédication à l'avance. Les prédications sans date affichent **Non planifiée** dans la liste et sont classées en bas.
- **Durée totale de la prédication** -- La durée de la prédication, saisie en **minutes** et **secondes**. **Récupérer** la renseigne pour les vidéos YouTube et Vimeo ; les prédications importées en masse depuis YouTube n'ont pas de durée tant que vous n'en avez pas défini une. L'application des membres affiche la durée à côté de la prédication, et les applications de balados l'utilisent comme durée de l'épisode.
- **Miniature** -- Une image d'aperçu affichée dans votre bibliothèque de prédications, sur votre site web et dans l'application. Cliquez sur l'image pour la recadrer ou la remplacer ; l'éditeur conserve un format 16:9 et enregistre une image de 640 x 360. Une prédication sans miniature utilise la miniature de sa playlist.
- **Titre** -- Le nom de la prédication affiché aux visiteurs.
- **Description** -- Un résumé du contenu de la prédication.
- **URL du fichier audio (pour le balado)** -- Un lien direct vers **un seul** fichier MP3 ou M4A pour cette prédication. Ce champ n'est pas destiné à l'adresse d'un flux de balados ; un flux collé ici ne se lira pas. Pour importer un balado complet, utilisez [Importation en masse](./bulk-import.md#importing-podcast-episodes). Collez une URL ou, une fois la prédication enregistrée, cliquez sur **Téléverser l'audio** pour téléverser un fichier MP3 ou M4A (jusqu'à 25 Mo) et renseigner la case automatiquement, puis cliquez sur **Enregistrer**. Les prédications dont ce champ (ou un lien direct vers un fichier vidéo) est renseigné sont incluses dans votre [flux de balados](./podcast-feed.md), et les membres voient **Écouter** et **Télécharger l'audio** sur ces prédications dans l'application.

## Lien vers la dernière prédication {#linking-to-the-latest-sermon}

Le site web de votre église dispose d'un lien qui ouvre toujours votre prédication la plus récente : `/sermons/latest` (par exemple, `https://yourchurch.b1.church/sermons/latest`). Il renvoie vers la prédication publique ayant la **Date de publication** la plus récente ; vous pouvez donc le placer une fois pour toutes dans un menu de navigation, une infolettre ou une signature de courriel, sans jamais le mettre à jour. S'il n'y a aucune prédication, il ouvre la page Prédications. Voir [Prédications](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) pour ce que voient les visiteurs.

## Votre flux de balados {#your-podcast-feed}

Dès qu'au moins une prédication dispose d'un fichier audio ou vidéo associé, B1 Admin génère automatiquement un flux RSS de balados pour votre église -- il n'y a rien à activer. Vous le trouverez dans le panneau **Flux de balados**, à côté de la liste des prédications (sous le panneau **Playlists**) : cliquez sur l'icône de copie pour copier l'URL du flux, puis soumettez cette URL à Apple Podcasts, Spotify ou tout autre répertoire de balados. Pour savoir ce que contient le flux, d'où viennent son titre et son visuel, et comment le soumettre, voir [Flux de balados](./podcast-feed.md).

:::info
Les prédications qui renvoient uniquement vers un lecteur intégré (comme un identifiant de vidéo YouTube ou Vimeo) n'apparaîtront pas dans le flux de balados : les applications de balados ont besoin d'un fichier média direct et téléchargeable. Ajoutez une **URL du fichier audio** pour inclure une prédication.
:::

## Programmer une prédication pour la diffusion en direct {#scheduling-a-sermon-for-live-stream}

Après avoir ajouté une prédication, vous pouvez la faire diffuser sur votre page de diffusion en direct à une heure de service :

1. Dans le menu de navigation rapide, choisissez **Prédications > Horaires de diffusion en direct**.
2. Ajoutez ou modifiez un service et, sous **Paramètres vidéo**, sélectionnez votre prédication dans la liste déroulante **Prédication**. Laissez **Dernière prédication** pour toujours diffuser la prédication ayant la **Date de publication** la plus récente.
3. La prédication est diffusée à l'heure prévue du service (ou plus tôt, si **Démarrer la vidéo plus tôt** est défini). Voir [Diffusion en direct](./live-streaming.md).

:::info
Pour importer plusieurs prédications à la fois au lieu de les ajouter une par une, utilisez l'outil [Importation en masse](./bulk-import.md) pour récupérer directement les vidéos de votre chaîne YouTube ou Vimeo, ou les épisodes d'un flux de balados.
:::

## Articles connexes {#related-articles}

- [Playlists](./playlists.md) -- Organiser les prédications en séries
- [Flux de balados](./podcast-feed.md) -- Publier vos prédications comme balado
- [Diffusion en direct](./live-streaming.md) -- Configurer votre calendrier de diffusion
- [Importation en masse](./bulk-import.md) -- Importer plusieurs prédications à la fois
- [Prédications (membres)](../../b1-church/content/sermons.md) -- Comment les membres regardent et écoutent
