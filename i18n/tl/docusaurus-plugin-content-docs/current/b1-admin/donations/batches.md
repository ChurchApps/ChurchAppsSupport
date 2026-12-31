---
title: "Mga Batch ng Donasyon"
description: "Pagsamahin ang mga handog sa mga donation batch sa B1 Admin, pagkatapos isara, i-print, o i-export ang bawat isa para magtugma ang mga kabuuan sa iyong bank deposit."
---

# Mga Batch ng Donasyon

<div class="article-intro">

Pinagsasama-sama ng mga batch ang iyong mga donasyon para mas madaling subaybayan at i-reconcile. Ang karaniwang batch ay kumakatawan sa iisang koleksyon, gaya ng handog tuwing Linggo o espesyal na event. Nakakatulong ang paggamit ng mga batch para manatiling organisado at madaling i-verify na tumutugma ang iyong mga talaan sa aktwal na deposito.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Siguraduhing [na-set up mo na ang iyong mga fund](funds.md) para magagamit ang mga ito kapag nagtatala ng donasyon
- Kailangan mo ng permission na **View Donation Summaries**, **Edit Donations**, o **Enter Donations** para makita ang Batches page (tingnan ang [Sino ang Maaaring Magbago ng Batch](#who-can-change-a-batch))

</div>

## Ang Batches Page {#the-batches-page}

Kapag pumunta ka sa **Donations > Batches**, makikita mo ang listahan ng iyong mga batch. Ipinapakita ng bawat row ang:

- **Name** -- ang label na ibinigay mo sa batch
- **Date** -- ang petsa ng koleksyon
- **Donations** -- ang bilang ng indibidwal na donasyon sa batch
- **Total** -- ang pinagsamang halaga sa piso
- **Status** -- **Open** o **Closed** (tingnan ang [Pagsasara at Muling Pagbubukas ng Batch](#closing-and-reopening-a-batch))

Sa itaas ng listahan, hinahayaan ka ng mga year button na ipakita lamang ang mga batch ng isang taon, o lahat ng batch sa **All**. Sa tabi nila, ang mga status button na **All**, **Open**, at **Closed** ay nagpapaliit ng listahan ayon sa status. Nagbubukas ang page sa **Open**, kaya nakikita mo ang mga batch na ginagawa pa, at isang click na lang ang mga tapos na batch sa ilalim ng **Closed** o **All**. Kapag sarado na ang lahat ng batch, sinasabi ito ng listahan at tinuturo ka sa **All**. Ipinapakita ng isang linyang buod ang bilang ng mga batch, bilang ng mga handog, at kabuuang halaga para sa mga batch na nakikita.

Sa telepono, ipinapakita ang bawat batch bilang stacked card na may label ang mga field nito (halimbawa, **Donations** at **Total**), at nananatili sa itaas ng mga card ang mga sort control ng listahan.

## Paggawa ng Bagong Batch

1. I-click ang **Add Batch** sa itaas ng page.
2. Maglagay ng malinaw na pangalan (hal., "Sunday Offering - Feb 9"). Opsyonal ang pangalan, pero mas madaling mahanap ng malinaw na pangalan ang batch sa susunod.
3. Piliin ang petsa ng koleksyon. Nagsisimula ito sa petsa ngayon.
4. I-click ang **Save**.

Lalabas ang bago mong batch sa listahan, handa nang lagyan ng donasyon.

Para mag-set up ng ilang weekly batch nang sunod-sunod, i-click ang **Save and add another** sa halip na **Save**. Sine-save ng B1 ang batch at nananatiling bukas ang form kasama ang susunod na batch na napunan na:

- Lumilipat ng isang linggo ang petsa.
- Ang pangalang nagtatapos sa numero ay tumataas ang bilang, kaya nagiging *Week 2* ang *Week 1*.
- Ang pangalang nagtatapos sa mismong petsa ng batch ay gumagalaw kasama nito, kaya nagiging *Sunday Offering - Jan 10* ang *Sunday Offering - Jan 3*. Ang anumang ibang pangalan ay nananatili gaya ng iyong itinype.

Baguhin ang alinmang kahon kung kailangan, pagkatapos ay i-save muli. Kapag tapos ka na, i-click ang **Save** para sa huling batch, o **Cancel** kung ayaw mo ang batch na napunan na.

## Pagtatrabaho sa mga Batch

- **Tingnan ang mga donasyon** -- i-click ang pangalan ng batch para buksan ito at makita ang lahat ng indibidwal na donasyong nakalagay dito. Mula roon, maaari kang magdagdag, mag-edit, o magtanggal ng donasyon, o i-click ang **Import CSV** para magdagdag ng maraming donasyon nang sabay mula sa spreadsheet (tingnan ang [Pag-import ng Donasyon mula sa CSV File](recording-donations.md#importing-donations-from-a-csv-file)).
- **I-edit ang detalye ng batch** -- i-click ang **Edit** na button sa row ng batch (o ang **Edit Batch** sa itaas ng bukas na batch) para baguhin ang pangalan o petsa nito. Tanging ang mga may **Edit Donations** ang makakakita ng **Delete** doon; ang pagbura ng batch ay nagtatanggal ng mga donasyon dito, at kapag binura mo ito mula sa sariling page ng batch, babalik ka sa listahan ng Batches.
- **Pag-uuri** -- gamitin ang mga header ng column para ayusin ang mga batch ayon sa pangalan o petsa.
- **I-export** -- i-click ang **Export** sa itaas ng page para i-download ang mga batch na nakikita bilang spreadsheet (CSV).
- **Failed events** -- kapag may iniulat na problema ang iyong payment gateway, lalabas sa itaas ng page ang **Failed events** na button (kasama ang bilang ng hindi pa nalulutas na event). I-click ito para ipakita o itago ang listahan ng mga event sa ilalim ng mga batch, kung saan maaari mong markahang nalutas ang bawat isa. Tingnan ang [Failed Gateway Events on the Batches Page](failed-gifts.md#failed-gateway-events-on-the-batches-page).
- **Mag-import ng nawawalang handog** -- i-click ang **Import missing gifts** sa itaas ng page para buksan ang [Import Missing Gifts](stripe-import.md) na tool. Lumalabas lamang ang link na ito kapag Stripe o Kingdom Funding ang giving gateway ng iyong simbahan.

## Sino ang Nagtala ng Bawat Handog

Ang bawat handog na itinype sa batch ay nagpapakita ng **Entered by** at pangalan ng tao sa ilalim ng pangalan ng donor, kaya malalaman mo kung sino ang nagtala nito nang walang signature sheet. Awtomatikong itinatala ito ng B1 batay sa sinumang naka-sign in, at hindi nagbabago ang pangalan kahit i-edit mo ang handog pagkatapos. Ang mga handog na dinala gamit ang **Import CSV** ay nagpapakita ng taong nagpatakbo ng import.

Ang mga online na handog, mga handog na idinagdag ng [Import Missing Gifts](stripe-import.md) na tool, at mga handog na naitala bago idinagdag ito noong Nobyembre 2026 ay hindi nagpapakita ng pangalan.

Sa ilalim ng petsa ng bawat handog, ipinapakita ng **Entered** ang petsa at oras na na-save ang handog sa B1, halimbawa kapag ang handog na may petsang Linggo ay naitype noong Lunes ng umaga. Ipinapakita ng naprint na batch ang parehong linya.

## Pagsasara at Muling Pagbubukas ng Batch {#closing-and-reopening-a-batch}

Kapag nabilang at na-deposito na ang isang batch, isara ito para manatiling eksakto ang mga donasyon nito gaya ng noong isinara mo ito.

1. Buksan ang batch.
2. I-click ang **Close Batch** sa itaas ng page.

Magbabago ang status chip sa tabi ng pangalan ng batch mula **Open** tungo sa **Closed**, ipapakita ng batch ang **Closed** sa **Status** column sa Batches page, at may paunawa sa itaas ng batch na nagsasabing sarado ito. Habang sarado ang batch, ang mga taong tanging **Enter Donations** lamang ang permission ay hindi na ito makikita: nawawala ito sa kanilang Batches page, hindi nila ito mabubuksan, hindi nila maidadagdag, mae-edit, o mabubura ang mga donasyon nito, at hindi nila mababago ang pangalan o petsa ng batch. Ang pagsasara ng bawat nabilang na batch ay paraan para limitahan ang isang counting team sa handog na nasa harap lamang nila.

Para gumawa ulit ng pagbabago, buksan ang batch at i-click ang **Reopen Batch**. Palaging nagsisimulang bukas ang mga bagong batch.

:::info
Tanging ang mga may **Edit Donations** lamang ang nakakakita ng **Close Batch** at **Reopen Batch** na mga button. Maaari pa rin nilang baguhin ang mga donasyon sa saradong batch kung kailangan ng pagtatama, nang hindi binubuksang muli ang batch.
:::

## Sino ang Maaaring Magbago ng Batch {#who-can-change-a-batch}

Dalawang [role permission](../settings/roles-permissions.md) ang nagpapahintulot sa isang tao na magtrabaho sa mga batch:

- **Edit Donations** -- buong access: magdagdag at magbura ng batch, isara at muling buksan ang mga ito, at magdagdag, mag-edit, o magbura ng anumang donasyon, bukas man o sarado ang batch.
- **Enter Donations** -- para sa mga counting team at volunteer na nagtatala ng handog. Maaari silang magdagdag ng batch at magdagdag, mag-edit, o magbura ng donasyon, pero habang bukas lamang ang batch. Hindi sila makakapagbura ng batch, makakapagsara o makakapagbukas ulit ng mga ito, o makakapagbago ng handog na dumating sa pamamagitan ng online giving.

Gumagana nang mag-isa ang **Enter Donations**. Ang taong tanging ganitong permission ang mayroon ay makakakita ng **Donations** sa menu ng B1 Admin, na diretsong magdadala sa Batches page. Doon, bukas na batch lamang ang nakikita nila -- walang **Open** / **Closed** na status button, walang **Print** o **Export** -- at maaari nilang i-click ang pangalan ng batch para buksan ito, makita ang mga handog dito, at itala, i-edit, o burahin ang mga ito. Nakatago sa kanila ang mga saradong batch, ang **Summary**, **Funds**, **Campaigns**, **Giving Statements**, pag-iimprenta ng lahat ng batch, at ang kasaysayan ng handog ng bawat donor. Idagdag ang **View Donations** lamang para sa staff na kailangan ang kasaysayang iyon, ang mga saradong batch, at ang **Print** at **Export** ng Batches page.

:::tip
Karaniwang setup ang isang "Counting Team" na role na may **Enter Donations** lamang, at isang treasurer na may **Edit Donations** na nagsasara ng bawat batch pagkatapos maitugma ang deposito. Kapag sarado na ang batch, hindi na ito nakikita ng counting team.
:::

## Pag-iimprenta ng Batch

Buksan ang batch at i-click ang **Print** sa itaas ng listahan ng donasyon para mag-print ng papel na kopya para sa iyong counting team o sa mga talaan ng deposito. Kasama sa printout ang:

- Ang letterhead ng simbahan mo -- ang iyong logo (ang **Light Background Logo** mula sa [Website > Appearance](../website/appearance.md), kung nag-upload ka na nito) na may pangalan ng simbahan sa ilalim -- pagkatapos ang pangalan ng batch at petsa ng batch
- Bawat donasyon sa batch, kasama ang pangalan ng donor, sino ang nagtala, paraan, mga tala, petsa (kasama kung kailan ito naitala), at halaga (ang mga na-refund na handog ay may guhit at minarkahang refunded, at hindi kasama sa mga subtotal)
- **Fund Subtotals** -- ang kabuuang handog sa bawat fund sa batch
- **Batch Total** -- ang pinagsamang halaga para sa buong batch

Lalabas lamang ang button na **Print** kapag may kahit isang donasyon na ang batch.

### Pag-iimprenta ng Ilang Batch nang Sabay

Para i-print ang lahat ng batch mula sa isang panahon nang sabay-sabay -- halimbawa, lahat ng deposito noong nakaraang buwan -- i-click ang **Print** sa itaas ng **Batches** page, katabi ng **Export**. Magbubukas ang **Print Batches** page na may **Start Date** at **End Date** na tumutugma sa mga batch sa screen: Enero 1 hanggang Disyembre 31 ng taong pinili mo, o mula sa pinakamaagang hanggang pinakahuling petsa ng batch kapag napili ang **All**. Palitan ang alinmang petsa para pumili ng ibang saklaw.

Bawat batch na may petsang nasa saklaw (kasama ang mga petsa ng simula at wakas) ay ipi-print ayon sa pagkakasunod ng petsa, isang batch bawat page, gamit ang parehong layout ng isang printout ng batch. Hindi kasama ang mga batch na walang donasyon, at kung walang batch sa saklaw na may donasyon, makikita mo ang "No batches with donations in this date range." I-click ang **Print** para buksan ang print dialog ng iyong browser, o ang **Close** para bumalik sa listahan ng batch.

## Pag-export ng Batch sa QuickBooks Online

Buksan ang batch at i-click ang **Export for QuickBooks** para i-download ang batch bilang journal entry na maaaring i-import ng QuickBooks Online (**Settings > Import Data > Journal Entries**). Ang file ay naglalaman ng isang debit sa **Undeposited Funds** para sa kabuuan ng batch at isang credit bawat fund, gamit ang pangalan ng bawat fund bilang pangalan ng account. Hihilingin ng QuickBooks na itugma mo ang mga pangalang iyon sa iyong chart of accounts habang nag-iimport, kaya pangalanan ang iyong mga fund sa paraang ginagamit ng iyong bookkeeper para sa mga income account, o i-map ang mga ito nang isang beses sa pag-import.

:::tip
Pangalanan nang pare-pareho ang iyong mga batch para madaling mahanap sa susunod. Ang pagsasama ng petsa at uri ng koleksyon (hal., "Sunday AM - 2025-02-09") ay nagpapanatiling organisado ang listahan habang lumalaki ito.
:::

## Mga Susunod na Hakbang

Kapag mayroon ka nang batch, tingnan ang [Recording Donations](recording-donations.md) para matutunan kung paano magdagdag ng indibidwal na donasyon dito. Maaari ka ring [mag-import ng nawawalang handog](stripe-import.md) mula sa Stripe o Kingdom Funding.

Hinahanap mo ang **Batches** page sa ilalim ng **Settings**? Sinusubaybayan nito ang maramihang pagbabago sa tao at grupo at mga import para mabawi ang mga ito; tingnan ang [Batches (Settings)](../settings/batches.md).
