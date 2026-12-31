---
title: "Membership 端点"
description: "ChurchApps 会员 API 的端点参考：人员、家庭、小组、名单、自定义字段、角色、表单和设置，并附有认证和权限规则。"
---

# Membership 端点

<div class="article-intro">

Membership 模块负责管理人员、教会、校区、小组、家庭、已保存的名单、自定义人员字段、角色、权限、表单和设置。它是规模最大的模块，为所有其他模块提供核心的身份与授权层。它还负责教会级别的管理工具：域名和网站、Webhook、审计日志、可撤销的批次、GDPR 导出与删除，以及服务器健康检查。

</div>

**基础路径：** `/membership`

## 人员 {#people}

基础路径：`/membership/people`

凡表格中标注 **Member** 的行，对于没有 People.View 权限的调用者，将根据教会的 `directoryVisibility` 设置决定是否放行：`Members`（默认）允许会籍状态为 Member 或 Staff 的人员访问，`Regular Attendees` 增加 Regular Attendee，`Everyone` 再增加 Visitor，`Staff` 则不允许任何人访问。

以 **Member** 身份获准进入、但也缺少 People.Edit 权限的调用者，只能从列出或搜索人员的路由中获取目录字段：`id`、`name`、`contactInfo`、`photo`、`photoUpdated`、`membershipStatus`、`householdId`、`householdRole` 和 `allowDirectMessages`。`contactInfo` 会省略该人员隐藏的任何内容，并且按电子邮件或电话搜索时，不会匹配调用者无法看到的值。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or Member | 列出教会的所有人员。没有 People.View 或 People.Edit 权限的调用者只能获取目录字段。每位有住户的人员还会附带 `householdOrder`，即其在住户中的位置（从 0 开始计数）：户主、配偶、子女，然后是其他人；每组均按从年长到年幼排序，再按姓名排序。该值根据所返回的人员计算，从不保存，因此客户端无需出生日期即可为家庭排序 |
| GET | `/list?pageSize=` | JWT | People.View or Member | 按字母顺序排列的人员（先按姓氏，再按名字）。`pageSize` 用于限制返回数量；省略或发送 `0` 则返回所有人员。没有 People.View 的调用者需要具备目录访问权限，并获得目录视图：已退订的人员以及不在教会 `directoryVisibility` 层级内的人员会被排除，调用者无权查看的联系字段会被移除 |
| GET | `/:id` | JWT | People.View or own record | 根据 ID 获取人员（包含表单提交内容） |
| GET | `/:id/household` | JWT | People.View or Member | 按目录所列出的该人员所在家庭：`[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`。若该人员没有家庭或未列在目录中，则返回 `[]` |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | 根据逗号分隔的 ID 获取多个人员。仅具有 People.ViewNames 而不具有 People.View 的调用者获得基础模型，已退订的人员会被排除（调用者本人除外） |
| GET | `/basic?ids=` | JWT | — | 获取多个人员的基础信息（仅姓名） |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`，针对调用者已拥有的逗号分隔 ID，按姓氏再按名字排序，使没有 People.View 的角色（奉献、出勤）也能为人员添加标签。不支持搜索，也不做目录过滤 |
| POST | `/names` | JWT | Any church permission | 与 `GET /names` 相同。请求体：`{ peopleIds }`（或 `{ ids }`） |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | 最近添加的人员。仅具有 People.ViewNames 而不具有 People.View 的调用者（即使是拥有目录访问权限的成员）获得基础模型（`id`、`name.display`、`photo`、`membershipStatus`），已退订的人员会被排除 |
| GET | `/guest-register/options?churchId=` | Public | — | 二维码访客登记检查清单：返回 `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }`，每项的值为 `"off"`、`"optional"` 或 `"required"`（从公开的 `guestRegistrationFields` 设置中解析；缺失或格式错误的值会回退为：电子邮件和电话为可选，其余为关闭）。除非请求携带匹配的网站或教会令牌，否则需要开启 `enableQRGuestRegistration`；有速率限制（429） |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | 按姓名或电子邮件搜索人员（最多 100 人，按姓氏再按名字排序）。仅具有 People.ViewNames 而不具有 People.View 的调用者（即使是拥有目录访问权限的成员）会获得返回基础模型的姓名搜索结果；使用 `email` 搜索则返回 `[]` |
| GET | `/search/phone?number=` | JWT | People.View or Member | 按电话号码搜索 |
| GET | `/search/group?groupId=` | JWT | People.View or Member | 获取特定小组中的人员。除非调用者具有 GroupMembers.View 或属于该小组，否则返回 `401` |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | 获取某家庭中的所有人员。仅具有 Attendance.Checkin 而没有任何人员权限的调用者获得签到模型（姓名、照片、`membershipStatus`、`householdId`、`householdRole`、`birthDate`、`grade`、`nametagNotes`）。其他没有 People.View 或 People.Edit 的调用者只能读取自己所在家庭的数据（否则返回 401） |
| GET | `/attendance` | JWT | People.Edit | 按筛选条件加载出席者（campusId、serviceId、serviceTimeId、groupId、categoryName、startDate、endDate） |
| GET | `/demographics` | JWT | People.View | 教会人员的统计数据：`{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`。`ageGroups` 为每个年龄段包含一个 `{ group, female, male, unassigned }` 条目（从 `0-3` 到 `65+`，仅统计有出生日期的人员）。其余为 `{ name, count }` 列表（`campus` 还包含校区 `id`），空白值统计为 `Unassigned` |
| GET | `/possibleDuplicates` | JWT | People.Edit | 扫描全教会范围内可能重复的记录。最多返回 100 组 `{ person1, person2, matchedOn }`，其中 `matchedOn` 列出 `email`、`phone` 和/或 `nameBirthDate`（名字、姓氏和出生日期相同）。电子邮件和电话的匹配还需名字相同，被超过六人共用的值会被跳过 |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | 加载人员和小组的时间线数据。若无 People.View，人员将以基本模型返回，且不包括选择退出的人员。若无 GroupMembers.View，调用者不属于的保密小组将被省略 |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | 获取用于通讯录视图的人员信息（遵循可见性偏好）。将 `all` 作为 ID 发送可获取整个通讯录。具有 People.View 的调用者获得包含表单提交内容的完整记录；对于 `all`，则获得所有人员。请求本人记录的调用者也会获得完整记录。其他调用者需要目录访问权限（否则返回 401），并获得姓名、照片、`membershipStatus`，以及可见性规则允许其查看的联系字段；对于 `all`，他们获得教会 `directoryVisibility` 层级内人员的基础模型，且不包括已退订的人员 |
| GET | `/claim/:churchId` | JWT | — | 为当前用户在某教会认领一条人员记录 |
| POST | `/` | JWT | People.Edit or EditSelf | 创建或更新人员（批量） |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | 搜索人员（POST 变体）。请求体：`{ term }` 或 `{ email }`；仅姓名可见的规则与 `GET /search` 相同 |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | 多条件搜索（年龄、出生月份、会籍状态等）。`hasLogin` 条件（`"true"` 或 `"false"`）需要 People.View，否则返回 403。请求体为条件数组；空请求体表示无条件，其他非数组的请求体返回 400 |
| POST | `/loadOrCreate` | Public | — | 按电子邮件查找或创建人员。请求体：`{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | 二维码访客登记。请求体：`{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }`（1–10 位成员；email、phone、maritalStatus 仅适用于第一位成员）。教会已关闭的字段会被丢弃；缺少必填项或值无效则返回 400。该接口会先复用已有人员：当恰好有一位未被移除的人员与某成员名字相同（不区分大小写），且电子邮件或电话号码数字（住宅、工作或手机）相同时即视为匹配；没有电子邮件或电话的成员则在已匹配的家庭内按名字匹配。已匹配的人员绝不会被编辑。未匹配的成员会加入已匹配的家庭，若无匹配家庭则新建一个家庭（以第一位成员的姓氏命名），会籍状态为 `membershipStatus: "Visitor"`，并使用共享的 `address`。`comments` 会作为备注保存在第一位成员名下；若设置了 `guestRegistrationGroupId`，则所有人会加入该私密小组；当 `guestRegistrationRecordAttendance` 为 `"true"` 时，还会为该小组当前签到窗口已开放的排定礼拜时间记录出勤。返回 `{ householdId, people: [{ id, name }] }`，回显提交的姓名而非存储的姓名。与选项接口相同的选择加入、令牌和速率限制规则 |
| POST | `/household/:householdId` | JWT | People.Edit | 更新家庭成员分配 |
| POST | `/public/email` | Public | — | 向某人发送电子邮件。请求体：`{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | 将一组信息与现有人员进行比对，例如在创建记录之前。请求体：`{ email, phone, firstName, lastName, birthDate }`（均为可选）。最多返回 25 位人员，其电子邮件匹配、住宅/工作/手机号码数字相同，或名字、姓氏和出生日期相同。当请求体中没有电子邮件、没有电话、也没有完整的姓名和出生日期时返回 `[]`。没有 People.View 的调用者只能获得通讯录所列出的人员 |
| POST | `/merge` | JWT | People.Edit, plus access to what moves | 合并两条记录。请求体：`{ winnerId, loserId, person? }`，其中 `person` 包含要保留的字段值。小组成员身份、出勤、奉献、表单、备注等全部转移到 `winnerId`，并删除 `loserId`，要么全部成功，要么全部不执行。调用者还需要对小组成员、出勤和奉献具有查看权限，对表单具有访问权限，并且对被删除人员拥有记录的所有位置具有编辑权限；否则返回 `401`，原因在 `error` 中说明。ID 缺失、两者相同，或 `loserId` 是调用者自己的记录时返回 `400`；任一人员不存在时返回 `404`。返回 `{ id, removedId, sharedLogin }` |
| POST | `/stationGuest` | 站点密钥 | Attendance.Checkin | 从签到站点为现有家庭添加访客。请求体：`{ first, last, email, householdId }`。返回 `{ id }`。其他类型的凭据返回 `403`；字段缺失或家庭不存在时返回 `400` |
| POST | `/familyMember` | JWT | People.EditSelf | 将人员添加到调用者本人所在的家庭。请求体：`{ first, last, prefix, mobilePhone, email, photo, householdRole }`；仅 `first` 为必填（缺少则返回 400）。`last` 默认为调用者的姓氏，`householdRole`（`Head`、`Spouse`、`Child` 或 `Other`）默认为 `Other`。若调用者不是该家庭的户主或配偶（或已知未满 18 岁），则不能添加 `Head` 或 `Spouse`；该角色会保存为 `Other`。`photo` 为不超过 5 MB 的 PNG data URL，其他格式会被忽略。若教会设置了目录审批小组（`directoryApprovalGroupId` 设置），返回 403；若调用者没有人员记录或家庭，返回 401。会发送 `person.created` |
| POST | `/bulk-update` | JWT | People.Edit | 为多位人员设置相同的值。请求体：`{ personIds, updates }`，其中 `updates` 可包含 `membershipStatus`、`maritalStatus`、`gender`、`optedOut`、`campusId`、`grade` 和 `school`；其他键会被忽略。当 `personIds` 为空，或 `updates` 中不包含上述任何键时返回 400；当任一 ID 不属于该教会时返回 404（并附带 `missingIds`），此时不会更改任何数据。返回 `{ success, updatedIds, count, batchId }`，并为每位人员发送 `person.updated`。可通过 [批次](#batches) 撤销该 `batchId` |
| POST | `/bulk-delete` | JWT | People.Edit | 一次删除多位人员。请求体：`{ personIds }`。列表为空时返回 400；当任一 ID 不属于该教会时返回 404（并附带 `missingIds`），此时不会删除任何数据。返回 `{ success, deletedIds, count, batchId }`，并为每位人员发送 `person.destroyed`。可通过 [批次](#batches) 撤销该 `batchId` |
| DELETE | `/:id` | JWT | People.Edit | 删除人员 |

### 示例：搜索人员

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### 示例：创建人员

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## 用户 {#users}

基础路径：`/membership/users`

有关登录、注册和密码管理的端点，请参阅[身份验证与权限](./authentication.md)。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/login` | Public | — | 登录（电子邮件/密码、JWT 刷新或 authGuid） |
| POST | `/register` | Public | — | 注册新用户 |
| POST | `/forgot` | Public | — | 发送密码重置邮件 |
| POST | `/setPasswordGuid` | Public | — | 使用邮件链接中的 auth GUID 设置密码 |
| POST | `/verifyCredentials` | Public | — | 验证电子邮件/密码，并返回关联的教会 |
| POST | `/loadOrCreate` | JWT | — | 按电子邮件/userId 查找或创建用户 |
| POST | `/setDisplayName` | JWT | — | 更新用户的名字和姓氏 |
| POST | `/updateEmail` | JWT | — | 更改用户的电子邮件地址。请求体：`{ email, userId?, code? }`。当调用者更改自己的地址且服务器可以发送邮件时，不带 `code` 的请求会向新地址发送一个 6 位数的验证码，并返回未更改的用户，其中包含 `codeSent: true`；在 15 分钟内带 `code` 重复该请求即可完成更改。验证码错误或已过期时返回 400，验证码或尝试次数过多时返回 429 |
| POST | `/updatePassword` | JWT | — | 更改用户密码（至少 6 个字符） |
| POST | `/updateOptedOut` | JWT | — | 设置人员的退订状态 |
| POST | `/sendInviteEmail` | JWT | People.Edit | 向本教会的某人发送邀请邮件（`email`、`personName`、`contextName`）。对于没有账号的人，按钮显示 **Sign Up**（注册）；对于已有账号的用户，显示 **Log In**（登录）。从未登录过的用户则会收到一个 **Set Your Password**（设置密码）链接，该链接 7 天后过期。这是固定模板，因此不计入教会每日邮件上限。邀请另有其自身的限制：同一地址每天 5 次邀请，全教会每天 300 次（超出后返回 `429`） |
| GET | `/search?term=` | JWT | Server.Admin | 按姓名/电子邮件搜索所有用户 |
| DELETE | `/` | JWT | — | 删除当前用户账号 |

## 教会

基础路径：`/membership/churches`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 加载当前用户的所有教会 |
| GET | `/current` | JWT | — | 调用者本人所在的教会，返回 `{ id, name, subDomain }`，供只持有令牌的客户端使用。若教会已不存在则返回 404 |
| GET | `/:id` | JWT | — | 根据 ID 获取教会 |
| GET | `/:id/getDomainAdmin` | JWT | — | 获取某教会的域名管理员用户 |
| GET | `/:id/impersonate` | JWT | Server.Admin | 模拟某教会（仅限服务器管理员） |
| GET | `/all?term=` | JWT | Server.Admin | 搜索所有教会（管理员） |
| GET | `/search/?name=` | Public | — | 按名称搜索教会 |
| GET | `/lookup/?subDomain=&id=` | Public | — | 按子域名或 ID 查找教会 |
| POST | `/` | JWT | Settings.Edit | 更新教会详情 |
| POST | `/add` | JWT | — | 注册新教会。必填字段：name、address1、city、state、zip、country |
| POST | `/search` | Public | — | 按名称搜索教会（POST 变体） |
| POST | `/select` | JWT | — | 选择/切换到某教会。请求体：`{ churchId }` 或 `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | 归档或取消归档某教会 |
| POST | `/:id/emailApproval` | JWT | Server.Admin | 批准某教会自行发送电子邮件（邮件模板、表单跟进、工作流邮件），或撤销该批准。请求体：`{ approved }`。设置或清除教会的 `emailApprovedDate` 并返回该教会。若教会不存在则返回 404 |
| POST | `/byIds` | Public | — | 按 ID 加载多个教会 |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | 删除已弃用 7 天以上的教会 |

## 校区 {#campuses}

基础路径：`/membership/campuses`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出教会的校区，按名称排序 |
| GET | `/:id` | JWT | — | 根据 ID 获取校区 |
| GET | `/public/:churchId` | Public | — | 教会的校区，仅返回 `{ id, name }`，供小组浏览器等公开校区筛选使用 |
| POST | `/` | JWT | Settings.Edit | 创建或更新校区（批量）。字段：`name`、`address1`、`address2`、`city`、`state`、`zip`、`timezone`、`website` |
| DELETE | `/:id` | JWT | Settings.Edit | 删除校区。该记录会被标记为已移除，并不再出现在上述任何读取接口中 |

## 小组

基础路径：`/membership/groups`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出所有小组 |
| GET | `/:id` | JWT | — | 根据 ID 获取小组 |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | 按礼拜筛选条件搜索小组 |
| GET | `/my` | JWT | — | 获取当前用户所在的小组 |
| GET | `/my/:tag` | JWT | — | 获取当前用户按标签筛选的小组 |
| GET | `/tag/:tag` | JWT | — | 获取带有特定标签的所有小组 |
| GET | `/public/:churchId/:id` | Public | — | 按教会和 ID 获取公开小组 |
| GET | `/public/:churchId/tag/:tag` | Public | — | 按标签获取公开小组 |
| GET | `/public/:churchId/label?label=` | Public | — | 按标签名（label）获取公开小组 |
| GET | `/public/:churchId/slug/:slug` | Public | — | 按 slug 获取公开小组 |
| GET | `/public/:churchId/list` | Public | — | 列出教会标记为 `standard` 的小组，不包括已归档和保密的小组。按类别再按名称排序，每个小组都包含其 `memberCount` |
| GET | `/health/summary` | JWT | GroupMembers.View | 每个 `standard` 小组一行：`{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`。`joins90` 和 `leaves90` 统计最近 90 天的数据，`churnRate90` 为离开人数占该时段开始时小组规模的百分比 |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | 单个小组的健康度详情：`{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`。`monthly` 包含最近 12 个自然月中每月的 `{ month, joins, leaves }`，`demographics` 包含成员的性别和年龄段分布 |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | 该小组通过[关联小组](#associated-groups)与内容类型为 `planType` 的记录所关联的服事计划，按服事日期从新到旧排列。链接的 `settings` 为 `past` 或 `future` 时，会将其计划限制在今天的相应一侧。对于既不是成员又没有上述任一权限的调用者返回 403；若未关联任何计划类型，则返回 `[]` |
| POST | `/` | JWT | Groups.Edit | 创建或更新小组（自动生成 slug）。请求体为数组；若不是数组，或某小组既无 `name` 也无 `slug`，则返回 `400` |
| DELETE | `/:id` | JWT | Groups.Edit | 删除小组（对于事工小组，同时删除子团队） |

## 小组成员

基础路径：`/membership/groupmembers`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | GroupMembers.View | 根据 ID 获取小组成员 |
| GET | `/` | JWT | GroupMembers.View* | 列出小组成员。可按 `?groupId=`、`?groupIds=` 或 `?personId=` 筛选。*若用户属于该小组或正在查询本人的 personId，同样允许访问；当用户具有 Attendance.View 或 Attendance.Edit 权限时，对任何非保密小组的 `?groupId=` 查询同样允许（对其而言会包含 13 岁以下的成员） |
| GET | `/my` | JWT | — | 获取当前用户的小组成员资格 |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | 获取某小组的基础成员名单（`id`、`groupId`、`personId`、`displayName`）。对于保密小组，调用者必须属于该小组或具有 GroupMembers.View（否则返回 401）。已知未满 13 岁的成员会被排除，除非调用者具有 GroupMembers.View、Attendance.View 或 Attendance.Edit 权限，或是该小组的负责人 |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | 获取小组负责人（公开） |
| GET | `/public/:churchId/:groupId` | Public | — | 获取小组的公开名册（最少字段：`personId`、`displayName`、`leader`、照片）。仅当小组通过 `publicRoster` 选择加入且未归档、不属于保密小组时可用；为网站构建器的 `staffGrid` 元素提供数据 |
| POST | `/` | JWT | GroupMembers.Edit | 添加或更新小组成员 |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | 将多位人员添加到同一小组。请求体：`{ groupId, personIds }`。已在该小组中的人员会被跳过，其余人员以非负责人身份加入。返回 `{ success, addedIds, count, batchId }`（`addedIds` 为人员 ID），并为每人发送 `group.member.added`。缺少 `groupId` 或 `personIds` 时返回 400。可通过 [批次](#batches) 撤销该 `batchId` |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | 将多位人员移出同一小组。请求体：`{ groupId, personIds }`。不在该小组中的 ID 会被忽略。返回 `{ success, removedIds, count, batchId }`（`removedIds` 为人员 ID），并为每人发送 `group.member.removed`。缺少 `groupId` 或 `personIds` 时返回 400。可通过 [批次](#batches) 撤销该 `batchId` |
| POST | `/self` | JWT | — | 以已登录人员的身份加入小组。请求体：`{ groupId }`（缺少则返回 400）。仅当小组的 `joinPolicy` 为 `open`（默认值）时有效。若小组接受加入申请，返回 409 并附带 `{ redirect: "request" }`（请改用[小组加入申请](#group-join-requests)）；若小组为 `closed`、为事工（标记为 `ministry`，无论其 `joinPolicy` 为何），或为不接受申请的保密小组，返回 403；若小组不存在或已归档，返回 404；若调用者没有人员记录，返回 401。已是成员的调用者会获得现有的成员资格。会发送 `group.member.added` |
| DELETE | `/:id` | JWT | GroupMembers.Edit | 移除小组成员 |

## 小组加入申请 {#group-join-requests}

基础路径：`/membership/groupjoinrequests`

申请加入 `joinPolicy` 为 `request` 的小组。申请的 `status` 为 `pending`（待处理）、`approved`（已批准）、`declined`（已拒绝）或 `cancelled`（已取消）之一。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | 已登录人员的申请，按最新在前排序，每条都在 `group` 中包含小组的 `id` 和 `name` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | 某小组的待处理申请，按最早在前排序，每条都在 `person` 中包含申请人的姓名、照片和电子邮件 |
| GET | `/pending` | JWT | GroupMembers.Edit | 全教会所有待处理申请，按最早在前排序，并包含 `person` 和 `group` |
| POST | `/` | JWT | — | 以已登录人员的身份申请加入小组。请求体：`{ groupId, message }`（单个对象；`message` 为可选，会截断至 1,000 个字符）。缺少 `groupId` 或小组不接受申请时返回 400；小组不存在或已归档时返回 404；调用者已是成员时返回 409。待处理期间再次申请会返回已有的申请。会通知小组负责人并发送 `group.member.requested` |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | 批准待处理的申请：将该人员以非负责人身份加入小组，将申请标记为 `approved`，通知申请人，并发送 `group.member.added`。未找到时返回 404，若申请已不再待处理则返回 400 |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | 拒绝待处理的申请并通知申请人。请求体：`{ declineReason }`（可选，会截断至 500 个字符，并包含在通知中）。未找到时返回 404，若申请已不再待处理则返回 400 |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | 取消申请。待处理的申请会被标记为 `cancelled`，而不是被删除；已处理的申请保持不变。未找到时返回 404 |

## 关联小组 {#associated-groups}

基础路径：`/membership/associatedGroups`

通过 `contentType` 和 `contentId` 将小组与另一条记录关联。服事计划类型使用此功能（`contentType` 为 `planType`）来决定哪些小组可以看到其计划；参见 `GET /membership/groups/:id/plans`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | — | 与某一条记录关联的小组，以 `{ id, churchId, contentType, contentId, groupId, settings }` 行的形式返回 |
| GET | `/group/:groupId?contentType=` | JWT | — | 与某一小组关联的记录。`contentType` 为可选参数，可将结果限定为某一种类型 |
| POST | `/` | JWT | Plans.Edit | 创建或更新关联（批量）。每项为：`{ contentType, contentId, groupId, settings }`。对于 `planType` 关联，`settings` 为 `past` 或 `future` 时会限定小组可看到的计划 |
| DELETE | `/:id` | JWT | Plans.Edit | 删除关联 |

## 家庭

基础路径：`/membership/households`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or People.Edit | 列出所有家庭 |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | 根据 ID 获取家庭 |
| POST | `/` | JWT | People.Edit | 创建或更新家庭 |
| DELETE | `/:id` | JWT | People.Edit | 删除家庭 |

## 家庭接送名单

基础路径：`/membership/householdpickup`

某家庭接送名单上的人员，每人的 `status` 为 `trusted`（可信任）或 `notAuthorized`（未授权）。签到系统会读取该名单，使自助机可以在签出时显示哪些人可以接送儿童。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | 列出某家庭的接送人员，按 `status` 再按 `name` 排序 |
| POST | `/` | JWT | People.Edit | 创建或更新接送人员（批量）。每项为：`{ householdId, name, status, personId, relationship, photoUrl, notes }`；`personId`、`relationship`、`photoUrl` 和 `notes` 为可选 |
| DELETE | `/:id` | JWT | People.Edit | 删除接送人员 |

## 名单 {#lists}

基础路径：`/membership/lists`

已保存的人员名单。名单会存储一个 `rules` 树，即 `{ match, conditions, groups }`，服务器会根据它计算名单中的人员：`match` 为 `all`、`any` 或 `none`，每个条件都指定一个 `provider`（`person`、`group`、`form`、`field`、`giving`、`attendance` 或 `list`）。自定义字段条件参见[自定义人员字段](../custom-fields.md#filtering-people-and-saved-lists)。`scope` 为 `private` 的名单属于创建它的人员；其他人访问时会收到 404。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | 列出已保存的名单，按类别再按名称排序，每条都包含 `createdByPersonName`。他人的私有名单不会列出 |
| GET | `/:id` | JWT | People.View | 根据 ID 获取名单。若名单不存在或为他人的私有名单，返回 404 |
| GET | `/:id/people` | JWT | People.View | 计算名单的规则并返回符合条件的人员。若名单没有 `rules`，返回 400。规则中包含奉献筛选的名单还需要 Donations.View（否则返回 401） |
| POST | `/preview` | JWT | People.View | 在不保存名单的情况下计算规则并返回符合条件的人员。请求体：`{ rules, householdInclusion }`；`rules` 为必填（否则返回 400）。包含奉献筛选的规则还需要 Donations.View（否则返回 401） |
| POST | `/` | JWT | People.Edit | 创建或更新名单（批量）。字段：`name`、`category`、`rules`、`conditions`、`scope`（默认为 `org`，也可为 `private`）、`householdInclusion`（默认为 `none`，也可为 `children` 或 `household`）、`autoRefresh`、`notifyOnChange` 和 `actions`。创建名单时会设置创建者，之后不再更改。包含奉献筛选的规则还需要 Donations.View（否则返回 401）；更新调用者无权查看的名单时返回 404 |
| DELETE | `/:id` | JWT | People.Edit | 删除名单及其存储的成员。删除他人的私有名单时返回 404 |

## 人员字段 {#person-fields}

基础路径：`/membership/personfields`

教会自定义人员字段的定义。字段类型、值格式以及如何按这些字段筛选人员，参见[自定义人员字段](../custom-fields.md)。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | 列出教会的自定义人员字段，按 `sort` 再按 `name` 排序。调用者不满足字段自身 `permissions.view` 的字段会被排除 |
| POST | `/` | JWT | People.Edit | 创建或更新字段（批量）。每项为：`{ name, fieldType, choices, sort }`。更新会替换所有属性，因此省略 `choices` 会将其清除。修改由定制包拥有的字段，或具有自身权限的字段，需要 Settings.Edit（否则返回 403） |
| DELETE | `/:id` | JWT | People.Edit | 删除字段及为其存储的所有值。由定制包拥有的字段会被归档（保留其值），且需要 Settings.Edit |

自 2026 年 11 月起，这些人员字段会以 `entityType` 为 `person` 的[自定义字段](#custom-fields)形式存储，因此此资源以及 `/personfieldvalues` 仍可与新的字段并存使用。

## 人员字段值 {#person-field-values}

基础路径：`/membership/personfieldvalues`

每位人员为每个自定义字段存储的值，始终为字符串。参见[自定义人员字段](../custom-fields.md#field-values)。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/person/:personId` | JWT | People.View | 某一位人员存储的所有自定义字段值 |
| GET | `/field/:fieldId` | JWT | People.View | 某一字段在所有已有值的人员中的值 |
| POST | `/` | JWT | People.Edit | 设置或清除值（批量）。每项为：`{ personId, fieldId, value }`。值按人员和字段匹配，因此已有的值会被替换，`value` 为空则删除该值。返回请求中涉及的每位人员当前存储的所有值 |

## 定制包 {#customizations}

基础路径：`/membership/customizations`

教会的定制包：声明自定义字段并将其放置在 B1 Admin 页面上的 JSON 清单。清单格式参见[定制包](../../../b1-admin/settings/customizations.md)。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/active` | JWT | — | 教会已启用的定制包，按顺序返回以供渲染。返回弱 ETag，因此未变化的集合会返回 304 |
| GET | `/` | JWT | Settings.Edit | 每个定制包及其最新版本、启用状态和顺序 |
| GET | `/:packId/history` | JWT | Settings.Edit | 某一定制包的每个已保存版本 |
| POST | `/validate` | JWT | Settings.Edit | 在不保存的情况下检查清单。请求体：`{ manifest }`（对象）或 `{ manifestJson }`（字符串），另可选 `packId`。返回 `{ valid, errors, warnings, impact }`，其中 `impact` 概述发布后相对于该定制包最新版本的变更 |
| POST | `/publish` | JWT | Settings.Edit | 验证并保存新版本。请求体同 `/validate`，另可选 `name` 和 `sort`。清单无效时返回 400 并附带错误信息。发布会创建或更新定制包的字段，并归档其不再声明的字段（保留其值）。返回 `{ customization, impact, warnings, fieldSync }` |
| POST | `/reorder` | JWT | Settings.Edit | 设置定制包的顺序。请求体：`{ packIds }`。当两个定制包定义了相同的内容时，排在后面的定制包优先生效 |
| POST | `/:packId/toggle` | JWT | Settings.Edit | 启用或停用某一定制包。请求体：`{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | 将较早的版本保存为该定制包的最新版本 |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | 为某一条记录触发定制包的 Webhook 动作。请求体：`{ webhookKey, entityType, entityId, packId? }`。会向教会中具有该键、处于激活状态的 [Webhook](#webhooks) 发送 `customization.action` 事件。若没有已启用的定制包在该对象的页面上配置此动作则返回 403；若未设置匹配的 Webhook 则返回 404 |
| DELETE | `/:packId` | JWT | Settings.Edit | 删除定制包及其历史记录。仅由该定制包定义的字段会被归档，其值会被保留 |

## 自定义字段 {#custom-fields}

基础路径：`/membership/customfields`

任意对象类型上的自定义字段定义（`person`、`group`、`fund`、`donation`、`campaign` 以及[定制包](../../../b1-admin/settings/customizations.md#objects-and-native-fields)中列出的其他类型）。访问权限遵循对象自身的查看和编辑权限，字段的 `config.permissions` 还可以进一步收窄权限。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | 教会的字段，可针对某一对象类型，或针对调用者可查看的所有类型。除非 `includeArchived=true`，否则已归档的字段会被排除。`entityType` 未知时返回 400 |
| POST | `/` | JWT | Object edit | 创建或更新一个字段或字段数组。没有 `id` 的条目会按 `entityType` 和键名匹配已有字段。由定制包拥有的字段，以及字段的 `config.permissions` 或 `config.memberApp`，需要 Settings.Edit |
| DELETE | `/:id?purge=` | JWT | Object edit | 归档字段（保留其值）。`purge=true`（需要 Settings.Edit）会删除字段及其所有值 |

## 自定义字段值

基础路径：`/membership/customfieldvalues`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/self` | JWT | — | 已登录人员自己在标有 `memberApp` 的人员字段中的值：`{ fields, values }`。每个字段都有 `key`、`label`、`type`、`mode`（`view` 或 `edit`）及其输入设置；`values` 会将字段键映射到其存储的文本。当登录账户未关联人员时返回 401 |
| POST | `/self` | JWT | People.EditSelf | 设置已登录人员自己的值。请求体：`[{ fieldKey, value }]`，仅适用于标记为 `edit` 的字段。所有条目会在写入任何内容之前先行检查（遇到第一个问题即返回 400）。若教会设有目录审批小组，返回 403；请改为发送带有 `custom.<key>` 行的 `directoryUpdate` 任务。返回的结构与 `GET /self` 相同 |
| GET | `/:entityType/:entityId` | JWT | Object view | 调用者可查看的某一条记录的所有值 |
| POST | `/query` | JWT | Object view | 一次获取多条记录的值。请求体：`{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | 设置或清除值（单个条目或数组）。在写入任何数据之前，会先检查每个条目对该对象和字段的编辑权限 |

## 角色

基础路径：`/membership/roles`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Roles.View | 根据 ID 获取角色 |
| GET | `/church/:churchId` | JWT | Roles.View | 获取某教会的所有角色。每个角色包含 `memberCount`，即其中不同用户的数量 |
| POST | `/` | JWT | Roles.Edit | 创建或更新角色 |
| DELETE | `/:id` | JWT | Roles.Edit | 删除角色（同时删除其权限和成员） |

## 角色成员

基础路径：`/membership/rolemembers`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | 获取某角色的成员。添加 `?include=users` 可包含用户详情 |
| POST | `/` | JWT | Roles.Edit | 将成员添加到角色（若电子邮件不存在则创建用户） |
| DELETE | `/:id` | JWT | Roles.View | 移除角色成员 |
| DELETE | `/self/:churchId/:userId` | JWT | — | 将自己从某教会中移除 |

## 角色权限

基础路径：`/membership/rolepermissions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | 获取某角色的权限（使用 `null` 作为 ID 可获取 "Everyone" 角色的权限） |
| POST | `/` | JWT | Roles.Edit | 创建或更新角色权限。除非调用者是服务器管理员，否则对 `Lessons` 权限（编辑 Lessons.church 目录）返回 `400`；教会自己的 `Schedules` 权限则允许 |
| DELETE | `/:id` | JWT | Roles.Edit | 删除角色权限 |

## 权限

基础路径：`/membership/permissions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 获取可用权限的完整列表 |

每个条目包含 `apiName`、`section`（内容类型）、`action`，以及 B1Admin 角色编辑器显示的 `displaySection` / `displayAction` 标签。近期新增的权限包括：`MembershipApi` / `People` / `View Names`（**View People Names Only**（仅查看人员姓名），位于 People and Groups（人员与小组）下），以及 `GivingApi` / `Donations` / `Enter`（**Enter Donations**（录入奉献），位于 Donations（奉献）下；参见[奉献批次](./giving.md#donation-batches)）。

## 表单

基础路径：`/membership/forms`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | 列出所有表单（管理员可看到全部；编辑者可看到分配给自己的表单和非成员表单） |
| GET | `/:id` | JWT | Form access | 根据 ID 获取表单 |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | 列出已归档的表单 |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | 与该小组关联的独立表单（`forms.groupId`），不包括已归档的表单，按名称排序。返回 `id`、`name`、`description` 和 `open`（是否在开放时间段内）。成员只能看到开放的表单；负责人和表单管理员还能看到已关闭的表单。为小组页面的关联表单提供数据 |
| GET | `/standalone/:id?churchId=` | JWT | — | 获取独立表单（受限表单需要身份验证） |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | 创建或更新表单。独立表单可接受可选的 `photoUrl`（显示在表单上方的页眉照片）和 `groupId`（关联小组） |
| POST | `/duplicate/:id` | JWT | Form access | 复制表单及其问题，并返回新表单。副本名称为原名称加上 ` (Copy)`，且不会被归档；每个复制的问题，其 `showIf` 条件都会指向其所依赖的已复制问题 |
| DELETE | `/:id` | JWT | Form access | 删除表单 |

## 表单提交

基础路径：`/membership/formsubmissions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | 列出提交内容。可按 `?personId=` 或 `?formId=` 筛选 |
| GET | `/my?include=questions,answers` | JWT | — | 仅限本人：最多 50 份独立表单（非人员表单）提交内容，即已登录成员提交的，或关联到其人员记录的（`contentType` 为 `person`，`contentId` 为其人员 ID，例如管理员修改人员之后），按最新在前排序，每条都包含 `form.name`。`include` 会附加每个表单的问题以及提交的答案。若用户未关联到人员，返回 `401`。为 B1 "我的" 页面中的 **My Forms**（我的表单）部分提供数据 |
| GET | `/group/:groupId` | JWT | Leader of the group | 供小组负责人查看的答复：每个关联表单以及每个带有报名表单的小组活动各对应一条记录，每条包含 `form`、`event`（`id`、`title`、`start`；仅活动条目）、`questions` 以及 `submissions`（包含 `answers` 和 `personName`，匿名时为 `null`） |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | 根据 ID 获取提交内容。可添加 `?include=form,questions,answers`。表单所关联小组的负责人，以及活动报名所属小组的负责人，也可以读取该提交内容 |
| GET | `/formId/:formId` | JWT | Form access (view) | 获取某表单的所有提交内容（包括表单、问题、答案，以及 `personName`：提交所涉及或提交者对应的人员，未知时为 null）。表单所关联小组的负责人具有查看权限 |
| POST | `/` | JWT | — | 提交表单答案（处理受限和非受限表单，并发送电子邮件通知）。当表单设置了 `autoCreatePerson` 时，会按电子邮件查找或创建一位访客人员，并将其关联到该提交内容；若表单还设置了 `groupId`，则将该人员加入小组；当设置了 `followUpSubject`/`followUpBody` 时，会向提交人发送模板化的跟进邮件。除非调用者有权管理该表单，否则 `submittedBy` 始终设置为已登录成员的人员（匿名提交则留空） |
| POST | `/:id/person` | JWT | Form access | 将提交内容关联到某人员，或取消关联。请求体：`{ personId }`。若提供人员 ID（该人员不属于教会时返回 400），则提交内容的 `contentType` 变为 `person`，`contentId` 变为该人员的 ID。若为 `null`，则提交内容恢复为 `contentType` `form`，`contentId` 为表单的 ID，并清除 `submittedBy`。无论哪种情况，调用者都会被记录为 `revisedBy`。返回更新后的提交内容；若提交内容不存在则返回 404 |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | 删除提交内容及其答案 |

## 问题

基础路径：`/membership/questions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Form access | 列出某表单的问题。需要 `?formId=` |
| GET | `/:id` | JWT | Form access | 根据 ID 获取问题 |
| GET | `/unrestricted?formId=` | JWT | — | 获取非受限表单的问题 |
| GET | `/sort/:id/up` | JWT | — | 将问题在排序中上移 |
| GET | `/sort/:id/down` | JWT | — | 将问题在排序中下移 |
| POST | `/` | JWT | Form access | 创建或更新问题（自动分配排序） |
| DELETE | `/:id?formId=` | JWT | Form access | 删除问题 |

## 答案

基础路径：`/membership/answers`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | 列出答案。可按 `?formSubmissionId=` 筛选 |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | 创建或更新答案 |

## 成员权限

基础路径：`/membership/memberpermissions`

用于控制每位成员对特定表单的访问权限。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Form access | 根据 ID 获取成员权限 |
| GET | `/member/:id` | JWT | Form access | 获取某成员的所有表单权限 |
| GET | `/form/:id` | JWT | Form access | 获取某表单的所有成员权限 |
| GET | `/form/:id/my` | JWT | Form access | 获取当前用户对某表单的权限 |
| POST | `/` | JWT | Form access | 创建或更新成员权限 |
| DELETE | `/:id?formId=` | JWT | Form access | 删除成员权限 |
| DELETE | `/member/:id?formId=` | JWT | Form access | 删除某成员对某表单的所有权限 |

## 设置

基础路径：`/membership/settings`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | 获取教会的所有设置 |
| GET | `/public/:churchId` | Public | — | 获取某教会的公开设置 |
| GET | `/public/:churchId/app-theme` | Public | — | 教会的应用主题：其公开的 `appTheme` 设置值，解析为 JSON。若设置缺失、非公开或不是有效 JSON，则返回 `{}` |
| GET | `/public/:churchId/checkin-theme` | Public | — | 教会的签到主题：其公开的 `checkinTheme` 设置值，解析为 JSON。若设置缺失、非公开或不是有效 JSON，则返回 `{}` |
| POST | `/` | JWT | Settings.Edit | 保存设置（支持 base64 图片上传） |
| DELETE | `/:id` | JWT | Settings.Edit | 根据 ID 删除设置 |

## 域名 {#domains}

基础路径：`/membership/domains`

`authorize`、`hostmap`、`caddy` 和 `caddy/init` 路由供自定义域名代理及运行该代理的人员使用，并非供客户端应用调用。代理如何使用这些路由，参见 [Caddy 自定义域名代理](../../deployment/caddy-proxy.md)。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出所有域名 |
| GET | `/:id` | JWT | — | 根据 ID 获取域名 |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | 按名称查找域名。域名未注册时返回 `{}`；域名属于其他教会时同样返回 `{}`，除非调用者具有 Server.Admin |
| GET | `/public/lookup/:domainName` | Public | — | 按名称公开查找域名 |
| GET | `/public/owner/:domainName?churchId=` | Public | — | 判断某域名是否属于某教会（是/否）：若域名已注册给 `churchId`，返回 `{ owned: true }`，否则返回 `{ owned: false }`。该接口从不返回所属教会 |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | 对未检查的域名运行健康检查。需要与服务器内部 API 密钥匹配的 `x-internal-key` 请求头，或具有 Server.Admin 的 JWT（否则返回 401） |
| GET | `/authorize?domain=` | Public | — | 由 Caddy 代理调用，用于询问某主机名是否为已注册的自定义域名。当主机（若为 `www.` 主机，则为其裸域名）存在于域名表中时返回 200 `{ authorized: true }`，否则返回 404。Caddy 只读取状态码 |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | 由代理的同步任务调用，该任务没有 JWT。返回 `text/plain`：每个已注册域名一行，已排序且去重，包含域名及其所服务的主机。需要与服务器内部 API 密钥匹配的 `x-internal-key` 请求头，或具有 Server.Admin 的 JWT |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | 供运维人员使用。根据已注册的域名重建代理的路由列表；若服务器配置了 Caddy 管理 API，则将其推送至该 API，并以 JSON 形式返回生成的配置。需要匹配的 `x-internal-key` 请求头或具有 Server.Admin 的 JWT（否则返回 401） |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | 供运维人员使用。通过 Caddy 管理 API 写入 Caddy 的基础配置（证书存储、TLS 策略、HTTPS 代理服务器以及 HTTP 重定向服务器），并返回 `{ success, results }`，失败时另附 `error` 和 `step`。若服务器未配置 Caddy 管理 API，则不执行任何操作。与 `/caddy` 使用相同的校验 |
| POST | `/` | JWT | Settings.Edit | 创建或更新域名（会触发 Caddy 更新） |
| DELETE | `/:id` | JWT | Settings.Edit | 删除域名 |

## 网站 {#sites}

基础路径：`/membership/sites`

教会的附加网站，每个网站都有自己的子域名。域名通过其 `siteId` 指向某个网站。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | 列出教会的网站，按名称排序 |
| POST | `/` | JWT | Settings.Edit | 创建或更新网站（批量）。每项需要 `name` 和 `subDomain`，其中 `subDomain` 仅可包含小写字母和数字（会先转为小写并去除首尾空白）。教会与网站的子域名共用同一命名空间，因此任何已被教会或其他网站使用的子域名都会被拒绝。若任一项失败，则不保存任何内容，并返回 400 及 `errors` 数组 |
| DELETE | `/:id` | JWT | Settings.Edit | 删除网站及其所属的网站内容（页面、区块、链接和全局样式），并清除指向该网站的域名上的 `siteId` |

## 用户与教会关联 {#user-church}

基础路径：`/membership/userchurch`

管理用户与教会之间的关联。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/userid/:userId` | JWT | — | 根据用户 ID 获取用户与教会的关联记录 |
| GET | `/personid/:personId` | JWT | — | 获取某人员所关联用户的电子邮件 |
| GET | `/logins` | JWT | People.View | 教会中关联到人员的每个登录账户，按账户创建时间从早到晚排列：`[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | 加载某用户的所有教会 |
| POST | `/` | JWT | — | 创建用户与教会的关联 |
| PATCH | `/:userId` | JWT | — | 更新最近访问时间并记录访问日志 |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | 删除用户与教会的关联记录 |

## 可见性偏好 {#visibility-preferences}

基础路径：`/membership/visibilityPreferences`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | 获取当前用户的可见性偏好 |
| POST | `/` | JWT | — | 保存可见性偏好（地址、电话、电子邮件的可见性） |

## 查询

基础路径：`/membership/query`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/members` | JWT | — | 使用 AI 进行自然语言的成员搜索。请求体：`{ text, subDomain, siteUrl }` |

## 命令面板

基础路径：`/membership/palette`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | B1Admin 命令面板背后的搜索索引：`{ items }`，每项为 `{ n, a, t, u }`（名称、可选别名、类型和目标路径）。`t` 为 `do`（操作）、`jump`（页面）、`person`（人员）、`group`（小组）、`plan`（计划）或 `fund`（基金）。仅包含调用者有权打开的内容：人员需要 People.View，计划需要 Plans.Edit 或属于某事工小组，基金需要 Donations.ViewSummary；操作和页面条目则遵循调用者的其他权限。小组始终包含在内 |

## 客户端错误

基础路径：`/membership/clientErrors`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | 记录客户端错误 |

## Webhooks {#webhooks}

基础路径：`/membership/webhooks`

管理教会的外发 Webhook 订阅，并查看其投递记录。事件目录、载荷格式、签名、连接器类型和重试规则参见 [Webhooks](../webhooks.md)。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | 列出教会的 Webhook，按最新在前排序。不包括签名 `secret` |
| GET | `/events` | JWT | Settings.Edit | 有效的事件名称，返回 `{ groups, all }`：`groups` 将每种实体映射到其事件，`all` 为扁平列表 |
| GET | `/:id` | JWT | Settings.Edit | 获取一个 Webhook，不包括其 `secret`。未找到则返回 404 |
| GET | `/:id/deliveries` | JWT | Settings.Edit | 该 Webhook 最近的 50 次投递记录，按最新在前排序 |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | 一次投递记录，包含所发送的载荷和收到的响应。未找到则返回 404 |
| POST | `/` | JWT | Settings.Edit | 创建（无 `id`）或更新（带 `id`）一个 Webhook。请求体为单个对象，而非数组：`{ name, url, events, active, connectorType, connectorConfig }`。`events` 至少需要一个有效的事件名称，`url` 必须是公网可访问的 `https` 地址（否则返回 400）。`connectorType` 为 `standard`（默认）、`slack`、`discord` 或 `mailchimp`。仅在创建 Webhook 时，响应中才包含签名 `secret`，`mailchimp` 类型的 Webhook 除外。更新不存在的 Webhook 时返回 404 |
| POST | `/:id/test` | JWT | Settings.Edit | 立即发送一个示例事件，并返回该次投递记录及其 `responseStatus` 和 `responseBody`。请求体：`{ event }`（可选；若不是该 Webhook 订阅的事件，则使用第一个已订阅的事件）。对于 `mailchimp` 类型的 Webhook，改为检查其已保存的凭据。未找到则返回 404 |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | 替换签名密钥，并返回 `{ id, secret }`。这是唯一一次返回新值的机会。未找到则返回 404 |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | 将与某次早期投递相同的事件和载荷重新加入投递队列，并返回该新投递记录。未找到则返回 404 |
| DELETE | `/:id` | JWT | Settings.Edit | 删除 Webhook |

## 审计日志 {#audit-logs}

基础路径：`/membership/auditlogs`

审计日志记录谁更改了什么。每条记录包含 `userId`、`category`、`action`、`entityType`、`entityId`、`details`（JSON 字符串）、`ipAddress`、`module`、`batchId` 和 `created`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | 搜索教会的审计日志，按最新在前排序。所有筛选条件均为可选。返回 `{ logs, count, limit, offset }`，其中 `count` 为匹配条目的总数。`limit` 默认为 100，上限为 1,000 |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | 某一 ID 相关的条目，按最新在前排序：包括 `entityType` 为 `person` 且 `entityId` 为该 ID 的条目，以及 `userId` 为该 ID 的条目。`limit` 默认为 100，上限为 1,000 |

## 批次 {#batches}

基础路径：`/membership/batches`

批次将一组变更归为一组，以便一并审核和撤销。通过 `POST /` 开启一个批次，并在每次保存或删除时通过 `X-Batch-Id` 请求头发送其 ID，最后将其完成。只要存在该请求头，API 就会记录请求所涉及的每条记录的修改前和修改后快照。只有支持撤销的路由才接受该请求头（其他路由返回 400 `Route is not batch-capable`），而未知、已关闭或属于其他教会的批次返回 403。人员和小组成员的批量路由会自行开启并完成其批次，并返回其 `batchId`。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | 列出教会的批次，按最新在前排序（最多 500 个） |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`：该批次及其下记录的审计日志条目，按最早在前排序。未找到则返回 404 |
| POST | `/` | JWT | — | 开启一个由调用者拥有的批次。请求体：`{ label, source }`（均为可选）。返回该批次，包含其 `id` 以及 `open` 状态 |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | 关闭一个已开启的批次，并保存其记录的条目数。若批次未处于开启状态返回 400，未找到则返回 404 |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | 撤销一个已完成的批次。每条记录都会恢复到批次之前的状态；若某条记录在之后又被再次修改，则跳过该记录。返回 `{ restored, skippedConflicts, failed, status }`，其中 `status` 为 `undone` 或 `partial`。若批次未完成，或创建于 30 天以前，返回 400；未找到则返回 404 |

## GDPR

基础路径：`/membership/gdpr`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | 所有模块中关于某一人员的全部存储数据，合并为一个 JSON 对象：人员和家庭、小组及加入申请、可见性偏好、自定义字段值、表单权限和提交内容（包括答案）、奉献和付款记录、到访、设备、通知、备注、服事分配、不可服事日期和任务、报名、活动 RSVP 和预订，以及文档。私信不包括在内。仅当调用者同时具有 People.ViewConfidentialNotes 时才会包含保密备注；`confidentialNotesIncluded` 表示是否已包含 |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | 删除某一人员的个人数据。人员记录会保留，但会被重命名（名为 `Anonymized`，姓为 `User`），其联系方式和个人字段被清除，并被标记为已移除和已退订。小组成员资格、付款方式和订阅、设备、通知、私信、服事分配、不可服事日期、报名、文档以及照片都会被删除。奉献和到访记录会保留，但不再关联该人员，该人员所发布消息的文本会被清空。该人员在本教会的登录账号会被移除，若没有其他教会使用该账号，则将其删除。若该人员是教会唯一的域名管理员，返回 400。会发送 `person.destroyed`。此操作不可撤销 |

## 服务器健康 {#server-health}

基础路径：`/membership/serverHealth`

供服务器运维人员使用的诊断功能，由服务器管理页面调用。每个路由都需要 Server.Admin 权限，该权限不会授予任何教会角色或 API 密钥范围。

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Server.Admin | 配置检查清单：`{ environment, groups }`，其中每个分组以 `{ key, label, configured, detail }` 的形式列出各项。说明各项设置是否已配置（密钥、邮件、存储、第三方密钥、模块 URL、数据库连接），且从不返回密钥的值。`detail` 仅包含非敏感的名称，例如环境、邮件系统和文件存储 |
| GET | `/jobs` | JWT | Server.Admin | 计划任务状态：`{ latest, recentFailures }`，即每个任务的最近一次运行，以及最近 25 次失败的运行 |
| GET | `/today` | JWT | Server.Admin | 需要立即处理的人员问题：`{ jobs: { problems, recorded, githubUnknown } }`。`problems` 列出已停止或持续失败的定时作业，格式为 `{ job, runsOn, lastSuccess? }`（`runsOn` 为 `AWS` 或 `GitHub`）；如果尚无作业运行，`recorded` 为 `false`；如果无法查询 GitHub，`githubUnknown` 为 `true` |
| GET | `/migrations` | JWT | Server.Admin | 为兼容现有客户端而保留。返回 `{ environment, storage: "sqlite", modules: [] }`。API 会自行升级其数据库文件，因此没有任何需要列出或执行的内容。 |

## 相关页面

- [身份验证与权限](./authentication.md) —— 登录流程、JWT、OAuth、权限模型
- [出勤端点](./attendance.md) —— 礼拜和到访追踪
- [模块结构](../module-structure.md) —— 代码组织模式
