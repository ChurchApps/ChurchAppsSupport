---
title: "Mga Nabigong Recurring Gift"
description: "Hanapin ang mga recurring gift na hindi nakolekta ng payment gateway sa B1 Admin, subukan muli ang mga ito, sundan ang mga reminder email na natatanggap ng mga donor, at burahin ang mga nabigong gateway event."
---

# Mga Nabigong Recurring Gift {#failed-recurring-gifts}

<div class="article-intro">

Kapag hindi masingil ang nakaiskedyul na gift ng donor -- expired na card, tinanggihang bayad, walang laman na account -- itinatala ito ng B1 bilang nabigong gift sa halip na tahimik na burahin. Pinagsasama-sama ng pahinang **Failed Gifts** ang mga ito sa iisang lugar para maiulit mo ang singil o makipag-ugnayan sa donor, at nagpapadala ang B1 ng email sa donor sa ngalan mo habang hindi pa nababayaran ang gift.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ang permission na **View Donations** para buksan ang **Failed Gifts**, at **Edit Donations** para magamit ang **Retry**
- Iniuulat ng Stripe webhooks ang mga nabigong singil. Kung ikinonekta ng iyong simbahan ang Stripe bago umiral ang feature na ito, buksan ang **Settings**, i-click ang edit sa **Giving**, at i-click ang **Save** nang isang beses para i-refresh ang webhook (tingnan ang [Online Giving Setup](online-giving-setup.md#failed-recurring-gifts))

</div>

## Paano Napupunta Dito ang Isang Gift {#how-a-gift-ends-up-here}

Sa tuwing susubukang kolektahin ng Stripe ang isang recurring gift at pumalya ang bayad, sasabihin nito sa B1, at magse-save ang B1 ng donasyong may status na **Failed** para sa pagtatangkang iyon. Hindi isinasama sa batch totals, sa Summary dashboard, sa fund totals, sa campaign progress, at sa giving statements ang mga nabigong gift, kaya tanging perang dumating ang binibilang ng iyong mga report. Tanging ang Stripe ang nag-uulat ng mga nabigong recurring charge sa B1; ang mga one-time gift na tinanggihan sa checkout ay hindi nagiging talaan kailanman.

## Ang Pahinang Failed Gifts {#the-failed-gifts-page}

Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu), i-expand ang **Donations**, at i-click ang **Failed Gifts** (o pumunta sa **/donations/failed**). Ang pamagat ng pahina ay **Failed Recurring Gifts** at ang subtitle nito ang nagbubuod ng listahan: "3 failed · $275 at risk". Kino-convert sa currency ng simbahan mo ang halaga kung ginawa ang mga gift sa ibang currency.

Ipinapakita ng bawat row ang:

- **Person** -- ang donor, naka-link sa kanilang record kung kaya mong tingnan ang mga tao, o **Anonymous**
- **Amount** -- sa currency kung saan sinubukang singilin ang gift
- **Date** -- ang petsa ng nabigong pagtatangka
- **Gateway Message** -- ang dahilan na ibinigay ng gateway, gaya ng mensahe ng pagtanggi ng card issuer. Pinaiikli ang mahahabang mensahe; i-hover para mabasa ang buong teksto
- **Retry** -- isang button para sa mga may **Edit Donations**, lumilitaw kapag kayang i-retry ng gateway mo (Stripe)

Kapag wala nang nakabinbin, sinasabi ng pahina ang "No failed recurring gifts."

## Pag-retry ng Singil {#retrying-a-charge}

Kapag naayos na ng donor ang problema -- na-update na ang card nila sa B1.church, o nagdagdag ka ng bagong payment method para sa kanila (tingnan ang [Managing a Donor's Payment Methods](person-giving.md#managing-a-donors-payment-methods)) -- i-click ang **Retry** sa row. Hihilingin ng B1 sa Stripe na kolektahin muli ang bukas na invoice.

- Kung matuloy ang singil, magbabago ang status ng gift sa **Complete**, aalis ito sa listahang ito, at binibilang na ito sa mga total at statement gaya ng ibang gift.
- Kung tanggihan muli ang singil, mananatili ang row at may mensaheng lilitaw sa itaas ng pahina: "The retry was declined.  Ask the donor to update their payment method." (o ang sariling error ng gateway).

Tanging ang mga gift na may status pa ring **Failed** ang maaaring i-retry, at tanging sa gateway na sumusuporta rito. Hindi mo mababago ang halaga o payment method mula sa pahinang ito; ang mismong recurring gift ng donor ay ine-edit mula sa kanilang person record sa ilalim ng **Recurring**.

## Ano ang Natatanggap ng Donor {#what-the-donor-receives}

Awtomatikong nagpapadala ng email ang B1 sa donor, gamit ang email address sa kanilang person record, kaya kadalasan hindi mo na kailangang habulin ang unang pagkabigo mismo:

| Kailan | Email |
|------|-------|
| Ang araw na pumalya ang singil | "We couldn't process your recurring gift" |
| 3 araw pagkatapos, kung hindi pa rin nababayaran | "Your recurring gift still hasn't gone through" |
| 7 araw pagkatapos, kung hindi pa rin nababayaran | "Last reminder about your recurring gift" |

May subject na "Your Recurring Donation Needs Attention" ang bawat email, binabanggit ang halaga at petsa ng pagtatangka, sinasabing tinanggihan ng bangko o card issuer ang bayad, at may link na **Update your payment method** na nagbubukas sa **Giving** page ng donor sa B1.church site mo. Isang beses lamang ipinapadala ang bawat reminder sa bawat nabigong gift. Walang natatanggap ang mga donor na walang email address sa record, kaya suriin ang **Gateway Message** at makipag-ugnayan sa kanila sa ibang paraan.

Kung sumuko ang Stripe pagkatapos ng sarili nitong mga retry at kanselahin ang recurring gift, isa pang email ang natatanggap ng donor, ang "Your Recurring Donation Was Canceled", na nagpapaliwanag na walang karagdagang singil at nag-iimbita sa kanilang i-set up muli ang gift. Ang recurring gift na sinadyang kanselahin mo o ng donor ay walang ipinapadalang email.

:::tip
Maaaring magdagdag ang [workflow trigger](../serving/workflows.md#triggers) na **Recurring gift · Created** ng donor sa follow-up board kapag nag-set up sila ng bagong iskedyul, na magandang lugar para kumpirmahin na napalitan na ang gift na kinansela pagkatapos ng paulit-ulit na pagkabigo.
:::

## Mga Nabigong Gateway Event sa Batches Page {#failed-gateway-events-on-the-batches-page}

Bukod sa mga nabigong gift, may log ang B1 ng mga problemang event na iniulat ng payment gateway mo. Kapag may mga ganito, lumilitaw ang button na **Failed events (2)** sa itaas ng **Donations > Batches**; binibilang ng numero ang mga event na hindi pa namarkahang resolved. I-click ito para ipakita o itago ang panel na **Failed Donations** sa ilalim ng listahan ng batch.

Ipinapakita ng bawat event ang uri ng event at petsa, ang **Person** na may kinalaman dito (naka-link kapag kaya mong tingnan ang mga tao), ang pangalan ng **Event** (naka-link sa event sa dashboard ng gateway mo kapag sinusuportahan ito ng provider), at ang **Message** mula sa gateway. Kapag naasikaso mo na ang isang event, i-click ang **Mark as Resolved**; magiging normal na teksto ang entry mula sa pula at mawawala sa bilang. I-click ang **Mark as Unresolved** para muling buksan ito. Kailangan ng **Edit Donations** para mai-save ang pagbabagong ito.

## Mga Nakabinbing Gift {#pending-gifts}

Tumatagal ng ilang araw bago maayos ang mga gift sa bangko (ACH). Habang naghihintay ang Stripe, lumilitaw ang gift sa batch nito na may badge na **Pending** at ang halaga nito sa kulay kahel; kasama na ito sa batch total. Kapag naayos na ang bayad, nagiging **Complete** ito nang walang aksyon mula sa iyo. Kung tanggihan ito ng bangko, nagiging nabigong gift ito at lumilitaw sa pahinang ito.

## Mga Kaugnay na Artikulo {#related-articles}

- [Online Giving Setup](online-giving-setup.md) -- pagkakabit ng Stripe at pag-refresh ng webhook nito
- [Giving on a Person's Record](person-giving.md) -- baguhin ang recurring gift o payment method ng donor
- [Donation Batches](batches.md) -- kung nasaan ang panel na **Failed events**
- [Recording Donations](recording-donations.md#gift-statuses) -- ano ang ibig sabihin ng **Pending**, **Refunded**, at **Failed** sa isang gift
