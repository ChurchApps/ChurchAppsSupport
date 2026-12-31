---
title: "Points de terminaison de messagerie"
description: "Référence des points de terminaison de l'API de messagerie ChurchApps : conversations, règles d'accès aux notes, notifications, rappels, notifications push web, messages texte, modèles de courriel et appareils."
---

# Points de terminaison de messagerie

<div class="article-intro">

Le module Messagerie gère les conversations en temps réel, les messages de discussion, les notifications push (mobiles et web push du navigateur), les rappels programmés, la livraison de SMS et de courriels, les connexions WebSocket, la messagerie privée, l'enregistrement des appareils et les fournisseurs de messages texte. Il fournit la couche de communication utilisée par toutes les applications ChurchApps, à la fois pour le chat des diffusions en direct et pour les notifications asynchrones.

</div>

**Chemin de base :** `/messaging`

## Conversations {#conversations}

Chemin de base : `/messaging/conversations`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | Charge des conversations par identifiants séparés par des virgules, avec les premiers et derniers messages |
| GET | `/messages/:contentType/:contentId` | JWT | — | Charge les conversations d'un contenu avec des messages paginés (`?page=&limit=`) |
| GET | `/posts` | JWT | — | Obtenir les conversations de type publication des groupes de l'utilisateur courant. Les fils de messages privés ne sont jamais inclus |
| GET | `/posts/group/:groupId` | JWT | — | Récupère les conversations de type publication d'un groupe précis |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | Nombre de messages des discussions de demandes d'événement : une ligne `{ eventId, postCount }` par demande qui a un fil. Jusqu'à 200 identifiants d'événement séparés par des virgules. Le personnel du calendrier (Content Edit ou Calendars Admin) obtient tous les identifiants ; les autres seulement pour les demandes qu'ils ont faites |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | Notes les plus récentes de tous les enregistrements pour la page Notes de B1 Admin. `section` vaut `people`, `groups`, `events` ou `workflows` (400 sinon) ; `limit` vaut 25 par défaut (max 100) ; `before` est le curseur de la page précédente. Chaque note respecte encore la règle de son propre type (People Edit / permission des notes confidentielles, responsables du groupe, lecteurs de l'événement, lecteurs de la fiche de processus), de sorte que les appelants ne voient que les notes qu'ils pourraient ouvrir. Le texte des notes est tronqué à 300 caractères |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | Récupère ou crée la conversation courante d'un contenu (déchiffre automatiquement contentId) |
| GET | `/:churchId/:contentType/:contentId` | Public | — | Charge les conversations selon le type et l'identifiant du contenu |
| GET | `/:churchId/:id` | Public | — | Charge une conversation unique par identifiant |
| POST | `/` | JWT | — | Crée ou met à jour des conversations (par lot). Pour en démarrer une avec un `groupId`, l'appelant doit appartenir à ce groupe ou avoir `content.edit` |
| POST | `/start` | JWT | — | Démarre une nouvelle conversation avec un premier message de commentaire. Mêmes règles que `POST /` |
| POST | `/ensure` | JWT | — | Obtient ou crée le salon de discussion public du direct pour l'église de l'appelant. Corps : `{ contentType, contentId }`, où `contentType` doit valoir `streamingLive`. Renvoie la conversation courante pour ce `contentId`, en la créant (publique, publications anonymes autorisées) s'il n'y en a pas. `401` sans utilisateur connecté, pour tout autre `contentType`, ou lorsque `contentId` manque |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | Supprime une conversation |

### Contrôle d'accès aux messages privés {#private-message-access-control}

Les conversations avec `contentType: "privateMessage"` ne peuvent être lues et publiées que par les deux personnes qui y participent. Aucune autorisation n'accorde l'accès, y compris `content.edit` : le personnel ne peut lire, modifier ni supprimer un message privé ou son fil par aucune route de cette page. Ces appels renvoient `401`, et les routes qui renvoient des listes excluent les fils privés. `GET /current/:churchId/privateMessage/:contentId` renvoie toujours `401` ; ouvrez plutôt un fil par son identifiant de conversation.

### Contrôle d'accès aux notes de personne {#person-notes-access-control}

Les conversations de `contentType: "person"` (l'onglet Notes d'une fiche de personne) ou de `contentType: "personConfidential"` (la section Notes confidentielles) sont protégées sur chaque chemin de lecture et d'écriture, y compris sur les routes publiques ci-dessus, qui renvoient `401` pour ces types de contenu. `person` exige l'autorisation **People / Edit** de MembershipApi ; `personConfidential` exige **People / View Confidential Notes**. Pour les clés API à portée limitée, `people:write` couvre les deux actions (l'utilisateur de la clé doit toujours détenir l'autorisation de rôle sous-jacente).

### Contrôle d'accès aux notes de groupe et d'événement {#group-and-event-notes-access-control}

Deux autres types de notes sont protégés de la même façon, sur chaque chemin de lecture et d'écriture (y compris les routes publiques ci-dessus), et ne sont jamais ouverts à la publication anonyme :

- **`groupNote`** (`contentId` = identifiant du groupe) -- le fil **Notes du responsable** d'un groupe. Seuls les responsables de ce groupe (`leaderGroupIds` dans le JWT) peuvent lire ou publier. Aucune autorisation du personnel n'accorde l'accès, y compris `content.edit` et les autorisations d'appartenance aux groupes.
- **`eventNote`** (`contentId` = identifiant de l'événement) -- les notes d'un événement du calendrier. Le personnel disposant de `content.edit` ou de **Calendars / Admin** peut toujours lire et publier. Sinon, l'accès suit le `notesViewRole` (lecture) et le `notesPostRole` (publication) de l'événement : `staff` (valeur par défaut, utilisée lorsque le champ vaut `null`) n'autorise personne d'autre, `leaders` autorise les responsables du groupe de l'événement, et `members` autorise les membres et responsables du groupe de l'événement. Un événement sans `groupId` est réservé au personnel.

### Contrôle d'accès aux notes des fiches de processus {#workflow-card-notes-access-control}

Les conversations de `contentType: "workflowCard"` (les notes d'une fiche de processus, où `contentId` est l'identifiant de la tâche de la fiche) ne sont lisibles et modifiables que par une personne pouvant ouvrir cette fiche : un utilisateur disposant de l'autorisation DoingApi **Tasks / View**, ou la personne ou le groupe auquel la fiche est assignée, créée ou qui la concerne. Tous les autres reçoivent `401` sur chaque chemin de lecture, y compris les routes publiques ci-dessus. La conversation d'une fiche est rattachée via la fiche elle-même avec `POST /doing/tasks/:id/conversation` (corps `{ "conversationId": "..." }` ; la première conversation rattachée l'emporte), que peuvent appeler les éditeurs de la fiche et son assigné.

### Exemple : démarrer une conversation {#example-start-a-conversation}

```
POST /messaging/conversations/start
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "comment": "Welcome to this week's discussion thread!"
}
```

```json
{
  "id": "conv-456",
  "churchId": "church-789",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "dateCreated": "2026-02-17T10:00:00.000Z",
  "visibility": "public",
  "allowAnonymousPosts": false,
  "groupId": "group-123"
}
```

## Messages {#messages}

Chemin de base : `/messaging/messages`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | Charge tous les messages d'une conversation |
| GET | `/catchup/:churchId/:conversationId` | Public | — | Charge tous les messages d'une conversation (rattrapage public pour le chat en direct) |
| GET | `/:churchId/:id` | Public | — | Charge un message unique par identifiant |
| POST | `/` | JWT | — | Enregistre des messages (par lot). Envoie des mises à jour en temps réel et déclenche des notifications. Un nouveau message est toujours enregistré au nom de la personne connectée, quel que soit le `personId` envoyé. La modification d'un message existant exige d'en être l'auteur ou de détenir `content.edit` (auteur uniquement pour un message privé) ; son auteur et sa conversation ne peuvent pas être modifiés. `404` lorsque le message est introuvable |
| POST | `/send` | Public | — | Envoie des messages (par lot, public). Envoie des mises à jour en temps réel via WebSocket et déclenche des notifications |
| POST | `/setCallout` | JWT | — | (ancien) Diffuse un message d'encadré en temps réel. Aucun client actif ; le chat des diffusions en direct n'affiche plus les encadrés |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | Démarrer une pièce jointe de discussion. Corps : `{ conversationId, fileName, mimeType, size }`. Un PDF, JPG ou PNG d'au plus 10 Mo, uniquement dans les conversations `group`, `groupAnnouncement` et `privateMessage`, et uniquement lorsque l'église a connecté Google Drive, Dropbox ou OneDrive. Renvoie `{ upload, uploadToken, fileName }` ; le navigateur envoie le fichier à `upload`. `400` avec `unsupported_file_type`, `file_too_large`, `storage_not_connected` ou `storage_provider_error` ; `401` lorsque l'appelant ne peut pas publier là ; `429` après 60 envois en une heure |
| POST | `/attachments` | JWT | Can post to the conversation | Enregistrer le fichier téléversé. Corps : `{ conversationId, uploadToken, fileName }`. La taille et les premiers octets sont vérifiés, et un fichier invalide est supprimé (`400` `invalid_file`). Renvoie `{ id, fileName, fileType, size }`. Placez un lien vers `/mobile/attachment/{id}` sur le site B1 de l'église dans le `content` du message |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | Obtenir `{ url, fileName, fileType }` pour ouvrir une pièce jointe. Les liens Dropbox et OneDrive sont de courte durée. `401` lorsque l'appelant ne peut pas lire la conversation ; `404` lorsque le fichier n'existe plus |
| POST | `/:messageId/reactions` | JWT | Conversation participant | Bascule une réaction emoji pour l'utilisateur courant. Corps : `{ emoji }`. Ajoute la réaction, ou la retire lorsque l'appelant a déjà réagi avec cet emoji, et diffuse un événement `reaction` à la conversation. Renvoie `{ messageId, emoji, added }`. Autorisé pour les membres d'un groupe dans les fils de leur groupe (y compris ceux où ils ne peuvent pas publier), les deux personnes d'un message privé, les animateurs disposant de `chat.host` dans le chat d'animation, toute personne pouvant publier sur cette note ou ouvrir cette fiche de processus ou cette tâche, tout utilisateur connecté de l'église dans un salon de diffusion en direct public, et le personnel disposant de `content.edit` partout sauf pour les messages privés ; sinon `401`. `400` sans `emoji` ; `404` lorsque le message ou sa conversation n'est pas trouvé |
| DELETE | `/:id` | JWT | Author or moderator | Supprime un message et diffuse la suppression en temps réel. `404` lorsque le message n'est pas trouvé ; `401` lorsque l'appelant n'en est ni l'auteur ni autorisé à le modérer. Voir [Modération des messages](#message-moderation) |

### Modération des messages {#message-moderation}

La suppression d'un message est autorisée pour :

- l'auteur du message ;
- le personnel disposant de `content.edit` (partout dans l'église, sauf pour les messages privés) ;
- les **responsables de groupe**, pour les conversations de `contentType` `group` ou `groupAnnouncement` dont le `contentId` est un groupe qu'ils dirigent (`leaderGroupIds` dans le JWT).

Les discussions de demandes d'événement (`contentType` `eventRequest`, `contentId` l'identifiant de l'événement) ne sont lues et écrites que par le personnel du calendrier (Content Edit ou Calendars Admin) et par la personne qui a demandé l'événement. Elles sont séparées des notes internes de l'événement (`eventNote`). Le demandeur ne peut supprimer que ses propres messages ; le personnel du calendrier peut supprimer n'importe quel message du fil.

Les conversations de notes de personne (`person` / `personConfidential`) ne sont jamais modérées par les responsables — elles utilisent les autorisations de notes (`people.edit`, `people.viewConfidentialNotes`).

Les responsables ne peuvent que supprimer, sans modifier : réécrire le message d'un autre membre reste réservé à l'auteur et au personnel disposant de `content.edit`.

### Exemple : envoyer un message {#example-send-a-message}

```
POST /messaging/messages/send

[
  {
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

```json
[
  {
    "id": "msg-001",
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "timeSent": "2026-02-17T10:05:00.000Z",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

## Messages privés {#private-messages}

Chemin de base : `/messaging/privatemessages`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Charge tous les messages privés de l'utilisateur courant (inclut le dernier message de chaque conversation, marque tout comme lu) |
| GET | `/existing/:personId` | JWT | — | Trouve une conversation privée existante avec une personne précise |
| GET | `/:id` | JWT | — | Charge un message privé par identifiant (efface la notification s'il est adressé à l'utilisateur courant) |
| POST | `/` | JWT | — | Envoie des messages privés (par lot). Déclenche une notification push au destinataire |
| DELETE | `/:id` | JWT | Sender or recipient | Supprime un enregistrement de message privé (la ligne qui relie les deux personnes à leur conversation). Seuls ses deux participants peuvent l'appeler. Renvoie `{ success: true }`. `404` lorsqu'il n'est pas trouvé ; `401` pour toute autre personne |

## Notifications {#notifications}

Chemin de base : `/messaging/notifications`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/unreadCount` | JWT | — | Récupère le nombre de notifications non lues de l'utilisateur courant |
| GET | `/my` | JWT | — | Charge toutes les notifications de l'utilisateur courant (marque tout comme lu) |
| GET | `/:churchId/person/:personId` | JWT | — | Charge les notifications d'une personne précise |
| GET | `/:churchId/:id` | JWT | — | Charge une notification par identifiant |
| POST | `/` | JWT | — | Crée ou met à jour des notifications (par lot) |
| POST | `/create` | JWT | `messaging.admin` | Crée des notifications pour plusieurs personnes. Corps : `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | Marque toutes les notifications d'une personne comme lues |
| POST | `/sendTest` | JWT | — | Envoie une notification push de test. Corps : `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | Crée une notification pour une personne de l'église de l'appelant. Corps : `{ personId, contentType, contentId, message }`. L'appelant est enregistré comme la personne ayant déclenché la notification. Un `churchId` ou un `triggeredByPersonId` dans le corps n'est pas lu |
| DELETE | `/my` | JWT | — | Supprime toutes les notifications de l'utilisateur courant. Les entrées masquées qui suivent les messages privés non lus sont conservées |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | Supprime une notification |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | Compte le nombre de membres d'un groupe qu'un envoi push atteindrait |
| GET | `/churchPreview` | JWT | `content.edit` | Compte le nombre de personnes qu'un envoi push à tous les utilisateurs de l'application atteindrait |
| POST | `/group/send` | JWT | `groupMembers.edit` | Envoie immédiatement un push aux membres d'un groupe |

### Exemple : créer des notifications {#example-create-notifications}

```
POST /messaging/notifications/create
Authorization: Bearer <token>

{
  "peopleIds": ["person-123", "person-456"],
  "contentType": "group",
  "contentId": "group-789",
  "message": "New event posted in your group",
  "link": "/groups/group-789"
}
```

## Notifications programmées {#scheduled-notifications}

Chemin de base : `/messaging/scheduledNotifications`

Pushes programmés à l'avance. `audience` vaut `church` (tous les utilisateurs de l'application ; exige `content.edit`) ou `group` (exige `groupMembers.edit` et un `groupId`). Le titre est limité à 80 caractères et le message à 240. Une ligne échue est envoyée par le minuteur d'une minute.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | Liste les notifications programmées et récentes de l'église |
| POST | `/` | JWT | per audience | Crée une notification programmée, ou la met à jour lorsque `id` est défini. Corps : `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`. La mise à jour d'une notification qui n'est plus en attente renvoie 409 |
| POST | `/:id/sendNow` | JWT | per audience | Envoie maintenant une notification en attente. Renvoie 409 si elle a déjà été envoyée, annulée ou est en cours d'envoi |
| DELETE | `/:id` | JWT | per audience | Annule une notification en attente, ou retire de la liste une notification envoyée, en échec ou annulée. Renvoie 409 pendant son envoi |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | Supprime toutes les notifications envoyées, en échec et annulées pour les audiences auxquelles l'utilisateur peut envoyer. Renvoie `{ deleted }` |

## Rappels {#reminders}

Chemin de base : `/messaging/reminders`

Les définitions de rappel indiquent au moteur de rappels quand notifier les personnes rattachées à une entité. `entityType` vaut `event`, `plan` ou `task` ; toute autre valeur renvoie `400`. Une définition appartient soit à une seule entité (`/:entityType/:entityId`), soit à une portée dont toutes les entités héritent (`/scope/:entityType/:scopeId`, utilisée pour les rappels de service par type de plan). Enregistrer une définition annule ses envois en attente qui sont encore dans le futur et en programme de nouveaux immédiatement. Voir [Architecture des notifications et rappels](../../architecture/notifications.md) pour le moteur, les canaux de livraison et les règles de préférences.

Corps de la définition : `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`. `offsets` sont des minutes avant l'envoi (un tableau ou une chaîne séparée par des virgules, par exemple `1440,60` ; 1440 par défaut), et chaque heure d'envoi correspond à la date de l'occurrence à `sendLocalTime` (`HH:MM` ou `HH:MM:SS`, 9 h 00 par défaut) moins le décalage. `timeZone` est un fuseau IANA et revient à celui de l'église en cas d'absence. `channels` est un tableau ou une liste séparée par des virgules parmi `push`, `email`, `in_app` et `sms`. `enabled` vaut `true` par défaut.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | Liste les définitions de rappel enregistrées pour une entité |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Liste les définitions enregistrées pour une portée |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | Prévisualise un rappel d'événement avant de l'enregistrer : `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`. `scope` vaut `registrants` ou `group` ; `unlinkedAttendeeCount` compte les participants inscrits sans fiche de personne (portée des inscrits uniquement), et `nextFires` liste jusqu'à cinq heures d'envoi (ISO) pour les occurrences des 14 prochains jours. Valeurs par défaut : `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00`, fuseau horaire de l'église. Un événement inconnu renvoie des compteurs à zéro avec `scope: "none"` |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | Les 50 occurrences de rappel les plus récentes de l'église (en attente, envoyées, annulées ou en échec), la plus récente en premier |
| GET | `/mute?entityType=` | JWT | — | Les sourdines propres à l'utilisateur courant, par entité, éventuellement restreintes à un `entityType` (par exemple `group`). `[]` lorsque l'utilisateur n'est pas lié à une personne |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | Crée ou met à jour la définition de rappel de l'entité (la définition existante est remplacée). Ajouter le canal `sms` à une définition qui n'envoie pas encore de textos exige aussi `texting.send`, sinon `401`. Renvoie la définition enregistrée |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Crée ou met à jour une définition au niveau de la portée. Une portée contient un rappel et, à côté, au plus une alerte d'écarts de responsables (`recipientMode: "leaderGaps"`) ; le `recipientMode` du corps détermine lequel des deux est enregistré. Même règle `texting.send` pour l'ajout de `sms` |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | Envoie immédiatement le rappel enregistré de l'entité à ses destinataires, par les canaux de la définition. La définition doit être enregistrée et activée (`400` sinon), et lorsque ses canaux incluent `sms`, l'appelant doit aussi détenir `texting.send` (`401`). Les envois programmés restent en place et partiront quand même. Les courriels envoyés ainsi comptent dans la limite d'envoi de courriels de l'église. Renvoie `{ sent, textsSent, textsSkipped }` : `sent` est le nombre de destinataires notifiés, et `textsSkipped` compte les destinataires qui n'ont pas reçu de texto, par exemple parce qu'ils n'ont pas activé les rappels par texto, se sont désabonnés, n'ont pas de téléphone mobile, ou que l'église n'a pas de fournisseur de messagerie texte. Les définitions au niveau de la portée ne peuvent pas être envoyées ainsi |
| POST | `/mute` | JWT | — | Définit le niveau de notification de l'utilisateur courant pour une entité. Corps : `{ entityType, entityId, level? }`, où `level` vaut `all` (par défaut), `mentions` ou `muted`. Enregistrer à nouveau pour la même entité met le niveau à jour. `400` lorsque `entityType` ou `entityId` manque |
| DELETE | `/:defId` | JWT | `content.edit` | Supprime une définition et annule ses occurrences en attente. `404` lorsqu'elle n'est pas trouvée |

## Préférences de notification {#notification-preferences}

Chemin de base : `/messaging/notificationpreferences`

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/categories` | JWT | — | Liste les catégories de notification avec leurs canaux par défaut et autorisés |
| GET | `/my` | JWT | — | Charge les préférences de notification de l'utilisateur courant (crée les valeurs par défaut s'il n'en existe aucune) |
| POST | `/` | JWT | — | Enregistre les préférences de l'utilisateur courant. Corps : l'un quelconque de `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay`, plus `overrides: [{ categoryKey, channel, optedIn }]` facultatif (le canal peut être `push`, `email`, `in_app` ou `sms` ; les catégories verrouillées sont ignorées). `allowSms` est l'accord du membre pour les rappels par texto. Le corps au format tableau de lignes (ancien format) est toujours accepté |
| GET | `/person/:personId/sms` | JWT | `texting.send` | Lit l'accord de rappels par texto d'une personne : `{ allowSms }` (`false` lorsque la personne n'a pas de préférences enregistrées) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | Définit l'accord de rappels par texto d'une personne en son nom. Corps : `{ allowSms }`. Seul `allowSms` change ; une ligne de préférences est créée si la personne n'en a pas. Renvoie `{ allowSms }` |

## Connexions {#connections}

Chemin de base : `/messaging/connections`

Gère les connexions WebSocket/temps réel pour le chat, les conversations de groupe, les messages privés et les diffusions en direct. Voir [Architecture temps réel](../../realtime.md) pour le protocole de bout en bout.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | Charge toutes les connexions d'une conversation |
| POST | `/` | Public | — | Enregistre des connexions (par lot). Déclenche une diffusion de présence sur la conversation. Éléments du corps : `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | Met à jour le nom affiché d'une connexion via son identifiant de socket. Corps : `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | Retire une connexion d'une conversation. Déclenche une diffusion de présence |

## Appareils {#devices}

Chemin de base : `/messaging/devices`

Gère l'enregistrement des appareils pour les notifications push et le jumelage de contenu (par ex. l'application Lessons sur les écrans de télévision).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/enroll` | JWT | — | Inscrit ou met à jour un appareil (enregistrement push mobile). Correspond par jeton FCM ou identifiant d'appareil |
| POST | `/enrollAnon` | Public | — | Inscrit un appareil anonyme et génère un code de jumelage à 4 caractères |
| POST | `/` | Public | — | Enregistre des appareils (par lot) |
| GET | `/pair/:pairingCode` | JWT | — | Jumelle un appareil à l'aide de son code de jumelage. `?contentType=&contentId=` facultatif pour assigner un contenu |
| GET | `/status/:deviceId` | Public | — | Vérifie l'état de jumelage d'un appareil |
| GET | `/:churchId` | JWT | — | Charge tous les appareils d'une église |
| GET | `/:churchId/person/:personId` | JWT | — | Charge tous les appareils d'une personne |
| GET | `/:churchId/:id` | JWT | — | Charge un appareil par identifiant |
| DELETE | `/:churchId/:id` | JWT | — | Supprime un appareil |

### Exemple : inscrire un appareil {#example-enroll-a-device}

```
POST /messaging/devices/enroll
Authorization: Bearer <token>

{
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "deviceInfo": "iOS 17, iPhone 15"
}
```

```json
{
  "id": "device-001",
  "churchId": "church-789",
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "registrationDate": "2026-02-17T10:00:00.000Z",
  "lastActiveDate": "2026-02-17T10:00:00.000Z"
}
```

## Contenus des appareils {#device-contents}

Chemin de base : `/messaging/devicecontents`

Gère les assignations de contenu pour les appareils jumelés (par ex. la leçon affichée sur un téléviseur).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | Charge les assignations de contenu d'un appareil |
| POST | `/` | JWT | — | Enregistre les assignations de contenu d'appareils (par lot) |
| DELETE | `/:id` | JWT | — | Supprime une assignation de contenu d'appareil |

## Web push {#web-push}

Chemin de base : `/messaging/webpush`

Abonnements push du navigateur (Web Push W3C avec clés VAPID). Un abonnement est enregistré comme un appareil, à côté des inscriptions push mobiles. Voir [Notifications push web](../../web-push.md) pour les clés, l'aide côté client et la gestion du service worker.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }` : la clé publique VAPID du serveur (`""` si aucune n'est définie) et indication de la configuration du web push, c'est-à-dire la présence des deux clés VAPID |
| POST | `/subscribe` | JWT | — | Enregistre l'abonnement navigateur de l'utilisateur courant. Corps : `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }` ; `endpoint` doit être une URL `https` sur un hôte public et `appName` vaut `B1AppPwa` par défaut. Met à jour l'appareil de l'église qui détient déjà cet abonnement ou ce point de terminaison (sinon en crée un), le rattache à l'appelant, et supprime les autres lignes d'appareils de l'église pour le même point de terminaison. Renvoie `{ success: true, id }` ; un corps invalide renvoie `200` avec `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | Supprime chaque ligne d'appareil portant un point de terminaison d'abonnement, dans n'importe quelle église. Corps : `{ endpoint }`, une URL `https` d'au moins 40 caractères (sinon `{ success: false }`). Aucune connexion n'est requise ; la connaissance de l'URL du point de terminaison est la seule vérification. Renvoie `{ success: true }` |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | Supprime un abonnement par l'ID de son appareil. Renvoie `{ success: true }`. `401` lorsque l'appareil n'appartient pas à l'appelant ou n'existe pas |

## Messages texte {#texting}

Chemin de base : `/messaging/texting`

Gère les fournisseurs de SMS et WhatsApp, l'envoi de messages texte de groupe et le suivi des livraisons.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | Charge les fournisseurs de messages texte de l'église (les identifiants sont masqués) |
| GET | `/status` | JWT | — | `{ enabled, channel }` — indique si l'église a un fournisseur de messages texte activé, et si ses textos partent en `sms` ou en `whatsapp`. Tout utilisateur connecté de l'église ; sert à n'afficher les options **Texto** que lorsque des textos peuvent être envoyés |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` — l'URL du webhook entrant (STOP) de l'église à coller chez le fournisseur, et le jeton de vérification que Meta demande pour WhatsApp |
| GET | `/inbound/:churchId/:token` | Public | — | Vérification du webhook par Meta pour WhatsApp. Renvoie `hub.challenge` en texte brut lorsque le jeton du chemin et `hub.verify_token` correspondent tous deux à l'église, sinon `403` |
| POST | `/inbound/:churchId/:token` | Public | — | Webhook de messages entrants du fournisseur. `token` est un HMAC de l'identifiant de l'église (`401` lorsqu'il ne correspond pas). Une réponse qui est exactement un mot d'arrêt (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`) marque chaque personne ayant ce numéro de mobile comme `smsOptedOut` et désactive son `allowSms`, en renvoyant `{ optedOut: <count> }`. Une réponse `START` ou `UNSTOP` efface `smsOptedOut` pour ces personnes et renvoie `{ optedIn: <count> }` ; elle ne réactive pas `allowSms`. Toute autre réponse renvoie `{ optedOut: 0 }`. Un webhook WhatsApp (`object: "whatsapp_business_account"`) peut contenir plusieurs réponses et échecs de livraison à la fois, et renvoie `{ optedOut, optedIn, failed }` |
| GET | `/whatsapp/number` | JWT | `texting.send` | Le numéro WhatsApp de l'église tel que Meta le signale : `{ displayNumber, verifiedName, status }`, où `status` vaut `CONNECTED` une fois enregistré. `{ error: "number_unavailable" }` lorsque Meta est injoignable. `400` lorsque le fournisseur de l'église n'est pas WhatsApp |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | Enregistre le numéro auprès de Meta pour qu'il puisse envoyer. Corps : `{ pin }` (6 chiffres ; non enregistré). Renvoie `{ success: true }`, ou `400` avec le message de Meta. Ne pas réessayer automatiquement : Meta autorise 10 tentatives en 72 heures |
| GET | `/whatsapp/templates` | JWT | `texting.send` | Les modèles WhatsApp de l'église : `{ templates, starters, languages }`. `starters` sont les modèles généraux que B1 peut soumettre. Lorsque Meta est injoignable, `templates` est vide et `error` vaut `templates_unavailable`. `400` lorsque le fournisseur de l'église n'est pas WhatsApp |
| POST | `/whatsapp/templates` | JWT | `texting.send` | Soumet un modèle général à Meta pour examen et abonne l'application aux webhooks du compte. Corps : `{ starter, language }`, où `starter` vaut `notice` ou `announcement` et `language` vaut `en`, `fr`, `pt_PT` ou `sw`. Renvoie `{ status }`, plus `webhookError` lorsque le modèle a été accepté mais que l'abonnement a échoué. `400` avec le message de Meta lorsque le modèle est refusé |
| GET | `/credits` | JWT | — | Statut des crédits de messages texte de l'église. Aucun fournisseur de messages texte activé : `{ configured: false, supported: false }`. Un fournisseur autre que MinistryStuff : `{ configured: true, supported: false }`. MinistryStuff : `{ configured: true, supported: true }` plus les champs de crédits que ce service renvoie, ou `hasCredits: false, error: "unavailable"` lorsque le solde ne peut pas être récupéré. Lecture seule ; aucun crédit n'est utilisé |
| GET | `/preview/:groupId` | JWT | `texting.send` | Prévisualise les destinataires d'un texto de groupe (nombre de destinataires éligibles, désabonnés, sans téléphone) |
| POST | `/preview` | JWT | `texting.send` | Prévisualise les destinataires d'un texto à des personnes précises. Corps : `{ personIds }`. Renvoie uniquement des compteurs : `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`. Les personnes qui partagent un numéro de mobile ne comptent qu'une fois dans `eligibleCount`. Rien n'est envoyé |
| GET | `/sent` | JWT | `texting.send` | Charge tous les enregistrements de textos envoyés par l'église |
| GET | `/sent/:id/details` | JWT | `texting.send` | Charge un texto envoyé avec les journaux de livraison par destinataire |
| POST | `/providers` | JWT | `texting.send` | Enregistre les fournisseurs de messages texte (par lot). Chiffre les identifiants API |
| POST | `/send` | JWT | `texting.send` | Envoie un SMS aux membres éligibles d'un groupe, ou à des personnes précises. Corps : `{ groupId, message }` ou `{ personIds, message }` (`groupId` est utilisé lorsque les deux sont envoyés). Les champs de fusion (`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`) sont résolus pour chaque destinataire. L'envoi se poursuit en arrière-plan lorsqu'il dure plus d'environ 10 secondes (voir [Envois qui prennent plus de temps](#sends-that-take-longer)). `400` lorsque le corps est incomplet, que l'église n'a pas de fournisseur de messages texte activé, qu'il n'y a aucun destinataire éligible, ou que chaque envoi échoue faute de crédits (`{ error: "insufficient_credits" }`) |
| GET | `/send/:jobId` | JWT | `texting.send` | Progression d'un envoi de texto à un groupe, dans la même forme que la réponse de `/send`. `404` pour une tâche inconnue |
| POST | `/sendPerson` | JWT | `texting.send` | Envoie un SMS à une seule personne. Corps : `{ personId, message, personName? }`. Le texte est envoyé au téléphone mobile de la fiche de la personne ; un `phoneNumber` dans le corps est ignoré. Les champs de fusion sont résolus, et c'est le texte résolu qui est journalisé. Renvoie `{ recipientCount, successCount, failCount }`, plus `error` (toujours `200`) lorsque le fournisseur ne parvient pas à envoyer. `404` lorsque la personne n'est pas trouvée ; `400` lorsque `personId` ou `message` manque, que la personne n'a pas de téléphone mobile ou s'est désabonnée des textos, que l'église n'a pas de fournisseur de messages texte activé, ou qu'elle n'a plus de crédits (`{ error: "insufficient_credits" }`) |
| DELETE | `/providers/:id` | JWT | `texting.send` | Supprime un fournisseur de messages texte |

### Exemple : envoyer un texto de groupe {#example-send-group-text}

```
POST /messaging/texting/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "message": "Reminder: Service starts at 10 AM this Sunday!",
  "sendKey": "9b2f6c1e-4d0a-4a57-8f3e-1c7d5b2a6e90"
}
```

```json
{
  "jobId": "aB3dE5fG7hJ",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 42,
  "successCount": 40,
  "failCount": 2,
  "pendingCount": 0,
  "optedOutCount": 5,
  "noPhoneCount": 3
}
```

### Envois qui prennent plus de temps {#sends-that-take-longer}

Ceci s'applique à `POST /messaging/texting/send` et à `POST /messaging/emailTemplates/send`. La requête envoie pendant environ 10 secondes, puis répond. Si `finished` vaut `false`, `pendingCount` personnes attendent encore et une minuterie d'une minute envoie le reste ; interrogez `GET /send/:jobId` sous le même chemin de base pour suivre la progression. Ne rappelez pas `/send`.

Transmettez une `sendKey` (de 16 à 64 lettres, chiffres, `-` ou `_`), nouvelle pour chaque message, pour rendre les nouvelles tentatives sûres. Une seconde requête avec la même clé renvoie la progression de la première tâche au lieu d'envoyer à nouveau.

## Modèles de courriel {#email-templates}

Chemin de base : `/messaging/emailTemplates`

Gère les modèles de courriel réutilisables et l'envoi de courriels à partir de modèles aux groupes.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Charge tous les modèles de courriel de l'église |
| GET | `/:id` | JWT | — | Charge un modèle de courriel par identifiant |
| GET | `/mergeFields` | JWT | — | Liste les champs de fusion qu'un modèle peut utiliser : `[{ key, label }]`, par exemple `{ key: "{{firstName}}", label: "Prénom" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | Le statut des courriels de groupe de l'église : `{ approved, paused, remaining, requested }`. La boîte de dialogue Envoyer un courriel de B1Admin et l'action **Envoyer un courriel** des workflows s'en servent pour avertir lorsque les courriels ne partiront pas |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | Demande au support d'approuver l'église pour les courriels de groupe (au plus une fois par église et par semaine) |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | Aperçu de la livraison des courriels pour un groupe (nombre de destinataires éligibles, membres sans courriel, et `optedOutCount`, les membres qui se sont désabonnés des courriels du groupe) |
| POST | `/preview` | JWT | `groupMembers.edit` | Aperçu de la livraison des courriels à des personnes précises. Corps : `{ personIds }`. Renvoie `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`. Rien n'est envoyé |
| POST | `/` | JWT | `groupMembers.edit` | Crée ou met à jour des modèles de courriel (par lot) |
| POST | `/send` | JWT | `groupMembers.edit` | Envoie un courriel à partir d'un modèle aux membres d'un groupe, ou à des personnes précises. Corps : `{ subject, htmlContent, groupId }` ou `{ subject, htmlContent, personIds }` (`groupId` est utilisé lorsque les deux sont envoyés), avec `sendCopy` facultatif pour envoyer à l'expéditeur une copie ; la réponse inclut alors `copySent` (true ou false) dès qu'au moins un courriel est parti. `400` lorsque `subject` ou `htmlContent` manque, qu'aucun de `groupId` ou `personIds` n'est envoyé, qu'aucun destinataire n'a d'adresse courriel, ou que tous ceux qui en ont une se sont désabonnés des courriels de groupe. L'envoi se poursuit en arrière-plan lorsqu'il dure plus d'environ 10 secondes (voir [Envois qui prennent plus de temps](#sends-that-take-longer)). `403` avec `code: "emailNotApproved"` lorsque l'église n'a pas été approuvée pour les courriels de groupe. `429` avec `code: "emailPaused"` lorsque les courriels de groupe sont suspendus pour l'église, et `429` lorsque l'envoi dépasserait la limite d'envoi actuelle de l'église |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | Progression d'un courriel de groupe, dans la même forme que la réponse de `/send`. `404` pour une tâche inconnue |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | Supprime un modèle de courriel. Le segment `churchId` est requis dans le chemin mais n'est pas utilisé : le modèle est supprimé de l'église de l'appelant |

### Exemple : envoyer un courriel à un groupe {#example-send-email-to-group}

```
POST /messaging/emailTemplates/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "subject": "This Week's Update - {{churchName}}",
  "htmlContent": "<p>Hello {{firstName}},</p><p>Here's what's happening this week...</p>"
}
```

```json
{
  "jobId": "kL9mN2pQ4rS",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 43,
  "successCount": 42,
  "failCount": 1,
  "pendingCount": 0,
  "optedOutCount": 2,
  "noEmailCount": 5
}
```

**Champs de fusion pris en charge :** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## Désabonnement {#unsubscribe}

Chemin de base : `/messaging/unsubscribe`

Les pages derrière le lien **Unsubscribe** des courriels de groupe. Le jeton signé dans le chemin sert d'autorisation et n'expire pas. Seule la préférence **Group Email** du destinataire change, ainsi que celle de toute personne de l'église qui partage son adresse courriel.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | Public | — | Une page HTML qui demande à la personne de confirmer. Ne change rien, car les outils d'analyse des courriels ouvrent chaque lien. `400` pour un jeton invalide |
| POST | `/:churchId/:personId/:token` | Public | — | Se désabonner, ou se réabonner avec `?action=subscribe`. Renvoie une page HTML. Les applications de messagerie appellent cette route pour leur propre bouton de désabonnement en un clic (RFC 8058) |

## Adresses IP bloquées {#blocked-ips}

Chemin de base : `/messaging/blockedips`

(ancien) Blocage d'adresses IP pour le chat des diffusions en direct. Le client B1App n'appelle plus `POST /` — le blocage IP a été supprimé lors de la migration vers la livraison unifiée. La route `/clear` est toujours appelée de serveur à serveur par `StreamingServiceController` lorsque les services de diffusion sont enregistrés.

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | (ancien) Enregistre des adresses IP bloquées (par lot). Aucun client actif |
| POST | `/clear` | JWT | — | Supprime toutes les adresses IP bloquées pour des services précis. Corps : `[{ serviceId, churchId }]` |

## Journaux de livraison {#delivery-logs}

Chemin de base : `/messaging/deliverylogs`

Suit l'état de livraison des messages envoyés (SMS, notifications push, courriels).

| Méthode | Chemin | Auth | Autorisation | Description |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | Charge les journaux de livraison selon le type et l'identifiant du contenu |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | Charge les journaux de livraison d'une personne. `?startDate=&endDate=` facultatif pour filtrer |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | Indique si le dernier événement de courriel de la personne était un rebond : `{ bounced: false }`, ou `{ bounced: true, address, date }`. Affiche l'avertissement de rebond sur une fiche sans exposer le journal de livraison complet |
| GET | `/person/:personId/failures` | JWT | `people.edit` | Les 25 échecs de livraison les plus récents de la personne, les plus récents en premier : `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`. Le contenu des messages n'est jamais renvoyé |
| GET | `/recent` | JWT | `messaging.admin` | Charge les journaux de livraison récents de l'église. `?limit=` facultatif (100 par défaut, 500 au maximum) |
| GET | `/:id` | JWT | Own record or `messaging.admin` | Charge un journal de livraison par identifiant |

## Pages connexes {#related-pages}

- [Architecture temps réel](../../realtime.md) -- Protocole WebSocket, abonnements aux salles et cadre de livraison unifié
- [Notifications push web](../../web-push.md) -- Inscription et livraison des notifications push du navigateur
- [Architecture des notifications et rappels](../../architecture/notifications.md) -- Le circuit de livraison, le moteur de rappels et les préférences de notification
- [Points de terminaison Membership](./membership.md) -- Personnes, groupes, rôles et identité de base
- [Points de terminaison Attendance](./attendance.md) -- Suivi des services et des visites
- [Authentification et autorisations](./authentication.md) -- Flux de connexion, JWT, OAuth, modèle d'autorisations
- [Structure des modules](../module-structure.md) -- Modèles d'organisation du code
