---
title: "Batcher"
description: "Gjennomgå massimporter og masseoperasjoner på personer i B1 Admin, se hvilke poster hver enkelt berørte, og angre en batch innen 30 dager."
---

# Batcher

<div class="article-intro">

Hver masseendring i B1 Admin registreres som en **batch**: en import fra verktøyet B1 Transfer, en masseoppdatering eller massesletting av personer, eller det å legge til og fjerne mange gruppemedlemmer samtidig. Siden **Batches** lister dem, viser nøyaktig hvilke poster hver enkelt berørte, og lar deg angre en batch som gikk galt, slik at de berørte postene gjenopprettes til slik de var før.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Edit Church Settings** (i delen **Content** under en rolles tillatelser). Den åpner menyen **Settings**, inkludert **Batches**. Se [Roller og tillatelser](./roles-permissions.md).
- Dette er ikke gavebatcher. Batcher for kollekt og innskudd finnes under **Donations > Batches**; se [Gavebatcher](../donations/batches.md).

</div>

## Åpne siden Batches

1. Åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin) og utvid **Settings**.
2. Klikk på **Batches**. Du kan også gå direkte dit på **/settings/batches**, eller skrive «batch jobs» eller «bulk edits» i søket i hurtigmenyen.

Siden har tittelen **Batches** med undertittelen *Review and undo bulk imports and actions*. Den lister de 500 nyeste batchene, nyeste først. Før en masseoperasjon eller import har kjørt, står det **No batches found**.

## Hva som oppretter en batch

| Hvor | Hva du gjorde | Batchnavn | Kilde |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | Importerte personer, grupper, gaver, oppmøte eller skjemaer til din **B1 Database** | *Import from `<source>` `<date>`* (for eksempel *Import from Breeze 11/24/2026*) | `import` |
| [Masseoperasjoner på personer](../people/bulk-editing.md) | **Set Membership Status**, **Set Marital Status**, **Set Gender**, **Set Directory Opt-Out** eller **Set Campus** | *Bulk update N people* | `bulk-update` |
| [Masseoperasjoner på personer](../people/bulk-editing.md) | **Delete** valgte personer | *Bulk delete N people* | `bulk-delete` |
| [Masseoperasjoner på personer](../people/bulk-editing.md) | **Add to Group** | *Add N group members* | `bulk-add` |
| [Masseoperasjoner på personer](../people/bulk-editing.md) | **Remove from Group** | *Remove N group members* | `bulk-remove` |

Masseendringen **Set Custom Field** og **Add to Workflow** oppretter ingen batch, og det gjør heller ikke endringer du gjør på én post om gangen. Disse vises i [Revisjonsloggen](../reports/audit-log.md) som vanlige oppføringer.

:::info
En import registreres bare som batch når transferverktøyet kan nå B1 ved starten av importen. Hvis det ikke kan, kjøres importen likevel, men den vises ikke her og kan ikke angres fra denne siden.
:::

## Lese listen

Hver rad viser:

- **Label** -- hva batchen gjorde, som listet over.
- **Source** -- `import`, `bulk-update`, `bulk-delete`, `bulk-add` eller `bulk-remove`.
- **Status** -- **open** mens handlingen fortsatt kjører, **completed** når den er ferdig, **undone** etter en vellykket angring, **partial** når en angring gjenopprettet noen poster, men hoppet over eller mislyktes med andre, eller **failed**.
- **Items** -- hvor mange poster batchen berørte.
- **Created** -- datoen og klokkeslettet den kjørte.
- **Creator** -- ID-en til brukerkontoen som kjørte den.
- **Actions** -- **View Results**, og **Undo** for batcher med status **completed**.

## Se hva en batch endret

Klikk på **View Results** på en rad. Dialogen **Batch Results** lister hver revisjonsoppføring batchen skrev, én linje per post, med **Date**, **Action** (for eksempel *Person Saved* eller *Group Member Deleted*), **Entity Type** og **Entity ID**. Hvis batchen ikke skrev noe, står det **No records in this batch** i dialogen. Klikk på **Close** når du er ferdig.

For å se gamle og nye verdier for en av postene, åpner du [Revisjonsloggen](../reports/audit-log.md) og utvider den tilsvarende oppføringen.

## Angre en batch

Angring setter alle postene batchen berørte, tilbake til slik de var rett før batchen kjørte: poster batchen opprettet, slettes, poster den endret, får tilbake de tidligere verdiene sine, og poster den slettet, gjenopprettes.

1. På batchens rad klikker du på **Undo**. Det tilbys bare for batcher med status **completed**, og bare innen **30 dager** etter at batchen kjørte.
2. Les advarselen: *Records modified since this batch was created will be skipped. This cannot be reversed.* Dialogen spør deretter *Undo batch "`<label>`"? This will restore affected records to their state before the batch.*
3. Klikk på **Undo**. Knappen viser **Undoing...** mens den jobber; la dialogen være åpen til den er ferdig.

Når den er ferdig, rapporterer dialogen hva som skjedde:

- **Restored N record(s).** -- vises i grønt når alt ble gjenopprettet, eller i gult når noe ble hoppet over eller mislyktes.
- **Skipped (N)** -- poster noen redigerte etter at batchen kjørte. B1 later dem være, slik at angringen ikke overskriver den nyere endringen. Hver enkelt listes med entitetstype og ID, slik at du kan gå gjennom den for hånd.
- **Failed (N)** -- poster B1 ikke kunne gjenopprette, med årsaken. De vanlige årsakene er en revisjonsoppføring der detaljene var for store til å lagres (den viser *truncated snapshot*; Revisjonsloggen merker dem *Details were truncated and this entry cannot be undone*), eller en posttype som ikke kan rulles tilbake.

Klikk på **Close**. Batchens status endres til **undone** når alt ble gjenopprettet, eller **partial** når noe ble hoppet over eller mislyktes. Hver gjenopprettet post får også sin egen *undone*-oppføring i Revisjonsloggen, slik at selve angringen kan spores.

:::warning
Angring er i seg selv permanent: det finnes ingen «gjør om». Bruk **View Results** først for å bekrefte at det er den riktige batchen, og husk at en post som noen har rørt siden batchen kjørte, hoppes over i stedet for å gjenopprettes.
:::

:::tip
Etter en stor import som ble feil (dupliserte personer, feil medlemsstatus, en feilkoblet kolonne), angrer du importbatchen her, retter kildefilen og kjører importen på nytt, i stedet for å slette personene for hånd. For personer som kom inn to ganger fra separate importer, bruk [Mulige duplikater](../people/searching-people.md#possible-duplicates) i stedet.
:::

## Relaterte artikler

- [Revisjonslogg](../reports/audit-log.md) -- hele endringshistorikken som hver batchoppføring kommer fra
- [Masseredigering av personer](../people/bulk-editing.md) -- handlingene som lager bulk-update-, bulk-delete-, bulk-add- og bulk-remove-batcher
- [Importere data](../people/importing-data.md) -- B1 Transfer-importene som lager importbatcher
- [Gavebatcher](../donations/batches.md) -- kollektbatcher under Donations, som er noe helt annet
