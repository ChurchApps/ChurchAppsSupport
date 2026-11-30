---
title: "Inscriptions payantes"
description: "Configurez les inscriptions payantes aux événements dans B1 Admin : types de participants tarifés, acomptes, options supplémentaires, codes de réduction, paiement différé, listes d'attente, et enregistrement des paiements et des remboursements."
---

# Inscriptions payantes

<div class="article-intro">

L'inscription à un événement peut aller bien au-delà d'un simple décompte. Vous pouvez définir des types de participants tarifés (par exemple Adulte et Enfant) avec des acomptes et des tranches d'âge facultatifs, proposer des options supplémentaires facultatives avec leurs propres prix et quantités, créer des codes de réduction et encaisser le paiement lors de l'inscription par l'intermédiaire du fournisseur de dons existant de votre église. Les membres peuvent payer plus tard, en argent comptant ou par chèque, lorsque vous l'autorisez, et le personnel peut enregistrer ces paiements et émettre des remboursements depuis la liste des inscrits. Lorsqu'un événement se remplit, une liste d'attente facultative conserve les membres intéressés et les promeut automatiquement à mesure que des places se libèrent.

</div>

## Vidéo de formation {#training-video}

<YouTube id="eGSZv24Dlzk" title="Inscriptions aux événements et événements payants dans B1" next="Lancer votre site web d'église dans B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Avant de commencer</h4>

- Activez d'abord l'inscription sur l'événement -- voir [Création de calendriers](./creating-calendars.md#enabling-event-registration)
- Vous avez besoin de l'autorisation **Modifier le contenu** pour ouvrir les pages Inscriptions, **Voir les inscriptions** pour consulter la liste, et **Modifier les inscriptions** pour enregistrer les types de participants, les options et les codes de réduction, ajouter des participants, enregistrer des paiements et des remboursements, envoyer des rappels de solde, et promouvoir, annuler, rétablir ou supprimer des inscriptions. Les trois se trouvent dans la section **Contenu** de [Rôles et autorisations](../settings/roles-permissions.md).
- Pour encaisser des paiements en ligne, votre église doit avoir [configuré les dons en ligne](../donations/online-giving-setup.md) (Stripe, PayPal ou Kingdom Funding). Les événements gratuits ne nécessitent aucune configuration de dons. Sans dons en ligne, les inscriptions payantes fonctionnent toujours, mais les personnes paient directement l'église -- voir [Églises sans dons en ligne](#churches-without-online-giving).

</div>

## Ouvrir les paramètres d'inscription {#opening-registration-settings}

1. Dans B1 Admin, ouvrez le [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barre de recherche en haut à gauche), choisissez **Calendriers > Inscriptions**, puis cliquez sur votre événement (ou cliquez sur l'événement dans son calendrier et choisissez **Gérer les inscriptions**).
2. Cliquez sur **Modifier les paramètres**. La carte **Paramètres d'inscription** affiche les éléments de base -- **Activer l'inscription**, **Capacité**, **Activer la liste d'attente**, **Annulation par les membres eux-mêmes**, **Autoriser le paiement différé (argent comptant ou chèque)**, **Ouverture / Fermeture des inscriptions**, **Étiquettes**, **Questions d'inscription** et **Message de confirmation** -- avec un bouton **Enregistrer les paramètres**.
3. Sous ces éléments de base, trois accordéons sont disponibles : **Types de participants**, **Options** et **Codes de réduction**. Chacun possède son propre bouton **Enregistrer**, distinct de **Enregistrer les paramètres** ; B1 vous avertit si vous tentez de quitter avec des modifications non enregistrées dans ces sections. Cliquez sur **Retour aux inscriptions** pour revenir à la liste des inscrits.

## Copier la configuration d'un autre événement {#copying-setup-from-another-event}

Si vous organisez à nouveau le même type d'événement (une retraite annuelle, ou la VBS chaque été), copiez sa configuration au lieu de ressaisir chaque prix.

1. Ouvrez la page d'inscription du nouvel événement et cliquez sur **Modifier les paramètres**.
2. Cliquez sur **Copier la configuration d'un autre événement** en haut de la carte **Paramètres d'inscription**. Le bouton est grisé tant que vous avez des modifications non enregistrées ; enregistrez-les ou annulez-les d'abord.
3. Choisissez l'événement dans **Copier depuis**. La liste affiche chaque autre événement ayant l'inscription activée, le plus récent en premier, chacun avec sa date. S'il n'y en a aucun, la boîte de dialogue indique « Aucun autre événement n'a l'inscription activée. »
4. Cliquez sur **Copier la configuration**. Un message confirme « Configuration copiée depuis » l'événement choisi, et les trois accordéons se rechargent avec les lignes copiées.

La copie reprend les paramètres **Capacité**, **Activer la liste d'attente**, **Étiquettes** et **Questions d'inscription**, ainsi que chaque type de participant (avec son prix, son acompte, sa capacité et sa tranche d'âge), chaque option et chaque code de réduction. Les inscriptions ne sont jamais copiées. Si cet événement possède déjà un type de participant ou une option portant le même nom, ou un code de réduction identique, l'élément existant est conservé tel quel. Les dates d'ouverture et de fermeture des inscriptions, les commutateurs de paiement différé et d'annulation par les membres, ainsi que le message de confirmation ne sont pas copiés ; vérifiez-les donc avant d'ouvrir les inscriptions.

## Options de paiement et d'annulation {#payment-and-cancellation-options}

Ces paramètres de la carte **Paramètres d'inscription** déterminent comment les membres paient, s'ils peuvent annuler en ligne, et ce que dit leur courriel de confirmation. Cliquez sur **Enregistrer les paramètres** après les avoir modifiés.

- **Annulation par les membres eux-mêmes** -- Activée par défaut. Si vous la désactivez, le lien **Annuler l'inscription** n'apparaît plus sur la page [Mes inscriptions](../../b1-church/events/my-registrations.md) du membre, qui doit alors contacter l'église. Le personnel peut toujours annuler n'importe quelle inscription depuis la liste.
- **Autoriser le paiement différé (argent comptant ou chèque)** -- Désactivée par défaut. Lorsqu'elle est activée, l'étape de paiement d'un événement payant affiche un bouton **S'inscrire et payer plus tard** sous le formulaire de carte, avec la mention « Ou inscrivez-vous maintenant et payez en argent comptant ou par chèque à l'événement. » L'inscription est enregistrée comme **en attente**, avec le montant total comme solde dû. Les églises sans dons en ligne autorisent toujours le paiement différé (voir [Églises sans dons en ligne](#churches-without-online-giving)).
- **Message de confirmation** -- Texte brut facultatif (jusqu'à 2 000 caractères) ajouté au courriel de confirmation d'inscription, comme un itinéraire, ce qu'il faut apporter ou un lien de réunion. Les sauts de ligne sont conservés. Les personnes qui rejoignent la liste d'attente ne reçoivent pas ce message, car elles n'ont pas encore de place. Videz la case pour cesser de l'envoyer.

## Types de participants {#attendee-types}

Les types de participants vous permettent de facturer des prix différents selon les catégories de participants -- et de plafonner chacune séparément.

1. Développez l'accordéon **Types de participants** et cliquez sur **Ajouter un type**.
2. Saisissez un **Nom** (par exemple « Adulte », « Enfant », « Étudiant »).
3. Définissez un **Prix**. Utilisez 0 pour un type gratuit.
4. Vous pouvez éventuellement définir un **Acompte** pour exiger moins que le prix total à l'inscription (voir [Acomptes](#deposits)).
5. Vous pouvez éventuellement définir une **Capacité** pour ce seul type (par exemple seulement 20 places Enfant). Laissez vide pour aucune limite par type.
6. Vous pouvez éventuellement définir un **Âge min.** et un **Âge max.**. Les âges sont exprimés en années et sont inclusifs : un type Enfant de 0 à 12 ans inclut donc les enfants de 12 ans. Lorsqu'un membre coche un membre du foyer dont la date de naissance correspond à la tranche d'âge d'un type, la page d'inscription choisit ce type pour lui. Il peut toujours en choisir un autre.
7. Vous pouvez éventuellement définir l'**Ordre** pour contrôler l'ordre d'affichage des types.
8. Cliquez sur **Enregistrer**.

Pour supprimer un type enregistré, cliquez sur son icône de suppression et confirmez « Supprimer cet élément ? Cette action est irréversible. » ; il est retiré immédiatement. Les options et les codes de réduction se suppriment de la même façon. Enregistrer les types de participants, les options et les codes de réduction exige l'autorisation **Modifier les inscriptions**.

Pendant l'inscription, chaque participant choisit un type ; les types épuisés sont affichés comme **Épuisé** et ne peuvent pas être sélectionnés. La liste des inscrits affiche le type de chaque participant et les totaux cumulés par type.

### Acomptes {#deposits}

Un acompte permet de réserver une place en payant une partie du prix, le reste étant payé plus tard. Saisissez-le dans la case **Acompte** du type. Il doit être supérieur à 0 et ne pas dépasser le prix ; B1 affiche « Plus de 0, jusqu'au prix » et refuse d'enregistrer un type dont l'acompte n'est pas valide.

Lorsqu'une personne paie en ligne à l'inscription, chaque participant de ce type est débité de l'acompte au lieu du prix total. Les options sont toujours facturées en totalité, et le montant débité ne dépasse jamais le total après l'application d'un code de réduction. L'étape de paiement affiche **À payer aujourd'hui** et **Solde à payer plus tard** sous le total de la commande, afin que l'inscrit sache ce qu'il doit. Le reste demeure sur l'inscription comme solde dû, que le membre peut régler depuis [Mes inscriptions](../../b1-church/events/my-registrations.md) avec **Effectuer le paiement**, ou que vous pouvez enregistrer lorsqu'il paie en personne (voir [Enregistrer les paiements et les remboursements](#recording-payments-and-refunds)).

Un acompte égal au prix charge le prix total. Si l'inscrit choisit **S'inscrire et payer plus tard**, rien n'est débité à l'inscription et le montant total est dû.

## Options {#selections}

Les options sont des suppléments payants facultatifs -- t-shirts, forfaits repas, améliorations d'activités.

1. Développez l'accordéon **Options** et cliquez sur **Ajouter une option**.
2. Saisissez un **Nom**, une **Description** facultative et un **Prix** (0 s'affiche comme « Gratuit »).
3. Vous pouvez éventuellement définir une **Capacité** (total disponible pour l'ensemble des inscriptions) et une **Qté max** (le nombre maximal qu'une même inscription peut commander).
4. Cliquez sur **Enregistrer**.

Les inscrits choisissent les quantités lors de l'inscription, et les totaux sont décomptés de la capacité, de sorte que vous ne vendez jamais plus que ce que vous avez.

## Codes de réduction {#discount-codes}

1. Développez l'accordéon **Codes de réduction** et cliquez sur **Ajouter un code de réduction**.
2. Saisissez le **Code** que les inscrits devront taper.
3. Choisissez le **Type** -- **Pourcentage** ou **Montant** -- et sa **Valeur**.
4. Vous pouvez éventuellement limiter le code avec une **Date de début** / **Date de fin**, un **Nombre min. de membres** (nombre minimal de participants sur l'inscription) et un **Nombre max. d'utilisations**.
5. Cliquez sur **Enregistrer**.

Chaque code affiche un compteur **Utilisations** pour que vous voyiez combien de fois il a été utilisé. Les inscrits reçoivent une réponse immédiate lorsqu'ils appliquent un code -- y compris des messages clairs lorsqu'un code est expiré, n'a pas encore commencé ou exige davantage de participants.

## Liste d'attente {#waitlist}

Activez **Activer la liste d'attente** dans la carte Paramètres d'inscription. Lorsque l'événement atteint sa capacité :

- Les nouveaux inscrits se voient proposer une place sur la liste d'attente au lieu d'être refusés. Ils complètent la même inscription (le paiement est ignoré pendant l'attente).
- Lorsqu'une personne annule, l'inscription en liste d'attente la plus ancienne est **promue automatiquement** et reçoit un courriel indiquant qu'une place s'est libérée. Si elle doit un solde, le courriel la renvoie vers [Mes inscriptions](../../b1-church/events/my-registrations.md) sur le site B1 de votre église, où elle peut effectuer le paiement.
- Vous pouvez promouvoir quelqu'un manuellement à tout moment avec l'action **Promouvoir** sur une ligne en liste d'attente -- utile après avoir augmenté la capacité de l'événement.

:::info
Les inscriptions promues restent *en attente* jusqu'au paiement de tout solde ; le paiement (ou l'absence de solde à régler) les confirme.
:::

## La liste des inscrits {#the-registration-roster}

Cette section couvre l'aspect financier de la liste. Pour la page de liste, les colonnes, les filtres, **Ajouter un participant**, **Exporter en CSV** et les actions d'annulation, de rétablissement, de promotion et de suppression en détail, voir [Gestion des inscriptions](./managing-registrations.md).

Ouvrez un événement depuis la page Inscriptions pour voir toutes les inscriptions. Le titre de la carte indique combien d'inscriptions occupent une place par rapport à la capacité (par exemple *Inscriptions (18 / 20)*). Seules les inscriptions en attente et confirmées comptent ; lorsque des personnes sont en liste d'attente, le titre ajoute ce nombre (par exemple *· 3 en liste d'attente*), et le même nombre apparaît sous la barre de capacité. Le grand nombre au-dessus de la barre de capacité compte les **personnes** plutôt que les inscriptions -- toutes les personnes figurant sur chaque inscription en attente ou confirmée -- de sorte qu'une famille de quatre personnes compte pour quatre. La limite de capacité elle-même compte toujours les inscriptions. Le tableau affiche **Nom**, **Membres**, **Type** (le type de chaque participant), **Payé / Total** (avec un avertissement de solde lorsque de l'argent est encore dû), **Statut** et **Date**, ainsi que des pastilles de totaux par type au-dessus du tableau.

- Cliquez sur l'icône de détails d'une ligne pour ouvrir la boîte de dialogue **Détails de l'inscription** -- les membres avec leurs types, les options avec leurs quantités et leurs prix, le payé et le solde, un tableau **Paiements** listant chaque paiement et remboursement (**Montant**, **Mode**, **Nature**, **Date**), et les réponses de l'inscrit lorsque l'événement comporte des questions. Les remboursements apparaissent en montants négatifs, et « Aucun paiement enregistré. » s'affiche tant qu'il n'y en a pas.
- **Exporter en CSV** télécharge la liste avec des colonnes pour les membres, les types de participants, les options, le payé / total / solde, le statut et une colonne par question d'inscription. Si vous avez activé des filtres, seules les inscriptions visibles sont exportées.
- **Ajouter un participant** enregistre une inscription hors ligne ou par téléphone pour n'importe quelle personne de votre église. Choisissez la personne et, pour un événement payant, son type de participant. Sa carte n'est pas débitée : une inscription payante est enregistrée comme **en attente** avec le montant total comme solde dû. Si votre église dispose de dons en ligne, la personne peut le payer depuis [Mes inscriptions](../../b1-church/events/my-registrations.md) ; sinon, encaissez-le en personne et [enregistrez le paiement](#recording-payments-and-refunds). Vous avez besoin de l'autorisation **Modifier les inscriptions** pour ajouter des participants. Une personne déjà inscrite activement à l'événement ne peut pas être ajoutée une seconde fois.
- **Envoyer un rappel de solde** apparaît lorsqu'une personne doit de l'argent (voir [Envoyer des rappels de solde](#sending-balance-reminders)).

### Filtrer la liste

Les pastilles de filtre au-dessus du tableau restreignent la liste. Cliquez sur une pastille pour l'activer et recliquez dessus pour la désactiver ; vous pouvez les combiner.

- **Confirmé**, **En attente**, **Liste d'attente** et **Annulé** -- Affichent un seul statut. Une pastille n'apparaît que si au moins une inscription possède ce statut.
- Une pastille par type de participant -- Affichée lorsque l'événement comporte plus d'un type. Affiche les inscriptions comptant au moins un participant de ce type.
- **Solde dû** -- Affiche les inscriptions qui doivent encore de l'argent.
- **Questions sans réponse uniquement** -- Affichée lorsque l'événement comporte des questions d'inscription. Affiche les inscriptions sans aucune réponse.

Si rien ne correspond, la liste indique « Aucune inscription ne correspond à ces filtres. »

### Modifier une inscription {#editing-a-registration}

1. Cliquez sur l'icône de détails de la ligne pour ouvrir **Détails de l'inscription**, puis cliquez sur **Modifier**. (Les inscriptions annulées ne peuvent pas être modifiées.)
2. Modifiez le prénom, le nom ou le **Type** de chaque personne (chaque type affiche son prix ; **Aucun type** est aussi proposé). Cliquez sur l'icône de retrait pour retirer quelqu'un, ou cliquez sur **Ajouter une personne** et recherchez une personne de votre église pour l'ajouter -- les personnes déjà présentes sur l'inscription sont exclues de la recherche. Chaque personne doit avoir un prénom et un nom.
3. Si l'événement comporte des options, modifiez la **Qté** de chacune, jusqu'à la **Qté max** de l'option.
4. Cliquez sur **Enregistrer**.

Le total est recalculé à l'enregistrement, mais rien n'est débité ni remboursé. Si le nouveau total laisse un solde, le membre peut le payer depuis Mes inscriptions, ou vous pouvez enregistrer un paiement. Si le total descend en dessous de ce qu'il a déjà payé, enregistrez un remboursement de la différence. Les capacités des types et des options s'appliquent toujours ; B1 vous indique donc si un type ou une option choisi est complet.

### Annuler, rétablir et supprimer

Les icônes à la fin de chaque ligne (survolez-les pour voir leur nom) comprennent :

- **Annuler l'inscription** -- Marque l'inscription comme annulée après confirmation. L'inscrit reçoit un courriel d'annulation, sa place est libérée et, si l'événement a une liste d'attente, la personne suivante est promue automatiquement. Les paiements restent enregistrés.
- **Rétablir** -- Affiché à la place d'Annuler sur une inscription annulée. Elle redevient **En attente** si elle doit encore de l'argent, ou **Confirmée** sinon. Le rétablissement est refusé, avec un message, si l'événement est désormais complet, si l'un de ses types de participants est complet, si son code de réduction n'a plus d'utilisations disponibles, ou si la personne s'est entre-temps réinscrite sur une autre inscription.
- **Supprimer** -- Supprime définitivement l'inscription après confirmation. Une inscription ayant des paiements ne peut pas être supprimée : B1 affiche « Cette inscription comporte des paiements, elle ne peut donc pas être supprimée. Annulez-la plutôt pour conserver les traces des paiements. »

## Enregistrer les paiements et les remboursements {#recording-payments-and-refunds}

Lorsqu'une personne paie en argent comptant ou par chèque, ou lorsque vous devez rembourser de l'argent, enregistrez-le dans la boîte de dialogue **Détails de l'inscription** afin que la liste et le solde du membre restent exacts. Vous avez besoin de l'autorisation **Modifier les inscriptions** pour voir ces boutons.

### Enregistrer un paiement en argent comptant ou par chèque

1. Dans la liste, cliquez sur l'icône de détails de la ligne pour ouvrir **Détails de l'inscription**.
2. Cliquez sur **Enregistrer un paiement**. Le bouton n'apparaît que lorsque l'inscription a un solde dû et n'est ni annulée ni en liste d'attente.
3. Saisissez le **Montant**. Il commence au solde total et ne peut pas dépasser le solde dû.
4. Choisissez le **Mode** : **Argent comptant**, **Chèque** ou **Autre**. Pour un chèque, vous pouvez saisir le **Numéro de chèque**.
5. Cliquez sur **Enregistrer le paiement**.

Le paiement apparaît dans le tableau **Paiements** et le solde diminue. Une inscription **en attente** devient **confirmée** une fois payée en totalité.

### Rembourser un paiement en ligne

Chaque paiement par carte en ligne dans le tableau **Paiements** possède un bouton **Rembourser**.

1. Cliquez sur **Rembourser** pour le paiement.
2. Dans la boîte de dialogue **Rembourser le paiement**, saisissez le **Montant**. Vous pouvez rembourser tout ou partie du paiement, dans la limite de ce qui n'a pas déjà été remboursé.
3. Cliquez sur **Rembourser**.

Le remboursement est renvoyé sur la carte ou le compte bancaire d'origine par l'intermédiaire de votre passerelle de paiement, et ne peut pas être annulé. Si la passerelle le refuse, rien n'est enregistré et B1 affiche l'erreur.

### Enregistrer un remboursement en argent comptant ou par chèque

Utilisez **Enregistrer un remboursement** lorsque vous rendez de l'argent en dehors de votre passerelle de paiement (par exemple de l'argent comptant à la porte ou un chèque de l'église).

1. Dans **Détails de l'inscription**, cliquez sur **Enregistrer un remboursement**. Le bouton apparaît dès que l'inscription comporte un montant payé.
2. Saisissez le **Montant** (il est vide au départ ; la boîte de dialogue affiche **Jusqu'à** le montant payé), choisissez le **Mode**, et ajoutez un **Numéro de chèque** pour un chèque.
3. Cliquez sur **Enregistrer le remboursement**.

:::info
Un remboursement réduit le montant payé ; ainsi, à moins que vous ne réduisiez aussi le total de l'inscription, le solde dû augmente du montant remboursé. Les remboursements ne modifient jamais le statut d'une inscription : annulez l'inscription séparément si la personne ne vient pas.
:::

## Envoyer des rappels de solde {#sending-balance-reminders}

Lorsque des inscrits doivent encore de l'argent, un bouton **Envoyer un rappel de solde** apparaît au-dessus de la liste.

1. Cliquez sur **Envoyer un rappel de solde**.
2. Confirmez l'invite, qui indique combien d'inscrits recevront un courriel.

Chaque inscrit en attente ou confirmé qui doit de l'argent reçoit un courriel présentant l'événement, son total, ce qu'il a payé et le solde dû, avec un lien pour payer depuis [Mes inscriptions](../../b1-church/events/my-registrations.md). Les inscriptions en liste d'attente et annulées sont ignorées, et les personnes sans adresse courriel ne peuvent pas être jointes. Un message indique combien de rappels ont été envoyés. B1 ne conserve pas la trace des rappels précédents ; chaque clic envoie donc un courriel à toutes les personnes qui doivent encore de l'argent.

## Fonctionnement des paiements {#how-payment-works}

Les paiements passent par la même passerelle de dons que votre église utilise déjà pour les dons -- les données de carte vont directement au fournisseur et ne transitent jamais par les serveurs de B1. Les prix sont toujours calculés sur le serveur à partir de vos types, options et codes de réduction configurés, de sorte qu'un inscrit ne peut pas altérer le total. Les membres connectés peuvent payer avec une carte enregistrée. Les invités saisissent une carte au moment du paiement et doivent cocher la case **Je ne suis pas un robot** avant de payer.

### Églises sans dons en ligne {#churches-without-online-giving}

Si votre église n'a pas de fournisseur de dons configuré, les événements payants peuvent tout de même accepter des inscriptions. L'étape de paiement indique aux inscrits que le paiement en ligne n'est pas disponible et qu'ils peuvent payer directement l'église, et un bouton **S'inscrire et payer plus tard** enregistre l'inscription. Elle est enregistrée comme **en attente** avec le montant total comme solde dû, et elle apparaît dans la liste des inscrits avec un avertissement de solde. Lorsqu'ils paient, utilisez **Enregistrer un paiement** dans la boîte de dialogue Détails de l'inscription (voir [Enregistrer les paiements et les remboursements](#recording-payments-and-refunds)) ; une fois le solde payé en totalité, l'inscription est confirmée.

## Articles connexes {#related-articles}

- [Création de calendriers](./creating-calendars.md#enabling-event-registration) — activer l'inscription et les paramètres de base
- [Gestion des inscriptions](./managing-registrations.md) — la liste des inscriptions, les colonnes, les filtres, les exportations et les actions sur les lignes
- [Configuration des dons en ligne](../donations/online-giving-setup.md) — configurer la passerelle de paiement utilisée au moment de la commande
- [S'inscrire à des événements](../../b1-church/events/registering.md) — ce que voient les membres lorsqu'ils s'inscrivent
- [Mes inscriptions](../../b1-church/events/my-registrations.md) — comment les membres règlent leurs soldes, répondent aux questions et modifient ou annulent leurs inscriptions
