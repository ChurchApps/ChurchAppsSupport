---
title: "Blocs réutilisables"
description: "Créez des blocs réutilisables pour votre site web dans B1 Admin, comme un appel à l'action ou une bande de coordonnées, puis placez-les sur plusieurs pages et mettez à jour chaque copie d'une seule modification."
---

# Blocs réutilisables

<div class="article-intro">

Les blocs sont des éléments de contenu de site web que vous créez une fois et réutilisez sur autant de pages que vous le souhaitez -- une bannière d'appel à l'action, une bande de coordonnées ou un panneau d'horaires de services. Lorsque vous modifiez un bloc, chaque page qui l'utilise affiche le changement.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation de modifier le contenu du site web
- L'éditeur de blocs est le même éditeur plein écran que pour les pages, donc un ordinateur ou une tablette est le plus pratique, bien qu'il fonctionne aussi sur un téléphone

</div>

## Ouvrir les blocs {#opening-blocks}

1. Dans B1 Admin, ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche) et développez **Site web**.
2. Cliquez sur **Blocs**. La page **Blocs réutilisables** liste chaque bloc avec son **nom** et son **type**.

Si votre église dispose de plusieurs sites web, utilisez le sélecteur de site en haut de la page pour voir les blocs de chaque site. Le pied de page de votre site est aussi un bloc, mais il se modifie depuis **Pied de page du site** dans [Apparence](./appearance.md) et n'est pas listé ici.

## Ajouter un bloc {#adding-a-block}

1. Cliquez sur **Ajouter un bloc**.
2. Saisissez un **nom** que votre équipe reconnaîtra.
3. Choisissez le **type de bloc** :
   - **Élément(s)** -- un ou plusieurs éléments (texte, images, boutons, etc.) que vous déposez à l'intérieur d'une section d'une page.
   - **Section(s)** -- une ou plusieurs sections complètes que vous déposez sur une page, entre ses autres sections.
4. Cliquez sur **Enregistrer**. Le bloc apparaît dans la liste.

## Construire le contenu d'un bloc {#building-a-blocks-content}

1. Cliquez sur le nom du bloc, ou sur **Modifier** dans sa ligne. Le bloc s'ouvre dans l'[éditeur de pages](./page-editor.md) avec une étiquette **Bloc** et le nom du bloc dans la barre d'outils ; la zone de contenu est intitulée **Aperçu du bloc**.
2. Ajoutez et mettez en forme le contenu comme vous le feriez sur une page :
   - Pour un bloc **Section(s)**, ajoutez une ou plusieurs sections (à partir d'un modèle ou vierges) et remplissez-les.
   - Pour un bloc **Élément(s)**, il n'y a pas de sections à ajouter. Cliquez sur **Ajouter du contenu** et déposez les éléments directement dans la zone **Aperçu du bloc** ; la mise en page du bloc provient de la section dans laquelle il est placé sur chaque page.
3. Cliquez sur **Quitter** dans la barre d'outils pour revenir à la liste des blocs. Les modifications d'un bloc sont visibles sur chaque page qui l'utilise dès leur enregistrement ; les blocs n'ont pas de brouillon ni de processus de publication propre.

## Utiliser un bloc sur une page {#using-a-block-on-a-page}

1. Ouvrez une page dans l'[éditeur de pages](./page-editor.md) et cliquez sur **Ajouter du contenu**.
2. Sélectionnez l'onglet **Blocs** dans le panneau **Ajouter des éléments**. (L'onglet n'apparaît qu'une fois que vous avez au moins un bloc.)
3. Faites glisser le bloc sur la page : un bloc d'éléments (l'icône des widgets, décrite comme **Bloc d'éléments réutilisable**) dans une section, ou un bloc de sections (l'icône de rangées empilées, **Section réutilisable**) entre les sections.

La page affiche le contenu actuel du bloc. Pour le modifier, éditez le bloc lui-même depuis la page **Blocs** ; chaque page qui l'utilise est mise à jour. En sélectionnant un bloc placé sur une page, seul un menu déroulant **Bloc** apparaît dans ses paramètres, pour remplacer le bloc par un autre.

Vous pouvez aussi transformer une section existante en bloc : ouvrez les paramètres de la section et cliquez sur **Convertir en** (voir [Styles de section](./page-editor.md#section-styles)). Cela copie la section dans un nouveau bloc de section et laisse la section d'origine sur la page. Les blocs d'éléments peuvent aussi être affichés par l'élément **Diffusion** lorsque vous n'êtes pas en direct -- réglez son **Contenu hors ligne** sur **Bloc**.

## Votre pied de page est un bloc {#your-site-footer-is-a-block}

Le pied de page au bas de chaque page **Entête et pied de page** est un bloc spécial qui n'apparaît pas dans la liste des blocs. Ouvrez-le depuis **Pied de page du site** dans [Apparence](./appearance.md#site-footer), ou depuis le menu **Plus** (⋮) de l'éditeur avec **Modifier le pied de page du site** pendant que vous modifiez une page. La première fois que vous l'ouvrez, B1 crée pour vous un bloc vide nommé **Pied de page du site** ; tant que vous n'y ajoutez pas de sections, votre site affiche un pied de page par défaut avec le logo sur fond foncé, le nom et l'adresse de votre église.

## Renommer ou supprimer un bloc {#renaming-or-deleting-a-block}

1. Cliquez sur **Renommer** dans la ligne du bloc.
2. Modifiez le **nom** ou le **type de bloc** et cliquez sur **Enregistrer**, ou cliquez sur **Supprimer** et confirmez pour retirer définitivement le bloc.

:::warning
Les pages qui utilisent un bloc supprimé n'affichent plus son contenu. Vérifiez vos pages avant de supprimer un bloc en cours d'utilisation.
:::

## Articles connexes {#related-articles}

- [Utiliser l'éditeur de pages](./page-editor.md) -- Ajouter des sections et des éléments aux pages et aux blocs
- [Gérer les pages](./managing-pages.md) -- Créer et organiser les pages de votre site web
- [Apparence](./appearance.md) -- Modifier le pied de page de votre site et les styles globaux
