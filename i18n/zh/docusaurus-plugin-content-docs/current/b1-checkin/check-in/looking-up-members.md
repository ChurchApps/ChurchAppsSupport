---
title: "查询会员"
description: "在 B1 Checkin 登记机上通过输入电话号码末几位或姓氏找到您的家庭，输入时即时查看结果，扫描手机签到代码；如果您是首次到访者，请注册为来宾。"
---

# 查询会员

<div class="article-intro">

选择礼拜后，您会进入会员查询界面——即登记机在不同家庭之间停留的界面。界面会显示 **Welcome! Let's check you in.**（欢迎！让我们为您办理签到。）并附有电话键盘。请按电话号码或姓氏搜索，点击您的姓名，登记机便会加载您的家庭信息。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 在礼拜界面中[选择礼拜](./selecting-service.md)
- 确保您的家庭已由教会管理员[添加到系统中](../../b1-admin/people/adding-people.md)

</div>

## 按电话号码搜索 {#searching-by-phone-number}

查询界面以电话模式打开，屏幕上显示大号键盘。

1. 至少输入家庭中任一成员档案中电话号码的**末 4 位**。数字会显示在键盘上方，并随输入按电话号码格式排列；登记机最多接受 10 位数字。提示 **Your full number works too**（输入完整号码也可以）提醒您，多输入几位也没有问题。
2. 停止输入后片刻，匹配的人员会出现在键盘上方（参见[输入时即时显示结果](#results-as-you-type)）。点击您的姓名即可继续，或点击 **Search**（搜索）查看完整结果页面。

如果您恰好输入 4 位数字，登记机会与档案中电话号码的**末 4 位**进行匹配；如果输入超过 4 位，则与您输入的完整号码匹配。使用退格键可更正数字，使用清除键可重新开始。

## 按姓名搜索 {#searching-by-name}

1. 点击 **Search by name**（按姓名搜索）（键盘左下角的按键）。
2. 在 **Enter last name**（输入姓氏）框中，至少输入姓氏的 **2 个字母**。屏幕会提示：**Please enter at least two letters of the last name.**（请至少输入姓氏的两个字母。）
3. 输入时，匹配的人员会出现在输入框下方。点击您的姓名，或点击 **Search**（搜索）（或键盘上的搜索键）查看完整结果页面。

如需返回键盘，请点击 **Use phone number**（使用电话号码）。

## 输入时即时显示结果 {#results-as-you-type}

您无需点击 **Search**。输入至少 4 位数字或 2 个字母后，停止输入片刻，匹配的人员便会出现在键盘或姓名框下方，并随您继续输入而更新列表。点击列表中的人员即可继续。若尚无匹配，列表会显示 **No Matches Found**（未找到匹配项）；请继续输入或核对号码。

点击 **Search** 则会改为显示完整结果页面，标题为结果数量（例如 **3 results**（3 个结果）），并附有 **Back to keypad**（返回键盘）按钮。每个结果都会显示该人员的**姓名**和**照片**（如果档案中有照片）。

## 选择人员 {#selecting-a-person}

点击某人的行。登记机会加载该人员家庭中的所有成员，并打开[家庭确认界面](./household-review.md)。加载期间，该行会显示加载图标。

如果未找到结果，界面会显示 **No Matches Found**，并提示尝试其他电话号码或姓氏。点击 **Try again**（重试）可清除搜索内容，或点击 **Search by name** / **Use phone number** 切换搜索模式。如果搜索本身失败（通常是因为平板电脑失去了连接），登记机会显示 **Unable to complete search. Please try again.**（无法完成搜索，请重试。）

:::tip
使用电话号码末 4 位进行搜索，是查找您家庭最快的方式。建议会员使用此方法，以获得更快捷的签到体验。
:::

:::warning
每位成人的手机号码必须记录在其人员档案中，电话搜索才能找到他们。如果无法通过电话找到某个家庭，请改用姓氏搜索，或请志愿者帮助您[添加电话号码](../../b1-admin/people/adding-people.md)。首次到访的人员可在启用后使用[注册为来宾](#registering-as-a-guest)。
:::

## 查询界面的其他按钮 {#other-buttons-on-the-lookup-screen}

根据教会和此平板的设置，键盘下方最多可能显示以下三个操作：

- **Scan code**（扫描代码）——供已[在手机上签到](./scanning-codes.md)且需要打印标签的家庭使用。
- **Register as guest**（注册为来宾）——在教会开启了二维码来宾登记功能时显示（见下文）。
- **Check out**（签出）-- 仅在[协助签到站点](../getting-started/admin-settings.md#self-service-and-manned-stations)上显示；会打开[签出流程](./checking-out.md)。签出站点会直接打开签出数字键盘，而不是此界面。
- **Arrival list**（到达名单）-- 仅在协助签到站点上显示；这是为在签到亭离线时到达的家庭保留的一份电话号码后几位的等候名单。参见[断网期间保留等候名单](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage)。

如果登记机在此界面上长时间无人操作，且已配置教会的[待机屏幕](../getting-started/kiosk-display.md#idle-screen)幻灯片，则会开始播放。点击屏幕任意位置即可返回键盘。

## 注册为来宾 {#registering-as-a-guest}

如果您的教会已开启二维码来宾登记功能，键盘下方会出现 **Register as guest**（注册为来宾）链接。首次到访的人员可以使用此功能，在签到前将其家庭添加到教会系统中。

1. 点击 **Register as guest**。随即打开一个窗口，显示二维码以及 **Scan to register as a guest**（扫描二维码以注册为来宾）的提示信息。
2. 选择填写[来宾登记表](../../b1-church/checkin/guest-registration.md)的方式：
   - **On your phone**（在您的手机上）-- 扫描二维码，在手机上填写表格，然后点击 **OK**（确定）关闭窗口。
   - **On the kiosk**（在签到亭上）-- 点击 **Register here**（在此登记），即可在平板上直接打开同一表格。填写完毕后点击 **Register**（登记），再点击 **Done**（完成）（或返回箭头）返回查询界面。当签到亭在网页浏览器中运行时，此按钮显示为 **Show larger QR code**（显示更大的二维码），并会打开全屏二维码供扫描，而不是表格。
3. 登记完成后，通过姓名或电话号码搜索您的家庭，即可办理签到。

:::info
通过 **Register here** 打开的表格会停留在来宾登记页面上 -- 访客无法通过登记机浏览教会网站的其他部分。如果 2 分钟内没有人触碰或在表格中输入内容，登记机会关闭该表格并返回查询界面。每次表格关闭时，其中输入的内容都会被清除，以便下一个家庭从空白表格开始填写。
:::

教会工作人员可在 B1 Admin 中开启此功能并选择表单字段；参见[通过二维码进行来宾登记](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code)。

## 为电话签到打印标签 {#printing-labels-for-a-phone-check-in}

已通过 [B1 Church 自助签到](../../b1-church/checkin/self-checkin.md)在手机上完成签到的家庭，无需自行查询，即可在登记机上打印名牌：点击 **Scan code**（扫描代码），并将手机上的二维码对准摄像头。工作站也可以设置为默认打开扫描器。两种方式均在[扫描手机签到代码](./scanning-codes.md)中说明。

## 下一步 {#next-step}

选中某人后，您将[确认家庭信息](./household-review.md)并管理小组分配。

## 相关文章 {#related-articles}

- [扫描手机签到代码](./scanning-codes.md)
- [确认您的家庭信息](./household-review.md)
- [签出与儿童安全](./checking-out.md)
- [登记机显示、待机屏幕与语言](../getting-started/kiosk-display.md)
