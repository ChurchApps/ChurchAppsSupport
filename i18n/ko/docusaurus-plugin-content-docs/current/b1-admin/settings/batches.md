---
title: "배치"
description: "B1 Admin에서 실행된 대량 가져오기와 사람 일괄 작업을 검토하고, 각 배치가 건드린 기록을 확인하며, 30일 안에 배치를 되돌리세요."
---

# 배치

<div class="article-intro">

B1 Admin의 모든 대량 변경은 **배치**로 기록됩니다. B1 Transfer 도구의 가져오기, 사람의 대량 편집이나 대량 삭제, 또는 많은 그룹 구성원을 한 번에 추가하거나 제거하는 작업이 해당합니다. **Batches**(배치) 페이지는 이들을 나열하고, 각 배치가 정확히 어떤 기록을 건드렸는지 보여 주며, 잘못된 배치를 되돌려 영향을 받은 기록을 이전 상태로 복원할 수 있게 합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Edit Church Settings** 권한이 필요합니다(역할 권한의 **Content** 섹션에 있습니다). 이 권한이 있어야 **Batches**를 포함한 **Settings** 메뉴가 열립니다. [역할 및 권한](./roles-permissions.md)을 참조하세요.
- 여기의 배치는 헌금 배치가 아닙니다. 헌금과 입금 배치는 **Donations > Batches**에 있습니다. [헌금 배치](../donations/batches.md)를 참조하세요.

</div>

## 배치 페이지 열기

1. [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(B1 Admin 왼쪽 상단의 검색창)를 열고 **Settings**를 펼치세요.
2. **Batches**를 클릭하세요. **/settings/batches** 주소로 바로 갈 수도 있고, 점프 메뉴 검색에 "batch jobs"(배치 작업) 또는 "bulk edits"(대량 편집)를 입력할 수도 있습니다.

페이지 제목은 **Batches**이며, 부제는 *Review and undo bulk imports and actions*(대량 가져오기와 작업 검토 및 되돌리기)입니다. 가장 최근 배치 500개를 최신순으로 나열합니다. 대량 작업이나 가져오기가 실행되기 전까지는 **No batches found**(배치를 찾을 수 없음)가 표시됩니다.

## 배치를 만드는 작업

| 위치 | 수행한 작업 | 배치 라벨 | 소스 |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | **B1 Database**로 사람, 그룹, 헌금, 출석 또는 양식을 가져옴 | *Import from `<source>` `<date>`*(예: *Import from Breeze 11/24/2026*) | `import` |
| [사람 일괄 작업](../people/bulk-editing.md) | **Set Membership Status**, **Set Marital Status**, **Set Gender**, **Set Directory Opt-Out**, 또는 **Set Campus** | *Bulk update N people*(사람 N명 일괄 업데이트) | `bulk-update` |
| [사람 일괄 작업](../people/bulk-editing.md) | 선택한 사람 **Delete** | *Bulk delete N people*(사람 N명 일괄 삭제) | `bulk-delete` |
| [사람 일괄 작업](../people/bulk-editing.md) | **Add to Group** | *Add N group members*(그룹 구성원 N명 추가) | `bulk-add` |
| [사람 일괄 작업](../people/bulk-editing.md) | **Remove from Group** | *Remove N group members*(그룹 구성원 N명 제거) | `bulk-remove` |

일괄 **Set Custom Field**(사용자 지정 필드 설정)와 **Add to Workflow**(워크플로에 추가)는 배치를 만들지 않으며, 기록을 한 번에 하나씩 바꾸는 경우도 마찬가지입니다. 이런 변경은 [감사 로그](../reports/audit-log.md)에 일반 항목으로 나타납니다.

:::info
가져오기는 시작할 때 전송 도구가 B1에 연결할 수 있을 때만 배치로 기록됩니다. 연결할 수 없으면 가져오기는 그대로 실행되지만 이 페이지에는 나타나지 않으며, 이 페이지에서 되돌릴 수도 없습니다.
:::

## 목록 읽기

각 행에는 다음이 표시됩니다.

- **Label**(라벨) -- 위에 나열된 대로 배치가 무엇을 했는지 보여 줍니다.
- **Source**(소스) -- `import`, `bulk-update`, `bulk-delete`, `bulk-add`, `bulk-remove` 중 하나입니다.
- **Status**(상태) -- 작업이 아직 실행 중이면 **open**(진행 중), 완료되면 **completed**(완료됨), 되돌리기가 성공하면 **undone**(되돌려짐), 되돌리기가 일부 기록은 복원했지만 다른 기록은 건너뛰었거나 실패했으면 **partial**(일부), 또는 **failed**(실패)입니다.
- **Items**(항목) -- 배치가 건드린 기록의 수입니다.
- **Created**(생성) -- 실행된 날짜와 시각입니다.
- **Creator**(생성자) -- 실행한 사용자 계정의 ID입니다.
- **Actions**(작업) -- **View Results**(결과 보기), 그리고 상태가 **completed**인 배치에는 **Undo**(되돌리기)가 있습니다.

## 배치가 바꾼 내용 보기

행에서 **View Results**를 클릭하세요. **Batch Results**(배치 결과) 대화상자에 배치가 기록한 감사 항목이 기록마다 한 줄씩 나열됩니다. **Date**(날짜), **Action**(작업, 예: *Person Saved* 또는 *Group Member Deleted*), **Entity Type**(엔티티 유형), **Entity ID**(엔티티 ID)가 표시됩니다. 배치가 아무것도 기록하지 않았다면 대화상자에 **No records in this batch**(이 배치에는 기록이 없음)가 표시됩니다. 끝나면 **Close**를 클릭하세요.

이 기록 중 하나의 이전 값과 새 값을 보려면 [감사 로그](../reports/audit-log.md)를 열고 해당 항목을 펼치세요.

## 배치 되돌리기

되돌리기는 배치가 건드린 모든 기록을 배치가 실행되기 직전 상태로 되돌립니다. 배치가 만든 기록은 삭제되고, 바꾼 기록은 이전 값을 되찾으며, 삭제한 기록은 복원됩니다.

1. 배치의 행에서 **Undo**를 클릭하세요. 상태가 **completed**인 배치에만 제공되며, 배치가 실행된 뒤 **30일** 이내에만 가능합니다.
2. 경고를 읽으세요. *Records modified since this batch was created will be skipped. This cannot be reversed.*(이 배치가 만들어진 뒤 수정된 기록은 건너뜁니다. 이 작업은 되돌릴 수 없습니다.)라고 표시됩니다. 그다음 대화상자는 *Undo batch "`<label>`"? This will restore affected records to their state before the batch.*(배치 "`<label>`"을 되돌릴까요? 영향을 받은 기록을 배치 이전 상태로 복원합니다.)라고 묻습니다.
3. **Undo**를 클릭하세요. 작업하는 동안 버튼에 **Undoing...**(되돌리는 중...)이 표시되며, 끝날 때까지 대화상자를 열어 두세요.

끝나면 대화상자에 결과가 나타납니다.

- **Restored N record(s).**(기록 N개를 복원했습니다.) -- 모두 복원되었으면 초록색으로, 건너뛰거나 실패한 것이 있으면 주황색으로 표시됩니다.
- **Skipped (N)**(건너뜀 (N)) -- 배치 실행 후 누군가 편집한 기록입니다. 되돌리기가 더 새로운 변경을 덮어쓰지 않도록 B1은 이 기록을 건드리지 않습니다. 각 기록은 엔티티 유형과 ID로 나열되므로 직접 검토할 수 있습니다.
- **Failed (N)**(실패 (N)) -- B1이 복원하지 못한 기록과 그 이유입니다. 흔한 원인은 세부 정보가 너무 커서 보관할 수 없었던 감사 항목(*truncated snapshot*(잘린 스냅샷)으로 표시됨. 감사 로그에는 *Details were truncated and this entry cannot be undone*(세부 정보가 잘렸으며 이 항목은 되돌릴 수 없습니다)로 표시됨)이나, 롤백할 수 없는 기록 유형입니다.

**Close**(닫기)를 클릭하세요. 모두 복원되면 배치 상태가 **undone**으로, 건너뛰거나 실패한 것이 있으면 **partial**로 바뀝니다. 복원된 각 기록에는 감사 로그에 자체 *undone* 항목도 추가되므로, 되돌리기 자체도 추적할 수 있습니다.

:::warning
되돌리기도 영구적입니다. "다시 실행"은 없습니다. 먼저 **View Results**로 이 배치가 의도한 배치인지 확인하고, 배치 이후에 누군가 건드린 기록은 복원되지 않고 건너뛴다는 점을 기억하세요.
:::

:::tip
잘못 들어온 대량 가져오기(중복된 사람, 잘못된 교인 상태, 잘못 매핑된 열) 후에는 사람을 손으로 삭제하지 말고, 여기서 가져오기 배치를 되돌린 다음 원본 파일을 고쳐 가져오기를 다시 실행하세요. 별도의 가져오기에서 두 번 들어온 사람은 대신 [중복 가능성이 있는 사람](../people/searching-people.md#possible-duplicates)을 사용하세요.
:::

## 관련 문서

- [감사 로그](../reports/audit-log.md) -- 각 배치 항목이 가져오는 전체 변경 기록
- [사람 일괄 편집](../people/bulk-editing.md) -- bulk-update, bulk-delete, bulk-add, bulk-remove 배치를 만드는 작업
- [데이터 가져오기](../people/importing-data.md) -- 가져오기 배치를 만드는 B1 Transfer 가져오기
- [헌금 배치](../donations/batches.md) -- 헌금 아래의 헌금 배치로, 이것과는 다른 기능입니다
