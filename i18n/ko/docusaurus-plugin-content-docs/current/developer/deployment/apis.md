---
title: "API 배포"
description: "CloudFormation으로 ChurchApps API를 AWS Lambda에 배포합니다. 데모 및 프로덕션 워크플로, 변경 세트 미리 보기, 롤백, 데이터베이스 스키마 업그레이드, SSM 구성을 다룹니다."
---

# API 배포

<div class="article-intro">

ChurchApps API는 Api 저장소의 CloudFormation 템플릿과 배포 스크립트(`deploy/template.json`과 `deploy/deploy.mjs`)에 의해 AWS Lambda 함수로 배포됩니다. 이 페이지는 배포 워크플로, 미리 보기와 롤백, 인프라 변경, 데모 및 프로덕션 환경의 구성을 다룹니다.

</div>

<div class="prereqs">
<h4>시작하기 전에</h4>

- 로컬에서 API를 설정하세요. [로컬 API 설정](../api/local-setup.md)을 참고하세요.
- Api 저장소에서 **Deploy Demo**, **Deploy Prod**, **Rollback Prod** 워크플로를 실행할 권한이 있어야 합니다. 배포 자격 증명은 저장소의 GitHub Actions 시크릿에 있습니다.

</div>

## 배포 실행 방식

Api는 GitHub Actions로만 배포됩니다. **Deploy Demo**는 `main`에 push될 때마다 실행되고, **Deploy Prod**는 수동으로(workflow dispatch) 시작합니다. 스테이징 환경은 없으며, 더 이상 내 컴퓨터에서 실행할 `deploy-demo`나 `deploy-prod` 스크립트도 없습니다.

각 워크플로는 다음을 수행합니다.

1. 릴리스가 데이터베이스 스키마나 저장소 코드를 변경하는지 확인하고, 변경한다면 SQLite 워커를 먼저 업데이트합니다([데이터베이스 스키마 업그레이드](#database-migrations) 참고).
2. 코드(`yarn build`)와 런타임 의존성의 Lambda 레이어(`yarn build-layer`)를 빌드합니다.
3. `node deploy/deploy.mjs deploy --stage <demo|Prod>`를 실행합니다. 이 명령은 `deploy/template.json`으로부터 변경 세트를 통해 CloudFormation 스택 `api-<Stage>`를 업데이트합니다. Serverless Framework와 `serverless.yml`은 더 이상 사용되지 않습니다.
4. 모든 함수가 실행 중이고 API가 정상 상태를 보고하는지 확인합니다.

변경 세트는 출력되고 실행 전에 검사됩니다. Lambda 코드와 구성 업데이트(그리고 일반적인 Lambda 버전, 레이어 버전, API Gateway 배포 교체) 이외의 변경은 아무것도 바뀌기 전에 작업을 중단합니다. 업데이트 후 스크립트는 각 함수의 실시간 구성을 템플릿과 비교합니다.

- **미리 보기(Preview)** - `plan`을 체크하고 워크플로를 수동으로 실행하세요. 어떤 브랜치에서든 가능합니다. 변경 세트를 만들고, 출력하고, 삭제합니다. 그리고 실시간 함수가 빌드와 어떻게 다른지 보여 줍니다. 아무것도 바뀌지 않습니다.
- **롤백(Roll back)** - 모든 배포는 `recorded release <id>`를 기록하며, 스테이지마다 최근 10개의 릴리스를 보관합니다. 프로덕션에서는 **Rollback Prod**를 실행하세요(`releases_back` 기본값은 1이며, 정확한 `release_id`를 지정할 수도 있습니다. `plan`을 체크하면 미리 볼 수 있습니다). 데모에서는 **Deploy Demo**를 실행하면서 `rollback_release`를 설정하세요. 롤백은 해당 릴리스의 템플릿, 코드, 레이어를 다시 배포합니다.
- **AWS 없이 패키지 만들기** - `yarn deploy-package`는 AWS에 접속하지 않고 zip 파일, 템플릿, `.deploy/resolved-template.json`(모든 스테이지 값이 채워지고, SSM 값은 `<ssm:/path>`로 표시됨)을 작성합니다.

## 인프라 변경하기

함수, 타이머, REST 경로, 또는 SSM 설정을 추가하려면, 기존 블록을 복사해서 `deploy/template.json`을 직접 편집하세요. Api의 `README.md`에는 각 종류의 변경에 필요한 리소스가 나열되어 있습니다.

변경 세트 게이트는 새로운 항목을 모두 막으므로, 브랜치에서 `plan`을 체크하고 해당 스테이지의 워크플로를 실행하여 변경을 테스트하세요. 계획에는 새 리소스가 나열됩니다. 병합한 뒤에는 `allow_changes`를 정확히 그 항목으로 설정하여 배포하세요. 형식은 쉼표로 구분된 `[Add|Modify|Remove:]<ResourceType>:<LogicalId>`입니다(예: `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). 나열된 변경만 통과하며, 아무것도 일치하지 않는 항목이 있으면 실행이 실패합니다. Demo는 병합 시 배포되므로, 이런 변경의 첫 데모 배포는 아무것도 바꾸지 않고 게이트에서 멈춥니다. 그러면 `main`에서 `allow_changes`를 설정하고 **Deploy Demo**를 수동으로 다시 실행한 다음, 같은 방식으로 **Deploy Prod**를 실행하세요.

## 데이터베이스 스키마 업그레이드 {#database-migrations}

프로덕션과 데모는 비공개 워커 서버의 SQLite 파일에 데이터를 저장합니다([데이터베이스](../api/database.md) 참조). 워커가 파일을 직접 업그레이드하므로, 배포에는 별도로 실행할 마이그레이션 단계가 없습니다:

- 배포 워크플로는 저장소 코드를 마지막으로 검증된 릴리스와 비교합니다. 변경되었다면 API를 배포하기 전에 워커를 업데이트하고 확인합니다. 다른 릴리스는 워커를 건드리지 않습니다.
- **Deploy Prod**는 같은 커밋이 데모에 성공적으로 배포된 후에만 저장소 변경을 배포합니다.
- 교회의 파일은 API가 해당 교회에 응답하기 전에 필요한 업그레이드를 받습니다.

**Rollback Prod**는 Lambda 코드만 되돌립니다. 업그레이드된 파일은 그대로 유지되므로, 이전 API 버전에서도 계속 작동할 수 있는 스키마 변경을 하세요. `plan`을 체크한 상태로 워크플로를 실행하면 저장소는 전혀 건드리지 않습니다.

백업, 점검, 복구 같은 호스팅 운영에 대해서는 Api 저장소의 [호스팅 SQLite 운영](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md)을 참고하세요.

## 생성되는 항목

각 API 배포는 다음 AWS Lambda 함수를 생성하거나 업데이트합니다.

| 함수 | 목적 |
|----------|---------|
| `web` | API Gateway를 통한 HTTP 요청 핸들러 |
| `mcpAuthorizer` | `/mcp` 요청의 토큰 사전 검사 |
| `socket` | WebSocket 연결 핸들러 |
| `timer15Min` | 30분마다 실행되는 개별 이메일 알림(이름은 이전 방식 그대로 남아 있음) |
| `timerMidnight` | 매일 자정의 요약 이메일 |
| `timerScheduledTasks` | 매일 실행되는 예약 작업 |
| `timerWebhooks` | 웹후크 전달과 예약된 푸시, 매분 실행 |
| `migrate` | SQLite 디렉터리가 설정되었는지 확인합니다. 더 이상 스키마를 변경하지 않습니다 |
| `sesFeedback` | SNS에서 전달되는 SES 반송 및 불만 알림 |

## 환경 구성

배포된 환경에서 구성은 `.env` 파일이 아니라 **AWS SSM Parameter Store**에서 가져옵니다. 배포 스크립트는 `deploy/template.json`의 `Metadata.SsmParameters` 아래에 나열된 SSM 값(`/demo/...`, `/prod/...` 같은 경로)을 읽고, NoEcho 스택 파라미터를 통해 환경 변수로 함수에 전달합니다. 따라서 값이 출력되지 않습니다. 값은 배포 시점에 읽히므로, 값을 바꾼 뒤에는 다시 배포하거나(롤백은 값을 새로 읽으므로) 롤백하세요.

:::warning
프로덕션 자격 증명을 저장소에 커밋하지 마세요. 모든 민감한 구성은 AWS SSM Parameter Store에 저장하고 실행 시점에 접근해야 합니다.
:::

:::tip
`main`에 병합할 때마다 먼저 데모 환경에 배포됩니다. Deploy Prod를 실행하기 전에, 예를 들어 [demo.b1.church](https://demo.b1.church)에서 변경 사항을 확인하세요.
:::

## 관련 문서

- **[로컬 API 설정](../api/local-setup.md)** -- 개발을 위한 API 설정
- **[모듈 구조](../api/module-structure.md)** -- Lambda 함수 아키텍처 이해하기
- **[웹 앱 배포](./web-apps.md)** -- 프런트엔드 애플리케이션 배포
