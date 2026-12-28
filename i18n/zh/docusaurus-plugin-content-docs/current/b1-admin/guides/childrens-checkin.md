---
title: "指南：设置儿童事工签到"
description: "在 B1 Admin 中设置儿童签到：关联家庭、创建按年龄划分的小组、配置聚会，并为 B1 Checkin 签到亭打印姓名牌。"
---

# 设置儿童事工签到

<div class="article-intro">

本指南将引导你完成在教会运行儿童签到系统所需的全部步骤——从在数据库中录入家庭，到配置适合各年龄段的小组，再到在主日早上打印姓名牌。完成后，家长即可在签到亭平板电脑上为孩子签到，并获得配对的安全牌。

</div>

## 培训视频 {#training-video}

<YouTube id="Ep9CBUcJwPI" title="在 B1 中设置儿童签到" next="在 B1 中记录和跟踪考勤" nextUrl="/docs/b1-admin/attendance/recording-attendance" />

<div class="prereqs">
<h4>开始之前</h4>

- 在 [admin.b1.church](https://admin.b1.church) 创建你的教会账户
- 确保你拥有管理员权限——如有需要，请参见[角色与权限](../people/roles-permissions.md)
- 可选：如果你是从其他系统迁移，请准备好家庭的 CSV 文件

</div>

## 第 1 步：将家庭添加到数据库 {#step-1-add-families-to-your-database}

在签到功能运行之前，系统需要了解你的家庭情况。每个孩子都需要通过家庭功能关联到其家长。

请按照[添加人员](../people/adding-people.md)指南，至少添加一个家庭。请务必：

- 先添加家长
- 再添加每个孩子
- 使用[家庭编辑器](../people/adding-people.md#managing-households)将他们关联到同一个家庭

:::tip
如果你需要添加的家庭超过少数几个，请使用 [CSV 导入](../people/importing-data.md)工具，而不必逐一添加。几分钟内即可导入整个名录。
:::

## 第 2 步：创建儿童小组 {#step-2-create-childrens-groups}

小组定义了孩子签到的班级。通常每个年龄段设置一个小组。

请按照[创建小组](../groups/creating-groups.md)指南创建以下类型的小组：

- **托儿班**（0–2 岁）
- **学前班**（3–5 岁）
- **小学班**（6–10 岁）

你可以根据自己的事工结构调整名称和年龄范围。然后打开每个小组的设置（在小组页面上点击 **Edit**），并：

- 将 **Track Attendance** 设为 **Yes**，使该小组可以被签到
- 开启 **Print Nametag**（打印姓名牌）（如果你打印接送牌，还需开启 **Parent Pickup**（家长接送））
- 可选：设置 **Age & Grade**（年龄与年级）限制，以便签到亭推荐合适的教室——参见[签到安全](../attendance/checkin-safety.md)

## 第 3 步：配置堂区和聚会 {#step-3-configure-campuses-and-services}

签到与特定的聚会时间相关联。你至少需要配置一个堂区和一场聚会。

请按照[考勤设置](../attendance/setup.md)指南进行以下操作：

1. 进入 **People > Attendance** 并点击 **Setup**
2. 添加你的堂区（例如"主堂区"）
3. 添加一场聚会（例如"主日早上"）
4. 添加聚会时间（例如"上午 9:00"），并可选择设置[签到时间表](../attendance/setup.md#setting-a-check-in-schedule)，使签到在每场聚会前自动开放、聚会后自动关闭
5. 将每个儿童小组关联到聚会时间：打开该小组，点击 **Edit**，在 **Add Service Time**（添加聚会时间）中选择时间，然后点击加号按钮

## 第 4 步：设置签到应用 {#step-4-set-up-the-check-in-app}

现在通过在平板电脑上安装签到应用，将所有内容连接起来。

1. 安装 **B1 Checkin 应用**——下载链接请参见[签到](../attendance/check-in.md)文章
2. 使用具有 **Checkin** 考勤权限（或 **Edit Attendance**）的账户登录——参见[签到亭账户](../settings/roles-permissions.md#check-in-kiosk-accounts)
3. 应用要求时，设置自助服务终端的**管理员 PIN**
4. 选择你的聚会服务
5. 在自助服务终端的[管理员设置](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations)中选择站点模式：大堂的家庭自助终端使用**自助签到**，志愿者服务台使用**协助签到**，仅用于接送的站点使用**签出**

完整的详细设置步骤，请参见[签到](../attendance/check-in.md)文章。

:::tip
周日早上可以做两项可选设置：在[标签设计器](../attendance/labels.md)中设计你自己的姓名牌（可打印儿童的年龄或年级、志愿者徽章，以及为其签到的成年人的姓名和电话），并设置[签到公告](../attendance/check-in.md#check-in-announcement)，让家庭在签到亭上选择孩子之前看到。
:::

## 第 5 步：准备硬件 {#step-5-get-your-hardware}

您需要一台平板电脑作为签到亭，并可选择一台网络标签打印机用于打印姓名牌。

至少需要：
- **一台 iPad、Android 或 Amazon Fire 平板**——参见[推荐平板](../attendance/check-in.md#recommended-hardware)
- **一台可连接网络的标签打印机** —— 例如 Brother QL 系列（如 QL-1110NWB），或 Zebra 网络标签打印机。其他支持 ZPL 或 TSPL 的网络标签打印机也可使用
- **标签纸** —— Brother 打印机使用 Brother DK-1201（1.1" x 3.5"），其他任何标签打印机使用 1.1" x 3.5" 标签纸

:::warning
B1 Checkin 应用只会打印到与平板电脑位于同一网络的打印机。仅支持 USB 或仅支持蓝牙的打印机无法使用。请参阅[打印机设置](../../b1-checkin/getting-started/printer-setup.md#supported-printers-and-labels)。
:::

## 第 6 步：进行测试签到 {#step-6-run-a-test-check-in}

在主日早上之前，先进行一次测试：

1. 在平板电脑上打开 B1 Checkin 应用
2. 选择你的堂区和正确的聚会时间
3. 搜索你添加的其中一个家庭
4. 为一名孩子签到，并确认：
   - 考勤记录会出现在 B1 Admin 的 **People > Attendance** 中
   - 如果使用了打印机，姓名牌能正常打印
   - 该儿童在 B1 Admin 中的场次显示 **Checked In** 时间和 **Checked In By**（参见[签到详情](../attendance/recording-attendance.md#check-in-details)）
5. 在协助签到或签出站点，为该儿童办理签出，并确认场次现在显示 **Checked Out** 和 **Picked Up By**。参见[签出](../../b1-checkin/check-in/checking-out.md)。
6. 在 B1 Admin 中，打开 **People > Attendance**，然后点击**实时签到**。选择服务，并确认该儿童所在房间的人数和**Pickup history**标签页显示正确。你的团队将在周日通过此处监督各房间、呼叫家长并打印疏散名单。请参阅[实时签到](../attendance/live-check-in.md)。

:::tip
在正式启用之前，请先对迎宾团队的志愿者进行签到流程培训。通常只需一次简短的 5 分钟讲解即可。
:::

## 完成！ {#youre-done}

你的儿童事工签到已准备就绪。家长可以搜索其家庭、选择孩子，并在签到亭为孩子签到。考勤会自动记录在 B1 Admin 中。

## 相关文章 {#related-articles}

- [添加人员](../people/adding-people.md)——在家庭来访时继续添加
- [创建小组](../groups/creating-groups.md)——管理你的儿童小组
- [考勤设置](../attendance/setup.md)——配置堂区和聚会
- [签到](../attendance/check-in.md)——签到应用的详细设置和硬件
- [实时签到](../attendance/live-check-in.md) — 在服务期间监督各房间和接送
- [跟踪考勤](../attendance/tracking-attendance.md)——查看签到报表
