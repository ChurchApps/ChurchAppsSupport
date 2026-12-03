---
title: "Mga Approval sa Calendar"
description: "Suriin ang mga nakabinbing kahilingan sa pag-book ng kuwarto at resource sa B1 Admin, tingnan ang mga conflict, i-approve o i-reject ang mga ito, at balikan ang mga nakaraang desisyon sa ilalim ng History."
---

# Mga Approval sa Calendar

<div class="article-intro">

Ang Approvals page ang lugar kung saan sinusuri at inaaksyunan ng mga administrator ang mga nakabinbing kahilingan sa pag-book ng kuwarto at resource, pati na ang mga calendar event na kailangan ng approval bago mailathala.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-configure ang mga kuwarto o resource na may **Approval Group** sa [Rooms & Resources](./rooms-resources.md)
- Kailangan mo ang **Edit Content** permission, o ang **Resolve Calendar Conflicts & Approvals** (parehong nasa **Content** section ng [Roles & Permissions](../settings/roles-permissions.md)). Kung walang **Edit Content**, hindi ipinapakita ang menu na **Calendars** -- buksan na lamang ang Approvals mula sa link ng mga nakabinbing approval sa **Dashboard** o sa approval email.

</div>

## Pagbubukas ng Approvals {#opening-approvals}

Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), i-expand ang **Calendars**, at i-click ang **Approvals**. Nakalista rito ang mga nakabinbing kahilingan sa pag-book at mga event na naghihintay ng pagrepaso. Gamitin ang mga button na **Pending** at **History** sa itaas para magpalipat-lipat sa pagitan ng mga kahilingang kailangan pa ng desisyon at ng mga nadesisyunan na.

## Mga Kahilingan sa Pag-book {#booking-requests}

Kapag may nag-book ng kuwarto o resource na may **Approval Group**, at hindi siya miyembro ng grupong iyon, lalabas ang kahilingan sa seksyong **Room & Resource Requests**. (Awtomatikong naaaprubahan ang mga booking ng mga miyembro ng Approval Group.) Nakakatanggap din ng digest email ang mga miyembro ng Approval Group na naglilista ng mga bagong nakabinbing kahilingan para sa kanilang grupo, kasama ang link sa pahinang ito; ipinapadala ang mga digest humigit-kumulang bawat kalahating oras, kaya maaaring sakupin ng isang email ang ilang kahilingan. Ipinapakita ng bawat row ang:

- Ang pangalan ng event at petsa/oras
- Ang kuwarto o resource na hinihiling (kasama ang dami para sa mga multi-unit na resource)
- **Requested by**, ang taong humiling, naka-link sa kanyang record
- Status badge na nagpapakita kung may conflict ang kahilingan

### Mga Indicator ng Conflict {#conflict-indicators}

Kung nagko-overlap ang isang kahilingan sa ibang booking o blockout para sa parehong kuwarto o resource, magpapakita ang status nito ng **Conflicts** badge; i-hover ito para makita ang mga detalye. Ang mga kahilingang walang overlap ay nagpapakita ng **No conflicts**. Maingat na suriin ang mga kahilingang may conflict bago i-approve ang alinman sa mga ito.

### Pag-approve o Pag-reject {#approving-or-rejecting}

I-hover ang isang kahilingan sa booking at i-click ang **Approve** o **Reject**. Aabisuhan ang humiling tungkol sa desisyon (tingnan ang [Pag-reject na May Dahilan](#rejecting-with-a-reason)), at may mensaheng "Booking approved." o "Booking rejected." na magkukumpirma nito. Ang mga naaprubahang booking ay naka-lock sa kuwarto o resource na iyon para sa event; ang mga na-reject na booking ay nagpapalaya ng slot para sa iba.

Ang bawat kahilingan sa booking ay mayroon ding **Edit**, na nagbubukas sa event na pinagmulan ng booking, at **Delete**, na nag-aalis lamang sa kahilingan ng kuwarto o resource na iyon pagkatapos mong kumpirmahin (mananatili ang event mismo). Kailangan ng **Delete** ang **Edit Content** permission. Nasa **History** din ang parehong aksyon.

Kapag na-click mo ang **Approve**, magbubukas ang dialog na **Approve booking** para maipublish mo rin ang event sa parehong hakbang:

1. Lagyan ng check ang **Publish to public calendar** para gawing pampubliko ang event sa calendar ng grupo nito. Iwanang walang check para i-approve ang booking nang hindi binabago ang visibility ng event.
2. Kapag may check na ang **Publish to public calendar**, maaari kang opsyonal na pumili ng curated calendar mula sa **Also add to calendar** para idagdag din ang event sa isa sa iyong [curated calendars](./curated-calendar.md). Iwanan sa **None** para laktawan ito. (Lumalabas lamang ang kahong ito kung mayroon kang **Edit Content** permission; ang **Resolve Calendar Conflicts & Approvals** lamang ay nakakapag-publish pero hindi nakakapagdagdag sa curated calendar.)
3. I-click ang **Approve**.

## Pag-reject na May Dahilan {#rejecting-with-a-reason}

Kapag na-click ang **Reject** sa booking o event request, magbubukas ang dialog na **Reject Request**, na nagtatanong ng "Are you sure you wish to reject this request?" at nag-aalok ng kahon na **Reason (optional)** (hanggang 500 characters).

1. I-type ang dahilan kung gusto mong malaman ng humiling kung bakit, halimbawa "Nire-refloor ang hall sa linggong iyon; subukan ang chapel." Iwanang blangko para ipadala ang desisyon nang mag-isa.
2. I-click ang **Reject**.

Makakatanggap ang humiling ng notification sa B1 app. Kapag walang dahilan, ganito ang nakasulat, halimbawa, *Your request for Fellowship Hall for "Youth Lock-In" was rejected.*; kapag may dahilan, ang tekstong itinype mo ang susunod pagkatapos ng desisyon, pagkatapos ng colon. Ganoon din ang notification para sa mga approval, na may *approved*. Naka-link ang notification sa pahinang **My Requests** ng miyembro.

## Mga Nakabinbing Event {#pending-events}

Ang mga event na hinihiling ng mga miyembro (halimbawa, mula sa **Request an Event** sa B1 app) ay lumalabas sa seksyong **Event Requests** kasama ang petsa, **Description**, at **Requested by**. I-click ang **Approve** para ipublish ang event: ang **Visibility** nito ay itatakda sa **Public** para lumitaw ito sa calendar ng grupo nito. I-click ang **Reject** para tanggihan ito; mananatili ang event pero itatakda sa **Private**, at aabisuhan ang miyembro, kasama ang iyong dahilan kung maglalagay ka nito (tingnan ang [Pag-reject na May Dahilan](#rejecting-with-a-reason)). I-click ang **Edit** para ayusin ang detalye ng kahilingan bago magdesisyon, o **Delete** para tuluyang alisin ito (pagkatapos kumpirmahin).

Kapag may nagsumite ng kahilingan, makakatanggap ng notification sa B1 ang mga taong maaaring mag-approve nito, halimbawa *Donald Clark requested an event: "Youth Retreat"*, na magbubukas sa pahinang ito. Sila ang mga may **Edit Content** o **Resolve Calendar Conflicts & Approvals** permission (o ang iyong Domain Admins, kung walang ibang may mga iyon), hindi kasama ang miyembrong humiling.

Walang grupo ang mga kahilingan ng miyembro, kaya ipinapakita ng editor ang **(no group)** sa **Group**. Maaari mong i-save ang mga pagbabago nang hindi pumipili ng grupo, o pumili ng isa kung kabilang ang event sa isang ministry. Maaari ring maglagay ang mga miyembro ng opsyonal na **Location** para sa mga event sa labas ng gusali ng simbahan, at lumalabas ito sa field na **Location** ng editor.

:::tip
Mag-set up ng Approval Group sa isang kuwarto sa [Rooms & Resources](./rooms-resources.md) para mangailangan ng approval para sa kuwartong iyon. Maaaring humiling ng kuwarto ang mga grupong may access kapag gumagawa ng event, at dumadaloy ang mga kahilingang iyon sa pahinang ito.
:::

## Pag-uusap Tungkol sa Kahilingan kasama ang Humiling {#discussing-a-request}

Para magtanong o pag-usapan ang mga detalye bago ka magdesisyon, i-click ang **Discuss** sa isang event request (sa **Pending** o **History**). Ipinapakita ng window na **Discuss request** ang pamagat ng event at kung sino ang humiling, at naglalaman ng thread ng mensahe sa pagitan ng mga calendar staff mo at ng miyembrong iyon. I-type ang mensahe mo at ipadala ito. Makikita ng miyembro ang thread sa ilalim ng **My Requests** sa B1 app at aabisuhan siya kapag sumagot ka. Kapag may mga mensahe na ang isang kahilingan, ipinapakita ng link nito kung ilan sila, halimbawa **Discuss (3)**.

- Ang humiling at ang mga staff na may **Edit Content** o **Resolve Calendar Conflicts & Approvals** permission lamang ang makakabasa o makakapagpost sa thread. Hiwalay ito sa staff notes ng event, kaya hindi kailanman ipinapakita ang mga iyon sa miyembro.
- Kapag sumagot ang miyembro, aabisuhan ang mga staff na nagpost sa thread at ang sinumang nag-approve o nag-reject ng kahilingan. Magbubukas ang notification sa pahinang ito na nakabukas na ang thread ng kahilingang iyon.
- Ang pag-uusap tungkol sa kahilingan ay hindi ito inaaprubahan o nire-reject. Gamitin ang **Approve** at **Reject** kapag handa ka na.

## Pagsulat ng Sarili Mong Tagubilin sa Kahilingan {#request-instructions}

Ang itaas ng pahinang **Request an Event** sa B1 app ay nagsasabing "Staff will approve each room and item." bilang default. Maaari mong palitan ang linyang iyon ng sarili mong alituntunin sa pag-book, mga panahon ng paunawa, o mga tuntunin.

1. Sa [Jump menu](../introduction.md#getting-around-with-the-jump-menu), i-expand ang **Mobile** at i-click ang **Member portal** (ang pahinang **Portal settings**). Kailangan mo ng permiso na **Edit Church Settings**.
2. Sa ilalim ng **Event request page**, i-type ang iyong teksto sa **Event request instructions** (hanggang 1,000 characters). Pinananatili ang mga line break.
3. I-click ang **Save** sa ibaba ng pahina.

Makikita ng mga miyembro ang iyong teksto sa itaas ng pahina sa susunod nilang pagbukas nito. Burahin ang laman ng kahon at i-save para bumalik sa default na linya. Tingnan ang [Requesting Events & Rooms](../../b1-church/events/requesting-events.md) para sa nakikita ng mga miyembro.

## Pagpapalit ng Taong Pinagkakahilingan {#changing-who-a-request-is-for}

Kung naglagay ka ng kahilingan para sa isang miyembro, halimbawa noong tumawag siya sa opisina, nakalista ito sa ilalim ng pangalan mo. I-click ang swap icon sa tabi ng pangalan sa ilalim ng **Requested by** (sa alinmang seksyon, sa **Pending** o **History**), hanapin ang miyembro, at i-click ang **Move to this person**. Ang buong kahilingan ay lilipat: ang event request at bawat booking ng kuwarto at resource dito. Matatanggap ng miyembro ang notification ng approve o reject, makikita niya ang kahilingan sa ilalim ng **My Requests** sa B1 app, at lalabas ito sa seksyon ng mga kahilingan sa kanyang person record. Ang paglipat ng kahilingan ay hindi nagbabago kung naaprubahan ito o hindi.

## History {#history}

Nananatili sa pahina ang mga naaprubahan at na-reject na kahilingan. I-click ang **History** sa itaas ng Approvals para makita ang mga ito; i-click ang **Pending** para bumalik sa mga bukas na kahilingan.

- Inililista ng **Room & Resource Requests** ang bawat nadesisyunang booking kasama ang event, kuwarto o resource, **Requested by**, badge na **Approved** o **Rejected**, at **Decided**, na nagpapakita kung sino ang nagdesisyon at kailan. Unang nakalista ang pinakabagong nadesisyunan.
- Inililista ng **Event Requests** ang bawat nadesisyunang event kasama ang description nito, **Requested by**, badge na **Approved** o **Rejected**, at **Decided**, na nagpapakita kung sino ang nagdesisyon at kailan. Ang mas lumang event request, na nadesisyunan bago pa magsimulang itala ito ng B1, ay nagpapakita ng gitling sa halip.

Maaari mong baguhin ang iyong desisyon mula sa History: ang naaprubahang kahilingan ay may aksyong **Reject**, at ang na-reject na kahilingan ay may aksyong **Approve**. Ang pag-reject sa event request na naaprubahan mo na ay aalisin ito sa pampublikong calendar. Maaari ring i-edit o burahin dito ang mga event request.

I-click ang pangalan sa ilalim ng **Requested by** para buksan ang record ng taong iyon.

## Mga Kaugnay na Artikulo {#related-articles}

- [Rooms, Resources & Scheduling](./rooms-resources.md) — i-configure ang mga kuwarto at resource na maaaring i-book
- [Creating Calendars](./creating-calendars.md) — pamahalaan ang mga calendar at event
- [Requesting Events & Rooms](../../b1-church/events/requesting-events.md) — paano nagsusumite ng mga kahilingan ang mga miyembro
