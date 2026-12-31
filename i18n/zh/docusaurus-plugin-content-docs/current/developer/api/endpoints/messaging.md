---
title: "消息接口"
description: "ChurchApps 消息 API 端点参考：对话、备注访问规则、通知、提醒、网页推送、短信、电子邮件模板和设备。"
---

# 消息接口

<div class="article-intro">

消息模块负责管理实时对话、聊天消息、推送通知（移动端和浏览器网页推送）、定时提醒、短信/电子邮件投递、WebSocket 连接、私信、设备注册以及短信服务商。它为所有 ChurchApps 应用提供通信层，既用于直播聊天，也用于异步通知。

</div>

**基础路径：** `/messaging`

## 对话 {#conversations}

基础路径：`/messaging/conversations`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | 通过逗号分隔的 ID 加载对话，包含首条和末条消息 |
| GET | `/messages/:contentType/:contentId` | JWT | — | 加载某内容的对话及分页消息（`?page=&limit=`） |
| GET | `/posts` | JWT | — | 获取当前用户所在小组的帖子类型对话。私信对话线程从不包括在内 |
| GET | `/posts/group/:groupId` | JWT | — | 获取特定小组的帖子类型对话 |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | B1 管理后台备注页面中，所有记录的最新备注。`section` 为 `people`、`groups`、`events` 或 `workflows`（否则返回 400）；`limit` 默认为 25（最大 100）；`before` 为上一页的游标。每条备注仍需通过其所属类型的规则检查（人员编辑 / 机密备注权限、小组领袖、活动查看者、工作流卡片查看者），因此调用方只能看到其有权打开的备注。备注文本截取前 300 个字符 |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | 活动申请讨论的消息数量：每个有讨论串的申请返回一行 `{ eventId, postCount }`。最多 200 个以逗号分隔的活动 ID。日历工作人员（Content Edit 或 Calendars Admin）可获得全部 ID；其他人仅能获得自己提交的申请 |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | 获取或创建某内容当前的对话（自动解密 contentId） |
| GET | `/:churchId/:contentType/:contentId` | Public | — | 按内容类型和 ID 加载对话 |
| GET | `/:churchId/:id` | Public | — | 按 ID 加载单个对话 |
| POST | `/` | JWT | — | 创建或更新对话（批量）。若要以 `groupId` 开始对话，调用者必须属于该小组或拥有 `content.edit` |
| POST | `/start` | JWT | — | 以一条初始评论消息开始新对话。规则与 `POST /` 相同 |
| POST | `/ensure` | JWT | — | 获取或创建教会直播聊天室的公共对话。请求体：`{ contentType, contentId }`，其中 `contentType` 必须为 `streamingLive`。返回该 `contentId` 当前的对话；若不存在则创建（公开，允许匿名发帖）。未登录时返回 `401`；`contentType` 为其他值或缺少 `contentId` 时同样返回 `401` |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | 删除对话 |

### 私信访问控制 {#private-message-access-control}

`contentType: "privateMessage"` 的对话只能由其中的两个人阅读和发帖。任何权限都不授予访问权，包括 `content.edit`：工作人员无法通过本页面的任何路由阅读、编辑或删除私信或其线程。此类调用将返回 `401`，返回列表的路由会省略私信线程。`GET /current/:churchId/privateMessage/:contentId` 始终返回 `401`；请改用对话 ID 打开线程。

### 人员备注访问控制 {#person-notes-access-control}

`contentType: "person"`（人员记录上的备注选项卡）或 `contentType: "personConfidential"`（机密备注板块）的对话，会在每条读取和写入路径上受到限制，包括上述原本公开的路由 -- 对于这些内容类型，它们会返回 `401`。`person` 需要 MembershipApi 的 **人员 / 编辑** 权限；`personConfidential` 需要 **人员 / 查看机密备注** 权限。对于限定范围的 API 密钥，`people:write` 同时包含这两项操作（该密钥的用户仍须拥有底层角色权限）。

### 小组和活动备注访问控制 {#group-and-event-notes-access-control}

另外两种备注内容类型同样在每条读取和写入路径上受到限制（包括上述公开路由），并且绝不对匿名用户开放发布：

- **`groupNote`**（`contentId` 为小组 ID）-- 小组上的**领袖备注**信息流。只有该小组的领袖（JWT 中的 `leaderGroupIds`）可以读取或发布。任何员工权限都不授予访问权，包括 `content.edit` 以及小组成员相关权限。
- **`eventNote`**（`contentId` 为活动 ID）-- 日历活动上的备注。拥有 `content.edit` 或 **日历 / 管理员** 权限的员工始终可以读取和发布。否则，访问权限取决于活动的 `notesViewRole`（读取）和 `notesPostRole`（发布）：`staff`（默认值，字段为 `null` 时使用）不允许其他任何人访问，`leaders` 允许活动所属小组的领袖访问，`members` 允许活动所属小组的成员和领袖访问。没有 `groupId` 的活动仅限员工访问。

### 工作流卡片备注访问控制 {#workflow-card-notes-access-control}

`contentType: "workflowCard"`（工作流卡片上的备注，其中 `contentId` 为卡片的任务 ID）的对话，仅能由有权打开该卡片的人读取和写入：具有 DoingApi **任务 / 查看** 权限的用户，或该卡片所分配、创建或关于的人员或小组。其他人在每条读取路径上（包括上述公开路由）都会收到 `401`。卡片的对话通过卡片本身使用 `POST /doing/tasks/:id/conversation`（请求体 `{ "conversationId": "..." }`；首次关联的对话生效）进行关联，卡片的编辑者及其负责人均可调用该接口。

### 示例：发起对话 {#example-start-a-conversation}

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

## 消息 {#messages}

基础路径：`/messaging/messages`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | 加载某对话的所有消息 |
| GET | `/catchup/:churchId/:conversationId` | Public | — | 加载某对话的所有消息（直播聊天的公开追赶接口） |
| GET | `/:churchId/:id` | Public | — | 按 ID 加载单条消息 |
| POST | `/` | JWT | — | 保存消息（批量）。发送实时更新并触发通知。新消息始终以已登录人员的身份保存，无论发送的是什么 `personId`。更新已有消息需为其作者或拥有 `content.edit` 权限（私信中仅限作者）；其作者和对话不可更改。找不到消息时返回 `404` |
| POST | `/send` | Public | — | 发送消息（批量，公开）。通过 WebSocket 发送实时更新并触发通知 |
| POST | `/setCallout` | JWT | — | （旧版）实时广播提示消息。目前没有活跃客户端；直播聊天已不再渲染提示 |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | 开始上传聊天附件。请求体：`{ conversationId, fileName, mimeType, size }`。仅限一个不超过 10 MB 的 PDF、JPG 或 PNG，且只能用于 `group`、`groupAnnouncement` 和 `privateMessage` 对话，并且仅当教会已连接 Google Drive、Dropbox 或 OneDrive 时可用。返回 `{ upload, uploadToken, fileName }`；浏览器会将文件发送至 `upload`。返回 `400` 并附 `unsupported_file_type`、`file_too_large`、`storage_not_connected` 或 `storage_provider_error`；调用者无法在该处发帖时返回 `401`；每小时上传 60 次后返回 `429` |
| POST | `/attachments` | JWT | Can post to the conversation | 登记已上传的文件。请求体：`{ conversationId, uploadToken, fileName }`。系统会检查文件大小和开头字节，不良文件会被删除（返回 `400` 及 `invalid_file`）。返回 `{ id, fileName, fileType, size }`。请在消息的 `content` 中放置一个指向教会 B1 网站上 `/mobile/attachment/{id}` 的链接 |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | 获取 `{ url, fileName, fileType }` 以打开附件。Dropbox 和 OneDrive 的链接有效期较短。调用者无法读取该对话时返回 `401`；文件已不存在时返回 `404` |
| POST | `/:messageId/reactions` | JWT | Conversation participant | 切换当前用户的表情回应。请求体：`{ emoji }`。若用户尚未以该表情回应则添加，若已回应则移除，并向对话广播 `reaction` 事件。返回 `{ messageId, emoji, added }`。允许的对象包括：小组动态中的小组成员（包括无法发帖的动态）、私信中的两位参与者、主持聊天中拥有 `chat.host` 权限的主持人、可向该备注发帖或打开该工作流卡片或任务的任何人、公开直播聊天室中任何已登录的教会用户，以及除私信外任何位置的 `content.edit` 工作人员；否则返回 `401`。缺少 `emoji` 时返回 `400`；找不到消息或其对话时返回 `404` |
| DELETE | `/:id` | JWT | Author or moderator | 删除消息并实时广播删除事件。`404` 表示未找到该消息；若调用者既不是作者也无管理权限，则返回 `401`。参见[消息管理](#message-moderation) |

### 消息管理 {#message-moderation}

以下人员可以删除消息：

- 消息的作者；
- 拥有 `content.edit` 权限的员工（除私信外的全教会范围）；
- **小组领袖**，适用于 `contentType` 为 `group` 或 `groupAnnouncement`、且 `contentId` 为其所领导小组的对话（JWT 中的 `leaderGroupIds`）。

活动申请讨论（`contentType` 为 `eventRequest`、`contentId` 为活动 ID）仅由日历工作人员（Content Edit 或 Calendars Admin）和提出该活动申请的人员读取和写入。它们与活动的 `eventNote` 工作人员备注分开。申请人只能删除自己的消息；日历工作人员可以删除讨论串中的任何消息。

人员备注对话（`person` / `personConfidential`）永远不由领袖管理 -- 它们使用备注权限（`people.edit`、`people.viewConfidentialNotes`）。

领袖只能删除，不能编辑：重写其他成员的消息仍仅限于作者和拥有 `content.edit` 权限的员工。

### 示例：发送消息 {#example-send-a-message}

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

## 私信 {#private-messages}

基础路径：`/messaging/privatemessages`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 加载当前用户的所有私信（包括每个对话的最后一条消息，并将所有消息标记为已读） |
| GET | `/existing/:personId` | JWT | — | 查找与特定人员已有的私人对话 |
| GET | `/:id` | JWT | — | 按 ID 加载私信（若发给当前用户，则清除通知） |
| POST | `/` | JWT | — | 发送私信（批量）。会向接收者触发推送通知 |
| DELETE | `/:id` | JWT | Sender or recipient | 删除私信记录（将两位参与者与其对话关联起来的那一行）。只有其两位参与者可以调用。返回 `{ success: true }`。未找到时返回 `404`；其他人调用则返回 `401` |

## 通知 {#notifications}

基础路径：`/messaging/notifications`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/unreadCount` | JWT | — | 获取当前用户的未读通知数量 |
| GET | `/my` | JWT | — | 加载当前用户的所有通知（并将其全部标记为已读） |
| GET | `/:churchId/person/:personId` | JWT | — | 加载特定人员的通知 |
| GET | `/:churchId/:id` | JWT | — | 按 ID 加载通知 |
| POST | `/` | JWT | — | 创建或更新通知（批量） |
| POST | `/create` | JWT | `messaging.admin` | 为多人创建通知。请求体：`{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | 将某人的所有通知标记为已读 |
| POST | `/sendTest` | JWT | — | 发送测试推送通知。请求体：`{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | 为调用者所在教会中的一位人员创建通知。请求体：`{ personId, contentType, contentId, message }`。调用者会被记录为触发该通知的人员。请求体中的 `churchId` 或 `triggeredByPersonId` 不会被读取 |
| DELETE | `/my` | JWT | — | 删除当前用户的所有通知。用于跟踪未读私信的隐藏条目会被保留 |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | 删除通知 |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | 统计推送将覆盖该小组的多少名成员 |
| GET | `/churchPreview` | JWT | `content.edit` | 统计向所有安装了应用的人发送推送将覆盖多少人 |
| POST | `/group/send` | JWT | `groupMembers.edit` | 立即向小组成员发送推送 |

### 示例：创建通知 {#example-create-notifications}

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

## 定时通知 {#scheduled-notifications}

基础路径：`/messaging/scheduledNotifications`

提前安排的推送。`audience` 可以是 `church`（所有安装了应用的人；需要 `content.edit`）或 `group`（需要 `groupMembers.edit` 并提供 `groupId`）。标题限制为 80 个字符，消息限制为 240 个字符。到期的记录会由每分钟运行的定时器发送。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | 列出教会的已安排及近期通知 |
| POST | `/` | JWT | per audience | 创建定时通知；若设置了 `id` 则更新该通知。请求体：`{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`。若更新的通知已不再处于待发送状态，则返回 409 |
| POST | `/:id/sendNow` | JWT | per audience | 立即发送待发送的通知。若已发送、已取消或正在发送中，则返回 409 |
| DELETE | `/:id` | JWT | per audience | 取消待发送的通知，或从列表中移除已发送、失败或已取消的通知。正在发送时返回 409 |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | 删除用户可发送至的受众中所有已发送、失败和已取消的通知。返回 `{ deleted }` |

## 提醒

基础路径：`/messaging/reminders`

提醒定义会告诉提醒引擎：何时通知附属于某实体的人员。`entityType` 为 `event`、`plan` 或 `task`；其他值返回 `400`。定义要么属于单个实体（`/:entityType/:entityId`），要么属于一个作用域，该作用域下的所有实体都会继承该定义（`/scope/:entityType/:scopeId`，用于按计划类型设置的服事提醒）。保存定义会取消其尚未到期的待发送提醒，并立即安排新的提醒。关于引擎、投递渠道和偏好规则，请参见[通知与提醒架构](../../architecture/notifications.md)。

定义的请求体：`{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`。`offsets` 为提前的分钟数（数组或逗号分隔的字符串，例如 `1440,60`；默认 `1440`），每次发送时间为该场次当日的 `sendLocalTime`（`HH:MM` 或 `HH:MM:SS`，默认 9:00）减去该偏移量。`timeZone` 为 IANA 时区，未设置时使用教会的时区。`channels` 为数组或逗号分隔的列表，可包含 `push`、`email`、`in_app` 和 `sms`。`enabled` 默认为 `true`。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | 列出为某一实体保存的提醒定义 |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | 列出为某一作用域保存的定义 |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | 在保存活动提醒之前进行预览：`{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`。`scope` 为 `registrants` 或 `group`；`unlinkedAttendeeCount` 统计没有人员记录的已报名参与者（仅限报名人员范围）；`nextFires` 列出未来 14 天内场次的最多五个发送时间（ISO 格式）。默认值：`recipientMode=auto`、`offsets=1440`、`sendLocalTime=09:00:00`、教会的时区。未知活动返回零计数，且 `scope: "none"` |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | 教会最近的 50 条提醒场次记录（待发送、已发送、已取消或失败），按发送时间由晚到早排序 |
| GET | `/mute?entityType=` | JWT | — | 当前用户自己对各实体的静音设置，可选按一个 `entityType` 缩小范围（例如 `group`）。当用户未关联到某人员时返回 `[]` |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | 创建或更新该实体的提醒定义（会覆盖该实体已有的定义）。若为定义添加 `sms` 渠道而该定义此前不发送短信，还需要 `texting.send` 权限，否则返回 `401`。返回保存后的定义 |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | 创建或更新作用域级定义。每个作用域拥有一条提醒，以及至多一条小组缺口提醒（`recipientMode: "leaderGaps"`）；请求体中的 `recipientMode` 决定保存的是哪一种。添加 `sms` 渠道同样需要 `texting.send` 权限 |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | 立即通过该定义的渠道向其接收者发送该实体已保存的提醒。定义必须已保存且已启用（否则返回 `400`）；当其渠道包含 `sms` 时，调用者还需要 `texting.send` 权限（否则返回 `401`）。已安排的发送保持不变，仍会照常发出。以此方式发送的电子邮件计入教会的电子邮件发送上限。返回 `{ sent, textsSent, textsSkipped }`：`sent` 为已通知的接收者人数，`textsSkipped` 统计未收到短信的接收者人数，例如其未开启短信提醒、已退订、没有手机号码，或教会没有短信服务商。作用域级定义无法通过此方式发送 |
| POST | `/mute` | JWT | — | 设置当前用户对某一实体的通知级别。请求体：`{ entityType, entityId, level? }`，其中 `level` 可为 `all`（默认）、`mentions` 或 `muted`。对同一实体再次保存会更新级别。缺少 `entityType` 或 `entityId` 时返回 `400` |
| DELETE | `/:defId` | JWT | `content.edit` | 删除定义并取消其待发送的场次。未找到时返回 `404` |

## 通知偏好设置 {#notification-preferences}

基础路径：`/messaging/notificationpreferences`

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/categories` | JWT | — | 列出通知类别及其默认和允许的渠道 |
| GET | `/my` | JWT | — | 加载当前用户的通知偏好设置（若不存在则自动创建默认值） |
| POST | `/` | JWT | — | 保存当前用户的偏好设置。请求体：可包含 `allowPush`、`allowSms`、`emailFrequency`、`masterMute`、`quietHoursStart`、`quietHoursEnd`、`timeZone`、`maxPushPerDay`，以及可选的 `overrides: [{ categoryKey, channel, optedIn }]`（channel 可为 `push`、`email`、`in_app` 或 `sms`；锁定的类别将被忽略）。`allowSms` 是成员对短信提醒的同意设置。仍接受旧版的行数组请求体 |
| GET | `/person/:personId/sms` | JWT | `texting.send` | 读取某位人员的短信提醒同意设置：`{ allowSms }`（若该人员没有已保存的偏好设置，则为 `false`） |
| POST | `/person/:personId/sms` | JWT | `texting.send` | 代表某位人员设置其短信提醒同意。请求体：`{ allowSms }`。仅更改 `allowSms`；若该人员没有偏好设置记录，则会创建一条。返回 `{ allowSms }` |

## 连接 {#connections}

基础路径：`/messaging/connections`

管理用于聊天、小组对话、私信和直播的 WebSocket/实时连接。端到端协议请参阅[实时架构](../../realtime.md)。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | 加载某对话的所有连接 |
| POST | `/` | Public | — | 注册连接（批量）。会在该对话上触发出勤广播。请求项：`{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | 按 socket ID 更新连接的显示名称。请求体：`{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | 从对话中移除连接。会触发出勤广播 |

## 设备 {#devices}

基础路径：`/messaging/devices`

管理用于推送通知和内容配对的设备注册（例如电视显示屏上的 Lessons 应用）。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| POST | `/enroll` | JWT | — | 注册或更新设备（移动端推送注册）。按 FCM 令牌或设备 ID 匹配 |
| POST | `/enrollAnon` | Public | — | 注册匿名设备并生成 4 个字符的配对码 |
| POST | `/` | Public | — | 保存设备（批量） |
| GET | `/pair/:pairingCode` | JWT | — | 使用配对码配对设备。可选 `?contentType=&contentId=` 以分配内容 |
| GET | `/status/:deviceId` | Public | — | 检查设备的配对状态 |
| GET | `/:churchId` | JWT | — | 加载某教会的所有设备 |
| GET | `/:churchId/person/:personId` | JWT | — | 加载某人的所有设备 |
| GET | `/:churchId/:id` | JWT | — | 按 ID 加载设备 |
| DELETE | `/:churchId/:id` | JWT | — | 删除设备 |

### 示例：注册设备 {#example-enroll-a-device}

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

## 设备内容 {#device-contents}

基础路径：`/messaging/devicecontents`

管理已配对设备的内容分配（例如电视上显示哪一节课程）。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | 加载某设备的内容分配 |
| POST | `/` | JWT | — | 保存设备内容分配（批量） |
| DELETE | `/:id` | JWT | — | 删除设备内容分配 |

## 网页推送

基础路径：`/messaging/webpush`

浏览器推送订阅（采用 VAPID 密钥的 W3C Web Push）。订阅会保存为设备记录，与移动端推送注册并列。关于密钥、客户端辅助工具和 Service Worker 处理，请参见[网页推送通知](../../web-push.md)。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`：服务器的 VAPID 公钥（未设置时为 `""`）以及网页推送是否已配置，即两个 VAPID 密钥是否都已设置 |
| POST | `/subscribe` | JWT | — | 保存当前用户的浏览器订阅。请求体：`{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`；`endpoint` 必须为公共主机上的 `https` 网址，`appName` 默认为 `B1AppPwa`。会更新该教会中已持有该订阅或该端点的设备（否则创建新设备），将其关联到调用者，并删除该教会中同一端点的其他设备记录。返回 `{ success: true, id }`；请求体无效时返回 `200` 及 `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | 删除所有保存订阅端点的设备记录，无论属于哪个教会。请求体：`{ endpoint }`，为至少 40 个字符的 `https` 网址（否则返回 `{ success: false }`）。无需登录；知道端点网址是唯一的校验。返回 `{ success: true }` |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | 按设备 ID 删除订阅。返回 `{ success: true }`。设备不属于调用者或不存在时返回 `401` |

## 短信 {#texting}

基础路径：`/messaging/texting`

管理短信和 WhatsApp 服务商、小组短信群发以及投递跟踪。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | 加载教会的短信服务商（凭据已隐藏） |
| GET | `/status` | JWT | — | `{ enabled, channel }` -- 教会是否已启用短信服务商，以及其短信以 `sms` 还是 `whatsapp` 发送。任何已登录的教会用户均可访问；用于仅在可以发送短信时才显示**短信**选项 |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` -- 教会的入站（STOP）webhook URL，需粘贴到服务商处；以及 Meta 在 WhatsApp 中要求的验证令牌 |
| GET | `/inbound/:churchId/:token` | Public | — | Meta 对 WhatsApp 的 webhook 检查。当路径令牌和 `hub.verify_token` 均与该教会匹配时，以纯文本返回 `hub.challenge`，否则返回 `403` |
| POST | `/inbound/:churchId/:token` | Public | — | 服务商的入站消息 webhook。`token` 为教会 ID 的 HMAC（不匹配时返回 `401`）。若回复内容恰好为停止词（`STOP`、`STOPALL`、`UNSUBSCRIBE`、`CANCEL`、`END`、`QUIT`、`OPTOUT`、`REVOKE`），则将所有拥有该手机号码的人员标记为 `smsOptedOut`，并关闭其 `allowSms`，返回 `{ optedOut: <count> }`。若回复为 `START` 或 `UNSTOP`，则清除这些人员的 `smsOptedOut`，并返回 `{ optedIn: <count> }`；这不会重新开启其 `allowSms`。其他回复返回 `{ optedOut: 0 }`。WhatsApp webhook（`object: "whatsapp_business_account"`）可能一次包含多条回复和投递失败记录，并返回 `{ optedOut, optedIn, failed }` |
| GET | `/whatsapp/number` | JWT | `texting.send` | 教会的 WhatsApp 号码，按 Meta 报告的内容返回：`{ displayNumber, verifiedName, status }`，其中 `status` 在注册后为 `CONNECTED`。无法连接 Meta 时返回 `{ error: "number_unavailable" }`。教会的服务商不是 WhatsApp 时返回 `400` |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | 向 Meta 注册该号码，以便其能够发送。请求体：`{ pin }`（6 位数字；不予储存）。返回 `{ success: true }`，或返回 `400` 及 Meta 的消息。请勿自动重试：Meta 允许在 72 小时内尝试 10 次 |
| GET | `/whatsapp/templates` | JWT | `texting.send` | 教会的 WhatsApp 模板：`{ templates, starters, languages }`。`starters` 为 B1 可提交的通用模板。无法连接 Meta 时，`templates` 为空，且 `error` 为 `templates_unavailable`。教会的服务商不是 WhatsApp 时返回 `400` |
| POST | `/whatsapp/templates` | JWT | `texting.send` | 将通用模板提交给 Meta 审核，并为该应用订阅账户的 webhook。请求体：`{ starter, language }`，其中 `starter` 为 `notice` 或 `announcement`，`language` 为 `en`、`fr`、`pt_PT` 或 `sw`。返回 `{ status }`；若模板已被接受但订阅失败，则另返回 `webhookError`。模板被拒绝时返回 `400` 及 Meta 的消息 |
| GET | `/credits` | JWT | — | 教会的短信额度状态。未启用短信服务商：`{ configured: false, supported: false }`。服务商为非 MinistryStuff：`{ configured: true, supported: false }`。MinistryStuff：`{ configured: true, supported: true }`，外加该服务报告的额度字段；若无法获取余额，则返回 `hasCredits: false, error: "unavailable"`。只读；不消耗额度 |
| GET | `/preview/:groupId` | JWT | `texting.send` | 预览小组短信的接收对象（可接收、已退订、无电话号码的人数） |
| POST | `/preview` | JWT | `texting.send` | 预览发送给特定人员的短信接收对象。请求体：`{ personIds }`。仅返回计数：`{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`。共享同一手机号码的人员在 `eligibleCount` 中只计一次。不会发送任何短信 |
| GET | `/sent` | JWT | `texting.send` | 加载教会所有已发送的短信记录 |
| GET | `/sent/:id/details` | JWT | `texting.send` | 加载已发送短信及每位接收者的投递日志 |
| POST | `/providers` | JWT | `texting.send` | 保存短信服务商（批量）。加密 API 凭据 |
| POST | `/send` | JWT | `texting.send` | 向某小组中符合条件的成员，或向特定人员发送短信。请求体：`{ groupId, message }` 或 `{ personIds, message }`（两者都提供时使用 `groupId`）。合并字段（`{{firstName}}`、`{{lastName}}`、`{{displayName}}`、`{{churchName}}`）会针对每位接收者进行解析。发送耗时超过约 10 秒时，将在后台继续（参见[耗时较长的发送](#sends-that-take-longer)）。以下情况返回 `400`：请求体不完整、教会没有已启用的短信服务商、没有符合条件的接收者，或因额度不足导致所有发送均失败（`{ error: "insufficient_credits" }`） |
| GET | `/send/:jobId` | JWT | `texting.send` | 群发短信的进度，结构与 `/send` 响应相同。任务不存在时返回 `404` |
| POST | `/sendPerson` | JWT | `texting.send` | 向单个人员发送短信。请求体：`{ personId, message, personName? }`。短信发送至该人员记录上的手机号码；请求体中的 `phoneNumber` 会被忽略。合并字段会被解析，记录的是解析后的文本。返回 `{ recipientCount, successCount, failCount }`；若服务商发送失败，还会返回 `error`（状态码仍为 `200`）。找不到该人员时返回 `404`；缺少 `personId` 或 `message`、该人员没有手机号码或已退订短信、教会没有已启用的短信服务商，或额度不足（`{ error: "insufficient_credits" }`）时返回 `400` |
| DELETE | `/providers/:id` | JWT | `texting.send` | 删除短信服务商 |

### 示例：发送小组短信 {#example-send-group-text}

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

### 耗时较长的发送 {#sends-that-take-longer}

以下内容适用于 `POST /messaging/texting/send` 和 `POST /messaging/emailTemplates/send`。请求会发送约 10 秒后返回响应。若 `finished` 为 `false`，表示仍有 `pendingCount` 人在等待，一分钟计时器会发送剩余部分；可在同一基础路径下轮询 `GET /send/:jobId` 查看进度。请勿再次调用 `/send`。

每条消息请传入一个新的 `sendKey`（16 至 64 个字母、数字、`-` 或 `_`），以确保重试安全。使用相同密钥的第二次请求会返回第一个任务的进度，而不会再次发送。

## 电子邮件模板 {#email-templates}

基础路径：`/messaging/emailTemplates`

管理可复用的电子邮件模板，并向小组发送模板化邮件。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 加载教会的所有电子邮件模板 |
| GET | `/:id` | JWT | — | 按 ID 加载单个电子邮件模板 |
| GET | `/mergeFields` | JWT | — | 列出模板可使用的合并字段：`[{ key, label }]`，例如 `{ key: "{{firstName}}", label: "First Name" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | 教会的小组电子邮件状态：`{ approved, paused, remaining, requested }`。B1Admin 的发送邮件对话框和工作流**发送邮件**操作会使用它，在邮件无法发出时发出警告 |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | 请求支持团队批准教会使用小组电子邮件（每个教会每周最多一次） |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | 预览小组的电子邮件投递情况（符合条件的接收者人数、没有邮箱的成员，以及 `optedOutCount`，即退订小组邮件的成员） |
| POST | `/preview` | JWT | `groupMembers.edit` | 预览发送给特定人员的电子邮件投递情况。请求体：`{ personIds }`。返回 `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`。不会发送任何邮件 |
| POST | `/` | JWT | `groupMembers.edit` | 创建或更新电子邮件模板（批量） |
| POST | `/send` | JWT | `groupMembers.edit` | 向小组成员，或向特定人员发送模板化邮件。请求体：`{ subject, htmlContent, groupId }` 或 `{ subject, htmlContent, personIds }`（两者都提供时使用 `groupId`），另可选择 `sendCopy` 以向发件人发送一份副本；此时，一旦至少有一封邮件发出，响应中会包含 `copySent`（true 或 false）。缺少 `subject` 或 `htmlContent`、既没有 `groupId` 也没有 `personIds`、没有任何接收者具有电子邮件地址，或所有有邮箱的接收者都已退订小组邮件时返回 `400`。发送耗时超过约 10 秒时，将在后台继续（参见[耗时较长的发送](#sends-that-take-longer)）。教会未获准使用小组电子邮件时返回 `403`，并附带 `code: "emailNotApproved"`。小组电子邮件对该教会暂停时返回 `429`，并附带 `code: "emailPaused"`；若本次发送将超出该教会当前的发送上限，同样返回 `429` |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | 群发邮件的进度，结构与 `/send` 响应相同。任务不存在时返回 `404` |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | 删除电子邮件模板。路径中需要 `churchId` 段，但不会使用：模板会从调用者所在的教会中删除 |

### 示例：向小组发送电子邮件 {#example-send-email-to-group}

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

**支持的合并字段：** `{{firstName}}`、`{{lastName}}`、`{{displayName}}`、`{{email}}`、`{{churchName}}`

## 退订 {#unsubscribe}

基础路径：`/messaging/unsubscribe`

小组邮件中 **Unsubscribe** 链接背后的页面。路径中的签名令牌即为授权凭证，且永不过期。仅会更改收件人的 **Group Email** 偏好设置，以及教会中与其共用同一邮箱地址的所有人的该设置。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | 公开 | — | 请求该人员确认的 HTML 页面。不做任何更改，因为邮件扫描器会打开每个链接。令牌无效时返回 `400` |
| POST | `/:churchId/:personId/:token` | 公开 | — | 退订，或通过 `?action=subscribe` 重新订阅。返回 HTML 页面。邮件应用为其自带的一键退订按钮调用此接口（RFC 8058） |

## 被屏蔽的 IP {#blocked-ips}

基础路径：`/messaging/blockedips`

（旧版）直播聊天的 IP 屏蔽功能。B1App 客户端已不再调用 `POST /` -- IP 屏蔽已在统一投递迁移中移除。保存直播服务时，`StreamingServiceController` 仍会以服务器间调用的方式调用 `/clear` 路由。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | （旧版）保存被屏蔽的 IP（批量）。目前没有活跃客户端 |
| POST | `/clear` | JWT | — | 清除特定服务的所有被屏蔽 IP。请求体：`[{ serviceId, churchId }]` |

## 投递日志 {#delivery-logs}

基础路径：`/messaging/deliverylogs`

跟踪已发送消息（短信、推送通知、电子邮件）的投递状态。

| 方法 | 路径 | 身份验证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | 按内容类型和 ID 加载投递日志 |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | 加载某人的投递日志。可选 `?startDate=&endDate=` 进行筛选 |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | 该人员最近一次电子邮件事件是否为退信：`{ bounced: false }`，或 `{ bounced: true, address, date }`。用于在个人资料上显示退信警告，同时不暴露完整的投递日志 |
| GET | `/person/:personId/failures` | JWT | `people.edit` | 该人员最近 25 条失败的投递记录，按时间由新到旧排列：`[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`。从不返回邮件内容 |
| GET | `/recent` | JWT | `messaging.admin` | 加载教会近期的投递日志。可选 `?limit=`（默认 100，最大 500） |
| GET | `/:id` | JWT | Own record or `messaging.admin` | 按 ID 加载投递日志 |

## 相关页面 {#related-pages}

- [实时架构](../../realtime.md) -- WebSocket 协议、房间订阅以及统一投递框架
- [Web 推送通知](../../web-push.md) -- 浏览器推送注册与投递
- [通知与提醒架构](../../architecture/notifications.md) -- 投递流程、提醒引擎以及通知偏好设置
- [成员接口](./membership.md) -- 人员、小组、角色和核心身份
- [出勤接口](./attendance.md) -- 场次和到访跟踪
- [身份验证与权限](./authentication.md) -- 登录流程、JWT、OAuth 以及权限模型
- [模块结构](../module-structure.md) -- 代码组织模式
