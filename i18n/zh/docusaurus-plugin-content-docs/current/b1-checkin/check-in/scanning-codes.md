---
title: "扫描手机签到码"
sidebar_label: "扫描签到码"
description: "对于已通过 B1 Church 应用在手机上签到的家庭，在 B1 Checkin 自助机上扫描其二维码以打印名牌。"
---

# 扫描手机签到码

<div class="article-intro">

通过 [B1 Church 自助签到](../../b1-church/checkin/self-checkin.md)在手机上签到的家庭，仍然需要名牌和接送单。他们无需在自助机上重新查找自己的信息，只需将手机上的二维码举到平板电脑的摄像头前，自助机即可为本次签到打印标签。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 该家庭已在 B1 Church 应用中完成今天礼拜的[自助签到](../../b1-church/checkin/self-checkin.md)，并打开了带有二维码的 **You're checked in!**（您已签到！）界面
- 自助机已[选择打印机](../getting-started/printer-setup.md)——扫描只会打印标签
- 平板电脑已授予应用摄像头权限（首次使用时会询问）

</div>

## 自助机扫描的内容

手机确认界面上的二维码包含该家庭的 **4 位安全码**——与印在其名牌和接送单上的代码相同。自助机会在今天的活动签到记录中查找该代码，并为其涵盖的所有人打印标签，效果与在自助机上签到后完全相同：**Print Nametag**（打印姓名牌）小组中的每个人各一张名牌；只要有人在 **Parent Pickup**（家长接送）小组中，就会打印一张接送单。标签上打印的代码与手机上的代码一致，因此接送方式相同。

查找扫描器只读取二维码。打印标签上的条形码则可在[签出](./checking-out.md)时扫描。

## 扫描签到码

1. 在[查找界面](./looking-up-members.md)上，点击 **Scan code**（扫描代码）（键盘下方的二维码图标）。
2. 随即打开 **Scan Code**（扫描代码）界面，显示摄像头画面和提示 **Hold the QR code from your phone up to the camera**（将手机上的二维码举到摄像头前）。默认使用**前置**摄像头，以便壁挂式平板正对着使用者（可在[管理员设置](../getting-started/admin-settings.md#the-admin-settings-options)中的 **Scanner camera** 下更改默认值）；如需切换到后置摄像头，请点击摄像头画面角落的 **flip camera**（切换摄像头）按钮。
3. 将手机稳定地放在距离摄像头几英寸处。平板读取到代码时会振动。
4. 自助机会显示 **Printing your labels...**（正在打印您的标签……），并列出找到的人员的照片和名字，然后将标签发送到打印机。
5. 打印完成后，会出现 **Labels sent to printer**（标签已发送到打印机）的消息，自助机返回查找界面，准备为下一个家庭服务。

您可以随时点击扫描界面顶部的**返回箭头**，不扫描而返回键盘界面。

:::info
扫描永远不会记录出勤——出勤是在该家庭在手机上签到时记录的。扫描也无法更改他们的房间。若要将孩子转到其他小组，请通过[电话或姓名](./looking-up-members.md)查找该家庭并重新签到；自助机会提示他们已经 **Already Checked In**（已签到），并允许您使用新的小组**Check In Again**（再次签到）。
:::

## 您可能看到的消息

| 消息 | 含义 |
|---|---|
| **No active check-ins match that code. Check in on your phone first.**（没有与该代码匹配的有效签到。请先在手机上签到。） | 该代码不在今天的有效签到记录中。该家庭可能尚未完成自助签到，可能是为另一家教会签到，也可能已经签出。请重新扫描，或通过电话或姓名查找并在自助机上为其签到。 |
| **Couldn't look up that code. Please try again.**（无法查找该代码。请重试。） | 查找请求失败，通常是平板失去了连接。请检查 Wi-Fi 并重新扫描。 |
| **You're checked in! No printer is set up on this station.**（您已签到！此站点未设置打印机。） | 找到了该代码，但此平板选择的是 **No Printer**（无打印机）。没有打印任何内容。请在[打印机设置](../getting-started/printer-setup.md)中选择打印机，或引导该家庭前往配有打印机的自助机。 |
| **You're checked in! No labels needed.**（您已签到！无需打印标签。） | 找到了该代码，但该家庭的任何小组都没有开启 **Print Nametag** 或 **Parent Pickup**，因此没有需要打印的内容。 |
| **Camera access is needed to scan check-in codes.**（扫描签到码需要摄像头权限。） | 应用没有摄像头权限。请点击 **Allow Camera**（允许摄像头），或在平板的系统设置中授予权限。 |

出现错误消息后，摄像头会保持开启，以便该家庭直接再试一次。代码被读取后的几秒钟内，同一代码会被忽略，因此将手机举在摄像头前不会导致标签被打印两次。

## 在扫描器上开始 {#starting-on-the-scanner}

如果某个站点的大多数家庭都在手机上签到，请打开[管理设置](../getting-started/admin-settings.md)并开启 **Start on scanner**（从扫描器开始）。此后，查找界面会直接打开摄像头；每个家庭的标签打印完成后，自助机会停留在扫描器界面，而不是返回键盘界面。

没有手机签到的家庭仍然可以使用键盘：在扫描界面点击**返回箭头**，即可进入电话和姓名搜索。下次查找界面加载时（在该家庭的签到完成之后），扫描器会再次打开。

此设置仅保存在该平板上，因此您可以在普通自助机旁边设置一个扫描器优先的站点。

## 相关文章

- [自助签到](../../b1-church/checkin/self-checkin.md)——家庭如何通过 B1 Church 应用签到
- [查找成员](./looking-up-members.md)——键盘和姓名搜索
- [完成签到](./completing-checkin.md#label-printing)——会打印哪些标签以及原因
- [签出与儿童安全](./checking-out.md)——接送时扫描打印的标签
- [打印机设置](../getting-started/printer-setup.md)
