---
title: "Pag-import ng mga Nawawalang Regalo"
description: "Kunin ang mga regalo sa Stripe o Kingdom Funding na hindi kailanman nakarating sa B1 Admin at idagdag ang mga ito sa iyong talaan gamit ang import na preview muna, na nagmamarka sa bawat isa bilang bago, na-import na, o nilaktawan."
---

# Pag-import ng mga Nawawalang Regalo

<div class="article-intro">

Kung tumatanggap ka ng online na donasyon sa pamamagitan ng Stripe o Kingdom Funding, hinahayaan ka ng tool na Import Missing Gifts na kunin ang mga regalong natanggap ng iyong payment gateway pero hindi naitala ng B1 Admin, para nasa iisang lugar ang lahat ng datos ng giving mo. Lalo itong kapaki-pakinabang para mahuli ang anumang transaksyong hindi awtomatikong na-sync.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kumpletuhin ang [Online Giving Setup](online-giving-setup.md) para maikonekta ang Stripe o Kingdom Funding sa B1 Admin. Lumilitaw lang ang menu item na **Import Missing Gifts** at ang link sa pahinang Batches kapag ang giving gateway ng iyong simbahan ay Stripe o Kingdom Funding, at para lang sa mga taong maaaring mag-edit ng donasyon
- Tiyaking may donasyon ka sa iyong Stripe o Kingdom Funding dashboard para sa saklaw ng petsang gusto mong i-import

</div>

## Paano Ito Gumagana

Ang proseso ng pag-import ay may dalawang hakbang: una mong ipo-preview kung ano ang ii-import, pagkatapos ay kukumpirmahin ang pag-import. Ang dry-run na paraang ito ay nagbibigay-daan sa iyong suriin ang lahat bago gumawa ng anumang datos.

## Pag-import ng mga Transaksyon

1. Sa **B1 Admin**, pumunta sa **Donations > Import Missing Gifts**. (Maaari mo ring i-click ang **Import missing gifts** sa itaas ng pahinang **Batches**.)
2. Bubukas ang pahinang **Import Missing Gifts**.
3. Sa ilalim ng **Select Date Range**, itakda ang **Start Date** at **End Date** para sa mga transaksyong gusto mong i-import. Nagsisimula ang saklaw sa Enero 1 ng taong ito hanggang ngayong araw.
4. I-click ang **Preview** para magpatakbo ng dry-run na pagsusuri. Mananatiling naka-disable ang **Import Missing** hangga't walang nahahanap na bagong transaksyon ang preview, at ang pagbabago ng alinmang petsa ay nag-aalis ng preview para maunang i-preview ang bagong saklaw.

:::info Gaano kalayo ang naaabot ng Stripe
Para sa Stripe, umaabot ang listahan hanggang Pebrero 1, 2026 para sa one-time na regalo. Maaari lamang i-import ang paulit-ulit na regalo para sa humigit-kumulang huling 30 araw, dahil ganoon katagal iniingatan ng Stripe ang mga record na kailangan ng B1 para sa mga ito. Ang mas lumang paulit-ulit na charge ay lumalabas bilang **Skipped** kahit hindi ito naitala ng B1, kaya tingnan ang record ng donor at [idagdag ang regalo nang manu-mano](recording-donations.md) kung wala ito.
:::

## Pagsuri sa Preview

Nakalista sa preview ang bawat transaksyon kasama ang **Event ID** nito (ang Stripe event, o ang transaction ID ng Kingdom Funding), **Type**, **Amount**, **Date**, at **Status**:

- **New** -- Hindi pa ito na-import at isasama kung magpapatuloy ka.
- **Already Imported** -- Umiiral na ang transaksyong ito sa B1 Admin at lalaktawan. Tatlong paraan ang pagtutugma ng B1: naproseso na ang event o transaksyon, nasa isang regalo ang transaction ID (ganito nakikilala ang mga regalo sa bangko na pumapasok pagkalipas ng ilang araw; ang column na **Notes** ay nagsasabing "Matched existing donation by transaction id"), o may umiiral nang regalong may parehong halaga, petsa, at donor ("Matched existing donation by amount/date/person").
- **Skipped** -- hindi ii-import ang transaction na ito. Ipinapaliwanag ng column na **Notes** ang dahilan:
  - "Subscription event - handled by invoice.paid" (Stripe lang): ang charge ay bahagi ng paulit-ulit na regalo. Dalawang beses itong iniuulat ng Stripe, minsan bilang charge at minsan bilang bayad na invoice, at itinatala ng B1 ang invoice.
  - "Refunded in Stripe - not imported" o "Disputed in Stripe - not imported": ibinalik ang ilan o lahat ng pera, o kinukuwestiyon ng bangko ng donor ang bayad. Kung dapat mabilang ang bahagi ng regalo, [idagdag ito nang manu-mano](recording-donations.md).
  - "Event registration payment": bayad para sa event ang transaction, hindi regalo.

Hindi kailanman nakalista ang mga failed charge.

May buod sa itaas na nagpapakita ng kabuuang **Total** ng mga event at kung ilan ang **New**, **Already Imported**, at **Skipped**. Kung may event na hindi mabasa, lilitaw ang bilang ng **Errors** at ipapakita ng row ng event ang mensahe sa column na **Notes**.

:::info
Hindi gumagawa ng anumang talaan ang hakbang ng preview. Ito ay read-only na pagsusuri para makita mo kung ano ang mangyayari bago ka magpatuloy.
:::

## Pagkumpleto ng Pag-import

1. Suriin ang mga resulta ng preview at ang kabuuan ng buod.
2. I-click ang **Import Missing** para i-import ang lahat ng transaksyong may markang **New**.
3. Pagkatapos makumpleto ang pag-import, magiging **Import Results** ang listahan: bawat transaksyong naidagdag ay magpapakita ng **Imported**, at dadagdag ang buod ng bilang na **Imported**. Ang transaksyong hindi ma-save ay magpapakita ng **Error** na may dahilan sa **Notes**; tuloy pa rin ang pag-import ng iba.

Ang mga regalong na-import ay itinatala sa ilalim ng taong naka-link sa Stripe customer o sa saved payment method ng Kingdom Funding (o bilang anonymous kapag wala, para maitalaga mo ang donor pagkatapos), sa kasalukuyang batch, at walang pangalang **Entered by**. Ang regalo sa Kingdom Funding ay mapupunta sa mga fund ng paulit-ulit na regalo ng donor kapag may ganoon sila, at sa General Fund kung wala.

## Mga Tip sa Paggamit ng Import Missing Gifts

- Patakbuhin ang import nang regular (lingguhan o buwanan) para panatilihing updated ang iyong mga talaan.
- Kung may transaksyong nagpapakitang **Already Imported**, ibig sabihin may tugmang talaan na sa B1 Admin -- hindi na kailangang gawin ang anuman.
- Gamitin ang filter ng saklaw ng petsa para tumutok sa partikular na panahon kung naghahanap ka ng ilang transaksyon.

:::tip
Pagkatapos mag-import, bisitahin ang pahinang [Batches](batches.md) para suriin na tama ang paglabas ng mga na-import na donasyon at tumutugma ang mga kabuuan sa nakikita mo sa iyong Stripe o Kingdom Funding dashboard.
:::

## Mga Susunod na Hakbang

- Tingnan ang [Donation Reports](donation-reports.md) para suriin ang mga na-import na transaksyon kasama ng iba pang datos ng giving
- Siguraduhing nasa tamang [funds](funds.md) ang mga na-import na donasyon para sa tumpak na [giving statements](giving-statements.md)
