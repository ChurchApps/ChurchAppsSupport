---
title: "Gjennomgå husstanden din"
description: "Gjennomgå husstanden din i B1 Checkin etter at du har valgt en person, og tilordne grupper for hvert gudstjenestetidspunkt og merk gjester eller frivillige før innsjekking."
---

# Gjennomgå husstanden din

<div class="article-intro">

Etter at du har valgt en person fra søkeresultatene, laster appen hele husstanden din og viser den på gjennomgangsskjermen for husstanden. Dette er knutepunktet i innsjekkingsprosessen, der du kan se alle i familien din og administrere gruppetilordningene deres før innsjekking.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Velg en tjeneste](./selecting-service.md) fra tjenesteskjermen
- [Slå opp et medlem](./looking-up-members.md) og velg dem fra søkeresultatene

</div>

## Innsjekkingsmelding {#check-in-announcement}

Hvis menigheten din har satt en innsjekkingsmelding, vises et vindu med **Announcement** først, før husstandsskjermen. Les meldingen og trykk **OK** for å fortsette. Hver familie ser den én gang; den kommer ikke tilbake når du går tilbake til denne skjermen etter å ha lagt til en gjest eller endret rom. Ansatte i menigheten angir meldingen i B1 Admin; se [Innsjekkingsmelding](../../b1-admin/attendance/check-in.md#check-in-announcement).

## Vise husstandsmedlemmer

Skjermen har tittelen **Who's checking in?** med en fremdriftsindikator **Find / Select / Done** over seg; du er på trinnet **Select**. Hvert husstandsmedlem vises som et kort. Medlemmer med medlemsstatus **Deceased** er tatt bort fra listen; inaktive medlemmer vises fortsatt, siden de kan komme tilbake. Hvert kort har:

- Vedkommendes **bilde** (eller et plassholderikon hvis det ikke finnes noe bilde)
- Vedkommendes **visningsnavn**
- Et **sammendrag av gjeldende gruppetilordninger** (vist som små brikker under navnet når kortet er skjult)
- Et merke **Allerede innsjekket** hvis vedkommende allerede er sjekket inn for denne tjenesten i dag
- Et gult **varselmerke** som viser vedkommendes **merknader for navnelapp** (allergier eller andre varsler) når det finnes noen
- En **blyantikon** på [Assisted Check-in-stasjoner](../getting-started/admin-settings.md#self-service-and-manned-stations) for å [redigere personens profil](#editing-a-profile-manned-stations)
- En **pil for å utvide/skjule** på høyre side

Et kort får en farget stripe langs venstre kant når personen har minst én gruppe valgt. Hvis husstanden lastes uten noen i den, viser skjermen **No household members found**.

## Utvide et medlem

Trykk på et medlems kort for å utvide det. Hvis personen har merknader for navnelapp, gjentas de i et gult varsel øverst på det utvidede kortet. Under det ser du en rad for hvert **gudstjenestetidspunkt** i den valgte tjenesten, tidligst først. Gudstjenestetidspunkter sorteres etter planlagt dag og starttidspunkt når dette er angitt, ellers etter tidspunktet i navnet (slik at «9:00» kommer før «10:30»). Gudstjenestetidspunkter uten tidspunkt i navnet kommer sist, alfabetisk. Hver rad viser:

- **Navnet på gudstjenestetidspunktet** (for eksempel «9:00» eller «11:00»)
- **Gruppene som tilbys** på dette gudstjenestetidspunktet, listet under navnet (for eksempel «Spedbarn, Førskole, Voksen bibelklasse»), slik at du kan se hvilke klasser som er tilgjengelige før du velger
- En **knapp** som viser den gruppen som er tilordnet akkurat nå, eller «Velg gruppe» hvis ingen gruppe er tilordnet ennå

Hvis et gudstjenestetidspunkt har en [innsjekkingsplan](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) og vinduet er stengt akkurat nå, viser raden **Stengt** i stedet for en knapp – sammen med neste åpningstidspunkt når det finnes, for eksempel **Stengt · åpner søn 9:30**. Hvis personen allerede er innsjekket for dette gudstjenestetidspunktet, viser raden i stedet gruppen deres med en hakemerke, for eksempel **Barnerom 1 · Innsjekket**, slik at du kan se hvor de er, selv om vinduet er stengt.

Trykk på gruppeknappen for å gå til [skjermen for gruppevalg](./group-assignment.md), der du kan velge eller endre gruppen for personen og gudstjenestetidspunktet.

Det utvidede kortet viser også brikkene **Medlem**, **Gjest** og **Frivillig**. Trykk på en av dem for å angi hvordan denne personen sjekkes inn. Medlem er standard, unntatt at en som sjekket inn som **Frivillig** sist, starter på **Frivillig**, slik at faste frivillige ikke må endre det hver uke. En gjest du nettopp har lagt til, starter på **Gjest**. Typen har betydning for barnerommene: frivillige teller med i rommets forhold mellom frivillige og barn, og gjester teller mot eventuell gjestekapasitet som menigheten har angitt.

Trykk på medlemmets kort igjen for å skjule det.

## Redigere en profil (Assisted Check-in-stasjoner) {#editing-a-profile-manned-stations}

På en stasjon i [Assisted Check-in-modus](../getting-started/admin-settings.md#self-service-and-manned-stations) har hvert medlemskort et **blyantikon** (unntatt på en [registrert stasjon](../getting-started/admin-settings.md#registering-a-managed-station), som ikke kan redigere profiler). En frivillig kan trykke på det for å rette en post med en gang uten å åpne B1 Admin:

1. Trykk på **blyanten** på medlemmets kort. Vinduet **Edit Profile** laster personens gjeldende opplysninger.
2. Endre et av feltene **First Name**, **Last Name**, **Birth Date** (angitt som `YYYY-MM-DD`), **Mobile Phone**, **Email** eller **Name Tag Notes**. En fødselsdato som ikke er en gyldig dag, eller som ligger i fremtiden, viser **Skriv inn en gyldig dato i formatet YYYY-MM-DD.** og lagres ikke.
3. Trykk på **Save**. **Save** er deaktivert til begge navnene er fylt ut. Trykk på **Cancel** for å lukke uten å lagre.

Bare disse feltene endres; alt annet på personens post blir stående. En korrigert fødselsdato påvirker umiddelbart [aldersveiledningen](./group-assignment.md#age-and-grade-guidance) og den utskrevne alderen, og merknader for navnelapp skrives ut på etikettene. Hvis posten ikke kan lastes eller lagres, viser vinduet **Couldn't load this person. Please try again.** eller **Couldn't save. Please try again.**

:::tip
Merknader for navnelapp er stedet for allergier og medisinske varsler. De vises som et varselmerke på husstandsskjermen og skrives ut på barnets navnelapp og hentelappen.
:::

:::tip
Du trenger ikke tilordne hvert familiemedlem til en gruppe. Voksne som deltar i hovedgudstjenesten, kan stå uten gruppetilordning. Tilordne bare grupper til medlemmer som skal sjekkes inn i en bestemt klasse eller et bestemt program.
:::

## Navigere fra denne skjermen

Fra gjennomgangsskjermen for husstanden har du tre valgmuligheter:

- **Utvid et medlem** og trykk på knappen for et gudstjenestetidspunkt for å [tilordne eller endre en gruppe](./group-assignment.md).
- **Trykk på knappen Add a Guest** under medlemslisten for å [legge til en gjest](./adding-guests.md) i husstanden din.
- **Trykk på knappen Check In** nederst på skjermen for å [fullføre innsjekkingen](./completing-checkin.md) for alle i husstanden. Knappen viser hvor mange som er valgt – for eksempel **Check In -- 3** – og er deaktivert med hintet **Choose a group for at least one person** til noen har en gruppe.

Trykk på **tilbakepilen** ved siden av tittelen for å gå tilbake til oppslagsskjermen og starte på nytt med en annen familie.

:::info
Alle gruppetilordninger fra en tidligere innsjekking til samme tjeneste lastes inn automatisk. Hvis barna dine deltar i de samme gruppene hver uke, trenger du kanskje ikke å endre noe – bare gjennomgå og sjekk inn.
:::

## Neste steg

- [Tilordne grupper](./group-assignment.md) til familiemedlemmer som skal sjekkes inn i en bestemt klasse eller et bestemt program.
- [Legg til en gjest](./adding-guests.md) hvis noen er på besøk sammen med familien din.
- [Fullfør innsjekking](./completing-checkin.md) når tilordningene for alle ser riktige ut.
