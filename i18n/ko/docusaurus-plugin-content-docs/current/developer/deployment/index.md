---
title: "배포"
description: "각 ChurchApps 프로젝트가 어디에 배포되는지 확인하세요. AWS Lambda API, S3 웹 앱, Expo 모바일 빌드, Railway 또는 Docker에서 직접 호스팅하는 B1 Admin까지 다룹니다."
---

# 배포

<div class="article-intro">

ChurchApps는 프로젝트 유형에 따라 다른 배포 전략을 사용합니다. API는 AWS Lambda에 배포되고, 웹 앱은 CloudFront와 함께 S3에 정적 사이트로 배포되며, 모바일 앱은 Expo EAS와 앱 스토어를 통해 빌드되고 배포됩니다.

</div>

## 프로젝트 유형별 배포

| 프로젝트 유형 | 배포 대상 | 도구 |
|-------------|-------------------|---------|
| [API](./apis.md) | AWS Lambda | CloudFormation 템플릿 + `deploy/deploy.mjs`(Node.js 24.x 런타임) |
| [웹 앱](./web-apps.md) | S3 + CloudFront | 정적 빌드, S3 동기화, CloudFront 무효화 |
| [모바일 앱](./mobile.md) | 앱 스토어 | Expo EAS Build + OTA 업데이트 |
| [직접 호스팅(Railway)](./railway-template.md) | Railway | 원클릭 템플릿: MySQL + Api + B1Admin + B1App |
| [직접 호스팅(Docker)](./docker.md) | 모든 Docker 호스트 | 한 줄 설치 프로그램. 미리 빌드된 GHCR 이미지 + Caddy, `./deploy/b1`로 업그레이드/백업/롤백 |
| [Caddy 커스텀 도메인 프록시](./caddy-proxy.md) | Windows EC2(Elastic IP `3.23.251.61`) | 정적 Caddyfile + WinSW 서비스 + 예약된 맵 동기화 |
| FreeShow | 직접 다운로드 | Electron Builder(플랫폼별 바이너리) |

## 환경

| 환경 | 목적 |
|-------------|-------------|
| `dev` | 로컬 개발 |
| `demo` | 공개 데모 인스턴스. `main`에 push될 때마다 배포되므로 프로덕션 이전 테스트 역할도 합니다 |
| `prod` | 프로덕션 |

:::info
각 환경은 고유한 API 엔드포인트, 데이터베이스, 구성을 가집니다. 환경별 설정은 로컬에서는 `.env` 파일로, 배포된 환경에서는 AWS SSM Parameter Store로 관리합니다.
:::
