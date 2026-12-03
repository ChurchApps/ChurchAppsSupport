---
title: "Pagdaragdag ng mga Tao"
description: "Magdagdag ng tao sa database ng iyong simbahan sa B1 Admin, punan ang kanilang mga detalye, at i-link ang mga miyembro ng pamilya sa mga household para sa check-in at pag-uulat."
---

# Pagdaragdag ng mga Tao

<div class="article-intro">

Ang seksyong People ang pundasyon ng B1 Admin — ito ang database ng mga miyembro ng iyong simbahan. Nakaugnay sa mga record ng tao ang bawat ibang feature (grupo, attendance, donasyon, form). Gagabayan ka ng gabay na ito sa pagdaragdag ng isang tao sa iyong database, pag-edit ng kanilang mga detalye, at pag-uugnay ng mga miyembro ng pamilya sa mga household.

</div>

## Training Video {#training-video}

<YouTube id="GtsczJ8JPio" title="Pagdaragdag ng mga Tao at Household sa B1" next="Pag-import ng Iyong Database ng mga Tao sa B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng aktibong B1 Admin account na may pahintulot na mamahala ng mga tao. Tingnan ang [Roles & Permissions](roles-permissions.md) kung hindi ka sigurado sa antas ng access mo.
- Kung magdaragdag ka ng higit sa ilang tao, isaalang-alang ang paggamit ng [CSV Import](importing-data.md) na tool.

</div>

## Pagdaragdag ng Tao {#adding-a-person}

1. Pumunta sa B1.church Admin dashboard.
2. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), buksan ang **People**, at i-click ang **People**.
3. I-click ang button na **Add Person** sa header ng pahina. Mag-i-scroll pababa ang pahina sa form na **Add a New Person** sa ilalim ng directory.
4. Punan ang **First Name** at **Last Name** ng tao (parehong kailangan). Opsyonal na magdagdag ng **Title**, **Email**, at **Mobile Phone**, pagkatapos ay i-click ang **Add** (o pindutin ang **Enter**).

Gagawa ang B1 ng bagong household para sa tao, na ipinangalan sa kanilang apelyido.

Bubukas ang profile page ng tao, handa para sa karagdagang detalye.

:::tip
Kung lilipat ka mula sa ibang church management system, hinahayaan ka ng feature na [Import Data](importing-data.md) na dalhin ang buong directory mo mula sa CSV file — mas mabilis ito kaysa magdagdag ng isa-isang tao.
:::

### Mga Babala sa Duplicate {#duplicate-warnings}

Kapag naglagay ka ng email address sa form na **Add a New Person**, tinitingnan ng B1 ang mga duplicate bago i-save. Kung tumutugma ang email address (o, kapag gumagawa ng tao mula sa buong Edit form, ang numero ng telepono o tugmang first name + last name + birth date) sa taong nasa database mo na, lalabas ang dialog na **Possible Duplicate** bago i-save ang bagong record. Inililista nito ang bawat tumutugmang tao kasama ang kanilang email, telepono, at birth date para maikumpara mo.

- I-click ang **Use Existing** sa tabi ng isang tumutugma para gamitin ang record ng taong iyon sa halip na gumawa ng bago.
- I-click ang **Create Anyway** para idagdag ang bagong tao kahit may nakitang posibleng tumutugma.

Tanging kapag gumagawa ka ng ganap na bagong tao lang tinitingnan ang mga duplicate — hindi kailanman nati-trigger ito ng pag-edit ng umiiral na record. Pinipigilan lang nito ang mga bagong duplicate; hindi nito pinagsasama ang dalawang record na umiiral na. Para hanapin at pagsamahin ang mga record na dati nang duplicate, gamitin ang [Mga Posibleng Duplicate](./searching-people.md#possible-duplicates) sa People page.

## Pag-edit ng mga Detalye {#editing-details}

1. Sa profile page ng tao, i-click ang button na **Edit** sa kaliwa, sa ilalim ng seksyong **Household**.
2. Sa form na **Personal Details**, punan ang karagdagang impormasyon gaya ng **Title** (pumili ng Mr, Mrs, Miss, Ms, Dr, Prof, Rev, o Pastor mula sa listahan, o mag-type ng sarili mo, hanggang 10 character), middle name, nickname, **Name Tag Notes** (ipinapa-print sa name tag ng check-in at ipinapakita bilang tag ng babala sa profile), **Donor Number**, membership status (**Visitor**, **Guest**, **Regular Attendee**, **Member**, **Staff**, **Inactive**, o **Deceased**), kasarian, marital status, birth date at anibersaryo, campus, address, mga numero ng telepono na may extension, at (para sa mga bata at estudyante) grade at paaralan. Lagyan ng check ang **Hide me from the member directory** para hindi isama ang tao sa [naka-print na directory](./print-directory.md) at sa member directory ng app. Lagyan ng check ang **Disable private messages** para pigilan ang tao sa pagsisimula o pagtanggap ng bagong one-on-one na mensahe sa B1 app; maaari pa rin silang lumahok sa mga group conversation, hindi naaapektuhan ang mga umiiral na pribadong usapan, at tanging staff lamang ang makakapagbago ng setting na ito. Gumagana ito kasabay ng church-wide na setting na [Minimum Age for Private Messages](../settings/mobile-app.md). Lalabas ang anumang [custom field](../settings/custom-fields.md) kung saan ito inilagay ng customization pack ng iyong simbahan (ang mga field na inilipat mula sa lumang Custom Fields screen ay nasa ibaba ng form).
3. I-click ang **Save** para itago ang personal na impormasyon, o **Cancel** para isara ang form nang hindi nagse-save.

Kapag binago mo ang address o home phone ng isang taong may kasamang ibang tao sa household, tatanungin ka ng B1 kung gagamitin ang bagong halaga para sa buong household. Ang dialog ay pinamagatang **Update Address**, **Update Home Phone**, o **Update Address and Home Phone**, depende sa nabago; i-click ang **Yes** para kopyahin ito sa lahat ng nasa household o **No** para baguhin lamang ang taong ito. Ang mga numero ng telepono na hindi mo ginalaw ay nase-save nang eksakto gaya ng dati, kaya ang pag-edit ng ibang field ay hindi nagre-reformat sa mga ito. Ipinapakita ng profile ang bawat numero sa iisang istilo: ang mga numero ng US bilang (555) 123-4567, at ang iba pang numero kasama ang country code at isang espasyo. Kung ang iyong simbahan ay gumagamit ng **Local (as typed)** na phone format sa [Region settings](../settings/church-settings.md#region-date-and-phone-format), ipinapakita ang mga numero nang eksakto gaya ng pagkakatala.

Ang form ay mayroon ding button na **Delete** (para burahin ang tao) at seksyong **Data Management** para mag-export o mag-anonymize ng datos ng tao (tingnan ang [Data Security](../settings/data-security.md#using-the-data-management-tools)).

Ipinapakita ng kaliwang bahagi ng profile ang larawan ng tao, pangalan, edad, kasarian, marital status, campus, membership status, detalye ng contact, anumang halaga ng [custom field](../settings/custom-fields.md), at ang kanilang household. Ipinapakita ng mga tag sa ilalim ng pangalan kung ang tao ay **Has login** (may B1 account), **Hidden from directory**, **Opted out of texts**, **Private messages off**, o may name tag notes. Ang **Opted out of texts** ay nangangahulugang sumagot ang tao ng STOP sa isa sa mga text ng iyong simbahan; hiwalay ito sa pagtatago sa directory, at tanging ang taong sasagot ng START ang makakapag-alis nito. Kapag bumalik ang huling email na ipinadala sa kasalukuyang address ng tao, may maliit na warning icon sa tabi ng email niya; i-hover ito para mabasa ang "The last email to this address bounced." (Tanging ang staff na makakatingin o makakapag-edit ng tao ang nakakakita nito.) Sa household, ipinapakita sa ilalim ng larawan ng mga miyembrong may membership status na **Inactive** o **Deceased** ang status na iyon. Sa itaas ng household, ipinapakita ng **Added** ang petsa ng paggawa ng record (para lang sa mga taong idinagdag mula huling bahagi ng Oktubre 2026). I-click ang larawan para baguhin ito. Sa ilalim ng household ay ang mga button na **Edit**, **Email**, at **Text** (tingnan sa ibaba) at ilan pang aksyon: **Workflow** (idagdag ang tao sa isang [workflow](../serving/workflows.md)), **Merge** (tingnan ang [Pagsasama ng Mga Duplicate na Record](#merging-duplicate-records)), **Export** (isang CSV ng kanilang detalye at sagot sa form), at **Export Data** (isang JSON copy ng lahat ng hawak ng B1 tungkol sa kanila). Tingnan ang [Pag-export ng Record ng Isang Tao](./exporting-data.md#exporting-one-persons-record) para sa dalawang export. Kung kabilang ang tao sa isang household, nakalista sa seksyong **Pickup** ang mga taong pinapayagang kumuha ng mga bata sa [check-in](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

Ang natitirang bahagi ng profile ay nagpapakita ng buod na seksyon para sa bawat uri ng kaugnay na impormasyon:

- **Attendance** — Ipinapakita kung aling mga linggo sa huling ilang linggo ang dinaluhan ng tao at ang kanilang mga pinakabagong pagbisita. I-click ang **All years** para sa kumpletong kasaysayan ng pagbisita, kasama ang campus, service, service time, grupo, at column na **Checked In** na may oras ng kiosk check-in (ipinapakitang dash para sa mga pagbisitang naitala nang walang kiosk check-in). Ang mga pagbisitang galing sa kiosk o self check-in ay maaari ring magpakita ng **Checked In By**, **Checked Out**, at **Picked Up By** (tingnan ang [Check-In Details](../attendance/recording-attendance.md#check-in-details)). I-click ang **Print** para i-print ito (may logo at pangalan ng iyong simbahan sa gitna sa itaas ng printout, sa itaas ng pangalan ng tao). Para sa mga trend ng buong simbahan sa halip na kasaysayan ng isang tao, tingnan ang [Tracking Attendance](../attendance/tracking-attendance.md)
- **Donations** — Ipinapakita ang mga regalo ngayong taon, kasama ang mga regalo sa mga pondong hindi tax-deductible. I-click ang **All years** para sa kumpletong [kasaysayan ng donasyon](../donations/person-giving.md), o **Log a gift** para magtala ng bago. Maaari ring magbigay ang staff sa ngalan ng tao at pamahalaan ang kanyang mga recurring na regalo at payment method mula sa view na ito; tingnan ang [Giving sa Record ng Tao](../donations/person-giving.md). Kung ini-on ng iyong simbahan ang [Giving Privacy](../settings/church-settings.md#giving-privacy), mananatiling nakatago ang mga halaga hanggang i-click mo ang **Show giving**
- **Groups** — Inililista ang [membership sa grupo](../groups/group-members.md) ng tao (bawat pangalan ay nagbubukas ng [pahina ng grupo](../groups/group-page.md)), na may **Joined** at ang petsa ng pagsali sa bawat grupo kapag nakatala ito
- **Notes** — Ipinapakita ang mga kamakailang note tungkol sa tao (pastoral care, follow-up, atbp.). I-click ang **All notes** para basahin at magdagdag ng mga note. Ipinapakita ng bawat note kung sino ang sumulat nito at ang petsa at oras ng pag-post. Para i-format ang note, i-highlight ang teksto sa note box at piliin ang **Bold**, **Italic**, **Bulleted list**, o **Numbered list** mula sa maliit na popup (o pindutin ang **Ctrl+B** / **Ctrl+I**, **Cmd** sa Mac); ipinapakita ng note ang formatting pagkatapos i-post. Kapag binura ang isang note, hihingi muna ng kumpirmasyon dahil hindi na ito maibabalik. Para makita ang mga kamakailang note para sa lahat nang sabay-sabay, gamitin ang pahinang [Notes](./notes.md)
- **Delivery problems** — Inililista ang pinakabagong nabigong email, text, at app notification ng tao, kasama ang **Date**, **Channel** (**Email**, **Email bounced**, **Marked as spam**, **Text**, o **App notification**), **Address** kung saan ipinadala ang mensahe, at ang **Error**. Hindi kailanman ipinapakita ang nilalaman ng mensahe. Lumilitaw ang seksyon lamang sa staff na makakapag-edit ng tao, at lamang kapag may pumalya. Tingnan ang [Delivery Problems](#delivery-problems) sa ibaba
- **Documents** — Mga pribadong file at link na nakatago sa record ng tao, gaya ng baptism certificate. Tingnan ang [Documents](#documents) sa ibaba
- **Forms** — Inililista ang mga form ng tao at kung naisumite na ang bawat isa (tingnan ang [Working with Forms](#working-with-forms) sa ibaba)
- **Tasks** — Ang tatlong pinakabagong [task](../serving/tasks.md) tungkol sa tao, bukas at sarado, kasama ang [workflow](../serving/workflows.md) cards. Ipinapakita ng bawat row ang petsang binuksan ito, ang pamagat ng task (i-click ito para buksan ang task), kung kanino ito itinalaga, label na **Workflow** para sa workflow cards, at **Open** o **Closed**. Kapag may mas marami pa, lumalabas ang "showing latest 3"; i-click ang **All tasks** para makita ang bawat task tungkol sa tao. Lumalabas lamang ang seksyon sa staff na may Tasks view permission
- **Requests & registrations** — Inililista ang mga [kahilingan sa event](../calendars/approvals.md) ng tao para sa kuwarto at resource (kasama ang mga kuwarto o resource na hiniling at **Pending**, **Approved**, o **Rejected**) at ang kanilang [mga event registration](../calendars/paid-registrations.md) (kasama ang bilang ng taong nirehistro nila at **Registered**, **Pending**, **Waitlisted**, o **Cancelled**), pinakabago muna. Ang limang pinakabago ang ipinapakita; i-click ang **All requests** para sa buong listahan. Makikita mo ang mga kahilingan sa event kung kaya mong gamitin ang pahinang [Approvals](../calendars/approvals.md), at ang mga registration kung kaya mong tingnan ang mga registration; kapag wala sa dalawa, nakatago ang seksyon

Kapag binuksan mo ang isa sa mga buong view na ito, i-click ang link na **Back to** kasama ang pangalan ng tao sa itaas para bumalik sa profile.

## Pagdaragdag ng Tao sa Workflow

Ang staff na makakapag-edit ng tao ay may makikitang link na **Workflow** sa ilalim ng household sa profile ng tao. I-click ito para buksan ang dialog na **Add to Workflow**, pumili ng workflow mula sa listahang **Workflows** (tanging mga aktibong workflow lamang ang iniaalok; hindi kasama ang built-in na assignment-confirmation workflow), at i-click ang **Add**. Gagawa ng card para sa tao sa board ng workflow na iyon, at kukumpirmahin ito ng dialog. Para magdagdag ng maraming tao nang sabay-sabay, piliin sila sa People page at gamitin ang **Actions > Add to Workflow** sa halip; tingnan ang [Bulk Editing](./bulk-editing.md#add-to-workflow). Ang mga workflow mismo ay inaayos sa ilalim ng **Serving**; tingnan ang [Workflows](../serving/workflows.md).

## Pagsasama ng Mga Duplicate na Record {#merging-duplicate-records}

Kung may dalawang record ang iisang tao, pagsamahin ang mga ito mula sa record na gusto mong panatilihin. (Para hanapin ang mga duplicate sa buong directory, gamitin ang [Mga Posibleng Duplicate](./searching-people.md#possible-duplicates) sa People page.)

1. Buksan ang record na gusto mong **panatilihin** at i-click ang **Merge** sa ilalim ng household (kailangan mo ng pahintulot na mag-edit ng tao). Magbubukas ang panel na **Find person to merge** sa itaas ng profile.
2. I-type ang pangalan ng ibang tao at maghanap, pagkatapos i-click ang **merge** sa tabi ng record na aalisin.
3. Itatanong ng merge dialog ang *Merge `<this person>` with `<other person>`?* Kapag hindi magkatugma ang dalawang record -- ibang email, telepono, address, birth date, larawan, household, at iba pa -- ililista ng dialog ang field sa ilalim ng *Please resolve field conflicts:* kasama ang dalawang halaga. Pumili ng halagang itatago para sa bawat isa; hindi ka makakapagpatuloy hangga't hindi napipili ang bawat conflict.
4. I-click ang **Confirm**. Magbabasa ang button ng **Merging...** habang ginagawa ito, pagkatapos ay ibabalik ka ng B1 sa People page.

Lahat ng mula sa inalis na record ay mapupunta sa natitirang record: ang mga miyembro ng ibang household ay sasama sa household na ito, idinadagdag ang mga membership sa grupo (ang grupong kabilang sa parehong record ay itinatago nang isang beses), at ang attendance, donasyon, form submission, note, dokumento, at halaga ng [custom field](../settings/custom-fields.md) ay dadalhin lahat, at made-delete ang inalis na record. Hindi mo maaaring pagsamahin palayo ang sarili mong record. I-click ang **Close** sa panel para magkansela nang hindi nagsasama.

## Pag-email sa Isang Tao {#emailing-a-person}

Kung may email address na nakatala ang tao, lalabas ang button na **Email** sa tabi ng **Edit**, sa ilalim ng household sa kaliwa ng profile.

1. Sa profile ng tao, i-click ang **Email**.
2. Magbubukas ang dialog na **Email** na may pangalan ng tao bilang pamagat, na nagpapakita ng **Sending to** kasama ang address ng tao.
3. Opsyonal na pumili ng nakasave na template mula sa **Load Template (optional)**.
4. Maglagay ng **Subject** at isulat ang mensahe.
5. I-click ang **Send Email**.

Para isulat ang mensahe sa sarili mong mail program sa halip, i-click ang **Open in my email app**.

:::info
Ang pagpapadala mula sa B1 ay gumagamit ng parehong approval at araw-araw na limitasyon gaya ng group email. Kung hindi pa naaprubahan ang iyong simbahan, hihilingin ng dialog na humingi ka ng review — maaari mo pa ring i-click ang **Open in my email app** sa ngayon. Tingnan ang [Turning On Group Email for Your Church](../groups/group-members.md#turning-on-group-email-for-your-church). Ang mga user na walang pahintulot na mag-edit ng group member ay dumidiretso sa kanilang email app kapag na-click nila ang **Email**.
:::

## Pag-text sa Isang Tao {#texting-a-person}

Kung nakakonekta ang iyong simbahan sa isang [texting provider](../settings/church-settings.md#texting), may pahintulot kang magpadala ng text, at may mobile phone number ang tao, lalabas ang button na **Text** sa tabi ng **Email**. I-click ito, i-type ang iyong **Message**, at i-click ang **Send**. Ipinapakita ng dialog ang numerong padadalhan ng text. Tingnan ang [Texting Group Members](../groups/group-members.md#texting-group-members) para sa kung paano gumagana ang texting.

### Mga Text Reminder {#text-reminders}

Ang mga paalala sa task, event, at serving ay ipinapadala lamang sa pamamagitan ng text sa mga taong nag-on ng text message. Sa parehong texting provider, pahintulot, at mobile number, ipinapakita ng record ng tao ang **Text reminders** sa ilalim ng kanyang mobile number, na may **On** o **Off**. I-click ang **Turn on** para simulan silang padalhan ng text na paalala, o **Turn off** para itigil. Ito ang parehong switch ng **Text messages** sa sariling [Notification Preferences](../../b1-church/getting-started/notification-preferences.md) ng tao, kaya maaaring baguhin ito ng alinman sa inyo. Ang taong sumagot ng STOP sa mga text ng iyong simbahan ay hindi pa rin makakatanggap ng text na paalala, kahit naka-on ang **Text reminders**; ipinapakita ng record niya ang **Opted out of texts** hanggang sumagot siya ng START.

## Delivery Problems {#delivery-problems}

Kapag pumalya ang isang email, text, o app notification sa isang tao, itinatala ito ng B1. Nakikita ng staff na may pahintulot na mag-edit ng tao ang seksyong **Delivery problems** sa profile ng tao na naglilista ng 25 pinakabagong pagkabigo, pinakabago muna. Gamitin ito para mahuli ang maling email address, numerong hindi makatanggap ng text, o address na bumalik, pagkatapos ayusin ang mga detalye ng contact gamit ang **Edit**. Hindi nagpapakita ng address ang app notification, dahil device code lamang ito.

Nakatago ang seksyon kapag walang pumalya.

## Documents {#documents}

Ang seksyong **Documents** sa profile ng tao ay naglalaman ng mga pribadong file at link para sa taong iyon, gaya ng baptism certificate, membership class record, o link sa background check. Maaaring tingnan ng staff na may pahintulot na tingnan ang mga tao ang listahan at mag-download ng mga file. Ang pag-upload, pagdaragdag ng link, at pagbura ay nangangailangan ng pahintulot na mag-edit ng tao.

**Para mag-upload ng file:**

1. Sa profile ng tao, hanapin ang **Documents** at i-click ang **Upload**.
2. Piliin ang file at i-click ang **Upload**.

**Para magdagdag ng link:**

1. I-click ang **Add link**.
2. Ilagay ang **Name** at ang **Web address** (dapat magsimula sa `http://` o `https://`).
3. I-click ang **Add link**.

Bawat file ay nagpapakita ng **Name**, **Size**, at petsa ng **Added**, kasama ang aksyong **Download**; ang mga link ay nagpapakita ng **Open**. I-click ang **Delete** para alisin ang file o link (hihingi ng kumpirmasyon, at hindi na ito maibabalik). Ipinapakita ng linyang nasa ilalim ng listahan kung gaano na karami ang nagamit sa 100 MB na limitasyon kada tao.

:::info
Pribado ang mga dokumento ng tao. Palaging napupunta ang mga ito sa storage ng ChurchApps, kahit gumagamit ang iyong simbahan ng sarili nitong [file storage](../settings/church-settings.md) provider, at ang bawat download ay gumagamit ng link na nag-e-expire pagkaraan ng ilang minuto. Kasama ang mga dokumento at link ng tao kapag nag-export ka ng kanyang datos mula sa **Data Management**.
:::

## Pagtatrabaho sa mga Form {#working-with-forms}

Puwede mong punan ang mga custom na form nang direkta mula sa profile ng tao. Mga form na ginawa ng user ang mga ito na maaari mong buuin sa pamamagitan ng gabay na [Creating Forms](../forms/creating-forms.md).

1. Sa profile ng tao, hanapin ang seksyong **Forms**. Inililista nito ang bawat form kasama ang kung ito ay **Submitted** o **Not submitted**.
2. I-click ang pangalan ng form para buksan ito (o i-click ang **All forms** para makita ang buong listahan).
3. I-click ang **edit icon** (lapis) sa form, punan ang mga detalye, at i-click ang **Save**.

Kapag naisumite na ang form, i-click ang **print icon** sa tabi nito para i-print ang mga sagot na napunan ng taong iyon. Kapag iisa lang ang submission ng tao para sa isang form, ipinapakita ng form ang **Submitted** kasama ang petsa sa itaas ng mga sagot.

Kung napunta ang isang submission sa maling tao, i-click ang icon na **Change person** (dalawang arrow) sa tabi nito para ilipat ito sa iba o i-unlink. Tingnan ang [Changing the Person on a Submission](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Ang mga form na naka-link sa profile ng isang tao ay gumagamit ng uring form na **People**. Kung kailangan mo ng hiwalay na form (gaya ng event registration), tingnan ang [Stand Alone form option](../forms/creating-forms.md) sa gabay ng forms.
:::

:::tip
Kung isa o dalawang dagdag na impormasyon lang ang kailangan mong subaybayan sa mga tao — petsa, numero, o oo/hindi na sagot — gamitin ang [Custom Fields](../settings/custom-fields.md) sa halip na form. Mas mabilis itong punan at direktang mahahanap sa Advanced Search.
:::

## Pamamahala ng mga Household {#managing-households}

Hinahayaan ka ng mga household na i-link nang magkakasama ang mga miyembro ng pamilya. Lalo itong kapaki-pakinabang para sa [check-in](../attendance/check-in.md), kung saan maaaring i-check in ng magulang ang lahat ng kanyang anak nang sabay-sabay.

1. Sa profile ng isang tao, i-click ang **Edit** sa tabi ng heading na **Household** sa kaliwa.
2. Magbubukas ang household editor. Piliin ang **household role** ng kasalukuyang tao (hal., Head, Spouse, Child, Other).
3. I-click ang **Add** icon para magdagdag ng isa pang miyembro ng household.
4. Sa ilalim ng **Add Household Member**, i-type ang pangalan ng tao sa search box at pindutin ang **Enter** o i-click ang search icon. (Bago ka mag-type, may maikling listahan ng **Recent people** — ang mga taong pinili mo kamakailan sa anumang person search, pagkatapos ang pinakabagong mga tao sa B1.)
5. Kapag lumabas ang tao sa mga resulta, i-click ang pangalan nila o ang add icon sa tabi nito. Nananatiling bukas ang search na may parehong resulta, kaya maaari kang magdagdag ng ilang miyembro ng pamilya mula sa iisang paghahanap ng apelyido. Ang mga taong nasa household na ay wala na sa mga resulta.
6. Piliin ang household role ng bawat bagong miyembro at i-click ang **Save** para tapusin ang setup ng household. Walang nase-save hangga't hindi mo na-click ang **Save**.

Kung wala pa sa B1 ang tao, i-click ang **Add New Person** sa ilalim ng search. Kasama ng pangalan, title, email, at mobile phone, hihingin ng dialog ang kanilang **Household Role** (Head, Spouse, Child, o Other). Gagawin ang bagong tao at ilalagay sa household na ito na may role na iyon; i-click ang **Save** para tapusin.
