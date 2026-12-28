---
title: "데이터 가져오기"
description: "B1 Transfer 도구로 기존 사람, 그룹, 출석, 헌금 기록을 B1 Admin으로 가져오거나, 언제든 데이터 백업을 내보냅니다."
---

# 데이터 가져오기

<div class="article-intro">

B1 Transfer 도구를 사용하면 기존 데이터를 B1으로 쉽게 가져올 수 있습니다. 스프레드시트로 새로 시작하든, 다른 교회 관리 플랫폼에서 옮겨 오든, 헌금 기록을 가져오든 상관없습니다. 또한 언제든지 데이터를 내보내거나 백업하는 데에도 사용할 수 있습니다.

</div>

## 교육 영상

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Settings**에 접근할 수 있는 활성 B1 Admin 계정이 필요합니다.
- 시작하기 전에 이전 시스템에서 데이터를 내보내서 준비해 두세요.
- 이 도구는 초기 데이터 이전을 위한 것입니다. 이미 B1을 한동안 사용해 왔다면 다시 가져올 경우 중복 기록이 생길 수 있습니다.

</div>

## Transfer 도구 열기

1. **B1 Admin**에 로그인합니다.
2. [Jump 메뉴](../introduction.md#getting-around-with-the-jump-menu)(왼쪽 상단의 검색창)를 열고 **Settings**를 펼친 후 **Settings**를 클릭합니다.
3. 왼쪽 설정 메뉴 상단의 교회 이름 아래에 있는 **Import/Export** 링크를 클릭합니다.
4. 그러면 [transfer.b1.church](https://transfer.b1.church)에서 **B1 Transfer** 도구가 새 탭으로 열립니다.

Transfer 도구는 Source(원본), Preview(미리 보기), Destination(대상), Transfer(이전)의 네 단계로 진행됩니다.

---

## 1단계 - 원본 선택

데이터가 어디에서 오는지 선택하거나 **Detect format from file**(파일에서 형식 감지)을 클릭하여 도구가 형식을 제안하게 하세요.

- **B1 Database** — 호스팅된 B1 또는 **My own server**(직접 운영하는 서버)에서 B1 교회를 바로 읽습니다. **Hosted B1** 또는 **My own server**를 고른 뒤 로그인하고 **Load this church's data**를 클릭하세요. [호스팅 B1과 직접 운영하는 서버 사이 이동](#moving-servers)을 참고하세요.
- **B1 Backup** — B1 Backup 내보내기에서 만든 `.sqlite` 파일입니다. **B1 Database**에 불러오면 정기 헌금을 제외하고 백업에 든 내용이 복원됩니다([백업에 들어 있는 내용](./exporting-data.md#b1-backup-contents) 참고). 파일이 손상되었거나 B1 백업이 아니면 도구가 그 사실을 알리고 아무것도 가져오지 않습니다. 도구를 먼저 시험해 보려면 링크를 사용해 샘플 교회를 내려받으세요.
- **Custom CSV / Excel** — 사람 데이터가 들어 있는 모든 CSV 또는 Excel 파일입니다. 업로드 후에는 가져오기를 진행하기 전에 열을 B1 필드에 매핑해야 합니다.
- **B1 Import Zip** — B1의 이전 형식으로 된 CSV 파일의 zip입니다. 백업이 2026년 12월 23일에 단일 `.sqlite` 파일이 되기 전에 만든 내보내기를 복원할 때 사용하세요. 이 zip에는 메모, 캠페인, 약정, 정기 헌금이 없습니다.
- **Breeze** — 사람, 태그(그룹으로), 헌금, 메모.
- **Planning Center** — 사람, 가구, 헌금.
- **Tithe.ly** — 사람, 거래, 그룹.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash**, **TouchPoint** — 사람과 헌금.

파일을 업로드 영역으로 끌어다 놓거나, 클릭하여 찾을 수 있습니다. 그 밖의 플랫폼의 경우 사람 파일과 헌금 파일을 **함께** 고르세요. 먼저 zip으로 묶을 필요는 없습니다. 파일을 읽을 수 없으면 처음부터 다시 시작하는 대신 도구가 오류를 표시합니다.

---

## 1b단계 - 필드 매핑 (Custom CSV / Excel만 해당)

**Custom CSV / Excel**을 선택했다면, 파일을 업로드한 후 미리 보기로 넘어가기 전에 필드 매핑 화면이 나타납니다.

파일의 각 열은 샘플 값과 함께 나열됩니다. 각 열마다 드롭다운을 사용하여 일치하는 B1 필드를 선택하세요. 도구는 "First Name", "Email", "Zip Code" 같은 일반적인 열 이름을 자동으로 인식하지만, 모든 행을 검토하고 인식하지 못한 부분은 수정해야 합니다.

사용 가능한 B1 필드는 다음과 같습니다.

- First Name, Last Name, Middle Name, Nickname, Display Name, Title/Prefix, Suffix
- Email, Home Phone, Mobile Phone, Work Phone
- Address Line 1, Address Line 2, City, State, Zip Code
- Birth Date, Anniversary, Gender, Marital Status, Membership Status
- 가구 역할(Head, Spouse, Child), Grade
- 이름표 메모 — 이름표에 인쇄되는 알레르기 및 기타 짧은 메모로, 최대 20자입니다. 이보다 긴 메모는 잘리며, 미리 보기에서 경고가 표시되고 남을 내용이 나타납니다
- Household/Family Name — 값이 같은 사람들은 하나의 가구로 묶입니다. 가족을 함께 유지하려면 이 열을 매핑하세요. 성이 같은 것만으로는 충분하지 않으며, 값이 없는 사람은 각자 자신의 가구를 갖게 됩니다
- Group Name — 이름으로 사람을 그룹에 배정합니다
- **Custom Field (match by name)** — 열의 값을 교회의 [사용자 지정 사람 필드](../settings/custom-fields.md) 중 하나에 저장합니다. **B1 field name** 상자가 나타나며, 열 제목으로 채워져 있습니다. B1에 있는 필드 이름과 정확히 같도록 수정하세요(대소문자는 상관없습니다).
- **Form Answer (custom field)** — 열의 값을 사람의 기록에 연결된 사용자 지정 필드로 저장합니다. 이 옵션을 사용하면 양식의 이름을 입력하라는 안내가 나타납니다.

날짜는 `9/17/1994`와 같은 일반적인 형식으로 입력할 수 있으며 자동으로 변환됩니다. 사용자 지정 필드의 경우 Yes/No 필드는 Yes, No, Y, N, True, False, 1, 0 같은 값을 받으며, 객관식 필드는 선택지 텍스트 또는 그 값을 모두 받습니다.

:::info
가져오기 전에 B1 Admin의 [사용자 지정 팩](../settings/customizations.md)에서 사용자 지정 사람 필드를 만드세요. 가져오기가 끝나면 **Custom Fields** 단계에서 B1 필드와 일치하지 않는 열 이름을 나열하고, 필드 유형에 맞지 않는 값의 개수를 세어 보여 줍니다. 이런 값은 건너뛰며, 나머지 가져오기는 계속 완료됩니다.
:::

가져오지 않을 열은 **(Skip)**으로 설정할 수 있습니다. 계속 진행하려면 이름 필드(First Name 또는 Last Name) 중 하나 이상을 매핑해야 합니다.

**Confirm Mapping & Import**를 클릭하면 미리 보기로 진행합니다.

---

## 2단계 - 데이터 미리 보기

업로드 후 도구는 가져올 모든 내용의 미리 보기를 표시합니다. 탭을 사용하여 각 데이터 유형을 확인하세요.

- **People** — 가구별로 나열되며, 포함된 경우 사진도 표시됩니다.
- **Groups** — 캠퍼스, 예배, 시간, 분류별로 정리됩니다.
- **Attendance** — 세션 날짜, 그룹, 방문 횟수를 보여 줍니다.
- **Donations** — 배치, 펀드, 기부자, 금액을 보여 줍니다.
- **Forms** — 양식 이름과 내용 유형을 보여 줍니다.

탭 위에는 도구가 읽은 **People**, **Households**, **Groups**, **Gifts**, **Attendance**, **Forms** 개수가 표시되며, 일련의 검사를 실행합니다. 초록색 상자는 이전을 막는 항목이 없다는 뜻이며, 노란색 상자는 주의가 필요한 검사 항목(예: 파일에 헌금자가 없는 헌금)과 중복으로 보이는 사람의 수를 나열합니다. 금액이 없거나 기금 금액의 합이 헌금 총액과 맞지 않는 등 문제가 있는 헌금은 금액, 날짜, 헌금자, 배치, 기금으로 표시되므로 찾을 수 있습니다. 헌금이 **B1 Database**에서 왔다면 B1 Admin에서 수정한 다음 첫 단계부터 다시 시작하세요. B1이 저장하지 않을 데이터가 들어 있는 열도 함께 표시되므로 원본 파일을 보관하세요. 파일에 헌금이 있다면 **Giving summary**에 통화별 합계가 표시되어 기존 시스템과 비교할 수 있습니다.

파일을 수정하지 않고 문제를 고치려면 **Review and repair records**를 여세요. 여기서 하는 변경은 이번 이전에만 적용됩니다:

- **Find a person**은 이름, 이메일 또는 ID로 검색합니다. **Possible duplicates**를 클릭하면 파일의 다른 사람과 비슷해 보이는 사람만 나열합니다.
- 사람의 **First name**, **Last name**, **Email**, **Household key**(같은 키를 가진 사람은 한 가구로 묶입니다)를 편집하거나, **Exclude**를 클릭하여 제외할 수 있습니다. 사람을 제외하면 그 사람의 헌금, 출석, 그룹 구성원, 양식 제출 내용도 함께 빠집니다.
- **Clean email and phone spacing**은 불필요한 공백을 제거하고 이메일 주소를 소문자로 바꿉니다.
- 파일에 캠퍼스가 있다면 **Campus**를 고르고 **Keep only this campus's people and related records**를 클릭하여 한 캠퍼스만 이전할 수 있습니다. 익명 헌금은 제외되며, 펀드 같은 공유 설정은 유지됩니다.
- 헌금자가 파일에 없는 헌금은 **Assign all gifts for missing donor** 아래에서 사람을 골라 그 헌금을 그 사람에게 배정할 수 있습니다.
- **Reset review edits**는 위의 모든 변경을 되돌립니다.

매우 큰 교회의 경우 각 탭에는 기록의 앞부분만 나열됩니다. 그래도 전체 기록이 이전에 포함됩니다.

데이터가 이전 과정에서 손실되지 않는지 확인하려면 **Test B1 backup**을 클릭하세요. 도구가 브라우저에서 B1 백업 파일을 만들고 다시 읽어 들인 뒤, 개수나 헌금 합계의 차이를 보고합니다. 그 파일을 보관하려면 **Download test backup**을 클릭하세요.

계속하기 전에 주의 깊게 확인하세요. 잘못된 부분이 있다면 **Start Over**를 클릭하고 원본 파일을 수정하세요.

---

## 3단계 - 대상 선택

**Data to include**(포함할 데이터)에서 이전하지 않을 항목의 선택을 해제하세요: **People & Households**, **Groups & Members**, **Attendance**, **Donations**, **Forms & Submissions**. 그다음 **Send it to**(보낼 위치)에서 데이터를 보낼 곳을 고르세요:

- **B1 Database** — 호스팅된 B1 또는 직접 운영하는 서버의 B1 교회로 바로 가져옵니다. 로그인하면 도구가 현재 B1 기록을 확인한 뒤 교회 이름에 대한 **Review changes to**를 보여 주고([기존 사람과 일치 항목 검토](#reviewing-matches) 참조), 이어서 추가될 기록의 최종 개수를 보여 줍니다. **Start Transfer**를 클릭하여 확인하세요.
- **B1 Backup** — 사진을 포함한 데이터를 나중에 복원할 수 있는 `.sqlite` 파일 하나로 다운로드합니다. 파일은 암호화되지 않으므로 비공개로 보관하세요. [설정에서 데이터 내보내기](./exporting-data.md#full-data-export-from-settings)를 참고하세요.
- **Breeze Export Zip** — 데이터를 Breeze 형식으로 변환합니다.
- **Planning Center Zip** — 데이터를 Planning Center 형식으로 변환합니다.
- **Tithe.ly Export** 및 **CCB / Pushpay Export** — 데이터를 해당 시스템이 사용하는 형식으로 변환합니다.

Breeze, Tithe.ly, CCB / Pushpay 파일에서는 여러 기금에 나뉜 헌금이 기금마다 한 행씩 기록되며, 각 행에는 해당 기금의 금액이 담깁니다.

### 기존 사람과 일치 항목 검토 {#reviewing-matches}

**B1 Database**로 가져오면 도구는 들어오는 사람 각각을 B1에 이미 있는 사람과 비교하고, 가능성이 높은 일치 항목을 **Review possible duplicates** 아래에 나열합니다. 각 항목은 들어오는 사람과 기존 사람을 나란히 보여 주며(이름, 이메일, 전화번호, 주소, 생일, 가구), 어떤 항목이 일치했는지도 표시합니다. 일치하지 않는 생일은 주황색으로 표시됩니다. 들어오는 사람마다 다음 중 하나를 선택하세요:

- **Keep both**(기본값) — 들어오는 사람을 새 사람으로 추가합니다.
- **Link existing** — 새로 만드는 대신 기존 B1 사람과 가구를 사용합니다. 그 사람의 헌금, 출석 및 기타 기록이 그 사람에게 연결되며, 파일에 있는 새 가족과 픽업 연락처도 그 사람의 가구에 합류합니다. 연결된 가족이 서로 다른 B1 가구에 속해 있으면 사용할 가구를 고르세요.
- **Merge blank fields** — **Link existing**과 같이 연결하되, B1에 전화번호, 이메일 또는 생일이 없는 경우 기존 사람의 해당 정보를 채웁니다. B1에 이미 있는 값은 덮어쓰지 않으며, 사용자 지정 필드 값도 바뀌지 않습니다.
- **Skip and exclude related records** — 그 사람을 제외하고, 그 사람의 헌금 및 기타 기록도 함께 제외합니다.

**Link all unique name and contact matches**는 이름과 연락처가 B1의 한 사람과 정확히 일치하는 모든 사람을 연결합니다. **Reset all**은 모든 사람을 다시 **Keep both**로 되돌립니다. 목록 아래 줄에는 연결, 업데이트, 건너뛰기될 항목과 제외될 헌금 수가 합계로 표시됩니다. 병합될 사람이 있으면 **Start Transfer**를 사용하기 전에 **Apply the reviewed profile updates. Back up B1 first.**를 체크해야 합니다.

:::warning
교회를 자기 자신으로 복사하면 모든 내용이 중복됩니다. 데이터가 B1 교회에서 왔다면 도구가 대상으로 다른 서버나 교회를 고르라고 요청합니다.
:::

---

## 4단계 - 이전 {#step-4---run}

도구가 전송을 처리하며 각 단계의 진행 상황을 표시합니다.

- Campuses, Services, Times(캠퍼스, 예배, 시간)
- People(사람)
- 사진, 그리고 그룹, 픽업, 양식의 사진
- 메모
- Groups and Group Members(그룹 및 그룹 구성원)
- Donations(헌금), 캠페인, 약정
- Attendance(출석)
- Forms, Questions, Answers, Form Submissions(양식, 질문, 답변, 양식 제출)
- Custom Fields(사용자 지정 필드, 사용자 지정 필드 열을 매핑한 경우에만)
- Finishing the file or Compressing(파일 마무리 또는 압축 중, 대상이 파일인 경우에만 해당)

**B1 Database**가 대상이면 진행 카드의 제목은 **Import Progress**이며, 완료되면 **Import Complete!**(또는 **Import Completed with Errors**)가 표시됩니다. 파일 대상의 경우 같은 메시지에 **Export**라고 표시됩니다.

:::info
**B1 Backup** 또는 **B1 Import Zip**을 복원할 때, 파일에 없는 항목을 가리키는 기록은 가져오기를 중단하지 않고 건너뜁니다. 여기에는 파일에 없는 사람이나 그룹의 그룹 구성원 정보, 삭제된 그룹이나 사람의 출석 기록, 삭제된 예배 시간과 그룹 간의 연결이 포함됩니다. 어떤 예배 시간에도 연결되지 않은 출석 세션은 그대로 복원됩니다. 마찬가지로 내보낼 때 다운로드하거나 읽을 수 없는 사진은 제외되므로 **Photos** 단계가 계속 진행됩니다.
:::

**B1 Database**로 가져오기가 끝나면 **Verify the transfer**가 지금 B1에 있는 내용을 이전 상태 및 선택한 내용과 비교합니다. **Check database counts**를 클릭하면 기록 종류별 예상 개수와 현재 개수, 그리고 통화, 연도, 헌금자, 펀드, 배치, 상태별 헌금 합계를 볼 수 있습니다. 녹색 결과는 개수, 관계, 헌금 합계가 일치한다는 뜻이며, 그렇지 않다면 다른 것을 바꾸기 전에 차이를 검토하세요. **Download count report**는 비교 결과를 JSON 파일로 저장합니다. 여기에는 기록 ID와 헌금 합계가 포함되므로 비공개로 보관하세요.

**Recent activity on this browser**에는 최근 이전 20건까지(형식, 시각, 결과)가 나열됩니다. 기록일 뿐이며, 실행을 재개하거나 되돌릴 수는 없습니다.

단계가 실패하면 전송은 그 지점에서 멈춥니다. 가져오기의 경우 메시지에 일부 레코드가 이미 저장되었을 수 있다는 내용과 확인해야 할 배치가 표시됩니다. 다시 가져오기를 실행하기 전에 B1 Admin의 **Settings > Batches**에서 해당 배치를 확인하고, 필요하면 실행 취소하세요. 그렇지 않으면 사람이나 헌금이 두 번 들어갈 수 있습니다. 실패 전에 B1이 확인한 레코드에 대해서는 화면에서 **Undo Import**(가져오기 실행 취소)도 제공됩니다.

:::warning
전송이 진행 중일 때는 브라우저를 닫지 마세요. 모든 단계가 완료로 표시될 때까지 기다리세요.
:::

---

## 호스팅 B1과 직접 운영하는 서버 사이 이동하기 {#moving-servers}

교회를 호스팅 B1에서 직접 운영하는 서버로 옮기거나, 그 반대로 옮길 수 있습니다:

1. **Choose a data source** 아래에서 **B1 Database**를 클릭하고, 교회가 현재 있는 곳을 고르세요: **Hosted B1** 또는 **My own server**.
2. 직접 운영하는 서버라면 그 **API address**(API 주소)를 입력하세요. 보통은 B1 사이트 주소 뒤에 `/api`를 붙인 주소입니다. 그다음 **Connect**를 클릭하세요. 서버는 HTTPS를 사용해야 합니다.
3. 그 서버의 계정으로 로그인한 다음 **Load this church's data**를 클릭하세요.
4. 미리 보기를 확인하고 **Continue to Destination**을 클릭하세요.
5. **B1 Database**를 다시 클릭하고 다른 서버를 고른 뒤 그곳에 로그인하세요. 교회가 그 서버에 이미 있어야 합니다.
6. 검토 내용을 확인한 다음 **Start Transfer**를 클릭하세요. 완료될 때까지 탭을 열어 두세요.

사람 사진과 그룹, 픽업 연락처, 양식의 사진은 새 서버로 복사됩니다. 로그인, 역할, 결제 설정, 저장된 카드, 웹사이트 페이지, 메시지, 계획은 옮겨지지 않으며, 정기 헌금을 하는 헌금자는 다시 설정해야 합니다.

직접 운영하는 서버에서 도구를 열면 선택지는 **This server**, **Hosted B1**, **Another server**로 표시됩니다.

---

## 다른 플랫폼의 파일 준비하기 {#preparing-files-from-other-platforms}

각 종류의 데이터를 CSV 또는 Excel로 내보낸 다음, 1단계에서 파일을 한꺼번에 모두 고르세요. 열의 순서는 어떻게 되어 있어도 되지만, 헤더 행과 ID 열은 유지하세요. 사진을 가져오려면 각 사람의 ID 이름을 붙인 이미지 zip 파일을 추가하세요.

| 플랫폼 | 내보낼 항목 |
|---|---|
| Breeze | **Settings**의 내보내기 페이지에서 **People**, **Tags**, **Contributions**, **Notes**를 내보내세요. 태그는 파일 이름으로 인식되므로 Breeze가 정한 파일 이름을 그대로 두세요. |
| Planning Center | 사람 목록(또는 전체)을 CSV로, **Person ID**와 **Household** 열을 포함해 내보내세요. 헌금은 헌금자의 **Person ID**를 포함한 CSV로 내보내세요. |
| Tithe.ly | 사람, 그리고 이름, 이메일, 날짜, 금액, 기금 열이 보이는 거래 내역 |
| CCB / Pushpay | 개인과 **Transaction Detail** 보고서를 각각 개인 및 가족 ID와 함께 내보내세요. Pushpay Giving에서는 헌금자 이름과 이메일을 포함한 **Transactions**를 내보내세요. |
| Elvanto | **Member ID**와 가족 열이 있는 사람 보고서, 그리고 **Reports > Financial** 아래의 **Transactions** 보고서. 헌금자는 이름으로 매칭됩니다. |
| FellowshipOne | 사람은 보고서 **P9400**, 헌금은 **G1050** |
| Realm | **Individual Id**와 **Family Id**를 포함한 **Individual List (.csv)** 형식의 사용자 쿼리, 그리고 **Detailed Giving** 보고서 |
| Servant Keeper | 사람과 기여금을 Excel로 내보내세요. 각 파일에 **Individual ID**를 넣고, 사람 데이터에는 **Family ID**를 넣으세요. 기여금에는 **Account Name**, **Pay Type**, **Batch Date**를 유지하세요. |
| ACS | 사람은 **Individual ID**와 **Family ID**를 포함한 **Advanced Export**, 그리고 **Gift Detail Listing** 보고서 |
| ShelbyNext | **Full** 필드 옵션으로 **Export People to CSV**를, 헌금은 **User Id**와 함께 내보내세요. |
| Subsplash | **Giving**의 **Transactions**. 헌금자는 이 파일에서 추가됩니다. |
| TouchPoint | 사람에 대한 표준 Excel 내보내기(**PeopleId**와 **FamilyId** 포함), 그리고 헌금자 세부 정보 또는 헌금 |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch 및 그 밖의 프로그램 | **Custom CSV / Excel**을 사용하는 사람 스프레드시트. ChurchTrac은 열 이름을 빼고 내보내므로 먼저 헤더 행을 추가하세요. |

헌금은 ID로 사람과 매칭되며, ID가 없으면 이름과 이메일로 매칭됩니다. 사람 파일에 없는 이름이 있는 헌금자는 추가됩니다. 실패, 취소, 환불된 결제는 건너뜁니다. 미리 보기에는 제외된 모든 항목이 나열됩니다.

:::warning
이 플랫폼들은 내보낼 열을 직접 고르게 하며 언제든지 바꿀 수 있습니다. 이전하기 전에 미리 보기의 사람 수와 **Giving summary**를 기존 시스템과 비교하세요.
:::

---

## 가져온 후

전송이 완료되면 몇 분 동안 데이터를 확인하세요.

1. [People](../people/adding-people.md) 페이지를 열고 몇 개의 프로필을 확인합니다.
2. 이름, 이메일, 전화번호, 주소가 올바르게 들어왔는지 확인합니다.
3. 가구 연결이 유지되었는지 확인합니다. 원본에 값이 있다면 각 사람의 가구 역할(Head, Spouse, Child, Other)이 함께 옮겨집니다. B1 Backup, B1 Import Zip의 **householdRole** 열, Breeze나 Tithe.ly의 **Family Role**, CCB / Pushpay의 **Family Position**, 그리고 Custom CSV / Excel 파일에서 **Household Role**에 매핑한 열이 사용됩니다. "Head of Household", "Primary", "Wife", "Son" 같은 역할은 일치하는 B1 역할로 변환됩니다. 파일에 역할이 없는 사람은 **Other**로 설정되며, 다만 내보내기에서 자녀로 표시된 사람은 자녀로 유지됩니다. 역할은 [People](../people/adding-people.md#managing-households) 페이지의 사람 가구 설정에서 변경할 수 있습니다.
4. 가져온 그룹과 헌금 기록을 검토합니다.

문제가 있다면 People 페이지에서 개별 프로필을 수정할 수 있습니다. 또한 전송 도구를 다시 실행하여 백업용으로 [데이터를 내보낼](exporting-data.md) 수도 있습니다.

가져오기 자체가 잘못되었다면(잘못된 파일, 잘못 매핑된 열, 두 번 들어온 사람 등), 30일 이내에 가져오기 전체를 되돌릴 수 있습니다. **B1 Database**로 가져올 때마다 B1 Admin의 **Settings > Batches**에 *Import from `<source>` `<date>`*라는 이름의 배치가 기록됩니다. 여기에서 **Undo**를 클릭하면 가져오기로 만들어진 모든 항목이 제거되며, 그다음 파일을 고쳐서 다시 가져오면 됩니다. 가져온 후 누군가 수정한 기록은 그대로 남습니다. [배치](../settings/batches.md)를 참조하세요.

가져오기 결과가 화면에 남아 있는 동안 B1 Transfer에는 **Undo Import** 버튼도 있습니다. 이 버튼은 가져오기로 만들어진 기록을 삭제하며, 그 이후 편집한 기록도 포함됩니다. 가져오기가 기존 사람의 필드를 병합했다면 버튼은 **Undo changes**라고 표시되며, 그 필드는 이후 아무도 바꾸지 않은 경우에만 원래 값으로 돌아갑니다. 같은 가져오기의 배치를 **Settings > Batches**에서 따로 되돌리지 마세요. B1이 일부 기록이 삭제되었는지 확인할 수 없으면 도구가 그 개수를 알려 줍니다. **Undo Import**를 다시 클릭하면 삭제되지 않은 기록만 다시 시도합니다.
