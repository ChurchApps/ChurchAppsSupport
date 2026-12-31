---
title: "Pag-export ng Datos"
description: "I-export ang mga tao sa CSV, mga listahan ng miyembro ng grupo, o isang buong backup ng B1 database mula sa B1 Admin, at tingnan kung ano ang laman ng B1 Backup file."
---

# Pag-export ng Datos

<div class="article-intro">

Hinahayaan ka ng B1 Admin na i-export ang datos ng iyong simbahan para magamit mo ito sa mga spreadsheet, maibahagi sa iyong team, o maitabi bilang backup. Kailangan mo man ng mabilisang listahan ng mga pangalan at email o kumpletong export ng database, may mga opsyon para sa iyong pangangailangan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng aktibong B1 Admin account na may pahintulot na tingnan ang datos na gusto mong i-export. Tingnan ang [Roles & Permissions](roles-permissions.md) kung hindi ka sigurado sa antas ng access mo.
- Para sa kumpletong database export, kailangan mo ng access sa lugar na **Settings**.

</div>

## Pag-export mula sa Pahinang People {#exporting-from-the-people-page}

Ang pinakamabilis na paraan para i-export ang directory mo ay direkta sa pahinang **People**:

1. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas ng B1 Admin), buksan ang **People**, at i-click ang **People**.
2. Gamitin ang search bar o mga filter para paliitin ang mga resultang gusto mong i-export (o iwanang walang filter para i-export ang lahat). Tingnan ang [Searching People](searching-people.md) para sa mga tip sa pag-filter.
3. I-click ang button na **Export** sa header ng pahinang People.
4. Made-download sa iyong computer ang CSV file na pinangalanang `people.csv` kasama ang mga taong nasa kasalukuyan mong resulta, kabilang ang pangalan, impormasyon ng contact, address, grade at school, at iba pang karaniwang field. Kung hindi ka nag-search, kasama sa export ang buong directory mo, kahit na ang pahina ay nagpapakita lang ng unang bahagi nito.

Kung naka-check ang mga [column](searching-people.md#customizing-columns) na **Has Login**, **Login Email**, o **Login Created** sa People page, kasama rin sa file ang mga ito.

Mayroon ding isang column ang file para sa bawat [custom field](../settings/custom-fields.md) ng iyong simbahan, nakalagay pagkatapos ng mga karaniwang column at may heading na pangalan ng field:

- Ipinapakita ang text at numero gaya ng pagkakalagay ng mga ito, ang petsa bilang maikling petsa, ang Yes/No na field bilang *Yes* o *No*, at ang Multiple Choice na field bilang label ng opsyon.
- Blangko ang cell para sa sinumang walang halaga, at nakakakuha pa rin ng column ang field na walang sumagot.
- Dinadagdagan ng " (custom)" ang heading ng custom field na may kaparehong pangalan ng isang standard column. Halimbawa, ang custom field na pinangalanang *Grade* ay ie-export bilang *Grade (custom)*.
- Ang value na nagsisimula sa `=` o `@`, o sa `+` o `-` kapag hindi ito numero, ay lalagyan ng single quote (`'`) sa unahan, para ipakita ng Excel at Google Sheets ito bilang teksto sa halip na patakbuhin bilang formula. Hindi binabago ang mga numero ng telepono gaya ng *+1 555 0100*. Ganito rin ang ginagawa ng iba pang **Export** button sa B1 Admin.
- Kapag hindi ma-load ng B1 ang mga halaga ng isang field, aalisin ang column na iyon at makikita mo ang *Some custom fields could not be loaded and were left out of the export.*

:::tip
Kasama sa export ang lahat ng tao sa kasalukuyan mong resulta. Mag-search muna, mag-load ng [Saved List](./lists.md), o gamitin ang **Advanced** search para i-export lang ang mga taong kailangan mo.
:::

## Buong Data Export mula sa Settings {#full-data-export-from-settings}

Para sa kumpletong export ng lahat ng datos mo sa B1 (hindi lang ng mga tao), gamitin ang export tool sa Settings:

1. Sa Jump menu, piliin ang **Settings > Settings**.
2. I-click ang link na **Import/Export** sa ilalim ng pangalan ng iyong simbahan sa itaas ng kaliwang settings menu.
3. Sa ilalim ng **Choose a data source**, i-click ang card na **B1 Database**. Piliin ang **Hosted B1** o ang sarili mong server, mag-sign in kung hinihingi, at i-click ang **Load this church's data**.
4. Suriin ang preview ng datos at i-click ang **Continue to Destination**.
5. Sa ilalim ng **Data to include**, iwanang naka-check ang bawat kahon para sa buong backup.
6. Sa ilalim ng **Send it to**, i-click ang **B1 Backup**, pagkatapos i-click ang **Start Export**.
7. Bantayan ang progreso ng export hanggang matapos ang bawat hakbang.
8. Awtomatikong made-download ang backup bilang iisang file na may petsa sa pangalan, gaya ng `B1Backup-2026-12-24.sqlite`. Hanapin ito sa iyong downloads folder.

:::warning
Ang backup file ay hindi naka-encrypt. Naglalaman ito ng contact details, mga tala ng handog, at anumang kumpidensyal na note na mababasa mo. Itago ito nang kasing-ingat ng iyong mga tala ng handog.
:::

### Ano ang Laman ng Backup {#b1-backup-contents}

- mga tao (kasama ang mga larawan) at mga household, kasama ang mga pickup contact ng household
- mga note tungkol sa mga tao
- mga campus, service, at oras ng service
- mga grupo at miyembro ng grupo
- mga larawan para sa mga grupo, pickup contact, at form
- mga pondo at donasyon, kasama ang mga regalong hinati sa ilang pondo
- mga campaign at pledge
- mga recurring na handog, bilang talaan lamang
- attendance
- mga form, tanong, submission, at sagot
- mga custom field at ang kanilang mga halaga
- mga naka-save na listahan ng tao

Hindi nito dala ang mga login, role, naka-save na payment method, mga setting ng simbahan at pagbabayad, mga mensahe, plano at iskedyul ng serving, task, calendar, pahina ng website, mga na-upload na file, mga naka-archive na grupo at form, o mga pribadong listahang gawa ng ibang tao.

**Ang backup ay naglalaman lamang ng kung ano ang pinapayagan mong makita.** Kung hindi sakop ng iyong role ang isang bagay, ililista ito ng B1 Transfer sa ilalim ng **Left out** bago mag-export, at muli kapag binuksan ang file. Para sa buong backup, ipagawa ito sa taong may buong access. Ang larawan na hindi ma-download ay nilalaktawan at nakasaad sa file.

### Pagbabalik ng Backup {#restoring-a-backup}

Piliin ang **B1 Backup** bilang source at ang **B1 Database** bilang destinasyon (tingnan ang [Importing Data](./importing-data.md)). Muling bubuuin ang mga household, pickup contact, at naka-save na listahan kasama ng mga tao. Ituturo sa mga naibalik na grupo, pondo, campus, at custom field ang mga filter ng naka-save na listahan. May ilang bagay na naibabalik nang iba:

- **Hindi kailanman ini-import ang mga recurring na handog.** Patuloy na tumatakbo sa payment provider ang mga umiiral na iskedyul. Ang mga donor na lilipat sa bagong church account o provider ay kailangang i-set up muli ang kanilang handog.
- **Ibinabalik ang mga note sa ilalim ng pangalan ng taong nagsasagawa ng import**, kasama ang orihinal na may-akda at petsa sa unang linya.

:::info
Ang mga export na ginawa bago ang Disyembre 23, 2026 ay mga zip file ng CSV. Maibabalik pa rin ang mga ito sa pamamagitan ng pagpili sa **B1 Import Zip** bilang source.
:::

### Pagkuha ng Spreadsheet sa Halip {#getting-spreadsheets-instead}

Ang backup ay isang database file, kaya hindi ito mabubuksan ng Excel at Google Sheets. Para sa mga file na mabubuksan sa spreadsheet, piliin ang **Breeze Export Zip** (people, tags, at giving), **Tithe.ly Export** (people, groups, at giving), o **CCB / Pushpay Export** (people at giving) sa ilalim ng **Send it to**. Kung people lang ang kailangan mo, [mag-export mula sa People page](#exporting-from-the-people-page).

## Pag-export ng Record ng Isang Tao {#exporting-one-persons-record}

Ang profile ng isang tao ay may dalawang export action sa hanay ng mga link sa ilalim ng kanyang household, katabi ng **Workflow** at **Merge**. Magkaiba ang ginagawa ng mga ito:

### Export (mga detalye at sagot sa form bilang CSV)

Ang **Export** ay gumagawa ng spreadsheet ng mga detalye ng isang tao kasama ang mga sagot niya sa iyong [People forms](../forms/creating-forms.md). Lumalabas ito para sa staff na maaaring mag-edit o mag-admin ng mga form.

1. Buksan ang record ng tao at i-click ang **Export** sa ilalim ng kanyang household.
2. Inililista ng dialog na **Export** ang bawat People form na naisumite ng tao. Sa ilalim ng **Forms**, alisan ng check ang anumang form na gusto mong alisin, o gamitin ang **All Forms** para i-toggle silang lahat. Ipinapakita ng table sa kanan ang preview ng bawat **Form**, **Question**, at **Answer** na isasama; i-type sa **Search** para hanapin ang isang tanong o sagot, at binibilang ng mga chip sa itaas ng table ang *matching responses* at *forms selected*.
3. I-click ang **Export**. Kapag inalis mo ang check sa lahat ng form, ang button ay magbabasa ng **Export without forms** at ang file ay maglalaman lamang ng personal na detalye.

Ang pangalan ng download ay batay sa tao (halimbawa, `Jane_Smith_details.csv`). Nagsisimula ito sa seksyong **Person** -- display, first, middle, at last name, nick name, email, name tag notes, donor number, membership status, gender, marital status, birth date, anniversary, address, home, work, at mobile phone (kasama ang extension), at kung nakatago ba ang tao sa member directory -- na sinusundan ng isang seksyon bawat form na may row para sa bawat tanong at sagot nito. Inaalis ang heading at payment question. Ang sagot na Yes/No ay nababasang *Yes* o *No*, at ang petsa ay nakasulat bilang maikling petsa.

### Export Data (kung ano ang hawak ng B1, bilang JSON) {#export-data-what-b1-holds-as-json}

Nagda-download ang **Export Data** ng iisang JSON file ng datos na nakaimbak para sa tao sa buong B1: ang kanyang record, household, membership sa grupo, attendance, giving, notes, dokumento, at mga form submission. Para ito sa mga data-subject access request sa ilalim ng GDPR at para mabigyan ang isang miyembro ng kumpletong kopya ng kanyang datos. Hindi kasama ang mga pribadong mensahe, dahil ang mga taong nasa usapan lamang ang makakabasa nito. Makikita lamang ito ng **Domain Admins**, at nasa seksyong **Data Management** ng edit form ng tao rin ang parehong button na **Export Data**. Ang pangalan ng file ay `person-data-<id>.json`. Tingnan ang [Using the Data Management Tools](../settings/data-security.md#using-the-data-management-tools).

:::tip
Gamitin ang **Export** kapag kailangan ng lider ng ministry ang sagot sa registration o intake ng isang tao sa spreadsheet. Gamitin ang **Export Data** kapag ang mismong tao ang humiling ng kanyang datos.
:::

## Pag-export ng Datos ng Grupo {#exporting-group-data}

Puwede ka ring mag-export ng listahan ng miyembro para sa mga indibidwal na grupo. Mula sa pahinang **Groups**, buksan ang isang grupo at i-click ang **download icon** para i-export ang listahan ng miyembro ng grupong iyon. Tingnan ang [Group Members](../groups/group-members.md) para sa mas maraming detalye.

:::info
Gumagana ang mga na-export na CSV file sa lahat ng pangunahing spreadsheet application, kabilang ang Microsoft Excel, Google Sheets, at Apple Numbers.
:::
