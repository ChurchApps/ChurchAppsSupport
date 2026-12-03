---
title: "Pag-browse ng mga Sermon sa Iyong B1.church Website"
sidebar_label: "Mga Sermon"
description: "Mag-browse at manood ng mga naitalang sermon mula sa library ng iyong simbahan sa site ng B1.church, nakapangkat sa mga serye o playlist. Hindi kailangang mag-log in."
---

# Mga Sermon

<div class="article-intro">

Hinahayaan ka ng pahinang Sermons na mag-browse at manood ng mga naitalang sermon mula sa iyong simbahan. Ipinapakita ang library ng sermon ng iyong simbahan gamit ang itsura at layout na naka-configure ng iyong simbahan, kaya magtutugma ang hitsura at dating nito sa branding ng iyong simbahan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Hindi kailangang mag-log in para tingnan ang mga sermon. Bukas sa publiko ang pahinang Sermons.
- Dapat nakapagdagdag na ang iyong simbahan ng content ng sermon sa pamamagitan ng admin portal nito.

</div>

## Pag-browse ng Mga Sermon sa Website {#browsing-sermons-on-the-website}

1. Pumunta sa pahinang **Sermons** mula sa navigation ng site ng iyong simbahan.
2. Bumubukas ang pahina sa **Playlists**: isang card para sa bawat serye ng sermon ng iyong simbahan, kasama ang larawan at pamagat nito.
3. I-click ang isang playlist para makita ang mga sermon dito, bawat isa ay may larawan at pamagat.
4. I-click ang isang sermon para i-play ito sa pahina (ang sermon na walang video link ay magbubukas ng mga detalye nito nang walang player).

Ibinabalik ka ng mga button sa itaas ng listahan (**Playlists**, pagkatapos ang pangalan ng playlist, pagkatapos ang pamagat ng sermon) ng isang hakbang pabalik. Maaaring pumili ang iyong simbahan ng ibang layout para sa pahina ng sermon nito -- grid o listahan ng mga sermon, o ang pinakabagong sermon na naka-feature sa tuktok -- na may button na **Back** pagkatapos mong mag-play ng isa. Maaaring naka-host ang mga sermon na video sa mga platform gaya ng YouTube, Vimeo, o Facebook.

Bawat sermon ay may sariling pahina sa `/sermons/` kasunod ng ID ng sermon, na maaari mong ibahagi o i-bookmark. Ipinapakita nito ang video (o audio player para sa audio-only na sermon), ang pangalan ng serye, ang pamagat, ang petsa, at ang paglalarawan. Sa ilalim ng player, ang **Share** ay nagpapadala ng address ng pahina ("Link copied to clipboard" kung hindi kayang mag-share ng device mo), at ang sermon na may **Audio File URL** ay nagpapakita rin ng **Download audio**, na sine-save ang audio file sa ilalim ng pamagat ng sermon sa isang click, kahit na ang audio ay naka-host sa iyong podcast service at hindi na-upload sa B1.

Para laging maabot ang pinakabagong sermon, gamitin ang `/sermons/latest` sa site ng iyong simbahan (halimbawa, `https://yourchurch.b1.church/sermons/latest`). Binubuksan nito ang pahina ng sermon na may pinakabagong petsa ng publish, kaya laging updated ang parehong link tuwing linggo. Kung wala pang sermon ang iyong simbahan, ang pahina ng Sermons ang bubukas.

Ang sermon na walang sariling larawan ay nagpapakita ng larawan ng serye nito (playlist) sa halip, sa pahina nito, sa link preview kapag ibinahagi ang pahina, at sa member portal.

:::info Podcast feed
Ang mga sermon ng iyong simbahan ay inilalathala rin bilang podcast (RSS) feed. Mahahanap ito ng mga podcast app at feed reader mula sa pahina ng alinmang sermon. Itinatakda ito ng staff sa ilalim ng [Podcast Feed](../../b1-admin/sermons/podcast-feed.md).
:::

## Mga Sermon sa Member Portal {#sermons-in-the-member-portal}

Ang screen na **Sermons** sa member portal (`/mobile/sermons`) ay nakaayos bilang isang pahina na may mga seksyon:

- **Watch latest** sa itaas ay nagbubukas ng pinakabagong sermon. Kapag live ang iyong simbahan, nagiging **Watch Live** ito at binubuksan ang [live stream](./live-streaming.md).
- **Latest** -- ang pinakabagong sermon kasama ang larawan, serye, petsa, at haba nito.
- **Live** -- ipinapakita kapag may live na stream o magsisimula sa loob ng susunod na 24 na oras, kasama ang oras ng susunod na serbisyo. I-tap ito para buksan ang stream.
- **Live** rows ay nagpapakita ng description ng sermon ng serbisyo na may pulang badge na **Live** habang live ito, o "Next service ·" at ang oras kung hindi.
- **Recent** -- ang susunod na tatlong sermon. I-tap ang **All sermons** para makita ang bawat sermon, i-filter ayon sa taon gamit ang year pills (lumalabas kapag higit sa isang taon ang sakop; nililinis ng **All** ang filter), o maghanap ng mga pamagat at paglalarawan sa lahat ng taon ("No sermons match your search." kapag walang tumutugma).
- **Series** -- ang tatlong pinakabagong serye ng iyong simbahan, kasama ang bilang ng sermon ng bawat isa. I-tap ang **All series** para sa buong listahan, o i-tap ang isang serye para buksan ito: ipinapakita ng series page kung ilang sermon ang nilalaman nito at inililista ang mga sermon nito mula pinakabago, kaya nasa tuktok ang pinakabago. Binubuksan ng **Play from start** ang pinakaunang (pinakamatandang) sermon ng serye, para masundan mo pa rin ang isang teaching series nang sunud-sunod.

I-tap ang isang sermon para buksan ito. Naka-link sa serye ang pangalan ng serye sa ilalim ng pamagat. I-tap ang larawan o ang **Watch Sermon** para i-play ito, ang **Share** para magpadala ng link ng video mismo (o ng address ng pahina para sa audio-only na sermon -- "Link copied to clipboard" kung hindi kayang mag-share ng device mo), o ang **Open Link** para buksan ang video sa sarili nitong site (naka-disable kapag walang video link). Ang sermon na may **Audio File URL** ay nagpapakita rin ng **Listen**, na nagpapatugtog ng audio mismo sa app, at **Download audio**, na sine-save ang episode sa iyong telepono; ang mga audio-only na sermon ay minamarkahang **Audio** sa mga listahan ng sermon. Kung naglalathala ang iyong simbahan ng mga sermon bilang podcast, maaaring i-import ng admin ang mga episode bilang audio sermon gamit ang [Bulk Import](../../b1-admin/sermons/bulk-import.md#importing-podcast-episodes), para tumugtog ang podcast nang direkta sa tab na Sermons. Kapag nag-play ka ng video, humihinto ang audio at vice versa. Sa ibaba ay may seksyong **About** na may paglalarawan at listahang **In this series** ng hanggang tatlong ibang sermon mula sa serye, na may link na **All in series**.

:::tip
Kung naghahanap ka ng live broadcast sa halip na naitalang sermon, tingnan na lang ang pahinang [Live Streaming](./live-streaming.md).
:::

## Availability {#availability}

Available ang pahinang Sermons kapag nakapagdagdag na ang iyong simbahan ng content ng sermon sa pamamagitan ng admin portal nito. Kung wala kang makitang link na **Sermons** sa navigation ng iyong simbahan, maaaring hindi pa naka-configure ang feature na ito. Makipag-ugnayan sa administrator ng iyong simbahan para sa karagdagang impormasyon.
