---
title: "播客订阅源"
description: "在 B1 Admin 中将你的讲道发布为播客：查找订阅源网址、为讲道添加音频文件、了解订阅源包含的内容，并将其提交到 Apple Podcasts 或 Spotify。"
---

# 播客订阅源

<div class="article-intro">

B1 Admin 会自动为你的教会生成播客 RSS 订阅源。任何附有直接音频或视频文件的讲道都会成为一集，因此会员可以在 Apple Podcasts、Spotify 或其他任何播客应用中收听你的讲道。无需开启任何功能；你只需为讲道附加音频，并将订阅源网址提交给你希望被收录的目录即可。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要角色的 **Content**（内容）部分中的 **Edit Services**（编辑礼拜）权限。如果你没有访问权限，请参阅[角色与权限](../settings/roles-permissions.md)。
- 至少有一篇讲道带有 **Audio File URL**（音频文件网址）（或直接的 `.mp3`、`.m4a` 或 `.mp4` 文件链接）。没有任何单集的订阅源会被大多数目录拒绝。
- 在[外观](../website/appearance.md#logo-and-branding)中上传你的 **Light Background Logo**（浅色背景徽标）；它将用作播客封面。

</div>

## 查找你的订阅源网址 {#finding-your-feed-url}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Sermons**（讲道），然后点击 **Sermons**。
2. 在右侧栏中，位于 **Playlists**（播放列表）面板下方，找到 **Podcast Feed**（播客订阅源）面板。它会显示你的订阅源地址，该地址以 `/sermons/rss/` 结尾，后接你教会的 ID，并附有提示 "Submit this URL to Apple Podcasts / Spotify. Only sermons with an audio or video file are included."（将此网址提交到 Apple Podcasts / Spotify。仅包含带有音频或视频文件的讲道。）
3. 点击地址旁边的复制图标。"Podcast feed URL copied"（播客订阅源网址已复制）会确认它已进入剪贴板。

该订阅源是公开的，无需登录，因此你可以将其粘贴到任何播客应用中预览，然后再将其提交到任何地方。

## 哪些讲道会被包括 {#which-sermons-are-included}

每当播客应用请求时，订阅源都会根据你的公开讲道库重新生成，因此始终保持最新。一篇讲道会在以下情况下成为一集：

- 它带有 **Audio File URL**（音频文件网址），或其视频链接是以 `.mp3`、`.m4a` 或 `.mp4` 结尾的直接媒体文件。仅嵌入 YouTube、Vimeo 或 Facebook 播放器的讲道会被排除在外，因为播客应用需要可下载的文件。
- 其 **Publish Date**（发布日期）为今天或更早，或者没有发布日期。计划在未来日期发布的讲道会在该日期加入订阅源。

每一集都包含讲道的 **Title**（标题）、**Description**（描述）、**Publish Date**（发布日期）、**Total Sermon Duration**（讲道总时长，显示为该集的时长）以及 **Thumbnail**（缩略图，用作该集的封面）。各集按从新到旧的顺序排列。

:::info
永久直播网址指向的是直播播放器而非文件，因此会被排除在订阅源之外。
:::

## 订阅源标题与封面 {#feed-title-and-artwork}

播客的标题和作者是你在[教会设置](../settings/church-settings.md)中设定的教会名称。节目封面是你在 **Website > Appearance**（网站 > 外观）中上传的 **Light Background Logo**（浅色背景徽标）；播客目录要求封面为正方形且至少 1400x1400 像素，因此宽幅徽标可能会被某些目录拒绝或裁剪。订阅源以英语发布，并归类于 **Religion & Spirituality > Christianity**（宗教与灵修 > 基督教）。

## 为讲道添加音频 {#adding-audio-to-a-sermon}

有三种方式可以将可播放的文件添加到讲道中：

- **粘贴链接。**使用 **Edit**（编辑）打开讲道，将指向单个 MP3 或 M4A 文件的直接链接粘贴到 **Audio File URL (for podcast)**（音频文件网址（用于播客））中，然后点击 **Save**（保存）。该链接必须直接指向文件本身（通常以 `.mp3` 或 `.m4a` 结尾），而不是指向播客页面或订阅源地址。参见[讲道详情](./managing-sermons.md#sermon-details)。
- **上传文件。**打开一篇已保存的讲道，点击 **Audio File URL** 框下方的 **Upload Audio**（上传音频），选择一个 MP3 或 M4A 文件（最大 25 MB），网址会自动填入。点击 **Save**（保存）。
- **导入现有播客。**如果你的讲道已在其他地方以播客形式发布，请选择 **Add Sermon > Bulk Import > Podcast RSS Feed**（添加讲道 > 批量导入 > 播客 RSS 订阅源），即可一次性将各集作为音频讲道导入。参见[导入播客单集](./bulk-import.md#importing-podcast-episodes)。

一篇讲道可以同时拥有视频（供你的网站和应用使用）和音频文件（供订阅源使用）；订阅源会使用音频文件。

## 提交你的订阅源 {#submitting-your-feed}

每个目录只会要求你提供一次订阅源地址，之后会按其自己的时间表检查新单集。

1. **Apple Podcasts** -- 登录 Apple Podcasts Connect，使用 RSS 订阅源添加一个新节目，然后粘贴你的订阅源网址。Apple 会在收录新节目之前对其进行审核。
2. **Spotify** -- 在 Spotify for Podcasters 中，选择添加你已在其他地方托管的播客，然后粘贴你的订阅源网址；你需要通过电子邮件确认所有权。
3. **其他应用和目录**（Amazon Music、Pocket Casts、Overcast 等）-- 每个都有"通过 RSS 添加播客"的选项，可接受相同的网址。

被收录后，新讲道会在每个应用下次读取你的订阅源时出现，通常在讲道发布日期后的几个小时内。

:::tip
在发布之前，为每篇讲道填写 **Total Sermon Duration**（讲道总时长）并设置接近正方形的 **Thumbnail**（缩略图）。播客应用会在其单集列表中显示时长，并将缩略图用作单集封面。
:::

## 播客订阅源、播客导入与播客元素 {#podcast-feed-podcast-import-and-the-podcast-element}

B1 有三项容易混淆的播客功能：

- **播客订阅源**（本页）将*你的*讲道*发布*到播客应用。
- [批量导入](./bulk-import.md#importing-podcast-episodes)中的**播客 RSS 订阅源导入**会将你已有播客中的单集*复制*到你的讲道库中，作为音频讲道。
- [网站页面编辑器](../website/page-editor.md)中的**播客**元素会在你网站的某个页面上显示任何外部订阅源中的单集，而不会将它们添加到你的讲道库中。

## 相关文章 {#related-articles}

- [管理讲道](./managing-sermons.md) -- 添加讲道并附加音频文件
- [批量导入](./bulk-import.md) -- 导入现有播客的单集
- [外观](../website/appearance.md) -- 上传用作播客封面的徽标
- [讲道（会员）](../../b1-church/content/sermons.md) -- 会员如何在应用中收听音频讲道
