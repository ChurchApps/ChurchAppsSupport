---
title: "诗歌"
description: "在 B1 Admin 中管理敬拜诗歌库：搜索并添加诗歌、附加 ChordPro 歌词和编曲、上传排练音频和和弦谱 PDF，并导出诗歌使用记录供 CCLI 使用。"
---

# 诗歌

<div class="article-intro">

诗歌页面用于管理你的敬拜诗歌库。将所有诗歌详情、歌词和编曲集中保存在一处，让敬拜团队能够轻松为即将到来的礼拜做准备，并保持曲目的一致性。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 在 B1 Admin 的[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)中，选择 **Serving > Songs**（服事 > 诗歌）即可进入诗歌页面
- 可选：设置好[服事计划](./plans.md)，以便将诗歌直接链接到[崇拜程序](./service-order.md)中
- 添加、编辑、导出和删除诗歌需要角色的 **Content**（内容）部分中的 **Edit Content**（编辑内容）权限（参见[角色与权限](../settings/roles-permissions.md)）；其他人可以浏览诗歌库，并以只读方式打开诗歌

</div>

## 浏览你的诗歌库 {#browsing-your-song-library}

打开 **Songs**（诗歌）页面时，你的诗歌会以表格形式列出。每一行显示诗歌的缩略图、标题、演唱者、时长，以及类别（若有）。若诗歌库较大，可使用列表下方的页面控件（每页 10、25 或 50 首）翻页浏览，或通过搜索找到所需内容。

## 搜索诗歌 {#searching-for-songs}

1. 点击诗歌页面顶部的 **Search Songs**（搜索诗歌）输入框。
2. 输入诗歌的**标题**或**演唱者**名称。
3. 列表会在你输入时实时筛选，显示诗歌库中匹配的诗歌及匹配数量。点击 **Clear**（清除）即可重新显示所有诗歌。

### 按类别筛选 {#filtering-by-category}

一旦有任何诗歌设置了[类别](#song-categories)，搜索框下方就会出现一排类别按钮。点击某个类别即可只列出其中的诗歌，点击 **All**（全部）则可重新显示所有诗歌。最常用的五个类别各有自己的按钮，其余类别位于 **More categories**（更多类别）下。类别筛选可与搜索框同时使用，点击 **Clear**（清除）则会同时重置两者。

## 添加诗歌 {#adding-a-song}

1. 点击诗歌页面顶部的 **Add Song**（添加诗歌）。
2. 在 **Search for a Song**（搜索诗歌）中，输入**标题或演唱者**，然后按 **Enter**（回车）（或点击搜索图标）。结果来自 PraiseCharts 目录（对话框会注明 **Powered by: PraiseCharts**（由 PraiseCharts 提供支持）），并可能附带 **WorshipCommons — free**（WorshipCommons — 免费）部分（见下文）。
3. 点击你想要的诗歌。B1 会将其添加到你的诗歌库，并填入标题、演唱者、调式和时长，创建一个名为 **(Default)**（默认）、调式为诗歌原调的 **Default**（默认）首个编曲，然后打开该诗歌的页面。
4. 如果列表中没有该诗歌，请点击 **Create Manually**（手动创建），在 **Create Song**（创建诗歌）表单中输入 **Song Title**（诗歌标题）和 **Artist**（演唱者），然后点击 **Save**（保存）。其余详情可在诗歌页面上补充。

:::info
如果添加的诗歌已在你的诗歌库中，则会打开现有的诗歌，而不会创建重复项。
:::

:::tip
添加诗歌后，点击该诗歌即可查看并更新其详情、添加编曲，或附加 YouTube 视频、和弦谱等外部链接。
:::

### 来自 WorshipCommons 的免费诗歌 {#free-songs-from-worshipcommons}

搜索结果中，除常规结果外，还可能出现 **WorshipCommons — free**（WorshipCommons — 免费）部分。这些是来自 [WorshipCommons](https://worshipcommons.org) 的已发布诗歌，并已获准用于敬拜。最多列出 20 首，标题匹配的结果优先显示。每个结果都会显示审核标识（例如 **Sunday-ready**（可用于主日））以及授权标识 -- **Free for worship**（免费用于敬拜）或 **Public domain**（公有领域），让你在添加之前就了解使用条款。

- 点击某个 WorshipCommons 结果即可将其添加到你的诗歌库，操作与常规搜索结果相同。其歌词、和弦和署名会被复制到编排中，并且该诗歌会带有一个指回其列表页的 **WorshipCommons** 外部链接。若无法读取乐谱，则不会添加任何内容，并显示"This song could not be added. Please try again."（无法添加此诗歌，请重试。）
- 点击 **View on WorshipCommons**（在 WorshipCommons 上查看）可在新标签页中打开原始页面。
- 如果您从 WorshipCommons 通过链接进入 B1 Admin 添加诗歌，**Songs** 页面会打开搜索对话框，并仅包含该诗歌。当链接中指定了调式时，结果会显示该调式，方便您在点击诗歌添加之前进行核对，并且编排会以该调式添加。在您点击诗歌之前，不会添加任何内容。

该标识显示一首诗歌的资料齐全程度。并非每首诗歌都是 **Sunday-ready**（可用于主日），因此在使用其他诗歌之前，请先核对其歌词和和弦。

如需浏览完整的 WorshipCommons 库、打印和弦谱或导出幻灯片，请参阅 [WorshipCommons 文档](../../worship-commons/index.md)。

## 删除诗歌 {#deleting-songs}

勾选一首或多首诗歌旁边的复选框（或勾选表头中的复选框以选中当前页面上显示的所有诗歌），然后点击出现的操作栏中的 **Delete Selected**（删除所选项），并确认。点击 **Clear**（清除）可取消选择。删除诗歌会移除其编曲、调式和已上传的文件；使用过该诗歌的计划会保留其在崇拜程序中的名称，但会失去指向和弦谱的链接。

## 导出你的诗歌 {#exporting-your-songs}

诗歌页面顶部的两个导出功能会下载电子表格（CSV 文件）。你需要具有编辑诗歌的权限才能看到它们。

- **Export**（导出）会下载你的整个诗歌库，包括每首诗歌的 **Title**（标题）、**Artist**（演唱者）、**CCLI number**（CCLI 编号）、**CCLI link**（CCLI 链接）和 **Keys**（调式）。
- **Export song usage**（导出诗歌使用情况）会列出某个日期范围内计划中使用过的诗歌，用于你的 CCLI 报告：
  1. 点击 **Export song usage**（导出诗歌使用情况）。
  2. 设置 **Start date**（开始日期）和 **End date**（结束日期）。范围默认为最近六个月。
  3. 点击 **Export CSV**（导出 CSV）。

  该文件会列出每首诗歌的 **Title**（标题）、**Artist**（演唱者）、**CCLI number**（CCLI 编号）、**Times used**（使用次数）和 **Plan dates**（计划日期）。如果该范围内的计划中没有使用任何诗歌，对话框会告知你，而不会下载空文件。

:::tip
CCLI 编号来自诗歌的 **CCLI** 外部链接。请为每首诗歌添加 CCLI 链接（参见下方的[外部链接](#external-links)），以便你的使用报告可以直接复制到 CCLI。诗歌每出现在一个计划中计为一次，即使它在多场礼拜中演唱；而即使其调式此后已被删除，使用过该诗歌的计划中仍会以当时的名称显示。
:::

## 查看和编辑诗歌 {#viewing-and-editing-a-song}

点击诗歌标题即可打开其详情页。诗歌的标题、演唱者，以及专辑、调式、时长、BPM、拍号和语言等详细信息显示在左侧，并附有其编曲和外部链接。所选编曲的歌词和调式则占据页面其余部分。在此你可以：

- **编辑诗歌详情** -- 点击 **Edit**（编辑），即可更改 **Album**（专辑）、**Language**（语言）、**Release Date**（发行日期）、**BPM**、**Key**（调式）以及以**秒**计的时长，然后点击 **Save**（保存）。标题和演唱者来自添加该诗歌时所用的目录条目，无法在此更改；若要修正错误的标题，请从正确的目录条目重新添加该诗歌（或使用 **Create Manually**（手动创建）），然后删除这一条。完成后点击 **Done**（完成）即可离开编辑视图。若要将该诗歌从诗歌库中移除，请点击 **Edit**，然后点击 **Delete song**（删除诗歌）。
- **设置类别** -- 点击 **Edit**，在 **Category**（类别）卡片中输入或选择一个类别，例如 "Sunday"、"Christmas" 或 "Youth"（最多 50 个字符），然后点击 **Save**（保存）。列表会推荐你的教会已在使用的类别。清空输入框并保存即可移除类别。参见[诗歌类别](#song-categories)。
- **管理编曲** -- 每首诗歌可以有多个编曲（例如不同的调式或版本）。点击 **Add Arrangement**（添加编曲）即可创建一个名为 "New Arrangement"（新编曲）、调式为诗歌原调的 **Default**（默认）编曲，点击 **Arrangements**（编曲）下的编曲名称即可打开它。若要从现有编曲开始一个新编曲，请点击编曲名称旁边的 **Duplicate**（复制）（参见[复制编曲](#duplicating-an-arrangement)）。
- **添加歌词** -- 点击编曲名称旁边的 **Edit**，即可更改其 **Arrangement Name**（编曲名称）、**BPM**、**Meter**（拍号）、**Length**（时长，以秒计）、**Sequence**（段落顺序）和 **Lyrics**（歌词）。歌词请使用 ChordPro 记法输入（例如 `[G]Amazing grace`，段落标题如 `[Verse 1]`）。编辑器旁边的实时预览会在你输入时渲染出格式化的和弦谱，让你准确看到团队将看到的内容。同一表单中的 **Delete**（删除）按钮可删除该编曲。
- **Set the key** -- 使用歌词上方的 **Key**（调式）选择器为每个编曲指定音乐调式。选择器按音乐家通常的写法列出调式（C、Db、D、Eb、E、F、F#、G、Ab、A、Bb、B）。当诗歌的调式为小调时（例如 **Am** 或 **F#m**），选择器会改为列出小调（Cm、C#m、Dm、Ebm、Em、Fm、F#m、Gm、G#m、Am、Bbm、Bm），因此小调诗歌在更改调式后仍保持小调。更改调式会立即转调所显示的和弦，无论是在编曲页面上，还是从服事计划中打开该诗歌时，因此团队始终能看到他们实际演奏调式下的和弦。和弦的拼写会与调式相符：降号调如 Bb 或 Eb（以及小调如 Dm、Gm 或 Cm）会显示降号和弦名（Bb、Eb、Ab），而不是升号写法。扩展和弦如 **C6/9** 会与乐谱的其他部分一同移动。只有当诗歌的详情中保存了调式时，该选择器才会出现。
- **添加外部链接** -- 参见下方的[外部链接](#external-links)。链接到其他地方托管的和弦谱或乐谱时，请将其添加到某个调式下（参见 **Manage keys**（管理调式））。
- **管理调式** -- 在 **Keys**（调式）下，点击 **Add key**（添加调式），添加编曲所使用的一个调式：输入 **Key Signature**（调号）以及可选的 **Label (optional)**（标签（可选）），例如 "John's Key"（John 的调式），然后点击 **Save**（保存）。调式会以标签和调号组合（例如 "Default · G"）的选项卡形式显示。选择一个调式后，点击 **Keys** 标题旁的 **Edit**（编辑）即可更改或删除它；或点击 **Add Files**（添加文件），选择 **Import files from PraiseCharts**（从 PraiseCharts 导入文件）、为该调式添加 **Add external link**（外部链接，例如该调式的和弦谱），或 **Upload Audio or Chart PDF**（上传音频或和弦谱 PDF）。

### 诗歌类别 {#song-categories}

类别让你可以将诗歌库按 "Sunday"、"Christmas"、"Hymns" 或 "Youth" 等分组整理。每首诗歌可以有一个类别。它会显示在诗歌页面的详情中，以及诗歌列表中演唱者和时长旁边，你也可以[按类别筛选列表](#filtering-by-category)。类别属于你教会自己的那份诗歌副本，因此不会改变诗歌的目录详情。无需另行设置类别列表：只要至少有一首诗歌使用某个类别，它就存在。

### 外部链接 {#external-links}

外部链接会将你的团队引导至流媒体和授权服务上的该诗歌。它们属于诗歌本身（而非某个编曲），并会以标识方块的形式显示在诗歌页面的 **External Links**（外部链接）下。

1. 点击 **External Links**（外部链接）旁边的 **Edit**（编辑）（如果诗歌尚无链接，则显示 **Add First Link**（添加首个链接））。
2. 点击 **+** 图标，选择 **Service**（服务）-- **Apple**、**CCLI**、**Genius**、**Hymnary**、**MusicBrainz**、**Spotify** 或 **YouTube**，并粘贴该服务中该诗歌的 **Id**。占位符会展示 Id 的格式：例如 CCLI 诗歌编号 `6016351`、YouTube 视频 ID `XtwIT8JjddM`、Spotify 曲目 ID、Apple Music 专辑网址的末尾部分等。B1 会根据服务和 Id 生成完整链接。
3. 点击 **Save**（保存）。点击现有链接的服务名称即可更改，或点击 **Delete**（删除）将其移除。
4. 点击对勾（**Done**（完成））返回诗歌页面。

从 PraiseCharts 添加的诗歌会自动获得一个 **PraiseCharts** 标识方块。**CCLI** 链接较为特殊：其 Id 即为该诗歌的 CCLI 编号，[导出功能](#exporting-your-songs)会用它来生成你的 CCLI 报告。

### 从 PraiseCharts 导入 {#importing-from-praisecharts}

从 PraiseCharts 目录添加的诗歌，可以导入 PraiseCharts 自身的和弦谱、歌词和音频：

- **歌词** -- 当某个编曲尚无歌词，且该诗歌来自 PraiseCharts 时，歌词上方会出现一条横幅，询问 *"Would you like to import the text lyrics from PraiseCharts?"*（是否要从 PraiseCharts 导入文字歌词？）。点击 **Import**（导入），即可用该诗歌的段落填充编曲的歌词（之后你可以使用 ChordPro 记法添加和弦）。
- **和弦谱和音频** -- 选择一个调式，然后选择 **Add Files > Import files from PraiseCharts**（添加文件 > 从 PraiseCharts 导入文件）。**Add Products from PraiseCharts**（从 PraiseCharts 添加产品）对话框会列出该调式可用的产品 -- 和弦谱、主音谱、人声谱、排练音轨等 -- 并在每项旁边显示文件类型和价格。展开套装即可查看其中内容。对于你已拥有的产品点击 **Download**（下载），免费产品点击 **Free**（免费），要购买某项则点击价格按钮；购买时 PraiseCharts 会在弹出窗口中打开，你返回后列表会刷新。完成后点击 **Close**（关闭）。
- 你为某个调式下载的任何内容，随后都会出现在该调式选项卡的 **Available Downloads**（可用下载）下、计划中的诗歌对话框中，以及团队成员在会员应用中从计划打开该诗歌时的 **Files**（文件）下。

:::info
PraiseCharts 产品与你自己的 PraiseCharts 账户相关联。如果对话框显示 *"You do not have a linked PraiseCharts account"*（你尚未关联 PraiseCharts 账户），请先点击其中的 **profile**（个人资料）链接，并在你的[个人资料](../profile/managing-profile.md)下连接你的 PraiseCharts 登录信息。
:::

## 编曲 {#arrangements}

编曲代表诗歌的一个独立版本，例如一个节奏较快的现代版与一个较慢的原声版，或为不同团队准备的不同调式版本。同一首诗歌的每个编曲都共享标题和演唱者，但拥有各自独立的设置：

- **Key**（调式）-- 编曲演奏所用的音乐调式
- **BPM** -- 每分钟节拍数，即速度
- **Length**（时长）-- 以秒为单位的时长
- **Meter**（拍号）-- 拍号（例如 4/4、3/4、6/8）
- **Sequence**（段落顺序）-- 和弦/段落结构（例如 前奏 → 主歌 → 副歌 → 桥段）
- **Lyrics**（歌词）-- 用于显示或投影
- **External links**（外部链接）-- 和弦谱、YouTube 录音、乐谱或其他资源

将诗歌添加到[崇拜程序](./service-order.md)时，你可以为该场礼拜选择使用哪个编曲，确保团队始终排练和演奏正确的版本。

### 复制编曲 {#duplicating-an-arrangement}

若要在不重新输入的情况下制作编曲的新版本，请打开该编曲，然后点击其名称旁边的 **Duplicate**（复制）。B1 会创建一个与原编曲同属该诗歌的新编曲，名称为原名称加上 "(copy)"（副本）（若该名称已被占用，则为 "(copy 2)"（副本 2）等），并打开它。副本会继承原编曲的 BPM、拍号、时长、段落顺序、歌词、调式以及每个调式的外部链接。已上传的音轨和和弦谱 PDF 则保留在原编曲中。点击副本上的 **Edit**（编辑）即可重命名并进行更改。

### 排练音频和和弦谱 PDF {#rehearsal-audio-and-chart-pdfs}

敬拜负责人可以为编曲附加排练音频轨道或和弦谱 PDF，让团队在排练前提前聆听和阅读：

1. 打开该诗歌并选择相应的编曲。
2. 在 **Keys**（调式）下选择一个调式（如果该编曲尚无调式，请先点击 **Add key**（添加调式）），点击 **Add Files**（添加文件），然后选择 **Upload Audio or Chart PDF**（上传音频或和弦谱 PDF）。
3. 选择 MP3、M4A 或 AAC 音频文件（最大 25 MB -- 不接受 WAV 格式，以控制存储空间的使用），或 PDF 和弦谱（最大 4 MB）。
4. 点击 **Save**（保存）。

音轨会在该编曲出现的任何地方内嵌播放 -- 包括 B1 Admin 中的编曲页面，以及团队成员在 B1.church 会员门户中打开该诗歌时所看到的服事计划。带有音频的计划项目会显示音符图标，而不是缩略图。

和弦谱 PDF 会列在 **Keys**（调式）面板中的 **Chart PDFs**（和弦谱 PDF）下。点击某个 PDF 即可在新标签页中打开，或点击其垃圾桶图标将其删除。团队成员在会员门户中从计划打开该诗歌时，会在 **Files**（文件）下看到该和弦谱（参见[查看歌词和和弦](../../b1-church/plans/service-order.md#viewing-song-lyrics-and-chords)）。

上传的文件属于编曲，而非某个调式，因此它们会显示在每个调式选项卡上。删除编曲也会删除其上传的文件。

:::info
如果上传被拒绝，消息会告诉你原因：文件不是受支持的类型、**This file is not a valid PDF.**（此文件不是有效的 PDF），或 **PDF is too large. Maximum size is 4 MB.**（PDF 太大，最大为 4 MB。）
:::

若要在打印计划时打印每首诗歌的和弦谱，请在打印时勾选 **Include chord charts**（包含和弦谱）（参见[打印计划](./plans.md#printing-plans)）。

:::info
诗歌库中的诗歌可以直接添加到计划中的[崇拜程序](./service-order.md)，从而将诗歌详情和所选编曲关联到该场特定礼拜。
:::

## 后续步骤 {#next-steps}

- 在编排[服事计划](./plans.md)时，将诗歌添加到你的[崇拜程序](./service-order.md)中
- 使用[打印计划](./plans.md#printing-plans)为计划中的每首诗歌打印和弦谱
- 使用[任务](./tasks.md)与敬拜团队协调诗歌的准备和练习
