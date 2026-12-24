---
title: "Pamamahala ng mga Programa"
description: "Gumawa at mag-edit ng curriculum programs sa Lessons.church admin: larawan, live status, slug, mga paglalarawan, seksyong about, trailer, kategorya, file, stats, at cache."
---

# Pamamahala ng mga Programa

<div class="article-intro">

Ang mga programa ay ang top-level na mga lalagyan para sa kurikulum sa Lessons.church. Ang isang programa ay kumakatawan sa isang buong serye ng kurikulum -- halimbawa, "Ark Kids" o "Youth Foundations." Sinasaklaw ng gabay na ito ang paglikha, pag-edit, at pag-aayos ng mga programa sa admin area.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Magkaroon ng mga pahintulot ng admin para sa Lessons.church (tingnan ang [Pangkalahatang-tanaw ng Administrasyon](./index.md))
- Maghanda ng pangalan ng programa, mga paglalarawan, at thumbnail image na 16:9

</div>

## Paglikha ng Programa

1. Buksan ang **Admin**. Bubukas ang pahinang **Program Management** sa **Programs**.
2. I-click ang **Add Program** sa header ng pahina (o ang **+** na icon sa itaas ng column na **Programs**).
3. Punan ang form na **Add Program** sa kanang panel:
   - **Program Image** -- I-click ang image box, i-click ang **Upload**, pumili ng larawan, ayusin ang 16:9 crop, at i-click ang **Update**. Ise-save ang na-crop na larawan sa 1280x720 kapag na-save mo ang programa.
   - **Live** -- Pinananatiling nakatago ng **No** ang programa sa public site habang ginagawa mo ito; lumipat sa **Yes** para i-publish.
   - **Program Name** -- Kinakailangan. Ang display name (hal., "Ark Kids").
   - **URL Slug** -- Isang URL-friendly na identifier (hal., "ark-kids"). Ipinapakita ng preview na **Program URL** sa ibaba kung anong address ang kalalabasan nito. Kapag may ibang programa na gumagamit na ng slug, may babala na nagbabanggit nito; baguhin ang slug, o pindutin muli ang **Save** para panatilihin ito.
   - **One-Line Description** -- Ang maikling buod na ipinapakita sa mga listahan at sa home page band.
   - **Description** -- Ang buong paglalarawan na ipinapakita sa itaas ng mga pag-aaral sa page ng programa. Sinusuportahan ang Markdown.
   - **About Section** -- Impormasyon tungkol sa provider. Lumilitaw ito sa ilalim ng **About** sa sidebar ng bawat aralin sa programa.
   - **Video Embed URL** -- Isang embed address gaya ng `https://www.youtube.com/embed/...` o `https://player.vimeo.com/video/...`. Kapag nakatakda, nagpapakita ang page ng programa ng button na **Watch Trailer**.
4. I-click ang **Save**.

Lumalabas ang iyong bagong programa sa column na **Programs** at, kapag live na ito at may mga live na pag-aaral at aralin, sa public site.

## Pag-edit ng Programa

1. I-click ang programa sa column na **Programs**. Bubukas sa panel ang form nitong **Edit Program**.
2. I-update ang alinman sa mga field at i-click ang **Save**, o **Cancel** para itapon ang mga pagbabago.
3. Para alisin ang programa, i-click ang button na **Delete program** (basurahan) at kumpirmahin. Hindi maaaring alisin ang programang may pag-aaral o file pa; burahin muna ang mga iyon.

## Pag-aayos ng mga Pag-aaral sa Loob ng Programa

Kapag napili na ang isang programa, nakalista sa gitnang column ang mga pag-aaral nito bilang mga card na may bilang ng aralin. I-click ang **Add Study** para gumawa ng isa, o i-click ang card para palawakin ang mga aralin nito at i-edit ito. Tingnan ang [Pamamahala ng mga Pag-aaral](./managing-studies.md) para sa mga detalye.

## Mga Kategorya ng Pag-aaral

Kung ang iyong programa ay may maraming pag-aaral, i-grupo ang mga ito sa mga **kategorya** na lumilitaw bilang mga tab sa public page ng programa. I-click ang **Edit Categories** sa header ng **Edit Program** para buksan ang pahina ng mga kategorya. Tingnan ang [Mga Kategorya ng Pag-aaral](./study-categories.md).

## Mga File sa Antas ng Programa

I-click ang tab na **Files** sa panel ng programa para mag-attach ng mga bundle, resource, at panlabas na video na nalalapat sa buong programa -- isang scope-and-sequence na dokumento, handbook ng boluntaryo, o countdown video na pinapatugtog ng bawat aralin. Magagamit ito ng alinmang venue sa programa. Tingnan ang [Pamamahala ng mga File at Media](./managing-files.md).

## Mga Estadistika

I-click ang icon na **View Stats** sa tabi ng **Add Study** para buksan ang mga download statistics ng programa. Tingnan ang [Mga Estadistika](./statistics.md).

## Pag-clear ng Cache

Ang mga public page ay nakacache nang hanggang isang oras. Awtomatikong nili-clear ng pag-save ng programa ang cache; kung hindi pa rin lumalabas ang pagbabago, i-click ang **Clear Cache** sa header ng pahina. Kinukumpirma ng mensaheng **Cache cleared** ang pagkaka-clear.

:::tip
Pumili ng isang deskriptibong pangalan ng programa at sumulat ng malinaw na one-line na paglalarawan. Ito ang unang nakikita ng mga simbahan kapag nagba-browse sa library ng kurikulum, kaya ang isang magandang buod ay nakakatulong sa kanila na magpasya kung angkop ang programa para sa kanilang mga pangangailangan.
:::

## Mga Kaugnay na Artikulo

- [Mga Kategorya ng Pag-aaral](./study-categories.md) -- I-group ang mga pag-aaral sa mga tab
- [Pamamahala ng mga Pag-aaral](./managing-studies.md) -- Magdagdag ng mga pag-aaral sa programa
- [Pamamahala ng mga File at Media](./managing-files.md) -- Mga file sa antas ng programa
