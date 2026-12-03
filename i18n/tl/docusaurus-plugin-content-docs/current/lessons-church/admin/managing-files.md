---
title: "Pamamahala ng mga File at Media"
description: "Mag-upload ng mga video, slides, at printable sa isang programa, pag-aaral, o aralin ng Lessons.church gamit ang mga bundle, resource, variant, asset, at external na Vimeo video."
---

# Pamamahala ng mga File at Media

<div class="article-intro">

Ang bawat video, slide deck, at printable na ginagamit ng aralin ay nasa tab na **Files** ng isang programa, pag-aaral, o aralin. Nakaayos ang mga file sa mga bundle (ang zip na dina-download ng simbahan), resource (isang lohikal na item gaya ng "Lesson 1 Video"), at ang mga variant at asset na naglalaman ng mga aktwal na file. Ipinapaliwanag ng gabay na ito ang istruktura at kung paano mag-upload sa bawat antas.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Magkaroon ng mga pahintulot ng admin para sa Lessons.church (tingnan ang [Pangkalahatang-ideya ng Administrasyon](./index.md))
- Ihanda ang mga file: MP4 o WebM para sa video, JPEG o PNG para sa slides, PDF para sa printables

</div>

## Pagbubukas ng Tab na Files

1. Sa **Admin**, pumili ng programa sa kaliwang column. Para magtrabaho sa antas ng pag-aaral o aralin, i-click ang study card o ang row ng aralin.
2. Sa kanang panel, i-click ang tab na **Files**. Ang heading ay ang pangalan ng item kasunod ang **Files** (halimbawa, "Lesson 1 Files").

Available sa bawat aralin sa programa ang mga file na nakalakip sa antas ng programa; sa bawat aralin sa pag-aaral ang mga file sa antas ng pag-aaral. Maglakip ng file sa pinakamababang antas na may saysay.

## Paano Nakaayos ang mga File

- **Bundle** -- Isang pinangalanang grupo ng mga resource, halimbawa "Lesson 1 Media" o "Printables". Gumagawa ang Lessons.church ng isang zip file bawat bundle, at ang zip na iyon ang lumalabas sa listahang **Downloads** ng venue sa pahina ng aralin.
- **Resource** -- Isang item sa loob ng bundle, gaya ng "Countdown Video" o "Memory Verse Slides". Tumuturo ang mga aksyong Play at Download sa mga resource.
- **Variant** -- Isang bersyong maaaring i-download ng resource, gaya ng buong-resolution na MP4 o ang PDF. Ino-offer ang mga variant para sa download at ginagamit ng player kapag walang asset.
- **Asset** -- Isang solong slide o clip na ginagamit lamang ng player. Ang resource na may ilang image asset ay nagpe-play bilang slideshow sa [Presenter Mode](../presenting/presenter-mode.md); ang isang aksyong Play ay maaaring tumutok sa isang asset o sa **All** ng mga ito.
- **External Video** -- Isang Vimeo video na tinutukoy sa pamamagitan ng ID sa halip na i-upload. Ini-stream ito ng Lessons.church at pinananatiling bago ang mga download link.

## Pagdaragdag ng Bundle

1. I-click ang icon na **+** sa header ng Files (**Add Bundle or External Video**) at piliin ang **Add Bundle**.
2. Ilagay ang **Bundle Name** at i-click ang **Save**.

Lalabas ang bundle sa ilalim ng **Bundles** na may linya ng status: **No zip yet** hanggang magkaroon ito ng mga file, **Rebuild queued** habang ginagawa ang zip, at **Zip ready** kasama ang oras ng pagkakagawa, laki nito, at link na **Download** kapag tapos na.

## Pagdaragdag ng Resource

1. Palawakin ang isang bundle at i-click ang icon nitong **Add Resource** (+).
2. Piliin ang **Bundle** (maaari mong ilipat ang resource sa ibang bundle sa antas na ito o sa itaas), ilagay ang **Resource Name**, at itakda ang **Looping Video** sa **Yes** lamang para sa mga background loop na dapat umulit hanggang lumipat ang lider.
3. I-click ang **Save**. Lalabas ang resource sa loob ng bundle.

## Pagdaragdag ng Variant at Asset

Palawakin ang isang resource at i-click ang icon nitong **Add Variant or Asset** (+). Ang menu ay nag-aalok ng:

- **Add Variant (for download/player)** -- Binubuksan ang **Edit Variant**. Maglagay ng **Variant Name** (halimbawa, "PDF" o "1080p"), itakda ang **Hidden** sa **Yes** kung ang file ay dapat gamitin ng player pero hindi ilista para sa download, i-click ang **Choose File**, piliin ang file, at i-click ang **Save**. Tatakbo ang progress bar ng upload, pagkatapos ay mase-save ang variant.
- **Add Asset (for player only)** -- Binubuksan ang **Edit Asset**. Ilagay ang **Order** at **Asset Name**, piliin ang file, at i-save. Muling bubukas ang form para maidagdag mo ang susunod na slide; i-click ang **Cancel** kapag tapos na.
- **Bulk Add Asset** -- Binubuksan ang **Bulk Add Assets**. I-click ang **Choose Files**, pumili ng maraming larawan nang sabay-sabay, at i-click ang **Save**. Ang bawat file ay nagiging asset na ipinangalan sa filename nito, nakanumero pagkatapos ng anumang umiiral na asset.

I-click ang pangalan ng variant o asset para palitan ang pangalan nito, palitan ang file nito, o burahin ito.

:::tip
Para sa slide deck, i-export ang mga slide bilang nakanumerong JPEG at gamitin ang **Bulk Add Asset**. Inaayos sila ng Lessons.church ayon sa pagkakasunod na pinili mo, kaya pangalanan sila ng 01, 02, 03 bago mag-upload.
:::

## Pagdaragdag ng External Video

1. I-click ang icon na **+** sa header ng Files at piliin ang **Add External Video (Beta)**.
2. Ilagay ang **Video Name**, iwanan ang **Provider** sa **Vimeo**, i-paste ang Vimeo **Video Id** (ang numero sa URL ng video), at itakda ang **Looping Video** kung dapat itong umulit.
3. I-click ang **Save**. Lalabas ang video sa ilalim ng **External Videos** at maaaring piliin bilang **Resource** para sa mga aksyong Play, kung saan ito ini-stream mula sa Vimeo.

## Pag-rebuild ng Zip

Ang zip ng isang bundle ay nire-rebuild sa background kapag nagbago ang mga file nito. Kung may iulat na lumang download ang simbahan, i-click ang icon na **Rebuild Zip** (refresh) ng bundle. Kukumpirmahin ng mensahe na naka-queue ang rebuild; karaniwang natatapos ito sa loob ng ilang minuto.

## Pagbura

Buksan ang bundle, resource, variant, o asset at gamitin ang delete button nito. Ang pagbura ng bundle o resource ay nag-aalis ng lahat ng nasa loob nito, kaya binabalaan ka ng kumpirmasyon bago magpatuloy.

## Mga Kaugnay na Artikulo

- [Pagbuo ng Nilalaman ng Venue](./sections-roles-actions.md) -- Ituro ang mga aksyong Play at Download sa mga resource na ito
- [Mga Downloads at Materyales](../presenting/downloads.md) -- Paano nakikita ng mga simbahan ang mga bundle na iyong ini-publish
- [Pamamahala ng mga Add-on](./managing-add-ons.md) -- Media na ibinabahagi sa bawat programa
