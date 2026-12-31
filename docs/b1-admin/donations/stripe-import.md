---
title: "Import Missing Gifts"
description: "Pull Stripe or Kingdom Funding gifts that never reached B1 Admin into your records with a preview-first import that marks each one as new, already imported, or skipped."
---

# Import Missing Gifts

<div class="article-intro">

If you accept online donations through Stripe or Kingdom Funding, the Import Missing Gifts tool lets you pull in gifts your payment gateway received but B1 Admin never recorded, so all of your giving data lives in one place. This is especially useful for catching any transactions that were not automatically synced.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Complete the [Online Giving Setup](online-giving-setup.md) to connect Stripe or Kingdom Funding to B1 Admin. The **Import Missing Gifts** menu item and the Batches page link only appear when your church's giving gateway is Stripe or Kingdom Funding, and only for people who can edit donations
- Verify that you have donations in your Stripe or Kingdom Funding dashboard for the date range you want to import

</div>

## How It Works

The import process uses a two-step workflow: first you preview what would be imported, then you confirm the import. This dry-run approach lets you review everything before any data is created.

## Importing Transactions

1. In **B1 Admin**, navigate to **Donations > Import Missing Gifts**. (You can also click **Import missing gifts** at the top of the **Batches** page.)
2. The **Import Missing Gifts** page opens.
3. Under **Select Date Range**, set the **Start Date** and **End Date** for the transactions you want to import. The range starts on January 1 of this year through today.
4. Click **Preview** to run a dry-run check. **Import Missing** stays disabled until a preview finds new transactions, and changing either date clears the preview so you preview the new range first.

:::info How far back Stripe goes
For Stripe, the list goes back to February 1, 2026 for one-time gifts. Recurring gifts can only be imported for about the last 30 days, because that is how long Stripe keeps the records B1 needs for them. An older recurring charge shows as **Skipped** even if B1 never recorded it, so check the donor's record and [add the gift by hand](recording-donations.md) if it is missing.
:::

## Reviewing the Preview

The preview lists each transaction with its **Event ID** (the Stripe event, or the Kingdom Funding transaction ID), **Type**, **Amount**, **Date**, and a **Status**:

- **New** -- this transaction has not been imported yet and will be included if you proceed.
- **Already Imported** -- this transaction already exists in B1 Admin and will be skipped. B1 matches in three ways: the event or transaction was already processed, the transaction ID is on a gift (this is how bank gifts that settle days later are recognized; the **Notes** column says "Matched existing donation by transaction id"), or a gift with the same amount, date, and donor already exists ("Matched existing donation by amount/date/person").
- **Skipped** -- this transaction will not be imported. The **Notes** column says why:
  - "Subscription event - handled by invoice.paid" (Stripe only): the charge belongs to a recurring gift. Stripe reports those twice, once as a charge and once as a paid invoice, and B1 records the invoice.
  - "Refunded in Stripe - not imported" or "Disputed in Stripe - not imported": some or all of the money went back, or the donor's bank is disputing it. If part of the gift should count, [add it by hand](recording-donations.md).
  - "Event registration payment": the payment was for an event, not a gift.

Failed charges are not listed at all.

A summary at the top shows the **Total** number of events and how many are **New**, **Already Imported**, and **Skipped**. If any event could not be read, an **Errors** count appears and the event's row shows the message in the **Notes** column.

:::info
The preview step does not create any records. It is a read-only check so you can verify what will happen before committing.
:::

## Completing the Import

1. Review the preview results and the summary totals.
2. Click **Import Missing** to import all transactions marked as **New**.
3. After the import completes, the list becomes **Import Results**: each transaction that was added shows **Imported**, and the summary adds an **Imported** count. A transaction that could not be saved shows **Error** with the reason in **Notes**; the rest still import.

Imported gifts are recorded under the person linked to the Stripe customer or Kingdom Funding saved payment method (or as anonymous when there is none, so you can assign the donor afterward), in the current batch, and without an **Entered by** name. A Kingdom Funding gift goes to the funds of the donor's recurring gift when they have one, and to the General Fund otherwise.

## Tips for Using Import Missing Gifts

- Run the import regularly (weekly or monthly) to keep your records current.
- If a transaction shows as **Already Imported**, it means B1 Admin already has a matching record -- no action is needed.
- Use the date range filter to focus on a specific period if you are looking for particular transactions.

:::tip
After importing, visit the [Batches](batches.md) page to verify that the imported donations appear correctly and the totals match what you see in your Stripe or Kingdom Funding dashboard.
:::

## Next Steps

- Check [Donation Reports](donation-reports.md) to review the imported transactions alongside your other giving data
- Ensure imported donations are assigned to the correct [funds](funds.md) for accurate [giving statements](giving-statements.md)
