---
title: "Rapport d'engagement"
description: "Utilisez le rapport d'engagement de B1 Admin pour comparer la présence à la période précédente, voir les premiers visiteurs qui sont revenus, repérer les personnes qui ont cessé de venir et suivre la participation aux groupes et aux bénévoles."
---

# Rapport d'engagement

<div class="article-intro">

Le rapport d'engagement compare une plage de dates avec le même nombre de jours qui la précède immédiatement. Il indique qui a assisté, qui a visité pour la première fois puis est revenu, qui a assisté à la période précédente mais pas à celle-ci, comment la participation aux groupes a évolué et, pour les éditeurs de plans, combien de personnes ont servi dans chaque ministère. Chaque liste peut être ouverte pour voir les personnes derrière le chiffre, et exportée vers un tableur.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin des deux autorisations **Voir la présence** et **Voir les personnes** ([autorisations](../settings/roles-permissions.md)). Sans l'une ou l'autre, l'onglet **Engagement** n'apparaît pas.
- Le décompte des **Bénévoles** et le tableau **Bénévoles par ministère** nécessitent également **Modifier les plans**.
- Le rapport est établi à partir des enregistrements et de la présence consignée ; assurez-vous donc que la présence est [suivie de manière cohérente](../attendance/tracking-attendance.md).

</div>

## Lancer le rapport {#running-the-report}

1. Ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) et choisissez **Personnes > Présence**.
2. Cliquez sur **Toutes les années**, puis choisissez l'onglet **Engagement** (après **Présence aux groupes**).
3. Le rapport s'ouvre sur les 28 derniers jours, jusqu'à aujourd'hui. Pour modifier la période, définissez **Du** et **Au**, puis cliquez sur **Lancer le rapport**. La période peut durer de 1 à 366 jours ; en dehors de cette plage, **Lancer le rapport** est désactivé et le rapport affiche « Choisissez une période de 1 à 366 jours. »

L'en-tête indique la période, suivie de « Comparée aux mêmes jours à partir du » et de la date de début de la période de comparaison. Par exemple, une période de 28 jours est comparée aux 28 jours qui la précèdent. Chaque personne n'est comptée qu'une fois par date, même si elle a assisté à plusieurs services ce jour-là.

## Cartes récapitulatives {#summary-cards}

En haut, une rangée de cartes affiche les décomptes de la période. Cliquez sur une carte pour lister les personnes qu'elle comptabilise.

| Carte | Ce qu'elle comptabilise |
|---|---|
| **Présents** | Toutes les personnes ayant assisté au moins une fois pendant la période. La carte indique aussi combien de personnes ont assisté pendant la période précédente. |
| **Première visite enregistrée** | Personnes dont la première présence au dossier tombe pendant la période (« Aucune visite antérieure au dossier »). |
| **Revenus** | Premiers visiteurs ayant assisté à plus d'une date pendant la période, avec le pourcentage de premiers visiteurs qui sont revenus. |
| **Absents cette période** | Personnes ayant assisté pendant la période précédente mais pas pendant celle-ci. |
| **Bénévoles** | Personnes ayant une affectation de service acceptée sur un plan daté de la période, dans un ministère non confidentiel. Affiché uniquement aux personnes disposant de **Modifier les plans**. |

Sous les cartes, une ligne indique les foyers : combien de foyers ont eu une première visite enregistrée pendant la période, et combien d'entre eux sont venus à une autre date. Les différents membres d'un foyer peuvent être venus lors de visites différentes.

Les personnes qui ont été retirées de votre annuaire sont exclues de tous les décomptes.

## Présence hebdomadaire {#weekly-attendance}

Le graphique **Présence hebdomadaire** indique le nombre de personnes uniques dans chaque tranche de sept jours, comptée à partir de la date **Du** (et non du dimanche). La dernière tranche peut être plus courte que sept jours. Cliquez sur **Exporter les semaines** pour télécharger la date de début et le nombre de personnes de chaque semaine.

## Liste des personnes {#people-list}

Sous le graphique, la liste de la carte sélectionnée indique le nom de chaque personne, ses **Jours de présence** pendant la période, ses **Jours précédents** pendant la période de comparaison et sa **Dernière visite dans la plage ou la comparaison**. Les noms sont triés par ordre alphabétique et renvoient à la fiche de la personne.

- Saisissez dans **Rechercher une personne** pour réduire la liste par nom.
- La liste affiche 25 personnes à la fois ; cliquez sur **Afficher plus** pour les 25 suivantes.
- Cliquez sur **Exporter les personnes** pour télécharger la liste affichée, y compris le filtre de nom éventuel, au format CSV.

## Bénévoles par ministère {#ministry-volunteers}

Les personnes disposant de **Modifier les plans** voient aussi le tableau **Bénévoles par ministère**. Pour chaque ministère, il indique les **Bénévoles** (personnes ayant une affectation acceptée pendant la période), le **Précédent** (le même décompte pour la période de comparaison) et la **Variation**, les plus fortes hausses en premier. Chaque personne n'est comptée qu'une fois par ministère. Les ministères confidentiels sont exclus. Cliquez sur **Exporter les ministères** pour télécharger le tableau.

## Participation aux groupes {#group-participation}

Le tableau **Participation aux groupes** répertorie chaque groupe ayant eu des sessions de présence pendant l'une ou l'autre période :

- **Personnes** -- personnes uniques ayant assisté à une session pendant la période.
- **Précédent** -- le même décompte pour la période de comparaison.
- **Variation** -- la différence, avec les plus fortes hausses en premier.
- **Session la plus fréquentée** -- le plus grand nombre de personnes présentes à une seule session pendant la période.
- **Capacité** -- la capacité du groupe, si elle est définie. Lorsque la session la plus fréquentée atteint 80 % de la capacité ou plus, elle est marquée **Proche de la limite ou dépassée**.

Les noms de groupes renvoient au groupe. Les groupes confidentiels sont exclus. Cliquez sur **Exporter les groupes** pour télécharger le tableau.

:::tip
Utilisez **Absents cette période** pour établir une liste de suivi des personnes qui ont cessé de venir, et **Revenus** pour voir si les premiers visiteurs reviennent.
:::

## Articles connexes {#related-articles}

- [Rapports de présence](./attendance-reports.md) -- Tendance de présence, Présence aux groupes et Présence aux groupes par jour
- [Suivi de la présence](../attendance/tracking-attendance.md) -- comment les données de présence sont collectées
- [Rôles et autorisations](../settings/roles-permissions.md) -- accorder les autorisations dont le rapport a besoin
