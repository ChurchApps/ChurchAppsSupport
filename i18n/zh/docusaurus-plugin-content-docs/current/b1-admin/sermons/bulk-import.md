---
title: "批量导入"
description: "将 YouTube 频道或 Vimeo 频道中的讲道视频，或播客 RSS 订阅源中的单集，批量导入 B1 Admin，然后将其整理到播放列表中。"
---

# 批量导入

<div class="article-intro">

批量导入页面让你可以通过从 YouTube 或 Vimeo 频道导入视频，或从播客 RSS 订阅源导入单集，快速填充你的讲道库。与逐个添加讲道相比，这是引入现有讲道内容最快的方式。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要在角色的 **Content**（内容）部分拥有 **Edit Services**（编辑礼拜）权限。如果你没有访问权限，请参阅[角色与权限](../settings/roles-permissions.md)。
- 至少创建一个[播放列表](./playlists.md)，用于存放导入的讲道；没有播放列表，导入将无法运行
- 准备好你的 YouTube 频道 ID、Vimeo 频道名称或播客订阅源地址

</div>

## 选择导入来源 {#choosing-your-source}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Sermons**（讲道），然后点击 **Sermons**。点击 **Add Sermon**（添加讲道），并从菜单中选择 **Bulk Import**（批量导入）。页面会打开在 **/sermons/bulk**。
2. 在 **Choose Import Source**（选择导入来源）下，你会看到三个选项：
   - **YouTube** -- "从你的 YouTube 频道或播放列表导入视频"
   - **Vimeo** -- "从你的 Vimeo 账户或展示集导入视频"
   - **Podcast RSS Feed**（播客 RSS 订阅源）-- 从播客订阅源导入单集，作为音频讲道
3. 点击你的讲道所在平台的选项（或点击其描述下方的 **Import from YouTube**、**Import from Vimeo** 或 **Import from Podcast Feed**）。点击页面顶部的 **Back**（返回）可回到来源选择页面。

:::tip
如果你的视频分布在多个平台上，可以随时返回并切换来源。
:::

## 导入前的准备 {#before-you-import}

导入视频之前，你至少需要一个播放列表来整理它们。如果你还没有创建任何播放列表：

1. 返回 **Sermons** 页面，找到 **Playlists**（播放列表）面板。
2. 点击 **Create First Playlist**（创建第一个播放列表），填写标题、描述、发布日期和缩略图。
3. 点击 **Save**（保存），然后通过点击 **Add Sermon**（添加讲道）并选择 **Bulk Import**（批量导入）返回批量导入页面。

有关创建和管理播放列表的详细说明，请参阅[播放列表](./playlists.md)。

## 从 YouTube 导入 {#importing-from-youtube}

1. 选择 **YouTube**，并输入你的 **YouTube Channel ID**（YouTube 频道 ID）-- 以 `UC` 开头的 ID，例如 `UCfiDl90gAfZMkgbeCqX1WiA`。这不是你的频道名称、@ 用户名或网址。在 YouTube Studio 中，打开 **Settings > Channel > Advanced settings**（设置 > 频道 > 高级设置），然后复制 **Channel ID**（频道 ID）。
2. 点击 **Fetch**（获取）（处理期间显示 **Fetching...**（获取中...））。B1 会读取频道中的视频，最新的排在前面，最多读取最近的 250 个。如果无法加载视频或频道中没有视频，会显示 "Couldn't load videos. Check the channel ID and try again."（无法加载视频。请检查频道 ID 后重试。）或 "No videos were found for this channel."（此频道中未找到视频。）
3. 表格会列出视频，每个视频都有 **Import**（导入）复选框和 **Title**（标题）。勾选你想导入的每个视频旁边的复选框。
4. 从 **Import Into Playlist**（导入到播放列表）下拉菜单中选择一个播放列表。
5. 点击 **Import**（导入）。完成后你会返回到来源选择页面，讲道会出现在你的讲道库中。

每个导入的视频都会成为一篇讲道，包含其标题、描述、发布日期和缩略图，并通过视频 ID 链接到 YouTube。标题和描述中的特殊字符（例如 `&`、撇号和引号）会按原样显示，而不会变成 `&amp;` 之类的编码。

:::note
YouTube 导入不会带入每个视频的时长，因此这些讲道在你打开并设置之前不会有 **Total Sermon Duration**（讲道总时长）。请在讲道的 **Edit Sermon**（编辑讲道）表单上使用 **Fetch** 填入时长，或直接输入。
:::

## 从 Vimeo 导入 {#importing-from-vimeo}

1. 选择 **Vimeo**，并输入你的 **Vimeo Channel ID**（Vimeo 频道 ID）。此导入读取的是 Vimeo *频道*：输入频道网址的最后一部分，例如对于 `vimeo.com/channels/staffpicks`，输入 `staffpicks`。仅存在于你的账户或展示集中、而不在频道中的视频不会被找到；请先在 Vimeo 上将它们添加到频道。
2. 点击 **Fetch**（获取）。B1 会读取频道的每一页，最新的排在前面。如果无法加载频道或频道中没有视频，页面会显示相应提示。
3. 在 **Import**（导入）下勾选你想要的视频，从 **Import Into Playlist**（导入到播放列表）中选择播放列表，然后点击 **Import**（导入）。

每个导入的视频都会成为一篇讲道，包含其标题、描述、发布日期、缩略图和时长，并通过视频 ID 链接到 Vimeo。

## 视频导入之后 {#what-to-expect-after-a-video-import}

如果你在未选择播放列表的情况下点击 **Import**，会出现 "Please select a playlist"（请选择播放列表）；如果未勾选任何视频，则会出现 "Check at least one video to import."（请至少勾选一个视频进行导入。）点击 **Cancel**（取消）即可离开而不导入。

YouTube 和 Vimeo 导入不会检查视频是否已在你的讲道库中。重复执行同一次导入会为每个你勾选的视频创建第二份副本，因此在重复导入时只勾选新视频，或之后使用[删除所选](./managing-sermons.md#deleting-several-sermons-at-once)移除多余副本。

:::info
如果你正从其他平台迁移，批量导入是快速上手的理想方式。今后如需逐个添加讲道，请改用[管理讲道](./managing-sermons.md)页面。
:::

## 导入播客单集 {#importing-podcast-episodes}

如果你的讲道以播客形式发布（Spotify for Podcasters / Anchor、Buzzsprout、Podbean 等），你可以将其中的单集导入为音频讲道。

1. 选择 **Podcast RSS Feed**，并将订阅源地址粘贴到 **Podcast Feed URL** 中。以下是各平台查找该地址的位置：
   - **Spotify for Podcasters (Anchor)** -- **Settings** > **Availability** > **RSS distribution**。地址格式类似 `https://anchor.fm/s/…/podcast/rss`。
   - **Buzzsprout** -- 你的播客仪表板上的 **RSS Feed** 链接。
   - 大多数其他托管平台会在播客的设置或发布页面中显示 RSS 订阅源地址。
2. 点击 **Fetch**（获取）。播客的名称和封面会显示在单集表格上方（列为 **Import**（导入）、**Title**（标题）、**Publish Date**（发布日期）），最多显示最近的 200 集。如果无法加载订阅源、它不是 RSS 播客订阅源，或其大小超过 5 MB，会显示 "Couldn't load the feed. Check the address and try again."（无法加载订阅源。请检查地址后重试。）；如果订阅源中的单集没有任何媒体文件，则显示 "No episodes were found in this feed."（此订阅源中未找到单集。）
3. 系统会为你检查新单集。其音频文件已存在于你讲道库某篇讲道中的单集会标记为 **Already imported**（已导入）且无法勾选，因此不会重复添加。
4. 取消勾选你不想导入的单集，在 **Import Into Playlist**（导入到播放列表）下选择播放列表，然后点击 **Import**（导入）。若未选择播放列表，会看到 "Please select a playlist"（请选择播放列表）；若未勾选任何单集，则会看到 "Check at least one episode to import."（请至少勾选一集进行导入。）

每个单集都会成为一个音频讲道：其标题、描述、发布日期、封面图（单集自己的图片，或节目的图片）和时长都会被复制，单集的媒体文件会成为讲道的 **Audio File URL**（音频文件网址）。该讲道没有视频提供方。会员在 B1 应用中会在这些讲道上看到 **Listen**（收听）和 **Download audio**（下载音频），并且它们会包含在你自己的[播客订阅源](./podcast-feed.md)中。

导入是一次性复制，并非与订阅源的实时链接。当你发布新单集时，请回到此处，使用相同的订阅源地址再次执行导入；系统只会检查新单集。

:::note
导入器会将每个单集附带的媒体文件作为讲道的音频，且不会进行转换。如果你的播客单集是视频文件，这些内容最好通过 YouTube、Vimeo 或[管理讲道](./managing-sermons.md)添加，以便在视频播放器中播放。
:::

:::tip
想要在网站或应用中建立一个始终与播客同步、无需重复导入的列表吗？请在[网站页面编辑器](../website/page-editor.md)的某个页面中添加 **Podcast** 元素，然后将该页面作为 **Page** 标签添加到你的[手机应用](../settings/mobile-app.md)中。
:::

## 相关文章

- [管理讲道](./managing-sermons.md) -- 编辑已导入的讲道详情
- [播放列表](./playlists.md) -- 创建和管理讲道系列
- [播客订阅源](./podcast-feed.md) -- 将你的讲道发布为播客
- [直播](./live-streaming.md) -- 为你的礼拜设置直播
