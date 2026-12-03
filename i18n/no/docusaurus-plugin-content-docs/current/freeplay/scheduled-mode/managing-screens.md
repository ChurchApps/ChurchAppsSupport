---
title: "Administrere skjermer og grupper"
description: "Sjekk hvilke FreePlay-TV-er som er online og klare til søndag, rediger skjerminnstillinger og sett opp grupper som deler én kalender i FreePlay Admin."
---

# Administrere skjermer og grupper

<div class="article-intro">

Siden **Skjermer** i FreePlay Admin lister alle TV-er som er paret med menigheten din, med hva de spiller nå og om de er klare for søndag. Her administrerer du også **skjermgrupper**. Skjermer i samme gruppe deler én kalender og én standard løkke.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Logg inn på FreePlay Admin på [admin.freeplay.church](https://admin.freeplay.church)
- [Par minst én skjerm](./pairing-a-screen.md)

</div>

## Siden Skjermer

Øverst gir tre tall deg en rask helsesjekk:

- **Online nå** — skjermer som har meldt seg de siste 15 minuttene
- **Klare for søndag** — hvor mange planlagte skjermer som har lastet ned alt frem til kommende søndag
- **Krever oppmerksomhet** — skjermer som er frakoblet eller mangler filer

Undertittelen under sidetittelen oppsummerer det, for eksempel **4 screens in 2 groups · First Church**.

Under det bruker du **Søk etter skjermer** for å finne en skjerm etter etikett, gruppe eller hva den spiller. Filterbrikkene begrenser listen til **Alle**, **Planlagt**, **Manuell**, **Krever oppmerksomhet**, eller en enkelt gruppe. Bytt mellom visningene **Tabell** og **Rutenett** med bryteren til høyre; FreePlay Admin husker valget ditt i denne nettleseren.

Hver skjerm viser sin:

- **Etikett** — navnet du ga den, med enhetsmodell og FreePlay-versjon under. En skjerm som er paret uten etikett, viser **Unnamed screen**
- **Gruppe**
- **Modus** — **Planlagt** eller **Manuell**
- **Spilles nå** — hva som vises på skjermen akkurat nå. Manuelle skjermer viser **Klasserom · lærer trykker Start**
- **Klar til** — datoen skjermen har lastet ned til. Hvis filer ikke ble lastet ned, vises i stedet **N filer mangler**. En ny skjerm viser **Venter på første synkronisering**, og manuelle skjermer viser **n/a**
- **Sist sett** — når skjermen sist meldte seg, for eksempel **3 min ago**. En skjerm som ikke har meldt seg på 15 minutter, viser **Frakoblet**, og en som aldri har koblet til, viser **Aldri sett**

Bruk **Forhåndsvis** (bare for planlagte skjermer) for å spille skjermens kalender i nettleseren din, eller **Rediger** for å endre innstillingene. Klikk på etiketten for å åpne skjermens egen side.

## Vise en skjerm

Klikk på en skjerms etikett for å åpne siden. På venstre side finner du:

- Skjermens etikett, enhetsmodell og FreePlay-versjon, med brikker for gruppen og modusen
- En statuslinje: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago**, eller **N files missing · last seen ...**
- **Forhåndsvis i nettleseren** (bare for planlagte skjermer) — spill denne skjermens kalender i fullskjerm i nettleseren din, slik den ville sett ut på TV-en. Se [Forhåndsvisning fra en nettleser](./scheduled-playback.md#presenting-from-a-browser)
- **Rediger** — endre etikett, gruppe eller modus
- **Mer** > **Koble fra** — koble fra TV-en. Den går tilbake til å vise en paringskode
- **Paret** — datoen TV-en ble paret

Resten av siden har disse seksjonene:

- **Nå og neste** (planlagte skjermer) — hva som spilles nå og til når, etterfulgt av opptil seks kommende elementer fra de neste 7 dagene. Hvis ingenting er planlagt, viser den standardløkken og når neste plan starter, eller **Nothing (screen is dark)**. Klikk **Åpne kalender** for å hoppe til denne gruppens kalender
- **Manuell modus** (manuelle skjermer) — en påminnelse om at noen velger innhold med fjernkontrollen, og at **Rediger** bytter skjermen til **Planlagt**
- **Nedlastinger** (planlagte skjermer) — **Klar til** en dato når alt er lastet ned, eller en tabell over filene som mangler. En skjerm som ikke har meldt seg ennå, sier **This screen hasn't reported its downloads yet**
- **Enhet** — **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Polls** (hvor ofte TV-en melder seg), **Storage** (brukt og ledig), **Last seen** og **Mode**
- **Nylig** — den nyeste aktiviteten skjermen har rapportert, opptil ti oppføringer

:::tip
Hvis en skjerm viser manglende filer, sørg for at den er online og har ledig lagringsplass. TV-en laster ned manglende filer på egen hånd neste gang den melder seg.
:::

## Redigere en skjerm

1. Klikk **Rediger** ved siden av skjermen, eller på siden dens.
2. Endre **Etikett**, **Gruppe** eller **Modus** (**Planlagt** eller **Manuell**).
3. Klikk **Lagre**.

Når du flytter en skjerm til en annen gruppe, bytter den til den gruppens kalender. Å velge **Manuell** slår av feltet **Gruppe**, fordi en manuell skjerm ikke følger en kalender. Du kan også opprette en gruppe herfra med **＋ New group…**.

## Skjermgrupper {#screen-groups}

En skjermgruppe er et sett skjermer som viser det samme samtidig, for eksempel «Lobby» eller «Barnefløy». Hver gruppe har sin egen kalender og kan ha en **standard løkke** som spilles når ingenting er planlagt.

For å administrere grupper klikker du **Grupper** øverst på siden **Skjermer**. Listen **Skjermgrupper** viser hver gruppes **Navn**, hvor mange **Skjermer** den har, og dens **Standard løkke** (eller **None — screen goes dark**). Klikk **Skjermer** for å gå tilbake.

### Legge til en gruppe

1. I visningen **Skjermgrupper** klikker du **Legg til gruppe**.
2. Skriv inn et **Navn**, for eksempel «Lobby».
3. Velg en **Standard løkke**-spilleliste, eller la den stå på **Ingen — skjermen blir mørk**.
4. Klikk **Lagre**.

Du kan også opprette en gruppe når du parer en skjerm, ved å velge **＋ Ny gruppe…** i feltet **Gruppe**.

### Redigere eller slette en gruppe

1. Klikk **Rediger** ved siden av gruppen.
2. Endre navnet eller standard løkke, og klikk deretter **Lagre**.
3. For å fjerne gruppen klikker du **Slett** og bekrefter.

:::warning
Å slette en gruppe sletter også dens plan. Skjermer i gruppen blir mørke til du flytter dem til en annen gruppe.
:::

## Relaterte artikler

- **[Pare en skjerm](./pairing-a-screen.md)** — legg til en ny TV
- **[Planlegge kalenderen](./scheduling-the-calendar.md)** — angi hva hver gruppe spiller, og dens standard løkke
- **[Planlagt avspilling på TV-en](./scheduled-playback.md)** — hva datoen «Klar til» betyr på selve TV-en
