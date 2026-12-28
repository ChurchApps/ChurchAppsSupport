---
title: "Ministères, équipes et types de plans"
description: "Configurer le domaine Service dans B1 Admin : créer des ministères, ajouter des équipes de service et des responsables, créer et modifier des types de plans, et lier les fournisseurs de contenu avant de créer votre premier plan."
---

# Ministères, équipes et types de plans

<div class="article-intro">

Tout ce qui concerne le Service repose sur trois éléments. Un **ministère** est un département, comme la louange ou les enfants ; il possède ses types de plans, ses équipes et ses fournisseurs de contenu. Une **équipe de service** est un groupe de bénévoles au sein d'un ministère, dans lequel les postes peuvent être pourvus. Un **type de plan** est un type de service récurrent au sein d'un ministère, comme « Dimanche 9 h » ou « Élémentaire », et il contient les plans eux-mêmes. Configurez-les une fois, et chaque plan hebdomadaire s'appuiera sur eux.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Ajoutez vos bénévoles dans le [répertoire des personnes](../people/adding-people.md)
- Pour créer des ministères et des équipes, vous devez disposer de l'autorisation **Modifier les groupes** (voir [Rôles et autorisations](../settings/roles-permissions.md)) ; les ministères et les équipes sont des groupes en coulisse
- Pour créer des types de plans, vous devez disposer de l'autorisation **Modifier les plans** ou être responsable du ministère

</div>

## La page Service {#the-serving-page}

Ouvrez le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin), développez **Service** et cliquez sur **Plans**. La page est organisée par ministère :

- Vos ministères apparaissent sous forme d'onglets en haut de la page. Cliquez sur un onglet pour travailler dans ce ministère ; son nom devient le titre de la page.
- Si vous êtes administrateur, le sélecteur **Les miens** / **Tous** détermine les onglets que vous voyez. **Les miens** affiche les ministères auxquels vous appartenez ainsi que tout ministère sans aucun membre ; **Tous** affiche chaque ministère. Si vous choisissez un ministère dont vous ne faites pas partie, puis revenez à **Les miens**, la page vous indique : *« Vos ministères sont masqués car vous n'en êtes pas membre. Choisissez « Tous » ci-dessus pour les voir. »*
- Lorsque votre église compte plus de six ministères, une case **Rechercher un ministère** apparaît pour filtrer les onglets par nom.
- Le ministère sélectionné affiche trois cartes : **Types de plans** et **Équipes de service** côte à côte, et **Fournisseurs de contenu** en dessous. La carte **Fournisseurs de contenu** n'est affichée qu'aux personnes disposant de l'autorisation **Modifier les plans**.

Le personnel qui n'est pas administrateur ne voit que les ministères auxquels il appartient. Les responsables d'un ministère peuvent créer des types de plans et des plans et gérer l'équipe de service de ce ministère sans l'autorisation Modifier les plans. Les autres membres peuvent consulter les plans, mais pas les modifier.

## Créer un ministère {#creating-a-ministry}

1. Sur la page Service, cliquez sur **Ajouter un ministère** en haut à droite. Le formulaire **Nouveau ministère** s'ouvre sous les onglets.
2. Saisissez un **nom** (par exemple « Louange » ou « Ministère des enfants »).
3. Cliquez sur **Ajouter**.

Vous êtes automatiquement ajouté comme membre du nouveau ministère, de sorte qu'il apparaît immédiatement sous **Les miens**. Le bouton **Ajouter un ministère** n'est affiché qu'aux personnes disposant de l'autorisation **Modifier les groupes**.

### Modifier un ministère et ses responsables {#editing-a-ministry-and-its-leaders}

Cliquez sur **Modifier le ministère** en haut de la page Service pour ouvrir la page de groupe du ministère. Un ministère est un groupe portant l'étiquette *ministère* ; vous le gérez donc comme tout autre groupe :

- Ajoutez ou retirez le personnel et les bénévoles qui en font partie sous **Membres** (voir [Membres du groupe](../groups/group-members.md)). Les membres d'un ministère peuvent consulter ses plans dans B1 Admin, et ses responsables peuvent les modifier. Les personnes ne peuvent pas rejoindre un ministère elles-mêmes sur B1.church, quel que soit le réglage **Enrollment**.
- Cliquez sur l'étoile (**Nommer responsable**) à côté d'un membre pour le désigner comme responsable. Les responsables de ministère sont ceux que B1 prévient lorsqu'un bénévole accepte ou refuse une affectation, lorsqu'une leçon planifiée n'a pas pu être raccourcie comme prévu, et lorsque des [alertes de postes non pourvus](./plans.md#leader-gap-alerts) sont envoyées. Une étape d'appel [Confirmation d'affectation de service](./workflows.md#serving-assignment-confirmations) sans destinataire par défaut revient aussi au responsable du ministère.
- Utilisez le bouton **Modifier** du groupe pour renommer le ministère ou le supprimer.

## Créer des équipes de service {#creating-serving-teams}

Les équipes de service sont les réserves de bénévoles dans lesquelles les postes puisent. Une équipe appartient à un seul ministère.

1. Sélectionnez l'onglet du ministère sur la page Service.
2. Dans la carte **Équipes de service**, cliquez sur **Créer une équipe de service** (ou **Nouvelle équipe de service** lorsque le ministère a déjà au moins une équipe). Le formulaire **Nouvelle équipe** s'ouvre.
3. Saisissez un **nom** (par exemple « Voix », « Son et médias » ou « Accueil ») et cliquez sur **Ajouter**.

La carte liste chaque équipe avec son nombre de **Membres**. Cliquez sur le nom d'une équipe pour l'ouvrir. La page d'une équipe présente deux éléments :

- **Membres** -- recherchez des personnes et ajoutez-les, retirez-les ou désignez-les comme responsables avec l'étoile (**Nommer responsable**). Voir [Membres du groupe](../groups/group-members.md).
- **Dates d'indisponibilité** -- les dates pendant lesquelles les membres ont indiqué qu'ils ne peuvent pas servir, avec **Ajouter une indisponibilité** pour que le personnel enregistre une date au nom d'un bénévole. Voir [Dates d'indisponibilité](./plans.md#block-out-dates).

Lorsque vous ajoutez un poste à un plan, vous choisissez l'une de ces équipes comme son **Groupe de bénévoles**. Seuls les membres de cette équipe sont proposés dans la boîte de dialogue **Affecter le poste** et utilisés par **Affectation automatique** ; gardez donc des équipes restreintes et précises (une pour les chanteurs, une pour le son, etc.) plutôt qu'une grande équipe « Louange ».

:::tip
Une équipe peut être utilisée par les postes de n'importe quel type de plan de son ministère ; vous n'avez donc besoin que d'une équipe « Son et médias », même si vous organisez un plan de 9 h et un plan de 11 h.
:::

## Créer un type de plan {#creating-a-plan-type}

Un type de plan regroupe les plans d'un même service récurrent. Les rappels, les alertes aux responsables, les modèles, les groupes associés, le flux de signalisation et le raccourcissement des leçons se définissent tous par type de plan.

1. Sélectionnez l'onglet du ministère sur la page Service.
2. Dans la carte **Types de plans**, cliquez sur **Créer un type de plan** (ou sur **Ajouter un type de plan** lorsqu'il en existe déjà un). La boîte de dialogue **Ajouter un type de plan** s'ouvre.
3. Saisissez le **nom du type de plan** -- le nom du service, comme « Dimanche matin », « Mercredi jeunesse » ou « Élémentaire ».
4. Cliquez sur **Enregistrer**.

Le type de plan apparaît maintenant dans la carte avec deux liens : **Vue d'ensemble** ouvre la grille de la [vue d'ensemble des plans](./plans-overview.md) pour ce type, et **Modifier** rouvre la boîte de dialogue. Cliquez sur le nom du type de plan pour ouvrir sa page.

### La page d'un type de plan {#the-plan-type-page}

La page d'un type de plan liste ses plans et c'est là que commence l'essentiel du travail semaine après semaine. En haut de la page :

- **Plans** revient à la page Service.
- **Vue d'ensemble** ouvre la [vue d'ensemble des plans](./plans-overview.md) pour ce type de plan.
- **Groupes associés** mène à la section où vous choisissez les groupes qui voient ces plans dans l'application membre (voir [Associer des groupes à un type de plan](./plans.md#associating-groups-with-a-plan-type)).
- **Signalisation numérique** ouvre la boîte de dialogue du flux pour les téléviseurs du hall (voir [Signalisation numérique](./digital-signage.md)).
- **Nouveau plan** démarre un plan (voir [Créer un plan](./plans.md#creating-a-plan)).

Au-dessus de la liste des plans, **Programmer une leçon** ouvre le menu des leçons (**Programmer une leçon**, **Programmation en lot**, **Appliquer un plan annuel** ; voir [Programmer des leçons](./scheduling-lessons.md)), et **Modèles** ouvre les [modèles de plans](./plan-templates.md) du ministère. Passez de **À venir** à **Passés** avec les boutons au-dessus du tableau. Chaque ligne affiche le **Nom** du plan, la **Date du service** et la présence ou non d'un **Ordre du culte**, avec un lien **Modifier** qui ouvre les paramètres du plan.

### Modifier ou supprimer un type de plan {#editing-or-deleting-a-plan-type}

1. Dans la carte **Types de plans**, cliquez sur **Modifier** à côté du type de plan. La boîte de dialogue **Modifier le type de plan** s'ouvre.
2. Modifiez le **nom du type de plan** si nécessaire.
3. Si un [raccourcissement de leçon](./scheduling-lessons.md#keeping-only-part-of-every-lesson) a été enregistré pour ce type de plan, une ligne telle que *« Raccourcissement de leçon : 4 parties conservées, enregistré le 5 oct. (1er oct. 2026) »* apparaît sous le nom, avec un lien **Effacer** qui le supprime.
4. Développez **Rappels** pour configurer les [rappels aux bénévoles](./plans.md#volunteer-reminders) et les [alertes de postes non pourvus](./plans.md#leader-gap-alerts) des plans de ce type, puis cliquez sur **Enregistrer les rappels** dans cette section.
5. Cliquez sur **Enregistrer** pour conserver vos modifications, ou sur **Supprimer** pour retirer le type de plan après confirmation.

:::warning
Supprimer un type de plan ne supprime pas ses plans un par un, mais ces plans ne sont plus listés nulle part dans le Service, et tout flux de signalisation ou toute programmation FreePlay qui pointait vers le type de plan ne trouve plus de plan à jour. Déplacez ou supprimez d'abord les plans dont vous avez encore besoin.
:::

## Lier des fournisseurs de contenu {#linking-content-providers}

La carte **Fournisseurs de contenu** au bas de la page Service du ministère relie les sources de programmes et de fichiers -- Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive et OneDrive -- afin que les leçons et les fichiers puissent être programmés dans les plans de ce ministère. Cliquez sur **Lier un nouveau fournisseur** pour en connecter un. La liaison se fait par ministère ; un ministère Jeunesse et un ministère Enfants lient donc chacun leurs propres comptes. Voir [Programmer des leçons](./scheduling-lessons.md#link-your-lessonschurch-account) pour la démarche pas à pas et pour ce que font les boutons **Actualiser** et **Délier**.

## Qui peut faire quoi {#who-can-do-what}

| Tâche | Autorisation requise |
|---|---|
| Ajouter un ministère, ajouter une équipe, renommer ou supprimer l'un ou l'autre, modifier les membres et les responsables | Autorisation **Modifier les groupes** |
| Ajouter, modifier ou supprimer un type de plan ; créer et modifier des plans, des postes, des affectations, des horaires et l'ordre du culte | Autorisation **Modifier les plans**, ou être responsable du ministère du plan |
| Enregistrer des dates d'indisponibilité pour un bénévole sur la page de l'équipe | Autorisation **Modifier les plans** |
| Utiliser les outils de modification de la vue d'ensemble des plans (affecter depuis la grille, Planification automatique, Écrire aux bénévoles ou envoyer un texto) | Autorisation **Modifier les plans** (les responsables du ministère et les membres sans cette autorisation voient la grille en lecture seule) |
| Lier ou délier un fournisseur de contenu | Autorisation **Modifier les plans** |

## Articles connexes {#related-articles}

- [Plans de service](./plans.md) -- créer des plans et affecter vos équipes aux postes
- [Vue d'ensemble des plans](./plans-overview.md) -- voir la dotation d'un type de plan sur plusieurs semaines
- [Programmer des leçons](./scheduling-lessons.md) -- lier des fournisseurs et programmer des programmes dans un type de plan
- [Membres du groupe](../groups/group-members.md) -- ajouter des personnes aux ministères et aux équipes
- [Rôles et autorisations](../settings/roles-permissions.md) -- accorder Modifier les groupes et Modifier les plans
