---
title: "Godkjenne profilendringer"
description: "Gjennomgå og godkjenn forespørsler om endringer i medlemsprofiler i B1 Admin, og sett opp godkjenningsgruppen for katalogen som mottar dem."
---

# Godkjenne profilendringer

<div class="article-intro">

Når kirken din krever godkjenning fra administrator for oppdateringer av profiler, sender medlemmene endringene sine gjennom B1-appen, og forespørslene vises som oppgaver i B1 Admin. Denne veiledningen forklarer hvordan du gjennomgår og godkjenner dem.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du må være medlem av gruppen som er utpekt som **godkjenningsgruppe for katalogen** under **Mobil &rarr; Medlemsportal**
- Hvis ingen godkjenningsgruppe er satt opp, blir profilendringer brukt med en gang uten gjennomgang, og foreldre kan ikke sende endringer for barna sine fra appen

</div>

## Hvor du finner ventende forespørsler {#where-to-find-pending-requests}

Når et medlem sender inn en profilendring, vises den som en oppgave tildelt godkjenningsgruppen din. Du finner den på to steder:

**Fra dashbordet (hjemmesiden din):**
1. Logg inn i B1 Admin. Dashbordet lastes automatisk.
2. I seksjonen **Mine oppgaver** klikker du på **Alle oppgaver**. (Mine oppgaver lister bare åpne oppgaver som er tildelt deg personlig.)
3. Klikk på fanen **Tildelt mine grupper**. Ventende forespørsler om profilendringer vises der.

**Fra Tjeneste &rarr; Mitt arbeid:**
1. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), og utvid **Tjeneste**.
2. Klikk på **Mitt arbeid**.
3. Klikk på fanen **Tildelt mine grupper** under Oppgaver.

## Varsel når en forespørsel kommer {#request-notification}

Når et medlem sender en endring i profilen, får hvert medlem i Directory Approval Group (unntatt personen som sendte den) et B1-varsel og en e-post med en gang, med mindre [varslingsinnstillingene](../../b1-church/getting-started/notification-preferences.md) deres slår av e-posten. Begge sier «A profile change request is waiting for your review.», og lenken **View Details** i e-posten åpner oppgaven i B1 Admin.

De som gjennomgår forespørselen får ett varsel hver gang medlemmet lagrer, selv om lagringen inneholder flere endringer. Hvis medlemmet allerede har en åpen endringsforespørsel om seg selv som venter på gjennomgang, sendes ingen nytt varsel; den nye forespørselen vises likevel i oppgavelisten.

## Gjennomgå og godkjenne en forespørsel {#reviewing-and-approving-a-request}

1. Klikk på profilendringsoppgaven for å åpne den. Den har tittelen *Profile changes for* etterfulgt av personens navn.
2. Under **Forespurte endringer** ser du hvert felt medlemmet vil oppdatere, sammen med den nye verdien de har sendt inn. Hvis noen andre enn personen som endres sendte forespørselen, står det en linje over listen: **Submitted by** *forespørsler* **for** *person* (for eksempel «Submitted by Jane Smith for Emma Smith»).
3. Gå gjennom endringene.
4. Klikk på **Bruk** for å godkjenne og lagre endringene på profilen deres.

En forespørsel om å legge til et familiemedlem viser den nye personens tittel, navn, husstandsrolle og mobiltelefon på én linje (for eksempel *Mr John Smith · Barn · 555-0100*), sammen med e-postadressen og bildet medlemmet eventuelt oppga. Når du bruker den, opprettes personen i medlemmets husstand med disse detaljene, inkludert e-post og bilde.

En forespørsel kan inneholde personens navn, bilde, fødselsdato, jubileumsdato, e-post, adresse, og hjemme-, mobil- eller jobbtelefon. Noen få typer endringer ser annerledes ut i listen:

- **New photo** viser det opplastede bildet. Når du bruker den, erstatter den personens bilde.
- **Remove photo** vises når medlemmet trykket på **Remove photo** i appen. Når du bruker den, fjernes bildet, slik at posten deres viser standardbildet.
- **Anniversary** viser den nye jubileumsdatoen. Når du bruker den, lagres datoen på personens post.
- **Menighetens egendefinerte felt** vises under sine egne navn når menigheten [lar medlemmene endre dem](../settings/custom-fields.md#showing-a-field-to-members). En liste med valg skilles med komma, og et felt for ja/nei viser *Yes* eller *No*. For å godta disse må du ha tillatelse til å redigere personer. Hvis et egendefinert felt ikke kan lagres, forteller en melding hvorfor, ingenting i forespørselen blir brukt, og oppgaven forblir åpen.

Oppgaven lukkes automatisk når endringene er brukt.

## Forespørsler fra en forelder om et barn {#requests-for-a-child}

En forelder kan be om endringer i barnets profil fra B1-appen (se [Redigere et barns profil](../../b1-church/getting-started/editing-your-profile.md#editing-a-childs-profile)). Disse forespørslene går alltid til godkjenningsgruppen for katalogen din for gjennomgang; de lagres aldri direkte. Oppgavetittelen lyder *Profile changes for* etterfulgt av barnets navn *(submitted by* forelderens navn*)*, og panelet **Requested Changes** viser **Submitted by** *forelder* **for** *barn*. Når du bruker forespørselen, oppdateres barnets post.

B1 godtar bare disse forespørslene når:

- personen som sender den er **Head** eller **Spouse** i husstanden sin (og ikke kjent for å være under 18 år),
- personen som endres er i samme husstand med rollen **Child** (og ikke kjent for å være 18 år eller eldre), og
- menigheten din har satt opp en godkjenningsgruppe for katalogen.

Foreldre kan endre et barns bilde, navn og kontaktopplysninger på denne måten, men kan ikke legge til familiemedlemmer via et barns profil. For at en forelder skal kunne redigere et barns profil, må du sørge for at husstandsrollene deres er riktig satt i [husstandspanelet](../people/adding-people.md#managing-households).

## Sette opp godkjenningsgruppen {#setting-up-the-approval-group}

Hvis kirken din vil at profilendringer skal kreve godkjenning, må en godkjenningsgruppe for katalogen settes opp først.

1. Åpne Hurtigmenyen og utvid **Mobil**.
2. Klikk på **Medlemsportal** (siden «Portalinnstillinger»).
3. Under **Godkjenningsgruppe for katalogen** velger du gruppen der medlemmene skal gjennomgå forespørsler om profilendringer.
4. Klikk på **Lagre**.

Alle medlemmer av den gruppen ser innkommende forespørsler om profilendringer under **Assigned to My Groups** på dashbordet sitt, og får varsel når en kommer (se [Varsel når en forespørsel kommer](#request-notification)).

Den samme godkjenningsgruppen for katalogen gjennomgår også **forespørsler om sletting av konto**. Se [Gjennomgå forespørsler om sletting av konto](./account-deletion.md).

:::tip
Sørg for at godkjennerne faktisk er medlemmer av den konfigurerte gruppen. Bare gruppemedlemmer ser forespørslene.
:::

## Relaterte artikler {#related-articles}

- [Administrere profilen din](./managing-profile.md): rediger dine egne kontoinnstillinger
- [Gjennomgå forespørsler om sletting av konto](./account-deletion.md): samme godkjenningsgruppe-flyt for sletting av konto
- [Redigere profilen din](../../b1-church/getting-started/editing-your-profile.md): hva medlemmer ser når de sender inn en profilendring
