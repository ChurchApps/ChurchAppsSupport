---
title: "Importer les dons manquants"
description: "Récupérez les dons Stripe ou Kingdom Funding qui n'ont jamais atteint B1 Admin dans vos registres grâce à un import avec aperçu préalable, qui marque chaque don comme nouveau, déjà importé ou ignoré."
---

# Importer les dons manquants

<div class="article-intro">

Si vous acceptez les dons en ligne via Stripe ou Kingdom Funding, l'outil Importer les dons manquants vous permet de récupérer les dons que votre passerelle de paiement a reçus mais que B1 Admin n'a jamais enregistrés, afin que toutes vos données de dons soient regroupées au même endroit. Il est particulièrement utile pour repérer les transactions qui n'ont pas été synchronisées automatiquement.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Effectuez la [configuration des dons en ligne](online-giving-setup.md) pour connecter Stripe ou Kingdom Funding à B1 Admin. L'élément de menu **Importer les dons manquants** et le lien de la page Lots n'apparaissent que lorsque la passerelle de dons de votre église est Stripe ou Kingdom Funding, et uniquement pour les personnes pouvant modifier les dons
- Vérifiez que vous disposez de dons dans votre tableau de bord Stripe ou Kingdom Funding pour la période que vous souhaitez importer

</div>

## Fonctionnement

Le processus d'import suit un flux en deux étapes : vous prévisualisez d'abord ce qui serait importé, puis vous confirmez l'import. Cette approche à blanc vous permet de tout vérifier avant que la moindre donnée ne soit créée.

## Importer les transactions

1. Dans **B1 Admin**, allez dans **Dons > Importer les dons manquants**. (Vous pouvez aussi cliquer sur **Importer les dons manquants** en haut de la page **Lots**.)
2. La page **Importer les dons manquants** s'ouvre.
3. Sous **Sélectionner la période**, définissez la **Date de début** et la **Date de fin** des transactions à importer. La période commence le 1er janvier de cette année et va jusqu'à aujourd'hui.
4. Cliquez sur **Aperçu** pour lancer une vérification à blanc. **Importer les manquants** reste désactivé tant qu'un aperçu ne trouve pas de nouvelles transactions, et modifier l'une des dates efface l'aperçu afin que vous prévisualisiez d'abord la nouvelle période.

:::info Jusqu'où Stripe remonte
Pour Stripe, la liste remonte au 1er février 2026 pour les dons ponctuels. Les dons récurrents ne peuvent être importés que pour environ les 30 derniers jours, car c'est la durée pendant laquelle Stripe conserve les données dont B1 a besoin pour eux. Un paiement récurrent plus ancien apparaît comme **Ignoré** même si B1 ne l'a jamais enregistré ; vérifiez alors la fiche du donateur et [ajoutez le don manuellement](recording-donations.md) s'il manque.
:::

## Examiner l'aperçu

L'aperçu liste chaque transaction avec son **ID d'événement** (l'événement Stripe, ou l'identifiant de transaction Kingdom Funding), son **Type**, son **Montant**, sa **Date** et un **Statut** :

- **Nouveau** -- cette transaction n'a pas encore été importée et sera incluse si vous poursuivez.
- **Déjà importé** -- cette transaction existe déjà dans B1 Admin et sera ignorée. B1 fait la correspondance de trois façons : l'événement ou la transaction a déjà été traité, l'identifiant de transaction figure sur un don (c'est ainsi que sont reconnus les dons bancaires réglés plusieurs jours plus tard ; la colonne **Notes** indique « Don existant associé par identifiant de transaction »), ou un don de même montant, même date et même donateur existe déjà (« Don existant associé par montant/date/personne »).
- **Ignoré** -- cette transaction ne sera pas importée. La colonne **Remarques** indique la raison :
  - « Événement d'abonnement - géré par invoice.paid » (Stripe uniquement) : le paiement fait partie d'un don récurrent. Stripe les signale deux fois, une fois comme paiement et une fois comme facture payée, et B1 enregistre la facture.
  - « Remboursé dans Stripe - non importé » ou « Contesté dans Stripe - non importé » : tout ou partie de la somme a été restituée, ou la banque du donateur conteste le paiement. Si une partie du don doit être comptée, [ajoutez-la manuellement](recording-donations.md).
  - « Paiement d'inscription à un événement » : le paiement concernait un événement, et non un don.

Les paiements échoués ne sont pas listés du tout.

Un résumé en haut indique le **Total** des événements, ainsi que le nombre de **Nouveaux**, **Déjà importés** et **Ignorés**. Si un événement n'a pas pu être lu, un compteur **Erreurs** apparaît et la ligne de l'événement affiche le message dans la colonne **Notes**.

:::info
L'étape d'aperçu ne crée aucun enregistrement. C'est une vérification en lecture seule qui vous permet de contrôler ce qui va se passer avant de valider.
:::

## Finaliser l'import

1. Examinez les résultats de l'aperçu et les totaux du résumé.
2. Cliquez sur **Importer les manquants** pour importer toutes les transactions marquées **Nouveau**.
3. Une fois l'import terminé, la liste devient **Résultats de l'import** : chaque transaction ajoutée affiche **Importé**, et le résumé ajoute un compteur **Importés**. Une transaction qui n'a pas pu être enregistrée affiche **Erreur** avec la raison dans **Notes** ; les autres sont tout de même importées.

Les dons importés sont enregistrés au nom de la personne liée au client Stripe ou au moyen de paiement enregistré Kingdom Funding (ou en anonyme lorsqu'il n'y en a pas, afin que vous puissiez attribuer le donateur ensuite), dans le lot en cours, et sans nom dans **Saisi par**. Un don Kingdom Funding est affecté aux fonds du don récurrent du donateur lorsqu'il en a un, et au Fonds général sinon.

## Conseils pour l'import des dons manquants

- Lancez l'import régulièrement (chaque semaine ou chaque mois) pour garder vos registres à jour.
- Si une transaction affiche **Déjà importé**, cela signifie que B1 Admin dispose déjà d'un enregistrement correspondant -- aucune action n'est nécessaire.
- Utilisez le filtre de période pour vous concentrer sur une période précise si vous recherchez des transactions particulières.

:::tip
Après l'import, consultez la page [Lots](batches.md) pour vérifier que les dons importés apparaissent correctement et que les totaux correspondent à ce que vous voyez dans votre tableau de bord Stripe ou Kingdom Funding.
:::

## Étapes suivantes

- Consultez les [rapports de dons](donation-reports.md) pour examiner les transactions importées avec le reste de vos données de dons
- Vérifiez que les dons importés sont affectés aux bons [fonds](funds.md) pour des [relevés de dons](giving-statements.md) exacts
