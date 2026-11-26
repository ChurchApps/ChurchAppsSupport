---
title: "파일 및 미디어 관리"
description: "묶음, 자원, 변형, 에셋, 외부 Vimeo 동영상을 사용해 Lessons.church 프로그램, 스터디, 수업에 동영상, 슬라이드, 인쇄물을 업로드하세요."
---

# 파일 및 미디어 관리

<div class="article-intro">

수업이 사용하는 모든 동영상, 슬라이드 덱, 인쇄물은 프로그램, 스터디, 수업의 **Files**(파일) 탭에 있습니다. 파일은 묶음(교회가 내려받는 zip 파일), 자원(예: "Lesson 1 Video"(수업 1 동영상)처럼 하나의 논리적 항목), 그리고 실제 파일을 담는 변형과 에셋으로 정리됩니다. 이 가이드는 그 구조와 각 수준에서 업로드하는 방법을 설명합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- Lessons.church의 관리자 권한이 필요합니다([관리 개요](./index.md) 참고)
- 파일을 준비하세요. 동영상은 MP4 또는 WebM, 슬라이드는 JPEG 또는 PNG, 인쇄물은 PDF입니다

</div>

## Files 탭 열기 {#opening-the-files-tab}

1. **Admin**(관리)에서 왼쪽 열의 프로그램을 고르세요. 스터디나 수업 단계에서 작업하려면 스터디 카드나 수업 행을 클릭하세요.
2. 오른쪽 패널에서 **Files**(파일) 탭을 클릭하세요. 제목에는 항목 이름 뒤에 **Files**가 붙어 표시됩니다(예: "Lesson 1 Files"(수업 1 파일)).

프로그램 단계에 첨부된 파일은 그 프로그램의 모든 수업에서 사용할 수 있고, 스터디 단계의 파일은 그 스터디의 모든 수업에서 사용할 수 있습니다. 파일은 의미가 통하는 가장 낮은 단계에 첨부하세요.

## 파일 구성 방식 {#how-files-are-organized}

- **Bundle**(묶음) -- "Lesson 1 Media"(수업 1 미디어)나 "Printables"(인쇄물)처럼 이름이 붙은 자원 묶음입니다. Lessons.church는 묶음마다 zip 파일 하나를 만들며, 그 zip이 수업 페이지의 장소 **Downloads**(다운로드) 목록에 나타납니다.
- **Resource**(자원) -- 묶음 안의 항목 하나로, "Countdown Video"(카운트다운 동영상)나 "Memory Verse Slides"(암송 구절 슬라이드) 같은 것입니다. Play(재생)와 Download(다운로드) 동작은 자원을 가리킵니다.
- **Variant**(변형) -- 자원의 내려받을 수 있는 버전으로, 고해상도 MP4나 PDF 같은 것입니다. 변형은 내려받기용으로 제공되며, 에셋이 없을 때는 재생기에서도 사용됩니다.
- **Asset**(에셋) -- 재생기에서만 사용하는 슬라이드 또는 클립 하나입니다. 이미지 에셋이 여러 개인 자원은 [발표자 모드](../presenting/presenter-mode.md)에서 슬라이드쇼로 재생됩니다. Play 동작은 에셋 하나 또는 **All**(전체)을 대상으로 할 수 있습니다.
- **External Video**(외부 동영상) -- 업로드하지 않고 ID로 참조하는 Vimeo 동영상입니다. Lessons.church가 이를 스트리밍하고 내려받기 링크를 최신 상태로 유지합니다.

## 묶음 추가하기 {#adding-a-bundle}

1. Files 머리글의 **+** 아이콘(**Add Bundle or External Video**(묶음 또는 외부 동영상 추가))을 클릭하고 **Add Bundle**(묶음 추가)을 고르세요.
2. **Bundle Name**(묶음 이름)을 입력하고 **Save**를 클릭하세요.

묶음은 **Bundles**(묶음) 아래에 상태 줄과 함께 나타납니다. 파일이 들어가기 전에는 **No zip yet**(아직 zip 없음), zip을 만드는 동안에는 **Rebuild queued**(재빌드 대기 중), 완료되면 만든 시각, 크기, **Download**(다운로드) 링크와 함께 **Zip ready**(zip 준비됨)가 표시됩니다.

## 자원 추가하기 {#adding-a-resource}

1. 묶음을 펼치고 그 **Add Resource**(자원 추가)(+) 아이콘을 클릭하세요.
2. **Bundle**(묶음)을 고르세요(이 단계 또는 그 위 단계에서 자원을 다른 묶음으로 옮길 수 있습니다). **Resource Name**(자원 이름)을 입력하고, **Looping Video**(반복 동영상)는 진행자가 넘어갈 때까지 반복되어야 하는 배경 루프에만 **Yes**로 설정하세요.
3. **Save**를 클릭하세요. 자원이 묶음 안에 나타납니다.

## 변형과 에셋 추가하기 {#adding-variants-and-assets}

자원을 펼치고 그 **Add Variant or Asset**(변형 또는 에셋 추가)(+) 아이콘을 클릭하세요. 메뉴에는 다음이 있습니다.

- **Add Variant (for download/player)**(변형 추가(내려받기/재생기용)) -- **Edit Variant**(변형 편집)를 엽니다. **Variant Name**(변형 이름)(예: "PDF" 또는 "1080p")을 입력하세요. 파일을 재생기에서는 쓰되 내려받기 목록에는 나열하지 않으려면 **Hidden**(숨김)을 **Yes**로 설정하세요. **Choose File**(파일 선택)을 클릭하고 파일을 고른 다음 **Save**를 클릭하세요. 업로드 진행 막대가 실행된 뒤 변형이 저장됩니다.
- **Add Asset (for player only)**(에셋 추가(재생기 전용)) -- **Edit Asset**(에셋 편집)을 엽니다. **Order**(순서)와 **Asset Name**(에셋 이름)을 입력하고, 파일을 고른 다음 저장하세요. 다음 슬라이드를 추가할 수 있도록 양식이 다시 열리며, 끝나면 **Cancel**(취소)을 클릭하세요.
- **Bulk Add Asset**(에셋 일괄 추가) -- **Bulk Add Assets**(에셋 일괄 추가)를 엽니다. **Choose Files**(파일 선택)를 클릭하고 이미지 여러 개를 한 번에 고른 다음 **Save**를 클릭하세요. 각 파일은 파일 이름을 딴 에셋이 되며, 기존 에셋 뒤에 번호가 이어집니다.

변형이나 에셋의 이름을 클릭하면 이름을 바꾸거나, 파일을 교체하거나, 삭제할 수 있습니다.

:::tip
슬라이드 덱이라면 슬라이드를 번호가 매겨진 JPEG로 내보낸 다음 **Bulk Add Asset**을 사용하세요. Lessons.church는 선택한 순서대로 정렬하므로, 업로드하기 전에 01, 02, 03처럼 이름을 붙이세요.
:::

## 외부 동영상 추가하기 {#adding-an-external-video}

1. Files 머리글의 **+** 아이콘을 클릭하고 **Add External Video (Beta)**(외부 동영상 추가(베타))를 고르세요.
2. **Video Name**(동영상 이름)을 입력하고, **Provider**(제공자)는 **Vimeo**로 두고, Vimeo **Video Id**(동영상 ID)(동영상 URL에 있는 숫자)를 붙여 넣으세요. 반복되어야 하면 **Looping Video**를 설정하세요.
3. **Save**를 클릭하세요. 동영상이 **External Videos**(외부 동영상) 아래에 나타나며, Play 동작의 **Resource**(자원)로 고를 수 있습니다. 이 동영상은 Vimeo에서 스트리밍됩니다.

## zip 다시 만들기 {#rebuilding-a-zip}

묶음의 zip은 파일이 바뀌면 백그라운드에서 다시 만들어집니다. 교회에서 오래된 내려받기 파일이라고 알려 오면, 묶음의 **Rebuild Zip**(zip 다시 만들기)(새로 고침) 아이콘을 클릭하세요. 재빌드가 대기열에 들어갔다는 메시지가 표시되며, 보통 몇 분 안에 끝납니다.

## 삭제하기 {#deleting}

묶음, 자원, 변형, 에셋을 열고 그 삭제 버튼을 사용하세요. 묶음이나 자원을 삭제하면 그 안의 모든 것이 함께 삭제되므로, 진행하기 전에 확인 창이 경고합니다.

## 관련 문서

- [장소 콘텐츠 만들기](./sections-roles-actions.md) -- Play 및 Download 동작이 이 자원을 가리키게 하기
- [다운로드와 자료](../presenting/downloads.md) -- 교회가 게시한 묶음을 보는 방법
- [부가 기능 관리](./managing-add-ons.md) -- 모든 프로그램에서 공유하는 미디어
