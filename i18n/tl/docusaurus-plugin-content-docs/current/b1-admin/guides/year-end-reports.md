---
title: "Gabay: Pag-generate ng Year-End Giving Reports"
description: "Sa B1 Admin, tapusin ang mga talaan ng donasyon ng taon, suriin ang tax settings ng fund, at mag-generate ng tax-deductible na giving statement para sa bawat donor."
---

# Pag-generate ng Year-End Giving Reports

<div class="article-intro">

Gabayan ka sa proseso ng pagtatapos ng taon: pagpapinal ng iyong talaan ng donasyon, pag-verify ng settings ng fund, at pag-generate ng tax-deductible na giving statement para sa bawat donor. Karaniwan itong ginagawa sa unang bahagi ng Enero para sa nakaraang calendar year. Kung ang tax year ng simbahan mo ay nagsisimula sa ibang buwan, itakda ang **Statement Year Starts In** (Hakbang 4) at patakbuhin ang prosesong ito pagkatapos magsara ang taong iyon.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- B1 Admin account na may financial access
- Mga donasyong naitala sa buong taon (online sa pamamagitan ng Stripe at/o manwal na inilagay)
- Access sa iyong Stripe account kung tumatanggap ka ng online na donasyon

</div>

## Hakbang 1: Mag-import ng Huling Online na Transaksyon

Siguraduhing nasa sistema mo ang lahat ng online na donasyon mula sa katapusan ng taon.

Sundan ang gabay na [Import Missing Gifts](../donations/stripe-import.md) para:

1. Sa [Jump menu](../introduction.md#getting-around-with-the-jump-menu), piliin ang **Donations > Import Missing Gifts** (lumalabas lamang ito kapag Stripe o Kingdom Funding ang iyong giving provider)
2. Itakda ang **Start Date** at **End Date** para masakop ang katapusan ng taon (hal., Disyembre 1 - Disyembre 31)
3. I-click muna ang **Preview** para suriin, saka ang **Import Missing** para tapusin

:::warning
Patakbuhin muna ang import na ito bago mag-generate ng statement. Ang mga transaksyong hindi mo pa na-import ay hindi lalabas sa mga statement ng donor.
:::

## Hakbang 2: Suriin ang Donation Reports

Siguraduhing tama ang iyong talaan bago mag-generate ng statement.

Sundan ang gabay na [Donation Reports](../donations/donation-reports.md) para:

1. Sa Jump menu, piliin ang **Donations > Summary**, itakda ang **Start Date** at **End Date** sa **Filter Report** para sa buong taon, at i-click ang **Run Report**
2. Suriin ang kabuuan ayon sa fund at ihambing sa iyong bank statement para mahuli ang anumang pagkakaiba. I-click ang **Download Options** at piliin ang **Summary** para sa CSV
3. Buksan ang mga indibidwal na batch sa ilalim ng **Donations > Batches** para i-verify ang detalye ng bawat donor kung kailangan

## Hakbang 3: I-verify ang Tax Status ng Fund

Tiyakin na tama ang tax-deductible setting ng bawat fund para tumpak ang mga statement.

Sundan ang gabay na [Funds](../donations/funds.md) para:

1. Sa Jump menu, piliin ang **Donations > Funds** at tingnan ang **Tax Status** ng bawat fund
2. I-click ang **Edit** sa isang fund para baguhin ang **Tax Deductible** setting nito

:::info
Tanging ang mga donasyon sa mga fund na markadong tax-deductible ang lalabas sa giving statements. Kung dapat tax-deductible ang isang fund pero hindi ganoon ang marka, i-update ito bago mag-generate ng mga statement.
:::

## Hakbang 4: Mag-generate ng Giving Statements

Gumawa ng opisyal na giving statement para sa iyong mga donor.

Sundan ang gabay na [Giving Statements](../donations/giving-statements.md) para:

1. Sa Jump menu, piliin ang **Donations > Giving Statements**
2. I-click ang **Statement format** at suriin ang [statement settings](../donations/giving-statements.md#statement-settings) bago mag-print: **Tax ID** at **Organization Address** (ipinapa-print sa Standard statement kapag napunan), **Tax Disclaimer** (sarili mong wording sa halip na karaniwang pangungusap na "no goods or services"), at **Statement Year Starts In** (Enero maliban kung nagsisimula ang tax year mo sa ibang buwan). Maaari ring lumipat ang mga simbahan sa Canada, Australia, o New Zealand sa **Statement Format** ng opisyal na resibo ng kanilang bansa
3. Sa Giving Statements page, piliin ang **Year** at suriin ang summary statistics
4. Piliin ang paraan ng pag-download:
   - **Download ZIP** -- hiwalay na CSV file, isa bawat donor
   - **Print All** -- printable view na may bawat statement sa bagong page, kasama ang logo ng iyong simbahan sa itaas (kung nag-upload ka nito)

:::tip
Mag-generate ng statement nang maaga sa Enero habang sariwa pa ang mga talaan. Mabibigyan ka nito ng panahon na masuri ang anumang problema bago ipadala.
:::

## Hakbang 5: Ipamahagi sa mga Donor

Ihatid ang mga statement sa mga kamay ng iyong mga donor.

1. I-print at ipadala sa koreo ang mga statement, o i-email ang mga indibidwal na CSV sa mga donor
2. Maaari ring tingnan ng mga miyembro ang sarili nilang kasaysayan ng pagbibigay at i-print ang mga statement sa [B1.church o sa B1 App](../../b1-church/giving/donation-history.md)

## Tapos Na!

Kumpleto na ang iyong year-end giving reports. Nakuha na ng mga donor ang kanilang tax-deductible na statement, at pinal na ang iyong financial records para sa taon.

## Mga Kaugnay na Artikulo

- [Import Missing Gifts](../donations/stripe-import.md) — mag-import ng online na transaksyon
- [Donation Reports](../donations/donation-reports.md) — tingnan ang trend at kabuuan ng pagbibigay
- [Funds](../donations/funds.md) — pamahalaan ang mga fund at tax-deductible settings
- [Giving Statements](../donations/giving-statements.md) — mag-generate ng year-end statement, at tingnan [ano ang nasa statement](../donations/giving-statements.md#whats-on-a-statement)
- [Recording Donations](../donations/recording-donations.md) — manwal na itala ang cash/check na donasyon
- [Donation History (Web)](../../b1-church/giving/donation-history.md) — self-service na view para sa miyembro
- [Set Up Online Giving Guide](./online-giving.md) — paunang setup ng Stripe at giving
