---
title: "外观"
description: "在 B1 Admin 中为教会网站设置颜色、字体、间距、徽标和导航，以及小组件、GA4 分析、重定向和自定义 CSS。"
---

# 外观

<div class="article-intro">

外观页面让你可以自定义教会网站的整体外观和风格。从颜色、字体到间距和自定义 CSS，你都可以在一个地方控制网站的每个视觉细节。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 完成网站的[初始设置](./initial-setup.md)
- 准备好 PNG 格式的教会徽标，背景透明，宽高比为 4:1
- 如果你已有品牌风格指南，请了解教会的品牌颜色（十六进制值）

</div>

## 进入外观设置 {#accessing-appearance-settings}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），并展开 **Website**（网站）。
2. 点击 **Appearance**（外观）。
3. **Site Styles**（网站样式）页面加载后，**Theme, fonts & footer**（主题、字体与页脚）卡片左侧显示 **Style Settings**（样式设置）列表，右侧显示示例网站的预览。其下方是 **Announcement & widgets**（公告与小组件）和 **Redirects & analytics**（重定向与分析）卡片。

如页面所示，这是一个带有您的颜色、字体和徽标的示例网站，而非您的实际内容；它也会应用您的自定义 CSS，方便您检查效果。

如果你的教会有多个网站，请使用页眉中的网站切换器选择要编辑样式的网站。参见[外观与多个网站](#appearance-and-multiple-websites)。

## 配色方案 {#color-palette}

1. 在 Style Settings 面板中点击 **Color Palette**（配色方案）。
2. 在 **Color Values**（颜色值）下，您会看到五种**基础颜色**——**Light**（最浅的色调，用于版块背景）、**Light Accent**（柔和的强调色，用于淡雅的背景）、**Accent**（主要强调色，用于按钮和高亮）、**Dark Accent**（深色强调色，用于标题和链接），以及 **Dark**（最深的色调，用于正文）——以及**语义颜色**：**Primary**（主要按钮和链接）、**Secondary**、**Success**、**Warning** 和 **Error**。基础颜色是页面编辑器中随处可选的色板；语义颜色则决定 **Button Link** 元素的 **Color** 选项以及状态消息的颜色。**Primary** 也会为您的公开网站和嵌入页面上的内置按钮着色（例如捐赠、报名和注册表单上的按钮）；若未保存 Primary，这些按钮将使用您的 **Accent** 颜色。
3. 点击任意颜色色块即可打开颜色选择器。拖动选择器或输入十六进制值来选择颜色。
4. **Color Combinations Preview**（配色组合预览）会以背景和文字的形式展示基础颜色的每一种组合，方便你查看哪些搭配更易阅读。
5. 使用 **Suggested Palettes**（推荐配色方案）（十六个现成的配色方案，**Palette 1** 至 **Palette 16**）从预先设计好的配色方案开始。点击某个方案只会将其五个基础颜色载入编辑器；你的语义颜色会被保留。
6. 点击 **Save Palette**（保存配色方案）将颜色应用到网站，或点击 **Cancel**（取消）放弃更改。

## 字体排版 {#typography}

1. 在 Style Settings 面板中点击 **Fonts**（字体）。
2. 点击 **Heading Font**（标题字体）或 **Body Font**（正文字体）按钮，打开 **Select a Font**（选择字体）浏览器，它会按热门程度列出 Google 字体，每页十个，每个字体都带有一行该字体的 **Sample**（示例）文字。在 **Search**（搜索）中输入名称可按名称查找字体，或使用 **Category Filter**（类别筛选）（**Serif**（衬线）、**Sans Serif**（无衬线）、**Display**（展示）、**Handwriting**（手写）或 **Monospace**（等宽））。点击字体即可选择。你也可以点击某个 **Popular Font Combinations**（热门字体组合）——即 Open Sans、Montserrat、Oswald、Roboto、Poppins、Playfair Display、Lato、Raleway 和 Inter 的搭配——一次设置两种字体。**Typography Preview**（字体排版预览）会以你当前的选择显示标题和正文。
3. 点击 **Save Fonts**（保存字体）以应用你的字体选择。
4. 若要调整一级到四级标题的字号层级，请在 Style Settings 面板中点击 **Typography Scale**（字体比例）。设置正文的 **Base Size (px)**（基础字号（像素））（12 至 24，默认 16）、每个标题级别应用的 **Type Scale**（字号倍数）（1.1 至 2，默认 1.25），以及正文的 **Line Height**（行高）（1 至 2.5，默认 1.6）。**Preview**（预览）会显示各级标题及小号文字的实际像素大小。然后点击 **Save Typography**（保存字体排版）。

## 间距 {#spacing}

1. 在 Style Settings 面板中点击 **Spacing Scale**（间距比例）。
2. 调整六个以像素为单位的 **Spacing Values**（间距值）：**Extra Small**（超小，默认 4）、**Small**（小，8）、**Medium**（中，16）、**Large**（大，24）、**Extra Large**（超大，32）和 **2X Large**（2 倍超大，48）。下方的 **Practical Examples**（实际示例）——图标行、卡片、主视觉区和全宽横幅——会随你的输入实时重绘，让你看到每个值如何影响布局。
3. 点击 **Save Spacing**（保存间距）将这些值应用到整个网站。页面编辑器中的间距手柄也会对齐到这些数值。

## 徽标与品牌形象 {#logo-and-branding}

1. 在 Style Settings 面板中点击 **Logo**（徽标）。
2. 在 **Main Logos**（主徽标）下，点击 **Upload Light Background Logo**（上传浅色背景徽标）和 **Upload Dark Background Logo**（上传深色背景徽标）（或点击 **Edit ...**（编辑...）以替换）。每个按钮都会打开一个裁剪工具，锁定为 4:1 的形状，并以 1280 x 320 像素保存，因此请使用背景透明的横向徽标。
3. 在 **SEO & Browser Assets**（搜索引擎优化与浏览器资源）下，上传用于链接预览的 **Social Media Image**（社交媒体图片）（裁剪为 1200 x 630）以及用于浏览器标签页图标的 **Favicon**（网站图标）（正方形，以 400 x 400 保存，并会自动生成一份 16 x 16 的小图）。社交媒体图片是有人在 Facebook、短信或其他应用中分享你网站链接时出现的图片。你需将其裁剪为宽幅的 1200 x 630 像素形状，保存时完全按裁剪结果保留，填满整个预览区且没有边框。
4. 可选：输入 **PWA Short Name**（PWA 简称）（最多 12 个字符）-- 当有人将应用添加到手机主屏幕时，它会显示在教会应用图标下方。
5. 点击 **Save Changes**（保存更改）。上传的图片要在保存后才会真正存储，因此如果你在保存前尝试关闭或刷新浏览器标签页，浏览器会提示你有未保存的更改。

徽标由你教会的所有网站共享，也会用于你的应用以及点名表等印刷材料。

:::tip
为获得最佳效果，请使用 PNG 格式、背景透明的徽标。这样可以确保它在你网站和[移动应用](../settings/mobile-app.md)中的浅色和深色背景上都显示良好。
:::

## 导航样式 {#navigation-styles}

自定义网站导航栏在实心和透明两种模式下的颜色：

1. 在 Style Settings 面板中点击 **Navigation**（导航）。
2. 为 **Header (solid)**（页眉（实心））和 **Header over hero (transparent)**（横幅上方的页眉（透明））配置颜色。
3. 点击 **Save Navigation**（保存导航）以应用你的导航颜色。

详细说明请参阅[导航样式](./navigation-styles.md)。

## 网站页脚 {#site-footer}

在 Style Settings 面板中点击 **Site Footer**（网站页脚），即可在区块编辑器中打开页脚（首次打开时，B1 会为你创建一个名为 **Site Footer** 的空白区块）。像构建任何页面版块一样进行编辑，例如你的地址、礼拜时间和社交媒体链接，完成后点击 **Exit**（退出）。页脚会出现在所有使用 **Header & Footer**（页眉和页脚）布局的页面底部；在你添加内容之前，访客看到的是默认页脚，包含你深色背景的徽标、教会名称和地址。你的每个网站都有各自的页脚。你也可以在编辑器中的任意页面，通过 **More**（更多）（⋮）> **Edit site footer**（编辑网站页脚）进入页脚。参见[你的网站页脚是一个区块](./blocks.md#your-site-footer-is-a-block)。

## 公告与小组件 {#announcement--widgets}

站点小组件会出现在网站的每个页面上，浮于页面内容之上：

- **Announcement Banner**（公告横幅）-- 位于网站顶部的可关闭横幅，用于发布具有时效性的消息，例如即将举行的活动或礼拜时间变更。
- **Launcher**（快捷启动器）-- 一个悬浮按钮，点击后会打开快速访问菜单，例如奉献、签到或查看周报的链接。

1. 在 Style Settings 下方找到 **Announcement & widgets**（公告与小组件）卡片。
2. 对于 **Announcement Bar**（公告栏），勾选 **Enabled**（启用），并填写 **Text**（文字）、可选的 **Link URL**（链接网址）和 **Link Text**（链接文字），以及 **Background Color**（背景颜色）和 **Text Color**（文字颜色）。设置 **Start Date**（开始日期）和 **End Date**（结束日期），使公告栏仅在该时间段内显示。勾选 **Scroll the text across the bar**（使文字在栏中滚动），可使公告栏保持单行，并让信息（及其链接）从右向左滚动。当访客将鼠标悬停在公告栏上、按住它或通过 Tab 键切换到其链接时，滚动会暂停；若访客设备设置了减少动态效果，则会改为显示常规的换行公告栏。
3. 对于 **Launcher**（快捷启动器），勾选 **Enabled**，然后为每个链接点击 **Add Action**（添加操作）（最多五个），并填写 **Label**（标签）、**URL**（网址）和 **Icon**（图标）。选择其 **Position**（位置）（右下或左下）和 **Color**（颜色）。
4. 点击 **Save**（保存）。

取消勾选 **Enabled** 并点击 **Save**，即可关闭某个小组件。这些小组件适用于你教会的每个网站。

## 重定向与分析 {#redirects--analytics}

**Redirects & analytics**（重定向与分析）卡片（位于 Style Settings 下方）包含两项不相关但常用的设置：

- **Analytics**（分析）-- 添加你的 **GA4 Measurement ID**（GA4 衡量 ID）（格式为 `G-XXXXXXXXXX`），然后点击 **Save**，即可跟踪网站的访客流量。同一 ID 还会跟踪你教会 B1 应用中的页面浏览量（位于 `/mobile` 的会员门户，包括已安装的应用），并以 `display_mode` 标记为 `installed`（已安装）或 `browser`（浏览器），以便你在 Google Analytics 中区分已安装应用的访问和浏览器访问。
- **Redirects**（重定向）-- 将旧的网址路径映射到新路径，这样当你移动或重命名某个页面时，指向它的链接仍能正常工作，而不会出现 404 错误。输入旧的 **From Path**（来源路径）和新的 **To Path**（目标路径），然后点击 **Add**（添加）。重定向会立即保存，并显示在输入字段上方；点击其删除图标即可移除。路径以小写形式保存，以斜杠开头，结尾不带斜杠。两个路径都是必填项，且不能相同，每个教会最多可设置 200 条重定向。重定向的优先级也高于 B1 的内置页面（`/sermons`、`/stream`、`/donate`、`/bible` 和 `/votd`），因此你可以将该地址指向其他地方（例如你自己的讲道页面或 YouTube 频道）。它不会覆盖你在同一地址上自行构建的页面。如果你希望重定向生效，请先删除该页面。

## 自定义 CSS 和 JavaScript {#custom-css-and-javascript}

1. 在 Style Settings 面板中点击 **CSS & Javascript**（CSS 与 JavaScript）。
2. 添加 **Custom CSS**（自定义 CSS），以覆盖默认样式，实现高级自定义。若要针对某个版块或元素，请先在[页面编辑器](./page-editor.md#section-styles)中为其设置 **CSS class**（CSS 类），然后在此处为该类编写规则。
3. 添加 **Custom HTML**（自定义 HTML），用于跟踪代码或其他脚本。除非您已在 [App JavaScript](../settings/mobile-app.md#app-theme) 下为应用单独保存了脚本，否则这些脚本也会加载到您教会的会员应用中。例如，如果您在此添加 Logos RefTagger，则在应用中打开的[新闻](/docs/b1-church/content/news)文章中的圣经引用也会被标记。
4. 使用 **Common CSS Examples**（常用 CSS 示例）和 **Common JavaScript Examples**（常用 JavaScript 示例）版块获取现成的代码片段，然后点击 **Save Changes**（保存更改）。

:::warning
自定义 CSS 功能强大，但如果使用不当，可能会破坏网站布局。大多数教会只需使用内置的颜色、字体和间距设置，即可实现想要的外观。只有在熟悉网页开发的情况下，才应使用自定义 CSS。
:::

:::info
你的网站执行内容安全策略（CSP），会阻止来自其他来源的内联脚本。此处的 **Custom HTML**（自定义 HTML）字段，以及各个页面上的 [HTML 元素](./page-editor.md#using-the-html-element)，是受信任的例外 -- 你在这些位置保存的代码会原样运行，因此请只粘贴来自可信来源的脚本（如分析代码、聊天小组件及类似嵌入内容）。
:::

## 样式主题 {#style-themes}

如果你想要一个快速的起点，可以使用配色方案版块中的 **Suggested Palettes**（推荐配色方案），其中提供了配色协调的预设主题。点击某个方案将其载入，调整你喜欢的任何颜色，然后点击 **Save Palette**。[网站模板](./site-templates.md)也会设置一组配色和字体组合，但仅适用于从未保存过配色方案的网站。

## 外观与多个网站 {#appearance-and-multiple-websites}

如果你的教会运行了[多个网站](./managing-pages.md#multiple-websites)，**Color Palette**（配色方案）、**Fonts**（字体）、**Typography Scale**（字体比例）、**Spacing Scale**（间距比例）、**Navigation**（导航）、**CSS & Javascript**（CSS 与 JavaScript）和 **Site Footer**（网站页脚）的设置将归属于在网站切换器中选中的网站。新网站一开始会显示主网站的样式；你首次为其保存任一此类设置时，它会获得自己的副本，此后两个网站的设置便可能各不相同。

**Logo**（徽标）、**Announcement & widgets**（公告与小组件）以及 **Redirects & analytics**（重定向与分析）设置则由你教会的所有网站共享。

## 后续步骤 {#next-steps}

- [页面管理](./managing-pages.md) -- 构建和组织网站页面
- [文件](./files.md) -- 上传网站所用的媒体资源
