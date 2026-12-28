---
title: "管理设置与登记机 PIN 码"
sidebar_label: "管理设置"
description: "在 B1 Checkin 签到亭上打开隐藏的管理设置，使用 PIN 码加以保护，选择自助签到、协助签到或签出模式，注册受管站点，运行站点诊断，并让平板电脑退出登录。"
---

# 管理设置与登记机 PIN 码

<div class="article-intro">

每台 B1 Church Checkin 平板电脑都有一个隐藏的**管理设置**（**Admin Settings**）界面，供负责照看它的志愿者或工作人员使用。在此您可以选择站点模式、更换礼拜或打印机、测试站点、使用 PIN 码保护签到亭、选择扫描器摄像头、让平板电脑默认打开摄像头扫描器、将其注册为受管站点，或退出登录。这些设置保存在平板电脑本身，因此每台签到亭都可以设置得各不相同。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- [登录](./logging-in.md)登记机并选择您的教会
- 请记住登记机 PIN 码——应用内无法重置它

</div>

## 打开管理设置 {#opening-admin-settings}

管理设置被刻意隐藏，以免使用登记机的家庭更改其配置。

1. 在页眉中快速连续点击**教会徽标** **七次**。若停顿超过两秒，计数会重新开始。此手势仅在已选择教会后有效。
2. 如果已设置登记机 PIN 码，会出现 **Enter Admin PIN**（输入管理员 PIN 码）窗口。在数字键盘上输入 PIN 码，然后点击 **OK**。
3. 随即打开**管理设置**界面。

点击底部的 **Back to Kiosk**（返回登记机）即可离开。登记机会清除正在进行的家庭信息，并返回当前站点模式的起始界面（查询界面，或签出站点上的签出数字键盘）；若尚未选择服务，则返回服务界面。

:::tip
选择服务后，页眉右侧边缘会出现一个小型打印机状态指示器。点击它会直接打开[打印机设置](./printer-setup.md)；如果已设置 PIN 码，则会先弹出 PIN 码提示。参见[页眉中的打印机状态](./printer-setup.md#the-printer-status-dot)。
:::

## 管理设置选项 {#the-admin-settings-options}

此屏幕分为两部分：顶部为**Station mode**（站点模式），下方为**Device settings**（设备设置）。

| 选项 | 作用 |
|---|---|
| **站点模式** | 选择 **Self Check-in**、**Assisted Check-in** 或 **Checkout**。参见[站点模式](#self-service-and-manned-stations)。 |
| **Change Service**（更换礼拜） | 返回[礼拜选择界面](../check-in/selecting-service.md)，为此登记机选择其他礼拜。 |
| **Change Printer**（更换打印机） | 打开[打印机设置](./printer-setup.md)，扫描、选择并测试标签打印机。 |
| **Station diagnostics**（站点诊断） | 检查连接、服务、摄像头和打印机。参见[站点诊断](#station-diagnostics)。 |
| **Set Admin PIN** / **Change Admin PIN** | 创建或更改用于保护管理设置的 PIN 码。参见[使用 PIN 码保护登记机](#protecting-the-kiosk-with-a-pin)。 |
| **Scanner camera**（扫描器摄像头） | 显示 **Front** 或 **Rear**。点击可切换扫描器打开时使用的摄像头。默认使用前置摄像头，适用于正对家庭的平板。 |
| **Start on scanner**（从扫描器开始） | 开关。打开摄像头扫描器而非键盘，并在每次签到后返回扫描器。在签出模式下不显示。参见[从扫描器开始](../check-in/scanning-codes.md#starting-on-the-scanner)。 |
| **Register station**（注册站点） | 将此平板电脑设为拥有独立设备登录的受管站点。仅在平板电脑注册之前显示。参见[注册受管站点](#registering-a-managed-station)。 |
| **Server** | 显示 **Standard server**，或您教会自有 B1 服务器的地址。仅在您的教会运行自有服务器时才需更改；更改后会使平板电脑退出登录。请参阅[使用您自己的 B1 服务器](./logging-in.md#using-your-own-b1-server)。 |
| **Logout**（退出登录） | 使平板电脑退出登录。参见[退出登录](#logging-out)。 |

应用版本号显示在界面底部。如果需要联系支持人员，请留意此版本号。

:::info
**Emergency broadcast**（紧急广播）选项已从签到亭移出。工作人员现在可以在 B1 Admin 的 [Live Check-in](../../b1-admin/attendance/live-check-in.md) 中发送紧急广播和呼叫家长的消息。
:::

## 使用 PIN 码保护登记机 {#protecting-the-kiosk-with-a-pin}

签到亭会在设置过程中要求输入 PIN 码：在您[选择教会](./logging-in.md#selecting-your-church)后立即要求；并且每当应用在尚未设置 PIN 码的平板上启动时，都会先显示 **Set Admin PIN** 界面，提示您 *Create a 4-6 digit PIN to protect admin settings*（创建 4 至 6 位数字的 PIN 码以保护管理设置），然后才会打开服务界面。

### 设置 PIN 码 {#setting-a-pin}

1. 在 **Set Admin PIN** 界面（或在管理设置中点击 **Set Admin PIN**），在 **Enter a PIN**（输入 PIN 码）下方的数字键盘上输入 **4 至 6 位数字**。键盘上方的六个圆圈会随输入逐个填充；最后两个为虚线，因为它们是可选的。点击 **Continue**（继续）。少于四位数字的 PIN 码会显示 **PIN must be at least 4 digits**（PIN 码至少需要 4 位数字）。
2. 在 **Confirm your PIN**（确认您的 PIN 码）下，再次输入相同的数字，然后点击 **Confirm your PIN**。如果两次输入不一致，应用会显示 **PINs do not match. Please try again.**（PIN 码不一致，请重试。）并清除第二次输入的内容。

PIN 码会立即生效。此后，七次点击手势和页眉中的打印机状态指示器都会要求输入 PIN 码。

### 更改 PIN 码 {#changing-the-pin}

1. 打开管理设置（输入当前 PIN 码），然后点击 **Change Admin PIN**。
2. 输入**当前 PIN 码**，然后点击 **OK**。
3. 输入**新 PIN 码**，然后点击 **Continue**，再进行确认。

### 输错 PIN 码与锁定 {#wrong-pin-and-lockout}

每次输错都会显示 **Incorrect PIN. Please try again.**（PIN 码错误，请重试。）以及剩余的尝试次数。连续输错**三次**后，键盘会锁定 **30 秒**，并显示倒计时和提示 **Too many failed attempts. Please wait.**（尝试失败次数过多，请稍候。）锁定结束或输入正确的 PIN 码后，计数会重置。

:::warning
没有"忘记 PIN 码"的选项。PIN 码仅保存在平板电脑上，因此如果无人记得它，重新进入管理设置的唯一方法是清除应用数据，或卸载后重新安装应用，然后[登录](./logging-in.md)并重新设置登记机。请将 PIN 码记在签到团队能够找到的地方。
:::

### 删除 PIN 码 {#removing-the-pin}

PIN 码无法单独删除。[退出登录](#logging-out)会将 PIN 码与教会选择一并清除；重新登录并选择教会后，登记机会要求您设置新的 PIN 码。

## 站点模式 {#self-service-and-manned-stations}

在 **Station mode**（站点模式）下，点按三种模式之一。此选择仅对该平板电脑生效，并会在重启后保留。

| 模式 | 在平板上显示为 | 站点的作用 |
|---|---|---|
| **Self Check-in**（自助签到） | *家庭自行签到并打印标签。* | 默认模式。家庭搜索或扫描、选择房间并自行打印标签。此站点不提供签出功能。 |
| **Assisted Check-in**（协助签到） | *协助家庭、管理等候到达的人员并处理接送。* | 供志愿者值守的服务台使用。增加签出工具、资料编辑和等候名单（见下文）。 |
| **Checkout**（签出） | *核对接送并返回代码数字键盘。* | 仅用于接送的服务台。站点会打开[签出](../check-in/checking-out.md)的代码数字键盘而非查询界面，并在每次接送后返回该界面。它不能为任何人办理签到。 |

**Assisted Check-in** 增加以下工具：

- [查询界面](../check-in/looking-up-members.md)上的**签出**（**Check out**）按钮，可打开[签出流程](../check-in/checking-out.md)，支持输入安全码、扫描以及按姓名或电话搜索。
- 每张家庭成员卡片上的**铅笔图标**，可用于[编辑该人员的资料](../check-in/household-review.md#editing-a-profile-manned-stations)——包括姓名、出生日期、手机号码、电子邮件和名牌备注。已注册站点不显示铅笔图标。
- 签出界面上的**重新打印标签**（**Reprint labels**）按钮。
- **到达名单**（**Arrival list**），为在签到亭无法连接服务器时到达的家庭准备的等候名单。参见[断网期间保留等候名单](./troubleshooting.md#keeping-a-waiting-list-during-an-outage)。

**Checkout** 站点也具有签出、重新打印、扫描和姓名搜索功能。由于它从不为任何人办理签到，因此会忽略服务的签到时间表；即使所有礼拜时间的签到窗口都已关闭，它仍会打开。

:::tip
常见的设置方式是：在大厅放置一台或两台**自助签到**登记机，在儿童签到台放置一台**协助签到**站点，用于解答问题和处理遗失的标签，并在接送时段于教室门口放置一台**签出**站点。
:::

平板电脑一旦[注册](#registering-a-managed-station)，其模式即由 B1 Admin 管理，平板上的模式选项将呈灰色。屏幕会显示 **Managed in B1Admin** 及该站点的名称。

## 站点诊断 {#station-diagnostics}

在开始签到前，点按 **Station diagnostics**（站点诊断）以测试站点。该屏幕会检查：

- **Membership API** 和 **Attendance API** -- 若平板无法连接服务器或账户缺少访问权限，则显示 **Check connection or permissions**（请检查连接或权限），否则显示 **Connected**（已连接）。点击 **Run checks again**（重新运行检查）可再次检查。
- **Service**（服务）-- 所选服务的礼拜时间名称，或 **Select a service**（请选择服务）。
- **Camera**（摄像头）-- 点击 **Test camera**（测试摄像头）可打开所选扫描器摄像头的预览。结果会显示 **Preview opened**（预览已打开）、**Permission denied**（权限被拒绝）或 **Camera unavailable**（摄像头不可用）。
- **Label printer**（标签打印机）-- 所选打印机型号，或 **No printer selected**（未选择打印机）。点击 **Print test label**（打印测试标签）可打印一张简短的测试标签，然后检查标签本身：**Driver confirmed · check label**（驱动已确认 · 请检查标签）表示打印机已接受该任务。在网页浏览器中，此行显示 **Requires the native app**（需要原生应用）。

## 注册受管站点 {#registering-a-managed-station}

默认情况下，签到亭会使用登录的工作人员账户保持登录状态，并可执行该账户权限允许的任何操作。注册平板电脑后，该工作人员登录会被替换为其自身的设备登录，该设备登录只能执行其站点模式允许的签到亭任务。已注册的站点可在 B1 Admin 中 [Live Check-in](../../b1-admin/attendance/live-check-in.md#stations) 的 **Stations** 选项卡中列出、重命名、切换模式以及撤销。

登录签到亭的账户需要具有 **Edit Church Settings** 权限才能注册站点。

1. 完成正在进行的所有签到，并清空等候名单。
2. 在 **Station mode** 中，选择此站点应使用的模式。
3. 点按 **Register station**（注册站点）。
4. 输入 **Station name**（站点名称）（最多 60 个字符），例如 "Nursery checkout"，然后点按 **Register device**（注册设备）。

签到亭会用站点自身的登录替换工作人员登录，并返回其起始界面。若注册失败，将显示 **Registration failed. Check the connection and Settings Edit permission.**（注册失败。请检查连接和设置编辑权限。）

注册完成后：

- 原生应用会在重启后保留注册信息，并自动使用该注册登录。在网页浏览器中，注册仅在页面重新加载前有效。
- 站点大约每 15 秒向服务器检查一次状态。当有人在 B1 Admin 中更改其模式时，站点会清除屏幕上的家庭信息，并切换到新模式的起始界面。当站点被撤销时，它会退出登录并返回登录界面。
- 站点仍可按其模式查找家庭、为其办理签到、添加访客并记录接送，但无法编辑资料。
- 若在平板上再次使用工作人员账户登录，将从平板上删除站点注册信息。请在 B1 Admin 中撤销旧注册，以免其仍显示在列表中。

:::warning
在已注册的平板上退出登录并不会在服务器上撤销其注册。当您退役或更换平板时，请在 Live Check-in 的 **Stations** 选项卡中将其撤销。
:::

## 从扫描器开始 {#starting-on-the-scanner}

在大多数家庭首先[在手机上签到](../../b1-church/checkin/self-checkin.md)、只需打印标签的站点上，开启**从扫描器开始**（**Start on scanner**）。查询界面会直接打开摄像头扫描器，并在每个家庭的标签打印完成后仍停留在扫描器界面。详情参见[扫描手机签到代码](../check-in/scanning-codes.md#starting-on-the-scanner)。

## 退出登录 {#logging-out}

1. 打开管理设置，然后点击 **Logout**（退出登录）。
2. 窗口会询问 **Are you sure you want to logout?**（您确定要退出登录吗？），并警告：*退出登录将清除本站点所有服务的等候名单。请先完成所有待处理的签到。* 点击 **Logout**（退出登录）确认，或点击 **Cancel**（取消）保持登录状态。

退出登录会移除已保存的登录信息（或站点注册）、教会选择、登记机 PIN 码和任何等候名单，将站点模式重置为**自助签到**，并返回[登录界面](./logging-in.md)。打印机选择、**Scanner camera**（扫描器摄像头）、**Start on scanner**（从扫描器开始）和 **Server**（服务器）设置仍会保留在平板电脑上，因此重新登录后无需再次设置打印机。

:::warning
仅在需要切换账户或教会时才退出登录。退出登录的登记机在能够为任何人签到之前，需要账户邮箱、密码以及任何双重验证码。
:::

## 平板电脑上存储的内容 {#what-is-stored-on-the-tablet}

| 项目 | 设置位置 | 清除方式 |
|---|---|---|
| 登录令牌（不是您的密码），或站点注册 | [登录](./logging-in.md)或 **Register station**（注册站点） | 退出登录 |
| 所选教会及其徽标 | 教会选择 | 退出登录 |
| 登记机 PIN 码和锁定状态 | 管理设置 | 退出登录 |
| 站点模式 | 管理设置（已注册站点则在 B1 Admin 中） | 退出登录，会将其重置为自助签到 |
| 等候名单（仅保留电话号码后四位，最多两小时） | 协助签到站点上的到达名单 | 移除每条记录、过期或退出登录 |
| 所选打印机 | [打印机设置](./printer-setup.md) | 选择 **No Printer**（无打印机） |
| 扫描器摄像头、从扫描器开始 | 管理设置 | 更改设置 |
| 教会自有服务器的地址（如适用） | 登录界面或管理员设置 | **Use the standard server**（使用标准服务器） |
| 缓存的标签模板和登记机主题 | 自动下载 | 每次加载时刷新 |

## 相关文章

- [登录](./logging-in.md)——登录并选择教会
- [打印机设置](./printer-setup.md)——选择并测试标签打印机
- [签出与儿童安全](../check-in/checking-out.md)——协助签到和签出站点的工具
- [Live Check-in](../../b1-admin/attendance/live-check-in.md)——在 B1 Admin 中监督房间并管理已注册站点
- [登记机显示、待机屏幕与语言](./kiosk-display.md)——此登记机所遵循的全教会设置
