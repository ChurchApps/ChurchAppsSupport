---
title: "Selvinnsjekking med B1 Checkin og B1 Admin"
sidebar_label: "Innsjekking"
description: "Sett opp selvinnsjekking til gudstjenester med appen B1 Checkin i B1 Admin, med enheter, kioskkontoer, tidsplaner, profilering og QR-registrering av gjester."
---

# Innsjekking

<div class="article-intro">

B1 Admin støtter selvinnsjekking til gudstjenester gjennom den tilhørende appen **B1 Checkin**. Medlemmer kan sjekke seg selv og familien sin inn ved kiosker eller dedikerte enheter når de kommer, noe som gjør prosessen raskere og reduserer arbeidsbyrden for frivillige. Hver innsjekking registreres automatisk som oppmøte.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Menighetene, gudstjenestetidspunktene og gruppene dine må være satt opp i [oppmøteoppsett](setup.md).
- Du trenger [personer i databasen](../people/adding-people.md) med [husstander](../people/adding-people.md#managing-households) satt opp, slik at familier kan sjekke inn sammen.
- Du trenger et nettbrett og eventuelt en nettverksbasert etikettskriver (se [maskinvareanbefalinger](#recommended-hardware) nedenfor).

</div>

## Slik fungerer det {#how-it-works}

Appen B1 Checkin kobles til oppsettet ditt for oppmøte i B1 Admin. Når et medlem sjekker inn, registreres oppmøtet automatisk på riktig menighet, gudstjenestetidspunkt og gruppe. Du trenger ikke å legge inn oppmøte manuelt for personer som bruker innsjekkingssystemet.

## Sette opp innsjekking {#setting-up-check-in}

1. **Konfigurer oppmøtestrukturen først.** Gå til **People > Attendance** i B1 Admin og klikk **Setup** for å sørge for at menighetene, gudstjenestetidspunktene og gruppene dine er på plass. Innsjekkingsappen er avhengig av denne konfigurasjonen. Du kan eventuelt gi hvert gudstjenestetidspunkt en [innsjekkingstidsplan](setup.md#setting-a-check-in-schedule), slik at innsjekkingen åpnes og lukkes automatisk hver uke. Tidsplaner bruker tidssonen til gudstjenestens menighet, eller menighetens tidssone dersom menigheten ikke har en satt. Kiosken viser gudstjenestetidspunkter der tidsvinduet er stengt som **Closed**, og forteller familiene når innsjekkingen åpner. Se [oppmøteoppsett](setup.md) for detaljer.
2. **Installer appen B1 Checkin** på enhetene du planlegger å bruke. Appen er tilgjengelig på følgende plattformer:
   - **iPad/iOS:** [Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998)
   - **Android/Samsung-nettbrett:** [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin)
   - **Amazon Fire-nettbrett:** [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/)
3. **Logg inn i appen B1 Checkin** med en konto som har tillatelsen **Checkin** for oppmøte (eller **Edit Attendance**). Se [kioskkontoer for innsjekking](../settings/roles-permissions.md#check-in-kiosk-accounts).
4. **Angi en admin-PIN.** Etter at du har valgt menigheten, ber kiosken om en PIN-kode på 4–6 siffer som beskytter innstillingene. Se [Administratorinnstillinger og kiosk-PIN](../../b1-checkin/getting-started/admin-settings.md#protecting-the-kiosk-with-a-pin).
5. **Velg tjenesten** for den aktuelle samlingen.
6. **Velg stasjonsmodus** i kioskens administratorinnstillinger: **Self Check-in** for familier, **Assisted Check-in** for et frivilligbord som også håndterer henting, eller **Checkout** for en stasjon som bare er til henting. Se [Stasjonsmoduser](#station-modes) nedenfor.
7. Medlemmer kan nå søke etter navnet sitt på enheten og sjekke seg inn.

:::tip
Plasser innsjekkingsenheter på synlige, lett tilgjengelige steder, for eksempel ved inngangen i foajeen eller ved velkomstdisken. En kort kunngjøring under gudstjenesten hjelper medlemmene å vite at dette finnes.
:::

:::tip
Hvis menigheten din har flere menigheter, må du gjenta oppsettet for hver menighet i [oppmøteoppsett](setup.md). Hver innsjekkingsenhet kan settes opp for en ulik menighet.
:::

## Stasjonsmoduser og administrerte stasjoner {#station-modes}

Hvert nettbrett kjører i én av tre moduser, valgt i kioskens [Administratorinnstillinger](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations):

| Modus | Brukes til |
|------|------------|
| **Self Check-in** | Familier søker eller skanner, velger rom og skriver ut egne etiketter. |
| **Assisted Check-in** | En frivillig hjelper familier med innsjekking, fører venteliste under et avbrudd og håndterer henting og utskrift av nye etiketter. |
| **Checkout** | En hentedisk. Frivillige skriver inn eller skanner hentekoden, eller søker etter navn, og stasjonen går tilbake til kodetastaturet etter hver henting. |

Som standard forblir et nettbrett innlogget med ansattkontoen som logget inn. Den som har **Edit Church Settings** kan i stedet **registrere** nettbrettet som en administrert stasjon fra Administratorinnstillingene. En registrert stasjon erstatter ansattinnloggingen med en egen enhetsinnlogging. Denne innloggingen har ikke den ansattes tillatelser: den kan bare utføre kioskoppgavene som modusen tillater (slå opp familier, sjekke inn, legge til gjester og hentinger), ikke redigere profiler, sende tekstmeldinger eller åpne Live Check-in-skjermen. Navnet og modusen administreres, og tilgangen tilbakekalles, fra fanen **Stations** i [Live Check-in](live-check-in.md#stations). Se [Registrere en administrert stasjon](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station).

Under en gudstjeneste fører ansatte tilsyn med rommene, tilkaller foreldre og sender nødvarslingen fra [Live Check-in](live-check-in.md) i B1 Admin.

## Anbefalt maskinvare {#recommended-hardware}

**Nettbrett** — alle disse fungerer godt med appen:

- **Kompakt:** Samsung Galaxy Tab A7 Lite 8,7"
- **Stor skjerm:** Samsung Galaxy Tab A8 10,5"
- **Budsjett:** Amazon Fire HD 10

**Skrivere** — innsjekking skriver ut navnelapper på Brother QL- og Zebra-etikettskrivere som er koblet til samme WiFi-nettverk som nettbrettet. Andre nettverksbaserte etikettskrivere som forstår ZPL eller TSPL, og 80 mm ESC/POS-kvitteringsskrivere, fungerer når du [legger inn IP-adressen deres](../../b1-checkin/getting-started/printer-setup.md#entering-a-printer-by-ip-address). Anbefalte Brother-modeller:

- **Best:** Brother QL-1110NWB (støtter flere nettbrett via WiFi)
- **God:** Brother QL-810W (støtter flere nettbrett via WiFi)
- **Budsjett:** Brother QL-1100 (kun WiFi)

**Etiketter:** Brother DK-1201 (1-1/7" x 3-1/2")

:::warning
Appen B1 Checkin skriver bare ut over nettverk; Bluetooth- og USB-tilkoblinger brukes ikke. Se [Skriveroppsett](../../b1-checkin/getting-started/printer-setup.md) for oppdagelse, testutskrifter og diagnoselogg, og [Kioskvisning](../../b1-checkin/getting-started/kiosk-display.md) for logo, farger, hvilebilde og språk som vises på kiosken.
:::

:::info
Følg skriverens oppsettsinstruksjoner for å koble den til samme WiFi-nettverk som nettbrettet. Du finner Brother-drivere og oppsettsveiledninger på [Brothers støttested](https://support.brother.com).
:::

## Tilpasse utseendet til kiosken {#customizing-the-kiosk-appearance}

Du kan tilpasse utseendet til appen B1 Checkin slik at det passer til menighetens profil. Gå til **Mobile > B1 CheckIn** i B1 Admin (eller klikk **Kiosk** på oppmøtesiden) og bruk kortet **Kiosk Theme**. Klikk **Save** på kortet etter at du har gjort endringer.

### Farger {#colors}

Kiosken bruker de samme fargene som menighetens app. Angi dem under **Mobile > App Theme**; kortet Kiosk Theme har ingen egne fargeinnstillinger.

### Bakgrunnsbilde {#background-image}

Under **Background Image** klikker du **Upload Image** for å legge til et valgfritt bakgrunnsbilde for velkomst- og oppslagsskjermene på kiosken. Anbefalt størrelse er 1920x1080 piksler. Bruk **Change Image** eller **Remove** for å erstatte eller fjerne det.

### Hvilemodus / skjermsparer {#idle-screen--screensaver}

Sett opp en skjermsparer som aktiveres etter en periode uten aktivitet:

1. Åpne **Idle Screen / Screensaver** og slå på **Enable idle screen**.
2. Angi **Timeout (seconds)** – hvor mange sekunder uten aktivitet som må gå før skjermspareren starter (minimum 10).
3. Klikk **Add Slide** for hvert lysbilde, klikk **Upload** for å velge bildet, og angi **Duration (s)** (minimum 3 sekunder).

:::tip
Bruk hvilemodusen til å vise kunngjøringer, kommende arrangementer eller velkomsthilsener når kiosken ikke er i bruk.
:::

## Registrering av gjester via QR-kode {#guest-registration-via-qr-code}

Innsjekkingskiosken kan vise en QR-kode som besøkende skanner for å registrere seg selv og familien sin på egen telefon. Dette gjør innsjekkingen raskere for førstegangsgjester.

Når en gjest skanner QR-koden, kommer de til en [registreringsside for gjester](../../b1-church/checkin/guest-registration.md) der de fyller inn navnene i familien og andre opplysninger du har valgt å be om. En frivillig kan deretter slå dem opp på kiosken og sjekke dem inn.

### Slå på QR-registrering for gjester {#enabling-qr-guest-registration}

Slik slår du på visningen av QR-koden:

1. I B1 Admin åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre) og utvider **Mobile**.
2. Klikk **B1 CheckIn**.
3. Slå på **QR Guest Registration** og klikk **Save**.

:::note
Denne innstillingen ligger under **Mobile > B1 CheckIn** (på samme side som kortet **Kiosk Theme**), ikke under Attendance. Handlingen **Kiosk** på oppmøtesiden har en lenke til denne siden.
:::

Når bryteren er på, vises de andre alternativene nedenfor i kortet **QR Guest Registration**. Klikk **Save** på kortet etter at du har endret noen av dem.

### Velge registreringsfelter {#choosing-sign-up-fields}

Sjekklisten **Sign-up fields** styrer hva registreringsskjemaet spør om. **First Name** og **Last Name** er alltid med på skjemaet og alltid påkrevd for hvert familiemedlem. For hvert av de andre feltene slår du på **Include** for å legge det til i skjemaet, og deretter på **Required** dersom gjestene må fylle det ut. **Required** kan bare slås på for et felt som er tatt med, og når du slår av **Include**, blir **Required** fjernet.

| Felt | Spørres etter | Med som standard |
|-------|-----------|---------------------|
| **Title** | Hvert familiemedlem, som en nedtrekksliste foran navnet (Mr, Mrs, Miss, Ms, Dr, Prof, Rev, Pastor) | Nei |
| **Email** | Kun hovedkontakten | Ja (valgfritt) |
| **Phone** | Hvert familiemedlem. Når feltet er påkrevd, må bare hovedkontakten fylle det ut. | Ja (valgfritt) |
| **Household role** | Hvert familiemedlem etter hovedkontakten – Spouse, Child eller Other. Hovedkontakten er leder av en ny husstand. Den som ikke har en rolle, lagres som Other. | Ja (valgfritt) |
| **Home address** | Én gang for familien – gate, adresselinje 2, by, delstat og postnummer. Når feltet er påkrevd, må alt unntatt adresselinje 2 fylles ut. Adressen lagres på alle familiemedlemmene. | Nei |
| **Birth date** | Hvert familiemedlem | Nei |
| **Gender** | Hvert familiemedlem | Nei |
| **Marital status** | Kun hovedkontakten | Nei |
| **Grade** | Hvert familiemedlem (PreK til 12, eller Graduated) | Nei |
| **Comments** | Én gang, i en boks under familiemedlemmene (opptil 1 000 tegn) | Nei |
| **Photo** | Hvert familiemedlem, med knappene **Add Photo**, **Change Photo** og **Remove Photo**. Gjester beskjærer bildet til 4:3-format. Når feltet er påkrevd, må bare hovedkontakten legge til ett. | Nei |

Felter du slår av, lagres aldri, selv om noen sender dem til registreringen på en annen måte. Et bilde blir den nye personens profilbilde, slik at frivillige kan kjenne igjen familien ved kiosken og på utsjekkingsskjermen. Kommentarer lagres som et notat på hovedkontaktens post (registrert som "Guest sign-up"), slik at du kan lese dem i delen **Notes** på profilen deres.

### Legge gjester til en gruppe {#adding-guests-to-a-group}

Bruk **Add new guests to group** for å legge alle som registrerer seg, automatisk i en av gruppene dine – for eksempel en gruppe for «Nykommere» eller en gruppe for helgens arrangement. Velg **None** (standard) for å hoppe over dette. Gjester ser eller velger aldri gruppen; den settes bare her. Endre den før hvert arrangement, slik at du kan følge opp arrangementets gjester samlet.

### Registrere oppmøte {#recording-attendance}

Når en gruppe er valgt, vises en bryter for **Also record attendance**. Slå den på for å registrere gjestene som til stede med en gang de registrerer seg, slik at du ikke må sjekke dem inn separat.

Oppmøte registreres bare når registreringen skjer innenfor et av de **planlagte** gudstjenestetidspunktene for den valgte gruppen:

- Gruppen må være knyttet til ett eller flere gudstjenestetidspunkter, og disse må ha en [innsjekkingstidsplan](setup.md#setting-a-check-in-schedule) (en **Day** og en **Start Time**).
- «Innenfor» betyr innenfor innsjekkingsvinduet til gudstjenestetidspunktet – fra det antallet **Open check-in**-minutter før start til det antallet **Close check-in**-minutter etter slutt (eller etter start dersom det ikke er satt et sluttidspunkt; uten både sluttidspunkt og lukkeminutter, til slutten av dagen), i samme tidssone som innsjekkingstidsplanen bruker.
- Hvert familiemedlem merkes som til stede i gruppen for hvert av gudstjenestetidspunktene som er åpne akkurat da, på dagens dato.
- Registreringer på andre tidspunkter, eller for en gruppe der gudstjenestetidspunktene ikke har en tidsplan, legges til i gruppen, men telles ikke som oppmøte.

### Bannerbilde {#header-photo}

Under **Header photo** klikker du **Change photo** for å velge eller laste opp et bilde (beskjæres til 16:9-format) som vises øverst på registreringssiden i stedet for standardikonet. Klikk **Remove** for å gå tilbake til ikonet.

### Dele registreringslenken {#sharing-the-registration-link}

Når QR-registrering for gjester er slått på, vises en seksjon for **Share registration QR code** nederst på kortet. Den gir deg to måter å få gjester til registreringsskjemaet på i tillegg til QR-koden på kiosken:

- **Copy link** – kopierer registreringsadressen slik at du kan lime den inn på menighetens nettside, i e-poster eller andre steder på nettet.
- **Download PNG** – laster ned QR-koden som et bilde du kan skrive ut på løpesedler, menighetsbladet eller skilt.

:::tip
Legg registreringslenken til på menighetens nettside, for eksempel siden «Plan Your Visit» eller «I'm New», slik at gjester kan registrere seg før de i det hele tatt kommer.
:::

### Hva som skjer etter at en gjest har registrert seg {#what-happens-after-a-guest-signs-up}

B1 ser først etter personer som allerede finnes i **People**. Et familiemedlem blir koblet til en eksisterende person når nøyaktig én person har samme fornavn og samme e-postadresse eller telefonnummer. Et barn som er oppgitt uten e-post eller telefon, kobles etter fornavn innenfor den husstanden som ble funnet. Personer som finnes fra før, brukes uendret – registreringen endrer aldri detaljene, bildet eller medlemsstatusen deres – og alle nye personer blir med i den matchede husstanden.

Når ingen treffer, oppretter registreringen en ny husstand som får navnet til hovedkontaktens etternavn, med en personpost for hvert familiemedlem. Alle nye blir lagt til i **People** med medlemsstatusen **Visitor**, og hovedkontakten er leder av husstanden. Fordi alle kan åpne registreringssiden, kan den ikke legge til en **Ektefelle** i en familie du allerede har: den personen lagres som **Annet**, og medarbeidere kan [endre rollen](../people/adding-people.md#managing-households).

Både eksisterende og nye personer blir lagt til i gruppen du valgte (hvis de ikke allerede er med), og oppmøtet deres registreres når det er slått på. Kommentarer lagres som et notat på hovedkontakten.

For å følge opp automatisk kan du legge til en [arbeidsflytutløser](../serving/workflows.md#triggers), for eksempel **Person · Created** med betingelsen *Membership Status is Visitor*, eller **Group · Member Joined** for gruppen du valgte ovenfor.

## Innsjekkingsmelding {#check-in-announcement}

Du kan vise familiene en kort melding på kiosken før de velger hvem som skal sjekkes inn, for eksempel en romendring, et spesialarrangement denne uken eller en påminnelse om å merke bleieposene.

1. I B1 Admin åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu), utvider **Mobile** og klikker **B1 CheckIn**. Du trenger tillatelsen **Edit Church Settings**.
2. I kortet **Check-in announcement** skriver du meldingen i boksen **Announcement** (opptil 500 tegn).
3. Klikk **Save**.

På kiosken ser hver husstand meldingen i et vindu med **Announcement** like etter at de har valgt navnet sitt, før husstandskjermen. De trykker **OK** for å fortsette. Vinduet vises én gang per familie: går man tilbake til husstandskjermen for å legge til en gjest eller endre rom, vises det ikke på nytt, men neste familie får det. Meldingen er ren tekst, og det registreres ingenting når en familie trykker **OK**.

For å slå av meldingen tømmer du boksen **Announcement** og klikker **Save**. Det finnes én melding for hele menigheten, og den vises på alle kiosker og på alle gudstjenester.

:::tip
Kioskene laster meldingen når en gudstjeneste velges. Etter at du har endret den, velger du gudstjenesten på nytt på kiosken (eller starter appen på nytt) for å få den nye teksten.
:::

Se [Gjennomgang av husstanden din](../../b1-checkin/check-in/household-review.md#check-in-announcement) for hva familiene ser.

## Hva som registreres {#what-gets-recorded}

Hver innsjekking oppretter en oppmøteregistrering i B1 Admin. Du kan se disse registreringene på siden [Attendance](tracking-attendance.md) og i hver [gruppes](../groups/group-members.md) møter, akkurat som oppmøte som er lagt inn manuelt. Det er ingen forskjell på hvordan dataene vises – begge metodene gir data til de samme rapportene.

Innsjekkinger på kiosk registrerer også detaljer som manuelt oppmøte ikke har: tidspunktet for innsjekkingen, innsjekkingstypen (Member, Guest eller Volunteer), **hvem som sjekket familien inn**, og etter henting tidspunktet for utsjekking og hvem som hentet barnet. Disse vises i oppmøtelisten for gudstjenesten og i oppmøtehistorikken til hver person. Se [Innsjekkingsdetaljer](recording-attendance.md#check-in-details).
