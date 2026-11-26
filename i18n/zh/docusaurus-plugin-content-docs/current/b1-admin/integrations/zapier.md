---
title: "Zapier"
description: "将 B1 Admin 连接到 Zapier，即可在新增人员、奉献和小组成员时启动自动化，并将记录写回 B1，无需编写任何代码。"
---

# Zapier

<div class="article-intro">

Zapier 上官方的 B1.church 应用程序，让 Zap 能够响应教会中的事件（新增人员、新奉献、新小组成员等），并将记录写回 B1。无需编写代码，也无需任何基础设施——只需在 Zapier 的拖放式编辑器中完成设置，粘贴 API 密钥，然后开启 Zap 即可。

</div>

:::caution 等待 Zapier 审核
B1.church 应用程序已建置完成并可正常运作，但仍在等待 Zapier 的审核，才会公开出现在 Zap 编辑器的应用程序目录中。在获得批准之前，只有受邀的账户可以使用。以下内容说明的是获批后的运作方式。
:::

<div class="prereqs">
<h4>开始之前</h4>

- 一个 [Zapier](https://zapier.com) 账户（免费方案即可应付少量的 Zap）
- 一位在 B1Admin 中具有 **Edit Settings** 权限的教会管理员（你需要建立 API 密钥）
- 对你想做的事情有一个构想，例如"当 B1 中新增人员时，将其加入我的 Mailchimp 名单"

</div>

## 触发器、操作与搜索 {#triggers-and-actions}

### 触发器 {#triggers}

每个 B1 [webhook 事件](../../developer/api/webhooks.md#event-catalog) 对应一个触发器，共 25 个。每个触发器都需要 **`settings:write`** 权限范围，因为开启 Zap 时会为其注册 webhook。最后一列是额外的权限范围，用于在你测试触发器时，让 Zapier 从你的教会加载真实记录。若没有该权限范围，或该列写着 *sample only*（仅示例），则测试会使用内置示例，触发器仍可正常运作。

| 触发器 | B1 事件 | 触发时机 | 用于真实测试记录的权限范围 |
|---|---|---|---|
| 新增人员 | `person.created` | 新增一位人员 | `people:read` |
| 更新人员 | `person.updated` | 人员记录被更改 | `people:read` |
| 删除人员 | `person.destroyed` | 人员被删除或匿名化 | 仅示例 |
| 新增小组 | `group.created` | 建立小组 | 无需 |
| 更新小组 | `group.updated` | 小组设置被更改 | 无需 |
| 删除小组 | `group.destroyed` | 小组被删除 | 仅示例 |
| 新增小组成员 | `group.member.added` | 人员被加入小组 | `groups:read` |
| 移除小组成员 | `group.member.removed` | 人员被移出小组 | 仅示例 |
| 新增小组加入申请 | `group.member.requested` | 有人申请加入需要审批的小组 | 仅示例 |
| 新增家庭 | `household.created` | 建立家庭 | `people:read` |
| 更新家庭 | `household.updated` | 家庭被编辑 | `people:read` |
| 删除家庭 | `household.destroyed` | 家庭被删除 | 仅示例 |
| 新增奉献 | `donation.created` | 奉献被记录（手动录入或线上奉献） | `donations:read` |
| 更新奉献 | `donation.updated` | 已有的奉献被编辑 | `donations:read` |
| 新增出席记录 | `attendance.recorded` | 人员的出席被记录（通过签到，或将其标记为到场） | 仅示例 |
| 新增出席签退 | `attendance.checkout` | 人员从某场聚会或课程签退 | 仅示例 |
| 新增出席场次 | `session.created` | 建立出席场次（某日期的小组或聚会） | 仅示例 |
| 新增表单提交 | `form.submission.created` | 表单被提交 | `forms:write` |
| 新增活动 | `event.created` | 建立日历活动 | 仅示例 |
| 更新活动 | `event.updated` | 日历活动被更改 | 仅示例 |
| 删除活动 | `event.destroyed` | 日历活动被删除 | 仅示例 |
| 新增报名 | `registration.created` | 有人报名某活动 | 仅示例 |
| 取消报名 | `registration.cancelled` | 活动报名被取消 | 仅示例 |
| 新增名单成员 | `list.member.added` | 每晚刷新时将人员加入已保存的名单 | 仅示例 |
| 移除名单成员 | `list.member.removed` | 每晚刷新时将人员从已保存的名单中移除 | 仅示例 |

其中两个触发器的行为与名称所示不同：

- **新增奉献**只在奉献首次被记录时触发一次。当待处理的奉献（例如仍在结算的银行转账）之后完成时，它不会再次触发。
- **新增名单成员**和**移除名单成员**只会针对勾选了 **Refresh nightly**（每晚刷新）的[已保存名单](../people/lists.md#nightly-refresh)触发，且是在该晚的刷新期间触发，而非人员开始或停止符合条件的那一刻。

### 操作 {#actions}

| 操作 | 作用 | 权限范围 |
|---|---|---|
| 创建人员 | 根据名字、姓氏，以及可选的电子邮件和手机号码新增一位人员 | `people:write` |
| 更新人员 | 更改人员的名字、姓氏、电子邮件、手机号码或会员状态。留空的字段会保留其当前值 | `people:write` |
| 添加奉献 | 记录一笔奉献，可选择基金。若为匿名奉献，请将 **Person** 留空 | `donations:write` |
| 添加小组成员 | 将人员加入小组 | `groups:write` |
| 移除小组成员 | 将人员移出小组。若其不在该小组中，则 Zap 失败 | `groups:write` |
| 查找人员 | 依 ID、电子邮件或姓名查找人员。若无人符合，则 Zap 失败 | `people:read` |

应用程序没有将人员加入已保存名单、建立家庭或记录出席的操作。

### 搜索 {#searches}

| 搜索 | 作用 | 权限范围 |
|---|---|---|
| 查找人员 | 依 ID、电子邮件或姓名查找人员 | `people:read` |
| 查找小组 | 依小组的精确名称查找（忽略大小写） | 无需 |
| 查找或创建人员 | 执行"查找人员"；若无人符合，则创建该人员 | `people:write` |

**查找人员**会使用你所填写的第一个字段（依序为 ID、电子邮件、姓名）。电子邮件必须与完整地址相符（忽略大小写），而姓名则可以匹配部分姓名；当多人符合姓名时，会使用按姓氏排序的第一位。它同时以搜索和操作的形式存在：搜索在无人符合时返回空结果，操作则会以错误停止 Zap。若尚未在 B1 中的人员应当被加入，请使用**查找或创建人员**。

这些触发器、操作与搜索可以自由搭配 Zapier 支持的 7,000 多个应用程序使用。

## 设置 {#setup}

### 1. 建立 B1 API 密钥 {#1-create-a-b1-api-key}

1. 在 B1Admin 中前往 **Settings → Developer → API Keys**。
2. 点击 **New API Key**，为其命名（例如"Zapier"），并选择 Zap 所需的权限范围。
3. **重要**：务必包含 **`settings:write`** 权限范围。连接时，Zapier 会将密钥与 B1 的 webhook 清单进行核对；开启 Zap 时，B1 触发器也会代你注册 webhook——两者都需要 `settings:write`。没有此权限的密钥即使你的 Zap 只使用 B1 操作，连接测试也会失败。
4. 同时授予你的触发器、操作和搜索所需的权限范围，上表列出了这些范围。例如，Add Donation 需要 `donations:write`，Create Person 需要 `people:write`。
5. 保存。完整的 `cak_…` 密钥**只会显示一次**——请务必复制。

### 2. 将 Zapier 连接到 B1 {#2-connect-zapier-to-b1}

1. 在 Zapier 中建立新的 Zap。
2. 第一次选择 B1 的触发器或操作时，Zapier 会要求你**登录 B1.church**。
3. 将第 1 步的 API 密钥粘贴到 **API Key** 中（**API URL** 留空），然后点击 **Yes, Continue**。Zapier 会向你的教会验证该密钥。

该连接会保存在 Zapier 中，并可供你账户下的每个 Zap 重复使用。

### 3. 建立 Zap {#3-build-the-zap}

选择一个触发器，然后加入一个或多个操作步骤。以下为范例。

## 常见范例 {#common-recipes}

### 将 B1 的新人员加入 Mailchimp {#add-new-b1-people-to-mailchimp}

- **触发器**——B1：New Person
- **操作**——Mailchimp：Add/Update Subscriber。将 B1 的 `name__first`、`name__last`、`contactInfo__email` 分别对应到 Mailchimp 的 First Name／Last Name／Email 栏位。

### 以比内置连接器更丰富的卡片格式，将奉献发布到 Slack 频道 {#post-donations-to-a-slack-channel-with-a-richer-card-than-the-built-in-connector}

- **触发器**——B1：New Donation
- **操作**——Slack：Send Channel Message。可编排任何版面——按钮、附件等——这些是内置的 [Slack 连接器](./slack-discord.md)无法做到的。

### 将新的小组成员加入 Google 群组 {#add-new-group-members-to-a-google-group}

- **触发器**——B1：New Group Member
- **操作**——Filter by Zapier：仅当触发器中的 `groupId` 是你关注的 B1 小组时才继续
- **操作**——B1：Find Person（使用触发器中的 `personId` 取得电子邮件）
- **操作**——Google Groups：Add Member

### 将表单提交转寄到专案追踪工具 {#forward-form-submissions-to-a-project-tracker}

- **触发器**——B1：New Form Submission
- **操作**——Notion／Linear／Asana／Trello：Create page／issue／task

## 触发器的底层运作方式 {#how-triggers-work-under-the-hood}

触发器采用 **REST hook**，而非轮询——Zapier 不会每 15 分钟就去询问 B1 一次。开启 Zap 时，Zapier 会要求 B1 注册一个指向 Zapier 私有网址的 webhook；事件发生时，B1 会将数据包 POST 到 Zapier，你的 Zap 会在**数秒内**启动。关闭 Zap 时，Zapier 会要求 B1 删除该 webhook——不会留下任何孤立的订阅。

这表示触发器只会针对 Zap 开启**之后**发生的事件触发。没有回溯补发的机制——开启 Zap 并不会重新执行昨天的奉献。

## 限制与注意事项 {#limits--notes}

- **同一个触发器的多个 Zap**各自会注册自己的 B1 webhook——不会产生冲突，但若你在检视 **Settings → Developer → Webhooks** 时看到三个相同的 `Zapier — donation.created` 项目，请不必惊讶。
- **Zap 设置中的测试资料。**建立 Zap 时，Zapier 会要求示例资料以对应栏位。对于人员、小组、小组成员、家庭、奉献和表单提交，只要密钥具有触发器表格中所列的读取权限范围，它就会从你的教会拉取最近的记录。对于其他所有触发器，或密钥缺少该权限范围时，则使用内置示例。
- **操作失败会以 Zap 错误的形式显示**在 Zapier 的任务记录中。常见原因是 API 密钥缺少正确的权限范围（例如 "Add Donation" 操作需要 `donations:write`）。请以正确的权限范围重新建立密钥，并在 Zapier 中重新连接。
- **外发 API 调用配额**——操作所进行的每一次 B1 API 调用，都会计入你的 Zapier 任务配额，而不会计入 B1 这一端的任何用量。

## 故障排除 {#troubleshooting}

- **连接时出现"Authentication failed"**——API 密钥有误、已被删除，或缺少 `settings:write`。请在 B1Admin 中建立包含 `settings:write` 以及 Zap 所涉及资源权限范围的新密钥（权限范围无法在现有密钥上更改），然后更新连接。
- **触发器从未启动**——请确认 webhook 确实已注册：在 B1Admin 的 **Settings → Developer → Webhooks** 中，现在应该会出现一行名为"Zapier — &lt;event&gt;"的项目。如果没有，很可能是你开启 Zap 时该 API 密钥缺少 `settings:write`。请修正密钥，然后将 Zap 关闭再重新开启。
- **触发器重复启动两次**——如果 Zapier 未收到确认回应，偶尔会重新传送。如果你需要严格的去重，请在唯一 ID（例如人员的 `id`）上加入 "Filter by Zapier" 步骤。

## 另见 {#see-also}

- [Slack 与 Discord](./slack-discord.md)：无需 Zapier 的较简单聊天通知
- [Webhook（开发者参考）](/docs/developer/api/webhooks)
