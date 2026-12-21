---
title: "Registrere oppmøte"
description: "Før oppmøte for hvert gruppemøte i B1 Admin: opprett en økt, merk hvem som møtte, lagre notater og skriv ut oppmøtelister eller eksporter til regneark."
---

# Registrere oppmøte

<div class="article-intro">

Når kirkesteder, gudstjenestetider og grupper er satt opp, kan du registrere oppmøte manuelt etter hver samling. B1 Admin organiserer oppmøte rundt **økter** -- én økt per gruppe per møtedato. Du oppretter økten, markerer hvem som møtte opp, og dataene går rett inn i oppmøterapportene dine.

</div>

## Opplæringsvideo

<YouTube id="gS8h2rhyMys" title="Registrere og følge opp oppmøte i B1" next="Lage planer og planlegge frivillige i B1" nextUrl="/docs/b1-admin/serving/plans" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Kirkesteder, gudstjenestetider og grupper må være konfigurert. Se [oppsett for oppmøte](setup.md) hvis du ikke har gjort dette ennå.
- Gruppene du vil følge må ha **Følg oppmøte** aktivert. Se [oppsett for oppmøte](setup.md) for detaljer.
- Du trenger tillatelsen **Rediger oppmøte** for å legge til økter og lagre oppmøte i B1 Admin. **Vis oppmøte** lar deg åpne økter og se hvem som var til stede, uten å endre noe. Frivillige som bare har **Vis kun navn** for personer, kan fortsatt registrere oppmøte på denne måten -- de åpner klasser fra **Grupper** og ser medlemmene med navn. Se [kun navn for personer](../settings/roles-permissions.md#people-names-only).

</div>

:::info
Gruppeledere kan se gruppens egne økter og oppmøte i B1 Admin uten noen oppmøtetillatelse. For å registrere oppmøte og skrive møtenotater selv bruker ledere gruppens side på B1.church. Se [Gruppedetaljer](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).
:::

## Slå på oppmøtesporing fra gruppesiden {#turning-on-attendance-tracking-from-the-group-page}

Økter er bare tilgjengelige for grupper der **Følg oppmøte** er slått på. Når den er av, står det i delen **Økter** på [gruppesiden](../groups/group-page.md#sessions) «Turn on attendance tracking to record sessions and check-ins for this group», og når du klikker **All sessions**, vises **Attendance tracking isn't enabled**. Personer med **Rediger grupper** kan klikke **Enable Attendance** på et av stedene for å slå den på med en gang, uten å åpne gruppens innstillinger; øktlisten vises så snart den er lagret. For å slå den av igjen setter du **Følg oppmøte** tilbake til **No** i gruppens innstillinger. Se [Konfigurere gruppeinnstillinger](../groups/creating-groups.md#configuring-group-settings).

## Opprette en økt

En økt representerer én forekomst av et gruppemøte -- for eksempel klassen for 1.-3. trinn på en bestemt søndag.

1. Åpne **B1 Admin**, åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvid **Personer** og klikk **Grupper**.
2. Velg gruppen du vil registrere oppmøte for.
3. I delen **Økter** på gruppens side klikker du **Alle økter**.
4. Klikk **Ny** for å opprette en ny økt.
5. Hvis gruppen er knyttet til en gudstjenestetid, velger du **Gudstjenestetid**. Hvis det er en ikke-planlagt gruppe, vises ikke dette feltet.
6. Velg **Øktdato** -- dette kan være i dag, en tidligere dato eller en fremtidig dato.
7. Klikk **Lagre**.

### Legge til økter for alle klasser i en gudstjenestetid {#adding-sessions-for-every-class-in-a-service-time}

Hvis andre grupper samles på samme gudstjenestetid (for eksempel alle barneklassene dine kl. 09.00 på søndag), kan du opprette øktene for dem i ett steg i stedet for å besøke hver gruppe.

1. Følg stegene over og velg en **Gudstjenestetid**.
2. Kryss av for **Legg også til for de andre _N_ gruppene i _gudstjenestetid_**. Avkrysningsboksen viser hvor mange andre grupper som er knyttet til gudstjenestetiden. Den vises bare når du legger til en ny økt og minst én annen gruppe samles på det tidspunktet.
3. Klikk **Lagre**.

Det opprettes en økt for den nåværende gruppen og for hver av de andre gruppene på samme dato og gudstjenestetid. Grupper som allerede har en økt for den datoen og gudstjenestetiden, hoppes over, så du får ikke dobbeltregistreringer.

:::tip
Du kan opprette økter for tidligere datoer for å registrere oppmøte du ikke har ført ennå, eller opprette dem på forhånd slik at de er klare når gruppen din samles.
:::

## Bla gjennom økter {#browsing-sessions}

Listen **Økter** til venstre i visningen viser gruppens økter, med de nyeste først, og et antall for hvor mange som vises:

- **Årsknapper** over listen filtrerer den til ett år. Det nyeste året er valgt når listen åpnes. Når gruppen har økter i mer enn ett år, klikker du **All Years** for å se dem alle.
- Hver rad viser øktens **dato** og ukedag, gudstjenestetidspunktet hvis det finnes ett, og til høyre antallet personer som er registrert som til stede. Økter med datoer i fremtiden viser **upcoming** i stedet for et antall, og den valgte økten er merket **Active**. Antallene vises for personer som kan se oppmøte, og for gruppens ledere.
- Lange lister deles opp i sider med 25; bruk sidetallene nederst i listen.
- Når du åpner visningen, velges den nyeste økten som ikke er i fremtiden for deg. Klikk på en annen rad for å åpne den øktens oppmøteliste til høyre.

Knappen **New** nederst i listen (vises med **Rediger oppmøte**) legger til en økt, slik det er beskrevet ovenfor. Hvis gruppen ikke har noen økter ennå, minner listen deg på å knytte gruppen til et gudstjenestetidspunkt under **People > Attendance > Setup**. Det er valgfritt, men da kan du velge en **Gudstjenestetid** for hver økt.

## Redigere eller slette en økt {#editing-or-deleting-a-session}

1. I listen **Økter** klikker du på blyant-ikonet **Edit** på øktens rad. Skjemaet **Edit Session** åpnes over oppmøtelisten.
2. Endre **Gudstjenestetid** (for grupper som er knyttet til en), **Øktdato** eller **Notater**, og klikk **Lagre**. Øktlisten og oppmøtelisten oppdateres for å stemme.
3. For å fjerne økten i stedet klikker du **Delete** nederst i skjemaet og bekrefter. Økten forsvinner fra gruppen, og oppmøtet teller ikke lenger i rapportene, så [eksporter den](#exporting-attendance-to-a-spreadsheet) først hvis du trenger en oversikt.

Redigering og sletting av økter krever **Rediger oppmøte**.

## Øktnotater {#session-notes}

Hver økt kan ha notater -- en oppsummering av det som ble gjennomgått, kunngjøringer eller bønneemner.

1. Når du legger til en økt, eller etter at du har klikket på **Rediger**-ikonet (blyant) ved siden av en økt i listen, skriver du i boksen **Notater (det som ble gjennomgått, kunngjøringer, bønneemner)** under datoen. Verktøylinjen lar deg legge til fet tekst, lister og lenker.
2. Klikk **Lagre**.

Notatene vises øverst i øktens oppmøteliste. De er også møtenotatene som gruppens medlemmer leser i delen **Møter** på gruppens side på B1.church, der gruppeledere også kan skrive og redigere dem. Se [Gruppedetaljer](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).

## Registrere oppmøte

Velg en økt for å se oppmøtelisten, med overskriften **Attendance for** og gruppens navn, og øktens dato og gudstjenestetid under. Antallet personer som allerede er registrert som tilstede, vises ved siden av overskriften, sammen med et antall innsjekkede **frivillige** når det finnes noen. Alle gruppemedlemmer vises med en avkrysningsboks, sortert etter etternavn, og alle som allerede er registrert som tilstede, er krysset av. En kolonne **Type** viser en brikke for **Volunteer** eller **Guest** for innsjekkinger på kiosk, og en brikke for **Guest** for alle som ikke er medlemmer av gruppen.

1. Kryss av boksen ved siden av hver person som deltok. Bruk **Velg alle** eller **Velg ingen** for å endre alle samtidig.
2. Antallet over listen (for eksempel «12 av 15 til stede») oppdateres etter hvert som du krysser av.
3. Klikk **Lagre oppmøte**. Ingenting registreres før du lagrer, og en melding bekrefter når lagringen er ferdig. Hvis du prøver å lukke eller laste inn nettleserfanen på nytt mens en lagring fortsatt pågår, varsler nettleseren deg først, slik at endringene ikke går tapt.

Hvis du fjerner avkrysningen for noen som tidligere var registrert som tilstede, og deretter lagrer, fjernes de fra økten. **Lagre oppmøte** forblir deaktivert til du endrer minst én avkrysningsboks, og avkrysningsboksene kan bare leses av personer uten **Rediger oppmøte**.

### Legge til gjester

For å registrere noen som ikke er medlem av gruppen, søker du etter dem i boksen **Add Person** under oppmøtelisten. Hvis de ikke finnes i databasen din ennå, kan du opprette dem fra søket. Uansett blir de lagt til i listen allerede avkrysset. Klikk **Lagre oppmøte** for å registrere dem.

## Innsjekkingsdetaljer {#check-in-details}

Når personer sjekker inn på en [B1 Checkin-kiosk](check-in.md) eller gjennom [selvinnsjekking](../../b1-church/checkin/self-checkin.md), viser oppmøtelisten for økten ekstra kolonner ved siden av hvert navn:

| Kolonne | Det den viser |
|--------|---------------|
| **Checked In** | Tidspunktet personen sjekket inn. Vises alltid. |
| **Checked In By** | Voksenpersonen som sjekket familien inn. På kiosken er dette den voksne hvis navn eller telefonnummer ble søkt opp; ved selvinnsjekking er det medlemmet som var innlogget. Tomt når ingen tydelig voksen gjorde oppslaget (for eksempel når et barns navn ble søkt opp). |
| **Checked Out** | Tidspunktet barnet ble sjekket ut ved en Assisted Check-in- eller Checkout-stasjon. |
| **Picked Up By** | Navnet som ble valgt på kioskens utsjekkingsskjerm. En overstyring av en henting som ikke er godkjent, vises som «OVERRIDE:» etterfulgt av navnet og, i klammer, ID-en til stasjonen eller ansattkontoen som registrerte den. |

**Checked In By**, **Checked Out** og **Picked Up By** vises først når minst én person i økten har en verdi. Personer som er merket til stede manuelt, viser en strek.

De samme kolonnene finnes i personens fullstendige oppmøtehistorikk: åpne profilen deres, finn oppsummeringen **Attendance** og klikk **All years**. Se [Legge til personer](../people/adding-people.md) for resten av profilen.

:::tip
For å se alle i ett rom i dag, og hvem som ennå ikke er hentet, klikker du **Today** ved siden av rommet på [siden for oppmøte](index.md#seeing-who-is-in-a-room-today).
:::

## Se hvilke grupper som fortsatt mangler oppmøte

Når flere klasser samles på samme gudstjenestetid, kan du se med en gang hvilke som fortsatt må få registrert oppmøtet sitt for den datoen.

1. Åpne en økt som har en gudstjenestetid.
2. Klikk **Hvem mangler fortsatt oppmøte** øverst i oppmøtelisten.
3. En dialog viser alle grupper som er knyttet til gudstjenestetiden, med en oppsummering som «5 av 8 grupper registrert» øverst.

Grupper uten noen registrert som tilstede for den datoen viser en brikke for **Ikke registrert** og listes først. Grupper som har oppmøte, viser **Registrert** med antallet personer som er registrert som tilstede (for eksempel «Registrert (12)»). Klikk på gruppens navn for å åpne gruppens økter med økten for samme dato allerede valgt, slik at du kan registrere oppmøtet med en gang. Hvis gruppen ikke har en økt for den datoen ennå, åpnes listen over økter slik at du kan legge til en.

:::tip
Kombiner dette med **Skriv ut alle klasser** og [å legge til økter for alle klasser i en gudstjenestetid](#adding-sessions-for-every-class-in-a-service-time): opprett øktene, del ut navnelister, og bruk deretter **Hvem mangler fortsatt oppmøte** for å se hvilke lister som ikke er ført inn ennå.
:::

## Skrive ut en navneliste {#printing-a-roll-sheet}

En navneliste er en utskrivbar klasseliste som lærere kan krysse av for hånd og levere tilbake til deg for å føre inn senere. Hver liste viser kirkens logo (**logo for lys bakgrunn** fra [Nettsted > Utseende](../website/appearance.md), hvis du har lastet opp en) med kirkens navn under, klassen, en stor linje for **Dato** under klassenavnet, og gudstjenestetiden. Medlemmene vises i to kolonner (les nedover i venstre kolonne, deretter høyre) slik at flere navn får plass på en side, og alle medlemmer har bokser for **Til stede** og **Fraværende**. Det finnes tomme linjer for besøkende og et område for **Lærer / Notater**.

- **Fra en økt** -- Klikk på ikonet **Skriv ut navneliste** (skriver) øverst i øktens oppmøteliste. Listen er datert med øktens dato og viser øktens gudstjenestetid. Ikonet vises for personer med **View Group Members** og for gruppens ledere.
- **Alle klasser for en gudstjeneste** -- Hvis økten har en gudstjenestetid, klikker du **Skriv ut alle klasser** for å skrive ut én liste per klasse som er knyttet til gudstjenestetiden. Hver klasse skrives ut på sin egen side. Dette krever **View Group Members**.
- **Fra medlemslisten** -- På gruppens side klikker du **Alle medlemmer**, deretter ikonet **Skriv ut navneliste** over medlemslisten og velger **Oppmøteliste** for å skrive ut en udatert liste. Den samme menyen har et oppsett for **Kontaktliste** med hvert medlems telefon, e-post og adresse -- se [Skrive ut medlemslisten](../groups/group-members.md#printing-the-member-list).

Listen åpnes i en ny fane, og nettleserens utskriftsdialog vises automatisk.

## Eksportere oppmøte til et regneark {#exporting-attendance-to-a-spreadsheet}

Du kan laste ned en oversikt over økten som en CSV-fil for bruk i Excel, Numbers eller Google Sheets.

1. Åpne økten du vil eksportere.
2. Klikk knappen **Eksporter** øverst i oppmøtelisten. Den vises når økten har minst én person registrert, for personer med **View Attendance**.
3. Åpne den nedlastede filen (navngitt etter gruppen, for eksempel `Kids Room 1_visits.csv`) i regnearkprogrammet ditt.

Filen har én rad per gruppemedlem med navnet deres og om de var til stede eller fraværende, pluss øktens dato og øktens notater. For personer som sjekket inn på en kiosk eller på telefonen sin, har den også innsjekkingsdetaljene: **checkinTime**, **checkedInBy**, **checkoutTime**, **pickedUpBy** og **checkinType** (member, guest eller volunteer).

## Se registrert oppmøte

Etter at du har registrert økter, vises dataene i oppmøterapportene dine.

- **Fane for oppmøtetrend** (under **Alle år** på siden for oppmøte) -- viser trender for hele kirken over tid. Se [Følge opp oppmøte](tracking-attendance.md).
- **Fane for gruppeoppmøte** -- viser oppmøte fordelt på de enkelte gruppene. Se [Oppmøterapporter](../reports/attendance-reports.md#group-attendance).

:::tip
Hvis en økt du nettopp opprettet ikke vises i rapportene med en gang, må du kontrollere at øktdatoen ligger innenfor datointervallet som er valgt i rapportfiltrene.
:::
