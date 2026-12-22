---
title: "Affecter des groupes"
description: "Choisissez le groupe ou la classe de chaque membre pour chaque horaire dans B1 Checkin, avec catégories, conseils d'âge et de niveau, avertissements de salles fermées et option Aucun groupe."
---

# Affecter des groupes

<div class="article-intro">

Lorsque vous appuyez sur un bouton d'heure de service sur l'écran de revue du foyer, l'application ouvre l'écran **Sélectionner un groupe**. C'est ici que vous choisissez le groupe ou la classe qu'un membre de la famille doit fréquenter pour cette heure de service spécifique.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- [Passez en revue votre foyer](./household-review.md) sur l'écran de revue du foyer
- Développez le membre que vous souhaitez affecter et appuyez sur un bouton d'heure de service
- Assurez-vous que l'administrateur de votre église a [créé des groupes](../../b1-admin/groups/creating-groups.md) et les a liés à des heures de service dans B1 Admin

</div>

## Comment les groupes sont organisés

En haut de l'écran, le nom de la personne pour qui vous choisissez s'affiche -- **Choix pour Emma Smith -- 9 h 00**, avec sa photo -- afin de ne pas confondre les frères et sœurs.

Les groupes sont affichés par **catégories**. Chaque catégorie apparaît sous forme de carte indiquant :

- Le **nom de la catégorie** (par exemple, « Enfants », « Jeunesse », « Adultes »)
- Le **nombre de groupes** dans cette catégorie

Appuyez sur une carte de catégorie pour la développer et voir les groupes individuels qu'elle contient. Appuyez de nouveau pour la réduire. S'il n'y a qu'une seule catégorie, elle est développée pour vous ; si la personne a déjà un groupe pour cette heure de service, la catégorie de ce groupe s'ouvre automatiquement.

## Sélectionner un groupe

1. Appuyez sur une **catégorie** pour la développer.
2. Passez en revue la liste des groupes de cette catégorie. Chaque groupe affiche son nom accompagné d'un cercle de sélection à droite ; le groupe actuellement affecté est signalé par une coche.
3. Appuyez sur le **nom du groupe** que vous souhaitez affecter.

L'application enregistre votre sélection et vous ramène à l'[écran de revue du foyer](./household-review.md). Le bouton d'heure de service de ce membre affiche maintenant le nom du groupe que vous avez sélectionné.

## Conseils sur l'âge et le niveau scolaire {#age-and-grade-guidance}

Si votre église a défini des plages d'âge ou de niveau scolaire pour ses salles, la liste vous guide vers la bonne :

- Les salles pour lesquelles la personne est admissible portent un badge **Admissible**, sont teintées de vert et remontent en haut de leur catégorie.
- Les salles hors de la tranche d'âge ou du niveau de la personne portent un badge **Hors tranche d'âge**, sont estompées et descendent en bas.
- Les salles sans plage définie, ou les personnes dont la date de naissance ou le niveau n'est pas au dossier, n'affichent aucun badge.

Une salle estompée peut tout de même être choisie : l'appui affiche alors **Emma Smith est hors de la tranche d'âge de Pouponnière -- enregistrer quand même ?** Appuyez sur **Enregistrer quand même** pour l'affecter, ou sur **Annuler** pour choisir une autre salle. Les âges et niveaux sont calculés à partir de la date de promotion de niveau de votre église, afin que les salles restent exactes lors du passage à la nouvelle année scolaire. Le personnel configure les plages dans B1 Admin ; voir [Conseils de salle selon l'âge et le niveau](../../b1-admin/attendance/checkin-safety.md#age-and-grade-room-guidance).

## Salles fermées

Pendant que vous choisissez, la borne vérifie le statut de chaque salle auprès du serveur environ toutes les 30 secondes. Une salle ouverte affiche un badge vert **Ouverte**, ou un badge rouge **Pleine** lorsqu'elle a atteint sa [capacité](../../b1-admin/attendance/checkin-safety.md#room-capacity-and-closing-a-room). Une salle pleine peut toujours être touchée, mais le serveur refuse l'enregistrement dans cette salle ; choisissez donc une autre salle.

Une salle que le personnel a fermée dans B1 Admin affiche un badge rouge **Fermée** et est estompée. La fermeture d'une salle dans B1 Admin apparaît sur la borne en environ 30 secondes, sans avoir à choisir de nouveau le service. Lorsque vous la touchez, la borne demande **La pouponnière est fermée pour l'enregistrement -- enregistrer quand même ?** Appuyez sur **Enregistrer quand même** seulement si un membre du personnel vous le demande ; sinon, appuyez sur **Annuler** et choisissez une salle ouverte. Même si vous poursuivez, le serveur peut tout de même refuser l'enregistrement si la salle est pleine ou fermée ; voir [Salles pleines et ratios de bénévoles](./completing-checkin.md#full-rooms-and-volunteer-ratios).

## Choisir « Aucun groupe »

Si un membre de la famille ne doit être affecté à aucun groupe pour cette heure de service, appuyez sur **Aucun groupe pour cette heure** en bas de l'écran. Cela efface toute affectation de groupe existante pour cette heure de service et vous ramène à l'écran de revue du foyer.

:::tip
Utilisez **Aucun groupe pour cette heure** pour les adultes qui assistent au service de culte principal et n'ont pas besoin de s'enregistrer dans un groupe ou une classe spécifique. Une personne sans groupe pour aucune heure de service n'est pas enregistrée du tout.
:::

## Modifier une affectation de groupe

Pour modifier une affectation de groupe déjà effectuée :

1. Retournez à l'[écran de revue du foyer](./household-review.md).
2. Développez le membre dont vous souhaitez modifier le groupe.
3. Appuyez sur le bouton d'heure de service (qui affiche maintenant le nom du groupe actuellement affecté).
4. Sélectionnez un groupe différent ou appuyez sur **Aucun groupe pour cette heure**.

Appuyez sur la **flèche de retour** à côté du titre **Sélectionner un groupe** pour revenir sans rien modifier.

:::info
Les groupes et catégories sont configurés par l'administrateur de votre église dans B1 Admin. Si un groupe est manquant ou dans la mauvaise catégorie, demandez à votre administrateur de mettre à jour les [paramètres de groupe](../../b1-admin/groups/creating-groups.md). Si l'écran indique **Aucun groupe disponible pour cette heure**, aucun groupe n'a encore été lié à cette heure de service.
:::

## Étapes suivantes

Après avoir affecté des groupes, retournez à l'[écran de revue du foyer](./household-review.md) pour :

- Affecter des groupes à d'autres membres de la famille
- [Ajouter un invité](./adding-guests.md) si quelqu'un accompagne votre famille
- [Finaliser l'enregistrement](./completing-checkin.md) une fois que toutes les affectations sont prêtes

## Articles connexes

- [Revue de votre foyer](./household-review.md)
- [Finaliser l'enregistrement](./completing-checkin.md)
- [Sécurité de l'enregistrement](../../b1-admin/attendance/checkin-safety.md) -- capacités, salles fermées et plages d'âge dans B1 Admin
