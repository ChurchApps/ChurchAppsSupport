---
title: "Inscriptions aux événements"
description: "Inscriptions aux événements dans B1 Admin et B1App : types de participants, acomptes, options payantes, codes promo, paiements par la passerelle ou hors ligne, remboursements, liste d’attente et annulation."
---

# Inscriptions aux événements

<div class="article-intro">

L'inscription native aux événements réside dans le module content et, depuis la vague des inscriptions payantes, dispose d'un modèle commercial complet : types de participants à prix, sélections optionnelles à prix, codes de réduction, paiements par la passerelle de dons existante de l'église, et une liste d'attente pilotée par les statuts. Le circuit de l'argent réutilise volontairement la pile des dons — le contrôleur d'inscription débite par la même abstraction `GatewayService` / `IGatewayProvider` décrite dans [Dons](./giving.md), de sorte qu'aucune donnée de carte ni connaissance de SDK de passerelle ne réside dans le module content. Cette page décrit le modèle de données, les règles de tarification et de capacité, et les flux d'inscription, de paiement, de remboursement, de liste d'attente et d'annulation.

</div>

## Vue d'ensemble

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (portail des membres)  │            │ Api — module content                        │
│  assistant d'inscription ·   │   HTTPS    │  RegistrationController                     │
│  Mes inscriptions            │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (tarif serveur)  │
│ B1Admin (personnel)          │            │  RegistrationHelper (courriels)             │
│  paramètres d'inscription ·  │            └───────────────┬─────────────────────────────┘
│  liste · export CSV          │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ abstraction de passerelle partagée (giving) │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

Trois règles tiennent dans toute la pile :

1. **Le serveur fixe le prix.** Les clients soumettent des identifiants de types, de sélections et des quantités ; `RegistrationPricingHelper.computeTotal()` calcule le total côté serveur, et les codes de réduction sont revalidés au moment du débit. Un montant envoyé par le client n'est jamais retenu.
2. **La capacité est appliquée de façon atomique à l'insertion.** Chaque insertion limitée en capacité place le décompte dans l'instruction `INSERT … SELECT … FROM dual WHERE …` elle-même, de sorte que deux inscriptions simultanées ne puissent pas prendre toutes deux la dernière place. La capacité d'un événement compte des **personnes**, et non des inscriptions. Les décomptes sont dérivés du statut (`pending`/`confirmed`), jamais stockés.
3. **Les paiements passent par les rails des dons.** `RegistrationController` appelle le `GatewayService.processCharge` partagé avec la passerelle de dons configurée de l'église — la même abstraction de fournisseur, le même modèle de tokenisation et la même gestion SCA que pour les dons.

## Modèle de données (`Api/src/modules/content`)

Les modèles se trouvent dans `models/Registration.ts` ; les correspondances de tables dans `db/DatabaseTypes.ts` ; un dépôt par table sous `repositories/`.

| Table | Signification | Champs clés |
|-------|-----------|-----------|
| `registrations` | Une inscription (un foyer ou un groupe pour un événement) | eventId, personId, householdId, **status** (`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | Un participant d'une inscription | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | Types de participants par événement (par ex. Adulte / Enfant) | eventId, name, description, **price**, **depositAmount** (nullable ; prélevé par participant au paiement au lieu du prix), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | Options supplémentaires nommées avec un prix (par ex. t-shirt) | eventId, name, description, **price**, **capacity**, **maxQuantity** (plafond par inscription), sort, active |
| `registrationSelectionChoices` | Quantité d'une sélection choisie par une inscription ou un membre | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | Le registre des paiements : une ligne par mouvement d'argent sur une inscription | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind** (`charge` en ligne / `payment` saisi par le personnel hors ligne / `refund`), **status** (`succeeded`, ou `pending` pendant qu'un remboursement par passerelle est en cours), personId |
| `registrationCoupons` | Codes de réduction par événement | eventId, code, **discountType** (`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

Les paramètres d'inscription se trouvent sur la ligne `events` : `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`** (bit, 1 par défaut), **`allowPayLater`** (bit, 0 par défaut) et **`confirmationMessage`** (VARCHAR(2000) nullable, texte brut). Les trois derniers sont arrivés en novembre 2026, avec `registrationTypes.depositAmount` (décimal nullable) et un champ `location` libre, sans rapport, sur les événements.

Remarques :

- **Il n'existe pas de table de liste d'attente.** Les groupes en liste d'attente sont des lignes `registrations` avec `status = 'waitlisted'` ; tout le cycle de vie de la liste d'attente se réduit à des transitions de statut sur cette seule table.
- **Aucun compteur stocké.** Les décomptes de places « vendues » / « utilisées » (capacité de l'événement, capacité par type, capacité par sélection, utilisations des coupons) sont calculés par des sous-requêtes corrélées sur les lignes dont le statut est dans `('pending','confirmed')` (`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`). Annuler une inscription libère donc la capacité sans aucune comptabilité.
- Les prix sont des colonnes décimales converties avec `Number()` dans l'aide de tarification.
- **`amountPaid` est le net du registre.** Les charges et les paiements hors ligne l'augmentent, les remboursements le diminuent, et le solde dû est toujours `totalAmount − amountPaid` (`RegistrationPaymentHelper.balanceDue`). Les remboursements ne modifient jamais `status`.

## Surface REST

Tout se trouve sous `/content/registrations` (`controllers/RegistrationController.ts`), protégé par `Permissions.registrations` (`view` / `edit`) :

| Route | Accès | Rôle |
|-------|-------|------|
| `POST /register` | anonyme | Soumission complète : visiteur, membre ou Ajouter un participant par le personnel ; tarification serveur, contrôles de capacité, débit facultatif |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | publique | Types/sélections avec `used` / `remainingCapacity` dérivés pour l'assistant |
| `POST /types`, `DELETE /types/:id` (idem pour `/selections`, `/coupons`) | `registrations.edit` | CRUD des paramètres par le personnel |
| `POST /coupons/validate` | publique | Validation en ligne du code de réduction pendant l'assistant |
| `GET /coupons/event/:eventId` | personnel | Coupons avec leurs compteurs d'utilisation |
| `GET /event/:eventId` · `GET /event/:eventId/count` | personnel · publique | Liste ; `{ count }`, le nombre de personnes figurant sur des inscriptions actives, pour l'affichage de la capacité |
| `GET /event/:eventId/household` | authentifié | `{ personIds }` : parmi les membres du foyer de l'appelant, ceux qui figurent déjà sur une inscription active à l'événement (alimente les marques **Déjà inscrit** de l'assistant) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | Envoie un courriel à chaque inscrit actif qui doit de l'argent ; renvoie `{ sent }` |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | authentifié | Mes inscriptions, détail, historique des paiements |
| `PUT /:id` | propriétaire/personnel | Modification après soumission — remplace les membres et les choix de sélection par de nouveaux contrôles de capacité atomiques (409 `status: "full"` lorsque la modification ajoute des personnes au-delà de la capacité de l'événement), recalcule `totalAmount` ; ne débite ni ne rembourse jamais automatiquement. Un corps ne contenant que `formSubmissionId` ou `notes` ne recalcule pas le prix (utilisé par **Répondre aux questions**) |
| `POST /:id/pay` | propriétaire/personnel | « Finaliser le paiement » : débite `totalAmount − amountPaid` (409 tant que `waitlisted`), confirme une inscription `pending` une fois payée intégralement |
| `POST /:id/payments` | `registrations.edit` | Enregistre un paiement hors ligne (`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | Enregistre un remboursement hors ligne (sans appel à la passerelle) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | Remboursement total ou partiel d'une charge en ligne via la passerelle |
| `POST /:id/promote` | personnel | Promotion manuelle depuis la liste d'attente |
| `POST /:id/cancel` | propriétaire/personnel | Annulation ; refusée au propriétaire par 403 lorsque `allowSelfCancel` de l'événement est désactivé ; déclenche la promotion automatique depuis la liste d'attente |
| `POST /:id/restore` | `registrations.edit` | Restaure une inscription annulée, avec nouvelles vérifications de capacité, de type, de coupon et de doublons |
| `DELETE /:id` | `registrations.edit` | Suppression définitive ; 409 `registration-has-payments` si une ligne du registre existe ; déclenche la promotion automatique depuis la liste d'attente |

**Les participants en double sont bloqués côté serveur.** `register` (pour les soumissions non faites par un visiteur), `PUT /:id` et `restore` appellent `RegistrationRepo.loadRegisteredPersonIds` pour l'inscrit principal et chaque `personId` de membre lié, et rejettent avec un 409 `already-registered` (ainsi que les `personIds` concernés) si l'un d'eux figure déjà sur une autre inscription active de l'événement. Cela s'applique aussi à l'ajout d'un participant par le personnel. Chaque inscription créée émet un webhook `registration.created` via `WebhookDispatcher`, et chaque annulation réelle émet `registration.cancelled` (voir [Annulation, restauration et suppression](#cancellation-restore-and-delete)).

## Tarification et codes de réduction

`helpers/RegistrationPricingHelper.ts` est l'unique autorité pour les calculs financiers :

- `computeTotal()` additionne le prix du type de chaque membre et le `prix × quantité` de chaque choix de sélection.
- `validateCoupon()` applique l'indicateur actif, la fenêtre de dates (`startDate`/`endDate`), `minMembers` par rapport à la taille de l'inscription soumise, et `maxUses` par rapport au nombre d'utilisations dérivé des statuts.
- `applyDiscount()` — `percent` soustrait `total × value/100` ; `amount` soustrait `value` ; les deux plafonnent à zéro.
- `computeDueNow()` — ce que le paiement prélève aujourd'hui : la même somme que `computeTotal()`, mais le prix de chaque type est remplacé par son acompte (`depositFor()` ne renvoie l'acompte que s'il est supérieur à zéro et inférieur au prix), les sélections au plein prix, plafonné au total remisé. `isValidDeposit()` sous-tend `POST /types`, qui rejette avec un 400 un acompte nul ou négatif, ou supérieur au prix.

L'assistant appelle `POST /coupons/validate` pour un retour en ligne, mais `register` revalide et réapplique le coupon côté serveur — le total affiché par le client n'est qu'indicatif.

## L'idiome de capacité atomique

Chaque insertion limitée en capacité place la vérification de capacité dans l'`INSERT` lui-même. La capacité d'un événement compte des personnes : chaque ligne de participant, plus l'inscrit lorsqu'aucune ligne ne peut le représenter (`helpers/registrationPeople.ts`, avec la même règle en SQL dans `RegistrationRepo`). Les lignes de participants sont enregistrées dans le même `withChurchTransaction` que l'inscription, car elles constituent le décompte auquel la prochaine inscription est comparée. Au niveau de l'événement (`RegistrationRepo.atomicInsertWithCapacityCheck`) :

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

Zéro ligne affectée signifie que tout le groupe ne tient pas. Un événement déjà au-delà de sa capacité garde tout le monde inscrit et n'admet personne de plus tant que le décompte ne baisse pas. Le même idiome protège les insertions par type (`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, qui compte les membres joints aux inscriptions actives) et les quantités par sélection (`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, avec `COALESCE(SUM(quantity),0) + ? <= capacity`). Lorsqu'une insertion de membre ou de sélection échoue en cours d'inscription, le contrôleur annule l'inscription partielle avec `deleteCascade()` et indique quel type ou quelle sélection est épuisé.

## Flux de paiement {#payment-flow}

`processRegistrationCharge` dans le contrôleur est le seul endroit où les inscriptions touchent à l'argent, et c'est un client léger de la pile des dons :

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

La tokenisation se fait dans le navigateur exactement comme pour les dons (voir [Dons](./giving.md)) — l'assistant réutilise le registre des fournisseurs de paiement d'apphelper, de sorte que les membres connectés peuvent payer avec des cartes enregistrées et que les visiteurs tokenisent une nouvelle carte. Le contrôleur reprend les particularités des fournisseurs de `DonateController` (identifiants de moyens de paiement `pm-{id}` de Kingdom Funding, réponses SCA `requires_action` de Stripe renvoyées au client sans enregistrer de paiement). Un débit réussi écrit une ligne `registrationPayments` (de type `charge`), incrémente `amountPaid`, et confirme l'inscription.

**Chaque paiement n'est crédité qu'une fois.** Le débit est marqué avec l'identifiant de l'inscription et son type (`signup` ou `balance`) et envoyé avec une clé d'idempotence. `RegistrationCreditHelper.credit` réserve ensuite une ligne du registre par `transactionId`, de sorte que, quelle que soit la réponse arrivée en premier, celle du paiement ou le webhook de la passerelle, l'inscription est créditée et l'autre ne fait rien. C'est aussi ainsi qu'un paiement nécessitant une authentification 3-D Secure, ou dont le navigateur a été fermé trop tôt, finalise tout de même l'inscription. Une réservation restée inachevée pendant 2 minutes peut être reprise.

`pay` maintient une réservation pendant le débit : une seconde tentative reçoit un 409 (« Un autre paiement sur cette inscription est en cours »), et un paiement déjà utilisé ailleurs est également refusé par un 409. La devise provient toujours de la passerelle de l'église, jamais de la requête.

Les deux points d'entrée passent par le même chemin de code : `register` (paiement à l'inscription) et `pay` (paiement du solde / finalisation d'une liste d'attente). À l'inscription, `register` débite `computeDueNow()`, et non le total complet ; une inscription avec des types à acompte est donc confirmée alors qu'un solde reste dû ; `pay` débite ensuite le solde restant.

`register` saute le débit dans trois cas et enregistre l'inscription en `pending` avec `amountPaid = 0`, le total complet restant dû :

- **Ajouter un participant par le personnel.** Le corps porte un `personId` qui n'est pas celui de l'appelant, pas de `guestInfo`, et l'appelant dispose de `registrations.edit` dans cette église. La personne doit exister (404 sinon), le filtre des membres du foyer est contourné, et aucune carte n'est débitée.
- **Pas de passerelle.** L'église n'a pas de passerelle de dons (`hasGateway` vérifie `gateway.loadAll`). L'étape de paiement de B1App affiche **S'inscrire et payer plus tard** au lieu d'un formulaire de carte.
- **Paiement différé.** Le corps envoie `payLater: true` et l'`allowPayLater` de l'événement est activé. Avec une passerelle et `allowPayLater` désactivé, `payLater` est refusé par un 400. B1App n'affiche le bouton **S'inscrire et payer plus tard** à côté du formulaire de carte que lorsque `allowPayLater` est activé.

Les paiements échoués sont comptés dans `AnonymousRateLimiter` (15 par heure, par identifiant de connexion pour les membres de l'église et par adresse IP pour les invités). Au-delà de la limite, `register` annule la nouvelle inscription et renvoie 429, et `/:id/pay` renvoie 429 pour toute personne sans `registrations.edit`. Un appelant connecté à une autre église est compté comme invité, et seul un moyen de paiement que l'appelant possède ou vient de saisir peut être débité.

Les inscriptions tarifées d'un invité (sans `au.id`, ou connecté à une autre église) doivent porter un `captchaPass` issu de `POST /giving/donate/captcha-verify`. `CaptchaPass.verify` (désormais dans `shared/helpers`) s'exécute juste avant le débit, de sorte que les inscriptions en liste d'attente et gratuites ne sont pas touchées. Lorsque `CAPTCHA_ENFORCE=true` et que le laissez-passer est absent ou invalide, la nouvelle inscription est annulée avec `deleteCascade()` et l'appel renvoie 403. Le `RegistrationPaymentForm` de B1App affiche la case reCAPTCHA aux invités et envoie le laissez-passer avec l'enregistrement de la carte et l'inscription.

## Paiements hors ligne et remboursements

Les mouvements d'argent du personnel en dehors du paiement passent par trois routes `registrations.edit`. `RegistrationPaymentHelper` contient le calcul, afin que le contrôleur et `registrationCommerce.ts` de B1Admin s'accordent sur ce qui est permis.

- **Paiement hors ligne** (`POST /:id/payments`, corps `{ amount, method, checkNumber? }`). `method` vaut `cash`, `check` ou `other` ; le numéro de chèque est stocké dans `transactionId`. Le montant doit être positif, comporter au plus deux décimales, et ne pas dépasser le solde dû (un trop-perçu n'est jamais enregistré). Refusé pour les inscriptions `cancelled` et `waitlisted`. Écrit une ligne `kind: "payment"` et applique `statusAfterPayment()`, de sorte qu'une inscription `pending` devient `confirmed` une fois payée intégralement.
- **Remboursement hors ligne** (`POST /:id/refunds`). Même corps ; plafonné à `amountPaid` ; écrit une ligne `kind: "refund"` sans appel à la passerelle.
- **Remboursement par passerelle** (`POST /payments/:paymentId/refund`, corps `{ amount }`). Uniquement pour une charge en ligne (`isGatewayPayment` : non remboursement, avec `provider` et `transactionId`, réussie). Le montant est plafonné par `refundableForPayment()` : la charge moins les remboursements antérieurs sur le même `transactionId`, et jamais plus que le `amountPaid` net. Le contrôleur trouve la passerelle de l'église pour ce fournisseur qui satisfait `GatewayService.supportsRefund()`, réserve atomiquement une ligne de remboursement `pending` (`reservePendingRefund`, qui bloque aussi un second remboursement en cours pendant 15 minutes), puis appelle le même chemin `GatewayService.refundDonation` que les dons, avec un montant et une clé d'idempotence `registration-refund-{rowId}`. En cas d'échec, la ligne réservée est supprimée et rien n'est enregistré ; en cas de succès, la ligne passe à `succeeded` et `amountPaid` est diminué avec une nouvelle tentative par comparaison-échange (`updatePaidIfUnchanged`).

Les trois routes rejettent une ligne identique saisie à nouveau dans les 60 secondes comme double soumission (409), mettent à jour `amountPaid` par comparaison-échange, et renvoient l'inscription ainsi que ses paiements actualisés. Les remboursements ne modifient jamais `status`. Le gestionnaire `charge.refunded` du webhook de dons n'écrit jamais dans `registrationPayments`, de sorte qu'un remboursement d'inscription ne peut pas être enregistré deux fois.

## Courriels et rappels de solde

`RegistrationHelper` envoie chaque courriel d'inscription via `TransactionalEmailHelper` :

- **Confirmation** (`sendConfirmationEmail`) à l'inscription, y compris pour les inscriptions en liste d'attente. Lorsque l'événement a un `confirmationMessage`, `confirmationMessageHtml()` l'ajoute, échappé en HTML, avec les sauts de ligne transformés en `<br>`, sauf pour les inscriptions `waitlisted`. Le message est omis des réponses publiques anonymes des événements.
- **Rappel de solde** (`sendBalanceReminderEmail`) depuis `POST /event/:eventId/balance-reminders`. Les destinataires sont les inscriptions `pending` ou `confirmed` avec un `personId` et un solde positif ; le courriel de la personne est chargé via la passerelle de membership, et les personnes sans courriel sont ignorées. Le courriel indique le total, le montant payé et le solde dans la devise de l'église, et renvoie vers Mes inscriptions (`/mobile/registrations` sur le site B1 de l'église). Rien n'enregistre qu'un rappel a été envoyé ; la réponse est `{ sent }`.
- **Annulation** (`sendCancellationEmail`) lors d'une annulation, et **disponibilité en liste d'attente** lors d'une promotion (voir ci-dessous).

## Annulation, restauration et suppression {#cancellation-restore-and-delete}

- **Annulation** (`POST /:id/cancel`). L'inscrit ou le personnel ayant `registrations.edit` ; un inscrit est refusé par un 403 lorsque `allowSelfCancel` de l'événement vaut `false`. Les lignes déjà annulées renvoient 400, de sorte que la transition ne se produit qu'une fois : le statut devient `cancelled`, `cancelledDate` est défini, `registration.cancelled` est émis via `WebhookDispatcher` avec la même structure que `registration.created` (également exposé comme déclencheur de flux de travail « Événement · Inscription annulée » dans `EventTriggerHelper`), le courriel d'annulation part, et les inscriptions en liste d'attente sont promues dans les places libérées. Les lignes de paiement sont conservées.
- **Restauration** (`POST /:id/restore`, `registrations.edit`). Uniquement depuis `cancelled`. Vérifie, dans l'ordre : qu'aucun des inscrits n'est sur une autre inscription active (409 `already-registered`) ; la capacité de l'événement via `RegistrationRepo.restoreWithCapacityCheck`, une mise à jour atomique dans le même style que l'idiome d'insertion (409 `event-full`) ; puis la capacité par type et le `maxUses` du coupon, en annulant la restauration avec 409 `type-full` ou `coupon-max-uses` si l'un d'eux est désormais dépassé. Le statut restauré est `pending` lorsqu'un solde est dû, et `confirmed` sinon ; `cancelledDate` est effacé. La restauration ne promeut ni n'envoie de courriel.
- **Suppression** (`DELETE /:id`, `registrations.edit`). Refusée par 409 `registration-has-payments` lorsque l'inscription a des lignes `registrationPayments`, afin que le registre ne soit jamais effacé ; le personnel annule à la place. Sinon, `deleteCascade()` et promotion depuis la liste d'attente.

## Cycle de vie de la liste d'attente

Lorsque l'événement n'a pas de place pour tout le groupe et que l'indicateur `waitlistEnabled` de l'événement est activé, `register` enregistre le groupe en `waitlisted` (en contournant les contrôles de capacité) et envoie le courriel de confirmation habituel, marqué comme place en liste d'attente. La promotion se fait lors d'un `cancel`, d'un `delete`, d'une modification qui retire des personnes et du point de terminaison `promote` du personnel ; tous aboutissent à `RegistrationRepo.promoteFromWaitlist`, qui retient l'inscription ayant attendu le plus longtemps et qui tient dans les places disponibles, et la fait basculer de façon atomique. Les annulations, suppressions et modifications qui retirent des personnes continuent de promouvoir jusqu'à ce que le nombre de personnes admises égale celui des personnes parties.

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

La garde `status='waitlisted'` empêche des promotions concurrentes de promouvoir deux fois une même ligne, et la sous-requête de capacité empêche une promotion de dépasser la capacité. Les lignes promues atterrissent en `pending` — et non en `confirmed` — car un solde peut encore être dû ; `RegistrationHelper.sendWaitlistAvailabilityEmail` informe l'inscrit que sa place s'est libérée et, lorsque `totalAmount − amountPaid > 0`, renvoie vers la page `/mobile/registrations` de B1 de l'église (Mes inscriptions), construite à partir de `B1AppRoot` et du sous-domaine de l'église. Le paiement (ou l'absence de solde) les confirme.

:::info
Une hausse de capacité ne déclenche pas la promotion automatique à elle seule — le personnel utilise l'action Promouvoir de la liste après avoir augmenté la capacité. Les annulations et les suppressions promeuvent automatiquement.
:::

## Surfaces côté client

- **Assistant de B1App** — un seul hook partagé, `B1App/src/components/registration/useEventRegistration.ts`, pilote à la fois le composant du site web (`components/registration/EventRegister.tsx`) et l'écran du portail mobile (`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`) à travers les étapes `info → members → selections → questions → payment → confirm` (les étapes du milieu ne s'affichent que si l'événement a des sélections, un formulaire attaché, ou un total non nul). Pour un utilisateur connecté, le hook appelle `GET /event/:eventId/household` et marque les membres du foyer déjà inscrits (ils ne peuvent pas être cochés, et l'étape info refuse de continuer si l'utilisateur l'est). Cocher un membre du foyer présélectionne le premier type dont la plage `minAgeYears`/`maxAgeYears` correspond à sa date de naissance ; les types sans plage ne sont jamais présélectionnés automatiquement. Les étapes info/membres affichent des sélecteurs par type de participant avec capacité restante en direct et états épuisés. Le hook calcule aussi `dueNow` selon la même règle d'acompte que le serveur. Le paiement (`RegistrationPaymentForm.tsx`) affiche le résumé de la commande, **À payer aujourd'hui** / **Solde dû plus tard** lorsque `dueNow` est inférieur au total, la saisie du code de réduction et, pour les membres connectés, les moyens de paiement enregistrés via le registre des fournisseurs d'apphelper, les visiteurs tokenisant une nouvelle carte ; la carte est débitée de `dueNow`. Lorsque `allowPayLater` de l'événement est activé, un bouton **S'inscrire et payer plus tard** envoie avec `payLater: true`. L'écran mobile **Inscriptions** (`screens/RegistrationsPage.tsx`) est Mes inscriptions : statut, solde dû, Finaliser le paiement (`POST /:id/pay`), Modifier (`PUT /:id` — coordonnées, types de membres, quantités de sélections), **Répondre aux questions** (affiché lorsque l'événement a un `formId` et que l'inscription n'a pas de `formSubmissionId` ; enregistre la soumission puis la lie avec un `PUT` qui ne transporte que `formSubmissionId`), et Annuler (masqué lorsque `allowSelfCancel` de l'événement vaut `false`).
- **Paramètres de B1Admin** — `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` regroupe les interrupteurs au niveau de l'événement (Activer la liste d'attente, `allowSelfCancel`, `allowPayLater`) et le message de confirmation, ainsi que des accordéons pour les types de participants (avec acompte et âge min./max.), les sélections et les codes de réduction (`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`), tous en CRUD sur les routes `/types`, `/selections`, `/coupons`. `CopyRegistrationSetupDialog.tsx` copie sur cet événement la capacité, l'indicateur de liste d'attente, les étiquettes et le formulaire d'un autre événement avec inscriptions, et publie ses types, sélections et coupons comme nouvelles lignes, en ignorant ceux dont le nom (ou le code) existe déjà ici ; il s'exécute entièrement côté client via les routes existantes.
- **Liste de B1Admin** — `B1Admin/src/registrations/RegistrationDetailsPage.tsx` : colonne Type par participant, colonne Payé/Total avec pastille de solde, pastilles de décompte par type, filtres par pastilles côté client (statut, type, solde dû, sans réponse), actions de ligne Annuler / Restaurer / Supprimer / Promouvoir, **Envoyer un rappel de solde**, et export CSV des lignes filtrées incluant les types de participants, les sélections, payé/total/solde et les réponses aux questions. `RegistrationDetailDialog.tsx` affiche le registre à partir de `GET /:id`, modifie les membres et les quantités de sélections via `PUT /:id`, et ouvre `RegistrationPaymentDialog.tsx` pour **Enregistrer un paiement**, **Enregistrer un remboursement** et **Rembourser** (passerelle) par charge, contrôlés côté client par `Registrations Edit` pour correspondre au serveur. `RegistrationsPage.tsx` répartit la liste des événements entre À venir et Passés côté client (un événement récurrent reste à venir tant que sa RRULE a une date ultérieure).

Les recherches entre modules (résolution ou création de la personne visiteuse, chargement de l'église pour les courriels) passent par `getMembershipModuleGateway()` — le module content ne lit jamais directement les tables de membership.

## Pages connexes

- [Dons](./giving.md) — l'abstraction de passerelle, le registre des fournisseurs et le modèle de tokenisation que cette fonction réutilise
- [Points de terminaison Content](../api/endpoints/content.md) — la surface REST du module content
- [Webhooks](../api/webhooks.md) — les événements `registration.created` et `registration.cancelled`
- [Structure des modules](../api/module-structure.md) — organisation côté serveur du module content
