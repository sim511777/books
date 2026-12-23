# 5장. Runner 환경과 컨테이너 실행

[◀ 이전: 4장. Job과 Step 실행 제어](ch04-Job과Step실행제어.md) | [📖 목차](00-목차.md) | [다음: 6장. 표현식과 컨텍스트 변수 ▶](ch06-표현식과컨텍스트변수.md)

---

워크플로가 작성되면 실제 코드가 빌드되고 테스트되는 공간이 **Runner**입니다. Runner는 GitHub이 관리하는 클라우드 가상 머신(GitHub-hosted Runner)일 수도 있고, 팀이 직접 운영하는 서버(Self-hosted Runner)일 수도 있습니다. 또한 Job 자체를 Docker 컨테이너 안에서 실행하거나 PostgreSQL·Redis 같은 서비스 컨테이너를 곁들여 통합 테스트 환경을 손쉽게 구축할 수도 있습니다.

## 5.1 GitHub-hosted Runner 아키텍처와 사양

GitHub-hosted Runner는 매 Job 실행마다 깨끗한 상태의 가상 머신이 새로 프로비저닝되며, Job이 종료되면 즉시 폐기됩니다. 이전 빌드의 임시 파일이나 설정이 다음 빌드에 오염되지 않는다는 큰 장점이 있습니다.

### 주요 표준 라벨

| 라벨 (`runs-on`) | 운영체제 | 대표 아키텍처 | 비고 |
| :--- | :--- | :--- | :--- |
| `ubuntu-latest` | Ubuntu LTS (현재 24.04) | x64 | 가장 빠르고 비용 효율적, 기본 권장 |
| `ubuntu-24.04`, `ubuntu-22.04` | Ubuntu 버전 고정 | x64 | 재현성 확보에 유리 |
| `ubuntu-24.04-arm` | Ubuntu 24.04 | ARM64 | Graviton/ARM 빌드 및 테스트 |
| `windows-latest` | Windows Server | x64 | .NET, PowerShell, 데스크톱 빌드 |
| `macos-latest` | macOS (Apple Silicon) | arm64 | iOS/macOS, Xcode 빌드 (분당 비용 높음) |

> [!TIP]
> 프로덕션 CI에서는 `ubuntu-latest` 대신 `ubuntu-24.04`처럼 **메이저 버전을 고정**하는 것이 좋습니다. GitHub이 `ubuntu-latest`의 기준 버전을 상향할 때 사전 예고 없이 패키지 버전 차이나 도구 제거로 빌드가 깨지는 상황을 예방할 수 있습니다.

### Larger Runners

표준 공개 저장소 Runner(4 vCPU / 16 GB RAM 수준)나 비공개 저장소 표준 Runner(2 vCPU / 7 GB RAM 수준)로 빌드 시간이 부족하거나 고정 IP·GPU·대용량 디스크가 필요하다면 GitHub Team/Enterprise에서 제공하는 **Larger Runners**를 사용할 수 있습니다. Organization 설정에서 원하는 사양(예: `ubuntu-latest-8-cores`)을 생성한 뒤 `runs-on:`에 해당 라벨을 그대로 지정합니다.

## 5.2 Runner 라이프사이클과 사전 설치 소프트웨어

하나의 Job이 Runner 위에서 실행되는 순서는 다음과 같습니다.

1. Runner 할당 및 Job 컨테이너(지정된 경우) 초기화
2. 각 Step의 `action` 다운로드 및 실행
3. Job 내 Step 순차 실행 (작업 디렉터리: `$GITHUB_WORKSPACE`)
4. Post-job Step 실행 (캐시 저장, 자격 증명 정리 등)
5. 결과 리포트 전송 및 VM 폐기(GitHub-hosted 기준)

주요 디렉터리 환경 변수는 다음과 같습니다.

- `$GITHUB_WORKSPACE`: 저장소가 체크아웃되는 기본 작업 디렉터리 (Linux 기준 `/home/runner/work/<repo>/<repo>`)
- `$RUNNER_TEMP`: 임시 파일을 저장하는 디렉터리 (Job 종료 시 자동 정리)
- `$RUNNER_TOOL_CACHE`: Node.js, Python, Go 등 사전 설치/다운로드된 런타임 캐시 경로
- `$RUNNER_OS`: 실행 OS 이름 (`Linux`, `Windows`, `macOS`)

```yaml
jobs:
  inspect:
    runs-on: ubuntu-24.04
    steps:
      - name: Check runner environment
        run: |
          echo "OS: $RUNNER_OS ($RUNNER_ARCH)"
          echo "Workspace: $GITHUB_WORKSPACE"
          echo "CPU cores: $(nproc)"
          free -h
          df -h /
          node -v
          python3 --version
          docker --version
```

> [!NOTE]
> GitHub-hosted Runner 이미지에는 `git`, `curl`, `jq`, `docker`, `node`, `python3`, `java`, `go`, `aws`, `az`, `kubectl` 등 수많은 도구가 이미 설치되어 있습니다. 그래도 특정 런타임 버전에 의존하는 프로젝트는 항상 `actions/setup-node@v4`, `actions/setup-python@v5` 등으로 버전을 명시해 두는 것이 안전합니다.

## 5.3 컨테이너 기반 Job 실행 (`container:`)

기본적으로 모든 Step은 Runner OS(호스트 VM)에서 직접 실행됩니다. 하지만 특정 Linux 배포판(Alpine, Debian Bullseye 등)이나 사내 표준 빌드 이미지 안에서 Job 전체를 실행해야 할 때는 `container:` 키워드를 사용합니다.

```yaml
jobs:
  build-in-container:
    runs-on: ubuntu-24.04
    container:
      image: node:22-bookworm-slim
      env:
        NODE_ENV: test
      options: --cpus 2
    steps:
      - uses: actions/checkout@v4
      - run: |
          cat /etc/os-release | head -n 3
          node -v
          npm ci
          npm test
```

비공개 레지스트리(GHCR, Docker Hub 등)의 이미지를 사용할 때는 `credentials`를 함께 지정합니다.

```yaml
    container:
      image: ghcr.io/my-org/custom-builder:1.4
      credentials:
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
```

### 컨테이너 Job 사용 시 주의사항

- `container:`는 **Linux Runner에서만** 지원됩니다.
- 컨테이너 이미지가 너무 가벼워서 `git`이나 `tar`가 빠져 있으면 `actions/checkout@v4`가 느리게 동작하거나(REST API 폴백) 실패할 수 있습니다.
- Node.js 기반 액션(`uses:`)은 GitHub Actions Runner가 호스트의 Node 바이너리를 컨테이너에 마운트해 실행하므로 별도 설치가 필요하지 않은 경우가 많지만, 일부 Alpine(musl) 이미지에서는 호환성 문제가 발생할 수 있습니다.

## 5.4 서비스 컨테이너(`services:`)로 통합 테스트 환경 구성

데이터베이스(PostgreSQL, MySQL), 캐시(Redis), 메시지 브로커(RabbitMQ) 등을 띄워 실제 통합 테스트를 실행할 때는 `services:` 키워드가 매우 편리합니다. Job이 시작될 때 지정된 컨테이너를 함께 기동하고, Job이 끝나면 자동으로 제거합니다.

### 네트워크 접속 방식 차이 (중요!)

서비스 컨테이너에 접속하는 호스트 이름은 **Job이 호스트 VM에서 실행되는지, 아니면 `container:` 안에서 실행되는지**에 따라 달라집니다.

```mermaid
flowchart TB
    subgraph Case1["Job이 호스트 VM에서 실행 (container 미사용)"]
        J1["Job Steps"] -- "localhost:5432 (ports 매핑 필수)" --> S1["Service: postgres"]
    end
    subgraph Case2["Job이 컨테이너 안에서 실행 (container 사용)"]
        J2["Job Container"] -- "postgres:5432 (Docker 네트워크 DNS)" --> S2["Service: postgres"]
    end
```

### 호스트 VM에서 서비스 컨테이너 연결하기

호스트에서 실행하는 경우에는 반드시 `ports:`를 매핑하고 `localhost:<port>`로 접속합니다. 또한 서비스가 실제로 연결을 받을 준비가 될 때까지 기다리도록 `options:`에 **health check**를 설정해야 테스트가 타이밍 이슈(flaky test)로 실패하지 않습니다.

```yaml
jobs:
  integration-test:
    runs-on: ubuntu-24.04
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: app_password
          POSTGRES_DB: app_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    env:
      DATABASE_URL: postgresql://app:app_password@localhost:5432/app_test
      REDIS_URL: redis://localhost:6379/0

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: |
          pip install -r requirements.txt
          pytest tests/integration
```

`ports: - 5432:5432` 대신 `- 5432`처럼 호스트 포트를 생략하면 임의의 포트가 할당되며, `${{ job.services.postgres.ports['5432'] }}` 표현식으로 동적 포트를 조회할 수 있습니다. Self-hosted Runner에서 여러 Job이 동시에 포트 충돌을 일으키는 것을 방지할 때 유용합니다.

## 5.5 Self-hosted Runner 구축과 운영

다음과 같은 상황에서는 GitHub-hosted Runner 대신 **Self-hosted Runner**를 운영할 수 있습니다.

- 사내 VPC/온프레미스 내부의 데이터베이스, 아티팩트 레지스트리, 배포 서버에 직접 접근해야 하는 경우
- 특수 GPU, 하드웨어 장비, 대용량 로컬 디스크가 필요한 경우
- 매우 큰 빌드 트래픽으로 인해 GitHub-hosted Runner 과금을 절감하려는 경우

### 라벨 기반 Runner 지정

Self-hosted Runner를 저장소/조직의 Settings → Actions → Runners에서 등록하면 기본적으로 `self-hosted`, OS(`linux`/`windows`/`macOS`), 아키텍처(`x64`/`arm64`) 라벨이 부여됩니다. 여기에 `gpu`, `internal-vpc` 같은 커스텀 라벨을 추가해 Job을 정확히 라우팅할 수 있습니다.

```yaml
jobs:
  train-model:
    runs-on: [self-hosted, linux, x64, gpu]
    steps:
      - uses: actions/checkout@v4
      - run: nvidia-smi
```

`runs-on`에 배열을 전달하면 나열된 **모든 라벨을 동시에 가진** Runner에서만 실행됩니다(AND 조건).

### 등록 및 Ephemeral 모드

Linux 서버에 Runner를 설치하고 일회성(ephemeral) 모드로 구성하는 대표적인 명령 흐름입니다.

```bash
# 1. 작업 디렉터리 생성 및 Runner 패키지 다운로드(버전은 GitHub UI 안내 참조)
mkdir -p ~/actions-runner && cd ~/actions-runner
curl -o actions-runner-linux-x64-2.321.0.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.321.0/actions-runner-linux-x64-2.321.0.tar.gz
tar xzf ./actions-runner-linux-x64-2.321.0.tar.gz

# 2. 등록 (--ephemeral 옵션으로 1개 Job 수행 후 자동 해제)
./config.sh \
  --url https://github.com/my-org/my-repo \
  --token <REGISTRATION_TOKEN> \
  --labels internal-vpc,linux \
  --ephemeral \
  --unattended

# 3. 실행
./run.sh
```

> [!CAUTION]
> **공개(Public) 저장소에서는 절대 Self-hosted Runner를 사용하지 마세요.** 외부인이 악의적인 코드가 담긴 Pull Request를 열어 워크플로가 실행되면, 해당 코드가 여러분의 내부 서버에서 임의의 명령을 실행하거나 네트워크에 침투할 수 있습니다. Self-hosted Runner는 반드시 비공개 저장소 및 신뢰할 수 있는 환경에서만 사용하고, 가능하면 Kubernetes 기반의 **Actions Runner Controller(ARC)**와 `--ephemeral` 모드로 격리 운영하세요.

## 5.6 실전 예제: FastAPI + PostgreSQL + Redis 통합 테스트 파이프라인

`container:`와 `services:`를 함께 결합해, 개발 환경과 동일한 Python 컨테이너 안에서 서비스 컨테이너 이름으로 통신하는 예제입니다.

```yaml
name: Backend Integration CI

on:
  pull_request:
    branches: [main]

jobs:
  backend-tests:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    container:
      image: python:3.12-slim
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: testpassword
          POSTGRES_DB: backend_test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    env:
      DATABASE_URL: postgresql://postgres:testpassword@postgres:5432/backend_test
      REDIS_URL: redis://redis:6379/0
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: |
          pip install --upgrade pip
          pip install -r requirements-dev.txt
      - name: Run migrations and pytest
        run: |
          alembic upgrade head
          pytest -v tests/integration
```

`container:`를 사용했기 때문에 `ports:` 매핑이 없어도 Docker 브리지 네트워크를 통해 `postgres:5432`, `redis:6379`로 바로 통신합니다.

## 5.7 Runner 선택 가이드와 모범 사례

| 요구사항 | 권장 선택 |
| :--- | :--- |
| 일반적인 오픈소스/웹/백엔드 CI | `ubuntu-24.04` (GitHub-hosted) |
| iOS/macOS 앱 빌드 | `macos-latest` (변경 파일 필터로 최소화) |
| 특정 Linux 배포판/시스템 라이브러리 재현 | `ubuntu-24.04` + `container:` |
| DB/캐시 포함 통합 테스트 | `services:` + health check 필수 |
| 사내망 접근, GPU, 대규모 빌드 비용 최적화 | Self-hosted Runner + `--ephemeral` (ARC 권장) |

- GitHub-hosted Runner를 쓸 때는 `*-latest`보다 명시적 OS 버전을 고정해 예측 가능성을 높입니다.
- 서비스 컨테이너에는 항상 `--health-cmd` 기반의 헬스 체크를 설정합니다.
- Self-hosted Runner를 운영할 때는 작업 공간 잔여 파일과 비밀 정보 유출을 막기 위해 일회성(ephemeral) 실행을 기본으로 합니다.

## 요약

- GitHub-hosted Runner는 매 Job마다 깨끗한 VM을 제공하며, 운영체제·아키텍처별 라벨(`runs-on`)로 선택합니다.
- `container:`를 사용하면 지정한 Docker 이미지 내부에서 Job 전체를 실행할 수 있습니다.
- `services:`는 테스트에 필요한 DB·Redis 등을 사이드카처럼 실행하며, 호스트 실행 시 `localhost` + `ports`, 컨테이너 Job 실행 시 서비스 이름으로 접근합니다.
- Self-hosted Runner는 사내망·특수 하드웨어·비용 최적화에 유리하지만, 공개 저장소에서의 보안 위험을 반드시 차단해야 합니다.

## 연습문제

1. 현재 프로젝트가 `ubuntu-24.04`에서 실행될 때 OS 정보, CPU 코어 수, 디스크 여유 공간, 설치된 Docker 버전을 출력하는 점검 워크플로를 작성하세요.
2. 호스트 VM에서 실행되는 Job에 `mysql:8.4` 서비스 컨테이너를 띄우고, 동적 포트 할당(`ports: - 3306`)과 `${{ job.services.mysql.ports['3306'] }}` 표현식을 사용해 연결 정보를 출력하는 예제를 작성하세요.
3. `container:`를 사용하는 Job과 사용하지 않는 Job에서 `services:` 컨테이너에 접속하는 호스트 이름과 `ports:` 설정의 차이를 설명하세요.
4. 팀에서 비공개 저장소용 Self-hosted Runner를 도입하려 합니다. 보안 및 유지보수 관점에서 적용해야 할 핵심 원칙 3가지를 정리하세요.

---

[◀ 이전: 4장. Job과 Step 실행 제어](ch04-Job과Step실행제어.md) | [📖 목차](00-목차.md) | [다음: 6장. 표현식과 컨텍스트 변수 ▶](ch06-표현식과컨텍스트변수.md)
