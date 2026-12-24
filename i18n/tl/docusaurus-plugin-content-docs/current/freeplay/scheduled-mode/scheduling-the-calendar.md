---
title: "Pag-iiskedyul ng Calendar"
description: "Magdagdag ng calendar sa FreePlay Admin, ipares ang mga screen dito, at mag-iskedyul ng lingguhan o minsanang event na nagpapatugtog ng playlist, service plan, o provider folder, kasama ang default na loop sa pagitan ng mga event."
---

# Pag-iiskedyul ng Calendar

<div class="article-intro">

Kinokontrol ng **Calendars** page sa FreePlay Admin kung ano ang ipinapatugtog ng mga screen mo at kailan. Bawat calendar ay isang lingguhang iskedyul, karaniwang para sa isang lugar tulad ng Lobby o Kids Wing, at ang bawat screen na nakapares dito ay nagpapatugtog ng nasa calendar na iyon. Magdagdag ng event para sa playlist, service plan, o provider folder, at itakda itong mag-ulit lingguhan o tumugtog nang minsan lamang. Sa pagitan ng mga event, tumutugtog ang default loop ng calendar.

</div>

## Training Video

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Mag-sign in sa FreePlay Admin sa [admin.freeplay.church](https://admin.freeplay.church)
- [Gumawa ng playlist](./building-playlists.md), o magkaroon ng plan type na naka-set up sa B1 Admin

</div>

## Pagdaragdag ng Calendar

1. Pumunta sa **Calendars**.
2. Kung wala ka pang calendar, i-click ang **Add calendar**. Kung mayroon na, i-click ang tab na **Add calendar** sa dulo ng mga calendar tab.
3. Maglagay ng **Name**, karaniwang pangalan ng lugar, gaya ng "Lobby" o "Kids Wing".
4. Pumili ng **Default loop** na playlist, o iwan sa **None — screens go dark**. Tumutugtog ang default loop kapag walang nakaiskedyul.
5. I-click ang **Add calendar**.

Maaari ka ring magdagdag ng calendar habang nagpapares o nag-e-edit ng screen sa pamamagitan ng pagpili ng **＋ New calendar…** sa **Calendar** field, o sa pagpili ng **Add calendar** mula sa command palette (**Ctrl+K** o **⌘K**).

:::info
Dating tinatawag na **screen groups** ang mga calendar, at pinamamahalaan ang mga ito mula sa **Groups** view sa **Screens** page. Ang bawat group ay isa nang calendar sa **Calendars** page, na may parehong screen, iskedyul, at default loop. Ang mga lumang link sa calendar o sa groups view ay magbubukas sa **Calendars** page.
:::

## Pagbabasa ng Calendar

1. Pumunta sa **Calendars**.
2. Pumili ng calendar mula sa mga tab sa itaas.
3. Sa ilalim ng mga tab, ipinapakita ng buod ang:
   - **Screens on this calendar** - Bawat screen na nakapares dito. I-click ang isa para buksan ito. Kung wala, i-click ang **Pair a screen** para buksan ang pairing form na may napiling calendar na ito
   - **Between events** - **Plays** kasunod ng pangalan ng default loop, o **Screens go dark**. I-click ang **Change** o **Set a default loop** para pumili
   - **Sync screens** - Lumalabas kapag may nakakabit na screen sa calendar. Tingnan ang [How Screens Pick Up Changes](#how-screens-pick-up-changes)
   - **Settings** - Palitan ang pangalan ng calendar, baguhin ang default loop nito, o burahin ito
4. Ang week view ay tumatakbo mula Lunes hanggang Linggo sa mga hilera na kalahating oras, mula 6 AM hanggang 10 PM. Kung may event na nagsisimula nang mas maaga o nagtatapos nang mas huli, lumalaki ang grid para maipakita ito. Isang pulang linya ang nagmamarka sa kasalukuyang oras, at naka-highlight ang column ng araw ngayon.
5. Gamitin ang mga arrow para lumipat sa nakaraan o susunod na linggo, o i-click ang **Today** para bumalik sa linggong ito.

Ipinapakita ng subtitle ng page ang time zone na ginagamit ng calendar. Sinusunod ng mga event ang time zone ng simbahan mo, na itinakda mo sa B1 Admin sa ilalim ng [Church Information](../../b1-admin/settings/church-settings.md#time-zone). Kung walang time zone ang simbahan mo, ginagamit ng FreePlay ang time zone ng campus mo. Iisa ang time zone ng calendar at ng mga TV mo, kaya ang block na nakalagay sa 9:00 AM sa calendar ay tutugtog nang 9:00 AM sa screen, kahit iba ang time zone ng computer mo.

Kulay-kulay ang mga event ayon sa uri. Ipinapaliwanag ng legend ang mga kulay:

- **Default loop** - May guhit na background, ipinapakita sa likod ng lahat kapag may default loop ang calendar
- **Playlist**
- **Service plan**
- **Provider folder**

Ipinapakita ng bawat block ang pangalan nito, at ang mas matataas na block ay nagpapakita rin ng oras, kung umuulit ito (**weekly** o **once**), at kung ano ang mangyayari kapag natapos nang maaga. Ipinapakita ng mga provider folder ang pangalan ng folder.

## Pagdaragdag ng Event

May tatlong paraan para gumawa ng bagong event:

- I-click ang bakanteng bahagi ng calendar. Magbubukas ang form na may araw at kalahating oras na iyon bilang **Start**, at **End** na isang oras pagkatapos.
- I-click ang **Add event** sa header. Magbubukas ang form para sa araw ngayon, 9:00 AM hanggang 10:00 AM.
- Piliin ang **Add calendar event** mula sa command palette (**Ctrl+K** o **⌘K**).

Ipinapakita ng pamagat ng form ang pangalan ng calendar, halimbawa **Add event · Lobby**. Nagsisimula ito na may napiling unang playlist, naka-on ang araw ng linggo ng araw na na-click mo, at **Loop until the end time**.

Pagkatapos, punan ang form:

1. **Play** - Piliin ang ipapatugtog:
   - **Playlists** - Anumang playlist na nagawa mo
   - **Service plans** - Isang plan type mula sa B1 Admin, may markang **(current plan)**. Tumutugtog ang screen ng plano ng linggong iyon para sa plan type, kasama ang mga GO! Curriculum lesson (pati ang mga na-customize), na gumagamit ng Go login na naka-link sa ministry ng plan type
   - **Provider folder…** - Magbubukas ng **Choose a provider folder**. Mag-browse sa isang folder at i-click ang **Use this folder**. Para pumili ng ibang folder sa ibang pagkakataon, i-click ang **Change**
2. **Repeats every week on** - Piliin ang mga araw ng linggo kung kailan tutugtog ang event. Para sa iisang petsa, i-on ang **One time only** (magbabago ang heading sa **Happens once**) at piliin ang **Date**.
3. **Start** at **End** - Ang oras kung kailan magsisimula at titigil ang event, sa mga hakbang na 5 minuto. Kung mas maaga ang end time kaysa start time, tatakbo ang event lampas hatinggabi papunta sa susunod na araw, at ipapakita ng form ang **Runs past midnight into the next day.**
4. **How it plays** - Paano umuusad ang mga slide at ano ang gagawin kapag natapos ang content:
   - **Loop until the end time** - Magsisimula muli mula sa umpisa. Mainam para sa signage loop, anunsyo, at countdown
   - **Teacher paced** - Naghihintay ang mga slide sa remote ng guro. Mananatili ang aralin lampas sa end time hanggang matapos ang huling slide
   - **Play once, then go back to the default loop**
5. Para sa mga umuulit na event, itakda ang **Starts** sa unang petsa. Sa ilalim ng **Ends**, pumili ng **Never**, o pumili ng **On date** at ilagay ang **End date**.
6. I-click ang **Save**.

:::info
Pinalitan ng **Teacher paced** ang lumang opsyong "hold the last slide". Ang mga event na na-save gamit ang lumang opsyon ay tutugtog na ngayon bilang teacher paced.
:::

Kung may kulang, sasabihin ng form kung ano ang aayusin, halimbawa **Pick at least one day, or turn on One time only.** o **End time can't be the same as start time.**

## Pag-edit o Pagbura ng Event

1. I-click ang block ng event sa calendar. Bubukas ang **Edit event** form.
2. Baguhin ang anumang field at i-click ang **Save**, o i-click ang **Delete** para alisin ang event.
3. Para sa event na umuulit, tinatanong ka ng FreePlay Admin kung buburahin ito, o babaguhin ang ipe-play, ang mga oras nito, o kung paano ito magpe-play, para sa **This week only** o **Every week**. Ang mga pagbabago sa mga araw o petsa nito ay laging nalalapat sa buong event.

## Magkakapatong na Event

Kung nagkakapatong ang dalawang event, magpapakita ang form ng babala: **Overlaps another event. The one that starts later wins.** Habang tumatakbo ang mas huling event, ito ang itinutugtog ng mga screen. Kapag natapos ito, babalik sila sa mas naunang event kung tumatakbo pa ito.

## Pagpapalit ng Pangalan o Pagbura ng Calendar

1. Piliin ang tab ng calendar at i-click ang **Settings**. Magbubukas ang **Calendar settings** dialog.
2. Baguhin ang **Name** o **Default loop** at i-click ang **Save**.
3. Para alisin ang calendar, i-click ang **Delete** at kumpirmahin.

:::warning
Binubura rin ng pagbura ng calendar ang mga event nito. Mapupunta sa dilim ang mga screen na nakapares dito hanggang ilipat mo sila sa ibang calendar. Sinasabi ng kumpirmasyon kung ilang screen ang susunod dito.
:::

Para ilipat ang screen sa ibang calendar, i-edit ang screen. Tingnan ang [Editing a Screen](./managing-screens.md#editing-a-screen).

## Paano Kinukuha ng Mga Screen ang Mga Pagbabago {#how-screens-pick-up-changes}

Dina-download ng mga nakapares na screen ang lahat ng nakaiskedyul para sa susunod na 7 araw. Tinitingnan nila ang FreePlay Admin para sa mga pagbabago sa calendar, playlist, at plano humigit-kumulang bawat 5 minuto. Ang content sa loob ng mga konektadong third-party provider ay nire-refresh tuwing magsisimula o gigising ang FreePlay, bawat 15 minuto habang aktibong tumutugtog ng nakaiskedyul na provider folder (tulad ng Dropbox o Google Drive signage folder), at bawat 4 na oras kapag walang ginagawa o tumutugtog ng mga playlist o plano.

Para makuha nang mas mabilis ang bagong content ng provider, i-click ang **Sync screens** sa calendar. Susuriin ng bawat screen dito ang bagong content sa loob ng 5 minuto. Para i-sync ang isang screen, i-click ang **Sync now** sa page nito. Hindi mo kailangang hawakan ang TV pagkatapos mong i-edit ang calendar. Para makita kung kumpleto na ang lahat ng kailangan ng screen, tingnan ang **Ready through** sa [Screens page](./managing-screens.md).

## Mga Kaugnay na Artikulo

- **[Building Playlists](./building-playlists.md)** - Gumawa ng mga playlist na iniiskedyul mo
- **[Pairing a Screen](./pairing-a-screen.md)** - Ipares ang TV sa isang calendar
- **[Scheduled Playback on the TV](./scheduled-playback.md)** - Paano gumagana ang teacher paced na aralin at ang remote sa TV
- **[Managing Screens](./managing-screens.md)** - Ilipat ang screen sa ibang calendar at suriin ang mga download nito
- **[Keeping Only Part of Every Lesson](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - Paikliin ang bawat nakaiskedyul na aralin sa isang plan type sa mga bahaging pinapatugtog ng kuwarto mo
