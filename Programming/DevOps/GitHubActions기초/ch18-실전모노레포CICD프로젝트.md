# 18장. 실전 모노레포 CI/CD 프로젝트

[◀ 이전: 17장. 성능 최적화와 비용 관리](ch17-성능최적화와비용관리.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

지금까지 배운 모든 기능(이벤트, Job 제어, 캐시, 매트릭스, 시크릿/OIDC, 재사용 가능한 워크플로, Docker/GHCR, 보안 스캔, 릴리스 자동화, 성능 최적화)을 하나의 **실전 모노레포(Monorepo) CI/CD 아키텍처**로 통합해 보겠습니다. 프런트엔드, 백엔드 API, 공유 패키지, 인프라 코드를 한 저장소에서 관리할 때 **변경된 서비스만 정확하게 빌드·테스트·배포하는 파이프라인**을 처음부터 끝까지 설계하고 구현합니다.

---

## 18.1 모노레포 구조와 설계 원칙

예제로 사용할 저장소 `acme-platform`의 디렉터리 구조는 다음과 같습니다.

```text
acme-platform/
├── .github/
│   └── workflows/
│       ├── ci.yml                     # PR / main 통합 오케스트레이터
│       ├── reusable-node-ci.yml       # Node.js / TS 재사용 CI 워크플로
│       ├── reusable-docker-build.yml  # Docker 빌드 및 GHCR 푸시 재사용 워크플로
│       └── cd-deploy.yml              # 환경별(staging/production) 배포 워크플로
├── apps/
│   ├── web/                           # Next.js 프런트엔드
│   └── api/                           # Node.js / Express 백엔드 API
├── packages/
│   └── shared/                        # web과 api가 공통으로 참조하는 타입·유틸
├── infra/
│   └── helm/                          # 배포 매니페스트
└── package.json
```

### 모노레포 CI/CD의 4가지 핵심 원칙

1. **변경 감지(Change Detection) 기반 선택 실행**: `apps/web/**`만 바꿨을 때 `apps/api`를 다시 빌드하거나 배포하지 않습니다.
2. **공유 의존성 전파(Dependency Fan-out)**: `packages/shared/**`가 수정되면 이를 참조하는 `apps/web`과 `apps/api`를 **모두** 테스트하고 빌드해야 합니다.
3. **재사용 가능한 워크플로로 중복 제거**: 서비스별 워크플로를 복사해 붙이지 않고, `workflow_call`로 표준화된 템플릿을 호출합니다.
4. **Build Once, Deploy Many**: 동일한 커밋 SHA 태그의 컨테이너 이미지를 한 번만 빌드·서명해 staging에서 검증한 뒤, 그 이미지를 그대로 production에 승격합니다.

```mermaid
flowchart TD
    A["PR / main Push"] --> B["detect-changes Job<br/>(dorny/paths-filter)"]
    B -->|web or shared 변경| C["ci-web<br/>(reusable-node-ci.yml)"]
    B -->|api or shared 변경| D["ci-api<br/>(reusable-node-ci.yml)"]
    B -->|shared 변경| E["ci-shared<br/>(reusable-node-ci.yml)"]
    C --> F["ci-summary Job<br/>(Required Status Check)"]
    D --> F
    E --> F
    F -->|main 병합 시| G["build-and-push (GHCR)"]
    G --> H["deploy-staging"]
    H --> I["deploy-production (Environment 승인)"]
```

---

## 18.2 재사용 가능한 CI 워크플로 작성 (`reusable-node-ci.yml`)

각 앱과 패키지가 공통으로 사용하는 린트·타입 체크·테스트 워크플로를 `workflow_call`로 추상화합니다. 최소 권한 원칙과 캐싱, 타임아웃을 모두 기본값으로 내장합니다.

```yaml
# .github/workflows/reusable-node-ci.yml
name: Reusable Node CI

on:
  workflow_call:
    inputs:
      working-directory:
        description: '실행할 앱 또는 패키지 경로'
        required: true
        type: string
      node-version:
        description: 'Node.js 버전'
        required: false
        type: string
        default: '22'
      run-build:
        description: '빌드 스텝 실행 여부'
        required: false
        type: boolean
        default: true

permissions:
  contents: read

jobs:
  test-and-build:
    name: CI (${{ inputs.working-directory }})
    runs-on: ubuntu-latest
    timeout-minutes: 10
    defaults:
      run:
        working-directory: ${{ inputs.working-directory }}
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js with npm cache
        uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: 'npm'
          cache-dependency-path: '**/package-lock.json'

      - name: Install dependencies
        run: npm ci
        working-directory: .

      - name: Lint
        run: npm run lint --if-present

      - name: Type check
        run: npm run typecheck --if-present

      - name: Unit tests
        run: npm test --if-present

      - name: Build
        if: ${{ inputs.run-build }}
        run: npm run build --if-present
```

---

## 18.3 재사용 가능한 Docker 빌드·푸시 워크플로 (`reusable-docker-build.yml`)

`main` 브랜치에 병합된 변경 서비스만 컨테이너 이미지로 빌드해 **GHCR(GitHub Container Registry)**에 푸시합니다.

```yaml
# .github/workflows/reusable-docker-build.yml
name: Reusable Docker Build

on:
  workflow_call:
    inputs:
      service-name:
        required: true
        type: string
      context:
        required: true
        type: string
      dockerfile:
        required: true
        type: string
    outputs:
      image-uri:
        description: '빌드된 이미지 URI (SHA 태그)'
        value: ${{ jobs.build.outputs.image-uri }}
      image-digest:
        description: '빌드된 이미지 다이제스트'
        value: ${{ jobs.build.outputs.image-digest }}

permissions:
  contents: read
  packages: write

jobs:
  build:
    name: Docker (${{ inputs.service-name }})
    runs-on: ubuntu-latest
    timeout-minutes: 20
    outputs:
      image-uri: ${{ steps.meta.outputs.tags }}
      image-digest: ${{ steps.build.outputs.digest }}
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Generate Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository_owner }}/${{ inputs.service-name }}
          tags: |
            type=sha,prefix=sha-,format=short
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push image
        id: build
        uses: docker/build-push-action@v6
        with:
          context: ${{ inputs.context }}
          file: ${{ inputs.dockerfile }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=${{ inputs.service-name }}
          cache-to: type=gha,mode=max,scope=${{ inputs.service-name }}
```

> [!TIP]
> 모노레포에서 여러 서비스가 동시에 Docker 빌드를 돌릴 때는 반드시 `cache-from`/`cache-to`에 `scope=${{ inputs.service-name }}`을 지정하세요. 그렇지 않으면 서로의 빌드 캐시를 덮어써서 캐시 적중률이 떨어집니다.

---

## 18.4 메인 CI 오케스트레이터 (`ci.yml`)

이제 `dorny/paths-filter@v3`로 변경 영역을 판별하고, 영향을 받은 서비스만 병렬로 실행한 뒤 **단일 필수 상태 체크(`ci-summary`)**로 결과를 집계합니다.

```yaml
# .github/workflows/ci.yml
name: Monorepo CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read
  pull-requests: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}

jobs:
  detect-changes:
    name: Detect Changes
    runs-on: ubuntu-latest
    timeout-minutes: 5
    outputs:
      shared: ${{ steps.filter.outputs.shared }}
      web: ${{ steps.filter.outputs.web }}
      api: ${{ steps.filter.outputs.api }}
      workflow: ${{ steps.filter.outputs.workflow }}
    steps:
      - uses: actions/checkout@v4

      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            workflow:
              - '.github/workflows/**'
              - 'package.json'
              - 'package-lock.json'
            shared:
              - 'packages/shared/**'
            web:
              - 'apps/web/**'
            api:
              - 'apps/api/**'

  ci-shared:
    needs: detect-changes
    if: >-
      needs.detect-changes.outputs.shared == 'true' ||
      needs.detect-changes.outputs.workflow == 'true'
    uses: ./.github/workflows/reusable-node-ci.yml
    with:
      working-directory: packages/shared

  ci-web:
    needs: detect-changes
    if: >-
      needs.detect-changes.outputs.web == 'true' ||
      needs.detect-changes.outputs.shared == 'true' ||
      needs.detect-changes.outputs.workflow == 'true'
    uses: ./.github/workflows/reusable-node-ci.yml
    with:
      working-directory: apps/web

  ci-api:
    needs: detect-changes
    if: >-
      needs.detect-changes.outputs.api == 'true' ||
      needs.detect-changes.outputs.shared == 'true' ||
      needs.detect-changes.outputs.workflow == 'true'
    uses: ./.github/workflows/reusable-node-ci.yml
    with:
      working-directory: apps/api

  ci-summary:
    name: CI Summary
    needs: [detect-changes, ci-shared, ci-web, ci-api]
    if: always()
    runs-on: ubuntu-latest
    timeout-minutes: 2
    steps:
      - name: Verify all triggered jobs succeeded
        run: |
          echo "detect-changes: ${{ needs.detect-changes.result }}"
          echo "ci-shared:      ${{ needs.ci-shared.result }}"
          echo "ci-web:         ${{ needs.ci-web.result }}"
          echo "ci-api:         ${{ needs.ci-api.result }}"

          for result in \
            "${{ needs.detect-changes.result }}" \
            "${{ needs.ci-shared.result }}" \
            "${{ needs.ci-web.result }}" \
            "${{ needs.ci-api.result }}"; do
            if [[ "$result" == "failure" || "$result" == "cancelled" ]]; then
              echo "::error::하나 이상의 필수 CI Job이 실패하거나 취소되었습니다 ($result)."
              exit 1
            fi
          done

          echo "모든 대상 CI 검증을 통과했습니다."
```

### 왜 `ci-summary` Job이 필수인가?

Branch Protection Rule에 `ci-web`, `ci-api`를 각각 필수 체크로 등록하면, 문서나 `apps/web`만 수정한 PR에서 `ci-api`가 `skipped` 처리되어 머지가 막히는 문제를 겪기 쉽습니다. 대신 **`if: always()`로 항상 실행되는 단일 `ci-summary` Job**만 필수 체크로 지정하면, 변경되지 않은 서비스(`skipped`)는 통과시키고 실제 실패(`failure`)나 취소(`cancelled`)만 정확히 차단합니다.

---

## 18.5 환경별 CD 배포 파이프라인 (`cd-deploy.yml`)

`main` 브랜치에서 `Monorepo CI`가 성공했을 때(`workflow_run`) 변경된 서비스의 이미지만 빌드하고, **staging 자동 배포 → 수동 승인 후 production 승격** 흐름으로 안전하게 배포합니다.

```yaml
# .github/workflows/cd-deploy.yml
name: Monorepo CD

on:
  push:
    branches: [main]
    paths:
      - 'apps/**'
      - 'packages/shared/**'
  workflow_dispatch:
    inputs:
      deploy-web:
        type: boolean
        default: true
      deploy-api:
        type: boolean
        default: true

permissions:
  contents: read
  packages: write
  id-token: write

concurrency:
  group: cd-production-pipeline
  cancel-in-progress: false

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      web: ${{ steps.check.outputs.web }}
      api: ${{ steps.check.outputs.api }}
    steps:
      - uses: actions/checkout@v4

      - uses: dorny/paths-filter@v3
        id: filter
        if: github.event_name == 'push'
        with:
          filters: |
            web:
              - 'apps/web/**'
              - 'packages/shared/**'
            api:
              - 'apps/api/**'
              - 'packages/shared/**'

      - id: check
        run: |
          if [[ "${{ github.event_name }}" == "workflow_dispatch" ]]; then
            echo "web=${{ inputs.deploy-web }}" >> "$GITHUB_OUTPUT"
            echo "api=${{ inputs.deploy-api }}" >> "$GITHUB_OUTPUT"
          else
            echo "web=${{ steps.filter.outputs.web }}" >> "$GITHUB_OUTPUT"
            echo "api=${{ steps.filter.outputs.api }}" >> "$GITHUB_OUTPUT"
          fi

  build-web:
    needs: detect-changes
    if: needs.detect-changes.outputs.web == 'true'
    uses: ./.github/workflows/reusable-docker-build.yml
    with:
      service-name: acme-web
      context: .
      dockerfile: apps/web/Dockerfile

  build-api:
    needs: detect-changes
    if: needs.detect-changes.outputs.api == 'true'
    uses: ./.github/workflows/reusable-docker-build.yml
    with:
      service-name: acme-api
      context: .
      dockerfile: apps/api/Dockerfile

  deploy-staging:
    needs: [detect-changes, build-web, build-api]
    if: >-
      always() &&
      needs.detect-changes.result == 'success' &&
      (needs.build-web.result == 'success' || needs.build-web.result == 'skipped') &&
      (needs.build-api.result == 'success' || needs.build-api.result == 'skipped') &&
      (needs.detect-changes.outputs.web == 'true' || needs.detect-changes.outputs.api == 'true')
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.acme.example.com
    steps:
      - name: Deploy updated services to staging
        run: |
          echo "=== Staging 배포 시작 (SHA: ${GITHUB_SHA::7}) ==="
          if [[ "${{ needs.detect-changes.outputs.web }}" == "true" ]]; then
            echo "web 배포 digest: ${{ needs.build-web.outputs.image-digest }}"
          fi
          if [[ "${{ needs.detect-changes.outputs.api }}" == "true" ]]; then
            echo "api 배포 digest: ${{ needs.build-api.outputs.image-digest }}"
          fi

  deploy-production:
    needs: [detect-changes, build-web, build-api, deploy-staging]
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://acme.example.com
    steps:
      - name: Promote verified digests to production
        run: |
          echo "=== Production 배포 시작 (SHA: ${GITHUB_SHA::7}) ==="
          if [[ "${{ needs.detect-changes.outputs.web }}" == "true" ]]; then
            echo "web 승격 digest: ${{ needs.build-web.outputs.image-digest }}"
          fi
          if [[ "${{ needs.detect-changes.outputs.api }}" == "true" ]]; then
            echo "api 승격 digest: ${{ needs.build-api.outputs.image-digest }}"
          fi
```

> [!IMPORTANT]
> GitHub 저장소의 **Settings → Environments → `production`**에서 **Required reviewers**를 지정하고 **Deployment branches**를 `main`으로 제한하세요. 이렇게 하면 `deploy-staging`이 끝난 뒤 지정된 승인자가 승인 버튼을 누르기 전까지 프로덕션 배포 Job이 대기 상태로 보호됩니다.

---

## 18.6 마무리 점검 체크리스트

모노레포 CI/CD 파이프라인을 실제 운영에 올리기 전에 아래 항목을 차례로 점검해 보세요.

- [ ] **Branch Protection**: `main` 브랜치의 필수 상태 체크를 `CI Summary` 단일 Job으로 지정했는가?
- [ ] **권한 최소화**: 모든 워크플로 상단에 필요한 `permissions`만 명시했는가?
- [ ] **공유 패키지 전파**: `packages/shared/**` 수정 시 `web`과 `api`가 모두 테스트·빌드되는가?
- [ ] **캐시 스코프 분리**: Docker Buildx 캐시에 서비스별 `scope`가 들어가 있는가?
- [ ] **불변 이미지 배포**: staging에서 검증한 동일한 이미지 다이제스트(`@sha256:...`)를 production으로 승격하는가?
- [ ] **비용 안전장치**: PR 동시성 취소(`cancel-in-progress`)와 Job별 `timeout-minutes`가 빠짐없이 설정되어 있는가?

---

## 요약

- 모노레포 CI/CD의 핵심은 `dorny/paths-filter`를 통한 **변경 감지**와 공유 패키지 변경 시의 **의존성 전파**입니다.
- `reusable-node-ci.yml`, `reusable-docker-build.yml`처럼 `workflow_call`로 공통 로직을 분리하면 서비스가 늘어나도 워크플로 중복을 막을 수 있습니다.
- `if: always()`로 실행되는 `ci-summary` Job 하나를 Branch Protection의 필수 체크로 지정하면 선택 실행과 머지 보호가 매끄럽게 공존합니다.
- `build` 결과의 이미지 다이제스트를 `staging`에서 검증한 뒤, GitHub Environments의 승인 절차를 거쳐 `production`에 동일하게 승격하는 패턴이 안전합니다.

## 연습문제

1. **새 서비스 확장하기**: 모노레포에 `apps/worker` 백그라운드 워커 서비스를 추가했다고 가정하고, `ci.yml`과 `cd-deploy.yml`에 `worker` 필터 및 재사용 워크플로 호출 Job을 추가해 보세요.
2. **보안 스캔 통합**: `reusable-docker-build.yml`의 이미지 푸시 단계 직후에 Trivy 이미지 스캔 스텝을 추가해 `CRITICAL` 취약점이 발견되면 배포 단계로 넘어가지 못하게 수정해 보세요.
3. **수동 롤백 워크플로 설계**: `workflow_dispatch` 입력으로 `service-name`과 과거 `sha` 태그를 받아, 다시 빌드하지 않고 지정된 이미지를 즉시 `production`에 재배포하는 `rollback.yml` 워크플로를 작성해 보세요.
4. **배포 요약 리포트 작성**: `deploy-staging`과 `deploy-production` Job 끝에 배포된 서비스명, 커밋 SHA, 이미지 다이제스트, 배포 시각을 `$GITHUB_STEP_SUMMARY` 마크다운 표로 출력하도록 개선해 보세요.

[◀ 이전: 17장. 성능 최적화와 비용 관리](ch17-성능최적화와비용관리.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
