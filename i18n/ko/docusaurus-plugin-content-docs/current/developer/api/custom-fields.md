---
title: "사용자 지정 사람 필드"
description: "B1의 사용자 지정 사람 필드를 위한 API 참조: 필드를 정의하고, 사람마다 값을 읽고 쓰며, 필드로 사람과 저장된 목록을 필터링하기."
---

# 사용자 지정 사람 필드

<div class="article-intro">

교회는 B1 Admin에서 사람 기록에 배경 조사 만료일, 셔츠 사이즈, 반 상태처럼 자체 필드를 추가할 수 있습니다([사용자 지정 필드](../../b1-admin/settings/custom-fields.md) 참고). API는 이를 두 가지 리소스로 제공합니다. **필드**는 정의(이름과 유형)이고, **필드 값**은 한 사람이 한 필드에 저장한 내용입니다. 필드 유형과 관계없이 모든 값은 문자열로 저장됩니다.

</div>

:::info
2026년 11월부터 교회는 B1 Admin에서 [사용자 지정 팩](../../b1-admin/settings/customizations.md)으로 사용자 지정 필드를 정의하며, 필드는 사람뿐 아니라 그룹, 펀드, 기부 등 다른 기록에도 속할 수 있습니다. 이 페이지의 사람 리소스는 여전히 작동하며, 같은 사람 필드를 읽고 씁니다. 다른 객체 유형과 팩이 소유한 필드에는 [사용자 지정 필드 및 사용자 지정 필드 값 엔드포인트](./endpoints/membership.md#custom-fields)를 사용하세요. 팩이 소유한 필드는 팩을 통해서만 바꿀 수 있으므로, 여기서 바꾸거나 삭제하려면 **Edit Church Settings**(교회 설정 편집) 권한이 필요하며, 삭제하면 필드가 보관 처리됩니다.
:::

<div class="prereqs">
<h4>시작하기 전에</h4>

- 모든 요청의 `Authorization: Bearer` 헤더에 JWT 또는 [API 키](./api-keys.md)를 보내세요
- 필드와 값을 읽으려면 `People.View` 권한이 필요합니다
- 필드를 만들고, 변경하고, 삭제하고, 값을 쓰려면 `People.Edit`가 필요합니다

</div>

## 권한과 범위

두 리소스 모두 Membership 모듈에 있으며, 사람 기록의 나머지 부분과 같은 사람 권한을 확인합니다.

| 작업 | 권한 | API 키 또는 OAuth 토큰의 범위 |
|---|---|---|
| 필드 목록 조회, 값 읽기 | `People.View` | `people:read`(`people:write`에도 포함) |
| 필드 생성, 수정, 삭제. 값 설정 또는 지우기 | `People.Edit` | `people:write` |

[범위](./api-keys.md#scopes)는 자격 증명을 좁히기만 합니다. 키나 토큰의 주인인 사람도 해당 권한을 가지고 있어야 합니다.

권한이 없는 요청에는 **401**과 빈 JSON 객체(`{}`)로 응답합니다. 모든 것은 자격 증명이 속한 교회 안으로 제한됩니다. 요청 본문에 보낸 `churchId`는 무시됩니다.

## 필드

| 메서드와 경로 | 용도 |
|---|---|
| `GET /membership/personfields` | 교회의 필드를 `sort`, 그다음 `name` 순으로 나열 |
| `POST /membership/personfields` | 하나 이상의 필드를 생성(`id` 없음) 또는 수정(`id` 있음). 본문은 배열 |
| `DELETE /membership/personfields/:id` | 필드와 그 필드에 저장된 모든 값을 삭제 |

필드에는 다음 속성이 있습니다.

| 속성 | 유형 | 참고 |
|---|---|---|
| `id` | 문자열 | 필드를 만들 때 API가 부여합니다. 필드를 수정하려면 이 값을 보내세요 |
| `churchId` | 문자열 | 항상 자격 증명에서 설정됩니다 |
| `name` | 문자열 | 직원이 B1 Admin에서 보는 라벨입니다. 최대 100자 |
| `fieldType` | 문자열 | 여섯 가지 [필드 유형](#field-types) 중 하나 |
| `choices` | 문자열 | `Multiple Choice`에만 해당합니다. `{ "value": "...", "text": "..." }` 객체의 배열을 담은 JSON **문자열**입니다. 선택지가 없으면 응답에서 생략됩니다 |
| `sort` | 숫자 | 목록을 정렬하는 데 쓰는 선택적 정수 |

필드 두 개를 만들어 보겠습니다.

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

응답은 보낸 순서대로 저장된 필드이며, 각각 `id`가 있습니다.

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

필드를 저장할 때 알아 둘 점은 다음과 같습니다.

- **아무것도 검증하지 않습니다.** API는 `name`, `fieldType`, `choices`를 보낸 그대로 저장합니다. `fieldType`이 여섯 가지 유형 중 하나인지, `choices`가 올바른 JSON인지 확인하지 않으므로, 게시하기 전에 두 가지를 모두 확인하세요.
- **수정할 때는 필드 전체를 보내세요.** 특히 수정 요청에서 `choices`를 빼면 그 값이 지워집니다.
- **`fieldType`을 바꿔도 저장된 값은 변환되지 않습니다.** 이미 저장된 값은 원래 문자열 그대로 유지됩니다.

`DELETE /membership/personfields/:id`는 먼저 필드의 값을 제거한 다음 필드를 제거하고, `{}`를 반환합니다. 되돌릴 방법은 없습니다.

## 필드 유형 {#field-types}

`fieldType`은 필드를 만들 때 B1 Admin이 제공하는 이름 중 하나입니다. API는 값이 필드의 유형에 맞는지 확인하지 않습니다. 아래 형식은 B1 Admin이 쓰는 형식이며, 프로필, 검색, 목록 화면이 기대하는 형식이므로 같은 형식으로 쓰세요.

| `fieldType` | 저장되는 `value` | 예 |
|---|---|---|
| `Textbox` | 입력한 그대로의 텍스트 | `"Blue"` |
| `Whole Number` | 문자열로 된 숫자 | `"3"` |
| `Decimal` | 문자열로 된 숫자 | `"12.5"` |
| `Date` | `YYYY-MM-DD` 형식의 날짜 | `"2027-03-31"` |
| `Yes/No` | 첫 글자를 대문자로 쓴 `True` 또는 `False` | `"True"` |
| `Multiple Choice` | 고른 선택지의 `text`가 아니라 `value` | `"M"` |

- B1 Admin은 `Yes/No` 값 `True`를 Yes로, `False`를 No로 표시하며, 그 밖의 문자열은 아무것도 표시하지 않습니다.
- B1 Admin은 `Multiple Choice` 값을 일치하는 선택지의 `text`로 표시하며, 일치하는 선택지가 없으면 원래 값을 표시합니다.
- 값은 최대 4,000자까지 담을 수 있습니다.

## 필드 값 {#field-values}

| 메서드와 경로 | 용도 |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | 한 사람에게 저장된 모든 값 |
| `GET /membership/personfieldvalues/field/:fieldId` | 값이 있는 모든 사람의 해당 필드 값 |
| `POST /membership/personfieldvalues` | 값을 설정하거나 지웁니다. 본문은 `{ personId, fieldId, value }`의 배열 |

값에는 `id`, `churchId`, `personId`, `fieldId`, `value`가 있습니다. 사람마다 필드당 값은 최대 하나이며, 한 번도 채워진 적이 없는 필드에는 행이 없습니다. 값이 없으면 빈 값으로 취급하세요.

같은 사람에 대해 값 하나를 설정하고 다른 값 하나를 지워 보겠습니다.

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

- **값은 사람과 필드로 맞춰집니다.** 값의 `id`는 보내지 않습니다. 사람과 필드에 이미 값이 있는 상태에서 값을 게시하면 그 값을 대체합니다.
- **빈 값은 행을 삭제합니다.** `""` 또는 `null`을 보내거나 `value`를 생략하면 필드가 지워집니다. 값을 위한 `DELETE` 경로는 없습니다.
- **응답은 그 사람의 전체 값 집합입니다.** 요청에 포함된 모든 사람에 대해, API는 보내지 않은 필드를 포함하여 지금 가지고 있는 모든 값을 반환합니다.
- **ID를 확인하지 않습니다.** API는 값을 저장하기 전에 `personId`와 `fieldId`가 존재하는지 확인하지 않습니다.

## 사람과 저장된 목록 필터링 {#filtering-people-and-saved-lists}

사용자 지정 필드는 두 곳에서 사람을 필터링할 수 있습니다. 두 곳 모두 저장된 문자열과 비교하므로, [필드 유형](#field-types)의 형식을 사용하세요.

**사람 검색.** `POST /membership/people/advancedSearch`는 조건의 배열을 받습니다([Membership 엔드포인트](./endpoints/membership.md#people) 참고). `field`가 `personField_`에 필드 ID를 붙인 값인 조건은 그 필드로 필터링합니다.

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

사용자 지정 필드 조건은 같은 요청의 표준 조건과 함께 AND로 결합됩니다. 존재하지 않는 필드를 가리키는 조건은 아무도 반환하지 않습니다.

**저장된 목록.** [저장된 목록](../../b1-admin/people/lists.md)은 `/membership/lists`의 `rules` 트리로 필터를 저장합니다. 그 트리의 사용자 지정 필드 조건은 `field` 공급자를 사용하며 필드 ID를 `entityId`에 넣습니다.

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

목록을 저장하지 않고 해당하는 사람을 얻으려면 `{ "rules": ... }`를 `/membership/lists/preview`에 게시하세요(`People.View` 필요).

연산자는 필드 유형에 따라 다릅니다.

| `fieldType` | 연산자 |
|---|---|
| `Whole Number`, `Decimal` | `equals`, `greaterThan`, `greaterThanEqual`, `lessThan`, `lessThanEqual`. 양쪽 모두 숫자로 읽습니다 |
| `Date` | `equals`(같은 날짜), `greaterThan`(이후), `lessThan`(이전) |
| `Textbox`, `Yes/No`, `Multiple Choice` | `equals`, `contains`, `startsWith`, `endsWith`(대소문자 무시). 기본값은 `contains` |

저장된 값만 비교하므로, 해당 필드에 값이 없는 사람은 연산자와 관계없이 일치하지 않습니다. 읽을 수 없는 숫자나 날짜도 일치하지 않습니다.

## 필드 설정 작업

두 가지 자동화는 위의 엔드포인트를 호출하지 않고도 사용자 지정 필드를 쓸 수 있습니다. 워크플로 단계의 **Set Field** 작업([필드 설정하기](../../b1-admin/serving/workflows.md#setting-a-field) 참고)과, 저장된 목록의 `setField` 작업입니다. 후자는 밤마다 새로 고칠 때 목록에 추가되는 각 사람에 대해 실행됩니다. 두 작업 모두 `field` 속성에 대상을 적습니다. 사용자 지정 필드는 사람 검색에서 쓰는 형식과 같이 `personField_`에 필드 ID를 붙여 지정합니다.

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **값은 주어진 그대로 저장됩니다.** `POST /membership/personfieldvalues`와 같은 규칙을 따릅니다. 필드 유형과 대조하지 않으며, 빈 값은 그 사람이 가진 값을 지웁니다.
- **알 수 없는 필드 ID는 거부됩니다.** 교회에 그 ID의 필드가 없으면(예: 필드가 삭제되었기 때문에) 아무것도 쓰지 않습니다. 워크플로는 실패한 작업을 카드 기록에 남기고 단계의 나머지 작업을 계속합니다. 목록 새로 고침은 오류를 기록하고 나머지 새로 고침을 계속합니다.
- **워크플로 작업은 `fieldLabel`도 가질 수 있습니다.** B1 Admin은 필드의 이름을 여기에 저장하며, 카드 기록은 `personField_` 키 대신 이 이름을 보여 줍니다.
- 접두사가 없는 `field`는 대신 내장된 사람 필드 중 하나를 가리킵니다.

## 관련 페이지

- [사용자 지정 필드](../../b1-admin/settings/custom-fields.md) -- 교회 직원이 B1 Admin에서 필드를 정의하고 채우는 방법
- [API 키](./api-keys.md) -- 키 만들기와 범위 고르기
- [Membership 엔드포인트](./endpoints/membership.md) -- 이 필드가 연결되는 사람 엔드포인트
