---
title: "Tildele grupper"
description: "Velg gruppe eller klasse for hvert familiemedlem og tidspunkt i B1 Checkin, med kategorier, veiledning etter alder og klassetrinn, advarsler for stengte rom og alternativet No group."
---

# Tildele grupper

<div class="article-intro">

Når du trykker på en gudstjenestetidspunkt-knapp på husstandsgjennomgangsskjermen, åpner appen skjermen **Select a Group**. Her velger du hvilken gruppe eller klasse et familiemedlem skal delta i for det spesifikke gudstjenestetidspunktet.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Gjennomgå husstanden din](./household-review.md) på husstandsgjennomgangsskjermen
- Utvid medlemmet du vil tildele, og trykk på en gudstjenestetidspunkt-knapp
- Sørg for at kirkeadministratoren din har [opprettet grupper](../../b1-admin/groups/creating-groups.md) og koblet dem til gudstjenestetidspunkter i B1 Admin

</div>

## Hvordan grupper er organisert

Øverst på skjermen vises hvem du velger for -- **Choosing for Emma Smith -- 9:00 AM**, med personens bilde -- slik at du ikke blander sammen søsken.

Grupper vises i **kategorier**. Hver kategori vises som et kort som viser:

- **Kategorinavnet** (for eksempel «Barn», «Ungdom», «Voksne»)
- **Antall grupper** i den kategorien

Trykk på et kategorikort for å utvide det og se de enkelte gruppene inni. Trykk igjen for å slå det sammen. Hvis det bare finnes én kategori, er den utvidet for deg; hvis personen allerede har en gruppe for dette gudstjenestetidspunktet, åpnes den gruppens kategori automatisk.

## Velge en gruppe

1. Trykk på en **kategori** for å utvide den.
2. Se gjennom listen over grupper i den kategorien. Hver gruppe viser navnet sitt med en valgsirkel til høyre; gruppen som er tildelt nå, er merket med en hake.
3. Trykk på **gruppenavnet** du vil tildele.

Appen lagrer valget ditt og fører deg tilbake til [husstandsgjennomgangsskjermen](./household-review.md). Gudstjenestetidspunkt-knappen for det medlemmet viser nå navnet på gruppen du valgte.

## Veiledning for alder og klassetrinn {#age-and-grade-guidance}

Hvis kirken din har angitt alders- eller klassetrinnsintervaller på rommene sine, veileder listen deg til det rette:

- Rom personen kvalifiserer for, har en merkelapp **Eligible**, er farget grønne og flyter til toppen av kategorien.
- Rom utenfor deres alder eller klassetrinn har en merkelapp **Outside age range**, er nedtonet og synker til bunnen.
- Rom uten intervall, eller personer uten fødselsdato eller klassetrinn registrert, viser ingen merkelapp.

Et nedtonet rom kan fortsatt velges: når du trykker på det, spør appen **Emma Smith is outside Nursery's age range -- check in anyway?** Trykk på **Check In Anyway** for å tildele det, eller **Cancel** for å velge et annet rom. Alder og klassetrinn beregnes ut fra kirkens dato for klassetrinnsopprykk, slik at rommene holder seg nøyaktige på tvers av overgangen til nytt skoleår. Ansatte setter opp intervallene i B1 Admin; se [Veiledning for alders- og klassetrinnsrom](../../b1-admin/attendance/checkin-safety.md#age-and-grade-room-guidance).

## Stengte rom

Mens du velger, sjekker kiosken statusen til hvert rom med serveren omtrent hvert 30. sekund. Et åpent rom viser et grønt merke **Open**, eller et rødt merke **Full** når det har nådd sin [kapasitet](../../b1-admin/attendance/checkin-safety.md#room-capacity-and-closing-a-room). Et fullt rom kan fortsatt trykkes på, men serveren avviser innsjekking dit, så velg et annet rom.

Et rom som ansatte har stengt i B1 Admin, viser et rødt merke **Closed** og er nedtonet. Når et rom stenges i B1 Admin, vises det på kiosken i løpet av omtrent 30 sekunder, uten at du må velge tjenesten på nytt. Når du trykker på det, spør appen **Nursery is closed for check-in -- check in anyway?** Trykk på **Check In Anyway** bare hvis en ansatt sier det; ellers **Cancel** og velg et åpent rom. Selv om du går videre, kan serveren fortsatt avvise innsjekkingen hvis rommet er fullt eller stengt; se [Fulle rom og frivilligforhold](./completing-checkin.md#full-rooms-and-volunteer-ratios).

## Velge «No group»

Hvis et familiemedlem ikke skal tildeles noen gruppe for dette gudstjenestetidspunktet, trykker du på **No group this time** nederst på skjermen. Dette fjerner enhver eksisterende gruppetildeling for det gudstjenestetidspunktet og fører deg tilbake til husstandsgjennomgangsskjermen.

:::tip
Bruk **No group this time** for voksne som deltar på hovedgudstjenesten og ikke trenger å sjekke inn på en bestemt gruppe eller klasse. En person uten gruppe for noe gudstjenestetidspunkt blir ikke sjekket inn i det hele tatt.
:::

## Endre en gruppetildeling

For å endre en gruppetildeling som allerede er gjort:

1. Gå tilbake til [husstandsgjennomgangsskjermen](./household-review.md).
2. Utvid medlemmet hvis gruppe du vil endre.
3. Trykk på gudstjenestetidspunkt-knappen (som nå viser navnet på den for øyeblikket tildelte gruppen).
4. Velg en annen gruppe, eller trykk på **No group this time**.

Trykk på **tilbake-pilen** ved siden av tittelen **Select a Group** for å gå tilbake uten å endre noe.

:::info
Grupper og kategorier konfigureres av kirkeadministratoren din i B1 Admin. Hvis en gruppe mangler eller er i feil kategori, ber du administratoren din om å oppdatere [gruppeinnstillingene](../../b1-admin/groups/creating-groups.md). Hvis skjermen sier **No groups available for this time**, er ingen grupper koblet til det gudstjenestetidspunktet ennå.
:::

## Neste steg

Etter at du har tildelt grupper, går du tilbake til [husstandsgjennomgangsskjermen](./household-review.md) for å:

- Tildele grupper til flere familiemedlemmer
- [Legge til en gjest](./adding-guests.md) hvis noen er på besøk med familien din
- [Fullføre innsjekking](./completing-checkin.md) når alle tildelinger er klare

## Relaterte artikler

- [Gjennomgå husstanden din](./household-review.md)
- [Fullføre innsjekking](./completing-checkin.md)
- [Sikkerhet ved innsjekking](../../b1-admin/attendance/checkin-safety.md) -- kapasitet, stengte rom og alderintervaller i B1 Admin
