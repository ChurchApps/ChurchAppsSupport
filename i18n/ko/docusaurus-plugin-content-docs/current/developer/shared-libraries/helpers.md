---
title: "헬퍼"
description: "@churchapps/helpers 패키지를 다루는 개발자용 문서입니다. 이 패키지가 제공하는 기능, 이를 사용하는 앱, Packages 워크스페이스의 로컬 빌드 설정, changesets 기반 배포 과정을 설명합니다."
---

# 헬퍼

<div class="article-intro">

`@churchapps/helpers` 패키지는 프런트엔드와 백엔드를 포함한 모든 ChurchApps 프로젝트가 사용하는 기본 유틸리티를 제공합니다. 프레임워크에 의존하지 않으며, `DateHelper`, `ApiHelper`, `CurrencyHelper` 같은 공통 헬퍼와, 앱과 API 사이의 데이터 계약을 이루는 공유 TypeScript 인터페이스를 포함합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Node.js**와 **Git**을 설치하세요 -- [사전 요구 사항](../setup/prerequisites.md) 참고
- [Packages 워크스페이스](./index.md) 설정과 릴리스 과정을 익혀 두세요

</div>

## 이를 사용하는 대상 {#who-consumes-this}

핵심 Api, AskApi, 그리고 모든 웹 프런트엔드(B1Admin, B1App, B1Transfer, LessonsApp)가 이 패키지에 직접 의존합니다. LessonsApi는 그렇지 않습니다. 프런트엔드는 [`@churchapps/apphelper`](./app-helper.md)를 통해 이 패키지의 여러 내보내기(`ApiHelper`, `DateHelper`, `UserHelper` 및 그 밖의 인터페이스)도 다시 받습니다. 다른 공유 패키지들은 이를 피어 의존성으로 선언하여, 각 앱이 정확히 하나의 사본만 사용하도록 합니다.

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

3. 빌드(TypeScript를 `dist/`로 컴파일합니다):

   ```bash
   yarn workspace @churchapps/helpers build
   ```

   또는 루트에서 `yarn build`를 실행하면 모든 패키지를 의존 순서대로 빌드합니다.

이 패키지를 사용하는 프로젝트 안에서 변경 사항을 테스트하려면 임시 Yarn 포털을 사용하세요 -- [이를 사용하는 앱에 대한 로컬 개발](./index.md#local-development-against-a-consuming-app) 참고.

## 배포 {#publishing}

릴리스는 수동으로 버전을 올리지 않고 changesets를 거칩니다:

1. 워크스페이스 루트에서 `yarn changeset`을 실행하고 `@churchapps/helpers`를 고른 다음, 알맞은 버전 증가 유형을 선택하세요. 생성된 changeset 파일은 변경 사항과 함께 커밋하세요.
2. 릴리스할 준비가 되면 루트에서 `yarn publish-all`을 실행하세요. 이 명령은 버전을 올리고, CHANGELOG를 작성하고, 의존 순서대로 빌드하고, npm에 배포합니다.

새 공유 인터페이스는 `helpers/src/interfaces/`에 두고 패키지 배럴을 통해 다시 내보냅니다. 웹사이트 빌더의 요소 유형 카탈로그(`ElementTypes.ts` — 응답 스키마를 가진 35가지 유형)도 여기에 있습니다. 이는 apphelper 렌더러, B1Admin 편집기 양식, AI 생성 프롬프트가 공유하는 계약입니다([웹사이트 빌더 아키텍처](../architecture/website-builder.md) 참고).

:::warning
거의 모든 ChurchApps 프로젝트가 이 패키지를 사용하므로, 여기의 변경은 광범위한 영향을 미칩니다. `helpers`를 릴리스하면 `apihelper`와 `apphelper`의 버전도 자동으로 올라가 의존 범위가 최신으로 유지됩니다. 배포하기 전에 최소한 하나의 사용 API와 하나의 사용 웹 앱에서 Yarn 포털로 테스트하세요.
:::

## 관련 문서 {#related-articles}

- **[ApiHelper](./api-helper.md)** -- 이 패키지에 의존하는 서버 측 유틸리티
- **[AppHelper](./app-helper.md)** -- 이 패키지에 의존하는 React 컴포넌트
- **[공유 라이브러리 개요](./index.md)** -- 워크스페이스 설정, 릴리스 과정, 로컬 링크 워크플로
