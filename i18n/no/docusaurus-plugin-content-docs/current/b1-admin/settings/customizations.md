---
title: "Tilpasninger"
description: "Skriv en tilpasningspakke for B1 Admin: én JSON-fil som legger til egendefinerte felt på alle ChurchApps-objekter og plasserer dem på skjermer, skjemaer og tabeller."
---

# Tilpasninger

<YouTube id="F22CIuyo8zg" title="Bygge dine egne tilpasninger i B1" />

En kirkelig tilpasning er **én JSON-fil** (en «pakke»). I den ene filen definerer du:

1. **Egendefinerte felt** på alle ChurchApps-objekter (personer, grupper, fond, gaver, kampanjer, arrangementer med mer), under `objects.<objectType>.fields`.
2. **Alle steder feltene vises**: merker, detaljer og kort på profilskjermer, felt i redigeringsskjemaer, innebygde skjemaer og dialogbokser, tabellkolonner, og knapper som åpner lenker eller kopierer verdier.

Å skrive en pakke krever ingen kode, ingen utrulling og ingen oppdatering av appen. Du limer inn eller laster opp JSON-en under **Innstillinger → Tilpasninger** (eller laster inn en startpakke og redigerer den). B1Admin validerer pakken med `@churchapps/customizations` og publiserer den ikke før alle feil er rettet. Hver feil rapporteres med nøyaktig JSON-sti. Pakker lagres i menighetens database med versjonshistorikk og tilbakerulling med ett klikk.

Seksjonen Tilpasninger erstattet den eldre seksjonen **Egendefinerte felt**, og menighetenes eksisterende personfelt ble flyttet til en pakke som heter **Egendefinerte personfelt** (`legacy-person-fields`). Den samme seksjonen inneholder også listen **Titler**. Se [Egendefinerte felt](./custom-fields.md) for begge.

> ### Kjernereglen: Felt definert i JSON vises aldri automatisk
>
> Når du deklarerer et felt i `objects.<entity>.fields`, opprettes bare lagringen for det. Ingenting vises før du plasserer feltet. Legg hvert felt eksplisitt der du vil se eller redigere det:
>
> | For å... | Plasser feltet i... |
> |---|---|
> | Vise det på en post | En plass på oversiktsskjermen, f.eks. `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | Redigere det sammen med posten | En plass på redigeringsskjermen: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | Redigere det direkte på postsiden | En `form`-blokk i et kort, en `inlineEdit`-blokk, eller en `openModal`-handling som inneholder et skjema |
> | Vise det i en liste | En kolonne i `tables.<tableId>`, f.eks. `people.directory`, `funds.list`, `groups.list` |
> | Bruke det i en lenke eller knapp | En `{custom.<key>}`-mal i en `action` (`openUrl`, `copyToClipboard`, `navigate`) |
>
> Et felt du deklarerer, men aldri plasserer, lagres og beholdes, men er usynlig. Det er med vilje: du bestemmer nøyaktig hva hver skjerm viser.

Denne veiledningen er selvstendig: [reglene](#rules), [tre komplette eksempler](#example-1-background-checks) du kan kopiere, og en full [referanse](#top-level-manifest-customizationmanifest) for alle skjermer, plasser, tabeller, blokker, felt, handlinger, ikoner og funksjoner. Et JSON Schema for autofullføring i editoren publiseres på `@churchapps/customizations/schema/customization.v1.schema.json`.

---

## Skrive en pakke {#writing-a-pack}

1. **Velg en id og et navn.** `id` er en fast slug (`grace-child-safety`). `name` er det administratorene ser.
2. **Deklarer feltene dine** under `objects.<objectType>.fields`, hver med en fast `key` (`bg_check_status`), en `label` og en `type`.
3. **Plasser hvert felt.** For hvert felt bestemmer du hvor det **redigeres** (en plass på redigeringsskjermen, eller et innebygd `form`) og hvor det **vises** (merker, detaljer, kort, tabellkolonner). Se tabellen over.
4. **Valider.** Lim JSON-en inn under **Innstillinger → Tilpasninger → Legg til pakke**. Feil og advarsler vises mens du skriver, hver med JSON-sti. Du kan også kjøre `npx churchapps-customizations validate my-pack.json --strict`.
5. **Publiser**, og åpne deretter en post for å kontrollere den. Du kan redigere og publisere på nytt når som helst. Alle versjoner beholdes, og **Historikk** ruller tilbake med ett klikk. Hvis en pakke noen gang ødelegger en skjerm, slår du på **Sikker modus** under Innstillinger → Tilpasninger for å pause alle pakker i nettleseren din.

Start fra ett av eksemplene nedenfor eller en innebygd startpakke (**Last inn startpakke** i editoren), i stedet for en tom fil.

### Bruke en KI-assistent {#using-an-ai-assistant}

Fordi pakker følger et strengt og fullt dokumentert skjema, kan en KI-assistent skrive eller oppdatere en pakke for deg. Gi den denne siden (kopier teksten, eller adressen hvis assistenten kan surfe på nettet), og beskriv hva du vil ha med vanlige ord, for eksempel: *«Bruk denne veiledningen til å skrive en B1Admin-tilpasningspakke som legger til et T-skjortestørrelsesfelt på personer, lar oss redigere det i redigeringsskjemaet for personer, og viser det som en kolonne i personkatalogen.»* For å endre en eksisterende pakke bruker du **Last ned .json** i Innstillinger → Tilpasninger og gir assistenten den filen også.

Lim svaret inn i editoren. B1Admin validerer det som enhver annen pakke, så hvis assistenten gjorde noe feil, ser du nøyaktig hvilken sti som må rettes (eller du kan lime feilmeldingene tilbake til assistenten). Minn den på kjernereglen hvis et felt den deklarerte ikke vises noe sted.

---

## Eksempel 1: Bakgrunnssjekk {#example-1-background-checks}

Personfelt for status, dato og søkerid for bakgrunnssjekk. En statusmerke på personprofilen, en knapp som åpner sjekken i Protect My Ministry, et kort for **Barnesikkerhet** med et innebygd skjema for å oppdatere verdiene, og en kolonne for **Bakgrunnssjekk** i personkatalogen.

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

Hvor hvert felt ligger:

| Felt | Redigeres i | Vises i |
|---|---|---|
| `bg_check_status` | Skjemaet på kortet Barnesikkerhet | Statusmerket på identitetskortet, varselet for utløpt sjekk, kolonnen **BG Check** |
| `bg_check_date` | Skjemaet på kortet Barnesikkerhet | Kolonnen **BG Check Date** (av som standard; brukerne slår den på i kolonnevelgeren) |
| `pmm_applicant_id` | Skjemaet på kortet Barnesikkerhet | Lenken til knappen **View Background Check** |

## Eksempel 2: GL-kontokoder for fond {#example-2-fund-gl-account-codes}

Fondfelt for en hovedbokkode, en avdeling og et flagg for begrenset fond. Felt på redigeringsskjemaet for fond, et detaljrutenett og merker på fondssiden, en knapp **Kopier GL-kode**, og tre kolonner i fondslisten.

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

## Eksempel 3: Detaljer for smågruppe {#example-3-small-group-details}

Gruppefelt for et møterom, barnepass og en lenke til studiemateriell. Felt på redigeringsskjemaet for grupper, en merke og et kort **Gruppedetaljer** på gruppesiden (plassert før medlemslisten), og en kolonne **Rom** i grupplisten.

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

### Innebygde startpakker {#built-in-starter-packs}

`STARTER_PACKS` inneholder tolv komplette pakker. Hver validerer uten feil og uten advarsler, og hver plasserer alle feltene den deklarerer. Last inn en av dem fra **Last inn startpakke** i editoren for å lese den eller tilpasse den:

| Pakke-id | Hva den gjør |
|---|---|
| `background-checks` | Personfelt `bg_check_status`, `bg_check_date` og `pmm_applicant_id`. Legger til en statusmerke, betingede knapper **View** og **Order Background Check**, et varsel om fornyelse etter 700 dager, et innebygd kort for **Child Safety & Screening** med skjema, og en kolonne **BG Check** i personkatalogen. |
| `accounting-gl-codes` | Fondfelt `gl_account_code`, `restricted_fund` og `department`. Legger til felt på redigeringsskjemaet for fond, merker og detaljer på fondssiden, og kolonner i fondslisten. |
| `small-group-details` | Gruppefelt `childcare_provided`, `curriculum_url` og `meeting_notes`. Legger til felt på redigeringsskjemaet for grupper, en merke, en knapp for å kopiere lenken og et detaljkort på gruppesiden, og kolonner i grupplisten. |
| `pastoral-care` | Personfelt `baptism_date`, `salvation_date`, `care_priority` og `pastoral_shepherd`. Legger til felt på redigeringsskjemaet for personer, en merke for omsorgsprioritet og et kort **Pastoral Care** på personsiden. |
| `kids-medical` | Personfelt `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` og `emergency_contact_phone`. Legger til felt på redigeringsskjemaet for personer, en merke og et varsel for **Allergies**, en knapp **Call Emergency Contact**, et kort **Medical & Emergency**, og kolonner for allergier og nødtelefon i personkatalogen. |
| `guest-follow-up` | Personfelt `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` og `next_steps`. Legger til felt på skjemaene for å legge til person og redigere, en menyen **Follow Up** (ring, e-post og en dialog **Log Follow-Up**), et påminnelsesvarsel, et kort **Guest Follow-Up**, og kolonner for første besøk og oppfølging i personkatalogen. |
| `volunteer-onboarding` | Personfelt `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` og `volunteer_agreement_signed`. Legger til felt på redigeringsskjemaet for personer, et kort med fremdrift for oppstart, en egendefinert visning **Volunteer Profile** med et hurtigredigeringsskjema, og kolonner for ferdigheter og T-skjortestørrelse i personkatalogen. |
| `membership-leadership` | Personfelt `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` og `leadership_term_end`. Gir nytt navn til navneprefikset **Title**, legger til felt på redigeringsskjemaet for personer, en merke for rolle, varsler om utløpende verv, et kort **Membership & Leadership**, og kolonner for medlem siden og rolle i personkatalogen. |
| `giving-statements` | Personfelt `statement_delivery`, `statement_email` og `statement_addressee`, og gavefelt `in_kind_item` og `receipt_requested`. Legger til felt på redigeringsskjemaene for personer og gaver, innstillinger for oppgaver og handlinger for giveridentifikasjon på personens giving-side, og kolonner i tabellene for personkatalogen, gavebatcher og personens gaver. |
| `batch-deposits` | Gavebatchfelt `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` og `reconciled`. Legger til en dialog **Record Count & Deposit**, statistikk for talt/registrert/differanse og avviksvarsler på batchsiden, innskuddskolonner i batchlisten, og et kort **Offering Counting Checklist** plassert etter Giving på dashbordet. |
| `service-plan-production` | Plan-felt `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` og `production_notes`. Legger til merker, en dialog **Production Details**, et kort **Sermon** med redigering direkte og et kort **Production Notes** på gudstjenesteplanen, og preken-kolonner i planlisten. |
| `task-event-tracking` | Oppgavefelt `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` og `estimated_hours`, og arrangementsfelt `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` og `room_condition_notes`. Legger til oppgavefelt, prioritetsmerker, en innebygd bryter **Acknowledged** og prioritetskolonner i oppgavelisten, pluss en dialog **Setup & Room Check**, oppsettsdetaljer, en vurdering av romtilstand og en statistikkbrikke for forventet oppmøte på arrangementer. |

---

## Regler {#rules}

`validateCustomizationManifest` håndhever alle disse:

1. **Data, ikke kode.** Ingen JavaScript, HTML eller CSS noe sted. Hver dynamisk verdi er et sandkassert **uttrykk** (`showIf`, `expr`) eller en **mal** med `{uttrykk}`-deler.
   - Bruk **`==` og `!=`**. **`===` og `!==` er syntaksfeil.** `==` er strengt, men `null` og en manglende verdi er like (`custom.x == null` er sann når `x` aldri er satt).
   - **Ingen metodekall.** Skriv `lower(s)`, ikke `s.toLowerCase()`; `map(list, x => x.id)`, ikke `list.map(...)`. Bare de [innebygde funksjonene](#built-in-functions) finnes.
2. **Ukjente nøkler er feil, overalt.** Validatoren foreslår den nærmeste gyldige nøkkelen (`unknown field "colour". Did you mean "color"?`).
3. **Bare katalog-id-er.** Skjerm-id-er, plassnavn, seksjons-id-er, tabell-id-er, innebygde kolonne-id-er, ikoner, blokktyper for widgeter, felt og handlinger, og funksjoner må komme fra [katalogene](#catalogs). Skrivefeil er feil, ikke stille ingenting.
4. **Deklarer egendefinerte felt, og plasser dem deretter.** Legg hvert felt under `objects.<objectType>.fields` og les det som `custom.<key>`. Et deklarert felt vises **ingen steder** i B1 Admin før en plass, et skjema, en tabellkolonne eller en handling bruker det, så plasser hvert felt der det redigeres og der det vises. (`memberApp` er atskilt: den legger et personfelt på medlemmets egen profil i B1-appen.) Et `custom.<key>` som ikke er deklarert, er en **advarsel** og ikke en feil, fordi en annen pakke kan deklarere det.
5. **Feltnøkler er faste.** `key` må samsvare med `/^[a-z][a-z0-9_]*$/` (f.eks. `bg_check_status`). Verdier lagres etter nøkkel, så å gi nytt navn til en nøkkel gjør eksisterende data foreldreløs. Endre `label` i stedet.
6. **Bare trygge URL-er.** `openUrl`-handlinger og `url`-maler for `link`/`image` må **starte med en bokstavelig** `https://<vert>`, `mailto:`, `tel:` eller en intern `/sti`. `http://`, `javascript:`, `data:`, `vbscript:`, `file:` og protokollrelative `//vert` avvises. Verten må skrives bokstavelig (ikke `https://{custom.host}/`).
7. **Tillatelsesliste for eksterne verter.** Hver `https://`-vert en mal åpner må være oppført i `allowedHosts` som et rent vertsnavn (`"app.protectmyministry.com"`, uten protokoll, sti eller jokertegn).
8. **Hvert `{uttrykk}` i en URL kodes automatisk.** En verdi som `a/b?c` blir `a%2Fb%3Fc`, så feltdata kan aldri endre målet. Ikke pakk verdier inn i `urlEncode()` i URL-maler; da kodes de to ganger.
9. **Hver blokk har en `type`, unntatt inndata i skjemaer.** Inne i et skjemablokks `fields`, og direkte i **redigeringsskjerm**-plasser, kan et felt skrives som `{ "bind": "custom.key", "input": "select" }`. Ellers må felt ligge inne i `{ "type": "form", "fields": [...] }`. Legg aldri en skjemablokk på en redigeringsskjerm, siden den allerede har et skjema.
10. **Valgmuligheter.** `select`- og `multiSelect`-felt må ha `choices`. `select`-, `multiSelect`- og `radio`-felt må ha `choices`, med mindre de binder et valgfelt som deklarerer dem.
11. **Kort i seksjoner må ha id-er.** Et kort i en seksjonsplass (f.eks. `summary.sections` på `person.overview`) trenger en `id` før `sections.order` kan plassere det som `"custom:<id>"`.
12. **Tillatelser** er strenger på formen `"<Api>.<ContentType>.<Action>"` fra `KNOWN_PERMISSIONS`, f.eks. `"MembershipApi.People.Edit"`. En blokk med `permissions` vises bare for brukere som har alle dem. En ukjent tillatelse er en advarsel, siden ingen bruker vil ha den. `"MembershipApi.Domain.Admin"` utvides til de enkelte tillatelsene ved innlogging og vises aldri blant en brukers tillatelser, så bruk den spesifikke du trenger.
13. **Gyldig `id`.** Pakkens `id` må samsvare med `/^[a-z0-9][a-z0-9-]*$/`, og `engine` må være `1`.

---

## Øverste nivå i manifestet (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| Felt | Påkrevd | Type | Beskrivelse |
|---|---|---|---|
| `engine` | Ja | `1` | Versjon av motoren (`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | Ja | `string` | Pakkens slug, `/^[a-z0-9][a-z0-9-]*$/`. Forblir den samme på tvers av versjoner av pakken. |
| `name` | Ja | `string` | Vises under Innstillinger → Tilpasninger. |
| `description` | Nei | `string` | Hva pakken gjør. |
| `version` | Nei | `string` | Din egen etikett (f.eks. `"1.2.0"`). B1Admin nummererer også hver publisert versjon. |
| `allowedHosts` | Nei | `string[]` | Rene vertsnavn som `https://`-URL-maler kan åpne. |
| `objects` | Nei | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | Egendefinerte felt per objekttype. |
| `screens` | Nei | `{ [screenId]: ScreenCustomization }` | Blokker i plasser, seksjonsoppsett, felttilpasninger og egendefinerte visninger per skjerm. |
| `tables` | Nei | `{ [tableId]: TableCustomization }` | Kolonneendringer per tabell. |
| `$schema` | Nei | `string` | JSON Schema-URL for editorer. Motoren ignorerer den. |

---

## Egendefinerte felt (`objects`) {#custom-fields-objects}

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

| Feltnøkkel | Påkrevd | Beskrivelse |
|---|---|---|
| `key` | Ja | Stabil slug, `/^[a-z][a-z0-9_]*$/`. Må være unik per objekttype. |
| `label` | Ja | Standardetikett overalt der feltet vises. |
| `type` | Ja | En av feltypene nedenfor. |
| `choices` | `select` / `multiSelect` | Hvert valg er enten `"Tekst"` eller `{ "value": "Lagret", "label"?: "Vist", "color"?: "<farge>" }`. Verdiene må være unike. |
| `placeholder`, `helperText` | Nei | Hint i feltene. |
| `defaultValue` | Nei | Startverdi for nye poster. Den må stemme med typen: en boolsk verdi, et tall, en valgverdi, eller en matrise for `multiSelect`. |
| `required` | Nei | Feltet må fylles ut på redigeringsskjermer. |
| `validation` | Nei | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. `pattern` er regex-kildekode (uten skråstreker) på høyst 200 tegn. |
| `permissions` | Nei | `{ view?, edit? }`. Disse er strengere enn objektets [standardtillatelser](#objects-and-native-fields) og håndheves av API-et. |
| `memberApp` | Nei | Bare personfelt. `"view"` viser feltet på medlemmets egen profil i B1-appen; `"edit"` lar medlemmet også endre det, via godkjenningsgruppen for katalogen når menigheten har en. Uten den ser bare ansatte feltet. Medlemmet ser sin egen verdi uansett hva `permissions` sier. Ikke tillatt på `personRef`-, `groupRef`-, `fundRef`- eller `file`-felt. Se [Vise et felt for medlemmer](./custom-fields.md#showing-a-field-to-members). |
| `sort` | Nei | Rekkefølge i generelle feltlister. |

**Feltyper:** `text`, `textarea`, `number` (heltall), `decimal`, `currency`, `boolean`, `date` (lagret som `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (lagrer en post-id), og `file`.

**Eldre feltyper for personer** blir til disse typene ved migrering (`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`** er kildekoden til et JavaScript-regulært uttrykk (uten skråstreker eller flagg, høyst 200 tegn). Mønstre som kan gi katastrofal backtracking, avvises: en gjentatt gruppe som inneholder en annen repetisjon eller `|`, som `(a+)+`, `([a-z]+)*` eller `(\w+\s?)+`. Skriv `^\w+(\s\w+)*$` i stedet for `^(\w+\s?)+$`.

Når du publiserer en pakke, opprettes eller oppdateres feltene. De vises bare der pakken plasserer dem (se [kjernereglen](#kjernereglen-felt-definert-i-json-vises-aldri-automatisk)). Å fjerne et felt fra en pakke arkiverer feltet. Lagrede verdier slettes aldri.

---

## Skjermer (`screens`) {#screens-screens}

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

- **`slots`**: kobler et plassnavn til en matrise med blokker. Plasser som et manifest ikke fyller, vises ikke. Se [Skjermer, plasser og seksjoner](#screens-slots-and-sections) for alle plasser.
- **`sections`**: `order` lister innebygde seksjons-id-er og `custom:<cardId>`-id-er i den rekkefølgen de skal vises. Seksjoner du ikke lister, beholder sin opprinnelige rekkefølge etter de listede. `hidden` fjerner seksjoner og `labels` gir dem nytt navn. Bare `person.overview`, `group.overview` og `dashboard` har seksjoner; `sections` ellers er en feil.
- **`fieldOverrides`** (**bare redigeringsskjermer**, f.eks. `person.edit`): nøkles av en innebygd feltsti (`"person.membershipStatus"`) eller `"custom.<key>"`. Hver overstyring er `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`. Et felt kan ikke være både skjult og påkrevd. Oversiktsskjermer har ikke et innebygd skjema å endre, så `fieldOverrides` der er en feil.
- **`customViews`**: detaljsider som åpnes på `?view=custom:<id>`, hver med `{ id, label, icon?, permissions?, blocks }`. De er tilgjengelige på `person.overview` og `group.overview`.

**Redigeringsskjermer** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) legger inndata i plasser inne i det innebygde skjemaet, så de lagres sammen med det. På oversiktsskjermer samler du verdier med en `form`-blokk, en `inlineEdit`-blokk eller en `openModal`-handling som inneholder et skjema.

---

## Blokker {#blocks}

Hver blokk godtar disse **felles nøklene**:

| Nøkkel | Beskrivelse |
|---|---|
| `id` | Bokstaver, sifre, `-` og `_`. Må være unik på en skjerm. Påkrevd for kort som `sections.order` plasserer. |
| `showIf` | Uttrykk. Blokken vises bare når det er sant. |
| `permissions` | `string[]`. Brukeren må ha alle dem. |
| `grid` | `{ xs?, sm?, md?, lg? }`, hver 1–12 (MUI-rutenettkolonner). |

### Visningswidgeter {#display-widgets}

`{ "type": "<widget>", "bind": "<sti>" }` eller `{ "type": "<widget>", "expr": "<uttrykk>" }`. Nøyaktig én av `bind` og `expr` er påkrevd. `link` og `image` kan bare bruke `url`.

| Widget | Viser | Ekstra nøkler |
|---|---|---|
| `text` | Ren tekst | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | En fargelagt brikke | `colorMap` (verdi → farge), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | En lokalisert dato | |
| `relativeDate` | «for 3 dager siden» / «om 2 uker» | |
| `age` | Alder i år fra en dato | |
| `currency` | Et pengebeløp | |
| `number` | Et formatert tall | |
| `percent` | Prosentpoeng: `42` vises som `42%` (ikke en brøk fra 0–1) | |
| `boolean` | Ja / Nei | `trueLabel`, `falseLabel` |
| `email` | En `mailto:`-lenke | `copyable` |
| `phone` | En `tel:`-lenke | `copyable` |
| `link` | En lenke | `url` (URL-mal) eller en bundet `url`-verdi; `target` |
| `tagList` | Brikker for en matrise eller kommaseparert tekst | `colorMap`, `defaultColor`, `variant` |
| `rating` | Stjerner | `max` |
| `progress` | En fremdriftslinje | `max` (standard 100) |
| `image` | Et bilde | `url` eller en bundet verdi. En bildeadresse fra en `expr` lastes bare fra en intern `/sti` eller en `https://`-vert i `allowedHosts`. |
| `markdown` | Gjengitt Markdown (renset) | |
| `entityLink` | En lenke til en post etter id | `entityType` (påkrevd) |

Hver widget godtar også `label` (vises som bildetekst, eller som nøkkelen i et `keyValueGrid`) og `emptyText` (vises når verdien er tom). Et `file`-felt vises som en lenke til den opplastede filen (standardwidgeten er `link`). En `link` som **binder** et `url`-egendefinert felt (i stedet for en `url`-mal), åpner hvilken som helst `https://`-adresse feltet inneholder. Vertslisten gjelder bare for URL-maler skrevet i manifestet, og B1Admin avviser fortsatt ikke-https-verdier ved kjøring.

**Farger:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### Layoutblokker {#layout-blocks}

| Type | Nøkler | Merknader |
|---|---|---|
| `card` | `title`?, `subtitle`? (maler), `icon`?, `children` | Et kort med tittel. I en seksjonsplass må det ha en `id`. |
| `grid` | `spacing`?, `children` | Barn bruker sine egne `grid`-spenn. |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (1–4), `items` | `items` inneholder visningswidgeter. Hvert elements `label` er nøkkelen. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | En KPI-brikke. |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title` og `text` er maler. |
| `divider` | `label`? | |

### Interaktive blokker {#interactive-blocks}

| Type | Nøkler | Merknader |
|---|---|---|
| `action` | Se [Handlinger](#actions-links--buttons). | En knapp eller lenke. |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | En rad med knapper, eller en meny. |
| `form` | `title`?, `submitLabel`?, `fields` | Et innebygd skjema som lagrer de bundne verdiene til den gjeldende posten. `fields` kan bare inneholde inndata. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | Viser én verdi med en blyantknapp for å redigere den på stedet. |

### Inndata {#inputs}

`{ "bind": "custom.key", "input": "<input>" }` inne i `form.fields` eller en plass på redigeringsskjermen. Skriv `{ "type": "input", ... }` for en eksplisitt inndatablokk.

| Nøkkel | Beskrivelse |
|---|---|
| `input` | En av inndatatypene nedenfor. Kan utelates når `bind` peker på et felt som er deklarert i pakken eller et innebygd felt: da velges standarden etter feltype (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... se `DEFAULT_INPUT_FOR_FIELD_TYPE`). Påkrevd for `heading`, `divider`, `infoText` og udeklarerte felt. |
| `bind` | Verdistien inndataen redigerer: `custom.<key>` eller et redigerbart innebygd felt, f.eks. `person.contactInfo.email`. Brukes ikke av `heading`, `divider` eller `infoText`. Skrivebeskyttede innebygde felt kan ikke bindes. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | Standard fra det bundne feltets definisjon. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | Mal for `heading` og `infoText`, eller den fulle samtykketeksten for en `consentCheckbox` (atskilt fra den korte `label`en). |
| `min`, `max`, `step` | For `number`, `slider` og `rating`. |

**Inndatatyper:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, og de bare-layout-typene `heading`, `divider` og `infoText`.

En inndata som ikke passer til feltets type, er en advarsel, for eksempel en `date`-inndata bundet til et `boolean`-felt. Booleske felt tar `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select` eller `radio`. `personRef`-felt tar `personLookup`, `groupRef` tar `groupLookup`, og `fundRef` tar `fundLookup`.

---

## Handlinger (lenker og knapper) {#actions-links--buttons}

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

| `action` | Påkrevde nøkler | Oppførsel |
|---|---|---|
| `openUrl` | `url` | Fyller inn URL-malen (hvert `{uttrykk}` kodes for URL), sjekker den med `isSafeActionUrl` og åpner den. `target` er `_blank` (åpnes med `rel="noopener noreferrer"`) eller `_self`. |
| `navigate` | `to` | Navigasjon i appen til en stimal som starter med en enkelt `/`, f.eks. `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | Kopierer den fylte malen og viser en bekreftelse. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | Åpner en dialogboks med vilkårlige blokker, inkludert et `form`. |
| `startWorkflow` | `workflowId` | Melder den gjeldende personen på en arbeidsflyt. Fungerer bare på personskjermer og i personers tabeller. |
| `triggerWebhook` | `webhookKey` | Sender en `customization.action`-hendelse med den gjeldende posten til webhooken hvis id eller navn er `webhookKey` (**Innstillinger → Utvikler → Webhooks**). Den kjøres gjennom serveren, så ingen hemmeligheter når nettleseren. Den trenger en post, så den er ikke tillatt på `dashboard`. |

Andre nøkler: `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon`; `icon` krever `icon`), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` (fra [Ikoner](#icons)), og `confirm` (`{ title, message, confirmLabel? }`, der `message` er en mal). En nøkkel som hører til en annen handlingstype er en feil, f.eks. `to` på en `openUrl`.

**URL-regler:**

| URL starter med | Tillatt? |
|---|---|
| `https://<bokstavelig vert>` | Ja, hvis verten står i `allowedHosts` |
| `mailto:`, `tel:` | Ja |
| `/sti` (i appen) | Ja |
| `{uttrykk}` (uten bokstavelig prefiks) | Nei. Målet kan ikke kontrolleres. |
| `https://{uttrykk}` | Nei. Verten må være bokstavelig. |
| `http://`, `//vert`, `javascript:`, `data:`, `vbscript:`, `file:`, eller noe annet | Nei |
| Alt som inneholder `\` (f.eks. `/\evil.com`, `/foo\bar`) | Nei. Nettlesere leser `\` som `/`. |
| `https://bruker:passord@vert` | Nei |

---

## Tabeller (`tables`) {#tables-tables}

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

- **`mode: "patch"`** (standard) beholder de innebygde kolonnene. List en **innebygd kolonne-id** for å overstyre dens `label`, `display`, `width`, `align`, `sortable` eller `hidden`, eller for å flytte den. List en **ny id** med `bind` eller `expr` for å legge til en kolonne. Nye kolonner legges til før de avsluttende systemkolonnene (`edit`, `actions`, `deleteOption`), med mindre `before`/`after` plasserer dem. Flyttinger kjøres i listerekkefølge og kan vise til kolonner som legges til senere i listen.
- **`mode: "replace"`** viser nøyaktig de listede kolonnene i den listede rekkefølgen. En listet innebygd id beholder sin opprinnelige gjengivelse. `before` og `after` ignoreres.
- **Kolonnenøkler:** `id`, `label`, `bind` | `expr`, `display` (en hvilken som helst visningswidget; standard er widgeten for det bundne feltet, så et bundet `select` blir en `badge` og et bundet `boolean` blir `boolean`), `colorMap` / `defaultColor` (`badge` / `tagList`), `url` + `target` (`link`), `trueLabel` / `falseLabel` (`boolean`), `max` (`rating` / `progress`), `entityType` (`entityLink`), `width` (piksler eller en CSS-lengde som `"120px"` eller `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (fjernes helt), `defaultVisible` (`false` betyr at den tilbys i kolonnevelgeren, men er av som standard), `before` / `after`, `permissions`, og `exportable` (tas med i CSV-eksport; standard er sann).
- **Radomfang:** `row` (og objektnavnet, f.eks. `person`, som er samme post), `custom` (radens egendefinerte verdier), `user` og `church`.
- Brukere kan fortsatt vise og skjule kolonner selv. **Tilbakestill til menighetens standard** går tilbake til manifestets oppsett.

---

## Uttrykk og maler {#expressions--templates}

### Navn i omfang {#names-in-scope}

| Hvor | Navn |
|---|---|
| Skjerm med en post (f.eks. `person.overview`) | `<objectType>` (f.eks. `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| Tabeller (kolonner, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user` er den innloggede brukeren (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). `church` er den gjeldende menigheten (`church.id`, `church.name`, `church.subDomain`). Å lese et ukjent navn er en feil. Å lese en ukjent innebygd sti (f.eks. `person.contactInfo.emial`) er en advarsel.

### Syntaks {#syntax}

- Literaler: `'tekst'`, `"tekst"`, `12`, `1.5`, `true`, `false`, `null`, matriser `[a, ...b]` og objekter `{ a: 1, ...c }`.
- Stier: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- Operatorer: `!`, unært `-`, `*`, `/`, `%`, `+` (legger sammen tall, ellers setter sammen tekst), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :`, og parenteser. `<`, `>`, `<=` og `>=` er `false` når en av sidene er tom (`null`, manglende, `''`), så `age(person.birthDate) < 18` er usann for noen uten fødselsdato.
- Lambdaer: `x => x.id` og `(x, i) => i`. De fungerer bare som argumenter til `map`, `filter` og `find`.
- Ikke tillatt: `===`, `!==`, `=`, metodekall, `__proto__`, `prototype` og `constructor`. Uttrykk begrenses til 200 nivåer med nøsting og 2 000 tegn.
- Hver evaluering har et budsjett: 10 000 steg, 200 nivåer med nøsting ved kjøring (inkludert rekursjon gjennom lambdaer), 50 000 tegn med bygget tekst og lister på 5 000 elementer. Et uttrykk som overskrider det feiler, og det skjuler en `showIf`-blokk i stedet for å fryse skjermen.

### Maler {#templates}

Tekstegenskaper bygger inn uttrykk i klammeparenteser: `"Sist sjekket {formatDate(custom.bg_check_date)}."`. Disse egenskapene er maler: alert `title` og `text`, card `title` og `subtitle`, stat `helperText`, `text` i `heading` / `infoText` / `copyToClipboard`, modal `title`, confirm `message`, `url` og `to`. Manglende verdier vises som tom tekst. I `url` og `to` kodes hver verdi for URL.

### Innebygde funksjoner {#built-in-functions}

| Funksjon | Beskrivelse |
|---|---|
| `daysSince(date)` | Hele dager fra `date` til i dag (`null` hvis tom). |
| `daysUntil(date)` | Hele dager fra i dag til `date`. |
| `age(date)` | Hele år siden `date`, f.eks. `age(person.birthDate)`. `null` hvis tom, ugyldig eller i fremtiden. |
| `yearsSince(date)` | Hele år som er gått siden `date`, f.eks. `yearsSince(custom.baptism_date)`. `null` hvis tom; negativ for fremtidige datoer. |
| `today()` | Dagens lokale dato som `'YYYY-MM-DD'`. |
| `formatDate(date, format?)` | `short` (standard), `long`, `iso`, `monthDay`, `monthYear` eller `dateTime`. Verdier på `YYYY-MM-DD` (og API-ets form ved midnatt UTC, `YYYY-MM-DDT00:00:00.000Z`) er lokale datoer, så de forskyves aldri med en dag. |
| `formatCurrency(amount, code?)` | f.eks. `$1,234.50` (standard `USD`). |
| `formatNumber(n, decimals?)` | f.eks. `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | Tekstens store/små bokstaver og mellomrom. |
| `concat(a, b, ...)` | Sammenslått tekst. Hvis første argument er en matrise, returneres én samlet matrise. |
| `coalesce(a, b, ...)` | Den første verdien som ikke er `null`, manglende eller `''`. |
| `includes(listOrText, value)` | Medlemskaps- eller delstrengtest. |
| `len(v)` | Lengden på en liste eller tekst, eller antall nøkler i et objekt. Listefunksjoner godtar også en JSON-kodet liste, som en rå `multiSelect`-verdi `'["a","b"]'`. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | Hjelpefunksjoner for lister. `find` returnerer `null` når ingenting passer. |
| `join(list, sep?)`, `split(text, sep?)` | Standard skilletegn er `', '` for `join` og `','` for `split` (deler trimmes). |
| `replace(text, search, replacement)` | Erstatter hver forekomst. Ren tekst, ikke regex. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min` og `max` godtar også en liste. |
| `toNumber(v)`, `toString(v)` | `toNumber` returnerer `null` når verdien ikke er et tall. `toString` gjør `null` om til `''`. |
| `urlEncode(v)` | `encodeURIComponent`. Ikke nødvendig i URL-maler. |
| `isEmpty(v)`, `isNotEmpty(v)` | Tom betyr `null`, manglende, blank tekst, `[]` eller `{}`. |

### Vanlige mønstre {#common-patterns}

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## Kombinere pakker {#combining-packs}

En menighet kan aktivere flere pakker, for eksempel *Bakgrunnssjekk*, *Regnskap GL-kontoer* og en menighetsspesifikk overstyringspakke. `mergeCustomizationManifests` kombinerer dem i den lagrede rekkefølgen, og senere pakker vinner konflikter:

- `allowedHosts` slås sammen (union).
- **Felt** slås sammen etter `key`, og den senere definisjonen erstatter den tidligere.
- **Plasser** settes sammen: hver pakkes blokker legges til på slutten.
- **`sections`**: en senere `order` erstatter en tidligere, `hidden`-lister kombineres, og `labels` slås sammen.
- **`fieldOverrides`** slås sammen egenskap for egenskap.
- **`customViews`** slås sammen etter `id`.
- **Tabeller** i `patch`-modus settes sammen kolonne for kolonne, så en senere pakke kan skjule eller flytte en kolonne en tidligere pakke la til. En senere `replace`-tabell forkaster tidligere kolonner. `defaultSort` tar den siste verdien som er gitt. `rowActions` samles opp og erstattes etter `id`.

---

## Kataloger {#catalogs}

### Objekter og innebygde felt {#objects-and-native-fields}

| Objekttype | Etikett | Standardtillatelse for visning / redigering | Innebygde felt (`*` = skrivebeskyttet) |
|---|---|---|---|
| `person` | Person | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Husstand | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Gruppe | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Gruppemedlem | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Fond | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Gave | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Gavebatch | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Kampanje | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Arrangement | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | Plan | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Oppgave | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Sang | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Menighetsenhet | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### Skjermer, plasser og seksjoner {#screens-slots-and-sections}

| Skjerm-id | Skjerm | Post | Redigeringsskjerm | Plasser | Innebygde seksjoner |
|---|---|---|---|---|---|
| `person.overview` | Personpost | `person` | Nei | `identity.header` — Under personens navn i identitetskortet<br />`identity.badges` — Brikker ved siden av medlemsstatus i identitetskortet<br />`identity.details` — Ekstra rader i identitetskortets kontaktdetaljer<br />`identity.actions` — Knapper nederst i identitetskortet<br />`summary.top` — Over oppsummeringskortene (varsler, bannere)<br />`summary.sections` (seksjonsplass) — Kort blant oppsummeringsseksjonene; gi hvert kort en id for å sortere det med `custom:<id>`<br />`summary.bottom` — Under oppsummeringskortene | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />Støtter `customViews` |
| `person.edit` | Rediger person | `person` | Ja | `before.name` — Inndata over navnefeltene<br />`after.contact` — Inndata etter kontaktfeltene<br />`after.demographics` — Inndata etter medlemsstatus, fødselsdato, kjønn og andre demografiske felt<br />`custom.sections` — Ekstra kort med inndata på slutten av skjemaet<br />`actions` — Knapper ved siden av Lagre / Avbryt | — |
| `person.create` | Legg til person | `person` | Ja | `fields.extra` — Inndata etter de innebygde felta for navn og e-post | — |
| `person.giving` | Personens giving | `person` | Nei | `header.actions` — Knapper i giving-overskriften<br />`summary.top` — Over listen over gaver<br />`summary.bottom` — Under listen over gaver | — |
| `group.overview` | Gruppepost | `group` | Nei | `header.badges` — Brikker ved siden av postens tittel<br />`header.actions` — Knapper i postoverskriften<br />`overview.top` — Over gruppeoversikten<br />`overview.sections` (seksjonsplass) — Kort blant oversiktsseksjonene; gi hvert kort en id for å sortere det med `custom:<id>`<br />`overview.bottom` — Under gruppeoversikten | `members`, `sessions`, `calendar`, `health`, `notes`<br />Støtter `customViews` |
| `group.edit` | Rediger gruppe | `group` | Ja | `fields.extra` — Inndata etter de innebygde gruppefeltene<br />`custom.sections` — Ekstra kort med inndata på slutten av skjemaet | — |
| `fund.overview` | Fondspost | `fund` | Nei | `header.badges` — Brikker ved siden av postens tittel<br />`header.actions` — Knapper i postoverskriften<br />`overview.top` — Over fondets gaver<br />`overview.details` — Nøkkel/verdi-detaljer under fondets navn<br />`overview.bottom` — Under fondets gaver | — |
| `fund.edit` | Rediger fond | `fund` | Ja | `fields.extra` — Inndata etter de innebygde fondfeltene | — |
| `donationBatch.overview` | Gavebatch | `donationBatch` | Nei | `header.actions` — Knapper i batchoverskriften<br />`summary.top` — Over batchens gaver<br />`summary.bottom` — Under batchens gaver | — |
| `donation.edit` | Rediger gave | `donation` | Ja | `fields.extra` — Inndata etter de innebygde gavefeltene | — |
| `campaign.overview` | Kampanjepost | `campaign` | Nei | `header.badges` — Brikker ved siden av postens tittel<br />`header.actions` — Knapper i postoverskriften<br />`overview.top` — Over løftefremdriften<br />`overview.bottom` — Under løftefremdriften | — |
| `campaign.edit` | Rediger kampanje | `campaign` | Ja | `fields.extra` — Inndata etter de innebygde kampanjefeltene | — |
| `plan.overview` | Gudstjenesteplan | `plan` | Nei | `header.badges` — Brikker ved siden av postens tittel<br />`header.actions` — Knapper i postoverskriften<br />`overview.top` — Over planens elementer og team<br />`overview.bottom` — Under planens elementer og team | — |
| `task.overview` | Oppgave | `task` | Nei | `header.badges` — Brikker ved siden av postens tittel<br />`header.actions` — Knapper i postoverskriften<br />`details.extra` — Ekstra rader i oppgavedetaljene<br />`overview.bottom` — Under oppgavesamtalen | — |
| `task.edit` | Rediger oppgave | `task` | Ja | `fields.extra` — Inndata etter de innebygde oppgavefeltene | — |
| `dashboard` | Dashbord | — | Nei | `top` — Over dashbordkortene<br />`sections` (seksjonsplass) — Kort blant dashbordkortene; gi hvert kort en id for å sortere det med `custom:<id>`<br />`bottom` — Under dashbordkortene | `plans`, `tasks`, `groups` |
| `event.overview` | Arrangement | `event` | Nei | `header.actions` — Knapper i arrangementets overskrift<br />`details.extra` — Ekstra rader i arrangementets detaljer<br />`overview.bottom` — Under arrangementets detaljer | — |
| `registrations.overview` | Påmeldinger til arrangement | `event` | Nei | `header.actions` — Knapper i påmeldingsoverskriften<br />`summary.top` — Over påmeldingslisten<br />`summary.bottom` — Under påmeldingslisten | — |

Bare skjermer med innebygde seksjoner (eller en seksjonsplass) godtar `sections`. På de andre er det en feil i stedet for en stille ingenting.

### Tabeller {#tables}

| Tabell-id | Tabell | Rader | Innebygde kolonne-id-er |
|---|---|---|---|
| `people.directory` | Personkatalog | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | Grupper | `group` | `name`, `memberCount`, `actions` |
| `group.members` | Gruppemedlemmer | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | Fond | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | Fondets gaver | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | Gavebatcher | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | Gaver i batch | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | Personens gaver | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | Kampanjer | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | Oppgaver | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | Gudstjenesteplaner | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | Påmeldinger til arrangement | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### Ikoner {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## Validere og teste {#validating--testing}

Valider før du publiserer (eller før du gir KI-skrevet JSON til en administrator). Rett hver **feil** (publisering blokkeres) og hver **advarsel**.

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
