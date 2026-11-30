---
title: "无障碍检查器"
description: "运行 B1 Admin 页面编辑器的无障碍检查，在发布之前查找缺失的替代文字、低对比度颜色、标题顺序问题和空链接。"
---

# 无障碍检查器

<div class="article-intro">

页面编辑器内置了无障碍检查功能，可检查页面中最常见、会让使用屏幕阅读器或视力不佳的访客无法正常浏览的问题。它会检查编辑器中的内容，指出需要注意的板块，并告诉你应如何修改。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 在[页面编辑器](./page-editor.md)中打开一个页面或区块
- 你需要 **Edit Content**（content.edit）权限

</div>

## 运行检查 {#running-the-check}

1. 在编辑器工具栏中，点击 **Check accessibility**（检查无障碍）图标（位于 **Add Content**（添加内容）右侧、双臂张开的人形图标）。当页面存在问题时，该图标上会出现一个橙色徽标，显示问题数量，其提示文字为 *N accessibility issues to review*（有 N 个无障碍问题需要检查）。
2. **Accessibility**（无障碍）面板会在右侧打开，副标题为 **Fix these before publishing your page**（发布页面前请先修复这些问题）。顶部栏会以 *N errors*（N 个错误）和 *N warnings*（N 个警告）的形式显示总数。
3. 问题会按以下顺序分组：**Whole page**（整个页面）（属于页面整体的问题，例如缺少 H1），然后是 **Section 1**（板块 1）、**Section 2**（板块 2）等，按页面顺序排列。每个问题都会显示一个规则标签 -- **Missing Alt Text**（缺少替代文字）、**Low Contrast**（低对比度）、**Heading Order**（标题顺序）或 **Empty Link Text**（链接文字为空）-- 以及一句准确说明需要修复什么的话。
4. 点击板块标题旁的 **Show in page**（在页面中显示）（十字准线）图标，编辑器会滚动到该板块并将其高亮显示。
5. 在该板块或元素的设置中修复问题，然后点击 **Save**（保存）。面板会在你编辑时重新检查页面；当没有剩余问题时，它会显示 **No accessibility issues found**（未发现无障碍问题），并附上说明 *Images have alt text, colors meet contrast minimums, and headings are in order.*（图片已有替代文字，颜色符合对比度最低要求，标题顺序正确。）

点击面板标题中的 **X** 即可关闭面板。在你编辑时，工具栏图标上的徽标会持续显示当前的问题数量。

## 检查哪些内容 {#what-is-checked}

### 缺少替代文字（错误）{#missing-alt-text-error}

替代文字是屏幕阅读器在图片位置朗读的内容。检查器会标记以下情况：

- **Image**（图片）、**Text with Photo**（带照片的文字）或 **Card**（卡片）元素带有照片，但 **Photo Label**（照片标签）为空。提示信息：*Image is missing alt text. Add a description so screen readers can convey it.*（图片缺少替代文字。请添加描述，以便屏幕阅读器能够传达其内容。）
- **Gallery**（图库）中的照片没有 **Alt Text**（替代文字）。提示信息：*Gallery image 2 is missing alt text.*（图库图片 2 缺少替代文字。）（并附有该照片在图库中的位置）

要修复此问题，请打开该元素，用简短的短语描述图片 -- 它展示了什么，以及为何放在这里。见证照片被视为装饰性图片，不作检查。

### 低对比度（警告）{#low-contrast-warning}

文字与背景之间需要有足够的对比度才能清楚阅读。对于**Background**（背景）为特定颜色（如 `#336699` 这样的十六进制值，而非调色板色块）的每个板块，检查器会将该板块的 **Text Color**（文字颜色）和 **Heading Color**（标题颜色）与背景进行比较。对比度低于 4.5:1 的会被标记，例如 *Text #EEEEEE on background #FFFFFF has a 1.17:1 contrast ratio, below the 4.5:1 minimum.*（文字 #EEEEEE 与背景 #FFFFFF 的对比度为 1.17:1，低于 4.5:1 的最低要求。）

要修复此问题，请打开该板块的 **Colors**（颜色），从 **Suggested**（建议）选项卡中选择一种组合（这些配色已针对对比度进行了挑选），或选择更深或更浅的自定义颜色。使用调色板色块或图片背景的板块不作检查，因此请自行确保这些板块仍然易于阅读 -- 深色的 **Overlay Color**（叠加颜色）配合较高的 **Background Opacity**（背景不透明度），有助于文字在照片上清晰显示。

### 标题顺序（警告）{#heading-order-warning}

标题为屏幕阅读器用户提供页面的大纲。检查器会按页面顺序读取 **Text**（文字）、**Text with Photo**（带照片的文字）和 **Card**（卡片）的文字以及 **Expandable**（可展开）说明中的标题，并报告以下情况：

- *This page has no H1 heading. Add one top-level heading as the page title.*（此页面没有 H1 标题。请添加一个顶级标题作为页面标题。）（列在 **Whole page** 下）
- *此页面有多个 H1 标题。请只使用一个 H1 作为页面标题。*
- *标题级别从 H2 跳到了 H4。请逐级提高标题级别。*

要修复此问题，请打开文字元素，在富文本工具栏中更改标题样式：页面标题使用一个 **Heading 1**，每个主要部分使用 **Heading 2**，其下使用 **Heading 3**，依此类推。完全没有标题的页面不会被标记。

### 链接文字为空（警告）{#empty-link-text-warning}

没有可朗读内容的链接只会被读作"链接"。检查器会标记以下情况：

- 富文本中的链接内没有任何文字、标题或图片替代文字。提示信息：*A link has no readable text. Add text so its purpose is clear.*（链接没有可读文字。请添加文字，以便清楚说明其用途。）
- **Button Link**（按钮链接）有 **URL** 但没有 **Text**（文字）。提示信息：*This button links to /visit but has no text label.*（此按钮链接到 /visit，但没有文字标签。）（并附有按钮的网址）
- **Card**（卡片）有 **Link URL**（链接网址）但没有 **Title**（标题）和文字。提示信息：*This card links to /groups but has no title or text.*（此卡片链接到 /groups，但没有标题或文字。）（并附有卡片的网址）

要修复此问题，请为按钮或卡片添加说明其去向的标签（例如 "Plan your visit"（规划你的来访），而不是 "Click here"（点击此处）），或从文字中删除多余的链接。

:::info
该检查仅涵盖你的页面内容。你的导航栏、页脚，以及拉取教会数据的元素（讲道、小组、日历）本身已按无障碍标准构建。对于区块，请在编辑器中打开该区块并在那里运行检查。
:::

## 相关文章 {#related-articles}

- [使用页面编辑器](./page-editor.md) -- 检查功能所在的位置，以及如何编辑板块和元素
- [元素参考](./element-reference.md) -- 每个元素的替代文字、标题和链接字段位于何处
- [外观](./appearance.md) -- 选择全站可读的配色组合
