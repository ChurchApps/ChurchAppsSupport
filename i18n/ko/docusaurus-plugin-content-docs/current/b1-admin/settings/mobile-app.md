---
title: "모바일 앱 설정"
description: "B1 Admin에서 B1.church 멤버 앱의 하단 탭, 홈 화면 타일, 로그인 안내, 행사 요청 안내, 앱 색상, 푸시 알림, 회원 디렉터리 개인정보 설정을 구성합니다."
---

# 모바일 앱 설정

<div class="article-intro">

모바일 앱 설정 페이지에서는 교인 회원이 **B1.church 모바일 환경(PWA)**에서 보게 될 탭을 구성할 수 있습니다. 어떤 탭을 표시할지, 각 탭이 어디로 연결될지, 그리고 탭이 어떻게 보일지를 관리합니다.

</div>

## 교육 영상

<YouTube id="7x2CQG_pH6o" title="Customizing Your Church's Member App in B1" next="Connecting Integrations in B1" nextUrl="/docs/b1-admin/integrations" />

:::info
여기서 설정한 탭은 회원이 [Progressive Web App(PWA)으로 설치](../../b1-church/getting-started/installing-pwa.md)할 수 있는 B1 App에 표시됩니다. 교회의 설치 페이지 주소인 `https://yourchurchname.b1.church/mobile/install`을 회원들에게 공유하세요. 이 페이지에서 회원이 App Store나 Google Play에서 내려받지 않고도 기기에 앱을 설치하는 방법을 안내합니다. 회원 포털 페이지 상단의 **Install link** 상자에서 이 링크와 QR 코드를 확인할 수 있습니다([설치 링크 공유하기](#sharing-the-install-link) 참고).
:::

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Navigation**과 **Push Notifications**는 **Edit Content** 권한이 필요하고, **App Theme**, **Member portal**, **B1 CheckIn**은 **Edit Church Settings** 권한이 필요하며, **Labels**는 **Edit Attendance** 권한이 필요합니다. 접근 권한이 없다면 [역할 및 권한](./roles-permissions.md)을 참고하세요.
- 먼저 [교회 설정](./church-settings.md)에서 교회 이름과 브랜딩을 구성하세요.

</div>

## 탐색 설정 접근하기

1. B1 Admin에서 [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Mobile**을 펼치세요.
2. **Navigation**(`/mobile/navigation`)을 클릭하세요. 이 화면을 보려면 **Edit Content** 권한이 필요합니다. 해당 권한이 있으면 `/mobile`을 열 때 이 화면으로 이동하고, 없으면 **App Theme**으로 이동합니다.
3. **App Tabs** 목록에는 현재 탭이 순서대로 표시됩니다. 각 행에는 탭의 아이콘 또는 사진, 이름, 공개 범위를 나타내는 배지, 그리고 탭이 여는 대상이 표시됩니다. **External URL** 탭은 주소를, 그 밖의 탭은 유형을 보여 주며, 폴더는 **Folder · 3 tabs**처럼 안에 든 탭 수를 보여 줍니다. 폴더 안의 탭은 폴더 아래에 들여쓰기되어 표시됩니다. 목록 위의 안내 문구는 처음 세 개의 탭이 휴대폰 하단 탭 바에 나타나고, 나머지는 **More** 아래에 표시된다는 것을 알려 줍니다.

Mobile 메뉴에는 **App Theme**, **Member portal**, **B1 CheckIn**, **Labels**, **Push Notifications**도 있습니다. App Theme과 Member portal은 아래에서 설명하고, 알림 예약은 [푸시 알림](#push-notifications)을 참고하세요. **B1 CheckIn**에는 키오스크 설정이 있습니다. 여기에는 QR 손님 등록, 가족들이 자녀를 체크인하기 전에 보는 [체크인 안내 메시지](../attendance/check-in.md#check-in-announcement), 그리고 키오스크 테마가 포함됩니다. [체크인](../attendance/check-in.md)을 참고하세요.

## 새 탭 추가하기 {#adding-a-new-tab}

1. 페이지 상단의 **Add Tab** 버튼을 클릭하세요.
2. 탭 세부 정보를 입력하세요.
   - **Tab Name** -- 탭에 표시될 이름입니다(예: "Sermons" 또는 "Give").
   - **Icon** -- **Tab Name** 상자 끝에 있는 아이콘 버튼(**Change**라고 표시됨)을 클릭하면 아이콘 선택기가 열리고 아이콘을 고를 수 있습니다. 새 탭은 기본적으로 링크 아이콘으로 시작하며, 원하면 다른 아이콘을 고르세요.
   - **Image** -- **Select Image**(또는 **Change Image**)를 클릭해 탭에 사진을 지정하세요. 사진은 선택할 때 16:9로 잘리며, 최대 1280 × 720픽셀로 저장되므로 최소한 그 크기의 사진으로 시작하고 글자와 로고는 가장자리에서 떨어뜨려 두세요. 사진이 있는 탭은 앱의 홈 화면에 사진 타일로 나타납니다([홈 화면 타일](#home-screen-tiles) 참고). 사진을 빼려면 **Remove Image**를 클릭하고 저장하세요. 그러면 탭은 홈 타일이 아닌 일반 탭으로 표시됩니다.
   - **Tab Type** -- **Bible**, **Live Stream**, **Verse of the Day**, **Sermons**, **Check-in**, **Donation**, **Member Directory**, **My Groups**, **Volunteer Opportunities**, **Serving Plans**, **Songs**, **Registrations**, **Requests**, **External URL**, **Internal Page**, **Folder** 중에서 고르세요. **Songs**는 라이브러리의 모든 곡을 검색할 수 있는 목록(**Serving > Songs**)을 엽니다. 곡 이름을 누르면 가사와 코드, 파일과 오디오가 표시되는데, 이는 플랜에서 여는 화면과 같습니다(회원이 보는 내용은 [곡 라이브러리](/docs/b1-church/plans/songs) 참고). **Registrations**는 회원의 행사 등록 내역을 엽니다. **Requests**는 My Requests를 열어, 회원이 행사를 요청하고 과거 요청의 상태를 볼 수 있게 합니다. 이 두 가지는 로그인한 회원이 있어야 하므로 Visibility를 Logged-in Users 또는 Members & Staff로 설정하세요. **Songs**는 Serving Team Members 또는 Specific Groups(예: 찬양팀 같은 그룹)를 선택해 곡 라이브러리를 볼 수 있는 사람을 제한할 수 있습니다.
   - **URL** -- **External URL** 탭에 표시되며, 탭을 열 때 이동할 웹 주소입니다.
   - **Page** -- **Internal Page** 탭에 표시되며, 교회 웹사이트의 페이지 중 하나를 고릅니다.
   - **Short navigation label (optional)** -- 휴대폰 탭 바와 컴퓨터 머리글에 표시되는 더 짧은 이름이며, 최대 24자입니다. 잘리게 될 긴 **Tab Name**(예: "My Small Groups" 대신 "Groups")에 사용합니다. 상자에는 휴대폰 탭 너비에서의 미리 보기가 표시됩니다. 앱의 **More** 페이지와 스크린 리더는 여전히 전체 **Tab Name**을 사용합니다. 기본 제공 탭 유형과 폴더에 표시되며, **External URL**, **Internal Page**, **Verse of the Day** 탭이나 폴더 안의 탭에는 표시되지 않습니다.
   - **Parent tab** -- 탭을 **Folder** 탭 안에 넣거나, **None (top level)**로 두어 최상위에 둡니다. [탭이 나타나는 위치](#where-these-tabs-appear)를 참고하세요.
   - **Visibility** -- 이 탭을 볼 수 있는 사람입니다. **Everyone (including anonymous)**, **Logged-in Users**, **Members & Staff**, **Staff Only**, **Serving Team Members**, **Specific Groups...**(그다음 **Select Groups:** 아래에서 그룹을 선택) 중에서 고르세요. **Member Directory** 탭의 경우, 이 설정은 탭 자체를 누가 볼 수 있는지만 정합니다. 디렉터리를 누가 열 수 있는지는 회원 포털 페이지의 **Show in Directory**에서 설정합니다([회원 디렉터리 및 메시지 설정](#member-directory--messaging-settings) 참고).
3. **Save Tab**을 클릭해 앱에 탭을 추가하세요(작업 중에는 버튼이 **Saving...**으로 바뀝니다). 취소하려면 **Cancel**을 클릭하세요. 폴더 안으로 들어가거나 폴더 밖으로 나가는 탭은 새 목록의 맨 끝에 놓입니다.

## 기존 탭 편집하기

1. **App Tabs** 목록에서 탭의 편집(연필) 아이콘을 클릭하세요.
2. 탭의 이름, 아이콘, 사진, 유형 또는 공개 설정을 변경하세요.
3. **Save Tab**을 클릭해 변경 사항을 적용하세요. 탭을 삭제하려면 양식 하단의 **Delete Tab**을 클릭하고 확인하세요. 폴더를 삭제하거나 폴더의 **Tab Type**을 다른 유형으로 바꾸면, 그 안의 탭들은 최상위로 옮겨집니다.

## 탭 순서 바꾸기

모바일 앱에 탭이 나타나는 순서를 바꿀 수 있습니다. 각 탭의 **Move Up**과 **Move Down** 화살표를 사용해 순서를 조정하세요. 폴더 안의 탭은 그 폴더 안에서만 이동합니다. 이 페이지에 표시되는 순서는 회원이 앱에서 보게 될 순서와 같습니다.

:::info
특정 조건이 충족되면 일부 탭이 자동으로 나타날 수 있습니다. 예를 들어 스트리밍이 활성화되면 Live Stream 탭이 나타날 수 있습니다. 직접 추가한 탭은 회원이 언제나 보게 될 내용을 완전히 직접 관리할 수 있게 해 줍니다.
:::

:::tip
탭 개수를 적당히 유지하세요. 대부분의 교회에는 탭 3~5개가 알맞습니다. 탭이 너무 많으면 회원이 길을 찾기 어려울 수 있습니다.
:::

## 앱 테마 {#app-theme}

**Mobile > App Theme**(`/mobile/theme`)에서는 B1 앱, 회원 포털, 체크인 키오스크에 쓰이는 색상을 설정합니다. **Edit Church Settings** 권한이 필요합니다.

1. **Light Mode** 또는 **Dark Mode**를 펼치세요.
2. 각 색상 -- **Background**, **Surface**, **Primary**, **Primary Contrast**(Primary 색 버튼과 머리글의 글자), **Secondary**, **Text Color** -- 에 대해 색상 견본을 클릭해 색을 고르거나 **Hex** 상자에 직접 입력하세요. 아래의 **Preview**에는 머리글, 보조 텍스트가 있는 카드, **Disabled** 버튼 옆의 버튼, 앱의 탭 바에 표시되는 **Selected tab**이 나타납니다. 색이 배경과 비교해 읽기 어려우면(대비 비율 4.5 대 1 미만) 미리 보기 위에 해당 색을 알려 주는 안내가 나타나며, 예를 들어 *Adjust Text Color or its background to reach a text contrast ratio of 4.5 to 1.*라고 표시됩니다. 앱 자체도 저장된 색이 배경에서 읽기 너무 어려운 곳에서는 읽기 쉬운 색(흰색, 검은색, 또는 더 어둡거나 밝은 음영)으로 바꿔 표시합니다.
3. **Save**를 클릭하세요.

**Reset to Defaults**를 클릭하면 기본 색상이 양식에 다시 채워집니다. 이후 **Save**를 클릭해야 적용됩니다. B1 Admin 자체의 **Custom** 테마도 라이트 모드의 **Primary** 색을 사용합니다([프로필 관리](../profile/managing-profile.md) 참고). B1 Checkin 키오스크는 항상 **Light Mode** 색상을 사용합니다([키오스크 화면](../../b1-checkin/getting-started/kiosk-display.md#colors) 참고).

이 색 외에 회원 앱을 더 꾸미려면 **App CSS**를 펼치고 CSS를 입력한 다음 **Save**를 클릭하세요. 이는 회원 앱 안에서만 적용되며, 웹사이트나 체크인 키오스크에는 적용되지 않습니다. 웹사이트의 **Custom CSS**(**Website > Appearance** 아래)는 앱에 적용되지 않으므로, 앱 스타일은 여기에 두어야 합니다. 각 규칙은 `.mobileAppRoot`로 시작하세요(예: `.mobileAppRoot h1 { font-family: Georgia, serif; }`). 상자를 비우고 **Save**를 클릭하면 삭제됩니다. **Reset to Defaults**는 이를 지우지 않습니다.

회원 앱에서 직접 스크립트를 실행하려면 **App JavaScript**를 펼치세요. 이 상자를 바꾸고 저장하기 전까지는 웹사이트의 **Custom HTML**(**Website > Appearance**에 있음)이 표시되며, 앱은 지금까지처럼 이를 계속 실행합니다. 상자를 바꾸고 **Save**를 클릭하면 앱은 이 상자에 있는 내용만 실행하고 웹사이트의 Custom HTML은 더 이상 실행하지 않으므로, 두 내용이 달라질 수 있습니다. Custom HTML과 같은 형식을 사용하고, 코드는 `<script>` 태그 안에 넣으세요. 회원 앱 안에서만 실행되며 웹사이트에서는 실행되지 않습니다. 상자를 비워 두고 저장하면 앱에서 어떤 스크립트도 실행되지 않습니다. 앱 화면을 바꾸는 스크립트는 그 화면이 어떻게 만들어졌는지에 따라 달라지며 앱이 개선되면서 바뀔 수 있으므로, 요소가 없을 때는 아무 작업도 하지 않도록 작성하세요.

## 설치 링크 공유하기 {#sharing-the-install-link}

**Member portal** 페이지(`/mobile/b1-mobile`)를 열면 교회의 앱 설치 페이지 링크가 담긴 **Install link** 상자가 보입니다. 회원은 이 링크를 휴대폰에서 열어 앱을 설치합니다.

1. 점프 메뉴에서 **Mobile**을 펼치고 **Member portal**을 클릭하세요.
2. 상단의 **Install link** 상자에서 링크를 클릭해 직접 설치 페이지를 열거나, **Copy**를 클릭해 링크를 복사한 뒤(버튼에 잠시 **Copied**가 표시됨) 이메일, 문자 메시지, 소셜 미디어 게시물에 붙여 넣으세요.
3. **QR Code**를 클릭하면 링크의 QR 코드가 표시됩니다. **Download PNG**를 클릭하면 이미지로 저장하고, 코드 아래의 복사 아이콘을 클릭하면 링크를 복사합니다. 끝나면 **Close**를 클릭하세요.

코드를 스캔한 사람은 교회 앱의 설치 페이지로 이동하게 됩니다.

:::tip
예배 전후에 주보나 슬라이드에 QR 코드를 넣으면, 사람들이 그 자리에서 앱을 설치할 수 있습니다.
:::

## 회원 디렉터리 및 메시지 설정 {#member-directory--messaging-settings}

같은 Mobile 섹션의 **Member portal** 항목(`/mobile/b1-mobile`, 제목은 **Portal settings**)에는 B1.church 환경에서 회원 디렉터리와 비공개 메시지를 관리하는 설정이 있습니다. **Edit Church Settings** 권한이 필요합니다. 아래 설정을 바꾼 뒤에는 페이지 하단의 **Save**를 클릭하세요.

- **Directory Approval Group** -- 회원 디렉터리 변경 사항과 [계정 삭제 요청](../profile/account-deletion.md)을 적용 전에 검토하는 그룹입니다.
- **Show in Directory** -- 회원 디렉터리를 열 수 있는 사람과 디렉터리에 등록되는 사람을 정합니다. 옵션은 **Admins Only**, **Members and Above**(기본값), **Regular Attendees and Above**, **Visitors and Above**입니다. 회원 상태가 선택한 수준보다 낮은 사람은 디렉터리를 보지 못하며 디렉터리에도 나타나지 않습니다. **Admins Only**를 선택하면 People > View 권한이 있는 직원(Staff 회원 상태만으로는 충분하지 않음)을 제외한 모든 사람이 디렉터리를 닫게 됩니다. 이 권한이 있는 직원은 설정과 관계없이 언제나 디렉터리를 열고 모든 사람을 볼 수 있습니다. 게스트는 항상 제외되는데, 온라인으로 직접 등록한 사람은 게스트로 시작하기 때문입니다.
- **Directory Opens To**(디렉터리 기본 보기) -- 디렉터리가 처음에 **People**(사람)(기본값)을 나열할지 **Households**(가구)를 나열할지 정합니다. 구성원은 둘 사이를 바꿀 수 있습니다.
- **Visibility Preference** -- 아직 자신의 설정을 고르지 않은 회원에게 적용되는 교회 전체의 기본값입니다. **Address**, **Phone Number**, **Email**은 각각 드롭다운을 가지며(모두 **Members**로 시작), 공개 범위를 설정하는 모든 곳에서 같은 다섯 단계를 사용할 수 있습니다.
  - **Everyone** -- 익명 방문자를 포함해 누구에게나 보입니다.
  - **Members** -- 회원 또는 직원 기록이 있는 사람에게만 보입니다.
  - **Groups Only** -- 이 사람과 같은 그룹에 속한 사람과 직원에게만 보입니다.
  - **My Group Leaders and Staff** -- 이 사람이 속한 그룹의 리더와 직원에게만 보입니다.
  - **Staff Only** -- 직원(회원 상태가 Staff이거나 People > View 권한이 있는 사람)과 본인에게만 보입니다.

  이 수준에서 "직원"이란 회원 상태가 Staff이거나 People > View 권한이 있는 사람을 뜻합니다. 그룹 변경은 즉시 반영됩니다. 그룹에 새로 가입했거나 그룹 리더로 지정된 사람은, 로그아웃했다가 다시 로그인하지 않아도 해당 그룹 회원의 **Groups Only** 또는 **My Group Leaders and Staff** 정보를 볼 수 있습니다.

  회원은 B1.church PWA에서 자신의 프로필 **Privacy** 탭을 통해 자신의 기록에 대해 이 기본값을 바꿀 수 있습니다. [프로필 수정](/docs/b1-church/getting-started/me-page)을 참고하세요.
- **Minimum Age for Private Messages** -- 아동 보호를 위한 설정입니다. 두 사람 중 한 명이라도 이 나이보다 어리면 B1은 생년월일을 기준으로 **새** 비공개 메시지 대화를 열지 않습니다(생년월일이 없으면 가족 역할을 대신 사용합니다). 이보다 어린 사람도 디렉터리에는 그대로 표시되며, 막히는 것은 직접 메시지뿐입니다. 이 제한은 **양방향**으로 적용되며, 직원을 포함한 모든 사람에게 해당합니다. 그룹 대화와 자녀의 부모에게 보내는 메시지는 계속 가능합니다. 선택지는 Off, 13, 16, 18이며 기본값은 **18**입니다. 기존 대화에는 영향을 주지 않습니다. 나이와 관계없이 특정 한 사람의 비공개 메시지만 막으려면, 그 사람의 [개인 정보](../people/adding-people.md#editing-details) 양식에서 **Disable private messages**를 선택하세요. 이 방법은 이 설정이 Off여도 적용됩니다.

:::tip
최소 나이 확인은 생년월일에 의존하므로, 교회의 어린이들에 대해 생년월일을 꼭 입력해 두세요. 이 설정은 [체크인 안전 설정](../attendance/checkin-safety.md)과 같은 아동 보호 설정 계열에 속합니다.
:::

### 홈 화면 로그인 안내 {#home-screen-sign-in-prompt}

앱의 [홈 화면](/docs/b1-church/getting-started/navigating#home)을 로그인하지 않고 연 방문자에게는 짧은 안내 문구가 보입니다. 기본 문구는 *"Sign in to see your groups, giving, and more."*이며, **Sign In** 버튼과 함께 표시됩니다. 같은 Member portal 페이지(`/mobile/b1-mobile`)의 **Home screen sign-in prompt** 설정으로 이 문구를 바꿀 수 있습니다.

- **Show sign-in prompt on the app home screen** -- 이 옵션을 끄면 홈 화면에서 안내 문구와 **Sign In** 버튼이 모두 사라집니다. 방문자는 여전히 앱 메뉴에서 로그인할 수 있습니다.
- **Sign-in prompt text** -- 기본 문구를 직접 작성한 문구로 바꿀 수 있습니다(최대 150자). 비워 두면 기본 문구를 사용합니다. 안내 문구를 끄면 이 상자는 비활성화됩니다.

**Save**를 클릭해 적용하세요. **Saved** 메시지가 표시되면 변경이 저장된 것입니다. 저장하면 앱의 캐시된 설정이 새로 고쳐지므로, 변경 사항은 다음에 홈 화면이 열릴 때 나타납니다.

### 행사 요청 안내 {#event-request-instructions}

앱에서 **Request an Event**를 여는 회원([행사 및 공간 요청](../../b1-church/events/requesting-events.md) 참고)은 페이지 상단에 짧은 안내 문구를 보게 됩니다. 기본 문구는 *"Staff will approve each room and item."*입니다. Member portal 페이지(`/mobile/b1-mobile`)의 **Event request page** 설정으로 이 문구를 바꿀 수 있습니다.

- **Event request instructions** -- 기본 문구 대신 보일 자체 문구를 입력할 수 있습니다(최대 1,000자). 예약 지침, 필요한 사전 예약 기간, 또는 요청 시 회원이 동의하는 약관을 안내하는 데 사용하세요. 비워 두면 기본 문장을 그대로 사용합니다.

**Save**를 클릭해 적용하세요. 요청 자체는 [캘린더 승인](../calendars/approvals.md)에서 검토합니다.

### 홈 화면 타일 {#home-screen-tiles}

([Adding a New Tab](#adding-a-new-tab)의 **Image** 참고) 사진이 있는 탭은 앱의 [홈 화면](/docs/b1-church/getting-started/navigating#home)에 사진 타일로 나타나며, 이 타일은 교회 이름이 붙은 섹션에 묶여 표시됩니다. 사진을 지정했다면 Verse of the Day 탭도 포함됩니다. 사진이 있는 탭은 탭 바에도 계속 나타납니다.

휴대폰에서 격자 레이아웃과 폴더 안의 사진 탭은 B1 Admin의 미리 보기와 마찬가지로 16:9 사진 전체를 보여 줍니다. 가로로 스크롤되는 레이아웃은 타일이 약간 좁으므로, 왼쪽과 오른쪽이 조금 잘립니다. 목록으로 표시되는 탭에는 사진 가운데에서 가져온 작은 정사각형 미리 보기 이미지가 나타납니다.

같은 Member portal 페이지(`/mobile/b1-mobile`)의 **Home screen tiles** 설정은 이 타일의 배치를 정합니다. **Layout**을 고르세요.

- **Grid** -- 한 줄에 타일 두 개씩 표시합니다(기본값). 타일 개수가 홀수이면 첫 번째 타일이 전체 너비를 차지합니다.
- **Scrolling row** -- 한 줄로 된 타일을 회원이 옆으로 밀어서 넘깁니다.
- **Scrolling (automatic)** -- 옆으로 넘기는 줄과 같지만, 스스로 움직입니다. 약 4초마다 타일 하나씩 넘어가며, 마지막 타일 뒤에는 다시 첫 번째 타일로 돌아갑니다. 회원이 줄을 터치하거나, 마우스를 올리거나, 탭으로 이동하면 잠시 멈추고, 몇 초 뒤 다시 움직입니다. 동작 줄이기 설정이 켜진 기기에서는 줄이 움직이지 않고 **Scrolling row**처럼 동작합니다.
- **List** -- 각 탭 이름 옆에 작은 사진 미리보기가 있는 목록입니다.
- **Grid and list** -- 사진이 있는 탭 중 처음 세 개는 격자로, 첫 타일이 전체 너비를 차지합니다. 다음 세 개는 아래에 목록으로 표시되며 각 이름 옆에 작은 미리보기가 붙습니다. 탭이 세 개를 넘으면 섹션 제목에 **All** 링크가 나타나고, 이를 클릭하면 모든 탭을 보여 주는 앱의 **More** 페이지가 열립니다.
- **Scrolling (automatic) and list** -- 위에서 설명한 자동 넘김 줄에 사진이 있는 모든 탭을 표시하고, 처음 세 개는 아래에 목록으로도 표시합니다. 탭이 세 개를 넘으면 같은 **All** 링크가 나타납니다.

두 가지 스크롤 배치에서는 화면 너비에 다 들어가지 않을 만큼 타일이 많으면, 타일 아래에 점이 줄지어 나타납니다. 점은 타일마다 하나씩 있으며, 현재 타일에 해당하는 점이 채워져 표시됩니다. 회원은 점을 눌러 해당 타일로 바로 이동할 수 있습니다.

**Save**를 클릭해 적용하세요.

### 홈 화면 섹션 {#home-screen-sections}

로그인한 회원은 언제나 [나 페이지](/docs/b1-church/getting-started/me-page)에서 자신의 출석 기록과 제출한 양식을 볼 수 있습니다. 같은 Member portal 페이지(`/mobile/b1-mobile`)의 **Home screen sections** 스위치를 켜면 이 내용을 홈 화면에도 보여 줄 수 있습니다.

- **Show My Attendance on Home** -- **My Attendance** 섹션을 추가합니다. 이 섹션에는 지난 90일 동안 회원이 출석한 횟수, 가장 최근 방문 두 번, 그리고 전체 출석 목록으로 이동하는 **History** 링크가 표시됩니다.
- **Show My Forms on Home** -- **My Forms** 섹션을 추가합니다. 이 섹션에는 회원의 가장 최근 양식 제출 두 건과 **All forms** 링크가 표시됩니다.

두 옵션은 기본적으로 꺼져 있습니다. 로그인한 회원 중 표시할 기록이 하나 이상 있는 경우에만 섹션이 나타납니다.

- **Show News on Home** -- 인사말 바로 아래에 **News** 섹션을 추가하며, 게시된 최신 [블로그 글](../website/blog.md) 다섯 개를 한 줄의 사진 카드로 보여 주고 자동으로 옆으로 넘어갑니다. 카드를 누르면 앱 안에서 전체 글이 열리고, **All news** 링크를 누르면 최근 글 목록이 나옵니다(회원이 보는 화면은 [뉴스](/docs/b1-church/content/news) 참고). 이 옵션을 켜면 **Only these categories**에서 블로그 카테고리를 하나 이상 체크하여(예: *Announcements*와 *Events*) 해당 카테고리의 글만 표시할 수 있습니다. 체크를 모두 지우고 모든 글을 보여 주려면 **All posts**를 선택하세요. 블로그 글은 교회 웹사이트에 공개되어 있으므로, 뉴스는 로그인 여부와 관계없이 앱을 여는 모든 사람에게 표시됩니다. 기본적으로 꺼져 있으며, 게시된 글이 하나 이상 있을 때만 나타납니다.

### 오늘의 말씀 {#verse-of-the-day}

**Show the Verse of the Day over a picture on Home**을 켜면 앱의 [홈 화면](/docs/b1-church/getting-started/navigating#home)에서 구절 뒤에 사진이 배경으로 나오고, 구절은 그 위에 흰색으로 표시됩니다. 사진은 구절에 맞춰 매일 바뀝니다. 기본값은 꺼져 있으며, 꺼져 있으면 구절이 일반 텍스트로 표시됩니다. 이 옵션은 앱에 Verse of the Day 탭이 있을 때만 의미가 있습니다. 사진을 불러올 수 없으면 회원에게는 일반 텍스트가 표시됩니다.

**Add church name to shared Verse of the Day images**를 켜면, 앱이나 웹사이트에서 [오늘의 말씀](/docs/b1-church/content/verse-of-the-day) 이미지를 공유하거나 내려받을 때마다 이미지 아래쪽에 교회 이름이 함께 표시됩니다. 기본적으로 꺼져 있습니다.

**Save**를 클릭해 적용하세요.

## 푸시 알림 {#push-notifications}

**Mobile > Push Notifications**(`/mobile/notifications`)에서는 알림을 켜 둔 B1 앱 사용자에게 푸시 알림을 보내거나 예약할 수 있습니다. 모든 사람에게 보내려면 **Edit Content** 권한이, 그룹에 보내려면 **Edit Group Members** 권한이 필요합니다.

1. **Send Notification**을 클릭하세요.
2. **Audience**를 고르세요. **Everyone with the app** 또는 교회의 그룹 중 하나를 선택합니다. B1은 푸시가 도달할 사람 수와 푸시를 꺼 둔 사람 수를 보여 줍니다. 본인이 보낸 푸시는 본인에게 전달되지 않습니다.
3. **Title**(최대 80자)과 **Message**(최대 240자)를 입력하고, 필요하면 **Open link or flyer URL**(`https` 주소 또는 `/groups`처럼 앱 안의 경로)과 **Image URL**(`https` 주소)을 입력하세요. 이 항목들은 [그룹 알림](../groups/group-members.md#sending-push-notifications-to-group-members)과 같은 항목입니다. 입력란 아래의 미리보기에서 알림이 어떻게 보일지 확인할 수 있습니다.
4. **When** 항목에서 **Send now**를 그대로 두거나, **Schedule for later**를 고르고 미래의 **Send at** 시간을 정하세요.
5. **Send Notification**(또는 **Schedule Notification**)을 클릭하세요.

이 페이지에는 **Scheduled** 알림 목록이 나타납니다. 각 알림에는 **Edit**, **Send now**, **Cancel** 버튼이 있습니다. 예약 알림을 수정할 때는 내용, 링크, 시간은 바꿀 수 있지만 **Audience**는 바꿀 수 없으며, 버튼은 **Save Changes**로 표시됩니다. 또한 상태가 표시되는 **Recent** 알림 목록도 있습니다. 상태는 *Sent: 12 of 15*, *Cancelled*, *Missed (the send time passed)* 등으로 표시됩니다. 완료된 알림을 목록에서 없애려면 **Remove**를 클릭하고, 전송되었거나 실패했거나 취소된 알림을 모두 지우려면 **Clear all**을 클릭하세요. 시간은 교회의 [시간대](./church-settings.md#time-zone)로 표시되며, 교회에 시간대가 설정되어 있지 않으면 사용자의 컴퓨터 시간대로 표시됩니다. 예약 알림을 받을 사람은 발송 시점에 다시 계산됩니다.

B1이 발송을 시도할 때 예정 시간보다 30분 넘게 늦으면 알림은 *Missed*로 표시되고 발송되지 않습니다. 세 번 실패한 알림은 오류와 함께 *Failed*로 표시됩니다. 알림을 목록에서 지워도 이미 받은 사람에게서 알림이 사라지지는 않습니다. 링크가 없는 푸시를 누르면, 교회 전체 푸시는 앱의 알림 목록이, 그룹 푸시는 해당 그룹 페이지가 열립니다. [알림 설정](../../b1-church/getting-started/notification-preferences.md)에서 **Church Announcements**를 끈 회원은, 전체에게 보낸 푸시든 그룹에 보낸 푸시든 이 알림을 받지 않습니다.

## 이 탭들이 나타나는 위치 {#where-these-tabs-appear}

여기서 설정한 탭은 회원이 `https://yourchurchname.b1.church`의 어느 페이지에서든 설치하는 **B1.church PWA**에 표시됩니다. 이 페이지에서 바꾼 내용은 회원이 다음에 앱을 열 때 반영됩니다.

휴대폰에서는 하단 탭 바에 **Home**, 탭 세 개까지, **More**가 표시되고, 컴퓨터에서는 머리글에 창 너비에 맞는 만큼(최대 다섯 개) 탭이 표시됩니다. **Short navigation label**이 있는 탭은 두 곳 모두에서 그 이름을 사용합니다. Sermons, Giving, Groups 같은 기본 화면이 먼저 자리를 차지하며, 남은 자리는 **Internal Page** 탭이 채웁니다. **External URL**과 **Verse of the Day** 탭은 자리를 차지하지 못합니다. 자리에 들어가지 못한 탭을 포함해 모든 탭은 앱의 **More** 페이지에 나열됩니다.

**Folder** 탭 안에 있는 탭은 예외입니다. 이 탭들은 폴더 자체의 화면에만 표시되며, 회원이 폴더를 누르면 그 화면이 열립니다. 이 화면에서는 사진이 있는 탭이 전체 너비의 사진 배너로 나타나고, 사진이 없는 탭은 그 아래에 목록으로 표시됩니다. 회원이 볼 수 있는 탭이 하나도 없는 폴더는 그 회원에게 숨겨집니다. [폴더 탭](../../b1-church/getting-started/navigating.md#folder-tabs)을 참고하세요. 회원이 보게 되는 화면은 [B1App 탐색하기](../../b1-church/getting-started/navigating.md)를 참고하세요.

## 다음 단계

- [교회 설정](./church-settings.md) -- 교회 정보와 브랜딩을 구성합니다.
- [역할 및 권한](./roles-permissions.md) -- 팀원의 접근 권한을 관리합니다.
- [체크인](../attendance/check-in.md) -- **B1 CheckIn** 페이지: QR 손님 등록, 체크인 안내 메시지, 키오스크 테마를 다룹니다.
- [체크인 라벨](../attendance/labels.md) -- 키오스크가 출력하는 이름표와 픽업 쪽지를 디자인합니다.
- [행사 및 공간 요청](../../b1-church/events/requesting-events.md) -- 회원이 Request an Event 페이지에서 보게 되는 내용입니다.
