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

## Pagtingin sa mga Workflow {#viewing-workflows}

Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa ng B1 Admin), palawakin ang **Serving**, at i-click ang **Workflows**. Nakalista ang iyong mga workflow sa isang table na nagpapakita ng **Category** at **Status** ng bawat isa (**Active** o **Inactive**). Kung gumagamit ka ng mga category, pinapayagan ka ng mga tab sa itaas ng listahan na i-filter ito ayon sa category. I-click ang alinmang workflow para buksan ang board nito.

## Paggawa ng Workflow {#creating-a-workflow}

1. Sa pahinang Workflows, i-click ang **Add Workflow**.
2. Pumili kung paano magsisimula:
   - **Blank workflow** -- magsimula sa wala at gawin ang sarili mong mga hakbang.
   - **From a template** -- magsimula sa handa nang hanay ng mga hakbang na maaari mong i-edit. Kabilang sa mga built-in na template ang:
     - **New Visitor Follow-up** -- Magpadala ng welcome email → Personal na tawag sa telepono → Imbitahan sa susunod na hakbang → Connected
     - **Membership Class** -- Ipahayag ang interes → Magparehistro sa klase → Dumalo sa klase → Kumpletuhin ang membership
     - **First-time Giver Thank-you** -- Magpadala ng sulat ng pasasalamat → Ibahagi ang epekto ng handog → Stewarded
     - **Serving Assignment Confirmation** -- Humiling at maghintay ng tugon → Tumawag sa volunteer tungkol sa hindi nasagot na request (tingnan ang [Serving Assignment Confirmations](#serving-assignment-confirmations))

   Maaaring tumagal ng sandali ang pagbuo ng mga hakbang ng template. Habang ginagawa ito, ang button na **Add Workflow** ay magiging **Creating...** at hindi na mai-click muli, kaya hindi ka magkakaroon ng duplicate. Kung may magkamali, ipapakita ng pahina ang *"The workflow could not be created. Please try again."*
3. Bigyan ng **Name** ang workflow.
4. Opsyonal na magtalaga ng **Category** para pagsama-samahin ang magkakaugnay na workflow. Pumili ng **+ Add Category** sa ibaba ng dropdown para gumawa ng bago agad (i-type ang **New category name** at i-click ang check mark), o i-click ang lapis sa tabi ng umiiral na category sa dropdown para palitan ang pangalan nito. Ang mga workflow na walang category ay nakalista bilang **Uncategorized**.
   Para sa blank workflow, pinipili mo rin ang **Workflow purpose** nito: **People follow-up** (ang karaniwang uri) o **Serving assignment confirmation**. Hindi na mababago ang purpose pagkatapos gawin ang workflow.
5. Iwanang **Active** ang workflow para maidagdag ang mga tao dito, o itakda sa **Inactive** para itago ito sa mga listahan ng add-to-workflow.
6. I-click ang **Save**.

:::tip
Gamitin ang button na **Duplicate** sa listahan ng Workflows para kopyahin ang umiiral na workflow -- kasama ang mga hakbang, awtomatikong aksyon, at routing nito -- bilang panimulang punto ng bago.
:::

## Pagbuo ng Board gamit ang mga Hakbang {#building-the-board-with-steps}

Ang bawat workflow board ay binubuo ng **mga hakbang**, na ipinapakita bilang mga column mula kaliwa pakanan. Buksan ang isang workflow at gamitin ang **Add Step** para gawin ang bawat yugto ng iyong proseso.

Kapag nagdagdag o nag-edit ka ng hakbang, maaari mong i-configure ang:

- **Step Name** -- ang heading ng column (halimbawa, "Welcome Call" o "Awaiting Registration").
- **Instructions** -- opsyonal na tagubilin para sa sinumang gumagawa ng card, gaya ng script sa tawag o checklist. Lumalabas ang mga ito sa itaas ng bawat card sa hakbang na ito (tingnan ang [Working the Board](#working-the-board)). Iwanang blangko kung wala. Kapag dinoble ang workflow, kinokopya ang tagubilin ng bawat hakbang.
- **Due in (days)** -- awtomatikong nagtatakda ng due date kapag pumasok ang isang card sa hakbang na ito. Ang mga card na lampas na sa due date ay mamarkahang **Overdue**.
- **Default assignee** -- ang tao o grupong awtomatikong itinatalaga sa mga bagong card sa hakbang na ito. Kapag tao ang default assignee, makakatanggap siya ng notification na may card na naitalaga sa kanya.
- **Automated actions** -- mga bagay na awtomatikong ginagawa ng sistema kapag dumating ang card (tingnan sa ibaba).
- **Routing** -- kung saan pupunta ang card kapag umalis ito sa hakbang (tingnan ang [Routing](#routing-cards-with-outcomes-and-conditions)).

I-drag ang mga column ng hakbang sa pagkakasunod-sunod na tumutugma sa iyong proseso. Tinutukoy din ng pagkakasunod-sunod ang default na landas na tatahakin ng card kapag walang ibang routing na nalalapat.

:::info
I-save muna ang bagong hakbang. Nakakabit ang mga awtomatikong aksyon at routing sa hakbang, kaya nabubuksan lamang ng editor ang mga seksyong iyon kapag umiiral na ang hakbang.
:::

## Mga Awtomatikong Aksyon {#automated-actions}

Maaaring magdala ng listahan ng **awtomatikong aksyon** ang bawat hakbang na tumatakbo nang mag-isa sa sandaling **pumasok** ang card sa hakbang -- bago pa hawakan ng sinuman. Ganito napapaalalahanan ng hakbang ang isang volunteer *at* inaasikaso ang mga nakagawiang gawain sa paligid ng follow-up.

Sa step editor, buksan ang **Automated actions**, i-click ang **Add Action**, pumili ng uri, at punan ang mga setting nito. Magdagdag ng kasing dami ng kailangan mo; tumatakbo ang mga ito **mula itaas pababa, ayon sa pagkakasunod-sunod**. I-click ang **Save** sa hakbang para sabay na mai-save ang hakbang at lahat ng aksyon nito. Ang pag-alis ng aksyon gamit ang trash icon nito ay agad na nagkakabisa.

| Aksyon | Ano ang ginagawa nito |
|---|---|
| **Wait** | Pinapahinto ang card ng ilang araw bago magpatuloy (tingnan sa ibaba). |
| **Send Email** | Nagpapadala sa tao ng email template na pipiliin mo. Maaari mong palitan ang subject line. |
| **Send Text** | Nagte-text sa tao ng mensaheng isusulat mo, sa pamamagitan ng [texting provider](../settings/church-settings.md#texting) ng iyong simbahan. |
| **Add to Group** | Idinadagdag ang tao sa isang [grupo](../groups/index.md) na pipiliin mo. |
| **Remove from Group** | Inaalis ang tao sa isang grupong pipiliin mo. |
| **Record Attendance** | Minamarkahang present ang tao sa service time ng isang grupo na kasalukuyang nagaganap (tingnan sa ibaba). |
| **Add to Workflow** | Sinisimulan ang tao sa ibang workflow -- kapaki-pakinabang para sa paglilipat sa pagitan ng mga proseso. |
| **Add Note** | Nagtatala ng tala sa kasaysayan ng card. |
| **Set Field** | Ina-update ang isang field sa record ng tao: isang built-in na field o isa sa mga [custom field](../settings/custom-fields.md) ng iyong simbahan (tingnan ang [Setting a field](#setting-a-field)). |
| **Call Webhook** | Ipinapadala ang mga detalye ng card sa isang web address (URL) na ibibigay mo, para sa pagkonekta sa ibang sistema (tingnan ang [Calling a webhook](#calling-a-webhook)). |
| **Create Task** | Gumagawa ng [task](./tasks.md) na may **Task title** at opsyonal na paglalarawang ilalagay mo, na itinalaga sa sinumang pipiliin mo. Punan ang **Task due in days** para bigyan ang task ng due date. |
| **Notify Person** | Nagpapadala sa staff member o volunteer na pipiliin mo ng email at B1 notification tungkol sa card (tingnan sa ibaba). |

Sumusunod ang table sa pagkakasunod-sunod ng listahan ng uri ng aksyon. Nagsisimula ang bagong aksyon bilang **Wait** hanggang pumili ka ng ibang uri. May bahagyang ibang listahan ang mga [workflow ng serving assignment confirmation](#serving-assignment-confirmations), kung saan ang **Send serving request** ang ipinapalit sa **Send Email**, **Send Text**, at **Add to Workflow**.

Pagkatapos matapos ang lahat ng aksyon ng isang hakbang, **nananatili ang card sa hakbang na iyon** para mahawakan ng isang tao -- maliban kung may awtomatikong route ang hakbang na nagpapalipat dito pasulong (tingnan ang [Fully automated steps](#fully-automated-steps)).

:::info
Tumatakbo lamang ang mga awtomatikong aksyon kapag dumating ang card sa karaniwang daloy -- kapag unang idinagdag ito, kapag dinala ito ng isang outcome o awtomatikong route, o pagkatapos matapos ang isang Wait. **Hindi** ito uulit kapag manu-manong idinrag ng staff ang card papunta sa hakbang o ibinalik ito, kaya hindi makakatanggap ang isang tao ng parehong email nang dalawang beses.
:::

### Pagpapadala ng email {#sending-email}

Piliin ang **Send Email**, pumili ng isa sa iyong email template, at opsyonal na mag-type ng sariling subject. Kapag pumasok ang card sa hakbang, awtomatikong natatanggap ng tao ang email na iyon. (Kung walang email address ang tao sa talaan, nilalaktawan lamang ng hakbang ang aksyong ito.) Ang [mga merge field](../settings/email-templates.md#merge-fields) sa template, gaya ng `{{firstName}}` o `{{donorNumber}}`, ay pinupunan ng sariling detalye ng tao. Kapag ang **Donation · Created** trigger ang nagsimula ng workflow, pinupunan ang mga gift field na `{{amount}}`, `{{giftDate}}`, `{{fund}}`, at `{{receipt}}` mula sa handog na iyon, kahit sa mga hakbang na tumatakbo pagkatapos ng Wait. Tingnan ang [Gift merge fields](../settings/email-templates.md#gift-merge-fields).

Kapag naipadala na ang email, itinatala ng kasaysayan ng card ang **Email sent**. Kung hindi ito maipadala -- halimbawa, dahil hindi pa naaaprubahan ang email ng iyong simbahan o naabot na ang araw-araw na limitasyon -- walang idinadagdag na entry na "Email sent".

:::info
Lalabas lamang ang mga workflow email pagkatapos maaprubahan ang iyong simbahan na magpadala ng group email, at binibilang ang mga ito sa araw-araw na limitasyon ng email ng iyong simbahan. Tingnan ang [Turning On Group Email for Your Church](../groups/group-members.md#turning-on-group-email-for-your-church). Nagbababala ang aksyong **Send Email** sa step editor kapag hindi ipapadala ang mga email na ito: *"Your church's email hasn't been approved yet..."* kung nakabinbin pa ang approval, o *"Your church's email is paused..."* kung may kamakailang bounce o naiulat na spam ang mga mensahe.
:::

### Pagtatala ng attendance {#recording-attendance}

Piliin ang **Record Attendance** at i-click ang **Pick group** para piliin ang grupong dapat itala ang attendance. Kapag tumakbo ang aksyon, minamarkahang present ang tao para sa service time ng grupong iyon na kasalukuyang nagaganap -- kapareho ng kung nag-check in siya. Kapaki-pakinabang ito sa isang trigger na nagdaragdag ng mga tao sa workflow habang dumarating sila, para mabilang sila nang walang hiwalay na check-in.

- Sinusukat ang attendance sa sandaling **nagawa** ang card, kaya hindi ito maitutulak ng isang **Wait** na mas maaga sa workflow lampas sa serbisyo.
- Tanging ang mga service time na may araw at oras ng simula ang binibilang. Kung walang service time ng grupo na nagaganap sa sandaling iyon, walang maitatala at tinatala ng kasaysayan ng card ang **No scheduled service in progress -- attendance not recorded**.
- Kapag naitala na ang attendance, ipinapakita ng kasaysayan ng card ang **Attendance recorded** kasunod ang pangalan ng grupo. Ang pag-uulit ng aksyon para sa parehong serbisyo ay hindi binibilang ang tao nang dalawang beses.

### Pag-notify sa isang tao {#notifying-a-person}

Piliin ang **Notify Person**, i-click ang **Pick person**, at opsyonal na mag-type ng **Message**. Kapag pumasok ang card sa hakbang, ang taong iyon ay makakatanggap ng email at B1 notification na may pangalan ng tao sa card, ang mga pangalan ng workflow at hakbang, ang mensahe mo, at isang link para buksan ang card. Gamitin ito para bigyan ng abiso ang isang staff member o ministry leader -- halimbawa, *"Notify the pastor when someone reaches the Membership Interview step."* Itinatala ng kasaysayan ng card ang **Notified** kasunod ang pangalan ng tao.

### Pagpapadala ng text {#sending-a-text}

Piliin ang **Send Text** at i-type ang **Text message** (hanggang 1,600 character). Kung may na-save na [text templates](../settings/email-templates.md) ang iyong simbahan, lalabas ang listahang **Start from a template** sa itaas ng kahon. Ang pagpili nito ay kinokopya ang teksto ng template sa mensahe, at maaari mo pa itong i-edit. Sariling kopya ang itinatago ng hakbang, kaya hindi nababago ng mga susunod na pagbabago sa template ang hakbang. Kapag pumasok ang card sa hakbang, natatanggap ng tao ang text na iyon sa kanyang mobile phone. Para i-personalize ang mensahe, i-click ang chip sa ibaba ng kahon ng mensahe -- **First Name**, **Last Name**, **Display Name**, **Church Name**, o **Donor Number** -- para ipasok ang `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`, o `{{donorNumber}}` sa kinaroroonan ng cursor mo. Bawat isa ay pinupunan ng detalye ng tao kapag naipadala ang text. Ang **Donor Number** ay ang numero sa talaan ng tao, at blangko kung wala siyang numero. Ipinapasok ng mga chip na **Amount**, **Gift Date**, **Fund**, at **Receipt** ang mga gift field, na napupunan lamang kapag ang **Donation · Created** trigger ang nagsimula ng workflow. Halimbawa: `Thanks {{firstName}} for your gift of {{amount}} to {{fund}}!`

- Kung walang mobile phone ang tao sa talaan, walang text na ipapadala at itinatala ng kasaysayan ng card ang **Text skipped: no mobile phone**.
- Kung nag-opt out ang tao, walang text na ipapadala at itinatala ng kasaysayan ng card ang **Text skipped: opted out**.
- Kapag naipadala na ang text, itinatala ng kasaysayan ng card ang **Text sent**. Kung pumalya ang pagpapadala -- halimbawa, dahil walang nakakonektang texting provider o nauubusan na ng texting credits ang iyong simbahan -- nilalagyan ng log ang pagkabigo sa kasaysayan ng card, at tumatakbo pa rin ang natitirang aksyon ng hakbang.

:::warning
Ipinapadala ang mga text sa pamamagitan ng sarili ng iyong simbahang [texting provider](../settings/church-settings.md#texting). Kung walang nakakonektang provider, magbababala ang action editor ng *"No texting provider is set up"* at hindi magpapadala ng text.
:::

### Pagtatakda ng field {#setting-a-field}

Piliin ang **Set Field**, pumili ng **Field**, at ilagay ang **Value** na ise-save sa tao ng card.

- **Built-in fields** ang nakalista muna, sa ilalim ng kanilang nakaimbak na pangalan: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state`, at `zip`. Ang anumang itype mo sa **Value** ay ise-save nang eksakto, kaya itugma ang baybay na ginagamit ng B1 (halimbawa *Member* o *Regular Attendee*).
- **Custom fields** ang nasa likod ng mga built-in at nakalista ayon sa pangalan. Kapag may custom fields ang iyong simbahan, hahatiin ang listahan sa ilalim ng mga heading na **Person fields** at **Custom fields**. Tumutugma ang **Value** input sa uri ng field: listahan ng mga opsyon para sa Multiple Choice, **Yes** o **No** para sa Yes/No, date picker para sa Date, number box para sa Whole Number at Decimal, at text box para sa Textbox.

Ang paglipat papunta o mula sa custom field ay binubura ang halaga, dahil ang halaga ng custom field ay akma lamang sa sarili nitong uri. Kapag tumakbo ang aksyon, itinatala ng kasaysayan ng card ang **Set** kasunod ang field: ang pangalan ng custom field, o ang nakaimbak na pangalan ng built-in na field.

Kung nabura ang isang custom field habang ginagamit pa ito ng isang aksyon, ipapakita ng step editor ang *This custom field no longer exists, so nothing will be set. Pick another field.* Hangga't hindi ka pumipili ng ibang field, pumapalya ang aksyon sa bawat pagtakbo. Nilalagyan ng log ang pagkabigo sa kasaysayan ng card at tumatakbo pa rin ang natitirang aksyon ng hakbang.

### Pagtawag sa webhook {#calling-a-webhook}

Piliin ang **Call Webhook** at i-paste ang address ng ibang sistema sa **Webhook URL (https)**. Kapag pumasok ang card sa hakbang, nagpapadala ang B1 ng isang HTTP `POST` sa address na iyon, na may header na `Content-Type: application/json` at ganitong JSON body:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

Tinutukoy ng `cardId`, `workflowId`, at `stepId` ang card at ang hakbang na kinaroroonan nito. Ang `personId` at `personName` ay ang id at pangalan ng taong tungkol sa card. (Sa bihirang card na tungkol sa iba, gaya ng grupo sa **Group · Created** trigger, hawak nila ang id at pangalan ng record na iyon.) Ang limang field na ito ang lahat ng ipinapadala ng B1.

:::warning
**Hindi naka-sign** ang request na ito. Walang signature header at walang shared secret, kaya hindi mapapatunayan ng sistemang tumatanggap na galing sa B1 ang tawag. Kung kailangan mo ng naka-sign na delivery na sinusubukang muli kapag pumalya, gumawa ng webhook sa ilalim ng **Settings → Developer → Webhooks** sa halip. Tingnan ang [Developer Settings](../integrations/developer-settings.md#webhooks). Ang mga webhook na iyon ay tumatakbo kapag nagbago ang mga record sa B1 (may idinagdag na tao, may naisumiteng form, at iba pa), hindi kapag pumasok ang card sa isang hakbang.
:::

- Dapat magsimula sa `https` ang address at maabot mula sa public internet. Hindi tatawagan ng B1 ang `localhost`, mga hostname na nagtatapos sa `.local` o `.internal`, o anumang address na nagre-resolve sa private, loopback, link-local, o cloud-metadata na IP. Nilalaktawan ang address na pumapalya sa pagsusuring ito: walang ipinapadala at walang idinadagdag sa kasaysayan ng card.
- Ipinapadala ng B1 ang request nang isang beses at naghihintay nang hanggang 10 segundo para makumpleto ito. Hindi ito sumusunod sa mga redirect at hindi nagre-retry.
- Kapag natapos ang request, itinatala ng kasaysayan ng card ang **Webhook sent**, anuman ang status code na isinagot ng ibang sistema. Kung hindi makumpleto ang request (halimbawa, pumalya o nag-timeout ang koneksyon), nilalagyan ng log ang pagkabigo sa kasaysayan ng card at tumatakbo pa rin ang natitirang aksyon ng hakbang.

### Paghihintay ng ilang araw (drip sequence) {#waiting-a-few-days-drip-sequences}

Pinapahinto ng aksyong **Wait** ang card sa bilang ng araw na itinakda mo. Habang naghihintay, ipinapakita ng card ang **Snoozed**. Sinusuri ng B1 ang mga natapos nang wait kada 30 minuto, kaya bumabalik ang card sa loob ng halos kalahating oras pagkatapos matapos ang wait nito. Kapag tapos na ang wait:

1. Tumatakbo ang alinmang **natitirang aksyon sa parehong hakbang** -- kaya maaari kang gumawa ng drip gaya ng **Send email → Wait 3 days → Send a reminder email**.
2. Pagkatapos, kung may awtomatikong route ang hakbang, lilipat pasulong ang card; kung wala, mananatili ito sa hakbang para kunin ng isang tao.

:::tip
Ang **Wait** sa pinakasimula ng isang hakbang ay simpleng paraan para "pigilan" ang card bago ito lumitaw sa isang volunteer -- halimbawa, *Wait 7 days, then a coach reaches out*.
:::

## Pagdaragdag ng mga Tao bilang Card {#adding-people-as-cards}

May ilang paraan para ilagay ang mga tao sa isang board:

- **Mula sa board** -- I-click ang **Add Card** sa ilalim ng column ng isang hakbang at pumili ng tao. Nagsisimula ang paghahanap ng tao habang nagta-type ka. Kung walang tumutugma at maaari kang mag-edit ng mga tao, magpapakita ang paghahanap ng **No records found** na may link na **Add New Person**, para maigawa mo ang tao at maidagdag ang card niya sa isang hakbang. Maaari ka ring pumili ng grupo, at bawat miyembro ng grupong iyon ay idinadagdag bilang card.
- **Mula sa record ng tao** -- Gamitin ang **Add to Workflow** sa pahina ng isang tao para ilagay siya sa isang workflow.
- **Mula sa paghahanap ng People** -- Pumili ng maraming tao at gamitin ang bulk na aksyong **Add to Workflow** para idagdag silang lahat nang sabay-sabay.
- **Awtomatiko sa pamamagitan ng trigger** -- Magdagdag ng mga tao kapag may nangyari, gaya ng pagsusumite ng form o unang handog (tingnan ang [Triggers](#triggers) sa ibaba).

Ang pagdaragdag ng isang tao nang manu-mano, o sa pamamagitan ng aksyong **Add to Workflow** ng hakbang, ay hindi kailanman nagbibigay sa kanya ng pangalawang bukas na card sa parehong workflow. Nilalaktawan siya kung may bukas na siyang card (sa bulk na pagdaragdag, ang mga walang card lamang ang bibigyan ng bagong card). Kapag nasara na ang card niya, maaari mo siyang idagdag muli. Ang mga trigger ay sumusunod sa sarili nilang setting na **Only once per person** sa halip.

## Pagtatrabaho sa Board {#working-the-board}

Buksan ang isang workflow para makita ang board nito. Ipinapakita ng bawat card ang pangalan ng tao, kung kanino ito naitalaga, at isang due-date o status chip (**Overdue** o **Snoozed**). Nagpapakita rin ang bawat column ng hakbang ng maliliit na badge para sa mga awtomatikong aksyong tumatakbo rito at mga anotasyon para sa routing nito, na nagbibigay sa iyo ng mabilisang mapa kung paano dumadaloy ang mga card. Sa loob ng bawat column, ang card na pinakahuling pumasok sa hakbang ay nasa itaas.

Kapag may mga card na ang board, dalawang menu sa itaas nito ang nagbabago sa nakikita mo:

- Ang sort menu -- **Newest first** (ang default), **Oldest first**, **First name**, o **Last name**. Nalalapat ang pagkakasunod-sunod sa bawat column.
- Ang assignee filter -- **All cards** (ang default), **My cards** (mga card na naitalaga sa iyo), **Unassigned**, o isang tao o grupong may card sa board na ito. Kapag binago ang filter na ito, nabubura ang mga card na napili mo.

- **Ilipat ang card** -- I-drag ang card mula sa isang column papunta sa susunod habang umuusad ang tao.
- **Buksan ang card** -- I-double-click ang card (o i-click ito) para buksan ang detail drawer nito, kung saan maaari mong baguhin ang hakbang, muling italaga ito, magdagdag ng tala, at suriin ang mga nangyari na.

Kung may [tagubilin](#building-the-board-with-steps) ang hakbang ng card, lalabas ang mga ito sa isang may kulay na kahon sa itaas ng drawer, para makita ng sinumang may card kung ano ang gagawin sa hakbang na ito. Ang card na idinagdag ng isang [trigger](#triggers) ay nagpapakita rin ng **Added by trigger:** kasunod ang pangalan ng trigger.

Mula sa card drawer, maaari mong:

- **Italaga** ang card sa ibang tao o grupo. Makakatanggap ng notification ang bagong itinalaga, maliban kung sa sarili mo itinalaga ang card.
- **I-snooze** ang card nang 1 araw, 3 araw, o 1 linggo para pansamantalang itago ang due date nito, o piliin ang **Pick a date…** at pumili ng araw sa **Snooze until** window (bukas o mas huli pa), pagkatapos i-click ang **Snooze**. Gigising ang card sa simula ng araw na iyon.
- **Send Back** sa nakaraang hakbang o **Skip** sa susunod na hakbang.
- **Pin assignment** -- panatilihin ang parehong may-ari sa card kahit lumipat ito sa pagitan ng mga hakbang. Bilang default, kapag inilipat ang card sa bagong hakbang, muling itinatalaga ito sa default assignee ng hakbang na iyon; pinapanatili ng pin ang kasalukuyang tao bilang responsable sa buong proseso.
- **Complete** ang card para tapusin ito, o piliin ang button na **Outcome** kung may naka-configure na outcome ang hakbang (tingnan ang [Routing](#routing-cards-with-outcomes-and-conditions)).
- **Remove card** -- alisin ang card sa board nang hindi ito tinatapos, halimbawa kapag may naidagdag na tao nang hindi sinasadya. Pagkatapos mong kumpirmahin, isasara ang card at aalisin sa listahan ng lahat. Walang outcome, route, o aksyon ng hakbang na tatakbo, at itinatago ang kasaysayan nito kasama ang entry na **Removed**. Para sa [serving assignment confirmation](#serving-assignment-confirmations) card, ang pag-alis nito ay nagsasara rin ng request sa parehong paraan.
- **Mag-add ng notes** at suriin ang **Activity** ng card -- isang log ng mga awtomatikong aksyong tumakbo na (mga email na naipadala, wait, at iba pa), kasama ang petsa at oras ng bawat isa.

Para sa card tungkol sa isang tao, ipinapakita rin ng drawer ang mobile phone at email ng taong iyon bilang mga link na maaari mong i-tap para tumawag o mag-email, at link na **View profile** kung may permiso kang tingnan ang people. Nakikita ng taong naitalaga sa card ang telepono at email kahit walang access sa People. Kung maaari mong i-edit ang mga miyembro ng grupo, ang pag-click sa email address ay nagbubukas ng **Email** window, kung saan maaari kang mag-load ng naka-save na template at magpadala mula sa B1 (tingnan ang [Emailing a Person](../people/adding-people.md#emailing-a-person)); kung hindi, bubuksan nito ang sarili mong email app.

Nasa card ang mga tala na nai-save. Ang sinumang makakabukas ng card -- kasama ang tao o grupong naitalaga dito -- ay makakabasa ng mga tala at makakapagdagdag ng sarili nila. Hindi nakikita ng mga hindi makakabukas ng card ang mga tala nito.

### Bulk actions

Piliin ang mga checkbox ng maraming card para sabay na kumilos sa mga ito. Para pumili ng bawat card sa isang hakbang nang sabay-sabay, lagyan ng check ang kahong **Select all** sa header ng column ng hakbang; lagyan ulit ng check para alisin ang pagpili. Lumilitaw ang isang toolbar na nagpapahintulot sa iyong **Complete**, **Snooze** (kasama ang **Pick a date…**), **Assign** (muling italaga), o **Move to…** ang ibang hakbang para sa lahat ng napiling card nang sabay-sabay.

## Pagruruta ng mga Card gamit ang Outcome at Kondisyon {#routing-cards-with-outcomes-and-conditions}

Kinokontrol ng routing kung saan pupunta ang card kapag umalis ito sa isang hakbang. Buksan ang editor ng hakbang para i-configure ang dalawang uri ng routing.

### Mga outcome button

Ang mga outcome ay mga button na lumalabas sa card drawer kapag tinatapos mo ang isang card sa hakbang na iyon. Sa halip na iisang button na **Complete**, maaari kang mag-alok ng mga pagpipilian gaya ng "Joined a Group" o "Not Interested." Ang bawat outcome ay maaaring:

- Ipadala ang card sa **ibang hakbang** sa workflow na ito,
- **Ilipat ang card** sa ibang workflow nang buo, o
- **Isara** ang card.

Sa ganitong paraan, ang isang desisyon ay maaaring maghati sa tao sa iba't ibang landas.

### Awtomatikong routing (may kondisyon) {#automatic-routing-conditional}

Inililipat ng mga awtomatikong route ang card pasulong **sa sandaling pumasok ito sa isang hakbang** (at pagkatapos matapos ang mga awtomatikong aksyon nito), nang walang nagki-click, kung tumutugma ang tao sa isang hanay ng mga kondisyon. Magdagdag ng route, piliin ang target na hakbang, at tukuyin ang isa o higit pang **kondisyon** (halimbawa, campus, edad, o membership status ng tao). Maaaring itugma nang eksakto ang mga text field, o gamit ang **contains**, **starts with**, o **ends with**. Ang route na walang kondisyon ay tumutugma sa lahat.

Maaaring ihambing ng mga date condition (Today's Date, Birth Date, o Anniversary) ang buong petsa o bahagi lamang nito -- ang araw ng linggo, ang **Day of Month**, ang **Month**, o ang bilang ng mga taong lumipas. Para sa Birth Date o Anniversary ng tao, nag-aalok ang **Day of Month** ng kaugnay na opsyong **Today**, kaya ang kondisyong gaya ng *Birth Date · Day of Month = Today* ay tumutugma sa mga taong ang kaarawan ay tumatapat sa araw ng buwan ngayon. Nag-aalok ang **Month** ng **Previous Month**, **Current Month**, at **Next Month**. Kinakalkula ang mga kaugnay na halagang ito gamit ang time zone ng iyong simbahan, kaya tumutugma sila sa araw ng kalendaryo ng iyong simbahan at hindi sa oras ng server.

Ang grupong **Giving** ng mga kondisyon ay may **Lapsed regular giver**, na naghahanap ng mga taong dating regular na nagbibigay at saka huminto. Magtakda ng tatlong numero: *Gave in at least* **3** *of the last* **12** *weeks, then nothing in the last* **3** *weeks* (iyon ang mga default). Binibilang pabalik mula ngayon ang mga linggo sa time zone ng iyong simbahan, at hindi binibilang ang handog na na-refund. Pinakakapaki-pakinabang ito sa [schedule trigger](#schedule-triggers) -- halimbawa, isang lingguhang panuntunan na nagdaragdag ng mga lapsed giver sa isang pastoral care follow-up board. Tinitingnan lamang ng kondisyong ito ang mga petsa ng handog, hindi ang mga halaga, at hindi kailanman nagpapakita ng halaga ang mga card at alerto. Dahil inilalantad nito kung sino ang tumigil sa pagbibigay, ang mga taong nakakakita ng donasyon lamang ang nakakakita ng opsyong ito at nakakapagdagdag, nakakapagpalit, o nakakapag-alis nito.

Kung hindi matingnan ang mga kondisyon ng isang route dahil sa anumang dahilan, ituturing na hindi tumutugma ang route na iyon. Mananatili ang card sa hakbang (o susunod sa ibang route na tumutugma) sa halip na ma-stuck.

:::info
Sa board, nagpapakita ang bawat column ng hakbang ng maliliit na anotasyon na naglalarawan sa routing nito -- halimbawa, label ng outcome o "if matches" kasunod ng arrow papunta sa target na hakbang o workflow.
:::

## Ganap na Awtomatikong Hakbang {#fully-automated-steps}

Maaari mong gawing tatakbo nang mag-isa ang isang hakbang, nang walang taong humahawak dito. Bigyan ang hakbang ng mga **awtomatikong aksyon** nito at magdagdag ng **awtomatikong route** (na walang kondisyon) na tumuturo sa susunod na hakbang. Kapag pumasok ang card, tatakbo ang mga aksyon, at agad itong itutulak ng route pasulong -- dumadaan lamang ang card nang diretso.

:::tip
Pagsamahin ito sa **Wait**: *Send welcome email → Wait 3 days → automatically advance to the "Personal call" step.* Ang email at ang timing ay inaasikaso para sa iyo, at makikita lamang ng volunteer ang card kapag oras na para sa personal na pakikipag-ugnayan.
:::

## Mga Trigger {#triggers}

Dinadagdag ng mga trigger ang mga tao sa isang workflow nang awtomatiko kapag may nangyari, kaya hindi mo na kailangang magdagdag ng card nang manu-mano. Sa isang workflow board, i-click ang tab na **Triggers**, pagkatapos ang **Add Trigger**. Bigyan ang trigger ng **Name** (lalabas ito sa bawat card na nilikha nito bilang **Added by trigger:**), pagkatapos pumili ng isa sa dalawang uri gamit ang toggle sa itaas -- **When something happens** o **On a schedule**. Hindi na mababago ang uri kapag na-save na ang trigger. Ang pagdaragdag, pag-edit, pag-pause, at pagbura ng mga trigger ay nangangailangan ng permiso sa pamamahala ng workflow (tingnan ang [Who Can Do What](#who-can-do-what)).

### Mga event trigger

Tumatakbo agad kapag nagbago ang isang record sa B1. Sa ilalim ng **When this happens**, piliin ang event:

| Event | Tungkol sa card | Mga field na maaari mong itugma |
|---|---|---|
| **Person · Created** / **Person · Updated** | ang tao | **Membership Status**, **Gender**, **Marital Status** |
| **Donation · Created** | ang donor | **Amount**, **Method**, **First-Time Donor** (Yes/No), **Donor Membership Status**, **Fund** |
| **Recurring gift · Created** | ang donor | **Amount**, **Fund**, **Frequency** (**Weekly**, **Every 2 Weeks**, **Monthly**, **Quarterly**, **Annually**) |
| **Group · Member Joined** / **Group · Member Left** / **Group · Join Requested** | ang miyembro | **Group**, **Group Name** |
| **Group · Created** | ang grupo | **Group Name**, **Category** |
| **Form · Submitted** | ang taong tungkol sa form, o kung wala, ang naka-sign in na taong nagsumite nito. Ang submission na hindi konektado sa sinuman ay nagkakaroon ng card na pinangalanan ayon sa nagsumite o sa form | **Form**, **Submitter Membership Status** |
| **Check-In · Recorded** | ang taong nag-check in | **Group**, **Membership Status** |
| **Event · Registration Created** / **Event · Registration Cancelled** | ang nagparehistro | **Event**, **Registrant Membership Status** |
| **List · Member Added** / **List · Member Removed** | ang tao | **List**, **List Name** |

Ilang halimbawa: idagdag ang sinumang nagiging *Visitor* o *Guest* ang status (ang status na ibinibigay sa mga nagpaparehistro sa sarili) gamit ang **Person · Updated**; idagdag ang unang beses o malaking handog sa workflow ng pasasalamat gamit ang **Donation · Created**; pasalamatan ang donor na nangakong magbigay nang regular gamit ang **Recurring gift · Created** (tumatakbo ito nang isang beses, kapag unang na-set up ang paulit-ulit na handog, hindi kapag binago ito sa bandang huli); o gawing follow-up ang form na "I'm New" gamit ang **Form · Submitted**.

Sa ilalim ng **Only if**, magdagdag ng mga kondisyon para ang mga tumutugmang record lamang ang magsimula ng card. Ang bawat row ng kondisyon ay may **Field**, **Operator**, at **Value**: ang mga text field ay may *is*, *is not*, *contains*, *is one of*, at *is not one of*; ang mga numero ay may *is*, *is not*, *greater than*, *less than*, *at least*, at *at most*; at ang mga choice field gaya ng Fund, Group, o Membership Status ay may *is*, *is not*, *is one of*, at *is not one of* na may dropdown ng mga halaga ng iyong simbahan. Piliin ang **Match ALL conditions** o **Match ANY condition** para magpasya kung paano pinagsasama ang maraming row. Kapag walang row, sinasabi ng trigger na *"Runs for every matching event."*

### Mga schedule trigger {#schedule-triggers}

Tumatakbo nang paulit-ulit -- pumili ng **Daily**, **Weekly**, **Monthly**, o **Yearly** sa ilalim ng **Repeats** -- batay sa isang hanay ng mga kondisyon. Gamitin ang mga ito para sa outreach na nakabatay sa oras, gaya ng *lahat ng may kaarawan ngayon* (Birth Date · Day of Month = **Today**, na may buwang itinutugma sa **Current Month**) o isang *buwanang* check-in. Kahit walang **Only once per person**, hindi idadagdag muli ng schedule trigger ang parehong tao sa loob ng isang repeat period (isang araw, linggo, buwan, o taon, ayon sa dalas ng pagtakbo nito).

Gumagamit ang mga schedule condition ng parehong editor ng kondisyon gaya ng [awtomatikong routing](#automatic-routing-conditional), kasama ang mga date, giving, at personal-attribute na kondisyon. I-save muna ang trigger; saka mag-aalok ang area na **Conditions** ng **Add Condition**, at bawat na-save na kondisyon ay lalabas bilang chip na maaari mong alisin. Ang schedule trigger na walang kondisyon ay walang tutugma sa sinuman, kaya laging magdagdag ng kahit isa.

Tumatakbo ang mga schedule trigger nang maaga sa bawat araw sa [time zone](../settings/church-settings.md#time-zone) ng iyong simbahan, sa loob ng humigit-kumulang dalawang oras pagkatapos ng hatinggabi. Kaya ang araw-araw na panuntunan sa kaarawan ay nagdaragdag ng mga tao sa mismong kaarawan nila sa lokal mong kalendaryo, hindi sa araw bago nito.

### Mga setting para sa bawat trigger

- Ang **Starting step** na pagla-landingan ng bagong card (default ang **First step**).
- **Only once per person** -- para hindi maidagdag sa workflow nang dalawang beses ang parehong tao ng trigger. Kapag nakabukas ito (ang default), nilalaktawan ang sinumang may card na sa workflow na ito.
  - **Add again after their card is closed** -- lumilitaw kapag nakabukas ang **Only once per person**. Lagyan ng check para payagan ang trigger na idagdag muli ang isang tao kapag nasara na ang naunang card niya sa workflow na ito. Hindi pa rin kailanman magkakaroon ng dalawang bukas na card ang isang tao sa workflow nang sabay. Gamitin ito para sa mga bagay na maaaring mangyari nang higit sa isang beses, gaya ng bumabalik na bisita o taunang proseso.
- **Active** -- i-on o i-off ang trigger nang hindi ito binubura.

:::tip
Ipares ang trigger na **Form · Submitted** sa template na **New Visitor Follow-up** para gawing awtomatikong follow-up pipeline ang iyong form na "Connect Card" o "I'm New".
:::

### Pamamahala ng mga trigger

Inililista ng tab na **Triggers** ang bawat trigger kasama ang event nito (o **On a schedule · Weekly**, at iba pa) at buod ng mga kondisyon nito, gaya ng *Match ALL conditions (2)*. I-click ang trigger para i-edit ito. Ang mga icon sa bawat row ay nagpapahintulot sa iyo na:

- **Run now** -- ilapat ang trigger sa mga taong tumutugma na, sa halip na maghintay sa susunod na event. Para sa schedule trigger, agad nitong pinapatakbo ang panuntunan. Para sa **Person · Created** o **Person · Updated**, sinusuri nito ang lahat ng nasa directory mo laban sa mga kondisyon. Para sa **Group · Member Joined** o **List · Member Added**, idinadagdag nito ang kasalukuyang miyembro ng grupo o listahang nakapangalan sa kondisyong **Group** o **List** (dapat may isa ang trigger). Hindi maaaring patakbuhin kapag hiningi ang iba pang uri ng event. Kapag natapos ito, may mensaheng nag-uulat ng *"Applied to 12 people; 3 skipped (already in workflow)."* Nalalapat pa rin ang **Only once per person** at ang panuntunan ng repeat period.
- **Pause automation** -- ihinto ang trigger nang hindi ito binubura. Kasama sa pag-pause ang mga takbo nitong naghihintay pa at naka-hold, at lalabas ang badge na **Paused** sa row. Ibinabalik ng **Resume automation** ang trigger at pinapatuloy ang mga naka-hold na takbo.
- Binubura ng icon ng basurahan ang trigger. Ang mga card na nagawa na nito ay mananatili sa board, may label na *(deleted trigger)*.

### Kasaysayan ng Pagpapatakbo {#execution-history}

Sa ibaba ng listahan ng trigger, itinatala ng **Execution History** ang bawat pagkakataong nag-fire ang isang trigger, kasama ang **When**, aling **Trigger**, ang **Person** na tungkol dito, isang **Status**, at kung ilang **Attempts** ang kinailangan. I-click ang **Refresh** para i-update ang listahan. Ito ang mga status:

- **Success** -- nagawa ang card.
- **Pending** -- pumalya ang unang pagsubok at susubukang muli ng B1; sumusunod ang mga retry nang humigit-kumulang 5 minuto, 30 minuto, 2 oras, 12 oras, at 24 na oras pagkatapos.
- **Failed** -- pumalya ang anim na pagsubok. I-hover ang status para makita ang huling error, pagkatapos i-click ang **Retry** kapag naayos na ang sanhi.
- **Paused** -- naka-hold ang takbo dahil na-pause ang trigger nito (o ikaw ang nag-pause ng takbong ito). Gamitin ang **Resume** para ipagpatuloy ito, **Retry** para subukan agad, o **Pause** sa pending na takbo para ito i-hold.

Hindi kailanman gumagawa ng pangalawang card para sa parehong tao ang muling pagtakbo: kung umiiral na ang card, mamarkahang successful ang takbo at walang idinadagdag.

## Mga Serving Assignment Confirmation {#serving-assignment-confirmations}

Isang espesyal na uri ng workflow ang maaaring mag-follow up sa [mga serving request](./plans.md#assigning-team-members) hanggang tanggapin o tanggihan ng bawat volunteer. Sa halip na mga tao, bawat card sa board na ito ay sumusubaybay sa **isang assignment** -- isang tao sa isang posisyon sa isang plan. Ang dalawang role o dalawang serbisyo para sa iisang tao ay magkahiwalay na card. Opt-in ito: walang magbabago para sa isang plan hangga't hindi ka pumipili ng confirmation workflow sa mga setting nito.

### Pag-set up nito

1. Sa pahinang Workflows, i-click ang **Add Workflow** at piliin ang template na **Serving Assignment Confirmation**. (O magsimula sa **Blank workflow** at itakda ang **Workflow purpose** nito sa **Serving assignment confirmation**.) Ang paggawa mula sa template ay nangangailangan ng permiso na magpadala ng text, dahil may kasama itong text step.
2. Suriin ang mga hakbang. Nagsisimula ang template sa:
   - **Request and wait for response** -- nagpapadala ng serving request sa pamamagitan ng email at text, naghihintay ng 2 araw, nagpapadala ng reminder email, naghihintay ng 1 araw pa, pagkatapos awtomatikong ililipat ang card pasulong.
   - **Call volunteer about unanswered request** -- hakbang para sa isang tao na tumawag sa volunteer, due in 1 day. Magtakda ng **Default assignee** sa hakbang na ito. Kung wala itong nakatakda, mapupunta ang card sa leader ng ministry, o sa ministry team kung wala namang leader.
3. I-edit ang mga wait, mensahe, at hakbang para bagay sa iyong simbahan.
4. Buksan ang [plan settings](./plans.md#plan-settings) at piliin ang workflow na ito sa ilalim ng **Confirmation workflow**.

Ginagamit ng mga workflow na ito ang aksyong **Send serving request** sa halip na **Send Email** at **Send Text**. Piliin ang **Email** o **Text message** at, opsyonal, sumulat ng **Request message**. Palaging kasama sa request ang role, plan, petsa ng serbisyo, at link para tumugon; maaari mong gamitin ang `{{planName}}`, `{{positionName}}`, at `{{serviceDate}}` sa iyong mensahe. Iwanang blangko ang mensahe para gamitin ang default na request. Nalalapat ang mga notification preference ng mga volunteer, ang text opt-in, ang texting provider mo, at ang email approval ng iyong simbahan, at anumang nilaktawan o hinarang na pagsubok ay itinatala sa card. Hindi available sa mga board na ito ang **Send Email**, **Send Text**, at **Add to Workflow**.

Ipinapaliwanag ng tab na **Triggers** ng isang confirmation workflow kung paano sinisimulan ang mga card sa halip na mag-alok ng mga trigger, at hindi lumilitaw ang mga workflow na ito sa mga listahang **Add to Workflow** para sa mga tao.

### Paano sinisimulan at sinasara ang mga card

- Nagsisimula ang mga card kapag **in-Notify** mo ang mga volunteer sa isang nai-publish na plan (tingnan ang [Notifying Volunteers](./plan-validation.md#notifying-volunteers)). Bawat bago at hindi pa nasasagot na assignment ay nakakakuha ng isang card. Ang pag-save, pag-publish, pagkopya, o pag-auto-fill ng plan ay hindi nakikipag-ugnayan sa sinuman nang mag-isa, at walang ipinapadala ang mga plan na naka-penciled in.
- Nakakatanggap pa rin ang mga volunteer ng karaniwang in-app alert. Ang follow-up sa email at text ay nagmumula sa workflow.
- Kapag **tinanggap o tinanggihan** ng volunteer, awtomatikong nagsasara ang card niya, kasama ang anumang follow-up task na naka-link dito.
- Ipinapakita ng card drawer ang posisyon, petsa ng serbisyo, at link sa plan. Sa halip na **Complete**, ang button ay nagbabasang **Record follow-up done**. Kapag ito ang na-click, itinatala nitong may nag-follow up, pero nananatiling bukas at naitalaga ang card (ipinapakitang **Awaiting response**) hanggang tumugon ang volunteer o lumampas ang response deadline.
- Ang response deadline ay ang dulo ng huling service time na pinaglilingkuran ng team ng posisyon. Kung walang tumutugmang oras ang plan, ito ang dulo ng araw ng serbisyo. Kung wala pa ring sumagot pagsapit nito, magsasara ang card na may **Response deadline passed** at may task na **Review unanswered serving request** na mapupunta sa kasalukuyang may-ari ng card o sa leader ng ministry para may magpasya kung paano pupunuan ang puwesto. Mananatiling **Unconfirmed** ang assignment.
- Ang pag-alis ng assignment, pagpalit ng tao, posisyon, o petsa ng plan nito, pagbalik ng plan sa penciled in, o paglipat ng plan sa ibang confirmation workflow ay nagsasara ng card. Hindi na muling bubuksan ng ibang **Notify** ang nakasarang card; magdagdag ng bagong assignment para magpadala ng bagong request.

:::info
Para sa mga request na ipinadala sa pamamagitan ng confirmation workflow, ang [mga paalala sa volunteer](./plans.md#volunteer-reminders) ay napupunta lamang sa mga volunteer na **nag-accept** na, para hindi makatanggap ng paalala ang mga taong naghihintay pa ng tugon bukod sa mga follow-up ng workflow.
:::

## Aking mga Card {#my-cards}

Hindi na kailangang halughugin ng mga volunteer at staff ang bawat board para mahanap ang kanilang trabaho. Ipinapakita ng listahang **My Cards** sa pahinang **My Work** ang bawat card na nakatalaga sa kasalukuyang user sa lahat ng workflow. Para makarating doon, i-click ang **My Cards** sa itaas ng pahinang Workflows, o buksan ang **Serving > My Work** sa Jump menu. Ang pag-click sa card ay bumubukas ng detail panel nito mismo sa pahinang My Work, kung saan maaari mong gawin ang card o alisin ito nang hindi umaalis sa pahina. Kung maaari mong tingnan ang mga workflow, mayroon ding link na **Open workflow board** ang panel papunta sa board na kinabibilangan ng card.

## Mga Report {#reports}

Buksan ang isang workflow at i-click ang **Reports** para makita ang analytics ng workflow na iyon:

- **Overdue** -- ang bilang ng mga card na lampas na sa due date.
- **Cards per Step** -- ilang card ang kasalukuyang nasa bawat hakbang, ipinapakita bilang column chart.
- **Completed (30 days)** -- throughput sa nakaraang 30 araw, ipinapakita bilang line chart.

Gamitin ang mga ito para matukoy ang mga bottleneck -- halimbawa, isang hakbang kung saan nagtatambak ang mga card at hindi na umuusad.

## Sino ang Maaaring Gumawa ng Ano {#who-can-do-what}

Nagmumula ang access sa workflow sa seksyong **Tasks** ng permiso ng isang role (tingnan ang [Roles & Permissions](../settings/roles-permissions.md)), sa tatlong antas:

| Gusto mong... | Kailangan |
|---|---|
| Gawin ang mga card na naitalaga sa iyo (o sa iyong mga grupo) mula sa **My Work**, magdagdag ng notes, tapusin ang mga ito | Wala nang kailangan -- bawat naka-sign in na staff member ay may **My Work** |
| Buksan ang listahang **Workflows**, buksan ang mga board, basahin ang mga card, tingnan ang mga trigger at report | **View** na tasks at workflows |
| I-drag at i-edit ang alinmang card, magdagdag ng card, gumamit ng bulk action, palitan ang pangalan o burahin ang mga task | **Edit** na tasks at workflows (cards at tasks) |
| Magdagdag, mag-edit, mag-duplicate, o magbura ng mga workflow at hakbang, mag-configure ng mga aksyon at routing, mamahala ng mga trigger, magpatakbo o mag-pause ng automation | **Admin** (manage) na tasks at workflows |

Kung walang view tier, ipinapakita ng pahinang Workflows ang *"You do not have access to this section."*, at ang card na binuksan mula sa **My Work** ay walang link na **Open workflow board** o listahan ng hakbang. Ang paggawa ng **Serving Assignment Confirmation** workflow mula sa template nito ay nangangailangan din ng permiso na magpadala ng text, dahil may text step ang template.

## Mga Kaugnay na Artikulo

- [Tasks](./tasks.md) -- ang mga indibidwal na action item na pinagbabatayan ng mga card ng workflow
- [Forms](../forms/index.md) -- gumawa ng mga form na maaaring mag-trigger ng mga workflow
- [Groups](../groups/index.md) -- ang mga grupong maaaring paglagyan ng mga tao ng aksyong **Add to Group**
- [Service Plans](./plans.md) -- pumili ng confirmation workflow para sa mga serving request ng isang plan
- [Roles & Permissions](../settings/roles-permissions.md) -- kontrolin kung sino ang maaaring tumingin, mag-edit, at mamahala ng mga workflow
