---
title: "管理屏幕"
description: "检查哪些 FreePlay 电视在线并已为周日做好准备，然后在 FreePlay Admin 中重命名屏幕、将其移至其他日历或进行同步。"
---

# 管理屏幕

<div class="article-intro">

FreePlay Admin 中的 **Screens** 页面列出了与你教会配对的每台电视，包括它当前正在播放的内容以及是否已为周日做好准备。每个已安排的屏幕都跟随一个日历，多个屏幕可以共用同一个日历。你可以在[日历页面](./scheduling-the-calendar.md)添加和编辑日历。

</div>

## 培训视频

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>开始之前</h4>

- 访问 [admin.freeplay.church](https://admin.freeplay.church) 登录 FreePlay Admin
- [至少配对一个屏幕](./pairing-a-screen.md)

</div>

## Screens 页面

页面顶部的三个数字可以让你快速了解整体状况：

- **Online now** - 在过去 15 分钟内签到过的屏幕
- **Ready for Sunday** - 已下载截至本周日所需全部内容的已安排屏幕数量
- **Needs attention** - 离线、缺少文件，或因无法连接服务商而仍在播放旧内容的屏幕。最后一类会显示有多少活动**无法更新**

页面标题下方的副标题会对此进行概括，例如 **4 screens · 2 calendars · First Church**。

在下方，使用 **Search screens** 可按标签、日历或正在播放的内容查找屏幕。筛选标签可将列表缩小为 **All**、**Scheduled**、**Manual**、**Needs attention**，或某个特定日历。使用右侧的切换按钮可在 **Table** 和 **Grid** 视图之间切换；FreePlay Admin 会在此浏览器中记住你的选择。

每个屏幕会显示以下信息：

- **Label** - 你为其设置的名称，下方是设备型号和 FreePlay 版本。配对时未设置名称的屏幕显示为 **Unnamed screen**
- **Calendar** - 已安排屏幕所跟随的日历。手动屏幕显示 **—**
- **Mode** - **Scheduled**（已安排）或 **Manual**（手动）
- **Now playing** - 屏幕上当前正在播放的内容。手动屏幕显示 **Manual · controlled with TV remote**
- **Ready through** - 屏幕已下载内容的截止日期。如果有文件未下载，则改为显示 **N files missing**。新屏幕显示 **Waiting for first sync**，手动屏幕显示 **—**
- **Last seen** - 屏幕最后一次签到的时间，例如 **3 min ago**。超过 15 分钟未签到的屏幕显示 **Offline · 3 hr ago**，从未连接过的屏幕则显示 **Never seen**

使用 **Present**（仅限已安排屏幕）可在浏览器中全屏播放该屏幕的日历，效果与电视上一致；使用 **Edit** 可更改其设置。点击标签即可打开该屏幕自己的页面。

## 周六邮件 {#the-saturday-email}

当日历中的某个屏幕未为周日做好准备时，FreePlay 可以在周六给您发送邮件。该功能默认关闭，直到您将其开启：

1. 在 **Screens** 页面，点击 **Saturday email**。
2. 开启 **Send the email**。
3. 在 **Who gets it** 下选择收件人。仅列出能够管理屏幕的人员。
4. 点击 **Save**。

当所有屏幕都已准备就绪时，不会发送任何邮件。

## 查看屏幕

点击屏幕的标签即可打开其页面。页面左侧显示：

- 屏幕的标签、设备型号和 FreePlay 版本，以及其日历（例如 **Lobby calendar**，点击即可打开该日历）和模式的标签
- 状态行：**Online · last seen 2 min ago**、**Offline · last seen 3 hr ago**，或 **N files missing · last seen ...**
- **Present in browser**（仅限已安排屏幕）- 在浏览器中全屏播放此屏幕的日历，效果与电视上一致。参见[从浏览器演示](./scheduled-playback.md#presenting-from-a-browser)
- **Sync now**（仅限已安排屏幕）- 通知电视在下一次 5 分钟签到时，从已连接的第三方服务商（例如新添加的 Dropbox 或 Google Drive 文件）拉取最新内容
- **Edit** - 更改标签、日历或模式
- **More** > **Unpair** - 断开电视的连接。电视会返回显示配对码
- **Paired** - 电视的配对日期

页面其余部分包含以下区块：

- **Now and next**（已安排屏幕）- 当前正在播放的内容及其结束时间，之后是未来 7 天内最多六个即将播放的项目。如果没有安排任何内容，则显示默认循环及下一个日程开始的时间，或 **Nothing (screen is dark)**。点击 **Open Lobby calendar**（以屏幕所用日历命名）即可跳转到该日历
- **Manual mode**（手动屏幕）- 提醒内容由人员使用遥控器选择，并且 **Edit** 可将屏幕切换为 **Scheduled**
- **Downloads**（已安排屏幕）- 全部内容下载完成时显示 **Ready through** 及日期，否则显示缺失文件的表格。尚未签到的屏幕会显示 **This screen hasn't reported its downloads yet**
- **Device** - **Device ID**、**Platform**、**Model**、**App version**、**IP address**、**Schedule sync**（电视签到的频率及其当前的清单版本）、**Storage**（已用和可用空间）、**Last seen** 以及 **Mode**
- **Recent** - 屏幕报告的最新活动，最多显示十条

:::tip
如果某个屏幕显示缺少文件，请确认它在线且有可用存储空间。电视会在下次签到时自行下载缺失的文件。
:::

## 编辑屏幕 {#editing-a-screen}

1. 点击屏幕旁边的 **Edit**，或在其页面上点击。
2. 更改 **Label**、**Calendar** 或 **Mode**（**Scheduled** 或 **Manual**）。
3. 点击 **Save**。

选择其他日历即可将屏幕移至该日历。选择 **Manual** 会关闭 **Calendar** 字段，因为手动屏幕不跟随日历。你也可以在此通过 **＋ New calendar…** 并填写 **New calendar name** 来创建新日历。

## 相关文章

- **[配对屏幕](./pairing-a-screen.md)** - 添加新电视
- **[安排日历](./scheduling-the-calendar.md)** - 添加日历、设置每个日历播放的内容及其默认循环
- **[电视上的已安排播放](./scheduled-playback.md)** - "Ready through" 日期在电视上的具体含义
