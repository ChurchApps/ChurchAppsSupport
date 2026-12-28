---
title: "B1 Church Checkin에 로그인하기"
sidebar_label: "로그인"
description: "ChurchApps 계정으로 B1 Church Checkin 키오스크 앱에 로그인하고, 필요하면 이중 인증 코드를 입력하고, 교회를 선택하며, 체크인 태블릿의 자동 로그인을 이해하세요."
---

# 로그인

<div class="article-intro">

키오스크를 체크인에 사용하려면 먼저 교회에 접근 권한이 있는 ChurchApps 계정으로 로그인해야 합니다. 이 페이지에서는 처음 로그인하는 방법, 이중 인증 코드, 교회 선택, 자동 로그인 동작, 개인정보 처리방침 링크를 설명합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- iPad 또는 Android 태블릿에 B1 Church Checkin을 설치하세요 ([시작하기](./index.md) 참조)
- ChurchApps 계정의 이메일과 비밀번호를 준비하세요
- 계정에 교회의 **Checkin** 권한(또는 **Edit Attendance**)이 있어야 합니다. 관리자가 B1 Admin의 **설정 > 역할**에서 추가합니다. [체크인 키오스크 계정](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)을 참조하세요

</div>

## 처음 로그인하기

1. B1 Church Checkin 앱을 여세요. 스플래시 화면이 끝나면 B1 Church Checkin 로고가 있는 **Welcome Back**(다시 오신 것을 환영합니다) 로그인 카드가 나타납니다.
2. **Email** 칸에 **이메일 주소**를 입력하세요.
3. **Password** 칸에 **비밀번호**를 입력하세요. 눈 아이콘을 누르면 입력한 내용을 보이게 하거나 숨길 수 있습니다.
4. **Login**(로그인)을 누르세요.

앱이 자격 증명을 확인하고 로그인합니다. 칸이 비어 있거나 이메일 형식이 올바르지 않으면 **Please enter your email address**(이메일 주소를 입력하세요)와 같은 메시지가 칸 아래에 표시됩니다. 이메일 또는 비밀번호가 올바르지 않으면 **Login failed.**(로그인 실패) 배너가 나타나고 카드가 흔들립니다.

### 이중 인증 코드

계정에 [2단계 로그인](../../b1-admin/profile/managing-profile.md#two-factor-sign-in)이 켜져 있으면, 카드에 **Enter the 6-digit code from your authenticator app, or one of your backup codes.**(인증 앱의 6자리 코드 또는 백업 코드 중 하나를 입력하세요.)가 표시됩니다. **Code or backup code**(코드 또는 백업 코드) 칸에 코드를 입력하고 **Login**을 다시 누르세요. 잘못된 코드를 입력하면 **That code didn't work. Please try again.**(코드가 맞지 않습니다. 다시 시도하세요.)이 표시됩니다. 이메일과 비밀번호 칸으로 돌아가려면 **Back**(뒤로)을 누르세요.

이 코드는 처음 로그인할 때만 필요하며, 이후에는 키오스크가 로그인 상태를 유지합니다.

:::info
B1 Admin이나 다른 ChurchApps 제품에 사용하는 이메일과 비밀번호와 같습니다. 체크인 키오스크를 위해 별도의 계정을 만들 필요는 없지만, 많은 교회에서는 **Checkin** 권한만 있는 전용 키오스크 계정을 따로 만듭니다.
:::

### 개인정보 처리방침

**Login** 버튼 아래의 카드에는 **By logging in, I confirm that I have read the privacy policy**(로그인하면 개인정보 처리방침을 읽었음을 확인하는 것입니다)라고 적혀 있습니다. **privacy policy**(개인정보 처리방침)를 누르면 앱 안에서 ChurchApps 개인정보 처리방침이 열립니다. 로그인 화면으로 돌아가려면 뒤로 화살표를 누르세요. 앱 버전 번호는 카드 아래에 표시됩니다.

## 교회 선택하기 {#selecting-your-church}

로그인에 성공하면 **Select a Church**(교회 선택) 화면에 계정에 **Checkin** 또는 **Edit Attendance** 권한이 있는 교회 목록이 나타납니다. 다른 권한만 있는 교회는 목록에서 제외됩니다. 각 교회는 교회 이름과 로고(B1 Admin에서 설정한 경우)와 함께 표시됩니다.

- 계정이 **교회 하나**에만 연결되어 있어도 선택 화면이 표시됩니다. 해당 교회를 누르면 다음 단계로 넘어갑니다.
- 계정이 **여러 교회**에 연결되어 있으면, 이 키오스크가 서비스할 교회를 누르세요. 교회가 여덟 개를 넘으면 목록 위에 이름으로 거를 수 있는 **Search**(검색) 상자가 나타납니다.
- 조건에 맞는 교회가 **하나도 없으면** 화면에 **No check-in access**(체크인 접근 권한 없음)가 표시됩니다. *Your account needs the Check-in permission to run this kiosk. Ask your church admin to add it to one of your roles.*(이 키오스크를 사용하려면 계정에 체크인 권한이 필요합니다. 교회 관리자에게 역할 중 하나에 추가해 달라고 요청하세요.) **Logout**(로그아웃)을 누르고, 권한이 추가된 뒤 다시 로그인하세요.

교회를 선택하면 앱이 해당 교회의 로고와 화면 설정을 불러옵니다. 이 태블릿에 키오스크 PIN이 아직 없다면 **Set Admin PIN**(관리자 PIN 설정) 화면이 4~6자리 PIN을 만들라고 요청합니다([PIN으로 키오스크 보호하기](./admin-settings.md#protecting-the-kiosk-with-a-pin) 참고). 그 뒤 앱이 [예배 화면](../check-in/selecting-service.md)을 엽니다. 이후 모든 화면의 상단에 교회 로고가 표시됩니다. 자세한 내용은 [키오스크 화면, 대기 화면, 언어](./kiosk-display.md)를 참조하세요.

교회를 불러오지 못하면 **Couldn't load services.**(서비스를 불러올 수 없습니다.) 메시지가 나타납니다. 연결 상태를 확인한 뒤 교회를 다시 누르세요.

## 다음번 실행 시 자동 로그인

처음 로그인에 성공하면 앱은 태블릿에 보안 로그인 토큰과 선택한 교회를 저장합니다. 비밀번호는 저장하지 않습니다. 다음번 실행 시 스플래시 화면은 **Checking for updates...**(업데이트 확인 중...), **Logging in...**(로그인 중...), **Loading church data...**(교회 데이터 불러오는 중...)처럼 진행 상황을 보여 주며, 그다음 다음과 같이 동작합니다.

- 저장된 토큰으로 자동 로그인합니다.
- 저장된 교회를 복원하고 **서비스 화면**으로 바로 이동합니다(태블릿에 PIN이 없다면 먼저 **Set Admin PIN**(관리자 PIN 설정) 화면이 나타납니다).
- 로그인한 적은 있지만 교회를 고르지 않았다면 **교회 선택** 화면으로 돌아갑니다.
- 저장된 로그인 정보가 더 이상 유효하지 않거나 태블릿에 연결이 없으면 **로그인 화면**으로 돌아갑니다. 연결이 돌아오면 앱을 닫았다가 다시 열 때 보통 아무것도 다시 입력하지 않아도 로그인됩니다.

[관리되는 스테이션으로 등록된](./admin-settings.md#registering-a-managed-station) 태블릿은 직원 계정 대신 스테이션 등록으로 로그인합니다. B1 Admin에서 스테이션 등록이 취소되었다면 앱은 로그인 화면을 엽니다. 이 태블릿이 계속 스테이션으로 실행되어야 한다면 직원 계정으로 로그인한 뒤 태블릿을 다시 등록하세요.

:::tip
키오스크는 자동으로 로그인하므로 초기 설정 때 자격 증명을 한 번만 입력하면 됩니다. 이후에는 태블릿을 켜기만 하면 바로 사용할 수 있습니다.
:::

## 자체 B1 서버 사용하기 {#using-your-own-b1-server}

교회가 [자체 B1 서버를 운영](../../developer/deployment/docker.md)하지 않는다면 이 섹션은 건너뛰세요. 설정을 바꾸지 않으면 앱은 표준 ChurchApps 서버에 연결합니다.

1. 로그인 화면에서 로그인 카드 아래의 **Server**를 누르세요. 이미 로그인된 태블릿이라면 [관리 설정](./admin-settings.md)을 열고 **Server**를 누르세요.
2. **Server address**(서버 주소)를 입력하세요. 예: `https://church.example.org/api`. `https://`로 시작하는 주소여야 하며, 태블릿이 신뢰하는 인증서가 있어야 합니다. `https://`는 생략해도 되며, 사이트 주소만 입력하면 앱은 그 뒤에 `/api`를 붙인 주소도 시도합니다.
3. **Connect**를 누르세요. 앱은 그 주소에서 B1 서버가 응답하는지 확인합니다.
4. 태블릿이 로그인되어 있거나 아직 PIN이 있다면, *This station will sign out and clear its PIN and waiting lists.*(이 스테이션은 로그아웃되고 PIN과 대기 목록이 지워집니다.)라고 경고하는 **Change servers?**(서버를 바꾸시겠습니까?) 창이 나타납니다. 계속하려면 **Change server**를 누르세요.
5. 자체 서버의 계정으로 로그인하세요.

사용 중인 주소는 로그인 화면의 **Server** 옆에 표시됩니다. 되돌리려면 같은 화면을 열고 **Use the standard server**를 누르세요.

| 메시지 | 조치 방법 |
|---|---|
| **Enter a secure address, such as https://church.example.org/api** | 주소가 올바르지 않거나 `http://`로 시작합니다. |
| **Couldn't reach that address. Check the spelling and that the server is running.** | 응답이 없습니다. 주소, 서버, 태블릿의 Wi-Fi를 확인하세요. |
| **That address answered, but it isn't a B1 server.** | 웹사이트가 응답했지만 B1 API는 아닙니다. API 경로(보통 `/api`)를 포함하세요. |

:::info
- 자체 서버 주소를 사용하는 태블릿에서는 [손님 등록 QR 코드](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code)가 표시되지 않습니다. 앱이 회원 사이트 주소를 알지 못하기 때문입니다. 자원봉사자는 여전히 키오스크에서 [손님 추가](../check-in/adding-guests.md)를 할 수 있습니다.
- **Server**가 보이지 않으면 앱 스토어에서 B1 Church Checkin을 업데이트하세요.
:::

## 관리자 설정

관리 설정은 헤더의 교회 로고 뒤에 숨겨져 있습니다. **교회 로고**를 빠르게 연속으로 **일곱 번** 누르고, 키오스크 PIN이 설정되어 있으면 PIN을 입력하세요. 거기서 스테이션 모드(Self Check-in, Assisted Check-in, Checkout)를 고르고, 서비스나 프린터를 바꾸고, 스테이션 진단을 실행하고, PIN을 바꾸고, 스캐너 카메라를 고르고, 스캐너에서 시작하고, 태블릿을 관리되는 스테이션으로 등록하고, 서버를 바꾸거나 로그아웃할 수 있습니다. 모든 옵션은 [관리 설정 및 키오스크 PIN](./admin-settings.md)을 참조하세요.

:::warning
로그아웃하면 저장된 로그인 정보, 교회 선택, 키오스크 PIN이 지워집니다. 키오스크를 다시 사용하려면 이메일과 비밀번호를 다시 입력해야 합니다. 계정을 바꾸거나 키오스크를 다시 설정해야 할 때만 로그아웃하세요.
:::

## 다음 단계

로그인한 후에는 [프린터를 설정](./printer-setup.md)하거나, [키오스크 PIN을 설정](./admin-settings.md#protecting-the-kiosk-with-a-pin)하거나, 바로 [체크인 작업 흐름](../check-in/index.md)으로 이동할 수 있습니다.

## 관련 문서

- [관리 설정 및 키오스크 PIN](./admin-settings.md)
- [체크인 키오스크 계정](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [문제 해결 및 오프라인 동작](./troubleshooting.md)
