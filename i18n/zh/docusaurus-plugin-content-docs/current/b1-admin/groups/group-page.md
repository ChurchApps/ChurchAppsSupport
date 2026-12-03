---
title: "小组页面"
description: "在 B1 Admin 中熟悉小组页面的各部分：详细信息与状态标记、编辑、电子邮件、短信、通知、分享与复制操作，以及成员、聚会、日历、关联表单、负责人备注与健康状况版块。"
---

# 小组页面

<div class="article-intro">

B1 Admin 中的每个小组都有自己的页面。左侧显示小组的身份与已开启的功能；右侧则汇总其成员、出席聚会、日历、关联表单、负责人备注与健康状况，每个版块都附有通往完整检视页面的链接。本页说明各项内容的位置、哪些权限会显示哪些按钮，以及服事团队与机密小组有何不同。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 您至少需要一个小组。请参阅[创建小组](./creating-groups.md)。
- 若要打开完整的小组列表，您需要 **Edit Groups**（编辑小组）、**View Group Members**（查看小组成员）或 **View People**（查看人员）权限（或 **View People Names Only**（仅查看人员姓名）搭配 **View Attendance**（查看出勤）或 **Edit Attendance**（编辑出勤））。没有这些权限的小组负责人，可从[仪表板](../dashboard.md#my-tasks-and-my-groups)中的**我的小组**打开其小组。请参阅[角色与权限](../people/roles-permissions.md)。

</div>

## 打开小组

打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（B1 Admin 左上角的搜索栏），展开 **People**（人员），点击 **Groups**（小组），然后点击小组名称。小组也可以从仪表板的**我的小组**、人员个人资料的**小组**版块、[出勤](../attendance/index.md)页面的**房间**列表，以及[小组健康状况](./groups-health.md)表格打开。每个小组都有一个网址，格式为 **/groups/** 加上其 ID，因此您可以将小组加入书签。

## 小组的详细信息

左侧栏是小组的身份资料：

- 小组**照片**（若未设置则显示通用的小组图标）、小组**名称**，以及其**类别**。服事团队在此处会显示 **Team**（团队），而非类别。
- 填写后，会以大字显示**聚会时间**，其下方为**聚会地点**。
- 小组的**说明**，以纯文字显示。
- 一排状态标记，设置开启时显示绿色勾号，关闭时显示灰色叉号：**Track Attendance**（追踪出勤）、**Print Nametag**（打印名牌）、**Parent Pickup**（家长接送）、**Discussions**（讨论）与 **Announcements**（公告）。关闭的状态同样会显示，以便您一眼看出聊天或报到选项已被关闭。
- 小组的**标签**，之后是其所指派的**礼拜时段**。

以上内容都来自小组的设置。各项的含义与更改方式，请参阅[设置小组](./creating-groups.md#configuring-group-settings)。

## 操作

详细信息下方是小组的操作按钮。B1 Admin 只会显示您的权限所允许的操作：

| 操作 | 功能 | 谁能看到 |
|--------|--------------|-------------|
| **Edit**（编辑） | 打开**小组详细信息**表单，您也可以在其中**封存**或**删除**小组。请参阅[设置小组](./creating-groups.md#configuring-group-settings)。 | **Edit Groups** |
| **Email**（电子邮件） | 向每位有电子邮件地址的成员发送邮件。请参阅[发送电子邮件给小组成员](./group-members.md#emailing-group-members)。 | **Edit Group Members** |
| **Text**（短信） | 向每位有手机号码且未退出短信的成员发送短信。请参阅[向小组成员发送短信](./group-members.md#texting-group-members)。 | **Send Text Messages**（发送短信），且仅在已连接[短信服务商](../settings/church-settings.md#texting)后 |
| **Notify**（通知） | 向使用 B1.church 应用程序的成员发送推送通知。请参阅[向小组成员发送推送通知](./group-members.md#sending-push-notifications-to-group-members)。 | **Edit Group Members** |
| **Share**（分享） | 显示您 B1.church 网站上该小组页面的链接与二维码。请参阅[分享小组链接](./creating-groups.md#sharing-a-group-link)。 | 所有人，适用于非机密且未封存的一般小组 |
| **Duplicate**（复制） | 将小组的设置复制到新小组。请参阅[复制小组](./creating-groups.md#duplicating-a-group)。 | **Edit Groups** |

在您编辑小组期间，操作按钮会被隐藏，直到您储存或取消为止。

## 版块

页面右侧为每个区域提供一段简短的摘要。每段摘要都以一个链接结尾，例如 **All members**（所有成员），点击即可在同一位置打开完整的检视页面；点击页面顶端显示小组名称的 **Back to** 链接，即可返回摘要。（您在各检视页面之间移动时，地址栏会随之变化，因此您可以将小组的成员名单或出勤页面直接加入书签或分享。）

### 成员

最多以标签形式显示六位成员的姓名，每位负责人的姓名之后会附上 **Leader**（负责人），接着是成员与负责人的人数；若有人正在等待加入，还会显示待处理的申请数量（例如"2 pending"）。若您有权查看人员，姓名会连结到人员记录。点击 **All members** 即可打开成员列表，您可以在其中新增与移除成员、指定负责人、批准加入申请、向成员发送讯息、打印与汇出。请参阅[小组成员](./group-members.md)与[小组加入申请](./group-join-requests.md)。

要看到姓名，您需要 **View Group Members**、**View Attendance** 或 **Edit Attendance** 权限；否则只会出现 **All members** 链接。

### 聚会 {#sessions}

对于追踪出勤的小组，此版块会显示最近一次聚会的日期（"Latest Mar 3, 2026"），以及小组共有多少次聚会。点击 **All sessions**（所有聚会）即可打开聚会列表并记录出勤。请参阅[记录出勤](../attendance/recording-attendance.md)。

若 **Track Attendance** 已关闭，此版块会显示"开启出勤追踪，以便为此小组记录聚会与报到。"有 **Edit Groups** 权限的人可以直接点击 **Enable Attendance**（启用出勤），即可在不打开小组设置的情况下将其开启。请参阅[从小组页面开启出勤追踪](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page)。

### 日历

显示小组下一场活动（标示为 **Next**）的标题与日期；若尚未排定任何活动，则显示最近一场（标示为 **Last**）。点击 **All events**（所有活动）即可查看小组的活动，并一次新增整个季节的聚会。请参阅[小组日历](./group-calendar.md)。

### 关联表单 {#linked-forms}

只有在至少有一个独立表单[关联到小组](../forms/creating-forms.md#linking-a-form-to-a-group)时才会出现，且仅对小组负责人以及拥有 **Form Admin**（表单管理员）权限的人显示。每个表单会显示 **Open**（开放）或 **Closed**（关闭）。表单管理员可以点击某个表单将其打开，或点击 **All forms**（所有表单）前往表单页面。请参阅[关联表单](./group-members.md#linked-forms)。

### 负责人备注

只有当您是此小组的负责人时才会出现。显示最新的一则备注及备注总数；点击 **All notes**（所有备注）即可阅读与撰写备注，这些备注只有小组负责人才能看到。请参阅[负责人备注](./group-members.md#leader-notes)。

### 健康状况 {#health}

显示"12 members · 3 joined · 1 left in 90 days"（12 位成员 · 90 天内 3 人加入 · 1 人离开）。点击 **See health**（查看健康状况）即可查看小组的成员、出勤、年龄与性别图表。请参阅[单一小组的健康状况](./groups-health.md#one-groups-health)。此版块需要 **View Group Members** 权限。

## 服事团队与事工

[服事](../serving/index.md)区域中的服事团队与事工同样以小组的形式储存，并在同一页面上打开，但会略过摘要：

- **团队**会直接打开其成员列表，之后是一张**封锁日期**卡片，拥有 **Edit Plans**（编辑计划）权限的工作人员可在其中记录志愿者无法服事的日期。请参阅[封锁日期](../serving/plans.md#block-out-dates)。身份栏会显示 **Team**（团队）而非类别，且只显示**聚会地点**（没有聚会时间、说明或状态标记）。编辑团队时，只提供**小组名称**与**聚会地点**。
- **事工**会直接打开其成员列表。

团队与事工没有聚会、日历或健康状况版块，也不会列在小组总页面上；请从**服事**管理它们。

## 机密小组

被标记为**机密小组**的小组会从小组列表中隐去。对于非成员的人，其页面会重定向到仪表板，除非他们拥有 **View Group Members**、**Edit Groups** 或 **View People** 权限。小组成员则随时都能打开。请参阅[设置小组](./creating-groups.md#configuring-group-settings)。

## 谁可以做什么 {#who-can-do-what}

| 要做的事 | 您需要 |
|------------|----------|
| 打开小组列表与小组页面 | **Edit Groups**、**View Group Members** 或 **View People**；或 **View People Names Only** 搭配 **View Attendance** 或 **Edit Attendance**；或为（您自己小组的）成员 |
| 新增、编辑、复制、封存、恢复或删除小组，显示已封存的小组，汇出小组列表，开启 **Enable Attendance** | **Edit Groups** |
| 查看成员姓名、小组健康状况、小组上的待处理申请数量，以及打印名单 | **View Group Members**（能记录出勤的人也能看到成员姓名；负责人可以打印自己小组的名单） |
| 新增与移除成员、设置或移除负责人、批准或拒绝加入申请、向小组发送电子邮件或通知、向成员发送应用内讯息，以及在小组列表上看到 **pending requests** 按钮 | **Edit Group Members** |
| 向小组发送短信 | **Send Text Messages**，并连接短信服务商 |
| 从小组打开成员的个人资料 | **View People** |
| 新增聚会并储存出勤 | **Edit Attendance** |
| 查看每次聚会的出席者与出勤人数 | **View Attendance**，或担任该小组的负责人 |
| 在 B1 Admin 中为小组新增活动 | **Edit Content**，或担任该小组的负责人 |
| 在 B1 Admin 中删除小组活动 | **Edit Content** |
| 阅读与撰写负责人备注，查看关联表单 | 担任该小组的负责人（关联表单也会向 **Form Admin** 显示） |

权限名称与**编辑权限**面板中所示相同。请参阅[设置权限](../settings/roles-permissions.md#configuring-permissions)。

## 相关文章

- [创建小组](./creating-groups.md)——设置小组及其设置
- [小组成员](./group-members.md)——新增成员、负责人，并与小组沟通
- [小组日历](./group-calendar.md)——安排小组的聚会
- [记录出勤](../attendance/recording-attendance.md)——从小组页面进行聚会与出勤
- [小组健康状况](./groups-health.md)——成员与出勤趋势
