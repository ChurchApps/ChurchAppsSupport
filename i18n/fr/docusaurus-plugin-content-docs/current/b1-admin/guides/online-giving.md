---
title: "Guide : configurer les dons en ligne"
description: "Configurez les dons en ligne dans B1 Admin en créant des fonds de dons, en connectant Stripe et en ajoutant une page Donner à votre site web B1.church pour les membres."
---

# Configurer les dons en ligne

<div class="article-intro">

Suivez toutes les étapes nécessaires pour accepter les dons en ligne dans votre église -- de la création des fonds de dons à la connexion de Stripe pour le traitement des paiements, jusqu'au partage de la page de dons avec votre communauté. Au terme de ce guide, les membres pourront donner en ligne via votre site web et votre application mobile.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Un compte B1 Admin avec un accès administrateur -- voir [Rôles et autorisations](../people/roles-permissions.md)
- Un compte Stripe (créez-en un gratuitement sur [stripe.com](https://stripe.com) si nécessaire)

</div>

## Étape 1 : créer les fonds de dons

Les fonds sont les catégories auxquelles les donateurs peuvent donner. Vous avez besoin d'au moins un fonds avant de pouvoir accepter des dons.

Suivez le guide [Fonds](../donations/funds.md) pour configurer vos catégories de dons :

1. Dans le [menu de navigation rapide](../introduction.md#getting-around-with-the-jump-menu), choisissez **Dons > Fonds** et cliquez sur **Ajouter un fonds**
2. Créez vos fonds les plus courants (par exemple, « Fonds général », « Fonds de construction », « Missions »)
3. Cochez **Déductible d'impôt** pour les fonds dont les dons doivent figurer sur les relevés de dons de fin d'année, et laissez **Visible pour les donateurs** coché pour les fonds que les donateurs doivent pouvoir choisir en ligne
4. Ajoutez facultativement une **Description** à chaque fonds. Les donateurs la voient sous le fonds, dans le formulaire de don

:::tip
Vous pouvez ajouter d'autres fonds à tout moment. Commencez par vos catégories de dons les plus courantes.
:::

## Étape 2 : connecter Stripe

Stripe gère tout le traitement des paiements. Vous connecterez votre compte Stripe à B1 Admin afin que les dons arrivent sur votre compte bancaire.

Suivez le guide [Configuration des dons en ligne](../donations/online-giving-setup.md) pour connecter Stripe :

1. Connectez-vous à votre tableau de bord Stripe et rendez-vous dans **Développeurs > Clés API** pour trouver votre clé publiable et votre clé secrète
2. Dans B1 Admin, allez dans **Paramètres**, cliquez sur **Modifier** dans la section **Dons**, et définissez **Fournisseur** sur **Stripe**
3. Collez la clé publiable dans **Clé publique** et la clé secrète dans **Clé secrète**, vérifiez la **Devise**, puis cliquez sur **Enregistrer**

B1 prend également en charge **Kingdom Funding**, **Paystack** (pour les églises en Afrique) et **PawaPay** (argent mobile en Afrique) comme prestataires de dons — voir [Configuration des dons en ligne](../donations/online-giving-setup.md).

:::warning
Stripe n'affiche votre clé secrète qu'une seule fois. Copiez-la et enregistrez-la avant de quitter le tableau de bord Stripe. Si vous la perdez, vous devrez en générer une nouvelle.
:::

## Étape 3 : ajouter une page de dons à votre site web

Rendez le don accessible en ajoutant une page de dons à votre site web B1.

Suivez les guides [Configuration des dons en ligne](../donations/online-giving-setup.md) et [Gérer les pages](../website/managing-pages.md) pour :

1. Ajouter un onglet **Don** à votre site B1.church (ou un élément **Don** à une page dans le créateur de site)
2. Votre adresse de dons sera : `https://votresousdomaine.b1.church/donate`
3. Les membres peuvent donner sans se connecter (page publique) ou se connecter pour utiliser leurs moyens de paiement enregistrés et consulter leur historique de dons
4. Pour envoyer les donateurs directement vers un seul fonds, cliquez sur **Lien de don** sur ce fonds dans **Dons > Fonds** pour copier un lien (ou télécharger un code QR) avec le fonds et le montant préremplis. Pour un lien vers la page de dons elle-même, cliquez sur **Lien vers la page de dons** en haut de la page Fonds
5. Cochez **Commencer par un don récurrent** dans l'une ou l'autre boîte de dialogue pour que le formulaire s'ouvre sur **Récurrent**, par exemple pour un appel « donner chaque mois » (voir [Liens qui commencent par un don récurrent](../donations/online-giving-setup.md#links-that-start-on-a-recurring-gift))

## Étape 4 : effectuer un don test

Avant d'annoncer la nouvelle à votre communauté, vérifiez que tout fonctionne.

1. Effectuez un petit don test pour vérifier que le parcours fonctionne de bout en bout
2. Vérifiez que le don apparaît dans B1 Admin, sous **Dons > Lots**

:::tip
Pour tester sans débits réels, vous pouvez d'abord enregistrer les clés de test de Stripe, puis les remplacer par vos clés de production dans **Paramètres > Dons** avant d'annoncer la nouvelle à votre communauté.
:::

## Étape 5 : annoncer à votre communauté

Faites savoir à vos membres qu'ils peuvent donner en ligne.

1. Partagez l'adresse de dons via votre site web, vos lettres d'information par courriel, vos feuillets d'église et les réseaux sociaux
2. Les membres peuvent aussi donner via l'[application B1](../../b1-church/giving/index.md) -- la fonction de dons y est intégrée

:::info
Les membres connectés peuvent enregistrer leurs moyens de paiement, configurer des dons récurrents et consulter leur historique de dons. Les dons anonymes fonctionnent aussi -- aucune connexion requise.
:::

## Étape 6 : gestion courante

Tenez vos registres de dons à jour et produisez des rapports tout au long de l'année.

1. Les dons en ligne sont enregistrés automatiquement. Utilisez [Importer les dons manquants](../donations/stripe-import.md) pour récupérer les transactions Stripe ou Kingdom Funding qui ne se sont pas synchronisées -- cliquez sur **Aperçu** pour voir ce qui manque, puis sur **Importer les manquants**
2. [Consultez les rapports de dons](../donations/donation-reports.md) sous **Dons > Résumé** pour suivre les tendances des dons et les totaux par fonds
3. Consultez **Dons > Dons en échec** pour les dons récurrents dont la carte a été refusée, et cliquez sur **Réessayer** une fois que le donateur a mis à jour son moyen de paiement
4. [Générez les relevés de dons de fin d'année](../donations/giving-statements.md) pour les dossiers fiscaux de vos donateurs

:::tip
Lancez un aperçu de l'importation des dons manquants avant de clore chaque mois, afin que vos registres correspondent à votre passerelle de paiement. Consultez le [guide des rapports de fin d'année](./year-end-reports.md) pour le processus complet de fin d'année.
:::

## C'est terminé !

Votre église accepte désormais les dons en ligne. Les membres peuvent donner via votre site web, l'application B1, ou tout appareil doté d'un navigateur web. Tous les dons sont automatiquement suivis dans B1 Admin.

## Articles connexes

- [Fonds](../donations/funds.md) — créer et gérer les catégories de dons
- [Référence des paramètres de dons](../donations/giving-settings.md) — chaque prestataire, chaque frais et chaque champ de relevé, y compris l'interrupteur **Frais de transaction** qui exige que les donateurs prennent en charge les frais
- [Dons échoués](../donations/failed-gifts.md) — ce qui se passe lorsqu'une carte refuse un don récurrent
- [Lots](../donations/batches.md) — organiser les dons en groupes
- [Enregistrer des dons](../donations/recording-donations.md) — saisir manuellement les dons en espèces et par chèque
- [Importer les dons manquants](../donations/stripe-import.md) — récupérer les transactions en ligne dans B1 Admin
- [Rapports de dons](../donations/donation-reports.md) — consulter les tendances et les totaux des dons
- [Relevés de dons](../donations/giving-statements.md) — générer les relevés fiscaux de fin d'année
- [Faire un don](../../b1-church/giving/making-donations.md) — l'expérience de don des membres sur B1.church et dans l'application B1
