---
title: "Admin Settings at Kiosk PIN"
sidebar_label: "Admin Settings"
description: "Buksan ang nakatagong Admin Settings sa B1 Checkin kiosk, protektahan ito ng PIN, pumili ng Self Check-in, Assisted Check-in, o Checkout mode, magrehistro ng managed station, magpatakbo ng station diagnostics, at mag-log out sa tablet."
---

# Admin Settings at Kiosk PIN

<div class="article-intro">

Bawat tablet ng B1 Church Checkin ay may nakatagong screen na **Admin Settings** para sa volunteer o staff na nag-aalaga nito. Mula roon, pipiliin mo ang station mode, papalitan ang serbisyo o printer, susubukin ang station, poprotektahan ang kiosk ng PIN, pipiliin ang scanner camera, gagawing magsimula ang tablet sa camera scanner, irerehistro ito bilang managed station, o mag-log out. Nasa mismong tablet ang mga setting na ito, kaya maaaring magkaiba ang pagkaka-set up ng bawat kiosk.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- [Mag-log in](./logging-in.md) sa kiosk at piliin ang iyong simbahan
- Alamin ang kiosk PIN -- walang paraan para ito i-reset mula sa loob ng app

</div>

## Pagbubukas ng Admin Settings

Sadyang nakatago ang Admin Settings para hindi mabago ng mga pamilyang gumagamit ng kiosk ang configuration nito.

1. I-tap ang **logo ng simbahan** sa header nang **pitong beses** nang mabilisan. Maghintay nang higit sa dalawang segundo at magsisimulang muli ang bilang. Gumagana ang galaw na ito kapag may napiling simbahan na.
2. Kung may nakatakdang kiosk PIN, lalabas ang window na **Enter Admin PIN**. I-type ang PIN sa number pad at i-tap ang **OK**.
3. Bubukas ang screen na **Admin Settings**.

I-tap ang **Back to Kiosk** sa ibaba para umalis. Binubura ng kiosk ang pamilyang nasa proseso at bumabalik sa start screen para sa station mode nito (ang lookup screen, o ang check-out keypad sa isang Checkout station), o sa services screen kung wala pang napiling serbisyo.

:::tip
Kapag napili na ang isang serbisyo, may maliit na indicator ng status ng printer sa kanang gilid ng header. Ang pag-tap dito ay direktang nagbubukas ng [printer settings](./printer-setup.md); lalabas muna ang PIN prompt kung may nakatakdang PIN. Tingnan ang [Printer Status sa Header](./printer-setup.md#the-printer-status-dot).
:::

## Mga Opsyon sa Admin Settings {#the-admin-settings-options}

Ang screen ay may dalawang bahagi: **Station mode** sa itaas at **Device settings** sa ibaba nito.

| Opsyon | Ano ang ginagawa nito |
|---|---|
| **Station mode** | Pumili ng **Self Check-in**, **Assisted Check-in**, o **Checkout**. Tingnan ang [Mga Station Mode](#self-service-and-manned-stations). |
| **Change Service** | Bumabalik sa [screen ng mga serbisyo](../check-in/selecting-service.md) para makapili ka ng ibang serbisyo para sa kiosk na ito. |
| **Change Printer** | Binubuksan ang [printer settings](./printer-setup.md) para mag-scan, pumili, at mag-test ng label printer. |
| **Station diagnostics** | Sinusuri ang koneksyon, ang service, ang camera, at ang printer. Tingnan ang [Diagnostics ng Station](#station-diagnostics). |
| **Set Admin PIN** / **Change Admin PIN** | Gumagawa o nagpapalit ng PIN na nagpoprotekta sa Admin Settings. Tingnan ang [Protecting the Kiosk with a PIN](#protecting-the-kiosk-with-a-pin). |
| **Scanner camera** | Nagpapakita ng **Front** o **Rear**. I-tap para palitan kung aling camera ang bubuksan ng mga code scanner. Ang front camera ang default, para sa tablet na nakaharap sa pamilya. |
| **Start on scanner** | Switch. Binubuksan ang camera scanner sa halip na keypad, at bumabalik dito pagkatapos ng bawat check-in. Hindi ipinapakita sa Checkout mode. Tingnan ang [Starting on the Scanner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Register station** | Ginagawang managed station ang tablet na ito na may sarili nitong device sign-in. Ipinapakita lamang hanggang marehistro ang tablet. Tingnan ang [Pagrehistro ng Managed Station](#registering-a-managed-station). |
| **Server** | Nagpapakita ng **Standard server**, o ng address ng sarili ng simbahan mong B1 server. Baguhin lamang ito kung may sariling server ang simbahan mo; mag-si-sign out ang tablet kapag binago ito. Tingnan ang [Using Your Own B1 Server](./logging-in.md#using-your-own-b1-server). |
| **Logout** | Nag-sa-sign out sa tablet. Tingnan ang [Logging Out](#logging-out). |

Nakalagay sa ibaba ng screen ang numero ng bersyon ng app. Itago ito kung makikipag-ugnayan ka sa support.

:::info
Inilipat na palabas ng kiosk ang opsyong **Emergency broadcast**. Ang staff ay nagpapadala na ngayon ng emergency broadcast at parent page mula sa [Live Check-in](../../b1-admin/attendance/live-check-in.md) sa B1 Admin.
:::

## Pagprotekta sa Kiosk ng PIN {#protecting-the-kiosk-with-a-pin}

Hinihingi ng kiosk ang PIN bilang bahagi ng setup: kaagad pagkatapos mong [piliin ang iyong simbahan](./logging-in.md#selecting-your-church), at tuwing magsisimula ang app sa tablet na walang PIN, hihilingin ng screen na **Set Admin PIN** na *Create a 4-6 digit PIN to protect admin settings* bago bumukas ang services screen.

### Pagtatakda ng PIN

1. Sa screen na **Set Admin PIN** (o sa Admin Settings, **Set Admin PIN**), i-type ang **4 hanggang 6 na digit** sa number pad sa ilalim ng **Enter a PIN**. Napupuno ang anim na bilog sa itaas ng keypad habang nagta-type ka; ang huling dalawa ay naka-dashed dahil opsyonal ang mga ito. I-tap ang **Continue**. Ang PIN na mas maikli sa apat na digit ay magpapakita ng **PIN must be at least 4 digits**.
2. Sa ilalim ng **Confirm your PIN**, i-type ulit ang parehong digit at i-tap ang **Confirm your PIN**. Kung magkaiba ang dalawang entry, ipapakita ng app ang **PINs do not match. Please try again.** at buburahin ang pangalawang entry.

Agad na nagkakabisa ang PIN. Mula ngayon, ang pitong-tap na galaw at ang header printer indicator ay parehong hihingi nito.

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

Hindi maaaring alisin ang PIN nang mag-isa. Binubura ng [pag-log out](#logging-out) ang PIN kasama ng pagpili ng simbahan; pagkatapos mag-log in muli at pumili ng simbahan, hihingi ang kiosk ng bagong PIN.

## Mga Station Mode {#self-service-and-manned-stations}

Sa ilalim ng **Station mode**, i-tap ang isa sa tatlong mode. Tanging sa tablet na ito nalalapat ang pagpili, at naaalala ito kahit mag-restart.

| Mode | Ipinapakita sa tablet bilang | Ginagawa ng station |
|---|---|---|
| **Self Check-in** | *Families check themselves in and print labels.* | Ang default. Naghahanap o nag-si-scan ang mga pamilya, pumipili ng mga silid, at nagpi-print ng sarili nilang label. Walang check-out sa station na ito. |
| **Assisted Check-in** | *Help families, manage waiting arrivals and handle pickups.* | Para sa desk na binabantayan ng isang volunteer. Nagdaragdag ng mga kasangkapan sa check-out, pag-edit ng profile, at waiting list (tingnan sa ibaba). |
| **Checkout** | *Verify pickups and return to the code keypad.* | Desk para sa pickup lamang. Bumubukas ang station sa [check-out](../check-in/checking-out.md) code keypad sa halip na sa lookup screen, at bumabalik dito pagkatapos ng bawat pickup. Hindi ito makapag-check in ng kahit sino. |

**Assisted Check-in** ay nagdaragdag ng mga kasangkapang ito:

- Isang button na **Check out** sa [lookup screen](../check-in/looking-up-members.md), na nagbubukas ng [check-out flow](../check-in/checking-out.md) na may pag-type ng security code, pag-scan, at paghahanap ayon sa pangalan o telepono.
- Isang **pencil icon** sa bawat card ng miyembro ng sambahayan para sa [pag-edit ng profile ng tao](../check-in/household-review.md#editing-a-profile-manned-stations) -- pangalan, birth date, mobile phone, email, at name tag notes. Hindi ipinapakita ang pencil sa mga registered station.
- **Reprint labels** sa check-out screen.
- Ang **Arrival list**, isang waiting list para sa mga pamilyang dumarating habang hindi maabot ng kiosk ang server. Tingnan ang [Pagpapanatili ng Waiting List Habang May Outage](./troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Ang **Checkout** station ay mayroon ding check-out, reprinting, scanning, at name search. Dahil hindi ito nagche-check in ng kahit sino, hindi nito pinapansin ang check-in schedule ng serbisyo at bukas pa rin ito kahit sarado ang check-in window ng lahat ng service time.

:::tip
Karaniwang set-up ang isa o dalawang Self Check-in kiosk sa lobby, isang Assisted Check-in station sa desk ng mga bata para sa mga tanong at nawalang label, at isang Checkout station malapit sa mga pinto ng classroom tuwing pickup.
:::

Kapag marehistro na ang tablet ([registered](#registering-a-managed-station)), pinamamahalaan na ang mode nito mula sa B1 Admin at naka-grey out ang mga opsyon ng mode sa tablet. Ipinapakita ng screen ang **Managed in B1Admin** at ang pangalan ng station.

## Diagnostics ng Station {#station-diagnostics}

I-tap ang **Station diagnostics** para subukan ang station bago buksan ang check-in. Sinusuri ng screen ang:

- **Membership API** at **Attendance API** -- **Connected**, o **Check connection or permissions** kung hindi maabot ng tablet ang server o kulang ang access ng account. I-tap ang **Run checks again** para ulitin.
- **Service** -- ang mga pangalan ng mga service time ng napiling serbisyo, o **Select a service**.
- **Camera** -- i-tap ang **Test camera** para magbukas ng preview gamit ang napiling scanner camera. Nag-uulat ito ng **Preview opened**, **Permission denied**, o **Camera unavailable**.
- **Label printer** -- ang modelo ng napiling printer, o **No printer selected**. I-tap ang **Print test label** para mag-print ng maikling test label, pagkatapos suriin ang mismong label: ang **Driver confirmed · check label** ay nangangahulugang tinanggap ito ng printer. Sa web browser, ang row na ito ay nagbabasang **Requires the native app**.

## Pagrehistro ng Managed Station {#registering-a-managed-station}

Bilang default, nananatiling naka-sign in ang kiosk gamit ang staff account na nag-log in, at kaya nitong gawin ang anumang pinapayagan ng mga permiso ng account na iyon. Ang pagrehistro ng tablet ay pinapalitan ang sign-in na iyon ng sarili nitong device sign-in na kayang gawin lamang ang mga gawain ng kiosk na pinapayagan ng station mode nito. Ang mga registered station ay nakalista, pinapalitan ang pangalan, nililipat ang mode, at binabawi sa tab na **Stations** ng [Live Check-in](../../b1-admin/attendance/live-check-in.md#stations) sa B1 Admin.

Kailangan ng account na naka-sign in sa kiosk ang permiso na **Edit Church Settings** para makapagrehistro ng station.

1. Tapusin ang anumang check-in na nasa proseso at burahin ang waiting list.
2. Sa **Station mode**, piliin ang mode na dapat gamitin ng station na ito.
3. I-tap ang **Register station**.
4. I-type ang **Station name** (hanggang 60 karakter), gaya ng "Nursery checkout", at i-tap ang **Register device**.

Pinapalitan ng kiosk ang staff sign-in ng sarili ng station at bumabalik sa start screen nito. Kung mabigo ang pagrehistro, ipapakita nito ang **Registration failed. Check the connection and Settings Edit permission.**

Pagkatapos ng pagrehistro:

- Pinapanatili ng native app ang pagrehistro kahit mag-restart, at awtomatikong nag-sa-sign in gamit ito. Sa web browser, tatagal lamang ang pagrehistro hanggang mag-reload ang page.
- Nagtatanong ang station sa server humigit-kumulang bawat 15 segundo. Kapag may nagpalit ng mode nito sa B1 Admin, binubura ng station ang pamilya sa screen at lumilipat sa start screen ng bagong mode. Kapag binawi ang station, nag-sa-sign out ito at bumabalik sa login screen.
- Maaari pa ring maghanap ng pamilya, mag-check in sa kanila, magdagdag ng bisita, at magtala ng pickup ang station ayon sa pinapayagan ng mode nito, pero hindi nito maaaring i-edit ang mga profile.
- Kapag nag-sign in muli sa tablet gamit ang staff account, aalisin ang pagrehistro ng station sa tablet. Bawiin ang lumang pagrehistro sa B1 Admin para hindi ito manatili sa listahan.

:::warning
Ang pag-log out sa isang registered na tablet ay hindi binabawi ang pagrehistro nito sa server. Kapag itinigil mo o pinalitan ang isang tablet, bawiin ito sa tab na **Stations** ng Live Check-in.
:::

## Pagsisimula sa Scanner

I-on ang **Start on scanner** sa station kung saan karamihan ng pamilya ay [nagche-check in sa telepono](../../b1-church/checkin/self-checkin.md) muna at kailangan lamang ng naka-print na label. Didiretso ang lookup screen sa camera scanner at mananatili roon pagkatapos mag-print ng label ng bawat pamilya. Nakalahad ang detalye sa [Pag-scan ng Check-In Code sa Telepono](../check-in/scanning-codes.md#starting-on-the-scanner).

## Pag-log Out {#logging-out}

1. Buksan ang Admin Settings at i-tap ang **Logout**.
2. Lilitaw ang isang window na nagtatanong ng **Are you sure you want to logout?** at nagbababala: *Signing out clears your waiting lists on this station for all services. Complete any pending check-ins first.* I-tap ang **Logout** para kumpirmahin o ang **Cancel** para manatiling naka-sign in.

Binubura ng pag-log out ang naka-save na sign-in (o ang pagrehistro ng station), ang pagpili ng simbahan, ang kiosk PIN, at anumang waiting list, ibinabalik ang station mode sa **Self Check-in**, at bumabalik sa [login screen](./logging-in.md). Nananatili sa tablet ang mga setting ng printer, **Scanner camera**, **Start on scanner**, at **Server**, kaya pagkatapos mag-log in muli, hindi mo na kailangang i-set up muli ang printer.

:::warning
Mag-log out lamang kapag kailangan mong magpalit ng account o simbahan. Ang kiosk na naka-log out ay nangangailangan ng email ng account, password, at anumang two-factor code bago makapag-check in ng sinuman.
:::

## Ano ang Nakaimbak sa Tablet

| Item | Saan itinatakda | Binubura ng |
|---|---|---|
| Sign-in token (hindi ang password mo), o ang pagrehistro ng station | [Pag-log in](./logging-in.md) o **Register station** | Logout |
| Napiling simbahan at logo nito | Pagpili ng simbahan | Logout |
| Kiosk PIN at lock | Admin Settings | Logout |
| Station mode | Admin Settings (o B1 Admin para sa registered station) | Logout, na nagbabalik nito sa Self Check-in |
| Waiting list (huling apat na digit ng telepono lamang, hanggang dalawang oras) | Arrival list sa Assisted Check-in station | Pag-alis ng bawat entry, pag-expire, o Logout |
| Napiling printer | [Printer settings](./printer-setup.md) | Pagpili ng **No Printer** |
| Scanner camera, Start on scanner | Admin Settings | Pagbabago ng setting |
| Server address, kung may sariling server ang simbahan | Login screen o Admin Settings | **Use the standard server** |
| Naka-cache na label template at kiosk theme | Awtomatikong dina-download | Nire-refresh sa bawat load |

## Mga Kaugnay na Artikulo

- [Logging In](./logging-in.md) -- pag-sign in at pagpili ng simbahan
- [Printer Setup](./printer-setup.md) -- pagpili at pag-test ng label printer
- [Checking Out at Child Safety](../check-in/checking-out.md) -- ang mga kasangkapan ng Assisted Check-in at Checkout station
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) -- pagsubaybay sa mga silid at pamamahala ng registered station sa B1 Admin
- [Kiosk Display, Idle Screen, at Wika](./kiosk-display.md) -- mga setting para sa buong simbahan na sinusunod ng kiosk na ito
