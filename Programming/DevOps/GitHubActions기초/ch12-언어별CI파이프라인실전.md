# 12장. 언어별 CI 파이프라인 실전

[◀ 이전: 11장. 커스텀 액션 개발](ch11-커스텀액션개발.md) | [📖 목차](00-목차.md) | [다음: 13장. Docker 빌드와 GHCR 배포 ▶](ch13-Docker빌드와GHCR배포.md)

---

지금까지 워크플로 문법, 캐싱, 매트릭스, 보안, 재사용 가능한 워크플로 등 GitHub Actions의 핵심 빌딩 블록을 모두 살펴보았습니다. 이제 이 조각들을 실제 언어 생태계에 맞춰 조립할 차례입니다. 언어마다 패키지 매니저, 락파일(lockfile), 컴파일러 캐시, 정적 분석 도구, 테스트 실행 방식이 다르지만, **안정적이고 빠른 CI 파이프라인**이 따르는 큰 흐름은 놀라울 정도로 비슷합니다.

이 장에서는 실무에서 가장 자주 마주치는 **7개 언어 생태계(Python, Node.js/TypeScript, Java, .NET, Go, Rust, C++)**의 현대적 CI 워크플로를 직접 구성하고, 각 생태계에서 흔히 겪는 성능·재현성 함정을 짚어 봅니다.

---

## 12.1 언어별 CI 파이프라인의 공통 구조

언어가 달라져도 좋은 CI 파이프라인은 아래 6단계를 예측 가능하게 수행합니다.

```mermaid
flowchart LR
    A["1. Checkout\n(소스 코드)"] --> B["2. Toolchain\n(런타임/컴파일러)"]
    B --> C["3. Cache & Install\n(락파일 기반 의존성)"]
    C --> D["4. Lint & Type Check\n(정적 분석)"]
    D --> E["5. Build & Test\n(단위/통합 테스트)"]
    E --> F["6. Report & Artifact\n(커버리지/결과)"]
```

핵심 원칙은 세 가지입니다.

1. **재현성(Reproducibility)**: `npm install` 대신 `npm ci`, `pip install` 대신 락파일 기반 설치처럼 락파일을 무시하지 않는 명령을 사용합니다.
2. **빠른 실패(Fail Fast)**: 수 분씩 걸리는 통합 테스트 전에 5~20초짜리 포매터·린트·타입 체크를 먼저 실행하거나 별도 Job으로 병렬 실행합니다.
3. **명확한 권한 최소화**: CI는 기본적으로 코드를 읽고 검증만 하므로 최상단에 `permissions: contents: read`를 명시합니다.

| 생태계 | 공식/사실상 표준 셋업 액션 | 주요 캐시 대상 | 락파일/의존성 기준 | 대표 린트·타입 체크 |
| :--- | :--- | :--- | :--- | :--- |
| Python | `actions/setup-python@v5` | pip / uv / poetry 캐시 | `uv.lock`, `poetry.lock`, `requirements.txt` | `ruff`, `mypy` |
| Node.js / TS | `actions/setup-node@v4` | npm / pnpm / yarn 스토어 | `package-lock.json`, `pnpm-lock.yaml` | `eslint`, `tsc --noEmit` |
| Java (Gradle/Maven) | `actions/setup-java@v4` | `~/.gradle`, `~/.m2` | `build.gradle.kts`, `pom.xml` | Checkstyle, SpotBugs |
| .NET / C# | `actions/setup-dotnet@v4` | NuGet 글로벌 패키지 | `packages.lock.json`, `*.csproj` | `dotnet format`, Analyzers |
| Go | `actions/setup-go@v5` | Go 모듈 + 빌드 캐시 | `go.sum` | `go vet`, `golangci-lint` |
| Rust | `dtolnay/rust-toolchain@stable` | `Swatinem/rust-cache@v2` | `Cargo.lock` | `rustfmt`, `clippy` |
| C++ | OS 패키지 / 컴파일러 액션 | `ccache` / `sccache` | `CMakeLists.txt`, `vcpkg.json` | `clang-format`, `clang-tidy` |

---

## 12.2 Python CI 파이프라인

최근 Python 생태계에서는 `uv`처럼 Rust로 작성된 고속 패키지 매니저와, 린터·포매터를 하나로 통합한 `ruff` 조합이 사실상 새로운 표준으로 자리 잡고 있습니다. 아래 예제는 `.python-version`을 읽고 `ruff`, `mypy`, `pytest` 커버리지 리포트를 수행하는 완전한 워크플로입니다.

```yaml
name: Python CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
    group: ${{ github.workflow }}-${{ github.ref }}
    cancel-in-progress: true

jobs:
  lint-and-typecheck:
    name: Lint & Type Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up uv
        uses: astral-sh/setup-uv@v5
        with:
          enable-cache: true
          cache-dependency-glob: "uv.lock"

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version-file: ".python-version"

      - name: Install dependencies
        run: uv sync --frozen --dev

      - name: Run Ruff lint & format check
        run: |
          uv run ruff check .
          uv run ruff format --check .

      - name: Run mypy
        run: uv run mypy src

  test:
    name: Test (Python ${{ matrix.python-version }})
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.11", "3.12", "3.13"]
    steps:
      - uses: actions/checkout@v4

      - name: Set up uv
        uses: astral-sh/setup-uv@v5
        with:
          enable-cache: true
          cache-dependency-glob: "uv.lock"

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: uv sync --frozen --dev

      - name: Run pytest with coverage
        run: |
          uv run pytest \
            --cov=src \
            --cov-report=xml:coverage.xml \
            --cov-report=term-missing \
            --junitxml=junit.xml

      - name: Upload test reports
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v4
        with:
          name: python-reports-${{ matrix.python-version }}
          path: |
            coverage.xml
            junit.xml
          retention-days: 7
```

> [!TIP]
> 기존 `pip` + `requirements.txt` 프로젝트라면 `astral-sh/setup-uv@v5` 대신 `actions/setup-python@v5`에 `cache: 'pip'`과 `cache-dependency-path: requirements*.txt`를 지정하면 별도 `actions/cache` 단계 없이도 의존성 캐싱이 동작합니다.

실행 시 `pytest` 단계 출력은 다음과 같은 형태로 나타납니다.

```text
---------- coverage: platform linux, python 3.12.7 ----------
Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
src/app/__init__.py          2      0   100%
src/app/service.py          68      4    94%   41-42, 87-88
------------------------------------------------------
TOTAL                       70      4    94%
```

---

## 12.3 Node.js / TypeScript CI 파이프라인

Node.js에서는 `pnpm`과 `corepack`을 조합하거나, `npm`의 `npm ci`를 사용합니다. `actions/setup-node@v4`는 `cache: 'pnpm'`(또는 `'npm'`, `'yarn'`)을 내장하고 있으므로 락파일만 정확히 지정하면 됩니다. 주의할 점은 **`pnpm/action-setup`을 `setup-node`보다 먼저 실행**해야 `cache: 'pnpm'`이 pnpm 스토어 경로를 찾을 수 있다는 것입니다.

```yaml
name: Node.js CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  ci:
    name: Lint, Typecheck, Build & Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 9

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version-file: ".nvmrc"
          cache: "pnpm"
          cache-dependency-path: pnpm-lock.yaml

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Lint
        run: pnpm lint

      - name: Type check
        run: pnpm exec tsc --noEmit

      - name: Unit tests
        run: pnpm test -- --run --coverage

      - name: Production build
        run: pnpm build
```

> [!WARNING]
> `pnpm test`를 실행할 때 Vitest나 Jest가 로컬처럼 **워치 모드(watch mode)**로 들어가 CI가 타임아웃될 때까지 멈추는 경우가 잦습니다. 대부분의 러너는 `CI=true` 환경 변수를 감지하지만(GitHub Actions는 기본 설정), 스크립트에 `--run` 또는 `--watchAll=false`를 명시해 두면 더욱 안전합니다.

---

## 12.4 Java / Spring Boot CI 파이프라인

Java(Gradle) 프로젝트에서는 `actions/setup-java@v4`와 함께 **`gradle/actions/setup-gradle@v4`**를 사용하면 Gradle 캐시 저장·복원, 데몬 상태 관리, 빌드 요약(Job Summary) 생성을 모두 자동으로 처리할 수 있습니다. `ubuntu-latest`에는 Docker 엔진이 기본 설치되어 있으므로 Testcontainers 기반 통합 테스트도 별도 설정 없이 곧바로 실행됩니다.

```yaml
name: Java CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    name: Gradle Build & Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 21 (Temurin)
        uses: actions/setup-java@v4
        with:
          distribution: "temurin"
          java-version: "21"

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          cache-read-only: ${{ github.ref != 'refs/heads/main' }}

      - name: Run check (lint, compile, test)
        run: ./gradlew check --no-daemon --stacktrace

      - name: Upload test & coverage reports
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v4
        with:
          name: gradle-reports
          path: |
            build/reports/tests/test/
            build/reports/jacoco/test/jacocoTestReport.xml
```

`cache-read-only: ${{ github.ref != 'refs/heads/main' }}` 설정은 실무에서 매우 유용합니다. 기능 브랜치 PR이 메인 캐시를 오염시키거나 캐시 용량 한도(10GB)를 빠르게 소모하는 일을 방지하면서, `main` 브랜치 푸시 때만 최신 캐시를 갱신합니다.

Maven 프로젝트라면 `setup-java`의 `cache: 'maven'` 옵션을 사용하고 `mvn -B verify` (`-B`는 배치 모드, 진행률 로그 스팸 방지)를 호출하면 됩니다.

---

## 12.5 .NET / C# CI 파이프라인

.NET 프로젝트는 `actions/setup-dotnet@v4`의 내장 NuGet 캐싱을 활용하고, `restore → build --no-restore → test --no-build`로 단계를 분리해 중복 복원/컴파일을 피하는 것이 정석입니다.

```yaml
name: .NET CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

env:
  DOTNET_NOLOGO: true
  DOTNET_CLI_TELEMETRY_OPTOUT: true

jobs:
  build-and-test:
    name: Build & Test (.NET 8)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: "8.0.x"
          cache: true
          cache-dependency-path: "**/packages.lock.json"

      - name: Restore dependencies
        run: dotnet restore --locked-mode

      - name: Check formatting
        run: dotnet format --verify-no-changes --no-restore

      - name: Build
        run: dotnet build --configuration Release --no-restore

      - name: Test
        run: |
          dotnet test \
            --configuration Release \
            --no-build \
            --verbosity normal \
            --logger "trx;LogFileName=test-results.trx" \
            --collect:"XPlat Code Coverage" \
            --results-directory ./TestResults

      - name: Upload test results
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v4
        with:
          name: dotnet-test-results
          path: ./TestResults
```

> [!NOTE]
> `dotnet restore --locked-mode`를 쓰려면 각 프로젝트 `.csproj`(또는 `Directory.Build.props`)에 `<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>`을 설정하고 `packages.lock.json`을 Git에 커밋해야 합니다. 락파일이 아직 없는 저장소라면 `cache-dependency-path: "**/*.csproj"`로 두고 `--locked-mode`를 생략하면 됩니다.

---

## 12.6 Go CI 파이프라인

Go는 컴파일 속도가 매우 빠르지만, `golangci-lint`와 `go test -race`를 매번 콜드 캐시로 돌리면 시간이 크게 늘어납니다. `actions/setup-go@v5`는 기본적으로 `go.sum`을 기준으로 Go 모듈 캐시와 빌드 캐시를 모두 자동으로 관리합니다.

```yaml
name: Go CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version-file: "go.mod"

      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v6
        with:
          version: v1.61

  test:
    name: Test with Race Detector
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version-file: "go.mod"

      - name: Verify modules
        run: go mod verify

      - name: Run tests
        run: go test -race -count=1 -coverprofile=coverage.out -covermode=atomic ./...

      - name: Show coverage summary
        run: go tool cover -func=coverage.out | tail -n 1

  build:
    name: Cross-Compile (${{ matrix.goos }}/${{ matrix.goarch }})
    runs-on: ubuntu-latest
    needs: [lint, test]
    strategy:
      matrix:
        include:
          - goos: linux
            goarch: amd64
          - goos: linux
            goarch: arm64
          - goos: darwin
            goarch: arm64
    steps:
      - uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version-file: "go.mod"

      - name: Build binary
        env:
          CGO_ENABLED: 0
          GOOS: ${{ matrix.goos }}
          GOARCH: ${{ matrix.goarch }}
        run: go build -trimpath -ldflags="-s -w" -o "dist/app-${GOOS}-${GOARCH}" ./cmd/server
```

`-trimpath -ldflags="-s -w"` 플래그는 바이너리에서 로컬 파일 경로와 디버그 심볼을 제거해 크기를 줄이고 재현 가능한 빌드를 만드는 데 도움이 됩니다.

---

## 12.7 Rust CI 파이프라인

Rust는 의존성 크레이트 컴파일 시간이 길기 때문에 **캐싱 전략이 곧 생산성**입니다. 기본 `actions/cache`로 `target/` 전체를 캐시하면 증분 빌드 쓰레기 파일 때문에 캐시가 기가바이트 단위로 비대해집니다. 대신 **`Swatinem/rust-cache@v2`**를 사용하면 현재 워크스페이스 크레이트와 오래된 아티팩트를 자동으로 정리해 캐시 크기를 최소화할 수 있습니다.

```yaml
name: Rust CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

env:
  CARGO_TERM_COLOR: always
  RUSTFLAGS: "-Dwarnings"

jobs:
  check:
    name: Fmt, Clippy & Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust toolchain
        uses: dtolnay/rust-toolchain@stable
        with:
          components: rustfmt, clippy

      - name: Cache Cargo registry and target
        uses: Swatinem/rust-cache@v2

      - name: Check formatting
        run: cargo fmt --all -- --check

      - name: Run Clippy
        run: cargo clippy --all-targets --all-features -- -D warnings

      - name: Run tests
        run: cargo test --locked --all-features
```

테스트 개수가 많아 `cargo test`가 느린 프로젝트라면 `taiki-e/install-action@nextest`로 `cargo-nextest`를 설치해 병렬 프로세스로 테스트를 실행하는 것도 효과적입니다.

---

## 12.8 C++ CI 파이프라인

C++ 프로젝트는 OS별 컴파일러·표준 라이브러리 차이가 크므로 **CMake + Ninja + `ccache`** 조합으로 빌드 속도를 확보하고, Linux/Windows/macOS 매트릭스로 이식성을 검증하는 패턴이 일반적입니다.

```yaml
name: C++ CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    name: Build & Test (${{ matrix.name }})
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        include:
          - name: Ubuntu GCC
            os: ubuntu-latest
            build_type: Release
          - name: Ubuntu Clang
            os: ubuntu-latest
            build_type: Debug
            cc: clang
            cxx: clang++
          - name: macOS Clang
            os: macos-latest
            build_type: Release
    steps:
      - uses: actions/checkout@v4

      - name: Install build tools (Ubuntu)
        if: runner.os == 'Linux'
        run: |
          sudo apt-get update
          sudo apt-get install -y ninja-build ccache clang

      - name: Install build tools (macOS)
        if: runner.os == 'macOS'
        run: brew install ninja ccache

      - name: Setup ccache
        uses: hendrikmuhs/ccache-action@v1.2
        with:
          key: ${{ matrix.name }}-${{ matrix.build_type }}

      - name: Configure CMake
        env:
          CC: ${{ matrix.cc }}
          CXX: ${{ matrix.cxx }}
        run: |
          cmake -S . -B build -G Ninja \
            -DCMAKE_BUILD_TYPE=${{ matrix.build_type }} \
            -DCMAKE_C_COMPILER_LAUNCHER=ccache \
            -DCMAKE_CXX_COMPILER_LAUNCHER=ccache

      - name: Build
        run: cmake --build build --parallel

      - name: Run CTest
        run: ctest --test-dir build --output-on-failure
```

---

## 12.9 실전 안티패턴과 체크리스트

| 흔한 실수 | 문제점 | 권장 대안 |
| :--- | :--- | :--- |
| 락파일 무시 설치 (`npm install`, `pip install -r` 무버전) | 로컬과 CI에서 다른 버전이 설치됨 | `npm ci`, `pnpm --frozen-lockfile`, `uv sync --frozen`, `cargo test --locked` |
| 런타임 버전 미고정 (`node-version: 'latest'`) | 메이저 업데이트 날 예고 없이 CI 깨짐 | `.nvmrc`, `.python-version`, `go.mod` 등 버전 파일 참조 |
| `target/` 전체를 단순 `actions/cache`로 저장 | 캐시가 수 GB로 불어나 복원 시간이 빌드보다 길어짐 | `Swatinem/rust-cache@v2`, `gradle/actions/setup-gradle@v4` 등 생태계 전용 캐시 사용 |
| 실패 시 리포트 업로드 누락 | 테스트 실패 원인을 아티팩트에서 못 봄 | 업로드 Step에 `if: ${{ !cancelled() }}` 지정 |

---

## 요약

- 언어별 CI는 **Checkout → 툴체인 → 락파일 기반 캐시/설치 → 정적 분석 → 빌드/테스트 → 리포트 업로드**의 6단계 구조를 공유합니다.
- Python(`uv` + `ruff`), Node.js(`pnpm` + `setup-node`), Java(`setup-java` + `setup-gradle`), .NET(`setup-dotnet` + `--locked-mode`), Go(`setup-go` + `golangci-lint`), Rust(`dtolnay/rust-toolchain` + `Swatinem/rust-cache`), C++(CMake + Ninja + `ccache`) 등 각 생태계의 최신 도구를 활용하면 설정은 짧아지고 캐시 효율은 크게 올라갑니다.
- 테스트 실패 시에도 리포트를 남기려면 `if: ${{ !cancelled() }}` 조건을 잊지 마세요.

---

## 연습문제

1. **Python 매트릭스 확장**: 12.2절의 Python 워크플로에서 `lint-and-typecheck`는 Python 3.12 한 번만 실행하고, `test` Job은 `ubuntu-latest`와 `macos-latest` × Python 3.11/3.12 조합으로 확장하되 `main` 브랜치가 아니면 `macos-latest`는 생략하도록 조건을 작성해 보세요.
2. **Node.js 워크스페이스 최적화**: 모노레포 환경에서 `pnpm install --frozen-lockfile` 이후 `lint`, `typecheck`, `test`를 병렬 Job으로 분리할 때 캐시 히트율을 극대화하는 방법을 설계하고 YAML을 작성해 보세요.
3. **Go 커버리지 임계값 검증**: `go tool cover -func=coverage.out`의 총 커버리지가 80% 미만일 때 CI를 실패시키는 Bash 스텝을 12.6절 워크플로에 추가해 보세요.
4. **Java 통합 테스트 분리**: 빠른 단위 테스트(`*Test`)는 매 PR마다, 느린 Testcontainers 통합 테스트(`*IT`)는 `main` 브랜치 푸시 또는 `integration-test` 라벨이 붙은 PR에서만 실행하도록 Gradle/워크플로를 분리해 보세요.

---

[◀ 이전: 11장. 커스텀 액션 개발](ch11-커스텀액션개발.md) | [📖 목차](00-목차.md) | [다음: 13장. Docker 빌드와 GHCR 배포 ▶](ch13-Docker빌드와GHCR배포.md)
