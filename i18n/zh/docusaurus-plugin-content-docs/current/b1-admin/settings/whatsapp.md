---
title: "WhatsApp 短信"
description: "通过 WhatsApp 发送 B1 短信：连接教会自己的号码，获取 Meta 批准的消息模板，并了解发送方式与短信的区别。"
---

# WhatsApp 短信

<div class="article-intro">

如果您的会员使用 WhatsApp 而非短信，您可以选择 WhatsApp 作为教会的短信服务商。随后，群发和个人短信、提醒、服事请求、工作流短信以及签到消息都将通过教会自己的 WhatsApp 号码发出。设置工作一部分在 B1 Admin 中完成，另一部分在 WhatsApp 的所有者 Meta 公司的网站上完成。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 一个可接收短信或语音电话的教会电话号码，且该号码**未在 WhatsApp 上使用**。若某号码已在 WhatsApp 上注册，必须先在 WhatsApp 中将其删除，并且在连接到 B1 期间，该号码无法在 WhatsApp 或 WhatsApp Business 应用中使用。
- 负责设置的人员所持有的 Facebook 账户
- 用于支付 Meta 消息费用的银行卡
- 教会隐私政策的网址，发布应用时 Meta 会要求提供
- 一名可以编辑教会设置并发送短信的 B1 Admin 用户
- 您将发送消息的对象的同意（参见[获得许可](#getting-permission)）

</div>

## WhatsApp 与短信的区别 {#how-whatsapp-differs-from-sms}

- **Meta 先审核措辞。** B1 发送的每条 WhatsApp 消息都使用**模板**，即经 Meta 审核的措辞。模板可以包含空白处，每次发送时由您填写。B1 提供两个可提交的通用模板，因此您无需自行撰写即可开始使用。
- **Meta 直接向教会收费。** 价格取决于消息类型和收件人所在的国家。营销类消息（包括通用公告）通常比提醒等实用类消息的费用更高。参见 [Meta 的定价](https://business.whatsapp.com/products/platform-pricing)。
- **新账户有每日限制。** 在任意 24 小时内，您最多可以先与 250 位不同的人员发起消息。与 Meta 完成组织验证是将限额提高到 2,000 的方法之一。
- **不保证送达。** Meta 可能会限制某人接收营销消息的数量，并且不会向美国号码投递这些消息。
- **消息较短。** 您自行撰写的消息最多可包含 900 个字符，其中的换行会被移除。

## 设置您的 Meta 账户 {#set-up-your-meta-account}

操作时请保持一个私人笔记打开。您需要为 B1 收集三个值：**access token**（访问令牌）、**WhatsApp Business Account ID**（WhatsApp Business 账户 ID）和 **phone number ID**（电话号码 ID）。

:::info
Meta 经常更改其界面，因此某个按钮的名称可能与此处所示略有不同。Meta 自己的[入门指南](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started)提供了最新步骤。
:::

### 1. 创建 Meta 应用 {#create-a-meta-app}

1. 前往 [Meta App Dashboard](https://developers.facebook.com/apps/)，登录后点击 **Create App**。
2. 输入名称（例如教会名称）和联系电子邮件。
3. 选择 **Connect with customers through WhatsApp**，然后点击 **Next**。
4. 选择教会的业务组合（Business Portfolio），若尚无则新建一个。
5. 完成其余页面，然后点击 **Create app**。
6. 点击 **Start using the API**。在 **API Setup** 中，选择您的账户，或点击 **Create a WhatsApp Business account**。
7. 复制该账户的 ID。这就是您的 **WhatsApp Business Account ID**。Meta 在部分页面上将其称为 **Messaging account ID**。

### 2. 添加您的电话号码 {#add-your-phone-number}

1. 在 **API Setup** 中，添加教会的电话号码。Meta 也会提供一个测试号码，但请勿在 B1 中使用该号码。
2. 输入教会名称作为显示名称。这是人们在 WhatsApp 中看到的名称。
3. 输入 Meta 通过短信或语音电话发送到该号码的验证码。
4. 在 **From** 列表中选择您的号码，并复制其 **Phone number ID**。这是一个较长的 ID，而非电话号码本身。
5. 在 [WhatsApp Manager](https://business.facebook.com/wa/manage/home/) 中，为该账户添加付款方式。

### 3. 创建永久访问令牌 {#create-a-permanent-access-token}

**API Setup** 提供的令牌仅供测试，且很快就会失效。请改为创建永久令牌：

1. 打开 [Meta Business Settings](https://business.facebook.com/settings/)，点击 **System users**。
2. 点击 **Add**，输入如 *B1* 的名称，并选择 **Admin** 角色。
3. 选择新建的系统用户，然后点击 **Assign assets**。
4. 选择您的应用并开启 **Manage app**。然后选择您的 WhatsApp 账户并开启完全控制权限。若 Meta 将 WhatsApp 账户和 Messaging 账户分开列出，请对两者都进行此设置。
5. 点击 **Assign assets**。更改可能需要几分钟才会出现。
6. 点击 **Generate token**，选择您的应用，并选择令牌永不过期的选项。
7. 选择 **whatsapp_business_messaging** 和 **whatsapp_business_management** 权限。
8. 点击 **Generate token**，并复制该令牌。

:::warning
任何持有此令牌的人都可以发送由您的教会付费的消息。请勿通过电子邮件发送或在聊天中分享。
:::

## 在 B1 Admin 中连接 WhatsApp {#connect-whatsapp-in-b1-admin}

1. 在 **Settings** 页面，点击左侧列表中的 **Texting**，然后点击 **Texting** 部分中的 **Edit**。
2. 将 **Provider** 设为 **WhatsApp**。
3. 输入您的 **Access Token**、**WhatsApp Business Account ID** 和 **Phone Number ID**。
4. 点击 **Save**。

储存会替换您之前的短信服务商。若日后改回原服务商，您需要重新输入其密钥。

### 注册您的号码 {#register-the-number}

在您的号码通过 Meta 注册之前，Meta 不会从该号码发送消息。请先按照[添加您的电话号码](#add-your-phone-number)中的说明，在 Meta 处添加并验证该号码。

1. 储存 WhatsApp 详细信息后，再次点击 **Edit** 打开 **Texting** 部分。找到 **WhatsApp number**，其中显示您的号码、显示名称，以及其为 **Connected**（已连接）还是 **Not connected**（未连接）。
2. 若显示 **Not connected**，请输入 **6-digit PIN**（6 位数 PIN）。若该号码已设有两步验证 PIN，请输入该 PIN。否则，请选择一个新的 PIN，它将成为该号码的 PIN。
3. 点击 **Register number**。成功后，您会看到 *The number is registered with Meta.*（该号码已在 Meta 注册。）

B1 不会储存该 PIN，因此请与教会的其他密码一同妥善保管。

若 Meta 日后为该号码批准了新的显示名称，请点击 **Register again**（重新注册），让新名称生效。除此之外无需再次操作。

:::warning
在 10 次注册尝试后，Meta 会将该号码封锁 72 小时。若出现错误，请先阅读错误信息，再重试。
:::

### 连接回复与投递结果 {#connect-replies}

此设置可让 B1 记录 STOP 回复，并标记无法送达的消息。在向会员发送消息之前，教会需要完成此项设置。

1. 在 B1 Admin 中返回 **Texting** 部分。若该部分已折叠，请点击 **Edit**。复制两个只读字段：**Inbound (STOP) webhook URL** 和 **Webhook verify token**。
2. 在 [Meta App Dashboard](https://developers.facebook.com/apps/) 中打开您的应用。前往 **Use cases**，点击 WhatsApp 用例旁边的 **Customize**，然后打开 **Configuration**。
3. 将入站网址粘贴到 **Callback URL**，将验证令牌粘贴到 **Verify token**，然后点击 **Verify and save**。
4. 在 webhook 字段列表中，订阅 **messages**。
5. 点击应用菜单中的 **Publish**，并完成 Meta 要求的内容，例如应用图标和隐私政策网址。在应用发布之前，Meta 可能只会向 B1 发送测试事件，而真正的 STOP 回复将会丢失。

您还需要按下文所述，从 B1 Admin 提交至少一个通用模板。该步骤会告知 Meta 将您账户的回复发送至您的应用。

## 获取模板批准 {#get-your-templates-approved}

WhatsApp 储存后，**Texting** 部分会出现 **Message templates**（消息模板）区域。其中包含两个通用模板：

| 模板 | 用途 | Meta 类别 |
|---|---|---|
| **Reminder** | 活动、服事和任务提醒、志愿者请求以及签到消息 | Utility |
| **General announcement** | 工作人员自行撰写的任何内容，包括小组短信和工作流短信 | Marketing |

1. 选择**语言**：English、Français、Português 或 Kiswahili。
2. 在每个模板下，点击 **Submit to Meta**。系统会自动将教会名称加入措辞中。
3. 稍后可重新打开该部分以查看状态：**In review**（审核中）、**Approved**（已批准）或 **Rejected**（已拒绝）。审核可能需要长达 24 小时。

例如，英文提醒模板的内容如下：

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

请以会员中大多数人阅读的一种语言提交每个通用模板。B1 不会为每位人员选择语言。无论使用哪种语言，回复的词语都是 STOP。

若只有 **General announcement** 获得批准，提醒也将使用它发出。反之则不成立：在 **General announcement** 获得批准之前，工作人员只能发送教会自行撰写的模板。

:::info
Meta 决定最终类别，并可拒绝某个模板，或日后更改其类别。若某模板被拒绝，原因会显示在该模板下方。
:::

### 撰写您自己的模板 {#writing-your-own-templates}

对于经常发送的消息，例如欢迎访客的消息，请在 [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/) 中撰写模板。相较于通用公告，具体的措辞更便于 Meta 审核，并且能保留其换行。

- 使用双花括号标记每个空白处，例如 `{{first_name}}` 或 `{{1}}`，且每个空白处只能使用一次。
- 措辞应置于第一个空白处之前及最后一个空白处之后。Meta 不接受以空白处开头或结尾的模板。
- 将空白处保留在消息正文中。B1 无法使用顶部带有图片、视频或文件的模板，也无法使用页眉或按钮中带有空白处的模板。

已批准的模板会显示在 **Texting** 部分的 **Your own templates**（您自己的模板）下，以及短信窗口中。

## 发送测试消息 {#send-a-test-message}

在向会员发送消息之前，请先用您自己的号码试发：

1. 在 B1 Admin 中打开您自己的记录，并确认您的手机号码正确无误。
2. 点击 **Send text message**，撰写一条简短消息，然后点击 **Send**。
3. 消息到达 WhatsApp 后，回复 **STOP**。片刻之后，B1 应显示您已退出接收短信。
4. 回复 **START** 以重新接收消息。

若消息已到达但 STOP 没有效果，请重新检查[连接回复与投递结果](#connect-replies)中的设置。

## 发送消息 {#sending-messages}

**Text** 按钮的使用位置与[其他短信服务商](./church-settings.md#texting)相同。在 Text 窗口中：

- **若要使用您自己的模板之一**，请在 **WhatsApp template** 下选择该模板，并填写每个 **Blank**（空白处）。完成后的消息会显示在空白处下方。点击如 **First Name** 之类的标签，即可将合并字段放入空白处。
- **若要自行撰写消息**，请保持选中 **Write your own message**（撰写您自己的消息）。该消息将置于 **General announcement** 模板内发出，为一行文本，最多 900 个字符。

[工作流短信](../serving/workflows.md#sending-a-text)没有模板列表。若完成后的文本（除空白处外）与您已批准的某个模板逐字相同，B1 将使用该模板。否则，它会使用 **General announcement**。提醒和签到消息的处理方式相同，但使用的是 **Reminder**。

除 STOP 和 START 以外的回复不会在 B1 中显示。

:::warning
紧急情况下，请勿仅依赖 WhatsApp 联系家长。消息可能延迟，或根本无法送达，因此请务必准备第二种联系方式。
:::

### 电话号码 {#phone-numbers}

最好在保存号码时包含国家代码，例如 +234 803 123 4567。若号码没有国家代码，B1 会使用您教会 WhatsApp 号码所在的国家。对于拥有尼日利亚号码的教会，0803 123 4567 将变为 +234 803 123 4567。

## 获得许可 {#getting-permission}

Meta 要求在您发送消息之前，人员须先表示同意。该人员必须向您提供其手机号码，并确认希望接收教会的消息，且在其表示同意时，教会名称须清晰可见。纸质表格或您网站上的表单均可。请保留同意者的记录，并遵守您所在国家的隐私法律。

会员可自行在其[通知偏好设置](../../b1-church/getting-started/notification-preferences.md)中开启 **WhatsApp messages**（WhatsApp 消息）提醒。

任何人都可以回复 **STOP** 以退出。例外情况是将手机号码隐藏在 WhatsApp 用户名之后的人员。B1 无法识别是谁发送了该 STOP，因此若有人告诉您他们仍在接收消息，请在 B1 Admin 中从其记录中删除该手机号码。

## 故障排除 {#troubleshooting}

- **"Your templates could not be loaded"** -- 访问令牌或 WhatsApp Business Account ID 有误，或令牌缺少 **whatsapp_business_management** 权限。请检查您是否误将电话号码 ID 填入了错误的框中。
- **Meta can't verify the callback URL** -- 请从 B1 Admin 重新复制 **Inbound (STOP) webhook URL** 和 **Webhook verify token**。两者必须完全一致。
- **"The template was submitted, but Meta did not connect replies"** -- 您的模板没有问题，但 STOP 回复不会到达 B1。请检查系统用户是否对应用和 WhatsApp 账户均拥有完全控制权限。然后如有需要，请以另一种语言重新提交通用模板。
- **"Meta has not approved any of your WhatsApp templates yet"** -- 请提交通用模板，或等待 Meta 完成审核。
- **"No approved WhatsApp template fits this message"** -- **General announcement** 尚未获得批准，且该消息与您自己的任何模板都不匹配。
- **"Your number could not be loaded"** -- 请检查访问令牌和 **Phone Number ID**。
- **注册失败，错误代码 133005** -- PIN 有误。若您忘记了 PIN，请在 WhatsApp Manager 中打开该号码的设置，并在 **Two-step verification**（两步验证）下进行更改。
- **注册失败，错误代码 133016** -- 尝试次数过多。请等待 72 小时后再试。
- **所有消息都失败** -- 请检查该号码是否显示为 [**Connected**](#register-the-number)，账户是否已设置付款方式，以及 B1 中的 **Phone Number ID** 是否为您自己的号码，而非 Meta 的测试号码。
- **部分消息失败** -- 该人员在该号码上可能未使用 WhatsApp，您可能已达到每日限额，或 Meta 可能已暂缓一条营销消息。

## 相关文章 {#related-articles}

- [教会设置：短信](./church-settings.md#texting) -- 其他短信服务商
- [群发短信给小组成员](../groups/group-members.md#texting-group-members) -- 向整个小组发送消息
- [活动提醒](../calendars/event-reminders.md) -- 提醒人们即将举行的活动
- [通知偏好设置](../../b1-church/getting-started/notification-preferences.md) -- 会员可以控制的内容
