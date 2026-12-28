---
title: "API Helper"
description: "Packages 워크스페이스에서 ChurchApps Express API가 사용하는 @churchapps/apihelper 패키지 참조입니다. 로컬 빌드, Yarn 포털을 이용한 테스트, changesets 기반 배포를 다룹니다."
---

# API Helper

<div class="article-intro">

`@churchapps/apihelper` 패키지는 ChurchApps Express.js API를 위한 서버 측 유틸리티를 제공합니다. 기본 컨트롤러 클래스, JWT 인증, 데이터베이스 유틸리티, AWS 통합 기능이 포함되어 있습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Node.js**와 **Git**을 설치하세요 -- [사전 요구 사항](../setup/prerequisites.md) 참조
- [Packages 워크스페이스](./index.md) 설정과 릴리스 흐름에 익숙해지세요
- 이 패키지는 [`@churchapps/helpers`](./helpers.md)에 의존하며(피어 의존성), 이를 다시 내보냅니다(re-export)

</div>

## 포함된 항목

- **CustomBaseController** -- `inversify-express-utils`를 기반으로 하는 API 컨트롤러의 기본 클래스
- **Auth** -- `CustomAuthProvider`, `AuthenticatedUser`, `Principal`을 통한 JWT 인증
- **데이터베이스 유틸리티** -- MySQL 연결 관리를 위한 `DB.query` / `DB.queryOne`과 `Pool` 클래스, 스키마 설정을 위한 `MySqlHelper`와 `DBCreator`. Api는 데이터를 SQLite에 저장하며 이들을 사용하지 않습니다. 2.0.0부터 `mysql2`는 선택적 피어 의존성입니다. `Pool`, `DB`, 또는 `DBCreator`를 사용하는 앱은 `mysql2`를 자체 의존성에 추가해야 하며, 그렇지 않으면 `Pool.initPool()`이 이를 알리는 오류를 던집니다
- **AWS 통합** -- S3 파일 저장소와 SSM Parameter Store 읽기를 위한 `AwsHelper`
- **이메일** -- SES와 SMTP 전송을 지원하는 `EmailHelper`
- **구성 로딩** -- 환경 변수 또는 Parameter Store에서 연결 문자열과 비밀 값을 읽는 `EnvironmentBase`
- **로깅** -- `LoggingHelper`는 메시지마다 한 줄의 JSON을 stdout에 씁니다. Lambda에서는 그 줄이 함수 자체의 CloudWatch 로그 그룹으로 가며, 2.0.0 이전에는 별도의 `<appName>_<appEnv>` 그룹으로 갔습니다
- **기타** -- `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

## 로컬 개발 환경 설정

이 패키지는 다른 공유 라이브러리와 함께 [Packages](https://github.com/ChurchApps/Packages) 워크스페이스에 있습니다.

1. 워크스페이스를 복제합니다:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. 워크스페이스 루트에서 의존성을 설치합니다:

   ```bash
   cd Packages && yarn install
   ```

3. 빌드합니다(TypeScript를 `dist/`로 컴파일):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   또는 루트에서 `yarn build`를 실행하면 의존 순서에 따라 모든 패키지가 빌드됩니다.

사용하는 API 안에서 변경 사항을 테스트하려면 임시 Yarn 포털을 사용하세요. [소비 앱에서 로컬 개발하기](./index.md#local-development-against-a-consuming-app)를 참고하세요.

## 배포

릴리스는 changesets를 통해 진행합니다. 모든 변경 사항과 함께 워크스페이스 루트에서 `yarn changeset`을 실행한 뒤, 릴리스할 준비가 되면 `yarn publish-all`을 실행하세요. 전체 흐름은 [공유 라이브러리 개요](./index.md#releasing-with-changesets)를 참고하세요.

:::info
핵심 Api와 AskApi가 이 패키지에 의존합니다(AskApi는 아직 이전 0.x 버전입니다). LessonsApi는 더 이상 이 패키지를 사용하지 않으며, `src/shared/`와 `src/http/`에 자체 작은 헬퍼를 둡니다. 변경할 때는 배포하기 전에 핵심 Api를 로컬에서 실행해 테스트하세요.
:::

## 관련 문서

- **[Helpers](./helpers.md)** -- 이 패키지가 의존하는 기본 유틸리티 패키지
- **[모듈 구조](../api/module-structure.md)** -- API 모듈에서 컨트롤러와 인증 미들웨어가 사용되는 방식
- **[로컬 API 설정](../api/local-setup.md)** -- 로컬 개발을 위한 API 설정
