---
title: "Mga Workflow"
description: "Gumawa ng mga Kanban-style na board sa B1 Admin para dalhin ang mga tao sa mga follow-up na hakbang, gamit ang mga awtomatikong email, text, at trigger na awtomatikong nagdaragdag ng mga tao."
---

# Mga Workflow

<div class="article-intro">

Inililipat ng mga workflow ang mga tao sa serye ng mga hakbang sa isang visual na board. Ang bawat tao ay nagiging card na lumilipat mula sa isang hakbang papunta sa susunod -- mula sa follow-up sa unang beses na bisita, hanggang sa proseso ng membership, sa pasasalamat sa unang beses na nagbigay, at kahit anong iba pa kung saan kailangan mong subaybayan ang maraming tao sa iisang hanay ng mga yugto. Maaaring humiling ang isang hakbang sa volunteer na gumawa ng isang bagay (tumawag, makipag-usap) **at** magpatakbo ng mga awtomatikong aksyon sa sarili nito -- magpadala ng email o text, maghintay ng ilang araw, idagdag ang tao sa isang grupo -- kaya sakop ng mga Workflow ang parehong follow-up na ginagawa ng tao at ang mga paulit-ulit na gawaing nakapaligid dito. Pinalalawak ng mga Workflow ang [Tasks](./tasks.md) bilang isang drag-and-drop na Kanban board para walang tao o bagay na malaglag sa pagitan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Siguraduhing umiiral sa B1 Admin ang mga taong gusto mong subaybayan
- Alamin kung paano gumagana ang [Tasks](./tasks.md), dahil ang bawat card sa board ay isang task
- Para magamit ang aksyong **Send Email**, gumawa muna ng mga email template na gusto mong ipadala (pinamamahalaan sa ilalim ng **Settings → Email Templates**)
- Para magamit ang aksyong **Send Text**, ikonekta muna ang isang [texting provider](../settings/church-settings.md#texting)
- Kailangan mo ng angkop na permiso sa Tasks. Magkahiwalay na antas ng permiso ang pagtingin, pag-edit ng card, at pamamahala ng mga workflow (tingnan ang [Roles & Permissions](../settings/roles-permissions.md))

</div>

## Pagtingin sa mga Workflow

Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa ng B1 Admin), palawakin ang **Serving**, at i-click ang **Workflows**. Nakalista ang iyong mga workflow sa isang table na nagpapakita ng **Category** at **Status** ng bawat isa (**Active** o **Inactive**). Kung gumagamit ka ng mga category, pinapayagan ka ng mga tab sa itaas ng listahan na i-filter ito ayon sa category. I-click ang alinmang workflow para buksan ang board nito.

## Paggawa ng Workflow

1. Sa pahina ng Workflows, i-click ang **Add Workflow**.
2. Piliin kung paano magsisimula:
   - **Blank workflow** -- magsimula sa wala at gumawa ng sarili mong mga hakbang.
   - **From a template** -- magsimula sa isang handa nang hanay ng mga hakbang na maaari mong i-edit. Kabilang sa mga built-in na template ang:
     - **New Visitor Follow-up** -- Magpadala ng welcome email → Personal na tawag sa telepono → Imbitahan sa susunod na hakbang → Connected
     - **Membership Class** -- Ipahayag ang interes → Magparehistro sa klase → Dumalo sa klase → Kumpletuhin ang membership
     - **First-time Giver Thank-you** -- Magpadala ng thank-you note → Ibahagi ang epekto ng pagbibigay → Stewarded
     - **Serving Assignment Confirmation** -- Humiling at maghintay ng tugon → Tumawag sa volunteer tungkol sa hindi nasagot na kahilingan (tingnan ang [Serving Assignment Confirmations](#serving-assignment-confirmations))

   Maaaring tumagal ng kaunting sandali ang pagbuo ng mga hakbang ng template. Habang gumagana ito, ang button na **Add Workflow** ay magbabasa ng **Creating...** at hindi na ito maaaring i-click muli, kaya hindi ka magkakaroon ng duplicate. Kung may magkamali, ipapakita ng pahina ang *"The workflow could not be created. Please try again."*
3. Bigyan ang workflow ng **Name**.
4. Opsyonal na magtalaga ng **Category** para pagsama-samahin ang mga kaugnay na workflow. Piliin ang **+ Add Category** sa ibaba ng dropdown para gumawa ng bago (i-type ang **New category name** at i-click ang check mark), o i-click ang lapis sa tabi ng umiiral na category sa dropdown para palitan ang pangalan nito. Ang mga workflow na walang category ay nakalistang **Uncategorized**.
   Para sa blank workflow, pipiliin mo rin ang **Workflow purpose** nito: **People follow-up** (ang karaniwang uri) o **Serving assignment confirmation**. Hindi na mababago ang purpose pagkatapos gawin ang workflow.
5. Iwanang **Active** ang workflow para maidagdag dito ang mga tao, o itakda sa **Inactive** para itago ito sa mga listahan ng add-to-workflow.
6. I-click ang **Save**.

:::tip
Gamitin ang button na **Duplicate** sa listahan ng Workflows para kopyahin ang umiiral na workflow -- kasama ang mga hakbang, awtomatikong aksyon, at routing nito -- bilang panimulang punto ng bago.
:::

## Pagbuo ng Board gamit ang mga Hakbang {#building-the-board-with-steps}

Ang bawat workflow board ay binubuo ng **mga hakbang**, na ipinapakita bilang mga column mula kaliwa pakanan. Magbukas ng workflow at gamitin ang **Add Step** para gawin ang bawat yugto ng iyong proseso.

Kapag nagdagdag o nag-edit ka ng hakbang, maaari mong i-configure ang:

- **Step Name** -- ang heading ng column (halimbawa, "Welcome Call" o "Awaiting Registration").
- **Instructions** -- opsyonal na tagubilin para sa sinumang gagawa sa card, tulad ng script sa tawag o checklist. Lumalabas ang mga ito sa itaas ng bawat card sa hakbang na ito (tingnan ang [Working the Board](#working-the-board)). Iwanang walang laman kung wala. Kinokopya ng pag-duplicate ng workflow ang instructions ng bawat hakbang.
- **Due in (days)** -- awtomatikong nagtatakda ng due date kapag pumasok ang card sa hakbang na ito. Ang mga card na lampas na sa due date ay minamarkahang **Overdue**.
- **Default assignee** -- ang taong o grupong awtomatikong itinatalaga sa mga bagong card sa hakbang na ito. Kapag tao ang default assignee, makakatanggap sila ng notification at [email](#assignment-emails) na may itinalagang card sa kanila.
- **Automated actions** -- mga bagay na awtomatikong ginagawa ng sistema kapag dumating ang card (tingnan sa ibaba).
- **Routing** -- kung saan pupunta ang card kapag umalis ito sa hakbang (tingnan ang [Routing](#routing-cards-with-outcomes-and-conditions)).

I-drag ang mga column ng hakbang sa pagkakasunod-sunod na tumutugma sa iyong proseso. Tinutukoy din ng pagkakasunod-sunod ang default na landas ng card kapag walang ibang routing na nalalapat.

:::info
I-save muna ang bagong hakbang. Nakakabit ang mga awtomatikong aksyon at routing sa hakbang, kaya mabubuksan lang ng editor ang mga seksyong iyon kapag umiiral na ang hakbang.
:::

## Mga Awtomatikong Aksyon

Ang bawat hakbang ay maaaring maglaman ng listahan ng **automated actions** na tumatakbo nang mag-isa sa sandaling **pumasok** ang card sa hakbang -- bago pa ito hawakan ng sinuman. Ganito napapatakbo ng isang hakbang ang pag-prompt sa volunteer *at* ang pag-aasikaso sa mga paulit-ulit na gawain sa paligid ng follow-up.

Sa step editor, buksan ang **Automated actions**, i-click ang **Add Action**, piliin ang uri, at punan ang mga setting nito. Magdagdag ng kasing dami ng kailangan mo; tumatakbo ang mga ito **mula itaas hanggang ibaba, ayon sa pagkakasunod**. I-click ang **Save** sa hakbang para mai-save nang sabay ang hakbang at lahat ng aksyon nito. Ang pag-alis ng aksyon gamit ang trash icon nito ay agad na nagkakabisa.

| Aksyon | Ano ang ginagawa nito |
|---|---|
| **Wait** | Pinipigil ang card nang ilang araw bago magpatuloy (tingnan sa ibaba). |
| **Send Email** | Nagpapadala sa tao ng email template na pipiliin mo. Maaari mong i-override ang subject line. |
| **Send Text** | Nagte-text sa tao ng mensaheng isusulat mo, sa pamamagitan ng [texting provider](../settings/church-settings.md#texting) ng iyong simbahan. |
| **Add to Group** | Idinadagdag ang tao sa isang [group](../groups/index.md) na pipiliin mo. |
| **Remove from Group** | Inaalis ang tao sa isang grupong pipiliin mo. |
| **Record Attendance** | Minamarkahang present ang tao sa service time ng isang grupo na kasalukuyang nagaganap (tingnan sa ibaba). |
| **Add to Workflow** | Sinisimulan ang tao sa ibang workflow -- kapaki-pakinabang para sa paglilipat sa pagitan ng mga proseso. |
| **Add Note** | Nagtatala ng note sa kasaysayan ng card. |
| **Set Field** | Ina-update ang isang field sa record ng tao: isang built-in na field o isa sa mga [custom fields](../settings/custom-fields.md) ng simbahan mo (tingnan ang [Setting a field](#setting-a-field)). |
| **Call Webhook** | Ipinapadala ang mga detalye ng card sa isang web address (URL) na ibibigay mo, para sa pagkonekta sa ibang sistema (tingnan ang [Calling a webhook](#calling-a-webhook)). |
| **Create Task** | Gumagawa ng [task](./tasks.md) gamit ang **Task title** at opsyonal na description na ilalagay mo, at itinatalaga sa taong pipiliin mo. Punan ang **Task due in days** para magkaroon ng due date ang task. |
| **Notify Person** | Nagpapadala sa staff member o volunteer na pipiliin mo ng email at B1 notification tungkol sa card (tingnan sa ibaba). |

Kailangan din ng ilang aksyon ng permiso para gawin nang manwal ang parehong bagay. Hindi kasama sa listahan ng uri ng aksyon ang mga aksyong hindi mo maidadagdag:

| Aksyon | Kailangan din ng |
|---|---|
| **Send Email**, **Add to Group**, **Remove from Group** | **Edit Group Members** |
| **Send Text** | **Send Text Messages** |
| **Record Attendance** | **Edit Attendance** o **Checkin** |
| **Call Webhook** | **Edit Church Settings** |
| **Set Field** | Sarili nitong permiso sa pag-edit ng field, kung mayroon ito |

Maaari mo pa ring i-save ang hakbang na mayroon nang isa sa mga aksyong ito, basta't hindi mo babaguhin ang aksyong iyon. Para mag-duplicate ng workflow, kailangan mo ang permiso para sa bawat aksyon dito.

Sumusunod ang talahanayan ng mga aksyon sa pagkakasunod-sunod ng listahan ng uri ng aksyon. Nagsisimula ang bagong aksyon bilang **Wait** hanggang pumili ka ng ibang uri. Ang mga workflow ng [serving assignment confirmation](#serving-assignment-confirmations) ay may bahagyang ibang listahan, na may **Send serving request** sa halip na **Send Email**, **Send Text**, at **Add to Workflow**.

Matapos matapos ang lahat ng aksyon ng isang hakbang, **nananatili ang card sa hakbang na iyon** para mahawakan ng isang tao -- maliban na lang kung may awtomatikong route na naglilipat dito pasulong (tingnan ang [Fully automated steps](#fully-automated-steps)).

:::info
Tumatakbo lang ang mga awtomatikong aksyon kapag dumating ang card sa karaniwang daloy -- kapag unang idinagdag ito, kapag may outcome o awtomatikong route na nagdala nito, o pagkatapos matapos ang isang Wait. **Hindi** ito muling tumatakbo kapag manwal na inilipat ng staff member ang card sa hakbang o ibinalik ito, para hindi makatanggap ang tao ng parehong email nang dalawang beses.
:::

### Pagpapadala ng email {#sending-email}

Piliin ang **Send Email**, pumili ng isa sa mga email template mo, at opsyonal na mag-type ng sariling subject. Kapag pumasok ang card sa hakbang, awtomatikong natatanggap ng tao ang email na iyon. (Kung walang naka-file na email address ang tao, lalaktawan lang ng hakbang ang aksyong ito, maliban na lang kung i-on mo ang [head of household fallback](#head-of-household-fallback).) Pinupunan ng sarili nilang detalye ang [merge fields](../settings/email-templates.md#merge-fields) sa template, tulad ng `{{firstName}}` o `{{donorNumber}}`. Kung ang trigger na **Donation · Created** ang nagsimula ng workflow, pinupunan ng mga gift field na `{{amount}}`, `{{giftDate}}`, `{{fund}}`, at `{{receipt}}` ang mula sa handog na iyon, kahit sa mga hakbang na tumatakbo pagkatapos ng Wait. Tingnan ang [Gift merge fields](../settings/email-templates.md#gift-merge-fields).

Kapag naipadala na ang email, itinatala ng kasaysayan ng card ang **Email sent**. Kapag hindi ito naipadala -- halimbawa, dahil hindi pa naaaprubahan ang email ng simbahan mo o naabot na ang pang-araw-araw na limitasyon -- walang idinadagdag na entry na "Email sent".

:::info
Lumalabas lang ang mga email ng workflow pagkatapos maaprubahan ang simbahan mo na magpadala ng group email, at binibilang ang mga ito sa pang-araw-araw na limitasyon ng email ng simbahan mo. Tingnan ang [Turning On Group Email for Your Church](../groups/group-members.md#turning-on-group-email-for-your-church). Nagbababala ang aksyong **Send Email** sa step editor kapag hindi ipapadala ang mga email na ito: *"Your church's email hasn't been approved yet..."* kung nakabinbin pa ang pag-apruba, o *"Your church's email is paused..."* kung may bumalik na mensahe o na-report bilang spam kamakailan.
:::

### Pagtatala ng attendance

Piliin ang **Record Attendance** at i-click ang **Pick group** para piliin ang grupong dapat itala ang attendance. Kapag tumakbo ang aksyon, minamarkahang present ang tao para sa service time ng grupong iyon na kasalukuyang nagaganap -- katulad ng kung nag-check in siya. Kapaki-pakinabang ito kasama ng trigger na nagdaragdag ng mga tao sa workflow habang dumarating sila, para mabilang sila nang walang hiwalay na check-in.

- Sinusukat ang attendance sa sandaling **ginawa** ang card, kaya hindi ito maitutulak sa labas ng serbisyo ng isang **Wait** na nauna sa workflow.
- Tanging ang mga service time na may araw at oras ng simula ang binibilang. Kapag wala sa mga service time ng grupo ang kasalukuyang nagaganap sa sandaling iyon, walang maitatala at itinatala ng kasaysayan ng card ang **No scheduled service in progress — attendance not recorded**.
- Kapag naitala na ang attendance, ipinapakita ng kasaysayan ng card ang **Attendance recorded** kasunod ng pangalan ng grupo. Ang pagpapatakbo muli ng aksyon para sa parehong serbisyo ay hindi magbibilang sa tao nang dalawang beses.

### Pag-notify sa isang tao

Piliin ang **Notify Person**, i-click ang **Pick person**, at opsyonal na mag-type ng **Message**. Kapag pumasok ang card sa hakbang, makakatanggap ang taong iyon ng email at B1 notification na may pangalan ng taong nasa card, ang mga pangalan ng workflow at hakbang, ang mensahe mo, at isang link para buksan ang card. Gamitin ito para bigyan ng abiso ang staff member o ministry leader -- halimbawa, *"Notify the pastor when someone reaches the Membership Interview step."* Itinatala ng kasaysayan ng card ang **Notified** kasunod ng pangalan ng tao.

### Pagpapadala ng text {#sending-a-text}

Piliin ang **Send Text** at i-type ang **Text message** (hanggang 1,600 character). Kung may naka-save na [text templates](../settings/email-templates.md) ang simbahan mo, lalabas ang listahang **Start from a template** sa itaas ng kahon. Kapag pumili ka ng isa, kokopyahin ang teksto ng template sa mensahe, at maaari mo pa rin itong i-edit. May sarili nang kopya ang hakbang, kaya hindi makakaapekto sa hakbang ang mga susunod na pagbabago sa template. Kapag pumasok ang card sa hakbang, natatanggap ng tao ang text na iyon sa kanyang mobile phone. Para i-personalize ang mensahe, i-click ang isang chip sa ibaba ng kahon ng mensahe -- **First Name**, **Last Name**, **Display Name**, **Church Name**, o **Donor Number** -- para ilagay ang `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`, o `{{donorNumber}}` sa kinaroroonan ng cursor mo. Pupunan ng detalye ng tao ang bawat isa kapag naipadala ang text. Ang **Donor Number** ay ang numerong nasa record ng tao, at mananatiling blangko kung wala siyang numero. Inilalagay ng mga chip na **Amount**, **Gift Date**, **Fund**, at **Receipt** ang mga gift field, na pinupunan lamang kapag ang trigger na **Donation · Created** ang nagsimula ng workflow. Halimbawa: `Thanks {{firstName}} for your gift of {{amount}} to {{fund}}!`

- Kung walang naka-file na mobile phone ang tao, walang text na ipapadala at itinatala ng kasaysayan ng card ang **Text skipped: no mobile phone**.
- Kung nag-opt out ang tao, walang text na ipapadala at itinatala ng kasaysayan ng card ang **Text skipped: opted out**.
- Kapag naipadala na ang text, itinatala ng kasaysayan ng card ang **Text sent**. Kung pumalya ang pagpapadala -- halimbawa, dahil walang nakakonektang texting provider o naubusan ng texting credits ang simbahan mo -- itinatala ang pagkabigo sa kasaysayan ng card at tumatakbo pa rin ang natitirang aksyon ng hakbang.

:::warning
Ipinapadala ang mga text sa pamamagitan ng sarili mong [texting provider](../settings/church-settings.md#texting) ng simbahan. Kapag walang nakakonektang provider, nagbababala ang action editor ng *"No texting provider is set up"* at hindi ipapadala ang mga text. Kapag WhatsApp ang gamit, hanggang humigit-kumulang 900 karakter lamang ang text at ipinapadala ito sa isang template na inaprubahan ng Meta. Tingnan ang [WhatsApp Texting](../settings/whatsapp.md#sending-messages).
:::

### Pagpapadala sa head of household {#head-of-household-fallback}

Madalas walang sariling email address o mobile phone ang mga anak at iba pang miyembro ng pamilya, kaya hindi kailanman makararating sa kanila ang pagbati sa kaarawan o anibersaryo. May checkbox ang **Send Email** at **Send Text**, ang **If the person has no email or mobile phone, send to the head of household**. Naka-off ito bilang default.

Kapag naka-on ito at ang taong nasa card ay **walang** email address **at walang** mobile phone, ipapadala ang email o text sa taong minarkahang **Head** sa kanyang household. Ginagamit pa rin ng mga merge field tulad ng `{{firstName}}` ang sariling pangalan ng miyembro ng pamilya, kaya tunog sa kanya ang pagbati.

- Itinatala ng kasaysayan ng card ang **Email sent to head of household** o **Text sent to head of household**, kasunod ng pangalan ng head.
- Kung may email ang tao pero walang mobile phone (o kabaligtaran), walang magbabago: matatanggap niya ang kaya niyang tanggapin, at lalaktawan ang kabilang aksyon gaya ng dati.
- Kung walang head ang household, o walang email ang head (para sa email) o walang mobile phone ang head (para sa text), itinatala ng kasaysayan ng card ang **Email skipped: no email** o **Text skipped: no mobile phone**. Ang head na nag-opt out sa text ay nilalaktawan na may **Text skipped: opted out**.
- Hindi kailanman napupunta sa ibang tao ang sariling card ng head.

Bawat aksyon ang setting na ito, kaya maaari mo itong i-on para sa pagbati sa kaarawan at i-off para sa mga mensaheng para sa tao lamang, tulad ng pasasalamat sa handog.

### Pagtatakda ng field {#setting-a-field}

Piliin ang **Set Field**, piliin ang **Field**, at ilagay ang **Value** na ise-save sa tao ng card.

- Nakalista muna ang **Built-in fields**, ayon sa nakaimbak na pangalan nila: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state`, at `zip`. Anuman ang i-type mo sa **Value** ay sine-save nang eksakto, kaya itugma ang baybay na ginagamit ng B1 (halimbawa *Member* o *Regular Attendee*).
- Nakalista ang **Custom fields** pagkatapos ng mga built-in, ayon sa pangalan. Kapag may custom fields ang simbahan mo, hahatiin ang listahan sa ilalim ng mga heading na **Person fields** at **Custom fields**. Tumutugma ang input ng **Value** sa uri ng field: listahan ng mga opsyon para sa Multiple Choice, **Yes** o **No** para sa Yes/No, date picker para sa Date, number box para sa Whole Number at Decimal, at text box para sa Textbox.

Ang paglipat papunta o mula sa isang custom field ay nagbubura ng value, dahil ang value ng custom field ay akma lamang sa sarili nitong uri. Kapag tumakbo ang aksyon, itinatala ng kasaysayan ng card ang **Set** kasunod ng field: ang pangalan ng custom field, o ang nakaimbak na pangalan ng built-in na field.

Kung nabura ang custom field habang ginagamit pa ito ng aksyon, ipapakita ng step editor ang *This custom field no longer exists, so nothing will be set. Pick another field.* Hangga't hindi ka pumipili ng ibang field, papalya ang aksyon sa bawat pagtakbo nito. Itinatala ang pagkabigo sa kasaysayan ng card at tumatakbo pa rin ang natitirang aksyon ng hakbang.

### Pagtawag sa webhook {#calling-a-webhook}

Piliin ang **Call Webhook** at i-paste ang address ng ibang sistema sa **Webhook URL (https)**. Kapag pumasok ang card sa hakbang, nagpapadala ang B1 ng isang HTTP `POST` sa address na iyon, na may header na `Content-Type: application/json` at ang JSON body na ito:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

Tinutukoy ng `cardId`, `workflowId`, at `stepId` ang card at ang hakbang na kinaroroonan nito. Ang `personId` at `personName` ay ang id at pangalan ng taong tungkol sa card. (Sa bihirang card na tungkol sa iba, gaya ng grupo sa trigger na **Group · Created**, ang mga ito ang naglalaman ng id at pangalan ng record na iyon.) Ang limang field na ito ang lahat ng ipinapadala ng B1.

:::warning
**Hindi napipirmahan** ang request na ito. Walang signature header at walang shared secret, kaya hindi mapapatunayan ng tatanggap na sistema na galing sa B1 ang tawag. Kung kailangan mo ng napipirmahang delivery na muling sinusubukan kapag pumalya, gumawa ng webhook sa ilalim ng **Settings → Developer → Webhooks**. Tingnan ang [Developer Settings](../integrations/developer-settings.md#webhooks). Ang mga webhook na iyon ay tumatakbo kapag nagbago ang mga record sa B1 (may nadagdag na tao, may naisumiteng form, at iba pa), hindi kapag pumasok ang card sa isang hakbang.
:::

- Dapat magsimula sa `https` ang address at maaabot ito mula sa pampublikong internet. Hindi tatawagin ng B1 ang `localhost`, mga hostname na nagtatapos sa `.local` o `.internal`, o anumang address na nagre-resolve sa private, loopback, link-local, o cloud-metadata IP. Nilalaktawan ang address na hindi pumasa sa pagsusuring ito: walang ipinapadala at walang idinadagdag sa kasaysayan ng card.
- Ipinapadala ng B1 ang request nang isang beses at naghihintay nang hanggang 10 segundo para matapos ito. Hindi nito sinusundan ang mga redirect at hindi ito nag-uulit.
- Kapag natapos ang request, itinatala ng kasaysayan ng card ang **Webhook sent**, anuman ang status code na isinagot ng ibang sistema. Kung hindi matapos ang request (halimbawa, pumalya ang koneksyon o nag-time out), itinatala ang pagkabigo sa kasaysayan ng card at tumatakbo pa rin ang natitirang aksyon ng hakbang.

### Paghihintay ng ilang araw (drip sequences)

Pinipigil ng aksyong **Wait** ang card sa bilang ng araw na itinakda mo. Habang naghihintay, lumalabas na **Snoozed** ang card. Sinusuri ng B1 ang mga tapos nang wait kada 30 minuto, kaya bumabalik ang card sa loob ng halos kalahating oras matapos matapos ang wait. Kapag tapos na ang wait:

1. Tatakbo ang **natitirang aksyon sa parehong hakbang** -- para makagawa ka ng drip na tulad ng **Send email → Wait 3 days → Send a reminder email**.
2. Pagkatapos, kung may awtomatikong route ang hakbang, lilipat pasulong ang card; kung wala, mananatili ito sa hakbang para kunin ng isang tao.

:::tip
Ang **Wait** sa pinakasimula ng hakbang ay simpleng paraan para "pigilin" ang card bago ito ipakita sa volunteer -- halimbawa, *Wait 7 days, then a coach reaches out*.
:::

## Pagdaragdag ng Tao bilang Card

May ilang paraan para ilagay ang mga tao sa board:

- **Mula sa board** -- I-click ang **Add Card** sa ibaba ng column ng hakbang at pumili ng tao. Nagsisimulang maghanap ang person search habang nagta-type ka. Kung walang tumutugma at may karapatan kang mag-edit ng tao, ipapakita ng search ang **No records found** kasama ang link na **Add New Person**, para makagawa ka ng tao at maidagdag ang card niya sa isang hakbang. Maaari ka ring pumili ng grupo, at bawat miyembro ng grupong iyon ay idaragdag bilang card.
- **Mula sa record ng isang tao** -- Gamitin ang **Add to Workflow** sa pahina ng isang tao para ilagay siya sa workflow.
- **Mula sa People search** -- Pumili ng maraming tao at gamitin ang bulk na aksyong **Add to Workflow** para maidagdag silang lahat nang sabay.
- **Awtomatiko gamit ang trigger** -- Magdagdag ng tao kapag may nangyari, tulad ng pagsusumite ng form o unang handog (tingnan ang [Triggers](#triggers) sa ibaba).

Ang pagdaragdag ng tao nang manwal, o gamit ang aksyong **Add to Workflow** ng hakbang, ay hindi kailanman nagbibigay sa kanila ng pangalawang bukas na card sa parehong workflow. Kung may bukas na silang card, nilalaktawan sila (sa bulk na pagdaragdag, ang mga walang card lamang ang nakakakuha ng bagong card). Kapag nasara na ang card nila, maaari mo na silang idagdag muli. Sa halip, sinusunod ng mga trigger ang sarili nilang setting na **Only once per person**.

## Pagtatrabaho sa Board {#working-the-board}

Magbukas ng workflow para makita ang board nito. Ipinapakita ng bawat card ang pangalan ng tao, kung kanino ito itinalaga, at isang due-date o status chip (**Overdue** o **Snoozed**). Ipinapakita rin ng column ng hakbang ang maliliit na badge para sa mga awtomatikong aksyong tumatakbo rito at mga annotation para sa routing nito, na nagbibigay sa iyo ng mabilisang mapa kung paano dumadaloy ang mga card. Sa loob ng bawat column, nasa itaas ang card na pinakahuling pumasok sa hakbang.

Kapag may mga card na ang board, dalawang menu sa itaas nito ang nagbabago sa nakikita mo:

- Ang sort menu -- **Newest first** (ang default), **Oldest first**, **First name**, o **Last name**. Nalalapat ang sort sa bawat column.
- Ang assignee filter -- **All cards** (ang default), **My cards** (mga card na itinalaga sa iyo), **Unassigned**, o isang tao o grupo na may card sa board na ito. Kapag binago ang filter na ito, nabubura ang anumang card na napili mo.

- **Ilipat ang card** -- I-drag ang card mula sa isang column papunta sa susunod habang umuusad ang tao.
- **Buksan ang card** -- I-double-click ang card (o i-click ito) para buksan ang detail drawer nito, kung saan maaari mong baguhin ang hakbang, muling italaga ito, magdagdag ng note, at tingnan ang mga nangyari na.

Kung may [instructions](#building-the-board-with-steps) ang hakbang ng card, lalabas ang mga ito sa isang shaded na kahon sa itaas ng drawer, para makita ng may hawak ng card kung ano ang dapat gawin sa hakbang na ito. Ang card na idinagdag ng isang [trigger](#triggers) ay nagpapakita rin ng **Added by trigger:** kasunod ng pangalan ng trigger.

Mula sa card drawer, maaari mong:

- **I-assign** ang card sa ibang tao o grupo. Kapag tao ang bagong assignee, makakatanggap sila ng notification at [email](#assignment-emails), maliban kung itatalaga mo ang card sa sarili mo.
- **I-snooze** ang card nang 1 araw, 3 araw, o 1 linggo para pansamantalang itago ang due date nito, o piliin ang **Pick a date…** at pumili ng araw sa **Snooze until** window (bukas o mas huli pa), saka i-click ang **Snooze**. Gigising ang card sa simula ng araw na iyon.
- **Send Back** sa nakaraang hakbang o **Skip** papunta sa susunod na hakbang.
- **Pin assignment** -- panatilihin ang parehong may-ari ng card kahit gumagalaw ito sa pagitan ng mga hakbang. Bilang default, kapag inilipat ang card sa bagong hakbang, muling itinatalaga ito sa default assignee ng hakbang na iyon; pinapanatili ng pin ang kasalukuyang taong responsable sa buong proseso.
- **Complete** ang card para tapusin ito, o piliin ang button na **Outcome** kung may naka-configure na outcome ang hakbang (tingnan ang [Routing](#routing-cards-with-outcomes-and-conditions)).
- **Remove card** -- alisin ang card sa board nang hindi ito tinatapos, halimbawa kapag may naidagdag na tao nang hindi sinasadya. Pagkatapos mong kumpirmahin, isasara ang card at aalisin ito sa listahan ng lahat. Walang outcomes, routes, o step actions na tatakbo, at itinatago ang kasaysayan nito na may entry na **Removed**. Para sa [serving assignment confirmation](#serving-assignment-confirmations) card, ang pag-alis dito ay nagsasara ng kahilingan sa parehong paraan.
- **Magdagdag ng notes** at tingnan ang **Activity** ng card -- isang log ng mga awtomatikong aksyong tumakbo na (mga email na naipadala, mga wait, at iba pa), kasama ang petsa at oras ng bawat isa.

Para sa card na tungkol sa isang tao, ipinapakita rin ng drawer ang mobile phone at email ng taong iyon bilang mga link na maaari mong i-tap para tawagan o i-email, kasama ang link na **View profile** kung may pahintulot kang tingnan ang mga tao. Nakikita ng taong itinalaga sa card ang telepono at email kahit walang access sa People. Kung may karapatan kang mag-edit ng group members, ang pag-click sa email address ay magbubukas ng **Email** window, kung saan maaari kang mag-load ng naka-save na template at magpadala mula sa B1 (tingnan ang [Emailing a Person](../people/adding-people.md#emailing-a-person)); kung hindi, bubuksan nito ang sarili mong email app.

Naka-save kasama ng card ang mga note. Mababasa at makakapagdagdag ng sarili nilang note ang sinumang makakabukas ng card -- kasama ang taong o grupong itinalaga rito. Ang mga hindi makabukas ng card ay hindi makikita ang mga note nito. Kapag may nagdagdag ng note, nakakatanggap ng notification ang taong itinalaga sa card (o ang lahat ng nasa itinalagang grupo), kasama ang sinumang sumulat na ng note sa card. Hindi nakakatanggap ng notification ang taong sumulat ng note.

### Mga email ng pagtatalaga {#assignment-emails}

Kapag naitalaga ang card sa isang tao, agad siyang padadalhan ng email ng B1. Ipinapakita ng email kung sino ang tungkol sa card, ang workflow at hakbang, ang petsa ng paggawa at due date, at kung sino ang itinalaga rito. Binubuksan ng button nitong **Buksan ang card** ang card sa B1 mobile web app. Tingnan ang [Aking mga Gawain](../../b1-church/getting-started/my-tasks.md).

Hindi nakakatanggap ng email na ito ang mga taong pinatay ang email para sa **Tasks & Follow-Ups** sa kanilang [Mga Kagustuhan sa Notification](../../b1-church/getting-started/notification-preferences.md). Ang mga card na itinalaga sa grupo ay hindi nagpapadala ng ganitong email.

### Bulk actions

Piliin ang mga checkbox ng maraming card para sabay-sabay silang aksyunan. Para piliin ang bawat card sa isang hakbang nang sabay, lagyan ng check ang kahon na **Select all** sa header ng column ng hakbang na iyon; lagyan ulit ng check para alisin ang pagkakapili. Lalabas ang isang toolbar na nagpapahintulot sa iyong **Complete**, **Snooze** (kasama ang **Pick a date…**), **Assign** (muling pagtatalaga), o **Move to…** sa ibang hakbang para sa lahat ng napiling card nang sabay.

## Pagruruta ng Card gamit ang mga Outcome at Kondisyon {#routing-cards-with-outcomes-and-conditions}

Kinokontrol ng routing kung saan pupunta ang card kapag umalis ito sa isang hakbang. Buksan ang editor ng hakbang para i-configure ang dalawang uri ng routing.

### Mga outcome button

Ang mga outcome ay mga button na lumalabas sa card drawer kapag tinatapos mo ang card sa hakbang na iyon. Sa halip na iisang button na **Complete**, maaari kang mag-alok ng mga pagpipiliang tulad ng "Joined a Group" o "Not Interested." Maaaring:

- Ipadala ang card sa **ibang hakbang** sa workflow na ito,
- **Ipasa ang card** sa ibang workflow nang buo, o
- **Isara** ang card.

Dahil dito, maaaring sumanga ang isang desisyon sa iba't ibang landas para sa tao.

### Awtomatikong routing (may kondisyon) {#automatic-routing-conditional}

Inililipat ng mga awtomatikong route ang card pasulong **sa sandaling pumasok ito sa hakbang** (at pagkatapos matapos ang mga awtomatikong aksyon nito), nang walang kailangang mag-click ang sinuman, kung tumutugma ang tao sa isang hanay ng mga kondisyon. Magdagdag ng route, piliin ang target na hakbang, at tukuyin ang isa o higit pang **conditions** (halimbawa, campus, edad, o membership status ng tao). Maaaring itugma nang eksakto ang mga text field, o gamit ang **contains**, **starts with**, o **ends with**. Ang route na walang kondisyon ay tumutugma sa lahat.

Maaaring ihambing ang mga date condition (Today's Date, Birth Date, o Anniversary) sa buong petsa o sa bahagi lamang nito -- ang araw ng linggo, ang **Day of Month**, ang **Month**, o ang bilang ng taon na lumipas. Para sa Birth Date o Anniversary ng tao, nag-aalok ang **Day of Month** ng kamag-anak na opsyong **Today**, kaya ang kondisyong tulad ng *Birth Date · Day of Month = Today* ay tumutugma sa mga taong ang kaarawan ay sumasapit sa petsa ngayon. Nag-aalok ang **Month** ng **Previous Month**, **Current Month**, at **Next Month**. Kinakalkula ang mga kamag-anak na halagang ganito gamit ang time zone ng simbahan mo, kaya tumutugma ang mga ito sa araw ng kalendaryo ng simbahan mo at hindi sa server.

Ang grupo ng mga kondisyon sa **Giving** ay may **Lapsed regular giver**, na naghahanap ng mga taong dating regular na nagbibigay at pagkatapos ay tumigil. Magtakda ng tatlong numero: *Gave in at least* **3** *of the last* **12** *weeks, then nothing in the last* **3** *weeks* (ang mga iyon ang default). Binibilang pabalik ang mga linggo mula ngayon, ayon sa time zone ng simbahan mo, at hindi binibilang ang na-refund na handog. Pinakakapaki-pakinabang ito sa [schedule trigger](#schedule-triggers) -- halimbawa, lingguhang panuntunan na nagdaragdag ng mga lapsed giver sa board ng follow-up para sa pastoral care. Tinitingnan lamang ng kondisyon ang mga petsa ng handog, hindi kailanman ang halaga, at hindi kailanman ipinapakita ng mga card at alerto ang mga halaga. Dahil inilalantad nito kung sino ang tumigil sa pagbibigay, makikita lamang ng mga taong makakatingin ng donasyon ang opsyong ito at makakapagdagdag, makakapagbago, o makakapag-alis nito.

Kung hindi masuri ang mga kondisyon ng isang route sa anumang dahilan, ituturing na hindi tumutugma ang route na iyon. Mananatili ang card sa hakbang (o susunod sa ibang route na tumutugma) sa halip na ma-stuck.

:::info
Sa board, nagpapakita ang bawat column ng hakbang ng maliliit na annotation na naglalarawan sa routing nito -- halimbawa, label ng outcome o "if matches" na sinusundan ng arrow papunta sa target na hakbang o workflow.
:::

## Mga Ganap na Awtomatikong Hakbang {#fully-automated-steps}

Maaari mong gawing tumakbo nang mag-isa ang isang hakbang, nang walang sinumang nagtatrabaho rito. Bigyan ang hakbang ng mga **awtomatikong aksyon** nito at magdagdag ng **awtomatikong route** (walang kondisyon) na tumuturo sa susunod na hakbang. Kapag pumasok ang card, tatakbo ang mga aksyon, at agad itong isusulong ng route -- dadaan ang card nang diretso.

:::tip
Pagsamahin ito sa **Wait**: *Send welcome email → Wait 3 days → automatically advance to the "Personal call" step.* Ang email at timing ay awtomatikong hinahawakan, at makikita lang ng volunteer ang card kapag oras na para sa personal na pakikipag-ugnayan.
:::

## Mga Trigger {#triggers}

Dinadagdag ng mga trigger ang mga tao sa workflow nang awtomatiko kapag may nangyari, kaya hindi mo na kailangang magdagdag ng card nang manwal. Sa isang workflow board, i-click ang tab na **Triggers**, saka ang **Add Trigger**. Bigyan ang trigger ng **Name** (lalabas ito sa bawat card na nagagawa nito bilang **Added by trigger:**), saka pumili ng isa sa dalawang uri gamit ang toggle sa itaas -- **When something happens** o **On a schedule**. Hindi na mababago ang uri kapag na-save na ang trigger. Ang pagdaragdag, pag-edit, pag-pause, at pagbura ng trigger ay nangangailangan ng permiso sa pamamahala ng workflow (tingnan ang [Who Can Do What](#who-can-do-what)).

### Mga event trigger

Tumatakbo agad kapag nagbago ang isang record sa B1. Sa ilalim ng **When this happens**, piliin ang event:

| Event | Tungkol sa card ang | Mga field na maaari mong itugma |
|---|---|---|
| **Person · Created** / **Person · Updated** | ang tao | **Membership Status**, **Gender**, **Marital Status** |
| **Donation · Created** | ang donor | **Amount**, **Method**, **First-Time Donor** (Yes/No), **Donor Membership Status**, **Fund** |
| **Recurring gift · Created** | ang donor | **Amount**, **Fund**, **Frequency** (**Weekly**, **Every 2 Weeks**, **Monthly**, **Quarterly**, **Annually**) |
| **Group · Member Joined** / **Group · Member Left** / **Group · Join Requested** | ang miyembro | **Group**, **Group Name** |
| **Group · Created** | ang grupo | **Group Name**, **Category** |
| **Form · Submitted** | ang taong tungkol sa form, o kung wala, ang naka-sign in na taong nagsumite nito. Ang submission na walang kaugnay na tao ay nakakakuha ng card na pinangalanan ayon sa nagsumite o sa form | **Form**, **Submitter Membership Status** |
| **Check-In · Recorded** | ang taong nag-check in | **Group**, **Membership Status** |
| **Event · Registration Created** / **Event · Registration Cancelled** | ang nagparehistro | **Event**, **Registrant Membership Status** |
| **List · Member Added** / **List · Member Removed** | ang tao | **List**, **List Name** |

Ilang halimbawa: idagdag ang sinumang nagiging *Visitor* o *Guest* (ang status na ibinibigay sa mga taong nagparehistro mismo) gamit ang **Person · Updated**; idagdag ang unang beses na nagbigay o malaking handog sa workflow ng pasasalamat gamit ang **Donation · Created**; pasalamatan ang donor na nagpasyang magbigay nang regular gamit ang **Recurring gift · Created** (tumatakbo ito minsan, sa unang pag-set up ng recurring gift, at hindi kapag binago ito sa bandang huli); o gawing follow-up ang isang form na "I'm New" gamit ang **Form · Submitted**.

Nagsisimula ang trigger na **Donation · Created** para sa handog na may donor at kumpletong bayad:

- Ang **Anonymous** na handog ay walang sinisimulan. Kung i-edit mo ito sa dakong huli at piliin ang donor, doon magsisimula ang trigger.
- Ang online na handog na nakabinbin pa (isang bank payment na naghihintay ma-settle) o tinanggihan ay walang sinisimulan. Sisimulan nito ang trigger kapag natapos ang bayad, kasama ang tinanggihang handog na matagumpay na sinubukang muli.
- Para sa handog na hinati sa ilang fund, ang **Fund** *is* (o *is one of*) ay tumutugma kapag may anumang fund sa handog na tumugma, ang **Fund** *is not* (o *is not one of*) ay tumutugma lamang kapag wala sa mga fund nito ang tumugma, at ang **Amount** ay inihahambing ang kabuuang halaga ng handog, hindi ang bahagi ng isang fund.

Sa ilalim ng **Only if**, magdagdag ng mga kondisyon para ang mga tumutugmang record lamang ang magsimula ng card. Ang bawat hilera ng kondisyon ay may **Field**, **Operator**, at **Value**: nag-aalok ang mga text field ng *is*, *is not*, *contains*, *is one of*, at *is not one of*; ang mga numero ay may *is*, *is not*, *greater than*, *less than*, *at least*, at *at most*; at ang mga choice field tulad ng Fund, Group, o Membership Status ay may *is*, *is not*, *is one of*, at *is not one of*, na may dropdown ng mga halaga ng simbahan mo. Piliin ang **Match ALL conditions** o **Match ANY condition** para pagpasyahan kung paano pinagsasama ang ilang hilera. Kapag walang hilera, sinasabi ng trigger na *"Runs for every matching event."*

Kapag nagdagdag ng trigger na **Donation** o **Recurring gift**, o itinuro ang isa rito sa ibang workflow, kailangan ding may permiso na tingnan ang mga donasyon, dahil ipinapakita ng bawat card kung sino ang nagbigay.

### Mga schedule trigger {#schedule-triggers}

Tumatakbo nang paulit-ulit -- piliin ang **Daily**, **Weekly**, **Monthly**, o **Yearly** sa ilalim ng **Repeats** -- batay sa isang hanay ng mga kondisyon. Gamitin ang mga ito para sa outreach na nakabatay sa oras, tulad ng *lahat ng may kaarawan ngayon* (Birth Date · Day of Month = **Today**, na ang buwan ay itinugma sa **Current Month**) o isang *buwanang* check-in. Kahit walang **Only once per person**, hindi muling magdadagdag ng parehong tao ang schedule trigger sa loob ng isang repeat period (isang araw, linggo, buwan, o taon, ayon sa dalas ng pagtakbo nito).

Ginagamit ng mga schedule condition ang parehong editor ng kondisyon gaya ng [automatic routing](#automatic-routing-conditional), kasama ang mga kondisyon sa date, giving, at personal attribute. I-save muna ang trigger; saka mag-aalok ang lugar na **Conditions** ng **Add Condition**, at ang bawat naka-save na kondisyon ay lalabas bilang chip na maaari mong alisin. Ang schedule trigger na walang kondisyon ay walang tutugmang tao, kaya laging magdagdag ng kahit isa.

Tumatakbo ang mga schedule trigger nang maaga sa bawat araw sa [time zone](../settings/church-settings.md#time-zone) ng simbahan mo, sa loob ng humigit-kumulang dalawang oras matapos ang hatinggabi. Kaya ang araw-araw na panuntunan sa kaarawan ay nagdaragdag ng tao sa mismong kaarawan nila sa lokal na kalendaryo, hindi sa araw bago nito.

### Mga setting para sa bawat trigger

- Ang **Starting step** na lalapagan ng bagong card (default ay **First step**).
- **Only once per person** -- para hindi maidagdag ang parehong tao sa workflow nang dalawang beses ng trigger. Kapag naka-on ito, nilalaktawan ang sinumang may card na sa workflow na ito. Naka-on ito para sa bawat bagong trigger maliban sa **Donation · Created**, kung saan naka-off ito para mapasalamatan ang donor sa bawat handog; i-on ito roon para sa isang beses na workflow gaya ng welcome sa unang handog.
  - **Add again after their card is closed** -- lumalabas kapag naka-on ang **Only once per person**. Lagyan ng check para payagan ang trigger na idagdag muli ang isang tao kapag nasara na ang naunang card niya sa workflow na ito. Hindi pa rin magkakaroon ng dalawang bukas na card sa workflow ang isang tao nang sabay. Gamitin ito para sa mga bagay na maaaring mangyari nang higit sa isang beses, tulad ng bumabalik na bisita o taunang proseso.
- **Active** -- i-on o i-off ang trigger nang hindi ito binubura.

:::tip
Ipares ang trigger na **Form · Submitted** sa template na **New Visitor Follow-up** para gawing awtomatikong follow-up pipeline ang form mong "Connect Card" o "I'm New."
:::

### Pamamahala ng mga trigger

Inililista ng tab na **Triggers** ang bawat trigger kasama ang event nito (o **On a schedule · Weekly**, at iba pa) at buod ng mga kondisyon nito, tulad ng *Match ALL conditions (2)*. I-click ang trigger para i-edit ito. Ang mga icon sa bawat hilera ay nagpapahintulot sa iyong:

- **Run now** -- ilapat ang trigger sa mga taong tumutugma na, sa halip na maghintay sa susunod na event. Para sa schedule trigger, agad nitong pinapatakbo ang panuntunan. Para sa **Person · Created** o **Person · Updated**, sinusuri nito ang lahat sa direktoryo mo laban sa mga kondisyon. Para sa **Group · Member Joined** o **List · Member Added**, idinadagdag nito ang kasalukuyang miyembro ng grupo o listahang nakapangalan sa kondisyong **Group** o **List** (dapat mayroon ang trigger nito). Hindi maaaring patakbuhin kapag hiniling ang ibang uri ng event. Kapag natapos ito, may mensaheng nag-uulat ng *"Applied to 12 people; 3 skipped (already in workflow)."* Nalalapat pa rin ang **Only once per person** at ang panuntunan ng repeat period.
- **Pause automation** -- itigil ang trigger nang hindi ito binubura. Kapag na-pause ito, mapupunta rin sa hold ang mga pagtakbo nitong naghihintay pa, at magpapakita ang hilera ng badge na **Paused**. Ibinabalik ng **Resume automation** ang trigger at pinapatuloy ang mga nakahold na pagtakbo.
- Binubura ng trash icon ang trigger. Ang mga card na nagawa na nito ay mananatili sa board, may label na *(deleted trigger)*.

### Kasaysayan ng Pagtakbo (Execution History)

Sa ibaba ng listahan ng trigger, itinatala ng **Execution History** ang bawat pagkakataong tumakbo ang isang trigger, kasama ang **When**, aling **Trigger**, ang **Person** na tungkol dito, isang **Status**, at kung ilang **Attempts** ang kinailangan. I-click ang **Refresh** para i-update ang listahan. Ito ang mga status:

- **Success** -- nagawa na ang card.
- **Pending** -- pumalya ang unang pagsubok at susubukan ulit ng B1; sumusunod ang mga retry humigit-kumulang 5 minuto, 30 minuto, 2 oras, 12 oras, at 24 na oras pagkatapos.
- **Failed** -- pumalya ang anim na pagsubok. I-hover ang status para makita ang huling error, saka i-click ang **Retry** kapag naayos na ang sanhi.
- **Paused** -- nasa hold ang pagtakbo dahil na-pause ang trigger nito (o ikaw ang nag-pause sa pagtakbong ito). Gamitin ang **Resume** para ipatuloy ito, **Retry** para subukan agad, o **Pause** sa nakabinbing pagtakbo para i-hold ito.

Hindi kailanman lumilikha ng pangalawang card ang muling pagtakbo para sa parehong tao: kung umiiral na ang card, mamarkahang successful ang pagtakbo at walang idadagdag.

## Mga Serving Assignment Confirmation {#serving-assignment-confirmations}

May espesyal na uri ng workflow na maaaring mag-follow up sa [serving requests](./plans.md#assigning-team-members) hanggang sa tanggapin o tanggihan ng bawat volunteer ang kahilingan. Sa halip na mga tao, bawat card sa board na ito ay sumusubaybay sa **isang assignment** -- isang tao sa isang posisyon sa isang plan. Ang dalawang tungkulin o dalawang serbisyo para sa iisang tao ay magkakahiwalay na card. Opt-in ito: walang magbabago para sa isang plan hangga't hindi ka pumipili ng confirmation workflow sa mga setting nito.

### Pag-set up nito

1. Sa pahina ng Workflows, i-click ang **Add Workflow** at piliin ang template na **Serving Assignment Confirmation**. (O magsimula ng **Blank workflow** at itakda ang **Workflow purpose** nito sa **Serving assignment confirmation**.) Ang paggawa mula sa template ay nangangailangan ng permiso sa pagpapadala ng text, dahil may kasamang text step ito.
2. Suriin ang mga hakbang. Nagsisimula ang template sa:
   - **Request and wait for response** -- nagpapadala ng serving request sa pamamagitan ng email at text, naghihintay ng 2 araw, nagpapadala ng reminder email, naghihintay ng 1 araw pa, saka awtomatikong isinusulong ang card.
   - **Call volunteer about unanswered request** -- hakbang para sa isang tao na tumawag sa volunteer, due sa loob ng 1 araw. Magtakda ng **Default assignee** sa hakbang na ito. Kung wala, mapupunta ang card sa leader ng ministry, o sa ministry team kung wala namang leader.
3. I-edit ang mga wait, mensahe, at hakbang para bagay sa simbahan mo.
4. Buksan ang [mga setting ng plan](./plans.md#plan-settings) at piliin ang workflow na ito sa ilalim ng **Confirmation workflow**.

Gumagamit ang mga workflow na ito ng aksyong **Send serving request** sa halip na **Send Email** at **Send Text**. Piliin ang **Email** o **Text message** at, opsyonal, sumulat ng **Request message**. Palaging kasama sa kahilingan ang tungkulin, plan, petsa ng serbisyo, at link para tumugon; maaari mong gamitin ang `{{planName}}`, `{{positionName}}`, at `{{serviceDate}}` sa mensahe mo. Iwanang walang laman ang mensahe para gamitin ang default na kahilingan. Nalalapat sa volunteer ang kanilang mga kagustuhan sa notification, ang pag-opt in sa text, ang texting provider mo, at ang pag-apruba ng email ng simbahan mo, at itinatala sa card ang anumang laktaw o naharang na pagsubok. Hindi available sa mga board na ito ang **Send Email**, **Send Text**, at **Add to Workflow**.

Ipinapaliwanag ng tab na **Triggers** sa isang confirmation workflow kung paano sinisimulan ang mga card sa halip na mag-alok ng mga trigger, at hindi lumalabas ang mga workflow na ito sa mga listahang **Add to Workflow** para sa mga tao.

### Paano sinisimulan at isinasara ang mga card

- Sinisimulan ang mga card kapag **nag-Notify** ka sa mga volunteer ng isang nai-publish na plan (tingnan ang [Notifying Volunteers](./plan-validation.md#notifying-volunteers)). Bawat bago at hindi pa nasagot na assignment ay nakakakuha ng isang card. Hindi nakikipag-ugnayan sa sinuman ang pag-save, pag-publish, pagkopya, o awtomatikong pagpuno sa plan, at walang ipinapadala ang mga plan na pencil-in lamang.
- Nakukuha pa rin ng mga volunteer ang karaniwang alerto sa app. Ang follow-up sa email at text ay nagmumula sa workflow.
- Kapag bata ang volunteer, makakatanggap din ng kahilingan ang mga magulang niya, at ipinapakita ng history ng card ang bawat mensaheng ipinadala sa magulang. Tingnan ang [Kapag Volunteer ang Bata](./plans.md#child-volunteers).
- Kapag **tinanggap o tinanggihan** ng volunteer, awtomatikong nagsasara ang card nila, kasama ang anumang follow-up task na naka-link dito.
- Ipinapakita ng card drawer ang posisyon, petsa ng serbisyo, at link sa plan. Sa halip na **Complete**, ang button ay nagbabasang **Record follow-up done**. Kapag ini-click ito, itinatala na may nag-follow up, pero nananatiling bukas at nakatalaga ang card (ipinapakitang **Awaiting response**) hanggang tumugon ang volunteer o lumampas ang deadline ng tugon.
- Ang deadline ng tugon ay ang dulo ng huling service time na pinaglilingkuran ng team ng posisyon. Kung walang tumutugmang oras ang plan, ang dulo ng araw ng serbisyo ang gagamitin. Kung walang sumagot pagsapit nito, magsasara ang card na may **Response deadline passed** at pupunta ang task na **Review unanswered serving request** sa kasalukuyang may-ari ng card o sa leader ng ministry para makapagpasya kung paano pupunan ang puwesto. Mananatiling **Unconfirmed** ang assignment.
- Ang pag-alis ng assignment, pagpapalit ng tao, posisyon, o petsa ng plan nito, pagbabalik ng plan sa pencil-in, o paglipat ng plan sa ibang confirmation workflow ay nagsasara sa card. Hindi na muling bubuksan ng isa pang **Notify** ang nakasarang card; magdagdag ng bagong assignment para magpadala ng panibagong kahilingan.

:::info
Para sa mga kahilingang ipinadala sa pamamagitan ng confirmation workflow, pupunta lamang ang [volunteer reminders](./plans.md#volunteer-reminders) sa mga volunteer na **nakatanggap** na, para hindi makatanggap ng mga reminder ang mga taong naghihintay pang tumugon, bukod pa sa mga follow-up ng workflow.
:::

## Aking mga Card

Hindi kailangang maghanap ng mga staff at volunteer sa bawat board para mahanap ang kanilang trabaho. Ipinapakita ng listahang **My Cards** sa pahinang **My Work** ang bawat card na nakatalaga sa kasalukuyang user sa lahat ng workflow. Para makarating doon, i-click ang **My Cards** sa itaas ng pahina ng Workflows, o buksan ang **Serving > My Work** sa Jump menu. Kapag na-click ang isang card, bubukas ang detail panel nito sa mismong pahina ng My Work, kung saan maaari mong asikasuhin o alisin ang card nang hindi umaalis sa pahina. Kung may pahintulot kang tingnan ang mga workflow, mayroon ding link na **Open workflow board** ang panel papunta sa board na kinabibilangan ng card.

## Mga Ulat

Magbukas ng workflow at i-click ang **Reports** para makita ang analytics para sa workflow na iyon:

- **Overdue** -- ang bilang ng mga card na lampas na sa due date.
- **Cards per Step** -- ilan ang kasalukuyang nasa bawat hakbang, ipinapakita bilang column chart.
- **Completed (30 days)** -- bilis ng daloy sa nakaraang 30 araw, ipinapakita bilang line chart.

Gamitin ang mga ito para matukoy ang mga bottleneck -- halimbawa, isang hakbang kung saan nagtitipon ang mga card at hindi na umuusad.

## Sino ang Puwedeng Gumawa ng Ano {#who-can-do-what}

Nagmumula ang access sa workflow sa seksyong **Tasks** ng permiso ng isang tungkulin (tingnan ang [Roles & Permissions](../settings/roles-permissions.md)), sa tatlong antas:

| Gusto mong... | Kailangan |
|---|---|
| Asikasuhin ang mga card na nakatalaga sa iyo (o sa iyong mga grupo) mula sa **My Work**, magdagdag ng note, kumpletuhin ang mga ito | Wala nang kailangan -- bawat naka-sign in na staff member ay may **My Work** |
| Buksan ang listahan ng **Workflows**, buksan ang mga board, basahin ang mga card, tingnan ang mga trigger at report | **View** na permiso sa tasks at workflows |
| I-drag at i-edit ang alinmang card, magdagdag ng card, gumamit ng bulk actions, palitan ang pangalan o burahin ang mga task | **Edit** na permiso sa tasks at workflows (cards at tasks) |
| Magdagdag, mag-edit, mag-duplicate, o magbura ng mga workflow at hakbang, mag-configure ng aksyon at routing, mamahala ng trigger, magpatakbo o mag-pause ng automation | **Admin** (manage) na permiso sa tasks at workflows |

Kung walang antas ng view, ipapakita ng pahina ng Workflows ang *"You do not have access to this section."*, at ang card na binuksan mula sa **My Work** ay walang link na **Open workflow board** o listahan ng hakbang. Ang paggawa ng **Serving Assignment Confirmation** workflow mula sa template nito ay nangangailangan din ng permiso sa pagpapadala ng text, dahil may kasamang text step ang template.

## Mga Kaugnay na Artikulo

- [Tasks](./tasks.md) -- ang mga indibidwal na action item kung saan nakabatay ang mga card ng workflow
- [Forms](../forms/index.md) -- gumawa ng mga form na maaaring magpasimula ng workflow
- [Groups](../groups/index.md) -- ang mga grupong maaaring paglagyan ng mga tao ng aksyong **Add to Group**
- [Service Plans](./plans.md) -- pumili ng confirmation workflow para sa mga serving request ng isang plan
- [Roles & Permissions](../settings/roles-permissions.md) -- kontrolin kung sino ang maaaring tumingin, mag-edit, at mamahala ng mga workflow
