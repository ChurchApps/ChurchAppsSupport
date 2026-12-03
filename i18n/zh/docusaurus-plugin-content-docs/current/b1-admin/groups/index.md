---
title: "B1 Admin 中的小组"
sidebar_label: "小组"
description: "在 B1 Admin 中设置和组织小组，包括类别、成员、日历和加入申请，并附有查找小组页面的指南。"
---

# 小组

<div class="article-intro">

**小组**板块让你将教会成员组织成事工、小组、圣经研读班、委员会等。小组是教会群体生活的骨干，在此板块中，你可以在一处创建、管理并与每个小组沟通。请注意，**团队（Teams**）与小组是分开的——团队用于服事和志愿者排班。

</div>

## 概览 {#overview}

小组按**类别**组织。类别是顶层标签，例如"小组""事工"或"委员会"。每个类别可以包含多个小组，便于将相关的小组归在一起。

打开小组页面时，你会看到一个 **Search groups...**（搜索小组）框、一排类别按钮，以及你所有小组的表格。每个小组的名称下方会显示其类别和标签，并附有成员人数。在搜索框中输入即可按名称或类别查找小组；点击 **All**（全部）或某个类别名称即可筛选列表（最大的五个类别显示为按钮，其余类别位于 **More categories**（更多类别）下）；点击 **Name**（名称）或 **People**（人员）列标题即可排序。若你的教会有多个[校区](../settings/campuses.md)，第二排按钮可让你只显示某一校区的小组：点击校区名称，或点击 **All campuses**（所有校区）即可全部显示。表格上方会显示结果数量（例如"24 个小组中的 8 个"）；点击其旁边的 **Clear filters**（清除筛选）即可重新显示所有小组。点击小组名称即可打开其页面——参见[小组页面](./group-page.md)的导览。

拥有 **Edit Groups**（编辑小组）权限的人，在类别之后还会看到 **Show archived**（显示已封存）按钮，点击后会将列表切换为已封存的小组，并在每个小组旁显示 **Restore**（恢复）链接。参见[封存小组](./creating-groups.md#archiving-a-group)。

页眉中的按钮用于访问本板块的其他功能：

- **Group Health**（小组健康状况）——比较所有小组的成员和出席情况。参见[小组健康状况](./groups-health.md)。需要 **View Group Members**（查看小组成员）权限。
- **pending requests**（待处理申请）（例如"2 pending requests"）——对拥有 **Edit Group Members**（编辑小组成员）权限的人，在有人等待加入小组时出现。参见[小组加入申请](./group-join-requests.md#for-administrators)。
- **Share**（分享）——获取教会公开小组页面的链接和二维码。参见[分享小组链接](./creating-groups.md#sharing-a-group-link)。
- **Export**（导出）——将小组列表下载为 CSV 文件（`groups.csv`）。文件中每个小组一行，包含 **Name**（名称）、**Category**（类别）、**Campus Id**（校区编号）、**Join Policy**（加入政策）、**Meeting Time**（聚会时间）、**Meeting Location**（聚会地点）、**Labels**（标签）、**Label Count**（标签数量）、**Member Count**（成员人数）和 **Tags**（标记）等栏位，以及该小组的其他设置。需要 **Edit Groups** 权限。
- **Add Group**（添加小组）——创建小组。参见[创建小组](./creating-groups.md)。需要 **Edit Groups** 权限。

:::info
列表只显示一般小组。服事团队与事工由[服事](../serving/index.md)板块管理；而[机密小组](./creating-groups.md#configuring-group-settings)对非成员隐藏，除非其拥有 **View Group Members**、**Edit Groups** 或 **View People**（查看人员）权限。
:::

## 你可以做什么 {#what-you-can-do}

在小组板块中，你可以完成以下操作：

1. **创建和组织小组**——在各个类别中添加新小组，以反映教会的组织结构。参见[创建小组](./creating-groups.md)。

2. **了解小组页面的各部分**——每个小组的页面会显示其详细信息与状态标记、可执行的操作，以及其成员、聚会、日历、表单、备注和健康状况的摘要。参见[小组页面](./group-page.md)。

3. **管理小组成员**——添加和移除成员、指定负责人，并与小组沟通。参见[小组成员](./group-members.md)。

4. **安排活动**——每个小组都可以拥有自己的日历，用于聚会、活动和定期事项。参见[小组日历](./group-calendar.md)。

5. **管理加入申请**——当小组采用 **Request**（申请）加入政策时，审阅并批准或拒绝想要加入的人员提交的入会申请。参见[小组加入申请](./group-join-requests.md)。

6. **记录出席**——设有出席追踪的小组，其聚会中可以标记谁已到场、打印点名表，并汇出结果。参见[记录出席](../attendance/recording-attendance.md)。

7. **导出小组数据**——将任何小组的成员名单下载为 CSV 文件，用于电子表格或邮寄。导出说明请参见[小组成员](./group-members.md#exporting-group-data)。

8. **查看小组健康状况**——在一张表格中查看每个小组的成员增长、流失和出席情况。参见[小组健康状况](./groups-health.md)。

## 谁可以做什么 {#who-can-do-what}

B1 Admin 只会向角色允许的人显示各个按钮。简而言之：**Edit Groups** 管理小组本身（添加、编辑、复制、封存、删除、导出）；**View Group Members** 与 **Edit Group Members** 涵盖查看和更改小组成员、批准加入申请，以及向成员发送电子邮件或通知；**Edit Attendance**（编辑出席）与 **View Attendance**（查看出席）涵盖聚会；小组负责人则可以为自己的小组使用负责人备注、关联表单以及打印名单。完整对照表请参见[小组页面](./group-page.md#who-can-do-what)。

## 入门 {#getting-started}

要访问小组，请打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（B1 Admin 左上角的搜索栏），展开 **People**，然后点击 **Groups**。你会看到所有现有小组，并可按类别进行筛选。

:::tip
如果你刚刚开始，请先创建几个与教会结构相符的类别（例如"事工""小组""委员会"），然后在每个类别中添加具体的小组。参见[创建小组](./creating-groups.md)，了解逐步操作指南。
:::

:::info
小组成员必须先存在于你的[人员](../people/adding-people.md)名录中，才能被添加到小组。如果你是首次设置 B1，请在创建小组之前[导入你的成员数据](../people/importing-data.md)。
:::
