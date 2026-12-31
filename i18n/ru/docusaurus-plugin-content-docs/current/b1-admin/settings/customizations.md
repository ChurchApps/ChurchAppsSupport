---
title: "Кастомизация"
description: "Создайте пакет кастомизации B1 Admin: один JSON-файл, который добавляет пользовательские поля к любому объекту ChurchApps и размещает их на экранах, в формах и таблицах."
---

# Кастомизация

<YouTube id="F22CIuyo8zg" title="Создание собственных кастомизаций в B1" />

Кастомизация для церкви — это **один JSON-файл** (он называется «пакетом», или pack). В этом единственном файле вы определяете:

1. **Пользовательские поля** для любого объекта ChurchApps (людей, групп, фондов, пожертвований, кампаний, событий и других) в разделе `objects.<objectType>.fields`.
2. **Все места, где эти поля появляются**: значки, подробности и карточки на экранах записей, поля ввода в формах редактирования, встроенные формы и всплывающие диалоги, столбцы таблиц, а также кнопки, которые открывают ссылки или копируют значения.

Создание пакета не требует написания кода, развёртывания или обновления приложения. Вы вставляете или загружаете JSON в **Settings → Customizations** (или загружаете стартовый пакет и редактируете его). B1Admin проверяет пакет с помощью `@churchapps/customizations` и не публикует его, пока не исправлены все ошибки; каждая ошибка выводится с точным путём в JSON. Пакеты хранятся в базе данных церкви с историей версий и откатом в один клик.

Раздел Customizations заменил прежний раздел **Custom Fields**, а существующие поля людей каждой церкви были перенесены в пакет с названием **Custom Person Fields** (`legacy-person-fields`). В том же разделе хранится список **Titles**; о них обоих см. [Пользовательские поля](./custom-fields.md).

> ### Основное правило: поля, объявленные в JSON, никогда не появляются автоматически
>
> Объявление поля в `objects.<entity>.fields` только создаёт для него место хранения. Ничего не появится, пока вы не разместите поле. Явно укажите каждое поле там, где хотите его видеть или редактировать:
>
> | Чтобы... | Разместите поле в... |
> |---|---|
> | Показать его в записи | Слоте экрана обзора, например `screens["person.overview"].slots["identity.badges"]`, `["fund.overview"].slots["overview.details"]`, `["group.overview"].slots["overview.sections"]` |
> | Редактировать вместе с записью | Слоте экрана редактирования: `person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit` |
> | Редактировать прямо на странице записи | Блоке `form` внутри карточки, блоке `inlineEdit` или действии `openModal`, которое содержит форму |
> | Показать в списке | Столбце в `tables.<tableId>`, например `people.directory`, `funds.list`, `groups.list` |
> | Использовать в ссылке или кнопке | Шаблоне `{custom.<key>}` в `action` (`openUrl`, `copyToClipboard`, `navigate`) |
>
> Поле, которое вы объявили, но не разместили, сохраняется, однако невидимо. Так и задумано: вы сами решаете, что показывает каждый экран.

Эта статья самодостаточна: в ней есть [правила](#rules), [три полных примера](#example-1-background-checks), которые можно скопировать, и полный [справочник](#top-level-manifest-customizationmanifest) по каждому экрану, слоту, таблице, блоку, полю ввода, действию, значку и функции. JSON Schema для автодополнения в редакторе опубликована по адресу `@churchapps/customizations/schema/customization.v1.schema.json`.

---

## Создание пакета

1. **Выберите идентификатор и название.** `id` — постоянный слаг (`grace-child-safety`). `name` — это то, что видят администраторы.
2. **Объявите поля** в `objects.<objectType>.fields`, у каждого есть постоянный `key` (`bg_check_status`), `label` и `type`.
3. **Разместите каждое поле.** Для каждого решите, где оно **редактируется** (в слоте экрана редактирования или во встроенной `form`) и где **показывается** (значки, подробности, карточки, столбцы таблиц). См. таблицу выше.
4. **Проверьте.** Вставьте JSON в **Settings → Customizations → Add Pack**. Ошибки и предупреждения появляются по мере ввода, каждое с указанием пути в JSON. Также можно выполнить `npx churchapps-customizations validate my-pack.json --strict`.
5. **Опубликуйте** пакет и откройте запись, чтобы проверить результат. Редактируйте и публикуйте повторно в любое время: каждая версия сохраняется, а **History** откатывает изменения в один клик. Если пакет сломал экран, включите **Safe Mode** в Settings → Customizations, чтобы приостановить все пакеты в вашем браузере.

Начинайте с одного из примеров ниже или со встроенного стартового пакета (**Load starter pack** в редакторе), а не с пустого файла.

### Использование ИИ-ассистента

Поскольку пакеты следуют строгой, полностью документированной схеме, ИИ-ассистент может написать или обновить пакет за вас. Передайте ему эту страницу (скопируйте её текст или адрес, если ассистент умеет открывать страницы) и опишите желаемое обычными словами, например: *«По этому руководству напиши пакет кастомизации B1Admin, который добавляет поле «размер футболки» для людей, позволяет редактировать его в форме редактирования человека и показывает его как столбец в справочнике людей».* Чтобы изменить существующий пакет, используйте **Download .json** в Settings → Customizations и передайте ассистенту этот файл.

Вставьте ответ ассистента в редактор. B1Admin проверит его как любой другой пакет, так что если ассистент ошибся, вы увидите точный путь для исправления (или можно вернуть ошибки ассистенту). Напомните ему об основном правиле, если объявленное поле нигде не появляется.

---

## Пример 1: проверки благонадёжности {#example-1-background-checks}

Поля человека для статуса проверки благонадёжности, даты и идентификатора заявителя. Значок статуса в записи человека, кнопка, которая открывает проверку в Protect My Ministry, карточка **Child Safety** со встроенной формой для обновления значений и столбец **BG Check** в справочнике людей.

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

Где находится каждое поле:

| Поле | Редактируется в | Показывается в |
|---|---|---|
| `bg_check_status` | Форме на карточке Child Safety | Значке в блоке личности, оповещении об истёкшей проверке, столбце **BG Check** |
| `bg_check_date` | Форме на карточке Child Safety | Столбце **BG Check Date** (по умолчанию скрыт; пользователи включают его в выборе столбцов) |
| `pmm_applicant_id` | Форме на карточке Child Safety | Ссылке кнопки **View Background Check** |

## Пример 2: коды GL-счетов фондов

Поля фонда для кода главной книги (general ledger), отдела и признака целевого фонда. Поля ввода в форме редактирования фонда, блок подробностей и значки на странице фонда, кнопка **Copy GL Code** и три столбца в списке фондов.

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

## Пример 3: подробности малой группы

Поля группы для комнаты встреч, детского ухода и ссылки на учебную программу. Поля ввода в форме редактирования группы, значок и карточка **Group Details** на странице группы (перед списком участников), а также столбец **Room** в списке групп.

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

### Встроенные стартовые пакеты

`STARTER_PACKS` содержит двенадцать готовых пакетов. Каждый проходит проверку без ошибок и предупреждений и размещает каждое объявленное в нём поле. Загрузите любой из них через **Load starter pack** в редакторе, чтобы прочитать его или адаптировать:

| Идентификатор пакета | Что он делает |
|---|---|
| `background-checks` | Поля человека `bg_check_status`, `bg_check_date` и `pmm_applicant_id`. Добавляет значок статуса, условные кнопки **View** и **Order Background Check**, оповещение о продлении через 700 дней, встроенную карточку формы **Child Safety & Screening** и столбец **BG Check** в справочнике людей. |
| `accounting-gl-codes` | Поля фонда `gl_account_code`, `restricted_fund` и `department`. Добавляет поля ввода в форме редактирования фонда, значки и подробности на странице фонда, а также столбцы в списке фондов. |
| `small-group-details` | Поля группы `childcare_provided`, `curriculum_url` и `meeting_notes`. Добавляет поля ввода в форме редактирования группы, значок, кнопку копирования ссылки и карточку подробностей на странице группы, а также столбцы в списке групп. |
| `pastoral-care` | Поля человека `baptism_date`, `salvation_date`, `care_priority` и `pastoral_shepherd`. Добавляет поля ввода в форме редактирования человека, значок приоритета заботы и карточку **Pastoral Care** на странице человека. |
| `kids-medical` | Поля человека `allergies`, `medical_notes`, `emergency_contact_name`, `emergency_contact_relationship` и `emergency_contact_phone`. Добавляет поля ввода в форме редактирования человека, значок и оповещение **Allergies**, кнопку **Call Emergency Contact**, карточку **Medical & Emergency**, а также столбцы аллергий и экстренного телефона в справочнике людей. |
| `guest-follow-up` | Поля человека `first_visit_date`, `how_heard`, `invited_by`, `inviter_relationship`, `follow_up_status`, `last_contact_date` и `next_steps`. Добавляет поля ввода в формах добавления и редактирования человека, меню **Follow Up** (звонок, эл. почта и диалог **Log Follow-Up**), оповещение-напоминание, карточку **Guest Follow-Up**, а также столбцы первого визита и повторного контакта в справочнике людей. |
| `volunteer-onboarding` | Поля человека `volunteer_skills`, `serving_frequency`, `unavailable_until`, `shirt_size`, `volunteer_orientation_date` и `volunteer_agreement_signed`. Добавляет поля ввода в форме редактирования человека, карточку хода адаптации, пользовательское представление **Volunteer Profile** с формой быстрого редактирования, а также столбцы навыков и размера футболки в справочнике людей. |
| `membership-leadership` | Поля человека `membership_class_date`, `membership_date`, `joined_by`, `previous_church`, `membership_certificate_url`, `leadership_role`, `leadership_term_start` и `leadership_term_end`. Переименовывает префикс имени в **Title**, добавляет поля ввода в форме редактирования человека, значок роли, оповещения об окончании срока служения, карточку **Membership & Leadership**, а также столбцы даты вступления в члены и роли в справочнике людей. |
| `giving-statements` | Поля человека `statement_delivery`, `statement_email` и `statement_addressee`, а также поля пожертвования `in_kind_item` и `receipt_requested`. Добавляет поля ввода в формах редактирования человека и пожертвования, настройки выписок и действия с донорским номером на странице пожертвований человека, а также столбцы в справочнике людей и в таблицах пожертвований партии и пожертвований человека. |
| `batch-deposits` | Поля партии пожертвований `counted_total`, `counted_by`, `verified_by`, `deposit_date`, `deposit_reference`, `ministry_group` и `reconciled`. Добавляет диалог **Record Count & Deposit**, статистику «подсчитано / внесено / разница» и оповещения о расхождениях на странице партии, столбцы депозита в списке партий и карточку **Offering Counting Checklist** на панели управления, расположенную после Giving. |
| `service-plan-production` | Поля плана `sermon_title`, `sermon_series`, `speaker`, `stage_setup`, `livestream_url` и `production_notes`. Добавляет значки, диалог **Production Details**, карточку **Sermon** с редактированием на месте и карточку **Production Notes** в плане служения, а также столбцы проповеди в списке планов. |
| `task-event-tracking` | Поля задачи `task_priority`, `task_category`, `task_acknowledged`, `task_reference_url` и `estimated_hours`, а также поля события `setup_needs`, `expected_attendance`, `setup_lead`, `facility_terms_agreed`, `room_condition` и `room_condition_notes`. Добавляет поля ввода задачи, значки приоритета, встроенный переключатель **Acknowledged** и столбцы приоритета в списке задач, а также диалог **Setup & Room Check**, подробности подготовки, оценку состояния помещения и показатель ожидаемой посещаемости для событий. |

---

## Правила {#rules}

`validateCustomizationManifest` проверяет все эти правила:

1. **Данные, а не код.** Нигде нет JavaScript, HTML или CSS. Каждое динамическое значение — это изолированное **выражение** (`showIf`, `expr`) или **шаблон** с частями `{выражение}`.
   - Используйте **`==` и `!=`**. **`===` и `!==` — синтаксические ошибки.** `==` строгое, но `null` и отсутствующее значение считаются равными (`custom.x == null` истинно, если `x` никогда не был задан).
   - **Без вызова методов.** Пишите `lower(s)`, а не `s.toLowerCase()`; `map(list, x => x.id)`, а не `list.map(...)`. Существуют только [встроенные функции](#built-in-functions).
2. **Неизвестные ключи — ошибки везде.** Валидатор предлагает ближайший допустимый ключ (`unknown field "colour". Did you mean "color"?`).
3. **Только идентификаторы из каталогов.** Идентификаторы экранов, имена слотов, идентификаторы разделов, таблиц, встроенных столбцов, значки, типы виджетов, полей ввода и действий, а также функции должны браться из [каталогов](#catalogs). Опечатки — это ошибки, а не тихо игнорируемые строки.
4. **Сначала объявите пользовательские поля, затем разместите их.** Поместите каждое поле в `objects.<objectType>.fields` и читайте его как `custom.<key>`. Объявленное поле в B1 Admin **нигде** не показывается, пока слот, форма, столбец таблицы или действие его не использует, поэтому размещайте каждое поле там, где его редактируют и где показывают. (`memberApp` — отдельная настройка: она выводит поле человека в собственный профиль участника в приложении B1.) Необъявленный `custom.<key>` — это **предупреждение**, а не ошибка, потому что его может объявить другой пакет.
5. **Ключи полей постоянны.** `key` должен соответствовать `/^[a-z][a-z0-9_]*$/` (например, `bg_check_status`). Значения хранятся по ключу, поэтому переименование ключа оставит существующие данные без связи. Меняйте `label`.
6. **Только безопасные URL.** Действия `openUrl` и шаблоны `url` у `link`/`image` должны **начинаться с литерала**: `https://<host>`, `mailto:`, `tel:` или внутреннего пути `/path`. Адреса `http://`, `javascript:`, `data:`, `vbscript:`, `file:` и protocol-relative `//host` отклоняются. Хост должен быть записан буквально (а не как `https://{custom.host}/`).
7. **Внешние хосты — только из списка.** Каждый хост `https://`, который открывает шаблон, должен быть указан в `allowedHosts` как простое имя хоста (`"app.protectmyministry.com"`, без протокола, пути или подстановочного знака).
8. **Каждое `{выражение}` в URL автоматически кодируется.** Значение `a/b?c` превращается в `a%2Fb%3Fc`, поэтому данные полей никогда не изменят адрес назначения. Не оборачивайте значения в `urlEncode()` внутри URL-шаблонов: это закодирует их дважды.
9. **У каждого блока есть `type`, кроме полей ввода в формах.** Внутри `fields` блока формы и напрямую в слотах **экранов редактирования** поле ввода можно записать как `{ "bind": "custom.key", "input": "select" }`. В остальных местах поля ввода должны находиться внутри `{ "type": "form", "fields": [...] }`. Никогда не помещайте блок формы на экран редактирования, так как там уже есть форма.
10. **Варианты выбора.** Поля `select` и `multiSelect` требуют `choices`. Поля ввода `select`, `multiSelect` и `radio` требуют `choices`, если только не привязаны к полю select, которое их уже объявляет.
11. **Карточкам разделов нужны идентификаторы.** Карточке в слоте раздела (например, `summary.sections` на `person.overview`) нужен `id`, прежде чем `sections.order` сможет разместить её как `"custom:<id>"`.
12. **Разрешения** — это строки `"<Api>.<ContentType>.<Action>"` из `KNOWN_PERMISSIONS`, например `"MembershipApi.People.Edit"`. Блок с `permissions` показывается только пользователям, у которых есть все перечисленные разрешения. Неизвестное разрешение — это предупреждение, поскольку ни у одного пользователя его не будет. `"MembershipApi.Domain.Admin"` разворачивается в отдельные разрешения при входе и никогда не появляется в списке разрешений пользователя, поэтому указывайте нужное конкретное разрешение.
13. **Допустимый `id`.** `id` пакета должен соответствовать `/^[a-z0-9][a-z0-9-]*$/`, а `engine` должен быть `1`.

---

## Манифест верхнего уровня (`CustomizationManifest`) {#top-level-manifest-customizationmanifest}

| Поле | Обязательное | Тип | Описание |
|---|---|---|---|
| `engine` | Да | `1` | Версия движка (`CUSTOMIZATION_ENGINE_VERSION`). |
| `id` | Да | `string` | Слаг пакета, `/^[a-z0-9][a-z0-9-]*$/`. Остаётся неизменным между версиями пакета. |
| `name` | Да | `string` | Отображается в Settings → Customizations. |
| `description` | Нет | `string` | Что делает пакет. |
| `version` | Нет | `string` | Ваша собственная метка (например, `"1.2.0"`). B1Admin также нумерует каждую опубликованную версию. |
| `allowedHosts` | Нет | `string[]` | Простые имена хостов, которые могут открывать шаблоны URL `https://`. |
| `objects` | Нет | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | Пользовательские поля для каждого типа объекта. |
| `screens` | Нет | `{ [screenId]: ScreenCustomization }` | Блоки слотов, расположение разделов, переопределения полей и пользовательские представления для каждого экрана. |
| `tables` | Нет | `{ [tableId]: TableCustomization }` | Изменения столбцов для каждой таблицы. |
| `$schema` | Нет | `string` | URL JSON Schema для редакторов. Движок его игнорирует. |

---

## Пользовательские поля (`objects`)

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

| Ключ поля | Обязательный | Описание |
|---|---|---|
| `key` | Да | Постоянный слаг, `/^[a-z][a-z0-9_]*$/`. Должен быть уникальным для каждого типа объекта. |
| `label` | Да | Название по умолчанию, которое отображается везде, где появляется поле. |
| `type` | Да | Один из типов полей, перечисленных ниже. |
| `choices` | `select` / `multiSelect` | Каждый вариант — это либо `"Text"`, либо `{ "value": "Stored", "label"?: "Shown", "color"?: "<color>" }`. Значения должны быть уникальными. |
| `placeholder`, `helperText` | Нет | Подсказки для полей ввода. |
| `defaultValue` | Нет | Начальное значение для новых записей. Оно должно соответствовать типу: логическое значение, число, значение варианта или массив для `multiSelect`. |
| `required` | Нет | Поле обязательно к заполнению на экранах редактирования. |
| `validation` | Нет | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`. `pattern` — это исходный текст регулярного выражения (без слешей) длиной не более 200 символов. |
| `permissions` | Нет | `{ view?, edit? }`. Они строже, чем [разрешения по умолчанию](#objects-and-native-fields) объекта, и соблюдаются API. |
| `memberApp` | Нет | Только поля людей. `"view"` показывает поле в собственном профиле участника в приложении B1; `"edit"` также позволяет участнику его изменить, через группу одобрения каталога, если она есть у церкви. Без него поле видят только сотрудники. Участник всегда видит собственное значение, независимо от `permissions`. Не допускается для полей `personRef`, `groupRef`, `fundRef` или `file`. См. [Показ поля участникам](./custom-fields.md#showing-a-field-to-members). |
| `sort` | Нет | Порядок в общих списках полей. |

**Типы полей:** `text`, `textarea`, `number` (целое), `decimal`, `currency`, `boolean`, `date` (хранится как `YYYY-MM-DD`), `dateTime`, `select`, `multiSelect`, `email`, `phone`, `url`, `rating`, `personRef` / `groupRef` / `fundRef` (хранят идентификатор записи) и `file`.

**Типы устаревших полей человека** сопоставляются с этими типами при миграции (`LEGACY_PERSON_FIELD_TYPE_MAP`): `Textbox → text`, `Whole Number → number`, `Decimal → decimal`, `Date → date`, `Yes/No → boolean`, `Multiple Choice → select`.

**`validation.pattern`** — это исходный текст регулярного выражения JavaScript (без слешей и флагов, не более 200 символов). Шаблоны, которые могут привести к катастрофическому откату (backtracking), отклоняются: повторяющаяся группа, содержащая другой повтор или `|`, например `(a+)+`, `([a-z]+)*` или `(\w+\s?)+`. Пишите `^\w+(\s\w+)*$` вместо `^(\w+\s?)+$`.

Публикация пакета создаёт или обновляет его поля. Они появляются только там, где пакет их размещает (см. [основное правило](#основное-правило-поля-объявленные-в-json-никогда-не-появляются-автоматически)). Удаление поля из пакета архивирует это поле. Его сохранённые значения никогда не удаляются.

---

## Экраны (`screens`)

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

- **`slots`**: сопоставляет имя слота с массивом блоков. Слоты, которые манифест не заполняет, ничего не выводят. Все слоты перечислены в [Экраны, слоты и разделы](#screens-slots-and-sections).
- **`sections`**: `order` перечисляет встроенные идентификаторы разделов и идентификаторы `custom:<cardId>` в порядке их показа. Разделы, которых нет в списке, сохраняют свой исходный порядок после перечисленных. `hidden` скрывает разделы, а `labels` переименовывает их. Разделы есть только у `person.overview`, `group.overview` и `dashboard`; `sections` на других экранах — ошибка.
- **`fieldOverrides`** (**только на экранах редактирования**, например `person.edit`): ключи — это путь встроенного поля (`"person.membershipStatus"`) или `"custom.<key>"`. Каждое переопределение имеет вид `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`. Поле не может быть одновременно скрытым и обязательным. На экранах обзора нет встроенной формы для изменения, поэтому `fieldOverrides` там — ошибка.
- **`customViews`**: страницы с детализацией, которые открываются по адресу `?view=custom:<id>`; каждая имеет вид `{ id, label, icon?, permissions?, blocks }`. Они доступны на `person.overview` и `group.overview`.

**Экраны редактирования** (`person.edit`, `person.create`, `group.edit`, `fund.edit`, `donation.edit`, `campaign.edit`, `task.edit`) размещают поля ввода слотов внутри встроенной формы, поэтому они сохраняются вместе с ней. На экранах обзора собирайте значения через блок `form`, блок `inlineEdit` или действие `openModal`, содержащее форму.

---

## Блоки

Каждый блок принимает эти **общие ключи**:

| Ключ | Описание |
|---|---|
| `id` | Буквы, цифры, `-` и `_`. Должен быть уникальным на экране. Обязателен для карточек, которые размещает `sections.order`. |
| `showIf` | Выражение. Блок отображается, только если оно истинно. |
| `permissions` | `string[]`. У пользователя должны быть все перечисленные разрешения. |
| `grid` | `{ xs?, sm?, md?, lg? }`, каждое значение от 1 до 12 (колонки MUI Grid). |

### Виджеты отображения

`{ "type": "<widget>", "bind": "<path>" }` или `{ "type": "<widget>", "expr": "<expression>" }`. Требуется ровно одно из `bind` и `expr`. `link` и `image` могут использовать только `url`.

| Виджет | Показывает | Дополнительные ключи |
|---|---|---|
| `text` | Простой текст | `variant`: `plain` \| `bold` \| `muted` \| `monospace`; `copyable` |
| `badge` | Цветной чип | `colorMap` (значение → цвет), `defaultColor`, `variant`: `filled` \| `outlined` |
| `date` | Локализованную дату | |
| `relativeDate` | «3 дня назад» / «через 2 недели» | |
| `age` | Возраст в годах по дате | |
| `currency` | Денежную сумму | |
| `number` | Отформатированное число | |
| `percent` | Проценты: `42` отображается как `42%` (а не как доля от 0 до 1) | |
| `boolean` | Yes / No | `trueLabel`, `falseLabel` |
| `email` | Ссылку `mailto:` | `copyable` |
| `phone` | Ссылку `tel:` | `copyable` |
| `link` | Ссылку | `url` (шаблон URL) или привязанное значение `url`; `target` |
| `tagList` | Чипы для массива или текста через запятую | `colorMap`, `defaultColor`, `variant` |
| `rating` | Звёзды | `max` |
| `progress` | Индикатор прогресса | `max` (по умолчанию 100) |
| `image` | Изображение | `url` или привязанное значение. Адрес изображения из `expr` загружается только по внутреннему пути `/path` или из хоста `https://` в `allowedHosts`. |
| `markdown` | Отрисованный Markdown (очищенный) | |
| `entityLink` | Ссылку на запись по идентификатору | `entityType` (обязательный) |

Каждый виджет также принимает `label` (отображается как подпись или как ключ в `keyValueGrid`) и `emptyText` (показывается, когда значение пустое). Поле `file` отображается как ссылка на загруженный файл (его виджет по умолчанию — `link`). Ссылка, которая **привязана** к пользовательскому полю `url` (вместо шаблона `url`), открывает любой адрес `https://`, который хранится в поле. Список разрешённых хостов применяется только к шаблонам URL, записанным в манифесте, а B1Admin всё равно отклоняет значения не `https` во время работы.

**Цвета:** `default`, `primary`, `secondary`, `success`, `warning`, `error`, `info`.

### Блоки компоновки

| Тип | Ключи | Примечания |
|---|---|---|
| `card` | `title`?, `subtitle`? (шаблоны), `icon`?, `children` | Карточка с заголовком. В слоте раздела задайте ей `id`. |
| `grid` | `spacing`?, `children` | Дочерние элементы используют собственные размеры `grid`. |
| `stack` | `direction`? (`row` \| `column`), `spacing`?, `children` | |
| `keyValueGrid` | `columns`? (от 1 до 4), `items` | В `items` находятся виджеты отображения. `label` каждого элемента служит ключом. |
| `stat` | `label`, `bind` \| `expr`, `display`?, `icon`?, `color`?, `helperText`? | Плитка KPI. |
| `alert` | `severity` (`success` \| `info` \| `warning` \| `error`), `title`?, `text` | `title` и `text` — это шаблоны. |
| `divider` | `label`? | |

### Интерактивные блоки

| Тип | Ключи | Примечания |
|---|---|---|
| `action` | См. [Действия](#actions-links--buttons). | Кнопка или ссылка. |
| `actionGroup` | `label`?, `variant`? (`buttons` \| `menu`), `icon`?, `actions` | Ряд кнопок или меню. |
| `form` | `title`?, `submitLabel`?, `fields` | Встроенная форма, которая сохраняет привязанные значения текущей записи. `fields` может содержать только поля ввода. |
| `inlineEdit` | `bind`, `input`?, `label`?, `display`?, `choices`?, `validation`?, `colorMap`?, `defaultColor`?, `emptyText`? | Показывает одно значение с кнопкой-карандашом для редактирования на месте. |

### Поля ввода

`{ "bind": "custom.key", "input": "<input>" }` внутри `form.fields` или слота экрана редактирования. Для явного блока ввода пишите `{ "type": "input", ... }`.

| Ключ | Описание |
|---|---|
| `input` | Один из типов полей ввода, перечисленных ниже. Может быть опущен, если `bind` указывает на поле, объявленное в пакете или встроенное поле: тогда тип определяется по типу поля (`boolean` → `switch`, `select` → `select`, `date` → `date`, `personRef` → `personLookup`, ... см. `DEFAULT_INPUT_FOR_FIELD_TYPE`). Обязателен для `heading`, `divider`, `infoText` и необъявленных полей. |
| `bind` | Путь значения, которое редактирует поле ввода: `custom.<key>` или редактируемое встроенное поле, например `person.contactInfo.email`. Не используется для `heading`, `divider` или `infoText`. К полям, доступным только для чтения, нельзя привязать ввод. |
| `label`, `placeholder`, `helperText`, `choices`, `validation`, `required`, `defaultValue` | По умолчанию берутся из определения привязанного поля. |
| `readOnly`, `showIf`, `permissions`, `grid` | |
| `text` | Шаблон для `heading` и `infoText` или полный текст согласия для `consentCheckbox` (отдельно от его короткого `label`). |
| `min`, `max`, `step` | Для `number`, `slider` и `rating`. |

**Типы полей ввода:** `text`, `textarea`, `number`, `decimal`, `currency`, `email`, `phone`, `url`, `markdown`, `select`, `multiSelect`, `radio`, `checkbox`, `switch`, `yesNo`, `consentCheckbox`, `date`, `dateTime`, `rating`, `slider`, `color`, `file`, `campusSelect`, `personLookup`, `groupLookup`, `fundLookup`, а также служебные для разметки `heading`, `divider` и `infoText`.

Поле ввода, которое не подходит к типу своего поля, — это предупреждение, например `date`, привязанный к полю `boolean`. Для логических полей подходят `switch`, `checkbox`, `yesNo`, `consentCheckbox`, `select` или `radio`. Поля `personRef` принимают `personLookup`, `groupRef` — `groupLookup`, а `fundRef` — `fundLookup`.

---

## Действия (ссылки и кнопки) {#actions-links--buttons}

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

| `action` | Обязательные ключи | Поведение |
|---|---|---|
| `openUrl` | `url` | Заполняет шаблон URL (каждое `{expr}` кодируется в URL), проверяет его через `isSafeActionUrl` и открывает. `target` — это `_blank` (открывается с `rel="noopener noreferrer"`) или `_self`. |
| `navigate` | `to` | Переход внутри приложения по шаблону пути, который начинается с одного символа `/`, например `"/people/{person.id}?view=custom:safety"`. |
| `copyToClipboard` | `text` | Копирует заполненный шаблон и показывает подтверждение. |
| `openModal` | `modal: { title, maxWidth?, blocks }` | Открывает диалог с любыми блоками, включая `form`. |
| `startWorkflow` | `workflowId` | Записывает текущего человека в процесс (workflow). Работает только на экранах и в таблицах людей. |
| `triggerWebhook` | `webhookKey` | Отправляет событие `customization.action` с текущей записью на вебхук, идентификатор или имя которого совпадает с `webhookKey` (**Settings → Developer → Webhooks**). Вызов проходит через сервер, поэтому секреты не попадают в браузер. Для него нужна запись, поэтому на `dashboard` он не допускается. |

Прочие ключи: `variant` (`contained` \| `outlined` \| `text` \| `link` \| `icon`; для `icon` обязателен `icon`), `color` (`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`), `icon` (из [Значков](#icons)) и `confirm` (`{ title, message, confirmLabel? }`, где `message` — это шаблон). Ключ, относящийся к другому типу действия, — ошибка, например `to` у `openUrl`.

**Правила URL:**

| URL начинается с | Разрешено? |
|---|---|
| `https://<literal host>` | Да, если хост указан в `allowedHosts` |
| `mailto:`, `tel:` | Да |
| `/path` (внутри приложения) | Да |
| `{expression}` (без литерального префикса) | Нет. Адрес назначения невозможно проверить. |
| `https://{expression}` | Нет. Хост должен быть литералом. |
| `http://`, `//host`, `javascript:`, `data:`, `vbscript:`, `file:`, что-либо другое | Нет |
| Любой адрес, содержащий `\` (например, `/\evil.com`, `/foo\bar`) | Нет. Браузеры воспринимают `\` как `/`. |
| `https://user:pass@host` | Нет |

---

## Таблицы (`tables`)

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

- **`mode: "patch"`** (по умолчанию) сохраняет встроенные столбцы. Укажите **идентификатор встроенного столбца**, чтобы переопределить его `label`, `display`, `width`, `align`, `sortable` или `hidden`, либо чтобы переместить его. Укажите **новый идентификатор** с `bind` или `expr`, чтобы добавить столбец. Новые столбцы добавляются перед завершающими системными столбцами (`edit`, `actions`, `deleteOption`), если только `before`/`after` не задают их место. Перемещения выполняются в порядке списка и могут ссылаться на столбцы, добавленные позже в списке.
- **`mode: "replace"`** показывает ровно перечисленные столбцы в указанном порядке. Перечисленный встроенный идентификатор сохраняет свою исходную отрисовку. `before` и `after` игнорируются.
- **Ключи столбца:** `id`, `label`, `bind` | `expr`, `display` (любой виджет отображения; по умолчанию используется виджет привязанного поля, поэтому привязанный `select` — это `badge`, а привязанный `boolean` — `boolean`), `colorMap` / `defaultColor` (для `badge` / `tagList`), `url` + `target` (для `link`), `trueLabel` / `falseLabel` (для `boolean`), `max` (для `rating` / `progress`), `entityType` (для `entityLink`), `width` (пиксели или длина CSS, например `"120px"` или `"15%"`), `align` (`left` \| `center` \| `right`), `sortable`, `hidden` (полностью удаляет столбец), `defaultVisible` (`false` означает, что столбец предлагается в выборе столбцов, но по умолчанию выключен), `before` / `after`, `permissions` и `exportable` (включается в экспорт CSV; по умолчанию true).
- **Область строки:** `row` (и имя объекта, например `person`, — это та же запись), `custom` (пользовательские значения строки), `user` и `church`.
- Пользователи по-прежнему могут сами показывать и скрывать столбцы. **Reset to church default** возвращает их к расположению из манифеста.

---

## Выражения и шаблоны

### Имена в области видимости

| Где | Имена |
|---|---|
| Экран с записью (например, `person.overview`) | `<objectType>` (например, `person`), `custom`, `user`, `church` |
| `dashboard` | `user`, `church` |
| Таблицы (столбцы, `rowActions`) | `row`, `<objectType>`, `custom`, `user`, `church` |

`user` — это вошедший пользователь (`user.id`, `user.firstName`, `user.lastName`, `user.email`, `user.personId`). `church` — текущая церковь (`church.id`, `church.name`, `church.subDomain`). Чтение неизвестного имени — ошибка. Чтение неизвестного встроенного пути (например, `person.contactInfo.emial`) — предупреждение.

### Синтаксис

- Литералы: `'text'`, `"text"`, `12`, `1.5`, `true`, `false`, `null`, массивы `[a, ...b]` и объекты `{ a: 1, ...c }`.
- Пути: `person.name.first`, `custom.bg_check_status`, `row['id']`, `items[0]`.
- Операторы: `!`, унарный `-`, `*`, `/`, `%`, `+` (складывает числа, иначе объединяет текст), `-`, `<`, `>`, `<=`, `>=`, `==`, `!=`, `&&`, `||`, `??`, `? :`, а также скобки. `<`, `>`, `<=` и `>=` дают `false`, если любая сторона пустая (`null`, отсутствует, `''`), поэтому `age(person.birthDate) < 18` ложно для человека без даты рождения.
- Лямбды: `x => x.id` и `(x, i) => i`. Они работают только как аргументы для `map`, `filter` и `find`.
- Не допускаются: `===`, `!==`, `=`, вызовы методов, `__proto__`, `prototype` и `constructor`. Выражения ограничены 200 уровнями вложенности и 2 000 символами.
- Каждое вычисление имеет бюджет: 10 000 шагов, 200 уровней вложенности во время выполнения (включая рекурсию через лямбды), 50 000 символов построенного текста и списки до 5 000 элементов. Выражение, которое превышает бюджет, завершается с ошибкой, и блок с `showIf` скрывается, вместо того чтобы подвешивать экран.

### Шаблоны

Текстовые свойства встраивают выражения в фигурные скобки: `"Last cleared on {formatDate(custom.bg_check_date)}."`. Эти свойства являются шаблонами: `title` и `text` у alert, `title` и `subtitle` у card, `helperText` у stat, `text` у `heading` / `infoText` / `copyToClipboard`, `title` у modal, `message` у confirm, `url` и `to`. Отсутствующие значения выводятся как пустой текст. В `url` и `to` каждое значение кодируется в URL.

### Встроенные функции {#built-in-functions}

| Функция | Описание |
|---|---|
| `daysSince(date)` | Целое число дней от `date` до сегодня (`null`, если пусто). |
| `daysUntil(date)` | Целое число дней от сегодня до `date`. |
| `age(date)` | Целое число полных лет с `date`, например `age(person.birthDate)`. `null`, если пусто, некорректно или в будущем. |
| `yearsSince(date)` | Целое число прошедших лет с `date`, например `yearsSince(custom.baptism_date)`. `null`, если пусто; отрицательное для будущих дат. |
| `today()` | Сегодняшняя локальная дата в формате `'YYYY-MM-DD'`. |
| `formatDate(date, format?)` | `short` (по умолчанию), `long`, `iso`, `monthDay`, `monthYear` или `dateTime`. Значения `YYYY-MM-DD` (и форма API полночь по UTC, `YYYY-MM-DDT00:00:00.000Z`) считаются локальными датами, поэтому день никогда не сдвигается. |
| `formatCurrency(amount, code?)` | например, `$1,234.50` (по умолчанию `USD`). |
| `formatNumber(n, decimals?)` | например, `1,234`. |
| `lower(s)`, `upper(s)`, `trim(s)` | Регистр текста и пробелы. |
| `concat(a, b, ...)` | Объединённый текст. Если первый аргумент — массив, возвращает один объединённый массив. |
| `coalesce(a, b, ...)` | Первое значение, которое не является `null`, отсутствующим или `''`. |
| `includes(listOrText, value)` | Проверка вхождения в список или подстроки. |
| `len(v)` | Длина списка или текста либо количество ключей объекта. Функции списков также принимают закодированный в JSON список, например необработанное значение multiSelect `'["a","b"]'`. |
| `map(list, x => ...)`, `filter(list, x => ...)`, `find(list, x => ...)` | Помощники для списков. `find` возвращает `null`, если ничего не найдено. |
| `join(list, sep?)`, `split(text, sep?)` | Разделитель по умолчанию — `', '` для `join` и `','` для `split` (части обрезаются по краям). |
| `replace(text, search, replacement)` | Заменяет все вхождения. Обычный текст, а не регулярное выражение. |
| `startsWith(text, prefix)`, `endsWith(text, suffix)` | |
| `abs(n)`, `round(n, decimals?)`, `min(...)`, `max(...)` | `min` и `max` также принимают список. |
| `toNumber(v)`, `toString(v)` | `toNumber` возвращает `null`, если значение не является числом. `toString` превращает `null` в `''`. |
| `urlEncode(v)` | `encodeURIComponent`. Внутри URL-шаблонов не нужна. |
| `isEmpty(v)`, `isNotEmpty(v)` | Пусто означает `null`, отсутствует, пустой текст, `[]` или `{}`. |

### Типичные шаблоны

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## Объединение пакетов

Церковь может подключить несколько пакетов, например *Background Checks*, *Accounting GL Codes* и пакет с переопределениями для конкретной церкви. `mergeCustomizationManifests` объединяет их в сохранённом порядке, и более поздние пакеты побеждают при конфликтах:

- `allowedHosts` объединяются (объединение множеств).
- **Поля** объединяются по `key`, при этом более позднее определение заменяет более раннее.
- **Слоты** складываются: блоки каждого пакета добавляются в конец.
- **`sections`**: более поздний `order` заменяет более ранний, списки `hidden` объединяются, а `labels` сливаются.
- **`fieldOverrides`** объединяются по свойствам.
- **`customViews`** объединяются по `id`.
- **Таблицы** в режиме `patch` составляются постолбец за столбцом, поэтому более поздний пакет может скрыть или переместить столбец, добавленный более ранним. Более поздняя таблица `replace` отбрасывает прежние столбцы. `defaultSort` берёт последнее заданное значение. `rowActions` накапливаются и заменяются по `id`.

---

## Каталоги {#catalogs}

### Объекты и встроенные поля {#objects-and-native-fields}

| Тип объекта | Название | Разрешение на просмотр / редактирование по умолчанию | Встроенные поля (`*` = только чтение) |
|---|---|---|---|
| `person` | Человек | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | Семья | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | Группа | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | Участник группы | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | Фонд | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | Пожертвование | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | Партия пожертвований | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | Кампания | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | Событие | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | План | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | Задача | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | Песня | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | Кампус | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### Экраны, слоты и разделы {#screens-slots-and-sections}

| Идентификатор экрана | Экран | Запись | Экран редактирования | Слоты | Встроенные разделы |
|---|---|---|---|---|---|
| `person.overview` | Запись человека | `person` | Нет | `identity.header` — под именем человека в карточке личности<br />`identity.badges` — чипы рядом со статусом членства в карточке личности<br />`identity.details` — дополнительные строки в контактных данных карточки личности<br />`identity.actions` — кнопки внизу карточки личности<br />`summary.top` — над сводными карточками (оповещения, баннеры)<br />`summary.sections` (слот разделов) — карточки среди сводных разделов; задайте каждой карточке идентификатор, чтобы упорядочить её через `custom:<id>`<br />`summary.bottom` — под сводными карточками | `attendance`, `giving`, `groups`, `notes`, `deliveryProblems`, `documents`, `forms`, `requests`, `tasks`<br />Поддерживает `customViews` |
| `person.edit` | Редактирование человека | `person` | Да | `before.name` — поля ввода над полями имени<br />`after.contact` — поля ввода после контактных полей<br />`after.demographics` — поля ввода после статуса членства, даты рождения, пола и других демографических данных<br />`custom.sections` — дополнительные карточки с полями ввода в конце формы<br />`actions` — кнопки рядом с Save / Cancel | — |
| `person.create` | Добавление человека | `person` | Да | `fields.extra` — поля ввода после встроенных полей имени и эл. почты | — |
| `person.giving` | Пожертвования человека | `person` | Нет | `header.actions` — кнопки в заголовке пожертвований<br />`summary.top` — над списком пожертвований<br />`summary.bottom` — под списком пожертвований | — |
| `group.overview` | Запись группы | `group` | Нет | `header.badges` — чипы рядом с названием записи<br />`header.actions` — кнопки в заголовке записи<br />`overview.top` — над обзором группы<br />`overview.sections` (слот разделов) — карточки среди разделов обзора; задайте каждой карточке идентификатор, чтобы упорядочить её через `custom:<id>`<br />`overview.bottom` — под обзором группы | `members`, `sessions`, `calendar`, `health`, `notes`<br />Поддерживает `customViews` |
| `group.edit` | Редактирование группы | `group` | Да | `fields.extra` — поля ввода после встроенных полей группы<br />`custom.sections` — дополнительные карточки с полями ввода в конце формы | — |
| `fund.overview` | Запись фонда | `fund` | Нет | `header.badges` — чипы рядом с названием записи<br />`header.actions` — кнопки в заголовке записи<br />`overview.top` — над пожертвованиями фонда<br />`overview.details` — пары «ключ / значение» под названием фонда<br />`overview.bottom` — под пожертвованиями фонда | — |
| `fund.edit` | Редактирование фонда | `fund` | Да | `fields.extra` — поля ввода после встроенных полей фонда | — |
| `donationBatch.overview` | Партия пожертвований | `donationBatch` | Нет | `header.actions` — кнопки в заголовке партии<br />`summary.top` — над пожертвованиями партии<br />`summary.bottom` — под пожертвованиями партии | — |
| `donation.edit` | Редактирование пожертвования | `donation` | Да | `fields.extra` — поля ввода после встроенных полей пожертвования | — |
| `campaign.overview` | Запись кампании | `campaign` | Нет | `header.badges` — чипы рядом с названием записи<br />`header.actions` — кнопки в заголовке записи<br />`overview.top` — над прогрессом обещаний<br />`overview.bottom` — под прогрессом обещаний | — |
| `campaign.edit` | Редактирование кампании | `campaign` | Да | `fields.extra` — поля ввода после встроенных полей кампании | — |
| `plan.overview` | План служения | `plan` | Нет | `header.badges` — чипы рядом с названием записи<br />`header.actions` — кнопки в заголовке записи<br />`overview.top` — над элементами и командами плана<br />`overview.bottom` — под элементами и командами плана | — |
| `task.overview` | Задача | `task` | Нет | `header.badges` — чипы рядом с названием записи<br />`header.actions` — кнопки в заголовке записи<br />`details.extra` — дополнительные строки в подробностях задачи<br />`overview.bottom` — под перепиской по задаче | — |
| `task.edit` | Редактирование задачи | `task` | Да | `fields.extra` — поля ввода после встроенных полей задачи | — |
| `dashboard` | Панель управления | — | Нет | `top` — над карточками панели управления<br />`sections` (слот разделов) — карточки среди карточек панели управления; задайте каждой карточке идентификатор, чтобы упорядочить её через `custom:<id>`<br />`bottom` — под карточками панели управления | `plans`, `tasks`, `groups` |
| `event.overview` | Событие | `event` | Нет | `header.actions` — кнопки в заголовке события<br />`details.extra` — дополнительные строки в подробностях события<br />`overview.bottom` — под подробностями события | — |
| `registrations.overview` | Регистрации на событие | `event` | Нет | `header.actions` — кнопки в заголовке регистраций<br />`summary.top` — над списком регистраций<br />`summary.bottom` — под списком регистраций | — |

Только экраны со встроенными разделами (или со слотом разделов) принимают `sections`; на остальных это ошибка, а не тихо игнорируемый параметр.

### Таблицы

| Идентификатор таблицы | Таблица | Строки | Идентификаторы встроенных столбцов |
|---|---|---|---|
| `people.directory` | Справочник людей | `person` | `photo`, `displayName`, `lastName`, `firstName`, `middleName`, `address`, `city`, `state`, `zip`, `email`, `phone`, `birthDate`, `birthDay`, `age`, `gender`, `grade`, `school`, `membershipStatus`, `donorNumber`, `campus`, `maritalStatus`, `anniversary`, `nametagNotes`, `dateAdded`, `deleteOption` |
| `groups.list` | Группы | `group` | `name`, `memberCount`, `actions` |
| `group.members` | Участники группы | `groupMember` | `photo`, `name`, `leader`, `email`, `phone`, `actions` |
| `funds.list` | Фонды | `fund` | `name`, `taxDeductible`, `edit` |
| `fund.donations` | Пожертвования фонда | `donation` | `date`, `donor`, `batch`, `amount` |
| `donations.batches` | Партии пожертвований | `donationBatch` | `name`, `batchDate`, `donationCount`, `totalAmount`, `status`, `edit` |
| `donations.batchItems` | Пожертвования в партии | `donation` | `donor`, `date`, `method`, `memo`, `notes`, `amount`, `edit` |
| `person.donations` | Пожертвования человека | `donation` | `date`, `batch`, `method`, `fund`, `notes`, `amount` |
| `campaigns.list` | Кампании | `campaign` | `name`, `fund`, `startDate`, `goal`, `pledged`, `given`, `progress`, `edit` |
| `tasks.list` | Задачи | `task` | `title`, `associatedWith`, `assignedTo`, `opened`, `status` |
| `plans.list` | Планы служения | `plan` | `name`, `serviceDate`, `serviceOrder`, `actions` |
| `registrations.list` | Регистрации на событие | `event` | `name`, `email`, `status`, `registeredDate`, `actions` |


### Значки {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## Проверка и тестирование

Проверяйте пакет перед публикацией (или перед передачей JSON, написанного ИИ, администратору). Исправьте каждую **ошибку** (публикация блокируется) и каждое **предупреждение**.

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
