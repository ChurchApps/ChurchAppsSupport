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

B1 Church Checkin kommuniserer med ChurchApps-serverne for hvert trinn: laste gudstjenester, søke etter familier, lagre innsjekkinger og registrere hentinger. Den setter **ikke** innsjekkinger i kø når den er frakoblet. Hvis Wi-Fi-en faller midt i en gudstjeneste, kan ikke familier sjekke inn før den er tilbake, og alt som ble trykket under avbruddet, blir ikke registrert. En Assisted Check-in-stasjon kan føre en [venteliste](#keeping-a-waiting-list-during-an-outage), slik at ansatte vet hvem som skal sjekkes inn når forbindelsen kommer tilbake.

Kiosken viser **You're all set!** og skriver ut etiketter først etter at serveren har bekreftet innsjekkingen, slik at en familie aldri går med etiketter for en innsjekking som ikke ble lagret.

Det kiosken lagrer på nettbrettet, slik at den kan komme seg på en god måte:

- **Innloggingstokenet**, valgt menighet, skriver, PIN-kode og innstillinger for stasjonen, slik at den starter på nytt uten å spørre om noe.
- Menighetens **logo, farger og innstillinger for hvileskjerm**, slik at den fortsatt ser riktig ut mens den kobler til igjen.
- De sist nedlastede **etikettmalene**, slik at etikettene fortsatt skrives ut med designet ditt hvis nedlastingen av malen mislykkes ved en gitt lasting.

Hvis nettbrettet starter uten forbindelse, kan ikke velkomstskjermen logge inn og går tilbake til innloggingsskjermen. Gjenopprett forbindelsen og åpne appen på nytt, i stedet for å skrive inn passordet på nytt; den lagrede innloggingen ligger fortsatt på nettbrettet.

### Holde en venteliste under et avbrudd {#keeping-a-waiting-list-during-an-outage}

På en [Assisted Check-in](./admin-settings.md#self-service-and-manned-stations)-stasjon har oppslagsskjermen en knapp **Arrival list** som også viser om kiosken kan nå serveren. Når kiosken ikke kan nå serveren, står det **Offline** på knappen; når serveren svarer igjen, står det **Connected**. Når familier venter, vises antallet, for eksempel **Offline · 3 waiting**.

1. Hold det innloggede nettbrettet åpent, og hold barn sammen med foresatte.
2. Trykk på **Arrival list**. Vinduet **Waiting for check-in** åpnes.
3. Skriv inn de **Last four phone digits** for hver ankommende familie, og trykk på **Add to waiting list**. Listen viser tidspunktet for hver oppføring og når den utløper.
4. Når kiosken viser **Connected**, trykker du på **Look up** ved en oppføring. Kiosken kjører et telefonsøk med de sifrene. Kontroller at du har riktig husstand, og om noen allerede er sjekket inn, og sjekk dem deretter inn som vanlig.
5. Trykk på **Remove** på oppføringen når familien er sjekket inn.

Ventelisten er bare en påminnelse. Den sjekker ikke inn noen, skriver ikke ut etiketter eller hentekoder, og tillater ikke utsjekking. Den lagrer bare de fire siste telefonsifrene, på dette nettbrettet, i inntil to timer, og har plass til opptil 50 oppføringer. Flere familier kan dele de samme fire siste sifrene, så bekreft alltid husstanden. Hvis listen ikke kan lagres, står det i vinduet **Could not update the list. Check device storage or use a paper list.**

Hvis stasjonen starter på nytt, kobler til igjen, logger inn på samme nettbrett med samme ansattkonto og velger menigheten, vises **Resume waiting list** med antallet på gudstjenesteskjermen for en gudstjeneste med oppføringer; velg den og åpne **Arrival list** igjen. Utlogging fjerner ventelisten for alle gudstjenester, så fullfør den først. Hvis du bytter stasjonen til Self Check-in, skjules listen.

## Meldinger ved oppstart

Velkomstskjermen viser hva den gjør: **Initializing...**, **Checking for updates...**, **Downloading update...**, **Logging in...** og **Loading church data...**.

- Appen ser etter en oppdatering over luften hver gang den starter, og installerer den før den fortsetter. Hvis sjekken mislykkes (for eksempel ved manglende forbindelse), fortsetter den med versjonen som allerede er installert.
- Hvis nettbrettet starter før Wi-Fi er klart, viser det **Can't connect. Retrying...** og prøver igjen hvert 5. sekund. Det beholder innloggingen og stasjonsoppsettet sitt, så du trenger ikke å gjøre noe annet enn å vente.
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
| **Check-in unconfirmed** | Innsjekking fullført | Kiosken kunne ikke bekrefte innsjekkingen med serveren, vanligvis fordi forbindelsen brøt. Ingen etiketter skrives ut. Hold barna sammen med familien, trykk på **Back to lookup**, slå opp familien igjen, og sjekk om noen allerede viser **Already checked in** før du sjekker dem inn på nytt. Se [Hvis noe går galt](../check-in/completing-checkin.md#if-something-goes-wrong). |
| **Labels need attention** | Etter innsjekking, reutskrift eller testutskrift | Innsjekkingen ble lagret, men etikettene kunne ikke sendes til skriveren. Sjekk skriveren, og trykk deretter på **Retry printing** (dette sender hele settet på nytt, så noen etiketter kan skrives ut to ganger) eller **Continue without printing**. I en nettleser står det at utskrift krever en native stasjon. |
| **Couldn't add the guest. Please try again.** | Legg til gjest | Personposten kunne ikke lagres. Sjekk forbindelsen og trykk på **Add Guest** igjen. |
| **No active check-ins match that code.** | Skann / Utsjekking | Koden ble ikke funnet blant dagens aktive innsjekkinger. Se [Skanne en innsjekkingskode fra telefonen](../check-in/scanning-codes.md). |
| **Registration failed. Check the connection and Settings Edit permission.** | Register station | Kiosken kunne ikke registrere seg som administrert stasjon. Kontoen som er logget inn, må ha **Edit Church Settings**. Se [Registrere en administrert stasjon](./admin-settings.md#registering-a-managed-station). |

## Etiketter skrives ikke ut {#labels-are-not-printing}

1. Se på **skriverstatusen** til høyre i toppteksten, for eksempel **Last print OK**, **Not detected** eller **Print error**. **No printer** betyr at **No Printer** er valgt på dette nettbrettet. Se [Skriverstatus i toppteksten](./printer-setup.md#the-printer-status-dot).
2. Åpne [skriverinnstillingene](./printer-setup.md) (trykk på skriverstatusen, eller **Change Printer** i [Admin Settings](./admin-settings.md)) og trykk på **Test Print**, eller bruk **Print test label** i [Stasjonsdiagnostikk](./admin-settings.md#station-diagnostics). En testetikett skal skrives ut i løpet av få sekunder.
3. Hvis testen mislykkes:
   - Kontroller at skriveren er slått på og er på **samme Wi-Fi-nettverk** som nettbrettet. Kiosken skriver ut over nettverket, ikke over USB eller Bluetooth.
   - Trykk på **Rescan**. Hvis skriveren ikke blir funnet, [legg den inn med IP-adressen](./printer-setup.md#entering-a-printer-by-ip-address). Skrivere som får ny adresse fra ruteren hver gang de slås på, slutter å skrive ut før de velges på nytt, så gi skriveren en reservert adresse.
   - Brother QL-skrivere skriver bare ut når rullen som er lagt i, har samme etikettstørrelse, **DK-1201 (1.1" x 3.5")**. En feil rull mislykkes uten melding.
   - Hvis en ZPL-, TSPL- eller ESC/POS-skriver skriver ut kodelinjer, ingenting eller en etikett med feil størrelse, velger du et annet språk eller en annen oppløsning. Se [Legge inn en skriver med IP-adresse](./printer-setup.md#entering-a-printer-by-ip-address).
   - Etter at du har endret valget, trykker du på **Save & Restart**.
4. Utvid **Diagnostics** nederst i skriverinnstillingene for å se skriverloggen. Den registrerer hver utskriftsjobb, hvor mange etiketter som ble laget, og eventuelle feil skriverdriveren returnerte. Trykk på **Share** for å sende loggen til kontaktpersonen din for support, eller på **Clear** for å starte på nytt.

Hvis innsjekkingen er fullført, men ingen etiketter kom ut, og familien allerede har gått, kan en [Assisted Check-in- eller Checkout-stasjon](../check-in/checking-out.md#reprinting-labels) skrive ut etikettene deres på nytt fra utsjekkingsskjermen ved hjelp av sikkerhetskoden.

Hvis en innsjekking ga **ingen etiketter i det hele tatt**, men skriveren fungerer, er det sannsynligvis fordi de valgte gruppene ikke har **Print Nametag** eller **Parent Pickup** slått på. En skanning av innsjekking fra telefonen sier da **You're checked in! No labels needed.** Se [Utskrift av etiketter](../check-in/completing-checkin.md#label-printing).

## Problemer med kameraet

Skanneren trenger tilgang til kameraet. Første gang den åpnes, spør nettbrettet om tillatelse; trykk på **Allow**. Hvis kiosken viser **Camera access is needed to scan check-in codes.**, trykk på **Allow Camera**. Hvis den knappen mangler, er tillatelsen avslått permanent -- åpne systeminnstillingene på nettbrettet, finn appen B1 Checkin og gi den tilgang til kameraet der.

Hvis kameraet peker feil vei, trykk på **flip**-knappen i hjørnet av kamerabildet. Både oppslagsskanneren og utsjekkingsskanneren starter med kameraet som er valgt under **Scanner camera** i [Admin Settings](./admin-settings.md#the-admin-settings-options) -- **Front** som standard, for et nettbrett som vender mot familien. For å sjekke kameraet før en gudstjeneste, bruk **Test camera** i [Stasjonsdiagnostikk](./admin-settings.md#station-diagnostics).

## Glemt kiosk-PIN

Det finnes ingen tilbakestilling av PIN-koden inne i appen. Tøm appens data, eller avinstaller og installer den på nytt, og [logg inn](./logging-in.md) og sett den opp igjen. Se [Beskytte kiosken med en PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## En registrert stasjon logget seg selv ut {#a-registered-station-signed-itself-out}

En [administrert stasjon](./admin-settings.md#registering-a-managed-station) går tilbake til innloggingsskjermen når registreringen er trukket tilbake i B1 Admin under **Live Check-in > Stations**. Logg inn med en ansattkonto og registrer nettbrettet på nytt hvis det skal fortsette å kjøre. Hvis modusen endret seg av seg selv, er det noen som endret den på fanen **Stations**; stasjonen bytter innen omtrent 15 sekunder.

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
