---
title: "Seguridad ng Datos"
description: "Alamin kung paano pinoprotektahan ng ChurchApps ang datos ng simbahan mo sa B1 Admin, kung ano ang iniimbak, aling mga panlabas na serbisyo ang tumatanggap nito, gaano katagal itinatago ang mga kopya, at ang mga GDPR data tool."
---

# Seguridad ng Datos

<div class="article-intro">

Bagaman walang bagay na ganap na ligtas na sistema, seryosong tinitingnan ng ChurchApps ang seguridad ng datos. Ipinapaliwanag ng pahinang ito ang mga hakbang na ginagawa para protektahan ang lahat ng datos na inilalagay sa B1.church Admin at sa iba pang produkto ng ChurchApps.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Basahin ang pahinang ito para maunawaan kung paano pinoprotektahan ang datos ng simbahan mo
- I-set up ang [Roles & Permissions](./roles-permissions.md) para kontrolin kung sino ang may access sa sensitibong impormasyon
- Pamilyarisahin ang sarili mo sa [privacy policy](https://churchapps.org/privacy)

</div>

## Paglilimita sa Sensitibong Datos na Iniimbak {#limiting-sensitive-data-stored}

Hindi kailanman iniimbak ang buong numero ng card o bank account na ginagamit sa pagbibigay. Sa Stripe, direktang napupunta ang detalye ng card mula sa browser o telepono ng nagbibigay papunta sa Stripe at hindi ito umaabot sa aming mga server. Para sa naka-save na paraan ng pagbabayad, maaari kaming magtago ng maikling paglalarawan, gaya ng uri ng card at huling apat na digit.

Hindi rin kami kailanman nag-iimbak ng mga password. Bawat password ay dumadaan sa isang one-way hash, kaya walang makababasa nito pabalik mula sa database, kasama na kami.

## Ano ang Iniimbak {#what-is-stored}

Nakadepende sa ilalagay ng simbahan mo ang laman ng B1. Malaking bahagi nito ay pribado, at ang ilan ay sensitibo:

- **People:** pangalan, detalye ng contact, birth date, kasarian, marital status, larawan, household, at anumang custom field, tala, at dokumentong idinadagdag ng simbahan mo
- **Mga bata:** kaparehong detalye ng ibang tao, kasama ang mga check-in record at kung sino ang maaaring sumundo sa kanila
- **Mga detalye sa kalusugan:** mga tala sa name tag, na kadalasang naglalaman ng allergy ng bata, at anumang impormasyon tungkol sa kalusugan na ilalagay ng simbahan sa form, tala, o custom field
- **Giving:** sino ang nagbigay, kailan, magkano, at para sa aling fund
- **Attendance, groups, at paglilingkod**
- **Mga mensahe:** mga email, text, usapan ng grupo, at pribadong mensaheng ipinadala sa pamamagitan ng B1
- **Mga sign-in:** login email, oras ng sign-in, at internet address

Ang pagkakalista sa mga tala ng simbahan ay maaari ring maglantad ng relihiyon ng isang tao, na itinuturing na sensitibo ng batas ng UK at EU.

:::warning
Kung may makapasok sa mga tala ng simbahan, maaaring mailantad ang alinman sa impormasyong nasa itaas. Hindi kasama rito ang buong numero ng card at bank account at ang nababasang password, dahil hindi namin ito iniimbak. Ilagay lamang ang kailangan ng simbahan mo, at gamitin ang [Roles & Permissions](./roles-permissions.md) para limitahan kung sino ang makakakita nito.
:::

## Paggamit ng Karaniwang Best Practice {#using-standard-best-practices}

Naka-encrypt ang datos habang papunta at mula sa aming mga server gamit ang HTTPS, at naka-encrypt din ito kung saan ito iniimbak sa Amazon Web Services (AWS). Hindi maaabot nang direkta mula sa internet ang mga database.

Maaari mong i-on ang [two-factor sign-in](../profile/managing-profile.md#two-factor-sign-in) para sa sarili mong account, at maaaring suriin ng Domain Admins ang mga pagbabago sa [Audit Log](../reports/audit-log.md).

## Mga Backup {#backups}

Ang file ng bawat simbahan ay kinokopya sa hiwalay na storage ng AWS, karaniwan sa loob ng 15 minuto mula sa pagbabago. Nagtatago rin kami ng mas lumang kopya, karaniwan hanggang dalawang linggo ang tanda, kung sakaling hindi agad mapansin ang isang problema. Ang mga kopyang ginawa bago ang maintenance ng server ay itinatago nang hanggang 30 araw. Naka-encrypt ang mga backup at hindi pampubliko.

Kapag binura mo o ginawang anonymous ang isang tao, agad itong nagbabago sa B1, pero nasa mga mas lumang kopya pa rin ang taong iyon hanggang mapalitan o maalis ang mga ito, na maaaring abutin ng hanggang 30 araw.

## Paghihiwalay ng Datos {#data-segregation}

Ang datos ng bawat simbahan ay nakaimbak sa sarili nitong database file. Ang iyong mga tao, grupo, donasyon, attendance, mensahe, gawain, at nilalaman ng website ay nasa file na pag-aari lamang ng simbahan mo, at hindi tumatanggap ang file na iyon ng record mula sa ibang simbahan. Sa loob ng file ng isang simbahan, bawat bahagi ng B1 (Membership, Giving, Attendance, Messaging, Doing at Content) ay may sariling set ng table.

Hiwalay na shared database ang naglalaman ng kailangan bago mapili ang simbahan, gaya ng mga login account na may hashed na password, ang listahan ng mga simbahan, at kung aling mga simbahan ang kabilang sa bawat login.

:::info
Dahil may sariling file ang bawat simbahan, nakahiwalay ang mga record nito sa lahat ng ibang simbahan. Kinokontrol ng iyong mga role at permiso kung sino sa loob ng simbahan mo ang makakakita ng bawat uri ng datos.
:::

## Limitadong Access {#limited-access}

Ang mga server administrator lamang na nangangailangan nito ang maaaring mag-sign in sa production server. Sa kasalukuyan, dalawang indibidwal ito na miyembro rin ng board. Hindi binibigyan ng access ang mga developer, volunteer, at iba pang miyembro ng board. Umaabot din sa mga server ang mga automated job para maglabas ng update at mag-ingat ng mga database.

## Patakaran sa Privacy {#privacy-policy}

Pag-aari ninyo ang inyong datos, at hindi namin ito kailanman ibinebenta. Ibinabahagi namin ang ilan dito sa mga serbisyong tumutulong sa pagpapatakbo ng B1, na nakalista sa ilalim ng [Sub-Processors](#sub-processors). Mababasa ninyo ang buong privacy policy namin [dito](https://churchapps.org/privacy).

## Pagsunod sa GDPR {#gdpr-compliance}

Sinusuportahan ng ChurchApps ang GDPR compliance para sa mga simbahang may miyembrong nasa UK o European Union. Narito kung paano namin tinutugunan ang mga pangunahing kinakailangan:

### Mga Karapatan ng Data Subject {#data-subject-rights}

Nagbibigay ang ChurchApps ng mga tool para matulungan ang mga simbahang tumugon sa mga data subject request:

- **Karapatan sa Access (Article 15)** — Maaaring humiling ng kopya ng kanilang personal na datos ang mga miyembro sa pamamagitan ng pakikipag-ugnayan sa kanilang simbahan. Maaaring i-export ng mga Domain Admins ang datos ng sinumang tao gamit ang **Export Data** sa talaan ng tao, o mula sa seksyong **Data Management** ng edit form ng tao, sa B1.church Admin.
- **Karapatang Burahin (Article 17)** — Maaaring humiling ang mga miyembro ng pagbura ng account mismo mula sa kanilang Profile page (tingnan ang [Reviewing Account Deletion Requests](../profile/account-deletion.md)), o sa direktang pakikipag-ugnayan sa kanilang simbahan. Maaari ring i-anonymize ng mga Domain Admins ang datos ng isang tao sa lahat ng module mula sa seksyong **Data Management** sa detail page ng tao. Pinapalitan ng anonymization ang personal na impormasyon ng generic na halaga habang pinananatili ang mga pinagsamang talaan (kabuuan ng donasyon, bilang ng attendance) na kailangan para sa financial reporting ng simbahan.
- **Karapatan sa Restriction (Article 18)** -- Maaaring humiling ang mga miyembro ng paghihigpit sa processing sa pamamagitan ng pakikipag-ugnayan sa kanilang simbahan, kabilang ang pag-opt out sa mga komunikasyon.
- **Karapatan sa Data Portability (Article 20)** — Maaaring i-export ng mga Domain Admins ang personal na datos sa structured at machine-readable na JSON format para sa mga miyembrong humihiling nito.

### Paggamit ng mga Data Management Tool {#using-the-data-management-tools}

Tanging ang mga **Domain Admins** lamang ang makakagamit ng mga tool na ito. Para ma-access ang mga ito para sa isang indibidwal:

1. Pumunta sa **People** sa B1 Admin at buksan ang talaan ng tao.
2. I-click ang **Edit** para pumasok sa edit mode.
3. Mag-scroll pababa sa seksyong **Data Management** (nakatiklop bilang default) at i-click para palawakin ito.
4. Gamitin ang **Export Data** para i-download ang JSON file ng datos na nakaimbak para sa taong iyon. Hindi kasama ang mga pribadong mensahe. (Ang parehong link na **Export Data** ay nasa mga aksyon sa ilalim ng pangalan ng tao, nang hindi binubuksan ang edit form.)
5. Gamitin ang **Anonymize** para palitan ang personal na impormasyon ng generic na halaga. Hihilingin sa iyong i-type ang `ANONYMIZE` para kumpirmahin -- hindi na maibabalik ang aksyong ito.

:::warning
Permanente ang anonymization. Pinananatili ang kabuuan ng donasyon at bilang ng attendance para sa layuning financial reporting, pero inaalis ang lahat ng personal na identifier (pangalan, email, address, atbp.) at hindi na ito mababawi.
:::

### Pagproseso ng Datos {#data-processing}

Kumikilos ang ChurchApps bilang **data processor** para sa simbahan mo (ang **data controller**). Para sa sarili naming tala ng mga simbahan at lider na nagpapatala, ang ChurchApps ang controller. Inilalatag ng aming [Data Processing Agreement](https://churchapps.org/terms) ang mga responsibilidad ng bawat partido, kabilang ang paggamit ng sub-processor, mga pamamaraan sa pag-abiso ng breach, at paghawak ng datos sa pagwawakas.

### Internasyonal na Paglilipat ng Datos {#international-data-transfers}

Naka-host ang datos ng ChurchApps sa Amazon Web Services (AWS) sa United States. Ang mga paglipat ng datos papunta sa AWS mula sa UK/EU ay saklaw ng Standard Contractual Clauses (SCCs) nito sa ilalim ng [AWS Data Processing Addendum](https://aws.amazon.com/compliance/data-processing-addendum/). Awtomatikong kasama ang AWS DPA sa AWS Service Terms para sa lahat ng customer. May sarili nang terms ang iba pang serbisyong nakalista sa ibaba.

Para sa mga detalye kung paano sinuri ang mga panganib sa paglilipat, tingnan ang [Transfer Risk Assessment](./transfer-risk-assessment.md).

### Mga Sub-Processor {#sub-processors}

Tumatanggap ang mga serbisyong ito ng ilang datos para gumana ang B1 sa mga server ng churchapps.org:

| Serbisyo | Para saan ito | Ano ang maaari nitong matanggap |
|---|---|---|
| **Amazon Web Services (AWS)** | Nagpapatakbo ng aming mga server, nag-iimbak ng datos, nagpapadala ng email | Lahat ng datos sa B1 |
| **Vercel** | Nagpapatakbo ng mga website ng b1.church at ng member app | Mga pahinang binisita, internet address, at detalye ng browser. Kapag naka-sign in ang isang tao, ipinapadala rin ng browser niya ang pangalan, email, at sign-in token niya |
| **Sentry** | Nagsasabi sa amin kapag may nasira | Mga detalye ng error, na maaaring kasama ang kung ano ang sinusubukang i-save sa sandaling iyon, mga page address, internet address, at device. Nagtatala rin ito ng mga hakbang sa screen ng ilang bisita, na nakatago ang teksto at nakaharang ang mga larawan |
| **Google Analytics** | Nagbibilang kung paano ginagamit ang B1 | Mga pahinang binisita, device, tinatayang lokasyon, at kung aling site ng simbahan ito |
| **HubSpot** at **Mautic** | Ang aming ugnayan sa mga simbahang nagpapatala | Pangalan at address ng simbahan, at pangalan at email ng taong nagparehistro nito. Tumatanggap din ang Mautic ng email address na ginamit sa sign-in, para mabilang ang mga sign-in ng mga church leader |
| **OpenRouter**, **Vercel**, **OpenAI**, at ang mga AI company na kinokonekta nila | Help chat, AI people search, at mga AI tool para sa website at sermon | Ang tina-type mo sa tool, na maaaring kasama ang pangalan, teksto at larawan ng website, at mga caption ng sermon. Hindi ipinapadala ng AI people search ang listahan ng mga miyembro mo |
| **Expo**, **Apple**, **Google**, at mga gumagawa ng browser | Nagpapadala ng notification sa mga telepono at browser | Ang teksto ng notification at ang address ng device para sa mga notification |
| **Google** | Tinitiyak na hindi bot ang bisita kapag may nagbigay, nagparehistro, o nagpadala ng form nang hindi naka-sign in, at nagpapakita ng mga mapa sa mga website ng simbahan | Internet address, detalye ng browser, at address na ipinapakita |
| **OpenStreetMap** | Hinahanap ang simbahan sa mapa | Ang address ng simbahan |

Tumatanggap lamang ng datos ang mga ito kung pipiliin ng simbahan mo, o ng taong nagsa-sign in, na gamitin ang mga ito:

| Serbisyo | Ano ang maaari nitong matanggap |
|---|---|
| **Stripe**, **PayPal**, **Square**, **Paystack**, **PawaPay**, **Kingdom Funding**, o **ePayMints** | Pangalan ng nagbibigay, mga detalye ng contact, regalo, at mga detalye ng bayad |
| Sign-in gamit ang **Google** o **Microsoft** | Na nagsa-sign in ang tao sa B1. Ipinapadala nila sa amin ang pangalan, email, at larawan ng tao |
| **Mga texting at WhatsApp provider**, gaya ng Twilio o Clearstream | Mga numero ng telepono at teksto ng mensahe |
| **Google Drive**, **Dropbox**, **OneDrive**, at iba pang file storage at content provider | Mga file na iniuugnay o iniimbak ng simbahan mo roon |
| **Mga app na ikinonekta mo mismo** gamit ang API key, webhook, o AI assistant | Anumang pinapayagan mong basahin ng app |

Kung pinapatakbo mo ang B1 sa sarili mong server, ang mga serbisyong itinakda mo ang papalit sa mga ito.

:::info
Para sa buong detalye kung paano namin hinahawakan ang personal na datos, tingnan ang aming [Privacy Policy](https://churchapps.org/privacy) at [Terms of Service](https://churchapps.org/terms). Kung may mga tanong ka tungkol sa GDPR compliance, makipag-ugnayan sa amin sa support@churchapps.org.
:::
