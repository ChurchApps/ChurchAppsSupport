---
title: "Admin Settings at Kiosk PIN"
sidebar_label: "Admin Settings"
description: "Buksan ang nakatagong Admin Settings sa B1 Checkin kiosk, protektahan ito ng PIN, lumipat sa pagitan ng self-service at manned station mode, at mag-log out sa tablet."
---

# Admin Settings at Kiosk PIN

<div class="article-intro">

May nakatagong screen na **Admin Settings** ang bawat tablet ng B1 Church Checkin para sa volunteer o staff na nag-aalaga nito. Mula roon, mapapalitan mo ang serbisyo o printer, mapoprotektahan ang kiosk ng PIN, mabubuksan ang mga kasangkapan ng manned station, maitatakda ang tablet na magsimula sa camera scanner, makapagpapadala ng emergency broadcast, o makapag-log out. Nasa mismong tablet ang mga setting na ito, kaya maaaring magkaiba ang pagkaka-set up ng bawat kiosk.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- [Mag-log in](./logging-in.md) sa kiosk at piliin ang iyong simbahan
- Kung nakapagtakda na ng kiosk PIN, alamin ang PIN -- walang paraan para ito i-reset mula sa loob ng app

</div>

## Pagbubukas ng Admin Settings

Sadyang nakatago ang Admin Settings para hindi mabago ng mga pamilyang gumagamit ng kiosk ang configuration nito.

1. I-tap ang **logo ng simbahan** sa header nang **pitong beses** nang mabilisan. Maghintay nang higit sa dalawang segundo at magsisimulang muli ang bilang.
2. Kung may nakatakdang kiosk PIN, lalabas ang window na **Enter Admin PIN**. I-type ang PIN sa number pad at i-tap ang **OK**.
3. Bubukas ang screen na **Admin Settings**.

I-tap ang **Back to Kiosk** sa ibaba para bumalik sa screen na pinanggalingan mo.

:::tip
Kapag may napiling printer, may maliit na status dot sa kanang gilid ng header. Ang pag-tap dito ay direktang nagbubukas ng [printer settings](./printer-setup.md); lalabas muna ang PIN prompt kung may nakatakdang PIN.
:::

## Mga Opsyon sa Admin Settings

| Opsyon | Ano ang ginagawa nito |
|---|---|
| **Change Service** | Bumabalik sa [screen ng mga serbisyo](../check-in/selecting-service.md) para makapili ka ng ibang serbisyo para sa kiosk na ito. |
| **Change Printer** | Binubuksan ang [printer settings](./printer-setup.md) para mag-scan, pumili, at mag-test ng label printer. |
| **Set Admin PIN** / **Change Admin PIN** | Gumagawa o nagpapalit ng PIN na nagpoprotekta sa Admin Settings. Nagbabasang **Set Admin PIN** hanggang may umiiral na PIN. Tingnan ang [Protecting the Kiosk with a PIN](#protecting-the-kiosk-with-a-pin). |
| **Emergency broadcast** | Nagte-text sa mga guardian ng bawat sambahayang naka-check in sa isang serbisyo. Tingnan ang [Emergency Broadcast](../check-in/checking-out.md#emergency-broadcast). |
| **Manned station mode** | Switch. Dinadagdagan ang station na ito ng check-out, paging, reprint, at pag-edit ng profile. Tingnan ang [Self-Service and Manned Stations](#self-service-and-manned-stations). |
| **Start on scanner** | Switch. Binubuksan ang camera scanner sa halip na keypad, at bumabalik dito pagkatapos ng bawat check-in. Tingnan ang [Starting on the Scanner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Logout** | Nag-sa-sign out sa tablet mula sa kiosk account. Tingnan ang [Logging Out](#logging-out). |

Nakalagay sa ibaba ng screen ang numero ng bersyon ng app. Itago ito kung makikipag-ugnayan ka sa support.

## Pagprotekta sa Kiosk ng PIN {#protecting-the-kiosk-with-a-pin}

Kung walang PIN, sinumang nakakaalam ng pitong-tap na galaw ay makakabukas ng Admin Settings. Mahigpit na inirerekomenda ang PIN sa anumang tablet na naiwan sa lobby.

### Pagtatakda ng PIN

1. Buksan ang Admin Settings at i-tap ang **Set Admin PIN**.
2. Sa ilalim ng **Enter a PIN**, i-type ang **4 hanggang 6 na digit** sa number pad. Napupuno ang anim na bilog sa itaas ng keypad habang nagta-type ka; ang huling dalawa ay naka-dashed dahil opsyonal ang mga ito. I-tap ang **Continue**. Ang PIN na mas maikli sa apat na digit ay magpapakita ng **PIN must be at least 4 digits**.
3. Sa ilalim ng **Confirm your PIN**, i-type ulit ang parehong digit at i-tap ang **Confirm your PIN**. Kung magkaiba ang dalawang entry, ipapakita ng app ang **PINs do not match. Please try again.** at buburahin ang pangalawang entry.

Agad na nagkakabisa ang PIN. Mula ngayon, ang pitong-tap na galaw at ang header printer dot ay parehong hihingi nito.

### Pagpapalit ng PIN

1. Buksan ang Admin Settings (ilagay ang kasalukuyang PIN) at i-tap ang **Change Admin PIN**.
2. Ilagay ang **kasalukuyang PIN** at i-tap ang **OK**.
3. Ilagay ang **bagong PIN** at i-tap ang **Continue**, pagkatapos kumpirmahin ito.

### Maling PIN at Lockout

Bawat maling entry ay nagpapakita ng **Incorrect PIN. Please try again.** kasama ang bilang ng natitirang pagsubok. Pagkatapos ng **tatlong** maling pagsubok, mala-lock ang keypad nang **30 segundo** na may countdown at mensaheng **Too many failed attempts. Please wait.** Nire-reset ang bilang kapag natapos ang lockout o nailagay ang tamang PIN.

:::warning
Walang opsyong "forgot PIN". Nakaimbak lamang ang PIN sa tablet, kaya kung walang nakakaalala nito, ang tanging paraan pabalik sa Admin Settings ay i-clear ang data ng app o i-uninstall at i-install muli ito, pagkatapos [mag-log in](./logging-in.md) at i-set up muli ang kiosk. Isulat ang PIN sa lugar na madaling makita ng iyong check-in team.
:::

### Pag-alis ng PIN

Hindi maaaring alisin ang PIN nang mag-isa. Binubura ng [pag-log out](#logging-out) ang PIN kasama ng pagpili ng simbahan; pagkatapos mag-log in muli, bukas na ang kiosk hanggang magtakda ka ng bagong PIN.

## Self-Service at Manned Stations {#self-service-and-manned-stations}

Nagsisimula ang bawat kiosk sa mode na **self-service**, kung saan pinapatakbo ng mga pamilya ang buong check-in nila. Ang pag-on ng **Manned station mode** ay nagdadagdag ng mga kasangkapang para sa station na binabantayan ng isang volunteer:

- Isang button na **Check out** sa [lookup screen](../check-in/looking-up-members.md), na nagbubukas ng [check-out flow](../check-in/checking-out.md) na may pag-type ng security code, pag-scan, at paghahanap ayon sa pangalan o telepono.
- Isang **pencil icon** sa bawat card ng miyembro ng sambahayan para sa [pag-edit ng profile ng tao](../check-in/household-review.md#editing-a-profile-manned-stations) -- pangalan, birth date, mobile phone, email, at name tag notes.
- Mga button na **Page parent** at **Reprint labels** sa check-out screen.

Sa tablet na ito lamang nalalapat ang switch at naaalala ito kahit mag-restart. I-tap ang row o ang switch para i-toggle ito; magkakabisa ang pagbabago sa susunod na ipakita ang lookup screen.

:::tip
Karaniwang set-up ang isa o dalawang self-service kiosk sa lobby kasama ang isang manned station sa check-in desk ng mga bata para sa check-out, mga tanong, at nawalang label.
:::

## Pagsisimula sa Scanner

I-on ang **Start on scanner** sa station kung saan karamihan ng pamilya ay [nagche-check in sa telepono](../../b1-church/checkin/self-checkin.md) muna at kailangan lamang ng naka-print na label. Didiretso ang lookup screen sa camera scanner at mananatili roon pagkatapos mag-print ng label ng bawat pamilya. Nakalahad ang detalye sa [Pag-scan ng Check-In Code sa Telepono](../check-in/scanning-codes.md#starting-on-the-scanner).

## Pag-log Out {#logging-out}

1. Buksan ang Admin Settings at i-tap ang **Logout**.
2. Magtatanong ang kumpirmasyon ng **Secret Menu** ng **Are you sure you want to logout?** I-tap ang **Logout** para kumpirmahin o ang **Cancel** para manatiling naka-sign in.

Binubura ng pag-log out ang naka-save na sign-in, ang pagpili ng simbahan, at ang kiosk PIN, at bumabalik sa [login screen](./logging-in.md). Nananatili sa tablet ang mga setting ng printer, **Manned station mode**, at **Start on scanner**, kaya pagkatapos mag-log in muli, hindi mo na kailangang i-set up muli ang printer.

:::warning
Mag-log out lamang kapag kailangan mong magpalit ng account o simbahan. Ang kiosk na naka-log out ay nangangailangan ng email ng account, password, at anumang two-factor code bago makapag-check in ng sinuman.
:::

## Ano ang Nakaimbak sa Tablet

| Item | Saan itinatakda | Binubura ng |
|---|---|---|
| Sign-in token (hindi ang password mo) | [Pag-log in](./logging-in.md) | Logout |
| Napiling simbahan at logo nito | Pagpili ng simbahan | Logout |
| Kiosk PIN at lock | Admin Settings | Logout |
| Napiling printer | [Printer settings](./printer-setup.md) | Pagpili ng **No Printer** |
| Manned station mode, Start on scanner | Admin Settings | Pag-off ng switch |
| Naka-cache na label template at kiosk theme | Awtomatikong dina-download | Nire-refresh sa bawat load |

## Mga Kaugnay na Artikulo

- [Logging In](./logging-in.md) -- pag-sign in at pagpili ng simbahan
- [Printer Setup](./printer-setup.md) -- pagpili at pag-test ng label printer
- [Checking Out at Child Safety](../check-in/checking-out.md) -- ang mga kasangkapan ng manned station
- [Kiosk Display, Idle Screen, at Wika](./kiosk-display.md) -- mga setting para sa buong simbahan na sinusunod ng kiosk na ito
