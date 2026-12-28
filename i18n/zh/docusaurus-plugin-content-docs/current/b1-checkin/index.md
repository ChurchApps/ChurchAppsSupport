---
title: "B1 Church Checkin 概览"
description: "在 iPad 或 Android 平板上设置 B1 Church Checkin 自助签到应用，让家庭可以自助签到、为儿童分配小组，并打印名牌和接送单。"
---

# B1 Church Checkin 概览

<div class="article-intro">

B1 Church Checkin 是一款适用于 iPad 和 Android 平板的自助服务签到应用。它可以让会众查找自己的家庭、为儿童分配小组或班级、打印名牌和家长接送单——整个过程无需志愿者在服务台协助。将平板切换为**协助签到**模式后，它还可以处理签出、接送核实和标签重印；若需要仅用于接送的服务台，则可使用**签出**模式。工作人员可在 B1 Admin 的 [Live Check-in](../b1-admin/attendance/live-check-in.md) 中监督房间、呼叫家长并发送紧急广播。

</div>

## 导览视频

<YouTube id="fNZsJi9F-jc" title="A Tour of B1 Check-In" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

## 工作原理

将一台 iPad 或 Android 平板放在大厅或迎宾区。会众走上前，通过电话号码或姓氏搜索其家庭，查看家庭信息，选择每位成员应参加的小组，然后点击 **Check In**（签到）。应用会自动打印名牌和接送单，然后为下一个家庭重置界面。

## 主要功能

- **自助查找成员** —— 通过电话号码或姓氏快速找到你的家庭；输入时即时显示结果。
- **电话签到扫码** —— 已在手机上签到的家庭只需出示其二维码，自助机便会打印他们的标签。站点可设置为从扫码器开始。
- **签到公告** —— 在家庭选择要签到的人员之前，向他们显示教会的一则消息。
- **家庭信息核对** —— 一目了然地查看所有家庭成员的照片、过敏提示和当前的小组分配。
- **小组分配** —— 为所选礼拜时间，将每位家庭成员分配到合适的班级或小组，并提供年龄和年级指引以及已关闭房间的警告。
- **访客签到** —— 当场输入访客的名和姓（以及可选的电子邮件），将其添加到家庭中。
- **二维码访客登记** —— 显示一个二维码，访客可以在签到前用自己的手机扫码[自行登记](../b1-church/checkin/guest-registration.md)，或者让他们点击 **Register here**（在此登记），在自助机上填写同一份表单。
- **打印标签** —— 为儿童打印名牌，并打印带有唯一安全码的家长接送单，可使用默认版式或在 B1 Admin 中设计的标签。
- **房间安全限制** —— 在 B1 Admin 中设置的容量、志愿者比例和签到时段，会在签到时强制执行。
- **出勤里程碑** —— 当某人连续出席第 5、10、15……周时，会以彩纸庆祝。
- **签离与儿童安全** —— 协助签到和签出站点可核对安全码或按姓名查找家庭，显示可信任及未获授权的接送人员，确认每次接送，并重新打印标签。未完成的签到在两分钟无触摸后会自动清除。
- **受管站点** —— 注册平板后，它将使用其自身受限的设备登录，而非工作人员账户运行，并可在 B1 Admin 中管理其模式。参见[注册受管站点](./getting-started/admin-settings.md#registering-a-managed-station)。
- **网络打印机支持** -- 直接从应用中发现 Wi-Fi 网络上的 Brother QL 和 Zebra 标签打印机，或按 IP 地址输入打印机，然后进行测试打印。支持 ZPL 或 TSPL 的其他网络标签打印机，以及 ESC/POS 收据打印机，也可通过 IP 地址使用。
- **自助机 PIN** —— 用 4 至 6 位数字的 PIN 保护隐藏的管理设置。
- **自动登录** —— 首次登录后，应用会记住你的登录状态，之后每次启动都会直接进入礼拜选择屏幕。
- **多教会支持** —— 如果你的账号关联了多个教会，可以选择要签到的教会。
- **教会品牌与待机屏幕** —— 应用会显示你的教会标志和应用颜色、可选的背景图片；自助机闲置时还会显示幻灯片屏保。
- **十六种语言** —— 自助机会跟随平板的语言设置。

## 文档章节

- **[入门指南](./getting-started/index.md)** —— 安装应用、登录、设置打印机、管理员设置、显示选项以及故障排除。
  - [登录](./getting-started/logging-in.md)
  - [打印机设置](./getting-started/printer-setup.md)
  - [管理员设置与自助机 PIN](./getting-started/admin-settings.md)
  - [自助机显示、待机屏幕与语言](./getting-started/kiosk-display.md)
  - [故障排除与离线行为](./getting-started/troubleshooting.md)
- **[签到流程](./check-in/index.md)** —— 从选择礼拜到打印标签和签离的完整签到流程。
  - [选择礼拜](./check-in/selecting-service.md)
  - [查找成员](./check-in/looking-up-members.md)
  - [扫描电话签到码](./check-in/scanning-codes.md)
  - [核对你的家庭](./check-in/household-review.md)
  - [分配小组](./check-in/group-assignment.md)
  - [添加访客](./check-in/adding-guests.md)
  - [完成签到](./check-in/completing-checkin.md)
  - [签离与儿童安全](./check-in/checking-out.md)

:::tip
B1 Church Checkin 最适合安装在家庭容易触及的、竖向放置的 10 英寸平板（iPad 或 Android）上；应用以竖屏方向运行。你可以从 [Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998)、[Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin) 或 [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/) 获取该应用。
:::

:::info
在使用 B1 Church Checkin 之前，你的教会管理员需要先在 B1 Admin 中配置好礼拜、礼拜时间和小组。详情参见[考勤设置指南](../b1-admin/attendance/setup.md)。登录自助机的账号需要具备 **Checkin** 考勤权限；参见[签到自助机账号](../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)。
:::

如需支持，请发送电子邮件至 [support@churchapps.org](mailto:support@churchapps.org)。
