---
title: "Administrere profilen din"
description: "Oppdater ChurchApps-kontoen din i B1 Admin: rediger navn, e-post og passord, slå på tofaktorinnlogging, velg tema, eller slett kontoen din."
---

# Administrere profilen din

<div class="article-intro">

Profilsiden lar deg redigere de personlige kontoinnstillingene dine. Profilen din deles på tvers av alle ChurchApps-produkter, så endringer du gjør her, gjenspeiles overalt der du bruker ChurchApps.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du må være logget inn på ChurchApps-kontoen din
- Ha den nye e-postadressen eller det nye passordet klart hvis du skal oppdatere dem

</div>

## Åpne profilen din {#opening-your-profile}

Klikk på profilbildet ditt øverst til høyre i B1 Admin og velg **Rediger profil**. Profilsiden har navnet og e-posten din til venstre, og seksjonene **Koblede kontoer**, **Tofaktorinnlogging** og **Sletting av konto** til høyre. Når nettleseren din kan installere B1 Admin som app, vises en knapp **Install B1Admin** over **Koblede kontoer** (se [Installere B1 Admin som app](../introduction.md#installing-b1-admin)). Der enheten din støtter det, har seksjonen **Notifications on this device** en bryter for **Push notifications** (se [Push-varsler på denne enheten](../notifications.md#push-notifications)).

## Profilinformasjon {#profile-information}

Profilsiden viser navnet og e-postadressen din til venstre, med en knapp **Rediger** under dem. Klikk på **Rediger** for å åpne skjemaet **Rediger konto**, som inneholder de grunnleggende kontodetaljene dine:

1. **E-post**: e-postadressen din, brukt til innlogging og for å motta varsler.
2. **Fornavn** og **Etternavn**: visningsnavnet ditt i ChurchApps.
3. **Nåværende passord**, **Nytt passord** og **Bekreft passord**: fyll disse ut bare hvis du vil endre passordet ditt. La dem stå tomme for å beholde det nåværende.

For å oppdatere opplysningene dine, rediger feltene og klikk på knappen **Lagre endringer**. En melding **Endringer lagret.** bekrefter oppdateringen. Klikk på **Avbryt** (eller lenken **Tilbake til** med navnet ditt) for å gå tilbake til profilen din uten å lagre. Klikk på øyeikonet i et passordfelt for å vise eller skjule det du skrev.

## Endre e-postadressen din {#changing-your-email}

B1 kontrollerer at du eier en ny e-postadresse før du kan logge inn med den.

1. På profilsiden klikker du på **Rediger**.
2. Skriv den nye adressen i **Email** og klikk **Save Changes**. B1 sender en 6-sifret kode til den nye adressen, og feltet **Email code** vises.
3. Skriv inn koden og klikk **Save Changes** igjen.

Den gamle adressen fungerer fortsatt til du skriver inn koden. Koden gjelder i 15 minutter. Hvis den utløper, last siden på nytt og start på nytt.

## Endre passordet ditt {#changing-your-password}

1. På profilsiden klikker du på **Rediger**.
2. Skriv inn ditt **nåværende passord**.
3. Skriv inn det nye passordet i feltet **Nytt passord**.
4. Skriv det inn igjen i feltet **Bekreft passord**.
5. Klikk på **Lagre endringer**.

:::info
Passordet ditt må være minst 8 tegn langt. Sørg for at både passord- og bekreftelsesfeltet stemmer nøyaktig overens. Du må bekrefte nåværende passord for å endre det. Hvis du ikke kjenner det, bruk lenken **Glemt passord** på innloggingssiden i stedet.
:::

## Koblede kontoer {#linked-accounts}

Seksjonen **Koblede kontoer** viser de eksterne tjenestene du kan koble til ChurchApps-kontoen din. I dag er det **PraiseCharts**, som brukes til å finne sanger og laste ned akkorder og noter for [sanger](../serving/songs.md) i Tjeneste. Den viser **Koblet** eller **Ikke koblet**:

- Klikk på **Koble til** og logg inn på PraiseCharts i vinduet som åpnes, for å koble kontoen din.
- Klikk på **Registrer deg** for å opprette en PraiseCharts-konto først.
- Klikk på **Koble fra** for å koble den fra.

## Tofaktorinnlogging {#two-factor-sign-in}

Tofaktorinnlogging legger til et ekstra steg i innloggingen. Etter passordet ditt (eller innlogging med Google, Microsoft eller en e-postlenke) skriver du også inn en 6-sifret kode fra en autentiseringsapp på telefonen din, for eksempel Google Authenticator, Microsoft Authenticator, 1Password eller Authy. Det er valgfritt og er avslått som standard. Når det er slått på, gjelder det for hver ChurchApps-innlogging som bruker kontoen din: B1 Admin, kirkens B1.church-nettsted og -app, B1 Church Checkin, Lessons.church, FreePlay og resten.

### Slå det på {#turning-it-on}

1. På profilsiden finner du seksjonen **Tofaktorinnlogging** og klikker på **Slå på**.
2. Skann QR-koden med autentiseringsappen din. Hvis du ikke kan skanne den, skriv inn nøkkelen som vises under **Kan ikke skanne? Skriv inn denne nøkkelen:** i appen i stedet.
3. Skriv inn den **6-sifrede koden** som appen viser, og klikk på **Bekreft**.
4. B1 Admin viser ti **reservekoder**. Hver av dem logger deg inn én gang hvis du mister telefonen. Klikk på **Kopier** eller skriv dem ned, oppbevar dem et trygt sted, og klikk på **Jeg har lagret dem**.

:::warning
Reservekodene vises bare én gang. Hvis du mister telefonen og ikke har flere reservekoder igjen, må en serveradministrator for ChurchApps slå av tofaktorinnlogging for deg etter å ha bekreftet hvem du er.
:::

Når tofaktorinnlogging er på, står det **På** i seksjonen, og den viser hvor mange reservekoder du har igjen.

### Logge inn med en kode {#signing-in-with-a-code}

Etter at du har skrevet inn passordet ditt, ber innloggingsskjermen om en kode. Skriv inn den 6-sifrede koden fra autentiseringsappen din, eller en av reservekodene dine, og send den inn. Hver reservekode fungerer bare én gang. Hvis koden er feil, ser du «That code didn't work. Please try again.». Etter for mange feil koder settes innlogging for kontoen din på pause en stund.

Hvis du forblir innlogget på en enhet du allerede har logget inn på, blir du ikke bedt om en kode igjen. Koden vises bare når du logger inn på nytt.

### Slå det av {#turning-it-off}

1. I seksjonen **Tofaktorinnlogging** klikker du på **Slå av**.
2. Skriv inn en gjeldende kode fra autentiseringsappen din, eller en reservekode.
3. Klikk på **Bekreft**.

:::info
Tofaktorinnlogging kan ikke settes opp på demokontoer, så seksjonen er skjult der.
:::

## Temainnstillinger {#theme-preferences}

B1 Admin lar deg velge en fargetema og en lys eller mørk visningsmodus:

1. Klikk på profilbildet ditt øverst til høyre i B1 Admin for å åpne brukermenyen.
2. Under **Temainnstillinger** velger du et tema:
   - **Standard**: det nåværende utseendet i B1 Admin, med kantede paneler på en ren bakgrunn. Nye brukere ser dette temaet til de velger et annet.
   - **Klassisk**: det tidligere utseendet i B1 Admin, med en fargerik sidebanner, skyggelagte kort og en grå bakgrunn. Hvis du brukte B1 Admin på denne enheten før det nye utseendet kom, og aldri valgte et tema, forblir du på Klassisk.
   - **Egendefinert**: standardutseendet bygget opp rundt kirkens egen farge. Det bruker primærfargen for lys modus fra **Mobil > App-tema**, eller primærfargen på nettstedet ditt hvis ingen appfarge er satt. Slik samsvarer B1 Admin med medlemsappen din.
3. Under temaene velger du **Lys modus** eller **Mørk modus**.
4. Grensesnittet oppdateres med en gang for å vise valget ditt.

Valgene dine huskes på den enheten og nettleseren.

## Sletting av konto {#account-deletion}

I seksjonen **Sletting av konto** på profilsiden finner du alternativet for å slette kontoen din.

- Hvis kirken din **ikke** har satt opp en godkjenningsgruppe for katalogen, advarer seksjonen med *«Careful, these actions are permanent»*. Klikk på **Slett kontoen min** og bekreft, så fjernes kontoen din og tilknyttede data med en gang, og du blir logget ut. Dette kan ikke angres.
- Hvis kirken din **har** satt opp en godkjenningsgruppe for katalogen, sier seksjonen at kirken din gjennomgår slettingsforespørsler. Klikk på **Slett kontoen min**, og deretter på **Send forespørsel**. Forespørselen sendes til den gruppen for gjennomgang i stedet. Knappen er deaktivert mens forespørselen venter, og du får beskjed når kirken din har godkjent eller avslått den. Se [Gjennomgå forespørsler om sletting av konto](./account-deletion.md) for hva som skjer videre.

:::warning
Sletting av konto, enten den skjer umiddelbart eller er godkjent av kirken din, er permanent og kan ikke reverseres.
:::

:::info
Hvis du er den eneste **Domeneadministrator** i kirken din, sletter ikke B1 kontoen din. Den viser meldingen «You are the only Domain Admin for *church*. Make someone else a Domain Admin before deleting your account.» Legg først til en annen bruker i **Domeneadministratorer**. Se [Roller og tillatelser](../settings/roles-permissions.md) for detaljer om administrasjon av administratorroller.
:::

:::info
Redigering av profil er deaktivert i demomodus. Hvis du bruker en demokonto, kan du ikke endre profilinnstillingene dine.
:::

## Neste steg {#next-steps}

- [Administrere enheter](./devices.md): se og administrer de tilkoblede ChurchAppsPlayer- og FreePlay-skjermene dine
