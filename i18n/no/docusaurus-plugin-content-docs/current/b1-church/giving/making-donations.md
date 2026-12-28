---
title: "Gi gaver i B1.church-medlemsportalen"
sidebar_label: "Gi en gave"
description: "Gi en engangsgave eller fast gave til menigheten din gjennom B1.church, med eller uten konto, og se givehistorikken din etterpå."
---

# Gi en gave

<div class="article-intro">

Det finnes to måter å gi en gave på via menighetens B1.church-nettsted: den offentlige givesiden (ingen innlogging nødvendig) og givesiden for medlemmer (innlogging nødvendig). Begge bruker et sikkert gaveskjema fra menighetens betalingsleverandør (de fleste menigheter bruker Stripe).

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- For offentlige gaver trenger du ingen konto -- bare besøk menighetens side **Doner**.
- For gaver som medlem, med historikk og lagrede betalingsmetoder, må du [logge inn](../getting-started/logging-in.md) på kontoen din først.

</div>

## Offentlig givside (ingen innlogging nødvendig) {#public-donation-page-no-login-required}

Alle kan gi en gave uten å opprette en konto:

1. Gå til menighetens side **Doner**.
2. Gaveskjemaet vises på venstre side av siden. Hvis menigheten din bruker Stripe, velger du først hvordan du vil betale: **Credit/Debit Card** eller **Bank Account (ACH)** (**Bank Account (PAD)** for kanadiske menigheter). Deretter velger du **Gi en engangsgave** for en engangsgave, eller **Gi en fast gave** for å gi etter en plan, og velger **Frequency** (**Weekly**, **Bi-Weekly**, **Monthly**, **Quarterly** eller **Annually**) og **Start Date**. Gaver fra bankkonto gjelder bare én gang, så disse knappene forsvinner når du velger bankkonto.
3. Skriv inn **fornavn**, **etternavn** og **e-post**, og fullfør sjekken **I'm not a robot**. For en kortgave skriver du inn kortopplysningene dine; for en bankkonto logger du inn i banken din gjennom Stripe for å koble den til («You'll log in to your bank to authorize the connection. Your credentials are never shared.»).
4. Under **Fond** skriver du inn et **Beløp** og velger **Fond**. Hvis menigheten har lagt til en beskrivelse for fondet, vises den under. Klikk på **Legg til flere** for å fordele gaven din på flere fond, og det røde fjernikonet for å ta et fond bort igjen.
5. Du kan eventuelt legge til et **Notat (valgfritt)**. Hvis menigheten lar givere dekke behandlingskostnadene, kan du krysse av for «I'll generously add» gebyret «to cover the transaction fees so you can keep 100% of my donation.» **Total Donation Amount** oppdateres under. Noen menigheter legger i stedet til gebyret automatisk og viser «Transaction fees of» beløpet «are applied.»
6. Klikk på **Doner** for å fullføre gaven din. En grønn melding «Thank you for your donation!» erstatter skjemaet.

For en engangsgave med kort på minst 0,50 USD kan en knapp for **Apple Pay** eller **Google Pay** vises over kortfeltene når enheten din støtter det, etterfulgt av **Or pay with** og de vanlige feltene.

For å gi uten at navnet ditt står på gaven, krysser du av for **Gi anonymt (bare engangsgaver)**. Navnefeltene og alternativet for fast gave forsvinner da.

På høyre side av siden, under **Administrer gaver**, finner du en lenke til **Instruksjoner for ACH-betaling** hvis du heller vil gi med bankoverføring. Det finnes også en knapp for **Logg inn** (og en lenke **Logg inn for å administrere eksisterende gaver** under skjemaet) hvis du vil logge inn for å få tilgang til flere funksjoner, som givehistorikk.

Siden **Giving** i medlemsportalen (`/mobile/donate`) viser samme skjema når du er logget ut, med overskriften «Support» your church og «Already have an account? **Sign in to manage recurring gifts and view history.**» under. Hvis menigheten din ikke har koblet til noen betalingsleverandør i det hele tatt, ser besøkende som er logget ut i stedet «Giving is not yet set up for this church».

:::tip
Hvis du allerede er innlogget når du besøker den offentlige givesiden, sendes du automatisk videre til givesiden for medlemmer, der du har tilgang til hele givehistorikken din og lagrede betalingsmetoder. Hvis du fulgte en givelenke, åpnes gaveskjemaet med en gang, med **Recurring** forhåndsvalgt når lenken ba om det.
:::

## Givelenker og QR-koder {#giving-links-and-qr-codes}

Menigheten din kan dele en lenke eller QR-kode som åpner givesiden med et fond og et beløp allerede valgt, eller med **Recurring** allerede valgt for en «gi månedlig»-oppfordring. Når lenken setter fondet, er de andre fondene låst og **Add More** er skjult; når den setter beløpet, er også feltet **Amount** låst -- slik at du gir nøyaktig det oppfordringen ba om. Du kan fortsatt bytte mellom en engangsgave og en fast gave. Innloggede medlemmer havner på gaveskjemaet med valget for fast gave overført; fondet og beløpet fra lenken gjelder bare for gjesteskjemaet.

## Givesiden for medlemmer (innlogget) {#member-donation-page-logged-in}

Når du er innlogget, viser siden **Giving** i medlemsportalen en knapp for **Gi** og en knapp for **Skriv ut kvittering** øverst, etterfulgt av disse seksjonene:

- **I år** (med inneværende år som tittel) -- Totalen din for året så langt og antall gaver, med en lenke til **Hele historikken**. Se [Givehistorikk](./donation-history.md) for detaljer.
- **Gjentagende** -- Dine planlagte gaver, med en lenke til **Administrer**.
- **Nylig aktivitet** -- Dine tre siste gaver, med en lenke til **Gjenta siste gave** som åpner gaveskjemaet.
- **Betalingsmetoder** -- Dine lagrede kort og bankkontoer (hver med utløpsdato, eller e-postadressen for en PayPal-konto), med en lenke til **Administrer** for å legge til et kort eller en bankkonto og for å redigere eller fjerne lagrede. «No saved payment methods.» vises til du legger til en.
- Et kort med kampanjefremdrift, hvis menigheten har en aktiv kampanje -- se [Kampanjeløfter](#campaign-pledges) nedenfor.

**Gjenta siste gave** vises først når du har gitt minst én gang, og knappen **Gi** bare når menigheten tar imot gaver på nett.

Slik gir du:

1. Åpne givesiden fra menighetens fane **Doner**, fra knappen **Gi** i seksjonen **Giving** på [Hjem-oversikten](../getting-started/navigating.md#home), eller fra **Historikk** i seksjonen **Giving** på [Me-siden](../getting-started/me-page.md). På givesiden trykker du på **Gi** for å åpne gaveskjemaet.
2. **Gi en engangsgave** er valgt når skjemaet åpnes; trykk på **Gi en fast gave** for å gi etter en plan i stedet, og velg deretter **Start Date** og **Frequency**. Hvis du trykker på det valgte alternativet igjen, foldes skjemaet sammen.
3. Velg betalingsmetode. Nedtrekkslisten **Method** viser dine lagrede kort og bankkontoer (for eksempel «Visa ****4242»). Hvis du ikke har noen ennå, vises kortfeltene i stedet under **Enter card details** -- på Stripe lagres kortet automatisk på kontoen din, så det står i nedtrekkslisten neste gang. For å betale fra en bankkonto på Stripe må du først legge den til under **Payment methods** (se [Administrere betalingsmetoder](./donation-history.md#managing-payment-methods)). Menigheter på Paystack eller Kingdom Funding har også **Enter new card** i nedtrekkslisten, en avkrysningsboks for **Save this card for future donations** og en knapp for **Use a saved payment method instead**.
4. Under **Fund** velger du fondet du vil gi til, og skriver inn **Amount** (minst 0,50 USD); klikk på **Add More** for å gi til mer enn ett fond. En kort beskrivelse av fondet vises under det når menigheten har lagt til en. Listen viser bare fondene menigheten tilbyr givere, selv om du er ansatt og kan se andre fond i B1 Admin. Legg til et **Memo (valgfritt)** hvis du vil, og kryss av for å dekke transaksjonsgebyret når menigheten tilbyr det.
5. Klikk på **Preview Donation**. **Donation Preview** viser navnet ditt, betalingsmetoden, givertypen, datoen (eller startdatoen og frekvensen for en fast gave), notatet ditt, hvert fond og beløp, transaksjonsgebyret hvis du dekker det, og totalen. Klikk på **Donate** for å fullføre den, eller **Cancel** for å gå tilbake og endre noe. For å forlate skjemaet helt trykker du på **Back to Giving**.

Etter at gaven din er behandlet, vises «Thank you for your donation.» (eller «Recurring donation created. Thank you for your donation.») en liten stund, og gaven din vises i [givehistorikken](./donation-history.md) din. Menigheter på PayPal viser også **PayPal**-knapper for engangsgaver her; etter at du har godkjent i PayPal, velger du **Donate** for å fullføre.

Hvis menigheten din ikke har opprettet noen fond ennå, står det i skjemaet: «No donation funds have been configured for this church. Please contact your administrator.»

:::info
Hvis gavene du har gitt er registrert i mer enn én valuta, omregnes totalen for året og totalen i historikken til menighetens valuta, med et notat **Omregnet etter gjeldende valutakurser** under. Enkeltgavene i historikken din viser fortsatt den opprinnelige valutaen.
:::

## Betalingsmetoder {#payment-methods}

Gaver behandles trygt av betalingsleverandøren menigheten din er koblet til. Hva du kan betale med, avhenger av leverandøren:

- **Stripe** -- kreditt- eller debetkort (inkludert Apple Pay og Google Pay for engangsgaver), eller bankkonto (ACH i USA, forhåndsautorisert debet i Canada).
- **Kingdom Funding** -- kreditt- eller debetkort, eller bankkonto (ACH), valgt med bryteren **Card** / **Bank (ACH)**. Menigheten din kan sette et annet behandlingsgebyr for banktransaksjoner, så gebyret du tilbys å dekke, oppdateres når du bytter mellom **Card** og **Bank (ACH)**.
- **Paystack** (menigheter i Afrika) -- lokale kort, mobilbetaling og banktransfer, i din lokale valuta; betalingen fullføres i et sikkert Paystack-vindu.
- **PawaPay** (mobilpenger i Afrika) -- velg **Mobile money network**, skriv inn **Mobile money phone number**, og godkjenn gaven med PIN-koden din på telefonen. Se [Gi med mobilpenger](#mobile-money).
- **PayPal og Venmo** -- menigheter som allerede hadde PayPal satt opp, viser knapper for **PayPal** og **Venmo** over kortfeltene for engangsgaver. Faste gaver bruker kortfeltene.

Når du er innlogget, kan betalingsmetodene dine lagres for senere bruk, slik at det går raskere å gi neste gang.

### Gi med mobilpenger {#mobile-money}

Når menigheten din bruker PawaPay, ber gaveskjemaet om et **Mobile money network** og et **Mobile money phone number** i stedet for et kort:

1. Velg nettverket ditt og skriv inn nummeret slik du vanligvis sier det, med eller uten landskode.
2. Noen nettverk krever først en engangskode. Skjemaet forteller deg hva du skal ringe, og du skriver inn koden under **Code from your network**.
3. Klikk på **Donate**. **Approve the payment** vises, og telefonen din ber om PIN-koden for mobilpenger. Med Wave klikker du på **Open Wave** og godkjenner der.
4. La siden stå åpen til «Thank you for your donation.» vises.

Hvis du klikker på **Stop waiting** og godkjenner betalingen etterpå, trykker du på donasjonsknappen igjen med de samme opplysningene. Betalingen du allerede har gjort, brukes, og du blir ikke bedt om å betale to ganger. Gaver med mobilpenger er bare engangsgaver.

:::info Giving med bankkonto uten innlogging
Hvis du gir som gjest (uten å logge inn) med bankkonto, må kontoen verifiseres umiddelbart ved at du logger inn i banken din. Hvis det ikke går, ser du «Denne bankkontoen kunne ikke verifiseres umiddelbart. Gi med kort, eller logg inn og legg til bankkontoen under givingprofilen din.» Bankkontoer som trenger noen dager med verifisering, kan bare legges til etter at du har logget inn.
:::

:::warning
Hvis gaven din ikke går gjennom, kontroller betalingsopplysningene dine og prøv igjen. Hvis problemet vedvarer, kontakt menighetskontoret for hjelp.
:::

## Kampanjeløfter {#campaign-pledges}

Når menigheten din kjører en givekampanje, vises et kampanjekort på givesiden (og på den offentlige givesiden). Det viser kampanjens navn, datoer og beskrivelse, en fremdriftslinje med prosentandelen som er nådd, og «*beløp* given of *mål* goal • *beløp* pledged».

Hvis menigheten din lar medlemmer gi løfter, ser innloggede medlemmer også en knapp for **Make a Pledge**:

1. Trykk på **Make a Pledge**. Dialogen forklarer «Pledge an amount you intend to give toward this campaign.»
2. Skriv inn **Pledge Amount** og trykk på **Save** (eller **Cancel**).

Kortet viser deretter «You pledged» beløpet ditt, hvor mye av det du har gitt så langt, og en status -- **Not started**, **In progress**, **Fulfilled** eller **Beyond pledged**. Trykk på **Update Pledge** for å endre beløpet. Løfter er en erklæring om hensikt; gaver til kampanjens fond teller mot dem etter hvert som du gir.

## Neste steg {#next-steps}

- [Givehistorikk](./donation-history.md) -- Se tidligere gaver og skriv ut givekvitteringer
