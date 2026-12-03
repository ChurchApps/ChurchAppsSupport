---
title: "管理文件和媒体"
description: "使用文件包、资源、变体、素材和外部 Vimeo 视频，将视频、幻灯片和可打印材料上传到 Lessons.church 课程系列、学习单元或课程中。"
---

# 管理文件和媒体

<div class="article-intro">

课程使用的每个视频、幻灯片组和可打印材料，都保存在课程系列、学习单元或课程的**Files**（文件）标签中。文件按文件包（教会下载的 zip 压缩包）、资源（一个逻辑项目，例如 "Lesson 1 Video"（第 1 课视频））以及保存实际文件的变体和素材进行组织。本指南说明其结构，以及在每个层级上如何上传。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 拥有 Lessons.church 的管理员权限（参见[管理后台概览](./index.md)）
- 准备好文件：视频使用 MP4 或 WebM，幻灯片使用 JPEG 或 PNG，可打印材料使用 PDF

</div>

## 打开文件标签 {#opening-the-files-tab}

1. 在 **Admin**（管理）中，选择左侧栏中的某个课程系列。若要在学习单元或课程层级工作，请点击学习单元卡片或课程行。
2. 在右侧面板中，点击 **Files**（文件）标签。标题会显示该项目的名称，后接 **Files**（例如 "Lesson 1 Files"（第 1 课文件））。

在课程系列层级附加的文件，可供该课程系列中的每节课程使用；学习单元层级的文件则供该学习单元中的每节课程使用。请在合适的最低层级附加文件。

## 文件的组织方式 {#how-files-are-organized}

- **Bundle**（文件包）-- 一组命名的资源，例如 "Lesson 1 Media"（第 1 课媒体）或 "Printables"（可打印材料）。Lessons.church 会为每个文件包生成一个 zip 文件，该 zip 即为课程页面上场地 **Downloads**（下载）列表中显示的内容。
- **Resource**（资源）-- 文件包中的一个项目，例如 "Countdown Video"（倒计时视频）或 "Memory Verse Slides"（背诵经文幻灯片）。Play（播放）和 Download（下载）操作都指向资源。
- **Variant**（变体）-- 资源的一个可下载版本，例如全分辨率 MP4 或 PDF。变体会提供下载，并在没有素材时供播放器使用。
- **Asset**（素材）-- 仅供播放器使用的单张幻灯片或片段。包含多个图片素材的资源会在[演示者模式](../presenting/presenter-mode.md)中作为幻灯片放映播放；Play 操作可以指向某一个素材，也可以指向**All**（全部）素材。
- **External Video**（外部视频）-- 通过 ID 引用、而非上传的 Vimeo 视频。Lessons.church 会对其进行流式播放，并保持下载链接有效。

## 添加文件包 {#adding-a-bundle}

1. 点击 Files 标题中的 **+** 图标（**Add Bundle or External Video**（添加文件包或外部视频）），然后选择 **Add Bundle**（添加文件包）。
2. 输入 **Bundle Name**（文件包名称），然后点击 **Save**（保存）。

该文件包会显示在 **Bundles**（文件包）下，并带有一行状态：在有文件之前显示 **No zip yet**（尚无 zip），生成 zip 期间显示 **Rebuild queued**（已排队重建），完成后显示 **Zip ready**（zip 已就绪），并附上生成时间、大小以及 **Download**（下载）链接。

## 添加资源 {#adding-a-resource}

1. 展开某个文件包，点击其 **Add Resource**（添加资源）（+）图标。
2. 选择 **Bundle**（文件包）（你可以在此层级或更高层级将资源移到另一个文件包），输入 **Resource Name**（资源名称），并仅在应重复播放、直到讲员切换到下一项为止的背景循环视频上，将 **Looping Video**（循环视频）设为 **Yes**（是）。
3. 点击 **Save**（保存）。该资源会出现在文件包中。

## 添加变体和素材 {#adding-variants-and-assets}

展开某个资源，点击其 **Add Variant or Asset**（添加变体或素材）（+）图标。菜单提供以下选项：

- **Add Variant (for download/player)**（添加变体（用于下载/播放器））-- 打开 **Edit Variant**（编辑变体）。输入 **Variant Name**（变体名称）（例如 "PDF" 或 "1080p"）；如果该文件应供播放器使用但不列入下载，请将 **Hidden**（隐藏）设为 **Yes**（是）；点击 **Choose File**（选择文件），选择文件，然后点击 **Save**（保存）。上传进度条运行完毕后，变体即被保存。
- **Add Asset (for player only)**（添加素材（仅用于播放器））-- 打开 **Edit Asset**（编辑素材）。输入 **Order**（顺序）和 **Asset Name**（素材名称），选择文件并保存。表单会重新打开，以便你添加下一张幻灯片；完成后点击 **Cancel**（取消）。
- **Bulk Add Asset**（批量添加素材）-- 打开 **Bulk Add Assets**（批量添加素材）。点击 **Choose Files**（选择文件），一次选择多张图片，然后点击 **Save**（保存）。每个文件都会成为一个以其文件名命名的素材，编号接在已有素材之后。

点击变体或素材的名称，即可重命名、替换其文件或删除它。

:::tip
对于幻灯片组，请将幻灯片导出为带编号的 JPEG，并使用 **Bulk Add Asset**。Lessons.church 会按你选择的顺序排列它们，因此请在上传前将文件命名为 01、02、03。
:::

## 添加外部视频 {#adding-an-external-video}

1. 点击 Files 标题中的 **+** 图标，然后选择 **Add External Video (Beta)**（添加外部视频（测试版））。
2. 输入 **Video Name**（视频名称），将 **Provider**（提供方）保持为 **Vimeo**，粘贴 Vimeo 的 **Video Id**（视频 ID）（视频网址中的数字），如果应重复播放，请设置 **Looping Video**（循环视频）。
3. 点击 **Save**（保存）。该视频会显示在 **External Videos**（外部视频）下，并可在 Play 操作中作为 **Resource**（资源）选择，播放时将从 Vimeo 进行流式传输。

## 重建 zip {#rebuilding-a-zip}

当文件包中的文件发生变化时，其 zip 会在后台重新生成。如果教会报告下载内容过时，请点击该文件包的 **Rebuild Zip**（重建 zip）（刷新）图标。消息会确认重建已排队；通常几分钟内即可完成。

## 删除 {#deleting}

打开某个文件包、资源、变体或素材，然后使用其删除按钮。删除文件包或资源会移除其中的所有内容，因此确认提示会在继续之前向你发出警告。

## 相关文章 {#related-articles}

- [构建场地内容](./sections-roles-actions.md) -- 将 Play 和 Download 操作指向这些资源
- [下载与材料](../presenting/downloads.md) -- 教会如何看到你发布的文件包
- [管理附加内容](./managing-add-ons.md) -- 在每个课程系列中共享的媒体
