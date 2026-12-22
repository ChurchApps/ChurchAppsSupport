---
title: "Rapports"
description: "Trouvez et lancez les rapports intégrés de B1 Admin pour les anniversaires, les tendances de présence, les totaux de dons et le journal d'audit, selon la section dans laquelle vous vous trouvez."
---

# Rapports

<div class="article-intro">

B1 Admin vous offre plusieurs façons d'extraire des données sur votre communauté, vos présences et vos dons. Les rapports sont intégrés aux sections pertinentes de l'application plutôt que regroupés sur une page unique.

</div>

## Vidéo de formation {#training-video}

<YouTube id="vn5SonVe94Q" title="Générer des rapports dans B1" next="Connecter des intégrations dans B1" nextUrl="/docs/b1-admin/integrations" />

## Où trouver les rapports {#where-to-find-reports}

### Personnes {#people}
- **[Listes des anniversaires et des anniversaires de mariage](./birthday-report.md)** -- Filtrez par Mois de naissance ou Mois d'anniversaire de mariage dans **Personnes → Recherche avancée** pour obtenir une liste des anniversaires ou anniversaires de mariage à venir, ou lancez les rapports **Anniversaires par mois** et **Anniversaires de mariage par mois** par adresse (voir ci-dessous).

### Présences {#attendance}
- **[Rapports de présence](./attendance-reports.md)** -- Les tendances de présence et les données de présence par groupe se trouvent dans la section **Présences**.
- **[Rapport d'engagement](./engagement-report.md)** -- Comparez une période à la précédente : premiers visiteurs revenus, personnes qui ont cessé de venir, et participation aux groupes et au bénévolat. Se trouve sous l'onglet **Engagement**, dans **Présences > Toutes les années**.

### Dons {#donations}
- **[Sommaire des dons](./donation-summary.md)** -- Les totaux de dons et la ventilation par fonds se trouvent dans la section **Dons**.

### Paramètres {#settings}
- **[Journal d'audit](./audit-log.md)** -- Suivez toutes les modifications et actions de votre système de gestion d'église (se trouve sous **Paramètres → Journal d'audit**).

## Lancer un rapport par adresse {#running-a-report-by-address}

Les rapports intégrés de B1 s'ouvrent à l'adresse **admin.b1.church/reports/`<nom>`**. Ils n'ont aucune entrée dans les menus ; ajoutez donc à vos favoris ceux que vous utilisez. Chaque page de rapport affiche le titre et la description du rapport, un panneau **Filtrer le rapport** à droite avec les listes déroulantes et les dates du rapport, et un bouton **Exécuter le rapport** ; les résultats apparaissent à gauche sous forme de tableau ou de graphique, avec l'impression et **Options de téléchargement** lorsque le rapport les propose. Un rapport ne se charge que pour les personnes ayant l'autorisation dont il a besoin.

| Adresse | Rapport | Filtres | Autorisation requise |
|---|---|---|---|
| `/reports/birthdays` | **Anniversaires par mois** -- toutes les personnes ayant un anniversaire dans le mois choisi | **Mois**, **Groupe** | Voir les personnes |
| `/reports/anniversaries` | **Anniversaires de mariage par mois** -- toutes les personnes ayant un anniversaire de mariage dans le mois choisi | **Mois**, **Groupe** | Voir les personnes |
| `/reports/attendanceTrend` | [Tendance de présence](./attendance-reports.md#attendance-trend) -- visites par semaine | Campus, Service, Heure du service, Groupe, dates | Voir les présences |
| `/reports/headcountTrend` | **Tendance du décompte** -- les totaux de [décompte](../attendance/headcount-entry.md) saisis à la main par semaine, sous forme de graphique linéaire et de tableau | Campus, Service, Heure du service, Groupe | Voir les présences |
| `/reports/groupAttendance` | [Présence aux groupes](./attendance-reports.md#group-attendance) -- qui a assisté à chaque séance de groupe | Campus, Service, dates | Voir les présences |
| `/reports/dailyGroupAttendance` | [Présence aux groupes par jour](./attendance-reports.md#daily-group-attendance) -- le décompte d'un groupe par jour | Campus, Service, Heure du service, Groupe | Voir les présences |
| `/reports/donationSummary` | [Sommaire des dons](./donation-summary.md) -- totaux des dons par fonds | Fonds, dates | Voir les sommaires de dons |
| `/reports/lapsedGivers` | [Donateurs inactifs](../donations/donation-reports.md#lapsed-givers) -- personnes qui ont donné pendant une période mais plus depuis | Dates de la période | Voir les dons |

Le [Rapport d'engagement](./engagement-report.md) n'a pas d'adresse propre ; ouvrez-le depuis **Présences > Toutes les années > Engagement**. Les rapports sur les présences et les dons sont aussi accessibles depuis leur propre section (**Présences > Toutes les années** et **Dons > Sommaire**), ce qui est la façon habituelle de les lancer.

:::info
La qualité des rapports dépend de la régularité de la saisie des données. Assurez-vous que votre équipe [suit les présences](../attendance/tracking-attendance.md), [enregistre les dons](../donations/recording-donations.md) et tient les [fiches des personnes](../people/adding-people.md) à jour pour obtenir les résultats les plus exacts.
:::
