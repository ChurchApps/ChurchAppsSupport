---
title: "考勤接口"
description: "B1 Admin 和 B1 Checkin 中考勤 API 的参考文档：服务、服务时间、场次、访问记录、签到与签退、人数统计以及标签模板。"
---

# 考勤接口

<div class="article-intro">

考勤模块负责管理服务、服务时间、考勤会话、访问记录和访问会话，并提供人数统计与签到标签模板。它为记录谁参加了哪个服务或小组聚会提供基础设施，支持签到与签退流程（包括向已签到人员的家庭成年成员发送短信），并提供考勤趋势和汇总报表功能。校区现在由成员模块管理；此处的校区路由为只读。

</div>

**基础路径：** `/attendance`

## 校区

基础路径：`/attendance/campuses`

已弃用且只读。校区现在通过成员模块管理：通过 `/membership/campuses`（Settings.Edit）创建、更新和删除校区，相关文档见[成员接口](./membership.md)页面。下面两个路由读取考勤模块自身冻结的校区列表副本，该副本计划移除，因此新的集成也应从 `/membership/campuses` 读取校区。`POST /attendance/campuses` 和 `DELETE /attendance/campuses/:id` 已不再存在。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出教会的所有校区 |
| GET | `/:id` | JWT | — | 按 ID 获取校区 |

## 服务

基础路径：`/attendance/services`

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出所有服务（包含校区信息） |
| GET | `/:id` | JWT | — | 按 ID 获取服务 |
| GET | `/search?campusId=` | JWT | — | 按校区 ID 搜索服务 |
| POST | `/` | JWT | Services.Edit | 创建或更新服务 |
| DELETE | `/:id` | JWT | Services.Edit | 删除服务 |

### 示例：按校区搜索服务

```
GET /attendance/services/search?campusId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "svc-001",
    "churchId": "church-123",
    "campusId": "abc-123",
    "name": "Sunday Morning"
  }
]
```

## 服务时间 {#service-times}

基础路径：`/attendance/servicetimes`

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出所有服务时间。可使用 `?serviceId=` 筛选。添加 `?include=groups` 可附加小组数据。每一行都包含计算得出的 `checkinOpen` 布尔值（仅当服务时间设有签到时间表且当前处于关闭的时间窗口内时为 false）。时间窗口按服务所在校区的时区计算，其次是教会的时区，然后是第一个设有时区的校区，最后是 `America/New_York` |
| GET | `/:id` | JWT | — | 按 ID 获取服务时间 |
| GET | `/search?campusId=&serviceId=` | JWT | — | 按校区和服务搜索服务时间 |
| GET | `/public/:churchId` | Public | — | 获取某教会的校区 → 服务 → 时间树形数据。为网站构建器的 `serviceTimes` 元素提供数据 |
| POST | `/` | JWT | Services.Edit | 创建或更新服务时间。可选的时间表字段：`dayOfWeek`（0 = 周日 … 6 = 周六）、`startTime` / `endTime`（`HH:mm`）、`checkinOpenMinutes`（开始之前）、`checkinCloseMinutes`（结束之后）。只有同时设置了 `dayOfWeek` 和 `startTime` 时，签到才会受时间限制 |
| DELETE | `/:id` | JWT | Services.Edit | 删除服务时间 |

## 小组服务时间

基础路径：`/attendance/groupservicetimes`

将小组与特定服务时间关联。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出所有小组与服务时间的关联。可使用 `?groupId=` 筛选，以获取包含服务名称的关联 |
| GET | `/:id` | JWT | — | 按 ID 获取小组服务时间关联 |
| POST | `/` | JWT | Services.Edit | 创建或更新小组服务时间关联 |
| DELETE | `/:id` | JWT | Services.Edit | 删除小组服务时间关联 |

## 考勤记录

基础路径：`/attendance/attendancerecords`

提供只读的考勤数据汇总视图，用于报表和展示。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | 加载某人的考勤记录。需要 `?personId=` |
| GET | `/my` | JWT | — | 自助查询：当前登录成员最近 12 个月的考勤记录，按最新排序。如果用户未关联到某个人员，则返回 `401`。为 B1 Me 页面中的 **我的考勤** 部分提供数据 |
| GET | `/tree` | JWT | — | 加载完整的考勤树（校区、服务、服务时间、小组） |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | 按可选筛选条件加载考勤趋势数据 |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | 加载某服务在指定周的小组考勤情况 |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | 按小组汇总最近 `weeks` 周（默认 13，最小为 1）内日期的场次出勤情况：`[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`。`averageAttendance` 为每场到访人次，保留一位小数。窗口内没有场次的小组将被排除 |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | 对于分配给该服务时间的每个小组，返回该日期的 `{ groupId, sessionId, attendanceCount }`（`date` 格式为 `YYYY-MM-DD`；若小组没有会话，则 `sessionId` 为 null）。为 B1Admin 中的 **谁还需要考勤** 对话框提供数据 |
| GET | `/engagement?start=&end=` | JWT | Attendance.View and People.View | 指定日期范围的参与度摘要（`start`/`end` 为 `YYYY-MM-DD`，均包含在内），并与紧邻其之前的等长时段进行比较。返回 `{ dates, people, groups, ministries, hasServing, households: { first, returned }, weeks }`。仅当调用者同时拥有 Plans.Edit 时，才会填充志愿者数据（`ministries`，以及每人的 `volunteer` 标志）；否则 `hasServing` 为 `false`，`volunteer` 为 `null`。日期缺失或无效，或范围超出 1–366 天，返回 `400`；缺少权限返回 `403`。支持 B1Admin 的 **Engagement** 选项卡 |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | 按筛选条件（校区、服务、服务时间、小组、日期范围）搜索考勤记录 |

### 示例：考勤趋势

```
GET /attendance/attendancerecords/trend?serviceId=svc-001
Authorization: Bearer <token>
```

```json
[
  { "week": "2025-01-05", "count": 142 },
  { "week": "2025-01-12", "count": 156 },
  { "week": "2025-01-19", "count": 138 }
]
```

## 会话

基础路径：`/attendance/sessions`

小组负责人可以为其所负责的小组创建和更新会话，小组成员和负责人可以列出该小组的会话，无需持有考勤权限。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or group member | 列出所有会话。可使用 `?groupId=` 筛选（包含名称），或使用 `?serviceTimeId=&date=` 筛选某一天的某个礼拜时段（`date` 为 `YYYY-MM-DD`，否则返回 `400`；传入 `groupId` 时忽略此项）。若没有 Attendance.View 权限，调用者必须传入其所属或所负责小组的 `groupId` |
| GET | `/:id` | JWT | Attendance.View | 按 ID 获取会话 |
| POST | `/` | JWT | Attendance.Edit or Group Leader | 创建或更新会话。小组负责人可保存其所负责小组的会话 |
| DELETE | `/:id` | JWT | Attendance.Edit | 删除会话 |

## 访问记录

基础路径：`/attendance/visits`

管理单次访问记录（某人在特定日期的出席），并提供签到流程。

已注册为受管站点的 B1Checkin 平板使用 `b1s_` 站点密钥（而非用户 JWT）进行身份验证（参见[受管签到站点](../../architecture/check-ins.md#managed-check-in-stations)）。站点密钥仅在其模式允许的签到亭路由上被接受：`GET /checkin`、`/active`、`/code/:code` 和 `/availability`，以及 `POST /checkin` 和 `/checkout`。`/station`、`/move`、`/correct` 以及 `/attendance/checkin/page` 和 `/broadcast` 路由始终拒绝站点密钥。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | 列出所有访问记录。可使用 `?personId=` 筛选 |
| GET | `/:id` | JWT | Attendance.View | 按 ID 获取访问记录。若不存在则返回 `404` |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | 加载某服务中指定人员的签到数据。返回包含最近一次记录日期的访问会话的访问记录 |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | 当前访问记录（参见[下文](#current-visits)），针对以逗号分隔的人员 ID 列表，且尚未签退。每条记录包含其 `visitSessions`，每个访问会话都包含其 `session`。`peopleIds` 为空时返回 `400` |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | 当前访问记录（参见[下文](#current-visits)），尚未签退且带有安全码 `code`（不区分大小写），包含 `visitSessions` 及其 `session`。签退时用于查找使用同一安全码签到的所有人 |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | 访问记录所属人员的家庭中的成年人（角色不是 `Child` 的家庭成员）：`[{ personId, name, mobilePhone }]`。找不到该访问记录时返回 `[]` |
| POST | `/` | JWT | Attendance.Edit | 创建或更新访问记录 |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | 提交签到数据。就地更新该家庭当天的访问记录，新增、修改和删除访问会话，使其与提交的内容一致。已签退的访问记录永远不会被修改。仅对新增的出勤触发 `attendance.recorded`。返回 `{ streaks, securityCode }`：`streaks` 将 `peopleIds` 中的每个人员 ID 映射为其截至本周（含本周）的连续出勤周数，`securityCode` 是本批次的 4 个字符安全码（若重新签到的请求将该码回传，则这些人员今天已持有的安全码会保留） |
| GET | `/availability?serviceId=` | JWT 或站点密钥 | Attendance.Checkin 或 Attendance.Edit | 服务时间所安排的每个小组的房间状态：`[{ id, closed, full }]`。当小组设有容量，且所有服务中今日有效的签到人数达到该容量时，`full` 为 true。签到亭房间选择器每 30 秒轮询一次。缺少 `serviceId` 时返回 `400` |
| GET | `/station?serviceId=&date=` | JWT | Attendance.View 或 Attendance.Edit | 某一天某场礼拜的实时监督数据（`date` 为 `YYYY-MM-DD`，默认为今天）：`{ rooms, times, visits, date, today }`。每个房间为 `{ id, name, times, closed, capacity, total, volunteers, minVolunteers, volunteerRatio }`，其中 `total` 和 `volunteers` 统计该小组在所有服务中今日有效的签到人数。`visits` 包含当天该场礼拜的每次到访（无论是否已签出），按最新排序，包含 `id, personId, checkinTime, checkoutTime, checkedOutBy, checkinType` 及其 `visitSessions`；安全码从不包含在内。支持 B1Admin 的 **Live Check-in**。缺少 `serviceId` 或日期格式错误时返回 `400` |
| POST | `/correct` | JWT | Attendance.Edit | 更改今日有效到访的签到类型。请求体：`{ visitId, personId, from, to }`，其中 `from` 和 `to` 为 `member`、`guest` 或 `volunteer` 中两个不同的值（未设类型的到访视为 `member`）。返回 `{ corrected: true }`。若到访已不再有效或其类型不是 `from`，返回 `409` |
| POST | `/move` | JWT | Attendance.Edit | 将有效到访的会话移至同一服务时间的另一小组。请求体：`{ personId, visitId, linkId, sessionId, groupId }`（`linkId` 为 visitSession 的 ID）。仅对目标小组执行容量和比例检查（warn 模式下的比例警告不予确认，因此会拒绝此次移动），然后将 visitSession 指向目标小组当天的会话，如需要则创建该会话。到访记录及其安全码保持不变。返回 `{ moved: true }`。目标小组未安排在该服务时间时返回 `400`；到访已不存在、该人员已在该小组中，或检查拒绝时返回 `409` |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | 签出到访。请求体：`{ visitIds, checkedOutBy?, checkedOutById? }`。将每次到访的 `checkoutTime` 设为当前时间，并保存代为领取的人员信息（以 `OVERRIDE: ` 开头的 `checkedOutBy` 会被截取为前 210 个字符，并附加 ` [station <apiKeyId>]` 或 ` [staff <userId>]`），为每次到访发出一个 `attendance.checkout` webhook，并返回更新后的到访记录。`visitIds` 为空时返回 `[]`。当 `checkedOutBy` 或 `checkedOutById` 与家庭中被标记为不获授权接送的人相符，且 `checkedOutBy` 不以 `OVERRIDE: ` 开头时，返回 `409` 及 `{ error, notAuthorized: true }`；不会签出任何人 |
| DELETE | `/:id` | JWT | Attendance.Edit | 删除访问记录 |

### 示例：签到流程

**第 1 步 -- 加载现有签到数据：**

```
GET /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>
```

```json
[
  {
    "id": "visit-001",
    "personId": "person-1",
    "visitDate": "2025-01-19T00:00:00.000Z",
    "visitSessions": [
      {
        "id": "vs-001",
        "sessionId": "sess-001",
        "visitId": "visit-001",
        "session": {
          "id": "sess-001",
          "groupId": "group-001",
          "serviceTimeId": "st-001",
          "sessionDate": "2025-01-19T00:00:00.000Z"
        }
      }
    ]
  }
]
```

**第 2 步 -- 提交签到：**

```
POST /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>

[
  {
    "personId": "person-1",
    "visitSessions": [
      {
        "session": { "serviceTimeId": "st-001", "groupId": "group-001" }
      }
    ]
  }
]
```

如果目标服务时间设有签到时间表且其时间窗口已关闭（按与 `checkinOpen` 相同的校区优先时区顺序计算），则不会保存任何数据，响应为 `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`。容量和志愿者比例超限同样返回 409（`error: "capacity"` 或 `"ratio"`）。某人今天已持有的会话（每次签到时重新提交）会跳过时间窗口检查，因此家庭成员可以在之前某个服务时间的窗口关闭后，仍然添加一个开放中的服务时间。

### 哪些访问记录算作当前 {#current-visits}

签到路由中的“今天”是礼拜举行地的日历日期（先取校区时区，其次取教会时区），而非服务器的日期。仍未签退的访问记录在签到后 12 小时内也算作当前，以便孩子可以在跨过午夜的活动结束后接走。

## 访问会话

基础路径：`/attendance/visitsessions`

管理访问记录与会话之间的关联（某人在某次访问中具体参加了哪个会话）。同时提供快速记录接口和下载/导出接口。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | 列出访问会话。可使用 `?sessionId=` 筛选。小组负责人可查看其所负责小组的访问会话 |
| GET | `/:id` | JWT | Attendance.View | 按 ID 获取访问会话 |
| GET | `/download/:sessionId` | JWT | Attendance.View | 下载某会话的考勤数据（返回人员姓名及出席/缺席状态） |
| POST | `/` | JWT | Attendance.Edit | 创建或更新访问会话 |
| POST | `/log` | JWT | Attendance.Edit 或小组负责人 | 快速为某人在某会话中记录考勤。若该人员当天的任一到访中已有该会话的记录，则不做任何操作；否则如有需要会创建到访记录。小组负责人可为其所负责的小组记录考勤 |
| DELETE | `/:id` | JWT | Attendance.Edit | 按 ID 删除访问会话 |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit 或小组负责人 | 将某人从会话中移除。删除该人员在此会话中的所有到访会话（包括重复项），以及其中已无会话的到访记录。小组负责人可移除其所负责小组的考勤 |

### 示例：快速记录考勤

```
POST /attendance/visitsessions/log
Authorization: Bearer <token>

{
  "personId": "person-001",
  "visitSessions": [
    { "sessionId": "sess-001" }
  ]
}
```

```json
{}
```

### 示例：下载会话考勤

```
GET /attendance/visitsessions/download/sess-001
Authorization: Bearer <token>
```

```json
[
  {
    "id": "vs-001",
    "personId": "person-001",
    "visitId": "visit-001",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "John Smith",
    "status": "present"
  },
  {
    "id": "",
    "personId": "person-002",
    "visitId": "",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "Jane Doe",
    "status": "absent"
  }
]
```

## 签到

基础路径：`/attendance/checkin`

为签到提供的支持接口：签到亭所需的教会设置，以及向已签到人员的家庭成年成员发送短信。签到相关的短信接口由 B1Admin 的 **Live Check-in**（呼叫家长、紧急广播）调用；B1Checkin 签到亭不再发送短信，站点密钥只能调用 `GET /settings`。短信通过教会的短信服务商发送至家庭中每位成年成员（角色不是 `Child` 的家庭成员）的手机号码。没有手机号码或已退出短信的成年人会被跳过，多名成年人共用的号码只会发送一次，单次请求最多发送至 500 个号码。每次发送都会保存为已发送短信，并附带每位收件人的投递日志。关于签到各部分如何协同工作，请参见[签到](../../architecture/check-ins.md)。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | 签到站所需的教会设置：`{ gradePromotionDate, checkinAnnouncement }`。未设置时，`gradePromotionDate` 为 `null`，`checkinAnnouncement` 为 `""` |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | 向一位已签到人员的家庭成年成员发送短信。请求体：`{ visitId, message }`（`message` 最多 480 个字符）。返回 `{ sent, failed, skippedOptedOut, skippedNoPhone }`。缺少字段、短信过长或教会没有短信服务商时返回 `400`；找不到访问记录时返回 `404` |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | 向某服务中仍在签到的所有人（`serviceId` 下今天没有签退时间的访问记录）的家庭成年成员发送短信。请求体：`{ serviceId, message }`（`message` 最多 480 个字符）。返回 `{ sent, failed, skippedOptedOut, skippedNoPhone }`；没有人签到时 `sent: 0`。每个教会每小时限 10 次广播（返回 `429`）；其他原因同 `/page`，返回 `400` |

## 人数统计

基础路径：`/attendance/headcounts`

手动录入的人数统计：某日某服务、服务时间或小组的人数。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | 列出人数统计，按日期由新到旧排序。可使用 `?serviceTimeId=` 或 `?groupId=` 筛选。未筛选的列表还包含 `serviceName` 和 `serviceTimeName` |
| GET | `/:id` | JWT | Attendance.View | 按 ID 获取人数统计 |
| POST | `/` | JWT | Attendance.Edit | 创建或更新人数统计（批量）。每一项都需要 `headcountDate`、不小于零的整数 `value`，以及至少一个 `serviceId`、`serviceTimeId` 或 `groupId`（`campusId` 为可选）；否则返回 `400`。新记录会将调用者记为 `enteredBy` |
| DELETE | `/:id` | JWT | Attendance.Edit | 删除人数统计 |

## 标签模板

基础路径：`/attendance/labeltemplates`

可设计的签到标签版式。每个模板都有 `name`、`labelType`、`width`、`height`、`content` 以及 `isDefault` 标记；每个教会在每种 `labelType` 下最多只有一个默认模板。

| 方法 | 路径 | 认证 | 权限 | 说明 |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | 列出教会的标签模板，按名称排序 |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | 按 ID 获取标签模板 |
| POST | `/` | JWT | Attendance.Edit | 创建或更新标签模板（批量）。保存 `isDefault` 为 true 的模板时，会清除该教会同一 `labelType` 的其他模板的 `isDefault` |
| DELETE | `/:id` | JWT | Attendance.Edit | 删除标签模板 |

## 相关页面

- [签到](../../architecture/check-ins.md) —— 签到在签到站、成员应用和管理应用中的运作方式
- [成员接口](./membership.md) —— 人员、小组、角色和教会管理
- [身份验证与权限](./authentication.md) —— 登录流程、JWT、权限模型
- [模块结构](../module-structure.md) —— 代码组织模式
