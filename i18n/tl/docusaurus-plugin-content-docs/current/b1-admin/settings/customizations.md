---
title: "Customizations"
description: "Sumulat ng B1 Admin customization pack: isang JSON file na nagdaragdag ng custom fields sa anumang ChurchApps object at naglalagay ng mga ito sa mga screen, form at table."
---

# Customizations

<YouTube id="F22CIuyo8zg" title="Pagbuo ng Sarili Mong mga Customization sa B1" />

Ang customization ng simbahan ay **isang JSON file** (isang "pack"). Sa iisang file na iyon, dine-define mo ang:

1. **Custom fields** sa anumang ChurchApps object (tao, group, fund, donasyon, campaign, event at iba pa), sa ilalim ng `objects.<objectType>.fields`.
2. **Bawat lugar kung saan lumalabas ang mga field na iyon**: badge, detalye at card sa mga record screen, input sa mga edit form, inline form at pop-up dialog, column sa table, at button na nagbubukas ng link o kumokopya ng value.

Hindi kailangan ng code, deploy, o update ng app para gumawa ng pack. Ipi-paste o ia-upload mo ang JSON sa **Settings → Customizations** (o mag-load ng starter pack at i-edit ito). Sinusuri ng B1Admin ang pack gamit ang `@churchapps/customizations` at hindi ito mai-publish hangga't hindi naaayos ang bawat error. Iniuulat nito ang bawat error kasama ang eksaktong JSON path nito. Naka-store ang mga pack sa database ng simbahan na may version history at rollback na isang click lang.

Pinalitan ng seksyong Customizations ang lumang seksyong **Custom Fields**, at ang mga umiiral na person field ng bawat simbahan ay inilipat sa isang pack na pinangalanang **Custom Person Fields** (`legacy-person-fields`). Nasa parehong seksyon din ang listahan ng **Titles**; tingnan ang [Custom Fields](./custom-fields.md) para sa dalawa.

> ### Ang pangunahing tuntunin: Ang mga field na naka-define sa JSON ay hindi kailanman lumalabas nang kusa
>
> Ang pag-declare ng field sa `objects.<entity>.fields` ay gumagawa lamang ng storage para dito. Walang lalabas hanggang sa ilagay mo ito. Ilagay nang tahasan ang bawat field kung saan mo gustong makita o i-edit ito:
>
> | Para... | Ilagay ang field sa... |
> |---|---|
> | Ipakita ito sa isang record | Isang overview screen slot, halimbawa `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | I-edit ito kasama ng record | Isang edit screen slot: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | I-edit ito mismo sa pahina ng record | Isang `form` block sa loob ng card, isang `inlineEdit` block, o isang `openModal` action na may kasamang form |
> | Ipakita ito sa isang listahan | Isang column sa `tables.<tableId>`, halimbawa `people.directory`, `funds.list`, `groups.list` |
> | Gamitin ito sa link o button | Isang `{custom.<key>}` template sa isang `action` (`openUrl`, `copyToClipboard`, `navigate`) |
>
> Ang field na idine-declare mo pero hindi kailanman inilalagay ay naka-store at naiingatan, pero hindi nakikita. Sinadya ito: ikaw ang nagpapasya kung ano ang ipinapakita ng bawat screen.

Kumpleto ang gabay na ito: ang [mga tuntunin](#rules), [tatlong kumpletong halimbawa](#example-1-background-checks) na maaari mong kopyahin, at isang buong [reference](#top-level-manifest-customizationmanifest) ng bawat screen, slot, table, block, input, action, icon at function. Nai-publish ang isang JSON Schema para sa autocomplete ng editor sa `@churchapps/customizations/schema/customization.v1.schema.json`.

---

## Pagsulat ng pack

1. **Pumili ng id at pangalan.** Ang `id` ay permanenteng slug (`grace-child-safety`). Ang `name` ang nakikita ng mga admin.
2. **I-declare ang mga field** sa ilalim ng `objects.<objectType>.fields`, bawat isa may permanenteng `key` (`bg_check_status`), `label` at `type`.
3. **Ilagay ang bawat field.** Para sa bawat isa, magpasya kung saan ito **ie-edit** (isang edit screen slot, o inline `form`) at kung saan ito **ipapakita** (badge, detalye, card, column ng table). Tingnan ang talahanayan sa itaas.
4. **I-validate.** I-paste ang JSON sa **Settings → Customizations → Add Pack**. Lalabas ang mga error at warning habang nagta-type ka, bawat isa kasama ang JSON path nito. Maaari mo ring patakbuhin ang `npx churchapps-customizations validate my-pack.json --strict`.
5. **I-publish**, pagkatapos magbukas ng record para suriin ito. Maaari mong i-edit at i-republish anumang oras; itinatago ang bawat bersyon, at maibabalik ang dati sa isang click gamit ang **History**. Kung masira ng isang pack ang isang screen, i-on ang **Safe Mode** sa Settings → Customizations para pansamantalang ihinto ang lahat ng pack sa iyong browser.

Magsimula sa isa sa mga halimbawa sa ibaba o sa built-in starter pack (**Load starter pack** sa editor) sa halip na blangkong file.

### Paggamit ng AI assistant

Dahil sumusunod ang mga pack sa mahigpit at ganap na dokumentadong schema, maaaring sumulat o mag-update ng isa para sa iyo ang AI assistant. Ibigay dito ang pahinang ito (kopyahin ang text nito, o ang address nito kung kayang mag-browse ang assistant) at ilarawan sa simpleng salita kung ano ang gusto mo, halimbawa: *"Gamit ang gabay na ito, sumulat ng B1Admin customization pack na nagdaragdag ng T-shirt size field sa mga tao, nagpapahintulot na i-edit ito sa person edit form, at nagpapakita nito bilang column sa people directory."* Para baguhin ang umiiral na pack, gamitin ang **Download .json** sa Settings → Customizations at ibigay din sa assistant ang file na iyon.

I-paste ang sagot nito sa editor. Vina-validate ito ng B1Admin tulad ng ibang pack, kaya kung nagkamali ang assistant, makikita mo kung aling path ang aayusin (o maaari mong ibalik ang mga error sa assistant). Paalalahanan ito sa pangunahing tuntunin kung hindi lumabas kahit saan ang field na idineklara nito.

---

## Halimbawa 1: Background Checks {#example-1-background-checks}

Mga person field para sa status, petsa, at applicant ID ng background check. Isang status badge sa record ng tao, isang button na nagbubukas ng check sa Protect My Ministry, isang card na **Child Safety** na may inline form para i-update ang mga value, at isang column na **BG Check** sa people directory.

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

Kung saan matatagpuan ang bawat field:

| Field | Ine-edit sa | Ipinapakita sa |
|---|---|---|
| `bg_check_status` | Form ng Child Safety card | Ang identity badge, ang expired alert, ang column na **BG Check** |
| `bg_check_date` | Form ng Child Safety card | Ang column na **BG Check Date** (naka-off bilang default; maaaring i-on ng mga user sa column picker) |
| `pmm_applicant_id` | Form ng Child Safety card | Ang link ng button na **View Background Check** |

## Halimbawa 2: Fund GL Account Codes

Mga fund field para sa general-ledger code, departamento, at restricted flag. Mga input sa fund edit form, detalyeng grid at mga badge sa pahina ng fund, isang button na **Copy GL Code**, at tatlong column sa listahan ng funds.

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

## Halimbawa 3: Small Group Details

Mga group field para sa meeting room, childcare, at curriculum link. Mga input sa group edit form, isang badge at isang card na **Group Details** sa pahina ng group (nakalagay bago ang listahan ng members), at isang column na **Room** sa listahan ng groups.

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

### Mga built-in na starter pack

Kasama sa `STARTER_PACKS` ang labindalawang kumpletong pack. Bawat isa ay nagva-validate nang walang error at warning, at bawat isa ay naglalagay ng bawat field na idine-declare nito. Mag-load ng isa mula sa **Load starter pack** sa editor para basahin o iakma ito:

| Pack id | Ano ang ginagawa nito |
|---|---|
| `background-checks` | Mga person field na `bg_check_status`, `bg_check_date` at `pmm_applicant_id`. Nagdaragdag ng status badge, mga kondisyonal na button na **View** at **Order Background Check**, alert sa renewal pagkatapos ng 700 araw, isang inline form card na **Child Safety & Screening**, at column na **BG Check** sa people directory. |
| `accounting-gl-codes` | Mga fund field na `gl_account_code`, `restricted_fund` at `department`. Nagdaragdag ng mga input sa fund edit form, mga badge at detalye sa pahina ng fund, at mga column sa listahan ng funds. |
| `small-group-details` | Mga group field na `childcare_provided`, `curriculum_url` at `meeting_notes`. Nagdaragdag ng mga input sa group edit form, isang badge, isang button na kumokopya ng link, at isang detalyeng card sa pahina ng group, at mga column sa listahan ng groups. |
| `pastoral-care` | Mga person field na `baptism_date`, `salvation_date`, `care_priority` at `pastoral_shepherd`. Nagdaragdag ng mga input sa person edit form, isang care-priority badge, at isang card na **Pastoral Care** sa pahina ng tao. |
| `kids-medical` | Mga person field na `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` at `emergency_contact_phone`. Nagdaragdag ng mga input sa person edit form, isang badge at alert na **Allergies**, isang button na **Call Emergency Contact**, isang card na **Medical & Emergency**, at mga column para sa allergy at emergency phone sa people directory. |
| `guest-follow-up` | Mga person field na `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` at `next_steps`. Nagdaragdag ng mga input sa add-person at edit form, isang menu na **Follow Up** (tawag, email, at dialog na **Log Follow-Up**), reminder alert, card na **Guest Follow-Up**, at mga column para sa first visit at follow-up sa people directory. |
| `volunteer-onboarding` | Mga person field na `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` at `volunteer_agreement_signed`. Nagdaragdag ng mga input sa person edit form, card ng progreso sa onboarding, custom view na **Volunteer Profile** na may quick-edit form, at mga column para sa skills at shirt size sa people directory. |
| `membership-leadership` | Mga person field na `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` at `leadership_term_end`. Pinapalitan ang label ng name prefix bilang **Title**, nagdaragdag ng mga input sa person edit form, role badge, alert para sa papalapit na katapusan ng term, card na **Membership & Leadership**, at mga column para sa member-since at role sa people directory. |
| `giving-statements` | Mga person field na `statement_delivery`, `statement_email` at `statement_addressee`, at mga donation field na `in_kind_item` at `receipt_requested`. Nagdaragdag ng mga input sa person at donation edit form, mga kagustuhan sa statement at donor-number na aksyon sa giving page ng tao, at mga column sa people directory, batch donations, at person donations table. |
| `batch-deposits` | Mga donation batch field na `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` at `reconciled`. Nagdaragdag ng dialog na **Record Count & Deposit**, mga stat ng bilang/naitala/pagkakaiba at mismatch alert sa pahina ng batch, mga deposit column sa listahan ng batches, at card na **Offering Counting Checklist** na nakalagay pagkatapos ng Giving sa dashboard. |
| `service-plan-production` | Mga plan field na `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` at `production_notes`. Nagdaragdag ng mga badge, dialog na **Production Details**, card na **Sermon** na may inline editing at card na **Production Notes** sa service plan, at mga column ng sermon sa listahan ng plans. |
| `task-event-tracking` | Mga task field na `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` at `estimated_hours`, at mga event field na `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` at `room_condition_notes`. Nagdaragdag ng mga input sa task, priority badge, inline na switch na **Acknowledged** at mga priority column sa listahan ng tasks, pati na dialog na **Setup & Room Check**, mga detalye ng setup, rating ng kondisyon ng kuwarto, at stat ng inaasahang dadalo sa events. |

---

## Mga tuntunin {#rules}

Ipinapatupad ng `validateCustomizationManifest` ang lahat ng ito:

1. **Data, hindi code.** Walang JavaScript, HTML, o CSS kahit saan. Bawat dynamic na value ay isang nakakulong na **expression** (`showIf`, `expr`) o isang **template** na may `{expression}` na bahagi.
   - Gamitin ang **`==` at `!=`**. **Ang `===` at `!==` ay syntax error.** Mahigpit ang `==`, maliban na magkapantay ang `null` at ang value na wala (totoo ang `custom.x == null` kapag hindi kailanman naitakda ang `x`).
   - **Walang method call.** Isulat ang `lower(s)`, hindi `s.toLowerCase()`; `map(list, x => x.id)`, hindi `list.map(...)`. Ang mga [built-in function](#built-in-functions) lamang ang umiiral.
2. **Ang hindi kilalang key ay error, saan man.** Nagmumungkahi ang validator ng pinakamalapit na tamang key (`unknown field "colour". Did you mean "color"?`).
3. **Catalog ids lamang.** Ang screen id, pangalan ng slot, section id, table id, built-in column id, icon, uri ng widget/input/action, at function ay dapat galing sa [catalogs](#catalogs). Ang mga typo ay error, hindi tahimik na walang epekto.
4. **I-declare ang custom field, pagkatapos ilagay ang mga ito.** Ilagay ang bawat field sa ilalim ng `objects.<objectType>.fields` at basahin ito bilang `custom.<key>`. Ang naka-declare na field ay **hindi lumalabas kahit saan sa B1 Admin** hangga't walang slot, form, table column, o action na gumagamit nito, kaya ilagay ang bawat field kung saan ito ie-edit at kung saan ito ipapakita. (Hiwalay ang `memberApp`: inilalagay nito ang isang person field sa sariling profile ng miyembro sa B1 app.) Ang hindi naka-declare na `custom.<key>` ay **warning** at hindi error, dahil maaaring i-declare ito ng ibang pack.
5. **Permanente ang field key.** Dapat tumugma ang `key` sa `/^[a-z][a-z0-9_]*$/` (halimbawa, `bg_check_status`). Naka-store ang mga value ayon sa key, kaya ang pagpalit ng pangalan ng key ay mag-iiwan ng ulila na datos. Palitan ang `label` sa halip.
6. **Ligtas na URL lamang.** Ang `openUrl` action at ang `url` template ng `link`/`image` ay dapat **magsimula sa literal** na `https://<host>`, `mailto:`, `tel:`, o `/path` sa loob ng app. Tinatanggihan ang `http://`, `javascript:`, `data:`, `vbscript:`, `file:`, at protocol-relative na `//host`. Dapat literal na isulat ang host (hindi `https://{custom.host}/`).
7. **Allowlist ng external host.** Bawat `https://` host na binubuksan ng template ay dapat nakalista sa `allowedHosts` bilang purong host name (`"app.protectmyministry.com"`, walang protocol, path, o wildcard).
8. **Awtomatikong ine-encode sa URL ang bawat `{expression}`.** Ang value na tulad ng `a/b?c` ay nagiging `a%2Fb%3Fc`, kaya hindi kailanman mababago ng field data ang destinasyon. Huwag balutin ng `urlEncode()` ang mga value sa URL template; dodoblehin lang nito ang encoding.
9. **Bawat block ay may `type`, maliban sa mga input sa form.** Sa loob ng `fields` ng form block, at direkta sa mga **edit-screen** slot, maaaring isulat ang input bilang `{ "bind": "custom.key", "input": "select" }`. Sa ibang lugar, dapat nasa loob ng `{ "type": "form", "fields": [...] }` ang mga input. Huwag maglagay ng form block sa edit screen, dahil mayroon na itong form.
10. **Choices.** Kailangan ng `choices` ang mga field na `select` at `multiSelect`. Kailangan ng `choices` ang mga input na `select`, `multiSelect`, at `radio`, maliban kung nagbi-bind ang mga ito sa select field na nagdedeklara nito.
11. **Kailangan ng id ang mga section card.** Ang card sa section slot (halimbawa `summary.sections` sa `person.overview`) ay kailangan ng `id` bago ito mailagay ng `sections.order` bilang `"custom:<id>"`.
12. **Ang mga permission** ay mga string na `"<Api>.<ContentType>.<Action>"` mula sa `KNOWN_PERMISSIONS`, halimbawa `"MembershipApi.People.Edit"`. Ang block na may `permissions` ay ipinapakita lamang sa mga user na mayroon ng lahat ng ito. Ang hindi kilalang permission ay warning, dahil walang user ang magkakaroon nito. Ang `"MembershipApi.Domain.Admin"` ay pinapalawak sa mga indibidwal na permission sa pag-sign in at hindi kailanman lumalabas sa permissions ng user, kaya gamitin ang partikular na kailangan mo.
13. **Valid na `id`.** Dapat tumugma ang pack `id` sa `/^[a-z0-9][a-z0-9-]*$/` at dapat `1` ang `engine`.

---

## Pangunahing manifest (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| Field | Kailangan | Uri | Paglalarawan |
|---|---|---|---|
| `engine` | Oo | `1` | Bersyon ng engine (`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | Oo | `string` | Slug ng pack, `/^[a-z0-9][a-z0-9-]*$/`. Nananatiling pareho sa lahat ng bersyon ng pack. |
| `name` | Oo | `string` | Ipinapakita sa Settings → Customizations. |
| `description` | Hindi | `string` | Ano ang ginagawa ng pack. |
| `version` | Hindi | `string` | Sarili mong label (hal. `"1.2.0"`). Binibilang din ng B1Admin ang bawat na-publish na bersyon. |
| `allowedHosts` | Hindi | `string[]` | Mga purong host name na maaaring buksan ng `https://` URL template. |
| `objects` | Hindi | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | Mga custom field kada uri ng object. |
| `screens` | Hindi | `{ [screenId]: ScreenCustomization }` | Mga slot block, layout ng section, field override, at custom view kada screen. |
| `tables` | Hindi | `{ [tableId]: TableCustomization }` | Mga pagbabago sa column kada table. |
| `$schema` | Hindi | `string` | JSON Schema URL para sa mga editor. Hindi ito pinapansin ng engine. |

---

## Mga Custom Field (`objects`)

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

| Field key | Kailangan | Paglalarawan |
|---|---|---|
| `key` | Oo | Matatag na slug, `/^[a-z][a-z0-9_]*$/`. Dapat natatangi kada uri ng object. |
| `label` | Oo | Default na label kahit saan lumabas ang field. |
| `type` | Oo | Isa sa mga uri ng field sa ibaba. |
| `choices` | `select` / `multiSelect` | Bawat pagpipilian ay alinman sa `"Text"` o `{ "value": "Stored", "label"?: "Shown", "color"?: "<color>" }`. Dapat natatangi ang mga value. |
| `placeholder`, `helperText` | Hindi | Mga gabay sa input. |
| `defaultValue` | Hindi | Paunang value para sa mga bagong record. Dapat tumugma ito sa uri: boolean, numero, value ng pagpipilian, o array para sa `multiSelect`. |
| `required` | Hindi | Dapat may laman ang field sa mga edit screen. |
| `validation` | Hindi | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. Ang `pattern` ay regex source (walang slash) na hanggang 200 character. |
| `permissions` | Hindi | `{ view?, edit? }`. Mas mahigpit ang mga ito kaysa sa [default na permission](#objects-and-native-fields) ng object at ipinapatupad ng API. |
| `memberApp` | No | Person fields lamang. Ipinapakita ng `"view"` ang field sa sariling profile ng miyembro sa B1 app; hinahayaan ng `"edit"` ang miyembro na baguhin din ito, sa pamamagitan ng Directory Approval Group kapag mayroon ang simbahan. Kung wala ito, staff lamang ang makakakita ng field. Palaging makikita ng miyembro ang sarili niyang halaga, anuman ang sinasabi ng `permissions`. Hindi ito pinapayagan sa `personRef`, `groupRef`, `fundRef`, o `file` fields. Tingnan ang [Pagpapakita ng Field sa mga Miyembro](./custom-fields.md#showing-a-field-to-members). |
| `sort` | Hindi | Ayos sa mga pangkalahatang listahan ng field. |

**Mga uri ng field:** `text`, `textarea`, `number` (buo), `decimal`, `currency`, `boolean`, `date` (naka-store bilang `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (nagse-store ng record id), at `file`.

**Mga lumang uri ng person field** ay minamapa sa mga uri na ito para sa migration (`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`** ay JavaScript regular expression source (walang slash o flag, hanggang 200 character). Tinatanggihan ang mga pattern na maaaring mag-backtrack nang labis: paulit-ulit na group na may kasamang ibang repeat o `|`, gaya ng `(a+)+`, `([a-z]+)*` o `(\w+\s?)+`. Isulat ang `^\w+(\s\w+)*$` sa halip na `^(\w+\s?)+$`.

Kapag na-publish ang pack, nagagawa o na-a-update ang mga field nito. Lumalabas lamang ang mga ito sa mga lugar na inilagay ng pack (tingnan ang [pangunahing tuntunin](#ang-pangunahing-tuntunin-ang-mga-field-na-naka-define-sa-json-ay-hindi-kailanman-lumalabas-nang-kusa)). Kapag inalis ang field sa pack, naka-archive ang field. Hindi kailanman nabubura ang mga naka-store nitong value.

---

## Mga Screen (`screens`)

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

- **`slots`**: nagmamapa ng pangalan ng slot sa isang array ng block. Walang lumalabas sa mga slot na hindi pinupunan ng manifest. Tingnan ang [Mga screen, slot, at section](#screens-slots-and-sections) para sa bawat slot.
- **`sections`**: inililista ng `order` ang built-in section id at `custom:<cardId>` na id sa pagkakasunod-sunod ng pagpapakita. Ang mga section na hindi mo nilista ay nananatili sa natural nilang ayos pagkatapos ng mga nakalista. Tinatanggal ng `hidden` ang mga section at pinapalitan ng pangalan ng `labels` ang mga ito. Ang `person.overview`, `group.overview` at `dashboard` lamang ang may section; error ang `sections` sa iba.
- **`fieldOverrides`** (**para sa edit screen lamang**, hal. `person.edit`): naka-key sa native field path (`"person.membershipStatus"`) o `"custom.<key>"`. Ang bawat override ay `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`. Hindi maaaring parehong hidden at required ang isang field. Walang native form na mababago sa mga overview screen, kaya error ang `fieldOverrides` doon.
- **`customViews`**: mga drill-in na pahina na binubuksan sa `?view=custom:<id>`, bawat isa ay `{ id, label, icon?, permissions?, blocks }`. Available ang mga ito sa `person.overview` at `group.overview`.

**Mga edit screen** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) ay naglalagay ng slot input sa loob ng native form, kaya sabay silang nase-save dito. Sa mga overview screen, mangolekta ng value gamit ang `form` block, `inlineEdit` block, o `openModal` action na may kasamang form.

---

## Mga block

Tumatanggap ang bawat block ng mga **karaniwang key** na ito:

| Key | Paglalarawan |
|---|---|
| `id` | Mga letra, numero, `-`, at `_`. Dapat natatangi sa loob ng isang screen. Kailangan ng mga card na inilalagay ng `sections.order`. |
| `showIf` | Expression. Lalabas lamang ang block kapag totoo ito. |
| `permissions` | `string[]`. Dapat hawak ng user ang lahat ng ito. |
| `grid` | `{ xs?, sm?, md?, lg? }`, bawat isa ay 1–12 (MUI Grid columns). |

### Mga display widget

`{ "type": "<widget>", "bind": "<path>" }` o `{ "type": "<widget>", "expr": "<expression>" }`. Isa lamang sa `bind` at `expr` ang kailangan. Ang `link` at `image` ay maaari lamang gumamit ng `url`.

| Widget | Ipinapakita | Dagdag na key |
|---|---|---|
| `text` | Plain na teksto | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | Isang may kulay na chip | `colorMap` (value → color), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | Isang petsa na naka-localize | |
| `relativeDate` | "3 araw na ang nakalipas" / "sa loob ng 2 linggo" | |
| `age` | Edad sa taon mula sa petsa | |
| `currency` | Halaga ng pera | |
| `number` | Naka-format na numero | |
| `percent` | Mga porsyentong punto: lumalabas ang `42` bilang `42%` (hindi bahagi mula 0–1) | |
| `boolean` | Oo / Hindi | `trueLabel`, `falseLabel` |
| `email` | Isang link na `mailto:` | `copyable` |
| `phone` | Isang link na `tel:` | `copyable` |
| `link` | Isang link | `url` (URL template) o naka-bind na `url` value; `target` |
| `tagList` | Mga chip para sa array o text na pinaghihiwalay ng kuwit | `colorMap`, `defaultColor`, `variant` |
| `rating` | Mga bituin | `max` |
| `progress` | Progress bar | `max` (default 100) |
| `image` | Isang larawan | `url` o naka-bind na value. Ang image address mula sa `expr` ay naglo-load lamang mula sa `/path` sa loob ng app o `https://` host na nasa `allowedHosts`. |
| `markdown` | Na-render na Markdown (nalinis) | |
| `entityLink` | Isang link sa record gamit ang id | `entityType` (kinakailangan) |

Tumatanggap din ang bawat widget ng `label` (ipinapakita bilang caption, o bilang key sa `keyValueGrid`) at `emptyText` (ipinapakita kapag walang laman ang value). Ang field na `file` ay lumalabas bilang link sa na-upload na file (ang default na widget nito ay `link`). Ang `link` na **nagbi-bind** sa custom field na `url` (sa halip na `url` template) ay nagbubukas ng anumang `https://` address na hawak ng field. Ang allowlist ng host ay para lamang sa mga URL template na nakasulat sa manifest, at tinatanggihan pa rin ng B1Admin ang mga non-https na value sa runtime.

**Mga kulay:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### Mga layout block

| Uri | Key | Mga tala |
|---|---|---|
| `card` | `title`?, `subtitle`? (mga template), `icon`?, `children` | Card na may pamagat. Sa section slot, bigyan ito ng `id`. |
| `grid` | `spacing`?, `children` | Gumagamit ang mga anak ng sarili nilang `grid` span. |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (1–4), `items` | Ang `items` ay naglalaman ng mga display widget. Ang `label` ng bawat item ang key. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | Isang KPI tile. |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | Ang `title` at `text` ay mga template. |
| `divider` | `label`? | |

### Mga interactive block

| Uri | Key | Mga tala |
|---|---|---|
| `action` | Tingnan ang [Mga action](#actions-links--buttons). | Isang button o link. |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | Isang hilera ng button o isang menu. |
| `form` | `title`?, `submitLabel`?, `fields` | Inline na form na nagse-save ng mga naka-bind na value ng kasalukuyang record. Mga input lamang ang maaaring nasa `fields`. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | Nagpapakita ng isang value na may pencil button para i-edit ito sa mismong lugar. |

### Mga input

`{ "bind": "custom.key", "input": "<input>" }` sa loob ng `form.fields` o edit-screen slot. Isulat ang `{ "type": "input", ... }` para sa tahasang input block.

| Key | Paglalarawan |
|---|---|
| `input` | Isa sa mga uri ng input sa ibaba. Maaaring laktawan kapag ang `bind` ay tumutukoy sa field na naka-declare sa pack o native field: nagde-default ito ayon sa uri ng field (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... tingnan ang `DEFAULT_INPUT_FOR_FIELD_TYPE`). Kailangan para sa `heading`, `divider`, `infoText`, at mga field na hindi naka-declare. |
| `bind` | Ang value path na ine-edit ng input: `custom.<key>` o native field na maaaring i-edit, gaya ng `person.contactInfo.email`. Hindi ginagamit ng `heading`, `divider`, o `infoText`. Hindi maaaring i-bind ang native field na read-only. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | Ang default ay galing sa kahulugan ng naka-bind na field. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | Template para sa `heading` at `infoText`, o ang buong teksto ng pahintulot ng `consentCheckbox` (hiwalay sa maikling `label` nito). |
| `min`, `max`, `step` | Para sa `number`, `slider`, at `rating`. |

**Mga uri ng input:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, at ang layout-only na `heading`, `divider`, at `infoText`.

Warning ang input na hindi bagay sa uri ng field nito, halimbawa ang input na `date` na naka-bind sa field na `boolean`. Ang boolean ay tumatanggap ng `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select`, o `radio`. Ang field na `personRef` ay tumatanggap ng `personLookup`, ang `groupRef` ay `groupLookup`, at ang `fundRef` ay `fundLookup`.

---

## Mga action (Link at Button) {#actions-links--buttons}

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

| `action` | Kinakailangang key | Gawi |
|---|---|---|
| `openUrl` | `url` | Pinupunan ang URL template (bawat `{expr}` ay ine-encode sa URL), sinusuri ito gamit ang `isSafeActionUrl`, at binubuksan. Ang `target` ay `_blank` (binubuksan na may `rel="noopener noreferrer"`) o `_self`. |
| `navigate` | `to` | Navigation sa loob ng app papunta sa path template na nagsisimula sa iisang `/`, hal. `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | Kinokopya ang napunang template at nagpapakita ng kumpirmasyon. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | Nagbubukas ng dialog na may anumang block, kasama ang `form`. |
| `startWorkflow` | `workflowId` | Ini-enroll ang kasalukuyang tao sa isang workflow. Gumagana lamang sa mga person screen at table. |
| `triggerWebhook` | `webhookKey` | Nagpapadala ng event na `customization.action` kasama ang kasalukuyang record sa webhook na ang id o pangalan ay `webhookKey` (**Settings → Developer → Webhooks**). Dumadaan ito sa server, kaya walang sensitibong impormasyong umaabot sa browser. Kailangan nito ng record, kaya hindi ito pinapayagan sa `dashboard`. |

Iba pang key: `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon`; kailangan ng `icon` ang `icon`), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` (mula sa [Icons](#icons)), at `confirm` (`{ title, message, confirmLabel? }`, kung saan ang `message` ay template). Error ang key na kabilang sa ibang uri ng action, halimbawa ang `to` sa `openUrl`.

**Mga tuntunin sa URL:**

| Nagsisimula ang URL sa | Pinapayagan? |
|---|---|
| `https://<literal host>` | Oo, kung nasa `allowedHosts` ang host |
| `mailto:`, `tel:` | Oo |
| `/path` (sa loob ng app) | Oo |
| `{expression}` (walang literal na prefix) | Hindi. Hindi masusuri ang destinasyon. |
| `https://{expression}` | Hindi. Dapat literal ang host. |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, o anuman | Hindi |
| Anumang naglalaman ng `\` (hal. `/\evil.com`, `/foo\bar`) | Hindi. Binabasa ng browser ang `\` bilang `/`. |
| `https://user:pass@host` | Hindi |

---

## Mga table (`tables`)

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

- **`mode: "patch"`** (default) ay pinapanatili ang mga built-in na column. Ilista ang **built-in column id** para i-override ang `label`, `display`, `width`, `align`, `sortable`, o `hidden` nito, o para ilipat ito. Ilista ang **bagong id** na may `bind` o `expr` para magdagdag ng column. Idinadagdag ang mga bagong column bago ang mga huling system column (`edit`, `actions`, `deleteOption`), maliban kung inilagay ito ng `before`/`after`. Tumatakbo ang mga paglipat ayon sa pagkakasunod-sunod ng listahan at maaaring tumukoy sa mga column na idinagdag sa mas huling bahagi ng listahan.
- **`mode: "replace"`** ay eksaktong ipinapakita ang mga nakalistang column ayon sa pagkakasunod-sunod ng listahan. Pinapanatili ng nakalistang built-in id ang native na paraan ng pagpapakita nito. Hindi pinapansin ang `before` at `after`.
- **Mga column key:** `id`, `label`, `bind` | `expr`, `display` (anumang display widget; default ang widget ng naka-bind na field, kaya ang naka-bind na `select` ay `badge` at ang naka-bind na `boolean` ay `boolean`), `colorMap` / `defaultColor` (`badge` / `tagList`), `url` + `target` (`link`), `trueLabel` / `falseLabel` (`boolean`), `max` (`rating` / `progress`), `entityType` (`entityLink`), `width` (pixels o CSS length gaya ng `"120px"` o `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (tinatanggal nang buo), `defaultVisible` (ang `false` ay makikita sa column picker pero naka-off bilang default), `before` / `after`, `permissions`, at `exportable` (kasama sa CSV export; default ay true).
- **Saklaw ng row:** `row` (at ang pangalan ng object, hal. `person`, na pareho ang record), `custom` (ang custom value ng row), `user` at `church`.
- Maaari pa ring ipakita at itago ng mga user ang mga column nila. Ibinabalik sila ng **Reset to church default** sa layout ng manifest.

---

## Mga expression at template

### Mga pangalan sa saklaw

| Saan | Mga pangalan |
|---|---|
| Screen na may record (hal. `person.overview`) | `<objectType>` (hal. `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| Mga table (column, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

Ang `user` ang naka-sign in na user (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). Ang `church` ang kasalukuyang simbahan (`church.id`, `church.name`, `church.subDomain`). Error ang pagbasa ng hindi kilalang pangalan. Warning ang pagbasa ng hindi kilalang native path (hal. `person.contactInfo.emial`).

### Syntax

- Mga literal: `'text'`, `"text"`, `12`, `1.5`, `true`, `false`, `null`, mga array na `[a, ...b]`, at mga object na `{ a: 1, ...c }`.
- Mga path: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- Mga operator: `!`, unary `-`, `*`, `/`, `%`, `+` (nagdaragdag ng numero, kung hindi ay nagdudugtong ng teksto), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :`, at mga panaklong. Ang `<`, `>`, `<=` at `>=` ay `false` kapag walang laman ang alinmang panig (`null`, wala, `''`), kaya ang `age(person.birthDate) < 18` ay false para sa taong walang birth date.
- Lambda: `x => x.id` at `(x, i) => i`. Gumagana lamang bilang argumento sa `map`, `filter`, at `find`.
- Hindi pinapayagan: `===`, `!==`, `=`, method call, `__proto__`, `prototype` at `constructor`. Limitado ang expression sa 200 antas ng nesting at 2,000 character.
- May budget ang bawat pagsusuri: 10,000 hakbang, 200 antas ng nesting sa runtime (kasama ang recursion sa pamamagitan ng lambda), 50,000 character na nabuo ang teksto, at 5,000 item na listahan. Kapag lumampas ang expression, nabibigo ito, at dahil doon ay nakatago ang `showIf` block sa halip na mag-freeze ang screen.

### Mga template

Ang mga text prop ay naglalagay ng expression sa loob ng braces: `"Last cleared on {formatDate(custom.bg_check_date)}."`. Mga template ang mga prop na ito: `title` at `text` ng alert, `title` at `subtitle` ng card, `helperText` ng stat, ang `text` ng `heading` / `infoText` / `copyToClipboard`, `title` ng modal, `message` ng confirm, `url`, at `to`. Ang mga nawawalang value ay lumalabas na walang laman na teksto. Sa `url` at `to`, bawat value ay naka-URL-encode.

### Mga built-in na function {#built-in-functions}

| Function | Paglalarawan |
|---|---|
| `daysSince(date)` | Buong araw mula sa `date` hanggang ngayon (`null` kung walang laman). |
| `daysUntil(date)` | Buong araw mula ngayon hanggang sa `date`. |
| `age(date)` | Buong taon mula sa `date`, hal. `age(person.birthDate)`. `null` kung walang laman, hindi wasto, o nasa hinaharap. |
| `yearsSince(date)` | Buong taon na lumipas mula sa `date`, hal. `yearsSince(custom.baptism_date)`. `null` kung walang laman; negatibo para sa mga petsa sa hinaharap. |
| `today()` | Petsa ngayon sa lokal na oras bilang `'YYYY-MM-DD'`. |
| `formatDate(date, format?)` | `short` (default), `long`, `iso`, `monthDay`, `monthYear`, o `dateTime`. Ang mga value na `YYYY-MM-DD` (at ang midnight-UTC na anyo ng API, `YYYY-MM-DDT00:00:00.000Z`) ay mga lokal na petsa, kaya hindi kailanman nagbabago ng araw ang mga ito. |
| `formatCurrency(amount, code?)` | hal. `$1,234.50` (default `USD`). |
| `formatNumber(n, decimals?)` | hal. `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | Uri ng letra at whitespace ng teksto. |
| `concat(a, b, ...)` | Pinagdugtong na teksto. Kung array ang unang argumento, nagbabalik ito ng iisang pinagsamang array. |
| `coalesce(a, b, ...)` | Ang unang value na hindi `null`, wala, o `''`. |
| `includes(listOrText, value)` | Pagsubok kung kasapi o bahagi ng teksto. |
| `len(v)` | Haba ng listahan o teksto, o bilang ng key ng object. Tumatanggap din ang mga function ng listahan ng JSON-encoded na listahan, gaya ng hilaw na multiSelect value na `'["a","b"]'`. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | Mga helper para sa listahan. Nagbabalik ang `find` ng `null` kapag walang tumugma. |
| `join(list, sep?)`, `split(text, sep?)` | Ang default na separator ay `', '` para sa `join` at `','` para sa `split` (tinatanggal ang whitespace ng mga bahagi). |
| `replace(text, search, replacement)` | Pinapalitan ang bawat lumitaw. Plain text, hindi regex. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | Tumatanggap din ng listahan ang `min` at `max`. |
| `toNumber(v)`, `toString(v)` | Nagbabalik ng `null` ang `toNumber` kapag hindi numero ang value. Ginagawang `''` ng `toString` ang `null`. |
| `urlEncode(v)` | `encodeURIComponent`. Hindi kailangan sa loob ng URL template. |
| `isEmpty(v)`, `isNotEmpty(v)` | Ang walang laman ay `null`, wala, blangkong teksto, `[]`, o `{}`. |

### Mga karaniwang pattern

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## Pagsasama-sama ng mga pack

Maaaring i-enable ng simbahan ang ilang pack, halimbawa *Background Checks*, *Accounting GL Codes* at isang pack ng override na partikular sa simbahan. Pinagsasama ng `mergeCustomizationManifests` ang mga ito ayon sa stored na pagkakasunod-sunod, at ang mga susunod na pack ang nananaig sa salungatan:

- Pinagsasama ang `allowedHosts` (union).
- **Mga field** ay pinagsasama ayon sa `key`, at ang mas huling kahulugan ang pumapalit sa naunang kahulugan.
- **Mga slot** ay pinagdudugtong: idinadagdag ang mga block ng bawat pack.
- **`sections`**: ang mas huling `order` ang pumapalit sa naunang `order`, pinagsasama ang mga listahan ng `hidden`, at pinagsasama ang `labels`.
- **`fieldOverrides`** ay pinagsasama nang property kada property.
- **`customViews`** ay pinagsasama ayon sa `id`.
- **Mga table** sa `patch` mode ay pinagsasama column kada column, kaya maaaring itago o ilipat ng susunod na pack ang column na idinagdag ng naunang pack. Itinatapon ng susunod na table na `replace` ang mga naunang column. Ang huling ibinigay na value ang kinukuha ng `defaultSort`. Nagdadagdag-dagdag ang `rowActions` at pinapalitan ayon sa `id`.

---

## Mga catalog {#catalogs}

### Mga object at native field {#objects-and-native-fields}

| Uri ng object | Label | Default na permission sa pagtingin / pag-edit | Native fields (`*` = read-only) |
|---|---|---|---|
| `person` | Tao | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Sambahayan | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Group | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Miyembro ng Group | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Fund | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Donasyon | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Batch ng Donasyon | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Campaign | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Event | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | Plano | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Task | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Kanta | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Campus | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### Mga screen, slot, at section {#screens-slots-and-sections}

| Screen id | Screen | Record | Edit screen | Slots | Built-in na section |
|---|---|---|---|---|---|
| `person.overview` | Record ng tao | `person` | Hindi | `identity.header` — Sa ilalim ng pangalan ng tao sa identity card<br />`identity.badges` — Mga chip sa tabi ng membership status sa identity card<br />`identity.details` — Dagdag na hilera sa contact details ng identity card<br />`identity.actions` — Mga button sa ibaba ng identity card<br />`summary.top` — Sa itaas ng mga summary card (alert, banner)<br />`summary.sections` (section slot) — Mga card sa gitna ng mga summary section; bigyan ng id ang bawat card para maiayos ito gamit ang `custom:<id>`<br />`summary.bottom` — Sa ibaba ng mga summary card | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />Sumusuporta sa `customViews` |
| `person.edit` | I-edit ang tao | `person` | Oo | `before.name` — Mga input sa itaas ng mga field ng pangalan<br />`after.contact` — Mga input pagkatapos ng mga contact field<br />`after.demographics` — Mga input pagkatapos ng membership status, birth date, kasarian, at iba pang demograpiko<br />`custom.sections` — Dagdag na card ng mga input sa dulo ng form<br />`actions` — Mga button sa tabi ng Save / Cancel | — |
| `person.create` | Magdagdag ng tao | `person` | Oo | `fields.extra` — Mga input pagkatapos ng built-in na field ng pangalan at email | — |
| `person.giving` | Donasyon ng tao | `person` | Hindi | `header.actions` — Mga button sa header ng giving<br />`summary.top` — Sa itaas ng listahan ng donasyon<br />`summary.bottom` — Sa ibaba ng listahan ng donasyon | — |
| `group.overview` | Record ng group | `group` | Hindi | `header.badges` — Mga chip sa tabi ng pamagat ng record<br />`header.actions` — Mga button sa header ng record<br />`overview.top` — Sa itaas ng overview ng group<br />`overview.sections` (section slot) — Mga card sa gitna ng mga overview section; bigyan ng id ang bawat card para maiayos ito gamit ang `custom:<id>`<br />`overview.bottom` — Sa ibaba ng overview ng group | `members`, `sessions`, `calendar`, `health`, `notes`<br />Sumusuporta sa `customViews` |
| `group.edit` | I-edit ang group | `group` | Oo | `fields.extra` — Mga input pagkatapos ng built-in na field ng group<br />`custom.sections` — Dagdag na card ng mga input sa dulo ng form | — |
| `fund.overview` | Record ng fund | `fund` | Hindi | `header.badges` — Mga chip sa tabi ng pamagat ng record<br />`header.actions` — Mga button sa header ng record<br />`overview.top` — Sa itaas ng mga donasyon ng fund<br />`overview.details` — Mga detalyeng key/value sa ilalim ng pangalan ng fund<br />`overview.bottom` — Sa ibaba ng mga donasyon ng fund | — |
| `fund.edit` | I-edit ang fund | `fund` | Oo | `fields.extra` — Mga input pagkatapos ng built-in na field ng fund | — |
| `donationBatch.overview` | Batch ng donasyon | `donationBatch` | Hindi | `header.actions` — Mga button sa header ng batch<br />`summary.top` — Sa itaas ng mga donasyon ng batch<br />`summary.bottom` — Sa ibaba ng mga donasyon ng batch | — |
| `donation.edit` | I-edit ang donasyon | `donation` | Oo | `fields.extra` — Mga input pagkatapos ng built-in na field ng donasyon | — |
| `campaign.overview` | Record ng campaign | `campaign` | Hindi | `header.badges` — Mga chip sa tabi ng pamagat ng record<br />`header.actions` — Mga button sa header ng record<br />`overview.top` — Sa itaas ng progreso ng pledge<br />`overview.bottom` — Sa ibaba ng progreso ng pledge | — |
| `campaign.edit` | I-edit ang campaign | `campaign` | Oo | `fields.extra` — Mga input pagkatapos ng built-in na field ng campaign | — |
| `plan.overview` | Service plan | `plan` | Hindi | `header.badges` — Mga chip sa tabi ng pamagat ng record<br />`header.actions` — Mga button sa header ng record<br />`overview.top` — Sa itaas ng mga item at team ng plano<br />`overview.bottom` — Sa ibaba ng mga item at team ng plano | — |
| `task.overview` | Task | `task` | Hindi | `header.badges` — Mga chip sa tabi ng pamagat ng record<br />`header.actions` — Mga button sa header ng record<br />`details.extra` — Dagdag na hilera sa detalye ng task<br />`overview.bottom` — Sa ibaba ng usapan ng task | — |
| `task.edit` | I-edit ang task | `task` | Oo | `fields.extra` — Mga input pagkatapos ng built-in na field ng task | — |
| `dashboard` | Dashboard | — | Hindi | `top` — Sa itaas ng mga card ng dashboard<br />`sections` (section slot) — Mga card sa gitna ng mga card ng dashboard; bigyan ng id ang bawat card para maiayos ito gamit ang `custom:<id>`<br />`bottom` — Sa ibaba ng mga card ng dashboard | `plans`, `tasks`, `groups` |
| `event.overview` | Event | `event` | Hindi | `header.actions` — Mga button sa header ng event<br />`details.extra` — Dagdag na hilera sa detalye ng event<br />`overview.bottom` — Sa ibaba ng detalye ng event | — |
| `registrations.overview` | Mga pagpaparehistro sa event | `event` | Hindi | `header.actions` — Mga button sa header ng mga pagpaparehistro<br />`summary.top` — Sa itaas ng listahan ng pagpaparehistro<br />`summary.bottom` — Sa ibaba ng listahan ng pagpaparehistro | — |

Tanging ang mga screen na may built-in na section (o section slot) ang tumatanggap ng `sections`; sa iba, error ito sa halip na tahimik na walang epekto.

### Mga table

| Table id | Table | Row | Built-in na column id |
|---|---|---|---|
| `people.directory` | Direktoryo ng tao | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | Mga group | `group` | `name`, `memberCount`, `actions` |
| `group.members` | Mga miyembro ng group | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | Mga fund | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | Mga donasyon ng fund | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | Mga batch ng donasyon | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | Mga donasyon sa batch | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | Mga donasyon ng tao | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | Mga campaign | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | Mga task | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | Mga service plan | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | Mga pagpaparehistro sa event | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### Mga icon {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## Pag-validate at pagsubok

I-validate bago mag-publish (o bago ibigay sa admin ang JSON na isinulat ng AI). Ayusin ang bawat **error** (hinaharangan ang pag-publish) at bawat **warning**.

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
