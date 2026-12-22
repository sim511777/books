# 16장. 명령행 인자 파싱(getopts)과 로깅

📖 [◀ 이전: 15장. 방어적 Bash 스크립팅(set -euo pipefail)](ch15-방어적Bash스크립팅.md) | [목차](00-목차.md) | [다음: 17장. 디버깅, ShellCheck와 테스트(bats) ▶](ch17-디버깅ShellCheck와bats.md)

---

스크립트를 나 혼자 몇 번 쓰고 버릴 때는 코드 안쪽에 경로와 설정값을 하드코딩해도 큰 문제가 되지 않습니다. 하지만 팀원과 공유하거나 CI/CD 파이프라인, 크론(cron) 작업에서 재사용하려면 실행 시점에 옵션을 바꿔 줄 수 있어야 합니다. 동시에 실행 중 무엇이 일어났는지 추적할 수 있는 체계적인 로그가 있어야 장애가 발생했을 때 원인을 빠르게 찾을 수 있습니다.

이 장에서는 Bash에서 명령행 인자를 안전하게 다루는 기본 기법부터 내장 명령 `getopts`를 활용한 표준 짧은 옵션 파싱, 긴 옵션(`--verbose`, `--output`)을 지원하는 `while` + `case` 패턴, 도움말(`usage`) 함수 작성법, 그리고 로그 레벨·타임스탬프·색상 출력·파일 기록까지 갖춘 실무형 로깅 시스템 구축 방법을 살펴봅니다.

## 16.1 위치 매개변수와 shift 기초 복습

스크립트에 전달된 명령행 인자는 `$1`, `$2`, ... 같은 위치 매개변수(positional parameter)로 들어옵니다. 옵션 파싱을 본격적으로 다루기 전에 핵심 특수 변수와 `shift`의 동작을 정리해 두겠습니다.

| 변수/명령 | 의미 | 비고 |
| --- | --- | --- |
| `$0` | 실행된 스크립트 이름(경로 포함 가능) | `basename "$0"`으로 파일명만 추출 |
| `$1`, `$2`, ... | 첫 번째, 두 번째 인자 | 10번째 이상은 `${10}`처럼 중괄호 필수 |
| `$#` | 전달된 전체 인자의 개수 | 인자 검증 및 반복 조건에 활용 |
| `"$@"` | 모든 인자를 개별 단어로 보존 | 공백이 포함된 인자를 안전하게 유지 |
| `"$*"` | 모든 인자를 `IFS` 첫 문자로 결합한 단일 문자열 | 출력·로깅용으로 주로 사용 |
| `shift [n]` | 위치 매개변수를 왼쪽으로 `n`칸 이동(기본 1) | `$#`이 `n`만큼 줄어듦 |

다음 예제는 `shift`를 사용해 인자를 하나씩 소비하는 기본 동작을 보여 줍니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "처음 인자 개수: $#"
while [[ $# -gt 0 ]]; do
    printf "현재 \$1 = '%s' (남은 개수: %d)\n" "$1" "$#"
    shift
done
```

실행 결과는 다음과 같습니다.

```text
$ bash shift_demo.sh alpha "beta gamma" delta
처음 인자 개수: 3
현재 $1 = 'alpha' (남은 개수: 3)
현재 $1 = 'beta gamma' (남은 개수: 2)
현재 $1 = 'delta' (남은 개수: 1)
```

`"$1"`처럼 큰따옴표로 감싸 두었기 때문에 `"beta gamma"`가 쪼개지지 않고 하나의 인자로 처리됩니다.

> **주의**: `$#`이 `0`일 때 `shift`를 호출하면 0이 아닌 종료 코드를 반환하며, `set -e`가 켜져 있다면 스크립트가 즉시 종료됩니다. 항상 `while [[ $# -gt 0 ]]`처럼 남은 인자 개수를 확인한 뒤 `shift`를 호출하세요.

## 16.2 getopts로 짧은 옵션 파싱하기

`getopts`는 POSIX 표준이자 Bash 내장 명령으로, `-v`, `-h`, `-o out.txt` 같은 짧은 옵션(short option)을 안정적으로 파싱합니다. 외부 명령 `getopt`(GNU/BSD 간 동작 차이가 있음)와 달리 이식성이 높고 공백이 포함된 인자도 별도의 복잡한 처리 없이 다룰 수 있습니다.

### 기본 문법과 콜론(`:`)의 의미

`getopts`의 기본 형태는 다음과 같습니다.

```bash
getopts optstring name
```

- `optstring`: 허용할 옵션 문자 목록입니다.
  - 문자 뒤에 `:`가 있으면 **인자가 필수인 옵션**입니다. (예: `o:`는 `-o value` 또는 `-ovalue`를 요구)
  - 문자열 맨 앞에 `:`를 붙이면 **무음 오류 모드(silent error mode)**가 활성화됩니다. Bash가 기본 오류 메시지를 stdout/stderr에 마음대로 찍는 대신 스크립트가 `?`와 `:` 케이스를 직접 처리할 수 있습니다.
- `name`: 파싱된 현재 옵션 문자가 저장되는 변수입니다.

`getopts`와 함께 쓰이는 특수 변수는 세 가지입니다.

| 변수 | 역할 |
| --- | --- |
| `OPTIND` | 다음에 처리할 인자의 인덱스(초기값 `1`) |
| `OPTARG` | 현재 옵션에 전달된 인자 값(무음 모드에서 오류 발생 시 문제가 된 옵션 문자) |
| `OPTERR` | 기본값 `1`. `optstring`이 `:`로 시작하지 않을 때 오류 출력 여부를 제어 |

> **참고**: 함수 안에서 `getopts`를 여러 번 호출할 때는 반드시 `local OPTIND=1 OPTARG`로 초기화해야 합니다. `OPTIND`가 전역 상태로 남아 있으면 두 번째 함수 호출에서 옵션을 건너뛰는 버그가 발생합니다.

### 실전 getopts 예제

`-h`(도움말), `-v`(상세 출력), `-n <횟수>`, `-o <출력파일>` 옵션을 처리하고, 옵션 뒤에 오는 위치 인자(대상 파일 목록)까지 분리하는 예제입니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
    cat <<EOF
사용법: $(basename "$0") [옵션] <파일...>

옵션:
  -h          도움말을 출력하고 종료합니다.
  -v          상세 로그(verbose)를 출력합니다.
  -n COUNT    반복 횟수를 지정합니다. (기본값: 1)
  -o FILE     결과를 저장할 파일 경로를 지정합니다.
EOF
}

verbose=false
count=1
output_file=""

while getopts ":hvn:o:" opt; do
    case "$opt" in
        h)
            usage
            exit 0
            ;;
        v)
            verbose=true
            ;;
        n)
            count="$OPTARG"
            ;;
        o)
            output_file="$OPTARG"
            ;;
        :)
            echo "오류: -${OPTARG} 옵션은 인자가 필요합니다." >&2
            usage >&2
            exit 1
            ;;
        \?)
            echo "오류: 알 수 없는 옵션 -${OPTARG}" >&2
            usage >&2
            exit 1
            ;;
    esac
done

# 이미 파싱한 옵션들을 제거하고 위치 인자만 남김
shift $((OPTIND - 1))

if [[ ! "$count" =~ ^[1-9][0-9]*$ ]]; then
    echo "오류: -n 값은 양의 정수여야 합니다: '$count'" >&2
    exit 1
fi

if [[ $# -eq 0 ]]; then
    echo "오류: 처리할 파일을 하나 이상 지정하세요." >&2
    usage >&2
    exit 1
fi

echo "verbose=$verbose, count=$count, output_file='${output_file:-<표준출력>}'"
printf "대상 파일: %s\n" "$@"
```

실행해 보면 다음과 같이 묶음 옵션(`-vn 3`)과 `--` 구분자(옵션 종료 표시)까지 자연스럽게 처리됩니다.

```text
$ bash parse_getopts.sh -vn 3 -o result.txt file1.log "my file 2.log"
verbose=true, count=3, output_file='result.txt'
대상 파일: file1.log
대상 파일: my file 2.log

$ bash parse_getopts.sh -x
오류: 알 수 없는 옵션 -x
사용법: parse_getopts.sh [옵션] <파일...>
...
```

### getopts의 한계

`getopts`는 매우 믿음직하지만 두 가지 명확한 한계가 있습니다.

1. `--help`, `--output` 같은 **긴 옵션(long option)**을 기본 지원하지 않습니다.
2. 옵션과 위치 인자가 섞여 있을 때(예: `script.sh file1 -v`), 첫 번째 위치 인자(`file1`)를 만나는 순간 파싱을 멈춥니다.

## 16.3 긴 옵션(--flag, --key=value) 파싱 패턴

현대적인 CLI 도구는 `-v`와 `--verbose`, `-o file`과 `--output file` 및 `--output=file`을 모두 지원하는 것이 일반적입니다. `while [[ $# -gt 0 ]]`와 `case` 문을 조합하면 외부 도구에 의존하지 않고도 깔끔하고 이식성 높은 파서를 작성할 수 있습니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

verbose=false
dry_run=false
output_file=""
env_name="staging"
declare -a positional=()

usage() {
    cat <<EOF
사용법: $(basename "$0") [옵션] [--] <대상...>

옵션:
  -h, --help            도움말 출력
  -v, --verbose         상세 로그 출력
      --dry-run         실제 변경 없이 실행 계획만 출력
  -e, --env ENV         대상 환경 지정 (기본값: staging)
  -o, --output FILE     출력 파일 경로 지정
EOF
}

require_value() {
    local opt_name="$1"
    local remaining="$2"
    if [[ "$remaining" -lt 2 ]]; then
        echo "오류: ${opt_name} 옵션에 값이 필요합니다." >&2
        exit 1
    fi
}

while [[ $# -gt 0 ]]; do
    case "$1" in
        -h|--help)
            usage
            exit 0
            ;;
        -v|--verbose)
            verbose=true
            shift
            ;;
        --dry-run)
            dry_run=true
            shift
            ;;
        -e|--env)
            require_value "$1" "$#"
            env_name="$2"
            shift 2
            ;;
        --env=*)
            env_name="${1#*=}"
            shift
            ;;
        -o|--output)
            require_value "$1" "$#"
            output_file="$2"
            shift 2
            ;;
        --output=*)
            output_file="${1#*=}"
            shift
            ;;
        --)
            shift
            positional+=("$@")
            break
            ;;
        -*)
            echo "오류: 알 수 없는 옵션입니다: $1" >&2
            usage >&2
            exit 1
            ;;
        *)
            positional+=("$1")
            shift
            ;;
    esac
done

echo "env=$env_name verbose=$verbose dry_run=$dry_run output='${output_file:-none}'"
echo "위치 인자(${#positional[@]}개): ${positional[*]:-<없음>}"
```

이 패턴에서 주목할 부분은 다음과 같습니다.

- **`${1#*=}` 매개변수 확장**: `--output=/tmp/a.log`에서 첫 번째 `=` 왼쪽을 제거해 값만 안전하게 추출합니다. 값 안에 `=`가 또 들어가도(예: `--filter=key=val`) 앞의 하나만 잘리므로 안전합니다.
- **`require_value` 헬퍼**: `set -u`가 켜져 있을 때 `-o` 뒤에 값이 없으면 `$2` 참조에서 불친절한 `unbound variable` 오류가 나는 대신 명확한 안내 메시지를 출력합니다.
- **`--` 처리**: 하이픈(`-`)으로 시작하는 파일명(예: `-report.txt`)을 위치 인자로 넘기고 싶을 때 사용자가 `-- -report.txt`처럼 호출할 수 있도록 보장합니다.

> **팁**: `positional+=("$@")`처럼 `break`와 함께 사용하면 `--` 뒤의 모든 인자가 공백과 특수문자를 그대로 유지한 채 배열에 담깁니다.

## 16.4 옵션 검증과 환경 변수 폴백

실무 스크립트는 **기본값 → 환경 변수 → 명령행 옵션** 순서로 우선순위를 두면 로컬 개발과 CI/CD 모두에서 편하게 쓸 수 있습니다.

```bash
# 1) 기본값과 환경 변수 폴백
log_level="${APP_LOG_LEVEL:-INFO}"
timeout_sec="${APP_TIMEOUT:-30}"

# 2) 명령행 옵션으로 덮어쓰기 (위에서 설명한 파서에서 처리)
# ...

# 3) 허용값 검증
case "$log_level" in
    DEBUG|INFO|WARN|ERROR) ;;
    *)
        echo "오류: 지원하지 않는 로그 레벨입니다: $log_level" >&2
        exit 1
        ;;
esac
```

이렇게 설계하면 크론이나 컨테이너 환경에서는 `APP_LOG_LEVEL=WARN` 환경 변수로 제어하고, 터미널에서 급하게 디버깅할 때는 `--log-level DEBUG` 옵션으로 즉시 덮어쓸 수 있습니다.

## 16.5 체계적인 로깅 시스템 설계

단순한 `echo "작업 시작"`은 스크립트 규모가 커지거나 백그라운드에서 실행될 때 곧 한계에 부딪힙니다. 좋은 로깅 함수는 다음 요소를 갖추어야 합니다.

1. **표준 오류(`stderr`)로 출력**: 정상 데이터 출력(`stdout`)과 로그 메시지를 분리해야 파이프라인(`script.sh | jq`)이 망가지지 않습니다.
2. **ISO-8601 타임스탬프**: `date -u '+%Y-%m-%dT%H:%M:%SZ'`처럼 정렬 가능하고 시간대가 명확한 형식을 사용합니다.
3. **로그 레벨 필터링**: `DEBUG`, `INFO`, `WARN`, `ERROR`에 숫자를 부여해 설정한 임계치 이상만 기록합니다.
4. **터미널 감지 색상 출력**: 실제 TTY에 출력할 때만 ANSI 색상 코드를 넣고, 파일이나 파이프에 리다이렉트될 때는 순수 텍스트만 남깁니다.
5. **선택적 로그 파일 기록**: 지정된 파일이 있으면 화면과 파일 양쪽에 기록합니다.

### 재사용 가능한 Bash 로깅 라이브러리

아래 코드는 실무 스크립트에 그대로 복사하거나 `source`해서 사용할 수 있는 로깅 모듈입니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 로그 레벨 수치 매핑
declare -A LOG_LEVELS=(
    [DEBUG]=10
    [INFO]=20
    [WARN]=30
    [ERROR]=40
)

LOG_LEVEL="${LOG_LEVEL:-INFO}"
LOG_FILE="${LOG_FILE:-}"

# stderr가 터미널(TTY)이고 NO_COLOR가 없을 때만 색상 사용
_color_for_level() {
    local level="$1"
    if [[ ! -t 2 || -n "${NO_COLOR:-}" ]]; then
        return 0
    fi
    case "$level" in
        DEBUG) printf '\033[36m' ;; # 시안
        INFO)  printf '\033[32m' ;; # 초록
        WARN)  printf '\033[33m' ;; # 노랑
        ERROR) printf '\033[31m' ;; # 빨강
    esac
}

_color_reset() {
    if [[ -t 2 && -z "${NO_COLOR:-}" ]]; then
        printf '\033[0m'
    fi
}

log_msg() {
    local level="$1"
    shift
    local message="$*"

    local current_num="${LOG_LEVELS[${LOG_LEVEL}]:-20}"
    local msg_num="${LOG_LEVELS[${level}]:-20}"

    # 설정된 레벨보다 낮으면 출력하지 않음
    if (( msg_num < current_num )); then
        return 0
    fi

    local ts
    ts="$(date '+%Y-%m-%d %H:%M:%S')"
    local plain_line="[${ts}] [${level}] ${message}"

    # 콘솔 출력(stderr)
    printf '%s%s%s\n' "$(_color_for_level "$level")" "$plain_line" "$(_color_reset)" >&2

    # 로그 파일 출력(색상 코드 제거)
    if [[ -n "$LOG_FILE" ]]; then
        printf '%s\n' "$plain_line" >> "$LOG_FILE"
    fi
}

log_debug() { log_msg DEBUG "$@"; }
log_info()  { log_msg INFO "$@"; }
log_warn()  { log_msg WARN "$@"; }
log_error() { log_msg ERROR "$@"; }
die()       { log_error "$@"; exit 1; }
```

사용 예시는 다음과 같습니다.

```bash
LOG_LEVEL="DEBUG"
LOG_FILE="/tmp/deploy.log"

log_debug "설정 파일 로드 시도: config.env"
log_info "배포 작업을 시작합니다."
log_warn "디스크 여유 공간이 15% 미만입니다."
log_error "원격 서버 연결에 실패했습니다."
```

```text
[2026-12-22 20:55:01] [DEBUG] 설정 파일 로드 시도: config.env
[2026-12-22 20:55:01] [INFO] 배포 작업을 시작합니다.
[2026-12-22 20:55:01] [WARN] 디스크 여유 공간이 15% 미만입니다.
[2026-12-22 20:55:01] [ERROR] 원격 서버 연결에 실패했습니다.
```

> **참고**: `[[ -t 2 ]]`는 파일 디스크립터 `2`(`stderr`)가 터미널에 연결되어 있는지 확인합니다. 또한 `NO_COLOR` 환경 변수를 존중하면 접근성을 중시하는 사용자나 CI 환경에서 불필요한 이스케이프 시퀀스를 깔끔하게 끌 수 있습니다.

### 로그 파일 로테이션과 exec 활용

장기 실행되거나 크론으로 매일 실행되는 스크립트에서는 전체 `stdout`/`stderr`를 `exec` 리다이렉션으로 로그 파일에 연결할 수도 있습니다.

```bash
log_file="/var/log/myjob.log"
# 이후 모든 stdout, stderr를 로그 파일과 화면(또는 로그 파일만)으로 보냄
exec >> "$log_file" 2>&1
```

다만 로그 파일이 무한히 커지는 것을 막으려면 크론 환경에서는 `logrotate` 설정을 함께 두거나, 파일 크기가 일정 기준(예: 10MB)을 넘으면 이전 파일로 회전하는 로직을 추가해야 합니다. 시스템 로그 데몬과 통합하고 싶다면 `logger` 명령을 사용해 `journald`/`syslog`에 직접 기록하는 것도 좋은 방법입니다.

```bash
# syslog에 태그와 우선순위를 지정해 기록
logger -t "my-backup-job" -p user.notice "백업이 정상적으로 완료되었습니다."
```

## 16.6 인자 파싱과 로깅을 결합한 템플릿

지금까지 배운 요소를 조합하면 새 자동화 스크립트를 만들 때 바로 출발점으로 삼을 수 있는 깔끔한 뼈대가 완성됩니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

# 기본 설정
LOG_LEVEL="INFO"
LOG_FILE=""
DRY_RUN=false
declare -a TARGETS=()

usage() {
    cat <<EOF
사용법: $(basename "$0") [옵션] <대상...>

옵션:
  -h, --help          도움말 출력
  -v, --verbose       DEBUG 로그 출력
  -q, --quiet         WARN 이상 로그만 출력
      --log-file FILE 로그를 지정한 파일에도 기록
      --dry-run       실제 변경 없이 계획만 출력
EOF
}

log_msg() {
    local level="$1"
    shift
    local ts level_num cur_num
    declare -A levels=([DEBUG]=10 [INFO]=20 [WARN]=30 [ERROR]=40)
    level_num="${levels[$level]}"
    cur_num="${levels[$LOG_LEVEL]:-20}"
    (( level_num < cur_num )) && return 0

    ts="$(date '+%Y-%m-%d %H:%M:%S')"
    local line="[${ts}] [${level}] $*"
    printf '%s\n' "$line" >&2
    if [[ -n "$LOG_FILE" ]]; then
        printf '%s\n' "$line" >> "$LOG_FILE"
    fi
}

parse_args() {
    while [[ $# -gt 0 ]]; do
        case "$1" in
            -h|--help) usage; exit 0 ;;
            -v|--verbose) LOG_LEVEL="DEBUG"; shift ;;
            -q|--quiet) LOG_LEVEL="WARN"; shift ;;
            --log-file)
                [[ $# -ge 2 ]] || { echo "오류: --log-file 값이 필요합니다." >&2; exit 1; }
                LOG_FILE="$2"; shift 2 ;;
            --log-file=*) LOG_FILE="${1#*=}"; shift ;;
            --dry-run) DRY_RUN=true; shift ;;
            --) shift; TARGETS+=("$@"); break ;;
            -*) echo "오류: 알 수 없는 옵션: $1" >&2; usage >&2; exit 1 ;;
            *) TARGETS+=("$1"); shift ;;
        esac
    done
}

main() {
    parse_args "$@"
    if [[ ${#TARGETS[@]} -eq 0 ]]; then
        log_msg ERROR "처리할 대상을 하나 이상 지정하세요."
        usage >&2
        exit 1
    fi

    log_msg DEBUG "DRY_RUN=$DRY_RUN LOG_LEVEL=$LOG_LEVEL"
    local target
    for target in "${TARGETS[@]}"; do
        if [[ "$DRY_RUN" == true ]]; then
            log_msg INFO "[DRY-RUN] 처리 예정: $target"
        else
            log_msg INFO "처리 중: $target"
        fi
    done
    log_msg INFO "모든 작업이 완료되었습니다."
}

main "$@"
```

`main "$@"` 패턴을 사용하면 전역 스코프가 깔끔하게 유지되고, 스크립트 맨 아래에 실행 진입점이 있어 코드를 위에서 아래로 읽기 쉬워집니다.

> **주의**: 위 예제에서 `(( level_num < cur_num )) && return 0`은 `set -e` 아래에서 마지막 문장이 아니라 **다음 문장으로 이어지지 않는 조건식**이므로, `level_num >= cur_num`일 때 산술 평가 `(( ... ))`가 거짓(종료 코드 1)을 반환해도 `&&`의 좌변이기 때문에 `set -e`가 스크립트를 죽이지 않습니다. 단, 함수의 마지막 줄에 두는 것은 피하고 항상 `if` 블록을 쓰는 편이 더 안전하고 읽기 쉽습니다.

## 요약

- `shift`와 `"$@"`를 활용하면 공백이나 특수문자가 포함된 명령행 인자도 안전하게 순회할 수 있습니다.
- 내장 `getopts`는 짧은 옵션 파싱에 최적화되어 있으며, `optstring` 맨 앞에 `:`를 붙이면 무음 오류 모드로 직접 오류 메시지를 제어할 수 있습니다. 함수 안에서 사용할 때는 `local OPTIND=1 OPTARG`로 초기화합니다.
- 긴 옵션(`--verbose`, `--output=file`)과 옵션·위치 인자 혼재를 지원해야 한다면 `while [[ $# -gt 0 ]]`와 `case` 조합에 `--` 구분자 처리를 더하는 패턴을 사용합니다.
- 로그는 반드시 `stderr`로 출력해 파이프라인을 보호하고, 타임스탬프·로그 레벨·TTY 색상 감지(`-t 2`)·파일 기록 기능을 갖추어 운영 환경에서의 추적성을 높입니다.
- 모든 로직을 `parse_args`와 `main "$@"`로 구조화하면 유지보수성과 재사용성이 크게 향상됩니다.

## 연습문제

1. `getopts`를 사용해 `-a`(덧셈), `-m`(곱셈), `-n <숫자>` 옵션을 받아 결과를 출력하는 계산기 스크립트를 작성해 보세요. `-a`와 `-m`을 동시에 지정하면 오류 메시지를 `stderr`에 출력하고 종료 코드 `1`로 종료해야 합니다.
2. 본문의 긴 옵션 파싱 예제에 `--format json|text` 옵션을 추가하고, `json`이나 `text` 외의 값이 들어오면 오류와 함께 도움말을 출력하도록 수정해 보세요.
3. 로깅 함수 `log_msg`를 확장해 `LOG_FORMAT=json`일 때 `{"ts":"...","level":"...","msg":"..."}` 형태로 출력하도록 구현해 보세요. (메시지 안에 큰따옴표가 들어갈 경우의 간단한 이스케이프도 고려해 보세요.)
4. 함수 `demo_getopts` 내부에서 `getopts`를 호출할 때 `local OPTIND=1`을 넣은 경우와 뺀 경우를 비교하는 테스트 스크립트를 만들고, 같은 함수를 두 번 호출했을 때 어떤 차이가 생기는지 확인해 보세요.
5. `dry_run` 플래그를 이용해 지정한 디렉터리 내 `.tmp` 파일을 삭제(실제 모드)하거나 삭제 대상 목록만 로그로 남기는(`--dry-run` 모드) 정리 스크립트를 작성해 보세요.

---

📖 [◀ 이전: 15장. 방어적 Bash 스크립팅(set -euo pipefail)](ch15-방어적Bash스크립팅.md) | [목차](00-목차.md) | [다음: 17장. 디버깅, ShellCheck와 테스트(bats) ▶](ch17-디버깅ShellCheck와bats.md)
