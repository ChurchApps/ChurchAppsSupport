---
title: "Pages de salle de classe, flux et groupes B1"
sidebar_label: "Partage et flux"
description: "Partagez les leçons récentes ou à venir d'une salle de classe Lessons.church avec les parents et les enseignants, reliez-la aux groupes B1, et obtenez l'adresse du flux pour l'affichage numérique."
---

# Pages de salle de classe, flux et groupes B1

<div class="article-intro">

Chaque salle de classe du portail Lessons.church dispose d'une page publique, d'un flux de liste de lecture et de deux liens facultatifs vers des groupes B1. Ensemble, ils permettent aux parents de voir ce que leurs enfants ont étudié, aux enseignants de voir ce qui vient, et à une TV ou un lecteur d'affichage de montrer la leçon planifiée. Ce guide présente chacun d'eux et indique où trouver les liens.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Configurez au moins une salle de classe](./setting-up-classrooms.md) dans le portail
- [Planifiez une leçon](./scheduling-lessons.md) dans cette salle, afin que les pages et les flux aient quelque chose à afficher

</div>

## Ouvrir la fenêtre d'abonnement {#opening-the-subscribe-box}

1. Connectez-vous et ouvrez **Horaires** (la page **Gestion des salles de classe** du portail).
2. Dans la zone **Salles de classe**, cliquez sur l'icône **S'abonner au flux** (RSS) à côté d'une salle de classe.
3. La fenêtre **S'abonner** s'ouvre au-dessus du calendrier, avec trois sections : **Afficher dans votre salle de classe**, **Utiliser avec l'affichage numérique**, et **Partager votre leçon actuelle**. Cliquez sur **Terminé** pour la fermer.

Chaque lien de la fenêtre est propre à la salle de classe sur laquelle vous avez cliqué.

## Afficher dans votre salle de classe {#display-in-your-classroom}

La façon la plus simple de diffuser les leçons planifiées sur une TV de salle de classe est l'application gratuite [FreePlay](https://freeplay.church). Associez-la à votre église, et elle diffuse ce qui figure au calendrier de la salle. Voir la [documentation FreePlay](/docs/freeplay/) pour la configuration. Les responsables suivent la leçon sur leur téléphone grâce à l'application B1, décrite dans [Enseigner depuis l'application B1](../presenting/b1-teacher-view.md).

## Utiliser avec l'affichage numérique {#use-with-digital-signage}

Si vous utilisez déjà un logiciel d'affichage numérique, la salle de classe dispose d'un flux de liste de lecture que vous pouvez lui indiquer :

1. Dans la fenêtre **S'abonner**, sous **Utiliser avec l'affichage numérique**, faites un clic droit sur **cette URL** et copiez le lien. Il a la forme `https://api.lessons.church/classrooms/playlist/CLASSROOM_ID`.
2. Ajoutez-le à votre logiciel d'affichage. La fenêtre renvoie vers les instructions de SignPresenter pour connecter un flux Lessons.church ; les autres lecteurs qui acceptent une URL de liste de lecture JSON fonctionnent de la même façon.

Le flux renvoie toujours les médias de la leçon actuellement planifiée pour cette salle : vous le configurez une seule fois, et il suit votre calendrier.

## Partager votre leçon actuelle {#share-your-current-lesson}

Chaque salle de classe dispose d'une page publique à l'adresse `https://lessons.church/classroom/CLASSROOM_ID`. Personne n'a besoin de se connecter pour l'ouvrir.

- **Pour les parents et les élèves** -- Renvoyez vers **cette page** (le premier lien sous **Partager votre leçon actuelle**). Elle porte le nom de la salle suivi de **Leçon** et répertorie les leçons les plus récentes, jusqu'à quatre, de la plus récente à la plus ancienne. Chaque entrée affiche la date, l'image de la leçon, le nom, le titre et la description, et lorsque le programme comprend du contenu à emporter pour les parents, elle affiche aussi **En bref**, **Verset**, **Question** et toute note facultative. Un clic sur une entrée ouvre la leçon complète.
- **Pour les enseignants** -- Partagez le second lien, qui ajoute `?upcoming=1` à l'adresse. Cette version répertorie les quatre prochaines leçons planifiées, de la plus proche à la plus lointaine, afin que les enseignants puissent se préparer à l'avance.

:::tip
La page affiche le logo de votre église en haut lorsqu'il a été téléversé dans B1 Admin. Suivez le lien **ici** dans la fenêtre S'abonner (il ouvre les paramètres de B1 Admin) pour en téléverser un.
:::

## Relier une salle de classe aux groupes B1 {#linking-a-classroom-to-b1-groups}

Le formulaire de modification de salle de classe comporte deux champs facultatifs de groupe qui relient la salle à l'application B1 :

1. Dans la zone **Salles de classe**, cliquez sur l'icône **Modifier la salle de classe** (crayon).
2. Choisissez une **Équipe de bénévoles (facultatif)**. La liste affiche les équipes de votre église issues de B1. Les membres de cette équipe accèdent aux prochaines leçons de la salle dans l'application B1.
3. Choisissez un **Groupe parents/élèves (facultatif)**. La liste affiche les groupes standard de votre église. Les membres de ce groupe accèdent aux leçons récentes dans l'application B1.
4. Cliquez sur **Enregistrer**.

Laissez l'un ou l'autre champ sur **Aucun** si vous ne l'utilisez pas. Voir [Enseigner depuis l'application B1](../presenting/b1-teacher-view.md) pour ce que voient les membres de l'équipe.

:::info
Les églises qui planifient des leçons via les plans de service de B1 Admin voient plutôt le contenu à emporter pour les parents sur la page du groupe dans B1. La page de salle de classe décrite ici concerne les églises qui planifient dans le portail Lessons.church.
:::

## Articles connexes {#related-articles}

- [Configurer les salles de classe](./setting-up-classrooms.md) -- Créer et modifier des salles de classe
- [Planifier des leçons](./scheduling-lessons.md) -- Placer des leçons dans le calendrier de la salle
- [Enseigner depuis l'application B1](../presenting/b1-teacher-view.md) -- Comment les bénévoles ouvrent les leçons sur leur téléphone
- [Gérer les leçons](../admin/managing-lessons.md) -- Où les administrateurs de contenu saisissent les champs de contenu à emporter pour les parents
