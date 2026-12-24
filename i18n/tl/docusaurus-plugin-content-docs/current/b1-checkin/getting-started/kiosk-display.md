---
title: "Display ng Kiosk, Idle Screen, at Wika"
sidebar_label: "Display at Wika"
description: "Paano ipinapakita ng B1 Checkin ang logo, kulay, background image, at idle screensaver ng iyong simbahan, at aling mga wika ang ipinapakita ng kiosk."
---

# Display ng Kiosk, Idle Screen, at Wika

<div class="article-intro">

Awtomatikong kinukuha ng B1 Church Checkin ang branding ng iyong simbahan: ang logo sa header, ang mga kulay ng app, isang opsyonal na background image, at isang idle screensaver na tumatakbo habang walang gumagamit ng tablet. Isang beses itong i-configure sa B1 Admin at nalalapat sa bawat kiosk. Sumusunod ang wika ng kiosk sa setting ng wika ng tablet.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- [Mag-log in](./logging-in.md) sa kiosk at piliin ang iyong simbahan
- Itinatakda ng administrator ng simbahan sa B1 Admin ang branding -- tingnan ang [Customizing the Kiosk Appearance](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)

</div>

## Logo ng Simbahan {#church-logo}

Kapag napili na ang simbahan, ipinapakita ng header ng bawat screen ang **light logo** ng simbahan mula sa mga church setting nito sa B1 Admin. Kung walang na-upload na logo, ang logo ng B1 Church Checkin ang ipinapakita sa halip. Ang parehong logo ay lumilitaw sa [idle screen](#idle-screen) at sa listahan ng simbahan kapag [pumili ka ng simbahan](./logging-in.md#selecting-your-church).

Ang logo rin ang nakatagong pinto papunta sa [Admin Settings](./admin-settings.md): i-tap ito nang pitong beses nang mabilis.

## Mga Kulay {#colors}

Ginagamit ng kiosk ang mga kulay ng **light mode** ng app theme ng simbahan mo, na itinakda sa B1 Admin sa ilalim ng **Mobile > App Theme** (tingnan ang [App Theme](../../b1-admin/settings/mobile-app.md#app-theme)):

- Pinupuno ng kulay na **primary** ang header at ang mga pangunahing button, gaya ng **Check In** at **Search**.
- Ginagamit ang kulay na **secondary** para sa mga accent.
- Ginagamit ang kulay na **contrast** ng primary para sa teksto sa mga button na iyon.

Kung walang itinakdang app theme ang simbahan, ginagamit ng kiosk ang default nitong asul.

## Background Image {#background-image}

Kung nag-upload ang isang administrator ng **Background Image** para sa kiosk, lumilitaw ito sa likod ng bawat screen ng kiosk, pinalambot ng isang magaan na overlay para manatiling nababasa ang teksto at mga button. Alisin ang larawan sa B1 Admin para bumalik sa simpleng background.

## Idle Screen {#idle-screen}

Ang idle screen ay isang screensaver na tumatakbo sa [lookup screen](../check-in/looking-up-members.md) kapag hindi ginagalaw ang kiosk.

- Tumatakbo lamang ito kapag in-on ng administrator ang **Enable idle screen** at nagdagdag ng kahit isang slide na may larawan. Kung walang slide, walang mangyayari gaano man katagal na hindi ginagamit ang kiosk.
- Pagkatapos ng nakaset na **Timeout (seconds)** nang walang tap sa lookup screen (120 segundo kung walang nakaset), unti-unting lumilitaw ang mga slide sa buong screen at dahan-dahang nag-zoom. Ipinapakita ang bawat slide sa sarili nitong **Duration (s)** (10 segundo kung walang nakaset), ayon sa pagkakasunod-sunod na itinakda sa B1 Admin, at paulit-ulit ang palabas.
- Lumilitaw sa ibaba ang logo ng simbahan at isang kumikislap na prompt na **Tap to check in**.
- I-tap kahit saan para alisin ang mga slide at bumalik sa lookup screen.

Hindi lumalabas ang idle screen sa ibang screen. Sa halip, pinoprotektahan ng kiosk ang pamilyang umalis habang nasa proseso ng check-in gamit ang privacy timeout. Tingnan ang [Pag-clear ng Hindi Natapos na Check-In](#clearing-an-unfinished-check-in) sa ibaba. Ang [guest registration form](../check-in/looking-up-members.md#registering-as-a-guest) ang eksepsyon: nagsasara ito mismo pagkatapos ng 2 minuto na walang type o tap.

:::tip
Gamitin ang idle screen para sa sining ng sermon series, mga paparating na event, o slide na "Welcome -- tap to check in". Ipinapakita ang mga larawan nang full screen, kaya pinakamaganda ang mga landscape na larawang akma sa aspect ratio ng tablet.
:::

## Pag-clear ng Hindi Natapos na Check-In {#clearing-an-unfinished-check-in}

Sa mga screen ng lookup, household, pagpili ng silid, add guest, scanner, check-in complete, at check-out, binabantayan ng kiosk ang dalawang minutong walang hawak. Sa huling 15 segundo, ipinapakita nito ang **Still here?** -- *Clearing family details in 15 seconds.* -- at ang pag-tap kahit saan (**Tap to continue**) ay nagpapanatili sa screen. Kung walang mag-tap, binubura ng kiosk ang detalye ng pamilya at bumabalik sa start screen para sa [station mode](./admin-settings.md#self-service-and-manned-stations) nito: ang lookup screen, o ang check-out keypad sa isang Checkout station. Walang na-check in o na-check out kapag natapos ang timer.

Built in ang timeout na ito at gumagana kahit naka-on o naka-off ang idle screen.

## Kailan Nagkakabisa ang mga Pagbabago sa Itsura {#when-appearance-changes-take-effect}

Dina-download ng kiosk ang mga setting ng logo, kulay, background, at idle screen sa pagsisimula nito at muli tuwing bubukas ang [services screen](../check-in/selecting-service.md). Pagkatapos magbago ng settings sa B1 Admin, buksan ang [Admin Settings](./admin-settings.md) sa kiosk at i-tap ang **Change Service** (o i-restart ang app) para makuha ang pagbabago. Naka-cache sa tablet ang huling na-download na theme, kaya maayos pa rin ang itsura ng kiosk kung magsisimula ito nang walang koneksyon.

## Wika {#language}

Ipinapakita ng kiosk ang mga screen nito sa **wika ng tablet**. Walang setting ng wika sa loob ng app; baguhin ito sa system settings ng tablet at buksan muli ang app.

Kabilang sa mga sinusuportahang wika ang Chinese, Czech, Dutch, English, Filipino (Tagalog), French, German, Hindi, Italian, Korean, Norwegian, Portuguese, Russian, Spanish, Swazi, at Swedish. Ang tablet na nakatakda sa anumang ibang wika ay nagpapakita ng English.

Ilang bagay na dapat malaman:

- Ang mga pangalan, pangalan ng grupo, pangalan ng serbisyo, at teksto ng announcement ay galing sa datos ng B1 Admin mo at ipinapakita gaya ng pagkakailagay, anuman ang wika ng kiosk.
- Ang mga oras gaya ng **Closed · opens Sun 9:30 AM** ay naka-format ayon sa wika ng kiosk.
- Sa mga naka-print na label, ang tekstong **Check-in Type** (Member, Guest, Volunteer) at ang mga edad na wala pang dalawang taon (halimbawa "18 mo") ay naka-print sa wika ng kiosk. Ang mga kondisyon sa [Label Designer](../../b1-admin/attendance/labels.md) gaya ng "Check-in Type equals Guest" ay tumutugma pa rin sa anumang wika ng kiosk.

## Oryentasyon {#orientation}

Tumatakbo ang app sa **portrait** na oryentasyon sa iPad at Android tablet. I-mount o itayo nang patayo ang tablet.

## Mga Kaugnay na Artikulo {#related-articles}

- [Customizing the Kiosk Appearance](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance) -- ang bahagi ng B1 Admin ng mga setting na ito
- [Admin Settings at Kiosk PIN](./admin-settings.md) -- mga setting kada tablet
- [Looking Up Members](../check-in/looking-up-members.md) -- ang screen na pinapatakbuhan ng idle screen
