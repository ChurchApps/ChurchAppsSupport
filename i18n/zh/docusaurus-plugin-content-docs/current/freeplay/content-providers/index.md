---
title: "内容提供方"
description: "在 FreePlay 电视应用程序中，从 Lessons.church、Dropbox、OneDrive 与其他提供方浏览并下载课程教材、视频和图片。"
---

# 内容提供方

<div class="article-intro">

内容提供方是为电视播放提供课程教材、视频和图片的外部服务。FreePlay 支持多种提供方，让您可以在同一个应用程序中，从不同来源浏览并下载内容。

</div>

## 可用的提供方

FreePlay 目前包含以下提供方：

- **SignPresenter**——为教会提供的演示与标牌内容。使用二维码与短代码连接
- **[Lessons.church](../../lessons-church/index.md)**——免费的开源儿童事工课程。无需登录
- **B1.Church**——来自您自己 B1 Admin 设置的当前服事计划。使用二维码与短代码连接，并可提供**今日计划**——请参阅[播放今日计划](../plan-mode/playing-todays-plan.md)
- **Bible Project**——探索圣经的视频与资源。无需登录
- **Dropbox**——浏览并播放您自己 Dropbox 中的图片与视频。使用手机登录
- **Jesus Film Project**——来自 Jesus Film Project 的电影与视频片段。无需登录
- **GO! Curriculum**——来自 gocurriculum.com 的课程，依年龄组（**Elementary** 与 **Preschool**）、合集与课程进行组织。您只会看到 Go 会员所包含的年龄组与视频。使用手机登录
- **OneDrive**——浏览并播放您自己 Microsoft OneDrive 中的图片、视频与音频。使用手机以您的 Microsoft 账户登录

这些卡片在**提供方**页面上依此顺序显示。各种登录方式请参阅[连接内容提供方](./connecting-providers.md)。

您也可以使用列表末尾的**新增提供方**卡片，从 `.json` 配置文件新增自己的提供方。请参阅[新增自订提供方](./connecting-providers.md#adding-a-custom-provider)。

:::note
Google Drive 与 FreeShow 已不再显示在 FreePlay 电视应用程序中。若要在电视上使用 Google Drive 的内容，请在 [FreePlay Admin](../scheduled-mode/building-playlists.md#connecting-providers) 中连接它，将文件添加到播放列表，然后排定该播放列表。
:::

:::info
部分提供方仍在陆续新增。如果某个提供方卡片显示「即将推出」，表示目前尚无法连接。
:::

## 提供方的运作方式

每个提供方都有自己的内容资料库，内容以文件夹和文件的形式组织。连接提供方后，其内容会出现在文件夹浏览器中，您可以在其中进入各个分类、选择项目，并将其下载以供播放。

已连接的提供方会显示在屏幕左侧的侧边栏中，位于**浏览**标题之下。您可以在侧边栏中选择提供方以在不同的内容来源之间切换，在设置期间可轻松跳转。

您也可以从任何已连接的提供方中选择一个文件夹，在电视上作为[公告](./announcements.md)循环播放。

:::tip
您在电视上连接的提供方仅适用于该电视。如果您使用[排程模式](../scheduled-mode/index.md)，请改为在 FreePlay Admin 中连接提供方一次，之后每台排程屏幕都能从这些提供方播放内容。
:::

## 本节内容

- **[连接到提供方](./connecting-providers.md)**——如何验证并连接
- **[浏览与下载内容](./browsing-content.md)**——浏览文件夹、下载文件并播放内容
- **[播放内容](./playing-content.md)**——电视遥控器操作、跳过，以及跳至任一幻灯片
- **[公告](./announcements.md)**——从提供方循环播放幻灯片文件夹
