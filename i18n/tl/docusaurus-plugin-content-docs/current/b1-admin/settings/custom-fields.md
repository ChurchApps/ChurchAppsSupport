---
title: "Custom Fields"
description: "Subaybayan ang dagdag na detalye ng tao sa B1 Admin, tulad ng petsa ng pag-expire ng background check o laki ng T-shirt, gamit ang custom fields na itinakda sa customization pack, at saka maghanap at mag-filter ayon sa mga ito."
---

# Custom Fields

<div class="article-intro">

Hinahayaan ka ng **Custom Fields** na subaybayan ang sarili mong impormasyon sa bawat record ng tao -- mga bagay na walang built-in na field sa B1, tulad ng petsa ng pag-expire ng background check, laki ng T-shirt, o katayuan sa baptism class. Nagtatakda ka ng mga field ng tao sa isang [customization pack](./customizations.md), pinupunan ang value sa profile ng bawat tao, at naghahanap o gumagawa ng listahan gamit ang mga ito. Pinapalitan nito ang lumang paraan ng paggawa ng People form para lamang mag-imbak ng iisang custom na datos.

</div>

## Training Video

<YouTube id="yUfDEbp2HQ4" title="Custom Fields, Bulk Editing, and Exporting in B1" next="Creating Groups and Adding Members in B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Custom Fields moved into Customizations
Wala nang hiwalay na seksyong **Custom Fields** ang B1 Admin sa Settings, kaya lumang screen ang ipinapakita ng video. Itinatakda na ngayon ang mga person field sa seksyong **Customizations**, katulad ng paraan ng pagtatakda ng mga field sa grupo, pondo, donasyon, at iba pang record. Ang mga field na ginawa ng simbahan mo sa lumang screen ay nailipat na para sa iyo, kasama ang kanilang mga value, sa isang pack na pinangalanang **Custom Person Fields**. Ang mga lumang link sa **/settings/custom-fields** ay magbubukas sa seksyong Customizations.
:::

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng permiso na **Edit Church Settings** para buksan ang pahina ng Settings, mag-publish ng customization pack, at i-save ang listahan ng Titles. Ang pagpupuno ng value sa isang tao ay nangangailangan ng permiso sa pag-edit ng **People**, at makikita ng sinumang may permiso sa pagtingin ng People ang mga value. Tingnan ang [Roles & Permissions](./roles-permissions.md).
- Magpasya kung ano ang gusto mong subaybayan at aling uri ang pinakaangkop dito (text, numero, petsa, oo o hindi, o listahan ng pipiliin) bago ka magsimula.

</div>

## Pagbubukas ng Customizations

Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), piliin ang **Settings > Settings**, at i-click ang **Customizations** sa listahan sa kaliwa para mag-scroll sa seksyong iyon. Nakalista rito ang mga customization pack ng simbahan mo, kasama ang bersyon ng bawat pack, isang switch na **Enabled**, at mga button para i-edit, tingnan ang history, i-download, o burahin ito. Sa ibaba ng listahan ay ang card na **Titles**, ang card na **Membership Statuses**, at ang switch na **Safe Mode**.

## Titles

Ang card na **Titles** sa seksyong Customizations ay naglilista ng mga titulong inaalok sa kahon na **Title** kapag may idinaragdag o ine-edit na tao, sa B1 Admin at sa B1 app (ang profile editor at ang guest registration form). Nagsisimula ang listahan sa Mr, Mrs, Miss, Ms, Dr, Prof, Rev, at Pastor.

1. I-type ang titulo sa **New title** (hanggang 10 character), tulad ng *Deacon* o *Elder*, at i-click ang **Add Title**.
2. Para alisin ang titulo sa listahan, i-click ang **×** sa chip nito.
3. I-click ang **Save**. Kukumpirmahin ng mensaheng *Titles saved.* ang pagbabago. Kapag nagdagdag ka ng titulong nasa listahan na, lalabas ang *That title is already in the list.*

:::tip
Tumatanggap pa rin ng pag-type ang kahon ng Title, kaya maaaring maglagay ang staff at mga miyembro ng titulong wala sa listahan. Ang pag-alis ng titulo sa listahan ay hindi nagbabago sa mga taong mayroon na nito.
:::

## Membership Statuses

May **Membership Status** ang bawat tao. May pitong built-in ang B1: Visitor, Guest, Regular Attendee, Member, Staff, Inactive, at Deceased. Ang mga built-in na status na ito ang nagpapasya kung sino ang lumalabas sa member directory, sino ang makakabukas ng mga pahinang para lamang sa miyembro o staff, at kung kaninong contact details ang nakikita ng ibang miyembro. Hinahayaan ka ng card na **Membership Statuses** sa seksyong Customizations na magdagdag ng sarili mong status at magtago ng mga built-in na hindi ginagamit ng simbahan mo.

**Pagdaragdag ng sarili mong status**

1. I-type ang pangalan sa **New status** (hanggang 30 character), tulad ng *Op Shop Volunteer* o *Deacon*.
2. Piliin kung ano ang **Behaves like**: Guest, Visitor, Regular Attendee, Member, Staff, o Inactive. Susundin ng bagong status ang bawat tuntunin ng status na pipiliin mo. Halimbawa, ang status na kumikilos na parang Member ay nakalista sa member directory at makakabukas ng mga pahinang para lamang sa miyembro; ang kumikilos na parang Guest ay hindi kailanman lumalabas sa directory.
3. I-click ang **Add Status**, saka **Save**. Kukumpirmahin ng mensaheng *Membership statuses saved.* ang pagbabago.

Lalabas pagkatapos ang mga status mo sa kahon na **Membership Status** ng form ng pag-edit ng tao, sa bulk edit, sa Advanced Search, sa mga kondisyon ng listahan at automation, at bilang status chip sa tao at sa listahan ng People (sa kulay ng status na kinikilos nito).

**Pagpapalit ng pangalan o pag-alis ng status mo**

- Palitan ang pangalan sa hilera nito at i-click ang **Save**. Ililipat ang lahat ng may status na iyon sa bagong pangalan.
- Baguhin ang **Behaves like** at i-click ang **Save** para baguhin kung paano ito tinatrato. Makukuha ng mga naka-sign in na tao ang bagong tuntunin sa susunod nilang pag-sign in.
- I-click ang trash icon para alisin ang status. Ang status na mayroon pa ring mga tao ay magpapakitang *In use* kasama ang bilang, at hindi ito maaaring alisin; palitan ang pangalan nito, o gamitin ang [bulk editing](../people/bulk-editing.md) para bigyan muna ng ibang status ang mga taong iyon.

**Pagtatago ng mga built-in na status**

I-off ang switch sa tabi ng isang built-in na status para itago ito. Hindi kasama sa pagpili ng status ng tao (sa edit form at bulk edit) ang nakatagong status, pero:

- Pinapanatili ng mga taong mayroon na nito ang status nila, at ipinapakita pa rin ng kanilang edit form ito, kaya hindi kailanman nababago ng pag-save ng tao ang status nila.
- Inaalok pa rin ng Advanced Search at ng mga kondisyon ng listahan at automation ang status na ito, para mahanap mo ang mga taong iyon.
- Patuloy itong gumagana sa lahat ng ibang lugar (directory, mga pahinang para lamang sa miyembro, at contact details).

Hindi maaaring itago ang Guest at Visitor, dahil awtomatikong ibinibigay ng B1 ang mga ito sa mga bagong tao. Hindi maaaring palitan ang pangalan o alisin ang mga built-in na status.

## Pagdaragdag o Pagpapalit ng Field

Nasa JSON ng pack sa ilalim ng `objects.person.fields` ang mga person field. Bawat field ay may permanenteng `key`, isang `label` (ang pangalang nakikita ng staff), at isang `type`:

| Uri | Ano ang hawak nito | Lumang uri ng Custom Fields |
|---|---|---|
| `text` | Malayang maikling teksto | Textbox |
| `number` | Buong numero | Whole Number |
| `decimal` | Numerong maaaring may decimal | Decimal |
| `date` | Petsa sa kalendaryo | Date |
| `boolean` | Sagot na oo o hindi | Yes/No |
| `select` | Listahan ng pipiliin (ibigay ang mga opsyon nito sa `choices`) | Multiple Choice |

Ang pagdedeklara ng field ay gumagawa lamang nito. Kailangan ding ilagay ng pack ang field kung saan ito ipapakita (halimbawa, ang mga detalye sa tabi ng contact information ng tao) at kung saan ito ie-edit (ang **Edit** form ng tao). Ipinapaliwanag ng [Customizations](./customizations.md) kung paano, na may kumpletong halimbawang maaari mong kopyahin.

Para magdagdag ng field sa mga nailipat mula sa lumang screen:

1. Sa seksyong Customizations, i-click ang button na **Edit JSON** (lapis) sa pack na **Custom Person Fields**. Kung wala pang custom fields ang simbahan mo, i-click ang **Add Pack** sa halip at magsimula sa starter pack o isa sa mga halimbawa.
2. Idagdag ang field sa `objects.person.fields`, saka idagdag ito sa `identity.details` slot ng `person.overview` at sa `custom.sections` slot ng `person.edit`, katulad ng pagkakalista ng mga umiiral na field doon.
3. Ayusin ang anumang error na ipinapakita ng editor (tinutukoy ng bawat isa ang eksaktong lugar sa JSON), saka i-click ang **Publish**. Kukumpirmahin ng mensahe ang bagong bersyon.

Para palitan ang pangalan ng field, baguhin ang `label` nito, hindi ang `key`: ang mga value ay iniimbak ayon sa key, kaya magsisimulang walang laman ang bagong key.

:::tip
Hindi mo kailangang isulat ang JSON mismo. I-**Download .json** ang pack, ibigay ang file at ang pahina ng [Customizations](./customizations.md) sa isang AI assistant, at ilarawan ang field na gusto mo. I-paste ang sagot nito sa editor, na susuriin ito bago may mai-publish.
:::

## Pagpapakita ng Field sa mga Miyembro {#showing-a-field-to-members}

Para sa staff lamang ang custom field maliban kung bubuksan mo ang mga ito sa mga miyembro. Para ipakita ang person field sa sariling profile ng bawat miyembro sa B1 app, idagdag ang `memberApp` sa field sa pack:

- `"memberApp": "view"` -- nakikita ng mga miyembro ang sarili nilang halaga.
- `"memberApp": "edit"` -- maaari ring baguhin ng mga miyembro ang halaga.

```json
{ "key": "shirt_size", "label": "T-shirt size", "type": "select", "choices": ["S", "M", "L", "XL"], "memberApp": "edit" }
```

I-publish ang pack, at lalabas ang field sa ilalim ng **Additional info** sa [profile](../../b1-church/getting-started/editing-your-profile.md#additional-info) ng miyembro. Kung may [Directory Approval Group](../profile/approving-profile-changes.md) ang simbahan mo, mapupunta muna sa grupong iyon ang mga pagbabago ng mga miyembro. Kung wala, agad na sine-save ang mga ito.

:::warning
Palaging nakikita ng miyembro ang sarili niyang halaga sa field na minarkahan mo sa ganitong paraan, kahit na nilimitahan mo kung aling staff ang makakakita nito. Huwag markahan ang mga field na naglalaman ng pribadong tala ng staff.
:::

## Pag-alis ng Field

Burahin ang field sa pack (kasama ang mga lugar kung saan ito ipinapakita) at i-publish. Ia-archive ang field: mawawala ito sa mga profile, form, at paghahanap, pero mananatili ang mga naka-imbak nitong value. Pareho ang gagawin sa pagbura ng buong pack: ia-archive ang mga field na tanging ang pack na iyon ang nagtakda, at mananatili ang mga value nila. Pinapanatili ng bawat pack ang kasaysayan ng bersyon nito, kaya maibabalik ng **History / Rollback** ang nakaraang bersyon.

## Pagpupuno ng Value sa Isang Tao

Lumalabas ang bawat field kung saan ito inilagay ng pack nito. Lumalabas kasama ng mga built-in na detalye sa record ng bawat tao ang mga field na nailipat mula sa lumang screen ng Custom Fields.

1. Buksan ang record ng isang tao sa **People**.
2. I-click ang button na **Edit** sa kaliwa ng profile, sa ibaba ng contact details ng tao.
3. Mag-scroll sa ibaba ng edit form at punan ang value ng bawat field. Ipinapakita ng bawat field ang input na tumutugma sa uri nito -- date picker para sa date field, pagpili ng oo o hindi para sa yes/no field, listahan ng pipiliin para sa mga pick-list field, at iba pa.
4. I-click ang **Save**. Kasama ng iba pang detalye ng tao ang pag-save ng mga value ng custom field mo.

Pagbalik sa profile, anumang field na may value ay lalabas sa ibaba ng contact details ng tao. Nakatago ang mga field na blangko.

:::tip
Ang klasikong gamit nito ay sa kaligtasan ng volunteer: gumawa ng **date** field na tinawag na *Background check expires*, itala ang petsa ng bawat volunteer, at bumuo ng [Saved List](../people/lists.md) na magmamarka sa sinumang lumampas na ang petsa.
:::

## Paghahanap at Paggawa ng Listahan gamit ang Custom Fields

Ganap na nahahanap ang mga custom field:

1. Sa pahina ng **People**, buksan ang [Advanced Search](../people/searching-people.md).
2. Palawakin ang kategoryang **Custom Fields**.
3. Lagyan ng check ang field na gusto mong i-filter, pumili ng operator, at maglagay ng value. Tumutugma ang mga operator na inaalok sa uri ng field:
   - **Textbox** -- contains, equals, starts with, ends with.
   - **Whole Number / Decimal** -- equals, greater than, greater than or equal, less than, less than or equal.
   - **Date** -- equals, after (greater than), before (less than).
   - **Yes/No** -- equals Yes o No.
   - **Multiple Choice** -- equals o contains isa sa mga pagpipilian.

I-save ang anumang paghahanap sa custom field bilang [List](../people/lists.md). Live na query ang mga listahan, kaya ang listahang ginawa sa *Background check expires is before today* ay muling sinusuri ang bawat tao tuwing bubuksan mo ito -- walang manwal na pag-aalaga.

## Pagpapakita ng Custom Field bilang Column

Para makita ang mga value ng isang field para sa lahat nang sabay, idagdag ito bilang column sa pahina ng **People**. Palitan ang **View as** sa **Table**, i-click ang icon na **Select columns** sa header ng pahina, lumipat sa tab na **Custom**, at lagyan ng check ang field. Lalabas ang value ng bawat tao sa sarili nitong column, katabi ng mga built-in. Tingnan ang [Showing Custom Fields as Columns](../people/searching-people.md#showing-custom-fields-as-columns).

## Pag-export ng Custom Fields

Kasama sa button na **Export** sa pahina ng **People** ang mga custom field mo. Ang file na `people.csv` ay may isang column para sa bawat field, nakalagay pagkatapos ng karaniwang mga column at may pangalan ng field bilang heading. Isinusulat ang mga petsa bilang maikling petsa, ang mga sagot na Yes/No bilang *Yes* o *No*, at ang mga sagot na Multiple Choice bilang label ng opsyon. Tingnan ang [Exporting from the People Page](../people/exporting-data.md#exporting-from-the-people-page).

## Pagtatakda ng Custom Field mula sa Workflow

Maaaring punan ng isang [workflow](../serving/workflows.md) step ang custom field para sa iyo. Magdagdag ng aksyong **Set Field** sa step, piliin ang field sa ilalim ng **Custom fields**, at piliin ang value. Tumutugma ang kahon ng value sa uri ng field, kaya ang Yes/No na field ay nag-aalok ng **Yes** at **No**, at ang Multiple Choice na field ay nag-aalok ng mga opsyon nito. Tingnan ang [Setting a field](../serving/workflows.md#setting-a-field).

Kapag binura mo ang custom field na ginagamit ng aksyong **Set Field**, titigil sa pagtatakda ng anuman ang aksyong iyon. Mamarkahan ito ng step editor ng *This custom field no longer exists, so nothing will be set. Pick another field.*

## Ano ang Nangyayari sa Merge

Kapag [pinagsama mo ang dalawang record ng tao](../people/adding-people.md), awtomatikong nailalipat ang mga value ng custom field. Ang taong pinananatili mo ay kumakapit sa sarili nitong mga value; para sa anumang field kung saan tanging ang inalis na tao lamang ang may value, kinokopya ang value na iyon para walang mawala.

## Mga Kaugnay na Artikulo

- [Searching People](../people/searching-people.md) -- advanced search, kasama ang kategoryang Custom Fields, at pagpapakita ng custom fields bilang mga column
- [Saved Lists](../people/lists.md) -- i-save ang paghahanap sa custom field at patakbuhin itong muli nang live
- [Customizations](./customizations.md) -- isulat ang pack na nagtatakda at naglalagay ng iyong mga field
- [Roles & Permissions](./roles-permissions.md) -- sino ang maaaring magtakda ng mga field at mag-edit ng mga value
- [Creating Forms](../forms/creating-forms.md) -- para sa pangongolekta ng maraming tanong kung saan mas bagay ang buong form kaysa sa iisang field
