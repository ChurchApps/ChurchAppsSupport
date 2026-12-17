---
title: "排程模式"
description: "在 FreePlay Admin 中设置 FreePlay 电视，依日历播放播放列表，让屏幕按时自动开始和停止，并在 Wi-Fi 中断时持续播放。"
---

# 排程模式

<div class="article-intro">

排程模式让 FreePlay 电视自行运行。您可以在 [admin.freeplay.church](https://admin.freeplay.church) 的 **FreePlay Admin** 中建立播放列表，并将其放到日历上。每台与该日历配对的电视都会下载未来一周的内容，并依照时钟播放排定的内容，无需有人按下开始。由于文件已预先下载，即使 Wi-Fi 中断，播放也会持续进行。

</div>

:::tip
FreePlay Admin 使用您的 ChurchApps 登录信息，与您在 B1 Admin 中使用的相同。无需另外建立账户。请参阅[FreePlay Admin 导览](./getting-around-freeplay-admin.md)，了解如何登录并找到各项功能。
:::

## 运作方式

FreePlay Admin 有四个主要页面，列在网站顶部：

- **[屏幕](./managing-screens.md)**——您已配对的电视及其状态
- **[日历](./scheduling-the-calendar.md)**——播放什么内容，以及何时播放。每个日历都是一个每周的排程，通常对应一个地点，例如大厅；与其配对的每台屏幕都会播放其中的内容
- **[播放列表](./building-playlists.md)**——您从内容提供方中挑选的图片与视频循环
- **[提供方](./building-playlists.md#connecting-providers)**——播放列表所取用的内容来源。您只需为整个教会连接一次每个提供方

当没有排定任何内容时，日历的屏幕会播放其**默认循环**。若日历没有默认循环，屏幕就会变黑。

## 与计划模式的差异

- **[计划模式](../plan-mode/index.md)**会跟随 B1 Admin 中的某一种服事计划类型。有人在电视上按下**开始计划**，课程才会播放
- **排程模式**则跟随日历。内容会在您设定的时间开始和停止，因此很适合大厅的讯息牌、公告循环，以及需要在人员走进教室前就播放课程的教室

日历活动仍然可以播放服事计划。在新增活动时，于**服事计划**下选择计划类型，屏幕便会播放 B1 Admin 中该周的计划。这也包括 GO! Curriculum 的课程，即使您已在计划中自订过它们。屏幕会使用 B1 Admin 中与该计划类型所属事工相连的 GO! Curriculum 登录，若该事工没有相连，则使用教会的 GO! Curriculum 连接。

## 入门 {#getting-started}

在您完成以下每个步骤之前，**屏幕**页面会显示**开始使用**清单，每个步骤都附有连结：

1. **连接提供方**——在**提供方**页面上链接 Dropbox、OneDrive、Lessons.church 或其他来源
2. **建立播放列表**——从提供方中挑选图片与视频
3. **放到日历上**——新增日历，然后选择播放的内容与时间，或设置其默认循环
4. **配对屏幕**——输入电视上显示的四位字母代码，并选择其日历

点击**隐藏**即可关闭此清单。

:::tip
按 **Ctrl+K**（Mac 上为 **⌘K**）、按 **/**，或点击页眉中的搜索框，即可打开命令面板。从那里您可以跳至任何页面，或执行**配对屏幕**、**新增播放列表**、**新增日历活动**或**新增日历**等操作。请参阅[FreePlay Admin 导览](./getting-around-freeplay-admin.md#the-command-palette)。
:::

## 本节内容

- **[FreePlay Admin 导览](./getting-around-freeplay-admin.md)**——登录、找到四个页面，并使用命令面板
- **[配对屏幕](./pairing-a-screen.md)**——在电视上显示代码，并在 FreePlay Admin 中配对
- **[管理屏幕](./managing-screens.md)**——检查状态与下载，并在日历之间移动屏幕
- **[连接提供方与建立播放列表](./building-playlists.md)**——链接内容来源，并建立图片与视频的循环
- **[排定日历](./scheduling-the-calendar.md)**——新增日历、决定播放内容与时间，以及提早结束时的处理方式
- **[电视上的排程播放](./scheduled-playback.md)**——电视自行执行的操作，以及播放期间如何使用遥控器
