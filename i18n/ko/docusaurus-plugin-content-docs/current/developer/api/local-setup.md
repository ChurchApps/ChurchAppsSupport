---
title: "로컬 API 설정"
description: "ChurchApps API를 로컬에 설정하세요. 저장소를 복제하고, 의존성을 설치한 뒤, 내장 SQLite 저장소와 함께 핫 리로드 개발 서버를 시작하고, 샘플 데이터를 불러옵니다."
---

# 로컬 API 설정

<div class="article-intro">

이 가이드는 로컬 개발을 위해 ChurchApps API를 설정하는 과정을 안내합니다. 저장소를 복제하고, 의존성을 설치한 뒤, 핫 리로드가 되는 개발 서버를 시작하게 됩니다. API가 자체 SQLite 데이터베이스를 만들므로 설치해야 하는 데이터베이스 서버는 없습니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- **Node.js 24+**와 **Git**을 설치합니다 -- [사전 요구 사항](../setup/prerequisites.md)을 참고하세요
- API 구성을 위해 [환경 변수](../setup/environment-variables.md) 참조를 확인합니다.

</div>

## 단계별 설정

### 1. 저장소 복제하기

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. 의존성 설치하기

이 프로젝트는 Yarn을 사용합니다(가드가 `npm install`을 차단합니다).

```bash
cd Api
corepack enable
yarn install
```

### 3. 개발 서버 시작하기 {#3-start-the-dev-server}

```bash
yarn dev
```

API가 핫 리로드와 함께 [http://localhost:8084](http://localhost:8084)에서 시작됩니다. 처음 실행하면 `.storage/development` 아래에 빈 SQLite 파일과 API 자체 키를 만듭니다. `.env` 파일이나 AWS 자격 증명은 필요하지 않습니다.

### 4. 샘플 데이터 불러오기 (선택 사항) {#4-load-sample-data-optional}

개발 서버를 중지한 다음 실행하세요:

```bash
yarn reset-demo
yarn dev
```

샘플 교회 세 개가 만들어집니다. 비밀번호 `password`로 `demo@b1.church`에 로그인하세요. 이전 로컬 데이터는 새 데이터 옆의 타임스탬프가 붙은 폴더에 보관됩니다.

:::warning
이 계정은 로컬 사용 전용입니다. 개발 서버를 인터넷에 절대 노출하지 마세요.
:::

### 5. 선택 설정 추가하기 {#5-add-optional-settings}

`yarn dev`는 `.env` 파일을 읽지 않습니다. 키가 필요한 기능(예: `YOUTUBE_API_KEY`)을 사용하려면 서버를 시작하기 전에 셸에서 해당 변수를 export하세요. 사용 가능한 설정은 `.env.sample`에 나열되어 있습니다. `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL`, `MYSQL_`로 시작하는 값처럼 이전 설정에서 남은 데이터베이스 설정이 있으면 API가 시작되지 않으므로 셸에서 제거하세요.

## 주요 명령어

| 명령어 | 설명 |
|---------|-------------|
| `yarn dev` | 핫 리로드 개발 서버 시작(tsx watch) |
| `yarn initdb` | 서버를 시작하지 않고 로컬 데이터베이스 파일을 만들거나 업그레이드 |
| `yarn populateDemo` | 빈 개발 디렉터리에 샘플 데이터 추가 |
| `yarn reset-demo` | 현재 데이터를 따로 치워 두고 샘플 데이터로 다시 시작 |
| `yarn build` | 정리, TypeScript 컴파일, 자산 복사 |
| `yarn test` | 내장 Node 테스트 러너(`node:test`)로 테스트 실행 |
| `yarn test:sqlite` | 임시 서버와 샘플 데이터로 API 라우트 검사 |
| `yarn test:watch` | 감시 모드로 테스트 실행 |
| `yarn test:coverage` | 커버리지와 함께 테스트 실행 |
| `yarn lint` | 자동 수정 옵션과 함께 ESLint 실행(ESLint가 유일한 포매터) |

같은 데이터를 여는 명령을 실행하기 전에 개발 서버를 중지하세요. 한 번에 하나의 프로세스만 사용할 수 있습니다.

## 명령줄 도구용 토큰 받기 {#cli-token}

스크립트나 터미널에서 호스팅된 API를 호출하려면, Api 저장소에 브라우저로 로그인하고 액세스 토큰을 출력하는 독립 도우미가 있습니다. Node 20 이상이 필요하며 별도 패키지는 필요하지 않습니다.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

도구에 필요한 [범위](./api-keys.md#scopes)를 지정하거나, 해당 교회에서 할 수 있는 모든 작업에 대해 `--full-access`를 전달하세요. 로그인 링크를 여는 대신 출력하려면 `--no-browser`를 추가하세요. 토큰은 비밀 정보이므로 로그나 파일에 기록하지 마세요. 사람 없이 실행되는 작업에는 대신 [API 키](./api-keys.md)를 사용하세요.

## 배포

스테이징 환경은 폐지되었습니다. Api는 `main`에 푸시될 때마다 데모 환경에 배포되며, 수동 **Deploy Prod** 워크플로를 통해 프로덕션에 배포됩니다. 릴리스에서 스키마가 바뀌면 두 경우 모두 먼저 데이터베이스 워커를 업데이트합니다. 자세한 내용은 [API 배포](../deployment/apis.md)를 참고하세요.

## 로컬 라이브러리 개발

API와 함께 공유 라이브러리(`@churchapps/helpers` 또는 `@churchapps/apihelper`)를 개발해야 한다면, [Packages](https://github.com/ChurchApps/Packages) 워크스페이스에서 빌드하고 API에 임시 Yarn 포털을 추가하세요.

```bash
# Packages 워크스페이스에서
yarn build

# API 디렉터리에서
yarn link ../Packages/helpers
# ... 테스트 ...
yarn unlink ../Packages/helpers && yarn install
```

이렇게 하면 npm에 배포하지 않고도 API에 대해 라이브러리 변경 사항을 테스트할 수 있습니다. 자세한 내용은 [공유 라이브러리](../shared-libraries/index.md#local-development-against-a-consuming-app)를 참고하세요. 그리고 link가 `package.json`에 쓰는 포털 해석 결과는 절대 커밋하지 마세요.

## 관련 문서

- **[데이터베이스](./database.md)** -- 공유 디렉터리, 교회 파일, 스키마 변경
- **[모듈 구조](./module-structure.md)** -- 컨트롤러, 리포지토리, 모델이 구성되는 방식
- **[공유 라이브러리](../shared-libraries/index.md)** -- `@churchapps/helpers`와 `@churchapps/apihelper` 사용하기
