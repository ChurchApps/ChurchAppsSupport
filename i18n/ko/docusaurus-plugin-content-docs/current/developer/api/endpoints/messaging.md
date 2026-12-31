---
title: "메시징 엔드포인트"
description: "ChurchApps 메시징 API 엔드포인트 참조: 대화, 메모 접근 규칙, 알림, 리마인더, 웹 푸시, 문자, 이메일 템플릿, 기기."
---

# 메시징 엔드포인트

<div class="article-intro">

메시징 모듈은 실시간 대화, 채팅 메시지, 푸시 알림(모바일 및 브라우저 웹 푸시), 예약된 리마인더, SMS/이메일 전달, WebSocket 연결, 개인 메시지, 기기 등록, 문자 제공업체를 관리합니다. 라이브 스트리밍 채팅과 비동기 알림 모두에 대해 모든 ChurchApps 애플리케이션이 사용하는 통신 계층을 제공합니다.

</div>

**기본 경로:** `/messaging`

## 대화 {#conversations}

기본 경로: `/messaging/conversations`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | 쉼표로 구분한 ID로 대화를 조회하며, 첫 메시지와 마지막 메시지를 포함합니다. |
| GET | `/messages/:contentType/:contentId` | JWT | — | 콘텐츠의 대화를 페이지 단위 메시지와 함께 조회합니다(`?page=&limit=`). |
| GET | `/posts` | JWT | — | 현재 사용자의 그룹에 있는 게시물 유형 대화를 조회합니다. 비공개 메시지 스레드는 절대 포함되지 않습니다 |
| GET | `/posts/group/:groupId` | JWT | — | 특정 그룹의 게시물 유형 대화를 조회합니다. |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | B1 Admin 메모 페이지를 위해 모든 레코드의 최신 메모를 조회합니다. `section`은 `people`, `groups`, `events`, `workflows` 중 하나이며(그 외에는 400), `limit` 기본값은 25(최대 100), `before`는 이전 페이지의 커서입니다. 각 메모는 자체 유형의 규칙(사람 편집 / 기밀 메모 권한, 그룹 리더, 행사 조회자, 워크플로 카드 조회자)을 여전히 통과해야 하므로, 호출자는 열 수 있는 메모만 봅니다. 메모 텍스트는 300자로 잘립니다. |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | 행사 요청 토론의 메시지 수: 스레드가 있는 요청마다 `{ eventId, postCount }` 행 하나. 쉼표로 구분된 행사 ID는 최대 200개. 달력 직원(Content Edit 또는 Calendars Admin)은 모든 ID를 받고, 그 밖의 사람은 자신이 요청한 것만 받음 |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | 콘텐츠의 현재 대화를 가져오거나 만듭니다(contentId를 자동 복호화). |
| GET | `/:churchId/:contentType/:contentId` | Public | — | 콘텐츠 유형과 ID로 대화를 조회합니다. |
| GET | `/:churchId/:id` | Public | — | ID로 단일 대화를 조회합니다. |
| POST | `/` | JWT | — | 대화를 생성하거나 업데이트합니다(일괄). `groupId`로 시작하려면 호출자가 그 그룹에 속하거나 `content.edit` 권한이 있어야 합니다 |
| POST | `/start` | JWT | — | 초기 댓글 메시지와 함께 새 대화를 시작합니다. `POST /`와 같은 규칙이 적용됩니다 |
| POST | `/ensure` | JWT | — | 호출자의 교회를 위한 공개 실시간 스트림 채팅방을 가져오거나 만듭니다. 본문: `{ contentType, contentId }`이며, `contentType`은 반드시 `streamingLive`여야 합니다. 해당 `contentId`의 현재 대화를 반환하고, 없으면 만듭니다(공개, 익명 게시 허용). 로그인한 사용자가 없거나, 다른 `contentType`이거나, `contentId`가 빠지면 `401` |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | 대화를 삭제합니다. |

### 비공개 메시지 접근 제어 {#private-message-access-control}

`contentType: "privateMessage"`인 대화는 그 안의 두 사람만 읽고 게시할 수 있습니다. `content.edit`를 포함해 어떤 권한도 접근을 허용하지 않습니다. 직원은 이 페이지의 어떤 경로로도 비공개 메시지나 그 스레드를 읽거나, 편집하거나, 삭제할 수 없습니다. 그런 호출은 `401`을 받으며, 목록을 반환하는 경로는 비공개 스레드를 제외합니다. `GET /current/:churchId/privateMessage/:contentId`는 항상 `401`을 반환하므로, 대신 대화 ID로 스레드를 여세요.

### 사람 메모 접근 제어 {#person-notes-access-control}

`contentType: "person"`(사람 기록의 메모 탭) 또는 `contentType: "personConfidential"`(기밀 메모 섹션) 대화는 모든 읽기와 쓰기 경로에서 제한됩니다. 위의 공개 경로도 예외가 아니며, 이 콘텐츠 유형에 대해서는 `401`을 반환합니다. `person`은 MembershipApi의 **사람 / 편집** 권한이 필요하고, `personConfidential`은 **사람 / 기밀 메모 보기** 권한이 필요합니다. 범위가 지정된 API 키의 경우 `people:write`가 두 작업을 모두 포함하지만, 키의 사용자는 여전히 기반 역할 권한을 가지고 있어야 합니다.

### 그룹 및 행사 메모 접근 제어 {#group-and-event-notes-access-control}

메모 콘텐츠 유형 두 가지도 같은 방식으로 제한되며, 모든 읽기와 쓰기 경로(위의 공개 경로 포함)에 적용됩니다. 익명 게시는 절대 허용되지 않습니다.

- **`groupNote`**(`contentId` = 그룹 ID) -- 그룹의 **리더 메모** 피드입니다. 그 그룹의 리더(JWT의 `leaderGroupIds`)만 읽거나 게시할 수 있습니다. `content.edit`와 그룹 구성원 권한을 포함한 어떤 직원 권한도 접근을 허용하지 않습니다.
- **`eventNote`**(`contentId` = 행사 ID) -- 달력 행사의 메모입니다. `content.edit` 또는 **달력 / 관리자** 권한이 있는 직원은 항상 읽고 게시할 수 있습니다. 그 밖의 경우 접근은 행사의 `notesViewRole`(읽기)과 `notesPostRole`(게시)을 따릅니다. `staff`(기본값이며 필드가 `null`일 때 사용)는 다른 사람을 허용하지 않고, `leaders`는 행사 그룹의 리더를, `members`는 행사 그룹의 구성원과 리더를 허용합니다. `groupId`가 없는 행사는 직원만 접근할 수 있습니다.

### 워크플로 카드 메모 접근 제어 {#workflow-card-notes-access-control}

`contentType: "workflowCard"`인 대화(카드의 메모이며, `contentId`는 카드의 할 일 ID입니다)는 그 카드를 열 수 있는 사람만 읽고 쓸 수 있습니다. 즉 DoingApi의 **할 일 / 보기** 권한이 있는 사용자, 또는 카드가 배정되었거나 생성했거나 카드가 대상으로 하는 사람이나 그룹입니다. 그 밖의 모든 사람은 위의 공개 경로를 포함한 모든 읽기 경로에서 `401`을 받습니다. 카드의 대화는 `POST /doing/tasks/:id/conversation`(본문 `{ "conversationId": "..." }`, 처음 연결된 대화가 우선)을 통해 카드 자체에 연결되며, 이는 카드 편집자와 담당자가 호출할 수 있습니다.

### 예시: 대화 시작하기 {#example-start-a-conversation}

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

## 메시지 {#messages}

기본 경로: `/messaging/messages`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | 대화의 모든 메시지를 조회합니다. |
| GET | `/catchup/:churchId/:conversationId` | Public | — | 대화의 모든 메시지를 조회합니다(라이브 채팅용 공개 catchup). |
| GET | `/:churchId/:id` | Public | — | ID로 단일 메시지를 조회합니다. |
| POST | `/` | JWT | — | 메시지를 저장합니다(일괄). 실시간 업데이트를 보내고 알림을 트리거합니다. 보낸 `personId`와 관계없이 새 메시지는 항상 로그인한 사람으로 저장됩니다. 기존 메시지를 업데이트하려면 작성자이거나 `content.edit` 권한이 있어야 하며(비공개 메시지에서는 작성자만), 작성자와 대화는 바꿀 수 없습니다. 메시지를 찾을 수 없으면 `404` |
| POST | `/send` | Public | — | 메시지를 보냅니다(일괄, 공개). WebSocket으로 실시간 업데이트를 보내고 알림을 트리거합니다. |
| POST | `/setCallout` | JWT | — | (레거시) 실시간으로 강조 메시지를 방송합니다. 활성 클라이언트가 없으며, 라이브 스트림 채팅은 더 이상 강조 메시지를 표시하지 않습니다. |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | 채팅 첨부 파일 시작. 본문: `{ conversationId, fileName, mimeType, size }`. `group`, `groupAnnouncement`, `privateMessage` 대화에서만 가능하며, 교회가 Google Drive, Dropbox 또는 OneDrive를 연결한 경우에만 됩니다. PDF, JPG 또는 PNG 파일 하나, 최대 10MB. `{ upload, uploadToken, fileName }`을 반환하며, 브라우저는 파일을 `upload`로 보냅니다. `unsupported_file_type`, `file_too_large`, `storage_not_connected` 또는 `storage_provider_error`와 함께 `400`; 호출자가 거기에 게시할 수 없으면 `401`; 한 시간에 60회 업로드 후에는 `429` |
| POST | `/attachments` | JWT | Can post to the conversation | 업로드된 파일 등록. 본문: `{ conversationId, uploadToken, fileName }`. 크기와 첫 바이트를 확인하고 잘못된 파일은 삭제합니다(`400` `invalid_file`). `{ id, fileName, fileType, size }`를 반환합니다. 교회의 B1 사이트에서 메시지 `content`에 `/mobile/attachment/{id}`로 가는 링크를 넣으세요 |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | 첨부 파일을 열기 위해 `{ url, fileName, fileType }`을 가져옵니다. Dropbox와 OneDrive 링크는 수명이 짧습니다. 호출자가 대화를 읽을 수 없으면 `401`; 파일이 없으면 `404` |
| POST | `/:messageId/reactions` | JWT | Conversation participant | 현재 사용자의 이모지 반응을 토글합니다. 본문: `{ emoji }`. 반응을 추가하거나, 호출자가 같은 이모지로 이미 반응했다면 제거하고, 대화에 `reaction` 이벤트를 방송합니다. `{ messageId, emoji, added }`를 반환합니다. 그룹 구성원은 자신이 속한 그룹 피드(게시할 수 없는 피드 포함), 비공개 메시지의 두 당사자, 호스트 채팅에서 `chat.host` 권한이 있는 호스트, 그 메모에 게시할 수 있는 사람이나 해당 워크플로 카드 또는 할 일을 열 수 있는 사람, 공개 라이브 스트림 방에서 로그인한 모든 교회 사용자, 그리고 비공개 메시지를 제외하고 어디에서든 `content.edit` 직원이 허용됩니다. 그 밖에는 `401`. `emoji`가 없으면 `400`; 메시지나 그 대화를 찾을 수 없으면 `404` |
| DELETE | `/:id` | JWT | Author or moderator | 메시지를 삭제하고 삭제를 실시간으로 방송합니다. 메시지를 찾을 수 없으면 `404`; 호출자가 작성자도 아니고 관리할 권한도 없으면 `401`. [메시지 관리](#message-moderation)를 참고하세요 |

### 메시지 관리 {#message-moderation}

메시지 삭제가 허용되는 대상은 다음과 같습니다.

- 메시지의 작성자
- `content.edit` 권한이 있는 직원(교회 내 어디서든, 비공개 메시지는 제외);
- **그룹 리더**: `contentType`이 `group` 또는 `groupAnnouncement`이고 `contentId`가 리더가 이끄는 그룹인 대화에 한정됩니다(JWT의 `leaderGroupIds`).

행사 요청 토론(`contentType`이 `eventRequest`, `contentId`는 행사 ID)은 달력 직원(Content Edit 또는 Calendars Admin)과 행사를 요청한 사람만 읽고 쓸 수 있습니다. 행사의 `eventNote` 직원 메모와는 분리되어 있습니다. 요청자는 자신의 메시지만 삭제할 수 있고, 달력 직원은 스레드의 어떤 메시지든 삭제할 수 있습니다.

사람 메모 대화(`person` / `personConfidential`)는 리더가 관리하지 않습니다. 대신 메모 권한(`people.edit`, `people.viewConfidentialNotes`)을 사용합니다.

리더는 삭제만 할 수 있고 편집은 할 수 없습니다. 다른 구성원의 메시지를 다시 쓰는 것은 여전히 작성자와 `content.edit` 직원으로 제한됩니다.

### 예시: 메시지 보내기 {#example-send-a-message}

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

## 개인 메시지 {#private-messages}

기본 경로: `/messaging/privatemessages`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 현재 사용자의 모든 개인 메시지를 조회합니다(대화별 마지막 메시지 포함, 모두 읽음으로 표시). |
| GET | `/existing/:personId` | JWT | — | 특정 사람과의 기존 개인 대화를 찾습니다. |
| GET | `/:id` | JWT | — | ID로 개인 메시지를 조회합니다(현재 사용자에게 보낸 메시지라면 알림을 지웁니다). |
| POST | `/` | JWT | — | 개인 메시지를 보냅니다(일괄). 수신자에게 푸시 알림을 트리거합니다. |
| DELETE | `/:id` | JWT | Sender or recipient | 개인 메시지 기록(두 사람을 대화에 연결하는 행)을 삭제합니다. 두 참여자만 호출할 수 있습니다. `{ success: true }`를 반환합니다. 찾을 수 없으면 `404`; 그 밖의 사람에게는 `401` |

## 알림 {#notifications}

기본 경로: `/messaging/notifications`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/unreadCount` | JWT | — | 현재 사용자의 읽지 않은 알림 수를 조회합니다. |
| GET | `/my` | JWT | — | 현재 사용자의 모든 알림을 조회합니다(모두 읽음으로 표시). |
| GET | `/:churchId/person/:personId` | JWT | — | 특정 사람의 알림을 조회합니다. |
| GET | `/:churchId/:id` | JWT | — | ID로 알림을 조회합니다. |
| POST | `/` | JWT | — | 알림을 생성하거나 업데이트합니다(일괄). |
| POST | `/create` | JWT | `messaging.admin` | 여러 사람에게 알림을 생성합니다. 본문: `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | 특정 사람의 모든 알림을 읽음으로 표시합니다. |
| POST | `/sendTest` | JWT | — | 테스트 푸시 알림을 보냅니다. 본문: `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | 호출자의 교회에 있는 한 사람에게 알림을 생성합니다. 본문: `{ personId, contentType, contentId, message }`. 호출자가 트리거한 사람으로 기록됩니다. 본문의 `churchId` 또는 `triggeredByPersonId`는 읽지 않습니다 |
| DELETE | `/my` | JWT | — | 현재 사용자의 모든 알림을 삭제합니다. 읽지 않은 개인 메시지를 추적하는 숨겨진 항목은 유지됩니다 |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | 알림을 삭제합니다. |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | 푸시가 그룹 구성원 중 몇 명에게 도달할지 셉니다. |
| GET | `/churchPreview` | JWT | `content.edit` | 앱을 가진 모든 사람에게 보내는 푸시가 몇 명에게 도달할지 셉니다. |
| POST | `/group/send` | JWT | `groupMembers.edit` | 지금 그룹 구성원에게 푸시를 보냅니다. |

### 예시: 알림 생성하기 {#example-create-notifications}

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

## 예약된 알림 {#scheduled-notifications}

기본 경로: `/messaging/scheduledNotifications`

미리 예약된 푸시입니다. `audience`는 `church`(앱을 가진 모든 사람, `content.edit` 필요) 또는 `group`(`groupMembers.edit`과 `groupId` 필요)입니다. 제목은 80자, 메시지는 240자로 제한됩니다. 발송 시각이 된 항목은 1분 타이머가 보냅니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | 교회의 예약된 알림과 최근 알림을 나열합니다. |
| POST | `/` | JWT | per audience | 예약된 알림을 만들거나, `id`가 설정되어 있으면 업데이트합니다. 본문: `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`. 더 이상 대기 상태가 아닌 알림을 업데이트하면 409를 반환합니다. |
| POST | `/:id/sendNow` | JWT | per audience | 대기 중인 알림을 지금 보냅니다. 이미 발송되었거나, 취소되었거나, 발송 중이면 409를 반환합니다. |
| DELETE | `/:id` | JWT | per audience | 대기 중인 알림을 취소하거나, 발송, 실패, 취소된 알림을 목록에서 제거합니다. 발송 중이면 409를 반환합니다. |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | 사용자가 보낼 수 있는 대상에 대해 발송, 실패, 취소된 알림을 모두 제거합니다. `{ deleted }`를 반환합니다. |

## 리마인더 {#reminders}

기본 경로: `/messaging/reminders`

리마인더 정의는 리마인더 엔진에 언제 그 엔티티에 붙은 사람들에게 알릴지 알려 줍니다. `entityType`은 `event`, `plan`, `task` 중 하나이며, 다른 값은 `400`을 반환합니다. 정의는 한 엔티티(`/:entityType/:entityId`)에 속하거나, 모든 엔티티가 그것을 상속받는 범위(`/scope/:entityType/:scopeId`, 계획 유형별 봉사 리마인더에 사용)에 속합니다. 정의를 저장하면 아직 대기 중인 미래 발송이 취소되고 새 발송이 즉시 예약됩니다. 엔진, 전달 채널, 기본 설정 규칙은 [알림 및 리마인더 아키텍처](../../architecture/notifications.md)를 참고하세요.

정의 본문: `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`. `offsets`는 몇 분 전인지를 나타냅니다(배열 또는 `1440,60`처럼 쉼표로 구분한 문자열, 기본값 `1440`). 각 발송 시각은 발생 날짜의 `sendLocalTime`(`HH:MM` 또는 `HH:MM:SS`, 기본값 9:00)에서 offset을 뺀 시각입니다. `timeZone`은 IANA 시간대이며, 없으면 교회의 시간대를 씁니다. `channels`는 `push`, `email`, `in_app`, `sms`로 이루어진 배열 또는 쉼표로 구분한 목록입니다. `enabled`의 기본값은 `true`입니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | 한 엔티티에 저장된 리마인더 정의를 나열 |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | 범위에 저장된 정의를 나열 |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | 저장하기 전에 행사 리마인더를 미리 봅니다: `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`. `scope`는 `registrants` 또는 `group`, `unlinkedAttendeeCount`는 사람 기록이 없는 등록 참석자 수(등록자 범위에서만), `nextFires`는 다음 14일 안의 발생에 대해 최대 다섯 개의 발송 시각(ISO)을 나열합니다. 기본값: `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00`, 교회의 시간대. 알 수 없는 행사이면 `scope: "none"`과 함께 0을 반환 |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | 교회의 최근 리마인더 발생 50건(대기, 발송, 취소, 실패), 발송 시각이 최신인 순 |
| GET | `/mute?entityType=` | JWT | — | 현재 사용자의 엔티티별 음소거 설정. 선택적으로 하나의 `entityType`(예: `group`)으로 좁힘. 사용자가 사람과 연결되어 있지 않으면 `[]` |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | 엔티티의 리마인더 정의를 만들거나 업데이트(기존 정의는 덮어씀). 문자를 보내지 않던 정의에 `sms` 채널을 추가하려면 `texting.send`도 필요하며, 없으면 `401`. 저장된 정의를 반환 |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | 범위 수준의 정의를 만들거나 업데이트. 범위마다 리마인더 하나와, 그 옆에 최대 하나의 리더 공백 경보(`recipientMode: "leaderGaps"`)를 가질 수 있으며, 본문의 `recipientMode`가 둘 중 저장할 것을 결정. `sms` 추가에 대한 `texting.send` 규칙은 같음 |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | 엔티티에 저장된 리마인더를 정의의 채널을 통해 수신자에게 즉시 보냅니다. 정의가 저장되어 있고 활성화되어 있어야 하며(아니면 `400`), 채널에 `sms`가 포함되어 있으면 호출자에게 `texting.send`도 필요합니다(`401`). 예약된 발송은 그대로 남아 계속 나갑니다. 이렇게 보낸 이메일도 교회의 이메일 발송 한도에 포함됩니다. `{ sent, textsSent, textsSkipped }`를 반환: `sent`는 알림을 받은 수신자 수이고, `textsSkipped`는 문자를 받지 않은 수신자 수로, 예를 들어 문자 알림을 켜지 않았거나, 수신 거부했거나, 휴대폰 번호가 없거나, 교회에 문자 제공업체가 없는 경우를 포함합니다. 범위 수준의 정의는 이 방식으로 보낼 수 없음 |
| POST | `/mute` | JWT | — | 현재 사용자의 한 엔티티에 대한 알림 수준을 설정. 본문: `{ entityType, entityId, level? }`, `level`은 `all`(기본값), `mentions`, `muted` 중 하나. 같은 엔티티에 다시 저장하면 수준이 업데이트됨. `entityType` 또는 `entityId`가 없으면 `400` |
| DELETE | `/:defId` | JWT | `content.edit` | 정의를 삭제하고 대기 중인 발생을 취소. 찾을 수 없으면 `404` |

## 알림 설정 {#notification-preferences}

기본 경로: `/messaging/notificationpreferences`

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/categories` | JWT | — | 알림 카테고리를 기본 채널 및 허용 채널과 함께 나열합니다. |
| GET | `/my` | JWT | — | 현재 사용자의 알림 설정을 조회합니다(없으면 기본값을 자동 생성). |
| POST | `/` | JWT | — | 현재 사용자의 설정을 저장합니다. 본문: `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay` 중 아무거나, 그리고 선택 사항인 `overrides: [{ categoryKey, channel, optedIn }]`(channel은 `push`, `email`, `in_app`, `sms` 중 하나일 수 있으며, 잠긴 카테고리는 무시됩니다). `allowSms`는 구성원이 문자 알림에 동의했는지를 나타냅니다. 이전 방식의 행 배열 본문도 여전히 허용됩니다. |
| GET | `/person/:personId/sms` | JWT | `texting.send` | 한 사람의 문자 알림 동의 상태를 읽습니다: `{ allowSms }`(사람에게 저장된 설정이 없으면 `false`) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | 한 사람의 문자 알림 동의를 대신 설정합니다. 본문: `{ allowSms }`. `allowSms`만 바뀌며, 사람에게 설정 행이 없으면 만듭니다. `{ allowSms }`를 반환 |

## 연결 {#connections}

기본 경로: `/messaging/connections`

채팅, 그룹 대화, 개인 메시지, 라이브 스트리밍을 위한 WebSocket/실시간 연결을 관리합니다. 엔드투엔드 프로토콜은 [실시간 아키텍처](../../realtime.md)를 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | 대화의 모든 연결을 조회합니다. |
| POST | `/` | Public | — | 연결을 등록합니다(일괄). 대화에 참석 방송을 트리거합니다. 본문 항목: `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | 소켓 ID로 연결의 표시 이름을 업데이트합니다. 본문: `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | 대화에서 연결을 제거합니다. 참석 방송을 트리거합니다. |

## 기기 {#devices}

기본 경로: `/messaging/devices`

푸시 알림과 콘텐츠 연결(예: TV에 표시되는 Lessons 앱)을 위한 기기 등록을 관리합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| POST | `/enroll` | JWT | — | 기기를 등록하거나 업데이트합니다(모바일 푸시 등록). FCM 토큰이나 기기 ID로 일치시킵니다. |
| POST | `/enrollAnon` | Public | — | 익명 기기를 등록하고 4자리 연결 코드를 생성합니다. |
| POST | `/` | Public | — | 기기를 저장합니다(일괄). |
| GET | `/pair/:pairingCode` | JWT | — | 연결 코드로 기기를 연결합니다. 콘텐츠를 할당하려면 선택적으로 `?contentType=&contentId=`를 사용합니다. |
| GET | `/status/:deviceId` | Public | — | 기기의 연결 상태를 확인합니다. |
| GET | `/:churchId` | JWT | — | 교회의 모든 기기를 조회합니다. |
| GET | `/:churchId/person/:personId` | JWT | — | 사람의 모든 기기를 조회합니다. |
| GET | `/:churchId/:id` | JWT | — | ID로 기기를 조회합니다. |
| DELETE | `/:churchId/:id` | JWT | — | 기기를 삭제합니다. |

### 예시: 기기 등록하기 {#example-enroll-a-device}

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

## 기기 콘텐츠 {#device-contents}

기본 경로: `/messaging/devicecontents`

연결된 기기의 콘텐츠 할당을 관리합니다(예: TV에 어떤 수업이 표시되는지).

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | 기기의 콘텐츠 할당을 조회합니다. |
| POST | `/` | JWT | — | 기기 콘텐츠 할당을 저장합니다(일괄). |
| DELETE | `/:id` | JWT | — | 기기 콘텐츠 할당을 삭제합니다. |

## 웹 푸시 {#web-push}

기본 경로: `/messaging/webpush`

브라우저 푸시 구독(VAPID 키를 쓰는 W3C Web Push)입니다. 구독은 모바일 푸시 등록과 나란히 기기 기록으로 저장됩니다. 키, 클라이언트 도우미, 서비스 워커 처리 방법은 [웹 푸시 알림](../../web-push.md)을 참고하세요.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`: 서버의 VAPID 공개 키(설정되지 않았으면 `""`)와 웹 푸시가 구성되었는지 여부. 두 VAPID 키가 모두 있을 때 구성된 것으로 봅니다 |
| POST | `/subscribe` | JWT | — | 현재 사용자의 브라우저 구독을 저장합니다. 본문: `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`. `endpoint`는 공개 호스트의 `https` URL이어야 하며, `appName`의 기본값은 `B1AppPwa`입니다. 교회의 기기 중 그 구독 또는 엔드포인트를 이미 가진 것을 업데이트하고(없으면 새로 만듦), 호출자에게 연결하며, 같은 엔드포인트를 가진 교회의 다른 기기 행은 제거합니다. `{ success: true, id }`를 반환하며, 잘못된 본문은 `200`과 `{ success: false, error: "invalid subscription" }`를 반환 |
| POST | `/unsubscribe` | Public | — | 어느 교회에 있든 구독 엔드포인트를 가진 기기 행을 모두 삭제합니다. 본문: `{ endpoint }`, 40자 이상의 `https` URL이어야 함(아니면 `{ success: false }`). 로그인이 필요 없으며, 엔드포인트 URL을 알고 있다는 것이 유일한 확인입니다. `{ success: true }`를 반환 |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | 기기 ID로 구독을 삭제합니다. `{ success: true }`를 반환합니다. 기기가 호출자의 것이 아니거나 없으면 `401` |

## 문자 {#texting}

기본 경로: `/messaging/texting`

SMS 및 WhatsApp 문자 제공업체, 그룹 문자 메시지, 전달 추적을 관리합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | 교회의 문자 제공업체를 조회합니다(자격 증명은 가려집니다). |
| GET | `/status` | JWT | — | `{ enabled, channel }` — 교회에 활성화된 문자 제공업체가 있는지, 그리고 그 문자가 `sms`로 나가는지 `whatsapp`으로 나가는지 여부입니다. 로그인한 교회 사용자라면 누구나 호출할 수 있으며, 문자를 보낼 수 있을 때만 **문자** 옵션을 표시하는 데 사용합니다. |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` — 제공업체에 붙여넣을 교회의 수신(STOP) 웹훅 URL과, WhatsApp에서 Meta가 요구하는 검증 토큰입니다. |
| GET | `/inbound/:churchId/:token` | Public | — | WhatsApp용 Meta 웹훅 확인입니다. 경로의 토큰과 `hub.verify_token`이 모두 교회와 일치하면 `hub.challenge`를 일반 텍스트로 반환하며, 그렇지 않으면 `403`을 반환합니다. |
| POST | `/inbound/:churchId/:token` | Public | — | 제공업체의 수신 메시지 웹훅입니다. `token`은 교회 ID의 HMAC입니다(일치하지 않으면 `401`). 정확히 중지 단어(`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`)인 답장은 그 휴대폰 번호를 가진 모든 사람을 `smsOptedOut`으로 표시하고 `allowSms`를 끄며, `{ optedOut: <count> }`를 반환합니다. `START` 또는 `UNSTOP` 답장은 그 사람들의 `smsOptedOut`을 해제하고 `{ optedIn: <count> }`를 반환하며, `allowSms`를 다시 켜지는 않습니다. 그 밖의 답장은 `{ optedOut: 0 }`을 반환합니다. WhatsApp 웹훅(`object: "whatsapp_business_account"`)은 여러 답장과 전달 실패를 한 번에 담을 수 있으며 `{ optedOut, optedIn, failed }`를 반환합니다. |
| GET | `/whatsapp/number` | JWT | `texting.send` | Meta가 보고하는 교회의 WhatsApp 번호: `{ displayNumber, verifiedName, status }`. 등록되면 `status`는 `CONNECTED`입니다. Meta에 연결할 수 없으면 `{ error: "number_unavailable" }`. 교회의 제공업체가 WhatsApp이 아니면 `400` |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | 문자를 보낼 수 있도록 번호를 Meta에 등록합니다. 본문: `{ pin }`(6자리, 저장되지 않음). `{ success: true }`를 반환하거나, Meta의 메시지와 함께 `400`을 반환합니다. 자동으로 다시 시도하지 마세요. Meta는 72시간 동안 10회까지만 시도를 허용합니다 |
| GET | `/whatsapp/templates` | JWT | `texting.send` | 교회의 WhatsApp 템플릿: `{ templates, starters, languages }`. `starters`는 B1이 제출할 수 있는 일반 템플릿입니다. Meta에 연결할 수 없으면 `templates`는 비어 있고 `error`는 `templates_unavailable`입니다. 교회의 제공업체가 WhatsApp이 아니면 `400` |
| POST | `/whatsapp/templates` | JWT | `texting.send` | 일반 템플릿을 검토를 위해 Meta에 제출하고, 앱을 계정의 웹훅에 구독시킵니다. 본문: `{ starter, language }`이며, `starter`는 `notice` 또는 `announcement`, `language`는 `en`, `fr`, `pt_PT`, `sw` 중 하나입니다. `{ status }`를 반환하며, 템플릿은 수락되었지만 구독이 실패한 경우에는 `webhookError`도 포함합니다. 템플릿이 거부되면 Meta의 메시지와 함께 `400`을 반환합니다 |
| GET | `/credits` | JWT | — | 교회의 문자 크레딧 상태. 활성화된 문자 제공업체가 없으면 `{ configured: false, supported: false }`. MinistryStuff 이외의 제공업체이면 `{ configured: true, supported: false }`. MinistryStuff이면 `{ configured: true, supported: true }`와 그 서비스가 보고하는 크레딧 필드, 잔액을 가져올 수 없으면 `hasCredits: false, error: "unavailable"`. 읽기 전용이며 크레딧을 사용하지 않음 |
| GET | `/preview/:groupId` | JWT | `texting.send` | 그룹 문자의 수신자를 미리 봅니다(대상, 수신 거부, 전화번호 없음 수). |
| POST | `/preview` | JWT | `texting.send` | 특정 사람들에게 보낼 문자의 수신자를 미리 봅니다. 본문: `{ personIds }`. 개수만 반환합니다: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`. 휴대폰 번호를 공유하는 사람은 `eligibleCount`에 한 번만 셉니다. 아무것도 보내지 않습니다 |
| GET | `/sent` | JWT | `texting.send` | 교회의 발송된 모든 문자 기록을 조회합니다. |
| GET | `/sent/:id/details` | JWT | `texting.send` | 수신자별 전달 로그와 함께 발송된 문자를 조회합니다. |
| POST | `/providers` | JWT | `texting.send` | 문자 제공업체를 저장합니다(일괄). API 자격 증명을 암호화합니다. |
| POST | `/send` | JWT | `texting.send` | 그룹의 대상 구성원 또는 특정 사람들에게 SMS를 보냅니다. 본문: `{ groupId, message }` 또는 `{ personIds, message }`(둘 다 보내면 `groupId`를 사용). 병합 필드(`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`)는 수신자마다 해석됩니다. 발송이 약 10초 넘게 걸리면 백그라운드에서 계속 진행됩니다([오래 걸리는 발송](#sends-that-take-longer) 참고). 본문이 불완전하거나, 교회에 활성화된 문자 제공업체가 없거나, 대상 수신자가 없거나, 크레딧 부족으로 모든 발송이 실패하면 `400`(`{ error: "insufficient_credits" }`) |
| GET | `/send/:jobId` | JWT | `texting.send` | 그룹 문자의 진행 상황으로, `/send` 응답과 같은 형태. 알 수 없는 작업이면 `404` |
| POST | `/sendPerson` | JWT | `texting.send` | 한 사람에게 SMS를 보냅니다. 본문: `{ personId, message, personName? }`. 문자는 사람 기록의 휴대폰 번호로 가며, 본문의 `phoneNumber`는 무시합니다. 병합 필드가 해석되며, 해석된 텍스트가 기록됩니다. `{ recipientCount, successCount, failCount }`를 반환하며, 제공업체의 발송이 실패하면 `error`를 함께 반환(여전히 `200`). 사람을 찾을 수 없으면 `404`; `personId` 또는 `message`가 없거나, 사람에게 휴대폰 번호가 없거나 문자 수신을 거부했거나, 교회에 활성화된 문자 제공업체가 없거나, 크레딧이 부족하면(`{ error: "insufficient_credits" }`) `400` |
| DELETE | `/providers/:id` | JWT | `texting.send` | 문자 제공업체를 삭제합니다. |

### 예시: 그룹 문자 보내기 {#example-send-group-text}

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

### 오래 걸리는 발송 {#sends-that-take-longer}

이것은 `POST /messaging/texting/send`와 `POST /messaging/emailTemplates/send`에 적용됩니다. 요청은 약 10초 동안 발송한 뒤 응답합니다. `finished`가 `false`이면 `pendingCount`명이 아직 기다리고 있으며, 1분 타이머가 나머지를 발송합니다. 진행 상황은 같은 기본 경로 아래의 `GET /send/:jobId`를 폴링하여 확인하세요. `/send`를 다시 호출하지 마세요.

재시도를 안전하게 하려면 메시지마다 새로운 `sendKey`(영문자, 숫자, `-`, `_`로 이루어진 16~64자)를 전달하세요. 같은 키로 보낸 두 번째 요청은 다시 발송하지 않고 첫 번째 작업의 진행 상황을 반환합니다.

## 이메일 템플릿 {#email-templates}

기본 경로: `/messaging/emailTemplates`

재사용 가능한 이메일 템플릿을 관리하고, 그룹에 템플릿 이메일을 보냅니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 교회의 모든 이메일 템플릿을 조회합니다. |
| GET | `/:id` | JWT | — | ID로 단일 이메일 템플릿을 조회합니다. |
| GET | `/mergeFields` | JWT | — | 템플릿에서 사용할 수 있는 병합 필드 목록: `[{ key, label }]`, 예: `{ key: "{{firstName}}", label: "First Name" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | 교회의 그룹 이메일 상태입니다: `{ approved, paused, remaining, requested }`. B1Admin의 이메일 보내기 대화상자와 워크플로의 **이메일 보내기** 동작이 이메일이 발송되지 않을 때 경고하는 데 사용합니다. |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | 지원팀에 교회의 그룹 이메일 승인을 요청합니다(교회당 주 1회 이하). |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | 그룹의 이메일 전달 미리 보기(대상 수신자 수, 이메일이 없는 구성원, 그리고 `optedOutCount`: 그룹 이메일 수신을 거부한 구성원) |
| POST | `/preview` | JWT | `groupMembers.edit` | 특정 사람들에게 보낼 이메일 전달 미리 보기. 본문: `{ personIds }`. `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`를 반환. 아무것도 보내지 않음 |
| POST | `/` | JWT | `groupMembers.edit` | 이메일 템플릿을 만들거나 업데이트합니다(일괄). |
| POST | `/send` | JWT | `groupMembers.edit` | 그룹의 구성원 또는 특정 사람들에게 템플릿 이메일을 보냅니다. 본문: `{ subject, htmlContent, groupId }` 또는 `{ subject, htmlContent, personIds }`(둘 다 보내면 `groupId`를 사용), 그리고 선택 사항인 `sendCopy`로 보낸 사람에게 사본을 이메일로 보낼 수 있습니다. 한 건 이상 발송된 뒤에는 응답에 `copySent`(true 또는 false)가 포함됩니다. `subject` 또는 `htmlContent`가 없거나, `groupId`와 `personIds`가 모두 없거나, 이메일 주소가 있는 수신자가 없거나, 이메일 주소가 있는 모든 사람이 그룹 이메일 수신을 거부했으면 `400`. 발송이 약 10초 넘게 걸리면 백그라운드에서 계속 진행됩니다([오래 걸리는 발송](#sends-that-take-longer) 참고). 교회가 그룹 이메일 승인을 받지 않았으면 `403`(`code: "emailNotApproved"`). 교회에 그룹 이메일이 일시 중지되어 있으면 `429`(`code: "emailPaused"`), 발송이 교회의 현재 발송 한도를 넘으면 `429` |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | 그룹 이메일의 진행 상황으로, `/send` 응답과 같은 형태. 알 수 없는 작업이면 `404` |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | 이메일 템플릿을 삭제합니다. `churchId` 세그먼트는 경로에 필요하지만 사용되지 않습니다. 템플릿은 호출자 자신의 교회에서 삭제됩니다 |

### 예시: 그룹에 이메일 보내기 {#example-send-email-to-group}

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

**지원되는 병합 필드:** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## 수신 거부 {#unsubscribe}

기본 경로: `/messaging/unsubscribe`

그룹 이메일의 **Unsubscribe** 링크 뒤에 있는 페이지입니다. 경로에 포함된 서명된 토큰이 인증 수단이며 만료되지 않습니다. 수신자의 **Group Email** 설정만 바뀌며, 같은 이메일 주소를 쓰는 교회 내 다른 사람의 설정도 함께 바뀝니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | Public | — | 사람에게 확인을 요청하는 HTML 페이지. 아무것도 바꾸지 않음. 메일 스캐너가 모든 링크를 열기 때문. 토큰이 잘못되면 `400` |
| POST | `/:churchId/:personId/:token` | Public | — | 수신 거부, 또는 `?action=subscribe`로 다시 구독. HTML 페이지를 반환. 메일 앱은 자체 원클릭 Unsubscribe 버튼(RFC 8058)을 위해 이것을 호출 |

## 차단된 IP {#blocked-ips}

기본 경로: `/messaging/blockedips`

(레거시) 라이브 스트리밍 채팅을 위한 IP 차단입니다. B1App 클라이언트는 더 이상 `POST /`를 호출하지 않습니다. IP 차단은 통합 전달 마이그레이션에서 제거되었습니다. `/clear` 경로는 스트리밍 서비스가 저장될 때 `StreamingServiceController`가 서버 간으로 여전히 호출합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | (레거시) 차단된 IP를 저장합니다(일괄). 활성 클라이언트가 없습니다. |
| POST | `/clear` | JWT | — | 특정 서비스의 모든 차단된 IP를 지웁니다. 본문: `[{ serviceId, churchId }]` |

## 전달 로그 {#delivery-logs}

기본 경로: `/messaging/deliverylogs`

발송된 메시지(SMS, 푸시 알림, 이메일)의 전달 상태를 추적합니다.

| 메서드 | 경로 | 인증 | 권한 | 설명 |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | 콘텐츠 유형과 ID로 전달 로그를 조회합니다. |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | 사람의 전달 로그를 조회합니다. 선택적으로 `?startDate=&endDate=`로 필터링합니다. |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | 사람의 가장 최근 이메일 이벤트가 반송이었는지 여부: `{ bounced: false }`, 또는 `{ bounced: true, address, date }`. 전체 전달 로그를 노출하지 않고 프로필에 반송 경고를 표시합니다 |
| GET | `/person/:personId/failures` | JWT | `people.edit` | 사람의 최근 실패 전달 25건, 최신순: `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`. 메시지 내용은 반환하지 않습니다 |
| GET | `/recent` | JWT | `messaging.admin` | 교회의 최근 전달 로그를 조회합니다. 선택적으로 `?limit=`(기본값 100, 최대 500)을 사용합니다. |
| GET | `/:id` | JWT | Own record or `messaging.admin` | ID로 전달 로그를 조회합니다. |

## 관련 문서 {#related-pages}

- [실시간 아키텍처](../../realtime.md) -- WebSocket 프로토콜, 룸 구독, 통합 전달 프레임워크
- [웹 푸시 알림](../../web-push.md) -- 브라우저 푸시 등록과 전달
- [알림 및 리마인더 아키텍처](../../architecture/notifications.md) -- 전달 경로, 리마인더 엔진, 알림 설정
- [멤버십 엔드포인트](./membership.md) -- 사람, 그룹, 역할, 핵심 신원
- [출석 엔드포인트](./attendance.md) -- 예배와 방문 추적
- [인증 및 권한](./authentication.md) -- 로그인 흐름, JWT, OAuth, 권한 모델
- [모듈 구조](../module-structure.md) -- 코드 구성 패턴
