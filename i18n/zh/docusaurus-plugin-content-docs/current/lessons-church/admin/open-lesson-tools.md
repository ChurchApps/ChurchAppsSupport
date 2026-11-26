---
title: "Open Lesson Format 工具"
description: "使用 Lessons.church 的 OLF 和 OLL 构建器撰写、上传、预览、打印和下载 Open Lesson Format 场地数据源以及 Open Lesson List 目录。"
---

# Open Lesson Format 工具

<div class="article-intro">

Lessons.church 提供两款浏览器工具，让您无需手写 JSON 即可处理 Open Lesson Format。**Open Lesson Format Builder**（OLF 构建器）用于编辑单个场地数据源（一节课的版块和行动），**Open Lesson List Builder**（OLL 构建器）则用于编辑由课程系列、研读、课程和场地链接组成的提供方目录。教会在日程上点击 **Preview / Print**（预览 / 打印），或在课程上点击 **Export to OLF**（导出为 OLF）时，也会进入 OLF 构建器。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 阅读 [Open Lesson Format](./open-lesson-format.md) 规范，熟悉其中的字段名称
- 登录 Lessons.church；这些工具位于 `lessons.church/tools/olf` 和 `lessons.church/tools/oll`

</div>

## Open Lesson Format 构建器

打开 `https://lessons.church/tools/olf`。页面包含三个方框。

### 场地详情

输入数据源的标题字段：**Program Name**（课程系列名称）、**Study Name**（学习单元名称）、**Lesson Name**（课程名称）、**Lesson Image**（课程图片，一个网址）、**Lesson Description**（课程描述，使用 Markdown）以及 **Venue Name**（场地名称）。

### 版块

1. 点击 **+ Section**（+ 版块），输入 **Name**（名称），然后点击 **Save**（保存）。
2. 在版块行上，点击 **+ Action**（+ 行动）。在行动表单中：
   - 选择 **Action Type**（行动类型）：**Say**（讲述）、**Do**（操作）、**Play**（播放）或 **Note**（备注）。
   - 可选择输入 **Role (Optional)**（角色（可选）），例如"Leader"（领导者）。数据源会在角色发生变化的第一个行动中记录该角色。
   - 对于 Say、Do 和 Note，请在 Markdown 编辑器中撰写内容。对于 Play，请输入 **Display Name**（显示名称）并添加文件。
   - 对于 Play 行动，点击 **Add File**（添加文件），填写 **Name**（名称）、**URL**（文件的直接链接），并在 **Video Details**（视频详情）下填写可选的 **Thumbnail**（缩略图）、**Stream URL**（在浏览器中播放的 Vimeo 或 YouTube 链接）、**Loop Video**（循环播放视频）和 **Seconds**（秒数，即时长；循环播放时隐藏）。保存文件，如需幻灯片则重复此步骤。
3. 在行动上点击 **Save**（保存）。它会出现在版块下方，并显示其类型、内容预览和文件数量。
4. 使用上下箭头重新排列版块和行动。点击版块或行动的名称即可编辑或删除。

### OLF 文件

- **Upload**（上传）-- 将计算机上现有的 `.json` 数据源加载到构建器中。
- **Download**（下载）-- 将当前数据源保存为 `olf.json`。
- **Print Preview**（打印预览）-- 打开教会使用的同一打印对话框，提供 **Lessons.church**、**Color Coded**（彩色编码）和 **Script**（脚本）格式。
- **Play Media**（播放媒体）-- 通过演示者模式播放每个 Play 行动的文件，以检查网址是否有效。

当前数据源的 JSON 会显示在按钮下方，并会随您的编辑而更新。

### 通过网址加载数据源

在网址后添加 `?feedUrl=` 并跟上经过编码的数据源网址，即可直接打开托管的数据源，例如 `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`。这正是课程 **Share**（分享）菜单中的 **Export to OLF** 项目，以及日程上 **Preview / Print** 按钮所做的事情。编辑已加载的数据源不会更改原始来源；请将其下载下来以保存您的更改。

## Open Lesson List 构建器

打开 `https://lessons.church/tools/oll`，以构建外部提供方发布在其 API 网址上的目录。

1. 点击 **+ Program**（+ 课程系列），输入 **Id**（ID）、**Name**（名称）、**Image**（图片）和 **Description**（描述，使用 Markdown）。在您的目录中，ID 必须唯一并长期保持稳定，因为教会的日程会保存这些 ID。
2. 在课程系列行上，点击 **+ Study**（+ 学习单元），并填写相同的四个字段。
3. 在学习单元行上，点击 **+ Lesson**（+ 课程）。除了 **Id**、**Name**、**Image** 和 **Description** 之外，课程还有 **Parent take-home**（家长带回家的内容）字段：**Bottom line**（核心要点）、**Verse**（经文）、**Question**（问题）和 **Optional note**（可选备注）（使用 Markdown）。如果您没有提供给家长的内容，请将其留空。
4. 在课程行上，点击 **+ Venue**（+ 场地），并输入场地的 **Id**、**Name** 和 **API Url**（API 网址，即返回该场地 OLF 数据源的地址）。
5. 使用箭头重新排列任意层级；点击名称即可编辑或删除。
6. 在 **OLL File**（OLL 文件）下，点击 **Download**（下载）以保存 `lessons.json`，或点击 **Upload**（上传）以继续编辑已保存的目录。`?feedUrl=` 在这里同样适用。

将下载的文件托管在公开网址上，并将该网址作为提供方的 **API URL**（API 网址）提供给教会（参见[第三方提供方](./third-party-providers.md)）。

:::warning
这两款工具完全在您的浏览器中运行。内容不会保存到 Lessons.church；刷新页面会丢弃未保存的工作，因此请经常下载。
:::

## 相关文章

- [Open Lesson Format](./open-lesson-format.md)——逐字段规范
- [第三方提供方](./third-party-providers.md)——教会如何添加您的目录
- [志愿者指南](../presenting/volunteer-guides.md)——打印预览中的打印格式
