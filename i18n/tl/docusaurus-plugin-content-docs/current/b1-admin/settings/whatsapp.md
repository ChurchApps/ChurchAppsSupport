---
title: "Texting sa WhatsApp"
description: "Magpadala ng B1 text sa WhatsApp: ikonekta ang sarili mong numero ng simbahan, ipa-aprubahan sa Meta ang mga template ng mensahe, at alamin kung paano naiiba ang pagpapadala kumpara sa SMS."
---

# Texting sa WhatsApp

<div class="article-intro">

Kung gumagamit ng WhatsApp ang mga miyembro mo sa halip na SMS, maaari mong piliin ang WhatsApp bilang texting provider ng simbahan mo. Ang mga group at indibidwal na text, paalala, serving request, workflow text, at mensahe ng check-in ay ipapadala mula sa sarili mong numero ng WhatsApp ng simbahan. Bahagi ng setup ang nangyayari sa B1 Admin at bahagi sa website ng Meta, ang kompanyang nagmamay-ari ng WhatsApp.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- Isang numero ng telepono para sa simbahan na makakatanggap ng SMS o voice call at **hindi ginagamit sa WhatsApp**. Kailangan munang burahin doon ang numerong nasa WhatsApp na, at hindi ito magagamit sa WhatsApp o WhatsApp Business app habang nakakonekta ito sa B1.
- Isang Facebook account para sa taong gagawa ng setup
- Isang payment card para sa mga singil ng Meta sa mga mensahe
- Ang web address ng privacy policy ng simbahan mo, na hinihingi ng Meta kapag inilathala mo ang app mo
- Isang user sa B1 Admin na maaaring mag-edit ng church settings at magpadala ng text
- Pahintulot mula sa mga taong makakatanggap ng mensahe mo (tingnan ang [Pagkuha ng Pahintulot](#getting-permission))

</div>

## Paano Naiiba ang WhatsApp sa SMS {#how-whatsapp-differs-from-sms}

- **Inaaprubahan muna ng Meta ang wording.** Ipinapadala ng B1 ang bawat mensahe sa WhatsApp gamit ang isang **template**, na wording na nasuri na ng Meta. Maaaring may mga blangko ang template na pinupunan mo sa bawat pagkakataon. Nagbibigay ang B1 ng dalawang pangkalahatang template na maaari mong isumite, kaya makakapagsimula ka nang hindi nagsusulat ng sarili mong template.
- **Direktang sinisingil ng Meta ang simbahan mo.** Nakadepende ang presyo sa uri ng mensahe at sa bansa ng tatanggap. Karaniwang mas mahal ang mga marketing message, na kinabibilangan ng mga pangkalahatang anunsyo, kaysa sa mga utility message gaya ng mga paalala. Tingnan ang [presyo ng Meta](https://business.whatsapp.com/products/platform-pricing).
- **May pang-araw-araw na limitasyon ang mga bagong account.** Hanggang 250 magkakaibang tao lamang ang maaari mong simulan ang mensahe sa loob ng 24 na oras. Isa sa mga paraan para itaas ang limitasyon sa 2,000 ay ang pag-verify ng iyong organisasyon sa Meta.
- **Hindi garantisado ang paghahatid.** Maaaring limitahan ng Meta kung ilang marketing message ang matatanggap ng isang tao, at hindi nito ihahatid ang mga ito sa mga numero sa United States.
- **Mas maikli ang mga mensahe.** Hanggang 900 karakter ang maaaring taglayin ng mensaheng sarili mong isinulat, at tinatanggal ang mga line break nito.

## I-set Up ang Iyong Meta Account {#set-up-your-meta-account}

Panatilihing bukas ang pribadong note habang nagtatrabaho ka. Kokolektahin mo ang tatlong value para sa B1: isang **access token**, isang **WhatsApp Business Account ID**, at isang **phone number ID**.

:::info
Madalas magpalit ng screen ang Meta, kaya maaaring bahagyang iba ang pangalan ng isang button sa nakikita rito. Ang sarili ng Meta na [getting started guide](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) ang may pinakabagong mga hakbang.
:::

### 1. Gumawa ng Meta App {#create-a-meta-app}

1. Pumunta sa [Meta App Dashboard](https://developers.facebook.com/apps/), mag-sign in, at i-click ang **Create App**.
2. Maglagay ng pangalan, gaya ng pangalan ng simbahan mo, at isang contact email.
3. Piliin ang **Connect with customers through WhatsApp** at i-click ang **Next**.
4. Piliin ang business portfolio ng simbahan mo, o gumawa ng bago kung wala ka pa nito.
5. Tapusin ang mga natitirang screen at i-click ang **Create app**.
6. I-click ang **Start using the API**. Sa **API Setup**, piliin ang account mo o i-click ang **Create a WhatsApp Business account**.
7. Kopyahin ang ID ng account. Ito ang **WhatsApp Business Account ID** mo. Tinatawag na itong **Messaging account ID** ng Meta sa ilang screen.

### 2. Idagdag ang Numero ng Telepono Mo {#add-your-phone-number}

1. Sa **API Setup**, idagdag ang numero ng telepono ng simbahan mo. Nagbibigay din ang Meta ng test number, pero huwag itong gamitin sa B1.
2. Ilagay ang pangalan ng simbahan mo bilang display name. Ito ang pangalang makikita ng mga tao sa WhatsApp.
3. Ilagay ang code na ipinadala ng Meta sa numero sa pamamagitan ng SMS o voice call.
4. Piliin ang numero mo sa listahang **From** at kopyahin ang **Phone number ID** nito. Mahabang ID ito, hindi mismong numero ng telepono.
5. Sa [WhatsApp Manager](https://business.facebook.com/wa/manage/home/), magdagdag ng payment method sa account.

### 3. Gumawa ng Permanenteng Access Token {#create-a-permanent-access-token}

Ang token na inaalok ng **API Setup** ay pansubok lamang at malapit nang tumigil sa paggana. Gumawa ng permanenteng token sa halip:

1. Buksan ang [Meta Business Settings](https://business.facebook.com/settings/) at i-click ang **System users**.
2. I-click ang **Add**, maglagay ng pangalan gaya ng *B1*, at piliin ang **Admin** role.
3. Piliin ang bagong system user at i-click ang **Assign assets**.
4. Piliin ang app mo at i-on ang **Manage app**. Pagkatapos, piliin ang WhatsApp account mo at i-on ang full control. Kung naglilista ang Meta ng WhatsApp account at Messaging account nang magkahiwalay, gawin ito para sa pareho.
5. I-click ang **Assign assets**. Maaaring tumagal ng ilang minuto bago lumabas ang pagbabago.
6. I-click ang **Generate token**, piliin ang app mo, at piliin ang opsyon para sa token na hindi nag-e-expire.
7. Piliin ang mga permiso na **whatsapp_business_messaging** at **whatsapp_business_management**.
8. I-click ang **Generate token** at kopyahin ang token.

:::warning
Sinumang may hawak ng token na ito ay makakapagpadala ng mga mensaheng binabayaran ng simbahan mo. Huwag itong i-email o ibahagi sa chat.
:::

## Ikonekta ang WhatsApp sa B1 Admin {#connect-whatsapp-in-b1-admin}

1. Sa pahinang **Settings**, i-click ang **Texting** sa listahan sa kaliwa, pagkatapos i-click ang **Edit** sa seksyong **Texting**.
2. Itakda ang **Provider** sa **WhatsApp**.
3. Ilagay ang iyong **Access Token**, **WhatsApp Business Account ID**, at **Phone Number ID**.
4. I-click ang **Save**.

Ang pag-save ay pumapalit sa dati mong texting provider. Kung babalik ka sa provider na iyon sa hinaharap, kailangan mong ilagay ulit ang mga key nito.

### Irehistro ang Iyong Numero {#register-the-number}

Hindi magpapadala ng mensahe ang Meta mula sa numero mo hangga't hindi ito nakarehistro. Idagdag at i-verify muna ang numero sa Meta, gaya ng inilarawan sa [Idagdag ang Numero ng Telepono Mo](#add-your-phone-number).

1. Pagkatapos i-save ang mga detalye ng WhatsApp mo, buksan muli ang seksyong **Texting** sa pamamagitan ng **Edit**. Hanapin ang **WhatsApp number**, na nagpapakita ng numero mo, ng display name nito, at kung **Connected** o **Not connected** ito.
2. Kung **Not connected** ito, maglagay ng **6-digit PIN**. Kung may two-step verification PIN na ang numero, ilagay iyon. Kung wala, pumili ng bago, at ito na ang magiging PIN ng numero.
3. I-click ang **Register number**. Kapag gumana ito, makikita mo ang *The number is registered with Meta.*

Hindi sine-save ng B1 ang PIN, kaya itago ito kasama ng iba pang password ng simbahan mo.

Kung mag-apruba ang Meta ng bagong display name para sa numero sa hinaharap, i-click ang **Register again** para magkabisa ang bagong pangalan. Hindi mo ito kailangan sa ibang pagkakataon.

:::warning
Hinaharangan ng Meta ang isang numero sa loob ng 72 oras pagkatapos ng 10 pagtatangka sa pagrehistro. Kung makakuha ka ng error, basahin ito bago ka sumubok muli.
:::

### Ikonekta ang mga Reply at Resulta ng Paghahatid {#connect-replies}

Pinapayagan nito ang B1 na itala ang mga STOP reply at markahan ang mga mensaheng hindi naihatid. Kailangan ito ng simbahan mo bago ka magpadala ng mensahe sa mga miyembro.

1. Sa B1 Admin, bumalik sa seksyong **Texting**. Kung sarado ito, i-click ang **Edit**. Kopyahin ang dalawang field na read-only: ang **Inbound (STOP) webhook URL** at ang **Webhook verify token**.
2. Sa [Meta App Dashboard](https://developers.facebook.com/apps/), buksan ang app mo. Pumunta sa **Use cases**, i-click ang **Customize** sa tabi ng WhatsApp use case, at buksan ang **Configuration**.
3. I-paste ang inbound URL sa **Callback URL** at ang verify token sa **Verify token**, pagkatapos i-click ang **Verify and save**.
4. Sa listahan ng webhook fields, mag-subscribe sa **messages**.
5. I-click ang **Publish** sa menu ng app at kumpletuhin ang hinihingi ng Meta, gaya ng app icon at address ng privacy policy. Hangga't hindi pa nailalathala ang app, maaaring test event lamang ang ipadala ng Meta sa B1, at mamimiss ang mga totoong STOP reply.

Kailangan mo ring magsumite ng kahit isang pangkalahatang template mula sa B1 Admin, gaya ng inilarawan sa susunod. Sinasabi ng hakbang na iyon sa Meta na ipadala ang mga reply ng account mo sa app mo.

## Ipa-aprubahan ang Iyong mga Template {#get-your-templates-approved}

Kapag na-save na ang WhatsApp, lalabas ang isang lugar na **Message templates** sa seksyong **Texting**. May dalawang pangkalahatang template ito:

| Template | Ginagamit para sa | Meta category |
|---|---|---|
| **Reminder** | Mga paalala sa event, serving, at task, mga request sa boluntaryo, at mga mensahe ng check-in | Utility |
| **General announcement** | Anumang isinusulat mismo ng staff mo, kabilang ang mga group text at workflow text | Marketing |

1. Pumili ng **Language**: English, Français, Português, o Kiswahili.
2. Sa ilalim ng bawat template, i-click ang **Submit to Meta**. Idinadagdag na ang pangalan ng simbahan mo sa wording para sa iyo.
3. Buksan muli ang seksyon sa susunod para tingnan ang status: **In review**, **Approved**, o **Rejected**. Maaaring tumagal ng hanggang 24 na oras ang pagsusuri.

Halimbawa, ganito ang nakasulat sa English na paalala:

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

Magsumite ng bawat pangkalahatang template sa iisang wika, ang wikang pinakamaraming binabasa ng mga miyembro mo. Hindi pumipili ang B1 ng wika para sa bawat tao. Ang salitang isasagot ay STOP sa bawat wika.

Kung ang **General announcement** lamang ang aprubado, kasama nito ipapadala ang mga paalala. Hindi ito totoo sa kabaligtaran: hangga't hindi aprubado ang **General announcement**, ang mga template lamang na isinulat ng simbahan mo ang maipapadala ng staff.

:::info
Ang Meta ang nagpapasya sa huling kategorya at maaaring tanggihan ang isang template o baguhin ang kategorya nito sa hinaharap. Kung tanggihan nito ang isa, lalabas ang dahilan sa ilalim ng template.
:::

### Pagsulat ng Sarili Mong mga Template {#writing-your-own-templates}

Para sa mga mensaheng madalas mong ipadala, gaya ng pagbati sa mga bisita, sumulat ng template sa [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/). Mas malinaw sa Meta ang tiyak na wording kaysa sa pangkalahatang anunsyo, at napapanatili nito ang mga line break.

- Markahan ang bawat blangko ng dobleng curly braces, gaya ng `{{first_name}}` o `{{1}}`, at gamitin ang bawat blangko nang isang beses lamang.
- Maglagay ng wording bago ang unang blangko at pagkatapos ng huli. Hindi tumatanggap ang Meta ng template na nagsisimula o nagtatapos sa blangko.
- Panatilihin ang mga blangko sa katawan ng mensahe. Hindi magagamit ng B1 ang mga template na may larawan, video, o dokumento sa itaas, o may mga blangko sa header o buttons.

Lalabas ang mga aprubadong template sa ilalim ng **Your own templates** sa seksyong **Texting** at sa Text window.

## Magpadala ng Test Message {#send-a-test-message}

Subukan ito gamit ang sarili mong numero bago ka magpadala ng mensahe sa mga miyembro:

1. Buksan ang sarili mong record sa B1 Admin at tingnan kung tama ang mobile number mo.
2. I-click ang **Send text message**, sumulat ng maikling mensahe, at i-click ang **Send**.
3. Kapag dumating ang mensahe sa WhatsApp, sumagot ng **STOP**. Pagkaraan ng sandali, dapat ipakita ng B1 na nag-opt out ka na sa mga text.
4. Sumagot ng **START** para muling makatanggap ng mga mensahe.

Kung dumating ang mensahe pero walang epekto ang STOP, balikan ang [Ikonekta ang mga Reply at Resulta ng Paghahatid](#connect-replies).

## Pagpapadala ng Mensahe {#sending-messages}

Gumagana ang button na **Text** sa parehong mga lugar gaya ng sa [iba pang texting provider](./church-settings.md#texting). Sa Text window:

- **Para gumamit ng isa sa sarili mong template**, piliin ito sa ilalim ng **WhatsApp template** at punan ang bawat **Blank**. Ipinapakita sa ibaba ng mga blangko ang tapos nang mensahe. I-click ang isang chip gaya ng **First Name** para ilagay ang merge field sa isang blangko.
- **Para sumulat ng mensahe mo mismo**, iwanang napili ang **Write your own message**. Ipapadala ito sa loob ng template na **General announcement**, sa isang linya, hanggang 900 karakter.

Walang listahan ng template ang [mga workflow text](../serving/workflows.md#sending-a-text). Kung eksaktong tumutugma ang tapos nang text sa isa sa mga aprubado mong template, maliban sa mga blangko, gagamitin ng B1 ang template na iyon. Kung hindi, gagamitin nito ang **General announcement**. Ganoon din ang gumagana sa mga paalala at mensahe ng check-in, pero ang **Reminder** ang gagamitin.

Hindi lumalabas sa B1 ang mga reply maliban sa STOP at START.

:::warning
Huwag umasa sa WhatsApp lamang para maabot ang mga magulang sa isang emergency. Maaaring maantala ang isang mensahe, o hindi ito maihatid kailanman, kaya laging magkaroon ng pangalawang paraan para maabot sila.
:::

### Mga Numero ng Telepono {#phone-numbers}

Pinakamainam na i-save ang mga numero kasama ang country code, gaya ng +234 803 123 4567. Kung walang country code ang isang numero, ginagamit ng B1 ang bansa ng numero ng WhatsApp ng simbahan mo. Para sa simbahang may numerong Nigerian, nagiging +234 803 123 4567 ang 0803 123 4567.

## Pagkuha ng Pahintulot {#getting-permission}

Hinihingi ng Meta na pumayag ang mga tao bago mo sila padalhan ng mensahe. Dapat ibigay sa iyo ng tao ang mobile number niya at kumpirmahin na gusto niyang makatanggap ng mensahe mula sa simbahan mo, at dapat malinaw ang pangalan ng simbahan mo kapag pumayag siya. Maayos ang papel na form o form sa website mo. Magtago ng talaan kung sino ang pumayag, at sundin ang mga batas sa privacy ng bansa mo.

Ang mga miyembro mismo ang nagbubukas ng mga paalala gamit ang **WhatsApp messages** sa kanilang [Notification Preferences](../../b1-church/getting-started/notification-preferences.md).

Maaaring sumagot ng **STOP** ang sinuman para mag-opt out. Ang eksepsyon ay ang taong nagtatago ng numero ng telepono niya sa likod ng WhatsApp username. Hindi matukoy ng B1 kung sino ang nagpadala ng STOP na iyon, kaya kung may magsabing nakakatanggap pa rin sila ng mensahe, alisin ang mobile number sa record nila sa B1 Admin.

## Paglutas ng Problema {#troubleshooting}

- **"Your templates could not be loaded"** -- Mali ang access token o WhatsApp Business Account ID, o kulang ang token sa permiso na **whatsapp_business_management**. Tiyakin na hindi mo nailagay ang phone number ID sa maling kahon.
- **Hindi ma-verify ng Meta ang callback URL** -- Kopyahin muli ang **Inbound (STOP) webhook URL** at ang **Webhook verify token** mula sa B1 Admin. Dapat eksaktong magtugma ang dalawa.
- **"The template was submitted, but Meta did not connect replies"** -- Maayos ang template mo, pero hindi aabot sa B1 ang mga STOP reply. Tiyakin na may full control ang system user sa app at sa WhatsApp account. Pagkatapos, magsumite muli ng pangkalahatang template, sa ibang wika kung kinakailangan.
- **"Meta has not approved any of your WhatsApp templates yet"** -- Magsumite ng mga pangkalahatang template, o hintayin na matapos ng Meta ang pagsusuri.
- **"No approved WhatsApp template fits this message"** -- Hindi pa aprubado ang **General announcement**, at walang tumutugma sa mensahe sa alinman sa sarili mong template.
- **"Your number could not be loaded"** -- Suriin ang access token at ang **Phone Number ID**.
- **Pumapalya ang pagrehistro na may error 133005** -- Mali ang PIN. Kung nakalimutan mo ito, buksan ang settings ng numero sa WhatsApp Manager at palitan ito sa ilalim ng **Two-step verification**.
- **Pumapalya ang pagrehistro na may error 133016** -- Masyadong maraming pagtatangka. Maghintay ng 72 oras, pagkatapos subukan muli.
- **Pumapalya ang bawat mensahe** -- Tiyakin na ipinapakita ng numero ang [**Connected**](#register-the-number), na may payment method ang account, at ang **Phone Number ID** sa B1 ay para sa sarili mong numero at hindi sa test number ng Meta.
- **Pumapalya ang ilang mensahe** -- Maaaring wala sa WhatsApp ang tao sa numerong iyon, maaaring naabot mo na ang pang-araw-araw mong limitasyon, o maaaring pinigilan ng Meta ang isang marketing message.

## Mga Kaugnay na Artikulo {#related-articles}

- [Church Settings: Texting](./church-settings.md#texting) -- Iba pang texting provider
- [Texting Group Members](../groups/group-members.md#texting-group-members) -- Magpadala ng mensahe sa buong grupo
- [Event Reminders](../calendars/event-reminders.md) -- Magpaalala sa mga tao tungkol sa mga paparating na event
- [Notification Preferences](../../b1-church/getting-started/notification-preferences.md) -- Ang mga bagay na makokontrol ng mga miyembro
