---
title: "Mga Reusable Block"
description: "Gumawa ng mga reusable na block ng website sa B1 Admin, gaya ng call to action o contact strip, pagkatapos ilagay ang mga ito sa maraming pahina at i-update ang bawat kopya sa iisang edit."
---

# Mga Reusable Block

<div class="article-intro">

Ang mga block ay mga bahagi ng nilalaman ng website na ginagawa mo nang isang beses at magagamit muli sa kasing-dami ng pahinang gusto mo -- isang call-to-action banner, contact strip, o service-times panel. Kapag nag-edit ka ng block, makikita ng bawat pahinang gumagamit nito ang pagbabago.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na mag-edit ng nilalaman ng website
- Ang block editor ay kapareho ng full-screen editor na ginagamit para sa mga pahina, kaya pinakamadali ang computer o tablet, bagaman gumagana rin ito sa telepono

</div>

## Pagbubukas ng Mga Block {#opening-blocks}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa) at palawakin ang **Website**.
2. I-click ang **Blocks**. Ipinapakita ng pahinang **Reusable Blocks** ang bawat block kasama ang **Name** at **Type** nito.

Kung may higit sa isang website ang simbahan mo, gamitin ang site switcher sa itaas ng pahina para makita ang mga block ng bawat site. Isa ring block ang footer ng iyong site, pero ine-edit ito mula sa **Site Footer** sa [Appearance](./appearance.md) at hindi nakalista rito.

## Pagdaragdag ng Block {#adding-a-block}

1. I-click ang **Add Block**.
2. Maglagay ng **Name** na makikilala ng iyong team.
3. Piliin ang **Block Type**:
   - **Element(s)** -- isa o higit pang elemento (teksto, larawan, button, at iba pa) na inilalagay mo sa loob ng isang seksyon sa isang pahina.
   - **Section(s)** -- isa o higit pang buong seksyon na inilalagay mo sa isang pahina sa pagitan ng iba pang seksyon nito.
4. I-click ang **Save**. Lalabas ang block sa listahan.

## Pagbuo ng Nilalaman ng Block {#building-a-blocks-content}

1. I-click ang pangalan ng block, o ang **Edit** sa row nito. Magbubukas ang block sa [page editor](./page-editor.md) na may label na **Block** at pangalan ng block sa toolbar, at ang content area ay may label na **Block Preview**.
2. Magdagdag at mag-istilo ng nilalaman gaya ng gagawin mo sa pahina:
   - Para sa block na **Section(s)**, magdagdag ng isa o higit pang seksyon (mula sa template o blangko) at punan ang mga ito.
   - Para sa block na **Element(s)**, walang seksyong idadagdag. I-click ang **Add Content** at ilagay ang mga elemento nang diretso sa lugar na **Block Preview**; ang sariling layout ng block ay nagmumula sa seksyong kinalalagyan nito sa bawat pahina.
3. I-click ang **Exit** sa toolbar para bumalik sa listahan ng Blocks. Lumalabas kaagad sa bawat pahinang gumagamit ng block ang mga pagbabago sa block sa sandaling i-save ang mga ito; walang sariling draft at publish workflow ang mga block.

## Paggamit ng Block sa Pahina {#using-a-block-on-a-page}

1. Magbukas ng pahina sa [page editor](./page-editor.md) at i-click ang **Add Content**.
2. Piliin ang tab na **Blocks** sa panel na **Add Elements**. (Lumilitaw lamang ang tab kapag mayroon ka nang kahit isang block.)
3. I-drag ang block papunta sa pahina: ang element block (ang icon ng widgets, nakalarawan bilang **Reusable element block**) ay sa loob ng isang seksyon, at ang section block (ang icon ng stacked-rows, **Reusable section**) ay sa pagitan ng mga seksyon.

Ipinapakita ng pahina ang kasalukuyang nilalaman ng block. Para baguhin ito, i-edit ang mismong block mula sa pahinang **Blocks**; magna-update ang bawat pahinang gumagamit nito. Kapag pinili mo ang nakalagay na block sa isang pahina, dropdown na **Block** lamang ang makikita sa mga setting nito, para makapagpalit ng ibang block.

Maaari mo ring gawing block ang umiiral na seksyon: buksan ang mga setting ng seksyon at i-click ang **Convert To** (tingnan ang [Section Styles](./page-editor.md#section-styles)). Kokopyahin nito ang seksyon sa bagong section block at mananatili ang orihinal sa pahina. Maaari ding ipakita ang mga element block ng **Stream** element habang hindi ka live -- itakda ang **Offline Content** nito sa **Block**.

## Ang Footer ng Iyong Site ay Isang Block {#your-site-footer-is-a-block}

Ang footer sa ibaba ng bawat pahina ng **Header & Footer** ay isang espesyal na block na hindi lumalabas sa listahan ng Blocks. Buksan ito mula sa **Site Footer** sa ilalim ng [Appearance](./appearance.md#site-footer), o mula sa menu na **More** (⋮) ng editor gamit ang **Edit site footer** habang nag-e-edit ng alinmang pahina. Sa unang pagbukas mo rito, gagawa ang B1 ng walang lamang block na pinangalanang **Site Footer** para sa iyo; hangga't wala kang idinadagdag na seksyon dito, ang site mo ay magpapakita ng default na footer na may logo para sa madilim na background, pangalan ng simbahan, at address.

## Pagpapalit ng Pangalan o Pagbura ng Block {#renaming-or-deleting-a-block}

1. I-click ang **Rename** sa row ng block.
2. Baguhin ang **Name** o **Block Type** at i-click ang **Save**, o i-click ang **Delete** at kumpirmahin para tuluyang alisin ang block.

:::warning
Ang mga pahinang gumagamit ng naburang block ay hindi na magpapakita ng nilalaman nito. Suriin ang iyong mga pahina bago magbura ng block na ginagamit pa.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Using the Page Editor](./page-editor.md) -- Magdagdag ng mga seksyon at elemento sa mga pahina at block
- [Managing Pages](./managing-pages.md) -- Gumawa at mag-ayos ng mga pahina ng iyong website
- [Appearance](./appearance.md) -- I-edit ang footer ng iyong site at mga istilo sa buong site
