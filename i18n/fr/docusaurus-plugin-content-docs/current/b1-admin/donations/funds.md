---
title: "Gestion des fonds"
description: "Créez et organisez les fonds de dons dans B1 Admin, définissez leur statut fiscal et leur visibilité pour les donateurs, et consultez les totaux par fonds et l'historique des dons pour vos rapports."
---

# Gestion des fonds

<div class="article-intro">

Les fonds vous permettent de classer les dons selon leur objectif afin de suivre le montant que votre église reçoit pour chaque domaine de ministère. Les fonds courants comprennent le Fonds général, le Fonds de construction, les Missions et le Ministère jeunesse, mais vous pouvez en créer autant que nécessaire.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de la permission **View Donation Summaries** pour ouvrir la page Fonds, de **View Donations** pour ouvrir la page de détail d'un fonds ou son **Lien de don**, et de **Edit Donations** pour ajouter, modifier ou supprimer des fonds (voir [Qui peut voir quoi](index.md#who-can-see-what))
- Décidez quelles catégories de dons votre église doit utiliser et si chacune doit être déductible d'impôt

</div>

## La page Fonds {#the-funds-page}

Accédez à **Dons > Fonds** pour voir la liste de tous vos fonds. Chaque ligne affiche le nom du fonds et son **Statut fiscal** (déductible ou non déductible d'impôt), qui détermine si les dons versés à ce fonds apparaissent sur les [relevés de dons](giving-statements.md) de fin d'année.

## Créer un nouveau fonds {#creating-a-new-fund}

1. Cliquez sur **Ajouter un fonds** en haut de la page.
2. Saisissez un nom pour le fonds (par exemple « Fonds de construction »).
3. Facultatif : saisissez une **Description** (jusqu'à 500 caractères ; un compteur sous la zone indique combien vous en avez utilisé), par exemple à quoi sert le fonds. Les donateurs la voient sous le fonds dans le formulaire de dons.
4. Cochez la case **Déductible d'impôt** si les dons versés à ce fonds doivent figurer sur les relevés de dons. La note sous la case change en conséquence : « Suit les dons. » lorsqu'elle est cochée, ou « Suit les transactions autres que des dons, comme les inscriptions au camp, les t-shirts, les billets d'événement, etc. » lorsqu'elle ne l'est pas. Les dons versés à des fonds non déductibles restent tout de même listés dans les dons du donateur sur sa fiche personne, et leur reçu unique omet la mention « aucun bien ni service ».
5. Laissez **Visible pour les donateurs** cochée pour afficher le fonds sur les formulaires de dons publics et des membres, ou décochez-la pour masquer le fonds aux donateurs tout en continuant de l'utiliser pour les dons saisis manuellement.
6. Cliquez sur **Enregistrer**.

Le nouveau fonds apparaît immédiatement dans votre liste et est disponible lors de la saisie des dons.

## Modifier et supprimer des fonds {#editing-and-deleting-funds}

- Pour modifier un fonds, cliquez sur **Modifier** sur sa ligne. Vous pouvez changer le nom ou la **Description**, activer ou désactiver le paramètre déductible d'impôt, ou activer ou désactiver **Visible pour les donateurs** pour l'afficher ou le masquer sur les formulaires de dons.
- Pour supprimer un fonds, ouvrez le formulaire de modification, cliquez sur **Supprimer**, puis confirmez.
- Pour partager un lien qui ouvre votre page de dons avec ce fonds déjà sélectionné, cliquez sur **Lien de don** sur sa ligne (voir [Liens avec un fonds et un montant prédéfinis](online-giving-setup.md#links-with-a-preset-fund-and-amount)).
- Pour partager un lien vers la page de dons elle-même, sans fonds choisi, cliquez sur **Giving Page Link** en haut de la page. Les deux boîtes de dialogue affichent un code QR et une option **Start as a recurring gift**.

## Descriptions des fonds dans le formulaire de dons {#fund-descriptions-on-the-giving-form}

Lorsqu'un donateur choisit un fonds dans le formulaire de dons public ou des membres, la **Description** du fonds apparaît en plus petit texte sous celui-ci. Elle s'affiche aussi lorsqu'un donateur ouvre le lien de don d'un fonds. Utilisez-la pour expliquer à quoi sert le fonds, par exemple « Finance les bourses du camp d'été pour les jeunes. » La description est en texte brut : les liens et la mise en forme s'affichent tels que saisis. Si vous la laissez vide, rien de supplémentaire n'apparaît.

:::warning
La suppression d'un fonds ne retire pas les dons qui lui avaient été précédemment attribués. Ces enregistrements de dons restent dans le système, mais le fonds ne sera plus disponible pour de nouveaux dons.
:::

:::info
Les fonds masqués aux donateurs affichent un badge **Masqué** à côté de leur nom dans cette liste. Les fonds masqués restent utilisables pour les dons saisis manuellement dans B1 Admin -- ils n'apparaissent simplement pas comme option sur les formulaires de dons publics ou des membres. Un fonds masqué accepte tout de même les dons en ligne par son propre **Lien de don**, ce qui vous permet de mener un appel discret en partageant le lien ou le code QR avec un groupe plus restreint, sans afficher le fonds pour tout le monde.
:::

## Consulter le détail d'un fonds {#viewing-fund-details}

Cliquez sur le **nom d'un fonds** pour ouvrir sa page de détail (le nom n'est un lien que pour les personnes disposant de **View Donations**). Cette page affiche :

- **Résumé** -- une ligne sous le titre de la page indiquant le nombre de dons, le nombre de donateurs et le montant total pour la période affichée. Si des dons ont été faits dans plusieurs devises, le total est converti dans la devise de votre église et porte la mention « Converti aux taux de change actuels »
- **Boutons d'année** -- les dix dernières années ; la page s'ouvre sur l'année en cours, et cliquer sur une année affiche la période du 1er janvier au 31 décembre de cette année civile
- **Filtre par plage de dates** -- définissez une **Date de début** et une **Date de fin**, puis cliquez sur **Filtrer** pour restreindre les résultats à une période donnée
- **Historique des dons** -- une liste des dons versés à ce fonds avec la **Date**, un lien **View batch** (voir le lot), le **Donor** (lié à sa fiche personne lorsque vous pouvez voir les personnes, ou **Anonymous**) et le **Amount** dans la devise dans laquelle il a été donné. Cliquez sur **Exporter** au-dessus de la liste pour la télécharger au format CSV.

Cette vue est utile lorsque vous devez faire un rapport sur une initiative de dons précise ou vérifier la progression vers un objectif de collecte de fonds.

## Tri et exportation {#sorting-and-exporting}

- Utilisez les en-têtes de colonnes pour trier les fonds par nom.
- Cliquez sur **Exporter** en haut de la page pour télécharger votre liste de fonds sous forme de tableur (CSV).

:::tip
Configurez vos fonds avant de commencer à [enregistrer des dons](recording-donations.md). Avoir tous les fonds en place dès le départ garantit que les dons sont correctement classés.
:::

## Étapes suivantes {#next-steps}

Une fois vos fonds configurés, vous pouvez les attribuer aux dons lors de [l'enregistrement des dons](recording-donations.md) dans un lot. Assurez-vous de marquer les fonds appropriés comme déductibles d'impôt avant de générer les [relevés de dons](giving-statements.md).
