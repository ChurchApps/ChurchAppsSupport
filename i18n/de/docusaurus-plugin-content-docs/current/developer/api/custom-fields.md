---
title: "Benutzerdefinierte Personenfelder"
description: "API-Referenz für benutzerdefinierte Personenfelder in B1: Felder definieren, die Werte jeder Person lesen und schreiben und Personen und gespeicherte Listen danach filtern."
---

# Benutzerdefinierte Personenfelder

<div class="article-intro">

Gemeinden fügen Personendatensätzen in B1 Admin eigene Felder hinzu, etwa ein Ablaufdatum für die Hintergrundprüfung, eine Shirtgröße oder einen Klassenstatus (siehe [Benutzerdefinierte Felder](../../b1-admin/settings/custom-fields.md)). Die API stellt sie als zwei Ressourcen bereit: Ein **Feld** ist die Definition (ein Name und ein Typ), und ein **Feldwert** ist das, was eine Person für ein Feld gespeichert hat. Jeder Wert wird als Zeichenkette gespeichert, unabhängig vom Typ des Feldes.

</div>

:::info
Seit November 2026 legen Gemeinden eigene Felder in B1 Admin mit [Anpassungspaketen](../../b1-admin/settings/customizations.md) fest, und Felder können zu Gruppen, Fonds, Spenden und anderen Datensätzen gehören, nicht nur zu Personen. Die Personen-Ressourcen auf dieser Seite funktionieren weiterhin: Sie lesen und schreiben dieselben Personenfelder. Für andere Objekttypen und für die eigenen Felder eines Pakets verwende die [Endpunkte für benutzerdefinierte Felder und Feldwerte](./endpoints/membership.md#custom-fields). Ein Feld, das ein Paket besitzt, kann nur über das Paket geändert werden. Deshalb braucht das Ändern oder Löschen hier die Berechtigung **Kircheneinstellungen bearbeiten**, und Löschen archiviert das Feld stattdessen.
:::

<div class="prereqs">
<h4>Bevor du beginnst</h4>

- Sende bei jeder Anfrage ein JWT oder einen [API-Schlüssel](./api-keys.md) im Header `Authorization: Bearer`
- Das Lesen von Feldern und Werten braucht die Berechtigung `People.View`
- Das Erstellen, Ändern oder Löschen von Feldern und das Schreiben von Werten braucht `People.Edit`

</div>

## Berechtigungen und Scopes

Beide Ressourcen liegen im Membership-Modul und prüfen dieselben Personenberechtigungen wie der übrige Personendatensatz.

| Aktion | Berechtigung | Scope bei einem API-Schlüssel oder OAuth-Token |
|---|---|---|
| Felder auflisten, Werte lesen | `People.View` | `people:read` (in `people:write` enthalten) |
| Feld erstellen, ändern oder löschen; Werte setzen oder leeren | `People.Edit` | `people:write` |

Ein [Scope](./api-keys.md#scopes) schränkt nur die Zugangsdaten ein. Die Person hinter dem Schlüssel oder Token muss die Berechtigung ebenfalls haben.

Eine Anfrage ohne die Berechtigung wird mit **401** und einem leeren JSON-Objekt (`{}`) beantwortet. Alles ist auf die Gemeinde beschränkt, zu der die Zugangsdaten gehören. Eine in einem Anfragetext gesendete `churchId` wird ignoriert.

## Felder

| Methode & Pfad | Zweck |
|---|---|
| `GET /membership/personfields` | Listet die Felder der Gemeinde, sortiert nach `sort` und dann `name` |
| `POST /membership/personfields` | Erstellt (ohne `id`) oder ändert (mit `id`) ein oder mehrere Felder. Der Body ist ein Array |
| `DELETE /membership/personfields/:id` | Löscht ein Feld und jeden dafür gespeicherten Wert |

Ein Feld hat diese Eigenschaften:

| Eigenschaft | Typ | Hinweise |
|---|---|---|
| `id` | string | Wird von der API beim Erstellen des Feldes vergeben. Sende sie, um ein Feld zu ändern |
| `churchId` | string | Wird immer aus den Zugangsdaten gesetzt |
| `name` | string | Die Bezeichnung, die Mitarbeitende in B1 Admin sehen. Bis zu 100 Zeichen |
| `fieldType` | string | Einer der sechs [Feldtypen](#field-types) |
| `choices` | string | Nur für `Multiple Choice`. Eine JSON-**Zeichenkette** mit einem Array aus `{ "value": "...", "text": "..." }`-Objekten. Fehlt in der Antwort, wenn das Feld keine hat |
| `sort` | number | Optionale ganze Zahl zur Sortierung der Liste |

Zwei Felder anlegen:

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

Die Antwort sind die gespeicherten Felder in der Reihenfolge, in der du sie gesendet hast, jeweils mit ihrer `id`:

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

Wichtig beim Speichern von Feldern:

- **Nichts wird geprüft.** Die API speichert `name`, `fieldType` und `choices`, wie sie gesendet wurden. Sie prüft nicht, ob `fieldType` einer der sechs Typen ist oder ob `choices` gültiges JSON ist; prüfe beides, bevor du sendest.
- **Bei einer Änderung das ganze Feld senden.** Lässt du `choices` bei einer Änderung weg, wird es gelöscht.
- **Eine Änderung von `fieldType` wandelt gespeicherte Werte nicht um.** Bereits gespeicherte Werte behalten die Zeichenkette, die sie hatten.

`DELETE /membership/personfields/:id` entfernt zuerst die Werte des Feldes und dann das Feld selbst und gibt `{}` zurück. Es gibt kein Rückgängig.

## Feldtypen {#field-types}

`fieldType` ist einer der Namen, die B1 Admin beim Anlegen eines Feldes anbietet. Die API prüft einen Wert nicht gegen den Typ seines Feldes. Die folgenden Formate sind diejenigen, die B1 Admin schreibt und die seine Profil-, Such- und Listenansichten erwarten; schreibe dieselben.

| `fieldType` | Gespeicherter `value` | Beispiel |
|---|---|---|
| `Textbox` | Der Text, wie eingegeben | `"Blue"` |
| `Whole Number` | Die Zahl als Zeichenkette | `"3"` |
| `Decimal` | Die Zahl als Zeichenkette | `"12.5"` |
| `Date` | Das Datum als `JJJJ-MM-TT` | `"2027-03-31"` |
| `Yes/No` | `True` oder `False`, großgeschrieben | `"True"` |
| `Multiple Choice` | Der `value` der gewählten Auswahl, nicht ihr `text` | `"M"` |

- B1 Admin zeigt einen `Yes/No`-Wert `True` als Ja und `False` als Nein; bei jeder anderen Zeichenkette zeigt es nichts.
- B1 Admin zeigt einen Wert von `Multiple Choice` als `text` der passenden Auswahl, oder den Rohwert, wenn keine Auswahl passt.
- Ein Wert kann bis zu 4.000 Zeichen enthalten.

## Feldwerte {#field-values}

| Methode & Pfad | Zweck |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | Alle gespeicherten Werte einer Person |
| `GET /membership/personfieldvalues/field/:fieldId` | Der Wert eines Feldes für jede Person, die einen hat |
| `POST /membership/personfieldvalues` | Setzt oder leert Werte. Der Body ist ein Array aus `{ personId, fieldId, value }` |

Ein Wert hat `id`, `churchId`, `personId`, `fieldId` und `value`. Es gibt höchstens einen Wert je Person und Feld, und eine Person, für die ein Feld nie ausgefüllt wurde, hat dafür keine Zeile. Behandle einen fehlenden Wert als leer.

Einen Wert setzen und einen anderen für dieselbe Person leeren:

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

- **Werte werden über Person und Feld zugeordnet.** Du sendest nie die `id` eines Wertes. Ein Wert für eine Person und ein Feld, die bereits einen haben, ersetzt ihn.
- **Ein leerer Wert löscht die Zeile.** Sende `""` oder `null` oder lass `value` weg, um ein Feld zu leeren. Es gibt keine `DELETE`-Route für Werte.
- **Die Antwort ist der vollständige Satz an Werten der Person.** Für jede Person in der Anfrage liefert die API alle Werte, die sie nun hat, auch für Felder, die du nicht gesendet hast.
- **IDs werden nicht geprüft.** Die API bestätigt nicht, dass `personId` und `fieldId` existieren, bevor sie einen Wert speichert.

## Personen und gespeicherte Listen filtern {#filtering-people-and-saved-lists}

Benutzerdefinierte Felder können Personen an zwei Stellen filtern. Beide vergleichen mit der gespeicherten Zeichenkette, verwende also die Formate unter [Feldtypen](#field-types).

**Personensuche.** `POST /membership/people/advancedSearch` nimmt ein Array von Bedingungen entgegen (siehe [Membership-Endpunkte](./endpoints/membership.md#people)). Eine Bedingung, deren `field` `personField_` gefolgt von der ID eines Feldes ist, filtert nach diesem Feld:

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

Bedingungen für benutzerdefinierte Felder werden mit UND verknüpft, zusammen mit allen Standardbedingungen in derselben Anfrage. Eine Bedingung, die ein nicht existierendes Feld nennt, liefert niemanden.

**Gespeicherte Listen.** Eine [gespeicherte Liste](../../b1-admin/people/lists.md) speichert ihren Filter als `rules`-Baum unter `/membership/lists`. Eine Bedingung für ein benutzerdefiniertes Feld in diesem Baum nutzt den Provider `field` und trägt die ID des Feldes in `entityId` ein:

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

Sende `{ "rules": ... }` an `/membership/lists/preview` (braucht `People.View`), um die passenden Personen zu erhalten, ohne eine Liste zu speichern.

Die Operatoren hängen vom Typ des Feldes ab:

| `fieldType` | Operatoren |
|---|---|
| `Whole Number`, `Decimal` | `equals`, `greaterThan`, `greaterThanEqual`, `lessThan`, `lessThanEqual`. Beide Seiten werden als Zahlen gelesen |
| `Date` | `equals` (derselbe Kalendertag), `greaterThan` (danach), `lessThan` (davor) |
| `Textbox`, `Yes/No`, `Multiple Choice` | `equals`, `contains`, `startsWith`, `endsWith`, ohne Groß-/Kleinschreibung. `contains` ist der Standard |

Nur gespeicherte Werte werden verglichen, daher passt eine Person ohne Wert für das Feld nie, unabhängig vom Operator. Eine Zahl oder ein Datum, das nicht gelesen werden kann, passt ebenfalls nicht.

## Aktionen „Feld setzen“

Zwei Automatisierungen können ein benutzerdefiniertes Feld schreiben, ohne die oben genannten Endpunkte aufzurufen: die Aktion **Feld setzen** eines Workflow-Schritts (siehe [Ein Feld setzen](../../b1-admin/serving/workflows.md#setting-a-field)) und die Aktion `setField` einer gespeicherten Liste, die für jede Person läuft, die die nächtliche Aktualisierung zur Liste hinzufügt. Beide nennen ihr Ziel in einer Eigenschaft `field`. Ein benutzerdefiniertes Feld wird als `personField_` gefolgt von der ID des Feldes angesprochen, dieselbe Form, die die Personensuche nutzt:

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **Der Wert wird wie angegeben gespeichert.** Er folgt denselben Regeln wie `POST /membership/personfieldvalues`: Er wird nicht gegen den Typ des Feldes geprüft, und ein leerer Wert leert, was die Person hatte.
- **Eine unbekannte Feld-ID wird abgelehnt.** Hat die Gemeinde kein Feld mit dieser ID (etwa weil das Feld gelöscht wurde), wird nichts geschrieben. Ein Workflow protokolliert die fehlgeschlagene Aktion im Verlauf der Karte und fährt mit den übrigen Aktionen des Schritts fort. Eine Aktualisierung der Liste protokolliert den Fehler und fährt mit dem Rest der Aktualisierung fort.
- **Eine Workflow-Aktion kann außerdem `fieldLabel` tragen.** B1 Admin speichert dort den Namen des Feldes, und der Verlauf der Karte zeigt ihn anstelle des Schlüssels `personField_`.
- Ein `field` ohne Präfix benennt stattdessen eines der eingebauten Personenfelder.

## Verwandte Seiten

- [Benutzerdefinierte Felder](../../b1-admin/settings/custom-fields.md) -- Wie Mitarbeitende Felder in B1 Admin definieren und ausfüllen
- [API-Schlüssel](./api-keys.md) -- Einen Schlüssel erstellen und seine Scopes wählen
- [Membership-Endpunkte](./endpoints/membership.md) -- Die Personen-Endpunkte, an denen diese Felder hängen
