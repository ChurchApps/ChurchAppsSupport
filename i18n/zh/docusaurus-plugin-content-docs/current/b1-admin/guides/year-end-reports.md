---
title: "指南：生成年终奉献报告"
description: "在 B1 Admin 中完成当年的奉献记录，检查基金的税务设置，并为每位捐赠者生成可用于抵税的奉献对账单。"
---

# 生成年终奉献报告

<div class="article-intro">

本指南将带您完成年终流程：整理奉献记录、核对基金设置，并为每位捐赠者生成可用于抵税的奉献对账单。此流程通常在次年一月初针对上一个日历年进行。如果您教会的税务年度从其他月份开始，请设置 **Statement Year Starts In**（对账单年度起始月份）（第 4 步），并在该税务年度结束后再执行此流程。

</div>

<div class="prereqs">
<h4>开始之前</h4>

- 拥有财务权限的 B1 Admin 账户
- 全年已记录的奉献（通过 Stripe 在线奉献和/或手动录入）
- 如果您接受在线奉献，需要能访问您的 Stripe 账户

</div>

## 第 1 步：导入最后的在线交易

请确保年末的所有在线奉献都已进入您的系统。

请按照[导入缺失的奉献](../donations/stripe-import.md)指南操作：

1. 在[跳转菜单](../introduction.md#getting-around-with-the-jump-menu)中，选择 **Donations > Import Missing Gifts**（仅当您的奉献服务商为 Stripe 或 Kingdom Funding 时才会显示）
2. 将 **Start Date**（开始日期）和 **End Date**（结束日期）设置为覆盖年末的时间段（例如 12 月 1 日至 12 月 31 日）
3. 先点击 **Preview**（预览）进行检查，然后点击 **Import Missing**（导入缺失项）以最终确认

:::warning
在生成对账单之前请先运行此导入。任何尚未导入的交易都不会出现在捐赠者对账单上。
:::

## 第 2 步：检查奉献报告

在生成对账单之前，请先核实您的记录是否准确。

请按照[奉献报告](../donations/donation-reports.md)指南操作：

1. 在跳转菜单中，选择 **Donations > Summary**（汇总），在 **Filter Report**（筛选报告）中将 **Start Date** 和 **End Date** 设置为整个年度，然后点击 **Run Report**（运行报告）
2. 按基金检查总额，并与您的银行对账单进行比对，找出任何差异。点击 **Download Options**（下载选项），然后选择 **Summary** 以获取 CSV 文件
3. 如有需要，可在 **Donations > Batches**（批次）下打开各个批次，核对捐赠者层面的详细信息

## 第 3 步：核实基金的税务状态

确保每个基金的可抵税设置正确，以使对账单准确无误。

请按照[基金](../donations/funds.md)指南操作：

1. 在跳转菜单中，选择 **Donations > Funds**，并检查每个基金的 **Tax Status**（税务状态）
2. 在某个基金上点击 **Edit**，以更改其 **Tax Deductible**（可抵税）设置

:::info
只有标记为可抵税的基金所收到的奉献才会出现在奉献对账单上。如果某个基金本应可抵税却未标记，请在生成对账单之前进行更新。
:::

## 第 4 步：生成奉献对账单

为您的捐赠者生成正式的奉献对账单。

请按照[奉献对账单](../donations/giving-statements.md)指南操作：

1. 在跳转菜单中，选择 **Donations > Giving Statements**（奉献对账单）
2. 点击 **Statement format**（对账单格式），并在打印前检查[对账单设置](../donations/giving-statements.md#statement-settings)：**Tax ID**（税号）和 **Organization Address**（机构地址）（填写后会打印在标准对账单上）、**Tax Disclaimer**（税务声明）（用您自己的措辞替代标准的“不提供任何商品或服务”语句），以及 **Statement Year Starts In**（对账单年度起始月份）（默认为一月，除非您的税务年度从其他月份开始）。加拿大、澳大利亚或新西兰的教会还可以将 **Statement Format**（对账单格式）切换为其所在国家的官方收据版式
3. 回到奉献对账单页面，选择 **Year**（年份）并查看汇总统计数据
4. 选择下载方式：
   - **Download ZIP**（下载 ZIP）— 每位捐赠者一个 CSV 文件
   - **Print All**（全部打印）— 可打印的视图，每份对账单单独一页，并在顶部显示您的教会标志（如果您已上传）

:::tip
请在一月初、记录仍然新鲜时尽早生成对账单。这样您就有时间在邮寄之前发现并解决任何问题。
:::

## 第 5 步：发送给捐赠者

将对账单送到捐赠者手中。

1. 打印并邮寄对账单，或将各个 CSV 文件通过电子邮件发送给捐赠者
2. 会员还可以在 [B1.church 或 B1 应用](../../b1-church/giving/donation-history.md)中查看自己的奉献历史并打印对账单

## 完成！

您的年终奉献报告已经完成。捐赠者已获得可用于抵税的对账单，您的财务记录也已完成该年度的结算。

## 相关文章

- [导入缺失的奉献](../donations/stripe-import.md) — 导入在线交易
- [奉献报告](../donations/donation-reports.md) — 查看奉献趋势和总额
- [基金](../donations/funds.md) — 管理基金及可抵税设置
- [奉献对账单](../donations/giving-statements.md) — 生成年终对账单，并查看[对账单上包含哪些内容](../donations/giving-statements.md#whats-on-a-statement)
- [录入奉献](../donations/recording-donations.md) — 手动录入现金/支票奉献
- [奉献历史（网页版）](../../b1-church/giving/donation-history.md) — 会员自助查看
- [设置在线奉献指南](./online-giving.md) — 初始的 Stripe 和奉献设置
