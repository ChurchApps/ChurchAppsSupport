---
title: "Pangangasiwa ng Server"
description: "Para sa Server.Admin lang: i-reset ang two-factor sign-in, mag-impersonate ng account, mag-moderate ng Commons, at aprubahan ang church email sa B1 Admin."
---

# Pangangasiwa ng Server

<div class="article-intro">

Ang mga feature ng pangangasiwa ng server sa ChurchApps ay available lang sa mga user na may permisong **Server.Admin**. Ginagamit ang mga kasangkapang ito para sa operasyon ng platform, suporta, at troubleshooting sa lahat ng simbahan sa sistema.

</div>

:::warning Limitado ang Access
Ang mga feature na inilalarawan sa pahinang ito ay nangangailangan ng permisong **Server.Admin** at hindi available sa karaniwang church administrator. Para lang ito sa mga operator ng platform at staff ng suporta.
:::

## Pag-access sa Server Admin

Maaaring i-access ng mga user na may permisong Server.Admin ang server admin panel mula sa B1 Admin:

1. Mag-log in sa [admin.b1.church](https://admin.b1.church)
2. Buksan ang [Jump menu](../b1-admin/introduction.md#getting-around-with-the-jump-menu), palawakin ang **Settings**, at i-click ang **Server Admin**. (Maaari ka ring dumiretso sa `admin.b1.church/admin`.)
3. Ang panel ng Server Admin ay naglilista ng mga seksyon nito sa kaliwang bahagi sa tatlong grupo: **Directory** (Churches, Users, Impersonate User), **Operations** (Today, Background Jobs, Commons, Scorecard), at **System** (Translation Lookups, Server Health, Database Migrations)

## Ngayon {#today}

Ipinapakita ng seksyong **Today** kung sino ang kailangang asikasuhin ngayon. Sa ngayon, isa sa anim nitong kahon ang ginagamit: **Scheduled jobs**. Ang iba ay nagsasabing **Not watched yet**.

Ang **Scheduled jobs** ay nagpapakita ng **All ran on time**, o kung ilang job ang kailangang pansinin. Nakalista sa ilalim ng mga kahon ang mga job na huminto o paulit-ulit na nabibigo, bawat isa kasama kung saan ito tumatakbo (**AWS** o **GitHub**) at huling tagumpay nito. Kapag nabigo mismo ang pagsusuri, sasabihin ng kahon na **Couldn't check** o **Couldn't check GitHub**, para hindi kailanman magmukhang magandang balita ang nabigong pagsusuri. Nagre-refresh ang page kada 5 minuto.

Sinusuri lamang ang mga GitHub job sa production server ng ChurchApps, na nagpapadala rin ng email sa support nang isang beses kapag may huminto sa pagtatagumpay. Galing ang data sa [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health).

## Pag-reset ng Two-Factor Sign-In

Kung naka-on ang [two-factor sign-in](../b1-admin/profile/managing-profile.md#two-factor-sign-in) ng isang user at nawala na niya ang telepono at ang backup code, maaaring i-off ito ng server admin:

1. Buksan ang seksyong **Users** ng Server Admin panel at hanapin ang user.
2. Ang mga user na may two-factor sign-in ay nagpapakita ng badge na **Two-factor on**. I-click ang **Reset 2FA** sa tabi nito.
3. Kumpirmahin ang prompt. Gawin lang ito pagkatapos mong makumpirma kung sino ang kausap mo.

Maaari nang mag-log in ang user gamit lang ang kanyang password at i-set up ulit ang two-factor sign-in mula sa kanyang profile. Naitatala sa audit log bilang `mfa_reset` ang mga reset. Ang endpoint ay `POST /membership/users/mfa/reset/:userId` at nangangailangan ng Server.Admin.

## User Impersonation

Pinapayagan ng feature na impersonation ang mga server admin na mag-log in bilang ibang user para sa suporta at troubleshooting. Kapaki-pakinabang ito kapag nag-iimbestiga ng isyung iniulat ng user o tumutulong sa mga simbahan na i-configure ang kanilang sistema.

### Paano I-impersonate ang User

1. Buksan ang seksyong **Impersonate User** ng Server Admin panel
2. Ilagay ang pangalan o email address ng user sa search field
3. I-click ang **Search** o pindutin ang Enter
4. Mula sa mga resulta ng paghahanap, i-click ang user na gusto mong i-impersonate
5. Kumpirmahin ang impersonation sa dialog na lilitaw
6. Made-log in ka bilang user na iyon at ire-redirect sa kanyang account

### Mahahalagang Paalala

- Gumagawa ang impersonation ng bagong session na may mga permiso at access sa simbahan ng target na user
- Nagtatapos ang orihinal mong admin session kapag nag-impersonate ka ng ibang user
- Lahat ng aksyong gagawin habang naka-impersonate ay naitatala sa audit trail
- Para bumalik sa iyong admin account, mag-log out at mag-log in ulit gamit ang iyong mga kredensyal
- Gamitin ang impersonation lang kung kinakailangan para sa suporta, at laging ipaalam sa mga user kapag ina-access ang kanilang account para sa suporta

### API Endpoint

Sinusuportahan ng feature na impersonation ang endpoint na `/users/:userId/impersonate` sa Membership API. Tingnan ang [Membership Endpoints](/docs/developer/api/endpoints/membership#users) para sa mga teknikal na detalye.

### Mga Konsiderasyon sa Seguridad

- Nangangailangan ng permisong Server.Admin ang impersonation -- ibigay lang ang permisong ito nang matipid at sa mga pinagkakatiwalaang operator ng platform
- Naitatala ang lahat ng pangyayari ng impersonation kasama ang ID ng admin user at ID ng target user
- Hindi inaabisuhan ang mga simbahan kapag nangyari ang impersonation, kaya magtatag ng malinaw na patakaran kung kailan at paano gagamitin ang feature na ito
- Isaalang-alang ang pagdodokumento ng mga pangyayari ng impersonation sa iyong support ticket system para sa pananagutan

## Commons Moderation

Ang Commons ang shared na moderation queue para sa content na isinumite ng mga user sa iba't ibang produkto -- ang mga awit ng WorshipCommons, mga aralin ng Lessons.church, mga template ng FreeShow, at mga template ng website builder ng B1 ay dumadaan lahat sa parehong queue sa halip na sa hiwalay na per-product na review tool.

### Pag-access sa Commons

1. Piliin ang **Commons** sa kaliwang listahan ng Server Admin panel.
2. Makikita mo ang tatlong sub-tab: **Queue**, **Reports**, at **Assets**.

Maaari ring makita ng limitadong role na **music editor** ang tab na Queue, pero hinaharangan ito sa pag-apruba ng mga isinumiteng nagbabago ng mga karapatan o lisensya ng awit.

### Queue

Inililista ng Queue ang bawat nakabinbing isinumite sa lahat ng produkto, na maaaring i-filter ayon sa produkto at uri ng asset. Ipinapakita ng bawat row kung ang isinumite ay bagong asset, pag-edit ng orihinal nitong may-akda, o pag-edit ng third party, kasama ang track record ng approval ng nagsumite at kung gaano na katagal naghihintay ang isinumite (minamarkahan kapag lumampas na sa 72 oras).

I-click ang **Review** para buksan ang drawer na may field-level na diff, preview ng file, at naka-embed na read-only na preview ng item. Gamitin ang mga keyboard shortcut na **a**/**r** para mag-approve o mag-reject, at **j**/**k** para lumipat sa susunod o nakaraang isinumite nang hindi umaalis sa drawer. Ang pag-reject ay nangangailangan ng pagpili ng dahilan (halimbawa quality, duplicate, licensing, ccli, ai, o off-topic) at isang note.

### Reports

Hinahawakan ng tab na Reports ang mga ulat ng copyright at policy/quality na isinampa laban sa mga na-publish nang asset, na hinati sa magkahiwalay na pila ng Copyright at Policy & Other, kasama ang kasaysayang Resolved. I-claim ang isang ulat para simulang asikasuhin ito, pagkatapos i-resolve ito gamit ang isang resolution (upheld, dismissed, o duplicate) at isang action (none, unpublish, o remove).

### Assets

Ang tab na Assets ay isang nahahanap na browser ng na-publish na content na may mga aksyong **Feature** ng isang asset (itinatampok ito sa home page ng produkto), **Unpublish**/**Republish** ito, o **Remove** ito (may copyright o policy na dahilan).

Para sa mga awit partikular, dito rin nagiging **Sunday-ready** ang isang awit, ang badge na nakikita ng mga simbahan dito sa song search ng B1 Admin: binubuksan ng reviewer ang asset at minamarkahan ang bawat na-publish na key bilang **Listened** kapag napakinggan na niya ito at nakumpirma na naroon ang score, chords, at slides. Nagiging Sunday-ready lang ang isang awit kapag na-check off na ang bawat key.

:::info
Para sa staff lang ang moderation ng Commons -- hindi kailanman nakikita ng mga indibidwal na simbahan ang queue na ito. Ang tanging lugar kung saan hinahawakan ng B1 Admin ng isang indibidwal na simbahan ang datos ng Commons ay ang seksyong "WorshipCommons — free" ng [paghahanap ng awit](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons), na nagpapakita lamang ng mga nai-publish na awit.
:::

### Mga manunulat {#writers}

Ikinokonekta ng tab na Writers ang ChurchApps account ng isang songwriter sa kanilang writer page sa WorshipCommons. Maghanap ng manunulat, pagkatapos i-click ang **Link account** at piliin ang account, o **Unlink** para alisin ang koneksyon. Maaaring i-edit ng naka-link na account ang bio, mga link, at support link ng writer page. Gamitin ito para sa mga co-writer: ang wala pang writer record ay maaaring i-link sa pamamagitan ng buong credit name nito.

Tingnan ang pahinang [Content Commons architecture](/docs/developer/architecture/commons) para sa pinagbabatayang data model at lifecycle ng isinumite.

## Group Email Approval

Hindi maaaring magpadala ang mga simbahan ng email na sinulat ng simbahan (group email, follow-up ng form, workflow email, at imbitasyon ng account) hangga't hindi ito inaaprubahan ng server admin. Pinipigilan nito ang mga simbahang nairehistro ng bot na gamitin ang shared na sending address ng ChurchApps para sa spam.

1. Piliin ang **Churches** sa kaliwang listahan ng Server Admin panel.
2. Bawat simbahan ay nagpapakita ng chip na **Group Email**: **Approved** (berde) o **Not approved** (naka-outline).
3. I-click ang chip at kumpirmahin para aprubahan ang simbahan, o bawiin ang approval.

Humihiling ng approval ang staff ng simbahan gamit ang butones na **Request review** sa Send Email dialog ng B1 Admin. Ipinapadala ang request sa support address at inililista ang pangalan ng simbahan, ID, petsa ng registration, lokasyon, at kung sino ang humiling. Isang request kada linggo ang maaaring ipadala ng simbahan. Tingnan ang [Church-authored email limits](/docs/developer/architecture/notifications#church-authored-email-limits) para sa araw-araw na allowance at sa awtomatikong pag-pause dahil sa bounce at reklamo.

## Scorecard {#scorecard}

Pumalit ang seksyong **Scorecard** sa Usage Trends. May isang row ito para sa bawat isa sa huling 12 buong buwan:

- **Signed In** -- mga simbahang may nag-sign in sa B1 Admin, B1, Lessons.church, o FreePlay, na may bilang para sa bawat produkto. Kasama rin ang mga FreePlay TV.
- **FreeShow** -- isang pagtantya, dahil walang login ang FreeShow: mga computer na nagbukas nito sa buwang iyon, mula sa Google Analytics, na hinati sa 3.
- **Active Churches** -- mga simbahang naka-sign in kasama ang pagtatantya ng FreeShow.
- **Countries** -- kung nasaan ang mga simbahang naka-sign in.
- **New That Stayed** -- sa mga simbahang nagpatala sa buwang iyon, ilan ang nag-sign in sa 5 o higit pang araw sa unang 90 araw nila. Walang laman ito hanggang makumpleto ng lahat ng mga ito ang kanilang 90 araw.
- **Cost Per Church** at **Equivalent Per Church** -- magkano ang gastos sa paglilingkod sa bawat aktibong simbahan, kasama ang halagang babayaran ng isang karaniwang simbahan para sa katulad na mga tool.

Ituro ang isang may salungguhit na numero para makita kung paano ito kinuwenta. Ang **What the numbers mean**, sa ilalim ng talahanayan, ay nagpapaliwanag sa bawat column. Nananatiling walang laman ang mga column na nakadepende sa FreeShow hanggang sa maikonekta ang Google Analytics sa server.

## Ulat ng Mga Bagong Simbahan {#new-churches-report}

Para makita kung ilang bagong simbahan ang patuloy na gumagamit ng B1, buksan ang `/admin/report/newChurches` sa B1 Admin. Walang menu item para dito. Pumili ng **Start Date** at isang **Application**, at ipinapakita ng ulat, para sa bawat buwan:

- ilang simbahan ang nag-sign up
- ilan ang bumalik sa ibang araw
- ilan ang nag-log in sa 5 o higit pang araw
- ilan ang nag-log in sa mas huling buwan

Laging mukhang mababa ang pinakabagong buwan, dahil kaunti pa lang ang panahong nagkaroon ang mga simbahang iyon para bumalik.

## Mga Database Migration {#database-migrations}

Wala nang mapamamahalaan ang tab na **Database Migrations**. Sariling mga file ng database ang iniimbak at ina-upgrade ng Api (tingnan ang [Schema Changes](/docs/developer/api/database#schema-changes)). Ang tanging makikita sa tab ay ang tala na "SQLite databases are upgraded automatically when the server opens them. No manual migration is required."

Sumasagot pa rin ang `GET /membership/serverHealth/migrations`, na may `storage: "sqlite"` at walang lamang listahan ng `modules`. Tinanggal na ang mga route na nagpapatakbo, nagde-detect, o nagtatala ng migration.

## Pagdelega ng Server Admin Access sa mga Konektadong App {#oauth-delegation}

Ang mga app na nakakonekta sa pamamagitan ng OAuth (gaya ng [Claude connector](/docs/b1-admin/integrations/claude)) ay hindi tumatanggap ng iyong **Server.Admin** permission bilang default. Kapag nag-connect ang isang server admin ng self-registered na app, nagdadagdag ang consent page ng B1 Admin ng checkbox na **Grant full server admin access**. Kapag na-tsek ito, ibibigay ng app ang lahat ng iyong permission sa simbahan at mga server-wide admin right, kasama ang mga pagbabagong nakakaapekto sa ibang simbahan. Hanggang 15 minuto lamang ang tagal ng mga access token nito, at mabibigo ang pag-renew sa sandaling mawala sa iyo ang **Server.Admin**. I-enable lamang ito para sa app na pinagkakatiwalaan mo. Tingnan ang [Server Admin Delegation](/docs/developer/api/connected-apps#server-admin-delegation) para sa buong panuntunan.

## Mga Kaugnay na Pahina

- [Authentication at Permissions](/docs/developer/api/endpoints/authentication) -- Modelo ng permiso at JWT authentication
- [Membership Endpoints](/docs/developer/api/endpoints/membership) -- API para sa pamamahala ng user at simbahan
- [Audit Log](/docs/b1-admin/reports/audit-log) -- Tingnan ang mga log ng aktibidad para sa isang simbahan
- [Content Commons Architecture](/docs/developer/architecture/commons) -- Shared na asset model at lifecycle ng moderation
