---
title: "Paghahanap ng Mga Tao"
description: "Hanapin ang mga tao sa People directory ng B1 Admin ayon sa pangalan, mag-sort at pumili ng column sa table view, gumawa ng filter gamit ang Advanced Search, at i-export ang mga tugma sa CSV."
---

# Paghahanap ng Mga Tao

<div class="article-intro">

Ipinapakita ng **People** page ang directory ng simbahan mo bilang listahan ng mga household na maaaring hanapin, o bilang table na maaaring i-sort ng mga indibidwal na tao. Mabilis mong mahahanap ang sinumang kasapi ng kongregasyon, mapipili kung anong impormasyon ang ipapakita, at maie-export ang iyong mga resulta. Mahalaga ang mabilis na paghahanap sa pang-araw-araw na pamamahala ng simbahan, gaya ng pag-follow up sa mga bisita, paghahanda ng listahan ng kontak, at pamamahala ng member record.

</div>

## Training Video

<YouTube id="-hl-gpqbYLk" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng aktibong B1 Admin account na may pahintulot na tingnan ang mga tao. Tingnan ang [Roles & Permissions](roles-permissions.md) kung hindi ka sigurado sa iyong antas ng access.
- Dapat may laman ang directory ng simbahan mo. Kung wala ka pang naidadagdag na tao, tingnan ang [Adding People](adding-people.md) o [Importing Data](importing-data.md).

</div>

## Mga Household at Table View

Inililista ng People page ang directory mo ayon sa **household**, nakaayos nang alpabeto. Ipinapakita ng bawat row ang mga larawan ng household, pangalan nito (halimbawa, "The Smith Family"), at ang mga pangalan ng lahat ng nasa loob nito. I-click ang isang household para buksan ang profile ng head of household, o i-click ang pangalan ng sinumang miyembro para buksan ang taong iyon. Sa itaas ng listahan, may bilang na nagpapakita kung ilang household at tao ang kasalukuyang nakikita.

Gamitin ang **View as** toggle sa itaas ng listahan para lumipat sa pagitan ng **Households** at **Table**. Naglilista ang **Table** view ng isang tao sa bawat row, at dito ka maaaring mag-sort at pumili ng column (tingnan sa ibaba). Tinatandaan ng B1 ang pinili mo sa device na iyon.

Sa **Table** view, lumalabas sa ilalim ng pangalan ng tao ang kanyang membership status, at ang bawat isa sa pitong status ay may sariling kulay, ang parehong kulay na ginagamit sa profile ng tao. Ang sinumang may household role na **Child** ay nagpapakita rin ng **Child** tag sa tabi ng status. Para markahan ang isang tao bilang bata, itakda ang kanyang role sa [household panel](./adding-people.md#managing-households) sa kanyang profile.

Bilang default, inilo-load ng page ang unang bahagi ng directory mo. Kung mas marami ka pang tao, i-click ang **Show All Members** sa ilalim ng listahan para i-load ang lahat.

### Mga Inactive at Deceased na Tao

Ang mga taong may membership status na **Inactive** o **Deceased** ay hindi kasama sa People page bilang default, para ang listahan ay nagpapakita ng mga taong kasalukuyan mong kinakausap. Para makita sila, i-on ang **Include inactive and deceased** sa tabi ng **View as** toggle. Tinatandaan ng B1 ang setting na ito sa device na iyon.

Kapag hindi kasama sa paghahanap ang mga tugmang inactive o deceased na tao, may linyang nasa itaas ng resulta na nagsasabi nito, halimbawa **3 inactive or deceased people also match**. I-click ang **Show** para isama sila. Ang paghahanap o naka-save na listahan na nagfi-filter mismo ayon sa membership status, gaya ng listahang **Inactive**, ay laging nagpapakita ng mga status na hinihingi nito.

## Mabilisang Paghahanap

Hinahayaan ka ng kahon na **Find a household or person** sa itaas ng People page na maghanap ng mga miyembro habang nagta-type:

1. I-click ang **search box** sa itaas ng People page.
2. Simulan ang pag-type ng pangalan.
3. Awtomatikong mag-fi-filter ang mga resulta habang nagta-type ka (may maikling pagkaantala na mga kalahating segundo para hindi tumakbo ang paghahanap sa bawat keystroke).
4. Ia-update ng listahan sa ibaba para ipakita lamang ang mga tugma.

I-click ang **Clear** (sa ilalim ng search box) para i-reset ang paghahanap at ipakitang muli ang buong directory.

:::tip
Hindi mo kailangang pindutin ang Enter. Awtomatikong tumatakbo ang paghahanap pagkatapos mong huminto sa pag-type.
:::

## Pag-sort ng Mga Resulta

Sa **Table** view, nakalista ang mga tao ayon sa last name, pagkatapos first name. Maaari mong i-sort ang directory sa ibang paraan sa pamamagitan ng pag-click sa anumang column header:

1. I-click ang **column header** (halimbawa, **Name** o **Email**) para i-sort ayon sa column na iyon.
2. I-click muli ang parehong header para baligtarin ang ayos.

Ang unang pag-click ay nag-aayos ng column nang pataas (A hanggang Z, pinakabata hanggang pinakamatanda, pinakaunang petsa muna), at ipinapakita ng arrow sa tabi ng header ang direksyon. Ang mga taong walang halaga sa column na iyon ay laging nasa dulo ng listahan. Pinapadali nitong mahanap ang mga tao ayon sa alpabeto, edad, o anumang nakikitang column. Tinatandaan ng B1 ang sort sa device na iyon, kaya mananatiling ganoon ang ayos ng table pagkatapos mong i-refresh ang page o bumalik mamaya.

## Pag-customize ng Mga Column {#customizing-columns}

Hindi kailangang lahat ng impormasyon ay nakikita nang sabay-sabay. Maaari mong piliin kung aling mga column ang lalabas sa table:

1. I-click ang icon na **Select columns** sa header ng People page. (Para sa **Table** view ang mga column, kaya ang pag-check ng column ay naglilipat din ng page sa **Table** view.)
2. Lagyan ng check o alisin ang check sa mga column para ipakita o itago ang mga ito. Ang **Standard** tab ay nag-aalok ng:
   - **Photo** at **Display Name** (nakikita bilang default)
   - **Last Name**, **First Name**, at **Middle Name**
   - **Address**, **City**, **State/Province**, at **Zip/Postal**
   - **Primary Email** at **Primary Phone** (ang mobile number, o ang home o work number kapag walang mobile)
   - **Birth Date**, **Birthday (No Year)**, at **Age**
   - **Gender**, **Grade**, **School**, **Membership Status**, **Donor Number**, **Campus**, **Marital Status**, at **Anniversary**
   - **Name Tag Notes**
   - **Date Added** -- kailan ginawa ang record ng tao
   - **Has Login**, **Login Email**, at **Login Created** -- kung may B1 account ang tao, ang email na ginagamit niya sa pag-sign in, at ang petsa kung kailan niya ginawa ang account, na maaaring mas maaga kaysa sa araw na sumali siya sa simbahan mo (available lamang kung may pahintulot kang tingnan ang mga tao)
   - **Delete Option** -- nagdaragdag ng delete icon sa bawat row (iniaalok lamang kung kaya mong mag-edit ng tao)
   Hindi naka-check ang **Donor Number** bilang default. I-on ito kung nagnunumero ng mga nagbibigay ang simbahan mo, at i-click ang header nito para i-sort ayon dito.
3. Agad na ina-update ng table ang ipinapakita ayon sa iyong pinili. I-click ang **Done** (o **Close**) para isara ang **Select Columns** dialog. Tinatandaan ng B1 ang mga column mo sa device na iyon.

### Pagpapakita ng Custom Fields bilang Column {#showing-custom-fields-as-columns}

May dalawang tab ang column chooser: ang **Standard** ay naglalaman ng mga built-in na column na nakalista sa itaas, at ang **Custom** ay naglalaman ng mga [Custom Fields](../settings/custom-fields.md) ng simbahan mo, kasama ang mga tanong mula sa anumang People form. Lagyan ng check ang isang custom field sa **Custom** tab para idagdag ito bilang column, at lalabas ang halaga ng bawat tao para sa field na iyon sa table. Ipinapakita ang mga halaga sa parehong paraan gaya ng sa profile ng tao — ang Yes/No field ay nagpapakita ng *Yes* o *No*, ang Multiple Choice field ay nagpapakita ng label ng opsyon, at ipinapakita ang mga petsa bilang maikling petsa. Ang mga taong walang halaga para sa field ay nagpapakita ng blangkong cell.

## Pag-export ng Mga Resulta ng Paghahanap

Maaari mong i-download ang kasalukuyang resulta ng paghahanap bilang CSV file anumang oras:

1. Maglapat ng anumang paghahanap o filter na gusto mo.
2. I-click ang **Export** button sa header ng People page.
3. Dina-download ang CSV file sa computer mo, handa nang buksan sa Excel, Google Sheets, o anumang spreadsheet application.

Para sa karagdagang detalye tungkol sa pag-export, tingnan ang [Exporting Data](./exporting-data.md).

:::tip
Para sa mas advanced na query — gaya ng paghahanap sa lahat ng hindi dumalo sa nakaraang tatlong buwan — subukan ang [AI Search](./ai-search.md) na feature, na hinahayaan kang maghanap gamit ang mga tanong sa simpleng wika.
:::

## Advanced Search {#advanced-search}

Hinahayaan ka ng Advanced Search na gumawa ng eksaktong filter sa pamamagitan ng pagsasama-sama ng mga kondisyon. Buksan ito sa pag-click sa **Advanced** sa ilalim ng search box sa People page, pagkatapos palawakin ang isang kategorya at lagyan ng check ang mga field na gusto mong i-filter (maaari mong i-click ang pangalan ng field o ang checkbox nito), pumipili ng operator at halaga para sa bawat isa. Kabilang sa mga kategorya ang **Names**, **Demographics** (kasama ang **Grade** at **School**), **Contact Information**, **Membership & Groups** (membership status, campus, date added, has login, group membership, at group category), **Activity** (donations at attendance), at **Custom Fields**.

Walang search button: awtomatikong nag-u-update ang mga resulta mga kalahating segundo pagkatapos mong baguhin ang filter, at dapat tumugma ang mga tao sa bawat filter na may check. Lumalabas bilang chip sa itaas ng mga kategorya ang mga filter na nakabukas — i-click ang **x** sa chip para alisin ang filter na iyon, o ang **Clear All** para alisin silang lahat. I-click muli ang **Advanced** para itago ang panel.

Hinahayaan ka ng **Membership Status** na pumili ng maraming status nang sabay. Piliin ang **is any of** para hanapin ang mga taong may alinman sa mga naka-check na status (halimbawa, Members at Regular Attendees nang magkasama), o **is none of** para hanapin ang lahat maliban sa mga status na iyon (halimbawa, lahat ng hindi Visitor). Gumagana ang **Grade** sa parehong paraan, na may **is any of** / **is none of** at listahan ng mga grade; ang **School** ay text filter.

Ang **Group Category** (sa ilalim ng **Membership & Groups**, pagkatapos mismo ng **Group Member**) ay naghahanap ng lahat ng nasa anumang group ng isang kategorya. Pumili ng kategorya, gaya ng Homegroups, na may **is member of**, o gamitin ang **is not member of** para hanapin ang mga taong wala sa mga group na iyon. Lumalabas lamang ito kung kaya mong tingnan ang group members at may mga kategorya ang mga group ng simbahan mo. Hindi nakalista bilang kategorya ang mga ministry team.

Ang **Birth Month** at **Anniversary Month** ay may opsyong **This month**. Ang [naka-save na listahan](./lists.md) na gumagamit nito ay laging sumusunod sa kalendaryo, kaya ang listahang "Birthdays this month" ay nagpapakita ng mga kaarawan sa Disyembre tuwing Disyembre nang hindi ito kinakailangang i-edit.

Para makahanap ng mga bagong tao, buksan ang **Membership & Groups** at lagyan ng check ang **Date Added**. Nagsisimula ito sa **in the last N days** na may nakalagay na 30, kaya madali mong mahahanap ang lahat ng naidagdag sa nakaraang buwan sa isang click; baguhin ang bilang ng araw, o lumipat sa *equals / after / before* para pumili ng petsa. Nag-aalok din ng **in the last N days** ang **Birth Date** at **Anniversary**. Naitatala lamang ang Date Added para sa mga taong ginawa mula huling bahagi ng Oktubre 2026; ang mga naunang naidagdag ay walang petsa, kaya hindi sila mahahanap ng filter na ito.

Ang **Has Login** (sa ilalim ng **Membership & Groups**) ay naghahanap ng mga taong may B1 account (**Yes**) o wala pa nito (**No**). I-save ang **No** na search bilang [List](./lists.md) para masubaybayan kung sino pa ang kailangang bigyan ng imbitasyon. Lumalabas lamang ito kung may pahintulot kang tingnan ang mga tao.

### Paghahanap ng Mga Taong Hindi Nagbigay

Sa ilalim ng **Activity**, lagyan ng check ang **Member Donations** at i-click ang **Configure**. Sa **Type** box, piliin ang:

- **has donated (in general)** o **has donated to** (pumili ng **Fund**) para hanapin ang mga nagbibigay, o
- **has not donated (in general)** o **has not donated to** (pumili ng **Fund**) para hanapin ang mga taong walang regalo sa saklaw.

Itakda ang mga petsang **From** at **To** at i-click ang **Save**. Ang filter chip ay nagbabasang *Not donated: ...* para sa mga pagpipiliang "has not". Maaari mo itong i-save bilang buhay na [List](./lists.md), halimbawa "Regular attendees who haven't given this year." Lumalabas ang **Member Donations** lamang para sa staff na kayang tingnan ang donations.

Inililista ng kategoryang **Custom Fields** ang mga [Custom Fields](../settings/custom-fields.md) ng simbahan mo — ang mga field ng tao na tinutukoy ng simbahan mo sa isang [customization pack](../settings/customizations.md) para subaybayan ang sarili nitong impormasyon (gaya ng petsa ng pag-expire ng background check). Tumutugma ang mga operator na iniaalok sa uri ng bawat field: sinusuportahan ng text field ang *contains / equals / starts with / ends with*, sinusuportahan ng number field ang mga comparison operator, sinusuportahan ng date field ang *equals / after / before*, at hinahayaan ka ng Yes/No at Multiple Choice field na pumili ng halaga. Anumang field na maaari mong i-filter dito ay maaaring i-save bilang buhay na [List](./lists.md).

## Posibleng Duplicate {#possible-duplicates}

Nakikita ng staff na maaaring mag-edit ng tao ang button na **Possible duplicates** sa hanay ng mga naka-save na listahan, sa tabi ng **Everyone**. I-click ito para makita ang mga pares ng record na maaaring iisang tao. Inililista ng B1 ang dalawang tao bilang posibleng duplicate kapag magkapareho ang first name at ang email o phone number, o magkapareho ang first name, last name, at birth date. (Hindi sapat ang shared home phone o email lamang, kaya hindi nakalista ang mag-asawa at mga anak.)

Ipinapakita ng bawat pares ang pangalan, email, phone, birth date ng dalawang tao, at ang petsang **Added**, kasama kung ano ang tugma nila (halimbawa, *Same email, phone*). I-click ang pangalan para buksan ang record ng taong iyon.

1. I-click ang **Merge** sa tabi ng isang pares.
2. Bubukas ang merge dialog na ang record na unang naidagdag ang nakatakdang panatilihin (kung ang isa sa pares ay sarili mong record, ang sa iyo ang pananatilihin).
3. Resolbahin ang mga field kung saan nagkakaiba ang dalawang record, pagkatapos i-click ang **Confirm**.

Ang pagsasama ay naglilipat ng lahat mula sa kabilang record papunta sa pananatilihin mo. Muling ilo-load ang listahan kapag natapos ang pagsasama. Kung walang nakitang pares, sasabihin ng page na "No possible duplicates found". I-click ang **Everyone** para bumalik sa directory mo.

:::tip
Pagkatapos ng malaking [import](./importing-data.md), i-check ang **Possible duplicates** para mahuli ang mga taong pumasok nang dalawang beses. Para pigilan ang mga bagong duplicate habang naidaragdag sila, tingnan ang [Duplicate Warnings](./adding-people.md#duplicate-warnings).
:::

## Pag-save ng Mga Paghahanap bilang Listahan

Pagkatapos magpatakbo ng paghahanap na nagbabalik ng kahit isang tao, lalabas ang button na **Save as List** sa header ng People page (para sa staff na maaaring mag-edit ng tao). I-click ito para i-save ang kasalukuyang query sa ilalim ng pangalan at opsyonal na kategorya, para mabilis mo itong mai-load muli sa mga susunod na session. Tingnan ang [Saved Lists](./lists.md) para sa buong detalye.
