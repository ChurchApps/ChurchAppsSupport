---
title: "양식 만들기"
description: "B1 Admin에서 행사 등록, 설문조사, 방문자 카드를 위한 맞춤 양식을 만든 뒤, 링크, QR 코드 또는 인쇄물로 공유하세요."
---

# 양식 만들기

<div class="article-intro">

교인들에게서 정보를 수집하는 맞춤 양식을 만들어 보세요. 행사 등록, 설문조사, 방문자 카드, 교인 등록 신청서 등 다양한 양식을 만들 수 있습니다. 양식은 데이터베이스의 사람 기록과 연결하거나, 자체 공개 URL을 가진 독립 페이지로 사용할 수 있습니다.

</div>

## 교육 영상

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- **People** 양식(사람 기록과 연결된 양식)을 만들려면 먼저 데이터베이스에 [사람을 등록](../people/adding-people.md)해 두어야 합니다.
- **결제**를 받는 양식은 먼저 [온라인 헌금을 위한 Stripe 설정](../donations/online-giving-setup.md)을 마쳐야 합니다.

</div>

## 새 양식 만들기

1. [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)(B1 Admin 왼쪽 상단의 검색창)를 열고 **People**을 펼친 뒤 **Forms**를 클릭하세요.
2. **Add Form**을 클릭하세요.
3. 양식의 **name**(이름)을 입력하세요.
4. **Associate With** 드롭다운에서 양식 유형을 고르세요. 도움말 문구는 "People forms are filled in from a person's record. Choose Stand Alone to get a shareable link."입니다(사람 양식은 사람의 기록에서 작성되며, 공유 가능한 링크를 받으려면 Stand Alone을 고르라는 뜻입니다).
   - **People** — 제출 내용을 데이터베이스의 [사람 기록](../people/adding-people.md)과 연결합니다. 사람 양식은 사람의 기록에서 작성되므로 공유 링크가 생기지 않습니다.
   - **Stand Alone** — 자체 공개 URL을 가진 독립 양식을 만듭니다. 외부 등록에 알맞습니다. Stand Alone 양식에만 [머리글 사진](#adding-a-header-photo), [QR 코드](#sharing-a-form-with-a-qr-code), [연결된 그룹](#linking-a-form-to-a-group), **Create a person record from submissions** 옵션을 사용할 수 있습니다.
5. Stand Alone 양식이라면, 지금 또는 나중에 나머지 [속성](#configuring-form-properties)을 채울 수 있습니다.
6. **Save**를 클릭해 양식을 만드세요.

새 양식이 목록에 나타납니다. 양식을 클릭하면 질문을 추가할 수 있습니다.

## 빈 양식 인쇄하기 {#printing-a-blank-form}

종이 양식이 필요하신가요? 환영 데스크에 둘 방문자 카드나, 인터넷이 없는 사람이 손으로 작성할 양식이 필요할 때 사용하세요. 기본 Forms 목록에서 양식 옆의 **Print**를 클릭해 **Print Form** 미리보기를 연 다음 **Print**를 클릭하세요. 빈 칸은 각 질문마다 밑줄이나 체크박스와 함께 인쇄됩니다. **Text Area** 질문에는 상자가, **Yes/No** 질문에는 **Yes**와 **No** 체크박스가, **Multiple Choice** 질문에는 선택지마다 동그라미가, **Checkbox** 질문에는 선택지마다 네모가 인쇄됩니다. 필수 질문에는 별표(*)가 붙습니다. **Payment** 질문은 온라인으로만 결제할 수 있으므로 종이 양식에서 제외됩니다. 페이지 상단에는 교회 로고(업로드한 경우 [Website > Appearance](../website/appearance.md)의 **Light Background Logo**)와 그 아래 교회 이름이 나오고, 그 다음 양식 이름이 나옵니다. 그 밖의 인쇄 옵션은 없습니다. 양식 전체를 인쇄하거나 아무것도 인쇄하지 않습니다.

## QR 코드로 양식 공유하기 {#sharing-a-form-with-a-qr-code}

Stand Alone 양식은 기본 Forms 목록에서 옆에 **QR Code** 링크가 있습니다(보관된 양식에는 없습니다). 이를 클릭하면 양식의 공개 URL에 대한 QR 코드가 열리며, 그 아래에 링크가 표시됩니다. **Download PNG**를 클릭하면 코드를 이미지로 저장할 수 있으며, 이 이미지를 주보나 슬라이드에 인쇄해 쓸 수 있습니다. 코드를 스캔한 사람은 휴대폰에서 양식을 열게 됩니다.

B1 밖에서 운영하는 웹사이트에 Stand Alone 양식을 넣고 싶다면, 양식을 열고 **Embed code**를 클릭한 뒤 [B1을 자체 웹사이트에 삽입하기](../website/embedding.md)의 안내를 따르세요.

## 질문 추가하기 {#adding-questions}

1. 양식을 열고 **Questions** 탭으로 이동하세요.
2. **Add Question**을 클릭하세요.
3. **Field Type**을 선택하세요.
   - **Heading** — 긴 양식을 여러 부분으로 나누는 섹션 제목입니다([섹션 제목 추가하기](#adding-section-headings) 참고).
   - **Textbox** — 짧은 텍스트 답변에 사용합니다.
   - **Whole Number**와 **Decimal** — 숫자에 사용합니다.
   - **Date** — 날짜 선택에 사용합니다.
   - **Yes/No** — 예/아니요 답변에 사용합니다.
   - **Email** — 이메일 주소에 사용합니다.
   - **Phone Number** — 전화번호 입력에 사용합니다.
   - **Text Area** — 긴 답변에 사용합니다.
   - **Multiple Choice** — 여러 선택지 중 하나를 고르는 데 사용합니다.
   - **Checkbox** — 선택지를 여러 개 고를 수 있게 할 때 사용합니다.
   - **Payment** — 결제를 받는 데 사용합니다.
   - **File Upload** — 운전면허증 같은 문서나 사진을 첨부하는 데 사용합니다([파일 수집하기](#collecting-files) 참고). 교회가 자체 저장소를 연결한 뒤에만 목록에 나타납니다.
4. 질문의 **Title**과 선택 사항인 **Description**을 입력하세요. 설명은 사람들이 양식을 작성할 때 질문 아래에 표시되므로, "Include any allergies we should know about."처럼 힌트를 주는 데 쓰세요. 설명은 최대 255자까지 입력할 수 있으며, Markdown을 지원합니다. 예를 들어 `**bold**`, `*italic*`, 목록, `[our policy](https://example.com)` 같은 링크를 쓸 수 있습니다.
5. 선택한 유형에 맞는 추가 항목을 입력하세요.
   - 텍스트, 숫자, 날짜, 이메일, 전화번호 질문에서는 선택 사항인 **Placeholder**를 입력하면 빈 칸 안에 예시 문구가 표시됩니다.
   - **Multiple Choice**와 **Checkbox**에서는 **Choices** 아래에 선택지를 하나씩 추가하세요. **Value**(저장되는 값)와 **Text**(사람들이 보는 글)를 입력한 다음 추가 버튼을 클릭합니다. 선택지를 빼려면 삭제 아이콘을 클릭하세요. 선택지는 입력한 순서대로 표시됩니다. 각 행의 위아래 화살표로 순서를 바꿀 수 있고, 선택지가 두 개 이상이면 목록 위의 **Sort A–Z**를 클릭해 글자 순서로 정렬할 수 있습니다(숫자는 숫자 순서로 정렬되므로 2가 10보다 앞에 옵니다). 새 순서는 질문과 함께 저장됩니다.
   - **Payment**에서는 돈이 들어갈 **Fund**(기금)와 **Amount**(금액)를 고르세요. **Let the respondent choose the amount**를 체크하면 그 금액은 양식을 작성하는 사람이 바꿀 수 있는 제안 금액이 됩니다. 사람이 0을 입력하면 결제 없이 양식이 제출됩니다.
6. 필수 항목이라면 **Require an answer for this question**을 체크하세요. (Payment 질문에는 이 옵션이 없습니다.)
7. **Save**를 클릭하세요.
8. 질문을 더 추가하려면 이 과정을 반복하세요.

**Questions** 탭에는 각 질문의 유형과 필수 여부가 나열됩니다. 질문 제목을 클릭하면 수정할 수 있으며, 질문 양식에서 **Delete**를 클릭하고 확인하면 질문이 삭제됩니다. 각 행의 **Move up**과 **Move down** 화살표로 질문이 나타나는 순서를 바꿀 수 있습니다.

이미 있는 질문과 비슷한 질문을 추가하고 싶다면, 해당 행의 복사 아이콘(**Duplicate question**)을 클릭하세요. 같은 유형, 설명, 선택지를 가진 복사본이 원래 질문 바로 아래에 제목 뒤에 "(copy)"가 붙은 채로 놓이며, 바로 수정할 수 있도록 편집 상태로 열립니다.

:::warning
**Payment** 필드 유형을 쓰려면 Stripe가 설정되어 있어야 합니다. 아직 온라인 헌금을 설정하지 않았다면, 결제 필드를 추가하기 전에 [온라인 헌금 설정](../donations/online-giving-setup.md)을 먼저 확인하세요. 로그인하지 않고 결제하는 사람은 카드가 승인되기 전에 **I'm not a robot** 확인란을 체크해야 합니다.
:::

### 해당할 때만 질문 표시하기 {#conditional-questions}

특정 답변을 한 경우에만 질문을 표시하면 양식을 짧게 유지할 수 있습니다. 예를 들어 "Does your child have allergies?"(자녀에게 알레르기가 있나요?)에 **Yes**로 답한 경우에만 "What are the allergies?"(어떤 알레르기가 있나요?)를 묻는 식입니다.

1. 먼저 결정하는 질문을 두세요. 조건으로는 목록에서 앞에 있는 질문만 사용할 수 있습니다.
2. 필요할 때까지 숨기고 싶은 질문의 제목을 클릭하세요(또는 새 질문을 추가하세요).
3. **Condition**(조건)에서 앞의 질문을 고르세요. **Heading**(제목), **Payment**(결제), **File Upload**(파일 업로드) 질문은 고를 수 없습니다.
4. **Answer**(답변)에서 이 질문을 표시해야 할 답변을 고르세요. **Yes/No**, **Multiple Choice**, **Checkbox** 질문에서는 특정 답변을 고르거나 아무 답변이나 선택되도록 둘 수 있습니다. 텍스트 상자처럼 다른 유형에서는 무엇이든 입력되면 질문이 나타납니다.
5. **Save**를 클릭하세요.

조건은 서로 이어질 수 있습니다. 그 자체가 조건부인 질문이 이후 질문을 표시할지 결정할 수도 있습니다. 질문이 숨겨지면, 그 질문에 의존하는 모든 질문도 함께 숨겨집니다.

### 파일 수집하기 {#collecting-files}

**File Upload** 질문에서는 양식을 작성하는 사람이 최대 10MB의 **PDF**, **JPG**, **PNG** 파일 하나를 첨부할 수 있습니다. 예를 들어 자원봉사 신청을 위해 운전면허증 사본이나 아동 관련 업무 자격증 사본을 첨부할 수 있습니다. 이 기능은 교회가 [설정 > File Storage](../settings/church-settings.md#file-storage)에서 자체 **Google Drive**, **Dropbox**, **OneDrive**를 연결한 경우에만 작동합니다. 그래서 저장소를 연결해야 **Field Type** 목록에 **File Upload** 유형이 나타납니다. 파일은 그 저장소에 비공개로 저장되며 공개되지 않습니다. 로그인하지 않은 방문자도 양식에서 이미 요구하는 **I'm not a robot** 확인을 거친 뒤 업로드할 수 있습니다. **Submit**(제출)을 누르면 버튼에 회전 표시가 나타나고 **Submitting…**(제출 중…)으로 바뀌며, 각 File Upload 질문에는 파일이 업로드될 때까지 전송된 비율을 보여 주는 진행률 표시줄이 나타납니다.

제출 표와 개별 제출 내용에서는 답변이 파일 이름으로 된 링크로 표시됩니다. 양식을 관리하는 직원은 이 링크를 클릭해 파일을 열 수 있습니다. Dropbox나 OneDrive에서는 짧은 기간만 유효한 링크를 통해 열리며, Google Drive에서는 Drive에서 열리므로 저장소를 연결한 Google 계정(또는 **B1 Files** 폴더를 공유받은 계정)으로 로그인해야 합니다. CSV 내보내기에는 파일 이름이 표시되며, **File Upload** 질문은 [인쇄된 양식](#printing-a-blank-form)에서 제외됩니다. 파일은 제출 내용이 삭제될 때까지 저장소에 남아 있습니다. 교회가 나중에 저장소 연결을 끊으면, File Upload 질문이 있는 양식을 제출하려는 사람에게 "File uploads are not available for this form right now."라는 메시지가 표시됩니다.

### 섹션 제목 추가하기 {#adding-section-headings}

긴 양식을 "Contact Information"(연락처)이나 "Medical Details"(의료 정보)처럼 섹션으로 나누려면 **Heading** 필드 유형을 고르세요. 제목의 **Title**을 입력하고, 필요하면 그 섹션의 안내를 담은 **Description**을 입력하세요. 제목에는 placeholder를 넣을 수 없고, 필수로 지정할 수도 없습니다.

양식에서 제목은 섹션 제목과 그 아래의 설명으로 표시되며, [인쇄된 양식](#printing-a-blank-form)에서는 아래에 줄이 그어진 제목으로 인쇄됩니다. 제목은 답변을 수집하지 않으므로 제출 표, 요약, CSV 내보내기에서 제외됩니다.

## 양식 구성원 관리하기 {#managing-form-members}

Stand Alone 양식에는 특정 양식에만 접근 권한을 주는 **Form Members** 탭이 있습니다.

1. 양식을 열고 **Form Members** 탭으로 이동하세요.
2. **Add Person**에서 사람을 검색하고 이름 옆의 추가 아이콘을 클릭하세요. 새 구성원은 기본적으로 **View Only**로 시작합니다.
3. **Permission** 열에서 원하는 역할을 클릭하세요.
   - **Admin** — 양식을 편집하고 모든 제출 내용을 볼 수 있습니다.
   - **View Only** — 제출 내용을 볼 수 있지만 양식은 편집할 수 없습니다.
4. 양식이 제출될 때마다 이메일을 받아야 하는 사람에게는 **Email Notification**을 켜세요.

구성원을 양식에서 빼려면 해당 행의 **Remove**를 클릭하고 확인하세요. 양식 구성원이 교회 전체의 **Form Admin** 및 **Edit Forms** 권한과 어떻게 다른지, 그리고 각자가 무엇을 볼 수 있는지는 [양식 접근 및 권한](./form-access.md)을 참고하세요.

## 양식을 그룹에 연결하기 {#linking-a-form-to-a-group}

어떤 Stand Alone 양식이든 그룹에 연결할 수 있습니다. 예를 들어 소그룹을 위한 기도 제목 양식이나 청소년 수련회를 위한 의료 동의서가 있습니다.

1. 양식을 열고 **Edit Form**을 클릭하세요(또는 Forms 목록에서 양식 옆의 **Edit**를 클릭하세요).
2. **Linked group** 아래에서 그룹을 고르거나, **None**으로 두세요.
3. **Save**를 클릭하세요.

양식을 연결하면 다음과 같이 됩니다.

- **그룹 구성원**은 양식이 열려 있는 동안 B1.church의 그룹 페이지 **Forms** 섹션에서 양식을 볼 수 있으며, **Fill out** 버튼을 눌러 양식을 열 수 있습니다([그룹 상세 정보](../../b1-church/groups/group-details.md#linked-forms) 참고).
- **그룹 리더**는 마감된 양식도 볼 수 있으며, 모든 제출 내용의 답변을 읽고 인쇄할 수 있습니다(제출 하나 또는 **Print all**). 리더는 답변을 볼 수만 있고, [양식 구성원](#managing-form-members)이기도 하지 않는 한 양식을 편집할 수 없습니다.
- **B1 Admin**에서는 그룹 페이지에 **Linked forms** 섹션이 표시되며, 연결된 각 양식이 **Open** 또는 **Closed** 상태로 나열됩니다. 이 섹션은 그룹 리더와 양식을 관리할 수 있는 사람에게 보입니다. [그룹 구성원](../groups/group-members.md#linked-forms)을 참고하세요.

양식은 공개 기간이 지나면 마감됩니다. 보관된 양식은 그룹 페이지에 표시되지 않습니다.

### 제출자를 그룹에 자동으로 추가하기 {#automatically-adding-submitters-to-a-group}

양식을 그룹에 연결한다고 해서 그 자체로 사람이 그룹에 추가되지는 않습니다. 연결된 그룹의 명단에 모든 제출자를 추가하려면, 양식 설정에서 **Create a person record from submissions**도 체크하고 **Save**를 클릭하세요.

누군가 양식을 제출할 때마다, 일치하는 사람 또는 새로 만들어진 사람이 그룹에 추가됩니다(이미 그룹에 있는 구성원은 건너뜁니다). 예를 들어 캠프 신청 양식으로 캠프의 명단 그룹을 자동으로 만들고 싶을 때 유용합니다.

### 후속 이메일 보내기 {#sending-a-follow-up-email}

**Create a person record from submissions**를 체크해 두면, 양식을 제출한 사람에게 이메일도 보낼 수 있습니다. 양식 설정에서 **Follow-up Email Subject**와 **Follow-up Email Body**를 입력하세요. 두 항목 모두에서 `{firstName}`과 `{churchName}` 토큰을 쓸 수 있습니다. 두 항목을 모두 채운 경우에만 이메일이 발송됩니다.

본문에 `{answers}` 토큰을 넣으면 제출한 내용의 사본이 포함됩니다. 각 질문과 답변이 표로 나타납니다. Yes/No 질문은 **Yes** 또는 **No**로 표시되고, 객관식과 체크박스 답변은 응답자가 본 선택지 글로 표시됩니다. 제목과 비어 있는 질문은 건너뜁니다. `{answers}`는 본문에서만 작동하며, 제목에서는 제외됩니다.

:::info
후속 이메일은 교회가 그룹 이메일 발송을 승인받은 뒤에만 나가며, 교회의 일일 이메일 한도에 포함됩니다. [교회의 그룹 이메일 켜기](../groups/group-members.md#turning-on-group-email-for-your-church)를 참고하세요.
:::

## 양식 복제하기 {#duplicating-a-form}

기존 양식을 새 양식의 출발점으로 쓰려면, 양식 목록에서 양식 옆의 **Duplicate**를 클릭하고 확인하세요. **Form duplicated** 메시지가 나타나며, B1은 모든 질문을 포함한 양식의 정확한 사본을 만듭니다. 이 사본은 이름을 바꾸고 독립적으로 편집할 수 있습니다.

:::tip
매년 반복되는 행사에서 등록 질문이 해마다 같을 때 복제 기능이 편리합니다. 작년 양식을 복제하고 이름과 날짜만 바꾸면 준비가 끝납니다.
:::

## 양식 속성 설정하기 {#configuring-form-properties}

양식의 이름과 설정은 언제든지 수정할 수 있습니다. 양식을 열고 페이지 왼쪽의 **Edit Form**을 클릭하거나, Forms 목록에서 양식 옆의 **Edit**를 클릭하세요. 양식 페이지의 왼쪽에는 양식 유형(**People** 또는 **Stand Alone**)이 표시되며, Stand Alone 양식이라면 **Public**인지 **Restricted**인지와, 누구와든 공유할 수 있는 고유한 **public URL**도 표시됩니다.

**Edit Form** 설정 항목은 다음과 같습니다.

- **Form Name** -- B1 Admin과 양식 상단에 표시되는 이름입니다.
- **Description** *(Stand Alone)* -- 공개 양식 페이지에서 질문 위에 표시되는 글입니다. 사람들이 작성을 시작하기 전에 양식의 목적을 알려 주는 데 유용합니다. Markdown을 지원하므로 `**bold**`, `*italic*`, 목록, 링크를 쓸 수 있습니다. 서식은 공개 양식 페이지, B1 Admin의 양식 페이지, 인쇄된 양식에서 모두 표시됩니다. 줄바꿈만 있는 일반 텍스트는 이전과 같이 보입니다.
- **Header Photo** *(Stand Alone)* -- [머리글 사진 추가하기](#adding-a-header-photo)를 참고하세요.
- **Form Access** *(Stand Alone)* -- **Public**은 링크를 가진 누구나 양식을 작성할 수 있게 합니다. **Restricted**는 사람들이 교회 웹사이트에 로그인해야 양식을 열 수 있게 합니다. [누가 양식을 작성할 수 있나요](./form-access.md#who-can-fill-in-a-form)를 참고하세요.
- **Set Form Availability Timeframe** *(Stand Alone)* -- **Yes**를 고르고 **Availability Start Date**와 **Availability End Date**를 설정하면, 그 기간 안에서만 제출을 받습니다(종료일도 포함됩니다). 기간이 지나면 양식은 마감되지만, 양식을 관리하는 사람은 계속 제출할 수 있습니다.
- **Thank You Message** -- 제출한 뒤 사람들에게 보이는 문구입니다(아래 참고).
- **Display Mode** -- **Standard**는 모든 질문을 한 페이지에 표시합니다. **Conversational (one question at a time)**은 질문을 한 번에 하나씩 보여 줍니다.
- **Create a person record from submissions** *(Stand Alone)*, **Linked group**, 후속 이메일 항목 -- [양식을 그룹에 연결하기](#linking-a-form-to-a-group)와 [후속 이메일 보내기](#sending-a-follow-up-email)를 참고하세요.

변경 사항을 유지하려면 **Save**를 클릭하세요. 양식을 영구적으로 삭제하려면 양식 설정에서 **Delete**를 클릭하고 확인하세요. 양식을 남기되 목록에서 숨기고 싶다면 [보관](./index.md#what-you-can-do)하세요.

### 머리글 사진 추가하기 {#adding-a-header-photo}

Stand Alone 양식은 양식 상단에 **Header Photo**를 표시할 수 있습니다. 양식의 세부 정보에서 사진 상자나 **Add Photo**를 클릭한 다음 이미지를 고르거나 업로드하세요(16:9 비율로 잘립니다). **Save**를 클릭하세요. 사진은 양식 이름 아래, 설명 위에 나타나며, 양식의 공개 URL 페이지와 웹사이트의 **Form** 요소로 양식을 삽입한 모든 곳에 표시됩니다. 사진을 바꾸려면 **Change Photo**를, 빼려면 **Remove**를 사용하세요.

**Thank You Message** 항목으로 제출 후 사람들에게 보일 문구를 정할 수 있습니다. 공개 URL 페이지에서도 이 문구가 보입니다. 비워 두면 "Thank you for submitting the form!"이 표시됩니다. 회원이 Public 또는 Restricted 양식을 열었을 때 보는 내용과 과거 제출 내용이 나타나는 곳은 [양식 작성하기](../../b1-church/getting-started/filling-out-forms.md)와 [내 양식](../../b1-church/getting-started/my-forms.md)을 참고하세요.

:::tip
Stand Alone 양식은 행사 등록에 아주 좋습니다. 공개 URL을 이메일, 소셜 미디어로 공유하거나, 교회 웹사이트에 양식을 직접 삽입하세요.
:::

:::info
B1 웹사이트에 양식을 삽입하려면 웹사이트 편집기로 가서 새 섹션을 추가하고 **Form** 요소를 선택하세요. 그다음 표시할 양식을 고르세요. 웹사이트 편집에 대한 자세한 내용은 [페이지 관리](../website/managing-pages.md)를 참고하세요.
:::
