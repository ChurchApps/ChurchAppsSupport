---
title: "Element Reference"
description: "Bawat elemento sa page editor ng B1 Admin at bawat isa sa mga setting nito: layout, teksto, media, datos ng simbahan, giving, form, calendar, at mga advanced na embed."
---

# Element Reference {#element-reference}

<div class="article-intro">

Ang mga elemento ang mga bloke na inilalagay mo sa isang seksyon sa [page editor](./page-editor.md). Nakalista sa pahinang ito ang bawat elemento sa panel na **Add Elements** at ang bawat setting sa grupong **Content** nito, para malaman mo kung ano ang ginagawa ng bawat field bago mo ito punan. Pareho ang mga grupong **Style** at **Animation** para sa karamihan ng elemento at inilalarawan nang isang beses sa dulo.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ang permiso na **Edit Content** (content.edit) para buksan ang editor
- Basahin muna ang [Using the Page Editor](./page-editor.md) para malaman kung paano magdagdag, pumili, mag-ilipat, at mag-istilo ng mga elemento
- I-upload muna ang mga larawan at dokumentong gagamitin mo sa ilalim ng [Files](./files.md); ang mga button na **Select Photo** sa ibaba ay nagbubukas ng parehong gallery. Ang tab nitong **Stock Photos** ay nagbibigay-daan ding maghanap ng mga libreng larawan mula sa Pexels at, sa ilalim ng **Website templates · AI-generated images**, ang labindalawang larawang gawa ng AI na ginagamit ng [site templates](./site-templates.md) (pinapaliit din ng pag-type ng search term ang mga ito). Kapag pumili ka ng hinanap o template na larawan, magbubukas ang crop tool para maiayos mo muna ang frame nito.

</div>

## Paano Gumagana ang Mga Setting ng Elemento {#how-element-settings-work}

I-click ang isang elemento para piliin ito: may lilitaw na floating toolbar sa ibabaw nito at bubukas ang mga setting nito sa panel sa kanan (nagbubukas din ng mga setting ang pag-double-click). May ganito ang panel:

- **Visibility:** mga switch sa itaas -- **Hide on desktop** at **Hide on mobile** -- na nagtatago ng elemento sa sukat ng screen na iyon lamang.
- **Content** -- ang sarili ng mga field ng elemento, nakalista sa ibaba para sa bawat elemento.
- **Style** -- mga override ng espasyo, laki, border, kulay, at font para sa elemento (tingnan ang [Style group](#style-group)).
- **Animation** -- isang epektong tumatakbo kapag pumasok ang elemento sa view habang nag-i-scroll (tingnan ang [Animation group](#animation-group)).
- **Advanced** -- isang kahon na **CSS class** (tingnan ang [Advanced group](#advanced-group)).

I-click ang **Save** sa ibaba ng panel para panatilihin ang mga pagbabago, o **Cancel** para itapon ang mga ito. Inaalis ng **Delete** ang elemento; ang link na **Duplicate** sa header ng panel ay gumagawa ng kopya nito kaagad pagkatapos nito. Kung pipili ka ng ibang elemento habang may hindi pa nase-save na pagbabago ang panel, magtatanong ang editor ng **Discard changes?** -- piliin ang **Keep editing** o **Discard**.

Ang mga field na may markang "rich text" ay nagbubukas ng formatting toolbar para sa mga heading, bold at italic na teksto, listahan, link, at alignment. Ang anumang i-type mo roon ay nase-save bilang HTML.

:::info
Inaayos ng panel na **Add Elements** ang mga elemento sa mga tab: **Common** (mga elemento ng layout at nilalaman), **Media**, **Church** (mga elementong kumukuha ng datos mula sa iba pang bahagi ng B1), at **Advanced**. Ipinapakita ng **All** ang lahat, at lumilitaw ang tab na **Blocks** kapag mayroon ka nang kahit isang [reusable block](./blocks.md). Sumusunod ang mga heading sa ibaba sa mga tab na iyon.
:::

## Common: Mga Elemento ng Layout {#common-layout-elements}

### Row {#row}

Hinahati ang seksyon sa magkatabing column. Maglagay ng ibang elemento sa bawat column.

- **Common Options** -- **Halves** (dalawang pantay na column), **Thirds**, **Quarters**, **Fifths** (limang pantay na column), o **Custom**.
- **Custom** -- isang talahanayan na may isang row para sa bawat column. Ang **Width** ng bawat column ay nasa ikalabindalawang bahagi ng pahina (**1 - 1/12th** hanggang **12 - Full**). I-click ang **Add Column** o **Remove** para baguhin ang bilang ng column. Dapat kabuuang 12 ang mga lapad; ipinapakita ng talahanayan ang **Total: 12/12** sa berde kapag tama ang mga ito, at hindi mai-save ang row hangga't hindi ito tama.
- **Make all columns the same width** -- makikita kapag **Custom**. Lagyan ng check ito para gawing pantay ang lapad ng bawat column sa desktop anuman ang lapad na pinili mo, na kapaki-pakinabang para sa lima o pitong column na hindi mahahati nang pantay ng twelfths.
- **Preview** -- isang kulay na bar na nagpapakita ng magiging lapad ng mga column.
- **Show Mobile Sizes** -- binubuksan ang talahanayang **Customize Mobile Layout**, na may **Mobile Width** para sa bawat column (**12 - whole** bilang default, kaya nagsasalansan ang mga column sa telepono). Hindi kailangang maging 12 ang kabuuan ng mga mobile width; halimbawa, ang dalawang column na itinakda sa 6 ay magkatabi sa telepono.
- **Show Mobile Order** -- binubuksan ang talahanayang **Customize Mobile Order**, kung saan binibigyan mo ang bawat column ng posisyong **Mobile Order**, kaya halimbawa ay nasa itaas ng teksto nito ang column ng larawan sa telepono kahit nasa kanan ito sa desktop.

Ang pagbabago sa bilang ng column ay nagdaragdag o nag-aalis ng column sa pahina; mabubura ang nilalaman ng column na naalis.

### Box {#box}

Isang naistilong lalagyan na nagpapangkat ng ibang elemento. Maglagay ng mga elemento sa loob ng box.

- **Rounded Corners** -- nagpapabilog ng mga sulok ng box.
- **Translucent** -- ginagawang bahagyang transparent ang background ng box para lumitaw ang seksyon sa likuran nito.
- Sa grupong **Style**, may parehong picker ng **Current Colors** ang box na gaya ng seksyon: tab na **Suggested** ng mga pares mula sa palette, at tab na **Custom** na may **Background Type** (**Color**, **Image**, o **Youtube Video**), **Heading Color**, **Text Color**, at **Link Color**. Kapag image background, maaari mo ring i-click ang larawan para itakda ang **Focal Point** nito, at magtakda ng **Background Opacity** at **Overlay Color**. Tingnan ang [Section Styles](./page-editor.md#section-styles) para sa ginagawa ng bawat isa.

### Carousel {#carousel}

Umiikot sa hanay ng full-width na slide. Bawat slide ay isang lalagyan: gamitin ang mga tuldok sa ilalim ng carousel sa editor para lumipat sa isang slide, pagkatapos maglagay ng mga elemento sa loob nito.

- **Height (px)** -- ang taas ng carousel (250 bilang default).
- **Slides** -- ilang slide ang gusto mo. Kapag itinaas ang bilang, nagdaragdag ng walang lamang slide; kapag ibinaba, nabubura ang mga huling slide at ang nilalaman nito.
- **Animation** -- **Fade** o **Slide** sa pagitan ng mga slide.
- **Autoplay** -- awtomatikong lumipat ng slide. Kapag naka-on ito, itakda ang **Slide Interval (seconds)** (4 bilang default).

### White Space {#white-space}

Isang walang lamang spacer.

- **Height (px)** -- kung gaano kataas ang puwang (25 bilang default).

## Common: Mga Elemento ng Nilalaman {#common-content-elements}

### Text {#text}

Isang bloke ng naka-format na teksto.

- **Text Alignment** -- **Left**, **Center**, o **Right**.
- Ang rich text editor para sa mismong nilalaman. Gamitin dito ang mga istilo ng heading para sa mga heading ng pahina mo; tinitingnan ng [accessibility checker](./accessibility-checker.md) ang mga heading na ito kapag sinuri nito ang ayos ng heading.

### Text with Photo {#text-with-photo}

Teksto sa tabi (o sa itaas o ibaba) ng isang larawan.

- **Select Photo** -- pumili ng larawan mula sa iyong gallery o mag-upload ng isa.
- **Photo Label** -- ang alternatibong teksto ng larawan, binabasa ng mga screen reader at ipinapakita kapag hindi mai-load ang larawan. Kinakailangan ito ng accessibility checker sa tuwing may nakatakdang larawan.
- **Photo Position** -- **Left**, **Right**, **Top**, o **Bottom** ng teksto.
- **Text Alignment** -- **Left**, **Center**, o **Right**.
- Ang rich text editor para sa teksto.

### Card {#card}

Isang titled na card na may larawan, teksto, at opsyonal na link.

- **Select Photo** at **Photo Label** -- ang larawan ng card at ang alternatibong teksto nito.
- **Link URL (optional)** -- kung saan itinuturo ang larawan at pamagat. Nagbababala ang accessibility checker kapag may link ang card pero walang pamagat o teksto.
- **Title Alignment** -- alignment ng pamagat (center ang default).
- **Title** -- ang heading ng card.
- **Text Alignment** at ang rich text editor para sa katawan ng card.

### Expandable {#expandable}

Isang tanong na lumalawak para ipakita ang sagot nito, para sa nilalamang istilong FAQ. Magdagdag ng isang Expandable para sa bawat tanong.

- **Heading Type** -- ang **Heading** ay nagpapakita ng pamagat bilang maliit na heading na may arrow; ang **Link** ay nagpapakita nito bilang nakasentrong link.
- **Title** -- ang tanong o label na ini-click ng mga bisita.
- Ang rich text editor para sa sagot.
- **Icon Color** -- ang kulay ng expand arrow.

### Icon Feature {#icon-feature}

Isang icon na may maikling headline at paglalarawan, para sa pag-highlight ng mga ministeryo o feature.

- **Choose Icon** -- binubuksan ang icon picker.
- **Title** -- ang headline.
- Ang rich text editor para sa paglalarawan.
- **Icon Color**.
- **Icon Size** -- **Small**, **Medium**, o **Large**.
- **Text Alignment**.

### Testimonial {#testimonial}

Isa o higit pang quote na may attribution.

- **Display Mode** -- ang **Show All** ay naglilista ng bawat quote; ang **Rotate** ay nagpapakita ng isa sa bawat pagkakataon at nagfa-fade papunta sa susunod kada ilang segundo (nananatiling tahimik ito para sa mga bisitang humiling sa device nila na bawasan ang motion).
- **Quotes** -- i-click ang **Add Quote** para sa bawat isa at punan ang **Select Photo** (opsyonal), **Quote**, **Author**, at **Role** (halimbawa "Member since 2015"). Gamitin ang trash icon para alisin ang isang quote.

### Social Icons {#social-icons}

Mga naka-link na icon para sa social profile ng simbahan. Tanging ang mga network na pinunan mo ang ipinapakita.

- **Facebook**, **Instagram**, **WhatsApp**, **YouTube**, **X**, **TikTok**, **Vimeo**, **Podcast** -- isang link para sa bawat isa. Para sa **WhatsApp**, gumamit ng `https://wa.me/` na link na may iyong numero o group invite link.
- **Icon Style** -- **Filled** (kulay na bilog na may puting icon) o **Outlined** (bilog na may border).
- **Size** -- **Small**, **Medium**, o **Large**.
- **Alignment** -- **Left**, **Center**, o **Right**.
- **Color** -- ang kulay ng bilog (filled) o ng icon at border (outlined).

### Countdown {#countdown}

Isang timer na bumibilang papunta sa isang petsa o sa susunod mong lingguhang serbisyo.

- **Mode** -- ang **Weekly Service** ay bumibilang papunta sa susunod na pagsisimula ng isang **Day of Week** at **Time** (Linggo 10:00 bilang default) sa lokal na oras ng bisita, pagkatapos ay nagsisimulang muli para sa susunod na linggo mga isang oras pagkatapos magsimula ang serbisyo. Ang **Specific Date** ay bumibilang papunta sa isang **Target Date** at oras.
- **Title** -- opsyonal na heading sa itaas ng timer.
- **Completed Text** -- ipinapakita kapag dumating na ang oras (default na "Starting now!").
- **Show Days** at **Show Hours** -- alisin ang check para itago ang mga tile na iyon at bilangin lamang sa mas maliliit na yunit.

### Stats {#stats}

Isang hilera ng malalaking numero na may label.

- **Columns** -- 2, 3, o 4 bawat row.
- **Stats** -- i-click ang **Add Stat** para sa bawat numero at punan ang **Prefix** (halimbawa `$`), **Value**, **Suffix** (halimbawa `+` o `%`), at **Label** (halimbawa "Members").

### Table {#table}

Mga row at column ng simpleng datos.

- **Rows** at **Columns** -- ang laki ng grid. Mag-type ng numero at pindutin ang Enter o mag-click sa labas para baguhin ang laki; ang mga bagong cell ay nagsisimulang walang laman at nabubura ang mga inalis na cell.
- **First Row is Header** -- ang **Yes** ay nag-istilo ng unang row bilang mga heading ng column.
- **Text formatting** -- ang **Yes** ay nagpapahintulot na mag-format ng mga cell (bold, link, listahan). I-click ang isang cell para buksan ang editor nito at **Done** para isara ito. Ang **No** ay nagbibigay ng simpleng text box.
- **Size** -- **Medium** o **Small** na taas ng row.
- Ang grid ng mga cell sa ibaba ng mga setting ang kinaroroonan ng pag-type ng nilalaman.

### Button Link {#button-link}

Isang call-to-action button.

- **Text** -- ang label ng button. Nagbababala ang accessibility checker kapag may URL ang button pero walang teksto.
- **URL** -- kung saan ito pupunta (isang path ng pahina gaya ng `/visit` o isang buong address).
- **Variant** -- **Contained** (solid), **Outlined**, o **Text only** (walang background o border).
- **Color** -- **Primary**, **Secondary**, **Error**, **Warning**, **Info**, o **Success**, mula sa [semantic colors ng iyong palette](./appearance.md#color-palette).
- **Shape** -- **Theme default**, **Square**, **Rounded**, o **Pill**.
- **Alignment** -- **Default**, **Left**, **Center**, o **Right** sa loob ng column.
- **Choose icon** -- magdagdag ng icon sa tabi ng label mula sa icon picker; inaalis ito ng **No icon**.
- **Open in new tab**.
- **Full Width** -- iunat ang button sa buong column nito.
- **Second button (optional)** -- isang **Text** at **URL** para sa pangalawang button na ipinapakita sa tabi ng una, na may parehong kulay at shape. Kapag napunan mo ang alinman sa dalawa, maaari mo na ring piliin ang sarili nitong **Variant** (**Outlined** bilang default), **Choose icon**, at **Open in new tab**. Iwanang blangko ang dalawa para sa iisang button.

## Media {#media}

### Image {#image}

Isang solong larawan, opsyonal na naka-link.

- **Select Photo** -- pumili mula sa iyong gallery o mag-upload.
- **Photo Label** -- ang alternatibong teksto. Kinakailangan ng accessibility checker.
- **Link URL (optional)** -- gawing link ang larawan.
- **Open link in new tab**.
- **Do not resize image** -- ipakita ang larawan sa natural nitong laki sa halip na paliitin o palakihin para magkasya sa column.
- **Enable Lightbox** -- kapag na-click ang larawan, bubukas ito nang full-screen. Awtomatikong naka-off ito habang may nakatakdang **Link URL**.
- **Image Alignment** -- **Left**, **Center**, o **Right**.

### Video {#video}

Isang naka-embed na video player.

- **Type** -- **YouTube** o **Vimeo**.
- **ID** -- ang ID lamang ng video, hindi ang buong address. Sa YouTube, ito ang bahaging kasunod ng `watch?v=` (halimbawa `dQw4w9WgXcQ`); sa Vimeo, ito ang numerong kasunod ng `vimeo.com/`.

### Gallery {#gallery}

Isang grid ng mga larawan.

- **Layout** -- **Grid** (nananatili ang hugis ng mga larawan), **Masonry** (staggered na column layout), **Square** (bawat larawan ay na-crop na parisukat), o **Wide** (bawat larawan ay na-crop sa malapad na rectangle).
- **Columns** -- 2, 3, o 4.
- **Spacing** -- **Small**, **Medium**, o **Large** na puwang.
- **Photos** -- i-click ang **Add Photo**, pagkatapos ang **Select Image** (o i-paste ang **Image URL**), at punan ang **Alt Text** at opsyonal na **Caption**. Minamarkahan ng accessibility checker ang mga larawan sa gallery na walang alt text. Gamitin ang trash icon para alisin ang isang larawan.

### Location {#location}

Isang mapa na nakasentro sa isang address.

- **Address** -- ang lugar na hahanapin at itutuon (halimbawa `City Hall, New York, NY`).
- **Label** -- label ng marker gaya ng pangalan ng simbahan mo; lalabas lamang ang marker kapag nakatakda ito.
- **Zoom Level** -- slider mula 8 (lungsod) hanggang 20 (gusali); nagsisimula ang slider sa 15.

## Church {#church}

### Logo {#logo}

Ang logo ng simbahan mo mula sa [Appearance](./appearance.md#logo-and-branding). Walang kailangang i-upload dito.

- **Link URL (optional)** -- kung saan ituturo ng logo ang link, gaya ng `/`.

### Sermons {#sermons}

Ang sermon library mo.

- **Layout** -- ang **Browse (playlists)** ang buong interactive na browser (playlist, pagkatapos sermon, pagkatapos video). Ang **Grid** at **List** ay nagpapakita ng patag na hanay ng mga sermon, at ang **Featured Latest** ay nagpapakita ng isang malaking card para sa pinakabago mong sermon.
- Para sa **Grid**, **List**, at **Featured Latest**: nililimitahan ng **Playlist** ang mga sermon sa isang [playlist](../sermons/playlists.md) (**All Playlists** bilang default); **Number of Sermons** (grid at list lamang, 6 bilang default); **Show Titles** at **Show Dates**.

### Podcast {#podcast}

Mga episode mula sa podcast feed, bawat isa may audio player, link na **Download**, at button na **Share** na nagpapadala ng page ng episode (o ng audio file nito kapag walang page link ang feed).

- **Podcast RSS Feed URL** -- ang address ng feed mula sa Apple Podcasts, Spotify for Creators, Buzzsprout, o katulad. Walang lalabas hangga't hindi ito nakatakda.
- **Episodes to show** -- 10 bilang default.
- **Show Dates** at **Show Descriptions**.

Para sa pagtatampok ng anumang podcast sa iyong site ang elementong ito. Para mag-publish ng sarili mong mga sermon bilang podcast, tingnan ang [Managing Sermons](../sermons/managing-sermons.md#your-podcast-feed).

### Stream {#stream}

Ang player ng iyong [live stream](../sermons/live-streaming.md).

- **Mode** -- **Video Only**, o **Video and Interaction** para isama ang chat sa tabi ng video.
- **Offline Content** -- ano ang ipapakita kapag hindi ka live: **Next Service Time** (countdown sa susunod na serbisyo), **Hide** (wala), o **Block** (isang [reusable block](./blocks.md) na pipiliin mo mula sa listahang **Block** na lumilitaw).

### Donation {#donation}

Isang buong giving form sa pahina. Kailangan munang i-set up ang [online giving](../donations/online-giving-setup.md).

- **Gift Options** -- **Allow single (one-time) gifts** at **Allow recurring gifts**. Alisin ang check sa isa para ang isa lamang ang iaalok.
- **Fund Options** -- **Show fund selector to donors**; **Limit to specific funds** (piliin ang mga [fund](../donations/funds.md) na maaaring piliin ng mga donor; iwanang blangko para payagan ang lahat); **Default fund** (pre-selected kapag na-load ang pahina). Itago ang fund selector at magtakda ng default na fund para ipadala ang bawat handog mula sa pahinang ito sa iisang fund.

### Donate Link {#donate-link}

Mga button na nagbubukas sa iyong giving page na may halagang at fund na napili na.

- **Url** -- ang pahinang naglalaman ng iyong elementong **Donation**, karaniwang `/donate`.
- **Text** -- ang heading sa itaas ng mga button (default na "DONATE NOW").
- **Funds** -- ang fund na pinagbibigyan ng bawat button.
- **Donation Amounts** -- mag-type ng **Amount** at i-click ang **Add** para sa bawat iminumungkahing halaga, hanggang limang halaga. I-click ang x sa isang chip para alisin ito.

### Form {#form}

Nag-e-embed ng isa sa iyong [mga form](../forms/creating-forms.md).

- **Select** -- ang form na ipapakita. Tanging mga standalone na form lamang ang lumilitaw (hindi kasama ang mga nakakabit sa tao o grupo). Kung wala ka pang anuman, may link ang panel sa **Create a new form**. Kung may [header photo](../forms/creating-forms.md#adding-a-header-photo) ang form, lalabas ito sa itaas ng mga tanong.

### Calendar {#calendar}

Mga event mula sa calendar ng grupo o curated calendar. Tingnan ang [Using the Calendar element](./page-editor.md#using-the-calendar-element) para sa buong gabay.

- **Select** -- **Group Calendar** o **Curated Calendar**, pagkatapos **Select Calendar**.
- **Display** -- **Month calendar** o **Upcoming events**.
- Para sa **Upcoming events**: **Layout** (**Grid** o **Scrolling (automatic)**), **Number of Events** (12 bilang default), at, para sa curated calendar, **Group badge** (**Hidden** o **Show the group on each event**).
- **Only events tagged** -- ipakita lamang ang mga event na may tag na ito; iwanang blangko para ipakita ang bawat event.

### Group List {#group-list}

Mga tile para sa iyong mga pampublikong grupo.

- **Label** -- ipakita lamang ang mga grupong may label na ito (halimbawa `Small Groups`); iwanang blangko para sa lahat ng pampublikong grupo.
- **Layout** -- **Grid** o **Scrolling (automatic)** (tingnan ang [Scrolling layouts](./page-editor.md#scrolling-layouts)).

### Groups Browser {#groups-browser}

Isang nahahanap at na-filter na directory ng iyong mga grupo.

- **Heading (optional)** -- ipinapakita sa itaas ng filter row, halimbawa "Find a Group".
- **Pre-filter category (optional)** -- limitahan ang directory sa isang kategorya; itinatago rin nito ang dropdown ng kategorya.
- **Pre-filter label (optional)** -- limitahan ito sa mga grupong may isang label (**Any label** bilang default).
- **Show search box** at **Show category dropdown** -- **Yes** o **No**.
- **Layout** -- **Grid** o **Scrolling (automatic)**.

### Campaign Progress {#campaign-progress}

Isang live na progress bar para sa layunin ng giving.

- **Fund** -- ang fund na ang mga handog ay binibilang patungo sa layunin.
- **Goal Amount** -- ang target. Lalabas lamang ang porsiyento kapag may nakatakdang layunin.
- **Title** -- opsyonal na heading.
- **Start Date** at **End Date** -- binibilang lamang ang mga handog sa loob ng saklaw na ito; iwanang blangko para bilangin ang lahat.
- **Show Amounts** -- alisin ang check para ipakita lamang ang porsiyento, nang walang nalikom at layunin na halaga.
- **Donate URL** -- nagdaragdag ng button na **Give** sa ilalim ng bar na nagbubukas sa address na ito.

### Staff Grid {#staff-grid}

Mga photo card para sa mga miyembro ng isang grupo.

- **Group** -- ang grupong ipapakita. Dapat **Yes** ang setting nitong **Show roster on website** (tingnan ang [Configuring Group Settings](../groups/creating-groups.md#configuring-group-settings)); kung hindi, walang ipapakita.
- **Columns** -- 2, 3, o 4.
- **Show Roles** -- ipakita ang role chip ng bawat lider.

### Service Times {#service-times}

Ang iskedyul ng serbisyo ng iyong mga campus, mula sa iyong attendance setup.

- **Title** -- ang heading (default na "Service Times").
- **Show Campus** -- alisin ang check para itago ang pangalan ng campus, halimbawa para sa simbahang iisa lang ang campus.

## Advanced {#advanced}

### HTML {#html}

Sarili mong markup, para sa mga third-party widget at embed.

- **HTML Content** -- ang markup na ire-render. Anumang `<script>` tag dito ay tatakbo sa live site.
- **JavaScript (exclude script tag)** -- script code na tatakbo kapag nag-load ang pahina. Tingnan ang [Using the HTML element](./page-editor.md#using-the-html-element) para sa babalang lumilitaw kung ipi-paste mo rito ang hubad na web address.

### Embedded Page {#embedded-page}

Ibang web page na ipinapakita sa isang frame.

- **Source** -- ang buong address ng pahina.
- **Height (px)** -- ang taas ng frame (1000 bilang default).

## Blocks {#blocks}

Ang elementong **Block** ay isang [reusable block](./blocks.md) na nakalagay sa pahina. Iisa lamang ang setting nito, ang **Block**, ang block na ipapakita. I-edit ang mismong block mula sa **Website > Blocks** para baguhin ang lumalabas saanman ito ginagamit.

## Style Group {#style-group}

Hinahayaan ka ng grupong **Style** na i-override ang itsura ng isang elemento nang hindi ginagalaw ang iba pang bahagi ng site. Nakalista ang mga istilo sa ilalim ng tatlong platform -- **All**, **Desktop Only**, at **Mobile Only** -- at i-click ang **Add a style** sa ilalim ng platform na gusto mo. Ang bawat istilo ay isang **Property** at isang value; i-click ang umiiral na istilo para baguhin ito, at gamitin ang **Delete** sa form ng istilo para alisin ito.

Nakadepende sa elemento ang mga property na iniaalok. Ito ang buong listahan:

| Property | Value |
|---|---|
| **Border Color**, **Background Color**, **Color** | Isang kulay mula sa picker |
| **Border Radius**, **Border Width** | Pixels |
| **Border Style** | none, solid, dotted, dashed, double, groove, ridge, inset, outset |
| **Font Family** | Pangalan ng font, gaya ng `Roboto` |
| **Font Size**, **Line Height** | Pixels |
| **Font Style** | normal o italic |
| **Height**, **Width**, **Min Width**, **Min Height**, **Max Width**, **Max Height** | Pixels |
| **Margin**, **Margin Top**, **Margin Right**, **Margin Bottom**, **Margin Left** | Pixels ng espasyo sa labas ng elemento |
| **Padding**, **Padding Top**, **Padding Right**, **Padding Bottom**, **Padding Left** | Pixels ng espasyo sa loob ng elemento |
| **Text Shadow** | **Offset X - px**, **Offset Y - px**, **Blur Radius - px**, at isang kulay (itakda ang blur sa 0 para alisin ang anino) |

Ang mga elementong pang-teksto (Text, Icon Feature, Social Icons) ay nag-aalok lamang ng font, kulay, espasyo, at text shadow; ang mga elemento ng layout at media ay nag-aalok din ng mga opsyon sa laki at border. Border style lamang ang inaalok ng **Donate Link**.

:::tip
Maaari mo ring i-drag nang direkta sa pahina ang margin at padding ng isang elemento. Piliin ang elemento at i-drag ang asul (margin) o orange (padding) na handle sa mga gilid nito; dumidikit ang value sa mga hakbang ng espasyo (xs, sm, md, lg, xl, xxl) at ipinapakita ng tooltip ang hakbang at ang pixels nito. Para sa mga pagbabagong buong site, gamitin ang [Appearance](./appearance.md) sa halip na istilohan ang mga elemento nang isa-isa.
:::

## Animation Group {#animation-group}

- **On Show Animation** -- **None**, **Slide Left**, **Slide Right**, **Slide Up**, **Slide Down**, **Fade In**, **Grow**, **Shrink**, **Pulse**, **Colorize**, o **Focus**. Tumatakbo ang epekto kapag pumasok ang elemento sa view habang nag-i-scroll.
- **On Show Speed** -- **Slow**, **Normal**, o **Fast**.

I-click ang **Update** sa form ng animation para ilapat ito, pagkatapos **Save** ang elemento.

## Advanced Group {#advanced-group}

Bawat elemento ay may grupong **Advanced** na may isang field, ang **CSS class**: mga pangalan ng class na pinaghihiwalay ng espasyo at idinadagdag sa elemento sa iyong site. Isulat ang mga kaukulang rule sa **Custom CSS** sa ilalim ng [Appearance](./appearance.md#custom-css-and-javascript) para i-istilo ang elementong iyon, o ilang elementong may parehong class, sa mga paraang hindi iniaalok ng grupong **Style**. May parehong field na **CSS class** ang mga seksyon (tingnan ang [Section Styles](./page-editor.md#section-styles)).

## Mga Kaugnay na Artikulo {#related-articles}

- [Using the Page Editor](./page-editor.md) -- Magdagdag, mag-ilipat, at mag-istilo ng mga seksyon at elemento
- [Reusable Blocks](./blocks.md) -- Gumawa ng nilalaman nang isang beses at ilagay ito sa maraming pahina
- [Accessibility Checker](./accessibility-checker.md) -- Ano ang sinusuri ng editor bago ka mag-publish
- [Files](./files.md) -- Mag-upload ng mga larawan at dokumentong ginagamit ng iyong mga elemento
