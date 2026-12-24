---
title: "移动应用设置"
description: "在 B1 Admin 中为 B1.church 会员应用配置导航标签页、主屏幕图块、登录提示、活动申请说明、应用颜色、推送通知以及会员目录隐私设置。"
---

# 移动应用设置

<div class="article-intro">

移动应用设置页面可让您配置会员在 **B1.church 移动端体验（PWA）** 中看到的导航标签页。您可以控制哪些标签页可见、它们链接到哪里，以及它们的显示方式。

</div>

## 培训视频

<YouTube id="7x2CQG_pH6o" title="Customizing Your Church's Member App in B1" next="Connecting Integrations in B1" nextUrl="/docs/b1-admin/integrations" />

:::info
此处配置的标签页会出现在 B1 应用中，会员可以将其[安装为渐进式 Web 应用（PWA）](../../b1-church/getting-started/installing-pwa.md)。请将您教会的安装页面 — `https://yourchurchname.b1.church/mobile/install` — 分享给会员；该页面会引导他们在设备上安装应用，无需从 App Store 或 Google Play 下载。成员门户页面顶部的 **Install link** 框会为您提供此链接和二维码（请参阅[分享安装链接](#sharing-the-install-link)）。
:::

<div class="prereqs">
<h4>开始之前</h4>

- **导航**和**推送通知**需要 **Edit Content** 权限；**App Theme**、**Member portal** 和 **B1 CheckIn** 需要 **Edit Church Settings** 权限；**Labels** 需要 **Edit Attendance** 权限。如果您没有相应权限，请参阅[角色与权限](./roles-permissions.md)。
- 请先配置您的[教会设置](./church-settings.md)，包括教会名称和品牌形象

</div>

## 访问导航设置

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（位于左上角的搜索栏），然后展开 **Mobile**。
2. 点击 **Navigation**（`/mobile/navigation`）。您需要 **Edit Content** 权限才能看到此页面。如果您拥有该权限，直接打开 `/mobile` 会进入此页面；否则会进入 **App Theme** 页面。
3. **App Tabs** 列表会按顺序显示您当前的标签页。每一行显示标签页的图标或照片、名称、表示可见性的徽章，以及它打开的内容：对于 **External URL** 标签页显示网址，对于其他类型的标签页显示类型，对于文件夹则显示 **Folder · 3 tabs**（其中包含的标签页数量）。文件夹内的标签页会缩进显示在文件夹之下。列表上方的提示会提醒您，前三个标签页显示在手机底部的标签栏中，其余的则位于 **More** 之下。

移动菜单中还包括 **App Theme**、**Member portal**、**B1 CheckIn**、**Labels** 和 **Push Notifications**。App Theme 和 Member portal 将在下文介绍；有关安排推送通知的内容，请参阅[推送通知](#push-notifications)。**B1 CheckIn** 包含自助终端设置：二维码访客登记、家长在选择要办理签到的人员之前看到的[签到公告](../attendance/check-in.md#check-in-announcement)，以及自助终端主题。请参阅[签到](../attendance/check-in.md)。

## 添加新标签页 {#adding-a-new-tab}

1. 点击页面顶部的 **Add Tab** 按钮。
2. 填写标签页详细信息：
   - **Tab Name** -- 显示在标签页上的名称（例如“Sermons”或“Give”）。
   - **Icon** -- 点击 **Tab Name** 框末尾的图标按钮（标有 **Change**），打开图标选择器并选择一个图标。新标签页默认使用链接图标；如果您愿意，可以选择其他图标。
   - **Image**（图片）-- 点击 **Select Image**（或 **Change Image**）为标签页添加照片。选择照片时会裁切为 16:9，并以最大 1280 × 720 像素保存，因此请选用至少同样大小的图片，并使文字和标志远离边缘。带有照片的标签页会在应用的主屏幕上显示为照片图块 -- 请参阅[主屏幕图块](#home-screen-tiles)。如需移除照片，请点击 **Remove Image** 并保存；此时该标签页会显示为普通标签页，而不再是主屏幕图块。
   - **Tab Type** -- **Bible**、**Live Stream**、**Verse of the Day**、**Sermons**、**Check-in**、**Donation**、**Member Directory**、**My Groups**、**Volunteer Opportunities**、**Serving Plans**、**Songs**、**Registrations**、**Requests**、**External URL**、**Internal Page** 或 **Folder**。**Songs** 会打开一个可搜索的列表，其中包含您曲库中的所有歌曲（来自 **Serving > Songs**）；点击某首歌曲会显示其歌词和和弦、文件及音频，与计划打开后的视图相同（会员看到的内容请参阅[曲库](/docs/b1-church/plans/songs)）。**Registrations** 会打开会员的活动报名记录；**Requests** 会打开“我的申请”页面，会员可以在此申请活动并查看过往申请的状态。对于这些标签页，请将可见性设置为 Logged-in Users 或 Members & Staff，因为它们需要会员已登录。对于 **Songs**，可以选择 Serving Team Members 或 Specific Groups（例如您的敬拜团队），以限制可查看曲库的人员。
   - **URL** -- 仅在 **External URL** 标签页中显示：标签页打开的网页地址。
   - **Page** -- 仅在 **Internal Page** 标签页中显示：从您网站的页面中选择一个。
   - **导航短标签（可选）** -- 用于手机标签栏和电脑页眉的较短名称，最多 24 个字符，适用于会被截断的长**标签名称**（例如，将“My Small Groups”简写为“Groups”）。输入框会以手机标签的宽度显示预览。应用中的 **More** 页面以及屏幕阅读器仍使用完整的**标签名称**。此选项适用于内置标签类型和文件夹，但不适用于 **External URL**、**Internal Page** 或 **Verse of the Day** 标签，也不适用于文件夹内的标签。
   - **Parent tab** -- 将标签页放入某个 **Folder** 标签页中，或保留为 **None (top level)**。请参阅[这些标签页的显示位置](#where-these-tabs-appear)。
   - **Visibility** -- 谁可以看到此标签页：**Everyone (including anonymous)**、**Logged-in Users**、**Members & Staff**、**Staff Only**、**Serving Team Members**，或 **Specific Groups...**（然后在 **Select Groups:** 下勾选相应的群组）。对于 **Member Directory** 标签页，此设置仅控制谁能看到该标签页本身；谁可以打开通讯录，由成员门户页面上的 **Show in Directory** 设置决定（请参阅[会员目录与消息设置](#member-directory--messaging-settings)）。
3. 点击 **Save Tab** 将标签页添加到您的应用中（保存过程中按钮会显示为 **Saving...**），或点击 **Cancel** 放弃更改。从文件夹中移入或移出的标签页，会排在其新列表的末尾。

## 编辑现有标签页

1. 点击 **App Tabs** 列表中某个标签页上的编辑（铅笔）图标。
2. 更新标签页的名称、图标、图片、类型或可见性设置。
3. 点击 **Save Tab** 应用更改。如需删除该标签页，请点击表单底部的 **Delete Tab** 并确认。删除文件夹，或将文件夹的 **Tab Type** 更改为其他类型，都会将其中的标签页移回顶层。

## 调整标签页顺序

您可以更改标签页在移动应用中的显示顺序。在每个标签页上使用 **Move Up** 和 **Move Down** 箭头即可重新排列。文件夹内的标签页只会在该文件夹内移动。本页面显示的顺序与会员在应用中看到的顺序一致。

:::info
某些标签页会在特定条件满足时自动出现 — 例如，当直播开始时，Live Stream 标签页可能会自动显示。手动添加的标签页可让您完全掌控会员随时能看到的内容。
:::

:::tip
请保持标签页数量在可管理的范围内。对大多数教会而言，三到五个标签页较为合适。标签页过多可能会让会员感到导航混乱。
:::

## App Theme {#app-theme}

**Mobile > App Theme**（`/mobile/theme`）用于设置 B1 应用、成员门户和签到自助终端所使用的颜色。您需要 **Edit Church Settings** 权限。

1. 展开 **Light Mode** 或 **Dark Mode**。
2. 对于每种颜色——**Background**、**Surface**、**Primary**、**Primary Contrast**（主色按钮和页眉上的文字）、**Secondary**，以及**Text Color**——点击色块选择颜色，或在 **Hex** 框中输入。下方的 **Preview** 会显示一个页眉、一张带有次要文字的卡片、一个按钮（旁边是 **Disabled** 按钮），以及应用标签栏中显示的 **Selected tab**。如果某种颜色与其背景对比度不足（低于 4.5:1），预览上方会提示该颜色名称，例如 *Adjust Text Color or its background to reach a text contrast ratio of 4.5 to 1.* 应用本身也会在保存的颜色与背景过于难以辨认时，自动替换为易读的颜色（白色、黑色或较深、较浅的色调）。
3. 点击 **Save**。

点击 **Reset to Defaults** 可将表单恢复为标准颜色，然后点击 **Save** 保存。B1 Admin 自身的 **Custom** 主题也会使用浅色模式下的 **Primary** 颜色 — 请参阅[管理您的个人资料](../profile/managing-profile.md)。B1 Checkin 自助终端始终使用 **Light Mode** 颜色 — 请参阅[自助终端显示](../../b1-checkin/getting-started/kiosk-display.md#colors)。

如需在这些颜色之外进一步设计会员应用的样式，请展开 **App CSS**，输入 CSS，然后点击**保存**。它仅在会员应用内生效，不会影响您的网站或签到自助终端。您网站的 **Custom CSS**（位于 **Website > Appearance** 下）不会在应用中生效，因此应用样式应在此处设置。每条规则都应以 `.mobileAppRoot` 开头（例如 `.mobileAppRoot h1 { font-family: Georgia, serif; }`）。清空输入框并点击**保存**即可移除样式。**Reset to Defaults** 不会清除该内容。

若要在会员应用中运行您自己的脚本，请展开 **App JavaScript**（应用 JavaScript）。在您更改此框并点击 **Save** 之前，它会显示您网站的 **Custom HTML**（自定义 HTML）（位于 **Website > Appearance** 下），应用也会一如既往地运行它。更改此框并点击 **Save** 后，应用将只运行此框中的内容，不再运行网站的 Custom HTML，因此两者可能会有所不同。请使用与 Custom HTML 相同的格式，将代码放在 `<script>` 标签内。脚本只会在会员应用中运行，不会在您的网站上运行。将此框保存为空，表示应用中不运行任何脚本。影响应用界面的脚本，取决于这些界面的构建方式，而这些方式可能会随应用改进而变化，因此请将脚本编写为在元素缺失时不执行任何操作。

## 分享安装链接 {#sharing-the-install-link}

**Member portal** 页面（`/mobile/b1-mobile`）顶部有一个 **Install link** 框，其中包含您教会应用的安装页面链接。会员可以在手机上打开该链接以获取应用。

1. 在跳转菜单中，展开 **Mobile** 并点击 **Member portal**。
2. 在顶部的 **Install link** 框中，您可以点击链接自行打开安装页面，或点击 **Copy** 复制链接（按钮会短暂显示为 **Copied**），然后将其粘贴到电子邮件、短信或社交媒体帖子中。
3. 点击 **QR Code** 显示该链接的二维码。点击 **Download PNG** 可将其保存为图片，或点击二维码下方的复制图标复制链接。完成后点击 **Close**。

扫描二维码的人会进入您教会应用的安装页面。

:::tip
可以在礼拜前后将二维码放在周报或幻灯片上，方便人们当场安装应用。
:::

## 会员目录与消息设置 {#member-directory--messaging-settings}

移动端同一部分中的 **Member portal** 项目（`/mobile/b1-mobile`，标题为 **Portal settings**）包含管理 B1.church 体验中会员目录和私人消息的设置。您需要 **Edit Church Settings** 权限。更改以下任何设置后，请点击页面底部的 **Save**：

- **Directory Approval Group** -- 负责在会员目录更新以及[账户删除请求](../profile/account-deletion.md)生效前进行审核的群组。
- **Show in Directory** -- 谁可以打开会员目录以及谁会被列入其中：**Admins Only**、**Members and Above**（默认）、**Regular Attendees and Above** 或 **Visitors and Above**。会员身份状态低于您所选级别的人员，将无法看到会员目录，也不会出现在其中。选择 **Admins Only** 时，除拥有 People &gt; View 权限的工作人员外，其他人都无法打开会员目录（仅“工作人员”身份状态本身不足以获得此权限）；拥有该权限的人员始终可以打开会员目录并查看所有人，不受此设置影响。访客始终不会被列入，因为任何在线自行注册的人员最初都是访客。
- **Directory Opens To**（通讯录默认显示）-- 通讯录首先列出 **People**（人员，默认）还是 **Households**（住户）。会员可以在两者之间切换。
- **Visibility Preference** -- 为尚未选择自身设置的会员设定全教会的默认值。**Address**、**Phone Number** 和 **Email** 各自拥有一个下拉菜单（默认均为 **Members**），可选的五个级别与所有可见性设置处相同：
  - **Everyone** -- 对任何人可见，包括匿名访客
  - **Members** -- 仅对拥有会员或工作人员记录的人员可见
  - **Groups Only** -- 仅对与该人员同属一个群组的人员以及工作人员可见
  - **My Group Leaders and Staff** -- 仅对该人员所属群组的负责人以及工作人员可见
  - **Staff Only** -- 仅对工作人员（会员身份状态为“工作人员”或拥有 People &gt; View 权限的人员）以及该人员本人可见

  这些级别中的“工作人员”是指会员身份状态为“工作人员”或拥有 People &gt; View 权限的任何人。群组变动会立即生效：加入某个群组或被任命为群组负责人的人，无需退出再重新登录，即可看到该群组成员中与 **Groups Only** 或 **My Group Leaders and Staff** 相对应的详细信息。

  会员可以在 B1.church PWA 中其个人资料的 **Privacy** 标签页中，为自己的记录覆盖这些默认设置 — 请参阅[编辑您的个人资料](/docs/b1-church/getting-started/me-page)。
- **Minimum Age for Private Messages** -- 一项儿童安全控制。当任一方的出生日期显示其年龄低于此设置时，B1 将不会开启**新的**私人消息对话（若档案中没有出生日期，则以家庭角色作为备用依据）。未满该年龄的人员在会员目录中仍然完全可见 — 仅直接消息被阻止，并且是**双向**阻止，对所有人（包括工作人员）均适用。群组对话以及向儿童的家长发送消息仍然可用。可选项为 Off、13、16 或 18；默认值为 **18**。已存在的对话不受影响。如需为任何年龄的某个特定人员阻止私人消息，请改为在其[个人详细信息](../people/adding-people.md#editing-details)表单中勾选 **Disable private messages**；即使此设置为 Off，该方式仍然有效。

:::tip
由于最低年龄检查依赖出生日期，请确保您会众中儿童的出生日期已填写。此设置与[签到安全控制](../attendance/checkin-safety.md)属于同一类儿童安全功能。
:::

### 主屏幕登录提示 {#home-screen-sign-in-prompt}

访客在未登录的情况下打开应用的[主屏幕](/docs/b1-church/getting-started/navigating#home)时，会看到一段简短的提示 — 默认内容为 *“Sign in to see your groups, giving, and more.”*（登录即可查看您的小组、奉献等内容），旁边附有一个 **Sign In** 按钮。同一成员门户页面（`/mobile/b1-mobile`）上的 **Home screen sign-in prompt** 设置可让您更改此提示：

- **Show sign-in prompt on the app home screen** -- 关闭此选项可从主屏幕隐藏该提示和 **Sign In** 按钮。访客仍可通过应用菜单登录。
- **Sign-in prompt text** -- 将默认文字替换为您自己的信息（最多 150 个字符）。留空则使用默认文字。当提示被关闭时，此文本框会被禁用。

点击 **Save** 应用设置。**Saved** 消息会确认更改已保存。保存后会刷新应用的缓存设置，因此更改会在主屏幕下次加载时生效。

### 活动申请说明 {#event-request-instructions}

会员打开应用中的 **Request an Event**（请参阅[申请活动与场地](../../b1-church/events/requesting-events.md)）时，页面顶部会显示一段简短说明。默认内容为 *“Staff will approve each room and item.”*（工作人员将审批每个场地和物品）。成员门户页面（`/mobile/b1-mobile`）上的 **Event request page** 设置可让您将其替换：

- **Event request instructions** -- 您自定义的文字（最多 1,000 个字符），将替代默认内容显示。可用于预订指南、所需的提前通知时间，或会员提交申请即表示同意的条款。留空则保留默认句子。

点击 **Save** 应用设置。申请本身将在[日历审批](../calendars/approvals.md)中进行审核。

### 主屏幕图块 {#home-screen-tiles}

带有照片的标签页（请参阅[添加新标签页](#adding-a-new-tab)下的 **Image**）会在应用的[主屏幕](/docs/b1-church/getting-started/navigating#home)上以照片图块的形式显示，位于以您教会名称为标题的区域中。如果您为“每日经文”（Verse of the Day）标签页添加了照片，它也会包含在内。带照片的标签页同时也会显示在标签栏中。

在手机上，网格布局以及文件夹内的照片标签页会显示完整的 16:9 照片，与 B1 Admin 中的预览相同。滚动布局使用略窄的图块，因此左右两侧会略微裁剪。以列表形式显示的标签页，会使用照片中部裁切出的一张小方形缩略图。

同一成员门户页面（`/mobile/b1-mobile`）上的 **Home screen tiles** 设置可控制这些图块的排版方式。请选择一个 **Layout**：

- **Grid** -- 每行两个图块（默认）。当图块数量为奇数时，第一个图块会横跨整行宽度。
- **Scrolling row** -- 一行图块，会员可左右滑动浏览。
- **Scrolling (automatic)** -- 与上述左右滑动的行相同，但会自动移动，大约每四秒前进一个图块，最后一个之后会回到第一个继续循环。当会员触摸、悬停在该行上或通过键盘切换到该行时会暂停，并在几秒后恢复。在设置了减少动态效果的设备上，该行保持静止，其行为与 **Scrolling row** 相同。
- **List** -- 列表形式，每个标签页名称旁边都有一张小照片缩略图。
- **Grid and list** -- 前三个带照片的标签页以网格显示，第一个图块横跨整行宽度；接下来的三个则以列表形式显示在其下方，每个名称旁有一张小缩略图。若标签页超过三个，则区域标题中会出现 **All** 链接，点击后会打开应用的 **More** 页面，列出所有标签页。
- **Scrolling (automatic) and list** -- 上述自动滚动行中包含所有带照片的标签页，前三个同样会列在其下方；若超过三个，同样会显示 **All** 链接。

在两种滚动布局中，当图块数量超过屏幕可容纳的数量时，图块下方会出现一排圆点，每个图块对应一个圆点，当前图块的圆点会被填充。会员可以点击圆点直接跳转到对应的图块。

点击 **Save** 应用设置。

### 主屏幕分区 {#home-screen-sections}

已登录的会员始终可以在[我的页面](/docs/b1-church/getting-started/me-page)上看到自己的出勤记录和已提交的表单。同一成员门户页面（`/mobile/b1-mobile`）上的 **Home screen sections** 开关也可以将这些内容显示在主屏幕上：

- **Show My Attendance on Home** -- 添加 **My Attendance** 分区，显示会员在过去 90 天内的出席次数、最近两次到访记录，以及可进入其完整出勤列表的 **History** 链接。
- **Show My Forms on Home** -- 添加 **My Forms** 分区，显示会员最近两次的表单提交记录，以及 **All forms** 链接。

这两项默认均为关闭。仅当会员已登录且至少有一条记录可显示时，该分区才会出现。

- **Show News on Home** -- 在问候语正下方添加 **News** 分区，以照片卡片横排的形式显示您最新的五篇已发布[博客文章](../website/blog.md)，卡片会自动滚动。点击卡片可在应用内打开完整文章；**All news** 链接会列出您最近的文章（会员视角请参阅[新闻](/docs/b1-church/content/news)）。开启后，**Only these categories** 可让您勾选一个或多个博客分类（例如 *Announcements* 和 *Events*），使其中只显示这些分类的文章；选择 **All posts** 可清除勾选并显示所有文章。无论是否登录，所有打开应用的人都能看到新闻，因为博客文章在您的网站上是公开的。此选项默认关闭，并且仅当至少有一篇已发布的文章时才会显示。

### 每日经文 {#verse-of-the-day}

开启 **Show the Verse of the Day over a picture on Home**，可在应用的[主屏幕](/docs/b1-church/getting-started/navigating#home)上在经文后显示一张图片，经文以白色文字叠加在图片上。图片每天会根据经文更换。此选项默认关闭，此时经文以纯文本形式显示；它仅在应用设有 **Verse of the Day** 标签时才有效。如果图片无法加载，会员将看到纯文本。

开启 **Add church name to shared Verse of the Day images**，可在用户通过应用或您的网站分享或下载[每日经文](/docs/b1-church/content/verse-of-the-day)图片时，在图片底部加上您教会的名称。此选项默认关闭。

点击 **Save** 应用设置。

## 推送通知 {#push-notifications}

**Mobile > Push Notifications**（`/mobile/notifications`）可向已安装 B1 应用并开启通知的人员发送或预约推送通知。若要发送给所有人，您需要 **Edit Content** 权限；若要发送给某个群组，则需要 **Edit Group Members** 权限。

1. 点击 **Send Notification**。
2. 选择 **Audience**：**Everyone with the app**，或您的某个群组。B1 会显示此次推送将覆盖的人数，以及关闭了推送功能的人数；您自己不会收到自己发送的推送。
3. 输入 **Title**（最多 80 个字符）和 **Message**（最多 240 个字符），并可选填 **Open link or flyer URL**（`https` 地址，或应用内的路径，例如 `/groups`）以及 **Image URL**（`https` 地址）。这些字段与[群组通知](../groups/group-members.md#sending-push-notifications-to-group-members)中的字段相同。字段下方的预览会显示通知的呈现效果。
4. 在 **When** 下，保留 **Send now**，或选择 **Schedule for later** 并在 **Send at** 中选择一个未来的时间。
5. 点击 **Send Notification**（或 **Schedule Notification**）。

页面会列出 **Scheduled** 通知（每条都带有 **Edit**、**Send now** 和 **Cancel** 按钮；编辑时您可以更改文字、链接和时间，但无法更改 **Audience**，此时按钮会显示为 **Save Changes**），以及 **Recent** 通知，并显示其状态，例如 *Sent: 12 of 15*（已发送：15 人中的 12 人）、*Cancelled*（已取消）或 *Missed (the send time passed)*（已错过：发送时间已过）。点击 **Remove** 可将已完成的通知从列表中移除，或点击 **Clear all** 移除所有已发送、失败和已取消的通知。时间会以您教会的[时区](./church-settings.md#time-zone)显示；若教会未设置时区，则以您电脑的时区显示。预约通知的接收人会在发送时重新计算。

如果 B1 在尝试发送时已超过 30 分钟，该通知会被标记为 *Missed* 且不会发送；失败三次的通知会显示 *Failed* 并附上错误信息。将通知从列表中移除不会收回已经收到该通知的人员所收到的内容。当推送没有附带链接时，点击它会对于全教会推送打开应用的通知列表，对于群组推送则打开该群组的页面。在[通知偏好设置](../../b1-church/getting-started/notification-preferences.md)中关闭了 **Church Announcements** 的会员，无论推送是发给所有人还是某个群组，都不会收到这些推送。

## 这些标签页的显示位置 {#where-these-tabs-appear}

您在此配置的标签页，会显示在会员从 `https://yourchurchname.b1.church` 任一页面安装的 **B1.church PWA** 中。您在此页面所做的更改，会在会员下次打开应用时生效。

在手机上，底部标签栏显示 **Home**、最多三个您的标签页，以及 **More**；在电脑上，页眉最多显示五个标签页，视窗宽度允许时可显示更多。设有**导航短标签**的标签页，在两处都会使用该短标签。内置页面（如 Sermons、Giving 或 Groups）会优先占用这些位置，剩余的位置则由 **Internal Page** 标签页填充。**External URL** 和 **Verse of the Day** 标签页永远不会占用这些位置。所有标签页（包括未能显示在标签栏中的）都会列在应用的 **More** 页面上。

放在 **Folder** 标签页中的标签页是例外：它们只会显示在该文件夹自己的页面上，会员点击文件夹即可打开。该页面会将带有图片的每个标签页显示为全宽的照片横幅，没有图片的标签页则列在其下方。如果文件夹中没有会员可以看到的标签页，则该文件夹对该会员隐藏。请参阅[文件夹标签页](../../b1-church/getting-started/navigating.md#folder-tabs)。会员所看到的内容，请参阅[浏览 B1App](../../b1-church/getting-started/navigating.md)。

## 后续步骤

- [教会设置](./church-settings.md) -- 配置您的教会信息和品牌形象
- [角色与权限](./roles-permissions.md) -- 管理团队的访问权限
- [签到](../attendance/check-in.md) -- **B1 CheckIn** 页面：二维码访客登记、签到公告和自助终端主题
- [签到标签](../attendance/labels.md) -- 设计自助终端打印的名牌和取件单
- [申请活动与场地](../../b1-church/events/requesting-events.md) -- 会员在“申请活动”页面上看到的内容
