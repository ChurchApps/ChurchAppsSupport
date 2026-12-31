---
title: "Personnalisations"
description: "Rédigez un pack de personnalisation B1 Admin : un fichier JSON qui ajoute des champs personnalisés à n'importe quel objet ChurchApps et les place sur les écrans, les formulaires et les tableaux."
---

# Personnalisations

<YouTube id="F22CIuyo8zg" title="Créer vos propres personnalisations dans B1" />

Une personnalisation d'église est **un seul fichier JSON** (un « pack »). Dans ce fichier unique, vous définissez :

1. **Des champs personnalisés** sur n'importe quel objet ChurchApps (personnes, groupes, fonds, dons, campagnes, événements et plus), sous `objects.<objectType>.fields`.
2. **Tous les endroits où ces champs apparaissent** : badges, détails et cartes sur les écrans de fiche, champs de saisie sur les formulaires de modification, formulaires en ligne et boîtes de dialogue, colonnes de tableau, et boutons qui ouvrent un lien ou copient une valeur.

Rédiger un pack ne demande ni code, ni déploiement, ni mise à jour de l'application. Vous collez ou téléversez le JSON dans **Paramètres → Personnalisations** (ou vous chargez un pack de démarrage et le modifiez). B1Admin valide le pack avec `@churchapps/customizations` et refuse de le publier tant que chaque erreur n'est pas corrigée ; il signale chaque erreur avec son chemin JSON exact. Les packs sont stockés dans la base de données de l'église, avec l'historique des versions et une restauration en un clic.

La section Personnalisations a remplacé l'ancienne section **Champs personnalisés**, et les champs de personne existants de chaque église ont été déplacés dans un pack nommé **Champs personnalisés des personnes** (`legacy-person-fields`). Cette même section contient aussi la liste des **Titres** ; consultez [Champs personnalisés](./custom-fields.md) pour les deux.

> ### La règle essentielle : les champs définis en JSON n'apparaissent jamais automatiquement
>
> Déclarer un champ dans `objects.<entity>.fields` crée seulement son espace de stockage. Rien n'apparaît tant que vous ne l'avez pas placé. Placez chaque champ explicitement à chaque endroit où vous voulez le voir ou le modifier :
>
> | Pour... | Placez le champ dans... |
> |---|---|
> | L'afficher sur une fiche | Un emplacement d'écran d'aperçu, par exemple `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | Le modifier avec la fiche | Un emplacement d'écran de modification : `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | Le modifier directement sur la page de la fiche | Un bloc `form` dans une carte, un bloc `inlineEdit`, ou une action `openModal` qui contient un formulaire |
> | L'afficher dans une liste | Une colonne dans `tables.<tableId>`, par exemple `people.directory`, `funds.list`, `groups.list` |
> | L'utiliser dans un lien ou un bouton | Un modèle `{custom.<key>}` dans une `action` (`openUrl`, `copyToClipboard`, `navigate`) |
>
> Un champ que vous déclarez sans jamais le placer est stocké et conservé, mais invisible. C'est voulu : vous décidez exactement ce que chaque écran affiche.

Ce guide est autonome : les [règles](#rules), [trois exemples complets](#example-1-background-checks) que vous pouvez copier, et une [référence](#top-level-manifest-customizationmanifest) complète de chaque écran, emplacement, tableau, bloc, champ de saisie, action, icône et fonction. Un schéma JSON pour l'autocomplétion dans l'éditeur est publié à `@churchapps/customizations/schema/customization.v1.schema.json`.

---

## Rédiger un pack

1. **Choisissez un identifiant et un nom.** `id` est un slug permanent (`grace-child-safety`). `name` est ce que les administrateurs voient.
2. **Déclarez vos champs** sous `objects.<objectType>.fields`, chacun avec une `key` permanente (`bg_check_status`), un `label` et un `type`.
3. **Placez chaque champ.** Pour chacun, décidez où il est **modifié** (un emplacement d'écran de modification, ou un `form` en ligne) et où il est **affiché** (badges, détails, cartes, colonnes de tableau). Voir le tableau ci-dessus.
4. **Validez.** Collez le JSON dans **Paramètres → Personnalisations → Ajouter un pack**. Les erreurs et les avertissements apparaissent au fur et à mesure que vous tapez, chacun avec son chemin JSON. Vous pouvez aussi exécuter `npx churchapps-customizations validate my-pack.json --strict`.
5. **Publiez**, puis ouvrez une fiche pour vérifier le résultat. Modifiez et republiez à tout moment ; chaque version est conservée, et **Historique** permet de revenir en arrière en un clic. Si un pack ne fonctionne plus correctement sur un écran, activez le **Mode sans échec** dans Paramètres → Personnalisations pour suspendre tous les packs dans votre navigateur.

Partez de l'un des exemples ci-dessous ou d'un pack de démarrage intégré (**Charger un pack de démarrage** dans l'éditeur) plutôt que d'un fichier vide.

### Utiliser un assistant IA

Comme les packs suivent un schéma strict et entièrement documenté, un assistant IA peut en rédiger ou en mettre à jour un pour vous. Donnez-lui cette page (copiez son texte, ou son adresse si l'assistant peut naviguer sur le web) et décrivez ce que vous voulez en termes simples, par exemple : *« En vous appuyant sur ce guide, rédige un pack de personnalisation B1Admin qui ajoute un champ de taille de t-shirt aux personnes, nous permet de le modifier sur le formulaire de modification de la personne, et l'affiche comme colonne dans l'annuaire des personnes. »* Pour modifier un pack existant, utilisez **Télécharger le .json** dans Paramètres → Personnalisations et donnez aussi ce fichier à l'assistant.

Collez sa réponse dans l'éditeur. B1Admin la valide comme tout autre pack ; si l'assistant a fait une erreur, vous verrez exactement le chemin à corriger (ou vous pouvez renvoyer les erreurs à l'assistant). Rappelez-lui la règle essentielle si un champ qu'il a déclaré n'apparaît nulle part.

---

## Exemple 1 : Vérifications d'antécédents {#example-1-background-checks}

Champs de personne pour le statut de la vérification d'antécédents, sa date et l'identifiant du dossier. Un badge de statut sur la fiche de la personne, un bouton qui ouvre la vérification dans Protect My Ministry, une carte **Child Safety** avec un formulaire en ligne pour mettre à jour les valeurs, et une colonne **BG Check** dans l'annuaire des personnes.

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

Emplacement de chaque champ :

| Champ | Modifié dans | Affiché dans |
|---|---|---|
| `bg_check_status` | Le formulaire de la carte Child Safety | Le badge d'identité, l'alerte d'expiration, la colonne **BG Check** |
| `bg_check_date` | Le formulaire de la carte Child Safety | La colonne **BG Check Date** (désactivée par défaut ; les utilisateurs l'activent dans le sélecteur de colonnes) |
| `pmm_applicant_id` | Le formulaire de la carte Child Safety | Le lien du bouton **View Background Check** |

## Exemple 2 : Codes comptables (GL) des fonds

Champs de fonds pour un code de grand livre, un service et un indicateur de fonds affectés. Des champs de saisie dans le formulaire de modification du fonds, une grille de détails et des badges sur la page du fonds, un bouton **Copy GL Code**, et trois colonnes dans la liste des fonds.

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

## Exemple 3 : Détails d'un petit groupe

Champs de groupe pour une salle de réunion, la garde d'enfants et un lien vers le programme. Des champs de saisie dans le formulaire de modification du groupe, un badge et une carte **Group Details** sur la page du groupe (placée avant la liste des membres), et une colonne **Room** dans la liste des groupes.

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

### Packs de démarrage intégrés

`STARTER_PACKS` contient douze packs complets. Chacun se valide sans aucune erreur ni avertissement, et chacun place chaque champ qu'il déclare. Chargez-en un depuis **Charger un pack de démarrage** dans l'éditeur pour le lire ou l'adapter :

| Identifiant du pack | Ce qu'il fait |
|---|---|
| `background-checks` | Champs de personne `bg_check_status`, `bg_check_date` et `pmm_applicant_id`. Ajoute un badge de statut, des boutons **View** et **Order Background Check** conditionnels, une alerte de renouvellement après 700 jours, une carte **Child Safety & Screening** avec formulaire en ligne, et une colonne **BG Check** dans l'annuaire des personnes. |
| `accounting-gl-codes` | Champs de fonds `gl_account_code`, `restricted_fund` et `department`. Ajoute des champs de saisie dans le formulaire de modification du fonds, des badges et des détails sur la page du fonds, et des colonnes dans la liste des fonds. |
| `small-group-details` | Champs de groupe `childcare_provided`, `curriculum_url` et `meeting_notes`. Ajoute des champs de saisie dans le formulaire de modification du groupe, un badge, un bouton de copie de lien et une carte de détails sur la page du groupe, et des colonnes dans la liste des groupes. |
| `pastoral-care` | Champs de personne `baptism_date`, `salvation_date`, `care_priority` et `pastoral_shepherd`. Ajoute des champs de saisie dans le formulaire de modification de la personne, un badge de priorité d'accompagnement, et une carte **Pastoral Care** sur la page de la personne. |
| `kids-medical` | Champs de personne `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` et `emergency_contact_phone`. Ajoute des champs de saisie dans le formulaire de modification de la personne, un badge et une alerte **Allergies**, un bouton **Call Emergency Contact**, une carte **Medical & Emergency**, et des colonnes allergies et téléphone d'urgence dans l'annuaire des personnes. |
| `guest-follow-up` | Champs de personne `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` et `next_steps`. Ajoute des champs de saisie dans les formulaires d'ajout et de modification, un menu **Follow Up** (appel, courriel et une boîte de dialogue **Log Follow-Up**), une alerte de rappel, une carte **Guest Follow-Up**, et des colonnes de première visite et de suivi dans l'annuaire des personnes. |
| `volunteer-onboarding` | Champs de personne `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` et `volunteer_agreement_signed`. Ajoute des champs de saisie dans le formulaire de modification de la personne, une carte de progression de l'intégration, une vue personnalisée **Volunteer Profile** avec un formulaire de modification rapide, et des colonnes de compétences et de taille de t-shirt dans l'annuaire des personnes. |
| `membership-leadership` | Champs de personne `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` et `leadership_term_end`. Renomme le préfixe du nom en **Title**, ajoute des champs de saisie dans le formulaire de modification de la personne, un badge de rôle, des alertes de fin de mandat, une carte **Membership & Leadership**, et des colonnes membre depuis et rôle dans l'annuaire des personnes. |
| `giving-statements` | Champs de personne `statement_delivery`, `statement_email` et `statement_addressee`, et champs de dons `in_kind_item` et `receipt_requested`. Ajoute des champs de saisie dans les formulaires de modification de la personne et du don, des préférences de relevé et des actions de numéro de donateur sur la page des dons de la personne, et des colonnes dans l'annuaire des personnes et dans les tableaux des lots de dons et des dons de la personne. |
| `batch-deposits` | Champs de lot de dons `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` et `reconciled`. Ajoute une boîte de dialogue **Record Count & Deposit**, des statistiques comptées/saisies/écart et des alertes d'écart sur la page du lot, des colonnes de dépôt dans la liste des lots, et une carte **Offering Counting Checklist** placée après Giving sur le tableau de bord. |
| `service-plan-production` | Champs de plan `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` et `production_notes`. Ajoute des badges, une boîte de dialogue **Production Details**, une carte **Sermon** avec modification en ligne et une carte **Production Notes** sur le plan de service, et des colonnes de prédication dans la liste des plans. |
| `task-event-tracking` | Champs de tâche `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` et `estimated_hours`, et champs d'événement `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` et `room_condition_notes`. Ajoute des champs de saisie de tâche, des badges de priorité, un interrupteur **Acknowledged** en ligne et des colonnes de priorité dans la liste des tâches, ainsi qu'une boîte de dialogue **Setup & Room Check**, des détails de mise en place, une évaluation de l'état de la salle et une statistique de fréquentation prévue sur les événements. |

---

## Règles {#rules}

`validateCustomizationManifest` applique toutes ces règles :

1. **Des données, pas du code.** Aucun JavaScript, HTML ni CSS nulle part. Chaque valeur dynamique est une **expression** sandboxée (`showIf`, `expr`) ou un **modèle** avec des parties `{expression}`.
   - Utilisez **`==` et `!=`**. **`===` et `!==` sont des erreurs de syntaxe.** `==` est strict, sauf que `null` et une valeur absente sont considérés comme égaux (`custom.x == null` est vrai lorsque `x` n'a jamais été renseigné).
   - **Pas d'appels de méthode.** Écrivez `lower(s)`, et non `s.toLowerCase()` ; `map(list, x => x.id)`, et non `list.map(...)`. Seules les [fonctions intégrées](#built-in-functions) existent.
2. **Les clés inconnues sont des erreurs, partout.** Le validateur propose la clé valide la plus proche (`unknown field "colour". Did you mean "color"?`).
3. **Seuls les identifiants du catalogue.** Les identifiants d'écran, les noms d'emplacement, les identifiants de section, de tableau et de colonne intégrée, les icônes, les types de widget, de champ de saisie et d'action, ainsi que les fonctions doivent provenir des [catalogues](#catalogs). Les fautes de frappe sont des erreurs, pas des opérations silencieusement sans effet.
4. **Déclarez les champs personnalisés, puis placez-les.** Placez chaque champ sous `objects.<objectType>.fields` et lisez-le comme `custom.<key>`. Un champ déclaré n'apparaît **nulle part** dans B1 Admin tant qu'un emplacement, un formulaire, une colonne de tableau ou une action ne l'utilise pas ; placez donc chaque champ à l'endroit où on le modifie et à l'endroit où on le voit. (`memberApp` est distinct : il place un champ de personne sur le profil du membre dans l'application B1.) Un `custom.<key>` non déclaré est un **avertissement** et non une erreur, car un autre lot peut le déclarer.
5. **Les clés de champ sont permanentes.** `key` doit correspondre à `/^[a-z][a-z0-9_]*$/` (par exemple `bg_check_status`). Les valeurs sont stockées par clé : renommer une clé rend les données existantes orphelines. Modifiez plutôt le `label`.
6. **Seules les URL sûres.** Les actions `openUrl` et les modèles `url` des `link`/`image` doivent **commencer par un littéral** `https://<host>`, `mailto:`, `tel:` ou un `/chemin` interne à l'application. `http://`, `javascript:`, `data:`, `vbscript:`, `file:` et `//host` (sans protocole) sont refusés. L'hôte doit être écrit en dur (et non `https://{custom.host}/`).
7. **Liste blanche des hôtes externes.** Chaque hôte `https://` qu'un modèle ouvre doit figurer dans `allowedHosts` sous forme de nom d'hôte seul (`"app.protectmyministry.com"`, sans protocole, chemin ni caractère générique).
8. **Chaque `{expression}` dans une URL est encodée automatiquement.** Une valeur comme `a/b?c` devient `a%2Fb%3Fc`, de sorte que les données d'un champ ne peuvent jamais modifier la destination. N'enveloppez pas les valeurs dans `urlEncode()` dans les modèles d'URL, car cela les encoderait deux fois.
9. **Chaque bloc a un `type`, sauf les champs de saisie dans les formulaires.** Dans les `fields` d'un bloc `form`, et directement dans les emplacements d'un **écran de modification**, un champ de saisie peut s'écrire `{ "bind": "custom.key", "input": "select" }`. Partout ailleurs, les champs de saisie doivent se trouver dans `{ "type": "form", "fields": [...] }`. Ne placez jamais de bloc `form` sur un écran de modification, car il dispose déjà d'un formulaire.
10. **Choix.** Les champs `select` et `multiSelect` exigent `choices`. Les champs de saisie `select`, `multiSelect` et `radio` exigent `choices`, sauf s'ils lient un champ `select` qui les déclare déjà.
11. **Les cartes de section ont besoin d'identifiants.** Une carte dans un emplacement de section (par exemple `summary.sections` sur `person.overview`) doit avoir un `id` avant que `sections.order` puisse la placer sous la forme `"custom:<id>"`.
12. **Les permissions** sont des chaînes `"<Api>.<ContentType>.<Action>"` issues de `KNOWN_PERMISSIONS`, par exemple `"MembershipApi.People.Edit"`. Un bloc avec `permissions` n'est affiché qu'aux utilisateurs qui détiennent toutes ces permissions. Une permission inconnue est un avertissement, car aucun utilisateur ne la détiendrait. `"MembershipApi.Domain.Admin"` est développé en permissions individuelles à la connexion et n'apparaît jamais dans les permissions d'un utilisateur ; utilisez donc la permission précise dont vous avez besoin.
13. **Un `id` valide.** L'`id` du pack doit correspondre à `/^[a-z0-9][a-z0-9-]*$/` et `engine` doit valoir `1`.

---

## Manifeste de premier niveau (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| Champ | Obligatoire | Type | Description |
|---|---|---|---|
| `engine` | Oui | `1` | Version du moteur (`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | Oui | `string` | Slug du pack, `/^[a-z0-9][a-z0-9-]*$/`. Reste identique d'une version à l'autre du pack. |
| `name` | Oui | `string` | Affiché dans Paramètres → Personnalisations. |
| `description` | Non | `string` | Ce que fait le pack. |
| `version` | Non | `string` | Votre propre étiquette (par exemple `"1.2.0"`). B1Admin numérote aussi chaque version publiée. |
| `allowedHosts` | Non | `string[]` | Noms d'hôte seuls que les modèles d'URL `https://` peuvent ouvrir. |
| `objects` | Non | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | Champs personnalisés par type d'objet. |
| `screens` | Non | `{ [screenId]: ScreenCustomization }` | Blocs d'emplacement, mise en page des sections, remplacements de champs et vues personnalisées par écran. |
| `tables` | Non | `{ [tableId]: TableCustomization }` | Modifications de colonnes par tableau. |
| `$schema` | Non | `string` | URL du schéma JSON pour les éditeurs. Le moteur l'ignore. |

---

## Champs personnalisés (`objects`)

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

| Clé de champ | Obligatoire | Description |
|---|---|---|
| `key` | Oui | Slug stable, `/^[a-z][a-z0-9_]*$/`. Doit être unique par type d'objet. |
| `label` | Oui | Libellé par défaut partout où le champ apparaît. |
| `type` | Oui | L'un des types de champ ci-dessous. |
| `choices` | `select` / `multiSelect` | Chaque choix est soit `"Texte"`, soit `{ "value": "Stocké", "label"?: "Affiché", "color"?: "<couleur>" }`. Les valeurs doivent être uniques. |
| `placeholder`, `helperText` | Non | Indications pour la saisie. |
| `defaultValue` | Non | Valeur initiale des nouvelles fiches. Elle doit correspondre au type : un booléen, un nombre, une valeur de choix, ou un tableau pour `multiSelect`. |
| `required` | Non | Le champ doit être rempli dans les écrans de modification. |
| `validation` | Non | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. `pattern` est la source d'une expression régulière (sans barres obliques) d'au plus 200 caractères. |
| `permissions` | Non | `{ view?, edit? }`. Elles sont plus strictes que les [permissions par défaut](#objects-and-native-fields) de l'objet et sont appliquées par l'API. |
| `memberApp` | Non | Champs de personne uniquement. `"view"` affiche le champ sur le profil du membre dans l'application B1 ; `"edit"` permet en plus au membre de le modifier, par l'intermédiaire du groupe d'approbation du répertoire lorsque l'église en a un. Sans cette option, seul le personnel voit le champ. Le membre voit sa propre valeur quels que soient les `permissions`. Non autorisé sur les champs `personRef`, `groupRef`, `fundRef` ou `file`. Voir [Afficher un champ aux membres](./custom-fields.md#showing-a-field-to-members). |
| `sort` | Non | Ordre dans les listes génériques de champs. |

**Types de champ :** `text`, `textarea`, `number` (entier), `decimal`, `currency`, `boolean`, `date` (stocké `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (stockent l'identifiant d'un enregistrement) et `file`.

**Types de champs de personne hérités** correspondent à ces types pour la migration (`LEGACY_PERSON_FIELD_TYPE_MAP`) : `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`** est la source d'une expression régulière JavaScript (sans barres obliques ni indicateurs, d'au plus 200 caractères). Les motifs susceptibles de provoquer un retour arrière catastrophique sont refusés : un groupe répété qui contient une autre répétition ou un `|`, comme `(a+)+`, `([a-z]+)*` ou `(\w+\s?)+`. Écrivez plutôt `^\w+(\s\w+)*$` au lieu de `^(\w+\s?)+$`.

Publier un pack crée ou met à jour ses champs. Ils n'apparaissent qu'aux endroits où le pack les place (voir [la règle essentielle](#la-règle-essentielle--les-champs-définis-en-json-napparaissent-jamais-automatiquement)). Retirer un champ d'un pack l'archive. Ses valeurs stockées ne sont jamais supprimées.

---

## Écrans (`screens`)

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

- **`slots`** : associe un nom d'emplacement à un tableau de blocs. Les emplacements qu'un manifeste ne remplit pas n'affichent rien. Consultez [Écrans, emplacements et sections](#screens-slots-and-sections) pour chaque emplacement.
- **`sections`** : `order` liste les identifiants de sections intégrées et les identifiants `custom:<cardId>` dans l'ordre d'affichage. Les sections que vous ne listez pas gardent leur ordre natif, après celles qui sont listées. `hidden` supprime des sections et `labels` les renomme. Seuls `person.overview`, `group.overview` et `dashboard` ont des sections ; `sections` ailleurs est une erreur.
- **`fieldOverrides`** (**écrans de modification uniquement**, par exemple `person.edit`) : indexé par un chemin de champ natif (`"person.membershipStatus"`) ou par `"custom.<key>"`. Chaque remplacement est `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`. Un champ ne peut pas être à la fois masqué et obligatoire. Les écrans d'aperçu n'ont pas de formulaire natif à modifier, donc `fieldOverrides` y est une erreur.
- **`customViews`** : pages de détail ouvertes à `?view=custom:<id>`, chacune `{ id, label, icon?, permissions?, blocks }`. Elles sont disponibles sur `person.overview` et `group.overview`.

**Écrans de modification** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) placent les champs de saisie des emplacements dans le formulaire natif, de sorte qu'ils s'enregistrent avec lui. Sur les écrans d'aperçu, recueillez les valeurs avec un bloc `form`, un bloc `inlineEdit` ou une action `openModal` contenant un formulaire.

---

## Blocs

Chaque bloc accepte ces **clés communes** :

| Clé | Description |
|---|---|
| `id` | Lettres, chiffres, `-` et `_`. Doit être unique dans un écran. Obligatoire pour les cartes que `sections.order` place. |
| `showIf` | Expression. Le bloc n'est affiché que si elle est vraie. |
| `permissions` | `string[]`. L'utilisateur doit toutes les détenir. |
| `grid` | `{ xs?, sm?, md?, lg? }`, chacun de 1 à 12 (colonnes MUI Grid). |

### Widgets d'affichage

`{ "type": "<widget>", "bind": "<path>" }` ou `{ "type": "<widget>", "expr": "<expression>" }`. Exactement un de `bind` et `expr` est requis. `link` et `image` ne peuvent utiliser que `url`.

| Widget | Affiche | Clés supplémentaires |
|---|---|---|
| `text` | Texte brut | `variant` : `plain` \| `bold` \| `muted` \| `monospace` ; `copyable` |
| `badge` | Une pastille colorée | `colorMap` (valeur → couleur), `defaultColor`, `variant` : `filled` \| `outlined` |
| `date` | Une date localisée | |
| `relativeDate` | « il y a 3 jours » / « dans 2 semaines » | |
| `age` | Âge en années à partir d'une date | |
| `currency` | Un montant d'argent | |
| `number` | Un nombre formaté | |
| `percent` | Points de pourcentage : `42` s'affiche `42%` (et non une fraction de 0 à 1) | |
| `boolean` | Oui / Non | `trueLabel`, `falseLabel` |
| `email` | Un lien `mailto:` | `copyable` |
| `phone` | Un lien `tel:` | `copyable` |
| `link` | Un lien | `url` (modèle d'URL) ou une valeur `url` liée ; `target` |
| `tagList` | Puces pour un tableau ou un texte séparé par des virgules | `colorMap`, `defaultColor`, `variant` |
| `rating` | Étoiles | `max` |
| `progress` | Une barre de progression | `max` (par défaut 100) |
| `image` | Une image | `url` ou une valeur liée. Une adresse d'image issue d'une `expr` ne se charge que depuis un `/chemin` interne ou un hôte `https://` présent dans `allowedHosts`. |
| `markdown` | Markdown rendu (nettoyé) | |
| `entityLink` | Un lien vers un enregistrement par identifiant | `entityType` (obligatoire) |

Chaque widget accepte aussi `label` (affiché comme légende, ou comme clé dans un `keyValueGrid`) et `emptyText` (affiché lorsque la valeur est vide). Un champ `file` s'affiche comme un lien vers le fichier téléversé (son widget par défaut est `link`). Un `link` qui **lie** un champ personnalisé `url` (au lieu d'un modèle `url`) ouvre l'adresse `https://` que contient le champ. La liste blanche des hôtes ne s'applique qu'aux modèles d'URL écrits dans le manifeste, et B1Admin refuse de toute façon les valeurs non `https` à l'exécution.

**Couleurs :** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### Blocs de mise en page

| Type | Clés | Remarques |
|---|---|---|
| `card` | `title`?, `subtitle`? (modèles), `icon`?, `children` | Une carte avec titre. Dans un emplacement de section, donnez-lui un `id`. |
| `grid` | `spacing`?, `children` | Les enfants utilisent leurs propres largeurs `grid`. |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (1 à 4), `items` | `items` contient des widgets d'affichage. Le `label` de chaque élément sert de clé. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | Une tuile d'indicateur clé. |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title` et `text` sont des modèles. |
| `divider` | `label`? | |

### Blocs interactifs

| Type | Clés | Remarques |
|---|---|---|
| `action` | Voir [Actions](#actions-links--buttons). | Un bouton ou un lien. |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | Une rangée de boutons ou un menu. |
| `form` | `title`?, `submitLabel`?, `fields` | Un formulaire en ligne qui enregistre les valeurs liées de la fiche en cours. `fields` ne peut contenir que des champs de saisie. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | Affiche une valeur avec un bouton crayon pour la modifier sur place. |

### Champs de saisie

`{ "bind": "custom.key", "input": "<input>" }` dans `form.fields` ou dans un emplacement d'écran de modification. Écrivez `{ "type": "input", ... }` pour un bloc de saisie explicite.

| Clé | Description |
|---|---|
| `input` | L'un des types de saisie ci-dessous. Peut être omis lorsque `bind` désigne un champ déclaré dans le pack ou un champ natif : il prend alors une valeur par défaut selon le type du champ (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... voir `DEFAULT_INPUT_FOR_FIELD_TYPE`). Obligatoire pour `heading`, `divider`, `infoText` et les champs non déclarés. |
| `bind` | Le chemin de valeur que le champ modifie : `custom.<key>` ou un champ natif modifiable comme `person.contactInfo.email`. Non utilisé par `heading`, `divider` ou `infoText`. Les champs natifs en lecture seule ne peuvent pas être liés. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | Reprennent la définition du champ lié par défaut. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | Modèle pour `heading` et `infoText`, ou le texte complet du consentement d'un `consentCheckbox` (distinct de son `label` court). |
| `min`, `max`, `step` | Pour `number`, `slider` et `rating`. |

**Types de champ de saisie :** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, ainsi que les types de mise en page uniquement `heading`, `divider` et `infoText`.

Un champ de saisie qui ne convient pas au type de son champ est un avertissement, par exemple un champ `date` lié à un champ `boolean`. Les booléens acceptent `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select` ou `radio`. Les champs `personRef` acceptent `personLookup`, `groupRef` accepte `groupLookup`, et `fundRef` accepte `fundLookup`.

---

## Actions (liens et boutons) {#actions-links--buttons}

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

| `action` | Clés requises | Comportement |
|---|---|---|
| `openUrl` | `url` | Remplit le modèle d'URL (chaque `{expr}` est encodée pour l'URL), le vérifie avec `isSafeActionUrl` et l'ouvre. `target` vaut `_blank` (ouvert avec `rel="noopener noreferrer"`) ou `_self`. |
| `navigate` | `to` | Navigation interne vers un modèle de chemin qui commence par un seul `/`, par exemple `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | Copie le modèle rempli et affiche une confirmation. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | Ouvre une boîte de dialogue avec n'importe quels blocs, y compris un `form`. |
| `startWorkflow` | `workflowId` | Inscrit la personne en cours dans un flux de travail. Fonctionne uniquement sur les écrans et tableaux de personnes. |
| `triggerWebhook` | `webhookKey` | Envoie un événement `customization.action` avec la fiche en cours au webhook dont l'identifiant ou le nom est `webhookKey` (**Paramètres → Développeur → Webhooks**). Il passe par le serveur, de sorte qu'aucun secret n'atteint le navigateur. Il a besoin d'une fiche, donc il n'est pas autorisé sur `dashboard`. |

Autres clés : `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon` ; `icon` exige `icon`), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` (issue des [Icônes](#icons)), et `confirm` (`{ title, message, confirmLabel? }`, où `message` est un modèle). Une clé qui appartient à un autre type d'action est une erreur, par exemple `to` sur un `openUrl`.

**Règles d'URL :**

| L'URL commence par | Autorisée ? |
|---|---|
| `https://<hôte littéral>` | Oui, si l'hôte figure dans `allowedHosts` |
| `mailto:`, `tel:` | Oui |
| `/chemin` (interne) | Oui |
| `{expression}` (sans préfixe littéral) | Non. La destination ne peut pas être vérifiée. |
| `https://{expression}` | Non. L'hôte doit être littéral. |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, tout autre préfixe | Non |
| Contient un `\` (par exemple `/\evil.com`, `/foo\bar`) | Non. Les navigateurs lisent `\` comme `/`. |
| `https://user:pass@host` | Non |

---

## Tableaux (`tables`)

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

- **`mode: "patch"`** (par défaut) conserve les colonnes intégrées. Indiquez l'**identifiant d'une colonne intégrée** pour modifier son `label`, `display`, `width`, `align`, `sortable` ou `hidden`, ou pour la déplacer. Indiquez un **nouvel identifiant** avec `bind` ou `expr` pour ajouter une colonne. Les nouvelles colonnes sont ajoutées avant les colonnes système de fin (`edit`, `actions`, `deleteOption`), sauf si `before`/`after` les place ailleurs. Les déplacements s'exécutent dans l'ordre de la liste et peuvent référencer des colonnes ajoutées plus loin dans la liste.
- **`mode: "replace"`** affiche exactement les colonnes listées, dans l'ordre indiqué. Un identifiant intégré listé conserve son affichage natif. `before` et `after` sont ignorés.
- **Clés de colonne :** `id`, `label`, `bind` | `expr`, `display` (tout widget d'affichage ; par défaut, le widget du champ lié, donc un `select` lié est un `badge` et un `boolean` lié est un `boolean`), `colorMap` / `defaultColor` (`badge` / `tagList`), `url` + `target` (`link`), `trueLabel` / `falseLabel` (`boolean`), `max` (`rating` / `progress`), `entityType` (`entityLink`), `width` (pixels ou une longueur CSS comme `"120px"` ou `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (supprime entièrement la colonne), `defaultVisible` (`false` signifie qu'elle est proposée dans le sélecteur de colonnes mais désactivée par défaut), `before` / `after`, `permissions` et `exportable` (inclus dans l'export CSV ; la valeur par défaut est true).
- **Portée des lignes :** `row` (ainsi que le nom de l'objet, par exemple `person`, qui désigne le même enregistrement), `custom` (les valeurs personnalisées de la ligne), `user` et `church`.
- Les utilisateurs peuvent toujours afficher et masquer eux-mêmes des colonnes. **Rétablir la valeur de l'église** les ramène à la mise en page du manifeste.

---

## Expressions et modèles

### Noms disponibles

| Où | Noms |
|---|---|
| Écran avec une fiche (par exemple `person.overview`) | `<objectType>` (par exemple `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| Tableaux (colonnes, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user` est l'utilisateur connecté (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). `church` est l'église courante (`church.id`, `church.name`, `church.subDomain`). Lire un nom inconnu est une erreur. Lire un chemin natif inconnu (par exemple `person.contactInfo.emial`) est un avertissement.

### Syntaxe

- Littéraux : `'texte'`, `"texte"`, `12`, `1.5`, `true`, `false`, `null`, tableaux `[a, ...b]` et objets `{ a: 1, ...c }`.
- Chemins : `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- Opérateurs : `!`, `-` unaire, `*`, `/`, `%`, `+` (additionne les nombres, sinon concatène le texte), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :`, et parenthèses. `<`, `>`, `<=` et `>=` valent `false` lorsqu'un des côtés est vide (`null`, absent, `''`), donc `age(person.birthDate) < 18` est faux pour une personne sans date de naissance.
- Fonctions anonymes : `x => x.id` et `(x, i) => i`. Elles ne fonctionnent que comme arguments de `map`, `filter` et `find`.
- Non autorisé : `===`, `!==`, `=`, les appels de méthode, `__proto__`, `prototype` et `constructor`. Les expressions sont limitées à 200 niveaux d'imbrication et 2 000 caractères.
- Chaque évaluation dispose d'un budget : 10 000 étapes, 200 niveaux d'imbrication à l'exécution (y compris la récursion via les fonctions anonymes), 50 000 caractères de texte construit et des listes de 5 000 éléments. Une expression qui dépasse ce budget échoue, ce qui masque un bloc `showIf` au lieu de figer l'écran.

### Modèles

Les propriétés de texte intègrent des expressions entre accolades : `"Last cleared on {formatDate(custom.bg_check_date)}."`. Ces propriétés sont des modèles : `title` et `text` d'une alerte, `title` et `subtitle` d'une carte, `helperText` d'un stat, le `text` de `heading` / `infoText` / `copyToClipboard`, `title` d'une modale, `message` d'une confirmation, ainsi que `url` et `to`. Les valeurs manquantes s'affichent comme du texte vide. Dans `url` et `to`, chaque valeur est encodée pour l'URL.

### Fonctions intégrées {#built-in-functions}

| Fonction | Description |
|---|---|
| `daysSince(date)` | Nombre entier de jours entre `date` et aujourd'hui (`null` si vide). |
| `daysUntil(date)` | Nombre entier de jours entre aujourd'hui et `date`. |
| `age(date)` | Nombre entier d'années écoulées depuis `date`, par exemple `age(person.birthDate)`. `null` si vide, invalide ou dans le futur. |
| `yearsSince(date)` | Nombre entier d'années écoulées depuis `date`, par exemple `yearsSince(custom.baptism_date)`. `null` si vide ; négatif pour les dates futures. |
| `today()` | La date locale d'aujourd'hui au format `'YYYY-MM-DD'`. |
| `formatDate(date, format?)` | `short` (par défaut), `long`, `iso`, `monthDay`, `monthYear` ou `dateTime`. Les valeurs `YYYY-MM-DD` (et la forme de l'API à minuit UTC, `YYYY-MM-DDT00:00:00.000Z`) sont des dates locales : elles ne décalent donc jamais d'un jour. |
| `formatCurrency(amount, code?)` | Par exemple `$1,234.50` (par défaut `USD`). |
| `formatNumber(n, decimals?)` | Par exemple `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | Casse et espaces du texte. |
| `concat(a, b, ...)` | Texte concaténé. Si le premier argument est un tableau, renvoie un seul tableau combiné. |
| `coalesce(a, b, ...)` | La première valeur qui n'est ni `null`, ni absente, ni `''`. |
| `includes(listOrText, value)` | Test d'appartenance ou de sous-chaîne. |
| `len(v)` | Longueur d'une liste ou d'un texte, ou nombre de clés d'un objet. Les fonctions de liste acceptent aussi une liste encodée en JSON, comme une valeur brute de multiSelect `'["a","b"]'`. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | Fonctions d'aide pour les listes. `find` renvoie `null` si rien ne correspond. |
| `join(list, sep?)`, `split(text, sep?)` | Le séparateur par défaut est `', '` pour `join` et `','` pour `split` (les parties sont débarrassées des espaces). |
| `replace(text, search, replacement)` | Remplace chaque occurrence. Texte brut, pas une expression régulière. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min` et `max` acceptent aussi une liste. |
| `toNumber(v)`, `toString(v)` | `toNumber` renvoie `null` lorsque la valeur n'est pas un nombre. `toString` transforme `null` en `''`. |
| `urlEncode(v)` | `encodeURIComponent`. Inutile dans les modèles d'URL. |
| `isEmpty(v)`, `isNotEmpty(v)` | Vide signifie `null`, absent, texte blanc, `[]` ou `{}`. |

### Modèles courants

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## Combiner des packs

Une église peut activer plusieurs packs, par exemple *Background Checks*, *Accounting GL Codes* et un pack de remplacements propre à l'église. `mergeCustomizationManifests` les combine dans leur ordre enregistré, et les packs ultérieurs l'emportent en cas de conflit :

- `allowedHosts` sont combinés (union).
- Les **champs** sont fusionnés par `key`, la définition ultérieure remplaçant la précédente.
- Les **emplacements** se concatènent : les blocs de chaque pack sont ajoutés à la suite.
- **`sections`** : un `order` ultérieur remplace le précédent, les listes `hidden` sont combinées, et les `labels` sont fusionnés.
- **`fieldOverrides`** fusionnent propriété par propriété.
- **`customViews`** fusionnent par `id`.
- Les **tableaux** en mode `patch` se composent colonne par colonne, de sorte qu'un pack ultérieur peut masquer ou déplacer une colonne ajoutée par un pack précédent. Un tableau `replace` ultérieur écarte les colonnes précédentes. `defaultSort` prend la dernière valeur donnée. `rowActions` s'accumulent et sont remplacés par `id`.

---

## Catalogues {#catalogs}

### Objets et champs natifs {#objects-and-native-fields}

| Type d'objet | Libellé | Permission par défaut de consultation / modification | Champs natifs (`*` = lecture seule) |
|---|---|---|---|
| `person` | Personne | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Foyer | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Groupe | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Membre de groupe | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Fonds | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Don | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Lot de dons | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Campagne | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Événement | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | Plan | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Tâche | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Chanson | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Campus | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### Écrans, emplacements et sections {#screens-slots-and-sections}

| Identifiant d'écran | Écran | Fiche | Écran de modification | Emplacements | Sections intégrées |
|---|---|---|---|---|---|
| `person.overview` | Fiche de personne | `person` | Non | `identity.header` — Sous le nom de la personne, dans la carte d'identité<br />`identity.badges` — Pastilles à côté du statut de membre, dans la carte d'identité<br />`identity.details` — Lignes supplémentaires dans les coordonnées de la carte d'identité<br />`identity.actions` — Boutons en bas de la carte d'identité<br />`summary.top` — Au-dessus des cartes de synthèse (alertes, bannières)<br />`summary.sections` (emplacement de section) — Cartes parmi les sections de synthèse ; donnez un id à chaque carte pour la placer avec `custom:<id>`<br />`summary.bottom` — Sous les cartes de synthèse | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />Prend en charge `customViews` |
| `person.edit` | Modifier la personne | `person` | Oui | `before.name` — Champs de saisie au-dessus des champs du nom<br />`after.contact` — Champs de saisie après les champs de contact<br />`after.demographics` — Champs de saisie après le statut de membre, la date de naissance, le genre et les autres données démographiques<br />`custom.sections` — Cartes supplémentaires de champs de saisie à la fin du formulaire<br />`actions` — Boutons à côté de Enregistrer / Annuler | — |
| `person.create` | Ajouter une personne | `person` | Oui | `fields.extra` — Champs de saisie après les champs natifs du nom et du courriel | — |
| `person.giving` | Dons de la personne | `person` | Non | `header.actions` — Boutons dans l'en-tête des dons<br />`summary.top` — Au-dessus de la liste des dons<br />`summary.bottom` — Sous la liste des dons | — |
| `group.overview` | Fiche de groupe | `group` | Non | `header.badges` — Pastilles à côté du titre de la fiche<br />`header.actions` — Boutons dans l'en-tête de la fiche<br />`overview.top` — Au-dessus de l'aperçu du groupe<br />`overview.sections` (emplacement de section) — Cartes parmi les sections d'aperçu ; donnez un id à chaque carte pour la placer avec `custom:<id>`<br />`overview.bottom` — Sous l'aperçu du groupe | `members`, `sessions`, `calendar`, `health`, `notes`<br />Prend en charge `customViews` |
| `group.edit` | Modifier le groupe | `group` | Oui | `fields.extra` — Champs de saisie après les champs natifs du groupe<br />`custom.sections` — Cartes supplémentaires de champs de saisie à la fin du formulaire | — |
| `fund.overview` | Fiche de fonds | `fund` | Non | `header.badges` — Pastilles à côté du titre de la fiche<br />`header.actions` — Boutons dans l'en-tête de la fiche<br />`overview.top` — Au-dessus des dons du fonds<br />`overview.details` — Détails clé/valeur sous le nom du fonds<br />`overview.bottom` — Sous les dons du fonds | — |
| `fund.edit` | Modifier le fonds | `fund` | Oui | `fields.extra` — Champs de saisie après les champs natifs du fonds | — |
| `donationBatch.overview` | Lot de dons | `donationBatch` | Non | `header.actions` — Boutons dans l'en-tête du lot<br />`summary.top` — Au-dessus des dons du lot<br />`summary.bottom` — Sous les dons du lot | — |
| `donation.edit` | Modifier le don | `donation` | Oui | `fields.extra` — Champs de saisie après les champs natifs du don | — |
| `campaign.overview` | Fiche de campagne | `campaign` | Non | `header.badges` — Pastilles à côté du titre de la fiche<br />`header.actions` — Boutons dans l'en-tête de la fiche<br />`overview.top` — Au-dessus de la progression des engagements<br />`overview.bottom` — Sous la progression des engagements | — |
| `campaign.edit` | Modifier la campagne | `campaign` | Oui | `fields.extra` — Champs de saisie après les champs natifs de la campagne | — |
| `plan.overview` | Plan de service | `plan` | Non | `header.badges` — Pastilles à côté du titre de la fiche<br />`header.actions` — Boutons dans l'en-tête de la fiche<br />`overview.top` — Au-dessus des éléments et des équipes du plan<br />`overview.bottom` — Sous les éléments et les équipes du plan | — |
| `task.overview` | Tâche | `task` | Non | `header.badges` — Pastilles à côté du titre de la fiche<br />`header.actions` — Boutons dans l'en-tête de la fiche<br />`details.extra` — Lignes supplémentaires dans les détails de la tâche<br />`overview.bottom` — Sous la conversation de la tâche | — |
| `task.edit` | Modifier la tâche | `task` | Oui | `fields.extra` — Champs de saisie après les champs natifs de la tâche | — |
| `dashboard` | Tableau de bord | — | Non | `top` — Au-dessus des cartes du tableau de bord<br />`sections` (emplacement de section) — Cartes parmi les cartes du tableau de bord ; donnez un id à chaque carte pour la placer avec `custom:<id>`<br />`bottom` — Sous les cartes du tableau de bord | `plans`, `tasks`, `groups` |
| `event.overview` | Événement | `event` | Non | `header.actions` — Boutons dans l'en-tête de l'événement<br />`details.extra` — Lignes supplémentaires dans les détails de l'événement<br />`overview.bottom` — Sous les détails de l'événement | — |
| `registrations.overview` | Inscriptions à l'événement | `event` | Non | `header.actions` — Boutons dans l'en-tête des inscriptions<br />`summary.top` — Au-dessus de la liste des inscriptions<br />`summary.bottom` — Sous la liste des inscriptions | — |

Seuls les écrans qui disposent de sections intégrées (ou d'un emplacement de section) acceptent `sections` ; sur les autres, c'est une erreur plutôt qu'une opération silencieusement sans effet.

### Tableaux

| Identifiant de tableau | Tableau | Lignes | Identifiants de colonnes intégrées |
|---|---|---|---|
| `people.directory` | Annuaire des personnes | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | Groupes | `group` | `name`, `memberCount`, `actions` |
| `group.members` | Membres du groupe | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | Fonds | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | Dons du fonds | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | Lots de dons | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | Dons du lot | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | Dons de la personne | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | Campagnes | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | Tâches | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | Plans de service | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | Inscriptions à l'événement | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### Icônes {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## Valider et tester

Validez avant de publier (ou avant de transmettre à un administrateur du JSON rédigé par une IA). Corrigez chaque **erreur** (la publication est bloquée) et chaque **avertissement**.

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
