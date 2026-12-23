# 부록. GitHub Actions 빠른 참조 및 트러블슈팅

[◀ 이전: 18장. 실전 모노레포 CI/CD 프로젝트](ch18-실전모노레포CICD프로젝트.md) | [📖 목차](00-목차.md)

실무에서 워크플로를 작성하거나 장애를 해결할 때 바로 찾아볼 수 있도록 **YAML 핵심 문법 치트 시트**, **주요 공식/검증된 액션 카탈로그**, **자주 만나는 오류와 해결 가이드**를 정리했습니다.

---

## A. YAML 워크플로 핵심 치트 시트

### A.1 기본 골격

```yaml
name: CI Pipeline

on:
  push:
    branches: [main]
    paths-ignore: ['**.md']
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 1' # UTC 기준 매주 월요일 00:00 (KST 09:00)
  workflow_dispatch:
    inputs:
      env:
        type: choice
        options: [staging, production]
        default: staging

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  NODE_ENV: test

jobs:
  build:
    name: Build & Test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - name: Run build
        run: echo "Branch=${{ github.ref_name }}"
```

### A.2 자주 쓰는 컨텍스트 변수와 표현식

| 표현식 | 설명 | 예시 값 |
| :--- | :--- | :--- |
| `${{ github.event_name }}` | 워크플로를 트리거한 이벤트 이름 | `push`, `pull_request` |
| `${{ github.ref }}` | 전체 Git 참조 경로 | `refs/heads/main`, `refs/tags/v1.0.0` |
| `${{ github.ref_name }}` | 브랜치 또는 태그 이름 | `main`, `v1.0.0` |
| `${{ github.sha }}` | 커밋 전체 SHA | `a1b2c3d4...` |
| `${{ github.actor }}` | 실행을 유발한 사용자/봇 | `octocat`, `dependabot[bot]` |
| `${{ github.repository }}` | `owner/repo` 형식 저장소 이름 | `acme/order-service` |
| `${{ runner.os }}` | Runner 운영체제 | `Linux`, `Windows`, `macOS` |
| `${{ runner.temp }}` | Runner 임시 디렉터리 | `/home/runner/work/_temp` |
| `${{ hashFiles('**/package-lock.json') }}` | 파일 내용 기반 해시 생성 | `68bc...` |
| `${{ needs.<job>.outputs.<key> }}` | 선행 Job의 출력값 참조 | `true`, `v1.2.0` |

### A.3 상태 체크 함수 (`if` 조건)

| 함수 | 의미 |
| :--- | :--- |
| `success()` | 선행 Job/Step이 모두 성공했을 때 (기본값) |
| `failure()` | 선행 Job/Step 중 하나라도 실패했을 때 |
| `cancelled()` | 워크플로가 취소되었을 때 |
| `always()` | 성공·실패·취소 여부와 관계없이 항상 실행 |
| `contains(str, sub)` | 문자열/배열 포함 여부 (대소문자 무시) |
| `startsWith(str, prefix)` | 접두사 일치 여부 |
| `endsWith(str, suffix)` | 접미사 일치 여부 |

### A.4 워크플로 파일 명령(Workflow Commands)

```bash
# 다음 Step에서 사용할 환경 변수 설정
echo "APP_VERSION=1.2.3" >> "$GITHUB_ENV"

# Step 출력값(outputs) 전달
echo "result=passed" >> "$GITHUB_OUTPUT"

# 실행 결과 탭에 마크다운 요약 작성
echo "### 배포 완료" >> "$GITHUB_STEP_SUMMARY"

# 이후 Step의 PATH에 경로 추가
echo "$HOME/.local/bin" >> "$GITHUB_PATH"

# 로그 주석(어노테이션) 출력
echo "::notice title=알림::캐시 적중 성공"
echo "::warning file=app.js,line=10::사용 중단 예정 API"
echo "::error::필수 환경 변수가 비어 있습니다."
```

---

## B. 주요 공식 및 실무 검증 액션 표

| 분류 | 액션 | 주요 용도 |
| :--- | :--- | :--- |
| **기본/유틸** | `actions/checkout@v4` | 저장소 코드 체크아웃 |
| **기본/유틸** | `actions/cache@v4` | 의존성·빌드 디렉터리 캐싱 |
| **기본/유틸** | `actions/upload-artifact@v4` | Job 간 파일 공유 및 산출물 보존 |
| **기본/유틸** | `actions/download-artifact@v4` | 업로드된 아티팩트 다운로드 |
| **기본/유틸** | `actions/github-script@v7` | YAML 내 JavaScript로 GitHub API 호출 |
| **런타임** | `actions/setup-node@v4` | Node.js 설치 및 npm/yarn/pnpm 캐싱 |
| **런타임** | `actions/setup-python@v5` | Python 설치 및 pip/poetry/pipenv 캐싱 |
| **런타임** | `actions/setup-java@v4` | JDK 설치 및 Gradle/Maven 캐싱 |
| **런타임** | `actions/setup-go@v5` | Go 설치 및 모듈 캐싱 |
| **런타임** | `actions/setup-dotnet@v4` | .NET SDK 설치 |
| **Docker** | `docker/setup-buildx-action@v3` | Docker Buildx 빌더 구성 |
| **Docker** | `docker/login-action@v3` | GHCR / Docker Hub / ECR 로그인 |
| **Docker** | `docker/metadata-action@v5` | Git 참조 기반 이미지 태그/라벨 자동 생성 |
| **Docker** | `docker/build-push-action@v6` | 멀티플랫폼 빌드, 캐싱 및 레지스트리 푸시 |
| **보안** | `github/codeql-action/*@v3` | CodeQL 정적 보안 분석(SAST) |
| **보안** | `aquasecurity/trivy-action@master` | 컨테이너·의존성 취약점 스캔(SCA) |
| **보안** | `actions/attest-build-provenance@v2` | 빌드 출처 증명(SLSA Attestation) |
| **협업/릴리스** | `googleapis/release-please-action@v4` | Conventional Commits 기반 자동 릴리스 |
| **협업/릴리스** | `actions/labeler@v5` | 파일 경로 기반 PR 자동 라벨링 |
| **협업/릴리스** | `actions/stale@v9` | 비활성 이슈·PR 자동 정리 |
| **협업/릴리스** | `dorny/paths-filter@v3` | 모노레포 변경 경로 감지 |

> [!TIP]
> 보안 민감도가 높은 프로덕션 저장소에서는 메이저 태그(`@v4`) 대신 **전체 커밋 SHA**(`actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2`)로 고정해 공급망 공격 위험을 낮추세요.

---

## C. 자주 만나는 오류 및 트러블슈팅 가이드

| 증상 / 오류 메시지 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| `Resource not accessible by integration` | `GITHUB_TOKEN` 권한 부족 | 워크플로 또는 Job에 `permissions:` 블록 추가 (예: `contents: write`, `pull-requests: write`, `packages: write`) |
| PR 체크가 계속 `Expected — Waiting for status` 상태 | Branch Protection 필수 체크와 `paths` 필터/Job 이름이 불일치 | 필수 체크는 `if: always()`인 단일 요약 Job으로 지정하거나, `paths-ignore`를 제거하고 내부 필터링 사용 |
| 태그/릴리스 생성 후 다른 워크플로가 안 돎 | `GITHUB_TOKEN`으로 유발된 이벤트는 재귀 트리거 차단됨 | 같은 워크플로 안의 후속 Job(`needs`)으로 실행하거나 GitHub App 토큰/PAT 사용 |
| `set-output` 관련 경고/오류 | 폐기된 `::set-output` 문법 사용 | `echo "key=val" >> "$GITHUB_OUTPUT"` 문법으로 교체 |
| 캐시가 계속 Miss 또는 삭제됨 | 10GB 용량 한도 초과(Eviction) 또는 너무 구체적인 `key` | `gh cache list`로 불필요한 캐시 정리, 잠금 파일 기준 해시 + `restore-keys` 지정 |
| `docker/build-push-action`에서 `denied: permission_denied` | GHCR 패키지 쓰기 권한 누락 또는 기존 패키지의 저장소 접근 미허용 | `permissions: packages: write` 확인 및 패키지 설정에서 해당 저장소에 `Write` 권한 부여 |
| `Unrecognized named-value: 'secrets'` | 허용되지 않는 위치(`if:` 등)에서 `secrets` 직접 참조 | `env:`에 매핑한 뒤 `env.MY_SECRET`으로 조건식에서 비교 |
| OIDC 인증 실패 (`Not authorized to perform sts:AssumeRoleWithWebIdentity`) | 클라우드 Trust Policy의 `sub` 조건과 저장소/환경 클레임 불일치 | `permissions: id-token: write` 확인 및 AWS/GCP/Azure Trust Policy의 `repo:owner/repo:environment:...` 값 대조 |
| `workflow_call` 입력값 타입 오류 | 전달한 값과 선언된 `type`(boolean/number/string) 불일치 | 호출부 `with:` 값과 피호출부 `on.workflow_call.inputs.<name>.type` 확인 |

### 빠른 디버깅 팁

1. **디버그 로그 활성화**: 저장소 시크릿 또는 변수에 `ACTIONS_STEP_DEBUG=true`, `ACTIONS_RUNNER_DEBUG=true`를 추가하고 재실행하면 Step 내부와 Runner의 상세 로그가 출력됩니다.
2. **로컬 문법/린트 검사**: 푸시하기 전에 `actionlint` 도구로 표현식 오타, 잘못된 컨텍스트 참조, 셸 스크립트 문제를 미리 잡을 수 있습니다.
   ```bash
   actionlint .github/workflows/*.yml
   ```
3. **실행 로그 CLI 조회**: 실패한 Job의 로그만 빠르게 터미널에서 확인합니다.
   ```bash
   gh run view <RUN_ID> --log-failed
   ```

---

## D. 추천 공식 문서 및 학습 자료

- **GitHub Actions 공식 문서**: 워크플로 문법, 이벤트 페이로드, 보안 하드닝 가이드 (`docs.github.com/actions`)
- **GitHub Actions Starter Workflows**: 언어·클라우드별 공식 템플릿 저장소 (`github.com/actions/starter-workflows`)
- **actionlint**: GitHub Actions 워크플로 정적 분석 도구 (`github.com/rhysd/actionlint`)
- **OpenSSF Scorecard**: 저장소 보안 상태 자동 점검 도구 (`github.com/ossf/scorecard`)

[◀ 이전: 18장. 실전 모노레포 CI/CD 프로젝트](ch18-실전모노레포CICD프로젝트.md) | [📖 목차](00-목차.md)
