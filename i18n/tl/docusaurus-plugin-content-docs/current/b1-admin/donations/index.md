---
title: "Mga Donasyon"
description: "Itala, ayusin, at iulat ang giving ng simbahan sa B1 Admin, mula sa mga batch, fund, at campaign hanggang sa taunang statement at online na handog."
---

# Mga Donasyon

<div class="article-intro">

Ang seksyong Donations sa B1 Admin ay nagbibigay ng lahat ng kailangan mo para pamahalaan ang giving ng iyong simbahan. Mula sa pagtatala ng lingguhang handog hanggang sa paggawa ng taunang tax statement, nakaayos sa iisang lugar ang lahat ng iyong kasangkapan sa donasyon para manatili kang nakakatutok sa pananalapi ng iyong simbahan.

</div>

## Mga Sub-Section {#sub-sections}

Makikita mo ang mga sumusunod na pahina sa seksyong Donations:

### Summary {#summary}

Nagbibigay ang pahinang **Summary** ng visual na pangkalahatang-tanaw ng lahat ng aktibidad sa giving. Nagpapakita ito ng mga chart at naka-filter na report para mabilis mong makita ang mga trend ng donasyon sa iyong simbahan. Tingnan ang [Donation Reports](donation-reports.md) para sa karagdagang detalye sa paggamit ng summary at mga kasangkapan sa pag-uulat.

### Batches {#batches}

Hinahayaan ka ng **[Batches](batches.md)** na pagsamahin ang mga donasyon -- halimbawa, lahat ng tseke at cash na nakolekta sa handog tuwing Linggo. Sinusubaybayan ng bawat batch ang bilang ng donasyon at kabuuang halaga nito para madaling i-reconcile. Kapag nabilang na ang batch, maaaring isara ito ng sinumang may **Edit Donations** para hindi na ito mabago ng mga boluntaryong nagbibilang. Ang mga boluntaryong may **Enter Donations** lamang ay nakakakita ng mga bukas na batch, nakakabukas ng mga ito, at nakakapaglagay ng handog dito, nang hindi nakikita ang mga saradong batch o ang iba pang bahagi ng seksyong Donations.

### Funds {#funds}

Ikinakategorya ng **[Funds](funds.md)** ang iyong mga donasyon ayon sa layunin. Kabilang sa mga karaniwang halimbawa ang General Fund, Building Fund, at Missions. Maaari mong markahan ang bawat fund bilang tax-deductible o hindi.

### Campaigns {#campaigns}

Sinusubaybayan ng **[Campaigns](campaigns.md)** ang isang fundraising drive tungo sa isang layunin, kasama ang mga pledge ng mga miyembro kasabay ng aktwal na handog sa fund ng campaign.

### Giving Statements {#giving-statements}

Gumagawa ang pahinang **[Giving Statements](giving-statements.md)** ng taunang giving statement para sa iyong mga donor. Maaari kang mag-download ng hiwalay na CSV file o mag-print ng lahat ng statement nang sabay-sabay.

### Failed Gifts {#failed-gifts}

Inililista ng **[Failed Gifts](failed-gifts.md)** ang mga paulit-ulit na online na handog na hindi nakolekta ng payment gateway, kasama ang donor, halaga, petsa, at mensahe ng gateway, at may button na **Retry**. Pinapaalalahanan ng B1 sa pamamagitan ng email ang donor habang hindi pa bayad ang handog.

### Stripe Import {#stripe-import}

Kung tumatanggap ka ng online na donasyon sa pamamagitan ng Stripe, hinahayaan ka ng **[Stripe Import](stripe-import.md)** tool na ilipat ang mga transaksyong iyon sa B1 Admin para nasa iisang sistema ang lahat.

## Giving sa Record ng Tao {#giving-on-a-persons-record}

Sa labas ng seksyong Donations, bawat record ng tao sa **People** ay may card na **Donations** na may giving ngayong taon, at sa likod nito ay buong giving view: bawat handog na nasa talaan, isang printable na **Statement** para sa anumang taon, isang **CSV** export, at mga kasangkapan para magbigay sa ngalan ng donor at mamahala ng kanyang mga paulit-ulit na handog at naka-save na payment method. Tingnan ang [Giving on a Person's Record](person-giving.md).

## Online Giving {#online-giving}

Nakakonekta ang B1 Admin sa **Stripe**, **Kingdom Funding** at **Paystack** para sa pagtanggap ng online na donasyon. Kapag na-configure na, maaaring magbigay ang mga miyembro sa pamamagitan ng iyong B1.church site at awtomatikong lalabas sa iyong mga talaan ang mga donasyong iyon. Tingnan ang [Online Giving Setup](online-giving-setup.md) para makapagsimula, at ang [Giving Settings Reference](giving-settings.md) para sa ginagawa ng bawat field sa ilalim ng **Settings > Giving**.

## Sino ang Maaaring Makakita ng Ano {#who-can-see-what}

Kinokontrol ng mga permission na **Donations** sa [Roles & Permissions](../settings/roles-permissions.md) ang pag-access sa seksyong Donations:

| Pahina o aksyon | Permission na kailangan |
|----------------|-------------------|
| Dashboard na **Summary**, listahan ng **Funds**, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| Tanawin ng **Lapsed Givers**, ang mga handog sa pahina ng Giving Statements | **View Donations** |
| Listahan ng **Batches** | **View Donation Summaries**; ang **Enter Donations** lamang ay nakakakita ng mga bukas na batch lamang, nang walang **Print** o **Export** |
| Buksan ang batch at makita ang mga handog nito | **View Donations**, o **Enter Donations** habang bukas ang batch |
| Ang detalye ng fund, ang **Giving Link** ng fund, mag-print ng resibo, **Print** ng lahat ng batch | **View Donations** |
| Magdagdag ng batch at maglagay ng handog sa mga bukas na batch | **Enter Donations** (o **Edit Donations**) |
| Isara o buksan muli ang batch, burahin ang batch, i-edit ang mga fund at campaign, magdagdag ng pledge, mag-refund, **Log a gift**, magbigay sa ngalan ng donor | **Edit Donations** |
| Pahina ng **Failed Gifts** | **View Donations**; kailangan ng **Edit Donations** ang **Retry** |
| **Stripe Import** | **Edit Donations**, at dapat Stripe ang provider ng simbahan |
| Giving sa record ng tao | **View Donations**; kailangan ng **Edit Donations** ang **Log a gift** |
| **Settings > Giving** at **Giving privacy** | **Edit Settings** |

Ang may **Enter Donations** pero walang **View Donation Summaries** ay makikita lamang ang **Batches** sa ilalim ng **Donations** sa menu, at ang mga batch na bukas pa lamang.

:::tip
Kung bago ka pa lang sa donasyon sa B1 Admin, magsimula sa [pag-set up ng iyong mga fund](funds.md), pagkatapos [gumawa ng unang batch](batches.md) at [magtala ng mga donasyon](recording-donations.md) dito.
:::

## Mga Susunod na Hakbang {#next-steps}

- [Recording Donations](recording-donations.md) -- maglagay ng mga donasyon sa batch
- [Giving on a Person's Record](person-giving.md) -- ang history, statement, paulit-ulit na handog at payment method ng isang donor
- [Donation Batches](batches.md) -- ayusin ang mga donasyon sa mga grupo
- [Managing Funds](funds.md) -- mag-set up at mamahala ng mga kategorya ng giving
- [Campaigns & Pledges](campaigns.md) -- subaybayan ang fundraising goal at mga pledge ng mga miyembro
- [Giving Statements](giving-statements.md) -- gumawa ng tax statement para sa mga donor
- [Online Giving Setup](online-giving-setup.md) -- ikonekta ang Stripe, Kingdom Funding o Paystack
- [Giving Settings Reference](giving-settings.md) -- bawat field sa ilalim ng Settings > Giving
- [Failed Recurring Gifts](failed-gifts.md) -- subukang muli ang mga declined na paulit-ulit na singil at habulin ang mga donor
- [Multi-Currency Support](multi-currency.md) -- mga handog at kabuuan sa higit sa isang currency
- [Stripe Import](stripe-import.md) -- mag-import ng mga online na transaksyon
- [Donation Reports](donation-reports.md) -- tingnan at i-filter ang mga buod ng donasyon
