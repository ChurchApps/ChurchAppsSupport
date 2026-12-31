---
title: "Personalizzazioni"
description: "Scrivi un pacchetto di personalizzazione per B1 Admin: un unico file JSON che aggiunge campi personalizzati a qualsiasi oggetto di ChurchApps e li inserisce in schermate, moduli e tabelle."
---

# Personalizzazioni

<YouTube id="F22CIuyo8zg" title="Creare le tue personalizzazioni in B1" />

Una personalizzazione della chiesa è **un unico file JSON** (un "pacchetto"). In quel singolo file definisci:

1. **Campi personalizzati** su qualsiasi oggetto di ChurchApps (persone, gruppi, fondi, donazioni, campagne, eventi e altro), sotto `objects.<objectType>.fields`.
2. **Ogni punto in cui quei campi compaiono**: badge, dettagli e riquadri nelle schede dei record, campi nei moduli di modifica, moduli in linea e finestre di dialogo, colonne delle tabelle e pulsanti che aprono link o copiano valori.

Scrivere un pacchetto non richiede codice, nessun rilascio e nessun aggiornamento dell'app. Incolli o carichi il JSON in **Impostazioni → Personalizzazioni** (oppure carichi un pacchetto di esempio e lo modifichi). B1Admin convalida il file con `@churchapps/customizations` e non lo pubblica finché ogni errore non è corretto, segnalando ciascuno con il percorso JSON esatto. I pacchetti vengono salvati nel database della chiesa con cronologia delle versioni e ripristino con un clic.

La sezione Personalizzazioni ha sostituito la vecchia sezione **Campi personalizzati**, e i campi persona già presenti in ogni chiesa sono stati spostati in un pacchetto chiamato **Campi personalizzati persona** (`legacy-person-fields`). Nella stessa sezione si trova anche l'elenco dei **Titoli**; vedi [Campi personalizzati](./custom-fields.md) per entrambi.

> ### La regola fondamentale: i campi definiti nel JSON non compaiono mai automaticamente
>
> Dichiarare un campo in `objects.<entity>.fields` crea solo lo spazio di archiviazione per quel campo. Non appare nulla finché non lo inserisci. Inserisci ogni campo esplicitamente dove vuoi vederlo o modificarlo:
>
> | Per... | Inserisci il campo in... |
> |---|---|
> | Mostrarlo su una scheda | Uno slot della schermata di panoramica, ad esempio `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | Modificarlo insieme alla scheda | Uno slot di una schermata di modifica: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | Modificarlo direttamente nella pagina della scheda | Un blocco `form` dentro un riquadro, un blocco `inlineEdit` o un'azione `openModal` che contiene un modulo |
> | Mostrarlo in un elenco | Una colonna in `tables.<tableId>`, ad esempio `people.directory`, `funds.list`, `groups.list` |
> | Usarlo in un link o in un pulsante | Un modello `{custom.<key>}` in un'`action` (`openUrl`, `copyToClipboard`, `navigate`) |
>
> Un campo dichiarato ma mai inserito viene salvato e conservato, ma resta invisibile. È una scelta deliberata: decidi tu esattamente cosa mostra ogni schermata.

Questa guida è autosufficiente: le [regole](#rules), [tre esempi completi](#example-1-background-checks) che puoi copiare e un [riferimento](#top-level-manifest-customizationmanifest) completo di ogni schermata, slot, tabella, blocco, campo di input, azione, icona e funzione. Uno Schema JSON per il completamento automatico nell'editor è pubblicato in `@churchapps/customizations/schema/customization.v1.schema.json`.

---

## Scrivere un pacchetto {#writing-a-pack}

1. **Scegli un id e un nome.** `id` è uno slug permanente (`grace-child-safety`). `name` è ciò che vedono gli amministratori.
2. **Dichiara i tuoi campi** sotto `objects.<objectType>.fields`, ciascuno con una `key` permanente (`bg_check_status`), una `label` e un `type`.
3. **Inserisci ogni campo.** Per ciascuno, decidi dove viene **modificato** (uno slot di una schermata di modifica o un `form` in linea) e dove viene **mostrato** (badge, dettagli, riquadri, colonne delle tabelle). Vedi la tabella sopra.
4. **Convalida.** Incolla il JSON in **Impostazioni → Personalizzazioni → Aggiungi pacchetto**. Errori e avvisi compaiono mentre scrivi, ciascuno con il proprio percorso JSON. Puoi anche eseguire `npx churchapps-customizations validate my-pack.json --strict`.
5. **Pubblica**, poi apri una scheda per verificarla. Modifica e ripubblica quando vuoi; ogni versione viene conservata e **Cronologia** ripristina con un clic. Se un pacchetto rompe una schermata, attiva la **Modalità sicura** in Impostazioni → Personalizzazioni per sospendere tutti i pacchetti nel tuo browser.

Parti da uno degli esempi qui sotto o da un pacchetto di esempio integrato (**Carica pacchetto di esempio** nell'editor), invece che da un file vuoto.

### Usare un assistente AI {#using-an-ai-assistant}

Poiché i pacchetti seguono uno schema rigoroso e completamente documentato, un assistente AI può scriverne o aggiornarne uno per te. Dagli questa pagina (copia il suo testo oppure il suo indirizzo se l'assistente sa navigare) e descrivi a parole cosa vuoi, per esempio: *"Usando questa guida, scrivi un pacchetto di personalizzazione per B1Admin che aggiunge un campo per la taglia della maglietta alle persone, ci permette di modificarlo nel modulo di modifica della persona e lo mostra come colonna nell'elenco delle persone."* Per modificare un pacchetto esistente, usa **Scarica .json** in Impostazioni → Personalizzazioni e dai all'assistente anche quel file.

Incolla la sua risposta nell'editor. B1Admin la convalida come qualsiasi altro pacchetto, quindi se l'assistente ha sbagliato qualcosa vedrai esattamente quale percorso correggere (oppure puoi incollare di nuovo gli errori all'assistente). Ricordagli la regola fondamentale se un campo che ha dichiarato non compare da nessuna parte.

---

## Esempio 1: Controllo dei precedenti {#example-1-background-checks}

Campi persona per lo stato del controllo dei precedenti, la sua data e l'ID della richiesta. Un badge di stato sulla scheda persona, un pulsante che apre il controllo in Protect My Ministry, un riquadro **Sicurezza dei minori** con un modulo in linea per aggiornare i valori e una colonna **Controllo precedenti** nell'elenco delle persone.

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

Dove vive ogni campo:

| Campo | Modificato in | Mostrato in |
|---|---|---|
| `bg_check_status` | Il modulo del riquadro Sicurezza dei minori | Il badge di identità, l'avviso di scadenza, la colonna **Controllo precedenti** |
| `bg_check_date` | Il modulo del riquadro Sicurezza dei minori | La colonna **Data controllo precedenti** (disattivata per impostazione predefinita; gli utenti la attivano dal selettore delle colonne) |
| `pmm_applicant_id` | Il modulo del riquadro Sicurezza dei minori | Il link del pulsante **Visualizza controllo precedenti** |

## Esempio 2: Codici contabili GL dei fondi {#example-2-fund-gl-account-codes}

Campi del fondo per un codice del conto generale (GL), un reparto e un flag per i fondi vincolati. Campi di input nel modulo di modifica del fondo, una griglia di dettagli e badge nella pagina del fondo, un pulsante **Copia codice GL** e tre colonne nell'elenco dei fondi.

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

## Esempio 3: Dettagli del piccolo gruppo {#example-3-small-group-details}

Campi del gruppo per una sala riunioni, il servizio di babysitting e un link al programma didattico. Campi di input nel modulo di modifica del gruppo, un badge e un riquadro **Dettagli del gruppo** nella pagina del gruppo (posizionato prima dell'elenco dei membri) e una colonna **Sala** nell'elenco dei gruppi.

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

### Pacchetti di esempio integrati {#built-in-starter-packs}

`STARTER_PACKS` contiene dodici pacchetti completi. Ognuno si convalida senza errori né avvisi e inserisce ogni campo che dichiara. Caricalo da **Carica pacchetto di esempio** nell'editor per leggerlo o adattarlo:

| ID pacchetto | Cosa fa |
|---|---|
| `background-checks` | Campi persona `bg_check_status`, `bg_check_date` e `pmm_applicant_id`. Aggiunge un badge di stato, pulsanti **Visualizza** e **Richiedi controllo precedenti** condizionali, un avviso di rinnovo dopo 700 giorni, un riquadro modulo in linea **Sicurezza dei minori e screening** e una colonna **Controllo precedenti** nell'elenco delle persone. |
| `accounting-gl-codes` | Campi del fondo `gl_account_code`, `restricted_fund` e `department`. Aggiunge campi di input nel modulo di modifica del fondo, badge e dettagli nella pagina del fondo e colonne nell'elenco dei fondi. |
| `small-group-details` | Campi del gruppo `childcare_provided`, `curriculum_url` e `meeting_notes`. Aggiunge campi di input nel modulo di modifica del gruppo, un badge, un pulsante per copiare il link e un riquadro dei dettagli nella pagina del gruppo, e colonne nell'elenco dei gruppi. |
| `pastoral-care` | Campi persona `baptism_date`, `salvation_date`, `care_priority` e `pastoral_shepherd`. Aggiunge campi di input nel modulo di modifica della persona, un badge per la priorità di cura e un riquadro **Cura pastorale** nella pagina della persona. |
| `kids-medical` | Campi persona `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` e `emergency_contact_phone`. Aggiunge campi di input nel modulo di modifica della persona, un badge e un avviso **Allergie**, un pulsante **Chiama il contatto di emergenza**, un riquadro **Medico e emergenze** e colonne per allergie e telefono di emergenza nell'elenco delle persone. |
| `guest-follow-up` | Campi persona `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` e `next_steps`. Aggiunge campi di input nei moduli di aggiunta e modifica delle persone, un menu **Follow-up** (chiamata, email e una finestra **Registra follow-up**), un avviso di promemoria, un riquadro **Follow-up ospiti** e colonne per la prima visita e il follow-up nell'elenco delle persone. |
| `volunteer-onboarding` | Campi persona `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` e `volunteer_agreement_signed`. Aggiunge campi di input nel modulo di modifica della persona, un riquadro con l'avanzamento dell'inserimento, una vista personalizzata **Profilo volontario** con un modulo di modifica rapida, e colonne per competenze e taglia della maglietta nell'elenco delle persone. |
| `membership-leadership` | Campi persona `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` e `leadership_term_end`. Rinomina il prefisso del nome in **Titolo**, aggiunge campi di input nel modulo di modifica della persona, un badge del ruolo, avvisi di fine mandato, un riquadro **Appartenenza e leadership** e colonne per la data di appartenenza e il ruolo nell'elenco delle persone. |
| `giving-statements` | Campi persona `statement_delivery`, `statement_email` e `statement_addressee`, e campi donazione `in_kind_item` e `receipt_requested`. Aggiunge campi di input nei moduli di modifica di persona e donazione, preferenze per l'estratto conto e azioni sul numero donatore nella pagina donazioni della persona, e colonne nelle tabelle delle persone, dei lotti di donazioni e delle donazioni della persona. |
| `batch-deposits` | Campi del lotto di donazioni `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` e `reconciled`. Aggiunge una finestra **Registra conteggio e deposito**, statistiche di conteggio/inserimento/differenza e avvisi di discrepanza nella pagina del lotto, colonne di deposito nell'elenco dei lotti e un riquadro **Checklist conteggio offerte** posizionato dopo Donazioni nella dashboard. |
| `service-plan-production` | Campi del piano `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` e `production_notes`. Aggiunge badge, una finestra **Dettagli di produzione**, un riquadro **Predica** con modifica in linea e un riquadro **Note di produzione** nel piano di culto, e colonne delle predica nell'elenco dei piani. |
| `task-event-tracking` | Campi attività `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` e `estimated_hours`, e campi evento `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` e `room_condition_notes`. Aggiunge campi di input per le attività, badge di priorità, un interruttore in linea **Presa visione** e colonne di priorità nell'elenco delle attività, oltre a una finestra **Allestimento e verifica sala**, dettagli di allestimento, una valutazione delle condizioni della sala e una statistica sui partecipanti previsti negli eventi. |

---

## Regole {#rules}

`validateCustomizationManifest` applica tutte queste regole:

1. **Dati, non codice.** Nessun JavaScript, HTML o CSS in nessun punto. Ogni valore dinamico è un'**espressione** eseguita in un ambiente isolato (`showIf`, `expr`) oppure un **modello** con parti `{expression}`.
   - Usa **`==` e `!=`**. **`===` e `!==` sono errori di sintassi.** `==` è stretto, tranne per il fatto che `null` e un valore mancante sono considerati uguali (`custom.x == null` è vero quando `x` non è mai stato impostato).
   - **Nessuna chiamata di metodo.** Scrivi `lower(s)`, non `s.toLowerCase()`; `map(list, x => x.id)`, non `list.map(...)`. Esistono solo le [funzioni integrate](#built-in-functions).
2. **Le chiavi sconosciute sono errori, ovunque.** Il validatore suggerisce la chiave valida più vicina (`unknown field "colour". Did you mean "color"?`).
3. **Solo id del catalogo.** Gli id delle schermate, i nomi degli slot, gli id delle sezioni, gli id delle tabelle, gli id delle colonne integrate, le icone, i tipi di widget, input e azione e le funzioni devono provenire dai [cataloghi](#catalogs). I refusi sono errori, non operazioni silenziosamente ignorate.
4. **Dichiara i campi personalizzati, poi inseriscili.** Metti ogni campo sotto `objects.<objectType>.fields` e leggilo come `custom.<key>`. Un campo dichiarato non compare **da nessuna parte** in B1 Admin finché uno slot, un modulo, una colonna di tabella o un'azione non lo usa, quindi inserisci ogni campo dove viene modificato e dove viene mostrato. (`memberApp` è a parte: inserisce un campo persona sul profilo del membro nell'app B1.) Un `custom.<key>` non dichiarato è un **avviso** anziché un errore, perché un altro pacchetto potrebbe dichiararlo.
5. **Le chiavi dei campi sono permanenti.** `key` deve corrispondere a `/^[a-z][a-z0-9_]*$/` (ad esempio `bg_check_status`). I valori sono memorizzati per chiave, quindi rinominare una chiave lascia orfani i dati esistenti. Cambia invece la `label`.
6. **Solo URL sicuri.** Le azioni `openUrl` e i modelli di `link`/`image` di tipo `url` devono **iniziare con** un `https://<host>` letterale, `mailto:`, `tel:` o un `/path` interno all'app. `http://`, `javascript:`, `data:`, `vbscript:`, `file:` e `//host` relativo al protocollo vengono rifiutati. L'host deve essere scritto letteralmente (non `https://{custom.host}/`).
7. **Elenco consentito per gli host esterni.** Ogni host `https://` che un modello apre deve essere elencato in `allowedHosts` come nome host semplice (`"app.protectmyministry.com"`, senza protocollo, percorso o caratteri jolly).
8. **Ogni `{expression}` in un URL viene codificata automaticamente** in formato URL. Un valore come `a/b?c` diventa `a%2Fb%3Fc`, quindi i dati dei campi non possono mai cambiare la destinazione. Non racchiudere i valori in `urlEncode()` dentro i modelli di URL, perché verrebbero codificati due volte.
9. **Ogni blocco ha un `type`, tranne gli input nei moduli.** Dentro il campo `fields` di un blocco modulo, e direttamente negli slot delle **schermate di modifica**, un input può essere scritto come `{ "bind": "custom.key", "input": "select" }`. In qualsiasi altro punto, gli input devono stare dentro `{ "type": "form", "fields": [...] }`. Non mettere mai un blocco modulo in una schermata di modifica, perché ne ha già uno.
10. **Scelte.** I campi `select` e `multiSelect` richiedono `choices`. Gli input `select`, `multiSelect` e `radio` richiedono `choices`, a meno che non si leghino a un campo select che le dichiara.
11. **I riquadri delle sezioni hanno bisogno di id.** Un riquadro in uno slot di sezione (ad esempio `summary.sections` su `person.overview`) richiede un `id` prima che `sections.order` possa collocarlo come `"custom:<id>"`.
12. **Le autorizzazioni** sono stringhe `"<Api>.<ContentType>.<Action>"` tratte da `KNOWN_PERMISSIONS`, ad esempio `"MembershipApi.People.Edit"`. Un blocco con `permissions` viene mostrato solo agli utenti che le possiedono tutte. Un'autorizzazione sconosciuta è un avviso, perché nessun utente la possiederebbe. `"MembershipApi.Domain.Admin"` viene espansa nelle singole autorizzazioni al momento dell'accesso e non compare mai tra le autorizzazioni di un utente, quindi usa quella specifica di cui hai bisogno.
13. **`id` valido.** L'`id` del pacchetto deve corrispondere a `/^[a-z0-9][a-z0-9-]*$/` e `engine` deve essere `1`.

---

## Manifest di primo livello (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| Campo | Obbligatorio | Tipo | Descrizione |
|---|---|---|---|
| `engine` | Sì | `1` | Versione del motore (`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | Sì | `string` | Slug del pacchetto, `/^[a-z0-9][a-z0-9-]*$/`. Resta lo stesso tra le versioni del pacchetto. |
| `name` | Sì | `string` | Mostrato in Impostazioni → Personalizzazioni. |
| `description` | No | `string` | Cosa fa il pacchetto. |
| `version` | No | `string` | La tua etichetta (ad esempio `"1.2.0"`). B1Admin numera anche ogni versione pubblicata. |
| `allowedHosts` | No | `string[]` | Nomi host semplici a cui possono aprirsi i modelli di URL `https://`. |
| `objects` | No | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | Campi personalizzati per tipo di oggetto. |
| `screens` | No | `{ [screenId]: ScreenCustomization }` | Blocchi degli slot, layout delle sezioni, sostituzioni dei campi e viste personalizzate per schermata. |
| `tables` | No | `{ [tableId]: TableCustomization }` | Modifiche alle colonne per tabella. |
| `$schema` | No | `string` | URL dello Schema JSON per gli editor. Il motore lo ignora. |

---

## Campi personalizzati (`objects`) {#custom-fields-objects}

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

| Chiave del campo | Obbligatorio | Descrizione |
|---|---|---|
| `key` | Sì | Slug stabile, `/^[a-z][a-z0-9_]*$/`. Deve essere unico per tipo di oggetto. |
| `label` | Sì | Etichetta predefinita ovunque compaia il campo. |
| `type` | Sì | Uno dei tipi di campo qui sotto. |
| `choices` | `select` / `multiSelect` | Ogni scelta è un `"Text"` oppure `{ "value": "Stored", "label"?: "Shown", "color"?: "<color>" }`. I valori devono essere unici. |
| `placeholder`, `helperText` | No | Suggerimenti per l'input. |
| `defaultValue` | No | Valore iniziale per i nuovi record. Deve corrispondere al tipo: un booleano, un numero, un valore di scelta oppure un array per `multiSelect`. |
| `required` | No | Il campo deve essere compilato nelle schermate di modifica. |
| `validation` | No | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. `pattern` è il sorgente di un'espressione regolare (senza barre) di al massimo 200 caratteri. |
| `permissions` | No | `{ view?, edit? }`. Sono più restrittive delle [autorizzazioni predefinite](#objects-and-native-fields) dell'oggetto e vengono applicate dall'API. |
| `memberApp` | No | Solo campi persona. `"view"` mostra il campo sul profilo del membro nell'app B1; `"edit"` permette anche al membro di modificarlo, tramite il Gruppo di approvazione della rubrica quando la chiesa ne ha uno. Senza di esso, solo lo staff vede il campo. Il membro vede il proprio valore indipendentemente da ciò che dice `permissions`. Non consentito sui campi `personRef`, `groupRef`, `fundRef` o `file`. Vedi [Mostrare un campo ai membri](./custom-fields.md#showing-a-field-to-members). |
| `sort` | No | Ordine nelle liste generiche dei campi. |

**Tipi di campo:** `text`, `textarea`, `number` (intero), `decimal`, `currency`, `boolean`, `date` (salvato come `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (memorizzano un id di record) e `file`.

**I tipi di campo persona legacy** vengono convertiti in questi tipi durante la migrazione (`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`** è il sorgente di un'espressione regolare JavaScript (senza barre né flag, al massimo 200 caratteri). I pattern che possono causare un backtracking catastrofico vengono rifiutati: un gruppo ripetuto che contiene un'altra ripetizione o un `|`, come `(a+)+`, `([a-z]+)*` o `(\w+\s?)+`. Scrivi `^\w+(\s\w+)*$` invece di `^(\w+\s?)+$`.

Pubblicare un pacchetto crea o aggiorna i suoi campi. Compaiono solo dove il pacchetto li inserisce (vedi [la regola fondamentale](#la-regola-fondamentale-i-campi-definiti-nel-json-non-compaiono-mai-automaticamente)). Rimuovere un campo da un pacchetto lo archivia. I suoi valori memorizzati non vengono mai eliminati.

---

## Schermate (`screens`) {#screens-screens}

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

- **`slots`**: associa il nome di uno slot a un array di blocchi. Gli slot che un manifest non compila non mostrano nulla. Vedi [Schermate, slot e sezioni](#screens-slots-and-sections) per ogni slot.
- **`sections`**: `order` elenca gli id delle sezioni integrate e gli id `custom:<cardId>` nell'ordine in cui vanno mostrati. Le sezioni non elencate mantengono il loro ordine originale dopo quelle elencate. `hidden` rimuove le sezioni e `labels` le rinomina. Solo `person.overview`, `group.overview` e `dashboard` hanno sezioni; `sections` in qualsiasi altro punto è un errore.
- **`fieldOverrides`** (**solo schermate di modifica**, ad esempio `person.edit`): indicizzato per percorso di un campo nativo (`"person.membershipStatus"`) oppure per `"custom.<key>"`. Ogni sostituzione è `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`. Un campo non può essere sia nascosto sia obbligatorio. Le schermate di panoramica non hanno un modulo nativo da modificare, quindi `fieldOverrides` lì è un errore.
- **`customViews`**: pagine di approfondimento aperte su `?view=custom:<id>`, ciascuna `{ id, label, icon?, permissions?, blocks }`. Sono disponibili su `person.overview` e `group.overview`.

**Le schermate di modifica** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) inseriscono gli input degli slot dentro il modulo nativo, quindi vengono salvati insieme ad esso. Nelle schermate di panoramica, raccogli i valori con un blocco `form`, un blocco `inlineEdit` o un'azione `openModal` che contiene un modulo.

---

## Blocchi {#blocks}

Ogni blocco accetta queste **chiavi comuni**:

| Chiave | Descrizione |
|---|---|
| `id` | Lettere, cifre, `-` e `_`. Deve essere unico all'interno di una schermata. Obbligatorio per i riquadri che `sections.order` colloca. |
| `showIf` | Espressione. Il blocco viene mostrato solo se è vera. |
| `permissions` | `string[]`. L'utente deve possederle tutte. |
| `grid` | `{ xs?, sm?, md?, lg? }`, ciascuno da 1 a 12 (colonne di MUI Grid). |

### Widget di visualizzazione {#display-widgets}

`{ "type": "<widget>", "bind": "<path>" }` oppure `{ "type": "<widget>", "expr": "<expression>" }`. Serve esattamente uno tra `bind` e `expr`. `link` e `image` possono usare solo `url`.

| Widget | Mostra | Chiavi aggiuntive |
|---|---|---|
| `text` | Testo semplice | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | Un chip colorato | `colorMap` (valore → colore), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | Una data localizzata | |
| `relativeDate` | "3 giorni fa" / "tra 2 settimane" | |
| `age` | Età in anni a partire da una data | |
| `currency` | Un importo di denaro | |
| `number` | Un numero formattato | |
| `percent` | Punti percentuali: `42` appare come `42%` (non come frazione da 0 a 1) | |
| `boolean` | Sì / No | `trueLabel`, `falseLabel` |
| `email` | Un link `mailto:` | `copyable` |
| `phone` | Un link `tel:` | `copyable` |
| `link` | Un link | `url` (modello di URL) oppure un valore `url` collegato; `target` |
| `tagList` | Chip per un array o per un testo separato da virgole | `colorMap`, `defaultColor`, `variant` |
| `rating` | Stelle | `max` |
| `progress` | Una barra di avanzamento | `max` (predefinito 100) |
| `image` | Un'immagine | `url` oppure un valore collegato. Un indirizzo immagine da un `expr` viene caricato solo da un `/path` interno all'app o da un host `https://` in `allowedHosts`. |
| `markdown` | Markdown renderizzato (sanificato) | |
| `entityLink` | Un link a un record tramite id | `entityType` (obbligatorio) |

Ogni widget accetta anche `label` (mostrato come didascalia, oppure come chiave in un `keyValueGrid`) ed `emptyText` (mostrato quando il valore è vuoto). Un campo `file` appare come link al file caricato (il suo widget predefinito è `link`). Un `link` che **collega** un campo personalizzato `url` (invece di un modello `url`) apre qualsiasi indirizzo `https://` contenga il campo. L'elenco degli host consentiti si applica solo ai modelli di URL scritti nel manifest, e B1Admin rifiuta comunque, in fase di esecuzione, i valori che non sono https.

**Colori:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### Blocchi di layout {#layout-blocks}

| Tipo | Chiavi | Note |
|---|---|---|
| `card` | `title`?, `subtitle`? (modelli), `icon`?, `children` | Un riquadro con titolo. In uno slot di sezione, assegnagli un `id`. |
| `grid` | `spacing`?, `children` | I figli usano le proprie ampiezze `grid`. |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (1–4), `items` | `items` contiene widget di visualizzazione. L'`label` di ogni elemento è la chiave. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | Una tessera KPI. |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title` e `text` sono modelli. |
| `divider` | `label`? | |

### Blocchi interattivi {#interactive-blocks}

| Tipo | Chiavi | Note |
|---|---|---|
| `action` | Vedi [Azioni](#actions-links--buttons). | Un pulsante o un link. |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | Una riga di pulsanti o un menu. |
| `form` | `title`?, `submitLabel`?, `fields` | Un modulo in linea che salva i valori collegati del record corrente. `fields` può contenere solo input. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | Mostra un valore con un pulsante a matita per modificarlo sul posto. |

### Campi di input {#inputs}

`{ "bind": "custom.key", "input": "<input>" }` dentro `form.fields` oppure in uno slot di una schermata di modifica. Scrivi `{ "type": "input", ... }` per un blocco di input esplicito.

| Chiave | Descrizione |
|---|---|
| `input` | Uno dei tipi di input qui sotto. Può essere omesso quando `bind` indica un campo dichiarato nel pacchetto o un campo nativo: in tal caso prende il valore predefinito dal tipo del campo (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... vedi `DEFAULT_INPUT_FOR_FIELD_TYPE`). Obbligatorio per `heading`, `divider`, `infoText` e per i campi non dichiarati. |
| `bind` | Il percorso del valore che l'input modifica: `custom.<key>` oppure un campo nativo modificabile come `person.contactInfo.email`. Non usato da `heading`, `divider` o `infoText`. I campi nativi di sola lettura non possono essere collegati. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | Hanno come predefinito la definizione del campo collegato. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | Modello per `heading` e `infoText`, oppure il testo completo di consenso di un `consentCheckbox` (separato dalla sua `label` breve). |
| `min`, `max`, `step` | Per `number`, `slider` e `rating`. |

**Tipi di input:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, e i soli elementi di layout `heading`, `divider` e `infoText`.

Un input che non si adatta al tipo del suo campo è un avviso, per esempio un input `date` collegato a un campo `boolean`. I booleani accettano `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select` o `radio`. I campi `personRef` accettano `personLookup`, `groupRef` accetta `groupLookup` e `fundRef` accetta `fundLookup`.

---

## Azioni (link e pulsanti) {#actions-links--buttons}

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

| `action` | Chiavi obbligatorie | Comportamento |
|---|---|---|
| `openUrl` | `url` | Compila il modello di URL (ogni `{expr}` viene codificata in formato URL), lo verifica con `isSafeActionUrl` e lo apre. `target` è `_blank` (aperto con `rel="noopener noreferrer"`) oppure `_self`. |
| `navigate` | `to` | Navigazione interna all'app verso un modello di percorso che inizia con una singola `/`, ad esempio `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | Copia il modello compilato e mostra una conferma. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | Apre una finestra di dialogo con blocchi qualsiasi, incluso un `form`. |
| `startWorkflow` | `workflowId` | Iscrive la persona corrente a un flusso di lavoro. Funziona solo nelle schermate e nelle tabelle delle persone. |
| `triggerWebhook` | `webhookKey` | Invia un evento `customization.action` con il record corrente al webhook il cui id o nome è `webhookKey` (**Impostazioni → Sviluppatore → Webhook**). Viene eseguito dal server, quindi nessun segreto raggiunge il browser. Richiede un record, quindi non è consentito su `dashboard`. |

Altre chiavi: `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon`; `icon` richiede `icon`), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` (dalle [Icone](#icons)) e `confirm` (`{ title, message, confirmLabel? }`, dove `message` è un modello). Una chiave che appartiene a un altro tipo di azione è un errore, ad esempio `to` su un `openUrl`.

**Regole per gli URL:**

| L'URL inizia con | Consentito? |
|---|---|
| `https://<literal host>` | Sì, se l'host è in `allowedHosts` |
| `mailto:`, `tel:` | Sì |
| `/path` (interno all'app) | Sì |
| `{expression}` (senza prefisso letterale) | No. La destinazione non può essere verificata. |
| `https://{expression}` | No. L'host deve essere letterale. |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, qualsiasi altro | No |
| Qualsiasi cosa che contenga `\` (ad esempio `/\evil.com`, `/foo\bar`) | No. I browser leggono `\` come `/`. |
| `https://user:pass@host` | No |

---

## Tabelle (`tables`) {#tables-tables}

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

- **`mode: "patch"`** (predefinito) mantiene le colonne integrate. Elenca un **id di colonna integrata** per sostituirne `label`, `display`, `width`, `align`, `sortable` o `hidden`, oppure per spostarla. Elenca un **nuovo id** con `bind` o `expr` per aggiungere una colonna. Le nuove colonne vengono aggiunte prima delle colonne di sistema finali (`edit`, `actions`, `deleteOption`), a meno che `before` o `after` non le collochino altrove. Gli spostamenti vengono eseguiti nell'ordine dell'elenco e possono fare riferimento a colonne aggiunte più in basso.
- **`mode: "replace"`** mostra esattamente le colonne elencate, nell'ordine elencato. Un id integrato elencato mantiene la sua resa nativa. `before` e `after` vengono ignorati.
- **Chiavi delle colonne:** `id`, `label`, `bind` | `expr`, `display` (qualsiasi widget di visualizzazione; il valore predefinito è il widget del campo collegato, quindi un `select` collegato diventa un `badge` e un `boolean` collegato diventa `boolean`), `colorMap` / `defaultColor` (`badge` / `tagList`), `url` + `target` (`link`), `trueLabel` / `falseLabel` (`boolean`), `max` (`rating` / `progress`), `entityType` (`entityLink`), `width` (pixel oppure una lunghezza CSS come `"120px"` o `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (rimossa del tutto), `defaultVisible` (`false` significa che è proposta nel selettore delle colonne ma disattivata per impostazione predefinita), `before` / `after`, `permissions` ed `exportable` (inclusa nell'esportazione CSV; il valore predefinito è true).
- **Ambito delle righe:** `row` (e il nome dell'oggetto, ad esempio `person`, che indica lo stesso record), `custom` (i valori personalizzati della riga), `user` e `church`.
- Gli utenti possono comunque mostrare e nascondere le colonne da soli. **Ripristina il predefinito della chiesa** le riporta al layout del manifest.

---

## Espressioni e modelli {#expressions--templates}

### Nomi disponibili {#names-in-scope}

| Dove | Nomi |
|---|---|
| Schermata con un record (ad esempio `person.overview`) | `<objectType>` (ad esempio `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| Tabelle (colonne, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user` è l'utente connesso (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). `church` è la chiesa corrente (`church.id`, `church.name`, `church.subDomain`). Leggere un nome sconosciuto è un errore. Leggere un percorso nativo sconosciuto (ad esempio `person.contactInfo.emial`) è un avviso.

### Sintassi {#syntax}

- Letterali: `'text'`, `"text"`, `12`, `1.5`, `true`, `false`, `null`, array `[a, ...b]` e oggetti `{ a: 1, ...c }`.
- Percorsi: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- Operatori: `!`, `-` unario, `*`, `/`, `%`, `+` (somma i numeri, altrimenti unisce il testo), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :` e parentesi. `<`, `>`, `<=` e `>=` sono `false` quando uno dei due lati è vuoto (`null`, mancante, `''`), quindi `age(person.birthDate) < 18` è falso per chi non ha una data di nascita.
- Lambda: `x => x.id` e `(x, i) => i`. Funzionano solo come argomenti di `map`, `filter` e `find`.
- Non consentiti: `===`, `!==`, `=`, chiamate di metodo, `__proto__`, `prototype` e `constructor`. Le espressioni sono limitate a 200 livelli di annidamento e 2.000 caratteri.
- Ogni valutazione ha un budget: 10.000 passi, 200 livelli di annidamento in esecuzione (inclusa la ricorsione tramite lambda), 50.000 caratteri di testo costruito e liste di 5.000 elementi. Un'espressione che supera il budget fallisce, il che nasconde un blocco `showIf` invece di bloccare la schermata.

### Modelli {#templates}

Le proprietà di testo incorporano espressioni tra parentesi graffe: `"Last cleared on {formatDate(custom.bg_check_date)}."`. Queste proprietà sono modelli: `title` e `text` degli avvisi, `title` e `subtitle` dei riquadri, `helperText` delle tessere stat, il `text` di `heading`, `infoText` e `copyToClipboard`, `title` delle finestre modali, `message` di conferma, `url` e `to`. I valori mancanti vengono resi come testo vuoto. In `url` e `to`, ogni valore viene codificato in formato URL.

### Funzioni integrate {#built-in-functions}

| Funzione | Descrizione |
|---|---|
| `daysSince(date)` | Giorni interi da `date` fino a oggi (`null` se vuoto). |
| `daysUntil(date)` | Giorni interi da oggi fino a `date`. |
| `age(date)` | Anni interi trascorsi da `date`, ad esempio `age(person.birthDate)`. `null` se vuoto, non valido o nel futuro. |
| `yearsSince(date)` | Anni interi trascorsi da `date`, ad esempio `yearsSince(custom.baptism_date)`. `null` se vuoto; negativo per le date future. |
| `today()` | La data locale odierna come `'YYYY-MM-DD'`. |
| `formatDate(date, format?)` | `short` (predefinito), `long`, `iso`, `monthDay`, `monthYear` o `dateTime`. I valori `YYYY-MM-DD` (e la forma dell'API a mezzanotte UTC, `YYYY-MM-DDT00:00:00.000Z`) sono date locali, quindi non spostano mai il giorno. |
| `formatCurrency(amount, code?)` | ad esempio `$1,234.50` (predefinito `USD`). |
| `formatNumber(n, decimals?)` | ad esempio `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | Maiuscole e minuscole e spazi del testo. |
| `concat(a, b, ...)` | Testo unito. Se il primo argomento è un array, restituisce un unico array combinato. |
| `coalesce(a, b, ...)` | Il primo valore che non è `null`, mancante o `''`. |
| `includes(listOrText, value)` | Test di appartenenza o di sottostringa. |
| `len(v)` | Lunghezza di un elenco o di un testo, oppure numero di chiavi di un oggetto. Le funzioni di elenco accettano anche un elenco codificato in JSON, come un valore multiSelect grezzo `'["a","b"]'`. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | Funzioni di supporto per gli elenchi. `find` restituisce `null` quando nulla corrisponde. |
| `join(list, sep?)`, `split(text, sep?)` | Il separatore predefinito è `', '` per `join` e `','` per `split` (le parti vengono private degli spazi iniziali e finali). |
| `replace(text, search, replacement)` | Sostituisce ogni occorrenza. Testo semplice, non regex. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min` e `max` accettano anche un elenco. |
| `toNumber(v)`, `toString(v)` | `toNumber` restituisce `null` quando il valore non è un numero. `toString` trasforma `null` in `''`. |
| `urlEncode(v)` | `encodeURIComponent`. Non serve nei modelli di URL. |
| `isEmpty(v)`, `isNotEmpty(v)` | Vuoto significa `null`, mancante, testo composto solo da spazi, `[]` o `{}`. |

### Schemi comuni {#common-patterns}

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## Combinare i pacchetti {#combining-packs}

Una chiesa può attivarne più di uno, per esempio *Controllo dei precedenti*, *Codici contabili GL* e un pacchetto di sostituzioni specifico della chiesa. `mergeCustomizationManifests` li combina nell'ordine in cui sono memorizzati, e i pacchetti successivi prevalgono in caso di conflitto:

- `allowedHosts` vengono combinati (unione).
- **I campi** si uniscono per `key`, e la definizione successiva sostituisce quella precedente.
- **Gli slot** vengono concatenati: i blocchi di ogni pacchetto vengono aggiunti in coda.
- **`sections`**: un `order` successivo sostituisce quello precedente, gli elenchi `hidden` vengono combinati e le `labels` si uniscono.
- **`fieldOverrides`** si uniscono proprietà per proprietà.
- **`customViews`** si uniscono per `id`.
- **Le tabelle** in modalità `patch` si compongono colonna per colonna, quindi un pacchetto successivo può nascondere o spostare una colonna aggiunta da uno precedente. Una tabella `replace` successiva scarta le colonne precedenti. `defaultSort` prende l'ultimo valore indicato. `rowActions` si accumulano e vengono sostituite per `id`.

---

## Cataloghi {#catalogs}

### Oggetti e campi nativi {#objects-and-native-fields}

| Tipo di oggetto | Etichetta | Autorizzazione predefinita di visualizzazione / modifica | Campi nativi (`*` = sola lettura) |
|---|---|---|---|
| `person` | Persona | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Nucleo familiare | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Gruppo | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Membro del gruppo | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Fondo | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Donazione | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Lotto di donazioni | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Campagna | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Evento | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | Piano di culto | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Attività | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Brano | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Campus | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### Schermate, slot e sezioni {#screens-slots-and-sections}

| ID schermata | Schermata | Record | Schermata di modifica | Slot | Sezioni integrate |
|---|---|---|---|---|---|
| `person.overview` | Scheda persona | `person` | No | `identity.header` — Sotto il nome della persona nella scheda identità<br />`identity.badges` — Chip accanto allo stato di appartenenza nella scheda identità<br />`identity.details` — Righe extra nei dettagli di contatto della scheda identità<br />`identity.actions` — Pulsanti in fondo alla scheda identità<br />`summary.top` — Sopra i riquadri di riepilogo (avvisi, banner)<br />`summary.sections` (slot di sezione) — Riquadri tra le sezioni di riepilogo; assegna a ogni riquadro un id per ordinarlo con `custom:<id>`<br />`summary.bottom` — Sotto i riquadri di riepilogo | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />Supporta `customViews` |
| `person.edit` | Modifica persona | `person` | Sì | `before.name` — Campi sopra i campi del nome<br />`after.contact` — Campi dopo i campi di contatto<br />`after.demographics` — Campi dopo stato di appartenenza, data di nascita, genere e altri dati demografici<br />`custom.sections` — Riquadri extra di campi alla fine del modulo<br />`actions` — Pulsanti accanto a Salva / Annulla | — |
| `person.create` | Aggiungi persona | `person` | Sì | `fields.extra` — Campi dopo i campi integrati di nome ed email | — |
| `person.giving` | Donazioni della persona | `person` | No | `header.actions` — Pulsanti nell'intestazione delle donazioni<br />`summary.top` — Sopra l'elenco delle donazioni<br />`summary.bottom` — Sotto l'elenco delle donazioni | — |
| `group.overview` | Scheda gruppo | `group` | No | `header.badges` — Chip accanto al titolo della scheda<br />`header.actions` — Pulsanti nell'intestazione della scheda<br />`overview.top` — Sopra la panoramica del gruppo<br />`overview.sections` (slot di sezione) — Riquadri tra le sezioni della panoramica; assegna a ogni riquadro un id per ordinarlo con `custom:<id>`<br />`overview.bottom` — Sotto la panoramica del gruppo | `members`, `sessions`, `calendar`, `health`, `notes`<br />Supporta `customViews` |
| `group.edit` | Modifica gruppo | `group` | Sì | `fields.extra` — Campi dopo i campi integrati del gruppo<br />`custom.sections` — Riquadri extra di campi alla fine del modulo | — |
| `fund.overview` | Scheda fondo | `fund` | No | `header.badges` — Chip accanto al titolo della scheda<br />`header.actions` — Pulsanti nell'intestazione della scheda<br />`overview.top` — Sopra le donazioni del fondo<br />`overview.details` — Dettagli chiave/valore sotto il nome del fondo<br />`overview.bottom` — Sotto le donazioni del fondo | — |
| `fund.edit` | Modifica fondo | `fund` | Sì | `fields.extra` — Campi dopo i campi integrati del fondo | — |
| `donationBatch.overview` | Lotto di donazioni | `donationBatch` | No | `header.actions` — Pulsanti nell'intestazione del lotto<br />`summary.top` — Sopra le donazioni del lotto<br />`summary.bottom` — Sotto le donazioni del lotto | — |
| `donation.edit` | Modifica donazione | `donation` | Sì | `fields.extra` — Campi dopo i campi integrati della donazione | — |
| `campaign.overview` | Scheda campagna | `campaign` | No | `header.badges` — Chip accanto al titolo della scheda<br />`header.actions` — Pulsanti nell'intestazione della scheda<br />`overview.top` — Sopra l'avanzamento degli impegni<br />`overview.bottom` — Sotto l'avanzamento degli impegni | — |
| `campaign.edit` | Modifica campagna | `campaign` | Sì | `fields.extra` — Campi dopo i campi integrati della campagna | — |
| `plan.overview` | Piano di culto | `plan` | No | `header.badges` — Chip accanto al titolo della scheda<br />`header.actions` — Pulsanti nell'intestazione della scheda<br />`overview.top` — Sopra gli elementi e i team del piano<br />`overview.bottom` — Sotto gli elementi e i team del piano | — |
| `task.overview` | Attività | `task` | No | `header.badges` — Chip accanto al titolo della scheda<br />`header.actions` — Pulsanti nell'intestazione della scheda<br />`details.extra` — Righe extra nei dettagli dell'attività<br />`overview.bottom` — Sotto la conversazione dell'attività | — |
| `task.edit` | Modifica attività | `task` | Sì | `fields.extra` — Campi dopo i campi integrati dell'attività | — |
| `dashboard` | Dashboard | — | No | `top` — Sopra le schede della dashboard<br />`sections` (slot di sezione) — Riquadri tra le schede della dashboard; assegna a ogni riquadro un id per ordinarlo con `custom:<id>`<br />`bottom` — Sotto le schede della dashboard | `plans`, `tasks`, `groups` |
| `event.overview` | Evento | `event` | No | `header.actions` — Pulsanti nell'intestazione dell'evento<br />`details.extra` — Righe extra nei dettagli dell'evento<br />`overview.bottom` — Sotto i dettagli dell'evento | — |
| `registrations.overview` | Iscrizioni all'evento | `event` | No | `header.actions` — Pulsanti nell'intestazione delle iscrizioni<br />`summary.top` — Sopra l'elenco delle iscrizioni<br />`summary.bottom` — Sotto l'elenco delle iscrizioni | — |

Solo le schermate con sezioni integrate (o con uno slot di sezione) accettano `sections`; su tutte le altre è un errore, non un'operazione silenziosamente ignorata.

### Tabelle {#tables}

| ID tabella | Tabella | Righe | ID delle colonne integrate |
|---|---|---|---|
| `people.directory` | Elenco persone | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | Gruppi | `group` | `name`, `memberCount`, `actions` |
| `group.members` | Membri del gruppo | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | Fondi | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | Donazioni del fondo | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | Lotti di donazioni | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | Donazioni del lotto | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | Donazioni della persona | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | Campagne | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | Attività | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | Piani di culto | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | Iscrizioni agli eventi | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### Icone {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## Convalida e test {#validating--testing}

Convalida prima di pubblicare (o prima di passare a un amministratore un JSON scritto dall'AI). Correggi ogni **errore** (la pubblicazione è bloccata) e ogni **avviso**.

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
