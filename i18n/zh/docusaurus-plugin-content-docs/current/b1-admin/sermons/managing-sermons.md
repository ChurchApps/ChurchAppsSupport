---
title: "管理讲道"
description: "在 B1 Admin 中管理你的讲道库：从 YouTube、Vimeo 或 Facebook 添加讲道，获取其详细信息，设置发布日期，附加播客音频，并批量移动或删除讲道。"
---

# 管理讲道

<div class="article-intro">

讲道页面显示你的整个讲道库。在这里，你可以添加新讲道、编辑现有条目、按播放列表整理内容，并复制你的播客订阅源地址。每场讲道都可以链接到托管在 YouTube、Vimeo 或 Facebook 上的视频（或自定义嵌入网址），并附带一个用于播客的音频文件。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要在角色的 **Content**（内容）部分拥有 **Edit Services**（编辑礼拜）权限。如果你没有访问权限，请参阅[角色与权限](../settings/roles-permissions.md)。
- 至少创建一个[播放列表](./playlists.md)，用于整理你的讲道
- 准备好来自 YouTube、Vimeo 或 Facebook 的视频 ID 或网址

</div>

## 查看讲道库 {#viewing-your-sermon-library}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Sermons**（讲道），然后点击 **Sermons**。该页面也可通过 **/sermons** 访问。
2. 讲道页面以表格形式显示你的讲道条目，包括每场讲道的 **Playlist**（播放列表，若无则显示 **No Playlist**（无播放列表））、标题（**Sermon**，讲道）和 **Publish Date**（发布日期），按从新到旧排列，并显示类似 "11 of 11 sermons"（共 11 场讲道中的 11 场）的计数。在 **Search sermons by title or playlist...**（按标题或播放列表搜索讲道...）输入框中输入内容，即可筛选列表；计数会更新为匹配的数量，若无匹配则显示 "No sermons found"（未找到讲道）。你的播放列表显示在表格旁边的 **Playlists**（播放列表）面板中（在手机上则位于表格上方），**Podcast Feed**（播客订阅源）面板位于其下方。点击播放列表名称即可只显示该播放列表中的讲道：该播放列表会被高亮，计数旁会出现一个带有其名称的标签，此时搜索框会在该播放列表内搜索。再次点击该播放列表，或点击标签上的 **×**，即可显示所有讲道。更改筛选条件会清除你先前勾选的讲道。
3. 将鼠标悬停在某个讲道行上，然后点击 **Edit**（编辑），即可查看或编辑其详细信息。

若讲道库为空，表格会显示 "No sermons yet"（尚无讲道），并附有 **Add First Sermon**（添加第一场讲道）按钮，点击后会打开与 **Add Sermon** 相同的表单。

## 添加讲道 {#adding-a-sermon}

1. 点击右上角的 **Add Sermon**（添加讲道）按钮，并从下拉菜单中选择 **Add Sermon**。列表上方会打开 **Edit Sermon**（编辑讲道）表单，标题为 **New Sermon**（新讲道），**YouTube** 已被选为提供商，时长已预先填入 90 分钟。
2. 选择一个 **Playlist**（播放列表）来分配该讲道（或保持为 **None**（无））。
3. 选择你的 **Video Provider**（视频提供商）-- **YouTube**、**Vimeo**、**Facebook** 或 **Custom Embed Url**（自定义嵌入网址）。我们推荐使用 YouTube，因为它与 B1 系统配合最佳。
4. 输入视频的 **YouTube ID**、**Vimeo ID**、**Sermon ID**（Facebook）或 **Sermon Embed Url**（讲道嵌入网址）。对于 YouTube、Vimeo 和 Facebook，你可以粘贴完整的视频链接，B1 只会保留其中的 ID：
   - YouTube：`youtube.com/watch?v=...`、`youtu.be/...`、`youtube.com/embed/...`，以及 YouTube Studio 的 `studio.youtube.com/video/.../edit` 链接均可使用。ID 为 `v=` 之后的字符串。
   - Vimeo：`vimeo.com/123456789` 或 `player.vimeo.com/video/123456789`。
   - Facebook：`facebook.com/video.php?v=123456789`。
   - **Custom Embed Url** 接受可嵌入播放器的完整地址，并按原样使用。
5. 对于 YouTube 和 Vimeo，点击 ID 输入框旁的 **Fetch**（获取），自动导入讲道详细信息：标题、描述、发布日期、时长和缩略图。如果无法加载详细信息，会显示 "Couldn't fetch that video's details. Check the ID, or fill them in yourself."（无法获取该视频的详细信息。请检查 ID，或自行填写。）。Facebook 和自定义网址没有 Fetch 按钮，需要自行填写详细信息。
6. 根据需要进行任何更改（参见[讲道详情](#sermon-details)），然后点击 **Save**（保存）。表单会关闭，讲道会出现在列表中。

:::tip
你也可以从 **Add Sermon** 下拉菜单中选择 **Add Permanent Live URL**（添加永久直播网址），添加永久直播网址。这将使用你的频道 ID 建立与 YouTube 频道直播的持久连接。参见[设置你的 YouTube 直播](./live-streaming.md#setting-up-your-youtube-live-stream)。
:::

## 编辑讲道 {#editing-a-sermon}

1. 在讲道库中点击任意讲道行上的 **Edit**，即可在列表上方打开其详细信息。永久直播网址则会打开 **Edit Permanent Live Url**（编辑永久直播网址）表单，该表单没有播放列表或发布日期。
2. 根据需要更新标题、日期、描述、缩略图、时长、媒体链接或音频文件。
3. 点击 **Save** 应用更改，或点击 **Cancel**（取消）关闭表单。

要删除讲道，请打开该讲道，点击 **Delete**（删除），然后确认 "Are you sure you wish to delete this sermon?"（你确定要删除此讲道吗？）。

### 将讲道添加到其他播放列表 {#adding-a-sermon-to-another-playlist}

要将同一场讲道列入第二个播放列表（例如，一场既属于某个系列、又属于 "Best Of"（精选）合集的讲道），请打开该讲道，点击 **Add to another playlist**（添加到其他播放列表），从出现的下拉菜单中选择播放列表（不会列出该讲道当前所在的播放列表），然后点击 **Add**（添加）。这会在该播放列表中保存一份讲道副本，因此之后对其中一份副本的编辑不会改变另一份。

## 批量删除多场讲道 {#deleting-several-sermons-at-once}

若要一次性清理讲道库——例如批量导入带来了不需要的视频之后——可以选中讲道并一起删除：

1. 勾选你要删除的每个讲道行开头的复选框。若要选中列表中的所有讲道，请勾选表头行的复选框。如果你先在搜索框中输入了内容，则只会选中搜索结果中显示的讲道。
2. 点击表格上方的 **Delete Selected**（删除所选）。按钮会显示所选讲道的数量，例如 **Delete Selected (3)**（删除所选 (3)）。
3. 在 **Delete selected sermons**（删除所选讲道）窗口中核对数量，然后点击 **Delete**（删除）确认，或点击 **Cancel**（取消）保留这些讲道。

所选内容可以同时包含来自不同播放列表的讲道以及 **No Playlist**（无播放列表）的讲道。更改搜索文字会清除所选内容。当你正在打开某场讲道或播放列表进行编辑时，复选框会被禁用。

如果有部分讲道无法删除，会显示 "Some sermons could not be deleted. Please try again."（部分讲道无法删除，请重试。），这些讲道会保持选中状态，因此你可以再次点击 **Delete Selected** 进行重试。

:::warning
删除讲道无法撤销。永久直播网址没有复选框，无法批量删除；若要移除，请用 **Edit** 将其打开后操作。
:::

## 批量移动多场讲道到播放列表 {#moving-several-sermons-to-a-playlist}

若要一次性重新整理讲道库——例如批量导入之后，或当你将一个很长的系列拆分为两部分时——可以选中讲道并一起移动：

1. 勾选你要移动的每个讲道行开头的复选框，或勾选表头行的复选框以选中列表中的所有讲道。若要处理某个播放列表中的讲道，请先在搜索框中输入该播放列表的名称；列表随后只会显示该播放列表中的讲道。
2. 点击表格上方的 **Move to Playlist**（移动到播放列表）。按钮会显示所选讲道的数量，例如 **Move to Playlist (3)**（移动到播放列表 (3)）。
3. 从菜单中选择一个播放列表。若要将讲道移出其播放列表，请选择 **No Playlist**（无播放列表）。

会显示类似 "Moved 3 sermons to Easter Services"（已将 3 场讲道移动到 Easter Services）的消息以确认移动，**Playlist** 列随之更新，所选内容也会被清除。如果移动失败，会显示 "Some sermons could not be moved. Please try again."（部分讲道无法移动，请重试。），这些讲道会保持选中状态，以便你再次尝试。永久直播网址没有复选框，无法以此方式移动。

## 讲道详情 {#sermon-details}

每个讲道条目可包含以下内容：

- **Playlist**（播放列表）-- 该讲道所属的系列，或 **None**（无）。如果你之后删除了其播放列表，讲道会保留在讲道库中，并显示 **No Playlist**（无播放列表）。
- **Video Provider**（视频提供商）和视频 ID -- 讲道视频的托管位置：YouTube、Vimeo、Facebook 或自定义嵌入网址。
- **Publish Date**（发布日期）-- 控制讲道何时可见。发布日期为今天或更早（或没有日期）的讲道会立即出现在你的网站、会员应用和播客订阅源中；发布日期在未来的讲道则在该日期到来之前，除 B1 Admin 外不会在任何地方显示，这正是你提前排定讲道的方式。没有日期的讲道在列表中显示 **Not scheduled**（未排定），并排在最底部。
- **Total Sermon Duration**（讲道总时长）-- 讲道的时长，以 **Minutes**（分钟）和 **Seconds**（秒）输入。对于 YouTube 和 Vimeo 视频，**Fetch** 会自动填入时长；通过 YouTube 批量导入的讲道在你设置之前没有时长。会员应用会在讲道旁边显示时长，播客应用则将其用作单集长度。
- **Thumbnail**（缩略图）-- 在讲道库、你的网站和应用中显示的预览图片。点击图片可裁剪或替换；编辑器会保持 16:9 比例，并保存为 640x360 的图片。没有缩略图的讲道会改用其播放列表的缩略图。
- **Title**（标题）-- 向访客显示的讲道名称。
- **Description**（描述）-- 讲道内容的摘要。
- **Audio File URL (for podcast)**（音频文件网址，用于播客）-- 该讲道**一个** MP3 或 M4A 文件的直接链接。此处不能填写播客订阅源地址；贴在此处的订阅源无法播放。若要导入整个播客，请使用[批量导入](./bulk-import.md#importing-podcast-episodes)。你可以粘贴网址，或在讲道保存后，点击 **Upload Audio**（上传音频）上传 MP3 或 M4A 文件（最大 25 MB），文件会自动填入该框，然后点击 **Save**（保存）。设置了此字段（或直接的视频文件链接）的讲道会包含在你的[播客订阅源](./podcast-feed.md)中，会员可以在应用中看到 **Listen**（收听）和 **Download audio**（下载音频）。

## 链接到最新讲道 {#linking-to-the-latest-sermon}

你的教会网站有一个始终指向最新讲道的链接：`/sermons/latest`（例如 `https://yourchurch.b1.church/sermons/latest`）。它会跳转到发布日期最近的公开讲道，因此你可以将其放入导航菜单、电子通讯或电子邮件签名中，且无需再次更新。如果没有任何讲道，则会打开讲道页面。访客所见内容请参阅[讲道](../../b1-church/content/sermons.md#browsing-sermons-on-the-website)。

## 你的播客订阅源 {#your-podcast-feed}

只要至少有一场讲道附加了音频或视频文件，B1 Admin 就会自动为你的教会生成播客 RSS 订阅源，无需任何开启操作。你可以在讲道列表旁边的 **Podcast Feed** 面板（位于 **Playlists** 面板下方）中找到它：点击复制图标复制订阅源网址，然后将该网址提交到 Apple Podcasts、Spotify 或其他任何播客目录。关于订阅源包含的内容、其标题和封面图片的来源，以及如何提交，请参阅[播客订阅源](./podcast-feed.md)。

:::info
仅链接到嵌入式播放器的讲道（例如 YouTube 或 Vimeo 视频 ID）不会出现在播客订阅源中，因为播客应用需要可直接下载的媒体文件。添加 **Audio File URL** 即可将该讲道包含在内。
:::

## 为直播安排讲道 {#scheduling-a-sermon-for-live-stream}

添加讲道后，你可以让它在某个礼拜时间在直播页面上播放：

1. 在跳转菜单中，选择 **Sermons > Live Stream Times**（讲道 > 直播时间）。
2. 添加或编辑某个礼拜，并在 **Video Settings**（视频设置）下，从 **Sermon** 下拉菜单中选择你的讲道。若保持为 **Latest Sermon**（最新讲道），则将始终播放发布日期最近的讲道。
3. 讲道将在预定的礼拜时间播放（若设置了 **Start Video Early**（提前开始视频），则会更早开始）。参见[在线直播](./live-streaming.md)。

:::info
如果需要一次导入多场讲道，而不是逐个添加，请使用[批量导入](./bulk-import.md)工具直接从你的 YouTube 或 Vimeo 频道中提取视频，或从播客订阅源中提取单集。
:::

## 相关文章 {#related-articles}

- [播放列表](./playlists.md) -- 将讲道整理为系列
- [播客订阅源](./podcast-feed.md) -- 将你的讲道发布为播客
- [在线直播](./live-streaming.md) -- 配置你的直播时间表
- [批量导入](./bulk-import.md) -- 一次导入多场讲道
- [讲道（会员）](../../b1-church/content/sermons.md) -- 会员如何观看和收听
