---
title: "添加人员"
description: "在 B1 Admin 中将一位成员添加到教会数据库，填写其详细信息，并将家庭成员关联为家庭，以便用于签到和报表。"
---

# 添加人员

<div class="article-intro">

People 模块是 B1 Admin 的基础，也就是你教会的成员数据库。其他所有功能（小组、考勤、奉献、表单）都与人员档案相关联。本指南将逐步说明如何将某人添加到数据库、编辑其详细信息，以及将家庭成员关联为家庭。

</div>

## 培训视频

<YouTube id="GtsczJ8JPio" title="Adding People and Households in B1" next="Importing Your People Database in B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>开始之前</h4>

- 你需要一个拥有管理人员权限的 B1 Admin 账户。如果你不确定自己的访问级别，请参阅[角色与权限](roles-permissions.md)。
- 如果你要添加的人数超过少量，建议改用 [CSV 导入](importing-data.md)工具。

</div>

## 添加人员

1. 进入 B1.church Admin 仪表板。
2. 打开[快速菜单](../introduction.md#getting-around-with-the-jump-menu)（位于左上角的搜索栏），展开 **People**，然后点击 **People**。
3. 点击页面标题中的 **Add Person** 按钮。页面会向下滚动到目录下方的 **Add a New Person** 表单。
4. 填写该人员的 **First Name** 和 **Last Name**（两者均为必填）。可选填写 **Title**、**Email** 和 **Mobile Phone**，然后点击 **Add**（或按 **Enter**）。

B1 会为该人员创建一个新家庭，并以其姓氏命名。

随后会打开该人员的档案页面，方便你继续补充更多详细信息。

:::tip
如果你是从其他教会管理系统迁移，可以使用[导入数据](importing-data.md)功能，从 CSV 文件导入整个通讯录，这比逐一添加要快得多。
:::

### 重复项提醒 {#duplicate-warnings}

在 **Add a New Person** 表单中输入电子邮件地址时，B1 会在保存前检查是否有重复项。如果该电子邮件地址（或者在使用完整的编辑表单创建人员时，其电话号码，或姓名加出生日期的组合）与数据库中已有的人员相符，则会在保存新记录之前弹出 **Possible Duplicate** 对话框。对话框会列出每个匹配的人员及其电子邮件、电话和出生日期，方便你进行比对。

- 点击某个匹配项旁边的 **Use Existing**，即可使用该人员的现有记录，而不再新建。
- 点击 **Create Anyway**，即使发现了可能的匹配项，仍然添加新人员。

此检查仅在创建全新人员时进行，编辑现有记录时不会触发。它只能防止产生新的重复记录，并不会合并已经存在的两条记录。若要查找并合并已经重复的记录，请使用人员页面中的[可能的重复项](./searching-people.md#possible-duplicates)功能。

## 编辑详细信息 {#editing-details}

1. 在该人员的档案页面，点击左侧 **Household** 部分下方的 **Edit** 按钮。
2. 在 **Personal Details** 表单中填写更多信息，例如 **Title**（可从列表中选择 Mr、Mrs、Miss、Ms、Dr、Prof、Rev 或 Pastor，也可以自行输入，最多 10 个字符）、中间名、昵称、**Name Tag Notes**（会打印在签到名牌上，并以警示标签的形式显示在档案中）、**Donor Number**、会籍状态（**Visitor**、**Guest**、**Regular Attendee**、**Member**、**Staff**、**Inactive** 或 **Deceased**）、性别、婚姻状况、出生日期和结婚纪念日、所属校区、地址、带分机号的电话号码，以及（针对儿童和学生）年级和学校。勾选 **Hide me from the member directory**，可将该人员排除在[打印版通讯录](./print-directory.md)和应用内的成员通讯录之外。勾选 **Disable private messages**，可阻止该人员在 B1 应用中发起或接收新的一对一私人消息；他们仍可参与小组对话，现有的私人对话不受影响，且只有员工可以更改此设置。该设置与全教会范围内的[私人消息最低年龄](../settings/mobile-app.md)设置协同生效。任何[自定义字段](../settings/custom-fields.md)会按照你教会的自定义包所指定的位置显示（从旧的 Custom Fields 页面迁移过来的字段位于表单底部）。
3. 点击 **Save** 保存个人信息，或点击 **Cancel** 关闭表单而不保存。

如果你修改了与他人共享同一家庭的成员的地址或家庭电话，B1 会询问是否将新值应用于整个家庭。对话框标题会根据更改的内容显示为 **Update Address**、**Update Home Phone** 或 **Update Address and Home Phone**。点击 **Yes** 可将其复制给家庭中的所有人，点击 **No** 则只更改该人员。你未修改的电话号码会保持原样，因此编辑其他字段时不会改变其格式。档案中所有电话号码都会以统一的样式显示：美国号码显示为 (555) 123-4567，其他号码则显示国家代码，后接一个空格。如果你的教会在[地区设置](../settings/church-settings.md#region-date-and-phone-format)中使用 **Local (as typed)** 电话格式，则号码会完全按照存储时的样子显示。

表单还包含 **Delete** 按钮（用于删除该人员），以及仅对 **Domain Admins** 显示的 **Data Management** 部分，用于导出或匿名化该人员数据（参见[数据安全](../settings/data-security.md#using-the-data-management-tools)）。

档案左侧显示该人员的照片、姓名、年龄、性别、婚姻状况、校区、会籍状态、联系方式、任何[自定义字段](../settings/custom-fields.md)的值，以及其所属家庭。姓名下方的标签会显示该人员是否 **Has login**（拥有 B1 账户）、是否 **Hidden from directory**（在通讯录中隐藏）、是否 **Opted out of texts**（已退订短信）、是否 **Private messages off**（已关闭私人消息），或是否带有名牌备注。**Opted out of texts** 表示该人员曾回复 STOP 退订教会发送的短信；这与在通讯录中隐藏该人员是两回事，只有该人员回复 START 才会取消此状态。如果发送到该人员当前邮箱的最后一封邮件被退回，其电子邮件旁会出现一个小警告图标；将鼠标悬停其上即可读到“The last email to this address bounced.”（只有有权查看或编辑人员的员工才能看到此图标。）在家庭区域中，会籍状态为 **Inactive** 或 **Deceased** 的成员，其状态会显示在照片下方。在家庭上方，**Added** 显示记录的创建日期（仅适用于 2026 年 10 月下旬之后添加的人员）。点击照片即可更换。家庭下方是 **Edit**、**Email** 和 **Text** 按钮（见下文），以及其他几个操作：**Workflow**（将该人员添加到[工作流](../serving/workflows.md)）、**Merge**（参见[合并重复记录](#merging-duplicate-records)）、**Export**（导出其详细信息和表单回答的 CSV 文件），以及 **Export Data**（B1 所保存的关于其全部信息的 JSON 副本）。关于这两种导出方式，请参阅[导出单个人员的记录](./exporting-data.md#exporting-one-persons-record)。如果该人员属于某个家庭，则会显示 **Pickup** 部分，列出被允许在[签到](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people)时接走儿童的人员。

档案的其余部分会针对每类相关信息显示摘要：

- **Attendance**——显示该人员最近几周中哪些周有到场，以及其最近的几次到访。点击 **All years** 可查看其完整的到访记录，包括校区、礼拜、礼拜时间、小组，以及显示自助签到机签到时间的 **Checked In** 列（若到访记录没有自助签到机签到，则显示为短横线）。通过自助签到机或自助签到方式产生的到访记录还可能显示 **Checked In By**、**Checked Out** 和 **Picked Up By**（参见[签到详情](../attendance/recording-attendance.md#check-in-details)）。点击 **Print** 即可打印（打印件顶部居中显示你教会的标志和名称，其下方为该人员的姓名）。如需查看全教会范围的趋势，而非某个人的历史记录，请参阅[追踪考勤](../attendance/tracking-attendance.md)。
- **Donations**——显示今年的奉献，包括对不可抵税基金的奉献。点击 **All years** 查看其完整的[奉献历史](../donations/person-giving.md)，或点击 **Log a gift** 记录一笔新奉献。员工也可以代该人员奉献，并在此视图中管理其定期奉献和付款方式；参见[人员记录上的奉献](../donations/person-giving.md)。如果你的教会开启了[奉献隐私](../settings/church-settings.md#giving-privacy)，金额会保持隐藏，直到你点击 **Show giving**。
- **Groups**——列出该人员的[小组成员资格](../groups/group-members.md)（点击每个小组名称可打开[该小组的页面](../groups/group-page.md)），并在有记录时显示 **Joined** 以及其加入每个小组的日期。
- **Notes**——显示关于该人员的近期备注（牧养关怀、跟进事项等）。点击 **All notes** 可阅读和添加备注。每条备注都会显示撰写人以及发布的日期和时间。要为备注设置格式，请在备注框中选中文字，然后从弹出的小菜单中选择 **Bold**、**Italic**、**Bulleted list** 或 **Numbered list**（或按 **Ctrl+B** / **Ctrl+I**，Mac 上为 **Cmd**）；备注发布后会显示所设置的格式。删除备注前会要求你确认，因为此操作无法撤销。若要一次查看所有人的近期备注，请使用[备注](./notes.md)页面。
- **Delivery problems**——列出该人员最近失败的电子邮件、短信和应用通知，包括 **Date**、**Channel**（**Email**、**Email bounced**、**Marked as spam**、**Text** 或 **App notification**）、消息发送的 **Address**，以及 **Error**。消息内容永远不会显示。此部分仅对有编辑人员权限的员工可见，并且只有在发生失败时才会出现。请参阅下方的[发送失败](#delivery-problems)。
- **Documents**——保存在该人员记录中的私密文件和链接，例如洗礼证明。请参阅下方的[文档](#documents)。
- **Forms**——列出该人员的表单以及每份表单是否已提交（请参阅下方的[使用表单](#working-with-forms)）。
- **Requests & registrations**——列出该人员的房间和资源[活动申请](../calendars/approvals.md)（包括所申请的房间或资源，以及 **Pending**、**Approved** 或 **Rejected** 状态；如果你是 Messaging 管理员，被驳回的申请还会显示员工驳回时给出的理由，例如 *Rejected: Fellowship Hall is being painted*），以及其[活动报名](../calendars/paid-registrations.md)（包括报名人数，以及 **Registered**、**Pending**、**Waitlisted** 或 **Cancelled** 状态），按最新的排在前面。默认显示最近五条；点击 **All requests** 查看完整列表。如果你可以使用[审批](../calendars/approvals.md)页面，就能看到活动申请；如果你可以查看报名，就能看到报名记录。两者都没有权限时，此部分会被隐藏。
- **Tasks**——该人员相关的三条最新[任务](../serving/tasks.md)，包括已打开和已关闭的任务，以及[工作流](../serving/workflows.md)卡片。每一行显示任务的打开日期、任务标题（点击即可打开任务）、指派对象、工作流卡片的 **Workflow** 标签，以及 **Open** 或 **Closed** 状态。若任务数量更多，会显示“showing latest 3”；点击 **All tasks** 可查看该人员的所有任务。此部分仅对具有 Tasks 查看权限的员工可见。

打开其中任何一个完整视图后，点击页面顶部带有该人员姓名的 **Back to** 链接，即可返回档案页面。

## 将人员添加到工作流

有权编辑人员的员工会在人员档案的家庭下方看到 **Workflow** 链接。点击它即可打开 **Add to Workflow** 对话框，从 **Workflows** 列表中选择一个工作流（仅列出处于活动状态的工作流，内置的指派确认工作流除外），然后点击 **Add**。系统会在该工作流的看板上为此人员创建一张卡片，并在对话框中确认。若要一次添加多人，请在 People 页面中选中他们，然后使用 **Actions > Add to Workflow**；参见[批量编辑](./bulk-editing.md#add-to-workflow)。工作流本身在 **Serving** 下设置；参见[工作流](../serving/workflows.md)。

## 合并重复记录 {#merging-duplicate-records}

如果同一个人有两条记录，请从你要保留的那条记录中进行合并。（若要在整个通讯录中查找重复项，请改用 People 页面上的[可能的重复项](./searching-people.md#possible-duplicates)。）

1. 打开你要**保留**的记录，然后点击家庭下方的 **Merge**（你需要有编辑人员的权限）。页面上方会打开一个 **Find person to merge** 面板。
2. 输入另一个人的姓名并搜索，然后点击要删除的那条记录旁边的 **merge**。
3. 合并对话框会询问 *Merge `<this person>` with `<other person>`?*。如果两条记录在某些字段上不一致（例如电子邮件、电话、地址、出生日期、照片、家庭等），对话框会在 *Please resolve field conflicts:* 下列出该字段及两个值。请为每个冲突字段选择要保留的值；在每个冲突都有选择之前，你无法继续。
4. 点击 **Confirm**。处理期间按钮会显示 **Merging...**，完成后 B1 会将你返回 People 页面。

被删除记录中的所有内容都会转移到你保留的那条记录上：另一条记录的家庭成员会加入当前家庭，小组成员资格会被添加（两条记录都属于的小组只保留一次），考勤、奉献、表单提交、备注、文档以及[自定义字段](../settings/custom-fields.md)的值都会随之转移，而被删除的记录则会被移除。你无法合并掉自己的记录。若要取消合并，请点击面板上的 **Close**。

## 给人员发送电子邮件 {#emailing-a-person}

如果该人员的档案中有电子邮件地址，则档案左侧家庭下方的 **Edit** 旁会出现 **Email** 按钮。

1. 在该人员的档案中点击 **Email**。
2. 随即打开以该人员姓名为标题的 **Email** 对话框，其中 **Sending to** 处显示该人员的地址。
3. 可选择从 **Load Template (optional)** 中加载已保存的模板。
4. 输入 **Subject** 并撰写邮件内容。
5. 点击 **Send Email**。

如果你想改用自己的邮件程序撰写，请点击 **Open in my email app**。

:::info
通过 B1 发送邮件与小组邮件使用相同的审批和每日限额。如果你的教会尚未获得批准，对话框会要求你申请审核，在此期间你仍可点击 **Open in my email app**。参见[为你的教会开启小组邮件](../groups/group-members.md#turning-on-group-email-for-your-church)。没有编辑小组成员权限的用户点击 **Email** 时，会直接跳转到其邮件程序。
:::

## 给人员发送短信

如果你的教会已连接[短信服务提供商](../settings/church-settings.md#texting)，你有发送短信的权限，并且该人员有手机号码，则会在 **Email** 旁边出现 **Text** 按钮。点击它，输入 **Message**，然后点击 **Send**。对话框会显示短信将发送到的号码。有关短信功能的运作方式，请参阅[给小组成员发送短信](../groups/group-members.md#texting-group-members)。

### 短信提醒 {#text-reminders}

任务、活动和服务提醒只会发送给开启了短信功能的人员。在相同的短信服务提供商、权限和手机号码条件下，该人员的档案会在其手机号码下方显示 **Text reminders**，状态为 **On** 或 **Off**。点击 **Turn on** 即可开始向其发送提醒短信，点击 **Turn off** 则停止。这与该人员在自己的[通知偏好设置](../../b1-church/getting-started/notification-preferences.md)中的 **Text messages** 开关相同，因此你们双方中的任何一方都可以更改。曾回复 STOP 退订教会短信的人员，即使开启了 **Text reminders**，也不会收到提醒短信；其档案会显示 **Opted out of texts**，直到其回复 START 为止。

## 发送失败 {#delivery-problems}

当发送给某人的电子邮件、短信或应用通知失败时，B1 会将其记录下来。有编辑人员权限的员工会在该人员的档案中看到 **Delivery problems** 部分，其中按从新到旧的顺序列出最近的 25 次失败。可借此发现拼写错误的电子邮件地址、无法接收短信的号码，或被退回的地址，然后使用 **Edit** 修正联系方式。应用通知不会显示地址，因为它只是一个设备代码。

若没有任何发送失败，此部分会被隐藏。

## 文档 {#documents}

人员档案中的 **Documents** 部分保存着该人员的私密文件和链接，例如洗礼证明、入会课程记录，或背景调查的链接。有权查看人员的员工可以查看列表并下载文件。上传、添加链接和删除则需要编辑人员的权限。

**上传文件：**

1. 在该人员的档案中找到 **Documents**，然后点击 **Upload**。
2. 选择文件，然后点击 **Upload**。

**添加链接：**

1. 点击 **Add link**。
2. 输入 **Name** 和 **Web address**（必须以 `http://` 或 `https://` 开头）。
3. 点击 **Add link**。

每个文件会显示其 **Name**、**Size** 以及 **Added** 日期，并提供 **Download** 操作；链接则显示 **Open**。点击 **Delete** 即可删除文件或链接（系统会要求你确认，且此操作无法撤销）。列表下方的一行文字会显示每位人员 100 MB 限额的使用量。

:::info
人员文档属于私密内容。它们始终保存在 ChurchApps 的存储空间中，即使你的教会使用了自己的[文件存储](../settings/church-settings.md)服务商也是如此；每次下载所使用的链接在几分钟后便会失效。当你从**数据管理**中导出该人员的数据时，其文档和链接也会一并包含在内。
:::

## 使用表单 {#working-with-forms}

你可以直接在人员档案中填写自定义表单。这些是用户自定义的表单，你可以按照[创建表单](../forms/creating-forms.md)指南进行创建。

1. 在该人员的档案中找到 **Forms** 部分。其中列出了每份表单，并显示其是 **Submitted**（已提交）还是 **Not submitted**（未提交）。
2. 点击表单名称即可打开（或点击 **All forms** 查看完整列表）。
3. 点击表单上的**编辑图标**（铅笔），填写详细信息，然后点击 **Save**。

表单提交后，点击其旁边的**打印图标**即可打印该人员填写的答案。如果该人员只提交过一次某份表单，则表单会在答案上方显示 **Submitted** 以及提交日期。

如果某份提交的表单被错误地归到了另一个人名下，请点击其旁边的 **Change person** 图标（两个箭头），将其移给他人或取消关联。参见[更改提交表单所属的人员](../forms/managing-submissions.md#changing-the-person-on-a-submission)。

:::info
关联到人员档案的表单使用 **People** 表单类型。如果你需要独立表单（例如活动报名），请参阅表单指南中的 [Stand Alone form 选项](../forms/creating-forms.md)。
:::

:::tip
如果你只需要为人员记录一两项额外信息，例如一个日期、一个数字或一个是/否的答案，请使用[自定义字段](../settings/custom-fields.md)而不是表单。自定义字段填写更快，并且可以直接在高级搜索中进行搜索。
:::

## 管理家庭 {#managing-households}

家庭功能可以让你将家庭成员关联在一起。这对于[签到](../attendance/check-in.md)特别有用，因为家长可以一次为所有孩子签到。

1. 在人员档案中，点击左侧 **Household** 标题旁的 **Edit**。
2. 家庭编辑器随即打开。为当前人员选择**家庭角色**（例如 Head、Spouse、Child、Other）。
3. 点击 **Add** 图标以添加另一位家庭成员。
4. 在 **Add Household Member** 下，在搜索框中输入该人员的姓名，然后按 **Enter** 或点击搜索图标。（在你输入之前，会显示一个简短的 **Recent people** 列表——即你在任何人员搜索中最近选择过的人员，然后是 B1 中最新添加的人员。）
5. 当该人员出现在结果中时，点击其姓名或旁边的添加图标。搜索框会保持打开并显示相同的结果，因此你可以通过一次姓氏搜索添加多位家庭成员。已在家庭中的人员不会出现在结果中。
6. 为每位新成员选择家庭角色，然后点击 **Save** 完成家庭设置。在你点击 **Save** 之前，任何内容都不会被保存。

如果该人员尚未在 B1 中，请改为点击搜索下方的 **Add New Person**。对话框除了要求填写姓名、称谓、电子邮件和手机号码外，还会要求填写其 **Household Role**（Head、Spouse、Child 或 Other）。新人员会以该角色被创建并加入此家庭；点击 **Save** 即可完成。

:::info 家庭角色的作用
具有**户主**或**配偶**角色的人，可以代表具有**子女**角色的家庭成员在 B1 应用中行事：回复他们的[服事请求](../../b1-church/plans/viewing-plans.md#your-childs-schedule)、设置他们的不可服事日期，并查看他们的任务。他们还会收到子女的服事请求和提醒。当子女的出生日期显示其已满 18 岁时，此项权限即告终止；对于出生日期显示未满 18 岁的户主或配偶，此项权限从不适用。如果家长看不到子女，或某人不应拥有此权限，请检查家庭角色。
:::
