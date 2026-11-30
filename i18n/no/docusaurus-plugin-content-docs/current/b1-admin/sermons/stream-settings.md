---
title: "Innstillinger for direktesending"
description: "Velg fanene for innhold som vises ved siden av direktesendingen i B1 Admin: de innebygde fanene Chat og Bønn, samt eksterne URL-faner, med ikoner, rekkefølge og sletting."
---

# Innstillinger for direktesending

<div class="article-intro">

Siden for innstillinger for direktesending styrer **fanene for innhold** som vises ved siden av videoen på menighetens side for direktesending. Bruk den til å slå på de innebygde fanene **Chat** og **Bønn**, og til å legge til faner for **ekstern URL** som viser seerne til en menighetsbrosjyre, preknotater, en giveside eller en annen lenke. Fanene vises for seerne i den rekkefølgen du angir her.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Rediger gudstjenester** i delen **Innhold** i rollen din. Se [Roller og tillatelser](../settings/roles-permissions.md) hvis du ikke har tilgang.
- Ha nettadressene klare for alle lenkene du vil vise ved siden av strømmen.

</div>

## Åpne innstillinger for direktesending

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Preken** og klikker på **Innstillinger**. Du kan også gå direkte til **/sermons/settings**.
2. Siden har tittelen **Innstillinger for direktesending** («Velg fanene som vises ved siden av direktesendingen») og inneholder én boks, **Innholdsfaner**, som viser fanene i den rekkefølgen seerne ser dem. Hver rad viser fanens ikon og **Fanetekst**. Navnet på en fane av typen ekstern URL er en lenke som åpner adressen i en ny nettleserfane, slik at du kan kontrollere den.
3. Hold musepekeren over en rad for å vise knappene **Flytt opp**, **Flytt ned** og **Rediger**.

Hvis du ikke har lagt til noen faner ennå, er listen tom, og strømmesiden viser bare videoen og gudstjenestetidene.

## Fanetyper

Hver fane har en **Lenketype**:

- **Ekstern URL** -- Åpner en nettadresse du skriver inn. Dialogen forklarer at «Ekstern URL åpnes i en ny fane», slik at seerne kan se på lenken uten å miste strømmen. Dette er standard for en ny fane.
- **Chat** -- Den innebygde livechatten. Chatten åpnes og lukkes rundt hver gudstjeneste etter innstillingene **Aktiver chat - minutter før** og **Aktiver chat - minutter etter** på gudstjenesten i [Tidspunkt for direktesending](./live-streaming.md#configuring-chat-and-video-settings). Verter med tillatelsen **Vertschat** får også en privat fane **Vertschat**; se [Legge til verter for strømmingen](./live-streaming.md#adding-streaming-hosts).
- **Bønn** -- Den innebygde funksjonen for bønneforespørsler.

Faner for Chat og Bønn trenger ingen URL. Eventuell adresse du skriver inn for dem, blir fjernet når du lagrer.

## Legge til en fane

1. I boksen **Innholdsfaner** klikker du på **Legg til**. Dialogen **Opprett ny fane** åpnes («Konfigurer innstillinger for fanen i strømmesidepanelet»).
2. Under **Fanevisning** skriver du inn teksten seerne skal se i **Fanetekst** (for eksempel «Brosjyre» eller «Chat»). Klikk i boksen **Ikon** for å åpne ikonvelgeren og velg et ikon. En ny fane starter med lenkeikonet.
3. Under **Lenkekonfigurasjon** velger du **Lenketype**: **Ekstern URL**, **Chat** eller **Bønn**.
4. For en fane av typen **Ekstern URL** skriver du inn hele adressen (for eksempel `https://example.com`) i boksen **Ekstern URL** som vises.
5. Klikk på **Lagre fane**. Knappen viser **Lagrer ...** mens fanen lagres. Deretter lukkes dialogen, og den nye fanen vises nederst i listen.

Hvis du lar **Fanetekst** stå tom, viser dialogen «Skriv inn gyldig tekst». En fane av typen ekstern URL uten adresse viser «Skriv inn en gyldig URL». Klikk på **Avbryt** (eller lukkeknappen i hjørnet) for å lukke uten å lagre.

:::tip
Gi hver fane en kort og tydelig tekst. På smale skjermer er det begrenset plass i strømmesidepanelet, så ett eller to ord («Notater», «Gi», «Chat») fungerer best.
:::

## Redigere en fane

1. Hold musepekeren over fanen og klikk på **Rediger** (blyanten). Dialogen **Rediger fane** åpnes med fanens nåværende innstillinger.
2. Endre **Fanetekst**, **Ikon**, **Lenketype** eller **Ekstern URL** etter behov.
3. Klikk på **Lagre fane**.

## Endre rekkefølgen på fanene

Fanene vises for seerne i den rekkefølgen de står i listen. Hold musepekeren over en fane og klikk på **Flytt opp** eller **Flytt ned** for å endre plassen. Den nye rekkefølgen lagres med én gang; det finnes ingen egen lagre-knapp. Den første fanen har ingen pil for **Flytt opp**, og den siste fanen har ingen pil for **Flytt ned**.

## Slette en fane

1. Hold musepekeren over fanen og klikk på **Rediger**.
2. Klikk på **Slett** nederst til venstre i dialogen. Vinduet **Slett fane** spør: «Er du sikker på at du vil slette denne fanen? Denne handlingen kan ikke angres.»
3. Klikk på **Slett** for å bekrefte (knappen viser **Sletter ...** mens det jobbes), eller på **Avbryt** for å beholde fanen.

:::info
Når du sletter en fane for Chat eller Bønn, fjernes den bare fra sidepanelet. Chatloggen og innstillingene for chat på gudstjenestene endres ikke. Du kan legge til fanen igjen når som helst.
:::

## Kontrollere resultatet

Åpne **Tidspunkt for direktesending** og klikk på **Vis din strøm** for å åpne den offentlige strømmesiden din (`https://yourchurch.b1.church/stream`) i en ny nettleserfane. Fanene dine vises ved siden av spilleren i den rekkefølgen du har valgt. Skjermbildet **Strøm** i medlemsappen viser de samme fanene under spilleren. Se [Direktesending (medlemmer)](../../b1-church/content/live-streaming.md) for hva seerne ser.

## Relaterte artikler

- [Direktesending](./live-streaming.md) -- Planlegg gudstjenester og angi tidspunkt for chat og tidlig start
- [Administrere prekener](./managing-sermons.md) -- Legg til prekenene og de permanente direkte-URL-ene gudstjenestene dine spiller av
- [Utseende](../website/appearance.md) -- Fargene og logoen strømmesiden din bruker
- [Roller og tillatelser](../settings/roles-permissions.md) -- Gi tillatelsene **Rediger gudstjenester** og **Vertschat**
