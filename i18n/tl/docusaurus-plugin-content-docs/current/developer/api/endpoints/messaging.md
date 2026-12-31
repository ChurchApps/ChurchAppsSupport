---
title: "Mga Endpoint ng Messaging"
description: "Sanggunian para sa mga endpoint ng ChurchApps messaging API: mga usapan, patakaran sa pag-access ng notes, notification, paalala, web push, texting, mga email template, at device."
---

# Mga Endpoint ng Messaging

<div class="article-intro">

Pinamamahalaan ng Messaging module ang mga real-time na usapan, chat message, push notification (mobile at browser web push), mga naka-iskedyul na paalala, paghahatid ng SMS/email, koneksyon ng WebSocket, pribadong mensahe, pagpaparehistro ng device, at mga texting provider. Ito ang communication layer na ginagamit sa lahat ng ChurchApps application, para sa live stream chat at sa mga asynchronous na notification.

</div>

**Base path:** `/messaging`

## Mga Usapan {#conversations}

Base path: `/messaging/conversations`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | I-load ang mga usapan ayon sa mga ID na pinaghihiwalay ng kuwit, kasama ang unang/huling mensahe |
| GET | `/messages/:contentType/:contentId` | JWT | — | I-load ang mga usapan para sa content na may paginated na mensahe (`?page=&limit=`) |
| GET | `/posts` | JWT | — | Kunin ang mga usapang uri ng post para sa mga grupo ng kasalukuyang user. Hindi kailanman kasama ang mga thread ng private message |
| GET | `/posts/group/:groupId` | JWT | — | Kunin ang mga usapang uri ng post para sa isang partikular na grupo |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | Pinakabagong notes sa bawat record para sa pahina ng Notes ng B1 Admin. Ang `section` ay `people`, `groups`, `events`, o `workflows` (400 kung iba); ang `limit` ay default na 25 (max 100); ang `before` ay cursor mula sa nakaraang pahina. Dumadaan pa rin ang bawat note sa sarili nitong patakaran ng uri (People Edit / pahintulot sa confidential notes, mga lider ng grupo, mga viewer ng event, mga viewer ng workflow card), kaya tanging mga note na mabubuksan nila ang nakikita ng tumatawag. Pinuputol sa 300 karakter ang teksto ng note |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | Mga bilang ng mensahe para sa mga usapan tungkol sa event request: isang hilera ng `{ eventId, postCount }` bawat kahilingang may thread. Hanggang 200 event id na pinaghihiwalay ng kuwit. Nakakakuha ang calendar staff (Content Edit o Calendars Admin) ng bawat id; ang iba ay ang mga kahilingang sila mismo ang gumawa lamang |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | Kunin o gumawa ng kasalukuyang usapan para sa content (awtomatikong dine-decrypt ang contentId) |
| GET | `/:churchId/:contentType/:contentId` | Public | — | I-load ang mga usapan ayon sa uri at ID ng content |
| GET | `/:churchId/:id` | Public | — | I-load ang isang usapan ayon sa ID |
| POST | `/` | JWT | — | Gumawa o mag-update ng mga usapan (batch). Para magsimula ng usapan gamit ang `groupId`, dapat kabilang ang tumatawag sa grupong iyon o may `content.edit` |
| POST | `/start` | JWT | — | Magsimula ng bagong usapan na may paunang comment na mensahe. Pareho ang mga patakaran ng `POST /` |
| POST | `/ensure` | JWT | — | Kunin o gumawa ng public live stream chat room para sa simbahan ng tumatawag. Body: `{ contentType, contentId }`, kung saan dapat `streamingLive` ang `contentType`. Nagbabalik ng kasalukuyang usapan para sa `contentId` na iyon, at gagawa nito (public, pinapayagan ang anonymous na post) kung wala pa. `401` kapag walang naka-sign in na user, para sa ibang `contentType`, o kapag kulang ang `contentId` |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | Burahin ang isang usapan |

### Kontrol sa access ng mga private message {#private-message-access-control}

Ang mga usapang may `contentType: "privateMessage"` ay mababasa at masasagot lamang ng dalawang taong kasali rito. Walang permiso ang nagbibigay ng access, kabilang ang `content.edit`: hindi mababasa, maeedit, o mabubura ng staff ang isang private message o ang thread nito sa anumang route sa pahinang ito. Nakakakuha ng `401` ang ganitong mga tawag, at ang mga route na nagbabalik ng listahan ay hindi kasama ang mga private thread. Palaging nagbabalik ng `401` ang `GET /current/:churchId/privateMessage/:contentId`; sa halip, buksan ang thread sa pamamagitan ng conversation ID nito.

### Kontrol sa pag-access ng notes ng tao {#person-notes-access-control}

Ang mga usapang may `contentType: "person"` (ang tab na Notes sa record ng tao) o `contentType: "personConfidential"` (ang seksyong Confidential Notes) ay nakabantay sa bawat read at write path, kasama ang mga pampublikong route sa itaas, na nagbabalik ng `401` para sa mga uring ito ng content. Ang `person` ay nangangailangan ng pahintulot ng MembershipApi na **People / Edit**; ang `personConfidential` ay nangangailangan ng **People / View Confidential Notes**. Para sa mga scoped API key, sakop ng `people:write` ang parehong aksyon (dapat taglay pa rin ng user ng key ang pinagbabatayang pahintulot ng role).

### Kontrol sa pag-access ng notes ng grupo at event {#group-and-event-notes-access-control}

May dalawa pang uri ng note na binabantayan sa parehong paraan, sa bawat read at write path (kasama ang mga pampublikong route sa itaas), at hindi kailanman bukas sa anonymous na pag-post:

- **`groupNote`** (`contentId` = group ID) -- ang feed na **Leader notes** ng isang grupo. Tanging ang mga lider ng grupong iyon (`leaderGroupIds` sa JWT) ang makakabasa o makakapag-post. Walang pahintulot ng staff ang nagbibigay ng access, kasama ang `content.edit` at ang mga pahintulot ng membership ng grupo.
- **`eventNote`** (`contentId` = event ID) -- ang mga note sa isang calendar event. Palaging makakabasa at makakapag-post ang staff na may `content.edit` o **Calendars / Admin**. Kung hindi, sumusunod ang access sa `notesViewRole` (basa) at `notesPostRole` (post) ng event: ang `staff` (default, ginagamit kapag `null` ang field) ay walang pinapayagang iba, ang `leaders` ay pinapayagan ang mga lider ng grupo ng event, at ang `members` ay pinapayagan ang mga miyembro at lider ng grupo ng event. Ang event na walang `groupId` ay para sa staff lamang.

### Kontrol sa pag-access ng notes ng workflow card {#workflow-card-notes-access-control}

Ang mga usapang may `contentType: "workflowCard"` (ang mga note sa isang workflow card, kung saan ang `contentId` ay ang task ID ng card) ay mababasa at masusulatan lamang ng sinumang makakabukas ng card na iyon: isang user na may pahintulot na DoingApi **Tasks / View**, o ang taong o grupong naka-assign sa card, gumawa nito, o tungkol dito. Ang iba ay makakatanggap ng `401` sa bawat read path, kasama ang mga pampublikong route sa itaas. Naka-attach ang usapan ng card sa pamamagitan ng card mismo gamit ang `POST /doing/tasks/:id/conversation` (body `{ "conversationId": "..." }`; ang unang naka-attach na usapan ang nananaig), na maaaring tawagin ng mga editor ng card at ng assignee nito.

### Halimbawa: Pagsisimula ng Usapan {#example-start-a-conversation}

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

## Mga Mensahe {#messages}

Base path: `/messaging/messages`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | I-load ang lahat ng mensahe ng isang usapan |
| GET | `/catchup/:churchId/:conversationId` | Public | — | I-load ang lahat ng mensahe ng isang usapan (pampublikong catchup para sa live chat) |
| GET | `/:churchId/:id` | Public | — | I-load ang isang mensahe ayon sa ID |
| POST | `/` | JWT | — | I-save ang mga mensahe (batch). Nagpapadala ng real-time na update at nagti-trigger ng mga notification. Palaging ise-save ang bagong mensahe bilang naka-sign in na tao, anuman ang ipinadalang `personId`. Ang pag-update ng umiiral na mensahe ay nangangailangan na ikaw ang may-akda nito o may hawak ng `content.edit` (may-akda lamang sa private message); hindi mababago ang may-akda at usapan nito. `404` kapag hindi nahanap ang mensahe |
| POST | `/send` | Public | — | Magpadala ng mga mensahe (batch, pampubliko). Nagpapadala ng real-time na update sa pamamagitan ng WebSocket at nagti-trigger ng mga notification |
| POST | `/setCallout` | JWT | — | (legacy) Mag-broadcast ng callout message nang real time. Walang aktibong client; hindi na nire-render ng live stream chat ang mga callout |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | Simulan ang chat attachment. Body: `{ conversationId, fileName, mimeType, size }`. Isang PDF, JPG, o PNG na hanggang 10 MB, sa `group`, `groupAnnouncement`, at `privateMessage` na usapan lamang, at kapag nakakonekta na ang Google Drive, Dropbox, o OneDrive ng simbahan. Nagbabalik ng `{ upload, uploadToken, fileName }`; ipinapadala ng browser ang file sa `upload`. `400` na may `unsupported_file_type`, `file_too_large`, `storage_not_connected`, o `storage_provider_error`; `401` kapag hindi maaaring mag-post ang tumatawag doon; `429` pagkatapos ng 60 upload sa loob ng isang oras |
| POST | `/attachments` | JWT | Can post to the conversation | Irehistro ang na-upload na file. Body: `{ conversationId, uploadToken, fileName }`. Sinusuri ang laki at unang mga byte, at inaalis ang sirang file (`400` `invalid_file`). Nagbabalik ng `{ id, fileName, fileType, size }`. Maglagay ng link sa `/mobile/attachment/{id}` sa B1 site ng simbahan sa `content` ng mensahe |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | Kunin ang `{ url, fileName, fileType }` para mabuksan ang isang attachment. Panandalian lamang ang mga link ng Dropbox at OneDrive. `401` kapag hindi mababasa ng tumatawag ang usapan; `404` kapag wala na ang file |
| POST | `/:messageId/reactions` | JWT | Conversation participant | I-toggle ang emoji reaction para sa kasalukuyang user. Body: `{ emoji }`. Idinadagdag ang reaction, o inaalis kapag nag-react na ang tumatawag gamit ang emoji na iyon, at nagbo-broadcast ng `reaction` event sa usapan. Nagbabalik ng `{ messageId, emoji, added }`. Pinapayagan para sa mga miyembro ng grupo sa feed ng kanilang grupo (kasama ang mga feed na hindi nila makapag-post), ang dalawang tao sa private message, mga host na may `chat.host` sa host chat, sinumang makakapag-post sa note na iyon o makakabukas ng workflow card o task, sinumang naka-sign in na user ng simbahan sa public live stream room, at staff na may `content.edit` saanman maliban sa mga private message; kung hindi, `401`. `400` kapag walang `emoji`; `404` kapag hindi nahanap ang mensahe o ang usapan nito |
| DELETE | `/:id` | JWT | Author or moderator | Burahin ang isang mensahe at i-broadcast ang pagbura nang real time. `404` kapag hindi nahanap ang mensahe; `401` kapag hindi siya ang may-akda nito at hindi rin pinapayagang mag-moderate nito. Tingnan ang [Moderation ng mensahe](#message-moderation) |

### Moderation ng mensahe {#message-moderation}

Pinapayagan ang pagbura ng mensahe para sa:

- ang may-akda ng mensahe;
- staff na may `content.edit` (saanman sa simbahan maliban sa mga private message);
- **mga lider ng grupo**, para sa mga usapang may `contentType` na `group` o `groupAnnouncement` na ang `contentId` ay grupong pinamumunuan nila (`leaderGroupIds` sa JWT).

Ang mga usapan tungkol sa event request (`contentType` na `eventRequest`, `contentId` ang event id) ay binabasa at isinusulat lamang ng calendar staff (Content Edit o Calendars Admin) at ng taong humiling ng event. Hiwalay ang mga ito sa `eventNote` staff notes ng event. Maaaring burahin ng humiling ang sarili niyang mga mensahe lamang; maaaring burahin ng calendar staff ang alinmang mensahe sa thread.

Hindi kailanman minomoderate ng lider ang mga usapan ng note ng tao (`person` / `personConfidential`) -- gumagamit ang mga ito ng mga pahintulot sa notes (`people.edit`, `people.viewConfidentialNotes`) sa halip.

Pagbura lamang ang ibinibigay sa mga lider, hindi pag-edit: ang pagsusulat muli ng mensahe ng ibang miyembro ay nananatiling limitado sa may-akda at sa staff na may `content.edit`.

### Halimbawa: Pagpapadala ng Mensahe {#example-send-a-message}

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

## Mga Pribadong Mensahe {#private-messages}

Base path: `/messaging/privatemessages`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | I-load ang lahat ng pribadong mensahe ng kasalukuyang user (kasama ang huling mensahe bawat usapan, at minamarkahang nabasa ang lahat) |
| GET | `/existing/:personId` | JWT | — | Hanapin ang umiiral na pribadong usapan sa isang partikular na tao |
| GET | `/:id` | JWT | — | I-load ang pribadong mensahe ayon sa ID (binubura ang notification kung para sa kasalukuyang user) |
| POST | `/` | JWT | — | Magpadala ng mga pribadong mensahe (batch). Nagti-trigger ng push notification sa tatanggap |
| DELETE | `/:id` | JWT | Sender or recipient | Burahin ang rekord ng pribadong mensahe (ang row na nag-uugnay sa dalawang tao sa kanilang usapan). Dalawang kalahok lamang ang maaaring tumawag nito. Nagbabalik ng `{ success: true }`. `404` kapag hindi ito nahanap; `401` para sa sinumang iba |

## Mga Notification {#notifications}

Base path: `/messaging/notifications`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/unreadCount` | JWT | — | Kunin ang bilang ng hindi pa nababasang notification ng kasalukuyang user |
| GET | `/my` | JWT | — | I-load ang lahat ng notification ng kasalukuyang user (minamarkahang nabasa ang lahat) |
| GET | `/:churchId/person/:personId` | JWT | — | I-load ang mga notification ng isang partikular na tao |
| GET | `/:churchId/:id` | JWT | — | I-load ang notification ayon sa ID |
| POST | `/` | JWT | — | Gumawa o mag-update ng mga notification (batch) |
| POST | `/create` | JWT | `messaging.admin` | Gumawa ng mga notification para sa maraming tao. Body: `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | Markahang nabasa ang lahat ng notification ng isang tao |
| POST | `/sendTest` | JWT | — | Magpadala ng test push notification. Body: `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | Gumawa ng notification para sa isang tao sa simbahan ng tumatawag. Body: `{ personId, contentType, contentId, message }`. Ang tumatawag ay itinatala bilang taong nagpasimula nito. Hindi binabasa ang `churchId` o `triggeredByPersonId` sa body |
| DELETE | `/my` | JWT | — | Burahin ang lahat ng notification ng kasalukuyang user. Nananatili ang mga nakatagong entry na sumusubaybay sa mga hindi pa nababasang pribadong mensahe |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | Burahin ang isang notification |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | Bilangin kung ilan sa mga miyembro ng grupo ang maaabot ng isang push |
| GET | `/churchPreview` | JWT | `content.edit` | Bilangin kung ilang tao ang maaabot ng push sa lahat ng may app |
| POST | `/group/send` | JWT | `groupMembers.edit` | Magpadala ng push sa mga miyembro ng grupo ngayon din |

### Halimbawa: Paggawa ng Mga Notification {#example-create-notifications}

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

## Mga Naka-iskedyul na Notification {#scheduled-notifications}

Base path: `/messaging/scheduledNotifications`

Mga push na naka-iskedyul nang maaga. Ang `audience` ay `church` (lahat ng may app; nangangailangan ng `content.edit`) o `group` (nangangailangan ng `groupMembers.edit` at `groupId`). Hanggang 80 karakter ang title at 240 ang message. Ipinapadala ng 1-minutong timer ang row na dumating na ang oras.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | Ilista ang mga naka-iskedyul at kamakailang notification ng simbahan |
| POST | `/` | JWT | per audience | Gumawa ng naka-iskedyul na notification, o mag-update kapag may `id`. Body: `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`. Ang pag-update ng hindi na pending ay nagbabalik ng 409 |
| POST | `/:id/sendNow` | JWT | per audience | Ipadala agad ang pending na notification. Nagbabalik ng 409 kung naipadala na, nakansela, o kasalukuyang ipinapadala |
| DELETE | `/:id` | JWT | per audience | Kanselahin ang pending na notification, o alisin sa listahan ang naipadala, pumalya, o nakanselang notification. Nagbabalik ng 409 habang ipinapadala ito |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | Alisin ang lahat ng naipadala, pumalya, at nakanselang notification para sa mga audience na maaaring padalhan ng user. Nagbabalik ng `{ deleted }` |

## Mga Paalala {#reminders}

Base path: `/messaging/reminders`

Mga definition ng paalala na nagsasabi sa reminder engine kung kailan magno-notify ng mga taong nakakabit sa isang entity. Ang `entityType` ay `event`, `plan`, o `task`; ang ibang halaga ay nagbabalik ng `400`. Ang isang definition ay kabilang alinman sa isang entity (`/:entityType/:entityId`) o sa isang scope na minamana ng lahat ng entity nito (`/scope/:entityType/:scopeId`, ginagamit para sa mga serving reminder bawat uri ng plan). Ang pag-save ng definition ay kinakansela ang mga nakabinbing pagpapadala nito na nasa hinaharap pa, at agad itong nag-iiskedyul ng mga bago. Tingnan ang [Notifications & Reminders Architecture](../../architecture/notifications.md) para sa engine, mga delivery channel, at mga patakaran sa preference.

Body ng definition: `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`. Ang `offsets` ay mga minutong bago (array o comma-separated na string gaya ng `1440,60`; default `1440`), at ang bawat oras ng pagpapadala ay ang petsa ng occurrence sa `sendLocalTime` (`HH:MM` o `HH:MM:SS`, default 9:00) na binawasan ng offset. Ang `timeZone` ay IANA zone at bumabalik sa time zone ng simbahan. Ang `channels` ay array o comma-separated na listahan ng `push`, `email`, `in_app`, at `sms`. Ang `enabled` ay default na `true`.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | Ilista ang mga definition ng paalala na naka-save para sa isang entity |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Ilista ang mga definition na naka-save para sa isang scope |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | I-preview ang paalala ng event bago i-save: `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`. Ang `scope` ay `registrants` o `group`, ang `unlinkedAttendeeCount` ay bilang ng mga nakarehistrong dumalo na walang person record (sa registrant scope lamang), at ang `nextFires` ay naglilista ng hanggang limang oras ng pagpapadala (ISO) para sa mga occurrence sa susunod na 14 na araw. Mga default: `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00`, ang time zone ng simbahan. Ang hindi kilalang event ay nagbabalik ng zero na bilang na may `scope: "none"` |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | Ang 50 pinakabagong occurrence ng paalala ng simbahan (pending, sent, cancelled, o failed), pinakabagong oras ng pagpapadala muna |
| GET | `/mute?entityType=` | JWT | — | Ang sariling per-entity mute ng kasalukuyang user, opsyonal na nakitid sa isang `entityType` (halimbawa `group`). `[]` kapag hindi naka-link ang user sa isang tao |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | Gumawa o mag-update ng definition ng paalala ng entity (ang umiiral na definition ng entity ay napapalitan). Ang pagdaragdag ng channel na `sms` sa definition na hindi pa nagte-text ay nangangailangan din ng `texting.send`, kung hindi, `401`. Ibinabalik ang na-save na definition |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Gumawa o mag-update ng scope-level na definition. Ang isang scope ay may isang paalala at, kasama nito, hanggang isang leader gap alert (`recipientMode: "leaderGaps"`); ang `recipientMode` ng body ang nagpapasya kung alin sa dalawa ang sine-save. Parehong `texting.send` na patakaran para sa pagdaragdag ng `sms` |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | Ipadala agad ang naka-save na paalala ng entity sa mga tatanggap nito, sa pamamagitan ng mga channel ng definition. Dapat naka-save at naka-enable ang definition (`400` kung hindi), at kapag kasama sa mga channel ang `sms`, kailangan din ng tumatawag ang `texting.send` (`401`). Mananatili ang mga naka-iskedyul na pagpapadala at ipapadala pa rin. Ang mga email na ipinadala sa ganitong paraan ay binibilang laban sa limitasyon ng pagpapadala ng email ng simbahan. Nagbabalik ng `{ sent, textsSent, textsSkipped }`: ang `sent` ay bilang ng mga tatanggap na na-notify, at ang `textsSkipped` ay bilang ng mga tatanggap na hindi na-text, halimbawa dahil hindi nila binuksan ang mga paalala sa text, nag-opt out sila, walang mobile phone, o walang texting provider ang simbahan. Hindi maaaring ipadala nang ganito ang scope-level na definition |
| POST | `/mute` | JWT | — | Itakda ang notification level ng kasalukuyang user para sa isang entity. Body: `{ entityType, entityId, level? }`, kung saan ang `level` ay `all` (default), `mentions`, o `muted`. Ang pag-save muli para sa parehong entity ay nag-a-update ng level. `400` kapag kulang ang `entityType` o `entityId` |
| DELETE | `/:defId` | JWT | `content.edit` | Burahin ang isang definition at kanselahin ang mga nakabinbing occurrence nito. `404` kapag hindi ito nahanap |

## Mga Kagustuhan sa Notification {#notification-preferences}

Base path: `/messaging/notificationpreferences`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/categories` | JWT | — | Ilista ang mga kategorya ng notification kasama ang default at pinapayagang channel nito |
| GET | `/my` | JWT | — | I-load ang mga kagustuhan sa notification ng kasalukuyang user (awtomatikong gumagawa ng default kung wala pa) |
| POST | `/` | JWT | — | I-save ang mga kagustuhan ng kasalukuyang user. Body: anuman sa `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay`, kasama ang opsyonal na `overrides: [{ categoryKey, channel, optedIn }]` (ang channel ay maaaring `push`, `email`, `in_app`, o `sms`; hindi pinapansin ang mga naka-lock na kategorya). Ang `allowSms` ay opt-in ng miyembro para sa mga paalala sa text. Tinatanggap pa rin ang legacy na body na array ng mga row |
| GET | `/person/:personId/sms` | JWT | `texting.send` | Basahin ang text reminder opt-in ng isang tao: `{ allowSms }` (`false` kapag walang naka-save na preference ang tao) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | Itakda ang text reminder opt-in ng isang tao sa ngalan niya. Body: `{ allowSms }`. Ang `allowSms` lamang ang nagbabago; gagawa ng preference row kung wala pa ang tao. Nagbabalik ng `{ allowSms }` |

## Mga Koneksyon {#connections}

Base path: `/messaging/connections`

Pinamamahalaan ang mga koneksyon ng WebSocket/real-time para sa chat, mga usapan ng grupo, pribadong mensahe, at live streaming. Tingnan ang [Real-time Architecture](../../realtime.md) para sa buong protocol.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | I-load ang lahat ng koneksyon ng isang usapan |
| POST | `/` | Public | — | Magrehistro ng mga koneksyon (batch). Nagti-trigger ng attendance broadcast sa usapan. Mga item ng body: `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | I-update ang display name ng koneksyon ayon sa socket ID. Body: `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | Alisin ang koneksyon sa isang usapan. Nagti-trigger ng attendance broadcast |

## Mga Device {#devices}

Base path: `/messaging/devices`

Pinamamahalaan ang pagpaparehistro ng device para sa push notification at content pairing (hal., ang Lessons app sa mga TV display).

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| POST | `/enroll` | JWT | — | Mag-enroll o mag-update ng device (mobile push registration). Tumutugma ayon sa FCM token o device ID |
| POST | `/enrollAnon` | Public | — | Mag-enroll ng anonymous na device at gumawa ng 4-karakter na pairing code |
| POST | `/` | Public | — | I-save ang mga device (batch) |
| GET | `/pair/:pairingCode` | JWT | — | I-pair ang device gamit ang pairing code nito. Opsyonal na `?contentType=&contentId=` para mag-assign ng content |
| GET | `/status/:deviceId` | Public | — | Suriin ang pairing status ng device |
| GET | `/:churchId` | JWT | — | I-load ang lahat ng device ng simbahan |
| GET | `/:churchId/person/:personId` | JWT | — | I-load ang lahat ng device ng isang tao |
| GET | `/:churchId/:id` | JWT | — | I-load ang device ayon sa ID |
| DELETE | `/:churchId/:id` | JWT | — | Burahin ang device |

### Halimbawa: Pag-enroll ng Device {#example-enroll-a-device}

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

## Nilalaman ng Device {#device-contents}

Base path: `/messaging/devicecontents`

Pinamamahalaan ang mga assignment ng content para sa mga naka-pair na device (hal., aling aralin ang ipinapakita sa TV).

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | I-load ang mga assignment ng content para sa isang device |
| POST | `/` | JWT | — | I-save ang mga assignment ng content ng device (batch) |
| DELETE | `/:id` | JWT | — | Burahin ang isang assignment ng content ng device |

## Web Push {#web-push}

Base path: `/messaging/webpush`

Mga subscription ng browser push (W3C Web Push na may VAPID key). Ang subscription ay nakaimbak bilang device record, kasama ng mga mobile push registration. Tingnan ang [Web Push Notifications](../../web-push.md) para sa mga key, client helper, at paghawak ng service worker.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`: ang VAPID public key ng server (`""` kapag walang nakatakda) at kung naka-configure ang web push, ibig sabihin parehong naroon ang dalawang VAPID key |
| POST | `/subscribe` | JWT | — | I-save ang browser subscription ng kasalukuyang user. Body: `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`; ang `endpoint` ay dapat `https` URL sa public host at ang `appName` ay default na `B1AppPwa`. In-update ang device ng simbahan na mayroon na ng subscription o endpoint na iyon (kung wala, gagawa ng bago), iniuugnay ito sa tumatawag, at inaalis ang iba pang device row ng simbahan para sa parehong endpoint. Nagbabalik ng `{ success: true, id }`; ang maling body ay nagbabalik ng `200` na may `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | Burahin ang bawat device row na may hawak na subscription endpoint, sa anumang simbahan. Body: `{ endpoint }`, isang `https` URL na hindi bababa sa 40 karakter (kung hindi, `{ success: false }`). Hindi kailangan ng sign-in; ang pagkakaalam sa endpoint URL ang tanging pagsusuri. Nagbabalik ng `{ success: true }` |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | Burahin ang subscription ayon sa device ID nito. Nagbabalik ng `{ success: true }`. `401` kapag hindi sa tumatawag ang device o hindi ito umiiral |

## Texting {#texting}

Base path: `/messaging/texting`

Pinamamahalaan ang mga SMS at WhatsApp texting provider, group text messaging, at pagsubaybay sa paghahatid.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | I-load ang mga texting provider ng simbahan (minamaskara ang mga credential) |
| GET | `/status` | JWT | — | `{ enabled, channel }` — kung may naka-enable na texting provider ang simbahan, at kung ang mga text nito ay ipinapadala bilang `sms` o `whatsapp`. Sinumang naka-sign in na user ng simbahan; ginagamit para ipakita ang mga opsyong **Text** lamang kapag maaari nang magpadala ng text |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` — ang inbound (STOP) webhook URL ng simbahan na ipe-paste sa provider, at ang verify token na hinihingi ng Meta para sa WhatsApp |
| GET | `/inbound/:churchId/:token` | Public | — | Pagsusuri ng webhook ng Meta para sa WhatsApp. Nagbabalik ng `hub.challenge` bilang plain text kapag tugma ang path token at `hub.verify_token` sa simbahan, kung hindi ay `403` |
| POST | `/inbound/:churchId/:token` | Public | — | Inbound-message webhook ng provider. Ang `token` ay HMAC ng church id (`401` kapag hindi ito tugma). Ang reply na eksaktong stop word (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`) ay minamarkahang `smsOptedOut` ang bawat taong may mobile number na iyon at pinapatay ang kanilang `allowSms`, at nagbabalik ng `{ optedOut: <count> }`. Ang reply na `START` o `UNSTOP` ay nag-aalis ng `smsOptedOut` para sa mga taong iyon at nagbabalik ng `{ optedIn: <count> }`; hindi nito ibinabalik ang `allowSms`. Anumang ibang reply ay nagbabalik ng `{ optedOut: 0 }`. Maaaring maglaman ang WhatsApp webhook (`object: "whatsapp_business_account"`) ng ilang reply at pagkabigo sa paghahatid nang sabay-sabay, at nagbabalik ito ng `{ optedOut, optedIn, failed }` |
| GET | `/whatsapp/number` | JWT | `texting.send` | Ang WhatsApp number ng simbahan gaya ng iniulat ng Meta: `{ displayNumber, verifiedName, status }`, kung saan ang `status` ay `CONNECTED` kapag nairehistro na ito. `{ error: "number_unavailable" }` kapag hindi maabot ang Meta. `400` kapag hindi WhatsApp ang provider ng simbahan |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | Irehistro ang number sa Meta para makapagpadala ito. Body: `{ pin }` (6 na digit; hindi ito sine-save). Nagbabalik ng `{ success: true }`, o `400` na may mensahe ng Meta. Huwag subukang muli nang kusa: pinapayagan ng Meta ang 10 pagtatangka sa loob ng 72 oras |
| GET | `/whatsapp/templates` | JWT | `texting.send` | Ang mga WhatsApp template ng simbahan: `{ templates, starters, languages }`. Ang `starters` ay ang mga pangkalahatang template na maaaring isumite ng B1. Kapag hindi maabot ang Meta, walang laman ang `templates` at `templates_unavailable` ang `error`. `400` kapag hindi WhatsApp ang provider ng simbahan |
| POST | `/whatsapp/templates` | JWT | `texting.send` | Ipadala ang isang pangkalahatang template sa Meta para sa pagsusuri at i-subscribe ang app sa mga webhook ng account. Body: `{ starter, language }`, kung saan ang `starter` ay `notice` o `announcement` at ang `language` ay `en`, `fr`, `pt_PT`, o `sw`. Nagbabalik ng `{ status }`, kasama ang `webhookError` kapag tinanggap ang template pero pumalya ang subscription. `400` na may mensahe ng Meta kapag tinanggihan ang template |
| GET | `/credits` | JWT | — | Katayuan ng texting credit ng simbahan. Walang naka-enable na texting provider: `{ configured: false, supported: false }`. Provider na iba sa MinistryStuff: `{ configured: true, supported: false }`. MinistryStuff: `{ configured: true, supported: true }` kasama ang mga credit field na iniuulat ng serbisyong iyon, o `hasCredits: false, error: "unavailable"` kapag hindi makuha ang balanse. Read-only; walang credit na nagagamit |
| GET | `/preview/:groupId` | JWT | `texting.send` | I-preview ang mga tatanggap ng group text (bilang ng eligible, opted-out, at walang phone) |
| POST | `/preview` | JWT | `texting.send` | I-preview ang mga tatanggap ng text para sa mga partikular na tao. Body: `{ personIds }`. Bilang lamang ang ibinabalik: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`. Ang mga taong nagbabahagi ng mobile number ay binibilang nang isang beses sa `eligibleCount`. Walang ipinapadala |
| GET | `/sent` | JWT | `texting.send` | I-load ang lahat ng naipadalang text message record ng simbahan |
| GET | `/sent/:id/details` | JWT | `texting.send` | I-load ang naipadalang text kasama ang delivery log bawat tatanggap |
| POST | `/providers` | JWT | `texting.send` | I-save ang mga texting provider (batch). Nag-e-encrypt ng API credential |
| POST | `/send` | JWT | `texting.send` | Magpadala ng SMS sa mga eligible na miyembro ng grupo, o sa mga partikular na tao. Body: `{ groupId, message }` o `{ personIds, message }` (ginagamit ang `groupId` kapag pareho ang ipinadala). Ang mga merge field (`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`) ay nireresolba bawat tatanggap. Nagpapatuloy ang pagpapadala sa background kapag lumampas ito sa humigit-kumulang 10 segundo (tingnan ang [Mga pagpapadalang tumatagal](#sends-that-take-longer)). `400` kapag kulang ang body, walang naka-enable na texting provider ang simbahan, walang eligible na tatanggap, o pumalya ang lahat ng pagpapadala dahil sa kakulangan ng credit (`{ error: "insufficient_credits" }`) |
| GET | `/send/:jobId` | JWT | `texting.send` | Progress ng group text, sa parehong hugis ng response ng `/send`. `404` para sa hindi kilalang job |
| POST | `/sendPerson` | JWT | `texting.send` | Magpadala ng SMS sa iisang tao. Body: `{ personId, message, personName? }`. Ang text ay napupunta sa mobile phone sa record ng tao; hindi pinapansin ang `phoneNumber` sa body. Nireresolba ang mga merge field, at ang nireresolbang teksto ang naitatala. Nagbabalik ng `{ recipientCount, successCount, failCount }`, kasama ang `error` (nananatiling `200`) kapag pumalya ang provider sa pagpapadala. `404` kapag hindi nahanap ang tao; `400` kapag kulang ang `personId` o `message`, walang mobile phone ang tao o nag-opt out sa mga text, walang naka-enable na texting provider ang simbahan, o kulang ito sa credit (`{ error: "insufficient_credits" }`) |
| DELETE | `/providers/:id` | JWT | `texting.send` | Burahin ang isang texting provider |

### Halimbawa: Pagpapadala ng Group Text {#example-send-group-text}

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

### Mga pagpapadalang tumatagal {#sends-that-take-longer}

Nalalapat ito sa `POST /messaging/texting/send` at `POST /messaging/emailTemplates/send`. Nagpapadala ang request nang mga 10 segundo at pagkatapos ay sumasagot. Kung `false` ang `finished`, may `pendingCount` na taong naghihintay pa at isang one-minute timer ang magpapadala ng natitira; i-poll ang `GET /send/:jobId` sa ilalim ng parehong base path para sa progress. Huwag nang tawagin muli ang `/send`.

Magpasa ng `sendKey` (16 hanggang 64 na letra, digit, `-`, o `_`), bago para sa bawat mensahe, para ligtas ang mga retry. Ang pangalawang request na may parehong key ay nagbabalik ng progress ng unang job sa halip na magpadala muli.

## Mga Email Template {#email-templates}

Base path: `/messaging/emailTemplates`

Pinamamahalaan ang mga magagamit-muling email template at pagpapadala ng templated na email sa mga grupo.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | I-load ang lahat ng email template ng simbahan |
| GET | `/:id` | JWT | — | I-load ang isang email template ayon sa ID |
| GET | `/mergeFields` | JWT | — | Ilista ang mga merge field na magagamit ng template: `[{ key, label }]`, halimbawa `{ key: "{{firstName}}", label: "First Name" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | Ang status ng group email ng simbahan: `{ approved, paused, remaining, requested }`. Ginagamit ng dialog na Send Email ng B1Admin at ng aksyong workflow na **Send Email** para magbabala kapag hindi makakalabas ang email |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | Humiling sa support na aprubahan ang simbahan para sa group email (hanggang isang beses lamang bawat simbahan kada linggo) |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | I-preview ang paghahatid ng email sa isang grupo (bilang ng eligible na tatanggap, mga miyembrong walang email, at `optedOutCount`, ang mga miyembrong nag-unsubscribe sa group email) |
| POST | `/preview` | JWT | `groupMembers.edit` | I-preview ang paghahatid ng email sa mga partikular na tao. Body: `{ personIds }`. Nagbabalik ng `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`. Walang ipinapadala |
| POST | `/` | JWT | `groupMembers.edit` | Gumawa o mag-update ng mga email template (batch) |
| POST | `/send` | JWT | `groupMembers.edit` | Magpadala ng templated na email sa mga miyembro ng grupo, o sa mga partikular na tao. Body: `{ subject, htmlContent, groupId }` o `{ subject, htmlContent, personIds }` (ginagamit ang `groupId` kapag pareho ang ipinadala), kasama ang opsyonal na `sendCopy` para padalhan ng kopya ang nagpadala; kasama na sa response ang `copySent` (true o false) kapag hindi bababa sa isang email ang naipadala. `400` kapag kulang ang `subject` o `htmlContent`, walang ipinadalang `groupId` o `personIds`, walang tatanggap na may email address, o lahat ng may email ay nag-unsubscribe na sa group email. Nagpapatuloy ang pagpapadala sa background kapag lumampas ito sa humigit-kumulang 10 segundo (tingnan ang [Mga pagpapadalang tumatagal](#sends-that-take-longer)). `403` na may `code: "emailNotApproved"` kapag hindi pa naaprubahan ang simbahan para sa group email. `429` na may `code: "emailPaused"` kapag naka-pause ang group email para sa simbahan, at `429` kapag lalampas ang pagpapadala sa kasalukuyang limitasyon ng pagpapadala ng simbahan |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | Progress ng group email, sa parehong hugis ng response ng `/send`. `404` para sa hindi kilalang job |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | Burahin ang isang email template. Kailangan ang segment na `churchId` sa path pero hindi ito ginagamit: ang template ay binubura sa sarili mong simbahan ng tumatawag |

### Halimbawa: Pagpapadala ng Email sa Grupo {#example-send-email-to-group}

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

**Mga suportadong merge field:** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## Unsubscribe {#unsubscribe}

Base path: `/messaging/unsubscribe`

Ang mga pahinang nasa likod ng **Unsubscribe** link sa group email. Ang naka-sign na token sa path ang awtorisasyon at hindi nag-e-expire. Tanging ang **Group Email** preference ng tatanggap ang nagbabago, kasama ang sa sinumang nasa simbahan na nagbabahagi ng kanilang email address.

| Paraan | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | Public | — | Isang HTML page na humihiling sa tao na kumpirmahin. Walang binabago, dahil binubuksan ng mga mail scanner ang bawat link. `400` para sa di-wastong token |
| POST | `/:churchId/:personId/:token` | Public | — | Mag-unsubscribe, o mag-subscribe muli gamit ang `?action=subscribe`. Nagbabalik ng HTML page. Tinatawag ito ng mga mail app para sa sarili nilang one-click Unsubscribe button (RFC 8058) |

## Mga Naka-block na IP {#blocked-ips}

Base path: `/messaging/blockedips`

(legacy) Pag-block ng IP para sa live streaming chat. Hindi na tinatawag ng B1App client ang `POST /` -- inalis ang IP blocking sa unified-delivery migration. Tinatawag pa rin ang route na `/clear` nang server-to-server ng `StreamingServiceController` kapag na-save ang mga streaming service.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | (legacy) I-save ang mga naka-block na IP (batch). Walang aktibong client |
| POST | `/clear` | JWT | — | Burahin ang lahat ng naka-block na IP para sa mga partikular na service. Body: `[{ serviceId, churchId }]` |

## Mga Delivery Log {#delivery-logs}

Base path: `/messaging/deliverylogs`

Sinusubaybayan ang status ng paghahatid ng mga naipadalang mensahe (SMS, push notification, email).

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | I-load ang mga delivery log ayon sa uri at ID ng content |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | I-load ang mga delivery log ng isang tao. Opsyonal na `?startDate=&endDate=` na filter |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | Kung ang pinakabagong email event ng tao ay bounce: `{ bounced: false }`, o `{ bounced: true, address, date }`. Ito ang nagbibigay ng bounce warning sa profile nang hindi inilalantad ang buong delivery log |
| GET | `/person/:personId/failures` | JWT | `people.edit` | Ang 25 pinakabagong nabigong paghahatid ng tao, pinakabago muna: `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`. Hindi kailanman ibinabalik ang nilalaman ng mensahe |
| GET | `/recent` | JWT | `messaging.admin` | I-load ang kamakailang delivery log ng simbahan. Opsyonal na `?limit=` (default 100, maximum 500) |
| GET | `/:id` | JWT | Own record or `messaging.admin` | I-load ang delivery log ayon sa ID |

## Mga Kaugnay na Pahina {#related-pages}

- [Real-time Architecture](../../realtime.md) -- Protocol ng WebSocket, room subscription, at unified delivery framework
- [Web Push Notifications](../../web-push.md) -- Pag-enroll at paghahatid ng browser push
- [Notifications & Reminders Architecture](../../architecture/notifications.md) -- Ang delivery funnel, ang reminder engine, at mga kagustuhan sa notification
- [Membership Endpoints](./membership.md) -- Mga tao, grupo, role, at core identity
- [Attendance Endpoints](./attendance.md) -- Pagsubaybay sa serbisyo at pagbisita
- [Authentication & Permissions](./authentication.md) -- Login flow, JWT, OAuth, modelo ng permission
- [Module Structure](../module-structure.md) -- Mga pattern sa organisasyon ng code
