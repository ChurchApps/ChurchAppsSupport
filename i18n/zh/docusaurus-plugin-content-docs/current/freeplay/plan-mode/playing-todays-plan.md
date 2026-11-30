---
title: "播放今日计划"
description: "在 FreePlay 电视上使用“今日计划”屏幕：下载当前的服事计划、按下开始计划、了解其刷新方式，并在结束后关闭计划模式。"
---

# 播放今日计划

<div class="article-intro">

当电视跟随 B1 Admin 中的某个计划类型后，侧边栏顶部就会出现**今日计划**项目。它会打开计划下载屏幕，FreePlay 会在此获取当前计划的媒体，课程开始时由志愿者按下**开始计划**。本页介绍该屏幕、计划如何保持最新，以及如何停止跟随计划。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 在 B1 Admin 中将电视与某个计划类型配对。请参阅[配对您的设备](./device-pairing.md)
- 请确认 B1 Admin 中已为该计划类型排定计划

</div>

## “今日计划”屏幕

在侧边栏顶部选择**今日计划**。FreePlay 会为电视的计划类型加载当前计划，并显示：

- 计划的封面图（如果有的话）
- 计划**标题**（若没有标题则显示**Service Plan**），以及其**服事日期**
- 在计划文件保存到电视的过程中，显示**Downloading Item X of Y**（正在下载第 X 项，共 Y 项）
- 所有文件下载完成后，显示**开始计划**按钮
- 底部的小字会显示 FreePlay 的版本号

打开此屏幕时会隐藏侧边栏，使计划画面占满电视。按下**返回**即可重新显示侧边栏。

:::tip
每次应用启动时，FreePlay 也会在后台下载当前计划，因此在您打开**今日计划**之前，文件通常已经准备就绪。
:::

## 开始播放

1. 等待**开始计划**出现。
2. 按下遥控器上的**确定**。
3. 播放器会按顺序打开计划中的各个项目。遥控器的用法请参阅[播放内容](../content-providers/playing-content.md)。按**上**可跳到任一项目，按**返回**则回到计划下载屏幕。

## 计划如何保持最新

- 当**今日计划**屏幕开启时，FreePlay 每小时会重新检查一次计划，并下载任何有变动的内容。
- 每周，当 B1 Admin 为该计划类型提供新的当前计划时，电视会自动获取，无需有人重新配对电视。
- 已下载的计划也会列在**设置 > 下载**中，因此您可以重新播放或删除某个计划。请参阅[下载与存储](../getting-started/downloads-and-storage.md)。

## 计划无法加载时

- 若出现 **The plan could not be loaded**（无法加载计划），并附有 **Make sure a plan is scheduled for this plan type**（请确认已为此计划类型排定计划），表示 B1 Admin 中该计划类型没有当前计划。请排定一个计划，然后选择 **Try Again**（重试）。
- 若出现 **Offline: Internet access is currently unavailable**（离线：目前无法连接互联网），表示电视无法连接互联网。若该计划先前已下载，请按下**开始**仍可播放。请参阅[疑难解答 FreePlay](../getting-started/troubleshooting.md#the-tv-says-offline-internet-access-is-currently-unavailable)。

## 将 B1.Church 连接为内容提供商 {#connecting-b1church-as-a-provider}

B1.Church 内容提供商可在无需配对码流程的情况下提供相同的当前计划：

1. 打开**设置 > 提供商**，并选择 **B1.Church**。
2. 依照屏幕上的 **Connect to B1.Church**（连接到 B1.Church）步骤操作（扫描二维码或访问所示网址，然后输入代码）。请参阅[连接提供商](../content-providers/connecting-providers.md#device-flow-authentication-qr-code)。
3. 若 B1 Admin 中的批准同时为此电视指派了计划类型，FreePlay 会显示 **Connected!**（已连接！）并打开计划下载屏幕。此后，侧边栏中会出现**今日计划**。

连接 B1.Church 后，其**提供商设置**屏幕上会有 **Auto-Download Today's Lesson**（自动下载今日课程）开关（*Use this provider as the source of today's lesson and pre-download files*，将此提供商用作今日课程的来源并预先下载文件）。开启后，B1.Church 会成为**今日计划**的来源，并立即下载当前计划。此开关只会为 B1.Church 显示，因为它是电视上唯一能够提供计划的提供商。

## 关闭计划模式

电视上的计划模式没有取消配对的按钮；当电视跟随计划时，**设置**中的**配对到日历**一行会持续显示 **Not paired**（未配对）。若要停止跟随计划：

- **在 B1 Admin 中**，从**个人资料 > 设备**中移除该屏幕。电视便不会再接收该计划类型的计划。
- **在电视上**，若已将 B1.Church 连接为提供商，请打开**设置 > 提供商 > B1.Church**，并关闭 **Auto-Download Today's Lesson**。FreePlay 会忘记当前计划，**今日计划**也会从侧边栏消失。
- **改为将电视配对到日历。** 配对到日历的电视总会打开排定的播放器。请参阅[配对屏幕](../scheduled-mode/pairing-a-screen.md)。

## 相关文章

- **[配对您的设备](./device-pairing.md)** - 使用四位代码将电视与计划类型配对
- **[播放内容](../content-providers/playing-content.md)** - 播放期间的遥控器操作
- **[安排日历](../scheduled-mode/scheduling-the-calendar.md)** - 在设定的时间播放当前计划，无需有人按下开始
