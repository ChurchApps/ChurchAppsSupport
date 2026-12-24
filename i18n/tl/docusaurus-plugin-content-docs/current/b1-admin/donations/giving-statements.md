---
title: "Mga Giving Statement"
description: "Gumawa ng taunang giving statement para sa bawat donor sa B1 Admin, pagkatapos i-download ang mga ito bilang CSV file o i-print para ipadala sa koreo na may tax-deductible na kabuuan."
---

# Mga Giving Statement {#giving-statements}

<div class="article-intro">

Sa pagtatapos ng bawat taon, kailangan ng iyong mga donor ng buod ng kanilang tax-deductible na giving para sa kanilang talaan. Ginagawang madali ng B1 Admin ang paggawa ng mga statement na ito para sa lahat ng donor nang sabay-sabay, na nakakatipid ng maraming oras sa manu-manong trabaho.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Tiyaking tama ang pagkakamarka ng iyong [mga fund](funds.md) bilang **Tax Deductible** -- tanging ang mga donasyon sa tax-deductible na fund ang lumalabas sa mga statement
- Siguraduhing naitala na ang lahat ng donasyon [sa pamamagitan ng pagtatala](recording-donations.md) at na-import na ang anumang online transaction [mula sa Stripe](stripe-import.md)
- Kailangan mo ang **View Donation Summaries** para buksan ang page at ang **View Donations** para mai-load ang mga handog ng taon; ang pagbabago ng mga setting ng statement ay nangangailangan ng **Edit Settings**

</div>

## Pagpunta sa Giving Statements {#accessing-giving-statements}

1. Sa **B1 Admin**, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas) at i-expand ang **Donations**.
2. I-click ang **Giving Statements**. Bubukas ang **Batch Giving Statements** page.

## Paggawa ng Mga Statement {#generating-statements}

1. Sa **Select Year** panel, piliin ang **Year** mula sa dropdown. Maaari mong piliin ang kasalukuyang taon o alinman sa limang nakaraang taon. Kung hindi nagsisimula sa Enero ang statement year mo (tingnan ang [Statement Year Start Month](#statement-year-start-month)), ipinapakita ng bawat opsyon ang buong panahon, gaya ng "July 2025 – June 2026".
2. Tanging ang mga donasyong may petsa sa statement year na iyon (Enero 1 hanggang Disyembre 31 maliban kung binago mo ang buwan ng simula) ang kinukuha ng pahina, kaya mabilis itong bumubukas kahit maraming taon na ng kasaysayan ng giving ang iyong simbahan. Kapag pumili ka ng ibang taon, nire-refresh ang buod gamit ang mga donasyon ng taóng iyon. Ang **Summary** panel sa ibaba ng taon ay nagpapakita ng estadistika para sa taóng iyon, binibilang ang parehong handog na kasama sa mga statement (hindi kasama ang mga handog na para lamang sa non-deductible na fund):
   - **Total Donors** -- ang bilang ng mga taong nagbigay
   - **Total Donations** -- ang bilang ng indibidwal na talaan ng donasyon
   - **Total Amount** -- ang pinagsamang halaga ng kanilang giving

## Pag-download ng Mga Statement {#downloading-statements}

Nagbibigay ang **Download Options** panel ng dalawang opsyon para maibigay sa iyong mga donor ang kanilang mga statement:

### I-download bilang CSV Files {#download-as-csv-files}

Sa ilalim ng **Individual CSV Files**, i-click ang **Download ZIP** (ipinapakita ng button ang bilang ng mga file) para i-download ang ZIP file na naglalaman ng hiwalay na CSV file para sa bawat donor. Kapaki-pakinabang ito kung gusto mong i-email nang isa-isa ang mga statement o i-import ang mga ito sa ibang sistema.

Ang ZIP ay pinangalanang `giving_statements_2026.zip`. Sa loob, ang bawat file ay pinangalanang `LastName_FirstName_<person id>_2026_donations.csv` at may isang row para sa bawat fund na pinagbigyan ng donor sa bawat handog, na may mga column na `amount`, `donationDate`, `fundName`, `method`, `methodDetails`, at `memo`. Hindi kasama rito ang mga internal note. Ang mga anonymous na handog ay walang donor at wala sa ZIP.

### I-print ang Lahat ng Statement {#print-all-statements}

Sa ilalim ng **Printable Statements**, i-click ang **Print All** (ipinapakita ng button ang bilang ng mga statement) para buksan sa iyong browser ang printable na view ng statement ng bawat donor para sa napiling taon. Habang nag-l-load, makikita mo ang "Loading statements..."; pagkatapos, i-click ang **Print** sa kanang itaas (o gamitin ang print function ng iyong browser) para ipadala ang mga ito sa printer, o ang **Close** para bumalik. Nagsisimula ang bawat statement sa bagong pahina para handa nang tiklupin at ipadala sa koreo, at nakaayos ang mga statement ayon sa apelyido ng donor, saka ayon sa pangalan. Kapag nagsara na ang print dialog, awtomatikong bumabalik ang pahina sa Giving Statements.

Kung nag-upload ka ng **Light Background Logo** sa ilalim ng [Website > Appearance](../website/appearance.md), ito ay ipi-print sa gitna ng itaas ng bawat statement, sa itaas ng pamagat ng statement. Nalalapat ito sa **Print All**, sa statement ng isang donor na naka-print mula sa kanyang record, at sa mga statement na sariling iprint ng mga miyembro mula sa **Giving** page ng B1.church.

:::tip
Patakbuhin ang iyong mga statement nang maaga sa Enero habang sariwa pa ang iyong mga talaan. Suriing mabuti na tama ang pagkakamarka ng iyong mga fund bilang tax-deductible bago gumawa ng mga statement -- tanging ang mga donasyon sa tax-deductible na fund ang kasama.
:::

:::info
Ang mga giving statement ay kinabibilangan lamang ng mga donasyong itinalaga sa mga fund na may naka-enable na **Tax Deductible** setting. Kung hindi markado ang isang fund bilang tax-deductible, hindi lalabas sa statement ang mga donasyon nito. Maaari mong pamahalaan ang setting na ito sa pahinang [Funds](funds.md).
:::

## Ano ang Nasa Statement {#whats-on-a-statement}

Pareho ang layout ng bawat statement -- mula sa **Print All**, sa **Statement** ng isang donor sa kanyang [person record](person-giving.md#the-giving-view), o sa isa na iniimprenta ng miyembro sa B1.church:

1. Ang logo ng iyong simbahan (kung na-upload) at ang pamagat na **2026 Annual Giving Statement**, ang linya ng panahon ("Period: Jan 1 - Dec 31, 2026", o ang eksaktong petsa para sa statement year na hindi nagsisimula sa Enero), at ang petsa at oras ng pag-isyu.
2. **Donor Information** -- pangalan ng donor, address, mobile phone, email, at **Donor Number** kapag mayroon -- katabi ng **Organization**, ang pangalan at address ng iyong simbahan (o ang **Organization Address** at **Tax ID** mula sa mga setting ng statement).
3. Para sa mga format ng Canada, Australia, at New Zealand, ang opisyal na block ng resibo.
4. **Statement Summary** -- ang halagang **Total Contributions** at talahanayang **Fund Breakdown** ng kabuuang ibinigay sa bawat fund.
5. **Contribution Details** -- bawat handog na may **Date**, **Method**, **Fund**, **Memo** (lumilitaw lamang kapag may memo ang kahit isang handog), at **Amount**, na nagtatapos sa row na **Total Contributions**.
6. **Pledge Progress** -- para lamang sa mga donor na may [campaign](campaigns.md) pledge o handog sa campaign fund: bawat **Campaign** na may halagang **Pledged**, halagang **Given**, at **Status** ng pledge.
7. Isang **Note** na nagsasabing buod ang statement ng mga handog na natanggap sa loob ng taon, ang tax disclaimer, at ang iyong **Giving Note** kung nakatakda mo ito.

Ganap na hindi kasama ang handog na napunta lamang sa mga non-deductible na fund. Ang handog na hinati sa deductible at non-deductible na fund ay nakalista sa dalawang linya, at sa mga format ng bansa, iniuulat nang hiwalay ang non-deductible na bahagi bilang "Gifts not eligible for a tax receipt".

## Mga Setting ng Statement {#statement-settings}

I-click ang **Statement format** sa itaas ng Giving Statements page, o pumunta sa **Settings** at i-click ang edit sa seksyong **Giving**. Nasa ilalim ng **Fees & statements** ang mga field ng statement. I-click ang **Save** kapag tapos ka na. Nalalapat ang mga setting na ito sa **Print All**, sa statement ng isang donor na naka-print mula sa kanyang record, sa mga resibo ng isang handog, at sa mga statement na iniimprenta ng mga miyembro mula sa B1.church.

### Tax ID at Organization Address {#tax-id-and-organization-address}

Sa **Standard** format, punan ang **Tax ID** (iyong EIN o ibang tax number) at ang **Organization Address** para ma-print ang mga ito sa bawat statement at resibo:

- Pumapalit ang **Organization Address** sa address ng simbahan mula sa iyong church profile sa kahon ng Organization sa itaas ng statement. Iwanang blangko para gamitin pa rin ang address ng church profile.
- Lumalabas ang **Tax ID** sa ilalim ng address bilang "Tax ID: ..." Kung iiwanang blangko, walang linya ng Tax ID na ipi-print.

Para sa mga format ng Canada, Australia, at New Zealand, may label ang parehong kahon ayon sa registration number ng bansa, at parehong value ang ipi-print sa opisyal na block ng resibo (tingnan sa ibaba).

### Tax Disclaimer {#tax-disclaimer}

Nagtatapos ang bawat statement sa karaniwang pangungusap na ang iyong simbahan ay isang rehistradong non-profit at walang kapalit na produkto o serbisyo ang ibinigay kapalit ng mga handog maliban sa mga intangible na benepisyong panrelihiyon. Para gamitin ang sarili mong pananalita, i-type ito sa **Tax Disclaimer**. Papalitan ng iyong teksto ang karaniwang pangungusap sa mga statement at resibo. I-type ang `{churchName}` kung saan mo gustong ilagay ang pangalan ng iyong simbahan. Iwanang blangko ang kahon para gamitin ang karaniwang wording.

Plain text ang pag-print ng disclaimer, at pinananatili ang mga line break. Sa resibo ng isang handog, sinusunod nito ang parehong patakaran ng karaniwang pangungusap: aalisin ito kapag may bahagi ng handog na napunta sa fund na hindi tax-deductible.

### Buwan ng Simula ng Statement Year {#statement-year-start-month}

Kung hindi sumusunod sa kalendaryo ang iyong tax o fiscal year, itakda ang **Statement Year Starts In** sa unang buwan nito, halimbawa **July** para sa taong Hulyo hanggang Hunyo. Nagsisimula ito sa **January**, at walang pagbabago sa mga simbahang iiwan ito roon.

Kapag ibang buwan ang napili:

- Ang statement year ay pinangalanan ayon sa taóng nagsisimula ito. Sa simulang Hulyo, ang "2025" ay sumasaklaw sa Hulyo 1, 2025 hanggang Hunyo 30, 2026, at ipinapakita bilang "2025–2026".
- Ang pamagat ng statement ay "2025–2026 Annual Giving Statement" at ang linya ng panahon ay nagpapakita ng eksaktong petsa, gaya ng "Period: Jul 1, 2025 - Jun 30, 2026".
- Ang listahang **Year** sa pahinang ito, ang year buttons sa giving view ng isang tao sa **People**, ang listahang **Member Giving History**, at ang history at mga statement ng mga miyembro sa B1.church ay gumagamit ng mga statement year na ito.

Hindi naaapektuhan ang mga resibo ng isang handog, dahil sakop lamang nila ang iisang handog.

## Donor Numbers sa Mga Statement {#donor-numbers-on-statements}

Kung may **Donor Number** ang isang tao sa kanyang [person record](../people/adding-people.md), ipi-print ito sa ilalim ng pangalan at address niya bilang "Donor Number: ..." sa kanyang statement, sa **Print All**, at sa mga resibo ng isang handog. Makikita rin ito ng mga miyembro sa mga statement na iniimprenta nila mula sa B1.church. Ang mga taong walang donor number ay ipi-print gaya ng dati.

## Mga Memo ng Handog sa Mga Statement {#gift-memos-on-statements}

Ipinapakita ng bawat statement ang bawat handog kasama ang petsa, paraan, fund, at halaga nito. Kapag may **Memo** ang kahit isang handog sa isang statement, idinadagdag ang column na **Memo** pagkatapos ng fund para makita ng donor kung para saan ang bawat handog. Ang mga statement na walang memo ay nananatili sa apat na column na layout. Ang **Notes** ng handog ay para sa loob lamang at hindi kailanman lumalabas sa statement. Ang mga CSV file sa ZIP ay may kasamang memo bilang huling column nito.

Para ilagay ang layunin sa statement, ilagay ito bilang **Memo** ng handog kapag [itinatala ang donasyon](recording-donations.md), o bigyan ito ng sariling [fund](funds.md) kung gusto mo itong i-total nang hiwalay.

## Mga In-Kind na Handog sa Statements {#in-kind-gifts}

Ang in-kind na handog na [itinala nang walang halaga](recording-donations.md#in-kind-gifts) ay nakalista kasama ang item nito sa column na **Method** ("In-Kind - Upright piano") at walang laman na **Amount**. Wala itong idinadagdag sa **Total Contributions**, at ang fund na tumanggap lamang ng ganitong mga handog ay hindi isinasama sa **Fund Breakdown**. Pareho ang paraan ng pag-print sa mga resibo ng isang handog at sa statement na ipina-print ng miyembro sa B1.church. Sa mga CSV file sa ZIP, 0 ang halaga at nasa column na `methodDetails` ang item. Ang in-kind na handog na itinala na may halaga ay nagpi-print ng halagang iyon at binibilang sa mga kabuuan.

## Mga Format ng Resibo para sa Canada, Australia at New Zealand {#receipt-formats-for-canada-australia-and-new-zealand}

Maaaring lumipat ang mga simbahang nasa labas ng United States sa opisyal na layout ng resibo ng kanilang bansa. Buksan ang [statement settings](#statement-settings) at itakda ang **Statement Format** (na nagsisimula sa **Standard**) sa **Canada - CRA official receipt**, **Australia**, o **New Zealand**, pagkatapos punan ang mga field para sa format na iyon: ang iyong registration number (**CRA Registration Number**, **ABN**, o **NZ Charity Registration Number**), **Organization Address**, **Authorized Signatory Name**, at para sa Canada, ang **City of Issue**. I-click ang **Save**.

Pagkatapos, dadalhin ng mga statement ang wording na inaasahan ng iyong tax authority (para sa Canada, "Official Receipt for Income Tax Purposes" na may CRA reference), numero ng resibo sa anyong `YEAR-DONORID`, ang eligible na halaga na binibilang mula sa tax-deductible na fund lamang, at hiwalay na linya para sa anumang handog sa non-deductible na fund. Ganoon din ang block ng resibong makikita ng mga donor kapag sila mismo ang nag-print ng kanilang statement mula sa B1.church.

## Ano ang Nakikita ng Mga Miyembro sa B1.church {#what-members-see-in-b1church}

Kinokontrol ng parehong seksyong **Giving** ng settings kung ano ang makikita ng mga miyembro sa sarili nilang giving page sa B1.church:

- Pinipili ng **Member Giving History** kung aling mga taon ang makikita ng mga miyembro. Ang **All years** ang default. Ang **Through 2025** (o anumang ibang taon, na ipinapakitang **Through 2025–2026** kapag hindi nagsisimula sa Enero ang [statement year](#statement-year-start-month) mo) ay titigil sa taóng iyon, kaya hindi makikita o maipi-print ng mga miyembro ang mas huling taon hanggang payagan mo ito. Gamitin ito para pigilan muna ang kasalukuyang taon habang tinatapos mo ang mga pagwawasto at refund. Inaalis ng **Hidden** nang buo ang giving history, taunang kabuuan, at pag-print ng statement. Makakapagbigay pa rin ang mga miyembro.
- Ang **Giving Note** ay maikling mensaheng ipinapakita sa giving page at giving history ng miyembro, at ipinapi-print sa ibaba ng bawat giving statement, kasama ang mga statement na iniimprenta mo rito. Gamitin ito para sa mga bagay tulad ng iyong refund policy.

Mga pagbabago lamang sa nakikita ng mga miyembro ang ginagawa ng mga setting na ito. Maaari mo pa ring i-print ang anumang taon mula sa pahinang ito.

## Mga Susunod na Hakbang {#next-steps}

Kung kailangan mong suriin ang detalye ng donasyon bago gumawa ng mga statement, bisitahin ang pahinang [Donation Reports](donation-reports.md) o tingnan ang mga indibidwal na [batch](batches.md). Para i-print o i-reprint ang statement ng isang donor, buksan ang kanyang record at gamitin ang **Statement** sa giving view -- tingnan ang [Giving on a Person's Record](person-giving.md). Nakalista rin ang lahat ng setting ng statement sa [Giving Settings Reference](giving-settings.md#statement-fields).
