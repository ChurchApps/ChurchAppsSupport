---
title: "Stream Settings"
description: "Piliin ang mga Content Tab na lumalabas sa tabi ng iyong live stream sa B1 Admin: ang built-in na Chat at Prayer tab at mga External URL tab, kasama ang mga icon, pagkakasunod-sunod, at pagbura."
---

# Stream Settings

<div class="article-intro">

Kinokontrol ng pahinang Stream Settings ang mga **Content Tab** na lumalabas sa tabi ng video sa live stream page ng iyong simbahan. Gamitin ito para i-on ang built-in na tab na **Chat** at **Prayer**, at magdagdag ng mga tab na **External URL** na nagtuturo sa mga manonood sa bulletin, sermon notes, giving page, o anumang ibang link. Lumalabas ang mga tab sa mga manonood ayon sa pagkakasunod-sunod na itinakda mo rito.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na **Edit Services** sa seksyong **Content** ng iyong role. Tingnan ang [Roles & Permissions](../settings/roles-permissions.md) kung wala kang access.
- Ihanda ang mga web address para sa anumang link na gusto mong ipakita sa tabi ng stream.

</div>

## Pagbubukas ng Stream Settings

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), palawakin ang **Sermons**, at i-click ang **Settings**. Maaari ka ring direktang pumunta sa **/sermons/settings**.
2. Ang pahina ay may titulong **Stream Settings** ("Choose the tabs shown beside your live stream") at naglalaman ng isang kahon, ang **Content Tabs**, na naglilista ng iyong mga tab ayon sa pagkakasunod-sunod na nakikita ng mga manonood. Ipinapakita ng bawat row ang icon at **Tab Text** ng tab; ang pangalan ng External URL tab ay isang link na nagbubukas ng address nito sa bagong browser tab para ma-check mo ito.
3. I-hover ang isang row para lumabas ang mga button nitong **Move up**, **Move down**, at **Edit**.

Kung wala ka pang naidagdag na tab, walang laman ang listahan at ang stream page ay nagpapakita lamang ng video at mga oras ng serbisyo.

## Mga Uri ng Tab

Bawat tab ay may **Link Type**:

- **External URL** -- Nagbubukas ng web address na iyong ilalagay. Ipinapaliwanag ng dialog na "External URL will open in a new tab", kaya nananatiling bukas ang stream habang tinitingnan ng mga manonood ang link. Ito ang default para sa bagong tab.
- **Chat** -- Ang built-in na live chat. Nagbubukas at nagsasara ang chat sa paligid ng bawat serbisyo ayon sa mga setting na **Enable Chat - Minutes Before** at **Enable Chat - Minutes After** ng serbisyo sa [Live Stream Times](./live-streaming.md#configuring-chat-and-video-settings). Ang mga host na may permiso na **Host Chat** ay nakakakuha rin ng pribadong tab na **Host Chat**; tingnan ang [Pagdaragdag ng Streaming Hosts](./live-streaming.md#adding-streaming-hosts).
- **Prayer** -- Ang built-in na feature ng prayer request.

Hindi kailangan ng URL ng mga Chat at Prayer tab; anumang address na na-type para sa mga ito ay nabubura kapag nag-save ka.

## Pagdaragdag ng Tab

1. Sa kahon na **Content Tabs**, i-click ang **Add**. Magbubukas ang dialog na **Create New Tab** ("Configure streaming sidebar tab settings").
2. Sa ilalim ng **Tab Display**, i-type ang label na makikita ng mga manonood sa **Tab Text** (halimbawa, "Bulletin" o "Chat"). I-click ang kahon ng **Icon** para buksan ang icon picker at pumili ng icon; ang bagong tab ay nagsisimula sa link icon.
3. Sa ilalim ng **Link Configuration**, piliin ang **Link Type**: **External URL**, **Chat**, o **Prayer**.
4. Para sa **External URL** na tab, ilagay ang buong address (gaya ng `https://example.com`) sa kahon na **External URL** na lalabas.
5. I-click ang **Save Tab**. Magiging **Saving...** ang button habang sine-save ang tab, pagkatapos magsasara ang dialog at lalabas ang bagong tab sa dulo ng listahan.

Kapag blangko ang **Tab Text**, magpapakita ang dialog ng "Please enter valid text"; ang External URL tab na walang address ay magpapakita ng "Enter a valid URL". I-click ang **Cancel** (o ang close button sa kanang sulok) para umalis nang hindi nagse-save.

:::tip
Bigyan ang bawat tab ng maikli at malinaw na label. Limitado ang espasyo ng stream sidebar sa makikitid na screen, kaya pinakamainam ang isa o dalawang salita ("Notes", "Give", "Chat").
:::

## Pag-edit ng Tab

1. I-hover ang tab at i-click ang **Edit** (ang lapis). Bubukas ang dialog na **Edit Tab** na may kasalukuyang settings ng tab.
2. Palitan ang **Tab Text**, **Icon**, **Link Type**, o **External URL** kung kailangan.
3. I-click ang **Save Tab**.

## Pagsasaayos ng Pagkakasunod-sunod ng mga Tab

Ipinapakita sa mga manonood ang mga tab ayon sa pagkakasunod-sunod ng listahan. I-hover ang isang tab at i-click ang **Move up** o **Move down** para baguhin ang posisyon nito. Agad na nai-save ang bagong pagkakasunod-sunod; walang hiwalay na Save button. Walang **Move up** arrow ang unang tab at walang **Move down** arrow ang huling tab.

## Pagbura ng Tab

1. I-hover ang tab at i-click ang **Edit**.
2. I-click ang **Delete** sa ibabang kaliwa ng dialog. Itatanong ng window na **Delete Tab** ang "Are you sure you want to delete this tab? This action cannot be undone."
3. I-click ang **Delete** para kumpirmahin (ang button ay magiging **Deleting...** habang ginagawa ito), o ang **Cancel** para itago ang tab.

:::info
Ang pagbura ng Chat o Prayer tab ay inaalis lamang ito sa sidebar; hindi nito binubura ang kasaysayan ng chat o binabago ang mga setting ng chat ng anumang serbisyo. Maaari mong idagdag ulit ang tab anumang oras.
:::

## Pagsuri ng Resulta

Buksan ang **Live Stream Times** at i-click ang **View Your Stream** para buksan ang iyong pampublikong stream page (`https://yourchurch.b1.church/stream`) sa bagong browser tab. Lumalabas ang iyong mga tab sa tabi ng player ayon sa pagkakasunod-sunod na itinakda mo. Inililista ng screen na **Stream** ng member app ang parehong mga tab sa ilalim ng player. Tingnan ang [Live Streaming (Members)](../../b1-church/content/live-streaming.md) para sa nakikita ng mga manonood.

## Mga Kaugnay na Artikulo

- [Live Streaming](./live-streaming.md) -- Mag-iskedyul ng mga serbisyo at itakda ang oras ng chat at maagang simula
- [Managing Sermons](./managing-sermons.md) -- Idagdag ang mga sermon at permanenteng live URL na ipe-play ng iyong mga serbisyo
- [Appearance](../website/appearance.md) -- Ang mga kulay at logo na ginagamit ng iyong stream page
- [Roles & Permissions](../settings/roles-permissions.md) -- Magbigay ng **Edit Services** at **Host Chat**
