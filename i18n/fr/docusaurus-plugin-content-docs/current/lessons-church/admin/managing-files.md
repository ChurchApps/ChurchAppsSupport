---
title: "Gérer les fichiers et les médias"
description: "Téléversez des vidéos, des diaporamas et des documents imprimables dans un programme, une étude ou une leçon de Lessons.church à l'aide de lots, de ressources, de variantes, de ressources multimédias et de vidéos Vimeo externes."
---

# Gérer les fichiers et les médias

<div class="article-intro">

Chaque vidéo, diaporama et document imprimable qu'utilise une leçon se trouve dans l'onglet **Fichiers** d'un programme, d'une étude ou d'une leçon. Les fichiers sont organisés en lots (le fichier zip qu'une église télécharge), en ressources (un élément logique unique, comme « Vidéo de la leçon 1 ») et en variantes et ressources multimédias qui contiennent les fichiers eux-mêmes. Ce guide explique cette structure et comment téléverser à chaque niveau.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous devez disposer des autorisations d'administrateur pour Lessons.church (voir la [vue d'ensemble de l'administration](./index.md))
- Préparez les fichiers : MP4 ou WebM pour la vidéo, JPEG ou PNG pour les diapositives, PDF pour les documents imprimables

</div>

## Ouvrir l'onglet Fichiers {#opening-the-files-tab}

1. Dans **Admin**, sélectionnez un programme dans la colonne de gauche. Pour travailler au niveau de l'étude ou de la leçon, cliquez sur la carte de l'étude ou sur la ligne de la leçon.
2. Dans le panneau de droite, cliquez sur l'onglet **Fichiers**. Le titre affiche le nom de l'élément suivi de **Fichiers** (par exemple, « Fichiers de la leçon 1 »).

Les fichiers rattachés au niveau du programme sont disponibles pour chaque leçon du programme ; les fichiers au niveau de l'étude le sont pour chaque leçon de l'étude. Rattachez un fichier au niveau le plus bas qui a du sens.

## Comment les fichiers sont organisés {#how-files-are-organized}

- **Lot** -- Un groupe nommé de ressources, par exemple « Médias de la leçon 1 » ou « Documents imprimables ». Lessons.church crée un fichier zip par lot, et c'est ce zip qui apparaît dans la liste **Téléchargements** de la page de la leçon pour le lieu.
- **Ressource** -- Un élément dans un lot, comme « Vidéo de compte à rebours » ou « Diapositives du verset à mémoriser ». Les actions Lire et Télécharger pointent vers les ressources.
- **Variante** -- Une version téléchargeable d'une ressource, comme le MP4 en pleine résolution ou le PDF. Les variantes sont proposées au téléchargement et utilisées par le lecteur lorsqu'il n'y a pas de ressources multimédias.
- **Ressource multimédia** -- Une diapositive ou un extrait utilisé uniquement par le lecteur. Une ressource comportant plusieurs images se lit sous forme de diaporama dans le [mode présentateur](../presenting/presenter-mode.md) ; une action Lire peut cibler une seule ressource multimédia ou **Toutes**.
- **Vidéo externe** -- Une vidéo Vimeo référencée par son identifiant au lieu d'être téléversée. Lessons.church la diffuse et garde les liens de téléchargement à jour.

## Ajouter un lot {#adding-a-bundle}

1. Cliquez sur l'icône **+** dans l'en-tête Fichiers (**Ajouter un lot ou une vidéo externe**) et choisissez **Ajouter un lot**.
2. Saisissez un **Nom du lot** et cliquez sur **Enregistrer**.

Le lot apparaît sous **Lots** avec une ligne d'état : **Pas encore de zip** tant qu'il ne contient aucun fichier, **Reconstruction en file d'attente** pendant la génération du zip, et **Zip prêt** avec la date de création, sa taille et un lien **Télécharger** une fois terminé.

## Ajouter une ressource {#adding-a-resource}

1. Développez un lot et cliquez sur son icône **Ajouter une ressource** (+).
2. Choisissez le **Lot** (vous pouvez déplacer une ressource vers un autre lot à ce niveau ou au-dessus), saisissez un **Nom de la ressource**, et réglez **Vidéo en boucle** sur **Oui** uniquement pour les boucles d'arrière-plan qui doivent se répéter jusqu'à ce que l'animateur passe à la suite.
3. Cliquez sur **Enregistrer**. La ressource apparaît dans le lot.

## Ajouter des variantes et des ressources multimédias {#adding-variants-and-assets}

Développez une ressource et cliquez sur son icône **Ajouter une variante ou une ressource multimédia** (+). Le menu propose :

- **Ajouter une variante (pour le téléchargement et le lecteur)** -- Ouvre **Modifier la variante**. Saisissez un **Nom de la variante** (par exemple « PDF » ou « 1080p »), réglez **Masquée** sur **Oui** si le fichier doit être utilisé par le lecteur sans être listé au téléchargement, cliquez sur **Choisir un fichier**, sélectionnez le fichier, puis cliquez sur **Enregistrer**. La barre de progression du téléversement s'exécute, puis la variante est enregistrée.
- **Ajouter une ressource multimédia (lecteur uniquement)** -- Ouvre **Modifier la ressource multimédia**. Saisissez l'**Ordre** et le **Nom de la ressource multimédia**, choisissez le fichier, puis enregistrez. Le formulaire se rouvre pour que vous ajoutiez la diapositive suivante ; cliquez sur **Annuler** lorsque vous avez terminé.
- **Ajout groupé de ressources multimédias** -- Ouvre **Ajouter des ressources multimédias en masse**. Cliquez sur **Choisir des fichiers**, sélectionnez plusieurs images à la fois, et cliquez sur **Enregistrer**. Chaque fichier devient une ressource multimédia portant le nom de son fichier, numérotée à la suite des ressources existantes.

Cliquez sur le nom d'une variante ou d'une ressource multimédia pour la renommer, remplacer son fichier ou la supprimer.

:::tip
Pour un diaporama, exportez les diapositives en JPEG numérotés et utilisez **Ajout groupé de ressources multimédias**. Lessons.church les trie selon l'ordre que vous avez choisi ; nommez-les donc 01, 02, 03 avant de les téléverser.
:::

## Ajouter une vidéo externe {#adding-an-external-video}

1. Cliquez sur l'icône **+** dans l'en-tête Fichiers et choisissez **Ajouter une vidéo externe (bêta)**.
2. Saisissez un **Nom de la vidéo**, laissez le **Fournisseur** sur **Vimeo**, collez l'**Identifiant de la vidéo** Vimeo (le nombre dans l'URL de la vidéo), et réglez **Vidéo en boucle** si elle doit se répéter.
3. Cliquez sur **Enregistrer**. La vidéo apparaît sous **Vidéos externes** et peut être choisie comme **Ressource** pour les actions Lire, où elle est diffusée depuis Vimeo.

## Reconstruire un zip {#rebuilding-a-zip}

Le zip d'un lot est reconstruit en arrière-plan lorsque ses fichiers changent. Si une église signale un téléchargement périmé, cliquez sur l'icône **Reconstruire le zip** (actualiser) du lot. Un message confirme que la reconstruction est en file d'attente ; elle se termine généralement en quelques minutes.

## Supprimer {#deleting}

Ouvrez un lot, une ressource, une variante ou une ressource multimédia et utilisez son bouton de suppression. La suppression d'un lot ou d'une ressource retire tout ce qu'il contient ; la confirmation vous en avertit avant de poursuivre.

## Articles connexes {#related-articles}

- [Créer le contenu du lieu](./sections-roles-actions.md) -- Diriger les actions Lire et Télécharger vers ces ressources
- [Téléchargements et matériel](../presenting/downloads.md) -- Comment les églises voient les lots que vous publiez
- [Gérer les modules complémentaires](./managing-add-ons.md) -- Médias partagés dans tous les programmes
