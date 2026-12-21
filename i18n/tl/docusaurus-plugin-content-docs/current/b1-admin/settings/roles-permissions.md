---
title: "Mga Tungkulin at Pahintulot"
description: "Mag-set up ng mga tungkulin sa B1 Admin para kontrolin kung ano ang nakikita at nababago ng staff at volunteer, mula sa donasyon at attendance hanggang sa mga tao at group."
---

# Mga Tungkulin at Pahintulot

<div class="article-intro">

Hinahayaan ka ng mga tungkulin (roles) na kontrolin kung ano ang maa-access ng iba't ibang user sa loob ng ChurchApps account mo. Maaari kang gumawa ng sariling tungkulin para sa staff, volunteer, at iba pang miyembro ng team, bawat isa ay may sariling antas ng access para mapanatiling ligtas ang iyong data.

</div>

## Training Video

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng Domain Admin access o tungkuling may pahintulot na mamahala ng mga tungkulin
- Magkaroon ng listahan ng mga miyembro ng team at ang mga lugar na kailangan nilang ma-access
- Suriin ang mga available na kategorya ng pahintulot sa ibaba para mapagplanuhan ang mga tungkulin mo

</div>

## Pag-access sa Mga Tungkulin

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas) at palawakin ang **Settings**.
2. I-click ang **Roles**.
3. Ipinapakita ng Roles page ang lahat ng tungkuling kasalukuyang tinukoy para sa simbahan mo. Ipinapakita ng column na **Members** kung ilang user ang nasa bawat tungkulin, at ang row na **(Everyone)** ay nagpapakita ng **All users**.

Kailangan ng Roles pages ang **View Roles and Users** na pahintulot; ang anumang pagbabago ay nangangailangan ng **Edit Roles and Users** (parehong nasa **People and Groups** section). Ang sinumang may **View Roles and Users** pero walang **Edit Church Settings** ay makikita pa rin ang **Settings** sa Jump menu, pero direktang bubukas ito sa Roles page na ito. Ang button na **Add role** at ang row na **(Everyone)** ay lumalabas lamang para sa mga taong kayang mag-edit ng tungkulin, at ang link na **Edit** sa row ng tungkulin ay nangangailangan din ng pahintulot na tingnan ang mga tao.

## Paggawa ng Tungkulin

I-click ang **Add role** sa itaas ng Roles page. Nag-aalok ang menu ng:

- **Add Custom Role** -- Bubukas ng **Edit Role** form sa ibabaw ng listahan. Maglagay ng **Role Name** at i-click ang **Save**. Walang pahintulot ang bagong tungkulin sa simula.
- **Add "Accounting" Role**, **Add "Church Staff" Role**, **Add "Content Admin" Role**, at **Add "Lessons Admin" Role** -- Mga handa nang tungkulin na may nakalagay nang makatwirang hanay ng pahintulot. Magtatanong ang B1 para kumpirmahin, pagkatapos gagawin ang tungkulin. Maaari mong baguhin ang mga pahintulot nito pagkatapos, gaya ng sinumang ibang tungkulin.

## Pagpapalit ng Pangalan o Pagbura ng Tungkulin

I-hover ang row ng tungkulin at i-click ang **Edit**. Sa **Edit Role** form, baguhin ang **Role Name** at i-click ang **Save**, o i-click ang **Delete** at kumpirmahin para alisin ang tungkulin. Hindi maaaring burahin ang tungkuling **Domain Admins**.

## Pag-unawa sa Page ng Isang Tungkulin

I-click ang pangalan ng tungkulin para buksan ang page nito. May dalawang panel ito:

- **Members** (kaliwa) -- Ang mga taong nasa tungkulin, kasama ang pangalan at email nila.
- **Edit Permissions** (kanan) -- Ang mga pahintulot na maaari mong ibigay sa tungkulin.

Ang row na **(Everyone)** ay nagbubukas ng page para sa mga pahintulot na nalalapat sa bawat user ng simbahan mo; wala itong listahan ng miyembro.

## Pagdaragdag ng Mga User sa Tungkulin {#adding-users-to-a-role}

1. Buksan ang tungkulin at i-click ang **Add** sa **Members** panel. Magbubukas ang **Add To** form para sa tungkuling iyon.
2. I-type ang pangalan o email sa search box at i-click ang search button.
3. I-click ang add button sa tabi ng tao. Agad siyang idadagdag sa tungkulin, at mag-aalok ang B1 na magpadala ng invite email para makapag-sign in sila.
4. Kung wala pa sa simbahan mo ang tao, i-click ang **Create New User** sa ilalim ng mga resulta ng paghahanap, ilagay ang kanilang **First Name**, **Last Name**, at **Email**, at i-click ang **Save**.

Para baguhin ang pangalan o email ng miyembro, i-click ang edit icon sa row nila.

## Pag-alis ng Mga User sa Tungkulin

1. Buksan ang tungkuling naglalaman ng user na gusto mong alisin.
2. Hanapin ang tao sa listahan ng **Members**.
3. I-click ang delete icon sa row nila at kumpirmahin.

Dapat laging may kahit isang Domain Admin ang simbahan mo, kaya hindi maaaring alisin ang huling miyembro ng **Domain Admins**. Ipinapakita ng B1 ang "At least one Domain Admin is required. Add another Domain Admin before removing this one." Ang tanging Domain Admin ay hindi rin maaaring umalis sa simbahan o burahin ang sarili nilang account hangga't walang ibang naidadagdag sa **Domain Admins**.

## Pag-configure ng Mga Pahintulot {#configuring-permissions}

Maaaring bigyan ng access ang bawat tungkulin sa mga tiyak na bahagi ng B1 Admin. Sa **Edit Permissions** panel, nakapangkat ang mga pahintulot sa mga section na maaari mong palawakin, gaya ng **Attendance**, **Content**, **Donations**, **Forms and Plans**, **Lessons**, **Messaging**, **People and Groups**, at **Tasks**. I-type sa **Filter permissions** box para ipakita lamang ang mga pahintulot na tumutugma.

Lagyan ng check o alisin ang check sa pahintulot para ibigay o bawiin ito sa tungkulin. Agad na sine-save ang bawat pagbabago; walang Save button. Tandaan na ang **Edit Church Settings**, na nagbubukas ng Settings page, ay nasa **Content** section. Ipinapakita ng bawat heading ng section kung ilan sa mga pahintulot nito ang hawak ng tungkulin, halimbawa **2 of 5**, at nag-a-update ang bilang habang naglalagay o nag-aalis ka ng check.

### Mga Pahintulot sa Donations

Ang **Donations** section ay may mga pahintulot na ito:

- **View Donation Summaries** -- makita ang Donations section, kasama ang mga page na Summary, Batches, Funds, Campaigns, at Giving Statements.
- **View Donations** -- makita ang mga indibidwal na donasyon, gaya ng mga regalo sa loob ng batch, at ang [Failed Gifts](../donations/failed-gifts.md) page.
- **Edit Donations** -- buong kontrol: magdagdag, mag-edit, at magbura ng mga donasyon at batch, [isara at buksang muli ang mga batch](../donations/batches.md#closing-and-reopening-a-batch), subukang muli ang mga nabigong gift, at magpatakbo ng [Import Missing Gifts](../donations/stripe-import.md).
- **Enter Donations** -- magdagdag ng mga batch, buksan ang mga ito, at magpasok, mag-edit, o magbura ng mga donasyon, pero sa mga batch lamang na bukas pa. Ang may ganitong pahintulot lamang ay hindi nakikita ang mga saradong batch, hindi makapagbura ng batch, hindi makapagsara o makapagbukas muli ng mga ito, hindi makapag-print o makapag-export ng listahan ng batch, at hindi makabago ng mga gift na pumasok sa pamamagitan ng online giving.
- **Edit Settings** -- pamahalaan ang mga setting ng donasyon.

Ang sinumang may **Enter Donations** pero walang **View Donation Summaries** ay nakikita lamang ang **Batches** sa ilalim ng **Donations**, kasama ang mga bukas na batch. Sapat na ang **Enter Donations** lamang para sa isang counting team na magbukas ng batch at makita ang mga gift na inilagay nila; iwanang naka-off ang **View Donations** para hindi nila makita ang mga saradong batch o kasaysayan ng pagbibigay ng sinuman. Tingnan ang [Who Can Change a Batch](../donations/batches.md#who-can-change-a-batch) para sa mga detalye, at ang [Who Can See What](../donations/index.md#who-can-see-what) para sa bawat page ng Donations.

### Mga Pahintulot sa Content

Sakop ng **Content** section ang website, sermon, calendar, at registration:

- **Edit Content** -- i-edit ang mga page ng website, block at itsura, calendar at event, nabigasyon ng member portal, at push notification. Karamihan sa mga Calendar at Website page ay nangangailangan ng pahintulot na ito.
- **Edit Services** -- pamahalaan ang mga oras ng live stream at mga setting ng stream sa ilalim ng Sermons. Iba ito sa **Edit Services** sa **Attendance** section, na kumokontrol sa setup ng attendance (campus, service, at oras ng service); suriin ang heading ng section kapag ibinibigay ito.
- **View Registrations** at **Edit Registrations** -- basahin ang roster ng sign-up ng isang event, o magtala rin ng bayad, refund, at pagkansela. Tingnan ang [Managing Registrations](../calendars/managing-registrations.md).
- **Resolve Calendar Conflicts & Approvals** -- aprubahan o tanggihan ang mga request sa kuwarto, resource, at event sa [Approvals](../calendars/approvals.md) page.
- **Edit Church Settings** -- binubuksan ang Settings page, kasama ang mga campus, [customization packs](./customizations.md) (custom fields), at [Batches](./batches.md).

### Saan Ipinaliliwanag ang Mga Pahintulot ng Bawat Bahagi

Maraming seksyon ng site na ito ang eksaktong naglilista kung aling mga button ang ina-unlock ng bawat pahintulot:

- [The Group Page -- Who Can Do What](../groups/group-page.md#who-can-do-what)
- [Form Access & Permissions](../forms/form-access.md)
- [Attendance -- Who Sees What](../attendance/index.md#who-sees-what)
- [Donations -- Who Can See What](../donations/index.md#who-can-see-what)
- [Ministries, Teams, and Plan Types](../serving/ministries-and-teams.md) para sa Serving, at ang view/edit/admin tier sa [Workflows](../serving/workflows.md)

### Mga Pangalan ng Tao Lamang {#people-names-only}

Kasama sa **People and Groups** section ang **View People Names Only**. Gamitin ito para sa mga volunteer na kailangang maghanap ng tao ayon sa pangalan — halimbawa, para pumili ng tao sa search box — nang walang access sa buong directory. Kapag ito lamang ang pahintulot, ang isang tao:

- Makakapaghanap ng tao ayon sa pangalan at makakakita ng listahan ng mga kamakailang idinagdag na tao, pero makikita lamang ang pangalan, larawan, at membership status ng bawat tao
- Hindi makakapaghanap ayon sa email, hindi makakakita ng contact details, at hindi makakabukas ng **People** directory

Ipares ang **View People Names Only** sa **View Attendance** o **Edit Attendance** para sa mga volunteer na nagtatala ng attendance sa klase. Ang **People** sa menu nila ay magbubukas ng **Groups**, kung saan maaari nilang buksan ang listahang **All groups** at makita ang mga pangalan ng miyembro at sesyon ng bawat klase. Kasama ang **Edit Attendance**, maaari rin nilang [itala ang attendance](../attendance/recording-attendance.md) at magdagdag ng bisita sa pamamagitan ng paghahanap ng pangalan. Hindi naka-link sa record ng tao ang mga pangalan, at nananatiling nakatago ang mga kumpidensyal na group maliban kung miyembro ang volunteer.

Itinatago ng B1 Admin ang mga link at button na nangangailangan ng pahintulot na wala sa tungkulin. Halimbawa, ang listahang **All groups** ay available lamang sa mga taong kayang mag-edit ng group, tumingin ng group members, o tumingin ng mga tao, o may **View People Names Only** kasama ang **View Attendance** o **Edit Attendance** (ang iba ay ibinabalik sa Dashboard); ang setup ng attendance ay lumalabas lamang kasama ang **Edit Services**; ang button na **Email** ng group ay lumalabas lamang para sa mga may **Edit Group Members** (ang pahintulot na kailangan para magpadala ng group email); ang pag-print ng roster ng group ay nangangailangan ng **View Group Members** o pamumuno sa group na iyon; at ang pagbura ng calendar event ay nangangailangan ng **Edit Content** (o pag-withdraw ng sarili mong nakabinbing request).

### Mga Account ng Check-In Kiosk {#check-in-kiosk-accounts}

Ang account na nag-sign in sa isang [B1 Checkin](../../b1-checkin/getting-started/logging-in.md) kiosk ay nangangailangan ng pahintulot na **Checkin** sa **Attendance** section (o **Edit Attendance**). Sa **Checkin** lamang, maaaring hanapin ng kiosk ang mga pamilya ayon sa pangalan o telepono, i-check in at i-check out sila, at ipakita kung sino ang maaaring kumuha ng bata, nang walang access sa People directory.

Hindi na ibinibigay ang Checkin sa pamamagitan ng row na **(Everyone)**. Ang pagiging nasa tungkuling may ibang pahintulot ay hindi nagbibigay ng karapatang magpatakbo ng kiosk; idagdag ang **Checkin** sa tungkulin gaya ng "Check-In Volunteers" at ilagay doon ang mga kiosk account.

Ang staff na nagbabantay ng check-in mula sa [Live Check-in](../attendance/live-check-in.md) ay nangangailangan ng **View People** kasama ang **View Attendance** o **Edit Attendance**; ang pagtawag sa magulang, paglipat ng kuwarto, pagwawasto ng uri ng check-in, at emergency broadcast ay nangangailangan ng **Edit Attendance**. Ang pagrerehistro at pamamahala ng check-in station sa tab na **Stations** ay nangangailangan ng **Edit Church Settings**.

:::warning
May buong access ang **Domain Admins** sa lahat ng bahagi ng ChurchApps account mo. Hindi mababago o mapaghihigpitan ang kanilang mga pahintulot. Gamitin lamang ang tungkuling ito para sa pinakapinagkakatiwalaan mong administrador.
:::

:::tip
Gumawa ng mga tiyak na tungkulin gaya ng "Treasurer" na may access lamang sa **Donations**, "Counting Team" na may **Enter Donations** lamang, o "Check-In Volunteer" na may access lamang sa **Attendance**. Sinusunod nito ang prinsipyo ng least privilege at pinananatiling ligtas ang iyong data. Tingnan ang [Data Security](./data-security.md) para sa karagdagang impormasyon kung paano pinoprotektahan ng ChurchApps ang iyong impormasyon.
:::
