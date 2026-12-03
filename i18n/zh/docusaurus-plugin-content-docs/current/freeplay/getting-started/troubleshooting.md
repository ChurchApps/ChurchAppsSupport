---
title: "FreePlay 故障排除"
description: "修复 FreePlay TV 应用的常见问题：离线画面、无法播放的视频、过期的配对码或登录码、空文件夹，或电视丢失了排期。"
---

# FreePlay 故障排除

<div class="article-intro">

大多数 FreePlay 问题都源于网络连接、过期的代码或未能下载的文件。本页列出电视上可能显示的提示信息，说明每条信息的含义，以及应如何处理。

</div>

## 电视显示"Offline: Internet access is currently unavailable"（离线：目前无法访问互联网） {#the-tv-says-offline-internet-access-is-currently-unavailable}

当 FreePlay 无法连接互联网以加载当前计划，或加载时间超过数秒时，此画面会出现在[礼拜计划模式](../plan-mode/index.md)中。

- 如果计划之前已下载，画面会显示 **You can still play what was downloaded in advance.**（您仍可播放预先下载的内容。）按 **Start**（开始）即可从存储中播放。
- 如果尚未下载任何内容，画面会显示 **Nothing has been downloaded for offline play yet. Please check your connection and try again.**（尚未下载任何可离线播放的内容。请检查连接后重试。）将电视重新连接到 Wi-Fi，然后按 **Back**（返回）回到 **Content Providers**（内容提供方）画面，并再次打开 **Today's Plan**（今日计划）。

:::tip
在建筑物网络状况良好时下载本周的内容。所有下载的内容都可以在周日无需互联网的情况下播放。参见[下载与存储](./downloads-and-storage.md)。
:::

## 显示"Video failed to load"或"Image failed to load"（视频加载失败或图片加载失败） {#video-failed-to-load-or-image-failed-to-load}

播放期间，无法打开的文件会显示此提示，并在数秒内显示 **Skipping to next item...**（正在跳至下一项...），之后 FreePlay 会自动继续。超过 15 秒仍未开始播放的视频也会以同样的方式处理。

- **已下载的图片失败**时，会从存储中删除该图片，以便下次下载时获取新副本。请从其提供方重新下载该课程。
- **串流的视频失败**通常意味着网络较慢。请下载内容，而不是串流播放。
- **在已与日历配对的电视上**，FreePlay 会将有问题的文件移出轮播，并自动重新下载。

## 显示"Playback failed - Press back to return"（播放失败 - 按返回键返回）

播放器遇到了无法恢复的错误。按 **Back**（返回）离开播放器，然后重新打开该内容。如果同一项目每次都失败，请从 **Settings > Downloads**（设置 > 下载）中删除该下载，然后重新下载。

## 显示"The plan could not be loaded"（无法加载计划）

在计划模式下，这表示电视已配对，但没有可显示的计划。画面会附加 **Make sure a plan is scheduled for this plan type.**（请确保已为该计划类型安排计划。）请在 B1 Admin 中为该计划类型创建或安排计划，然后按 **Try Again**（重试）。

## 配对码或登录码已过期

- **配对此屏幕**的代码有效期为 15 分钟。旧代码过期时，FreePlay 会自动显示新代码；您也可以随时选择 **Generate New Code**（生成新代码）。请始终输入电视当前显示的代码。参见[配对屏幕](../scheduled-mode/pairing-a-screen.md)。
- **内容提供方的登录码**同样会过期。**Connect to**（连接到）画面会显示 **Code expires in N minutes**（代码将在 N 分钟后过期）。如果代码过期，您会看到 **Authentication code expired. Please try again.**（身份验证代码已过期，请重试。）请选择 **Generate New Code** 或 **Try Again**。参见[连接内容提供商](../content-providers/connecting-providers.md)。
- **生成配对码失败**表示电视无法连接互联网。请检查连接并选择 **Try Again**。

## "Your ... connection has expired"（"您的……连接已过期"） {#connection-expired}

电视打开某个提供商时，如果该提供商拒绝续期其登录，FreePlay 会显示 **Your (provider) connection has expired**（您的（提供商）连接已过期）以及 **Pair this TV again to keep showing its content.**（重新配对此电视，以继续显示其内容。）。选择 **Pair Again**（重新配对），即可直接进入该提供商的登录画面并重新连接。参见[连接内容提供商](../content-providers/connecting-providers.md)。

## FreePlay Admin 中显示"That code didn't match a TV"（该代码与任何电视都不匹配）

您输入的四个字母与任何等待配对的电视都不匹配。请核对屏幕上的代码，并确认它未过期。如果电视已切换到新的代码，请使用新代码。

## 文件夹中显示"No content available"（没有可用内容）

该文件夹为空，或提供方未返回任何内容。画面会建议 **Try Different Folder**（尝试其他文件夹）。按 **Back** 返回上一级，然后选择其他文件夹。如果需要登录的提供方在所有地方都显示空文件夹，请断开其连接，然后在 **Settings > Providers**（设置 > 提供方）中重新登录。

:::info
**GO! Curriculum**（GO! 课程）只会列出您的 Go 会员所包含的年龄组和视频。没有会员资格的登录账户只会看到空的库。小组指南仅为文本，因此不会在电视上显示。
:::

## 某个提供方卡片显示"Coming Soon"（即将推出）

该提供方在当前版本的 FreePlay 中尚不可用。选择它只会显示 **Coming Soon** 提示。

## 已配对的电视显示"Nothing is scheduled right now"（目前没有排定内容）

电视已与日历配对，但此时没有安排任何内容，且该屏幕组没有默认循环。请在 FreePlay Admin 中添加排期或设置默认循环。参见[安排日历](../scheduled-mode/scheduling-the-calendar.md)。电视会在约 10 分钟内获取更改；如果您重新启动 FreePlay，则会立即获取。

## 已配对的电视卡在"Downloading X of Y files"（正在下载第 X 个，共 Y 个文件）

电视尚未完成所需内容的下载。请确保它已联网，并且有可用存储空间。如果 FreePlay Admin 显示该屏幕有 **N files missing**（缺少 N 个文件），请参阅[下载与存储](./downloads-and-storage.md)，了解存储空间不足时下载会如何停止。

## 已配对的电视回到了显示配对码的画面

有人在 FreePlay Admin 中取消了该屏幕的配对，或其配对已被移除。请从 **Screens**（屏幕）页面重新配对。参见[配对屏幕](../scheduled-mode/pairing-a-screen.md)。

## FreePlay 打开到了错误的画面

- 与日历配对的电视总会打开到排定的播放器，并且每当 FreePlay 回到前台时都会返回该播放器。若要改为浏览内容，请在播放器中按 **Select**，然后选择 **Browse Content**（浏览内容）。参见[电视上的定时播放](../scheduled-mode/scheduled-playback.md)。
- 未配对的电视会打开到第一个已连接提供方的库；如果没有连接任何提供方，则打开到 **Content Providers** 画面。

## 查看 FreePlay 版本 {#finding-your-freeplay-version}

支持人员可能会询问电视正在运行的 FreePlay 版本。请打开 **Settings > Providers**（设置 > 提供方）。版本号会显示在 **Content Providers** 画面的右上角，例如 **v1.5.1**。在计划模式下，计划下载画面也会显示该版本号。对于与日历配对的电视，FreePlay Admin 会在该屏幕的 **Device**（设备）版块中列出 **App version**（应用版本）。

## 相关文章

- **[入门指南](./index.md)** - 安装和遥控器操作
- **[下载与存储](./downloads-and-storage.md)** - 管理保存在电视上的内容
- **[连接内容提供商](../content-providers/connecting-providers.md)** - 重新登录提供方
