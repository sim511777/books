# 4장. Job과 Step 실행 제어

[◀ 이전: 3장. 이벤트와 트리거 심화](ch03-이벤트와트리거심화.md) | [📖 목차](00-목차.md) | [다음: 5장. Runner 환경과 컨테이너 실행 ▶](ch05-Runner환경과컨테이너실행.md)

---

GitHub Actions 워크플로가 실제 CI/CD 파이프라인으로서 제 역할을 하려면, 단순히 명령을 위에서 아래로 나열하는 것을 넘어 **실행 순서, 조건 분기, 실패 허용, 타임아웃, 데이터 전달**을 정밀하게 제어할 수 있어야 합니다. 이 장에서는 Job과 Step의 실행 모델을 깊이 이해하고, 안정적이고 예측 가능한 파이프라인을 설계하는 핵심 제어 기법을 살펴봅니다.

## 4.1 Job의 실행 모델과 병렬성

GitHub Actions에서 하나의 워크플로는 하나 이상의 **Job**으로 구성되며, 각 Job은 별도의 가상 머신(Runner) 또는 컨테이너에서 **독립적으로 실행**됩니다. 기본적으로 모든 Job은 의존 관계(`needs`)가 선언되지 않은 한 **동시에(병렬로)** 시작됩니다.

```mermaid
flowchart LR
    T["Trigger (push / PR)"] --> A["job: lint"]
    T --> B["job: unit-test"]
    T --> C["job: security-scan"]
    A --> D["job: build"]
    B --> D
    C --> D
    D --> E["job: deploy"]
```

Job과 Step의 핵심 차이를 정리하면 다음과 같습니다.

| 구분 | Job | Step |
| :--- | :--- | :--- |
| 실행 단위 | 독립된 Runner 인스턴스 | 동일 Job 내 순차 실행 명령/액션 |
| 실행 순서 | 기본 병렬 (`needs`로 순서 제어) | 위에서 아래로 순차 실행 |
| 파일 시스템 | Job 간 공유되지 않음 (아티팩트/캐시 사용) | 같은 Job의 모든 Step이 공유 |
| 환경 변수 | Job 수준 `env:` 범위로 격리 | `$GITHUB_ENV`로 후속 Step에 전달 가능 |
| 실패 영향 | 다른 독립 Job은 계속 실행됨 | 후속 Step은 기본적으로 건너뜀(skip) |

> [!TIP]
> 독립적으로 실행할 수 있는 `lint`, `test`, `type-check` 등을 하나의 Job에 순차로 묶기보다 별도의 Job으로 분리하면 전체 파이프라인 소요 시간을 크게 단축할 수 있습니다. 다만 Job이 늘어날수록 Runner 부팅 및 체크아웃 오버헤드와 과금 시간(분 단위 올림)이 함께 증가하므로 적절한 균형을 잡아야 합니다.

## 4.2 `needs`를 이용한 의존성 그래프(DAG) 구성

Job 간의 실행 순서를 지정할 때는 `needs` 키워드를 사용합니다. GitHub Actions는 `needs` 관계를 기반으로 **방향성 비순환 그래프(DAG, Directed Acyclic Graph)**를 생성하여 실행 순서를 결정합니다. 순환 참조(예: A → B → A)가 존재하면 워크플로 검증 단계에서 오류가 발생합니다.

### 단일 및 다중 의존성 선언

```yaml
name: Build and Deploy Pipeline

on:
  push:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying application..."
```

위 구성에서 `lint`와 `test`는 병렬로 실행되며, 두 Job이 모두 **성공**해야 `build`가 시작됩니다. `lint`나 `test` 중 하나라도 실패하면 `build`와 `deploy`는 자동으로 건너뛰기(skipped) 처리됩니다.

### Job 간 출력값(`outputs`) 전달

선행 Job에서 계산한 버전 번호, 이미지 태그, 배포 URL 같은 작은 메타데이터는 `outputs`와 `needs.<job_id>.outputs.<output_name>` 표현식으로 후속 Job에 전달할 수 있습니다.

```yaml
jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.meta.outputs.version }}
      release_tag: ${{ steps.meta.outputs.tag }}
    steps:
      - uses: actions/checkout@v4
      - id: meta
        run: |
          VERSION=$(node -p "require('./package.json').version")
          TAG="v${VERSION}-${GITHUB_SHA::7}"
          echo "version=${VERSION}" >> "$GITHUB_OUTPUT"
          echo "tag=${TAG}" >> "$GITHUB_OUTPUT"

  build:
    needs: prepare
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "Building version: ${{ needs.prepare.outputs.version }}"
          echo "Tag: ${{ needs.prepare.outputs.release_tag }}"
```

> [!NOTE]
> `needs.<job_id>.outputs`는 문자열 데이터 전달에 적합합니다. 빌드 결과물(JAR, dist 폴더, 바이너리 등)이나 대용량 데이터는 7장에서 다루는 아티팩트(`actions/upload-artifact@v4`)를 사용해야 합니다.

### `needs.<job_id>.result` 확인

후속 Job은 선행 Job의 실행 결과 상태를 `needs.<job_id>.result`로 확인할 수 있습니다. 가능한 값은 다음 네 가지입니다.

- `success`: 성공적으로 완료됨
- `failure`: 실패함
- `cancelled`: 취소됨
- `skipped`: 조건 불일치 또는 상위 의존성 실패로 건너뛰어짐

## 4.3 `if` 조건식과 상태 확인 함수

`if` 키워드는 Job 수준과 Step 수준 모두에서 사용할 수 있습니다. `if` 안에서는 `${{ }}` 구문을 생략해도 자동으로 표현식으로 평가됩니다.

### 상태 확인 함수

| 함수 | 설명 |
| :--- | :--- |
| `success()` | 이전의 모든 의존 Job(또는 같은 Job 내 이전 Step)이 실패하거나 취소되지 않은 경우 `true` |
| `always()` | 취소 여부를 포함하여 항상 `true` 반환 (정리 작업, 최종 리포트 업로드 등에 사용) |
| `failure()` | 이전 의존 Job(또는 이전 Step) 중 하나라도 실패한 경우 `true` |
| `cancelled()` | 현재 워크플로 실행이 취소된 경우 `true` |

> [!IMPORTANT]
> GitHub Actions는 `if` 조건식에 상태 확인 함수(`success()`, `failure()`, `always()`, `cancelled()`)를 명시하지 않으면 **암묵적으로 `success() && (...)`**를 적용합니다. 예를 들어 `if: github.ref == 'refs/heads/main'`은 실제로 `if: success() && (github.ref == 'refs/heads/main')`로 동작합니다.

### 실무에서 자주 쓰는 `if` 패턴

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test

      - name: Upload test report even on failure
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: coverage/

      - name: Notify failure details
        if: failure()
        run: echo "::error::테스트가 실패했습니다. 리포트 아티팩트를 확인하세요."

  notify:
    needs: [test]
    if: always() && (needs.test.result == 'failure' || needs.test.result == 'cancelled')
    runs-on: ubuntu-latest
    steps:
      - run: echo "Alert! test job finished with status: ${{ needs.test.result }}"
```

> [!WARNING]
> 정리(cleanup) 작업에 `if: always()`를 남발하면 사용자가 워크플로를 수동 취소했을 때도 불필요한 알림이나 배포 롤백이 실행될 수 있습니다. 단순히 "실패해도 실행하되 취소되었을 때는 멈추기"가 목적이라면 `if: ${{ !cancelled() }}`가 더 안전합니다.

## 4.4 `continue-on-error`와 실패 허용 전략

모든 검증 단계가 파이프라인 전체를 중단시킬 만큼 치명적이지는 않습니다. 새로 도입한 린트 규칙, 실험적 버전 테스트, 경고성 보안 스캔 등은 실패하더라도 로그만 남기고 다음 단계를 계속 진행하고 싶을 때가 있습니다. 이때 `continue-on-error: true`를 사용합니다.

### Step 수준 `continue-on-error`와 `outcome` vs `conclusion`

`continue-on-error: true`가 설정된 Step이 실패하면, 해당 Step의 **`outcome`**과 **`conclusion`** 값이 서로 달라집니다.

- `steps.<id>.outcome`: 실패 허용 옵션을 적용하기 **전**의 실제 실행 결과 (`failure`)
- `steps.<id>.conclusion`: 실패 허용 옵션을 적용한 **후**의 최종 판정 (`success`)

```yaml
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Audit dependencies (non-blocking)
        id: audit
        continue-on-error: true
        run: npm audit --audit-level=high

      - name: Report audit status
        if: steps.audit.outcome == 'failure'
        run: |
          echo "::warning::보안 취약점이 감지되었습니다. 상세 로그를 점검하세요."
          echo "outcome=${{ steps.audit.outcome }}"
          echo "conclusion=${{ steps.audit.conclusion }}"
```

실행 결과 예시:

```text
::warning::보안 취약점이 감지되었습니다. 상세 로그를 점검하세요.
outcome=failure
conclusion=success
```

### Job 수준 `continue-on-error`

Job 수준에 `continue-on-error: true`를 설정하면 해당 Job이 실패해도 워크플로 전체가 실패 상태로 표시되지 않으며, 이 Job을 `needs`로 참조하는 후속 Job도 계속 실행됩니다. 단, 매트릭스 빌드에서 실험적 조합만 허용하고 싶을 때는 `continue-on-error: ${{ matrix.experimental }}`처럼 표현식을 결합하는 패턴을 자주 사용합니다(8장에서 자세히 다룹니다).

## 4.5 타임아웃(`timeout-minutes`)과 작업 환경(`defaults`)

### 타임아웃 설정

GitHub-hosted Runner의 Job 기본 타임아웃은 **360분(6시간)**입니다. 테스트 코드의 무한 루프나 응답 없는 외부 API 호출이 발생하면 Runner가 6시간 동안 묶여 소중한 빌드 시간을 소진하게 됩니다. Job과 Step에 항상 현실적인 `timeout-minutes`를 지정하는 습관을 들여야 합니다.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - name: Run integration tests
        timeout-minutes: 5
        run: npm run test:integration
```

### `defaults.run`으로 `shell`과 `working-directory` 일괄 지정

모노레포나 하위 디렉터리에서 작업할 때 매 Step마다 `cd apps/api`를 반복하는 대신 `defaults.run`을 사용하면 코드가 깔끔해지고 오류를 줄일 수 있습니다.

```yaml
defaults:
  run:
    shell: bash
    working-directory: apps/api

jobs:
  api-ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      - name: Run root script
        working-directory: .
        run: ./scripts/check-license.sh
```

Step에 `working-directory`나 `shell`을 별도로 지정하면 Job 또는 워크플로 수준의 `defaults` 값을 덮어씁니다.

> [!NOTE]
> Linux/macOS에서 `shell: bash`를 명시하면 GitHub Actions는 내부적으로 `bash --noprofile --norc -eo pipefail {0}`로 실행합니다. 따라서 파이프라인(`cmd1 | cmd2`) 중 앞 명령(`cmd1`)이 실패해도 즉시 Step이 실패로 종료되어 오류를 놓치지 않습니다.

## 4.6 Step 간 데이터 공유와 워크플로 명령 파일

같은 Job 내 Step끼리 데이터를 전달하거나 실행 요약을 남길 때는 Runner가 자동으로 제공하는 특수 환경 파일들을 사용합니다. 과거에 쓰이던 `::set-output` 및 `::set-env` 워크플로 명령은 보안 취약점(명령 인젝션)으로 인해 **폐기(deprecated)**되었으므로 반드시 환경 파일 리다이렉션(`>>`) 방식을 사용해야 합니다.

| 환경 변수 파일 | 용도 | 적용 범위 |
| :--- | :--- | :--- |
| `$GITHUB_OUTPUT` | Step 출력값 설정 (`steps.<id>.outputs.<key>`) | 현재 Job 및 Job `outputs`를 통한 후속 Job |
| `$GITHUB_ENV` | 동적 환경 변수 설정 | 같은 Job 내 **이후 모든 Step** |
| `$GITHUB_PATH` | 시스템 `PATH`에 디렉터리 추가 | 같은 Job 내 **이후 모든 Step** |
| `$GITHUB_STEP_SUMMARY` | Actions 실행 화면에 Markdown 요약 리포트 출력 | GitHub UI의 Summary 탭 |

### 단일 값 및 멀티라인 출력 예제

```yaml
jobs:
  info:
    runs-on: ubuntu-latest
    steps:
      - name: Set outputs and env
        id: vars
        run: |
          echo "build_date=$(date -u +%Y-%m-%d)" >> "$GITHUB_OUTPUT"
          echo "APP_ENV=staging" >> "$GITHUB_ENV"
          echo "$HOME/.local/bin" >> "$GITHUB_PATH"

          # 멀티라인 값은 고유한 구분자(EOF)를 사용
          EOF=$(dd if=/dev/urandom bs=15 count=1 status=none | base64)
          {
            echo "changelog<<$EOF"
            echo "- 로그인 토큰 갱신 버그 수정"
            echo "- 캐시 적중률 개선"
            echo "$EOF"
          } >> "$GITHUB_OUTPUT"

      - name: Use shared data and write summary
        run: |
          echo "Date: ${{ steps.vars.outputs.build_date }}"
          echo "Env: $APP_ENV"
          cat << 'EOF' >> "$GITHUB_STEP_SUMMARY"
          ### 빌드 요약
          | 항목 | 값 |
          | :--- | :--- |
          | 빌드 날짜 | ${{ steps.vars.outputs.build_date }} |
          | 대상 환경 | staging |
          EOF
```

## 4.7 실전 예제: 조건부 배포 및 실패 알림 파이프라인

지금까지 배운 제어 기법을 조합해, `main` 브랜치에서는 빌드 후 배포까지 진행하고, PR에서는 검증만 수행하며, 실패 시 요약을 남기는 완성도 높은 워크플로를 작성해 봅니다.

```yaml
name: Controlled CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

defaults:
  run:
    shell: bash

jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    outputs:
      sha_short: ${{ steps.meta.outputs.sha_short }}
    steps:
      - uses: actions/checkout@v4
      - id: meta
        run: echo "sha_short=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci
      - name: Lint
        run: npm run lint
      - name: Unit Test
        run: npm test
      - name: Non-blocking audit
        id: audit
        continue-on-error: true
        run: npm audit --audit-level=critical

      - name: Write summary
        if: ${{ !cancelled() }}
        run: |
          echo "### Check 결과 (\`${{ steps.meta.outputs.sha_short }}\`)" >> "$GITHUB_STEP_SUMMARY"
          echo "- Audit outcome: \`${{ steps.audit.outcome }}\`" >> "$GITHUB_STEP_SUMMARY"

  deploy:
    needs: check
    if: success() && github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - run: echo "Deploying commit ${{ needs.check.outputs.sha_short }} to production..."

  notify-failure:
    needs: [check, deploy]
    if: always() && (needs.check.result == 'failure' || needs.deploy.result == 'failure')
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - run: |
          echo "::error::파이프라인 실패 - check: ${{ needs.check.result }}, deploy: ${{ needs.deploy.result }}"
```

## 4.8 흔한 실수와 디버깅 팁

1. **`needs`로 연결한 Job 중 하나가 건너뛰어지면(skipped) 후속 Job도 건너뛰어짐**
   - `always()`만 쓰면 실패한 경우까지 무조건 실행됩니다. `if: ${{ !cancelled() && (needs.a.result == 'success' || needs.a.result == 'skipped') }}`처럼 의도를 명확히 표현하세요.
2. **Step에서 `export FOO=bar`로 설정한 변수가 다음 Step에서 사라짐**
   - 각 Step은 독립된 셸 프로세스로 실행됩니다. 다음 Step까지 유지하려면 `echo "FOO=bar" >> "$GITHUB_ENV"`를 사용해야 합니다.
3. **`outputs`가 빈 문자열로 넘어옴**
   - Step에 `id:`를 빠뜨렸거나, Job 수준의 `outputs:` 매핑을 누락했거나, `$GITHUB_OUTPUT`에 `key=value` 형식을 잘못 쓴 경우가 대부분입니다.

## 요약

- Job은 기본적으로 병렬 실행되며 `needs`로 DAG 의존성 그래프를 형성합니다.
- `if` 조건식에는 암묵적으로 `success()`가 결합되므로 실패·취소 대응에는 `failure()`, `!cancelled()`, `always()`를 명확히 써야 합니다.
- `continue-on-error: true`를 사용할 때는 `outcome`(실제 결과)과 `conclusion`(최종 판정)의 차이를 이해하고 활용해야 합니다.
- `timeout-minutes`와 `defaults.run`은 안정적이고 간결한 워크플로의 필수 기본기입니다.
- Step 간 데이터 공유는 `$GITHUB_OUTPUT`, `$GITHUB_ENV`, `$GITHUB_PATH`, `$GITHUB_STEP_SUMMARY`를 사용합니다.

## 연습문제

1. `lint`, `unit-test`, `e2e-test` 세 Job이 병렬로 실행되고, 세 Job이 모두 성공해야 `deploy` Job이 실행되도록 워크플로를 작성하세요. 단, `e2e-test`만 실패 허용(`continue-on-error: true`) 없이 별도로 `timeout-minutes: 15`를 지정하세요.
2. 이전 Step에서 `date`와 현재 커밋의 짧은 SHA를 `$GITHUB_OUTPUT`으로 내보내고, 다음 Step에서 `$GITHUB_STEP_SUMMARY`에 Markdown 표 형태로 출력하는 Job을 작성하세요.
3. `needs.build.result`가 `failure`일 때만 실행되되, 사용자가 수동 취소(`cancelled`)했을 때는 실행되지 않는 `notify-failure` Job의 `if` 조건식을 작성하세요.
4. `continue-on-error: true`가 지정된 보안 스캔 Step이 실패했을 때, 다음 Step에서 `::warning::` 어노테이션을 출력하는 조건문을 작성하고 `outcome`과 `conclusion`이 각각 어떤 값인지 설명하세요.

---

[◀ 이전: 3장. 이벤트와 트리거 심화](ch03-이벤트와트리거심화.md) | [📖 목차](00-목차.md) | [다음: 5장. Runner 환경과 컨테이너 실행 ▶](ch05-Runner환경과컨테이너실행.md)
