---
title: "문제 해결 및 오프라인 동작"
sidebar_label: "문제 해결"
description: "B1 Checkin 키오스크의 흔한 문제를 해결하세요. 예배가 없을 때, 검색이 실패할 때, 라벨이 인쇄되지 않을 때, 카메라 접근, 잊어버린 PIN, 그리고 인터넷 없이 키오스크가 할 수 있는 일과 할 수 없는 일을 다룹니다."
---

# 문제 해결 및 오프라인 동작

<div class="article-intro">

키오스크 문제 대부분은 세 가지 중 하나입니다. 태블릿의 인터넷 연결이 끊겼거나, 프린터에 연결할 수 없거나, B1 Admin에서 아직 설정되지 않은 항목이 있는 경우입니다. 이 페이지에서는 키오스크가 표시하는 메시지, 각 메시지의 의미, 그리고 해결 방법을 나열합니다.

</div>

## 키오스크에는 인터넷 연결이 필요합니다 {#the-kiosk-needs-an-internet-connection}

B1 Church Checkin은 모든 단계에서 ChurchApps 서버와 통신합니다. 예배를 불러오고, 가족을 검색하고, 체크인을 저장하고, 부모에게 문자를 보내는 작업이 모두 해당합니다. 오프라인일 때 체크인을 **대기열에 넣지 않습니다**. 예배 중에 Wi-Fi가 끊기면 연결이 복구될 때까지 가족은 체크인할 수 없으며, 연결이 끊긴 동안 누른 내용은 기록되지 않습니다.

키오스크는 원활하게 복구할 수 있도록 태블릿에 다음 항목을 보관합니다.

- **로그인 토큰**, 선택한 교회, 프린터, PIN, 스테이션 설정. 따라서 다시 시작해도 아무것도 묻지 않습니다.
- 교회 **로고, 색상, 대기 화면** 설정. 다시 연결하는 동안에도 올바르게 보입니다.
- 가장 최근에 내려받은 **라벨 템플릿**. 특정 로드에서 템플릿 다운로드가 실패해도 디자인이 적용된 라벨이 계속 인쇄됩니다.

연결 없이 태블릿이 시작되면 스플래시 화면은 로그인할 수 없으며 로그인 화면으로 돌아갑니다. 연결을 복구한 다음 비밀번호를 다시 입력하지 말고 앱을 다시 여세요. 저장된 로그인 정보는 태블릿에 그대로 있습니다.

## 시작 메시지 {#startup-messages}

스플래시 화면은 진행 상황을 표시합니다. **Initializing...**(초기화 중...), **Checking for updates...**(업데이트 확인 중...), **Downloading update...**(업데이트 다운로드 중...), **Logging in...**(로그인 중...), **Loading church data...**(교회 데이터 불러오는 중...)입니다.

- 앱은 시작할 때마다 무선(OTA) 업데이트를 확인하고, 계속하기 전에 설치합니다. 확인에 실패하면(예: 연결 없음) 이미 설치된 버전으로 계속 실행합니다.
- 저장된 로그인 정보가 더 이상 유효하지 않으면 키오스크는 [로그인 화면](./logging-in.md)으로 돌아갑니다.

## 키오스크 메시지와 조치 방법 {#messages-on-the-kiosk-and-what-to-do}

| 메시지 | 위치 | 원인과 해결 방법 |
|---|---|---|
| **No check-in access**(체크인 권한 없음) | 교회 선택 | 이 계정은 **Checkin** 또는 **Edit Attendance** 권한이 있는 교회가 없습니다. 관리자에게 **Settings > Roles**(설정 > 역할)에서 추가해 달라고 요청하세요. [체크인 키오스크 계정](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)을 참조하세요. 추가된 뒤 **Logout**을 탭하고 다시 로그인하세요. |
| **Couldn't load services.**(예배를 불러올 수 없습니다.) | 예배 화면 | 태블릿이 서버에 연결하지 못했습니다. Wi-Fi를 확인하고 **Try again**(다시 시도)을 탭하세요. |
| **No services set up yet**(아직 설정된 예배가 없습니다) | 예배 화면 | B1 Admin에 예배가 없습니다. [출석 설정 안내](../../b1-admin/attendance/setup.md)를 참조하세요. |
| **Check-in for this service opens ...**(이 예배의 체크인은 ... 에 열립니다) / **Check-in isn't open for this service right now.**(지금은 이 예배의 체크인이 열려 있지 않습니다.) | 예배 화면 | 모든 예배 시간에 [체크인 일정](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule)이 있고 모든 시간대가 닫혀 있습니다. 기다리거나, 다른 예배를 고르거나, 관리자에게 시간대를 넓혀 달라고 요청하세요. 태블릿의 시계와 시간대가 올바른지도 확인하세요. |
| **Unable to complete search. Please try again.**(검색을 완료할 수 없습니다. 다시 시도하세요.) | 검색 | 검색 요청이 실패했습니다. 연결을 확인하고 **Try again**을 탭하세요. |
| **No Matches Found**(일치하는 항목 없음) | 검색 | 입력한 숫자나 글자와 일치하는 사람이 없습니다. 다른 검색 방식을 시도하거나, B1 Admin에 가족을 추가하세요. 사용하도록 설정되어 있다면 처음 방문한 사람은 [손님으로 등록](../check-in/looking-up-members.md#registering-as-a-guest)할 수 있습니다. |
| **No household members found**(가족 구성원을 찾을 수 없음) | 가구 | 그 사람의 가구가 비어 있는 상태로 불러와졌습니다. B1 Admin에서 그 사람의 가구를 확인하세요. |
| **No groups available for this time**(이 시간에 사용할 수 있는 그룹 없음) | 그룹 선택 | 그 예배 시간에 연결된 그룹이 없습니다. [출석 설정](../../b1-admin/attendance/setup.md)을 참조하세요. |
| **Can't check in yet**(아직 체크인할 수 없음) | 체크인 완료 | 방이 가득 찼거나, 닫혔거나, 자원봉사자가 부족하거나, 시간대가 끝났습니다. **Change Rooms**(방 변경)를 탭하고 다른 방을 고르세요. [가득 찬 방과 자원봉사자 비율](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios)을 참조하세요. |
| **Something didn't go through -- please see a volunteer.**(완료되지 않았습니다. 자원봉사자에게 문의하세요.) | 체크인 완료 | 체크인이나 라벨 인쇄가 실패했습니다. 보통 연결이 끊겼기 때문입니다. 키오스크는 검색 화면으로 돌아갑니다. 가족을 다시 찾아 한 번 더 체크인하세요. 이미 저장된 사람은 **Already checked in**(이미 체크인됨)으로 표시됩니다. |
| **Couldn't add the guest. Please try again.**(손님을 추가할 수 없습니다. 다시 시도하세요.) | 손님 추가 | 사람 기록을 저장할 수 없습니다. 연결을 확인하고 **Add Guest**(손님 추가)를 다시 탭하세요. |
| **No active check-ins match that code.**(이 코드와 일치하는 활성 체크인이 없습니다.) | 스캔 / 체크아웃 | 오늘의 활성 체크인에서 그 코드를 찾지 못했습니다. [체크인 코드 스캔하기](../check-in/scanning-codes.md)를 참조하세요. |
| **No SMS provider configured**(연결된 SMS 제공자가 없음) | 보호자 호출 / 긴급 알림 | 교회에 연결된 문자 발송 제공자가 없습니다. [보호자 호출 및 긴급 알림](../../b1-admin/attendance/checkin-safety.md#page-a-parent-and-emergency-broadcast)을 참조하세요. |

## 라벨이 인쇄되지 않을 때 {#labels-are-not-printing}

1. 머리글 오른쪽 끝의 **프린터 상태 점**을 보세요. 초록색은 프린터가 준비되었다는 뜻이고, 빨간색은 오류를 보고했다는 뜻이며, 주황색은 아직 응답이 없다는 뜻입니다. 점이 전혀 없다면 이 태블릿에서 **No Printer**(프린터 없음)가 선택된 것입니다.
2. [프린터 설정](./printer-setup.md)을 여세요(점을 탭하거나, [관리자 설정](./admin-settings.md)의 **Change Printer**를 탭하세요). 그다음 **Test Print**(테스트 인쇄)를 탭하세요. 몇 초 안에 테스트 라벨이 인쇄되어야 합니다.
3. 테스트가 실패하면:
   - 프린터가 켜져 있고 태블릿과 **같은 Wi-Fi 네트워크**에 있는지 확인하세요. 키오스크는 USB나 블루투스가 아니라 네트워크를 통해 인쇄합니다.
   - **Rescan**(다시 검색)을 탭하세요. 프린터를 찾을 수 없으면 [IP 주소로 입력](./printer-setup.md#entering-a-printer-by-ip-address)하세요. 전원을 켤 때마다 공유기에서 새 주소를 받는 프린터는 다시 선택하기 전까지 인쇄되지 않으므로, 프린터에 고정 주소를 예약해 두세요.
   - Brother QL 프린터는 넣은 롤이 라벨 크기인 **DK-1201(1.1" x 3.5")**과 일치할 때만 인쇄합니다. 잘못된 롤은 아무 표시 없이 실패합니다.
   - 선택을 바꾼 뒤에는 **Save & Restart**(저장 후 다시 시작)를 탭하세요.
4. 프린터 설정 아래쪽의 **Diagnostics**(진단)를 펼치면 프린터 기록을 볼 수 있습니다. 각 인쇄 작업, 만들어진 라벨 수, 프린터 드라이버가 반환한 오류가 기록됩니다. 지원 담당자에게 기록을 보내려면 **Share**(공유)를, 새로 시작하려면 **Clear**(지우기)를 탭하세요.

체크인은 끝났는데 라벨이 나오지 않았고 가족이 이미 떠났다면, [담당자 스테이션](../check-in/checking-out.md#reprinting-labels)에서 체크아웃 화면의 보안 코드를 사용해 라벨을 다시 인쇄할 수 있습니다.

프린터는 작동하는데 체크인으로 **라벨이 전혀 나오지 않았다면**, 선택한 그룹에 **Print Nametag**(이름표 인쇄)나 **Parent Pickup**(보호자 인계)이 켜져 있지 않을 가능성이 큽니다. 이때 휴대폰 체크인 스캔에는 **You're checked in! No labels needed.**(체크인되었습니다! 라벨이 필요하지 않습니다.)가 표시됩니다. [라벨 인쇄](../check-in/completing-checkin.md#label-printing)를 참조하세요.

## 카메라 문제 {#camera-problems}

스캐너는 카메라 접근 권한이 필요합니다. 처음 열 때 태블릿이 권한을 요청하면 **Allow**(허용)를 탭하세요. 키오스크에 **Camera access is needed to scan check-in codes.**(체크인 코드를 스캔하려면 카메라 접근이 필요합니다.)가 표시되면 **Allow Camera**(카메라 허용)를 탭하세요. 이 버튼이 없다면 권한이 영구적으로 거부된 것입니다. 태블릿의 시스템 설정을 열고 B1 Checkin 앱을 찾아 거기에서 카메라를 허용하세요.

카메라 방향이 잘못되었다면 카메라 화면 모서리의 **flip**(뒤집기) 버튼을 탭하세요. 검색 스캐너는 **전면** 카메라로 시작하며(가족을 마주 보는 태블릿용), 체크아웃 스캐너는 **후면** 카메라로 시작합니다.

## 잊어버린 키오스크 PIN {#forgotten-kiosk-pin}

앱 안에서는 PIN을 재설정할 수 없습니다. 앱의 데이터를 지우거나 앱을 삭제했다가 다시 설치한 뒤, [로그인](./logging-in.md)하고 다시 설정하세요. [PIN으로 키오스크 보호하기](./admin-settings.md#protecting-the-kiosk-with-a-pin)를 참조하세요.

## 키오스크에 잘못된 예배, 교회, 브랜딩이 표시될 때 {#the-kiosk-shows-the-wrong-service-church-or-branding}

- **잘못된 예배** -- [관리자 설정](./admin-settings.md)을 열고 **Change Service**(예배 변경)를 탭하세요.
- **잘못된 교회** -- 관리자 설정에서 **Logout**을 탭하고, 로그인한 다음 올바른 교회를 고르세요.
- **이전 로고 또는 색상** -- **Change Service**를 탭하거나 앱을 다시 시작하여 키오스크가 테마를 다시 불러오게 하세요. [모양 변경 사항이 적용되는 시점](./kiosk-display.md#when-appearance-changes-take-effect)을 참조하세요.

## 도움 받기 {#getting-help}

문제가 발생하면 [support@churchapps.org](mailto:support@churchapps.org)로 앱 **버전 번호**(로그인 화면과 관리자 설정 화면 아래쪽에 표시됨), 태블릿 모델, 프린터 모델을 적어 보내세요. 인쇄와 관련된 문제라면 **Diagnostics** 기록의 사본도 함께 보내세요.

## 관련 문서 {#related-articles}

- [프린터 설정](./printer-setup.md)
- [관리자 설정 및 키오스크 PIN](./admin-settings.md)
- [체크인 완료하기](../check-in/completing-checkin.md)
- [체크인 안전](../../b1-admin/attendance/checkin-safety.md)
