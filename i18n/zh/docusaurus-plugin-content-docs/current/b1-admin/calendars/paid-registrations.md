---
title: "付费报名"
description: "在 B1 Admin 中设置付费活动报名：带价格的参与者类型、定金、附加项目、优惠码、稍后付款、候补名单，以及记录付款和退款。"
---

# 付费报名

<div class="article-intro">

活动报名的功能不止于简单的人数统计。你可以定义带价格的参与者类型（例如成人和儿童），并可选择设置定金和年龄范围；提供带有独立价格和数量的可选附加项目；创建优惠码；并通过你教会现有的奉献服务商在报名时收取付款。在你允许的情况下，成员可以选择以现金或支票稍后付款，员工则可以在名单中记录这些付款并处理退款。当活动名额已满时，可选的候补名单会让有兴趣的成员排队等候，并在有空位时自动递补。

</div>

## 培训视频

<YouTube id="PYgUqmrCE78" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>开始之前</h4>

- 请先在活动上开启报名功能，参见[创建日历](./creating-calendars.md#enabling-event-registration)
- 你需要 **Edit Content** 权限才能打开报名页面，需要 **View Registrations** 权限才能查看名单，需要 **Edit Registrations** 权限才能保存参与者类型、选项和优惠码、添加参与者、记录付款和退款、发送余额提醒，以及递补、取消、恢复或删除报名。这三项权限都位于[角色与权限](../settings/roles-permissions.md)的 **Content** 部分。
- 如需在线收款，你的教会需要[配置在线奉献](../donations/online-giving-setup.md)（Stripe、PayPal 或 Kingdom Funding）。免费活动无需设置奉献。若没有配置在线奉献，付费报名仍可使用，但参与者需直接向教会付款，参见[没有在线奉献的教会](#churches-without-online-giving)。

</div>

## 打开报名设置

1. 在 B1 Admin 中，打开[快速菜单](../introduction.md#getting-around-with-the-jump-menu)（位于左上角的搜索栏），选择 **Calendars > Registrations**，然后点击你的活动（或在其日历上点击该活动，并选择 **Manage Registrations**）。
2. 点击 **Edit settings**。**Registration Settings** 卡片会显示基本设置，包括 **Enable Registration**、**Capacity**、**Enable Waitlist**、**Members can cancel their own registration**、**Allow pay later (cash or check)**、**Registration Opens/Closes**、**Tags**、**Registration Questions** 和 **Confirmation Message**，并带有 **Save Settings** 按钮。
3. 基本设置下方有三个折叠面板：**Attendee Types**、**Selections** 和 **Discount Codes**。每个面板都有自己的 **Save** 按钮，与 **Save Settings** 分开保存；如果你在这些面板中有未保存的更改却试图离开，B1 会发出提醒。点击 **Back to Registrations** 即可返回名单。

## 从其他活动复制设置 {#copying-setup-from-another-event}

如果你每年都要举办同类活动（例如年度退修会，或每年夏天的 VBS），可以复制其设置，而不必重新输入每一个价格。

1. 打开新活动的报名页面，然后点击 **Edit settings**。
2. 点击 **Registration Settings** 卡片顶部的 **Copy setup from another event**。当你有未保存的更改时，此按钮呈灰色不可用；请先保存或放弃这些更改。
3. 在 **Copy from** 中选择活动。列表会显示所有其他已开启报名的活动，按最新的排在前面，并附上各自的日期。如果没有其他活动，对话框会显示“No other events have registration turned on.”。
4. 点击 **Copy Setup**。页面会显示“Setup copied from”加上你所选活动的名称，然后三个折叠面板会重新加载已复制的条目。

复制时会带入 **Capacity**、**Enable Waitlist**、**Tags** 和 **Registration Questions** 设置，以及每一个参与者类型（包括其价格、定金、名额和年龄范围）、选项和优惠码。报名记录则永远不会被复制。如果本活动已有同名的参与者类型或选项，或已有相同代码的优惠码，则保留现有的项目，不做修改。报名开始和截止日期、稍后付款和自行取消的开关，以及确认消息都不会被复制，因此在开放报名前请务必检查这些设置。

## 付款与取消选项 {#payment-and-cancellation-options}

**Registration Settings** 卡片中的这些设置控制成员如何付款、是否可以在线取消，以及他们的确认邮件内容。更改后请点击 **Save Settings**。

- **Members can cancel their own registration** -- 默认开启。关闭后，成员的[我的报名](../../b1-church/events/my-registrations.md)页面将不再显示 **Cancel Registration** 链接，成员需要联系教会。员工仍可从名单中取消任何报名。
- **Allow pay later (cash or check)** -- 默认关闭。开启后，付费活动的付款步骤会在卡片表单下方提供 **Register and Pay Later** 按钮，并附有说明“Or register now and pay by cash or check at the event.”。报名会以**待定（pending）**状态保存，全额作为应付余额。没有在线奉献的教会始终允许稍后付款（参见[没有在线奉献的教会](#churches-without-online-giving)）。
- **Confirmation Message** -- 可选的纯文本（最多 2,000 个字符），会添加到报名确认邮件中，例如交通指引、需要携带的物品或会议链接。换行会被保留。加入候补名单的人不会收到此消息，因为他们尚未获得名额。清空文本框即可停止发送。

## 参与者类型 {#attendee-types}

参与者类型让你可以针对不同类别的参与者收取不同的价格，并分别限制每种类型的人数。

1. 展开 **Attendee Types** 折叠面板，然后点击 **Add Type**。
2. 输入 **Name**（例如“Adult”、“Child”、“Student”）。
3. 设置 **Price**。免费类型请填 0。
4. 可选择设置 **Deposit**，使报名时收取的金额低于全价（参见[定金](#deposits)）。
5. 可选择仅为该类型设置 **Capacity**（例如仅限 20 个儿童名额）。留空则表示该类型没有单独的人数限制。
6. 可选择设置 **Min age** 和 **Max age**。年龄以岁为单位且包含边界，因此儿童类型设为 0 至 12 岁时，包括 12 岁的孩子。当成员为某位家庭成员办理签到，而该成员的出生日期符合某个类型的年龄范围时，报名页面会自动为其选择该类型。成员仍可选择其他类型。
7. 可选择设置 **Sort**，以控制各类型的排列顺序。
8. 点击 **Save**。

要删除已保存的类型，请点击其删除图标，并确认提示“Remove this item? This cannot be undone.”；该类型会立即被移除。选项和优惠码的删除方式相同。保存参与者类型、选项和优惠码需要 **Edit Registrations** 权限。

报名期间，每位参与者都需要选择一个类型；已售罄的类型会显示为 **Sold out**，且无法选择。名单会显示每位参与者的类型以及各类型的实时人数统计。

### 定金 {#deposits}

定金允许人们先为名额支付部分费用，其余款项稍后再付。请在类型的 **Deposit** 框中输入定金金额。定金必须大于 0 且不超过价格；如果输入无效，B1 会显示“More than 0, up to the price”，并且不会保存该类型。

当有人在报名时通过网上付款，该类型的每位参与者只需支付定金，而不是全价。选项仍会按全价收费，而所收取的金额永远不会超过应用优惠码之后的总额。付款步骤会在订单总额下方显示 **Due today** 和 **Balance due later**，让报名人清楚自己需要支付多少。剩余款项会作为应付余额保留在报名记录中，成员可以在[我的报名](../../b1-church/events/my-registrations.md)中通过 **Complete payment** 支付，或者当他们亲自付款时由你记录（参见[记录付款和退款](#recording-payments-and-refunds)）。

定金与价格相同时，将收取全价。如果报名人选择 **Register and Pay Later**，报名时不收取任何费用，全额应付。

## 选项

选项是可选的付费附加项目，例如 T 恤、餐券、活动升级等。

1. 展开 **Selections** 折叠面板，然后点击 **Add Selection**。
2. 输入 **Name**、可选的 **Description**，以及 **Price**（填 0 会显示为“Free”）。
3. 可选择设置 **Capacity**（所有报名的总可用数量）和 **Max Qty**（单次报名最多可订购的数量）。
4. 点击 **Save**。

报名人在报名时选择数量，且总数会计入名额，因此你永远不会超售。

## 优惠码

1. 展开 **Discount Codes** 折叠面板，然后点击 **Add Discount Code**。
2. 输入报名人需要输入的 **Code**。
3. 选择 **Type**——**Percent**（百分比）或 **Amount**（金额）——并设置其 **Value**。
4. 可选择以 **Start Date** / **End Date** 限制优惠码的有效期，设置 **Min Members**（报名中最少的参与者人数），以及 **Max Uses**（最多使用次数）。
5. 点击 **Save**。

每个优惠码都会显示 **Uses** 计数，方便你了解其被兑换的频率。报名人在应用优惠码时会立即得到反馈，包括优惠码已过期、尚未开始或需要更多参与者等明确提示。

## 候补名单 {#waitlist}

在 **Registration Settings** 卡片中开启 **Enable Waitlist**。当活动达到名额上限时：

- 新的报名人会获得候补名额，而不是被拒之门外。他们会完成相同的报名流程（候补期间会跳过付款）。
- 有人取消报名时，最早的候补报名会被**自动递补**，并收到一封邮件，告知已有空位。如果他们仍有应付余额，邮件会附上你教会 B1 网站上[我的报名](../../b1-church/events/my-registrations.md)的链接，他们可以在那里完成付款。
- 你可以随时对候补行使用 **Promote** 操作，手动为某人递补。例如在提高活动名额后，这一操作会很有用。

:::info
递补后的报名在付清余额之前会保持**待定（pending）**状态；付款（或无需付款）后即确认。
:::

## 报名名单 {#the-registration-roster}

本节介绍名单中与费用相关的部分。若要了解名单页面、名单列、筛选器、**Add Attendee**、**Export CSV**，以及取消、恢复、递补和删除等操作的完整说明，请参阅[管理报名](./managing-registrations.md)。

从报名页面打开某个活动，即可查看所有报名记录。卡片标题会显示占用名额的报名数量与名额上限（例如 *Registrations (18 / 20)*）。只有待定和已确认的报名才计入名额；当有人在候补名单中时，标题会加上候补人数（例如 *· 3 waitlisted*），同样的人数也会显示在名额进度条下方。名额进度条上方较大的数字统计的是**人数**，而不是报名数——即每个待定或已确认报名中的所有人——因此一个四口之家会计为四人。而名额上限本身仍然按报名数计算。表格显示 **Name**、**Members**、**Type**（每位参与者的类型）、**Paid / Total**（若仍有欠款，会显示余额警告）、**Status** 和 **Date**，表格上方还有各类型的人数标签。

- 点击某行的详情图标，即可打开 **Registration Details** 对话框，其中包括：各成员及其类型、选项及其数量和价格、已付/余额，一个列出所有付款和退款的 **Payments** 表格（**Amount**、**Method**、**Kind**、**Date**），以及活动设有问题时报名人的回答。退款显示为负数金额；在有付款记录之前会显示“No payments recorded.”。
- **Export CSV** 会下载名单，其中包含成员、参与者类型、选项、已付/总额/余额、状态，以及每个报名问题各占一列。如果你开启了筛选器，则只会导出你可以看到的报名记录。
- **Add Attendee** 可为你教会中的任何人记录线下或电话报名。选择该人员；如果是付费活动，还需选择其参与者类型。系统不会向其信用卡收费：付费报名会以**待定**状态保存，全额作为应付余额。如果你的教会配置了在线奉献，该人员可以通过[我的报名](../../b1-church/events/my-registrations.md)付款；否则请当面收取并[记录付款](#recording-payments-and-refunds)。添加参与者需要 **Edit Registrations** 权限。已在该活动另一个有效报名中的人员，无法被再次添加。
- 当有人仍有欠款时，**Send Balance Reminder** 会出现（参见[发送余额提醒](#sending-balance-reminders)）。

### 筛选名单

表格上方的筛选标签可以缩小列表范围。点击标签即可开启筛选，再次点击则关闭；可以组合使用多个标签。

- **Confirmed**、**Pending**、**Waitlisted** 和 **Cancelled**——只显示某一种状态。只有当至少有一条报名具有该状态时，相应标签才会出现。
- 每个参与者类型一个标签——当活动有多个类型时显示。显示至少包含一名该类型参与者的报名。
- **Balance due**——显示仍有欠款的报名。
- **Unanswered questions only**——当活动设有报名问题时显示。显示尚未作答的报名。

如果没有符合条件的结果，名单会显示“No registrations match these filters.”。

### 编辑报名 {#editing-a-registration}

1. 点击该行的详情图标，打开 **Registration Details**，然后点击 **Edit**。（已取消的报名无法编辑。）
2. 更改每位参与者的名字、姓氏或 **Type**（每个类型都会显示其价格；也提供 **No type** 选项）。点击删除图标可移除某人，或点击 **Add Person** 并搜索教会中的人员将其添加进来——已在报名中的人员不会出现在搜索结果中。每位参与者都必须填写名字和姓氏。
3. 如果活动设有选项，可更改每个选项的 **Qty**，但不能超过该选项的 **Max Qty**。
4. 点击 **Save**。

保存时会重新计算总额，但不会收取或退还任何款项。如果新总额产生了余额，成员可以通过“我的报名”付款，或由你记录付款。如果新总额低于其已付金额，请记录差额的退款。参与者类型和选项的名额限制仍然适用，因此如果你选择的类型或选项已满，B1 会提示你。

### 取消、恢复和删除

每行末尾的图标（将鼠标悬停即可看到名称）包括：

- **Cancel Registration**——确认后将该报名标记为已取消。系统会向报名人发送已取消的邮件，释放其名额；如果活动设有候补名单，则会自动递补下一位候补者。付款记录会保留。
- **Restore**——在已取消的报名上显示，替代 Cancel。如果报名仍有欠款，则恢复为 **Pending**，否则恢复为 **Confirmed**。如果活动现已满员、其某个参与者类型已满、其优惠码已无可用次数，或该人员此后已在另一个报名中重新报名，恢复操作会被拒绝并显示提示。
- **Delete**——确认后永久删除该报名。任何有付款记录的报名都无法删除：B1 会显示“This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records.”

## 记录付款和退款 {#recording-payments-and-refunds}

当有人以现金或支票付款，或者你需要退款时，请在 **Registration Details** 对话框中进行记录，以确保名单和成员的余额保持正确。你需要 **Edit Registrations** 权限才能看到这些按钮。

### 记录现金或支票付款

1. 在名单中，点击该行的详情图标，打开 **Registration Details**。
2. 点击 **Record Payment**。只有当报名有应付余额，且未被取消或处于候补状态时，此按钮才会出现。
3. 输入 **Amount**。金额默认为全部应付余额，且不能超过应付余额。
4. 选择 **Method**：**Cash**、**Check** 或 **Other**。若为支票，可以输入 **Check Number**。
5. 点击 **Record Payment**。

付款会显示在 **Payments** 表格中，余额随之减少。待定报名在全额付清后会变为**已确认（confirmed）**。

### 退还在线付款

**Payments** 表格中的每笔在线信用卡付款都有一个 **Refund** 按钮。

1. 点击该付款上的 **Refund**。
2. 在 **Refund Payment** 对话框中输入 **Amount**。你可以全额或部分退款，但不能超过尚未退还的金额。
3. 点击 **Refund**。

退款会通过你的支付网关退回原信用卡或银行账户，且无法撤销。如果网关拒绝退款，则不会记录任何内容，B1 会显示错误信息。

### 记录现金或支票退款

当你在支付网关之外退还款项时（例如在门口退现金或为教会开具的支票），请使用 **Record Refund**。

1. 在 **Registration Details** 中，点击 **Record Refund**。只有当报名已有任何已付金额时，此按钮才会出现。
2. 输入 **Amount**（默认为空；对话框会显示 **Up to** 已付金额），选择 **Method**，如为支票则填写 **Check Number**。
3. 点击 **Record Refund**。

:::info
退款会降低已付金额。除非你同时降低报名的总额，否则应付余额会增加与退款金额相同的数目。退款绝不会改变报名的状态：如果该人员不会前来，请另行取消报名。
:::

## 发送余额提醒 {#sending-balance-reminders}

当报名人仍有欠款时，名单上方会出现 **Send Balance Reminder** 按钮。

1. 点击 **Send Balance Reminder**。
2. 确认提示，提示会说明将向多少位报名人发送电子邮件。

每位仍有欠款的待定或已确认报名人都会收到一封邮件，内容包括活动、其总额、已付金额和应付余额，并附有可在[我的报名](../../b1-church/events/my-registrations.md)中付款的链接。候补和已取消的报名会被跳过；没有电子邮件地址的人无法收到提醒。系统会显示已发送提醒的数量。B1 不会记录先前发送过的提醒，因此每次点击都会向所有仍有欠款的人发送邮件。

## 付款的运作方式

付款通过你的教会已在用于奉献的同一个奉献网关进行。卡片信息直接发送给服务商，从不经过 B1 的服务器。价格始终由服务器根据你配置的类型、选项和优惠码计算，因此报名人无法篡改总额。已登录的成员可以使用已保存的信用卡付款。访客需要在结账时输入信用卡信息，并在付款前勾选 **I'm not a robot** 验证。

### 没有在线奉献的教会 {#churches-without-online-giving}

如果你的教会没有配置奉献服务商，付费活动仍然可以接受报名。付款步骤会告知报名人无法在线付款，并且可以直接向教会付款；**Register and Pay Later** 按钮会保存报名。报名会以**待定**状态保存，全额作为应付余额，并在名单中以余额警告的形式显示。当他们付款时，请在 **Registration Details** 对话框中使用 **Record Payment**（参见[记录付款和退款](#recording-payments-and-refunds)）；一旦余额全部付清，报名即变为已确认。

## 相关文章

- [创建日历](./creating-calendars.md#enabling-event-registration)——开启报名及基本设置
- [管理报名](./managing-registrations.md)——报名列表、名单列、筛选器、导出和行操作
- [在线奉献设置](../donations/online-giving-setup.md)——配置结账时使用的支付网关
- [报名活动](../../b1-church/events/registering.md)——成员报名时所看到的内容
- [我的报名](../../b1-church/events/my-registrations.md)——成员如何支付余额、回答问题以及编辑或取消报名
