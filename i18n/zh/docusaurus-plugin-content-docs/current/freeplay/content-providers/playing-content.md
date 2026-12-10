---
title: "播放内容"
description: "使用电视遥控器控制 FreePlay：暂停、跳过幻灯片和视频、跳转到任意消息，并从服务商、计划或下载内容中退出播放器。"
---

# 播放内容

<div class="article-intro">

FreePlay 播放器会占满整个屏幕，专为电视遥控器而设计。它可以播放来自服务商、已下载课程、计划或公告文件夹的视频和图片幻灯片，既可以自动前进，也可以按你的节奏手动切换。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 选择要播放的内容。参见[浏览和下载内容](./browsing-content.md)、[计划模式](../plan-mode/index.md)或[公告](./announcements.md)
- 按 **Start** 打开播放器

</div>

:::info
与日历配对的屏幕使用单独的已安排播放器，其控件略有不同。参见[电视上的已安排播放](../scheduled-mode/scheduled-playback.md)。
:::

## 播放器控件

使用电视遥控器控制播放：

| 遥控器按键 | 操作 |
|---|---|
| **Select / Play-Pause** | 暂停或继续 |
| **Pause / Play** | 在带有独立播放和暂停按钮的遥控器上（例如 Google TV 和 HDMI-CEC 遥控器）暂停或继续 |
| **Right arrow**（右方向键） | 跳到下一张幻灯片或下一个视频 |
| **Left arrow**（左方向键） | 返回上一张幻灯片或上一个视频 |
| **Fast Forward**（快进） | 在视频中快进 10 秒。在幻灯片上，则跳到下一项 |
| **Rewind**（快退） | 在视频中后退 10 秒。在幻灯片上，则返回上一项 |
| **Up arrow**（上方向键） | 打开 **Jump to an Item**，跳转到特定项目 |
| **Down / Back** | 退出播放器 |
| **Previous / Info** | 在带有这些按钮的遥控器上同样可以退出播放器 |

在第一项上按 **Left arrow**（左方向键）也会退出播放器；此外，如果内容不循环播放，则向前跳过最后一项同样会退出播放器。

:::tip
在支持触控的遥控器上也可以使用滑动操作：向左滑动可前进，向右滑动可后退，向下滑动可打开 **Jump to an Item**，向上滑动则退出播放器。
:::

## 视频和幻灯片

暂停视频或幻灯片时，屏幕上会出现暂停指示器（视频还会显示进度条），并保持显示直到你恢复播放。按 **Select**、**Play-Pause** 或 **Play** 即可恢复。

如果在**设置**中开启了 **Show Slide Titles**，每张新幻灯片或视频加载时，其标题会在左上角以短暂的提示框形式出现。首次打开播放器时，FreePlay 还会在屏幕底部短暂显示 **Player Controls** 提示卡（你随时可以在 **Settings > Reset Tutorials** 中重新查看）。

视频播放完毕后会自动前进到下一项。设置为循环的视频会重复播放，直到你跳到下一项。播放完最后一项后，播放器会退出，除非内容设置为循环播放（如[公告](./announcements.md)那样）。

图片幻灯片会在几秒后自动切换（除非服务商设置了自己的时间，否则为 5 秒）。按**右方向键**可提前切换，或暂停以让幻灯片停留在屏幕上。

如果文件需要超过一秒才能打开，FreePlay 会显示 **Loading video...** 或 **Loading image...**。无法打开的文件会显示 **Video failed to load** 或 **Image failed to load**，并附上 **Skipping to next item...**，FreePlay 会在几秒后跳到下一项。参见[排查 FreePlay 问题](../getting-started/troubleshooting.md#video-failed-to-load-or-image-failed-to-load)。

## 跳转到某一项

播放期间按**上**键即可打开 **Jump to an Item**。它会以每行三个的形式显示所有项目（包括缩略图和标题），并用绿色的 **NOW PLAYING** 标记正在播放的项目。高亮默认位于当前项目上。移动到任意项目并按 **Select** 即可直接跳转到该项目。按 **Back** 可关闭列表且不做任何更改。

打开 **Jump to an Item** 期间播放会暂停。使用 **Back** 关闭它后，当前项目会从头开始播放。

## 退出播放器

按遥控器上的 **Down** 或 **Back** 即可离开播放器。你最终返回的位置取决于你所播放的内容：

- **服务商内容**——返回内容浏览器，并位于存放你所播放内容的文件夹中
- **计划**——返回计划下载屏幕。参见[播放今日计划](../plan-mode/playing-todays-plan.md)
- **下载内容或公告**——返回 **Downloads** 屏幕

:::info
播放器打开期间屏幕会保持唤醒，因此电视在课程进行中不会进入休眠。
:::

## 相关文章

- **[浏览和下载内容](./browsing-content.md)**——查找内容并将其下载以供离线播放
- **[下载与存储](../getting-started/downloads-and-storage.md)**——重新播放或删除电视上保存的内容
- **[电视上的已安排播放](../scheduled-mode/scheduled-playback.md)**——与日历关联的屏幕所使用的遥控器操作说明
