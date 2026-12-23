# 13장. Docker 빌드와 GHCR 배포

[◀ 이전: 12장. 언어별 CI 파이프라인 실전](ch12-언어별CI파이프라인실전.md) | [📖 목차](00-목차.md) | [다음: 14장. 클라우드 배포 전략 ▶](ch14-클라우드배포전략.md)

---

애플리케이션 코드를 테스트하고 빌드했다면, 이제 어디서나 동일하게 실행할 수 있는 **컨테이너 이미지**로 패키징할 차례입니다. GitHub Actions에서 단순히 `docker build`와 `docker push` 셸 명령만 호출해도 동작은 하지만, 매번 처음부터 레이어를 다시 빌드하거나 태그를 수동으로 관리하면 파이프라인이 느려지고 보안과 추적성도 떨어집니다.

이 장에서는 **멀티스테이지 Dockerfile 최적화**, **Docker Buildx와 GitHub Actions 캐시(`type=gha`)**, **`metadata-action` 기반 동적 태깅**, **GHCR(GitHub Container Registry) 배포**, **멀티 아키텍처(`amd64`/`arm64`) 빌드**, 그리고 **이미지 서명·SBOM 증명**까지 프로덕션 수준의 컨테이너 파이프라인을 단계별로 구축합니다.

---

## 13.1 컨테이너 빌드 파이프라인 전체 흐름

현대적인 GitHub Actions 컨테이너 배포 파이프라인은 아래 6단계로 구성됩니다.

```mermaid
flowchart LR
    A["Checkout\n(소스 코드)"] --> B["Buildx 설정\n(BuildKit 엔진)"]
    B --> C["Metadata 생성\n(태그·OCI 라벨)"]
    C --> D["GHCR 로그인\n(GITHUB_TOKEN)"]
    D --> E["Build & Push\n(GHA 캐시 + 증명)"]
    E --> F["서명/검증\n(Cosign / Digest)"]
```

| 액션 | 역할 | 핵심 포인트 |
| :--- | :--- | :--- |
| `docker/setup-qemu-action@v3` | ARM/x86 에뮬레이션 | 멀티 아키텍처 빌드 시에만 필요 |
| `docker/setup-buildx-action@v3` | BuildKit 빌더 인스턴스 생성 | `type=gha` 캐시, 멀티 플랫폼, SBOM 활성화 |
| `docker/login-action@v3` | 레지스트리 인증 | GHCR은 `secrets.GITHUB_TOKEN`으로 별도 시크릿 불필요 |
| `docker/metadata-action@v5` | Git ref/SHA/태그 → 이미지 태그·라벨 변환 | 수동 셸 문자열 조합 제거 |
| `docker/build-push-action@v6` | 빌드·캐시·푸시·증명 통합 실행 | PR에서는 `push: false`로 빌드 검증만 수행 |

---

## 13.2 멀티스테이지 Dockerfile과 빌드 컨텍스트 최적화

아무리 좋은 Buildx 캐시를 써도 Dockerfile 구조가 나쁘면 캐시 히트율이 떨어지고 이미지가 커집니다. 아래는 Node.js/TypeScript 서비스를 위한 프로덕션용 멀티스테이지 `Dockerfile` 예제입니다.

```dockerfile
# syntax=docker/dockerfile:1.7

# 1단계: 의존성 설치 전용
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci

# 2단계: 빌드
FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY package.json tsconfig.json ./
COPY src ./src
RUN npm run build && npm prune --omit=dev

# 3단계: 최소 실행 이미지 (비루트 사용자)
FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=builder --chown=appuser:appgroup /app/package.json ./
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist

USER appuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s \
  CMD wget -qO- http://127.0.0.1:3000/health || exit 1

CMD ["node", "dist/server.js"]
```

함께 `.dockerignore` 파일을 작성해 불필요한 파일이 빌드 컨텍스트로 전송되거나 캐시를 무효화하지 않도록 막아야 합니다.

```text
.git
.github
node_modules
dist
coverage
*.md
.env*
Dockerfile*
```

> [!TIP]
> `RUN --mount=type=cache,target=/root/.npm` 구문을 사용하면 BuildKit이 패키지 매니저 캐시를 레이어에 포함하지 않으면서 빌드 간에 재사용합니다. GitHub Actions에서는 `type=gha` 캐시와 함께 사용할 때 가장 큰 효과를 발휘합니다.

---

## 13.3 GHCR 인증, 메타데이터 태깅, GHA 캐시 실전 워크플로

GHCR(`ghcr.io`)은 GitHub 저장소와 직접 연동되는 컨테이너 레지스트리입니다. 같은 저장소에서 워크플로를 실행할 때는 **별도의 PAT(Personal Access Token)를 발급할 필요 없이** 기본 `GITHUB_TOKEN`과 `permissions: packages: write`만으로 푸시할 수 있습니다.

> [!IMPORTANT]
> GHCR 이미지 이름은 **반드시 소문자**여야 합니다. 저장소 소유자나 이름에 대문자(예: `MyOrg/MyApp`)가 포함되어 있으면 `docker/metadata-action@v5`는 자동으로 소문자로 정규화하지만, 직접 문자열을 조합할 때는 반드시 소문자로 변환해야 `invalid reference format` 오류를 피할 수 있습니다.

```yaml
name: Build and Push Container

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:
    branches: [main]

permissions:
  contents: read
  packages: write
  id-token: write

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  docker:
    name: Build & Push to GHCR
    runs-on: ubuntu-latest
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        if: github.event_name != 'pull_request'
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push Docker image
        id: build
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          provenance: mode=max
          sbom: true
```

### `type=gha` 캐시 옵션 이해하기

- `mode=min` (기본값): 최종 스테이지에 포함된 레이어만 캐시에 저장합니다. 멀티스테이지 Dockerfile에서는 `deps`나 `builder` 스테이지가 캐시되지 않을 수 있습니다.
- `mode=max`: **모든 중간 스테이지의 레이어**를 캐시에 저장합니다. 멀티스테이지 빌드에서는 거의 항상 `mode=max`가 유리합니다.
- **스코프(scope) 분리**: 한 저장소에서 여러 이미지(예: `api`, `worker`, `web`)를 빌드할 때는 캐시가 서로 덮어쓰이지 않도록 `scope`를 반드시 지정하세요.

```yaml
cache-from: type=gha,scope=api
cache-to: type=gha,mode=max,scope=api
```

### `metadata-action`이 생성하는 태그 예시

`v1.4.2` 태그를 푸시했을 때 `steps.meta.outputs.tags`에는 다음과 같은 태그 목록이 생성됩니다.

```text
ghcr.io/example-org/order-api:1.4.2
ghcr.io/example-org/order-api:1.4
ghcr.io/example-org/order-api:sha-9f3c2a1
```

---

## 13.4 멀티 아키텍처 이미지 빌드 (`amd64` + `arm64`)

AWS Graviton, Apple Silicon 로컬 개발 환경, Raspberry Pi 등 ARM64 환경이 늘면서 `linux/amd64`와 `linux/arm64`를 동시에 지원하는 매니페스트 리스트(multi-arch image)가 점점 필수가 되고 있습니다.

방법은 크게 두 가지입니다.

| 방식 | 장점 | 단점 | 권장 상황 |
| :--- | :--- | :--- | :--- |
| QEMU 에뮬레이션 (`setup-qemu-action`) | 설정이 매우 단순, 단일 Job | `arm64` 컴파일 속도가 5~10배 느릴 수 있음 | Go 정적 빌드, 가벼운 Node/Python 이미지 |
| 네이티브 러너 매트릭스 (`ubuntu-latest` + `ubuntu-24.04-arm`) | 네이티브 속도로 병렬 빌드 | 매니페스트 병합(merge) Job이 추가로 필요 | Rust/C++/Java 등 무거운 컴파일 이미지 |

### 방법 A: QEMU 기반 단일 Job 멀티 아키텍처 빌드

```yaml
- name: Set up QEMU
  uses: docker/setup-qemu-action@v3

- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Build and push multi-arch image
  uses: docker/build-push-action@v6
  with:
    context: .
    platforms: linux/amd64,linux/arm64
    push: ${{ github.event_name != 'pull_request' }}
    tags: ${{ steps.meta.outputs.tags }}
    labels: ${{ steps.meta.outputs.labels }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

### 방법 B: 네이티브 러너 + `imagetools create` 패턴 (고속)

무거운 빌드는 아키텍처별 네이티브 러너에서 다이제스트(`by-digest`)로 푸시한 뒤, 마지막 Job에서 `docker buildx imagetools create`로 하나의 매니페스트 리스트 태그로 합칩니다.

```yaml
jobs:
  build:
    runs-on: ${{ matrix.runner }}
    strategy:
      matrix:
        include:
          - platform: linux/amd64
            runner: ubuntu-latest
          - platform: linux/arm64
            runner: ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push by digest
        id: build
        uses: docker/build-push-action@v6
        with:
          context: .
          platforms: ${{ matrix.platform }}
          push: true
          outputs: type=image,name=ghcr.io/${{ github.repository }},push-by-digest=true,name-canonical=true,push=true
          cache-from: type=gha,scope=${{ matrix.platform }}
          cache-to: type=gha,mode=max,scope=${{ matrix.platform }}
      - name: Export digest
        run: |
          mkdir -p /tmp/digests
          digest="${{ steps.build.outputs.digest }}"
          touch "/tmp/digests/${digest#sha256:}"
      - uses: actions/upload-artifact@v4
        with:
          name: digests-${{ strategy.job-index }}
          path: /tmp/digests/*

  merge:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          path: /tmp/digests
          merge-multiple: true
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Create and push manifest list
        working-directory: /tmp/digests
        run: |
          IMAGE="ghcr.io/${{ github.repository }}"
          IMAGE="${IMAGE,,}"
          docker buildx imagetools create -t "${IMAGE}:latest" \
            $(printf "${IMAGE}@sha256:%s " *)
```

---

## 13.5 공급망 보안: Provenance, SBOM, Cosign 키리스 서명

앞선 워크플로에서 지정한 `provenance: mode=max`와 `sbom: true`는 빌드 시 SLSA 출처 증명(attestation)과 SPDX SBOM을 이미지 매니페스트에 자동으로 첨부합니다. 여기에 **Sigstore Cosign 키리스(Keyless) 서명**을 추가하면 별도의 개인 키를 시크릿에 보관하지 않고도 GitHub OIDC 토큰으로 이미지의 무결성을 증명할 수 있습니다.

```yaml
      - name: Install Cosign
        if: github.event_name != 'pull_request'
        uses: sigstore/cosign-installer@v3

      - name: Sign container image with Cosign (keyless)
        if: github.event_name != 'pull_request'
        env:
          DIGEST: ${{ steps.build.outputs.digest }}
          TAGS: ${{ steps.meta.outputs.tags }}
        run: |
          IMAGE="${TAGS%%$'\n'*}"
          IMAGE_REPO="${IMAGE%:*}"
          cosign sign --yes "${IMAGE_REPO}@${DIGEST}"
```

> [!NOTE]
> 태그가 아니라 **불변 다이제스트(`@sha256:...`)**에 서명하는 것이 핵심 원칙입니다. 태그는 나중에 덮어쓸 수 있지만 다이제스트는 이미지 내용을 수학적으로 고정합니다.

로컬이나 운영 클러스터에서는 아래 명령으로 서명을 검증할 수 있습니다.

```bash
cosign verify ghcr.io/example-org/order-api:1.4.2 \
  --certificate-identity-regexp="https://github.com/example-org/order-api/.github/workflows/.*" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com"
```

---

## 13.6 흔한 오류와 트러블슈팅

| 오류 메시지 / 증상 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `denied: permission_denied: write_package` | Job 또는 워크플로에 `packages: write` 권한 누락 | `permissions: packages: write` 추가 및 저장소 Package 설정에서 Actions 쓰기 권한 확인 |
| `invalid reference format: repository name must be lowercase` | 저장소/조직명에 대문자 포함 | `metadata-action` 사용 또는 `${IMAGE,,}`로 소문자 변환 |
| 매 빌드마다 모든 레이어 캐시 미스 | `mode=min` 사용, 또는 `COPY . .`를 의존성 설치보다 앞에 배치 | `mode=max`로 변경하고 `package.json`/락파일을 먼저 `COPY` |
| `docker buildx` 실행 후 컨테이너 테스트 실패 | `push: false`일 때 기본 출력이 로컬 Docker 데몬에 로드되지 않음 | 테스트가 필요하면 `load: true`(단일 플랫폼만 가능) 추가 |
| 여러 이미지 빌드 시 캐시 적중률이 들쑥날쑥 | 동일 `scope` 공유로 캐시 덮어쓰기 | 이미지마다 `scope=<service-name>` 지정 |

---

## 요약

- 멀티스테이지 Dockerfile과 `.dockerignore`로 최종 이미지를 최소화하고 비루트 사용자(`USER`)로 실행해야 합니다.
- `docker/setup-buildx-action@v3` + `docker/build-push-action@v6`에 `cache-from: type=gha`, `cache-to: type=gha,mode=max`를 지정하면 빌드 시간을 크게 줄일 수 있으며, 멀티 이미지 저장소에서는 `scope`를 반드시 분리합니다.
- `docker/metadata-action@v5`로 브랜치, PR, SemVer, SHA 태그와 OCI 라벨을 자동 생성합니다.
- GHCR은 `GITHUB_TOKEN` + `packages: write` 권한만으로 안전하게 푸시할 수 있습니다.
- `provenance: mode=max`, `sbom: true`, Cosign 키리스 서명을 결합하면 공급망 보안이 크게 강화됩니다.

---

## 연습문제

1. **멀티 서비스 캐시 분리**: 하나의 저장소에 `Dockerfile.api`와 `Dockerfile.worker`가 있을 때, 매트릭스 전략을 사용해 두 이미지를 병렬 빌드·푸시하되 `scope`가 서로 충돌하지 않도록 워크플로를 작성해 보세요.
2. **PR 이미지 스모크 테스트**: PR 이벤트에서는 GHCR에 푸시하지 않고(`push: false`, `load: true`) 이미지를 로컬 Docker 데몬에 로드한 뒤, 컨테이너를 띄워 `curl -f http://localhost:3000/health`로 헬스체크를 검증하는 스텝을 추가해 보세요.
3. **고정 다이제스트 배포 출력**: 빌드 Job의 `outputs`로 `image-ref`(예: `ghcr.io/org/app@sha256:...`)를 내보내고, 다음 `deploy` Job이 태그 대신 다이제스트를 사용해 배포하도록 연결해 보세요.
4. **패키지 버전 정리 전략**: `sha-*` 태그가 쌓여 GHCR 저장 공간이 늘어나지 않도록 오래된 태그 또는 미연결(untagged) 이미지를 정리하는 정책을 조사하고 스케줄(`cron`) 워크플로를 구상해 보세요.

---

[◀ 이전: 12장. 언어별 CI 파이프라인 실전](ch12-언어별CI파이프라인실전.md) | [📖 목차](00-목차.md) | [다음: 14장. 클라우드 배포 전략 ▶](ch14-클라우드배포전략.md)
