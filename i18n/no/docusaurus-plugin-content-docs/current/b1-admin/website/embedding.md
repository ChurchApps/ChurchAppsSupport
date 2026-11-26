---
title: "Innbygge B1 på ditt eget nettsted"
description: "Vis gaveskjemaet, et frittstående skjema eller en kalender din inne i et nettsted du er vert for et annet sted, ved å føre opp nettstedet og lime inn en innbyggingskode."
---

# Innbygge B1 på ditt eget nettsted

<div class="article-intro">

Hvis menigheten din har hovedsiden sin et annet sted enn i B1, kan du likevel vise tre B1-sider inne i den: gaveskjemaet, et hvilket som helst frittstående skjema og en hvilken som helst kalender. Besøkende kan gi, fylle ut skjemaet eller bla i arrangementene dine uten å forlate nettstedet ditt. Du oppgir for B1 hvilket nettsted som er ditt, kopierer en kort kodesnutt og limer den inn på en side.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Nettstedet ditt må lastes over `https`, og du trenger en måte å lime inn HTML på. De fleste nettstedbyggere har en HTML-, kode- eller innbyggingsblokk til dette.
- Du trenger tillatelsen **Edit Content** for å åpne skjermen Website Pages og kalendersidene, og tillatelsen **Edit Church Settings** for å lagre listen over nettsteder. Se [Roller og tillatelser](../settings/roles-permissions.md).
- Sett opp [nettbasert giving](../donations/online-giving-setup.md) før du innbygger gaveskjemaet.

</div>

## Når du bør bruke den

Bruk en innbygging når menighetens nettsted er bygget med et annet verktøy, og du vil at gaver, et påmeldingsskjema eller kalenderen din skal vises på det som en del av siden.

- Hvis nettstedet ditt er et B1-nettsted, trenger du ikke denne siden. Legg til elementet **Donation**, **Form** eller **Calendar** i [sideredigeringsprogrammet](./page-editor.md) i stedet.
- En vanlig lenke eller QR-kode fungerer fortsatt på alle nettsteder. Se [Dele giving-lenken din](../donations/online-giving-setup.md#sharing-your-giving-link) og [Dele et skjema med en QR-kode](../forms/creating-forms.md#sharing-a-form-with-a-qr-code).

## Steg 1: Før opp nettstedet ditt

B1 lar bare nettstedene du har ført opp, vise sidene dine i en ramme. Helt til nettstedet ditt står på listen, forblir en innbygging tom der. Dette hindrer andre nettsteder i å sette gaveskjemaet ditt inn i sine egne sider.

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Website**, og klikker på **Pages**.
2. I panelet til høyre, under bryterne **Show Login** og **Disable Public Website**, finner du **Embed on your website**.
3. I **Websites allowed to embed your pages** skriver du inn adressen til nettstedet ditt, for eksempel `yourchurch.org`. Skriv hvert nettsted på en egen linje.
4. Klikk på **Save**. Merknaden *Saved. Embeds can take a minute to pick up the change.* bekrefter det.

Dette kan du skrive inn:

- **Bare domenet.** Hvis du limer inn en full adresse som `https://www.yourchurch.org/give`, beholder B1 bare `yourchurch.org`.
- **Underdomener er inkludert.** Å føre opp `yourchurch.org` dekker også `www.yourchurch.org` og alle andre adresser som ender på `.yourchurch.org`.
- **Opptil 10 nettsteder.** Ekstra oppføringer listes under *Only 10 websites can be listed. Not saved:*.
- **Bare nettsideadresser.** Alt annet, for eksempel en IP-adresse eller et navn uten punktum, listes under *Not a website address, so not saved:*.

For å slå av innbygging, tøm boksen og klikk på **Save**.

:::info
Listen tilhører hele menigheten din, ikke ett nettsted. Hvis du har [mer enn ett B1-nettsted](./managing-pages.md#multiple-websites), beholder du likevel én enkelt liste, og innbyggingskoden peker alltid til menighetens hoved-B1-adresse.
:::

## Steg 2: Kopier innbyggingskoden

Hver innbygging har sin egen kode. Åpne den fra stedet som passer til det du vil vise:

| Det du vil innbygge | Hvor du finner koden |
|---|---|
| Gaveskjemaet ditt | På skjermen **Website > Pages** klikker du på **Giving form embed code** ved siden av overskriften **Embed on your website** |
| Et skjema | Åpne skjemaet fra **Forms** og klikk på **Embed code** på venstre side av siden. Bare frittstående skjemaer som ikke er arkivert, har den |
| En kalender | Åpne kalenderen fra **Calendars** og klikk på **Embed code**, ved siden av **Import .ics** og **Print** |

Dialogen **Embed code** viser koden for det ene elementet. Klikk på **Copy** (knappen endres til **Copied**), og deretter på **Close**.

Hvis du ikke har ført opp et nettsted ennå, advarer dialogen deg: *Your website is not on the allowed list yet, so this embed will stay blank there.* Klikk på **Add your website** for å hoppe til boksen fra steg 1.

## Steg 3: Lim den inn på nettstedet ditt

I redigeringsprogrammet for nettstedet ditt legger du til en HTML- eller innbyggingsblokk der gaveskjemaet, skjemaet eller kalenderen skal vises, limer inn koden og publiserer siden.

Koden har to deler: et `<iframe>` som viser B1-siden, og et kort `<script>` som endrer størrelsen på rammen slik at den passer innholdet. Lim inn begge deler, uendret.

- Hvis nettstedbyggeren din fjerner skript, fungerer innbyggingen likevel. Rammen beholder starthøyden sin (900 piksler for giving, 800 for et skjema, 720 for en kalender) og får rullefelt når innholdet er høyere.
- Du kan ha mer enn én innbygging på samme side.

### Forhåndsutfylle gaveskjemaet

Gaveskjemaet godtar de samme alternativene som en [givelenke](../donations/online-giving-setup.md#links-with-a-preset-fund-and-amount). Legg dem til på slutten av adressen i kodens `src`:

`https://yoursubdomain.b1.church/embed/donate?fundId=FUND_ID&amount=25&recurring=1`

`fundId` velger fondet, `amount` fyller inn beløpet, og `recurring=1` åpner skjemaet på en gjentagende gave. Bruk en av dem eller alle tre.

## Hva hver innbygging viser

Hver innbygging bruker menighetens farger og skrifttyper på en hvit bakgrunn, uten resten av B1-nettstedet rundt seg: ingen topptekst, bunntekst, banner eller analyse. Innbygde sider indekseres ikke av søkemotorer.

Besøkende behandles alltid som gjester. En innbygging logger aldri noen inn og viser aldri et medlems egne opplysninger, selv for noen som er innlogget på B1-nettstedet ditt i samme nettleser. En lenke som fører ut av innbyggingen, åpnes i en ny fane, slik at nettstedet ditt forblir på skjermen.

- **Gaveskjema** -- Gaveskjemaet for gjester, det samme som en besøkende som ikke er innlogget ser på `/donate`. Lagrede betalingsmetoder og givehistorikk forblir på B1-nettstedet ditt.
- **Skjema** -- Skjemaets navn, topptekstbilde, beskrivelse og spørsmål, etterfulgt av takkemeldingen når det er sendt inn. [Tilgjengelighetsdatoer](../forms/form-access.md) gjelder fortsatt. Innbygg **Public**-skjemaer: et **Restricted**-skjema viser en innloggingslenke i stedet for spørsmålene, og den lenken åpner B1-nettstedet ditt i en ny fane.
- **Kalender** -- Kalenderen og arrangementene. Når du klikker på et arrangement, åpnes detaljene i en dialog inne i rammen.

## Hvis det offentlige nettstedet ditt er deaktivert {#if-your-public-website-is-disabled}

Menigheter som slår på [Disable Public Website](./managing-pages.md#what-disabling-the-public-website-does), kan fortsatt innbygge. Når minst ett nettsted står på listen din, vises innbyggingene for gaveskjemaet, skjemaet og kalenderen til besøkende som ikke er innlogget. Helt til da sendes de til innloggingsskjermen, som alle andre skjulte sider, og innbyggingen forblir tom.

## Feilsøking

- **Rammen er tom.** Nettstedet ditt står ikke på listen, eller du la det til for mindre enn ett minutt siden. Sjekk stavemåten i **Websites allowed to embed your pages** mot adressen i nettleserens adresselinje, vent et minutt og last siden på nytt. Kontroller også at siden din lastes over `https`.
- **Rammen er tom bare i nettstedbyggeren.** Noen byggere viser innlimet HTML i en egen ramme, servert fra et annet domene enn nettstedet ditt. Hvis innbyggingen fungerer på den publiserte siden, men ikke i byggeren, eller ikke i det hele tatt, kan du prøve å føre opp domenet byggeren serverer rammen fra, i tillegg til listen din.
- **Rammen endrer ikke størrelse, eller den har sitt eget rullefelt.** Nettstedbyggeren din fjernet skriptet, så rammen beholder starthøyden. Bruk en blokk som tillater skript, eller endre tallet for `height` i koden slik at det passer siden din.
- **Rammen er tom, og det offentlige nettstedet ditt er deaktivert.** Før opp minst ett nettsted. Se [Hvis det offentlige nettstedet ditt er deaktivert](#if-your-public-website-is-disabled).
- **Et skjema viser en innloggingslenke.** Skjemaet er **Restricted**. Endre **Form Access** til **Public** i skjemaets innstillinger for å la besøkende fylle det ut fra innbyggingen.
- **Det finnes ingen lenke til Embed code på et skjema.** Bare frittstående skjemaer har en, og arkiverte skjemaer har ikke.

## Relaterte artikler

- [Administrere sider](./managing-pages.md) -- skjermen Website Pages, inkludert bryteren **Disable Public Website**
- [Oppsett av nettbasert giving](../donations/online-giving-setup.md) -- givelenker, forhåndsvalgte fond og gjentagende gaver
- [Opprette skjemaer](../forms/creating-forms.md) -- bygge frittstående skjemaer og dele dem
- [Kuratert kalender](../calendars/curated-calendar.md) -- andre måter å dele en kalender på
