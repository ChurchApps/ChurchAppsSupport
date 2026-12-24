---
title: "安排日历"
description: "在 FreePlay Admin 中添加日历、将屏幕与日历配对，并安排每周或单次播放播放列表、服务计划或服务商文件夹的活动，活动之间播放默认循环内容。"
---

# 安排日历

<div class="article-intro">

FreePlay Admin 中的 **Calendars** 页面控制你的屏幕播放什么内容以及何时播放。每个日历都是一份每周日程表，通常对应一个地点，例如大厅或儿童区。每个与其配对的屏幕都会播放该日历上的内容。你可以添加播放列表、服务计划或服务商文件夹的活动，并将其设置为每周重复或仅播放一次。活动之间，则播放日历的默认循环内容。

</div>

## 培训视频

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>开始之前</h4>

- 访问 [admin.freeplay.church](https://admin.freeplay.church) 登录 FreePlay Admin
- [创建播放列表](./building-playlists.md)，或在 B1 Admin 中设置好计划类型

</div>

## 添加日历

1. 进入 **Calendars**。
2. 如果还没有日历，请点击 **Add calendar**。否则，请点击日历选项卡末尾的 **Add calendar** 选项卡。
3. 输入 **Name**，通常是地点名称，例如“Lobby”或“Kids Wing”。
4. 选择一个 **Default loop** 播放列表，或保持 **None — screens go dark**。当没有安排任何内容时，默认循环会播放。
5. 点击 **Add calendar**。

在配对或编辑屏幕时，你也可以在 **Calendar** 字段中选择 **＋ New calendar…**，或者通过命令面板（**Ctrl+K** 或 **⌘K**）选择 **Add calendar** 来添加日历。

:::info
日历以前称为**屏幕组（screen groups）**，并在 **Screens** 页面的 **Groups** 视图中进行管理。现在每个组都成为 **Calendars** 页面上的一个日历，并保留相同的屏幕、日程和默认循环。指向日历或旧版分组视图的旧链接会打开 **Calendars** 页面。
:::

## 查看日历

1. 进入 **Calendars**。
2. 从顶部的选项卡中选择一个日历。
3. 在选项卡下方，摘要会显示：
   - **Screens on this calendar** - 与其配对的每个屏幕。点击某个屏幕即可打开它。如果没有任何屏幕，请点击 **Pair a screen**，以打开已预先选择此日历的配对表单
   - **Between events** - 显示 **Plays** 后接默认循环的名称，或 **Screens go dark**。点击 **Change** 或 **Set a default loop** 即可选择
   - **Sync screens** - 当日历上有屏幕时显示。参见[屏幕如何获取更改](#how-screens-pick-up-changes)
   - **Settings** - 重命名日历、更改其默认循环，或删除该日历
4. 周视图从周一到周日，以半小时为一行，时间范围为早上 6 点至晚上 10 点。如果某个活动提前开始或延后结束，网格会扩展以显示该活动。红线标示当前时间，今天所在的列会高亮显示。
5. 使用箭头可切换到上一周或下一周，或点击 **Today** 返回本周。

页面副标题会显示该日历所使用的时区。活动遵循你教会的时区，该时区需在 B1 Admin 的 [Church Information](../../b1-admin/settings/church-settings.md#time-zone) 中设置。如果你的教会未设置时区，FreePlay 将使用你所在校区的时区。日历和电视机使用相同的时区，因此在日历上安排在早上 9:00 的内容，会在屏幕上于 9:00 播放，即使你的电脑设置为其他时区。

活动按类型进行颜色编码。图例会说明各种颜色的含义：

- **Default loop** - 斜线底纹，当日历设有默认循环时，显示在所有内容的后面
- **Playlist**（播放列表）
- **Service plan**（服务计划）
- **Provider folder**（服务商文件夹）

每个方块都会显示其名称，较高的方块还会显示时间、是否重复（**weekly** 每周或 **once** 仅一次），以及提前结束时的处理方式。服务商文件夹会显示该文件夹的名称。

## 添加活动

开始新活动有三种方式：

- 点击日历上的空白位置。表单会以该日期和半小时作为 **Start**，并将 **End** 设为一小时后。
- 点击页眉中的 **Add event**。表单会以今天 9:00 AM 至 10:00 AM 打开。
- 从命令面板（**Ctrl+K** 或 **⌘K**）中选择 **Add calendar event**。

表单标题会注明日历名称，例如 **Add event · Lobby**。默认会选中第一个播放列表，并勾选被点击日期的星期，同时选中 **Loop until the end time**。

然后填写表单：

1. **Play** - 选择要播放的内容：
   - **Playlists** - 你创建的任何播放列表
   - **Service plans** - 来自 B1 Admin 的计划类型，标有 **(current plan)**。屏幕会播放该计划类型当周的计划，包括 GO! Curriculum 课程（包括定制版本），这些课程使用与该计划类型所属事工相关联的 Go 登录信息
   - **Provider folder…** - 打开 **Choose a provider folder**。浏览到某个文件夹并点击 **Use this folder**。如需之后选择其他文件夹，请点击 **Change**
2. **Repeats every week on** - 选择该活动在哪些星期几播放。若要改为单一日期，请开启 **One time only**（标题会变为 **Happens once**），然后选择 **Date**。
3. **Start** 和 **End** - 活动开始和结束的时间，以 5 分钟为单位。如果结束时间早于开始时间，活动会跨过午夜进入第二天，表单会显示 **Runs past midnight into the next day.**
4. **How it plays** - 幻灯片如何推进，以及内容播放完毕后的处理方式：
   - **Loop until the end time** - 从头开始重新播放。适用于标识循环、公告和倒计时
   - **Teacher paced** - 幻灯片会等待教师的遥控器操作。课程画面会保留到超过结束时间，直到最后一张幻灯片播放完毕
   - **Play once, then go back to the default loop** - 仅播放一次，然后返回默认循环
5. 对于重复活动，请将 **Starts** 设为第一个日期。在 **Ends** 下，选择 **Never**，或选择 **On date** 并输入 **End date**。
6. 点击 **Save**。

:::info
**Teacher paced** 取代了旧的“保持最后一张幻灯片”选项。以该选项保存的活动现在将以 teacher paced 方式播放。
:::

如果缺少某些内容，表单会告诉你需要修正的地方，例如 **Pick at least one day, or turn on One time only.** 或 **End time can't be the same as start time.**

## 编辑或删除活动

1. 点击日历上活动的方块。随即打开 **Edit event** 表单。
2. 修改任何字段后点击 **Save**，或点击 **Delete** 删除该活动。
3. 对于重复的活动，FreePlay Admin 会询问您是要针对**仅本周**还是**每周**进行删除，或更改播放内容、时间或播放方式。对其播放日或日期的更改始终适用于整个活动。

## 重叠的活动

如果两个活动重叠，表单会显示警告：**Overlaps another event. The one that starts later wins.** 在较晚的活动进行期间，屏幕会播放该活动。它结束后，如果较早的活动仍在进行中，屏幕会恢复播放较早的活动。

## 重命名或删除日历

1. 点击该日历的选项卡，然后点击 **Settings**。随即打开 **Calendar settings** 对话框。
2. 更改 **Name** 或 **Default loop**，然后点击 **Save**。
3. 如需删除日历，请点击 **Delete** 并确认。

:::warning
删除日历也会删除其中的活动。与之配对的屏幕会在你将其移至其他日历之前保持黑屏。确认提示会告诉你有多少个屏幕会受影响。
:::

如需将屏幕移至其他日历，请编辑该屏幕。参见[编辑屏幕](./managing-screens.md#editing-a-screen)。

## 屏幕如何获取更改 {#how-screens-pick-up-changes}

已配对的屏幕会下载未来 7 天内安排的所有内容。它们大约每 5 分钟检查一次 FreePlay Admin 中的日历、播放列表和计划更改。已连接的第三方服务商中的内容会在 FreePlay 启动或唤醒时刷新；在主动播放已安排的服务商文件夹（例如 Dropbox 或 Google Drive 标识文件夹）时每 15 分钟刷新一次；在空闲或播放播放列表或计划时则每 4 小时刷新一次。

若要更快获取新的服务商内容，请点击日历上的 **Sync screens**。其上的每个屏幕都会在 5 分钟内检查新内容。若要同步单个屏幕，请点击其页面上的 **Sync now**。编辑日历后，你无需再操作电视机。若要查看屏幕何时已获取所需的全部内容，请在[Screens 页面](./managing-screens.md)上查看 **Ready through**。

## 相关文章

- **[创建播放列表](./building-playlists.md)** - 创建你要安排的播放列表
- **[配对屏幕](./pairing-a-screen.md)** - 将电视与日历配对
- **[电视上的已安排播放](./scheduled-playback.md)** - 电视上的教师节奏课程和遥控器如何运作
- **[管理屏幕](./managing-screens.md)** - 将屏幕移至其他日历并检查其下载情况
- **[仅保留每节课的一部分](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - 将计划类型中每节已安排的课程裁剪为你的教室所播放的部分
