---
title: "Dons récurrents échoués"
description: "Retrouvez dans B1 Admin les dons récurrents que la passerelle de paiement n'a pas pu encaisser, relancez-les, suivez les courriels de rappel reçus par les donateurs et effacez les événements de passerelle échoués."
---

# Dons récurrents échoués

<div class="article-intro">

Lorsqu'un don programmé d'un donateur ne peut pas être prélevé -- carte expirée, paiement refusé, compte vide --, B1 l'enregistre comme un don échoué au lieu de le laisser disparaître en silence. La page **Dons échoués** les regroupe à un seul endroit afin que vous puissiez relancer le prélèvement ou faire un suivi auprès du donateur, et B1 envoie un courriel au donateur en votre nom tant que le don reste impayé.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de la permission **View Donations** pour ouvrir **Dons échoués**, et de **Edit Donations** pour utiliser **Retry** (Relancer)
- Les prélèvements échoués sont signalés par les webhooks de Stripe. Si votre église a connecté Stripe avant l'existence de cette fonctionnalité, ouvrez **Paramètres**, cliquez sur modifier dans **Dons**, puis cliquez une fois sur **Enregistrer** pour actualiser le webhook (voir [Configuration des dons en ligne](online-giving-setup.md#failed-recurring-gifts))

</div>

## Comment un don aboutit ici {#how-a-gift-ends-up-here}

Chaque fois que Stripe tente de percevoir un don récurrent et que le paiement échoue, il le signale à B1, et B1 enregistre un don ayant le statut **Failed** (échoué) pour cette tentative. Les dons échoués sont exclus des totaux de lots, du tableau de bord Résumé, des totaux par fonds, de la progression des campagnes et des relevés de dons ; vos rapports ne comptent donc que l'argent reçu. Seul Stripe signale à B1 les prélèvements récurrents échoués ; les dons ponctuels refusés au moment du paiement ne deviennent jamais un enregistrement.

## La page Dons échoués {#the-failed-gifts-page}

Ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu), développez **Dons** et cliquez sur **Dons échoués** (ou accédez à **/donations/failed**). La page porte le titre **Dons récurrents échoués**, et son sous-titre résume la liste : « 3 échoués · 275 $ à risque ». Le montant est converti dans la devise de votre église si les dons ont été faits dans une autre devise.

Chaque ligne affiche :

- **Person** (Personne) -- le donateur, lié à sa fiche si vous pouvez voir les personnes, ou **Anonymous** (Anonyme)
- **Amount** (Montant) -- dans la devise dans laquelle le don a été tenté
- **Date** -- la date de la tentative échouée
- **Gateway Message** (Message de la passerelle) -- la raison donnée par la passerelle, comme le message de refus de l'émetteur de la carte. Les messages longs sont raccourcis ; survolez-les pour lire le texte complet
- **Retry** (Relancer) -- un bouton pour les personnes disposant de **Edit Donations**, affiché lorsque votre passerelle peut relancer un prélèvement (Stripe)

Lorsqu'il n'y a rien en suspens, la page indique « Aucun don récurrent échoué. »

## Relancer un prélèvement {#retrying-a-charge}

Une fois que le donateur a réglé le problème -- il a mis à jour sa carte dans B1.church, ou vous avez ajouté un nouveau moyen de paiement pour lui (voir [Gérer les moyens de paiement d'un donateur](person-giving.md#managing-a-donors-payment-methods)) --, cliquez sur **Retry** sur la ligne. B1 demande à Stripe de percevoir de nouveau la facture ouverte.

- Si le prélèvement passe, le statut du don devient **Complete** (Complété), il quitte cette liste et il compte dans les totaux et les relevés comme tout autre don.
- Si le prélèvement est de nouveau refusé, la ligne reste et un message apparaît en haut de la page : « La nouvelle tentative a été refusée. Demandez au donateur de mettre à jour son moyen de paiement. » (ou l'erreur propre à la passerelle).

Seuls les dons dont le statut est toujours **Failed** peuvent être relancés, et seulement par une passerelle qui le prend en charge. Vous ne pouvez pas modifier le montant ni le moyen de paiement depuis cette page ; le don récurrent du donateur lui-même se modifie depuis sa fiche personne, sous **Recurring** (Récurrent).

## Ce que reçoit le donateur {#what-the-donor-receives}

B1 envoie automatiquement un courriel au donateur, à l'adresse figurant sur sa fiche personne ; vous n'avez donc généralement pas à relancer vous-même le premier échec :

| Quand | Courriel |
|------|-------|
| Le jour où le prélèvement échoue | « Nous n'avons pas pu traiter votre don récurrent » |
| 3 jours plus tard, si toujours impayé | « Votre don récurrent n'a toujours pas été traité » |
| 7 jours plus tard, si toujours impayé | « Dernier rappel concernant votre don récurrent » |

Chaque courriel a pour objet « Votre don récurrent nécessite votre attention », mentionne le montant et la date de la tentative, indique que la banque ou l'émetteur de la carte a refusé le paiement, et comporte un lien **Mettre à jour votre moyen de paiement** qui ouvre la page **Dons** du donateur sur votre site B1.church. Chaque rappel n'est envoyé qu'une seule fois par don échoué. Les donateurs sans adresse courriel au dossier ne reçoivent rien ; consultez donc le **Gateway Message** et communiquez avec eux autrement.

Si Stripe abandonne après ses propres nouvelles tentatives et annule le don récurrent, le donateur reçoit un dernier courriel, « Votre don récurrent a été annulé », qui explique qu'aucun autre prélèvement ne sera effectué et l'invite à configurer de nouveau son don. Un don récurrent que vous ou le donateur annulez volontairement n'entraîne aucun courriel.

:::tip
Un [déclencheur de flux de travail](../serving/workflows.md#triggers) **Don récurrent · Créé** peut ajouter un donateur à un tableau de suivi lorsqu'il configure un nouvel échéancier, ce qui permet de vérifier facilement qu'un don annulé après des échecs répétés a été remplacé.
:::

## Événements de passerelle échoués sur la page Lots {#failed-gateway-events-on-the-batches-page}

Indépendamment des dons échoués, B1 conserve un journal des événements problématiques signalés par votre passerelle de paiement. S'il y en a, un bouton **Failed events (2)** (Événements échoués) apparaît en haut de **Dons > Lots** ; le nombre compte les événements non encore marqués comme résolus. Cliquez dessus pour afficher ou masquer le panneau **Failed Donations** (Dons échoués) sous la liste des lots.

Chaque événement affiche son type et sa date, la **Person** (personne) concernée (liée lorsque vous pouvez voir les personnes), le nom de l'**Event** (événement), lié à l'événement dans le tableau de bord de votre passerelle lorsque le fournisseur le permet, et le **Message** de la passerelle. Une fois l'événement traité, cliquez sur **Mark as Resolved** (Marquer comme résolu) ; l'entrée passe du rouge au texte normal et sort du compte. Cliquez sur **Mark as Unresolved** (Marquer comme non résolu) pour le rouvrir. L'enregistrement de cette modification exige **Edit Donations**.

## Dons en attente {#pending-gifts}

Les dons par virement bancaire (ACH) prennent quelques jours à se régler. Pendant que Stripe attend, le don apparaît dans son lot avec un badge **Pending** (En attente) et son montant en orange ; il est déjà compté dans le total du lot. Lorsque le paiement se règle, il devient **Complete** sans aucune action de votre part. Si la banque le rejette, il devient un don échoué et apparaît sur cette page.

## Articles connexes {#related-articles}

- [Configuration des dons en ligne](online-giving-setup.md) -- connecter Stripe et actualiser son webhook
- [Dons sur la fiche d'une personne](person-giving.md) -- modifier le don récurrent ou les moyens de paiement d'un donateur
- [Lots de dons](batches.md) -- où se trouve le panneau **Failed events**
- [Enregistrer des dons](recording-donations.md#gift-statuses) -- ce que signifient **Pending**, **Refunded** et **Failed** pour un don
