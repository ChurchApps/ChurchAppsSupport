---
title: "Pagkumpleto ng Check-In"
description: "Tapusin ang kiosk check-in ng isang pamilya sa B1 Checkin, kasama ang mga limitasyon ng kuwarto, pag-print ng label, security code sa pagkuha, at kung ano ang susunod na gagawin ng app."
---

# Pagkumpleto ng Check-In

<div class="article-intro">

Kapag na-review mo na ang iyong sambahayan at nagawa mo na ang anumang kinakailangang pagtatalaga sa grupo, handa ka nang tapusin ang check-in. Ito ang huling hakbang sa daloy ng kiosk -- isinusumite ng app ang attendance, nagpi-print ng mga label, at nire-reset ang sarili para sa susunod na pamilya.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- [Suriin ang iyong sambahayan](./household-review.md) sa screen ng pagsusuri ng sambahayan
- [Magtalaga ng mga grupo](./group-assignment.md) sa sinumang miyembro ng pamilya na kailangang mag-check in sa isang partikular na klase o programa
- Opsyonal na [magdagdag ng mga bisita](./adding-guests.md) na kasama ng iyong pamilya

</div>

## Paano Mag-Check In

1. Mula sa **screen ng pagsusuri ng sambahayan**, i-tap ang **Check In** sa ibaba ng screen. Ipinapakita ng button kung ilan ang napili, halimbawa **Check In -- 3**.
2. Ipinapadala ng app ang datos ng attendance sa server at ipinapakita ang **Confirming check-in…** hanggang kumpirmahin ito ng server. Pagkatapos, ipinapakita nito ang hakbang na **Done**: berdeng checkmark, **You're all set!**, **Have a great service.**, at ang mga larawan at unang pangalan ng lahat ng nag-check in.

Ayun lang ang kailangan. Naitala na ang attendance ng iyong pamilya.

Kung may sinumang napili mo na ang nag-check in para sa serbisyong ito ngayong araw, unang lilitaw ang isang **Already Checked In** na window at ipapakita nito ang kanilang pangalan. I-tap ang **Check In Again** para i-save ang bago nilang pinili ng grupo, o ang **Cancel** para bumalik sa screen ng sambahayan. Ang muling pag-check in ay ina-update ang check-in na mayroon na sila sa halip na magdagdag ng pangalawa.

Ang batang nasundo na ay babalik na walang napiling kuwarto. Kung babalik sila, pumili ng kuwarto para muli silang i-check in. Nananatili sa talaan ang naunang check-in at pagsundo.

## Punong Kuwarto at Ratio ng Boluntaryo {#full-rooms-and-volunteer-ratios}

Kung na-configure ng iyong simbahan ang [mga limitasyon sa kaligtasan](../../b1-admin/attendance/checkin-safety.md) sa mga kuwarto nito, sinusuri ito ng server bago i-save:

- Kung ang napiling kuwarto ay **puno o sarado**, hindi matutuloy ang check-in at pangalan ng kuwarto ang ipapakita ng app para makapili ka ng iba.
- Kung may [iskedyul ng check-in](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) ang oras ng serbisyo at hindi pa bukas ang check-in window nito ngayon, tatanggihan din ang check-in sa mga kuwarto ng oras ng serbisyong iyon. Ipapakita ng screen na **Can't check in yet** ang kuwarto kasama ang dahilang "check-in isn't open right now"; i-tap ang **Change Rooms** para pumili ng ibang oras ng serbisyo o grupo. (Ang mga oras ng serbisyong sarado na ay makikita bilang **Closed** sa [screen ng sambahayan](./household-review.md) at hindi mapipili, kaya kadalasan makikita mo lamang ito kung nagsara ang window habang may ginagawang check-in.)
- Ang sambahayang nag-check in para sa naunang oras ng serbisyo ay maaaring bumalik sa ibang pagkakataon at magdagdag ng bukas na oras ng serbisyo, kahit sarado na ang naunang window. Mananatili ang kanilang mga dating check-in at hindi nito gagawing tanggihan ang bagong check-in. Ganoon din kapag may kuwartong isinara ng staff pagkatapos mag-check in ang sambahayan: nananatiling naka-check in ang mga taong nasa kuwartong iyon ngayong araw, at tanging ang mga bagong check-in dito ang natatanggihan.
- Kapag nag-check in ang isang pamilya, paunang pinupunan ng app ang mga kuwartong ginamit nila noong nakaraan. Ang kuwartong isinara na ng staff para sa check-in, o oras ng serbisyong hindi bukas ang check-in ngayon, ay hindi isinasama sa mga paunang pinunang pagpipiliang iyon, kaya pumili ng ibang kuwarto para sa taong iyon kung kinakailangan.
- Kung kulang sa boluntaryo ang kuwarto ng mga bata para sa ratio nito, nakadepende ang mangyayari sa kung paano na-configure ng iyong simbahan ang [pagpapatupad ng ratio](../../b1-admin/attendance/checkin-safety.md#choosing-warn-vs-block). Sa **Warn**, ipinapakita ng window na **Volunteer ratio warning** kung aling kuwarto ang mas mababa sa ratio nito; i-tap ang **Check In Anyway** para magpatuloy o **Change Rooms** para bumalik. Sa **Block**, nakalista ang kuwarto sa screen na **Can't check in yet** bilang "needs another volunteer".

Walang naitatala habang tinatanggihan ang check-in, kaya maaari kang magpalit ng kuwarto at subukan muli nang hindi gumagawa ng duplicate.

## Pag-print ng Label {#label-printing}

Kung may naka-configure na network printer, awtomatikong nagpi-print ang app ng mga label kapag nakumpirma na ng server ang check-in. Ipinapakita ng success screen ang **Printing your name tags...** habang ginagawa ito, at **Name tags printed** kapag naipadala na ang mga label sa printer.

- **Name label** ang ipinpi-print para sa bawat taong nakatalaga sa grupong may naka-enable na **Print Nametag** na setting. Kasama sa name label ang pangalan ng tao, ang kanilang pagtatalaga sa grupo, at impormasyon tungkol sa allergy o mga tala, kung mayroon sa rekord.
- **Parent pickup slip** ang ipinpi-print kapag may sinumang nag-check in na nasa grupong may naka-enable na **Parent Pickup** na setting. Nilalaktawan ang mga nag-check in bilang **Volunteer**, kaya hindi makakatanggap ng pickup slip ang isang childcare worker na naglilingkod sa kuwartong may Parent Pickup. Nakalista sa pickup slip ang mga bata, ang kanilang pagtatalaga sa grupo, at isang natatanging **4-character na security code**.

:::info
Lumilitaw ang parehong security code sa name label ng bata at sa pickup slip ng magulang. Sa oras ng pagkuha, itinutugma ng mga boluntaryo ang mga code para matiyak na tamang nasa hustong gulang ang kumukuha sa bawat bata.
:::

Ang security code ay ginagawa nang bago para sa bawat check-in, at gumagamit lamang ito ng mga katinig at numero (hindi kasama ang mga patinig upang maiwasan ang pagbuo ng hindi angkop na mga salita).

Kung dinisenyo ng simbahan mo ang sarili nilang nametag sa [Label Designer](../../b1-admin/attendance/labels.md), maaari rin nilang i-print ang **Age**, **Grade**, at **Birth Date** ng bata, ang kanilang **Check-in Type** (Member, Guest, o Volunteer), at ang pangalan at numero ng telepono ng nasa hustong gulang na nag-check in sa kanila.

:::warning
Kung hindi nagpi-print ang mga label, buksan ang Admin Settings sa pamamagitan ng pag-tap sa **church logo** nang pitong beses, pagkatapos i-tap ang **Change Printer** para suriin ang koneksyon ng printer. Tingnan ang [Printer Setup](../getting-started/printer-setup.md) para sa mga hakbang sa pag-troubleshoot.
:::

## Mga Milestone ng Attendance

Binibilang ng server kung ilang sunod-sunod na linggo nang dumadalo ang bawat tao sa serbisyo. Kapag umabot ang isang tao sa multiple ng lima -- 5, 10, 15 linggo at iba pa -- nagdiriwang ang success screen gamit ang confetti at banner na **Weeks in a Row!**, at nananatili nang kaunti pa para makita ito ng pamilya. Walang kailangang i-configure; awtomatiko itong nangyayari.

## Kung May Magkamali {#if-something-goes-wrong}

**Hindi makumpirma ang check-in.** Kung mawalan ng koneksyon ang kiosk o hindi sumagot ang server, ipinapakita nito ang **Check-in unconfirmed** -- *Keep children with you. Ask staff to verify attendance before trying again.* -- at walang magpi-print na label. I-tap ang **Back to lookup** (bumabalik din doon ang kiosk nang kusa). Maaaring na-save o hindi ang check-in, kaya hanapin muli ang pamilya: ang sinumang na-save na ay magpapakita ng **Already checked in** sa household screen. I-check in lamang ang mga nawawala. Tingnan ang [Troubleshooting and Offline Behavior](../getting-started/troubleshooting.md).

**Hindi nagpi-print ang mga label.** Kung na-save ang check-in pero hindi maipadala ang mga label sa printer, lilitaw ang isang window na **Labels need attention**: *Check the printer before retrying. Some labels may have printed. Retrying sends the entire set again.* I-tap ang **Retry printing** pagkatapos ayusin ang printer, o ang **Continue without printing** para tapusin nang walang label -- nananatiling naitala ang check-in sa alinmang paraan. Sundin ang pamamaraan ng iyong simbahan para sa nawawala o dobleng label; maaaring [i-reprint ng boluntaryo ang mga ito](./checking-out.md#reprinting-labels) sa ibang pagkakataon mula sa Assisted Check-in o Checkout station. Kapag tumatakbo ang kiosk sa web browser, na hindi kayang mag-print, sasabihin ng window na kailangan ng native station ang pag-print.

## Ano ang Mangyayari Pagkatapos ng Check-In

- Kung may naka-configure na printer, ipi-print ng app ang lahat ng label at pagkatapos ay awtomatikong babalik sa **lookup screen**, handa para sa susunod na pamilya.
- Kung walang naka-configure na printer, awtomatikong babalik din ang app sa **lookup screen**.

Sa alinmang kaso, mananatili ang success screen nang hindi bababa sa 6 na segundo mula nang lumitaw ito (8 segundo kapag ipinagdiriwang nito ang milestone ng attendance ng isang tao), upang makita ng mga pamilya na gumana ang check-in. Kung mas matagal ang pag-print kaysa roon, babalik ang app mga isa at kalahating segundo pagkatapos matapos ang pag-print.

Ipinapakita ng progress bar na **Returning to start...** sa ibaba kung kailan magre-reset ang kiosk. Hindi mo kailangang mag-tap ng anuman para makabalik sa lookup screen -- awtomatiko itong hinahawakan ng app. Kapag nakita na ang screen nang sandali, maaari mo itong i-tap para agad bumalik; ang tap sa unang isa at kalahating segundo ay hindi papansinin, kaya hindi malalaktawan ng mabilisang double tap sa **Check-in** ang screen.

:::tip
Ganap na nire-reset ng app pagkatapos ng bawat check-in, kaya walang panganib na makita ng isang pamilya ang impormasyon ng ibang pamilya.
:::

## Ano ang Naitatala

Kapag i-tap mo ang **Check-in**, ipinapadala ng app sa server ang sumusunod para sa bawat miyembro ng sambahayang may pagtatalaga sa grupo:

- Ang **taong** nagche-check in
- Ang **serbisyong** dinadaluhan nila
- Ang **oras ng serbisyo** at **grupo** kung saan sila nakatalaga
- Ang kanilang **check-in type** (Member, Guest, o Volunteer) mula sa screen ng sambahayan
- **Sino ang nag-check in sa pamilya** -- ang taong hinanap ayon sa pangalan o numero ng telepono, kapag malinaw na nasa hustong gulang ang taong iyon (hindi minarkahang bata sa sambahayan, at 18 pataas ayon sa petsa ng kapanganakan, o ang pinuno ng sambahayan o asawa kapag walang petsa ng kapanganakan sa talaan). Kapag hinanap ang pangalan ng bata, walang itatalang tao.

Naitatala rin ang oras ng check-in. Makikita ng staff ang mga detalyeng ito, kasama ang oras ng check-out at kung sino ang sumundo sa bata, sa listahan ng attendance ng session sa B1 Admin. Tingnan ang [Check-In Details](../../b1-admin/attendance/recording-attendance.md#check-in-details).

Lumalabas ang datos na ito sa B1 Admin sa ilalim ng seksyong Attendance, kung saan maaaring tingnan at pamahalaan ng mga administrator ng iyong simbahan ang mga talaan ng attendance. Tingnan ang [gabay sa pangangasiwa ng check-in](../../b1-admin/attendance/check-in.md) para sa mga detalye.

## Mga Kaugnay na Artikulo

- [Pagrepaso sa Iyong Sambahayan](./household-review.md)
- [Pag-check Out at Kaligtasan ng Bata](./checking-out.md) -- paggamit ng security code sa pagkuha
- [Pag-scan ng Phone Check-In Code](./scanning-codes.md) -- pag-print ng mga label para sa phone check-in
- [Check-In Safety](../../b1-admin/attendance/checkin-safety.md) -- mga kapasidad, ratio, at uri ng check-in sa B1 Admin
- [Label Designer](../../b1-admin/attendance/labels.md)
