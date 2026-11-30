---
title: "自定义人员字段"
description: "B1 自定义人员字段的 API 参考：定义字段、读写每位人员的数值，并据此筛选人员和已保存的列表。"
---

# 自定义人员字段

<div class="article-intro">

教会可以在 B1 Admin 中为人员记录添加自己的字段，例如背景调查到期日期、T 恤尺码或班级状态（参见[自定义字段](../../b1-admin/settings/custom-fields.md)）。API 将其作为两类资源提供：**字段**是定义（名称和类型），**字段值**是某位人员为某个字段保存的内容。无论字段是什么类型，每个值都以字符串形式保存。

</div>

:::info
自 2026 年 11 月起，教会可以在 B1 Admin 中使用[自定义配置包](../../b1-admin/settings/customizations.md)定义自定义字段，并且字段除人员外，还可以属于小组、基金、奉献及其他记录。本页的人员资源仍然可用：它们读写的是相同的人员字段。对于其他对象类型，以及配置包自身的字段，请使用[自定义字段与自定义字段值端点](./endpoints/membership.md#custom-fields)。配置包所拥有的字段只能通过配置包修改，因此在此处更改或删除它们需要 **Edit Church Settings**（编辑教会设置）权限，而删除则会将其归档。
:::

<div class="prereqs">
<h4>开始之前</h4>

- 每次请求都需在 `Authorization: Bearer` 标头中发送 JWT 或 [API 密钥](./api-keys.md)
- 读取字段和数值需要 `People.View` 权限
- 创建、修改或删除字段以及写入数值需要 `People.Edit` 权限

</div>

## 权限与范围 {#permissions-and-scopes}

这两类资源都位于 Membership 模块中，检查的是与人员记录其他部分相同的人员权限。

| 操作 | 权限 | API 密钥或 OAuth 令牌上的范围 |
|---|---|---|
| 列出字段、读取数值 | `People.View` | `people:read`（同样包含在 `people:write` 中） |
| 创建、更新或删除字段；设置或清除数值 | `People.Edit` | `people:write` |

[范围](./api-keys.md#scopes)只会限定凭据的权限。持有该密钥或令牌的人员本身也必须拥有相应权限。

没有相应权限的请求会返回 **401** 以及空的 JSON 对象（`{}`）。所有操作都仅限于该凭据所属的教会。请求正文中发送的 `churchId` 会被忽略。

## 字段 {#fields}

| 方法和路径 | 用途 |
|---|---|
| `GET /membership/personfields` | 列出教会的字段，按 `sort` 排序，再按 `name` 排序 |
| `POST /membership/personfields` | 创建（不带 `id`）或更新（带 `id`）一个或多个字段。请求正文为数组 |
| `DELETE /membership/personfields/:id` | 删除一个字段及为其保存的所有数值 |

字段包含以下属性：

| 属性 | 类型 | 说明 |
|---|---|---|
| `id` | string | 字段创建时由 API 分配。更新字段时需发送该值 |
| `churchId` | string | 始终由凭据决定 |
| `name` | string | 工作人员在 B1 Admin 中看到的标签。最多 100 个字符 |
| `fieldType` | string | 六种[字段类型](#field-types)之一 |
| `choices` | string | 仅适用于 `Multiple Choice`。一个 JSON **字符串**，内容为 `{ "value": "...", "text": "..." }` 对象组成的数组。若字段没有选项，则响应中不包含此项 |
| `sort` | number | 可选的整数，用于排列列表顺序 |

创建两个字段：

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

响应为已保存的字段，顺序与发送时一致，每个字段都带有其 `id`：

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

保存字段时需要注意：

- **不做任何校验。** API 会按发送的内容原样保存 `name`、`fieldType` 和 `choices`。它不会检查 `fieldType` 是否为六种类型之一，也不会检查 `choices` 是否为有效的 JSON，因此在提交前请自行核对。
- **更新时发送完整字段。** 尤其是，更新时省略 `choices` 会将其清空。
- **更改 `fieldType` 不会转换已保存的数值。** 已有的数值会保留其原有字符串。

`DELETE /membership/personfields/:id` 会先删除该字段的数值，再删除字段本身，并返回 `{}`。此操作无法撤销。

## 字段类型 {#field-types}

`fieldType` 是 B1 Admin 在创建字段时提供的名称之一。API 不会检查数值是否符合其字段的类型。下表列出的格式是 B1 Admin 写入的格式，也是其个人资料、搜索和列表页面所期望的格式，因此请采用相同的格式。

| `fieldType` | 保存的 `value` | 示例 |
|---|---|---|
| `Textbox` | 按输入原样保存的文本 | `"Blue"` |
| `Whole Number` | 以字符串形式保存的数字 | `"3"` |
| `Decimal` | 以字符串形式保存的数字 | `"12.5"` |
| `Date` | 格式为 `YYYY-MM-DD` 的日期 | `"2027-03-31"` |
| `Yes/No` | `True` 或 `False`，首字母大写 | `"True"` |
| `Multiple Choice` | 所选选项的 `value`，而非其 `text` | `"M"` |

- B1 Admin 会将 `Yes/No` 的 `True` 显示为 Yes，`False` 显示为 No，其他字符串则不显示任何内容。
- 对于 `Multiple Choice` 数值，B1 Admin 会显示与其匹配选项的 `text`；若没有匹配的选项，则显示原始值。
- 一个数值最多可容纳 4,000 个字符。

## 字段数值 {#field-values}

| 方法和路径 | 用途 |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | 某位人员保存的所有数值 |
| `GET /membership/personfieldvalues/field/:fieldId` | 所有拥有该字段数值的人员的此字段数值 |
| `POST /membership/personfieldvalues` | 设置或清除数值。请求正文为 `{ personId, fieldId, value }` 数组 |

数值包含 `id`、`churchId`、`personId`、`fieldId` 和 `value`。每位人员对每个字段最多只有一个数值；从未填写过某字段的人员，则该字段没有对应记录。应将缺失的数值视为空白。

为同一位人员设置一个数值并清除另一个数值：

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

- **数值通过人员和字段进行匹配。** 您无需发送数值的 `id`。为已有数值的人员和字段再次提交数值，会将其替换。
- **空值会删除该记录。** 发送 `""` 或 `null`，或省略 `value`，即可清除某个字段。数值没有 `DELETE` 路由。
- **响应为该人员的全部数值。** 对于请求中提到的每位人员，API 都会返回其当前拥有的全部数值，包括您未发送的字段。
- **不检查 ID。** 保存数值前，API 不会确认 `personId` 和 `fieldId` 是否存在。

## 按字段筛选人员和已保存列表 {#filtering-people-and-saved-lists}

自定义字段可以在两个地方筛选人员。两者都会与保存的字符串进行比较，因此请使用[字段类型](#field-types)下的格式。

**人员搜索。** `POST /membership/people/advancedSearch` 接受一个条件数组（参见 [Membership 端点](./endpoints/membership.md#people)）。若条件的 `field` 为 `personField_` 加上某字段的 id，则会按该字段进行筛选：

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

自定义字段条件与同一请求中的任何标准条件以 AND 方式组合。若条件指向的字段不存在，则不会返回任何人员。

**已保存列表。** [已保存的列表](../../b1-admin/people/lists.md)会在 `/membership/lists` 上以 `rules` 树的形式保存其筛选条件。该树中的自定义字段条件使用 `field` 提供程序，并将字段的 id 放在 `entityId` 中：

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

将 `{ "rules": ... }` 发送到 `/membership/lists/preview`（需要 `People.View` 权限），即可在不保存列表的情况下获取符合条件的人员。

可用的运算符取决于字段类型：

| `fieldType` | 运算符 |
|---|---|
| `Whole Number`、`Decimal` | `equals`、`greaterThan`、`greaterThanEqual`、`lessThan`、`lessThanEqual`。两边均按数字读取 |
| `Date` | `equals`（同一天）、`greaterThan`（晚于）、`lessThan`（早于） |
| `Textbox`、`Yes/No`、`Multiple Choice` | `equals`、`contains`、`startsWith`、`endsWith`，不区分大小写。默认为 `contains` |

只有已保存的数值会参与比较，因此无论使用哪种运算符，没有该字段数值的人员都不会匹配。无法读取为数字或日期的值同样不会匹配。

## 设置字段操作 {#set-field-actions}

有两种自动化功能无需调用上述端点即可写入自定义字段：工作流步骤中的 **Set Field** 操作（参见[设置字段](../../b1-admin/serving/workflows.md#setting-a-field)），以及已保存列表上的 `setField` 操作，后者会针对夜间刷新添加到列表中的每位人员执行。两者都在 `field` 属性中指定目标。自定义字段的寻址方式为 `personField_` 加上字段的 id，与人员搜索使用的形式相同：

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **数值按原样保存。** 它遵循与 `POST /membership/personfieldvalues` 相同的规则：不会与字段类型进行核对，空值会清除该人员已有的数值。
- **未知的字段 id 会被拒绝。** 如果教会中不存在该 id 的字段（例如字段已被删除），则不会写入任何内容。工作流会将失败的操作记录在卡片历史中，然后继续执行该步骤中的其余操作。列表刷新会记录错误，并继续执行刷新的其余部分。
- **工作流操作还可以带有 `fieldLabel`。** B1 Admin 会在其中保存字段的名称，卡片历史会以此代替 `personField_` 键进行显示。
- 不带该前缀的 `field` 则指向某个内置的人员字段。

## 相关页面 {#related-pages}

- [自定义字段](../../b1-admin/settings/custom-fields.md) -- 教会工作人员如何在 B1 Admin 中定义字段并填写数值
- [API 密钥](./api-keys.md) -- 创建密钥并选择其范围
- [Membership 端点](./endpoints/membership.md) -- 这些字段所关联的人员端点
