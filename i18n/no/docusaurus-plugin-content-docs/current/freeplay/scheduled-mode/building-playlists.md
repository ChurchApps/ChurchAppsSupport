---
title: "Koble til leverandører og lage spillelister"
description: "Sett opp tilkoblede innholdsleverandører i FreePlay Admin, og bygg, ordne og forhåndsvis spillelister for planlagte TV-skjermer."
---

# Koble til leverandører og lage spillelister

<div class="article-intro">

En spilleliste er en løkke med bilder og videoer som du setter i kalenderen. I FreePlay Admin kobler du innholdsleverandørene dine til én gang for hele menigheten. Deretter bygger du spillelister ved å velge filer fra disse leverandørene.

</div>

## Opplæringsvideo

<YouTube id="YPWR51ZOubc" title="Connecting Providers and Building Playlists in FreePlay" next="Pairing and Managing Screens in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Logg inn på FreePlay Admin på [admin.freeplay.church](https://admin.freeplay.church)
- Ha innloggingen for eventuelle leverandørkontoer du vil koble til, for eksempel Dropbox eller OneDrive

</div>

## Koble til leverandører {#connecting-providers}

Siden **Leverandører** lister opp innholdskildene dine i seksjoner:

- **Tilkoblet** - Leverandører du kan bruke akkurat nå. Offentlige leverandører som ikke krever innlogging, for eksempel Lessons.church og Bible Project, listes alltid her som **Offentlig · ingen innlogging nødvendig**. Koblede kontoer viser **Konto koblet** og når lenken utløper.
- **Tilgjengelige** - Skyleverandører som krever at du logger inn før du kan bruke dem.
- **Lokalt nettverk** - Leverandører som bare finnes på LAN, for eksempel **FreeShow** (**På ditt kirkenettverk · hver TV finner den selv**), som ikke krever innlogging gjennom FreePlay Admin.
- **Egendefinert** - Menighetens egne egendefinerte leverandør-`.json`-filer.

For å koble til en leverandør:

1. Gå til **Leverandører**.
2. Finn leverandøren under **Tilgjengelige** og klikk på **Koble til**.
3. Logg inn på kontoen din hos leverandøren:
   - **Dropbox**, **Google Drive**, **OneDrive** og **GO! Curriculum** åpner en innloggingspopup. Raden sier det, for eksempel **Logg inn med Google · åpner en popup**. Hvis ingenting vises, tillat popup-vinduer for admin.freeplay.church. Hvis du lukker popup-vinduet, avbrytes innloggingen.
   - **SignPresenter** og **B1.Church** viser en lenke og en kode. Besøk lenken, skriv inn koden (det finnes en kopieringsknapp ved siden av den), og godkjenn tilgang. Dialogen sier **Venter på at du godkjenner...** og oppdateres av seg selv når du er ferdig.
4. Når du ser **Konto koblet til!**, flytter leverandøren seg til **Tilkoblet**.

Tilkoblede leverandører har opptil tre handlinger:

- **Bla** - Gå gjennom leverandørens mapper i en dialog, samme visning som når du legger til spilleliste-elementer
- **Oppdater** - Forny leverandørens innlogging og bekreft med en statusmelding. Vises bare for koblede kontoer
- **Koble fra** - Koble fra kontoen etter bekreftelse. Spillelister som bruker filene deres forblir som de er, men skjermer kan ikke hente disse filene før du kobler til igjen

Hvis en leverandør viser **Sign-in expired · reconnect so screens can keep updating**, klikk **Reconnect** og logg inn igjen. Skjermene fortsetter å spille det de allerede har lastet ned i mellomtiden.

Offentlige leverandører har bare **Bla**, siden det ikke finnes noe å logge inn på.

:::info
Leverandørtilkoblinger i FreePlay Admin tilhører hele menigheten, ikke én person eller én TV. Planlagte skjermer henter filene sine gjennom disse tilkoblingene, så du må ikke logge inn hos hver leverandør på hver TV.
:::

### Egendefinerte leverandører {#custom-providers}

Hvis menigheten din publiserer sitt eget mediebibliotek som en leverandørfil (en `.json`-fil på en `https://`-adresse), legger du den til i seksjonen **Egendefinert** nederst på siden **Leverandører**. Du trenger tillatelsen **Rediger kirkeinnstillinger** for å legge til, oppdatere eller fjerne en.

1. Klikk på **Legg til egendefinert leverandør**.
2. Lim inn filens adresse i **URL til leverandør (JSON)** og klikk på **Legg til leverandør**. FreePlay Admin laster inn og sjekker filen først, og sier fra hvis den ikke klarer det. Lenken **Slik lager du en** åpner [veiledningen for egendefinerte leverandører](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Leverandøren vises i leverandørlistene med en merkelapp **Egendefinert**. Koble den til som alle andre leverandører. En som ikke krever innlogging er klar til å bla med en gang.

Hver egendefinert leverandør i seksjonen **Egendefinert** viser navn og adresse. **Oppdater** henter endringer etter at du har redigert filen, og **Fjern** tar den bort etter bekreftelse. Skjermer som er planlagt til en av mappene dens slutter å laste dem. **Kunne ikke nå denne URL-en · den sist lagrede kopien brukes** betyr at filen ikke kunne lastes sist FreePlay Admin prøvde.

Listen deles med B1 Admin: en egendefinert leverandør lagt til her vises også i B1 Admins innstillinger for innholdsleverandører, og en lagt til der vises her. Se [Legge til en egendefinert leverandør](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## Siden Spillelister

Siden **Spillelister** lister opp hver spilleliste i en tabell med **Navn**, antall **Elementer**, total **Varighet**, **Brukes av** (**Standardløkke · Lobby** for en kalender, **2 kalenderhendelser**, eller **Ikke i en kalender**), og når den sist ble **Oppdatert**. Bruk **Søk i spillelister** for å filtrere listen. Hver rad har disse handlingene:

- **Vis** - Spill av spillelisten på fullskjerm i nettleseren. Vises bare når spillelisten har elementer
- **Rediger** - Åpne spilleliste-redigeringen. Å klikke på navnet gjør det samme
- **Dupliser** - Lag en kopi med navnet "(kopi)" og åpne den

## Lage en spilleliste

1. Gå til **Spillelister** og klikk på **Legg til spilleliste**.
2. Skriv inn et **Navn**, for eksempel "Velkomstløkke".
3. Klikk på **Legg til spilleliste**. Redigeringen for spillelisten åpnes.

## Legge til elementer

Redigeringen for spillelisten viser spillelistens **Elementer** til venstre og **Legg til fra leverandør** til høyre.

1. Til høyre velger du en leverandørfane. Bare tilkoblede leverandører vises. For å legge til en annen kilde klikker du på **Koble til en annen**, som åpner siden **Leverandører**.
2. Klikk på mapper for å gå inn i dem. Bruk brødsmulesporet for å gå tilbake opp. En tom mappe sier **Ingenting i denne mappen.**
3. Klikk på en fil for å legge den til på slutten av spillelisten. Hvert filkort sier **Bilde**, **Video** eller **Lyd**, med lengden når leverandøren oppgir den. Filer som allerede er i spillelisten merkes med en hake.
4. For å legge til alt i den gjeldende mappen samtidig, klikk på **Legg til alle**. Knappen viser hvor mange filer som ennå ikke er i spillelisten, for eksempel **Legg til alle (6)**.
5. Klikk på **Lagre** øverst i redigeringen. Oppsummeringen der sier **Elementer · 8 · 2:30**.

:::warning
Endringer lagres ikke før du klikker på **Lagre**. Mens du har ulagrede endringer, sier oppsummeringen **Ulagrede endringer**. Klikk på **Forkast endringer** for å sette spillelisten tilbake slik den var sist den ble lagret.
:::

## Ordne elementer

I listen **Elementer** til venstre:

- **Omorganiser** - Dra et element etter håndtaket til venstre
- **Bildetid** - Bilder vises i 10 sekunder som standard. Endre antall sekunder ved siden av et bilde (1 sekund er minimum)
- **Videoer** - Videoer viser **Spilles til slutt** (eller **Går i løkke** for løkkende bakgrunnsvideoer), med lengden etter når leverandøren oppgir den
- **Fjern** - Ta et element ut av spillelisten

Hvert element viser miniatyrbildet, tittelen og hvor det kommer fra, for eksempel **Dropbox · Lobby / velkommen.jpg**. Oppsummeringen øverst viser antall elementer og spillelistens totale lengde, der hver videos oppgitte lengde telles med der den finnes.

## Gi nytt navn til, duplisere og slette

Panelet på venstre side av redigeringen viser en stabel med de tre første miniatyrbildene, antall elementer og total lengde, og hvor spillelisten brukes: en pille **Standardløkke · Lobby** for hver kalender som går i løkke med den, og **Brukes av 2 kalenderhendelser** eller **Ikke i en kalender ennå**, samt når den sist ble lagret. Det har også disse handlingene:

- **Vis** - Spill av spillelisten i nettleseren. Slått av mens spillelisten er tom
- **Gi nytt navn** - Endre navnet på spillelisten. Det nye navnet lagres med en gang
- **Dupliser** - Lag en kopi å redigere separat
- **Slett** - Fjern spillelisten etter bekreftelse. Hvis den er en kalenders standardløkke, advarer bekreftelsesdialogen om at skjermene blir mørke mellom hendelser; kalenderhendelser som spiller den viser i stedet standardløkken

## Vise spillelisten i nettleseren

Klikk på **Vis** for å spille av spillelisten på fullskjerm i nettleseren. Dette er nyttig for å forhåndsvise en spilleliste, eller for å kjøre den fra en bærbar datamaskin koblet til en projektor. Spillelisten går i løkke. Flytt musen for å vise kontrollinjen, som for eksempel sier **Velkomstløkke · 2 av 8 — Welcome.jpg** med **Neste:**, en fremdriftslinje og klikkbare knapper for Forrige, Spill/Pause, Neste, Fullskjerm og Avslutt, og skjules igjen etter noen sekunder. Du kan også bruke disse tastene:

| Tast | Handling |
|---|---|
| **Mellomrom** | Pause eller fortsett |
| **←** / **→** | Forrige eller neste element |
| **F** | Veksle fullskjerm |
| **Esc** | Avslutt |

## Relaterte artikler

- **[Planlegge kalenderen](./scheduling-the-calendar.md)** - Sett spillelisten din i en kalender
- **[Administrere skjermer](./managing-screens.md)** - Sjekk at skjermene dine har lastet ned spillelistene dine
- **[Innholdsleverandører](../content-providers/index.md)** - Leverandører du kan koble til på selve TV-en
