---
title: "故障排除与离线行为"
sidebar_label: "故障排除"
description: "修复 B1 Checkin 登记机的常见问题：没有礼拜、搜索失败、标签无法打印、摄像头权限、遗失 PIN 码，以及登记机在无网络时能做什么、不能做什么。"
---

# 故障排除与离线行为

<div class="article-intro">

登记机的大多数问题都可归结为以下三种情况之一：平板电脑失去了网络连接、打印机无法连接，或 B1 Admin 中尚未完成某项设置。本页列出登记机显示的提示信息、每条信息的含义，以及应如何处理。

</div>

## 登记机需要网络连接

B1 Church Checkin 在每个步骤中都需要与 ChurchApps 服务器通信：加载礼拜、搜索家庭、保存签到记录，以及记录接送。在离线时，它**不会**将签到记录排队保存。如果 Wi-Fi 在礼拜中途断开，家庭在网络恢复之前无法签到，而断线期间他们点击的任何内容都不会被记录。协助签到站点可以保留[等候名单](#keeping-a-waiting-list-during-an-outage)，以便网络恢复后工作人员知道该为哪些人办理签到。

只有在服务器确认签到后，签到亭才会显示 **You're all set!**（一切就绪！）并打印标签，因此家庭绝不会拿着未保存签到的标签离开。

为了能够顺利恢复，登记机会在平板电脑上保存以下内容：

- **登录令牌**、所选教会、打印机、PIN 码和站点设置，因此重新启动时无需再次询问任何信息。
- 教会的**徽标、颜色和待机屏幕**设置，因此在重新连接时界面仍显示正确。
- 最近下载的**标签模板**，因此即使本次加载时模板下载失败，标签仍会按您的设计打印。

如果平板电脑在没有网络连接的情况下启动，启动画面无法登录，并会退回到登录界面。请恢复网络连接后重新打开应用，而不是再次输入密码；已保存的登录信息仍在平板电脑上。

### 断网期间保留等候名单 {#keeping-a-waiting-list-during-an-outage}

在[协助签到](./admin-settings.md#self-service-and-manned-stations)站点上，查询界面有一个 **Arrival list**（到达名单）按钮，它同时也会显示签到亭能否连接服务器。当签到亭无法连接服务器时，该按钮显示 **Offline**（离线）；服务器再次响应后，它显示 **Connected**（已连接）。若有家庭在等候，按钮会显示数量，例如 **Offline · 3 waiting**（离线 · 3 人等候）。

1. 保持已登录的平板开启，并让儿童与其监护人在一起。
2. 点击 **Arrival list**。随即打开 **Waiting for check-in**（等待签到）窗口。
3. 输入每个到达家庭的**电话号码后四位**，然后点击 **Add to waiting list**（加入等候名单）。名单会显示每条记录的时间及其过期时间。
4. 当签到亭显示 **Connected** 时，点击某条记录上的 **Look up**（查询）。签到亭会用这些数字进行电话搜索。请核实是否为正确的家庭，以及是否已有人办理签到，然后照常为其办理签到。
5. 家庭办理签到后，点击该记录上的 **Remove**（移除）。

等候名单仅作提醒之用。它不会为任何人办理签到、打印标签或接送码，也不允许签出。它只保存电话号码后四位，仅存放在此平板上，最长保留两小时，最多容纳 50 条记录。多个家庭可能共用相同的后四位数字，因此务必核实家庭身份。若无法保存名单，窗口会显示 **Could not update the list. Check device storage or use a paper list.**（无法更新名单。请检查设备存储空间或改用纸质名单。）

若站点重新启动，请重新连接，在同一平板上使用同一工作人员账户登录，并选择教会。在服务界面上，有记录的服务会显示 **Resume waiting list**（继续等候名单）及数量；点击它即可再次打开 **Arrival list**。退出登录会清除所有服务的等候名单，因此请先处理完毕。将站点切换为自助签到会隐藏该名单。

## 启动时的提示信息

启动画面会显示当前正在执行的操作：**Initializing...**（正在初始化...）、**Checking for updates...**（正在检查更新...）、**Downloading update...**（正在下载更新...）、**Logging in...**（正在登录...）和 **Loading church data...**（正在加载教会数据...）。

- 应用每次启动时都会检查空中（OTA）更新，并在继续之前安装更新。如果检查失败（例如没有网络连接），则会使用已安装的版本继续运行。
- 如果平板在 Wi-Fi 准备就绪之前启动，它会显示 **Can't connect. Retrying...**（无法连接，正在重试……），并每 5 秒重试一次。它会保留登录信息和站点设置，因此您只需等待即可。
- 如果已保存的登录信息已失效，登记机会返回[登录界面](./logging-in.md)。

## 登记机上的提示信息及处理方法

| 提示信息 | 位置 | 原因与处理方法 |
|---|---|---|
| **No check-in access**（无签到权限） | 教会选择 | 该账户在任何教会中都没有 **Checkin** 或 **Edit Attendance**（编辑出勤）权限。请让管理员在 **Settings > Roles**（设置 > 角色）中添加权限，参见[签到自助终端账户](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)。添加后，点击 **Logout**（退出登录）并重新登录。 |
| **Couldn't load services.**（无法加载礼拜。） | 礼拜界面 | 平板电脑无法连接服务器。请检查 Wi-Fi，然后点击 **Try again**（重试）。 |
| **No services set up yet**（尚未设置任何礼拜） | 礼拜界面 | B1 Admin 中尚无任何礼拜。请参阅[出勤设置指南](../../b1-admin/attendance/setup.md)。 |
| **Check-in for this service opens ...** / **Check-in isn't open for this service right now.**（本场礼拜的签到将于……开放 / 本场礼拜目前未开放签到。） | 礼拜界面 | 每个礼拜时间都设有[签到时段](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule)，且所有时段都已关闭。请等待、选择其他礼拜，或请管理员扩大时段。同时确认平板电脑的时钟和时区正确。 |
| **Unable to complete search. Please try again.**（无法完成搜索，请重试。） | 查询 | 搜索请求失败。请检查网络连接，然后点击 **Try again**。 |
| **No Matches Found**（未找到匹配项） | 查询 | 没有人符合您输入的数字或字母。请尝试另一种搜索模式，或在 B1 Admin 中添加该家庭。如果已启用，首次到访的人员可使用[注册为来宾](../check-in/looking-up-members.md#registering-as-a-guest)。 |
| **No household members found**（未找到家庭成员） | 家庭 | 该人员的家庭加载结果为空。请在 B1 Admin 中检查该人员的家庭。 |
| **No groups available for this time**（此时间没有可用小组） | 选择小组 | 该礼拜时间未关联任何小组。请参阅[出勤设置](../../b1-admin/attendance/setup.md)。 |
| **Can't check in yet**（暂时无法签到） | 签到完成 | 某个房间已满、已关闭、志愿者人数不足，或其签到时段已结束。请点击 **Change Rooms**（更换房间）并选择其他房间。参见[已满房间与志愿者比例](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios)。 |
| **Check-in unconfirmed**（签到未确认） | 签到完成 | 签到亭无法与服务器确认签到，通常是因为网络连接中断。不会打印标签。请让儿童与家庭在一起，点击 **Back to lookup**（返回查询），重新查询该家庭，并检查是否已有人显示 **Already checked in**（已签到），然后再为其重新办理签到。参见[如果出现问题](../check-in/completing-checkin.md#if-something-goes-wrong)。 |
| **Labels need attention**（标签需要处理） | 签到后、重新打印或测试打印后 | 签到已保存，但标签无法发送到打印机。请检查打印机，然后点击 **Retry printing**（重新打印）（这会重新发送整组标签，因此部分标签可能会打印两次）或 **Continue without printing**（不打印并继续）。在网页浏览器中，会提示打印需要原生站点。 |
| **Couldn't add the guest. Please try again.**（无法添加访客，请重试。） | 添加访客 | 无法保存人员记录。请检查网络连接，然后再次点击 **Add Guest**（添加访客）。 |
| **No active check-ins match that code.**（没有与该代码匹配的有效签到记录。） | 扫描／签出 | 在今日有效的签到记录中找不到该代码。参见[扫描手机签到代码](../check-in/scanning-codes.md)。 |
| **Registration failed. Check the connection and Settings Edit permission.**（注册失败。请检查连接和设置编辑权限。） | 注册站点 | 签到亭无法注册为受管站点。登录的账户需要 **Edit Church Settings** 权限。参见[注册受管站点](./admin-settings.md#registering-a-managed-station)。 |

## 标签无法打印 {#labels-are-not-printing}

1. 查看页眉右侧的**打印机状态**，例如 **Last print OK**（上次打印正常）、**Not detected**（未检测到）或 **Print error**（打印错误）。**No printer** 表示此平板上未选择 **No Printer**。参见[页眉中的打印机状态](./printer-setup.md#the-printer-status-dot)。
2. 打开[打印机设置](./printer-setup.md)（点击打印机状态，或在[管理设置](./admin-settings.md)中点击 **Change Printer**（更换打印机）），然后点击 **Test Print**（测试打印），或使用[站点诊断](./admin-settings.md#station-diagnostics)中的 **Print test label**（打印测试标签）。测试标签应在数秒内打印出来。
3. 如果测试失败：
   - 确认打印机已开机，并与平板电脑处于**同一 Wi-Fi 网络**。登记机通过网络打印，而非 USB 或蓝牙。
   - 点击 **Rescan**（重新扫描）。如果找不到打印机，请[通过 IP 地址输入](./printer-setup.md#entering-a-printer-by-ip-address)。每次开机都会从路由器获得新地址的打印机，在重新选择之前将无法打印，因此请为打印机预留一个固定地址。
   - Brother QL 打印机仅在所装纸卷与标签尺寸 **DK-1201（1.1" x 3.5"）**相符时才能打印。纸卷错误会静默失败。
   - 若 ZPL、TSPL 或 ESC/POS 打印机打印出代码行、无任何输出或标签尺寸错误，请选择其他语言或分辨率。请参阅[通过 IP 地址输入打印机](./printer-setup.md#entering-a-printer-by-ip-address)。
   - 更改选择后，点击 **Save & Restart**（保存并重新启动）。
4. 展开打印机设置底部的 **Diagnostics**（诊断），即可查看打印机日志。它会记录每个打印任务、生成的标签数量，以及打印机驱动程序返回的任何错误。点击 **Share**（分享）可将日志发送给您的支持联系人，或点击 **Clear**（清除）重新开始。

若签到已完成但未打印出标签，而家庭已经离开，[协助签到或签出站点](../check-in/checking-out.md#reprinting-labels)可以使用安全码，从签出界面为其重新打印标签。

如果签到时**完全没有打印标签**，但打印机工作正常，则所选小组很可能未开启 **Print Nametag**（打印名牌）或 **Parent Pickup**（家长接送）。此时，手机签到扫描会显示 **You're checked in! No labels needed.**（您已签到！无需打印标签。）参见[标签打印](../check-in/completing-checkin.md#label-printing)。

## 摄像头问题

扫描器需要摄像头权限。扫描器第一次打开时，平板电脑会请求许可；点击 **Allow**（允许）。如果登记机显示 **Camera access is needed to scan check-in codes.**（扫描签到代码需要摄像头权限。），请点击 **Allow Camera**（允许使用摄像头）。如果没有该按钮，则表示权限已被永久拒绝——请打开平板电脑的系统设置，找到 B1 Checkin 应用，并在那里允许摄像头权限。

若摄像头朝向错误，请点击摄像头画面角落的**翻转**按钮。查询扫描器和签出扫描器都会从[管理员设置](./admin-settings.md#the-admin-settings-options)中 **Scanner camera** 下选定的摄像头开始——默认为**前置**摄像头，适用于正对家庭的平板。若要在服务前检查摄像头，请使用[站点诊断](./admin-settings.md#station-diagnostics)中的 **Test camera**（测试摄像头）。

## 忘记登记机 PIN 码

应用内没有重置 PIN 码的功能。请清除应用数据，或卸载后重新安装，然后[登录](./logging-in.md)并重新设置。参见[使用 PIN 码保护登记机](./admin-settings.md#protecting-the-kiosk-with-a-pin)。

## 已注册站点自行退出登录 {#a-registered-station-signed-itself-out}

当[受管站点](./admin-settings.md#registering-a-managed-station)的注册在 B1 Admin 的 **Live Check-in > Stations** 中被撤销时，它会返回登录界面。若该平板应继续运行，请使用工作人员账户登录并重新注册。若其模式是自行更改的，则说明有人在 **Stations** 选项卡中更改了它；站点会在约 15 秒内切换。

## 登记机显示了错误的礼拜、教会或品牌

- **礼拜错误**——打开[管理设置](./admin-settings.md)，然后点击 **Change Service**（更换礼拜）。
- **教会错误**——在管理设置中点击 **Logout**，登录后选择正确的教会。
- **旧的徽标或颜色**——点击 **Change Service**，或重新启动应用，使登记机重新加载主题。参见[外观更改何时生效](./kiosk-display.md#when-appearance-changes-take-effect)。

## 获取帮助

请发送电子邮件至 [support@churchapps.org](mailto:support@churchapps.org)，并附上应用**版本号**（显示在登录界面和管理设置界面的底部）、平板电脑型号、打印机型号；如果问题涉及打印，请一并附上**诊断**日志副本。

## 相关文章

- [打印机设置](./printer-setup.md)
- [管理设置与登记机 PIN 码](./admin-settings.md)
- [完成签到](../check-in/completing-checkin.md)
- [签到安全](../../b1-admin/attendance/checkin-safety.md)
