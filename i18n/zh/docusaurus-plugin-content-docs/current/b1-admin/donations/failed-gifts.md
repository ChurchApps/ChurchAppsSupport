---
title: "失败的奉献"
description: "在 B1 Admin 中查找定期及一次性银行奉献中支付网关未能收取的部分，重试扣款，了解捐赠者收到的提醒邮件，并清除失败的网关事件。"
---

# 失败的奉献

<div class="article-intro">

当捐赠者的定期奉献无法扣款，或一次性银行奉献被退回时 —— 例如银行卡过期、付款被拒绝或账户余额不足 —— B1 会将其记录为失败的奉献，而不是悄无声息地忽略。**Failed Gifts**（失败的奉献）页面会将这些记录集中显示，方便您重试扣款或跟进捐赠者；在奉献未付款期间，B1 会代表您向捐赠者发送邮件。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 您需要 **View Donations** 权限才能打开 **Failed Gifts**，需要 **Edit Donations** 权限才能使用 **Retry**（重试）
- 失败的扣款由您的网关 Webhook（Stripe 或 Kingdom Funding）报告。如果您的教会是在此功能推出之前连接的 Stripe，请打开 **Settings**，点击 **Giving** 上的编辑，然后点击一次 **Save** 以刷新 Webhook。对于 Kingdom Funding，请确保 Kingdom Funding 控制面板中的 Webhook 同时发送失败和成功的交易（请参阅[在线奉献设置](online-giving-setup.md#failed-recurring-gifts)）

</div>

## 奉献如何出现在这里

每当 Stripe 或 Kingdom Funding 尝试收取定期奉献而付款失败时，它都会通知 B1，B1 则会为该次尝试保存一笔状态为 **Failed**（失败）的奉献。失败的奉献不会计入批次总额、汇总仪表板、基金总额、活动进度或奉献对账单，因此您的报告只统计实际到账的款项。只有 Stripe 和 Kingdom Funding 会向 B1 报告失败的定期扣款。如果银行在结账后拒绝一笔一次性银行奉献，它也会列在此处；在结账时即被拒绝的一次性奉献永远不会生成记录。在 Kingdom Funding 中，只有当 B1 能够识别失败扣款所对应的捐赠者已保存的付款方式时，才会记录该失败扣款，因为没有捐赠者，就无法向其发送邮件，也无法重试。

## 失败的奉献页面

打开[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)，展开 **Donations**，然后点击 **Failed Gifts**（或前往 **/donations/failed**）。页面标题下方的副标题概括了列表内容，例如"3 failed · $275 at risk"（3 笔失败 · 275 美元有风险）。如果这些奉献是以其他货币进行的，则金额会换算为您教会的货币。

每一行显示以下内容：

- **Person**（人员）-- 捐赠者；如果您有权查看人员信息，则会链接到其记录，否则显示 **Anonymous**（匿名）
- **Amount**（金额）-- 以奉献尝试扣款时所用的货币显示
- **Date**（日期）-- 失败尝试的日期
- **Gateway Message**（网关消息）-- 网关给出的原因，例如发卡行的拒付信息。较长的消息会被缩短；将鼠标悬停即可阅读完整内容
- **Retry**（重试）-- 拥有 **Edit Donations** 权限的人可见的按钮，仅当您的网关支持重试时显示（Stripe 或 Kingdom Funding）

当没有未处理的记录时，页面会显示"No failed gifts."（没有失败的奉献。）

## 重试扣款

在捐赠者解决问题后 — 例如其已在 B1.church 中更新了银行卡，或您已为其添加了新的付款方式（请参阅[管理捐赠者的付款方式](person-giving.md#managing-a-donors-payment-methods)） — 请点击该行上的 **Retry**。在 Stripe 上，B1 会要求 Stripe 重新收取未结发票。在 Kingdom Funding 上，B1 会从捐赠者已保存的银行卡或银行账户中，按该奉献的金额收取一次。

- 如果扣款成功，该奉献的状态会变为 **Complete**（已完成），并从此列表中移除，且会像其他奉献一样计入总额和对账单。
- 如果扣款再次被拒，该行会保留，页面顶部会显示一条消息：“The retry was declined.  Ask the donor to update their payment method.”（重试被拒绝。请让捐赠者更新其付款方式。）（或显示网关自身的错误信息）。

只有状态仍为 **Failed** 的奉献才能重试，并且只能通过支持重试的网关进行。您无法在此页面更改金额或付款方式；如需编辑捐赠者的定期奉献本身，请在其人员记录的 **Recurring**（定期）下进行。

## 捐赠者会收到的内容 {#what-the-donor-receives}

B1 会自动使用捐赠者人员记录中的电子邮件地址向其发送邮件，因此您通常无需自行跟进第一次失败的情况：

| 时间 | 邮件 |
|------|-------|
| 扣款失败当天 | “We couldn't process your recurring gift”（我们无法处理您的定期奉献） |
| 3 天后，如果仍未付款 | “Your recurring gift still hasn't gone through”（您的定期奉献仍未成功） |
| 7 天后，如果仍未付款 | “Last reminder about your recurring gift”（关于您定期奉献的最后一次提醒） |

每封邮件的主题均为“Your Recurring Donation Needs Attention”（您的定期奉献需要关注），其中会注明金额和尝试日期，说明银行或发卡机构拒绝了该笔付款，并附有 **Update your payment method**（更新您的付款方式）链接，该链接会打开捐赠者在您 B1.church 网站上的 **Giving**（奉献）页面。每笔失败的奉献，每次提醒只发送一次。没有在档案中登记电子邮件地址的捐赠者不会收到任何邮件，因此请查看 **Gateway Message** 并通过其他方式与其联系。

如果 Stripe 在自身的多次重试后放弃并取消了该定期奉献，捐赠者还会收到一封邮件，“Your Recurring Donation Was Canceled”（您的定期奉献已取消），说明之后将不再扣款，并邀请他们重新设置奉献。如果是您或捐赠者主动取消定期奉献，则不会发送任何邮件。

:::tip
**Recurring gift · Created**（定期奉献 · 已创建）[工作流触发器](../serving/workflows.md#triggers)可以在捐赠者设置新的定期计划时，将其添加到后续跟进看板中。这是确认在多次失败后被取消的奉献是否已被替代的好方法。
:::

## 批次页面上的失败网关事件 {#failed-gateway-events-on-the-batches-page}

除失败的奉献外，B1 还会保存一份由支付网关报告的问题事件日志。如果存在此类事件，**Donations > Batches** 顶部会出现 **Failed events (2)**（失败事件（2））按钮；括号中的数字表示尚未标记为已解决的事件数量。点击它即可显示或隐藏批次列表下方的 **Failed Donations**（失败的奉献）面板。

每个事件会显示事件类型和日期、相关的 **Person**（人员）（如果您有权查看人员信息，则会链接到其记录）、**Event**（事件）名称（如果服务商支持，则会链接到网关控制台中的该事件），以及来自网关的 **Message**（消息）。处理完某个事件后，请点击 **Mark as Resolved**（标记为已解决）；该条目会从红色变为普通文字，并从计数中移除。点击 **Mark as Unresolved**（标记为未解决）即可重新开启该事件。保存此更改需要 **Edit Donations** 权限。

## 待处理的奉献

银行（ACH）奉献需要几天时间才能到账。在 Stripe 等待结算期间，该奉献会以橙色金额和 **Pending**（待处理）标记显示在其批次中，并且已经计入批次总额。付款结算完成后，它会自动变为 **Complete**（已完成），无需您进行任何操作。如果银行拒绝了该笔款项，它会变为失败的奉献，并显示在此页面上。

## 相关文章

- [在线奉献设置](online-giving-setup.md) -- 连接 Stripe 或 Kingdom Funding 并设置 Webhook
- [人员记录中的奉献](person-giving.md) -- 更改捐赠者的定期奉献或付款方式
- [奉献批次](batches.md) -- **Failed events** 面板所在的位置
- [录入奉献](recording-donations.md#gift-statuses) -- 奉献上的 **Pending**、**Refunded** 和 **Failed** 分别表示什么
