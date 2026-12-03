---
title: "Custom Fields"
description: "Subaybayan ang karagdagang detalye ng tao sa B1 Admin, gaya ng petsa ng pag-expire ng background check o laki ng t-shirt, sa mga custom field na naka-define sa isang customization pack, pagkatapos maghanap at mag-filter gamit ang mga ito."
---

# Custom Fields

<div class="article-intro">

Hinahayaan ka ng **Custom Fields** na subaybayan ang sarili mong impormasyon sa bawat talaan ng tao -- mga bagay na walang built-in na field sa B1, gaya ng petsa ng pag-expire ng background check, laki ng T-shirt, o status ng baptism class. Ide-define mo ang mga field ng tao sa isang [customization pack](./customizations.md), pagkatapos maglalagay ng value sa profile ng bawat tao at maghahanap o bubuo ng mga listahan gamit ang mga ito. Pinapalitan nito ang lumang paraan ng paggawa ng People form para lamang mag-imbak ng iisang custom na datos.

</div>

## Training Video {#training-video}

<YouTube id="yUfDEbp2HQ4" title="Custom Fields, Bulk Editing, at Exporting sa B1" next="Paggawa ng Groups at Pagdaragdag ng Members sa B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Custom Fields inilipat sa Customizations
Wala nang hiwalay na seksyong **Custom Fields** sa Settings ng B1 Admin, kaya nagpapakita ang video ng mas lumang screen. Ang mga person field ay ide-define na ngayon sa seksyong **Customizations**, katulad ng mga field sa grupo, pondo, donasyon, at iba pang record. Ang mga field na ginawa ng simbahan mo sa lumang screen ay inilipat na para sa iyo, kasama ang kanilang mga value, sa isang pack na pinangalanang **Custom Person Fields**. Ang mga lumang link sa **/settings/custom-fields** ay nagbubukas ng seksyong Customizations.
:::

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na **Edit Church Settings** para mabuksan ang Settings page, mag-publish ng customization pack, at mai-save ang listahan ng Titles. Ang pagpuno ng value sa isang tao ay nangangailangan ng permiso sa pag-edit ng **People**, at makikita ng sinumang may permiso sa pagtingin ng People ang mga value. Tingnan ang [Roles & Permissions](./roles-permissions.md).
- Pag-isipan kung ano ang gusto mong subaybayan at kung aling uri ang pinakaangkop (text, numero, petsa, oo/hindi, o pick-list) bago ka magsimula.

</div>

## Pagbubukas ng Customizations {#opening-customizations}

Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), piliin ang **Settings > Settings**, at i-click ang **Customizations** sa listahan sa kaliwa para mag-scroll sa seksyong iyon. Nakalista rito ang mga customization pack ng iyong simbahan, kasama ang bersyon ng bawat pack, switch na **Enabled**, at mga button para i-edit, tingnan ang history, i-download, o burahin ito. Nasa ibaba ng listahan ang card na **Titles** at ang switch na **Safe Mode**.

## Titles {#titles}

Ang card na **Titles** sa seksyong Customizations ay naglilista ng mga titulong lumalabas sa kahong **Title** kapag may idinadagdag o inie-edit na tao, sa B1 Admin at sa B1 app (ang profile editor at ang guest registration form). Nagsisimula ang listahan sa Mr, Mrs, Miss, Ms, Dr, Prof, Rev, at Pastor.

1. I-type ang isang title sa **New title** (hanggang 10 karakter), gaya ng *Deacon* o *Elder*, at i-click ang **Add Title**.
2. Para alisin ang isang title sa listahan, i-click ang **×** sa chip nito.
3. I-click ang **Save**. Kukumpirmahin ng mensaheng *Titles saved.* ang pagbabago. Kung idadagdag ang title na nasa listahan na, lalabas ang *That title is already in the list.*

:::tip
Tumatanggap pa rin ng pag-type ang kahong Title, kaya maaaring maglagay ang staff at mga miyembro ng title na wala sa listahan. Ang pag-alis ng title sa listahan ay hindi nagbabago sa mga taong mayroon na nito.
:::

## Pagdaragdag o Pagpalit ng Field {#adding-or-changing-a-field}

Ang mga field ng tao ay nasa JSON ng pack sa ilalim ng `objects.person.fields`. Bawat field ay may permanenteng `key`, isang `label` (ang pangalang makikita ng staff), at isang `type`:

| Uri | Ang hawak nito | Dating uri sa Custom Fields |
|---|---|---|
| `text` | Malayang maikling teksto | Textbox |
| `number` | Isang buong numero | Whole Number |
| `decimal` | Numerong maaaring may decimal | Decimal |
| `date` | Isang petsa ng kalendaryo | Date |
| `boolean` | Oo-o-hindi na sagot | Yes/No |
| `select` | Pick-list (ibigay ang mga opsyon nito sa `choices`) | Multiple Choice |

Ang pagdeklara ng field ay lumilikha lamang nito. Kailangan ding sabihin ng pack kung saan ito ipapakita (halimbawa sa mga detalye sa tabi ng contact information ng tao) at kung saan ito ie-edit (ang **Edit** form ng tao). Ipinaliliwanag ng [Customizations](./customizations.md) kung paano, kasama ang kumpletong halimbawang maaari mong kopyahin.

Para magdagdag ng field sa mga inilipat mula sa lumang screen:

1. Sa seksyong Customizations, i-click ang button na **Edit JSON** (lapis) sa pack na **Custom Person Fields**. Kung wala pang custom field ang simbahan mo, i-click ang **Add Pack** sa halip at magsimula sa starter pack o isa sa mga halimbawa.
2. Idagdag ang field sa `objects.person.fields`, pagkatapos idagdag ito sa `identity.details` slot ng `person.overview` at sa `custom.sections` slot ng `person.edit`, gaya ng pagkakalista ng mga umiiral na field doon.
3. Ayusin ang anumang error na ipinapakita ng editor (bawat isa ay tumuturo sa eksaktong lugar sa JSON), pagkatapos i-click ang **Publish**. May mensaheng magkukumpirma sa bagong bersyon.

Para palitan ang pangalan ng field, baguhin ang `label` nito, hindi ang `key`: ang mga value ay naka-imbak ayon sa key, kaya magsisimulang walang laman ang bagong key.

:::tip
Hindi mo kailangang isulat ang JSON mismo. I-**Download .json** ang pack, ibigay ang file at ang pahina ng [Customizations](./customizations.md) sa isang AI assistant, at ilarawan ang field na gusto mo. Idikit ang sagot nito sa editor, na sinusuri ito bago ma-publish ang anuman.
:::

## Pag-alis ng Field {#removing-a-field}

Burahin ang field sa pack (kasama ang mga lugar kung saan ito ipinapakita) at i-publish. Ina-archive ang field: nawawala ito sa mga profile, form, at paghahanap, pero nananatili ang mga value nitong naka-imbak. Gumagana rin nang ganoon ang pagbura ng buong pack: ina-archive ang mga field na tanging ang pack na iyon ang nag-define, at nananatili ang kanilang mga value. May version history ang bawat pack, kaya maibabalik ng **History / Rollback** ang dating bersyon.

## Paglalagay ng Value sa Isang Tao {#filling-in-values-on-a-person}

Lumalabas ang bawat field kung saan ito inilagay ng pack nito. Ang mga field na inilipat mula sa lumang Custom Fields screen ay nasa tabi ng mga built-in na detalye sa talaan ng bawat tao.

1. Buksan ang talaan ng tao sa **People**.
2. I-click ang button na **Edit** sa kaliwa ng profile, sa ilalim ng contact details ng tao.
3. Mag-scroll sa ibaba ng edit form at maglagay ng value para sa bawat field. Ipinapakita ng bawat field ang input na tumutugma sa uri nito -- date picker para sa date fields, oo/hindi na choice para sa yes/no fields, pick-list para sa pick-list fields, at iba pa.
4. I-click ang **Save**. Ise-save ang mga value ng custom field kasama ng iba pang detalye ng tao.

Pagbalik sa profile, anumang field na may value ay lumalabas sa ilalim ng contact details ng tao. Nakatago ang mga blangkong field.

:::tip
Ang klasikong gamit nito ay kaligtasan ng mga volunteer: gumawa ng **date** field na pinamagatang *Background check expires*, itala ang petsa ng bawat volunteer, pagkatapos bumuo ng [Saved List](../people/lists.md) na nagmamarka sa sinumang lampas na ang petsa.
:::

## Paghahanap at Pagbuo ng Listahan gamit ang Custom Fields {#searching-and-building-lists-on-custom-fields}

Ganap na nahahanap ang mga custom field:

1. Sa pahinang **People**, buksan ang [Advanced Search](../people/searching-people.md).
2. Palawakin ang kategoryang **Custom Fields**.
3. Lagyan ng check ang field na gusto mong i-filter, pumili ng operator, at maglagay ng value. Ang mga operator na inaalok ay tumutugma sa uri ng field:
   - **Textbox** -- contains, equals, starts with, ends with.
   - **Whole Number / Decimal** -- equals, greater than, greater than or equal, less than, less than or equal.
   - **Date** -- equals, after (greater than), before (less than).
   - **Yes/No** -- equals Yes o No.
   - **Multiple Choice** -- equals o contains isa sa mga pagpipilian.

I-save ang anumang paghahanap sa custom field bilang [List](../people/lists.md). Live query ang mga listahan, kaya tinitingnang muli ng listahang nakabatay sa *Background check expires is before today* ang bawat tao sa tuwing bubuksan mo ito -- walang manwal na pag-aalaga.

## Pagpapakita ng Custom Field bilang Column {#showing-a-custom-field-as-a-column}

Para makita ang mga value ng isang field para sa lahat nang sabay-sabay, idagdag ito bilang column sa pahinang **People**. Palitan ang **View as** sa **Table**, i-click ang icon na **Select columns** sa header ng pahina, lumipat sa tab na **Custom**, at lagyan ng check ang field. Lalabas ang value ng bawat tao sa sarili nitong column sa tabi ng mga built-in. Tingnan ang [Showing Custom Fields as Columns](../people/searching-people.md#showing-custom-fields-as-columns).

## Pag-export ng Custom Fields {#exporting-custom-fields}

Kasama sa button na **Export** sa pahinang **People** ang iyong mga custom field. Ang file na `people.csv` ay may isang column bawat field, nakalagay pagkatapos ng mga karaniwang column at may heading ayon sa pangalan ng field. Isinusulat ang mga petsa bilang maikling petsa, ang mga sagot na Yes/No bilang *Yes* o *No*, at ang mga sagot na Multiple Choice bilang label ng opsyon. Tingnan ang [Exporting from the People Page](../people/exporting-data.md#exporting-from-the-people-page).

## Pagtatakda ng Custom Field mula sa Workflow {#setting-a-custom-field-from-a-workflow}

Maaaring punan ng isang hakbang ng [workflow](../serving/workflows.md) ang custom field para sa iyo. Magdagdag ng aksyong **Set Field** sa hakbang, piliin ang field sa ilalim ng **Custom fields**, at piliin ang value. Tumutugma ang value box sa uri ng field, kaya ang field na Yes/No ay nag-aalok ng **Yes** at **No**, at ang field na Multiple Choice ay nag-aalok ng mga opsyon nito. Tingnan ang [Setting a field](../serving/workflows.md#setting-a-field).

Kung buburahin mo ang custom field na ginagamit ng aksyong **Set Field**, titigil sa pagtatakda ng anuman ang aksyong iyon. Minamarkahan ito ng step editor ng *This custom field no longer exists, so nothing will be set. Pick another field.*

## Ano ang Mangyayari sa Merge {#what-happens-on-merge}

Kapag [nag-merge ka ng dalawang talaan ng tao](../people/adding-people.md), awtomatikong dinadala ang mga value ng custom field. Pinananatili ng taong itinatago mo ang sarili niyang mga value; para sa anumang field kung saan tanging ang tinanggal na tao ang may value, kinokopya ang value na iyon para walang mawala.

## Mga Kaugnay na Artikulo {#related-articles}

- [Searching People](../people/searching-people.md) -- advanced search, kasama ang kategoryang Custom Fields, at pagpapakita ng custom field bilang column
- [Saved Lists](../people/lists.md) -- i-save ang paghahanap sa custom field at patakbuhin ulit nang live
- [Customizations](./customizations.md) -- isulat ang pack na nagde-define at naglalagay ng iyong mga field
- [Roles & Permissions](./roles-permissions.md) -- sino ang maaaring mag-define ng field at mag-edit ng value
- [Creating Forms](../forms/creating-forms.md) -- para sa pangongolekta ng datos na maraming tanong, kung saan mas angkop ang buong form kaysa sa iisang field
