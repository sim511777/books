# 11장. find와 xargs로 파일 일괄 처리하기

📖 [◀ 이전: 10장. 글로빙, 명령어 치환과 Here Document](ch10-글로빙과HereDoc.md) | [목차](00-목차.md) | [다음: 12장. grep과 정규표현식 기초 ▶](ch12-grep과정규표현식.md)

---

글로빙(`*.log`, `**/*.py`)은 간단하고 빠르지만 파일의 **크기, 수정 시간, 권한, 소유자, 파일 타입**으로 걸러내거나 수십만 개의 파일을 안전하게 일괄 처리하는 데는 한계가 있습니다. 게다가 인자가 너무 많아지면 `Argument list too long` 오류로 명령 자체가 실행되지 않습니다. 이때 필요한 핵심 도구가 바로 **`find`**와 **`xargs`**입니다.

이 장에서는 조건 조합부터 `-exec`와 `-print0` / `xargs -0`을 활용한 안전한 공백·특수문자 처리, `-P`를 이용한 병렬 실행, 그리고 오래된 로그 정리·대용량 파일 탐색 같은 실무 자동화 패턴까지 체계적으로 익힙니다.

## 1. `find` 기본 구조와 탐색 범위 제어

`find`의 기본 문법은 다음과 같습니다.

```bash
find [탐색경로...] [옵션] [조건식] [동작]
```

동작을 생략하면 기본적으로 일치하는 경로를 표준 출력으로 한 줄씩 출력(`-print`)합니다.

```bash
# 현재 디렉터리 아래의 모든 항목 탐색
find .

# 여러 경로를 동시에 탐색
find /var/log /tmp/app -name "*.log"

# 탐색 깊이 제한 (반드시 조건식 앞에 작성!)
find /var/log -maxdepth 2 -type f -name "*.log"
find . -mindepth 1 -maxdepth 1 -type d
```

> **참고**: `-maxdepth`와 `-mindepth`는 파일 시스템을 내려가는 깊이 자체를 제한하는 전역 옵션입니다. 조건식 뒤에 쓰면 GNU `find`가 경고 메시지를 출력하므로 항상 경로 바로 뒤에 두는 습관을 들이세요.

## 2. 실무에서 가장 많이 쓰는 `find` 조건식

### 이름·타입·경로 조건

| 조건식 | 설명 | 예시 |
| --- | --- | --- |
| `-name "패턴"` | 파일명 글로빙(대소문자 구분) | `-name "*.conf"` |
| `-iname "패턴"` | 파일명 글로빙(대소문자 무시) | `-iname "*.jpg"` |
| `-path "패턴"` | 전체 경로에 대한 글로빙 | `-path "*/node_modules/*"` |
| `-type f` / `d` / `l` | 일반 파일 / 디렉터리 / 심볼릭 링크 | `-type f` |
| `-empty` | 빈 파일(0바이트) 또는 빈 디렉터리 | `-type d -empty` |
| `-regex "패턴"` | 전체 경로 정규표현식(GNU find는 `-regextype posix-extended` 병행) | `-regextype posix-extended -regex '.*\.(jpg|png)$'` |

> **주의**: `-name "*.log"`에서 **큰따옴표나 작은따옴표를 반드시** 붙여야 합니다. 따옴표를 빼먹으면 `find`가 실행되기 전에 Bash가 현재 디렉터리의 파일명으로 `*.log`를 글로빙해 버립니다.

### 시간과 크기 조건

백업 정리나 디스크 용량 점검에서 가장 빛나는 조건들입니다.

| 조건식 | 의미 | 예시 |
| --- | --- | --- |
| `-mtime +7` | 수정 시각이 7일(7×24시간) 초과 전 | 8일 이상 지난 파일 |
| `-mtime -7` | 수정 시각이 7일 미만 전 | 최근 7일 이내 수정된 파일 |
| `-mtime 7` | 수정 시각이 정확히 7일~8일 전 사이 | 7일 전 수정된 파일 |
| `-mmin -30` | 수정 시각이 30분 미만 전 | 최근 30분 내 변경된 파일 |
| `-atime +30` | 마지막 접근이 30일 초과 전 | 한 달 이상 안 읽은 파일 |
| `-size +100M` | 100MB 초과 | 대용량 로그/덤프 탐색 |
| `-size -10k` | 10KB 미만 | 작은 설정/임시 파일 |

```bash
# 100MB가 넘는 로그 파일 찾기
find /var/log -type f -name "*.log" -size +100M

# 최근 60분 이내 수정된 설정 파일 찾기
find /etc -type f -name "*.conf" -mmin -60

# 30일 이상 지난 압축 백업 파일 목록 확인
find /backup -type f -name "*.tar.gz" -mtime +30
```

> **참고**: 파일 크기의 단위 접미사는 `c`(바이트), `k`(KiB, 1024바이트), `M`(MiB), `G`(GiB)입니다. 대소문자를 정확히 지켜야 합니다(`m`이 아니라 `M`).

### 권한·소유자 조건

```bash
# 소유자가 nobody인 파일
find /srv -user nobody

# 누구나 쓰기 가능한(world-writable) 위험 파일 탐색
find /var/www -type f -perm -0002

# 실행 권한이 있는 일반 파일 탐색
find ./scripts -type f -perm /111
```

### 논리 연산과 특정 디렉터리 제외(`-prune`)

`find`의 조건은 나열하면 기본적으로 **AND(`-a`)**로 결합됩니다. **OR(`-o`)**를 쓸 때는 우선순위 때문에 반드시 이스케이프된 괄호 `\( ... \)`로 묶어야 합니다. **NOT**은 `!` 또는 `-not`입니다.

```bash
# 확장자가 .jpg 또는 .png인 일반 파일 (올바른 괄호 사용)
find ./assets -type f \( -iname "*.jpg" -o -iname "*.png" \)

# .tmp 파일을 제외한 모든 일반 파일
find ./data -type f ! -name "*.tmp"
```

거대한 `node_modules`나 `.git` 디렉터리를 **아예 들어가지도 않고** 건너뛰려면 `-prune`을 사용합니다. 단순 `! -path`는 내부 파일을 다 훑은 뒤 버리지만, `-prune`은 탐색 자체를 생략하므로 훨씬 빠릅니다.

```bash
# .git과 node_modules 내부는 탐색하지 않고 .js/.ts 파일만 찾기
find . \( -name .git -o -name node_modules \) -prune -o \
    -type f \( -name "*.js" -o -name "*.ts" \) -print
```

여기에서 마지막 `-print`를 생략하면 `-prune`이 참으로 평가된 디렉터리 이름까지 출력되므로 반드시 `-print`를 명시해야 합니다.

## 3. `find`의 동작: `-print`, `-delete`, `-exec`

### 안전하게 삭제하기: 확인 후 `-delete`

파일을 지우는 `-delete`는 강력하지만 되돌릴 수 없습니다. **항상 `-print`로 대상을 먼저 눈으로 확인한 뒤** 마지막에 `-delete`로 바꾸어 실행하세요. 또한 `-delete`는 `-maxdepth`와 호환되며 자동으로 깊이 우선(`-depth`) 탐색을 활성화하므로, `-prune`과 함께 쓸 때는 주의해야 합니다.

```bash
# 1단계: 삭제 대상 미리 확인 (dry-run)
find /tmp/myapp -type f -name "*.tmp" -mtime +7 -print

# 2단계: 확인 후 실제 삭제
find /tmp/myapp -type f -name "*.tmp" -mtime +7 -delete
```

### `-exec ... \;` vs `-exec ... +`

찾은 파일에 임의의 명령어를 실행할 때는 `-exec`를 사용합니다. `{}` 자리에 찾은 파일 경로가 들어갑니다.

| 형태 | 동작 방식 | 성능 |
| --- | --- | --- |
| `-exec cmd {} \;` | 파일 **1개마다** `cmd` 프로세스 1번 실행 | 파일이 많으면 느림 |
| `-exec cmd {} +` | 파일들을 **가능한 많이 묶어서** `cmd` 실행 | 매우 빠름(`xargs`와 유사) |

```bash
# 파일 하나씩 chmod 실행 (느리지만 모든 명령어에 호환)
find ./scripts -type f -name "*.sh" -exec chmod +x {} \;

# 여러 파일을 한 번에 넘겨 줄 수 집계 (빠름)
find ./src -type f -name "*.py" -exec wc -l {} +

# 대화형 확인(-ok): 위험한 작업 전 사용자에게 매번 질문
find ./old -type f -mtime +365 -ok rm {} \;
```

> **참고**: `mv`나 `cp`처럼 대상 파일이 `{}` 뒤에 오지 않는 명령어는 GNU 도구라면 `-t 대상디렉터리` 옵션과 `+`를 조합해 빠르게 처리할 수 있습니다.
> ```bash
> find ./inbox -type f -name "*.pdf" -exec mv -t ./archive {} +
> ```

## 4. `find`와 `xargs`의 안전한 결합 (`-print0` / `-0`)

파일 이름에 공백, 탭, 작은따옴표, 심지어 줄바꿈 문자가 들어 있을 때 `find ... | xargs rm`을 실행하면 **치명적인 버그**가 발생합니다. 기본 `xargs`가 공백과 따옴표를 구분자로 해석해 `my report.txt`를 `my`와 `report.txt` 두 파일로 쪼개 버리기 때문입니다.

이를 완벽하게 해결하는 표준 조합이 **널 문자(`\0`) 구분자**인 **`-print0`과 `xargs -0`**입니다. Linux/Unix 파일명에서 절대 나타날 수 없는 문자가 바로 널 문자(`\0`)와 슬래시(`/`)뿐이기 때문입니다.

```bash
# 안전하지 않은 방법 (공백/따옴표 포함 파일명에서 오작동!)
find . -name "*.log" | xargs rm

# 안전한 표준 방법 (모든 특수문자 파일명 완벽 지원)
find . -type f -name "*.log" -print0 | xargs -0 rm -f
```

`xargs`는 입력이 비어 있을 때 명령어를 한 번 빈 인자로 실행해 오류를 낼 수 있습니다. GNU `xargs`에서는 **`-r`(`--no-run-if-empty`)** 옵션을 붙여 입력이 없을 때 명령어 실행을 생략하는 것이 안전합니다.

```bash
find ./cache -type f -mtime +14 -print0 | xargs -0 -r rm -f
```

## 5. `xargs` 핵심 옵션과 병렬 실행(`-P`)

`xargs`는 단순히 `find`와만 쓰는 도구가 아니라 표준 입력 목록을 명령어 인자로 변환하는 만능 도구입니다.

| 옵션 | 설명 |
| --- | --- |
| `-0` | 널 문자(`\0`)로 입력 항목 구분 |
| `-r` | 입력이 비어 있으면 명령어를 실행하지 않음 |
| `-n N` | 한 번의 명령어 호출에 최대 `N`개 인자만 전달 |
| `-I {}` | 인자가 들어갈 위치를 `{}`로 지정 (항목당 1회 실행) |
| `-P N` | 최대 `N`개의 프로세스를 **병렬**로 동시 실행 |
| `-t` | 실제 실행되는 명령어를 표준 에러로 출력(디버깅) |
| `-p` | 실행 전 사용자에게 `y/n` 확인 |

### 자리표시자 `-I {}` 활용

```bash
# 모든 .conf 파일을 .conf.bak으로 백업
find /etc/myapp -maxdepth 1 -type f -name "*.conf" -print0 \
    | xargs -0 -r -I {} cp -a "{}" "{}.bak"
```

### `-P` 옵션으로 병렬 처리하기

수백 개의 이미지를 리사이즈하거나, 여러 로그 파일을 `gzip`으로 압축하거나, 여러 서버에 동시에 상태를 확인할 때 `-P` 옵션만 붙여도 작업 시간이 극적으로 단축됩니다.

```bash
# 7일 지난 로그 파일 4개씩 병렬 압축
find /var/log/app -type f -name "*.log" -mtime +7 -print0 \
    | xargs -0 -r -P 4 -n 1 gzip

# 파일 목록에서 최대 8개 동시 체크섬 계산
find ./releases -type f -print0 \
    | xargs -0 -r -P 8 -n 1 sha256sum > SHA256SUMS
```

### 복잡한 셸 로직이 필요할 때: `bash -c`와 안전하게 조합

`xargs -I {}` 내부에 파이프나 리다이렉션을 바로 쓰면 현재 셸이 먼저 해석해 버립니다. 복잡한 처리가 필요하다면 `bash -c '...' _` 패턴으로 위치 매개변수(`$1`)를 통해 넘기세요. **절대로 `bash -c "echo {}"`처럼 문자열 안에 `{}`를 직접 삽입하지 마세요.** 파일명에 따옴표나 `$(...)`가 들어 있으면 명령어 인젝션 취약점이 됩니다.

```bash
# 안전한 방법: {}를 인자로 전달하고 스크립트 안에서는 "$1"로 참조
find . -type f -name "*.txt" -print0 \
    | xargs -0 -r -n 1 -P 4 bash -c '
        file="$1"
        lines="$(wc -l < "$file")"
        printf "%6d  %s\n" "$lines" "$file"
    ' _
```

여기서 마지막 `_`는 `bash -c`에 전달되는 `$0`(스크립트 이름 자리)이며, `xargs`가 붙여 주는 파일 경로가 `$1`로 들어갑니다.

## 6. `find` 결과를 Bash 배열이나 `while` 루프로 읽기

`xargs`가 아니라 현재 스크립트 안에서 배열에 담거나 변수를 누적하며 처리하고 싶다면 10장의 프로세스 치환과 `-print0`을 결합합니다.

```bash
#!/usr/bin/env bash

# 방법 1: mapfile -d '' 로 널 구분 배열에 한 번에 로드 (Bash 4.4+)
mapfile -d '' -t log_files < <(find /var/log -maxdepth 2 -type f -name "*.log" -print0)
echo "발견한 로그 파일: ${#log_files[@]}개"

# 방법 2: while IFS= read -r -d '' 로 한 파일씩 안전하게 순회
total_bytes=0
while IFS= read -r -d '' file; do
    size="$(stat -c %s "$file")"
    ((total_bytes += size))
done < <(find . -type f -print0)

echo "총 크기: ${total_bytes} 바이트"
```

## 7. 실전 예제: 오래된 로그 정리 스크립트 (Dry-Run 지원)

실무에서는 바로 삭제하는 스크립트보다, 기본은 미리보기(dry-run)로 동작하고 옵션을 줬을 때만 실제 압축·삭제를 수행하는 스크립트가 훨씬 안전합니다.

```bash
#!/usr/bin/env bash

target_dir="${1:?사용법: $0 <로그디렉터리> [--apply]}"
apply_mode="${2:-}"
compress_days=7
delete_days=30

if [[ ! -d "$target_dir" ]]; then
    echo "오류: 디렉터리가 존재하지 않습니다: $target_dir" >&2
    exit 1
fi

echo "=== 1) ${compress_days}일 초과 미압축 로그 압축 대상 ==="
if [[ "$apply_mode" == "--apply" ]]; then
    find "$target_dir" -type f -name "*.log" -mtime +"$compress_days" -print0 \
        | xargs -0 -r -P 4 -n 1 gzip -v
else
    find "$target_dir" -type f -name "*.log" -mtime +"$compress_days" -print
fi

echo "=== 2) ${delete_days}일 초과 압축 로그 삭제 대상 ==="
if [[ "$apply_mode" == "--apply" ]]; then
    find "$target_dir" -type f -name "*.log.gz" -mtime +"$delete_days" -print -delete
else
    find "$target_dir" -type f -name "*.log.gz" -mtime +"$delete_days" -print
    echo "(미리보기 모드입니다. 실제 실행하려면 두 번째 인자로 --apply를 지정하세요.)"
fi
```

## 요약

- `find`는 이름(`-name`, `-iname`), 타입(`-type`), 크기(`-size`), 수정 시간(`-mtime`, `-mmin`), 권한(`-perm`) 등 정밀한 조건으로 파일을 재귀 탐색합니다.
- `-name "*.log"`의 패턴은 반드시 따옴표로 감싸고, `-o`(OR) 조건을 쓸 때는 `\( ... \)`로 묶습니다. 큰 디렉터리를 건너뛸 때는 `-prune`을 사용합니다.
- `-exec cmd {} \;`는 파일마다 한 번, `-exec cmd {} +`는 여러 파일을 한 번에 묶어 실행해 훨씬 빠릅니다.
- 공백·특수문자·줄바꿈이 포함된 파일명도 완벽하게 다루려면 항상 `find ... -print0 | xargs -0 -r ...` 조합을 사용합니다.
- `xargs -P N`으로 병렬 실행할 수 있으며, 셸 로직을 실행할 때는 `bash -c '... "$1" ...' _ {}` 형태로 인젝션 위험을 피합니다.

## 연습문제

1. `/var/log` 아래에서 깊이 2 이하이고, 확장자가 `.log`이며, 크기가 10MB를 넘고, 최근 3일 이내 수정된 일반 파일만 찾는 `find` 명령을 작성하세요.
2. 현재 디렉터리에서 `.git`과 `build` 디렉터리는 탐색에서 완전히 제외(`-prune`)하고, `.c` 또는 `.h` 파일의 총 줄 수를 한 번에 계산하는 명령을 작성하세요.
3. `find . -name "*.tmp" | xargs rm` 대신 `find . -type f -name "*.tmp" -print0 | xargs -0 -r rm -f`를 써야 하는 이유를 세 가지(특수문자 파일명, 디렉터리, 빈 입력)로 나누어 설명하세요.
4. `find ./images -type f -name "*.png" -print0`의 결과를 `xargs`를 이용해 최대 4개씩 병렬로 `.png.bak` 백업 파일로 복사하는 명령을 작성하세요.
5. `find . -type f -name "*.sh" -print0`의 결과를 Bash 5.x의 `mapfile -d '' -t`로 배열 `scripts`에 저장한 뒤, 실행 권한이 없는 파일만 출력하는 스크립트를 작성하세요.

---

📖 [◀ 이전: 10장. 글로빙, 명령어 치환과 Here Document](ch10-글로빙과HereDoc.md) | [목차](00-목차.md) | [다음: 12장. grep과 정규표현식 기초 ▶](ch12-grep과정규표현식.md)
