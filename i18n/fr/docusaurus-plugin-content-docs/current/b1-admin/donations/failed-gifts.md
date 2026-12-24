---
title: "Dons échoués"
description: "Repérez dans B1 Admin les dons récurrents et les dons ponctuels par virement bancaire que la passerelle de paiement n'a pas pu encaisser, relancez-les, suivez les e-mails de rappel envoyés aux donateurs et effacez les événements de passerelle en échec."
---

# Dons échoués

<div class="article-intro">

Lorsqu'un don programmé d'un donateur ne peut pas être prélevé, ou qu'un don ponctuel par virement bancaire est retourné -- carte expirée, paiement refusé, compte vide -- B1 l'enregistre comme don échoué au lieu de le laisser tomber discrètement. La page **Dons échoués** les regroupe pour que vous puissiez relancer le prélèvement ou faire un suivi auprès du donateur, et B1 envoie un e-mail au donateur en votre nom tant que le don reste impayé.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Vous avez besoin de l'autorisation **Voir les dons** pour ouvrir **Dons échoués**, et de **Modifier les dons** pour utiliser **Réessayer**
- Les prélèvements échoués sont signalés par le webhook de votre passerelle (Stripe ou Kingdom Funding). Si votre église a connecté Stripe avant l'existence de cette fonctionnalité, ouvrez **Paramètres**, cliquez sur modifier dans **Dons**, puis cliquez une fois sur **Enregistrer** pour actualiser le webhook. Pour Kingdom Funding, vérifiez que le webhook dans le panneau de contrôle de Kingdom Funding envoie aussi les transactions échouées en plus des réussies (voir [Configuration des dons en ligne](online-giving-setup.md#failed-recurring-gifts))

</div>

## Comment un don aboutit ici

Chaque fois que Stripe ou Kingdom Funding tente d'encaisser un don récurrent et que le paiement échoue, la passerelle le signale à B1, qui enregistre un don avec le statut **Échoué** pour cette tentative. Les dons échoués sont exclus des totaux de lots, du tableau de bord Résumé, des totaux par fonds, de la progression des campagnes et des relevés de dons, afin que vos rapports ne comptent que l'argent effectivement reçu. Seuls Stripe et Kingdom Funding signalent à B1 les prélèvements récurrents échoués. Un don ponctuel par virement bancaire figure aussi ici si la banque le rejette après le paiement ; les dons ponctuels refusés au moment du paiement ne deviennent jamais un enregistrement. Sur Kingdom Funding, un prélèvement échoué n'est enregistré que lorsque B1 peut identifier le moyen de paiement enregistré du donateur concerné, car sans donateur il n'y a personne à qui écrire et rien à relancer.

## La page Dons échoués

Ouvrez le [menu de raccourcis](../introduction.md#getting-around-with-the-jump-menu), développez **Dons**, puis cliquez sur **Dons échoués** (ou accédez à **/donations/failed**). Le sous-titre sous le titre de la page résume la liste : « 3 échoués · 275 $ à risque ». Le montant est converti dans la devise de votre église si les dons ont été faits dans une autre devise.

Chaque ligne affiche :

- **Personne** -- le donateur, lié à sa fiche si vous pouvez voir les personnes, ou **Anonyme**
- **Montant** -- dans la devise dans laquelle le don a été tenté
- **Date** -- la date de la tentative échouée
- **Message de la passerelle** -- la raison donnée par la passerelle, comme le message de refus de l'émetteur de la carte. Les messages longs sont raccourcis ; survolez-les pour lire le texte complet
- **Réessayer** -- un bouton pour les personnes disposant de **Modifier les dons**, affiché lorsque votre passerelle permet de relancer (Stripe ou Kingdom Funding)

Lorsque rien n'est en attente, la page indique « Aucun don échoué. »

## Relancer un prélèvement

Une fois que le donateur a réglé le problème -- il a mis à jour sa carte sur B1.church, ou vous avez ajouté un nouveau moyen de paiement pour lui (voir [Gérer les moyens de paiement d'un donateur](person-giving.md#managing-a-donors-payment-methods)) -- cliquez sur **Réessayer** sur la ligne. Sur Stripe, B1 demande à Stripe de réencaisser la facture ouverte. Sur Kingdom Funding, B1 prélève une fois la carte ou le compte bancaire enregistré du donateur pour le montant du don.

- Si le prélèvement réussit, le statut du don passe à **Terminé**, il quitte cette liste et compte dans les totaux et les relevés comme tout autre don.
- Si le prélèvement est de nouveau refusé, la ligne reste et un message apparaît en haut de la page : « La nouvelle tentative a été refusée. Demandez au donateur de mettre à jour son moyen de paiement. » (ou le message d'erreur propre à la passerelle).

Seuls les dons dont le statut est toujours **Échoué** peuvent être relancés, et uniquement via une passerelle qui le permet. Vous ne pouvez pas modifier le montant ni le moyen de paiement depuis cette page ; le don récurrent du donateur lui-même se modifie depuis sa fiche de personne, sous **Récurrent**.

## Ce que reçoit le donateur {#what-the-donor-receives}

B1 envoie automatiquement un e-mail au donateur, à l'adresse figurant sur sa fiche de personne, de sorte que vous n'avez généralement pas à relancer vous-même le premier échec :

| Quand | E-mail |
|------|-------|
| Le jour où le prélèvement échoue | « Nous n'avons pas pu traiter votre don récurrent » |
| 3 jours plus tard, si toujours impayé | « Votre don récurrent n'a toujours pas abouti » |
| 7 jours plus tard, si toujours impayé | « Dernier rappel concernant votre don récurrent » |

Chaque e-mail a pour objet « Votre don récurrent nécessite votre attention », indique le montant et la date de la tentative, précise que la banque ou l'émetteur de la carte a refusé le paiement, et contient un lien **Mettre à jour votre moyen de paiement** qui ouvre la page **Dons** du donateur sur votre site B1.church. Chaque rappel n'est envoyé qu'une seule fois par don échoué. Les donateurs sans adresse e-mail enregistrée ne reçoivent rien ; vérifiez donc le **Message de la passerelle** et contactez-les autrement.

Si Stripe abandonne après ses propres tentatives et annule le don récurrent, le donateur reçoit un dernier e-mail, « Votre don récurrent a été annulé », qui explique qu'aucun autre prélèvement ne sera effectué et l'invite à reconfigurer son don. Un don récurrent que vous ou le donateur annulez volontairement n'envoie aucun e-mail.

:::tip
Un [déclencheur de flux de travail](../serving/workflows.md#triggers) **Don récurrent · Créé** peut ajouter un donateur à un tableau de suivi lorsqu'il configure un nouveau calendrier, ce qui permet de vérifier facilement qu'un don annulé après plusieurs échecs a bien été remplacé.
:::

## Événements de passerelle en échec sur la page Lots {#failed-gateway-events-on-the-batches-page}

Indépendamment des dons échoués, B1 tient un journal des événements problématiques signalés par votre passerelle de paiement. Lorsqu'il en existe, un bouton **Événements en échec (2)** apparaît en haut de **Dons > Lots** ; le nombre compte les événements qui ne sont pas encore marqués comme résolus. Cliquez dessus pour afficher ou masquer le panneau **Dons en échec** sous la liste des lots.

Chaque événement affiche son type et sa date, la **Personne** concernée (liée si vous pouvez voir les personnes), le nom de l'**Événement** (lié à l'événement dans le tableau de bord de votre passerelle lorsque le fournisseur le permet) et le **Message** de la passerelle. Une fois l'événement traité, cliquez sur **Marquer comme résolu** ; l'entrée passe du rouge au texte normal et sort du décompte. Cliquez sur **Marquer comme non résolu** pour le rouvrir. Enregistrer ce changement nécessite **Modifier les dons**.

## Dons en attente

Les dons par prélèvement bancaire (ACH) prennent quelques jours pour être réglés. Pendant que Stripe attend, le don apparaît dans son lot avec un badge **En attente** et son montant en orange ; il est déjà compté dans le total du lot. Lorsque le paiement est réglé, il passe à **Terminé** sans aucune action de votre part. Si la banque le rejette, il devient un don échoué et apparaît sur cette page.

## Articles connexes

- [Configuration des dons en ligne](online-giving-setup.md) -- connexion de Stripe ou Kingdom Funding et configuration du webhook
- [Dons sur la fiche d'une personne](person-giving.md) -- modifier le don récurrent ou les moyens de paiement d'un donateur
- [Lots de dons](batches.md) -- où se trouve le panneau **Événements en échec**
- [Enregistrer des dons](recording-donations.md#gift-statuses) -- ce que signifient **En attente**, **Remboursé** et **Échoué** sur un don
