# 10장. 글로빙, 명령어 치환과 Here Document

📖 [◀ 이전: 9장. 매개변수 확장과 산술 연산](ch09-매개변수확장과산술연산.md) | [목차](00-목차.md) | [다음: 11장. find와 xargs로 파일 일괄 처리하기 ▶](ch11-find와xargs.md)

---

터미널에서 `rm *.tmp`를 치면 `rm` 명령어가 `*.tmp`를 해석하는 것이 아니라, **Bash가 명령어를 실행하기 전에 먼저 파일 목록으로 펼쳐서 `rm`에게 전달**합니다. 이처럼 셸이 명령줄을 실행하기 전에 수행하는 확장(expansion)의 원리를 이해하면 파일 일괄 처리, 동적 명령어 구성, 여러 줄 설정 파일 생성을 훨씬 안전하고 깔끔하게 작성할 수 있습니다.

이 장에서는 중괄호 확장(Brace Expansion), 파일명 글로빙(Globbing)과 확장 글로빙(`extglob`, `globstar`), 명령어 치환(`$(...)`), 프로세스 치환(`<(...)`), 그리고 Here Document(`<<EOF`)와 Here String(`<<<`)을 Bash 5.x 기준으로 익힙니다.

## 1. 중괄호 확장(Brace Expansion)

중괄호 확장은 파일 시스템과 **무관하게** 문자열 조합을 만들어 내는 확장입니다. 글로빙과 달리 실제 파일이 존재하지 않아도 동작하며, Bash의 여러 확장 단계 중 **가장 먼저** 실행됩니다.

```bash
#!/usr/bin/env bash

# 쉼표 목록 확장 (공백 금지!)
echo file_{a,b,c}.txt

# 숫자·문자 범위 확장
echo {1..5}
echo {01..05}
echo {a..e}
echo {10..2..-2}

# 디렉터리 구조를 한 번에 생성
mkdir -p project/{src,tests,docs}/{unit,integration}
```

```text
file_a.txt file_b.txt file_c.txt
1 2 3 4 5
01 02 03 04 05
a b c d e
10 8 6 4 2
```

중괄호 확장은 백업 복사본을 만들 때 아주 편리합니다.

```bash
cp /etc/nginx/nginx.conf{,.bak}
# 확장 결과: cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
```

> **참고**: 중괄호 확장 안에서 변수를 범위로 사용할 수는 없습니다. 예를 들어 `n=5; echo {1..$n}`은 `{1..5}`로 그대로 출력됩니다. 중괄호 확장이 변수 확장보다 먼저 일어나기 때문입니다. 동적 범위가 필요하면 `for ((i = 1; i <= n; i++)); do ... done`을 사용하세요.

## 2. 파일명 글로빙(Globbing)과 `shopt` 옵션

글로빙(경로명 확장)은 패턴을 **실제 존재하는 파일·디렉터리 이름**으로 치환합니다. 정규표현식과 기호가 비슷하지만 의미가 다르므로 반드시 구분해야 합니다.

| 패턴 | 글로빙 의미 | 정규표현식과 비교 |
| --- | --- | --- |
| `*` | 0개 이상의 임의 문자 (`/` 제외) | 정규표현식의 `.*`에 가까움 |
| `?` | 임의의 단일 문자 (`/` 제외) | 정규표현식의 `.`에 가까움 |
| `[abc]` | `a`, `b`, `c` 중 한 문자 | 동일 |
| `[a-z]` | `a`~`z` 범위 중 한 문자 | 동일 |
| `[!0-9]` | 숫자가 아닌 한 문자 (`[^0-9]`도 가능) | 정규표현식은 `[^0-9]` |

> **주의**: 따옴표로 감싼 `"*.txt"`는 글로빙되지 않고 문자 그대로 `*.txt`로 전달됩니다. 반대로 파일 목록을 반복문으로 순회할 때는 `for f in *.txt`처럼 따옴표 없이 패턴을 써야 하지만, 반복문 본문에서 변수를 쓸 때는 반드시 `"$f"`로 따옴표를 감싸야 공백이 포함된 파일명이 깨지지 않습니다.

### 실전에서 꼭 알아야 할 `shopt` 글로빙 옵션

기본 상태에서 `*.log`와 일치하는 파일이 하나도 없으면 Bash는 패턴 문자열 `"*.log"`를 **그대로** 반복문이나 명령어에 넘깁니다. 이런 버그를 막기 위해 `nullglob`, `dotglob`, `globstar`, `extglob` 옵션을 자주 씁니다.

| 옵션 | 효과 |
| --- | --- |
| `shopt -s nullglob` | 일치하는 파일이 없을 때 패턴 문자열 대신 빈 목록(0개 인자)으로 확장 |
| `shopt -s failglob` | 일치하는 파일이 없으면 오류를 내고 명령 실행 중단 |
| `shopt -s dotglob` | `*`가 `.env` 같은 숨김 파일(`.`, `..` 제외)도 포함 |
| `shopt -s globstar` | `**`로 하위 디렉터리를 재귀적으로 탐색 |
| `shopt -s extglob` | `?(pat)`, `*(pat)`, `+(pat)`, `@(pat)`, `!(pat)` 확장 패턴 허용 |

```bash
#!/usr/bin/env bash

shopt -s nullglob globstar extglob

# 일치하는 파일이 없어도 안전하게 0회 실행
logs=(/var/log/**/*.log)
echo "찾은 로그 파일 수: ${#logs[@]}"

# 특정 확장자 제외하고 매칭 (extglob 필요)
for file in !(*.tmp|*.bak); do
    [[ -f "$file" ]] || continue
    echo "처리 대상: $file"
done
```

> **참고**: `extglob` 패턴은 매우 강력합니다. `?(패턴)`은 0~1회, `*(패턴)`은 0회 이상, `+(패턴)`은 1회 이상, `@(패턴1|패턴2)`는 둘 중 정확히 1개, `!(패턴)`은 해당 패턴을 **제외한** 모든 항목과 일치합니다.

## 3. 명령어 치환(Command Substitution)

명령어 치환은 명령어를 서브셸에서 실행하고 그 **표준 출력(`stdout`)**을 현재 명령줄의 문자열로 삽입합니다. 현대 Bash에서는 백틱(`` `...` ``) 대신 **`$(...)`** 문법을 표준으로 사용합니다.

### 왜 백틱보다 `$(...)`가 좋은가?

1. **중첩이 자연스럽습니다**: `$(dirname "$(readlink -f "$0")")`처럼 이스케이프 없이 중첩할 수 있습니다.
2. **가독성이 높습니다**: 작은따옴표(`'`)와 백틱(`` ` ``)을 눈으로 구분하다 실수하는 일을 막아 줍니다.
3. **쿼팅 규칙이 직관적입니다**: `$(...)` 내부는 독립된 명령줄처럼 파싱됩니다.

```bash
#!/usr/bin/env bash

today="$(date +%Y-%m-%d)"
script_dir="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"
line_count="$(wc -l < /etc/hosts)"

echo "오늘 날짜: $today"
echo "스크립트 위치: $script_dir"
echo "/etc/hosts 줄 수: $line_count"
```

### 끝 줄바꿈 제거와 쿼팅 주의

명령어 치환은 출력 끝의 연속된 개행 문자(`\n`)를 모두 제거합니다. 또한 `"$(...)"`처럼 큰따옴표로 감싸지 않으면 출력 안의 공백과 줄바꿈이 단어 분리(word splitting)되고 글로빙까지 적용됩니다.

```bash
#!/usr/bin/env bash

# 나쁜 예: 줄바꿈과 공백이 모두 한 줄 공백으로 뭉개짐
echo $(printf "first line\nsecond line\n")

# 좋은 예: 큰따옴표로 감싸 원형 유지
echo "$(printf "first line\nsecond line\n")"
```

```text
first line second line
first line
second line
```

명령어 치환의 결과를 배열에 한 줄씩 안전하게 담으려면 `mapfile`(또는 `readarray`)을 사용합니다(8장 복습).

```bash
#!/usr/bin/env bash

mapfile -t users < <(cut -d: -f1 /etc/passwd | head -n 5)
printf "사용자: %s\n" "${users[@]}"
```

## 4. 프로세스 치환(Process Substitution)

방금 예제에 등장한 `<(...)`가 바로 **프로세스 치환**입니다. 명령어의 표준 출력을 임시 파일(대개 `/dev/fd/63` 같은 이름 있는 파이프/파일 디스크립터)처럼 보이게 만들어, 파일 경로를 인자로 요구하는 명령어에 파이프 결과를 바로 넘길 수 있게 해 줍니다.

```bash
#!/usr/bin/env bash

# 두 명령어 출력을 임시 파일 없이 바로 비교
diff -u <(sort list_a.txt) <(sort list_b.txt)

# while read 루프가 서브셸에서 돌지 않도록 방지 (핵심 활용!)
count=0
while IFS= read -r line; do
    ((count += 1))
done < <(printf "alpha\nbeta\ngamma\n")

echo "총 줄 수: $count"
```

```text
총 줄 수: 3
```

`printf ... | while read line; do ((count += 1)); done` 형태로 파이프를 쓰면 `while` 루프가 서브셸에서 실행되어 루프가 끝난 뒤 `$count`가 `0`으로 돌아갑니다. 프로세스 치환 `< <(...)`를 사용하면 루프가 **현재 셸**에서 실행되므로 변수를 그대로 유지할 수 있습니다.

## 5. Here Document(`<<EOF`)

Here Document(히어독)는 여러 줄의 텍스트를 명령어의 표준 입력(`stdin`)으로 직접 전달하는 문법입니다. 설정 파일, SQL 쿼리, HTML 템플릿, 사용법(help) 메시지를 스크립트 안에 깔끔하게 포함할 때 필수적입니다.

### 기본 문법과 변수 확장 제어

구분자(관례상 `EOF`, `END`, `MSG` 등)를 따옴표 없이 쓰면 본문 안에서 `$변수`, `$(명령어)`, 백슬래시 이스케이프가 확장됩니다. 구분자를 **작은따옴표나 큰따옴표로 감싸면(`<<'EOF'`)** 본문 전체가 문자 그대로 전달됩니다.

```bash
#!/usr/bin/env bash

APP_NAME="billing-api"
PORT=8080

# 1. 변수 확장 허용
cat <<EOF
[service]
name = ${APP_NAME}
port = ${PORT}
generated_at = $(date +%Y-%m-%d)
EOF

# 2. 변수 확장 차단 (스크립트나 nginx 설정 등 $ 기호가 많은 파일 생성 시 필수)
cat <<'EOF'
server {
    listen 80;
    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF
```

### 들여쓰기와 `<<-EOF`

`<<-EOF`처럼 하이픈(`-`)을 붙이면 본문과 종료 구분자 앞의 **선행 탭(`\t`) 문자**를 제거해 줍니다. 함수나 `if` 블록 안에서 코드 들여쓰기를 깨뜨리지 않고 싶을 때 유용합니다.

```bash
#!/usr/bin/env bash

print_usage() {
	cat <<-EOF
	사용법: mytool [옵션] <대상>
	  -v    상세 로그 출력
	  -h    도움말 표시
	EOF
}

print_usage
```

> **주의**: `<<-EOF`는 **탭(`\t`)만** 제거하며 스페이스 공백은 제거하지 않습니다. 편집기가 탭을 스페이스로 자동 변환하도록 설정되어 있다면 종료 구분자 `EOF`가 인식되지 않아 문법 오류가 발생하므로 주의하세요.

### 파일로 저장하거나 `sudo`와 함께 쓰기

히어독 결과를 파일에 저장할 때 `cat <<EOF > config.ini` 형태를 쓰면 됩니다. 관리자 권한이 필요한 파일에 쓸 때는 `sudo cat <<EOF > /etc/file`이 동작하지 않습니다(리다이렉션은 `sudo`가 아니라 현재 셸 권한으로 수행되기 때문입니다). 대신 `sudo tee`를 사용하세요.

```bash
sudo tee /etc/myapp/app.conf > /dev/null <<EOF
env=production
workers=4
EOF
```

## 6. Here String(`<<<`)

한 줄짜리 문자열이나 변수 값을 명령어의 표준 입력으로 넘길 때는 `echo "$var" | command` 대신 **Here String(`<<<`)**을 쓰면 프로세스 하나를 아끼고 훨씬 간결해집니다.

```bash
#!/usr/bin/env bash

email="admin@example.com"

# 공백/특수문자가 있어도 안전하게 표준 입력으로 전달
IFS='@' read -r user domain <<< "$email"
echo "사용자: $user, 도메인: $domain"

# grep, wc, tr 등과 조합
grep -q "example.com" <<< "$email" && echo "허용된 도메인입니다."
```

```text
사용자: admin, 도메인: example.com
허용된 도메인입니다.
```

> **참고**: Here String은 입력 문자열 끝에 항상 개행 문자(`\n`) 하나를 자동으로 붙여 전달합니다.

## 7. 실전 예제: 정적 리포트 HTML 생성기

중괄호 확장, 명령어 치환, `globstar`, Here Document를 조합해 현재 디렉터리의 Markdown 파일 목록을 간단한 HTML 요약 파일로 생성하는 스크립트입니다.

```bash
#!/usr/bin/env bash

shopt -s nullglob

output_file="${1:-report.html}"
files=(*.md)
generated_at="$(date '+%Y-%m-%d %H:%M:%S')"

{
    cat <<-EOF
	<!DOCTYPE html>
	<html lang="ko">
	<head>
	  <meta charset="UTF-8">
	  <title>문서 목록 리포트</title>
	</head>
	<body>
	  <h1>문서 목록 (${#files[@]}개)</h1>
	  <p>생성 시각: ${generated_at}</p>
	  <ul>
	EOF

    for f in "${files[@]}"; do
        lines="$(wc -l < "$f")"
        printf '    <li>%s (%d줄)</li>\n' "$f" "$lines"
    done

    cat <<-'EOF'
	  </ul>
	</body>
	</html>
	EOF
} > "$output_file"

echo "리포트 생성 완료: $output_file"
```

블록 `{ ... } > "$output_file"`로 감싸면 내부의 모든 `cat`, `printf` 출력이 파일을 한 번만 열어 순차적으로 기록되므로 성능과 코드 가독성이 모두 좋아집니다.

## 요약

- 중괄호 확장(`{a,b}`, `{1..5}`)은 파일 존재 여부와 무관하게 확장 단계 맨 처음에 실행되며, 동적 변수 범위(`{1..$n}`)는 지원하지 않습니다.
- 글로빙(`*`, `?`, `[...]`)은 실제 존재하는 파일명으로 확장됩니다. `nullglob`, `dotglob`, `globstar`, `extglob` 옵션으로 실전 안전성과 표현력을 크게 높일 수 있습니다.
- 명령어 치환은 항상 백틱 대신 `$(...)`를 사용하고, 단어 분리와 글로빙을 막기 위해 큰따옴표(`"$(...)"`)로 감쌉니다.
- 프로세스 치환(`<(...)`)을 이용하면 임시 파일 없이 명령 출력을 파일처럼 전달하거나, `while read` 루프를 현재 셸에서 실행할 수 있습니다.
- 여러 줄 텍스트 입력은 `<<EOF`(확장 허용) 또는 `<<'EOF'`(원문 유지)를 사용하고, 한 줄 변수 입력은 `<<< "$var"`를 사용합니다.

## 연습문제

1. 중괄호 확장 한 줄로 `app/config`, `app/logs`, `app/data` 디렉터리와 각 하위의 `dev`, `prod` 디렉터리를 한 번에 만드는 명령을 작성하세요.
2. 현재 디렉터리에 `.log` 파일이 하나도 없을 때 `for f in *.log; do echo "$f"; done`이 무엇을 출력하는지 확인하고, `shopt -s nullglob`을 켰을 때와 차이를 설명하세요.
3. `find`나 `printf`의 출력을 `while IFS= read -r line`으로 읽어 배열이나 카운터 변수에 누적할 때, 파이프(`|`) 대신 프로세스 치환(`< <(...)`)을 써야 하는 이유를 설명하고 예제 코드를 작성하세요.
4. nginx 설정처럼 `$host`, `$uri`, `$remote_addr`가 포함된 텍스트를 파일에 쓸 때 `<<EOF`와 `<<'EOF'` 중 어느 것을 써야 하는지, 그리고 잘못 선택했을 때 어떤 문제가 발생하는지 설명하세요.
5. 변수 `record="2026-12-22|ERROR|disk full"`을 Here String(`<<<`)과 `IFS='|' read -r`을 이용해 `date`, `level`, `message` 세 변수로 분리해 출력하는 스크립트를 작성하세요.

---

📖 [◀ 이전: 9장. 매개변수 확장과 산술 연산](ch09-매개변수확장과산술연산.md) | [목차](00-목차.md) | [다음: 11장. find와 xargs로 파일 일괄 처리하기 ▶](ch11-find와xargs.md)
