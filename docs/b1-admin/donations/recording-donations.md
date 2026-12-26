---
title: "Recording Donations"
description: "Record church donations in B1 Admin by creating a batch, entering gifts one at a time, importing a CSV, or logging one gift from a donor profile."
---

# Recording Donations

<div class="article-intro">

Recording donations in B1 Admin is done through the Batches system. You create a batch to represent a collection (such as a Sunday offering), then add individual donations to that batch. This keeps your giving records organized and easy to reconcile.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Set up your [funds](funds.md) so you can assign donations to the correct categories
- Create a [batch](batches.md) to hold the donations you are about to enter
- Make sure the donors are in your [people directory](../people/adding-people.md) so you can look them up when entering gifts
- You need **Edit Donations**, or **Enter Donations** for a batch that is still open, to enter gifts into a batch (see [Who Can Change a Batch](batches.md#who-can-change-a-batch))

</div>

## Creating a Batch and Adding Donations

1. In **B1 Admin**, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left), expand **Donations**, and click **Batches**.
2. Click **Add Batch** at the top of the page.
3. Enter a name for the batch (e.g., "Sunday Offering - Jan 5") and select the date. Click **Save**.
4. Your new batch appears in the list showing zero donations and $0.00.
5. Click on the **batch name** to open it.

## Entering Individual Donations

1. On the batch detail page, the donation entry panel appears beside the donations list. Under **Select Person or Anonymous**, type the donor's name in the search field to find them, or click **Anonymous**. (Clicking **Add Donation** at the top of the page jumps to this panel.)
2. After selecting a person, the entry form shows fields for **Date** (starting on the batch date), **Method** (Check, Cash, Card, Mobile Money, or In-Kind), **Fund** (shown when your church has more than one fund), **Memo (prints on statement)**, **Notes (internal)**, **Amount**, and **Check #** (or **Last 4 digits** for card gifts, or **Item** to describe an in-kind gift; cash gifts have no detail field). Click **Change** next to the donor's name to pick someone else.
3. Fill in the details and click **Add Donation** (or press Enter). If the amount is empty or zero, the form asks you to enter an amount greater than zero instead of saving. The one exception is an [in-kind gift](#in-kind-gifts), which can be saved without an amount.
4. The donation is added to the donations list, and the form resets so you can enter the next one. The date, method, fund, memo, and notes stay as you set them, so a stack of similar checks only needs the donor, amount, and check number.

The first gift you enter starts on the batch date. If you change the date, the next gift starts on the date you used, whether you enter it in the quick entry panel or the full donation editor, until you leave the batch.

### In-Kind Gifts Without an Amount {#in-kind-gifts}

When someone gives an item instead of money, such as a piano or a car, you don't have to put a value on it. Set the **Method** to **In-Kind**, describe the gift in the **Item** box, and leave the amount empty. This works in the entry panel, the full donation editor, and **Log a gift**. If both the item and the amount are empty, the form asks you to "Describe the item, or enter an amount."

On the donor's [giving statement](giving-statements.md#in-kind-gifts) the gift prints as "In-Kind - Upright piano" with an empty amount, and it adds nothing to their totals. Your own batch and gift lists show it as $0.00. If you do enter an amount, the gift is recorded and totaled like any other.

To take an estimate off a gift you already entered, click **Edit** on the gift, make sure the **Item** box is filled in, clear the amount, and click **Save**.

### Adding a Donor Who Isn't in the Database Yet

If the donor search finds no one, the panel shows **No records found** with an **Add New Person** link.

1. Click **Add New Person**.
2. Enter the donor's **First Name** and **Last Name**, and optionally their **Email**, then click **Add**. If B1 finds people who may already be that donor, it lists them so you can pick **Use Existing** or **Create Anyway**.
3. The new person is selected as the donor right away, so you can finish entering the gift without leaving the batch.

The same link appears in the donor search of the full donation editor. It is only offered to people who can edit people records; others can still search for existing donors.

:::tip Memo or Notes?
The **Memo** is printed on the donor's giving statement and receipt, beside the gift. Use it for what the donor should see, such as the purpose of an earmarked gift ("Youth trip"). **Notes** are for your staff only and are never printed. When someone gives online, whatever they type in the memo box on the giving form is saved as the gift's memo.
:::

:::info
If the batch has been [closed](batches.md#closing-and-reopening-a-batch), the entry panel and **Edit** links are hidden for anyone without **Edit Donations**, and a notice at the top of the batch says it is closed. Ask someone with **Edit Donations** to reopen it.
:::

:::tip
You can quickly enter multiple donations in a row without leaving the batch page. The form resets after each entry so you can move through a stack of checks or envelopes efficiently.
:::

## Importing Donations from a CSV File {#importing-donations-from-a-csv-file}

If your donations are already in a spreadsheet -- for example, an export from another giving system or a counting team's tally sheet -- you can import them into a batch instead of typing each one.

1. Open the batch and click **Import CSV** at the top of the page. (The button appears when you can change the batch and your church has at least one [fund](funds.md).)
2. Click **Choose CSV File** and pick your file. The file needs a header row, and the columns can be in any order:
   - **Amount** (required; `Total` also works) -- Currency symbols and commas are ignored, so `$1,250.00` is fine. The amount must be greater than zero, including for in-kind gifts.
   - **Date** -- Use a format like `2026-10-25` or `10/25/2026`. If it is blank, the batch date is used.
   - **Fund** -- The fund's name, matched without regard to capitalization. If it is blank, your first fund is used.
   - **Method** -- **Check**, **Cash**, **Card**, **Mobile Money**, or **In-Kind**. If it is blank, **Check** is used.
   - **Check Number** -- The check number (or other payment detail).
   - **Notes**
   - **Email**, **Name**, or **First Name** and **Last Name** -- Used to match the donor to someone in your database. A name written as "Smith, John" is read as "John Smith".
3. Review the preview. Each row shows its line number, the donor from the file, the **Match**, the fund, and the amount:
   - A person's name means the donor was matched. B1 matches by email first, then by exact name, and only when exactly one person fits.
   - **Not found — anonymous** means no single match was found. The gift is imported as anonymous, and "Imported as:" with the donor's name is added to its notes so you can assign it later.
   - A red message such as **Invalid amount**, **Unknown fund**, **Unknown method**, or **Invalid date** means that row will be skipped. Fix the file and choose it again to include it.
4. Click **Import** (the button shows how many rows will be imported). The donations are added to the batch.

:::tip
After importing, use **Edit** on any anonymous donation to pick the right person. The "Imported as:" note tells you who the file said it was from. Choosing the person also starts any **Donation · Created** [workflow trigger](../serving/workflows.md#triggers) for that gift, which an anonymous gift cannot do.
:::

## Logging a Gift from a Person's Record

To record a single gift without opening a batch, open the donor's record in **People** and click **Log a gift** (in the giving summary, or on the person's giving view).

1. Set the **Date** and **Amount**. (An [in-kind gift](#in-kind-gifts) can be saved without an amount.)
2. Choose the **Fund** and **Method** (Check, Cash, Card, Mobile Money, or In-Kind), and enter the **Check #**, **Last 4 digits**, or **Item** (for in-kind gifts) if needed.
3. Optionally add **Notes**, then click **Save**.

The gift is saved to the batch for that date. If no batch exists for that date yet, one is created for you, named with the date.

## Splitting a Donation Across Multiple Funds

Sometimes a single donor gives to more than one fund in one transaction. To handle this:

1. Below the entry panel, click the **full donation editor** link (or click **Edit** on an existing donation row). The donor you chose and anything you already typed in the entry panel (amount, fund, method, check number, memo, and notes) carry over to the editor. A new gift starts on the batch date, or on the date of the last gift you entered if you changed it.
2. In the full editor, enter an amount and fund, then click **Add More** to add another fund and amount. The total is calculated from the individual fund amounts.
3. Click **Save**. A gift with no amount in any fund is not saved, unless it is an [in-kind gift](#in-kind-gifts); the editor asks for an amount greater than zero.

:::info
Splitting donations across funds is common when a donor writes a single check designated for multiple purposes, such as General Fund and Missions.
:::

## Editing or Removing Donations

To edit a donation, click the **Edit** button on its row in the batch. You can change the date, amount, fund, payment method (Check, Cash, Card, Mobile Money, or In-Kind), or any other detail, including the **Memo** and **Notes**. For an in-kind gift, the editor labels the detail field **Item** so you can describe what was given. Click **Save** when you are done.

:::tip
The line under the batch name at the top of the page updates automatically to show the batch date, the number of gifts, and the combined dollar amount as you add or edit entries. Use this to reconcile against your deposit slip.
:::

### Moving a Gift to Another Batch

If a gift was entered into the wrong batch, you do not need to delete and re-enter it. Click **Edit** on the gift and use the **Batch** dropdown in the editor. It lists every open batch, newest first, as "Nov 1, 2025 – Sunday Offering" (or just the date for an unnamed batch), plus the gift's current batch even if that one is closed. Pick the right batch and click **Save**. Both batch totals update, and because this is an edit rather than a new gift, it does not start any **Donation · Created** [workflow](../serving/workflows.md#triggers) again.

People with **Enter Donations** can only move a gift between two open batches; **Edit Donations** can move it anywhere.

## Gift Statuses {#gift-statuses}

Most gifts have no badge: they are complete and count everywhere. Online gifts can carry one of these badges in the batch list and on the batch printout:

- **Pending** -- a bank (ACH) gift that Stripe is still settling. The amount shows in orange and is already included in the batch total. It becomes complete on its own when the payment clears.
- **Refunded** -- the gift was refunded through the gateway (see below) or the donor won a card dispute. The amount is crossed out and left out of the batch total, fund totals, reports, and statements.
- **Partly refunded** -- part of the gift was refunded online. The amount shown is what remains, and that is what totals and statements count.
- **Failed** -- the gateway could not collect the gift. It is left out of batch totals, fund subtotals, the QuickBooks export, and the printed batch.

Failed gifts are also listed on [Failed Gifts](failed-gifts.md), where you can retry them.

## Refunding a Donation

If a donor was charged in error or asks for their money back, you can refund a completed donation directly from its edit screen -- no need to go to your payment gateway's dashboard. Refunds through B1 Admin are available for **Stripe**; for other providers, refund the payment in the provider's own dashboard (see [Refunds Made in Your Provider's Dashboard](#refunds-in-provider-dashboard)).

1. Open the donation and click **Edit**.
2. Click the **Refund** button next to Delete at the bottom of the form.
3. Confirm the dialog: "Refund this donation in full through the payment gateway? This cannot be undone."

The donation is refunded in full through the original payment gateway and marked **Refunded** in your donation lists. If Stripe declines the refund (for example, the charge was already refunded in the Stripe dashboard), the gateway's message appears in red at the top of the form and the gift is left as it was.

:::warning
The **Refund** button always returns everything that is left of the gift -- there is no way to refund a partial amount from B1 Admin. To give back only part of a gift, make the refund in your provider's dashboard. A refund cannot be undone once confirmed.
:::

:::info
The **Refund** button only appears to people with **Edit Donations**, and only for donations that were paid online (they have a gateway transaction) and are still in **Complete** status. Manually entered donations (cash, check) do not have a gateway transaction to refund -- edit or delete those instead.
:::

Mobile money refunds through **PawaPay** can take longer than a card refund. If the money is still on its way, B1 says so and the gift changes to **Refunded** once PawaPay confirms it.

### Refunds Made in Your Provider's Dashboard {#refunds-in-provider-dashboard}

When you refund a gift in the **Stripe**, **PayPal**, or **Paystack** dashboard, B1 updates the gift for you:

- A **full** refund marks the gift **Refunded**.
- A **partial** refund marks it **Partly refunded** and lowers the amount to what remains. If the gift was split between funds, each fund is reduced by its share.

:::info
**PayPal:** if your church connected PayPal before December 2026, open your [giving settings](online-giving-setup.md) and click **Save** once so that PayPal starts telling B1 about refunds.

**Kingdom Funding:** B1 is told only when a payment is voided before it settles, and only if the `transaction.void.success` event is turned on in your merchant portal. Enter a refund made after settlement by hand by editing the gift.

**PawaPay:** B1 only knows about refunds you start in B1 Admin. If you refund a gift in the PawaPay dashboard, edit the gift in B1 by hand.
:::

## Printing a Receipt for One Gift

When someone hands in a check, pays for an event or t-shirt, or a visiting organization brings a donation, you can print a receipt for just that gift instead of a whole batch or a year-end statement.

1. Open the batch that holds the donation.
2. Click **Receipt** beside **Edit** on the donation's row. Anyone who can open the batch sees **Receipt**, even if they cannot edit gifts. You can also click **Receipt** at the bottom of the Edit Donation form.
3. Click **Print**, or **Close** to go back.

The receipt uses the same layout as the giving statement: your church and the donor (or "Anonymous"), the gift's date and method, each fund and amount, the gift's memo (if it has one), the donor's **Donor Number** (if they have one), your Giving Note, and the official receipt block if you have set a **Statement format** (see [Giving Statements](giving-statements.md)). The receipt number in that block is the donation's ID. On the **Standard** format, your **Tax ID** and **Organization Address** print in the Organization box when you've filled them in (see [Statement Settings](giving-statements.md#statement-settings)).

:::info
The "no goods or services" wording (or your own **Tax Disclaimer**, if you've set one) is only printed when every fund on the gift is marked tax-deductible. If any part of the gift went to a fund that is not tax-deductible, such as an event fee or a purchase, the receipt leaves that wording off so it reads as a payment rather than a charitable gift.
:::

:::tip
Online gifts already get an automatic thank-you email, so the receipt is mostly useful for gifts you enter by hand.
:::

## Next Steps

- Review your entries using [Donation Reports](donation-reports.md) to verify accuracy
- Open a donor's record to see everything they have given and print a single statement -- see [Giving on a Person's Record](person-giving.md)
- At year-end, generate [Giving Statements](giving-statements.md) for your donors
