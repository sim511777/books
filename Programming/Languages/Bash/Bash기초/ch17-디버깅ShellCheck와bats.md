# 17장. 디버깅, ShellCheck와 테스트(bats)

📖 [◀ 이전: 16장. 명령행 인자 파싱(getopts)과 로깅](ch16-인자파싱getopts와로깅.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 로그 분석·백업 자동화 스크립트 ▶](ch18-실전프로젝트백업자동화.md)

---

Bash 스크립트는 컴파일 단계가 없기 때문에 문법 오류나 오타, 따옴표 누락 같은 실수가 런타임에, 그것도 운영 서버에서 뒤늦게 드러나는 경우가 많습니다. 게다가 셸 특유의 단어 분리(word splitting)와 글로빙 규칙 때문에 코드를 눈으로만 훑어서는 숨어 있는 버그를 놓치기 쉽습니다.

이 장에서는 Bash 스크립트의 품질을 체계적으로 끌어올리는 세 가지 기둥을 다룹니다. 첫째, `bash -n`, `set -x`, `PS4`를 이용한 **디버깅**, 둘째, 정적 분석기 **ShellCheck**로 잠재적 버그를 미리 잡아내는 방법, 셋째, **bats-core**로 자동화된 단위·통합 테스트를 작성해 리팩토링 후에도 동작을 보증하는 방법입니다.

## 17.1 Bash 디버깅의 기본 도구

Bash는 별도의 IDE나 디버거 없이도 실행 과정을 투명하게 들여다볼 수 있는 내장 옵션을 제공합니다.

| 옵션 | 실행 방식 | 역할 |
| --- | --- | --- |
| `-n` (`noexec`) | `bash -n script.sh` | 실행하지 않고 문법 오류만 검사 |
| `-x` (`xtrace`) | `bash -x script.sh` | 각 명령을 확장된 형태로 실행 직전에 `stderr`에 출력 |
| `-v` (`verbose`) | `bash -v script.sh` | 스크립트에서 읽은 원본 줄을 그대로 출력 |
| `-u` (`nounset`) | `set -u` | 미정의 변수 참조를 즉시 오류로 처리 |

### 문법 검사: bash -n

스크립트를 수정한 뒤 실행하기 전에 가장 먼저 할 일은 문법 검사입니다.

```bash
bash -n deploy.sh
```

아무 출력도 없고 종료 코드가 `0`이면 기본 문법(짝이 맞지 않는 `if`/`fi`, 따옴표 누락, 중괄호 오류 등)에는 문제가 없다는 뜻입니다. 다만 `-n`은 명령 이름 오타나 논리 오류는 잡지 못합니다.

### 실행 추적: set -x와 PS4 커스터마이징

스크립트가 예상과 다른 분기로 빠지거나 변수 값이 이상할 때는 `set -x`가 가장 강력한 도구입니다. 전체 스크립트에 `-x`를 적용하면 로그가 너무 길어질 수 있으므로 의심되는 구간만 감싸는 것도 좋습니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 파일명, 줄 번호, 함수명, 현재 타임스탬프를 추적 접두사로 설정
export PS4='+[${EPOCHREALTIME:-$SECONDS}] ${BASH_SOURCE[0]}:${LINENO}:${FUNCNAME[0]:-main}(): '

calculate_total() {
    local price="$1"
    local qty="$2"
    set -x
    local total=$((price * qty))
    set +x
    echo "$total"
}

result="$(calculate_total 1200 3)"
echo "합계: $result"
```

실행하면 `set -x`와 `set +x` 사이에서만 확장된 명령이 추적됩니다.

```text
+[1734868800.123456] trace_demo.sh:10:calculate_total(): local total=3600
+[1734868800.123501] trace_demo.sh:11:calculate_total(): set +x
합계: 3600
```

> **참고**: Bash 5.0부터 제공되는 `EPOCHREALTIME`은 마이크로초 단위 타임스탬프를 돌려줍니다. 느린 명령 구간을 찾을 때 `PS4`에 넣어 두면 별도의 프로파일러 없이도 병목을 바로 찾을 수 있습니다.

### trace 로그를 파일로 분리하기

`set -x` 출력은 기본적으로 `stderr`로 섞여 나옵니다. Bash 4.1 이상에서는 `BASH_XTRACEFD` 변수를 이용해 추적 로그만 별도의 파일 디스크립터로 빼낼 수 있습니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

exec {trace_fd}>/tmp/script_trace.log
BASH_XTRACEFD="$trace_fd"
set -x

echo "일반 출력"
echo "오류 출력" >&2
```

이렇게 하면 터미널 화면에는 깔끔한 프로그램 출력만 남고, 상세한 실행 이력은 `/tmp/script_trace.log`에 저장됩니다.

> **주의**: `set -x`가 켜진 상태에서 API 토큰이나 비밀번호가 담긴 변수를 참조하면 추적 로그에 **평문으로 노출**됩니다. 민감한 값을 다루는 줄 앞에서는 반드시 `set +x`로 추적을 끄세요.

### ERR trap으로 오류 발생 지점 즉시 포착하기

어디에서 명령이 실패했는지 자동으로 찍고 싶다면 `DEBUG` 대신 `ERR` 트랩과 `set -E`(`errtrace`)를 조합합니다.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

on_error() {
    local exit_code=$?
    local line_no=$1
    local cmd=$2
    printf '[ERROR] 종료코드=%d, 줄=%d, 명령=%s\n' "$exit_code" "$line_no" "$cmd" >&2
}
trap 'on_error "$LINENO" "$BASH_COMMAND"' ERR

fail_here() {
    ls /존재하지_않는_경로
}

fail_here
```

실행하면 실패한 줄 번호와 문제의 명령어가 즉시 출력되어 디버깅 시간이 크게 줄어듭니다.

## 17.2 ShellCheck로 정적 분석하기

**ShellCheck**는 Bash/POSIX 셸 스크립트 전용 정적 분석 도구입니다. 스크립트를 실제로 실행하지 않고도 따옴표 누락, 잘못된 테스트 구문, 불필요한 서브셸, 이식성 문제 등을 정확하게 찾아내고 해결 방법까지 알려 줍니다.

### 설치 및 기본 실행

운영체제에 맞는 패키지 관리자로 설치할 수 있습니다.

```bash
# Ubuntu / Debian / WSL
sudo apt-get update && sudo apt-get install -y shellcheck

# macOS (Homebrew)
brew install shellcheck

# 버전 확인
shellcheck --version
```

검사는 파일 경로만 넘기면 끝납니다.

```bash
shellcheck my_script.sh
```

CI/CD에서는 여러 스크립트를 한꺼번에 검사하고 심각도 기준을 지정할 수 있습니다.

```bash
# warning 이상만 실패 처리, 외부 source 파일 자동 추적(-x)
shellcheck -x -S warning scripts/*.sh
```

### 자주 만나는 ShellCheck 경고 코드

실무에서 가장 빈번하게 마주치는 대표 코드들을 표로 정리했습니다.

| 코드 | 내용 | 위험도 | 해결 방법 |
| --- | --- | --- | --- |
| `SC2086` | 변수 확장 시 큰따옴표 누락 | 높음 | `$var` 대신 `"$var"` 사용 |
| `SC2046` | 명령어 치환 시 큰따옴표 누락 | 높음 | `$(cmd)` 대신 `"$(cmd)"` 또는 배열 사용 |
| `SC2155` | `local var=$(cmd)` 동시 선언·할당 | 중간 | `local var; var=$(cmd)`로 분리해 종료 코드 보존 |
| `SC2034` | 선언만 되고 사용되지 않은 변수 | 낮음 | 오타 확인 또는 불필요한 변수 제거 |
| `SC2164` | `cd` 실패 시 처리 없음 | 높음 | `cd dir \|\| exit 1`로 실패 대응 |
| `SC2012` | `ls` 결과를 파싱하려는 시도 | 중간 | 글로빙(`for f in *.log`) 또는 `find` 사용 |
| `SC2064` | `trap` 문자열이 등록 시점에 확장됨 | 중간 | 큰따옴표 대신 작은따옴표로 지연 평가 |

다음은 흔한 버그가 잔뜩 들어 있는 스크립트와 `shellcheck`를 통과하도록 고친 버전입니다.

```bash
# 나쁜 예: SC2164, SC2086, SC2155, SC2064 위반
#!/usr/bin/env bash
tmpfile=/tmp/work.tmp
trap "rm -f $tmpfile" EXIT
cd $1
local_count=$(ls *.log | wc -l)
echo $local_count
```

```bash
# 좋은 예: ShellCheck 경고 0건
#!/usr/bin/env bash
set -euo pipefail

target_dir="${1:?디렉터리 경로를 지정하세요.}"
tmpfile="$(mktemp)"
trap 'rm -f "$tmpfile"' EXIT

cd "$target_dir" || exit 1
shopt -s nullglob
logs=(*.log)
printf '%d\n' "${#logs[@]}"
```

### 의도적인 예외 처리와 .shellcheckrc

정말로 의도된 동작(예: 의도적인 단어 분리나 외부에서 `source`되는 파일)이라면 주석으로 **특정 코드만** 좁게 무시합니다.

```bash
# shellcheck source=lib/logging.sh
source "${SCRIPT_DIR}/lib/logging.sh"

# 특정 한 줄만 무시하고 이유를 주석으로 남김
# shellcheck disable=SC2086 # 공백 구분 플래그 문자열을 의도적으로 확장
my_cmd $EXTRA_FLAGS
```

프로젝트 루트에 `.shellcheckrc` 파일을 두면 팀 전체에 같은 규칙을 적용할 수 있습니다.

```ini
# .shellcheckrc
shell=bash
enable=quote-safe-variables,require-variable-braces
external-sources=true
```

## 17.3 bats-core로 자동화 테스트 작성하기

정적 분석이 문법과 패턴을 잡아 준다면, **테스트**는 스크립트가 실제 입력을 받았을 때 의도한 출력과 종료 코드를 반환하는지 검증합니다. **bats-core**(Bash Automated Testing System)는 TAP(Test Anything Protocol) 호환 Bash 테스트 프레임워크로, 문법이 단순하고 GitHub Actions 같은 CI에 쉽게 붙일 수 있습니다.

### 설치

```bash
# Ubuntu / Debian / WSL
sudo apt-get install -y bats

# macOS (Homebrew)
brew install bats-core

# 버전 확인
bats --version
```

### 첫 번째 bats 테스트 파일

예를 들어 이름에서 공백을 밑줄로 바꾸고 소문자로 정규화하는 `slugify.sh` 스크립트가 있다고 가정해 보겠습니다.

```bash
#!/usr/bin/env bash
# slugify.sh
set -euo pipefail

if [[ $# -lt 1 ]]; then
    echo "사용법: slugify.sh <문자열>" >&2
    exit 1
fi

input="$1"
# 앞뒤 공백 제거, 소문자 변환, 연속 공백을 '-'로 치환
slug="$(printf '%s' "$input" | tr '[:upper:]' '[:lower:]' | sed -E 's/^[[:space:]]+//; s/[[:space:]]+$//; s/[[:space:]]+/-/g')"
printf '%s\n' "$slug"
```

이제 `test/slugify.bats` 파일을 작성해 정상 케이스와 오류 케이스를 검증합니다.

```bash
#!/usr/bin/env bats

setup() {
    # 테스트 파일 위치 기준으로 대상 스크립트 경로 계산
    SCRIPT="${BATS_TEST_DIRNAME}/../slugify.sh"
    TEST_TMPDIR="$(mktemp -d)"
}

teardown() {
    rm -rf "$TEST_TMPDIR"
}

@test "기본 문자열을 소문자 슬러그로 변환한다" {
    run bash "$SCRIPT" "Hello Bash World"
    [ "$status" -eq 0 ]
    [ "$output" = "hello-bash-world" ]
}

@test "앞뒤 공백과 연속 공백을 정리한다" {
    run bash "$SCRIPT" "   My   First   Script   "
    [ "$status" -eq 0 ]
    [ "$output" = "my-first-script" ]
}

@test "인자가 없으면 종료 코드 1과 사용법을 출력한다" {
    run bash "$SCRIPT"
    [ "$status" -eq 1 ]
    [[ "$output" == *"사용법:"* ]]
}

@test "개별 줄 검증(lines 배열)이 동작한다" {
    run bash -c "printf 'first\nsecond\n'"
    [ "$status" -eq 0 ]
    [ "${lines[0]}" = "first" ]
    [ "${lines[1]}" = "second" ]
    [ "${#lines[@]}" -eq 2 ]
}
```

### bats 핵심 기능 정리

| 기능 | 설명 |
| --- | --- |
| `setup()` / `teardown()` | 각 `@test` 실행 전후에 자동으로 실행되어 격리된 임시 환경을 준비·정리 |
| `run <명령>` | 명령이 실패해도 테스트를 중단시키지 않고 결과를 `$status`, `$output`, `${lines[@]}`에 저장 |
| `$status` | `run`으로 실행한 명령의 종료 코드 |
| `$output` | `stdout`과 `stderr`를 합친 전체 출력 문자열(bats 1.5+에서는 `run --separate-stderr`로 `$stderr` 분리 가능) |
| `${BATS_TEST_DIRNAME}` | 현재 `.bats` 파일이 들어 있는 디렉터리 경로 |
| `skip "이유"` | 특정 환경 조건이 맞지 않을 때 테스트를 건너뜀 |

테스트 실행 결과는 다음과 같습니다.

```text
$ bats test/slugify.bats
slugify.bats
 ✓ 기본 문자열을 소문자 슬러그로 변환한다
 ✓ 앞뒤 공백과 연속 공백을 정리한다
 ✓ 인자가 없으면 종료 코드 1과 사용법을 출력한다
 ✓ 개별 줄 검증(lines 배열)이 동작한다

4 tests, 0 failures
```

### 외부 명령을 목(Mock)으로 대체하기

백업 스크립트나 배포 스크립트는 `curl`, `rsync`, `systemctl` 같은 외부 명령을 호출합니다. 테스트 환경에서 실제로 외부 서버를 두드리는 대신, `PATH` 앞쪽에 임시 `bin` 디렉터리를 추가해 가짜 명령(stub/mock)을 심으면 안전하고 빠르게 테스트할 수 있습니다.

```bash
setup() {
    MOCK_BIN="$(mktemp -d)"
    export PATH="${MOCK_BIN}:${PATH}"

    cat > "${MOCK_BIN}/date" <<'EOF'
#!/usr/bin/env bash
echo "2026-12-22"
EOF
    chmod +x "${MOCK_BIN}/date"
}

teardown() {
    rm -rf "$MOCK_BIN"
}

@test "고정된 날짜로 백업 파일명을 생성한다" {
    run date
    [ "$status" -eq 0 ]
    [ "$output" = "2026-12-22" ]
}
```

이 기법은 날짜에 의존하는 백업 파일명, 네트워크 응답, 디스크 용량 부족 시뮬레이션까지 모두 로컬에서 재현하게 해 줍니다.

## 17.4 CI 파이프라인으로 품질 자동화하기

문법 검사, ShellCheck, bats 테스트를 GitHub Actions 워크플로 하나로 묶으면 PR이 올라올 때마다 자동으로 검증됩니다.

```yaml
# .github/workflows/bash-ci.yml
name: Bash CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: 도구 설치
        run: |
          sudo apt-get update
          sudo apt-get install -y shellcheck bats

      - name: 문법 검사 (bash -n)
        run: |
          for f in scripts/*.sh; do
            bash -n "$f"
          done

      - name: ShellCheck 정적 분석
        run: shellcheck -x -S warning scripts/*.sh

      - name: bats 단위 테스트
        run: bats test/
```

이제 누군가 따옴표를 빼먹거나 테스트를 깨뜨리는 변경을 커밋하면 머지 전에 즉시 차단됩니다.

## 요약

- `bash -n`으로 문법을 점검하고, `set -x`와 `PS4` 커스터마이징, `BASH_XTRACEFD`, `ERR` 트랩을 활용하면 실행 흐름과 오류 지점을 빠르게 추적할 수 있습니다.
- `set -x` 로그에 비밀 정보가 남지 않도록 민감한 구간에서는 반드시 `set +x`로 추적을 끄세요.
- ShellCheck는 `SC2086`, `SC2155`, `SC2164`, `SC2064` 같은 치명적인 셸 버그를 실행 전에 잡아 줍니다. 무시 주석(`# shellcheck disable=...`)은 이유와 함께 한 줄 단위로만 사용합니다.
- `bats-core`의 `run`, `$status`, `$output`, `setup`/`teardown`과 `PATH` 기반 목(mock) 기법을 조합하면 부작용 없는 자동화 테스트를 작성할 수 있습니다.
- `bash -n` → `shellcheck` → `bats` 3단계를 CI 파이프라인에 연결하면 Bash 프로젝트도 애플리케이션 코드 못지않은 안정성을 확보할 수 있습니다.

## 연습문제

1. `PS4`에 줄 번호(`LINENO`), 함수명(`FUNCNAME`), 경과 시간(`SECONDS`)이 표시되도록 설정한 뒤 재귀 또는 중첩 함수 호출을 추적하는 `set -x` 예제를 실행해 보세요.
2. 의도적으로 `SC2086`, `SC2155`, `SC2064`, `SC2164` 경고가 모두 발생하도록 15줄짜리 스크립트를 작성하고, `shellcheck` 출력 메시지를 확인한 뒤 경고 0건이 되도록 수정해 보세요.
3. 16장에서 만든 `parse_args` 스크립트에 대해 `bats` 테스트 파일을 작성해 `-h`, `--dry-run`, `--log-file=...`, 알 수 없는 옵션(`-z`), 인자 누락 케이스를 검증해 보세요.
4. `PATH` 목 기법을 사용해 `df` 명령의 가짜 출력을 돌려주게 만들고, "디스크 사용률이 90% 이상이면 경고와 함께 종료 코드 2를 반환한다"는 조건을 테스트하는 bats 테스트를 작성해 보세요.
5. `bash -n`, `shellcheck`, `bats`를 순서대로 실행하는 로컬 검증 스크립트 `scripts/check.sh`를 작성해 보세요.

---

📖 [◀ 이전: 16장. 명령행 인자 파싱(getopts)과 로깅](ch16-인자파싱getopts와로깅.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 로그 분석·백업 자동화 스크립트 ▶](ch18-실전프로젝트백업자동화.md)
