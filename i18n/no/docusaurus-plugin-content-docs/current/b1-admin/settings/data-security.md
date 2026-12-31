---
title: "Datasikkerhet"
description: "Se hvordan ChurchApps beskytter menighetens data i B1 Admin, hva som lagres, hvilke eksterne tjenester som mottar det, hvor lenge kopier beholdes, og verktøyene for GDPR-data."
---

# Datasikkerhet

<div class="article-intro">

Ingen system er helt sikkert, men ChurchApps tar datasikkerhet på alvor. Denne siden forklarer tiltakene som er satt inn for å beskytte alle data som registreres i B1.church Admin og andre ChurchApps-produkter.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Les gjennom denne siden for å forstå hvordan menighetens data beskyttes
- Sett opp [Roller og tillatelser](./roles-permissions.md) for å styre hvem som får tilgang til sensitiv informasjon
- Gjør deg kjent med [personvernerklæringen](https://churchapps.org/privacy)

</div>

## Begrense sensitive data som lagres {#limiting-sensitive-data-stored}

Vi lagrer aldri hele kort- eller bankkontonumrene som brukes til gaver. Med Stripe går kortopplysningene rett fra giverens nettleser eller telefon til Stripe, og når aldri våre servere. For en lagret betalingsmetode kan vi beholde en kort beskrivelse, for eksempel korttype og de fire siste sifrene.

Vi lagrer heller aldri passord. Hvert passord går gjennom en envegs-hash, så ingen kan lese det tilbake fra databasen, heller ikke vi.

## Hva som lagres {#what-is-stored}

Hva B1 holder på, avhenger av hva menigheten din legger inn. Mye av det er privat, og noe av det er sensitivt:

- **People:** navn, kontaktopplysninger, fødselsdatoer, kjønn, sivilstatus, profilbilder, husstander og egendefinerte felt, notater og dokumenter menigheten din legger til
- **Children:** de samme opplysningene som for andre personer, pluss innsjekkingsregistreringer og hvem som kan hente dem
- **Helseopplysninger:** notater på navnelapper, som ofte inneholder et barns allergier, og alt om helse som menigheten din legger i et skjema, et notat eller et egendefinert felt
- **Gaver:** hvem som ga, når, hvor mye og til hvilket fond
- **Oppmøte, grupper og tjeneste**
- **Meldinger:** e-poster, tekstmeldinger, gruppesamtaler og private meldinger sendt via B1
- **Innlogginger:** innloggings-e-poster, innloggingstidspunkter og internettadresser

At en person står i en menighets registre, kan også vise personens religion, som britisk og EU-lovgivning regner som sensitivt.

:::warning
Hvis noen brøt seg inn i en menighets registre, kunne alt over bli eksponert. Hele kort- og bankkontonumre og lesbare passord ville ikke være det, fordi vi ikke lagrer dem. Legg bare inn det menigheten din trenger, og bruk [Roller og tillatelser](./roles-permissions.md) for å begrense hvem som kan se det.
:::

## Bruke standard beste praksis {#using-standard-best-practices}

Data krypteres på vei til og fra serverne våre med HTTPS, og krypteres der det lagres hos Amazon Web Services (AWS). Databasene kan ikke nås direkte fra internett.

Du kan slå på [tofaktorinnlogging](../profile/managing-profile.md#two-factor-sign-in) for din egen konto, og domeneadministratorer kan se endringer i [revisjonsloggen](../reports/audit-log.md).

## Sikkerhetskopier {#backups}

Hver menighets fil kopieres til separat AWS-lagring, vanligvis innen 15 minutter etter en endring. Vi beholder også eldre kopier, vanligvis opptil to uker gamle, i tilfelle et problem ikke blir oppdaget med en gang. Kopier som lages før serverutvedlikehold, beholdes i opptil 30 dager. Sikkerhetskopier er kryptert og er ikke offentlige.

Når du sletter eller anonymiserer noen, skjer endringen med en gang i B1, men de eldre kopiene inneholder fortsatt personen til de blir erstattet eller fjernet, noe som kan ta opptil 30 dager.

## Datasegregering {#data-segregation}

Hver menighets data lagres i sin egen databasefil. Medlemmene dine, grupper, gaver, oppmøte, meldinger, oppgaver og nettstedsinnhold holdes i en fil som bare tilhører din menighet, og filen godtar ikke poster fra en annen menighet. Innenfor en menighets fil har hver del av B1 (Medlemskap, Giving, Oppmøte, Meldinger, Oppgaver og Innhold) sitt eget sett med tabeller.

En egen felles database holder det som trengs før en menighet er valgt, for eksempel innloggingskontoer med hashede passord, listen over menigheter og hvilke menigheter hver innlogging tilhører.

:::info
Fordi hver menighet har sin egen fil, holdes postene adskilt fra alle andre menigheters. Rollene og tillatelsene dine styrer hvem i din menighet som kan se hver type data.
:::

## Begrenset tilgang {#limited-access}

Bare serveradministratorene som trenger det, kan logge inn på produksjonsserverne. Dette er for tiden to personer, som også er medlemmer av styret. Utviklere, frivillige og andre styremedlemmer får ikke tilgang. Automatiserte jobber når også serverne for å slippe oppdateringer og ta vare på databasene.

## Personvernerklæring {#privacy-policy}

Dine data tilhører deg, og vi selger dem aldri. Vi deler noe av dem med tjenestene som hjelper oss å drive B1, og som er oppført under [Underleverandører](#sub-processors). Du kan lese vår fullstendige personvernerklæring [her](https://churchapps.org/privacy).

## GDPR-samsvar {#gdpr-compliance}

ChurchApps støtter GDPR-samsvar for menigheter med medlemmer i Storbritannia eller EU/EØS. Slik håndterer vi de viktigste kravene:

### Rettigheter for registrerte {#data-subject-rights}

ChurchApps tilbyr verktøy som hjelper menigheter med å besvare henvendelser fra registrerte:

- **Innsynsrett (artikkel 15)** — Medlemmer kan be om en kopi av sine personopplysninger ved å kontakte menigheten sin. Domain Admins kan eksportere en hvilken som helst persons data med **Eksporter data** på personens registrering, eller fra delen **Datahåndtering** i persons redigeringsskjema, i B1.church Admin.
- **Rett til sletting (artikkel 17)** — Medlemmer kan selv be om sletting av kontoen sin fra profilsiden sin (se [Behandle forespørsler om sletting av konto](../profile/account-deletion.md)), eller ved å kontakte menigheten sin direkte. Domain Admins kan også anonymisere en persons data i alle moduler fra delen **Datahåndtering** på personens detaljside. Anonymisering erstatter personopplysninger med generiske verdier, men beholder samlede registreringer (gavesummer, oppmøtetall) som trengs for menighetens økonomirapportering.
- **Rett til begrensning (artikkel 18)** — Medlemmer kan be om begrensning av behandlingen ved å kontakte menigheten sin, blant annet ved å reservere seg mot kommunikasjon.
- **Rett til dataportabilitet (artikkel 20)** — Domain Admins kan eksportere personopplysninger i et strukturert, maskinlesbart JSON-format på vegne av medlemmer som ber om det.

### Bruke verktøyene for datahåndtering {#using-the-data-management-tools}

Bare **Domain Admins** kan bruke disse verktøyene. For å åpne dem for en enkeltperson:

1. Gå til **Personer** i B1 Admin og åpne personens registrering.
2. Klikk på **Rediger** for å gå i redigeringsmodus.
3. Scroll ned til delen **Datahåndtering** (skjult som standard) og klikk for å utvide den.
4. Bruk **Eksporter data** for å laste ned en JSON-fil med dataene som er lagret for personen. Private meldinger er ikke med. (Den samme lenken **Eksporter data** finnes også blant handlingene under personens navn, uten at du må åpne redigeringsskjemaet.)
5. Bruk **Anonymiser** for å erstatte personopplysninger med generiske verdier. Du blir bedt om å skrive `ANONYMIZE` for å bekrefte — denne handlingen kan ikke angres.

:::warning
Anonymisering er permanent. Gavesummer og oppmøtetall beholdes for økonomirapportering, men alle personlige identifikatorer (navn, e-post, adresse osv.) fjernes og kan ikke gjenopprettes.
:::

### Databehandling {#data-processing}

ChurchApps fungerer som **databehandler** på vegne av menigheten din (**behandlingsansvarlig**). For våre egne registre over menighetene og lederne som registrerer seg, er ChurchApps behandlingsansvarlig. Vår [databehandleravtale](https://churchapps.org/terms) beskriver ansvaret til hver part, blant annet bruk av underleverandører, rutiner for varsling ved brudd og håndtering av data ved oppsigelse.

### Internasjonale dataoverføringer {#international-data-transfers}

ChurchApps-data er vert hos Amazon Web Services (AWS) i USA. Overføringer til AWS fra Storbritannia/EU dekkes av deres standardavtaleklausuler (SCC-er) under [AWS-databehandlingstillegget](https://aws.amazon.com/compliance/data-processing-addendum/). AWS' databehandleravtale inngår automatisk i AWS-tjenestevilkårene for alle kunder. De andre tjenestene nedenfor har sine egne vilkår.

For detaljer om hvordan risikoen ved overføring er vurdert, se [Vurdering av overføringsrisiko](./transfer-risk-assessment.md).

### Underleverandører {#sub-processors}

Disse tjenestene mottar noen data slik at B1 kan fungere på churchapps.org sine servere:

| Tjeneste | Hva den er til for | Hva den kan motta |
|---|---|---|
| **Amazon Web Services (AWS)** | Kjører serverne våre, lagrer data, sender e-post | Alle data i B1 |
| **Vercel** | Kjører b1.church-nettstedene og medlemsappen | Besøkte sider, IP-adresse og nettleserdetaljer. Når noen er logget inn, sender nettleseren også navn, e-post og innloggingstoken |
| **Sentry** | Forteller oss når noe går i stykker | Feildetaljer, som kan inkludere det som ble lagret i det øyeblikket, sideadresser, IP-adresse og enhet. Den tar også opp skjermstegene i noen besøk, med tekst skjult og bilder blokkert |
| **Google Analytics** | Teller hvordan B1 brukes | Besøkte sider, enhet, omtrentlig plassering og hvilket menighetsnettsted det gjaldt |
| **HubSpot** og **Mautic** | Vår kontakt med menigheter som registrerer seg | Menighetens navn og adresse, og navnet og e-postadressen til personen som registrerte den. Mautic mottar også e-postadressen som brukes ved innlogging, for å telle innlogginger fra menighetsledere |
| **OpenRouter**, **Vercel**, **OpenAI** og AI-selskapene de er koblet til | Hjelpechat, AI-personsøk og AI-verktøy for nettsted og preken | Det du skriver inn i verktøyet, som kan inkludere et navn, nettstedstekst, bilder og bildetekster til preker. AI-personsøk sender ikke medlemslisten din |
| **Expo**, **Apple**, **Google** og nettleserprodusentene | Leverer varsler til telefoner og nettlesere | Varslets tekst og enhetens adresse for varsler |
| **Google** | Sjekker at besøkende ikke er roboter (reCAPTCHA) når noen gir, registrerer seg eller sender et skjema uten å logge inn, og viser kart på menighetsnettsteder | IP-adresse, nettleserdetaljer og adressen som vises |
| **OpenStreetMap** | Finner en menighet på kartet | Menighetens adresse |

Disse mottar bare data hvis menigheten din eller personen som logger inn, velger å bruke dem:

| Tjeneste | Hva den kan motta |
|---|---|
| **Stripe**, **PayPal**, **Square**, **Paystack**, **PawaPay**, **Kingdom Funding** eller **ePayMints** | Giverens navn, kontaktopplysninger, gave og betalingsopplysninger |
| **Google**- eller **Microsoft**-innlogging | At personen logger inn i B1. De sender oss personens navn, e-post og bilde |
| **Tekstmelding- og WhatsApp-leverandører**, for eksempel Twilio eller Clearstream | Telefonnumre og tekst i meldinger |
| **Google Drive**, **Dropbox**, **OneDrive** og andre leverandører av fillagring og innhold | Filene menigheten din kobler til eller lagrer der |
| **Apper du kobler til selv** med en API-nøkkel, webhook eller AI-assistent | Alt du lar appen lese |

Hvis du kjører B1 på din egen server, tar tjenestene du setter opp, plassen til disse.

:::info
For fullstendige detaljer om hvordan vi håndterer personopplysninger, se vår [personvernerklæring](https://churchapps.org/privacy) og [vilkår for bruk](https://churchapps.org/terms). Hvis du har spørsmål om GDPR-samsvar, kontakt oss på support@churchapps.org.
:::
