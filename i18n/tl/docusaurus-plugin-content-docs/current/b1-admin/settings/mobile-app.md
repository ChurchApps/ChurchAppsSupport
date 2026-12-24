---
title: "Mga Setting ng Mobile App"
description: "I-configure ang mga navigation tab, Home screen tile, sign-in prompt, mga tagubilin sa event request, kulay ng app, push notification, at privacy setting ng member directory para sa member app ng B1.church sa B1 Admin."
---

# Mga Setting ng Mobile App

<div class="article-intro">

Hinahayaan ka ng Mobile App Settings page na i-configure ang mga navigation tab na lumalabas sa **B1.church mobile experience (PWA)** para sa mga miyembro ng iyong simbahan. Ikaw ang nagkokontrol kung aling mga tab ang nakikita, kung saan sila nagli-link, at kung paano ipinapakita ang mga ito.

</div>

## Video ng Pagsasanay

<YouTube id="7x2CQG_pH6o" title="Customizing Your Church's Member App in B1" next="Connecting Integrations in B1" nextUrl="/docs/b1-admin/integrations" />

:::info
Lumalabas sa B1 App ang mga tab na naka-configure dito, na maaaring [i-install ng mga miyembro bilang Progressive Web App (PWA)](../../b1-church/getting-started/installing-pwa.md). Ibahagi sa mga miyembro ang install page ng iyong simbahan -- `https://yourchurchname.b1.church/mobile/install` -- sa pamamagitan nito, may gabay sila sa pag-install ng app sa kanilang device, nang hindi kailangan ng App Store o Google Play download. Ibinibigay ng **Install link** box sa itaas ng Member portal page ang link na ito at QR code (tingnan ang [Pagbabahagi ng Install Link](#sharing-the-install-link)).
:::

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan ng **Navigation** at **Push Notifications** ang permission na **Edit Content**; kailangan ng **App Theme**, **Member portal**, at **B1 CheckIn** ang **Edit Church Settings**; kailangan ng **Labels** ang **Edit Attendance**. Tingnan ang [Roles & Permissions](./roles-permissions.md) kung wala kang access.
- I-configure muna ang iyong [Church Settings](./church-settings.md), kasama ang pangalan ng simbahan at branding

</div>

## Pag-access sa Navigation Settings

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas) at i-expand ang **Mobile**.
2. I-click ang **Navigation** (`/mobile/navigation`). Kailangan mo ng permission na **Edit Content** para makita ito. Kapag binuksan ang `/mobile` nang mag-isa, dito ka dadalhin kung mayroon kang permission na iyon, at sa **App Theme** naman kung wala.
3. Ipinapakita ng listahan na **App Tabs** ang kasalukuyang mga tab mo ayon sa pagkakasunod-sunod. Bawat row ay nagpapakita ng icon o larawan ng tab, ang pangalan nito, badge na nagpapakita ng visibility, at kung saan ito bumubukas: ang address para sa **External URL** tab, ang uri para sa ibang tab, o **Folder · 3 tabs** (ang bilang ng tab na nasa loob) para sa folder. Naka-indent sa ilalim ng folder ang mga tab sa loob nito. Ipinapaalala ng note sa itaas ng listahan na ang unang tatlong tab ay lumalabas sa tab bar ng telepono at ang iba ay nasa ilalim ng **More**.

Nasa Mobile menu rin ang **App Theme**, **Member portal**, **B1 CheckIn**, **Labels**, at **Push Notifications**. Tinatalakay sa ibaba ang App Theme at Member portal; tingnan ang [Push Notifications](#push-notifications) para sa pag-iskedyul ng notification. Nasa **B1 CheckIn** ang mga setting ng kiosk: QR guest registration, ang [check-in announcement](../attendance/check-in.md#check-in-announcement) na nakikita ng mga pamilya bago pumili kung sino ang ica-check in, at ang kiosk theme. Tingnan ang [Check-In](../attendance/check-in.md).

## Pagdaragdag ng Bagong Tab {#adding-a-new-tab}

1. I-click ang **Add Tab** button sa itaas ng page.
2. Punan ang mga detalye ng tab:
   - **Tab Name** -- Ang label na lalabas sa tab (halimbawa, "Sermons" o "Give").
   - **Icon** -- I-click ang icon button sa dulo ng **Tab Name** box (may label na **Change**) para buksan ang icon picker at pumili ng icon. Ang bagong tab ay nagsisimula sa link icon; pumili ng iba kung gusto mo.
   - **Image** -- I-click ang **Select Image** (o **Change Image**) para bigyan ang tab ng larawan. Kinukropa sa 16:9 ang larawan kapag pinili mo ito at sine-save sa hanggang 1280 × 720 pixels, kaya magsimula sa larawang kahit ganoon kalaki, at panatilihing malayo sa gilid ang mga salita at logo. Ang mga tab na may larawan ay lumalabas bilang photo tile sa Home screen ng app -- tingnan ang [Home Screen Tiles](#home-screen-tiles). Para alisin ang larawan, i-click ang **Remove Image** at i-save; ang tab ay magiging plain tab na, hindi na Home tile.
   - **Tab Type** -- **Bible**, **Live Stream**, **Verse of the Day**, **Sermons**, **Check-in**, **Donation**, **Member Directory**, **My Groups**, **Volunteer Opportunities**, **Serving Plans**, **Songs**, **Registrations**, **Requests**, **External URL**, **Internal Page**, o **Folder**. Ang **Songs** ay nagbubukas ng hahanapin na listahan ng bawat kanta sa iyong library (mula sa **Serving > Songs**); kapag tinap ang isang key, makikita ang lyrics at chords, files at audio, ang parehong view na bumubukas sa isang plan (tingnan ang [Song Library](/docs/b1-church/plans/songs) para sa nakikita ng mga miyembro). Ang **Registrations** ay nagbubukas ng event registrations ng miyembro; ang **Requests** ay nagbubukas ng My Requests, kung saan maaaring mag-request ng event ang miyembro at makita ang status ng mga nakaraang request. Itakda ang Visibility sa Logged-in Users o Members & Staff para sa mga ito, dahil kailangan nila ng naka-sign in na miyembro. Para sa **Songs**, pumili ng Serving Team Members o Specific Groups (gaya ng iyong worship team) para limitahan kung sino ang makakakita ng song library.
   - **URL** -- Ipinapakita para sa **External URL** tabs: ang web address na binubuksan ng tab.
   - **Page** -- Ipinapakita para sa **Internal Page** tabs: pumili ng isa sa mga page ng iyong website.
   - **Short navigation label (optional)** -- Mas maikling pangalan para sa tab bar ng telepono at header ng computer, hanggang 24 na karakter, para sa mahabang **Tab Name** na mapuputol (halimbawa, "Groups" para sa "My Small Groups"). Ipinapakita ng kahon ang preview sa lapad ng isang tab sa telepono. Ang pahinang **More** ng app, at ang mga screen reader, ay gumagamit pa rin ng buong **Tab Name**. Lumilitaw ito para sa mga built-in na uri ng tab at folder, pero hindi para sa mga tab na **External URL**, **Internal Page**, o **Verse of the Day**, o para sa mga tab sa loob ng folder.
   - **Parent tab** -- Ilagay ang tab sa loob ng **Folder** tab, o iwan sa **None (top level)**. Tingnan ang [Saan Lumalabas ang mga Tab na Ito](#where-these-tabs-appear).
   - **Visibility** -- Sino ang makakakita sa tab na ito: **Everyone (including anonymous)**, **Logged-in Users**, **Members & Staff**, **Staff Only**, **Serving Team Members**, o **Specific Groups...** (saka i-check ang mga grupo sa ilalim ng **Select Groups:**). Para sa **Member Directory** tab, ang setting na ito ay kumokontrol lamang kung sino ang makakakita ng tab mismo; kung sino ang makakabukas ng directory ay itinatakda ng **Show in Directory** sa Member portal page (tingnan ang [Member Directory & Messaging Settings](#member-directory--messaging-settings)).
3. I-click ang **Save Tab** para idagdag ang tab sa iyong app (ang button ay magbabasang **Saving...** habang gumagana), o **Cancel** para itapon. Ang tab na ililipat papasok o palabas ng folder ay mapupunta sa dulo ng bagong listahan nito.

## Pag-e-edit ng Umiiral na Tab

1. I-click ang edit (pencil) icon sa isang tab sa listahan na **App Tabs**.
2. I-update ang pangalan, icon, larawan, uri, o visibility settings ng tab.
3. I-click ang **Save Tab** para ilapat ang mga pagbabago. Para alisin ang tab, i-click ang **Delete Tab** sa ibaba ng form at kumpirmahin. Ang pagbura ng folder, o pagpalit ng **Tab Type** ng folder sa iba, ay ibabalik ang mga tab nito sa top level.

## Pag-aayos ng Pagkakasunod ng mga Tab

Maaari mong baguhin ang pagkakasunod ng mga tab sa mobile app. Gamitin ang **Move Up** at **Move Down** arrows sa bawat tab para ayusin ang mga ito. Ang mga tab sa loob ng folder ay gumagalaw sa loob ng folder na iyon. Ang pagkakasunod na nakikita sa page na ito ay kapareho ng makikita ng iyong mga miyembro sa app.

:::info
May ilang tab na maaaring lumitaw nang kusa kapag may natugunan na kondisyon -- halimbawa, maaaring lumitaw ang Live Stream tab kapag aktibo ang stream. Ang mga tab na manwal mong idinagdag ay nagbibigay ng ganap na kontrol sa kung ano ang palaging nakikita ng iyong mga miyembro.
:::

:::tip
Panatilihing mapapamahalaan ang bilang ng tab. Tatlo hanggang limang tab ang gumagana para sa karamihan ng simbahan. Ang sobrang daming tab ay maaaring makalito sa mga miyembro sa pag-navigate.
:::

## App Theme {#app-theme}

Itinatakda ng **Mobile > App Theme** (`/mobile/theme`) ang mga kulay na ginagamit ng B1 app, ng member portal, at ng check-in kiosk. Kailangan mo ng permission na **Edit Church Settings**.

1. I-expand ang **Light Mode** o **Dark Mode**.
2. Para sa bawat kulay -- **Background**, **Surface**, **Primary**, **Primary Contrast** (text sa mga button at header na may primary na kulay), **Secondary**, at **Text Color** -- i-click ang swatch para pumili ng kulay, o i-type ito sa kahong **Hex**. Ipinapakita ng **Preview** sa ibaba ang header, card na may secondary text, button sa tabi ng isang **Disabled**, at **Selected tab** gaya ng itsura nito sa tab bar ng app. Kapag mahirap basahin ang isang kulay laban sa background nito (mas mababa sa 4.5 to 1 na contrast ratio), may tala sa itaas ng preview na tumutukoy dito, halimbawa *Adjust Text Color or its background to reach a text contrast ratio of 4.5 to 1.* Awtomatikong gumagamit din ang app mismo ng mas nababasang kulay (puti, itim, o mas madilim o mas magaan na shade) sa bawat lugar kung saan magiging sobrang hirap basahin ang naka-save na kulay sa background nito.
3. I-click ang **Save**.

I-click ang **Reset to Defaults** para ibalik ang karaniwang mga kulay sa form, saka i-click ang **Save** para panatilihin ang mga ito. Ginagamit din ng sariling **Custom** theme ng B1 Admin ang **Primary** na kulay ng light mode -- tingnan ang [Managing Your Profile](../profile/managing-profile.md). Palaging ginagamit ng B1 Checkin kiosk ang mga kulay ng **Light Mode** -- tingnan ang [Kiosk Display](../../b1-checkin/getting-started/kiosk-display.md#colors).

Para i-style ang member app nang higit pa sa mga kulay na ito, buksan ang **App CSS**, i-type ang iyong CSS, at i-click ang **Save**. Para lamang ito sa loob ng member app, hindi sa iyong website o sa check-in kiosk. Hindi nalalapat sa app ang **Custom CSS** ng iyong website (sa ilalim ng **Website > Appearance**), kaya dito dapat ilagay ang mga istilo ng app. Simulan ang bawat rule sa `.mobileAppRoot` (halimbawa, `.mobileAppRoot h1 { font-family: Georgia, serif; }`). Para tanggalin ito, burahin ang laman ng kahon at i-click ang **Save**. Hindi ito nabubura ng **Reset to Defaults**.

Para magpatakbo ng sarili mong script sa member app, i-expand ang **App JavaScript**. Hangga't hindi mo pa binabago at sine-save ang kahon na ito, ipinapakita nito ang **Custom HTML** ng iyong website (sa ilalim ng **Website > Appearance**), at patuloy itong pinapatakbo ng app gaya ng dati. Kapag binago mo ang kahon at na-click ang **Save**, tanging ang nasa kahong ito lamang ang pinapatakbo ng app at hindi na ang Custom HTML ng website, kaya maaaring magkaiba ang dalawa. Gamitin ang parehong format ng Custom HTML, na may code sa loob ng `<script>` tags. Tumatakbo lamang ito sa loob ng member app, hindi sa iyong website. Kapag walang laman ang kahon at na-save, walang script na tatakbo sa app. Maaaring magbago ang mga script na nagbabago ng mga screen ng app depende sa pagkakabuo ng mga screen na iyon, na maaaring magbago habang gumaganda ang app, kaya isulat ang mga ito para walang gawin kapag nawawala ang isang element.

## Pagbabahagi ng Install Link {#sharing-the-install-link}

Ang **Member portal** page (`/mobile/b1-mobile`) ay nagbubukas na may **Install link** box na naglalaman ng install page link ng iyong simbahan. Binubuksan ito ng mga miyembro sa kanilang telepono para makuha ang app.

1. Sa Jump menu, i-expand ang **Mobile** at i-click ang **Member portal**.
2. Sa **Install link** box sa itaas, i-click ang link para buksan mo mismo ang install page, o i-click ang **Copy** para kopyahin ito (saglit na magbabasang **Copied** ang button) at i-paste sa email, text, o social media post.
3. I-click ang **QR Code** para ipakita ang QR code ng link. I-click ang **Download PNG** para i-save ito bilang larawan, o i-click ang copy icon sa ilalim ng code para kopyahin ang link. I-click ang **Close** kapag tapos ka na.

Sinumang mag-scan ng code ay mapupunta sa install page ng app ng iyong simbahan.

:::tip
Ilagay ang QR code sa iyong bulletin o sa slide bago o pagkatapos ng serbisyo para agad na mai-install ng mga tao ang app.
:::

## Member Directory & Messaging Settings {#member-directory--messaging-settings}

Ang **Member portal** item sa parehong Mobile section (`/mobile/b1-mobile`, may titulong **Portal settings**) ay naglalaman ng mga setting na namamahala sa member directory at pribadong messaging sa karanasan ng B1.church. Kailangan mo ng permission na **Edit Church Settings**. Kapag binago mo ang alinman sa mga setting sa ibaba, i-click ang **Save** sa ilalim ng page:

- **Directory Approval Group** -- Ang grupong nagre-review ng mga update sa member directory, at ng [mga request sa pagbura ng account](../profile/account-deletion.md), bago magkabisa ang mga ito.
- **Show in Directory** -- Sino ang makakabukas ng member directory at sino ang nakalista rito: **Admins Only**, **Members and Above** (ang default), **Regular Attendees and Above**, o **Visitors and Above**. Ang mga taong mas mababa ang membership status sa antas na pipiliin mo ay hindi makakakita ng directory at hindi nakalista rito. Isinasara ng **Admins Only** ang directory para sa lahat maliban sa staff na may permission na People &gt; View (hindi sapat ang Staff membership status lamang), na palaging makakabukas ng directory at makakakita ng lahat, anuman ang itakda rito. Hindi kailanman kasama ang mga Guest, dahil ang sinumang nagpa-register sa online ay nagsisimula bilang guest.
- **Directory Opens To** -- Kung ang directory ay unang naglilista ng **People** (ang default) o **Households**. Maaaring magpalipat-lipat ang mga miyembro sa pagitan ng dalawa.
- **Visibility Preference** -- Itinatakda ang default ng buong simbahan para sa mga miyembrong hindi pa pumipili ng sarili nilang setting. Ang **Address**, **Phone Number**, at **Email** ay may kani-kaniyang dropdown (lahat ay nagsisimula sa **Members**), na may parehong limang antas na magagamit saanman itinatakda ang visibility:
  - **Everyone** -- nakikita ng sinuman, kasama ang mga anonymous na bisita
  - **Members** -- nakikita lamang ng mga taong may Member o Staff record
  - **Groups Only** -- nakikita lamang ng mga taong nagbabahagi ng grupo sa taong ito, at ng staff
  - **My Group Leaders and Staff** -- nakikita lamang ng mga lider ng grupong kinabibilangan ng taong ito, at ng staff
  - **Staff Only** -- nakikita lamang ng staff (sinumang may membership status na Staff, o may permission na People &gt; View), at ng mismong tao

  Ang "Staff" sa mga antas na ito ay sinumang may membership status na Staff o may permission na People &gt; View. Agad na nagkakabisa ang mga pagbabago sa grupo: ang taong sumali sa grupo, o ginawang lider ng grupo, ay makakakita ng katugmang **Groups Only** o **My Group Leaders and Staff** na detalye ng mga miyembro ng grupong iyon nang hindi na kailangang mag-sign out at mag-sign in ulit.

  Maaaring i-override ng mga miyembro ang mga default na ito para sa sarili nilang record mula sa **Privacy** tab ng kanilang profile sa B1.church PWA -- tingnan ang [Editing Your Profile](/docs/b1-church/getting-started/me-page).
- **Minimum Age for Private Messages** -- Isang kontrol para sa kaligtasan ng bata. Hindi magbubukas ang B1 ng **bagong** pribadong usapan kapag alinman sa dalawang tao ay mas bata sa edad na ito, batay sa kanilang birthdate (ginagamit ang household role bilang fallback kapag walang birthdate na nakatala). Nananatiling ganap na nakikita sa directory ang mga taong mas bata sa edad na iyon -- tanging direct messaging ang hinaharangan, sa **parehong direksyon**, para sa lahat kabilang ang staff. Gumagana pa rin ang mga group conversation at ang pagmemensahe sa mga magulang ng bata. Ang mga opsyon ay Off, 13, 16, o 18; ang default ay **18**. Hindi naaapektuhan ang mga umiiral na usapan. Para harangan ang pribadong mensahe ng isang partikular na tao anuman ang edad, i-check ang **Disable private messages** sa kanilang [Personal Details](../people/adding-people.md#editing-details) form; gumagana ito kahit naka-Off ang setting na ito.

:::tip
Dahil umaasa ang minimum-age check sa mga birthdate, siguraduhing napunan ang mga birthdate ng mga bata sa iyong kongregasyon. Kabilang ang setting na ito sa parehong pamilya ng mga kontrol sa kaligtasan ng bata gaya ng [check-in safety controls](../attendance/checkin-safety.md).
:::

### Home Screen Sign-In Prompt {#home-screen-sign-in-prompt}

Ang mga bisitang magbubukas ng [Home screen](/docs/b1-church/getting-started/navigating#home) ng app nang hindi nag-sign in ay makakakita ng maikling prompt -- bilang default, *"Sign in to see your groups, giving, and more."* -- katabi ng **Sign In** button. Pinapayagan ka ng mga setting na **Home screen sign-in prompt** sa parehong Member portal page (`/mobile/b1-mobile`) na baguhin ito:

- **Show sign-in prompt on the app home screen** -- I-off ito para itago sa Home screen ang prompt at ang **Sign In** button. Maaari pa ring mag-sign in ang mga bisita mula sa app menu.
- **Sign-in prompt text** -- Palitan ang default na salita ng sarili mong mensahe (hanggang 150 character). Iwanang blangko para gamitin ang default. Naka-disable ang box na ito habang naka-off ang prompt.

I-click ang **Save** para ilapat. Magpapakita ng **Saved** na mensahe bilang kumpirmasyon. Ni-re-refresh ng pag-save ang naka-cache na settings ng app, kaya lalabas ang pagbabago sa susunod na pag-load ng Home screen.

### Event Request Instructions {#event-request-instructions}

Ang mga miyembrong magbubukas ng **Request an Event** sa app (tingnan ang [Requesting Events & Rooms](../../b1-church/events/requesting-events.md)) ay makakakita ng maikling note sa itaas ng page. Bilang default, ang nakasulat ay *"Staff will approve each room and item."* Pinapayagan ka ng **Event request page** setting sa Member portal page (`/mobile/b1-mobile`) na palitan ito:

- **Event request instructions** -- Sarili mong wording, hanggang 1,000 character, na ipapakita sa halip na default. Gamitin ito para sa mga alituntunin sa pag-book, gaano kaaga ang kailangang abiso, o mga tuntuning sinasang-ayunan ng mga miyembro sa pag-request. Iwanang blangko para panatilihin ang default na pangungusap.

I-click ang **Save** para ilapat. Ang mga request mismo ay sinusuri sa ilalim ng [Calendar Approvals](../calendars/approvals.md).

### Home Screen Tiles {#home-screen-tiles}

Ang mga tab na may larawan (tingnan ang **Image** sa ilalim ng [Pagdaragdag ng Bagong Tab](#adding-a-new-tab)) ay lumalabas sa [Home screen](/docs/b1-church/getting-started/navigating#home) ng app bilang photo tile, sa seksyong may heading na pangalan ng iyong simbahan. Kasama rito ang Verse of the Day tab, kung bibigyan mo ito ng larawan. Lumalabas din sa tab bar ang mga photo tab.

Sa mga telepono, ipinapakita ng mga grid layout at ng mga photo tab sa loob ng folder ang buong 16:9 na larawan, gaya ng preview sa B1 Admin. Medyo mas makitid ang mga tile ng mga scrolling layout, kaya may kaunting napuputol sa kaliwa at kanan. Ang mga tab na nasa listahan ay may maliit na square thumbnail mula sa gitna ng larawan.

Kinokontrol ng **Home screen tiles** setting sa parehong Member portal page (`/mobile/b1-mobile`) ang pagkakaayos ng mga tile na ito. Pumili ng **Layout**:

- **Grid** -- Dalawang tile bawat hanay (ang default). Kapag kakaiba ang bilang ng tile, sakop ng unang tile ang buong lapad.
- **Scrolling row** -- Isang hanay ng mga tile na mapapa-swipe ng mga miyembro sa gilid.
- **Scrolling (automatic)** -- Ang parehong pahalang na hanay, pero kusa rin itong gumagalaw, lumilipat ng isang tile kada humigit-kumulang apat na segundo at muling bumabalik sa unang tile pagkatapos ng huli. Humihinto ito kapag hinawakan, hinagilap, o na-tab ng miyembro ang hanay, at muling gumagalaw ilang segundo pagkatapos. Sa mga device na naka-set sa reduce motion, nananatiling tahimik ang hanay at gumagana na parang **Scrolling row**.
- **List** -- Listahan na may maliit na photo thumbnail sa tabi ng pangalan ng bawat tab.
- **Grid and list** -- Ang unang tatlong photo tab bilang grid, na sakop ng unang tile ang buong lapad, at ang susunod na tatlo ay nakalista sa ibaba na may maliit na thumbnail sa tabi ng bawat pangalan. Kapag higit sa tatlo, ang heading ng seksyon ay magpapakita ng **All** link na magbubukas sa **More** page ng app, na naglilista ng lahat ng tab.
- **Scrolling (automatic) and list** -- Bawat photo tab sa self-advancing na hanay na inilarawan sa itaas, kasama ang unang tatlong nakalista rin sa ibaba, at ang parehong **All** link kapag higit sa tatlo.

Sa parehong scrolling layout, kapag mas maraming tile kaysa kasya sa screen, may lalabas na hanay ng tuldok sa ilalim ng mga tile, isa para sa bawat tile, na may punong tuldok para sa kasalukuyang tile. Maaaring i-tap ng mga miyembro ang isang tuldok para tumalon sa tile na iyon.

I-click ang **Save** para ilapat.

### Home Screen Sections {#home-screen-sections}

Palaging nakikita ng mga naka-sign in na miyembro ang sarili nilang kasaysayan ng attendance at mga naisumiteng form sa [Me page](/docs/b1-church/getting-started/me-page). Maaaring ipakita rin ng mga **Home screen sections** switch sa parehong Member portal page (`/mobile/b1-mobile`) ang mga ito sa Home screen:

- **Show My Attendance on Home** -- Nagdaragdag ng seksyong **My Attendance** na nagpapakita kung ilang beses dumalo ang miyembro sa nakaraang 90 araw, ang dalawang pinakahuling pagbisita nila, at **History** link papunta sa buo nilang listahan ng attendance.
- **Show My Forms on Home** -- Nagdaragdag ng seksyong **My Forms** na may dalawang pinakahuling form submission ng miyembro at **All forms** link.

Parehong naka-off bilang default. Lalabas lamang ang isang seksyon para sa mga miyembrong naka-sign in at may kahit isang record na maipapakita.

- **Show News on Home** -- Nagdaragdag ng seksyong **News** sa ilalim mismo ng pagbati, na nagpapakita ng limang pinakabago mong nai-publish na [blog posts](../website/blog.md) bilang mga photo card sa isang hanay na kusang gumagalaw. Ang pagtap sa card ay bumubukas sa buong post sa loob ng app, at ang link na **All news** ay naglilista ng mga kamakailan mong post (tingnan ang [News](/docs/b1-church/content/news) para sa view ng miyembro). Kapag naka-on na, pinapayagan ka ng **Only these categories** na lagyan ng check ang isa o higit pang blog category (halimbawa, *Announcements* at *Events*) para tanging ang mga post sa mga category na iyon ang lumabas; piliin ang **All posts** para alisin ang mga check at ipakita ang lahat. Nakikita ng lahat ng nagbubukas ng app ang News, naka-sign in man o hindi, dahil pampubliko ang mga blog post sa iyong website. Naka-off ito bilang default at lumalabas lamang kapag mayroon kang kahit isang nai-publish na post.

### Verse of the Day {#verse-of-the-day}

I-on ang **Show the Verse of the Day over a picture on Home** para maglagay ng larawan sa likod ng talata sa [Home screen](/docs/b1-church/getting-started/navigating#home) ng app, na may talatang nasa puting kulay sa ibabaw. Nagbabago ang larawan araw-araw para tumugma sa talata. Naka-off ito bilang default, na nagpapakita ng talata bilang payak na teksto, at mahalaga lamang ito kung may tab na Verse of the Day ang iyong app. Kung hindi ma-load ang larawan, payak na teksto ang makikita ng mga miyembro.

I-on ang **Add church name to shared Verse of the Day images** para ilagay ang pangalan ng iyong simbahan sa ibaba ng larawan ng [Verse of the Day](/docs/b1-church/content/verse-of-the-day) tuwing may nagbabahagi o nagda-download nito mula sa app o sa iyong website. Naka-off ito bilang default.

I-click ang **Save** para ilapat.

## Push Notifications {#push-notifications}

Ang **Mobile > Push Notifications** (`/mobile/notifications`) ay nagpapadala o nag-iiskedyul ng push notification sa mga taong may naka-install na B1 app at naka-on ang notification. Kailangan mo ng **Edit Content** para magpadala sa lahat, o **Edit Group Members** para magpadala sa isang grupo.

1. I-click ang **Send Notification**.
2. Piliin ang **Audience**: **Everyone with the app**, o isa sa iyong mga grupo. Ipinapakita ng B1 kung ilang tao ang aabutin ng push at kung ilan ang naka-off ang push; hindi kasama ang sarili mo sa push na ipinadala mo.
3. Ilagay ang **Title** (hanggang 80 character) at **Message** (hanggang 240 character), at opsyonal na **Open link or flyer URL** (isang `https` address o path sa loob ng app gaya ng `/groups`) at **Image URL** (isang `https` address), ang parehong field gaya ng [group notification](../groups/group-members.md#sending-push-notifications-to-group-members). Ipinapakita ng preview sa ilalim ng mga field kung paano babasahin ang notification.
4. Sa ilalim ng **When**, panatilihin ang **Send now**, o piliin ang **Schedule for later** at pumili ng **Send at** na oras sa hinaharap.
5. I-click ang **Send Notification** (o **Schedule Notification**).

Nakalista sa page ang mga **Scheduled** na notification (may **Edit**, **Send now**, at **Cancel** sa bawat isa; kapag in-edit mo ito, maaari mong baguhin ang teksto, link, at oras nito pero hindi ang **Audience** nito, at magbabasang **Save Changes** ang button) at ang mga **Recent** na may kani-kanilang status, gaya ng *Sent: 12 of 15*, *Cancelled*, o *Missed (the send time passed)*. I-click ang **Remove** para alisin sa listahan ang tapos nang notification, o ang **Clear all** para alisin ang lahat ng naipadala, pumalpak, at nakansela. Ipinapakita ang mga oras ayon sa [time zone](./church-settings.md#time-zone) ng iyong simbahan, o sa computer mo kung walang nakatakda para sa simbahan. Muling kinukwenta kung sino ang makakatanggap ng naka-iskedyul na notification sa oras ng pagpapadala nito.

Ang notification na mahigit 30 minuto nang huli nang subukan itong ipadala ng B1 ay mamarkahang *Missed* at hindi ipapadala; ang papalpak nang tatlong beses ay magpapakitang *Failed* kasama ang error. Ang pag-alis ng notification sa listahan ay hindi ito binabawi sa mga taong nakatanggap na nito. Kapag walang link ang push, ang pag-tap dito ay magbubukas sa notification list ng app para sa push ng buong simbahan, o sa page ng grupo para sa push ng grupo. Ang mga miyembrong nag-off ng **Church Announcements** sa kanilang [notification preferences](../../b1-church/getting-started/notification-preferences.md) ay hindi tumatanggap ng mga push na ito, kahit ipinadala sa lahat o sa isang grupo.

## Saan Lumalabas ang mga Tab na Ito {#where-these-tabs-appear}

Ang mga tab na iyong kino-configure dito ay ipinapakita sa **B1.church PWA** na iniinstall ng iyong mga miyembro mula sa anumang page sa `https://yourchurchname.b1.church`. Makikita sa susunod na pagbubukas ng app ng isang miyembro ang mga pagbabagong gagawin mo sa page na ito.

Sa telepono, ipinapakita ng bottom tab bar ang **Home**, hanggang tatlo sa iyong mga tab, at **More**; sa computer, hanggang lima ang nasa header, kasing dami ng kasya sa window. Ginagamit ng tab na may **Short navigation label** ang label na iyon sa dalawang lugar na ito. Ang mga built-in na screen (gaya ng Sermons, Giving, o Groups) ang unang kumukuha ng mga puwesto, at ang mga **Internal Page** tab ang pupuno sa anumang natitirang puwesto. Hindi kailanman nakakakuha ng puwesto ang mga **External URL** at **Verse of the Day** na tab. Nakalista sa **More** page ng app ang bawat tab, kasama ang mga hindi nakapasok.

Ang mga tab na nakalagay sa loob ng **Folder** tab ay isang eksepsiyon: lumalabas lamang ang mga ito sa sariling screen ng folder, na binubuksan ng mga miyembro sa pag-tap sa folder. Ipinapakita ng screen na iyon ang bawat tab na may larawan bilang buong-lapad na photo banner, at ang mga tab na walang larawan ay nakalista sa ibaba. Nakatago sa miyembrong iyon ang folder na walang tab na nakikita ng miyembro. Tingnan ang [Folder Tabs](../../b1-church/getting-started/navigating.md#folder-tabs). Tingnan ang [Navigating B1App](../../b1-church/getting-started/navigating.md) para sa nakikita ng mga miyembro.

## Mga Susunod na Hakbang

- [Church Settings](./church-settings.md) -- I-configure ang impormasyon at branding ng iyong simbahan
- [Roles & Permissions](./roles-permissions.md) -- Pamahalaan ang access ng iyong team
- [Check-In](../attendance/check-in.md) -- Ang **B1 CheckIn** page: QR guest registration, ang check-in announcement, at ang kiosk theme
- [Check-in Labels](../attendance/labels.md) -- Idisenyo ang mga nametag at pickup slip na iniimprenta ng kiosk
- [Requesting Events & Rooms](../../b1-church/events/requesting-events.md) -- Ang nakikita ng mga miyembro sa Request an Event page
