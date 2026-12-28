---
title: "WhatsApp-tekstmeldinger"
description: "Send B1-tekstmeldinger via WhatsApp: koble til menighetens eget nummer, få meldingsmaler godkjent av Meta, og finn ut hvordan sending skiller seg fra SMS."
---

# WhatsApp-tekstmeldinger

<div class="article-intro">

Hvis medlemmene dine bruker WhatsApp i stedet for SMS, kan du velge WhatsApp som menighetens leverandør for tekstmeldinger. Gruppe- og enkeltmeldinger, påminnelser, tjenesteforespørsler, arbeidsflytmeldinger og innsjekkingsmeldinger sendes da fra menighetens eget WhatsApp-nummer. Oppsettet skjer delvis i B1 Admin og delvis på nettstedet til Meta, selskapet som eier WhatsApp.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Et telefonnummer for menigheten som kan motta en SMS eller et taleanrop, og som **ikke er i bruk på WhatsApp**. Et nummer som allerede er på WhatsApp, må slettes der først, og det kan ikke brukes i WhatsApp- eller WhatsApp Business-appen mens det er koblet til B1.
- En Facebook-konto for personen som gjør oppsettet
- Et betalingskort for Metas meldingsavgifter
- Nettadressen til menighetens personvernerklæring, som Meta ber om når du publiserer appen din
- En B1 Admin-bruker som kan redigere menighetsinnstillinger og sende tekstmeldinger
- Tillatelse fra personene du skal sende meldinger til (se [Få tillatelse](#getting-permission))

</div>

## Hvordan WhatsApp skiller seg fra SMS {#how-whatsapp-differs-from-sms}

- **Meta godkjenner ordlyden først.** B1 sender hver WhatsApp-melding med en **mal**, altså ordlyd Meta har gjennomgått. En mal kan ha plassholdere som du fyller inn hver gang. B1 gir deg to generelle maler å sende inn, slik at du kan komme i gang uten å skrive egne.
- **Meta fakturerer menigheten din direkte.** Prisen avhenger av type melding og mottakerens land. Markedsføringsmeldinger, som inkluderer generelle kunngjøringer, koster vanligvis mer enn nyttemeldinger som påminnelser. Se [Metas priser](https://business.whatsapp.com/products/platform-pricing).
- **Nye kontoer har en daglig grense.** Du kan starte meldinger til opptil 250 forskjellige personer i løpet av 24 timer. Å verifisere organisasjonen din hos Meta er én måte å øke grensen til 2 000 på.
- **Levering er ikke garantert.** Meta kan begrense hvor mange markedsføringsmeldinger en person mottar, og de leverer dem ikke til numre i USA.
- **Meldingene er kortere.** En melding du skriver selv, kan ha opptil 900 tegn, og linjeskift fjernes.

## Sett opp Meta-kontoen din {#set-up-your-meta-account}

Hold et privat notat åpent mens du jobber. Du skal samle tre verdier til B1: en **access token**, en **WhatsApp Business Account ID** og en **phone number ID**.

:::info
Meta endrer skjermbildene sine ofte, så en knapp kan ha et litt annet navn enn det som vises her. Metas egen [veiledning for å komme i gang](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) har de nyeste trinnene.
:::

### 1. Opprett en Meta-app {#create-a-meta-app}

1. Gå til [Meta App Dashboard](https://developers.facebook.com/apps/), logg inn, og klikk på **Create App**.
2. Skriv inn et navn, for eksempel menighetens navn, og en kontakt-e-postadresse.
3. Velg **Connect with customers through WhatsApp** og klikk på **Next**.
4. Velg menighetens forretningsportefølje, eller opprett en hvis du ikke har en ennå.
5. Fullfør de gjenværende skjermbildene og klikk på **Create app**.
6. Klikk på **Start using the API**. Under **API Setup** velger du kontoen din, eller klikker på **Create a WhatsApp Business account**.
7. Kopier kontoens ID. Dette er din **WhatsApp Business Account ID**. Meta kaller den nå **Messaging account ID** på noen skjermbilder.

### 2. Legg til telefonnummeret ditt {#add-your-phone-number}

1. Under **API Setup** legger du til menighetens telefonnummer. Meta gir deg også et testnummer, men ikke bruk det i B1.
2. Skriv inn menighetens navn som visningsnavn. Dette er navnet folk ser i WhatsApp.
3. Skriv inn koden Meta sender til nummeret per SMS eller taleanrop.
4. Velg nummeret ditt i **From**-listen og kopier dets **Phone number ID**. Dette er en lang ID, ikke selve telefonnummeret.
5. I [WhatsApp Manager](https://business.facebook.com/wa/manage/home/) legger du til en betalingsmetode for kontoen.

### 3. Opprett et permanent tilgangstoken {#create-a-permanent-access-token}

Tokenet som **API Setup** tilbyr, er til testing og slutter snart å fungere. Opprett et permanent i stedet:

1. Åpne [Meta Business Settings](https://business.facebook.com/settings/) og klikk på **System users**.
2. Klikk på **Add**, skriv inn et navn som *B1*, og velg rollen **Admin**.
3. Velg den nye systembrukeren og klikk på **Assign assets**.
4. Velg appen din og slå på **Manage app**. Velg deretter WhatsApp-kontoen din og slå på full kontroll. Hvis Meta lister en WhatsApp-konto og en Messaging-konto hver for seg, gjør du dette for begge.
5. Klikk på **Assign assets**. Det kan ta noen minutter før endringen vises.
6. Klikk på **Generate token**, velg appen din, og velg alternativet for et token som aldri utløper.
7. Velg tillatelsene **whatsapp_business_messaging** og **whatsapp_business_management**.
8. Klikk på **Generate token** og kopier tokenet.

:::warning
Alle som har dette tokenet, kan sende meldinger som menigheten din betaler for. Ikke send det på e-post eller del det i en chat.
:::

## Koble til WhatsApp i B1 Admin {#connect-whatsapp-in-b1-admin}

1. På siden **Settings** klikker du på **Texting** i listen til venstre, og deretter på **Edit** i delen **Texting**.
2. Sett **Provider** til **WhatsApp**.
3. Skriv inn **Access Token**, **WhatsApp Business Account ID** og **Phone Number ID**.
4. Klikk på **Save**.

Lagring erstatter den forrige tekstmeldingsleverandøren din. Hvis du senere går tilbake til den leverandøren, må du skrive inn nøklene for den på nytt.

### Registrer nummeret ditt {#register-the-number}

Meta sender ikke meldinger fra nummeret ditt før det er registrert. Legg til og verifiser nummeret hos Meta først, som beskrevet i [Legg til telefonnummeret ditt](#add-your-phone-number).

1. Etter at du har lagret WhatsApp-detaljene dine, åpner du **Texting**-delen igjen med **Edit**. Finn **WhatsApp number**, som viser nummeret ditt, visningsnavnet og om det er **Connected** eller **Not connected**.
2. Hvis det er **Not connected**, skriver du inn en **6-sifret PIN**. Hvis nummeret allerede har en PIN for tofaktorverifisering, skriver du inn den. Ellers velger du en ny, og den blir nummerets PIN.
3. Klikk på **Register number**. Når det fungerer, ser du *The number is registered with Meta.*

B1 lagrer ikke PIN-koden, så oppbevar den sammen med menighetens øvrige passord.

Hvis Meta senere godkjenner et nytt visningsnavn for nummeret, klikker du på **Register again**, slik at det nye navnet trer i kraft. Du trenger det ikke til andre tider.

:::warning
Meta blokkerer et nummer i 72 timer etter 10 registreringsforsøk. Hvis du får en feil, les den før du prøver igjen.
:::

### Koble til svar og leveringsresultater {#connect-replies}

Dette gjør at B1 kan registrere STOP-svar og merke meldinger som ikke kunne leveres. Menigheten din trenger dette før du sender meldinger til medlemmer.

1. I B1 Admin går du tilbake til **Texting**-delen. Hvis den er lukket, klikker du på **Edit**. Kopier de to skrivebeskyttede feltene: **Inbound (STOP) webhook URL** og **Webhook verify token**.
2. Åpne appen din i [Meta App Dashboard](https://developers.facebook.com/apps/). Gå til **Use cases**, klikk på **Customize** ved siden av WhatsApp-bruksområdet, og åpne **Configuration**.
3. Lim inn den innkommende URL-en i **Callback URL** og verifiseringstokenet i **Verify token**, og klikk deretter på **Verify and save**.
4. I listen over webhook-felt abonnerer du på **messages**.
5. Klikk på **Publish** i appens meny og fullfør det Meta ber om, for eksempel et appikon og adressen til personvernerklæringen din. Inntil appen er publisert, kan Meta bare sende testhendelser til B1, og ekte STOP-svar vil gå glipp av.

Du må også sende inn minst én generell mal fra B1 Admin, som beskrevet neste. Det trinnet forteller Meta å sende kontoens svar til appen din.

## Få malene dine godkjent {#get-your-templates-approved}

Når WhatsApp er lagret, vises et område **Message templates** i **Texting**-delen. Det har to generelle maler:

| Mal | Brukes til | Meta-kategori |
|---|---|---|
| **Reminder** | Påminnelser om arrangementer, tjenester og oppgaver, forespørsler til frivillige og innsjekkingsmeldinger | Utility |
| **General announcement** | Alt personalet skriver selv, inkludert gruppetekster og arbeidsflyttekster | Marketing |

1. Velg et **Language**: English, Français, Português eller Kiswahili.
2. Under hver mal klikker du på **Submit to Meta**. Menighetens navn legges til ordlyden for deg.
3. Åpne delen igjen senere for å sjekke statusen: **In review**, **Approved** eller **Rejected**. Gjennomgangen kan ta opptil 24 timer.

For eksempel lyder den engelske påminnelsen slik:

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

Send inn hver generelle mal på ett språk, det som flest av medlemmene dine leser. B1 velger ikke språk for hver person. Ordet å svare med er STOP på alle språk.

Hvis bare **General announcement** er godkjent, sendes påminnelser med den. Det omvendte gjelder ikke: inntil **General announcement** er godkjent, kan personalet bare sende de malene menigheten din har skrevet selv.

:::info
Meta bestemmer endelig kategori og kan avvise en mal eller endre kategorien senere. Hvis den avviser en, vises årsaken under malen.
:::

### Skriv dine egne maler {#writing-your-own-templates}

For meldinger du sender ofte, for eksempel en velkomst til besøkende, skriv en mal i [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/). Spesifikk ordlyd er tydeligere for Meta enn en generell kunngjøring, og den beholder linjeskiftene sine.

- Merk hver plassholder med doble klammeparenteser, for eksempel `{{first_name}}` eller `{{1}}`, og bruk hver plassholder bare én gang.
- Plasser ordlyd før den første plassholderen og etter den siste. Meta godtar ikke en mal som starter eller slutter med en plassholder.
- Behold plassholdere i meldingens brødtekst. B1 kan ikke bruke maler med bilde, video eller dokument øverst, eller med plassholdere i overskriften eller knappene.

Godkjente maler vises under **Your own templates** i **Texting**-delen og i Text-vinduet.

## Send en testmelding {#send-a-test-message}

Prøv med ditt eget nummer før du sender meldinger til medlemmer:

1. Åpne din egen post i B1 Admin og sjekk at mobilnummeret ditt er riktig.
2. Klikk på **Send text message**, skriv en kort melding, og klikk på **Send**.
3. Når meldingen kommer frem i WhatsApp, svarer du **STOP**. Etter en liten stund bør B1 vise at du har meldt deg av tekstmeldinger.
4. Svar **START** for å få meldinger igjen.

Hvis meldingen kommer frem, men STOP ikke har noen effekt, gå gjennom [Koble til svar og leveringsresultater](#connect-replies) på nytt.

## Sending av meldinger {#sending-messages}

**Text**-knappen fungerer på samme steder som med [andre tekstmeldingsleverandører](./church-settings.md#texting). I Text-vinduet:

- **For å bruke en av dine egne maler** velger du den under **WhatsApp template** og fyller inn hver **Blank**. Den ferdige meldingen vises under plassholderne. Klikk på en brikke, for eksempel **First Name**, for å legge et flettefelt i en plassholder.
- **For å skrive en melding selv** lar du **Write your own message** være valgt. Den sendes inne i **General announcement**-malen, på én linje, med opptil 900 tegn.

[Arbeidsflyttekster](../serving/workflows.md#sending-a-text) har ingen malliste. Hvis den ferdige teksten samsvarer ord for ord med en av de godkjente malene dine, bortsett fra plassholderne, bruker B1 den malen. Ellers bruker den **General announcement**. Påminnelser og innsjekkingsmeldinger fungerer på samme måte, men bruker **Reminder**.

Svar som ikke er STOP eller START, vises ikke i B1.

:::warning
Ikke stol bare på WhatsApp for å nå foreldre i en nødsituasjon. En melding kan bli forsinket, eller ikke leveres i det hele tatt, så ha alltid en annen måte å nå dem på.
:::

### Telefonnumre {#phone-numbers}

Det er best å lagre numre med landskode, for eksempel +234 803 123 4567. Hvis et nummer ikke har landskode, bruker B1 landet til menighetens WhatsApp-nummer. For en menighet med et nigeriansk nummer blir 0803 123 4567 til +234 803 123 4567.

## Få tillatelse {#getting-permission}

Meta krever at folk samtykker før du sender dem meldinger. Personen må gi deg mobilnummeret sitt og bekrefte at de vil ha meldinger fra menigheten din, og menighetens navn må være tydelig når de samtykker. Et papirskjema eller et skjema på nettstedet ditt er greit. Før oversikt over hvem som har samtykket, og følg personvernlovene i landet ditt.

Medlemmer slår på påminnelser selv med **WhatsApp messages** i sine [varslingsinnstillinger](../../b1-church/getting-started/notification-preferences.md).

Alle kan svare **STOP** for å melde seg av. Unntaket er en person som skjuler telefonnummeret sitt bak et WhatsApp-brukernavn. B1 kan ikke se hvem som sendte den STOP-en, så hvis noen forteller deg at de fortsatt får meldinger, fjern mobilnummeret fra posten deres i B1 Admin.

## Feilsøking {#troubleshooting}

- **«Malene dine kunne ikke lastes inn»** -- Tilgangstokenet eller WhatsApp Business Account ID-en er feil, eller tokenet mangler tillatelsen **whatsapp_business_management**. Sjekk at du ikke skrev phone number ID-en i feil felt.
- **Meta can't verify the callback URL** -- Kopier **Inbound (STOP) webhook URL** og **Webhook verify token** på nytt fra B1 Admin. Begge må stemme nøyaktig.
- **«Malen ble sendt inn, men Meta koblet ikke til svarene»** -- Malen din er i orden, men STOP-svar når ikke B1. Sjekk at systembrukeren har full kontroll over både appen og WhatsApp-kontoen. Send deretter inn en generell mal på nytt, på et annet språk om nødvendig.
- **«Meta har ennå ikke godkjent noen av WhatsApp-malene dine»** -- Send inn de generelle malene, eller vent til Meta er ferdig med gjennomgangen.
- **«Ingen godkjent WhatsApp-mal passer til denne meldingen»** -- **General announcement** er ikke godkjent ennå, og meldingen samsvarer ikke med noen av dine egne maler.
- **«Nummeret ditt kunne ikke lastes inn»** -- Sjekk tilgangstokenet og **Phone Number ID**.
- **Registrering mislykkes med feil 133005** -- PIN-koden er feil. Hvis du har glemt den, åpner du nummerets innstillinger i WhatsApp Manager og endrer den under **Two-step verification**.
- **Registrering mislykkes med feil 133016** -- Det har vært for mange forsøk. Vent 72 timer, og prøv deretter igjen.
- **Alle meldinger mislykkes** -- Sjekk at nummeret vises som [**Connected**](#register-the-number), at kontoen har en betalingsmetode, og at **Phone Number ID** i B1 gjelder ditt eget nummer og ikke Metas testnummer.
- **Noen meldinger mislykkes** -- Personen bruker kanskje ikke WhatsApp på det nummeret, du har kanskje nådd den daglige grensen din, eller Meta kan ha holdt tilbake en markedsføringsmelding.

## Relaterte artikler {#related-articles}

- [Menighetsinnstillinger: Texting](./church-settings.md#texting) -- Andre tekstmeldingsleverandører
- [Tekst til gruppemedlemmer](../groups/group-members.md#texting-group-members) -- Send melding til en hel gruppe
- [Arrangementspåminnelser](../calendars/event-reminders.md) -- Påminn folk om kommende arrangementer
- [Varslingsinnstillinger](../../b1-church/getting-started/notification-preferences.md) -- Hva medlemmene kan styre
