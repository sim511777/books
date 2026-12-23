# 4장. Dockerfile 작성법

[◀ 이전: 3장. 이미지와 레이어](ch03-이미지와레이어.md) | [📖 목차](00-목차.md) | [다음: 5장. 멀티스테이지 빌드](ch05-멀티스테이지빌드.md)

---

앞선 장에서 컨테이너 이미지는 여러 개의 읽기 전용 레이어가 겹쳐 만들어진다는 사실을 배웠습니다. 이제 직접 **Dockerfile**을 작성하여 재현 가능하고 안전하며 빌드 속도가 빠른 이미지를 만들어 볼 차례입니다.

Dockerfile은 이미지를 조립하는 설계도(레시피)입니다. 같은 Dockerfile과 소스 코드가 있으면 개발자 노트북, CI 서버, 운영 환경 어디서든 동일한 결과를 만들어 낼 수 있습니다. 이 장에서는 현대적인 **BuildKit** 환경을 기준으로 핵심 지시어와 레이어 캐싱 전략을 실전 예제와 함께 다룹니다.

---

## 4.1 Dockerfile의 역할과 빌드 과정

`docker build` 명령을 실행하면 Docker는 지정한 **빌드 컨텍스트(Build Context)**를 BuildKit 빌드 엔진에 전달하고, Dockerfile의 지시어를 위에서 아래로 실행하며 레이어를 생성합니다.

```mermaid
flowchart LR
    A["빌드 컨텍스트 (로컬 디렉터리)"] --> B[".dockerignore 필터링"]
    B --> C["BuildKit 빌드 엔진"]
    D["Dockerfile"] --> C
    C --> E["레이어 캐시 확인 및 실행"]
    E --> F["최종 OCI/Docker 이미지"]
```

최신 Docker(Docker Engine 23.0+, Docker Desktop 기본값)에서는 BuildKit이 기본 빌드 백엔드입니다. Dockerfile 첫 줄에 프런트엔드 문법 지시어를 명시하면 구버전 데몬에서도 최신 BuildKit 문법을 일관되게 사용할 수 있습니다.

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim
```

기본 빌드 명령어는 다음과 같습니다.

```bash
# 현재 디렉터리(.)를 빌드 컨텍스트로 사용하여 이미지 빌드
docker build -t my-app:1.0 .

# 다른 이름/경로의 Dockerfile 지정
docker build -f docker/Dockerfile.prod -t my-app:prod .
```

> [!TIP]
> `docker build`의 마지막 인자(`.`)는 Dockerfile의 위치가 아니라 **빌드 컨텍스트의 경로**입니다. BuildKit이 Dockerfile의 `COPY` 지시어로 읽을 수 있는 파일은 모두 이 빌드 컨텍스트 안에 있어야 합니다.

---

## 4.2 베이스 이미지와 작업 디렉터리: `FROM`, `WORKDIR`

### `FROM`

모든 Dockerfile(문법 주석 `# syntax=...` 제외)은 `FROM` 지시어로 시작합니다. 어떤 베이스 이미지 위에서 새 이미지를 쌓을지 결정합니다.

```dockerfile
# 권장: 메이저/마이너 버전과 변형(variant)을 명시
FROM node:22-bookworm-slim

# 더 엄격한 재현성이 필요한 경우 다이제스트(digest) 고정
FROM node:22-bookworm-slim@sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
```

- `latest` 태그에 의존하면 시간이 지남에 따라 베이스 이미지가 바뀌어 빌드가 예기치 않게 깨질 수 있습니다.
- 프로덕션 환경에서는 `22-bookworm-slim`, `3.12-slim`, `1.27-alpine`처럼 **버전과 변형**을 함께 고정하세요.

### `WORKDIR`

`WORKDIR`는 이후 `RUN`, `COPY`, `ADD`, `CMD`, `ENTRYPOINT` 지시어가 실행될 작업 디렉터리를 지정합니다. 디렉터리가 없으면 자동으로 생성합니다.

```dockerfile
# 나쁜 예: RUN cd 는 다음 레이어에 유지되지 않음
RUN mkdir /app
RUN cd /app
RUN pwd   # 여전히 / 출력

# 좋은 예: WORKDIR 사용 (절대 경로 권장)
WORKDIR /app
```

`WORKDIR`는 여러 번 사용할 수 있으며, 상대 경로를 쓰면 이전 `WORKDIR`를 기준으로 이동합니다. 가독성과 실수 방지를 위해 **절대 경로**를 사용하는 것이 좋습니다.

---

## 4.3 파일 복사와 명령 실행: `COPY`, `ADD`, `RUN`

### `COPY` vs `ADD`

두 지시어 모두 빌드 컨텍스트의 파일을 이미지 안으로 복사하지만, 동작 범위가 다릅니다.

| 구분 | `COPY` | `ADD` |
| --- | --- | --- |
| 로컬 파일/디렉터리 복사 | 지원 | 지원 |
| 원격 URL 다운로드 | 미지원 | 지원 (권장하지 않음) |
| 로컬 압축 파일(`.tar.gz` 등) 자동 해제 | 미지원 | 지원 |
| `--chown`, `--chmod` 옵션 | 지원 | 지원 |
| 명시성/예측 가능성 | 높음 (기본 권장) | 낮음 (암묵적 동작 존재) |

**원칙은 단순합니다. 항상 `COPY`를 기본으로 사용하세요.** `ADD`는 로컬 tar 아카이브를 의도적으로 자동 압축 해제해야 할 때처럼 특별한 이유가 있을 때만 사용합니다. 원격 파일을 받아야 한다면 `RUN curl ...`로 다운로드한 뒤 체크섬 검증(`sha256sum`)까지 같은 레이어에서 처리하고 임시 파일을 지우는 것이 훨씬 안전합니다.

```dockerfile
# 기본 파일 복사
COPY package.json package-lock.json ./

# 비루트 사용자 소유권으로 복사 (별도 chown 레이어 불필요)
COPY --chown=node:node src/ ./src/

# 실행 권한을 부여하며 복사
COPY --chmod=755 scripts/entrypoint.sh /usr/local/bin/entrypoint.sh
```

> [!IMPORTANT]
> `COPY`로 복사한 뒤 다음 줄에서 `RUN chown -R appuser:appuser /app`을 실행하면 파일이 **두 개의 레이어에 중복 저장**되어 이미지 크기가 커집니다. 가능하면 `COPY --chown=...` 옵션을 사용하세요.

### `RUN`

`RUN`은 이미지 **빌드 시점**에 명령을 실행하고 그 결과를 새로운 레이어로 커밋합니다.

```dockerfile
# Shell 형식 (기본): /bin/sh -c 로 실행
RUN apt-get update && apt-get install -y --no-install-recommends curl

# Exec 형식: 셸을 거치지 않고 직접 실행
RUN ["python3", "-c", "print('hello during build')"]
```

패키지 설치 시에는 다음 세 가지를 한 `RUN` 레이어로 묶는 것이 정석입니다.

```dockerfile
# Debian / Ubuntu 기반
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*
```

- `apt-get update`와 `install`을 별도 `RUN`으로 분리하면, 캐시된 오래된 패키지 인덱스를 사용해 설치 실패가 발생할 수 있습니다.
- `--no-install-recommends`로 불필요한 권장 패키지 설치를 막아 이미지 크기를 줄입니다.
- 같은 `RUN` 안에서 `/var/lib/apt/lists/*`를 삭제해야 해당 캐시가 레이어에 남지 않습니다.

#### BuildKit 캐시 마운트 활용

BuildKit을 사용하면 패키지 관리자 캐시를 이미지 레이어에 포함하지 않으면서도 다음 빌드 때 재사용할 수 있습니다.

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .

# pip 다운로드 캐시는 빌드 캐시에만 유지되고 최종 이미지에는 남지 않음
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
```

Node.js나 APT에서도 같은 패턴을 쓸 수 있습니다.

```dockerfile
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends gcc
```

---

## 4.4 변수 관리: `ARG` vs `ENV`

Dockerfile에서 변수를 다루는 두 지시어인 `ARG`와 `ENV`는 **사용 가능한 시점**과 **이미지 잔류 여부**가 다릅니다.

| 구분 | `ARG` | `ENV` |
| --- | --- | --- |
| 사용 시점 | **빌드 시점**에만 유효 | **빌드 시점 + 컨테이너 런타임** 모두 유효 |
| 컨테이너 내부 노출 | 기본 미노출 | 환경 변수로 노출 (`docker inspect`로 조회 가능) |
| 변경 방법 | `docker build --build-arg KEY=VAL` | `docker run -e KEY=VAL` |
| 주요 용도 | 베이스 이미지 버전, 빌드 옵션 | 앱 설정값(`PORT`, `NODE_ENV`, `TZ` 등) |

```dockerfile
# syntax=docker/dockerfile:1
# FROM 이전의 ARG는 FROM 절에서만 사용 가능
ARG PYTHON_VERSION=3.12
FROM python:${PYTHON_VERSION}-slim

# FROM 이후에 다시 선언해야 RUN 등에서 사용 가능
ARG APP_VERSION=dev
ARG BUILD_DATE=unknown

# ENV는 런타임까지 유지됨
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    APP_PORT=8080 \
    APP_VERSION=${APP_VERSION}

LABEL org.opencontainers.image.version="${APP_VERSION}" \
      org.opencontainers.image.created="${BUILD_DATE}"
```

빌드 시점에 값을 전달하는 예시입니다.

```bash
docker build \
  --build-arg PYTHON_VERSION=3.12 \
  --build-arg APP_VERSION=1.4.0 \
  --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -t my-python-app:1.4.0 .
```

> [!CAUTION]
> API 키, 데이터베이스 비밀번호, 개인 키(SSH Key) 같은 **민감한 정보는 절대 `ARG`나 `ENV`에 넣지 마세요.** `ARG`도 이미지 히스토리(`docker history`)에 흔적이 남을 수 있습니다. 빌드 시점에만 필요한 비밀 값은 BuildKit의 `RUN --mount=type=secret` 기능을 사용하고, 런타임 비밀 값은 오케스트레이터의 Secret이나 환경 주입을 사용하세요.

```dockerfile
# syntax=docker/dockerfile:1
# 안전하게 빌드 시점 시크릿 사용 (이미지 레이어에 저장되지 않음)
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN="$(cat /run/secrets/npm_token)" npm ci
```

```bash
docker build --secret id=npm_token,env=NPM_TOKEN -t my-app:1.0 .
```

---

## 4.5 컨테이너 실행 명령: `CMD` vs `ENTRYPOINT`

`RUN`이 빌드 시점에 실행되는 반면, `CMD`와 `ENTRYPOINT`는 컨테이너가 **시작될 때** 실행할 명령을 지정합니다.

### Exec 형식 vs Shell 형식

| 형식 | 문법 예시 | PID 1 프로세스 | 시그널 전달(`SIGTERM`) |
| --- | --- | --- | --- |
| **Exec 형식 (권장)** | `CMD ["node", "server.js"]` | `node` (앱 자체) | 정상 전달 |
| **Shell 형식** | `CMD node server.js` | `/bin/sh -c` | 셸이 자식에게 넘기지 않을 수 있음 |

Exec 형식은 JSON 배열 문법을 사용하므로 반드시 **큰따옴표(`"`)**를 써야 합니다. 환경 변수 치환(`$PORT`)이 필요한 경우에는 앱 내부에서 직접 읽거나 엔트리포인트 스크립트에서 처리하세요.

### `CMD`와 `ENTRYPOINT`의 차이와 조합

- **`CMD`**: 컨테이너의 **기본 실행 명령 또는 기본 인자**를 정의합니다. `docker run <이미지> <명령>`으로 뒤에 인자를 넘기면 완전히 덮어씌워집니다.
- **`ENTRYPOINT`**: 컨테이너가 실행할 **고정 실행 파일**을 정의합니다. `docker run <이미지> <인자>`로 넘긴 값은 `ENTRYPOINT` 뒤에 인자로 **추가**됩니다.

실전에서 자주 쓰는 패턴은 다음과 같습니다.

#### 패턴 1: 일반적인 웹 애플리케이션 (`CMD`만 사용)

```dockerfile
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
# 기본 명령 실행
docker run --rm my-api:1.0

# 디버깅 시 셸로 손쉽게 덮어쓰기 가능
docker run --rm -it my-api:1.0 /bin/sh
```

#### 패턴 2: CLI 도구형 컨테이너 (`ENTRYPOINT` + `CMD` 조합)

```dockerfile
ENTRYPOINT ["curl"]
CMD ["--help"]
```

```bash
# 인자 없이 실행 -> curl --help
docker run --rm my-curl:1.0

# 인자를 넘겨 실행 -> curl -sI https://example.com
docker run --rm my-curl:1.0 -sI https://example.com
```

#### 패턴 3: 초기화 스크립트가 필요한 서버 (`ENTRYPOINT` 스크립트 + `CMD`)

```bash
#!/bin/sh
set -e
# 필요한 사전 점검/환경 설정 수행
echo "Starting app with args: $*"
# exec를 사용해야 앱 프로세스가 PID 1을 넘겨받음
exec "$@"
```

```dockerfile
COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/
ENTRYPOINT ["docker-entrypoint.sh"]
CMD ["node", "dist/server.js"]
```

여기서 `exec "$@"`는 핵심입니다. 셸을 `node` 프로세스로 교체해 주므로 6장에서 다룰 `SIGTERM` 시그널을 애플리케이션이 직접 받을 수 있습니다.

---

## 4.6 `.dockerignore`로 빌드 컨텍스트 최적화

`docker build`를 실행할 때 Docker는 빌드 컨텍스트의 파일을 BuildKit으로 전송합니다. `.dockerignore`가 없으면 `.git`, 로컬 `node_modules`, `.venv`, `.env`, 테스트 로그, 대용량 데이터 파일까지 전부 빌드 컨텍스트에 포함되어 다음 문제를 일으킵니다.

1. **빌드 속도 저하**: 수백 MB~수 GB의 불필요한 파일을 매번 스캔·전송합니다.
2. **캐시 무효화**: 소스 코드가 안 바뀌어도 로그나 `.git` 파일이 변해 `COPY . .` 레이어 캐시가 깨집니다.
3. **보안 사고**: `.env`나 AWS 키, SSH 키가 이미지 안에 그대로 복사될 위험이 있습니다.

프로젝트 루트에 작성하는 범용 `.dockerignore` 예시입니다.

```text
# 버전 관리 및 IDE
.git
.gitignore
.vscode
.idea

# 환경 변수 및 비밀 파일
.env
.env.*
*.pem
*.key

# 언어별 의존성 및 빌드 산출물
node_modules
dist
build
__pycache__
*.py[cod]
.venv
target

# 테스트, 문서, 로그
coverage
tests
docs
*.md
*.log

# Docker 관련 파일
Dockerfile*
docker-compose*.yml
compose*.yaml
.dockerignore
```

> [!NOTE]
> `.dockerignore` 문법은 `.gitignore`와 비슷하지만 완전히 같지는 않습니다. 예를 들어 `README.md`만 예외로 포함하고 싶다면 `*.md` 아래에 `!README.md`를 추가하면 됩니다.

---

## 4.7 레이어 캐싱 전략과 실전 리팩터링

Docker(BuildKit)는 각 지시어의 입력이 이전 빌드와 동일하면 해당 명령을 다시 실행하지 않고 **캐시된 레이어를 재사용(`CACHED`)**합니다. 단, **어느 한 레이어의 캐시가 깨지면 그 아래의 모든 레이어 캐시도 함께 무효화**됩니다.

따라서 핵심 원칙은 **변동 빈도가 낮은 작업을 위로, 변동 빈도가 높은 작업(소스 코드 복사)을 아래로 배치**하는 것입니다.

### 리팩터링 전: 비효율적인 Node.js Dockerfile

```dockerfile
# 나쁜 예: 소스 한 줄만 수정해도 npm ci를 매번 다시 실행함
FROM node:22-bookworm-slim
WORKDIR /app

COPY . .
RUN npm ci

EXPOSE 3000
CMD ["node", "server.js"]
```

### 리팩터링 후: 캐싱과 보안을 고려한 Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim

ENV NODE_ENV=production

WORKDIR /app

# 1. 변경 빈도가 낮은 의존성 명세만 먼저 복사
COPY package.json package-lock.json ./

# 2. BuildKit 캐시 마운트로 의존성 설치 (소스 코드 변경 시 캐시 히트)
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

# 3. 자주 바뀌는 애플리케이션 소스는 나중에 복사 (소유권 동시 지정)
COPY --chown=node:node src/ ./src/

# 4. 비루트 사용자로 전환
USER node

EXPOSE 3000
CMD ["node", "src/server.js"]
```

`src/app.js`를 수정한 뒤 두 번째 빌드를 실행하면 다음과 같이 의존성 설치 단계가 `CACHED`로 즉시 통과합니다.

```text
$ docker build -t my-node-app:1.0 .
[+] Building 1.2s (10/10) FINISHED
 => [internal] load build definition from Dockerfile                       0.0s
 => [internal] load .dockerignore                                          0.0s
 => [1/5] FROM docker.io/library/node:22-bookworm-slim                     0.0s
 => [internal] load build context                                          0.0s
 => CACHED [2/5] WORKDIR /app                                              0.0s
 => CACHED [3/5] COPY package.json package-lock.json ./                    0.0s
 => CACHED [4/5] RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev 0.0s
 => [5/5] COPY --chown=node:node src/ ./src/                               0.1s
 => exporting to image                                                     0.2s
```

### 빌드 후 이미지 구조 확인

```bash
# 레이어별 크기와 생성 명령 확인
docker history my-node-app:1.0

# 캐시를 완전히 무시하고 처음부터 다시 빌드 (문제 진단/보안 패치 반영 시)
docker build --no-cache -t my-node-app:1.0 .
```

---

## 4.8 흔한 실수와 모범 사례

| 흔한 실수 | 문제점 | 권장 해결책 |
| --- | --- | --- |
| `FROM node:latest` 사용 | 빌드 시점에 따라 버전이 달라짐 | `FROM node:22-bookworm-slim` 등 태그 고정 |
| `.dockerignore` 누락 | 느린 빌드, `.env`/`.git` 유출 위험 | 프로젝트 초기에 `.dockerignore` 작성 |
| `COPY . .` 후 의존성 설치 | 코드 수정 때마다 전체 재설치 | 의존성 파일 먼저 `COPY` → 설치 → 소스 `COPY` |
| `root` 사용자로 실행 | 컨테이너 탈출 시 호스트 피해 확대 | `USER node` 또는 전용 비루트 UID 생성 |
| `CMD node server.js` (Shell 형식) | 종료 시그널 전달 실패 가능 | `CMD ["node", "server.js"]` (Exec 형식) |
| `EXPOSE`가 포트를 연다고 착각 | 실제로 호스트와 포트 매핑되지 않음 | `EXPOSE`는 문서화용; 실행 시 `-p 8080:3000` 사용 |
| `ENV`/`ARG`에 비밀 키 저장 | 이미지에 평문 자격 증명 잔류 | `--mount=type=secret` 또는 런타임 주입 |

> [!TIP]
> 작성한 Dockerfile은 **hadolint** 같은 정적 분석 도구로 자동 검증하면 좋습니다.
> ```bash
> docker run --rm -i hadolint/hadolint < Dockerfile
> ```

---

## 요약

- Dockerfile은 `# syntax=docker/dockerfile:1` 프런트엔드 선언과 함께 **고정된 베이스 이미지 태그**(`FROM`)와 절대 경로 `WORKDIR`로 시작합니다.
- 파일 복사는 예측 가능성이 높은 `COPY`를 기본으로 사용하고, 소유권 변경이 필요하면 `COPY --chown=...`으로 레이어 중복을 피합니다.
- `ARG`는 빌드 시점 변수, `ENV`는 런타임까지 유지되는 환경 변수입니다. 민감한 정보는 둘 중 어디에도 하드코딩하지 않고 BuildKit 시크릿 마운트(`--mount=type=secret`)를 사용합니다.
- `CMD`와 `ENTRYPOINT`는 시그널 전달을 위해 **Exec 형식(JSON 배열)**으로 작성합니다.
- `.dockerignore`로 불필요한 파일과 비밀 파일을 제외하고, **의존성 설치 → 소스 코드 복사** 순서로 작성해 레이어 캐시 히트율을 극대화합니다.

---

## 연습문제

1. **캐시 무효화 실험**: 4.7절의 리팩터링 전/후 Dockerfile을 각각 빌드해 보세요. `src/server.js`에 주석 한 줄을 추가한 뒤 다시 빌드하고, `RUN npm ci` 단계에서 `CACHED` 여부가 어떻게 달라지는지 비교해 보세요.
2. **`.dockerignore` 작성**: 현재 사용 중인 프로젝트(Python, Node.js, Java 등)의 디렉터리 구조를 살펴보고 `.dockerignore` 파일을 작성한 뒤, 빌드 출력의 `transferring context` 크기가 얼마나 줄어드는지 확인해 보세요.
3. **`ARG`와 `ENV` 구분**: 빌드 시점에 `--build-arg APP_VERSION=2.1.0`을 넘겨 이미지 메타데이터(`LABEL`)와 환경 변수(`ENV`)로 기록하는 Dockerfile을 작성하고, `docker inspect` 명령으로 값이 제대로 반영되었는지 확인해 보세요.
4. **`ENTRYPOINT`와 `CMD` 조합**: 기본 실행 시 `--version`을 출력하지만 사용자가 인자를 넘기면 그대로 전달되는 `alpine` 기반 CLI 유틸리티 컨테이너(예: `jq` 또는 `curl` 래퍼)의 Dockerfile을 작성하고 동작을 검증해 보세요.

---

[◀ 이전: 3장. 이미지와 레이어](ch03-이미지와레이어.md) | [📖 목차](00-목차.md) | [다음: 5장. 멀티스테이지 빌드](ch05-멀티스테이지빌드.md)
