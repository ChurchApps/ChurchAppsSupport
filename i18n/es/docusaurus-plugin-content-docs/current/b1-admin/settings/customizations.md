---
title: "Personalizaciones"
description: "Escriba un paquete de personalización de B1 Admin: un archivo JSON que agrega campos personalizados a cualquier objeto de ChurchApps y los coloca en pantallas, formularios y tablas."
---

# Personalizaciones

<YouTube id="F22CIuyo8zg" title="Crear sus propias personalizaciones en B1" />

Una personalización de la iglesia es **un solo archivo JSON** (un "paquete"). En ese archivo usted define:

1. **Campos personalizados** en cualquier objeto de ChurchApps (personas, grupos, fondos, donaciones, campañas, eventos y más), en `objects.<objectType>.fields`.
2. **Todos los lugares donde aparecen esos campos**: insignias, detalles y tarjetas en las pantallas de registros, entradas en formularios de edición, formularios en línea y ventanas emergentes, columnas de tablas y botones que abren enlaces o copian valores.

Escribir un paquete no requiere código, ni despliegue, ni actualizar la aplicación. Pegue o suba el JSON en **Configuración → Personalizaciones** (o cargue un paquete inicial y edítelo). B1Admin valida el paquete con `@churchapps/customizations` y no lo publica hasta que se corrijan todos los errores, e informa cada uno con su ruta exacta en el JSON. Los paquetes se guardan en la base de datos de la iglesia con historial de versiones y reversión con un solo clic.

La sección Personalizaciones reemplazó a la antigua sección **Campos personalizados**, y los campos de persona existentes de cada iglesia se trasladaron a un paquete llamado **Custom Person Fields** (`legacy-person-fields`). La misma sección también contiene la lista de **Títulos**; consulte [Campos personalizados](./custom-fields.md) para ambos.

> ### La regla principal: los campos definidos en JSON nunca aparecen automáticamente
>
> Declarar un campo en `objects.<entity>.fields` solo crea el almacenamiento para él. No se muestra nada hasta que usted lo coloca. Ubique cada campo de forma explícita en cada lugar donde quiera verlo o editarlo:
>
> | Para... | Coloque el campo en... |
> |---|---|
> | Mostrarlo en un registro | Una ranura de la pantalla de resumen, por ejemplo `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | Editarlo junto con el registro | Una ranura de la pantalla de edición: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | Editarlo directamente en la página del registro | Un bloque `form` dentro de una tarjeta, un bloque `inlineEdit` o una acción `openModal` que contenga un formulario |
> | Mostrarlo en una lista | Una columna en `tables.<tableId>`, por ejemplo `people.directory`, `funds.list`, `groups.list` |
> | Usarlo en un enlace o botón | Una plantilla `{custom.<key>}` en una `action` (`openUrl`, `copyToClipboard`, `navigate`) |
>
> Un campo que declara pero nunca coloca se guarda y se conserva, pero no es visible. Eso es intencional: usted decide exactamente qué muestra cada pantalla.

Esta guía es autocontenida: las [reglas](#rules), [tres ejemplos completos](#example-1-background-checks) que puede copiar y una [referencia](#top-level-manifest-customizationmanifest) completa de cada pantalla, ranura, tabla, bloque, campo de entrada, acción, ícono y función. Un esquema JSON para el autocompletado del editor se publica en `@churchapps/customizations/schema/customization.v1.schema.json`.

---

## Cómo escribir un paquete

1. **Elija un id y un nombre.** `id` es un identificador permanente (`grace-child-safety`). `name` es lo que ven los administradores.
2. **Declare sus campos** en `objects.<objectType>.fields`, cada uno con una `key` permanente (`bg_check_status`), un `label` y un `type`.
3. **Coloque cada campo.** Para cada uno, decida dónde se **edita** (una ranura de la pantalla de edición o un `form` en línea) y dónde se **muestra** (insignias, detalles, tarjetas, columnas de tablas). Consulte la tabla de arriba.
4. **Valide.** Pegue el JSON en **Configuración → Personalizaciones → Agregar paquete**. Los errores y advertencias aparecen mientras escribe, cada uno con su ruta en el JSON. También puede ejecutar `npx churchapps-customizations validate my-pack.json --strict`.
5. **Publique** y luego abra un registro para comprobarlo. Puede editar y volver a publicar en cualquier momento; se conserva cada versión, y **Historial** permite revertir con un clic. Si un paquete llega a romper una pantalla, active **Modo seguro** en Configuración → Personalizaciones para pausar todos los paquetes en su navegador.

Comience con uno de los ejemplos de abajo o con un paquete inicial integrado (**Cargar paquete inicial** en el editor) en lugar de partir de un archivo en blanco.

### Usar un asistente de IA

Como los paquetes siguen un esquema estricto y completamente documentado, un asistente de IA puede escribir o actualizar uno por usted. Entregue a la IA esta página (copie su texto, o su dirección si el asistente puede navegar) y describa lo que quiere con palabras sencillas, por ejemplo: *"Usando esta guía, escribe un paquete de personalización de B1Admin que agregue un campo de talla de camiseta a las personas, nos permita editarlo en el formulario de edición de personas y lo muestre como una columna en el directorio de personas."* Para cambiar un paquete existente, use **Descargar .json** en Configuración → Personalizaciones y entregue también ese archivo al asistente.

Pegue la respuesta en el editor. B1Admin la valida igual que cualquier otro paquete, así que si el asistente se equivocó verá exactamente qué ruta corregir (o puede pegar los errores de vuelta en el asistente). Recuérdele la regla principal si un campo que declaró no aparece en ningún lugar.

---

## Ejemplo 1: Verificaciones de antecedentes {#example-1-background-checks}

Campos de persona para el estado de la verificación de antecedentes, su fecha y el id del solicitante. Una insignia de estado en el registro de la persona, un botón que abre la verificación en Protect My Ministry, una tarjeta **Child Safety** con un formulario en línea para actualizar los valores, y una columna **BG Check** en el directorio de personas.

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

Dónde se encuentra cada campo:

| Campo | Se edita en | Se muestra en |
|---|---|---|
| `bg_check_status` | El formulario de la tarjeta **Child Safety** | La insignia de identidad, la alerta de vencimiento y la columna **BG Check** |
| `bg_check_date` | El formulario de la tarjeta **Child Safety** | La columna **BG Check Date** (desactivada de forma predeterminada; los usuarios la activan en el selector de columnas) |
| `pmm_applicant_id` | El formulario de la tarjeta **Child Safety** | El enlace del botón **View Background Check** |

## Ejemplo 2: Códigos de cuenta del libro mayor de fondos

Campos de fondo para un código del libro mayor general, un departamento y una marca de fondo restringido. Campos de entrada en el formulario de edición del fondo, una cuadrícula de detalles y las insignias de la página del fondo, un botón **Copy GL Code**, y tres columnas en la lista de fondos.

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

## Ejemplo 3: Detalles de grupos pequeños

Campos de grupo para una sala de reuniones, el cuidado infantil y un enlace al material de estudio. Campos de entrada en el formulario de edición del grupo, una insignia y una tarjeta **Group Details** en la página del grupo (colocada antes de la lista de miembros), y una columna **Room** en la lista de grupos.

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

### Paquetes iniciales integrados

`STARTER_PACKS` incluye doce paquetes completos. Cada uno se valida sin errores ni advertencias, y cada uno coloca todos los campos que declara. Cargue uno desde **Cargar paquete inicial** en el editor para leerlo o adaptarlo:

| Id del paquete | Qué hace |
|---|---|
| `background-checks` | Campos de persona `bg_check_status`, `bg_check_date` y `pmm_applicant_id`. Agrega una insignia de estado, botones condicionales **View** y **Order Background Check**, una alerta de renovación después de 700 días, una tarjeta de formulario en línea **Child Safety & Screening** y una columna **BG Check** en el directorio de personas. |
| `accounting-gl-codes` | Campos de fondo `gl_account_code`, `restricted_fund` y `department`. Agrega campos de entrada en el formulario de edición del fondo, insignias y detalles en la página del fondo, y columnas en la lista de fondos. |
| `small-group-details` | Campos de grupo `childcare_provided`, `curriculum_url` y `meeting_notes`. Agrega campos de entrada en el formulario de edición del grupo, una insignia, un botón para copiar el enlace y una tarjeta de detalles en la página del grupo, y columnas en la lista de grupos. |
| `pastoral-care` | Campos de persona `baptism_date`, `salvation_date`, `care_priority` y `pastoral_shepherd`. Agrega campos de entrada en el formulario de edición de la persona, una insignia de prioridad de cuidado y una tarjeta **Pastoral Care** en la página de la persona. |
| `kids-medical` | Campos de persona `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` y `emergency_contact_phone`. Agrega campos de entrada en el formulario de edición de la persona, una insignia y una alerta de **Allergies**, un botón **Call Emergency Contact**, una tarjeta **Medical & Emergency**, y columnas de alergias y teléfono de emergencia en el directorio de personas. |
| `guest-follow-up` | Campos de persona `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` y `next_steps`. Agrega campos de entrada en los formularios de agregar persona y de edición, un menú **Follow Up** (llamar, enviar correo y un cuadro de diálogo **Log Follow-Up**), una alerta de recordatorio, una tarjeta **Guest Follow-Up**, y columnas de primera visita y seguimiento en el directorio de personas. |
| `volunteer-onboarding` | Campos de persona `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` y `volunteer_agreement_signed`. Agrega campos de entrada en el formulario de edición de la persona, una tarjeta de progreso de incorporación, una vista personalizada **Volunteer Profile** con un formulario de edición rápida, y columnas de habilidades y talla de camiseta en el directorio de personas. |
| `membership-leadership` | Campos de persona `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` y `leadership_term_end`. Cambia la etiqueta del prefijo del nombre a **Title**, agrega campos de entrada en el formulario de edición de la persona, una insignia de rol, alertas de vencimiento de mandato, una tarjeta **Membership & Leadership**, y columnas de miembro desde y rol en el directorio de personas. |
| `giving-statements` | Campos de persona `statement_delivery`, `statement_email` y `statement_addressee`, y campos de donación `in_kind_item` y `receipt_requested`. Agrega campos de entrada en los formularios de edición de persona y de donación, preferencias de estados de cuenta y acciones de número de donante en la página de donaciones de la persona, y columnas en el directorio de personas y en las tablas de lotes de donaciones y de donaciones de la persona. |
| `batch-deposits` | Campos de lote de donaciones `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` y `reconciled`. Agrega un cuadro de diálogo **Record Count & Deposit**, estadísticas de contado, ingresado y diferencia y alertas de discrepancia en la página del lote, columnas de depósito en la lista de lotes, y una tarjeta **Offering Counting Checklist** ordenada después de Giving en el panel. |
| `service-plan-production` | Campos de plan `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` y `production_notes`. Agrega insignias, un cuadro de diálogo **Production Details**, una tarjeta **Sermon** con edición en línea y una tarjeta **Production Notes** en el plan de servicio, y columnas de sermón en la lista de planes. |
| `task-event-tracking` | Campos de tarea `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` y `estimated_hours`, y campos de evento `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` y `room_condition_notes`. Agrega campos de entrada de tareas, insignias de prioridad, un interruptor en línea **Acknowledged** y columnas de prioridad en la lista de tareas, además de un cuadro de diálogo **Setup & Room Check**, detalles de montaje, una calificación del estado de la sala y una estadística de asistencia esperada en los eventos. |

---

## Reglas {#rules}

`validateCustomizationManifest` aplica todas estas reglas:

1. **Datos, no código.** No hay JavaScript, HTML ni CSS en ninguna parte. Cada valor dinámico es una **expresión** aislada (`showIf`, `expr`) o una **plantilla** con partes `{expresión}`.
   - Use **`==` y `!=`**. **`===` y `!==` son errores de sintaxis.** `==` es estricto, excepto que `null` y un valor ausente son iguales (`custom.x == null` es verdadero cuando `x` nunca se asignó).
   - **Sin llamadas a métodos.** Escriba `lower(s)`, no `s.toLowerCase()`; `map(list, x => x.id)`, no `list.map(...)`. Solo existen las [funciones integradas](#built-in-functions).
2. **Las claves desconocidas son errores, en todas partes.** El validador sugiere la clave válida más parecida (`unknown field "colour". Did you mean "color"?`).
3. **Solo ids del catálogo.** Los ids de pantalla, nombres de ranura, ids de sección, ids de tabla, ids de columnas integradas, íconos, tipos de widget, de entrada y de acción, y funciones deben provenir de los [catálogos](#catalogs). Las erratas son errores, no operaciones que no hacen nada en silencio.
4. **Declare los campos personalizados y luego colóquelos.** Coloque cada campo en `objects.<objectType>.fields` y léalo como `custom.<key>`. Un campo declarado no se muestra **en ningún lugar** de B1 Admin hasta que una ranura, un formulario, una columna de tabla o una acción lo use, así que coloque cada campo donde se edita y donde se muestra. (`memberApp` es aparte: coloca un campo de persona en el perfil propio del miembro en la aplicación B1.) Un `custom.<key>` no declarado es una **advertencia** y no un error, porque otro paquete podría declararlo.
5. **Las claves de campo son permanentes.** `key` debe coincidir con `/^[a-z][a-z0-9_]*$/` (por ejemplo `bg_check_status`). Los valores se guardan por clave, así que cambiar una clave deja huérfanos los datos existentes. Cambie el `label` en su lugar.
6. **URL seguras.** Las acciones `openUrl` y las plantillas `url` de `link`/`image` deben **empezar con un literal** `https://<host>`, `mailto:`, `tel:` o una `/path` interna de la aplicación. Se rechazan `http://`, `javascript:`, `data:`, `vbscript:`, `file:` y `//host` relativos al protocolo. El host debe escribirse de forma literal (no como `https://{custom.host}/`).
7. **Lista de permitidos para hosts externos.** Cada host `https://` que abra una plantilla debe figurar en `allowedHosts` como nombre de host simple (`"app.protectmyministry.com"`, sin protocolo, ruta ni comodín).
8. **Cada `{expresión}` dentro de una URL se codifica automáticamente para URL.** Un valor como `a/b?c` se convierte en `a%2Fb%3Fc`, así que los datos de los campos nunca pueden cambiar el destino. No envuelva valores en `urlEncode()` dentro de plantillas de URL; eso los codifica dos veces.
9. **Cada bloque tiene un `type`, excepto los campos de entrada dentro de formularios.** Dentro de `fields` de un bloque de formulario, y directamente en las ranuras de una **pantalla de edición**, un campo de entrada puede escribirse como `{ "bind": "custom.key", "input": "select" }`. En cualquier otro lugar, los campos de entrada deben estar dentro de `{ "type": "form", "fields": [...] }`. Nunca coloque un bloque de formulario en una pantalla de edición, porque ya tiene un formulario.
10. **Opciones.** Los campos `select` y `multiSelect` necesitan `choices`. Los campos de entrada `select`, `multiSelect` y `radio` necesitan `choices` a menos que vinculen un campo select que ya las declare.
11. **Las tarjetas de sección necesitan ids.** Una tarjeta en una ranura de sección (por ejemplo `summary.sections` en `person.overview`) necesita un `id` antes de que `sections.order` pueda ubicarla como `"custom:<id>"`.
12. **Los permisos** son cadenas `"<Api>.<ContentType>.<Action>"` de `KNOWN_PERMISSIONS`, por ejemplo `"MembershipApi.People.Edit"`. Un bloque con `permissions` solo se muestra a los usuarios que tengan todos ellos. Un permiso desconocido es una advertencia, ya que ningún usuario lo tendría. `"MembershipApi.Domain.Admin"` se expande en los permisos individuales al iniciar sesión y nunca aparece en los permisos de un usuario, así que use el específico que necesite.
13. **`id` válido.** El `id` del paquete debe coincidir con `/^[a-z0-9][a-z0-9-]*$/` y `engine` debe ser `1`.

---

## Manifiesto de nivel superior (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| Campo | Obligatorio | Tipo | Descripción |
|---|---|---|---|
| `engine` | Sí | `1` | Versión del motor (`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | Sí | `string` | Identificador del paquete, `/^[a-z0-9][a-z0-9-]*$/`. Se mantiene igual en todas las versiones del paquete. |
| `name` | Sí | `string` | Se muestra en Configuración → Personalizaciones. |
| `description` | No | `string` | Qué hace el paquete. |
| `version` | No | `string` | Su propia etiqueta (por ejemplo `"1.2.0"`). B1Admin también numera cada versión publicada. |
| `allowedHosts` | No | `string[]` | Nombres de host simples que pueden abrir las plantillas de URL `https://`. |
| `objects` | No | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | Campos personalizados por tipo de objeto. |
| `screens` | No | `{ [screenId]: ScreenCustomization }` | Bloques de ranura, diseño de secciones, anulaciones de campos y vistas personalizadas por pantalla. |
| `tables` | No | `{ [tableId]: TableCustomization }` | Cambios de columnas por tabla. |
| `$schema` | No | `string` | URL del esquema JSON para editores. El motor lo ignora. |

---

## Campos personalizados (`objects`)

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

| Clave del campo | Obligatoria | Descripción |
|---|---|---|
| `key` | Sí | Identificador estable, `/^[a-z][a-z0-9_]*$/`. Debe ser único por tipo de objeto. |
| `label` | Sí | Etiqueta predeterminada donde aparezca el campo. |
| `type` | Sí | Uno de los tipos de campo de abajo. |
| `choices` | `select` / `multiSelect` | Cada opción es `"Texto"` o `{ "value": "Guardado", "label"?: "Mostrado", "color"?: "<color>" }`. Los valores deben ser únicos. |
| `placeholder`, `helperText` | No | Sugerencias para los campos de entrada. |
| `defaultValue` | No | Valor inicial para registros nuevos. Debe coincidir con el tipo: un booleano, un número, un valor de opción o una lista para `multiSelect`. |
| `required` | No | El campo debe llenarse en las pantallas de edición. |
| `validation` | No | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. `pattern` es el código fuente de una expresión regular (sin barras) de hasta 200 caracteres. |
| `permissions` | No | `{ view?, edit? }`. Son más estrictos que los [permisos predeterminados](#objects-and-native-fields) del objeto y los aplica la API. |
| `memberApp` | No | Solo campos de persona. `"view"` muestra el campo en el perfil propio del miembro en la aplicación B1; `"edit"` también permite que el miembro lo cambie, a través del Grupo de aprobación del directorio cuando la iglesia tiene uno. Sin esto, solo el personal ve el campo. El miembro ve su propio valor sin importar lo que diga `permissions`. No permitido en campos `personRef`, `groupRef`, `fundRef` o `file`. Vea [Mostrar un campo a los miembros](./custom-fields.md#showing-a-field-to-members). |
| `sort` | No | Orden en las listas genéricas de campos. |

**Tipos de campo:** `text`, `textarea`, `number` (entero), `decimal`, `currency`, `boolean`, `date` (se guarda como `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (guardan el id de un registro) y `file`.

**Tipos de campos de persona heredados** se asignan a estos tipos para la migración (`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`** es el código fuente de una expresión regular de JavaScript (sin barras ni banderas, de hasta 200 caracteres). Se rechazan los patrones que pueden retroceder de forma catastrófica: un grupo repetido que contiene otra repetición o `|`, como `(a+)+`, `([a-z]+)*` o `(\w+\s?)+`. Escriba `^\w+(\s\w+)*$` en lugar de `^(\w+\s?)+$`.

Publicar un paquete crea o actualiza sus campos. Aparecen solo donde el paquete los coloca (consulte [la regla principal](#la-regla-principal-los-campos-definidos-en-json-nunca-aparecen-automáticamente)). Quitar un campo de un paquete lo archiva. Sus valores guardados nunca se eliminan.

---

## Pantallas (`screens`)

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

- **`slots`**: asigna un nombre de ranura a un arreglo de bloques. Las ranuras que un manifiesto no llena no muestran nada. Consulte [Pantallas, ranuras y secciones](#screens-slots-and-sections) para ver cada ranura.
- **`sections`**: `order` enumera los ids de sección integrados y los ids `custom:<cardId>` en el orden en que se mostrarán. Las secciones que no enumere conservan su orden nativo después de las enumeradas. `hidden` quita secciones y `labels` les cambia el nombre. Solo `person.overview`, `group.overview` y `dashboard` tienen secciones; `sections` en cualquier otro lugar es un error.
- **`fieldOverrides`** (**solo en pantallas de edición**, por ejemplo `person.edit`): se indexa por una ruta de campo nativa (`"person.membershipStatus"`) o por `"custom.<key>"`. Cada anulación es `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`. Un campo no puede estar oculto y obligatorio a la vez. Las pantallas de resumen no tienen formulario nativo que cambiar, así que `fieldOverrides` allí es un error.
- **`customViews`**: páginas de detalle que se abren en `?view=custom:<id>`, cada una `{ id, label, icon?, permissions?, blocks }`. Están disponibles en `person.overview` y `group.overview`.

**Pantallas de edición** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) colocan los campos de entrada de las ranuras dentro del formulario nativo, así que se guardan junto con él. En las pantallas de resumen, recopile valores con un bloque `form`, un bloque `inlineEdit` o una acción `openModal` que contenga un formulario.

---

## Bloques

Todos los bloques aceptan estas **claves comunes**:

| Clave | Descripción |
|---|---|
| `id` | Letras, dígitos, `-` y `_`. Debe ser único dentro de una pantalla. Obligatorio para las tarjetas que `sections.order` ubica. |
| `showIf` | Expresión. El bloque se muestra solo cuando es verdadera. |
| `permissions` | `string[]`. El usuario debe tenerlos todos. |
| `grid` | `{ xs?, sm?, md?, lg? }`, cada uno de 1 a 12 (columnas de MUI Grid). |

### Widgets de visualización

`{ "type": "<widget>", "bind": "<path>" }` o `{ "type": "<widget>", "expr": "<expression>" }`. Se requiere exactamente uno de `bind` o `expr`. `link` e `image` solo pueden usar `url`.

| Widget | Muestra | Claves adicionales |
|---|---|---|
| `text` | Texto sin formato | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | Un chip de color | `colorMap` (valor → color), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | Una fecha localizada | |
| `relativeDate` | "hace 3 días" / "en 2 semanas" | |
| `age` | Edad en años a partir de una fecha | |
| `currency` | Una cantidad de dinero | |
| `number` | Un número con formato | |
| `percent` | Puntos porcentuales: `42` se muestra como `42%` (no como una fracción de 0 a 1) | |
| `boolean` | Sí / No | `trueLabel`, `falseLabel` |
| `email` | Un enlace `mailto:` | `copyable` |
| `phone` | Un enlace `tel:` | `copyable` |
| `link` | Un enlace | `url` (plantilla de URL) o un valor `url` vinculado; `target` |
| `tagList` | Chips para un arreglo o texto separado por comas | `colorMap`, `defaultColor`, `variant` |
| `rating` | Estrellas | `max` |
| `progress` | Una barra de progreso | `max` (predeterminado 100) |
| `image` | Una imagen | `url` o un valor vinculado. Una dirección de imagen desde un `expr` solo se carga desde una `/path` interna de la aplicación o desde un host `https://` de `allowedHosts`. |
| `markdown` | Markdown renderizado (sanitizado) | |
| `entityLink` | Un enlace a un registro por id | `entityType` (obligatorio) |

Todos los widgets también aceptan `label` (se muestra como leyenda, o como la clave en un `keyValueGrid`) y `emptyText` (se muestra cuando el valor está vacío). Un campo `file` se muestra como un enlace al archivo subido (su widget predeterminado es `link`). Un `link` que **vincula** un campo personalizado `url` (en lugar de una plantilla `url`) abre cualquier dirección `https://` que contenga el campo. La lista de hosts permitidos se aplica solo a las plantillas de URL escritas en el manifiesto, y B1Admin sigue rechazando valores que no sean https en tiempo de ejecución.

**Colores:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### Bloques de diseño

| Tipo | Claves | Notas |
|---|---|---|
| `card` | `title`?, `subtitle`? (plantillas), `icon`?, `children` | Una tarjeta con título. En una ranura de sección, indique un `id`. |
| `grid` | `spacing`?, `children` | Los hijos usan sus propios anchos de `grid`. |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (1–4), `items` | `items` contiene widgets de visualización. La `label` de cada elemento es la clave. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | Un mosaico de indicador clave. |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title` y `text` son plantillas. |
| `divider` | `label`? | |

### Bloques interactivos

| Tipo | Claves | Notas |
|---|---|---|
| `action` | Consulte [Acciones](#actions-links--buttons). | Un botón o enlace. |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | Una fila de botones o un menú. |
| `form` | `title`?, `submitLabel`?, `fields` | Un formulario en línea que guarda los valores vinculados del registro actual. `fields` solo puede contener campos de entrada. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | Muestra un valor con un botón de lápiz para editarlo en el mismo lugar. |

### Campos de entrada

`{ "bind": "custom.key", "input": "<input>" }` dentro de `form.fields` o de una ranura de la pantalla de edición. Escriba `{ "type": "input", ... }` para un bloque de entrada explícito.

| Clave | Descripción |
|---|---|
| `input` | Uno de los tipos de entrada de abajo. Puede omitirse cuando `bind` nombra un campo declarado en el paquete o un campo nativo: en ese caso toma el valor predeterminado según el tipo de campo (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... consulte `DEFAULT_INPUT_FOR_FIELD_TYPE`). Obligatorio para `heading`, `divider`, `infoText` y campos no declarados. |
| `bind` | La ruta del valor que edita el campo de entrada: `custom.<key>` o un campo nativo editable como `person.contactInfo.email`. No se usa en `heading`, `divider` ni `infoText`. Los campos nativos de solo lectura no pueden vincularse. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | Toman por omisión la definición del campo vinculado. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | Plantilla para `heading` e `infoText`, o el texto completo del consentimiento de un `consentCheckbox` (distinto de su `label` corta). |
| `min`, `max`, `step` | Para `number`, `slider` y `rating`. |

**Tipos de campo de entrada:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, y los de solo diseño `heading`, `divider` e `infoText`.

Un campo de entrada que no corresponde al tipo de su campo es una advertencia, por ejemplo un campo `date` vinculado a un campo `boolean`. Los booleanos admiten `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select` o `radio`. Los campos `personRef` admiten `personLookup`, `groupRef` admite `groupLookup` y `fundRef` admite `fundLookup`.

---

## Acciones (enlaces y botones) {#actions-links--buttons}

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

| `action` | Claves obligatorias | Comportamiento |
|---|---|---|
| `openUrl` | `url` | Completa la plantilla de URL (cada `{expr}` se codifica para URL), la verifica con `isSafeActionUrl` y la abre. `target` es `_blank` (se abre con `rel="noopener noreferrer"`) o `_self`. |
| `navigate` | `to` | Navegación interna a una plantilla de ruta que empieza con una sola `/`, por ejemplo `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | Copia la plantilla completada y muestra una confirmación. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | Abre un cuadro de diálogo con cualquier bloque, incluido un `form`. |
| `startWorkflow` | `workflowId` | Inscribe a la persona actual en un flujo de trabajo. Funciona solo en pantallas y tablas de personas. |
| `triggerWebhook` | `webhookKey` | Envía un evento `customization.action` con el registro actual al webhook cuyo id o nombre sea `webhookKey` (**Configuración → Desarrollador → Webhooks**). Se ejecuta a través del servidor, así que ningún secreto llega al navegador. Necesita un registro, así que no está permitido en `dashboard`. |

Otras claves: `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon`; `icon` requiere `icon`), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` (de [Íconos](#icons)) y `confirm` (`{ title, message, confirmLabel? }`, donde `message` es una plantilla). Una clave que pertenece a otro tipo de acción es un error, por ejemplo `to` en un `openUrl`.

**Reglas de URL:**

| La URL empieza con | ¿Permitida? |
|---|---|
| `https://<host literal>` | Sí, si el host está en `allowedHosts` |
| `mailto:`, `tel:` | Sí |
| `/path` (interna de la aplicación) | Sí |
| `{expresión}` (sin prefijo literal) | No. No se puede verificar el destino. |
| `https://{expresión}` | No. El host debe ser literal. |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, cualquier otra cosa | No |
| Cualquier cosa que contenga `\` (por ejemplo `/\evil.com`, `/foo\bar`) | No. Los navegadores leen `\` como `/`. |
| `https://user:pass@host` | No |

---

## Tablas (`tables`)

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

- **`mode: "patch"`** (el predeterminado) conserva las columnas integradas. Enumere un **id de columna integrada** para cambiar su `label`, `display`, `width`, `align`, `sortable` o `hidden`, o para moverla. Enumere un **id nuevo** con `bind` o `expr` para agregar una columna. Las columnas nuevas se agregan antes de las columnas del sistema finales (`edit`, `actions`, `deleteOption`), a menos que `before`/`after` las ubique. Los movimientos se ejecutan en el orden de la lista y pueden hacer referencia a columnas agregadas más abajo en la lista.
- **`mode: "replace"`** muestra exactamente las columnas enumeradas en el orden indicado. Un id integrado enumerado conserva su presentación nativa. `before` y `after` se ignoran.
- **Claves de columna:** `id`, `label`, `bind` | `expr`, `display` (cualquier widget de visualización; el predeterminado es el widget del campo vinculado, así que un `select` vinculado es un `badge` y un `boolean` vinculado es `boolean`), `colorMap` / `defaultColor` (`badge` / `tagList`), `url` + `target` (`link`), `trueLabel` / `falseLabel` (`boolean`), `max` (`rating` / `progress`), `entityType` (`entityLink`), `width` (píxeles o una longitud CSS como `"120px"` o `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (se elimina por completo), `defaultVisible` (`false` significa que se ofrece en el selector de columnas pero desactivada de forma predeterminada), `before` / `after`, `permissions` y `exportable` (se incluye en la exportación a CSV; el valor predeterminado es true).
- **Ámbito de fila:** `row` (y el nombre del objeto, por ejemplo `person`, que es el mismo registro), `custom` (los valores personalizados de la fila), `user` y `church`.
- Los usuarios aún pueden mostrar y ocultar columnas por su cuenta. **Restablecer al valor predeterminado de la iglesia** les devuelve el diseño del manifiesto.

---

## Expresiones y plantillas

### Nombres disponibles

| Dónde | Nombres |
|---|---|
| Pantalla con un registro (por ejemplo `person.overview`) | `<objectType>` (por ejemplo `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| Tablas (columnas, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user` es el usuario que inició sesión (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). `church` es la iglesia actual (`church.id`, `church.name`, `church.subDomain`). Leer un nombre desconocido es un error. Leer una ruta nativa desconocida (por ejemplo `person.contactInfo.emial`) es una advertencia.

### Sintaxis

- Literales: `'text'`, `"text"`, `12`, `1.5`, `true`, `false`, `null`, arreglos `[a, ...b]` y objetos `{ a: 1, ...c }`.
- Rutas: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- Operadores: `!`, `-` unario, `*`, `/`, `%`, `+` (suma números; de lo contrario une textos), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :`, y paréntesis. `<`, `>`, `<=` y `>=` son `false` cuando cualquiera de los lados está vacío (`null`, ausente, `''`), así que `age(person.birthDate) < 18` es falso para alguien sin fecha de nacimiento.
- Funciones flecha: `x => x.id` y `(x, i) => i`. Solo funcionan como argumentos de `map`, `filter` y `find`.
- No permitido: `===`, `!==`, `=`, llamadas a métodos, `__proto__`, `prototype` y `constructor`. Las expresiones se limitan a 200 niveles de anidamiento y 2,000 caracteres.
- Cada evaluación tiene un presupuesto: 10,000 pasos, 200 niveles de anidamiento en tiempo de ejecución (incluida la recursión a través de funciones flecha), 50,000 caracteres de texto generado y listas de 5,000 elementos. Una expresión que lo supera falla, lo que oculta un bloque `showIf` en lugar de congelar la pantalla.

### Plantillas

Las propiedades de texto incrustan expresiones entre llaves: `"Last cleared on {formatDate(custom.bg_check_date)}."`. Estas propiedades son plantillas: `title` y `text` de alertas, `title` y `subtitle` de tarjetas, `helperText` de estadísticas, el `text` de `heading` / `infoText` / `copyToClipboard`, `title` de modales, `message` de confirmaciones, `url` y `to`. Los valores ausentes se muestran como texto vacío. En `url` y `to`, cada valor se codifica para URL.

### Funciones integradas {#built-in-functions}

| Función | Descripción |
|---|---|
| `daysSince(date)` | Días completos desde `date` hasta hoy (`null` si está vacío). |
| `daysUntil(date)` | Días completos desde hoy hasta `date`. |
| `age(date)` | Años completos desde `date`, por ejemplo `age(person.birthDate)`. `null` si está vacío, no es válido o está en el futuro. |
| `yearsSince(date)` | Años completos transcurridos desde `date`, por ejemplo `yearsSince(custom.baptism_date)`. `null` si está vacío; negativo para fechas futuras. |
| `today()` | La fecha local de hoy como `'YYYY-MM-DD'`. |
| `formatDate(date, format?)` | `short` (predeterminado), `long`, `iso`, `monthDay`, `monthYear` o `dateTime`. Los valores `YYYY-MM-DD` (y la forma de medianoche UTC de la API, `YYYY-MM-DDT00:00:00.000Z`) son fechas locales, así que nunca cambian de día. |
| `formatCurrency(amount, code?)` | Por ejemplo `$1,234.50` (predeterminado `USD`). |
| `formatNumber(n, decimals?)` | Por ejemplo `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | Mayúsculas y minúsculas del texto y espacios. |
| `concat(a, b, ...)` | Texto unido. Si el primer argumento es un arreglo, devuelve un único arreglo combinado. |
| `coalesce(a, b, ...)` | El primer valor que no sea `null`, ausente ni `''`. |
| `includes(listOrText, value)` | Prueba de pertenencia o de subcadena. |
| `len(v)` | Longitud de una lista o texto, o el número de claves de un objeto. Las funciones de lista también aceptan una lista codificada en JSON, como un valor multiSelect sin procesar `'["a","b"]'`. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | Funciones auxiliares de listas. `find` devuelve `null` cuando nada coincide. |
| `join(list, sep?)`, `split(text, sep?)` | El separador predeterminado es `', '` para `join` y `','` para `split` (las partes se recortan). |
| `replace(text, search, replacement)` | Reemplaza todas las apariciones. Texto plano, no expresión regular. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min` y `max` también aceptan una lista. |
| `toNumber(v)`, `toString(v)` | `toNumber` devuelve `null` cuando el valor no es un número. `toString` convierte `null` en `''`. |
| `urlEncode(v)` | `encodeURIComponent`. No es necesaria dentro de plantillas de URL. |
| `isEmpty(v)`, `isNotEmpty(v)` | Vacío significa `null`, ausente, texto en blanco, `[]` o `{}`. |

### Patrones comunes

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## Combinar paquetes

Una iglesia puede activar varios paquetes, por ejemplo *Background Checks*, *Accounting GL Codes* y un paquete de anulaciones específico de la iglesia. `mergeCustomizationManifests` los combina en su orden guardado, y los paquetes posteriores ganan los conflictos:

- `allowedHosts` se combinan (unión).
- Los **campos** se combinan por `key`, y la definición posterior reemplaza a la anterior.
- Las **ranuras** se concatenan: los bloques de cada paquete se agregan al final.
- **`sections`**: un `order` posterior reemplaza al anterior, las listas `hidden` se combinan y los `labels` se fusionan.
- Los **`fieldOverrides`** se combinan propiedad por propiedad.
- Los **`customViews`** se combinan por `id`.
- Las **tablas** en modo `patch` se componen columna por columna, así que un paquete posterior puede ocultar o mover una columna que agregó un paquete anterior. Una tabla `replace` posterior descarta las columnas anteriores. `defaultSort` toma el último valor indicado. Los `rowActions` se acumulan y se reemplazan por `id`.

---

## Catálogos {#catalogs}

### Objetos y campos nativos {#objects-and-native-fields}

| Tipo de objeto | Etiqueta | Permiso predeterminado de vista / edición | Campos nativos (`*` = solo lectura) |
|---|---|---|---|
| `person` | Persona | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Hogar | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Grupo | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Miembro de grupo | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Fondo | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Donación | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Lote de donaciones | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Campaña | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Evento | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | Plan | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Tarea | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Canción | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Campus | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### Pantallas, ranuras y secciones {#screens-slots-and-sections}

| Id de pantalla | Pantalla | Registro | Pantalla de edición | Ranuras | Secciones integradas |
|---|---|---|---|---|---|
| `person.overview` | Registro de persona | `person` | No | `identity.header` — Debajo del nombre de la persona en la tarjeta de identidad<br />`identity.badges` — Chips junto al estado de membresía en la tarjeta de identidad<br />`identity.details` — Filas adicionales en los datos de contacto de la tarjeta de identidad<br />`identity.actions` — Botones al pie de la tarjeta de identidad<br />`summary.top` — Encima de las tarjetas de resumen (alertas, avisos)<br />`summary.sections` (ranura de sección) — Tarjetas entre las secciones de resumen; asigne un id a cada tarjeta para ordenarla con `custom:<id>`<br />`summary.bottom` — Debajo de las tarjetas de resumen | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />Admite `customViews` |
| `person.edit` | Editar persona | `person` | Sí | `before.name` — Campos de entrada encima de los campos de nombre<br />`after.contact` — Campos de entrada después de los campos de contacto<br />`after.demographics` — Campos de entrada después del estado de membresía, fecha de nacimiento, género y otros datos demográficos<br />`custom.sections` — Tarjetas adicionales de campos de entrada al final del formulario<br />`actions` — Botones junto a Guardar / Cancelar | — |
| `person.create` | Agregar persona | `person` | Sí | `fields.extra` — Campos de entrada después de los campos integrados de nombre y correo | — |
| `person.giving` | Donaciones de la persona | `person` | No | `header.actions` — Botones en el encabezado de donaciones<br />`summary.top` — Encima de la lista de donaciones<br />`summary.bottom` — Debajo de la lista de donaciones | — |
| `group.overview` | Registro de grupo | `group` | No | `header.badges` — Chips junto al título del registro<br />`header.actions` — Botones en el encabezado del registro<br />`overview.top` — Encima del resumen del grupo<br />`overview.sections` (ranura de sección) — Tarjetas entre las secciones de resumen; asigne un id a cada tarjeta para ordenarla con `custom:<id>`<br />`overview.bottom` — Debajo del resumen del grupo | `members`, `sessions`, `calendar`, `health`, `notes`<br />Admite `customViews` |
| `group.edit` | Editar grupo | `group` | Sí | `fields.extra` — Campos de entrada después de los campos integrados del grupo<br />`custom.sections` — Tarjetas adicionales de campos de entrada al final del formulario | — |
| `fund.overview` | Registro de fondo | `fund` | No | `header.badges` — Chips junto al título del registro<br />`header.actions` — Botones en el encabezado del registro<br />`overview.top` — Encima de las donaciones del fondo<br />`overview.details` — Detalles clave/valor debajo del nombre del fondo<br />`overview.bottom` — Debajo de las donaciones del fondo | — |
| `fund.edit` | Editar fondo | `fund` | Sí | `fields.extra` — Campos de entrada después de los campos integrados del fondo | — |
| `donationBatch.overview` | Lote de donaciones | `donationBatch` | No | `header.actions` — Botones en el encabezado del lote<br />`summary.top` — Encima de las donaciones del lote<br />`summary.bottom` — Debajo de las donaciones del lote | — |
| `donation.edit` | Editar donación | `donation` | Sí | `fields.extra` — Campos de entrada después de los campos integrados de la donación | — |
| `campaign.overview` | Registro de campaña | `campaign` | No | `header.badges` — Chips junto al título del registro<br />`header.actions` — Botones en el encabezado del registro<br />`overview.top` — Encima del progreso de compromisos<br />`overview.bottom` — Debajo del progreso de compromisos | — |
| `campaign.edit` | Editar campaña | `campaign` | Sí | `fields.extra` — Campos de entrada después de los campos integrados de la campaña | — |
| `plan.overview` | Plan de servicio | `plan` | No | `header.badges` — Chips junto al título del registro<br />`header.actions` — Botones en el encabezado del registro<br />`overview.top` — Encima de los elementos y equipos del plan<br />`overview.bottom` — Debajo de los elementos y equipos del plan | — |
| `task.overview` | Tarea | `task` | No | `header.badges` — Chips junto al título del registro<br />`header.actions` — Botones en el encabezado del registro<br />`details.extra` — Filas adicionales en los detalles de la tarea<br />`overview.bottom` — Debajo de la conversación de la tarea | — |
| `task.edit` | Editar tarea | `task` | Sí | `fields.extra` — Campos de entrada después de los campos integrados de la tarea | — |
| `dashboard` | Panel | — | No | `top` — Encima de las tarjetas del panel<br />`sections` (ranura de sección) — Tarjetas entre las tarjetas del panel; asigne un id a cada tarjeta para ordenarla con `custom:<id>`<br />`bottom` — Debajo de las tarjetas del panel | `plans`, `tasks`, `groups` |
| `event.overview` | Evento | `event` | No | `header.actions` — Botones en el encabezado del evento<br />`details.extra` — Filas adicionales en los detalles del evento<br />`overview.bottom` — Debajo de los detalles del evento | — |
| `registrations.overview` | Inscripciones a eventos | `event` | No | `header.actions` — Botones en el encabezado de inscripciones<br />`summary.top` — Encima de la lista de inscripciones<br />`summary.bottom` — Debajo de la lista de inscripciones | — |

Solo las pantallas con secciones integradas (o con una ranura de sección) aceptan `sections`; en las demás es un error en lugar de una operación silenciosa que no hace nada.

### Tablas

| Id de tabla | Tabla | Filas | Ids de columnas integradas |
|---|---|---|---|
| `people.directory` | Directorio de personas | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | Grupos | `group` | `name`, `memberCount`, `actions` |
| `group.members` | Miembros del grupo | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | Fondos | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | Donaciones del fondo | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | Lotes de donaciones | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | Donaciones del lote | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | Donaciones de la persona | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | Campañas | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | Tareas | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | Planes de servicio | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | Inscripciones a eventos | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### Íconos {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## Validar y probar

Valide antes de publicar (o antes de entregar a un administrador JSON escrito por IA). Corrija cada **error** (la publicación se bloquea) y cada **advertencia**.

```bash
# CLI (se instala con el paquete)
npx churchapps-customizations validate my-pack.json            # legible para personas, sale con código 1 si hay errores
npx churchapps-customizations validate my-pack.json --strict   # también falla con advertencias
npx churchapps-customizations validate my-pack.json --json     # resultado completo + resumen de impacto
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
