---
title: "Pagkonekta sa mga Provider"
description: "Ikonekta ang FreePlay sa content provider sa TV gamit ang QR code, isang one-time code, o walang sign-in, pagkatapos i-adjust ang Provider Settings nito o putulin ang koneksyon."
---

# Pagkonekta sa mga Provider

<div class="article-intro">

Bago ka makapag-browse ng content mula sa isang provider, kailangan mo munang kumonekta dito sa TV. Pumipindot lang nang isang beses ang mga pampublikong provider. Ang mga provider na may sarili mong file o bayad na curriculum ay humihingi ng sign-in mula sa iyong telepono o computer, kaya hindi mo kailangang mag-type ng password gamit ang remote.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-install at buksan ang FreePlay -- tingnan ang [Getting Started](../getting-started/index.md)
- Ihanda ang remote ng iyong TV para sa pag-navigate
- Para sa mga provider na nangangailangan ng sign-in, ihanda ang iyong telepono at alamin ang login ng account

</div>

:::tip Nagse-set up ng B1 Admin + FreePlay nang sabay?
Ang aming **<a href="/guides/freeplay-b1admin" target="_blank">step-by-step na gabay</a>** ay gagabay sa pag-link ng B1 Admin, pag-iskedyul ng lesson, at pagkonekta ng FreePlay -- lahat sa iisang lugar. Buksan ito sa bagong tab para masundan.
:::

## Pag-browse ng mga Available na Provider

1. Buksan ang **Settings** sa ibaba ng sidebar, pagkatapos ay piliin ang **Providers** para buksan ang screen na **Content Providers**
2. Makikita mo ang isang grid ng mga provider card, na bawat isa ay nagpapakita ng logo at pangalan ng provider
3. Ang mga nakakonektang provider ay nagpapakita ng berdeng badge na **Connected** sa ilalim ng kanilang pangalan
4. Ang mga provider na hindi pa available ay nagpapakita ng label na **Coming Soon**

Nakadepende sa provider ang paraan ng pagkonekta:

| Provider | Paano kumokonekta |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Walang sign-in. Kumokonekta agad pagkapili mo ng card |
| **SignPresenter**, **B1.Church** | I-scan ang QR code o bisitahin ang web address, pagkatapos ilagay ang maikling code na nakikita sa TV |
| **Dropbox**, **OneDrive**, **GO! Curriculum** | I-scan ang QR code at mag-sign in sa iyong account sa telepono. Walang code na kailangang i-type |

## Pagkonekta Nang Walang Authentication

Hindi nangangailangan ng login ang Lessons.church, Bible Project, at Jesus Film Project. Piliin ang card at kakonekta agad ang FreePlay, idadagdag ang provider sa listahan ng **Browse** sa sidebar, at bubuksan ang content browser nito.

## Device Flow Authentication (QR Code)

Gumagamit ang SignPresenter at B1.Church ng device flow, katulad ng kung paano ka nag-sign in sa mga streaming app sa TV:

1. Piliin ang provider card sa screen na **Content Providers**
2. Magpapakita ang FreePlay ng screen na **Connect to** na may pangalan ng provider, QR code, at web address, kasama ang tagubiling **Scan the QR code with your phone, or visit** ang address **and enter the code below**
3. I-scan ang QR code gamit ang iyong telepono, o bisitahin ang address sa anumang device
4. Ilagay ang code na nasa ilalim ng **Enter this code:** sa TV
5. Kumpletuhin ang sign-in sa iyong telepono o computer
6. Mapapansin ng FreePlay ang pag-apruba at ipapakita ang **Connected!**, pagkatapos ang **Loading your content...**
7. Awtomatikong magbubukas ang content browser

:::info
Ang kumikislap na indicator na **Waiting for confirmation** at ang linyang **Check your phone to confirm** ay nagpapakita na tinitingnan ng FreePlay ang iyong pag-apruba. Binibilang ng **Code expires in N minutes** kung gaano katagal ang natitira sa iyo. Kapag naubos ito, makikita mo ang **Authentication code expired. Please try again.** Piliin ang **Generate New Code** para sa bagong code, o **Cancel** para bumalik.
:::

Kapag ikinokonekta mo ang **B1.Church**, maaaring magtalaga ng uri ng plan sa TV na ito ang pag-apruba sa B1 Admin. Sa kasong iyon, bubuksan ng FreePlay ang screen ng plan download sa halip na browser, at lalabas ang **Today's Plan** sa sidebar. Tingnan ang [Playing Today's Plan](../plan-mode/playing-todays-plan.md).

## Phone Sign-In (QR Code Lang) {#phone-sign-in-qr-code-only}

Ang **Dropbox**, **OneDrive**, at **GO! Curriculum** ay gumagamit ng QR-code sign-in na walang code na kailangang i-type:

1. Piliin ang provider card sa screen na **Content Providers**
2. Magpapakita ang FreePlay ng screen na **Connect to** na may pangalan ng provider at QR code: **Scan the QR code with your phone to authorize access. Your TV will connect automatically once you approve.**
3. I-scan ang QR code gamit ang iyong telepono at mag-sign in sa account mo sa provider na iyon (ang iyong Dropbox account, ang iyong Microsoft account para sa OneDrive, o ang iyong gocurriculum.com account para sa GO! Curriculum)
4. Aprubahan ang access. Ipinapakita ng TV ang **Connecting...**, pagkatapos ang **Connected!**, at bubuksan ang content browser

Ipinapakita ng **Code expires in N minutes** kung gaano katagal ang mayroon ka para tapusin ang sign-in. Kapag tinanggihan ang sign-in o naubos ang oras, ipinapaliwanag ng screen kung ano ang nangyari (halimbawa **Authorization session expired. Please try again.**) at nag-aalok ng **Try Again**. Piliin ang **Cancel** para bumalik sa screen na **Content Providers**.

:::tip
Ang GO! Curriculum ay nagpapakita lamang ng mga age group at video na kasama sa iyong Go membership. Mag-sign in gamit ang account na may membership ng simbahan mo.
:::

## Mga Setting ng Provider {#provider-settings}

Ang pagpili ng provider card na may badge na **Connected** ay magbubukas ng screen nitong **Provider Settings**, na may heading na logo at pangalan ng provider. Bawat row ay isang switch na ina-toggle mo gamit ang **Select**:

- **Browse Library** -- *Ipakita ang content library ng provider na ito sa menu.* I-off para itago ang provider sa listahan ng **Browse** sa sidebar nang hindi ito dinidiskonekta. Kapaki-pakinabang ito para sa provider na ginagamit mo lamang sa mga anunsiyo. I-on muli para mag-browse ulit
- **Auto-Download Today's Lesson** -- *Gamitin ang provider na ito bilang pinagmumulan ng lesson ngayong araw at i-pre-download ang mga file.* Lumalabas lamang para sa **B1.Church**. Tingnan ang [Playing Today's Plan](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Use for Announcements** -- *Pumili ng folder mula sa provider na ito para mag-loop mula sa menu ng Announcements.* Kapag napili na ang folder, ang row ay nagsasabing **Looping "folder name" — N slides downloaded**. Tingnan ang [Announcements](./announcements.md)
- **Check for Announcement Updates** -- Lumalabas kapag napili na ang announcements folder. *Nagda-download ng mga bagong slide at nag-aalis ng mga na-delete na. Tumatakbo rin tuwing nagsisimula ang app.* Habang tumatakbo, ang row ay nagsasabing **Checking…**, pagkatapos **Up to date — N slides** o **Could not update**
- **Update Provider Config** -- Para sa [custom provider](#adding-a-custom-provider) lamang. Ipinapakita ang address ng file; piliin ito para i-download ang pinakabagong bersyon ng file. Ang row ay nagsasabing **Checking for config updates…**, pagkatapos **Provider config updated** o **Could not refresh provider config. Check your connection and URL.**
- **Disconnect** -- Alisin ang koneksyon. Tingnan sa ibaba
- **Remove Custom Provider** -- Para sa custom provider lamang. Agad itong inaalis sa TV na ito at bumabalik sa screen ng **Content Providers**

Pindutin ang **Back** para bumalik sa screen na **Content Providers**.

## Pagdaragdag ng Custom Provider {#adding-a-custom-provider}

Maaaring i-publish ng isang simbahan o ministry ang sarili nitong media library bilang provider config file: isang `.json` file na naka-host sa `https://` address. Inilalarawan ng [custom provider guide](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) ang format.

1. Sa screen na **Content Providers**, piliin ang card na **Add Provider** (*From .json URL*) sa dulo ng listahan
2. Ilagay ang address ng file sa **Provider Config JSON URL** at piliin ang **Add Provider**
3. Ini-load at chine-check ng FreePlay ang file. Kung hindi ito magawa, ipinapakita nito kung bakit (halimbawa *Could not load the provider config from that URL.*) para maayos mo ang address at makasubok muli
4. Ang provider na hindi nangangailangan ng sign-in ay agad kumokonekta at binubuksan ang content nito. Kung hindi, dadalhin ka ng FreePlay sa sign-in screen ng provider, katulad ng sa built-in na provider

Sine-save ng FreePlay ang file sa TV, kaya gumagana pa rin ang provider offline. Ang mga custom provider ay may tag na **Custom** sa kanilang card. Nakalista rin sila sa ilalim ng **Added Custom Providers** sa screen ng **Add Provider**, na may button na **Remove** para sa bawat isa; humihingi ito ng kumpirmasyon bago alisin ang provider sa TV na ito.

:::tip
Ang mga custom provider na idinagdag sa FreePlay ay para lamang sa TV na iyon. Para maging available ito sa mga service plan ng bawat ministry sa B1 Admin, idagdag ang parehong file sa settings ng B1 Admin. Tingnan ang [Pagdaragdag ng Custom Provider](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Pag-disconnect sa Provider

Para mag-disconnect sa provider na nakakonekta mo na:

1. Pumunta sa screen na **Content Providers** (**Settings** > **Providers**)
2. Piliin ang provider card na may badge na **Connected**
3. Sa screen ng **Provider Settings**, piliin ang **Disconnect**

Agad na dinidiskonekta ng FreePlay, nang walang hakbang ng kumpirmasyon, at bumabalik sa screen na **Content Providers**. Nawawala ang provider sa listahan ng **Browse** sa sidebar. Kung ginagamit mo ang isa sa mga folder nito para sa announcements, aalisin din ang mga slide na iyon, at kung B1.Church ang pinagmumulan ng **Today's Plan**, titigil din iyon.

:::warning
Inaalis ng pag-disconnect ang naka-save na sign-in sa iyong device. Kakailanganin mong mag-sign in muli kung gusto mong kumonekta ulit sa hinaharap. Nananatili sa **Settings > Downloads** ang content na na-download mo mula sa provider hanggang burahin mo ito.
:::

:::info
Ang mga provider na ikinokonekta mo sa TV ay para lamang sa TV na iyon. Kung sumusunod ang iyong mga screen sa kalendaryo, sa halip ay ikonekta ang mga provider nang isang beses sa FreePlay Admin para makapag-play ang bawat screen mula sa mga ito. Tingnan ang [Connecting Providers and Building Playlists](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Mga Kaugnay na Artikulo

- **[Browsing and Downloading Content](./browsing-content.md)** - Mag-navigate sa mga folder at magpatugtog ng content pagkatapos kumonekta
- **[Announcements](./announcements.md)** - Mag-loop ng folder ng mga slide mula sa nakakonektang provider
- **[Content Providers Overview](./index.md)** - Tingnan ang lahat ng available na provider
