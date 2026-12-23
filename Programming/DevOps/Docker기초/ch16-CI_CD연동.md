# 16장. CI/CD 연동

[◀ 이전: 15장. BuildKit과 멀티플랫폼](ch15-BuildKit과멀티플랫폼.md) | [📖 목차](00-목차.md) | [다음: 17장. 언어별 최적화 패턴 ▶](ch17-언어별최적화패턴.md)

개발자의 로컬 PC에서 `docker build`와 `docker push`를 실행하는 방식은 개인 프로젝트에서는 편할지 몰라도 팀 협업과 운영 환경에서는 위험하다. 로컬 캐시 상태, OS 아키텍처, 환경 변수, 수동 태깅 실수 때문에 "내 컴퓨터에서는 되는데 서버에서 안 된다"는 문제가 반복된다. 이 문제를 해결하려면 **CI/CD(Continuous Integration / Continuous Delivery)** 파이프라인에 컨테이너 빌드, 보안 스캔, 레지스트리 푸시, 배포 과정을 자동화해야 한다.

이 장에서는 가장 널리 쓰이는 **GitHub Actions**를 기준으로 `docker/build-push-action`, **GHCR(GitHub Container Registry)**, **BuildKit 캐시 전략**, **Trivy 취약점 스캔**, 그리고 안전한 태그·배포 흐름을 처음부터 끝까지 구현한다.

---

## 16.1 컨테이너 CI/CD 파이프라인 아키텍처

실무에서 사용하는 컨테이너 CI/CD 파이프라인은 단순한 "빌드 후 푸시"가 아니다. 코드 푸시와 Pull Request(PR) 단계에서는 검증과 보안 스캔까지만 수행하고, 기본 브랜치(`main`) 병합이나 릴리스 태그(`v1.2.3`) 생성 시에만 이미지를 레지스트리에 푸시하고 배포하는 구조가 기본이다.

```mermaid
flowchart LR
    A["Git Push / PR / Tag"] --> B["테스트 및 린트"]
    B --> C["Docker Buildx 빌드 (BuildKit)"]
    C --> D["GHA / Registry 캐시"]
    C --> E["Trivy 이미지 보안 스캔"]
    E --> F{"main 또는 태그?"}
    F -- "아니오 (PR)" --> G["스캔 결과만 리포트"]
    F -- "예" --> H["GHCR 푸시 (불변 태그 + digest)"]
    H --> I["스테이징 / 운영 배포"]
    I --> J["헬스체크 및 롤백 판단"]
```

이 흐름에서 중요한 설계 원칙은 다음과 같다.

1. **불변 태그(Immutable Tag)와 Digest 사용**: `latest`만 덮어쓰면 어느 시점의 코드가 배포되었는지 추적할 수 없고 롤백도 어렵다. `sha-<short>`나 시맨틱 버전(`v1.4.2`) 태그를 반드시 함께 부여한다.
2. **PR과 배포 파이프라인 분리**: PR에서는 `push: false`로 빌드 성공 여부와 취약점만 확인한다. 외부 포크 PR에 레지스트리 쓰기 권한(`packages: write`)이 노출되는 것을 막는다.
3. **최소 권한 원칙(Least Privilege)**: GitHub Actions 워크플로의 `permissions`를 명시적으로 제한한다.
4. **캐시 재사용으로 빌드 시간 단축**: 매번 베이스 이미지를 받고 의존성을 설치하면 파이프라인이 5~10분씩 걸린다. `type=gha` 또는 `type=registry` 캐시를 연결한다.

---

## 16.2 GHCR(GitHub Container Registry) 준비

GitHub 저장소를 사용한다면 별도 클라우드 계정이나 장기 액세스 키 없이도 **GHCR(`ghcr.io`)**을 바로 쓸 수 있다. 워크플로 안에서 자동 발급되는 `GITHUB_TOKEN`만으로 인증이 가능하다.

### GHCR 이미지 이름 규칙

GHCR의 이미지 이름은 항상 소문자여야 하며 다음 형식을 따른다.

```text
ghcr.io/<소유자_또는_조직>/<저장소_또는_서비스명>:<태그>
```

예: `ghcr.io/acme-team/order-api:v1.2.0`

> [!WARNING]
> GitHub 조직명이나 저장소명에 대문자가 포함되어 있으면 Docker 이미지 이름 규칙에 위배되어 빌드가 실패할 수 있다. `docker/metadata-action`을 사용하거나 셸에서 소문자로 변환해서 사용한다.

### 최소 권한 설정

워크플로 파일 상단 또는 잡(job) 단위에 `permissions` 블록을 선언한다.

```yaml
permissions:
  contents: read
  packages: write
  security-events: write  # Trivy SARIF 결과를 GitHub Security 탭에 업로드할 때 필요
```

---

## 16.3 `docker/build-push-action` 핵심 액션 조합

Docker 공식 GitHub Actions는 역할별로 분리되어 있어 조합해서 사용한다.

| 액션 | 역할 |
| --- | --- |
| `docker/setup-buildx-action` | BuildKit 기반 Buildx 빌더 인스턴스 생성(캐시·멀티플랫폼 지원) |
| `docker/login-action` | GHCR, Docker Hub, ECR 등 레지스트리 로그인 |
| `docker/metadata-action` | Git 브랜치·태그·커밋 SHA를 기반으로 이미지 태그와 OCI 레이블 자동 생성 |
| `docker/build-push-action` | 실제 이미지 빌드, 캐시 읽기/쓰기, 레지스트리 푸시 |

### `metadata-action` 태그 전략 예시

`docker/metadata-action`을 쓰면 복잡한 셸 스크립트 없이 표준화된 태그와 OCI 메타데이터 레이블(`org.opencontainers.image.*`)이 자동으로 만들어진다.

```yaml
- name: Docker 메타데이터 추출
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/${{ github.repository }}
    tags: |
      type=ref,event=branch
      type=ref,event=pr
      type=semver,pattern={{version}}
      type=semver,pattern={{major}}.{{minor}}
      type=sha,prefix=sha-
      type=raw,value=latest,enable={{is_default_branch}}
```

각 이벤트에 따라 생성되는 태그는 다음과 같다.

| Git 이벤트 | 생성되는 태그 예시 |
| --- | --- |
| `main` 브랜치 푸시 | `main`, `sha-a1b2c3d`, `latest` |
| PR #42 오픈/업데이트 | `pr-42`, `sha-e5f6g7h` |
| 태그 `v2.3.1` 푸시 | `2.3.1`, `2.3`, `sha-9i0j1k2` |

> [!TIP]
> 배포 스크립트나 Kubernetes 매니페스트에서는 `latest` 대신 `sha-a1b2c3d` 또는 `2.3.1`처럼 불변 태그나 `digest`를 참조하는 것이 안전하다.

---

## 16.4 실전 GitHub Actions 워크플로 작성

다음 `.github/workflows/container-ci.yml`은 빌드, 캐시, Trivy 보안 스캔, GHCR 푸시까지 모두 포함한 실무형 워크플로다.

```yaml
name: Container CI/CD

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      security-events: write

    outputs:
      image_digest: ${{ steps.build-push.outputs.digest }}
      image_tags: ${{ steps.meta.outputs.tags }}

    steps:
      - name: 소스 코드 체크아웃
        uses: actions/checkout@v4

      - name: Buildx 설정 (BuildKit 활성화)
        uses: docker/setup-buildx-action@v3

      - name: GHCR 로그인
        if: github.event_name != 'pull_request'
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: 이미지 태그 및 레이블 생성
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

      - name: 스캔용 로컬 이미지 빌드 (푸시 전 검증)
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile
          load: true
          tags: local-scan:ci
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Trivy 취약점 스캔 실행
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: local-scan:ci
          format: table
          exit-code: "1"
          ignore-unfixed: true
          vuln-type: os,library
          severity: CRITICAL,HIGH

      - name: Trivy SARIF 결과 생성 (실패 시에도 업로드)
        if: always()
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: local-scan:ci
          format: sarif
          output: trivy-results.sarif
          ignore-unfixed: true
          severity: CRITICAL,HIGH

      - name: GitHub Security 탭에 스캔 결과 업로드
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif-file: trivy-results.sarif

      - name: GHCR에 최종 이미지 푸시
        id: build-push
        if: github.event_name != 'pull_request'
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          provenance: true
          sbom: true
```

### 핵심 옵션 해설

- **`load: true` vs `push: true`**: Trivy로 먼저 스캔하려면 로컬 Docker 데몬에 이미지가 있어야 하므로 1차 단계에서 `load: true`로 올린다. 스캔을 통과하면 2차 단계에서 같은 BuildKit 캐시를 재사용해 즉시 `push: true`로 올린다.
- **`ignore-unfixed: true`**: 업스트림 패키지 저장소에 아직 보안 패치가 나오지 않은 취약점 때문에 배포가 무한정 막히는 현상을 줄여 준다.
- **`provenance: true`, `sbom: true`**: BuildKit이 빌드 출처 증명(SLSA Provenance)과 소프트웨어 자재 명세서(SBOM)를 이미지와 함께 레지스트리에 첨부해 공급망 보안을 강화한다.

> [!NOTE]
> 멀티플랫폼(`linux/amd64,linux/arm64`) 빌드는 `load: true`로 로컬 Docker 데몬에 바로 올릴 수 없다. 멀티플랫폼 이미지를 스캔하려면 임시 태그(`:scan-tmp`)로 레지스트리에 먼저 푸시한 뒤 스캔하거나, 플랫폼별 단일 빌드를 각각 스캔하고 마지막에 매니페스트를 합쳐야 한다.

---

## 16.5 BuildKit 캐시 전략 비교

CI 러너는 작업이 끝날 때마다 폐기되는 일회성 VM이므로 로컬 레이어 캐시가 사라진다. 따라서 외부 캐시 백엔드를 반드시 연결해야 한다.

| 캐시 방식 | 설정 예시 | 장점 | 주의할 점 |
| --- | --- | --- | --- |
| **GitHub Actions Cache** | `type=gha,mode=max` | 별도 저장소 불필요, 설정이 가장 간단 | 저장소당 총 10GB 용량 제한, 7일 미사용 시 만료 |
| **Registry Cache** | `type=registry,ref=ghcr.io/org/app:buildcache,mode=max` | GHCR/ECR과 같은 레지스트리에 저장, 용량 관리 유리 | 네트워크 전송 비용 발생, 별도 캐시 태그 필요 |
| **Inline Cache** | `type=inline` | 별도 태그 없이 이미지 자체에 메타데이터 포함 | 멀티스테이지 빌드에서는 중간 스테이지 캐시 불가 |

`mode=max`와 기본값(`mode=min`)의 차이도 알아 두자.

- `mode=min` (기본값): 최종 스테이지 레이어만 캐시한다. 멀티스테이지 빌드에서 컴파일 단계가 매번 다시 실행된다.
- `mode=max`: 모든 중간 스테이지 레이어까지 캐시한다. 빌드 속도가 크게 빨라지지만 캐시 용량이 더 커진다.

### PR 캐시 오염 방지 패턴

PR 브랜치가 캐시를 덮어쓰지 않도록 `main` 브랜치에서만 캐시에 기록하는 **scope** 전략이 깔끔하다.

```yaml
cache-from: type=gha
cache-to: ${{ github.ref == 'refs/heads/main' && 'type=gha,mode=max' || '' }}
```

### 로컬에서 캐시 동작 확인하기

CI 설정을 올리기 전에 로컬에서 `docker buildx build`로 빌드 시크릿과 캐시 내보내기를 테스트할 수 있다.

```bash
# 빌드 시크릿 전달 예시 (이미지에 남기지 않음)
docker buildx build \
  --secret id=npm_token,env=NPM_TOKEN \
  --cache-from type=local,src=/tmp/.buildx-cache \
  --cache-to type=local,dest=/tmp/.buildx-cache-new,mode=max \
  -t ghcr.io/acme-team/web-app:local \
  .
```

---

## 16.6 Trivy 로컬 스캔 및 예외 관리

CI에서 Trivy가 실패했을 때 원인을 빠르게 파악하려면 개발자 로컬에서도 동일한 명령어로 스캔해야 한다.

```bash
# 로컬 이미지 스캔 (CRITICAL, HIGH만 출력)
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:0.58.1 image \
  --severity CRITICAL,HIGH \
  --ignore-unfixed \
  ghcr.io/acme-team/order-api:local
```

예상 출력:

```text
ghcr.io/acme-team/order-api:local (alpine 3.20.3)

Total: 1 (HIGH: 1, CRITICAL: 0)

┌──────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────┐
│ Library  │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │              Title               │
├──────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────┤
│ openssl  │ CVE-2024-XXXX  │ HIGH     │ fixed  │ 3.3.1-r0          │ 3.3.2-r0      │ Example TLS buffer issue         │
└──────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────┘
```

### `.trivyignore`로 한시적 예외 관리

업무상 당장 업그레이드할 수 없고 실제 코드에서 해당 취약점을 호출하지 않는다면 `.trivyignore` 파일에 만료일과 사유를 함께 기록한다.

```text
# 만료일 지정(exp:)으로 방치되는 예외 방지
CVE-2024-XXXX exp:2027-03-31 # 내부망 전용, 외부 TLS 입력 경로 없음 (티켓: SEC-142)
```

---

## 16.7 배포 흐름 설계 (Docker Compose / SSH 기반 예시)

이미지 빌드가 끝나고 GHCR에 푸시되면 배포 잡(job)이 이를 받아 서버에 반영한다.

```yaml
  deploy:
    needs: build-and-scan
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    environment: production
    permissions:
      contents: read
      packages: read

    steps:
      - name: SSH로 운영 서버 배포
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            set -euo pipefail
            echo "${{ secrets.GHCR_READ_TOKEN }}" | docker login ghcr.io -u "${{ secrets.GHCR_USER }}" --password-stdin
            cd /srv/app
            export IMAGE_TAG="sha-${{ github.sha }}"
            docker compose pull api
            docker compose up -d --remove-orphans api
            docker image prune -f --filter "until=168h"
```

> [!IMPORTANT]
> `GITHUB_TOKEN`은 워크플로가 끝나는 즉시 만료되므로 SSH로 접속한 운영 서버가 나중에 재시작하거나 이미지를 다시 내려받을 때는 읽기 전용(`read:packages`) Fine-grained PAT 또는 Deploy Token을 사용하는 것이 안전하다.

### 배포 검증 체크리스트

1. `environment: production`을 설정해 GitHub Environments의 승인 절차와 시크릿 격리를 활용한다.
2. `docker compose up -d` 이후 곧바로 성공 처리하지 말고, `curl -sf http://localhost:8080/healthz` 같은 스모크 테스트로 실제 응답을 확인한다.
3. 롤백 시 이전 `IMAGE_TAG`(`sha-<이전커밋>`)만 바꿔 `docker compose up -d`를 다시 실행하면 즉시 복구된다.

---

## 16.8 자주 겪는 실수와 주의점

- **시크릿을 `ARG`나 `ENV`로 전달**: `ARG NPM_TOKEN=...`은 이미지 히스토리(`docker history`)에 평문으로 남는다. 반드시 `--secret`과 `RUN --mount=type=secret,...`을 사용한다.
- **모든 PR에서 `latest` 푸시**: 검증되지 않은 PR 코드가 운영 이미지를 덮어쓴다. `if: github.event_name != 'pull_request'` 조건을 빠뜨리지 않는다.
- **캐시 미스로 인한 비용 증가**: `Dockerfile` 상단에 자주 바뀌는 `COPY . .`를 두면 뒤쪽의 패키지 설치 레이어 캐시가 매번 깨진다. 의존성 파일(`package-lock.json`, `go.sum`, `requirements.txt` 등)을 먼저 복사한다.
- **`trivy-action` 버전 미고정**: `@master`나 `@latest`를 쓰면 스캐너 옵션 변경 때문에 어느 날 갑자기 CI가 깨질 수 있다. 태그 버전 또는 커밋 SHA로 고정한다.

---

## 요약

- 컨테이너 CI/CD는 **테스트 → BuildKit 빌드(캐시) → Trivy 스캔 → 불변 태그로 GHCR 푸시 → 배포·헬스체크** 순서로 설계한다.
- `docker/setup-buildx-action`, `login-action`, `metadata-action`, `build-push-action` 조합이 GitHub Actions의 표준 패턴이다.
- `type=gha,mode=max` 또는 `type=registry` 캐시를 연결하면 멀티스테이지 빌드 시간이 크게 단축된다.
- PR 단계에서는 `push: false`로 검증과 스캔만 수행하고, 최소 권한(`permissions`)과 시크릿 마운트(`--secret`)를 지킨다.
- 배포에는 `latest` 대신 `sha-<커밋>`이나 시맨틱 버전 같은 불변 태그와 Digest를 사용한다.

---

## 연습문제

1. 자신의 샘플 프로젝트에 `.github/workflows/container-ci.yml`을 추가하고, `main` 브랜치 푸시 시 `ghcr.io/<소유자>/<저장소>:sha-<커밋>` 태그가 푸시되도록 구성해 보자.
2. 워크플로에 `cache-from: type=gha`와 `cache-to: type=gha,mode=max`를 적용하기 전과 후의 두 번째 빌드 시간을 비교해 보자.
3. `Dockerfile`에 의도적으로 오래된 베이스 이미지(예: 구버전 `alpine`)를 지정한 뒤 Trivy 스캔이 CI를 실패시키는지 확인하고, 최신 패치 버전으로 올려 통과시켜 보자.
4. `workflow_dispatch` 트리거를 추가해 이전 `sha-` 태그를 입력받아 수동 롤백하는 간단한 배포 잡을 설계해 보자.

[◀ 이전: 15장. BuildKit과 멀티플랫폼](ch15-BuildKit과멀티플랫폼.md) | [📖 목차](00-목차.md) | [다음: 17장. 언어별 최적화 패턴 ▶](ch17-언어별최적화패턴.md)
