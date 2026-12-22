# 15장. 방어적 Bash 스크립팅(set -euo pipefail)

📖 [◀ 이전: 14장. 프로세스, 서브셸, 시그널과 trap](ch14-프로세스시그널과trap.md) | [목차](00-목차.md) | [다음: 16장. 명령행 인자 파싱(getopts)과 로깅 ▶](ch16-인자파싱getopts와로깅.md)

---

Bash의 기본 동작은 **"실수가 있어도 최대한 계속 진행한다"**에 가깝습니다. 대화형 터미널에서 사람이 한 줄씩 치면서 쓸 때는 편리하지만, 배포·백업·CI/CD 자동화 스크립트에서는 이 성질이 치명적인 사고로 이어집니다.

예를 들어 디렉터리 이동(`cd`)이 실패했는데도 다음 줄의 `rm -rf ./*`가 실행되어 엉뚱한 폴더가 통째로 지워지거나, 변수명에 오타가 나 빈 문자열로 확장되었는데도 스크립트가 정상 종료 코드 `0`을 반환해 버립니다.

이 장에서는 흔히 "비공식 Bash 엄격 모드(unofficial strict mode)"라고 불리는 **`set -euo pipefail`**(그리고 **`set -E`**)을 중심으로, 실패할 때 **즉시, 명확하게, 안전하게 멈추는** 방어적 스크립팅 기법과 이 옵션들이 숨기고 있는 미묘한 함정까지 깊이 다룹니다.

---

## 15.1 기본 Bash가 위험한 이유

옵션을 전혀 켜지 않은 다음 스크립트를 보겠습니다.

```bash
#!/usr/bin/env bash
# dangerous.sh (실행하지 말고 읽기만 하세요!)

target_dir="/nonexistent/build"
cd "$target_dir"           # 1) 실패하지만 스크립트는 계속 실행됨!
rm -rf "$targe_dir"/*      # 2) 변수 오타(targe_dir) -> "/*"가 됨!

curl -fsSL https://example.invalid/data.txt | gzip > out.gz
# 3) 앞의 curl이 실패해도 gzip이 성공(0)하면 전체 파이프라인이 성공으로 보임!
echo "배포 완료!"
```

이 짧은 스크립트 안에는 세 가지 폭탄이 들어 있습니다.

1. `cd "$target_dir"`가 실패해도 Bash는 오류 메시지만 출력하고 **다음 줄로 넘어갑니다.**
2. `$targe_dir`처럼 오타 난 변수를 참조해도 Bash는 조용히 **빈 문자열**로 치환합니다.
3. 파이프라인의 **종료 코드는 마지막 명령의 종료 코드**이므로, 앞쪽 `curl`이 실패해도 뒤쪽 `gzip`이 `0`을 반환하면 전체가 성공한 것처럼 보입니다.

방어적 스크립팅의 목표는 이 세 가지가 일어나는 순간 **즉시 실행을 중단하고 오류를 드러내는 것**입니다.

---

## 15.2 비공식 엄격 모드: `set -euo pipefail`

많은 현대적 Bash 스크립트 상단에는 다음 한 줄이 들어갑니다.

```bash
set -Eeuo pipefail
```

각 옵션의 정확한 의미는 다음과 같습니다.

| 옵션 | 긴 이름 | 역할 |
| --- | --- | --- |
| `set -e` | `set -o errexit` | 명령이 0이 아닌 종료 코드를 반환하면 **스크립트를 즉시 종료**합니다. |
| `set -u` | `set -o nounset` | 선언되지 않은(미정의) 변수를 참조하면 **오류를 출력하고 즉시 종료**합니다. |
| `set -o pipefail` | `pipefail` | 파이프라인 안의 명령 중 **하나라도 실패**하면, 파이프라인 전체의 종료 코드를 마지막으로 실패한 명령의 코드로 반환합니다. |
| `set -E` | `set -o errtrace` | `ERR` 트랩이 함수, 명령어 치환, 서브셸 안까지 **상속**되도록 합니다. |

간단히 동작을 확인해 보겠습니다.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "1) 정상 실행"
false | cat          # pipefail 덕분에 false의 종료 코드(1)가 전파됨
echo "2) 이 줄은 절대 실행되지 않습니다."
```

실행 결과:

```text
1) 정상 실행
```

스크립트는 종료 코드 `1`로 멈추며 `2) 이 줄은 절대 실행되지 않습니다.`는 출력되지 않습니다.

### `IFS=$'\n\t'`는 꼭 써야 할까?

오래된 블로그 글에서는 `set -euo pipefail` 바로 아래에 `IFS=$'\n\t'`를 습관적으로 넣는 예제를 자주 볼 수 있습니다. 공백이 포함된 파일명이 의도치 않게 쪼개지는 것을 줄이려는 의도입니다.

하지만 **Bash 5.x 실무에서는 모든 변수 확장을 큰따옴표(`"$var"`)로 감싸고 배열을 쓰는 것이 더 안전한 기본 원칙**입니다. `IFS`를 전역으로 바꾸면 `read -r a b <<< "one two"`처럼 공백으로 필드를 나누는 정상적인 코드까지 영향을 받을 수 있기 때문입니다. 꼭 필요한 경우에만 `IFS= read -r line`처럼 해당 명령 앞에 지역적으로 지정하는 편이 낫습니다.

---

## 15.3 `set -e`의 미묘한 함정과 예외 규칙

`set -e`는 강력하지만, POSIX/Bash 명세상 **상당히 많은 예외**가 있어 동작을 정확히 알고 써야 합니다.

### 1) `set -e`가 자동으로 꺼지는(무시되는) 위치

다음 상황에서는 명령이 실패해도 `set -e`가 스크립트를 즉시 종료시키지 않습니다.

- `if`, `elif`, `while`, `until`의 조건식 안
- `&&` 또는 `||` 리스트의 **마지막 명령을 제외한** 앞쪽 명령
- `!` 부정 연산자 뒤의 명령

```bash
set -e

if false; then
  echo "실행 안 됨"
fi

false || echo "앞이 실패해도 || 뒤가 실행되어 계속 진행"
! false
echo "여전히 정상 실행됨"
```

이는 조건 검사 자체가 실패를 정상 흐름으로 다루기 때문에 합리적인 규칙입니다.

### 2) 함정 1: `local x=$(실패하는_명령)`

실무에서 가장 많이 당하는 함정입니다. `local`은 Bash 내장 명령이며, **변수 선언 자체의 종료 코드는 항상 `0`**입니다. 그래서 같은 줄에서 명령어 치환으로 값을 대입하면 실패가 삼켜집니다.

```bash
set -euo pipefail

bad_func() {
  local data=$(false)      # local이 0을 반환하므로 실패가 무시됨!
  echo "여기까지 실행됨: '$data'"
}

good_func() {
  local data
  data=$(false)            # 대입을 분리하면 false의 실패(1)로 즉시 종료!
  echo "이 줄은 실행되지 않음"
}

bad_func
good_func
```

**규칙**: `set -e` 환경에서는 `local` 선언과 명령어 치환 대입을 **항상 두 줄로 분리**하세요. (`ShellCheck`도 이 패턴을 `SC2155` 경고로 잡아줍니다.)

### 3) 함정 2: `(( i++ ))`와 후위 증가 연산

산술 평가 `(( ... ))`는 **계산 결과가 `0`이면 종료 코드 `1`(거짓)**을 반환합니다. 그래서 `i=0`일 때 `(( i++ ))`를 실행하면, 후위 연산의 평가 결과가 `0`이라 `set -e`가 스크립트를 죽여버립니다.

```bash
set -e

count=0
# (( count++ ))          # count가 0이므로 평가 결과 0 -> 종료 코드 1 -> 즉시 종료!
count=$((count + 1))     # 안전함! (산술 확장 + 일반 대입)
(( count += 1 ))         # 안전함! (결과가 2로 0이 아님)
echo "count=$count"
```

### 4) 함정 3: `grep`처럼 "결과 없음"이 종료 코드 `1`인 명령

`grep`은 패턴을 찾지 못하면 `1`을 반환합니다. 이것은 오류가 아니라 정상적인 "검색 결과 0건"일 수 있습니다. `set -e` 상태에서는 다음처럼 의도를 명확히 드러내야 합니다.

```bash
set -euo pipefail

# 방법 1: 실패를 명시적으로 허용 (|| true)
error_count=$(grep -c 'ERROR' app.log || true)
echo "ERROR 건수: $error_count"

# 방법 2: 조건문으로 의도 표현
if grep -q 'CRITICAL' app.log; then
  echo "긴급 오류 발견!"
else
  echo "긴급 오류 없음."
fi
```

---

## 15.4 `set -u`와 `pipefail`의 실전 주의점

### 1) `set -u`와 매개변수 확장 조합

`set -u`를 켜면 미정의 변수 참조 시 즉시 멈춥니다. 환경 변수나 선택적 인자처럼 비어 있을 수 있는 값은 9장에서 배운 **기본값·필수값 확장**을 적극 활용하세요.

```bash
set -u

# 값이 없거나 빈 문자열이면 기본값 사용
env_name="${APP_ENV:-development}"
echo "실행 환경: $env_name"

# 값이 없으면 친절한 오류 메시지와 함께 즉시 종료
: "${API_KEY:?API_KEY 환경 변수를 설정해야 합니다.}"
```

### 2) `set -u`와 빈 배열

Bash 4.3 이하에서는 `set -u` 상태에서 빈 배열을 `"${arr[@]}"`로 확장하면 `unbound variable` 오류가 났습니다. **Bash 4.4 이상(Bash 5.x 포함)**에서는 이 문제가 수정되어 빈 배열 `"${arr[@]}"`도 안전하게 0개의 인자로 확장됩니다. 다만 구형 Bash(예: macOS 기본 Bash 3.2)와 호환해야 하는 스크립트라면 다음 관용구를 씁니다.

```bash
arr=()
# Bash 4.4+ / 5.x에서는 그대로 안전
printf '%s\n' "${arr[@]}"

# Bash 3.2 호환이 필요할 때만 사용하는 관용구
printf '%s\n' "${arr[@]+"${arr[@]}"}"
```

### 3) `pipefail`과 `SIGPIPE`(종료 코드 141)

`set -o pipefail`을 켰을 때 의외의 실패를 만나는 대표 사례가 `head`와의 조합입니다.

```bash
set -euo pipefail

# yes는 무한 출력하지만 head -n 3이 3줄만 읽고 파이프를 닫아버림
# yes는 SIGPIPE(141)를 받고 종료 -> pipefail이 이를 실패로 간주!
yes "hello" | head -n 3
```

앞쪽 명령(`yes`, `cat`, `find`, `grep` 등)이 데이터를 더 쓰려는데 뒤쪽 `head`가 먼저 닫아 버리면 `SIGPIPE`(128 + 13 = `141`)가 발생합니다. 이것이 정상 동작인 파이프라인이라면 서브셸에서 `|| true`를 쓰거나 `awk`로 `NR <= 3`만 출력하는 방식으로 우회할 수 있습니다.

---

## 15.5 오류 컨텍스트 출력: `set -E`와 `ERR` trap

스크립트가 `set -e`로 조용히 멈춰 버리면 어디서 실패했는지 찾기 어렵습니다. **`set -E`**와 **`ERR` 트랩**을 함께 쓰면 실패한 **줄 번호**, **종료 코드**, **명령어**를 `stderr`로 즉시 보고할 수 있습니다.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

on_error() {
  local rc=$?
  local line_no=$1
  local cmd=$2
  printf '[ERROR] line %s: "%s" failed (exit code %s)\n' \
    "$line_no" "$cmd" "$rc" >&2
}

trap 'on_error "$LINENO" "$BASH_COMMAND"' ERR

step_one() {
  echo "1단계: 정상"
  local nonexistent="/definitely/missing/file"
  cat "$nonexistent"
}

step_one
echo "이 줄은 실행되지 않습니다."
```

실행 결과:

```text
1단계: 정상
cat: /definitely/missing/file: No such file or directory
[ERROR] line 18: "cat "$nonexistent"" failed (exit code 1)
```

`set -E` 덕분에 함수 `step_one` 안에서 발생한 오류도 `ERR` 트랩이 놓치지 않고 정확히 잡아냅니다.

---

## 15.6 실무용 견고한 스크립트 기본 템플릿

지금까지 배운 14장(`trap`, `mktemp`)과 15장(`set -Eeuo pipefail`, `ERR` 트랩, 사전 검증)을 하나로 묶어, 새 자동화 스크립트를 시작할 때 복사해 쓸 수 있는 현대적 Bash 5.x 템플릿을 정리했습니다.

```bash
#!/usr/bin/env bash
# template.sh - 방어적 Bash 스크립트 기본 템플릿

set -Eeuo pipefail

# 스크립트가 위치한 디렉터리 (어디서 실행해도 경로가 흔들리지 않음)
SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd -P)"
TMP_DIR=""

die() {
  printf '[ERROR] %s\n' "$*" >&2
  exit 1
}

cleanup() {
  if [[ -n "$TMP_DIR" && -d "$TMP_DIR" ]]; then
    rm -rf -- "$TMP_DIR"
  fi
}

on_error() {
  local rc=$?
  printf '[ERROR] line %s: "%s" failed (exit code %s)\n' \
    "$1" "$2" "$rc" >&2
}

require_cmd() {
  command -v "$1" >/dev/null 2>&1 || die "필수 명령을 찾을 수 없습니다: $1"
}

trap cleanup EXIT
trap 'on_error "$LINENO" "$BASH_COMMAND"' ERR

main() {
  require_cmd mktemp
  require_cmd awk

  TMP_DIR=$(mktemp -d)
  printf '스크립트 위치: %s\n' "$SCRIPT_DIR"
  printf '임시 작업 디렉터리: %s\n' "$TMP_DIR"

  # 여기에 본 로직 작성
}

main "$@"
```

이 템플릿의 핵심 습관들을 짚어 보겠습니다.

1. **`#!/usr/bin/env bash`**: OS마다 `bash` 위치가 달라도 `PATH`에서 찾아 실행합니다.
2. **`--` 옵션 종료 표시자**: `rm -rf -- "$TMP_DIR"`처럼 `--`를 붙이면 혹시 경로가 `-`로 시작하더라도 옵션으로 오해하지 않습니다.
3. **사전 조건 검증(`require_cmd`)**: 스크립트 중간에 실패하기 전에 필요한 외부 도구가 설치되어 있는지 시작 시점에 확인합니다.
4. **`main "$@"` 패턴**: 전역 실행을 `main` 함수로 감싸면 코드 구조가 깔끔해지고, 지역 변수를 쓰기 좋아집니다.

다음 장에서는 이 템플릿 위에 명령행 옵션 파싱(`getopts`)과 체계적인 로깅 함수를 얹어 실무 수준의 CLI 도구로 발전시켜 보겠습니다.

---

## 요약

- 기본 Bash는 명령 실패, 오타 난 변수, 파이프라인 앞쪽 실패를 무시하고 계속 진행하므로 자동화 스크립트에는 위험합니다.
- **`set -Eeuo pipefail`**로 오류 즉시 종료(`-e`), 미정의 변수 차단(`-u`), 파이프라인 실패 전파(`pipefail`), `ERR` 트랩 상속(`-E`)을 기본으로 켭니다.
- `set -e`에서는 `local x=$(cmd)` 대신 선언과 대입을 분리하고, `(( i++ ))` 대신 `i=$((i + 1))`을 쓰며, `grep`처럼 정상적인 `1` 반환 명령은 `if` 또는 `|| true`로 의도를 드러내세요.
- `set -u`와 `${VAR:-default}`, `${VAR:?msg}` 확장을 함께 쓰면 설정 누락을 빠르고 친절하게 잡아낼 수 있습니다.
- `set -E`와 `ERR` 트랩, `EXIT` 정리 트랩, `require_cmd` 검증을 합친 템플릿으로 새 스크립트를 시작하세요.

---

## 연습문제

1. `set -e` 환경에서 `local x=$(false)`가 왜 스크립트를 종료시키지 않는지 직접 재현하고, 선언과 대입을 분리해 즉시 종료되도록 수정해 보세요.
2. `set -euo pipefail`을 켠 상태에서 `grep`으로 존재하지 않는 단어를 검색해 스크립트가 멈추지 않고 `0건`을 출력하도록 두 가지 방법(`|| true`와 `if`)으로 각각 작성해 보세요.
3. 환경 변수 `TARGET_ENV`가 설정되지 않았을 때 `"TARGET_ENV를 지정하세요(예: dev, prod)"`라는 메시지를 출력하고 종료하도록 `${...:?...}` 문법을 써서 작성해 보세요.
4. 15.5절의 `on_error` 트랩을 실행해 보고, 스크립트 안에서 호출한 함수의 몇 번째 줄에서 오류가 났는지 정확히 출력되는지 확인해 보세요.
5. 15.6절의 기본 템플릿을 복사한 뒤, 필수 명령 검사에 `jq`와 `curl`을 추가하고 인자가 하나도 없을 때 `die "사용법: $0 <파일명>"`을 출력하는 스크립트를 완성해 보세요.

---

📖 [◀ 이전: 14장. 프로세스, 서브셸, 시그널과 trap](ch14-프로세스시그널과trap.md) | [목차](00-목차.md) | [다음: 16장. 명령행 인자 파싱(getopts)과 로깅 ▶](ch16-인자파싱getopts와로깅.md)
