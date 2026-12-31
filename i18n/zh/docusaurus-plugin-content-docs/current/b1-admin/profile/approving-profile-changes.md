---
title: "审批个人资料变更"
description: "在 B1 Admin 中审查并批准会员的个人资料变更请求，并设置负责接收这些请求的通讯录审批小组。"
---

# 审批个人资料变更

<div class="article-intro">

当你的教会要求个人资料更新须经管理员批准时，会员会通过 B1 应用程序提交变更，而这些请求会以任务的形式出现在 B1 Admin 中。本指南说明如何审查并批准这些请求。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你必须是在 **Mobile &rarr; Member portal** 中被指定为**通讯录审批小组**的小组成员
- 如果尚未设置审批小组，个人资料变更将会立即套用，而无需审查，并且家长无法通过应用为其子女提交变更

</div>

## 在哪里找到待处理的请求 {#where-to-find-pending-requests}

当会员提交个人资料变更时，它会以任务的形式分派给你的审批小组。你可以在两个地方找到它：

**从仪表板（你的首页）**：
1. 登录 B1 Admin——仪表板会自动载入。
2. 在 **My tasks** 区块中，点击 **All tasks**。（My tasks 只列出分派给你个人的未完成任务。）
3. 点击 **Assigned to My Groups** 标签。所有待处理的个人资料变更请求都会列在该处。

**从 Serving &rarr; My Work**：
1. 打开[快速菜单](../introduction.md#getting-around-with-the-jump-menu)（B1 Admin 左上角的搜索栏），并展开 **Serving**。
2. 点击 **My Work**。
3. 在 Tasks 下点击 **Assigned to My Groups** 标签。

## 请求到达时的通知 {#request-notification}

当成员发送个人资料变更时，除发送者本人外，目录审批小组的每位成员都会立即收到一条 B1 通知和一封电子邮件，除非其[通知偏好设置](../../b1-church/getting-started/notification-preferences.md)关闭了该电子邮件。两者均显示“个人资料变更请求正在等待您的审核。”，电子邮件中的 **View Details** 链接会在 B1 Admin 中打开该任务。

每次成员保存时，审核人员都会收到一条通知，即使该次保存包含多项更改。如果该成员已有一条关于其本人、正在等待审核的未结个人资料变更请求，则不会再发出新通知；新请求仍会出现在任务列表中。

## 审查并批准请求 {#reviewing-and-approving-a-request}

1. 点击个人资料变更任务将其打开。任务标题为 *Profile changes for* 加上该人员的姓名。
2. 在 **Requested Changes** 下，你会看到会员想要更新的每个栏位，以及他们提交的新值。如果提交请求的人不是被变更的本人，列表上方会显示一行 **Submitted by** *requester* **for** *person*（例如 "Submitted by Jane Smith for Emma Smith"）。
3. 检查这些变更。
4. 点击 **Apply**，批准并将变更储存到其个人资料中。

新增家庭成员的请求，会在一行中显示该新人员的称谓、姓名、住户角色与手机号码（例如 *Mr John Smith · Child · 555-0100*），若会员提供了电子邮件地址和照片，也会一并显示。套用后，系统会在该会员的住户中，以这些资料（包括电子邮件和照片）建立该人员。

请求可包含该人员的姓名、照片、出生日期、结婚纪念日、电子邮件、地址，以及住宅、手机或工作电话。部分变更在列表中的显示方式有所不同：

- **New photo** 显示上传的图片。套用后，该人员的照片会被替换。
- **Remove photo** 在会员于应用中点击 **Remove photo** 时出现。套用后，其照片会被移除，记录中将显示默认图片。
- **Anniversary** 显示新的纪念日期。套用后，该日期会保存到该人员的记录中。
- **贵教会的自定义字段**在教会[允许会员更改](../settings/custom-fields.md#showing-a-field-to-members)时，会以其各自的名称显示。选项列表以逗号分隔，是/否字段显示为 *Yes* 或 *No*。要应用这些更改，你需要有编辑人员的权限。如果某个自定义字段无法保存，会显示一条消息说明原因，请求中的任何内容都不会被应用，任务也会保持未完成状态。

变更套用后，任务会自动关闭。

## 家长为子女提交的请求 {#requests-for-a-child}

家长可以在 B1 应用中为其子女的个人资料提出变更请求（参见[编辑子女的个人资料](../../b1-church/getting-started/editing-your-profile.md#editing-a-childs-profile)）。这些请求始终会提交给你的通讯录审批小组审查，绝不会直接保存。任务标题为 *Profile changes for* 加上子女的姓名 *(submitted by* 家长的姓名*)*，**Requested Changes** 面板会显示 **Submitted by** *parent* **for** *child*。套用请求后会更新该子女的记录。

只有在以下情况下，B1 才会接受此类请求：

- 提交请求的人是其住户中的 **Head**（户主）或 **Spouse**（配偶）（且并非已知未满 18 岁），
- 被变更的人员与其位于同一住户中，且角色为 **Child**（子女）（且并非已知已满 18 岁或以上），并且
- 你的教会已设置通讯录审批小组。

家长可以借此更改子女的照片、姓名和联系方式，但不能通过子女的个人资料添加家庭成员。若要允许家长编辑子女的个人资料，请确保在[住户面板](../people/adding-people.md#managing-households)中正确设置其住户角色。

## 设置审批小组 {#setting-up-the-approval-group}

如果你的教会希望个人资料变更须经审批，必须先设置通讯录审批小组。

1. 打开快速菜单，并展开 **Mobile**。
2. 点击 **Member portal**（"Portal settings"页面）。
3. 在 **Directory Approval Group** 下，选择应审查个人资料变更请求的小组。
4. 点击 **Save**。

该小组的任何成员都会在仪表板的 **Assigned to My Groups** 下看到新进来的个人资料变更请求，并会在请求到达时收到通知（请参阅[请求到达时的通知](#request-notification)）。

同一个通讯录审批小组也会审查**账户删除请求**——请参阅[审查账户删除请求](./account-deletion.md)。

:::tip
请确认你的审批人确实是已设置小组的成员——只有小组成员才会看到这些请求。
:::

## 相关文章 {#related-articles}

- [管理你的个人资料](./managing-profile.md)——编辑你自己的账户设置
- [审查账户删除请求](./account-deletion.md)——账户删除所采用的相同审批小组审查流程
- [编辑你的个人资料](../../b1-church/getting-started/editing-your-profile.md)——会员提交个人资料变更时所看到的内容
