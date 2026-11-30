---
title: "人员记录上的奉献"
description: "在 B1 Admin 中查看捐赠人的完整奉献历史、打印其奉献对账单、导出记录，并从其人员记录管理其定期奉献和已保存的付款方式。"
---

# 人员记录上的奉献

<div class="article-intro">

B1 Admin 中的每份人员记录都设有奉献板块。它会显示该人员（及其家庭）今年的奉献情况，可展开为一份包含所有已记录奉献的完整明细账，并允许工作人员打印对账单、导出历史记录、代捐赠人进行奉献，以及管理捐赠人的定期奉献和已保存的付款方式 -- 全部无需离开该记录。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要 **View Donations**（查看奉献）权限才能在人员记录上看到任何奉献信息。**Log a gift**（记录奉献）还需要 **Edit Donations**（编辑奉献）权限（参见[谁可以看到什么](index.md#who-can-see-what)）。
- 必须先[设置在线奉献](online-giving-setup.md)，**Give**（奉献）、**Recurring**（定期）和 **Payment methods**（付款方式）工具才能使用；历史记录、对账单和 CSV 功能同样适用于现金和支票奉献。

</div>

## 捐款卡片 {#the-donations-card}

在 **People**（人员）中打开某人。其记录上的卡片中有 **Donations**（奉献）卡片。它显示：

- 今年的总额，后面是 "in 2026 · 12 gifts"（2026 年 · 12 笔奉献）。如果该人员与其他人同住一个家庭，总额将涵盖所有家庭成员，并在该行添加 "whole household"（整个家庭）。
- 今年最近奉献的简表（最多五笔），包含 **Date**（日期）、**Fund**（基金）和 **Amount**（金额）。当多位家庭成员都有奉献时，会出现 **Given by**（奉献者）一列，列出奉献者。表格下方的 "showing latest 5"（显示最近 5 笔）会告诉你是否还有更多记录。
- 通往 **Log a gift**（记录奉献）（如果你拥有 **Edit Donations**；参见[从人员记录记录奉献](recording-donations.md#logging-a-gift-from-a-persons-record)）、**All years**（所有年份）和 **2026 statement**（2026 年对账单）的链接。最后一项会在打印视图中打开今年的对账单。

如果家庭中今年无人奉献，卡片会显示 "No gifts recorded in 2026."（2026 年无奉献记录。）（或 "No household gifts recorded in 2026."（2026 年家庭中无奉献记录。））；如果存在较早的奉献，还会显示 "Last gift Mar 3, 2025."（上次奉献：2025 年 3 月 3 日。），以便你区分已停止奉献的捐赠人和从未奉献过的人。

:::info
如果你的教会开启了[奉献隐私](../settings/church-settings.md#giving-privacy)，卡片会显示 "Giving is hidden on person records."（人员记录上的奉献已隐藏。），并改为显示 **Show giving**（显示奉献）链接，而不是金额。点击它即可加载该人员的奉献信息；打开其他记录时，它会再次隐藏。
:::

## 奉献视图 {#the-giving-view}

点击 **All years**（所有年份）即可打开该人员完整的奉献视图。页面顶部的 **Back**（返回）链接会回到记录页面；拥有 **Edit Donations** 权限的人员还可以在其旁边找到 **Log a gift**（记录奉献）。

**Giving**（奉献）明细账显示：

- 所选年份的总额标题，以及一行摘要，例如 "14 gifts in 2026 · $8,450.00 since 2019"（2026 年共 14 笔奉献 · 自 2019 年起共 $8,450.00）-- 第二个数字是该人员档案中的全部奉献。
- 该人员有过奉献的每一年的 **Year**（年份）按钮，以及当前年份和 **All years**。视图默认打开当前年份；若当年没有奉献，则打开最近一个有奉献的年份。如果你的对账年度不从一月开始，按钮将使用对账年度，例如 **2025–2026**（参见[对账年度起始月份](giving-statements.md#statement-year-start-month)）。
- 该年的奉献记录，每个奉献所涉及的每个基金一行，包含 **Batch**（批次）（一个 **View batch**（查看批次）链接，打开记录该奉献的批次）、**Date**（日期）、**Method**（方式，包括支票号码或银行卡后四位）、**Fund**（基金）、**Notes**（备注）和 **Amount**（金额）。发放到不可抵税基金的奉献也会包含在此处，尽管它们不会出现在对账单上。

在总额旁边是操作按钮：

- **Statement**（对账单）-- 打印所选年份的奉献对账单（在 **All years** 下隐藏）。对账单会在带有 **Print**（打印）和 **Close**（关闭）按钮的打印视图中打开，打印后返回记录页面。其版式与[奉献对账单](giving-statements.md#whats-on-a-statement)相同。
- **CSV** -- 下载所显示的奉献记录，文件名为 `2026_donations.csv`（或 `all_donations.csv`），包含 amount、donationDate、fundName、method、methodDetails 和 notes 列。
- **Give**（奉献）-- 代捐赠人进行奉献（仅在已连接奉献服务商时显示）。
- **Recurring**（定期）-- 捐赠人的定期奉献计划。
- **Payment methods**（付款方式）-- 捐赠人已保存的银行卡和银行账户。

后三项各自会取代明细账显示，并带有 **Giving**（奉献）返回链接以便回到明细账。

## 代捐赠人奉献 {#giving-on-a-donors-behalf}

当捐赠人通过电话进行银行卡奉献，或要求你为其存档的银行卡扣款时，请使用 **Give**（奉献）。

1. 点击 **Give**（奉献）。选择 **Make a Donation**（进行奉献）进行一次性奉献，或选择 **Make a Recurring Donation**（设置定期奉献）按计划奉献。
2. 选择一个已保存的付款方式，或选择输入新银行卡。勾选 **Save this card for future donations**（保存此卡用于未来奉献）后，新银行卡会保存在捐赠人的记录中，供下次使用。
3. 对于定期奉献，设置 **Start Date**（开始日期）和 **Frequency**（频率）（**Weekly**（每周）、**Bi-Weekly**（每两周）、**Monthly**（每月）、**Quarterly**（每季度）或 **Annually**（每年））。
4. 在 **Fund**（基金）下，为每个基金输入金额，使用 **Add More**（添加更多）拆分奉献。此处仅提供标记为 **Visible to Donors**（对捐赠人可见）的基金，与奉献页面上的规则相同。
5. 如果捐赠人希望承担处理费用，请勾选标有 "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation."（我愿意额外支付 …… 以支付交易手续费，使你能保留我 100% 的奉献。）的复选框。（如果你的教会强制收取手续费，表单会改为显示 "Transaction fees of ... are applied."（交易手续费为 …… 已计入。）；参见[奉献设置](giving-settings.md#transaction-fee-switch)。）**Total Donation Amount**（奉献总额）会随之更新。
6. 添加任何 **Notes**（备注），然后点击 **Preview Donation**（预览奉献）。预览会列出捐赠人、**Donation Type**（奉献类型）、**Donation Date**（奉献日期）或 **Starting On**（开始于）、**Funds**（基金）、**Donation Method**（奉献方式）、任何 **Transaction Fee**（交易手续费）以及 **Total**（总额）。点击 **Donate**（捐赠）即可为银行卡扣款。

奉献会通过你的服务商扣款，并像其他在线奉献一样记录在该捐赠人名下；捐赠人的电子邮件地址会收到自动感谢邮件（参见[捐赠人电子邮件](online-giving-setup.md#donor-emails)）。

:::warning
代他人奉献需要 **Edit Donations** 权限。没有该权限时，即使你是从其页面打开表单，B1 也会将奉献记录在*你自己的*人员记录下，而非捐赠人的记录下。金额必须至少为你所用货币的 0.50。
:::

## 管理捐赠人的定期奉献 {#managing-a-donors-recurring-gifts}

点击 **Recurring**（定期）即可打开 **Recurring Donations**（定期奉献）。每笔预定的奉献会显示其 **Start Date**（开始日期）、**Amount**（金额）（每个基金及 **Total**（总计））、**Interval**（间隔）（"Every 1 month"（每 1 个月）、"Every 2 weeks"（每 2 周）等），以及 **Payment Method**（付款方式）（银行卡或银行名称及后四位数字；若扣款所用的付款方式已被删除，则显示 "Payment method not found."（未找到付款方式。））。

每行上的图标取决于你的服务商：

- **Edit**（编辑）（铅笔）-- 当捐赠人至少有一个已保存的付款方式时，Stripe 会显示此图标。**Edit Recurring Donation**（编辑定期奉献）表单允许你更改 **Method**（方式）（扣款所用的已保存银行卡或银行账户）和 **Frequency**（频率）。点击 **Save**（保存），或点击 **Delete**（删除）即可在此取消该奉献。金额和基金无法更改；若要更改，请取消该奉献，然后使用 **Give** 设置新的奉献。
- **Pause**（暂停）/ **Resume**（恢复）-- 仅适用于 Stripe。暂停会停止扣款，直到你恢复为止；已暂停的奉献会标记为 **Paused**（已暂停）。两者都会要求你确认。
- **Cancel**（取消）（垃圾桶图标）-- 适用于所有服务商。确认 "Are you sure you want to cancel this recurring donation?"（你确定要取消此定期奉献吗？）后，该计划将在服务商处取消，并从列表中移除。

更改、暂停或取消他人的定期奉献需要 **Edit Donations** 权限。Kingdom Funding 和 Paystack 的计划可以取消，但无法编辑或暂停。若 Stripe 本身因多次扣款失败而取消了某个计划，该计划也会从此列表中消失；参见[失败的定期奉献](failed-gifts.md)。

## 管理捐赠人的付款方式 {#managing-a-donors-payment-methods}

点击 **Payment methods**（付款方式）即可打开 **Payment Methods**（付款方式）列表，其中显示捐赠人已保存的银行卡和银行账户及其后四位数字（若没有则显示 "No saved payment methods."（没有已保存的付款方式。））。只有当你的服务商可以存储付款方式（Stripe、Kingdom Funding 或 Paystack）时，此列表才会出现；使用 PayPal 时，此视图为空。

- 点击 **+** 按钮，选择 **Add Card**（添加银行卡）或 **Add Bank Account**（添加银行账户）（Stripe 和 Kingdom Funding 提供银行账户选项）。在打开的表单中输入详细信息并保存。
- 未经即时验证添加的银行账户，会显示 **Verify Account**（验证账户）链接，直到捐赠人的小额测试打款金额已被输入。
- 点击某个付款方式上的 **Edit**（编辑）（铅笔）即可更新（Stripe），或 **Delete**（删除）它。删除时会要求确认。

添加和编辑控件对拥有 **Edit Settings**（编辑设置）权限的人员（以及查看自己记录的人员）可见；代他人保存或删除付款方式同样需要 **Edit Donations** 权限。

:::info
如果捐赠人的某个有效定期奉献正在使用某张银行卡或银行账户扣款，则该银行卡或银行账户无法被删除。你会看到 "This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one."（此付款方式正被一笔定期奉献使用。请先将该奉献改用其他付款方式，然后再删除此付款方式。）请先更改该定期奉献的 **Method**（方式），或取消该奉献。对于 PayPal，B1 无法进行此查询，因此删除操作会照常进行。
:::

## 相关文章 {#related-articles}

- [记录奉献](recording-donations.md) -- 记录现金、支票和实物奉献，包括从人员记录中点击 **Log a gift**（记录奉献）
- [奉献对账单](giving-statements.md) -- 为每位捐赠人生成的年终对账单，以及对账单的内容
- [失败的定期奉献](failed-gifts.md) -- 网关无法收取的定期扣款
- [在线奉献设置](online-giving-setup.md) -- 连接服务商，让会员可以在线奉献
- [B1.church 中的奉献历史](../../b1-church/giving/donation-history.md) -- 捐赠人在自己的奉献页面上看到的内容
