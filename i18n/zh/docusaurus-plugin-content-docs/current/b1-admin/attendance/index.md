---
title: "考勤"
description: "在 B1 Admin 的考勤页面查看每周考勤、教室和访客情况，并设置堂区、聚会时间、人数统计和自助签到。"
---

# 考勤

<div class="article-intro">

B1 Admin 中的考勤板块让你全面掌握教会的到场情况，以及各小组随时间的增长状况。从配置堂区和聚会时间，到查看趋势和设置自助签到，你所需要的一切用于跟踪和了解考勤的功能都可以在此页面管理。

</div>

## 页面概览 {#page-overview}

要打开此页面，请打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **People**，然后点击 **Attendance**。页面默认显示**本周**（周日至周六）的摘要。

左侧栏显示本周的日期以及**在场**的总人数——如果本周登记过人数，则为人数登记的总计；否则为已签到的人数。总数下方会显示已签到、已计数的人数以及访客人数；如果有多个聚会，还会按聚会分列。如果本周尚无人签到，页面会说明这一情况，并显示最近一次记录考勤的日期（例如"上次记录：2026 年 1 月 25 日：10"）。

页面主区域显示以下内容：

- **Rooms**——本周有人签到的每个小组，以及签到人数（对于设有签到容量的小组，还会显示容量进度条）。点击某个小组即可打开，或点击其旁边的 **Today** 查看今天该房间内的人员。
- **Guests**——本周以访客身份签到的人员。点击姓名即可打开其记录。
- **Last 13 weeks**——每周签到次数的小型柱状图，以及其中有签到记录的周数。其 **All years** 链接可打开报表。
- **Headcounts this week**——为本周聚会登记的人数。

### 查看今日某房间内的人员 {#seeing-who-is-in-a-room-today}

点击 **Rooms** 列表中某个房间旁边的 **Today**，会打开一个以该房间命名的窗口（例如"Kids Room 1 today"）。窗口列出今天在该房间场次中签到的所有人员，按签到时间从早到晚排列，顶部显示摘要，例如"12 人已签到，3 人尚未被接走"。

每一行显示该人员的姓名以及[签到详情](recording-attendance.md#check-in-details)：**Checked In**，以及在有记录时显示的 **Checked In By**、**Checked Out** 和 **Picked Up By**。如果该房间今天有多个聚会时间，则会增加一列 **Service Time**。点击姓名即可打开该人员的记录（前提是你有查看人员的权限）。如果今天没有人在该房间签到，窗口会显示"今天没有人在此房间签到"。

:::tip
在聚会期间，可以用此功能一眼看出"托儿所里还有谁？"：凡是没有 **Checked Out** 时间的人，都尚未被接走。
:::

## 操作 {#actions}

左侧栏也包含本页面的各项操作。每项操作都会在主区域打开；点击 **Attendance** 返回链接即可回到每周摘要。

### 实时签到 {#live-check-in}

点击**实时签到**，即可在服务进行期间监督签到：实时查看房间人数、容量和志愿者配置（每 15 秒刷新一次），呼叫家长，将儿童转到其他房间，查看今日接送记录，打印可冻结的疏散名单，并发送紧急广播。拥有**编辑教会设置**权限的人员还会看到**Stations**标签页，用于管理已注册的签到平板电脑。请参阅[实时签到](live-check-in.md)。

### Setup {#setup}

点击 **Setup** 配置考勤跟踪的基本组成部分（仅对拥有 **Edit Services** 考勤权限的人员显示）。在这里，你可以定义堂区、为每个堂区添加聚会和聚会时间（可为每个聚会时间选择性地设置签到时间表），并查看哪些[小组](../groups/creating-groups.md)被分配到这些聚会时间。页面顶部会显示堂区、聚会时间、已排定和未排定的小组以及小组总数的统计。此设置通常只需完成一次，但当你的时间安排发生变化时，可随时更新。完整的操作说明请参阅[考勤设置](setup.md)。

### All years（报表） {#all-years-reports}

点击 **All years** 打开考勤报表。顶部的标签可在 **Attendance Trend**（教会整体随时间的趋势）、**Headcount Trend**（按周统计的人数总计）和 **Group Attendance**（按各个小组细分的考勤）之间切换。使用筛选器可按日期范围、堂区或聚会时间缩小结果范围。有关使用报表和筛选器的详细信息，请参阅[跟踪考勤](tracking-attendance.md)。

### Enter headcount {#enter-headcount}

点击 **Enter headcount**，为某场聚会、某个聚会时间或某个小组登记一个简单的总人数，而无需使用记名名单。详情请参阅[人数登记与趋势](headcount-entry.md)。

### Kiosk {#kiosk}

点击 **Kiosk** 打开 **Kiosk Theme** 设置，在此可设置签到亭的背景图片和待机屏幕。**Check-in kiosk, QR, and labels** 链接会带你进入完整的 [B1 CheckIn 设置](check-in.md)，其中还包括二维码访客登记以及[标签设计器](labels.md)。签到亭的颜色来自 **Mobile > App Theme**。

## 谁能看到什么 {#who-sees-what}

考勤页面仅向角色允许的人员显示各部分内容：

| 页面部分 | 所需权限 |
|------------------|-------------------|
| 本周总数、**Rooms**、**Guests**、**Headcounts this week** 以及 **Today** 房间列表 | **View Attendance** |
| **Last 13 weeks** 图表和 **All years** 报表 | 图表需要 **View Attendance Summary**；**All years** 需要 **View Attendance** |
| **实时签到** | **查看人员**，以及**查看考勤**或**编辑考勤**。呼叫家长、转移房间、更正类型和紧急广播需要**编辑考勤**权限；**Stations**标签页需要**编辑教会设置**权限 |
| **Enter headcount** | **Edit Attendance** |
| **Setup** | **Edit Services** |
| **Kiosk** | **Edit Attendance** 或 **Edit Church Settings** |

如果没有 **View Attendance**，页面只会显示标题以及你被允许使用的操作。记录谁出席需要在每个小组的页面上进行，并且需要 **Edit Attendance**——请参阅[记录考勤](recording-attendance.md)。权限名称与 **Edit Permissions** 面板中显示的一致；请参阅[配置权限](../settings/roles-permissions.md#configuring-permissions)。

## 后续步骤 {#next-steps}

- [考勤设置](setup.md)——配置堂区、聚会时间和小组
- [记录考勤](recording-attendance.md)——手动为小组聚会输入考勤并打印班级点名表
- [跟踪考勤](tracking-attendance.md)——查看趋势并筛选报表
- [人数登记与趋势](headcount-entry.md)——在没有记名名单的情况下记录并绘制总人数图表
- [签到](check-in.md)——为聚会设置自助签到
- [实时签到](live-check-in.md) -- 在服务期间监督房间、接送和站点
- [签到安全](checkin-safety.md)——教室容量、志愿者比例、接送人员和呼叫
- [签到标签设计器](labels.md)——设计签到时打印的姓名牌和接送单

:::tip
如果你是首次设置考勤，请先从[考勤设置](setup.md)指南开始，定义你的堂区和聚会时间。完成后，即可开始手动[记录考勤](recording-attendance.md)，或设置[自助签到](check-in.md)。
:::
