---
title: "Koble til leverandører og bygge spillelister"
description: "Sett opp tilkoblede innholdsleverandører i FreePlay Admin, og bygg, ordne og forhåndsvis spillelister for planlagte TV-skjermer."
---

# Koble til leverandører og bygge spillelister

<div class="article-intro">

En spilleliste er en løkke med bilder og videoer som du legger inn i kalenderen. I FreePlay Admin kobler du til innholdsleverandørene dine én gang for hele menigheten. Deretter bygger du spillelister ved å velge filer fra disse leverandørene.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Logg inn på FreePlay Admin på [admin.freeplay.church](https://admin.freeplay.church)
- Ha innloggingen for alle leverandørkontoene du vil koble til, for eksempel Dropbox eller OneDrive

</div>

## Koble til leverandører {#connecting-providers}

Siden **Leverandører** lister innholdskildene dine i to seksjoner:

- **Tilkoblet**: Leverandører du kan bruke akkurat nå. Offentlige leverandører som ikke krever innlogging, for eksempel Lessons.church og Bible Project, vises alltid her som **Offentlig · krever ingen innlogging**. Koblede kontoer viser **Konto koblet** og når tilgangen utløper.
- **Tilgjengelig**: Leverandører som krever at du logger inn før du kan bruke dem.

Slik kobler du til en leverandør:

1. Gå til **Leverandører**.
2. Finn leverandøren under **Tilgjengelig** og klikk på **Koble til**.
3. Logg inn på kontoen din hos leverandøren:
   - **Dropbox**, **Google Drive**, **OneDrive** og **GO! Curriculum** åpner et innloggingsvindu. Raden sier det, for eksempel **Sign in with Google · opens a popup**. Hvis ingenting vises, tillat popup-vinduer for admin.freeplay.church. Å lukke popup-vinduet avbryter innloggingen.
   - **SignPresenter** og **B1.Church** viser en lenke og en kode. Besøk lenken, skriv inn koden (det finnes en kopieringsknapp ved siden av) og godkjenn tilgangen. Dialogen sier **Waiting for you to authorize...** og oppdaterer seg selv når du er ferdig.
4. Når du ser **Account linked successfully!**, flytter leverandøren seg til **Connected**.

Tilkoblede leverandører har opptil tre handlinger:

- **Browse**: Se gjennom leverandørens mapper i en dialog, samme visning som når du legger til elementer i en spilleliste
- **Refresh**: Forny leverandørens innlogging. Vises bare for koblede kontoer
- **Unlink**: Koble fra kontoen med en gang, uten bekreftelse. Spillelister som bruker filene, forblir som de er, men skjermene kan ikke hente disse filene før du kobler til igjen

Offentlige leverandører har bare **Browse**, siden det ikke finnes noe å logge inn på.

:::info
Leverandørtilkoblinger i FreePlay Admin tilhører hele menigheten, ikke én person eller én TV. Planlagte skjermer henter filene sine via disse tilkoblingene, så du trenger ikke logge inn hos hver leverandør på hver TV.
:::

**FreeShow** vises som **På menighetens nettverk · hver TV finner den selv**. Der er det ingenting å koble til i FreePlay Admin.

### Egendefinerte leverandører {#custom-providers}

Hvis menigheten din publiserer sitt eget mediebibliotek som en leverandørfil (en `.json`-fil på en `https://`-adresse), legger du den til i seksjonen **Custom** nederst på siden **Providers**. Du trenger tillatelsen **Edit Church Settings** for å legge til, laste inn på nytt eller fjerne en.

1. Klikk på **Add custom provider**.
2. Lim inn filens adresse i **Provider JSON URL** og klikk på **Add provider**. FreePlay Admin laster inn og sjekker filen først, og sier fra hvis den ikke kan det. Lenken **How to make one** åpner [veiledningen for egendefinerte leverandører](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Leverandøren vises i leverandørlistene med en **Custom**-merkelapp. Koble den til som alle andre leverandører. En som ikke krever innlogging, er klar til å bla i med en gang.

Hver egendefinert leverandør i seksjonen **Custom** viser navnet og adressen sin. **Reload** henter inn endringene etter at du har redigert filen, og **Remove** fjerner den etter bekreftelse. Skjermer som er planlagt til en av mappene, slutter å laste dem inn. **Kunne ikke nå denne adressen · den sist lagrede kopien er i bruk** betyr at filen ikke kunne lastes sist FreePlay Admin prøvde.

Listen deles med B1 Admin: en egendefinert leverandør som legges til her, vises også i innstillingene for innholdsleverandører i B1 Admin, og en som legges til der, vises her. Se [Legge til en egendefinert leverandør](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## Siden Spillelister

Siden **Spillelister** viser hver spilleliste i en tabell med **Name**, antall **Items**, total **Duration**, **Used by** (**Default loop · Lobby** for en gruppe, **2 schedules**, eller **Not scheduled**) og når den sist ble **Updated**. Bruk **Search playlists** for å filtrere listen. Hver rad har disse handlingene:

- **Present**: Spill av spillelisten på full skjerm i nettleseren. Vises bare når spillelisten har elementer
- **Edit**: Åpne spillelisteredigereren. Å klikke på navnet gjør det samme
- **Duplicate**: Lag en kopi med navnet "(copy)" og åpne den

## Opprette en spilleliste

1. Gå til **Spillelister** og klikk på **Legg til spilleliste**.
2. Skriv inn et **navn**, for eksempel "Velkomstløkke".
3. Klikk på **Legg til spilleliste**. Spillelisteredigereren åpnes.

## Legge til elementer

Spillelisteredigereren viser spillelistens **Elementer** til venstre og **Legg til fra leverandør** til høyre.

1. Velg en leverandørfane til høyre. Bare tilkoblede leverandører vises. Hvis du vil legge til en annen kilde, klikker du på **Koble til en annen**, som åpner siden **Leverandører**.
2. Klikk på mapper for å gå inn i dem. Bruk brødsmulesporet for å gå tilbake opp. En mappe uten innhold sier **Nothing in this folder.**
3. Klikk på en fil for å legge den til på slutten av spillelisten. Hvert filkort sier **Image**, **Video** eller **Audio**, med lengden når leverandøren oppgir den. Filer som allerede er i spillelisten, er merket med en hake.
4. For å legge til alt i den gjeldende mappen på én gang, klikker du på **Legg til alle**. Knappen viser hvor mange filer som ikke er i spillelisten ennå, for eksempel **Add all (6)**.
5. Klikk på **Lagre** øverst i redigereren. Sammendraget der lyder **Items · 8 · 2:30**.

:::warning
Endringer lagres ikke før du klikker på **Lagre**. Klikk på **Avbryt** for å gå ut uten å lagre.
:::

## Ordne elementer

I listen **Elementer** til venstre:

- **Endre rekkefølge**: Dra et element etter håndtaket til venstre
- **Bildetid**: Bilder vises i 10 sekunder som standard. Endre antall sekunder ved siden av et bilde (1 sekund er minimum)
- **Videoer**: Videoer viser **Plays to end** og kjører hele lengden, med lengden etter det når leverandøren oppgir den
- **Fjern**: Ta et element ut av spillelisten

Hvert element viser miniatyrbildet, tittelen og hvor det kom fra, for eksempel **Dropbox · Lobby / welcome.jpg**. Sammendraget øverst viser antall elementer og spillelistens totale lengde, der hver videos oppgitte lengde telles med der den finnes.

## Gi nytt navn, duplisere og slette

Panelet til venstre i redigereren viser en stabel med de tre første miniatyrbildene, antall elementer og total lengde, og hvor spillelisten brukes: en **Default loop · Lobby**-pille for hver gruppe som går i løkke på den, og **Used by 2 schedules** eller **Not on a schedule yet**, pluss når den sist ble lagret. Det har også disse handlingene:

- **Present**: Spill av spillelisten i nettleseren. Slått av mens spillelisten er tom
- **Rename**: Endre navnet på spillelisten. Det nye navnet lagres med en gang
- **Duplicate**: Lag en kopi som du kan redigere separat
- **Delete**: Fjern spillelisten etter at du har bekreftet. Planer som spiller den, går tilbake til gruppens standardløkke

## Presentere en spilleliste i nettleseren

Klikk på **Present** for å spille av spillelisten på full skjerm i nettleseren. Dette er nyttig for å forhåndsvise en spilleliste, eller for å kjøre den fra en bærbar datamaskin koblet til en projektor. Spillelisten går i løkke. Flytt musepekeren for å vise kontrollinjen, som for eksempel sier **Welcome loop · 2 of 8 — Welcome.jpg** med **Next:** og en fremdriftslinje, og skjuler seg igjen etter noen sekunder. Bruk disse tastene:

| Tast | Handling |
|---|---|
| **Mellomrom** | Pause eller fortsett |
| **←** / **→** | Forrige eller neste element |
| **F** | Veksle mellom fullskjerm |
| **Esc** | Avslutt |

## Relaterte artikler

- **[Planlegge kalenderen](./scheduling-the-calendar.md)**: Legg spillelisten din i kalenderen til en skjermgruppe
- **[Administrere skjermer og grupper](./managing-screens.md)**: Sett en spilleliste som gruppens standardløkke
- **[Innholdsleverandører](../content-providers/index.md)**: Leverandører du kan koble til direkte på TV-en
