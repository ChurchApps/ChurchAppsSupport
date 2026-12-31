---
title: "Sikkerhet ved innsjekking"
description: "Konfigurer barnesikkerhet i B1 Admin: romkapasitet, bemanningsforhold, liste over godkjente hentepersoner, tekstmeldinger for å tilkalle foreldre og nødvarslinger ved innsjekk."
---

# Sikkerhet ved innsjekking

<div class="article-intro">

B1 har en rekke sikkerhetsfunksjoner for barn ved innsjekking: kapasitetsgrenser for rom og forholdstall mellom frivillige og barn, veiledning om alder og klassetrinn på kiosken, innsjekkingstyper som skiller mellom medlemmer, gjester og frivillige, og en liste over betrodde hentepersoner per husstand som kontrolleres ved utsjekking. Denne siden viser hvordan du setter opp hver av sikkerhetsfunksjonene i B1 Admin.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp [strukturen for oppmøte](setup.md) og [innsjekkingskioskene](check-in.md)
- Rom er [grupper](../groups/creating-groups.md) koblet til samlingstidspunkter – sikkerhetsinnstillingene nedenfor ligger på gruppen
- Tilkalling av foresatte og nødvarsling krever en tilkoblet tekstmeldingstjeneste ([Text In Church](../integrations/services/text-in-church.md), [Clearstream](../integrations/services/clearstream.md) eller Mutual Ministry)

</div>

## Romkapasitet og stenging av rom {#room-capacity-and-closing-a-room}

Hvert innsjekkingsrom (gruppe) kan ha sine egne grenser. Åpne gruppen, klikk på **Rediger** for å redigere innstillingene og finn seksjonen **Innsjekkingskapasitet**:

- **Capacity** -- Det høyeste antallet personer som kan være sjekket inn i dette rommet samtidig. Når rommet er fullt, blokkeres innsjekking dit, og kiosken viser navnet på det fulle rommet. Romvelgeren på kiosken merker også hvert rom **Open** eller **Full**, oppdatert hvert 30. sekund.
- **Gjestekapasitet** -- En valgfri, egen grense for hvor mange gjester rommet kan romme.
- **Stengt for innsjekking** -- Sett til **Ja** for å stoppe all innsjekking til rommet umiddelbart (for eksempel når en klasse er avlyst eller et rom ikke er tilgjengelig). Utsjekking fungerer fortsatt.

## Forholdstall for frivillige {#volunteer-ratios}

Den samme seksjonen **Innsjekkingskapasitet** på gruppen inneholder regler for bemanning:

- **Barn per frivillig** -- Det høyeste antallet barn hver innsjekkede frivillige kan ha ansvar for (for eksempel betyr 5 én frivillig per fem barn).
- **Minimum frivillige** -- Det minste antallet frivillige som må være sjekket inn før barn kan sjekkes inn i rommet.

Frivillige teller med i disse reglene når de sjekker inn med typen **Frivillig** på kiosken (se [Innsjekkingstyper](#check-in-types) nedenfor).

### Velge mellom advarsel og blokkering {#choosing-warn-vs-block}

Hvor strengt forholdstallene håndheves, er en innstilling for hele menigheten:

1. Gå til **Innstillinger** i B1 Admin og åpne seksjonen **Innsjekking**.
2. Angi **Håndheving av forholdstall for frivillige**:
   - **Advarsel (tillat med bekreftelse)** -- Kiosken viser en advarsel når et rom har for mange barn per frivillig eller for få frivillige, og en medarbeider kan bekrefte for å fortsette likevel. Dette er standard.
   - **Blokker (hindre innsjekking)** -- Innsjekking til rommet nektes til nok frivillige er sjekket inn.

:::info
Kapasitet og Stengt for innsjekking er alltid harde grenser – valget mellom advarsel og blokkering gjelder bare forholdstallene for frivillige.
:::

## Innsjekkingstyper {#check-in-types}

Hver innsjekking registrerer om personen er et **Medlem**, en **Gjest** eller en **Frivillig**. Typen velges med knapper på kioskens husstandsskjerm (Medlem er standard); på en [Assisted Check-in-stasjon](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations) er det den frivillige som betjener kiosken som velger typen. Hvis en type er valgt feil, kan ansatte rette den under gudstjenesten fra [Live Check-in](live-check-in.md#correcting-a-check-in-type). Typene inngår i sikkerhetsreglene – frivillige gir dekning for forholdstallene, og gjester teller mot rommets gjestekapasitet.

## Veiledning om alder og klassetrinn for rom {#age-and-grade-room-guidance}

Du kan angi alders- eller klassetrinnsgrenser for hvert rom, slik at kiosken veileder familiene til passende rom:

- I gruppens innstillinger bruker du seksjonen **Alder og klassetrinn** til å angi laveste/høyeste alder (år og måneder) og/eller klassetrinn for rommet.
- På kiosken utheves rom som barnet passer inn i, og rom som barnet ikke passer inn i, dempes. Et nedtonet rom kan likevel velges med bekreftelse fra en medarbeider – veiledningen blokkerer aldri helt. Kiosken merker hvert rom **Eligible**, **Outside age range** eller **Closed**; se [Veiledning om alder og klassetrinn](../../b1-checkin/check-in/group-assignment.md#age-and-grade-guidance).

Klassetrinn rulleres på menighetens **dato for opprykk**:

1. Gå til **Innstillinger** i B1 Admin og åpne seksjonen **Opprykk**.
2. Angi måneden og dagen menigheten rykker elever opp (for eksempel 1. august). Alder og klassetrinn på kiosken beregnes ut fra den siste opprykksdatoen.

## Betrodde og ikke-autoriserte hentepersoner {#trusted-and-not-authorized-pickup-people}

Hver husstand kan ha en liste over personer som har – eller ikke har – lov til å hente barna.

1. Åpne en persons side under **Personer** og finn kortet **Henting**.
2. Klikk på **Legg til**. Søk etter en eksisterende person, eller legg til noen som ikke finnes i systemet ved å fylle inn **Navn**, **Relasjon** og et bilde.
3. Angi **Status**:
   - **Betrodd** -- Ved utsjekking vises denne personen som et hentekort man kan trykke på, med bilde, slik at kontrollert henting går raskt.
   - **Ikke autorisert** -- Hvis noen forsøker å hente under dette navnet, blokkerer kiosken utsjekkingen med en advarsel. En medarbeider kan overstyre, og overstyringen registreres på oppmøteregistreringen. Listen kontrolleres igjen når utsjekkingen bekreftes, så en endring du gjør her trer i kraft med en gang, selv om kiosken allerede har familien åpen.

Klikk på en persons statusmerke på kortet for å bytte mellom Betrodd og Ikke autorisert.

Når en henteperson ble lagt til fra personsøket (og dermed er koblet til en personpost), vises telefonnummeret under navnet på kortet **Henting**: mobilnummeret, eller hjemme- eller jobbnummeret hvis det ikke finnes mobilnummer. Klikk på det for å ringe. Personer som bare er lagt til med navn, viser ikke noe telefonnummer.

:::tip
Legg til bilder av betrodde hentepersoner når det er mulig – utsjekkingsskjermen viser bildet, slik at frivillige kan se at personen som står foran dem, er den rette.
:::

## Tilkalling av foresatte og nødvarsling {#page-a-parent-and-emergency-broadcast}

Begge funksjonene sender tekstmeldinger via menighetens tilkoblede tekstmeldingstjeneste – det finnes ingen innebygd SMS-tjeneste, så en av de støttede tjenestene må settes opp først. Hvis din er [WhatsApp](../settings/whatsapp.md), må du ha en annen måte å nå foreldrene på, fordi levering ikke er garantert.

- **Tilkalle en forelder** -- Fra [Live Check-in](live-check-in.md#paging-a-parent) i B1 Admin klikker ansatte på **Page parent** på et innsjekket barns rad for å sende tekstmelding til de voksne i barnets husstand (for eksempel «Kom til barnehagen, takk»).
- **Nødvarsling** -- Fra [Live Check-in](live-check-in.md#emergency-broadcast) kan ansatte sende tekstmelding til de voksne i alle innsjekkede husstander for den valgte gudstjenesten på én gang. For å sende må du skrive **SEND** som bekreftelse.

Begge krever tillatelsen **Edit Attendance**. Personer som har reservert seg mot tekstmeldinger, eller som ikke har registrert mobilnummer, hoppes automatisk over – B1 Admin viser hvor mange meldinger som ble sendt, hvor mange som feilet, og hvor mange som ble hoppet over.

:::info
Tilkalling og nødvarsling finnes ikke lenger på B1 Checkin-kiosken. Ansatte sender dem fra Live Check-in på en telefon, et nettbrett eller en datamaskin som er innlogget i B1 Admin.
:::

## Gjennomgang av utsjekkinger

På en Assisted Check-in- eller Checkout-stasjon finner ansatte familien via sikkerhetskoden, eller etter etternavn eller telefonnummer når hentelappen mangler, og kan sjekke ut noen av barna mens andre blir værende. Hver utsjekking registrerer tidspunktet og hvem som hentet barnet. Medarbeidere kan se dette i B1 Admin:

- **Under gudstjenesten** -- [Live Check-in](live-check-in.md) viser deltakerlisten for hvert rom, og fanen **Pickup history** lister hvem som ble hentet, av hvem og når, for en valgt dato.
- **I dag, per rom** -- På siden Attendance klikker du på **Today** ved siden av et rom for å se hvem som fortsatt er der, og hvem som er hentet. Se [Se hvem som er i et rom i dag](index.md#seeing-who-is-in-a-room-today).
- **Per økt eller person** -- Oppmøtelisten for økten og hver persons oppmøtehistorikk viser **Checked In By**, **Checked Out** og **Picked Up By**. Se [Detaljer om innsjekking](recording-attendance.md#check-in-details).

## Relaterte artikler

- [Innsjekking](check-in.md) — oppsett av kiosk og utstyr
- [Live Check-in](live-check-in.md) — tilsyn med rom, tilkalling av foreldre og nødvarsling under gudstjenesten
- [Utsjekking og barnesikkerhet](../../b1-checkin/check-in/checking-out.md) — utsjekking på kiosken og flyten for kontroll av henting
- [Opprette grupper](../groups/creating-groups.md) — her ligger rominnstillingene
- [Oppsett av oppmøte](setup.md) — gudstjenester, samlingstidspunkter og romtildeling
- [Minimumsalder for private meldinger](../settings/mobile-app.md#member-directory--messaging-settings) — blokkerer nye private samtaler med barn, samtidig som de forblir i medlemsregisteret
