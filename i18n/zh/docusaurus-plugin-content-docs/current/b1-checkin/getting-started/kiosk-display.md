---
title: "签到亭显示、待机屏幕与语言"
sidebar_label: "显示与语言"
description: "B1 Checkin 如何显示教会的标志、颜色、背景图片和待机屏保，以及签到亭支持哪些语言。"
---

# 签到亭显示、待机屏幕与语言

<div class="article-intro">

B1 Church Checkin 会自动采用您教会的品牌设计：页眉中的标志、应用颜色、可选的背景图片，以及在无人使用平板时播放的待机屏保。这些设置在 B1 Admin 中配置一次，即可应用于每台签到亭。签到亭的语言跟随平板的语言设置。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- [登录](./logging-in.md)签到亭并选择您的教会
- 品牌设置由教会管理员在 B1 Admin 中完成 -- 请参阅[自定义签到亭外观](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)

</div>

## 教会标志 {#church-logo}

选定教会后，每个屏幕的页眉都会显示 B1 Admin 教会设置中的**浅色标志**。如果尚未上传标志，则改为显示 B1 Church Checkin 标志。在[待机屏幕](#idle-screen)和[选择教会](./logging-in.md#selecting-your-church)时的教会列表上，也会显示同一标志。

点击标志即可进入隐藏的[管理员设置](./admin-settings.md)入口：快速连续点击七次。

## 颜色 {#colors}

签到亭使用教会应用主题的**浅色模式**颜色，该主题在 B1 Admin 中的 **Mobile > App Theme**（移动端 > 应用主题）下设置（参见[应用主题](../../b1-admin/settings/mobile-app.md#app-theme)）：

- **主要**颜色用于填充页眉和主要按钮，例如 **Check In**（签到）和 **Search**（搜索）。
- **次要**颜色用于强调元素。
- 主要**对比**颜色用于这些按钮上的文字。

如果教会未设置应用主题，签到亭将使用其默认的蓝色。

## 背景图片 {#background-image}

如果管理员上传了签到亭的**背景图片**（Background Image），它会显示在每个签到亭屏幕的背后，并覆盖一层浅色遮罩，以确保文字和按钮清晰可读。在 B1 Admin 中删除该图片即可恢复为纯色背景。

## 待机屏幕 {#idle-screen}

待机屏幕是一个屏保，当签到亭无人操作时，会在[查找成员屏幕](../check-in/looking-up-members.md)上播放。

- 只有在管理员开启了 **Enable idle screen**（启用待机屏幕）并至少添加了一张带图片的幻灯片时才会运行。如果没有幻灯片，无论签到亭闲置多久都不会有任何变化。
- 在查找成员屏幕上经过配置的 **Timeout (seconds)**（超时时间（秒））无触摸后（若未设置，则为 120 秒），幻灯片会全屏淡入并缓慢放大。每张幻灯片显示其自身的 **Duration (s)**（时长（秒））（若未设置，则为 10 秒），按 B1 Admin 中设置的顺序循环播放。
- 教会标志和闪烁的 **Tap to check in**（点击签到）提示会显示在底部。
- 点击屏幕任意位置即可关闭幻灯片并返回查找成员屏幕。

待机屏幕不会出现在其他屏幕上。取而代之的是，签到亭会通过隐私超时来保护中途离开的家庭。参见下方的[清除未完成的签到](#clearing-an-unfinished-check-in)。[访客登记表](../check-in/looking-up-members.md#registering-as-a-guest)是个例外：若 2 分钟内没有输入或触摸，它会自动关闭。

:::tip
可将待机屏幕用于讲道系列的宣传图、即将举行的活动，或"欢迎 -- 点击签到"之类的幻灯片。图片会全屏显示，因此采用平板横纵比的横向图片效果最佳。
:::

## 清除未完成的签到 {#clearing-an-unfinished-check-in}

在查询、家庭、选择房间、添加访客、扫描器、签到完成和签出界面上，签到亭会监测 2 分钟内是否有触摸。在最后 15 秒，它会显示 **Still here?**（还在吗？）-- *15 秒后清除家庭信息。* 点击任意位置（**Tap to continue**，点击以继续）即可保持当前屏幕。若无人点击，签到亭会清除该家庭的信息，并返回其[站点模式](./admin-settings.md#self-service-and-manned-stations)的起始界面：查询界面，或签出站点上的签出数字键盘。计时器结束时，不会为任何人办理签到或签出。

无论待机屏幕是否开启，此超时都是内置的。

## 外观更改何时生效 {#when-appearance-changes-take-effect}

签到亭会在启动时下载标志、颜色、背景和待机屏幕设置，并且每次[服务屏幕](../check-in/selecting-service.md)打开时都会再次下载。在 B1 Admin 中更改设置后，请在签到亭上打开[管理员设置](./admin-settings.md)并点击 **Change Service**（更改服务）（或重新启动应用）以获取更改。最近下载的主题会缓存在平板上，因此即使在无网络连接的情况下启动，签到亭的外观仍然正常。

## 语言 {#language}

签到亭以**平板的语言**显示其屏幕。应用内没有语言设置；请在平板的系统设置中更改，然后重新打开应用。

支持的语言包括中文、捷克语、荷兰语、英语、菲律宾语（他加禄语）、法语、德语、印地语、意大利语、韩语、挪威语、葡萄牙语、俄语、西班牙语、斯瓦蒂语和瑞典语。设置为其他任何语言的平板将显示英文。

需要注意的几点：

- 姓名、小组名称、服务名称和公告文字均来自您在 B1 Admin 中的数据，无论签到亭使用何种语言，都会按输入的内容显示。
- 诸如 **Closed · opens Sun 9:30 AM**（已关闭 · 周日 9:30 AM 开放）之类的时间会按签到亭的语言进行格式化。
- 在打印的标签上，**Check-in Type**（签到类型）文字（Member（成员）、Guest（访客）、Volunteer（志愿者））以及两岁以下儿童的年龄（例如"18 mo"）会以签到亭的语言打印。[标签设计器](../../b1-admin/attendance/labels.md)中的条件（例如"Check-in Type equals Guest"）无论签到亭使用何种语言，仍会正常匹配。

## 方向 {#orientation}

应用在 iPad 和 Android 平板上均以**纵向**运行。请将平板竖直安装或放置。

## 相关文章

- [自定义签到亭外观](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)——这些设置在 B1 Admin 中的部分
- [管理员设置与签到亭 PIN](./admin-settings.md)——每台平板的设置
- [查找成员](../check-in/looking-up-members.md)——待机屏幕所在的屏幕
