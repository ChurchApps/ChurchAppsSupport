---
title: "在您自己的网站上嵌入 B1"
description: "通过列出您的网站并粘贴嵌入代码，即可在您自行托管的网站中展示 B1 奉献表单、独立表单或日历。"
---

# 在您自己的网站上嵌入 B1

<div class="article-intro">

如果您的教会主网站并非使用 B1 构建，您仍可以在其中放入三种 B1 页面：奉献表单、任意独立表单以及任意日历。访客无需离开您的网站即可奉献、填写表单或浏览活动。您只需告诉 B1 哪个网站是您的，复制一小段代码，然后粘贴到页面中即可。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 您的网站必须通过 `https` 加载，并且您需要一种方式将 HTML 粘贴到其中。大多数网站构建工具都有可用于此的 HTML、代码或嵌入模块。
- 您需要 **Edit Content**（编辑内容）权限才能打开网站页面屏幕和日历页面，并且需要 **Edit Church Settings**（编辑教会设置）权限才能保存网站列表。请参阅[角色与权限](../settings/roles-permissions.md)。
- 在嵌入奉献表单之前，请先设置[在线奉献](../donations/online-giving-setup.md)。

</div>

## 何时使用 {#when-to-use-it}

当您的教会网站使用其他工具构建，而您希望奉献、报名表或活动日历作为页面的一部分显示在其中时，请使用嵌入功能。

- 如果您的网站是 B1 网站，则无需此页面。请改在[页面编辑器](./page-editor.md)中添加 **Donation**（奉献）、**Form**（表单）或 **Calendar**（日历）元素。
- 普通链接或二维码在任何网站上仍然可用。请参阅[分享您的奉献链接](../donations/online-giving-setup.md#sharing-your-giving-link)和[使用二维码分享表单](../forms/creating-forms.md#sharing-a-form-with-a-qr-code)。

## 步骤 1：列出您的网站 {#step-1-list-your-website}

B1 只允许您列出的网站在框架中显示您的页面。在您的网站列入名单之前，嵌入内容在该处将保持空白。这样可以防止其他网站将您的奉献表单放入它们自己的页面中。

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Website**（网站），然后点击 **Pages**（页面）。
2. 在右侧面板中，位于 **Show Login** 和 **Disable Public Website** 开关下方，找到 **Embed on your website**（在您的网站上嵌入）。
3. 在 **Websites allowed to embed your pages**（允许嵌入您页面的网站）中，输入您网站的地址，例如 `yourchurch.org`。每个网站单独占一行。
4. 点击 **Save**（保存）。提示 *Saved. Embeds can take a minute to pick up the change.*（已保存。嵌入内容可能需要一分钟才能获取此更改。）即表示保存成功。

您可以输入的内容：

- **仅域名。** 如果您粘贴的是完整地址，例如 `https://www.yourchurch.org/give`，B1 只会保留 `yourchurch.org`。
- **包括子域名。** 列出 `yourchurch.org` 也涵盖 `www.yourchurch.org` 以及任何以 `.yourchurch.org` 结尾的其他地址。
- **最多 10 个网站。** 超出的条目会列在 *Only 10 websites can be listed. Not saved:*（最多只能列出 10 个网站。未保存：）之下。
- **仅限网站地址。** 其他任何内容，例如 IP 地址或不含点的名称，会列在 *Not a website address, so not saved:*（不是网站地址，因此未保存：）之下。

若要关闭嵌入功能，请清空输入框并点击 **Save**。

:::info
该列表属于您的整个教会，而非某一个网站。如果您拥有[多个 B1 网站](./managing-pages.md#multiple-websites)，仍然只保留一份列表，并且嵌入代码始终指向您教会的主 B1 地址。
:::

## 步骤 2：复制嵌入代码 {#step-2-copy-the-embed-code}

每个嵌入内容都有各自的代码。请从与您想展示的内容相对应的位置打开它：

| 要嵌入的内容 | 查找代码的位置 |
|---|---|
| 您的奉献表单 | 在 **Website > Pages** 屏幕上，点击 **Embed on your website** 标题旁边的 **Giving form embed code**（奉献表单嵌入代码） |
| 表单 | 从 **Forms**（表单）中打开该表单，然后点击其页面左侧的 **Embed code**（嵌入代码）。只有未归档的独立表单才有此功能 |
| 日历 | 从 **Calendars**（日历）中打开该日历，然后点击 **Embed code**，位于 **Import .ics** 和 **Print** 旁边 |

**Embed code** 对话框会显示该项目的代码。点击 **Copy**（复制）（按钮会变为 **Copied**（已复制）），然后点击 **Close**（关闭）。

如果您尚未列出网站，对话框会提示 *Your website is not on the allowed list yet, so this embed will stay blank there.*（您的网站尚未列入允许名单，因此此嵌入内容将在该处保持空白。）。点击 **Add your website**（添加您的网站）即可跳转到步骤 1 中的输入框。

## 步骤 3：粘贴到您的网站中 {#step-3-paste-it-into-your-website}

在您网站的编辑器中，于奉献表单、表单或日历应出现的位置添加 HTML 或嵌入模块，粘贴代码，然后发布页面。

代码包含两部分：一个显示 B1 页面的 `<iframe>`，以及一个用于将框架调整为适合其内容大小的简短 `<script>`。请原样粘贴这两部分。

- 如果您的网站构建工具移除了脚本，嵌入内容仍可正常使用。框架会保持其初始高度（奉献为 900 像素，表单为 800 像素，日历为 720 像素），内容较高时则会滚动。
- 同一页面上可以放置多个嵌入内容。

### 预设奉献表单 {#presetting-the-giving-form}

奉献表单接受与[奉献链接](../donations/online-giving-setup.md#links-with-a-preset-fund-and-amount)相同的选项。将它们添加到代码 `src` 中地址的末尾：

`https://yoursubdomain.b1.church/embed/donate?fundId=FUND_ID&amount=25&recurring=1`

`fundId` 用于选择基金，`amount` 用于填入金额，`recurring=1` 会将表单打开为定期奉献。可以只使用其中一个，也可以三个都使用。

## 每种嵌入内容的显示效果 {#what-each-embed-shows}

每个嵌入内容都以白色背景显示，并使用您教会的颜色和字体，周围不会出现 B1 网站的其他部分：没有页眉、页脚、横幅或分析代码。嵌入的页面不会被搜索引擎索引。

访客始终被视为访客。嵌入内容从不会让任何人登录，也从不显示成员自己的信息，即使该人员在同一浏览器中已登录您的 B1 网站也是如此。从嵌入内容中通向外部的链接会在新标签页中打开，因此您的网站会保持在屏幕上。

- **奉献表单** -- 访客奉献表单，与未登录的访客在 `/donate` 看到的表单相同。已保存的付款方式和奉献历史仍保留在您的 B1 网站上。
- **表单** -- 表单的名称、标题图片、说明和问题，提交后会显示其感谢信息。[可用日期](../forms/form-access.md)仍然适用。请嵌入**公开**表单：**受限**表单会显示登录链接而非其问题，该链接会在新标签页中打开您的 B1 网站。
- **日历** -- 日历及其活动。点击某个活动会在框架内的对话框中打开其详细信息。

## 如果您的公开网站已禁用 {#if-your-public-website-is-disabled}

开启了[禁用公开网站](./managing-pages.md#what-disabling-the-public-website-does)的教会仍然可以使用嵌入功能。一旦至少有一个网站列入名单，奉献表单、表单和日历的嵌入内容便会提供给未登录的访客。在此之前，它们会像其他所有隐藏页面一样被引导至登录屏幕，而嵌入内容将保持空白。

## 故障排除 {#troubleshooting}

- **框架空白。** 您的网站未列入名单，或者您是在一分钟之内添加的。请对照浏览器地址栏中的地址，检查 **Websites allowed to embed your pages** 中的拼写，等待一分钟后重新加载。同时请确认您的页面通过 `https` 加载。
- **仅在网站构建工具中框架空白。** 有些构建工具会在自己的框架中显示粘贴的 HTML，而该框架来自与您的网站不同的域名。如果嵌入内容在已发布的页面上正常，但在构建工具中不显示或完全不显示，请尝试将构建工具用于提供该框架的域名也添加到您的列表中。
- **框架不调整大小，或带有自己的滚动条。** 您的网站构建工具移除了脚本，因此框架保持在初始高度。请使用允许脚本的模块，或修改代码中的 `height` 数值以适应您的页面。
- **框架空白，且您的公开网站已禁用。** 请至少列出一个网站。请参阅[如果您的公开网站已禁用](#if-your-public-website-is-disabled)。
- **表单显示登录链接。** 该表单为**受限**。请在表单设置中将 **Form Access**（表单访问）改为 **Public**（公开），以便访客可以通过嵌入内容填写表单。
- **表单上没有 Embed code 链接。** 只有独立表单才有此链接，已归档的表单则没有。

## 相关文章

- [管理页面](./managing-pages.md) -- 网站页面屏幕，包括 **Disable Public Website** 开关
- [在线奉献设置](../donations/online-giving-setup.md) -- 奉献链接、预设基金和定期奉献
- [创建表单](../forms/creating-forms.md) -- 构建独立表单并分享
- [精选日历](../calendars/curated-calendar.md) -- 分享日历的其他方式
