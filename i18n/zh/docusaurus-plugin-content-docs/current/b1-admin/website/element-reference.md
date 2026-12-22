---
title: "元素参考"
description: "B1 Admin 页面编辑器中的每个元素及其各项设置：布局、文字、媒体、教会数据、奉献、表单、日历和高级嵌入。"
---

# 元素参考

<div class="article-intro">

元素是你拖放到[页面编辑器](./page-editor.md)版块中的构建模块。本页列出了**添加元素**面板中的每个元素，以及其 **Content**（内容）组中的每项设置，让你在填写之前就了解每个字段的作用。**Style**（样式）和 **Animation**（动画）组对大多数元素都相同，将在最后统一说明。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要拥有 **Edit Content**（content.edit）权限才能打开编辑器
- 请先阅读[使用页面编辑器](./page-editor.md)，了解如何添加、选择、移动和设置元素的样式
- 请先在[文件](./files.md)中上传您计划使用的照片和文档；下方的 **Select Photo** 按钮会打开同一个图库。其 **Stock Photos** 标签页还可以搜索免费的 Pexels 照片；在 **Website templates · AI-generated images** 下，还可以找到[网站模板](./site-templates.md)所使用的十二张 AI 生成图片（输入搜索词也可以缩小范围）。选择搜索到的或模板中的照片后，会先打开裁剪工具，方便您先调整取景。

</div>

## 元素设置如何工作 {#how-element-settings-work}

点击元素即可选中它：其上方会出现一个浮动工具栏，其设置会在右侧面板中打开（双击也可以打开设置）。面板包括：

- **可见性**：顶部的开关 -- **Hide on desktop**（在桌面端隐藏）和 **Hide on mobile**（在移动端隐藏），仅在对应的屏幕尺寸下隐藏该元素。
- **Content**（内容）-- 元素自身的字段，下方会按元素逐一列出。
- **Style**（样式）-- 针对该元素的间距、尺寸、边框、颜色和字体覆盖设置（参见[Style 组](#style-group)）。
- **Animation**（动画）-- 元素滚动进入视野时播放的效果（参见[Animation 组](#animation-group)）。
- **Advanced**（高级）-- 一个 **CSS class**（CSS 类）输入框（参见[Advanced 组](#advanced-group)）。

点击面板底部的 **Save**（保存）以保留更改，或点击 **Cancel**（取消）放弃更改。**Delete**（删除）会移除该元素；面板标题中的 **Duplicate**（复制）链接会在其后面创建一个副本。如果面板中有未保存的更改时你点击了另一个元素，编辑器会询问 **Discard changes?**（放弃更改？）——请选择 **Keep editing**（继续编辑）或 **Discard**（放弃）。

标注为"富文本"（rich text）的字段会打开一个格式工具栏，可设置标题、粗体和斜体文字、列表、链接和对齐方式。你在其中输入的所有内容都会以 HTML 形式保存。

:::info
**添加元素**面板将元素分为几个标签页：**Common**（常用，包括布局和内容元素）、**Media**（媒体）、**Church**（教会，即从 B1 其他部分提取数据的元素）和 **Advanced**（高级）。**All**（全部）会显示所有元素；在你至少创建了一个[可复用区块](./blocks.md)后，还会出现 **Blocks**（区块）标签页。下面的标题与这些标签页一一对应。
:::

## Common：布局元素 {#common-layout-elements}

### Row（行） {#row}

将版块分为并排的多列。在每一列中放入其他元素。

- **Common Options**（常用选项）-- **Halves**（两等分）、**Thirds**（三等分）、**Quarters**（四等分）、**Fifths**（五等分）或 **Custom**（自定义）。
- **Custom**（自定义）-- 每列一行的表格。每列的 **Width**（宽度）以页面宽度的十二分之一计（从 **1 - 1/12th** 到 **12 - Full**）。点击 **Add Column**（添加列）或 **Remove**（移除）可更改列数。各列宽度之和必须为 12；当总和为 12 时，表格会以绿色显示 **Total: 12/12**，在此之前该行无法保存。
- **Make all columns the same width**（所有列宽度相同）-- 与 **Custom** 一同显示。勾选后，无论你选择了什么宽度，桌面端的每一列都会绘制为相同宽度，这对于十二分之一无法均分的五列或七列布局很有用。
- **Preview**（预览）-- 一条彩色条，显示最终的列宽。
- **Show Mobile Sizes**（显示移动端尺寸）-- 打开 **Customize Mobile Layout**（自定义移动端布局）表格，可为每列设置 **Mobile Width**（移动端宽度）（默认为 **12 - whole**（整行），因此各列在手机上会纵向堆叠）。移动端宽度之和无需为 12；例如两列都设为 6，则在手机上会并排显示。
- **Show Mobile Order**（显示移动端顺序）-- 打开 **Customize Mobile Order**（自定义移动端顺序）表格，可为每列设置 **Mobile Order**（移动端顺序）位置。例如，即使照片列在桌面端位于右侧，你也可以让它在手机上显示在其文字上方。

更改列数会在页面上添加或删除列；被删除列中的内容也会一并删除。

### Box（盒子） {#box}

一个带样式的容器，用于组合其他元素。将元素放入盒子中。

- **Rounded Corners**（圆角）-- 使盒子的四角变圆。
- **Translucent**（半透明）-- 使盒子背景部分透明，让其后的版块隐约可见。
- 在 **Style** 组中，盒子与版块一样，也有相同的 **Current Colors**（当前颜色）选择器：一个 **Suggested**（推荐）标签页，列出配色方案的组合；以及一个 **Custom**（自定义）标签页，包含 **Background Type**（背景类型）（**Color**（颜色）、**Image**（图片）或 **Youtube Video**（YouTube 视频））、**Heading Color**（标题颜色）、**Text Color**（文字颜色）和 **Link Color**（链接颜色）。使用图片背景时，你还可以点击图片设置其 **Focal Point**（焦点），并设置 **Background Opacity**（背景不透明度）和 **Overlay Color**（叠加颜色）。以上各项的作用，参见[版块样式](./page-editor.md#section-styles)。

### Carousel（轮播） {#carousel}

循环播放一组全宽幻灯片。每张幻灯片都是一个容器：在编辑器中使用轮播下方的圆点切换到某张幻灯片，然后在其中放入元素。

- **Height (px)**（高度（像素））-- 轮播的高度（默认为 250）。
- **Slides**（幻灯片）-- 幻灯片的数量。增加数量会添加空白幻灯片；减少数量则会删除最后几张幻灯片及其内容。
- **Animation**（动画）-- 幻灯片之间使用 **Fade**（淡入淡出）或 **Slide**（滑动）切换。
- **Autoplay**（自动播放）-- 自动切换到下一张。开启后，设置 **Slide Interval (seconds)**（幻灯片间隔（秒））（默认为 4）。

### White Space（留白） {#white-space}

一个空白间隔元素。

- **Height (px)**（高度（像素））-- 间隔的高度（默认为 25）。

## Common：内容元素 {#common-content-elements}

### Text（文字） {#text}

一段带格式的文字。

- **Text Alignment**（文字对齐）-- **Left**（左对齐）、**Center**（居中）或 **Right**（右对齐）。
- 用于编辑内容本身的富文本编辑器。请在此处使用标题样式作为页面标题；[无障碍检查器](./accessibility-checker.md)在检查标题顺序时会查看这些标题。

### Text with Photo（文字与图片） {#text-with-photo}

文字位于图片旁边（或上方、下方）。

- **Select Photo**（选择照片）-- 从图库中选择图片，或上传图片。
- **Photo Label**（图片标签）-- 图片的替代文字，供屏幕阅读器朗读，并在图片无法加载时显示。只要设置了照片，无障碍检查器便会要求填写此项。
- **Photo Position**（图片位置）-- 文字的 **Left**（左侧）、**Right**（右侧）、**Top**（上方）或 **Bottom**（下方）。
- **Text Alignment**（文字对齐）-- **Left**、**Center** 或 **Right**。
- 用于编辑文字的富文本编辑器。

### Card（卡片） {#card}

带标题的卡片，包含图片、文字和可选的链接。

- **Select Photo**（选择照片）和 **Photo Label**（图片标签）-- 卡片的图片及其替代文字。
- **Link URL (optional)**（链接网址（可选））-- 照片和标题所链接到的地址。如果卡片设有链接但没有标题或文字，无障碍检查器会发出警告。
- **Title Alignment**（标题对齐）-- 标题的对齐方式（默认居中）。
- **Title**（标题）-- 卡片标题。
- **Text Alignment**（文字对齐）以及用于编辑卡片正文的富文本编辑器。

### Expandable（可展开） {#expandable}

一个可展开以显示答案的问题，适用于常见问题式的内容。每个问题添加一个 Expandable。

- **Heading Type**（标题类型）-- **Heading**（标题）会将标题显示为带箭头的小标题；**Link**（链接）则将其显示为居中的链接。
- **Title**（标题）-- 访客点击的问题或标签。
- 用于编辑答案的富文本编辑器。
- **Icon Color**（图标颜色）-- 展开箭头的颜色。

### Icon Feature（图标特色） {#icon-feature}

带有图标、简短标题和描述，用于突出事工或特色。

- **Choose Icon**（选择图标）-- 打开图标选择器。
- **Title**（标题）-- 大标题。
- 用于编辑描述的富文本编辑器。
- **Icon Color**（图标颜色）。
- **Icon Size**（图标尺寸）-- **Small**（小）、**Medium**（中）或 **Large**（大）。
- **Text Alignment**（文字对齐）。

### Testimonial（见证） {#testimonial}

一条或多条带有署名的引言。

- **Display Mode**（显示模式）-- **Show All**（全部显示）会列出每条引言；**Rotate**（轮换）每次显示一条，并每隔几秒淡入到下一条（对于已要求设备减少动态效果的访客，它会保持静止）。
- **Quotes**（引言）-- 为每条引言点击 **Add Quote**（添加引言），并填写 **Select Photo**（选择照片）（可选）、**Quote**（引言内容）、**Author**（作者）和 **Role**（角色），例如"Member since 2015"（2015 年起成为会员）。使用垃圾桶图标可删除引言。

### Social Icons（社交图标） {#social-icons}

指向教会社交媒体资料的链接图标。只显示你填写了链接的平台。

- **Facebook**、**Instagram**、**WhatsApp**、**YouTube**、**X**、**TikTok**、**Vimeo**、**Podcast**（播客）-- 每个平台各有一个链接。对于 **WhatsApp**，请使用包含你的号码或小组邀请链接的 `https://wa.me/` 链接。
- **Icon Style**（图标样式）-- **Filled**（实心，白色图标位于彩色圆圈中）或 **Outlined**（空心，带边框的圆圈）。
- **Size**（尺寸）-- **Small**、**Medium** 或 **Large**。
- **Alignment**（对齐）-- **Left**、**Center** 或 **Right**。
- **Color**（颜色）-- 圆圈（实心）或图标和边框（空心）的颜色。

### Countdown（倒计时） {#countdown}

一个倒计时至某个日期或下一次每周礼拜的计时器。

- **Mode**（模式）-- **Weekly Service**（每周礼拜）会按访客的本地时间倒计时至下一次 **Day of Week**（星期）和 **Time**（时间）（默认为周日上午 10:00），然后在礼拜开始约一小时后重新开始计算下一周。**Specific Date**（指定日期）则倒计时至 **Target Date**（目标日期）及时间。
- **Title**（标题）-- 计时器上方的可选标题。
- **Completed Text**（完成文字）-- 时间到达时显示（默认为"Starting now!"（即将开始！））。
- **Show Days**（显示天数）和 **Show Hours**（显示小时）-- 取消勾选可隐藏这些数字方块，只以较小的单位计时。

### Stats（数据） {#stats}

一排带有标签的大号数字。

- **Columns**（列）-- 每行 2、3 或 4 个。
- **Stats**（数据）-- 为每个数字点击 **Add Stat**（添加数据），并填写 **Prefix**（前缀，例如 `$`）、**Value**（数值）、**Suffix**（后缀，例如 `+` 或 `%`）和 **Label**（标签，例如"Members"（会员））。

### Table（表格） {#table}

简单数据的行和列。

- **Rows** 和 **Columns**（行和列）-- 网格大小。输入数字并按 Enter 或点击其他地方即可调整大小；新单元格从空白开始，被删除的单元格会一并删除。
- **First Row is Header**（首行为标题）-- **Yes**（是）会将第一行设置为列标题样式。
- **Text formatting**（文字格式）-- **Yes**（是）允许你设置单元格的格式（粗体、链接、列表）。点击单元格可打开其编辑器，点击 **Done**（完成）即可关闭。**No**（否）则提供纯文本框。
- **Size**（尺寸）-- **Medium**（中）或 **Small**（小）行高。
- 设置下方的单元格网格即为你输入内容的地方。

### Button Link（按钮链接） {#button-link}

一个行动号召按钮。

- **Text**（文字）-- 按钮的标签。如果按钮设有网址但没有文字，无障碍检查器会发出警告。
- **URL**（网址）-- 按钮指向的位置（页面路径，例如 `/visit`，或完整地址）。
- **Variant**（样式）-- **Contained**（实心）、**Outlined**（轮廓）或 **Text only**（仅文字，无背景或边框）。
- **Color**（颜色）-- **Primary**（主要）、**Secondary**（次要）、**Error**（错误）、**Warning**（警告）、**Info**（信息）或 **Success**（成功），取自你的[配色方案语义颜色](./appearance.md#color-palette)。
- **Shape**（形状）-- **Theme default**（主题默认）、**Square**（方形）、**Rounded**（圆角）或 **Pill**（胶囊形）。
- **Alignment**（对齐）-- **Default**（默认）、**Left**（左对齐）、**Center**（居中）或 **Right**（右对齐），相对于所在列。
- **Choose icon**（选择图标）-- 从图标选择器中为按钮添加图标；**No icon**（无图标）可将其移除。
- **Open in new tab**（在新标签页中打开）。
- **Full Width**（全宽）-- 使按钮横跨其所在列。
- **Second button (optional)**（第二个按钮（可选））-- 一个 **Text**（文字）和 **URL**（网址），用于在第一个按钮旁显示第二个按钮，并采用相同的颜色和形状。只要填写其中一项，你还可以为其设置独立的 **Variant**（样式，默认为 **Outlined**（轮廓））、**Choose icon**（选择图标）和 **Open in new tab**（在新标签页中打开）。两项都留空则只显示一个按钮。

## Media（媒体） {#media}

### Image（图片） {#image}

单张图片，可选择添加链接。

- **Select Photo**（选择照片）-- 从图库中选择或上传。
- **Photo Label**（图片标签）-- 替代文字。无障碍检查器要求填写此项。
- **Link URL (optional)**（链接网址（可选））-- 使图片成为链接。
- **Open link in new tab**（在新标签页中打开链接）。
- **Do not resize image**（不调整图片大小）-- 以图片的原始尺寸显示，而不是缩放以适应列宽。
- **Enable Lightbox**（启用灯箱）-- 点击图片会全屏打开。设置了 **Link URL** 时，此项会自动关闭。
- **Image Alignment**（图片对齐）-- **Left**、**Center** 或 **Right**。

### Video（视频） {#video}

嵌入式视频播放器。

- **Type**（类型）-- **YouTube** 或 **Vimeo**。
- **ID** -- 仅视频的 ID，而非整个地址。对于 YouTube，它是 `watch?v=` 之后的部分（例如 `dQw4w9WgXcQ`）；对于 Vimeo，则是 `vimeo.com/` 之后的数字。

### Gallery（图库） {#gallery}

照片网格。

- **Layout**（布局）-- **Grid**（网格，照片保持原有形状）、**Masonry**（瀑布流，错落排列的列式布局）、**Square**（方形，每张照片裁剪为正方形）或 **Wide**（宽幅，每张照片裁剪为宽长方形）。
- **Columns**（列）-- 2、3 或 4。
- **Spacing**（间距）-- **Small**、**Medium** 或 **Large** 的间隙。
- **Photos**（照片）-- 点击 **Add Photo**（添加照片），然后点击 **Select Image**（选择图片）（或粘贴 **Image URL**（图片网址）），并填写 **Alt Text**（替代文字）和可选的 **Caption**（说明文字）。无障碍检查器会标记没有替代文字的图库照片。使用垃圾桶图标可删除照片。

### Location（地点） {#location}

以某个地址为中心的地图。

- **Address**（地址）-- 要进行地理编码并居中显示的地点（例如 `City Hall, New York, NY`）。
- **Label**（标签）-- 地图标记的名称，例如你的教会名称；只有设置了此项，标记才会显示。
- **Zoom Level**（缩放级别）-- 从 8（城市）到 20（建筑）的滑块；滑块默认位于 15。

## Church（教会） {#church}

### Logo（徽标） {#logo}

来自[外观](./appearance.md#logo-and-branding)的教会徽标。此处无需上传任何内容。

- **Link URL (optional)**（链接网址（可选））-- 徽标链接到的位置，例如 `/`。

### Sermons（讲道） {#sermons}

你的讲道库。

- **Layout**（布局）-- **Browse (playlists)**（浏览（播放列表））是完整的交互式浏览器（先选播放列表，再选讲道，然后选视频）。**Grid**（网格）和 **List**（列表）显示平铺的讲道集合，**Featured Latest**（精选最新）则以一张大卡片显示你最新的讲道。
- 对于 **Grid**、**List** 和 **Featured Latest**：**Playlist**（播放列表）将讲道限定为一个[播放列表](../sermons/playlists.md)（默认为 **All Playlists**（所有播放列表））；**Number of Sermons**（讲道数量）（仅限网格和列表，默认为 6）；**Show Titles**（显示标题）和 **Show Dates**（显示日期）。

### Podcast（播客） {#podcast}

来自播客订阅源的单集，每集都带有音频播放器、一个 **Download**（下载）链接，以及一个 **Share**（分享）按钮，可分享该集的页面（若订阅源没有页面链接，则分享其音频文件）。

- **Podcast RSS Feed URL**（播客 RSS 订阅源网址）-- 来自 Apple Podcasts、Spotify for Creators、Buzzsprout 或类似平台的订阅源地址。设置此项之前，不会显示任何内容。
- **Episodes to show**（显示的单集数）-- 默认为 10。
- **Show Dates**（显示日期）和 **Show Descriptions**（显示描述）。

此元素用于在你的网站上推荐任何播客。若要将你自己的讲道发布为播客，请参见[管理讲道](../sermons/managing-sermons.md#your-podcast-feed)。

### Stream（直播） {#stream}

你的[直播](../sermons/live-streaming.md)播放器。

- **Mode**（模式）-- **Video Only**（仅视频），或 **Video and Interaction**（视频和互动），在视频旁边包含聊天。
- **Offline Content**（离线内容）-- 未直播时显示的内容：**Next Service Time**（下一场礼拜时间，即倒计时至下一场礼拜）、**Hide**（隐藏，不显示任何内容），或 **Block**（区块，即你从出现的 **Block** 列表中选择的[可复用区块](./blocks.md)）。

### Donation（奉献） {#donation}

页面上的完整奉献表单。需要先设置[线上奉献](../donations/online-giving-setup.md)。

- **Gift Options**（奉献选项）-- **Allow single (one-time) gifts**（允许单次（一次性）奉献）和 **Allow recurring gifts**（允许定期奉献）。取消勾选其中一项，即只提供另一项。
- **Fund Options**（基金选项）-- **Show fund selector to donors**（向捐赠人显示基金选择器）；**Limit to specific funds**（限定为特定基金）（选择捐赠人可以选择的[基金](../donations/funds.md)；留空则允许所有基金）；**Default fund**（默认基金）（页面加载时预先选中）。隐藏基金选择器并设置默认基金，即可将此页面上的每笔奉献都发送到同一基金。

### Donate Link（奉献链接） {#donate-link}

打开你的奉献页面并已预先选择金额和基金的按钮。

- **Url**（网址）-- 包含你的 **Donation** 元素的页面，通常为 `/donate`。
- **Text**（文字）-- 按钮上方的标题（默认为"DONATE NOW"（立即奉献））。
- **Funds**（基金）-- 每个按钮所奉献的基金。
- **Donation Amounts**（奉献金额）-- 输入 **Amount**（金额），然后为每个建议金额点击 **Add**（添加），最多五个。点击标签上的 x 即可将其删除。

### Form（表单） {#form}

嵌入你的一个[表单](../forms/creating-forms.md)。

- **Select**（选择）-- 要显示的表单。只会列出独立表单（关联到人员或小组的表单不会列出）。如果你还没有任何表单，面板会链接到 **Create a new form**（创建新表单）。如果表单设有[页眉图片](../forms/creating-forms.md#adding-a-header-photo)，它会显示在问题上方。

### Calendar（日历） {#calendar}

来自小组日历或精选日历的活动。完整的操作说明请参见[使用日历元素](./page-editor.md#using-the-calendar-element)。

- **Select**（选择）-- **Group Calendar**（小组日历）或 **Curated Calendar**（精选日历），然后选择 **Select Calendar**（选择日历）。
- **Display**（显示）-- **Month calendar**（月历）或 **Upcoming events**（即将到来的活动）。
- 对于 **Upcoming events**：**Layout**（布局）（**Grid**（网格）或 **Scrolling (automatic)**（自动滚动））、**Number of Events**（活动数量）（默认为 12），以及对于精选日历的 **Group badge**（小组标记）（**Hidden**（隐藏）或 **Show the group on each event**（在每个活动上显示小组））。
- **Only events tagged**（仅显示带有标签的活动）-- 只显示带有此标签的活动；留空则显示所有活动。

### Group List（小组列表） {#group-list}

你的公开小组图块。

- **Label**（标签）-- 仅显示带有此标签的小组（例如 `Small Groups`）；留空则显示所有公开小组。
- **Layout**（布局）-- **Grid**（网格）或 **Scrolling (automatic)**（自动滚动）（参见[滚动布局](./page-editor.md#scrolling-layouts)）。

### Groups Browser（小组浏览器） {#groups-browser}

可搜索、可筛选的小组名录。

- **Heading (optional)**（标题（可选））-- 显示在筛选行上方，例如"Find a Group"（查找小组）。
- **Pre-filter category (optional)**（预设类别筛选（可选））-- 将名录限定为某一类别；这也会隐藏类别下拉菜单。
- **Pre-filter label (optional)**（预设标签筛选（可选））-- 将其限定为带有某一标签的小组（默认为 **Any label**（任意标签））。
- **Show search box**（显示搜索框）和 **Show category dropdown**（显示类别下拉菜单）-- **Yes**（是）或 **No**（否）。
- **Layout**（布局）-- **Grid**（网格）或 **Scrolling (automatic)**（自动滚动）。

### Campaign Progress（活动进度） {#campaign-progress}

奉献目标的实时进度条。

- **Fund**（基金）-- 其奉献计入目标的基金。
- **Goal Amount**（目标金额）-- 目标值。只有设置了目标，才会显示百分比。
- **Title**（标题）-- 可选标题。
- **Start Date**（开始日期）和 **End Date**（结束日期）-- 只统计此时段内的奉献；留空则统计所有奉献。
- **Show Amounts**（显示金额）-- 取消勾选则只显示百分比，不显示已筹金额和目标金额。
- **Donate URL**（奉献网址）-- 在进度条下方添加一个 **Give**（奉献）按钮，点击后打开此地址。

### Staff Grid（工作人员网格） {#staff-grid}

小组成员的照片卡片。

- **Group**（小组）-- 要显示的小组。其 **Show roster on website**（在网站上显示名单）设置必须为 **Yes**（是）（参见[配置小组设置](../groups/creating-groups.md#configuring-group-settings)）；否则不会显示任何内容。
- **Columns**（列）-- 2、3 或 4。
- **Show Roles**（显示角色）-- 显示每位负责人的角色标签。

### Service Times（礼拜时间） {#service-times}

你各校区的礼拜时间表，取自你的出勤设置。

- **Title**（标题）-- 标题（默认为"Service Times"（礼拜时间））。
- **Show Campus**（显示校区）-- 取消勾选则隐藏校区名称，例如适用于只有一个校区的教会。

## Advanced（高级） {#advanced}

### HTML {#html}

你自己的标记代码，用于第三方小组件和嵌入内容。

- **HTML Content**（HTML 内容）-- 要渲染的标记代码。此处的任何 `<script>` 标签都会在线上网站中运行。
- **JavaScript (exclude script tag)**（JavaScript（不含 script 标签））-- 页面加载时运行的脚本代码。如果你在此处粘贴了单独的网址，会出现警告，相关说明请参见[使用 HTML 元素](./page-editor.md#using-the-html-element)。

### Embedded Page（嵌入页面） {#embedded-page}

以框架形式显示的另一个网页。

- **Source**（来源）-- 该页面的完整地址。
- **Height (px)**（高度（像素））-- 框架的高度（默认为 1000）。

## Blocks（区块） {#blocks}

**Block** 元素是放置在页面上的[可复用区块](./blocks.md)。它唯一的设置是 **Block**（区块），即要显示的区块。若要更改其在所有使用位置显示的内容，请从 **Website > Blocks**（网站 > 区块）中编辑该区块本身。

## Style 组 {#style-group}

**Style**（样式）组可让你覆盖单个元素的外观，而不影响网站的其他部分。样式分为三个平台列出——**All**（全部）、**Desktop Only**（仅桌面端）和 **Mobile Only**（仅移动端）——在你需要的平台下点击 **Add a style**（添加样式）即可。每项样式对应一个 **Property**（属性）及其数值；点击已有的样式即可更改，并可在样式表单中使用 **Delete**（删除）将其移除。

可用的属性取决于元素。完整列表如下：

| 属性 | 数值 |
|---|---|
| **Border Color**（边框颜色）、**Background Color**（背景颜色）、**Color**（颜色） | 从颜色选择器中选取 |
| **Border Radius**（圆角半径）、**Border Width**（边框宽度） | 像素 |
| **Border Style**（边框样式） | none（无）、solid（实线）、dotted（点线）、dashed（虚线）、double（双线）、groove（凹槽）、ridge（凸棱）、inset（内嵌）、outset（外凸） |
| **Font Family**（字体） | 字体名称，例如 `Roboto` |
| **Font Size**（字号）、**Line Height**（行高） | 像素 |
| **Font Style**（字体样式） | normal（常规）或 italic（斜体） |
| **Height**（高度）、**Width**（宽度）、**Min Width**（最小宽度）、**Min Height**（最小高度）、**Max Width**（最大宽度）、**Max Height**（最大高度） | 像素 |
| **Margin**（外边距）、**Margin Top**（上外边距）、**Margin Right**（右外边距）、**Margin Bottom**（下外边距）、**Margin Left**（左外边距） | 元素外部的间距（像素） |
| **Padding**（内边距）、**Padding Top**（上内边距）、**Padding Right**（右内边距）、**Padding Bottom**（下内边距）、**Padding Left**（左内边距） | 元素内部的间距（像素） |
| **Text Shadow**（文字阴影） | **Offset X - px**（X 偏移 - 像素）、**Offset Y - px**（Y 偏移 - 像素）、**Blur Radius - px**（模糊半径 - 像素），以及颜色（将模糊设为 0 即可移除阴影） |

文字类元素（文字、图标特色、社交图标）只提供字体、颜色、间距和文字阴影；布局和媒体元素还提供尺寸和边框选项。**Donate Link**（奉献链接）只提供边框样式。

:::tip
你也可以直接在页面上拖动元素的外边距和内边距。选中元素后，拖动其边缘的蓝色（外边距）或橙色（内边距）手柄；数值会对齐到间距步长（xs、sm、md、lg、xl、xxl），工具提示会显示该步长及其像素值。如需全站范围的更改，请使用[外观](./appearance.md)，而不必逐个设置元素的样式。
:::

## Animation 组 {#animation-group}

- **On Show Animation**（显示时动画）-- **None**（无）、**Slide Left**（向左滑入）、**Slide Right**（向右滑入）、**Slide Up**（向上滑入）、**Slide Down**（向下滑入）、**Fade In**（淡入）、**Grow**（放大）、**Shrink**（缩小）、**Pulse**（脉冲）、**Colorize**（上色）或 **Focus**（聚焦）。该效果会在元素滚动进入视野时播放。
- **On Show Speed**（显示速度）-- **Slow**（慢）、**Normal**（正常）或 **Fast**（快）。

在动画表单中点击 **Update**（更新）即可应用，然后对该元素点击 **Save**（保存）。

## Advanced 组 {#advanced-group}

每个元素都有一个 **Advanced** 组，其中只有一个字段 **CSS class**（CSS 类）：以空格分隔的类名，会添加到你网站上的该元素。在[外观](./appearance.md#custom-css-and-javascript)的 **Custom CSS**（自定义 CSS）中编写对应的规则，即可为该元素（或多个共享同一类名的元素）设置 **Style** 组无法提供的样式。版块同样有 **CSS class**（CSS 类）字段（参见[版块样式](./page-editor.md#section-styles)）。

## 相关文章 {#related-articles}

- [使用页面编辑器](./page-editor.md)——添加、移动和设置版块及元素的样式
- [可复用区块](./blocks.md)——一次构建内容，并将其放置在多个页面上
- [无障碍检查器](./accessibility-checker.md)——编辑器在你发布前检查的内容
- [文件](./files.md)——上传你的元素所使用的照片和文档
