---
title: "B1 Checkin 시작하기"
sidebar_label: "시작하기"
description: "iPad 또는 Android 태블릿에 B1 Checkin 키오스크 앱을 설정하세요. 설치, 로그인, 교회 선택, 라벨 프린터 연결, 관리 설정 잠금까지 안내합니다."
---

# B1 Church Checkin 시작하기

<div class="article-intro">

B1 Church Checkin 설정은 몇 분이면 완료됩니다. 이 섹션에서는 iPad 또는 Android 태블릿에 앱을 설치하고, ChurchApps 계정으로 로그인하며, 필요에 따라 네트워크 라벨 프린터를 설정하고, PIN으로 키오스크의 관리 설정을 보호하는 방법을 안내합니다.

</div>

## 준비 사항

- **iPad 또는 Android 태블릿** -- 키오스크 환경에는 10인치 태블릿이 가장 적합합니다. 앱은 세로 방향으로 실행됩니다.
- **체크인 접근 권한이 있는 ChurchApps 계정** -- B1 Admin 또는 다른 ChurchApps 제품에서 사용하는 이메일과 비밀번호이며, 교회에서 **Checkin** 권한이 있어야 합니다([체크인 키오스크 계정](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts) 참조).
- **Wi-Fi** -- 키오스크는 체크인할 때마다 인터넷 연결이 필요합니다. [문제 해결 및 오프라인 동작](./troubleshooting.md)을 참조하세요.
- **네트워크 라벨 프린터** (선택 사항) -- 같은 Wi-Fi 네트워크의 Brother QL, Zebra 또는 그 밖의 [지원되는 라벨 프린터](./printer-setup.md#supported-printers-and-labels)로, 이름 라벨과 부모 픽업 전표를 출력하는 데 사용합니다. 앱이 로컬 네트워크를 스캔하여 Brother QL과 Zebra 모델을 찾을 수 있습니다.

## 설치

1. 태블릿에서 앱 스토어를 엽니다. iPad에서는 [Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998), Android에서는 [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin), Fire 태블릿에서는 [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/)를 사용하세요.
2. **B1 Church Check-In**을 검색합니다.
3. **설치**(또는 **Get**)를 탭하고 다운로드가 완료될 때까지 기다립니다.
4. 앱을 엽니다. 초기화되고 업데이트를 확인하는 동안 스플래시 화면이 표시됩니다.

## 최초 설정

앱을 처음 실행하면 다음 단계를 거치게 됩니다.

1. **[로그인](./logging-in.md)** -- 이메일과 비밀번호를 입력하여 인증합니다(계정이 이중 인증을 사용한다면 인증 코드도 입력합니다).
2. **[교회 선택](./logging-in.md#selecting-your-church)** -- 이 키오스크가 서비스할 교회를 선택합니다.
3. **[키오스크 PIN 설정](./admin-settings.md#protecting-the-kiosk-with-a-pin)** -- 앱이 관리 설정을 잠그는 4~6자리 PIN을 요청하여, 가족이 키오스크 구성을 바꿀 수 없게 합니다.
4. **[프린터 설정](./printer-setup.md)** -- 숨겨진 관리 설정을 열고, 네트워크 프린터를 고른 뒤 테스트 출력을 실행합니다. 라벨이 필요 없다면 이 단계를 건너뛰세요.
5. **스테이션 모드 고르기** -- 키오스크를 **Self Check-in**(셀프 체크인)에 두거나, 자원봉사자가 운영하는 데스크를 위해 [직원 응대 체크인 또는 체크아웃](./admin-settings.md#self-service-and-manned-stations)으로 전환하세요. 선택적으로 [관리되는 스테이션으로 등록](./admin-settings.md#registering-a-managed-station)하면 직원 계정으로 실행되지 않습니다.
6. **[스테이션 진단 실행](./admin-settings.md#station-diagnostics)** -- 첫 예배 전에 연결, 카메라, 프린터를 확인하세요.

처음 로그인한 뒤 앱은 로그인 정보와 교회 선택을 저장합니다. 이후 실행 시에는 자동으로 예배 선택 화면으로 바로 이동합니다.

:::info
앱은 시작할 때마다 무선 업데이트를 확인합니다. 업데이트가 있으면 로그인 또는 예배 선택 화면에 도달하기 전에 자동으로 다운로드하여 적용됩니다.
:::

:::tip
키오스크를 설정하기 전에 교회 관리자가 B1 Admin에서 예배, 예배 시간 및 그룹을 구성했는지 확인하십시오. 자세한 내용은 [출석 설정 가이드](../../b1-admin/attendance/setup.md)를 참조하십시오.
:::

## 이 섹션의 내용

- [로그인](./logging-in.md) -- 로그인, 이중 인증 코드, 교회 선택, 자동 로그인, 개인정보 처리방침을 다룹니다.
- [프린터 설정](./printer-setup.md) -- 라벨 프린터를 찾고, 선택하고, 테스트하는 방법과 프린터 진단 로그 읽는 법을 다룹니다.
- [관리 설정 및 키오스크 PIN](./admin-settings.md) -- 숨겨진 관리 메뉴, 키오스크 PIN, 스테이션 모드, 관리되는 스테이션, 진단, 로그아웃을 다룹니다.
- [키오스크 화면, 대기 화면, 언어](./kiosk-display.md) -- 키오스크가 따르는 브랜딩, 화면 보호기, 언어 설정을 다룹니다.
- [문제 해결 및 오프라인 동작](./troubleshooting.md) -- 각 메시지의 의미와 연결이 없을 때 키오스크가 하는 일을 다룹니다.

## 다음 단계

키오스크 설정이 끝나면 [체크인 워크플로](../check-in/index.md)에서 전체 흐름을 알아보세요.
