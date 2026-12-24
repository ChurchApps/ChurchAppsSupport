---
title: "Inscriptions payantes"
description: "Configurez des inscriptions payantes à des événements dans B1 Admin : types de participants tarifés, acomptes, options supplémentaires, codes de réduction, paiement différé, listes d'attente, et enregistrement des paiements et remboursements."
---

# Inscriptions payantes

<div class="article-intro">

L'inscription à un événement peut aller bien au-delà du simple comptage des participants. Vous pouvez définir des types de participants tarifés (comme Adulte et Enfant) avec des acomptes et des tranches d'âge facultatifs, proposer des options supplémentaires facultatives avec leurs propres prix et quantités, créer des codes de réduction et encaisser le paiement lors de l'inscription via le fournisseur de dons existant de votre église. Les membres peuvent payer plus tard en espèces ou par chèque lorsque vous l'autorisez, et le personnel peut enregistrer ces paiements et émettre des remboursements depuis la liste des participants. Lorsqu'un événement est complet, une liste d'attente facultative conserve les personnes intéressées dans l'ordre et les promeut automatiquement à mesure que des places se libèrent.

</div>

## Vidéo de formation

<YouTube id="PYgUqmrCE78" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Activez d'abord l'inscription sur l'événement : voir [Créer des calendriers](./creating-calendars.md#enabling-event-registration)
- Vous avez besoin de l'autorisation **Edit Content** pour ouvrir les pages des inscriptions, **View Registrations** pour consulter la liste des participants, et **Edit Registrations** pour enregistrer les types de participants, les sélections et les codes de réduction, ajouter des participants, enregistrer des paiements et des remboursements, envoyer des rappels de solde, et promouvoir, annuler, restaurer ou supprimer des inscriptions. Ces trois autorisations figurent dans la section **Content** de [Rôles et autorisations](../settings/roles-permissions.md).
- Pour encaisser les paiements en ligne, votre église doit avoir [configuré les dons en ligne](../donations/online-giving-setup.md) (Stripe, PayPal ou Kingdom Funding). Les événements gratuits ne nécessitent aucune configuration des dons. Sans dons en ligne, les inscriptions payantes fonctionnent toujours, mais les personnes paient directement l'église : voir [Églises sans dons en ligne](#churches-without-online-giving).

</div>

## Ouvrir les paramètres d'inscription

1. Dans B1 Admin, ouvrez le [menu Accès rapide](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), choisissez **Calendars > Registrations**, puis cliquez sur votre événement (ou cliquez sur l'événement dans son calendrier et choisissez **Manage Registrations**).
2. Cliquez sur **Edit settings**. La carte **Registration Settings** affiche les éléments de base (**Enable Registration**, **Capacity**, **Enable Waitlist**, **Members can cancel their own registration**, **Allow pay later (cash or check)**, **Registration Opens/Closes**, **Tags**, **Registration Questions** et **Confirmation Message**) accompagnés d'un bouton **Save Settings**.
3. Sous ces éléments de base figurent trois accordéons : **Attendee Types**, **Selections** et **Discount Codes**. Chacun dispose de son propre bouton **Save**, distinct de **Save Settings** ; B1 vous avertit si vous tentez de quitter avec des modifications non enregistrées. Cliquez sur **Back to Registrations** pour revenir à la liste des participants.

## Copier la configuration d'un autre événement {#copying-setup-from-another-event}

Si vous organisez à nouveau le même type d'événement (une retraite annuelle ou une VBS chaque été), copiez sa configuration au lieu de ressaisir chaque tarif.

1. Ouvrez la page d'inscription du nouvel événement et cliquez sur **Edit settings**.
2. Cliquez sur **Copy setup from another event** en haut de la carte **Registration Settings**. Le bouton est grisé tant que vous avez des modifications non enregistrées ; enregistrez-les ou annulez-les d'abord.
3. Choisissez l'événement dans **Copy from**. La liste affiche tous les autres événements dont l'inscription est activée, du plus récent au plus ancien, chacun avec sa date. S'il n'y en a aucun, la boîte de dialogue indique « No other events have registration turned on. »
4. Cliquez sur **Copy Setup**. Un message confirme « Setup copied from » l'événement choisi, et les trois accordéons se rechargent avec les lignes copiées.

La copie reprend les paramètres **Capacity**, **Enable Waitlist**, **Tags** et **Registration Questions**, ainsi que chaque type de participant (avec son prix, son acompte, sa capacité et sa tranche d'âge), chaque sélection et chaque code de réduction. Les inscriptions ne sont jamais copiées. Si cet événement possède déjà un type de participant ou une sélection portant le même nom, ou un code de réduction identique, l'élément existant est conservé tel quel. Les dates d'ouverture et de fermeture des inscriptions, les options de paiement différé et d'annulation par la personne, ainsi que le message de confirmation ne sont pas copiés : vérifiez-les avant d'ouvrir les inscriptions.

## Options de paiement et d'annulation {#payment-and-cancellation-options}

Ces paramètres de la carte **Registration Settings** déterminent la manière dont les membres paient, s'ils peuvent annuler en ligne et le contenu de leur e-mail de confirmation. Cliquez sur **Save Settings** après les avoir modifiés.

- **Members can cancel their own registration** -- Activé par défaut. Si vous le désactivez, le lien **Cancel Registration** n'apparaît plus sur la page [My Registrations](../../b1-church/events/my-registrations.md) du membre, qui doit alors contacter l'église. Le personnel peut toujours annuler n'importe quelle inscription depuis la liste des participants.
- **Allow pay later (cash or check)** -- Désactivé par défaut. Lorsqu'il est activé, l'étape de paiement d'un événement payant propose un bouton **Register and Pay Later** sous le formulaire de carte, accompagné de la mention « Or register now and pay by cash or check at the event. ». L'inscription est enregistrée comme **pending** avec le montant total dû. Les églises sans dons en ligne autorisent toujours le paiement différé (voir [Églises sans dons en ligne](#churches-without-online-giving)).
- **Confirmation Message** -- Texte brut facultatif (jusqu'à 2 000 caractères) ajouté à l'e-mail de confirmation d'inscription, par exemple des indications d'accès, ce qu'il faut apporter ou un lien de réunion. Les sauts de ligne sont conservés. Les personnes qui rejoignent la liste d'attente ne reçoivent pas ce message, car elles n'ont pas encore de place. Videz la zone de texte pour ne plus l'envoyer.

## Types de participants {#attendee-types}

Les types de participants vous permettent de facturer des prix différents selon les catégories de participants, et de plafonner chacune séparément.

1. Développez l'accordéon **Attendee Types** et cliquez sur **Add Type**.
2. Saisissez un **Name** (par ex. « Adult », « Child », « Student »).
3. Définissez un **Price**. Utilisez 0 pour un type gratuit.
4. Vous pouvez éventuellement définir un **Deposit** pour faire payer moins que le prix total lors de l'inscription (voir [Acomptes](#deposits)).
5. Vous pouvez éventuellement définir une **Capacity** propre à ce type (par ex. seulement 20 places Enfant). Laissez vide pour ne pas limiter ce type.
6. Vous pouvez éventuellement définir un **Min age** et un **Max age**. Les âges sont exprimés en années et sont inclusifs : un type Enfant de 0 à 12 ans inclut les enfants de 12 ans. Lorsqu'un membre sélectionne une personne de son foyer dont la date de naissance correspond à la tranche d'âge d'un type, la page d'inscription choisit ce type pour elle. Le membre peut toujours choisir un autre type.
7. Vous pouvez éventuellement définir **Sort** pour contrôler l'ordre d'affichage des types.
8. Cliquez sur **Save**.

Pour supprimer un type enregistré, cliquez sur son icône de suppression et confirmez « Remove this item? This cannot be undone. » ; il est retiré immédiatement. Les sélections et les codes de réduction se suppriment de la même façon. L'enregistrement des types de participants, des sélections et des codes de réduction exige l'autorisation **Edit Registrations**.

Pendant l'inscription, chaque participant choisit un type ; les types épuisés sont affichés comme **Sold out** et ne peuvent pas être sélectionnés. La liste des participants affiche le type de chacun et les compteurs cumulés par type.

### Acomptes {#deposits}

Un acompte permet de réserver une place en ne payant qu'une partie du prix, le solde étant réglé plus tard. Saisissez-le dans la zone **Deposit** du type. Il doit être supérieur à 0 et ne pas dépasser le prix ; B1 affiche « More than 0, up to the price » et refuse d'enregistrer un type dont l'acompte est invalide.

Lorsqu'une personne paie en ligne à l'inscription, chaque participant de ce type est débité du montant de l'acompte au lieu du prix total. Les sélections sont toujours facturées intégralement, et le montant débité n'est jamais supérieur au total après application d'un code de réduction. L'étape de paiement affiche **Due today** et **Balance due later** sous le total de la commande, afin que l'inscrit sache ce qu'il doit. Le reste reste inscrit comme solde dû, que le membre peut régler depuis [My Registrations](../../b1-church/events/my-registrations.md) avec **Complete payment**, ou que vous pouvez enregistrer lorsqu'il paie sur place (voir [Enregistrer les paiements et remboursements](#recording-payments-and-refunds)).

Un acompte égal au prix charge le prix total. Si l'inscrit choisit **Register and Pay Later**, rien n'est débité à l'inscription et le montant total est dû.

## Sélections

Les sélections sont des options supplémentaires payantes et facultatives : t-shirts, formules de repas, améliorations d'activités.

1. Développez l'accordéon **Selections** et cliquez sur **Add Selection**.
2. Saisissez un **Name**, une **Description** facultative et un **Price** (0 s'affiche comme « Free »).
3. Vous pouvez éventuellement définir une **Capacity** (total disponible pour l'ensemble des inscriptions) et une **Max Qty** (le nombre maximal que peut commander une même inscription).
4. Cliquez sur **Save**.

Les inscrits choisissent les quantités pendant l'inscription, et les totaux sont décomptés de la capacité afin que vous ne vendiez jamais plus que prévu.

## Codes de réduction

1. Développez l'accordéon **Discount Codes** et cliquez sur **Add Discount Code**.
2. Saisissez le **Code** que les inscrits devront taper.
3. Choisissez le **Type** -- **Percent** (pourcentage) ou **Amount** (montant fixe) -- puis sa **Value**.
4. Vous pouvez éventuellement limiter le code par une **Start Date** / **End Date**, un nombre minimal de participants (**Min Members**, c'est-à-dire le nombre minimum de participants sur l'inscription) et un **Max Uses**.
5. Cliquez sur **Save**.

Chaque code affiche un compteur **Uses** pour que vous puissiez voir combien de fois il a été utilisé. Les inscrits reçoivent une réponse immédiate lorsqu'ils appliquent un code, y compris des messages clairs indiquant qu'un code est expiré, pas encore commencé ou qu'il exige davantage de participants.

## Liste d'attente {#waitlist}

Activez **Enable Waitlist** dans la carte Registration Settings. Lorsque l'événement n'a pas de place pour tout le monde sur une nouvelle inscription :

- Les nouveaux inscrits se voient proposer une place sur la liste d'attente au lieu d'être refusés. Ils suivent la même procédure d'inscription (le paiement est ignoré tant qu'ils sont sur liste d'attente).
- Lorsqu'une personne annule, l'inscription en liste d'attente la plus ancienne qui tient dans les places libérées est **promue automatiquement** et reçoit un e-mail l'informant qu'une place s'est libérée. Si elle a un solde dû, l'e-mail la redirige vers [My Registrations](../../b1-church/events/my-registrations.md) sur le site B1 de votre église, où elle peut effectuer le paiement.
- Vous pouvez promouvoir manuellement une personne à tout moment grâce à l'action **Promote** sur une ligne en liste d'attente, utile par exemple après avoir augmenté la capacité de l'événement.

:::info
Les inscriptions promues restent *pending* tant que le solde n'est pas réglé ; le paiement (ou l'absence de solde à régler) les confirme.
:::

## La liste des participants {#the-registration-roster}

Cette section traite de l'aspect financier de la liste des participants. Pour la page de liste, les colonnes de la liste, les filtres, **Add Attendee**, **Export CSV**, ainsi que les actions d'annulation, de restauration, de promotion et de suppression, consultez [Gérer les inscriptions](./managing-registrations.md).

Ouvrez un événement depuis la page Registrations pour voir toutes les inscriptions. Le titre de la carte indique combien d'inscriptions occupent une place (par exemple, *Registrations (18)*). Seules les inscriptions **pending** et **confirmed** sont comptées ; lorsque des personnes sont en liste d'attente, le titre ajoute leur nombre (par exemple, *· 3 waitlisted*), et ce même nombre apparaît sous la barre de capacité. Le grand chiffre au-dessus de la barre de capacité compte les **personnes** -- toutes les personnes figurant sur chaque inscription *pending* ou *confirmed* -- de sorte qu'une famille de quatre personnes compte pour quatre. La capacité limite les personnes ; c'est donc ce chiffre qu'il faut comparer à celle-ci. Le tableau affiche **Name**, **Members**, **Type** (le type de chaque participant), **Paid / Total** (avec un avertissement de solde lorsqu'un montant reste dû), **Status** et **Date**, ainsi que des puces de compteur par type au-dessus du tableau.

- Cliquez sur l'icône de détails d'une ligne pour ouvrir la boîte de dialogue **Registration Details** : membres avec leurs types, sélections avec quantités et prix, montant payé et solde, un tableau **Payments** répertoriant chaque paiement et remboursement (**Amount**, **Method**, **Kind**, **Date**), ainsi que les réponses de l'inscrit lorsque l'événement comporte des questions. Les remboursements apparaissent en montants négatifs, et « No payments recorded. » s'affiche tant qu'aucun paiement n'a été enregistré.
- **Export CSV** télécharge la liste avec des colonnes pour les membres, les types de participants, les sélections, le total payé/total/solde, le statut et une colonne par question d'inscription. Si des filtres sont activés, seules les inscriptions que vous voyez sont exportées.
- **Add Attendee** enregistre une inscription hors ligne ou par téléphone pour n'importe quelle personne de votre église. Choisissez la personne et, pour un événement payant, son type de participant. Sa carte n'est pas débitée : une inscription payante est enregistrée comme **pending** avec le montant total dû. Si votre église accepte les dons en ligne, la personne peut le régler depuis [My Registrations](../../b1-church/events/my-registrations.md) ; sinon, encaissez-le sur place et [enregistrez le paiement](#recording-payments-and-refunds). Vous avez besoin de l'autorisation **Edit Registrations** pour ajouter des participants. Une personne déjà inscrite à un autre enregistrement actif de l'événement ne peut pas être ajoutée une seconde fois.
- **Send Balance Reminder** apparaît lorsqu'une personne doit de l'argent (voir [Envoyer des rappels de solde](#sending-balance-reminders)).

### Filtrer la liste

Les puces de filtre au-dessus du tableau réduisent la liste. Cliquez sur une puce pour l'activer, puis cliquez à nouveau pour la désactiver ; vous pouvez les combiner.

- **Confirmed**, **Pending**, **Waitlisted** et **Cancelled** -- Affichent un seul statut. Une puce n'apparaît que lorsqu'au moins une inscription possède ce statut.
- Une puce par type de participant -- Affichée lorsque l'événement comporte plus d'un type. Affiche les inscriptions comptant au moins un participant de ce type.
- **Balance due** -- Affiche les inscriptions qui doivent encore de l'argent.
- **Unanswered questions only** -- Affichée lorsque l'événement comporte des Registration Questions. Affiche les inscriptions sans aucune réponse.

Si aucun élément ne correspond, la liste indique « No registrations match these filters. »

### Modifier une inscription {#editing-a-registration}

1. Cliquez sur l'icône de détails de la ligne pour ouvrir **Registration Details**, puis cliquez sur **Edit**. (Les inscriptions annulées ne peuvent pas être modifiées.)
2. Modifiez le **First Name**, le **Last Name** ou le **Type** de chaque personne (chaque type affiche son prix ; **No type** est également proposé). Cliquez sur l'icône de suppression pour retirer quelqu'un, ou cliquez sur **Add Person** et recherchez une personne de votre église à ajouter. Les personnes déjà inscrites sont exclues de la recherche. Chaque personne doit avoir un prénom et un nom.
3. Si l'événement comporte des sélections, modifiez la **Qty** de chacune, dans la limite de la **Max Qty** de la sélection.
4. Cliquez sur **Save**.

Le total est recalculé à l'enregistrement, mais rien n'est débité ni remboursé. Si le nouveau total laisse un solde, le membre peut le régler depuis My Registrations, ou vous pouvez enregistrer un paiement. Si le total baisse en dessous du montant déjà payé, enregistrez un remboursement de la différence. Les capacités des types et des sélections continuent de s'appliquer : B1 vous signale si un type ou une sélection choisi est complet.

### Annuler, restaurer et supprimer

Les icônes situées à la fin de chaque ligne (survolez-les pour voir leur nom) comprennent :

- **Cancel Registration** -- Marque l'inscription comme annulée après confirmation. L'inscrit reçoit un e-mail l'informant de l'annulation, sa place est libérée et, si l'événement dispose d'une liste d'attente, la personne suivante est promue automatiquement. Les paiements restent enregistrés.
- **Restore** -- Affiché à la place d'Annuler pour une inscription annulée. Elle redevient **Pending** si elle doit encore de l'argent, ou **Confirmed** dans le cas contraire. La restauration est refusée, avec un message, si l'événement est désormais complet, si l'un de ses types de participants est complet, si son code de réduction n'a plus d'utilisations disponibles, ou si la personne s'est entre-temps réinscrite sur une autre inscription.
- **Delete** -- Supprime définitivement l'inscription après confirmation. Une inscription ayant fait l'objet d'un paiement ne peut pas être supprimée : B1 affiche « This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records. »

## Enregistrer les paiements et remboursements {#recording-payments-and-refunds}

Lorsqu'une personne paie en espèces ou par chèque, ou lorsque vous devez rembourser un montant, enregistrez-le dans la boîte de dialogue **Registration Details** afin que la liste et le solde du membre restent exacts. Vous avez besoin de l'autorisation **Edit Registrations** pour voir ces boutons.

### Enregistrer un paiement en espèces ou par chèque

1. Sur la liste, cliquez sur l'icône de détails de la ligne pour ouvrir **Registration Details**.
2. Cliquez sur **Record Payment**. Ce bouton n'apparaît que lorsque l'inscription présente un solde dû et n'est ni annulée ni en liste d'attente.
3. Saisissez le **Amount**. Il est pré-rempli avec le solde complet et ne peut pas dépasser le solde dû.
4. Choisissez la **Method** : **Cash**, **Check** ou **Other**. Pour un chèque, vous pouvez saisir le **Check Number**.
5. Cliquez sur **Record Payment**.

Le paiement apparaît dans le tableau **Payments** et le solde diminue. Une inscription **pending** passe à **confirmed** une fois intégralement payée.

### Rembourser un paiement en ligne

Chaque paiement par carte en ligne figurant dans le tableau **Payments** possède un bouton **Refund**.

1. Cliquez sur **Refund** sur le paiement.
2. Dans la boîte de dialogue **Refund Payment**, saisissez le **Amount**. Vous pouvez rembourser tout ou partie du paiement, dans la limite du montant qui n'a pas déjà été remboursé.
3. Cliquez sur **Refund**.

Le remboursement est renvoyé sur la carte ou le compte bancaire d'origine via votre passerelle de paiement, et il est irréversible. Si la passerelle le refuse, rien n'est enregistré et B1 affiche l'erreur.

### Enregistrer un remboursement en espèces ou par chèque

Utilisez **Record Refund** lorsque vous rendez de l'argent en dehors de votre passerelle de paiement (par exemple des espèces remises à l'entrée ou un chèque de l'église).

1. Dans **Registration Details**, cliquez sur **Record Refund**. Ce bouton apparaît dès que l'inscription comporte un montant payé.
2. Saisissez le **Amount** (le champ est vide au départ ; la boîte de dialogue indique **Up to** le montant payé), choisissez la **Method** et ajoutez un **Check Number** pour un chèque.
3. Cliquez sur **Record Refund**.

:::info
Un remboursement diminue le montant payé ; ainsi, sauf si vous réduisez aussi le total de l'inscription, le solde dû augmente du montant remboursé. Les remboursements ne modifient jamais le statut d'une inscription : annulez l'inscription séparément si la personne ne vient pas.
:::

## Envoyer des rappels de solde {#sending-balance-reminders}

Lorsque des inscrits doivent encore de l'argent, un bouton **Send Balance Reminder** apparaît au-dessus de la liste.

1. Cliquez sur **Send Balance Reminder**.
2. Confirmez l'invite, qui indique le nombre d'inscrits qui recevront un e-mail.

Chaque inscrit *pending* ou *confirmed* qui doit de l'argent reçoit un e-mail indiquant l'événement, son total, ce qu'il a déjà payé et le solde dû, avec un lien pour régler depuis [My Registrations](../../b1-church/events/my-registrations.md). Les inscriptions en liste d'attente et annulées sont ignorées, et les personnes sans adresse e-mail ne peuvent pas être jointes. Un message indique le nombre de rappels envoyés. B1 ne conserve pas la trace des rappels précédents : chaque clic envoie donc un e-mail à toutes les personnes qui doivent encore de l'argent.

## Fonctionnement du paiement

Les paiements passent par la même passerelle de dons que celle que votre église utilise déjà pour les dons : les coordonnées de carte sont transmises directement au fournisseur et ne transitent jamais par les serveurs de B1. Les prix sont toujours calculés côté serveur à partir de vos types, sélections et codes de réduction configurés ; un inscrit ne peut donc pas modifier le total. Les membres connectés peuvent payer avec une carte enregistrée. Les invités saisissent une carte au moment du paiement et doivent cocher la case **I'm not a robot** avant de payer.

### Églises sans dons en ligne {#churches-without-online-giving}

Si votre église n'a pas de fournisseur de dons configuré, les événements payants peuvent tout de même accepter des inscriptions. L'étape de paiement indique aux inscrits que le paiement en ligne n'est pas disponible et qu'ils peuvent payer directement l'église ; un bouton **Register and Pay Later** enregistre l'inscription. Celle-ci est enregistrée comme **pending** avec le montant total dû, et apparaît sur la liste avec un avertissement de solde. Lorsqu'ils paient, utilisez **Record Payment** dans la boîte de dialogue Registration Details (voir [Enregistrer les paiements et remboursements](#recording-payments-and-refunds)) ; une fois le solde intégralement réglé, l'inscription est confirmée.

## Articles connexes

- [Créer des calendriers](./creating-calendars.md#enabling-event-registration) -- activer l'inscription et les paramètres de base
- [Gérer les inscriptions](./managing-registrations.md) -- la liste des inscriptions, les colonnes de la liste, les filtres, les exports et les actions sur les lignes
- [Configuration des dons en ligne](../donations/online-giving-setup.md) -- configurer la passerelle de paiement utilisée lors du règlement
- [S'inscrire à des événements](../../b1-church/events/registering.md) -- ce que voient les membres lorsqu'ils s'inscrivent
- [My Registrations](../../b1-church/events/my-registrations.md) -- comment les membres règlent leurs soldes, répondent aux questions, modifient ou annulent leurs inscriptions
