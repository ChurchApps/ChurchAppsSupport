---
title: "Giving sa Record ng Isang Tao"
description: "Tingnan ang buong kasaysayan ng pagbibigay ng donor sa B1 Admin, i-print ang kanilang statement, i-export ito, at pamahalaan ang kanilang paulit-ulit na regalo at naka-save na paraan ng pagbabayad mula sa record ng tao."
---

# Giving sa Record ng Isang Tao

<div class="article-intro">

May seksyon ng giving ang bawat record ng tao sa B1 Admin. Ipinapakita nito kung ano ang naibigay ng tao (at ng kanyang household) ngayong taon, nabubuksan sa isang buong ledger ng bawat regalong nasa file, at hinahayaan ang staff na mag-print ng statement, mag-export ng kasaysayan, magbigay sa ngalan ng donor, at asikasuhin ang mga paulit-ulit na regalo at naka-save na paraan ng pagbabayad ng donor -- lahat nang hindi umaalis sa record.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na **View Donations** para makita ang giving sa record ng tao. Kailangan din ng **Log a gift** ang **Edit Donations** (tingnan ang [Sino ang Maaaring Makakita ng Ano](index.md#who-can-see-what))
- Kailangang [naka-set up](online-giving-setup.md) ang online giving para gumana ang mga tool na **Give**, **Recurring**, at **Payment methods**; gumagana ang kasaysayan, statement, at CSV para sa mga regalong cash at check din

</div>

## Ang Donations Card {#the-donations-card}

Buksan ang isang tao sa **People**. Kabilang sa mga card sa kanyang record ay ang **Donations**. Ipinapakita nito ang:

- Ang kabuuan ngayong taon, kasunod ang "in 2026 · 12 gifts". Kung may kasamang ibang miyembro ng household ang tao, sakop ng kabuuan ang bawat miyembro ng household at nagdadagdag ang linya ng "whole household".
- Isang maikling table ng pinakabagong regalo ngayong taon (hanggang lima) na may **Date**, **Fund**, at **Amount**. Kapag higit sa isang miyembro ng household ang nagbigay, may column na **Given by** na nagpapangalan sa nagbigay. Sa ilalim ng table, sinasabi ng "showing latest 5" kung may mas marami pa.
- Mga link sa **Log a gift** (kung mayroon kang **Edit Donations**; tingnan ang [Pag-log ng Regalo mula sa Record ng Isang Tao](recording-donations.md#logging-a-gift-from-a-persons-record)), **All years**, at **2026 statement**, na nagbubukas ng statement ngayong taon sa print view.

Kung walang nagbigay sa household ngayong taon, sinasabi ng card ang "No gifts recorded in 2026." (o "No household gifts recorded in 2026.") at, kung may mas lumang pagbibigay, "Last gift Mar 3, 2025." para malaman mo ang pagkakaiba ng donor na tumigil na sa pagbibigay sa taong hindi pa kailanman nagbigay.

:::info
Kung na-on ng simbahan mo ang [Giving Privacy](../settings/church-settings.md#giving-privacy), sinasabi ng card ang "Giving is hidden on person records." at nagpapakita ng link na **Show giving** sa halip na mga halaga. I-click ito para i-load ang giving ng taong ito; muli itong maitatago kapag nagbukas ka ng ibang record.
:::

## Ang Giving View {#the-giving-view}

I-click ang **All years** para buksan ang buong giving view ng tao. Ibinabalik ka ng link na **Back** sa itaas sa record, at nasa tabi nito ang **Log a gift** para sa mga may **Edit Donations**.

Ipinapakita ng ledger na **Giving**:

- Isang headline na kabuuan para sa piniling taon at isang linya ng buod gaya ng "14 gifts in 2026 · $8,450.00 since 2019" -- ang ikalawang halaga ay ang lahat ng nasa file para sa taong ito.
- Mga button na **Year** para sa bawat taong nagbigay ang tao, kasama ang kasalukuyang taon at **All years**. Nagbubukas ang view sa kasalukuyang taon, o sa pinakahuling taong may regalo kung wala ngayong taon. Kung hindi nagsisimula sa Enero ang statement year mo, ang mga button ay gumagamit ng mga statement year gaya ng **2025–2026** (tingnan ang [Statement Year Start Month](giving-statements.md#statement-year-start-month)).
- Ang mga regalo para sa taong iyon, isang row bawat pondong napuntahan ng regalo, na may **Batch** (link na **View batch** na nagbubukas ng batch kung saan naitala ang regalo), **Date**, **Method** (may check number o card digit), **Fund**, **Notes**, at **Amount**. Kasama rito ang mga regalo sa mga non-deductible na pondo, kahit inaalis ang mga ito sa mga statement.

Sa tabi ng headline ay ang mga aksyon:

- **Statement** -- nagpi-print ng giving statement para sa piniling taon (nakatago sa **All years**). Nagbubukas ang statement sa print view na may mga button na **Print** at **Close**, at bumabalik sa record pagkatapos mong mag-print. Pareho ito ng layout sa [Giving Statements](giving-statements.md#whats-on-a-statement).
- **CSV** -- nagda-download ng mga regalong ipinapakita bilang `2026_donations.csv` (o `all_donations.csv`) na may mga column na amount, donationDate, fundName, method, methodDetails, at notes.
- **Give** -- magbigay sa ngalan ng donor (ipinapakita lamang kapag may nakakonektang giving provider).
- **Recurring** -- ang mga nakaiskedyul na regalo ng donor.
- **Payment methods** -- ang mga naka-save na card at bank account ng donor.

Bawat isa sa huling tatlo ay bumubukas kapalit ng ledger, na may link na pabalik na **Giving** para bumalik.

## Pagbibigay sa Ngalan ng Donor {#giving-on-a-donors-behalf}

Gamitin ang **Give** kapag tumawag ang donor para magbigay gamit ang card o humiling na singilin mo ang card na nasa file nila.

1. I-click ang **Give**. Piliin ang **Make a Donation** para sa isahang regalo o **Make a Recurring Donation** para sa iskedyul.
2. Pumili ng naka-save na paraan ng pagbabayad, o piliing maglagay ng bagong card. Kapag naka-check ang kahong **Save this card for future donations**, mananatili ang bagong card sa record ng donor para sa susunod.
3. Para sa paulit-ulit na regalo, itakda ang **Start Date** at **Frequency** (**Weekly**, **Bi-Weekly**, **Monthly**, **Quarterly**, o **Annually**).
4. Sa ilalim ng **Fund**, ilagay ang halaga para sa bawat pondo, gamit ang **Add More** para hatiin ang regalo. Tanging ang mga pondong may markang **Visible to Donors** ang iniaalok dito, gaya ng sa giving page.
5. Kung gustong sagutin ng donor ang processing fee, lagyan ng check ang kahon na nagsasabing "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation." (Kung pinipilit ng simbahan ang mga fee, sa halip ay "Transaction fees of ... are applied." ang ipapakita ng form; tingnan ang [Giving Settings](giving-settings.md#transaction-fee-switch).) Nag-a-update ang **Total Donation Amount** habang nagpapatuloy ka.
6. Magdagdag ng anumang **Notes**, pagkatapos i-click ang **Preview Donation**. Nakalista sa preview ang donor, **Donation Type**, **Donation Date** o **Starting On**, **Funds**, **Donation Method**, anumang **Transaction Fee**, at ang **Total**. I-click ang **Donate** para singilin ang card.

Sinisingil ang regalo sa pamamagitan ng iyong provider at naitatala sa ilalim ng donor gaya ng ibang online na regalo, at ang email address ng donor ang tumatanggap ng awtomatikong thank-you email (tingnan ang [Donor Emails](online-giving-setup.md#donor-emails)).

:::warning
Ang pagbibigay sa ngalan ng iba ay nangangailangan ng **Edit Donations**. Kung wala nito, itatala ng B1 ang regalo sa *sarili mong* person record, hindi sa donor, kahit binuksan mo ang form mula sa kanilang pahina. Dapat hindi bababa sa 0.50 sa currency mo ang halaga.
:::

## Pamamahala ng mga Paulit-ulit na Regalo ng Donor {#managing-a-donors-recurring-gifts}

I-click ang **Recurring** para buksan ang **Recurring Donations**. Ipinapakita ng bawat nakaiskedyul na regalo ang **Start Date**, **Amount** (bawat pondo at ang **Total**), **Interval** ("Every 1 month", "Every 2 weeks", at iba pa), at **Payment Method** (card o pangalan ng bangko at huling apat na digit; "Payment method not found." kung inalis na ang paraang sinisingilan).

Nakadepende sa iyong provider ang mga icon sa bawat row:

- **Edit** (lapis) -- ipinapakita para sa Stripe kapag may kahit isang naka-save na paraan ng pagbabayad ang donor. Hinahayaan ka ng form na **Edit Recurring Donation** na baguhin ang **Method** (aling naka-save na card o bank account ang sisingilin) at ang **Frequency**. I-click ang **Save**, o ang **Delete** para kanselahin ang regalo mula rito. Hindi mababago ang halaga at mga pondo; para baguhin ang mga ito, kanselahin ang regalo at mag-set up ng bago gamit ang **Give**.
- **Pause** / **Resume** -- Stripe lamang. Itinitigil ng pag-pause ang mga singil hanggang i-resume; ang naka-pause na regalo ay may markang **Paused**. Kapwa humihingi ng kumpirmasyon ang dalawa.
- **Cancel** (trash can) -- available sa lahat ng provider. Kumpirmahin ang "Are you sure you want to cancel this recurring donation?" at kakanselahin ang iskedyul sa provider at aalisin sa listahan.

Ang pagpalit, pag-pause, o pagkansela ng paulit-ulit na regalo ng ibang tao ay nangangailangan ng **Edit Donations**. Maaaring kanselahin ngunit hindi i-edit o i-pause ang mga iskedyul ng Kingdom Funding at Paystack. Nawawala rin sa listahang ito ang iskedyul ng Stripe na mismong kinansela ng Stripe pagkatapos ng paulit-ulit na nabigong singil; tingnan ang [Mga Nabigong Paulit-ulit na Regalo](failed-gifts.md).

## Pamamahala ng mga Paraan ng Pagbabayad ng Donor {#managing-a-donors-payment-methods}

I-click ang **Payment methods** para buksan ang **Payment Methods**, isang listahan ng mga naka-save na card at bank account ng donor na may huling apat na digit ("No saved payment methods." kapag wala). Lumalabas lamang ang listahan kapag kayang mag-imbak ng paraan ng pagbabayad ng iyong provider (Stripe, Kingdom Funding, o Paystack); sa PayPal, walang laman ang view.

- I-click ang **+** na button at piliin ang **Add Card** o **Add Bank Account** (iniaalok ang bank account para sa Stripe at Kingdom Funding). Ilagay ang detalye sa form na bumubukas at i-save.
- Ang bank account na naidagdag nang walang instant verification ay nagpapakita ng link na **Verify Account** hanggang mailagay ang micro-deposit amount ng donor.
- I-click ang **Edit** (lapis) sa isang paraan para i-update ito (Stripe) o i-**Delete** ito. Humihingi ng kumpirmasyon ang pagbura.

Lumilitaw ang mga kontrol sa pagdagdag at pag-edit para sa mga taong may permiso na **Edit Settings** (at para sa taong tumitingin sa sarili niyang record); ang pag-save o pagbura ng paraan sa ngalan ng iba ay nangangailangan din ng **Edit Donations**.

:::info
Hindi maaaring burahin ang card o bank account na sinisingilan ng isa sa mga aktibong paulit-ulit na regalo ng donor. Makikita mo ang "This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one." Baguhin muna ang **Method** ng paulit-ulit na regalo, o kanselahin ito. Para sa PayPal, hindi ito matingnan ng B1 kaya tutuloy ang pagbura.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Recording Donations](recording-donations.md) -- mag-log ng cash, check, at in-kind na regalo, kasama ang **Log a gift** mula sa person record
- [Giving Statements](giving-statements.md) -- mga year-end statement para sa bawat donor, at kung ano ang laman ng statement
- [Failed Recurring Gifts](failed-gifts.md) -- mga paulit-ulit na singil na hindi nakolekta ng gateway
- [Online Giving Setup](online-giving-setup.md) -- ikonekta ang provider para makapagbigay online ang mga miyembro
- [Donation History sa B1.church](../../b1-church/giving/donation-history.md) -- ang nakikita ng donor sa sarili nilang Giving page
