---
title: "Pag-scan ng Phone Check-In Code"
sidebar_label: "Pag-scan ng Code"
description: "Mag-print ng name tag sa B1 Checkin kiosk para sa pamilyang nag-check in na sa telepono sa pamamagitan ng pag-scan sa QR code mula sa B1 Church app."
---

# Pag-scan ng Phone Check-In Code {#scanning-a-phone-check-in-code}

<div class="article-intro">

Ang mga pamilyang nag-che-check in mula sa telepono sa pamamagitan ng [B1 Church self check-in](../../b1-church/checkin/self-checkin.md) ay kailangan pa rin ng name tag at pickup slip. Sa halip na hanapin muli ang kanilang sarili sa kiosk, itinataas nila ang QR code mula sa telepono nila sa camera ng tablet, at ipi-print ng kiosk ang mga label para sa check-in na iyon.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Natapos na ng pamilya ang [self check-in](../../b1-church/checkin/self-checkin.md) sa B1 Church app para sa serbisyo ngayon at nakabukas na ang screen na **You're checked in!** na may QR code nito
- May [napiling printer](../getting-started/printer-setup.md) ang kiosk -- ang pag-scan ay nagpi-print lamang ng label
- Nabigyan ng app ng access sa camera ang tablet (magtatanong ito sa unang pagkakataon)

</div>

## Ano ang Binabasa ng Kiosk {#what-the-kiosk-scans}

Ang QR code sa confirmation screen ng telepono ay naglalaman ng **4-character security code** ng pamilya -- ang parehong code na nakalimbag sa kanilang name tag at pickup slip. Hahanapin ng kiosk ang code na iyon sa mga aktibong check-in ngayong araw at ipi-print ang mga label para sa lahat ng saklaw nito, gaya ng eksaktong gagawin nito pagkatapos ng check-in sa kiosk: isang name tag para sa bawat tao sa grupong **Print Nametag**, at isang pickup slip kapag may sinumang nasa grupong **Parent Pickup**. Tugma ang code na nakalimbag sa mga label sa code sa telepono, kaya gumagana ang pickup sa parehong paraan.

Mga QR code lamang ang binabasa ng lookup scanner. Maaaring i-scan ang barcode ng nakalimbag na label sa [check-out](./checking-out.md) sa halip.

## Pag-scan ng Code {#scanning-a-code}

1. Sa [lookup screen](./looking-up-members.md), i-tap ang **Scan code** (ang QR icon sa ilalim ng keypad).
2. Bubukas ang screen na **Scan Code** na may view ng camera at ang paalalang **Hold the QR code from your phone up to the camera**. Ang **front** camera ang default para humarap sa tao ang nakasabit sa dingding na tablet (baguhin ang default sa ilalim ng **Scanner camera** sa [Admin Settings](../getting-started/admin-settings.md#the-admin-settings-options)); i-tap ang button na **flip camera** sa sulok ng view ng camera para lumipat sa back camera.
3. Hawakan nang matatag ang telepono ilang pulgada mula sa camera. Nag-vibrate ang tablet kapag nabasa nito ang code.
4. Ipinapakita ng kiosk ang **Printing your labels...** kasama ang mga larawan at unang pangalan ng mga taong nahanap nito, saka ipinapadala ang mga label sa printer.
5. Kapag natapos ang pag-print, lilitaw ang mensaheng **Labels sent to printer** at babalik ang kiosk sa lookup screen, handa para sa susunod na pamilya.

I-tap ang **back arrow** sa itaas ng scan screen anumang oras para bumalik sa keypad nang hindi nag-i-scan.

:::info
Hindi kailanman nagtatala ng attendance ang pag-scan -- nangyari na iyon noong nag-check in ang pamilya sa telepono nila. Hindi rin nito mababago ang kanilang mga kuwarto. Para ilipat ang isang bata sa ibang grupo, hanapin ang pamilya ayon sa [telepono o pangalan](./looking-up-members.md) at i-check in silang muli; babalaan ka ng kiosk na **Already Checked In** at papayagan kang **Check In Again** gamit ang mga bagong grupo.
:::

## Mga Mensaheng Maaaring Makita {#messages-you-may-see}

| Mensahe | Ibig sabihin |
|---|---|
| **No active check-ins match that code. Check in on your phone first.** | Wala sa mga aktibong check-in ngayong araw ang code. Maaaring hindi pa natapos ng pamilya ang self check-in, nag-check in sila sa ibang simbahan, o naka-check out na sila. I-scan muli, o hanapin sila ayon sa telepono o pangalan at i-check in sila sa kiosk. |
| **Couldn't look up that code. Please try again.** | Pumalya ang request sa paghahanap, kadalasan dahil nawalan ng koneksyon ang tablet. Suriin ang Wi-Fi at i-scan muli. |
| **You're checked in! No printer is set up on this station.** | Natagpuan ang code, pero walang napiling printer ang tablet na ito (**No Printer**). Walang na-print. Pumili ng printer sa [printer settings](../getting-started/printer-setup.md) o papuntahin ang pamilya sa kiosk na may printer. |
| **You're checked in! No labels needed.** | Natagpuan ang code, pero walang grupo ng pamilya ang may naka-on na **Print Nametag** o **Parent Pickup**, kaya walang ipi-print. |
| **Camera access is needed to scan check-in codes.** | Walang pahintulot sa camera ang app. I-tap ang **Allow Camera**, o ibigay ito sa system settings ng tablet. |

Pagkatapos ng mensahe ng error, nananatiling naka-on ang camera para basta muling subukan ng pamilya. Hindi pinapansin ng ilang segundo ang parehong code pagkatapos itong mabasa, kaya hindi made-doble ang pag-print ng mga label kapag hinawakan ang telepono sa harap ng camera.

## Pagsisimula sa Scanner {#starting-on-the-scanner}

Kung karamihan ng pamilya sa isang station ay nag-che-check in sa telepono nila, buksan ang [Admin Settings](../getting-started/admin-settings.md) at i-on ang **Start on scanner**. Didiretso ang lookup screen sa camera, at pagkatapos mag-print ng labels ng bawat pamilya, mananatili ang kiosk sa scanner sa halip na bumalik sa keypad.

Maaari pa ring gamitin ng pamilyang walang phone check-in ang keypad: i-tap ang **back arrow** sa scan screen para makarating sa paghahanap ayon sa telepono at pangalan. Sa susunod na mag-load ang lookup screen (pagkatapos matapos ang check-in ng pamilyang iyon), muling bubukas ang scanner.

Nakaimbak ang setting sa tablet na iyon lamang, kaya maaari kang magkaroon ng station na scanner-first sa tabi ng normal na self-service kiosk.

## Mga Kaugnay na Artikulo {#related-articles}

- [Self Check-In](../../b1-church/checkin/self-checkin.md) -- kung paano nag-che-check in ang mga pamilya mula sa B1 Church app
- [Looking Up Members](./looking-up-members.md) -- ang keypad at paghahanap ayon sa pangalan
- [Completing Check-In](./completing-checkin.md#label-printing) -- aling mga label ang nagpi-print at bakit
- [Checking Out & Child Safety](./checking-out.md) -- pag-scan ng nakalimbag na label sa pickup
- [Pag-set up ng Printer](../getting-started/printer-setup.md)
