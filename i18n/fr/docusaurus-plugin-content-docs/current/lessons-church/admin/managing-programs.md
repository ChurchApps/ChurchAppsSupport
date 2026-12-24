---
title: "Gestion des programmes"
description: "Créer et modifier des programmes dans l'administration de Lessons.church : image, statut en direct, slug, descriptions, section À propos, bande-annonce, catégories, fichiers, statistiques et cache."
---

# Gestion des programmes

<div class="article-intro">

Les programmes sont les conteneurs de niveau supérieur pour les programmes d'enseignement dans Lessons.church. Un programme représente une série complète de programmes d'enseignement -- par exemple, « Ark Kids » ou « Youth Foundations ». Ce guide couvre la création, la modification et l'organisation des programmes dans l'espace d'administration.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Disposer des autorisations d'administrateur pour Lessons.church (voir la [vue d'ensemble de l'administration](./index.md))
- Préparer un nom de programme, des descriptions et une image miniature au format 16:9

</div>

## Créer un programme

1. Ouvrez **Admin**. La page **Program Management** s'ouvre sur **Programs**.
2. Cliquez sur **Add Program** dans l'en-tête de la page (ou sur l'icône **+** en haut de la colonne **Programs**).
3. Remplissez le formulaire **Add Program** dans le panneau de droite :
   - **Program Image** -- Cliquez sur la zone d'image, cliquez sur **Upload**, choisissez une image, ajustez le recadrage 16:9, puis cliquez sur **Update**. L'image recadrée est enregistrée en 1280x720 lorsque vous enregistrez le programme.
   - **Live** -- **No** garde le programme masqué du site public pendant que vous le construisez ; passez à **Yes** pour le publier.
   - **Program Name** -- Obligatoire. Le nom d'affichage (par ex., « Ark Kids »).
   - **URL Slug** -- Un identifiant adapté aux URL (par ex., « ark-kids »). L'aperçu **Program URL** ci-dessous indique l'adresse obtenue. Si un autre programme utilise déjà cet identifiant, un avertissement l'indique ; modifiez l'identifiant, ou appuyez de nouveau sur **Save** pour le conserver.
   - **One-Line Description** -- Le bref résumé affiché dans les listes et sur la bande de la page d'accueil.
   - **Description** -- La description complète affichée au-dessus des études sur la page du programme. Le Markdown est pris en charge.
   - **About Section** -- Des informations sur le fournisseur. Elles apparaissent sous **About** dans la barre latérale de chaque leçon du programme.
   - **Video Embed URL** -- Une adresse d'intégration telle que `https://www.youtube.com/embed/...` ou `https://player.vimeo.com/video/...`. Lorsqu'elle est renseignée, la page du programme affiche un bouton **Watch Trailer**.
4. Cliquez sur **Save**.

Votre nouveau programme apparaît dans la colonne **Programs** et, une fois qu'il est en direct et qu'il contient des études et des leçons en direct, sur le site public.

## Modifier un programme

1. Cliquez sur le programme dans la colonne **Programs**. Son formulaire **Edit Program** s'ouvre dans le panneau.
2. Mettez à jour l'un des champs puis cliquez sur **Save**, ou sur **Cancel** pour abandonner les modifications.
3. Pour supprimer le programme, cliquez sur le bouton **Delete program** (corbeille) et confirmez. Un programme qui contient encore des études ou des fichiers ne peut pas être supprimé ; supprimez-les d'abord.

## Organiser les études au sein d'un programme

Lorsqu'un programme est sélectionné, la colonne centrale affiche ses études sous forme de cartes avec leur nombre de leçons. Cliquez sur **Add Study** pour en créer une, ou cliquez sur une carte pour développer ses leçons et la modifier. Voir [Gestion des études](./managing-studies.md) pour plus de détails.

## Catégories d'études

Si votre programme comporte de nombreuses études, regroupez-les en **catégories** qui apparaissent sous forme d'onglets sur la page publique du programme. Cliquez sur **Edit Categories** dans l'en-tête **Edit Program** pour ouvrir la page des catégories. Voir [Catégories d'études](./study-categories.md).

## Fichiers au niveau du programme

Cliquez sur l'onglet **Files** dans le panneau du programme pour joindre des lots, des ressources et des vidéos externes qui s'appliquent à l'ensemble du programme -- un document de planification annuelle, un guide du bénévole, ou une vidéo de compte à rebours que chaque leçon lit. Tout lieu du programme peut les utiliser. Voir [Gestion des fichiers et des médias](./managing-files.md).

## Statistiques

Cliquez sur l'icône **View Stats** à côté de **Add Study** pour ouvrir les statistiques de téléchargement du programme. Voir [Statistiques](./statistics.md).

## Vider le cache

Les pages publiques sont mises en cache jusqu'à une heure. L'enregistrement d'un programme vide le cache automatiquement ; si une modification ne s'affiche toujours pas, cliquez sur **Clear Cache** dans l'en-tête de la page. Un message confirme **Cache cleared**.

:::tip
Choisissez un nom de programme descriptif et rédigez une description courte et claire. C'est la première chose que les églises voient lorsqu'elles parcourent la bibliothèque de programmes d'enseignement, donc un bon résumé les aide à décider si le programme convient à leurs besoins.
:::

## Articles connexes

- [Catégories d'études](./study-categories.md) -- Regrouper les études en onglets
- [Gestion des études](./managing-studies.md) -- Ajouter des études au programme
- [Gestion des fichiers et des médias](./managing-files.md) -- Fichiers au niveau du programme
