---
title: "Mga Donasyon"
description: "Itala, ayusin, at mag-ulat ng pagbibigay ng simbahan sa B1 Admin, mula sa mga batch, fund at campaign hanggang sa taunang statement at online na regalo."
---

# Mga Donasyon

<div class="article-intro">

Ibinibigay ng seksyong Donations sa B1 Admin ang lahat ng kailangan mo para pamahalaan ang pagbibigay ng simbahan mo. Mula sa pagtatala ng lingguhang handog hanggang sa pagbuo ng taunang tax statement, nasa iisang lugar ang lahat ng kagamitan mo sa donasyon para manatiling nasa tamang landas ang pananalapi ng simbahan mo.

</div>

## Mga Sub-Section

Makikita mo ang mga sumusunod na page sa seksyong Donations:

### Summary

Ibinibigay ng **Summary** page ang visual na pangkalahatang-tanaw ng lahat ng aktibidad sa pagbibigay. Nagpapakita ito ng mga chart at na-filter na ulat para mabilis mong makita ang mga trend ng donasyon sa buong simbahan. Tingnan ang [Donation Reports](donation-reports.md) para sa mas detalyadong impormasyon tungkol sa paggamit ng summary at mga tool ng ulat.

### Batches

Hinahayaan ka ng **[Batches](batches.md)** na pagsama-samahin ang mga donasyon — halimbawa, lahat ng tseke at cash na kinolekta tuwing handog sa Linggo. Sinusubaybayan ng bawat batch ang bilang ng donasyon at kabuuang halaga nito para madaling i-reconcile. Kapag nabilang na ang isang batch, maaaring isara ito ng sinumang may **Edit Donations** para hindi na mabago ng mga volunteer sa pagbibilang. Ang mga volunteer na may **Enter Donations** lamang ay nakikita ang mga bukas na batch, nabubuksan ang mga ito, at nakapagpapasok ng mga regalo sa mga ito, nang hindi nakikita ang mga saradong batch o ang iba pang bahagi ng seksyong Donations.

### Funds

Inuuri ng **[Funds](funds.md)** ang mga donasyon mo ayon sa layunin. Karaniwang halimbawa ang General Fund, Building Fund, at Missions. Maaari mong markahan ang bawat fund kung tax-deductible ito o hindi.

### Campaigns

Sinusubaybayan ng **[Campaigns](campaigns.md)** ang isang kampanya sa pangangalap ng pondo tungo sa isang layunin, kasama ang mga pangako ng miyembro at ang aktwal na mga regalo sa fund ng kampanya.

### Giving Statements

Gumagawa ang pahinang **[Giving Statements](giving-statements.md)** ng taunang giving statement para sa mga donor mo. Maaari kang mag-download ng bawat CSV file nang paisa-isa, o mag-print ng lahat ng statement nang sabay-sabay.

### Failed Gifts

Inililista ng **[Failed Gifts](failed-gifts.md)** ang mga paulit-ulit na online na regalo na hindi nakolekta ng payment gateway, kasama ang donor, halaga, petsa at mensahe ng gateway, at isang button na **Retry**. Pinapaalalahanan ng B1 ang donor sa pamamagitan ng email habang hindi pa nababayaran ang regalo.

### Import Missing Gifts

Kung tumatanggap ka ng online na donasyon sa pamamagitan ng Stripe o Kingdom Funding, hinahayaan ka ng tool na **[Import Missing Gifts](stripe-import.md)** na kunin ang mga regalong natanggap ng gateway pero hindi naitala ng B1 Admin, para nasa iisang sistema ang lahat.

## Pagbibigay sa Record ng Isang Tao

Sa labas ng seksyong Donations, bawat person record sa **People** ay may **Donations** card na nagpapakita ng pagbibigay ngayong taon at isang buong giving view sa likod nito: bawat regalong nakatala, isang printable na **Statement** para sa anumang taon, isang **CSV** export, at mga tool para magbigay sa ngalan ng donor at pamahalaan ang kanyang mga paulit-ulit na regalo at naka-save na paraan ng pagbabayad. Tingnan ang [Giving on a Person's Record](person-giving.md).

## Online Giving

Nakikipag-integrate ang B1 Admin sa **Stripe**, **Kingdom Funding**, **Paystack** at **PawaPay** (mobile money) para tumanggap ng online na donasyon. Kapag na-configure na, maaaring magbigay ang mga miyembro sa pamamagitan ng B1.church site mo, at awtomatikong lumalabas sa mga rekord mo ang mga donasyong iyon. Tingnan ang [Online Giving Setup](online-giving-setup.md) para makapagsimula, at ang [Giving Settings Reference](giving-settings.md) para sa kung ano ang ginagawa ng bawat field sa ilalim ng **Settings > Giving**.

## Sino ang Makakakita ng Ano {#who-can-see-what}

Kinokontrol ng mga pahintulot na **Donations** sa [Roles & Permissions](../settings/roles-permissions.md) ang access sa seksyong Donations:

| Pahina o aksyon | Kinakailangang pahintulot |
|----------------|-------------------|
| **Summary** dashboard, listahan ng **Funds**, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| **Lapsed Givers** view, ang mga regalo sa Giving Statements page | **View Donations** |
| Listahan ng **Batches** | **View Donation Summaries**; ang **Enter Donations** lamang ay nakakakita ng mga bukas na batch, walang **Print** o **Export** |
| Buksan ang isang batch at makita ang mga regalo nito | **View Donations**, o **Enter Donations** habang bukas ang batch |
| Detalye ng isang fund, **Giving Link** ng isang fund, mag-print ng resibo, **Print** ng lahat ng batch | **View Donations** |
| Magdagdag ng batch at magpasok ng regalo sa mga bukas na batch | **Enter Donations** (o **Edit Donations**) |
| Isara o buksang muli ang batch, burahin ang batch, mag-edit ng funds at campaigns, magdagdag ng pangako, mag-refund, **Log a gift**, magbigay sa ngalan ng donor | **Edit Donations** |
| Pahina ng **Failed Gifts** | **View Donations**; ang **Retry** ay nangangailangan ng **Edit Donations** |
| **Import Missing Gifts** | **Edit Donations**, at dapat Stripe o Kingdom Funding ang provider ng simbahan |
| Pagbibigay sa record ng tao | **View Donations**; ang **Log a gift** ay nangangailangan ng **Edit Donations** |
| **Settings > Giving** at **Giving privacy** | **Edit Settings** |

Ang may **Enter Donations** pero walang **View Donation Summaries** ay nakikita lamang ang **Batches** sa ilalim ng **Donations** sa menu, at ang mga batch lamang na bukas pa.

:::tip
Kung bago ka sa donasyon sa B1 Admin, magsimula sa [pag-set up ng iyong mga fund](funds.md), pagkatapos [gumawa ng unang batch](batches.md) at [magtala ng mga donasyon](recording-donations.md) dito.
:::

## Mga Susunod na Hakbang

- [Recording Donations](recording-donations.md) -- magpasok ng mga donasyon sa isang batch
- [Giving on a Person's Record](person-giving.md) -- kasaysayan, statement, paulit-ulit na regalo at paraan ng pagbabayad ng isang donor
- [Donation Batches](batches.md) -- ayusin ang mga donasyon sa mga pangkat
- [Managing Funds](funds.md) -- mag-set up at mamahala ng mga kategorya ng pagbibigay
- [Campaigns & Pledges](campaigns.md) -- subaybayan ang layunin ng kampanya at mga pangako ng miyembro
- [Giving Statements](giving-statements.md) -- gumawa ng tax statement para sa mga donor
- [Online Giving Setup](online-giving-setup.md) -- ikonekta ang Stripe, Kingdom Funding, Paystack o PawaPay
- [Giving Settings Reference](giving-settings.md) -- bawat field sa ilalim ng Settings > Giving
- [Failed Gifts](failed-gifts.md) -- subukang muli ang mga na-decline na paulit-ulit na singil at mag-follow up sa mga donor
- [Multi-Currency Support](multi-currency.md) -- mga regalo at kabuuan sa higit sa isang currency
- [Import Missing Gifts](stripe-import.md) -- mag-import ng mga online na transaksyon
- [Donation Reports](donation-reports.md) -- tingnan at i-filter ang mga buod ng donasyon
