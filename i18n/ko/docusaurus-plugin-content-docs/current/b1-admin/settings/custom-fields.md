---
title: "사용자 지정 필드"
description: "B1 Admin에서 사용자 지정 팩으로 정의한 사용자 지정 필드를 사용해 배경 조사 만료일이나 셔츠 사이즈 같은 추가 사람 정보를 추적한 다음, 그 필드로 검색하고 필터링하세요."
---

# 사용자 지정 필드

<div class="article-intro">

**사용자 지정 필드**를 사용하면 모든 사람의 기록에 직접 정한 정보를 추적할 수 있습니다. 배경 조사 만료일, 티셔츠 사이즈, 세례 교육 상태처럼 B1에 기본 필드가 없는 정보가 해당됩니다. [사용자 지정 팩](./customizations.md)에서 사람 필드를 정의한 다음, 각 사람의 프로필에 값을 입력하고 그 필드로 검색하거나 목록을 만들 수 있습니다. 이는 단일 사용자 지정 데이터를 저장하기 위해 사람 양식을 따로 만들던 이전의 임시방편을 대체합니다.

</div>

## 교육 동영상 {#training-video}

<YouTube id="yUfDEbp2HQ4" title="B1의 사용자 지정 필드, 일괄 편집, 내보내기" next="B1에서 그룹 만들기 및 구성원 추가하기" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info 사용자 지정 필드가 사용자 지정 섹션으로 옮겨졌습니다
B1 Admin 설정에는 더 이상 별도의 **Custom Fields**(사용자 지정 필드) 섹션이 없으므로, 동영상에는 이전 화면이 나옵니다. 사람 필드는 이제 **Customizations**(사용자 지정) 섹션에서 정의하며, 그룹, 펀드, 기부 등 다른 기록의 필드와 같은 방식입니다. 이전 화면에서 교회가 만든 필드는 값과 함께 **Custom Person Fields**(사용자 지정 사람 필드)라는 팩으로 옮겨졌습니다. 예전 **/settings/custom-fields** 링크는 사용자 지정 섹션을 엽니다.
:::

<div class="prereqs">
<h4>시작하기 전에</h4>

- 설정 페이지를 열고, 사용자 지정 팩을 게시하고, 직함 목록을 저장하려면 **Edit Church Settings**(교회 설정 편집) 권한이 필요합니다. 사람의 값을 입력하려면 **People**(사람) 편집 권한이 필요하며, People 보기 권한이 있는 사람은 값을 볼 수 있습니다. [역할 및 권한](./roles-permissions.md)을 참고하세요.
- 시작하기 전에 무엇을 추적할지, 그리고 어떤 유형(텍스트, 숫자, 날짜, 예/아니요, 선택 목록)이 가장 적합한지 정하세요.

</div>

## 사용자 지정 열기 {#opening-customizations}

B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Settings > Settings**(설정 > 설정)를 선택한 다음, 왼쪽 목록에서 **Customizations**(사용자 지정)를 클릭하여 그 섹션으로 스크롤하세요. 교회의 사용자 지정 팩 목록이 나타나며, 각 팩의 버전, **Enabled**(사용) 스위치, 편집, 기록 보기, 내려받기, 삭제 버튼이 있습니다. 목록 아래에는 **Titles**(직함) 카드와 **Safe Mode**(안전 모드) 스위치가 있습니다.

## 직함 {#titles}

사용자 지정 섹션의 **Titles**(직함) 카드에는, B1 Admin과 B1 앱(프로필 편집기와 손님 등록 양식)에서 사람을 추가하거나 편집할 때 **Title**(직함) 상자에 제공되는 직함 목록이 있습니다. 목록은 Mr, Mrs, Miss, Ms, Dr, Prof, Rev, Pastor로 시작합니다.

1. **New title**(새 직함)에 직함을 입력하세요(최대 10자). 예: *Deacon*(집사) 또는 *Elder*(장로). 그다음 **Add Title**(직함 추가)을 클릭하세요.
2. 목록에서 직함을 빼려면, 그 칩의 **×**를 클릭하세요.
3. **Save**를 클릭하세요. *Titles saved.*(직함이 저장되었습니다.) 메시지가 변경을 확인해 줍니다. 이미 목록에 있는 직함을 추가하면 *That title is already in the list.*(이 직함은 이미 목록에 있습니다.)가 표시됩니다.

:::tip
직함 상자는 여전히 직접 입력을 받으므로, 직원과 구성원은 목록에 없는 직함도 입력할 수 있습니다. 목록에서 직함을 삭제해도 이미 그 직함을 가진 사람은 바뀌지 않습니다.
:::

## 필드 추가 또는 변경하기 {#adding-or-changing-a-field}

사람 필드는 팩의 JSON에서 `objects.person.fields` 아래에 정의합니다. 각 필드에는 영구적인 `key`, 직원이 보는 이름인 `label`, 그리고 `type`이 있습니다:

| 유형 | 저장하는 내용 | 이전 Custom Fields 유형 |
|---|---|---|
| `text` | 자유 형식의 짧은 텍스트 | Textbox |
| `number` | 소수점이 없는 정수 | Whole Number |
| `decimal` | 소수점을 포함할 수 있는 숫자 | Decimal |
| `date` | 달력 날짜 | Date |
| `boolean` | 예 또는 아니요 답변 | Yes/No |
| `select` | 선택 목록(선택지는 `choices`에 입력) | Multiple Choice |

필드를 선언하는 것만으로는 만들어지기만 할 뿐입니다. 팩은 필드가 표시될 위치(예: 사람의 연락처 정보 옆 세부 정보)와 편집될 위치(사람의 **Edit** 양식)도 지정해야 합니다. [사용자 지정](./customizations.md)에서 방법을 설명하고, 복사해서 쓸 수 있는 완전한 예시를 제공합니다.

이전 화면에서 옮겨 온 필드에 새 필드를 추가하려면:

1. 사용자 지정 섹션에서 **Custom Person Fields** 팩의 **Edit JSON**(연필) 버튼을 클릭하세요. 교회에 사용자 지정 필드가 전혀 없었다면, 대신 **Add Pack**(팩 추가)을 클릭하고 시작 팩이나 예시 중 하나에서 시작하세요.
2. `objects.person.fields`에 필드를 추가한 다음, 기존 필드가 나열된 방식과 같이 `person.overview`의 `identity.details` 슬롯과 `person.edit`의 `custom.sections` 슬롯에도 추가하세요.
3. 편집기가 보여 주는 오류를 모두 고치고(각 오류는 JSON의 정확한 위치를 알려 줍니다), **Publish**(게시)를 클릭하세요. 새 버전이 게시되었다는 메시지가 나타납니다.

필드 이름을 바꾸려면 `key`가 아니라 `label`을 바꾸세요. 값은 key로 저장되므로, 새 key를 쓰면 값이 비어 있는 상태로 시작합니다.

:::tip
JSON을 직접 쓸 필요는 없습니다. 팩에서 **Download .json**(.json 내려받기)을 클릭하고, 파일과 [사용자 지정](./customizations.md) 페이지를 AI 도우미에게 주고, 원하는 필드를 설명하세요. 받은 답변을 편집기에 붙여 넣으면, 게시되기 전에 편집기가 검사합니다.
:::

## 필드 제거하기 {#removing-a-field}

필드를 팩에서 삭제한 다음(표시되는 위치와 함께), 게시하세요. 필드는 보관 처리됩니다. 프로필, 양식, 검색에서 사라지지만 저장된 값은 유지됩니다. 팩 전체를 삭제해도 같은 방식으로 작동합니다. 그 팩만 정의한 필드는 보관 처리되고 값은 유지됩니다. 각 팩은 버전 기록을 보관하므로, **History / Rollback**(기록 / 되돌리기)으로 이전 버전을 되돌릴 수 있습니다.

## 사람의 값 입력하기 {#filling-in-values-on-a-person}

각 필드는 팩이 배치한 모든 위치에 나타납니다. 이전 Custom Fields 화면에서 옮겨 온 필드는 각 사람의 기록에서 기본 정보와 함께 나타납니다.

1. **People**(사람)에서 사람의 기록을 여세요.
2. 프로필 왼쪽, 사람의 연락처 정보 아래에 있는 **Edit**(편집) 버튼을 클릭하세요.
3. 편집 양식 하단으로 스크롤하여 각 필드에 값을 입력하세요. 각 필드에는 유형에 맞는 입력 도구가 표시됩니다. 날짜 필드에는 날짜 선택기, 예/아니요 필드에는 예/아니요 선택, 선택 목록 필드에는 목록 등이 나타납니다.
4. **Save**를 클릭하세요. 사용자 지정 필드 값은 사람의 나머지 정보와 함께 저장됩니다.

프로필로 돌아가면, 값이 있는 필드가 사람의 연락처 정보 아래에 나타납니다. 비워 둔 필드는 숨겨집니다.

:::tip
대표적인 활용 사례는 자원봉사자 안전입니다. *Background check expires*(배경 조사 만료)라는 **date**(날짜) 필드를 만들고, 각 자원봉사자의 날짜를 기록한 다음, 날짜가 지난 사람을 표시하는 [저장된 목록](../people/lists.md)을 만드세요.
:::

## 사용자 지정 필드로 검색하고 목록 만들기 {#searching-and-building-lists-on-custom-fields}

사용자 지정 필드는 모두 검색할 수 있습니다.

1. **People** 페이지에서 [고급 검색](../people/searching-people.md)을 여세요.
2. **Custom Fields**(사용자 지정 필드) 분류를 펼치세요.
3. 필터링하려는 필드를 체크하고, 연산자를 고른 다음 값을 입력하세요. 제공되는 연산자는 필드 유형에 따라 다릅니다.
   - **Textbox** — contains(포함), equals(같음), starts with(시작), ends with(끝).
   - **Whole Number / Decimal** — equals(같음), greater than(보다 큼), greater than or equal(크거나 같음), less than(보다 작음), less than or equal(작거나 같음).
   - **Date** — equals(같음), after(이후, 보다 큼), before(이전, 보다 작음).
   - **Yes/No** — Yes 또는 No와 같음.
   - **Multiple Choice** — 선택지 중 하나와 같거나 포함.

사용자 지정 필드 검색은 어떤 것이든 [목록](../people/lists.md)으로 저장할 수 있습니다. 목록은 실시간 쿼리이므로, *Background check expires is before today*(배경 조사 만료가 오늘 이전)에 기반한 목록은 열 때마다 모든 사람을 다시 확인합니다. 수동으로 관리할 필요가 없습니다.

## 사용자 지정 필드를 열로 표시하기 {#showing-a-custom-field-as-a-column}

모든 사람의 값을 한꺼번에 보려면, **People** 페이지에 열로 추가하세요. **View as**(보기 방식)를 **Table**(표)로 바꾸고, 페이지 상단의 **Select columns**(열 선택) 아이콘을 클릭한 다음 **Custom**(사용자 지정) 탭으로 전환하고 필드를 체크하세요. 각 사람의 값이 기본 열 옆에 자체 열로 나타납니다. [사용자 지정 필드를 열로 표시하기](../people/searching-people.md#showing-custom-fields-as-columns)를 참고하세요.

## 사용자 지정 필드 내보내기

사람 페이지의 **Export** 버튼에는 사용자 지정 필드가 포함됩니다. `people.csv` 파일에는 필드마다 열이 하나씩 생기며, 기본 열 뒤에 놓이고 필드 이름이 머리글이 됩니다. 날짜는 짧은 날짜 형식으로 기록되고, 예/아니요 답변은 *Yes* 또는 *No*로, 객관식 답변은 선택지의 레이블로 기록됩니다. [People 페이지에서 내보내기](../people/exporting-data.md#exporting-from-the-people-page)를 참고하세요.

## 워크플로에서 사용자 지정 필드 설정하기

[워크플로](../serving/workflows.md) 단계에서 사용자 지정 필드를 자동으로 채울 수 있습니다. 단계에 **Set Field** 작업을 추가하고 **Custom fields** 아래에서 필드를 고른 다음 값을 선택하세요. 값 상자는 필드 유형에 맞게 바뀌므로, 예/아니요 필드에는 **Yes**와 **No**가, 객관식 필드에는 그 선택지가 나옵니다. [필드 설정하기](../serving/workflows.md#setting-a-field)를 참고하세요.

**Set Field** 작업이 사용하는 사용자 지정 필드를 삭제하면, 그 작업은 더 이상 아무 값도 설정하지 않습니다. 단계 편집기에는 *This custom field no longer exists, so nothing will be set. Pick another field.*(이 사용자 지정 필드는 더 이상 없으므로 아무 값도 설정되지 않습니다. 다른 필드를 선택하세요.)라고 표시됩니다.

## 병합할 때 일어나는 일 {#what-happens-on-merge}

[두 사람의 기록을 병합](../people/adding-people.md)하면, 사용자 지정 필드 값은 자동으로 옮겨집니다. 남기는 사람은 자신의 값을 그대로 유지하며, 제거되는 사람에게만 값이 있던 필드는 그 값이 복사되어 아무것도 잃지 않습니다.

## 관련 문서 {#related-articles}

- [사람 검색](../people/searching-people.md) — 사용자 지정 필드 분류를 포함한 고급 검색과, 사용자 지정 필드를 열로 표시하기
- [저장된 목록](../people/lists.md) — 사용자 지정 필드 검색을 저장하고 실시간으로 다시 실행하기
- [사용자 지정](./customizations.md) — 필드를 정의하고 배치하는 팩 작성하기
- [역할 및 권한](./roles-permissions.md) — 필드를 정의하고 값을 편집할 수 있는 사람
- [양식 만들기](../forms/creating-forms.md) — 단일 필드보다 전체 양식이 더 적합한 여러 질문 기반 데이터 수집
