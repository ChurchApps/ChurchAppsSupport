---
title: "奉献"
description: "在 B1 Admin 中记录、整理和报告教会的奉献，涵盖批次、基金、筹款活动、年终收据和在线奉献。"
---

# 奉献

<div class="article-intro">

B1 Admin 中的奉献板块提供管理教会奉献所需的一切功能。从登记每周的奉献，到生成年终税务收据，你所有的奉献工具都集中在一处，方便你掌握教会的财务状况。

</div>

## 子板块 {#sub-sections}

你可以在奉献板块中找到以下页面：

### 概览 {#summary}

**概览**页面提供所有奉献活动的可视化总览。它显示图表和经过筛选的报表，让你快速了解教会的奉献趋势。有关使用概览和报表工具的更多详情，请参见[奉献报表](donation-reports.md)。

### 批次 {#batches}

**[批次](batches.md)** 让你将奉献归在一起——例如，将某次主日奉献中收集到的所有支票和现金归为一组。每个批次都会跟踪其奉献笔数和总金额，便于对账。一旦批次清点完毕，具有 **Edit Donations** 权限的人员即可将其关闭，使清点志愿者无法再更改。仅拥有 **Enter Donations** 权限的志愿者可以看到开放中的批次、打开它们并录入奉献，而无需查看已关闭的批次或奉献板块中的其他内容。

### 基金 {#funds}

**[基金](funds.md)** 按用途对奉献进行分类。常见示例包括总基金、建堂基金和宣教基金。你可以将每个基金标记为可免税或不可免税。

### 筹款活动 {#campaigns}

**[筹款活动](campaigns.md)** 跟踪朝向某一目标的募款活动，同时显示成员的认捐以及该活动基金的实际奉献。

### 奉献收据 {#giving-statements}

**[奉献收据](giving-statements.md)** 页面为你的捐赠人生成年终奉献收据。你可以下载单独的 CSV 文件，也可以一次性打印所有收据。

### 失败的奉献 {#failed-gifts}

**[失败的奉献](failed-gifts.md)**（Failed Gifts）列出支付网关无法扣款的定期在线奉献，并显示捐赠人、金额、日期、网关的提示信息，以及 **Retry**（重试）按钮。在奉献未付款期间，B1 会通过电子邮件提醒捐赠人。

### Stripe 导入 {#stripe-import}

如果你通过 Stripe 接受在线奉献，**[Stripe 导入](stripe-import.md)** 工具可以将这些交易导入 B1 Admin，使所有数据都在同一个系统中。

## 个人记录上的奉献 {#giving-on-a-persons-record}

在奉献板块之外，**People** 中的每个人员记录都有一个 **Donations** 卡片，显示今年的奉献情况，其背后还有完整的奉献视图：所有已记录的奉献、任意年份可打印的 **Statement**（对账单）、**CSV** 导出，以及代捐赠人奉献和管理其定期奉献与已保存付款方式的工具。参见[个人记录上的奉献](person-giving.md)。

## 在线奉献 {#online-giving}

B1 Admin 与 **Stripe**、**Kingdom Funding** 和 **Paystack** 集成，用于接受在线奉献。配置完成后，成员可以通过你的 B1.church 网站进行奉献，这些奉献会自动出现在你的记录中。参见[在线奉献设置](online-giving-setup.md)开始配置，并参阅[奉献设置参考](giving-settings.md)，了解 **Settings > Giving** 下每个字段的作用。

## 谁可以查看什么 {#who-can-see-what}

奉献板块的访问权限由[角色与权限](../settings/roles-permissions.md)中的 **Donations** 权限控制：

| 页面或操作 | 所需权限 |
|----------------|-------------------|
| **Summary** 概览面板、**Funds** 列表、**Campaigns**、**Giving Statements** | **View Donation Summaries** |
| **Lapsed Givers** 视图、Giving Statements 页面上的奉献记录 | **View Donations** |
| **Batches** 列表 | **View Donation Summaries**；仅有 **Enter Donations** 时只能看到开放中的批次，且没有 **Print** 或 **Export** |
| 打开批次并查看其中的奉献 | **View Donations**，或在批次开放时使用 **Enter Donations** |
| 基金详情页、基金的 **Giving Link**、打印收据、**Print**（打印全部批次） | **View Donations** |
| 添加批次并将奉献录入开放的批次 | **Enter Donations**（或 **Edit Donations**） |
| 关闭或重新开启批次、删除批次、编辑基金和筹款活动、添加认捐、退款、**Log a gift**（记录奉献）、代捐赠人奉献 | **Edit Donations** |
| **Failed Gifts** 页面 | **View Donations**；**Retry** 需要 **Edit Donations** |
| **Stripe Import** | **Edit Donations**，且教会的提供商必须是 Stripe |
| 个人记录上的奉献 | **View Donations**；**Log a gift** 需要 **Edit Donations** |
| **Settings > Giving** 和 **Giving privacy** | **Edit Settings** |

只拥有 **Enter Donations** 而没有 **View Donation Summaries** 的人员，在菜单中的 **Donations** 下只能看到 **Batches**，并且只能看到仍然开放的批次。

:::tip
如果你是第一次在 B1 Admin 中处理奉献，请先[设置基金](funds.md)，然后[创建第一个批次](batches.md)，并将奉献[登记](recording-donations.md)到其中。
:::

## 后续步骤 {#next-steps}

- [登记奉献](recording-donations.md)——将奉献录入批次
- [个人记录上的奉献](person-giving.md)——单个捐赠人的历史、对账单、定期奉献和付款方式
- [奉献批次](batches.md)——将奉献整理为批次
- [管理基金](funds.md)——设置和管理奉献类别
- [筹款活动与认捐](campaigns.md)——跟踪筹款目标和成员认捐
- [奉献收据](giving-statements.md)——为捐赠人生成税务收据
- [在线奉献设置](online-giving-setup.md)——连接 Stripe、Kingdom Funding 或 Paystack
- [奉献设置参考](giving-settings.md)——Settings > Giving 下的每个字段
- [失败的定期奉献](failed-gifts.md)——重试被拒绝的定期扣款并跟进捐赠人
- [多币种支持](multi-currency.md)——以多种货币记录奉献和汇总
- [Stripe 导入](stripe-import.md)——导入在线交易
- [奉献报表](donation-reports.md)——查看和筛选奉献概要
