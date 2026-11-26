---
title: "Pag-troubleshoot at Offline na Pag-uugali"
sidebar_label: "Troubleshooting"
description: "Ayusin ang mga karaniwang problema sa B1 Checkin kiosk: walang serbisyo, pumalyang paghahanap, hindi nagpi-print ang mga label, access sa camera, nawalang PIN, at kung ano ang kaya at hindi kaya ng kiosk nang walang internet."
---

# Pag-troubleshoot at Offline na Pag-uugali

<div class="article-intro">

Karamihan sa mga problema sa kiosk ay nauuwi sa isa sa tatlong bagay: nawalan ng internet ang tablet, hindi maabot ang printer, o may hindi pa naka-set up sa B1 Admin. Inililista ng pahinang ito ang mga mensaheng ipinapakita ng kiosk, ang ibig sabihin ng bawat isa, at kung ano ang gagawin.

</div>

## Kailangan ng Kiosk ng Koneksyon sa Internet

Nakikipag-usap ang B1 Church Checkin sa mga server ng ChurchApps para sa bawat hakbang: pag-load ng mga serbisyo, paghahanap ng pamilya, pag-save ng mga check-in, at pagte-text sa mga magulang. **Hindi** ito nagpi-pila ng mga check-in kapag offline. Kung mawala ang Wi-Fi habang may serbisyo, hindi makakapag-check in ang mga pamilya hanggang bumalik ito, at walang maitatala sa anumang na-tap nila habang may outage.

Ang iniingatan ng kiosk sa tablet para makabawi nang maayos:

- Ang **sign-in token**, napiling simbahan, printer, PIN, at mga setting ng station, para mag-restart ito nang hindi humihingi ng kahit ano.
- Ang mga setting ng **logo, kulay, at idle screen** ng simbahan, para maayos pa rin ang itsura habang kumokonekta muli.
- Ang pinakahuling na-download na **label template**, para mag-print pa rin ang mga label na may disenyo mo kung pumalya ang download ng template sa isang load.

Kung magsimula ang tablet nang walang koneksyon, hindi makakapag-sign in ang splash screen at babalik sa login screen. Ibalik ang koneksyon at buksang muli ang app sa halip na i-type muli ang password; nasa tablet pa rin ang naka-save na sign-in.

## Mga Mensahe sa Pagsisimula

Iniuulat ng splash screen ang ginagawa nito: **Initializing...**, **Checking for updates...**, **Downloading update...**, **Logging in...**, at **Loading church data...**.

- Tinitingnan ng app ang over-the-air update tuwing magsisimula ito at ini-install ito bago magpatuloy. Kung pumalya ang pagsusuri (halimbawa, walang koneksyon), magpapatuloy ito sa bersyong naka-install na.
- Kung hindi na valid ang naka-save na sign-in, babalik ang kiosk sa [login screen](./logging-in.md).

## Mga Mensahe sa Kiosk at Ano ang Gagawin

| Mensahe | Saan | Sanhi at ayos |
|---|---|---|
| **No check-in access** | Pagpili ng simbahan | Walang simbahan ang account kung saan hawak nito ang permiso na **Checkin** o **Edit Attendance**. Ipaidagdag ito ng isang admin sa ilalim ng **Settings > Roles** -- tingnan ang [Check-In Kiosk Accounts](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts). I-tap ang **Logout** at mag-sign in muli kapag naidagdag na ito. |
| **Couldn't load services.** | Screen ng mga serbisyo | Hindi naabot ng tablet ang server. Suriin ang Wi-Fi at i-tap ang **Try again**. |
| **No services set up yet** | Screen ng mga serbisyo | Walang serbisyong umiiral sa B1 Admin. Tingnan ang [attendance setup guide](../../b1-admin/attendance/setup.md). |
| **Check-in for this service opens ...** / **Check-in isn't open for this service right now.** | Screen ng mga serbisyo | May [check-in schedule](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) ang bawat oras ng serbisyo at sarado lahat ng window. Maghintay, pumili ng ibang serbisyo, o palawakin ng admin ang window. Siguraduhing tama ang orasan at time zone ng tablet. |
| **Unable to complete search. Please try again.** | Lookup | Pumalya ang request sa paghahanap. Suriin ang koneksyon at i-tap ang **Try again**. |
| **No Matches Found** | Lookup | Walang taong tumutugma sa mga digit o letrang na-type. Subukan ang kabilang search mode, o idagdag ang pamilya sa B1 Admin. Maaaring gamitin ng mga unang beses na bisita ang [Register as guest](../check-in/looking-up-members.md#registering-as-a-guest) kung naka-enable ito. |
| **No household members found** | Sambahayan | Walang laman ang na-load na sambahayan ng tao. Suriin ang sambahayan ng tao sa B1 Admin. |
| **No groups available for this time** | Piliin ang grupo | Walang grupong naka-link sa oras ng serbisyong iyon. Tingnan ang [attendance setup](../../b1-admin/attendance/setup.md). |
| **Can't check in yet** | Tapos na ang check-in | Puno, sarado, kulang sa volunteer ang isang kuwarto, o sarado na ang window nito. I-tap ang **Change Rooms** at pumili ng iba. Tingnan ang [Full Rooms and Volunteer Ratios](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios). |
| **Something didn't go through -- please see a volunteer.** | Tapos na ang check-in | Pumalya ang check-in o ang pag-print ng label, kadalasan dahil nawala ang koneksyon. Babalik ang kiosk sa lookup screen; hanapin muli ang pamilya at i-check in sila ulit. Ang sinumang nai-save na ay magpapakitang **Already checked in**. |
| **Couldn't add the guest. Please try again.** | Magdagdag ng bisita | Hindi na-save ang record ng tao. Suriin ang koneksyon at i-tap muli ang **Add Guest**. |
| **No active check-ins match that code.** | Scan / Check out | Hindi nakita ang code sa mga aktibong check-in ngayong araw. Tingnan ang [Scanning a Phone Check-In Code](../check-in/scanning-codes.md). |
| **No SMS provider configured** | Page parent / Emergency broadcast | Walang naka-konektang texting provider ang simbahan. Tingnan ang [Page-a-Parent and Emergency Broadcast](../../b1-admin/attendance/checkin-safety.md#page-a-parent-and-emergency-broadcast). |

## Hindi Nagpi-print ang mga Label {#labels-are-not-printing}

1. Tingnan ang **printer status dot** sa kanang gilid ng header. Ang berde ay nangangahulugang handa ang printer, ang pula ay may error na iniulat nito, at ang amber ay hindi pa ito tumutugon. Kung walang dot, nangangahulugang walang napiling printer ang tablet na ito (**No Printer**).
2. Buksan ang [printer settings](./printer-setup.md) (i-tap ang dot, o **Change Printer** sa [Admin Settings](./admin-settings.md)) at i-tap ang **Test Print**. Dapat mag-print ang test label sa loob ng ilang segundo.
3. Kung pumalya ang test:
   - Siguraduhing nakabukas ang printer at nasa **parehong Wi-Fi network** ng tablet. Nagpi-print ang kiosk sa pamamagitan ng network, hindi sa USB o Bluetooth.
   - I-tap ang **Rescan**. Kung hindi mahanap ang printer, [ilagay ito sa pamamagitan ng IP address](./printer-setup.md#entering-a-printer-by-ip-address). Titigil sa pag-print ang mga printer na binibigyan ng bagong address ng router sa tuwing bubuksan ang mga ito hanggang mapili muli, kaya bigyan ang printer ng nakalaang address.
   - Ang mga Brother QL printer ay nagpi-print lamang kapag tumutugma ang nakalagay na roll sa laki ng label, **DK-1201 (1.1" x 3.5")**. Tahimik na pumapalya ang maling roll.
   - Pagkatapos baguhin ang pagpili, i-tap ang **Save & Restart**.
4. Palawakin ang **Diagnostics** sa ibaba ng printer settings para makita ang log ng printer. Itinatala nito ang bawat print job, kung ilang label ang nagawa, at anumang error na ibinalik ng printer driver. I-tap ang **Share** para ipadala ang log sa iyong support contact, o ang **Clear** para magsimulang muli.

Kung tapos na ang check-in pero walang lumabas na label at nakaalis na ang pamilya, maaaring mag-reprint ng kanilang label ang isang [manned station](../check-in/checking-out.md#reprinting-labels) mula sa check-out screen gamit ang security code.

Kung walang **label na lumabas** sa check-in kahit gumagana ang printer, malamang na hindi naka-on ang **Print Nametag** o **Parent Pickup** sa mga napiling grupo. Ang phone check-in scan ay magsasabing **You're checked in! No labels needed.** Tingnan ang [Label Printing](../check-in/completing-checkin.md#label-printing).

## Mga Problema sa Camera

Kailangan ng scanner ang access sa camera. Sa unang pagbukas nito, hihingi ng pahintulot ang tablet; i-tap ang **Allow**. Kung ipinapakita ng kiosk ang **Camera access is needed to scan check-in codes.**, i-tap ang **Allow Camera**. Kung wala ang button na iyon, permanenteng tinanggihan ang pahintulot -- buksan ang system settings ng tablet, hanapin ang B1 Checkin app, at payagan ang camera doon.

Kung nakaharap sa maling direksyon ang camera, i-tap ang **flip** button sa sulok ng camera view. Nagsisimula ang lookup scanner sa **front** camera (para sa tablet na nakaharap sa pamilya); nagsisimula ang check-out scanner sa **back** camera.

## Nakalimutang Kiosk PIN

Walang PIN reset sa loob ng app. I-clear ang data ng app o i-uninstall at i-install muli ito, pagkatapos [mag-log in](./logging-in.md) at i-set up muli. Tingnan ang [Protecting the Kiosk with a PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## Maling Serbisyo, Simbahan, o Branding ang Ipinapakita ng Kiosk

- **Maling serbisyo** -- buksan ang [Admin Settings](./admin-settings.md) at i-tap ang **Change Service**.
- **Maling simbahan** -- i-tap ang **Logout** sa Admin Settings, mag-sign in, at piliin ang tamang simbahan.
- **Lumang logo o kulay** -- i-tap ang **Change Service** o i-restart ang app para ma-reload ng kiosk ang theme. Tingnan ang [When Appearance Changes Take Effect](./kiosk-display.md#when-appearance-changes-take-effect).

## Paghingi ng Tulong

Mag-email sa [support@churchapps.org](mailto:support@churchapps.org) kasama ang **numero ng bersyon** ng app (nakikita sa ibaba ng login screen at ng Admin Settings screen), ang modelo ng tablet, ang modelo ng printer, at kopya ng log ng **Diagnostics** kung may kinalaman sa pag-print ang problema.

## Mga Kaugnay na Artikulo

- [Printer Setup](./printer-setup.md)
- [Admin Settings at Kiosk PIN](./admin-settings.md)
- [Pagkumpleto ng Check-In](../check-in/completing-checkin.md)
- [Kaligtasan sa Check-In](../../b1-admin/attendance/checkin-safety.md)
