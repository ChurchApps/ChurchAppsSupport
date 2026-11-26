---
title: "Mga Batch"
description: "Suriin ang mga bulk import at bulk na aksyon sa mga tao na isinagawa sa B1 Admin, tingnan kung aling mga record ang naapektuhan ng bawat isa, at i-undo ang isang batch sa loob ng 30 araw."
---

# Mga Batch

<div class="article-intro">

Bawat bulk na pagbabago sa B1 Admin ay naitatala bilang isang **batch**: isang import mula sa B1 Transfer tool, isang bulk update o bulk delete ng mga tao, o pagdaragdag at pag-aalis ng maraming miyembro ng grupo nang sabay-sabay. Inililista ng pahinang **Batches** ang mga ito, ipinapakita kung eksaktong aling mga record ang naapektuhan ng bawat isa, at hinahayaan kang i-undo ang batch na pumalpak, ibinabalik ang mga naapektuhang record sa dati nilang kalagayan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ng pahintulot na **Edit Church Settings** (nasa seksyong **Content** ng mga permission ng isang role). Binubuksan nito ang menu na **Settings**, kasama ang **Batches**. Tingnan ang [Roles & Permissions](./roles-permissions.md).
- Hindi ito mga donation batch. Nasa ilalim ng **Donations > Batches** ang mga batch ng handog at deposito; tingnan ang [Mga Donation Batch](../donations/batches.md).

</div>

## Pagbubukas ng Batches Page

1. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas ng B1 Admin) at i-expand ang **Settings**.
2. I-click ang **Batches**. Maaari ka ring diretsong pumunta sa **/settings/batches**, o mag-type ng "batch jobs" o "bulk edits" sa search ng Jump menu.

May titulong **Batches** ang pahina na may subtitle na *Review and undo bulk imports and actions*. Inililista nito ang 500 pinakabagong batch, pinakabago muna. Hangga't wala pang bulk na aksyon o import na tumakbo, sinasabi nitong **No batches found**.

## Ano ang Lumilikha ng Batch

| Saan | Ang ginawa mo | Label ng batch | Source |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | Nag-import ng mga tao, grupo, donasyon, attendance, o form sa iyong **B1 Database** | *Import from `<source>` `<date>`* (halimbawa, *Import from Breeze 11/24/2026*) | `import` |
| [Mga bulk action sa People](../people/bulk-editing.md) | **Set Membership Status**, **Set Marital Status**, **Set Gender**, **Set Directory Opt-Out**, o **Set Campus** | *Bulk update N people* | `bulk-update` |
| [Mga bulk action sa People](../people/bulk-editing.md) | **Delete** ng mga napiling tao | *Bulk delete N people* | `bulk-delete` |
| [Mga bulk action sa People](../people/bulk-editing.md) | **Add to Group** | *Add N group members* | `bulk-add` |
| [Mga bulk action sa People](../people/bulk-editing.md) | **Remove from Group** | *Remove N group members* | `bulk-remove` |

Hindi lumilikha ng batch ang bulk na **Set Custom Field** at **Add to Workflow**, gayundin ang mga pagbabagong ginagawa mo sa isang record nang paisa-isa. Lumalabas ang mga ito sa [Audit Log](../reports/audit-log.md) bilang karaniwang entry.

:::info
Naitatala lamang bilang batch ang isang import kapag naabot ng transfer tool ang B1 sa simula ng import. Kung hindi, tatakbo pa rin ang import, pero hindi ito lilitaw dito at hindi ito maa-undo mula sa pahinang ito.
:::

## Pagbabasa ng Listahan

Ipinapakita ng bawat row ang:

- **Label** -- ano ang ginawa ng batch, gaya ng nakalista sa itaas.
- **Source** -- `import`, `bulk-update`, `bulk-delete`, `bulk-add`, o `bulk-remove`.
- **Status** -- **open** habang tumatakbo pa ang aksyon, **completed** kapag natapos na, **undone** pagkatapos ng matagumpay na undo, **partial** kapag may ilang record na naibalik ng undo pero may nilaktawan o pumalya, o **failed**.
- **Items** -- ilang record ang naapektuhan ng batch.
- **Created** -- petsa at oras ng pagtakbo nito.
- **Creator** -- ID ng user account na nagpatakbo nito.
- **Actions** -- **View Results**, at **Undo** para sa mga batch na may status na **completed**.

## Pagtingin Kung Ano ang Binago ng Batch

I-click ang **View Results** sa isang row. Inililista ng dialog na **Batch Results** ang bawat audit entry na isinulat ng batch, isang linya bawat record, kasama ang **Date**, **Action** (gaya ng *Person Saved* o *Group Member Deleted*), **Entity Type**, at **Entity ID**. Kung walang naisulat ang batch, sinasabi ng dialog na **No records in this batch**. I-click ang **Close** kapag tapos ka na.

Para makita ang luma at bagong halaga ng isa sa mga record na iyon, buksan ang [Audit Log](../reports/audit-log.md) at i-expand ang katumbas na entry.

## Pag-undo ng Batch

Ibinabalik ng undo ang bawat record na hinawakan ng batch sa kalagayan nito bago tumakbo ang batch: ang mga record na ginawa ng batch ay binubura, ang mga record na binago nito ay bumabalik sa dating halaga, at ang mga record na binura nito ay naibabalik.

1. Sa row ng batch, i-click ang **Undo**. Iniaalok lamang ito para sa mga batch na may status na **completed**, at sa loob lamang ng **30 araw** mula nang tumakbo ang batch.
2. Basahin ang babala: *Records modified since this batch was created will be skipped. This cannot be reversed.* Pagkatapos, itatanong ng dialog ang *Undo batch "`<label>`"? This will restore affected records to their state before the batch.*
3. I-click ang **Undo**. Magbabasa ang button ng **Undoing...** habang ginagawa ito; iwanang bukas ang dialog hanggang matapos.

Kapag natapos na, iniuulat ng dialog ang nangyari:

- **Restored N record(s).** -- ipinapakita sa berde kapag naibalik ang lahat, o amber kapag may nilaktawan o pumalya.
- **Skipped (N)** -- mga record na in-edit ng sinuman pagkatapos tumakbo ang batch. Hindi ginagalaw ito ng B1 para hindi ma-overwrite ng undo ang mas bagong pagbabago. Nakalista ang bawat isa ayon sa entity type at ID para mabusisi mo ito nang manu-mano.
- **Failed (N)** -- mga record na hindi maibalik ng B1, kasama ang dahilan. Karaniwang dahilan ang audit entry na masyadong malaki ang detalye para itago (ipinapakita nito ang *truncated snapshot*; minamarkahan ito ng Audit Log bilang *Details were truncated and this entry cannot be undone*), o uri ng record na hindi maibabalik.

I-click ang **Close**. Nagbabago ang status ng batch sa **undone** kapag naibalik ang lahat, o **partial** kapag may nilaktawan o pumalya. Nakakakuha rin ang bawat naibalik na record ng sarili nitong *undone* entry sa Audit Log, kaya masusubaybayan ang mismong undo.

:::warning
Permanente rin ang undo: walang "redo". Gamitin muna ang **View Results** para kumpirmahin na ang batch nga ang tinutukoy mo, at tandaan na ang record na may ginalaw na kahit sino mula nang maisagawa ang batch ay nilalaktawan, hindi ibinabalik.
:::

:::tip
Pagkatapos ng malaking import na lumabas na mali (may duplicate na tao, maling membership status, maling nai-map na column), i-undo ang import batch dito, ayusin ang source file, at patakbuhin muli ang import, sa halip na burahin nang manu-mano ang mga tao. Para sa mga taong dumating nang dalawang beses mula sa magkahiwalay na import, gamitin ang [Mga Posibleng Duplicate](../people/searching-people.md#possible-duplicates) sa halip.
:::

## Mga Kaugnay na Artikulo

- [Audit Log](../reports/audit-log.md) -- ang kumpletong kasaysayan ng pagbabago kung saan nagmumula ang bawat batch entry
- [Bulk Editing People](../people/bulk-editing.md) -- ang mga aksyong lumilikha ng bulk-update, bulk-delete, bulk-add, at bulk-remove na batch
- [Importing Data](../people/importing-data.md) -- ang mga B1 Transfer import na lumilikha ng import batch
- [Mga Donation Batch](../donations/batches.md) -- mga batch ng handog sa ilalim ng Donations, na ibang bagay
