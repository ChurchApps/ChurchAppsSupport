---
title: "管理报名"
description: "使用 B1 Admin 中的报名页面查找正在接受报名的活动、查看名单、筛选、添加参加者、查看回答、导出 CSV、分享活动链接，并取消、恢复、候补递补或删除报名。"
---

# 管理报名

<div class="article-intro">

为活动开启报名后，B1 Admin 中的**报名**页面便是您查看报名情况和处理名单的地方。列表页面会显示所有接受报名的活动及其满额程度；活动自己的页面则会显示每份报名的人员、参加者类型、付款和状态，以及活动当天和活动前几周所需的各项操作。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 至少为一个活动开启报名 -- 请参阅[开启活动报名](./creating-calendars.md#enabling-event-registration)
- 你需要 **View Registrations** 权限才能打开报名页面并查看名单。若要更改其中的任何内容（添加参加者、取消、恢复、递补、删除、记录付款、发送余额提醒，或编辑参加者类型、选项和折扣码），还需要 **Edit Registrations** 权限。**Edit Content** 同样可以打开这些页面，并可用于更改活动的报名设置，但它本身并不能显示名单。这三项权限均位于[角色与权限](../settings/roles-permissions.md)的 **Content** 部分。活动所属小组的负责人无需 **View Registrations** 即可查看名单。

</div>

## 报名列表 {#the-registrations-list}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Calendars**（日历），然后点击 **Registrations**（报名）（或前往 **/registrations**）。
2. **Event Registrations**（活动报名）页面会以表格列出每个已开启报名的活动，包含 **Event**（活动）、**Date**（日期）、**Registrations**（报名数）和 **Tags**（标签）列。**Registrations** 列显示已报名的人数；若活动设有 **Capacity**（容量），则显示 `people / capacity` 进度条，达到或超过容量时进度条变为红色。
3. 点击 **Upcoming**（即将举行，默认，最近的优先）或 **Past**（已结束，最近的优先）以切换列表。活动结束后会移至 **Past**；若为重复活动，只要之后还有日期，就会保留在 **Upcoming** 中。表格上方的说明会显示所列活动的数量。
4. 在 **Search events**（搜索活动）中输入文字，可按标题或标签筛选；点击 **Clear**（清除）即可重设。
5. 点击活动名称即可打开其报名页面。

页面顶部的 **Turn on registration**（开启报名）按钮（及其旁边的 **Calendars** 链接）会带您前往日历，因为报名是在活动本身开启的：在日历上点击该活动，然后选择 **Manage Registrations**（管理报名）。如果尚无任何活动开启报名，页面会显示"No events have registration enabled yet."（尚无活动开启报名。），并提供相同的快捷方式。

## 活动的报名页面 {#the-events-registration-page}

活动页面（**/registrations/** 加上活动 ID）分为两个区域。

**左栏**显示活动的标题和日期，以及以下控件：

- **Edit settings**（编辑设置）-- 在名单位置打开**报名设置**卡片。您可以在此开启或关闭报名，并设置容量、日期、问题和价格；请参阅[开启活动报名](./creating-calendars.md#enabling-event-registration)和[付费报名](./paid-registrations.md)。点击 **Registrations**（或返回链接）即可回到名单。
- **Event Registrations**（活动报名）-- 返回列表页面。
- **已报名人数**统计：报名人加上每份待确认或已确认报名中的所有人，因此一个四口之家计为四人。若设有 **Capacity**，则显示 `people / capacity`，并带有进度条，满额时变为红色。若有人在候补名单中，会显示一行统计，例如 *3 waitlisted*（3 人候补）。
- 活动的 **Tags**（标签）（若有）。
- 活动的 **Reminders**（提醒）部分，您可以在此设置并发送[活动提醒](./event-reminders.md)，而无需打开活动编辑器。

主区域是 **Registrations**（报名）卡片。其标题统计的是**报名数**，例如 *Registrations (18)*。一份报名可能包含多人，因此应将**已报名人数**统计与容量相比较。只有待确认和已确认的报名才会计入；若有报名进入候补，标题会加上 *· 3 waitlisted*。

## 阅读名单 {#reading-the-roster}

每一行代表一份报名：

| 列 | 含义 |
|--------|---------|
| **Name**（姓名） | 该报名中的所有人员，以逗号分隔。若无法载入其人员，则显示 **Unknown**（未知）。 |
| **Members**（人数） | 该报名中的人数。 |
| **Type**（类型） | 若活动使用[参加者类型](./paid-registrations.md#attendee-types)，则显示其中人员的类型。 |
| **Paid / Total**（已付 / 总额） | 对于付费活动，显示已付金额与总额；仍有欠款时，未付余额会以警示徽章显示。 |
| **Status**（状态） | **Confirmed**（已确认）、**Pending**（待确认，已占位但仍欠款）、**Waitlisted**（候补）或 **Cancelled**（已取消）。候补报名还会显示其排队位置，例如 *#2*。 |
| **Date**（日期） | 报名的日期。 |

如果您看到 "You do not have permission to see who has registered."，请向管理员申请查看报名的权限；参见[角色与权限](../settings/roles-permissions.md)。

若活动设有参加者类型，表格上方的标签会显示每种类型的有效参加者人数，例如 *Adult: 14* 和 *Child: 9*。

### 筛选 {#filtering}

在 **Search names** 中输入姓名，即可在名单中找到某人。表格上方的筛选标签可缩小列表范围。点击标签即可启用，再次点击则关闭；可以组合使用。

- **Confirmed**、**Pending**、**Waitlisted** 和 **Cancelled** -- 显示某一种状态。只有当至少有一份报名具有该状态时，才会出现对应标签。
- 每种参加者类型一个标签 -- 当活动有多种类型时显示。显示至少包含一名该类型参加者的报名。
- **Balance due**（待付余额）-- 显示仍欠款的报名。只有存在欠款时才会显示。
- **Unanswered questions only**（仅显示未回答的问题）-- 当活动设有**报名问题**时显示。显示尚未回答的报名。

若没有符合的结果，名单会显示"No registrations match these filters."（没有报名符合这些筛选条件。）

## 名单操作 {#roster-actions}

**Registrations** 卡片顶部的按钮：

- **Send Balance Reminder**（发送余额提醒）-- 当有人欠款时出现。向每位待确认或已确认且有余额的报名人发送电子邮件。请参阅[发送余额提醒](./paid-registrations.md#sending-balance-reminders)。
- **Add Attendee** -- 为以线下或电话方式报名的人员登记报名。若活动设有参加者类型，请先选择 **Type**（类型）（在选择之前页面会显示"Select an attendee type to continue."（请选择参加者类型以继续。）），然后搜索该人员并点击其姓名。报名会立即保存：免费活动为 **Confirmed**（已确认），付费活动为 **Pending**（待确认），并将全额记为待付余额（不会收取任何费用）。若活动已满，而活动设有候补名单，该人员会被列为 **Waitlisted**（候补）并收到相关电子邮件通知；否则您会看到"This event is at capacity. There is no room for everyone on this registration."（此活动已满，无法容纳此报名中的所有人。）。已在该活动的另一份有效报名中的人员，无法再次添加。
- **Share**（分享）-- 打开活动的公开链接和二维码，以便数据库之外的人员报名。请参阅[分享活动链接](./creating-calendars.md#sharing-an-event-link)。
- **Export CSV**（导出 CSV）-- 下载一个名为 `registrations-` 加上活动标题的文件。每一行包含 **Name**、**Members**、**Attendee Types**（参加者类型）、**Selections**（选项，附数量）、**Paid**（已付）、**Total**（总额）、**Balance**（余额）、**Status**、**Date**，以及每个报名问题一列。仅导出当前显示的报名，因此请先设置筛选条件。未附人员记录而报名的访客会列为 **Guest**（访客）。

每行末尾的图标（悬停可查看名称）：

- **Registration Details**（报名详情）-- 打开一个对话框，显示报名中的人员及其类型、选项及数量和价格、**Paid** 和 **Balance**、**Payments**（付款）表格，以及活动有问题时该报名人的回答。在此您可以 **Edit**（编辑）报名、**Record Payment**（记录付款）、**Record Refund**（记录退款），或对在线付款执行 **Refund**（退款）-- 请参阅[编辑报名](./paid-registrations.md#editing-a-registration)和[记录付款与退款](./paid-registrations.md#recording-payments-and-refunds)。
- **View Answers**（查看回答）-- 当活动设有**报名问题**且该报名已作答时显示。打开提交的表单。
- **Promote**（递补）-- 显示在候补行上。确认"Promote this waitlisted registrant to confirmed?"（将此候补报名人递补为已确认？）即可为其保留名额。系统会以电子邮件通知该人员名额已空出；若其仍欠款，则会保持 **Pending** 直至付清。若报名中的所有人仍无法容纳，您会看到"No spot available to promote"（没有可递补的名额）-- 请先提高 **Capacity**。
- **Cancel Registration**（取消报名）-- 询问"Cancel this registration?"（取消此报名？），并将其标记为 **Cancelled**。报名人会收到取消电子邮件，名额随即释放；若活动设有候补名单，则会自动递补候补队列中下一个可容纳的报名。付款记录会保留。
- **Restore**（恢复）-- 显示在已取消行上，代替 Cancel。若仍欠款，报名会变为 **Pending**；若不欠款，则变为 **Confirmed**。若活动已无法容纳报名中的所有人、其上某个参加者类型已满、其折扣码已无可用次数，或该人员此后已在另一份报名中再次报名，B1 会拒绝恢复并显示相应信息。
- **Delete**（删除）-- 询问"Permanently delete this registration?"（永久删除此报名？），并将其彻底移除。有任何付款记录的报名无法删除：B1 会显示"This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records."（此报名有付款记录，无法删除。请改为取消以保留付款记录。）。删除也会为候补名单释放一个名额。

:::tip
活动当天，可按 **Confirmed** 和 **Pending** 筛选，并使用 **Export CSV** 制作签到表；或保持此页面开启，并使用 **Add Attendee** 处理现场报名。
:::

## 相关文章

- [开启活动报名](./creating-calendars.md#enabling-event-registration) -- 开启报名并设置容量、日期、问题和确认信息
- [付费报名](./paid-registrations.md) -- 参加者类型、选项、折扣码、付款、退款和余额提醒
- [活动提醒](./event-reminders.md) -- 在活动前提醒报名人
- [报名参加活动](../../b1-church/events/registering.md) -- 成员报名时所看到的内容
- [我的报名](../../b1-church/events/my-registrations.md) -- 成员如何付清余额和取消报名
