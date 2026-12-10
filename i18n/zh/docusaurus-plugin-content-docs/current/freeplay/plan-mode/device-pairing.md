---
title: "配对您的设备"
description: "使用电视上显示的四位字母配对码，在 B1 Admin 中将 FreePlay 电视与服务计划类型配对，然后下载该计划的媒体内容以供计划模式播放。"
---

# 配对您的设备

<div class="article-intro">

要使用计划模式，您需要在 B1 Admin 中将电视与服务计划类型配对。FreePlay 会在电视上显示一个简短的配对码。您在 B1 Admin 中输入该配对码，并选择要跟随的计划类型，之后电视就会每周自动获取该计划的内容。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 安装并启动 FreePlay。请参阅[入门指南](../getting-started/index.md)
- 需要能够使用电脑或手机访问 **B1 Admin** 以完成配对

</div>

## 生成配对码

1. 在电视上，打开侧边栏底部的 **Settings**（设置）。
2. 选择 **Pair to a calendar**（与日历配对）。
3. FreePlay 会以大号字母显示一个四位字母的配对码，旁边是一个二维码。
4. 在配对码下方，一个闪烁的 **Waiting for confirmation**（等待确认）指示灯表示 FreePlay 正在等待您完成配对。

同一个配对码既适用于 FreePlay Admin 中的[定时模式](../scheduled-mode/index.md)，也适用于 B1 Admin 中的计划模式。屏幕上的二维码和 **freeplay.church/pair** 地址会打开 FreePlay Admin。对于计划模式，请忽略它们，并按照下文所述在 B1 Admin 中输入配对码。

## 在 B1 Admin 中输入配对码

1. 在 B1 Admin 中，前往 **Profile**（个人资料）> **Devices**（设备），然后点击 **Add Screen**（添加屏幕）。
2. 在 **Pairing Code**（配对码）中输入电视上显示的四个字母。
3. 在 **Show Plans For**（显示以下计划）下，选择您希望此屏幕跟随的计划类型，例如“Sunday Service”（主日崇拜）。
4. 保存。

FreePlay 每隔几秒钟就会检查一次配对是否完成。一旦 B1 Admin 确认配对，电视会显示 **Connected!**（已连接！），并进入计划下载屏幕。

## 下载计划内容

配对后，FreePlay 会加载该计划类型的当前计划。它会显示：

- 计划名称和服务日期
- 课程名称（如果计划包含课程内容）
- 显示 **Downloading item X of Y**（正在下载第 X 项，共 Y 项）的进度指示

所有媒体文件下载完成后，会出现 **Start Plan**（开始计划）按钮。在遥控器上按 **Select** 即可开始播放。

:::tip
在此屏幕打开期间，计划每小时会自动刷新一次，并且每次 FreePlay 启动时也会刷新。如果有人在白天更新了计划，FreePlay 会自行获取这些更改。有关此屏幕的其他内容，请参阅[播放今日计划](./playing-todays-plan.md)。
:::

如果电视无法连接互联网，FreePlay 会改为显示 **You're offline**（您处于离线状态）和 **Internet access is currently unavailable**（当前无法访问互联网）。如果计划是之前下载的，则会出现 **Play Downloaded Content**（播放已下载的内容）按钮，让您仍然可以播放。

## 如果配对失败

如果 FreePlay 无法生成配对码（例如由于网络问题），您会看到一条错误消息，并带有 **Try Again**（重试）按钮。请确保电视已连接互联网，然后重试。

:::warning
配对码在 15 分钟后过期。旧的配对码用完后，FreePlay 会自动显示新的配对码，您也可以随时选择 **Generate New Code**（生成新配对码）。如果您输入的配对码无效，请使用电视当前显示的配对码。
:::

## 相关文章

- **[计划模式概述](./index.md)** - 计划模式与定时模式的区别
- **[播放今日计划](./playing-todays-plan.md)** - 开始计划、保持计划为最新，以及关闭计划模式
- **[配对屏幕](../scheduled-mode/pairing-a-screen.md)** - 改为在 FreePlay Admin 中将同一台电视与日历配对
- **[播放内容](../content-providers/playing-content.md)** - 计划播放时的播放器控制
