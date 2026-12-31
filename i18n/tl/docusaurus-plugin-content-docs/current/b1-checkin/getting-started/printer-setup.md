---
title: "Pag-setup ng Printer"
description: "I-set up ang Brother QL, Zebra, o ibang network label printer para sa B1 Checkin kiosk: hanapin sa Wi-Fi o ilagay ang IP address nito, mag-test print, basahin ang diagnostics log, at i-save ang pagpili."
---

# Pag-setup ng Printer

<div class="article-intro">

Ang B1 Church Checkin ay maaaring mag-print ng mga name label at parent pickup slip sa isang network label printer. Ang pag-setup ng printer ay opsyonal -- maaari mong gamitin ang app nang walang printer para sa attendance tracking lang.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- [Mag-log in](./logging-in.md) sa B1 Church Checkin app at piliin ang iyong simbahan
- Ikonekta ang isang compatible na network label printer sa parehong Wi-Fi network ng tablet

</div>

## Mga Sinusuportahang Printer at Label {#supported-printers-and-labels}

Nagpi-print ang kiosk sa lokal na network (Wi-Fi) sa mga printer na ito:

- **Brother QL** na label printer na may suporta sa network, gaya ng QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W, at QL-580N.
- **Zebra** na label printer na may suporta sa network.
- **Iba pang network label printer** na nakauunawa sa wikang ZPL o TSPL, sa 203 o 300 dpi. Karamihan sa ibang brand ay gumagamit ng isa sa dalawa.
- **Mga network receipt printer** na nakauunawa sa ESC/POS at gumagamit ng 80 mm na roll. Bawat label ay iniimprenta bilang guhit sa kabuuan ng roll.

Nakikita ng scan ang mga Brother QL at Zebra printer. Idagdag ang anumang ibang printer sa pamamagitan ng [paglalagay ng IP address nito](#entering-a-printer-by-ip-address). Sinasabi ng manual ng iyong printer kung anong wika ang naiintindihan nito at ang resolution nito (dpi).

Hindi sinusuportahan ang mga printer na USB lamang o Bluetooth lamang; kailangang may IP address ang printer sa parehong network ng tablet.

Ang default na label template ng B1 Checkin ay para sa mga label na **1.1" x 3.5"**. Kung gumagamit ka ng **Brother QL printer**, kailangan mong gumamit ng **Brother DK-1201** na label (1.1" x 3.5"). Nade-detect ng mga Brother printer ang laki ng label mula sa aktuwal na roll na nakalagay sa printer -- kapag hindi tumugma ang roll sa laki ng template, hindi magpi-print ang printer. Huwag gumamit ng ibang laki.

Para sa Zebra o ibang label printer, maglagay ng 1.1" x 3.5" na labels at patakbuhin ang sariling label calibration ng printer bago ang unang pag-print, para malaman nito kung saan nagsisimula ang bawat label.

[Brother DK-1201 Compatible Labels -- 12 Rolls (Amazon)](https://www.amazon.com/dp/B0716XB6JG?tag=signpresenter-20)

Nasa [Check-In: Mga Inirerekomendang Hardware](../../b1-admin/attendance/check-in.md#recommended-hardware) ang mga rekomendasyon sa hardware.

## Pag-access sa Printer Settings

Maaari mong buksan ang screen na **Select a Printer** anumang oras sa pamamagitan ng **Admin Settings** menu:

1. I-tap ang **church logo** sa header nang **pitong beses** nang sunud-sunod (sa loob ng dalawang segundo).
2. Kung may nakatakdang kiosk PIN, ilagay ang PIN kapag hiniling.
3. Sa Admin Settings screen, i-tap ang **Change Printer**.

Kapag napili na ang serbisyo, maaari mo ring i-tap ang maliit na **printer status** indicator sa kanang gilid ng header (kailangan ang PIN kung may nakatakda) para dumiretso sa screen na ito.

:::info
Sa iPad, hihingi ang unang scan ng pahintulot na makita ang mga device sa **local network**. I-tap ang **Allow**; kung wala ito, walang printer na makikita ng scan.
:::

## Pag-scan ng mga Printer

Kapag bumukas ang printer settings screen, awtomatikong i-scan ng app ang iyong local network para sa mga compatible na printer. Makikita mo ang loading indicator na may mensaheng **Scanning for printers...** habang nagsa-scan.

Kapag natapos ang scan, makikita mo ang listahan ng mga natuklasang printer. Ang bawat row ay nagpapakita ng:

- Ang pangalan ng **modelo ng printer**, halimbawa *Brother QL-820NWB*
- Ang **IP address** ng printer sa iyong network

Ang opsyong **No Printer** ay laging kasama sa ibaba ng listahan. I-tap ang **Rescan** sa kanang-itaas para maghanap muli, halimbawa pagkatapos mong i-on ang printer.

Kapag walang nakita, may lalabas na paalalang **No printers found on this network** sa itaas ng listahan, at ipinapaliwanag ng row na **Enter IP address** na maaari mong i-type ang address ng printer sa halip.

:::warning
Dapat na nakakonekta ang tablet at printer sa parehong local network para matuklasan ng scan ang printer. Kung hindi lumalabas ang iyong printer, i-verify na pareho ang Wi-Fi network ng dalawang device at naka-on ang printer, o [ilagay ito gamit ang IP address](#entering-a-printer-by-ip-address).
:::

## Paglalagay ng Printer gamit ang IP Address {#entering-a-printer-by-ip-address}

Kung hindi mahanap ng scan ang iyong printer (may ilang network na humaharang sa pagtuklas ng printer, at tanging mga modelong Brother QL at Zebra lamang ang hinahanap ng scan), maaari mo itong idagdag gamit ang IP address nito. Makikita mo ang address sa printout ng network settings ng printer o sa display nito.

1. Sa ilalim ng listahan ng printer, i-tap ang **Enter IP address**.
2. I-type ang **IP address** ng printer, halimbawa `192.168.1.50`.
3. Sa ilalim ng **Printer model**, i-tap ang iyong modelo:
   - **Brother** QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W, o QL-580N
   - **Zebra Printer**
   - Para sa ibang label printer, ang wika at resolution nito: **ZPL 203 dpi**, **ZPL 300 dpi**, **TSPL 203 dpi**, o **TSPL 300 dpi**
   - Para sa receipt printer, **ESC/POS 80 mm**
4. I-tap ang **Use This Printer**. Mananatiling naka-disable ang button hangga't hindi wasto ang address.

Idadagdag ang printer sa listahan at pipiliin ito. Mag-run ng [test print](#test-printing), pagkatapos i-tap ang **Save & Restart**. Mananatili sa listahan ang printer na inilagay sa ganitong paraan sa susunod mong pagbukas ng printer settings, kahit hindi ito mahanap ng scan.

Ang mga printer na idinagdag na may pagpipiliang ZPL, TSPL, o ESC/POS ay dapat tumanggap ng raw network printing sa port 9100, na karaniwang default. Kung mali ang laki ng test label, subukan ang kabilang resolution. Kung nagpi-print ito ng mga linya ng code o wala talagang lumalabas, subukan ang kabilang wika.

:::info
Ang mga pagpipiliang ZPL, TSPL, at ESC/POS ay nangangailangan ng bagong install ng B1 Church Checkin. Maaaring hindi ito ilista ng mas lumang install, o ilista ito pero hindi makapag-print. Alinman doon, i-update ang app mula sa app store.
:::

:::tip
Bigyan ang printer ng reserved (static) na IP address sa iyong router para hindi magbago ang address at tuloy-tuloy ang pag-print ng kiosk.
:::

## Pagpili ng Printer

1. I-tap ang printer na gusto mong gamitin. Made-highlight ang napiling row na may checkmark.
2. Para mag-print nang walang pisikal na printer (para sa testing o attendance-only mode), piliin ang **No Printer**.

## Test Printing {#test-printing}

Bago i-save ang iyong pagpili, i-verify na gumagana ang koneksyon:

1. Pumili ng printer mula sa listahan.
2. I-tap ang **Test Print** sa ibaba ng screen.
3. Sine-save ng app ang pagpili at nagpapadala ng test label na may nakasulat na **B1 Check-in · Test label**. Kung maayos ang koneksyon ng printer, magpi-print ito sa loob ng ilang segundo. Tiyakin na nakaayos at nababasa ang teksto sa label.

Kung hindi maipadala ang label, lalabas ang window na **Labels need attention**. Suriin ang printer, pagkatapos i-tap ang **Retry printing**, o i-tap ang **Continue without printing** para isara ito.

Hindi available ang **Test Print** habang nakapili ang **No Printer**.

:::tip
Laging mag-run ng test print pagkatapos pumili ng printer para kumpirmahin ang koneksyon bago ang susunod na serbisyo.
:::

## Pagbasa ng Diagnostics Log

Sa ilalim ng listahan ng printer, i-tap ang **Diagnostics** para buksan ang printer log. Nakalista rito, mula sa pinakabago, ang bawat print job na sinubukan ng tablet na ito -- test print, check-in ng pamilya, print mula sa QR scan, at reprint sa check-out -- kasama kung ilang label ang nagawa at anumang status o error na iniulat ng printer driver. I-tap ang **Share** para ipadala ang log sa email o message kapag nakikipag-ugnayan sa support, o ang **Clear** para burahin ito.

## Pag-save ng Iyong Pagpili

Kapag satisfied ka na sa iyong pagpili ng printer:

1. I-tap ang **Save & Restart** sa ibaba ng screen.
2. Sine-save ng app ang iyong pagpili ng printer at nagre-restart para i-apply ang mga setting. Awtomatiko itong nag-si-sign in muli at bumabalik sa screen ng mga serbisyo.

Ang iyong pagpili ng printer ay naaalala sa pagitan ng mga app restart at nananatili kahit mag-log out. Hindi mo na kailangang i-setup ito ulit maliban kung gusto mong magpalit ng printer.

## Printer Status sa Header {#the-printer-status-dot}

Kapag napili na ang serbisyo, may maliit na dot na may maikling status sa kanang gilid ng header sa mga screen ng kiosk:

| Status | Dot | Kahulugan |
|---|---|---|
| **Last print OK** | Berde | Matagumpay na na-print ang huling label job. |
| **Detected** | Berde | Nakita ng kiosk ang napiling printer sa network. Habang ipinapakita ang lookup screen (o ang check-out keypad sa isang Checkout station), hinahanap ng kiosk ang printer humigit-kumulang bawat minuto. Hindi sinusuri sa ganitong paraan ang mga printer na inilagay sa pamamagitan ng IP address. |
| **Not detected** | Amber | Hindi nakita ng huling network check ang printer sa IP address nito. |
| **Print error** / **Scan failed** | Pula | Nag-ulat ang printer ng error, o pumalya ang network check. |
| **Configured** | Amber | May napiling printer pero hindi pa ito nasusuri o nagamit. Ipinapakita ito ng printer na inilagay sa pamamagitan ng IP address hanggang sa mai-print ang unang label nito. |
| **No printer** | Amber | Ang **No Printer** ang napili sa tablet na ito. |
| **Web · no print** | Amber | Tumatakbo ang kiosk sa web browser, na hindi makapag-print ng label. |

I-tap ang indicator para buksan ang printer settings. Maaari mo ring subukan ang printer mula sa [Diagnostics ng Station](./admin-settings.md#station-diagnostics). Kung huminto sa pag-print ang mga label, doon magsimula; tingnan ang [Labels Are Not Printing](./troubleshooting.md#labels-are-not-printing).

:::info
Kung inilipat mo ang kiosk sa ibang lokasyon o binago ang iyong network setup, bumalik sa printer settings para mag-scan ulit ng mga printer at i-update ang iyong pagpili.
:::

## Mga Susunod na Hakbang

Kapag naka-configure na ang iyong printer, handa ka nang magsimulang mag-check in. Tingnan ang [workflow ng check-in](../check-in/index.md) para malaman kung paano gumagana ang buong proseso, simula sa [pagpili ng serbisyo](../check-in/selecting-service.md). Para idisenyo ang sarili mong name tag at pickup slip, tingnan ang [Label Designer](../../b1-admin/attendance/labels.md).

## Mga Kaugnay na Artikulo

- [Completing Check-In](../check-in/completing-checkin.md#label-printing) -- aling mga label ang nagpi-print at ano ang nasa mga ito
- [Pag-troubleshoot at Offline na Pag-uugali](./troubleshooting.md)
- [Admin Settings at Kiosk PIN](./admin-settings.md)
