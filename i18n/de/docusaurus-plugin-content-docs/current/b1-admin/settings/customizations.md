---
title: "Anpassungen"
description: "Schreiben Sie ein Anpassungspaket für B1 Admin: eine JSON-Datei, die benutzerdefinierte Felder zu jedem ChurchApps-Objekt hinzufügt und sie auf Bildschirmen, in Formularen und Tabellen platziert."
---

# Anpassungen

<YouTube id="F22CIuyo8zg" title="Eigene Anpassungen in B1 erstellen" />

Eine Anpassung für eine Gemeinde ist **eine einzige JSON-Datei** (ein „Paket“). In dieser einen Datei definieren Sie:

1. **Benutzerdefinierte Felder** zu jedem ChurchApps-Objekt (Personen, Gruppen, Fonds, Spenden, Kampagnen, Veranstaltungen und mehr), unter `objects.<objectType>.fields`.
2. **Jede Stelle, an der diese Felder erscheinen**: Abzeichen, Details und Karten auf Datensatzseiten, Eingabefelder in Bearbeitungsformularen, Inline-Formulare und Dialogfenster, Tabellenspalten sowie Schaltflächen, die Links öffnen oder Werte kopieren.

Ein Paket zu schreiben erfordert keinen Code, keine Bereitstellung und kein App-Update. Sie fügen das JSON in **Einstellungen → Anpassungen** ein oder laden es hoch (oder Sie laden ein Startpaket und bearbeiten es). B1Admin prüft es mit `@churchapps/customizations` und veröffentlicht es erst, wenn jeder Fehler behoben ist. Dabei wird jeder Fehler mit seinem genauen JSON-Pfad gemeldet. Pakete werden in der Datenbank der Gemeinde gespeichert, mit Versionsverlauf und Zurücksetzen mit einem Klick.

Der Bereich Anpassungen ersetzt den früheren Bereich **Benutzerdefinierte Felder**. Die bestehenden Personenfelder jeder Gemeinde wurden in ein Paket namens **Benutzerdefinierte Personenfelder** (`legacy-person-fields`) überführt. Im selben Bereich befindet sich auch die Liste **Anreden**. Siehe [Benutzerdefinierte Felder](./custom-fields.md) für beides.

> ### Die Kernregel: Im JSON definierte Felder erscheinen nie automatisch
>
> Ein in `objects.<entity>.fields` deklariertes Feld legt lediglich den Speicher dafür an. Es wird erst angezeigt, wenn Sie es platzieren. Platzieren Sie jedes Feld ausdrücklich dort, wo Sie es sehen oder bearbeiten möchten:
>
> | Um... | Platzieren Sie das Feld in... |
> |---|---|
> | Es auf einem Datensatz anzeigen | Einem Übersichtsbereich, z. B. `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | Es zusammen mit dem Datensatz bearbeiten | Einem Slot eines Bearbeitungsbildschirms: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | Es direkt auf der Datensatzseite bearbeiten | Einem `form`-Block in einer Karte, einem `inlineEdit`-Block oder einer `openModal`-Aktion, die ein Formular enthält |
> | Es in einer Liste anzeigen | Einer Spalte in `tables.<tableId>`, z. B. `people.directory`, `funds.list`, `groups.list` |
> | Es in einem Link oder einer Schaltfläche verwenden | Einer `{custom.<key>}`-Vorlage in einer `action` (`openUrl`, `copyToClipboard`, `navigate`) |
>
> Ein Feld, das Sie deklarieren, aber nie platzieren, wird gespeichert und aufbewahrt, bleibt aber unsichtbar. Das ist bewusst so: Sie entscheiden genau, was jeder Bildschirm zeigt.

Diese Anleitung ist in sich geschlossen: die [Regeln](#rules), [drei vollständige Beispiele](#example-1-background-checks) zum Kopieren und eine vollständige [Referenz](#top-level-manifest-customizationmanifest) jedes Bildschirms, Slots, jeder Tabelle, jedes Blocks, Eingabefelds, jeder Aktion, jedes Symbols und jeder Funktion. Ein JSON-Schema für die Autovervollständigung im Editor wird unter `@churchapps/customizations/schema/customization.v1.schema.json` veröffentlicht.

---

## Ein Paket schreiben

1. **Wählen Sie eine ID und einen Namen.** `id` ist ein dauerhafter Slug (`grace-child-safety`). `name` ist das, was Administratoren sehen.
2. **Deklarieren Sie Ihre Felder** unter `objects.<objectType>.fields`, jeweils mit einem dauerhaften `key` (`bg_check_status`), einem `label` und einem `type`.
3. **Platzieren Sie jedes Feld.** Entscheiden Sie für jedes Feld, wo es **bearbeitet** wird (in einem Slot eines Bearbeitungsbildschirms oder in einem Inline-`form`) und wo es **angezeigt** wird (Abzeichen, Details, Karten, Tabellenspalten). Siehe die Tabelle oben.
4. **Prüfen Sie das Paket.** Fügen Sie das JSON unter **Einstellungen → Anpassungen → Paket hinzufügen** ein. Fehler und Warnungen erscheinen beim Tippen, jeweils mit ihrem JSON-Pfad. Sie können auch `npx churchapps-customizations validate my-pack.json --strict` ausführen.
5. **Veröffentlichen** Sie es und öffnen Sie dann einen Datensatz, um es zu prüfen. Bearbeiten und veröffentlichen Sie es jederzeit erneut. Jede Version wird aufbewahrt, und mit **Verlauf** setzen Sie mit einem Klick zurück. Bringt ein Paket einen Bildschirm durcheinander, aktivieren Sie unter Einstellungen → Anpassungen den **Sicheren Modus**, um jedes Paket in Ihrem Browser anzuhalten.

Beginnen Sie mit einem der unten stehenden Beispiele oder einem integrierten Startpaket (**Startpaket laden** im Editor) und nicht mit einer leeren Datei.

### Einen KI-Assistenten verwenden

Da Pakete einem strikten, vollständig dokumentierten Schema folgen, kann ein KI-Assistent eines für Sie schreiben oder aktualisieren. Geben Sie ihm diese Seite (kopieren Sie ihren Text oder ihre Adresse, falls der Assistent Webseiten aufrufen kann) und beschreiben Sie in einfachen Worten, was Sie möchten, zum Beispiel: *„Schreibe anhand dieser Anleitung ein B1Admin-Anpassungspaket, das ein Feld für die T-Shirt-Größe zu Personen hinzufügt, es im Bearbeitungsformular für Personen bearbeitbar macht und es als Spalte im Personenverzeichnis anzeigt.“* Um ein bestehendes Paket zu ändern, verwenden Sie **JSON herunterladen** unter Einstellungen → Anpassungen und geben Sie dem Assistenten auch diese Datei.

Fügen Sie seine Antwort in den Editor ein. B1Admin prüft sie wie jedes andere Paket. Falls der Assistent etwas falsch gemacht hat, sehen Sie genau, welcher Pfad zu korrigieren ist (oder Sie fügen die Fehler wieder beim Assistenten ein). Erinnern Sie ihn an die Kernregel, wenn ein von ihm deklariertes Feld nirgends erscheint.

---

## Beispiel 1: Hintergrundprüfungen {#example-1-background-checks}

Personenfelder für den Status und das Datum einer Hintergrundprüfung sowie die Antrags-ID. Ein Statusabzeichen auf dem Personendatensatz, eine Schaltfläche, die die Prüfung in Protect My Ministry öffnet, eine Karte **Child Safety** mit einem Inline-Formular zum Aktualisieren der Werte und eine Spalte **BG Check** im Personenverzeichnis.

```json
{
  "engine": 1,
  "id": "grace-background-checks",
  "name": "Background Checks",
  "description": "Track each person's background check, show its status, and link to Protect My Ministry.",
  "version": "1.0.0",
  "allowedHosts": ["app.protectmyministry.com"],
  "objects": {
    "person": {
      "fields": [
        {
          "key": "bg_check_status",
          "label": "Background Check",
          "type": "select",
          "choices": [
            { "value": "Not Started", "color": "default" },
            { "value": "Pending", "color": "warning" },
            { "value": "Cleared", "color": "success" },
            { "value": "Expired", "color": "error" }
          ]
        },
        { "key": "bg_check_date", "label": "Background Check Date", "type": "date", "helperText": "Date the most recent check cleared" },
        { "key": "pmm_applicant_id", "label": "PMM Applicant ID", "type": "text", "validation": { "maxLength": 50 } }
      ]
    }
  },
  "screens": {
    "person.overview": {
      "sections": { "order": ["attendance", "giving", "groups", "custom:safety"] },
      "slots": {
        "identity.badges": [
          {
            "type": "badge",
            "bind": "custom.bg_check_status",
            "showIf": "isNotEmpty(custom.bg_check_status)",
            "colorMap": { "Cleared": "success", "Pending": "warning", "Expired": "error" }
          }
        ],
        "identity.actions": [
          {
            "type": "action",
            "label": "View Background Check",
            "icon": "VerifiedUser",
            "variant": "outlined",
            "action": "openUrl",
            "url": "https://app.protectmyministry.com/applicants/{custom.pmm_applicant_id}",
            "target": "_blank",
            "showIf": "isNotEmpty(custom.pmm_applicant_id)"
          }
        ],
        "summary.top": [
          {
            "type": "alert",
            "severity": "error",
            "title": "Background Check Expired",
            "text": "{person.name.first} shouldn't serve with children until a new check clears.",
            "showIf": "custom.bg_check_status == 'Expired'"
          }
        ],
        "summary.sections": [
          {
            "id": "safety",
            "type": "card",
            "title": "Child Safety",
            "icon": "Shield",
            "children": [
              {
                "type": "form",
                "submitLabel": "Update Screening",
                "permissions": ["MembershipApi.People.Edit"],
                "fields": [
                  { "bind": "custom.bg_check_status", "input": "select", "grid": { "xs": 12, "sm": 4 } },
                  { "bind": "custom.bg_check_date", "input": "date", "grid": { "xs": 12, "sm": 4 } },
                  { "bind": "custom.pmm_applicant_id", "input": "text", "grid": { "xs": 12, "sm": 4 } }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "people.directory": {
      "mode": "patch",
      "columns": [
        {
          "id": "bgStatus",
          "label": "BG Check",
          "bind": "custom.bg_check_status",
          "display": "badge",
          "colorMap": { "Cleared": "success", "Pending": "warning", "Expired": "error" },
          "after": "membershipStatus",
          "sortable": true
        },
        { "id": "bgDate", "label": "BG Check Date", "bind": "custom.bg_check_date", "display": "date", "after": "bgStatus", "defaultVisible": false }
      ]
    }
  }
}
```

Wo jedes Feld liegt:

| Feld | Bearbeitet in | Angezeigt in |
|---|---|---|
| `bg_check_status` | Dem Formular der Karte Child Safety | Dem Identitätsabzeichen, dem Hinweis bei abgelaufener Prüfung, der Spalte **BG Check** |
| `bg_check_date` | Dem Formular der Karte Child Safety | Der Spalte **BG Check Date** (standardmäßig ausgeblendet; Benutzer schalten sie im Spaltenauswahl-Menü ein) |
| `pmm_applicant_id` | Dem Formular der Karte Child Safety | Dem Link der Schaltfläche **View Background Check** |

## Beispiel 2: Hauptbuchkonten für Fonds

Fondsfelder für einen GL-Code, eine Abteilung und ein Kennzeichen für eingeschränkte Mittel. Eingabefelder im Bearbeitungsformular des Fonds, ein Detailraster und Abzeichen auf der Fondsseite, eine Schaltfläche **Copy GL Code** und drei Spalten in der Fondsliste.

```json
{
  "engine": 1,
  "id": "grace-gl-codes",
  "name": "Fund GL Account Codes",
  "description": "Map each fund to a general-ledger account code and department, and flag restricted funds.",
  "version": "1.0.0",
  "objects": {
    "fund": {
      "fields": [
        {
          "key": "gl_account_code",
          "label": "GL Account Code",
          "type": "text",
          "placeholder": "4010-100",
          "validation": { "pattern": "^[0-9]{4}-[0-9]{3}$", "message": "Use the format 4010-100" }
        },
        { "key": "department", "label": "Department", "type": "select", "choices": ["General", "Missions", "Youth", "Children", "Facilities"] },
        { "key": "restricted_fund", "label": "Restricted Fund", "type": "boolean", "defaultValue": false, "helperText": "Donor-restricted gifts" }
      ]
    }
  },
  "screens": {
    "fund.edit": {
      "slots": {
        "fields.extra": [
          { "input": "heading", "text": "Accounting" },
          { "bind": "custom.gl_account_code", "input": "text", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.department", "input": "select", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.restricted_fund", "input": "switch", "grid": { "xs": 12 } }
        ]
      }
    },
    "fund.overview": {
      "slots": {
        "header.badges": [
          { "type": "badge", "expr": "'Restricted'", "showIf": "custom.restricted_fund == true", "defaultColor": "warning" },
          { "type": "badge", "bind": "custom.department", "showIf": "isNotEmpty(custom.department)", "defaultColor": "info" }
        ],
        "header.actions": [
          {
            "type": "action",
            "label": "Copy GL Code",
            "icon": "ContentCopy",
            "variant": "text",
            "action": "copyToClipboard",
            "text": "{custom.gl_account_code}",
            "showIf": "isNotEmpty(custom.gl_account_code)"
          }
        ],
        "overview.details": [
          {
            "type": "keyValueGrid",
            "columns": 3,
            "items": [
              { "type": "text", "label": "GL Account Code", "bind": "custom.gl_account_code", "variant": "monospace", "emptyText": "Not set" },
              { "type": "text", "label": "Department", "bind": "custom.department", "emptyText": "Not set" },
              { "type": "boolean", "label": "Restricted", "bind": "custom.restricted_fund", "trueLabel": "Restricted", "falseLabel": "Unrestricted" }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "funds.list": {
      "mode": "patch",
      "columns": [
        { "id": "glCode", "label": "GL Code", "bind": "custom.gl_account_code", "after": "name", "sortable": true },
        { "id": "department", "label": "Department", "bind": "custom.department", "display": "badge", "defaultColor": "info", "after": "glCode", "sortable": true },
        { "id": "restricted", "label": "Restricted", "bind": "custom.restricted_fund", "display": "boolean", "trueLabel": "Restricted", "falseLabel": "", "after": "department", "align": "center" }
      ],
      "defaultSort": { "column": "name", "direction": "asc" }
    }
  }
}
```

## Beispiel 3: Details zur Kleingruppe

Gruppenfelder für einen Besprechungsraum, Kinderbetreuung und einen Link zum Lehrmaterial. Eingabefelder im Bearbeitungsformular der Gruppe, ein Abzeichen und eine Karte **Group Details** auf der Gruppenseite (vor der Mitgliederliste) sowie eine Spalte **Room** in der Gruppenliste.

```json
{
  "engine": 1,
  "id": "grace-small-groups",
  "name": "Small Group Details",
  "description": "Record each small group's room, childcare and curriculum.",
  "version": "1.0.0",
  "objects": {
    "group": {
      "fields": [
        { "key": "room", "label": "Meeting Room", "type": "text", "validation": { "maxLength": 40 } },
        { "key": "childcare_provided", "label": "Childcare Provided", "type": "boolean", "defaultValue": false },
        { "key": "curriculum_url", "label": "Curriculum Link", "type": "url", "placeholder": "https://" }
      ]
    }
  },
  "screens": {
    "group.edit": {
      "slots": {
        "fields.extra": [
          { "bind": "custom.room", "input": "text", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.childcare_provided", "input": "switch", "grid": { "xs": 12, "sm": 6 } },
          { "bind": "custom.curriculum_url", "input": "url", "grid": { "xs": 12 } }
        ]
      }
    },
    "group.overview": {
      "sections": { "order": ["custom:group-details", "members"] },
      "slots": {
        "header.badges": [
          { "type": "badge", "expr": "'Childcare'", "showIf": "custom.childcare_provided == true", "defaultColor": "success" }
        ],
        "overview.sections": [
          {
            "id": "group-details",
            "type": "card",
            "title": "Group Details",
            "icon": "MenuBook",
            "children": [
              {
                "type": "keyValueGrid",
                "columns": 3,
                "items": [
                  { "type": "text", "label": "Room", "bind": "custom.room", "emptyText": "Not set" },
                  { "type": "boolean", "label": "Childcare", "bind": "custom.childcare_provided", "trueLabel": "Provided", "falseLabel": "Not provided" },
                  { "type": "link", "label": "Curriculum", "bind": "custom.curriculum_url", "target": "_blank", "emptyText": "None linked" }
                ]
              }
            ]
          }
        ]
      }
    }
  },
  "tables": {
    "groups.list": {
      "mode": "patch",
      "columns": [
        { "id": "room", "label": "Room", "bind": "custom.room", "after": "name", "sortable": true }
      ]
    }
  }
}
```

### Integrierte Startpakete

`STARTER_PACKS` enthält zwölf vollständige Pakete. Jedes wird ohne Fehler und ohne Warnungen geprüft, und jedes platziert jedes Feld, das es deklariert. Laden Sie eines über **Startpaket laden** im Editor, um es zu lesen oder anzupassen:

| Paket-ID | Was es tut |
|---|---|
| `background-checks` | Personenfelder `bg_check_status`, `bg_check_date` und `pmm_applicant_id`. Fügt ein Statusabzeichen, bedingte Schaltflächen **View** und **Order Background Check**, eine Erneuerungswarnung nach 700 Tagen, eine Inline-Formularkarte **Child Safety & Screening** und eine Spalte **BG Check** im Personenverzeichnis hinzu. |
| `accounting-gl-codes` | Fondsfelder `gl_account_code`, `restricted_fund` und `department`. Fügt Eingabefelder im Bearbeitungsformular des Fonds, Abzeichen und Details auf der Fondsseite sowie Spalten in der Fondsliste hinzu. |
| `small-group-details` | Gruppenfelder `childcare_provided`, `curriculum_url` und `meeting_notes`. Fügt Eingabefelder im Bearbeitungsformular der Gruppe, ein Abzeichen, eine Schaltfläche zum Kopieren des Links und eine Detailkarte auf der Gruppenseite sowie Spalten in der Gruppenliste hinzu. |
| `pastoral-care` | Personenfelder `baptism_date`, `salvation_date`, `care_priority` und `pastoral_shepherd`. Fügt Eingabefelder im Bearbeitungsformular der Person, ein Abzeichen für die Betreuungspriorität und eine Karte **Pastoral Care** auf der Personenseite hinzu. |
| `kids-medical` | Personenfelder `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` und `emergency_contact_phone`. Fügt Eingabefelder im Bearbeitungsformular der Person, ein Abzeichen und eine Warnung **Allergies**, eine Schaltfläche **Call Emergency Contact**, eine Karte **Medical & Emergency** sowie Spalten für Allergien und Notfallnummer im Personenverzeichnis hinzu. |
| `guest-follow-up` | Personenfelder `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` und `next_steps`. Fügt Eingabefelder im Formular zum Hinzufügen und im Bearbeitungsformular, ein Menü **Follow Up** (Anruf, E-Mail und einen Dialog **Log Follow-Up**), eine Erinnerungswarnung, eine Karte **Guest Follow-Up** sowie Spalten für den ersten Besuch und die Nachbetreuung im Personenverzeichnis hinzu. |
| `volunteer-onboarding` | Personenfelder `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` und `volunteer_agreement_signed`. Fügt Eingabefelder im Bearbeitungsformular der Person, eine Karte zum Fortschritt der Einarbeitung, eine benutzerdefinierte Ansicht **Volunteer Profile** mit einem Formular zur Schnellbearbeitung sowie Spalten für Fähigkeiten und T-Shirt-Größe im Personenverzeichnis hinzu. |
| `membership-leadership` | Personenfelder `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` und `leadership_term_end`. Benennt das Namenspräfix in **Title** um, fügt Eingabefelder im Bearbeitungsformular der Person, ein Rollenabzeichen, Warnungen zum Ende einer Amtszeit, eine Karte **Membership & Leadership** sowie Spalten für Mitglied seit und Rolle im Personenverzeichnis hinzu. |
| `giving-statements` | Personenfelder `statement_delivery`, `statement_email` und `statement_addressee` sowie Spendenfelder `in_kind_item` und `receipt_requested`. Fügt Eingabefelder in den Bearbeitungsformularen für Personen und Spenden, Einstellungen für Spendenbelege und Aktionen zur Spendernummer auf der Spendenseite der Person sowie Spalten im Personenverzeichnis und in den Tabellen für Stapelspenden und Personenspenden hinzu. |
| `batch-deposits` | Felder für Spendenstapel `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` und `reconciled`. Fügt einen Dialog **Record Count & Deposit**, Statistiken zu Gezählt, Erfasst und Differenz sowie Abweichungswarnungen auf der Stapelseite, Einzahlungsspalten in der Stapelliste und eine Karte **Offering Counting Checklist** hinzu, die auf dem Dashboard nach Giving angeordnet ist. |
| `service-plan-production` | Planfelder `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` und `production_notes`. Fügt Abzeichen, einen Dialog **Production Details**, eine Karte **Sermon** mit Inline-Bearbeitung und eine Karte **Production Notes** im Gottesdienstplan sowie Predigtspalten in der Planliste hinzu. |
| `task-event-tracking` | Aufgabenfelder `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` und `estimated_hours` sowie Veranstaltungsfelder `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` und `room_condition_notes`. Fügt Eingabefelder für Aufgaben, Prioritätsabzeichen, einen Inline-Schalter **Acknowledged** und Prioritätsspalten in der Aufgabenliste hinzu sowie einen Dialog **Setup & Room Check**, Einrichtungsdetails, eine Bewertung des Raumzustands und eine Kennzahl zur erwarteten Teilnehmerzahl bei Veranstaltungen. |

---

## Regeln {#rules}

`validateCustomizationManifest` erzwingt alle diese Regeln:

1. **Daten, kein Code.** Kein JavaScript, HTML oder CSS an irgendeiner Stelle. Jeder dynamische Wert ist ein eingeschränkter **Ausdruck** (`showIf`, `expr`) oder eine **Vorlage** mit `{Ausdruck}`-Teilen.
   - Verwenden Sie **`==` und `!=`**. **`===` und `!==` sind Syntaxfehler.** `==` ist streng, außer dass `null` und ein fehlender Wert gleich sind (`custom.x == null` ist wahr, wenn `x` nie gesetzt wurde).
   - **Keine Methodenaufrufe.** Schreiben Sie `lower(s)`, nicht `s.toLowerCase()`, und `map(list, x => x.id)`, nicht `list.map(...)`. Es gibt nur die [eingebauten Funktionen](#built-in-functions).
2. **Unbekannte Schlüssel sind überall Fehler.** Der Prüfer schlägt den nächstliegenden gültigen Schlüssel vor (`unknown field "colour". Did you mean "color"?`).
3. **Nur Katalog-IDs.** Bildschirm-IDs, Slot-Namen, Abschnitts-IDs, Tabellen-IDs, eingebaute Spalten-IDs, Symbole, Widget-, Eingabe- und Aktionstypen sowie Funktionen müssen aus den [Katalogen](#catalogs) stammen. Tippfehler sind Fehler, keine stillen Leerläufe.
4. **Felder deklarieren, dann platzieren.** Legen Sie jedes Feld unter `objects.<objectType>.fields` an und lesen Sie es als `custom.<key>`. Ein deklariertes Feld wird in B1 Admin **nirgends** angezeigt, bis ein Slot, ein Formular, eine Tabellenspalte oder eine Aktion es verwendet. Platzieren Sie daher jedes Feld dort, wo es bearbeitet und wo es angezeigt wird. (`memberApp` ist davon getrennt: Es zeigt ein Personenfeld im eigenen Profil des Mitglieds in der B1-App an.) Ein nicht deklariertes `custom.<key>` ist eine **Warnung** statt eines Fehlers, weil ein anderes Paket es deklarieren könnte.
5. **Feldschlüssel sind dauerhaft.** `key` muss `/^[a-z][a-z0-9_]*$/` entsprechen (z. B. `bg_check_status`). Werte werden über den Schlüssel gespeichert, daher verwaist das Umbenennen eines Schlüssels vorhandene Daten. Ändern Sie stattdessen das `label`.
6. **Nur sichere URLs.** `openUrl`-Aktionen sowie `url`-Vorlagen von `link` und `image` müssen mit einem wörtlichen `https://<host>`, `mailto:`, `tel:` oder einem In-App-`/path` **beginnen**. `http://`, `javascript:`, `data:`, `vbscript:`, `file:` und protokollrelatives `//host` werden abgelehnt. Der Host muss wörtlich geschrieben sein (nicht `https://{custom.host}/`).
7. **Externe Hosts auf eine Liste setzen.** Jeder `https://`-Host, den eine Vorlage öffnet, muss in `allowedHosts` als reiner Hostname stehen (`"app.protectmyministry.com"`, ohne Protokoll, Pfad oder Platzhalter).
8. **Jeder `{Ausdruck}` in einer URL wird automatisch URL-kodiert.** Ein Wert wie `a/b?c` wird zu `a%2Fb%3Fc`, sodass Felddaten niemals das Ziel verändern können. Verwenden Sie in URL-Vorlagen kein `urlEncode()` um Werte, denn das kodiert doppelt.
9. **Jeder Block hat einen `type`, außer Eingaben in Formularen.** Innerhalb der `fields` eines Formularblocks und direkt in den Slots von **Bearbeitungsbildschirmen** kann eine Eingabe als `{ "bind": "custom.key", "input": "select" }` geschrieben werden. Überall sonst müssen Eingaben in `{ "type": "form", "fields": [...] }` stehen. Setzen Sie nie einen Formularblock auf einen Bearbeitungsbildschirm, da dieser bereits ein Formular hat.
10. **Auswahlmöglichkeiten.** Felder vom Typ `select` und `multiSelect` benötigen `choices`. Die Eingaben `select`, `multiSelect` und `radio` benötigen `choices`, sofern sie kein Auswahlfeld binden, das diese bereits deklariert.
11. **Abschnittskarten brauchen IDs.** Eine Karte in einem Abschnitts-Slot (z. B. `summary.sections` auf `person.overview`) braucht eine `id`, bevor `sections.order` sie als `"custom:<id>"` einordnen kann.
12. **Berechtigungen** sind Zeichenketten im Format `"<Api>.<ContentType>.<Action>"` aus `KNOWN_PERMISSIONS`, z. B. `"MembershipApi.People.Edit"`. Ein Block mit `permissions` wird nur Benutzern angezeigt, die alle diese besitzen. Eine unbekannte Berechtigung ist eine Warnung, da sie kein Benutzer besitzen würde. `"MembershipApi.Domain.Admin"` wird bei der Anmeldung in die einzelnen Berechtigungen erweitert und taucht nie in den Berechtigungen eines Benutzers auf. Verwenden Sie daher die spezifische, die Sie brauchen.
13. **Gültige `id`.** Die Paket-`id` muss `/^[a-z0-9][a-z0-9-]*$/` entsprechen, und `engine` muss `1` sein.

---

## Oberste Ebene: Manifest (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| Feld | Pflicht | Typ | Beschreibung |
|---|---|---|---|
| `engine` | Ja | `1` | Engine-Version (`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | Ja | `string` | Paket-Slug, `/^[a-z0-9][a-z0-9-]*$/`. Bleibt über alle Versionen des Pakets gleich. |
| `name` | Ja | `string` | Wird unter Einstellungen → Anpassungen angezeigt. |
| `description` | Nein | `string` | Was das Paket tut. |
| `version` | Nein | `string` | Ihre eigene Bezeichnung (z. B. `"1.2.0"`). B1Admin nummeriert außerdem jede veröffentlichte Version. |
| `allowedHosts` | Nein | `string[]` | Reine Hostnamen, die `https://`-URL-Vorlagen öffnen dürfen. |
| `objects` | Nein | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | Benutzerdefinierte Felder je Objekttyp. |
| `screens` | Nein | `{ [screenId]: ScreenCustomization }` | Slot-Blöcke, Abschnittsaufbau, Feldanpassungen und benutzerdefinierte Ansichten je Bildschirm. |
| `tables` | Nein | `{ [tableId]: TableCustomization }` | Spaltenänderungen je Tabelle. |
| `$schema` | Nein | `string` | JSON-Schema-URL für Editoren. Die Engine ignoriert sie. |

---

## Benutzerdefinierte Felder (`objects`)

```json
"objects": {
  "fund": {
    "fields": [
      { "key": "gl_account_code", "label": "GL Account Code", "type": "text", "validation": { "pattern": "^[0-9]{4}-[0-9]{3}$", "message": "Use ####-###" } },
      { "key": "department", "label": "Department", "type": "select", "choices": ["General", { "value": "Missions", "color": "info" }] }
    ]
  }
}
```

| Feldschlüssel | Pflicht | Beschreibung |
|---|---|---|
| `key` | Ja | Stabiler Slug, `/^[a-z][a-z0-9_]*$/`. Muss je Objekttyp eindeutig sein. |
| `label` | Ja | Standardbezeichnung überall dort, wo das Feld erscheint. |
| `type` | Ja | Einer der unten aufgeführten Feldtypen. |
| `choices` | `select` / `multiSelect` | Jede Auswahl ist entweder `"Text"` oder `{ "value": "Stored", "label"?: "Shown", "color"?: "<color>" }`. Werte müssen eindeutig sein. |
| `placeholder`, `helperText` | Nein | Hinweise für Eingabefelder. |
| `defaultValue` | Nein | Anfangswert für neue Datensätze. Er muss zum Typ passen: ein Wahrheitswert, eine Zahl, ein Auswahlwert oder ein Array für `multiSelect`. |
| `required` | Nein | Das Feld muss in Bearbeitungsbildschirmen ausgefüllt werden. |
| `validation` | Nein | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. `pattern` ist der Regex-Quelltext (ohne Schrägstriche) mit höchstens 200 Zeichen. |
| `permissions` | Nein | `{ view?, edit? }`. Diese sind strenger als die [Standardberechtigungen](#objects-and-native-fields) des Objekts und werden von der API erzwungen. |
| `memberApp` | Nein | Nur Personenfelder. `"view"` zeigt das Feld im eigenen Profil des Mitglieds in der B1-App an; `"edit"` erlaubt dem Mitglied außerdem, es zu ändern, über die Verzeichnis-Genehmigungsgruppe, wenn die Gemeinde eine hat. Ohne diese Angabe sehen nur Mitarbeitende das Feld. Das Mitglied sieht seinen eigenen Wert unabhängig davon, was `permissions` festlegt. Nicht zulässig bei `personRef`-, `groupRef`-, `fundRef`- oder `file`-Feldern. Siehe [Ein Feld für Mitglieder anzeigen](./custom-fields.md#showing-a-field-to-members). |
| `sort` | Nein | Reihenfolge in allgemeinen Feldlisten. |

**Feldtypen:** `text`, `textarea`, `number` (ganzzahlig), `decimal`, `currency`, `boolean`, `date` (gespeichert als `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (speichern eine Datensatz-ID) und `file`.

**Feldtypen der alten Personenfelder** werden für die Migration diesen Typen zugeordnet (`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`** ist der Quelltext eines JavaScript-regulären Ausdrucks (ohne Schrägstriche oder Flags, höchstens 200 Zeichen). Muster, die katastrophal zurückverfolgen können, werden abgelehnt: eine wiederholte Gruppe, die eine weitere Wiederholung oder `|` enthält, etwa `(a+)+`, `([a-z]+)*` oder `(\w+\s?)+`. Schreiben Sie stattdessen `^\w+(\s\w+)*$` statt `^(\w+\s?)+$`.

Das Veröffentlichen eines Pakets legt seine Felder an oder aktualisiert sie. Sie erscheinen nur dort, wo das Paket sie platziert (siehe [die Kernregel](#die-kernregel-im-json-definierte-felder-erscheinen-nie-automatisch)). Wird ein Feld aus einem Paket entfernt, wird es archiviert. Seine gespeicherten Werte werden nie gelöscht.

---

## Bildschirme (`screens`)

```json
"screens": {
  "person.overview": {
    "sections": { "order": ["custom:safety", "attendance"], "hidden": ["deliveryProblems"], "labels": { "giving": "Donations" } },
    "slots": { "identity.badges": [ ... ], "summary.sections": [ ... ] },
    "customViews": [{ "id": "safety", "label": "Safety", "icon": "Shield", "blocks": [ ... ] }]
  },
  "person.edit": {
    "fieldOverrides": { "person.membershipStatus": { "label": "Status" } }
  }
}
```

- **`slots`**: ordnet einem Slot-Namen ein Array von Blöcken zu. Slots, die ein Manifest nicht füllt, werden nicht dargestellt. Siehe [Bildschirme, Slots und Abschnitte](#screens-slots-and-sections) für jeden Slot.
- **`sections`**: `order` listet eingebaute Abschnitts-IDs und `custom:<cardId>`-IDs in der Reihenfolge, in der sie angezeigt werden. Nicht aufgeführte Abschnitte behalten ihre ursprüngliche Reihenfolge nach den aufgeführten. `hidden` blendet Abschnitte aus und `labels` benennt sie um. Nur `person.overview`, `group.overview` und `dashboard` haben Abschnitte. `sections` an anderer Stelle ist ein Fehler.
- **`fieldOverrides`** (**nur Bearbeitungsbildschirme**, z. B. `person.edit`): Zuordnung nach einem nativen Feldpfad (`"person.membershipStatus"`) oder `"custom.<key>"`. Jede Überschreibung ist `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`. Ein Feld kann nicht zugleich ausgeblendet und erforderlich sein. Übersichtsbildschirme haben kein natives Formular, das geändert werden könnte, daher ist `fieldOverrides` dort ein Fehler.
- **`customViews`**: Detailseiten, die unter `?view=custom:<id>` geöffnet werden, jeweils `{ id, label, icon?, permissions?, blocks }`. Sie sind auf `person.overview` und `group.overview` verfügbar.

**Bearbeitungsbildschirme** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) setzen Slot-Eingaben in das native Formular, sodass sie zusammen mit ihm gespeichert werden. Auf Übersichtsbildschirmen sammeln Sie Werte mit einem `form`-Block, einem `inlineEdit`-Block oder einer `openModal`-Aktion mit Formular.

---

## Blöcke {#blocks}

Jeder Block akzeptiert diese **gemeinsamen Schlüssel**:

| Schlüssel | Beschreibung |
|---|---|
| `id` | Buchstaben, Ziffern, `-` und `_`. Muss innerhalb eines Bildschirms eindeutig sein. Erforderlich für Karten, die `sections.order` einordnet. |
| `showIf` | Ausdruck. Der Block wird nur angezeigt, wenn er wahr ist. |
| `permissions` | `string[]`. Der Benutzer muss alle besitzen. |
| `grid` | `{ xs?, sm?, md?, lg? }`, jeweils 1–12 (MUI-Grid-Spalten). |

### Anzeige-Widgets

`{ "type": "<widget>", "bind": "<path>" }` oder `{ "type": "<widget>", "expr": "<expression>" }`. Genau eines von `bind` und `expr` ist erforderlich. `link` und `image` dürfen nur `url` verwenden.

| Widget | Zeigt | Weitere Schlüssel |
|---|---|---|
| `text` | Einfacher Text | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | Ein farbiger Chip | `colorMap` (Wert → Farbe), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | Ein lokalisiertes Datum | |
| `relativeDate` | „vor 3 Tagen“ / „in 2 Wochen“ | |
| `age` | Alter in Jahren ab einem Datum | |
| `currency` | Ein Geldbetrag | |
| `number` | Eine formatierte Zahl | |
| `percent` | Prozentpunkte: `42` wird als `42%` angezeigt (nicht als Anteil von 0–1) | |
| `boolean` | Ja / Nein | `trueLabel`, `falseLabel` |
| `email` | Ein `mailto:`-Link | `copyable` |
| `phone` | Ein `tel:`-Link | `copyable` |
| `link` | Ein Link | `url` (URL-Vorlage) oder ein gebundener `url`-Wert; `target` |
| `tagList` | Chips für ein Array oder kommagetrennten Text | `colorMap`, `defaultColor`, `variant` |
| `rating` | Sterne | `max` |
| `progress` | Ein Fortschrittsbalken | `max` (Standard 100) |
| `image` | Ein Bild | `url` oder ein gebundener Wert. Eine Bildadresse aus einem `expr` lädt nur von einem In-App-`/path` oder einem `https://`-Host in `allowedHosts`. |
| `markdown` | Gerendertes Markdown (bereinigt) | |
| `entityLink` | Ein Link zu einem Datensatz nach ID | `entityType` (erforderlich) |

Jedes Widget akzeptiert außerdem `label` (wird als Beschriftung angezeigt oder dient als Schlüssel in einem `keyValueGrid`) und `emptyText` (wird angezeigt, wenn der Wert leer ist). Ein `file`-Feld wird als Link zur hochgeladenen Datei angezeigt (sein Standard-Widget ist `link`). Ein `link`, der ein `url`-Zusatzfeld **bindet** (statt einer `url`-Vorlage), öffnet jede `https://`-Adresse, die das Feld enthält. Die Host-Liste gilt nur für URL-Vorlagen, die im Manifest geschrieben sind, und B1Admin lehnt Werte ohne https zur Laufzeit trotzdem ab.

**Farben:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### Layout-Blöcke

| Typ | Schlüssel | Hinweise |
|---|---|---|
| `card` | `title`?, `subtitle`? (Vorlagen), `icon`?, `children` | Eine Karte mit Titel. In einem Abschnitts-Slot eine `id` angeben. |
| `grid` | `spacing`?, `children` | Kinder verwenden ihre eigenen `grid`-Spannen. |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (1–4), `items` | `items` enthält Anzeige-Widgets. Das `label` jedes Eintrags ist der Schlüssel. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | Eine KPI-Kachel. |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title` und `text` sind Vorlagen. |
| `divider` | `label`? | |

### Interaktive Blöcke

| Typ | Schlüssel | Hinweise |
|---|---|---|
| `action` | Siehe [Aktionen](#actions-links--buttons). | Eine Schaltfläche oder ein Link. |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | Eine Reihe von Schaltflächen oder ein Menü. |
| `form` | `title`?, `submitLabel`?, `fields` | Ein Inline-Formular, das die gebundenen Werte des aktuellen Datensatzes speichert. `fields` darf nur Eingaben enthalten. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | Zeigt einen Wert mit einer Stift-Schaltfläche, um ihn direkt zu bearbeiten. |

### Eingaben

`{ "bind": "custom.key", "input": "<input>" }` innerhalb von `form.fields` oder eines Slots eines Bearbeitungsbildschirms. Schreiben Sie `{ "type": "input", ... }` für einen expliziten Eingabeblock.

| Schlüssel | Beschreibung |
|---|---|
| `input` | Einer der unten genannten Eingabetypen. Kann weggelassen werden, wenn `bind` ein im Paket oder als nativ deklariertes Feld benennt. Dann richtet sich der Standard nach dem Feldtyp (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, … siehe `DEFAULT_INPUT_FOR_FIELD_TYPE`). Erforderlich für `heading`, `divider`, `infoText` und nicht deklarierte Felder. |
| `bind` | Der Wertpfad, den die Eingabe bearbeitet: `custom.<key>` oder ein bearbeitbares natives Feld wie `person.contactInfo.email`. Nicht verwendet bei `heading`, `divider` oder `infoText`. Schreibgeschützte native Felder können nicht gebunden werden. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | Übernehmen die Definition des gebundenen Feldes als Standard. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | Vorlage für `heading` und `infoText` oder der vollständige Einwilligungstext einer `consentCheckbox` (getrennt von ihrem kurzen `label`). |
| `min`, `max`, `step` | Für `number`, `slider` und `rating`. |

**Eingabetypen:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup` sowie die nur fürs Layout gedachten `heading`, `divider` und `infoText`.

Eine Eingabe, die nicht zum Feldtyp passt, ist eine Warnung, zum Beispiel eine `date`-Eingabe, die an ein `boolean`-Feld gebunden ist. Wahrheitswerte nehmen `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select` oder `radio`. `personRef`-Felder nehmen `personLookup`, `groupRef` nimmt `groupLookup`, und `fundRef` nimmt `fundLookup`.

---

## Aktionen (Links und Schaltflächen) {#actions-links--buttons}

```json
{
  "type": "action",
  "label": "View Background Check",
  "icon": "VerifiedUser",
  "variant": "outlined",
  "color": "primary",
  "action": "openUrl",
  "url": "https://app.protectmyministry.com/applicants/{custom.pmm_applicant_id}",
  "target": "_blank",
  "showIf": "isNotEmpty(custom.pmm_applicant_id)",
  "permissions": ["MembershipApi.People.View"],
  "confirm": { "title": "Leave B1Admin?", "message": "Open {person.name.display} in PMM?", "confirmLabel": "Open" }
}
```

| `action` | Pflichtschlüssel | Verhalten |
|---|---|---|
| `openUrl` | `url` | Füllt die URL-Vorlage (jeder `{Ausdruck}` wird URL-kodiert), prüft sie mit `isSafeActionUrl` und öffnet sie. `target` ist `_blank` (geöffnet mit `rel="noopener noreferrer"`) oder `_self`. |
| `navigate` | `to` | Navigation innerhalb der App zu einer Pfadvorlage, die mit einem einzelnen `/` beginnt, z. B. `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | Kopiert die gefüllte Vorlage und zeigt eine Bestätigung. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | Öffnet einen Dialog mit beliebigen Blöcken, auch einem `form`. |
| `startWorkflow` | `workflowId` | Meldet die aktuelle Person in einem Workflow an. Funktioniert nur auf Personenbildschirmen und in Personentabellen. |
| `triggerWebhook` | `webhookKey` | Sendet ein `customization.action`-Ereignis mit dem aktuellen Datensatz an den Webhook, dessen ID oder Name `webhookKey` ist (**Einstellungen → Entwickler → Webhooks**). Es läuft über den Server, daher gelangen keine Geheimnisse in den Browser. Es braucht einen Datensatz, deshalb ist es auf `dashboard` nicht erlaubt. |

Weitere Schlüssel: `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon`; `icon` erfordert `icon`), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` (aus [Symbole](#icons)) und `confirm` (`{ title, message, confirmLabel? }`, wobei `message` eine Vorlage ist). Ein Schlüssel, der zu einem anderen Aktionstyp gehört, ist ein Fehler, z. B. `to` bei einem `openUrl`.

**URL-Regeln:**

| Die URL beginnt mit | Erlaubt? |
|---|---|
| `https://<literal host>` | Ja, wenn der Host in `allowedHosts` steht |
| `mailto:`, `tel:` | Ja |
| `/path` (In-App) | Ja |
| `{expression}` (ohne wörtliches Präfix) | Nein. Das Ziel kann nicht geprüft werden. |
| `https://{expression}` | Nein. Der Host muss wörtlich sein. |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, alles andere | Nein |
| Alles mit einem `\` (z. B. `/\evil.com`, `/foo\bar`) | Nein. Browser lesen `\` als `/`. |
| `https://user:pass@host` | Nein |

---

## Tabellen (`tables`)

```json
"tables": {
  "funds.list": {
    "mode": "patch",
    "columns": [
      { "id": "glCode", "label": "GL Code", "bind": "custom.gl_account_code", "after": "name", "sortable": true },
      { "id": "restricted", "label": "Restricted", "bind": "custom.restricted_fund", "display": "boolean", "after": "glCode" },
      { "id": "taxDeductible", "label": "Tax Status" }
    ],
    "defaultSort": { "column": "name", "direction": "asc" },
    "rowActions": [
      { "type": "action", "label": "Ledger", "icon": "Receipt", "variant": "icon", "action": "navigate", "to": "/donations/funds/{row.id}" }
    ]
  }
}
```

- **`mode: "patch"`** (der Standard) behält die eingebauten Spalten. Nennen Sie eine **eingebaute Spalten-ID**, um ihr `label`, `display`, `width`, `align`, `sortable` oder `hidden` zu überschreiben oder sie zu verschieben. Nennen Sie eine **neue ID** mit `bind` oder `expr`, um eine Spalte hinzuzufügen. Neue Spalten werden vor den abschließenden Systemspalten (`edit`, `actions`, `deleteOption`) eingefügt, es sei denn, `before` oder `after` platziert sie. Verschiebungen werden in Listenreihenfolge ausgeführt und dürfen auf später hinzugefügte Spalten verweisen.
- **`mode: "replace"`** zeigt genau die aufgeführten Spalten in der aufgeführten Reihenfolge. Eine aufgeführte eingebaute ID behält ihre native Darstellung. `before` und `after` werden ignoriert.
- **Spaltenschlüssel:** `id`, `label`, `bind` | `expr`, `display` (jedes Anzeige-Widget; Standard ist das Widget des gebundenen Feldes, sodass ein gebundenes `select` ein `badge` und ein gebundenes `boolean` ein `boolean` ist), `colorMap` / `defaultColor` (`badge` / `tagList`), `url` + `target` (`link`), `trueLabel` / `falseLabel` (`boolean`), `max` (`rating` / `progress`), `entityType` (`entityLink`), `width` (Pixel oder eine CSS-Länge wie `"120px"` oder `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (wird vollständig entfernt), `defaultVisible` (`false` heißt: in der Spaltenauswahl angeboten, aber standardmäßig ausgeschaltet), `before` / `after`, `permissions` und `exportable` (im CSV-Export enthalten; Standard ist true).
- **Zeilenbereich:** `row` (und der Objektname, z. B. `person`, der denselben Datensatz meint), `custom` (die benutzerdefinierten Werte der Zeile), `user` und `church`.
- Benutzer können Spalten weiterhin selbst ein- und ausblenden. **Auf Kirchenstandard zurücksetzen** stellt das Layout des Manifests wieder her.

---

## Ausdrücke und Vorlagen

### Verfügbare Namen

| Wo | Namen |
|---|---|
| Bildschirm mit Datensatz (z. B. `person.overview`) | `<objectType>` (z. B. `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| Tabellen (Spalten, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user` ist der angemeldete Benutzer (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). `church` ist die aktuelle Gemeinde (`church.id`, `church.name`, `church.subDomain`). Das Lesen eines unbekannten Namens ist ein Fehler. Das Lesen eines unbekannten nativen Pfads (z. B. `person.contactInfo.emial`) ist eine Warnung.

### Syntax

- Literale: `'text'`, `"text"`, `12`, `1.5`, `true`, `false`, `null`, Arrays `[a, ...b]` und Objekte `{ a: 1, ...c }`.
- Pfade: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- Operatoren: `!`, unäres `-`, `*`, `/`, `%`, `+` (addiert Zahlen, verbindet sonst Text), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :` und Klammern. `<`, `>`, `<=` und `>=` sind `false`, wenn eine Seite leer ist (`null`, fehlend, `''`). Daher ist `age(person.birthDate) < 18` für jemanden ohne Geburtsdatum falsch.
- Lambdas: `x => x.id` und `(x, i) => i`. Sie funktionieren nur als Argumente von `map`, `filter` und `find`.
- Nicht erlaubt: `===`, `!==`, `=`, Methodenaufrufe, `__proto__`, `prototype` und `constructor`. Ausdrücke sind auf 200 Verschachtelungsebenen und 2.000 Zeichen begrenzt.
- Jede Auswertung hat ein Budget: 10.000 Schritte, 200 Verschachtelungsebenen zur Laufzeit (einschließlich Rekursion über Lambdas), 50.000 Zeichen erzeugten Text und Listen mit 5.000 Einträgen. Ein Ausdruck, der das überschreitet, schlägt fehl, wodurch ein `showIf`-Block ausgeblendet wird, statt den Bildschirm einzufrieren.

### Vorlagen

Textattribute betten Ausdrücke in geschweifte Klammern ein: `"Last cleared on {formatDate(custom.bg_check_date)}."`. Diese Attribute sind Vorlagen: alert `title` und `text`, card `title` und `subtitle`, stat `helperText`, der `text` von `heading` / `infoText` / `copyToClipboard`, modal `title`, confirm `message`, `url` und `to`. Fehlende Werte werden als leerer Text dargestellt. In `url` und `to` wird jeder Wert URL-kodiert.

### Eingebaute Funktionen {#built-in-functions}

| Funktion | Beschreibung |
|---|---|
| `daysSince(date)` | Ganze Tage von `date` bis heute (`null`, wenn leer). |
| `daysUntil(date)` | Ganze Tage von heute bis `date`. |
| `age(date)` | Ganze Jahre seit `date`, z. B. `age(person.birthDate)`. `null`, wenn leer, ungültig oder in der Zukunft. |
| `yearsSince(date)` | Ganze verstrichene Jahre seit `date`, z. B. `yearsSince(custom.baptism_date)`. `null`, wenn leer; negativ bei zukünftigen Daten. |
| `today()` | Heutiges lokales Datum als `'YYYY-MM-DD'`. |
| `formatDate(date, format?)` | `short` (Standard), `long`, `iso`, `monthDay`, `monthYear` oder `dateTime`. `YYYY-MM-DD`-Werte (und die Mitternacht-UTC-Form der API, `YYYY-MM-DDT00:00:00.000Z`) sind lokale Daten und verschieben sich nie um einen Tag. |
| `formatCurrency(amount, code?)` | z. B. `$1,234.50` (Standard `USD`). |
| `formatNumber(n, decimals?)` | z. B. `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | Groß- und Kleinschreibung sowie Leerzeichen von Text. |
| `concat(a, b, ...)` | Verbundener Text. Ist das erste Argument ein Array, wird ein kombiniertes Array zurückgegeben. |
| `coalesce(a, b, ...)` | Der erste Wert, der nicht `null`, fehlend oder `''` ist. |
| `includes(listOrText, value)` | Mitgliedschafts- oder Teilzeichenkettenprüfung. |
| `len(v)` | Länge einer Liste oder eines Textes bzw. Anzahl der Schlüssel eines Objekts. Listenfunktionen akzeptieren auch eine JSON-kodierte Liste wie einen rohen multiSelect-Wert `'["a","b"]'`. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | Listenhilfen. `find` gibt `null` zurück, wenn nichts passt. |
| `join(list, sep?)`, `split(text, sep?)` | Der Standardtrenner ist `', '` für `join` und `','` für `split` (Teile werden getrimmt). |
| `replace(text, search, replacement)` | Ersetzt jedes Vorkommen. Einfacher Text, kein Regex. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min` und `max` akzeptieren auch eine Liste. |
| `toNumber(v)`, `toString(v)` | `toNumber` gibt `null` zurück, wenn der Wert keine Zahl ist. `toString` macht aus `null` ein `''`. |
| `urlEncode(v)` | `encodeURIComponent`. In URL-Vorlagen nicht nötig. |
| `isEmpty(v)`, `isNotEmpty(v)` | Leer heißt `null`, fehlend, leerer Text, `[]` oder `{}`. |

### Gängige Muster

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## Pakete kombinieren

Eine Gemeinde kann mehrere Pakete aktivieren, zum Beispiel *Background Checks*, *Accounting GL Codes* und ein gemeindespezifisches Überschreibungspaket. `mergeCustomizationManifests` kombiniert sie in ihrer gespeicherten Reihenfolge, und spätere Pakete gewinnen bei Konflikten:

- `allowedHosts` werden vereinigt.
- **Felder** werden über den `key` zusammengeführt; die spätere Definition ersetzt die frühere.
- **Slots** werden aneinandergehängt: Die Blöcke jedes Pakets werden angefügt.
- **`sections`**: Eine spätere `order` ersetzt eine frühere, `hidden`-Listen werden kombiniert und `labels` zusammengeführt.
- **`fieldOverrides`** werden Eigenschaft für Eigenschaft zusammengeführt.
- **`customViews`** werden über `id` zusammengeführt.
- **Tabellen** im `patch`-Modus werden Spalte für Spalte kombiniert, sodass ein späteres Paket eine Spalte, die ein früheres hinzugefügt hat, ausblenden oder verschieben kann. Eine spätere `replace`-Tabelle verwirft frühere Spalten. `defaultSort` übernimmt den zuletzt angegebenen Wert. `rowActions` sammeln sich an und werden über `id` ersetzt.

---

## Kataloge {#catalogs}

### Objekte und native Felder {#objects-and-native-fields}

| Objekttyp | Bezeichnung | Standard-Ansichts- / Bearbeitungsberechtigung | Native Felder (`*` = schreibgeschützt) |
|---|---|---|---|
| `person` | Person | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Haushalt | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Gruppe | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Gruppenmitglied | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Fonds | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Spende | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Spendenstapel | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Kampagne | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Veranstaltung | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | Plan | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Aufgabe | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Lied | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Standort | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### Bildschirme, Slots und Abschnitte {#screens-slots-and-sections}

| Bildschirm-ID | Bildschirm | Datensatz | Bearbeitungsbildschirm | Slots | Eingebaute Abschnitte |
|---|---|---|---|---|---|
| `person.overview` | Personendatensatz | `person` | Nein | `identity.header` — Unter dem Namen der Person auf der Identitätskarte<br />`identity.badges` — Chips neben dem Mitgliedsstatus auf der Identitätskarte<br />`identity.details` — Zusätzliche Zeilen in den Kontaktdaten der Identitätskarte<br />`identity.actions` — Schaltflächen unten auf der Identitätskarte<br />`summary.top` — Über den Übersichtskarten (Hinweise, Banner)<br />`summary.sections` (Abschnitts-Slot) — Karten unter den Übersichtsabschnitten; geben Sie jeder Karte eine ID, um sie mit `custom:<id>` anzuordnen<br />`summary.bottom` — Unter den Übersichtskarten | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />Unterstützt `customViews` |
| `person.edit` | Person bearbeiten | `person` | Ja | `before.name` — Eingaben über den Namensfeldern<br />`after.contact` — Eingaben nach den Kontaktfeldern<br />`after.demographics` — Eingaben nach Mitgliedsstatus, Geburtsdatum, Geschlecht und weiteren demografischen Angaben<br />`custom.sections` — Zusätzliche Karten mit Eingaben am Ende des Formulars<br />`actions` — Schaltflächen neben Speichern / Abbrechen | — |
| `person.create` | Person hinzufügen | `person` | Ja | `fields.extra` — Eingaben nach den eingebauten Feldern für Name und E-Mail | — |
| `person.giving` | Spenden der Person | `person` | Nein | `header.actions` — Schaltflächen im Kopfbereich der Spenden<br />`summary.top` — Über der Spendenliste<br />`summary.bottom` — Unter der Spendenliste | — |
| `group.overview` | Gruppendatensatz | `group` | Nein | `header.badges` — Chips neben dem Titel des Datensatzes<br />`header.actions` — Schaltflächen im Kopfbereich des Datensatzes<br />`overview.top` — Über der Gruppenübersicht<br />`overview.sections` (Abschnitts-Slot) — Karten unter den Übersichtsabschnitten; geben Sie jeder Karte eine ID, um sie mit `custom:<id>` anzuordnen<br />`overview.bottom` — Unter der Gruppenübersicht | `members`, `sessions`, `calendar`, `health`, `notes`<br />Unterstützt `customViews` |
| `group.edit` | Gruppe bearbeiten | `group` | Ja | `fields.extra` — Eingaben nach den eingebauten Gruppenfeldern<br />`custom.sections` — Zusätzliche Karten mit Eingaben am Ende des Formulars | — |
| `fund.overview` | Fondsdatensatz | `fund` | Nein | `header.badges` — Chips neben dem Titel des Datensatzes<br />`header.actions` — Schaltflächen im Kopfbereich des Datensatzes<br />`overview.top` — Über den Spenden des Fonds<br />`overview.details` — Schlüssel-Wert-Details unter dem Fondsnamen<br />`overview.bottom` — Unter den Spenden des Fonds | — |
| `fund.edit` | Fonds bearbeiten | `fund` | Ja | `fields.extra` — Eingaben nach den eingebauten Fondsfeldern | — |
| `donationBatch.overview` | Spendenstapel | `donationBatch` | Nein | `header.actions` — Schaltflächen im Kopfbereich des Stapels<br />`summary.top` — Über den Spenden des Stapels<br />`summary.bottom` — Unter den Spenden des Stapels | — |
| `donation.edit` | Spende bearbeiten | `donation` | Ja | `fields.extra` — Eingaben nach den eingebauten Spendenfeldern | — |
| `campaign.overview` | Kampagnendatensatz | `campaign` | Nein | `header.badges` — Chips neben dem Titel des Datensatzes<br />`header.actions` — Schaltflächen im Kopfbereich des Datensatzes<br />`overview.top` — Über dem Zusagenfortschritt<br />`overview.bottom` — Unter dem Zusagenfortschritt | — |
| `campaign.edit` | Kampagne bearbeiten | `campaign` | Ja | `fields.extra` — Eingaben nach den eingebauten Kampagnenfeldern | — |
| `plan.overview` | Gottesdienstplan | `plan` | Nein | `header.badges` — Chips neben dem Titel des Datensatzes<br />`header.actions` — Schaltflächen im Kopfbereich des Datensatzes<br />`overview.top` — Über den Positionen und Teams des Plans<br />`overview.bottom` — Unter den Positionen und Teams des Plans | — |
| `task.overview` | Aufgabe | `task` | Nein | `header.badges` — Chips neben dem Titel des Datensatzes<br />`header.actions` — Schaltflächen im Kopfbereich des Datensatzes<br />`details.extra` — Zusätzliche Zeilen in den Aufgabendetails<br />`overview.bottom` — Unter dem Aufgabenverlauf | — |
| `task.edit` | Aufgabe bearbeiten | `task` | Ja | `fields.extra` — Eingaben nach den eingebauten Aufgabenfeldern | — |
| `dashboard` | Dashboard | — | Nein | `top` — Über den Dashboard-Karten<br />`sections` (Abschnitts-Slot) — Karten unter den Dashboard-Karten; geben Sie jeder Karte eine ID, um sie mit `custom:<id>` anzuordnen<br />`bottom` — Unter den Dashboard-Karten | `plans`, `tasks`, `groups` |
| `event.overview` | Veranstaltung | `event` | Nein | `header.actions` — Schaltflächen im Kopfbereich der Veranstaltung<br />`details.extra` — Zusätzliche Zeilen in den Veranstaltungsdetails<br />`overview.bottom` — Unter den Veranstaltungsdetails | — |
| `registrations.overview` | Veranstaltungsanmeldungen | `event` | Nein | `header.actions` — Schaltflächen im Kopfbereich der Anmeldungen<br />`summary.top` — Über der Anmeldeliste<br />`summary.bottom` — Unter der Anmeldeliste | — |

Nur Bildschirme mit eingebauten Abschnitten (oder einem Abschnitts-Slot) akzeptieren `sections`. Bei den übrigen ist das ein Fehler statt eines stillen Leerlaufs.

### Tabellen

| Tabellen-ID | Tabelle | Zeilen | Eingebaute Spalten-IDs |
|---|---|---|---|
| `people.directory` | Personenverzeichnis | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | Gruppen | `group` | `name`, `memberCount`, `actions` |
| `group.members` | Gruppenmitglieder | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | Fonds | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | Spenden des Fonds | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | Spendenstapel | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | Spenden im Stapel | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | Spenden der Person | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | Kampagnen | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | Aufgaben | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | Gottesdienstpläne | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | Veranstaltungsanmeldungen | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### Symbole {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## Prüfen und testen

Prüfen Sie vor dem Veröffentlichen (oder bevor Sie von einer KI geschriebenes JSON an einen Administrator geben). Beheben Sie jeden **Fehler** (das Veröffentlichen wird dann blockiert) und jede **Warnung**.

```bash
# CLI (installed with the package)
npx churchapps-customizations validate my-pack.json            # human-readable, exits 1 on errors
npx churchapps-customizations validate my-pack.json --strict   # also fails on warnings
npx churchapps-customizations validate my-pack.json --json     # full result + impact summary
```

```ts
import { validateCustomizationManifest, summarizeManifestImpact } from "@churchapps/customizations";

const result = validateCustomizationManifest(JSON.parse(text));
// { valid, errors: [{ path, message, severity }], warnings: [...] }
for (const e of result.errors) console.log(`${e.path}: ${e.message}`);
// e.g. screens['person.overview'].slots['identity.actions'][0].url: host "evil.com" isn't in allowedHosts; add "evil.com" to the manifest's "allowedHosts"

console.log(summarizeManifestImpact(manifest, previousVersion).summaryLines);
// ["+3 custom fields on Person", "Customizes Person record (10 blocks in 4 slots, section layout)", "People directory table: +2 columns", ...]
```
