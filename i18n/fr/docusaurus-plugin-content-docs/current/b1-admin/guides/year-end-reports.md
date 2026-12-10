---
title: "Guide : générer les rapports de dons de fin d'année"
description: "Dans B1 Admin, finalisez les registres de dons de l'année, vérifiez les paramètres fiscaux des fonds et générez les relevés de dons déductibles d'impôt pour chaque donateur."
---

# Générer les rapports de dons de fin d'année

<div class="article-intro">

Suivez le processus de fin d'année : finaliser vos registres de dons, vérifier les paramètres des fonds et générer les relevés de dons déductibles d'impôt pour chaque donateur. Cela se fait généralement début janvier pour l'année civile précédente. Si l'année fiscale de votre église commence un autre mois, définissez **L'année du relevé commence en** (étape 4) et lancez ce processus une fois cette année clôturée.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Un compte B1 Admin disposant d'un accès aux finances
- Les dons enregistrés tout au long de l'année (en ligne via Stripe et/ou saisis manuellement)
- Un accès à votre compte Stripe si vous acceptez les dons en ligne

</div>

## Étape 1 : importer les dernières transactions en ligne

Vérifiez que tous les dons en ligne de la fin de l'année figurent dans votre système.

Suivez le guide [Importer les dons manquants](../donations/stripe-import.md) pour :

1. Dans le [menu de raccourcis](../introduction.md#getting-around-with-the-jump-menu), choisissez **Dons > Importer les dons manquants** (cette option n'apparaît que lorsque votre fournisseur de dons est Stripe ou Kingdom Funding)
2. Définissez la **Date de début** et la **Date de fin** pour couvrir la fin de l'année (par exemple, du 1er au 31 décembre)
3. Cliquez d'abord sur **Aperçu** pour vérifier, puis sur **Importer les dons manquants** pour finaliser

:::warning
Lancez cet import avant de générer les relevés. Toute transaction non importée n'apparaîtra pas sur les relevés des donateurs.
:::

## Étape 2 : vérifier les rapports de dons

Vérifiez que vos registres sont exacts avant de générer les relevés.

Suivez le guide [Rapports de dons](../donations/donation-reports.md) pour :

1. Dans le menu de raccourcis, choisissez **Dons > Résumé**, définissez la **Date de début** et la **Date de fin** dans **Filtrer le rapport** sur l'année complète, puis cliquez sur **Exécuter le rapport**
2. Examinez les totaux par fonds et comparez-les à vos relevés bancaires pour repérer les écarts. Cliquez sur **Options de téléchargement** et choisissez **Résumé** pour un CSV
3. Ouvrez les lots individuels sous **Dons > Lots** pour vérifier les détails par donateur si nécessaire

## Étape 3 : vérifier le statut fiscal des fonds

Assurez-vous que le paramètre déductible d'impôt de chaque fonds est correct pour que les relevés soient exacts.

Suivez le guide [Fonds](../donations/funds.md) pour :

1. Dans le menu de raccourcis, choisissez **Dons > Fonds** et vérifiez le **Statut fiscal** de chaque fonds
2. Cliquez sur **Modifier** sur un fonds pour changer son paramètre **Déductible d'impôt**

:::info
Seuls les dons aux fonds marqués comme déductibles d'impôt apparaîtront sur les relevés de dons. Si un fonds devrait être déductible d'impôt mais n'est pas marqué ainsi, mettez-le à jour avant de générer les relevés.
:::

## Étape 4 : générer les relevés de dons

Créez les relevés de dons officiels pour vos donateurs.

Suivez le guide [Relevés de dons](../donations/giving-statements.md) pour :

1. Dans le menu de raccourcis, choisissez **Dons > Relevés de dons**
2. Cliquez sur **Format du relevé** et vérifiez les [paramètres du relevé](../donations/giving-statements.md#statement-settings) avant d'imprimer : **Numéro fiscal** et **Adresse de l'organisme** (imprimés sur le relevé Standard lorsqu'ils sont renseignés), **Avertissement fiscal** (votre propre texte à la place de la phrase standard « aucun bien ou service »), et **L'année du relevé commence en** (janvier, sauf si l'année fiscale de votre église commence un autre mois). Les églises du Canada, d'Australie ou de Nouvelle-Zélande peuvent aussi passer **Format du relevé** à la mise en page officielle de reçu de leur pays
3. De retour sur la page Relevés de dons, sélectionnez l'**Année** et examinez les statistiques récapitulatives
4. Choisissez votre méthode de téléchargement :
   - **Télécharger le ZIP** — des fichiers CSV individuels, un par donateur
   - **Tout imprimer** — une vue imprimable avec chaque relevé sur une nouvelle page, avec le logo de votre église en haut (si vous en avez téléversé un)

:::tip
Générez les relevés tôt en janvier, pendant que les registres sont à jour. Cela vous laisse le temps de corriger les problèmes avant de les envoyer par courrier.
:::

## Étape 5 : distribuer aux donateurs

Faites parvenir les relevés entre les mains de vos donateurs.

1. Imprimez et postez les relevés, ou envoyez les CSV individuels par e-mail aux donateurs
2. Les membres peuvent aussi consulter leur propre historique de dons et imprimer leurs relevés sur [B1.church ou dans l'application B1](../../b1-church/giving/donation-history.md)

## Terminé !

Vos rapports de dons de fin d'année sont complets. Les donateurs disposent de leurs relevés déductibles d'impôt, et vos registres financiers sont finalisés pour l'année.

## Articles connexes

- [Importer les dons manquants](../donations/stripe-import.md) — importer les transactions en ligne
- [Rapports de dons](../donations/donation-reports.md) — consulter les tendances et les totaux de dons
- [Fonds](../donations/funds.md) — gérer les fonds et leurs paramètres déductibles d'impôt
- [Relevés de dons](../donations/giving-statements.md) — générer les relevés de fin d'année, et voir [ce qui figure sur un relevé](../donations/giving-statements.md#whats-on-a-statement)
- [Enregistrer des dons](../donations/recording-donations.md) — saisir manuellement les dons en espèces ou par chèque
- [Historique des dons (Web)](../../b1-church/giving/donation-history.md) — vue en libre-service pour les membres
- [Guide de configuration des dons en ligne](./online-giving.md) — configuration initiale de Stripe et des dons
