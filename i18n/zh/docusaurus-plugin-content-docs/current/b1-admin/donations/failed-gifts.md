---
title: "失败的定期奉献"
description: "在 B1 Admin 中查找支付网关无法扣款的定期奉献，重试扣款，跟进捐赠人收到的提醒邮件，并清除失败的网关事件。"
---

# 失败的定期奉献

<div class="article-intro">

当捐赠人的定期奉献无法扣款时——例如银行卡过期、支付被拒或账户余额不足——B1 会将其记录为失败的奉献，而不是悄悄丢弃。**Failed Gifts**（失败的奉献）页面将这些记录集中在一处，方便你重试扣款或跟进捐赠人；在奉献未付款期间，B1 会代表你向捐赠人发送邮件。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 你需要具备 **View Donations**（查看奉献）权限才能打开 **Failed Gifts**，并需要 **Edit Donations**（编辑奉献）权限才能使用 **Retry**（重试）
- 失败的扣款由 Stripe webhook 报告。如果你的教会在此功能推出之前已连接 Stripe，请打开 **Settings**，点击 **Giving**（奉献）的编辑，然后点击一次 **Save**（保存）以刷新 webhook（参见[线上奉献设置](online-giving-setup.md#failed-recurring-gifts)）

</div>

## 奉献如何进入这里 {#how-a-gift-ends-up-here}

每当 Stripe 尝试扣取一笔定期奉献且支付失败时，它都会通知 B1，B1 会为该次尝试保存一笔状态为 **Failed**（失败）的奉献。失败的奉献不会计入批次总额、汇总仪表板、基金总额、活动进度或奉献收据，因此你的报表只统计实际到账的款项。只有 Stripe 会向 B1 报告定期扣款失败；结账时被拒绝的一次性奉献不会生成任何记录。

## 失败的奉献页面 {#the-failed-gifts-page}

打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)，展开 **Donations**，然后点击 **Failed Gifts**（或前往 **/donations/failed**）。页面标题为 **Failed Recurring Gifts**（失败的定期奉献），其副标题会概括列表情况，例如："3 failed · $275 at risk"（3 笔失败 · 275 美元有风险）。如果这些奉献是以其他货币进行的，金额会换算为你教会使用的货币。

每一行会显示：

- **Person**（人员）-- 捐赠人；如果你有权查看人员，则会链接到其人员记录，否则显示 **Anonymous**（匿名）
- **Amount**（金额）-- 以尝试扣款时所用的货币显示
- **Date**（日期）-- 失败尝试的日期
- **Gateway Message**（网关消息）-- 网关给出的原因，例如发卡行的拒付信息。较长的消息会被缩短；将鼠标悬停即可阅读完整文字
- **Retry**（重试）-- 具有 **Edit Donations** 权限的人可见的按钮，当你的网关支持重试时显示（Stripe）

当没有待处理的项目时，页面会显示"No failed recurring gifts."（没有失败的定期奉献。）。

## 重试扣款 {#retrying-a-charge}

当捐赠人解决了问题之后——例如在 B1.church 中更新了银行卡，或你为其添加了新的支付方式（参见[管理捐赠人的支付方式](person-giving.md#managing-a-donors-payment-methods)）——请点击该行上的 **Retry**。B1 会要求 Stripe 重新收取未结清的发票。

- 如果扣款成功，该奉献的状态会变为 **Complete**（已完成），并从此列表中移除，并且会像其他奉献一样计入总额和收据。
- 如果扣款再次被拒，该行会保留，并且页面顶部会出现一条消息："The retry was declined.  Ask the donor to update their payment method."（重试被拒绝。请让捐赠人更新其支付方式。）（或网关自身的错误信息）。

只有状态仍为 **Failed** 的奉献才能重试，并且仅限于支持重试的网关。你无法在此页面更改金额或支付方式；捐赠人的定期奉献本身需要在其人员记录的 **Recurring**（定期）下进行编辑。

## 捐赠人会收到什么 {#what-the-donor-receives}

B1 会使用捐赠人人员记录中的电子邮件地址自动向其发送邮件，因此你通常无需亲自跟进第一次失败：

| 时间 | 邮件 |
|------|-------|
| 扣款失败当天 | "We couldn't process your recurring gift"（我们无法处理您的定期奉献） |
| 3 天后，如果仍未付款 | "Your recurring gift still hasn't gone through"（您的定期奉献仍未成功） |
| 7 天后，如果仍未付款 | "Last reminder about your recurring gift"（关于您定期奉献的最后一次提醒） |

每封邮件的主题均为"Your Recurring Donation Needs Attention"（您的定期奉献需要关注），会注明金额和尝试日期，说明银行或发卡机构拒绝了该笔支付，并附有一个 **Update your payment method**（更新您的支付方式）链接，可打开捐赠人在你的 B1.church 网站上的 **Giving**（奉献）页面。每笔失败的奉献，每条提醒只会发送一次。如果捐赠人档案中没有电子邮件地址，则不会收到任何邮件，因此请查看 **Gateway Message** 并通过其他方式与其联系。

如果 Stripe 在自身重试后放弃，并取消了该定期奉献，捐赠人还会再收到一封邮件"Your Recurring Donation Was Canceled"（您的定期奉献已取消），说明将不再扣款，并邀请其重新设置奉献。你或捐赠人有意取消的定期奉献不会发送任何邮件。

:::tip
**Recurring gift · Created**（定期奉献 · 已创建）[工作流触发器](../serving/workflows.md#triggers)可以在捐赠人设置新的计划时，将其添加到跟进看板中。这是确认在多次失败后取消的奉献是否已被替代的好地方。
:::

## 批次页面上的失败网关事件 {#failed-gateway-events-on-the-batches-page}

除了失败的奉献之外，B1 还会记录支付网关报告的问题事件日志。出现此类事件时，**Donations > Batches**（奉献 > 批次）顶部会出现一个 **Failed events (2)**（失败事件 (2)）按钮；数字表示尚未标记为已解决的事件数量。点击它即可显示或隐藏批次列表下方的 **Failed Donations**（失败的奉献）面板。

每个事件会显示事件类型和日期、相关的 **Person**（人员）（如果你有权查看人员，则会附链接）、**Event**（事件）名称（如果服务商支持，则会链接到你网关控制台中的该事件），以及网关的 **Message**（消息）。处理完某个事件后，点击 **Mark as Resolved**（标记为已解决）；该条目会从红色变为普通文字，并从计数中移除。点击 **Mark as Unresolved**（标记为未解决）可以重新打开它。保存此更改需要 **Edit Donations** 权限。

## 待处理的奉献 {#pending-gifts}

银行（ACH）奉献需要几天才能结算。在 Stripe 等待期间，该奉献会以 **Pending**（待处理）标记出现在其批次中，金额显示为橙色；它已计入批次总额。付款结算后，它会自动变为 **Complete**（已完成），无需你进行任何操作。如果银行拒绝了该笔付款，它会变为失败的奉献，并出现在本页面中。

## 相关文章 {#related-articles}

- [线上奉献设置](online-giving-setup.md)——连接 Stripe 并刷新其 webhook
- [人员记录中的奉献](person-giving.md)——更改捐赠人的定期奉献或支付方式
- [奉献批次](batches.md)——**Failed events** 面板所在的位置
- [登记奉献](recording-donations.md#gift-statuses)——奉献上的 **Pending**、**Refunded** 和 **Failed** 的含义
