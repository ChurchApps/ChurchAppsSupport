---
title: "API 密钥、Webhooks 与已连接应用"
sidebar_label: "开发者设置"
description: "使用 B1 Admin 设置中的开发者版块创建有范围限制的 API 密钥，使用 Slack、Discord、Mailchimp 或原始 JSON 连接器设置 Webhooks，检查传送记录，并撤销已连接的应用。"
---

# API 密钥、Webhooks 与已连接应用

<div class="article-intro">

本版块中的每项整合都可以在 B1 Admin 的一个地方开启：**设置**中的**开发者**版块。它的三个标签页让你可以为调用 B1 的工具生成 **API Keys**（API 密钥）、创建将 B1 事件推送到其他工具的 **Webhooks**（网络钩子），并查看已获准访问你教会的 **Connected Apps**（已连接应用）。本页会逐个字段介绍每个标签页；技术性的数据包与签名细节则位于[开发者参考](/docs/developer/api)中。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要 **Edit Church Settings**（编辑教会设置）权限（即[角色与权限](../settings/roles-permissions.md)中的 **Settings** &gt; **Edit** 权限）。开发者版块中的每个标签页及其每项操作都会检查此权限。
- 清楚你要设置的整合：[整合](./index.md)下的各页面会说明它需要 API 密钥、Webhook，还是两者都不需要。

</div>

## 打开开发者版块 {#opening-the-developer-section}

1. 在 B1 Admin 中，打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)（左上角的搜索栏），展开 **Settings**（设置），然后点击 **Settings**。
2. 在 **Configuration**（配置）列表中，点击 **Developer**（开发者）。该版块会打开三个胶囊式标签页：**API Keys**、**Webhooks** 和 **Connected Apps**。

你也可以直接前往：**/settings/developer** 会在 **API Keys** 标签页打开该版块，**/settings/webhooks** 则会在 **Webhooks** 标签页打开它。这两个网址都会重定向到设置页面，并选中开发者版块。

## API 密钥 {#api-keys}

API 密钥允许另一个程序代表你在 B1 中执行操作。你可以将其用于 [Zapier](./zapier.md)、[ChatGPT](./chatgpt.md)、[使用密钥的 Claude](./claude.md)，或你自己的脚本。

**API Keys** 标签页会列出每个密钥的 **Name**（名称）、**Key**（密钥）（以 `cak_` 前缀开头，后接前几个字符和省略号；完整密钥不会再次显示）、**Scopes**（范围）（每个范围一个标签）、**Last Used**（上次使用）和 **Expires**（过期时间）。短横线表示该密钥从未使用过或永不过期。如果尚未创建任何密钥，卡片会显示 *No API keys yet.*（尚无 API 密钥。）

### 创建密钥 {#creating-a-key}

1. 点击 **New API Key**（新建 API 密钥）。
2. 填写表单：
   - **Name**（名称）-- 说明该密钥用途的标签，例如 *Zapier integration*（Zapier 整合）。必填。
   - **Expires**（过期时间）-- 可选的日期，过后该密钥将停止工作。*留空即表示该密钥永不过期。*
   - **Scopes**（范围）-- 至少勾选一项。范围按资源分组（**people**（人员）、**groups**（小组）、**donations**（奉献）、**attendance**（出席）、**forms**（表单）、**content**（内容）、**messaging**（消息）、**roles**（角色）、**settings**（设置）、**workflows**（工作流程））。`write` 范围包含对应的 `read` 范围。参见[选择范围](#choosing-scopes)。
3. 点击 **Save**（保存）。如果缺少名称或未勾选任何范围，你会看到 *Name is required*（必须填写名称）或 *Select at least one scope*（请至少选择一个范围）。
4. **API Key** 对话框会显示完整密钥，并附注 *Copy your API key now — it will not be shown again.*（请立即复制你的 API 密钥 -- 之后将不会再次显示。）点击 **Copy**（复制）（按钮会变为 **Copied**（已复制）），将密钥粘贴到你正在连接的工具中，然后点击 **Close**（关闭）。

:::warning
B1 只保存密钥的哈希值，因此关闭对话框后将无法再次查看它。如果你丢失了密钥，请删除该密钥并创建一个新的。
:::

密钥与创建它的人员绑定。它的权限永远不会超过该人员自己的角色所允许的范围，而范围设置会进一步限缩其权限。如果创建者失去某项权限，他所创建的每个密钥也会同时失去该权限。

### 选择范围 {#choosing-scopes}

| 范围 | 允许密钥... |
|---|---|
| `people:read` / `people:write` | 查看 / 新增和编辑人员及家庭 |
| `groups:read` / `groups:write` | 查看 / 编辑小组及小组成员 |
| `donations:read` / `donations:write` | 查看 / 记录奉献 |
| `attendance:read` / `attendance:write` | 查看 / 记录出席、场次和签到 |
| `forms:write` | 管理表单及其提交内容（没有单独的读取范围） |
| `content:read` / `content:write` | 查看 / 编辑网站内容、报名和直播设置 |
| `messaging:read` / `messaging:write` | 读取消息 / 另可发送短信 |
| `roles:read` / `roles:write` | 查看 / 编辑角色 |
| `settings:read` / `settings:write` | 查看 / 编辑教会设置。Zapier 为**必需**，因为它会替你注册 Webhook |
| `workflows:read` / `workflows:write` | 查看 / 运行和编辑[工作流程](../serving/workflows.md) |

每个密钥只授予其整合所需的范围。仅读取你的通讯录的脚本只需要 `people:read`，而不需要 `settings:write`；在新增人员时触发的 Zap 则需要 `settings:write` 加上 `people:read`。

### 删除密钥 {#deleting-a-key}

点击密钥所在行末尾的删除图标，并确认 *Delete API key "name"? Any integration using it will stop working.*（删除 API 密钥"名称"？使用它的任何整合都将停止工作。）访问权限会立即终止；B1 中的其他内容不会改变。密钥没有编辑表单 -- 若要更改密钥的范围或过期时间，请创建新密钥并删除旧密钥。

## Webhooks {#webhooks}

每当你选定的事件发生时（例如新增人员、收到奉献、提交表单等），Webhook 都会从 B1 推送一条消息。B1 会将其发送到你提供的网址，若使用连接器，则会直接发送到 Slack、Discord 或 Mailchimp。

**Webhooks** 标签页会列出每个 Webhook 的 **Name**（名称）、**URL**（网址）、**Events**（事件）数量以及 **Status**（状态）（**Active**（已启用）或 **Disabled**（已停用））。点击某一行或其编辑图标即可打开它；删除图标会在你确认 *Delete webhook "name"?*（删除 Webhook "名称"？）后将其移除。如果尚未设置任何 Webhook，卡片会显示 *No webhooks yet -- Create a webhook to notify external tools when people, groups, or households change.*（尚无 Webhook -- 创建 Webhook，以便在人员、小组或家庭发生变化时通知外部工具。）

### 创建 Webhook {#creating-a-webhook}

1. 点击 **New Webhook**（新建 Webhook）。
2. 输入 **Name**（名称），例如 *Zapier — new members*（Zapier — 新会员）。必填。
3. 选择 **Connector Type**（连接器类型）。这决定了 B1 会发送什么内容，以及接下来会出现哪些字段：
   - **Standard (raw JSON)**（标准（原始 JSON））-- 向任何 HTTPS 地址发送带签名的 JSON 消息。适用于你自己的服务器，或任何接受传入 Webhook 的自动化工具。请输入 **Payload URL**（数据包网址）。
   - **Slack** -- 向 Slack 频道发布易读的聊天消息。将该频道的传入 Webhook 网址粘贴到 **Payload URL** 中。参见 [Slack 与 Discord](./slack-discord.md)。
   - **Discord** -- 对 Discord 频道的传入 Webhook 网址执行相同操作。
   - **Mailchimp** -- 无需网址。输入你的 **Mailchimp API Key**（*可在 Mailchimp 的 Account &gt; Extras &gt; API keys 中找到。加密存储。*）以及 **Audience ID**（*可在 Mailchimp 的 Audience &gt; Settings &gt; Audience name and defaults 中找到。*）。选择 Mailchimp 还会预先选中它能够同步的人员、小组成员和名单成员事件，并隐藏其余事件。参见 [Mailchimp](./services/mailchimp.md)。
4. 保持 **Active**（已启用）开启。关闭它可保留 Webhook 的设置但停止发送。
5. 在 **Events**（事件）下，勾选该 Webhook 应接收的每个事件（至少一个）。参见[可订阅的事件](#webhook-events)。
6. 点击 **Save**（保存）。B1 会检查表单（*Name is required*（必须填写名称）、*URL is required*（必须填写网址）、*API key is required*（必须填写 API 密钥）、*Audience ID is required*（必须填写 Audience ID）、*Select at least one event*（请至少选择一个事件）），对于 **Payload URL**，还会拒绝不使用 `https`、指向 `localhost` 或私有网络，或无法解析的地址。对于 Mailchimp，B1 会在保存前向 Mailchimp 验证密钥和 Audience。
7. 对于 **Standard**、**Slack** 或 **Discord** Webhook，会出现一次性的 **Signing Secret**（签名密钥）对话框：*Copy your signing secret now — it will not be shown again. Use it to verify the X-B1-Signature header on every delivery.*（请立即复制你的签名密钥 -- 之后将不会再次显示。请用它验证每次传送中的 X-B1-Signature 标头。）点击 **Copy**（复制），将密钥保存到你的整合中，然后点击 **Close**（关闭）。Slack、Discord 和大多数自动化工具会忽略签名，因此只有当你自己的代码需要验证传送内容时，才需要该密钥（参见[验证签名](/docs/developer/api/webhooks#verifying-signatures)）。Mailchimp Webhook 没有密钥。

:::info
当你开启某个 Zap 时，Zapier 会在此处创建自己的 Webhook（名称类似 *Zapier — person.created*），并在你将其关闭时将其删除。你无需手动添加这些 Webhook，但它们会出现在此列表中，你可以像查看其他 Webhook 一样检查它们的传送记录。
:::

### 可订阅的事件 {#webhook-events}

事件按其所描述的记录分组：

| 分组 | 事件 |
|---|---|
| 人员 | `person.created`、`person.updated`、`person.destroyed` |
| 小组 | `group.created`、`group.updated`、`group.destroyed` |
| 小组成员 | `group.member.added`、`group.member.removed`、`group.member.requested`（有人申请加入小组） |
| 家庭 | `household.created`、`household.updated`、`household.destroyed` |
| 奉献 | `donation.created`、`donation.updated`、`donation.completed`（待处理的奉献已结清）、`donation.refunded` |
| 定期奉献 | `subscription.created`、`subscription.cancelled` |
| 出席 | `attendance.recorded`、`attendance.checkout` |
| 场次 | `session.created` |
| 表单 | `form.submission.created` |
| 日历活动 | `event.created`、`event.updated`、`event.destroyed` |
| 报名 | `registration.created`、`registration.cancelled` |
| 已保存的名单 | `list.member.added`、`list.member.removed` |

**Mailchimp** Webhook 只能使用人员、小组成员和名单成员事件。关于每个事件的数据包内容，请参见 [Webhook 开发者参考](/docs/developer/api/webhooks#event-catalog)。

### 测试、密钥与传送记录 {#testing-secrets-and-deliveries}

打开现有的 Webhook，可在事件下方看到两个额外按钮，表单下方还有 **Recent Deliveries**（最近传送）列表：

- **Send Test Event**（发送测试事件）（处理期间按钮显示 **Sending…**（发送中…））-- 为你勾选的第一个事件发送示例数据包，使用该 Webhook 的真实地址、格式和签名，并将结果添加到 **Recent Deliveries** 中，以便你查看回应。对于 **Mailchimp** Webhook，测试会改为向 Mailchimp 验证你的密钥和 Audience（因此不会向你的 Audience 写入虚假订阅者），且不会添加记录行。
- **Regenerate Secret**（重新生成密钥）（Mailchimp 不显示此按钮）-- 确认 *Regenerate the signing secret? The current secret stops working immediately.*（重新生成签名密钥？当前密钥将立即失效。）后，新的 **Signing Secret** 对话框会一次性显示替换密钥。请立即更新你的整合。
- **Recent Deliveries**（最近传送）-- 最近 50 次传送，包含 **Event**（事件）、**Status**（状态）、**Attempts**（尝试次数）、**Response**（回应）（你的端点返回的 HTTP 状态码，或一个短横线）以及 **Date**（日期）。在发送任何内容之前，它会显示 *No deliveries yet.*（尚无传送记录。）点击某一行即可打开 **Delivery Detail**（传送详情），其中显示 B1 发送的确切 **Payload**（数据包）以及收到的 **Response Body**（回应正文）。点击某一行的 **Redeliver**（重新传送），即可将相同的数据包重新排入队列，例如在修复你的端点之后。

传送状态：

| 状态 | 含义 |
|---|---|
| **pending**（待处理） | 已排队；后台工作程序会在约一分钟内发送 |
| **succeeded**（已成功） | 你的端点返回了 2xx 状态 |
| **failed**（失败） | 上次尝试未收到 2xx（或在 10 秒后超时）；B1 将以逐渐拉长的间隔重试，从一分钟到几天不等 |
| **exhausted**（已耗尽） | 所有重试均失败，或在传送发出前 Webhook 已被停用；B1 已放弃此次传送 |

:::warning
连续三次传送耗尽后，Webhook 会自动切换为 **Disabled**（已停用），以免损坏的端点永远持续失败。请修复端点，打开该 Webhook，重新开启 **Active**，然后保存。任何一次成功的传送都会重置失败计数。
:::

### 编辑或删除 Webhook {#editing-or-deleting-a-webhook}

打开该 Webhook，更改任意字段（包括 **Connector Type**（连接器类型）或勾选的事件），然后点击 **Save**（保存）。点击表单上的 **Delete**（删除），或列表中的删除图标，即可将其移除；传送会立即停止。删除 Zapier 创建的 Webhook 会导致该 Zap 失效，直到你将其关闭再重新开启。

## 已连接应用 {#connected-apps}

**Connected Apps**（已连接应用）标签页会列出你使用 B1 账户登录过的应用，例如通过其 B1 连接器连接的 [Claude](./claude.md)。每一行显示 **Application**（应用）名称、你登录时批准的 **Scopes**（范围）、**Authorized**（授权）时间，以及其访问权限的 **Expires**（过期时间）。已过期的连接会自动从列表中消失；在有应用连接之前，该标签页会显示 *No apps have been authorized yet.*（尚未授权任何应用。）

若要切断某个应用的访问，请点击 **Revoke**（撤销）并确认 *Revoke access for "name"?*（撤销"名称"的访问权限？）。该应用将在其下次请求时停止工作；若要再次使用，你需要从该应用再次登录 B1。

:::tip
已连接应用仅列出使用你的账户登录的应用。你为其提供了 **API key**（API 密钥）的应用不会在此列出 -- 请改为在 **API Keys** 标签页中删除其密钥。
:::

## 相关文章 {#related-articles}

- [整合](./index.md) -- 哪些整合需要密钥、Webhook，或两者都不需要
- [Slack 与 Discord](./slack-discord.md) -- 通过 Slack 或 Discord 连接器 Webhook 接收聊天通知
- [Mailchimp](./services/mailchimp.md) -- 通过 Mailchimp 连接器同步 Audience
- [Zapier](./zapier.md) -- 使用 API 密钥并为你注册 Webhook 的自动化平台
- [角色与权限](../settings/roles-permissions.md) -- 授予编辑教会设置权限
- [API 密钥](/docs/developer/api/api-keys)、[Webhooks](/docs/developer/api/webhooks) 和 [已连接应用与 OAuth](/docs/developer/api/connected-apps) -- 这些标签页背后的数据包、标头、签名和 REST 端点的开发者参考
