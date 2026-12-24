---
title: "Afslutte innsjekking"
description: "Fullfør en familiers innsjekking på kiosken i B1 Checkin, inkludert romgrenser, utskrift av etiketter, hentesikkerhetskoder og hva appen gjør videre."
---

# Afslutte innsjekking

<div class="article-intro">

Når du har gjennomgått husstanden din og gjort nødvendige gruppetildelinger, er du klar til å fullføre innsjekkingen. Dette er siste steg i arbeidsflyten på kiosken -- appen sender inn oppmøtet, skriver ut etiketter og tilbakestiller seg for neste familie.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Gå gjennom husstanden din](./household-review.md) på skjermbildet for gjennomgang av husstanden
- [Tildel grupper](./group-assignment.md) til familiemedlemmer som skal sjekke inn i en bestemt klasse eller et bestemt program
- Legg eventuelt [til gjester](./adding-guests.md) som besøker familien din

</div>

## Slik sjekker du inn

1. Fra **skjermbildet for gjennomgang av husstanden** trykker du på knappen **Check In** nederst på skjermen. Knappen viser hvor mange som er valgt, for eksempel **Check In -- 3**.
2. Appen sender oppmøtedataene til serveren og viser **Confirming check-in…** til serveren bekrefter dem. Deretter viser den trinnet **Done**: en grønn hake, **You're all set!**, **Have a great service.**, og bildene og fornavnene til alle som er sjekket inn.

Det er alt som skal til. Familiens oppmøte er nå registrert.

Hvis noen du har valgt, allerede har sjekket inn for denne gudstjenesten i dag, vises først et vindu med **Allerede innsjekket**, som nevner dem. Trykk på **Sjekk inn igjen** for å lagre de nye gruppevalgene deres, eller på **Avbryt** for å gå tilbake til husstandsskjermbildet. Innsjekking på nytt oppdaterer innsjekkingen de allerede har, i stedet for å legge til en ny.

Et barn som allerede er hentet, kommer tilbake uten rom valgt. Hvis de kommer tilbake, velger du et rom for å sjekke dem inn igjen. Den tidligere innsjekkingen og hentingen blir stående i registeret.

## Fulle rom og bemanningsforhold {#full-rooms-and-volunteer-ratios}

Hvis menigheten din har konfigurert [sikkerhetsgrenser](../../b1-admin/attendance/checkin-safety.md) for rommene sine, kontrollerer serveren dem før lagring:

- Hvis et valgt rom er **fullt eller stengt**, gjennomføres ikke innsjekkingen, og appen nevner rommet slik at du kan velge et annet.
- Hvis gudstjenestetidspunktet har en [innsjekkingsplan](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) og innsjekkingsvinduet ikke er åpent akkurat nå, avvises også innsjekking til rommene for dette gudstjenestetidspunktet. Skjermbildet **Kan ikke sjekke inn ennå** viser rommet med årsaken «innsjekking er ikke åpen akkurat nå». Trykk på **Endre rom** for å velge et annet gudstjenestetidspunkt eller en annen gruppe. (Gudstjenestetidspunkter som allerede er stengt, vises som **Stengt** på [husstandsskjermbildet](./household-review.md) og kan ikke velges, så du vil vanligvis bare se dette hvis et vindu stenger midt under en innsjekking.)
- En husstand som har sjekket inn for et tidligere gudstjenestetidspunkt, kan komme tilbake senere og legge til et åpent gudstjenestetidspunkt, selv etter at det tidligere vinduet er stengt. Eksisterende innsjekkinger beholdes, og de fører ikke til at den nye innsjekkingen avvises. Det samme gjelder for et rom som staben har stengt etter at husstanden sjekket inn: personer som allerede er i rommet i dag forblir innsjekket, og bare nye innsjekkinger til rommet avvises.
- Når en familie sjekker inn, fyller appen inn rommene de brukte sist gang. Et rom som staben siden har stengt for innsjekking, eller et gudstjenestetidspunkt der innsjekkingen ikke er åpen akkurat nå, utelates fra de forhåndsutfylte valgene, så velg et annet rom for den personen om nødvendig.
- Hvis et barnerom mangler frivillige i forhold til [bemanningskravet](../../b1-admin/attendance/checkin-safety.md#choosing-warn-vs-block), avhenger det av hvordan menigheten din har konfigurert håndhevingen. Med **Warn** viser et vindu **Volunteer ratio warning** hvilket rom som er under bemanningskravet; trykk på **Check In Anyway** for å fortsette, eller **Endre rom** for å gå tilbake. Med **Block** vises rommet på skjermbildet **Kan ikke sjekke inn ennå** som «needs another volunteer».

Ingenting registreres mens en innsjekking avvises, så du kan bytte rom og prøve igjen uten å lage duplikater.

## Utskrift av etiketter {#label-printing}

Hvis en nettverksskriver er konfigurert, skriver appen automatisk ut etiketter når serveren har bekreftet innsjekkingen. Suksessskjermbildet viser **Printing your name tags...** mens det jobbes, og **Name tags printed** når etikettene er sendt til skriveren.

- **Navneetiketter** skrives ut for hver person som er tildelt en gruppe der innstillingen **Print Nametag** er aktivert. Navneetiketter inneholder personens navn, gruppetildelingen og eventuell allergi- eller merknadsinformasjon som er registrert.
- **Hentelapper for foreldre** skrives ut når en innsjekket person er i en gruppe der innstillingen **Parent Pickup** er aktivert. Personer som er innsjekket som **Volunteer**, hoppes over, så en barnepasser som tjenestegjør i et rom med henting av foreldre, får ikke en hentelapp. Hentelappen viser barna, gruppetildelingene deres og en unik **sikkerhetskode på 4 tegn**.

:::info
Den samme sikkerhetskoden vises både på barnets navneetikett og på forelderens hentelapp. Ved henting bruker frivillige kodene til å kontrollere at riktig voksen henter hvert barn.
:::

Sikkerhetskoden genereres på nytt for hver innsjekking og består kun av konsonanter og siffer (vokaler er utelatt for å unngå at det dannes upassende ord).

Hvis menigheten din lager egne navneskilt i [etikettdesigneren](../../b1-admin/attendance/labels.md), kan de også skrive ut barnets **Age**, **Grade** og **Birth Date**, deres **Check-in Type** (Member, Guest eller Volunteer), og navnet og telefonnummeret til voksen som sjekket dem inn.

:::warning
Hvis etikettene ikke skrives ut, åpner du administratorinnstillingene ved å trykke på **menighetslogoen** sju ganger, og trykker deretter på **Change Printer** for å kontrollere tilkoblingen til skriveren. Se [Oppsett av skriver](../getting-started/printer-setup.md) for feilsøkingstrinn.
:::

## Oppmøtemilepæler

Serveren teller hvor mange uker på rad hver person har deltatt i gudstjenesten. Når noen når et multiplum av fem -- 5, 10, 15 uker og så videre -- feirer suksessskjermbildet med konfetti og et banner **Weeks in a Row!**, og det står oppe litt lenger slik at familien ser det. Det trenger ingen oppsett; det skjer automatisk.

## Hvis noe går galt {#if-something-goes-wrong}

**Innsjekkingen kan ikke bekreftes.** Hvis kiosken mister tilkoblingen, eller serveren ikke svarer, viser den **Check-in unconfirmed** -- *Keep children with you. Ask staff to verify attendance before trying again.* -- og ingen etiketter skrives ut. Trykk på **Back to lookup** (kiosken går også dit av seg selv). Innsjekkingen kan være lagret eller ikke, så slå opp familien på nytt: de som ble lagret, viser **Already checked in** på husstandsskjermbildet. Sjekk bare inn de som mangler. Se [Feilsøking og oppførsel uten nett](../getting-started/troubleshooting.md).

**Etikettene skrives ikke ut.** Hvis innsjekkingen ble lagret, men etikettene ikke kan sendes til skriveren, vises et vindu **Labels need attention**: *Check the printer before retrying. Some labels may have printed. Retrying sends the entire set again.* Trykk på **Retry printing** etter at du har fikset skriveren, eller **Continue without printing** for å fullføre uten etiketter – innsjekkingen forblir registrert uansett. Følg menighetens prosedyre for manglende eller doble etiketter; en frivillig kan [skrive dem ut på nytt](./checking-out.md#reprinting-labels) senere fra en Assisted Check-in- eller Checkout-stasjon. Når kiosken kjører i en nettleser, som ikke kan skrive ut, sier vinduet at utskrift krever en native-stasjon.

## Hva skjer etter innsjekking

- Hvis en skriver er konfigurert, skriver appen ut alle etiketter og går deretter automatisk tilbake til **oppslagsskjermbildet**, klar for neste familie.
- Hvis ingen skriver er konfigurert, går appen også automatisk tilbake til **oppslagsskjermbildet**.

Uansett vises suksessskjermbildet i minst 6 sekunder fra det vises (8 sekunder når det markerer at noen har nådd en milepæl for oppmøte), slik at familiene kan se at innsjekkingen fungerte. Hvis utskriften tar lengre tid enn dette, går appen tilbake omtrent halvannet sekund etter at utskriften er ferdig.

En fremdriftslinje **Returning to start...** nederst viser når kiosken tilbakestilles. Du trenger ikke å trykke på noe for å komme tilbake til oppslagsskjermbildet -- appen håndterer overgangen automatisk. Når skjermbildet har vært oppe en liten stund, kan du trykke på det for å gå tilbake med en gang. Et trykk i løpet av de første halvannet sekundene ignoreres, slik at et raskt dobbelttrykk på **Check-in** ikke hopper over det.

:::tip
Appen tilbakestilles fullstendig etter hver innsjekking, så det er ingen risiko for at én familie ser en annen families informasjon.
:::

## Hva som registreres

Når du trykker på **Check In**, sender appen følgende til serveren for hvert husstandsmedlem som har en gruppetildeling:

- **personen** som sjekkes inn
- **tjenesten** vedkommende deltar i
- **gudstjenestetidspunktet** og **gruppen** de er tildelt
- Deres **innsjekkingstype** (Member, Guest eller Volunteer) fra husstandsskjermbildet
- **Hvem som sjekket familien inn** -- personen hvis navn eller telefonnummer ble slått opp, når vedkommende klart er en voksen (ikke merket som barn i husstanden, og 18 år eller eldre etter fødselsdato, eller husstandens hode eller ektefelle når ingen fødselsdato er registrert). Hvis et barns navn ble søkt opp, registreres ingen.

Innsjekkingstidspunktet registreres også. Ansatte ser disse detaljene, sammen med utsjekkingstidspunktet og hvem som hentet barnet, på oppmøtelisten for økten i B1 Admin. Se [Innsjekkingsdetaljer](../../b1-admin/attendance/recording-attendance.md#check-in-details).

Disse dataene vises i B1 Admin under oppmøteseksjonen, der menighetsadministratorene kan se og administrere oppmøteregistreringene. Se [veiledningen for innsjekkingsadministrasjon](../../b1-admin/attendance/check-in.md) for detaljer.

## Relaterte artikler

- [Gjennomgå husstanden din](./household-review.md)
- [Utsjekking og barnesikkerhet](./checking-out.md) -- bruke sikkerhetskoden ved henting
- [Skanne en innsjekkingskode på telefonen](./scanning-codes.md) -- skrive ut etiketter for innsjekking fra telefon
- [Innsjekkingssikkerhet](../../b1-admin/attendance/checkin-safety.md) -- kapasitet, bemanningsforhold og innsjekkingstyper i B1 Admin
- [Etikettdesigner](../../b1-admin/attendance/labels.md)
