---
title: "Gérer les sermons"
description: "Gérez votre bibliothèque de sermons dans B1 Admin : ajoutez des sermons depuis YouTube, Vimeo ou Facebook, récupérez leurs détails, planifiez les dates de publication, joignez l'audio du podcast, et déplacez ou supprimez des sermons en masse."
---

# Gérer les sermons

<div class="article-intro">

La page Sermons affiche l'ensemble de votre bibliothèque de sermons. Depuis cette page, vous pouvez ajouter de nouveaux sermons, modifier les entrées existantes, organiser votre contenu par liste de lecture et copier l'adresse de votre flux de podcast. Chaque sermon peut être lié à une vidéo hébergée sur YouTube, Vimeo ou Facebook (ou à une URL d'intégration personnalisée) et comporter un fichier audio pour votre podcast.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous devez disposer de l'autorisation **Modifier les services** dans la section **Contenu** de votre rôle. Voir [Rôles et autorisations](../settings/roles-permissions.md) si vous n'y avez pas accès.
- Créez au moins une [liste de lecture](./playlists.md) pour y organiser vos sermons
- Ayez à portée de main les identifiants ou les URL de vos vidéos depuis YouTube, Vimeo ou Facebook

</div>

## Consulter votre bibliothèque de sermons

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Sermons**, puis cliquez sur **Sermons**. La page est également accessible à l'adresse **/sermons**.
2. La page Sermons affiche vos sermons dans un tableau avec, pour chacun, la **Liste de lecture** (ou **Aucune liste de lecture**), le titre (**Sermon**) et la **Date de publication**, du plus récent au plus ancien, avec un compte tel que « 11 sermons sur 11 ». Saisissez dans la zone **Rechercher des sermons par titre ou liste de lecture...** pour filtrer la liste ; le compte se met à jour pour indiquer le nombre de résultats, et « Aucun sermon trouvé » apparaît si rien ne correspond. Vos listes de lecture figurent dans un panneau **Listes de lecture** à côté du tableau (au-dessus sur téléphone), avec le panneau **Flux du podcast** en dessous. Cliquez sur le nom d'une liste de lecture pour n'afficher que ses sermons : la liste est mise en évidence, une puce portant son nom apparaît à côté du compte, et la zone de recherche effectue alors la recherche dans cette seule liste. Cliquez à nouveau sur la liste, ou sur le **×** de la puce, pour afficher tous les sermons. Modifier le filtre désélectionne les sermons que vous aviez cochés.
3. Survolez une ligne de sermon et cliquez sur **Modifier** pour consulter ou modifier ses détails.

Lorsque votre bibliothèque est vide, le tableau affiche « Aucun sermon pour l'instant » avec un bouton **Ajouter le premier sermon** qui ouvre le même formulaire que **Ajouter un sermon**.

## Ajouter un sermon

1. Cliquez sur le bouton **Ajouter un sermon** en haut à droite et sélectionnez **Ajouter un sermon** dans la liste déroulante. Un formulaire **Modifier le sermon** s'ouvre au-dessus de la liste, avec le titre **Nouveau sermon**, **YouTube** comme fournisseur, et une durée de 90 minutes préremplie.
2. Sélectionnez une **Liste de lecture** à laquelle rattacher le sermon (ou laissez **Aucune**).
3. Choisissez votre **Fournisseur vidéo** -- **YouTube**, **Vimeo**, **Facebook** ou **URL d'intégration personnalisée**. Nous recommandons YouTube, car il fonctionne le mieux avec le système B1.
4. Saisissez l'**ID YouTube**, l'**ID Vimeo**, l'**ID du sermon** (Facebook) ou l'**URL d'intégration du sermon** de la vidéo. Pour YouTube, Vimeo et Facebook, vous pouvez coller le lien complet de la vidéo : B1 ne conserve que l'identifiant :
   - YouTube : les liens `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/live/...`, `youtube.com/shorts/...`, `youtube.com/embed/...`, les liens mobiles `m.youtube.com` et les liens YouTube Studio `studio.youtube.com/video/.../edit` fonctionnent tous, y compris les liens de partage contenant du texte supplémentaire comme `?si=...` à la fin. L'identifiant est la chaîne qui suit `v=` (ou qui suit `/live/` ou `/shorts/`).
   - Vimeo : `vimeo.com/123456789` ou `player.vimeo.com/video/123456789`.
   - Facebook : `facebook.com/video.php?v=123456789`.
   - **URL d'intégration personnalisée** accepte l'adresse complète d'un lecteur intégrable et l'utilise telle quelle.
5. Pour YouTube et Vimeo, cliquez sur **Récupérer** à côté de la zone d'identifiant pour importer automatiquement les détails du sermon : le titre, la description, la date de publication, la durée et la vignette. Si les détails ne peuvent pas être chargés, le message « Impossible de récupérer les détails de cette vidéo. Vérifiez l'identifiant ou saisissez-les vous-même. » apparaît. Facebook et les URL personnalisées n'ont pas de bouton Récupérer ; renseignez les détails vous-même.
6. Apportez les modifications souhaitées (voir [Détails du sermon](#sermon-details)) et cliquez sur **Enregistrer**. Le formulaire se ferme et le sermon apparaît dans la liste.

:::tip
Vous pouvez aussi ajouter une URL de diffusion en direct permanente en sélectionnant **Ajouter une URL de diffusion en direct permanente** dans la liste déroulante **Ajouter un sermon**. Cela crée une connexion persistante à la diffusion en direct de votre chaîne YouTube à l'aide de votre identifiant de chaîne. Voir [Configurer votre diffusion en direct YouTube](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Modifier un sermon

1. Cliquez sur **Modifier** sur n'importe quelle ligne de sermon de votre bibliothèque pour ouvrir ses détails au-dessus de la liste. Les URL de diffusion en direct permanentes ouvrent un formulaire **Modifier l'URL de diffusion en direct permanente**, qui ne comporte ni liste de lecture ni date de publication.
2. Mettez à jour le titre, la date, la description, la vignette, la durée, les liens média ou le fichier audio selon vos besoins.
3. Cliquez sur **Enregistrer** pour appliquer vos modifications, ou sur **Annuler** pour fermer le formulaire.

Pour supprimer un sermon, ouvrez-le, cliquez sur **Supprimer** et confirmez « Voulez-vous vraiment supprimer ce sermon ? ».

### Ajouter un sermon à une autre liste de lecture

Pour afficher le même sermon dans une deuxième liste de lecture (par exemple, un sermon qui appartient à la fois à une série et à une collection « Les meilleurs »), ouvrez le sermon, cliquez sur **Ajouter à une autre liste de lecture**, choisissez la liste dans la liste déroulante qui apparaît (la liste actuelle du sermon n'est pas proposée), puis cliquez sur **Ajouter**. Cela enregistre une copie du sermon dans cette liste ; les modifications ultérieures d'une copie ne modifient donc pas l'autre.

## Supprimer plusieurs sermons à la fois {#deleting-several-sermons-at-once}

Pour nettoyer votre bibliothèque en une seule opération -- par exemple, après un import en masse qui a ramené des vidéos indésirables -- sélectionnez les sermons et supprimez-les ensemble :

1. Cochez la case au début de chaque ligne de sermon à retirer. Pour sélectionner tous les sermons de la liste, cochez la case de la ligne d'en-tête. Si vous avez d'abord saisi du texte dans la zone de recherche, seuls les sermons affichés par la recherche seront sélectionnés.
2. Cliquez sur **Supprimer la sélection** au-dessus du tableau. Le bouton indique le nombre de sermons sélectionnés, par exemple **Supprimer la sélection (3)**.
3. Dans la fenêtre **Supprimer les sermons sélectionnés**, vérifiez le nombre puis cliquez sur **Supprimer** pour confirmer, ou sur **Annuler** pour les conserver.

Une sélection peut mélanger des sermons de différentes listes de lecture et des sermons **sans liste de lecture**. Modifier le texte de recherche efface la sélection. Lorsqu'un sermon ou une liste de lecture est ouvert pour modification, les cases à cocher sont désactivées.

Si certains sermons ne peuvent pas être supprimés, le message « Certains sermons n'ont pas pu être supprimés. Veuillez réessayer. » apparaît, et ces sermons restent sélectionnés afin que vous puissiez cliquer à nouveau sur **Supprimer la sélection** pour réessayer.

:::warning
La suppression de sermons est irréversible. Les URL de diffusion en direct permanentes n'ont pas de case à cocher et ne peuvent pas être supprimées en masse ; ouvrez-en une avec **Modifier** pour la retirer.
:::

## Déplacer plusieurs sermons vers une liste de lecture {#moving-several-sermons-to-a-playlist}

Pour réorganiser votre bibliothèque en une seule opération -- par exemple, après un import en masse ou lorsque vous scindez une longue série en deux -- sélectionnez les sermons et déplacez-les ensemble :

1. Cochez la case au début de chaque ligne de sermon à déplacer, ou cochez la case de la ligne d'en-tête pour sélectionner tous les sermons de la liste. Pour travailler avec les sermons d'une seule liste de lecture, saisissez d'abord le nom de la liste dans la zone de recherche ; la liste n'affiche alors que les sermons de cette liste.
2. Cliquez sur **Déplacer vers une liste de lecture** au-dessus du tableau. Le bouton indique le nombre de sermons sélectionnés, par exemple **Déplacer vers une liste de lecture (3)**.
3. Choisissez une liste de lecture dans le menu. Pour retirer les sermons de leur liste de lecture, choisissez **Aucune liste de lecture**.

Un message tel que « 3 sermons déplacés vers Services de Pâques » confirme le déplacement, la colonne **Liste de lecture** se met à jour et la sélection est effacée. Si le déplacement échoue, le message « Certains sermons n'ont pas pu être déplacés. Veuillez réessayer. » apparaît et les sermons restent sélectionnés afin que vous puissiez réessayer. Les URL de diffusion en direct permanentes n'ont pas de case à cocher et ne peuvent pas être déplacées de cette façon.

## Détails du sermon {#sermon-details}

Chaque entrée de sermon peut comporter :

- **Liste de lecture** -- La série à laquelle appartient le sermon, ou **Aucune**. Un sermon conserve sa place dans la bibliothèque si vous supprimez ensuite sa liste de lecture ; il affiche alors **Aucune liste de lecture**.
- **Fournisseur vidéo** et identifiant vidéo -- L'endroit où la vidéo du sermon est hébergée : YouTube, Vimeo, Facebook ou une URL d'intégration personnalisée.
- **Date de publication** -- Contrôle la date à partir de laquelle le sermon est visible. Un sermon dont la date de publication est aujourd'hui ou antérieure (ou qui n'a pas de date) apparaît immédiatement sur votre site web, dans l'application membre et dans le flux du podcast ; un sermon dont la date de publication est future reste masqué partout, sauf dans B1 Admin, jusqu'à cette date. C'est ainsi que vous planifiez un sermon à l'avance. Les sermons sans date affichent **Non planifié** dans la liste et sont classés en bas.
- **Durée totale du sermon** -- La durée du sermon, saisie en **Minutes** et **Secondes**. **Récupérer** la renseigne pour les vidéos YouTube et Vimeo ; les sermons importés en masse depuis YouTube n'ont pas de durée tant que vous n'en définissez pas une. L'application membre affiche la durée à côté du sermon, et les applications de podcast l'utilisent comme durée de l'épisode.
- **Vignette** -- Une image d'aperçu affichée dans votre bibliothèque de sermons, sur votre site web et dans l'application. Cliquez sur l'image pour la recadrer ou la remplacer ; l'éditeur conserve un format 16:9 et enregistre une image de 640x360. Un sermon sans vignette utilise la vignette de sa liste de lecture.
- **Titre** -- Le nom du sermon affiché aux visiteurs.
- **Description** -- Un résumé du contenu du sermon.
- **URL du fichier audio (pour le podcast)** -- Un lien direct vers **un seul** fichier MP3 ou M4A pour ce sermon. Ce champ n'accepte pas l'adresse d'un flux de podcast : un flux collé ici ne sera pas lu. Pour importer un podcast complet, utilisez l'[import en masse](./bulk-import.md#importing-podcast-episodes). Vous pouvez coller une URL ou téléverser un fichier MP3 ou M4A (jusqu'à 25 Mo). Pour un nouveau sermon, choisissez le fichier et cliquez sur **Enregistrer** : B1 enregistre d'abord le sermon, puis y téléverse le fichier et remplit la zone. Pour un sermon déjà enregistré, choisissez le fichier, cliquez sur **Téléverser l'audio** pour remplir la zone, puis cliquez sur **Enregistrer**. Les sermons dont ce champ (ou un lien direct vers un fichier vidéo) est renseigné sont inclus dans votre [flux de podcast](./podcast-feed.md), et les membres voient **Écouter** et **Télécharger l'audio** sur ces sermons dans l'application.

## Lien vers le dernier sermon {#linking-to-the-latest-sermon}

Le site web de votre église dispose d'un lien qui ouvre toujours votre sermon le plus récent : `/sermons/latest` (par exemple, `https://votreeglise.b1.church/sermons/latest`). Il mène au sermon public ayant la date de publication la plus récente. Vous pouvez donc le placer une fois dans un menu de navigation, une lettre d'information ou une signature de courriel, sans jamais le mettre à jour. S'il n'existe aucun sermon, il ouvre la page Sermons. Voir [Sermons](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) pour ce que voient les visiteurs.

## Votre flux de podcast {#your-podcast-feed}

Dès qu'au moins un sermon comporte un fichier audio ou vidéo joint, B1 Admin génère automatiquement un flux RSS de podcast pour votre église -- il n'y a rien à activer. Vous le trouverez dans le panneau **Flux du podcast**, à côté de la liste des sermons (sous le panneau **Listes de lecture**) : cliquez sur l'icône de copie pour copier l'URL du flux, puis soumettez cette URL à Apple Podcasts, Spotify ou tout autre annuaire de podcasts. Pour savoir ce que contient le flux, d'où viennent son titre et son illustration, et comment le soumettre, voir [Flux du podcast](./podcast-feed.md).

:::info
Les sermons qui ne font que renvoyer vers un lecteur intégré (comme un identifiant de vidéo YouTube ou Vimeo) n'apparaissent pas dans le flux du podcast : les applications de podcast ont besoin d'un fichier média direct et téléchargeable. Ajoutez une **URL du fichier audio** pour inclure un sermon.
:::

## Planifier un sermon pour la diffusion en direct

Après avoir ajouté un sermon, vous pouvez le faire diffuser sur votre page de diffusion en direct à une heure de culte :

1. Dans le menu de navigation rapide, choisissez **Sermons > Heures de diffusion en direct**.
2. Ajoutez ou modifiez un culte et, sous **Paramètres vidéo**, sélectionnez votre sermon dans la liste déroulante **Sermon**. Laissez **Dernier sermon** pour toujours diffuser le sermon ayant la date de publication la plus récente.
3. Le sermon est diffusé à l'heure prévue du culte (ou plus tôt si **Démarrer la vidéo plus tôt** est défini). Voir [Diffusion en direct](./live-streaming.md).

:::info
Pour importer plusieurs sermons à la fois au lieu de les ajouter un par un, utilisez l'outil [Import en masse](./bulk-import.md) pour récupérer les vidéos directement depuis votre chaîne YouTube ou Vimeo, ou les épisodes depuis un flux de podcast.
:::

## Articles associés

- [Listes de lecture](./playlists.md) -- Organiser les sermons en séries
- [Flux du podcast](./podcast-feed.md) -- Publier vos sermons sous forme de podcast
- [Diffusion en direct](./live-streaming.md) -- Configurer votre calendrier de diffusion
- [Import en masse](./bulk-import.md) -- Importer plusieurs sermons à la fois
- [Sermons (membres)](../../b1-church/content/sermons.md) -- Comment les membres regardent et écoutent
