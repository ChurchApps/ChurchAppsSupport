---
title: "自定义配置"
description: "编写 B1 Admin 配置包：一个 JSON 文件，为任意 ChurchApps 对象添加自定义字段，并把它们放到页面、表单和表格中。"
---

# 自定义配置

<YouTube id="F22CIuyo8zg" title="在 B1 中构建您自己的自定义配置" />

教会的自定义配置是**一个 JSON 文件**（称为"配置包"，即 pack）。在这一个文件中，你可以定义：

1. **自定义字段**：适用于任意 ChurchApps 对象（人员、家庭、小组、基金、奉献、募捐活动、活动等），定义在 `objects.<objectType>.fields` 下。
2. **这些字段出现的每一个位置**：记录页面上的徽章、详情和卡片，编辑表单中的输入框，内联表单和弹出对话框，表格列，以及打开链接或复制数值的按钮。

编写配置包不需要代码、不需要部署，也不需要更新应用。你可以在 **Settings → Customizations**（设置 → 自定义配置）中粘贴或上传 JSON（也可以加载入门配置包后再编辑）。B1Admin 会使用 `@churchapps/customizations` 对其进行验证，在所有错误修复之前不会发布，并会按精确的 JSON 路径报告每个错误。配置包保存在教会的数据库中，带有版本历史，并可一键回滚。

自定义配置部分取代了旧的 **Custom Fields**（自定义字段）部分，每个教会原有的人员字段都被移入名为 **Custom Person Fields**（自定义人员字段）（`legacy-person-fields`）的配置包中。同一部分还保存 **Titles**（职称）列表；两者详见[自定义字段](./custom-fields.md)。

> ### 核心规则：在 JSON 中定义的字段绝不会自动显示
>
> 在 `objects.<entity>.fields` 中声明字段只会为其创建存储空间。在你放置该字段之前，它不会显示在任何地方。请在你希望看到或编辑它的每个位置明确放置该字段：
>
> | 要... | 将字段放置在... |
> |---|---|
> | 在记录上显示 | 概览页面插槽，例如 `screens["person.overview"].slots["identity.badges"]`、`["fund.overview"].slots["overview.details"]`、`["group.overview"].slots["overview.sections"]` |
> | 随记录一起编辑 | 编辑页面插槽：`person.edit`、`person.create`、`group.edit`、`fund.edit`、`donation.edit`、`campaign.edit`、`task.edit` |
> | 直接在记录页面上编辑 | 卡片内的 `form` 区块、`inlineEdit` 区块，或包含表单的 `openModal` 操作 |
> | 在列表中显示 | `tables.<tableId>` 中的一列，例如 `people.directory`、`funds.list`、`groups.list` |
> | 在链接或按钮中使用 | `action`（`openUrl`、`copyToClipboard`、`navigate`）中的 `{custom.<key>}` 模板 |
>
> 声明了但从未放置的字段会被保存并保留，但不可见。这是有意为之：由你决定每个页面显示什么。

本指南自成一体：包括[规则](#rules)、三个可以直接复制的[完整示例](#example-1-background-checks)，以及每个页面、插槽、表格、区块、输入控件、操作、图标和函数的完整[参考](#top-level-manifest-customizationmanifest)。用于编辑器自动补全的 JSON Schema 发布在 `@churchapps/customizations/schema/customization.v1.schema.json`。

---

## 编写配置包

1. **选择 id 和名称。** `id` 是永久的 slug（例如 `grace-child-safety`）。`name` 是管理员看到的名称。
2. **声明你的字段**，位于 `objects.<objectType>.fields` 下。每个字段都有永久的 `key`（例如 `bg_check_status`）、`label` 和 `type`。
3. **放置每个字段。** 对于每个字段，决定它在哪里**编辑**（编辑页面插槽，或内联 `form`），以及在哪里**显示**（徽章、详情、卡片、表格列）。参见上方的表格。
4. **验证。** 将 JSON 粘贴到 **Settings → Customizations → Add Pack**（设置 → 自定义配置 → 添加配置包）中。错误和警告会在你输入时出现，并附带 JSON 路径。你也可以运行 `npx churchapps-customizations validate my-pack.json --strict`。
5. **发布**，然后打开一条记录进行检查。随时可以编辑并重新发布；每个版本都会保留，并且 **History**（历史记录）可一键回滚。如果某个配置包导致页面损坏，请在"设置 → 自定义配置"中开启 **Safe Mode**（安全模式），以在你的浏览器中暂停所有配置包。

请从下面的某个示例，或内置入门配置包（编辑器中的 **Load starter pack**（加载入门配置包））开始，而不是从空白文件开始。

### 使用 AI 助手

由于配置包遵循严格且有完整文档的架构，AI 助手可以为你编写或更新配置包。把本页提供给它（复制页面文本，或在助手可以浏览网页时提供其地址），并用通俗的语言描述你想要的效果，例如：*"根据本指南，编写一个 B1Admin 配置包：为人员添加 T 恤尺码字段，允许我们在人员编辑表单中编辑它，并在人员目录中将其显示为一列。"* 若要修改现有配置包，请在"设置 → 自定义配置"中使用 **Download .json**（下载 .json）下载文件，并同时把该文件提供给助手。

把它的回复粘贴到编辑器中。B1Admin 会像验证其他配置包一样验证它，因此如果助手出了错，你会看到需要修正的确切路径（或者你可以把错误信息贴回给助手）。如果它声明的某个字段没有显示在任何地方，请提醒它核心规则。

---

## 示例 1：背景调查 {#example-1-background-checks}

人员字段，用于记录背景调查的状态、日期和申请人 ID。人员记录上有一个状态徽章，一个用于在 Protect My Ministry 中打开调查记录的按钮，一个带有内联表单以更新数值的 **Child Safety**（儿童安全）卡片，以及人员目录中的 **BG Check**（背景调查）列。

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

各字段的位置：

| 字段 | 编辑位置 | 显示位置 |
|---|---|---|
| `bg_check_status` | Child Safety 卡片中的表单 | 身份徽章、过期提醒，以及 **BG Check** 列 |
| `bg_check_date` | Child Safety 卡片中的表单 | **BG Check Date**（背景调查日期）列（默认关闭；用户可在列选择器中开启） |
| `pmm_applicant_id` | Child Safety 卡片中的表单 | **View Background Check**（查看背景调查）按钮的链接 |

## 示例 2：基金总账科目代码 {#example-2-fund-gl-account-codes}

基金字段，用于总账（GL）科目代码、部门和限定用途标记。基金编辑表单中有输入框，基金页面上有详情网格和徽章，有一个 **Copy GL Code**（复制总账代码）按钮，基金列表中有三列。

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

## 示例 3：小组详情

小组字段，用于会议室、托儿服务和课程链接。小组编辑表单中有输入框，小组页面上有徽章，以及位于成员列表之前的 **Group Details**（小组详情）卡片，小组列表中有 **Room**（会议室）列。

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

### 内置入门配置包

`STARTER_PACKS` 内置了十二个完整的配置包。每个配置包都通过验证，没有任何错误或警告，并且放置了它声明的每一个字段。在编辑器中点击 **Load starter pack**（加载入门配置包）即可加载其中一个，以便阅读或改编：

| 配置包 id | 功能 |
|---|---|
| `background-checks` | 人员字段 `bg_check_status`、`bg_check_date` 和 `pmm_applicant_id`。添加状态徽章、有条件显示的 **View**（查看）和 **Order Background Check**（订购背景调查）按钮、700 天后的续期提醒、内联的 **Child Safety & Screening**（儿童安全与筛查）表单卡片，以及人员目录中的 **BG Check** 列。 |
| `accounting-gl-codes` | 基金字段 `gl_account_code`、`restricted_fund` 和 `department`。在基金编辑表单中添加输入框，在基金页面上添加徽章和详情，并在基金列表中添加列。 |
| `small-group-details` | 小组字段 `childcare_provided`、`curriculum_url` 和 `meeting_notes`。在小组编辑表单中添加输入框，在小组页面上添加徽章、复制链接按钮和详情卡片，并在小组列表中添加列。 |
| `pastoral-care` | 人员字段 `baptism_date`、`salvation_date`、`care_priority` 和 `pastoral_shepherd`。在人员编辑表单中添加输入框，添加关怀优先级徽章，并在人员页面上添加 **Pastoral Care**（牧养关怀）卡片。 |
| `kids-medical` | 人员字段 `allergies`、`medical_notes`、`emergency_contact_name`、`emergency_contact_relationship` 和 `emergency_contact_phone`。在人员编辑表单中添加输入框，添加 **Allergies**（过敏）徽章和提醒、**Call Emergency Contact**（致电紧急联系人）按钮和 **Medical & Emergency**（医疗与紧急情况）卡片，并在人员目录中添加过敏和紧急联系电话列。 |
| `guest-follow-up` | 人员字段 `first_visit_date`、`how_heard`、`invited_by`、`inviter_relationship`、`follow_up_status`、`last_contact_date` 和 `next_steps`。在添加人员和编辑表单中添加输入框，添加 **Follow Up**（跟进）菜单（致电、发邮件，以及 **Log Follow-Up**（记录跟进）对话框）、提醒提示、**Guest Follow-Up**（访客跟进）卡片，并在人员目录中添加首次到访和跟进列。 |
| `volunteer-onboarding` | 人员字段 `volunteer_skills`、`serving_frequency`、`unavailable_until`、`shirt_size`、`volunteer_orientation_date` 和 `volunteer_agreement_signed`。在人员编辑表单中添加输入框，添加入职进度卡片，添加带有快速编辑表单的 **Volunteer Profile**（志愿者资料）自定义视图，并在人员目录中添加技能和衬衫尺码列。 |
| `membership-leadership` | 人员字段 `membership_class_date`、`membership_date`、`joined_by`、`previous_church`、`membership_certificate_url`、`leadership_role`、`leadership_term_start` 和 `leadership_term_end`。将姓名前缀改名为 **Title**（职称），在人员编辑表单中添加输入框，添加角色徽章、任期即将结束的提醒、**Membership & Leadership**（会员与领导力）卡片，并在人员目录中添加入会时间和角色列。 |
| `giving-statements` | 人员字段 `statement_delivery`、`statement_email` 和 `statement_addressee`，以及奉献字段 `in_kind_item` 和 `receipt_requested`。在人员和奉献编辑表单中添加输入框，在人员的奉献页面上添加对账单偏好设置和捐户编号操作，并在人员目录、批次奉献和人员奉献表格中添加列。 |
| `batch-deposits` | 奉献批次字段 `counted_total`、`counted_by`、`verified_by`、`deposit_date`、`deposit_reference`、`ministry_group` 和 `reconciled`。添加 **Record Count & Deposit**（记录点算与存入）对话框，在批次页面上添加已点算、已录入和差额统计以及不符提醒，在批次列表中添加存款列，并在仪表板上添加排在 Giving 之后的 **Offering Counting Checklist**（奉献点算清单）卡片。 |
| `service-plan-production` | 计划字段 `sermon_title`、`sermon_series`、`speaker`、`stage_setup`、`livestream_url` 和 `production_notes`。添加徽章、**Production Details**（制作详情）对话框、服务计划上带内联编辑的 **Sermon**（讲道）卡片和 **Production Notes**（制作笔记）卡片，并在计划列表中添加讲道列。 |
| `task-event-tracking` | 任务字段 `task_priority`、`task_category`、`task_acknowledged`、`task_reference_url` 和 `estimated_hours`，以及活动字段 `setup_needs`、`expected_attendance`、`setup_lead`、`facility_terms_agreed`、`room_condition` 和 `room_condition_notes`。添加任务输入框、优先级徽章，以及任务列表中内联的 **Acknowledged**（已确认）开关和优先级列；在活动上添加 **Setup & Room Check**（布置与场地检查）对话框、布置详情、场地状况评级和预期出席人数统计。 |

---

## 规则 {#rules}

`validateCustomizationManifest` 会强制执行以下所有规则：

1. **数据，而非代码。** 任何地方都不允许 JavaScript、HTML 或 CSS。每个动态值都是沙箱化的**表达式**（`showIf`、`expr`），或是带有 `{expression}` 部分的**模板**。
   - 使用 **`==` 和 `!=`**。**`===` 和 `!==` 是语法错误。** `==` 是严格比较，但 `null` 与缺失值相等（当 `x` 从未设置时，`custom.x == null` 为真）。
   - **不支持方法调用。** 写 `lower(s)`，而不是 `s.toLowerCase()`；写 `map(list, x => x.id)`，而不是 `list.map(...)`。只存在[内置函数](#built-in-functions)。
2. **未知键在任何地方都是错误。** 验证器会建议最接近的有效键（`unknown field "colour". Did you mean "color"?`）。
3. **只能使用目录中的 id。** 页面 id、插槽名称、版块 id、表格 id、内置列 id、图标、组件/输入/操作类型以及函数，都必须来自[目录](#catalogs)。拼写错误会报错，而不是被静默忽略。
4. **先声明自定义字段，再放置它们。** 将每个字段放在 `objects.<objectType>.fields` 下，并以 `custom.<key>` 读取。已声明的字段在 B1 Admin 中被插槽、表单、表格列或操作使用之前**不会显示在任何地方**，因此要在每个字段被编辑和显示的位置都进行放置。（`memberApp` 是独立的：它会在 B1 应用中将人员字段放到会员自己的个人资料上。）未声明的 `custom.<key>` 是**警告**而非错误，因为其他配置包可能会声明它。
5. **字段键是永久的。** `key` 必须匹配 `/^[a-z][a-z0-9_]*$/`（例如 `bg_check_status`）。数值按键存储，因此重命名键会使现有数据成为孤立数据。请改为修改 `label`。
6. **只允许安全的 URL。** `openUrl` 操作以及 `link`/`image` 的 `url` 模板必须**以字面量开头**：`https://<host>`、`mailto:`、`tel:` 或应用内的 `/path`。`http://`、`javascript:`、`data:`、`vbscript:`、`file:` 和协议相对的 `//host` 都会被拒绝。主机名必须以字面量形式书写（不能是 `https://{custom.host}/`）。
7. **外部主机需加入允许列表。** 模板打开的每个 `https://` 主机都必须以纯主机名的形式列在 `allowedHosts` 中（例如 `"app.protectmyministry.com"`，不带协议、路径或通配符）。
8. **URL 中的每个 `{expression}` 都会自动进行 URL 编码。** 像 `a/b?c` 这样的值会变成 `a%2Fb%3Fc`，因此字段数据永远无法改变目标地址。不要在 URL 模板中对值使用 `urlEncode()`，否则会被编码两次。
9. **除表单中的输入外，每个区块都必须有 `type`。** 在表单区块的 `fields` 内，以及直接位于**编辑页面**插槽中的输入，可以写成 `{ "bind": "custom.key", "input": "select" }`。在其他任何地方，输入都必须位于 `{ "type": "form", "fields": [...] }` 内。切勿在编辑页面上放置表单区块，因为它本身已经是一个表单。
10. **选项。** `select` 和 `multiSelect` 字段需要 `choices`。`select`、`multiSelect` 和 `radio` 输入需要 `choices`，除非它们绑定的是已声明选项的选择字段。
11. **版块卡片需要 id。** 版块插槽（例如 `person.overview` 上的 `summary.sections`）中的卡片需要 `id`，`sections.order` 才能将其以 `"custom:<id>"` 的形式放置。
12. **权限**是来自 `KNOWN_PERMISSIONS` 的 `"<Api>.<ContentType>.<Action>"` 字符串，例如 `"MembershipApi.People.Edit"`。带有 `permissions` 的区块只对同时拥有所有这些权限的用户显示。未知权限是警告，因为没有用户会拥有它。`"MembershipApi.Domain.Admin"` 会在登录时展开为各项独立权限，且从不出现在用户的权限中，因此请使用你所需的具体权限。
13. **有效的 `id`。** 配置包的 `id` 必须匹配 `/^[a-z0-9][a-z0-9-]*$/`，并且 `engine` 必须为 `1`。

---

## 顶层清单（`CustomizationManifest`） {#top-level-manifest-customizationmanifest}

| 字段 | 必填 | 类型 | 描述 |
|---|---|---|---|
| `engine` | 是 | `1` | 引擎版本（`CUSTOMIZATION_ENGINE_VERSION`）。 |
| `id` | 是 | `string` | 配置包的 slug，`/^[a-z0-9][a-z0-9-]*$/`。在配置包的各个版本之间保持不变。 |
| `name` | 是 | `string` | 显示在"设置 → 自定义配置"中。 |
| `description` | 否 | `string` | 配置包的用途说明。 |
| `version` | 否 | `string` | 你自己的版本标签（例如 `"1.2.0"`）。B1Admin 也会为每个已发布版本编号。 |
| `allowedHosts` | 否 | `string[]` | `https://` URL 模板可以打开的纯主机名。 |
| `objects` | 否 | `{ [objectType]: { fields: CustomFieldDefinition[] } }` | 每种对象类型的自定义字段。 |
| `screens` | 否 | `{ [screenId]: ScreenCustomization }` | 每个页面的插槽区块、版块布局、字段覆盖和自定义视图。 |
| `tables` | 否 | `{ [tableId]: TableCustomization }` | 每个表格的列变更。 |
| `$schema` | 否 | `string` | 供编辑器使用的 JSON Schema URL。引擎会忽略它。 |

---

## 自定义字段（`objects`）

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

| 字段键 | 必填 | 描述 |
|---|---|---|
| `key` | 是 | 稳定的 slug，`/^[a-z][a-z0-9_]*$/`。在每种对象类型中必须唯一。 |
| `label` | 是 | 字段出现位置的默认标签。 |
| `type` | 是 | 下列字段类型之一。 |
| `choices` | `select` / `multiSelect` | 每个选项可以是 `"Text"`，也可以是 `{ "value": "Stored", "label"?: "Shown", "color"?: "<color>" }`。值必须唯一。 |
| `placeholder`、`helperText` | 否 | 输入提示。 |
| `defaultValue` | 否 | 新记录的初始值。它必须与类型匹配：布尔值、数字、选项值，或 `multiSelect` 的数组。 |
| `required` | 否 | 编辑页面上必须填写该字段。 |
| `validation` | 否 | `{ min?, max?, minLength?, maxLength?, pattern?, message? }`。`pattern` 是正则表达式源码（不含斜杠），最多 200 个字符。 |
| `permissions` | 否 | `{ view?, edit? }`。它们比对象的[默认权限](#objects-and-native-fields)更严格，并由 API 强制执行。 |
| `memberApp` | 否 | 仅限人员字段。`"view"` 会在 B1 应用中将该字段显示在会员自己的个人资料上；`"edit"` 还允许会员更改它（若教会设有目录审批小组，则需经该小组审批）。若未设置，则仅工作人员可以看到该字段。无论 `permissions` 如何设置，会员始终能看到自己的值。不允许用于 `personRef`、`groupRef`、`fundRef` 或 `file` 字段。参见[向会员显示字段](./custom-fields.md#showing-a-field-to-members)。 |
| `sort` | 否 | 在通用字段列表中的排序。 |

**字段类型：** `text`、`textarea`、`number`（整数）、`decimal`、`currency`、`boolean`、`date`（存储为 `YYYY-MM-DD`）、`dateTime`、`select`、`multiSelect`、`email`、`phone`、`url`、`rating`、`personRef` / `groupRef` / `fundRef`（存储记录 id），以及 `file`。

**旧版人员字段类型**会在迁移时映射为这些类型（`LEGACY_PERSON_FIELD_TYPE_MAP`）：`Textbox → text`、`Whole Number → number`、`Decimal → decimal`、`Date → date`、`Yes/No → boolean`、`Multiple Choice → select`。

**`validation.pattern`** 是 JavaScript 正则表达式源码（不含斜杠或标志，最多 200 个字符）。可能发生灾难性回溯的模式会被拒绝：即包含另一个重复运算符或 `|` 的重复分组，例如 `(a+)+`、`([a-z]+)*` 或 `(\w+\s?)+`。应改写为 `^\w+(\s\w+)*$`，而不是 `^(\w+\s?)+$`。

发布配置包会创建或更新其字段。字段只会出现在配置包放置它们的位置（参见[核心规则](#核心规则在-json-中定义的字段绝不会自动显示)）。从配置包中删除某个字段会将其归档，其存储的数值永远不会被删除。

---

## 页面（`screens`）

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

- **`slots`**：将插槽名称映射到区块数组。配置包未填充的插槽不会渲染任何内容。参见[页面、插槽和版块](#screens-slots-and-sections)了解每个插槽。
- **`sections`**：`order` 按显示顺序列出内置版块 id 和 `custom:<cardId>` id。未列出的版块保留其原生顺序，排在已列出版块之后。`hidden` 用于隐藏版块，`labels` 用于重命名版块。只有 `person.overview`、`group.overview` 和 `dashboard` 有版块；在其他页面上使用 `sections` 会报错。
- **`fieldOverrides`**（**仅编辑页面**，例如 `person.edit`）：以原生字段路径（`"person.membershipStatus"`）或 `"custom.<key>"` 为键。每个覆盖项为 `{ hidden?, required?, readOnly?, label?, placeholder?, helperText?, defaultValue?, showIf? }`。字段不能同时为隐藏和必填。概览页面没有可更改的原生表单，因此在那里使用 `fieldOverrides` 会报错。
- **`customViews`**：在 `?view=custom:<id>` 处打开的下钻页面，每个为 `{ id, label, icon?, permissions?, blocks }`。可在 `person.overview` 和 `group.overview` 上使用。

**编辑页面**（`person.edit`、`person.create`、`group.edit`、`fund.edit`、`donation.edit`、`campaign.edit`、`task.edit`）会将插槽中的输入放入原生表单中，因此它们会与表单一同保存。在概览页面上，请使用 `form` 区块、`inlineEdit` 区块或包含表单的 `openModal` 操作来收集数值。

---

## 区块

每个区块都接受以下**通用键**：

| 键 | 描述 |
|---|---|
| `id` | 字母、数字、`-` 和 `_`。在页面内必须唯一。被 `sections.order` 放置的卡片必须有此项。 |
| `showIf` | 表达式。仅当其为真值时区块才会渲染。 |
| `permissions` | `string[]`。用户必须同时拥有所有这些权限。 |
| `grid` | `{ xs?, sm?, md?, lg? }`，每个值为 1–12（MUI Grid 列数）。 |

### 显示组件

`{ "type": "<widget>", "bind": "<path>" }` 或 `{ "type": "<widget>", "expr": "<expression>" }`。`bind` 和 `expr` 必须二者之一。`link` 和 `image` 只能使用 `url`。

| 组件 | 显示内容 | 额外键 |
|---|---|---|
| `text` | 纯文本 | `variant`：`plain` \| `bold` \| `muted` \| `monospace`；`copyable` |
| `badge` | 彩色标签 | `colorMap`（值 → 颜色）、`defaultColor`、`variant`：`filled` \| `outlined` |
| `date` | 本地化日期 | |
| `relativeDate` | "3 天前" / "2 周后" | |
| `age` | 根据日期计算的年龄（年） | |
| `currency` | 金额 | |
| `number` | 格式化的数字 | |
| `percent` | 百分点：`42` 显示为 `42%`（而不是 0–1 的小数） | |
| `boolean` | 是 / 否 | `trueLabel`、`falseLabel` |
| `email` | `mailto:` 链接 | `copyable` |
| `phone` | `tel:` 链接 | `copyable` |
| `link` | 链接 | `url`（URL 模板）或绑定的 `url` 值；`target` |
| `tagList` | 数组或逗号分隔文本的标签 | `colorMap`、`defaultColor`、`variant` |
| `rating` | 星级 | `max` |
| `progress` | 进度条 | `max`（默认 100） |
| `image` | 图片 | `url` 或绑定的值。来自 `expr` 的图片地址只会从应用内的 `/path` 或 `allowedHosts` 中的 `https://` 主机加载。 |
| `markdown` | 渲染后的 Markdown（已净化） | |
| `entityLink` | 通过 id 链接到记录 | `entityType`（必填） |

每个组件还接受 `label`（显示为说明文字，或在 `keyValueGrid` 中作为键）和 `emptyText`（数值为空时显示）。`file` 字段会显示为指向已上传文件的链接（其默认组件为 `link`）。**绑定**到 `url` 自定义字段的 `link`（而非 `url` 模板）会打开该字段中保存的任何 `https://` 地址。主机允许列表仅适用于在清单中编写的 URL 模板，B1Admin 在运行时仍会拒绝非 https 的值。

**颜色：** `default`、`primary`、`secondary`、`success`、`warning`、`error`、`info`。

### 布局区块

| 类型 | 键 | 说明 |
|---|---|---|
| `card` | `title`?、`subtitle`?（模板）、`icon`?、`children` | 带标题的卡片。在版块插槽中，需要为其指定 `id`。 |
| `grid` | `spacing`?、`children` | 子项使用各自的 `grid` 跨度。 |
| `stack` | `direction`?（`row` \| `column`）、`spacing`?、`children` | |
| `keyValueGrid` | `columns`?（1–4）、`items` | `items` 包含显示组件。每个项目的 `label` 即为键。 |
| `stat` | `label`、`bind` \| `expr`、`display`?、`icon`?、`color`?、`helperText`? | KPI 磁贴。 |
| `alert` | `severity`（`success` \| `info` \| `warning` \| `error`）、`title`?、`text` | `title` 和 `text` 为模板。 |
| `divider` | `label`? | |

### 交互区块

| 类型 | 键 | 说明 |
|---|---|---|
| `action` | 参见[操作](#actions-links--buttons)。 | 按钮或链接。 |
| `actionGroup` | `label`?、`variant`?（`buttons` \| `menu`）、`icon`?、`actions` | 一排按钮或一个菜单。 |
| `form` | `title`?、`submitLabel`?、`fields` | 内联表单，用于保存当前记录的绑定数值。`fields` 只能包含输入。 |
| `inlineEdit` | `bind`、`input`?、`label`?、`display`?、`choices`?、`validation`?、`colorMap`?、`defaultColor`?、`emptyText`? | 显示一个数值，并带有一个铅笔按钮，用于就地编辑。 |

### 输入控件

`{ "bind": "custom.key", "input": "<input>" }`，位于 `form.fields` 或编辑页面插槽内。若要使用显式的输入区块，请写 `{ "type": "input", ... }`。

| 键 | 描述 |
|---|---|
| `input` | 下列输入类型之一。当 `bind` 指向配置包中声明的字段或原生字段时可以省略：此时会根据字段类型取默认值（`boolean` → `switch`、`select` → `select`、`date` → `date`、`personRef` → `personLookup`，……参见 `DEFAULT_INPUT_FOR_FIELD_TYPE`）。对于 `heading`、`divider`、`infoText` 以及未声明的字段则必填。 |
| `bind` | 输入所编辑的数值路径：`custom.<key>` 或可编辑的原生字段，例如 `person.contactInfo.email`。`heading`、`divider` 或 `infoText` 不使用此项。只读原生字段不能绑定。 |
| `label`、`placeholder`、`helperText`、`choices`、`validation`、`required`、`defaultValue` | 默认使用所绑定字段的定义。 |
| `readOnly`、`showIf`、`permissions`、`grid` | |
| `text` | `heading` 和 `infoText` 的模板，或 `consentCheckbox` 的完整同意文字（与其简短的 `label` 分开）。 |
| `min`、`max`、`step` | 用于 `number`、`slider` 和 `rating`。 |

**输入类型：** `text`、`textarea`、`number`、`decimal`、`currency`、`email`、`phone`、`url`、`markdown`、`select`、`multiSelect`、`radio`、`checkbox`、`switch`、`yesNo`、`consentCheckbox`、`date`、`dateTime`、`rating`、`slider`、`color`、`file`、`campusSelect`、`personLookup`、`groupLookup`、`fundLookup`，以及仅用于布局的 `heading`、`divider` 和 `infoText`。

与字段类型不匹配的输入是警告，例如将 `date` 输入绑定到 `boolean` 字段。布尔值可使用 `switch`、`checkbox`、`yesNo`、`consentCheckbox`、`select` 或 `radio`。`personRef` 字段使用 `personLookup`，`groupRef` 使用 `groupLookup`，`fundRef` 使用 `fundLookup`。

---

## 操作（链接与按钮） {#actions-links--buttons}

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

| `action` | 必需的键 | 行为 |
|---|---|---|
| `openUrl` | `url` | 填充 URL 模板（每个 `{expr}` 都会进行 URL 编码），用 `isSafeActionUrl` 检查，然后打开。`target` 为 `_blank`（以 `rel="noopener noreferrer"` 打开）或 `_self`。 |
| `navigate` | `to` | 在应用内导航到以单个 `/` 开头的路径模板，例如 `"/people/{person.id}?view=custom:safety"`。 |
| `copyToClipboard` | `text` | 复制填充后的模板，并显示确认信息。 |
| `openModal` | `modal: { title, maxWidth?, blocks }` | 打开一个包含任意区块的对话框，其中可以包含 `form`。 |
| `startWorkflow` | `workflowId` | 将当前人员加入工作流。仅适用于人员页面和表格。 |
| `triggerWebhook` | `webhookKey` | 将包含当前记录的 `customization.action` 事件发送到 id 或名称为 `webhookKey` 的 Webhook（**Settings → Developer → Webhooks**（设置 → 开发者 → Webhooks））。它通过服务器运行，因此不会有任何密钥进入浏览器。它需要一条记录，因此不允许用于 `dashboard`。 |

其他键：`variant`（`contained` \| `outlined` \| `text` \| `link` \| `icon`；`icon` 需要 `icon`）、`color`（`primary` \| `secondary` \| `success` \| `warning` \| `error` \| `info` \| `inherit`）、`icon`（来自[图标](#icons)）、以及 `confirm`（`{ title, message, confirmLabel? }`，其中 `message` 为模板）。属于其他操作类型的键会报错，例如在 `openUrl` 上使用 `to`。

**URL 规则：**

| URL 开头 | 是否允许？ |
|---|---|
| `https://<literal host>` | 是，前提是该主机在 `allowedHosts` 中 |
| `mailto:`、`tel:` | 是 |
| `/path`（应用内） | 是 |
| `{expression}`（没有字面量前缀） | 否。无法检查目标地址。 |
| `https://{expression}` | 否。主机必须是字面量。 |
| `http://`、`//host`、`javascript:`、`data:`、`vbscript:`、`file:`、其他任何情况 | 否 |
| 包含 `\` 的任何内容（例如 `/\evil.com`、`/foo\bar`） | 否。浏览器会把 `\` 当作 `/`。 |
| `https://user:pass@host` | 否 |

---

## 表格（`tables`）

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

- **`mode: "patch"`**（默认值）保留内置列。列出**内置列 id** 可覆盖其 `label`、`display`、`width`、`align`、`sortable` 或 `hidden`，或移动它。列出**新 id** 并附带 `bind` 或 `expr` 即可添加一列。新列会添加在末尾的系统列（`edit`、`actions`、`deleteOption`）之前，除非 `before`/`after` 另有指定。变更按列表顺序执行，并且可以引用列表中后面添加的列。
- **`mode: "replace"`** 精确显示所列出的列，并按所列顺序排列。列出的内置 id 保持其原生渲染方式。`before` 和 `after` 会被忽略。
- **列键：** `id`、`label`、`bind` | `expr`、`display`（任何显示组件；默认为所绑定字段的组件，因此绑定的 `select` 为 `badge`，绑定的 `boolean` 为 `boolean`）、`colorMap` / `defaultColor`（用于 `badge` / `tagList`）、`url` + `target`（用于 `link`）、`trueLabel` / `falseLabel`（用于 `boolean`）、`max`（用于 `rating` / `progress`）、`entityType`（用于 `entityLink`）、`width`（像素或 CSS 长度，例如 `"120px"` 或 `"15%"`）、`align`（`left` \| `center` \| `right`）、`sortable`、`hidden`（完全移除）、`defaultVisible`（`false` 表示在列选择器中提供但默认关闭）、`before` / `after`、`permissions`，以及 `exportable`（包含在 CSV 导出中；默认为 true）。
- **行范围：** `row`（以及对象名称，例如 `person`，二者指向同一条记录）、`custom`（该行的自定义数值）、`user` 和 `church`。
- 用户仍可自行显示和隐藏列。**Reset to church default**（恢复为教会默认设置）会将其恢复为配置包中的布局。

---

## 表达式与模板

### 作用域中的名称

| 位置 | 名称 |
|---|---|
| 带有记录的页面（例如 `person.overview`） | `<objectType>`（例如 `person`）、`custom`、`user`、`church` |
| `dashboard` | `user`、`church` |
| 表格（列、`rowActions`） | `row`、`<objectType>`、`custom`、`user`、`church` |

`user` 是已登录的用户（`user.id`、`user.firstName`、`user.lastName`、`user.email`、`user.personId`）。`church` 是当前教会（`church.id`、`church.name`、`church.subDomain`）。读取未知名称会报错。读取未知的原生路径（例如 `person.contactInfo.emial`）会产生警告。

### 语法

- 字面量：`'text'`、`"text"`、`12`、`1.5`、`true`、`false`、`null`、数组 `[a, ...b]` 以及对象 `{ a: 1, ...c }`。
- 路径：`person.name.first`、`custom.bg_check_status`、`row['id']`、`items[0]`。
- 运算符：`!`、一元 `-`、`*`、`/`、`%`、`+`（对数字做加法，否则拼接文本）、`-`、`<`、`>`、`<=`、`>=`、`==`、`!=`、`&&`、`||`、`??`、`? :`，以及括号。当任一侧为空（`null`、缺失、`''`）时，`<`、`>`、`<=` 和 `>=` 的结果为 `false`，因此对于没有出生日期的人，`age(person.birthDate) < 18` 为 false。
- Lambda：`x => x.id` 和 `(x, i) => i`。它们只能作为 `map`、`filter` 和 `find` 的参数使用。
- 不允许：`===`、`!==`、`=`、方法调用、`__proto__`、`prototype` 和 `constructor`。表达式的嵌套层级限制为 200 层，长度限制为 2,000 个字符。
- 每次求值都有预算：10,000 步、运行时 200 层嵌套（包括通过 lambda 的递归）、50,000 个字符的生成文本，以及 5,000 项的列表。超出预算的表达式会失败，此时会隐藏 `showIf` 区块，而不是让页面卡死。

### 模板

文本属性可通过花括号嵌入表达式，例如 `"Last cleared on {formatDate(custom.bg_check_date)}."`。这些属性都是模板：alert 的 `title` 和 `text`、card 的 `title` 和 `subtitle`、stat 的 `helperText`、`heading` / `infoText` / `copyToClipboard` 的 `text`、modal 的 `title`、confirm 的 `message`、`url` 和 `to`。缺失的值会渲染为空文本。在 `url` 和 `to` 中，每个值都会进行 URL 编码。

### 内置函数 {#built-in-functions}

| 函数 | 描述 |
|---|---|
| `daysSince(date)` | 从 `date` 到今天的整天数（如果为空则为 `null`）。 |
| `daysUntil(date)` | 从今天到 `date` 的整天数。 |
| `age(date)` | 自 `date` 起的整年数，例如 `age(person.birthDate)`。如果为空、无效或在未来，则为 `null`。 |
| `yearsSince(date)` | 自 `date` 起经过的整年数，例如 `yearsSince(custom.baptism_date)`。如果为空则为 `null`；对于未来日期为负数。 |
| `today()` | 今天的本地日期，格式为 `'YYYY-MM-DD'`。 |
| `formatDate(date, format?)` | `short`（默认）、`long`、`iso`、`monthDay`、`monthYear` 或 `dateTime`。`YYYY-MM-DD` 值（以及 API 的 UTC 午夜格式 `YYYY-MM-DDT00:00:00.000Z`）都会被视为本地日期，因此永远不会偏移一天。 |
| `formatCurrency(amount, code?)` | 例如 `$1,234.50`（默认 `USD`）。 |
| `formatNumber(n, decimals?)` | 例如 `1,234`。 |
| `lower(s)`、`upper(s)`、`trim(s)` | 文本大小写和空白处理。 |
| `concat(a, b, ...)` | 拼接的文本。如果第一个参数是数组，则返回一个合并后的数组。 |
| `coalesce(a, b, ...)` | 第一个既不是 `null`、缺失，也不是 `''` 的值。 |
| `includes(listOrText, value)` | 成员或子串判断。 |
| `len(v)` | 列表或文本的长度，或对象的键数。列表函数也接受 JSON 编码的列表，例如原始 multiSelect 值 `'["a","b"]'`。 |
| `map(list, x => ...)`、`filter(list, x => ...)`、`find(list, x => ...)` | 列表辅助函数。没有匹配项时 `find` 返回 `null`。 |
| `join(list, sep?)`、`split(text, sep?)` | 默认分隔符：`join` 为 `', '`，`split` 为 `','`（各部分会被去除首尾空白）。 |
| `replace(text, search, replacement)` | 替换所有出现的内容。是纯文本，而非正则表达式。 |
| `startsWith(text, prefix)`、`endsWith(text, suffix)` | |
| `abs(n)`、`round(n, decimals?)`、`min(...)`、`max(...)` | `min` 和 `max` 也接受列表。 |
| `toNumber(v)`、`toString(v)` | 如果值不是数字，`toNumber` 返回 `null`。`toString` 将 `null` 转为 `''`。 |
| `urlEncode(v)` | `encodeURIComponent`。在 URL 模板中不需要。 |
| `isEmpty(v)`、`isNotEmpty(v)` | 空值指 `null`、缺失、空白文本、`[]` 或 `{}`。 |

### 常用模式

```text
isNotEmpty(custom.pmm_applicant_id)
custom.bg_check_status == 'Cleared' && daysSince(custom.bg_check_date) > 700
includes(['High', 'Urgent'], custom.care_priority)
coalesce(person.name.nick, person.name.first) + ' ' + person.name.last
custom.restricted_fund ? 'Restricted' : 'Unrestricted'
```

---

## 组合配置包

一个教会可以启用多个配置包，例如 *Background Checks*（背景调查）、*Accounting GL Codes*（会计总账代码）以及某个教会专用的覆盖配置包。`mergeCustomizationManifests` 会按其保存顺序合并它们，发生冲突时，较晚的配置包优先：

- `allowedHosts` 会被合并（取并集）。
- **字段**按 `key` 合并，较晚的定义替换较早的定义。
- **插槽**会被拼接：每个配置包的区块都会被追加。
- **`sections`**：较晚的 `order` 替换较早的；`hidden` 列表会合并；`labels` 会合并。
- **`fieldOverrides`** 按属性逐一合并。
- **`customViews`** 按 `id` 合并。
- `patch` 模式下的**表格**会逐列组合，因此较晚的配置包可以隐藏或移动较早的配置包添加的列。较晚的 `replace` 表格会丢弃较早的列。`defaultSort` 取最后给出的值。`rowActions` 会累积，并按 `id` 替换。

---

## 目录 {#catalogs}

### 对象与原生字段 {#objects-and-native-fields}

| 对象类型 | 标签 | 默认查看/编辑权限 | 原生字段（`*` = 只读） |
|---|---|---|---|
| `person` | 人员 | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `person.id`*, `person.name.display`*, `person.name.first`, `person.name.middle`, `person.name.last`, `person.name.nick`, `person.name.prefix`, `person.name.suffix`, `person.contactInfo.email`, `person.contactInfo.workEmail`, `person.contactInfo.mobilePhone`, `person.contactInfo.homePhone`, `person.contactInfo.workPhone`, `person.contactInfo.address1`, `person.contactInfo.address2`, `person.contactInfo.city`, `person.contactInfo.state`, `person.contactInfo.zip`, `person.membershipStatus`, `person.gender`, `person.birthDate`, `person.maritalStatus`, `person.anniversary`, `person.photo`*, `person.householdId`*, `person.householdRole`, `person.campusId`, `person.school`, `person.grade`, `person.graduationDate`, `person.employer`, `person.nametagNotes`, `person.donorNumber`, `person.inactiveReason`, `person.inactiveDate`, `person.optedOut`, `person.child`*, `person.dateAdded`*, `person.userId`* |
| `household` | 家庭 | `MembershipApi.People.View` / `MembershipApi.People.Edit` | `household.id`*, `household.name` |
| `group` | 小组 | `MembershipApi.People.View` / `MembershipApi.Groups.Edit` | `group.id`*, `group.name`, `group.categoryName`, `group.memberCount`*, `group.about`, `group.photoUrl`, `group.tags`, `group.meetingTime`, `group.meetingLocation`, `group.campusId`, `group.joinPolicy`, `group.trackAttendance`, `group.parentPickup`, `group.printNametag`, `group.capacity`, `group.minGrade`, `group.maxGrade`, `group.archived`*, `group.confidential`, `group.slug` |
| `groupMember` | 小组成员 | `MembershipApi.Group Members.View` / `MembershipApi.Group Members.Edit` | `groupMember.id`*, `groupMember.personId`*, `groupMember.groupId`*, `groupMember.leader`, `groupMember.joinDate`, `groupMember.person.name.display`*, `groupMember.person.contactInfo.email`*, `groupMember.person.contactInfo.mobilePhone`* |
| `fund` | 基金 | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `fund.id`*, `fund.name`, `fund.description`, `fund.taxDeductible`, `fund.visible` |
| `donation` | 奉献 | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donation.id`*, `donation.batchId`*, `donation.personId`, `donation.donationDate`, `donation.amount`, `donation.currency`, `donation.method`, `donation.methodDetails`, `donation.notes`, `donation.memo`, `donation.status`*, `donation.person.name.display`* |
| `donationBatch` | 奉献批次 | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `donationBatch.id`*, `donationBatch.name`, `donationBatch.batchDate`, `donationBatch.status`, `donationBatch.closedDate`*, `donationBatch.donationCount`*, `donationBatch.totalAmount`* |
| `campaign` | 募捐活动 | `GivingApi.Donations.View` / `GivingApi.Donations.Edit` | `campaign.id`*, `campaign.fundId`, `campaign.name`, `campaign.description`, `campaign.goalAmount`, `campaign.startDate`, `campaign.endDate`, `campaign.showPublic`, `campaign.allowSelfPledge` |
| `event` | 活动 | `ContentApi.Content.Edit` / `ContentApi.Content.Edit` | `event.id`*, `event.groupId`*, `event.title`, `event.description`, `event.start`, `event.end`, `event.allDay`, `event.visibility`, `event.registrationEnabled`, `event.capacity`, `event.waitlistEnabled`, `event.registrationOpenDate`, `event.registrationCloseDate`, `event.tags`, `event.photoUrl` |
| `plan` | 服务计划 | `MembershipApi.Plans.Edit` / `MembershipApi.Plans.Edit` | `plan.id`*, `plan.name`, `plan.ministryId`*, `plan.campusId`, `plan.serviceDate`, `plan.notes`, `plan.signupDeadlineHours`, `plan.showVolunteerNames` |
| `task` | 任务 | `DoingApi.Tasks.View` / `DoingApi.Tasks.Edit` | `task.id`*, `task.taskNumber`*, `task.taskType`*, `task.title`, `task.status`, `task.dateCreated`*, `task.dateClosed`*, `task.dueDate`, `task.associatedWithType`*, `task.associatedWithId`*, `task.associatedWithLabel`*, `task.assignedToType`*, `task.assignedToId`*, `task.assignedToLabel`*, `task.createdByLabel`* |
| `song` | 歌曲 | `MembershipApi.Plans.Edit` / `ContentApi.Content.Edit` | `song.id`*, `song.title`, `song.artist`, `song.album`, `song.language`, `song.releaseDate`, `song.seconds`, `song.thumbnail` |
| `campus` | 校区 | `MembershipApi.People.View` / `MembershipApi.Settings.Edit` | `campus.id`*, `campus.name`, `campus.address1`, `campus.address2`, `campus.city`, `campus.state`, `campus.zip`, `campus.timezone`, `campus.website` |

### 页面、插槽和版块 {#screens-slots-and-sections}

| 页面 id | 页面 | 记录 | 编辑页面 | 插槽 | 内置版块 |
|---|---|---|---|---|---|
| `person.overview` | 人员记录 | `person` | 否 | `identity.header` — 身份卡片中人员姓名下方<br />`identity.badges` — 身份卡片中会员状态旁的标签<br />`identity.details` — 身份卡片联系方式详情中的额外行<br />`identity.actions` — 身份卡片底部的按钮<br />`summary.top` — 摘要卡片上方（提醒、横幅）<br />`summary.sections`（版块插槽）— 摘要版块中的卡片；为每张卡片指定 id，以便用 `custom:<id>` 排序<br />`summary.bottom` — 摘要卡片下方 | `attendance`、`giving`、`groups`、`notes`、`deliveryProblems`、`documents`、`forms`、`requests`、`tasks`<br />支持 `customViews` |
| `person.edit` | 编辑人员 | `person` | 是 | `before.name` — 姓名字段上方的输入<br />`after.contact` — 联系方式字段之后的输入<br />`after.demographics` — 会员状态、出生日期、性别及其他人口统计信息之后的输入<br />`custom.sections` — 表单末尾的额外输入卡片<br />`actions` — 位于保存/取消旁边的按钮 | — |
| `person.create` | 添加人员 | `person` | 是 | `fields.extra` — 内置姓名和邮箱字段之后的输入 | — |
| `person.giving` | 人员奉献 | `person` | 否 | `header.actions` — 奉献标题栏中的按钮<br />`summary.top` — 奉献列表上方<br />`summary.bottom` — 奉献列表下方 | — |
| `group.overview` | 小组记录 | `group` | 否 | `header.badges` — 记录标题旁的标签<br />`header.actions` — 记录标题栏中的按钮<br />`overview.top` — 小组概览上方<br />`overview.sections`（版块插槽）— 概览版块中的卡片；为每张卡片指定 id，以便用 `custom:<id>` 排序<br />`overview.bottom` — 小组概览下方 | `members`、`sessions`、`calendar`、`health`、`notes`<br />支持 `customViews` |
| `group.edit` | 编辑小组 | `group` | 是 | `fields.extra` — 内置小组字段之后的输入<br />`custom.sections` — 表单末尾的额外输入卡片 | — |
| `fund.overview` | 基金记录 | `fund` | 否 | `header.badges` — 记录标题旁的标签<br />`header.actions` — 记录标题栏中的按钮<br />`overview.top` — 基金奉献上方<br />`overview.details` — 基金名称下方的键值详情<br />`overview.bottom` — 基金奉献下方 | — |
| `fund.edit` | 编辑基金 | `fund` | 是 | `fields.extra` — 内置基金字段之后的输入 | — |
| `donationBatch.overview` | 奉献批次 | `donationBatch` | 否 | `header.actions` — 批次标题栏中的按钮<br />`summary.top` — 批次奉献上方<br />`summary.bottom` — 批次奉献下方 | — |
| `donation.edit` | 编辑奉献 | `donation` | 是 | `fields.extra` — 内置奉献字段之后的输入 | — |
| `campaign.overview` | 募捐活动记录 | `campaign` | 否 | `header.badges` — 记录标题旁的标签<br />`header.actions` — 记录标题栏中的按钮<br />`overview.top` — 认捐进度上方<br />`overview.bottom` — 认捐进度下方 | — |
| `campaign.edit` | 编辑募捐活动 | `campaign` | 是 | `fields.extra` — 内置募捐活动字段之后的输入 | — |
| `plan.overview` | 服务计划 | `plan` | 否 | `header.badges` — 记录标题旁的标签<br />`header.actions` — 记录标题栏中的按钮<br />`overview.top` — 计划的项目和团队上方<br />`overview.bottom` — 计划的项目和团队下方 | — |
| `task.overview` | 任务 | `task` | 否 | `header.badges` — 记录标题旁的标签<br />`header.actions` — 记录标题栏中的按钮<br />`details.extra` — 任务详情中的额外行<br />`overview.bottom` — 任务对话下方 | — |
| `task.edit` | 编辑任务 | `task` | 是 | `fields.extra` — 内置任务字段之后的输入 | — |
| `dashboard` | 仪表板 | — | 否 | `top` — 仪表板卡片上方<br />`sections`（版块插槽）— 仪表板卡片中的版块；为每张卡片指定 id，以便用 `custom:<id>` 排序<br />`bottom` — 仪表板卡片下方 | `plans`、`tasks`、`groups` |
| `event.overview` | 活动 | `event` | 否 | `header.actions` — 活动标题栏中的按钮<br />`details.extra` — 活动详情中的额外行<br />`overview.bottom` — 活动详情下方 | — |
| `registrations.overview` | 活动报名 | `event` | 否 | `header.actions` — 报名标题栏中的按钮<br />`summary.top` — 报名列表上方<br />`summary.bottom` — 报名列表下方 | — |

只有带有内置版块（或版块插槽）的页面才接受 `sections`；在其他页面上使用会报错，而不是被静默忽略。

### 表格 {#tables}

| 表格 id | 表格 | 行 | 内置列 id |
|---|---|---|---|
| `people.directory` | 人员目录 | `person` | `photo`、`displayName`、`lastName`、`firstName`、`middleName`、`address`、`city`、`state`、`zip`、`email`、`phone`、`birthDate`、`birthDay`、`age`、`gender`、`grade`、`school`、`membershipStatus`、`donorNumber`、`campus`、`maritalStatus`、`anniversary`、`nametagNotes`、`dateAdded`、`deleteOption` |
| `groups.list` | 小组列表 | `group` | `name`、`memberCount`、`actions` |
| `group.members` | 小组成员 | `groupMember` | `photo`、`name`、`leader`、`email`、`phone`、`actions` |
| `funds.list` | 基金列表 | `fund` | `name`、`taxDeductible`、`edit` |
| `fund.donations` | 基金奉献 | `donation` | `date`、`donor`、`batch`、`amount` |
| `donations.batches` | 奉献批次列表 | `donationBatch` | `name`、`batchDate`、`donationCount`、`totalAmount`、`status`、`edit` |
| `donations.batchItems` | 批次奉献 | `donation` | `donor`、`date`、`method`、`memo`、`notes`、`amount`、`edit` |
| `person.donations` | 人员奉献 | `donation` | `date`、`batch`、`method`、`fund`、`notes`、`amount` |
| `campaigns.list` | 募捐活动列表 | `campaign` | `name`、`fund`、`startDate`、`goal`、`pledged`、`given`、`progress`、`edit` |
| `tasks.list` | 任务列表 | `task` | `title`、`associatedWith`、`assignedTo`、`opened`、`status` |
| `plans.list` | 服务计划列表 | `plan` | `name`、`serviceDate`、`serviceOrder`、`actions` |
| `registrations.list` | 活动报名列表 | `event` | `name`、`email`、`status`、`registeredDate`、`actions` |


### 图标 {#icons}

`Add`, `Assignment`, `AttachMoney`, `AutoAwesome`, `Badge`, `Block`, `Bolt`, `Bookmark`, `Cake`, `CalendarMonth`, `Call`, `Campaign`, `CheckCircle`, `ChildCare`, `Church`, `Close`, `Cloud`, `ContentCopy`, `CreditCard`, `Delete`, `Description`, `Download`, `Edit`, `Email`, `Error`, `Event`, `Favorite`, `Flag`, `Folder`, `Group`, `Groups`, `Handshake`, `Help`, `History`, `Home`, `Info`, `Label`, `Launch`, `Link`, `LocalHospital`, `LocationOn`, `Lock`, `MenuBook`, `Message`, `MusicNote`, `Notes`, `Notifications`, `OpenInNew`, `People`, `Person`, `Phone`, `Print`, `Receipt`, `Schedule`, `School`, `Search`, `Security`, `Send`, `Settings`, `Share`, `Shield`, `Star`, `Sync`, `Task`, `ThumbUp`, `Upload`, `VerifiedUser`, `Visibility`, `VolunteerActivism`, `Warning`, `Webhook`, `Work`

---

## 验证与测试

在发布之前（或在把 AI 编写的 JSON 交给管理员之前）进行验证。修复每一个**错误**（错误会阻止发布）以及每一个**警告**。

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
