---
title: "체크아웃 및 어린이 안전"
description: "B1 Checkin의 Assisted Check-in 또는 Checkout 스테이션에서 보안 코드, 확인된 픽업 인원, 픽업 확인, 라벨 재인쇄로 어린이를 체크아웃하세요."
---

# 체크아웃 및 어린이 안전

<div class="article-intro">

체크아웃은 어린이 체크인 과정을 마무리합니다. 부모가 픽업 라벨의 보안 코드를 제시하면(또는 직원이 이름이나 전화번호로 가족을 찾으면), 키오스크가 누가 픽업하는지 확인하고, 최종 확인 후 어린이를 체크아웃합니다. 체크아웃 스테이션은 또한 신뢰할 수 있는 픽업 인원을 확인하고 보안 라벨을 재인쇄합니다. 부모 호출과 긴급 방송은 B1 Admin의 [Live Check-in](../../b1-admin/attendance/live-check-in.md)에서 보냅니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 체크아웃은 키오스크 [관리 설정](../getting-started/admin-settings.md#self-service-and-manned-stations)에서 **Assisted Check-in** 또는 **Checkout** 모드로 설정된 스테이션에서 사용할 수 있습니다
- 어린이는 오늘 [체크인](./completing-checkin.md)되어 있어야 합니다. 자정을 넘기는 행사의 경우에는 최근 12시간 이내에 체크인되어 있어도 됩니다. 보안 코드가 있는 인쇄된 픽업 라벨이 보통의 방법이지만, 직원이 이름이나 전화번호로도 가족을 찾을 수 있습니다

</div>

## 체크아웃 시작

1. Assisted Check-in 스테이션에서는 조회 화면의 **Check out**을 탭합니다. Checkout 스테이션은 이미 **Check Out** 키패드가 열린 상태로 시작합니다.
2. 가족의 픽업 라벨에서 4자 **보안 코드**를 입력합니다. 입력하거나 화면의 키패드를 사용하거나 USB 또는 Bluetooth 스캐너로 라벨의 바코드를 스캔할 수 있습니다. 모든 4개 문자가 입력되면 코드가 자동으로 제출됩니다.
   - 스캐너가 없으신가요? 코드 필드 아래의 **Scan**을 탭하면 대신 태블릿의 카메라를 사용합니다. **Scan pickup code** 창의 카메라에 픽업 라벨의 QR 코드 또는 바코드를 들고 있으면 코드가 자동으로 입력됩니다. 관리 설정의 **Scanner camera**에서 선택한 카메라가 사용됩니다(변경하지 않았다면 전면 카메라). 카메라를 전환하려면 뒤집기 버튼을 탭하거나 입력으로 돌아가려면 **Cancel**을 탭합니다.
3. 키오스크는 해당 코드로 체크인된 어린이를 표시합니다.

### 코드 없이 가족 찾기

부모가 픽업 라벨을 잃어버렸거나 라벨을 인쇄하지 않고 체크인했다면, 직원이 대신 가족을 찾을 수 있습니다.

1. **체크아웃** 화면에서 **Search by name**(이름으로 검색)을 탭합니다.
2. 가족의 성을 두 글자 이상 입력하고 **Search**를 탭합니다. 대신 전화번호를 쓰려면 **Use phone number**(전화번호 사용)를 탭하고 네 자리 이상을 입력합니다.
3. 결과에서 사람을 탭합니다. 키오스크는 그 사람의 가구에서 체크인되어 있고 아직 체크아웃하지 않은 모든 사람을 찾습니다.

가구의 누구도 체크인되어 있지 않다면 키오스크는 **No one in this household is checked in right now.**(이 가구에서 지금 체크인된 사람이 없습니다.)라고 표시합니다. 다시 시도하려면 **New search**(새 검색)를 탭하고, 코드 키패드로 돌아가려면 **Enter code instead**(대신 코드 입력)를 탭합니다.

코드를 잘못 입력하면 키오스크는 **No active check-ins match that code. Please try again.**(해당 코드와 일치하는 활성 체크인이 없습니다. 다시 시도하세요.)를 표시하고 입력란을 비웁니다. 연결 문제가 있으면 **Couldn't look up that code. Please try again.**(해당 코드를 조회할 수 없습니다. 다시 시도하세요.)가 표시됩니다. 키오스크가 가구의 픽업 목록이나 자녀 중 한 명을 불러오지 못하면, 코드로 검색하든 이름으로 검색하든 같은 메시지가 나타납니다. 이때 진행은 멈추므로 **Not Authorized**로 표시된 사람을 놓치지 않습니다. 다시 시도하고, 계속 같은 문제가 발생하면 B1 Admin에서 해당 가족을 찾아 교회의 아동 안전 절차를 따르세요. 코드 키패드는 코드에 들어갈 수 있는 문자(숫자 2-9와 자음)만 제공하므로, 코드에는 모음이나 0 또는 1이 들어가지 않습니다.

:::warning
이름으로 가족을 찾으면 보안 코드 대조를 건너뜁니다. 이 방법으로 어린이를 체크아웃하기 전에, 신분증을 확인하거나 그 사람이 가구의 신뢰할 수 있는 픽업 목록에 있는지 확인하는 등 교회의 어린이 안전 절차를 따르세요.
:::

## 체크아웃할 어린이 고르기

**Checking out**(체크아웃 중) 아래에는 각 어린이가 체크박스와 함께 나타나며, 모든 어린이가 처음에는 선택되어 있습니다. 남아 있을 어린이의 선택을 해제하세요. 예를 들어 한 부모가 유아를 데려가는 동안 큰 형제자매는 이후 예배를 위해 남는 경우입니다. 선택된 어린이만 체크아웃되며, 나머지는 체크인 상태로 남아 같은 코드로 나중에 체크아웃할 수 있습니다.

모든 어린이의 선택을 해제하면 키오스크는 "Select at least one child to check out."을 표시하며, 한 명 이상을 선택할 때까지 픽업 버튼과 **Reprint labels**가 비활성화됩니다.

## 누가 픽업하는지 확인 {#verifying-who-is-picking-up}

체크아웃 화면에서는 누가 어린이를 픽업하는지 묻습니다:

- 가구의 **신뢰할 수 있는 픽업 사람들**은 사진과 관계가 있는 탭 가능한 카드로 나타납니다. 당신 앞에 있는 사람을 탭합니다.
- **가구 성인**도 사진 그리드에 나타납니다.
- **Not Authorized**로 표시된 사람은 어느 목록에도 나타나지 않습니다.
- **기타**를 사용하면 목록에 없는 사람의 이름(두 글자 이상)을 입력한 다음 **Check Out**(체크아웃)을 탭할 수 있습니다.

입력한 이름이 해당 가구에 대해 **Not Authorized**로 표시된 사람과 일치하면(일치 판단은 대소문자, 단어 순서, 작은 오타에 관대하며, 두 이름이 같은 문자로 쓰여 있다면 모든 문자 체계에서 작동합니다) 키오스크는 **Not authorized for pickup** 경고와 함께 체크아웃을 차단합니다: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* 직원은 그래도 진행하기 위해 **Override**를 선택할 수 있습니다. **Confirm checkout**을 누른 뒤에도 같은 경고가 나타날 수 있는데, B1이 그 시점에 가구의 현재 픽업 목록을 다시 확인하기 때문입니다. 이는 키오스크가 가족 정보를 불러온 뒤에 직원이 **Not Authorized**로 표시한 사람을 잡아냅니다. 재정의된 체크아웃의 출석 기록에는 픽업 인원이 "OVERRIDE: "와 입력한 이름, 그리고 이를 기록한 스테이션 또는 직원 계정의 ID로 표시되므로, 예외가 나중에도 드러납니다. 공용 스테이션은 누가 사용했는지 알 수 없으므로, 재정의를 누가 승인했는지 기록하는 교회 절차를 따르세요.

픽업 인원을 탭하면(또는 **Other**에 이름을 입력하고 **Check Out**을 탭하면) **Confirm pickup** 화면이 열립니다. 이 화면에는 선택한 어린이와 *Picking up — Name*(재정의 후에는 *Override • Picking up — Name*)이 표시됩니다. 이름이 눈앞의 사람과 맞는지 확인한 다음 **Confirm checkout**을 탭하거나, 돌아가려면 **Cancel**을 탭하세요. 키오스크는 **Checked out successfully**를 표시하고 시작 화면으로 돌아갑니다. Assisted Check-in 스테이션에서는 조회 화면, Checkout 스테이션에서는 코드 키패드로 돌아갑니다. 체크아웃 시각과 픽업 인원의 이름은 각 어린이의 출석 기록과 함께 저장되며, 직원은 B1 Admin에서 **Checked Out**과 **Picked Up By**로 볼 수 있습니다. [체크인 세부 정보](../../b1-admin/attendance/recording-attendance.md#check-in-details)를 참조하세요.

:::info
신뢰할 수 있는 픽업 사람과 권한이 없는 픽업 사람은 B1 Admin의 각 사람 페이지에서 교회 직원이 관리합니다. [체크인 안전](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people)을 참조하세요.
:::

## 부모에게 페이징 {#paging-a-parent}

예배 중에 부모가 필요하신가요? 기저귀 교체, 우는 아이? 키오스크에서는 더 이상 페이지를 보낼 수 없습니다. **Edit Attendance** 권한이 있는 직원은 B1 Admin의 [Live Check-in](../../b1-admin/attendance/live-check-in.md#paging-a-parent)에서 페이지를 보냅니다. 객실에서 어린이를 찾거나 **Recent families** 아래에서 찾은 다음 **Page parent**를 클릭하고, 메시지를 입력한 후 **Send page**를 클릭하세요.

## 라벨 재인쇄 {#reprinting-labels}

이름표나 픽업 라벨을 잃어버리거나 손상되었다면, Assisted Check-in 또는 Checkout 스테이션의 직원은 체크아웃 화면에서 가족의 라벨을 다시 인쇄할 수 있습니다. 보안 코드를 입력하거나(또는 이름으로 가족을 찾기), 라벨이 필요한 어린이가 체크되어 있는지 확인한 다음 **Reprint labels**를 탭하세요. 체크된 어린이의 라벨만 다시 인쇄됩니다. 재인쇄는 원래 체크인과 동일한 프린터, 라벨 템플릿, 보안 코드를 사용하며, 키오스크가 **Labels sent to printer**로 확인해 줍니다. 재인쇄는 누구도 체크아웃하지 않습니다.

Live Check-in에서 직원이 [어린이를 다른 객실로 옮긴](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) 다음에는, 이름표에 새 객실이 표시되도록 이 방법으로 어린이의 라벨을 다시 인쇄하세요. 가족의 그룹이 라벨을 인쇄하지 않는다면 **No labels to print.**라고 표시됩니다.

자녀가 서로 다른 시간에 체크인한 가족을 이름으로 찾으면, 각 라벨은 자신의 체크인에서 받은 코드를 그대로 유지합니다. 선택한 체크인 중 4자리 보안 코드가 없는 것이 하나라도 있으면 **Reprint labels**가 비활성화됩니다.

라벨을 보낼 수 없으면 **Labels need attention** 창에 **Retry printing** 또는 **Continue without printing**이 표시됩니다.

## 긴급 방송 {#emergency-broadcast}

특정 예배에 체크인한 모든 가구의 성인에게 문자를 보내는 긴급 방송은 키오스크의 관리 설정에서 B1 Admin의 [Live Check-in](../../b1-admin/attendance/live-check-in.md#emergency-broadcast)으로 옮겨졌습니다. 직원이 빠르게 접근할 수 있도록 체크인 데스크에 휴대폰이나 컴퓨터로 B1 Admin을 열어 두세요. 같은 페이지에는 얼려서 인쇄할 수 있는 [대피 명단](../../b1-admin/attendance/live-check-in.md#evacuation-roster)도 있습니다.

## 관련 기사

- [체크인 완료](./completing-checkin.md) - 보안 코드 및 픽업 라벨의 출처
- [체크인 안전](../../b1-admin/attendance/checkin-safety.md) - 용량, 비율, 픽업 사람 및 문자 공급자 요구사항 구성
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) — B1 Admin에서 부모 호출, 긴급 방송, 픽업 기록
- [프린터 설정](../getting-started/printer-setup.md) - 라벨 프린터 구성
- [관리 설정 및 키오스크 PIN](../getting-started/admin-settings.md) — Assisted Check-in 또는 Checkout 스테이션 모드 선택
