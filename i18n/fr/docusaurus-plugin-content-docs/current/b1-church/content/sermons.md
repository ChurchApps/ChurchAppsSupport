---
title: "Parcourir les sermons sur le site web de votre église B1.church"
sidebar_label: "Sermons"
description: "Parcourez et regardez les sermons enregistrés de la bibliothèque de votre église sur le site B1.church, regroupés par série ou liste de lecture. Connexion non requise."
---

# Sermons

<div class="article-intro">

La page Sermons vous permet de parcourir et de regarder les sermons enregistrés de votre église. La bibliothèque de sermons de votre église est affichée selon l'apparence et la mise en page que votre église a configurées, de sorte que l'aspect général correspond à l'identité visuelle de votre église.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Aucune connexion n'est nécessaire pour consulter les sermons. La page Sermons est accessible à tous.
- Votre église doit avoir ajouté du contenu de sermons via son portail d'administration.

</div>

## Parcourir les sermons sur le site web {#browsing-sermons-on-the-website}

1. Accédez à la page **Sermons** depuis la navigation du site de votre église.
2. La page s'ouvre sur **Listes de lecture** : une carte pour chaque série de sermons de votre église, avec son image et son titre.
3. Cliquez sur une liste de lecture pour voir les sermons qu'elle contient, chacun avec son image et son titre.
4. Cliquez sur un sermon pour le lire sur la page (un sermon sans lien vidéo ouvre ses détails sans lecteur).

Les boutons au-dessus de la liste (**Listes de lecture**, puis le nom de la liste, puis le titre du sermon) vous permettent de revenir d'une étape en arrière. Votre église peut choisir d'autres mises en page pour sa page de sermons -- une grille ou une liste de sermons, ou le dernier sermon mis en avant en haut -- avec un bouton **Retour** après avoir lu un sermon. Les sermons peuvent être des vidéos hébergées sur des plateformes comme YouTube, Vimeo ou Facebook.

Chaque sermon possède aussi sa propre page à l'adresse `/sermons/` suivie de l'identifiant du sermon, que vous pouvez partager ou ajouter à vos favoris. Elle affiche la vidéo (ou un lecteur audio pour un sermon audio seul), le nom de la série, le titre, la date et la description. Sous le lecteur, **Partager** envoie l'adresse de la page (« Lien copié dans le presse-papiers » si votre appareil ne peut pas partager), et un sermon avec une **URL du fichier audio** affiche aussi **Télécharger l'audio**, qui enregistre le fichier audio sous le titre du sermon en un clic, même lorsque l'audio est hébergé par votre service de podcast plutôt que téléversé dans B1.

Pour toujours accéder au sermon le plus récent, utilisez `/sermons/latest` sur le site de votre église (par exemple, `https://yourchurch.b1.church/sermons/latest`). Cette adresse ouvre la page du sermon ayant la date de publication la plus récente ; le même lien reste donc à jour chaque semaine. Si votre église n'a encore aucun sermon, elle ouvre plutôt la page Sermons.

Un sermon sans sa propre image affiche plutôt l'image de sa série (liste de lecture), sur sa page, dans les aperçus de liens lors du partage de la page, et dans le portail des membres.

:::info Flux de podcast
Les sermons de votre église sont également publiés sous forme de flux de podcast (RSS). Les applications de podcast et les lecteurs de flux peuvent le trouver depuis la page de n'importe quel sermon. Le personnel le configure dans [Flux de balado](../../b1-admin/sermons/podcast-feed.md).
:::

## Sermons dans le portail des membres {#sermons-in-the-member-portal}

L'écran **Sermons** du portail des membres (`/mobile/sermons`) est organisé en une seule page composée de sections :

- **Regarder le dernier** en haut ouvre le sermon le plus récent. Lorsque votre église est en direct, il devient **Regarder en direct** et ouvre la [diffusion en direct](./live-streaming.md).
- **Dernier** -- le sermon le plus récent avec son image, sa série, sa date et sa durée.
- **En direct** -- affiché lorsqu'une diffusion est en cours ou commence dans les 24 heures, avec l'horaire du prochain culte. Appuyez dessus pour ouvrir la diffusion.
- **Lignes En direct** -- affichent la description du sermon du culte avec un badge rouge **En direct** pendant la diffusion, ou « Culte suivant · » suivi de l'heure sinon.
- **Récents** -- les trois sermons suivants. Appuyez sur **Tous les sermons** pour voir chaque sermon, filtrer par année avec les pastilles d'années (affichées lorsqu'il y a plus d'une année ; **Toutes** efface le filtre), ou rechercher dans les titres et descriptions de toutes les années (« Aucun sermon ne correspond à votre recherche. » lorsque c'est le cas).
- **Séries** -- les trois séries les plus récentes de votre église, avec le nombre de sermons de chacune. Appuyez sur **Toutes les séries** pour la liste complète, ou sur une série pour l'ouvrir : la page de la série indique combien de sermons elle contient et les liste du plus récent au plus ancien, de sorte que le dernier figure en haut. **Lire depuis le début** ouvre le premier sermon (le plus ancien) de la série, afin de pouvoir suivre un enseignement dans l'ordre.

Appuyez sur un sermon pour l'ouvrir. Le nom de la série sous le titre est un lien vers la série. Appuyez sur l'image ou sur **Regarder le sermon** pour le lire, sur **Partager** pour envoyer le lien de la vidéo elle-même (ou l'adresse de la page pour un sermon audio seul -- « Lien copié dans le presse-papiers » si votre appareil ne peut pas partager), ou sur **Ouvrir le lien** pour ouvrir la vidéo sur son site d'origine (désactivé lorsqu'il n'y a pas de lien vidéo). Un sermon avec une **URL du fichier audio** affiche aussi **Écouter**, qui lit l'audio directement dans l'application, et **Télécharger l'audio**, qui enregistre l'épisode sur votre téléphone ; les sermons audio seuls sont marqués **Audio** dans les listes. Si votre église publie ses sermons sous forme de balado, un administrateur peut importer les épisodes comme sermons audio avec l'[importation en masse](../../b1-admin/sermons/bulk-import.md#importing-podcast-episodes), afin que le balado se lise directement dans l'onglet Sermons. La lecture de la vidéo arrête l'audio, et inversement. Plus bas figurent une section **À propos** avec la description et une liste **Dans cette série** d'au plus trois autres sermons de la série, avec un lien **Tout dans la série**.

:::tip
Si vous cherchez une diffusion en direct plutôt qu'un sermon enregistré, consultez plutôt la page [Diffusion en direct](./live-streaming.md).
:::

## Disponibilité {#availability}

La page Sermons est disponible lorsque votre église a ajouté du contenu de sermons via son portail d'administration. Si vous ne voyez pas de lien **Sermons** dans la navigation de votre église, cette fonctionnalité n'est peut-être pas encore configurée. Contactez l'administrateur de votre église pour plus d'informations.
