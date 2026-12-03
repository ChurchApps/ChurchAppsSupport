---
title: "Dons"
description: "Enregistrez, organisez et analysez les dons de votre église dans B1 Admin, des lots, fonds et campagnes jusqu'aux relevés de fin d'année et aux dons en ligne."
---

# Dons

<div class="article-intro">

La section Dons de B1 Admin vous fournit tout ce dont vous avez besoin pour gérer les dons de votre église. De l'enregistrement des offrandes hebdomadaires à la génération des relevés fiscaux de fin d'année, tous vos outils de dons sont réunis au même endroit afin que vous puissiez garder le contrôle des finances de votre église.

</div>

## Sous-sections {#sub-sections}

Vous trouverez les pages suivantes dans la section Dons :

### Résumé {#summary}

La page **Résumé** vous offre une vue d'ensemble visuelle de toute l'activité de dons. Elle affiche des graphiques et des rapports filtrés afin que vous puissiez voir rapidement les tendances des dons dans votre église. Consultez [Rapports sur les dons](donation-reports.md) pour plus de détails sur l'utilisation des outils de résumé et de rapport.

### Lots {#batches}

Les **[Lots](batches.md)** vous permettent de regrouper les dons -- par exemple, tous les chèques et l'argent comptant recueillis lors d'une offrande du dimanche. Chaque lot suit son nombre de dons et son montant total pour faciliter le rapprochement. Une fois le lot compté, une personne disposant de l'autorisation **Modifier les dons** peut le fermer afin que les bénévoles chargés du comptage ne puissent plus le modifier. Les bénévoles disposant de la seule autorisation **Saisir des dons** voient les lots ouverts, les ouvrent et y saisissent des dons, sans voir les lots fermés ni le reste de la section Dons.

### Fonds {#funds}

Les **[Fonds](funds.md)** classent vos dons selon leur objectif. Les exemples courants incluent le Fonds général, le Fonds de construction et les Missions. Vous pouvez indiquer pour chaque fonds s'il est déductible d'impôt ou non.

### Campagnes {#campaigns}

Les **[Campagnes](campaigns.md)** suivent une collecte de fonds vers un objectif, avec les engagements des membres en parallèle des dons réels versés au fonds de la campagne.

### Relevés de dons {#giving-statements}

La page **[Relevés de dons](giving-statements.md)** génère les relevés de dons de fin d'année pour vos donateurs. Vous pouvez télécharger des fichiers CSV individuels ou imprimer tous les relevés en une seule fois.

### Dons échoués {#failed-gifts}

**[Dons échoués](failed-gifts.md)** liste les dons en ligne récurrents que la passerelle de paiement n'a pas pu encaisser, avec le donateur, le montant, la date et le message de la passerelle, ainsi qu'un bouton **Réessayer**. B1 rappelle au donateur par courriel tant que le don reste impayé.

### Importation Stripe {#stripe-import}

Si vous acceptez des dons en ligne par Stripe, l'outil **[Importation Stripe](stripe-import.md)** vous permet d'importer ces transactions dans B1 Admin afin que tout se trouve dans un même système.

## Dons sur la fiche d'une personne {#giving-on-a-persons-record}

En dehors de la section Dons, chaque fiche de personne dans **Personnes** comporte une carte **Dons** avec les dons de l'année en cours, ainsi qu'une vue complète des dons : tous les dons enregistrés, un **Relevé** imprimable pour n'importe quelle année, un export **CSV**, et des outils pour donner au nom du donateur et gérer ses dons récurrents et ses moyens de paiement enregistrés. Voir [Dons sur la fiche d'une personne](person-giving.md).

## Dons en ligne {#online-giving}

B1 Admin s'intègre à **Stripe**, **Kingdom Funding** et **Paystack** pour accepter les dons en ligne. Une fois configuré, les membres peuvent donner depuis votre site B1.church, et ces dons apparaissent automatiquement dans vos registres. Consultez [Configuration des dons en ligne](online-giving-setup.md) pour commencer, et la [Référence des paramètres de dons](giving-settings.md) pour la fonction de chaque champ sous **Paramètres > Dons**.

## Qui peut voir quoi {#who-can-see-what}

L'accès à la section Dons est contrôlé par les autorisations **Dons** dans [Rôles et autorisations](../settings/roles-permissions.md) :

| Page ou action | Autorisation requise |
|----------------|----------------------|
| Tableau de bord **Résumé**, liste des **Fonds**, **Campagnes**, **Relevés de dons** | **Voir les résumés de dons** |
| Vue **Donateurs inactifs**, les dons de la page Relevés de dons | **Voir les dons** |
| Liste des **Lots** | **Voir les résumés de dons** ; **Saisir des dons** seul ne voit que les lots ouverts, sans **Imprimer** ni **Exporter** |
| Ouvrir un lot et voir ses dons | **Voir les dons**, ou **Saisir des dons** tant que le lot est ouvert |
| La page de détail d'un fonds, le **Lien de don** d'un fonds, imprimer un reçu, **Imprimer** tous les lots | **Voir les dons** |
| Ajouter des lots et saisir des dons dans les lots ouverts | **Saisir des dons** (ou **Modifier les dons**) |
| Fermer ou rouvrir un lot, supprimer un lot, modifier les fonds et les campagnes, ajouter des engagements, rembourser, **Enregistrer un don**, donner au nom d'un donateur | **Modifier les dons** |
| Page **Dons échoués** | **Voir les dons** ; **Réessayer** nécessite **Modifier les dons** |
| **Importation Stripe** | **Modifier les dons**, et le fournisseur de l'église doit être Stripe |
| Dons sur une fiche de personne | **Voir les dons** ; **Enregistrer un don** nécessite **Modifier les dons** |
| **Paramètres > Dons** et **Confidentialité des dons** | **Modifier les paramètres** |

Une personne disposant de **Saisir des dons** mais pas de **Voir les résumés de dons** ne voit que **Lots** sous **Dons** dans le menu, et seulement les lots encore ouverts.

:::tip
Si vous découvrez les dons dans B1 Admin, commencez par [configurer vos fonds](funds.md), puis [créez votre premier lot](batches.md) et [enregistrez les dons](recording-donations.md) dans ce lot.
:::

## Étapes suivantes {#next-steps}

- [Enregistrer des dons](recording-donations.md) -- saisir des dons dans un lot
- [Dons sur la fiche d'une personne](person-giving.md) -- l'historique, le relevé, les dons récurrents et les moyens de paiement d'un donateur
- [Lots de dons](batches.md) -- organiser les dons en groupes
- [Gestion des fonds](funds.md) -- configurer et gérer les catégories de dons
- [Campagnes et engagements](campaigns.md) -- suivre un objectif de collecte et les engagements des membres
- [Relevés de dons](giving-statements.md) -- générer les relevés fiscaux pour les donateurs
- [Configuration des dons en ligne](online-giving-setup.md) -- connecter Stripe, Kingdom Funding ou Paystack
- [Référence des paramètres de dons](giving-settings.md) -- chaque champ sous Paramètres > Dons
- [Dons récurrents échoués](failed-gifts.md) -- relancer les prélèvements récurrents refusés et faire le suivi auprès des donateurs
- [Multidevise](multi-currency.md) -- dons et totaux dans plusieurs devises
- [Importation Stripe](stripe-import.md) -- importer les transactions en ligne
- [Rapports sur les dons](donation-reports.md) -- consulter et filtrer les résumés de dons
