---
title: "教室页面、订阅源与 B1 小组"
sidebar_label: "分享与订阅源"
description: "与家长和教师分享 Lessons.church 教室最近或即将到来的课程，将其关联到 B1 小组，并获取数字标牌的订阅源地址。"
---

# 教室页面、订阅源与 B1 小组

<div class="article-intro">

Lessons.church 门户中的每个教室都有一个公开页面、一个播放列表订阅源，以及两个可选的 B1 小组链接。这些功能让家长能够看到孩子学过的内容，让教师能够看到即将到来的课程，也让电视或标牌播放器能够显示已安排的课程。本指南将介绍每项功能以及在哪里找到这些链接。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 先在门户中[设置至少一个教室](./setting-up-classrooms.md)
- 为其[安排一节课程](./scheduling-lessons.md)，以便页面和订阅源有内容可显示

</div>

## 打开订阅框

1. 登录并进入 **Schedules**（即门户中的 **Classroom Management**（教室管理）页面）。
2. 在 **Classrooms**（教室）框中，点击某个教室旁边的 **Subscribe to feed**（订阅订阅源）（RSS）图标。
3. **Subscribe**（订阅）框会在日程上方打开，包含三个部分：**Display in Your Classroom**（在您的教室中显示）、**Use with Digital Signage**（用于数字标牌）和 **Share Your Current Lesson**（分享您当前的课程）。点击 **Done**（完成）即可关闭。

框中的每个链接都专属于您所点击的教室。

## 在您的教室中显示

在教室电视上播放已安排课程最简单的方式，是使用免费的 [FreePlay](https://freeplay.church) 应用。将其与您的教会配对后，它就会播放教室日程中的内容。设置请参阅 [FreePlay 文档](/docs/freeplay/)。带领者可以通过 B1 应用在手机上跟随课程，详见[在 B1 应用中授课](../presenting/b1-teacher-view.md)。

## 用于数字标牌

如果您已在使用数字标牌软件，教室提供了一个播放列表订阅源，您可以将其指向该地址：

1. 在 **Subscribe** 框中，于 **Use with Digital Signage** 下，右键点击 **this url**（此网址）并复制链接。其格式为 `https://api.lessons.church/classrooms/playlist/CLASSROOM_ID`。
2. 将其添加到您的标牌软件中。该框链接到 SignPresenter 的说明，介绍如何连接 Lessons.church 订阅源；其他接受 JSON 播放列表网址的播放器操作方式相同。

该订阅源始终返回该教室当前已安排课程的媒体，因此您只需设置一次，它就会随您的日程更新。

## 分享您当前的课程

每个教室都有一个公开页面，地址为 `https://lessons.church/classroom/CLASSROOM_ID`。打开该页面无需登录。

- **给家长和学生** -- 链接到 **this page**（此页面）（**Share Your Current Lesson** 下的第一个链接）。页面标题为教室名称加上 **Lesson**，并按最新优先列出最近的课程（最多四节）。每项显示日期、课程图片、名称、标题和描述；如果课程包含供家长带回家的内容，还会显示 **Bottom line**（核心要点）、**Verse**（经文）、**Question**（问题）以及任何可选备注。点击某项即可打开完整课程。
- **给教师** -- 分享第二个链接，它会在网址后添加 `?upcoming=1`。该版本会按最近优先列出接下来的四节已安排课程，便于教师提前准备。

:::tip
如果您已在 B1 Admin 中上传教会标志，该页面顶部会显示该标志。点击订阅框中的 **here** 链接（会打开 B1 Admin 设置）即可上传。
:::

## 将教室关联到 B1 小组

教室编辑表单包含两个可选的小组字段，用于将教室与 B1 应用连接：

1. 在 **Classrooms** 框中，点击 **Edit classroom**（编辑教室）（铅笔）图标。
2. 选择 **Volunteer Team (optional)**（志愿者团队（可选））。列表会显示您教会在 B1 中的团队。该团队的成员可在 B1 应用中访问教室即将到来的课程。
3. 选择 **Parent/Student Group (optional)**（家长/学生小组（可选））。列表会显示您教会的标准小组。该小组的成员可在 B1 应用中访问近期课程。
4. 点击 **Save**（保存）。

如果不使用某个字段，请将其保留为 **None**（无）。团队成员所看到的内容，请参阅[在 B1 应用中授课](../presenting/b1-teacher-view.md)。

:::info
通过 B1 Admin 服事计划安排课程的教会，会改为在 B1 中的小组页面上查看供家长带回家的内容。此处介绍的教室页面适用于在 Lessons.church 门户中安排课程的教会。
:::

## 相关文章

- [设置教室](./setting-up-classrooms.md)——创建和编辑教室
- [安排课程](./scheduling-lessons.md)——将课程放入教室日历
- [在 B1 应用中授课](../presenting/b1-teacher-view.md)——志愿者如何在手机上打开课程
- [管理课程](../admin/managing-lessons.md)——内容管理员在哪里输入供家长带回家的字段
