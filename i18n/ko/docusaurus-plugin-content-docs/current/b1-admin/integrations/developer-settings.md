---
title: "API 키, 웹훅 및 연결된 앱"
sidebar_label: "개발자 설정"
description: "B1 Admin 설정의 개발자 섹션에서 범위가 지정된 API 키를 만들고, Slack, Discord, Mailchimp 또는 원시 JSON 커넥터로 웹훅을 설정하고, 전송 내역을 확인하고, 연결된 앱을 해지하세요."
---

# API 키, 웹훅 및 연결된 앱

<div class="article-intro">

이 섹션의 모든 연동은 B1 Admin의 한 곳, **설정**의 **Developer**(개발자) 섹션에서 켭니다. 세 개의 탭에서 B1을 호출하는 도구를 위한 **API Keys**(API 키)를 발급하고, B1 이벤트를 다른 도구로 내보내는 **Webhooks**(웹훅)를 만들고, 교회에 접근 권한을 받은 **Connected Apps**(연결된 앱)를 검토할 수 있습니다. 이 페이지는 각 탭을 필드별로 설명합니다. 기술적인 페이로드와 서명 세부 정보는 [개발자 참고 문서](/docs/developer/api)에 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Edit Church Settings**(교회 설정 편집) 권한이 필요합니다([역할 및 권한](../settings/roles-permissions.md)의 **Settings** &gt; **Edit** 권한). Developer 섹션의 모든 탭과 모든 작업은 이 권한을 확인합니다.
- 설정하려는 연동이 무엇인지 아세요. [연동](./index.md) 아래의 페이지에는 그 연동이 API 키, 웹훅, 또는 둘 다 필요 없는지가 나와 있습니다.

</div>

## Developer 섹션 열기 {#opening-the-developer-section}

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Settings**(설정)를 펼친 다음 **Settings**를 클릭하세요.
2. **Configuration**(구성) 목록에서 **Developer**(개발자)를 클릭하세요. 이 섹션은 세 개의 알약 모양 탭인 **API Keys**(API 키), **Webhooks**(웹훅), **Connected Apps**(연결된 앱)와 함께 열립니다.

곧바로 가고 싶다면, **/settings/developer**는 **API Keys** 탭에서 섹션을 열고, **/settings/webhooks**는 **Webhooks** 탭에서 엽니다. 두 주소 모두 Developer 섹션이 선택된 설정 페이지로 이동합니다.

## API 키 {#api-keys}

API 키를 사용하면 다른 프로그램이 여러분을 대신해 B1에서 작업할 수 있습니다. [Zapier](./zapier.md), [ChatGPT](./chatgpt.md), [키를 사용하는 Claude](./claude.md), 또는 여러분만의 스크립트에 사용하세요.

**API Keys** 탭에는 각 키의 **Name**(이름), **Key**(키)(`cak_` 접두사와 처음 몇 글자, 말줄임표가 표시되며, 전체 키는 다시 보여 주지 않습니다), **Scopes**(범위)(범위마다 칩 하나), **Last Used**(마지막 사용), **Expires**(만료)가 나열됩니다. 대시(-)는 키를 한 번도 사용하지 않았거나 만료되지 않는다는 뜻입니다. 키가 아직 없으면 카드에 *No API keys yet.*(아직 API 키가 없습니다.)이 표시됩니다.

### 키 만들기 {#creating-a-key}

1. **New API Key**(새 API 키)를 클릭하세요.
2. 양식을 작성하세요.
   - **Name**(이름) -- 키의 용도를 알려 주는 이름입니다(예: *Zapier integration*(Zapier 연동)). 필수입니다.
   - **Expires**(만료) -- 키가 작동을 멈추는 선택적 날짜입니다. *Leave blank for a key that never expires.*(만료되지 않는 키라면 비워 두세요.)
   - **Scopes**(범위) -- 하나 이상 체크하세요. 범위는 리소스별로 묶여 있습니다(**people**(사람), **groups**(그룹), **donations**(헌금), **attendance**(출석), **forms**(양식), **content**(콘텐츠), **messaging**(메시징), **roles**(역할), **settings**(설정), **workflows**(워크플로)). `write` 범위에는 짝이 되는 `read` 범위가 포함됩니다. [범위 고르기](#choosing-scopes)를 참고하세요.
3. **Save**를 클릭하세요. 이름이 없거나 범위를 하나도 체크하지 않았다면 *Name is required*(이름이 필요합니다) 또는 *Select at least one scope*(범위를 하나 이상 선택하세요)가 표시됩니다.
4. **API Key**(API 키) 대화 상자에 전체 키가 나타나며, *Copy your API key now — it will not be shown again.*(지금 API 키를 복사하세요. 다시 표시되지 않습니다.)라는 메모가 함께 나옵니다. **Copy**(복사)를 클릭하면(**Copied**(복사됨)로 바뀝니다) 연결하려는 도구에 키를 붙여 넣은 다음 **Close**(닫기)를 클릭하세요.

:::warning
B1은 키의 해시만 저장하므로, 대화 상자를 닫은 뒤에는 키를 다시 볼 방법이 없습니다. 잃어버렸다면 키를 삭제하고 새로 만드세요.
:::

키는 만든 사람에게 묶입니다. 키는 그 사람의 역할이 허용하는 범위를 넘을 수 없으며, 범위 설정은 권한을 더 좁힐 뿐입니다. 만든 사람이 권한을 잃으면, 그 사람이 만든 모든 키도 권한을 잃습니다.

### 범위 고르기 {#choosing-scopes}

| 범위 | 키가 할 수 있는 일 |
|---|---|
| `people:read` / `people:write` | 사람과 가구 보기 / 추가 및 편집 |
| `groups:read` / `groups:write` | 그룹과 그룹 구성원 보기 / 편집 |
| `donations:read` / `donations:write` | 헌금 보기 / 기록 |
| `attendance:read` / `attendance:write` | 출석, 세션, 체크인 보기 / 기록 |
| `forms:write` | 양식과 그 제출 내용 관리(별도의 읽기 범위는 없습니다) |
| `content:read` / `content:write` | 웹사이트 콘텐츠, 등록, 스트리밍 설정 보기 / 편집 |
| `messaging:read` / `messaging:write` | 메시지 읽기 / 문자도 보내기 |
| `roles:read` / `roles:write` | 역할 보기 / 편집 |
| `settings:read` / `settings:write` | 교회 설정 보기 / 편집. Zapier에는 **필수**입니다(Zapier가 웹훅을 대신 등록하기 때문입니다) |
| `workflows:read` / `workflows:write` | [워크플로](../serving/workflows.md) 보기 / 실행 및 편집 |

각 키에는 그 연동에 필요한 범위만 주세요. 디렉터리를 읽기만 하는 스크립트에는 `settings:write`가 아니라 `people:read`가 필요하고, 새 사람에 반응하는 Zap에는 `settings:write`와 `people:read`가 필요합니다.

### 키 삭제하기 {#deleting-a-key}

키 행 끝의 삭제 아이콘을 클릭하고 *Delete API key "name"? Any integration using it will stop working.*(API 키 "name"을 삭제하시겠습니까? 이 키를 사용하는 모든 연동이 작동을 멈춥니다.)를 확인하세요. 접근은 즉시 끝나며, B1의 다른 것은 바뀌지 않습니다. 키에는 편집 양식이 없습니다. 키의 범위나 만료를 바꾸려면 새 키를 만들고 이전 키를 삭제하세요.

## 웹훅 {#webhooks}

웹훅은 여러분이 고른 일이 일어날 때마다 B1에서 메시지를 밖으로 보냅니다. 사람이 추가되거나, 헌금이 들어오거나, 양식이 제출되는 등의 일입니다. B1은 여러분이 제공한 URL로 전달하거나, 커넥터를 사용하면 Slack, Discord, Mailchimp로 바로 전달합니다.

**Webhooks** 탭에는 각 웹훅의 **Name**(이름), **URL**, **Events**(이벤트) 수, **Status**(상태)(**Active**(활성) 또는 **Disabled**(비활성))가 나열됩니다. 행을 클릭하거나 편집 아이콘을 클릭하면 열리며, 삭제 아이콘을 클릭하고 *Delete webhook "name"?*을 확인하면 삭제됩니다. 아직 웹훅을 설정하지 않았다면 카드에 *No webhooks yet -- Create a webhook to notify external tools when people, groups, or households change.*(웹훅이 아직 없습니다. 사람, 그룹, 가구가 바뀔 때 외부 도구에 알리려면 웹훅을 만드세요.)가 표시됩니다.

### 웹훅 만들기 {#creating-a-webhook}

1. **New Webhook**(새 웹훅)을 클릭하세요.
2. **Name**(이름)을 입력하세요. 예: *Zapier — new members*(Zapier — 새 교인). 필수입니다.
3. **Connector Type**(커넥터 유형)을 고르세요. 이것은 B1이 무엇을 보낼지, 그리고 다음에 어떤 필드가 나타날지를 정합니다.
   - **Standard (raw JSON)**(표준(원시 JSON)) -- 모든 HTTPS 주소로 보내는 서명된 JSON 메시지입니다. 자체 서버나 들어오는 웹훅을 받는 자동화 도구에 사용하세요. **Payload URL**(페이로드 URL)을 입력하세요.
   - **Slack** -- Slack 채널에 게시되는 읽기 쉬운 채팅 메시지입니다. 채널의 Incoming Webhook URL을 **Payload URL**에 붙여 넣으세요. [Slack & Discord](./slack-discord.md)를 참고하세요.
   - **Discord** -- Discord 채널의 Incoming Webhook URL을 사용하는 같은 방식입니다.
   - **Mailchimp** -- URL이 필요 없습니다. **Mailchimp API Key**(Mailchimp API 키)(*Found in Mailchimp under Account &gt; Extras &gt; API keys. Stored encrypted.*(Mailchimp의 Account &gt; Extras &gt; API keys에서 찾을 수 있습니다. 암호화되어 저장됩니다.))와 **Audience ID**(대상자 ID)(*Found in Mailchimp under Audience &gt; Settings &gt; Audience name and defaults*(Mailchimp의 Audience &gt; Settings &gt; Audience name and defaults에서 찾을 수 있습니다))를 입력하세요. Mailchimp를 고르면 동기화할 수 있는 사람, 그룹 구성원, 목록 구성원 이벤트도 미리 선택되고, 나머지는 숨겨집니다. [Mailchimp](./services/mailchimp.md)를 참고하세요.
4. **Active**(활성)는 켠 상태로 두세요. 끄면 웹훅 설정은 유지되지만 전송은 멈춥니다.
5. **Events**(이벤트) 아래에서 웹훅이 받아야 할 이벤트를 각각 체크하세요(최소 하나). [구독할 수 있는 이벤트](#webhook-events)를 참고하세요.
6. **Save**를 클릭하세요. B1은 양식을 확인합니다(*Name is required*(이름이 필요합니다), *URL is required*(URL이 필요합니다), *API key is required*(API 키가 필요합니다), *Audience ID is required*(대상자 ID가 필요합니다), *Select at least one event*(이벤트를 하나 이상 선택하세요)). **Payload URL**의 경우에는 `https`를 사용하지 않거나, `localhost` 또는 사설 네트워크를 가리키거나, 확인되지 않는 주소를 거부합니다. Mailchimp의 경우 저장하기 전에 B1이 Mailchimp에서 키와 대상자를 확인합니다.
7. **Standard**, **Slack**, **Discord** 웹훅의 경우 **Signing Secret**(서명 비밀키) 대화 상자가 한 번 나타납니다. *Copy your signing secret now — it will not be shown again. Use it to verify the X-B1-Signature header on every delivery.*(지금 서명 비밀키를 복사하세요. 다시 표시되지 않습니다. 모든 전송에서 X-B1-Signature 헤더를 확인하는 데 사용하세요.) **Copy**를 클릭하고, 비밀키를 연동 도구에 저장한 다음 **Close**를 클릭하세요. Slack, Discord, 대부분의 자동화 도구는 서명을 무시하므로, 여러분의 코드가 전송을 확인할 때만 비밀키가 필요합니다([서명 확인하기](/docs/developer/api/webhooks#verifying-signatures) 참고). Mailchimp 웹훅에는 비밀키가 없습니다.

:::info
Zapier는 Zap을 켤 때 여기에서 자체 웹훅을 만들며(*Zapier — person.created*처럼 이름이 붙습니다), Zap을 끄면 그 웹훅을 제거합니다. 이것들을 직접 추가할 필요는 없지만, 이 목록에 나타나며 다른 웹훅과 마찬가지로 전송 내역을 확인할 수 있습니다.
:::

### 구독할 수 있는 이벤트 {#webhook-events}

이벤트는 그것이 설명하는 기록에 따라 묶여 있습니다.

| 그룹 | 이벤트 |
|---|---|
| 사람 | `person.created`, `person.updated`, `person.destroyed` |
| 그룹 | `group.created`, `group.updated`, `group.destroyed` |
| 그룹 구성원 | `group.member.added`, `group.member.removed`, `group.member.requested`(누군가 그룹 가입을 요청함) |
| 가구 | `household.created`, `household.updated`, `household.destroyed` |
| 헌금 | `donation.created`, `donation.updated`, `donation.completed`(보류 중인 헌금이 확정될 때), `donation.refunded` |
| 정기 헌금 | `subscription.created`, `subscription.cancelled` |
| 출석 | `attendance.recorded`, `attendance.checkout` |
| 세션 | `session.created` |
| 양식 | `form.submission.created` |
| 캘린더 행사 | `event.created`, `event.updated`, `event.destroyed` |
| 등록 | `registration.created`, `registration.cancelled` |
| 저장된 목록 | `list.member.added`, `list.member.removed` |

**Mailchimp** 웹훅은 사람, 그룹 구성원, 목록 구성원 이벤트만 사용할 수 있습니다. 각 페이로드에 무엇이 들어 있는지는 [웹훅 개발자 참고 문서](/docs/developer/api/webhooks#event-catalog)를 참고하세요.

### 테스트, 비밀키, 전송 내역 {#testing-secrets-and-deliveries}

기존 웹훅을 열면 이벤트 아래에 버튼 두 개가 더 보이고, 양식 아래에 **Recent Deliveries**(최근 전송) 목록이 있습니다.

- **Send Test Event**(테스트 이벤트 보내기)(작업 중에는 버튼에 **Sending…**(보내는 중…)이 표시됩니다) -- 체크한 첫 번째 이벤트의 샘플 페이로드를 웹훅의 실제 주소, 형식, 서명을 사용해 보내고, 응답을 확인할 수 있도록 결과를 **Recent Deliveries**에 추가합니다. **Mailchimp** 웹훅의 경우, 테스트는 대신 Mailchimp에서 키와 대상자를 확인합니다(그래서 가짜 구독자가 대상자에 기록되지 않습니다). 이때는 행을 추가하지 않습니다.
- **Regenerate Secret**(비밀키 재생성)(Mailchimp에는 표시되지 않습니다) -- *Regenerate the signing secret? The current secret stops working immediately.*(서명 비밀키를 재생성하시겠습니까? 현재 비밀키는 즉시 작동을 멈춥니다.)를 확인하면, 새 **Signing Secret** 대화 상자에 대체 비밀키가 한 번 표시됩니다. 연동 도구를 즉시 업데이트하세요.
- **Recent Deliveries**(최근 전송) -- 최근 전송 50개를 **Event**(이벤트), **Status**(상태), **Attempts**(시도 횟수), **Response**(응답)(엔드포인트가 반환한 HTTP 상태 코드이거나 대시), **Date**(날짜)와 함께 보여 줍니다. 아무것도 보내지 않았다면 *No deliveries yet.*(아직 전송 내역이 없습니다.)이 표시됩니다. 행을 클릭하면 **Delivery Detail**(전송 세부 정보)이 열리며, B1이 보낸 정확한 **Payload**(페이로드)와 돌아온 **Response Body**(응답 본문)가 나타납니다. 행의 **Redeliver**(다시 전송)를 클릭하면, 예를 들어 엔드포인트를 고친 후 같은 페이로드를 다시 전송하도록 대기열에 넣습니다.

전송 상태는 다음과 같습니다.

| 상태 | 의미 |
|---|---|
| **pending**(대기 중) | 대기열에 들어 있으며, 백그라운드 작업자가 약 1분 안에 보냅니다 |
| **succeeded**(성공) | 엔드포인트가 2xx 상태로 응답했습니다 |
| **failed**(실패) | 마지막 시도가 2xx를 받지 못했습니다(또는 10초 후 시간 초과되었습니다). B1은 1분에서 며칠까지 점점 간격을 늘려 가며 재시도합니다 |
| **exhausted**(소진됨) | 모든 재시도가 실패했거나, 전송이 나가기 전에 웹훅이 비활성화되었습니다. B1은 이 전송을 포기했습니다 |

:::warning
소진된 전송이 연속으로 세 번 생기면 웹훅은 자동으로 **Disabled**(비활성)로 바뀌어, 고장 난 엔드포인트가 영원히 실패하지 않도록 합니다. 엔드포인트를 고치고, 웹훅을 열고, **Active**를 다시 켜고 저장하세요. 성공한 전송이 하나라도 있으면 실패 횟수는 초기화됩니다.
:::

### 웹훅 편집하거나 삭제하기 {#editing-or-deleting-a-webhook}

웹훅을 열고 필드를 바꾸세요(**Connector Type**(커넥터 유형)이나 체크한 이벤트 포함). 그다음 **Save**를 클릭하세요. 양식의 **Delete**를 클릭하거나 목록의 삭제 아이콘을 클릭하면 제거되며, 전송은 즉시 멈춥니다. Zapier가 만든 웹훅을 삭제하면, 그 Zap을 껐다 다시 켤 때까지 Zap이 작동하지 않습니다.

## 연결된 앱 {#connected-apps}

**Connected Apps**(연결된 앱) 탭에는 여러분의 B1 계정으로 로그인한 앱이 나열됩니다. 예를 들어 B1 커넥터를 통해 연결한 [Claude](./claude.md)가 있습니다. 각 행에는 **Application**(앱) 이름, 로그인할 때 승인한 **Scopes**(범위), **Authorized**(승인된) 시각, 접근 권한이 **Expires**(만료)되는 시각이 표시됩니다. 만료된 연결은 저절로 목록에서 빠지며, 앱이 연결되기 전까지 탭에는 *No apps have been authorized yet.*(아직 승인된 앱이 없습니다.)이 표시됩니다.

앱의 접근을 끊으려면 **Revoke**(해지)를 클릭하고 *Revoke access for "name"?*(“name”의 접근을 해지하시겠습니까?)를 확인하세요. 앱은 다음 요청부터 작동을 멈춥니다. 다시 쓰려면 앱에서 B1에 한 번 더 로그인하세요.

:::tip
Connected Apps에는 여러분의 계정으로 로그인한 앱만 나열됩니다. **API 키**를 발급한 앱은 여기에 나타나지 않습니다. 대신 **API Keys** 탭에서 그 키를 삭제하세요.
:::

## 관련 문서 {#related-articles}

- [연동](./index.md) -- 어떤 연동이 키, 웹훅, 또는 둘 다 필요 없는지
- [Slack & Discord](./slack-discord.md) -- Slack 또는 Discord 커넥터 웹훅을 통한 채팅 알림
- [Mailchimp](./services/mailchimp.md) -- Mailchimp 커넥터를 통한 대상자 동기화
- [Zapier](./zapier.md) -- API 키를 사용하고 웹훅을 대신 등록하는 자동화 플랫폼
- [역할 및 권한](../settings/roles-permissions.md) -- Edit Church Settings 권한 부여하기
- [API 키](/docs/developer/api/api-keys), [웹훅](/docs/developer/api/webhooks), [연결된 앱 및 OAuth](/docs/developer/api/connected-apps) -- 이 탭들 뒤의 페이로드, 헤더, 서명, REST 엔드포인트에 대한 개발자 참고 문서
