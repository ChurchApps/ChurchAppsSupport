---
title: "播放今日计划"
description: "在 FreePlay 电视上使用「今日计划」画面：下载当前的服事计划、按下开始计划、了解其刷新方式，并在完成后关闭计划模式。"
---

# 播放今日计划

<div class="article-intro">

当电视从 B1 Admin 跟随某个计划类型后，侧边栏顶部就会出现**今日计划**项目。点击它会打开计划下载画面，FreePlay 会在此获取当前计划的媒体，课程开始时志愿者按下**开始计划**。本页说明该画面、计划如何保持最新，以及如何停止跟随某个计划。

</div>

## 教学影片

<YouTube id="bmcNuFINZNs" title="Playing Today's Plan with Plan Mode" next="Scheduled Playback on the TV" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>开始之前</h4>

- 在 B1 Admin 中将电视与计划类型配对。请参阅[配对您的设备](./device-pairing.md)
- 确保 B1 Admin 中已为该计划类型排定计划

</div>

## 今日计划画面

选择侧边栏顶部的**今日计划**。FreePlay 会为电视的计划类型加载当前计划，并显示：

- 计划的封面图片（如果有的话）
- 计划**标题**（若没有标题则显示**服事计划**）及其**服事日期**
- 计划文件正在保存到电视时显示的**正在下载第 X 项，共 Y 项**
- 所有文件下载完成后显示的**开始计划**按钮
- 底部小字显示的 FreePlay 版本号

此画面打开时会隐藏侧边栏，让计划占满整个电视屏幕。按**返回**即可打开侧边栏。

:::tip
每次应用程序启动时，FreePlay 也会在后台下载当前计划，因此在您打开**今日计划**之前，文件通常已经准备就绪。
:::

## 开始播放

1. 等待**开始计划**出现。
2. 按遥控器上的**选择**。
3. 播放器会按顺序打开计划的项目。依照[播放内容](../content-providers/playing-content.md)中的说明使用遥控器。按**上**可跳至任一项目，按**返回**则回到计划下载画面。

## 计划如何保持最新

- 当**今日计划**画面打开时，FreePlay 每小时会重新检查一次计划，并下载有变动的内容。
- 每周，当 B1 Admin 为该计划类型有新的当前计划时，电视会自动取得。无需重新配对电视。
- 已下载的计划也会列在**设置 > 下载**中，您可以重播或删除它。请参阅[下载与存储](../getting-started/downloads-and-storage.md)。

## 计划无法加载时

- 如果电视上已保存有计划，它会提供该计划，并附带说明 **Couldn't check for a newer plan. This is the one saved on this TV.**
- **无法加载计划**，并附带**请确保已为此计划类型排定计划**，表示 B1 Admin 中该计划类型没有当前计划。请排定一个计划，然后选择**重试**。
- **您已离线**（**目前无法访问互联网**）表示电视无法连接互联网。如果计划先前已下载，请按**播放已下载的内容**，即可照常播放。请参阅[FreePlay 故障排除](../getting-started/troubleshooting.md#the-tv-says-youre-offline)。

## 将 B1.Church 连接为提供方 {#connecting-b1church-as-a-provider}

B1.Church 内容提供方可提供相同的当前计划，且无需配对代码流程：

1. 打开**设置 > 提供方**，然后选择**B1.Church**。
2. 按照电视上的**连接到 B1.Church**步骤操作（扫描二维码或访问显示的网址，并输入代码）。请参阅[连接内容提供方](../content-providers/connecting-providers.md#device-flow-authentication-qr-code)。
3. 如果 B1 Admin 中的批准同时也为此电视指派了计划类型，FreePlay 会显示**已连接！**，并打开计划下载画面。此后，侧边栏便会出现**今日计划**。

连接 B1.Church 后，其**提供方设置**画面会有**自动下载今日课程**开关（*将此提供方作为今日课程的来源并预先下载文件*）。开启此开关后，B1.Church 会成为**今日计划**的来源，并立即下载当前计划。此开关仅对 B1.Church 显示，因为它是电视上唯一能够提供计划的提供方。

## 关闭计划模式

电视上没有用于计划模式的取消配对按钮；当电视跟随某个计划时，**设置**中的**配对到日历**一行仍会显示**未配对**。若要停止跟随计划：

- **在 B1 Admin 中**，从**个人资料 > 设备**中移除该屏幕。电视将不再接收该计划类型的计划。
- **在电视上**，如果已连接 B1.Church 作为提供方，请打开**设置 > 提供方 > B1.Church**，并关闭**自动下载今日课程**。FreePlay 会忘记当前计划，**今日计划**也会从侧边栏消失。
- **改为将电视配对到日历。** 与日历配对的电视总会打开到排程播放器。请参阅[配对屏幕](../scheduled-mode/pairing-a-screen.md)。

## 相关文章

- **[配对您的设备](./device-pairing.md)**——使用四位字母代码将电视与计划类型配对
- **[播放内容](../content-providers/playing-content.md)**——播放期间的遥控器操作
- **[排定日历](../scheduled-mode/scheduling-the-calendar.md)**——在设定的时间播放当前计划，无需有人按下开始
