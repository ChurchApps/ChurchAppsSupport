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

Nakikipag-usap ang B1 Church Checkin sa mga server ng ChurchApps para sa bawat hakbang: pag-load ng mga serbisyo, paghahanap ng pamilya, pag-save ng mga check-in, at pagtatala ng pickup. Hindi ito nagpi-pila ng mga check-in kapag offline. Kung mawala ang Wi-Fi habang may serbisyo, hindi makakapag-check in ang mga pamilya hanggang bumalik ito, at walang maitatala sa anumang na-tap nila habang may outage. Maaaring magpanatili ang isang Assisted Check-in station ng [waiting list](#keeping-a-waiting-list-during-an-outage) para malaman ng staff kung sino ang i-check in pagbalik ng koneksyon.

Ipinapakita lamang ng kiosk ang **You're all set!** at nagpi-print ng label pagkatapos kumpirmahin ng server ang check-in, para hindi kailanman umalis ang pamilya na may label para sa check-in na hindi na-save.

Ang iniingatan ng kiosk sa tablet para makabawi nang maayos:

- Ang **sign-in token**, napiling simbahan, printer, PIN, at mga setting ng station, para mag-restart ito nang hindi humihingi ng kahit ano.
- Ang mga setting ng **logo, kulay, at idle screen** ng simbahan, para maayos pa rin ang itsura habang kumokonekta muli.
- Ang pinakahuling na-download na **label template**, para mag-print pa rin ang mga label na may disenyo mo kung pumalya ang download ng template sa isang load.

Kung magsimula ang tablet nang walang koneksyon, hindi makakapag-sign in ang splash screen at babalik sa login screen. Ibalik ang koneksyon at buksang muli ang app sa halip na i-type muli ang password; nasa tablet pa rin ang naka-save na sign-in.

### Pagpapanatili ng Waiting List Habang May Outage {#keeping-a-waiting-list-during-an-outage}

Sa isang [Assisted Check-in](./admin-settings.md#self-service-and-manned-stations) station, may button na **Arrival list** ang lookup screen na nagpapakita rin kung naaabot ng kiosk ang server. Kapag hindi maabot ng kiosk ang server, nagbabasang **Offline** ang button; kapag sumagot muli ang server, nagbabasang **Connected** ito. Kapag may naghihintay na pamilya, ipinapakita nito ang bilang, halimbawa **Offline · 3 waiting**.

1. Panatilihing bukas ang naka-sign in na tablet, at samahan ng kanilang guardian ang mga bata.
2. I-tap ang **Arrival list**. Bubukas ang window na **Waiting for check-in**.
3. I-type ang **Last four phone digits** ng bawat pamilyang dumarating at i-tap ang **Add to waiting list**. Ipinapakita ng listahan ang oras ng bawat entry at ang oras ng pag-expire nito.
4. Kapag ipinakita ng kiosk ang **Connected**, i-tap ang **Look up** sa isang entry. Nagsasagawa ang kiosk ng phone search gamit ang mga digit na iyon. Suriin kung tama ang household at kung may naka-check in na, saka sila i-check in gaya ng dati.
5. I-tap ang **Remove** sa entry kapag na-check in na ang pamilya.

Paalala lamang ang waiting list. Hindi ito nag-che-check in ng kahit sino, hindi nag-p-print ng label o pickup code, at hindi nagpapahintulot ng check-out. Ang iniimbak lamang nito ay ang huling apat na digit ng telepono, sa tablet na ito, hanggang dalawang oras, at hanggang 50 entry ang kaya nito. Maaaring magkapareho ang huling apat na digit ng ilang pamilya, kaya laging kumpirmahin ang household. Kung hindi maisave ang listahan, sasabihin ng window: **Could not update the list. Check device storage or use a paper list.**

Kung mag-restart ang station, mag-reconnect, mag-sign in sa parehong tablet gamit ang parehong staff account, at piliin ang simbahan. Sa services screen, ang serbisyong may entry ay magpapakita ng **Resume waiting list** kasama ang bilang; piliin ito at buksan muli ang **Arrival list**. Binubura ng pag-log out ang waiting list para sa bawat serbisyo, kaya tapusin muna ito. Ang paglipat ng station sa Self Check-in ay nagtatago sa listahan.

## Mga Mensahe sa Pagsisimula

Iniuulat ng splash screen ang ginagawa nito: **Initializing...**, **Checking for updates...**, **Downloading update...**, **Logging in...**, at **Loading church data...**.

- Tinitingnan ng app ang over-the-air update tuwing magsisimula ito at ini-install ito bago magpatuloy. Kung pumalya ang pagsusuri (halimbawa, walang koneksyon), magpapatuloy ito sa bersyong naka-install na.
- Kung magsisimula ang tablet bago handa ang Wi-Fi, ipapakita nito ang **Can't connect. Retrying...** at susubukan muli bawat 5 segundo. Pinapanatili nito ang sign-in at station setup nito, kaya wala kang kailangang gawin kundi maghintay.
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
| **Check-in unconfirmed** | Check-in complete | Hindi makumpirma ng kiosk ang check-in sa server, kadalasan dahil nawala ang koneksyon. Walang label na nag-p-print. Samahan ang mga bata ng pamilya, i-tap ang **Back to lookup**, hanapin muli ang pamilya, at tingnan kung may nagpapakitang **Already checked in** bago i-check in muli. Tingnan ang [If Something Goes Wrong](../check-in/completing-checkin.md#if-something-goes-wrong). |
| **Labels need attention** | Pagkatapos ng check-in, reprint, o test print | Na-save ang check-in, pero hindi naipadala ang mga label sa printer. Suriin ang printer, pagkatapos i-tap ang **Retry printing** (ipinapadala nito muli ang buong set, kaya maaaring dalawang beses mai-print ang ilang label) o **Continue without printing**. Sa web browser, sinasabi nitong kailangan ng native station para mag-print. |
| **Couldn't add the guest. Please try again.** | Magdagdag ng bisita | Hindi na-save ang record ng tao. Suriin ang koneksyon at i-tap muli ang **Add Guest**. |
| **No active check-ins match that code.** | Scan / Check out | Hindi nakita ang code sa mga aktibong check-in ngayong araw. Tingnan ang [Scanning a Phone Check-In Code](../check-in/scanning-codes.md). |
| **Registration failed. Check the connection and Settings Edit permission.** | Register station | Hindi makapagrehistro ang kiosk bilang managed station. Kailangan ng naka-sign in na account ang **Edit Church Settings**. Tingnan ang [Pagrehistro ng Managed Station](./admin-settings.md#registering-a-managed-station). |

## Hindi Nagpi-print ang mga Label {#labels-are-not-printing}

1. Tingnan ang **printer status** sa kanang gilid ng header, halimbawa **Last print OK**, **Not detected**, o **Print error**. Ang **No printer** ay nangangahulugang **No Printer** ang napili sa tablet na ito. Tingnan ang [Printer Status sa Header](./printer-setup.md#the-printer-status-dot).
2. Buksan ang [printer settings](./printer-setup.md) (i-tap ang printer status, o **Change Printer** sa [Admin Settings](./admin-settings.md)) at i-tap ang **Test Print**, o gamitin ang **Print test label** sa [Diagnostics ng Station](./admin-settings.md#station-diagnostics). Dapat mag-print ang test label sa loob ng ilang segundo.
3. Kung pumalya ang test:
   - Siguraduhing nakabukas ang printer at nasa **parehong Wi-Fi network** ng tablet. Nagpi-print ang kiosk sa pamamagitan ng network, hindi sa USB o Bluetooth.
   - I-tap ang **Rescan**. Kung hindi mahanap ang printer, [ilagay ito sa pamamagitan ng IP address](./printer-setup.md#entering-a-printer-by-ip-address). Titigil sa pag-print ang mga printer na binibigyan ng bagong address ng router sa tuwing bubuksan ang mga ito hanggang mapili muli, kaya bigyan ang printer ng nakalaang address.
   - Ang mga Brother QL printer ay nagpi-print lamang kapag tumutugma ang nakalagay na roll sa laki ng label, **DK-1201 (1.1" x 3.5")**. Tahimik na pumapalya ang maling roll.
   - Kung ang isang ZPL, TSPL, o ESC/POS na printer ay nagpi-print ng mga linya ng code, wala talagang lumalabas, o label na mali ang laki, pumili ng ibang wika o resolution. Tingnan ang [Entering a Printer by IP Address](./printer-setup.md#entering-a-printer-by-ip-address).
   - Pagkatapos baguhin ang pagpili, i-tap ang **Save & Restart**.
4. Palawakin ang **Diagnostics** sa ibaba ng printer settings para makita ang log ng printer. Itinatala nito ang bawat print job, kung ilang label ang nagawa, at anumang error na ibinalik ng printer driver. I-tap ang **Share** para ipadala ang log sa iyong support contact, o ang **Clear** para magsimulang muli.

Kung natapos ang check-in pero walang lumabas na label at nakaalis na ang pamilya, maaaring mag-reprint ng kanilang label ang isang [Assisted Check-in o Checkout station](../check-in/checking-out.md#reprinting-labels) mula sa check-out screen gamit ang security code.

Kung walang **label na lumabas** sa check-in kahit gumagana ang printer, malamang na hindi naka-on ang **Print Nametag** o **Parent Pickup** sa mga napiling grupo. Ang phone check-in scan ay magsasabing **You're checked in! No labels needed.** Tingnan ang [Label Printing](../check-in/completing-checkin.md#label-printing).

## Mga Problema sa Camera

Kailangan ng scanner ang access sa camera. Sa unang pagbukas nito, hihingi ng pahintulot ang tablet; i-tap ang **Allow**. Kung ipinapakita ng kiosk ang **Camera access is needed to scan check-in codes.**, i-tap ang **Allow Camera**. Kung wala ang button na iyon, permanenteng tinanggihan ang pahintulot -- buksan ang system settings ng tablet, hanapin ang B1 Checkin app, at payagan ang camera doon.

Kung nakaharap sa maling direksyon ang camera, i-tap ang **flip** button sa sulok ng camera view. Parehong nagsisimula ang lookup scanner at check-out scanner sa camera na pinili sa ilalim ng **Scanner camera** sa [Admin Settings](./admin-settings.md#the-admin-settings-options) -- **Front** bilang default, para sa tablet na nakaharap sa pamilya. Para suriin ang camera bago ang serbisyo, gamitin ang **Test camera** sa [Diagnostics ng Station](./admin-settings.md#station-diagnostics).

## Nakalimutang Kiosk PIN

Walang PIN reset sa loob ng app. I-clear ang data ng app o i-uninstall at i-install muli ito, pagkatapos [mag-log in](./logging-in.md) at i-set up muli. Tingnan ang [Protecting the Kiosk with a PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## Nag-sign Out Mismo ang Registered Station {#a-registered-station-signed-itself-out}

Bumabalik sa login screen ang isang [managed station](./admin-settings.md#registering-a-managed-station) kapag nabawi na ang pagrehistro nito sa B1 Admin sa ilalim ng **Live Check-in > Stations**. Mag-sign in gamit ang staff account at irehistro muli ang tablet kung dapat itong manatiling tumakbo. Kung nagbago ang mode nito nang mag-isa, may nagpalit nito sa tab na **Stations**; lilipat ang station sa loob ng humigit-kumulang 15 segundo.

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
