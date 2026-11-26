---
title: "Santé des groupes"
description: "Vérifiez la santé des groupes dans B1 Admin grâce à un tableau sur 90 jours des membres, des arrivées, des départs, du taux de désabonnement et de la présence moyenne, pour repérer les groupes qui ont besoin d'un suivi."
---

# Santé des groupes

<div class="article-intro">

Le tableau de bord Santé des groupes vous offre une vue d'ensemble de l'état de tous vos groupes -- tendances d'appartenance, moyennes de présence, croissance ou attrition au cours des 90 derniers jours -- le tout dans un seul tableau triable.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin d'au moins quelques groupes comptant des membres pour voir des données significatives. Voir [Créer des groupes](./creating-groups.md).
- Vous avez besoin de l'autorisation **Voir les membres du groupe** pour ouvrir la Santé des groupes. Les colonnes **Présence moy.** et le graphique **Tendance de présence** d'un groupe nécessitent aussi **Voir le récapitulatif des présences** ; sans elle, ils affichent un tiret. Voir [Rôles et autorisations](../people/roles-permissions.md).
- Les données de présence proviennent des séances enregistrées. Voir la section [Présences](../attendance/index.md).

</div>

## Ouvrir la santé des groupes {#opening-groups-health}

Dans B1 Admin, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), développez **Personnes**, cliquez sur **Groupes**, puis cliquez sur le bouton **Santé des groupes** dans l'en-tête de la page. Le tableau de bord charge un tableau avec une ligne par groupe.

## Colonnes {#columns}

| Colonne | Ce qu'elle affiche |
|--------|--------------|
| **Nom** | Le nom du groupe, lié à la page de détail du groupe |
| **Catégorie** | La catégorie du groupe |
| **Membres** | Nombre actuel de membres actifs |
| **Arrivées (90 j)** | Membres arrivés au cours des 90 derniers jours |
| **Départs (90 j)** | Membres partis au cours des 90 derniers jours |
| **Désabonnement (90 j)** | Les membres partis au cours des 90 derniers jours, en pourcentage de la taille du groupe il y a 90 jours (membres actuels, moins ceux arrivés, plus ceux partis), à une décimale près. Un groupe de 20 qui perd 2 membres affiche 10 %. |
| **Présence moy.** | Nombre moyen de personnes présentes par séance au cours des 13 dernières semaines, à une décimale près, ou « - » si le groupe n'a eu aucune séance pendant cette période (ou si vous n'avez pas **Voir le récapitulatif des présences**) |
| **Âge moyen** | Âge moyen des membres dont la date de naissance est au dossier, arrondi à l'année entière, ou « - » si aucun n'en a une |
| **Femmes** / **Hommes** | Nombre de membres de sexe féminin et masculin |

Seuls les groupes réguliers sont listés ; les équipes de service et les ministères sont exclus. Le tableau est d'abord trié par nom. Cliquez sur n'importe quel en-tête de colonne pour trier le tableau selon cette colonne. Cliquez à nouveau pour inverser le sens du tri. Cliquez sur **Groupes** en haut de la page pour revenir à la liste des groupes.

## La santé d'un seul groupe {#one-groups-health}

La page de chaque groupe comporte une section **Santé** avec un résumé d'une ligne (membres, arrivées et départs des 90 derniers jours). Cliquez sur **Voir la santé** pour ouvrir la vue de santé du groupe : ses chiffres **Membres**, **Arrivées (90 j)**, **Départs (90 j)** et **Désabonnement (90 j)**, un graphique en colonnes **Évolution de l'appartenance (12 mois)** indiquant chaque mois les personnes **Arrivées** et **Départs**, un graphique linéaire **Tendance de présence** de la présence hebdomadaire pour les groupes qui suivent les présences, ainsi que des graphiques **Âge** et **Sexe** de ses membres. Les graphiques sans données affichent « Aucune donnée ». La section et la vue apparaissent pour les personnes qui ont **Voir les membres du groupe** ; voir [La page du groupe](./group-page.md#health).

## Utiliser les données de santé {#using-health-data}

- **Désabonnement élevé + peu d'arrivées** — un groupe qui rétrécit et ne remplace pas les membres perdus. Mérite une discussion avec le responsable du groupe.
- **Beaucoup d'arrivées + faible présence** — des personnes s'inscrivent sans venir. Envisagez un suivi d'engagement.
- **Présence moyenne élevée** — un groupe sain et actif. Modèle potentiel pour d'autres groupes.

:::tip
Cliquer sur le nom d'un groupe vous mène directement à sa page de détail, où vous pouvez examiner les membres, les fiches de présence et les événements du calendrier un par un.
:::

## Articles connexes {#related-articles}

- [Créer des groupes](./creating-groups.md) — configurer les groupes
- [Membres du groupe](./group-members.md) — gérer l'appartenance aux groupes
- [Suivi des présences](../attendance/tracking-attendance.md) — enregistrer les séances de présence qui alimentent ce tableau de bord
