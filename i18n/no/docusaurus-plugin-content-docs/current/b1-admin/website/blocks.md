---
title: "Gjenbrukbare blokker"
description: "Lag gjenbrukbare blokker for nettstedet i B1 Admin, for eksempel en oppfordring til handling eller en kontaktlinje, og plasser dem på mange sider og oppdater alle kopiene i ett redigeringssteg."
---

# Gjenbrukbare blokker

<div class="article-intro">

Blokker er deler av nettstedinnhold du lager én gang og gjenbruker på så mange sider du vil -- et banner med oppfordring til handling, en kontaktlinje eller et panel med gudstjenestetider. Når du redigerer en blokk, viser hver side som bruker den endringen.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelse til å redigere innhold på nettstedet
- Blokkeditoren er den samme fullskjermseditoren som brukes for sider, så en datamaskin eller et nettbrett er enklest, selv om den også fungerer på telefon

</div>

## Åpne blokker {#opening-blocks}

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre) og utvider **Nettside**.
2. Klikk på **Blokker**. Siden **Gjenbrukbare blokker** lister opp hver blokk med **navn** og **type**.

Hvis menigheten din har mer enn ett nettsted, bruker du nettstedvelgeren øverst på siden for å se blokkene for hvert nettsted. Bunnteksten på nettstedet ditt er også en blokk, men den redigeres fra **Bunntekst** i [Utseende](./appearance.md) i stedet for å vises her.

## Legge til en blokk {#adding-a-block}

1. Klikk på **Legg til blokk**.
2. Skriv inn et **navn** teamet ditt kjenner igjen.
3. Velg **blokktypen**:
   - **Element(er)** -- ett eller flere elementer (tekst, bilder, knapper og så videre) som du slipper inne i en seksjon på en side.
   - **Seksjon(er)** -- en eller flere hele seksjoner som du slipper inn på en side, mellom de andre seksjonene.
4. Klikk på **Lagre**. Blokken vises i listen.

## Bygge innholdet i en blokk {#building-a-blocks-content}

1. Klikk på navnet til blokken, eller **Rediger** på raden. Blokken åpnes i [sideeditoren](./page-editor.md) med en etikett **Block** og blokkens navn i verktøylinjen, og innholdsområdet er merket **Block Preview**.
2. Legg til og stil innhold på samme måte som du ville gjort på en side:
   - For en blokk av typen **Seksjon(er)** legger du til én eller flere seksjoner (fra en mal eller tomme) og fyller dem ut.
   - For en blokk av typen **Element(er)** finnes det ingen seksjoner å legge til. Klikk på **Add Content** og slipp elementene rett inn i området **Block Preview**; blokkens egen layout kommer fra seksjonen den plasseres i på hver side.
3. Klikk på **Avslutt** i verktøylinjen for å gå tilbake til listen over blokker. Endringer i en blokk går live på hver side som bruker blokken, så snart de er lagret; blokker har ingen egen utkast- og publiseringsflyt.

## Bruke en blokk på en side {#using-a-block-on-a-page}

1. Åpne en side i [sideeditoren](./page-editor.md) og klikk på **Legg til innhold**.
2. Velg fanen **Blokker** i panelet **Legg til elementer**. (Fanen vises først når du har minst én blokk.)
3. Dra blokken inn på siden: en elementblokk (widget-ikonet, beskrevet som **Reusable element block**) inn i en seksjon, eller en seksjonsblokk (ikonet med stablede rader, **Reusable section**) mellom seksjoner.

Siden viser blokkens gjeldende innhold. For å endre det redigerer du selve blokken fra siden **Blokker**; hver side som bruker den, oppdateres. Når du velger en plassert blokk på en side, vises bare en nedtrekksliste **Block** i innstillingene, for å bytte ut blokken med en annen.

Du kan også gjøre en eksisterende seksjon om til en blokk: åpne innstillingene for seksjonen og klikk på **Convert To** (se [Seksjonsstiler](./page-editor.md#section-styles)). Dette kopierer seksjonen til en ny seksjonsblokk og lar originalen bli stående på siden. Elementblokker kan også vises av elementet **Stream** når du ikke sender direkte – sett **Offline Content** til **Block**.

## Bunnteksten din er en blokk {#your-site-footer-is-a-block}

Bunnteksten nederst på hver side av typen **Header & Footer** er en spesiell blokk som ikke vises i listen over blokker. Åpne den fra **Site Footer** under [Utseende](./appearance.md#site-footer), eller fra menyen **More** (⋮) i editoren med **Edit site footer** mens du redigerer en hvilken som helst side. Første gang du åpner den, oppretter B1 en tom blokk med navnet **Site Footer** for deg; helt til du legger til seksjoner i den, viser nettstedet en standardbunntekst med logoen din for mørk bakgrunn, menighetens navn og adresse.

## Gi nytt navn til eller slette en blokk {#renaming-or-deleting-a-block}

1. Klikk på **Gi nytt navn** på blokkens rad.
2. Endre **navnet** eller **blokktypen** og klikk på **Lagre**, eller klikk på **Slett** og bekreft for å fjerne blokken permanent.

:::warning
Sider som bruker en slettet blokk, viser ikke lenger innholdet til blokken. Kontroller sidene dine før du sletter en blokk som er i bruk.
:::

## Relaterte artikler {#related-articles}

- [Bruke sideeditoren](./page-editor.md) -- Legg til seksjoner og elementer på sider og blokker
- [Administrere sider](./managing-pages.md) -- Opprett og organiser sidene på nettstedet ditt
- [Utseende](./appearance.md) -- Rediger bunnteksten og stilene for hele nettstedet
