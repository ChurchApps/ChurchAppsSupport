---
title: "Pag-log In sa B1 Church Checkin"
sidebar_label: "Pag-log In"
description: "Mag-sign in sa kiosk app ng B1 Church Checkin gamit ang ChurchApps account, maglagay ng two-factor code kung kailangan, piliin ang simbahan, at unawain ang auto-login sa check-in tablet."
---

# Pag-log In

<div class="article-intro">

Bago magamit ang kiosk para sa check-in, kailangan mong mag-sign in gamit ang ChurchApps account na may access sa iyong simbahan. Tinatalakay ng pahinang ito ang proseso ng unang pag-login, mga two-factor code, pagpili ng simbahan, pag-uugali ng auto-login, at ang link ng privacy policy.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-install ang B1 Church Checkin sa iyong iPad o Android tablet (tingnan ang [Getting Started](./index.md))
- Ihanda ang email at password ng iyong ChurchApps account
- Kailangan ng account ang **Checkin** permission (o **Edit Attendance**) sa iyong simbahan. Idinadagdag ito ng admin sa B1 Admin sa ilalim ng **Settings > Roles** -- tingnan ang [Mga Check-In Kiosk Account](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)

</div>

## Unang Pag-login {#first-time-login}

1. Buksan ang B1 Church Checkin app. Pagkatapos ng splash screen, makikita mo ang card na **Welcome Back** na may logo ng B1 Church Checkin.
2. Ilagay ang iyong **email address** sa field na **Email**.
3. Ilagay ang iyong **password** sa field na **Password**. I-tap ang icon ng mata para ipakita o itago ang iyong tinype.
4. I-tap ang **Login**.

Bine-validate ng app ang iyong mga credential at pinapasok ka. Kung walang laman ang field o hindi valid ang email, may mensaheng tulad ng **Please enter your email address** ang field. Kung mali ang email o password, lalabas ang banner na **Login failed.** at mag-shake ang card.

### Mga Two-Factor Code {#two-factor-codes}

Kung naka-on ang [two-factor sign-in](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) sa account, magbabago ang card at magsasabing **Enter the 6-digit code from your authenticator app, or one of your backup codes.** I-type ang code sa field na **Code or backup code** at i-tap muli ang **Login**. Kapag mali ang code, lalabas ang **That code didn't work. Please try again.**; i-tap ang **Back** para bumalik sa mga field ng email at password.

Kailangan lang ang code sa unang login na ito; pagkatapos nito, mananatiling naka-sign in ang kiosk.

:::info
Ito ang parehong email at password na ginagamit mo sa B1 Admin o sa anumang ibang ChurchApps product. Hindi mo kailangan ng hiwalay na account para sa check-in kiosk, bagaman maraming simbahan ang gumagawa ng nakalaang kiosk account na may **Checkin** permission lamang.
:::

### Privacy Policy {#privacy-policy}

Sa ibaba ng button na **Login**, nakasulat ang **By logging in, I confirm that I have read the privacy policy**. I-tap ang **privacy policy** para buksan ang privacy policy ng ChurchApps sa loob ng app; i-tap ang back arrow para bumalik sa login screen. Nakalagay sa ilalim ng card ang bersyon ng app.

## Pagpili ng Iyong Simbahan {#selecting-your-church}

Pagkatapos ng matagumpay na login, inililista ng screen na **Select a Church** ang mga simbahan kung saan may **Checkin** o **Edit Attendance** permission ang iyong account. Hindi isinasama ang mga simbahan kung saan iba lang ang permission mo. Bawat simbahan ay ipinapakita kasama ang pangalan at logo nito (kung na-configure ito sa B1 Admin).

- Kung ang account mo ay naka-link sa **isang simbahan lang**, makikita mo pa rin ang screen ng pagpili. I-tap ang iyong simbahan para magpatuloy.
- Kung ang account mo ay naka-link sa **maraming simbahan**, i-tap ang simbahang nais mong pagsilbihan ng kiosk na ito. Kapag mahigit walong simbahan, lumalabas ang kahong **Search** sa itaas ng listahan para i-filter ayon sa pangalan.
- Kung **walang** simbahang kwalipikado, ipinapakita ng screen ang **No check-in access** -- *Your account needs the Check-in permission to run this kiosk. Ask your church admin to add it to one of your roles.* I-tap ang **Logout**, ipaidagdag ang permission, at mag-sign in muli.

Kapag napili mo na ang simbahan, ilo-load ng app ang logo at mga setting ng hitsura ng simbahang iyon. Kung wala pang kiosk PIN ang tablet na ito, hihilingin ng screen na **Set Admin PIN** na gumawa ng 4-6 digit na PIN (tingnan ang [Protecting the Kiosk with a PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin)). Pagkatapos, bubuksan ng app ang [services screen](../check-in/selecting-service.md). Lalabas ang logo ng iyong simbahan sa header ng lahat ng susunod na screen; tingnan ang [Kiosk Display, Idle Screen, at Wika](./kiosk-display.md).

Kung hindi ma-load ang simbahan, lalabas ang mensaheng **Couldn't load services.**; suriin ang koneksyon at i-tap muli ang simbahan.

## Auto-Login sa mga Susunod na Pagbisita {#auto-login-on-return-visits}

Pagkatapos ng unang matagumpay na login, iniimbak ng app sa tablet ang isang secure na sign-in token at ang napili mong simbahan. Hindi nito iniimbak ang iyong password. Sa mga susunod na pagbukas ng app, ipinapakita ng splash screen ang progreso nito -- **Checking for updates...**, **Logging in...**, **Loading church data...** -- at pagkatapos:

- Awtomatikong ka nitong sine-sign in gamit ang naka-save na token.
- Ibinabalik ang naka-save na simbahan at didiretso ka sa **services screen** (o sa **Set Admin PIN** muna kung walang PIN ang tablet).
- Babalik sa screen ng **pagpili ng simbahan** kung dati kang nag-sign in pero hindi kailanman nakapili ng simbahan.
- Babalik sa **login screen** kung hindi na valid ang naka-save na sign-in o walang koneksyon ang tablet. Kapag bumalik na ang koneksyon, kadalasang sapat na ang pagsara at muling pagbukas ng app para mag-sign in muli nang hindi nagta-type ulit.

Ang tablet na [nairehistro bilang managed station](./admin-settings.md#registering-a-managed-station) ay nag-sa-sign in gamit ang pagrehistro nito bilang station sa halip na staff account. Kung nabawi na ang station sa B1 Admin, bubukas ang app sa login screen; mag-sign in gamit ang staff account at irehistro muli ang tablet kung dapat itong manatiling tumakbo bilang station.

:::tip
Dahil awtomatikong nag-lo-login ang kiosk, kailangan mo lang ilagay ang mga credential minsan sa paunang setup. Pagkatapos nito, puwede nang buksan ang tablet at handa na itong gamitin.
:::

## Paggamit ng Sarili Mong B1 Server {#using-your-own-b1-server}

Laktawan ang seksyong ito maliban kung [nagpapatakbo ng sarili nitong B1 server](../../developer/deployment/docker.md) ang iyong simbahan. Kumokonekta ang app sa mga karaniwang server ng ChurchApps maliban kung babaguhin mo ito.

1. Sa login screen, i-tap ang **Server** sa ilalim ng login card. Sa tablet na naka-sign in na, buksan ang [Admin Settings](./admin-settings.md) at i-tap ang **Server**.
2. I-type ang **Server address**, gaya ng `https://church.example.org/api`. Dapat itong `https://` na address na may certificate na pinagkakatiwalaan ng tablet. Maaari mong alisin ang `https://`, at kung ang address lamang ng iyong site ang i-type mo, susubukan din ito ng app na may `/api` sa dulo.
3. I-tap ang **Connect**. Sinusuri ng app kung may sumasagot na B1 server sa address na iyon.
4. Kung naka-sign in na ang tablet o may PIN pa ito, may babalang **Change servers?** na nagsasabing *This station will sign out and clear its PIN and waiting lists.* I-tap ang **Change server** para magpatuloy.
5. Mag-sign in gamit ang account sa sarili mong server.

Ipinapakita sa tabi ng **Server** sa login screen ang address na ginagamit. Para bumalik, buksan ang parehong screen at i-tap ang **Use the standard server**.

| Mensahe | Ano ang gagawin |
|---|---|
| **Enter a secure address, such as https://church.example.org/api** | Hindi wasto ang address o nagsisimula ito sa `http://`. |
| **Couldn't reach that address. Check the spelling and that the server is running.** | Walang sumagot. Suriin ang address, ang server, at ang Wi-Fi ng tablet. |
| **That address answered, but it isn't a B1 server.** | May sumagot na website, pero hindi ang B1 API. Isama ang path papunta sa API, karaniwang `/api`. |

:::info
- Hindi ipinapakita ang [guest registration QR code](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code) sa tablet na gumagamit ng sarili nitong server address, dahil hindi alam ng app ang address ng iyong member site. Maaari pa ring [magdagdag ng bisita](../check-in/adding-guests.md) ang mga boluntaryo sa kiosk.
- Kung hindi mo makita ang **Server**, i-update ang B1 Church Checkin mula sa app store.
:::

## Admin Settings {#admin-settings}

Nakatago sa likod ng header logo ang Admin Settings: i-tap ang **church logo nang pitong beses** nang mabilisan at ilagay ang kiosk PIN kung may nakatakda. Mula roon, maaari mong piliin ang station mode (Self Check-in, Assisted Check-in, o Checkout), palitan ang serbisyo o printer, magpatakbo ng station diagnostics, palitan ang PIN, pumili ng scanner camera, magsimula sa scanner, iparehistro ang tablet bilang managed station, palitan ang server, o mag-log out. Tingnan ang [Admin Settings at Kiosk PIN](./admin-settings.md) para sa bawat opsyon.

:::warning
Kapag nag-log out, mabubura ang naka-save na sign-in, ang napiling simbahan, at ang kiosk PIN. Kailangan mong ilagay muli ang iyong email at password para magamit ulit ang kiosk. Mag-log out lang kapag kailangan mong magpalit ng account o i-reconfigure ang kiosk.
:::

## Mga Susunod na Hakbang {#next-steps}

Kapag naka-log in na, [i-set up ang printer](./printer-setup.md), [magtakda ng kiosk PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin), o direktang pumunta sa [check-in workflow](../check-in/index.md).

## Mga Kaugnay na Artikulo {#related-articles}

- [Admin Settings at Kiosk PIN](./admin-settings.md)
- [Check-In Kiosk Accounts](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [Troubleshooting at Offline Behavior](./troubleshooting.md)
