---
title: "Egendefinerte personfelt"
description: "API-referanse for egendefinerte personfelt i B1: definer felt, les og skriv hver persons verdier, og filtrer personer og lagrede lister etter dem."
---

# Egendefinerte personfelt

<div class="article-intro">

Menigheter legger til egne felt på personposter i B1 Admin, for eksempel en utløpsdato for bakgrunnssjekk, en t-skjortestørrelse eller en klassestatus (se [Egendefinerte felt](../../b1-admin/settings/custom-fields.md)). API-et eksponerer dem som to ressurser: et **felt** er definisjonen (et navn og en type), og en **feltverdi** er det én person har lagret for ett felt. Hver verdi lagres som en streng, uansett feltets type.

</div>

:::info
Siden november 2026 definerer menigheter egne felt i B1 Admin med [tilpasningspakker](../../b1-admin/settings/customizations.md), og felt kan tilhøre grupper, fond, gaver og andre poster i tillegg til personer. Personressursene på denne siden fungerer fortsatt: de leser og skriver de samme personfeltene. For andre objekttyper, og for en pakkes egne felt, bruk [endepunktene for egendefinerte felt og verdier for egendefinerte felt](./endpoints/membership.md#custom-fields). Et felt som en pakke eier, kan bare endres gjennom pakken, så å endre eller slette det her krever tillatelsen **Edit Church Settings**, og sletting arkiverer det i stedet.
:::

<div class="prereqs">
<h4>Før du begynner</h4>

- Send en JWT eller en [API-nøkkel](./api-keys.md) i headeren `Authorization: Bearer` på hver forespørsel
- Å lese felt og verdier krever tillatelsen `People.View`
- Å opprette, endre eller slette felt og skrive verdier krever `People.Edit`

</div>

## Tillatelser og omfang

Begge ressursene ligger i Membership-modulen og sjekker de samme personrettighetene som resten av en persons post.

| Handling | Tillatelse | Omfang på en API-nøkkel eller OAuth-token |
|---|---|---|
| Liste felt, lese verdier | `People.View` | `people:read` (også inkludert i `people:write`) |
| Opprette, oppdatere eller slette et felt; sette eller tømme verdier | `People.Edit` | `people:write` |

Et [omfang](./api-keys.md#scopes) avgrenser bare en legitimasjon. Personen bak nøkkelen eller tokenet må også ha tillatelsen.

En forespørsel uten tillatelsen besvares med **401** og et tomt JSON-objekt (`{}`). Alt er begrenset til menigheten legitimasjonen tilhører. En `churchId` som sendes i en forespørselsbody, ignoreres.

## Felt

| Metode og sti | Formål |
|---|---|
| `GET /membership/personfields` | Lister menighetens felt, sortert etter `sort` og deretter `name` |
| `POST /membership/personfields` | Oppretter (uten `id`) eller oppdaterer (med `id`) ett eller flere felt. Body er en matrise |
| `DELETE /membership/personfields/:id` | Sletter et felt og alle verdier som er lagret for det |

Et felt har disse egenskapene:

| Egenskap | Type | Merknader |
|---|---|---|
| `id` | streng | Tildelt av API-et når feltet opprettes. Send den for å oppdatere et felt |
| `churchId` | streng | Settes alltid fra legitimasjonen |
| `name` | streng | Etiketten ansatte ser i B1 Admin. Opptil 100 tegn |
| `fieldType` | streng | En av de seks [feltypene](#field-types) |
| `choices` | streng | Bare for `Multiple Choice`. En JSON-**streng** med en matrise av `{ "value": "...", "text": "..." }`-objekter. Utelates fra svaret når feltet ikke har noen |
| `sort` | tall | Valgfritt heltall som brukes til å sortere listen |

Opprett to felt:

```http
POST /membership/personfields
Authorization: Bearer <token>
Content-Type: application/json

[
  { "name": "Background check expires", "fieldType": "Date" },
  {
    "name": "Shirt size",
    "fieldType": "Multiple Choice",
    "choices": "[{\"value\":\"S\",\"text\":\"Small\"},{\"value\":\"M\",\"text\":\"Medium\"}]"
  }
]
```

Svaret er de lagrede feltene, i den rekkefølgen du sendte dem, hver med sin `id`:

```json
[
  { "id": "a1B2c3D4e5F", "churchId": "AbC123XyZ90", "name": "Background check expires", "fieldType": "Date" },
  {
    "id": "g6H7i8J9k0L",
    "churchId": "AbC123XyZ90",
    "name": "Shirt size",
    "fieldType": "Multiple Choice",
    "choices": "[{\"value\":\"S\",\"text\":\"Small\"},{\"value\":\"M\",\"text\":\"Medium\"}]"
  }
]
```

Ting å vite når du lagrer felt:

- **Ingenting valideres.** API-et lagrer `name`, `fieldType` og `choices` slik de er sendt. Det sjekker ikke at `fieldType` er en av de seks typene, eller at `choices` er gyldig JSON, så kontroller begge før du sender.
- **Send hele feltet ved oppdatering.** Å utelate `choices` i en oppdatering tømmer den.
- **Å endre `fieldType` konverterer ikke lagrede verdier.** Verdier som allerede er lagret beholder strengen de hadde.

`DELETE /membership/personfields/:id` fjerner feltets verdier først og deretter feltet, og returnerer `{}`. Det finnes ingen angring.

## Feltyper {#field-types}

`fieldType` er et av navnene B1 Admin tilbyr når et felt opprettes. API-et sjekker ikke en verdi mot feltets type. Formatene nedenfor er dem B1 Admin skriver, og dem profil-, søke- og listeskjermene forventer, så skriv det samme.

| `fieldType` | Lagret `value` | Eksempel |
|---|---|---|
| `Textbox` | Teksten som skrevet | `"Blue"` |
| `Whole Number` | Tallet som streng | `"3"` |
| `Decimal` | Tallet som streng | `"12.5"` |
| `Date` | Datoen som `YYYY-MM-DD` | `"2027-03-31"` |
| `Yes/No` | `True` eller `False`, med stor forbokstav | `"True"` |
| `Multiple Choice` | `value` til valget som er gjort, ikke `text` | `"M"` |

- B1 Admin viser en `Yes/No`-verdi `True` som Yes og `False` som No, og viser ingenting for andre strenger.
- B1 Admin viser en `Multiple Choice`-verdi som `text` til det valget som passer, eller den rå verdien når ingen valg passer.
- En verdi kan holde opptil 4 000 tegn.

## Feltverdier {#field-values}

| Metode og sti | Formål |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | Hver verdi som er lagret for én person |
| `GET /membership/personfieldvalues/field/:fieldId` | Ett felts verdi for hver person som har en |
| `POST /membership/personfieldvalues` | Setter eller tømmer verdier. Body er en matrise av `{ personId, fieldId, value }` |

En verdi har en `id`, `churchId`, `personId`, `fieldId` og `value`. Det finnes høyst én verdi per person per felt, og en person som aldri har fått et felt utfylt, har ingen rad for det. Behandle en manglende verdi som tom.

Sett én verdi og tøm en annen for samme person:

```http
POST /membership/personfieldvalues
Authorization: Bearer <token>
Content-Type: application/json

[
  { "personId": "Pq7Rs2Tu4Vw", "fieldId": "a1B2c3D4e5F", "value": "2027-03-31" },
  { "personId": "Pq7Rs2Tu4Vw", "fieldId": "g6H7i8J9k0L", "value": "" }
]
```

```json
[
  { "id": "m1N2o3P4q5R", "churchId": "AbC123XyZ90", "personId": "Pq7Rs2Tu4Vw", "fieldId": "a1B2c3D4e5F", "value": "2027-03-31" }
]
```

- **Verdier matches på person og felt.** Du sender aldri en verdis `id`. Å poste en verdi for en person og et felt som allerede har en, erstatter den.
- **En tom verdi sletter raden.** Send `""` eller `null`, eller utelat `value`, for å tømme et felt. Det finnes ingen `DELETE`-rute for verdier.
- **Svaret er personens fulle sett med verdier.** For hver person som nevnes i forespørselen, returnerer API-et alle verdiene de nå har, også for felt du ikke sendte.
- **Id-er sjekkes ikke.** API-et bekrefter ikke at `personId` og `fieldId` finnes før det lagrer en verdi.

## Filtrere personer og lagrede lister {#filtering-people-and-saved-lists}

Egendefinerte felt kan filtrere personer på to steder. Begge sammenligner mot den lagrede strengen, så bruk formatene under [Feltyper](#field-types).

**Personsøk.** `POST /membership/people/advancedSearch` tar en matrise av betingelser (se [Membership-endepunkter](./endpoints/membership.md#people)). En betingelse der `field` er `personField_` etterfulgt av et felts id, filtrerer på det feltet:

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

Betingelser for egendefinerte felt kombineres med AND, sammen med eventuelle standardbetingelser i samme forespørsel. En betingelse som nevner et felt som ikke finnes, gir ingen treff.

**Lagrede lister.** En [lagret liste](../../b1-admin/people/lists.md) lagrer filteret sitt som et `rules`-tre på `/membership/lists`. En betingelse for egendefinert felt i det treet bruker `field`-leverandøren og legger feltets id i `entityId`:

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

Post `{ "rules": ... }` til `/membership/lists/preview` (krever `People.View`) for å få de matchende personene uten å lagre en liste.

Operatorene avhenger av feltets type:

| `fieldType` | Operatorer |
|---|---|
| `Whole Number`, `Decimal` | `equals`, `greaterThan`, `greaterThanEqual`, `lessThan`, `lessThanEqual`. Begge sider leses som tall |
| `Date` | `equals` (samme kalenderdag), `greaterThan` (etter), `lessThan` (før) |
| `Textbox`, `Yes/No`, `Multiple Choice` | `equals`, `contains`, `startsWith`, `endsWith`, uten hensyn til store og små bokstaver. `contains` er standard |

Bare lagrede verdier sammenlignes, så en person uten verdi for feltet matcher aldri, uansett operator. Et tall eller en dato som ikke kan leses, matcher heller ikke.

## Handlinger for Set Field

To automatiseringer kan skrive et egendefinert felt uten å kalle endepunktene over: handlingen **Set Field** på et arbeidsflyttrinn (se [Sette et felt](../../b1-admin/serving/workflows.md#setting-a-field)) og handlingen `setField` på en lagret liste, som kjøres for hver person den nattlige oppdateringen legger til i listen. Begge angir målet sitt i en egenskap `field`. Et egendefinert felt adresseres som `personField_` etterfulgt av feltets id, samme form som personsøket bruker:

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **Verdien lagres slik den er gitt.** Den følger de samme reglene som `POST /membership/personfieldvalues`: den sjekkes ikke mot feltets type, og en tom verdi tømmer det personen hadde.
- **En ukjent felt-id avvises.** Hvis menigheten ikke har et felt med den id-en (for eksempel fordi feltet ble slettet), skrives ingenting. En arbeidsflyt logger den mislykkede handlingen i kortets historikk og går videre til trinnets gjenværende handlinger. En oppdatering av en liste logger feilen og fortsetter med resten av oppdateringen.
- **En arbeidsflythandling kan også inneholde `fieldLabel`.** B1 Admin lagrer feltets navn der, og kortets historikk viser det i stedet for nøkkelen `personField_`.
- Et `field` uten prefikset nevner i stedet et av de innebygde personfeltene.

## Relaterte sider

- [Egendefinerte felt](../../b1-admin/settings/custom-fields.md) -- Hvordan menighetens ansatte definerer felt og fyller dem inn fra B1 Admin
- [API-nøkler](./api-keys.md) -- Opprette en nøkkel og velge omfangene
- [Membership-endepunkter](./endpoints/membership.md) -- Personendepunktene disse feltene hører til
