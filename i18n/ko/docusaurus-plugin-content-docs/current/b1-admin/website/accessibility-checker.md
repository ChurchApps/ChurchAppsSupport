---
title: "접근성 검사기"
description: "게시하기 전에 B1 Admin 페이지 편집기의 접근성 검사를 실행하여 누락된 대체 텍스트, 낮은 색 대비, 제목 순서 문제, 빈 링크를 찾으세요."
---

# 접근성 검사기

<div class="article-intro">

페이지 편집기에는 기본으로 제공되는 접근성 검사가 있습니다. 화면 읽기 프로그램을 사용하거나 시력이 약한 방문자가 페이지를 이용하기 어렵게 만드는 가장 흔한 문제를 확인합니다. 편집기의 내용을 대상으로 실행되며, 주의가 필요한 섹션을 가리키고 무엇을 바꿔야 하는지 알려 줍니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- [페이지 편집기](./page-editor.md)에서 페이지나 블록을 여세요
- **Edit Content**(content.edit) 권한이 필요합니다

</div>

## 검사 실행하기 {#running-the-check}

1. 편집기 도구 모음에서 **Check accessibility**(접근성 검사) 아이콘(**Add Content** 오른쪽에 있는, 두 팔을 벌린 사람 그림)을 클릭하세요. 페이지에 문제가 있으면 아이콘에 문제 개수가 적힌 주황색 배지가 붙고, 설명 풍선말에는 *N accessibility issues to review*(검토할 접근성 문제 N개)가 표시됩니다.
2. 오른쪽에 **Accessibility**(접근성) 패널이 열리며, 부제목은 **Fix these before publishing your page**(페이지를 게시하기 전에 이것들을 고치세요)입니다. 맨 위 막대에는 *N errors*(오류 N개)와 *N warnings*(경고 N개)로 합계가 표시됩니다.
3. 문제는 먼저 **Whole page**(전체 페이지)(누락된 H1처럼 페이지 전체에 속하는 문제) 아래에 묶이고, 그다음 페이지 순서대로 **Section 1**(섹션 1), **Section 2**(섹션 2) 등의 아래에 묶입니다. 각 문제에는 규칙 칩 -- **Missing Alt Text**(대체 텍스트 누락), **Low Contrast**(낮은 대비), **Heading Order**(제목 순서), **Empty Link Text**(빈 링크 텍스트) 중 하나 -- 과 무엇을 고쳐야 하는지 설명하는 문장이 표시됩니다.
4. 섹션 제목 옆의 **Show in page**(페이지에서 보기)(십자선) 아이콘을 클릭하면 편집기가 그 섹션으로 스크롤되고 강조 표시됩니다.
5. 섹션이나 요소의 설정에서 문제를 고치고 **Save**를 클릭하세요. 패널은 작업하는 동안 페이지를 다시 검사합니다. 남은 문제가 없으면 **No accessibility issues found**(접근성 문제가 없습니다)와 함께 *Images have alt text, colors meet contrast minimums, and headings are in order.*(이미지에 대체 텍스트가 있고, 색상이 최소 대비를 충족하며, 제목 순서가 맞습니다.)라는 메모가 나타납니다.

패널 머리글의 **X**를 클릭하면 닫힙니다. 도구 모음 아이콘의 배지는 편집하는 동안 현재 개수를 계속 보여 줍니다.

## 검사 항목 {#what-is-checked}

### 누락된 대체 텍스트(오류) {#missing-alt-text}

대체 텍스트는 화면 읽기 프로그램이 그림 대신 읽어 주는 내용입니다. 검사기는 다음을 표시합니다.

- 사진이 있는데 **Photo Label**(사진 레이블)이 비어 있는 **Image**(이미지), **Text with Photo**(사진이 있는 텍스트), **Card**(카드) 요소. 메시지: *Image is missing alt text. Add a description so screen readers can convey it.*(이미지에 대체 텍스트가 없습니다. 화면 읽기 프로그램이 전달할 수 있도록 설명을 추가하세요.)
- **Alt Text**(대체 텍스트)가 없는 **Gallery**(갤러리) 사진. 메시지: *Gallery image 2 is missing alt text.*(갤러리 이미지 2에 대체 텍스트가 없습니다.)(갤러리에서 그 사진의 위치와 함께 표시됩니다)

고치려면 요소를 열고 그림을 짧은 문구로 설명하세요. 무엇을 보여 주는지, 그리고 왜 그곳에 있는지를 적으세요. 후기 사진은 장식용으로 간주되어 검사하지 않습니다.

### 낮은 대비(경고) {#low-contrast}

텍스트는 읽을 수 있도록 배경과 충분한 대비가 있어야 합니다. **Background**(배경)가 특정 색(팔레트 견본이 아니라 `#336699` 같은 16진수 값)인 각 섹션에 대해, 검사기는 섹션의 **Text Color**(텍스트 색)와 **Heading Color**(제목 색)를 그 배경과 비교합니다. 4.5:1 비율보다 낮은 것은 표시되며, 예를 들어 *Text #EEEEEE on background #FFFFFF has a 1.17:1 contrast ratio, below the 4.5:1 minimum.*(배경 #FFFFFF 위의 텍스트 #EEEEEE의 대비 비율은 1.17:1로, 최소 기준 4.5:1보다 낮습니다.)처럼 나타납니다.

고치려면 섹션의 **Colors**(색상)를 열고 **Suggested**(추천) 탭에서 조합을 고르거나(그 조합은 대비를 고려해 선택되었습니다), 더 어둡거나 밝은 맞춤 색을 고르세요. 팔레트 견본이나 이미지 배경을 쓰는 섹션은 검사하지 않으므로, 그런 섹션은 직접 읽기 쉬운지 확인하세요. 어두운 **Overlay Color**(오버레이 색)와 더 높은 **Background Opacity**(배경 불투명도)를 쓰면 사진 위의 텍스트가 잘 보입니다.

### 제목 순서(경고) {#heading-order}

제목은 화면 읽기 프로그램 사용자에게 페이지의 개요를 제공합니다. 검사기는 **Text**(텍스트), **Text with Photo**(사진이 있는 텍스트), **Card**(카드)의 텍스트와 **Expandable**(펼침) 설명 안의 제목을 페이지 순서대로 읽고 다음을 알려 줍니다.

- *This page has no H1 heading. Add one top-level heading as the page title.*(이 페이지에는 H1 제목이 없습니다. 페이지 제목으로 최상위 제목을 하나 추가하세요.)(**Whole page** 아래에 나열됩니다)
- 이 페이지에는 H1 제목이 둘 이상 있습니다. 페이지 제목으로는 H1을 하나만 쓰세요.
- 제목 수준이 H2에서 H4로 건너뜁니다. 제목 수준은 한 단계씩 올리세요.

고치려면 텍스트 요소를 열고 리치 텍스트 도구 모음에서 제목 스타일을 바꾸세요. 페이지 제목에는 **Heading 1**(제목 1)을 하나 쓰고, 각 주요 부분에는 **Heading 2**(제목 2), 그 아래에는 **Heading 3**(제목 3)을 쓰는 식입니다. 제목이 전혀 없는 페이지는 표시되지 않습니다.

### 빈 링크 텍스트(경고) {#empty-link-text}

읽을 내용이 없는 링크는 "link"(링크)라고만 읽힙니다. 검사기는 다음을 표시합니다.

- 리치 텍스트 안에 있으면서 텍스트, 제목, 이미지 대체 텍스트가 없는 링크. 메시지: *A link has no readable text. Add text so its purpose is clear.*(읽을 수 있는 텍스트가 없는 링크가 있습니다. 목적이 분명하도록 텍스트를 추가하세요.)
- **URL**은 있지만 **Text**(텍스트)가 없는 **Button Link**(버튼 링크). 메시지: *This button links to /visit but has no text label.*(이 버튼은 /visit로 연결되지만 텍스트 레이블이 없습니다.)(버튼의 URL과 함께 표시됩니다)
- **Link URL**은 있지만 **Title**(제목)과 텍스트가 없는 **Card**(카드). 메시지: *This card links to /groups but has no title or text.*(이 카드는 /groups로 연결되지만 제목이나 텍스트가 없습니다.)(카드의 URL과 함께 표시됩니다)

고치려면 버튼이나 카드에 어디로 가는지 알려 주는 레이블을 붙이세요("여기를 클릭" 대신 "방문 계획 세우기" 같은 식으로). 또는 텍스트에 있는 쓸데없는 링크를 지우세요.

:::info
이 검사는 페이지 내용만 다룹니다. 내비게이션 바, 바닥글, 교회 데이터(설교, 그룹, 캘린더)를 가져오는 요소는 이미 접근성을 고려해 만들어져 있습니다. 블록의 경우 편집기에서 블록을 열고 그곳에서 검사를 실행하세요.
:::

## 관련 문서

- [페이지 편집기 사용하기](./page-editor.md) -- 검사가 있는 위치와 섹션 및 요소 편집 방법
- [요소 참고서](./element-reference.md) -- 각 요소의 대체 텍스트, 제목, 링크 필드가 어디에 있는지
- [외관](./appearance.md) -- 읽기 쉬운 조합이 담긴 사이트 전체 팔레트 선택하기
