---
title: "Logge inn på B1.church og medlemsportalen"
sidebar_label: "Logge inn"
description: "Logg inn på B1.church-medlemsportalen med passord, single sign-on eller en kode på e-post, bruk tofaktorkoder, tilbakestill et glemt passord, og logg ut."
---

# Logge inn

<div class="article-intro">

Når du logger inn på B1.church, får du tilgang til medlemsportalen der du kan se det som kommer for deg, administrere grupper, gi gaver på nett og bruke alle verktøyene menigheten har satt opp. Denne artikkelen forklarer hvordan du logger inn (med passord, single sign-on eller en kode på e-post), navigerer i brukermenyen din og logger ut.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="Y5dVC9D6cLs" title="Logge inn og installere B1.church-appen" next="Oppdatere profilen og varslene dine" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en ChurchApps-konto. Se [Kom i gang](./index.md) for å opprette en.
- Du trenger menighetens B1.church-adresse (for eksempel `https://yourchurchname.b1.church`).

</div>

## Slik logger du inn {#how-to-log-in}

1. Gå til menighetens B1.church-adresse (for eksempel `https://yourchurchname.b1.church`).
2. Klikk på knappen **Logg inn** øverst til høyre i topptekstfeltet. Hvis menigheten din ikke har slått på knappen **Logg inn** for nettstedet sitt, går du i stedet til `https://yourchurchname.b1.church/login`.
3. Skriv inn **e-postadressen** og **passordet** ditt, eller klikk på **Fortsett med Google** eller **Fortsett med Microsoft** når single sign-on tilbys. Hvis du heller vil slippe passordet, klikker du på **Send meg en kode** i stedet (se [Logge inn med en kode på e-post](#signing-in-with-an-emailed-code)).
4. Klikk på **Logg inn**.

Hvis du har slått på [tofaktorinnlogging](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), spør neste skjerm etter en kode. Skriv inn den 6-sifrede koden fra autentiseringsappen din, eller en av reservekodene dine, og klikk på **Bekreft kode**. Medlemsportalen ber om koden på samme måte, på en skjerm kalt **Tofaktorinnlogging** med en knapp **Bekreft kode** (og **Tilbake til innlogging** hvis du må begynne på nytt).

Etter innlogging sendes du tilbake til siden du var på før du klikket på innlogging. Hvis du gikk direkte til en side i medlemsportalen mens du var logget ut, sendes du automatisk tilbake til den siden etter innlogging.

## Logge inn fra medlemsportalen {#signing-in-from-the-member-portal}

Medlemsportalen (`/mobile`) har sin egen innloggingsskjerm. Trykk på **Logg inn** på Hjem, på siden **Mer**, eller på en skjerm som krever en konto. Skriv inn e-posten og passordet ditt (øyeikonet viser eller skjuler det du skrev), og trykk på **Logg inn**. Herfra kan du også trykke på **Send meg en kode** for å logge inn uten passordet ditt, **Glemt passord?** for å tilbakestille passordet, eller på **Opprett en konto** hvis du ikke har en ennå. Innlogging med Google og Microsoft tilbys bare på innloggingssiden til nettstedet. Der en skjerm ber om en 6-sifret kode, sendes den av seg selv så snart du har skrevet inn eller limt inn alle seks sifrene.

Hvis du prøver et passord på en e-post som ikke har en konto, sier portalen «We couldn't find an account with that email. Want to create one?» med en knapp **Register** som åpner registreringen med e-posten din fylt inn. Når du registrerer deg, sjekker portalen e-posten din så snart du forlater feltet: hvis menigheten din allerede har deg registrert, fylles navnet ditt inn, og det står at vi har funnet posten din hos menigheten din – «Complete registration to link your account.» Hvis det allerede finnes en konto, står det «An account already exists for this email. Please sign in instead.»

## Logge inn med en kode på e-post {#signing-in-with-an-emailed-code}

Hvis du ikke husker passordet ditt, eller bare ikke vil skrive det inn, kan du logge inn med en engangskode som sendes til e-posten din. Dette fungerer på innloggingssiden til menighetens nettsted, i medlemsportalen og på innloggingssiden for B1 Admin.

1. Klikk på **Send meg en kode** på innloggingsskjermen.
2. Skriv inn e-postadressen på ChurchApps-kontoen din og klikk på **Send kode** (**Send code** i medlemsportalen).
3. Sjekk e-posten din for en **6-sifret kode** og skriv den inn.
4. Klikk på **Logg inn** (**Verify code** i medlemsportalen). Du er nå logget inn.

Hvis koden ikke har kommet, kan du be om en ny med **Resend code** etter 30 sekunder. For å gå tilbake til passordet klikker du på **Logg inn med passord** (**Back to sign in** i medlemsportalen). Hvis du har [tofaktorinnlogging](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) slått på, må du fortsatt skrive inn koden fra autentiseringsappen etterpå.

:::info
Koden fungerer én gang og utløper etter 10 minutter, og etter fem feil forsøk må du be om en ny. Hvis koden er feil eller utløpt, får du beskjed om det. Koder på e-post logger bare inn på en eksisterende konto; hvis du ikke har en konto ennå, må du [opprette en konto](./index.md) først. Av sikkerhetshensyn sier skjermen aldri om en e-postadresse har en konto, så hvis ingen kode kommer, sjekk spam-mappen og adressen du skrev inn.
:::

## Holde deg innlogget {#staying-signed-in}

Du forblir innlogget i samme nettleser eller installerte app til du logger ut, selv om du ikke har besøkt den på en stund. Økten din holdes i opptil cirka 30 dager uten aktivitet. Når du logger inn én gang, forblir du også innlogget når du går mellom menighetens nettsted og medlemsportalen (`/mobile`), så du trenger ikke å logge inn på nytt på hvert sted.

## Få tilgang til medlemsportalen {#accessing-the-member-portal}

Når du er logget inn, får du tilgang til medlemsportalen ved å klikke på **navnet** ditt øverst til høyre på siden og velge **Medlemsportal** i menyen. Medlemsportalen er der alle de personlige verktøyene dine i menigheten ligger, inkludert [Hjem-oversikten](./navigating.md), [Me-siden](./me-page.md), [grupper](../groups/index.md), [giving](../giving/index.md) og mer.

## Brukermenyen din {#your-user-menu}

Etter innlogging vises navnet ditt som en brikke øverst til høyre. Klikk på den for å åpne en meny med følgende valg:

- **Medlemsportal** -- Gå til din personlige oversikt i medlemsportalen.
- **Rediger profil** -- Åpner to valg til: **Rediger konto** (innloggings-e-posten, passordet og tofaktorinnstillingene dine, i B1 Admin) og **Rediger menighetsprofil** (profilen din i medlemsportalens [katalog](../community/member-directory.md)).
- **Logg ut** -- Logg av kontoen din.

## Administratortilgang {#admin-access}

Hvis du er administrator i menigheten med de riktige tillatelsene, ser du også et valg for **Administrasjonsportal** i brukermenyen. Når du klikker på det, går du til B1 Admin, der du kan administrere menighetens innstillinger, personer, grupper og innhold.

## Glemt passordet ditt {#forgot-your-password}

Hvis du ikke husker passordet ditt:

1. Klikk på **Glemt passord** på innloggingssiden (i medlemsportalen trykker du på **Glemt passord?**).
2. Skriv inn e-postadressen som er knyttet til ChurchApps-kontoen din, og klikk på **Tilbakestill** (**Send kode** i medlemsportalen).
3. Sjekk e-posten din for en melding med en **6-sifret bekreftelseskode**. Koden er gyldig i 15 minutter.
4. Skriv inn koden og klikk på **Bekreft kode**. Hvis den ikke har kommet, kan du trykke på **Send koden på nytt** etter 30 sekunder.
5. Velg et nytt passord (minst 8 tegn), skriv det inn en gang til for å bekrefte, og klikk på **Logg inn** (**Lagre og logg inn** i medlemsportalen). Du er da logget inn med det nye passordet.

:::tip
Hvis koden ikke kommer innen et par minutter, sjekk spam-mappen din. Etter fem feil forsøk låses koden. Hvis det skjer, be om en ny kode fra siden Glemt passord.
:::

## Logge ut {#logging-out}

For å logge ut klikker du på **navnet** ditt øverst til høyre og velger **Logg ut**. Du blir logget av og sendt tilbake til det offentlige nettstedet.
