---
title: "管理附加内容"
description: "在 Lessons.church 管理后台中维护一个共享的敬拜歌曲、游戏和季节性视频库，使任何课程都能通过附加内容操作加入这些内容。"
---

# 管理附加内容

<div class="article-intro">

附加内容是不与某一节课程绑定的媒体：敬拜歌曲、经文歌曲、游戏，以及圣诞或复活节视频。它们存放在 **Admin** 下的一个库中，可通过 **Add-on**（附加内容）操作放入任何场地，因此同一套敬拜曲目可在每个学习单元中重复使用。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 拥有 Lessons.church 的管理员权限（参见[管理概览](./index.md)）
- 视频已上传至 Vimeo，或文件已准备好上传

</div>

## 打开附加内容库

1. 打开 **Admin**。
2. 在次级菜单中，点击 **Add-ons**（附加内容）。**Add-ons Library**（附加内容库）会列出每个附加内容及其类别。

## 添加附加内容

1. 点击 **Add New Add-on**（添加新附加内容）。
2. 填写 **Edit Add-on**（编辑附加内容）表单：
   - **Category**（类别）-- 以下之一：**Slow Worship**（慢速敬拜）、**Slow Worship with Actions**（带动作的慢速敬拜）、**Fast Worship**（快速敬拜）、**Fast Worship with Actions**（带动作的快速敬拜）、**Scripture Song**（经文歌曲）、**Scripture Song with Actions**（带动作的经文歌曲）、**Game**（游戏）、**Christmas**（圣诞）或 **Easter**（复活节）。类别会与附加内容一同显示在所有列出它的位置。
   - **Name**（名称）-- 必填。
   - **Add-on Type**（附加内容类型）-- Vimeo 视频选择 **External Video**（外部视频），上传的视频、图片或文档选择 **File**（文件）。
   - 对于 **External Video**：将 **Provider**（提供商）保持为 **Vimeo**，输入 **Video Id**（视频 ID），如需重复播放，请设置 **Looping Video**（循环视频）。
   - 对于 **File**：点击 **Choose File**（选择文件）并选择文件。保存时上传。
   - **Add-on Image**（附加内容图片）-- 点击图片框上传并裁剪 16:9 的缩略图。它会在课程页面上用作该附加内容的缩略图。
3. 点击 **Save**（保存）。

## 编辑或删除

在库中点击某个附加内容即可重新打开表单。修改任何字段后点击 **Save**，或点击删除（垃圾桶）按钮将其移除。

## 在课程中使用附加内容

在场地的结构页面上，添加一个操作，将 **Action Type**（操作类型）设为 **Add-on**，然后选择该附加内容。它的播放方式与课程中的 Play 操作完全相同，可用于呈现者模式和 FreePlay。参见[构建场地内容](./sections-roles-actions.md)。

:::info
附加内容在整个库中共享，并不限于某个课程系列。教会不会直接浏览附加内容库；他们只会通过使用它们的课程看到这些附加内容。
:::

## 相关文章

- [构建场地内容](./sections-roles-actions.md)——附加内容操作
- [管理文件与媒体](./managing-files.md)——特定课程的文件
