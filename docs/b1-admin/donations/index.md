---
title: "Donations"
description: "Record, organize, and report on church giving in B1 Admin, from batches, funds and campaigns to year-end statements and online gifts."
---

# Donations

<div class="article-intro">

The Donations section in B1 Admin provides everything you need to manage your church's giving. From recording weekly offerings to generating year-end tax statements, all of your donation tools are organized in one place so you can stay on top of your church's finances.

</div>

## Sub-Sections

You will find the following pages in the Donations section:

### Summary

The **Summary** page gives you a visual overview of all giving activity. It displays charts and filtered reports so you can quickly see donation trends across your church. See [Donation Reports](donation-reports.md) for more details on using the summary and report tools.

### Batches

**[Batches](batches.md)** let you group donations together -- for example, all the checks and cash collected during a Sunday offering. Each batch tracks its donation count and total amount for easy reconciliation. Once a batch is counted, someone with **Edit Donations** can close it so counting volunteers can no longer change it. Volunteers with only the **Enter Donations** permission see the open batches, open them, and enter gifts into them, without seeing closed batches or the rest of the Donations section.

### Funds

**[Funds](funds.md)** categorize your donations by purpose. Common examples include General Fund, Building Fund, and Missions. You can mark each fund as tax-deductible or not.

### Campaigns

**[Campaigns](campaigns.md)** track a fundraising drive toward a goal, with member pledges alongside the actual gifts to the campaign's fund.

### Giving Statements

The **[Giving Statements](giving-statements.md)** page generates year-end giving statements for your donors. You can download individual CSV files or print all statements at once.

### Failed Gifts

**[Failed Gifts](failed-gifts.md)** lists recurring online gifts the payment gateway could not collect, with the donor, amount, date and the gateway's message, and a **Retry** button. B1 reminds the donor by email while the gift is unpaid.

### Import Missing Gifts

If you accept online donations through Stripe or Kingdom Funding, the **[Import Missing Gifts](stripe-import.md)** tool lets you pull in gifts the gateway received but B1 Admin never recorded, so everything is in one system.

## Giving on a Person's Record

Outside the Donations section, every person record in **People** has a **Donations** card with this year's giving and a full giving view behind it: every gift on file, a printable **Statement** for any year, a **CSV** export, and tools to give on the donor's behalf and manage their recurring gifts and saved payment methods. See [Giving on a Person's Record](person-giving.md).

## Online Giving

B1 Admin integrates with **Stripe**, **Kingdom Funding**, **Paystack** and **PawaPay** (mobile money) for accepting online donations. Once configured, members can give through your B1.church site and those donations automatically appear in your records. See [Online Giving Setup](online-giving-setup.md) to get started, and the [Giving Settings Reference](giving-settings.md) for what every field under **Settings > Giving** does.

## Who Can See What {#who-can-see-what}

Access to the Donations section is controlled by the **Donations** permissions in [Roles & Permissions](../settings/roles-permissions.md):

| Page or action | Permission needed |
|----------------|-------------------|
| **Summary** dashboard, **Funds** list, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| **Lapsed Givers** view, the gifts on the Giving Statements page | **View Donations** |
| **Batches** list | **View Donation Summaries**; **Enter Donations** alone sees open batches only, without **Print** or **Export** |
| Open a batch and see its gifts | **View Donations**, or **Enter Donations** while the batch is open |
| A fund's detail page, a fund's **Giving Link**, print a receipt, **Print** all batches | **View Donations** |
| Add batches and enter gifts into open batches | **Enter Donations** (or **Edit Donations**) |
| Close or reopen a batch, delete a batch, edit funds and campaigns, add pledges, refund, **Log a gift**, give on a donor's behalf | **Edit Donations** |
| **Failed Gifts** page | **View Donations**; **Retry** needs **Edit Donations** |
| **Import Missing Gifts** | **Edit Donations**, and the church's provider must be Stripe or Kingdom Funding |
| Giving on a person record | **View Donations**; **Log a gift** needs **Edit Donations** |
| **Settings > Giving** and **Giving privacy** | **Edit Settings** |

Someone with **Enter Donations** but no **View Donation Summaries** sees only **Batches** under **Donations** in the menu, and only the batches that are still open.

:::tip
If you are new to donations in B1 Admin, start by [setting up your funds](funds.md), then [create your first batch](batches.md) and [record donations](recording-donations.md) into it.
:::

## Next Steps

- [Recording Donations](recording-donations.md) -- enter donations into a batch
- [Giving on a Person's Record](person-giving.md) -- one donor's history, statement, recurring gifts and payment methods
- [Donation Batches](batches.md) -- organize donations into groups
- [Managing Funds](funds.md) -- set up and manage giving categories
- [Campaigns & Pledges](campaigns.md) -- track a fundraising goal and member pledges
- [Giving Statements](giving-statements.md) -- generate tax statements for donors
- [Online Giving Setup](online-giving-setup.md) -- connect Stripe, Kingdom Funding, Paystack or PawaPay
- [Giving Settings Reference](giving-settings.md) -- every field under Settings > Giving
- [Failed Gifts](failed-gifts.md) -- retry declined recurring charges and follow up with donors
- [Multi-Currency Support](multi-currency.md) -- gifts and totals in more than one currency
- [Import Missing Gifts](stripe-import.md) -- import online transactions
- [Donation Reports](donation-reports.md) -- view and filter donation summaries
