---
title: "Pagkonekta sa mga Provider"
description: "Ikonekta ang FreePlay sa isang content provider sa TV gamit ang QR code, isang beses na code, o walang sign-in, saka isaayos ang kanilang Provider Settings o idiskonekta ang mga ito."
---

# Pagkonekta sa mga Provider

<div class="article-intro">

Bago ka makapag-browse ng content mula sa isang provider, kailangan mo munang ikonekta ito sa TV. Kumokonekta ang mga pampublikong provider sa isang pindot lang. Ang mga provider na may hawak ng sarili mong file o bayad na curriculum ay humihiling na mag-sign in ka mula sa iyong telepono o computer, kaya hindi mo na kailangang mag-type ng password gamit ang remote.

</div>

## Training Video

<YouTube id="tvGF47kPBks" title="Connecting Content Providers on the TV" next="Browsing, Downloading, and Playing Content" nextUrl="/docs/freeplay/content-providers/browsing-content" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-install at buksan ang FreePlay -- tingnan ang [Getting Started](../getting-started/index.md)
- Ihanda ang remote ng TV mo para sa pag-navigate
- Para sa mga provider na humihiling ng sign-in, ihanda ang telepono mo at alamin ang login ng account

</div>

:::tip Setting up B1 Admin + FreePlay together?
Ang **<a href="/guides/freeplay-b1admin" target="_blank">step-by-step guide</a>** namin ay gagabay sa pag-uugnay ng B1 Admin, pag-iskedyul ng aralin, at pagkonekta ng FreePlay -- lahat sa iisang lugar. Buksan ito sa bagong tab para masundan mo.
:::

## Pag-browse ng mga Available na Provider

1. Buksan ang **Settings** sa ibaba ng sidebar, saka piliin ang **Providers** para buksan ang screen na **Providers**
2. Makikita mo ang isang grid ng mga card ng provider, bawat isa ay nagpapakita ng logo at pangalan ng provider
3. Ang mga nakakonektang provider ay nagpapakita ng berdeng badge na **Connected** sa ilalim ng kanilang pangalan
4. Ang mga provider na hindi pa available ay nagpapakita ng label na **Coming Soon**

Nakadepende sa provider kung paano ka kumokonekta:

| Provider | Paano kumokonekta |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Walang sign-in. Kumokonekta agad pagkapili ng card |
| **SignPresenter**, **B1.Church** | I-scan ang QR code o bisitahin ang web address, saka ilagay ang maikling code na ipinapakita sa TV |
| **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum** | I-scan ang QR code at mag-sign in sa account mo sa telepono. Walang code na ita-type |

## Pagkonekta nang Walang Authentication

Hindi nangangailangan ng login ang Lessons.church, Bible Project, at Jesus Film Project. Piliin ang card at agad na kukonekta ang FreePlay, idadagdag ang provider sa listahang **Browse** sa sidebar, at bubuksan ang content browser nito.

## Device Flow Authentication (QR Code) {#device-flow-authentication-qr-code}

Gumagamit ng device flow ang SignPresenter at B1.Church, katulad ng paraan ng pag-sign in sa mga streaming app sa TV:

1. Piliin ang card ng provider sa screen na **Providers**
2. Magpapakita ang FreePlay ng screen na **Connect to** na may pangalan ng provider, QR code, at web address, kasama ang tagubiling **Scan the QR code with your phone, or visit** ang address **and enter the code below**
3. I-scan ang QR code gamit ang telepono mo, o bisitahin ang address sa anumang device
4. Ilagay ang code na nasa ilalim ng **Enter this code:** sa TV
5. Kumpletuhin ang sign-in sa telepono o computer mo
6. Matutukoy ng FreePlay ang pag-apruba at ipapakita ang **Connected!**, saka **Loading your content...**
7. Awtomatikong bubukas ang content browser

:::info
Ipinapakita ng kumikislap na indicator na **Waiting for confirmation** at ng linyang **Check your phone to confirm** na tinitingnan ng FreePlay ang pag-apruba mo. Binibilang pabalik ng **Code expires in N minutes** kung gaano ka pa katagal. Kapag naubos ito, makikita mo ang **Authentication code expired. Please try again.** Piliin ang **Generate New Code** para sa bagong code, o **Cancel** para bumalik.
:::

Kapag kumonekta ka sa **B1.Church**, maaaring magtalaga rin ang pag-apruba sa B1 Admin ng uri ng plan sa TV na ito. Sa kasong iyon, bubuksan ng FreePlay ang screen ng pag-download ng plan sa halip na browser, at lalabas ang **Today's Plan** sa sidebar. Tingnan ang [Playing Today's Plan](../plan-mode/playing-todays-plan.md).

## Pag-sign In gamit ang Telepono (QR Code Lamang) {#phone-sign-in-qr-code-only}

Gumagamit ng QR-code sign-in na walang kailangang i-type na code ang **Dropbox**, **Google Drive**, **OneDrive**, at **GO! Curriculum**:

1. Piliin ang card ng provider sa screen na **Providers**
2. Magpapakita ang FreePlay ng screen na **Connect to** na may pangalan ng provider at QR code: **Scan the QR code with your phone to authorize access. Your TV will connect automatically once you approve.**
3. I-scan ang QR code gamit ang telepono at mag-sign in sa account mo sa provider na iyon (ang Dropbox account mo, ang Google account mo para sa Google Drive, ang Microsoft account mo para sa OneDrive, o ang gocurriculum.com account mo para sa GO! Curriculum)
4. Aprubahan ang access. Ipapakita ng TV ang **Connecting...**, saka ang **Connected!**, at bubuksan ang content browser

Ipinapakita ng **Code expires in N minutes** kung gaano ka pa katagal para tapusin ang pag-sign in. Kung tinanggihan o naubos ang sign-in, ipapaliwanag ng screen kung ano ang nangyari (halimbawa **Authorization session expired. Please try again.**) at mag-aalok ng **Try Again**. Piliin ang **Cancel** para bumalik sa screen na **Providers**.

:::tip
Ipinapakita lamang ng GO! Curriculum ang mga age group at video na kasama sa membership mo sa Go. Mag-sign in gamit ang account na may hawak ng membership ng simbahan mo.
:::

## Provider Settings {#provider-settings}

Ang pagpili ng card ng provider na may badge na **Connected** ay magbubukas ng screen nitong **Provider Settings**, na may logo at pangalan ng provider sa itaas. Bawat hilera ay isang switch na ina-toggle mo gamit ang **Select**:

- **Browse Library** -- *Ipakita ang content library ng provider na ito sa menu.* I-off ito para itago ang provider sa listahang **Browse** sa sidebar nang hindi ito dinidiskonekta. Kapaki-pakinabang ito para sa provider na ginagamit mo lang sa mga anunsyo. I-on ulit para makapag-browse muli
- **Auto-Download Today's Lesson** -- *Gamitin ang provider na ito bilang pinagmulan ng aralin ngayon at i-pre-download ang mga file.* Lumalabas lamang para sa **B1.Church**. Tingnan ang [Playing Today's Plan](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Use for Announcements** -- *Pumili ng folder mula sa provider na ito para i-loop mula sa menu ng Announcements.* Kapag napili na ang folder, ang hilera ay nagbabasang **Looping "folder name" — N slides downloaded**. Tingnan ang [Announcements](./announcements.md)
- **Check for Announcement Updates** -- Lumalabas kapag napili na ang folder ng anunsyo. *I-download ang mga bagong slide at alisin ang mga nabura. Tumatakbo rin ito tuwing magsisimula ang app.* Habang tumatakbo ito, ang hilera ay nagbabasang **Checking…**, saka **Up to date — N slides** o **Could not update**
- **Update Provider Config** -- Para lamang sa [custom provider](#adding-a-custom-provider). Ipinapakita ang address ng file; piliin ito para i-download ang pinakabagong bersyon ng file. Ang hilera ay nagbabasang **Checking for config updates…**, saka **Provider config updated** o **Could not refresh provider config. Check your connection and URL.**
- **Disconnect** -- Alisin ang koneksyon. Tingnan sa ibaba
- **Remove Custom Provider** -- Para lamang sa custom provider. Inaalis ito agad sa TV na ito at bumabalik sa screen na **Providers**

Pindutin ang **Back** para bumalik sa screen na **Providers**.

## Pagdaragdag ng Custom Provider {#adding-a-custom-provider}

Maaaring maglathala ang isang simbahan o ministry ng sarili nitong media library bilang file ng config ng provider: isang `.json` file na naka-host sa `https://` address. Inilalarawan ng [custom provider guide](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) ang format.

1. Sa screen na **Providers**, piliin ang card na **Add Provider** (*From .json URL*) sa dulo ng listahan
2. Ilagay ang address ng file sa **Provider Config JSON URL** at piliin ang **Add Provider**
3. Ilo-load at susuriin ng FreePlay ang file. Kung hindi nito magawa, ipapakita nito ang dahilan (halimbawa *Could not load the provider config from that URL.*) para maayos mo ang address at makapagsubok muli
4. Ang provider na hindi nangangailangan ng sign-in ay kumokonekta agad at binubuksan ang content nito. Kung hindi, pupunta ang FreePlay sa sign-in screen ng provider, katulad ng sa built-in na provider

Sine-save ng FreePlay ang file sa TV, kaya patuloy na gumagana ang provider kahit offline. Nagpapakita ng tag na **Custom** ang mga custom provider sa card nila. Inililista rin ng screen na **Add Provider** ang mga ito sa ilalim ng **Added Custom Providers**, bawat isa ay may button na **Remove** na humihiling ng kumpirmasyon bago alisin ang provider sa TV na ito.

:::tip
Ang mga custom provider na idinagdag sa FreePlay ay para lamang sa TV na iyon. Para maging available ito sa lahat ng service plan ng ministry sa B1 Admin, idagdag ang parehong file sa settings ng B1 Admin. Tingnan ang [Adding a Custom Provider](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Pagdidiskonekta ng Provider

Para idiskonekta ang provider na nakakonekta mo na:

1. Pumunta sa screen na **Providers** (**Settings** > **Providers**)
2. Piliin ang card ng provider na nagpapakita ng badge na **Connected**
3. Sa screen na **Provider Settings**, piliin ang **Disconnect**

Itatanong ng FreePlay ang **Disconnect** kasunod ng pangalan ng provider, at ipapaliwanag na hihinto ang TV sa pagpapakita ng content nito, kasama ang mga anunsyo mula rito, hanggang sa muli kang kumonekta. Piliin ang **Disconnect** para kumpirmahin, o **Cancel** para itago ito. Bumabalik pagkatapos ang FreePlay sa screen na **Providers**. Aalis ang provider sa listahang **Browse** sa sidebar. Kung ginagamit mo ang isa sa mga folder nito para sa mga anunsyo, mawawala rin ang mga slide na iyon, at kung ang B1.Church ang pinagmulan ng **Today's Plan**, hihinto rin iyon.

:::warning
Inaalis ng pagdidiskonekta ang naka-save na sign-in sa device mo. Kailangan mong mag-sign in muli kung gusto mong kumonekta ulit sa hinaharap. Mananatili sa **Settings > Downloads** ang content na na-download mo mula sa provider hanggang burahin mo ito.
:::

:::info
Ang mga provider na ikinonekta mo sa TV ay para lamang sa TV na iyon. Kung sumusunod sa kalendaryo ang mga screen mo, ikonekta na lang ang mga provider nang minsan sa FreePlay Admin, at makakapag-play ang bawat screen mula sa mga ito. Tingnan ang [Connecting Providers and Building Playlists](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Mga Kaugnay na Artikulo

- **[Browsing and Downloading Content](./browsing-content.md)** - Mag-navigate sa mga folder at mag-play ng content pagkatapos kumonekta
- **[Announcements](./announcements.md)** - Mag-loop ng folder ng slide mula sa nakakonektang provider
- **[Content Providers Overview](./index.md)** - Tingnan ang lahat ng available na provider
