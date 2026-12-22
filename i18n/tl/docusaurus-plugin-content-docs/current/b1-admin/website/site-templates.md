---
title: "Mga Site Template at AI Page"
description: "Bumuo nang mabilis ng website ng simbahan sa B1: gumawa ng hanay ng mga pahina mula sa site template, o ilarawan ang isang pahina at hayaang gumuhit ng mga seksyon nito ang AI para mai-edit mo."
---

# Mga Site Template at AI Page

<div class="article-intro">

Hindi mo kailangang simulan ang bawat pahina mula sa blangkong seksyon. Ang **site template** ay gumagawa ng buong panimulang site -- ilang pahina na may nakahandang mga seksyon at magkatugmang link sa navigation -- sa isang hakbang lamang. Ang uri ng pahinang **AI** ay gumuguhit ng isang pahina mula sa maikling paglalarawan ng gusto mo, gamit ang alam na ng B1 tungkol sa iyong simbahan. Pareho silang nagbibigay ng normal na pahina na tatapusin mo sa [page editor](./page-editor.md).

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng pahintulot na **Edit Content** (content.edit)
- Punan ang pangalan at address ng iyong simbahan sa ilalim ng [Church Settings](../settings/church-settings.md) -- ginagamit ito ng mga template at ng AI sa mga pahinang ginagawa nila
- Kung may higit sa isang website ang iyong simbahan, piliin muna ang tamang site sa site switcher; sa napiling site ginagawa ang mga pahina

</div>

## Pagsisimula mula sa Site Template {#site-templates}

1. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), i-expand ang **Website**, at i-click ang **Pages**.
2. I-click ang **Start From a Template** (sa tabi ng **Add Page**). Inililista ng dialog na **Start From a Template** ang bawat template na may maliit na preview ng home page nito sa mga kulay ng template, isang linyang paglalarawan, at kung ilang pahina ang gagawin nito.
3. I-click ang isang template para buksan ang detalye nito. I-click ang button ng isang pahina (**Home**, **About Us**, at iba pa) para i-preview ang pahinang iyon, at i-click ang **Desktop** o **Phone** para makita kung paano ito itsura sa malapad na screen o kung paano nagsasalansan ang mga column nito sa telepono. Nakasulat sa tabi ng mga button na iyon ang heading at body font ng template. Gumagamit ang preview ng sample content (*Preview uses sample content. Review times, address, events and photos before sharing your pages.*), at kung may naka-save nang color palette ang iyong site, lalabas ang tala na *Your current site colors and fonts will be kept.* Ang pahinang mayroon ka na sa parehong path (halimbawa ang umiiral na `/about`) ay mamarkahang **Already exists** at lalabas ang tala na *Pages you already have are left untouched.* Sa ilalim ng mga preview, nakasulat ang *These links will be added to your navigation menu.* kasunod ng mga navigation link na bago para sa iyong site.
4. Para sa isa sa anim na [website collection](#website-collections), maaari mo ring piliin ang **Events calendar** bago gawin ang site (tingnan sa ibaba).
5. I-click ang **Create Site**. Ipinapakita ng dialog ang **Creating Home...**, **Creating About Us...**, at iba pa habang ginagawa ito; i-click ang **Back** para pumili ng ibang template o **Cancel** para umalis nang walang nagagawa.
6. Kapag natapos na, bubukas ang unang pahinang nagawa sa preview screen nito. I-click ang **Edit Content** para simulang palitan ang placeholder na teksto at mga larawan.

### Ano ang Ginagawa ng Bawat Template

Ang unang anim na template ay ang mga website collection na inilarawan sa ibaba. Ginagawa ng iba ang kanilang mga pahina mula sa parehong library ng [section templates](./page-editor.md#adding-a-section) (hero, welcome, service times, find us, meet the team, at iba pa), na nakaayos nang magkakaiba at may ibang color scheme. Ang mga navigation link na may markang "link only" ay tumuturo sa mga built-in na pahina ng B1 at hindi lumilikha ng sariling pahina.

| Template | Paglalarawan | Mga pahinang nagawa | Mga navigation link |
|---|---|---|---|
| **Harbor** | Sea glass at malalim na teal, na may mga detalye ng Linggo para sa mga unang beses na bisita. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Hearth** | Mainit na luwad at cream para sa simbahang nakasentro sa sama-samang pagkain. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Grove** | Mga luntiang dahon at bilugang card para sa mga family ministry. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Signal** | Ilaw ng konsiyerto at matapang na type para sa homepage na nakatuon sa mensahe. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Commons** | Cobalt at dilaw na sikat ng araw para sa paglilingkod sa komunidad na hands-on. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Chapel** | Stained glass, olive na tono, at tahimik na serif type para sa mapagnilay-nilay na pagsamba. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Classic** | Tradisyonal na serif na type at malalim na navy na palette. | Home, About Us, Plan Your Visit | Home, About, Visit, Sermons (link only), Give (link only) |
| **Simple** | Malinis, walang kalat na mga pahinang mabilis mag-load. | Home, About Us | Home, About, Give (link only) |
| **Modern** | Bilugang card at maliwanag na indigo na palette. | Home, About Us, Connect | Home, About, Connect, Sermons (link only), Give (link only) |
| **Visitor Focused** | Itinayo sa paghahanda ng unang pagbisita. | Home, Plan Your Visit, About Us | Home, Visit, About, Sermons (link only), Give (link only) |
| **Community** | Mainit at berde, na ang mga grupo ang nasa harapan. | Home, Connect, About Us, Plan Your Visit | Home, Connect, About, Visit, Give (link only) |
| **Media First** | Matapang at madilim, itinayo sa paligid ng mga sermon at streaming. | Home, About Us | Home, About, Sermons, Live, Give (lahat ng tatlo ay link only) |
| **Heritage** | Maiinit na neutral at klasikong type para sa isang matatag nang simbahan. | Home, About Us | Home, About, Sermons (link only), Give (link only) |

Ginagawa ang mga pahina sa `/`, `/about`, `/visit`, `/connect`, `/gather` (Events), at `/messages` (ang pahina ng Messages ng mga collection, na itinuturo ng link nilang **Sermons**). Ang mga link-only na entry ay tumuturo sa `/sermons`, `/donate`, at `/stream`, na ginagawa ng B1 mula sa iyong [sermon library](../sermons/managing-sermons.md), [online giving](../donations/online-giving-setup.md), at [live stream](../sermons/live-streaming.md).

### Website collections {#website-collections}

Bawat isa sa **Harbor**, **Hearth**, **Grove**, **Signal**, **Commons**, at **Chapel** ay may sariling layout, type, litrato, at pagtrato sa telepono, at bawat isa ay bumubuo ng parehong limang pahina: Home, Plan Your Visit, Connect, Events, at Messages. Bawat seksyon ay karaniwang seksyon na maaari mong i-edit sa page editor.

- Ang pahina ng Messages (at ang message section sa mga home page ng Harbor, Hearth, Signal, at Chapel) ay nagpapakita ng sarili mong [mga sermon](../sermons/managing-sermons.md), at ang pahina ng Connect ay naglilista ng iyong [mga grupo](../groups/creating-groups.md) na may paghahanap at mga kategorya.
- Ang pahina ng Events at ang mga event section ay nagsisimula sa mga halimbawang event na maaari mong i-edit. Kung may [curated calendars](../calendars/curated-calendar.md) ang iyong simbahan, pumili ng isa sa menu na **Events calendar** (ang default ay **Editable examples**), at ang mga section na iyon sa mga bagong pahina ay magpapakita sa halip ng mga paparating na event ng kalendaryong iyon.
- Ang mga litrato ng bawat collection ay mga AI-generated na ilustrasyon ng isang kathang-isip na kongregasyon. Palitan ang mga ito ng sarili mong litrato bago mo ibahagi ang iyong site. Makikita rin ang mga ito sa tab na **Stock Photos** kapag pumipili ka ng larawan (tingnan ang [Element Reference](./element-reference.md)).
- Idinadagdag ang natatanging istilo ng isang collection sa **Custom CSS** sa ilalim ng [Appearance](./appearance.md#custom-css-and-javascript) kapag gumagawa ito ng mga pahina. Nananatili ang umiiral mong custom CSS, at ang istilo ay nalalapat lamang sa mga pahinang ginawa mula sa collection na iyon. Dahil ipinapakita ng preview ang sariling palette at font ng collection, pinakamalapit ang tugma kung magsisimula ka sa site na walang naka-save na kulay.

:::info
Ang template ay naglalapat ng mga kulay at font nito lamang sa site na hindi pa kailanman nakapag-save ng color palette. Kapag na-save mo na ang sarili mong palette sa ilalim ng [Appearance](./appearance.md), hindi nito gagalawin ang iyong mga kulay at font kahit i-apply mo ang template. Hindi kailanman pinapalitan ng mga template ang mga pahinang mayroon ka na, at nilalaktawan ang isang navigation link kapag mayroon ka nang isa na may parehong path o parehong teksto.
:::

:::tip
Panimulang punto lamang ang mga template, hindi kandado. Pagkatapos i-apply ang isa, maaari kang magdagdag, mag-alis, at mag-ayos muli ng mga seksyon, [ilipat ang seksyon sa ibang layout](./page-editor.md#switching-a-sections-layout), at baguhin ang bawat kulay at font.
:::

## Pagbuo ng Pahina gamit ang AI {#ai}

Ang uri ng pahinang **AI** ay sumusulat ng unang draft ng isang pahina -- ang mga seksyon, heading, teksto, at larawan nito -- mula sa paglalarawang iti-type mo.

1. Sa screen na **Pages**, i-click ang **Add Page**.
2. Sa ilalim ng **Page Type**, i-click ang **AI**.
3. Ilagay ang **Page Title**. Ang path ng pahina ay ginagawa mula sa pamagat, gaya ng alinmang pahina.
4. Sa kahon ng paglalarawan, ilarawan ang pahinang gusto mo. Ganito ang prompt: *Describe the page you want. Real details (dates, times, names, who it is for) make it better. Anything you leave out will be filled in with a reasonable guess for you to edit.* Dapat hindi bababa sa 10 karakter ang paglalarawan. Nag-aalok ang dialog ng tatlong halimbawa:
   - *Create a welcoming homepage with our church name, mission statement, service times, and a donation button*
   - *Build a ministries page showing our youth group, worship team, and community outreach with photos*
   - *Make a contact page with a map to our location, phone number, email form, and social media links*
5. I-click ang **Save**. Dadaan ang progress bar sa **Gathering church information...**, **Planning your page structure...**, **Generating 5 sections...** (kasama ang bilang ng planong seksyon), **Creating page sections and elements...**, at **Opening your new page...** habang pinaplano at sinusulat ang pahina.
6. Bubukas ang bagong pahina sa preview screen nito. I-click ang **Edit Content** para suriin ang bawat seksyon, itama ang anumang hinulaan ng AI, at palitan ang stock na larawan ng sarili mo.

### Ano ang Ginagamit ng AI

Kasama ng iyong paglalarawan, binibigyan ang generator ng pangalan at address ng iyong simbahan, ang color palette ng iyong site, ang iyong service times at mga grupo kung naka-set up na ang mga ito, at kung dapat maghanap ng larawan. Pinaplano muna nito ang layout ng pahina, pagkatapos ay sinusulat ang bawat seksyon, at pinupunan ang mga puwang na hindi nito alam (pangalan ng pastor, petsa) ng makatwirang placeholder na dapat mong suriin at i-edit.

Kung wala pang pahina ang iyong site kapag bumuo ka ng isa, pipili rin ang AI ng panimulang palette at pares ng font para sa site at ise-save ang mga ito sa ilalim ng [Appearance](./appearance.md). Pinapanatili ng site na may mga pahina na nang itsura nito.

### Kapag Pumalya ang Paggawa

Ipinapakita ng dialog ang problema sa itaas ng kahon ng paglalarawan -- halimbawa *Please provide a detailed description (at least 10 characters).*, *Failed to generate page outline*, o *All sections failed to generate. Please try again.* Walang nagagawa kapag pumalya ang paggawa; ayusin ang paglalarawan at i-click muli ang **Save**.

:::warning
Basahin nang maingat ang pahinang isinulat ng AI bago mo ito i-publish. Isinusulat ito para magmukhang tapos na, kaya ang hinulaang detalye (oras, pangalan, numero ng telepono) ay maaaring magmukhang tama kahit mali. Gamitin ang **Page Settings** para magdagdag ng [meta description](./managing-pages.md#page-settings) kapag tapos na ang nilalaman.
:::

## Mga Kaugnay na Artikulo

- [Pamamahala ng mga Pahina](./managing-pages.md) -- Mga setting ng pahina, navigation, at ang iba pang uri ng pahina
- [Paggamit ng Page Editor](./page-editor.md) -- Tapusin ang mga pahinang ginawa ng template o AI
- [Appearance](./appearance.md) -- Baguhin ang mga kulay at font na itinakda ng template
- [Element Reference](./element-reference.md) -- Mga setting ng bawat elementong nasa mga nagawang seksyon
