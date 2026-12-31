---
title: "Transfer Risk Assessment"
description: "Compliance record ng ChurchApps para sa paglipat ng datos ng simbahan mula UK/EEA papuntang US sa B1 Admin: safeguards, sub-processors, at access controls."
---

# Transfer Risk Assessment

<div class="article-intro">

Ang dokumentong ito ay nag-record ng pagtatasa ng ChurchApps ng mga panganib na nauugnay sa international transfers ng personal na data mula sa UK/EEA patungo sa United States, kung kinakailangan ng UK GDPR at EU GDPR. Ito ay isang internal na record ng pagsunod na pinapanatili ng ChurchApps bilang data processor.

</div>

**Huling sinuri:** Disyembre 2026

## 1. Transfer Details

| Item | Detail |
|---|---|
| **Data Exporter** | Mga parokya na gumagamit ng ChurchApps (Data Controllers) na matatagpuan sa UK/EEA |
| **Data Importer** | ChurchApps (Data Processor), na gumagana mula sa United States |
| **Categories of Data Subjects** | Mga miyembro ng parokya, mga dumalo, mga bisita, mga donors, mga volunteer, mga bata (pinamamahalaan ng mga magulang/administrators) |
| **Categories of Personal Data** | Mga pangalan, email addresses, mga numero ng telepono, mga postal address, mga petsa ng pagsilang, kasarian, marital status, mga larawan ng profile, mga record ng donasyon, mga record ng dumalo, mga miyembro ng grupo, mga paglalaan ng volunteer, messaging history, mga record ng sign-in, at anumang custom field, tala, form, at dokumentong idinadagdag ng simbahan |
| **Sensitive Data** | Ang pagiging miyembro at pagdalo sa simbahan ay maaaring maglantad ng relihiyosong paniniwala (GDPR Article 9). Maaari ring maglagay ang mga simbahan ng health data, kadalasan ay allergy ng mga bata sa mga tala ng name tag. Iniimbak din ang mga tala ng regalo at pribadong mensahe. Hindi kailanman iniimbak ang buong numero ng card at bank account. |
| **Purpose of Transfer** | Pagbibigay ng mga serbisyo ng software ng pamamahala ng parokya (management ng miyembro, mga donasyon, pagsubaybay ng dumalo, mga komunikasyon, pag-schedule ng volunteer, pagpaparehistro ng kaganapan) |
| **Destination Country** | United States |
| **Transfer Mechanism** | EU Standard Contractual Clauses (SCCs) at UK International Data Transfer Addendum (IDTA), na isinama sa pamamagitan ng AWS Data Processing Addendum. Nakabatay sa sarili nilang kasunduan ang iba pang sub-processor, na nakalista sa ibaba |

## 2. Sub-Processors

| Sub-Processor | Role | Location | Transfer Mechanism |
|---|---|---|---|
| **Amazon Web Services (AWS)** | Infrastructure hosting, data storage, content delivery (us-east-2 region) | United States | AWS DPA na may SCCs (awtomatikong kasama sa AWS Service Terms) |
| **Vercel** | Hosting para sa mga website ng b1.church at member app, at mga AI website tool | United States | Kinukumpirma pa |
| **Sentry** | Mga error report at recording ng ilang bisita, na nakatago ang teksto | United States | Kinukumpirma pa |
| **Google** (Analytics, reCAPTCHA, Maps, push notifications) | Bilang ng paggamit, pagsusuri ng robot, mga mapa, notification | United States | Kinukumpirma pa |
| **HubSpot** | Mga contact record ng mga simbahang nagpapatala | United States | Kinukumpirma pa |
| **Mautic** | Mga contact record ng mga simbahang nagpapatala, at bilang ng sign-in ng mga church leader | Kinukumpirma pa | Kinukumpirma pa |
| **OpenRouter** at **OpenAI**, kasama ang mga AI company na kinokonekta ng OpenRouter | Help chat, AI people search, mga AI tool para sa website at sermon | United States | Kinukumpirma pa |
| **Expo** at **Apple** | Push notifications | United States | Kinukumpirma pa |
| **OpenStreetMap** | Hinahanap ang address ng simbahan sa mapa (walang datos ng miyembro) | United Kingdom at EU | Hindi kailangan para sa datos ng miyembro |
| **Stripe**, kung ginagamit ito ng simbahan | Pagproseso ng bayad para sa mga regalo | United States | Stripe DPA na may SCCs |

Maaari ring ikonekta ng mga simbahan ang iba pang serbisyo sa pagbabayad, texting, at file storage sa ilalim ng sarili nilang kasunduan sa serbisyong iyon. Tingnan ang [Data Security](./data-security.md#sub-processors) para sa listahan at kung ano ang natatanggap ng bawat isa.

Sa Stripe, direktang ipinapadala ang detalye ng card mula sa browser o telepono ng nagbibigay papunta sa Stripe. Hindi kailanman nag-iimbak ang ChurchApps ng buong numero ng card o bank account.

## 3. Risk Assessment

### 3.1 Encryption

- **In transit:** Ang lahat ng data ay naka-encrypt gamit ang TLS/HTTPS para sa lahat ng komunikasyon sa pagitan ng mga user at mga server ng ChurchApps.
- **At rest:** Ang data na nakaimbak sa AWS ay naka-encrypt sa rest gamit ang AWS-managed encryption.

### 3.2 Access Controls

- Ang produksyon ng access sa server ay limitado sa dalawang indibidwal na mga miyembro ng board ng directors ng ChurchApps.
- Ang mga developers, volunteers, at iba pang mga miyembro ng board ay walang access sa production servers o databases.
- Ang mga database servers ay nasa likod ng isang firewall at hindi direktang accessible mula sa internet.
- Umaabot din sa mga server ang mga automated job para maglabas ng update at mag-ingat ng mga database.
- Bawat simbahan ay makaka-access lamang sa sarili nitong datos sa pamamagitan ng application-level access controls.

### 3.3 Data Segregation

Ang datos ng bawat simbahan ay nakaimbak sa sarili nitong database file, hiwalay sa lahat ng ibang simbahan. May hawak ang isang shared database ng mga login account (na may hashed na password), ang listahan ng mga simbahan, at kung aling mga simbahan ang kabilang sa bawat login. Ang file ng isang simbahan ay naglalaman ng membership, giving, attendance, messaging, task, at content record ng simbahang iyon nang magkakasama.

### 3.4 Data Minimization

- Hindi iniimbak ang buong numero ng card at bank account.
- Ang mga password ay nakaimbak gamit ang one-way hashing at hindi maaaring makuha.
- Ang mga parokya ay nag-kontrol kung anong data ang kanilang kinokolekta mula sa kanilang mga miyembro.

### 3.5 Data Subject Rights

Ang ChurchApps ay nagbibigay ng mga technical tools na nagpapahintulot sa mga parokya na tuparin ang mga kahilingan ng data subject:

- **Access & Portability:** Kabuuang data export sa machine-readable JSON format.
- **Erasure:** Anonymization sa lahat ng module, na pinapalitan ang personal data ng generic values habang pinapanatili ang aggregate records na kinakailangan para sa financial reporting. Maaaring hawakan pa rin ng mga backup copy ang taong ito nang hanggang 30 araw.
- **Restriction:** Ang inactive membership status ay nagsasawalat sa mga indibidwal mula sa search, directory, reports, at messaging habang pinapanatili ang kanilang record.
- **Rectification:** Ang mga miyembro at administrators ay maaaring mag-edit ng personal information sa pamamagit ng application.

### 3.6 Breach Notification

Ang ChurchApps ay nagsasangkot upang notisahin ang mga apektadong parokya sa loob ng 72 oras pagkatapos maging alerto ng isang breach ng personal data, tulad ng inilalarawan sa [Terms of Service](https://churchapps.org/terms) (Section 11.6).

### 3.7 US Government Access Risk

Ang pangunahing panganib na nauugnay sa US-hosted data ay ang potensyal na access ng mga US government authorities sa ilalim ng FISA Section 702 o Executive Order 12333. Ang panganib na ito ay sinuri bilang **low** para sa mga susunod na dahilan:

- Pinoproseso ng ChurchApps ang mga tala ng simbahan, na may kaunting intelligence value, bagama't maaari nilang ilantad ang relihiyosong paniniwala.
- Ang mga data subjects ay mga miyembro at dumalo ng parokya — hindi mga kategorya na karaniwang target ng surveillance programs.
- Ang AWS's DPA ay may commitments tungkol sa mga government access requests at transparency reporting.
- Ang EU-US Data Privacy Framework (na itatag sa 2023) ay nagbibigay ng karagdagang safeguards para sa data transfers sa certified US organizations.

## 4. Overall Risk Conclusion

Sensitibo ang mga tala. Maaari nilang ilantad ang relihiyosong paniniwala, at kasama rito ang mga detalye ng mga bata, ilang detalye sa kalusugan, mga regalo, at pribadong mensahe. Maaaring magdulot ng tunay na pinsala ang isang breach, kaya mas mahalaga ang mga safeguard kaysa sa mababang intelligence value ng datos. Ang mga ito ay:

- Standard Contractual Clauses para sa pag-iimbak ng mga tala ng simbahan sa AWS
- Encryption in transit at at rest
- Sign-in sa mga production server na limitado sa dalawang awtorisadong indibidwal
- Hiwalay na database file para sa bawat simbahan
- Walang pag-iimbak ng buong numero ng card o bank account, o nababasang password
- Mga technical tool para sa pagsasagawa ng data subject rights

Sa mga safeguard na ito, ang natitirang panganib sa pag-iimbak ng mga tala ng simbahan sa United States ay tinatayang **low to medium**. Hindi pa bahagi ng konklusyong ito ang mga kasunduang may markang "Being confirmed" sa seksyon 2.

## 5. Review Schedule

Ang pagsusuring ito ay isasaalang-alang nang taun-taon o kapag may material na pagbabago sa data processing, sub-processors, o legal framework na namamaghari sa international data transfers.
