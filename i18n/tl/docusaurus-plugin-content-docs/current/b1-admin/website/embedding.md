---
title: "Pag-embed ng B1 sa Sarili Mong Website"
description: "Ipakita ang iyong giving form sa B1, isang Stand Alone form, o calendar sa loob ng website na ikaw mismo ang nagho-host sa ibang lugar, sa pamamagitan ng pagli-list ng website na iyon at pag-paste ng embed code."
---

# Pag-embed ng B1 sa Sarili Mong Website

<div class="article-intro">

Kung ang pangunahing website ng simbahan mo ay nasa ibang lugar at hindi sa B1, maaari mo pa ring ilagay sa loob nito ang tatlong pahina ng B1: ang giving form mo, anumang Stand Alone form, at anumang calendar. Nagbibigay, nagpupuno ng form, o nagba-browse ng mga event ang mga bisita nang hindi umaalis sa website mo. Sasabihin mo sa B1 kung aling website ang sa iyo, kokopya ka ng maikling code, at ipe-paste ito sa isang pahina.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Dapat mag-load sa `https` ang website mo, at kailangan mo ng paraan para mag-paste ng HTML dito. Karamihan sa mga website builder ay may HTML, code, o embed block para dito.
- Kailangan mo ng permiso na **Edit Content** para mabuksan ang screen ng Website Pages at ang mga pahina ng calendar, at ng permiso na **Edit Church Settings** para mai-save ang listahan ng mga website. Tingnan ang [Roles & Permissions](../settings/roles-permissions.md).
- I-set up ang [online giving](../donations/online-giving-setup.md) bago mo i-embed ang giving form.

</div>

## Kailan Ito Gagamitin {#when-to-use-it}

Gumamit ng embed kapag ginawa ang website ng simbahan mo gamit ang ibang tool at gusto mong lumitaw doon ang giving, sign-up form, o calendar ng mga event bilang bahagi ng pahina.

- Kung B1 website ang sa iyo, hindi mo kailangan ang pahinang ito. Idagdag na lang ang elementong **Donation**, **Form**, o **Calendar** sa [page editor](./page-editor.md).
- Gumagana pa rin ang simpleng link o QR code sa anumang website. Tingnan ang [Sharing Your Giving Link](../donations/online-giving-setup.md#sharing-your-giving-link) at [Sharing a Form with a QR Code](../forms/creating-forms.md#sharing-a-form-with-a-qr-code).

## Hakbang 1: I-list ang Iyong Website {#step-1-list-your-website}

Tanging ang mga website na nasa listahan mo ang pinapayagan ng B1 na magpakita ng mga pahina mo sa frame. Hangga't wala sa listahan ang website mo, mananatiling blangko doon ang embed. Pinipigilan nito ang ibang website na ilagay ang giving form mo sa sarili nilang mga pahina.

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), palawakin ang **Website**, at i-click ang **Pages**.
2. Sa panel sa kanan, sa ilalim ng mga switch na **Show Login** at **Disable Public Website**, hanapin ang **Embed on your website**.
3. Sa **Websites allowed to embed your pages**, i-type ang address ng website mo, halimbawa `yourchurch.org`. Ilagay ang bawat website sa sarili nitong linya.
4. I-click ang **Save**. Kinukumpirma ito ng tala na *Saved. Embeds can take a minute to pick up the change.*

Ano ang maaari mong ilagay:

- **Domain lamang.** Kung mag-paste ka ng buong address gaya ng `https://www.yourchurch.org/give`, itinatago lamang ng B1 ang `yourchurch.org`.
- **Kasama ang mga subdomain.** Ang paglista ng `yourchurch.org` ay sumasakop rin sa `www.yourchurch.org` at sa alinmang address na nagtatapos sa `.yourchurch.org`.
- **Hanggang 10 website.** Ang mga sobrang entry ay nakalista sa ilalim ng *Only 10 websites can be listed. Not saved:*.
- **Mga address ng website lamang.** Ang anumang iba pa, gaya ng IP address o pangalang walang tuldok, ay nakalista sa ilalim ng *Not a website address, so not saved:*.

Para i-off ang embedding, walang laman na ang kahon at i-click ang **Save**.

:::info
Para sa buong simbahan ang listahan, hindi para sa isang site lamang. Kung may [higit sa isang B1 website](./managing-pages.md#multiple-websites) ka, iisang listahan pa rin ang iyong gagamitin, at laging tumuturo ang embed code sa pangunahing B1 address ng simbahan mo.
:::

## Hakbang 2: Kopyahin ang Embed Code {#step-2-copy-the-embed-code}

May sariling code ang bawat embed. Buksan ito mula sa lugar na tumutugma sa gusto mong ipakita:

| Para i-embed ang | Saan makikita ang code |
|---|---|
| Ang giving form mo | Sa screen na **Website > Pages**, i-click ang **Giving form embed code** sa tabi ng heading na **Embed on your website** |
| Isang form | Buksan ang form mula sa **Forms** at i-click ang **Embed code** sa kaliwang bahagi ng pahina nito. Tanging ang Stand Alone forms na hindi naka-archive ang may ganito |
| Isang calendar | Buksan ang calendar mula sa **Calendars** at i-click ang **Embed code**, katabi ng **Import .ics** at **Print** |

Ipinapakita ng dialog na **Embed code** ang code para sa iisang item na iyon. I-click ang **Copy** (nagiging **Copied** ang button), pagkatapos **Close**.

Kung hindi mo pa nalilista ang website, nagbababala ang dialog: *Your website is not on the allowed list yet, so this embed will stay blank there.* I-click ang **Add your website** para dalhin ka sa kahon mula sa Hakbang 1.

## Hakbang 3: I-paste sa Iyong Website {#step-3-paste-it-into-your-website}

Sa editor ng website mo, magdagdag ng HTML o embed block kung saan dapat lumitaw ang giving form, form, o calendar, i-paste ang code, at i-publish ang pahina.

May dalawang bahagi ang code: isang `<iframe>` na nagpapakita ng pahina ng B1, at isang maikling `<script>` na nagpapalaki o nagpapaliit ng frame para tumugma sa laman nito. I-paste ang dalawa nang hindi binabago.

- Kung inaalis ng website builder mo ang mga script, gumagana pa rin ang embed. Pinapanatili ng frame ang paunang taas nito (900 pixel para sa giving, 800 para sa form, 720 para sa calendar) at nag-i-scroll kapag mas mataas ang laman.
- Maaari kang maglagay ng higit sa isang embed sa parehong pahina.

### Pagtatakda ng Preset para sa Giving Form {#presetting-the-giving-form}

Tinatanggap ng giving form ang parehong opsyon gaya ng [giving link](../donations/online-giving-setup.md#links-with-a-preset-fund-and-amount). Idagdag ang mga ito sa dulo ng address sa `src` ng code:

`https://yoursubdomain.b1.church/embed/donate?fundId=FUND_ID&amount=25&recurring=1`

Pinipili ng `fundId` ang fund, pinupunan ng `amount` ang halaga, at binubuksan ng `recurring=1` ang form sa paulit-ulit na handog. Gamitin ang alinman sa isa o lahat ng tatlo.

## Ano ang Ipinapakita ng Bawat Embed {#what-each-embed-shows}

Gumagamit ang bawat embed ng mga kulay at font ng simbahan mo sa puting background, nang walang iba pang bahagi ng B1 site mo sa paligid: walang header, footer, banner, o analytics. Hindi ina-index ng mga search engine ang mga naka-embed na pahina.

Laging itinuturing na bisita ang mga bumibisita. Hindi kailanman nagsa-sign in ang isang embed sa sinuman at hindi kailanman nagpapakita ng sariling impormasyon ng miyembro, kahit para sa taong naka-sign in sa B1 site mo sa parehong browser. Ang link na patungo sa labas ng embed ay nagbubukas sa bagong tab, kaya nananatili sa screen ang website mo.

- **Giving form** -- Ang guest giving form, ang parehong makikita ng bisitang hindi naka-sign in sa `/donate`. Nananatili sa B1 site mo ang mga naka-save na payment method at kasaysayan ng pagbibigay.
- **Form** -- Ang pangalan ng form, header photo, paglalarawan, at mga tanong nito, kasunod ang mensahe ng pasasalamat nito kapag naisumite na. Nalalapat pa rin ang [mga petsa ng availability](../forms/form-access.md). I-embed ang mga **Public** na form: ang **Restricted** na form ay nagpapakita ng link sa login sa halip na mga tanong nito, at bumubukas ang link na iyon sa B1 site mo sa bagong tab.
- **Calendar** -- Ang calendar at mga event nito. Ang pag-click sa event ay nagbubukas ng mga detalye nito sa dialog sa loob ng frame.

## Kung Naka-disable ang Public Website Mo {#if-your-public-website-is-disabled}

Maaaring mag-embed pa rin ang mga simbahang naka-on ang [Disable Public Website](./managing-pages.md#what-disabling-the-public-website-does). Kapag kahit isang website na ang nasa listahan mo, ang mga embed ng giving form, form, at calendar ay ibinibigay sa mga bisitang hindi naka-sign in. Hangga't wala, ipinapadala sila sa login screen gaya ng alinmang nakatagong pahina, at nananatiling blangko ang embed.

## Pag-troubleshoot {#troubleshooting}

- **Blangko ang frame.** Wala sa listahan ang website mo, o idinagdag mo ito wala pang isang minuto ang nakalipas. Itugma ang baybay sa **Websites allowed to embed your pages** sa address na nasa address bar ng browser mo, maghintay ng isang minuto, at i-reload. Tingnan din kung nag-lo-load ang pahina mo sa `https`.
- **Blangko ang frame sa website builder lamang.** Ang ilang builder ay nagpapakita ng na-paste na HTML sa sarili nilang frame, na galing sa ibang domain kaysa sa website mo. Kung gumagana ang embed sa na-publish mong pahina pero hindi sa builder, o hindi talaga gumagana, subukang idagdag din sa listahan mo ang domain na pinagmumulan ng frame na iyon ng builder.
- **Hindi nagre-resize ang frame, o may sarili itong scrollbar.** Inalis ng website builder mo ang script, kaya nananatili sa paunang taas ang frame. Gumamit ng block na pinapayagan ang mga script, o baguhin ang numero ng `height` sa code para bagay sa pahina mo.
- **Blangko ang frame at naka-disable ang public website mo.** Maglista ng kahit isang website. Tingnan ang [If Your Public Website Is Disabled](#if-your-public-website-is-disabled).
- **May login link ang isang form.** **Restricted** ang form. Palitan ang **Form Access** sa **Public** sa settings ng form para mapunan ito ng mga bisita mula sa embed.
- **Walang link na Embed code sa isang form.** Ang Stand Alone forms lamang ang may nito, at hindi ang mga naka-archive na form.

## Mga Kaugnay na Artikulo {#related-articles}

- [Managing Pages](./managing-pages.md) -- Ang screen ng Website Pages, kasama ang switch na **Disable Public Website**
- [Online Giving Setup](../donations/online-giving-setup.md) -- Mga giving link, preset na fund, at paulit-ulit na handog
- [Creating Forms](../forms/creating-forms.md) -- Paggawa ng Stand Alone forms at pagbabahagi ng mga ito
- [Curated Calendar](../calendars/curated-calendar.md) -- Iba pang paraan para magbahagi ng calendar
