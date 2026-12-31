---
title: "Points de terminaison Giving"
description: "Référence des points d’accès de l’API Giving de ChurchApps : dons, lots, fonds, campagnes et promesses de dons, passerelles, abonnements et moyens de paiement, avec règles d’authentification et de permissions."
---

# Points de terminaison Giving

<div class="article-intro">

Le module Giving gère les dons, les fonds, les campagnes de promesses de dons, le traitement des paiements, les abonnements et les opérations financières connexes. Il prend en charge plusieurs passerelles de paiement (Stripe, PayPal), gère les dons ponctuels et récurrents, suit les lots de dons, enregistre les promesses de dons liées aux campagnes et assure le traitement des webhooks pour les événements de paiement asynchrones.

</div>

**Chemin de base :** `/giving`

## Dons

Chemin de base : `/giving/donations`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Lister tous les dons. Filtrer par `?batchId=` ou `?personId=`. Donations.Enter sans Donations.View peut utiliser `?batchId=` pour un lot ouvert uniquement (`401` pour un lot fermé ou tout autre filtre). Avec `?personId=`, les dons aux fonds non déductibles sont exclus (comme sur les reçus de dons), sauf si un appelant ayant Donations.View ajoute `&includeNonDeductible=1`, ce que fait la fiche de personne de B1Admin. Avec `?startDate=&endDate=` à la place (Donations.View seulement), renvoie les dons datés dans la plage (inclusive) ; les deux dates sont obligatoires au format `YYYY-MM-DD`, sinon `400`. Les pages de reçus de dons de B1Admin demandent ainsi une année civile à la fois plutôt que l'historique complet de l'église |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | Obtenir un don par ID. Donations.Enter sans Donations.View reçoit `401` sauf si le lot du don est ouvert |
| GET | `/my` | JWT | — | Obtenir les dons de l'utilisateur actuel |
| GET | `/my/summary?year=` | JWT | — | Total des dons de l'utilisateur actuel pour une année (par défaut cette année) : `{ year, total, count, currency, isConverted }`, les totaux étant convertis dans la devise de l'église. Alimente l'aperçu des dons sur la page d'accueil du membre |
| GET | `/summary` | JWT | Donations.ViewSummary | Obtenir le résumé des dons. Filtrer par `?startDate=&endDate=&type=`. Utilisez `type=person` pour une ventilation par personne |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | Totaux du tableau de bord pour la plage de dates (depuis 2000 jusqu'à maintenant lorsqu'elle est omise), éventuellement pour un seul fonds : `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. Ne compte que les dons dont le statut est `complete` ou non défini. Les montants sont convertis dans la devise de l'église avec les taux de change du serveur |
| GET | `/exchange-rates` | JWT | — | La devise de l'église et la table des taux de change du serveur pour cette devise : `{ base, rates, asOf }`. `base` est la devise de la première passerelle, sinon le réglage `currency` de l'église, sinon `usd` ; `rates` est vide lorsqu'aucun taux n'est disponible. Les taux ne sont jamais acceptés depuis un client |
| GET | `/failed` | JWT | Donations.View | Lister les dons au statut `failed`, du plus récent au plus ancien. Chaque ligne ajoute `gatewayMessage` (le dernier message d'échec enregistré pour le client de passerelle de ce donateur) et `canRetry` (vrai lorsqu'une des passerelles de l'église permet de relancer le paiement). Relancez-en un avec `POST /giving/donate/retry/:donationId` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Créer ou mettre à jour des dons (lot). Avec Donations.Enter seulement, le lot cible et (pour une mise à jour) le lot actuel du don doivent être ouverts, et les dons de passerelle (ceux avec un `transactionId`) ne peuvent pas être modifiés ; sinon `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Supprimer un don. Donations.Enter seulement : le don doit être dans un lot ouvert et ne pas être un don de passerelle, sinon `403` |

### Exemple : lister les dons par lot

```
GET /giving/donations?batchId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "don-456",
    "batchId": "abc-123",
    "personId": "per-789",
    "donationDate": "2025-03-15T00:00:00.000Z",
    "amount": 100.00,
    "method": "card"
  }
]
```

### Exemple : obtenir le résumé des dons

```
GET /giving/donations/summary?startDate=2025-01-01&endDate=2025-12-31
Authorization: Bearer <token>
```

```json
[
  {
    "week": "2025-01-06",
    "fund": "General Fund",
    "totalAmount": 2500.00,
    "count": 15
  }
]
```

## Lots de dons {#donation-batches}

Chemin de base : `/giving/donationbatches`

Supprimer un lot supprime aussi tous les dons du lot.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | Lister tous les lots de dons, ou, avec `startDate` (`YYYY-MM-DD`, sinon `400`), seulement ceux datés de cette date ou après. Donations.Enter sans Donations.ViewSummary, Donations.View ni Donations.Edit ne reçoit que les lots ouverts |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | Obtenir un lot de dons par ID. Même règle : un lot fermé renvoie `404` pour Donations.Enter seul |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Créer ou mettre à jour des lots de dons. Donations.Enter seulement : la mise à jour d'un lot existant exige qu'il soit ouvert, sinon `403 { "error": "This batch is closed." }`. `status` est ignoré ici, donc enregistrer un lot ne peut pas le rouvrir |
| POST | `/:id/close` | JWT | Donations.Edit | Fermer un lot : règle `status` sur `closed`, `closedDate` sur maintenant, et `closedBy` sur l'ID utilisateur de l'appelant. Renvoie le lot |
| POST | `/:id/reopen` | JWT | Donations.Edit | Rouvrir un lot : règle `status` sur `open` et efface `closedDate` et `closedBy`. Renvoie le lot |
| DELETE | `/:id` | JWT | Donations.Edit | Supprimer un lot et tous ses dons |

Chaque lot comprend `status` (`open` ou `closed` ; les lots nouveaux et existants sont `open`), `closedDate` et `closedBy`. Donations.Edit peut modifier les dons de n'importe quel lot ; Donations.Enter (affiché sous **Saisir les dons** dans l'éditeur de rôles) ne peut lire, ajouter, modifier ou supprimer des dons et des répartitions de fonds que lorsque leur lot est ouvert, et seul il ne voit pas les lots fermés.

## Don

Chemin de base : `/giving/donate`

Gère le flux de don public, y compris les paiements, les abonnements, les webhooks et les calculs de frais, ainsi que les actions du personnel sur un don après coup : relancer un paiement échoué et rembourser un paiement effectué. [Architecture Giving](../../architecture/giving.md) décrit le flux de bout en bout.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/gateways/:churchId` | Public | — | Obtenir les passerelles de paiement disponibles pour une église (clés publiques seulement) |
| POST | `/client-token` | JWT | — | Générer un jeton client pour l'initialisation de la passerelle |
| POST | `/create-order` | JWT | — | Créer une commande de paiement (paiement de type PayPal) |
| POST | `/charge` | JWT | — | Traiter un paiement de don ponctuel |
| POST | `/subscribe` | JWT | — | Créer un abonnement de don récurrent |
| POST | `/log` | Public | — | Enregistrer un don. Corps : `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | Recevoir les événements de webhook de paiement (Stripe, PayPal). Exige `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | Relancer un paiement de passerelle échoué. Le don doit avoir le statut `failed` et un `transactionId`, et l'église a besoin d'une passerelle qui prend en charge les relances (Stripe, et seulement pour les factures d'abonnement échouées, dont les IDs de transaction commencent par `in_`). Demande à la passerelle de payer à nouveau la facture, ce qui débite le donateur ; une fois la facture payée, le statut du don passe à `complete` et la réponse est `{ success: true }`. `404` lorsque le don est introuvable ; `400` avec `{ error }` pour tout autre refus ou une relance qui n'aboutit pas |
| POST | `/refund/:donationId` | JWT | Donations.Edit | Rembourser le solde restant d'un don de passerelle. Un remboursement partiel est effectué dans la passerelle elle-même et parvient au don par le webhook (voir [Remboursements](../../architecture/giving.md#refunds)). Le don doit avoir le statut `complete` (ou aucun) et un `transactionId`, et l'église a besoin d'une passerelle qui prend en charge les remboursements (Stripe, pour les IDs de transaction commençant par `ch_` ou `pi_`). Crée le remboursement auprès de la passerelle, qui restitue l'argent au donateur, puis fixe le statut du don à `refunded` et renvoie `{ success: true, refundId }`. `404` lorsque le don est introuvable ; `400` avec `{ error }` pour tout autre refus ou un remboursement qui échoue |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | Rejouer les événements Stripe pour une plage de dates. Corps : `{ startDate, endDate, dryRun }`. Les dates antérieures à l'historique de 30 jours des événements Stripe sont complétées à partir de ses paiements, jusqu'au 1er février 2026 ; les paiements remboursés et contestés reviennent avec le statut `skipped` |
| POST | `/fee` | Public | — | Calculer les frais de transaction. Corps : `{ type, provider, gatewayId, amount, currency }`. Exige `?churchId=`. Avec `provider` ou `gatewayId`, `type: "ach"` renvoie les frais bancaires (ACH) et tout autre `type`, ou son absence, les frais de carte ; sans l'un ni l'autre, `type` doit valoir `creditCard` ou `ach` |
| POST | `/captcha-verify` | Public | — | Vérifier un jeton reCAPTCHA. Corps : `{ token, churchId? }`. Une réponse humaine renvoie `{ response: "human", pass }`, où `pass` est un laissez-passer signé de don pour visiteur valable 10 minutes (et seulement pour `churchId` lorsqu'il est envoyé) |
| POST | `/register-domain` | Public | — | Enregistrer un domaine de site web auprès de la passerelle Stripe de l'église comme domaine de moyen de paiement, ce qui est requis pour les paiements par portefeuille, comme Apple Pay, sur cet hôte. Corps : `{ churchId, domain }`. Le domaine doit être le sous-domaine `b1.church` de l'église ou un domaine personnalisé qui lui appartient, sinon `400`. Renvoie `{ registered: true, created }`, ou `{ registered: false, reason }` avec `reason` valant `local` (localhost) ou `unsupported`. Un nouvel appel pour la même église et le même domaine dans l'heure renvoie `{ registered: true, created: false }` sans contacter la passerelle. `404` lorsque l'église n'a pas de passerelle Stripe ; `502` lorsque l'appel à la passerelle échoue |

Un appelant qui n'est pas connecté, ou dont la connexion n'appartient pas encore à une église, est un **invité** sur les routes de paiement.

Lorsque l'Api fonctionne avec `CAPTCHA_ENFORCE=true`, les appels d'invités à `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard` et `/giving/paymentmethods/ach-setup-intent-anon` (ainsi que les appels `POST /content/registrations/register` avec tarification pour invités) doivent inclure ce `captchaPass` dans le corps, sinon ils renvoient 403 `Captcha verification required`. Le laissez-passer peut être réutilisé jusqu'à son expiration, car le parcours de don Stripe pour invités effectue deux appels (ajout de la carte, puis paiement). Les appels de membres d'église connectés ne sont pas touchés. `CAPTCHA_ENFORCE` est réglé par défaut sur `false` ; les formulaires de don pour invités de `@churchapps/apphelper` envoient le laissez-passer automatiquement.

Ces routes `/giving` renvoient aussi `429` après trop de tentatives en une heure. Les appelants disposant de Donations.Edit en sont exemptés, sauf sur `create-order`. `ach-setup-intent-anon` compte toujours comme une tentative d'invité.

| Appelant | Tentatives par heure | Paiements refusés par heure |
|---|---|---|
| Invité | 60 par adresse IP, et 600 tentatives d'invités pour toute l'église | 15 par adresse IP |
| Membre connecté | 200 par identifiant de connexion | 15 par identifiant de connexion |

### Exemple : traiter un paiement de don

```
POST /giving/donate/charge
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 50.00,
  "currency": "usd",
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 50.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "ch_abc123",
  "status": "succeeded",
  "provider": "stripe"
}
```

### Exemple : créer un abonnement récurrent

```
POST /giving/donate/subscribe
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 100.00,
  "customerId": "cus_abc123",
  "interval": { "interval_count": 1, "interval": "month" },
  "billing_cycle_anchor": 1710460800,
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 100.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "sub_xyz789",
  "status": "active",
  "provider": "stripe"
}
```

## Fonds

Chemin de base : `/giving/funds`

Consulter les fonds ne demande aucune permission, mais `GET /` n'inclut les fonds masqués (`visible` à `false`) que pour les appelants ayant Donations.View ou Donations.Edit.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister tous les fonds |
| GET | `/:id` | JWT | — | Obtenir un fonds par ID |
| GET | `/churchId/:churchId` | Public | — | Obtenir tous les fonds d'une église précise (public) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | Obtenir le total des dons d'un fonds : `{ fundId, totalAmount, donationCount }`. Alimente l'élément `campaignProgress` du générateur de site web |
| POST | `/` | JWT | Donations.Edit | Créer ou mettre à jour des fonds |
| DELETE | `/:id` | JWT | Donations.Edit | Supprimer un fonds |

## Dons par fonds

Chemin de base : `/giving/funddonations`

Suit la façon dont les dons individuels sont répartis entre les fonds.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View | Lister les dons par fonds. Filtrer par `?batchId=`, `?donationId=`, `?personId=`, `?fundId=` ou `?fundName=`. Vous pouvez ajouter `?startDate=&endDate=` pour filtrer par date. Donations.Enter sans Donations.View peut utiliser `?batchId=` ou `?donationId=` pour un don dans un lot ouvert uniquement |
| GET | `/:id` | JWT | Donations.View | Obtenir un don par fonds par ID |
| GET | `/my` | JWT | — | Obtenir les dons par fonds de l'utilisateur actuel |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | Total donné à un fonds, dans la devise de l'église : `{ totalAmount, currency, isConverted, amountsByCurrency }`. `fundId` est obligatoire (`400` sinon) ; la plage de dates ne s'applique que lorsque les deux dates sont envoyées. Ne compte que les dons dont le statut est `complete` ou non défini |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Créer ou mettre à jour des dons par fonds (lot). Donations.Enter seulement : le don parent doit être dans un lot ouvert et ne pas être un don de passerelle, sinon `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Supprimer un don par fonds. Même règle de lot ouvert pour Donations.Enter |

## Campagnes

Chemin de base : `/giving/campaigns`

Une campagne est une levée de promesses de dons liée à un seul fonds. Champs : `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (facultatif), `showPublic` et `allowSelfPledge`. La progression compare les promesses aux dons : le montant donné est la somme des dons par fonds versés au fonds de la campagne, sur les dons datés de `startDate` jusqu'à `endDate` (sans fin lorsqu'il n'y a pas de `endDate`) dont le statut est `complete` ou non défini, regroupés par personne.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister les campagnes de l'église, triées par date de début, puis par nom |
| GET | `/:id` | JWT | — | Obtenir une campagne par ID |
| GET | `/churchId/:churchId` | Public | — | Progression des campagnes publiques d'une église : celles dont `showPublic` est activé et dont `endDate` n'est pas dépassée. Renvoie `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]`, sans donnée par personne |
| GET | `/progress` | JWT | Donations.ViewSummary | Totaux de progression pour chaque campagne : `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | Une ligne par personne et par campagne, pour toutes les campagnes : `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. `status` vaut `notStarted`, `inProgress`, `fulfilled`, `beyondPledged` ou `nonPledged` (a donné sans promesse). Les dons sans personne sont regroupés sous `personId: null` |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | Totaux de progression d'une campagne, plus `rows` avec le même détail par personne (sans `campaignName`). `404` lorsque la campagne est introuvable |
| POST | `/` | JWT | Donations.Edit | Créer ou mettre à jour des campagnes (lot) |
| DELETE | `/:id` | JWT | Donations.Edit | Supprimer une campagne (suppression logique) et supprimer définitivement ses promesses de dons |

## Promesses de dons

Chemin de base : `/giving/pledges`

Une promesse de don est le montant qu'une personne s'engage à donner à une campagne : `{ campaignId, personId, amount }`. Une personne n'a qu'une promesse par campagne. Les routes `/my` permettent à un membre connecté de gérer ses propres promesses.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own personId | Lister les promesses de dons. Filtrer par `?campaignId=` (Donations.View seulement) ou `?personId=`. Sans Donations.View, l'appelant doit passer son propre `personId` |
| GET | `/:id` | JWT | Donations.View | Obtenir une promesse de don par ID |
| GET | `/my` | JWT | — | Les promesses de dons de l'utilisateur actuel avec leur progression : `[{ pledge, campaign, givenAmount, status }]`. `givenAmount` est ce qu'il a donné à cette campagne et `status` utilise les mêmes valeurs que la progression de la campagne |
| POST | `/` | JWT | Donations.Edit | Créer ou mettre à jour des promesses de dons (lot). Une nouvelle promesse pour une personne qui en a déjà une dans cette campagne met à jour la promesse existante au lieu d'en ajouter une seconde |
| POST | `/my` | JWT | — | Créer ou modifier la promesse de l'utilisateur actuel pour une campagne. Corps : `{ campaignId, amount }`. `amount` doit être supérieur à zéro et la campagne doit avoir `allowSelfPledge` activé, sinon `400`. Une promesse existante pour cette campagne est mise à jour |
| DELETE | `/:id` | JWT | Donations.Edit | Supprimer une promesse de don |
| DELETE | `/my/:id` | JWT | — | Supprimer une de ses propres promesses de dons. `401` lorsque la promesse n'est pas la sienne ou n'existe pas |

## Passerelles

Chemin de base : `/giving/gateways`

Gère les configurations des passerelles de paiement (Stripe, PayPal, etc.). Les secrets des passerelles sont chiffrés au repos.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Lister toutes les passerelles de l'église |
| GET | `/:id` | JWT | Settings.Edit | Obtenir une passerelle par ID |
| GET | `/churchId/:churchId` | Public | — | Obtenir les passerelles d'une église (clés publiques seulement) |
| GET | `/configured/:churchId` | Public | — | Vérifier si une église a une passerelle de paiement configurée |
| POST | `/` | JWT | Settings.Edit | Créer ou mettre à jour des passerelles (chiffre les clés, provisionne les webhooks et les produits) |
| PATCH | `/:id` | JWT | Settings.Edit | Mettre à jour partiellement une passerelle |
| DELETE | `/:id` | JWT | Settings.Edit | Supprimer une passerelle (supprime aussi ses webhooks) |

### Exemple : vérifier la configuration de la passerelle

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## Clients

Chemin de base : `/giving/customers`

Relie les personnes à leurs fiches client de la passerelle de paiement.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Lister tous les clients |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | Obtenir un client par ID |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | Obtenir les abonnements de la passerelle d'un client |
| DELETE | `/:id` | JWT | Donations.Edit | Supprimer un client |

## Abonnements

Chemin de base : `/giving/subscriptions`

Gère les abonnements de dons récurrents.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Lister tous les abonnements |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtenir un abonnement par ID |
| POST | `/` | JWT | Donations.Edit or own subscription | Mettre à jour les abonnements auprès de la passerelle de paiement |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | Mettre en pause un don récurrent auprès de la passerelle de paiement. Un `provider` facultatif (dans la requête ou le corps) choisit la passerelle ; sinon, on utilise le fournisseur du client de l'abonnement, puis toute passerelle qui prend en charge les abonnements. Sur Stripe, cela définit `pause_collection` avec le comportement `void`, donc les factures émises pendant la pause sont annulées et le donateur n'est pas débité. L'enregistrement d'abonnement stocké n'est pas modifié. Renvoie `{ success: true }`. `400` lorsqu'aucune passerelle n'est configurée ; `500` `{ error: "Subscription pause failed" }` lorsque la passerelle refuse l'appel, ce que font toutes les passerelles autres que Stripe |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | Reprendre un don récurrent en pause (sur Stripe, supprime `pause_collection` pour que les débits reprennent). Même sélection de passerelle, mêmes permissions et mêmes réponses que `/pause`, avec `500` `{ error: "Subscription resume failed" }` en cas d'échec |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | Annuler un abonnement et le retirer de la base de données. Corps : `{ provider, reason }` |

## Fonds des abonnements

Chemin de base : `/giving/subscriptionfunds`

Suit les répartitions par fonds des abonnements récurrents.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.View or own subscription | Lister les fonds des abonnements. Filtrer par `?subscriptionId=` |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtenir un fonds d'abonnement par ID |
| DELETE | `/:id` | JWT | Donations.Edit | Supprimer un fonds d'abonnement |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | Supprimer tous les fonds d'un abonnement |

## Moyens de paiement

Chemin de base : `/giving/paymentmethods`

Gère les moyens de paiement enregistrés (cartes, comptes bancaires) par l'intermédiaire des API des passerelles de paiement.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | Obtenir tous les moyens de paiement enregistrés d'une personne (cartes, comptes bancaires) |
| POST | `/addcard` | JWT | — | Joindre un moyen de paiement par carte. Corps : `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | Mettre à jour les renseignements de la carte. Corps : `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | Créer un SetupIntent ACH Stripe pour relier un compte bancaire. Corps : `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | Créer un SetupIntent ACH anonyme pour les dons de visiteurs. Corps : `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | Ajouter un compte bancaire par jeton (déprécié ; utilisez `ach-setup-intent`). Corps : `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | Mettre à jour les renseignements d'un compte bancaire. Corps : `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | Vérifier un compte bancaire par micro-dépôts. Corps : `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | Supprimer un moyen de paiement (carte ou compte bancaire). Renvoie `409` avec `code: "payment_method_in_use"` lorsqu'un don récurrent actif l'utilise encore ; annulez ou réaffectez d'abord l'abonnement |

## Journal des événements

Chemin de base : `/giving/eventLog`

Suit les événements de webhook de la passerelle de paiement pour la vérification et la déduplication.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Donations.ViewSummary | Lister tous les journaux d'événements |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtenir un journal d'événements par ID |
| GET | `/type/:type` | JWT | Donations.ViewSummary | Obtenir les journaux d'événements filtrés par type d'événement |
| POST | `/` | JWT | Donations.Edit | Créer ou mettre à jour des journaux d'événements |
| DELETE | `/:id` | JWT | Donations.Edit | Supprimer un journal d'événements |

## Pages connexes

- [Architecture Giving](../../architecture/giving.md) — Vue d'ensemble des passerelles, du flux de don, des webhooks et de la reprise des paiements échoués
- [Points de terminaison Membership](./membership.md) — Personnes, églises, groupes, rôles et autorisations
- [Authentification et autorisations](./authentication.md) — Flux de connexion, JWT, OAuth, modèle d'autorisations
- [Structure des modules](../module-structure.md) — Modèles d'organisation du code
