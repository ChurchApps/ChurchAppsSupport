---
title: "환경 변수"
description: "ChurchApps 프로젝트의 .env 파일을 설정하고, 공유 데모 API 또는 로컬 API 중 하나를 고르고, B1 Admin, B1.church, B1 Checkin 등의 변수를 입력하는 방법을 알아봅니다."
---

# 환경 변수

<div class="article-intro">

모든 ChurchApps 프로젝트는 로컬 설정에 `.env` 파일을 사용합니다. 각 프로젝트에는 복사한 뒤 원하는 값으로 수정할 수 있는 샘플 파일이 포함되어 있습니다. 이 페이지에서는 API, 웹 앱, 모바일 앱의 환경 변수를 다루며, 데모 API와 로컬 API 중 어느 쪽을 사용할지 선택하는 방법도 설명합니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 작업할 프로젝트의 [사전 요구 사항](./prerequisites.md)을 설치합니다
- 작업할 프로젝트 저장소를 클론합니다
- [프로젝트 개요](./project-overview.md)를 읽고 프로젝트에 필요한 API 모듈을 확인합니다

</div>

## 일반적인 방법

1. 프로젝트 루트에서 `dotenv.sample.txt` 또는 `.env.sample` 파일을 찾습니다.
2. 이 파일을 `.env`로 복사합니다.
3. 필요에 따라 값을 수정합니다.

```bash
# .env.sample 파일이 있는 프로젝트의 예
cp .env.sample .env

# dotenv.sample.txt 파일이 있는 프로젝트의 예
cp dotenv.sample.txt .env
```

:::warning
**`.env` 파일을 버전 관리 시스템에 커밋하지 마세요.** 이 파일에는 데이터베이스 자격 증명, API 키, JWT 시크릿 같은 비밀 정보가 들어 있습니다. 모든 ChurchApps 프로젝트는 `.gitignore`에 `.env`를 포함하고 있지만, 커밋하기 전에 항상 한 번 더 확인하세요.
:::

## API 대상 선택하기

가장 중요한 결정은 프론트엔드가 API 호출을 어디로 보낼지 정하는 것입니다. 선택지는 두 가지입니다.

### 옵션 1: 데모 API (프론트엔드 개발에 권장)

공유 데모 환경을 사용합니다. 로컬 API나 데이터베이스를 따로 설정할 필요가 없습니다. 이 환경은 `main` 브랜치의 최신 코드를 실행하며, 샘플 데이터는 매일 밤 다시 채워집니다.

```bash
# 기본 URL 형식
https://api.demo.churchapps.org/{module}

# 모듈 URL 예시
https://api.demo.churchapps.org/membership
https://api.demo.churchapps.org/attendance
https://api.demo.churchapps.org/content
https://api.demo.churchapps.org/giving
https://api.demo.churchapps.org/messaging
https://api.demo.churchapps.org/doing
```

:::warning
스테이징 환경(`api.staging.churchapps.org`, `api.staging.lessons.church` 및 관련 호스트)은 더 이상 운영되지 않습니다. 일부 샘플 `.env` 파일에는 아직 스테이징 URL이 남아 있을 수 있으므로, 이 페이지에 나온 데모 또는 로컬 값으로 바꿔 주세요. 공유 비운영 Lessons API는 없습니다. 필요하다면 [LessonsApi](https://github.com/ChurchApps/LessonsApi)를 로컬에서 실행하세요(포트 `8090`에서 동작합니다).
:::

### 옵션 2: 로컬 API

자신의 컴퓨터에서 Api 프로젝트를 실행합니다. 자체 SQLite 데이터베이스를 만들므로 따로 설치할 것은 없습니다. 자세한 내용은 [API 로컬 설정](../api/local-setup.md) 가이드를 참고하세요.

```bash
# 기본 URL 형식
http://localhost:8084/{module}

# 모듈 URL 예시
http://localhost:8084/membership
http://localhost:8084/attendance
http://localhost:8084/content
http://localhost:8084/giving
http://localhost:8084/messaging
http://localhost:8084/doing
```

---

## API 환경 변수

핵심 **Api** 프로젝트는 구성 없이 로컬에서 실행됩니다. `.env.sample`에 선택 설정이 나열되어 있습니다. `yarn dev`는 `.env` 파일을 읽지 않으므로, 시작하기 전에 필요한 값을 셸에서 export하세요. 주요 변수는 다음과 같습니다.

### 공통 설정

| 변수 | 설명 | 예시 |
|----------|-------------|---------|
| `SERVER_PORT` | 로컬 개발 서버의 HTTP 포트 | `8084` |
| `CORS_ORIGIN` | 허용할 CORS 출처 (로컬 개발에서는 `*`) | `*` |

API는 처음 시작할 때 JWT 시크릿과 암호화 키를 생성하고 데이터와 함께 보관합니다. 업로드된 파일은 디스크에 저장됩니다.

### 데이터베이스 저장소 {#database-storage}

로컬 개발에는 데이터베이스 설정이 필요하지 않습니다. 파일은 Api 폴더 안의 `.storage/development`에 있습니다([데이터베이스](../api/database.md) 참조).

직접 호스팅하는 서버에서는 다음 설정으로 데이터가 저장되는 위치를 정합니다:

| 변수 | 설명 | 예시 |
|----------|-------------|---------|
| `API_SQLITE_HOME` | 데이터베이스 파일 폴더 | `/data` |
| `API_KEYS_DIR` | 생성된 키 폴더 | `/keys` |

이 두 설정은 `yarn dev`에 지정하지 마세요. 이 설정이 있으면 시작을 거부합니다.

:::warning
MySQL은 더 이상 지원되지 않습니다. `DATABASE_URL`, `*_CONNECTION_STRING` 변수, 또는 `MYSQL_`로 시작하는 변수가 설정되어 있으면 API가 시작되지 않습니다.
:::

### WebSocket 설정

| 변수 | 설명 | 예시 |
|----------|-------------|---------|
| `SOCKET_URL` | 클라이언트가 연결할 WebSocket URL | `ws://localhost:8084` |

WebSocket 연결은 HTTP 포트를 공유합니다. 웹 앱은 여전히 포트 `8087`에서 로컬 WebSocket을 찾으므로, 로컬 API에 대해 실행할 때는 `8084`로 지정하세요. 그렇지 않으면 채팅 및 기타 실시간 기능이 연결되지 않습니다:

```bash
# B1Admin (with REACT_APP_STAGE=dev)
REACT_APP_MESSAGING_API_SOCKET=ws://localhost:8084

# B1App
NEXT_PUBLIC_MESSAGING_API_SOCKET=ws://localhost:8084
```

---

## 웹 앱 환경 변수

### B1Admin (React + Vite)

샘플 파일: `.env.sample`

| 변수 | 설명 | 예시 (데모) |
|----------|-------------|----------------|
| `REACT_APP_STAGE` | 환경 이름 | `demo` |
| `PORT` | 개발 서버 포트 | `3101` |
| `REACT_APP_API_BASE` | 모든 ChurchApps API의 단일 기본 URL (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting`은 자동으로 붙습니다) | `https://api.demo.churchapps.org` |
| `REACT_APP_CONTENT_ROOT` | 콘텐츠 전송 URL | `https://democontent.churchapps.org` |
| `REACT_APP_GOOGLE_ANALYTICS` | Google Analytics ID (선택 사항) | `UA-123456789-1` |

로컬 API로 개발하려면 기본 URL을 로컬 스택으로 지정하세요.

```bash
REACT_APP_API_BASE=http://localhost:8084
```

### B1App (Next.js)

샘플 파일: `.env.sample`

| 변수 | 설명 | 예시 (데모) |
|----------|-------------|----------------|
| `NEXT_PUBLIC_API_BASE` | 모든 ChurchApps API의 단일 기본 URL (`/membership`, `/attendance`, `/content`, `/giving`, `/messaging`, `/doing`, `/reporting`은 자동으로 붙습니다) | `https://api.demo.churchapps.org` |
| `NEXT_PUBLIC_CONTENT_ROOT` | 콘텐츠 전송 URL | `https://democontent.churchapps.org` |
| `NEXT_PUBLIC_GOOGLE_ANALYTICS` | Google Analytics ID (선택 사항) | `UA-123456789-1` |

:::info
Next.js에서 브라우저에 노출해야 하는 환경 변수에는 반드시 `NEXT_PUBLIC_` 접두사를 붙여야 합니다. 서버 전용 변수에는 이 접두사가 필요하지 않습니다.
:::

### LessonsApp (Next.js)

샘플 파일: `dotenv.sample.txt`

| 변수 | 설명 | 예시 (로컬 LessonsApi) |
|----------|-------------|----------------------------|
| `STAGE` | 환경 단계 (로컬 개발에서는 설정하지 않거나 `dev`로 둡니다) | `dev` |
| `NEXT_PUBLIC_LESSONS_API` | Lessons API URL | `http://localhost:8090` |
| `NEXT_PUBLIC_CONTENT_ROOT` | 콘텐츠 전송 URL | `http://localhost:8090/content` |
| `NEXT_PUBLIC_API_BASE` | 로그인에 사용하는 ChurchApps API 기본 URL (`STAGE`가 설정되지 않았거나 `dev`일 때만 적용됨) | `https://api.demo.churchapps.org` |

---

## 모바일 앱 환경 변수

### B1Checkin (React Native / Expo) {#b1checkin-react-native--expo}

샘플 파일: `dotenv.sample.txt`

| 변수 | 설명 | 예시 |
|----------|-------------|---------|
| `EXPO_PUBLIC_STAGE` | 앱이 연결할 API 세트를 선택합니다. `dev`(로컬 API `http://127.0.0.1:8084`), `staging`, `selfhost`, 또는 운영 환경은 비워 둡니다 | `dev` |
| `EXPO_PUBLIC_API_ROOT` | `selfhost`에서만 사용: API의 기본 주소 | `https://church.example.org/api` |
| `EXPO_PUBLIC_CONTENT_ROOT` | `selfhost`에서만 사용: 업로드된 파일의 기본 주소 | `https://church.example.org/api/content` |
| `EXPO_PUBLIC_APP_ROOT` | `selfhost`에서만 사용: 교회의 B1App 사이트 주소 | `https://church.example.org` |

B1Checkin은 Membership 및 Attendance API 모듈과 콘텐츠 전송 URL만 사용합니다. 각 단계별 주소는 `src/helpers/EnvironmentHelper.ts`에서 설정합니다. 태블릿에 입력한 서버 주소(`src/helpers/ServerHelper.ts`)는 단계 설정보다 우선합니다.

:::info
Expo는 `EXPO_PUBLIC_` 접두사가 붙은 변수만 앱 번들에 포함합니다. `.env`를 변경한 후에는 `yarn start --clear`로 개발 서버를 다시 시작하세요.
:::

---

## 빠른 참조: 샘플 파일 위치

| 프로젝트 | 샘플 파일 |
|---------|-------------|
| Api | `.env.sample` |
| B1Admin | `.env.sample` |
| B1App | `.env.sample` |
| B1Checkin | `dotenv.sample.txt` |
| LessonsApp | `dotenv.sample.txt` |
| AskApi | `dotenv.sample.txt` |
