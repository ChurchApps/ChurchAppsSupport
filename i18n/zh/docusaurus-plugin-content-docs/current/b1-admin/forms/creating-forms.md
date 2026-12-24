---
title: "创建表单"
description: "在 B1 Admin 中创建自定义表单，用于活动报名、调查问卷和访客卡，然后通过链接、二维码或打印进行分享。"
---

# 创建表单

<div class="article-intro">

创建自定义表单，以收集您会众的信息。您可以为活动报名、调查问卷、访客卡、会员申请等创建表单。表单可以关联到您数据库中的人员记录，也可以作为拥有独立公开网址的独立页面使用。

</div>

## 培训视频

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>开始之前</h4>

- 对于**人员**表单（关联到人员记录），您需要先在数据库中添加[人员](../people/adding-people.md)。
- 对于需要收取**付款**的表单，您必须先[为在线奉献配置 Stripe](../donations/online-giving-setup.md)。

</div>

## 创建新表单

1. 打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（B1 Admin 左上角的搜索栏），展开 **People**，然后点击 **Forms**。
2. 点击 **Add Form**。
3. 为您的表单输入 **name**（名称）。
4. 从 **Associate With** 下拉菜单中选择表单类型（辅助文字为“People forms are filled in from a person's record. Choose Stand Alone to get a shareable link.”，即“人员表单由人员记录填写。如需可分享的链接，请选择 Stand Alone”）：
   - **People** — 将提交内容与您数据库中的[人员记录](../people/adding-people.md)相关联。人员表单由人员的记录填写，因此不会生成可分享的链接。
   - **Stand Alone** — 创建一个独立的表单，拥有自己的公开网址，非常适合外部报名。只有 Stand Alone 表单才提供[页眉照片](#adding-a-header-photo)、[二维码](#sharing-a-form-with-a-qr-code)、[关联群组](#linking-a-form-to-a-group)以及**根据提交内容创建人员记录**选项。
5. 对于 Stand Alone 表单，您可以现在或稍后填写其余的[属性](#configuring-form-properties)。
6. 点击 **Save** 创建表单。

您的新表单会出现在列表中。点击它即可开始添加问题。

## 打印空白表单 {#printing-a-blank-form}

需要纸质副本进行发放吗？例如在迎宾台使用的访客卡，或供没有网络的人手写填写的表单？请在表单主列表中点击表单旁边的 **Print**，打开 **Print Form** 预览，然后点击 **Print**。空白字段会以下划线或复选框的形式打印出来，方便人们手写填写：**Text Area** 问题打印为一个方框，**Yes/No** 问题打印为 **Yes** 和 **No** 复选框，**Multiple Choice** 每个选项打印为一个圆圈标记，**Checkbox** 每个选项打印为一个方框。必填问题会标有星号，**Payment** 问题不会出现在纸质副本上，因为这类问题只能在线支付。页面顶部会显示您教会的标志（如果您上传过，则为[网站 > 外观](../website/appearance.md)中的 **Light Background Logo**），下方是教会名称，再下方是表单名称。没有其他打印选项 — 只能打印整个表单或不打印。

## 使用二维码分享表单 {#sharing-a-form-with-a-qr-code}

Stand Alone 表单在主表单列表中旁边有一个 **QR Code** 链接（已归档的表单没有此链接）。点击它即可打开该表单公开网址的二维码，网址会显示在二维码下方。点击 **Download PNG** 可将二维码保存为图片，便于印在周报上或在幻灯片中展示。扫描二维码的人会在手机上打开该表单。

如需在您自行托管于 B1 之外的网站中显示 Stand Alone 表单，请打开该表单，点击 **Embed code**，然后按照[在您自己的网站上嵌入 B1](../website/embedding.md)中的步骤操作。

## 添加问题 {#adding-questions}

1. 打开您的表单，进入 **Questions** 标签页。
2. 点击 **Add Question**。
3. 选择 **Field Type**（字段类型）：
   - **Heading** — 章节标题，用于将长表单分成若干部分（请参阅[添加章节标题](#adding-section-headings)）
   - **Textbox** — 用于简短的文字回答
   - **Whole Number** 和 **Decimal** — 用于数字
   - **Date** — 用于选择日期
   - **Yes/No** — 用于是或否的回答
   - **Email** — 用于电子邮件地址
   - **Phone Number** — 用于输入电话号码
   - **Text Area** — 用于较长的回答
   - **Multiple Choice** — 用于从多个选项中选择一个
   - **Checkbox** — 用于勾选任意数量的选项
   - **Payment** — 用于收取付款
   - **File Upload** — 用于上传文件或照片，例如驾照（请参阅[收集文件](#collecting-files)）。仅在您的教会已连接自有存储空间后才会列出。
4. 输入问题的 **Title**（标题），并可选填 **Description**（说明）。说明会在人们填写表单时显示在问题下方，因此可用于提供提示，例如“请填写需要我们注意的任何过敏信息。”说明最多可包含 255 个字符，并支持 Markdown：`**粗体**`、`*斜体*`、列表以及链接，例如 `[our policy](https://example.com)`。
5. 为您所选的类型填写额外字段：
   - 对于文本、数字、日期、电子邮件和电话问题，可选填 **Placeholder**（占位文字），它会在空白框中显示示例文字。
   - 对于 **Multiple Choice** 和 **Checkbox**，请在 **Choices** 下添加每个选项：输入 **Value**（保存的内容）和 **Text**（人们看到的内容），然后点击添加按钮。点击删除图标即可移除某个选项。选项按列出的顺序显示：使用某一行上的上下箭头可移动该行；当选项达到两个或以上时，您也可以点击列表顶部的 **Sort A–Z**，按文字字母顺序排列（数字按数值顺序排列，因此 2 会排在 10 之前）。新的顺序会随问题一起保存。
   - 对于 **Payment**，请选择资金的 **Fund**（基金）和 **Amount**（金额）。勾选 **Let the respondent choose the amount** 可将该金额设为建议值，填写表单的人可以更改；如果他们输入 0，则表单会在不付款的情况下提交。
6. 如果该字段为必填项，请勾选 **Require an answer for this question**。（付款问题没有此选项。）
7. 点击 **Save**。
8. 重复上述步骤以添加更多问题。

**Questions** 标签页会列出每个问题，并显示其类型以及是否为必填。点击问题标题即可编辑，或在问题表单中点击 **Delete** 并确认即可删除。使用某一行上的 **Move up** 和 **Move down** 箭头可更改问题在表单中出现的顺序。

如需添加与现有问题类似的问题，请点击该问题所在行上的复制图标（**Duplicate question**）。副本会保留相同的类型、说明和选项，放在原问题的正下方，标题后会附加“(copy)”，并会打开以便您进行编辑。

:::warning
**Payment** 字段类型需要配置 Stripe。如果您尚未设置在线奉献，请先参阅[在线奉献设置](../donations/online-giving-setup.md)，再添加付款字段。未登录即在表单中付款的人员，必须先勾选 **I'm not a robot** 验证，才能接受其银行卡付款。
:::

### 仅在适用时显示问题 {#conditional-questions}

为了让表单简短一些，您可以只在对方给出特定答案后才显示某个问题。例如，只有在"您的孩子有过敏吗？"回答为 **Yes**（是）时，才询问"过敏原是什么？"。

1. 先放置用于决定显示与否的问题。只有列表中位于前面的问题才能用作条件。
2. 点击需要隐藏、直到需要时才显示的问题标题（或添加一个新问题）。
3. 在 **Condition**（条件）下，选择前面的问题。**Heading**（标题）、**Payment**（付款）和 **File Upload**（文件上传）类问题不能被选为条件。
4. 在 **Answer**（答案）下，选择应使该问题显示的答案。对于 **Yes/No**、**Multiple Choice**（多项选择）和 **Checkbox**（复选框）类问题，您可以选择某个特定答案，也可以保持为任意答案。对于其他类型（例如文本框），只要录入了任何内容，该问题便会显示。
5. 点击 **Save**。

条件可以相互叠加：一个本身带有条件的问题，可以决定之后某个问题是否显示。如果某个问题被隐藏，所有依赖它的问题也会一并隐藏。

### 收集文件 {#collecting-files}

**File Upload** 问题允许填写表单的人附加一个 **PDF**、**JPG** 或 **PNG** 文件，大小不超过 10 MB，例如驾照的副本，或志愿者申请时所需的儿童工作证明。此功能仅在您的教会已在[设置 > 文件存储](../settings/church-settings.md#file-storage)中连接了自有的 **Google Drive**、**Dropbox** 或 **OneDrive** 时才可用；连接存储后，**File Upload** 类型才会出现在 **Field Type** 列表中。文件会被私密地保存在该存储中，绝不会公开分享。未登录的访客也可以上传，但需要先通过表单已有的 **I'm not a robot** 验证。点击 **Submit** 后，按钮会显示加载动画并变为 **Submitting…**，每个 File Upload 问题都会显示上传进度条，直到其文件上传完成为止。

在提交记录表格和单条提交记录中，回答会以链接形式显示文件名。负责管理表单的工作人员可以点击该链接打开文件：使用 Dropbox 或 OneDrive 时，会通过一个短期有效的链接打开；使用 Google Drive 时，会在 Drive 中打开，因此请使用连接存储的 Google 账户登录（或使用已与其共享 **B1 Files** 文件夹的账户）。CSV 导出会显示文件名，并且 **File Upload** 问题不会出现在[打印的表单](#printing-a-blank-form)上。文件会一直保存在您的存储中，直到提交记录被删除。如果您的教会之后断开了存储连接，人们在提交包含 File Upload 问题的表单时，会看到“File uploads are not available for this form right now.”（此表单目前无法上传文件。）的提示。

### 添加章节标题 {#adding-section-headings}

选择 **Heading** 字段类型，可将长表单分成若干章节，例如“联系信息”或“医疗详情”。输入标题的 **Title**，并可选填 **Description**，用于说明该章节的填写指引。标题不能设置占位文字，也不能设为必填。

在表单上，标题会以章节标题的形式显示，其说明位于标题下方；在[打印的表单](#printing-a-blank-form)上，它会打印为一行带下划线的标题。标题本身不收集回答，因此不会出现在提交记录表格、汇总或 CSV 导出中。

## 管理表单成员 {#managing-form-members}

Stand Alone 表单有一个 **Form Members** 标签页，用于授予特定人员访问该表单的权限。

1. 打开您的表单，进入 **Form Members** 标签页。
2. 在 **Add Person** 中搜索某人，然后点击其姓名旁边的添加图标。新成员默认为 **View Only**。
3. 在 **Permission** 列中点击您想要的角色：
   - **Admin** — 可以编辑表单并查看所有提交内容。
   - **View Only** — 可以查看提交内容，但无法编辑表单。
4. 对于每次有人提交表单时都应收到电子邮件的人员，请开启 **Email Notification**。

如需将某人移出表单成员，请点击其所在行上的 **Remove** 并确认。关于表单成员与全教会范围的 **Form Admin** 和 **Edit Forms** 权限有何区别，以及各自可以看到什么，请阅读[表单访问与权限](./form-access.md)。

## 将表单关联到群组 {#linking-a-form-to-a-group}

您可以将任意 Stand Alone 表单关联到某个群组 — 例如为小组设置的代祷请求表单，或为青年旅行设置的医疗授权书：

1. 打开该表单，然后点击 **Edit Form**（或点击表单列表中该表单旁边的 **Edit**）。
2. 在 **Linked group** 下选择群组，或将其保留为 **None**。
3. 点击 **Save**。

关联表单后：

- **群组成员**在 B1.church 上该群组的页面中，会在 **Forms** 分区看到此表单（表单开放期间可见），并有一个 **Fill out** 按钮用于打开表单（请参阅[群组详情](../../b1-church/groups/group-details.md#linked-forms)）。
- **群组负责人**还可以看到已关闭的表单，并可以阅读每份提交的回答内容并将其打印出来（单份提交或 **Print all**）。负责人只能查看回答 — 除非他们同时也是[表单成员](#managing-form-members)，否则无法编辑表单。
- **在 B1 Admin 中**，群组页面会显示 **Linked forms** 分区，列出每个关联表单及其 **Open** 或 **Closed** 状态。该分区对群组负责人以及可以管理表单的人员可见。请参阅[群组成员](../groups/group-members.md#linked-forms)。

当表单超出其可用时间范围时，表单即为关闭状态。已归档的表单不会显示在群组页面上。

### 自动将提交者添加到群组 {#automatically-adding-submitters-to-a-group}

将表单关联到群组本身并不会自动将任何人加入群组。如需将每位提交者都添加到已关联群组的名单中，请在表单设置中同时勾选 **Create a person record from submissions**，然后点击 **Save**。

每当有人提交表单时，匹配到的或新创建的人员都会被添加到该群组中（已是群组成员的人员会被跳过）。这对于营会报名表之类的用途很有帮助，可以自动建立营会的名单群组。

### 发送后续电子邮件 {#sending-a-follow-up-email}

勾选 **Create a person record from submissions** 后，您还可以向每位提交表单的人发送电子邮件。在表单设置中填写 **Follow-up Email Subject**（后续邮件主题）和 **Follow-up Email Body**（后续邮件正文）。两者都可以使用 `{firstName}` 和 `{churchName}` 标记。只有当两个字段都已填写时，才会发送该邮件。

在正文中添加 `{answers}` 标记，即可包含对方所提交内容的副本：一个表格，列出每个问题及其回答。是/否问题会显示 **Yes** 或 **No**，多项选择和复选框的回答会显示人们看到的选项文字，标题和留空的问题会被跳过。`{answers}` 仅适用于正文；在主题中它会被忽略。

:::info
只有在您的教会获准发送群组电子邮件后，后续邮件才会发出，并且会计入您教会的每日邮件限额。请参阅[为您的教会开启群组电子邮件](../groups/group-members.md#turning-on-group-email-for-your-church)。
:::

## 复制表单 {#duplicating-a-form}

如需将某个表单用作新表单的起点，请在表单列表中点击该表单旁边的 **Duplicate** 并确认。系统会显示 **Form duplicated** 消息，B1 会创建该表单的完整副本（包括所有问题），您可以随后重命名并独立编辑。

:::tip
复制功能非常适合每年报名问题保持不变的定期活动。复制去年的表单，更新名称和日期，即可直接使用。
:::

## 配置表单属性 {#configuring-form-properties}

您可以随时更新表单的名称和设置：打开表单并点击页面左侧的 **Edit Form**，或点击表单列表中该表单旁边的 **Edit**。表单页面的左侧会显示表单类型（**People** 或 **Stand Alone**），对于 Stand Alone 表单，还会显示其为 **Public**（公开）还是 **Restricted**（受限），以及您可以与任何人分享的唯一**公开网址**。

**Edit Form** 设置包括：

- **Form Name** -- 在 B1 Admin 中以及表单顶部显示的名称。
- **Description** *（Stand Alone）* -- 在公开表单页面上显示于问题上方的文字，可用于在人们开始填写前说明表单的用途。它支持 Markdown，因此您可以使用 `**粗体**`、`*斜体*`、列表和链接。格式会在公开表单页面、B1 Admin 中的表单页面以及打印的表单上显示。纯文本及换行的显示效果与以前相同。
- **Header Photo** *（Stand Alone）* -- 请参阅[添加页眉照片](#adding-a-header-photo)。
- **Form Access** *（Stand Alone）* -- **Public** 允许任何拥有链接的人填写表单；**Restricted** 要求人们先登录您教会的网站才能打开表单。请参阅[谁可以填写表单](./form-access.md#who-can-fill-in-a-form)。
- **Set Form Availability Timeframe** *（Stand Alone）* -- 选择 **Yes**，并设置 **Availability Start Date** 和 **Availability End Date**，即可仅在这些日期之间接受提交（结束日期包含在内）。超出此范围时，表单即为关闭状态，但管理表单的人员仍可提交。
- **Thank You Message** -- 人们提交后看到的内容（见下文）。
- **Display Mode** -- **Standard** 会在一页上显示所有问题；**Conversational (one question at a time)** 则会逐个显示问题。
- **Create a person record from submissions** *（Stand Alone）*、**Linked group** 以及后续电子邮件字段 -- 请参阅[将表单关联到群组](#linking-a-form-to-a-group)和[发送后续电子邮件](#sending-a-follow-up-email)。

点击 **Save** 保存更改。如需永久删除表单，请在表单设置中点击 **Delete** 并确认；如果只想保留表单并将其从列表中隐藏，请改为[归档](./index.md#what-you-can-do)该表单。

### 添加页眉照片 {#adding-a-header-photo}

Stand Alone 表单可以在表单顶部显示**页眉照片（Header Photo）**。在表单详细信息中，点击照片框或 **Add Photo**，然后选择或上传图片（图片会被裁剪为 16:9 的比例）。点击 **Save**。照片会显示在表单名称下方、说明上方，出现在表单的公开网址页面上，以及使用网站 **Form** 元素嵌入该表单的任何位置。使用 **Change Photo** 可替换照片，使用 **Remove** 可将其移除。

使用 **Thank You Message** 字段可设置人们提交表单后看到的内容，包括在表单的公开网址页面上。如果留空，人们会看到“Thank you for submitting the form!”（感谢您提交表单！）。关于会员打开公开或受限表单时看到的内容，以及其过往提交记录的显示位置，请参阅[填写表单](../../b1-church/getting-started/filling-out-forms.md)和[我的表单](../../b1-church/getting-started/my-forms.md)。

:::tip
Stand Alone 表单非常适合活动报名。可以通过电子邮件、社交媒体分享公开网址，或将表单直接嵌入您的教会网站。
:::

:::info
如需在您的 B1 网站上嵌入表单，请进入网站编辑器，添加新分区，然后选择 **Form** 元素。接着选择您想要显示的表单。有关编辑网站的详细信息，请参阅[管理页面](../website/managing-pages.md)。
:::
