---
title: "Logge inn i B1.church og medlemsportalen"
sidebar_label: "Innlogging"
description: "Logg inn i B1.church medlemsportalen med passord, single sign-on eller en kode sendt på e-post, bruk tofaktorkoder, tilbakestill et glemt passord og logg ut."
---

# Innlogging

<div class="article-intro">

Å logge inn i B1.church gir deg tilgang til medlemsportalen, der du kan se hva som kommer for deg, administrere grupper, gi online og bruke alle verktøyene menigheten din har satt opp. Denne artikkelen dekker hvordan du logger inn (med passord, single sign-on eller en kode sendt på e-post), navigerer i brukermenyen din og logger ut.

</div>

## Opplæringsvideo

<YouTube id="Y5dVC9D6cLs" title="Logging In and Installing the B1.church App" next="Updating Your Profile and Notifications" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en ChurchApps-konto. Se [Kom i gang](./index.md) for å opprette en.
- Du trenger menighetens B1.church-nettadresse (for eksempel `https://dinmenighet.b1.church`).

</div>

## Slik logger du inn

1. Gå til menighetens B1.church-nettadresse (for eksempel `https://dinmenighet.b1.church`).
2. Klikk på knappen **Logg inn** øverst til høyre i topptekstene. Hvis menigheten din ikke har slått på knappen **Logg inn** for nettstedet sitt, gå i stedet til `https://dinmenighet.b1.church/login`.
3. Skriv inn **e-postadressen** og **passordet** ditt, eller klikk **Fortsett med Google** eller **Fortsett med Microsoft** når single sign-on tilbys. Hvis du heller ikke vil bruke passord, klikk **Send meg en kode** i stedet (se [Logge inn med en kode sendt på e-post](#signing-in-with-an-emailed-code)).
4. Klikk **Logg inn**.

Hvis du har slått på [tofaktorinnlogging](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), ber neste skjermbilde om en kode. Skriv inn den 6-sifrede koden fra autentiseringsappen din, eller en av sikkerhetskodene dine, og klikk **Bekreft kode**. Medlemsportalen ber om koden på samme måte, på skjermbildet **Tofaktorinnlogging** med knappen **Bekreft kode** (og **Tilbake til innlogging** hvis du må starte på nytt).

Etter innlogging sendes du tilbake til siden du var på før du klikket på innlogging. Hvis du gikk direkte til en side i medlemsportalen mens du var utlogget, sendes du automatisk tilbake til den siden etter innlogging.

## Logge inn fra medlemsportalen

Medlemsportalen (`/mobile`) har sin egen påloggingsskjerm. Trykk **Logg inn** på Hjem, siden **Mer**, eller en annen skjerm som krever en konto, skriv inn e-postadressen og passordet ditt (øyeikonet viser eller skjuler det du skrev), og trykk **Logg inn**. Derfra kan du også trykke **Send meg en kode** for å logge inn uten passord, **Glemt passord?** for å tilbakestille passordet ditt, eller **Opprett en konto** hvis du ikke har en. Google- og Microsoft-innlogging tilbys bare på nettstedets påloggingsside. Der en skjerm ber om en 6-sifret kode, sendes den automatisk så snart du skriver inn eller limer inn alle seks sifrene.

Hvis du prøver et passord, ber om en innloggingskode, eller ber om en kode for tilbakestilling av passord på en e-postadresse som ikke har en konto, sier portalen "Vi fant ingen konto med den e-postadressen. Vil du opprette en?" med en knapp **Registrer** som åpner registrering med e-postadressen din utfylt. Når du registrerer deg, sjekker portalen e-posten din så snart du forlater feltet: hvis menigheten din allerede har deg registrert, fylles navnet ditt inn, og det står "Vi fant posten din hos" din menighet -- "Fullfør registreringen for å koble kontoen din." Hvis en konto allerede finnes for e-postadressen, står det "Det finnes allerede en konto for denne e-postadressen. Logg inn i stedet."

## Logge inn med en kode sendt på e-post {#signing-in-with-an-emailed-code}

Hvis du ikke husker passordet ditt, eller bare ikke vil skrive det, kan du logge inn med en engangskode sendt til e-posten din. Dette fungerer på menighetens påloggingsside, i medlemsportalen og på påloggingssiden for B1 Admin.

1. Klikk **Send meg en kode** på påloggingsskjermen.
2. Skriv inn e-postadressen på ChurchApps-kontoen din og klikk **Send kode** (**Send kode** i medlemsportalen).
3. Sjekk e-posten din for en **6-sifret kode** og skriv den inn.
4. Klikk **Logg inn** (**Bekreft kode** i medlemsportalen). Du er logget inn.

Hvis koden ikke har kommet, kan du be om en ny med **Send kode på nytt** etter 30 sekunder. For å gå tilbake til passordet ditt, klikk **Logg inn med passord** (**Tilbake til innlogging** i medlemsportalen). Hvis du har slått på [tofaktorinnlogging](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), må du likevel deretter skrive inn koden fra autentiseringsappen din.

:::info
Koden fungerer én gang og utløper etter 10 minutter, og etter fem feilforsøk må du be om en ny. Hvis koden er feil eller utløpt, får du en melding om det. E-postkoder logger bare inn på en eksisterende konto. Hvis e-postadressen du skriver inn ikke har en konto, sendes ingen kode, og skjermen sier "Fant ingen konto med denne e-postadressen. Registrer deg for å fortsette." (i medlemsportalen får du meldingen **Registrer** som beskrevet ovenfor). [Opprett en konto](./index.md) først, eller sjekk adressen du skrev inn. Hvis ingen kode kommer for en adresse som har en konto, sjekk spam-mappen din.
:::

## Forbli innlogget

Du forblir innlogget på samme nettleser eller installerte app til du logger ut, selv om du ikke besøker den på lenge -- økten din holdes i opptil omtrent 30 dager uten aktivitet. Når du logger inn én gang, forblir du også innlogget når du flytter mellom menighetens nettsted og medlemsportalen (`/mobile`), så du trenger ikke logge inn på nytt på hvert sted.

## Gå til medlemsportalen

Når du er logget inn, kan du åpne medlemsportalen ved å klikke på **navnet** ditt øverst til høyre på siden og velge **Medlemsportal** fra menyen. Medlemsportalen er der alle dine personlige kirkeverktøy ligger, inkludert [Hjem-oversikten](./navigating.md), [Meg-siden](./me-page.md), [grupper](../groups/index.md), [gaver](../giving/index.md) og mer.

## Brukermenyen din

Etter innlogging vises navnet ditt som en brikke øverst til høyre. Klikk på den for å åpne en meny med følgende valg:

- **Medlemsportal** -- Gå til din personlige oversikt i medlemsportalen.
- **Rediger profil** -- Åpner to valg til: **Rediger konto** (innloggings-e-posten din, passord og tofaktorinnstillinger, i B1 Admin) og **Rediger menighetsprofil** (profilen din i medlemsportalens [katalog](../community/member-directory.md)).
- **Logg ut** -- Logg av kontoen din.

## Administratortilgang

Hvis du er en kirkeadministrator med riktige tillatelser, vil du også se et alternativ **Administratorportal** i brukermenyen din. Når du klikker på det, går du til B1 Admin, der du kan administrere menighetens innstillinger, personer, grupper og innhold.

## Glemt passord

Hvis du ikke husker passordet ditt:

1. Klikk **Glemt passord** på påloggingssiden (i medlemsportalen, trykk **Glemt passord?**).
2. Skriv inn e-postadressen knyttet til ChurchApps-kontoen din og klikk **Tilbakestill** (**Send kode** i medlemsportalen).
3. Sjekk e-posten din for en melding med en **6-sifret bekreftelseskode**. Koden er gyldig i 15 minutter.
4. Skriv inn koden og klikk **Bekreft kode**. Hvis den ikke har kommet, kan du trykke **Send kode på nytt** etter 30 sekunder.
5. Velg et nytt passord (minst 8 tegn), skriv det inn en gang til for å bekrefte, og klikk **Logg inn** (**Lagre og logg inn** i medlemsportalen). Du er logget inn med det nye passordet ditt.

:::tip
Hvis e-postadressen ikke har en konto, sendes ingen kode, og skjermen sier det i stedet. Hvis koden ikke kommer innen et par minutter, sjekk spam-mappen din. Etter fem feil forsøk låses koden -- be om en ny fra siden Glemt passord hvis det skjer.
:::

## Logge ut

For å logge ut, klikk på **navnet** ditt øverst til høyre og velg **Logg ut**. Du blir logget av og sendt tilbake til det offentlige nettstedet.
