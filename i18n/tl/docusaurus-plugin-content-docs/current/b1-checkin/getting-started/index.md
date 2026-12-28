---
title: "Pagsisimula sa B1 Checkin"
sidebar_label: "Pagsisimula"
description: "I-set up ang B1 Checkin kiosk app sa iPad o Android tablet: i-install, mag-log in, piliin ang simbahan, ikonekta ang label printer, at i-lock ang admin settings."
---

# Pagsisimula sa B1 Church Checkin

<div class="article-intro">

Ang pag-setup ng B1 Church Checkin ay ilang minuto lang. Inaakay ka ng seksyong ito sa pag-install ng app sa iPad o Android tablet, pag-log in gamit ang iyong ChurchApps account, opsyonal na pag-configure ng network label printer, at pag-protekta sa admin settings ng kiosk gamit ang PIN.

</div>

## Ano ang Kailangan Mo

- **Isang iPad o Android tablet** -- Pinakamahusay ang 10-inch na tablet para sa kiosk experience. Naka-portrait ang app.
- **Isang ChurchApps account na may access sa check-in** -- Ang email at password na ginagamit mo para sa B1 Admin o iba pang mga produkto ng ChurchApps, na may **Checkin** permission sa iyong simbahan (tingnan ang [Check-In Kiosk Accounts](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)).
- **Wi-Fi** -- Kailangan ng kiosk ng internet connection para sa bawat check-in; tingnan ang [Troubleshooting and Offline Behavior](./troubleshooting.md).
- **Isang network label printer** (opsyonal) -- Isang Brother QL, Zebra, o ibang [suportadong label printer](./printer-setup.md#supported-printers-and-labels) sa parehong Wi-Fi network, para sa pag-print ng mga name label at parent pickup slip. Maaaring mag-scan ang app ng iyong local network para mahanap ang mga modelong Brother QL at Zebra.

## Pag-install

1. Buksan ang app store sa iyong tablet: ang [Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998) sa iPad, ang [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin) sa Android, o ang [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/) sa Fire tablet.
2. Hanapin ang **B1 Church Check-In**.
3. I-tap ang **Install** (o **Get**) at hintayin na matapos ang download.
4. Buksan ang app. Makikita mo ang splash screen habang nag-i-initialize ito at tumitingin ng mga update.

## Unang Beses na Pag-setup

Kapag binuksan mo ang app sa unang pagkakataon, dadaan ka sa mga hakbang na ito:

1. **[Mag-log in](./logging-in.md)** -- Ilagay ang iyong email at password (at two-factor code kung gumagamit nito ang account).
2. **[Pumili ng simbahan](./logging-in.md#selecting-your-church)** -- Piliin kung aling simbahan ang dapat pagsilbihan ng kiosk na ito.
3. **[Magtakda ng kiosk PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin)** -- Hinihingi ng app ang 4-6 digit na PIN na nagla-lock sa Admin Settings para hindi mabago ng mga pamilya ang configuration ng kiosk.
4. **[Mag-setup ng printer](./printer-setup.md)** -- Buksan ang nakatagong Admin Settings, pumili ng network printer, at magpatakbo ng test print. Laktawan ito kung hindi mo kailangan ng mga label.
5. **Piliin ang station mode** -- Iwanan ang kiosk sa **Self Check-in**, o lumipat sa [Assisted Check-in o Checkout](./admin-settings.md#self-service-and-manned-stations) para sa desk na pinapatakbo ng boluntaryo. Opsyonal na [iparehistro ito bilang managed station](./admin-settings.md#registering-a-managed-station) para hindi na ito tumakbo gamit ang staff account.
6. **[Magpatakbo ng station diagnostics](./admin-settings.md#station-diagnostics)** -- Suriin ang koneksyon, camera, at printer bago ang unang serbisyo.

Pagkatapos ng unang login, sine-save ng app ang iyong sign-in at pagpili ng simbahan. Sa mga susunod na pagbukas, dumiretso na ito sa services screen nang awtomatiko.

:::info
Sinusuri ng app ang mga over-the-air update sa bawat pagsisimula. Kung may available na update, awtomatiko itong magda-download at mag-a-apply bago ka makarating sa login o services screen.
:::

:::tip
Siguraduhing na-configure na ng administrator ng iyong simbahan ang mga serbisyo, oras ng serbisyo, at mga grupo sa B1 Admin bago i-setup ang kiosk. Tingnan ang [gabay sa pag-setup ng attendance](../../b1-admin/attendance/setup.md) para sa mga detalye.
:::

## Sa Seksyong Ito

- [Pag-log In](./logging-in.md) -- Login, two-factor code, pagpili ng simbahan, auto-login, at privacy policy.
- [Pag-setup ng Printer](./printer-setup.md) -- Paano tumuklas, pumili, at mag-test ng iyong label printer, at basahin ang printer diagnostics log.
- [Admin Settings at Kiosk PIN](./admin-settings.md) -- Ang nakatagong admin menu, ang kiosk PIN, mga station mode, managed station, diagnostics, at pag-log out.
- [Kiosk Display, Idle Screen, at Wika](./kiosk-display.md) -- Ang mga setting ng branding, screensaver, at wika na sinusunod ng kiosk.
- [Troubleshooting at Offline Behavior](./troubleshooting.md) -- Ano ang ibig sabihin ng bawat mensahe at ang ginagawa ng kiosk kapag walang koneksyon.

## Mga Susunod na Hakbang

Kapag naka-setup na ang kiosk, alamin ang buong daloy sa [Workflow ng Check-In](../check-in/index.md).
