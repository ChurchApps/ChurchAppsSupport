---
title: "签到"
description: "签到在 B1Checkin、B1App 和 B1 Admin 中的工作方式：考勤数据模型、将小组作为房间、容量限制和接送安全规则。"
---

# 签到

<div class="article-intro">

签到是一个系统，拥有三个入口：用于有人值守和自助服务站点的 B1Checkin 自助机应用、B1App 成员门户内的自助签到，以及 B1Admin 中的管理端出勤功能。这三者都写入核心 Api 中的同一个出勤模块，并且课堂路由完全由小组驱动——系统中不存在单独的"地点"或"教室"实体。在此之上还有一层儿童安全机制：按次访问的签到类型、服务端的容量和志愿者比例门控、自助机端的年龄/年级资格检查、离场时的可信接送人验证，以及通过教会的短信服务商进行的家长呼叫。本页介绍数据模型、签到流程、安全机制以及标签打印流程。

</div>

## 概览

```
┌──────────────────────────┐
│ B1Checkin（Expo 自助机）  │──┐         ┌──────────────────────────────────────────────┐
│  查找 → 家庭 →           │  │         │ Api                                          │
│  小组 → 完成/打印         │  │  HTTPS  │  ┌─ membership 模块 ──────────────────────┐ │
├──────────────────────────┤  ├───────▶ │  │ people · households · groups          │ │
│ B1App（自助签到）         │──┤         │  └─────────────────────────────────────────┘ │
│  /mobile/checkin 屏幕     │  │         │  ┌─ attendance 模块 ───────────────────────┐ │
├──────────────────────────┤  │         │  │ campuses → services → serviceTimes      │ │
│ B1Admin（工作人员）       │──┘         │  │ groupServiceTimes  （房间路由）          │ │
│  设置 · 报表 ·            │            │  │ sessions ← visitSessions → visits       │ │
│  标签设计器               │            │  │ labelTemplates                          │ │
└──────────────────────────┘            │  └─────────────────────────────────────────┘ │
                                        └──────────────────────────────────────────────┘

标签打印路径（仅限自助机）：
POST /attendance/visits/checkin ──▶ { securityCode, streaks }
  └▶ LabelHelper（标签模板，或内置的 HTML 备用模板）
       └▶ LabelRenderer → HTML 文档 + 内联 SVG 条码
            └▶ PrintUI：WebView 渲染 → ViewShot JPG 截图
                 └▶ printer-helper native module → Brother QL / Zebra / ZPL, TSPL, ESC/POS
```

| 入口 | 代码仓库 | 技术栈 | 角色 |
|---------|------|-------|------|
| 自助机 | `B1Checkin` | Expo / React Native，expo-router 文件路由；为 Android、Amazon Fire 和 iOS 使用 EAS 构建；通过 `expo-updates` 进行 OTA 更新 | 有人值守或自助服务站，支持标签打印和可验证的离场 |
| 自助签到 | `B1App` | Next.js（b1.church 成员门户） | 已登录的成员通过手机为自己的家庭签到；不支持打印 |
| 管理端 | `B1Admin` | React SPA | 配置礼拜结构、为礼拜时间分配小组、设计标签、录入手动出勤、运行报表 |

这三者都通过 `ApiHelper` 调用同样的两个 API 模块：**MembershipApi**（`/membership`）用于人员、家庭和小组；**AttendanceApi**（`/attendance`）用于下文中的其他所有功能。

## 数据模型（`Api/src/modules/attendance`）

| 实体 / 数据表 | 关键字段 | 含义 |
|----------------|-----------|---------|
| `campuses` | name, address | 此处已弃用——校区在会员模块（`/membership/campuses`）中维护；出勤模块中的副本已冻结为只读，供旧版读取器使用（`models/Campus.ts`） |
| `services` | campusId, name | 定期举行的聚会，例如"周日早间"（`models/Service.ts`） |
| `serviceTimes` | serviceId, name, dayOfWeek, startTime, endTime, checkinOpenMinutes, checkinCloseMinutes | 某场礼拜中的一个时段，例如 "9:00 AM"（`models/ServiceTime.ts`）。排期栏位为可选项，并驱动[签到窗口](#scheduled-check-in-windows) |
| `groupServiceTimes` | groupId, serviceTimeId | 连接表：哪些小组（教室）在哪些礼拜时间聚会（`models/GroupServiceTime.ts`） |
| `sessions` | groupId, serviceTimeId, sessionDate | 某小组在某一日期的一次聚会——在签到时惰性创建（`models/Session.ts`） |
| `visits` | personId, serviceId, visitDate, checkinTime, securityCode, checkinType, checkedInById, checkoutTime, checkedOutBy, checkedOutById | 某人在某一日期的一次出席（`models/Visit.ts`）。`checkinType` 为 `member` / `guest` / `volunteer`（NULL 表示旧版成员），由自助机设置，并供容量/比例门控使用。`checkedInById` 为完成家庭签到的会员人员（参见[谁完成了签到](#who-checked-in)）；读取时会填入一个临时的 `checkedInBy` 显示名称，且从不保存。`checkoutTime` / `checkedOutBy` / `checkedOutById` 由签离操作盖章 |
| `visitSessions` | visitId, sessionId | 某次到访涵盖哪些场次——签到两个礼拜时间的儿童会获得两行记录（`models/VisitSession.ts`） |
| `labelTemplates` | name, labelType（`nametag`/`pickup`）, width, height, isDefault, content（JSON 区块） | 可设计的标签布局（`models/LabelTemplate.ts`） |

### 完成签到如何持久化

`VisitController.postCheckin`（`Api/src/modules/attendance/controllers/VisitController.ts`）处理 `POST /attendance/visits/checkin?serviceId=&peopleIds=`。请求体是一个 `Visit` 对象数组，每个对象都带有 `visitSessions`，其中嵌入的 `session` 仅指定一个 `(serviceTimeId, groupId)` 组合。服务器随后会：

1. **审核提交者。** 非工作人员（成员自助签到）只能为自己的家庭签到，任何非 `member` 的 `checkinType` 都会被清除，且 `checkedInById` 会被强制设为其自身的 `au.personId`。工作人员/自助机的调用者只有在 `CheckedInByHelper.keepChurchPeopleOnly()`（`helpers/CheckedInByHelper.ts`）确认提交的 `checkedInById` 是教会中当前的人员时才会保留该值；其他情况一律清除，因此客户端无法将签到归因于外部人员。
2. **在任何写入之前先检查容量和比例。** `evaluateGates()` → `CheckinGateHelper.evaluate()` 会根据当前的在场人数，检查每个目标房间的容量、访客容量、关闭标志以及志愿者比例。postCheckin **不是事务性的**，因此门控必须在第一次保存之前运行——一旦出现严重违规，将返回 409，指出违规的房间，且不会保存任何内容。参见[容量与志愿者比例门控](#capacity-and-volunteer-ratio-gates)。
3. **惰性解析场次。** `getSessionId()` 会为 `(groupId, serviceTimeId, today)` 查找或创建 `sessions` 行——场次 ID 按日期在进程内缓存。“今天”始终是礼拜举行地的日历日期，而非服务器的日期：`CheckinDays`（`helpers/CheckinDays.ts`）根据 `CheckinTimeZoneHelper` 加载的时区（先取校区，其次取教会）解析该日期；若美洲以外且从未设置时区的教会，则保持使用 UTC。新建的场次会触发 `session.created` webhook。该循环是一个被等待的 `for..of`——早先使用的非等待 `forEach(async …)` 与保存操作产生了竞争，导致首个场次创建时写入了 NULL 的 sessionId（已修复；循环处附有代码注释说明）。
4. **就地更新当天的记录。** `CheckinPlanHelper.plan` 会将提交的集合与这些人员今天在该礼拜时段已有的访问记录进行比较，计算出需要新增、修改和删除的内容；这些更改会在 `withAttendanceTransaction` 内一并写入。为某个家庭重新签到是一个幂等的“当前状态”操作，而非追加，访问记录 ID 在此过程中保持不变。已带有 `checkoutTime` 的访问记录永远不会被修改：为已被接走的孩子再次签到会创建新的访问记录。传入 `?checkDuplicates=true` 则会返回 `{ duplicates: [personId…] }` 而不写入任何内容，自助机正是借此在覆盖前发出警告。
5. **为每批次生成一个安全码。** `SecurityCodeHelper.generate()` 使用字符集 `23456789BCDFGHJKLMNPQRSTVWXYZ` 生成 4 位安全码（不含元音字母和易混淆字符，因此安全码不会拼成单词，也不易被误读）。服务器会针对同一教会当天未签离的到访记录进行碰撞重试，并将该安全码盖在批次中的每一条到访记录上。
6. **返回 `{ streaks, securityCode }`。** `streaks` 将 personId 映射到连续出勤周数；自助机会在里程碑（每 5 周）时以彩纸效果庆祝。

### 谁完成了签到 {#who-checked-in}

`visits.checkedInById`（现有字段，无需迁移）记录完成家庭签到的成年人。B1Checkin 在 `app/lookup.tsx` 中设置该字段：加载家庭后，它会对查询到的人员调用 `VisitHelper.getCheckedInById()`（从包含 `householdRole` 和 `birthDate` 的家庭列表中重新读取）。该规则刻意从严：不能是 `householdRole: "Child"`；若已知出生日期，则须年满 18 岁（`EligibilityHelper.ageInMonths >= 216`）；若无出生日期，则只有 `Head` 或 `Spouse` 才算数（`Other` 可能是孙辈或寄养儿童）。其他情况不记录任何人（`""` → `undefined`）。`CachedData.checkedInById` 会在每次选择人员时以及完成后重置，而 `VisitHelper.stampCheckedInBy()` 会在提交时将其写入每条待处理的到访记录，因此上周延续下来的到访记录永远不会保留过时的值。B1App 自助签到不会发送该字段；由服务器为调用者盖章。

读取时，`CheckedInByHelper` 会通过一次批量的 `MembershipModuleGateway.loadPeople` 调用解析姓名（对于已删除或未知的人员，则为 `""`）。

### 签到详情的读取端 {#read-side-for-check-in-details}

- `GET /attendance/visitsessions?sessionId=` 会在每个嵌入的 `visit` 上返回 `checkinTime`、`checkedInBy`、`checkoutTime` 和 `checkedOutBy`（与 `personId` 和 `checkinType` 并列；`VisitSessionRepo` 会联接 `visits`）。
- `GET /attendance/attendancerecords?personId=` 的记录同样带有这四个字段（`AttendanceRepo`）。
- `GET /attendance/visitsessions/download/:sessionId` 的行由 `toSessionDownloadRow()`（`VisitSessionController.ts`）构建，并额外包含 `checkinTime`、`checkedInBy`、`checkoutTime`、`checkedOutBy` 和 `checkinType`。

B1Admin 通过一个列定义渲染这些字段：`B1Admin/src/attendance/checkinDetails.ts`（`checkinDetailColumns`：Checked In、Checked In By、Checked Out、Picked Up By）。`visibleCheckinColumns()` 始终显示 Checked In，并且仅当某一行有值时才加入其他列。它被以下页面共用：场次名册（`groups/components/SessionAttendance.tsx`，同时会将这些列加入 CSV，将时间格式化为时钟格式，并将 `checkedOutBy` 重命名为 `pickedUpBy`）、人员历史（`people/components/PersonAttendance.tsx`），以及出勤页面的**今日**房间名册（`attendance/components/RoomRosterDialog.tsx`）。名册会加载 `GET /attendance/sessions?groupId=`，保留日期为今天（以浏览器本地日期为准）的场次，获取每个场次的 visitSessions，通过 `GET /membership/people/ids` 解析姓名，按 `checkinTime` 排序，并根据没有 `checkoutTime` 的行汇总出 `"{checkedIn} checked in, {stillHere} not picked up yet"`；只有当今天的场次跨越多个礼拜时间时，才会出现礼拜时间列。

每条带有新出勤的访问记录也会触发 `attendance.recorded` webhook；重新提交相同的房间不会再次触发。读取端 `GET /attendance/visits/checkin` 会返回这些人员自**最近一次记录日期**起的访问记录——若该日期为上一周，则会去掉 ID，因此客户端收到的是上周房间选择的预填副本，保存后将作为新记录写入。`VisitController.dropClosedTemplateSessions()` 会先从这些较早日期的模板中剔除以下场次：其小组为 `checkinClosed`，或其礼拜时段的签到窗口当前已关闭，以免一条记住的选择导致整批签到被拒绝。当天的访问记录保持完整，但已被接走的记录会在返回时去掉 ID 和房间，因此该人员必须重新选择房间才能再次签到。

### 离场

两个端点完成整个流程（`VisitController`）：

- `GET /attendance/visits/code/:code` — 带有该安全码、尚未签退的当前访问记录，并填充其场次。“当前”（`CheckinDays.isCurrent`）指在礼拜举行地日期为今天，或在过去 12 小时内签到，以便孩子仍可在跨过午夜的活动结束后被接走。
- `GET /attendance/visits/active?peopleIds=a,b,c`：列出指定人员当前尚未签退的访问记录（适用同一规则）（ID 和场次）（`VisitRepo.loadActiveTodayByPeople`，即带有 `personId IN (...)` 条件的 `loadByCodeToday` 查询）。权限检查与 `code/:code` 相同（`attendance.view` 或 `attendance.checkin`）。在没有打印安全码时，支持通过姓名或电话办理签退。
- `POST /attendance/visits/checkout` —— 请求体为 `{ visitIds, checkedOutBy?, checkedOutById? }`；盖上 `checkoutTime` 以及接走人的信息，并为每条到访记录触发一个 `attendance.checkout` webhook。只有列出的到访记录会被更新，这正是逐个儿童签离得以实现的原因：自助机只发送其中的一部分，其余记录则仍在同一安全码下保持开放。

权限：自助机使用 `attendance.checkin` 进行身份验证，该权限恰好授予签到/签离/标签模板相关的接口，外加自助机所需的、无需 `people.view` 的家庭查询（电话/姓名搜索、签到模型中的家庭成员，以及家庭接送人名单）。B1Checkin 的 `SessionHelper.filterChurches` 只会提供账号拥有 `Attendance/Checkin` 或 `Attendance/Edit` 权限的教会。`Checkin` 已不再属于 Everyone（null 角色）的权限（`RoleHelper` 以及迁移脚本 `2026-11-01_remove_everyone_checkin`），因此必须通过真正的角色授予；`attendance.view`/`attendance.edit` 涵盖报表和手动录入；礼拜结构（礼拜、礼拜时间、小组分配）则需要 `services.edit`。成员自助签到（B1App）无需任何权限：任何在本教会拥有已关联人员的已登录用户，都可以调用 `GET`/`POST /attendance/visits/checkin`，服务器会将提交的 `personId` 限制在调用者自己的家庭范围内（否则返回 403——正是这一限制防止了其他家庭的 `securityCode` 被读取）。成员资格即是授权；成员是否能看到该功能，则由教会的 B1App 导航标签页控制。其他签到端点（`code/:code`、`checkout`、`guardians`、`CheckinController`）仍仅限自助机/工作人员使用。

### 受管签到站点 {#managed-check-in-stations}

签到亭通常使用已登录工作人员用户的 JWT 运行。注册后，它将变为**站点**：即 `scopes` 恰好为 `station:self`、`station:manned` 或 `station:checkout`（`Api/src/shared/auth/station.ts`）的 `apiKeys` 记录，以 `b1s_<prefix>.<secret>` 形式的 Bearer 令牌呈现。

- `POST /membership/apiKeys/stations`（`settings.edit`）——`{ name, mode }`（名称 1–60 个字符）创建密钥，并一次性返回 `{ id, name, mode, key }`，同时带有 `Cache-Control: no-store`；若附带 `id`，则重命名或重新设置现有站点密钥的模式。`GET /membership/apiKeys/stations`（`settings.edit`）列出 `{ id, name, mode, lastUsedAt }`；撤销使用常规的 `DELETE /membership/apiKeys/:id`。站点密钥会从 `GET /membership/apiKeys` 中过滤掉，因此不会出现在集成密钥中。
- `GET /membership/apiKeys/station`——仅可由站点身份调用；返回 `{ id, name, mode, churchId }`。
- `CustomAuthProvider` 会将 `b1s_` 令牌解析为 `Principal`（`station:` 作用域仅在带有 `b1s_` 前缀时生效，反之亦然），其 `apiName: "B1Station"`，`id` 为密钥 ID，无 `personId`，且仅拥有 `Attendance__Checkin` 权限，同时更新 `lastUsedAt`。登记用户的角色永远不会被继承。随后，`stationAccess(mode, method, path)` 会对精确路由进行允许列表检查，其他请求则以匿名身份通过认证：各模式下均允许的 GET 路由为 `membership/{apiKeys/station, campuses, groups, people/search, people/search/phone, people/ids, people/household/:id}` 以及 `attendance/{services, servicetimes, groupservicetimes, labeltemplates, checkin/settings, visits/availability, visits/code/:code}`；`GET`/`POST attendance/visits/checkin` 和 `POST membership/people/stationGuest` 在签出模式之外允许；`GET attendance/visits/active`、`GET membership/householdPickup/:id` 和 `POST attendance/visits/checkout` 在自助模式之外允许。实时监督台、房间调动、类型更正、发送短信以及其他人员路由始终被拒绝。

在签到亭上，`SessionHelper.enroll()`（管理设置 → **Register station**）会提交当前模式，删除工作人员 JWT，并将 `{ api, church, key, id }` 存入 SecureStore 的 `stationCredentials` 中（从不存入 AsyncStorage；网页版本将其保存在内存中，因此页面重新加载后会丢失）。启动时 `restore()` 优先使用站点凭据，并在收到 401/403 时将其丢弃。注册站点在任何屏幕上运行时，`usePrivacyTimer` 每 15 秒调用一次 `SessionHelper.refreshDevice()`：若模式更改，则清除家庭信息并重置到新的 `home`；收到 401/403（已撤销）则清除会话并返回登录界面。工作人员登录（`SessionHelper.save`）会删除所有已保存的站点凭据。B1Admin 通过 Live Check-in 的 **Stations** 选项卡管理站点。

## 小组驱动房间路由

系统中的任何地方都没有房间或教室实体。"房间"就是启用了 `trackAttendance` 的会员**小组**，并通过 `groupServiceTimes` 关联到一个或多个礼拜时间。影响自助机行为的小组字段（位于 `Api/src/modules/membership/models/Group.ts`）如下：

| 字段 | 效果 |
|------|--------|
| `trackAttendance` | 小组是否参与出勤；B1Admin 的设置树会将没有任何 `groupServiceTimes` 行的 `trackAttendance` 小组标记为未分配 |
| `parentPickup` | 标记为儿童房间：签到到该小组会使到访成为"儿童"到访，并打印家长接送标签，同时将安全码印在名牌上 |
| `printNametag` | 签到到该小组时是否打印名牌 |
| `capacity` / `guestCapacity` / `checkinClosed` | 房间容量限制以及硬性"关闭"开关，由签到门控在服务端强制执行（可在 B1Admin 的小组设置中"Check-In Capacity"（签到容量）下编辑） |
| `volunteerRatio` / `minVolunteers` | 儿童与志愿者的比例以及最低志愿者人数，按全教会的 `ratioEnforcement` 设置执行 |
| `minAgeMonths` / `maxAgeMonths` / `minGrade` / `maxGrade` | 年龄/年级资格范围，在自助机端计算，用于突出或淡化显示房间 |

每个客户端的数据组织方式相同（例如 `B1Checkin/app/services.tsx`、`B1App/src/app/[sdSlug]/mobile/components/screens/CheckinPage.tsx`）：并行加载 `GET /attendance/servicetimes?serviceId=`、`GET /attendance/groupservicetimes` 和 `GET /membership/groups`，然后对每个礼拜时间，将 `groupServiceTimes` 行指向它的小组收集到 `serviceTime.groups` 中。该数组即为房间选择器所显示的内容，并按小组的 `categoryName` 组织。

分配关系在 B1Admin 的小组页面中编辑（`B1Admin/src/groups/components/ServiceTimesEdit.tsx`——`POST`/`DELETE /attendance/groupservicetimes`），整个校区 → 礼拜 → 礼拜时间 → 小组的树形结构则在 `B1Admin/src/attendance/components/AttendanceSetup.tsx` 中通过 `GET /attendance/attendancerecords/tree` 进行可视化展示。

:::info
由于小组是唯一的事实来源，同一套小组成员资格同时驱动自助机路由、B1Admin 小组页面中类似名册的出勤功能以及出勤报表——将小组分配到礼拜时间，是使其成为签到目的地所需的唯一步骤。
:::

## 儿童安全

### 签到类型 {#check-in-types}

每条到访记录都携带一个 `checkinType`——`member`、`guest` 或 `volunteer`（NULL 表示旧版/成员）。该类型由**自助机端**选择：在展开的成员行上通过 Member / Guest / Volunteer 标签进行选择（`B1Checkin/src/components/MemberServiceTimes.tsx`），并在完成时（`app/checkinComplete.tsx`）盖到每条待定的到访记录上，默认为 `member`。服务器在门控中使用该类型——志愿者计入比例覆盖，而非计入容量；访客则计入 `guestCapacity`。

### 容量与志愿者比例门控 {#capacity-and-volunteer-ratio-gates}

`CheckinGateHelper.evaluate()`（`Api/src/modules/attendance/helpers/CheckinGateHelper.ts`）在 `postCheckin` 保存之前运行（该端点非事务性，因此"先门控后保存"是正确性的保障机制）。它会按目标小组加载当前的在场人数（`VisitRepo.countActiveByGroupToday`），并通过会员模块网关加载小组配置，然后对违规情况进行分类：

- **严重（始终阻止）：** `checkinClosed`（仅针对新到达的人员：该人员当天已持有的场次不会触发此规则，因此在工作人员关闭房间后，家庭重新提交其现有到访记录时不会被拒绝）、`当前人数 + 即将签到人数 > capacity`、访客人数超过 `guestCapacity`。整个批次会被拒绝，并返回 `409 { error: "capacity", groups: [{ groupId, groupName, reason }] }`——自助机会显示所指明的房间。
- **比例（警告或阻止）：** 将非志愿者人员签入某房间时，若 `志愿者人数 < minVolunteers`、完全没有志愿者，或 `儿童人数 > 志愿者人数 × volunteerRatio`。严重程度由教会的 `ratioEnforcement` 设置决定（默认为 `"warn"`，可选 `"block"`，在 B1Admin 的 Manage Church → Check-In（管理教会 → 签到）中编辑，`CheckinSettingsEdit.tsx`）。警告模式下会返回 `409 { warning: true, error: "ratio", … }`，除非客户端携带 `acknowledgeWarnings=true` 重新提交——这次重新提交即是自助机上工作人员确认覆盖的方式。

### 签到窗口排期 {#scheduled-check-in-windows}

礼拜时间可以携带一个可选的每周排期（`dayOfWeek` 为 0–6，其中 0 表示周日；`startTime`/`endTime` 为 `HH:mm` 格式；以及 `checkinOpenMinutes`、`checkinCloseMinutes`），可在 B1Admin 的 **Attendance → Setup**（出勤 → 设置）礼拜时间表单中编辑（`B1Admin/src/attendance/components/ServiceTimeEdit.tsx`，"Check-in Schedule"（签到计划））。`CheckinGateHelper.hasSchedule()` 只有在 `dayOfWeek` 和 `startTime` 均已设置时，才会将礼拜时间视为已排期；未排期的礼拜时间永远不受时间门控。`isServiceTimeOpen()` 以本地挂钟时间计算窗口（`DateHelper.toChurchTime`）。时区由 `CheckinTimeZoneHelper.load()`（`Api/src/modules/attendance/helpers/CheckinTimeZoneHelper.ts`）按礼拜时间逐一解析：首先使用礼拜所属校区的 `timezone`（`service.campusId`，通过 `MembershipModuleGateway.loadCampusTimeZones`）；其次是教会的 `timeZone`（在 B1Admin 的教会信息中设置）；再次是第一个设有 `timezone` 的未删除校区（`loadCampusTimeZone`）；最后才是 `America/New_York`。之所以校区优先，是因为大多数教会的教会时区都被回填为 `America/New_York`。下文的列表和提交路径均以相同方式解析时区。窗口从开始前 `checkinOpenMinutes` 分钟开始，到结束后 `checkinCloseMinutes` 分钟结束（若无结束时间，则从开始后算起），并可处理跨午夜或跨周边界的窗口。

该窗口在两处强制执行：

- **列表：** `GET /attendance/servicetimes` 会为每行附加一个计算得出的 `checkinOpen` 布尔值。B1App 的自助签到（`CheckinPage.tsx`）和 B1Checkin 的礼拜选择器（`app/services.tsx`）会保留所有礼拜时间。当某场礼拜的所有时间均已关闭时，它们会显示最近的开放时间（B1App 中为"Check-in opens Sun 9:30 AM."（签到将于周日 9:30 开放），B1Checkin 中为"Check-in for this service opens Sun 9:30 AM."（本场礼拜的签到将于周日 9:30 开放），来自 `CheckinHelper.opensLabel` / `ServiceTimeHelper.getOpensLabel`）；如果无法计算出开放时间，则回退为"Check-in isn't open for this service right now."（本场礼拜目前未开放签到）（自助机提供返回按钮，供选择其他礼拜）。否则，已关闭的时间会以不可选择的"Closed"/"Closed · opens 9:30 AM"行显示。B1Checkin 的家庭屏幕（`MemberServiceTimes.tsx`）会使用 `ServiceTimeHelper.isCheckinOpen()` 根据设备时钟实时重新评估开放状态（使用设备时区而非教会时区），因此长时间运行的自助机能够准时开放和关闭；并且在某人已签到的已关闭礼拜时间上，会显示"Kids Room 1 · Checked in"（小组名称 · 已签到）。
- **提交：** 在 `evaluateGates()` 中，于容量/比例评估之前，`findClosedServiceTimeGroups()` 会在任何目标场次的礼拜时间超出其窗口时，以 `409 { error: "notOpen", groups: [{ groupId, groupName, reason: "notOpen" }] }` 拒绝该批次。由于某家庭当天已有的到访记录会随每次签到重新提交，因此该人员已经持有的场次（现有到访记录中的 `personId|sessionId`）会跳过此门控，因此即使较早的窗口已经关闭，添加一个仍然开放的较晚礼拜时间也不会被拒绝。B1Checkin 通过其硬门控屏幕呈现此结果，并显示原因"check-in isn't open right now"（签到目前未开放）（容量违规仍显示"room is full or closed"（房间已满或已关闭））。

### 年龄/年级资格（自助机端） {#agegrade-eligibility-kiosk-side}

房间资格是建议性的 UI，在自助机端计算，服务器并不强制执行。`B1Checkin/src/helpers/EligibilityHelper.ts` 将人员的出生日期/年级与小组的 `minAgeMonths`/`maxAgeMonths`/`minGrade`/`maxGrade` 进行比较（年级顺序：PreK、K、1–12、Graduated），并返回 `eligible`（符合）/ `ineligible`（不符合）/ `unknown`（未知）——缺失数据会得到 `unknown`，且永远不会隐藏房间。年龄和年级以教会的**年级升级日期**（`gradePromotionDate` 设置，格式为 `"MM-DD"`，在 `B1Admin/src/settings/components/GradePromotionSettingsEdit.tsx` 中编辑）为准计算；自助机从 `GET /attendance/checkin/settings`（返回 `{ gradePromotionDate, checkinAnnouncement }`）获取该日期，`resolveAsOfDate` 会选取今天或之前最近的一次发生日期。房间选择器会高亮显示符合条件的房间，并淡化不符合条件的房间；选择被淡化的房间需要工作人员确认。

### 可信接送与未授权接送 {#trusted-and-not-authorized-pickup}

接送人员是会员实体，按家庭划分：`householdPickupPeople`（`Api/src/modules/membership/models/HouseholdPickupPerson.ts`——householdId、可选的 personId、name、photoUrl、relationship、`status` 为 `trusted` / `notAuthorized`，以及 notes）。其 CRUD 操作包括 `GET /membership/householdpickup/:householdId`（任何已通过身份验证的教会用户均可访问，以便自助机读取），以及受 `people.edit` 控制的 `POST` / `DELETE`。工作人员在人员页面的 **Pickup**（接送）卡片上管理该名单（`B1Admin/src/people/components/PickupPeople.tsx`）——包括照片、关系，以及可信/未授权状态标签。带有 `personId` 的条目还会以 `tel:` 链接形式显示该人员的电话（依次为手机、家庭电话、工作电话，通过 `GET /membership/people/ids` 获取）。

在签出（`B1Checkin/app/checkout.tsx`）时，签到亭会加载该家庭的接送人名单：`trusted` 条目显示为可点击的接送卡片，与家庭成年人的照片网格并列；自由输入的 "Other" 姓名会与 `notAuthorized` 条目进行模糊匹配（Levenshtein，`src/helpers/PickupMatchHelper.ts`）——一旦匹配，签出将被阻止，并弹出警告面板及工作人员的 **Override** 按钮。覆盖操作会记录在到访记录本身上：它通过常规的 `POST /attendance/visits/checkout` 提交 `checkedOutBy` 为 `"OVERRIDE: {name}"`，服务器会将该值截取为 210 个字符，并附加 ` [station <apiKeyId>]`（站点密钥身份）或 ` [staff <userId>]`，因此它会出现在出勤记录和 `attendance.checkout` webhook 中，而不是单独的审计表。共用站点记录的是站点，而非志愿者。

服务器会再次检查名单，因为自助服务终端的副本可能已过时。除非 `checkedOutBy` 以 `OVERRIDE: ` 开头，否则 `VisitController` 会加载正在签出的每个家庭中被标记为不获授权接送的人员（`MembershipModuleGateway.loadNotAuthorizedPickups`），并运行相同的匹配（`Api/src/modules/attendance/helpers/PickupMatchHelper.ts`，该文件必须与自助服务终端的副本保持一致）。匹配成功时返回 `409` 并带有 `notAuthorized: true`，且不会签出任何人；随后自助服务终端（`src/hooks/usePickupReview.ts`）会显示其常规警告及**覆盖**按钮。

### 呼叫家长与紧急广播 {#page-a-parent-and-emergency-broadcast}

`CheckinController`（`Api/src/modules/attendance/controllers/CheckinController.ts`，路由 `/attendance/checkin`）提供两个短信端点：

- `POST /page` —— `{ visitId, message }`：呼叫某个已签到儿童的家庭成年人。由 B1Admin 的 **Live Check-in** 调用（名册行上的 **Page parent**，`B1Admin/src/attendance/components/LiveAction.tsx`）。
- `POST /broadcast` —— `{ serviceId, message }`：向该礼拜有效签到的每个家庭的成年人发送短信。由 Live Check-in 的 **Emergency broadcast** 对话框调用，该对话框要求输入 `SEND` 以确认。两个 B1Admin 按钮在客户端都需要 `attendance.edit`；接口本身仍接受 `attendance.checkin` 用户 JWT，但会拒绝站点密钥。B1Checkin 已不再提供呼叫家长或紧急广播功能。

两者都会通过会员网关解析家庭成年人，然后将投递交给 **`MessagingModuleGateway.sendBulkText`**（`Api/src/shared/modules/MessagingModuleGateway.ts`）——这是通往教会已配置短信服务商（`@churchapps/texting`：TextInChurch、Clearstream 或 MutualMinistry；系统中没有内置的短信发送器）的跨模块入口。网关会记录一行 `sentText` 以及每位收件人的 `deliveryLog` 条目，并将单批次限制为 500 名收件人；如果未配置任何服务商，则返回 `no_provider`，自助机会将其显示为"No SMS provider configured"（未配置短信服务商）。控制器的 `dispatch()` 会对电话号码去重，并跳过没有手机号码或已设置 `optedOut` 的人员，返回 `{ sent, failed, skippedOptedOut, skippedNoPhone }`，以便自助机显示被跳过的内容。

## 自助机（B1Checkin）

各屏幕是 `B1Checkin/app/` 下的 expo-router 文件；跨屏幕的状态保存在静态的 `CachedData` 类（`src/helpers/CachedData.ts`）中，而非 React 状态。除原生平板版本外，签到亭还可导出为静态网页签到亭，用于自托管 API（`B1Checkin/SELFHOST.md`、`scripts/selfhost.sh` + `scripts/serve-selfhost.mjs`，端点从 `EXPO_PUBLIC_API_ROOT` 等变量中写入）。网页版本无法驱动标签打印机，会以二维码而非嵌入页面显示访客登记，并且只将已注册站点的密钥保存在内存中。

存储版本还可在运行时指向自托管的 API。`app/server.tsx`（由登录界面上的 `ServerLink` 或从管理员设置打开）会将输入的地址传给 `ServerHelper.find()`，该函数要求使用 HTTPS（仅 localhost 允许纯 HTTP），并依次探测 `GET {base}/health` 和 `{base}/api/health`，直到某一项列出 `membership` 和 `attendance` 模块为止。该地址会保存到 AsyncStorage `@ServerAddress`，`EnvironmentHelper.connect()` 会据此重建 API 配置，文件则从 `{api}/content` 读取。更换服务器前会先调用 `SessionHelper.signOut()`，因此登录信息永远不会发送到其他服务器。设置地址后，`GuestRegisterHelper.isAvailable` 为 false（不显示访客二维码，因为 B1App 地址未知），并且 Firebase 分析功能关闭。

```
index（启动/自动登录）→ selectChurch → services ──▶ lookup ──▶ household ──▶ checkinComplete
                                          │             │  ▲         │ │            │
             加载 serviceTimes、groups、  │             │  └─────────┘ └▶ addGuest  └▶ 打印标签，
             groupServiceTimes,           │             └▶ checkout (manned/checkout) auto-return
             labelTemplates               │                                            至 lookup
```

1. **查找**（`app/lookup.tsx`）—— 按电话（`GET /membership/people/search/phone?number=`，后四位或完整号码）或按姓名（`GET /membership/people/search?term=`）搜索。同一搜索还会实时运行：在满足搜索按钮的最低要求（4 位数字 / 2 个字母）后，于最后一次按键 400 毫秒后触发，并通过序号计数器丢弃过期的响应。选中某个匹配项后，会加载家庭（`GET /membership/people/household/{householdId}`），剔除 `membershipStatus` 为 `Deceased`（已故）的成员（未活跃的成员会保留），计算 `checkedInById`（参见[谁完成了签到](#who-checked-in)），并加载已有的到访记录（`GET /attendance/visits/checkin`），以上周的选择预填 `pendingVisits`。B1App 自助签到在 `CheckinPage.tsx` 中应用相同的 `Deceased` 过滤。
2. **家庭核对**（`app/household.tsx`、`src/components/MemberList.tsx`）—— 首先，`src/components/CheckinAnnouncement.tsx` 会在不可关闭的面板中显示教会的签到公告，面板带有 OK 按钮（仅当文字非空白时）。该文字是私密的 `checkinAnnouncement` 设置（最多 500 个字符，在 B1Admin 的 Mobile > B1 CheckIn 页面中由 `src/mobile/CheckinAnnouncementEdit.tsx` 编辑，并通过 `POST /membership/settings` 保存），自助机在选择礼拜时（`app/services.tsx`）从 `GET /attendance/checkin/settings` 读取，并缓存于 `CachedData.checkinAnnouncement`。`AnnouncementHelper` 会记住已确认的家庭数组；由于查询每次都会为一个家庭加载新的数组，因此从添加访客或更换房间返回时不会重新显示，但下一个家庭会显示。它以普通的 `<Text>` 渲染，且不记录任何内容。其下方，每个成员行会显示已签到标记、过敏/`nametagNotes` 标记，以及其当前的房间标签。展开某个成员即可列出每个礼拜时间，并提供房间按钮以及 Member / Guest / Volunteer 签到类型标签（`MemberServiceTimes.tsx`）。签到类型标签的默认值来自 `VisitHelper.getDefaultCheckinType()`：刚添加的访客为 `guest`；若该人员在此礼拜的上一次到访（来自 `GET /visits/checkin`）是志愿者到访，则为 `volunteer`；否则为 `member`。访客身份绝不会被沿用。`checkinComplete.tsx` 在盖章时使用相同的默认值。在每个礼拜时间名称下方，`ServiceTimeHelper.getGroupSummary()` 会显示该时间提供的小组（`serviceTime.groups` 的名称，去除空白、不区分大小写去重，并以逗号连接）；如果该礼拜时间没有任何小组，则不显示任何内容。
3. **小组分配**（`app/selectGroup.tsx`）—— 根据 `serviceTime.groups` 构建的分类树。每个房间会根据 `GET /attendance/visits/availability?serviceId=` 显示 **Open**（开放）/**Full**（已满）或 **Closed**（已关闭）标签，每 30 秒轮询一次，并覆盖缓存的 `checkinClosed`；符合年龄/年级的房间会被高亮显示，不符合的房间会被淡化，并需要工作人员确认（参见[年龄/年级资格](#agegrade-eligibility-kiosk-side)）；选择房间会在该人员的待定到访记录中写入一条 `{ session: { serviceTimeId, groupId } }` 形式的 visitSession（`src/helpers/VisitSessionHelper.ts`）。选择 "None"（无）则会清除。
4. **完成**（`app/checkinComplete.tsx`）—— 以 `pendingVisits`（每条都盖有其 `checkinType` 和 `checkedInById`）调用 `POST /attendance/visits/checkin`，如果配置了打印机则打印标签，然后自动返回 lookup。若返回 `409` 的容量或 `notOpen` 响应，会显示相关房间及原因（已满/已关闭，或签到未开放）；比例警告则会提供工作人员确认选项，确认后携带 `acknowledgeWarnings=true` 重新提交。

**离场**屏幕（`app/checkout.tsx`）通过一个自动聚焦的输入框接受 4 位安全码——因此 USB/蓝牙键盘模拟的条码扫描枪无需摄像头即可使用——或使用同一字符集的屏幕键盘，输入满 4 位后自动提交。**扫描**按钮会打开一个面板，其中包含共享的 `src/components/CodeScanner.tsx` 摄像头（朝向 `CachedData.camera`，支持 QR、Code 128 和 Code 39），因此没有键盘扫描枪的站点也能读取接送标签；扫描到的安全码会进入与手动输入相同的 `handleCode()` 处理路径。**按姓名搜索**按钮会将键盘替换为 `src/components/HouseholdSearch.tsx`（默认按姓氏，可通过 **Use phone number**（使用电话号码）切换为电话）；选中某人后会加载家庭，并以该家庭所有成员的 ID 调用 `GET /attendance/visits/active?peopleIds=`，进入同样的接送视图。无论哪种方式，都会以复选框形式显示正在被接走的儿童（默认全选；`selectedPersonIds` 会过滤提交的 `visitIds`，未选中任何人时接送按钮会被禁用），并将家庭的**可信接送人**以可点击卡片的形式展示，同时还有家庭成年人的照片网格（以及一个 "Other" 自由文本选项，该选项会与未授权姓名进行模糊检查——参见[可信接送与未授权接送](#trusted-and-not-authorized-pickup)），然后以选择人员的姓名/ID 调用 `POST /attendance/visits/checkout`。点击某位接送人会打开 **Confirm pickup**（确认接送）面板（`src/hooks/usePickupReview.ts`），列出所选儿童和接送人；只有点击 **Confirm checkout**（确认签出）才会提交，提交受锁定引用保护，成功后导航重置到 `CachedData.home`。该屏幕还可为**所选**儿童重新打印安全标签——`src/hooks/useReprint.ts` 会使用 `LabelHelper.getAllLabelsFor(...)` 重建其标签，并交给与签到相同的 `PrintUI` 流程。自助签到站点在 `/checkout` 上不显示任何内容。呼叫家长功能已移至 B1Admin（参见[呼叫家长与紧急广播](#page-a-parent-and-emergency-broadcast)）。

站点性质为 `CachedData.stationMode`——`"self"`（**Self Check-in**，自助签到）、`"manned"`（**Assisted Check-in**，协助签到）或 `"checkout"`（**Checkout**，签出）——通过 `app/adminSettings.tsx` 中的单选行选择，并保存到 AsyncStorage 的 `@StationMode` 中（在已注册站点上则从 `GET /membership/apiKeys/station` 获取；参见[受管签到站点](#managed-check-in-stations)）。在签出模式下，`CachedData.home` 为 `/checkout`，否则为 `/lookup`；`app/services.tsx`、签出后、**Back to Kiosk** 以及隐私计时器都会将导航重置到该页面。签出模式会跳过服务界面上"所有礼拜时间均已关闭"的拦截，并且从不自动打开扫描器。协助模式在查询界面上增加签出入口，在家庭界面上增加逐个成员的资料编辑（`POST /membership/people`，在已注册站点上隐藏），以及离线**到达名单**（见下文）。`src/hooks/usePrivacyTimer.ts` 由共享的 `Screen` 组件挂载，会将不属于当前模式的路由退回到 `home`；在家庭相关屏幕（`/lookup`、`/household`、`/checkout`、`/selectGroup`、`/addGuest`、`/guestRegister`、`/scan`、`/checkinComplete`）上，若 120 秒内无触摸，则清除 `CachedData.clearFamily()` 并重置到 `home`，并在最后 15 秒显示 "Still here?" 倒计时。`clearFamily()` 还会递增 `CachedData.familyVersion`，查询和签出在每次 await 之后都会对其进行比较，因此迟到的响应无法重新填充已清除的家庭信息。第二个按平板保存的标志 `@StartOnScanner`（`CachedData.startOnScanner`）会使查询界面挂载时导航至 `/scan`，之后 `scan.tsx` 在每次打印后会停留在摄像头画面，而不是返回查询界面；`@Camera`（`CachedData.camera`，默认为 `front`）设置每个 `CodeScanner` 的初始朝向。内置的签到亭加固措施：只要未存储 PIN 码，服务界面之前就必须先设置 PIN（`app/setPin.tsx`、`src/components/PinEntryModal.tsx`）（教会选择和启动都会路由到 `/setPin`），并用于保护管理员和打印机界面；选择教会后，管理员界面仅能通过快速连续点击标题栏标志 7 次打开；空闲的吸引屏幕（`src/hooks/useInactivityTimer.ts`）会在家庭之间接管查询界面。`app/diagnostics.tsx`（**Station diagnostics**）会探测 `GET /membership/settings/public/:churchId` 和 `GET /attendance/services`，预览摄像头，并打印测试标签。

**服务器确认与打印恢复。** `app/checkinComplete.tsx` 会显示 "Confirming check-in…"（正在确认签到…），直到 `POST /attendance/visits/checkin` 返回非空的 `securityCode`；只有这时才会显示成功并开始打印。非门禁失败会显示 "Check-in unconfirmed"（签到未确认）并返回查询界面，且不打印；防重入引用可阻止重复提交。若标签批次打印失败（`PrintUI` 报告错误或 15 秒渲染超时），则会打开 `PrintRecovery`（"Labels need attention"，标签需要处理），提供 **Retry printing**（重新打印，重新发送整个批次）或 **Continue without printing**（不打印并继续）；网页版本因无法打印，会直接进入该面板。页眉显示状态指示（`src/components/Header.tsx`）：上次打印结果，或在主屏幕上每 60 秒执行一次 `PrinterHelper.scan()`，检查已保存的 IP 是否仍可被发现。手动输入的打印机（`manual`）会跳过该扫描，因为它们可能永远不会响应扫描。

**离线到达。** 在协助模式下，查询界面会显示 `src/components/WaitingList.tsx`（**Arrival list**，到达名单），它每 30 秒探测一次 `GET /membership/settings/public/:churchId`，以显示离线/已连接状态。工作人员保存到达家庭电话号码的后四位；`src/helpers/Arrivals.ts` 最多保留 50 条记录，保留两小时，并按 `[api url, staff/station id, church, service]` 划分范围（`SessionHelper.arrivalScope`，仅当站点处于协助模式且 JWT 未过期时才非空），通过 Promise 链以及网页端的 `navigator.locks` 进行串行化；`ArrivalStore` 将其保存在 SecureStore（原生端），或在浏览器中（`ArrivalStore.web.ts`）以 AES 加密存入 IndexedDB，密钥不可导出。**Look up** 会重新运行一次普通的电话搜索；任何内容都不会重新回放到服务器。`app/services.tsx` 会为每场服务显示 "Resume waiting list (n)"（继续等候名单，附数量，通过 `arrivalCounts`）；`SessionHelper.clear()` 在该账户退出登录时调用 `forgetArrivals`。

## 自助签到（B1App）

成员在 b1.church 门户的 `/mobile/checkin` 屏幕上签到（由 `B1App/src/app/[sdSlug]/mobile/components/ScreenRouter.tsx` 路由至 `screens/CheckinPage.tsx`）。该功能需要已登录的用户，并针对完全相同的端点执行与自助机相同的四个步骤——礼拜 → 家庭 → 小组 → 完成——状态保存在 `B1App/src/helpers/CheckinHelper.ts` 中。与自助机的区别在于：家庭来自已登录用户自己的 `householdId`（没有搜索步骤），并且不支持标签打印——取而代之，完成屏幕会将该批次的安全码以二维码（`qrcode.react`）形式显示，并附有"请在签到站出示此码"的提示。如果页面加载时家庭已经签到，则会显示"Show check-in code"（显示签到码）按钮，从 `GET /attendance/visits/checkin` 返回的第一条带有 `securityCode` 的已有到访记录重新显示二维码。签到在提交时即被立即记录（没有待定状态）；二维码仅用于在自助机上打印标签。

**手机到自助机的标签打印**（`B1Checkin/app/scan.tsx`，从 lookup 屏幕上的二维码"Scan code"（扫描码）按钮进入）：自助机显示 `CodeScanner`（一个 `expo-camera` 的 `CameraView`，默认使用前置摄像头，可翻转），扫描二维码。`ScanCodeHelper.parse()` 只接受纯 4 位、属于安全码字符集的码，`ScanCodeHelper.isRepeat()` 会在 4 秒内忽略同一个码，因此 B1App 的二维码和打印标签上的二维码区域都可以使用。随后，该屏幕会执行与离场重新打印相同的路径——`GET /attendance/visits/code/{code}` → `GET /membership/people/ids` → `LabelHelper.getAllLabelsFor(visits, people, code)` → `PrintUI`——然后返回 lookup。扫描时不会写入任何出勤记录；仅打印标签。没有有效到访记录的安全码、没有打印机的站点，以及没有标签的小组，都会显示一条提示并返回 lookup。

类型以及 `ApiHelper`/`ArrayHelper` 来自 `@churchapps/helpers` 和 `@churchapps/apphelper`；没有任何 React 组件与 B1Admin 共享。

## 管理端出勤（B1Admin）

- **Live Check-in**（实时签到）— `AttendancePage.tsx` 的 `live` 视图（`src/attendance/components/LiveCheckin.tsx`，数据来自 `src/attendance/live.ts`）每 15 秒轮询一次 `GET /attendance/visits/station?serviceId=`，并通过 `GET /membership/people/ids` 每批 100 个解析姓名。标签页包括：**Rooms**（房间，每个房间的 `total`/`capacity`、志愿者，以及根据 `minVolunteers`/`volunteerRatio` 计算的 `staffNeeded()` 缺口）、**Recent families**（最近家庭，按 `householdId` 分组的有效到访）、**Pickup history**（接送历史，已签出的到访，任意 `date`）、**Evacuation roster**（疏散名册，有效人员，可冻结且仅供打印的 CSS），以及 **Stations**（站点，`StationManager.tsx`，仅 `settings.edit` 可见）。`LiveAction.tsx` 中的行操作会调用 `POST /attendance/checkin/page`、`/attendance/visits/move` 和 `/attendance/visits/correct`；页眉按钮则调用 `/attendance/checkin/broadcast`。该视图需要 `people.view` 以及 `attendance.view` 或 `attendance.edit`；操作需要 `attendance.edit`。
- **设置** —— `/attendance`（`B1Admin/src/attendance/AttendancePage.tsx`）渲染结构树，并创建礼拜（`ServiceEdit.tsx`）和礼拜时间（`ServiceTimeEdit.tsx`）。校区数据通过 `useCampuses()` 钩子从会员模块获取。
- **手动出勤**位于小组一侧，而非出勤板块：`B1Admin/src/groups/components/GroupSessionsTab.tsx` 创建场次（`POST /attendance/sessions`；添加时，`SessionEdit.tsx` 可以为与所选礼拜时间共享的每个其他小组各创建一个场次，并跳过在该日期已有场次的小组），并通过 `POST /attendance/visitsessions/log` 标记人员出席，该接口会为该人员和场次查找或创建到访记录。小组负责人无需 `attendance.edit` 权限即可为自己的小组录入出勤——控制器会检查 `au.leaderGroupIds`。
- **报表**——出勤趋势和小组出勤是服务器端定义的报表（`B1Admin/src/components/reporting/ReportWithFilter.tsx` 对接 ReportingApi；定义位于 `Api/reports/*.json`）。两者都接受 `startDate`/`endDate`（结束日期包含在内）；趋势报表默认为一年前至今，并增加一个每周的 `sessionDates` 列；屏幕上的小组出勤树包含每条到访记录的 `checkinTime` 以及人员的 `membershipStatus`。小组出勤的 CSV 来自配套的 `groupAttendanceDownload` 报表，由 `GroupAttendanceDownloadHelper` 透视为每位小组成员或已签到参与者一行（`groupMembers` 与到访记录中 `personId` 的并集，每个小组每人一次），每个带日期的场次一列（标记出席/缺席），并为重复的场次名称编号（` #2`），以免一列覆盖另一列；个人历史记录则通过 `GET /attendance/attendancerecords?personId=` 获取（`B1Admin/src/people/components/PersonAttendance.tsx`）。

## 标签打印

### 模板与设计器

教会可以在 B1Admin 的 `/mobile/checkin/labels`（`B1Admin/src/attendance/LabelsPage.tsx` + `components/LabelEditor.tsx`，从签到设置页面进入）中设计自己的标签。模板即 `labelTemplates` 中的一行，其 `content` 是一个 JSON 数组，由区块组成——`text`、`field`、`barcode`、`qrcode` 或 `box`——每个区块都以百分比坐标定位，并可设置字体、对齐方式、编码方式（`code39`/`code128`/`qr`），以及可选的显示条件（例如仅当 `person.nametagNotes` 非空时才渲染过敏信息框）。标签有两种 `labelType`：`nametag`（每位已签到人员一张；字段包括 `person.displayName`、`sessions`、`securityCode`，以及 `person.isBirthdayWeek`——当生日的月/日在今天前后 3 天之内时为 `"true"`，并可跨越年末，由 `LabelHelper.isBirthdayWithin()` 计算；此外还有 `person.age`（整岁数，或 24 个月以下显示为 `"{n} mo"`，通过 `LabelHelper.formatAge` 计算）、`person.grade`、`person.birthDate`（以 YYYY-MM-DD 解析为本地日期，并按平板的语言环境打印）、`checkinType`，以及 `checkedInBy.name` / `checkedInBy.phone`（来自已加载家庭中 `checkedInById` 对应的成年人；电话依次为手机、家庭电话、工作电话））和 `pickup`（每个家庭一张；字段包括 `children`、`childrenAllergies`）。服务器会确保每个教会的每种类型只有一个默认模板（`LabelTemplateController.save`）。设计器附带了与自助机内置标签相对应的入门模板，并可使用示例数据进行预览。字段在 `LabelEditor.tsx` 的 `FIELD_DEFS` 中统一声明（包括键、标签键、示例值和标签类型）；新增字段需要在其中添加一行，在 `en.json` 中添加对应的 `attendance.labels.*` 标签，并在自助机的 `LabelHelper.getNametagContext()` 中提供其值。`checkinType` 比较特殊：上下文中保存的是稳定的英文值（`Member` / `Guest` / `Volunteer`），因此条件和条码无论自助机使用哪种语言都能匹配；而 `LabelRenderer.render()` 则另外接收一个 `printed` 上下文，其中包含字段区块的翻译文本；设计器会为该字段的 Equals / Does not equal 条件提供这三个值的下拉选项。内置的 HTML 备用标签只会填充 `[Name]`、`[Sessions]`、`[Allergies]` 和 `[PickupCode]`。

### 自助机上的渲染与打印

在完成签到时，`B1Checkin/src/helpers/LabelHelper.ts` 会根据每条待定到访记录上的小组标志决定要打印的内容：`printNametag` 小组打印名牌，若任何到访记录命中了 `parentPickup` 小组，则额外打印一张家庭接送标签。`checkinType` 为 `volunteer` 的到访记录会被 `LabelHelper.selectChildVisits()` 跳过，因此在家长接送房间工作的托儿工作人员永远不会触发接送标签。签到响应中的安全码会被印在儿童名牌和接送标签上；成人名牌则不印安全码。如果教会配置了模板，`LabelRenderer`（`src/helpers/LabelRenderer.ts`）会将区块和字段上下文转换为独立的 HTML 文档；否则，将使用 `B1Checkin/assets/labels/` 中的内置 HTML 标签，并进行占位符替换。

条码由纯 TypeScript 编码器以内联 SVG 形式生成，位于 `B1Checkin/src/helpers/barcode.ts`——包括 Code 39 的图案表和 Code 128（B 代码集，带 mod-103 校验位）的宽度表，以及通过 `qrcode` 包生成的 QR 码。**这些编码器在 B1Admin 中被有意复制一份**（`LabelEditor.tsx` 内联了相同的表，并在代码注释中说明），以确保设计器的预览与自助机的输出像素级一致；修改其中一处，必须同步修改另一处。

打印流程（`src/components/PrintUI.tsx`）在 `WebView` 中渲染每个 HTML 标签，通过 `react-native-view-shot` 将其截图为 JPG，然后将图片 URI 交给原生的 **printer-helper** Expo 模块（`B1Checkin/modules/printer-helper/`）。该模块提供 `scan()`、`checkInit()`、`printUris()` 以及状态事件，并在两个平台上为每个品牌提供一个 provider：

| 品牌 | Android | iOS | 说明 |
|-------|---------|-----|-------|
| Brother | `BrotherProvider.kt`（Brother 打印 SDK） | `BrotherProvider.swift`（`BRLMPrinterKit.xcframework`） | QL 系列网络打印机（QL-800/810W/820NWB/1100/1110NWB 等），模切 29×90 标签，为推荐的默认选项 |
| Zebra | `ZebraProvider.kt`（Link-OS SDK） | `ZebraProvider.swift` + `ZebraBridge` | 网络发现 + 通过 TCP 进行 ZPL 图像打印 |
| 其他 | `OtherProvider.kt` + `LabelEncoder.kt` | `OtherProvider.swift` + `LabelEncoder.swift` | 任何支持原始端口 9100 上 ZPL 或 TSPL（203/300 dpi）或 ESC/POS（80 mm）的打印机。无发现功能；语言和分辨率从型号名称读取，例如 `ZPL 203 dpi` |

打印机选择位于 `app/printers.tsx`（网络扫描返回 `brand~model~ip` 格式的条目；**Enter IP address** 面板可从 `src/helpers/PrinterList.ts` 中固定的 `MANUAL_MODELS` 列表手动添加打印机，并带有 IPv4 验证；已保存的手动打印机会在每次扫描后重新加入列表；所选项持久化到 AsyncStorage），`src/helpers/PrinterLog.ts` 保存一份设备端诊断日志，并在打印机设置中展示；签到亭页眉另有独立的打印机状态标签（见上文）。

## 访客登记

有两种途径可以在签到过程中创建人员：

- **在签到亭上** —— 家庭界面中的“Add guest”（添加访客）会打开 `B1Checkin/app/addGuest.tsx`，它首先在当前家庭中查找全名相同的非会员；若找不到，则通过 `POST /membership/people` 创建一个人员（在已注册站点上则使用 `POST /membership/people/stationGuest`，它只能在现有家庭中创建人员），并关联到当前家庭（若填写了可选的电子邮件字段，则一并保存 `contactInfo.email`；匹配到的记录不会被更新）。之后，该访客会像普通成员一样进行小组分配。
- **通过二维码自助登记** —— 当教会设置 `enableQRGuestRegistration` 开启时（在 B1Admin 的签到设置中配置，并通过 `GET /membership/settings/public/{churchId}` 读取），自助机的 lookup 屏幕会显示一个二维码，链接到 `https://{subdomain}.b1.church/guest-register?serviceId=`。该 B1App 页面（`src/app/[sdSlug]/(public)/guest-register/page.tsx`）允许前来的家庭通过匿名的 `POST /membership/people/guest-register` 端点，在自己的手机上完成登记，从而保持自助机队伍的顺畅。二维码面板上还有一个 **Register here**（在此登记）按钮，它会在自助机上以无痕模式、禁用缓存的 `WebView` 打开同一页面（`app/guestRegister.tsx`）；`src/helpers/GuestRegisterHelper.ts` 为二维码和 WebView 构建 URL，并阻止导航至 `https://{subdomain}.b1.church/guest-register` 之外的地址。点击 **Done**（完成）、返回，或 120 秒无操作（表单输入会从 WebView 中转发为活动信号）后，屏幕会返回 lookup，并卸载 WebView，以确保一个家庭的输入内容不会泄露给下一个家庭。

二维码登记由 B1Admin 的 **QR Guest Registration**（二维码访客登记）卡片（`src/mobile/CheckInPage.tsx`）保存的教会设置驱动：

| 设置 | 可见性 | 用途 |
|---|---|---|
| `enableQRGuestRegistration` | 公开 | 二维码自助机和匿名端点的启用开关 |
| `guestRegistrationFields` | 公开 | JSON 映射，包含 `title`、`email`、`phone`、`householdRole`、`address`、`birthDate`、`gender`、`maritalStatus`、`grade`、`comments`、`photo` → `"off"` / `"optional"` / `"required"`。默认：电子邮件、电话和家庭角色为可选，其余关闭。名和姓始终为必填 |
| `guestRegistrationImage` | 公开 | 页眉照片 URL；B1App 会以 16:9 比例在表单和确认屏幕上代替图标显示 |
| `guestRegistrationGroupId` | 私密 | 每次登记都会加入的小组（访客永远看不到或选择该小组） |
| `guestRegistrationRecordAttendance` | 私密 | 设为 `"true"` 时，同时为该小组记录出勤 |

B1App 的 `src/components/checkin/GuestRegister.tsx` 通过匿名的 `GET /membership/people/guest-register/options?churchId=` 获取检查清单，并仅渲染已包含的字段（主要联系人的婚姻状况和地址；每位成员的电子邮件、电话、出生日期、性别、年级和照片，其中电子邮件、电话和照片仅在主要联系人上可设为必填；以及一个备注框），并且只提交这些字段。照片会在浏览器中通过 apphelper 的 `ImageEditor` 裁剪为 4:3，并以 PNG 数据 URL 形式发送；`sanitize()` 会通过 `PhotoDataUrl.isAcceptable` 检查照片，之后它们将成为新人员的个人照片。服务器在 `PersonHelper.registerGuestHousehold()` 运行之前，通过 `GuestRegistrationHelper.sanitize()` 再次应用检查清单——关闭的字段会被丢弃，缺少必填项或取值不在列表中的情况返回 400。之后，它会对每位带有电子邮件或电话的成员调用 `PersonRepo.findGuestMatch()`：恰好一名未删除的人员具有相同的名字，并且电子邮件或电话数字相同，则复用该人员（零个或多个匹配则创建新人员，因此系统从不猜测）。没有任何联系方式的成员会在已匹配的家庭内按名字匹配。被复用的人员永远不会被编辑，因此匿名表单无法覆盖已存储的信息；响应会回显提交的姓名。未匹配的成员会加入已匹配的家庭或新建的家庭，会籍状态为 `membershipStatus: "Visitor"`，并为每位新人员触发 `person.created`。之后，失败会被记录日志，而不会返回给客户端：成员会被加入已配置的小组（`group.member.added`）；如果开启了出勤记录，`AttendanceModuleGateway.recordAttendance()` 会为该小组每个已排期且当前签到窗口（`CheckinGateHelper.isServiceTimeOpen`）已开放的礼拜时间，将每位成员标记为出席，并在需要时按教会当地日期创建当天的场次——未排期的礼拜时间以及窗口之外的登记不会记录任何内容；备注则会作为隐藏的人员备注讨论串附加到户主上（留言作者为"Guest sign-up"），并通过 `person.conversationId` 关联。

## 相关页面

- [出勤端点](../api/endpoints/attendance.md) —— 校区、礼拜、场次、到访记录和到访场次的完整 REST 接口
- [会员端点](../api/endpoints/membership.md) —— 人员、家庭和小组
- [Webhooks](../api/webhooks.md) —— `session.created`、`attendance.recorded` 和 `attendance.checkout` 事件
- [模块结构](../api/module-structure.md) —— 出勤模块在服务端的组织方式
