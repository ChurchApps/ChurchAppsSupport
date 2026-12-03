---
title: "Mga Tool sa Open Lesson Format"
description: "Gamitin ang mga OLF at OLL builder ng Lessons.church para magsulat, mag-upload, mag-preview, mag-print, at mag-download ng mga venue feed ng Open Lesson Format at mga catalog ng Open Lesson List."
---

# Mga Tool sa Open Lesson Format {#open-lesson-format-tools}

<div class="article-intro">

Kasama sa Lessons.church ang dalawang browser tool para magtrabaho sa Open Lesson Format nang hindi nagsusulat ng JSON nang mano-mano. Ine-edit ng **Open Lesson Format Builder** ang iisang venue feed (ang mga seksyon at aksyon ng isang aralin), at ine-edit ng **Open Lesson List Builder** ang provider catalog ng mga programa, pag-aaral, aralin, at venue link. Naaabot din ng mga simbahan ang OLF builder kapag ini-click nila ang **Preview / Print** sa isang iskedyul o ang **Export to OLF** sa isang aralin.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Basahin ang [Open Lesson Format](./open-lesson-format.md) na specification para pamilyar sa mga field name
- Mag-log in sa Lessons.church; nasa `lessons.church/tools/olf` at `lessons.church/tools/oll` ang mga tool

</div>

## Open Lesson Format Builder {#open-lesson-format-builder}

Buksan ang `https://lessons.church/tools/olf`. May tatlong kahon ang pahina.

### Venue Details {#venue-details}

Ilagay ang mga header field ng feed: **Program Name**, **Study Name**, **Lesson Name**, **Lesson Image** (isang URL), **Lesson Description** (markdown), at **Venue Name**.

### Sections {#sections}

1. I-click ang **+ Section**, ilagay ang **Name**, at i-click ang **Save**.
2. Sa row ng seksyon, i-click ang **+ Action**. Sa form ng aksyon:
   - Piliin ang **Action Type**: **Say**, **Do**, **Play**, o **Note**.
   - Opsyonal na maglagay ng **Role (Optional)** gaya ng "Leader". Itinatala ng feed ang role sa unang aksyon kung saan ito nagbabago.
   - Para sa Say, Do, at Note, isulat ang nilalaman sa markdown editor. Para sa Play, maglagay ng **Display Name** at magdagdag ng mga file.
   - Para sa mga aksyong Play, i-click ang **Add File** at punan ang **Name**, **URL** (ang direktang link ng file), at sa ilalim ng **Video Details** ang opsyonal na **Thumbnail**, **Stream URL** (isang Vimeo o YouTube link na ipe-play sa browser), **Loop Video**, at **Seconds** (ang tagal, nakatago kapag naka-loop). I-save ang file at ulitin para sa slideshow.
3. I-click ang **Save** sa aksyon. Lalabas ito sa ilalim ng seksyon kasama ang uri nito, preview ng nilalaman, at bilang ng file.
4. Gamitin ang up at down arrow para ayusin muli ang mga seksyon at aksyon. I-click ang pangalan ng seksyon o aksyon para i-edit o burahin ito.

### OLF File {#olf-file}

- **Upload** -- I-load ang umiiral nang `.json` feed mula sa iyong computer papunta sa builder.
- **Download** -- I-save ang kasalukuyang feed bilang `olf.json`.
- **Print Preview** -- Buksan ang parehong print dialog na ginagamit ng mga simbahan, kasama ang mga format na **Lessons.church**, **Color Coded**, at **Script**.
- **Play Media** -- Patakbuhin sa Presenter Mode ang mga file ng bawat aksyong Play para tingnan kung gumagana ang mga URL.

Ipinapakita sa ibaba ng mga button ang JSON ng kasalukuyang feed, at nag-a-update ito habang nag-e-edit ka.

### Pag-load ng feed sa pamamagitan ng URL {#loading-a-feed-by-url}

Idagdag ang `?feedUrl=` na sinusundan ng naka-encode na feed URL para direktang buksan ang naka-host na feed, halimbawa `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. Ito ang ginagawa ng item na **Export to OLF** sa menu na **Share** ng aralin at ng button na **Preview / Print** sa iskedyul. Hindi nababago ng pag-e-edit sa na-load na feed ang pinanggalingan nito; i-download ito para mapanatili ang mga pagbabago mo.

## Open Lesson List Builder {#open-lesson-list-builder}

Buksan ang `https://lessons.church/tools/oll` para buuin ang catalog na inilalathala ng external provider sa API URL nito.

1. I-click ang **+ Program** at ilagay ang **Id**, **Name**, **Image**, at **Description** (markdown). Dapat natatangi ang mga id sa loob ng iyong catalog at mananatiling pareho sa paglipas ng panahon, dahil iniimbak ito ng mga iskedyul ng simbahan.
2. Sa row ng programa, i-click ang **+ Study** at punan ang parehong apat na field.
3. Sa row ng pag-aaral, i-click ang **+ Lesson**. Bukod sa **Id**, **Name**, **Image**, at **Description**, may mga field ang aralin para sa **Parent take-home**: **Bottom line**, **Verse**, **Question**, at **Optional note** (markdown). Iwanang blangko ang mga ito kung wala kang maibibigay para sa mga magulang.
4. Sa row ng aralin, i-click ang **+ Venue** at ilagay ang **Id**, **Name**, at **API Url** ng venue, ang address na nagbabalik ng OLF feed ng venue na iyon.
5. Ayusin muli ang alinmang antas gamit ang mga arrow; i-click ang pangalan para i-edit o burahin ito.
6. Sa ilalim ng **OLL File**, i-click ang **Download** para i-save ang `lessons.json`, o ang **Upload** para ipagpatuloy ang pag-e-edit ng naka-save na catalog. Gumagana rin dito ang `?feedUrl=`.

I-host ang na-download na file sa isang public na URL at ibigay ang URL na iyon sa mga simbahan bilang **API URL** ng provider (tingnan ang [Third-Party Providers](./third-party-providers.md)).

:::warning
Parehong buong nasa browser mo gumagana ang dalawang tool. Walang naii-save sa Lessons.church; kapag na-reload ang pahina, mawawala ang hindi pa nase-save na gawa, kaya madalas na mag-download.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Open Lesson Format](./open-lesson-format.md) -- Specification na field by field
- [Third-Party Providers](./third-party-providers.md) -- Paano idinaragdag ng simbahan ang iyong catalog
- [Volunteer Guides](../presenting/volunteer-guides.md) -- Ang mga format ng print sa Print Preview
