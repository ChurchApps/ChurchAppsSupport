---
title: "角色与权限"
description: "在 B1 Admin 中设置角色，以控制员工和志愿者可以查看和更改的内容，包括奉献、考勤、人员和小组等。"
---

# 角色与权限

<div class="article-intro">

角色让你可以控制不同用户在 ChurchApps 账户中可以访问的内容。你可以为员工、志愿者和其他团队成员创建自定义角色，每个角色拥有各自的访问级别，从而保障数据安全。

</div>

## 培训视频

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>开始之前</h4>

- 你需要拥有 Domain Admin 权限，或拥有管理角色权限的角色
- 准备好团队成员名单，以及他们需要访问的领域
- 请先查看下方可用的权限类别，以便规划你的角色

</div>

## 访问角色

1. 在 B1 Admin 中，打开[快速菜单](../introduction.md#getting-around-with-the-jump-menu)（位于左上角的搜索栏），并展开 **Settings**。
2. 点击 **Roles**。
3. 角色页面会显示你教会当前定义的所有角色。**Members** 列显示每个角色中的用户数量，**(Everyone)** 行则显示 **All users**。

角色页面需要 **People and Groups** 部分中的 **View Roles and Users** 权限；进行任何更改则需要 **Edit Roles and Users**。如果某人拥有 **View Roles and Users** 但没有 **Edit Church Settings**，他在快速菜单中仍会看到 **Settings**，但它会直接打开此角色页面。只有能够编辑角色的人才会看到 **Add role** 按钮和 **(Everyone)** 行；角色行上的 **Edit** 链接还需要查看人员的权限。

## 创建角色

在角色页面顶部点击 **Add role**。菜单中提供以下选项：

- **Add Custom Role**——在列表上方打开 **Edit Role** 表单。输入 **Role Name** 并点击 **Save**。新角色默认没有任何权限。
- **Add "Accounting" Role**、**Add "Church Staff" Role**、**Add "Content Admin" Role** 和 **Add "Lessons Admin" Role**——预设好合理权限组合的现成角色。B1 会要求你确认，然后创建该角色。之后你可以像修改其他角色一样更改其权限。

## 重命名或删除角色

将鼠标悬停在角色行上，然后点击 **Edit**。在 **Edit Role** 表单中，更改 **Role Name** 并点击 **Save**；或者点击 **Delete** 并确认以删除该角色。**Domain Admins** 角色无法被删除。

## 了解角色页面

点击角色名称即可打开其页面。页面包含两个面板：

- **Members**（左侧）——角色中的人员，显示其姓名和电子邮件。
- **Edit Permissions**（右侧）——可授予该角色的权限。

**(Everyone)** 行会打开一个页面，用于设置适用于你教会所有用户的权限；该页面没有成员列表。

## 将用户添加到角色 {#adding-users-to-a-role}

1. 打开某个角色，然后在 **Members** 面板中点击 **Add**。随即会打开该角色的 **Add To** 表单。
2. 在搜索框中输入姓名或电子邮件，然后点击搜索按钮。
3. 点击该人员旁边的添加按钮。该人员会立即被加入角色，B1 会提议向其发送邀请邮件，以便其登录。
4. 如果该人员尚未加入你的教会，请点击搜索结果下方的 **Create New User**，输入其 **First Name**、**Last Name** 和 **Email**，然后点击 **Save**。

若要更改成员的姓名或电子邮件，请点击其所在行上的编辑图标。

## 将用户从角色中移除

1. 打开包含该用户的角色。
2. 在 **Members** 列表中找到该人员。
3. 点击其所在行上的删除图标并确认。

你的教会必须始终至少有一位 Domain Admin，因此 **Domain Admins** 中的最后一位成员无法被移除。B1 会显示“At least one Domain Admin is required. Add another Domain Admin before removing this one.”。唯一的 Domain Admin 也无法离开教会或删除自己的账户，直到有其他人被添加到 **Domain Admins** 中。

## 配置权限 {#configuring-permissions}

每个角色都可以被授予访问 B1 Admin 特定领域的权限。在 **Edit Permissions** 面板中，权限按部分分组，你可以展开查看，例如 **Attendance**、**Content**、**Donations**、**Forms and Plans**、**Lessons**、**Messaging**、**People and Groups** 和 **Tasks**。在 **Filter permissions** 框中输入文字，即可只显示匹配的权限。

勾选或取消勾选某项权限，即可为该角色授予或移除该权限。每次更改都会立即保存，没有 Save 按钮。请注意，**Edit Church Settings** 用于打开 Settings 页面，它位于 **Content** 部分中。每个部分的标题都会显示该角色拥有其中多少项权限，例如 **2 of 5**，并会随着你勾选或取消勾选复选框而更新。

### 奉献权限

**Donations** 部分包含以下权限：

- **View Donation Summaries**——查看奉献部分，包括 Summary、Batches、Funds、Campaigns 和 Giving Statements 页面。
- **View Donations**——查看单笔奉献，例如批次中的奉献，以及 [Failed Gifts](../donations/failed-gifts.md) 页面。
- **Edit Donations**——完全控制：添加、编辑和删除奉献及批次，[关闭和重新打开批次](../donations/batches.md#closing-and-reopening-a-batch)，重试失败的奉献，并运行 [Import Missing Gifts](../donations/stripe-import.md)。
- **Enter Donations**——添加批次、打开批次，以及录入、编辑或删除奉献，但仅限于仍处于开放状态的批次。只拥有此权限的人看不到已关闭的批次，不能删除批次，不能关闭或重新打开批次，不能打印或导出批次列表，也不能更改通过在线奉献收到的奉献。
- **Edit Settings**——管理奉献设置。

拥有 **Enter Donations** 但没有 **View Donation Summaries** 的人，在 **Donations** 下只能看到 **Batches** 页面，并且只能看到开放中的批次。仅凭 **Enter Donations** 即可让点算团队打开批次，并查看他们录入的奉献；请不要开启 **View Donations**，以免他们看到已关闭的批次或任何人的奉献历史。有关详情请参阅[谁可以更改批次](../donations/batches.md#who-can-change-a-batch)，有关奉献部分每个页面的权限说明请参阅[谁可以查看什么](../donations/index.md#who-can-see-what)。

### 内容权限

**Content** 部分涵盖网站、讲道、日历和报名：

- **Edit Content**——编辑网站页面、区块和外观、日历和活动、成员门户导航以及推送通知。大多数日历和网站页面都需要此权限。
- **Edit Services**——在 Sermons 下管理直播时间和直播设置。这与 **Attendance** 部分中的 **Edit Services** 是不同的权限，后者用于控制考勤设置（校区、礼拜和礼拜时间）；授予权限时请注意查看部分标题。
- **View Registrations** 和 **Edit Registrations**——查看活动报名名单，或进一步记录付款、退款和取消。参见[管理报名](../calendars/managing-registrations.md)。
- **Resolve Calendar Conflicts & Approvals**——在[审批](../calendars/approvals.md)页面批准或拒绝房间、资源和活动申请。
- **Edit Church Settings**——打开 Settings 页面，包括校区、[自定义包](./customizations.md)（自定义字段）以及[批次](./batches.md)。

### 各领域权限的说明位置

本站的多个部分列出了每项权限可解锁哪些按钮：

- [小组页面——谁可以做什么](../groups/group-page.md#who-can-do-what)
- [表单访问与权限](../forms/form-access.md)
- [考勤——谁可以看到什么](../attendance/index.md#who-sees-what)
- [奉献——谁可以看到什么](../donations/index.md#who-can-see-what)
- [事工、团队和服务类型](../serving/ministries-and-teams.md)（用于 Serving），以及 [工作流](../serving/workflows.md)上的查看/编辑/管理级别

### 仅限人员姓名 {#people-names-only}

**People and Groups** 部分包含 **View People Names Only**。它适用于需要按姓名查找人员的志愿者，例如在搜索框中选择某人，而无需访问完整通讯录。只拥有此权限时，该人员：

- 可以按姓名搜索人员，并查看最近添加的人员列表，但只能看到每个人的姓名、照片和会籍状态
- 无法按电子邮件搜索，无法查看联系方式，也无法打开 **People** 通讯录

将 **View People Names Only** 与 **View Attendance** 或 **Edit Attendance** 搭配，适用于负责课堂考勤的志愿者。他们菜单中的 **People** 会打开 **Groups**，在那里他们可以打开 **All groups** 列表，查看每个班级的成员姓名和聚会记录。拥有 **Edit Attendance** 的人还可以[记录考勤](../attendance/recording-attendance.md)，并通过搜索姓名添加访客。姓名不会链接到人员记录，机密小组对志愿者保持隐藏，除非其本人是该小组成员。

B1 Admin 会隐藏角色没有相应权限时无法使用的链接和按钮。例如，**All groups** 列表只对有编辑小组、查看小组成员或查看人员权限的人可用，或者对同时拥有 **View People Names Only** 与 **View Attendance** 或 **Edit Attendance** 的人可用（其他人会被送回仪表板）；考勤设置只在拥有 **Edit Services** 时才会出现；小组的 **Email** 按钮只对拥有 **Edit Group Members**（发送小组邮件所需的权限）的人显示；打印小组名单需要 **View Group Members** 或是该小组的负责人；删除日历活动需要 **Edit Content**（或撤回你自己待审批的申请）。

### 签到亭账户 {#check-in-kiosk-accounts}

用于登录 [B1 Checkin](../../b1-checkin/getting-started/logging-in.md) 签到亭的账户需要 **Attendance** 部分中的 **Checkin** 权限（或 **Edit Attendance**）。仅拥有 **Checkin** 时，签到亭可以按姓名或电话查找家庭、为其办理签到和签出，并显示谁可以接走儿童，而无需访问人员通讯录。

**Checkin** 不再通过 **(Everyone)** 行授予。仅因为属于拥有其他权限的角色，并不能让某人运行签到亭；请将 **Checkin** 添加到诸如 "Check-In Volunteers" 之类的角色中，并将签到亭账户加入该角色。

从[实时签到](../attendance/live-check-in.md)监督签到的工作人员需要**查看人员**，以及**查看考勤**或**编辑考勤**权限；呼叫家长、转移房间、更正签到类型和紧急广播需要**编辑考勤**权限。在 **Stations** 标签页中注册和管理签到站点需要**编辑教会设置**权限。

:::warning
**Domain Admins** 拥有你 ChurchApps 账户中所有领域的完全访问权限。其权限无法被修改或限制。请仅将此角色分配给你最信任的管理员。
:::

:::tip
建议创建特定的角色，例如仅拥有 **Donations** 访问权限的 "Treasurer"（财务）、仅拥有 **Enter Donations** 权限的 "Counting Team"（点算团队），或仅拥有 **Attendance** 访问权限的 "Check-In Volunteer"（签到志愿者）。这遵循最小权限原则，有助于保障你的数据安全。有关 ChurchApps 如何保护你的信息，请参阅[数据安全](./data-security.md)。
:::
