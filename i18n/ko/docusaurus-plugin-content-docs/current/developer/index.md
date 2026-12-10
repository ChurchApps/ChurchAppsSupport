---
title: "개발자 문서"
description: "ChurchApps 개발자 문서를 둘러보세요. 로컬 설정, API와 웹 앱 가이드, 공유 라이브러리, 모바일 빌드, 오픈소스 프로젝트의 배포 방법을 다룹니다."
---

# 개발자 문서

<div class="article-intro">

ChurchApps는 약 20개의 오픈소스 프로젝트 모음으로, 함께 완전한 교회 관리 플랫폼을 제공합니다. 프로젝트에는 백엔드 API, 웹 애플리케이션, 모바일 앱, 데스크톱 애플리케이션, 공유 라이브러리가 포함되며, 모두 TypeScript로 작성되었습니다. 이 섹션은 로컬 개발 환경을 설정하고 기여를 시작하는 데 필요한 모든 것을 제공합니다.

</div>

## 아키텍처 개요

프로젝트는 **독립된 저장소**입니다(모노레포가 아닙니다). 공유 코드는 `@churchapps/*` 범위로 npm에 배포되며, 일반 의존성으로 사용됩니다. 즉, 생태계 전체를 복제하지 않고도 한 프로젝트만 작업할 수 있습니다.

주요 특징은 다음과 같습니다.

- **언어:** 전체적으로 TypeScript
- **백엔드:** Node.js / Express API, CloudFormation을 통해 AWS Lambda에 배포
- **웹:** React 19(Vite 및 Next.js), Material-UI 7
- **모바일:** Expo와 함께 쓰는 React Native
- **데이터베이스:** MySQL 8.0, API 모듈마다 데이터베이스 하나

## 이 섹션의 내용

- **[설정](./setup/index.md)** -- 로컬 개발 환경, 사전 요구 사항, 구성
  - [사전 요구 사항](./setup/prerequisites.md) -- 필요한 도구와 소프트웨어
  - [프로젝트 개요](./setup/project-overview.md) -- 모든 프로젝트를 한눈에
  - [환경 변수](./setup/environment-variables.md) -- `.env` 파일 구성하기
- **[API](./api/index.md)** -- 핵심 API 로컬 설정, 데이터베이스 초기화, 모듈 구조
- **[웹 앱](./web-apps/index.md)** -- B1Admin, B1App, LessonsApp을 로컬에서 실행하기
- **[모바일 앱](./mobile/index.md)** -- B1Checkin 및 기타 Expo 앱 빌드하기
- **[공유 라이브러리](./shared-libraries/index.md)** -- Helpers, ApiHelper, AppHelper 사용하기
- **[배포](./deployment/index.md)** -- API, 웹 앱, 모바일 앱 배포하기
- **[FreePlay 콘텐츠 제공자](./freeplay-content-provider.md)** -- 레슨 라이브러리를 FreePlay에 연동하기

## 커뮤니티 및 자료

| 자료 | 링크 |
|----------|------|
| GitHub 조직 | [github.com/ChurchApps](https://github.com/ChurchApps) |
| 이슈 트래커 | [ChurchAppsSupport 이슈](https://github.com/ChurchApps/ChurchAppsSupport/issues) |
| Slack 커뮤니티 | [Slack 참여하기](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) |

:::tip
기여를 시작하는 가장 빠른 방법은 웹 앱(예: B1Admin)을 하나 골라 공유 **데모 API**에 연결한 뒤 프런트엔드 변경을 시작하는 것입니다. 데이터베이스나 API 설정이 필요 없습니다.
:::
