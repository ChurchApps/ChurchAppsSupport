---
title: "Guide : Créer votre bibliothèque de sermons et votre diffusion en direct"
description: "Importez vos sermons YouTube ou Vimeo, organisez-les en listes de lecture et configurez des diffusions en direct récurrentes avec chat dans B1 Admin pour le site web de votre église."
---

# Créer votre bibliothèque de sermons et votre diffusion en direct

<div class="article-intro">

Mettez vos archives de sermons en ligne et configurez la diffusion en direct, de l'importation de votre bibliothèque YouTube ou Vimeo existante jusqu'à la programmation de cultes en direct récurrents avec chat interactif. Au terme de ce guide, votre assemblée pourra regarder les sermons passés et rejoindre les cultes en direct sur votre site web et dans votre application mobile.

</div>

## Vidéo de formation {#training-video}

<YouTube id="WTcIuhBs9ck" title="Créer votre bibliothèque de sermons dans B1" next="Configurer la diffusion en direct dans B1" nextUrl="/docs/b1-admin/sermons/live-streaming" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Un compte B1 Admin disposant de l'autorisation de gestion du contenu
- Une chaîne YouTube ou Vimeo contenant des vidéos de sermons, et son identifiant de chaîne (pour importer vos archives)
- L'identifiant de votre chaîne YouTube (pour la diffusion en direct — vous le trouverez dans les paramètres de YouTube Studio)

</div>

## Étape 1 : Créer les listes de lecture des sermons {#step-1-create-sermon-playlists}

Les listes de lecture permettent d'organiser vos sermons en séries et en collections pour faciliter la navigation.

Suivez le guide [Listes de lecture](../sermons/playlists.md) pour :

1. Dans le [menu Accès rapide](../introduction.md#getting-around-with-the-jump-menu), choisir **Sermons > Sermons** et repérer le panneau **Listes de lecture**
2. Cliquer sur **Ajouter une liste de lecture** (ou **Créer la première liste de lecture**) pour créer des séries ou collections telles que « Messages du dimanche 2024 », « Série sur le mariage », « Cultes de Noël »
3. Saisir un **Titre de la liste de lecture**, une **Description** et une **Date de publication**, cliquer sur **Ajouter une miniature** pour ajouter une image, puis cliquer sur **Enregistrer**

:::tip
Créez les listes de lecture avant d'ajouter des sermons. Cela vous permettra de classer plus facilement chaque sermon dans la bonne série au moment de l'ajouter.
:::

## Étape 2 : Importer vos sermons existants {#step-2-import-your-existing-sermons}

Si vous disposez déjà de vidéos de sermons sur YouTube ou Vimeo, vous pouvez toutes les importer en une seule fois.

Suivez le guide [Importation en masse](../sermons/bulk-import.md) pour :

1. Cliquer sur **Ajouter un sermon**, puis choisir **Importation en masse** et sélectionner YouTube ou Vimeo
2. Saisir votre **identifiant de chaîne YouTube** ou **identifiant de chaîne Vimeo**, puis cliquer sur **Récupérer** pour afficher les vidéos de la chaîne
3. Cocher les vidéos souhaitées, choisir une liste de lecture dans **Importer dans la liste de lecture**, puis cliquer sur **Importer**

## Étape 3 : Ajouter des sermons individuellement {#step-3-add-individual-sermons}

Pour des ajouts ponctuels ou des sermons qui ne font pas partie d'une importation en masse, ajoutez-les un par un.

Suivez le guide [Gérer les sermons](../sermons/managing-sermons.md) pour :

1. Cliquer sur **Ajouter un sermon**, puis choisir **Ajouter un sermon**
2. Choisir une **Liste de lecture** et le **Fournisseur vidéo** (YouTube, Vimeo, Facebook ou URL d'intégration personnalisée), puis coller le lien ou l'identifiant de la vidéo
3. Pour YouTube et Vimeo, cliquer sur **Récupérer** pour remplir automatiquement le titre, la description, la miniature, la durée et la date de publication à partir de la vidéo, puis cliquer sur **Enregistrer**

Si une importation apporte des vidéos que vous ne voulez pas, cochez-les dans la liste des sermons et cliquez sur **Delete Selected** pour les supprimer ensemble. Voir [Supprimer plusieurs sermons à la fois](../sermons/managing-sermons.md#deleting-several-sermons-at-once).

## Étape 4 : Configurer la diffusion en direct {#step-4-set-up-live-streaming}

Reliez votre chaîne YouTube afin que votre site B1 détecte automatiquement votre diffusion en direct.

Suivez le guide [Diffusion en direct](../sermons/live-streaming.md) pour :

1. Sur la page **Sermons**, cliquer sur **Ajouter un sermon**, choisir **Ajouter une URL de diffusion permanente**, saisir votre **identifiant de chaîne YouTube**, puis cliquer sur **Enregistrer**
2. Dans le menu Accès rapide, choisir **Sermons > Horaires de diffusion en direct**, cliquer sur **Ajouter un culte**, définir l'**Heure du culte** (par exemple, les dimanches à 10 h 00) avec **Se répète chaque semaine** activé, puis choisir votre URL de diffusion permanente dans la liste déroulante **Sermon**
3. Personnaliser les onglets de la page de diffusion (Chat, Prière et liens externes) sur la page **Sermons > Paramètres**

:::info
Lorsque vous lancez une diffusion sur YouTube, la page de diffusion B1 la détecte automatiquement. Aucune étape supplémentaire n'est nécessaire le dimanche matin.
:::

## Étape 5 : Afficher sur votre site web {#step-5-display-on-your-website}

Rendez votre bibliothèque de sermons et votre diffusion en direct facilement accessibles aux visiteurs.

Suivez le guide [Éditeur de pages](../website/page-editor.md) pour :

1. Ajouter un élément **Sermons** à une page de votre site B1 afin que les visiteurs puissent parcourir votre bibliothèque
2. Ajouter un élément **Diffusion** pour l'expérience de visionnage en direct

:::tip
Ajoutez un lien « Latest Sermon » à la navigation de votre site qui pointe vers `/sermons/latest`. Il ouvre toujours votre sermon le plus récent, si bien que vous n'avez jamais à le mettre à jour. Voir [Lier au dernier sermon](../sermons/managing-sermons.md#linking-to-the-latest-sermon).
:::

## Étape 6 : Accès mobile {#step-6-mobile-access}

Les membres peuvent accéder aux sermons et aux cultes en direct depuis n'importe quel appareil.

1. Les membres peuvent regarder les sermons sur [B1.church et dans l'application B1](../../b1-church/content/sermons.md)
2. La diffusion en direct avec chat fonctionne aussi bien sur téléphone que sur ordinateur

:::info
La fonctionnalité de chat en direct permet à votre assemblée en ligne de participer en temps réel, comme si elle était présente dans la salle.
:::

## C'est terminé ! {#youre-done}

Votre bibliothèque de sermons est en ligne et votre diffusion en direct est configurée. Les membres peuvent rattraper les sermons passés à tout moment et rejoindre les cultes en direct de n'importe où. Ajoutez chaque nouveau sermon avec **Ajouter un sermon** (ou une autre **Importation en masse**) après sa publication sur YouTube ou Vimeo.

## Articles connexes {#related-articles}

- [Listes de lecture](../sermons/playlists.md) — organiser les sermons en séries
- [Importation en masse](../sermons/bulk-import.md) — importer depuis YouTube ou Vimeo
- [Gérer les sermons](../sermons/managing-sermons.md) — ajouter et modifier des sermons individuels
- [Diffusion en direct](../sermons/live-streaming.md) — configurer les cultes en direct
- [Paramètres de diffusion](../sermons/stream-settings.md) — clavardage, onglets de contenu et page de diffusion
- [Flux de balado](../sermons/podcast-feed.md) — le flux RSS automatique pour les applications de balados
- [Sermons (membres)](../../b1-church/content/sermons.md) — expérience de visionnage des sermons pour les membres
- [Diffusion en direct (membres)](../../b1-church/content/live-streaming.md) — expérience de diffusion en direct pour les membres
