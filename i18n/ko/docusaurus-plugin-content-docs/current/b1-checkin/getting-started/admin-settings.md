---
title: "관리자 설정 및 키오스크 PIN"
sidebar_label: "관리자 설정"
description: "B1 Checkin 키오스크에서 숨겨진 관리 설정을 열고, PIN으로 보호하고, 셀프 체크인, 직원 응대 체크인, 체크아웃 모드 중에서 고르고, 관리되는 스테이션을 등록하고, 스테이션 진단을 실행하고, 태블릿을 로그아웃하세요."
---

# 관리자 설정 및 키오스크 PIN

<div class="article-intro">

모든 B1 Church Checkin 태블릿에는 이를 관리하는 자원봉사자나 직원을 위한 숨겨진 **관리자 설정** 화면이 있습니다. 여기에서 스테이션 모드를 고르고, 예배나 프린터를 바꾸고, 스테이션을 테스트하고, PIN으로 키오스크를 보호하고, 스캐너 카메라를 고르고, 태블릿이 카메라 스캐너에서 시작하도록 하고, 관리되는 스테이션으로 등록하거나, 로그아웃할 수 있습니다. 이 설정은 태블릿 자체에 저장되므로, 키오스크마다 다르게 구성할 수 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 키오스크에 [로그인](./logging-in.md)하고 교회를 선택하세요
- 키오스크 PIN을 알고 있어야 합니다. 앱 안에서는 재설정할 방법이 없습니다.

</div>

## 관리자 설정 열기 {#opening-admin-settings}

관리자 설정은 키오스크를 사용하는 가족이 구성을 바꾸지 못하도록 일부러 숨겨져 있습니다.

1. 머리글의 **교회 로고**를 빠르게 **일곱 번** 탭하세요. 2초 이상 멈추면 횟수가 처음부터 다시 셉니다. 이 동작은 교회를 선택한 뒤에만 작동합니다.
2. 키오스크 PIN이 설정되어 있으면 **Enter Admin PIN**(관리자 PIN 입력) 창이 나타납니다. 숫자 키패드로 PIN을 입력하고 **OK**를 탭하세요.
3. **Admin Settings**(관리자 설정) 화면이 열립니다.

화면 아래의 **Back to Kiosk**(키오스크로 돌아가기)를 탭하면 나갑니다. 키오스크는 진행 중인 가족 정보를 지우고, 스테이션 모드에 맞는 시작 화면(조회 화면, 또는 체크아웃 스테이션이라면 체크아웃 키패드)으로 돌아갑니다. 아직 예배를 고르지 않았다면 예배 화면으로 돌아갑니다.

:::tip
예배를 선택하면 머리글 오른쪽 끝에 작은 프린터 상태 표시가 나타납니다. 이를 탭하면 [프린터 설정](./printer-setup.md)이 바로 열리며, PIN이 설정되어 있다면 PIN 입력 창이 먼저 나타납니다. [머리글의 프린터 상태](./printer-setup.md#the-printer-status-dot)를 참고하세요.
:::

## 관리자 설정 항목 {#the-admin-settings-options}

이 화면은 두 부분으로 나뉩니다. 위쪽은 **Station mode**(스테이션 모드)이고, 그 아래는 **Device settings**(기기 설정)입니다.

| 항목 | 기능 |
|---|---|
| **Station mode**(스테이션 모드) | **Self Check-in**(셀프 체크인), **Assisted Check-in**(직원 응대 체크인), **Checkout**(체크아웃) 중에서 고르세요. [스테이션 모드](#self-service-and-manned-stations)를 참고하세요. |
| **Change Service**(예배 변경) | [예배 화면](../check-in/selecting-service.md)으로 돌아가 이 키오스크에서 다른 예배를 고를 수 있습니다. |
| **Change Printer**(프린터 변경) | [프린터 설정](./printer-setup.md)을 열어 라벨 프린터를 검색하고, 선택하고, 테스트합니다. |
| **Station diagnostics**(스테이션 진단) | 연결, 예배, 카메라, 프린터를 확인합니다. [스테이션 진단](#station-diagnostics)을 참고하세요. |
| **Set Admin PIN**(관리자 PIN 설정) / **Change Admin PIN**(관리자 PIN 변경) | 관리자 설정을 보호하는 PIN을 만들거나 바꿉니다. [PIN으로 키오스크 보호하기](#protecting-the-kiosk-with-a-pin)를 참조하세요. |
| **Scanner camera**(스캐너 카메라) | **Front**(전면) 또는 **Rear**(후면)를 표시합니다. 탭하면 코드 스캐너가 열릴 카메라를 바꿉니다. 전면 카메라가 기본값이며, 가족을 마주 보는 태블릿에 맞습니다. |
| **Start on scanner**(스캐너에서 시작) | 전환 스위치입니다. 키패드 대신 카메라 스캐너를 열고, 체크인할 때마다 스캐너로 돌아갑니다. 체크아웃 모드에서는 표시되지 않습니다. [스캐너에서 시작하기](../check-in/scanning-codes.md#starting-on-the-scanner)를 참조하세요. |
| **Register station**(스테이션 등록) | 이 태블릿을 자체 기기 로그인을 가진 관리되는 스테이션으로 바꿉니다. 태블릿이 등록되기 전까지만 표시됩니다. [관리되는 스테이션 등록하기](#registering-a-managed-station)를 참조하세요. |
| **Server** | **Standard server**(표준 서버)를 표시하거나, 교회 자체 B1 서버의 주소를 표시합니다. 교회가 자체 서버를 운영하는 경우에만 변경하세요. 변경하면 태블릿에서 로그아웃됩니다. [자체 B1 서버 사용하기](./logging-in.md#using-your-own-b1-server)를 참고하세요. |
| **Logout**(로그아웃) | 태블릿을 로그아웃합니다. [로그아웃하기](#logging-out)를 참조하세요. |

앱 버전 번호는 화면 아래쪽에 표시됩니다. 지원팀에 연락할 때 필요하므로 알아 두세요.

:::info
**Emergency broadcast**(긴급 알림) 기능은 키오스크에서 옮겨졌습니다. 이제 직원은 B1 Admin의 [실시간 체크인](../../b1-admin/attendance/live-check-in.md)에서 긴급 알림과 보호자 호출을 보냅니다.
:::

## PIN으로 키오스크 보호하기 {#protecting-the-kiosk-with-a-pin}

키오스크는 설정 과정에서 PIN을 요청합니다. [교회를 선택](./logging-in.md#selecting-your-church)한 직후, 그리고 PIN이 없는 태블릿에서 앱이 시작될 때마다 예배 화면이 열리기 전에 **Set Admin PIN**(관리자 PIN 설정) 화면이 *Create a 4-6 digit PIN to protect admin settings*(관리자 설정을 보호할 4~6자리 PIN을 만드세요)라고 묻습니다.

### PIN 설정하기 {#setting-a-pin}

1. **Set Admin PIN**(관리자 PIN 설정) 화면에서(또는 관리자 설정의 **Set Admin PIN**에서), **Enter a PIN**(PIN 입력) 아래의 숫자 키패드로 **4~6자리 숫자**를 입력하세요. 입력하면 키패드 위의 원 여섯 개가 채워집니다. 마지막 두 개는 선택 사항이므로 점선으로 표시됩니다. **Continue**(계속)를 탭하세요. 네 자리보다 짧으면 **PIN must be at least 4 digits**(PIN은 최소 4자리여야 합니다)가 표시됩니다.
2. **Confirm your PIN**(PIN 확인) 아래에 같은 숫자를 다시 입력하고 **Confirm your PIN**을 탭하세요. 두 입력이 다르면 **PINs do not match. Please try again.**(PIN이 일치하지 않습니다. 다시 시도하세요.)이 표시되고 두 번째 입력이 지워집니다.

PIN은 바로 적용됩니다. 이제부터 일곱 번 탭하는 동작과 머리글의 프린터 표시 모두 PIN을 묻습니다.

### PIN 변경하기 {#changing-the-pin}

1. 관리자 설정을 열고(현재 PIN 입력) **Change Admin PIN**을 탭하세요.
2. **current PIN**(현재 PIN)을 입력하고 **OK**를 탭하세요.
3. **new PIN**(새 PIN)을 입력하고 **Continue**를 탭한 다음 확인하세요.

### 잘못된 PIN과 잠금 {#wrong-pin-and-lockout}

잘못 입력할 때마다 **Incorrect PIN. Please try again.**(PIN이 잘못되었습니다. 다시 시도하세요.)과 남은 시도 횟수가 표시됩니다. 잘못 입력한 횟수가 **세 번**이면 키패드가 **30초** 동안 잠기며, 카운트다운과 함께 **Too many failed attempts. Please wait.**(실패 횟수가 너무 많습니다. 잠시 기다리세요.)가 표시됩니다. 잠금이 끝나거나 올바른 PIN을 입력하면 횟수가 초기화됩니다.

:::warning
"PIN 찾기" 옵션은 없습니다. PIN은 태블릿에만 저장되므로, 아무도 기억하지 못하면 관리자 설정에 다시 들어갈 방법은 앱의 데이터를 지우거나 앱을 삭제했다가 다시 설치하는 것뿐입니다. 그 다음 [로그인](./logging-in.md)하고 키오스크를 다시 설정하세요. PIN은 체크인 팀이 찾을 수 있는 곳에 적어 두세요.
:::

### PIN 제거하기 {#removing-the-pin}

PIN만 따로 제거할 수는 없습니다. [로그아웃](#logging-out)하면 교회 선택과 함께 PIN도 지워지며, 다시 로그인하고 교회를 선택한 뒤에는 키오스크가 새 PIN을 묻습니다.

## 스테이션 모드 {#self-service-and-manned-stations}

**Station mode**(스테이션 모드) 아래에서 세 가지 모드 중 하나를 탭하세요. 이 선택은 이 태블릿에만 적용되며 재시작 후에도 유지됩니다.

| 모드 | 태블릿에 표시되는 문구 | 스테이션의 기능 |
|---|---|---|
| **Self Check-in**(셀프 체크인) | *가족이 직접 체크인하고 라벨을 출력합니다.* | 기본값입니다. 가족이 검색하거나 스캔하고, 방을 고르고, 라벨을 직접 출력합니다. 이 스테이션에는 체크아웃이 없습니다. |
| **Assisted Check-in**(직원 응대 체크인) | *가족을 돕고, 도착 대기 중인 사람을 관리하고, 픽업을 처리합니다.* | 자원봉사자가 서 있는 데스크용입니다. 체크아웃 도구, 프로필 편집, 대기 목록(아래 참고)을 추가합니다. |
| **Checkout**(체크아웃) | *픽업을 확인하고 코드 키패드로 돌아갑니다.* | 픽업 전용 데스크입니다. 스테이션은 조회 화면 대신 [체크아웃](../check-in/checking-out.md) 코드 키패드를 열고, 픽업할 때마다 그 화면으로 돌아갑니다. 사람을 체크인할 수는 없습니다. |

**Assisted Check-in**(직원 응대 체크인)에는 다음 도구가 추가됩니다:

- [구성원 찾기 화면](../check-in/looking-up-members.md)의 **Check out**(체크아웃) 버튼으로, 보안 코드 입력, 스캔, 이름이나 전화번호 검색을 갖춘 [체크아웃 흐름](../check-in/checking-out.md)을 엽니다.
- 각 가족 구성원 카드의 **연필 아이콘**으로 [사람 프로필 편집](../check-in/household-review.md#editing-a-profile-manned-stations)(이름, 생년월일, 휴대폰 번호, 이메일, 이름표 메모)을 합니다. 등록된 스테이션에는 연필 아이콘이 표시되지 않습니다.
- 체크아웃 화면의 **Reprint labels**(라벨 재인쇄) 버튼.
- **Arrival list**(도착 목록). 키오스크가 서버에 접속할 수 없을 때 도착하는 가족을 위한 대기 목록입니다. [오프라인 중 대기 목록 유지하기](./troubleshooting.md#keeping-a-waiting-list-during-an-outage)를 참고하세요.

**Checkout**(체크아웃) 스테이션에도 체크아웃, 라벨 재인쇄, 스캔, 이름 검색 기능이 있습니다. 사람을 체크인하지 않으므로 예배의 체크인 일정을 무시하며, 모든 예배 시간의 체크인 기간이 닫혀 있어도 열립니다.

:::tip
흔한 구성은 로비에 셀프 체크인 키오스크를 한두 대 두고, 어린이 데스크에 질문과 분실 라벨 처리를 위한 직원 응대 체크인 스테이션을 하나 두며, 픽업 시간에는 교실 문 옆에 체크아웃 스테이션을 두는 것입니다.
:::

[등록](#registering-a-managed-station)된 태블릿은 모드를 B1 Admin에서 관리하므로, 태블릿의 모드 옵션은 회색으로 비활성화됩니다. 화면에는 **Managed in B1Admin**(B1Admin에서 관리됨)과 스테이션 이름이 표시됩니다.

## 스테이션 진단 {#station-diagnostics}

스테이션을 체크인 시작 전에 테스트하려면 **Station diagnostics**(스테이션 진단)를 탭하세요. 이 화면은 다음을 확인합니다:

- **Membership API**와 **Attendance API** -- 연결되면 **Connected**(연결됨)가 표시됩니다. 태블릿이 서버에 연결하지 못하거나 계정에 권한이 없으면 **Check connection or permissions**(연결 또는 권한 확인)가 표시됩니다. **Run checks again**(다시 확인)을 탭하면 반복합니다.
- **Service** -- 선택한 예배 시간들의 이름, 또는 **Select a service**(예배 선택).
- **Camera** -- **Test camera**(카메라 테스트)를 탭하면 선택한 스캐너 카메라의 미리보기가 열립니다. **Preview opened**(미리보기 열림), **Permission denied**(권한 거부됨), **Camera unavailable**(카메라 사용 불가) 중 하나가 표시됩니다.
- **Label printer** -- 선택한 프린터 모델, 또는 **No printer selected**(선택된 프린터 없음). **Print test label**(테스트 라벨 인쇄)을 탭하면 짧은 테스트 라벨이 인쇄됩니다. 그다음 라벨 자체를 확인하세요. **Driver confirmed · check label**(드라이버 확인됨 · 라벨 확인)은 프린터가 라벨을 받았다는 뜻입니다. 웹 브라우저에서는 이 행에 **Requires the native app**(네이티브 앱 필요)이 표시됩니다.

## 관리되는 스테이션 등록하기 {#registering-a-managed-station}

기본적으로 키오스크는 로그인한 직원 계정으로 계속 실행되며, 그 계정의 권한이 허용하는 모든 작업을 할 수 있습니다. 태블릿을 등록하면 그 직원 로그인을 대신하여, 스테이션 모드가 허용하는 키오스크 작업만 할 수 있는 자체 기기 로그인을 사용합니다. 등록된 스테이션은 B1 Admin의 [실시간 체크인](../../b1-admin/attendance/live-check-in.md#stations)에 있는 **Stations**(스테이션) 탭에서 목록을 보고, 이름을 바꾸고, 모드를 전환하고, 등록을 취소할 수 있습니다.

스테이션을 등록하려면 키오스크에 로그인한 계정에 **Edit Church Settings**(교회 설정 편집) 권한이 있어야 합니다.

1. 진행 중인 체크인을 모두 마치고 대기 목록을 비우세요.
2. **Station mode**(스테이션 모드)에서 이 스테이션이 사용할 모드를 고르세요.
3. **Register station**(스테이션 등록)을 탭하세요.
4. **Station name**(스테이션 이름)을 입력하세요(최대 60자, 예: "Nursery checkout"). 그다음 **Register device**(기기 등록)를 탭하세요.

키오스크는 직원 로그인을 스테이션 자체 로그인으로 바꾸고 시작 화면으로 돌아갑니다. 등록에 실패하면 **Registration failed. Check the connection and Settings Edit permission.**(등록 실패. 연결과 설정 편집 권한을 확인하세요.)이 표시됩니다.

등록한 뒤:

- 네이티브 앱은 재시작 후에도 등록을 유지하고 자동으로 그 등록으로 로그인합니다. 웹 브라우저에서는 등록이 페이지를 다시 불러올 때까지만 유지됩니다.
- 스테이션은 약 15초마다 서버에 확인합니다. B1 Admin에서 누군가 스테이션의 모드를 바꾸면, 스테이션은 화면의 가족 정보를 지우고 새 모드의 시작 화면으로 전환합니다. 등록이 취소되면 로그아웃하고 로그인 화면으로 돌아갑니다.
- 스테이션은 모드가 허용하는 대로 가족을 조회하고, 체크인하고, 손님을 추가하고, 픽업을 기록할 수 있지만, 프로필은 편집할 수 없습니다.
- 태블릿에서 직원 계정으로 다시 로그인하면 태블릿에서 스테이션 등록이 제거됩니다. 목록에 남지 않도록 B1 Admin에서 이전 등록을 취소하세요.

:::warning
등록된 태블릿에서 로그아웃해도 서버의 등록은 취소되지 않습니다. 태블릿을 폐기하거나 교체할 때는 실시간 체크인의 **Stations** 탭에서 등록을 취소하세요.
:::

## 스캐너에서 시작하기 {#starting-on-the-scanner}

대부분의 가족이 먼저 [휴대폰으로 체크인](../../b1-church/checkin/self-checkin.md)하고 라벨만 인쇄하면 되는 스테이션에서는 **Start on scanner**(스캐너에서 시작)를 켜세요. 구성원 찾기 화면이 바로 카메라 스캐너로 열리며, 각 가족의 라벨이 인쇄된 뒤에도 스캐너 화면에 머뭅니다. 자세한 내용은 [체크인 코드 스캔하기](../check-in/scanning-codes.md#starting-on-the-scanner)를 참조하세요.

## 로그아웃하기 {#logging-out}

1. 관리자 설정을 열고 **Logout**(로그아웃)을 탭하세요.
2. 창에 **Are you sure you want to logout?**(정말 로그아웃하시겠습니까?)라고 묻고, *Signing out clears your waiting lists on this station for all services. Complete any pending check-ins first.*(로그아웃하면 이 스테이션의 모든 예배에 대한 대기 목록이 지워집니다. 먼저 진행 중인 체크인을 완료하세요.)라고 경고합니다. 로그아웃하려면 **Logout**을, 로그인 상태를 유지하려면 **Cancel**(취소)을 탭하세요.

로그아웃하면 저장된 로그인 정보(또는 스테이션 등록), 교회 선택, 키오스크 PIN, 모든 대기 목록이 지워지고, 스테이션 모드가 **Self Check-in**(셀프 체크인)으로 재설정된 뒤 [로그인 화면](./logging-in.md)으로 돌아갑니다. 프린터 선택, **Scanner camera**(스캐너 카메라), **Start on scanner**(스캐너에서 시작), **Server**(서버) 설정은 태블릿에 그대로 남으므로, 다시 로그인한 뒤 프린터를 다시 설정할 필요는 없습니다.

:::warning
계정이나 교회를 바꿔야 할 때만 로그아웃하세요. 로그아웃한 키오스크는 누구든 체크인하기 전에 계정 이메일, 비밀번호, 2단계 인증 코드(있는 경우)가 필요합니다.
:::

## 태블릿에 저장되는 정보 {#what-is-stored-on-the-tablet}

| 항목 | 설정 위치 | 지워지는 시점 |
|---|---|---|
| 로그인 토큰(비밀번호가 아님), 또는 스테이션 등록 | [로그인](./logging-in.md) 또는 **Register station**(스테이션 등록) | 로그아웃 |
| 선택한 교회와 로고 | 교회 선택 | 로그아웃 |
| 키오스크 PIN과 잠금 | 관리자 설정 | 로그아웃 |
| 스테이션 모드 | 관리자 설정(등록된 스테이션은 B1 Admin) | 로그아웃하면 셀프 체크인으로 재설정됨 |
| 대기 목록(전화번호 끝 4자리만, 최대 2시간) | 직원 응대 체크인 스테이션의 도착 목록 | 각 항목 삭제, 만료, 또는 로그아웃 |
| 선택한 프린터 | [프린터 설정](./printer-setup.md) | **No Printer**(프린터 없음) 선택 |
| 스캐너 카메라, 스캐너에서 시작 | 관리자 설정 | 설정을 변경할 때 |
| 교회가 자체 서버를 운영하는 경우 서버 주소 | 로그인 화면 또는 관리 설정 | **Use the standard server**(표준 서버 사용) |
| 캐시된 라벨 템플릿과 키오스크 테마 | 자동으로 다운로드 | 매번 불러올 때 새로 고침 |

## 관련 문서 {#related-articles}

- [로그인](./logging-in.md) -- 로그인하고 교회 선택하기
- [프린터 설정](./printer-setup.md) -- 라벨 프린터 선택 및 테스트하기
- [체크아웃 및 어린이 안전](../check-in/checking-out.md) -- 직원 응대 체크인 및 체크아웃 스테이션 도구
- [실시간 체크인](../../b1-admin/attendance/live-check-in.md) -- B1 Admin에서 교실을 감독하고 등록된 스테이션을 관리
- [키오스크 화면, 대기 화면 및 언어](./kiosk-display.md) -- 이 키오스크가 따르는 교회 전체 설정
