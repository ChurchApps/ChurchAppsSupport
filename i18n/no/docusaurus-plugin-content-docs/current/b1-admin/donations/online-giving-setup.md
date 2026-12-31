---
title: "Oppsett av nettgivning"
description: "Koble Stripe, Kingdom Funding, Paystack eller PawaPay til B1 Admin, slik at medlemmene kan gi på nett via B1.church-nettstedet ditt, og gavene synkroniseres til postene dine."
---

# Oppsett av nettgivning

<div class="article-intro">

B1 Admin integreres med **Stripe**, **Kingdom Funding**, **Paystack** (for menigheter i Afrika) og **PawaPay** (mobilpenger i Afrika), slik at medlemmene kan gi på nett via B1.church-nettstedet ditt. Når det er konfigurert, vises nettgaver automatisk i giverregistrene dine sammen med gaver som er registrert manuelt, og alt holdes i ett system.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp dine [gavefondene](funds.md) slik at givere kan øremerke gavene sine
- Opprett en Stripe-konto på [stripe.com](https://stripe.com) og aktiver den (ta den ut av testmodus)
- Ha innloggingsopplysningene dine til B1 Admin klare

</div>

## Sette opp Stripe

1. Opprett en konto på [stripe.com](https://stripe.com) hvis du ikke har en allerede. Sørg for å **aktivere kontoen din** og ta den ut av testmodus.
2. I Stripe går du til **Developers > API Keys**.
3. Kopier din **Publishable Key**.
4. Logg inn på [B1 Admin](https://admin.b1.church/).
5. Gå til **Settings** og åpne seksjonen **Giving**.
6. Klikk på **Edit** i seksjonen **Giving**.
7. Sett **Provider** til **Stripe**.
8. Lim inn din Publishable Key i feltet **Public Key**.
9. Gå tilbake til Stripe og vis din **Secret Key** (den kan bare vises én gang, så lagre en kopi).
10. Lim inn Secret Key i feltet **Secret Key** og klikk på **Save**.

:::warning
Stripe-hemmeligheten din (Secret Key) vises bare én gang. Kopier den til et trygt sted før du forlater Stripe-dashbordet. Hvis du mister den, må du generere en ny nøkkel.
:::

:::info
Alle som kan redigere menighetens innstillinger får en e-post når nettgaver settes opp eller kontoen endres. Se [E-post når innstillingene for gaver endres](giving-settings.md#change-alerts).
:::

## Velge valuta {#choosing-your-currency}

Etter at du har valgt Stripe som leverandør, vises en nedtrekksmeny **Currency** ved siden av API-nøklene dine. Velg valutaen som tilsvarer oppgjørsvalutaen til Stripe-kontoen din, slik at gaver belastes riktig.

Hvis du ikke har lagret en valuta ennå, starter nedtrekksmenyen med valutaen til menighetens land fra registreringen, i stedet for amerikanske dollar. Kontroller at den stemmer med Stripe-kontoen din før du lagrer.

Hvis menigheten din ikke tar imot gaver på nett, lar du **Provider** stå på **None** og velger likevel en **Currency** -- listen inneholder da alle valutaer, med merknaden «The currency your church records gifts in.» Gaver du legger inn for hånd i innsamlinger, registreres i den valutaen, og giversummene vises i den.

Støttede valutaer inkluderer USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL og PHP. Du kan bekrefte eller endre standardvalutaen for kontoen din i [Stripe-dashbordet](https://dashboard.stripe.com/settings/currencies).

:::info
Valutaen du velger her, brukes til engangsgaver, gjentakende abonnementer, beregning av gebyrer og giverrapporter. Hvis du bytter valuta senere, vil bare nye gaver og abonnementer bruke den nye valutaen -- eksisterende gjentakende gaver fortsetter i valutaen de ble opprettet med.
:::

:::warning
Sørg for at Stripe-kontoen din er konfigurert til å ta imot valutaen du velger. Hvis Stripe-kontoen din ikke støtter den valgte valutaen, vil gaver mislykkes ved betaling.
:::

## Apple Pay og Google Pay

Menigheter på Stripe får automatisk knapper for Apple Pay og Google Pay på den offentlige givesiden. Knappene vises over kortfeltene for engangsgaver når giveren har valgt et fund og et beløp, og kun når giverens nettleser eller enhet har en lommebok satt opp. Gjentakende gaver bruker fortsatt kort- eller bankfeltene.

Google Pay krever ingen oppsett. Apple Pay krever at domenet til givesiden din er registrert hos Stripe; B1 registrerer det første gangen givesiden lastes på domenet ditt. Hvis Apple Pay-knappen ikke vises på en iPhone, sjekk **Settings > Payment method domains** i Stripe-dashbordet og bekreft at ditt `yoursubdomain.b1.church`-domene (eller et eget domene) er oppført og verifisert.

## Anonyme gaver

Givere på den offentlige givesiden kan krysse av for **Give anonymously**. En anonym gave registreres uten giver, går fortsatt til fundet giveren valgte, og vises som **Anonymous** i batchene og rapportene dine. Giverens e-post er fortsatt påkrevd, slik at kvitteringen kan sendes, men det opprettes ingen personpost. Anonyme gaver er kun engangsgaver og vises ikke på noen givoppgave.

## Mislykkede gjentakende gaver {#failed-recurring-gifts}

Når en gjentakende gave via Stripe eller Kingdom Funding mislykkes (for eksempel et utløpt eller avvist kort), vises den mislykkede belastningen under **Donations > Failed Gifts** med giveren, beløpet, datoen og årsaken gatewayen oppga. Klikk på **Retry** for å forsøke belastningen på nytt når giveren har oppdatert betalingsmetoden sin.

B1 sender også giveren en e-post når belastningen mislykkes, og igjen tre og syv dager senere hvis den fortsatt ikke har gått gjennom, med en lenke for å oppdatere betalingsmetoden i B1.church. Se [Mislykkede gaver](failed-gifts.md) for siden, e-postene og panelet **Failed events** på siden Batches.

:::info
Hvis menigheten din satte opp Stripe før denne funksjonen fantes, åpner du **Settings** > **Giving**, klikker på edit og klikker på **Save** én gang. Dette oppdaterer Stripe-webhooken slik at mislykkede belastninger rapporteres til B1. På Kingdom Funding må du kontrollere at webhooken i kontrollpanelet til Kingdom Funding sender mislykkede transaksjoner også, ikke bare vellykkede.
:::

## Tapte kortreklamasjoner (Stripe)

Hvis en giver reklamerer på en kortgave hos banken sin, og Stripe melder at menigheten **tapte** reklamasjonen, markerer B1 gaven som **Refunded**, på samme måte som en refusjon. Den faller da ut av givoppgaver, totaler og rapporter. Reklamasjoner menigheten vinner, eller som avsluttes på andre måter, lar gaven være som den var.

:::info
Hvis menigheten din satte opp Stripe før november 2026, åpner du **Settings** > **Giving**, klikker på edit og klikker på **Save** én gang. Dette oppdaterer Stripe-webhooken slik at B1 får beskjed når en reklamasjon avsluttes.
:::

## Betalingsmetoder brukt av en gjentakende gave

Et lagret kort eller en bankkonto kan ikke slettes mens en av giverens aktive gjentakende gaver belastes til den. Hvis du prøver, vises: «This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one.» Dette gjelder både ansatte som administrerer giverens betalingsmetoder og medlemmer. Endre den gjentakende gaven til å bruke en annen metode først, eller kanseller den, og slett deretter den gamle metoden.

Denne kontrollen fungerer for Stripe, Kingdom Funding og Paystack. For PayPal kan ikke B1 se hvilken metode en gjentakende gave bruker, så slettingen fortsetter som før.

## Legge til en gavesside på B1.church-nettstedet ditt

1. Gå til [b1.church](https://b1.church/) og logg inn.
2. Klikk på ikonet **Settings**.
3. Klikk på **Add Tab**.
4. Velg **Donation** som type.
5. Skriv inn et navn for fanen (f.eks. «Give») og klikk på **Save**.
6. Valgfritt: endre fanens ikon -- skriv «Giv» i ikonsøket for et gaverelatert ikon.

Gavesiden din er nå aktiv. Medlemmene kan besøke den på `yoursubdomain.b1.church/donate`.

## Dele giverlenken din {#sharing-your-giving-link}

For å finne giver-nettadressen din, gå til **B1 Admin** og klikk på ikonet **Settings** for å se underdomenet ditt. Giverlenken din følger formatet:

`https://yoursubdomain.b1.church/donate`

Del denne lenken på nettstedet ditt, i e-poster eller i kirkebladet, slik at medlemmene vet hvor de kan gi på nett. For å sette giverskjemaet selv på et nettsted du er vert for utenfor B1, se [Bygge inn B1 på ditt eget nettsted](../website/embedding.md).

Du kan også klikke på **Giving Page Link** øverst på **Donations > Funds** for å kopiere denne lenken eller laste den ned som en QR-kode (**Download PNG**).

### Lenker med forhåndsvalgt fund og beløp {#links-with-a-preset-fund-and-amount}

For å sende givere rett til et bestemt fund, går du til **Donations > Funds** og klikker på **Giving Link** for fundet. Skriv eventuelt inn et beløp, og kopier lenken. Dialogen viser også en QR-kode for samme lenke; klikk på **Download PNG** for å lagre den til et kirkeblad, et lysbilde eller en plakat. Når en giver åpner lenken eller skanner koden, er fundet og beløpet allerede valgt på givesiden. Lenken har dette formatet:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25`

De samme parameterne fungerer i elementet **Donate Link** i nettstedsbyggeren.

### Lenker som starter med en gjentakende gave {#links-that-start-on-a-recurring-gift}

Både dialogene **Giving Link** og **Giving Page Link** har et avkrysningsfelt **Start as a recurring gift**. Krysser du av for det, får lenken (og QR-koden) `recurring=1` lagt til, for eksempel:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

Gavesskjemaet åpnes da med **Recurring** valgt i stedet for engangsgave. Givere ser fortsatt begge valgene og kan bytte til en engangsgave før de gir. Bruk dette for en knapp «Give monthly» eller en QR-kode på et løfteskjema.

:::info
Medlemmer som allerede er innlogget, sendes fra `/donate` til sin egen side **Giving**. Fund, beløp og valget om gjentakende gave fra lenken følger med, og gaveskjemaet åpnes klart til utfylling.
:::

Hvis et fund har en **Description** (satt på siden [Funds](funds.md#fund-descriptions-on-the-giving-form)), vises den under fundet når en giver åpner lenken til fundet.

## Gavevarsler

Stripe sender et e-postvarsel hver gang en gave mottas. For å endre varslings-e-postadressen går du til Stripe-dashbordet, klikker på profilen din øverst til høyre, velger **Profile** og oppdaterer e-postadressen din.

## E-poster til giverne {#donor-emails}

B1 sender egne e-poster til giveren, fra menighetens navn og med **Light Background Logo** øverst, slik at du ikke trenger en egen kvitteringsprosess for nettgaver:

- **Thank You For Donating** -- sendes til e-postadressen på gaven så snart en engangsgave er gjennomført, eller en gjentakende gave er opprettet. Den lister hver **Fund** og **Amount**; når giveren har dekket behandlingsgebyret, legges en linje for **Transaction Fee** og **Total** til. For en gjentakende gave vises også **Interval** og startdato, og det finnes en lenke «Modify your subscription here!» til giverens side Giving i B1.church. Anonyme givere får den også, siden de likevel oppgir en e-post.
- **Your Recurring Donation Needs Attention** og **Your Recurring Donation Was Canceled** -- sendes når en gjentakende belastning mislykkes, og hvis Stripe til slutt kansellerer planen. Se [Mislykkede gaver](failed-gifts.md#what-the-donor-receives).

Gaver du registrerer for hånd i en batch sender ingen e-post; skriv ut en [kvittering](recording-donations.md#printing-a-receipt-for-one-gift) for dem hvis giveren ønsker en. For å takke givere med egne ord, bruk en [arbeidsflyt](../serving/workflows.md#triggers) med utløseren **Donation · Created** og en e-postmal.

## Alternativer for behandlingsgebyr

Givere ser alltid et avkrysningsfelt på gaveskjemaet der de kan dekke behandlingsgebyret, slik at menigheten får hele beløpet: «I'll generously add ... to cover the transaction fees so you can keep 100% of my donation.» For å gjøre det *påkrevd* at giveren dekker gebyret i stedet for valgfritt, går du til **Settings > Giving**, klikker på edit og slår på bryteren **Transaction Fee** ved siden av nøklene dine (hjelpeteksten lyder «Automatically forces users to cover the transaction fees»). Skjemaet viser da «Transaction fees of ... are applied.», og gebyret legges alltid til totalen.

Satsene som brukes til å beregne gebyret, finner du under **Fees & statements**: **Flat Rate [ Credit Card ]** og **Transaction Fee [ Credit Card ]** for kort, for Stripe-bankgaver (ACH) i amerikanske dollar **Flat Rate [ ACH ]** (en prosentsats) og **Hard limit [ ACH ]**, og for bankgaver via Kingdom Funding **Flat Rate [ Kingdom Funding ACH ]** og **Transaction Fee [ Kingdom Funding ACH ]** (tomme, bankgaver bruker kortsatsene). De starter på leverandørens standardsatser; endre dem hvis dine avtalte satser er annerledes, og klikk deretter på **Save**. Hvert felt er beskrevet i [Referanse for giverinnstillinger](giving-settings.md#processing-fee-rates).

:::tip
Etter oppsettet bør du gjøre en liten testgave for å bekrefte at alt fungerer, før du kunngjør nettgivning for menigheten.
:::

## Sette opp Kingdom Funding

Kingdom Funding er en kristen betalingsleverandør som støtter kreditt- og debetkort samt ACH-banktransaksjoner. Hvis menigheten din er registrert hos Kingdom Funding, kan du koble den til som gavegateway.

:::info
Integreringen med Kingdom Funding er for øyeblikket i beta. Kontakt din B1-kontoansvarlige for å aktivere den for menigheten din.
:::

1. Registrer deg eller logg inn på [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply).
2. Hent din **Tokenization Key** og **Source Key** fra dashbordet til Kingdom Funding.
3. I B1 Admin går du til **Settings**, åpner seksjonen **Giving** og klikker på edit.
4. Sett **Provider** til **Kingdom Funding**.
5. Lim inn nøklene i feltene **Tokenization Key** og **Source Key**.
6. Skriv inn **Webhook Key** (signeringshemmeligheten for webhooken fra kontrollpanelet til Kingdom Funding), og kopier webhook-adressen som vises under leverandøren, inn i innstillingene dine hos Kingdom Funding, slik at Kingdom Funding kan melde fullførte transaksjoner til B1. Slå på både hendelser for vellykkede og mislykkede transaksjoner, slik at avviste gjentakende gaver vises under [Failed Gifts](failed-gifts.md).
7. Klikk på **Save**.

Når den er koblet til, ser medlemmene en bryter for kort/bank på gaveskjemaet, og kan gi med kredittkort eller ACH-overføring. Bankgaver kan ha et annet behandlingsgebyr enn kortgaver; se [Bankgebyr for Kingdom Funding (ACH)](giving-settings.md#kingdom-funding-ach-fees). Hvis en gave noen gang vises i Kingdom Funding, men ikke i B1, bruker du [Importer manglende gaver](stripe-import.md) for å hente den inn.

## PayPal- og Venmo-knapper

PayPal tilbys ikke lenger i listen **Provider** for nye oppsett. Menigheter som allerede er koblet til **PayPal**, får knapper for **PayPal** og **Venmo** over kortfeltene på givesiden for engangsgaver. Givere som klikker på en av dem, fullfører betalingen i et PayPal-vindu, og gaven registreres som enhver annen nettgave. Venmo vises kun for givere i USA på enheter PayPal regner som kvalifisert. Gjentakende gaver bruker fortsatt kortfeltene.

## Sette opp Paystack (Afrika)

Stripe åpner ikke kontoer for menigheter i Ghana, Nigeria, Kenya, Sør-Afrika eller Elfenbenskysten. [Paystack](https://paystack.com) gjør det, og tar imot lokale kort, **mobilpenger** (MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), banköverføring og USSD -- givere betaler i din lokale valuta (GHS, NGN, KES, ZAR, XOF).

1. Registrer deg på [paystack.com](https://paystack.com) med menighetens registreringsbevis og lokal bankkonto, og fullfør Paystacks aktiveringsgjennomgang (go-live).
2. I Paystack-dashbordet åpner du **Settings → API Keys & Webhooks** og kopierer **Public Key** og **Secret Key** (bruk de ekte nøklene, ikke testnøklene).
3. I B1 Admin går du til **Settings**, åpner seksjonen **Giving** og klikker på edit.
4. Sett **Provider** til **Paystack**, lim inn Public Key og Secret Key, og velg din **Currency**.
5. Kopier **webhook-adressen** som vises under leverandøren, gå tilbake til Paystack-dashbordet (**Settings → API Keys & Webhooks**) og lim den inn i feltet **Webhook URL**. Slik blir gjentakende gaver og mobilbetalinger registrert.
6. Lagre.

Givere fullfører betalingen i et sikkert Paystack-vindu, og kan velge kort, mobilpenger eller banköverføring der. Merknader:

- **Gjentakende gaver** krever et kort; mobilpenger kan ikke belastes automatisk igjen, så Paystack tillater bare engangsgaver med mobilpenger.
- Gjentakende gaver via Paystack kan kanselleres fra B1, men ikke settes på pause eller redigeres -- kanseller og opprett en ny for å endre beløpet.
- Standardene for **Processing Fee** speiler Paystacks lokale kortsatser for valutaen din; endre dem hvis dine avtalte satser er annerledes.

## Oppsett av PawaPay (mobilpenger) {#pawapay}

[PawaPay](https://pawapay.io) tar imot **mobilpenger** i rundt 20 afrikanske land gjennom én konto, blant annet M-Pesa, MTN MoMo, Airtel Money, Orange Money og Wave. Givere skriver inn telefonnummeret sitt på gavesiden din og godkjenner gaven med PIN-koden til mobilpengene sine. Det trengs verken kort eller bankkonto. Hvilke nettverk du kan bruke, avhenger av hva PawaPay har slått på for kontoen din.

1. Opprett en konto hos [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup). Du starter i testdashbordet deres (sandboksen); livedashbordet åpnes når PawaPay har godkjent menigheten din.
2. I B1 Admin går du til **Settings**, åpner **Giving**-delen og klikker på redigering. Sett **Provider** til **PawaPay**, og kopier **webhook-URL**-en som vises under den.
3. I PawaPay-dashbordet åpner du **System Configuration → Callback URLs** og limer inn adressen for både **deposits** og **refunds**. PawaPay krever dette før de lar deg opprette et token.
4. Fortsatt i **System Configuration** åpner du **API Tokens**, lager et token og kopierer det. PawaPay viser det bare én gang.
5. Tilbake i B1 Admin limer du det inn i **API Token**, setter **Mode** til samme dashbord som det kommer fra (**Test (sandbox)** eller **Live**), og velger **Currency**.
6. Legg inn PawaPay-satsene dine under **Fees & Statements** hvis du vil at givere skal kunne dekke avgiften.
7. Lagre. B1 sjekker tokenet hos PawaPay og gir deg beskjed hvis det ikke godtas, eller hvis kontoen din ikke kan motta valutaen du valgte.

Merknader:

- **Gå live** krever et nytt token fra livedashbordet, med callback-URL-ene satt der også. Endre **Mode** til **Live** og lim inn det nye tokenet.
- **Gjentakende gaver** er ikke tilgjengelige, fordi hver betaling med mobilpenger må godkjennes på giverens telefon.
- **Én valuta om gangen.** Givere ser nettverkene som tar imot valutaen du valgte.
- Noen nettverk godtar bare hele beløp, og hvert av dem har sin egen minste og største betaling. Gaveskjemaet informerer giveren om dette.
- La **only accept signed requests** være av i PawaPay. B1 signerer ikke forespørslene sine og vil nekte å lagre hvis den er på.
- **Refusjoner** startet i B1 kan ta litt tid. Hvis PawaPay fortsatt sender pengene tilbake, endres gaven til **Refunded** når PawaPay bekrefter det.

## Neste steg

- Slå opp et hvilket som helst felt under **Settings > Giving** i [Referanse for giverinnstillinger](giving-settings.md)
- Bruk [Importer manglende gaver](stripe-import.md) for å hente transaksjoner fra Stripe eller Kingdom Funding inn i B1 Admin hvis de ikke synkroniseres automatisk
- Sjekk [Giverrapportene](donation-reports.md) for å bekrefte at nettgaver vises riktig
- Lag [Giveroppgaver](giving-statements.md) som inkluderer både nett- og manuelle gaver
