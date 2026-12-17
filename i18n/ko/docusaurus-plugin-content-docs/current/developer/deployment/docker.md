---
title: "Docker로 자체 호스팅하기"
description: "Docker와 내장 SQLite 저장소를 사용해 본인 컴퓨터에 개인용 B1 Admin, 교인 포털, API를 설치하고, b1 명령으로 업그레이드하고 백업하세요."
---

# Docker로 자체 호스팅하기

<div class="article-intro">

Docker가 설치된 모든 컴퓨터(홈 서버, 소규모 VPS, 자체 설치 장비)에서 B1 Admin, B1 교인 포털과 웹사이트, API의 개인 인스턴스를 직접 실행할 수 있습니다. 명령 한 줄로 설치하고, 명령 한 줄로 업그레이드하며, 업그레이드할 때마다 먼저 백업을 만듭니다. 데이터는 SQLite 파일에 저장되므로 실행할 데이터베이스 서버가 없습니다. 자체 호스팅은 베타 단계입니다.

</div>

## 빠른 시작

<div class="prereqs">
<h4>필요한 것</h4>

- [Docker Engine](https://docs.docker.com/engine/install/)과 Compose v2.24.4 이상이 설치된 Linux 컴퓨터(또는 WSL이나 Git Bash를 사용하는 macOS/Windows. `b1` 도우미는 bash 스크립트입니다. Compose v2는 Docker Desktop에 포함되어 있습니다)
- 실행하려면 약 2GB의 RAM과 5GB의 디스크가 필요하며, 이미지를 빌드하는 동안에는 더 많이 필요합니다
- 외부로 나가는 HTTPS 접속. 성경 읽기와 검색은 ChurchApps API를 사용합니다
- 공개 사이트를 운영하려면: 컴퓨터를 가리키는 도메인 이름과 접근 가능한 80번 및 443번 포트

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/ChurchApps/B1Admin/main/deploy/install.sh | bash -s -- --domain church.example.org
```

`http://localhost`에서 실행하려면 `--domain`을 빼세요. 설치 프로그램은 `b1church` 폴더를 만들고, `.env`를 작성하고, GitHub의 소스로부터 API, B1 Admin, B1App 이미지를 빌드한 뒤, API가 정상 상태를 보고할 때까지 기다립니다. `b1church` 폴더가 이미 없는 디렉터리에서 실행하세요. API는 처음 시작할 때 데이터베이스 파일과 개인 키를 만듭니다.

일치하는 SQLite 릴리스가 게시되면, `--version X.Y.Z`를 추가하여 빌드 대신 미리 빌드된 이미지를 설치할 수 있습니다. 이전 `stable` 이미지는 이전 MySQL 버전에 속하며 이 설치 프로그램과 함께 작동하지 않습니다.

설치가 끝나면 다음과 같이 하세요.

1. `https://church.example.org/admin`(또는 http://localhost/admin)을 열고 **Register**를 클릭하세요.
2. 앱 안내에 따라 첫 번째 교회를 만드세요. 그 교회의 소유자가 됩니다. 교회가 만들어지는 즉시 웹사이트와 교인 포털이 `https://church.example.org/`에서 운영됩니다.
3. **Server Admin** 도구가 필요하면 [서버 관리자 권한을 직접 부여](#grant-server-admin-access)하세요.

:::warning
[이메일](#configuration)을 설정하기 전에는 사이트에 접근할 수 있는 누구나 어떤 주소로든 등록할 수 있습니다. 서버가 확인용 메시지를 보낼 수 없기 때문입니다. 메일과 접근을 설정하는 동안에는 새 서버를 방화벽 뒤에 두세요.
:::

모든 서비스는 하나의 도메인 뒤에서 실행됩니다.

| 경로 | 서비스 |
|------|---------|
| `/` | B1App -- 교회 웹사이트 및 교인 포털 |
| `/admin` | B1Admin -- 직원용 대시보드 |
| `/api` | API, 업로드된 파일, 실시간 업데이트 웹소켓 |

번들된 [Caddy](https://caddyserver.com/) 프록시가 `.env`에 있는 도메인의 Let's Encrypt 인증서를 자동으로 발급하고 갱신하므로 HTTPS는 자동으로 적용됩니다. 외부에 열리는 포트는 80번과 443번뿐입니다. `localhost` 설치는 같은 컴퓨터의 연결만 받습니다.

### 서버 관리자 권한 부여 {#grant-server-admin-access}

첫 번째 계정을 포함하여, 등록만으로는 누구도 서버 관리자가 되지 않습니다. Docker를 실행하는 컴퓨터에서, 해당 사람의 사용자 ID와 이메일 주소를 사용해 권한을 부여하세요. 먼저 계정 목록에서 ID를 찾고, 그 계정이 본인의 것인지 당사자에게 직접 확인하세요:

```bash
docker compose exec api node -e 'const {DatabaseSync}=require("node:sqlite"); console.table(new DatabaseSync("/data/shared.sqlite",{readOnly:true}).prepare("SELECT id, email FROM users").all())'
```

그다음 권한을 부여하세요:

```bash
docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

로그아웃했다가 다시 로그인하도록 하세요. 그러면 그 사람에게 **Server Admin** 페이지가 나타납니다.

## `b1` 명령

설치 프로그램은 `docker-compose.yml` 옆에 `deploy/b1` 스크립트를 남깁니다. 일상적으로 필요한 것은 이것뿐입니다.

| 명령 | 동작 |
|---------|--------------|
| `./deploy/b1 upgrade` | 백업을 만들고, 최신 소스를 빌드하거나(또는 설정된 릴리스를 가져와), 재시작한 뒤 API가 정상인지 확인 |
| `./deploy/b1 upgrade X.Y.Z` | 같은 동작이지만 게시된 특정 릴리스를 대상으로 함. 소스에서 빌드한 설치에는 사용하지 않음 |
| `./deploy/b1 backup` | 데이터베이스, 업로드된 파일, 키, `.env`를 `backups/<timestamp>-<id>/`에 저장합니다. API가 잠시 멈춥니다 |
| `./deploy/b1 restore backups/<timestamp>-<id>` | 현재의 모든 데이터, 파일, 키, 설정을 백업 내용으로 교체합니다 |
| `./deploy/b1 rollback` | 가장 최근 백업을 복원. 백업을 만들 때 사용하던 릴리스도 포함 |
| `./deploy/b1 status` | 설치된 버전과 컨테이너 상태 |
| `./deploy/b1 logs api` | 서비스 로그를 실시간으로 보기 |

릴리스는 버전이 붙은 하나의 번들로 배포되므로, 이미지 세 개가 항상 서로 맞습니다. 릴리스 노트는 [B1Admin 릴리스](https://github.com/ChurchApps/B1Admin/releases)에 있습니다.

## 구성 {#configuration}

모든 설정은 `docker-compose.yml` 옆의 `.env`에 있습니다. 설치 프로그램이 필수 항목을 채워 줍니다.

```bash
B1_VERSION=stable                        # which published release to use; ignored when you build from source
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org          # Caddy가 제공하는 주소. 로컬 설치라면 http://localhost
B1_BIND_ADDRESS=0.0.0.0                  # 127.0.0.1 accepts connections from this machine only
PUBLIC_URL=https://church.example.org    # 브라우저와 이메일이 사이트에 접근하는 주소

# 이메일 -- 강력히 권장. 없으면 교인이 스스로 비밀번호를 재설정할 수 없습니다
MAIL_SYSTEM=SMTP
SMTP_HOST=smtp.resend.com
SMTP_USER=resend
SMTP_PASS=re_xxxxxxxxx
SMTP_SECURE=false
SUPPORT_EMAIL=noreply@church.example.org
```

`.env`를 수정한 뒤에는 `docker compose up -d --no-build`로 적용하세요. 웹 앱은 브라우저의 주소를 보고 어떤 API와 통신할지 판단하므로, 도메인을 바꿀 때는 `SITE_ADDRESS`와 `PUBLIC_URL`만 수정하고 재시작하면 됩니다. 다시 빌드할 필요는 없습니다.

:::warning
API는 로그인 및 암호화 키를 `.env`가 아니라 `api-keys` 볼륨에 보관합니다. 암호화 키는 저장된 결제 게이트웨이 및 저장소 자격 증명을 보호하며, 키를 잃어버리면 그 자격 증명은 아무도 읽을 수 없습니다. `./deploy/b1 backup`에는 키와 `.env`가 포함되므로, 모든 백업을 비밀 정보처럼 다루세요.
:::

### 나중에 도메인으로 옮기기

`localhost`에 설치했다가 나중에 공개하고 싶다면, DNS가 컴퓨터를 가리키도록 설정하고, `.env`에서 `DOMAIN`, `SITE_ADDRESS`(도메인만 입력), `PUBLIC_URL`(`https://` + 도메인), `B1_BIND_ADDRESS=0.0.0.0`을 설정한 뒤 `docker compose up -d --no-build`를 실행하세요. Caddy는 첫 요청 때 인증서를 가져옵니다.

## 이메일, 헌금, 다중 사이트, 연동

다음 기능은 Railway 설치와 같은 환경 변수를 사용하며, Railway 대시보드 대신 `.env`에 설정합니다:

- **[이메일 / SMTP](./railway-template.md#1-email-highly-recommended)** -- Resend, Brevo, Gmail 설정 안내
- **[다중 사이트](./railway-template.md#3-multi-site-multiple-churches-on-one-instance)** -- 인스턴스 하나에 교회를 제한 없이 둘 수 있습니다. `/`는 슬러그가 `DEFAULT_CHURCH_SLUG`인 교회를 제공합니다(첫 번째 교회의 슬러그는 `church`). 추가 도메인은 이 컴퓨터를 가리키게 하고, B1Admin의 **설정 → 도메인**에서 연결하세요.
- **[온라인 헌금](./railway-template.md#4-online-giving-stripe--paypal)** -- 교회별로 관리자 화면에서 설정합니다.
- **[선택 연동 기능](./railway-template.md#6-optional-feature-integrations)** -- `OPENAI_API_KEY`, `OPENROUTER_API_KEY`, `YOUTUBE_API_KEY`, `PEXELS_KEY`, `VIMEO_TOKEN`, `GOOGLE_RECAPTCHA_SECRET_KEY`. 성경 조회에는 키가 필요 없으며, 서버가 ChurchApps API에서 가져옵니다
- **[푸시 알림](#push-notifications)** -- `WEB_PUSH_*`. 설치 프로그램은 이 값을 비워 두므로, 직접 추가하기 전까지 푸시는 꺼져 있습니다.

자체 호스팅 인스턴스에서는 초대장과 교회가 보내는 기타 이메일이 자동으로 켜집니다. (호스팅 서비스는 발신자 평판을 보호하기 위해 이 기능을 수동 검토 뒤에 둡니다.)

## 푸시 알림 {#push-notifications}

서버에 VAPID 키 쌍이 생기기 전까지 브라우저와 모바일 웹 푸시는 꺼져 있습니다. 설치 프로그램은 키를 만들지 않습니다. 키를 추가하기 전까지 모바일 웹 앱의 알림 페이지에는 이 사이트에서 푸시가 켜져 있지 않다고 표시됩니다.

1. 키 쌍을 만드세요. Docker만 있으면 됩니다.

   ```bash
   docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
   ```

2. 두 값을 `.env`에 추가하세요. `WEB_PUSH_SUBJECT`는 선택 사항이며, 푸시 서비스가 보게 되는 연락처 주소입니다.

   ```bash
   WEB_PUSH_PUBLIC_KEY=…
   WEB_PUSH_PRIVATE_KEY=…
   WEB_PUSH_SUBJECT=mailto:admin@example.org
   ```

3. 적용하세요.

   ```bash
   docker compose up -d --no-build
   ```

4. 확인하려면 B1Admin에서 **Server Admin → Server Health**를 여세요([서버 관리자 권한 부여](#grant-server-admin-access)가 필요합니다). Web Push 키 두 개가 모두 설정됨으로 표시되어야 합니다. 그러면 교인이 모바일 웹 앱에서 알림을 켤 수 있습니다.

:::warning
교인이 한 번 등록한 뒤에는 같은 키를 계속 사용하세요. 키를 바꾸면 기존 구독이 모두 무효화되고, 모든 기기가 다시 등록해야 합니다.
:::

## 데이터, 백업, 파일 저장소 {#data-backups-and-file-storage}

네 개의 명명된 Docker 볼륨이 모든 상태를 보관합니다.

| 볼륨 | 내용 |
|--------|----------|
| `b1church_api-data` | 공유 데이터베이스, 교회마다 데이터베이스 파일 하나, 로컬 스냅샷 |
| `b1church_api-keys` | 생성된 로그인 및 암호화 키 |
| `b1church_api-content` | 업로드된 파일 -- 사진, 문서, 웹사이트 이미지 |
| `b1church_caddy-data` | TLS 인증서 |

`./deploy/b1 backup`은 앞의 세 볼륨과 `.env`의 일관된 사본을 `backups/` 아래의 새 폴더에 체크섬과 함께 저장합니다. 실행하는 동안 API가 잠시 멈춥니다. cron으로 예약하세요:

```
0 3 * * * cd /opt/b1church && ./deploy/b1 backup >> backups/backup.log 2>&1
```

백업 폴더는 컴퓨터 밖으로 복사하기 전에 반드시 암호화하세요. 백업에는 교인 데이터와 저장된 자격 증명을 여는 키가 들어 있습니다. 오래된 백업은 자동으로 삭제되지 않으므로, 더 이상 필요 없는 백업은 직접 삭제하세요.

업로드된 파일은 항상 `api-content` 볼륨에 저장되므로, 미디어를 저장할 공간이 디스크에 충분한지 확인하세요.

:::warning
실행 중인 설치에서는 절대 `docker compose down -v`를 실행하지 마세요. `-v`는 볼륨과 그 안의 모든 데이터를 삭제합니다.
:::

### 새 컴퓨터에서 복원하기 {#restoring-on-a-new-machine}

배포 폴더와 백업을 새 컴퓨터로 복사하고, 같은 버전의 이미지를 빌드하거나 가져온 다음, 같은 Compose 프로젝트 이름으로 `./deploy/b1 restore backups/<timestamp>-<id>`를 실행하세요. Caddy는 자체 인증서를 요청합니다. 그다음 로그인할 수 있는지, 교회를 선택할 수 있는지, 업로드된 파일을 열 수 있는지 확인하세요. 신뢰할 수 있는 백업만 복원하세요.

## 업데이트

```bash
./deploy/b1 upgrade
```

순서대로 백업을 만들고, 새 이미지를 빌드하거나 가져오고, 컨테이너를 재시작한 뒤 상태 확인을 기다립니다. 어떤 단계라도 실패하면 중단하고 `./deploy/b1 rollback`을 실행하라고 안내합니다. 이 명령은 해당 백업을 복원합니다. 롤백하면 백업 이후에 입력한 내용은 모두 사라집니다.

API는 자체 데이터베이스 파일을 업그레이드합니다. 공유 데이터베이스는 API가 시작될 때 업그레이드되고, 각 교회의 파일은 그 교회에 응답하기 전에 업그레이드됩니다. 따로 실행할 데이터베이스 명령은 없습니다.

소스에서 빌드한 경우 롤백은 현재 컴퓨터에 있는 이미지를 사용합니다. 이전 소스 버전으로 돌아가야 할 때 다시 빌드할 수 있도록 실행 중이던 소스 버전을 기록해 두세요.

## MySQL 버전을 설치한 경우 {#mysql-installations}

2026년 12월 16일 이전에 만든 설치는 데이터를 MySQL에 보관합니다. 현재 버전은 이를 읽을 수 없으며, 자동 변환은 없습니다.

- 기존 폴더, Docker 볼륨, 백업은 그대로 두세요. 현재 파일로 `docker-compose.yml`이나 `deploy` 폴더를 교체하지 마세요.
- 교체하면, 새 `b1` 명령은 "Legacy MySQL installation detected"를 표시하며 멈추고 아무것도 바꾸지 않습니다.
- SQLite 버전을 사용해 보려면, 다른 컴퓨터에 새로운 빈 서버로 설치하세요.

## 로컬 소스에서 빌드하기 {#building-from-source}

GitHub 대신 자신의 체크아웃에서 빌드하려면, B1Admin, Api, B1App을 나란히 복제한 다음 B1Admin 폴더에서 다음을 실행하세요:

```bash
API_CONTEXT=../Api B1APP_CONTEXT=../B1App ./deploy/b1 install --build
```

그다음 생성된 `.env`에 `API_CONTEXT`와 `B1APP_CONTEXT`를 추가하면 이후 업그레이드에서도 같은 폴더를 사용합니다. 각각 git ref를 지정할 수도 있습니다. API만 실행하려면 [자체 서버에서 API 실행하기](https://github.com/ChurchApps/Api/blob/main/docs/selfhost.md)를 참고하세요.

## 문제 해결

| 증상 | 가능한 원인 | 해결 방법 |
|---------|--------------|--------------|
| `api` 컨테이너가 계속 재시작됨 | 데이터베이스 업그레이드 실패, 키 파일 누락, 또는 환경에 남은 이전 데이터베이스 설정 | `./deploy/b1 logs api`로 원인을 확인하세요. 무엇이든 바꾸기 전에 원본 파일과 백업을 보관하세요 |
| `api` 로그에 "does not match the persistent key"가 표시됨 | `JWT_SECRET` 또는 `ENCRYPTION_KEY`가 다른 값으로 환경에 추가됨 | 해당 설정을 제거하세요. API는 자체적으로 생성한 키를 사용합니다 |
| 브라우저에 인증서 경고가 표시됨 | DNS가 아직 이 컴퓨터를 가리키지 않음, 또는 80/443번 포트가 차단됨 | DNS나 방화벽을 고치세요. Caddy가 스스로 재시도합니다 |
| `/`에 웹사이트 대신 대시보드가 표시됨 | 아직 교회가 없음, 또는 `DEFAULT_CHURCH_SLUG`가 맞지 않음 | 교회를 만들거나, **설정 → 교회**에서 슬러그를 설정하세요 |
| "Check your email"이 표시되지만 이메일이 도착하지 않음 | `MAIL_SYSTEM=SMTP`인데 자격 증명이 잘못됨 | 자격 증명을 고치거나, `MAIL_SYSTEM`을 비워서 이메일을 끄세요 |
| 모바일 웹 앱에 푸시 알림이 켜져 있지 않다고 표시됨 | 서버에 VAPID 키가 없음 | [푸시 알림](#push-notifications)에 설명된 대로 키를 추가하세요 |
| 채팅이나 실시간 기능이 작동하지 않음 | 앞단의 다른 프록시가 웹소켓을 차단함 | 소켓은 같은 포트의 `/api/`에 있습니다. `Upgrade` 헤더를 허용하세요 |
| `install`이 "Existing SQLite data"로 거부됨 | 이전 설치가 데이터 볼륨을 남겨 둠 | 일치하는 `.env`를 다시 넣고 `./deploy/b1 upgrade`를 사용하거나, 새 프로젝트 이름을 선택하세요 |
| `b1`이 "Legacy MySQL installation detected"로 거부됨 | 폴더나 프로젝트가 MySQL 설치에 속함 | [MySQL 버전을 설치한 경우](#mysql-installations)를 참고하세요 |
| 성경 읽기 또는 검색이 실패함 | 서버가 `api.churchapps.org`에 접속할 수 없음 | 외부로 나가는 HTTPS 접속을 허용하세요 |

그래도 해결되지 않나요? `./deploy/b1 logs`의 출력과 함께 [github.com/ChurchApps/ChurchAppsSupport/issues](https://github.com/ChurchApps/ChurchAppsSupport/issues)에 이슈를 등록하세요.

## 관련 문서

- **[Railway에서 자체 호스팅하기](./railway-template.md)** -- 공통 이메일, 도메인, 다중 사이트, 헌금 가이드
- **[초기 설정](../../getting-started/initial-setup.md)** -- 교회를 만든 뒤 처음 할 일
- **[API 로컬 설정](../api/local-setup.md)** -- 개발을 위해 스택을 직접 실행하기
