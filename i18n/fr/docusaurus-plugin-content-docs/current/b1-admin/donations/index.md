---
title: "Dons"
description: "Enregistrez, organisez et analysez les dons de votre église dans B1 Admin, des lots, fonds et campagnes jusqu'aux relevés annuels et aux dons en ligne."
---

# Dons

<div class="article-intro">

La section Dons de B1 Admin vous fournit tout ce dont vous avez besoin pour gérer les dons de votre église. De l'enregistrement des offrandes hebdomadaires à la production des relevés fiscaux annuels, tous vos outils de dons sont regroupés au même endroit afin que vous gardiez une vue d'ensemble des finances de votre église.

</div>

## Sous-sections

Vous trouverez les pages suivantes dans la section Dons :

### Summary

La page **Summary** offre une vue d'ensemble visuelle de toutes les activités de dons. Elle affiche des graphiques et des rapports filtrés pour vous permettre de repérer rapidement les tendances de dons dans votre église. Consultez [Rapports sur les dons](donation-reports.md) pour plus de détails sur l'utilisation du résumé et des outils de rapport.

### Batches

**[Lots](batches.md)** vous permettent de regrouper les dons -- par exemple, tous les chèques et espèces collectés lors de l'offrande d'un dimanche. Chaque lot suit le nombre de dons et le montant total pour faciliter le rapprochement. Une fois un lot compté, une personne disposant de **Edit Donations** peut le clôturer afin que les bénévoles du comptage ne puissent plus le modifier. Les bénévoles qui n'ont que l'autorisation **Enter Donations** voient les lots ouverts, peuvent les ouvrir et y saisir des dons, sans voir les lots clôturés ni le reste de la section Dons.

### Funds

Les **[Fonds](funds.md)** classent vos dons selon leur objet. Les exemples courants incluent le Fonds général, le Fonds de construction et les Missions. Vous pouvez indiquer pour chaque fonds s'il est déductible des impôts ou non.

### Campaigns

Les **[Campagnes](campaigns.md)** suivent une collecte de fonds vers un objectif, avec les promesses de dons des membres ainsi que les dons effectivement reçus pour le fonds de la campagne.

### Giving Statements

La page **[Giving Statements](giving-statements.md)** génère les relevés annuels de dons pour vos donateurs. Vous pouvez télécharger des fichiers CSV individuels ou imprimer tous les relevés en une seule fois.

### Failed Gifts

**[Failed Gifts](failed-gifts.md)** répertorie les dons en ligne récurrents que la passerelle de paiement n'a pas pu encaisser, avec le donateur, le montant, la date et le message de la passerelle, ainsi qu'un bouton **Retry**. B1 rappelle au donateur par e-mail tant que le don n'est pas réglé.

### Import Missing Gifts

Si vous acceptez les dons en ligne via Stripe ou Kingdom Funding, l'outil **[Import Missing Gifts](stripe-import.md)** vous permet de récupérer les dons que la passerelle a reçus mais que B1 Admin n'a jamais enregistrés, afin que tout soit regroupé dans un seul système.

## Dons sur la fiche d'une personne

En dehors de la section Dons, chaque fiche de personne de **People** comporte une carte **Donations** affichant les dons de l'année en cours, ainsi qu'une vue complète des dons : chaque don enregistré, un **Statement** imprimable pour n'importe quelle année, un export **CSV**, et des outils pour donner au nom du donateur et gérer ses dons récurrents et ses moyens de paiement enregistrés. Consultez [Dons sur la fiche d'une personne](person-giving.md).

## Dons en ligne

B1 Admin s'intègre à **Stripe**, **Kingdom Funding**, **Paystack** et **PawaPay** (argent mobile) pour accepter les dons en ligne. Une fois configurés, les membres peuvent donner via votre site B1.church, et ces dons apparaissent automatiquement dans vos registres. Consultez [Configuration des dons en ligne](online-giving-setup.md) pour commencer, et la [Référence des paramètres de dons](giving-settings.md) pour savoir à quoi correspond chaque champ sous **Settings > Giving**.

## Qui peut voir quoi {#who-can-see-what}

L'accès à la section Dons est contrôlé par les autorisations **Donations** définies dans [Rôles et autorisations](../settings/roles-permissions.md) :

| Page ou action | Autorisation requise |
|----------------|-------------------|
| Tableau de bord **Summary**, liste **Funds**, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| Vue **Lapsed Givers**, les dons de la page Giving Statements | **View Donations** |
| Liste **Batches** | **View Donation Summaries** ; **Enter Donations** seul ne permet de voir que les lots ouverts, sans **Print** ni **Export** |
| Ouvrir un lot et voir ses dons | **View Donations**, ou **Enter Donations** tant que le lot est ouvert |
| Page de détail d'un fonds, **Giving Link** d'un fonds, imprimer un reçu, **Print** de tous les lots | **View Donations** |
| Ajouter des lots et saisir des dons dans des lots ouverts | **Enter Donations** (ou **Edit Donations**) |
| Clôturer ou rouvrir un lot, supprimer un lot, modifier les fonds et campagnes, ajouter des promesses, rembourser, **Log a gift**, donner au nom d'un donateur | **Edit Donations** |
| Page **Failed Gifts** | **View Donations** ; **Retry** nécessite **Edit Donations** |
| **Import Missing Gifts** | **Edit Donations**, et le fournisseur de l'église doit être Stripe ou Kingdom Funding |
| Dons sur la fiche d'une personne | **View Donations** ; **Log a gift** nécessite **Edit Donations** |
| **Settings > Giving** et **Giving privacy** | **Edit Settings** |

Une personne disposant de **Enter Donations** mais sans **View Donation Summaries** ne voit que **Batches** sous **Donations** dans le menu, et uniquement les lots encore ouverts.

:::tip
Si vous découvrez les dons dans B1 Admin, commencez par [configurer vos fonds](funds.md), puis [créez votre premier lot](batches.md) et [enregistrez les dons](recording-donations.md) dedans.
:::

## Étapes suivantes

- [Enregistrer des dons](recording-donations.md) -- saisir des dons dans un lot
- [Dons sur la fiche d'une personne](person-giving.md) -- l'historique d'un donateur, son relevé, ses dons récurrents et ses moyens de paiement
- [Lots de dons](batches.md) -- organiser les dons en groupes
- [Gérer les fonds](funds.md) -- configurer et gérer les catégories de dons
- [Campagnes et promesses](campaigns.md) -- suivre un objectif de collecte et les promesses des membres
- [Relevés de dons](giving-statements.md) -- générer les relevés fiscaux des donateurs
- [Configuration des dons en ligne](online-giving-setup.md) -- connecter Stripe, Kingdom Funding, Paystack ou PawaPay
- [Référence des paramètres de dons](giving-settings.md) -- chaque champ sous Settings > Giving
- [Dons échoués](failed-gifts.md) -- relancer les prélèvements refusés et faire le suivi auprès des donateurs
- [Prise en charge multi-devises](multi-currency.md) -- dons et totaux dans plusieurs devises
- [Import Missing Gifts](stripe-import.md) -- importer les transactions en ligne
- [Rapports sur les dons](donation-reports.md) -- consulter et filtrer les résumés de dons
