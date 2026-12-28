---
title: "WhatsApp 문자 보내기"
description: "WhatsApp으로 B1 문자를 보내세요. 교회 자체 번호를 연결하고, Meta가 승인한 메시지 템플릿을 받고, 발송이 SMS와 어떻게 다른지 알아보세요."
---

# WhatsApp 문자 보내기

<div class="article-intro">

구성원이 SMS 대신 WhatsApp을 사용한다면, 교회의 문자 제공업체로 WhatsApp을 선택할 수 있습니다. 그러면 그룹 문자와 개인 문자, 알림, 봉사 요청, 워크플로 문자, 체크인 메시지가 교회 자체의 WhatsApp 번호에서 발송됩니다. 설정은 일부는 B1 Admin에서, 일부는 WhatsApp을 소유한 회사인 Meta의 웹사이트에서 진행됩니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- SMS나 음성 통화를 받을 수 있고 **WhatsApp에서 사용 중이 아닌** 교회 전화번호. 이미 WhatsApp에 등록된 번호는 먼저 그곳에서 삭제해야 하며, B1에 연결된 동안에는 WhatsApp 또는 WhatsApp Business 앱에서 사용할 수 없습니다.
- 설정을 맡을 사람의 Facebook 계정
- Meta의 메시지 요금을 결제할 결제 카드
- 앱을 게시할 때 Meta가 요구하는 교회 개인정보 처리방침의 웹 주소
- 교회 설정을 편집하고 문자를 보낼 수 있는 B1 Admin 사용자
- 메시지를 보낼 사람들의 허락([허락 받기](#getting-permission) 참고)

</div>

## WhatsApp과 SMS의 차이 {#how-whatsapp-differs-from-sms}

- **Meta가 문구를 먼저 승인합니다.** B1은 모든 WhatsApp 메시지를 Meta가 검토한 문구인 **템플릿**으로 보냅니다. 템플릿에는 매번 채워 넣는 빈칸이 있을 수 있습니다. B1은 제출할 수 있는 일반 템플릿 두 개를 제공하므로, 직접 문구를 쓰지 않아도 시작할 수 있습니다.
- **Meta는 교회에 직접 요금을 청구합니다.** 요금은 메시지의 종류와 수신자의 국가에 따라 다릅니다. 일반 공지를 포함한 마케팅 메시지는 보통 알림 같은 유틸리티 메시지보다 비쌉니다. [Meta 요금](https://business.whatsapp.com/products/platform-pricing)을 참고하세요.
- **새 계정에는 일일 한도가 있습니다.** 24시간 동안 최대 250명의 서로 다른 사람에게 메시지를 시작할 수 있습니다. Meta에 조직을 인증하면 한도를 2,000명으로 올릴 수 있습니다.
- **전달이 보장되지 않습니다.** Meta는 한 사람이 받는 마케팅 메시지 수를 제한할 수 있으며, 미국 번호로는 전달하지 않습니다.
- **메시지가 더 짧습니다.** 직접 작성한 메시지는 최대 900자까지 가능하며, 줄바꿈은 제거됩니다.

## Meta 계정 설정하기 {#set-up-your-meta-account}

작업하는 동안 개인 메모를 열어 두세요. B1에 필요한 값 세 가지를 모으게 됩니다. **access token**(액세스 토큰), **WhatsApp Business Account ID**, 그리고 **phone number ID**(전화번호 ID)입니다.

:::info
Meta는 화면을 자주 바꾸므로, 버튼 이름이 여기 보이는 것과 조금 다를 수 있습니다. Meta의 [시작 가이드](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started)에 최신 단계가 있습니다.
:::

### 1. Meta 앱 만들기 {#create-a-meta-app}

1. [Meta App Dashboard](https://developers.facebook.com/apps/)로 가서 로그인한 다음 **Create App**을 클릭하세요.
2. 교회 이름과 같은 이름과 연락처 이메일을 입력하세요.
3. **Connect with customers through WhatsApp**을 고르고 **Next**를 클릭하세요.
4. 교회의 비즈니스 포트폴리오를 고르세요. 아직 없다면 새로 만드세요.
5. 남은 화면을 마치고 **Create app**을 클릭하세요.
6. **Start using the API**를 클릭하세요. **API Setup**에서 계정을 고르거나 **Create a WhatsApp Business account**를 클릭하세요.
7. 계정의 ID를 복사하세요. 이것이 **WhatsApp Business Account ID**입니다. Meta는 일부 화면에서 이를 **Messaging account ID**라고 부릅니다.

### 2. 전화번호 추가하기 {#add-your-phone-number}

1. **API Setup**에서 교회 전화번호를 추가하세요. Meta는 테스트 번호도 주지만, B1에서는 그 번호를 쓰지 마세요.
2. 표시 이름으로 교회 이름을 입력하세요. 사람들이 WhatsApp에서 보게 되는 이름입니다.
3. Meta가 SMS 또는 음성 통화로 번호에 보낸 코드를 입력하세요.
4. **From** 목록에서 번호를 고르고 **Phone number ID**를 복사하세요. 전화번호 자체가 아니라 긴 ID입니다.
5. [WhatsApp Manager](https://business.facebook.com/wa/manage/home/)에서 계정에 결제 방법을 추가하세요.

### 3. 영구 액세스 토큰 만들기 {#create-a-permanent-access-token}

**API Setup**이 제공하는 토큰은 테스트용이며 곧 작동을 멈춥니다. 대신 영구 토큰을 만드세요:

1. [Meta Business Settings](https://business.facebook.com/settings/)를 열고 **System users**를 클릭하세요.
2. **Add**를 클릭하고 *B1* 같은 이름을 입력한 다음 **Admin** 역할을 고르세요.
3. 새 시스템 사용자를 고르고 **Assign assets**를 클릭하세요.
4. 앱을 고르고 **Manage app**을 켜세요. 그다음 WhatsApp 계정을 고르고 전체 제어를 켜세요. Meta가 WhatsApp 계정과 Messaging 계정을 따로 나열하면, 두 계정 모두에 이 작업을 하세요.
5. **Assign assets**를 클릭하세요. 변경 사항이 나타나기까지 몇 분 걸릴 수 있습니다.
6. **Generate token**을 클릭하고 앱을 고른 다음, 만료되지 않는 토큰 옵션을 고르세요.
7. **whatsapp_business_messaging** 및 **whatsapp_business_management** 권한을 고르세요.
8. **Generate token**을 클릭하고 토큰을 복사하세요.

:::warning
이 토큰을 가진 사람은 교회가 비용을 내는 메시지를 보낼 수 있습니다. 이메일로 보내거나 채팅에 공유하지 마세요.
:::

## B1 Admin에서 WhatsApp 연결하기 {#connect-whatsapp-in-b1-admin}

1. **Settings** 페이지에서 왼쪽 목록의 **Texting**을 클릭한 다음, **Texting** 섹션에서 **Edit**를 클릭하세요.
2. **Provider**를 **WhatsApp**으로 설정하세요.
3. **Access Token**, **WhatsApp Business Account ID**, **Phone Number ID**를 입력하세요.
4. **Save**를 클릭하세요.

저장하면 이전 문자 제공업체가 대체됩니다. 나중에 그 제공업체로 돌아가려면 키를 다시 입력해야 합니다.

### 번호 등록하기 {#register-the-number}

Meta는 번호가 등록되기 전에는 그 번호에서 메시지를 보내지 않습니다. [전화번호 추가하기](#add-your-phone-number)에서 설명한 대로 먼저 Meta에서 번호를 추가하고 인증하세요.

1. WhatsApp 정보를 저장한 뒤, **Edit**로 **Texting** 섹션을 다시 여세요. 번호, 표시 이름, 그리고 **Connected**(연결됨) 또는 **Not connected**(연결되지 않음) 여부를 보여 주는 **WhatsApp number**를 찾으세요.
2. **Not connected**라면 **6-digit PIN**(6자리 PIN)을 입력하세요. 번호에 이미 2단계 인증 PIN이 있다면 그것을 입력하세요. 아니라면 새 PIN을 고르세요. 그것이 번호의 PIN이 됩니다.
3. **Register number**를 클릭하세요. 성공하면 *The number is registered with Meta.*(번호가 Meta에 등록되었습니다.)가 표시됩니다.

B1은 PIN을 저장하지 않으니, 교회의 다른 비밀번호와 함께 보관하세요.

Meta가 나중에 번호의 새 표시 이름을 승인하면, 새 이름이 적용되도록 **Register again**을 클릭하세요. 그 밖의 때에는 필요하지 않습니다.

:::warning
Meta는 등록 시도가 10번 실패하면 번호를 72시간 동안 차단합니다. 오류가 나면 다시 시도하기 전에 오류를 읽으세요.
:::

### 답장과 전달 결과 연결하기 {#connect-replies}

이 설정으로 B1은 STOP 답장을 기록하고, 전달할 수 없었던 메시지를 표시할 수 있습니다. 구성원에게 메시지를 보내기 전에 이 설정이 필요합니다.

1. B1 Admin에서 **Texting** 섹션으로 돌아가세요. 닫혀 있다면 **Edit**를 클릭하세요. 읽기 전용 필드 두 개를 복사하세요: **Inbound (STOP) webhook URL**과 **Webhook verify token**.
2. [Meta App Dashboard](https://developers.facebook.com/apps/)에서 앱을 여세요. **Use cases**로 가서 WhatsApp 사용 사례 옆의 **Customize**를 클릭하고 **Configuration**을 여세요.
3. 인바운드 URL을 **Callback URL**에, 검증 토큰을 **Verify token**에 붙여 넣은 다음 **Verify and save**를 클릭하세요.
4. 웹훅 필드 목록에서 **messages**를 구독하세요.
5. 앱 메뉴에서 **Publish**를 클릭하고, 앱 아이콘과 개인정보 처리방침 주소처럼 Meta가 요구하는 항목을 마치세요. 앱이 게시되기 전에는 Meta가 B1에 테스트 이벤트만 보낼 수 있으며, 실제 STOP 답장은 놓칩니다.

아래에서 설명하는 대로 B1 Admin에서 일반 템플릿을 최소 하나 제출해야 합니다. 이 단계가 Meta에게 계정의 답장을 앱으로 보내라고 알려 줍니다.

## 템플릿 승인받기 {#get-your-templates-approved}

WhatsApp을 저장하면 **Texting** 섹션에 **Message templates**(메시지 템플릿) 영역이 나타납니다. 여기에는 일반 템플릿 두 개가 있습니다:

| 템플릿 | 사용 목적 | Meta 카테고리 |
|---|---|---|
| **Reminder** | 행사, 봉사, 작업 알림, 자원봉사자 요청, 체크인 메시지 | 유틸리티 |
| **General announcement** | 직원이 직접 쓰는 모든 내용, 그룹 문자와 워크플로 문자 포함 | 마케팅 |

1. **Language**(언어)를 고르세요: English, Français, Português, 또는 Kiswahili.
2. 각 템플릿 아래에서 **Submit to Meta**를 클릭하세요. 교회 이름이 문구에 자동으로 추가됩니다.
3. 나중에 섹션을 다시 열어 상태를 확인하세요: **In review**(검토 중), **Approved**(승인됨), 또는 **Rejected**(거부됨). 검토에는 최대 24시간이 걸릴 수 있습니다.

예를 들어 영어 알림 문구는 다음과 같습니다:

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

일반 템플릿은 대부분의 구성원이 읽는 한 언어로 제출하세요. B1은 사람마다 언어를 고르지 않습니다. 어느 언어에서든 답장하는 단어는 STOP입니다.

**General announcement**만 승인되면 알림도 그것으로 발송됩니다. 반대는 성립하지 않습니다. **General announcement**가 승인되기 전까지 직원은 교회가 작성한 템플릿만 보낼 수 있습니다.

:::info
Meta가 최종 카테고리를 정하며, 템플릿을 거부하거나 나중에 카테고리를 바꿀 수 있습니다. 거부되면 이유가 템플릿 아래에 표시됩니다.
:::

### 직접 템플릿 만들기 {#writing-your-own-templates}

방문자 환영처럼 자주 보내는 메시지는 [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/)에서 템플릿을 만드세요. 구체적인 문구는 일반 공지보다 Meta가 이해하기 쉽고, 줄바꿈도 유지됩니다.

- 각 빈칸은 `{{first_name}}`이나 `{{1}}`처럼 이중 중괄호로 표시하고, 각 빈칸은 한 번만 사용하세요.
- 첫 번째 빈칸 앞과 마지막 빈칸 뒤에 문구를 두세요. Meta는 빈칸으로 시작하거나 끝나는 템플릿을 받지 않습니다.
- 빈칸은 메시지 본문에 두세요. B1은 맨 위에 사진, 동영상, 문서가 있거나 머리글이나 버튼에 빈칸이 있는 템플릿은 사용할 수 없습니다.

승인된 템플릿은 **Texting** 섹션의 **Your own templates**(직접 만든 템플릿)와 Text 창에 나타납니다.

## 테스트 메시지 보내기 {#send-a-test-message}

구성원에게 메시지를 보내기 전에 자신의 번호로 먼저 시험해 보세요:

1. B1 Admin에서 자신의 기록을 열고 휴대폰 번호가 맞는지 확인하세요.
2. **Send text message**를 클릭하고, 짧은 메시지를 입력한 다음 **Send**를 클릭하세요.
3. WhatsApp에 메시지가 도착하면 **STOP**이라고 답장하세요. 잠시 후 B1에 문자 수신을 거부했다고 표시되어야 합니다.
4. 다시 메시지를 받으려면 **START**라고 답장하세요.

메시지는 도착했지만 STOP이 효과가 없다면, [답장과 전달 결과 연결하기](#connect-replies)를 다시 확인하세요.

## 메시지 보내기 {#sending-messages}

**Text** 버튼은 [다른 문자 제공업체](./church-settings.md#texting)와 같은 곳에서 작동합니다. Text 창에서:

- **자신의 템플릿 중 하나를 사용하려면**, **WhatsApp template**에서 그것을 고르고 각 **Blank**를 채우세요. 완성된 메시지는 빈칸 아래에 표시됩니다. **First Name** 같은 칩을 클릭하면 빈칸에 병합 필드를 넣을 수 있습니다.
- **직접 메시지를 쓰려면**, **Write your own message**가 선택된 상태로 두세요. 그 메시지는 **General announcement** 템플릿 안에, 한 줄로, 최대 900자까지 담겨 발송됩니다.

[워크플로 문자](../serving/workflows.md#sending-a-text)에는 템플릿 목록이 없습니다. 완성된 문자가 빈칸을 제외하고 승인된 템플릿 중 하나와 글자 그대로 일치하면, B1은 그 템플릿을 사용합니다. 그렇지 않으면 **General announcement**를 사용합니다. 알림과 체크인 메시지도 같은 방식으로 작동하지만, **Reminder**를 사용합니다.

STOP과 START 이외의 답장은 B1에 나타나지 않습니다.

:::warning
긴급 상황에서 부모에게 연락하는 수단으로 WhatsApp만 믿지 마세요. 메시지가 지연되거나 아예 전달되지 않을 수 있으므로, 항상 두 번째 연락 방법을 준비해 두세요.
:::

### 전화번호 {#phone-numbers}

번호는 +234 803 123 4567처럼 국가 번호와 함께 저장하는 것이 가장 좋습니다. 국가 번호가 없는 번호라면 B1은 교회 WhatsApp 번호의 국가를 사용합니다. 나이지리아 번호를 가진 교회의 경우, 0803 123 4567은 +234 803 123 4567이 됩니다.

## 허락 받기 {#getting-permission}

Meta는 메시지를 보내기 전에 사람들이 동의하도록 요구합니다. 그 사람이 휴대폰 번호를 제공하고 교회에서 메시지를 받기를 원한다고 확인해야 하며, 동의할 때 교회 이름이 분명해야 합니다. 종이 양식이나 웹사이트의 양식도 괜찮습니다. 누가 동의했는지 기록하고, 여러분 나라의 개인정보 보호법을 따르세요.

구성원은 [알림 설정](../../b1-church/getting-started/notification-preferences.md)에서 **WhatsApp messages**를 켜서 직접 알림을 받을 수 있습니다.

누구든지 **STOP**이라고 답장해서 수신을 거부할 수 있습니다. 예외는 WhatsApp 사용자 이름 뒤에 전화번호를 숨긴 사람입니다. B1은 그 STOP을 누가 보냈는지 알 수 없으므로, 누군가 여전히 메시지를 받고 있다고 알려 오면 B1 Admin에서 그 사람의 기록에서 휴대폰 번호를 삭제하세요.

## 문제 해결 {#troubleshooting}

- **"Your templates could not be loaded"** -- 액세스 토큰이나 WhatsApp Business Account ID가 잘못되었거나, 토큰에 **whatsapp_business_management** 권한이 없습니다. 전화번호 ID를 잘못된 칸에 입력하지 않았는지 확인하세요.
- **Meta can't verify the callback URL** -- B1 Admin에서 **Inbound (STOP) webhook URL**과 **Webhook verify token**을 다시 복사하세요. 두 값이 정확히 일치해야 합니다.
- **"The template was submitted, but Meta did not connect replies"** -- 템플릿은 괜찮지만 STOP 답장이 B1에 도달하지 않습니다. 시스템 사용자가 앱과 WhatsApp 계정 모두에 대한 전체 제어 권한을 가지고 있는지 확인하세요. 그런 다음 필요하면 다른 언어로 일반 템플릿을 다시 제출하세요.
- **"Meta has not approved any of your WhatsApp templates yet"** -- 일반 템플릿을 제출하거나, Meta의 검토가 끝날 때까지 기다리세요.
- **"No approved WhatsApp template fits this message"** -- **General announcement**가 아직 승인되지 않았고, 메시지가 교회의 템플릿 중 어느 것과도 맞지 않습니다.
- **"Your number could not be loaded"** -- 액세스 토큰과 **Phone Number ID**를 확인하세요.
- **오류 133005로 등록이 실패합니다** -- PIN이 틀렸습니다. 잊어버렸다면 WhatsApp Manager에서 번호 설정을 열고 **Two-step verification**에서 PIN을 바꾸세요.
- **오류 133016으로 등록이 실패합니다** -- 시도가 너무 많았습니다. 72시간을 기다린 뒤 다시 시도하세요.
- **모든 메시지가 실패합니다** -- 번호가 [**Connected**](#register-the-number)로 표시되는지, 계정에 결제 방법이 있는지, B1의 **Phone Number ID**가 Meta의 테스트 번호가 아니라 교회 자체 번호인지 확인하세요.
- **일부 메시지가 실패합니다** -- 그 번호에서 WhatsApp을 사용하지 않는 사람일 수 있고, 일일 한도에 도달했을 수 있으며, Meta가 마케팅 메시지를 보류했을 수도 있습니다.

## 관련 문서 {#related-articles}

- [교회 설정: 문자](./church-settings.md#texting) -- 다른 문자 제공업체
- [그룹 구성원에게 문자 보내기](../groups/group-members.md#texting-group-members) -- 그룹 전체에 메시지 보내기
- [행사 알림](../calendars/event-reminders.md) -- 다가오는 행사를 사람들에게 알리기
- [알림 설정](../../b1-church/getting-started/notification-preferences.md) -- 구성원이 조절할 수 있는 항목
