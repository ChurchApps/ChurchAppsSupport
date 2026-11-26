---
title: "播放列表"
description: "在 B1 Admin 中将讲道按系列分组，方便你的 B1.church 网站访客和会员应用的用户按顺序浏览和跟随每个讲道系列。"
---

# 播放列表

<div class="article-intro">

播放列表让你将讲道整理为系列或合集。当访客在你的 B1.church 网站或会员应用中浏览讲道库时，播放列表可帮助他们找到并按正确顺序跟随完整的讲道系列。播放列表的缩略图也会代替其中没有自身图片的讲道作为封面。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要在角色的 **Content**（内容）部分拥有 **Edit Services**（编辑礼拜）权限。如果你没有访问权限，请参阅[角色与权限](../settings/roles-permissions.md)。
- 准备好播放列表的标题、描述，以及 16:9 的缩略图（建议尺寸为 1280x720 像素）

</div>

## 查看播放列表 {#viewing-playlists}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Sermons**（讲道），然后点击 **Sermons**。
2. 在 **Sermons** 页面右侧的栏中找到 **Playlists**（播放列表）面板（位于 **Podcast Feed**（播客订阅源）面板上方）。
3. 面板会按标题列出你的播放列表，最新的 **Publish Date**（发布日期）排在最前，**Playlists** 标题旁显示数量。当播放列表超过五个时，列表上方会出现 **Search playlists...**（搜索播放列表...）输入框；它会同时匹配标题和描述。若没有符合条件的结果，会显示"No playlists match your search"（没有符合搜索条件的播放列表）。

将鼠标悬停在某个播放列表上，即可显示其 **Edit**（编辑）按钮。

## 创建播放列表 {#creating-a-playlist}

1. 点击 **Playlists** 面板顶部的 **Add playlist**（添加播放列表）；若你还没有任何播放列表，则点击空面板中的 **Create First Playlist**（创建第一个播放列表）。面板上方会打开 **Create New Playlist**（创建新播放列表）表单。（如果讲道表单已打开，它会关闭。）
2. 在 **Basic Information**（基本信息）下，输入 **Playlist Title**（播放列表标题），例如讲道系列的名称，如 "Faith Foundations"（信仰根基）或 "Summer in the Psalms"（夏季诗篇）；并输入 **Description**（描述），向访客简要介绍该系列。
3. 在 **Publishing & Schedule**（发布与排程）下，设置 **Publish Date**（发布日期）。新播放列表默认为今天的日期。请参阅下方的[发布日期的作用](#what-the-publish-date-does)。
4. 在 **Thumbnail Image**（缩略图）下，点击 **Add Thumbnail**（添加缩略图）。图片编辑器会在表单上方打开：选择图片，将其裁剪为 16:9，然后点击其保存按钮。表单会显示新图片，按钮变为 **Change Thumbnail**（更换缩略图）。表单中会显示"Recommended size: 1280x720 pixels (16:9 aspect ratio)"（建议尺寸：1280x720 像素（16:9 宽高比））。
5. 点击 **Save**（保存）以创建播放列表，或点击 **Cancel**（取消）放弃。

:::tip
请先创建播放列表，再添加讲道。这样你在添加讲道时就可以直接将其分配到正确的播放列表，而无需事后重新整理。
:::

## 编辑播放列表 {#editing-a-playlist}

1. 将鼠标悬停在 **Playlists** 面板中的某个播放列表上，然后点击 **Edit**（编辑）。**Edit Playlist**（编辑播放列表）表单会在面板上方打开。
2. 更改任意字段。如需裁剪新图片，请使用 **Change Thumbnail**（更换缩略图）。
3. 点击 **Save**（保存），或点击 **Cancel**（取消）以保留该播放列表原样。

## 删除播放列表 {#deleting-a-playlist}

1. 使用 **Edit** 打开该播放列表，然后点击 **Delete**（删除）。
2. 确认"Are you sure you wish to delete this playlist?"（你确定要删除此播放列表吗？）。

删除播放列表不会删除其中的讲道。这些讲道会保留在你的讲道库中，并在讲道列表中显示 **No Playlist**（无播放列表），因此你可以逐一打开它们，并将其分配到其他播放列表。若你不想保留这些讲道，请使用[删除所选](./managing-sermons.md#deleting-several-sermons-at-once)将其本身删除。

## 发布日期的作用 {#what-the-publish-date-does}

播放列表的 **Publish Date**（发布日期）决定播放列表的排序（B1 Admin 和会员应用中均为最新的排在最前），并会显示在应用中该系列旁边。它不会隐藏播放列表：保存后播放列表会立即显示。若要将某个系列延迟到开播日再显示，请改为为其*讲道*设置未来的 **Publish Date**——在其自身的发布日期到达之前，讲道会一直不出现在你的网站、应用和播客订阅源中。参见[讲道详情](./managing-sermons.md#sermon-details)。

## 将讲道添加到播放列表 {#adding-sermons-to-a-playlist}

当你[添加或编辑讲道](./managing-sermons.md)时，可使用 **Playlist**（播放列表）下拉菜单将其分配到播放列表（或保持为 **None**（无））。分配到同一播放列表的所有讲道会归为一组，并按最新的排在最前显示在你的网站和应用中。若要让某场讲道也出现在第二个系列中，请打开它并使用 **Add to another playlist**（添加到其他播放列表），这会在该播放列表中保存该讲道的一份副本。

:::info
你也可以在[批量导入](./bulk-import.md)过程中将讲道分配到播放列表。在点击 **Import** 之前，请从 **Import Into Playlist**（导入到播放列表）下拉菜单中选择一个播放列表；此处必须选择播放列表。
:::

## 播放列表在会员端的显示方式 {#how-playlists-appear-to-members}

播放列表会以可浏览合集的形式显示在你的 B1.church 网站和会员应用中。访客可以：

- 一览所有可用的讲道系列，每个系列都带有其缩略图
- 点击进入某个播放列表，按最新排在最前的顺序查看该系列中的所有讲道
- 按顺序观看或收听讲道

请参阅[讲道（会员）](../../b1-church/content/sermons.md)了解会员视图。

## 相关文章 {#related-articles}

- [管理讲道](./managing-sermons.md) -- 将单场讲道添加到播放列表
- [批量导入](./bulk-import.md) -- 导入多场讲道并将其分配到播放列表
- [播客订阅源](./podcast-feed.md) -- 将你的讲道发布为播客
