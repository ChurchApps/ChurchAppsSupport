---
title: "Pag-iskedyul ng mga Aralin mula sa Lessons.church sa B1 Admin"
sidebar_label: "Pag-iskedyul ng mga Aralin"
description: "I-link ang Lessons.church sa B1 Admin, pagkatapos mag-iskedyul ng mga aralin, mag-bulk-schedule ng isang series, o maglapat ng year plan sa mga service plan ng isang ministry."
---

# Pag-iskedyul ng mga Aralin mula sa Lessons.church

<div class="article-intro">

Direktang nakakonekta ang B1 Admin sa [Lessons.church](https://lessons.church) para maiskedyul mo ang curriculum para sa iyong mga classroom mismo sa loob ng iyong mga service plan. Pinapanatili nitong nasa iisang lugar ang lahat -- mga volunteer, assignment, at nilalaman ng aralin.

</div>

## Training Video {#training-video}

<YouTube id="weuZJQwA6w0" title="Muling Paggamit ng Lesson Trim para sa Bawat Linggo sa B1" next="Mga Plan Template, Tasks, at Workflows sa B1" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-set up ang iyong mga ministry sa Serving area
- Magkaroon ng aktibong [Lessons.church](https://lessons.church) account -- mag-sign up muna doon kung wala pa ang simbahan mo

</div>

:::tip Sundan ang gabay na hakbang-hakbang
Gusto mo bang makita ang buong setup mula simula hanggang dulo? Sakop ng aming **<a href="/guides/freeplay-b1admin" target="_blank">step-by-step na gabay</a>** ang pag-link ng mga provider, pag-iskedyul ng aralin, at pagkonekta ng FreePlay sa TV ng iyong classroom -- may maiikling video at nakasulat na hakbang na maaari mong i-check habang sumusunod.
:::

## Hakbang 1 -- I-link ang Iyong Lessons.church Account {#link-your-lessonschurch-account}

Isang beses lamang itong gawin kada ministry. Kailangan mong ikonekta ang iyong Lessons.church account bago ka makapag-browse at makapag-iskedyul ng nilalaman.

1. Mag-log in sa [B1 Admin](https://admin.b1.church/) at pumunta sa **Serving**
2. Buksan ang ministry na gusto mong ikonekta (hal., Children's Ministry)
3. Mag-scroll pababa sa seksyong **Content Providers**
4. I-click ang **Link New Provider**
5. Piliin ang **Lessons.church** mula sa listahan
6. Lalabas ang isang device authorization screen na may code
7. Pumunta sa [lessons.church](https://lessons.church), mag-log in, at ilagay ang code para pahintulutan ang koneksyon
8. Kapag naaprubahan na, makikita mo ang **Linked** sa ilalim ng Lessons.church sa B1 Admin

:::info
Bawat ministry ang may sariling seksyong Content Providers. Kung marami kang ministry (hal., Children's at Youth), kailangan mong i-link ang Lessons.church sa bawat isa nang hiwalay.
:::

Hindi lang ang Lessons.church ang opsyon. Ang parehong listahan ng **Link New Provider** ay may iba pang pinagmumulan ng curriculum at file, kabilang ang SignPresenter, The Bible Project, Jesus Film Project, GO! Curriculum, Dropbox, Google Drive, at OneDrive. I-link ang alinman sa mga ito sa parehong paraan, at lalabas sila bilang mga provider na maaari mong lipatan kapag pumipili ng aralin. Ang mga provider na nangangailangan ng login ay gumagamit ng isa sa dalawang daloy: isang device code na ilalagay mo sa site ng provider (gaya ng Lessons.church sa itaas), o isang sign-in popup window (payagan ang popups para sa B1 Admin kung sinasabi ng dialog na *"Failed to open popup. Please allow popups for this site."*). Ang provider na hindi nangangailangan ng account ay naka-link agad pagkapili mo rito.

### Pamamahala ng mga Naka-link na Provider {#managing-linked-providers}

Nakalista ang bawat naka-link na provider sa card na **Content Providers** kasama ang logo nito, ang salitang **Linked**, at, para sa mga account na may expiry, petsang **Expires:**. Kapag nag-expire na ang login, ang linya ay nagbabasang **Token expired - please re-link** sa halip, at hihinto ang pag-load ng mga aralin mula sa provider na iyon hanggang maayos mo ito.

- I-click ang icon na **Refresh** para mag-sign in muli sa provider nang hindi ito tinatanggal. Gamitin ito kapag nakita mo ang **Token expired** o kapag huminto sa paglitaw ang nilalaman ng provider.
- I-click ang **Unlink** para idiskonekta ang provider sa ministry na ito. Nananatili ang order of service ng mga plan na naglalaman na ng mga aralin nito, pero hindi na mabo-browse ang mga bagong aralin hangga't hindi ito muling naka-link.
- Ang **Link New Provider** ay nag-aalok lamang ng mga provider na hindi pa naka-link.

### Pagdaragdag ng Custom Provider {#adding-a-custom-provider}

Kung naglalathala ang iyong simbahan ng sarili nitong media library bilang provider config file (isang `.json` file na naka-host sa `https://` address), maaari mo itong idagdag sa listahan ng **Link New Provider** para sa bawat ministry sa iyong simbahan. Kailangan mo ng permiso na **Edit Church Settings**.

1. Buksan ang Content Providers section ng Settings. Alinman, i-click ang **Custom Providers** sa ibaba ng **Link New Provider** window, o piliin ang **Settings > Settings** mula sa [Jump menu](../introduction.md#getting-around-with-the-jump-menu) at i-click ang **Content Providers** sa listahan sa kaliwa.
2. I-click ang **Add Provider**.
3. Ilagay ang address ng file sa **Config URL** at i-click ang **Add Provider**. Ini-load at chine-check muna ng B1 Admin ang file. Tinatanggihan ang address na hindi nagsisimula sa `https://` o file na hindi valid na provider config, kasama ang mensaheng nagpapaliwanag kung bakit.

Lalabas ang provider sa listahan ng **Link New Provider** ng bawat ministry, at sa card nitong **Content Providers** kapag naka-link na, na may tag na **Custom**. I-link ito gaya ng alinmang provider.

Sa seksyong Content Providers ng Settings, nakalista ang bawat custom provider kasama ang pangalan at address nito. Ang tag na **Could not reach URL** ay nangangahulugang hindi ma-load ng B1 Admin ang file noong huling subok nito. I-click ang **Refresh config** pagkatapos mong baguhin ang file para makuha ng B1 Admin ang bagong bersyon, o ang **Delete** para alisin ang provider sa iyong simbahan.

:::info
Ang format ng provider file ay inilalarawan sa [custom provider guide](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) (ang link na **Learn how to create one** sa add form). Maaari ring idagdag ang parehong file sa isang FreePlay TV; tingnan ang [Pagdaragdag ng Custom Provider](../../freeplay/content-providers/connecting-providers.md#adding-a-custom-provider) sa FreePlay docs. Ang mga custom provider na idaragdag mo rito ay lumalabas din sa pahinang **Providers** sa FreePlay Admin, at ang mga idaragdag doon ay lumalabas dito (tingnan ang [Custom Providers](../../freeplay/scheduled-mode/building-playlists.md#custom-providers)).
:::

## Hakbang 2 -- Mag-iskedyul ng Aralin {#step-2--schedule-a-lesson}

Kapag naka-link na, direkta ka nang makakapag-iskedyul ng mga aralin mula sa Plans.

1. Sa B1 Admin, pumunta sa **Serving → Plans**
2. Piliin ang tab ng iyong ministry at i-click ang **Add Plan Type** (o **Create Plan Type** kung wala pang plan type ang ministry) -- bigyan ang plan type ng pangalan gaya ng Children's Church o Sunday School
3. I-click ang plan type na kagagawa mo lang at i-click ang **Schedule Lesson**. Mula sa menu na iyon, maaari kang mag-iskedyul ng isang aralin, mag-bulk-schedule ng isang series, o **Apply Year Plan** para ilagay ang isang nai-publish na year sequence mula sa Lessons.church.
4. Piliin ang **Scheduled Date** ng aralin (default ang darating na Linggo)
5. I-click ang **Select Lesson** -- magbubukas ang dialog ng content browser
6. Magbubukas ang dialog na nakapili ang **Lessons.church** bilang provider (o ang provider na ginamit para sa mga naunang aralin ng plan type na ito). Kung nakapag-link ka na ng ibang provider, maaari kang lumipat sa pagitan nila sa itaas ng dialog
7. Mag-browse sa nilalaman:
   - Pumili ng **Program** (hal., "Bible Stories for Kids")
   - Pumili ng **Study** sa loob ng program na iyon (hal., "Creation and Early Stories")
   - Piliin ang tiyak na **Lesson**
   - Piliin ang **Venue** -- ito ang bersyon ng aralin para sa grupo ng edad

   Iba-iba ang pagkakaayos ng nilalaman ng ibang provider. Halimbawa, ang **GO! Curriculum** ay nagsisimula sa **Elementary** o **Preschool**, pagkatapos ay isang series, at saka ang mismong aralin -- walang venue na pipiliin.
8. I-click ang **Associate Lesson** para kumpirmahin
9. Piliin ang iyong **copy option** para sa mga volunteer:
   - **Nothing** -- bagong plan, walang volunteer na dadalhin
   - **Positions Only** -- kinokopya ang mga papel ng volunteer mula sa nakaraang plan pero hindi kung sino ang naitalaga
   - **Positions and Assignments** -- kinokopya ang parehong papel at ang mga naitalagang volunteer *(pinakakaraniwan)*
10. I-click ang **Save**

Nalilikha at awtomatikong pinapangalanan ang plan (hal., "Feb 23 - Elementary"). Maaaring buksan ng mga volunteer ang plan para makita ang kanilang assignment at suriin ang nilalaman ng aralin bago ang Linggo.

:::warning
Siguraduhing piliin ang tamang **Venue** para sa grupo ng edad ng iyong classroom. Ang maling venue ay nangangahulugang makikita ng iyong mga volunteer ang nilalamang para sa ibang antas ng edad.
:::

## Mag-bulk-schedule ng Isang Series {#bulk-schedule-a-series}

Para mag-iskedyul ng ilang aralin mula sa iisang series nang sabay-sabay, i-click ang **Schedule Lesson → Bulk Schedule**:

1. Sa ilalim ng **Starting Lesson**, i-click ang **Select Lesson** at piliin ang unang aralin na gusto mong iskedyulin
2. Itakda ang **Start Date** at pumili ng **Interval** (**Weekly** o **Bi-Weekly**)
3. Piliin kung ano ang kokopyahin mula sa nakaraang plan (**Nothing**, **Positions Only**, o **Positions and Assignments**)
4. Suriin ang listahan -- ang panimulang aralin at ang natitira sa series nito, bawat isa may petsa. Alisan ng check ang anumang gusto mong laktawan
5. I-click ang **Save** para gumawa ng isang plan kada aralin

Para sa Lessons.church, ipinapakita rin ng listahan ang **Venue** na gagamitin ng bawat aralin, na tinutugma ayon sa pangalan sa venue na pinili mo para sa panimulang aralin (kung walang ganoong venue ang isang aralin, may gagamiting iba at mamarkahan itong **substituted**). Ang mga provider na ang mga aralin ay walang antas ng venue, gaya ng GO! Curriculum, ay direktang nag-iiskedyul ng mga aralin, at nakatago ang column ng Venue.

## Pagpapanatili lamang ng Bahagi ng Bawat Aralin {#keeping-only-part-of-every-lesson}

Kung ginagamit ng iyong classroom ang parehong mga bahagi ng bawat aralin (halimbawa ang opening video, ang memory verse, at ang mga tanong sa kuwento) at ang iba ay ginagawa nang live, maaari mong i-save ang trim na iyon nang isang beses kada plan type sa halip na i-edit ang bawat plan:

1. Buksan ang plan ng isang naiskedyul na aralin, i-click ang **Edit order of service**, at i-click ang **Customize**
2. Burahin ang mga seksyong hindi mo ginagamit, gaya ng karaniwan mong ginagawa. Para mapanatili lamang ang isang hakbang sa isang seksyon, gaya ng memory verse video, palawakin ang seksyong iyon sa mga hakbang nito at burahin ang iba
3. Sa ilalim ng order of service, i-click ang **Use this for every lesson in Elementary** (ang link ay ipinapangalan sa plan type mo)
4. Suriin ang listahan ng mga bahaging papanatilihin. Iwanang naka-check ang **Also trim the upcoming lessons already scheduled** para i-trim din ang mga aralin na naiskedyul mo na sa plan type na ito (papalitan nito ang kanilang order of service)
5. I-click ang **Save**

Mula noon, ang bawat aralin na naiskedyul sa plan type na iyon gamit ang **Schedule Lesson**, **Bulk Schedule**, **Apply Year Plan**, o **Associate Lesson** (sa order of service ng isang plan) ay lalabas na naka-trim na sa parehong mga bahagi, kaya tanging ang mga bahaging iyon ang ipe-play ng FreePlay sa TV ng classroom. Itinutugma ang mga bahagi ayon sa pangalan, kaya nahahanap pa rin ang isang seksyong bahagyang napalitan ang pangalan (gaya ng "Bible Story Questions" sa halip na "Big Bible Story Questions"). Ang hakbang sa loob ng seksyong nagbabago ang pangalan kada linggo, gaya ng memory verse video na ipinapangalan sa reference nito, ay pinananatili ayon sa posisyon nito sa seksyon.

Kapag hindi tumugma sa pattern ang isang aralin (may nawawalang bahagi, walang video o larawan sa linggong iyon, o pinanatili ayon sa posisyon sa halip na pangalan), naka-trim pa rin ang plan sa kung ano ang tumugma at namarkahan ito: may lalabas na babala sa ilalim ng plan sa listahan ng plan at sa itaas ng plan page, at makakatanggap ng notification ang mga leader ng ministry. Suriin ang order of service ng plan na iyon bago ang Linggo. Mawawala ang babala kapag in-edit mo ang order of service o i-click ang **Dismiss**. Kung walang anumang tumugma sa isang aralin, buo itong iiwan at mamarkahan.

Hindi binabago ang mga plan na may nakasave nang order of service kapag naiskedyul ang mga ito. Para baguhin ang nakasave na trim, i-customize ang ibang plan at i-click ang **Replace the saved trim for Elementary** (muli, ipinapangalan sa plan type mo). Para ihinto ang pag-trim, buksan ang **Edit** dialog ng plan type at i-click ang **Clear** sa tabi ng **Lesson trim**.

## Mga GO! Curriculum Leader Guide {#go-curriculum-leader-guides}

Kapag nag-iskedyul ka ng aralin ng GO! Curriculum, binubuo ang service order ng plan mula sa **Large Group** leader guide ng aralin: nagiging seksyon ang bawat bahagi ng guide, at nakalista ang bawat hakbang sa loob nito kasama ang uri nito (gaya ng say, do, play, o note) at ang teksto nito. Ang mga hakbang na nagpe-play ng video o iba pang media ay dala ang file na iyon, kaya nagpe-play ito ayon sa pagkakasunod-sunod. (Ang aralin na walang Large Group guide ay babalik sa simpleng listahan ng mga media file nito.)

Ang bawat series na may materyal para sa small group ay nagsisimula rin sa folder na **Small Group Guides**. Buksan ito at pumili ng aralin para iskedyulin ang **Small Group** guide ng araling iyon, na ipinapangalan tulad ng "Lesson Name - Small Group" -- kapaki-pakinabang para sa hiwalay na plan type ng small group. Karamihan sa Small Group guide ay mga hakbang sa talakayan at kadalasang walang media. Dahil nasa unahan ang folder, hindi ito kailanman makukuha ng bulk scheduling ng isang series mula sa isa sa mga aralin nito.

## Maglapat ng Year Plan {#apply-a-year-plan}

Kung may nai-publish na year plan ang isang curriculum publisher sa Lessons.church, maaari mong i-load ang buong sequence sa plan type na ito sa isang hakbang lang:

1. I-click ang **Schedule Lesson → Apply Year Plan**
2. Piliin ang nai-publish na year plan
3. Kung nakatali sa kalendaryo ang plan (halimbawa Ark Kids), piliin ang **target year**. Ang mga pag-aaral ng Easter at Christmas ay tatama sa mga petsa ng taong iyon. Ayusin ang una at huling petsa ng klase kung bahagi lamang ng taon ang iiskedyulin mo
4. Kung hindi nakatali sa kalendaryo ang plan, itakda ang unang petsa ng klase (ang linggo 1 ay tatama sa petsang iyon; ang mga susunod na linggo ay pitong araw ang agwat) at kung ilang linggo ang isusulat (12, 24, 44, o 52)
5. Opsyonal na kopyahin ang mga posisyon ng volunteer mula sa nakaraang plan
6. I-preview ang listahan. Alisan ng check ang anumang linggong hindi mo gusto -- ang mga susunod na aralin sa saklaw na iyon ay lilipat sa susunod na bakanteng Linggo sa halip na mag-iwan ng butas. Ang mga petsang mayroon nang plan ay nilalaktawan sa parehong paraan para sa mga plan na nakatali sa kalendaryo.
7. I-save. Ang bawat linggo ay magiging serving plan na maaari mong i-edit gaya ng dati -- baguhin ang aralin, mga volunteer, o petsa -- at ipe-play ng FreePlay ang anumang nasa plan ng linggong iyon.

:::tip
**Magplano nang maaga** -- Maaari kang mag-iskedyul ng ilang linggo ng mga aralin nang sabay-sabay para makapaghanda ang iyong team nang maaga. Gamitin ang listahan ng mga nakaraang aralin sa plan view para maiwasang aksidenteng maulit ang nilalaman.
:::

## Pag-customize ng Nilalaman ng Aralin {#customizing-lesson-content}

Kapag naiskedyul na ang isang aralin, maaari mo itong iakma para sa iyong partikular na classroom -- alisin ang mga seksyong hindi naaangkop, itago ang mga papel na hindi ginagamit ng iyong kuwarto, o muling ayusin ang nilalaman ayon sa gusto mong daloy. Maaaring i-save ang mga customization para sa isang classroom lamang o ilapat sa lahat ng classroom ng simbahan mo.

Tingnan ang gabay na [Customizing Lessons](/docs/lessons-church/customization/customizing-lessons) para sa mga hakbang-hakbang na tagubilin.

## Pagpe-play ng mga Aralin sa TV ng Classroom gamit ang FreePlay {#playing-lessons-on-a-classroom-tv-with-freeplay}

Ang pag-iskedyul ng aralin sa B1 Admin ay perpektong nagtutugma sa **[FreePlay](/docs/freeplay/)** -- ang libreng media player ng ChurchApps para sa mga TV ng classroom at Fire Stick. Kapag na-set up na ang iyong plan, maaaring direktang kunin ng FreePlay ang nilalaman ng aralin mula sa Lessons.church at ipe-play ito nang full-screen sa classroom. Kinokontrol ng iyong guro ang takbo gamit ang TV remote, sumusulong sa mga video at slide habang dumadaloy ang aralin.

Ibig sabihin nito, nakikita ng iyong mga volunteer ang plan sa kanilang telepono habang nagpe-play ang nilalaman sa TV ng kuwarto -- walang hiwalay na setup, walang USB drive, walang huling-minutong pagmamadali.

[Alamin kung paano ikonekta ang FreePlay sa isang content provider →](/docs/freeplay/content-providers/connecting-providers)

## Hindi Mo Makita ang Iyong Curriculum Provider? {#dont-see-your-curriculum-provider}

Patuloy na dumarami ang listahan ng mga available na provider. Kung gumagamit ang iyong simbahan ng curriculum provider na hindi pa lumalabas sa B1 Admin, makipag-ugnayan sa amin at gagawin namin ang paraan para maidagdag sila.

Maaari mong kopyahin at ipadala nang direkta sa iyong curriculum provider ang mensaheng nasa ibaba -- kapag nakipag-ugnayan na sila sa amin, ise-set up namin ang integration:

---

> **Subject: Kahilingan sa Integration ng ChurchApps**
>
> Kumusta [Curriculum Provider Team],
>
> Gustung-gusto namin ang iyong curriculum at ginagamit namin ito kada linggo kasama ang aming mga bata. Ginagamit din namin ang ChurchApps para pamahalaan ang aming mga volunteer at service plan, at ginagamit namin ang FreePlay (freeplay.church) para ipe-play ang nilalaman ng aralin nang direkta sa mga TV ng aming classroom. Malaking tulong ito sa aming mga guro.
>
> Sa ngayon, kailangan naming pamahalaan ang iyong curriculum nang hiwalay, pero kung naka-integrate ka sa ChurchApps, maaari naming iskedyulin ang iyong mga aralin mismo sa loob ng aming mga service plan at ipe-play ang mga ito sa pamamagitan ng FreePlay sa aming mga screen ng classroom -- nang hindi umaalis sa mga tool na ginagamit na namin.
>
> Maraming curriculum provider na ang nakikipagtrabaho sa ChurchApps, at handa rin ang kanilang team na makipagtrabaho sa inyo. Maaari po ba kayong makipag-ugnayan sa kanila sa **support@churchapps.org** para masimulan ang usapan? Gusto naming makita itong mangyari!
>
> Maraming salamat!

---

## Mga Kaugnay na Artikulo {#related-articles}

- [Service Plans](./plans.md)
- [Service Order](./service-order.md)
- [Customizing Lessons](/docs/lessons-church/customization/customizing-lessons)
- [FreePlay -- Pagpe-play ng mga Aralin sa TV ng Classroom](/docs/freeplay/content-providers/playing-content)
- [Gabay sa Pag-iskedyul ng Lessons.church](/docs/lessons-church/classrooms/scheduling-lessons)
- [Pagtuturo mula sa B1 App](/docs/lessons-church/presenting/b1-teacher-view)
- [Mga Pahina ng Classroom, Feed, at B1 Group](/docs/lessons-church/classrooms/sharing-and-feeds)
