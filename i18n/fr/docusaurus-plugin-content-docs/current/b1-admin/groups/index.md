---
title: "Groupes dans B1 Admin"
sidebar_label: "Groupes"
description: "Configurez et organisez les groupes dans B1 Admin, y compris les catégories, les membres, les calendriers et les demandes d'adhésion, avec un guide pour trouver la page Groupes."
---

# Groupes

<div class="article-intro">

La section **Groupes** vous permet d'organiser les membres de votre église en ministères, petits groupes, études bibliques, comités et bien plus encore. Les groupes sont l'épine dorsale de la vie communautaire de votre église, et cette section vous donne les outils pour créer, gérer et communiquer avec chaque groupe au même endroit. Notez que les **Équipes** sont distinctes des Groupes -- les Équipes servent à la planification des services et des bénévoles.

</div>

## Vue d'ensemble {#overview}

Les groupes sont organisés par **catégorie**. Une catégorie est une étiquette de premier niveau, comme « Petits groupes », « Ministères » ou « Comités ». Chaque catégorie peut contenir plusieurs groupes, ce qui permet de garder facilement les groupes apparentés ensemble.

Lorsque vous ouvrez la page Groupes, vous voyez une zone **Rechercher des groupes...**, une rangée de boutons de catégories et un tableau de vos groupes. Chaque groupe affiche sa catégorie et ses étiquettes sous son nom, ainsi que le nombre de membres. Saisissez dans la zone de recherche pour trouver un groupe par nom ou par catégorie, cliquez sur **Tous** ou sur le nom d'une catégorie pour filtrer la liste (les cinq plus grandes catégories sont affichées sous forme de boutons ; les autres se trouvent sous **Autres catégories**), et cliquez sur l'en-tête de colonne **Nom** ou **Personnes** pour trier. Si votre église compte plusieurs [campus](../settings/campuses.md), une seconde rangée de boutons vous permet de n'afficher que les groupes d'un campus : cliquez sur le nom d'un campus, ou sur **Tous les campus** pour tous les afficher. Une ligne au-dessus du tableau compte les résultats (par exemple « 8 groupes sur 24 ») ; cliquez sur **Effacer les filtres** à côté pour afficher à nouveau tous les groupes. Cliquez sur le nom d'un groupe pour ouvrir sa page -- voir [La page du groupe](./group-page.md) pour un tour d'horizon.

Les personnes disposant de l'autorisation **Modifier les groupes** voient aussi un bouton **Afficher les archivés** après les catégories, qui remplace la liste par vos groupes archivés, avec un lien **Restaurer** sur chacun. Voir [Archiver un groupe](./creating-groups.md#archiving-a-group).

L'en-tête de la page comporte des boutons pour le reste de la section :

- **Santé des groupes** -- Comparer l'appartenance et la présence de tous les groupes. Voir [Santé des groupes](./groups-health.md). Nécessite **Voir les membres du groupe**.
- **demandes en attente** (par exemple « 2 demandes en attente ») -- Apparaît, pour les personnes disposant de **Modifier les membres du groupe**, lorsque des personnes attendent pour rejoindre un groupe. Voir [Demandes d'adhésion aux groupes](./group-join-requests.md#for-administrators).
- **Partager** -- Obtenir un lien et un code QR vers la page publique des groupes de votre église. Voir [Partager le lien d'un groupe](./creating-groups.md#sharing-a-group-link).
- **Exporter** -- Télécharger la liste des groupes au format CSV (`groups.csv`). Elle comporte une ligne par groupe, avec des colonnes telles que **Nom**, **Catégorie**, **Identifiant du campus**, **Politique d'adhésion**, **Heure de réunion**, **Lieu de réunion**, **Étiquettes**, **Nombre d'étiquettes**, **Nombre de membres** et **Balises**, ainsi que les autres paramètres du groupe. Nécessite **Modifier les groupes**.
- **Ajouter un groupe** -- Créer un groupe. Voir [Créer des groupes](./creating-groups.md). Nécessite **Modifier les groupes**.

:::info
La liste n'affiche que les groupes réguliers. Les équipes de service et les ministères se gèrent depuis [Service](../serving/index.md), et les [groupes confidentiels](./creating-groups.md#configuring-group-settings) sont masqués aux personnes qui n'en sont pas membres, sauf si elles disposent de **Voir les membres du groupe**, **Modifier les groupes** ou **Voir les personnes**.
:::

## Ce que vous pouvez faire {#what-you-can-do}

Voici ce que vous pouvez accomplir dans la section Groupes :

1. **Créer et organiser les groupes** -- Ajoutez de nouveaux groupes dans des catégories pour refléter la structure de votre église. Voir [Créer des groupes](./creating-groups.md).

2. **Trouver votre chemin dans un groupe** -- La page de chaque groupe affiche ses détails et ses indicateurs d'état, ses actions, ainsi que des résumés de ses membres, de ses séances, de son calendrier, de ses formulaires, de ses notes et de sa santé. Voir [La page du groupe](./group-page.md).

3. **Gérer les membres des groupes** -- Ajoutez et retirez des membres, désignez des responsables et communiquez avec vos groupes. Voir [Membres du groupe](./group-members.md).

4. **Planifier des événements** -- Chaque groupe peut avoir son propre calendrier pour les réunions, les événements et les activités récurrentes. Voir [Calendrier du groupe](./group-calendar.md).

5. **Gérer les demandes d'adhésion** -- Lorsqu'un groupe utilise la politique d'adhésion **Demande**, examinez et approuvez ou refusez les demandes d'adhésion reçues de personnes qui veulent rejoindre le groupe. Voir [Demandes d'adhésion aux groupes](./group-join-requests.md).

6. **Enregistrer la présence** -- Les groupes qui suivent la présence ont des séances où vous marquez qui est venu, imprimez les feuilles d'appel et exportez les résultats. Voir [Enregistrer la présence](../attendance/recording-attendance.md).

7. **Exporter les données des groupes** -- Téléchargez les listes de membres de n'importe quel groupe au format CSV pour les utiliser dans des tableurs ou des envois postaux. Voir [Membres du groupe](./group-members.md#exporting-group-data) pour les instructions d'exportation.

8. **Vérifier la santé des groupes** -- Consultez la croissance de l'appartenance, le désabonnement et la présence de chaque groupe dans un seul tableau. Voir [Santé des groupes](./groups-health.md).

## Qui peut faire quoi

B1 Admin n'affiche chaque bouton qu'aux personnes dont le rôle le permet. En bref : **Modifier les groupes** gère les groupes eux-mêmes (ajouter, modifier, dupliquer, archiver, supprimer, exporter) ; **Voir les membres du groupe** et **Modifier les membres du groupe** couvrent la consultation et la modification de l'appartenance, l'approbation des demandes d'adhésion et l'envoi de courriels ou de notifications aux membres ; **Modifier la présence** et **Voir la présence** couvrent les séances ; et les responsables de groupe disposent des notes du responsable, des formulaires liés et de l'impression des listes pour leurs propres groupes. Le tableau complet se trouve dans [La page du groupe](./group-page.md#who-can-do-what).

## Premiers pas {#getting-started}

Pour accéder aux Groupes, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche de B1 Admin), développez **Personnes**, puis cliquez sur **Groupes**. Vous verrez tous vos groupes existants, que vous pouvez filtrer par catégorie.

:::tip
Si vous débutez, commencez par créer quelques catégories qui correspondent à la structure de votre église (par exemple « Ministères », « Petits groupes », « Comités »). Ajoutez ensuite des groupes individuels dans chaque catégorie. Consultez [Créer des groupes](./creating-groups.md) pour un guide pas à pas.
:::

:::info
Les membres d'un groupe doivent d'abord exister dans votre répertoire [Personnes](../people/adding-people.md) avant de pouvoir être ajoutés à un groupe. Si vous configurez B1 pour la première fois, [importez les données de vos membres](../people/importing-data.md) avant de créer des groupes.
:::
