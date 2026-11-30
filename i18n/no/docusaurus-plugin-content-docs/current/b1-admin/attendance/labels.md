---
title: "Etikettdesigner for innsjekking"
description: "Tilpass malene for navnelapper og hentelapper som skrives ut ved innsjekking i B1 Admin, inkludert felter, plassering og betingelser for bursdag eller merknader."
---

# Etikettdesigner for innsjekking

<div class="article-intro">

Etikettdesigneren lar deg lage og tilpasse malene for navnelapper og hentelapper som skrives ut når familier sjekker inn barna sine. Du kan styre nøyaktig hvilken informasjon som vises på hver etikett, hvor den er plassert og hvordan den ser ut.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp [oppmøte](./setup.md) og konfigurer minst ett gudstjenestetidspunkt med innsjekking slått på
- Sett opp [innsjekking](./check-in.md) slik at etikettene skrives ut
- Du trenger tillatelsen **Edit Attendance**

</div>

## Åpne etikettdesigneren {#opening-the-label-designer}

Åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) i B1 Admin (søkefeltet øverst til venstre), utvid **Mobile** og klikk **Labels**. Du kan også klikke **B1 CheckIn** og deretter **Design Labels** på kortet **Check-in Labels**.

Siden **Check-in Labels** viser de lagrede malene dine med **Name**, **Type** (**Nametag** eller **Pickup Slip**) og **Size**. Hvis du ikke har laget noen ennå, står det **No label templates**, og B1 Checkin skriver ut sin innebygde navnelapp og hentelapp.

## Etikettyper {#label-types}

- **Nametag** – skrives ut og festes på barnet. Inneholder vanligvis barnets navn, klasserom/samling og en sikkerhetskode.
- **Pickup Slip** – gis til forelderen eller foresatte. Inneholder vanligvis sikkerhetskoden og en liste over barna de har sjekket inn.

Begge startmalene er tilpasset standard termoetiketter på 3,5 × 1,1 tommer (Brother DK-1201).

## Lage en etikettmal {#creating-a-label-template}

1. Klikk **Add label** og velg et utgangspunkt: **Nametag 3.5" x 1.1"**, **Pickup Slip 3.5" x 1.1"** eller **Blank**.
2. Malen åpnes i etikettredigeringsprogrammet, med en forhåndsvisning av etiketten fylt ut med eksempeldata.

### Etikettredigeringsprogrammet {#label-editor}

Øverst i redigeringsprogrammet kan du angi:

- **Name** – navnet på malen (kun for din egen referanse; påkrevd)
- **Type** – Nametag eller Pickup Slip
- **Width (in)** / **Height (in)** – etikettstørrelse i tommer

### Legge til blokker {#adding-blocks}

En etikett er bygget opp av blokker – enkeltstående innholdselementer plassert på etiketten. Klikk på en knapp i panelet **Add Block** for å legge til en:

- **Fields** – henter inn en verdi når etiketten skrives ut. Navnelapper og hentelapper tilbyr ulike felt (se [Felt for navnelapper og hentelapper](#nametag-and-pickup-slip-fields) nedenfor).
- **Text** – fast tekst du skriver inn (til overskrifter, etiketter eller instruksjoner)
- **Barcode** – en strekkode av typen Code 128 eller Code 39 for et felt, for eksempel sikkerhetskoden
- **QR Code** – en QR-kode for et felt
- **Box** – et rektangel med valgfri fyllfarge og kantlinje

### Felt for navnelapper og hentelapper {#nametag-and-pickup-slip-fields}

Navnelapper tilbyr disse feltene:

| Felt | Det som skrives ut |
|-------|-------------|
| **Display Name**, **First Name**, **Last Name**, **Nickname** | Personens navn fra posten deres |
| **Nametag Notes** | **Name Tag Notes** på personens post, for eksempel allergier |
| **Birthday This Week** | `true` når personens bursdag faller innenfor 3 dager før eller etter innsjekkingsdatoen (nyttig i en betingelse) |
| **Age** | Personens alder i hele år. Barn under 2 år skrives ut i måneder i stedet, for eksempel `18 mo`. Tomt når det ikke finnes en fødselsdato. |
| **Grade** | Klassetrinnet på personens post, for eksempel `PreK` eller `3` |
| **Birth Date** | Personens fødselsdato, i datoformatet til kioskens nettbrett |
| **Check-in Type** | **Member**, **Guest** eller **Volunteer**, slik det ble valgt på husstandskjermen på kiosken |
| **Checked In By Name** | Navnet på voksenpersonen som sjekket familien inn ved kiosken |
| **Checked In By Phone** | Telefonnummeret til den voksne (mobil, deretter hjemme, deretter jobb) |
| **Sessions** | Gudstjenestetidspunktene og rommene personen sjekket inn til |
| **Security Code**, **Date**, **Church Name** | Sikkerhetskoden for henting, dagens dato og menighetens navn |

Hentelapper tilbyr **Children**, **Children & Allergies**, **Security Code**, **Date** og **Church Name**.

Den innebygde navnelappen som skrives ut når du ikke har noen maler, inneholder ikke Age, Grade, Birth Date, Check-in Type eller Checked In By. Hvis du vil skrive ut dem, legger du dem til i en egen mal.

**Checked In By** er personen hvis navn eller telefonnummer familien søkte etter på kiosken, men bare når personen tydelig er voksen: ikke merket **Child** i husstanden, og enten 18 år eller eldre etter fødselsdato, eller **Head** eller **Spouse** i husstanden når det ikke finnes en fødselsdato. Hvis det ble søkt etter et barns navn, eller hvis ingenting viser at personen er voksen, skrives disse to feltene ut tomme. Legg til en **Condition** med **Is not blank**, slik at en tom linje «Checked in by» ikke skrives ut.

:::tip
Bruk **Check-in Type** for at frivilligbrikker skal se annerledes ut. For eksempel kan du legge til en boks eller et tekstfelt med «VOLUNTEER» med betingelsen **Check-in Type** **Equals** **Volunteer**, eller vise en blokk med «Welcome!» bare for gjester.
:::

### Plassere og style blokker {#positioning-and-styling-blocks}

Dra en blokk på etiketten for å flytte den, eller klikk på den og bruk panelet **Properties**. **X**, **Y**, **W** og **H** er prosenter av etiketten (0–100). Avhengig av blokken kan du også angi:

- **Font Size** – tekststørrelse, i forhold til etikettens høyde
- **Bold** og **Italic**
- **Align** – Left, Center eller Right
- **Symbology** og **Value** – for strekkoder og QR-koder
- **Fill** og **Border** – for bokser
- **Condition** – **Always** viser blokken. Velg et felt for å vise blokken bare når feltet **Is not blank**, **Is blank**, **Equals** eller **Does not equal** en verdi. For eksempel: vis merknader for navnelappen bare når de er fylt ut, eller vis en bursdagsgrafikk bare når **Birthday This Week** er lik `true`. Når betingelsens felt er **Check-in Type**, er **Value** en liste med **Member**, **Guest** og **Volunteer** i stedet for en tekstboks, og den passer uansett hvilket språk kiosken bruker.

Klikk **Remove Block** for å slette den valgte blokken.

### Lagre {#saving}

Klikk **Save** for å lagre malen, eller **Cancel** for å forkaste endringene dine. B1 Checkin bruker den oppdaterte malen neste gang den laster innstillingene sine.

## Velge standardmalen {#choosing-the-default-template}

Hvis du har mer enn én mal av samme type, klikker du **Set Default** på malen som B1 Checkin skal skrive ut. Den får et merke **Default**, og andre maler av samme type slutter å være standard. Hvis ingen mal av en type er merket som standard, bruker kiosken den første.

## Slette en mal {#deleting-a-template}

Klikk **Delete** på malens rad og bekreft. Hvis du sletter alle maler av en type, går B1 Checkin tilbake til sin innebygde etikett for den typen.

:::tip
Skriv ut en testetikett etter at du har redigert en mal, for å bekrefte at layouten ser riktig ut før neste gudstjeneste.
:::

## Relaterte artikler {#related-articles}

- [Oppmøteoppsett](./setup.md) – konfigurer gudstjenester og grupper for innsjekking
- [Innsjekking](./check-in.md) – sett opp kioskappen B1 Checkin
- [Komme i gang med B1 Checkin](../../b1-checkin/getting-started/index.md) – kioskappen Checkin
