---
title: "奉献"
description: "在 B1 Admin 中记录、整理和报告教会奉献，涵盖批次、基金和活动，以及年终报表和在线奉献。"
---

# 奉献

<div class="article-intro">

B1 Admin 中的奉献部分为你管理教会的奉献提供了所需的一切工具。从记录每周的奉献到生成年终税务报表，你所有的奉献工具都集中在一处，帮助你全面掌握教会的财务状况。

</div>

## 子部分

奉献部分包含以下页面：

### Summary

**Summary** 页面以直观的方式概览所有奉献活动。它显示图表和经过筛选的报表，让你可以快速了解教会的奉献趋势。有关使用摘要和报表工具的更多详情，请参阅[奉献报表](donation-reports.md)。

### Batches

**[批次（Batches）](batches.md)**让你将奉献归为一组——例如，将某个主日奉献期间收集的所有支票和现金归为一组。每个批次都会记录其奉献笔数和总金额，便于核对。批次点算完成后，拥有 **Edit Donations** 权限的人员可以将其关闭，使点算志愿者无法再更改该批次。只拥有 **Enter Donations** 权限的志愿者可以看到开放中的批次，打开批次并录入奉献，但看不到已关闭的批次或奉献部分的其他内容。

### Funds

**[基金（Funds）](funds.md)**按用途对奉献进行分类。常见的例子包括 General Fund（一般基金）、Building Fund（建堂基金）和 Missions（宣教）。你可以将每个基金标记为可抵税或不可抵税。

### Campaigns

**[活动（Campaigns）](campaigns.md)**用于追踪一项筹款活动的目标进度，同时记录成员的认捐承诺以及实际捐入该活动基金的奉献。

### Giving Statements

**[奉献报表（Giving Statements）](giving-statements.md)**页面为你的奉献者生成年终奉献报表。你可以下载各个 CSV 文件，也可以一次性打印所有报表。

### Failed Gifts

**[失败的奉献（Failed Gifts）](failed-gifts.md)**列出支付网关无法扣款的定期在线奉献，并显示奉献者、金额、日期、网关返回的信息，以及 **Retry** 按钮。在奉献仍未支付期间，B1 会通过电子邮件提醒奉献者。

### Import Missing Gifts

如果你通过 Stripe 或 Kingdom Funding 接受在线奉献，**[导入缺失的奉献（Import Missing Gifts）](stripe-import.md)**工具可以帮助你导入支付网关已收到但 B1 Admin 从未记录的奉献，使所有数据都集中在同一个系统中。

## 人员档案中的奉献

在 **People** 中，每个人员档案都有一张 **Donations** 卡片，显示今年的奉献情况，并附带完整的奉献视图：所有已存档的奉献、任意年份可打印的 **Statement**、**CSV** 导出，以及代奉献者奉献和管理其定期奉献与已保存付款方式的工具。这些都位于奉献部分之外。参见[人员档案中的奉献](person-giving.md)。

## 在线奉献

B1 Admin 与 **Stripe**、**Kingdom Funding**、**Paystack** 和 **PawaPay**（移动货币）集成，用于接受在线奉献。配置完成后，成员可以通过你的 B1.church 网站进行奉献，这些奉献会自动出现在你的记录中。如需入门，请参阅[在线奉献设置](online-giving-setup.md)；有关 **Settings > Giving** 下每个字段的作用，请参阅[奉献设置参考](giving-settings.md)。

## 谁可以查看什么 {#who-can-see-what}

奉献部分的访问权限由[角色与权限](../settings/roles-permissions.md)中的**奉献（Donations）**权限控制：

| 页面或操作 | 所需权限 |
|----------------|-------------------|
| **Summary** 仪表板、**Funds** 列表、**Campaigns**、**Giving Statements** | **View Donation Summaries** |
| **Lapsed Givers** 视图、Giving Statements 页面上的奉献 | **View Donations** |
| **Batches** 列表 | **View Donation Summaries**；仅有 **Enter Donations** 时可查看开放中的批次，但没有 **Print** 或 **Export** |
| 打开批次并查看其中的奉献 | **View Donations**，或在批次开放时拥有 **Enter Donations** |
| 基金详情页、基金的 **Giving Link**、打印收据、**Print** 所有批次 | **View Donations** |
| 添加批次并将奉献录入开放中的批次 | **Enter Donations**（或 **Edit Donations**） |
| 关闭或重新打开批次、删除批次、编辑基金和活动、添加认捐、退款、**Log a gift**、代奉献者奉献 | **Edit Donations** |
| **Failed Gifts** 页面 | **View Donations**；**Retry** 需要 **Edit Donations** |
| **Import Missing Gifts** | **Edit Donations**，并且教会的服务商必须是 Stripe 或 Kingdom Funding |
| 人员档案中的奉献 | **View Donations**；**Log a gift** 需要 **Edit Donations** |
| **Settings > Giving** 和 **Giving privacy** | **Edit Settings** |

拥有 **Enter Donations** 但没有 **View Donation Summaries** 的人，在菜单的 **Donations** 下只能看到 **Batches**，并且仅能看到仍处于开放状态的批次。

:::tip
如果你刚开始在 B1 Admin 中使用奉献功能，建议先[设置基金](funds.md)，然后[创建第一个批次](batches.md)，并将[奉献录入](recording-donations.md)到其中。
:::

## 后续步骤

- [录入奉献](recording-donations.md)——将奉献录入批次
- [人员档案中的奉献](person-giving.md)——某位奉献者的历史记录、报表、定期奉献和付款方式
- [奉献批次](batches.md)——将奉献整理为不同的组
- [管理基金](funds.md)——设置和管理奉献类别
- [活动与认捐](campaigns.md)——追踪筹款目标和成员认捐
- [奉献报表](giving-statements.md)——为奉献者生成税务报表
- [在线奉献设置](online-giving-setup.md)——连接 Stripe、Kingdom Funding、Paystack 或 PawaPay
- [奉献设置参考](giving-settings.md)——Settings > Giving 下的每个字段
- [失败的奉献](failed-gifts.md) -- 重试被拒绝的定期扣款，并跟进奉献者
- [多币种支持](multi-currency.md)——以多种货币记录奉献和汇总金额
- [导入缺失的奉献](stripe-import.md)——导入在线交易
- [奉献报告](donation-reports.md)——查看和筛选奉献摘要
