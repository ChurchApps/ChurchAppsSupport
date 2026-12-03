---
title: "Tilgang til skjemaer og tillatelser"
description: "Forstå hvem som kan bygge, administrere, fylle ut og lese hvert skjema i B1 Admin: tillatelser for skjemaer på menighetsnivå, medlemmer per skjema, offentlig og begrenset tilgang, tilgjengelighetsdatoer og ledere av koblede grupper."
---

# Tilgang til skjemaer og tillatelser

<div class="article-intro">

Tilgang til skjemaer fungerer på to nivåer. Tillatelser på menighetsnivå for en rolle avgjør hvem som kan åpne siden Forms og administrere skjemaer generelt, mens hvert frittstående skjema også kan ha sine egne **Form Members** med **Admin**- eller **View Only**-tilgang til bare det skjemaet. Dessuten styrer skjemaets **Form Access** og tilgjengelighetsdatoer hvem som kan fylle det ut. Denne siden samler reglene slik at du kan gi hver person nøyaktig den tilgangen de trenger.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Tillatelser gis til roller under **Settings > Roles**. Se [Konfigurere tillatelser](../settings/roles-permissions.md#configuring-permissions).
- Tilgang per skjema settes på fanen **Form Members** for et frittstående skjema. Se [Administrere medlemmer av skjemaet](./creating-forms.md#managing-form-members).

</div>

## Tillatelser på menighetsnivå

To tillatelser i delen **Forms and Plans** for en rolle styrer skjemaer for hele menigheten:

- **Form Admin** -- Full kontroll over alle skjemaer, både People og Stand Alone: opprette, redigere innstillinger, bygge spørsmål, administrere medlemmer av skjemaet, lese og eksportere innsendinger, duplisere, arkivere, gjenopprette og slette. Skjemaadministratorer ser også alle arkiverte skjemaer, og delen **Linked forms** på [gruppens side](../groups/group-page.md#linked-forms).
- **Edit Forms** -- Full kontroll over **People**-skjemaer (de som fylles ut fra en persons post), og muligheten til å legge til nye skjemaer. For frittstående skjemaer ser personer med **Edit Forms** bare og administrerer de skjemaene de er lagt til i som [medlem av skjemaet](#per-form-members); andre frittstående skjemaer vises ikke i listen deres.

For å kunne åpne siden Forms i det hele tatt, må en person ha en av disse to tillatelsene. Den som ikke har noen av dem, ser en tillatelsesmelding i stedet for listen, selv om vedkommende er medlem av et skjema.

:::tip
Når du legger til en ansatt eller frivillig som medlem av et skjema, gi også rollen deres **Edit Forms**, slik at de kan nå siden Forms og finne skjemaet. Uten den kan de bare åpne skjemaet via den direkte lenken.
:::

## Medlemmer per skjema {#per-form-members}

Frittstående skjemaer har en fane **Form Members** der du gir enkeltpersoner tilgang til det ene skjemaet. Hvert medlem har en av to roller:

- **Admin** -- Kan gjøre alt en Form Admin kan gjøre på dette skjemaet: redigere innstillingene (**Edit Form**), legge til og endre rekkefølgen på spørsmål, administrere medlemmene, lese, eksportere og skrive ut innsendinger, og duplisere eller arkivere det.
- **View Only** -- Kan lese, eksportere og skrive ut skjemaets innsendinger på fanen **Form Submissions**, og ingenting annet. Nye medlemmer starter som **View Only**.

Hvert medlem har også en bryter for **Email Notification**. Når den er på, får personen en e-post hver gang skjemaet sendes inn, noe som er nyttig for et besøkskort eller et skjema for bønneforespørsler.

Skjemaer av typen People har ingen fane **Form Members**; tilgang til dem kommer bare fra tillatelsene på menighetsnivå over.

## Hva hver person ser {#what-each-person-sees}

Et skjemas side viser opptil tre faner, avhengig av hvordan du fikk tilgangen din:

| Fane eller handling | Form Admin | Edit Forms (People-skjemaer) | Medlem av skjemaet: Admin | Medlem av skjemaet: View Only |
|---------------|------------|---------------------------|--------------------|------------------------|
| Fanen **Questions** | Ja | Ja | Ja | Nei |
| Fanen **Form Members** (bare Stand Alone) | Ja | -- | Ja | Nei |
| Fanen **Form Submissions** | Ja | Nei (les en persons svar fra vedkommendes post i stedet) | Ja | Ja |
| Innstillingene **Edit Form**, **Edit**, **Duplicate**, **Archive**, **Restore** | Ja | Ja | Ja | Nei |
| **Print** et tomt skjema og vise **QR Code** | Ja | Ja | Ja | Ja |

Når bare én fane er tilgjengelig, skjules fanelinjen, og den fanen vises alene. Se [Skjemasiden](./index.md#the-forms-page) for listehandlingene og [Administrere innsendinger](./managing-submissions.md) for fanen med innsendinger.

:::info
Den som har **Edit Forms**, men ikke **Form Admin**, får ingen fane **Form Submissions** på People-skjemaer. De leser hver persons svar fra delen **Forms** på vedkommendes post i stedet. Se [Arbeide med skjemaer](../people/adding-people.md#working-with-forms).
:::

## Ledere av en koblet gruppe

Når et frittstående skjema er [koblet til en gruppe](./creating-forms.md#linking-a-form-to-a-group), kan gruppens ledere lese og skrive ut innsendingene på gruppens side i B1.church, uten å være medlemmer av skjemaet eller ha noen skjematillatelse. I B1 Admin ser de skjemaet i gruppens seksjon **Linked forms**, men de kan ikke åpne det eller endre det med mindre de også har en av tillatelsene over. Ledere får aldri redigere et koblet skjema; for å la en leder administrere selve skjemaet, legger du dem til som medlem av skjemaet med rollen **Admin**.

## Hvem som kan fylle ut et skjema {#who-can-fill-in-a-form}

Hvilke personer som kan sende inn et skjema, er et eget spørsmål fra hvem som administrerer det:

- **People-skjemaer** fylles ut fra en persons post i B1 Admin av ansatte. De har ingen offentlig lenke.
- **Frittstående skjemaer** har en offentlig nettadresse. Innstillingen **Form Access** avgjør hvem som kan åpne den:
  - **Public** -- Alle med lenken, enten de er innlogget eller ikke. Personer som betaler på et offentlig skjema uten å logge inn, må bestå sjekken **I'm not a robot**.
  - **Restricted** -- Personen må først logge inn på menighetens B1.church-nettsted. Innloggede medlemmer av menigheten din kan sende inn; det samme kan alle som har tilgang til å administrere skjemaet.
- **Set Form Availability Timeframe** -- Med **Yes** og en **Availability Start Date** og **Availability End Date** godtar skjemaet bare innsendinger mellom disse datoene (sluttdatoen teller hele dagen). Utenfor dem er det stengt: den offentlige siden tar ikke imot innsendinger, og gruppesiden viser skjemaet som **Closed**. Personer som kan administrere skjemaet, kan fortsatt sende det inn mens det er stengt, for eksempel for å registrere en sen papirpåmelding. Arkiverte skjemaer forsvinner fra gruppesidene.
- Skjemaer som er innbygd på nettstedet ditt med elementet **Form**, følger de samme regler for tilgang og tilgjengelighet som den offentlige nettadressen.

Se [Konfigurere skjemaegenskaper](./creating-forms.md#configuring-form-properties) for hvor disse innstillingene ligger.

## Relaterte artikler

- [Opprette skjemaer](./creating-forms.md) -- bygg skjemaer, koble dem til grupper og administrer medlemmer av skjemaet
- [Administrere innsendinger](./managing-submissions.md) -- les, eksporter og tilordne svar på nytt
- [Roller og tillatelser](../settings/roles-permissions.md) -- gi **Form Admin** og **Edit Forms** til roller
