---
title: "Administration"
description: "Vue d'ensemble de la zone d'administration de Lessons.church : gestion des programmes, études, leçons, lieux, fichiers, modules complémentaires, plans annuels, statistiques et format Open Lesson."
---

# Administration

<div class="article-intro">

La zone d'administration de Lessons.church est l'espace où les créateurs de contenu et les administrateurs gèrent la bibliothèque de leçons. Vous pouvez à partir d'ici structurer votre programme d'études, télécharger des ressources, consulter les statistiques d'utilisation, publier des plans annuels et entretenir les modules complémentaires partagés.

</div>

:::warning
L'accès à l'administration nécessite l'autorisation de modifier les leçons, accordée dans B1 Admin. Si vous ne voyez pas **Admin** dans le menu de votre nom, contactez l'administrateur de votre église pour demander l'accès.
:::

## Accéder à l'administration {#getting-there}

Connectez-vous, cliquez sur votre nom dans l'en-tête et choisissez **Admin**. La page **Gestion des programmes** s'ouvre, avec un menu secondaire comprenant **Programmes**, **Plans annuels** et **Modules complémentaires**.

## La page Gestion des programmes {#the-program-management-page}

La page comporte trois colonnes :

- **Programmes** (à gauche) -- Chaque programme que vous gérez, avec le nombre de ses études et de ses leçons. Cliquez sur un programme pour le sélectionner et afficher ses détails.
- **Études** (au centre) -- Le nom, la description et les totaux du programme sélectionné, avec **Ajouter une étude** et une icône **Voir les statistiques**. En dessous, chaque étude est une carte affichant son nombre de leçons ; cliquez sur une carte pour développer ses leçons et ouvrir les détails de l'étude, puis cliquez sur une ligne de leçon pour l'ouvrir.
- **Panneau de détails** (à droite) -- Ce sur quoi vous avez cliqué en dernier. Il comporte les onglets **Détails** et **Fichiers**, ainsi que **Lieux** pour les leçons. Sur les petits écrans, le panneau glisse depuis la droite.

L'en-tête de la page comporte **Ajouter un programme** et **Vider le cache**. Les pages publiques sont mises en cache pendant une heure au maximum ; l'enregistrement dans le panneau vide le cache automatiquement, et **Vider le cache** permet de le faire à tout moment.

## Ce que vous pouvez faire {#what-you-can-do}

- **Créer et modifier des programmes** -- Configurez des séries de cours de premier niveau avec leurs noms, descriptions, images, slugs et bandes-annonces, et regroupez leurs études en catégories.
- **Gérer les études** -- Organisez des groupes de leçons liées au sein de chaque programme, avec leurs propres images, leur ordre et leurs descriptions.
- **Construire des leçons** -- Ajoutez des leçons individuelles avec le texte à emporter des parents, puis ajoutez des lieux et remplissez chaque lieu de sections, de rôles et d'actions.
- **Téléverser des fichiers** -- Joignez des ensembles de fichiers, des ressources, des variantes, des éléments et des vidéos externes au niveau du programme, de l'étude ou de la leçon.
- **Entretenir les modules complémentaires** -- Conservez une bibliothèque partagée de chants de louange, de jeux et de vidéos saisonnières utilisables dans n'importe quelle leçon.
- **Publier des plans annuels** -- Créez des séquences semaine 1, 2, 3 pour n'importe quel curriculum. Les églises les appliquent dans B1 Admin.
- **Consulter les statistiques** -- Voyez quelles études sont téléchargées, par quelles églises et d'où.

La connexion d'un fournisseur de programmes externe est un paramètre au niveau de l'église, effectué depuis la page **Fournisseurs externes** sous **Calendriers** plutôt que dans la zone d'administration. Voir [Fournisseurs tiers](./third-party-providers.md).

## Hiérarchie du contenu

En tant qu'administrateur, il est utile de comprendre la structure du contenu :

1. **Les programmes** contiennent une ou plusieurs études.
2. **Les études** contiennent une ou plusieurs leçons.
3. **Les leçons** contiennent un ou plusieurs lieux (variantes par tranche d'âge).
4. **Les lieux** contiennent des sections, les sections contiennent des rôles, et les rôles contiennent des actions.

Les fichiers peuvent être joints au niveau du programme, de l'étude ou de la leçon, et sont disponibles pour chaque lieu situé sous ce niveau.

## Étapes suivantes

- [Gérer les programmes](./managing-programs.md) -- Créer et configurer des programmes
- [Catégories d'études](./study-categories.md) -- Regrouper les études d'un programme en onglets
- [Gérer les études](./managing-studies.md) -- Ajouter des études dans un programme
- [Gérer les leçons](./managing-lessons.md) -- Créer des leçons et leurs lieux
- [Créer le contenu des lieux](./sections-roles-actions.md) -- Sections, rôles et actions
- [Gérer les fichiers et médias](./managing-files.md) -- Ensembles de fichiers, ressources, variantes, éléments et vidéos externes
- [Gérer les modules complémentaires](./managing-add-ons.md) -- La bibliothèque partagée de modules complémentaires
- [Gérer les plans annuels](./managing-year-plans.md) -- Publier des plans semaine par semaine
- [Statistiques](./statistics.md) -- Consulter les données de téléchargement et d'utilisation
- [Fournisseurs tiers](./third-party-providers.md) -- Connecter des flux de programmes externes
- [Format Open Lesson](./open-lesson-format.md) -- La spécification du flux pour les fournisseurs externes
- [Outils du format Open Lesson](./open-lesson-tools.md) -- Créer et prévisualiser des fichiers OLF dans le navigateur
