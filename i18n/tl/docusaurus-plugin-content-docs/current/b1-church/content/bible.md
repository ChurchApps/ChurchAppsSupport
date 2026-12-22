---
title: "Pagbasa ng Bibliya sa B1.church"
sidebar_label: "Bibliya"
description: "Basahin ang Kasulatan sa Bible reader ng B1.church, na may mga kontrol sa aklat, kabanata, at salin, at isang Bible page para sa araw-araw na pagbasa."
---

# Bibliya

<div class="article-intro">

Kasama sa B1.church ang built-in na Bible reader para mabasa mo ang Kasulatan nang hindi umaalis sa site. Naka-embed ang reader nang direkta sa pahina, kaya mabilis mong maa-access ang anumang talata kasabay ng iba mo pang kagamitan sa simbahan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Hindi kailangang mag-log in para gamitin ang Bible reader. Bukas sa publiko ang Bible page.
- Dapat nagdagdag ang iyong simbahan ng Bible page sa navigation ng kanilang site.

</div>

## Pagbasa ng Bibliya {#reading-the-bible}

1. Pumunta sa pahinang **Bible** mula sa navigation ng site ng iyong simbahan.
2. Bubukas ang reader sa Genesis 1 bilang default, o sa talatang nasa link.
3. Gamitin ang mga kontrol sa navigation sa loob ng reader para lumipat sa ibang aklat, kabanata, o talata.

Pinapagana ng **YouVersion** ang Bible reader at nagbibigay sa iyo ng access sa malawak na pagpipilian ng mga salin ng Bibliya sa maraming wika.

## Pag-navigate sa Mga Talata {#navigating-passages}

Nagbibigay ang naka-embed na reader ng mga kontrol para sa paglipat sa Kasulatan. Maaari kang:

- Mag-browse sa isang partikular na aklat ng Bibliya
- Tumalon sa isang partikular na kabanata
- Mag-scroll sa mga talata sa loob ng isang kabanata
- Lumipat sa ibang salin ng Bibliya gamit ang version selector
- Sa website ng iyong simbahan, gamitin ang mga button na **Previous Chapter** at **Next Chapter** sa itaas ng teksto para isa-isang tingnan ang mga kabanata ng isang aklat

Pinupuno ng reader ang content area ng pahina, kaya maluwag kang makakabasa.

:::tip
Sa member portal (`/mobile/bible`), naaalala sa device na iyon ang napili mong aklat, kabanata, at salin, kaya magbubukas muli ang reader kung saan ka huminto. Nagsisimula ang website reader sa Genesis 1, maliban kung may pinangalanang talata ang link (tingnan ang [Pag-link sa Isang Talata](#linking-to-a-passage)).
:::

Kung hindi ma-load ng reader, sasabihin ito ng pahina at mag-aalok ng button para magbasa sa Bible.com sa halip. Sinasabi ng member portal ang "The in-app reader failed to load. You can still open the Bible in your browser." na may mga button na **Open Bible.com** at **Open Biblia.com**, sinusunod nito ang light o dark theme ng app, at nagsisimula sa kabanata 1 ang bagong piniling aklat.

:::tip
Maaari mong i-bookmark ang Bible page sa iyong browser para mabilis itong mabalikan para sa araw-araw mong pagbasa. Ipares ito sa [Verse of the Day](./verse-of-the-day.md) para sa pang-araw-araw na inspirasyon mula sa Kasulatan.
:::

## Pag-link sa Isang Talata {#linking-to-a-passage}

Maaari kang mag-link nang direkta sa isang talata mula sa isang pahina, sermon, event, o listahan ng memory verse. Idagdag ang talata sa dulo ng link ng pahina ng Bible:

- Website: `https://yourchurch.b1.church/bible?book=REV&chapter=21&verse=5-7`
- Member portal: `https://yourchurch.b1.church/mobile/bible?book=JHN&chapter=3&verse=16`

| Bahagi | Ano ang ginagawa nito |
| --- | --- |
| `book` | Ang tatlong-karakter na code ng aklat mula sa talahanayan sa ibaba, gaya ng `REV` o `1CO`. |
| `chapter` | Ang numero ng kabanata. Kung wala ito, magbubukas ang reader sa kabanata 1. |
| `verse` | Opsyonal. Isang talata (`16`) o isang saklaw (`5-7`). Ipinapakita ng reader ang unang talata at binibigyan ng kulay ang saklaw. |
| `version` | Opsyonal. Ang numero ng salin ng YouVersion, ang numerong nasa kasunod ng `/bible/` sa link ng Bible.com (halimbawa `59` sa `bible.com/bible/59/REV.21.ESV`). Kung wala ito, gagamitin ng website ang default nitong salin, at ang sarili namang salin ng miyembro ang gagamitin ng member portal. |

Sa member portal, ang naka-link na talata ay nagiging huling talatang nabasa ng miyembro sa device na iyon.

| | | | | | |
| --- | --- | --- | --- | --- | --- |
| GEN Genesis | EXO Exodo | LEV Levitico | NUM Bilang | DEU Deuteronomio | JOS Josue |
| JDG Mga Hukom | RUT Ruth | 1SA 1 Samuel | 2SA 2 Samuel | 1KI 1 Mga Hari | 2KI 2 Mga Hari |
| 1CH 1 Mga Cronica | 2CH 2 Mga Cronica | EZR Ezra | NEH Nehemias | EST Esther | JOB Job |
| PSA Mga Awit | PRO Mga Kawikaan | ECC Eclesiastes | SNG Awit ng mga Awit | ISA Isaias | JER Jeremias |
| LAM Mga Panaghoy | EZK Ezekiel | DAN Daniel | HOS Oseas | JOL Joel | AMO Amos |
| OBA Abdias | JON Jonas | MIC Miqueas | NAM Nahum | HAB Habacuc | ZEP Sofonias |
| HAG Hagai | ZEC Zacarias | MAL Malakias | MAT Mateo | MRK Marcos | LUK Lucas |
| JHN Juan | ACT Mga Gawa | ROM Roma | 1CO 1 Corinto | 2CO 2 Corinto | GAL Galacia |
| EPH Efeso | PHP Filipos | COL Colosas | 1TH 1 Tesalonica | 2TH 2 Tesalonica | 1TI 1 Timoteo |
| 2TI 2 Timoteo | TIT Tito | PHM Filemon | HEB Hebreo | JAS Santiago | 1PE 1 Pedro |
| 2PE 2 Pedro | 1JN 1 Juan | 2JN 2 Juan | 3JN 3 Juan | JUD Judas | REV Apocalipsis |

## Availability {#availability}

Ang Bible page ay isang built-in na feature ng content ng B1.church. Kung wala kang makitang link na **Bible** sa navigation ng iyong simbahan, maaaring hindi ito idinagdag ng administrator ng simbahan sa menu ng site. Makipag-ugnayan sa administrator ng iyong simbahan para hilingin ito.
