---
title: "API"
description: "ChurchApps API의 모듈형 모놀리스 설계, 여섯 개의 데이터 모듈, 기술 스택, 포트, Lambda 함수를 설명하고, 개발자를 위한 설정, 데이터베이스, 인증, 엔드포인트 문서 링크를 제공합니다."
---

# API

<div class="article-intro">

ChurchApps API는 **모듈형 모놀리스**입니다. 하나의 코드베이스가 각각 자체 테이블을 가진 여섯 개의 데이터 모듈을 제공합니다. 이 구조는 마이크로서비스의 장점인 명확한 경계와 데이터의 별도 소유권을 제공하면서도, 단일 배포의 운영 단순성을 유지합니다.

</div>

## 모듈

| 모듈 | 용도 |
|--------|---------|
| **Membership** | 사람, 그룹, 가구, 권한 |
| **Attendance** | 예배, 세션, 체크인 기록 |
| **Content** | 페이지, 섹션, 요소, 스트리밍 |
| **Giving** | 헌금, 기금, 결제 처리 |
| **Messaging** | 대화, 알림, 이메일 |
| **Doing** | 작업, 계획, 배정 |

## 기술 스택

- **런타임:** TypeScript(ES 모듈)를 사용하는 Node.js 24.x
- **프레임워크:** Express
- **의존성 주입:** Inversify(데코레이터 기반 라우팅)
- **데이터베이스:** SQLite -- 교회마다 파일 하나와 공유 디렉터리 데이터베이스 하나([데이터베이스](./database.md) 참조)
- **인증:** `CustomAuthProvider`를 통한 JWT 기반 인증
- **배포:** CloudFormation 템플릿(`deploy/template.json`)을 통한 AWS Lambda

## 포트

| 프로토콜 | 포트 | 설명 |
|----------|------|-------------|
| HTTP | `8084` | 기본 REST API |
| WebSocket | `8084` | 실시간 소켓 연결. HTTP와 같은 포트를 사용합니다 |

## Lambda 함수

AWS에 배포되면 API는 아홉 개의 Lambda 함수로 실행됩니다.

- **`web`** -- 모든 HTTP 요청을 처리합니다.
- **`mcpAuthorizer`** -- `/mcp` 요청의 토큰을 확인합니다
- **`socket`** -- WebSocket 연결을 관리합니다.
- **`timer15Min`** -- 이메일 알림을 위해 30분마다 실행됩니다(이름은 과거의 이름이 그대로 남은 것입니다).
- **`timerMidnight`** -- 요약 이메일과 유지 관리 작업을 위해 매일 실행됩니다.
- **`timerScheduledTasks`** -- 예정된 자동화와 기한이 지난 워크플로 처리를 위해 매일 실행됩니다.
- **`timerWebhooks`** -- 대기 중인 아웃바운드 웹훅을 전달하기 위해 매분 실행됩니다.
- **`migrate`** -- SQLite 디렉터리가 설정되었는지 확인합니다
- **`sesFeedback`** -- 이메일 반송 및 불만 알림을 처리합니다

## 공유 라이브러리

API는 두 개의 ChurchApps 공유 패키지에 의존합니다.

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- 기본 유틸리티(DateHelper, ApiHelper 등)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- 인증, 데이터베이스 헬퍼, AWS 통합을 포함한 Express 서버 유틸리티

:::info
API는 ES 모듈(`package.json`의 `"type": "module"`)을 사용합니다. 가져오기(import)에는 반드시 ES 모듈 문법을 사용하세요.
:::

## 이 섹션의 목차

- **[로컬 설정](./local-setup.md)** -- API를 복제하고, 구성하고, 로컬에서 실행합니다.
- **[데이터베이스](./database.md)** -- 공유 디렉터리, 교회마다 파일 하나, 스키마 변경, 데이터 접근 패턴
- **[모듈 구조](./module-structure.md)** -- 컨트롤러, 리포지토리, 모델, 인증
- **[API 키](./api-keys.md)** -- 스크립트와 커넥터를 위한 개인 액세스 토큰
- **[연결된 앱(OAuth)](./connected-apps.md)** -- 제3자 앱을 위한 멀티 테넌트 OAuth 흐름
- **[웹훅](./webhooks.md)** -- 외부 시스템에 이벤트 알림을 보냅니다.
- **[MCP 서버](./mcp.md)** -- API를 AI 어시스턴트에 노출하는 Model Context Protocol 엔드포인트
- **[사용자 지정 사람 필드](./custom-fields.md)** -- 필드 정의, 각 사람의 값, 그리고 이 값으로 사람과 목록을 필터링하는 방법
- **[엔드포인트 참조](./endpoints/index.md)** -- 모든 모듈의 전체 REST API 문서
