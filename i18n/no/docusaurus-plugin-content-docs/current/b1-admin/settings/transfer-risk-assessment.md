---
title: "Overføring av risikoevaluering"
description: "ChurchApps' samsvarsdokumentasjon for overføring av kirkedata fra UK/EØS til USA i B1 Admin: sikkerhetstiltak, underdatabehandlere og tilgangskontroll."
---

# Overføring av risikoevaluering

<div class="article-intro">

Dette dokumentet registrerer ChurchApps' vurdering av risiko knyttet til internasjonale overføringer av personopplysninger fra Storbritannia/EØS til USA, som kreves under Storbritannias GDPR og EU GDPR. Dette er en intern samsvarpost som vedlikeholdes av ChurchApps som databehandler.

</div>

**Sist gjennomgått:** desember 2026

## 1. Overføringsdetaljer

| Element | Detalj |
|---|---|
| **Dataeksportør** | Kirker som bruker ChurchApps (Datakontrollanter) som er lokalisert i Storbritannia/EØS |
| **Dataimportør** | ChurchApps (Databehandler), som opererer fra USA |
| **Kategorier av datasubjekter** | Kirkens medlemmer, deltakere, besøkende, givere, frivillige, barn (administrert av foreldre/administratorer) |
| **Kategorier av personopplysninger** | Navn, e-postadresser, telefonnummere, postadresser, fødselsdato, kjønn, sivilstatus, profilbilder, donasjonsposter, oppmøteposter, gruppemedlemskap, frivilligoppdrag, meldingshistorikk, innloggingsposter, og egendefinerte felt, notater, skjemaer og dokumenter som en menighet legger til |
| **Sensitive data** | Medlemskap og oppmøte i menigheten kan avsløre religiøs overbevisning (GDPR artikkel 9). Menigheter kan også legge inn helsedata, oftest barns allergier i notater på navnelapper. Gaveregistreringer og private meldinger lagres også. Hele kort- og bankkontonumre lagres aldri. |
| **Formål med overføring** | Levering av kirkestyrssoftwaretjenester (medlemsadministrasjon, donasjoner, oppmøtesporing, kommunikasjon, frivilligplanlegging, hendelsesregistrering) |
| **Destinasjonsland** | USA |
| **Overføringsmekanisme** | EU standard kontraktuelle klausuler (SCCs) og Storbritannias internasjonale dataoverføringstillegg (IDTA), innlemmet via AWS-databehandlingstillegget. Andre underleverandører bygger på sine egne avtaler, listet nedenfor |

## 2. Underbehandlere

| Underbehandler | Rolle | Sted | Overføringsmekanisme |
|---|---|---|---|
| **Amazon Web Services (AWS)** | Infrastruktur-hosting, datalagring, innholdslevering (us-east-2-område) | USA | AWS DPA med SCCs (automatisk inkludert i AWS-vilkår) |
| **Vercel** | Hosting for b1.church-nettstedene og medlemsappen, og AI-verktøy for nettsted | USA | Under bekreftelse |
| **Sentry** | Feilrapporter og opptak av noen besøk, med tekst skjult | USA | Under bekreftelse |
| **Google** (Analytics, reCAPTCHA, Maps, push-varsler) | Bruksantall, robotkontroller, kart, varsler | USA | Under bekreftelse |
| **HubSpot** | Kontaktregistreringer for menigheter som registrerer seg | USA | Under bekreftelse |
| **Mautic** | Kontaktregistreringer for menigheter som registrerer seg, og innloggingstall for menighetsledere | Under bekreftelse | Under bekreftelse |
| **OpenRouter** og **OpenAI**, med AI-selskapene OpenRouter er koblet til | Hjelpechat, AI-personsøk, AI-verktøy for nettsted og preken | USA | Under bekreftelse |
| **Expo** og **Apple** | Push-varsler | USA | Under bekreftelse |
| **OpenStreetMap** | Finner en menighets adresse på kartet (ingen medlemsdata) | Storbritannia og EU | Ikke nødvendig for medlemsdata |
| **Stripe**, hvis menigheten bruker det | Betalingsbehandling for gaver | USA | Stripe DPA med SCCs |

Menigheter kan også koble til andre betalings-, tekstmelding- og filtjenester under sin egen avtale med den tjenesten. Se [Datasikkerhet](./data-security.md#sub-processors) for listen og hva hver av dem mottar.

Med Stripe sendes kortopplysninger direkte fra giverens nettleser eller telefon til Stripe. ChurchApps lagrer aldri hele kort- eller bankkontonumre.

## 3. Risikoevaluering

### 3.1 Kryptering

- **Under transport:** All data er kryptert ved hjelp av TLS/HTTPS for all kommunikasjon mellom brukere og ChurchApps-servere.
- **I hvile:** Data som lagres på AWS er kryptert i hvile ved hjelp av AWS-administrert kryptering.

### 3.2 Tilgangskontroller

- Produksjonsservertilgang er begrenset til to individer som er medlemmer av ChurchApps-styret.
- Utviklere, frivillige og andre styremedlemmer har ikke tilgang til produksjonsservere eller databaser.
- Databasservere er bak en brannmur og er ikke direkte tilgjengelige fra internett.
- Automatiserte jobber når også serverne for å slippe oppdateringer og vedlikeholde databasene.
- Hver menighet kan bare få tilgang til sine egne data gjennom tilgangskontroller på applikasjonsnivå.

### 3.3 Dataaggregering

Hver menighets data lagres i sin egen databasefil, adskilt fra alle andre menigheters. En felles database holder innloggingskontoer (med hashede passord), listen over menigheter og hvilke menigheter hver innlogging tilhører. En menighets fil holder menighetens medlemskap-, giving-, oppmøte-, meldings-, oppgave- og innholdsposter samlet.

### 3.4 Dataminimalisering

- Hele kort- og bankkontonumre lagres ikke.
- Passord lagres ved hjelp av enveiskryptering og kan ikke hentes.
- Kirker kontrollerer hvilke data de samler fra medlemmene sine.

### 3.5 Rettighetene til datasubjekt

ChurchApps gir tekniske verktøy som gjør det mulig for kirker å oppfylle forespørsler fra datasubjekter:

- **Tilgang og portabilitet:** Full dataeksport i maskinlesbart JSON-format.
- **Sletting:** Anonymisering på tvers av alle moduler, der personopplysninger erstattes med generiske verdier samtidig som samleregistre som kreves for finansiell rapportering bevares. Sikkerhetskopier kan fortsatt inneholde personen i opptil 30 dager.
- **Restriksjon:** Inaktiv medlemskapsstatus ekskluderer individer fra søk, katalog, rapporter og meldinger mens du beholder deres post.
- **Retting:** Medlemmer og administratorer kan redigere personopplysninger gjennom applikasjonen.

### 3.6 Bruddarmelding

ChurchApps forplikter seg til å varsle berørte kirker innen 72 timer fra det blir klar over et brud på personopplysninger, som dokumentert i [vilkår for tjeneste](https://churchapps.org/terms) (avsnitt 11.6).

### 3.7 Risiko for tilgang fra US-regjering

Den primære risikoen forbundet med data-hostet i USA er potensiell tilgang fra US-myndighetene under FISA seksjon 702 eller direktiv 12333. Denne risikoen vurderes som **lav** av følgende årsaker:

- ChurchApps behandler menighetsregistre, som har liten etterretningsverdi, selv om de kan avsløre religiøs overbevisning.
- Datasubjekter er kirkens medlemmer og deltakere -- ikke kategorier som typisk blir målrettet av overvåkingsprogrammer.
- AWS DPA inkluderer forpliktelser angående tilgang til statlige forespørsler og transparensrapportering.
- EU-USA dataprivatsframeworket (etablert 2023) gir ytterligere sikkerhetsmuligheter for dataoverføringer til sertifiserte US-organisasjoner.

## 4. Samlet risikokonclusjon

Registrene er sensitive. De kan avsløre religiøs overbevisning, og de inkluderer barns opplysninger, noen helseopplysninger, gaver og private meldinger. Et brudd kan føre til reell skade, så sikkerhetstiltakene betyr mer enn dataenes lave etterretningsverdi. De er:

- Standardkontraktuelle klausuler for lagring av menighetsregistre på AWS
- Kryptering under transport og i hvile
- Pålogging til produksjonsservere begrenset til to autoriserte personer
- Én egen databasefil for hver menighet
- Ingen lagring av hele kort- eller bankkontonumre eller lesbare passord
- Tekniske verktøy for å utøve rettighetene til registrerte

Med disse sikkerhetstiltakene vurderes den gjenværende risikoen ved å lagre menighetsregistre i USA som **lav til middels**. Avtalene merket «Under bekreftelse» i avsnitt 2 er ikke en del av denne konklusjonen ennå.

## 5. Gjennomgangsplan

Denne evalueringen vil bli gjennomgått årlig eller når det er en vesentlig endring i databehandlingen, underbehandlere eller juridisk rammeverk som styrer internasjonale dataoverføringer.
