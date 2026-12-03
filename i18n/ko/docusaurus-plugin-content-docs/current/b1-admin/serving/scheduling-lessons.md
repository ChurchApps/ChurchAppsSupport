---
title: "B1 Admin에서 Lessons.church 수업 일정 잡기"
sidebar_label: "수업 일정 잡기"
description: "Lessons.church를 B1 Admin에 연결한 다음 수업을 일정에 넣거나, 시리즈를 일괄 예약하거나, 사역의 예배 계획에 연간 계획을 적용하세요."
---

# Lessons.church에서 수업 일정 잡기

<div class="article-intro">

B1 Admin은 [Lessons.church](https://lessons.church)와 직접 연동되므로, 예배 계획 안에서 교실에 쓸 커리큘럼을 바로 일정에 넣을 수 있습니다. 자원봉사자, 배정, 수업 콘텐츠를 모두 한곳에서 관리할 수 있습니다.

</div>

## 교육 동영상 {#training-video}

<YouTube id="weuZJQwA6w0" title="B1에서 수업 편집본을 매주 재사용하기" next="B1의 계획 템플릿, 작업, 워크플로" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>시작하기 전에</h4>

- 봉사 영역에서 사역을 설정하세요
- 활성 상태의 [Lessons.church](https://lessons.church) 계정이 있어야 합니다. 교회에 계정이 아직 없다면 먼저 그곳에서 가입하세요

</div>

:::tip 단계별 안내 따라하기
처음부터 끝까지 전체 설정 과정을 보고 싶으신가요? **<a href="/guides/freeplay-b1admin" target="_blank">단계별 가이드</a>** 에서 제공자 연결, 수업 일정 잡기, 교실 TV에 FreePlay 연결하기를 다룹니다. 짧은 영상과 글로 된 단계가 있어 진행하면서 하나씩 체크할 수 있습니다.
:::

## 1단계 — Lessons.church 계정 연결하기 {#link-your-lessonschurch-account}

이 설정은 사역마다 한 번만 하면 됩니다. 콘텐츠를 찾아보고 일정에 넣으려면 먼저 Lessons.church 계정을 연결해야 합니다.

1. [B1 Admin](https://admin.b1.church/)에 로그인한 다음 **Serving**(봉사)으로 이동하세요
2. 연결할 사역(예: 어린이 사역)을 여세요
3. 아래로 스크롤하여 **Content Providers**(콘텐츠 제공자) 섹션을 찾으세요
4. **Link New Provider**(새 제공자 연결)를 클릭하세요
5. 목록에서 **Lessons.church**를 선택하세요
6. 코드가 표시된 기기 인증 화면이 나타납니다
7. [lessons.church](https://lessons.church)에 로그인하고 코드를 입력하여 연결을 승인하세요
8. 승인되면 B1 Admin의 Lessons.church 아래에 **Linked**(연결됨)가 표시됩니다

:::info
Content Providers 섹션은 사역별로 있습니다. 여러 사역을 운영한다면(예: 어린이부와 청소년부), 각 사역마다 Lessons.church를 따로 연결해야 합니다.
:::

Lessons.church만 있는 것은 아닙니다. 같은 **Link New Provider** 목록에는 SignPresenter, The Bible Project, Jesus Film Project, GO! Curriculum, Dropbox, Google Drive, OneDrive를 포함하여 다른 커리큘럼 및 파일 소스도 있습니다. 어느 것이든 같은 방식으로 연결하면, 수업을 선택할 때 전환할 수 있는 제공자로 나타납니다. 로그인이 필요한 제공자는 두 가지 절차 중 하나를 사용합니다. 제공자 사이트에 입력하는 기기 코드(위의 Lessons.church처럼), 또는 로그인 팝업 창입니다(대화 상자에 *"Failed to open popup. Please allow popups for this site."*라고 표시되면 B1 Admin의 팝업을 허용하세요). 계정이 필요 없는 제공자는 선택하는 즉시 연결됩니다.

### 연결된 제공자 관리하기

연결된 각 제공자는 **Content Providers**(콘텐츠 제공자) 카드에 로고, **Linked**(연결됨)라는 표시와 함께 나열되며, 만료되는 계정이라면 **Expires:**(만료:) 날짜도 표시됩니다. 로그인이 만료되면 해당 줄에 대신 **Token expired - please re-link**(토큰 만료 - 다시 연결하세요)라고 표시되며, 수정할 때까지 그 제공자의 수업은 불러와지지 않습니다.

- 연결을 해제하지 않고 제공자에 다시 로그인하려면 **Refresh**(새로 고침) 아이콘을 클릭하세요. **Token expired**가 보이거나 제공자의 콘텐츠가 나타나지 않을 때 사용하세요.
- 이 사역에서 제공자의 연결을 끊으려면 **Unlink**(연결 해제)를 클릭하세요. 이미 수업이 들어 있는 계획은 예배 순서를 유지하지만, 다시 연결하기 전까지는 새 수업을 찾아볼 수 없습니다.
- **Link New Provider**(새 제공자 연결)에는 아직 연결되지 않은 제공자만 나타납니다.

### 사용자 지정 제공자 추가하기 {#adding-a-custom-provider}

교회가 자체 미디어 라이브러리를 제공자 설정 파일(`https://` 주소에 호스팅된 `.json` 파일)로 게시한다면, 교회의 모든 사역의 **Link New Provider** 목록에 추가할 수 있습니다. **Edit Church Settings**(교회 설정 편집) 권한이 필요합니다.

1. 설정에서 콘텐츠 제공자 섹션을 엽니다. **Link New Provider**(새 제공자 연결) 창 아래의 **Custom Providers**(사용자 지정 제공자)를 클릭하거나, [점프 메뉴](../introduction.md#getting-around-with-the-jump-menu)에서 **Settings > Settings**를 고른 다음 왼쪽 목록의 **Content Providers**(콘텐츠 제공자)를 클릭하세요.
2. **Add Provider**(제공자 추가)를 클릭합니다.
3. 파일의 주소를 **Config URL**에 입력하고 **Add Provider**를 클릭합니다. B1 Admin은 먼저 파일을 불러와 확인합니다. `https://`로 시작하지 않는 주소이거나 올바른 제공자 설정이 아닌 파일이면, 이유와 함께 거부됩니다.

제공자는 각 사역의 **Link New Provider** 목록에 나타나며, 연결한 뒤에는 그 사역의 **Content Providers** 카드에도 **Custom**(사용자 지정) 태그와 함께 나타납니다. 다른 제공자와 같은 방식으로 연결하세요.

설정의 콘텐츠 제공자 섹션으로 돌아가면, 각 사용자 지정 제공자가 이름과 주소와 함께 나열됩니다. **Could not reach URL**(URL에 연결할 수 없음) 태그는 B1 Admin이 마지막으로 시도했을 때 파일을 불러올 수 없었다는 뜻입니다. 파일을 바꾼 뒤에는 **Refresh config**(설정 새로 고침)를 클릭하여 B1 Admin이 새 버전을 가져오게 하거나, **Delete**(삭제)를 클릭하여 교회에서 제공자를 제거하세요.

:::info
제공자 파일의 형식은 [사용자 지정 제공자 가이드](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md)(추가 양식의 **Learn how to create one**(만드는 방법 알아보기) 링크)에 설명되어 있습니다. 같은 파일을 FreePlay TV에도 추가할 수 있습니다. FreePlay 문서의 [사용자 지정 제공자 추가하기](../../freeplay/content-providers/connecting-providers.md#adding-a-custom-provider)를 참고하세요. 여기에서 추가한 사용자 지정 제공자는 FreePlay Admin의 **Providers**(제공자) 페이지에도 나타나며, 그곳에서 추가한 제공자도 여기에 나타납니다([사용자 지정 제공자](../../freeplay/scheduled-mode/building-playlists.md#custom-providers) 참고).
:::

## 2단계 — 수업 일정 잡기 {#step-2--schedule-a-lesson}

연결이 끝나면 계획에서 바로 수업 일정을 잡을 수 있습니다.

1. B1 Admin에서 **Serving → Plans**(봉사 → 계획)로 이동하세요
2. 사역 탭을 선택한 다음 **Add Plan Type**(계획 유형 추가)을 클릭하세요(사역에 아직 계획 유형이 없다면 **Create Plan Type**(계획 유형 만들기)). 계획 유형에 어린이 예배 또는 주일학교처럼 이름을 붙이세요
3. 방금 만든 계획 유형을 클릭한 다음 **Schedule Lesson**(수업 일정 잡기)을 클릭하세요. 이 메뉴에서 수업 하나를 예약하거나, 시리즈를 일괄 예약하거나, **Apply Year Plan**(연간 계획 적용)을 선택하여 Lessons.church에서 게시된 연간 순서를 넣을 수 있습니다
4. 수업의 **Scheduled Date**(예약 날짜)를 선택하세요(기본값은 다가오는 주일)
5. **Select Lesson**(수업 선택)을 클릭하세요. 콘텐츠 탐색 대화 상자가 열립니다
6. 대화 상자가 열리면 제공자로 **Lessons.church**가 선택되어 있습니다(또는 이 계획 유형의 이전 수업에 사용한 제공자). 다른 제공자를 연결했다면, 대화 상자 상단에서 전환할 수 있습니다
7. 콘텐츠를 탐색하세요.
   - **Program**(프로그램)을 선택하세요(예: "Bible Stories for Kids"(어린이를 위한 성경 이야기))
   - 그 프로그램 안에서 **Study**(스터디)를 선택하세요(예: "Creation and Early Stories"(창조와 초기 이야기))
   - 특정 **Lesson**(수업)을 선택하세요
   - **Venue**(대상)를 선택하세요. 이는 연령대별 버전의 수업입니다

   다른 제공자는 콘텐츠를 다르게 구성합니다. 예를 들어 **GO! Curriculum**은 **Elementary**(초등) 또는 **Preschool**(유아)로 시작한 다음, 시리즈, 그다음 수업 자체로 이어집니다. 이 경우 고를 대상(Venue)은 없습니다.
8. **Associate Lesson**(수업 연결)을 클릭하여 확인하세요
9. 자원봉사자에 대한 **copy option**(복사 옵션)을 선택하세요.
   - **Nothing**(없음) -- 새 계획이며, 자원봉사자는 이월되지 않습니다
   - **Positions Only**(자리만) -- 이전 계획의 자원봉사 역할을 복사하지만, 누가 배정되었는지는 복사하지 않습니다
   - **Positions and Assignments**(자리와 배정) -- 역할과 배정된 자원봉사자를 모두 복사합니다 *(가장 흔한 선택)*
10. **Save**(저장)를 클릭하세요

계획이 만들어지고 자동으로 이름이 붙습니다(예: "Feb 23 - Elementary"). 자원봉사자는 계획을 열어 자신의 배정을 확인하고 주일 전에 수업 콘텐츠를 미리 볼 수 있습니다.

:::warning
교실의 연령대에 맞는 **Venue**(대상)를 반드시 올바르게 선택하세요. 잘못된 대상을 고르면 자원봉사자는 다른 연령 수준을 위해 만든 콘텐츠를 보게 됩니다.
:::

## 시리즈 일괄 예약하기 {#bulk-schedule-a-series}

같은 시리즈의 수업 여러 개를 한 번에 예약하려면 **Schedule Lesson → Bulk Schedule**(수업 일정 잡기 → 일괄 예약)을 클릭하세요.

1. **Starting Lesson**(시작 수업) 아래에서 **Select Lesson**을 클릭하고 예약하려는 첫 번째 수업을 선택하세요
2. **Start Date**(시작 날짜)를 설정하고 **Interval**(간격)(**Weekly**(매주) 또는 **Bi-Weekly**(격주))를 선택하세요
3. 이전 계획에서 복사할 항목(**Nothing**(없음), **Positions Only**(자리만), 또는 **Positions and Assignments**(자리와 배정))을 선택하세요
4. 목록을 검토하세요. 시작 수업과 그 시리즈의 나머지 수업이 각각 날짜와 함께 표시됩니다. 건너뛰고 싶은 수업은 체크를 해제하세요
5. **Save**를 클릭하면 수업마다 계획이 하나씩 만들어집니다

Lessons.church의 경우, 목록에는 각 수업이 사용할 **Venue**(대상)도 표시됩니다. 시작 수업에서 선택한 대상과 이름이 일치하는 대상이 사용되며, 해당 수업에 그 대상이 없으면 다른 대상이 사용되고 **substituted**(대체됨)로 표시됩니다. GO! Curriculum처럼 수업에 대상 단계가 없는 제공자는 수업을 바로 예약하며, Venue 열은 숨겨집니다.

## 모든 수업의 일부만 남기기 {#keeping-only-part-of-every-lesson}

교실에서 모든 수업의 같은 부분(예: 시작 영상, 암송 구절, 이야기 질문)만 사용하고 나머지는 현장에서 진행한다면, 계획마다 편집하는 대신 계획 유형별로 한 번만 편집본을 저장할 수 있습니다.

1. 일정이 잡힌 수업 계획 하나를 열고 **Edit order of service**(예배 순서 편집)를 클릭한 다음 **Customize**(맞춤 설정)를 클릭하세요
2. 평소처럼 사용하지 않는 섹션을 삭제하세요. 섹션 안에서 한 단계만 남기려면(예: 암송 구절 영상), 그 섹션을 펼쳐 단계들을 보이게 한 다음 나머지를 삭제하세요
3. 예배 순서 아래에서 **Use this for every lesson in Elementary**(모든 Elementary 수업에 이것을 사용)를 클릭하세요(링크에는 계획 유형 이름이 표시됩니다)
4. 유지할 부분의 목록을 확인하세요. 이미 일정이 잡힌 다가오는 수업도 이 계획 유형에 맞게 편집하려면 **Also trim the upcoming lessons already scheduled**(이미 예약된 다가오는 수업도 편집)를 체크된 상태로 두세요(이렇게 하면 해당 수업의 예배 순서가 대체됩니다)
5. **Save**를 클릭하세요

이후 이 계획 유형에 **Schedule Lesson**, **Bulk Schedule**, **Apply Year Plan**, 또는 (계획의 예배 순서에서) **Associate Lesson**으로 예약되는 모든 수업은 같은 부분만 남긴 상태로 준비되므로, FreePlay는 교실 TV에서 그 부분만 재생합니다. 부분은 이름으로 매칭되므로, 약간 이름이 바뀐 섹션("Big Bible Story Questions" 대신 "Bible Story Questions")도 여전히 찾습니다. 매주 이름이 바뀌는 섹션 안의 단계(예: 구절 이름을 따서 붙인 암송 구절 영상)는 섹션 안에서의 위치로 유지됩니다.

수업이 이 패턴에 맞지 않으면(부분이 없거나, 그 주에 영상이나 이미지가 없거나, 이름이 아닌 위치로 유지된 경우), 해당 계획은 매칭된 항목만 남긴 상태로 편집되며 표시가 붙습니다. 계획 목록의 계획 아래와 계획 페이지 상단에 경고가 나타나며, 사역의 리더에게 알림이 전송됩니다. 주일 전에 그 계획의 예배 순서를 확인하세요. 예배 순서를 편집하거나 **Dismiss**(무시)를 클릭하면 경고가 사라집니다. 수업의 어떤 부분도 매칭되지 않으면 수업은 그대로 두고 표시를 붙입니다.

이미 예배 순서가 있는 계획은 예약될 때 변경되지 않습니다. 저장된 편집본을 바꾸려면 다른 계획을 맞춤 설정한 다음 **Replace the saved trim for Elementary**(Elementary의 저장된 편집본 바꾸기)를 클릭하세요(여기에서도 계획 유형 이름이 표시됩니다). 편집을 중단하려면 계획 유형의 **Edit** 대화 상자를 열고 **Lesson trim**(수업 편집본) 옆의 **Clear**(지우기)를 클릭하세요.

## GO! Curriculum 리더 가이드 {#go-curriculum-leader-guides}

GO! Curriculum 수업을 예약하면, 계획의 예배 순서는 수업의 **Large Group**(대그룹) 리더 가이드를 바탕으로 만들어집니다. 가이드의 각 부분이 섹션이 되며, 각 섹션 안의 단계는 유형(예: say(말하기), do(하기), play(재생), note(메모))과 텍스트와 함께 나열됩니다. 영상이나 다른 미디어를 재생하는 단계에는 해당 파일이 함께 들어가므로, 순서대로 재생됩니다. (Large Group 가이드가 없는 수업은 미디어 파일의 단순 목록으로 대체됩니다.)

소그룹 자료가 있는 각 시리즈에는 **Small Group Guides**(소그룹 가이드) 폴더도 있습니다. 폴더를 열고 수업을 고르면 그 수업의 **Small Group**(소그룹) 가이드를 예약할 수 있습니다. 이름은 "Lesson Name - Small Group"(수업 이름 - 소그룹)처럼 붙습니다. 별도의 소그룹 계획 유형에 유용합니다. 소그룹 가이드는 대부분 토론 단계이며, 보통 미디어가 없습니다. 이 폴더가 목록 맨 앞에 있으므로, 이 폴더 안의 수업에서 시리즈를 일괄 예약해도 이 폴더는 포함되지 않습니다.
## 연간 계획 적용하기 {#apply-a-year-plan}

커리큘럼 발행사가 Lessons.church에 연간 계획을 게시했다면, 한 단계로 전체 순서를 이 계획 유형에 불러올 수 있습니다.

1. **Schedule Lesson → Apply Year Plan**(수업 일정 잡기 → 연간 계획 적용)을 클릭하세요
2. 게시된 연간 계획을 선택하세요
3. 계획이 달력 기준이라면(예: Ark Kids), **target year**(대상 연도)를 선택하세요. 부활절과 성탄절 학습은 그 해의 날짜에 맞춰집니다. 연중 일부만 예약하는 경우 첫 수업일과 마지막 수업일을 조정하세요.
4. 계획이 달력 기준이 아니라면, 첫 수업 날짜를 설정하세요(1주차가 그 날짜에 배정되고, 이후 주는 7일 간격입니다). 그리고 몇 주를 만들지(12, 24, 44, 52) 선택하세요.
5. 필요하면 이전 계획에서 자원봉사 자리를 복사하세요
6. 목록을 미리 보세요. 원하지 않는 주는 체크를 해제하세요. 그 구간의 이후 수업은 빈 자리를 남기지 않고 다음 비어 있는 주일로 옮겨집니다. 달력 기준 계획의 경우 이미 계획이 있는 날짜는 같은 방식으로 건너뜁니다.
7. 저장하세요. 각 주는 평소처럼 편집할 수 있는 봉사 계획이 됩니다. 수업, 자원봉사자, 날짜를 바꿀 수 있습니다. FreePlay는 그 주의 계획에 있는 내용을 재생합니다.

:::tip
**미리 계획하세요** -- 여러 주의 수업을 한 번에 예약하면 팀이 미리 준비할 수 있습니다. 계획 보기의 지난 수업 목록을 사용하면 콘텐츠를 실수로 반복하지 않을 수 있습니다.
:::

## 수업 콘텐츠 맞춤 설정하기 {#customizing-lesson-content}

수업을 예약한 후에는 특정 교실에 맞게 조정할 수 있습니다. 해당되지 않는 섹션을 삭제하거나, 교실에서 쓰지 않는 역할을 숨기거나, 선호하는 흐름에 맞게 콘텐츠 순서를 바꿀 수 있습니다. 맞춤 설정은 한 교실에만 저장하거나, 교회의 모든 교실에 적용할 수 있습니다.

단계별 방법은 [수업 맞춤 설정](/docs/lessons-church/customization/customizing-lessons) 가이드를 참고하세요.

## FreePlay로 교실 TV에서 수업 재생하기 {#playing-lessons-on-a-classroom-tv-with-freeplay}

B1 Admin에서 수업을 예약하면 **[FreePlay](/docs/freeplay/)** 와 완벽하게 연동됩니다. FreePlay는 ChurchApps의 교실 TV와 Fire Stick용 무료 미디어 플레이어입니다. 계획 설정이 끝나면 FreePlay가 Lessons.church에서 수업 콘텐츠를 직접 가져와 교실에서 전체 화면으로 재생할 수 있습니다. 교사는 TV 리모컨으로 진행 속도를 조절하며, 수업 흐름에 따라 영상과 슬라이드를 넘길 수 있습니다.

이렇게 하면 자원봉사자는 휴대폰에서 계획을 보고, 콘텐츠는 교실 TV에서 재생됩니다. 별도의 설정도, USB 드라이브도, 마지막 순간의 혼란도 없습니다.

[FreePlay를 콘텐츠 제공자에 연결하는 방법 →](/docs/freeplay/content-providers/connecting-providers)

## 커리큘럼 제공업체가 목록에 없나요? {#dont-see-your-curriculum-provider}

지원되는 제공업체 목록은 계속 늘어나고 있습니다. 교회가 사용하는 커리큘럼 제공업체가 아직 B1 Admin에 나타나지 않는다면 저희에게 알려 주세요. 추가할 수 있도록 노력하겠습니다.

아래 메시지를 복사하여 커리큘럼 제공업체에 바로 보내셔도 됩니다. 제공업체가 저희에게 연락하면 연동을 설정하겠습니다.

---

> **제목: ChurchApps 연동 요청**
>
> 안녕하세요, [커리큘럼 제공업체 팀],
>
> 저희는 귀사의 커리큘럼을 좋아하며 매주 아이들과 함께 사용하고 있습니다. 또한 ChurchApps로 자원봉사자와 예배 계획을 관리하고, FreePlay(freeplay.church)로 교실 TV에서 수업 콘텐츠를 재생합니다. 저희 교사들에게는 큰 변화였습니다.
>
> 지금은 귀사의 커리큘럼을 따로 관리해야 합니다. 하지만 귀사가 ChurchApps와 연동된다면, 예배 계획 안에서 귀사의 수업을 바로 예약하고 교실 화면에서 FreePlay로 재생할 수 있습니다. 이미 사용 중인 도구를 떠나지 않고도 가능합니다.
>
> ChurchApps는 이미 여러 커리큘럼 제공업체와 협력하고 있으며, 귀사와도 함께 일할 준비가 되어 있습니다. **support@churchapps.org**로 연락해 주시겠어요? 대화를 시작할 수 있다면 정말 기쁘겠습니다!
>
> 감사합니다!

---

## 관련 문서 {#related-articles}

- [예배 계획](./plans.md)
- [예배 순서](./service-order.md)
- [수업 맞춤 설정](/docs/lessons-church/customization/customizing-lessons)
- [FreePlay — 교실 TV에서 수업 재생하기](/docs/freeplay/content-providers/playing-content)
- [Lessons.church 일정 가이드](/docs/lessons-church/classrooms/scheduling-lessons)
- [B1 앱에서 가르치기](/docs/lessons-church/presenting/b1-teacher-view)
- [교실 페이지, 피드 및 B1 그룹](/docs/lessons-church/classrooms/sharing-and-feeds)
