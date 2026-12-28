---
title: "事工、团队与计划类型"
description: "在 B1 Admin 中设置服事区域：创建事工，添加服事团队和负责人，创建和编辑计划类型，并在创建第一个计划之前关联内容提供方。"
---

# 事工、团队与计划类型

<div class="article-intro">

服事区域中的所有内容都建立在三个基本要素之上。**事工**（**ministry**）是一个部门，例如敬拜或儿童事工；它拥有自己的计划类型、团队和内容提供方。**服事团队**（**serving team**）是事工内的一组志愿者，职位可以从中选人填补。**计划类型**（**plan type**）是事工内一种定期举行的礼拜形式，例如"周日上午 9 点"或"小学部"，并包含具体的计划。这些设置只需完成一次，之后每周的计划都以此为基础。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 将您的志愿者添加到[人员名录](../people/adding-people.md)中
- 若要创建事工和团队，您需要 **Edit Groups**（编辑小组）权限（参见[角色与权限](../settings/roles-permissions.md)）；在幕后，事工和团队都是小组
- 若要创建计划类型，您需要 **Plans Edit**（编辑计划）权限，或成为该事工的负责人

</div>

## 服事页面 {#the-serving-page}

打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（B1 Admin 左上角的搜索栏），展开 **Serving**（服事），然后点击 **Plans**（计划）。页面按事工组织：

- 您的事工以标签页的形式显示在顶部。点击某个标签页即可在该事工中工作；其名称会成为页面标题。
- 如果您是管理员，**Mine**（我的）／**All**（全部）切换开关决定您能看到哪些标签页。**Mine** 显示您所属的事工，以及尚无成员的任何事工；**All** 则显示所有事工。如果您选择了一个您不属于的事工，然后切换回 **Mine**，页面会提示您："Your ministries are hidden because you're not a member. Choose "All" above to see them."（您的事工已隐藏，因为您不是其成员。请在上方选择"All"以查看。）
- 当您的教会有六个以上的事工时，会出现 **Find a ministry**（查找事工）输入框，方便您按名称筛选标签页。
- 选中的事工会显示三张卡片：并排的 **Plan Types**（计划类型）和 **Serving Teams**（服事团队），以及下方的 **Content Providers**（内容提供方）。**Content Providers** 卡片仅对拥有 **Plans Edit** 权限的人员显示。

不是管理员的工作人员只能看到他们所属的事工。事工负责人即使没有 Plans Edit 权限，也可以为该事工创建计划类型和计划，并管理其服事团队。该事工的其他成员可以查看计划，但不能更改。

## 创建事工 {#creating-a-ministry}

1. 在服事页面右上角点击 **Add Ministry**（添加事工）。**New Ministry**（新建事工）表单会在标签页下方打开。
2. 输入 **Name**（名称）（例如"Worship"（敬拜）或"Children's Ministry"（儿童事工））。
3. 点击 **Add**（添加）。

您会自动被添加为新事工的成员，因此它会立即出现在 **Mine** 下。只有拥有 **Edit Groups** 权限的人员才能看到 **Add Ministry** 按钮。

### 编辑事工及其负责人 {#editing-a-ministry-and-its-leaders}

点击服事页面顶部的 **Edit Ministry**（编辑事工），即可打开该事工的小组页面。事工是带有 *ministry* 标签的小组，因此您可以像管理其他小组一样管理它：

- 在 **Members**（成员）下添加或移除属于该事工的工作人员和志愿者（参见[小组成员](../groups/group-members.md)）。事工的成员可以在 B1 Admin 中查看其计划，负责人可以编辑。无论 **Enrollment** 设置为何，人员都无法在 B1.church 上自行加入事工。
- 点击某位成员旁边的星标（**Make Leader**，设为负责人），将其标记为负责人。当志愿者接受或拒绝某项安排、当某个已排定的课程无法按预期精简，以及当[负责人空缺提醒](./plans.md#leader-gap-alerts)发出时，B1 都会通知事工负责人。没有默认负责人的[服事安排确认](./workflows.md#serving-assignment-confirmations)调用步骤，也会回退至事工负责人。
- 使用小组的 **Edit** 按钮可以重命名或删除该事工。

## 创建服事团队 {#creating-serving-teams}

服事团队是职位从中选人的志愿者池。每个团队只属于一个事工。

1. 在服事页面上选择该事工的标签页。
2. 在 **Serving Teams**（服事团队）卡片中，点击 **Create Serving Team**（创建服事团队）（事工至少有一个团队后，按钮会变为 **New Serving Team**（新建服事团队））。随即打开 **New Team**（新建团队）表单。
3. 输入 **Name**（名称）（例如"Vocals"（人声）、"Sound & Media"（音响与媒体）或"Greeters"（迎宾）），然后点击 **Add**（添加）。

卡片会列出每个团队及其 **Members**（成员）数量。点击团队名称即可打开该团队。团队页面包含两部分内容：

- **Members**（成员）——搜索人员并添加、移除，或用星标（**Make Leader**）将其标记为负责人。参见[小组成员](../groups/group-members.md)。
- **Block-out dates**（不可服事日期）——成员表示无法服事的日期，工作人员可点击 **Add block-out**（添加不可服事日期）代志愿者记录某个日期。参见[不可服事日期](./plans.md#block-out-dates)。

当您为计划添加职位时，需要选择其中一个团队作为其 **Volunteer Group**（志愿者小组）。只有该团队的成员会出现在 **Assign Position**（分派职位）对话框中，并被 **Auto Assign**（自动分派）使用，因此请保持团队规模较小且目标明确（例如，一个团队负责独唱者，一个负责音响，等等），而不是只设一个庞大的"Worship"团队。

:::tip
某个团队可供其事工中任何计划类型的职位使用，因此即使您同时运行周日上午 9 点和 11 点的计划类型，也只需要一个"Sound & Media"团队。
:::

## 创建计划类型 {#creating-a-plan-type}

计划类型用于归类某一定期礼拜的计划。提醒、负责人警报、模板、关联小组、数字标牌订阅源以及课程精简，都是按计划类型设置的。

1. 在服事页面上选择该事工的标签页。
2. 在 **Plan Types**（计划类型）卡片中，点击 **Create Plan Type**（创建计划类型）（已存在计划类型后，按钮会变为 **Add Plan Type**（添加计划类型））。随即打开 **Add Plan Type**（添加计划类型）对话框。
3. 输入 **Plan Type Name**（计划类型名称）——即礼拜的名称，例如"Sunday Morning"（周日早晨）、"Wednesday Youth"（周三青年）或"Elementary"（小学部）。
4. 点击 **Save**（保存）。

计划类型随即出现在卡片中，并附有两个链接：**Overview**（概览）会打开该计划类型的[计划概览](./plans-overview.md)网格，**Edit**（编辑）则会重新打开对话框。点击计划类型名称即可打开其页面。

### 计划类型页面 {#the-plan-type-page}

计划类型页面列出其计划，大多数每周的工作都从这里开始。页面顶部包括：

- **Plans**（计划）——返回服事页面。
- **Overview**（概览）——打开该计划类型的[计划概览](./plans-overview.md)。
- **Associated Groups**（关联小组）——跳转至选择哪些小组可在会员应用中看到这些计划的部分（参见[将小组与计划类型关联](./plans.md#associating-groups-with-a-plan-type)）。
- **Digital Signage**（数字标牌）——为大厅电视打开订阅源对话框（参见[数字标牌](./digital-signage.md)）。
- **New Plan**（新建计划）——创建一个计划（参见[创建计划](./plans.md#creating-a-plan)）。

在计划列表上方，**Schedule Lesson**（排定课程）会打开课程菜单（**Schedule Lesson**、**Bulk Schedule**（批量排定）、**Apply Year Plan**（应用年度计划）；参见[排定课程](./scheduling-lessons.md)），**Templates**（模板）会打开该事工的[计划模板](./plan-templates.md)。使用表格上方的标签按钮可在 **Upcoming**（即将举行）和 **Past**（过去）计划之间切换。每一行显示计划的 **Name**（名称）、**Service date**（礼拜日期），以及是否具有 **Service Order**（礼拜程序），并附有 **Edit**（编辑）链接，用于打开该计划的设置。

### 编辑或删除计划类型 {#editing-or-deleting-a-plan-type}

1. 在 **Plan Types** 卡片中，点击计划类型旁边的 **Edit**（编辑）。随即打开 **Edit Plan Type**（编辑计划类型）对话框。
2. 如有需要，更改 **Plan Type Name**（计划类型名称）。
3. 如果已为此计划类型保存了[课程精简](./scheduling-lessons.md#keeping-only-part-of-every-lesson)，则名称下方会显示类似这样的一行："Lesson trim: 4 parts kept, saved from Oct 5 (Oct 1, 2026)"（课程精简：保留 4 个部分，保存于 Oct 5（2026 年 10 月 1 日）），并附有 **Clear**（清除）链接，可将其移除。
4. 展开 **Reminders**（提醒），为此类型的计划设置[志愿者提醒](./plans.md#volunteer-reminders)和[负责人空缺警报](./plans.md#leader-gap-alerts)，然后在该版块中点击 **Save Reminders**（保存提醒）。
5. 点击 **Save**（保存）以保留更改，或在确认后点击 **Delete**（删除）以移除该计划类型。

:::warning
删除计划类型不会逐个删除其计划，但这些计划将不再显示在服事区域的任何位置；任何指向该计划类型的数字标牌订阅源或 FreePlay 排期，都将找不到当前计划。请先移动或删除您仍需要的计划。
:::

## 关联内容提供方 {#linking-content-providers}

事工服事页面底部的 **Content Providers**（内容提供方）卡片可连接课程和文件来源——Lessons.church、GO! Curriculum、SignPresenter、The Bible Project、Jesus Film Project、Dropbox、Google Drive 和 OneDrive——使课程和文件能够排定到该事工的计划中。点击 **Link New Provider**（关联新提供方）即可连接一个来源。关联是按事工进行的，因此青年事工和儿童事工各自关联自己的账户。有关分步说明，以及 **Refresh**（刷新）和 **Unlink**（取消关联）按钮的作用，请参见[排定课程](./scheduling-lessons.md#link-your-lessonschurch-account)。

## 谁可以做什么 {#who-can-do-what}

| 任务 | 所需权限 |
|---|---|
| 添加事工、添加团队、重命名或删除两者，更改成员和负责人 | **Edit Groups** 权限 |
| 添加、编辑或删除计划类型；创建和编辑计划、职位、分派、时间以及礼拜程序顺序 | **Plans Edit** 权限，或成为该计划所属事工的负责人 |
| 在团队页面为志愿者记录不可服事日期 | **Plans Edit** 权限 |
| 使用计划概览的编辑工具（从网格中分派、自动排程、发送电子邮件或短信给志愿者） | **Plans Edit** 权限（事工负责人及没有该权限的成员只能以只读方式查看网格） |
| 关联或取消关联内容提供方 | **Plans Edit** 权限 |

## 相关文章 {#related-articles}

- [服事计划](./plans.md)——创建计划，并将您的团队分配到职位
- [计划概览](./plans-overview.md)——在多个周次中查看计划类型的人员配置
- [排定课程](./scheduling-lessons.md)——关联提供方，并将课程排定到计划类型中
- [小组成员](../groups/group-members.md)——将人员添加到事工和团队
- [角色与权限](../settings/roles-permissions.md)——授予 Edit Groups 和 Plans Edit 权限
