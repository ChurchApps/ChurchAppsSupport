---
title: "Pag-import ng Datos"
description: "Ilipat ang umiiral na tao, grupo, attendance, at talaan ng handog sa B1 Admin gamit ang B1 Transfer tool, o mag-export ng backup ng datos anumang oras."
---

# Pag-import ng Datos {#importing-data}

<div class="article-intro">

Pinapadali ng B1 Transfer tool ang pagdadala ng iyong umiiral na datos sa B1, kahit nagsisimula ka pa lang mula sa spreadsheet, lumilipat mula sa ibang church management platform, o nag-i-import ng mga tala ng giving. Magagamit din ito para mag-export o mag-backup ng iyong datos anumang oras.

</div>

## Training Video {#training-video}

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng aktibong B1 Admin account na may access sa **Settings**.
- Ihanda at i-export ang iyong datos mula sa dati mong sistema bago magsimula.
- Ang tool na ito ay para sa paunang paglilipat ng datos. Kung matagal ka nang gumagamit ng B1, maaaring magdulot ng duplicate na tala ang muling pag-import.

</div>

## Pag-access sa Transfer Tool {#accessing-the-transfer-tool}

1. Mag-log in sa **B1 Admin**.
2. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), buksan ang **Settings**, at i-click ang **Settings**.
3. I-click ang link na **Import/Export** sa ilalim ng pangalan ng iyong simbahan sa itaas ng kaliwang menu ng settings.
4. Magbubukas ang **B1 Transfer** tool sa bagong tab sa [transfer.b1.church](https://transfer.b1.church).

Ginagabayan ka ng transfer tool sa apat na hakbang: Source, Preview, Destination, at Transfer.

---

## Hakbang 1 - Piliin ang Iyong Source {#step-1---choose-your-source}

Piliin kung saan galing ang iyong datos, o i-click ang **Detect format from file** at hayaang magmungkahi ang tool ng isa.

- **B1 Database** — Nagbabasa nang direkta mula sa isang simbahan sa B1. Piliin ang **Hosted B1** o **My own server**, mag-sign in, pagkatapos i-click ang **Load this church's data**. Tingnan ang [Moving Between Hosted B1 and Your Own Server](#moving-servers).
- **B1 Backup** — Ang file na `.sqlite` mula sa B1 Backup export. Kapag na-load ito sa **B1 Database**, naibabalik ang nilalaman ng backup, maliban sa mga recurring na handog (tingnan ang [What the Backup Holds](./exporting-data.md#b1-backup-contents)). Kung sira ang file o hindi ito B1 backup, sasabihin ito ng tool at walang ii-import. Para subukan muna ang tool, gamitin ang link para mag-download ng sample na simbahan.
- **Custom CSV / Excel** — Anumang CSV o Excel file na may datos ng tao. Pagkatapos i-upload, imamapa mo ang iyong mga column sa mga field ng B1 bago magpatuloy ang import.
- **B1 Import Zip** -- Isang zip file ng mga CSV sa mas lumang format ng B1. Gamitin ito para maibalik ang export na ginawa bago naging iisang `.sqlite` file ang mga backup noong Disyembre 23, 2026. Walang note, campaign, pledge, o recurring na handog ang mga zip na ito.
- **Breeze** — Mga tao, tag (bilang mga grupo), kontribusyon, at notes.
- **Planning Center** — Mga tao, household, at donasyon.
- **Tithe.ly** — Mga tao, transaksyon, at grupo.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash**, at **TouchPoint** — Mga tao at giving.

Maaari mong i-drag at i-drop ang iyong mga file sa upload area, o i-click para hanapin ang mga ito. Para sa ibang platform, piliin nang **sabay** ang people at giving file; hindi na kailangang i-zip muna ang mga ito. Kung hindi mabasa ang isang file, ipapakita ng tool ang error sa halip na magsimulang muli.

---

## Hakbang 1b - I-map ang Iyong mga Field (Custom CSV / Excel lamang) {#step-1b---map-your-fields-custom-csv-excel-only}

Kung pinili mo ang **Custom CSV / Excel**, pagkatapos i-upload ang iyong file, magpapakita ang tool ng screen ng pagmamapa ng field bago lumipat sa preview.

Nakalista ang bawat column ng iyong file kasama ang isang halimbawang halaga. Para sa bawat column, gamitin ang dropdown para piliin ang katugmang field ng B1. Awtomatikong tutukuyin ng tool ang mga karaniwang pangalan ng column tulad ng "First Name," "Email," o "Zip Code," pero dapat mong suriin ang bawat hilera at itama ang anumang hindi nito natukoy.

Kabilang sa mga available na field ng B1:

- First Name, Last Name, Middle Name, Nickname, Display Name, Title/Prefix, Suffix
- Email, Home Phone, Mobile Phone, Work Phone
- Address Line 1, Address Line 2, City, State, Zip Code
- Birth Date, Anniversary, Gender, Marital Status, Membership Status
- Household Role (Head, Spouse, Child), Grade
- Name Tag Notes — mga allergy at iba pang maikling note na nakaimprenta sa name tag, hanggang 20 karakter. Pinuputol ang mas mahahabang note, at binabalaan ka ng preview at ipinapakita kung ano ang maiiwan
- Household/Family Name — ang mga taong may parehong value dito ay ilalagay sa iisang household. I-map ang column na ito kung gusto mong magkakasama ang mga pamilya; hindi sapat ang pagkakapareho ng apelyido, at ang sinumang walang value ay magkakaroon ng sariling household
- Group Name — itinatalaga ang tao sa isang group ayon sa pangalan
- **Custom Field (match by name)** — isinasave ang column sa isa sa mga [custom person field](../settings/custom-fields.md) ng iyong simbahan. Lumalabas ang kahon na **B1 field name**, na may laman na pangalan ng column header. Palitan ito ng pangalan ng field nang eksakto gaya ng nakalagay sa B1 (hindi mahalaga ang malaki/maliit na titik).
- **Form Answer (custom field)** — isinasave ang halaga ng column bilang custom field na nakakabit sa tala ng tao. Kapag ginamit mo ang opsyong ito, hihilingin sa iyong bigyan ng pangalan ang form.

Maaaring nasa mga karaniwang format tulad ng `9/17/1994` ang mga petsa at awtomatikong ikino-convert. Para sa mga custom field, tumatanggap ang mga Yes/No field ng mga halagang tulad ng Yes, No, Y, N, True, False, 1, at 0, at tumatanggap ang mga multiple-choice field ng alinman sa teksto ng pagpipilian o sa halaga nito.

:::info
Gawin ang iyong mga custom person field sa B1 Admin (sa loob ng [customization pack](../settings/customizations.md)) bago mag-import. Kapag natapos ang import, inililista ng hakbang na **Custom Fields** ang anumang pangalan ng column na hindi tumutugma sa field ng B1 at binibilang ang mga halagang hindi akma sa uri ng field. Nilalaktawan ang mga halagang iyon, at tuloy pa rin ang natitirang import.
:::

Maaaring itakda sa **(Skip)** ang mga column na ayaw mong i-import. Kailangang may naka-map na kahit isang name field (First Name o Last Name) bago ka makapagpatuloy.

I-click ang **Confirm Mapping & Import** para magpatuloy sa preview.

---

## Hakbang 2 - I-preview ang Iyong Datos {#step-2---preview-your-data}

Pagkatapos mag-upload, ipinapakita ng tool ang preview ng lahat ng ii-import. Gamitin ang mga tab para suriin ang bawat uri ng datos:

- **People** — Nakalista ayon sa household, kasama ang mga larawan kung kasama ang mga ito.
- **Groups** — Nakaayos ayon sa campus, serbisyo, oras, at kategorya.
- **Attendance** — Mga petsa ng session, group, at bilang ng pagbisita.
- **Donations** — Mga batch, fund, donor, at halaga.
- **Forms** — Mga pangalan ng form at uri ng nilalaman.

Sa itaas ng mga tab, binibilang ng tool ang mga **People**, **Households**, **Groups**, **Gifts**, **Attendance**, at **Forms** na nabasa nito, at nagpapatakbo ng hanay ng mga pagsusuri. Ang berdeng box ay nangangahulugang walang humahadlang sa transfer; ang dilaw na box ay naglilista ng mga pagsusuring nangangailangan ng pansin (halimbawa, mga gift na ang donor ay wala sa file) at kung ilang tao ang mukhang posibleng duplicate ng isa't isa. Ang gift na may problema, gaya ng nawawalang halaga o fund amount na hindi tumutugma sa kabuuan ng gift, ay pinapangalanan ayon sa halaga, petsa, donor, batch at fund nito para mahanap mo ito. Kung galing sa **B1 Database** ang mga gift, itama ang mga ito sa B1 Admin at pagkatapos magsimulang muli mula sa unang hakbang. Pinapangalanan din nito ang anumang column na may datos na hindi isasave ng B1, kaya itago ang orihinal mong file. Kung may gift ang file, ipinapakita ng **Giving summary** ang mga kabuuan ayon sa currency para maihambing mo ang mga ito sa dati mong sistema.

Buksan ang **Review and repair records** para ayusin ang mga problema nang hindi ine-edit ang iyong file. Tanging sa transfer na ito nakakaapekto ang mga pagbabago rito:

- Ang **Find a person** ay naghahanap ayon sa pangalan, email, o ID. I-click ang **Possible duplicates** para ilista lamang ang mga taong mukhang kapareho ng iba sa file.
- I-edit ang **First name**, **Last name**, **Email**, o **Household key** ng isang tao (ang mga may parehong key ay inilalagay sa iisang household), o i-click ang **Exclude** para iwan sila sa labas. Kapag na-exclude ang isang tao, kasama rin sa naiiwan sa labas ang kanilang mga gift, attendance, group membership, at form submission.
- Ang **Clean email and phone spacing** ay nag-aalis ng mga sobrang espasyo at ginagawang lower case ang mga email address.
- Kung may mga campus ang file, pumili ng **Campus** at i-click ang **Keep only this campus's people and related records** para i-transfer ang isang campus lamang. Hindi isinasama ang mga anonymous gift; nananatili ang mga shared setting gaya ng mga fund.
- Para sa mga gift na ang donor ay wala sa file, pumili ng tao sa ilalim ng **Assign all gifts for missing donor** para maibigay sa kanila ang mga gift na iyon.
- Binabawi ng **Reset review edits** ang lahat ng nasa itaas.

Para sa napakalaking simbahan, ipinapakita lamang ng bawat tab ang simula ng mga tala. Kasama pa rin ang lahat ng mga ito sa transfer.

Para masiguradong mananatiling buo ang datos sa paglalakbay nito, i-click ang **Test B1 backup**. Gumagawa ang tool ng B1 backup file sa iyong browser, binabasa ito pabalik, at iniuulat ang anumang pagkakaiba sa mga bilang o sa kabuuan ng giving. I-click ang **Download test backup** para itago ang file na iyon.

Suriin ito nang mabuti bago magpatuloy. Kung may mali, i-click ang **Start Over** at itama ang iyong source file.

---

## Hakbang 3 - Piliin ang Iyong Destination {#step-3---choose-your-destination}

Sa ilalim ng **Data to include**, alisin ang check sa anumang ayaw mong ilipat: **People & Households**, **Groups & Members**, **Attendance**, **Donations**, o **Forms & Submissions**. Pagkatapos, sa ilalim ng **Send it to**, piliin kung saan mo gustong mapunta ang datos:

- **B1 Database** — Direktang nag-i-import sa isang simbahan sa B1, sa hosted B1 o sa sarili mong server. Pagkatapos mag-sign in, sinusuri ng tool ang kasalukuyang mga record mo sa B1 at ipinapakita ang **Review changes to** ng pangalan ng iyong simbahan (tingnan ang [Pagrepaso sa mga Tugma sa Umiiral nang Tao](#reviewing-matches)), pagkatapos ang panghuling bilang ng mga record na idaragdag. I-click ang **Start Transfer** para kumpirmahin.
- **B1 Backup** — Dina-download ang iyong datos, kasama ang mga larawan, bilang isang `.sqlite` file na maibabalik sa ibang pagkakataon. Hindi naka-encrypt ang file, kaya panatilihin itong pribado. Tingnan ang [Exporting Data](./exporting-data.md#full-data-export-from-settings).
- **Breeze Export Zip** — Kinoconvert ang iyong datos sa format ng Breeze.
- **Planning Center Zip** — Kinoconvert ang iyong datos sa format ng Planning Center.
- **Tithe.ly Export** at **CCB / Pushpay Export** — I-convert ang iyong datos sa format na ginagamit ng mga sistemang iyon.

Ang regalong hinati sa ilang pondo ay isinusulat bilang isang row bawat pondo sa mga file ng Breeze, Tithe.ly, at CCB / Pushpay, na may kani-kaniyang halaga ng pondong iyon.

### Pagrepaso sa mga Tugma sa Umiiral nang Tao {#reviewing-matches}

Kapag nag-import ka sa **B1 Database**, inihahambing ng tool ang bawat papasok na tao sa mga taong nasa B1 na, at inililista ang mga malamang na tugma sa ilalim ng **Review possible duplicates**. Ipinapakita ng bawat isa ang papasok at umiiral na tao nang magkatabi (pangalan, email, telepono, address, kaarawan, at household) at kung ano ang itinugma nito. Minamarkahan sa kulay kahel ang kaarawang hindi nagtutugma. Para sa bawat papasok na tao, pumili ng:

- **Keep both** (ang default) — idinadagdag ang papasok na tao bilang bago.
- **Link existing** — ginagamit ang umiiral nang tao at household sa B1 sa halip na gumawa ng bago. Ikakabit sa taong iyon ang kanilang mga gift, attendance, at iba pang record, at ang anumang bagong kamag-anak at pickup contact sa file ay sasali sa household ng taong iyon. Kung ang mga naka-link na kamag-anak ay nasa magkakaibang B1 household, piliin kung alin ang gagamitin.
- **Merge blank fields** — nagli-link tulad ng **Link existing**, at pinupunan din ang telepono, email, o kaarawan ng umiiral na tao kung walang laman ang mga ito sa B1. Walang napapalitan sa mga nasa B1 na, at hindi binabago ang mga value ng custom field.
- **Skip and exclude related records** — iniiwan sa labas ang tao, kasama ang kanilang mga gift at iba pang record.

Ang **Link all unique name and contact matches** ay nagli-link sa bawat taong ang pangalan at contact details ay eksaktong tumutugma sa isang tao sa B1. Ibinabalik ng **Reset all** ang lahat sa **Keep both**. Ang linya sa ilalim ng listahan ay nagbubuod ng ili-link, ia-update, lalaktawan, at kung ilang gift ang ie-exclude. Kung may taong pagsasamahin, lagyan ng check ang **Apply the reviewed profile updates. Back up B1 first.** bago maging available ang **Start Transfer**.

:::warning
Ang pagkopya ng simbahan sa sarili nito ay magdodoble ng lahat. Kapag galing sa simbahan sa B1 ang datos, hihingi ang tool ng ibang server o simbahan bilang destinasyon.
:::

---

## Hakbang 4 - Transfer {#step-4---run}

Pinoproseso ng tool ang transfer at ipinapakita ang progreso ng bawat hakbang:

- Campuses, Services, at Times
- People
- Mga larawan, at mga larawan ng grupo, pickup, at form
- Notes
- Groups at Group Members
- Donations, Campaigns, and Pledges
- Attendance
- Forms, Questions, Answers, at Form Submissions
- Custom Fields (kapag nag-map ka ng anumang Custom Field column)
- Pagtatapos ng file o Compressing (kapag file ang destinasyon)

Kapag ang destinasyon ay **B1 Database**, pamagat ng progress card ay **Import Progress** at natatapos ito sa **Import Complete!** (o **Import Completed with Errors**). Para sa file destinations, ang parehong mensahe ay nagsasabing **Export**.

:::info
Kapag nagre-restore ng **B1 Backup** o **B1 Import Zip**, nilalaktawan ang mga tala na tumuturo sa bagay na wala na sa file sa halip na itigil ang import: mga membership ng group para sa mga tao o group na wala sa file, attendance para sa mga tinanggal na group o tao, at mga ugnayan ng group at mga tinanggal na service time. Naibabalik pa rin ang mga attendance session na hindi kailanman naiugnay sa isang service time. Gayundin, kapag nag-e-export, hindi isinasama ang larawang hindi ma-download o mabasa para magpatuloy ang hakbang na **Photos**.
:::

Pagkatapos matapos ang import sa **B1 Database**, ikinukumpara ng **Verify the transfer** ang nasa B1 ngayon sa kung ano ang naroon noon at sa mga pinili mo. I-click ang **Check database counts** para makita ang inaasahan at kasalukuyang bilang para sa bawat uri ng record, at ang mga kabuuan ng giving ayon sa currency, taon, donor, fund, batch, at status. Ang berdeng resulta ay nangangahulugang nagtutugma ang mga bilang, relasyon, at kabuuan ng giving; kung hindi, suriin muna ang mga pagkakaiba bago baguhin ang anupaman. Sine-save ng **Download count report** ang paghahambing bilang JSON file; kasama rito ang record IDs at giving totals, kaya panatilihin itong pribado.

Ang **Recent activity on this browser** ay naglilista ng hanggang 20 kamakailang transfer (format, oras, at resulta). Talaan lamang ito: hindi nito maipagpapatuloy o maibabalik ang isang run.

Kapag pumalya ang isang hakbang, hihinto doon ang transfer. Para sa isang import, sinasabi ng mensahe na maaaring may ilang record na nai-save na at kung aling batch ang dapat suriin. Tingnan ang batch na iyon sa ilalim ng **Settings > Batches** sa B1 Admin, at i-undo ito kung kinakailangan, bago mo patakbuhin muli ang import. Kung hindi, maaaring mai-import nang dalawang beses ang mga tao o regalo. Available din sa screen ang **Undo Import** para sa mga record na nakumpirma ng B1 bago ang pagkabigo.

:::warning
Huwag isara ang iyong browser habang tumatakbo ang transfer. Hintayin hanggang ipakita ng lahat ng hakbang na kumpleto na.
:::

---

## Paglipat sa Pagitan ng Hosted B1 at Sarili Mong Server {#moving-servers}

Maaari mong ilipat ang isang simbahan mula sa hosted B1 papunta sa server na pinapatakbo mo, o sa kabaligtaran:

1. Sa ilalim ng **Choose a data source**, i-click ang **B1 Database** at piliin kung nasaan ang simbahan ngayon: **Hosted B1** o **My own server**.
2. Para sa sarili mong server, ilagay ang **API address** nito, karaniwang ang address ng iyong B1 site na sinusundan ng `/api`, at i-click ang **Connect**. Dapat gumamit ng HTTPS ang server.
3. Mag-sign in gamit ang iyong account sa server na iyon, pagkatapos i-click ang **Load this church's data**.
4. Suriin ang preview at i-click ang **Continue to Destination**.
5. I-click muli ang **B1 Database**, piliin ang kabilang server, at mag-sign in doon. Dapat nang umiral ang simbahan sa server na iyon.
6. Suriin ang review, pagkatapos i-click ang **Start Transfer**. Panatilihing bukas ang tab hanggang matapos ito.

Kinokopya sa bagong server ang mga larawan ng tao at ang mga larawan ng grupo, pickup contact, at form. Hindi nailipat ang mga login, role, payment setting, naka-save na card, website page, mensahe, at plano, at kailangang i-set up muli ng mga donor na may recurring na regalo ang mga ito.

Kung binuksan mo ang tool mula sa sarili mong server, ang mga pagpipilian ay **This server**, **Hosted B1**, at **Another server**.

---

## Paghahanda ng mga File mula sa Ibang Platform {#preparing-files-from-other-platforms}

I-export ang bawat uri ng datos sa CSV o Excel, pagkatapos piliin nang sabay-sabay ang lahat ng file sa Hakbang 1. Maaaring nasa anumang ayos ang mga column, pero panatilihin ang header row at ang mga ID column. Para mag-import ng mga larawan, magdagdag ng zip ng mga larawang pinangalanan ayon sa ID ng bawat tao.

| Platform | Ano ang i-export |
|---|---|
| Breeze | **People**, **Tags**, **Contributions**, at **Notes**, mula sa export page sa **Settings**. Panatilihin ang mga file name ng Breeze, dahil nakikilala ang mga tag sa pamamagitan ng mga ito. |
| Planning Center | Isang People list (o lahat) bilang CSV, kasama ang mga column na **Person ID** at **Household**. Mga donasyon bilang CSV, kasama ang **Person ID** ng donor. |
| Tithe.ly | People, at mga transaksyon na may mga column na name, email, date, amount, at fund. |
| CCB / Pushpay | Individuals at ang **Transaction Detail** report, bawat isa kasama ang individual at family ID. Mula sa Pushpay Giving, i-export ang **Transactions** kasama ang mga pangalan at email ng nagbabayad. |
| Elvanto | Isang people report na may **Member ID** at mga family column, at ang **Transactions** report sa ilalim ng **Reports > Financial**. Itinutugma ang mga nagbibigay sa pamamagitan ng pangalan. |
| FellowshipOne | Report **P9400** para sa mga tao at **G1050** para sa giving. |
| Realm | Isang custom query bilang **Individual List (.csv)** kasama ang **Individual Id** at **Family Id**, at ang **Detailed Giving** report. |
| Servant Keeper | People at contributions sa Excel, na may **Individual ID** sa bawat isa at **Family ID** para sa people. Panatilihin ang **Account Name**, **Pay Type** at **Batch Date** para sa contributions. |
| ACS | **Advanced Export** para sa people, kasama ang **Individual ID** at **Family ID**, at ang **Gift Detail Listing** report. |
| ShelbyNext | **Export People to CSV** gamit ang **Full** field option, at giving gamit ang **User Id**. |
| Subsplash | **Transactions** mula sa **Giving**. Idinadagdag ang mga nagbibigay mula sa file na ito. |
| TouchPoint | Ang karaniwang Excel export para sa people, kasama ang **PeopleId** at **FamilyId**, at mga detalye ng donor o contributions. |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch, at iba pa | Isang people spreadsheet, gamit ang **Custom CSV / Excel**. Hindi kasama sa ChurchTrac ang mga pangalan ng column, kaya magdagdag muna ng header row. |

Itinutugma ang mga gift sa mga tao ayon sa ID, o ayon sa pangalan at email kapag walang ID. Idinadagdag ang donor na may pangalan na wala sa people file. Nilalaktawan ang mga bayad na failed, voided, at refunded. Nakalista sa preview ang lahat ng nilaktawan.

:::warning
Hinahayaan ka ng mga platform na ito na piliin kung aling mga column ang ie-export, at maaari itong baguhin anumang oras. Ihambing ang bilang ng tao at ang **Giving summary** sa preview sa dati mong sistema bago ka mag-transfer.
:::

---

## Pagkatapos ng Import {#after-importing}

Kapag tapos na ang transfer, maglaan ng ilang minuto para i-verify ang iyong datos:

1. Tingnan ang pahinang [People](../people/adding-people.md) at suriin nang mabilisan ang ilang profile.
2. Kumpirmahing tama ang mga pangalan, email, numero ng telepono, at address.
3. Suriin na buo pa ang mga ugnayan ng household. Napapanatili ang household role ng bawat tao (Head, Spouse, Child, o Other) kapag mayroon nito ang source: isang B1 Backup, ang column na **householdRole** sa B1 Import Zip, ang **Family Role** sa Breeze o Tithe.ly, ang **Family Position** sa CCB / Pushpay, at ang column na imamapa mo sa **Household Role** sa Custom CSV / Excel file. Ang mga tungkulin tulad ng "Head of Household", "Primary", "Wife", o "Son" ay ikino-convert sa katugmang role ng B1. Ang mga taong walang role sa file ay itinatakda sa **Other**, maliban na ang batang minarkahan bilang bata sa export ay mananatiling child; maaari mong palitan ang role mula sa household ng tao sa pahinang [People](../people/adding-people.md#managing-households).
4. Suriin ang anumang na-import na group at mga tala ng giving.

Kung makakita ka ng problema, maaari mong i-edit ang mga indibidwal na profile mula sa pahinang People. Maaari mo ring patakbuhin muli ang transfer tool para [i-export ang iyong datos](exporting-data.md) bilang backup.

Kung pumalya mismo ang import -- maling file, maling na-map na column, o mga taong dalawang beses pumasok -- maaari mong i-undo ang buong import sa loob ng 30 araw. Bawat import sa **B1 Database** ay naitatala bilang batch na pinangalanang *Import from `<source>` `<date>`* sa ilalim ng **Settings > Batches** sa B1 Admin; i-click ang **Undo** dito para alisin ang lahat ng ginawa ng import, pagkatapos ayusin ang iyong file at patakbuhin muli ang import. Nananatili ang mga talaang na-edit ng sinuman mula nang mag-import. Tingnan ang [Batches](../settings/batches.md).

Habang nakikita pa ang mga resulta ng import, mayroon ding button na **Undo Import** ang B1 Transfer na nagbubura sa mga record na nagawa ng import, kasama ang anumang na-edit mo na mula noon. Kung pinagsama ng import ang mga field sa mga umiiral nang tao, ang button ay nagsasabing **Undo changes**; babalik lamang sa dating value ang mga field na iyon kung walang nagbago sa mga ito mula noon. Huwag ding i-undo ang batch ng parehong import sa ilalim ng **Settings > Batches**. Kung hindi makumpirma ng B1 na nabura ang ilan sa mga ito, sasabihin ng tool kung ilan. I-click muli ang **Undo Import** para subukang muli ang mga iyon lamang.
