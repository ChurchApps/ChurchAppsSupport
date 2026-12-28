---
title: "AppHelper"
description: "Packages 워크스페이스의 공유 패키지 @churchapps/apphelper 참조입니다. 하위 경로 진입점, 각 내보내기를 사용하는 앱, 로컬 개발 및 배포 단계를 다룹니다."
---

# AppHelper

<div class="article-intro">

`@churchapps/apphelper` 패키지는 모든 ChurchApps 웹 애플리케이션을 위한 공유 React 컴포넌트와 유틸리티를 제공합니다. 하나의 배포 패키지이며, 로그인, 헌금, 양식, 마크다운, 웹사이트/CMS 기능 같은 기능 모듈을 하위 경로 진입점으로 노출하고, 핵심 공유 컴포넌트와 헬퍼도 함께 제공합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Node.js**와 **Git**을 설치하세요 -- [사전 요구 사항](../setup/prerequisites.md) 참고
- [Packages 워크스페이스](./index.md) 설정과 릴리스 과정을 익혀 두세요

</div>

## 진입점 {#entry-points}

이 패키지는 `package.json`에 하위 경로 내보내기를 정의하므로, 각 기능 모듈을 따로 가져올 수 있습니다:

| 진입점 | 내용 |
|-------------|----------|
| `@churchapps/apphelper` | 핵심 컴포넌트, 헬퍼, 훅 |
| `@churchapps/apphelper/login` | 로그인 및 등록 UI |
| `@churchapps/apphelper/donations` | 헌금 관련 컴포넌트 |
| `@churchapps/apphelper/forms` | 양식 제출 컴포넌트 |
| `@churchapps/apphelper/markdown` | 마크다운 및 HTML 편집기와 렌더러 |
| `@churchapps/apphelper/website` | 웹사이트 빌더 및 CMS 컴포넌트 |

## 사용 현황 {#who-consumes-what}

공유 내보내기를 변경하기 전에, 어떤 앱이 이를 가져오는지 확인하세요:

| 내보내기 영역 | 제공하는 기능 | 사용하는 곳 |
|---|---|---|
| 루트 -- 핵심 컴포넌트 및 훅 | `DisplayBox`, `InputBox`, `Loading`, `PageHeader`, `PersonAvatar`, `SmallButton`, `ErrorMessages`, `ExportLink`, `useMountedState`, 그리고 다시 내보낸 `@churchapps/helpers` 유틸리티(`ApiHelper`, `DateHelper`, `Locale`, `UserHelper` 등) | B1Admin, B1App, B1Transfer, LessonsApp |
| 루트 -- 사이트 틀 | `SiteHeader`(내비게이션, 사용자 메뉴, 알림) | B1Admin, B1Transfer, LessonsApp |
| 루트 -- 관리자 콘텐츠 편집기 | `ImageEditor`, `HelpIcon` | B1Admin |
| 루트 -- 실시간 연결 부분 | `SocketHelper`, `SubscriptionManager`, `NotificationService` | B1Admin, B1App |
| 루트 -- 채팅/접속 상태 저장소 | `ConversationStore`, `PresenceStore` | B1App |
| 루트 -- 메모 및 메시지 UI | `Notes`(사람과 작업에 대한 직원 메모); `AddNote`, `SubscriptionToggle`(구성원 메시징) | B1Admin (`Notes`), B1App (`AddNote`, `SubscriptionToggle`) |
| 루트 -- Lessons 전용 | `AnalyticsHelper`, `FloatingSupport`, `SupportModal` | LessonsApp |
| `./login` | `LoginPage`, `LogoutPage` | B1Admin, B1App, B1Transfer, LessonsApp |
| `./markdown` | `MarkdownEditor`, `MarkdownPreviewLight`(공유); `MarkdownPreview`, `HtmlEditor`(관리자 콘텐츠 편집) | B1Admin, B1App, LessonsApp |
| `./donations` | `MultiGatewayDonationForm`, `RecurringDonations`, `PaymentMethods`, `StripePaymentMethod`, `DonationHelper`/`getPaymentProvider`(공유); `FundDonations`(관리자 전용) | B1Admin, B1App |
| `./forms` | `FormSubmissionEdit`(양식의 `displayMode`가 `conversational`이면 `ConversationalForm`을 렌더링) | B1Admin, B1App |
| `./website` | 편집기와 렌더러가 공유하는 페이지 렌더링 핵심(`Element`와 `ElementRegistry`를 통해 찾는 유형별 렌더러, `StyleHelper`, `DroppableArea`, `DraggableWrapper`, `Theme`, `YoutubeBackground`, `SectionDivider`/`parseDividerConfig`); 사이트 전체 위젯(`AnnouncementBanner`, `Launcher` 및 그 `parse*Config` 헬퍼); 공개 렌더러에서만 쓰는 `Animate`, `ElementBlock`, `NonAuthDonationWrapper`, `SermonElement` | B1Admin(편집기), B1App(편집기 컴포넌트 + 렌더러) |

B1Transfer와 LessonsApp는 루트와 `login` 진입점만 사용합니다. `donations`, `forms`, `website` 하위 경로는 현재 B1Admin과 B1App만 사용합니다.

## 로컬 개발 환경 설정 {#setup-for-local-development}

이 패키지는 다른 공유 라이브러리와 함께 [Packages](https://github.com/ChurchApps/Packages) 워크스페이스에 있습니다:

1. 워크스페이스를 클론하세요:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. 워크스페이스 루트에서 의존성을 설치하세요:

   ```bash
   cd Packages && yarn install
   ```

3. 패키지 디렉터리에서 Vite 플레이그라운드를 실행하세요:

   ```bash
   cd apphelper && yarn dev
   ```

   플레이그라운드 개발 서버는 `http://localhost:3001`에서 시작합니다. 먼저 `playground/dotenv.sample`을 `playground/.env`로 복사하고 필요한 값을 채우세요.

사용할 수 있도록 패키지를 빌드하려면(`dist/`로 컴파일하고 로케일/CSS 자산을 복사합니다) `yarn workspace @churchapps/apphelper build`를 실행하세요. 또는 루트에서 `yarn build`를 실행하면 모든 패키지를 의존 순서대로 빌드합니다. 배포되지 않은 빌드를 사용하는 앱 안에서 테스트하려면 임시 Yarn 포털을 사용하세요 -- [이를 사용하는 앱에 대한 로컬 개발](./index.md#local-development-against-a-consuming-app) 참고.

:::tip
플레이그라운드는 AppHelper 컴포넌트를 개발하고 테스트하는 가장 빠른 방법입니다. Vite 개발 서버가 핫 리로드되므로 변경 사항을 실시간으로 볼 수 있습니다.
:::

## 배포 {#publishing}

릴리스는 changesets를 거칩니다. 변경할 때마다 워크스페이스 루트에서 `yarn changeset`을 실행하고, 릴리스할 준비가 되면 `yarn publish-all`을 실행하세요. 전체 과정은 [공유 라이브러리 개요](./index.md#releasing-with-changesets)를 참고하세요.

:::warning
대체 항목이 게시되고 모든 사용처가 이전될 때까지는 내보내기를 절대 제거하거나 이름을 바꾸지 마세요. 제거를 병합하기 전에 사용하는 모든 저장소를 grep으로 확인하세요.
:::

## 관련 문서 {#related-articles}

- **[헬퍼](./helpers.md)** -- AppHelper와 함께 사용하는 기본 유틸리티 패키지
- **[웹 앱](../web-apps/index.md)** -- 이 패키지를 사용하는 웹 애플리케이션
- **[공유 라이브러리 개요](./index.md)** -- 워크스페이스 설정, 릴리스 과정, 로컬 링크 워크플로
