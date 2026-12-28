---
title: "Docker로 자체 호스팅하기"
description: "B1Admin, 교인 포털, API를 직접 관리하는 Linux 서버에 설치하고 관리합니다."
---

# Docker로 자체 호스팅하기

홈 서버, 사무실 서버, VPS 등 직접 관리하는 Linux 컴퓨터에서 B1Admin, 교인 포털, API를 실행하세요. 설치 프로그램이 Docker, 애플리케이션, 자동 HTTPS, 매일 밤 백업을 설정합니다. 이 스택은 SQLite를 사용하며 별도의 데이터베이스 서버가 필요하지 않습니다.

## 설치 {#install}

간편 설치 방법은 **Omarchy**와 **Ubuntu 24.04**를 지원합니다. 서버에서 터미널을 열고 다음을 실행하세요:

```bash
curl -fsSL https://admin.b1.church/install | sudo bash
```

설치 프로그램은 운영체제를 감지하여 Docker와 ChurchApps 서비스를 설치합니다. 다른 Linux 시스템에서 `sudo`로 실행하면 **Automatic setup supports Omarchy and Ubuntu.** 메시지와 함께 중단됩니다. 이런 시스템에서는 Compose v2.24.4 이상이 포함된 Docker Engine을 직접 설치하고, [B1Admin 가이드](https://github.com/ChurchApps/B1Admin/blob/main/README.md)의 수동 단계를 따르세요. 설치 파일은 `/opt/b1church`에 배치됩니다. 기본적으로 모든 IPv4 인터페이스에서 80번 및 443번 포트가 열려 있습니다. 서버에 접근할 수 있는 기기를 제어하려면 방화벽을 사용하세요.

설치가 끝나면 비공개 설정 링크가 출력됩니다. 설치 프로그램을 실행한 것과 같은 컴퓨터의 브라우저에서 이 링크를 열고, 30분 안에 등록하세요. 이 링크로 만든 첫 번째 계정이 서버 관리자가 됩니다. `#` 뒤에 있는 내용을 포함한 전체 링크를 비공개로 유지하세요. 등록 전에 링크가 만료되면, 서버에서 `sudo b1 setup-link`를 실행해 새 링크를 만드세요.

메일 서버를 설정하지 않아도 `alex@gmail.com` 같은 이메일 주소로 등록할 수 있습니다. 이 주소가 로그인 이름으로 사용됩니다. 발신 이메일이 없으면 비밀번호 재설정 이메일, 초대장, 주소 확인 기능을 사용할 수 없습니다. 앱 내 알림은 계속 작동합니다. 이메일 발송이 필요하면 나중에 직접 SMTP 서비스를 설정하세요.

설치 프로그램은 릴리스와 Docker 이미지를 내려받기 위해 외부 인터넷 접속이 필요합니다. 성경 읽기와 검색은 ChurchApps API를 사용합니다. 설치에 API 키나 계정은 필요하지 않습니다.

### 서버 관리자 권한 부여 {#grant-server-admin-access}

일반 가입 페이지로 등록했다면, 교회를 만들어도 서버 접근 권한이 생기지 않습니다. 모든 교회에 걸친 전체 접근 권한을 부여하려면, 의도한 관리자의 프로필 페이지에서 계정 ID와 로그인 주소를 확인하세요. 아래 명령의 두 개의 자리 표시자를 모두 바꾸고, 관리자가 다시 로그인하도록 하세요.

```bash
cd /opt/b1church
sudo docker compose exec api node tools/selfhost/grant-admin.mjs USER_ID EMAIL
```

## 도메인 사용하기 {#use-a-domain}

로컬 네트워크에서는 서버를 바로 사용할 수 있습니다. 인터넷에서 접속하려면 서버에 고정 공인 IP 주소를 부여하고, 그 주소를 가리키는 `church.example.org` 같은 DNS **A** 레코드를 만든 다음, 라우터와 방화벽에서 TCP 80번 및 443번 포트를 허용하세요. IPv6가 설정되어 있고 접근 가능한 경우에만 AAAA 레코드를 추가하세요. DNS가 서버를 가리키고 포트에 접근할 수 있게 되면, 번들된 Caddy 서비스가 HTTPS 인증서를 자동으로 발급받고 갱신합니다.

**새로 설치하는 경우**에는 예시 도메인을 바꾸고, 기본 설치 명령 대신 다음 명령을 사용하세요.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org
```

**기존 설치의 경우**에는 `/opt/b1church/.env`의 다음 항목을 편집하세요. 이 파일에는 비밀 정보가 들어 있으므로 비공개로 유지하세요.

```ini
DOMAIN=church.example.org
SITE_ADDRESS=church.example.org
PUBLIC_URL=https://church.example.org
B1_BIND_ADDRESS=0.0.0.0
```

변경 사항을 적용하려면 `/opt/b1church`에서 `sudo docker compose up -d --no-build`를 실행하세요. 다른 기기에서 인증서를 확인하고 `https://church.example.org/admin/`에 로그인하세요.

## 푸시 알림 {#push-notifications}

웹 푸시를 사용하려면 서버에서 VAPID 키 쌍을 생성하세요.

```bash
sudo docker run --rm node:lts-alpine npx --yes web-push generate-vapid-keys
```

두 키를 모두 Web Push 설정에 저장하고, 개인 키는 비밀로 유지하세요. 클라이언트는 일치하는 공개 키를 사용해야 합니다. SMTP, Pexels, YouTube, Vimeo, reCAPTCHA 같은 다른 연동 기능은 선택 사항입니다. 자격 증명을 입력할 때는 HTTPS 또는 localhost를 사용하세요.

## 데이터, 백업, 파일 저장소 {#data-backups-and-file-storage}

설치에서는 애플리케이션 데이터, 업로드된 파일, 비밀 정보, 백업을 Docker 볼륨과 비공개 설치 디렉터리에 보관합니다. `sudo b1 backup` 명령은 데이터베이스, 파일, 키, 설정을 포함한 체크섬 스냅숏을 만듭니다. 암호화된 사본은 서버와 떨어진 곳에 보관하세요. 백업과 복원 방법은 [B1Admin 가이드](https://github.com/ChurchApps/B1Admin/blob/main/README.md)를 참고하세요.

## 서버 관리 {#manage-the-server}

자체 B1Admin 사이트에서 **Server Admin → Host management**를 열면 상태 확인, 연동 설정, 백업 예약 또는 실행, 스냅숏 복원, 업그레이드 또는 롤백을 할 수 있습니다. 유지 관리 중에 Admin 연결이 끊기면, 다시 연결하고 상태를 확인한 뒤 재시도하세요. 복원하거나 롤백하면 스냅숏 이후에 만든 변경 사항은 사라집니다.

서버의 터미널에서 다음 명령을 실행할 수도 있습니다.

| 작업 | 명령 |
| --- | --- |
| 상태, 디스크 공간, 백업 확인 | `sudo b1 doctor` |
| 버전 및 실행 중인 서비스 확인 | `sudo b1 status` |
| 현재 안정 릴리스로 업그레이드 | `sudo b1 update` |
| 서비스 재시작 | `sudo b1 restart` |
| 로컬에서 비밀번호 재설정 | `sudo b1 reset-password` |
| 누군가 등록하기 전에 새 설정 링크 만들기 | `sudo b1 setup-link` |
| 백업 만들기 | `sudo b1 backup` |
| 최신 스냅숏으로 롤백 | `sudo b1 rollback` |
| 백업 복원 | `sudo b1 restore` |
| ChurchApps를 제거하고 데이터 유지 | `sudo b1 uninstall` |

업그레이드하기 전에는 항상 백업을 먼저 만듭니다. 매일 밤 백업은 기본적으로 서버 시간 오전 3시에 실행됩니다. `sudo b1 doctor`로 백업 상태를 확인하세요. 두 번째 사본을 만들려면 암호화된 드라이브를 마운트하고, 권한 `700`으로 root가 소유한 비공개 디렉터리를 만드세요. 디렉터리 경로를 사용하여 `sudo b1 backup-target /mnt/backup/churchapps`를 실행한 다음 `sudo b1 backup`을 실행하세요. 암호화는 대상 저장소가 제공합니다.

제거 명령은 `Continue with uninstall? [y/N]`을 묻습니다. 취소하려면 Enter를 누르고, 계속하려면 `y` 또는 `yes`를 입력하세요. ChurchApps를 중지하고 컨테이너와 시스템 서비스를 제거합니다. 데이터, 업로드된 파일, 설정, 백업은 보존됩니다.

### 새 서버에서 복원하기 {#restore-on-a-new-server}

빈 Docker 저장소가 있는 새 서버에 신뢰할 수 있는 백업을 마운트하세요. 예시 경로를 스냅숏 디렉터리로 바꾸세요. 백업에는 실행 파일과 자격 증명이 포함되어 있으므로 신뢰할 수 있는 백업만 사용하세요.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --recover /mnt/backup/churchapps/SNAPSHOT
```

사용자 지정 백업 일정이나 외부 대상은 다시 적용하세요. 트래픽을 새 서버로 옮기기 전에 로그인과 업로드된 파일을 확인하세요.

## 기존 설치 {#mysql-installations}

**MySQL 설치**에는 별도의 마이그레이션이 필요합니다. 현재 설치 프로그램은 MySQL 데이터베이스를 변환하지 않습니다. 기존 배포, 볼륨, 백업은 그대로 보관하세요.

`/opt/b1church`에 있는 **이전 표준 SQLite 설치**라면, 마이그레이션 전에 독립적인 백업을 만드세요. 사용자 지정 Compose 오버레이에는 별도의 계획이 필요합니다.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --migrate
```

## 선택 체크인 및 이전 사이트 {#optional-clients}

소스 빌드에서는 같은 서버에 B1Checkin 웹 키오스크와 B1Transfer 가져오기/내보내기 도구를 각각 독립된 사이트로 실행할 수도 있습니다. 설치 명령에 `--checkin`, `--transfer`, 또는 둘 다를 추가하세요. 이 옵션은 설치를 소스 빌드로 전환하며, 더 많은 시간과 메모리가 필요하고(설치 프로그램은 RAM이 약 6GB 미만이면 아래에서 경고합니다) `--version`과 함께 사용할 수 없습니다.

```bash
curl -fsSL https://admin.b1.church/install | sudo bash -s -- --domain church.example.org --checkin --transfer
```

| 옵션 | 로컬 주소 | `--domain church.example.org`를 사용할 때 |
| --- | --- | --- |
| `--checkin` | `http://checkin.localhost` | `https://checkin.church.example.org` |
| `--transfer` | `http://transfer.localhost` | `https://transfer.church.example.org` |

활성화하는 각 하위 도메인에 대해 같은 서버를 가리키는 DNS 레코드를 만드세요. 설치 프로그램은 완료되면 각 사이트의 주소를 출력합니다. B1Admin의 **Settings**에는 활성화된 사이트로 가는 **Import/Export**와 **B1Checkin** 링크가 표시됩니다. 각 사이트에는 별도의 로그인이 있으며, 링크는 B1Admin 세션을 전달하지 않습니다. 모든 데이터는 기존 API 볼륨에 그대로 남습니다. 기존 설치에 사이트를 추가하려면 [선택 클라이언트 안내](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md)를 참고하세요.

B1Transfer는 어떤 ChurchApps API에 대해서도 독립적으로 빌드하고 호스팅할 수 있습니다. [B1Transfer 직접 호스팅하기](https://github.com/ChurchApps/B1Transfer/blob/main/deploy/self-host.md)를 참고하세요.

앱 스토어의 B1 Church Checkin 앱도 별도 빌드 없이 여러분의 서버를 사용할 수 있습니다. 태블릿에 `https://church.example.org/api` 같은 API 주소를 입력하세요. [자체 B1 서버 사용하기](../../b1-checkin/getting-started/logging-in.md#using-your-own-b1-server)를 참고하세요. 앱의 충돌 보고는 여전히 ChurchApps로 전송되고, 업데이트도 여전히 앱 스토어와 ChurchApps에서 제공되므로, 스테이션이 여러분의 네트워크에만 연결되어야 한다면 `--checkin` 사이트나 자체 빌드를 사용하세요.

## Lessons.church API {#lessons-api}

설치 프로그램에는 Lessons.church가 포함되어 있지 않습니다. 직접 LessonsApi를 실행하려면 [LessonsApi 저장소](https://github.com/ChurchApps/LessonsApi)에서 Docker 이미지를 빌드하고, ChurchApps API가 사용하는 것과 같은 `jwt` 및 `encryption` 키 파일을 전달하세요. 그래야 두 서비스에서 로그인이 작동합니다. 이 서비스는 SQLite 데이터베이스와 업로드된 파일을 하나의 영구 `/data` 볼륨에 저장합니다. 처음 시작할 때 빈 데이터베이스를 만들고, 이후 시작 때 업그레이드합니다. 데이터베이스마다 컨테이너를 하나씩 실행하고, 백업을 위해 볼륨을 복사하기 전에 컨테이너를 중지하세요. 역방향 프록시 뒤에 있을 때는 `CONTENT_ROOT`를 `/content` 경로의 공개 HTTPS 주소로 설정하세요. 이 이미지에는 교육과정이나 성경 데이터가 없으므로, 바로 재생할 수 있는 동영상 파일을 업로드하세요. 명령은 저장소의 README를 참고하세요.

## 로컬 소스에서 빌드하기 {#building-from-source}

개발용 빌드는 [B1Admin 운영자 가이드](https://github.com/ChurchApps/B1Admin/blob/main/README.md)와 [선택 클라이언트 안내](https://github.com/ChurchApps/B1Admin/blob/main/deploy/optional-clients.md)를 참고하세요. 나중에 복구할 때 이미지를 다시 만들 수 있도록 빌드한 소스 리비전을 기록해 두세요.

## 문제 해결

- 설치 프로그램이 포트가 사용 중이라고 보고하면, `sudo ss -ltnp`로 80번 또는 443번 포트를 사용하는 서비스를 확인하세요.
- HTTPS가 시작되지 않으면, DNS 레코드가 서버를 가리키는지, 그리고 TCP 80번 및 443번 포트에 접근할 수 있는지 확인하세요. `sudo b1 logs caddy`로 로그를 확인하세요.
- `sudo b1 doctor`로 서비스와 백업 상태를 확인하고, `sudo b1 logs`로 최근 로그를 보세요.
- 업그레이드가 실패하면 `sudo b1 status`를 확인하세요. 필요하면 `sudo b1 rollback`으로 최신 스냅숏을 복원하세요.
