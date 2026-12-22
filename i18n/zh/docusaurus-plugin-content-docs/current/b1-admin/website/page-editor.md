---
title: "使用页面编辑器"
description: "在 B1 Admin 页面编辑器中构建网站页面：添加版块和元素、设置样式、预览移动端效果、发布草稿，并使用撤销和编辑历史功能。"
---

# 使用页面编辑器

<div class="article-intro">

B1 页面编辑器是一款可视化的拖放式构建工具，让你无需编写任何代码即可设计教会网站页面。你可以添加版块和内容区块、自定义样式、预览作品，并撤销更改 -- 所有操作都在浏览器中完成。

</div>

## 培训视频 {#training-video}

<YouTube id="m2B_JxmfFm4" title="在 B1 中编辑页面和导航" next="在 B1 中连接自定义域名" nextUrl="/docs/b1-admin/settings/custom-domain" />

<div class="prereqs">
<h4>开始之前</h4>

- 完成[初始设置](./initial-setup.md)，配置好你的网站
- 在[页面管理](./managing-pages.md)中至少创建一个页面
- 你需要拥有 **content.edit**（编辑内容）权限才能访问编辑器

</div>

## 打开编辑器 {#opening-the-editor}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Website**（网站），然后点击 **Pages**（页面）。
2. 在页面表格中找到要编辑的页面，然后点击 **Edit Content**（编辑内容）。

编辑器会以全屏模式打开，并实时预览你的页面。顶部工具栏从左到右包含：

- **Exit**（退出）-- 离开编辑器，并打开该页面的[预览屏幕](./managing-pages.md#the-page-preview-screen)（若你正在编辑区块，则打开区块列表）。
- **Page**（页面）或 **Block**（区块）标签及其名称；对于页面，还会显示状态标签：**Live on save**（保存即上线）、**Published**（已发布）或 **Unpublished changes**（有未发布的更改）（参见[保存与发布](#saving-and-publishing)）。
- **Undo**（撤销）和 **Redo**（重做），然后是保存状态：**Saving…**（正在保存…）、**All changes saved**（所有更改已保存）及距今多久，或 **Couldn't save**（无法保存）。
- **Publish**（发布，仅限页面）、**Desktop**（桌面）和 **Mobile**（移动端）预览按钮，以及 **Add Content**（添加内容）。
- **Check accessibility**（检查无障碍）图标，当页面存在问题时会显示数量（参见[无障碍检查器](./accessibility-checker.md)）。
- **More**（更多）（⋮）菜单，包含 **View history**（查看历史）、**Discard unpublished changes**（放弃未发布的更改）和 **Turn off publishing**（关闭发布功能）（这两项仅在已发布的页面上可用）、**Edit site footer**（编辑网站页脚，会打开你的[页脚区块](./blocks.md#your-site-footer-is-a-block)），以及 **Help**（帮助）。

点击 **Add Content** 可在左侧打开 **Add Elements**（添加元素）面板；点击某个版块或元素，即可在右侧打开其设置。

**Help**（帮助）会打开 **Page editor basics**（页面编辑器基础），这是一张简短的卡片，内含添加、编辑和重新排列内容、撤销和历史记录以及键盘快捷键的提示，并附有一个指向本网站的 **Full documentation**（完整文档）链接。

您也可以在手机或其他窄屏上编辑（宽度约 900 像素或更小）。此时页面始终以手机布局显示（**Desktop**/**Mobile** 预览切换按钮隐藏），工具栏会换行为多行，每个版块的工具栏始终可见，而不是悬停时才出现。**Add Elements** 面板和设置面板打开时都会占满屏幕；在 **Add Elements** 中选择某项后会关闭面板，以便您重新查看页面，按 **Esc** 键也可以关闭面板。

:::info
无论你的 B1 Admin 主题设置如何，编辑器始终以浅色模式显示，并使用你在[外观](./appearance.md)中选择的标题和正文字体。这可以确保预览准确反映访客所看到的页面效果。
:::

## 页面结构：版块与元素 {#page-structure-sections-and-elements}

每个页面都由两个层级构成：

- **版块**（Sections）-- 顶层容器，将页面划分为水平的区域（例如横幅版块、内容区块或页脚条）。每个页面在添加内容之前，都必须至少有一个版块。
- **元素**（Elements）-- 放置在版块内的各个内容组件，例如文字、图片、按钮、卡片、表单和日历。

### 添加版块 {#adding-a-section}

1. 在空白页面上，点击 **This page is empty**（此页面为空）框中的 **Add your first section**（添加第一个版块）。否则，请点击 **Add Content**，然后将 **Section**（版块）拖放到页面上；或将鼠标悬停在两个版块之间，然后点击两者之间那一行出现的 **+**（**Add section**（添加版块））按钮。
2. 在 **Choose a Section Layout**（选择版块布局）对话框中，选择开始方式：
   - **From a template**（从模板开始）-- 点击某张模板卡片，即可插入一个已完成样式设置、预先填充内容的版块。点击顶部的标签（**All**（全部）、**Hero**（横幅）、**About**（关于）、**Services**（服事）、**People**（人员）、**Media**（媒体）、**Giving**（奉献）、**Call to Action**（行动号召））可按类别筛选。模板包括：
     - **Hero**（横幅）-- **Centered Hero**（居中横幅）、**Split Hero**（分栏横幅）、**Gradient Hero**（渐变横幅）
     - **About**（关于）-- **Welcome**（欢迎）、**About Us**（关于我们）、**Our Story**（我们的故事）、**Testimony**（见证）
     - **Services**（服事）-- **Service Times**（礼拜时间）、**Find Us**（找到我们）
     - **People**（人员）-- **Meet the Team**（认识团队）、**Ministries**（事工）、**Browse Groups**（浏览小组）、**Group List**（小组列表）、**FAQ**（常见问题）
     - **Media**（媒体）-- **Latest Sermons**（最新讲道）、**Watch Online**（在线观看）
     - **Giving**（奉献）-- **Giving Banner**（奉献横幅）、**Ways to Give**（奉献方式）
     - **Call to Action**（行动号召）-- **Call to Action**（行动号召）、**Connect**（联系）、**Photo Gallery**（照片图库）、**Verse Banner**（经文横幅）
   - **Blank Section**（空白版块）-- 一个空白版块，从零开始构建。若要将其分为多列，请在其中添加一个 **Row**（行）元素。
3. 新版块会出现在预览中。点击它即可选中，并配置其背景、颜色和其他样式选项。

将鼠标悬停在某个版块上，会在其右上角显示工具栏：拖动手柄（**Drag to reorder**（拖动以重新排序））、**Section settings**（版块设置）、**Move section up**（上移版块）、**Move section down**（下移版块）、**Duplicate section**（复制版块）、**Try another layout**（尝试其他布局）和 **Delete section**（删除版块）。双击版块的空白部分也会打开其设置。

### 切换版块布局 {#switching-a-sections-layout}

如果你已经搭建好某个版块，但想要不同的结构，请点击该版块工具栏上的 **Try another layout**（尝试其他布局）。**Switch Section Layout**（切换版块布局）对话框会显示相同的模板图库；选择一种布局后，你现有的标题、文字、按钮和照片会被放入新的排列中。正如对话框的提示所说，*Extra content that doesn't fit the new layout is dropped. Use undo to restore it.*（无法放入新布局的多余内容将被删除。可使用撤销将其恢复。）只有当版块中有可以迁移的内容时才会提供此按钮，而[可复用区块](./blocks.md)版块则不提供。

### 向版块中添加元素 {#adding-elements-to-a-section}

1. 点击 **Add Content** 打开 **Add Elements** 面板。使用 **Search Elements**（搜索元素）或标签页（**All**（全部）、**Common**（常用）、**Media**（媒体）、**Church**（教会）、**Advanced**（高级），以及在你创建了[可复用区块](./blocks.md)后出现的 **Blocks**（区块））查找元素。
2. 将元素拖放到预览中的某个版块里（此时会出现 **Drop here to add element**（拖放到此处以添加元素）的放置区域）；或者先在页面上选中一个元素，然后点击某张卡片，即可在该元素之后紧接着添加新元素。将鼠标悬停在卡片上可查看其一行描述。元素包括（每个元素的所有设置请参见[元素参考](./element-reference.md)）：
   - **Row**（行）-- 将版块分为并排的多列
   - **Box**（盒子）-- 将元素组合在带样式的容器中
   - **Carousel**（轮播）-- 循环播放一组全宽幻灯片
   - **White Space**（留白）-- 添加空白的垂直间距
   - **Text**（文字）-- 标题、段落和富文本
   - **Image**（图片）-- 上传照片或链接到照片
   - **Button Link**（按钮链接）-- 可点击的行动号召按钮
   - **Card**（卡片）-- 带有标题和描述的图片
   - **Form**（表单）-- 直接在页面上嵌入[表单](../forms/creating-forms.md)。如果表单设有[页眉图片](../forms/creating-forms.md#adding-a-header-photo)，它会显示在问题上方
   - **Calendar**（日历）-- 显示活动日历
   - **Expandable**（可展开）-- 手风琴式的问答区块
   - **Video**（视频）-- 通过网址嵌入视频
   - **Groups Browser**（小组浏览器）-- 所有教会小组的可筛选名录，可选择搜索、分类筛选和标签筛选。其 **Layout**（布局）可以是 **Grid**（网格，默认）或 **Scrolling (automatic)**（自动滚动）-- 参见[滚动布局](#scrolling-layouts)
   - **Group List**（小组列表）-- 你的公开小组图块，可选择仅显示带有特定标签的小组。其 **Layout** 可以是 **Grid**（网格，默认；每行最多三个图块）或 **Scrolling (automatic)** -- 参见[滚动布局](#scrolling-layouts)
   - **Icon Feature**（图标特色）-- 带有图标、标题和简短描述的内容，用于突出特色或事工亮点
   - **Gallery**（图库）-- 多图网格或瀑布流布局
   - **Testimonial**（见证）-- 一条或多条引言，包含作者姓名、角色和照片
   - **Social Icons**（社交图标）-- 指向教会社交媒体资料的链接图标：Facebook、Instagram、WhatsApp、YouTube、X、TikTok、Vimeo 和 Podcast（播客）。为每个要显示的图标填写链接；对于 **WhatsApp**，请使用包含你的号码的 `https://wa.me/` 链接，或小组邀请链接
   - **Countdown**（倒计时）-- 倒计时至某个日期或每周礼拜时间的计时器
   - **Stats**（数据）-- 一排带标签的大号数字（例如成员人数、年数、校区数）
   - **Campaign Progress**（活动进度）-- 奉献活动的实时进度条，显示为某个基金目标已筹集的总额
   - **Staff Grid**（工作人员网格）-- 小组成员的照片卡片；该小组必须开启 **public roster**（公开名单）选项
   - **Service Times**（礼拜时间）-- 你各校区的礼拜时间表，自动从出勤设置中提取
   - **Sermons**（讲道）-- 你的讲道库，可显示为完整浏览器，或网格、列表或精选最新布局
   - **Location**（地点）-- 以教会地址为中心的嵌入式地图
   - **Table**（表格）-- 用于表格内容的简单行列网格
   - **Text with Photo**（文字与图片）-- 并排显示的文字和图片
   - **Logo**（徽标）-- 你的教会徽标，取自[外观](./appearance.md)
   - **Stream**（直播）-- 直接嵌入页面的直播播放器
   - **Podcast**（播客）-- 从你提供的外部播客 RSS 订阅源网址中提取的单集列表，可设置显示的单集数量，以及是否显示日期和描述。在线网站上，每一集都带有音频播放器、一个 **Download**（下载）链接（可将该集的音频文件以单集标题命名保存），以及一个 **Share**（分享）按钮（会分享该集的页面；若订阅源没有页面链接，则分享其音频文件；在设备无法分享时，则复制链接）。此元素用于在你的网站上推荐任意播客订阅源；若要将你自己的讲道发布为播客，请改为参见[管理讲道](../sermons/managing-sermons.md#your-podcast-feed)。
   - **Donation**（奉献）-- 嵌入页面的完整奉献表单
   - **Donate Link**（奉献链接）-- 打开你奉献页面的按钮
   - **HTML** -- 你自己的原始 HTML，适用于高级用途，例如嵌入第三方小组件（参见[使用 HTML 元素](#using-the-html-element)）
   - **Embedded Page**（嵌入页面）-- 通过网址在框架中嵌入另一个网页
3. 在出现的设置面板中配置该元素。

### 使用 HTML 元素 {#using-the-html-element}

**HTML** 元素包含两个输入框：

- **HTML Content**（HTML 内容）-- 要在页面上显示的标记代码。你在此包含的任何 `<script>` 标签都会在线上网站中运行。
- **JavaScript (exclude script tag)**（JavaScript（不含 script 标签））-- 页面加载时运行的脚本代码。你也可以将供应商提供的嵌入代码片段（包含其 `<script>` 标签）粘贴到此处，它同样会在线上网站中运行。

如果你只在 JavaScript 输入框中粘贴一个网址（例如图片链接），该输入框会变为红色，并显示警告 *"This is a web address, not JavaScript."*（这是网址，而不是 JavaScript。）。该输入框中的单独网址不会产生任何效果。若要显示图片，请使用 **Image** 元素，或在 **HTML Content** 中放入 `<img src="...">`。

### 使用日历元素 {#using-the-calendar-element}

**Calendar** 元素会显示你某个日历中的活动：

1. 在 **Select**（选择）下，选择 **Group Calendar**（小组日历，即一个小组的活动 -- 列表中显示你所属的小组）或 **Curated Calendar**（精选日历，即你在 **Calendars**（日历）下创建的日历；参见[精选日历](../calendars/curated-calendar.md)）。
2. 在 **Select Calendar**（选择日历）下，选择小组或日历。
3. 在 **Display**（显示）下，选择显示方式：
   - **Month calendar**（月历）-- 访客可以翻页浏览的月份网格。每个活动都会按其所属小组着色，因此同一小组的活动在每个日历上颜色都相同。B1 会自动选择颜色，无需任何设置。
   - **Upcoming events**（即将到来的活动）-- 显示接下来的活动的图块网格（默认为 12 个；可通过 **Number of Events**（活动数量）设置更改），重复活动只会在其下一个日期显示一次。每个图块会显示活动的照片（若无照片，则在你主题的深色背景上显示其标题）、日期标记、星期和时间，以及描述的第一行。图块上方的 **Subscribe**（订阅）按钮允许访客复制日历的 ICS 链接或下载该日历。此显示方式下会出现 **Layout**（布局）设置：**Grid**（网格，默认）或 **Scrolling (automatic)**（自动滚动），后者会将图块排列在一行中，并自行横向滚动（参见[滚动布局](#scrolling-layouts)）。对于 **Curated Calendar**，请开启 **Group badge**（小组标记）设置，以在每个图块的右上角显示该活动的小组名称，并以该小组的日历颜色显示。已归档或保密小组的活动不会显示标记。
4. 若只想显示部分活动，请在 **Only events tagged**（仅显示带有以下标签的活动）中输入标签，例如 `youth`。只有 **Tags**（标签）中包含该词的活动才会显示。留空则显示所有活动。标签在每个活动上设置；参见[添加和编辑活动](../calendars/creating-calendars.md#adding-and-editing-events)。

无论采用哪种显示方式，点击某个活动都会打开其在你网站上的独立页面。活动页面会显示活动照片、标题、日期和时间以及描述，并附有一个方框，内容包括 **When**（何时）（对于重复活动，包括重复模式）和 **Where**（何地）（为该活动预订的场地）。若已开启报名功能，页面上还会显示 **Register for this Event**（报名参加此活动）按钮，以及 **Add to my calendar**（添加到我的日历）链接，可下载该活动的日历文件。该页面经过设置，使搜索引擎能够在搜索结果中显示活动的日期和详情。在你的页面上显示的精选日历活动页面（针对未来六个月内的活动）也会列入你网站的网站地图，以便搜索引擎找到它们。

### 滚动布局 {#scrolling-layouts}

**Groups Browser**（小组浏览器）、**Group List**（小组列表）以及日历元素的 **Upcoming events**（即将到来的活动）显示方式中的 **Scrolling (automatic)**（自动滚动）布局，会将图块排列为一行，而非网格。在手机上，每个图块占满整行；在电脑上，两个图块并排显示。当图块数量超过可容纳的数量时，该行会：

- 大约每四秒前进一个图块，并在最后一个图块之后回到第一个继续循环。
- 当访客将鼠标悬停、触摸或通过键盘进入该行时暂停，并在几秒钟后恢复。
- 在下方显示一排圆点，每个图块对应一个圆点，当前图块的圆点会被填充。访客可以点击圆点直接跳转到对应图块。

在设置了减少动态效果的设备上，该行保持静止，访客可自行滑动或滚动它。如果所有图块都能放得下，该行不会移动，也不会显示圆点。

### 选择和排列元素 {#selecting-and-arranging-elements}

点击某个元素即可选中它。选区周围会出现细线轮廓，上方会出现一个小工具栏，包含 **Duplicate**（复制）、**Move up**（上移）、**Move down**（下移）和 **Delete**（删除），并且元素的设置会在右侧面板中打开。面板标题会显示该元素所在位置的面包屑导航——例如 **Section > Row > Column > Image**（版块 > 行 > 列 > 图片），你可以点击其中任何一部分，直接跳转到对应的版块、行或列（面板将选中的列称为 **Layout container**（布局容器））。按 **Esc** 可取消选中。

选中元素后，你还可以直接拖动其边缘的小手柄，在页面上调整间距：蓝色手柄设置外边距（元素外部的间距），橙色手柄设置内边距（元素内部的间距）。拖动时，工具提示会显示当前数值。

要重新排序，请拖动版块或元素的手柄图标（六个点）来移动它们。你可以在版块内拖动元素，也可以将元素移动到其他版块中；拖动时，长页面的顶部和底部会出现 **Scroll Up**（向上滚动）和 **Scroll Down**（向下滚动）目标区域，方便你访问页面的其余部分。删除元素或版块时会要求确认（**Delete element?**（删除元素？）/ **Delete section?**（删除版块？）），之后可立即使用 **Undo**（撤销）恢复。

### 键盘快捷键 {#keyboard-shortcuts}

- **Ctrl+Z** / **Cmd+Z** -- 撤销；**Ctrl+Shift+Z**（或 **Ctrl+Y**）/ **Cmd+Shift+Z** -- 重做
- **Delete** 或 **Backspace** -- 删除所选元素（需确认）
- **Ctrl+D** / **Cmd+D** -- 复制所选元素
- **Alt+Up** / **Alt+Down** -- 上移或下移所选元素
- **Esc** -- 取消选中并关闭设置面板

在文本框中输入时会忽略这些快捷键，因此不会影响内容编辑。

## 设置页面样式 {#styling-your-page}

### 版块样式 {#section-styles}

点击版块（或其 **Section settings** 按钮）即可打开 **Edit Section**（编辑版块）面板。你可以设置：

- **ID** -- 版块的可选锚点名称，例如 `staff`。访客随后可以通过 `/about#staff` 这样的链接直接跳转到该版块，导航链接也可以以同样的方式指向它。
- **CSS class**（CSS 类）-- 版块的可选类名，以空格分隔，你可以在[外观](./appearance.md#custom-css-and-javascript)的 **Custom CSS**（自定义 CSS）中为其设置样式。
- **Current Colors**（当前颜色）-- 样例会显示版块当前的背景色和文字颜色。在 **Suggested**（推荐）标签页中，点击由你的[配色方案](./appearance.md#color-palette)组合而成的一种颜色搭配；系统只会提供对比度足够的搭配，并自动为你选择匹配的链接颜色。在 **Custom**（自定义）标签页中，设置 **Background Type**（背景类型）——**Color**（颜色）（颜色选择器、一排灰色、你的配色方案色板，或在 **Background** 中输入的数值）、**Image**（图片）（从你的图库中 **Select photo**（选择照片））或 **Youtube Video**（YouTube 视频）（输入 **Youtube ID**）——并从配色方案色板中选择 **Heading Color**（标题颜色）、**Text Color**（文字颜色）和 **Link Color**（链接颜色）。若使用图片背景，请点击图片以设置其 **Focal Point**（焦点）（图片裁剪时保持可见的部分），并使用 **Background Opacity**（背景不透明度）（0 到 1）和 **Overlay Color**（叠加颜色）为图片着色，以确保文字清晰可读。
- **Visibility**（可见性）-- **Hide on desktop**（在桌面端隐藏）或 **Hide on mobile**（在移动端隐藏）。
- **Styles**（样式）-- 针对 **All**（全部）、**Desktop Only**（仅桌面端）或 **Mobile Only**（仅移动端）的版块级边框、颜色、字体、高度、行高、外边距、内边距和宽度覆盖设置（参见[单个版块或元素的样式](#styles-for-one-section-or-element)）。
- **Animations**（动画）-- 版块滚动进入视野时的 **On Show Animation**（显示时动画）和 **On Show Speed**（显示速度）（与元素的选项相同；参见[动画组](./element-reference.md#animation-group)）。
- **Shape Dividers**（形状分隔线）-- **Top Divider**（顶部分隔线）和 **Bottom Divider**（底部分隔线）。选择 **Shape**（形状）（**None**（无）、**Wave**（波浪）、**Waves**（多重波浪）、**Slant**（斜线）、**Curve**（曲线）、**Triangle**（三角形）或 **Peaks**（山峰）），然后设置其 **Color**（颜色）、**Style**（样式）——**Filled shape**（填充形状，即默认的实心色带）或 **Lines**（线条，将形状的边缘绘制为细线，并可通过 **Accent line color**（强调线颜色）设置最后一条线的颜色）、以像素为单位的 **Height**（高度）（默认为 60），以及是否勾选 **Flip Horizontally**（水平翻转）以镜像显示。

点击 **Save**（保存）以应用更改，或点击 **Cancel**（取消）放弃更改。面板标题中还有 **Duplicate**（复制，会复制其下方的版块）和 **Convert To**（转换为）按钮；后者会在你为区块命名之后，将该版块复制为一个新的[可复用版块区块](./blocks.md)。**Delete**（删除）会移除该版块及其中的所有内容。

作为放置的[版块区块](./blocks.md)的版块，只会显示一个 **Block**（区块）列表，用于选择要显示的区块；若要编辑区块内容，请前往 **Website > Blocks**（网站 > 区块）。

### 元素设置 {#element-settings}

点击任意元素即可打开其 **Edit Element**（编辑元素）面板。大多数元素有三组设置——**Content**（内容，即元素自身的字段）、**Style**（样式，包括间距、尺寸、边框、颜色和字体覆盖设置）以及 **Animation**（动画）——另有一个 **Advanced**（高级）组，其中包含 **CSS class**（CSS 类）输入框；顶部还有 **Hide on desktop** 和 **Hide on mobile** 开关。点击 **Save** 保存更改。每个元素的 **Content** 字段都列在[元素参考](./element-reference.md)中。

### 单个版块或元素的样式 {#styles-for-one-section-or-element}

若需要更精细的控制，请在版块设置的 **Styles**（样式）面板中，或在元素设置的 **Style** 组中，然后在 **All**（全部）、**Desktop Only**（仅桌面端）或 **Mobile Only**（仅移动端）下点击 **Add a style**（添加样式）。选择一个 **Property**（属性）（例如 **Padding Top**（上内边距）、**Font Size**（字号）、**Background Color**（背景颜色）或 **Text Shadow**（文字阴影）），输入数值，然后点击 **Update**（更新）；点击已有的样式即可更改或 **Delete**（删除）它。每项样式只作用于该版块或元素，不会影响页面的其他部分。完整的属性列表请参见[元素参考](./element-reference.md#style-group)。

:::tip
如果你需要在整个网站范围内应用样式 -- 例如自定义字体或全局颜色 -- 请使用[外观](./appearance.md)设置，而不是在单个页面上编写自定义 CSS。
:::

## 预览页面 {#previewing-your-page}

使用工具栏中的预览控件，检查页面在不同屏幕尺寸下的显示效果：

- **Desktop**（桌面）-- 全宽浏览器视图
- **Mobile**（移动端）-- 手机尺寸的窄视图

在手机上，除非你在行的设置中为其指定了 **Mobile Width**（移动端宽度），否则行中的各列会以全宽纵向堆叠显示。在手机上，讲道和播客列表也会将每集的文字堆叠在缩略图下方。

若要以访客看到的方式查看在线页面，请返回页面列表并点击页面的路径，它会在新的浏览器标签页中打开。

## 检查无障碍 {#checking-accessibility}

点击工具栏中的 **Check accessibility**（检查无障碍）图标（发现问题时会显示数量），即可打开 **Accessibility**（无障碍）面板，其中列出缺少替代文字、颜色对比度不足、标题顺序错误以及没有文字的链接，并按版块分组，每项都有一个 **Show in page**（在页面中显示）按钮。每条规则及其修复方法，参见[无障碍检查器](./accessibility-checker.md)。

## 撤销更改 {#undoing-changes}

编辑器会自动记录你的编辑历史。使用工具栏按钮或键盘快捷键即可进行导航：

- **Undo**（撤销）（Ctrl+Z / Cmd+Z）-- 撤回你的上一步操作
- **Redo**（重做）（Ctrl+Shift+Z 或 Ctrl+Y / Cmd+Shift+Z）-- 重新执行已撤销的操作

你也可以跳转到较早的某个时间点。打开工具栏中的 **More**（更多）（⋮）菜单，然后点击 **View history**（查看历史）。**Edit History**（编辑历史）对话框会列出每项更改及其时间，并将你当前所处的位置标记为 **(current)**（当前）。点击某个条目（或其 **Restore to this point**（恢复到此时间点）按钮），即可将页面恢复到该时间点的状态。

:::info
在你所恢复的时间点之后所做的更改仍会保留在历史记录中，因此你可以使用 **Redo** 或选择较晚的条目再次前进。一旦你进行了新的编辑，这些较晚的条目就会被新编辑所替代。
:::

## 保存与发布 {#saving-and-publishing}

将版块和元素移动、复制、删除、拖动间距手柄以及添加内容的操作会立即保存；在设置面板中所做的更改则需点击其 **Save** 按钮后才会保存。工具栏中的状态指示器在保存过程中会显示 **Saving…**（正在保存…），所有内容都已存储时显示 **All changes saved**（所有更改已保存）及距今多久，若保存失败则显示 **Couldn't save**（无法保存）——此时请检查网络连接，然后重新尝试该更改。

### 草稿与发布状态 {#draft-and-published-state}

页面可以具有**已发布**状态，该状态决定访客何时能看到你的更改。工具栏会显示一个状态标签，指示当前状态：

- **Live on save**（保存即上线）-- 页面未使用发布流程。每次保存的更改都会立即上线。这是新页面的默认设置。
- **Unpublished changes**（有未发布的更改）-- 页面此前已发布过，但你在上次发布之后又做了更改。访客仍会看到此前已发布的版本。
- **Published**（已发布）-- 页面已上线，你保存的内容与访客所看到的内容一致。

若要发布你的更改，请点击工具栏中的 **Publish**（发布）按钮。页面会立即上线。

若要恢复到上次已发布的版本，同时不影响访客所看到的内容，请打开更多菜单（⋮），然后点击 **Discard unpublished changes**（放弃未发布的更改）。

若要停止使用发布流程，请打开更多菜单，然后点击 **Turn off publishing**（关闭发布功能）。此后，编辑内容会再次立即上线。

:::tip
当你希望提前准备某个页面（例如为即将举行的活动准备页面），并只在恰当的时机让其上线时，请使用草稿/发布流程。先构建并预览页面，准备就绪后再点击 Publish。
:::

## 相关文章 {#related-articles}

- [元素参考](./element-reference.md) -- 每个元素及其所有设置
- [无障碍检查器](./accessibility-checker.md) -- 编辑器检查的内容以及如何修复每个问题
- [可复用区块](./blocks.md) -- 一次构建内容，并将其放置在多个页面上
- [页面管理](./managing-pages.md) -- 创建页面、设置网址并管理网站导航
- [外观](./appearance.md) -- 设置全站颜色、字体和品牌形象
- [文件](./files.md) -- 上传可在编辑器中使用的图片和文档
- [创建表单](../forms/creating-forms.md) -- 创建可嵌入页面的表单
