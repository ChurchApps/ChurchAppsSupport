---
title: "Pagdaragdag ng Tao"
description: "Magdagdag ng tao sa database ng iyong simbahan sa B1 Admin, punan ang kanyang mga detalye, at i-link ang mga miyembro ng pamilya sa mga household para sa check-in at pag-uulat."
---

# Pagdaragdag ng Tao

<div class="article-intro">

Ang People section ang pundasyon ng B1 Admin — ito ang member database ng iyong simbahan. Ang bawat ibang feature (groups, attendance, donations, forms) ay nakaugnay sa mga person record. Gagabayan ka ng gabay na ito sa pagdaragdag ng isang tao sa iyong database, pag-edit ng kanyang mga detalye, at pag-link ng mga miyembro ng pamilya sa mga household.

</div>

## Training Video

<YouTube id="GtsczJ8JPio" title="Adding People and Households in B1" next="Importing Your People Database in B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng aktibong B1 Admin account na may pahintulot na mamahala ng people. Tingnan ang [Roles & Permissions](roles-permissions.md) kung hindi ka sigurado sa iyong antas ng access.
- Kung magdaragdag ka ng higit sa ilang tao, isaalang-alang ang paggamit ng [CSV Import](importing-data.md) tool sa halip.

</div>

## Pagdaragdag ng Tao

1. Pumunta sa B1.church Admin dashboard.
2. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), palawakin ang **People**, at i-click ang **People**.
3. I-click ang **Add Person** button sa page header. Mag-scroll pababa ang page sa **Add a New Person** form sa ilalim ng directory.
4. Punan ang **First Name** at **Last Name** ng tao (parehong kinakailangan). Opsyonal na magdagdag ng **Title**, **Email**, at **Mobile Phone**, pagkatapos i-click ang **Add** (o pindutin ang **Enter**).

Gagawa ang B1 ng bagong household para sa tao, at papangalanan ito ayon sa kanyang last name.

Magbubukas ang profile page ng tao, handa para sa karagdagang detalye.

:::tip
Kung lilipat ka mula sa ibang church management system, hinahayaan ka ng [Import Data](importing-data.md) feature na i-import ang buong directory mo mula sa CSV file — mas mabilis ito kaysa magdagdag ng isa-isang tao.
:::

### Mga Babala sa Duplicate {#duplicate-warnings}

Kapag naglagay ka ng email address sa **Add a New Person** form, sinusuri ng B1 ang mga duplicate bago i-save. Kung ang email address (o, kapag gumagawa ng tao mula sa buong Edit form, ang phone number o kaparehong first name + last name + birth date) ay tumutugma sa taong nasa database mo na, lalabas ang **Possible Duplicate** dialog bago i-save ang bagong record. Nakalista rito ang bawat tugmang tao kasama ang kanyang email, phone, at birth date para maikumpara mo.

- I-click ang **Use Existing** sa tabi ng isang tugma para gamitin ang record ng taong iyon sa halip na gumawa ng bago.
- I-click ang **Create Anyway** para idagdag pa rin ang bagong tao kahit may nakitang posibleng tugma.

Sinusuri lamang ang mga duplicate kapag gumagawa ka ng bagong tao — hindi kailanman nag-trigger ang pag-edit ng umiiral na record. Pinipigilan lamang nito ang mga bagong duplicate; hindi nito pinagsasama ang dalawang record na umiiral na. Para hanapin at pagsamahin ang mga record na naka-duplicate na, gamitin ang [Possible Duplicates](./searching-people.md#possible-duplicates) sa People page.

## Pag-edit ng Mga Detalye {#editing-details}

1. Sa profile page ng tao, i-click ang **Edit** button sa kaliwa, sa ilalim ng **Household** section.
2. Sa **Personal Details** form, punan ang karagdagang impormasyon gaya ng **Title** (pumili ng Mr, Mrs, Miss, Ms, Dr, Prof, Rev, o Pastor mula sa listahan, o mag-type ng sarili mo, hanggang 10 character), middle name, nickname, **Name Tag Notes** (ipinaprint sa check-in name tags at ipinapakita bilang warning tag sa profile), **Donor Number**, membership status (**Visitor**, **Guest**, **Regular Attendee**, **Member**, **Staff**, **Inactive**, o **Deceased**), kasarian, marital status, birth date at anniversary, campus, address, phone numbers na may extension, at (para sa mga bata at estudyante) grade at school. Lagyan ng check ang **Hide me from the member directory** para hindi isama ang tao sa [printed directory](./print-directory.md) at sa member directory ng app. Lagyan ng check ang **Disable private messages** para pigilan ang tao sa pagsisimula o pagtanggap ng bagong one-on-one na mensahe sa B1 app; maaari pa rin silang lumahok sa group conversations, hindi maaapektuhan ang umiiral na private conversations, at staff lamang ang makakabago ng setting na ito. Gumagana ito kasabay ng church-wide na [Minimum Age for Private Messages](../settings/mobile-app.md) setting. Lalabas ang anumang [custom fields](../settings/custom-fields.md) kung saan ito inilagay ng customization pack ng iyong simbahan (ang mga field na nailipat mula sa lumang Custom Fields screen ay nasa ilalim ng form).
3. I-click ang **Save** para itago ang personal na impormasyon, o ang **Cancel** para isara ang form nang hindi nagse-save.

Kung babaguhin mo ang address o home phone ng taong may kasamang ibang miyembro sa household, magtatanong ang B1 kung gagamitin ang bagong halaga para sa buong household. Ang dialog ay pamagat na **Update Address**, **Update Home Phone**, o **Update Address and Home Phone**, depende sa nagbago; i-click ang **Yes** para kopyahin ito sa lahat ng miyembro ng household, o **No** para baguhin lamang ang taong ito. Ang mga phone number na hindi mo ginalaw ay mananatiling eksakto ang pagkakasulat, kaya hindi nababago ang format nila kapag nag-edit ka ng ibang field. Ipinapakita ng profile ang bawat numero sa iisang istilo: ang mga US number bilang (555) 123-4567, at ang iba pang numero na may country code na sinusundan ng espasyo. Kung ang simbahan mo ay gumagamit ng **Local (as typed)** phone format sa [Region settings](../settings/church-settings.md#region-date-and-phone-format), ipinapakita ang mga numero nang eksakto ayon sa pagkakasulat.

Mayroon ding **Delete** button ang form (para burahin ang tao) at isang **Data Management** section, na makikita lamang ng **Domain Admins**, para i-export o i-anonymize ang data ng tao (tingnan ang [Data Security](../settings/data-security.md#using-the-data-management-tools)).

Ipinapakita sa kaliwang bahagi ng profile ang larawan ng tao, pangalan, edad, kasarian, marital status, campus, membership status, contact details, anumang [custom field](../settings/custom-fields.md) values, at ang kanyang household. Ang mga tag sa ilalim ng pangalan ay nagpapakita kung ang tao ay **Has login** (may B1 account), **Hidden from directory**, **Opted out of texts**, **Private messages off**, o may name tag notes. Ang **Opted out of texts** ay nangangahulugang sumagot ang tao ng STOP sa isa sa mga text ng simbahan mo; hiwalay ito sa pagtatago sa directory, at tanging ang taong sumagot ng START ang makakaalis nito. Kapag nag-bounce ang huling email na ipinadala sa kasalukuyang address ng tao, may maliit na warning icon sa tabi ng email niya; i-hover ito para mabasa ang "The last email to this address bounced." (Tanging ang staff na makakakita o makakapag-edit ng tao ang makakakita nito.) Sa household, ipinapakita sa ilalim ng larawan ng mga miyembrong may membership status na **Inactive** o **Deceased** ang status na iyon. Sa itaas ng household, ipinapakita ng **Added** ang petsa kung kailan ginawa ang record (para lamang sa mga taong idinagdag mula huling bahagi ng Oktubre 2026). I-click ang larawan para baguhin ito. Sa ilalim ng household ay ang mga button na **Edit**, **Email**, at **Text** (tingnan sa ibaba) at ilang karagdagang aksyon: **Workflow** (idagdag ang tao sa isang [workflow](../serving/workflows.md)), **Merge** (tingnan ang [Merging Duplicate Records](#merging-duplicate-records)), **Export** (CSV ng kanilang mga detalye at sagot sa form), at **Export Data** (JSON copy ng lahat ng hawak ng B1 tungkol sa kanila). Tingnan ang [Exporting One Person's Record](./exporting-data.md#exporting-one-persons-record) para sa dalawang export. Kung kabilang ang tao sa isang household, may **Pickup** section na naglilista ng mga taong pinapayagang kumuha ng mga bata sa [check-in](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

Ang natitirang bahagi ng profile ay nagpapakita ng summary section para sa bawat uri ng kaugnay na impormasyon:

- **Attendance** — Ipinapakita kung aling mga linggo sa huling ilang linggo ang dumalo ang tao at ang kanyang mga pinakabagong pagbisita. I-click ang **All years** para sa buong kasaysayan ng pagbisita, kasama ang campus, service, oras ng service, group, at column na **Checked In** na may oras ng kiosk check-in (ipinapakitang gitling para sa mga pagbisitang walang kiosk check-in). Ang mga pagbisitang galing sa kiosk o self check-in ay maaari ring magpakita ng **Checked In By**, **Checked Out**, at **Picked Up By** (tingnan ang [Check-In Details](../attendance/recording-attendance.md#check-in-details)). I-click ang **Print** para i-print ito (nasa itaas at nasa gitna ng printout ang logo at pangalan ng simbahan mo, sa itaas ng pangalan ng tao). Para sa pangkalahatang trend ng simbahan sa halip na kasaysayan ng iisang tao, tingnan ang [Tracking Attendance](../attendance/tracking-attendance.md)
- **Donations** — Ipinapakita ang mga regalo ngayong taon, kasama ang mga regalo sa mga non-deductible na fund. I-click ang **All years** para sa buong [donation history](../donations/person-giving.md), o ang **Log a gift** para magtala ng bago. Maaari ring magbigay ang staff sa ngalan ng tao at pamahalaan ang kanyang mga recurring gift at payment method mula sa view na ito; tingnan ang [Giving on a Person's Record](../donations/person-giving.md). Kung in-on ng simbahan mo ang [Giving Privacy](../settings/church-settings.md#giving-privacy), mananatiling nakatago ang mga halaga hanggang i-click mo ang **Show giving**
- **Groups** — Inililista ang [group memberships](../groups/group-members.md) ng tao (bawat pangalan ay nagbubukas ng [page ng group](../groups/group-page.md)), kasama ang **Joined** at ang petsa kung kailan sumali ang tao sa bawat group kapag naitala ito
- **Notes** — Ipinapakita ang mga kamakailang tala tungkol sa tao (pastoral care, follow-up, atbp.). I-click ang **All notes** para basahin at magdagdag ng tala. Ipinapakita ng bawat tala kung sino ang sumulat nito at ang petsa at oras ng pag-post. Para i-format ang tala, i-highlight ang teksto sa note box at piliin ang **Bold**, **Italic**, **Bulleted list**, o **Numbered list** mula sa maliit na popup (o pindutin ang **Ctrl+B** / **Ctrl+I**, **Cmd** sa Mac); ipinapakita ng tala ang format pagkatapos ma-post. Kapag binura ang tala, hihingi muna ng kumpirmasyon dahil hindi na ito mababawi. Para makita ang mga kamakailang tala ng lahat nang sabay-sabay, gamitin ang [Notes](./notes.md) page
- **Delivery problems** — Inililista ang pinakabagong nabigong email, text, at app notification ng tao, kasama ang **Date**, **Channel** (**Email**, **Email bounced**, **Marked as spam**, **Text**, o **App notification**), **Address** kung saan ipinadala ang mensahe, at ang **Error**. Hindi kailanman ipinapakita ang nilalaman ng mensahe. Lalabas lamang ang section sa staff na maaaring mag-edit ng tao, at lamang kapag may nabigo. Tingnan ang [Delivery Problems](#delivery-problems) sa ibaba
- **Documents** — Mga pribadong file at link na nakatago sa record ng tao, gaya ng sertipiko ng binyag. Tingnan ang [Documents](#documents) sa ibaba
- **Forms** — Inililista ang mga form ng tao at kung naisumite na ang bawat isa (tingnan ang [Working with Forms](#working-with-forms) sa ibaba)
- **Requests & registrations** — Inililista ang mga [event request](../calendars/approvals.md) ng tao para sa kuwarto at resources (kasama ang mga kuwarto o resources na hiniling at ang **Pending**, **Approved**, o **Rejected**; kung ikaw ay Messaging admin, ipinapakita rin sa rejected na request ang dahilan na ibinigay ng staff nang i-reject ito, halimbawa *Rejected: Fellowship Hall is being painted*) at ang kanilang [event registrations](../calendars/paid-registrations.md) (kasama ang bilang ng taong nairehistro nila at ang **Registered**, **Pending**, **Waitlisted**, o **Cancelled**), mula sa pinakabago. Ipinapakita ang limang pinakabago; i-click ang **All requests** para sa buong listahan. Makikita mo ang event requests kung kaya mong gamitin ang [Approvals](../calendars/approvals.md) page, at ang registrations kung kaya mong tingnan ang registrations; kung wala sa dalawa, nakatago ang section
- **Tasks** — Ang tatlong pinakabagong [tasks](../serving/tasks.md) tungkol sa tao, bukas at sarado, kasama ang mga [workflow](../serving/workflows.md) card. Ipinapakita ng bawat row ang petsang binuksan, ang pamagat ng task (i-click para buksan ang task), kung kanino ito naka-assign, label na **Workflow** para sa mga workflow card, at **Open** o **Closed**. Kapag mas marami pa, lalabas ang "showing latest 3"; i-click ang **All tasks** para makita ang lahat ng task tungkol sa tao. Lalabas lamang ang section sa staff na may Tasks view permission

Kapag binuksan mo ang isa sa mga buong view na ito, i-click ang **Back to** link na may pangalan ng tao sa itaas para bumalik sa profile.

## Pagdaragdag ng Tao sa Workflow

Nakikita ng staff na maaaring mag-edit ng tao ang link na **Workflow** sa ilalim ng household sa profile ng tao. I-click ito para buksan ang **Add to Workflow** dialog, pumili ng workflow mula sa **Workflows** list (tanging mga aktibong workflow ang iniaalok; hindi kasama ang built-in na assignment-confirmation workflow), at i-click ang **Add**. Gagawa ng card para sa tao sa board ng workflow na iyon, at kukumpirmahin ito ng dialog. Para magdagdag ng maraming tao nang sabay-sabay, piliin sila sa People page at gamitin ang **Actions > Add to Workflow** sa halip; tingnan ang [Bulk Editing](./bulk-editing.md#add-to-workflow). Ang mga workflow mismo ay inaayos sa ilalim ng **Serving**; tingnan ang [Workflows](../serving/workflows.md).

## Pagsasama ng Mga Duplicate na Record {#merging-duplicate-records}

Kung may dalawang record ang iisang tao, pagsamahin ang mga ito mula sa record na nais mong itago. (Para hanapin ang mga duplicate sa buong directory, gamitin ang [Possible Duplicates](./searching-people.md#possible-duplicates) sa People page.)

1. Buksan ang record na nais mong **panatilihin** at i-click ang **Merge** sa ilalim ng household (kailangan mo ng pahintulot na mag-edit ng tao). Magbubukas ang **Find person to merge** panel sa itaas ng profile.
2. I-type ang pangalan ng kabilang tao at maghanap, pagkatapos i-click ang **merge** sa tabi ng record na aalisin.
3. Itatanong ng merge dialog ang *Merge `<this person>` with `<other person>`?* Kapag hindi nagkakasundo ang dalawang record — iba ang email, phone, address, birth date, larawan, household, at iba pa — ililista ng dialog ang field sa ilalim ng *Please resolve field conflicts:* kasama ang dalawang halaga. Piliin ang halagang itatago para sa bawat isa; hindi ka makakapagpatuloy hangga't walang napiling halaga ang bawat conflict.
4. I-click ang **Confirm**. Ipapakitang **Merging...** ang button habang gumagana ito, at ibabalik ka ng B1 sa People page.

Ang lahat mula sa aalisin na record ay ililipat sa isa na iyong pananatilihin: ang mga miyembro ng ibang household ay sasali sa household na ito, idaragdag ang mga group membership (ang group na kinabibilangan ng dalawang record ay itinatago nang isang beses), at ang attendance, donations, form submission, notes, documents, at [custom field](../settings/custom-fields.md) values ay mailipat lahat; mabubura ang aalisin na record. Hindi mo maaaring pagsamahin palayo ang sarili mong record. I-click ang **Close** sa panel para kanselahin nang hindi nagsasama.

## Pag-email sa Isang Tao {#emailing-a-person}

Kung may email address na nakatala ang tao, lalabas ang **Email** button sa tabi ng **Edit**, sa ilalim ng household sa kaliwa ng profile.

1. Sa profile ng tao, i-click ang **Email**.
2. Magbubukas ang **Email** dialog na may pangalan ng tao bilang pamagat, na nagpapakita ng **Sending to** kasama ang address ng tao.
3. Opsyonal na pumili ng naka-save na template mula sa **Load Template (optional)**.
4. Maglagay ng **Subject** at isulat ang mensahe.
5. I-click ang **Send Email**.

Para isulat ang mensahe sa sarili mong mail program, i-click ang **Open in my email app**.

:::info
Ang pagpapadala mula sa B1 ay gumagamit ng parehong approval at pang-araw-araw na limit gaya ng group email. Kung hindi pa naaaprubahan ang simbahan mo, hihilingin ng dialog na humiling ka ng review — maaari mo pa ring i-click ang **Open in my email app** habang naghihintay. Tingnan ang [Turning On Group Email for Your Church](../groups/group-members.md#turning-on-group-email-for-your-church). Dumederetso sa email app nila ang mga user na walang pahintulot na mag-edit ng group members kapag na-click nila ang **Email**.
:::

## Pag-text sa Isang Tao

Kung nakakonekta ang simbahan mo sa [texting provider](../settings/church-settings.md#texting), may pahintulot kang magpadala ng text, at may mobile phone number ang tao, lalabas ang **Text** button sa tabi ng **Email**. I-click ito, i-type ang iyong **Message**, at i-click ang **Send**. Ipinapakita ng dialog ang numerong pupuntahan ng text. Tingnan ang [Texting Group Members](../groups/group-members.md#texting-group-members) para sa paliwanag kung paano gumagana ang texting.

### Mga Text Reminder {#text-reminders}

Ang mga task, event, at serving reminder ay ipinapadala lamang bilang text sa mga taong in-on ang text messages. Sa parehong texting provider, pahintulot, at mobile number, ipinapakita ng record ng tao ang **Text reminders** sa ilalim ng mobile number niya, kasama ang **On** o **Off**. I-click ang **Turn on** para simulan ang pagpapadala ng reminder text, o **Turn off** para ihinto. Ito ang parehong switch ng **Text messages** sa sariling [Notification Preferences](../../b1-church/getting-started/notification-preferences.md) ng tao, kaya maaaring baguhin ito ninuman sa inyong dalawa. Ang taong sumagot ng STOP sa mga text ng simbahan mo ay hindi pa rin makakatanggap ng reminder text, kahit naka-on ang **Text reminders**; ipapakita ng kanyang record ang **Opted out of texts** hanggang sumagot siya ng START.

## Delivery Problems {#delivery-problems}

Kapag nabigo ang pagpapadala ng email, text, o app notification sa isang tao, itinatala ito ng B1. Nakikita ng staff na may pahintulot na mag-edit ng tao ang section na **Delivery problems** sa profile ng tao, na naglilista ng 25 pinakabagong pagkabigo, mula sa pinakabago. Gamitin ito para matukoy ang maling na-type na email address, numerong hindi makatanggap ng text, o address na nag-bounce, pagkatapos ayusin ang contact details gamit ang **Edit**. Hindi nagpapakita ng address ang app notifications, dahil device code lamang ito.

Nakatago ang section kapag walang nabigo.

## Documents {#documents}

Ang section na **Documents** sa profile ng tao ay naglalaman ng mga pribadong file at link para sa taong iyon, gaya ng sertipiko ng binyag, rekord ng klase sa pagiging miyembro, o link sa background check. Maaaring makita ng staff na may pahintulot na tingnan ang tao ang listahan at mag-download ng file. Ang pag-upload, pagdaragdag ng link, at pagbura ay nangangailangan ng pahintulot na mag-edit ng tao.

**Para mag-upload ng file:**

1. Sa profile ng tao, hanapin ang **Documents** at i-click ang **Upload**.
2. Piliin ang file at i-click ang **Upload**.

**Para magdagdag ng link:**

1. I-click ang **Add link**.
2. Maglagay ng **Name** at ang **Web address** (dapat magsimula sa `http://` o `https://`).
3. I-click ang **Add link**.

Ipinapakita ng bawat file ang **Name**, **Size**, at petsang **Added**, kasama ang aksyong **Download**; ang mga link ay may **Open**. I-click ang **Delete** para alisin ang file o link (hihingi ng kumpirmasyon, at hindi na ito mababawi). Ipinapakita ng linyang nasa ilalim ng listahan kung gaano na ang nagamit sa 100 MB na limit bawat tao.

:::info
Pribado ang mga dokumento ng tao. Palagi itong napupunta sa ChurchApps storage, kahit gumagamit ang simbahan mo ng sarili nitong [file storage](../settings/church-settings.md) provider, at ang bawat download ay gumagamit ng link na mag-e-expire pagkaraan ng ilang minuto. Kasama ang mga dokumento at link ng tao kapag ini-export mo ang kanyang data mula sa **Data Management**.
:::

## Pakikipagtrabaho sa Mga Form {#working-with-forms}

Maaari mong punan ang mga custom form nang direkta mula sa profile ng tao. Ito ay mga form na tinukoy ng user na maaari mong buuin sa pamamagitan ng pagsunod sa gabay na [Creating Forms](../forms/creating-forms.md).

1. Sa profile ng tao, hanapin ang **Forms** section. Inililista nito ang bawat form kasama ang kung ito ay **Submitted** o **Not submitted**.
2. I-click ang pangalan ng form para buksan ito (o i-click ang **All forms** para makita ang buong listahan).
3. I-click ang **edit icon** (lapis) sa form, punan ang mga detalye, at i-click ang **Save**.

Kapag naisumite na ang form, i-click ang **print icon** sa tabi nito para i-print ang mga sagot na napunan ng tao. Kapag iisa lamang ang submission ng tao sa isang form, ipinapakita ng form ang **Submitted** kasama ang petsa sa ibabaw ng mga sagot.

Kung napunta ang isang submission sa maling tao, i-click ang **Change person** icon (dalawang arrow) sa tabi nito para ilipat ito sa ibang tao o i-unlink. Tingnan ang [Changing the Person on a Submission](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Ang mga form na naka-link sa profile ng tao ay gumagamit ng **People** form type. Kung kailangan mo ng standalone na form (gaya ng event registration), tingnan ang [Stand Alone form option](../forms/creating-forms.md) sa gabay sa forms.
:::

:::tip
Kung isa o dalawang dagdag na impormasyon lamang ang kailangan mong subaybayan sa mga tao — petsa, numero, o oo/hindi na sagot — gamitin ang [Custom Fields](../settings/custom-fields.md) sa halip na form. Mas mabilis itong punan at maaaring hanapin nang direkta sa Advanced Search.
:::

## Pamamahala ng Mga Household {#managing-households}

Hinahayaan ka ng mga household na i-link ang mga miyembro ng pamilya. Lalo itong kapaki-pakinabang para sa [check-in](../attendance/check-in.md), kung saan maaaring i-check in ng magulang ang lahat ng anak niya nang sabay-sabay.

1. Sa profile ng tao, i-click ang **Edit** sa tabi ng heading na **Household** sa kaliwa.
2. Magbubukas ang household editor. Piliin ang **household role** ng kasalukuyang tao (hal. Head, Spouse, Child, Other).
3. I-click ang **Add** icon para magdagdag ng isa pang miyembro ng household.
4. Sa ilalim ng **Add Household Member**, i-type ang pangalan ng tao sa search box at pindutin ang **Enter** o i-click ang search icon. (Bago ka mag-type, may maikling listahan ng **Recent people** — ang mga taong pinili mo kamakailan sa anumang paghahanap ng tao, pagkatapos ang pinakabagong tao sa B1.)
5. Kapag lumabas ang tao sa resulta, i-click ang kanyang pangalan o ang add icon sa tabi nito. Mananatiling bukas ang paghahanap na may parehong resulta, kaya maaari kang magdagdag ng ilang miyembro ng pamilya mula sa iisang paghahanap ng apelyido. Hindi isinasama sa resulta ang mga taong nasa household na.
6. Piliin ang household role ng bawat bagong miyembro at i-click ang **Save** para tapusin ang setup ng household. Walang nase-save hangga't hindi mo ini-click ang **Save**.

Kung wala pa sa B1 ang tao, i-click ang **Add New Person** sa ilalim ng paghahanap. Bukod sa pangalan, title, email, at mobile phone, hinihingi ng dialog ang kanilang **Household Role** (Head, Spouse, Child, o Other). Gagawin ang bagong tao at ilalagay sa household na ito na may ganoong role; i-click ang **Save** para tapusin.

:::info Ano ang kinokontrol ng mga household role
Ang may role na **Head** o **Spouse** ay maaaring kumilos para sa mga miyembro ng household na may role na **Child** sa B1 app: sumagot sa kanilang [mga kahilingan sa paglilingkod](../../b1-church/plans/viewing-plans.md#your-childs-schedule), magtakda ng kanilang blockout date, at makita ang kanilang mga task. Natatanggap din nila ang mga kahilingan at reminder sa paglilingkod ng bata. Humihinto ito kapag ipinakita ng birth date ng bata na 18 na siya, at hindi kailanman ito nalalapat sa Head o Spouse na ang birth date ay nagpapakitang wala pa sa 18. Suriin ang mga role kung hindi makita ng magulang ang kanilang anak, o kung hindi dapat magkaroon ng access na ito ang isang tao.
:::
