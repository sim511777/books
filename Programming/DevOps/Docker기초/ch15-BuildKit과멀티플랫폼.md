# 15장. BuildKit과 멀티 플랫폼

[◀ 이전: 14장. 로깅과 디버깅](ch14-로깅과디버깅.md) | [📖 목차](00-목차.md) | [다음: 16장. CI/CD 연동 ▶](ch16-CI_CD연동.md)

기존 레거시 Docker 빌더는 `Dockerfile`의 명령어를 위에서 아래로 하나씩 직렬 실행했기 때문에 빌드 속도가 느리고, 패키지 캐시를 효율적으로 유지하기 어려우며, 비밀키를 안전하게 넘길 방법이 마땅치 않았습니다.

이 장에서는 최신 Docker의 기본 빌드 엔진인 **BuildKit**의 핵심 기능(`--mount=type=cache`, `--mount=type=secret`, 병렬 빌드)과 **`docker buildx`**를 사용해 **`linux/amd64` + `linux/arm64` 멀티 플랫폼(멀티 아키텍처) 이미지**를 한 번에 빌드·배포하는 방법을 다룹니다.

---

## 1. BuildKit 아키텍처와 주요 장점

**BuildKit**은 Docker Engine 23.0 이상부터 기본 빌더로 활성화되어 있습니다. `Dockerfile`을 의존성 그래프(LLB, Low-Level Builder)로 변환해 실행하므로 다음과 같은 큰 이점을 제공합니다.

```mermaid
flowchart TD
    DF["Dockerfile (# syntax=docker/dockerfile:1)"] --> BK["BuildKit (LLB 의존성 그래프)"]
    BK --> P1["병렬 스테이지 실행<br/>(독립 스테이지 동시 빌드)"]
    BK --> P2["불필요 스테이지 스킵<br/>(--target 미참조 단계 생략)"]
    BK --> P3["고급 마운트<br/>(cache / secret / ssh / bind)"]
    BK --> P4["멀티 플랫폼 빌드<br/>(amd64 + arm64 Manifest List)"]
```

| 기능 | 레거시 빌더 | BuildKit |
| --- | --- | --- |
| 스테이지 실행 | 순차(직렬) 실행 | 의존성 기반 **병렬 실행** |
| 캐시 마운트 | 미지원 (이미지 레이어 비대화 유발) | `--mount=type=cache` 지원 |
| 빌드 시크릿 | `ARG`/`ENV` (레이어 유출 위험) | `--mount=type=secret` (이미지 미포함) |
| 멀티 플랫폼 | 별도 이미지/매니페스트 수동 조립 | `docker buildx build --platform` 통합 지원 |
| 출력 형식 | Docker 데몬 로드 전용 | 로컬 디렉터리, tar, 레지스트리 직접 push |

최신 Dockerfile 기능을 항상 쓰려면 파일 첫 줄에 프론트엔드 문법 선언을 넣습니다.

```dockerfile
# syntax=docker/dockerfile:1
```

BuildKit/Buildx 버전 확인 명령어입니다.

```bash
docker buildx version
```

```text
github.com/docker/buildx v0.20.x ...
```

---

## 2. 캐시 마운트 (`--mount=type=cache`)로 빌드 가속하기

의존성 설치 도구(`pip`, `npm`, `go`, `cargo`, `apt`, `maven`)는 다운로드한 캐시를 재사용하면 빌드 시간이 극적으로 줄어듭니다. 기존에는 캐시가 이미지 레이어에 남아 용량이 커지거나 `rm -rf`로 매번 지워야 했습니다.

`--mount=type=cache`를 사용하면 **빌드 중에만 호스트의 영구 캐시 디렉터리를 마운트**하고, 최종 이미지 레이어에는 캐시 파일을 전혀 남기지 않습니다.

### 2.1 언어별 캐시 마운트 예시

**Python (pip)**

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

COPY . .
CMD ["python", "app.py"]
```

> [!TIP]
> `--mount=type=cache`를 쓸 때는 `pip install --no-cache-dir`를 **제거**해야 합니다. `--no-cache-dir`는 캐시 사용 자체를 꺼 버리므로 마운트 효과가 사라집니다.

**Node.js (npm)**

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-slim AS deps
WORKDIR /app

COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
```

**Debian/Ubuntu (`apt`)**

`apt`는 기본 설정에서 패키지 설치 후 캐시를 자동 삭제하므로 `sharing=locked`와 함께 `/var/cache/apt`, `/var/lib/apt`를 마운트하고 자동 삭제 설정을 끕니다.

```dockerfile
# syntax=docker/dockerfile:1
FROM debian:bookworm-slim
RUN rm -f /etc/apt/apt.conf.d/docker-clean; \
    echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends curl ca-certificates
```

**Go (모듈 및 빌드 캐시)**

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.23-alpine AS builder
WORKDIR /src

COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -o /out/server ./cmd/server
```

`requirements.txt`가 1줄만 바뀌어 캐시가 깨져도, 나머지 수십 개의 패키지는 이미 마운트된 캐시에서 즉시 꺼내 쓰므로 빌드 시간이 수십 초에서 몇 초로 단축됩니다.

---

## 3. 시크릿 마운트 (`--mount=type=secret`)로 안전한 빌드

비공개 PyPI/npm 레지스트리 토큰이나 API 키가 **빌드 타임**에만 필요한 경우가 있습니다. `ARG`나 `ENV`로 넘기면 `docker history`나 레이어 덤프에서 평문으로 노출됩니다.

`--mount=type=secret`은 빌드 시 해당 `RUN` 명령 실행 중에만 시크릿을 `/run/secrets/<id>`(tmpfs)에 읽기 전용으로 마운트하고, **이미지 레이어와 빌드 캐시에는 흔적을 남기지 않습니다**.

### 3.1 Dockerfile 작성

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN --mount=type=secret,id=pip_token \
    PIP_EXTRA_INDEX_URL="https://__token__:$(cat /run/secrets/pip_token)@private.pypi.example/simple" \
    pip install -r requirements.txt
```

### 3.2 빌드 시 시크릿 주입

파일 기반 또는 환경변수 기반으로 시크릿을 전달할 수 있습니다.

```bash
# 방법 1: 로컬 파일에서 전달
docker buildx build \
  --secret id=pip_token,src=./pip_token.txt \
  -t my-app:secure \
  --load .

# 방법 2: 환경변수에서 전달 (CI/CD에서 매우 편리)
export PIP_TOKEN="pypi-example-token-value"
docker buildx build \
  --secret id=pip_token,env=PIP_TOKEN \
  -t my-app:secure \
  --load .
```

> [!IMPORTANT]
> **시크릿을 파일로 복사하지 마세요**: `RUN --mount=type=secret,id=key cp /run/secrets/key /app/key`처럼 복사해 버리면 최종 이미지 레이어에 시크릿이 그대로 저장됩니다. 반드시 해당 `RUN` 명령 안에서만 소비하고 끝내야 합니다.

---

## 4. `docker buildx`와 멀티 플랫폼 이미지

개발자는 **Apple Silicon(M1~M4, `linux/arm64`)** 맥북을 사용하고, 운영 서버는 **x86_64(`linux/amd64`)**이거나 반대로 **AWS Graviton(`linux/arm64`)**인 환경이 이제는 일상이 되었습니다.

멀티 플랫폼 이미지를 빌드해 레지스트리에 푸시하면, 같은 이미지 태그(`ghcr.io/myorg/app:1.0.0`) 뒤에 **매니페스트 리스트(Image Index)**가 생성되어 각 머신이 자신의 아키텍처에 맞는 이미지를 자동으로 받아갑니다.

```mermaid
flowchart TD
    TAG["ghcr.io/myorg/app:1.0.0<br/>(OCI Image Index / Manifest List)"]
    TAG --> AMD["linux/amd64 매니페스트"]
    TAG --> ARM["linux/arm64 매니페스트"]
    AMD --> S1["x86_64 서버 / Intel Mac"]
    ARM --> S2["Apple Silicon / AWS Graviton"]
```

### 4.1 `docker-container` 드라이버 빌더 생성

기본 `docker` 드라이버는 멀티 플랫폼 동시 빌드와 레지스트리 캐시 내보내기(`--cache-to`)에 제약이 있습니다. 전용 `docker-container` 빌더 인스턴스를 하나 만들어 사용하는 것이 표준입니다.

```bash
# 새 빌더 생성 및 기본값으로 설정
docker buildx create \
  --name multi-builder \
  --driver docker-container \
  --bootstrap \
  --use

# 지원하는 플랫폼 목록 확인
docker buildx ls
```

```text
NAME/NODE       DRIVER/ENDPOINT  STATUS   BUILDKIT  PLATFORMS
multi-builder*  docker-container running  v0.19.x   linux/amd64, linux/arm64, ...
```

### 4.2 멀티 플랫폼 빌드 및 푸시

`--platform`으로 대상 아키텍처를 쉼표로 나열하고 `--push`로 레지스트리에 직접 업로드합니다.

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t ghcr.io/myorg/my-api:1.0.0 \
  -t ghcr.io/myorg/my-api:latest \
  --push .
```

> [!WARNING]
> **`--load`와 멀티 플랫폼은 함께 사용할 수 없습니다**: 단일 로컬 Docker 이미지 스토어는 동일 태그에 여러 플랫폼을 동시에 담지 못하는 경우가 많습니다.
> - 로컬 테스트용(현재 머신 아키텍처 1개): `--load` 사용
> - 멀티 플랫폼 배포용: `--push`로 레지스트리에 직접 업로드

### 4.3 생성된 매니페스트 검증

```bash
docker buildx imagetools inspect ghcr.io/myorg/my-api:1.0.0
```

```text
Name:      ghcr.io/myorg/my-api:1.0.0
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:9f3c...
Manifests:
  Name:        ghcr.io/myorg/my-api:1.0.0@sha256:1a2b...
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    linux/amd64

  Name:        ghcr.io/myorg/my-api:1.0.0@sha256:3c4d...
  MediaType:   application/vnd.oci.image.manifest.v1+json
  Platform:    linux/arm64
```

### 4.4 크로스 컴파일로 속도 높이기 (`BUILDPLATFORM` / `TARGETARCH`)

QEMU 에뮬레이션만으로 다른 아키텍처를 빌드하면 컴파일 속도가 5~10배 느려질 수 있습니다. Go나 Rust, Node.js 프론트엔드 번들링처럼 크로스 컴파일을 지원하는 언어는 **`--platform=$BUILDPLATFORM`** 스테이지에서 네이티브 속도로 컴파일한 뒤 최종 실행 이미지만 타깃 아키텍처로 만듭니다.

```dockerfile
# syntax=docker/dockerfile:1
# 빌드 스테이지는 호스트 네이티브 아키텍처에서 고속 실행
FROM --platform=$BUILDPLATFORM golang:1.23-alpine AS builder
ARG TARGETOS
ARG TARGETARCH

WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download

COPY . .
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -o /out/server ./cmd/server

# 최종 실행 스테이지는 대상 아키텍처(linux/amd64 또는 linux/arm64) 이미지 사용
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/server /server
USER 65532:65532
ENTRYPOINT ["/server"]
```

---

## 5. 빌드 결과물/캐시 관리와 모범 사례

장기간 빌드하다 보면 BuildKit 캐시가 디스크를 꽤 차지할 수 있습니다. 다음 명령어로 확인하고 정리합니다.

```bash
# 빌드 캐시 용량 확인
docker buildx du

# 오래된 빌드 캐시 정리 (최근 7일 이전)
docker buildx prune --filter "until=168h"
```

또한 CI/CD 환경에서 빌드 캐시를 레지스트리에 저장·재사용하려면 `--cache-from` / `--cache-to`를 활용할 수 있습니다(자세한 GitHub Actions 연동은 16장에서 다룹니다).

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --cache-from type=registry,ref=ghcr.io/myorg/my-api:buildcache \
  --cache-to type=registry,ref=ghcr.io/myorg/my-api:buildcache,mode=max \
  -t ghcr.io/myorg/my-api:1.0.0 \
  --push .
```

### BuildKit 활용 체크리스트

- [ ] `Dockerfile` 최상단에 `# syntax=docker/dockerfile:1`을 명시했는가?
- [ ] 패키지 매니저 설치 명령에 `--mount=type=cache`를 적용했는가?
- [ ] 빌드 타임 토큰·인증 정보는 `ARG`/`ENV` 대신 `--mount=type=secret`으로 전달했는가?
- [ ] 팀 내 ARM/AMD 혼재 환경 또는 클라우드 비용 절감을 위해 `linux/amd64,linux/arm64` 빌드를 고려했는가?
- [ ] Go/Rust/프론트엔드 빌드 스테이지에 `FROM --platform=$BUILDPLATFORM` 크로스 컴파일 패턴을 적용했는가?

---

## 요약

- **BuildKit**은 의존성 그래프 기반의 병렬 빌드, 고급 마운트, 멀티 플랫폼을 지원하는 최신 Docker 기본 빌드 엔진입니다.
- `--mount=type=cache`는 최종 이미지 용량을 늘리지 않으면서 패키지 캐시를 재사용해 빌드 속도를 크게 높입니다.
- `--mount=type=secret`은 빌드 타임 인증 정보를 이미지 레이어와 캐시에 남기지 않고 안전하게 주입합니다.
- `docker buildx`와 `docker-container` 빌더를 사용하면 **`linux/amd64` + `linux/arm64` 멀티 플랫폼 이미지**를 단일 태그(OCI Image Index)로 손쉽게 빌드·푸시할 수 있습니다.

---

## 연습문제

1. **캐시 마운트 속도 비교**: `requirements.txt`가 있는 Python 프로젝트 `Dockerfile`에서 `--mount=type=cache,target=/root/.cache/pip` 적용 전후로 두 번째 빌드(소스 파일만 수정하지 않고 `requirements.txt`에 주석 1줄 추가) 시간을 `time docker buildx build ...`로 비교해 보세요.
2. **시크릿 마운트 보안 검증**: `--mount=type=secret,id=demo_secret`으로 비밀 문자열을 읽어 길이만 출력하는 `Dockerfile`을 빌드한 뒤, `docker history --no-trunc <이미지>` 결과에 실제 비밀 문자열이 전혀 포함되지 않음을 확인하세요.
3. **빌더 생성 및 멀티 아키텍처 테스트**: `multi-builder`(`docker-container` 드라이버)를 생성하고 `docker buildx ls`로 지원 플랫폼을 확인한 뒤, 본인 레지스트리(또는 로컬 레지스트리 `registry:2`)에 `linux/amd64,linux/arm64` 이미지를 푸시해 `docker buildx imagetools inspect` 결과를 확인해 보세요.
4. **크로스 컴파일 Dockerfile 작성**: 본문의 Go 크로스 컴파일 예시를 참고해, `TARGETOS`/`TARGETARCH` 빌드 인자를 출력만 하는 간단한 `Dockerfile`을 작성하고 `--platform linux/amd64,linux/arm64`로 빌드해 각 아키텍처가 올바르게 주입되는지 확인하세요.

[◀ 이전: 14장. 로깅과 디버깅](ch14-로깅과디버깅.md) | [📖 목차](00-목차.md) | [다음: 16장. CI/CD 연동 ▶](ch16-CI_CD연동.md)
