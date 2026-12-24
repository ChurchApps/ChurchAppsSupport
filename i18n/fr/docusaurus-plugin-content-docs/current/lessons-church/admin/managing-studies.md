---
title: "Gestion des études"
description: "Créer, modifier, classer et publier les études d'un programme dans l'admin Lessons.church, vérifier leurs adresses (slugs) et joindre des fichiers au niveau de l'étude."
---

# Gestion des études

<div class="article-intro">

Une étude est une série de leçons connexes au sein d'un programme. Par exemple, une série de quatre semaines intitulée « Le Bon Samaritain » serait une étude au sein d'un programme plus vaste de ministère pour enfants. Ce guide couvre la création, la modification et l'organisation des études dans l'espace d'administration.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Créer au moins un programme](./managing-programs.md) dans l'espace d'administration
- Disposer des autorisations d'administrateur pour Lessons.church (voir la [vue d'ensemble de l'administration](./index.md))

</div>

## Créer une étude

1. Ouvrez **Admin** et cliquez sur le programme dans la colonne **Programs**.
2. Cliquez sur **Add Study** en haut de la colonne du milieu.
3. Remplissez le formulaire **Add Study** (l'en-tête indique dans quel programme l'étude se **trouve**) :
   - **Study Image** -- Cliquez dans la case pour téléverser et recadrer une miniature au format 16:9.
   - **Live** -- **No** masque l'étude du site public ; **Yes** la publie.
   - **Order** -- Un nombre qui détermine sa position parmi les études du programme sur la page publique.
   - **Study Name** -- Obligatoire (par ex., « Le Bon Samaritain »).
   - **URL Slug** -- Saisissez un slug (par ex., « the-good-samaritan ») et cliquez sur **Check**. Le slug est nettoyé et l'adresse complète de l'étude s'affiche. Vous devez vérifier le slug avant d'enregistrer ; pour le modifier plus tard, cliquez sur l'icône en forme de crayon à côté. Si une autre étude utilise déjà ce slug, un avertissement l'indique ; modifiez le slug, ou appuyez de nouveau sur **Save** pour le conserver.
   - **One-Line Description** -- Le court résumé affiché sur les cartes d'étude.
   - **Description** -- La description complète affichée au-dessus des leçons sur la page de l'étude. Le Markdown est pris en charge.
   - **Video Embed URL** -- Adresse d'intégration facultative pour une bande-annonce.
4. Cliquez sur **Save**.

## Modifier une étude

1. Cliquez sur la carte de l'étude dans la colonne du milieu. Ses leçons se développent et le formulaire **Edit Study** s'ouvre dans le panneau.
2. Mettez à jour les champs au besoin et cliquez sur **Save**.
3. Pour supprimer l'étude, cliquez sur le bouton **Delete study** (corbeille) et confirmez. Une étude qui contient encore des leçons ou des fichiers ne peut pas être supprimée ; supprimez-les d'abord.

## Catégories

Les catégories sont attribuées depuis le programme, et non depuis le formulaire de l'étude. Ouvrez le programme, cliquez sur **Edit Categories**, puis ajoutez-y l'étude à une ou plusieurs catégories. Voir [Catégories d'études](./study-categories.md).

Les catégories aident les utilisateurs à parcourir les programmes qui comportent de nombreuses études. Par exemple, vous pourriez avoir des catégories comme « Ancien Testament », « Nouveau Testament » et « Thématique ».

## Gérer les leçons au sein d'une étude

Les cartes d'étude développées listent leurs leçons dans l'ordre, chacune numérotée. Cliquez sur **Add lesson to this study** au bas de la liste pour en créer une nouvelle, ou cliquez sur la ligne d'une leçon pour la modifier. Voir [Gestion des leçons](./managing-lessons.md).

## Fichiers au niveau de l'étude

Cliquez sur l'onglet **Files** du panneau de l'étude pour joindre des paquets et des vidéos qui s'appliquent à toute la série -- un aperçu de la série, des visuels promotionnels ou un modèle de bulletin pour les parents. Voir [Gestion des fichiers et médias](./managing-files.md).

:::tip
Rédigez la description de votre étude en pensant aux responsables d'église. Un résumé clair du thème, de la tranche d'âge ciblée et du nombre de leçons aide les églises à décider si elles souhaitent utiliser cette série.
:::

## Articles connexes {#related-articles}

- [Gestion des programmes](./managing-programs.md) -- Le programme qui contient l'étude
- [Gestion des leçons](./managing-lessons.md) -- Ajouter des leçons à l'étude
- [Catégories d'études](./study-categories.md) -- Regrouper les études dans des onglets sur la page du programme
