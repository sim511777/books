# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 로그 분석·백업 자동화 스크립트](ch18-실전프로젝트백업자동화.md) | [목차](00-목차.md)

---

이 부록은 실무에서 Bash 스크립트를 작성하거나 디버깅할 때 바로 펼쳐 볼 수 있는 빠른 참조 자료입니다. 핵심 문법 치트시트, 특수 변수 총정리, 입문자와 중급자 모두 자주 빠지는 실수 TOP 10, 그리고 더 깊이 공부하기 위한 공식 문서와 도구를 한곳에 모았습니다.

## A.1 Bash 핵심 문법 치트시트

### 1. 안전한 스크립트 시작 헤더

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
```

- `#!/usr/bin/env bash`: OS마다 다른 `bash` 위치(`/bin/bash`, `/opt/homebrew/bin/bash` 등)에 유연하게 대응합니다.
- `set -E`: 함수와 서브셸 안에서도 `ERR` 트랩을 상속합니다.
- `set -e`: 실패한 명령(종료 코드 ≠ 0)에서 즉시 종료합니다.
- `set -u`: 선언되지 않은 변수를 참조하면 오류로 중단합니다.
- `set -o pipefail`: 파이프라인의 어느 단계든 실패하면 전체 종료 코드를 실패로 처리합니다.

### 2. 조건식(`[[ ... ]]`) 핵심 연산자

| 분류 | 연산자 | 설명 |
| --- | --- | --- |
| 문자열 | `=`, `!=`, `<`, `>` | 같음, 다름, 사전순 비교 (`[[ $a == glob* ]]` 패턴 매칭 지원) |
| 문자열 | `-z "$s"`, `-n "$s"` | 빈 문자열이면 참 / 비어 있지 않으면 참 |
| 정규표현식 | `"$s" =~ ^[0-9]+$` | 확장 정규표현식 매칭 (우변에 따옴표를 쓰지 않음!) |
| 정수 | `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge` | 같음, 다름, 미만, 이하, 초과, 이상 |
| 파일 | `-e`, `-f`, `-d`, `-L` | 존재, 일반 파일, 디렉터리, 심볼릭 링크 |
| 파일 | `-r`, `-w`, `-x`, `-s` | 읽기, 쓰기, 실행 가능, 크기 0 초과 |
| 논리 | `&&`, `\|\|`, `!` | AND, OR, NOT |

### 3. 매개변수 확장(Parameter Expansion) 빠른 표

| 표현식 | 의미 | 예시 (`file="/a/b/app.tar.gz"`) |
| --- | --- | --- |
| `${var:-default}` | 미설정 또는 빈 값이면 `default` 반환 | `${NAME:-guest}` → `guest` |
| `${var:=default}` | 미설정 또는 빈 값이면 `default`를 대입 후 반환 | 기본값 초기화 |
| `${var:?msg}` | 미설정 또는 빈 값이면 `msg` 출력 후 오류 종료 | 필수 인자 검증 |
| `${var:+alt}` | 설정되고 비어 있지 않으면 `alt` 반환 | 조건부 플래그 |
| `${#var}` | 문자열 길이 | `${#file}` → `15` |
| `${var#pattern}` | 앞에서부터 **최소** 일치 제거 | `${file#*/}` → `a/b/app.tar.gz` |
| `${var##pattern}` | 앞에서부터 **최대** 일치 제거 | `${file##*/}` → `app.tar.gz` |
| `${var%pattern}` | 뒤에서부터 **최소** 일치 제거 | `${file%.*}` → `/a/b/app.tar` |
| `${var%%pattern}` | 뒤에서부터 **최대** 일치 제거 | `${file%%.*}` → `/a/b/app` |
| `${var/old/new}` | 첫 번째 일치 치환 | `${file/app/web}` |
| `${var//old/new}` | 모든 일치 치환 | 공백을 `_`로 바꿀 때 등 |
| `${var,,}` / `${var^^}` | 전체 소문자 / 대문자 변환 (Bash 4+) | `${env^^}` → `PROD` |
| `${var:offset:len}` | 부분 문자열 추출 | `${str:0:4}` |

### 4. 배열과 연관 배열(Bash 4+)

```bash
# 일반 배열
fruits=("apple" "banana" "cherry")
fruits+=("date")
echo "${fruits[0]}"       # apple
echo "${#fruits[@]}"      # 4 (요소 개수)
for item in "${fruits[@]}"; do
    printf '%s\n' "$item"
done

# 연관 배열(딕셔너리/맵)
declare -A scores=([alice]=95 [bob]=88)
scores[carol]=91
echo "${scores[alice]}"   # 95
for name in "${!scores[@]}"; do
    printf '%s=%s\n' "$name" "${scores[$name]}"
done
```

### 5. 리다이렉션과 파일 디스크립터

| 문법 | 의미 |
| --- | --- |
| `cmd > file` | `stdout`(1)을 파일에 덮어쓰기 |
| `cmd >> file` | `stdout`(1)을 파일에 추가하기 |
| `cmd 2> err.log` | `stderr`(2)만 파일로 보내기 |
| `cmd > all.log 2>&1` | `stdout`과 `stderr`를 모두 `all.log`로 보내기 (Bash 4+: `cmd &> all.log`) |
| `cmd >/dev/null 2>&1` | 모든 출력 버리기 |
| `cmd < file` | 파일 내용을 `stdin`(0)으로 입력 |
| `cmd <<< "$var"` | 문자열을 `stdin`으로 전달(Here String) |
| `diff <(cmd1) <(cmd2)` | 두 명령의 출력을 임시 파일처럼 비교(프로세스 치환) |

### 6. 반복문과 안전한 파일 읽기

```bash
# 공백·특수문자 안전한 파일 한 줄씩 읽기
while IFS= read -r line; do
    printf '%s\n' "$line"
done < "input.txt"

# find 결과 안전하게 처리 (공백·개행 안전)
while IFS= read -r -d '' file; do
    printf '발견: %s\n' "$file"
done < <(find . -type f -name '*.log' -print0)

# C 스타일 숫자 반복
for (( i = 0; i < 5; i++ )); do
    echo "i=$i"
done
```

## A.2 특수 변수 총정리

| 변수 | 의미 | 자주 쓰이는 용도 |
| --- | --- | --- |
| `$0` | 실행한 스크립트(또는 셸) 이름 | `usage()` 메시지의 실행 파일명 |
| `$1`, `$2`, ... `${10}` | 위치 매개변수 | 명령행 인자 및 함수 인자 |
| `$#` | 위치 매개변수 개수 | 인자 개수 검증 |
| `"$@"` | 모든 인자를 개별 단어로 확장 | 인자 전달·배열 복사 (항상 권장) |
| `"$*"` | 모든 인자를 `IFS` 첫 문자로 결합 | 단일 문자열 로깅 |
| `$?` | 직전 명령의 종료 코드 (`0` = 성공) | 오류 분기 및 `ERR` 트랩 |
| `$$` | 현재 셸 프로세스의 PID | 임시 파일·락 파일 고유명 생성 |
| `$!` | 가장 최근에 백그라운드로 실행한 작업의 PID | `wait "$pid"`로 병렬 작업 대기 |
| `$-` | 현재 셸 옵션 플래그 목록 | `set -e` 등 활성화 여부 확인 |
| `$_` | 직전 명령의 마지막 인자 | 대화형 터미널 단축 입력 |
| `$LINENO` | 현재 실행 중인 스크립트 줄 번호 | 디버깅(`PS4`), 오류 리포트 |
| `$BASH_COMMAND` | 현재 실행 중인 명령 문자열 | `ERR` 트랩에서 실패 명령 기록 |
| `${BASH_SOURCE[0]}` | 현재 스크립트 파일 경로 | `source`된 파일에서도 자기 위치 파악 |
| `${FUNCNAME[0]}` | 현재 실행 중인 함수 이름 | 로그/트레이스 접두사 |
| `$PIPESTATUS` | 직전 파이프라인 각 단계 종료 코드 배열 | 개별 파이프 단계 오류 진단 |
| `$SECONDS` | 스크립트(또는 셸) 시작 후 경과 초 | 간단한 실행 시간 측정 |
| `$EPOCHREALTIME` | 마이크로초 포함 현재 유닉스 시각 (Bash 5+) | 정밀 구간 성능 측정 |
| `$RANDOM` | 0~32767 사이의 의사 난수 | 간단한 테스트 데이터 생성 |
| `$PWD` / `$OLDPWD` | 현재 / 직전 작업 디렉터리 | 경로 추적 |
| `$IFS` | 내부 필드 구분자(기본: 공백, 탭, 개행) | 단어 분리 제어 |
| `$OPTIND` / `$OPTARG` | `getopts` 다음 인덱스 / 옵션 인자 값 | 짧은 옵션 파싱 |

## A.3 자주 하는 실수 TOP 10

Bash는 작은 문법 차이로도 전혀 다른 결과를 내기 때문에, 아래 10가지 실수만 피해도 스크립트 버그의 대부분을 예방할 수 있습니다.

### 1. 변수 확장 시 큰따옴표 누락 (`$var` vs `"$var"`)

```bash
# 나쁨: 파일명에 공백이 있으면 인자가 쪼개짐
rm $file

# 좋음
rm -- "$file"
```

### 2. 변수 대입 시 `=` 주변에 공백 넣기

```bash
# 나쁨: name을 명령어로 실행하려다 오류 발생
name = "Alice"

# 좋음
name="Alice"
```

### 3. `local var=$(cmd)`로 명령 종료 코드를 삼켜 버리기 (`SC2155`)

```bash
# 나쁨: local 자체가 항상 0을 반환해 set -e가 실패를 놓침
local output=$(failing_command)

# 좋음: 선언과 할당을 분리
local output
output="$(failing_command)"
```

### 4. `cd` 실패를 확인하지 않고 다음 명령 실행하기 (`SC2164`)

```bash
# 나쁨: 디렉터리가 없으면 엉뚱한 경로의 파일을 삭제할 위험
cd /nonexistent/dir
rm -rf *

# 좋음
cd /nonexistent/dir || exit 1
rm -rf -- *
```

### 5. `for f in $(ls ...)`로 파일 목록을 순회하기

```bash
# 나쁨: 공백·와일드카드 파일명에서 깨짐
for f in $(ls *.txt); do
    echo "$f"
done

# 좋음: 글로빙과 nullglob 사용
shopt -s nullglob
for f in *.txt; do
    printf '%s\n' "$f"
done
```

### 6. 파이프라인 안의 `while`에서 수정한 변수가 사라지는 서브셸 함정

```bash
# 나쁨: 파이프 우측 while이 서브셸에서 실행되어 count가 0으로 남음
count=0
cat file.txt | while IFS= read -r line; do
    ((count++))
done
echo "$count"   # 0!

# 좋음: 입력 리다이렉션 사용
count=0
while IFS= read -r line; do
    ((count++))
done < file.txt
echo "$count"
```

### 7. `trap` 문자열을 큰따옴표로 등록해 조기 확장되기 (`SC2064`)

```bash
# 나쁨: 등록 시점의 빈 $tmpfile로 고정됨
trap "rm -f $tmpfile" EXIT
tmpfile="$(mktemp)"

# 좋음: 작은따옴표로 종료 시점에 평가
tmpfile="$(mktemp)"
trap 'rm -f "$tmpfile"' EXIT
```

### 8. `[[ "$s" =~ "regex" ]]`처럼 정규표현식을 따옴표로 감싸기

```bash
# 나쁨: 따옴표로 감싸면 정규표현식이 아니라 일반 문자열 비교로 취급됨
[[ "$num" =~ "^[0-9]+$" ]]

# 좋음: 따옴표 제거 (또는 변수에 담아 따옴표 없이 참조)
[[ "$num" =~ ^[0-9]+$ ]]
```

### 9. `set -e` 아래에서 `(( count++ ))`가 `0`일 때 스크립트가 죽는 현상

```bash
# 나쁨: count가 0이면 후위 증가의 평가값이 0(거짓, 종료 코드 1)이 되어 set -e로 종료됨
count=0
((count++))

# 좋음
count=$((count + 1))
# 또는
(( ++count ))
```

### 10. `[`와 인자 사이의 공백 누락, 또는 `[` 대신 `[[`를 쓰지 않아 생기는 오류

```bash
# 나쁨: 공백 없음 / 빈 변수일 때 문법 오류
if [$a="ok"]; then echo "yes"; fi

# 좋음: Bash 스크립트에서는 [[ ... ]]와 큰따옴표를 사용
if [[ "$a" == "ok" ]]; then
    echo "yes"
fi
```

## A.4 참고 자료와 추천 도구

### 공식 문서

- **GNU Bash Reference Manual**: https://www.gnu.org/software/bash/manual/
  Bash의 모든 내장 명령, 확장 규칙, 변수, 옵션의 최종 권위 있는 문서입니다.
- **Bash 내장 도움말**: 터미널에서 `help`, `help getopts`, `help test`, `man bash`로 인터넷 없이도 즉시 확인할 수 있습니다.
- **POSIX Shell Command Language**: https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html
  여러 유닉스 셸에서 공통으로 동작해야 하는 `/bin/sh` 스크립트를 작성할 때 참고합니다.

### 스타일 가이드와 품질 도구

- **Google Shell Style Guide**: https://google.github.io/styleguide/shellguide.html
  함수 주석, 변수 명명 규칙(`UPPER_SNAKE` / `lower_snake`), 에러 처리 등 팀 단위 표준을 잡기 좋습니다.
- **ShellCheck**: https://www.shellcheck.net/
  웹에서 바로 코드를 붙여 넣어 검사하거나 CLI/IDE 확장으로 통합할 수 있는 필수 정적 분석기입니다.
- **shfmt**: https://github.com/mvdan/sh
  Go 언어로 작성된 빠른 셸 스크립트 포매터로, 들여쓰기와 공백 스타일을 팀 전체에서 자동 통일할 수 있습니다.
- **bats-core**: https://github.com/bats-core/bats-core
  Bash 자동화 테스트 프레임워크의 사실상 표준입니다.

### 함께 익히면 좋은 명령어

- **`jq`**: JSON 데이터 파싱·필터링·생성 도구 (API 응답 처리 및 18장의 `--format json` 연동)
- **`ripgrep` (`rg`) / `fd`**: `grep`, `find`를 보완하는 초고속 현대적 검색 도구
- **`rsync`**: 증분 백업과 원격 파일 동기화의 표준
- **`systemd` timer / `cron`**: 정기 자동화 스케줄링 도구

---

📖 [◀ 이전: 18장. 실전 프로젝트: 로그 분석·백업 자동화 스크립트](ch18-실전프로젝트백업자동화.md) | [목차](00-목차.md)
