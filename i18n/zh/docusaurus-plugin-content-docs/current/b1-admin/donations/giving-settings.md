---
title: "奉献设置参考"
description: "逐项说明 B1 Admin 中“设置 > 奉献”版块的每个字段：付款服务商与密钥、交易手续费开关、货币、处理费率、证明选项以及奉献隐私。"
---

# 奉献设置参考

<div class="article-intro">

教会的所有奉献配置都位于**设置**中的同一个版块。本页将逐项介绍**设置 > 奉献**以及相关的**奉献隐私**版块中的每个字段，说明各自的作用，并指引您前往深入介绍的文章。在修改之前若不确定某项设置会带来什么变化，请参阅本页。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 您需要**奉献**下的**编辑设置**权限。没有该权限，设置页面上不会显示**奉献**版块
- 若要连接支付网关，请准备好服务商的 API 密钥（参见[在线奉献设置](online-giving-setup.md)）

</div>

## 打开此版块

打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)，点击**设置**，然后点击左侧列表中的**奉献**（奉献证明页面上的**证明格式**按钮也会带您到这里）。只读视图会显示您的服务商与货币，例如"Stripe · USD"。点击**编辑**即可更改任何内容。以下每个字段都会在您点击**保存**时一并储存，点击**取消**则会放弃更改。

## 奉献设置更改时的电子邮件 {#change-alerts}

当更改可能影响奉献去向时，B1 会向所有有权编辑贵教会设置的人发送电子邮件。该邮件标题为 "Your online giving settings changed"（你的在线奉献设置已更改），说明是谁做的更改以及更改了什么：设置或删除了奉献功能、新的服务商、新的账户密钥、不同的模式，或其他服务商设置。邮件中从不包含密钥。仅更改手续费或货币，或未做任何更改就保存，不会发送邮件。

如果你收到此邮件但并未预期，请查看**奉献**板块，并询问邮件中提到的人。

## 付款网关

### 服务商

负责处理您线上奉献的公司：**None**（无）、**Stripe**、**Kingdom Funding**、**Paystack** 或 **PawaPay**（移动货币）。**PayPal** 只有在您的教会先前已连接时才会显示；新设置不再提供。选择服务商后，会显示该服务商的设置说明（附有其后台链接），以及下方的关键字段。

选择 **None** 即可关闭线上奉献。B1 会移除已储存的网关（包括密钥），公开的奉献页面也将停止接受奉献。您已记录的奉献不会受影响，而您仍可为手动输入的奉献选择**货币**。

### 关键字段

字段取决于服务商：

| 服务商 | 字段 |
|----------|--------|
| Stripe | **Public Key**（公开密钥）、**Secret Key**（私密密钥） |
| Kingdom Funding | **Tokenization Key**（令牌化密钥）、**Source Key**（来源密钥）、**Webhook Key**（Webhook 密钥） |
| Paystack | **Public Key**、**Secret Key** |
| PawaPay | **Mode**（**Live** 或 **Test (sandbox)**）、**API Token** |
| PayPal（既有教会） | **Client ID**、**Client Secret**（客户端密钥） |

储存后，私密字段不会再次显示，会以 `********` 表示。若要保留已储存的值，请将私密字段留空；若要替换，请贴上新的密钥。首次选择服务商时，以及每当您从一个服务商切换到另一个时，都必须填写私密密钥；否则 B1 会拒绝储存，并显示"储存前请输入此服务商的私密密钥。"

对于 Kingdom Funding、Paystack 和 PawaPay，服务商说明下方会显示 **webhook 网址**，并附有复制按钮；请将其贴到服务商的后台，以便 B1 得知已完成的付款与定期付款。若缺少 Kingdom Funding 的 **Webhook Key**，则会出现警告，提示付款更新已被拒绝：请输入该密钥并储存，然后使用 **Import Missing Gifts**（导入缺失的奉献）导入 B1 未获通知的任何奉献。Stripe 不需要手动设置 webhook：您储存设置时，B1 会自行向 Stripe 注册其 webhook，这也是为什么重新储存会更新 Stripe 所发送的事件（参见[失败的奉献](failed-gifts.md)）。

### 交易手续费开关 {#transaction-fee-switch}

**Transaction Fee**（交易手续费）开关（其说明图标写着"自动强制用户支付交易手续费"）控制支付处理费是由奉献者自行选择，还是必须支付：

- **关闭**（默认）——奉献表单会显示一个复选框："I'll generously add ... to cover the transaction fees so you can keep 100% of my donation."（我愿意额外支付……以支付交易手续费，让您能保留我奉献的 100%。）由奉献者决定是否勾选。
- **开启**——手续费一律加收。表单会显示"Transaction fees of ... are applied."（将收取交易手续费……），不会有复选框，且**奉献总额**会包含手续费。

无论哪种情况，手续费都是根据[费用与证明](#fees-and-statements)下的费率计算的，奉献会以奉献者所选的基金金额记录，而额外的费用会在奉献者的感谢电子邮件中显示为**Transaction Fee**。B1 本身不收取任何费用。

### 货币

您的教会奉献与记录所用的货币。选择了服务商后，列表会包含该服务商支持的货币，并附注提醒您在服务商后台启用相同的货币。选择 **None** 时，会列出所有货币，并附注"您的教会记录奉献所用的货币。"请参阅[选择您的货币](online-giving-setup.md#choosing-your-currency)与[多币种支持](multi-currency.md)。

## 费用与证明 {#fees-and-statements}

### 处理费率 {#processing-fee-rates}

这些费率用于计算向奉献者显示的费用（也用于收费的活动报名）。显示的字段取决于服务商：

| 服务商 | 字段 | 起始值 |
|----------|--------|-----------------|
| Stripe | **Flat Rate [ Credit Card ]**（固定费率 [信用卡]）、**Transaction Fee [ Credit Card ]**（交易手续费 [信用卡]）（百分比） | 您货币的 Stripe 标准费率，例如 USD 的 0.30 与 2.9 |
| Stripe，仅限 USD | **Flat Rate [ ACH ]**（固定费率 [ACH]）（百分比）、**Hard limit [ ACH ]**（[ACH] 上限）（金额） | 0.8 与 5 |
| PayPal | **Flat Rate [ PayPal ]**、**Transaction Fee [ PayPal ]** | 0.30 与 2.9 |
| Kingdom Funding | **Flat Rate [ Kingdom Funding ]**、**Transaction Fee [ Kingdom Funding ]** | 0.30 与 2.9 |
| PawaPay | **Flat Rate [ Mobile Money ]**, **Transaction Fee [ Mobile Money ]** | 空（在您输入费率之前不提供任何费用） |
| Kingdom Funding，银行奉献 | **Flat Rate [ Kingdom Funding ACH ]**、**Transaction Fee [ Kingdom Funding ACH ]** | 留空（银行奉献使用 Kingdom Funding 的银行卡费率） |

信用卡手续费的计算方式，是让您的教会在处理商抽成后能收到完整的奉献金额：`(gift + flat rate) / (1 − percent) − gift`。以 100.00 的信用卡奉献、费率为 0.30 及 2.9% 为例，奉献者需支付 3.30。Stripe ACH 手续费依据 ACH 百分比以相同方式计算（不含固定金额），然后以**上限**为限：100.00 的银行奉献、费率为 0.8% 时，需支付 0.81。如果您已与服务商协商费率，请在此输入，以使您向奉献者收取的金额与您实际被收取的费用一致。清空字段即可恢复默认值。

### Kingdom Funding 银行（ACH）手续费 {#kingdom-funding-ach-fees}

使用 Kingdom Funding 时，银行卡奉献使用 **Flat Rate [ Kingdom Funding ]** 和 **Transaction Fee [ Kingdom Funding ]**，银行账户（ACH）奉献使用 **Flat Rate [ Kingdom Funding ACH ]** 和 **Transaction Fee [ Kingdom Funding ACH ]**。字段下方的帮助文字概括为：“留空 ACH 字段则收取银行卡手续费，或输入 0 表示不收取手续费。”

- **留空**（默认）-- 银行手续费的该部分使用银行卡数值，并以灰色显示在空字段中。每个 ACH 字段各自回退，因此您可以只设置百分比，同时保留银行卡的固定费率。
- **0** -- 该部分不收取手续费。在两个 ACH 字段中都输入 0，即表示银行奉献不收取任何手续费。
- **任何其他值** -- 用于银行奉献，代替银行卡数值。

银行手续费与银行卡手续费采用相同的计算公式，使教会能收到完整的奉献金额。例如，**Transaction Fee [ Kingdom Funding ACH ]** 设为 3、**Flat Rate [ Kingdom Funding ACH ]** 设为 0 时，100.00 的银行奉献需支付 3.09。在奉献表单上，手续费会随奉献者选择 **Card** 或 **Bank (ACH)** 而变化，并在切换时重新计算。

:::info
更改**货币**时，只有在您从未储存过自己的数值时，信用卡手续费字段才会重新填入该货币的服务商标准费率。您已储存的费率会被保留。
:::

### 证明字段 {#statement-fields}

版块的其余部分控制印制的奉献证明，以及成员能在自己的奉献记录中看到哪些内容：

- **Statement Format**（证明格式）——**Standard**（标准）、**Canada - CRA official receipt**（加拿大 - CRA 官方收据）、**Australia**（澳大利亚）或 **New Zealand**（新西兰）。请参阅[加拿大、澳大利亚与新西兰的收据格式](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand)。
- **Tax ID**（税号，在上述格式中分别标示为 **CRA Registration Number**、**ABN** 或 **NZ Charity Registration Number**）与 **Organization Address**（机构地址）——请参阅[税号与机构地址](giving-statements.md#tax-id-and-organization-address)。
- **Authorized Signatory Name**（授权签署人姓名），以及加拿大专用的 **City of Issue**（签发城市）——仅在国家格式中显示。
- **Member Giving History**（成员奉献记录）——**All years**（所有年份）、**Through 2025**（至 2025 年，或其他年份）或 **Hidden**（隐藏）。请参阅[成员在 B1.church 中看到的内容](giving-statements.md#what-members-see-in-b1church)。
- **Statement Year Starts In**（证明年度起始月份）——您的证明年度的第一个月；除非您的税务年度不同，否则为**一月**。请参阅[证明年度起始月份](giving-statements.md#statement-year-start-month)。
- **Tax Disclaimer**（税务声明）——以您自己的措辞取代"未提供任何商品或服务"的句子。请参阅[税务声明](giving-statements.md#tax-disclaimer)。
- **Giving Note**（奉献备注）——印在证明底部，并显示在成员的奉献页面上，例如您的退款政策。

## 奉献隐私

**奉献隐私**是设置列表中的独立版块，位于**奉献**正下方。它只有一个开关，**Hide giving on person records until clicked**（在点击前隐藏人员记录中的奉献），可使金额在具有奉献权限的人点击**Show giving**（显示奉献）之前，都不显示在人员记录上。该版块的摘要行会显示**Shown**（显示）或**Hidden until clicked**（点击前隐藏）。操作说明请参阅[奉献隐私](../settings/church-settings.md#giving-privacy)，两种情况下卡片的样子请参阅[人员记录中的奉献](person-giving.md)。

## 相关文章

- [在线奉献设置](online-giving-setup.md)——逐步连接服务商
- [奉献证明](giving-statements.md)——深入了解证明设置
- [多币种支持](multi-currency.md)——货币设置如何影响总额
- [教会设置](../settings/church-settings.md)——设置页面的其他内容
