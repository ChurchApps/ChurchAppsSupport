---
title: "Kampanjer og løfter"
description: "Opprett innsamlingskampanjer i B1 Admin, registrer løfter fra medlemmer, og følg fremdriften mot et mål sammenlignet med faktiske gaver til hvert fond."
---

# Kampanjer og løfter

<div class="article-intro">

Kampanjer lar deg gjennomføre en innsamling mot et bestemt mål – et byggefond, en misjonsreise, et spesielt prosjekt – og følge løfter fra medlemmer sammen med faktiske gaver, slik at du ser fremdriften i sanntid.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp dine [gavefond](./funds.md) – hver kampanje er knyttet til et fond
- Du trenger tillatelsen **View Donation Summaries** for å se kampanjer, og **Edit Donations** for å legge til eller endre kampanjer og løfter

</div>

## Åpne kampanjer {#opening-campaigns}

I B1 Admin åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Donations** og klikker **Campaigns**. Du ser en tabell over alle kampanjer med fond, datoer, målbeløp, totalt lovet og totalt gitt så langt. En oppsummeringslinje over tabellen viser antall kampanjer og de samlede lovede og gitte beløpene.

## Opprette en kampanje {#creating-a-campaign}

1. Klikk **Add Campaign** øverst på siden.
2. Fyll inn detaljene for kampanjen:
   - **Name** *(påkrevd)* – visningsnavnet for kampanjen (for eksempel «Byggefond 2026»).
   - **Fund** *(påkrevd)* – gavefondet kampanjen er knyttet til.
   - **Goal Amount** *(valgfritt)* – målbeløpet for kampanjen. Uten mål vises ingen fremdriftslinje for kampanjen.
   - **Start Date** *(påkrevd, starter på dagens dato)* og **End Date** *(valgfritt)* – innsamlingsperioden. Uten sluttdato vises kampanjen som **Ongoing**.
   - **Description** – en kort beskrivelse av kampanjen.
   - **Show progress on giving page** – vis kampanjen på B1.church-giving-siden din med hvor mye som er gitt (og målet, hvis det finnes) og hvor mye som er lovet.
   - **Allow donors to pledge** – legger til knappen **Make a Pledge** på kampanjen på giving-siden for innloggede medlemmer. Et medlem skriver inn et **Pledge Amount** og kan komme tilbake senere for å **Update Pledge**; løftet vises deretter her, likt et løfte du har registrert selv, og giving-siden viser dem «You pledged ... · ... given» med statusen sin.
3. Klikk **Save**. Hvis navn, fond eller startdato mangler, sier skjemaet hvilket felt som må fylles ut.

## Følge fremdriften {#tracking-progress}

Hver kampanjerad viser:

- **Goal** – målbeløpet ditt
- **Pledged** – det samlede beløpet medlemmer har lovet å gi
- **Given** – det samlede beløpet som faktisk er gitt til kampanjens fond i kampanjeperioden: fullførte gaver (ikke refunderte, mislykkede eller ventende) datert fra **Start Date** til og med **End Date**, eller fra startdatoen og fremover for en kampanje uten slutt. Gaver til fondet før kampanjen startet, telles ikke, slik at du kan kjøre en ny kampanje på et eksisterende fond
- **Progress** – en linje og en prosentandel (maks 100 %) som viser hvor langt du har kommet mot målet

Klikk på navnet til en kampanje for å åpne detaljvisningen. Den viser prosentandelen av målet som er nådd, og lister opp hvert enkelt løfte med giverens lovede og gitte beløp og en status:

- **Not Started** — lovet, men ingenting er gitt ennå
- **In Progress** — noe er gitt, men mindre enn løftet
- **Fulfilled** — gitt nøyaktig det lovede beløpet
- **Beyond Pledged** — gitt mer enn løftet
- **Non-Pledged** — ga til fondet i kampanjeperioden uten å love noe (en anonym gave vises som **Anonymous**)

Hvis noen har flere løfter til samme kampanje, vises de én gang med løftene lagt sammen. Givere listes etter etternavn, deretter fornavn; klikk på en kolonneoverskrift for å sortere etter den kolonnen i stedet. Klikk **Export** øverst i detaljvisningen for å laste ned listen over løfter som CSV, med kolonnene giver, lovet, gitt og status.

## Legge til løfter {#adding-pledges}

Løfter er forpliktelser fra medlemmer om å gi til en kampanje. Slik registrerer du et løfte:

1. Åpne en kampanje.
2. Klikk **Add Pledge** øverst på siden.
3. Søk etter **personen** som gir løftet, og legg vedkommende til.
4. Skriv inn **Pledge Amount**. Beløpet må være større enn null.
5. Klikk **Save**.

Løfter vises i kampanjens detaljer og bidrar til totalbeløpet **Pledged** i kampanjelisten. For å endre et løftebeløp klikker du **Edit** på raden; for å fjerne et løfte klikker du **Edit** og deretter **Delete**.

:::tip
Løfter er atskilt fra faktiske gaver. Et løfte registrerer en forpliktelse; en gave registrerer den faktiske givingen. Begge vises på kampanjen, slik at du ser hvor godt løftene blir innfridd.
:::

## Løfter på giveroppgaver

Kampanjeaktiviteten til en giver skrives ut på [giveroppgaven](giving-statements.md#whats-on-a-statement) deres. Når en giver har et løfte, eller ga til fondet til en kampanje i kampanjeperioden, får oppgaven en tabell **Pledge Progress** som lister hver **Campaign** med beløpet **Pledged**, beløpet **Given** og **Status** fra listen ovenfor. Dette vises på **Print All**, på den enkelte oppgaven fra en personregistrering, og på oppgavene medlemmene skriver ut selv. Givere uten kampanjeaktivitet får ingen slik tabell.

- [Giveroppgaver](./giving-statements.md) — der fremdrift for løfter skrives ut for hver giver

## Redigere eller slette en kampanje {#editing-or-deleting-a-campaign}

Klikk **Edit** på en hvilken som helst kampanjerad (eller **Edit Campaign** øverst i kampanjens detaljvisning) for å oppdatere detaljene. I redigeringsskjemaet klikker du **Delete** for å fjerne kampanjen og løftene permanent; du kommer tilbake til kampanjelisten. Å slette en kampanje sletter ikke gaver som er registrert på fondet.

## Relaterte artikler {#related-articles}

- [Registrere gaver](./recording-donations.md) – registrer de faktiske gavene som innfrir løftene
- [Fond](./funds.md) – sett opp fondet som kampanjen skal knyttes til
- [Gaverapporter](./donation-reports.md) – rapportering av gaver per fond
