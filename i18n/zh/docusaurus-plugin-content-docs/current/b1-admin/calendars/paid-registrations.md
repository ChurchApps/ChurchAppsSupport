---
title: "付费报名"
description: "在 B1 Admin 中设置付费活动报名：定价的参与者类型、订金、附加选项、折扣码、稍后付款、候补名单，以及记录付款与退款。"
---

# 付费报名

<div class="article-intro">

活动报名可以不止于简单的人数统计。你可以定义定价的参与者类型（例如成人和儿童），并设置可选的订金与年龄范围；提供带有独立价格和数量的可选附加项目；创建折扣码，并通过教会现有的奉献服务提供商在报名时收取付款。当你允许时，成员也可以选择以现金或支票稍后付款，工作人员则可以在名单中记录这些付款并发出退款。当活动名额已满时，可选的候补名单会让有意向的成员排队等候，并在出现空位时自动递补。

</div>

## 培训视频 {#training-video}

<YouTube id="eGSZv24Dlzk" title="B1 中的活动报名和付费活动" next="在 B1 中上线你的教会网站" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>开始之前</h4>

- 请先为活动开启报名——参见[创建日历](./creating-calendars.md#enabling-event-registration)
- 你需要 **Edit Content** 权限才能打开报名页面，需要 **View Registrations** 权限才能查看名单，需要 **Edit Registrations** 权限才能保存参与者类型、选项和折扣码、新增参与者、记录付款与退款、发送余额提醒，以及递补、取消、恢复或删除报名。这三项权限都位于 [角色与权限](../settings/roles-permissions.md) 的 **Content** 部分。
- 若要在线收款，你的教会需要[配置在线奉献](../donations/online-giving-setup.md)（Stripe、PayPal 或 Kingdom Funding）。免费活动无需设置奉献功能。若未设置在线奉献，付费报名仍可使用，但人员需直接向教会付款——参见[没有在线奉献的教会](#churches-without-online-giving)。

</div>

## 打开报名设置 {#opening-registration-settings}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），选择 **Calendars > Registrations**，然后点击你的活动（或在该活动所在的日历上点击活动，并选择 **Manage Registrations**）。
2. 点击 **Edit settings**。**Registration Settings** 卡片显示基本设置——**Enable Registration**、**Capacity**、**Enable Waitlist**、**Members can cancel their own registration**（成员可取消自己的报名）、**Allow pay later (cash or check)**（允许稍后付款（现金或支票））、**Registration Opens/Closes**、**Tags**、**Registration Questions** 和 **Confirmation Message**（确认信息）——并附有 **Save Settings** 按钮。
3. 基本设置下方有三个折叠面板：**Attendee Types**、**Selections** 和 **Discount Codes**。每个面板都有各自的 **Save** 按钮，与 **Save Settings** 相互独立；如果你在未保存更改的情况下离开，B1 会发出警告。点击 **Back to Registrations** 即可返回名单。

## 复制其他活动的设置 {#copying-setup-from-another-event}

如果你再次举办同类活动（例如每年的退修会，或每年夏天的 VBS），可以复制其设置，而不必重新输入每一项价格。

1. 打开新活动的报名页面，然后点击 **Edit settings**。
2. 点击 **Registration Settings** 卡片顶部的 **Copy setup from another event**（从其他活动复制设置）。当你有未保存的更改时，此按钮呈灰色不可用；请先保存或放弃这些更改。
3. 在 **Copy from**（复制来源）中选择活动。列表会显示其他所有已开启报名的活动，最新的排在最前，并附上各自的日期。若没有其他活动，对话框会显示 "No other events have registration turned on."（没有其他已开启报名的活动。）
4. 点击 **Copy Setup**（复制设置）。会显示 "Setup copied from"（已复制设置，来源为）加上你所选活动的消息，三个折叠面板会以复制过来的内容重新加载。

复制内容包括 **Capacity**、**Enable Waitlist**、**Tags** 和 **Registration Questions** 设置，以及所有参与者类型（含其价格、订金、名额和年龄范围）、选项和折扣码。报名记录永远不会被复制。如果本活动已有同名的参与者类型或选项，或相同代码的折扣码，则保留现有项目不作更改。报名开放与截止日期、稍后付款与自行取消开关，以及确认信息均不会被复制，因此请在开放报名前检查这些设置。

## 付款与取消选项 {#payment-and-cancellation-options}

**Registration Settings** 卡片中的这些设置，控制成员的付款方式、能否在线取消，以及其确认电子邮件的内容。更改后请点击 **Save Settings**。

- **Members can cancel their own registration**（成员可取消自己的报名）——默认开启。关闭后，成员的 [My Registrations](../../b1-church/events/my-registrations.md) 页面上将不再显示 **Cancel Registration**（取消报名）链接，成员必须联系教会。工作人员仍可在名单中取消任何报名。
- **Allow pay later (cash or check)**（允许稍后付款（现金或支票））——默认关闭。开启后，付费活动的付款步骤会在卡片表单下方提供 **Register and Pay Later**（报名并稍后付款）按钮，并附上说明 "Or register now and pay by cash or check at the event."（或现在报名，并于活动当天以现金或支票付款。）报名会以**待处理**状态保存，全额作为应付余额。没有在线奉献的教会始终允许稍后付款（参见[没有在线奉献的教会](#churches-without-online-giving)）。
- **Confirmation Message**（确认信息）——可选的纯文本（最多 2,000 个字符），会加入报名确认电子邮件中，例如路线指引、需携带的物品或会议链接。换行会被保留。加入候补名单的人不会收到此信息，因为他们尚未获得名额。清空文本框即可停止发送。

## 参与者类型 {#attendee-types}

参与者类型让你为不同类别的参与者收取不同的费用，并分别设置每种类型的名额上限。

1. 展开 **Attendee Types** 折叠面板，然后点击 **Add Type**。
2. 输入 **Name**（例如"成人""儿童""学生"）。
3. 设置 **Price**（价格）。免费类型请填 0。
4. 可选择设置 **Deposit**（订金），让报名时收取的金额少于全额（参见[订金](#deposits)）。
5. 可选择为该类型单独设置 **Capacity**（名额）（例如仅 20 个儿童名额）。留空则不对该类型设限。
6. 可选择设置 **Min age**（最低年龄）和 **Max age**（最高年龄）。年龄以年为单位且包含边界，因此"儿童"类型设为 0 至 12 岁，即包含 12 岁的儿童。当成员勾选一位家庭成员，且其出生日期符合某类型的年龄范围时，报名页面会为其自动选择该类型。他们仍可改选其他类型。
7. 可选择设置 **Sort**（排序），以控制各类型的列出顺序。
8. 点击 **Save**。

若要删除已保存的类型，请点击其删除图标并确认 "Remove this item? This cannot be undone."（移除此项目？此操作无法撤销。）；删除会立即生效。选项和折扣码的删除方式相同。保存参与者类型、选项和折扣码需要 **Edit Registrations** 权限。

报名过程中，每位参与者需选择一种类型；已售罄的类型会显示为 **Sold out**，无法选择。名单会显示每位参与者的类型以及各类型的实时人数统计。

### 订金 {#deposits}

订金让人员可以先支付部分费用保留名额，其余费用稍后再付。请在该类型的 **Deposit** 文本框中输入金额。订金必须大于 0 且不超过价格；B1 会显示 "More than 0, up to the price"（大于 0，且不超过价格），并且不会保存无效订金的类型。

当有人在报名时通过线上付款，该类型的每位参与者只需支付订金，而非全额。选项仍须全额付款，所收取的金额永远不会超过折扣码应用之后的总额。付款步骤会在订单总额下方显示 **Due today**（今日应付）和 **Balance due later**（稍后应付余额），让报名人清楚知道自己需要支付的金额。其余费用会以应付余额的形式保留在报名记录中，成员可以通过 [My Registrations](../../b1-church/events/my-registrations.md) 中的 **Complete payment**（完成付款）付清，或在其亲自付款时由你记录（参见[记录付款与退款](#recording-payments-and-refunds)）。

若订金与价格相同，则收取全额。若报名人选择 **Register and Pay Later**，报名时不收取任何费用，全额均为应付余额。

## 选项 {#selections}

选项是可选的、带有价格的附加项目——例如 T 恤、餐饮套餐、活动升级等。

1. 展开 **Selections** 折叠面板，然后点击 **Add Selection**。
2. 输入 **Name**（名称）、可选的 **Description**（说明），以及 **Price**（价格）（填 0 会显示为"Free"，即免费）。
3. 可选择设置 **Capacity**（名额）（所有报名的可用总数）以及 **Max Qty**（最大数量）（单次报名最多可订购的数量）。
4. 点击 **Save**。

报名人在注册时选择数量，所选总数会计入名额，因此不会超额售出。

## 折扣码 {#discount-codes}

1. 展开 **Discount Codes** 折叠面板，然后点击 **Add Discount Code**。
2. 输入报名人需要输入的 **Code**（折扣码）。
3. 选择 **Type**（类型）——**Percent**（百分比）或 **Amount**（金额）——并设置其 **Value**（数值）。
4. 可选择通过 **Start Date** / **End Date**（起止日期）、**Min Members**（最少人数，即报名中的最少参与者人数）以及 **Max Uses**（最大使用次数）对折扣码进行限制。
5. 点击 **Save**。

每个折扣码都会显示 **Uses**（使用次数），让你了解其被兑换的频率。报名人在应用折扣码时会立即得到反馈——包括折扣码已过期、尚未开始或需要更多参与者的明确提示。

## 候补名单 {#waitlist}

在 Registration Settings 卡片中开启 **Enable Waitlist**。当活动达到名额上限时：

- 新报名人会被提供候补名额，而不是被拒之门外。他们完成相同的报名步骤（候补期间会跳过付款）。
- 当有人取消报名时，最早的候补报名会被**自动递补**，并收到一封电子邮件，告知有空位出现。如果他们仍有欠款，邮件会链接到教会 B1 网站上的 [My Registrations](../../b1-church/events/my-registrations.md)，他们可以在那里完成付款。
- 你随时可以对候补行使用 **Promote** 操作，手动为某人递补——例如在提高活动名额之后，这一功能非常实用。

:::info
递补后的报名会保持*待处理*状态，直到欠款付清；付款（或无需付款）后即会确认。
:::

## 报名名单 {#the-registration-roster}

从报名页面打开某个活动，即可查看所有报名。卡片标题会显示占用名额的报名数与名额上限的对比（例如 *Registrations (18 / 20)*）。只有待处理和已确认的报名才计入名额；有候补人员时，标题会附加候补人数（例如 *· 3 waitlisted*），同一数字也会显示在名额进度条下方。名额进度条上方较大的数字统计的是**人数**，而非报名次数——即每条待处理或已确认报名中的所有人——因此一个四口之家算作四人。名额限制本身仍按报名次数计算。表格显示 **Name**、**Members**、**Type**（每位参与者的类型）、**Paid / Total**（已付/总额，若仍有欠款则显示余额警告）、**Status** 和 **Date**，表格上方还有各类型的人数标签。

此部分介绍名单中与款项相关的内容。关于列表页面、名单栏位、筛选、**Add Attendee**、**Export CSV**，以及取消、恢复、递补和删除等操作的完整说明，请参见[管理报名](./managing-registrations.md)。

- 点击某行的详情图标，即可打开 **Registration Details**（报名详情）对话框——包括各成员及其类型、附加选项及其数量和价格、已付/余额，以及列出每笔付款与退款（**Amount**、**Method**、**Kind**、**Date**）的 **Payments** 表格，若活动设有报名问题，还会显示报名人的回答。退款会以负数金额显示；在有付款记录之前，会显示 "No payments recorded."（尚无付款记录。）
- **Export CSV** 会下载名单，包含成员、参与者类型、附加选项、已付/总额/余额、状态，以及每个报名问题各占一列。若你开启了筛选，则只会汇出你可以看到的报名。
- **Add Attendee** 可为教会中的任何人记录线下或电话报名。选择该人员，若为付费活动，还需选择其参与者类型。系统不会对其扣款：付费报名会以**待处理**状态保存，全额作为应付余额。如果你的教会设有在线奉献，该人员可通过 [My Registrations](../../b1-church/events/my-registrations.md) 付款；否则请当面收取，并[记录该笔付款](#recording-payments-and-refunds)。新增参与者需要 **Edit Registrations** 权限。已在该活动的其他有效报名中的人员，无法再次被新增。
- **Send Balance Reminder**（发送余额提醒）会在有人仍有欠款时出现（参见[发送余额提醒](#sending-balance-reminders)）。

### 筛选名单

表格上方的筛选标签可缩小列表范围。点击标签即可开启筛选，再次点击则关闭；可以同时使用多个标签。

- **Confirmed**（已确认）、**Pending**（待处理）、**Waitlisted**（候补中）和 **Cancelled**（已取消）——只显示某一种状态。只有当至少一笔报名具有该状态时，才会出现对应的标签。
- 每种参与者类型各一个标签——当活动有多种类型时显示。会显示至少包含一位该类型参与者的报名。
- **Balance due**（应付余额）——显示仍有欠款的报名。
- **Unanswered questions only**（仅显示未回答的问题）——当活动设有报名问题时显示。会显示尚未有任何回答的报名。

若没有符合条件的结果，名单会显示 "No registrations match these filters."（没有符合这些筛选条件的报名。）

### 编辑报名 {#editing-a-registration}

1. 点击该行的详情图标以打开 **Registration Details**，然后点击 **Edit**。（已取消的报名无法编辑。）
2. 更改每位人员的名字、姓氏或 **Type**（每种类型均会显示其价格；也提供 **No type**（无类型））。点击移除图标即可将某人移出，或点击 **Add Person**（新增人员）并搜索教会中的人员以加入——已在该报名中的人员不会出现在搜索结果中。每位人员都必须填写名字与姓氏。
3. 若活动设有选项，请更改每个选项的 **Qty**（数量），最多不超过该选项的 **Max Qty**（最大数量）。
4. 点击 **Save**。

保存时会重新计算总额，但不会扣款或退款。若新总额产生了余额，成员可以通过 My Registrations 付款，或由你记录付款。若总额低于其已付金额，请记录差额的退款。类型与选项的名额限制仍然适用，因此若你所选的类型或选项已满，B1 会提示你。

### 取消、恢复与删除

每一行末端的图标（将鼠标悬停即可看到名称）包括：

- **Cancel Registration**（取消报名）——在你确认后将该报名标记为已取消。系统会以电子邮件通知报名人其报名已取消，释放其名额；若活动设有候补名单，下一位候补者会自动递补。付款记录仍会保留。
- **Restore**（恢复）——对已取消的报名，会显示于取消按钮的位置。若报名仍有欠款，则恢复为**待处理**；若已无欠款，则恢复为**已确认**。若活动此时已满、其某个参与者类型已满、其折扣码已无可用次数，或该人员之后已在另一笔报名中重新报名，恢复操作会被拒绝，并显示相应的提示。
- **Delete**（删除）——在你确认后永久移除该报名。已有任何付款记录的报名无法删除：B1 会显示 "This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records."（此报名已有付款记录，因此无法删除。请改为取消，以保留付款记录。）

## 记录付款与退款 {#recording-payments-and-refunds}

当有人以现金或支票付款，或你需要退还款项时，请在 **Registration Details** 对话框中记录，以确保名单和成员的余额保持正确。你需要 **Edit Registrations** 权限才能看到这些按钮。

### 记录现金或支票付款

1. 在名单中，点击该行的详情图标以打开 **Registration Details**。
2. 点击 **Record Payment**（记录付款）。只有当报名仍有应付余额，且未被取消或处于候补状态时，此按钮才会出现。
3. 输入 **Amount**（金额）。默认为全部应付余额，且不能超过应付余额。
4. 选择 **Method**（方式）：**Cash**（现金）、**Check**（支票）或 **Other**（其他）。若为支票，可以输入 **Check Number**（支票号码）。
5. 点击 **Record Payment**。

该笔付款会显示在 **Payments** 表格中，余额随之减少。**待处理**的报名在全额付清后会变为**已确认**。

### 退还线上付款

**Payments** 表格中，每笔线上信用卡付款都有一个 **Refund**（退款）按钮。

1. 点击该笔付款上的 **Refund**。
2. 在 **Refund Payment**（退还付款）对话框中输入 **Amount**（金额）。你可以退还全部或部分付款，但不能超过尚未退还的金额。
3. 点击 **Refund**。

退款会通过你的支付网关退回原信用卡或银行账户，且无法撤销。若网关拒绝退款，则不会记录任何内容，B1 会显示错误信息。

### 记录现金或支票退款

当你在支付网关之外退还款项时（例如在门口退还现金，或由教会开出支票），请使用 **Record Refund**（记录退款）。

1. 在 **Registration Details** 中，点击 **Record Refund**。只要报名已有任何已付金额，此按钮便会出现。
2. 输入 **Amount**（金额）（初始为空白；对话框会显示 **Up to**（最多）已付金额），选择 **Method**（方式），若为支票，请填写 **Check Number**（支票号码）。
3. 点击 **Record Refund**。

:::info
退款会降低已付金额；除非你同时降低该报名的总额，否则应付余额会增加与退款金额相同的数目。退款绝不会改变报名的状态：若该人员不会参加，请另行取消报名。
:::

## 发送余额提醒 {#sending-balance-reminders}

当报名人仍有欠款时，名单上方会出现 **Send Balance Reminder**（发送余额提醒）按钮。

1. 点击 **Send Balance Reminder**。
2. 确认提示。提示会说明将有多少位报名人收到电子邮件。

每位仍有欠款的待处理或已确认报名人，都会收到一封电子邮件，内容包括活动、其总额、已付金额和应付余额，并附有可从 [My Registrations](../../b1-church/events/my-registrations.md) 付款的链接。候补与已取消的报名会被跳过，没有电子邮件地址的人则无法联系。消息会显示已发送了多少封提醒。B1 不会记录先前发出的提醒，因此每次点击都会向所有仍有欠款的人发送邮件。

## 付款的运作方式 {#how-payment-works}

付款通过教会已在用于奉献的同一支付网关进行——卡片信息直接发送给服务提供商，绝不经过 B1 的服务器。价格始终根据你配置的类型、附加选项和折扣码在服务器端计算，因此报名人无法篡改总额。已登录的成员可以使用已保存的银行卡付款。访客需要在结账时输入卡号，并在付款前勾选 **I'm not a robot** 验证。

### 没有在线奉献的教会 {#churches-without-online-giving}

如果你的教会未设置奉献服务提供商，付费活动仍可接受报名。付款步骤会告知报名人在线付款不可用，他们可以直接向教会付款；**Register and Pay Later**（报名并稍后付款）按钮会保存该报名。报名会以**待处理**状态保存，全额作为应付余额，并在名单中显示余额警告。他们付款时，请在 Registration Details 对话框中使用 **Record Payment**（记录付款）（参见[记录付款与退款](#recording-payments-and-refunds)）；待余额全部付清后，报名即会确认。

## 相关文章 {#related-articles}

- [创建日历](./creating-calendars.md#enabling-event-registration)——开启报名及基本设置
- [管理报名](./managing-registrations.md)——报名列表、名单栏位、筛选、汇出与列操作
- [在线奉献设置](../donations/online-giving-setup.md)——配置结账时使用的支付网关
- [活动报名](../../b1-church/events/registering.md)——成员报名时所看到的内容
- [My Registrations](../../b1-church/events/my-registrations.md)——成员如何支付余额、回答问题，以及修改或取消报名
