---
title: "Mga Pumalyang Handog"
description: "Hanapin sa B1 Admin ang mga recurring at one-time na bank gift na hindi nakolekta ng payment gateway, subukan muli ang mga ito, sundan ang mga paalala sa email na natatanggap ng mga donor, at linisin ang mga pumalyang gateway event."
---

# Mga Pumalyang Handog

<div class="article-intro">

Kapag hindi masingil ang nakatakdang handog ng isang donor, o naibalik ng bangko ang one-time na bank gift -- expired na card, tinanggihang bayad, o walang laman na account -- itinatala ito ng B1 bilang pumalyang handog sa halip na tahimik na burahin. Pinagsasama-sama ng **Failed Gifts** page ang mga ito sa isang lugar para masubukan mong singilin muli o makipag-ugnayan sa donor, at nagpapadala ang B1 ng email sa donor sa ngalan mo habang hindi pa nababayaran ang handog.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permission na **View Donations** para buksan ang **Failed Gifts**, at **Edit Donations** para magamit ang **Retry**
- Iniuulat ng webhook ng iyong gateway ang mga pumalyang singil (Stripe o Kingdom Funding). Kung nakakonekta ng simbahan mo ang Stripe bago umiral ang feature na ito, buksan ang **Settings**, i-click ang edit sa **Giving**, at i-click ang **Save** nang isang beses para i-refresh ang webhook. Sa Kingdom Funding, tiyaking ipinapadala ng webhook sa Kingdom Funding control panel ang mga pumalyang transaksyon gayundin ang matagumpay (tingnan ang [Online Giving Setup](online-giving-setup.md#failed-recurring-gifts))

</div>

## Paano Napupunta ang Handog Dito

Sa tuwing susubukang kolektahin ng Stripe o Kingdom Funding ang recurring na handog at pumapalya ang bayad, sinasabi nila ito sa B1, at nagse-save ang B1 ng donasyong may status na **Failed** para sa pagsubok na iyon. Hindi isinasama sa kabuuan ng batch, sa Summary dashboard, sa kabuuan ng fund, sa progreso ng campaign, at sa giving statements ang mga pumalyang handog, kaya tanging perang dumating lamang ang binibilang ng iyong mga report. Tanging ang Stripe at Kingdom Funding ang nag-uulat ng pumalyang recurring na singil sa B1. Ang one-time na handog mula sa bank account ay nakalista rin dito kung tanggihan ito ng bangko pagkatapos ng checkout; ang one-time na handog na tinanggihan sa checkout ay hindi nagiging talaan kailanman. Sa Kingdom Funding, naitatala lamang ang pumalyang singil kapag matukoy ng B1 kung kaninong naka-save na payment method ito, dahil kung walang donor, walang taong mapapadalhan ng email at walang masusubukang muli.

## Ang Failed Gifts Page

Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu), i-expand ang **Donations**, at i-click ang **Failed Gifts** (o pumunta sa **/donations/failed**). Ibinubuod ng subtitle sa ilalim ng pamagat ng page ang listahan: "3 failed · $275 at risk". Kino-convert sa currency ng iyong simbahan ang halaga kung ginawa ang mga handog sa ibang currency.

Ipinapakita ng bawat row ang:

- **Person** -- ang donor, naka-link sa kanilang record kung makakakita ka ng mga tao, o **Anonymous**
- **Amount** -- sa currency kung saan sinubukang ibayad ang handog
- **Date** -- ang petsa ng pumalyang pagsubok
- **Gateway Message** -- ang dahilan na ibinigay ng gateway, gaya ng mensahe ng pagtanggi mula sa card issuer. Pinaikli ang mahahabang mensahe; i-hover para mabasa ang buong teksto
- **Retry** -- button para sa mga may **Edit Donations**, na lumalabas kapag kayang subukan muli ng gateway (Stripe o Kingdom Funding)

Kapag walang nakabinbin, sinasabi ng page na "No failed gifts."

## Pag-retry ng Singil

Kapag naayos na ng donor ang problema -- na-update na nila ang kanilang card sa B1.church, o nagdagdag ka ng bagong payment method para sa kanila (tingnan ang [Managing a Donor's Payment Methods](person-giving.md#managing-a-donors-payment-methods)) -- i-click ang **Retry** sa row. Sa Stripe, hihilingin ng B1 sa Stripe na singilin muli ang bukas na invoice. Sa Kingdom Funding, sisingilin ng B1 ang naka-save na card o bank account ng donor nang isang beses para sa halaga ng handog.

- Kung dumaan ang singil, magiging **Complete** ang status ng handog, aalis ito sa listahang ito, at mabibilang ito sa mga kabuuan at statement gaya ng ibang handog.
- Kung muling tinanggihan ang singil, mananatili ang row at may mensaheng lalabas sa itaas ng page: "The retry was declined.  Ask the donor to update their payment method." (o ang sariling error ng gateway).

Tanging ang mga handog na nananatiling **Failed** ang status ang maaaring i-retry, at sa gateway lamang na sumusuporta nito. Hindi mo mababago ang halaga o payment method mula sa page na ito; ang mismong recurring na handog ng donor ay ine-edit mula sa kanilang person record sa ilalim ng **Recurring**.

## Ang Natatanggap ng Donor {#what-the-donor-receives}

Awtomatikong nagpapadala ng email ang B1 sa donor, gamit ang email address sa kanilang person record, kaya karaniwang hindi mo na kailangang habulin ang unang pagkabigo:

| Kailan | Email |
|------|-------|
| Sa araw ng pagpalya ng singil | "We couldn't process your recurring gift" |
| 3 araw pagkatapos, kung hindi pa nababayaran | "Your recurring gift still hasn't gone through" |
| 7 araw pagkatapos, kung hindi pa nababayaran | "Last reminder about your recurring gift" |

Ang bawat email ay may paksang "Your Recurring Donation Needs Attention", binabanggit ang halaga at petsa ng pagsubok, sinasabing tinanggihan ng bangko o card issuer ang bayad, at may link na **Update your payment method** na nagbubukas sa **Giving** page ng donor sa iyong B1.church site. Isang beses lamang ipinapadala ang bawat paalala sa bawat pumalyang handog. Walang natatanggap ang mga donor na walang email address sa talaan, kaya tingnan ang **Gateway Message** at makipag-ugnayan sa kanila sa ibang paraan.

Kung susuko ang Stripe pagkatapos ng sarili nitong mga retry at kakanselahin ang recurring na handog, makakatanggap ang donor ng isa pang email, "Your Recurring Donation Was Canceled", na nagpapaliwanag na walang karagdagang singil ang gagawin at nag-aanyaya sa kanilang i-set up muli ang handog. Ang recurring na handog na sinadyang kanselahin mo o ng donor ay walang ipinapadalang email.

:::tip
Maaaring idagdag ng isang **Recurring gift · Created** [workflow trigger](../serving/workflows.md#triggers) ang donor sa follow-up board kapag nag-set up sila ng bagong iskedyul, na magandang paraan para kumpirmahing napalitan na ang handog na nakansela matapos ang paulit-ulit na pagkabigo.
:::

## Mga Pumalyang Gateway Event sa Batches Page {#failed-gateway-events-on-the-batches-page}

Hiwalay sa mga pumalyang handog, nagtatala ang B1 ng log ng mga problemang event na iniuulat ng iyong payment gateway. Kapag may ganito, lalabas ang isang button na **Failed events (2)** sa itaas ng **Donations > Batches**; binibilang ng numero ang mga event na hindi pa namarkahang nalutas. I-click ito para ipakita o itago ang **Failed Donations** panel sa ilalim ng listahan ng batch.

Ipinapakita ng bawat event ang uri ng event at petsa, ang **Person** na may kinalaman dito (naka-link kapag makakakita ka ng mga tao), ang pangalan ng **Event** (naka-link sa event sa dashboard ng gateway mo kapag sinusuportahan ng provider), at ang **Message** mula sa gateway. Kapag naasikaso mo na ang isang event, i-click ang **Mark as Resolved**; magiging normal na teksto mula pula ang entry at mawawala sa bilang. I-click ang **Mark as Unresolved** para buksan muli ito. Kailangan ng **Edit Donations** para i-save ang pagbabagong ito.

## Mga Nakabinbing Handog

Tumatagal ng ilang araw bago maayos ang bank (ACH) na handog. Habang naghihintay ang Stripe, lalabas ang handog sa batch nito na may **Pending** na badge at halagang kulay orange; kasama na ito sa kabuuan ng batch. Kapag naayos na ang bayad, magiging **Complete** ito nang walang anumang aksyon mula sa iyo. Kung tatanggihan ito ng bangko, magiging pumalyang handog ito at lalabas sa page na ito.

## Mga Kaugnay na Artikulo

- [Online Giving Setup](online-giving-setup.md) -- pagkonekta ng Stripe o Kingdom Funding at pag-setup ng webhook
- [Giving on a Person's Record](person-giving.md) -- baguhin ang recurring na handog o payment method ng donor
- [Donation Batches](batches.md) -- kung nasaan ang **Failed events** panel
- [Recording Donations](recording-donations.md#gift-statuses) -- ano ang ibig sabihin ng **Pending**, **Refunded**, at **Failed** sa isang handog
