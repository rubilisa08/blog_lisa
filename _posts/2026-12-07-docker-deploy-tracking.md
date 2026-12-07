---
layout: post
title: "노드내용정리(2026.12.07)"
date: 2026-12-07 12:00:00 +0900
categories: [AI Agent 수업]
tags: [AI Agent, Docker, CI/CD, Cloud Run, Artifact Registry]
---

**Docker 이미지 배포 과정과 CI/CD 환경에서의 배포 추적**

## 1. 오늘 학습한 내용

오늘은 Docker 이미지를 빌드하고 배포하는 과정에서 각 단계가 어떻게 연결되는지 학습했다.

특히 Staging 환경에서 검증한 이미지가 Production 환경에 동일하게 배포되었는지 확인하는 방법과, 배포 이후 문제가 발생했을 때 어떤 정보를 통해 원인을 추적할 수 있는지 이해하는 데 집중했다.

단순히 서비스를 배포하는 것뿐 아니라 **현재 운영 중인 서비스가 어떤 코드와 이미지로 실행되고 있는지 확인하는 것이 중요하다**는 점을 배웠다.

## 2. Git Commit SHA와 Docker Image Digest의 차이

배포된 서비스의 버전을 추적하기 위해서는 Git Commit SHA와 Docker Image Digest를 구분해야 한다.

### Git Commit SHA
- Git에서 특정 코드 변경 상태를 식별하는 고유한 값
- 어떤 소스 코드 버전을 기반으로 이미지를 만들었는지 추적할 수 있음
- `/version` 응답에 commit 정보를 표시해 현재 실행 중인 코드의 버전을 확인할 수 있음

### Docker Image Digest
- Docker 이미지 콘텐츠를 식별하는 고유한 값
- 이미지의 실제 내용을 기준으로 생성되는 식별값
- Staging과 Production에서 동일한 이미지를 사용하고 있는지 비교할 때 활용

두 개념의 차이를 정리하면 다음과 같다.

| 구분 | Commit SHA | Image Digest |
|---|---|---|
| 식별 대상 | 소스 코드 | Docker 이미지 |
| 주요 역할 | 코드 버전 추적 | 이미지 동일성 확인 |
| 활용 | `/version` 확인 | 이미지 배포 추적 |

즉, Commit SHA가 같다고 반드시 이미지 Digest까지 같다는 의미는 아니다.

같은 코드에서 이미지를 다시 빌드하더라도 빌드 환경이나 의존성 등의 차이로 이미지가 달라질 수 있기 때문이다.

## 3. Docker Image Tag와 Digest

Docker 이미지에는 Tag와 Digest라는 두 가지 식별 방식이 있다.

### Tag
- 이미지에 붙이는 이름 또는 별칭
- 예: `friend-agent:latest`, `friend-agent:abc123`
- 사람이 이미지를 구분하기 쉽도록 사용
- 같은 Tag가 나중에 다른 이미지를 가리키도록 변경될 수 있음

### Digest
- 이미지 콘텐츠를 기준으로 식별하는 값
- 예: `sha256:...`
- 특정 이미지의 내용을 확인하고 비교하는 데 사용
- 이미지가 동일한지 확인할 때 Tag보다 신뢰할 수 있는 기준

따라서 Staging과 Production의 Tag가 같더라도 실제 이미지가 동일하다고 단정할 수 없다.

이미지의 동일성을 확인하려면 Digest를 비교해야 한다.

## 4. CI/CD 배포 파이프라인

코드가 실제 서비스에 배포되기까지 여러 단계를 거친다.

일반적인 Docker 이미지 배포 과정은 다음과 같다.

**① Build → ② Push → ③ Deploy**

1. Build
   - Dockerfile을 기반으로 Docker 이미지를 생성한다.
   - 코드와 실행에 필요한 환경을 이미지로 묶는다.

2. Push
   - 생성한 이미지를 Artifact Registry에 업로드한다.
   - 이미지와 Tag, Digest 등의 정보를 관리할 수 있다.

3. Deploy
   - Artifact Registry에 저장된 이미지를 Cloud Run에 배포한다.
   - 배포 결과로 새로운 Revision이 생성될 수 있다.

각 단계는 독립적이므로 Build와 Push가 성공했다고 Deploy까지 성공한 것은 아니다.

따라서 배포 로그를 통해 각 단계의 성공 여부를 따로 확인해야 한다.

## 5. Staging과 Production, 그리고 Image Promotion

Staging은 실제 운영 환경에 배포하기 전에 새로운 버전을 테스트하는 환경이다.

Production은 실제 사용자가 서비스를 이용하는 운영 환경이다.

여기서 중요한 개념이 Image Promotion이다.

### 기존 방식의 문제점

Staging에서 이미지 A를 빌드하고 테스트한 다음, Production에서 동일한 소스 코드를 다시 빌드해 이미지 B를 배포한다면 문제가 발생할 수 있다.

같은 코드로 빌드했더라도 이미지 A와 B가 완전히 동일하다는 보장은 없기 때문이다.

### Image Promotion 방식

Staging에서 테스트한 이미지를 그대로 Production에 배포하는 방식이다.

1. 이미지를 한 번 빌드한다.
2. Artifact Registry에 업로드한다.
3. Staging에 배포하고 테스트한다.
4. 검증이 완료된 동일한 이미지를 Production에 배포한다.
5. 두 환경의 Digest를 비교해 동일한 이미지인지 확인한다.

이렇게 하면 Staging에서 검증한 결과물을 Production에서도 그대로 사용할 수 있다.

## 6. Cloud Run Revision과 Traffic

Cloud Run에서 새로운 버전을 배포하면 새로운 Revision이 생성될 수 있다.

Revision은 Cloud Run 서비스의 특정 배포 버전을 의미한다.

예를 들어 다음과 같은 Revision이 존재할 수 있다.

- Revision A: 이전 버전
- Revision B: 새롭게 배포한 버전

여기서 주의할 점은 **새로운 Revision이 생성되었다고 해서 모든 사용자 요청이 자동으로 새로운 Revision에 전달되는 것은 아니라는 점**이다.

Cloud Run에서는 Revision별로 트래픽을 분배할 수 있다.

예를 들어 A에 20%, B에 80%의 트래픽을 할당할 수 있다.

따라서 새 버전이 정상적으로 배포되었는지 확인할 때는 Revision 생성 여부뿐 아니라 트래픽 할당 상태도 확인해야 한다.

## 7. 배포 이후 장애 추적 방법

실제 서비스에 문제가 발생했을 때는 단순히 웹사이트가 정상적으로 열리는지만 확인해서는 안 된다.

현재 Production에서 어떤 코드와 이미지가 실행되고 있는지 확인해야 한다.

오늘 학습한 주요 확인 정보는 다음과 같다.

| 확인 항목 | 확인 목적 |
|---|---|
| `/version`의 commit | 실행 중인 코드의 커밋 정보 확인 |
| Cloud Run Revision | 현재 배포된 버전 확인 |
| Revision 상세의 이미지 주소 | 해당 Revision이 사용하는 이미지 확인 |
| Artifact Registry Tag | 이미지에 지정된 태그 확인 |
| Image Digest | 실제 이미지 콘텐츠 비교 |
| GitHub Actions 배포 로그 | 빌드, Push, Deploy 과정 확인 |
| Cloud Run Traffic | 실제 요청이 어느 Revision으로 전달되는지 확인 |

특히 한 가지 정보만 확인해서 배포가 정상이라고 판단하면 안 된다.

각 정보를 서로 대조해야 코드부터 실제 운영 이미지까지의 연결 관계를 확인할 수 있다.

## 8. 오늘 학습하면서 이해한 핵심

이번 수업을 통해 Docker 배포는 단순히 이미지를 만들어 서버에 올리는 과정이 아니라, 코드와 이미지, 배포 환경 사이의 관계를 추적하는 과정이라는 점을 이해했다.

특히 다음 세 가지를 기억해야 한다.

1. **Commit SHA와 Image Digest는 다르다.** 코드는 Commit SHA로, 실제 이미지는 Digest로 추적한다.
2. **Staging에서 검증한 이미지를 Production에 그대로 배포하는 것이 중요하다.** 이를 통해 환경별 재빌드로 인한 차이를 줄일 수 있다.
3. **배포가 성공했다고 실제 운영 상태까지 정상이라는 의미는 아니다.** Revision, 이미지 주소, Digest, 트래픽, 배포 로그를 함께 확인해야 한다.

앞으로 배포 과정에서 문제가 발생하면 단순히 다시 배포하는 것이 아니라, 코드 → 이미지 → Registry → Cloud Run Revision으로 이어지는 흐름을 따라가며 원인을 추적할 수 있어야겠다.