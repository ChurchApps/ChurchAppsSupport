---
title: "管理设置与登记机 PIN 码"
sidebar_label: "管理设置"
description: "打开 B1 Checkin 登记机上隐藏的管理设置，使用 PIN 码加以保护，在自助和人工站点模式之间切换，并让平板电脑退出登录。"
---

# 管理设置与登记机 PIN 码

<div class="article-intro">

每台 B1 Church Checkin 平板电脑都有一个隐藏的**管理设置**（**Admin Settings**）界面，供负责照看它的志愿者或工作人员使用。您可以在此更换礼拜或打印机、使用 PIN 码保护登记机、开启人工站点工具、让平板电脑默认打开摄像头扫描器、发送紧急广播，或退出登录。这些设置保存在平板电脑本身，因此每台登记机都可以设置得各不相同。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- [登录](./logging-in.md)登记机并选择您的教会
- 如果已设置登记机 PIN 码，请记住该 PIN 码——应用内无法重置它

</div>

## 打开管理设置 {#opening-admin-settings}

管理设置被刻意隐藏，以免使用登记机的家庭更改其配置。

1. 在页眉中快速连续点击**教会徽标** **七次**。若停顿超过两秒，计数会重新开始。
2. 如果已设置登记机 PIN 码，会出现 **Enter Admin PIN**（输入管理员 PIN 码）窗口。在数字键盘上输入 PIN 码，然后点击 **OK**。
3. 随即打开**管理设置**界面。

点击底部的 **Back to Kiosk**（返回登记机）即可回到您之前所在的界面。

:::tip
选择了打印机后，页眉右侧边缘会出现一个小状态点。点击它会直接打开[打印机设置](./printer-setup.md)；如果已设置 PIN 码，则会先弹出 PIN 码提示。
:::

## 管理设置选项 {#the-admin-settings-options}

| 选项 | 作用 |
|---|---|
| **Change Service**（更换礼拜） | 返回[礼拜选择界面](../check-in/selecting-service.md)，为此登记机选择其他礼拜。 |
| **Change Printer**（更换打印机） | 打开[打印机设置](./printer-setup.md)，扫描、选择并测试标签打印机。 |
| **Set Admin PIN**（设置管理员 PIN 码）／**Change Admin PIN**（更改管理员 PIN 码） | 创建或更改用于保护管理设置的 PIN 码。在设置 PIN 码之前，标签显示为 **Set Admin PIN**。参见[使用 PIN 码保护登记机](#protecting-the-kiosk-with-a-pin)。 |
| **Emergency broadcast**（紧急广播） | 向已签到某场礼拜的每个家庭的监护人发送短信。参见[紧急广播](../check-in/checking-out.md#emergency-broadcast)。 |
| **Manned station mode**（人工站点模式） | 开关。为此站点添加签出、呼叫、重新打印和资料编辑功能。参见[自助与人工站点](#self-service-and-manned-stations)。 |
| **Start on scanner**（从扫描器开始） | 开关。打开摄像头扫描器而非键盘，并在每次签到后返回扫描器。参见[从扫描器开始](../check-in/scanning-codes.md#starting-on-the-scanner)。 |
| **Logout**（退出登录） | 使平板电脑退出登记机账户。参见[退出登录](#logging-out)。 |

应用版本号显示在界面底部。如果需要联系支持人员，请留意此版本号。

## 使用 PIN 码保护登记机 {#protecting-the-kiosk-with-a-pin}

如果没有 PIN 码，任何知道七次点击手势的人都可以打开管理设置。对于放置在大厅中的任何平板电脑，强烈建议设置 PIN 码。

### 设置 PIN 码 {#setting-a-pin}

1. 打开管理设置，然后点击 **Set Admin PIN**。
2. 在 **Enter a PIN**（输入 PIN 码）下，在数字键盘上输入 **4 至 6 位数字**。键盘上方的六个圆圈会随输入逐个填充；最后两个为虚线，因为它们是可选的。点击 **Continue**（继续）。少于四位数字的 PIN 码会显示 **PIN must be at least 4 digits**（PIN 码至少需要 4 位数字）。
3. 在 **Confirm your PIN**（确认您的 PIN 码）下，再次输入相同的数字，然后点击 **Confirm your PIN**。如果两次输入不一致，应用会显示 **PINs do not match. Please try again.**（PIN 码不一致，请重试。）并清除第二次输入的内容。

PIN 码会立即生效。此后，七次点击手势和页眉中的打印机状态点都会要求输入 PIN 码。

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

PIN 码无法单独删除。[退出登录](#logging-out)会将 PIN 码与教会选择一并清除；重新登录后，登记机会保持解锁状态，直到您设置新的 PIN 码。

## 自助与人工站点 {#self-service-and-manned-stations}

每台登记机默认处于**自助**模式，家庭可以自行完成整个签到流程。开启**人工站点模式**（**Manned station mode**）则会增加供志愿者在站点前使用的工具：

- [查询界面](../check-in/looking-up-members.md)上的**签出**（**Check out**）按钮，可打开[签出流程](../check-in/checking-out.md)，支持输入安全码、扫描以及按姓名或电话搜索。
- 每张家庭成员卡片上的**铅笔图标**，可用于[编辑该人员的资料](../check-in/household-review.md#editing-a-profile-manned-stations)——包括姓名、出生日期、手机号码、电子邮件和名牌备注。
- 签出界面上的**呼叫家长**（**Page parent**）和**重新打印标签**（**Reprint labels**）按钮。

此开关仅对该平板电脑生效，并会在重启后保留。点击该行或开关即可切换；更改会在下次显示查询界面时生效。

:::tip
常见的设置方式是：在大厅放置一台或两台自助登记机，再在儿童签到台放置一台人工站点，用于签出、解答问题以及处理遗失的标签。
:::

## 从扫描器开始 {#starting-on-the-scanner}

在大多数家庭首先[在手机上签到](../../b1-church/checkin/self-checkin.md)、只需打印标签的站点上，开启**从扫描器开始**（**Start on scanner**）。查询界面会直接打开摄像头扫描器，并在每个家庭的标签打印完成后仍停留在扫描器界面。详情参见[扫描手机签到代码](../check-in/scanning-codes.md#starting-on-the-scanner)。

## 退出登录 {#logging-out}

1. 打开管理设置，然后点击 **Logout**（退出登录）。
2. **Secret Menu**（秘密菜单）确认窗口会询问 **Are you sure you want to logout?**（您确定要退出登录吗？）。点击 **Logout** 确认，或点击 **Cancel**（取消）保持登录状态。

退出登录会移除已保存的登录信息、教会选择和登记机 PIN 码，并返回[登录界面](./logging-in.md)。打印机选择、**人工站点模式**和**从扫描器开始**设置仍会保留在平板电脑上，因此重新登录后无需再次设置打印机。

:::warning
仅在需要切换账户或教会时才退出登录。退出登录的登记机在能够为任何人签到之前，需要账户邮箱、密码以及任何双重验证码。
:::

## 平板电脑上存储的内容 {#what-is-stored-on-the-tablet}

| 项目 | 设置位置 | 清除方式 |
|---|---|---|
| 登录令牌（不是您的密码） | [登录](./logging-in.md) | 退出登录 |
| 所选教会及其徽标 | 教会选择 | 退出登录 |
| 登记机 PIN 码和锁定状态 | 管理设置 | 退出登录 |
| 所选打印机 | [打印机设置](./printer-setup.md) | 选择 **No Printer**（无打印机） |
| 人工站点模式、从扫描器开始 | 管理设置 | 关闭开关 |
| 缓存的标签模板和登记机主题 | 自动下载 | 每次加载时刷新 |

## 相关文章

- [登录](./logging-in.md)——登录并选择教会
- [打印机设置](./printer-setup.md)——选择并测试标签打印机
- [签出与儿童安全](../check-in/checking-out.md)——人工站点工具
- [登记机显示、待机屏幕与语言](./kiosk-display.md)——此登记机所遵循的全教会设置
