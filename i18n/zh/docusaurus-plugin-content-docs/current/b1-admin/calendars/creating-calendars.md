---
title: "创建日历"
description: "在 B1 Admin 中创建日历，关联小组或导入 .ics 文件，并在一处统一管理其活动、报名和备注。"
---

# 创建日历

<div class="article-intro">

在 B1 Admin 中创建日历，可以通过关联一个或多个小组，构建一个精选的活动视图。活动由小组负责人在各自小组内管理，而日历会将这些活动集中显示在一处。具有编辑权限的管理员可以为任何小组添加或编辑活动。非管理员身份的小组负责人只能管理其所负责小组的活动。

</div>

## 培训视频 {#training-video}

<YouTube id="UM-Wpzfrr-A" title="在 B1 中创建日历、活动和场地预订" next="B1 中的活动报名和付费活动" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>开始之前</h4>

- 设置好你希望纳入日历的活动所属的[小组](../groups/creating-groups.md)
- 你需要 **Edit Content** 权限

</div>

## 创建新日历 {#creating-a-new-calendar}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Calendars**，然后点击 **Calendars**。
2. 点击页面顶部的 **Add Calendar**。新日历表单会在日历列表下方打开。
3. 输入 **Calendar Name**（例如"青少年事工活动"或"主堂日历"）。
4. 点击 **Create** 保存新日历。

之后若要重命名或删除日历，请将鼠标悬停在"Calendars"页面上该日历所在的行，然后点击 **Edit**（或在日历的详情页面点击 **Edit**）。

## 日历详情页面 {#the-calendar-detail-page}

创建日历后，点击其名称（或将鼠标悬停在该行上并点击 **Manage Events**）即可打开详情页面。此页面包含两个主要区域：

- **左侧栏**——日历名称及其操作（**New Event**、**Edit**、**Import .ics**、**Print** 和 **Embed code**）、指向任何待审批项目的链接，以及 **Groups in Calendar** 列表，显示本日历包含哪些小组。点击某个小组旁边的 **Remove** 即可将其从日历中移除。
- **主区域**——**Calendar Events** 视图，显示从已关联小组汇入的活动，其上方有 **Subscribe** 和 **Add Group** 按钮。使用 **Today**、**Back**、**Next** 以及 **Month**、**Week**、**Day** 和 **Agenda** 视图进行浏览。每项活动都以其所属小组的颜色显示。颜色会自动分配，且同一小组在每个日历上颜色都相同。

点击 **Print** 可打印月历。打印件顶部会显示教会的浅色背景徽标（若你已在[外观](../website/appearance.md)中设置），随后是教会名称和日历名称。活动名称会换行显示，而不会被截断，同时保留小组颜色。

## 关联小组 {#connecting-groups}

在日历中有活动的小组会自动出现在详情页面左侧的 **Groups in Calendar** 列表中。

1. 点击日历上方的 **Add Group**，将一个小组关联到你的日历。
2. 在 **Select a Group** 中选择小组。列表包括教会中的每个常规小组（即在[小组](../groups/creating-groups.md)页面中创建的小组），而不仅限于你所属的小组。服事团队不会列出。
3. 选择 **Add all the events of the group**（添加该小组的所有活动），或选择 **Add specific events**，然后在出现的小型日历上点击你想要的每个活动（"Click to add"；被选中的活动会变为绿色，再次点击即可取消选择）。此处只提供该小组的**公开**活动。如果该小组没有公开活动，对话框会显示"No events found"。
4. 点击 **Save**。

每个活动在日历上只会出现一次。如果你添加了整个小组，那么你之前已逐个添加的该小组活动会合并到小组条目中；而从已在日历上的小组中选择特定活动则不会新增任何内容。只有作为整体添加的小组才会列在 **Groups in Calendar** 下。

### 导入 .ics 文件 {#importing-an-ics-file}

使用 **Import .ics**，可以将 Google Calendar、Outlook、Apple Calendar、Planning Center 或其他能够导出 `.ics` 文件的程序中的活动导入进来。

1. 在其他程序中将日历导出为 `.ics` 文件。
2. 在日历详情页面点击 **Import .ics**，打开 **Import .ics Calendar** 对话框。
3. 选择导入的活动应归属的 **Group**。此处只列出常规小组。
4. 点击 **Choose .ics file** 选择文件，或将文件内容粘贴到 **Or paste .ics contents here** 中。
5. 点击 **Import**。系统会显示类似"Imported 42 events."的消息以确认结果。此后该文件的 **Import** 按钮会被禁用，以免重复导入；如需再次导入，请选择其他文件或小组。
6. 点击 **Close**。

每个活动会保留文件中的标题、说明、地点、开始和结束时间、全天标志以及重复规则。没有标题的活动会命名为"(untitled)"，且每个文件最多导入 500 个活动。导入的活动会以**公开**形式创建在所选小组中，该小组也会被添加到此日历中（作为整个小组的条目），因此活动会立即显示。如果文件中没有任何活动，你会看到"No events found in the file."；如果无法读取文件，则会显示"Import failed. Check the file contents."。

:::info
导入会在小组中创建真实的活动，效果与负责人亲自输入的一样。如需导入一个会持续更新的日历，请改为让大家使用[订阅链接](./curated-calendar.md#sharing-your-calendar)，只导入一次即可。
:::

### 从日历中移除活动 {#removing-an-event-from-the-calendar}

点击日历上的某个活动，然后点击 **Remove from Calendar**。这只会将该活动从本日历中移除——活动本身仍保留在其小组中。如果该活动是因为整个小组被添加而出现在日历上，移除操作会将该小组的所有活动都从本日历中移除（活动仍保留在小组中）。若要永久删除某个活动，请从[小组日历](../groups/group-calendar.md)中将其删除。

:::tip
将小组关联到日历，是自动汇总活动的有效方式。当小组负责人将活动添加到其[小组](../groups/creating-groups.md)中时，该活动便会自动汇入你的全教会日历，无需你额外操作。
:::

:::info
如果你希望创建一个从教会中多个小组汇集活动的单一日历，请参阅[精选日历](./curated-calendar.md)，了解更简便的做法。
:::

## 添加和编辑活动 {#adding-and-editing-events}

在日历详情页面点击 **New Event** 即可添加活动；若要修改某个活动，请点击日历上的该活动，然后点击 **Edit**。**New Event** / **Edit Event** 表单包含以下字段：

- **Group**——活动所属的小组。可选择常规小组；服事团队不在列表中。如果你的教会设有[活动模板](./rooms-resources.md#event-templates)，则会出现 **Template** 选择框：选择一个模板即可填充 **Title**、**Description**、**Rooms** 和 **Resources**，并根据模板的时长设置 **End**（请先设置 **Start**；全天活动会忽略时长）。选择 **(no template)** 则保持表单不变。
- **Title**（标题）
- **Event photo**（活动照片）——点击 **Add Photo**（或空白照片框）选择或上传图片，图片会被裁剪为宽幅 16:9 比例。点击 **Change Photo** 可替换照片，点击 **Remove Photo** 可将其移除。该照片会显示在你网站上活动页面的顶部，并在日历组件显示 **Upcoming events**（即将举行的活动）时作为其卡片图片（参见[在网站上显示活动](#showing-events-on-your-website)）。
- **Description**（说明）——显示在你网站上的活动页面中。支持粗体文字、列表和链接。
- **Location**（地点）——可选。当活动不在你预订的房间中举行时，在此填写其地点，例如"City Park, shelter 3"。它会显示在日历上的活动对话框中、网站活动页面的 **Where** 下，以及日历订阅源和活动的日历文件中。
- **Start** 和 **End**（开始和结束）、**Repeats**（重复）以及 **Visibility**（可见性）——**Public**（公开）或 **Private**（私密）。
- **All day**（全天）——对于没有固定时间的活动，请开启此选项。**Start** 和 **End** 会变为日期选择器，活动会从第一天的开始持续到最后一天的结束。
- **Tags**（标签）——以逗号分隔的标签，例如 `youth, students`。网站上的日历组件可以设置为仅显示带有特定标签的活动。这与活动报名设置中显示的 **Tags** 字段相同。
- **Who can view notes**（谁可以查看备注）和 **Who can post notes**（谁可以发布备注）——决定谁可以阅读和添加活动备注（参见[活动备注](#event-notes)）。可选择 **Staff only**（仅工作人员，默认值）、**Group leaders**（小组负责人，即该活动所属小组的负责人）或 **Group members**（小组成员，即该活动所属小组的全体成员，包括负责人）。
- **Rooms**（房间）和 **Resources**（资源）——为活动预留场地和设备。每个列表只显示启用状态的房间或资源，并按其类别标题分组；房间会在名称下方显示其座位数和说明（例如*Seats 120 · Projector and piano*）。根据需要勾选即可。对于教会拥有多件的资源，列表下方会出现 **Quantity**（数量）输入框，并附有类似*3 available*的提示；请输入活动所需的数量（不得超过你拥有的数量）。选定房间或资源后，你还可以添加 **Setup (min before)**（准备时间，分钟，活动前）和 **Teardown (min after)**（收拾时间，分钟，活动后），或开启 **Custom reservation window**（自定义预留时段）——参见[预订房间或资源](./availability.md#booking-a-room-or-resource)。保存前，如有与其他预订或封锁时段冲突的情况，会出现警告。若要设置房间和资源，请参见[房间、资源与排期](./rooms-resources.md)。
- **Reminders**（提醒）——展开此部分，可在活动前发送提醒。参见[活动提醒](./event-reminders.md)。

新建活动时，**Group**、**Title**、**Start** 和 **End** 为必填项，且结束时间必须晚于开始时间。点击 **Save** 保存。若要删除活动，请在编辑器中打开该活动并点击 **Delete**（删除重复活动时，系统会要求你确认是否删除整个系列）。

通过 B1 应用中的 **Request an Event**（申请活动）提交的活动没有小组。当你编辑这类活动时（例如从 [Approvals](./approvals.md)进入），**Group** 会显示 **(no group)**，你可以在不选择小组的情况下保存，如果该活动确实属于某个小组，也可以选择一个小组。

### 重复活动 {#repeating-events}

勾选 **Repeats** 即可让活动重复出现。请先设置 **Start**，因为重复选项是基于开始日期的。重复设置字段会出现在 **Tags** 下方：

- **Interval**（间隔）和 **Frequency**（频率）——重复的频率：每 *n* 个 **Day**（天）、**Week**（周）或 **Month**（月）。例如，设为 2 并选择 **Week**，即每两周一次。
- 每周——星期按钮（**S M T W T F S**）。开始日期所在的星期会自动选中；你可以点击其他星期以添加。
- 每月——**On** 下拉框提供 **Monthly on day** *N*（每月同一日期）或 **Monthly on the** *second Tuesday*（每月同一星期几，根据开始日期计算）。
- **Ends**（结束）——**Never**（永不结束）、**On** 某个 **End Date**（结束日期），或 **After** 若干次 **Occurrences**（发生次数）之后结束。

日历会显示系列中的每个日期，并且会在每个日期检查房间和资源预订是否冲突。如需之后更改或移除某一个日期，请参见[更改重复活动的某一天](#changing-one-date-of-a-recurring-event)。

### 复制活动 {#duplicating-an-event}

若要无需重新输入即可创建一个类似的活动，请在日历上点击该活动，然后点击 **Duplicate**。随即会打开一个 **New Event** 表单，内容复制自原活动：

- 标题末尾会加上"(Copy)"。
- 开始和结束时间会移到你点击的日期。对于重复活动，这指的是你点击的那次发生，而不是系列的第一个日期。
- 说明、照片、地点、小组、**All day**、可见性、标签以及备注设置都会被复制。
- 相同的房间和资源会被选中，并保留其数量、准备和收拾时间（如有）以及自定义预留时段。

副本不会重复，也不包含提醒或报名设置。请根据需要修改后点击 **Save**。副本的房间和资源预订均为新申请，因此需要审批的预订会像其他预订一样进入 [Approvals](./approvals.md)。如果你关闭表单而不保存，则不会保存任何内容。



### 更改重复活动的某一天 {#changing-one-date-of-a-recurring-event}

在日历上点击重复活动的某一天，然后点击 **Edit**，保存或删除时会询问要更改哪些日期：

- **Just this date**（仅此日期）——仅限你点击的那一天。保存时，该日期将成为一个带有你所做更改的独立一次性活动，其余系列保持不变。删除时，仅移除该日期，该系列为此日期预订的房间和资源随之释放，其他活动即可预订它们，并且[可用性日历](./availability.md)也不再将其显示为已占用。
- **This and all following dates**（此日期及之后所有日期）——该系列在你点击日期的前一天结束。保存时，你的更改将从该日期起开始一个新系列；删除时，移除剩余的所有日期。
- **All dates**（所有日期）——整个系列，与以前相同。

表单显示的是系列的第一个日期，但 **Just this date** 和 **This and all following dates** 会将你的时间更改应用到你点击的那一天。被拆分出来的日期会保留系列的房间和资源，并获得自己的预订，且不会复制系列的提醒。如果你在未选择日期的情况下打开重复活动（例如从 **Approvals** 进入），B1 则会改为要求你确认，因为保存时将更新该系列中的每一个日期。

### 活动备注 {#event-notes}

每个活动都有自己的备注讨论串，用于计划和跟进。在日历详情页面点击某个活动；对话框会显示该活动的详细信息（如有地点，也会显示 **Location**）、其提醒，以及下方的 **Notes**，并附有 **Edit**、**Duplicate**、**Share**、**Manage Registrations** 和 **Remove from Calendar** 按钮。输入备注并发布，即可将其添加到讨论串中。

拥有编辑内容或管理日历权限的工作人员始终可以阅读和发布活动备注。活动上的 **Who can view notes** 和 **Who can post notes** 设置则决定该活动所属小组的负责人或成员是否也能阅读和发布。

### 在网站上显示活动 {#showing-events-on-your-website}

若要在你的网站上展示日历，请在页面中添加一个 **Calendar** 组件，并选择此日历。该组件可以显示月历或即将举行的活动卡片网格，并且可以限定为仅显示带有某个标签的活动。访客点击某个活动即可打开其专属的活动页面。参见[使用 Calendar 组件](../website/page-editor.md#using-the-calendar-element)。

## 开启活动报名 {#enabling-event-registration}

你可以为任何日历活动开启报名，使成员能够通过 B1 网站或移动应用报名。

1. 在日历上点击一个已有活动（如尚未创建，请先创建），然后点击 **Manage Registrations**。活动的报名页面会打开。（在 **Registrations** 页面上点击 **Turn on registration** 按钮，会带你进入日历以选择活动。）
2. 点击 **Edit settings**，然后在 **Registration Settings** 卡片中开启 **Enable Registration**。
3. 配置报名设置：
   - **Capacity**（名额，可选）——设置报名人数上限。留空则不限名额。
   - **Registration Opens**（报名开始）——报名开放的日期和时间。
   - **Registration Closes**（报名截止）——报名结束的日期和时间。
   - **Tags**（标签）——以逗号分隔的标签（例如"youth, retreat, vbs"），便于对可报名的活动进行分类。
   - **Registration Questions**（报名问题）——可选择附加一个[表单](../forms/creating-forms.md)，使报名人在报名时回答额外的问题（如饮食限制、T 恤尺码、紧急联系人等）。选择 **None** 则跳过问题。
   - **Enable Waitlist**（开启候补名单）——当活动名额已满时，允许更多报名人加入候补名单，而不是被拒之门外。参见[付费报名](./paid-registrations.md#waitlist)。
   - **Members can cancel their own registration**（成员可取消自己的报名）——默认开启。如果希望成员需联系教会才能取消，请将其关闭。
   - **Allow pay later (cash or check)**（允许稍后付款（现金或支票））——允许成员现在报名付费活动，并在现场付款。参见[付款和取消选项](./paid-registrations.md#payment-and-cancellation-options)。
   - **Confirmation Message**（确认信息）——可选的纯文本，会添加到报名确认邮件中，例如路线说明或需携带的物品。
4. 点击 **Save Settings**。

:::tip
需要再次设置相同的活动？点击设置卡片顶部的 **Copy setup from another event**（从其他活动复制设置），即可从较早的活动中复制名额、候补名单、标签、问题、参与者类型、附加选项和折扣码。参见[从其他活动复制设置](./paid-registrations.md#copying-setup-from-another-event)。
:::

对于付费活动，同一设置页面还允许你定义有价格的 **Attendee Types**（参与者类型）、可选的 **Selections**（附加选项）以及 **Discount Codes**（折扣码），付款通过教会的奉献服务提供商收取。完整操作说明请参阅[付费报名](./paid-registrations.md)。

开启报名后，成员在 [B1.church 或 B1 应用中](../../b1-church/events/registering.md)查看活动时，将看到 **Register for this Event** 按钮。如果你附加了表单，报名人在报名过程中会看到 **Questions** 步骤，其回答将与报名信息一并保存。

:::info
报名问题仅适用于**未**标记为受限（Restricted）的表单。受限表单在报名过程中会被自动跳过而不会显示，因此在为活动附加问题时，请使用未受限的表单。
:::

### 分享活动链接 {#sharing-an-event-link}

要邀请不在你教会数据库中的人，可分享活动自己的页面。在日历上点击该活动，然后点击 **Share**，或点击活动报名页面上的 **Share**。对话框会显示活动链接和二维码：点击复制图标即可复制链接，或点击 **Download PNG** 将二维码保存下来，用于传单或幻灯片。任何拥有该链接的人都可以查看活动、将其添加到自己的日历中；若已开启报名，还可以仅凭姓名和电子邮件以访客身份报名。

**私密（Private）**活动不会显示在你的网站日历上，但在开启报名后仍可分享。没有报名的私密活动没有公开页面，因此也没有 **Share** 按钮。

在 B1 应用中，小组日历上的活动都有一个 **Share** 链接，点击后会打开手机的分享面板，并附上相同的链接。

### 管理报名 {#managing-registrations}

在跳转菜单中，选择 **Calendars > Registrations**，即可查看所有已开启报名的活动以及每个活动的报名满额情况。然后点击某个活动，即可管理其报名名单：添加参与者、按状态或类型筛选、查看回答、导出 CSV，以及取消、恢复、递补或删除报名。查看名单需要 **View Registrations** 权限，修改报名则需要 **Edit Registrations** 权限。完整操作说明请参阅[管理报名](./managing-registrations.md)，有关付款和退款请参阅[付费报名](./paid-registrations.md)。

:::tip
利用报名页面上的名额进度条，可以监控各活动报名的满额速度。当活动达到或超过名额时，进度条会变为红色。
:::

## 后续步骤 {#next-steps}

- [精选日历](./curated-calendar.md)——创建一个汇集多个小组活动的日历
- [管理报名](./managing-registrations.md)——管理名单：添加参与者、筛选、导出、取消、恢复和递补
- [付费报名](./paid-registrations.md)——参与者类型、附加选项、折扣码、付款和候补名单
- [活动提醒](./event-reminders.md)——在活动前提醒小组成员或报名人
- [活动报名指南](../guides/event-registration.md)——设置活动报名的分步指南
- [日历概览](./index.md)——返回日历概览
