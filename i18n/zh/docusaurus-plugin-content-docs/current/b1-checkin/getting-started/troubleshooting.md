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

B1 Church Checkin 在每个步骤中都需要与 ChurchApps 服务器通信：加载礼拜、搜索家庭、保存签到记录，以及向家长发送短信。在离线时，它**不会**将签到记录排队保存。如果 Wi-Fi 在礼拜中途断开，家庭在网络恢复之前无法签到，而断线期间他们点击的任何内容都不会被记录。

为了能够顺利恢复，登记机会在平板电脑上保存以下内容：

- **登录令牌**、所选教会、打印机、PIN 码和站点设置，因此重新启动时无需再次询问任何信息。
- 教会的**徽标、颜色和待机屏幕**设置，因此在重新连接时界面仍显示正确。
- 最近下载的**标签模板**，因此即使本次加载时模板下载失败，标签仍会按您的设计打印。

如果平板电脑在没有网络连接的情况下启动，启动画面无法登录，并会退回到登录界面。请恢复网络连接后重新打开应用，而不是再次输入密码；已保存的登录信息仍在平板电脑上。

## 启动时的提示信息

启动画面会显示当前正在执行的操作：**Initializing...**（正在初始化...）、**Checking for updates...**（正在检查更新...）、**Downloading update...**（正在下载更新...）、**Logging in...**（正在登录...）和 **Loading church data...**（正在加载教会数据...）。

- 应用每次启动时都会检查空中（OTA）更新，并在继续之前安装更新。如果检查失败（例如没有网络连接），则会使用已安装的版本继续运行。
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
| **Something didn't go through -- please see a volunteer.**（操作未能完成——请联系志愿者。） | 签到完成 | 签到或标签打印失败，通常是因为网络连接中断。登记机会返回查询界面；请重新查询该家庭并再次为其签到。已成功保存的人员会显示 **Already checked in**（已签到）。 |
| **Couldn't add the guest. Please try again.**（无法添加访客，请重试。） | 添加访客 | 无法保存人员记录。请检查网络连接，然后再次点击 **Add Guest**（添加访客）。 |
| **No active check-ins match that code.**（没有与该代码匹配的有效签到记录。） | 扫描／签出 | 在今日有效的签到记录中找不到该代码。参见[扫描手机签到代码](../check-in/scanning-codes.md)。 |
| **No SMS provider configured**（未配置短信服务商） | 呼叫家长／紧急广播 | 教会尚未连接任何短信服务商。参见[呼叫家长与紧急广播](../../b1-admin/attendance/checkin-safety.md#page-a-parent-and-emergency-broadcast)。 |

## 标签无法打印 {#labels-are-not-printing}

1. 查看页眉右侧边缘的**打印机状态点**。绿色表示打印机已报告就绪，红色表示打印机报告错误，琥珀色表示打印机尚未响应。如果完全没有状态点，则表示此平板电脑上未选择 **No Printer**（无打印机）。
2. 打开[打印机设置](./printer-setup.md)（点击状态点，或在[管理设置](./admin-settings.md)中点击 **Change Printer**（更换打印机）），然后点击 **Test Print**（测试打印）。测试标签应在数秒内打印出来。
3. 如果测试失败：
   - 确认打印机已开机，并与平板电脑处于**同一 Wi-Fi 网络**。登记机通过网络打印，而非 USB 或蓝牙。
   - 点击 **Rescan**（重新扫描）。如果找不到打印机，请[通过 IP 地址输入](./printer-setup.md#entering-a-printer-by-ip-address)。每次开机都会从路由器获得新地址的打印机，在重新选择之前将无法打印，因此请为打印机预留一个固定地址。
   - Brother QL 打印机仅在所装纸卷与标签尺寸 **DK-1201（1.1" x 3.5"）**相符时才能打印。纸卷错误会静默失败。
   - 更改选择后，点击 **Save & Restart**（保存并重新启动）。
4. 展开打印机设置底部的 **Diagnostics**（诊断），即可查看打印机日志。它会记录每个打印任务、生成的标签数量，以及打印机驱动程序返回的任何错误。点击 **Share**（分享）可将日志发送给您的支持联系人，或点击 **Clear**（清除）重新开始。

如果签到已完成但没有打印出标签，而家庭已经离开，[人工站点](../check-in/checking-out.md#reprinting-labels)可以使用安全码，从签出界面为其重新打印标签。

如果签到时**完全没有打印标签**，但打印机工作正常，则所选小组很可能未开启 **Print Nametag**（打印名牌）或 **Parent Pickup**（家长接送）。此时，手机签到扫描会显示 **You're checked in! No labels needed.**（您已签到！无需打印标签。）参见[标签打印](../check-in/completing-checkin.md#label-printing)。

## 摄像头问题

扫描器需要摄像头权限。扫描器第一次打开时，平板电脑会请求许可；点击 **Allow**（允许）。如果登记机显示 **Camera access is needed to scan check-in codes.**（扫描签到代码需要摄像头权限。），请点击 **Allow Camera**（允许使用摄像头）。如果没有该按钮，则表示权限已被永久拒绝——请打开平板电脑的系统设置，找到 B1 Checkin 应用，并在那里允许摄像头权限。

如果摄像头朝向错误，请点击摄像头画面角落的**翻转**按钮。查询扫描器默认使用**前置**摄像头（平板电脑朝向家庭）；签出扫描器默认使用**后置**摄像头。

## 忘记登记机 PIN 码

应用内没有重置 PIN 码的功能。请清除应用数据，或卸载后重新安装，然后[登录](./logging-in.md)并重新设置。参见[使用 PIN 码保护登记机](./admin-settings.md#protecting-the-kiosk-with-a-pin)。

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
