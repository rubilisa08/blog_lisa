---
layout: post
title: "노드내용정리(2026.12.02)"
date: 2026-12-02 00:00:00 +0900
categories: [AI Agent 수업]
tags: [AI Agent, GitHub Actions, Cloud Run, CI/CD, OIDC, WIF]
---

**GitHub Actions와 Google Cloud Run으로 AI Agent 자동 배포하기**

## 1. 학습 배경

오늘 학습에서는 AI Agent 서비스를 실제 운영 환경에 배포하는 과정을 살펴보았다.

이전에는 코드를 작성하고 서비스를 실행하는 것에 집중했다면, 이번에는 작성한 코드를 어떻게 클라우드 서버에 배포하고, 변경 사항을 자동으로 반영할 수 있는지 배웠다.

특히 GitHub Actions와 Google Cloud Run을 연결하고, GitHub Actions가 Google Cloud에 보다 쉽고 안전하게 접근할 수 있도록 인증과 권한을 설정하는 과정이 핵심이었다.

## 2. GitHub Actions와 CI/CD 이해하기

먼저 CI/CD의 개념을 이해했다.

- **CI(continuous integration)**: 지속적 통합- 개발자가 작성한 코드를 자주 통합하고 자동으로 테스트하거나 검증하는 과정
- **CD(continuous deployment)**: 지속적 배포- 검증된 코드를 실제 서비스 환경에 배포하는 과정

GitHub Actions는 GitHub에서 제공하는 자동화 기능을 뜻한다.

예를 들어 main 브랜치에 새로운 코드가 반영되면 GitHub Actions가 자동으로 실행되도록 설정할 수 있다.

이번 실습에서는 다음과 같은 조건을 사용했다.

`on: push: branches: [main]`

이는 main 브랜치에 push가 발생했을 때 배포 워크플로가 실행된다는 의미라고 한다.

여기서 중요한 점은 GitHub Actions가 모든 YAML 파일을 자동으로 실행하는 것은 아니라는 것이다. 워크플로 파일은 저장소의 `.github/workflows/` 폴더 안에 있어야 한다.

## 3. GitHub Actions와 Cloud Run의 관계

처음에는 GitHub Actions와 Cloud Run이 각각 어떤 역할을 하는지 헷갈렸다.

두 서비스는 서로 대체하는 관계가 아니라 역할이 다르다.

- **GitHub Actions**: 언제, 어떤 작업을 자동으로 실행할지 관리하는 자동화 도구
- **Google Cloud Run**: 실제 AI Agent 서비스가 실행되는 클라우드 환경

즉, GitHub Actions가 배포 과정을 실행하고 Cloud Run은 배포된 서비스를 실행하는 역할을 한다.

이번 실습의 자동 배포 흐름은 다음과 같다.

1. 개발자가 코드를 수정한다.
2. Pull Request를 통해 변경 사항을 검토한다.
3. 변경 사항을 main 브랜치에 Merge한다.
4. main 브랜치에 push 이벤트가 발생한다.
5. GitHub Actions가 자동으로 실행된다.
6. Google Cloud 인증을 진행한다.
7. Cloud Run에 새로운 버전을 배포한다.

이 과정을 통해 사람이 매번 직접 배포 명령어를 입력하지 않아도 코드 변경 사항을 서비스에 반영할 수 있다.

## 4. OIDC와 WIF를 활용한 인증

이번 학습에서 가장 중요하면서도 헷갈렸던 부분은 GitHub Actions와 Google Cloud 사이의 인증 구조였다.

GitHub Actions가 Cloud Run에 배포하려면 Google Cloud에 접근할 수 있는 인증이 필요하다.

이때 사용한 기술이 OIDC와 WIF다.

### OIDC(OpenID Connect)

외부 시스템이 자신의 신원을 증명할 수 있도록 해주는 표준 방식이다.

이번 실습에서는 GitHub Actions가 OIDC 토큰을 요청하여 자신의 신원을 증명한다.

### WIF(Workload Identity Federation)

Google Cloud 외부에서 실행되는 프로그램이 장기 서비스 계정 키 파일 없이 Google Cloud에 접근할 수 있도록 해주는 인증 방식이다.

쉽게 구분하면 다음과 같다.

- OIDC: 외부 시스템이 자신의 신원을 증명하는 방식
- WIF: 외부 시스템의 신원을 확인하고 Google Cloud 권한과 연결하는 방식

전체적인 인증 흐름은 다음과 같다.

1. GitHub Actions가 GitHub에 OIDC 토큰을 요청한다.
2. GitHub가 OIDC 토큰을 발급한다.
3. GitHub Actions가 해당 토큰을 Google Cloud에 전달한다.
4. Google Cloud의 WIF Provider가 토큰의 신원과 저장소 조건을 확인한다.
5. 검증된 신원이 배포용 서비스 계정을 사용할 수 있는지 확인한다.
6. 권한이 확인되면 Google Cloud에 접근할 수 있는 단기 인증 토큰을 발급받는다.

여기서 중요한 점은 서비스 계정 JSON 키 파일을 별도로 만들거나 GitHub에 저장하지 않는다는 것이다.

장기간 사용할 수 있는 인증 키를 보관하는 대신 필요한 순간에 단기 토큰을 발급받는 방식이기 때문에 보안 측면에서 유리하다.

## 5. 서비스 계정을 세 개로 분리하는 이유

이번 실습에서는 서비스 계정을 하나만 사용하는 것이 아니라 세 개로 분리했다.

| 서비스 계정 | 역할 |
|---|---|
| Runtime | Cloud Run에서 실제 서비스 실행 |
| Deployer | GitHub Actions에서 배포 수행 |
| Builder | Cloud Build에서 컨테이너 이미지 빌드 |

처음에는 왜 이렇게 계정을 여러 개로 나누는지 이해하기 어려웠다.

하지만 각 계정이 수행하는 업무가 다르고 필요한 권한도 다르다는 점을 이해하니 분리하는 이유를 알 수 있었다.

예를 들어 Runtime 계정은 서비스가 실행되는 동안 LLM API 키를 읽어야 한다. 반면 Deployer 계정은 배포 작업을 수행하면 되므로 LLM API 키를 직접 읽을 필요가 없다.

이처럼 각 계정에 필요한 권한만 부여하는 원칙을 **최소 권한 원칙(Principle of Least Privilege)**이라고 한다.

서비스 계정을 분리하는 이유는 단순히 관리 편의성 때문이 아니라, 특정 계정에 문제가 발생하더라도 피해 범위를 줄이기 위해서다.

## 6. deploy.yml에서 확인해야 할 핵심 설정

자동 배포를 실행하는 워크플로 파일인 `deploy.yml`에서는 몇 가지 중요한 설정을 확인해야 한다.

| 항목 | 확인 내용 |
|---|---|
| `on` | main 브랜치에 push가 발생할 때 실행되는가? |
| `permissions` | `contents: read`, `id-token: write`가 설정되어 있는가? |
| `uses` | checkout, auth, deploy 액션이 올바른 버전으로 지정되어 있는가? |
| `service` | Cloud Run 서비스 이름이 `friend-agent`인가? |
| `region` | 배포 리전이 `us-central1`인가? |
| `flags` | Runtime 및 Builder 서비스 계정이 지정되어 있는가? |

특히 `permissions`에서 `id-token: write`는 GitHub Actions가 OIDC 토큰을 요청하기 위해 필요한 권한이라는 점을 이해했다.

## 7. COMMIT_SHA로 현재 배포 버전 확인하기

자동 배포가 완료되었다고 해서 실제로 어떤 코드가 서비스에 반영되었는지 바로 알 수 있는 것은 아니다.

이를 확인하기 위해 `COMMIT_SHA`라는 환경변수를 사용한다.

{% raw %}`COMMIT_SHA=${{ github.sha }}`{% endraw %}

여기서 `github.sha`는 해당 워크플로 실행을 발생시킨 커밋의 고유한 해시값이다.

이 값을 서비스의 환경변수로 저장하면 에이전트 서비스의 `/version` 경로에서 현재 실행 중인 커밋 정보를 확인할 수 있다.

즉, 브라우저에서 서비스 URL 뒤에 `/version`을 붙여 접속하면 현재 배포된 코드가 어떤 커밋으로 만들어졌는지 확인할 수 있다.

이를 통해 GitHub의 최신 커밋과 실제 Cloud Run에서 실행 중인 버전이 일치하는지 확인할 수 있다.

## 8. 이번 학습을 통해 이해한 점

이번 학습에서 가장 크게 느낀 점은 서비스를 개발하는 것과 실제 운영 환경에 배포하는 것은 서로 다른 과정이라는 것이다.

코드가 정상적으로 작성되어 있어도 인증 권한이 잘못 설정되어 있거나, 필요한 서비스 계정이 지정되지 않으면 배포가 실패할 수 있다.

또한 GitHub Actions 실행이 성공했다고 해서 실제 서비스가 정상적으로 동작한다고 단정할 수 없다는 점도 배웠다.

따라서 배포 이후에는 Cloud Run의 새로운 리비전, 트래픽 전환 상태, Runtime 서비스 계정, 실제 서비스 응답 등을 별도로 확인해야 한다.

결국 이번 학습을 통해 AI Agent 서비스를 만드는 것뿐만 아니라, 서비스를 안전하게 배포하고 운영하기 위해 필요한 기본적인 인프라 구조까지 이해할 수 있었다.

앞으로는 단순히 배포 성공 여부만 확인하는 것이 아니라, 각 단계에서 어떤 권한과 기술이 사용되는지 이해하면서 서비스를 운영하는 역량을 키우고 싶다.
