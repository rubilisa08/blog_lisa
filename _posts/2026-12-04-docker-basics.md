---
layout: post
title: "노드내용정리(2026.12.04)"
date: 2026-12-04 12:00:00 +0900
categories: [AI Agent 수업]
tags: [AI Agent, Docker, Dockerfile, Cloud Run]
---

**Docker 이해하기: Dockerfile부터 이미지 빌드와 배포까지**

## 1. Dockerfile이란?

Dockerfile은 Docker 이미지를 만들기 위한 설명서다.

애플리케이션을 실행하려면 프로그램 코드뿐 아니라 Python, 라이브러리, 시스템 프로그램 등 여러 실행 환경이 필요하다.

예를 들어 OCR 기능이 있는 AI Agent를 실행하려면 다음과 같은 요소가 필요하다.

- Python 실행 환경
- FastAPI, OpenAI 등 Python 라이브러리
- Tesseract OCR 프로그램
- 애플리케이션 코드

이러한 실행 환경을 Dockerfile에 명령어로 작성하면 Docker가 해당 내용을 바탕으로 이미지를 만든다.

대표적인 Dockerfile 명령어는 다음과 같다.

| 명령어 | 역할 |
|---|---|
| `FROM` | 어떤 베이스 이미지에서 시작할지 지정 |
| `RUN` | 이미지 생성 과정에서 프로그램 설치 및 명령 실행 |
| `WORKDIR` | 작업 디렉터리 지정 |
| `COPY` | 프로젝트 파일을 이미지 안으로 복사 |
| `USER` | 컨테이너를 실행할 사용자 지정 |
| `CMD` | 컨테이너가 시작될 때 실행할 명령 지정 |

예를 들어 `FROM python:3.13-slim-bookworm`은 Python 3.13과 Debian 기반의 경량 실행환경을 베이스 이미지로 사용한다는 의미다.

## 2. Docker 이미지는 어떻게 만들어질까?

Docker 이미지는 단순히 프로그램 코드만 저장한 파일이 아니다.

프로그램을 실행하는 데 필요한 운영체제 기반 환경, 프로그램, 라이브러리, 코드 등을 함께 포함한다.

예를 들어 다음 명령어는 Docker 이미지 안에 Tesseract와 한국어 인식 데이터를 설치한다.

```dockerfile
RUN apt-get update && apt-get install -y \
    tesseract-ocr \
    tesseract-ocr-kor
```

여기서 중요한 점은 Tesseract를 내 컴퓨터에 직접 설치하지 않아도 된다는 것이다.

내 컴퓨터에 설치하는 대신 Docker 이미지 내부에 설치하기 때문에, 해당 이미지를 실행하는 컨테이너 안에서는 OCR 기능을 사용할 수 있다.

즉, 프로그램 실행에 필요한 환경을 Docker 이미지에 함께 포함하면 다른 컴퓨터나 서버에서도 동일한 실행환경을 사용할 수 있다.

## 3. .dockerignore: 이미지에 포함하지 않을 파일 지정

Docker 이미지를 만들 때 프로젝트의 모든 파일을 포함할 필요는 없다.

예를 들어 프로젝트에 다음과 같은 파일이 있다고 가정하자.

```text
friend-agent/
├── app/
├── static/
├── requirements.txt
├── .env
├── tests/
├── docs/
└── Dockerfile
```

여기서 `.env`에는 API 키와 같은 민감한 정보가 들어갈 수 있으므로 이미지에 포함하지 않는 것이 중요하다.

또한 테스트 파일이나 문서, Python 캐시 파일도 실제 서비스 실행에 필요하지 않다면 제외할 수 있다.

이를 위해 사용하는 파일이 `.dockerignore`다.

```text
.env
tests/
docs/
**/__pycache__/
```

`.dockerignore`는 Docker 이미지 빌드 시 복사 대상에서 제외할 파일과 폴더를 지정하는 설정 파일이다.

특히 `**/__pycache__/`처럼 작성하면 특정 위치뿐 아니라 하위 폴더에 있는 Python 캐시 폴더까지 제외할 수 있다.

여기서 주의할 점은 `.env`를 이미지에서 제외하는 것과 API 키를 컨테이너에 전달하는 것은 별개의 작업이라는 것이다.

API 키는 이미지에 저장하지 않고 컨테이너 실행 시 환경변수로 전달할 수 있다.

## 4. Docker 레이어와 레이어 캐시

Dockerfile을 이해할 때 중요한 개념 중 하나가 레이어(Layer)다.

Docker는 이미지를 만들 때 명령어에 따른 파일 변경사항을 단계별로 관리한다. 이렇게 이미지의 변경사항을 구성하는 단위를 레이어라고 한다.

예를 들어 다음과 같은 Dockerfile을 작성했다고 가정하자.

```dockerfile
FROM python:3.13-slim-bookworm

RUN apt-get update && apt-get install -y tesseract-ocr

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

CMD ["python", "main.py"]
```

Docker는 위에서부터 순서대로 작업을 수행한다.

그런데 다음 빌드에서도 이전과 동일한 작업이 있다면 기존 결과를 재사용할 수 있다. 이를 **레이어 캐시(Layer Cache)**라고 한다.

### 레이어 캐시가 필요한 이유

매번 이미지를 새로 만들 때마다 Python을 설치하고, Tesseract를 설치하고, 모든 라이브러리를 다시 설치한다면 빌드 시간이 길어질 것이다.

하지만 변경되지 않은 단계는 이전 빌드 결과를 재사용할 수 있다.

예를 들어 다음과 같은 실험을 할 수 있다.

**① 아무것도 수정하지 않고 다시 빌드**

```bash
docker build -t friend-agent:local .
```

기존 빌드와 동일하다면 여러 단계에 `CACHED`가 표시된다.

**② README.md만 수정하고 다시 빌드**

이번에는 README.md만 수정한 후 동일한 명령어를 실행한다.

이때 README.md가 `COPY . .` 명령어의 복사 대상에 포함되어 있다면 다음과 같은 결과가 나타난다.

| 빌드 단계 | 결과 |
|---|---|
| 베이스 이미지 | 캐시 재사용 |
| Tesseract 설치 | 캐시 재사용 |
| Python 라이브러리 설치 | 캐시 재사용 |
| `COPY . .` | 다시 실행 |

README.md만 변경했기 때문에 Tesseract나 Python 라이브러리를 다시 설치할 필요가 없는 것이다.

### Dockerfile 명령어 순서가 중요한 이유

이러한 캐시의 특성을 활용하려면 변경이 적은 파일과 자주 변경되는 파일을 구분해서 복사하는 것이 좋다.

권장하는 순서는 다음과 같다.

```dockerfile
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
```

이렇게 하면 애플리케이션 코드만 변경되었을 때 Python 라이브러리를 설치하는 단계의 캐시를 재사용할 수 있다.

반대로 처음부터 `COPY . .`를 실행하면 코드가 조금만 바뀌어도 그 아래의 라이브러리 설치 단계까지 다시 실행될 수 있다.

따라서 **변경이 적은 작업을 먼저 수행하고, 자주 변경되는 코드는 나중에 복사하는 것이 효율적이다.**

## 5. Buildpacks와 Dockerfile의 차이

Docker 이미지를 만드는 방법에는 Buildpacks를 이용하는 방식과 Dockerfile을 이용하는 방식이 있다.

| 구분 | Buildpacks | Dockerfile |
|---|---|---|
| 실행환경 구성 | 자동으로 분석 및 구성 | 개발자가 직접 지정 |
| 설정 방식 | 자동화된 빌드 규칙 활용 | 명령어를 직접 작성 |
| 세부 제어 | 상대적으로 제한적 | 세부적인 환경 제어 가능 |
| 주요 특징 | 간편한 빌드 | 명확하고 구체적인 환경 관리 |

기존에는 Google Cloud의 Buildpacks가 프로젝트를 분석해 필요한 실행환경을 자동으로 구성했다.

하지만 Dockerfile을 추가하면 Cloud Run의 소스 배포 과정에서 Dockerfile을 이용해 이미지를 만들 수 있다.

이번 실습에서는 기존 Buildpacks 방식에서 Dockerfile 방식으로 전환하면서, 베이스 이미지를 직접 지정하고 실행환경을 관리하는 방법을 배웠다.

## 6. Docker 이미지와 실제 배포 환경

로컬에서 Docker 이미지를 만들고 테스트했다고 해서 그 이미지를 그대로 서버에 올리는 것은 아니다.

로컬 컴퓨터와 서버는 CPU 아키텍처가 다를 수 있고, 실제 배포에서는 어떤 코드와 설정으로 이미지를 만들었는지 추적하는 것도 중요하기 때문이다.

따라서 이번 실습에서는 로컬 이미지를 테스트 목적으로 사용하고, 실제 서버에 배포할 이미지는 배포 과정에서 Dockerfile을 이용해 다시 생성하도록 구성했다.

---

## 마무리: 이번 학습에서 이해한 Docker의 핵심

이번 학습을 통해 Docker는 단순히 프로그램을 실행하는 도구가 아니라, 프로그램이 실행되는 데 필요한 환경을 이미지로 구성하고 관리하는 기술이라는 점을 이해했다.

특히 다음 세 가지가 중요했다.

1. **Dockerfile:** 프로그램 실행에 필요한 환경과 명령어를 정의한다.
2. **Docker Image:** Dockerfile을 바탕으로 만들어진 실행환경의 묶음이다.
3. **Layer Cache:** 변경되지 않은 빌드 결과를 재사용해 이미지 생성 시간을 줄인다.

또한 `.dockerignore`를 이용해 이미지에 포함할 파일을 관리하고, Dockerfile의 명령어 순서를 최적화하면 보안과 빌드 효율을 함께 개선할 수 있다는 점을 배웠다.