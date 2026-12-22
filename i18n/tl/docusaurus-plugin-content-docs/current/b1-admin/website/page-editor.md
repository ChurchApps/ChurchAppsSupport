---
title: "Paggamit ng Page Editor"
description: "Gumawa ng mga pahina ng website sa page editor ng B1 Admin: magdagdag ng mga seksyon at elemento, i-istilo ang mga ito, mag-preview sa mobile, mag-publish ng mga draft, at gumamit ng undo at edit history."
---

# Paggamit ng Page Editor {#using-the-page-editor}

<div class="article-intro">

Ang page editor ng B1 ay isang visual na drag-and-drop na builder na hinahayaan kang idisenyo ang mga pahina ng website ng iyong simbahan nang hindi nagsusulat ng code. Maaari kang magdagdag ng mga seksyon at content block, mag-customize ng mga istilo, mag-preview ng iyong gawa, at mag-undo ng mga pagbabago -- lahat mula sa loob ng iyong browser.

</div>

## Training Video {#training-video}

<YouTube id="m2B_JxmfFm4" title="Pag-edit ng mga Pahina at Navigation sa B1" next="Pagkonekta ng Custom Domain sa B1" nextUrl="/docs/b1-admin/settings/custom-domain" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kumpletuhin ang [Initial Setup](./initial-setup.md) para ma-configure ang iyong website
- Gumawa ng kahit isang pahina sa [Managing Pages](./managing-pages.md)
- Kailangan mo ng permiso na **content.edit** para ma-access ang editor

</div>

## Pagbubukas ng Editor {#opening-the-editor}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), palawakin ang **Website**, at i-click ang **Pages**.
2. Hanapin ang pahinang gusto mong i-edit sa Pages table at i-click ang **Edit Content**.

Bubukas ang editor sa full-screen mode na may live preview ng iyong pahina. Ang toolbar sa itaas ay may, mula kaliwa pakanan:

- **Exit** -- umaalis sa editor at binubuksan ang [preview screen](./managing-pages.md#the-page-preview-screen) ng pahina (o ang listahan ng Blocks kapag nag-e-edit ka ng block).
- Ang label na **Page** o **Block** kasama ang pangalan nito, at para sa mga pahina, isang status chip: **Live on save**, **Published**, o **Unpublished changes** (tingnan ang [Saving and Publishing](#saving-and-publishing)).
- **Undo** at **Redo**, saka ang save status: **Saving…**, **All changes saved** kasama kung ilang sandali na ang nakalipas, o **Couldn't save**.
- **Publish** (para lamang sa mga pahina), ang mga button ng preview na **Desktop** at **Mobile**, at **Add Content**.
- Ang icon na **Check accessibility**, na nagpapakita ng bilang kapag may isyu ang pahina (tingnan ang [Accessibility Checker](./accessibility-checker.md)).
- Ang menu na **More** (⋮) na may **View history**, **Discard unpublished changes** at **Turn off publishing** (pareho lamang sa isang na-publish na pahina), **Edit site footer** (bubukas ang [footer block](./blocks.md#your-site-footer-is-a-block) mo), at **Help**.

I-click ang **Add Content** para buksan ang panel na **Add Elements** sa kaliwa; i-click ang seksyon o elemento para buksan ang mga setting nito sa kanan.

Binubuksan ng **Help** ang **Page editor basics**, isang maikling card na may mga tip sa pagdaragdag, pag-edit, at pag-aayos muli ng nilalaman, sa undo at history, at sa mga keyboard shortcut, kasama ang link na **Full documentation** patungo sa site na ito.

Maaari ka ring mag-edit sa telepono o sa iba pang makitid na screen (mga 900 pixels ang lapad o mas kaunti). Doon, laging ipinapakita ng pahina ang layout nito para sa telepono (nakatago ang switch ng preview na **Desktop**/**Mobile**), nagbabalot ang toolbar sa higit sa isang linya, at nananatiling nakikita ang toolbar ng bawat seksyon sa halip na lumitaw kapag itinuro. Pinupuno ng screen ang **Add Elements** panel at ang settings panel habang bukas ang mga ito; kapag pumili ka ng item sa **Add Elements**, sumasara ang panel para makita mo muli ang pahina, at isinasara rin ito ng **Esc**.

:::info
Palaging nasa light mode ang editor, anuman ang theme setting ng iyong B1 Admin, at ginagamit nito ang heading at body font na pinili mo sa [Appearance](./appearance.md). Tinitiyak nito na tumutugma nang tama ang preview sa itsura ng pahina sa mga bisita ng website.
:::

## Istruktura ng Pahina: Mga Seksyon at Elemento {#page-structure-sections-and-elements}

Binubuo ang bawat pahina ng dalawang antas:

- **Mga Seksyon** -- Ang mga top-level na lalagyan na naghahati sa pahina sa mga pahalang na banda (halimbawa, hero section, content block, o footer strip). Kailangang may kahit isang seksyon ang bawat pahina bago ka makapagdagdag ng nilalaman.
- **Mga Elemento** -- Ang mga indibidwal na piraso ng nilalaman na nakalagay sa loob ng isang seksyon, gaya ng teksto, larawan, button, card, form, at calendar.

### Pagdaragdag ng Seksyon {#adding-a-section}

1. Sa isang walang lamang pahina, i-click ang **Add your first section** sa kahong **This page is empty**. Kung hindi, i-click ang **Add Content** at i-drag ang **Section** papunta sa pahina, o mag-hover sa pagitan ng dalawang seksyon at i-click ang **+** (**Add section**) na button na lumilitaw sa linya sa pagitan nila.
2. Sa dialog na **Choose a Section Layout**, pumili kung paano magsisimula:
   - **From a template** -- i-click ang isang template card para ipasok ito bilang buong naistilong, paunang-napunang seksyon. Gamitin ang mga chip sa itaas (**All**, **Hero**, **About**, **Services**, **People**, **Media**, **Giving**, **Call to Action**) para i-filter ayon sa kategorya. Ang mga template ay:
     - **Hero** -- **Centered Hero**, **Split Hero**, **Gradient Hero**
     - **About** -- **Welcome**, **About Us**, **Our Story**, **Testimony**
     - **Services** -- **Service Times**, **Find Us**
     - **People** -- **Meet the Team**, **Ministries**, **Browse Groups**, **Group List**, **FAQ**
     - **Media** -- **Latest Sermons**, **Watch Online**
     - **Giving** -- **Giving Banner**, **Ways to Give**
     - **Call to Action** -- **Call to Action**, **Connect**, **Photo Gallery**, **Verse Banner**
   - **Blank Section** -- isang walang lamang seksyon para buuin mula sa simula. Para hatiin ito sa mga column, magdagdag ng elementong **Row** sa loob nito.
3. Lumilitaw ang bagong seksyon sa preview. I-click ito para piliin at i-configure ang background, mga kulay, at iba pang opsyon sa istilo nito.

Kapag nag-hover ka sa isang seksyon, lalabas ang toolbar nito sa kanang-itaas na sulok: isang drag handle (**Drag to reorder**), **Section settings**, **Move section up**, **Move section down**, **Duplicate section**, **Try another layout**, at **Delete section**. Binubuksan din ng pag-double-click sa walang lamang bahagi ng seksyon ang mga setting nito.

### Pagpapalit ng Layout ng Seksyon {#switching-a-sections-layout}

Nabuo mo na ang isang seksyon pero gusto mo ng ibang istruktura? I-click ang **Try another layout** sa toolbar ng seksyon. Ipinapakita ng dialog na **Switch Section Layout** ang parehong template gallery; pumili ng isa at ibubuhos ang umiiral mong mga heading, teksto, button, at larawan sa bagong ayos. Gaya ng babala ng dialog, *Extra content that doesn't fit the new layout is dropped. Use undo to restore it.* Ipinapakita lamang ang button para sa mga seksyong may nilalamang maililipat, at hindi para sa mga seksyong [reusable block](./blocks.md).

### Pagdaragdag ng Mga Elemento sa Seksyon {#adding-elements-to-a-section}

1. I-click ang **Add Content** para buksan ang panel na **Add Elements**. Gamitin ang **Search Elements** o ang mga tab (**All**, **Common**, **Media**, **Church**, **Advanced**, at **Blocks** kapag mayroon ka nang [reusable blocks](./blocks.md)) para hanapin ang isang elemento.
2. I-drag ang elemento papasok sa isang seksyon sa preview (lalabas ang target na **Drop here to add element** kung saan ito maaaring mapunta), o pumili ng elemento sa pahina at pagkatapos i-click ang isang card para idagdag ang bagong elemento kaagad pagkatapos nito. Mag-hover sa isang card para mabasa ang isang linyang paglalarawan nito. Ang mga elemento ay (tingnan ang [Element Reference](./element-reference.md) para sa bawat setting ng bawat isa):
   - **Row** -- Hinahati ang seksyon sa magkatabing column
   - **Box** -- Pinagsasama-sama ang mga elemento sa isang naistilong lalagyan
   - **Carousel** -- Umiikot sa hanay ng full-width na slide
   - **White Space** -- Nagdaragdag ng bakanteng patayong espasyo
   - **Text** -- Mga heading, talata, at rich text
   - **Image** -- Mag-upload o mag-link ng larawan
   - **Button Link** -- Isang clickable na call-to-action button
   - **Card** -- Isang larawan na may pamagat at paglalarawan
   - **Form** -- Mag-embed ng [form](../forms/creating-forms.md) nang direkta sa pahina. Kung may [header photo](../forms/creating-forms.md#adding-a-header-photo) ang form, lalabas ito sa itaas ng mga tanong
   - **Calendar** -- Magpakita ng event calendar
   - **Expandable** -- Mga bloke ng tanong at sagot na istilong accordion
   - **Video** -- Mag-embed ng video sa pamamagitan ng URL
   - **Groups Browser** -- Isang nasasalang na directory ng lahat ng grupo ng simbahan, na may opsyonal na paghahanap, filter ng kategorya, at filter ng label. Ang **Layout** nito ay maaaring **Grid** (ang default) o **Scrolling (automatic)** -- tingnan ang [Scrolling layouts](#scrolling-layouts)
   - **Group List** -- Mga tile para sa iyong mga pampublikong grupo, opsyonal na yaong mga may partikular na label lamang. Ang **Layout** nito ay maaaring **Grid** (ang default; hanggang tatlong tile kada row) o **Scrolling (automatic)** -- tingnan ang [Scrolling layouts](#scrolling-layouts)
   - **Icon Feature** -- Isang icon na may pamagat at maikling paglalarawan, para sa mga tampok o highlight ng ministeryo
   - **Gallery** -- Isang multi-photo grid o masonry layout
   - **Testimonial** -- Isa o higit pang quote na may pangalan ng may-akda, papel, at larawan
   - **Social Icons** -- Mga naka-link na icon para sa social media profile ng simbahan mo: Facebook, Instagram, WhatsApp, YouTube, X, TikTok, Vimeo, at Podcast. Maglagay ng link para sa bawat isa na gusto mong ipakita; para sa **WhatsApp**, gumamit ng `https://wa.me/` na link na may iyong numero o group invite link
   - **Countdown** -- Isang timer na bumibilang papunta sa isang petsa o lingguhang oras ng serbisyo
   - **Stats** -- Isang hilera ng malalaking numero na may label (mga miyembro, taon, campus)
   - **Campaign Progress** -- Isang live na progress bar para sa giving campaign, na nagpapakita ng kabuuang nalikom patungo sa layunin ng isang fund
   - **Staff Grid** -- Mga photo card para sa mga miyembro ng isang grupo; dapat naka-on ang opsyong **public roster** ng grupo
   - **Service Times** -- Ang iskedyul ng serbisyo ng iyong mga campus, awtomatikong kinukuha mula sa attendance setup
   - **Sermons** -- Ang sermon library mo, bilang buong browser o bilang grid, list, o featured-latest na layout
   - **Location** -- Isang naka-embed na mapa na nakasentro sa address ng simbahan mo
   - **Table** -- Simpleng grid ng mga row at column para sa tabular na nilalaman
   - **Text with Photo** -- Teksto at larawan na magkatabi
   - **Logo** -- Ang logo ng simbahan mo, kinukuha mula sa [Appearance](./appearance.md)
   - **Stream** -- Ang iyong live stream player, naka-embed nang direkta sa pahina
   - **Podcast** -- Listahan ng mga episode na kinukuha mula sa external na podcast RSS feed URL na ibibigay mo, may mga setting para sa kung ilang episode ang ipapakita at kung ipapakita ang mga petsa at paglalarawan. Ang bawat episode sa live site ay may audio player, link na **Download** na nagse-save ng audio file ng episode sa ilalim ng pamagat ng episode, at button na **Share** na nagpapadala ng page ng episode (o ng audio file nito kapag walang page link ang feed), at kumokopya ng link kapag hindi kayang mag-share ng device. Ito ay para sa pagtatampok ng anumang podcast feed sa iyong site; para mag-publish ng sarili mong mga sermon bilang podcast, tingnan ang [Managing Sermons](../sermons/managing-sermons.md#your-podcast-feed) sa halip.
   - **Donation** -- Isang buong giving form na naka-embed sa pahina
   - **Donate Link** -- Isang button na nagbubukas ng giving page mo
   - **HTML** -- Sarili mong raw HTML, para sa mga advanced na gamit gaya ng pag-embed ng third-party widget (tingnan ang [Using the HTML element](#using-the-html-element))
   - **Embedded Page** -- Mag-embed ng ibang web page sa pamamagitan ng URL sa isang frame
3. I-configure ang elemento gamit ang panel ng settings na lumilitaw.

### Paggamit ng HTML Element {#using-the-html-element}

May dalawang kahon ang elementong **HTML**:

- **HTML Content** -- Ang markup na ipapakita sa pahina. Anumang `<script>` tag na isasama mo rito ay tatakbo sa live mong site.
- **JavaScript (exclude script tag)** -- Script code na tatakbo kapag nag-load ang pahina. Maaari mo ring i-paste dito ang embed snippet ng isang vendor kasama ang mga `<script>` tag nito, at tatakbo ito sa live site.

Kung ipi-paste mo lamang ang isang web address (gaya ng link ng larawan) sa kahon ng JavaScript, magiging pula ang kahon na may babalang *"This is a web address, not JavaScript."* Walang gagawin ang nag-iisang address sa kahong iyon. Para magpakita ng larawan, gumamit ng elementong **Image** o ilagay ang `<img src="...">` sa **HTML Content**.

### Paggamit ng Calendar Element {#using-the-calendar-element}

Ipinapakita ng elementong **Calendar** ang mga event mula sa isa sa iyong mga calendar:

1. Sa ilalim ng **Select**, piliin ang **Group Calendar** (mga event ng isang grupo -- nakalista ang mga grupong kinabibilangan mo) o **Curated Calendar** (isang calendar na ginawa mo sa ilalim ng **Calendars**; tingnan ang [Curated Calendar](../calendars/curated-calendar.md)).
2. Sa ilalim ng **Select Calendar**, piliin ang grupo o calendar.
3. Sa ilalim ng **Display**, piliin kung paano ito ipapakita:
   - **Month calendar** -- Isang month grid na maaaring i-browse ng mga bisita. Bawat event ay may kulay ayon sa grupong kinabibilangan nito, kaya pareho ang kulay ng mga event ng isang grupo sa bawat calendar. Awtomatikong pumipili ang B1 ng mga kulay; walang kailangang i-set up.
   - **Upcoming events** -- Isang grid ng mga tile para sa susunod na paparating na event (12 bilang default; baguhin ito gamit ang setting na **Number of Events**), kung saan ang paulit-ulit na event ay ipinapakita nang isang beses sa susunod nitong petsa. Ipinapakita ng bawat tile ang larawan ng event (o ang pamagat nito sa madilim na kulay ng theme mo kapag walang larawan), date badge, araw at oras, at unang linya ng paglalarawan. Pinapayagan ng button na **Subscribe** sa itaas ng mga tile ang mga bisitang kopyahin ang ICS link ng calendar o i-download ito. May setting na **Layout** para sa display na ito: **Grid** (ang default) o **Scrolling (automatic)**, na naglalagay ng mga tile sa iisang row na kusang gumagalaw sa sarili nitong (tingnan ang [Scrolling layouts](#scrolling-layouts)). Para sa **Curated Calendar**, i-on ang setting na **Group badge** para ipakita ang pangalan ng grupo ng bawat event sa kanang-itaas na sulok ng tile nito, sa kulay ng calendar ng grupong iyon. Walang badge ang mga event mula sa archived o confidential na grupo.
4. Para magpakita lamang ng ilang event, mag-type ng tag sa **Only events tagged** -- halimbawa, `youth`. Tanging ang mga event na may salitang iyon sa **Tags** ang lalabas. Iwanang blangko para ipakita ang bawat event. Itinatakda ang mga tag sa bawat event; tingnan ang [Adding and Editing Events](../calendars/creating-calendars.md#adding-and-editing-events).

Sa alinmang display, ang pag-click sa isang event ay nagbubukas ng sarili nitong pahina sa iyong website. Ipinapakita ng pahina ng event ang larawan, pamagat, petsa at oras, at paglalarawan ng event, kasama ang kahon na may **When** (kasama ang repeat pattern para sa paulit-ulit na event) at **Where** (ang mga kuwartong naka-book para dito). May button din itong **Register for this Event** kapag naka-on ang registration, at link na **Add to my calendar** na nagda-download ng event bilang calendar file. Nakaayos ang pahina para maipakita ng mga search engine ang petsa at detalye ng event sa kanilang mga resulta. Kasama rin sa sitemap ng iyong site ang mga pahina ng event mula sa curated calendar na ipinapakita sa iyong mga pahina (para sa mga event sa susunod na anim na buwan), para mahanap sila ng mga search engine.

### Scrolling Layouts {#scrolling-layouts}

Inilalagay ng layout na **Scrolling (automatic)** sa **Groups Browser**, **Group List**, at sa display na **Upcoming events** ng Calendar element ang mga tile sa iisang row sa halip na grid. Sa telepono, pinupuno ng bawat tile ang row; sa computer, dalawang tile ang kasya nang magkatabi. Kapag higit sa kasya ang mga tile, ang row ay:

- Umuusad ng isang tile kada humigit-kumulang apat na segundo, at bumabalik sa unang tile pagkatapos ng huli.
- Humihinto habang nag-hover, humahawak, o tina-tab ng bisita ito, at muling nagpapatuloy pagkalipas ng ilang segundo.
- Nagpapakita ng hilera ng tuldok sa ibaba, isa para sa bawat tile, na pinupuno ang tuldok ng kasalukuyang tile. Maaaring i-click ng mga bisita ang tuldok para tumalon sa tile na iyon.

Sa mga device na naka-set sa reduce motion, nananatiling tahimik ang row at sila mismo ang nagsa-swipe o nag-i-scroll dito. Kapag kasya ang lahat ng tile, hindi gumagalaw ang row at walang lumalabas na tuldok.

### Pagpili at Pag-aayos ng Mga Elemento {#selecting-and-arranging-elements}

I-click ang isang elemento para piliin ito. Lumilitaw ang manipis na outline bilang marka ng pinili, may maliit na toolbar sa ibabaw nito na may **Duplicate**, **Move up**, **Move down**, at **Delete**, at bumubukas ang mga setting ng elemento sa panel sa kanan. Ipinapakita ng header ng panel ang breadcrumb ng kinaroroonan ng elemento -- halimbawa **Section > Row > Column > Image** -- at maaari mong i-click ang alinmang bahagi nito para tumalon sa seksyon, row, o column na iyon (tinatawag ng panel na **Layout container** ang napiling column). Pindutin ang **Esc** para alisin ang pagkakapili.

Habang may napiling elemento, maaari mo ring i-drag ang maliliit na handle sa mga gilid nito para baguhin ang espasyo nito nang direkta sa pahina: ang mga asul na handle ang nagtatakda ng margin (espasyo sa labas ng elemento) at ang mga orange na handle ang nagtatakda ng padding (espasyo sa loob). Ipinapakita ng tooltip ang value habang nagdra-drag ka.

Para mag-ayos muli, i-drag ang mga seksyon o elemento gamit ang handle icon (anim na tuldok) para ilipat ang mga ito. Maaari mong i-drag ang mga elemento sa loob ng isang seksyon o ilipat ang mga ito sa pagitan ng mga seksyon; habang nagdra-drag ka, lumilitaw ang mga target na **Scroll Up** at **Scroll Down** sa itaas at ibaba ng mahabang pahina para maabot mo ang natitira pa nito. Ang pagbura ng elemento o seksyon ay humihingi ng kumpirmasyon (**Delete element?** / **Delete section?**); maaaring i-undo ang alinman sa pamamagitan ng **Undo** kaagad pagkatapos.

### Mga Keyboard Shortcut {#keyboard-shortcuts}

- **Ctrl+Z** / **Cmd+Z** -- Undo; **Ctrl+Shift+Z** (o **Ctrl+Y**) / **Cmd+Shift+Z** -- Redo
- **Delete** o **Backspace** -- burahin ang napiling elemento (pagkatapos kumpirmahin)
- **Ctrl+D** / **Cmd+D** -- i-duplicate ang napiling elemento
- **Alt+Up** / **Alt+Down** -- ilipat pataas o pababa ang napiling elemento
- **Esc** -- alisin ang pagkakapili at isara ang panel ng settings

Hindi pinapansin ang mga shortcut habang nagta-type ka sa text box, kaya hindi nila ginugulo ang pag-e-edit ng nilalaman.

## Pag-istilo ng Iyong Pahina {#styling-your-page}

### Mga Istilo ng Seksyon {#section-styles}

I-click ang isang seksyon (o ang button nitong **Section settings**) para buksan ang panel na **Edit Section**. Maaari mong itakda ang:

- **ID** -- isang opsyonal na pangalan ng anchor para sa seksyon, gaya ng `staff`. Maaaring tumalon dito ang mga bisita nang diretso gamit ang link na gaya ng `/about#staff`, at maaaring ituro rito ng navigation link ang sarili nito sa parehong paraan.
- **CSS class** -- opsyonal na mga pangalan ng class na pinaghihiwalay ng espasyo para sa seksyon, na maaari mong i-istilo sa **Custom CSS** sa ilalim ng [Appearance](./appearance.md#custom-css-and-javascript).
- **Current Colors** -- ipinapakita ng sample ang kasalukuyang background at kulay ng teksto ng seksyon. Sa tab na **Suggested**, i-click ang isa sa mga kumbinasyong binuo mula sa iyong [palette](./appearance.md#color-palette); tanging mga pares na may sapat na contrast ang iniaalok, at awtomatikong pinipili ang tugmang kulay ng link. Sa tab na **Custom**, itakda ang **Background Type** -- **Color** (isang color picker, hanay ng mga grey, mga swatch ng palette mo, o isang value na tina-type sa **Background**), **Image** (**Select photo** mula sa iyong gallery), o **Youtube Video** (ilagay ang **Youtube ID**) -- at piliin ang **Heading Color**, **Text Color**, at **Link Color** mula sa mga swatch ng palette mo. Kapag may image background, i-click ang larawan para itakda ang **Focal Point** nito (ang bahaging nananatiling nakikita kapag na-crop ang larawan), at gamitin ang **Background Opacity** (0 hanggang 1) at **Overlay Color** para bahagyang kulayan ang larawan para manatiling mabasa ang teksto.
- **Visibility** -- **Hide on desktop** o **Hide on mobile**.
- **Styles** -- mga override ng border, kulay, font, taas, line height, margin, padding, at lapad para sa bawat seksyon, para sa **All**, **Desktop Only**, o **Mobile Only** (tingnan ang [Styles for One Section or Element](#styles-for-one-section-or-element)).
- **Animations** -- isang **On Show Animation** at **On Show Speed** para sa pagpasok ng seksyon sa view habang nag-i-scroll (kapareho ng mga pagpipilian para sa mga elemento; tingnan ang [Animation group](./element-reference.md#animation-group)).
- **Shape Dividers** -- isang **Top Divider** at **Bottom Divider**. Pumili ng **Shape** (**None**, **Wave**, **Waves**, **Slant**, **Curve**, **Triangle**, o **Peaks**), pagkatapos ang **Color** nito, ang **Style** nito na **Filled shape** (ang default, isang solidong banda) o **Lines** (ang gilid ng shape na iginuhit bilang manipis na linya, na may **Accent line color** para sa huling linya), ang **Height** nito sa pixels (60 bilang default), at **Flip Horizontally** para i-mirror ito.

I-click ang **Save** para ilapat ang mga pagbabago, o **Cancel** para itapon ang mga ito. May **Duplicate** din sa header ng panel (gumagawa ng kopya ng seksyon sa ibaba nito) at **Convert To**, na kumokopya sa seksyon bilang bagong [reusable section block](./blocks.md) pagkatapos mong bigyan ng pangalan ang block. Inaalis ng **Delete** ang seksyon at lahat ng nasa loob nito.

Ang seksyong isang nakalagay na [section block](./blocks.md) ay nagpapakita lamang ng listahang **Block** para sa pagpili kung aling block ang ipapakita; i-edit ang nilalaman ng block mula sa **Website > Blocks**.

### Mga Setting ng Elemento {#element-settings}

I-click ang alinmang elemento para buksan ang panel nitong **Edit Element**. Karamihan sa mga elemento ay may tatlong grupo -- **Content** (ang sarili nitong mga field), **Style** (mga override ng espasyo, laki, border, kulay, at font), at **Animation** -- kasama ang grupong **Advanced** na may kahon na **CSS class**, at ang mga switch na **Hide on desktop** at **Hide on mobile** sa itaas. I-click ang **Save** para panatilihin ang mga pagbabago. Nakalista sa [Element Reference](./element-reference.md) ang lahat ng field ng **Content** ng bawat elemento.

### Mga Istilo para sa Isang Seksyon o Elemento {#styles-for-one-section-or-element}

Para sa mas pinong kontrol, buksan ang panel na **Styles** sa mga setting ng seksyon o ang grupong **Style** sa mga setting ng elemento, at i-click ang **Add a style** sa ilalim ng **All**, **Desktop Only**, o **Mobile Only**. Pumili ng **Property** (gaya ng **Padding Top**, **Font Size**, **Background Color**, o **Text Shadow**), maglagay ng value, at i-click ang **Update**; i-click ang umiiral na istilo para baguhin ito o **Delete** para burahin. Nalalapat ang bawat istilo sa seksyon o elementong iyon lamang, kaya hindi nito maaapektuhan ang natitirang bahagi ng pahina. Nasa [Element Reference](./element-reference.md#style-group) ang buong listahan ng property.

:::tip
Kung kailangan mong maglapat ng istilo sa buong site mo -- gaya ng custom na font o pandaigdigang kulay -- gamitin ang mga setting ng [Appearance](./appearance.md) sa halip na custom CSS sa mga indibidwal na pahina.
:::

## Pag-preview ng Iyong Pahina {#previewing-your-page}

Gamitin ang mga kontrol ng preview sa toolbar para tingnan kung paano lumilitaw ang iyong pahina sa iba't ibang laki ng screen:

- **Desktop** -- Full-width na view ng browser
- **Mobile** -- Makitid na view na sukat ng telepono

Sa mga telepono, nagsasalansan nang patong-patong ang mga column sa isang row sa buong lapad, maliban kung magtatakda ka ng **Mobile Width** para sa mga ito sa mga setting ng row. Nagsasalansan din sa telepono ang teksto ng bawat episode sa ilalim ng thumbnail nito sa mga listahan ng sermon at podcast.

Para makita ang live na pahina nang eksakto gaya ng makikita ng mga bisita, bumalik sa listahan ng Pages at i-click ang path ng pahina. Magbubukas ito sa bagong browser tab.

## Pagsuri sa Accessibility {#checking-accessibility}

I-click ang icon na **Check accessibility** sa toolbar (nagpapakita ito ng bilang kapag may natuklasang isyu) para buksan ang panel na **Accessibility**, na naglilista ng mga nawawalang alt text, mababang contrast ng kulay, mga heading na wala sa ayos, at mga link na walang teksto, nakapangkat ayon sa seksyon na may button na **Show in page** para sa bawat isa. Tingnan ang [Accessibility Checker](./accessibility-checker.md) para sa bawat panuntunan at kung paano ito ayusin.

## Pag-undo ng Mga Pagbabago {#undoing-changes}

Awtomatikong sinusubaybayan ng editor ang kasaysayan ng iyong pag-e-edit. Gamitin ang mga button sa toolbar o mga keyboard shortcut para mag-navigate:

- **Undo** (Ctrl+Z / Cmd+Z) -- Ibalik ang huling aksyon mo
- **Redo** (Ctrl+Shift+Z o Ctrl+Y / Cmd+Shift+Z) -- Muling ilapat ang aksyong na-undo

Maaari ka ring tumalon sa mas naunang punto. Buksan ang menu na **More** (⋮) sa toolbar at i-click ang **View history**. Inililista ng dialog na **Edit History** ang bawat pagbabago kasama ang oras nito, at minamarkahan ang kinaroroonan mo ngayon bilang **(current)**. I-click ang isang entry (o ang button nitong **Restore to this point**) para ibalik ang pahina sa kung ano ito noong puntong iyon.

:::info
Nananatili sa kasaysayan ang mga pagbabagong ginawa pagkatapos ng punto na ibinalik mo, kaya maaari mong gamitin ang **Redo** o pumili ng mas huling entry para sumulong muli. Kapag gumawa ka ng bagong pag-edit, mapapalitan ng bago ang mga huling entry na iyon.
:::

## Pag-save at Pag-publish {#saving-and-publishing}

Agad na nase-save ang pag-galaw, pag-duplicate, at pagbura ng mga seksyon at elemento, pag-drag ng mga spacing handle, at pagdaragdag ng nilalaman; ang mga pagbabagong ginagawa mo sa loob ng isang settings panel ay nase-save kapag i-click mo ang **Save** nito. Ipinapakita ng status indicator sa toolbar ang **Saving…** habang may ginagawang pag-save, **All changes saved** (kasama kung ilang sandali na ang nakalipas) kapag nakaimbak na ang lahat, o **Couldn't save** kung pumalya ang pag-save -- sa kasong iyon, suriin ang iyong koneksyon at subukan muli ang pagbabago.

### Estado ng draft at published {#draft-and-published-state}

Maaaring magkaroon ng estadong **published** ang mga pahina, na kumokontrol kung kailan makikita ng mga bisita ang mga pagbabago mo. Ipinapakita ng toolbar ang status chip na nagpapakita ng kasalukuyang estado:

- **Live on save** -- Hindi gumagamit ng publish workflow ang pahina. Agad na nagiging live ang bawat na-save na pagbabago. Ito ang default para sa mga bagong pahina.
- **Unpublished changes** -- Na-publish na dati ang pahina, pero may mga pagbabago ka mula noong huling publish. Nakikita pa rin ng mga bisita ang dating na-publish na bersyon.
- **Published** -- Live ang pahina at tumutugma ang na-save mong nilalaman sa nakikita ng mga bisita.

Para i-publish ang mga pagbabago mo, i-click ang button na **Publish** sa toolbar. Agad na nagiging live ang pahina.

Para bumalik sa huling na-publish na bersyon nang hindi naaapektuhan ang nakikita ng mga bisita, buksan ang overflow menu (⋮) at i-click ang **Discard unpublished changes**.

Para ihinto ang paggamit ng publish workflow, buksan ang overflow menu at i-click ang **Turn off publishing**. Pagkatapos nito, agad nang nagiging live ang mga pag-edit.

:::tip
Gamitin ang draft/publish workflow kapag gusto mong ihanda ang isang pahina -- halimbawa, para sa paparating na event -- at gawin lamang itong live sa tamang sandali. Buuin at i-preview ang pahina, pagkatapos i-click ang Publish kapag handa ka na.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Element Reference](./element-reference.md) -- Bawat elemento at bawat setting nito
- [Accessibility Checker](./accessibility-checker.md) -- Ano ang sinusuri ng editor at paano ayusin ang bawat isyu
- [Reusable Blocks](./blocks.md) -- Gumawa ng nilalaman nang isang beses at ilagay ito sa maraming pahina
- [Managing Pages](./managing-pages.md) -- Gumawa ng mga pahina, magtakda ng URL, at mamahala ng navigation ng site
- [Appearance](./appearance.md) -- Itakda ang mga pandaigdigang kulay, font, at branding ng site
- [Files](./files.md) -- Mag-upload ng mga larawan at dokumento na gagamitin sa editor
- [Creating Forms](../forms/creating-forms.md) -- Gumawa ng mga form na maaari mong i-embed sa mga pahina
