---
title: "Doing 端点"
description: "Doing API 的端点参考：服事计划、志愿者安排、任务、工作流和标识屏，包含路径、认证和权限。"
---

# Doing 端点

<div class="article-intro">

Doing 模块负责服事计划、志愿者排班、任务、工作流和标识屏。它提供了创建带有时间和岗位的服事计划、分配志愿者、管理不可服事日期和排班偏好、构建礼拜程序项目，以及连接外部内容服务商等工具。工作流让卡片依次经过有序的步骤，并通过触发器、条件和步骤动作自动完成后续跟进。屏幕端点则将播放列表、计划类型和服务商文件夹安排到一组标识屏上。

</div>

**基础路径：** `/doing`

在权限列中，**Ministry edit** 表示调用者具有 Plans.Edit，或是某个事工（计划或计划类型所属的小组，标记为 `ministry`）的负责人；**Plan edit** 表示针对计划所属事工进行同样的检查。调用者未通过所列检查时将收到 401。

## 计划

基础路径：`/doing/plans`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出教会的所有计划 |
| GET | `/:id` | JWT | — | 根据 ID 获取计划 |
| GET | `/ids?ids=` | JWT | — | 根据逗号分隔的 ID 获取多个计划 |
| GET | `/types/:planTypeId` | JWT | — | 根据计划类型获取计划 |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | 在某范围内服事日期的计划的服事总览，可选择限定某个事工或计划类型。每个岗位和每位已分配的志愿者各一行：`{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`，按类别、岗位，再按日期排序。仅包含已接受和未确认的安排；没有任何安排的岗位仍返回一行，安排字段为空。`startDate` 和 `endDate` 为必填项 |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | 预览服事总览中 **Text Volunteers**（短信通知志愿者）将发送的内容：返回 `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }`，统计所选范围内已分配的志愿者（每人一次，跳过已退订和没有号码的人员，共享号码会去重，上限为 200 人） |
| GET | `/presenter` | JWT | — | 获取未来 7 天的计划（展示者视图） |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | 计划可以选择的、处于激活状态的服事安排确认工作流（`workflowType = "assignmentConfirmation"`）：`[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | 获取某计划类型的当前计划 |
| GET | `/public/signup/:churchId` | Public | — | 开放自助报名的计划，最近的排在最前，每个计划包含其自助报名岗位（按 `categoryName` 再按 `name` 排序，并包含已接受/未确认安排的 `filledCount`）以及时间。不包含志愿者姓名。当教会设置 `volunteerSignupNextOnly` 为 `"true"` 时，每种计划类型只返回第一个计划。每个 `plan` 都包含一个计算得出的 `signupDeadline`（ISO 时间戳，或 `null`）：即计划最早的 `service` 类型时间之前 `signupDeadlineHours` 小时（若没有礼拜时间，则为任何带时间的条目；若计划没有任何时间，则为教会时区中 `serviceDate` 当天的 9:00） |
| GET | `/signup/:planId/volunteers` | JWT | — | 计划自助报名岗位的 `[{ positionId, names }]`（已接受/未确认的被分配人员的显示名称）。除非计划的 `showVolunteerNames` 已开启，否则返回 `[]` |
| POST | `/` | JWT | Ministry edit | 创建或更新计划（接受单个对象或数组）。设置 `confirmationWorkflowId` 可让计划加入服事安排确认工作流，设为 `null` 则在之后的请求中退出。发送 `signupDeadlineHours: null` 可清除截止时间；省略该字段则保留已保存的值 |
| POST | `/copy/:id` | JWT | Ministry edit | 复制计划，包括岗位、时间、安排和礼拜程序项目。请求体包含 `ministryId`、`serviceDate`、`copyMode`（"none"、"positions"、"all"）以及 `copyServiceOrder`（布尔值）。若未提供 `targetPlanId`，则会创建新计划，且除非请求体另有提供，`notes`、`signupDeadlineHours`、`showVolunteerNames` 和 `autoReplaceOnDecline` 会沿用源计划的值。若提供 `targetPlanId`，则会将复制内容填入该已存在的计划（调用者必须有权编辑该计划）。B1Admin 的 **Repeat weekly**（每周重复）选项会每周调用一次此接口，每次都从前一周创建的计划复制 |
| POST | `/notifyRange` | JWT | Ministry edit | 向日期范围内每位已分配的志愿者发送一条服事安排通知，以邮件形式汇总其安排（计划、日期和岗位）。请求体：`{ startDate, endDate, ministryId, planTypeId? }`；前三项为必填（否则返回 400）。涵盖已接受和未确认的安排，每人一条消息，最多 200 人。返回 `{ sent, failed, capped }` |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | 通过教会的短信服务商，向日期范围内每位已分配的志愿者发送短信。请求体：`{ startDate, endDate, ministryId, planTypeId?, message }`（消息最多 1600 个字符；合并字段会针对每位收件人分别解析）。返回预览统计数据，以及 `recipientCount`、`successCount`、`failCount`；若发送提前中止，还会返回 `error`（`no_provider` 或 `insufficient_credits`） |
| POST | `/:id/issueRequests` | JWT | Plan edit | 通过计划的确认工作流发出其新的、未确认且尚未通知的安排：将每项安排标记为已通知，并为每项安排启动一张工作流卡片。请求体为空；返回 `{ issued }`。除非计划已发布（不是 `prepared` 状态）、拥有处于激活状态且至少包含一个步骤的 `confirmationWorkflowId`，并且回复截止时间尚未过去，否则将失败 |
| POST | `/:id/sendRequests` | JWT | Plan edit | 通知已发布计划中尚未被邀请的每个人，每人一条通知，列出其所有职位。请求体会被忽略，已拒绝的人员将被跳过。返回 `{ sent, failed, unsaved }`。计划为暂定安排或使用确认流程时返回 `400`（请改用 `/:id/issueRequests`）；计划不存在时返回 `404` |
| POST | `/autofill/:id` | JWT | Plan edit | 为计划自动填充志愿者安排。请求体：`{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | 撤销计划最近一次的自动填充：删除该次运行创建的、仍为未确认状态的安排，并清除计划的 `lastAutofillRunId`。返回 `{ removed }`（若没有可撤销的运行则为 0） |
| DELETE | `/:id` | JWT | Plan edit | 删除计划及其所有相关的时间、安排、岗位和计划项目 |

### 示例：复制计划

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## 计划类型

基础路径：`/doing/planTypes`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出所有计划类型 |
| GET | `/:id` | JWT | — | 根据 ID 获取计划类型 |
| GET | `/ids?ids=` | JWT | — | 根据逗号分隔的 ID 获取多个计划类型 |
| GET | `/ministryId/:ministryId` | JWT | — | 获取某事工的计划类型 |
| POST | `/` | JWT | Ministry edit | 创建或更新计划类型。将计划类型移至其他事工，需要两个事工的 Ministry edit 权限 |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | 保存计划类型的课程裁剪：某个已自定义的计划在其礼拜程序中保留的课程部分，会重新应用于排入该计划类型的课程。请求体：`{ fromPlanId, applyUpcoming?, preview? }`。`fromPlanId` 必须是该计划类型中关联课程、且其礼拜程序中仍包含课程项目的计划（否则返回 400）。设置 `preview: true` 时不保存任何内容，结果为 `{ keep, upcoming: [{ planId, name, serviceDate }] }`，即该裁剪将应用于的即将到来的课程。否则返回 `{ keep, applied }`；`applyUpcoming: true` 会重新裁剪这些即将到来的课程，替换其礼拜程序，并在 `applied` 中以 `{ planId, name, serviceDate, warning }` 的形式列出 |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | 清除计划类型已保存的课程裁剪 |
| DELETE | `/:id` | JWT | Ministry edit | 删除计划类型 |

## 计划模板

基础路径：`/doing/plantemplates`

计划的可复用快照，按事工存储。`data` 为 JSON 字符串，包含 `{ notes, items, positions }`：即计划的备注、礼拜程序项目和岗位。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | 列出某事工的计划模板，按名称排序 |
| GET | `/:id` | JWT | Ministry edit | 根据 ID 获取计划模板（未找到则返回 404） |
| POST | `/` | JWT | Ministry edit | 创建或更新计划模板（批量）。字段：`ministryId`、`name`、`data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | 将计划保存为模板：把计划的备注、礼拜程序项目和岗位保存到 `data` 中。请求体：`{ name, ministryId }` 用于创建模板，或 `{ id }` 用于刷新现有模板的快照（除非另行提供，其名称和事工保持不变；调用者需要对该模板具有 Ministry edit 权限；未找到则返回 404） |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | 将模板应用到计划。请求体：`{ planIds, serviceOrder?, positions? }`。模板中的备注（若有）会替换每个计划的备注。`serviceOrder`（默认为 true）会替换计划的礼拜程序项目；`positions`（默认为 false）会替换其岗位，并删除其现有安排。返回 `{ applied }`，即应用的计划数；未找到模板则返回 404 |
| DELETE | `/:id` | JWT | Ministry edit | 删除计划模板（未找到则返回 404） |

## 计划项目

基础路径：`/doing/planItems`

管理以父子树状结构组织的礼拜程序项目（标题、段落、歌曲等）。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取计划项目 |
| GET | `/ids?ids=` | JWT | — | 根据逗号分隔的 ID 获取多个计划项目 |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | 服事日期落在范围内的计划中的歌曲项目（`itemType` 为 `song` 或 `arrangementKey`，并带有 `relatedId`），按最早在前排序：`{ id, planId, itemType, relatedId, label, serviceDate, planName }`。两个日期均为必填，格式为 `YYYY-MM-DD`（否则返回 400） |
| GET | `/plan/:planId` | JWT | — | 获取某计划的所有计划项目（返回树状结构） |
| GET | `/presenter/:churchId/:planId` | Public | — | 获取展示者视图的计划项目（返回树状结构） |
| POST | `/` | JWT | Plan edit | 创建或更新计划项目 |
| POST | `/sort` | JWT | Plan edit | 更新计划项目的排序（会重新排列同级项目） |
| DELETE | `/:id` | JWT | Plan edit | 删除计划项目 |

## 计划项目时间

基础路径：`/doing/planItemTimes`

礼拜程序项目在每个礼拜时间的记录。每条记录将一个计划项目（`planItemId`）与计划的某个时间（`timeId`）相关联，包含 `excluded` 标志（表示该项目不在该礼拜时间内）以及可选的 `positionId`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/plan/:planId` | JWT | — | 获取某计划中每个项目的记录 |
| GET | `/planItem/:planItemId` | JWT | — | 获取某一计划项目的记录 |
| POST | `/` | JWT | Plan edit | 创建或更新计划项目时间（批量）。字段：`planItemId`、`timeId`、`excluded`、`positionId`。当 `planItemId` 不存在时返回 401 |
| DELETE | `/:id` | JWT | Plan edit | 删除计划项目时间 |

## 计划 Feed

基础路径：`/doing/planFeed`

为展示者提供计划项目 Feed。如果不存在任何计划项目，则会根据计划的 `contentId` 从 Lessons.church 场地 Feed 自动填充。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:planId` | Public | — | 获取展示者的计划 Feed（若为空则从场地 Feed 自动填充） |
| GET | `/signage/:planTypeId` | Public | — | 计划类型当前计划（最早的、日期为昨天或之后的计划）的标识屏 Feed：`{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`。消息来自计划的礼拜程序项目；若计划没有礼拜程序项目，则来自其关联的 Lessons.church 场地 Feed。若计划类型没有当前计划，则返回 `{ messages: [] }` |

## 岗位

基础路径：`/doing/positions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取岗位 |
| GET | `/ids?ids=` | JWT | — | 根据逗号分隔的 ID 获取多个岗位 |
| GET | `/plan/ids?planIds=` | JWT | — | 根据逗号分隔的计划 ID 获取多个计划的岗位 |
| GET | `/plan/:planId` | JWT | — | 获取某计划的所有岗位 |
| POST | `/` | JWT | Plan edit | 创建或更新岗位 |
| DELETE | `/:id` | JWT | Plan edit | 删除岗位 |

## 时间

基础路径：`/doing/times`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/all?startDate=&endDate=` | JWT | — | 列出教会的时间安排。若提供 `startDate` 和 `endDate`（ISO 时间戳，须同时提供或都不提供），则仅返回与该范围有重叠的时间；任一参数缺失或不是有效日期时返回 `400` |
| GET | `/:id` | JWT | — | 根据 ID 获取时间 |
| GET | `/plans?planIds=` | JWT | — | 根据逗号分隔的计划 ID 获取多个计划的时间 |
| GET | `/plan/:planId` | JWT | — | 获取某计划的所有时间 |
| POST | `/` | JWT | Plan edit | 创建或更新时间 |
| DELETE | `/:id` | JWT | Plan edit | 删除时间 |

## 代子女行事 {#acting-for-a-child}

家庭的户主或配偶可以以本人身份登录，处理该家庭子女的服事记录。子女是指家庭角色为子女、且未知是否已满 18 岁的人；已知未满 18 岁的户主或配偶不符合条件。该规则为 `Api/src/shared/helpers/` 中的 `HouseholdRole`，通过 `HouseholdAccess` 应用。

- **列表**：对 `GET /doing/assignments/my`、`/doing/blockoutDates/my`、`/doing/schedulingPreferences/my`、`/doing/tasks`（仅限分配给该子女的任务）或 `/doing/tasks/cards/my` 添加 `?personId=` 并附上子女的 id。当调用者无权代该人行事时，返回 `401`。
- **更改**：接受或拒绝安排、保存或删除不可服事日期和排班偏好（需发送子女的 `personId`），以及对分配给子女的卡片调用 `POST /doing/tasks/:id/complete`。

已连接的应用和 API 密钥只能代其所有者行事，因此对子女的请求会被拒绝。

## 安排

基础路径：`/doing/assignments`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | 获取当前用户的安排 |
| GET | `/my/upcoming` | JWT | — | 当前用户在今天及以后日期的计划中最多 20 项安排（跳过待定或 `prepared` 状态的计划），最近的排在最前：`{ assignmentId, status, positionName, planId, planName, serviceDate }`。为成员主页上的服事预览提供数据 |
| GET | `/my/calendar` | JWT | — | 当前用户个人服事日历订阅源的凭据：`{ churchId, personId, token }`。将这三项作为 `GET /public/calendar` 的查询字符串全部传入，即可生成订阅链接。若登录账号未关联人员，则返回 400 |
| GET | `/monthCounts?date=` | JWT | — | 每位人员在 `date` 所在自然月计划中未被婉拒的安排数量（默认为当前月）：`[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | 为某岗位选择志愿者的上下文信息，涵盖该岗位所属小组的成员：`{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`。`lastServed` 为每位成员在此计划日期之前最后一次服事的时间；`sameDay` 为其当天还服事的其他岗位。若岗位没有所属小组或计划没有日期，则两者均为空 |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | 某人员在已发布计划中、自 60 天前起的已接受安排的 iCalendar 订阅源（`text/calendar`，最多 500 条）。每个适用于该岗位团队的礼拜时间对应一个事件，若无则对应每个 `service` 类型的时间；没有可用时间的计划会成为全天事件。`GET /my/calendar` 返回的 `token` 为凭据，且必须与教会和人员匹配（否则返回 401） |
| GET | `/public/respond?token=` | Public | — | 服事请求邮件中"接受"和"婉拒"链接背后的 HTML 确认页面。页面显示一个确认按钮（若是婉拒，还会显示可选的原因字段）；在表单提交之前不会更改任何内容。带签名且有有效期的 `token` 即为凭据：当其无效或已过期，或请求自发出后已变更（人员、岗位、计划或日期不同，或计划已退回草稿）时返回 400；安排不再存在时返回 404 |
| GET | `/:id` | JWT | — | 根据 ID 获取安排 |
| GET | `/plan/ids?planIds=` | JWT | — | 根据逗号分隔的计划 ID 获取多个计划的安排 |
| GET | `/plan/:planId` | JWT | — | 获取某计划的所有安排 |
| POST | `/` | JWT | Plan edit | 创建或更新安排（状态默认为 "Unconfirmed"） |
| POST | `/accept/:id` | JWT | — | 接受安排（必须是被分配的人员本人或[其家长](#acting-for-a-child)） |
| POST | `/decline/:id` | JWT | — | 婉拒安排（必须是被分配的人员本人或[其家长](#acting-for-a-child)） |
| POST | `/my/calendar/reset` | JWT | — | 为当前用户签发新的日历令牌，使之前签发的所有链接全部失效。返回 `{ churchId, personId, token }` |
| POST | `/public/respond?token=` | Public | — | 应用令牌所携带的回复：将安排设为已接受或已婉拒，通知事工的负责人；若婉拒，则保存可选的表单字段 `reason`（最多 255 个字符），并且当计划设置了 `autoReplaceOnDecline` 时，用替补人员填补该岗位。返回 HTML 页面；令牌规则和错误与 GET 相同 |
| POST | `/signup` | JWT | — | 自助报名某个岗位。请求体：`{ positionId }`。该岗位必须允许自助报名且仍有名额；将创建一条已接受的安排。计划的报名截止时间（如上所述，从其第一个礼拜时间倒推计算）已过后，将返回 "Signup deadline has passed" |
| DELETE | `/signup/:id` | JWT | — | 取消你自己的自助报名。计划报名截止时间之后将返回 "Removal deadline has passed" |
| DELETE | `/:id` | JWT | Plan edit | 删除安排 |

### 示例：接受安排

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## 不可服事日期

基础路径：`/doing/blockoutDates`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | 根据 ID 获取不可服事日期 |
| GET | `/ids?ids=` | JWT | — | 根据逗号分隔的 ID 获取多个不可服事日期 |
| GET | `/my` | JWT | — | 获取当前用户的不可服事日期 |
| GET | `/upcoming` | JWT | — | 获取教会所有即将到来的不可服事日期 |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | 创建或更新不可服事日期（若未提供 personId，则默认为当前用户） |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | 删除不可服事日期 |

## 排班偏好

基础路径：`/doing/schedulingPreferences`

每人一条记录，由计划自动填充读取：`maxPerMonth`（在计划所在自然月已达上限的人员会被跳过）、`preferredTimes`（以逗号分隔的礼拜时间名称或时钟时间，例如 `9:00`；偏好与计划任何时间都不匹配的人员，会排在其他人之后再被选中），以及 `householdScheduling`（`none`、`together` 或 `apart`：自动填充是否将该人员安排在与其家庭成员相同或不同的日期）。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | 获取当前用户的排班偏好 |
| GET | `/people?ids=` | JWT | — | 按逗号分隔的人员 ID 获取多人的偏好（未提供 `ids` 时返回 `[]`） |
| GET | `/:id` | JWT | — | 根据 ID 获取排班偏好 |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | 创建或更新排班偏好（批量）。`personId` 默认为当前用户。每人只有一条记录，因此保存时会更新其已有记录 |
| DELETE | `/:id` | JWT | Plans.Edit or own record | 删除排班偏好 |

## 任务 {#tasks}

基础路径：`/doing/tasks`

带有 `workflowId` 的任务是工作流卡片（参见[工作流](#workflows)）。卡片可通过 `/addToWorkflow` 手动添加，并通过下文的 `/bulk/...` 和 `/:id/...` 卡片操作进行变更。从 `/:id/moveStep` 到 `/:id/snooze` 的卡片操作会返回更新后的卡片；若卡片不存在则返回 404，若调用者无权编辑则返回 401。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 获取当前用户未完成的任务 |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | 根据 ID 获取任务 |
| GET | `/:id/contact` | JWT | Can view the card | 工作流卡片所涉人员的联系信息：`{ personId, displayName, mobilePhone, email }`。使没有人员访问权限的被分配调用者也能联系到该人员 |
| GET | `/open` | JWT | Tasks.View | 教会中所有未完成且不是工作流卡片的任务，按 `taskNumber` 排列 |
| GET | `/closed` | JWT | — | 获取当前用户已关闭的任务 |
| GET | `/timeline?taskIds=` | JWT | — | 根据逗号分隔的任务 ID 获取任务的时间线数据 |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | 获取某人员的目录更新任务 |
| GET | `/person/:personId` | JWT | Tasks.View | 某人员相关的所有任务和工作流卡片，包括未完成和已关闭的，按最新在前排序 |
| GET | `/cards/my` | JWT | — | 分配给当前用户的未完成工作流卡片，按 `dueDate` 排序 |
| GET | `/board/:workflowId` | JWT | Tasks.View | 工作流看板所需的全部数据，一次调用返回：`{ workflow, steps, cards, routes, actions }`。`steps` 按 `sort` 排序，`cards` 为该工作流未完成的卡片（按 `sort`，再按 `taskNumber`），`routes` 和 `actions` 为该工作流中所有步骤路由和步骤动作 |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | 创建或更新任务。添加 `?type=directoryUpdate` 可处理目录更新任务（自动上传照片）。若无 Tasks.Edit，则 `directoryUpdate` 请求只能创建任务（带 `id` 将返回 401），且所涉对象为调用者本人，或当调用者是该家庭的户主或配偶时，家庭中角色为 Child 的成员（否则返回 401；若记录中的出生日期显示该儿童已年满 18 岁，或调用者未满 18 岁，同样不允许）。`accountDeletion` 请求始终针对调用者本人提交。带有 `workflowId` 或 `stepId` 的任务会被拒绝（返回 400） |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | 将备注对话附加到卡片。请求体：`{ conversationId }`。第一个附加的对话生效；之后的调用将原样返回卡片 |
| POST | `/loadForGroups` | JWT | Tasks.View | 加载特定小组的任务。请求体：`{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | 处理成员的账号删除请求（`taskType` 为 `accountDeletion` 的任务）。请求体：`{ outcome, reason? }`，其中 `outcome` 为 `approved` 或 `rejected`。批准会将该人员匿名化并移除其登录账号；拒绝则需要至少 10 个字符的 `reason`。无论哪种结果，任务都会关闭，并通知申请人。任务不是删除请求时返回 404；任务已关闭或请求体无效时返回 400 |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | 将一个对象作为卡片添加到工作流。请求体：`{ workflowId, stepId?, associatedWith: { type, id, label } }`（`type` 默认为 `person`）。卡片从 `stepId` 开始，若未提供则从工作流的第一个步骤开始，且该步骤的动作和 `onEnter` 路由会被执行。若该对象在此工作流中已有未完成的卡片，则返回该卡片，而不会再创建第二张。返回卡片（工作流没有步骤时返回 `{}`）；对于服事安排确认工作流返回 400，因为其卡片由计划发出 |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | 将多人添加到工作流。请求体：`{ workflowId, stepId?, people: [{ id, label }] }`。已在该工作流中有未完成卡片的人员会被跳过。返回所创建的卡片；对于服事安排确认工作流返回 400 |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | 将多张卡片移至某步骤，与 `/:id/moveStep` 相同。请求体：`{ ids, stepId }`。返回 `{ updated, skipped }`（均为 ID 数组）；卡片不存在、调用者无权编辑，或 `stepId` 不在其工作流中时，该卡片会被跳过 |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | 完成多张卡片，但不经过结果路由，与 `/:id/complete` 相同。请求体：`{ ids }`。返回 `{ updated, skipped }` |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | 重新分配多张卡片。请求体：`{ ids, assignedToType, assignedToId, assignedToLabel }`。返回 `{ updated, skipped }` |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | 暂缓多张卡片。请求体：`{ ids, days }` 或 `{ ids, until }`，与 `/:id/snooze` 相同。返回 `{ updated, skipped }`；若暂缓参数无效，则所有 ID 都会出现在 `skipped` 中 |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | 将卡片移至其工作流中的另一个步骤。请求体：`{ stepId }`（若该步骤不在卡片所属工作流中，返回 400）。这是手动移动：该步骤的动作和 `onEnter` 路由不会运行，但其到期日期，以及对于未分配的卡片其默认负责人，仍会生效 |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | 按 `sort` 顺序手动将卡片移至下一个步骤。若没有下一个步骤，则原样返回该卡片 |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | 手动将卡片移回上一个步骤。若没有上一个步骤，则原样返回该卡片 |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | 完成卡片当前步骤。请求体：`{ routeId? }`。若提供了卡片当前步骤上某路由的 ID，卡片将沿该路由前进：前往该路由的 `targetStepId`（并运行该步骤的动作和 `onEnter` 路由）；若为 `targetWorkflowId`，则卡片关闭，并在该工作流中为同一对象开始一张新卡片。若没有路由，或路由没有目标，则卡片关闭。服事安排确认卡片不能通过此方式关闭：它会保持未完成，并被暂缓至回复截止时间，直到志愿者作出回应 |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | 在不运行路由和动作的情况下关闭卡片，并在其历史记录中记录 `Removed`。用于将卡片从看板上移除；`DELETE /:id` 会拒绝工作流卡片 |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | 重新分配卡片。请求体：`{ assignedToType, assignedToId, assignedToLabel }`。此变更会记录在卡片的历史中；被新分配的人员会收到通知，除非其是将卡片分配给自己的人 |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | 固定或取消固定卡片的分配。请求体：`{ pinned }`（默认为 true）。固定期间，卡片进入某步骤时不会应用该步骤的默认负责人 |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | 暂缓卡片。请求体：`{ days }`（正数）或 `{ until }`（未来的日期时间，两者都发送时以此为准）；否则返回 400 `Invalid snooze date`。设置 `snoozedUntil`，暂缓结束时通知被分配的人员 |
| DELETE | `/:id` | JWT | Tasks.Edit | 永久删除普通任务（未找到则返回 404）。工作流卡片和账号删除请求会被以 400 拒绝：卡片请使用 `POST /:id/remove` 关闭，删除请求请使用 `POST /:id/accountDeletionDecision` 处理 |

## 工作流 {#workflows}

基础路径：`/doing/workflows`

工作流取代了早期的自动化功能：`/doing/automations` 和 `/doing/actions` 端点已不再存在，定时自动化现在是 `schedule` 类型的工作流触发器。各部分的关系如下：

- **工作流**是由有序**步骤**（即其列）组成的看板。工作流可以归入某个**工作流分类**。
- **卡片**是带有 `workflowId` 和 `stepId` 的任务，针对某一对象（通常是人员，记录在 `associatedWithType` 和 `associatedWithId` 中）。卡片通过[任务](#tasks)下的卡片操作进行添加和移动；`POST /doing/tasks` 会拒绝这些卡片。
- 步骤拥有**步骤动作**，当卡片进入该步骤时，按 `sort` 顺序运行（发送邮件或短信、等待若干天、将人员加入小组、创建任务、调用 Webhook 等）；步骤还拥有**步骤路由**，用于决定卡片接下来去往何处。`onEnter` 路由会自动将卡片推进：无论人员是否符合路由条件，始终推进，或仅在符合条件时推进。`onComplete` 路由是调用者在完成卡片时选择的结果；它会通往另一个步骤、另一个工作流，或关闭该卡片。
- **工作流触发器**会自动添加卡片。`event` 触发器在 API 其他地方发生相关活动时触发（人员被创建、奉献、表单提交、加入小组等），并通过存储在触发器上的条件树进行过滤。`schedule` 触发器会在教会时区午夜后不久进行评估，并将每位符合其**条件**的人员添加进来；这些条件通过**连接词**以 AND/OR 方式组合。`personMatch` 步骤路由使用相同的条件和连接词。
- 每次触发器添加卡片时都会记录一次**执行**（`pending`、`success`、`failed` 或 `paused`）。失败的尝试会自动重试，总共最多 6 次；执行也可以手动重试、暂停和恢复。

`workflowType` 为 `assignmentConfirmation` 的工作流是服事安排确认工作流。其卡片由计划发出，每个安排一张（`POST /doing/plans/:id/issueRequests`），并在志愿者接受或婉拒、请求被更改或撤回，或回复截止时间已过时关闭。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | 列出教会的所有工作流，按 `sort` 再按名称排序 |
| GET | `/:id` | JWT | Tasks.View | 根据 ID 获取工作流 |
| GET | `/:id/report` | JWT | Tasks.View | 看板报告：`{ stepCounts, overdue, throughput }`。`stepCounts` 为每个步骤未完成的卡片数（`[{ stepId, count }]`），`overdue` 为超过其 `dueDate` 且未被暂缓的未完成卡片（按最早到期排序），`throughput` 为过去 30 天内每天关闭的卡片数（`[{ day, count }]`） |
| GET | `/templates` | JWT | Tasks.Admin | 新建工作流的入门模板：`[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | 创建或更新工作流（批量）。字段：`name`、`categoryId`、`active`、`sort`、`workflowType`。`workflowType` 必须为空或 `assignmentConfirmation`，且工作流创建后不可更改（否则返回 400） |
| POST | `/fromTemplate` | JWT | Tasks.Admin | 根据入门模板创建工作流，包含模板的步骤、步骤动作和路由。请求体：`{ templateKey, name? }`。未知的键返回 404。`assignmentConfirmation` 模板会发送短信，因此还需要 Texting.Send（否则返回 401） |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | 复制工作流，名称为原名称加上 `(copy)`，并包含其步骤和步骤动作。仅服事安排确认工作流会复制步骤路由及其条件；触发器和卡片从不复制。返回新工作流；源工作流未找到则返回 404，调用者缺少其某个[步骤动作](#workflow-step-actions)的权限时返回 401 |
| DELETE | `/:id` | JWT | Tasks.Admin | 删除工作流，连同其触发器、步骤、步骤动作和步骤路由。其未完成的卡片会被关闭，而非删除 |

## 工作流分类

基础路径：`/doing/workflowCategories`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | 列出工作流分类，按 `sort` 再按名称排序 |
| GET | `/:id` | JWT | Tasks.View | 根据 ID 获取工作流分类 |
| POST | `/` | JWT | Tasks.Admin | 创建或更新工作流分类（批量）。字段：`name`、`sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | 删除工作流分类。引用该分类的工作流保持不变 |

## 工作流步骤

基础路径：`/doing/workflowSteps`

步骤属于某个工作流（`workflowId`），具有 `name`、`sort`、可选的 `instructions`、默认负责人（`defaultAssignToType`、`defaultAssignToId`、`defaultAssignToLabel`，分配给进入该步骤且未分配的卡片），以及 `expectedResponseDays`，即卡片进入时设置其到期日期。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | 按 `sort` 顺序列出工作流的步骤 |
| GET | `/:id` | JWT | Tasks.View | 根据 ID 获取步骤 |
| POST | `/` | JWT | Tasks.Admin | 创建或更新步骤（批量） |
| DELETE | `/:id` | JWT | Tasks.Admin | 删除步骤及其步骤动作。该步骤上未完成的卡片会移至工作流中剩余的第一个步骤；若已无剩余步骤，则关闭这些卡片。该步骤上的服事安排确认卡片会被关闭 |

## 工作流步骤路由

基础路径：`/doing/workflowStepRoutes`

路由属于某个步骤（`stepId`，并带有其 `workflowId`），具有 `trigger`（`onEnter` 或 `onComplete`）、`kind`（`always`、`personMatch` 或 `outcome`）、`label` 和 `sort`。其目标为：`targetStepId`，用于在工作流内移动；`targetWorkflowId`（仅 `onComplete`），用于将对象转交至另一工作流；两者都不设置，则关闭卡片。当卡片进入某步骤时，会按 `sort` 顺序检查该步骤的 `onEnter` 路由，并沿第一个匹配的路由前进。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | 按 `sort` 顺序列出某步骤的路由 |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | 列出工作流中的所有路由 |
| POST | `/` | JWT | Tasks.Admin | 创建或更新路由（批量）。保存 `personMatch` 路由时，若其尚无根连接词，则同时创建根连接词（`groupType` 为 `and`），以便添加条件 |
| DELETE | `/:id` | JWT | Tasks.Admin | 删除路由及其条件和连接词 |

## 工作流步骤动作 {#workflow-step-actions}

基础路径：`/doing/workflowStepActions`

动作属于某个步骤（`stepId`），具有 `sort`、`actionType` 以及 `config`（JSON 字符串，其键取决于类型）：

- `delay`：`days`。使卡片暂停；该步骤的其余动作在等待结束后运行。
- `addNote`：`note`。
- `sendEmail`：`templateId`、`subject`。`sendText`：`message`。两者均发送给卡片所属的人员。
- `addToGroup`、`removeFromGroup`、`recordAttendance`：`groupId`、`groupLabel`。
- `addToWorkflow`：`workflowId`、`stepId`、`workflowLabel`。
- `setField`：`field`、`value`、`fieldLabel`。
- `createTask`：`title`、`description`、`dueDays`、`assignedToType`、`assignedToId`、`assignedToLabel`。
- `notifyPerson`：`personId`、`personLabel`、`message`。
- `webhook`：`url`。以 JSON 形式发送 `{ cardId, workflowId, stepId, personId, personName }`。
- `sendAssignmentRequest`（仅限服事安排确认工作流）：`channel`（`email` 或 `sms`）、`message`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | 按 `sort` 顺序列出某步骤的动作 |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | 列出工作流中每个步骤的动作 |
| POST | `/` | JWT | Tasks.Admin | 创建或更新步骤动作（批量）。动作的 `stepId` 未找到时返回 404；`config` 不是有效 JSON 时返回 400。`sendAssignmentRequest` 仅在服事安排确认工作流中被接受，需要 `channel` 为 `email` 或 `sms`（否则返回 400），且为 `sms` 时还需要 Texting.Send（否则返回 401）。这些工作流会拒绝 `sendEmail`、`sendText` 和 `addToWorkflow`（返回 400） |
| DELETE | `/:id` | JWT | Tasks.Admin | 删除步骤动作 |

## 工作流触发器

基础路径：`/doing/workflowTriggers`

触发器具有 `name`、`triggerKind`（`event`，默认值，或 `schedule`）、它向其添加卡片的 `workflowId`，以及可选的起始 `stepId`（否则从工作流的第一个步骤开始）。`event` 触发器还具有 `eventType` 和 `conditions`，后者是一个 JSON 字符串，保存过滤树：分组节点 `{ type: "group", conjunction, children }`（其 `conjunction` 为 `AND` 或 `OR`），以及条件节点 `{ type: "condition", field, operator, value }`，其 `operator` 为 `=`、`!=`、`contains`、`>`、`<`、`>=`、`<=`、`in` 或 `notIn` 之一。`GET /fields` 列出事件类型以及每种事件类型提供的字段。`schedule` 触发器具有 `recurs`（`daily`、`weekly`、`monthly` 或 `yearly`），它将每人限制为每个周期从该触发器获得一张卡片；若为空，则每人只获得一张卡片。其条件为 [条件](#conditions)，并通过 [连接词](#conjunctions) 分组。`oncePerSubject`（默认为 true）表示曾在该工作流中有过卡片的对象不会再次被添加；`allowRepeatAfterClose`（默认为 false）则将其限制为仅针对有未完成卡片的对象。`active` 默认为 true。

执行记录的格式为 `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }`，其中 `eventType` 为触发事件、`schedule` 或 `runNow`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | 列出教会的所有触发器，按名称排序 |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | 列出向某工作流添加卡片的触发器 |
| GET | `/fields` | JWT | Tasks.View | `event` 触发器可使用的事件类型，以及其条件可测试的字段：`[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | 某触发器最近的 100 次执行，按最新在前排序 |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | 某工作流最近的 200 次执行，按最新在前排序 |
| GET | `/check` | Internal | — | 立即为所有教会运行每个处于激活状态的 `schedule` 触发器。作为定时器的服务器间后备机制，由内部 API 密钥请求头保护（缺少时返回 401）。返回 `{ success: true }` |
| POST | `/` | JWT | Tasks.Admin | 创建或更新触发器（批量）。为 `donation.` 或 `subscription.` 事件添加触发器，或将其指向另一个工作流，也需要 Donations.View（否则返回 401）。保存 `schedule` 触发器时，若其尚无根连接词，则同时创建根连接词（`groupType` 为 `and`） |
| POST | `/:id/runNow` | JWT | Tasks.Admin | 立即将触发器应用于当前所有符合条件的人员。`schedule` 触发器会按其通常的每周期一次、每人一次规则运行其条件。`event` 触发器支持 `person.created` 和 `person.updated`（所有符合其条件的人员），以及 `group.member.added` 和 `list.member.added`（其条件中所指定小组或名单的当前成员），并跳过曾在该工作流中有过卡片的人员。返回 `{ created, skipped }`；对于任何其他事件类型，或缺少小组或名单条件，返回 400 及 `{ error }`；未找到则返回 404 |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | 停用触发器并暂停其待处理的执行。返回该触发器；未找到则返回 404 |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | 重新激活触发器，并将其已暂停的执行恢复为待处理，立即到期。返回该触发器；未找到则返回 404 |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | 立即重试某次执行，并返回其新状态。未找到则返回 404；若其已成功或其触发器已被删除，则返回 400 |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | 暂停待处理的执行，使其不再重试。未找到则返回 404；若其不是待处理状态，则返回 400 |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | 将已暂停的执行恢复为待处理，立即到期。未找到则返回 404；若其不是已暂停状态，则返回 400 |
| DELETE | `/:id` | JWT | Tasks.Admin | 删除触发器及其条件和连接词 |

## 条件 {#conditions}

基础路径：`/doing/conditions`

条件是 `schedule` 工作流触发器或 `personMatch` 步骤路由的条件树中的一项测试。它属于某个连接词（`conjunctionId`），具有 `field`、`fieldData`、`operator`、`value` 和 `label`。`field` 可以是 `today`（对教会当前日期的测试；`fieldData` 为 JSON 字符串，可设置 `datePart` 为 `dayOfMonth`、`dayOfWeek` 或 `month`）、`giving`（已中断的定期奉献者；`fieldData` 设置 `regularWeeks`、`minWeeks` 和 `lapsedWeeks`），或由会员模块匹配的人员字段，其中 `value` 可以是诸如 `{currentMonth}` 之类的相对令牌。保存或删除 `field` 为 `giving` 的条件，除 Tasks.Admin 外还需要 Donations.View。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | 根据 ID 获取条件 |
| GET | `/trigger/:id` | JWT | Tasks.View | 获取某工作流触发器的所有条件 |
| GET | `/stepRoute/:id` | JWT | Tasks.View | 获取某步骤路由的所有条件 |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | 创建或更新条件 |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | 删除条件 |

## 连接词 {#conjunctions}

基础路径：`/doing/conjunctions`

连接词将条件组织为树状结构。每个连接词只属于一个所有者，即工作流触发器（`triggerId`）或步骤路由（`stepRouteId`），并且可以嵌套在另一个连接词之下（`parentId`；根连接词没有父级）。`groupType` 为 `OR` 的连接词匹配满足其任一条件或任一子分组的人员；其他任何值则要求全部满足。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | 根据 ID 获取连接词 |
| GET | `/trigger/:id` | JWT | Tasks.View | 获取某工作流触发器的所有连接词 |
| GET | `/stepRoute/:id` | JWT | Tasks.View | 获取某步骤路由的所有连接词 |
| POST | `/` | JWT | Tasks.Admin | 创建或更新连接词 |
| DELETE | `/:id` | JWT | Tasks.Admin | 删除连接词 |

## 内容服务商授权

基础路径：`/doing/contentProviderAuths`

管理外部内容服务商（例如演示软件集成）的 OAuth 授权记录。

`accessToken` 和 `refreshToken` 在存储时使用 `EncryptionHelper` 加密，读取时解密。API 会以明文形式返回 `accessToken`，并且在所有响应中都不包含 `refreshToken`；客户端通过 `POST /refresh` 进行刷新。加密功能推出之前保存的记录为明文（明文中永远不包含 `|`）；这些记录会按原样读取，并在下次保存时加密。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | 列出所有内容服务商授权 |
| GET | `/:id` | JWT | Plans.Edit | 根据 ID 获取内容服务商授权 |
| GET | `/ids?ids=` | JWT | Plans.Edit | 根据逗号分隔的 ID 获取多个内容服务商授权 |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | 获取某事工的所有内容服务商授权 |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | 获取某一特定事工和服务商的授权记录 |
| GET | `/church` | JWT | Plans.Edit | 列出教会级别的连接，即没有 `ministryId` 的记录 |
| GET | `/church/:providerId` | JWT | Plans.Edit | 获取某服务商的教会级别连接 |
| POST | `/` | JWT | Plans.Edit | 创建或更新内容服务商授权 |
| POST | `/church/:providerId` | JWT | Plans.Edit | 创建或替换某服务商的教会级别连接。请求体：`{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`。`accessToken` 为必填（否则返回 400）；省略 `refreshToken` 会保留已存储的值，`tokenType` 默认为 `Bearer` |
| POST | `/exchange` | JWT | Plans.Edit | 在服务器上完成服务商的 OAuth（PKCE）登录，并存储令牌。请求体：`{ providerId, code, codeVerifier, redirectUri, ministryId? }`。若发送了 `ministryId`，则保存到该事工的连接，否则保存到教会级别的连接，并替换已存储的内容。缺少参数、服务商不支持代码换取，或换取失败时返回 400 |
| POST | `/refresh` | JWT | Plans.Edit | 返回一个带有可用访问令牌的连接；若访问令牌已过期，则先刷新。请求体：`{ providerId, ministryId? }`。客户端通过此路由刷新，因为该控制器的响应不包含 `refreshToken`。没有连接时返回 404 `Not linked`；无法刷新时返回 400 |
| DELETE | `/:id` | JWT | Plans.Edit | 删除内容服务商授权 |

## 服务商代理

基础路径：`/doing/providerProxy`

将请求代理到外部内容服务商（例如 ProPresenter、EasyWorship）。令牌过期时会自动刷新。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/browse` | JWT | Plans.Edit | 浏览内容服务商的文件。请求体：`{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | 从内容服务商获取演示文稿。请求体：`{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | 从内容服务商获取播放列表。请求体：`{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | 获取某内容项的说明。请求体：`{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | 获取某内容项的扩展说明。请求体：`{ ministryId, providerId, path }` |

## 屏幕

基础路径：`/doing/screens`

标识屏是教会在 FreePlay 应用中注册的设备。屏幕会播放其所分配屏幕组的排期（设备的 `contentType` 为 `freeplayScreen`，其 `contentId` 为屏幕组 ID）。两个设备路由由屏幕自身调用，并通过 `x-device-secret` 请求头中的设备密钥进行认证。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | 列出教会的 FreePlay 设备：`{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`。对于分配到屏幕组的设备，会设置 `screenGroupId` 和 `screenGroupName`；`status` 为其最近一次向 `POST /status/:deviceId` 的报告 |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`：排期时间所使用的时区（教会的时区，否则为其校区的时区，再否则为 `America/New_York`） |
| GET | `/manifest/:deviceId` | Public | — | 屏幕下载的播放清单：`{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`。`occurrences` 为屏幕组未来 7 天的排期，已解决重叠（`[{ id, title, start, end, endBehavior, items }]`）；`fallback` 为该组默认播放列表的项目；`rev` 为内容的哈希值，用于检测变更。每个项目包含 `cacheKey`、`title`、`mediaType`、`seconds`、`loopVideo`、`url`、可选的请求 `headers`，以及 `resolve`（`url`，或对于屏幕在本地网络中查找的媒体为 `lan`）。需要 `x-device-secret` 请求头（否则返回 401）；设备未分配到屏幕组或该组已不存在时返回 404 |
| POST | `/status/:deviceId` | Public | — | 报告屏幕状态。JSON 请求体会被存储为设备的 `status`，并更新其 `lastActiveDate`。需要 `x-device-secret` 请求头（否则返回 401） |

## 屏幕就绪情况 {#screen-readiness}

基础路径：`/doing/screenReadiness`

选择加入的周六邮件设置，该邮件列出未为周日做好准备的屏幕。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`。`people` 列出可选择的人员，格式为 `[{ id, displayName }]`：包括拥有 Plans.Edit 权限的所有人、教会管理员和调用者本人 |
| POST | `/` | JWT | Plans.Edit | 保存设置。请求体：`{ enabled, personIds }`。不在 `people` 中的 ID 会被丢弃。返回已保存的 `{ enabled, personIds }`；当 `enabled` 为 true 且无人可选时返回 `400` |

## 屏幕组

基础路径：`/doing/screenGroups`

屏幕组是共享同一排期的一组屏幕。`defaultPlaylistId` 指定该组的备用播放列表，在屏幕清单中以 `fallback` 返回。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | 按名称列出屏幕组 |
| GET | `/:id` | JWT | Plans.Edit | 根据 ID 获取屏幕组 |
| POST | `/` | JWT | Plans.Edit | 创建或更新屏幕组（批量）。字段：`name`、`defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | 删除屏幕组及其排期条目 |

## 播放列表

基础路径：`/doing/playlists`

播放列表是具名的有序媒体 `items` 列表，每项为 `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }`，其 `mediaType` 为 `video`、`image` 或 `audio` 之一。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | 按名称列出播放列表 |
| GET | `/:id` | JWT | Plans.Edit | 根据 ID 获取播放列表 |
| POST | `/` | JWT | Plans.Edit | 创建或更新播放列表（批量）。字段：`name`、`items`；`updatedAt` 由服务器设置 |
| DELETE | `/:id` | JWT | Plans.Edit | 删除播放列表 |

## 排期条目

基础路径：`/doing/scheduleEntries`

排期条目将内容放入屏幕组的日程（`screenGroupId`）中。`targetType` 可以是 `playlist`（`targetId` 为播放列表 ID）、`planType`（`targetId` 为计划类型 ID，屏幕会播放该计划类型的当前计划），或 `providerFolder`（`providerId` 和 `providerPath`）。`start` 和 `end` 为教会时区中的挂钟时间，格式为 `YYYY-MM-DDTHH:mm:ss`，不带时区偏移。`recurrenceRule` 为 iCalendar RRULE 字符串（重复频率高于每日的规则仅播放一次），`exceptionDates` 列出需要跳过的日期。`endBehavior` 为 `loop`（默认）、`fallback` 或 `teacherPaced`；已弃用的 `holdLast` 会按 `teacherPaced` 播放。`enabled` 默认为 true。当条目重叠时，最晚开始的那一条会播放。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | 按 `start` 列出教会的所有排期条目 |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | 按 `start` 列出某屏幕组的排期条目 |
| GET | `/:id` | JWT | Plans.Edit | 根据 ID 获取排期条目 |
| POST | `/` | JWT | Plans.Edit | 创建或更新排期条目（批量） |
| DELETE | `/:id` | JWT | Plans.Edit | 删除排期条目 |

## 相关页面

- [会员端点](./membership.md) —— 人员、小组、角色和权限
- [出勤端点](./attendance.md) —— 礼拜和到访记录追踪
- [模块结构](../module-structure.md) —— 代码组织模式
