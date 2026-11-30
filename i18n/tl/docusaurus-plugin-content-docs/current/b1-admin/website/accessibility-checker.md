---
title: "Accessibility Checker"
description: "Patakbuhin ang accessibility check ng page editor ng B1 Admin para mahanap ang nawawalang alt text, mababang contrast ng kulay, problema sa pagkakasunod ng heading, at walang lamang link bago ka mag-publish."
---

# Accessibility Checker

<div class="article-intro">

May built-in na accessibility check ang page editor na sumusuri sa iyong pahina para sa mga pinakakaraniwang problemang pumipigil sa mga bisitang gumagamit ng screen reader o may mahinang paningin na magamit ito. Tumatakbo ito sa content sa editor, itinuturo ang seksyong nangangailangan ng pansin, at sinasabi kung ano ang babaguhin.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Magbukas ng pahina o block sa [page editor](./page-editor.md)
- Kailangan mo ng permiso na **Edit Content** (content.edit)

</div>

## Pagpapatakbo ng Check {#running-the-check}

1. Sa toolbar ng editor, i-click ang icon na **Check accessibility** (ang figure na nakabukas ang mga braso, sa kanan ng **Add Content**). Kapag may problema ang pahina, may kulay-kahel na badge ang icon na may bilang, at ang tooltip nito ay nagsasabing *N accessibility issues to review*.
2. Bubukas sa kanan ang panel na **Accessibility** na may subtitle na **Fix these before publishing your page**. Ipinapakita ng top bar ang kabuuan bilang *N errors* at *N warnings*.
3. Nakapangkat ang mga problema sa ilalim ng **Whole page** (mga problemang kabilang sa buong pahina, gaya ng nawawalang H1) at pagkatapos ay **Section 1**, **Section 2**, at iba pa ayon sa pagkakasunod sa pahina. Ipinapakita ng bawat problema ang rule chip -- **Missing Alt Text**, **Low Contrast**, **Heading Order**, o **Empty Link Text** -- at isang pangungusap na nagpapaliwanag kung ano ang eksaktong aayusin.
4. I-click ang icon na **Show in page** (crosshair) sa tabi ng heading ng seksyon para i-scroll ang editor sa seksyong iyon at i-highlight ito.
5. Ayusin ang problema sa mga setting ng seksyon o elemento at i-click ang **Save**. Muling sinusuri ng panel ang pahina habang nagtatrabaho ka; kapag wala nang natitira, ipinapakita nito ang **No accessibility issues found** na may note na *Images have alt text, colors meet contrast minimums, and headings are in order.*

I-click ang **X** sa header ng panel para isara ito. Patuloy na ipinapakita ng badge sa icon ng toolbar ang kasalukuyang bilang habang nag-e-edit ka.

## Ano ang Sinusuri {#what-is-checked}

### Missing Alt Text (error) {#missing-alt-text-error}

Ang alternative text ang sinasabi ng screen reader kapalit ng larawan. Minamarkahan ng checker ang:

- Isang elementong **Image**, **Text with Photo**, o **Card** na may larawan pero walang laman na **Photo Label**. Mensahe: *Image is missing alt text. Add a description so screen readers can convey it.*
- Isang larawan sa **Gallery** na walang **Alt Text**. Mensahe: *Gallery image 2 is missing alt text.* (kasama ang posisyon ng larawan sa gallery)

Para ayusin ito, buksan ang elemento at ilarawan ang larawan sa maikling parirala -- ano ang ipinapakita nito at bakit ito naroroon. Itinuturing na dekorasyon ang mga larawan ng testimonial at hindi sinusuri.

### Low Contrast (warning) {#low-contrast-warning}

Kailangan ng teksto ng sapat na contrast laban sa background nito para mabasa. Para sa bawat seksyong may tiyak na kulay ang **Background** (isang hex value gaya ng `#336699`, hindi palette swatch), inihahambing ng checker ang **Text Color** at **Heading Color** ng seksyon dito. Anumang mas mababa sa 4.5:1 na ratio ay minamarkahan, halimbawa *Text #EEEEEE on background #FFFFFF has a 1.17:1 contrast ratio, below the 4.5:1 minimum.*

Para ayusin ito, buksan ang **Colors** ng seksyon, pumili ng kombinasyon mula sa tab na **Suggested** (pinili ang mga pares na iyon para sa contrast), o pumili ng mas madilim o mas magaan na custom na kulay. Hindi sinusuri ang mga seksyong gumagamit ng palette swatch o larawan bilang background, kaya siguraduhin mong mababasa pa rin ang mga ito -- nakakatulong ang madilim na **Overlay Color** na may mas mataas na **Background Opacity** para mapatong ang teksto sa mga larawan.

### Heading Order (warning) {#heading-order-warning}

Nagbibigay ang mga heading sa mga user ng screen reader ng balangkas ng pahina. Binabasa ng checker ang mga heading sa loob ng **Text**, **Text with Photo**, at teksto ng **Card**, at mga paglalarawan ng **Expandable**, ayon sa pagkakasunod sa pahina, at nag-uulat ng:

- *This page has no H1 heading. Add one top-level heading as the page title.* (nakalista sa ilalim ng **Whole page**)
- *This page has more than one H1 heading. Use a single H1 as the page title.*
- *Heading level jumps from H2 to H4. Increase heading levels one at a time.*

Para ayusin ito, buksan ang text element at baguhin ang istilo ng heading sa rich text toolbar: isang **Heading 1** para sa pamagat ng pahina, **Heading 2** para sa bawat pangunahing bahagi, **Heading 3** sa ilalim ng mga iyon, at iba pa. Hindi minamarkahan ang mga pahinang walang kahit anong heading.

### Empty Link Text (warning) {#empty-link-text-warning}

Ang link na walang mababasa ay ina-anunsyo lamang bilang "link". Minamarkahan ng checker ang:

- Isang link sa rich text na walang teksto, title, o alt text ng larawan sa loob nito. Mensahe: *A link has no readable text. Add text so its purpose is clear.*
- Isang **Button Link** na may **URL** pero walang **Text**. Mensahe: *This button links to /visit but has no text label.* (kasama ang URL ng button)
- Isang **Card** na may **Link URL** pero walang **Title** at walang teksto. Mensahe: *This card links to /groups but has no title or text.* (kasama ang URL ng card)

Para ayusin ito, bigyan ang button o card ng label na nagsasabi kung saan ito patungo ("Plan your visit" sa halip na "Click here"), o alisin ang ligaw na link sa teksto.

:::info
Sakop ng check ang content ng iyong pahina lamang. Ang navigation bar, footer, at mga elementong humihila ng datos ng simbahan (mga sermon, grupo, kalendaryo) ay dinisenyo na upang maging accessible. Para sa mga block, buksan ang block sa editor at patakbuhin doon ang check.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Paggamit ng Page Editor](./page-editor.md) -- Kung nasaan ang check at kung paano mag-edit ng mga seksyon at elemento
- [Element Reference](./element-reference.md) -- Kung nasaan ang alt text, title, at link field ng bawat elemento
- [Appearance](./appearance.md) -- Pumili ng palette ng buong site na may mababasang kombinasyon
