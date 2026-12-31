---
title: "在线奉献设置"
description: "将 Stripe、Kingdom Funding、Paystack 或 PawaPay 连接到 B1 Admin，使会员可以通过您的 B1.church 网站在线奉献，并将奉献记录同步到您的账目中。"
---

# 在线奉献设置

<div class="article-intro">

B1 Admin 与 **Stripe**、**Kingdom Funding**、**Paystack**（适用于非洲的教会）和 **PawaPay**（非洲的移动货币）集成，让您的会员可以通过 B1.church 网站在线奉献。配置完成后，在线捐赠会自动出现在您的奉献记录中，与手动录入的奉献并列，让所有数据都保存在同一个系统中。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 设置您的[奉献基金](funds.md)，以便捐赠者指定其奉献用途
- 在 [stripe.com](https://stripe.com) 创建 Stripe 账户并将其激活（退出测试模式）
- 准备好您的 B1 Admin 登录凭据

</div>

## 设置 Stripe

1. 如果您还没有 Stripe 账户，请在 [stripe.com](https://stripe.com) 创建一个。请务必**激活您的账户**并退出测试模式。
2. 在 Stripe 中，进入 **Developers > API Keys**。
3. 复制您的 **Publishable Key**（可公开密钥）。
4. 登录 [B1 Admin](https://admin.b1.church/)。
5. 进入 **Settings**，打开 **Giving** 分区。
6. 点击 **Giving** 分区上的 **Edit**。
7. 将 **Provider** 设置为 **Stripe**。
8. 将您的可公开密钥粘贴到 **Public Key** 字段中。
9. 返回 Stripe，显示您的 **Secret Key**（私密密钥）（该密钥只能查看一次，因此请务必保存备份）。
10. 将私密密钥粘贴到 **Secret Key** 字段中，然后点击 **Save**。

:::warning
您的 Stripe 私密密钥只会显示一次。请在离开 Stripe 控制台之前将其复制到安全的地方。如果您丢失了它，则需要重新生成一个新密钥。
:::

:::info
每位有权编辑贵教会设置的人，在开通在线奉献或更改其账户时都会收到一封电子邮件。请参阅[奉献设置更改时的电子邮件](giving-settings.md#change-alerts)。
:::

## 选择货币 {#choosing-your-currency}

选择 Stripe 作为提供商后，**API 密钥**旁边会出现一个 **Currency**（货币）下拉菜单。请选择与您 Stripe 账户结算货币一致的货币，以确保奉献被正确扣款。

如果您尚未保存过货币，下拉菜单会默认为您注册教会时所在国家的货币，而不是美元。保存前请确认其与您的 Stripe 账户一致。

如果您的教会不接受在线奉献，请将 **Provider** 保留为 **None**，并仍然选择一种 **Currency** — 此时列表会包含所有货币，并附有说明“The currency your church records gifts in.”（教会记录奉献所使用的货币）。手动批量录入的奉献将以该货币记录，奉献总额也将以该货币显示。

支持的货币包括 USD、EUR、GBP、CAD、AUD、INR、JPY、SGD、HKD、SEK、NOK、DKK、CHF、MXN、BRL 和 PHP。您可以在 [Stripe 控制台](https://dashboard.stripe.com/settings/currencies)中确认或更改您账户的默认货币。

:::info
您在此选择的货币将用于一次性捐赠、定期订阅、手续费计算以及奉献报告。如果您之后更改货币，只有新的捐赠和订阅会使用新货币 — 已有的定期奉献将继续使用其创建时的货币。
:::

:::warning
请确保您的 Stripe 账户已配置为接受您所选的货币。如果您的 Stripe 账户不支持所选货币，捐赠在结账时将会失败。
:::

## Apple Pay 和 Google Pay

使用 Stripe 的教会会在公开奉献页面上自动获得 Apple Pay 和 Google Pay 按钮。当捐赠者选择了基金和金额后，这些按钮会出现在一次性奉献的银行卡字段上方，并且仅当捐赠者的浏览器或设备已设置钱包时才会显示。定期奉献仍然使用银行卡或银行账户字段。

Google Pay 无需设置。Apple Pay 要求您的奉献页面域名已在 Stripe 中注册；B1 会在奉献页面首次在您的域名下加载时完成注册。如果 iPhone 上没有出现 Apple Pay 按钮，请在您的 Stripe 控制台中检查 **Settings > Payment method domains**，并确认您的 `yoursubdomain.b1.church`（或自定义）域名已列出且已通过验证。

## 匿名奉献

在公开奉献页面上，捐赠者可以勾选 **Give anonymously**（匿名奉献）。匿名奉献会在没有关联捐赠者的情况下记录，但仍会计入捐赠者所选的基金，并在您的批次和报告中显示为 **Anonymous**。捐赠者的电子邮件仍为必填项，以便发送收据，但不会创建人员记录。匿名奉献仅限一次性捐赠，且不会出现在任何奉献对账单上。

## 失败的定期奉献 {#failed-recurring-gifts}

当 Stripe 或 Kingdom Funding 上的定期奉献失败（例如银行卡过期、付款被拒或账户余额不足），失败的扣款会出现在 **Donations > Failed Gifts** 下，并附有捐赠者、金额、日期以及网关给出的原因。待捐赠者更新付款方式后，点击 **Retry** 即可再次尝试扣款。

扣款失败时，B1 也会向捐赠者发送电子邮件；如果仍未成功，会在三天和七天后再次发送提醒，邮件中附有在 B1.church 中更新付款方式的链接。有关页面、邮件以及批次页面上的 **Failed events** 面板的详情，请参阅[失败的奉献](failed-gifts.md)。

:::info
如果您的教会是在此功能推出之前设置的 Stripe，请打开 **Settings** > **Giving**，点击编辑，然后点击一次 **Save**。这将刷新 Stripe Webhook，使失败的扣款能够报告给 B1。对于 Kingdom Funding，请检查 Kingdom Funding 控制面板中的 Webhook 是否同时发送失败的交易，而不仅是成功的交易。
:::

## 银行卡争议（Stripe）

如果捐赠者因银行卡奉献向其银行提出争议，并且 Stripe 报告教会**败诉**，B1 会将该奉献标记为 **Refunded**（已退款），与退款的处理方式相同。该奉献随后将从奉献对账单、总额和报告中移除。教会胜诉或以其他方式结束的争议，奉献状态保持不变。

:::info
如果您的教会是在 2026 年 11 月之前设置的 Stripe，请打开 **Settings** > **Giving**，点击编辑，然后点击一次 **Save**。这将刷新 Stripe Webhook，使 B1 能在争议结束时收到通知。
:::

## 定期奉献所使用的付款方式

如果捐赠者的某个有效定期奉献正从某张已保存的银行卡或银行账户中扣款，则该银行卡或账户无法被删除。尝试删除时会显示：“This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one.”（此付款方式正用于定期奉献。请先将奉献转移到其他付款方式，然后再删除此付款方式。）此规则同样适用于管理捐赠者付款方式的工作人员以及会员本人。请先编辑定期奉献，将其改用其他付款方式，或取消该奉献，然后再删除旧的付款方式。

此检查适用于 Stripe、Kingdom Funding 和 Paystack。对于 PayPal，B1 无法查询定期奉献使用的是哪种付款方式，因此删除操作将照常进行。

## 在您的 B1.church 网站上添加奉献页面

1. 前往 [b1.church](https://b1.church/) 并登录。
2. 点击 **Settings** 图标。
3. 点击 **Add Tab**。
4. 选择 **Donation** 作为类型。
5. 为标签页输入名称（例如“Give”），然后点击 **Save**。
6. （可选）更改标签页图标 — 在图标搜索中输入“Giv”，即可找到与奉献相关的图标。

您的奉献页面现已上线。会员可以访问 `yoursubdomain.b1.church/donate`。

## 分享您的奉献链接 {#sharing-your-giving-link}

如需查找您的奉献网址，请前往 **B1 Admin** 并点击 **Settings** 图标，以查看您的子域名。您的奉献链接格式如下：

`https://yoursubdomain.b1.church/donate`

请在您的网站、电子邮件或周报中分享此链接，让会员知道在哪里可以在线奉献。如需将奉献表单放到您自行托管于 B1 之外的网站上，请参阅[在您自己的网站上嵌入 B1](../website/embedding.md)。

您还可以点击 **Donations > Funds** 顶部的 **Giving Page Link**（奉献页面链接），复制此链接或将其下载为二维码（**Download PNG**）。

### 带有预设基金和金额的链接 {#links-with-a-preset-fund-and-amount}

如需将捐赠者直接带到特定基金，请前往 **Donations > Funds**，然后点击该基金上的 **Giving Link**（奉献链接）。您可以选择性地输入金额，然后复制链接。对话框中还会显示同一链接的二维码；点击 **Download PNG** 即可将其保存，用于周报、幻灯片或海报。当捐赠者打开链接或扫描二维码时，奉献页面上的基金和金额已被预先选定。链接格式如下：

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25`

网站构建器中的 **Donate Link** 元素也支持相同的参数。

### 以定期奉献开始的链接 {#links-that-start-on-a-recurring-gift}

**Giving Link** 和 **Giving Page Link** 对话框中都有一个 **Start as a recurring gift**（以定期奉献开始）复选框。勾选后，链接（及其二维码）会添加 `recurring=1` 参数，例如：

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

此时，奉献表单会以 **Recurring**（定期）选项开始，而不是一次性奉献。捐赠者仍然可以看到两个选项，并可以在奉献前切换为一次性奉献。此功能适用于“每月奉献”按钮，或认捐卡上的二维码。

:::info
已登录的会员从 `/donate` 进入后，会被带到其个人的**奉献（Giving）**页面。链接中的基金、金额和定期选项会一并带入，奉献表单会处于可直接填写的状态。
:::

如果某个基金设置了**说明（Description）**（在[基金](funds.md#fund-descriptions-on-the-giving-form)页面中设置），当捐赠者打开该基金的链接时，说明会显示在基金下方。

## 奉献通知

每次收到捐赠时，Stripe 都会发送一封电子邮件通知。如需更改通知邮件地址，请前往 Stripe 控制台，点击右上角的个人头像，选择 **Profile**，然后更新您的电子邮件地址。

## 捐赠者邮件 {#donor-emails}

B1 会以您教会的名义向捐赠者发送自己的邮件，邮件顶部带有您的 **Light Background Logo**，因此您无需为在线奉献单独处理收据：

- **Thank You For Donating**（感谢您的奉献）-- 一次性奉献成功或定期奉献设置完成后，会立即发送到奉献记录中的电子邮件地址。邮件会列出每个 **Fund**（基金）和 **Amount**（金额）；如果捐赠者承担了手续费，邮件还会增加 **Transaction Fee**（手续费）一行和 **Total**（总计）。对于定期奉献，邮件还会显示 **Interval**（间隔）和开始日期，并附有一个“Modify your subscription here!”（在此修改您的订阅！）链接，指向捐赠者在 B1.church 中的奉献页面。匿名捐赠者同样会收到此邮件，因为他们仍需填写电子邮件地址。
- **Your Recurring Donation Needs Attention**（您的定期奉献需要关注）和 **Your Recurring Donation Was Canceled**（您的定期奉献已取消）-- 在定期扣款失败时发送，以及在 Stripe 最终取消该计划时发送。请参阅[失败的奉献](failed-gifts.md#what-the-donor-receives)。

您在批次中手动录入的奉献不会发送电子邮件；如果捐赠者需要，请为其打印[收据](recording-donations.md#printing-a-receipt-for-one-gift)。如果您想用自己的语言感谢捐赠者，请使用带有电子邮件模板的 **Donation · Created** [工作流](../serving/workflows.md#triggers)。

## 手续费选项

捐赠者在奉献表单上始终会看到一个复选框，可选择承担手续费，以便您的教会收到全额款项：“I'll generously add ... to cover the transaction fees so you can keep 100% of my donation.”（我愿意额外支付……以覆盖交易手续费，使您能够保留我奉献的 100%。）如果要将承担手续费设为**必须**而非可选，请前往 **Settings > Giving**，点击编辑，然后打开密钥旁边的 **Transaction Fee** 开关（其帮助文字为“Automatically forces users to cover the transaction fees”，即“自动强制用户承担交易手续费”）。此时表单会显示“Transaction fees of ... are applied.”（已收取……的交易手续费。），并且手续费始终会加入总额。

计算手续费所用的费率位于 **Fees & statements** 下：银行卡使用 **Flat Rate [ Credit Card ]** 和 **Transaction Fee [ Credit Card ]**；以美元计价的 Stripe 银行（ACH）奉献使用 **Flat Rate [ ACH ]**（百分比）和 **Hard limit [ ACH ]**；Kingdom Funding 银行奉献使用 **Flat Rate [ Kingdom Funding ACH ]** 和 **Transaction Fee [ Kingdom Funding ACH ]**（留空时，银行奉献使用银行卡费率）。这些费率默认为您的服务商的标准费率；如果您的协商费率有所不同，请进行修改，然后点击 **Save**。每个字段的说明请参阅[奉献设置参考](giving-settings.md#processing-fee-rates)。

:::tip
完成设置后，请先进行一笔小额测试捐赠，确认一切正常，然后再向会众宣布开通在线奉献。
:::

## 设置 Kingdom Funding

Kingdom Funding 是一家基督教支付处理商，支持信用卡/借记卡以及 ACH 银行转账。如果您的教会已加入 Kingdom Funding，可以将其连接为您的奉献网关。

:::info
Kingdom Funding 集成目前处于测试版。请联系您的 B1 客户代表，为您的教会开通此功能。
:::

1. 在 [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply) 注册或登录。
2. 从 Kingdom Funding 控制面板获取您的 **Tokenization Key**（令牌化密钥）和 **Source Key**（来源密钥）。
3. 在 B1 Admin 中，进入 **Settings**，打开 **Giving** 分区并点击编辑。
4. 将 **Provider** 设置为 **Kingdom Funding**。
5. 将密钥粘贴到 **Tokenization Key** 和 **Source Key** 字段中。
6. 输入 **Webhook Key**（Kingdom Funding 控制面板中的 Webhook 签名密钥），并将提供商下方显示的 Webhook 网址复制到您的 Kingdom Funding 设置中，以便 Kingdom Funding 能够通知 B1 已完成的交易。请同时开启成功和失败的交易事件，以便被拒绝的定期奉献显示在[失败的奉献](failed-gifts.md)中。
7. 点击 **Save**。

连接成功后，会员将在奉献页面上看到银行卡/银行账户切换按钮，并可以通过信用卡或 ACH 转账进行奉献。银行奉献的手续费可能与银行卡奉献不同，请参阅 [Kingdom Funding 银行（ACH）手续费](giving-settings.md#kingdom-funding-ach-fees)。如果某笔奉献在 Kingdom Funding 中显示，但在 B1 中没有显示，请使用[导入缺失的奉献](stripe-import.md)将其导入。

## PayPal 和 Venmo 按钮

新设置中的 **Provider** 列表已不再提供 PayPal。已连接 **PayPal** 的教会，其奉献页面上会在银行卡字段上方显示 **PayPal** 和 **Venmo** 按钮，用于一次性奉献。捐赠者点击其中一个按钮后，会在 PayPal 窗口中完成付款，该奉献会像其他在线捐赠一样被记录。Venmo 仅对位于美国、且 PayPal 认为其设备符合条件的捐赠者显示。定期奉献仍使用银行卡字段。

## 设置 Paystack（非洲）

Stripe 不为加纳、尼日利亚、肯尼亚、南非和科特迪瓦的教会开设账户。[Paystack](https://paystack.com) 则可以，它支持当地银行卡、**移动钱包**（MTN MoMo、Vodafone Cash、AirtelTigo、M-PESA）、银行转账和 USSD — 捐赠者使用您当地的货币（GHS、NGN、KES、ZAR、XOF）付款。

1. 使用您教会的营业登记证书和当地银行账户在 [paystack.com](https://paystack.com) 注册，并完成 Paystack 的激活（正式上线）审核。
2. 在 Paystack 控制台中打开 **Settings → API Keys & Webhooks**，复制 **Public Key**（公开密钥）和 **Secret Key**（私密密钥）（请使用正式密钥，而非测试密钥）。
3. 在 B1 Admin 中，进入 **Settings**，打开 **Giving** 分区并点击编辑。
4. 将 **Provider** 设置为 **Paystack**，粘贴公开密钥和私密密钥，并选择您的 **Currency**。
5. 复制提供商下方显示的 **webhook URL**（Webhook 网址），返回 Paystack 控制台（**Settings → API Keys & Webhooks**），并将其粘贴到 **Webhook URL** 字段中。这样定期奉献和移动钱包付款才能被记录。
6. 保存。

捐赠者会在安全的 Paystack 窗口中完成付款，并可在其中选择银行卡、移动钱包或银行转账。注意事项：

- **定期奉献**需要使用银行卡；移动钱包无法自动再次扣款，因此 Paystack 仅允许一次性移动钱包奉献。
- Paystack 的定期奉献可以在 B1 中取消，但无法暂停或编辑 — 如需更改金额，请取消后重新创建。
- **Processing Fee**（手续费）的默认值反映了 Paystack 对您所用货币的本地银行卡费率；如果您的协商费率有所不同，请进行修改。

## 设置 PawaPay（移动货币）{#pawapay}

[PawaPay](https://pawapay.io) 通过一个账户，在约 20 个非洲国家接受**移动货币**付款，包括 M-Pesa、MTN MoMo、Airtel Money、Orange Money 和 Wave。捐赠人在您的奉献页面输入手机号码，并使用移动货币 PIN 确认奉献。无需银行卡或银行账户。您可以使用哪些网络取决于 PawaPay 为您的账户开通了哪些服务。

1. 在 [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup) 创建账户。您将从其测试后台（沙盒）开始；PawaPay 批准您的教会后，才会开放正式后台。
2. 在 B1 Admin 中，进入 **Settings**，打开 **Giving** 部分并点击编辑。将 **Provider** 设为 **PawaPay**，并复制其下方显示的 **webhook URL**。
3. 在 PawaPay 后台中，打开 **System Configuration → Callback URLs**，将该地址同时粘贴到 **deposits** 和 **refunds**。PawaPay 在允许您创建令牌之前会要求填写此项。
4. 仍在 **System Configuration** 中，打开 **API Tokens**，生成令牌并复制。PawaPay 只会显示一次。
5. 回到 B1 Admin，将其粘贴到 **API Token**，将 **Mode** 设为与令牌来源后台一致（**Test (sandbox)** 或 **Live**），并选择您的 **Currency**。
6. 如果希望捐赠人能够承担手续费，请在 **Fees & Statements** 下输入您的 PawaPay 费率。
7. 储存。B1 会向 PawaPay 验证令牌；如果令牌不被接受，或您的账户无法接收您所选的货币，B1 会告知您。

注意事项：

- **正式上线**需要从正式后台获取新的令牌，并同时在该后台设置回调网址。将 **Mode** 改为 **Live**，然后粘贴新令牌。
- **定期奉献不可用**，因为每笔移动货币付款都必须在捐赠人的手机上确认。
- **一次只能使用一种货币。** 捐赠人只会看到支持您所选货币的网络。
- 某些网络只接受整数金额，并且每个网络都有各自的最小和最大付款金额。奉献表单会告知捐赠人。
- 请在 PawaPay 中保持 **only accept signed requests** 处于关闭状态。B1 不会对其请求进行签名，如果开启，B1 将拒绝储存。
- 在 B1 中发起的**退款**可能需要一段时间。如果 PawaPay 仍在退回款项，待 PawaPay 确认后，奉献将变为 **Refunded**。

## 后续步骤

- 在[奉献设置参考](giving-settings.md)中查找 **Settings > Giving** 中的任何字段
- 如果 Stripe 或 Kingdom Funding 的交易没有自动同步，请使用[导入缺失的奉献](stripe-import.md)将其导入 B1 Admin
- 查看您的[奉献报告](donation-reports.md)，确认在线奉献显示正确
- 生成包含线上和线下奉献的[奉献对账单](giving-statements.md)
