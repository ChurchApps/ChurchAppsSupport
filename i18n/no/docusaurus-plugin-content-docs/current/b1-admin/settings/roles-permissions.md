---
title: "Roller og tillatelser"
description: "Sett opp roller i B1 Admin for å styre hva ansatte og frivillige kan se og endre, fra gaver og oppmøte til personer og grupper."
---

# Roller og tillatelser

<div class="article-intro">

Roller lar deg styre hva ulike brukere har tilgang til i ChurchApps-kontoen din. Du kan lage egendefinerte roller for ansatte, frivillige og andre i teamet, hver med sitt eget tilgangsnivå, for å holde dataene dine trygge.

</div>

## Opplæringsvideo

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tilgang som Domain Admin, eller en rolle med tillatelse til å administrere roller
- Ha en liste over teammedlemmer og hvilke områder de trenger tilgang til
- Gå gjennom de tilgjengelige tillatelseskategoriene nedenfor for å planlegge rollene dine

</div>

## Åpne roller

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre) og utvider **Settings**.
2. Klikk på **Roles**.
3. Siden Roles viser alle rollene som er definert for menigheten din. Kolonnen **Members** viser hvor mange brukere som er i hver rolle, og raden **(Everyone)** viser **All users**.

Sidene for roller krever tillatelsen **View Roles and Users**. For å endre noe kreves **Edit Roles and Users** (begge finnes i seksjonen **People and Groups**). Noen med **View Roles and Users**, men uten **Edit Church Settings**, ser fortsatt **Settings** i Hurtigmenyen, men den åpnes rett til denne siden for roller. Knappen **Add role** og raden **(Everyone)** vises bare for personer som kan redigere roller, og lenken **Edit** på en rolles rad krever også tillatelse til å se personer.

## Opprette en rolle

Klikk på **Add role** øverst på siden Roles. Menyen tilbyr:

- **Add Custom Role** -- Åpner et skjema **Edit Role** over listen. Skriv inn et **Role Name** og klikk **Save**. Den nye rollen starter uten tillatelser.
- **Add "Accounting" Role**, **Add "Church Staff" Role**, **Add "Content Admin" Role** og **Add "Lessons Admin" Role** -- Ferdiglagde roller med et fornuftig sett tillatelser allerede avkrysset. B1 ber deg bekrefte, og oppretter deretter rollen. Du kan endre tillatelsene etterpå, som for enhver annen rolle.

## Gi nytt navn til eller slette en rolle

Hold musepekeren over en rolles rad og klikk på **Edit**. I skjemaet **Edit Role** endrer du **Role Name** og klikker **Save**, eller klikker **Delete** og bekrefter for å fjerne rollen. Rollen **Domain Admins** kan ikke slettes.

## Forstå en rolles side

Klikk på en rolles navn for å åpne siden. Den har to paneler:

- **Members** (venstre) -- Personene i rollen, med navn og e-post.
- **Edit Permissions** (høyre) -- Tillatelsene du kan gi til rollen.

Raden **(Everyone)** åpner en side for tillatelser som gjelder for alle brukere i menigheten din. Den har ingen medlemsliste.

## Legge til brukere i en rolle {#adding-users-to-a-role}

1. Åpne rollen og klikk **Add** i panelet **Members**. Et skjema **Add To** for den rollen åpnes.
2. Skriv inn et navn eller en e-post i søkeboksen og klikk søkeknappen.
3. Klikk på add-knappen ved siden av personen. De legges til i rollen med en gang, og B1 tilbyr å sende dem en invitasjons-e-post slik at de kan logge inn.
4. Hvis personen ikke er i menigheten din ennå, klikker du på **Create New User** under søkeresultatene, skriver inn **First Name**, **Last Name** og **Email**, og klikker **Save**.

For å endre et medlems navn eller e-post, klikk på redigeringsikonet på raden deres.

## Fjerne brukere fra en rolle

1. Åpne rollen som inneholder brukeren du vil fjerne.
2. Finn personen i listen **Members**.
3. Klikk på slettikonet på raden deres og bekreft.

Menigheten din må alltid ha minst én Domain Admin, så det siste medlemmet i **Domain Admins** kan ikke fjernes. B1 viser "At least one Domain Admin is required. Add another Domain Admin before removing this one." Den eneste Domain Admin kan heller ikke forlate menigheten eller slette sin egen konto før noen andre er lagt til i **Domain Admins**.

## Konfigurere tillatelser {#configuring-permissions}

Hver rolle kan gis tilgang til bestemte områder i B1 Admin. I panelet **Edit Permissions** er tillatelsene gruppert i seksjoner du kan utvide, for eksempel **Attendance**, **Content**, **Donations**, **Forms and Plans**, **Lessons**, **Messaging**, **People and Groups** og **Tasks**. Skriv i boksen **Filter permissions** for å vise bare tillatelsene som samsvarer.

Kryss av eller av en tillatelse for å gi eller fjerne den for rollen. Hver endring lagres med en gang. Det finnes ingen knapp Save. Merk at **Edit Church Settings**, som åpner siden Settings, finnes i seksjonen **Content**. Hver seksjonsoverskrift viser hvor mange av tillatelsene sine rollen har, for eksempel **2 of 5**, og tallet oppdateres etter hvert som du krysser av og av.

### Tillatelser for gaver

Seksjonen **Donations** har disse tillatelsene:

- **View Donation Summaries** -- se seksjonen Donations, inkludert sidene Summary, Batches, Funds, Campaigns og Giving Statements.
- **View Donations** -- se enkeltgaver, for eksempel gavene i en batch, og siden [Failed Gifts](../donations/failed-gifts.md).
- **Edit Donations** -- full kontroll: legge til, redigere og slette gaver og batcher, [lukke og gjenåpne batcher](../donations/batches.md#closing-and-reopening-a-batch), prøve mislykkede gaver på nytt og kjøre [Import Missing Gifts](../donations/stripe-import.md).
- **Enter Donations** -- legge til batcher, åpne dem, og legge inn, redigere eller slette gaver, men bare i batcher som fortsatt er åpne. Personer med bare denne tillatelsen ser ikke lukkede batcher, kan ikke slette batcher, lukke eller gjenåpne dem, skrive ut eller eksportere batchlisten, eller endre gaver som kom inn via nettbasert giving.
- **Edit Settings** -- administrere innstillingene for gaver.

Noen med **Enter Donations**, men uten **View Donation Summaries**, ser bare siden **Batches** under **Donations**, med de åpne batchene. **Enter Donations** alene er nok for et telleteam til å åpne en batch og se gavene de har registrert. La **View Donations** være av, slik at de ikke ser lukkede batcher eller noens givinghistorikk. Se [Who Can Change a Batch](../donations/batches.md#who-can-change-a-batch) for detaljer, og [Who Can See What](../donations/index.md#who-can-see-what) for alle sidene under Donations.

### Tillatelser for innhold

Seksjonen **Content** dekker nettsiden, preken, kalendere og påmeldinger:

- **Edit Content** -- redigere nettsider, blokker og utseende, kalendere og arrangementer, navigasjonen i medlemsportalen og push-varsler. De fleste kalendere og nettsider krever denne tillatelsen.
- **Edit Services** -- administrere tider og innstillinger for direktesendinger under Sermons. Dette er en annen tillatelse enn **Edit Services** i seksjonen **Attendance**, som styrer oppsettet av oppmøte (campus, gudstjenester og gudstjenestetider). Sjekk seksjonsoverskriften når du gir den.
- **View Registrations** og **Edit Registrations** -- lese deltakerlisten for et arrangements påmeldinger, eller også registrere betalinger, refusjoner og avbestillinger. Se [Managing Registrations](../calendars/managing-registrations.md).
- **Resolve Calendar Conflicts & Approvals** -- godkjenne eller avvise forespørsler om rom, ressurser og arrangementer på siden [Approvals](../calendars/approvals.md).
- **Edit Church Settings** -- åpner siden Settings, inkludert campus, [tilpasningspakker](./customizations.md) (egendefinerte felt) og [Batches](./batches.md).

### Hvor tillatelsene for hvert område er forklart

Flere deler av dette nettstedet viser nøyaktig hvilke knapper hver tillatelse låser opp:

- [The Group Page -- Who Can Do What](../groups/group-page.md#who-can-do-what)
- [Form Access & Permissions](../forms/form-access.md)
- [Attendance -- Who Sees What](../attendance/index.md#who-sees-what)
- [Donations -- Who Can See What](../donations/index.md#who-can-see-what)
- [Ministries, Teams, and Plan Types](../serving/ministries-and-teams.md) for Serving, og nivåene for visning, redigering og administrasjon på [Workflows](../serving/workflows.md)

### Bare personnavn {#people-names-only}

Seksjonen **People and Groups** inkluderer **View People Names Only**. Bruk den for frivillige som må slå opp personer etter navn -- for eksempel for å velge noen i en søkeboks -- uten tilgang til hele katalogen. Med bare denne tillatelsen kan en person:

- Søke etter personer etter navn og se listen over nylig lagte personer, men bare se hver persons navn, bilde og medlemsstatus
- Ikke søke etter e-post, se kontaktopplysninger eller åpne katalogen **People**

Kombiner **View People Names Only** med **View Attendance** eller **Edit Attendance** for frivillige som registrerer oppmøte i klasser. **People** i menyen deres åpner da **Groups**, der de kan åpne listen **All groups** og se hver klasses medlemsnavn og økter. Med **Edit Attendance** kan de også [registrere oppmøte](../attendance/recording-attendance.md) og legge til besøkende ved å søke etter navn. Navn er ikke lenker til personposter, og konfidensielle grupper forblir skjult med mindre den frivillige er medlem.

B1 Admin skjuler lenker og knapper som krever tillatelser en rolle ikke har. For eksempel er listen **All groups** bare tilgjengelig for personer som kan redigere grupper, se gruppemedlemmer eller se personer, eller som har **View People Names Only** sammen med **View Attendance** eller **Edit Attendance** (andre sendes tilbake til Dashboard). Oppsett av oppmøte vises bare med **Edit Services**. Knappen **Email** for en gruppe vises bare for personer med **Edit Group Members** (tillatelsen som trengs for å sende gruppe-e-post), og utskrift av en gruppeliste krever **View Group Members** eller at du leder gruppen. Å slette en kalenderhendelse krever **Edit Content** (eller å trekke tilbake din egen ventende forespørsel).

### Kontoer for innsjekkingskiosk {#check-in-kiosk-accounts}

Kontoen som logger inn på en [B1 Checkin](../../b1-checkin/getting-started/logging-in.md)-kiosk, trenger tillatelsen **Checkin** i seksjonen **Attendance** (eller **Edit Attendance**). Med bare **Checkin** kan kiosken slå opp familier etter navn eller telefon, sjekke dem inn og ut, og vise hvem som kan hente et barn, uten tilgang til katalogen People.

Checkin gis ikke lenger gjennom raden **(Everyone)**. Å være i en rolle med andre tillatelser gir ikke noen rett til å drive kiosken. Legg til **Checkin** i en rolle som "Check-In Volunteers", og legg kioskkontoene i den.

Ansatte som fører tilsyn med innsjekking fra [Live Check-in](../attendance/live-check-in.md) trenger **View People** pluss **View Attendance** eller **Edit Attendance**; tilkalling av foreldre, flytting av rom, retting av innsjekkingstyper og nødvarslingen krever **Edit Attendance**. Registrering og administrasjon av innsjekkingsstasjoner på fanen **Stations** krever **Edit Church Settings**.

:::warning
**Domain Admins** har full tilgang til alle områder i ChurchApps-kontoen din. Tillatelsene deres kan ikke endres eller begrenses. Bruk denne rollen bare for dine mest betrodde administratorer.
:::

:::tip
Lag spesifikke roller som "Treasurer" med bare tilgang til **Donations**, "Counting Team" med bare **Enter Donations**, eller "Check-In Volunteer" med bare tilgang til **Attendance**. Dette følger prinsippet om minst mulig tilgang og holder dataene dine trygge. Se [Data Security](./data-security.md) for mer om hvordan ChurchApps beskytter informasjonen din.
:::
