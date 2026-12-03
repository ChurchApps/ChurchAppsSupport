---
title: "Open Lesson Format 도구"
description: "Lessons.church의 OLF 및 OLL 빌더를 사용하여 Open Lesson Format 장소 피드와 Open Lesson List 카탈로그를 작성하고, 업로드하고, 미리 보고, 인쇄하고, 내려받으세요."
---

# Open Lesson Format 도구

<div class="article-intro">

Lessons.church에는 JSON을 직접 쓰지 않고도 Open Lesson Format을 다룰 수 있는 두 가지 브라우저 도구가 있습니다. **Open Lesson Format Builder**(OLF 빌더)는 하나의 장소 피드(한 공과의 섹션과 작업)를 편집하고, **Open Lesson List Builder**(OLL 빌더)는 프로그램, 학습 과정, 공과, 장소 링크로 된 제공자 카탈로그를 편집합니다. 교회는 일정의 **Preview / Print**(미리 보기 / 인쇄) 버튼이나 공과의 **Export to OLF**(OLF로 내보내기)를 클릭해서도 OLF 빌더에 도달합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 필드 이름에 익숙해지도록 [Open Lesson Format](./open-lesson-format.md) 명세를 읽으세요
- Lessons.church에 로그인하세요. 도구는 `lessons.church/tools/olf`와 `lessons.church/tools/oll`에 있습니다

</div>

## Open Lesson Format Builder

`https://lessons.church/tools/olf`를 여세요. 페이지에는 세 개의 상자가 있습니다.

### Venue Details(장소 세부 정보)

피드의 머리글 항목을 입력합니다. **Program Name**(프로그램 이름), **Study Name**(학습 과정 이름), **Lesson Name**(공과 이름), **Lesson Image**(공과 이미지)(URL), **Lesson Description**(공과 설명)(마크다운), **Venue Name**(장소 이름)입니다.

### Sections(섹션)

1. **+ Section**(+ 섹션)을 클릭하고 **Name**(이름)을 입력한 다음 **Save**를 클릭합니다.
2. 섹션 행에서 **+ Action**(+ 작업)을 클릭합니다. 작업 양식에서:
   - **Action Type**(작업 유형)을 고릅니다: **Say**(말하기), **Do**(하기), **Play**(재생), **Note**(메모).
   - 선택 사항으로 "Leader"(리더)와 같은 **Role (Optional)**(역할(선택 사항))을 입력합니다. 피드는 역할이 바뀌는 첫 작업에 역할을 기록합니다.
   - Say, Do, Note의 경우 마크다운 편집기에 내용을 씁니다. Play의 경우 **Display Name**(표시 이름)을 입력하고 파일을 추가합니다.
   - Play 작업에서는 **Add File**(파일 추가)을 클릭하고 **Name**(이름), **URL**(직접 파일 링크)을 입력합니다. **Video Details**(영상 세부 정보) 아래에서는 선택 사항인 **Thumbnail**(썸네일), 브라우저에서 재생할 **Stream URL**(스트림 URL)(Vimeo나 YouTube 링크), **Loop Video**(영상 반복), **Seconds**(초)(길이이며, 반복할 때는 숨겨짐)를 입력할 수 있습니다. 파일을 저장하고 슬라이드쇼를 위해 반복합니다.
3. 작업의 **Save**를 클릭합니다. 작업은 유형, 내용 미리 보기, 파일 수와 함께 섹션 아래에 나타납니다.
4. 위아래 화살표로 섹션과 작업의 순서를 바꿉니다. 섹션 또는 작업 이름을 클릭하면 편집하거나 삭제할 수 있습니다.

### OLF File(OLF 파일)

- **Upload**(업로드) -- 컴퓨터에 있는 기존 `.json` 피드를 빌더로 불러옵니다.
- **Download**(내려받기) -- 현재 피드를 `olf.json`으로 저장합니다.
- **Print Preview**(인쇄 미리 보기) -- 교회가 쓰는 것과 같은 인쇄 대화 상자를 **Lessons.church**, **Color Coded**(색상 구분), **Script**(스크립트) 형식과 함께 엽니다.
- **Play Media**(미디어 재생) -- 모든 Play 작업의 파일을 Presenter Mode로 실행하여 URL이 작동하는지 확인합니다.

현재 피드의 JSON은 버튼 아래에 표시되며, 편집하는 동안 갱신됩니다.

### URL로 피드 불러오기

인코딩된 피드 URL과 함께 `?feedUrl=`를 추가하면 호스팅된 피드를 바로 열 수 있습니다. 예: `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. 공과의 **Share**(공유) 메뉴에 있는 **Export to OLF**와 일정의 **Preview / Print** 버튼이 바로 이런 방식으로 작동합니다. 불러온 피드를 편집해도 원본은 바뀌지 않으며, 변경 사항을 보관하려면 내려받으세요.

## Open Lesson List Builder

`https://lessons.church/tools/oll`을 열면 외부 제공자가 자신의 API URL에 게시하는 카탈로그를 만들 수 있습니다.

1. **+ Program**(+ 프로그램)을 클릭하고 **Id**, **Name**(이름), **Image**(이미지), **Description**(설명)(마크다운)을 입력합니다. ID는 카탈로그 안에서 고유해야 하고 시간이 지나도 바뀌지 않아야 합니다. 교회의 일정이 ID를 저장하기 때문입니다.
2. 프로그램 행에서 **+ Study**를 클릭하고 같은 네 개 항목을 입력합니다.
3. 학습 과정 행에서 **+ Lesson**을 클릭합니다. 공과에는 **Id**, **Name**, **Image**, **Description** 외에 **Parent take-home**(학부모용 가정 학습) 항목인 **Bottom line**(핵심), **Verse**(구절), **Question**(질문), **Optional note**(선택 메모)(마크다운)가 있습니다. 학부모에게 줄 내용이 없으면 비워 두세요.
4. 공과 행에서 **+ Venue**(+ 장소)를 클릭하고 장소의 **Id**, **Name**, 그 장소의 OLF 피드를 돌려주는 주소인 **API Url**을 입력합니다.
5. 화살표로 각 단계의 순서를 바꿀 수 있으며, 이름을 클릭하면 편집하거나 삭제할 수 있습니다.
6. **OLL File**(OLL 파일)에서 **Download**를 클릭하면 `lessons.json`을 저장하고, **Upload**를 클릭하면 저장된 카탈로그를 이어서 편집합니다. 여기에서도 `?feedUrl=`가 작동합니다.

내려받은 파일을 공개 URL에 올리고, 그 URL을 교회에 제공자의 **API URL**로 알려 주세요([타사 제공자](./third-party-providers.md) 참조).

:::warning
두 도구는 모두 브라우저 안에서만 작동합니다. 어떤 것도 Lessons.church에 저장되지 않으며, 페이지를 새로 고치면 저장하지 않은 작업이 사라지므로 자주 내려받으세요.
:::

## 관련 문서

- [Open Lesson Format](./open-lesson-format.md) -- 필드별 명세
- [타사 제공자](./third-party-providers.md) -- 교회가 카탈로그를 추가하는 방법
- [봉사자 안내서](../presenting/volunteer-guides.md) -- 인쇄 미리 보기의 인쇄 형식
