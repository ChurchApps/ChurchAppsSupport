---
title: "Pangkalahatang-tanaw ng B1 Church Checkin"
description: "I-set up ang B1 Church Checkin kiosk app sa iPad o Android tablet para makapag-self check-in ang pamilya, at makapag-print ng label at pickup slip."
---

# Pangkalahatang-tanaw ng B1 Church Checkin

<div class="article-intro">

Ang B1 Church Checkin ay isang self-service kiosk app para sa iPad at Android tablet. Hinahayaan nito ang mga miyembro na hanapin ang kanilang pamilya, italaga ang mga bata sa mga grupo o klase, at mag-print ng name label at parent pickup slip -- lahat nang hindi kailangan ng boluntaryo sa desk. Ilipat ang tablet sa **Assisted Check-in** mode at hahawakan din nito ang check-out, pag-verify ng pickup, at muling pag-print ng label, o gamitin ang **Checkout** mode para sa desk na pickup lamang. Pinapamahalaan ng staff ang mga silid, pinupuntahan ang mga magulang, at nagpapadala ng emergency broadcast mula sa [Live Check-in](../b1-admin/attendance/live-check-in.md) sa B1 Admin.

</div>

## Video ng Tour

<YouTube id="fNZsJi9F-jc" title="Isang Tour ng B1 Check-In" next="Pag-set Up ng Attendance" nextUrl="/docs/b1-admin/attendance/setup" />

## Paano Ito Gumagana

Maglagay ng iPad o Android tablet sa iyong lobby o welcome area. Lalapit ang mga miyembro, hahanapin ang kanilang household gamit ang numero ng telepono o apelyido, susuriin ang kanilang pamilya, pipiliin kung aling grupo ang dadaluhan ng bawat tao, at i-tap ang **Check In**. Awtomatikong nagpi-print ng name label at pickup slip ang app, pagkatapos mag-reset para sa susunod na pamilya.

## Mga Pangunahing Feature

- **Self-service na paghahanap ng miyembro** -- Maghanap gamit ang numero ng telepono o apelyido para mabilis mahanap ang iyong household; lumilitaw ang mga resulta habang nagta-type ka.
- **Pag-scan ng phone check-in** -- Ang mga pamilyang nag-check in sa kanilang telepono ay itinataas ang kanilang QR code at iniimprenta ng kiosk ang kanilang mga label. Maaaring itakda ang isang station na magsimula sa scanner.
- **Check-in announcement** -- Ipakita sa mga pamilya ang mensahe mula sa simbahan bago sila pumili kung sino ang i-check in.
- **Pagrepaso ng household** -- Makita ang lahat ng miyembro ng pamilya na may mga larawan, allergy note, at kasalukuyang takda sa grupo sa isang tingin.
- **Pagtatalaga ng grupo** -- Italaga ang bawat miyembro ng pamilya sa tamang klase o grupo para sa napiling oras ng serbisyo, may gabay sa edad at grade at babala para sa sarado nang kuwarto.
- **Guest check-in** -- Magdagdag ng bisita sa iyong household agad gamit ang unang at apelyido at opsyonal na email.
- **QR guest registration** -- Magpakita ng QR code na maaaring i-scan ng mga bisita para [magparehistro sa sarili nilang telepono](../b1-church/checkin/guest-registration.md) bago mag-check in, o hayaang i-tap nila ang **Register here** para punan ang parehong form sa kiosk.
- **Pag-print ng label** -- Mag-print ng name label para sa mga bata at parent pickup slip na may natatanging security code, gamit ang default na layout o mga label na dinisenyo sa B1 Admin.
- **Mga limitasyon sa kaligtasan ng kuwarto** -- Ang capacity, volunteer ratio, at check-in window na itinakda sa B1 Admin ay ipinapatupad sa oras ng check-in.
- **Attendance milestone** -- Nagpapakita ng confetti ang pagdiriwang sa ika-5, ika-10, ika-15... sunod-sunod na linggo ng isang tao.
- **Check-out at child safety** -- Ang Assisted Check-in at Checkout station ay nagve-verify ng security code o naghahanap ng pamilya sa pangalan, nagpapakita ng pinagkakatiwalaan at hindi awtorisadong sumundo, kinukumpirma ang bawat pickup, at muling nag-p-print ng label. Kusang nalilinis ang hindi natapos na check-in pagkalipas ng dalawang minuto na walang hawak.
- **Managed stations** -- Irehistro ang tablet para tumakbo ito gamit ang sarili nitong limitadong device sign-in sa halip na staff account, at pamahalaan ang mode nito mula sa B1 Admin. Tingnan ang [Pagrehistro ng Managed Station](./getting-started/admin-settings.md#registering-a-managed-station).
- **Network printer support** -- Hanapin ang mga Brother QL at Zebra label printer sa iyong Wi-Fi nang direkta mula sa app, o maglagay ng isa sa pamamagitan ng IP address, pagkatapos magpatakbo ng test print. Gumagana rin ayon sa IP address ang ibang network label printer na nakauunawa sa ZPL o TSPL, at ang mga ESC/POS receipt printer.
- **Kiosk PIN** -- Protektahan ang nakatagong Admin Settings gamit ang 4-6 digit na PIN.
- **Auto-login** -- Pagkatapos ng unang pag-log in, naaalala ng app ang iyong sign-in at dumidiretso sa services screen sa mga susunod na pagbukas.
- **Suporta sa maraming simbahan** -- Kung naka-link ang iyong account sa higit sa isang simbahan, maaari mong piliin kung alin ang gusto mong pag-check-in-an.
- **Branding ng simbahan at idle screen** -- Ipinapakita ng app ang logo ng simbahan at mga kulay ng app, isang opsyonal na background image, at slideshow screensaver kapag walang gumagamit ang kiosk.
- **Labing-anim na wika** -- Sinusunod ng kiosk ang language setting ng tablet.

## Mga Seksyon ng Dokumentasyon

- **[Pagsisimula sa B1 Checkin](./getting-started/index.md)** -- Pag-install ng app, pag-log in, pag-set up ng iyong printer, admin settings, display options, at troubleshooting.
  - [Pag-log In sa B1 Church Checkin](./getting-started/logging-in.md)
  - [Pag-setup ng Printer](./getting-started/printer-setup.md)
  - [Admin Settings at Kiosk PIN](./getting-started/admin-settings.md)
  - [Display ng Kiosk, Idle Screen, at Wika](./getting-started/kiosk-display.md)
  - [Pag-troubleshoot at Offline na Pag-uugali](./getting-started/troubleshooting.md)
- **[Daloy ng Check-In](./check-in/index.md)** -- Ang buong daloy ng check-in mula sa pagpili ng serbisyo hanggang sa pag-print ng mga label at pag-check out.
  - [Pagpili ng Serbisyo](./check-in/selecting-service.md)
  - [Paghahanap ng mga Miyembro](./check-in/looking-up-members.md)
  - [Pag-scan ng Phone Check-In Code](./check-in/scanning-codes.md)
  - [Pagsusuri ng Iyong Sambahayan](./check-in/household-review.md)
  - [Pagtatalaga ng mga Grupo](./check-in/group-assignment.md)
  - [Pagdaragdag ng mga Bisita](./check-in/adding-guests.md)
  - [Pagkumpleto ng Check-In](./check-in/completing-checkin.md)
  - [Pag-check Out at Kaligtasan ng Bata](./check-in/checking-out.md)

:::tip
Pinakamahusay gumagana ang B1 Church Checkin sa 10-pulgadang tablet (iPad o Android) na nakakabit nang patayo kung saan madaling maabot ng mga pamilya; tumatakbo ang app sa portrait orientation. Kunin ang app mula sa [Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998), [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin), o [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/).
:::

:::info
Bago gamitin ang B1 Church Checkin, kailangang i-configure ng administrator ng iyong simbahan ang mga serbisyo, oras ng serbisyo, at grupo sa B1 Admin. Tingnan ang [gabay sa pag-set up ng attendance](../b1-admin/attendance/setup.md) para sa mga detalye. Ang account na nag-sign in sa kiosk ay kailangan ng permisong **Checkin** sa attendance; tingnan ang [Mga Account ng Check-In Kiosk](../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts).
:::

Para sa suporta, mag-email sa [support@churchapps.org](mailto:support@churchapps.org).
