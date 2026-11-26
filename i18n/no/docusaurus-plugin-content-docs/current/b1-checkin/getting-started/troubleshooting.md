---
title: "Feilsøking og drift uten nettforbindelse"
sidebar_label: "Feilsøking"
description: "Løs vanlige problemer med B1 Checkin-kiosken: ingen gudstjenester, mislykkede søk, etiketter som ikke skrives ut, kameratilgang, glemte PIN-koder, og hva kiosken kan og ikke kan gjøre uten internett."
---

# Feilsøking og drift uten nettforbindelse

<div class="article-intro">

De fleste problemene med kiosken skyldes ett av tre forhold: nettbrettet har mistet internettforbindelsen, skriveren er ikke tilgjengelig, eller noe er ikke satt opp i B1 Admin ennå. Denne siden lister meldingene kiosken viser, hva hver av dem betyr, og hva du bør gjøre.

</div>

## Kiosken trenger en internettforbindelse

B1 Church Checkin kommuniserer med ChurchApps-serverne for hvert trinn: laste gudstjenester, søke etter familier, lagre innsjekkinger og sende tekstmeldinger til foreldre. Den setter **ikke** innsjekkinger i kø når den er frakoblet. Hvis Wi-Fi-en faller midt i en gudstjeneste, kan ikke familier sjekke inn før den er tilbake, og alt som ble trykket under avbruddet, blir ikke registrert.

Det kiosken lagrer på nettbrettet, slik at den kan komme seg på en god måte:

- **Innloggingstokenet**, valgt menighet, skriver, PIN-kode og innstillinger for stasjonen, slik at den starter på nytt uten å spørre om noe.
- Menighetens **logo, farger og innstillinger for hvileskjerm**, slik at den fortsatt ser riktig ut mens den kobler til igjen.
- De sist nedlastede **etikettmalene**, slik at etikettene fortsatt skrives ut med designet ditt hvis nedlastingen av malen mislykkes ved en gitt lasting.

Hvis nettbrettet starter uten forbindelse, kan ikke velkomstskjermen logge inn og går tilbake til innloggingsskjermen. Gjenopprett forbindelsen og åpne appen på nytt, i stedet for å skrive inn passordet på nytt; den lagrede innloggingen ligger fortsatt på nettbrettet.

## Meldinger ved oppstart

Velkomstskjermen viser hva den gjør: **Initializing...**, **Checking for updates...**, **Downloading update...**, **Logging in...** og **Loading church data...**.

- Appen ser etter en oppdatering over luften hver gang den starter, og installerer den før den fortsetter. Hvis sjekken mislykkes (for eksempel ved manglende forbindelse), fortsetter den med versjonen som allerede er installert.
- Hvis den lagrede innloggingen ikke lenger er gyldig, går kiosken tilbake til [innloggingsskjermen](./logging-in.md).

## Meldinger på kiosken og hva du gjør

| Melding | Hvor | Årsak og løsning |
|---|---|---|
| **No check-in access** | Valg av menighet | Kontoen har ingen menighet der den har tillatelsen **Checkin** eller **Rediger oppmøte**. Be en administrator legge den til under **Innstillinger > Roller** -- se [Kontoer for innsjekkingskiosk](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts). Trykk på **Logout** og logg inn igjen når den er lagt til. |
| **Couldn't load services.** | Gudstjenesteskjermen | Nettbrettet kunne ikke nå serveren. Sjekk Wi-Fi-en og trykk på **Try again**. |
| **No services set up yet** | Gudstjenesteskjermen | Det finnes ingen gudstjenester i B1 Admin. Se [veiledningen for oppmøteoppsett](../../b1-admin/attendance/setup.md). |
| **Check-in for this service opens ...** / **Check-in isn't open for this service right now.** | Gudstjenesteskjermen | Hvert gudstjenestetidspunkt har en [tidsplan for innsjekking](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule), og alle tidsvinduene er stengt. Vent, velg en annen gudstjeneste, eller be en administrator utvide tidsvinduet. Kontroller at klokken og tidssonen på nettbrettet er riktige. |
| **Unable to complete search. Please try again.** | Oppslag | Søkeforespørselen mislyktes. Sjekk forbindelsen og trykk på **Try again**. |
| **No Matches Found** | Oppslag | Ingen person samsvarer med sifrene eller bokstavene som er skrevet inn. Prøv den andre søkemodusen, eller legg til familien i B1 Admin. Førstegangsbesøkende kan bruke [Registrer som gjest](../check-in/looking-up-members.md#registering-as-a-guest) hvis det er aktivert. |
| **No household members found** | Husstand | Husstanden til personen ble lastet tom. Kontroller personens husstand i B1 Admin. |
| **No groups available for this time** | Velg gruppe | Det er ikke koblet noen grupper til det tidspunktet for gudstjenesten. Se [oppsett av oppmøte](../../b1-admin/attendance/setup.md). |
| **Can't check in yet** | Innsjekking fullført | Et rom er fullt, stengt, mangler frivillige, eller tidsvinduet er lukket. Trykk på **Change Rooms** og velg et annet. Se [Fulle rom og forholdstall for frivillige](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios). |
| **Something didn't go through -- please see a volunteer.** | Innsjekking fullført | Innsjekkingen eller utskriften av etiketten mislyktes, vanligvis fordi forbindelsen brøt. Kiosken går tilbake til oppslagsskjermen; slå opp familien igjen og sjekk dem inn en gang til. De som ble lagret, viser **Already checked in**. |
| **Couldn't add the guest. Please try again.** | Legg til gjest | Personposten kunne ikke lagres. Sjekk forbindelsen og trykk på **Add Guest** igjen. |
| **No active check-ins match that code.** | Skann / Utsjekking | Koden ble ikke funnet blant dagens aktive innsjekkinger. Se [Skanne en innsjekkingskode fra telefonen](../check-in/scanning-codes.md). |
| **No SMS provider configured** | Page parent / Nødkunngjøring | Menigheten har ingen tilkoblet leverandør for tekstmeldinger. Se [Personsøk forelder og nødkunngjøring](../../b1-admin/attendance/checkin-safety.md#page-a-parent-and-emergency-broadcast). |

## Etiketter skrives ikke ut {#labels-are-not-printing}

1. Se på **statusprikken for skriveren** til høyre i toppteksten. Grønn betyr at skriveren meldte klar, rød betyr at den meldte en feil, og gul betyr at den ikke har svart ennå. Ingen prikk i det hele tatt betyr at **No Printer** er valgt på dette nettbrettet.
2. Åpne [skriverinnstillingene](./printer-setup.md) (trykk på prikken, eller **Change Printer** i [Admin Settings](./admin-settings.md)) og trykk på **Test Print**. En testetikett skal skrives ut i løpet av få sekunder.
3. Hvis testen mislykkes:
   - Kontroller at skriveren er slått på og er på **samme Wi-Fi-nettverk** som nettbrettet. Kiosken skriver ut over nettverket, ikke over USB eller Bluetooth.
   - Trykk på **Rescan**. Hvis skriveren ikke blir funnet, [legg den inn med IP-adressen](./printer-setup.md#entering-a-printer-by-ip-address). Skrivere som får ny adresse fra ruteren hver gang de slås på, slutter å skrive ut før de velges på nytt, så gi skriveren en reservert adresse.
   - Brother QL-skrivere skriver bare ut når rullen som er lagt i, har samme etikettstørrelse, **DK-1201 (1.1" x 3.5")**. En feil rull mislykkes uten melding.
   - Etter at du har endret valget, trykker du på **Save & Restart**.
4. Utvid **Diagnostics** nederst i skriverinnstillingene for å se skriverloggen. Den registrerer hver utskriftsjobb, hvor mange etiketter som ble laget, og eventuelle feil skriverdriveren returnerte. Trykk på **Share** for å sende loggen til kontaktpersonen din for support, eller på **Clear** for å starte på nytt.

Hvis innsjekkingen er fullført, men ingen etiketter kom ut, og familien allerede har gått, kan en [bemannet stasjon](../check-in/checking-out.md#reprinting-labels) skrive ut etikettene deres på nytt fra utsjekkingsskjermen ved hjelp av sikkerhetskoden.

Hvis en innsjekking ga **ingen etiketter i det hele tatt**, men skriveren fungerer, er det sannsynligvis fordi de valgte gruppene ikke har **Print Nametag** eller **Parent Pickup** slått på. En skanning av innsjekking fra telefonen sier da **You're checked in! No labels needed.** Se [Utskrift av etiketter](../check-in/completing-checkin.md#label-printing).

## Problemer med kameraet

Skanneren trenger tilgang til kameraet. Første gang den åpnes, spør nettbrettet om tillatelse; trykk på **Allow**. Hvis kiosken viser **Camera access is needed to scan check-in codes.**, trykk på **Allow Camera**. Hvis den knappen mangler, er tillatelsen avslått permanent -- åpne systeminnstillingene på nettbrettet, finn appen B1 Checkin og gi den tilgang til kameraet der.

Hvis kameraet peker feil vei, trykk på **flip**-knappen i hjørnet av kamerabildet. Oppslagsskanneren starter med **front**-kameraet (for et nettbrett som vender mot familien); utsjekkingsskanneren starter med **bak**-kameraet.

## Glemt kiosk-PIN

Det finnes ingen tilbakestilling av PIN-koden inne i appen. Tøm appens data, eller avinstaller og installer den på nytt, og [logg inn](./logging-in.md) og sett den opp igjen. Se [Beskytte kiosken med en PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## Kiosken viser feil gudstjeneste, menighet eller profil

- **Feil gudstjeneste** -- åpne [Admin Settings](./admin-settings.md) og trykk på **Change Service**.
- **Feil menighet** -- trykk på **Logout** i Admin Settings, logg inn og velg riktig menighet.
- **Gammel logo eller gamle farger** -- trykk på **Change Service** eller start appen på nytt, slik at kiosken laster temaet på nytt. Se [Når endringer i utseendet trer i kraft](./kiosk-display.md#when-appearance-changes-take-effect).

## Få hjelp

Send en e-post til [support@churchapps.org](mailto:support@churchapps.org) med **versjonsnummeret** for appen (vises nederst på innloggingsskjermen og på Admin Settings-skjermen), modellen på nettbrettet, modellen på skriveren, og en kopi av loggen fra **Diagnostics** hvis problemet gjelder utskrift.

## Relaterte artikler

- [Skriveroppsett](./printer-setup.md)
- [Admin-innstillinger og kiosk-PIN](./admin-settings.md)
- [Fullfør innsjekking](../check-in/completing-checkin.md)
- [Barnesikkerhet ved innsjekking](../../b1-admin/attendance/checkin-safety.md)
