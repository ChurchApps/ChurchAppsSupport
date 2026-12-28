---
title: "Webhooks"
description: "Configurez des webhooks temps réel dans B1 Admin : points d’arrivée, choix des événements, vérification des signatures HMAC, relances et renvois."
---

# Webhooks

<div class="article-intro">

Les Webhooks permettent à une église de pousser des notifications en temps réel vers des outils tiers — des plateformes d'automatisation (Zapier, n8n), des CRM, des systèmes comptables, ou n'importe quoi qui accepte une requête POST HTTP. Lorsqu'une personne, un groupe ou un ménage change dans B1, B1 envoie une charge JSON signée à chaque URL abonnée à cet événement.

</div>

<div class="prereqs">
<h4>Avant de commencer</h4>

- Un administrateur d'église avec la permission **Éditer les Paramètres de l'Église** enregistre et gère les webhooks
- Votre point de terminaison de réception doit être accessible via **HTTPS** à une adresse publique
- Ayez un moyen de stocker le secret de signature de manière sécurisée — il n'est affiché qu'une seule fois

</div>

## Aperçu

Les Webhooks sont **sortants uniquement** : B1 appelle votre point de terminaison, vous n'appelez pas B1. Chaque webhook est une souscription par église composée d'une URL de destination, d'un secret de signature, et d'une liste d'événements abonnés.

La livraison utilise une **boîte de sortie durable** : lorsqu'un événement abonné se produit, B1 enregistre une ligne de livraison et un travail en arrière-plan la envoie par POST environ une minute après. Les livraisons échouées sont retentées avec backoff exponentiel. Rien n'est perdu si une livraison est lente ou votre point de terminaison est brièvement hors ligne.

L'action **Call Webhook** d'une étape de workflow est un mécanisme distinct et plus simple : un seul POST non signé, sans relance ni journal de livraison. Voir [Appeler un webhook](../../b1-admin/serving/workflows.md#calling-a-webhook).

## Enregistrement d'un Webhook {#registering-a-webhook}

### Dans B1Admin {#in-b1admin}

Allez à **Paramètres → Développeur → Webhooks → Nouveau Webhook**. Entrez un nom, l'URL de la charge, et sélectionnez les événements à abonner. À l'enregistrement, le **secret de signature est affiché une seule fois** — copiez-le immédiatement et stockez-le avec votre intégration. Il ne s'affiche jamais à nouveau (vous pouvez le faire tourner plus tard, mais vous ne pouvez pas récupérer l'original).

### Via l'API {#via-the-api}

Tous les points de terminaison se trouvent sous le chemin de base du module Membership `/membership/webhooks` et nécessitent soit un JWT d'un administrateur d'église avec la permission `Settings / Edit`, **soit une [clé API](./api-keys.md) frappée avec la portée `settings:write`**. Les mêmes routes acceptent les deux. C'est ce qui permet à Zapier d'enregistrer les webhooks au nom de l'église lorsqu'un Zap est activé.

```http
POST /membership/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "name": "Zapier — nouveaux membres",
  "url": "https://hooks.zapier.com/hooks/catch/123/abc",
  "events": ["person.created", "person.updated", "group.member.added"]
}
```

La réponse de création — et **seulement** la réponse de création — inclut le `secret` :

```json
{
  "id": "a1b2c3d4e5f",
  "name": "Zapier — nouveaux membres",
  "url": "https://hooks.zapier.com/hooks/catch/123/abc",
  "events": ["person.created", "person.updated", "group.member.added"],
  "active": true,
  "secret": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822c"
}
```

| Méthode et chemin | Objet |
|---|---|
| `GET /membership/webhooks` | Liste les webhooks de l'église (secret omis) |
| `GET /membership/webhooks/events` | Le catalogue des noms d'événements valides, sous la forme `{ groups, all }` |
| `GET /membership/webhooks/:id` | Charge un webhook |
| `POST /membership/webhooks` | Crée (sans `id`) ou met à jour (avec `id`) |
| `POST /membership/webhooks/:id/regenerate-secret` | Fait tourner le secret de signature ; renvoie la nouvelle valeur une seule fois |
| `DELETE /membership/webhooks/:id` | Supprime un webhook |
| `GET /membership/webhooks/:id/deliveries` | Tentatives de livraison récentes d'un webhook |
| `GET /membership/webhooks/deliveries/:deliveryId` | Charge complète et réponse pour une livraison |
| `POST /membership/webhooks/deliveries/:deliveryId/redeliver` | Remet une livraison en file d'attente |

## Catalogue des événements {#event-catalog}

Les noms d'événements suivent le modèle `{entité}.{action}`. Récupérez la liste à jour depuis `GET /membership/webhooks/events`.

| Événement | Déclenché lorsque |
|---|---|
| `person.created` | Une personne est ajoutée |
| `person.updated` | Une fiche de personne est modifiée |
| `person.destroyed` | Une personne est supprimée (la charge contient aussi le `email` de la personne lorsqu'un courriel était au dossier) |
| `household.created` | Un ménage est ajouté |
| `household.updated` | Un ménage est modifié |
| `household.destroyed` | Un ménage est supprimé |
| `group.created` | Un groupe est ajouté |
| `group.updated` | Un groupe est modifié |
| `group.destroyed` | Un groupe est supprimé |
| `group.member.added` | Une personne est ajoutée à un groupe |
| `group.member.removed` | Une personne est retirée d'un groupe |
| `group.member.requested` | Un membre demande à rejoindre un groupe qui exige une approbation (la charge contient `groupName` et `personName`) |
| `donation.created` | Un don est enregistré, par saisie manuelle ou en ligne. Un don qui commence en attente se déclenche une seule fois, lorsqu'il est enregistré pour la première fois avec le `status` `pending` ; `donation.completed` suit s'il est encaissé |
| `donation.updated` | Un enregistrement de don est modifié puis sauvegardé. Un changement de statut signalé par la passerelle de paiement ne déclenche pas cet événement |
| `donation.completed` | Un don en attente est encaissé, ou un don échoué est payé lors d'une nouvelle tentative. Se déclenche une fois par don. Un don déjà complet au moment de son enregistrement ne déclenche que `donation.created` |
| `donation.refunded` | Tout ou partie d'un don est remboursé, dans B1 ou auprès d'une passerelle qui le signale (Stripe, PayPal, Paystack ; Kingdom Funding ne signale que les annulations, PawaPay seulement les remboursements lancés dans B1). Se déclenche une fois par remboursement. `refundAmount` est le montant renvoyé par ce remboursement. Après un remboursement partiel, `status` reste `complete` et `amount` correspond au solde restant ; après un remboursement total, `status` est `refunded` et `amount` correspond au montant qui avait été donné |
| `subscription.created` | Un donateur commence un don récurrent (la charge utile contient `amount`, `interval` et `subscriptionFunds`) |
| `subscription.cancelled` | Un don récurrent prend fin : annulé par le donateur ou le personnel dans B1, ou terminé auprès d'une passerelle qui le signale (Stripe, PayPal, Paystack). La charge utile contient `subscriptionFunds`. La mise en pause ne déclenche pas cet événement |
| `attendance.recorded` | Une présence est consignée (saisie manuelle ou enregistrement) |
| `attendance.checkout` | Une personne enregistrée est sortie à une borne (la charge contient `checkoutTime` et `checkedOutBy`) |
| `session.created` | Une nouvelle session de présence est créée (manuellement ou automatiquement au premier enregistrement) |
| `form.submission.created` | Un formulaire est soumis |
| `event.created` | Un événement du calendrier est ajouté |
| `event.updated` | Un événement du calendrier est modifié |
| `event.destroyed` | Un événement du calendrier est supprimé |
| `registration.created` | Quelqu'un s'inscrit à un événement (la charge contient les `members` de l'inscription) |
| `registration.cancelled` | Une inscription est annulée par le membre ou par le personnel ; se déclenche une fois par inscription, et non de nouveau lorsqu'une inscription annulée est rétablie |
| `list.member.added` | Une personne rejoint une liste de personnes enregistrée (la charge contient `listName` et `personName`) |
| `list.member.removed` | Une personne quitte une liste de personnes enregistrée |

## Format de la charge {#payload-format}

Chaque livraison est une requête HTTP `POST` avec un corps JSON et ces en-têtes :

| En-tête | Description |
|---|---|
| `Content-Type` | Toujours `application/json` |
| `X-B1-Event` | Le nom de l'événement, par exemple `person.created` |
| `X-B1-Delivery-Id` | Identifiant unique de cette tentative de livraison — à utiliser pour dédoublonner |
| `X-B1-Signature` | Signature HMAC-SHA256 du corps brut (voir ci-dessous) |
| `X-B1-Timestamp` | Secondes Unix epoch au moment de l'envoi de la requête |
| `User-Agent` | `B1-Webhooks/1.0` |

Le corps enveloppe la ressource modifiée dans une petite enveloppe :

```json
{
  "event": "person.created",
  "churchId": "AbC123XyZ90",
  "occurredAt": "2026-05-17T14:32:08.114Z",
  "data": {
    "id": "Pq7Rs2Tu4Vw",
    "churchId": "AbC123XyZ90",
    "name": { "display": "Jordan Rivera", "first": "Jordan", "last": "Rivera" },
    "contactInfo": { "email": "jordan@example.com" }
  }
}
```

Pour les événements `*.destroyed`, `data` ne contient que l'`id` et le `churchId` de l'enregistrement supprimé. `person.destroyed` contient aussi le `email` de la personne supprimée lorsqu'elle en avait un.

Les événements dont la charge utile fait référence à d'autres enregistrements par identifiant contiennent aussi des noms lisibles, recherchés au moment où l'événement se déclenche : `personName` et `groupName` sur les événements d'appartenance à un groupe, `personName` sur les événements de présence, de don, de don récurrent et d'appartenance à une liste, `groupName` sur `session.created`, et `formName` (plus `personName` lorsque la soumission est liée à une personne) sur `form.submission.created`. Partout où `personName` est ajouté, `personEmail` l'est aussi lorsque la personne a une adresse courriel au dossier. `form.submission.created` contient aussi `submitterName`, le nom (ou, à défaut, le courriel) saisi dans le formulaire.

## Types de connecteurs {#connector-types}

Le format de livraison par défaut est l'enveloppe JSON ci-dessus — `connectorType: "standard"`. Pour [Slack et Discord](/docs/b1-admin/integrations/slack-discord), le même moteur de webhooks publie plutôt un message au format de clavardage que ces services acceptent directement :

| `connectorType` | Corps envoyé | Utiliser lorsque |
|---|---|---|
| `"standard"` (par défaut) | Enveloppe `{event, churchId, occurredAt, data}`, signée | Vous écrivez votre propre intégration, ou vous pointez vers Zapier ou un serveur personnalisé |
| `"slack"` | `{ "text": "💝 New donation: $50.00 from Jordan Rivera" }` | Vous publiez directement vers une URL de webhook entrant Slack |
| `"discord"` | `{ "content": "💝 New donation: $50.00 from Jordan Rivera" }` | Vous publiez directement vers une URL de webhook de canal Discord |
| `"mailchimp"` | Sans objet — le connecteur appelle lui-même l'API de Mailchimp | Vous voulez une [synchronisation d'audience](/docs/b1-admin/integrations/services/mailchimp) sans URL à héberger |

Le type de connecteur se définit dans la liste déroulante **Connector Type** de l'éditeur de webhook, ou via `connectorType` dans le corps de `POST /membership/webhooks`. L'en-tête `X-B1-Signature` est tout de même envoyé pour les livraisons Slack et Discord (qui l'ignorent sans conséquence) ; ainsi, repasser ensuite un webhook en `standard` ne nécessite aucune nouvelle signature.

Slack et Discord ne sont que des reformatages du corps — le moteur envoie toujours la requête à l'URL fournie par l'église. `mailchimp` est le premier connecteur qui gère lui-même son échange HTTP : pour chaque événement, il émet des requêtes authentifiées d'ajout/mise à jour, d'archivage et d'étiquetage vers l'API de Mailchimp (`MailchimpConnector.deliver`), et ses identifiants (`{apiKey, audienceId}`) sont stockés chiffrés en AES dans `webhooks.connectorConfig`, en écriture seule via l'API. Les webhooks Mailchimp n'acceptent que les événements de personne, d'appartenance à un groupe et de liste ; la route de sauvegarde vérifie la clé et l'audience auprès de Mailchimp avant d'accepter. Les lignes de livraison enregistrent l'enveloppe standard, de sorte que le journal de livraison montre ce que B1 a vu à côté de la réponse de Mailchimp. Les situations sans correspondance (personne sans courriel, événement sans correspondance) se terminent comme réussies avec un corps de réponse `Skipped:` plutôt que de consommer des relances.

## Livraisons de test {#test-deliveries}

Chaque éditeur de webhook comporte un bouton **Send Test Event** — l'appel API correspondant est `POST /membership/webhooks/:id/test`. La route de test construit une charge synthétique pour le premier événement abonné (ou pour l'événement abonné nommé dans un champ facultatif `event` du corps de la requête), la transmet de façon synchrone par le véritable chemin de livraison signée (et par `formatForConnector` pour Slack et Discord), puis renvoie la ligne de livraison obtenue, y compris `responseStatus` et `responseBody`. Utilisez-la pour confirmer la connectivité et la gestion de la signature avant d'activer l'intégration pour de bon. Pour les webhooks `mailchimp`, le test vérifie plutôt les identifiants enregistrés auprès de l'API de Mailchimp (un événement synthétique écrirait un faux abonné dans la vraie audience de l'église) et renvoie un résultat de forme livraison sans créer de ligne.

## Vérification des signatures {#verifying-signatures}

Vérifiez toujours `X-B1-Signature` avant de faire confiance à une charge. La signature est `sha256=` suivi du HMAC-SHA256 en hexadécimal du **corps brut de la requête**, calculé avec votre secret de signature. Calculez-la sur les octets reçus — ne resérialisez pas le JSON analysé.

**Node.js**

```js
const crypto = require("crypto");

function isValid(rawBody, signatureHeader, secret) {
  const expected = "sha256=" + crypto.createHmac("sha256", secret).update(rawBody, "utf8").digest("hex");
  const a = Buffer.from(expected);
  const b = Buffer.from(signatureHeader || "");
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

**Python**

```python
import hashlib, hmac

def is_valid(raw_body: bytes, signature_header: str, secret: str) -> bool:
    expected = "sha256=" + hmac.new(secret.encode(), raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature_header or "")
```

**PHP**

```php
function isValid(string $rawBody, string $signatureHeader, string $secret): bool {
    $expected = "sha256=" . hash_hmac("sha256", $rawBody, $secret);
    return hash_equals($expected, $signatureHeader ?? "");
}
```

Rejetez toute requête dont la signature ne correspond pas. Vous pouvez aussi rejeter les requêtes dont `X-B1-Timestamp` date de plus de quelques minutes, afin de limiter les fenêtres de rejeu.

## Prise en charge du SDK {#sdk-support}

Pour Node.js, `@churchapps/integration-sdk` fournit un vérificateur typé et un middleware Express qui gère pour vous la capture du corps brut, la vérification de la signature et l'analyse de l'enveloppe :

```ts
import express from "express";
import { b1WebhookMiddleware } from "@churchapps/integration-sdk";

const app = express();
// Capture the raw body before JSON parsing — required so the signature still verifies.
app.use(express.json({ verify: (req, _res, buf) => { (req as any).rawBody = buf; } }));

app.post("/webhooks/b1", b1WebhookMiddleware({ secret: process.env.B1_WEBHOOK_SECRET! }), (req, res) => {
  const env = req.b1Webhook!;
  switch (env.event) {
    case "donation.created": console.log("new gift", env.data.amount); break;
  }
  res.sendStatus(200);
});
```

Le SDK expose aussi `WebhookVerifier.verify(secret, rawBody, signatureHeader)` pour les environnements d'exécution autres qu'Express (fonctions sans serveur, Fastify, etc.). Consultez le paquet sur npm.

## Livraison et relances {#delivery-and-retries}

Votre point de terminaison doit répondre avec un statut `2xx` le plus rapidement possible — idéalement après avoir seulement mis le travail en file d'attente, et non après l'avoir traité. Toute réponse autre que `2xx`, tout échec de connexion, ou toute réponse plus lente que **10 secondes** compte comme une livraison échouée.

Les livraisons échouées sont retentées avec backoff exponentiel — **16 tentatives sur environ 11 jours**. L'intervalle passe de 1 minute, à des heures, puis à une journée, puis à un écart de 2 jours et enfin de 3 jours avant la dernière tentative (le calendrier de `WebhookRetryPolicy.ts` totalise environ 11 jours). Après la 16e tentative échouée, la livraison est marquée `exhausted` et abandonnée.

La livraison est **au moins une fois** : une livraison peut arriver plus d'une fois (par exemple, si votre point de terminaison réussit mais que la réponse est perdue). Utilisez l'en-tête `X-B1-Delivery-Id` pour dédoublonner — traitez chaque identifiant une seule fois et considérez les répétitions comme sans effet.

### Désactivation automatique {#auto-disabling}

Si un webhook produit **trois livraisons `exhausted` consécutives**, B1 le désactive automatiquement. Corrigez votre point de terminaison, puis réactivez le webhook dans B1Admin (ou via `POST /membership/webhooks` avec `"active": true`).

## Inspection et renvoi {#inspecting-and-redelivering}

L'éditeur de webhook dans B1Admin affiche un tableau **Recent Deliveries** — événement, statut, nombre de tentatives, code de réponse et horodatage. Sélectionner une ligne révèle la charge complète envoyée et la réponse reçue.

Utilisez **Redeliver** pour remettre en file d'attente une livraison passée avec sa charge d'origine — utile après avoir corrigé un bogue dans votre point de terminaison, ou pour rattraper les événements que votre point de terminaison a manqués pendant qu'il était hors ligne.

## Exigences relatives aux URL {#url-requirements}

Comme les URL des webhooks sont fournies par l'église, B1 applique des protections contre la falsification de requêtes côté serveur (SSRF). Une URL de webhook est rejetée — à l'enregistrement, et revérifiée avant chaque livraison — si elle :

- n'utilise pas **`https`**
- pointe vers `localhost`, un nom d'hôte `.local` / `.internal`, ou
- se résout en une adresse IP **privée, de bouclage, de liaison locale ou de métadonnées cloud**

Votre point de terminaison doit être un service HTTPS accessible publiquement.
