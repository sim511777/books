# 11장. CLI 텍스트 도구: grep과 ripgrep

[◀ 이전: 10장. 백트래킹 폭발, ReDoS와 성능 최적화](ch10-백트래킹폭발_ReDoS와성능최적화.md) | [📖 목차](00-목차.md) | [다음: 12장. sed로 스트림 편집하기 ▶](ch12-sed로스트림편집하기.md)

---

수만 개의 소스 파일이나 수 기가바이트짜리 서버 로그에서 특정 에러를 찾을 때 매번 Python 스크립트를 짤 필요는 없습니다. 터미널에서 곧바로 실행하는 **`grep`**과 그 현대적 후계자인 **`ripgrep(rg)`**만 능숙하게 다뤄도 일상적인 텍스트 탐색 속도가 몇 배 이상 빨라집니다.

이번 장에서는 모든 유닉스 계열 시스템의 표준인 `grep`의 정규식 문법과 필수 옵션을 정리하고, Rust로 작성되어 압도적인 속도와 편의성을 제공하는 `ripgrep`의 실무 워크플로를 익힙니다.

---

## 11.1 `grep`의 세 가지 정규식 모드

`grep`을 쓸 때 가장 자주 헷갈리는 부분은 **이스케이프 규칙이 모드에 따라 다르다**는 점입니다.

| 옵션 | 정규식 규격 | 메타문자 이스케이프 여부 | 특징 |
| :--- | :--- | :--- | :--- |
| 기본 (또는 `-G`) | BRE (기본 정규식) | `\+`, `\?`, `\|`, `\(`, `\)`, `\{` 필요 | 역사적 기본값, 가독성 낮음 |
| **`-E`** (권장) | ERE (확장 정규식) | `+`, `?`, `|`, `(`, `)`, `{` 그대로 사용 | 현대적 정규식 문법과 유사 |
| **`-P`** | PCRE (Perl 호환) | `\d`, `\w`, 전후방탐색(`(?=...)`) 지원 | GNU grep 전용 (macOS 기본 grep 미지원) |
| **`-F`** | 고정 문자열 (리터럴) | 메타문자 해석 안 함 | 가장 빠름, 특수문자 많을 때 안전 |

```bash
# BRE: 괄호와 파이프를 백슬래시로 감싸야 함
grep 'ERROR\|FATAL' app.log

# ERE (-E): 훨씬 읽기 쉬움
grep -E 'ERROR|FATAL' app.log

# PCRE (-P): GNU grep에서 \d, \s, 전방탐색 등 사용 가능
grep -P 'status=(?=[45]\d{2})\d+' access.log

# 고정 문자열 (-F): 정규식 메타문자([, ., *, $)를 문자 그대로 검색
grep -F 'prices[0].value ($USD)' billing.log
```

> [!WARNING]
> macOS에 기본 설치된 BSD `grep`은 `-P`(PCRE) 옵션을 지원하지 않습니다. 운영체제 간 이식성이 필요한 셸 스크립트에서는 `-E`만 쓰거나 `ripgrep`(`rg`)을 사용하세요.

---

## 11.2 실무 필수 `grep` 옵션 정리

자주 쓰는 옵션은 조합해서 몸에 익혀 두면 좋습니다.

| 옵션 | 설명 | 실전 예시 |
| :--- | :--- | :--- |
| `-i` | 대소문자 무시 | `grep -i 'timeout' app.log` |
| `-v` | 매칭되지 않는 줄만 출력 (반전) | `grep -v '^#' nginx.conf` |
| `-n` | 줄 번호 함께 표시 | `grep -n 'TODO' main.py` |
| `-c` | 매칭된 **줄 수**만 카운트 | `grep -c '500 Internal' access.log` |
| `-o` | 전체 줄 대신 **매칭된 부분만** 출력 | `grep -Eo '[0-9]{1,3}(\.[0-9]{1,3}){3}' access.log` |
| `-w` | 단어 단위 전체 일치 | `grep -w 'id' schema.sql` (`user_id`, `uuid` 제외) |
| `-l` / `-L` | 매칭된(또는 안 된) **파일 이름만** 출력 | `grep -rl 'deprecated_fn' src/` |
| `-A N` / `-B N` / `-C N` | 매칭 줄의 뒤(After)/앞(Before)/앞뒤(Context) N줄 표시 | `grep -C 3 'Traceback' app.log` |
| `-r` / `-R` | 디렉터리 재귀 검색 (`-R`은 심볼릭 링크 포함) | `grep -rnE 'SELECT \*' ./src` |

### 실전 예제: 로그에서 에러 전후 맥락 확인 & 빈도 집계

```bash
# 1. 주석과 빈 줄을 제외하고 설정 파일 핵심 내용만 확인
grep -Ev '^\s*(#|$)' /etc/nginx/nginx.conf

# 2. 특정 예외 발생 시 앞 2줄, 뒤 5줄의 스택 트레이스 함께 확인
grep -n -B 2 -A 5 'NullPointerException' app.log

# 3. 로그에서 HTTP 상태 코드별 발생 빈도 집계 (표준 유닉스 파이프라인)
grep -Eo 'HTTP/1\.[01]" [0-9]{3}' access.log \
  | grep -Eo '[0-9]{3}$' \
  | sort \
  | uniq -c \
  | sort -nr
```

출력 예시:

```text
  14820 200
   1204 304
    412 404
     58 500
     11 502
```

---

## 11.3 왜 `ripgrep(rg)`이 압도적으로 빠른가?

`ripgrep`(`rg`)은 Rust의 선형 시간 `regex` 크레이트를 기반으로 만들어진 현대적 CLI 검색 도구입니다. 대규모 코드베이스에서 `grep -rn`보다 **수 배~수십 배** 빠릅니다.

- **선형 시간 보장**: ReDoS에 취약한 패턴도 기본적으로 백트래킹 폭발 없이 처리합니다.
- **스마트 필터링**: `.gitignore`, 숨김 파일(`.git/`), 바이너리 파일을 **자동으로 건너뜁니다**.
- **멀티스레딩**: 디렉터리 탐색과 파일 검색을 여러 CPU 코어에 병렬로 분산합니다.
- **SIMD 가속 리터럴 프리필터**: 정규식의 고정 문자열 조각을 먼저 초고속으로 찾은 뒤에만 주변을 검증합니다.
- **유니코드 기본 지원**: 한글·이모지·다국어 경계 검색이 자연스럽게 동작합니다.

### `grep` vs `ripgrep` 핵심 명령 비교

| 작업 | `grep` | `ripgrep (rg)` |
| :--- | :--- | :--- |
| 현재 폴더 재귀 검색 | `grep -rnE 'foo\|bar' .` | `rg 'foo\|bar'` |
| 파이썬 파일만 검색 | `grep -rn --include='*.py' 'def ' .` | `rg -t py 'def '` |
| 테스트 파일 제외 검색 | `grep -rn --exclude='*_test.go' 'TODO' .` | `rg -g '!*_test.go' 'TODO'` |
| 숨김 파일·`.gitignore` 포함 | 기본 포함 | `rg -uu 'pattern'` (또는 `--hidden --no-ignore`) |
| 매칭 개수 파일별 집계 | `grep -rc 'ERROR' logs/` | `rg -c 'ERROR' logs/` |
| 고정 문자열 검색 | `grep -F 'a[0].b' file` | `rg -F 'a[0].b' file` |
| PCRE2(역참조·전후방탐색) | `grep -P '(\w+)\s+\1' file` | `rg -P '(\w+)\s+\1' file` |

> [!TIP]
> **`rg -S` (smart-case)**는 매우 편리합니다. 검색어가 모두 소문자면 대소문자를 무시하고(`-i`), 대문자가 하나라도 섞여 있으면 자동으로 대소문자를 구분합니다. 셸 별칭(`alias rg='rg -S'`)으로 등록해 두면 생산성이 크게 올라갑니다.

---

## 11.4 `ripgrep` 고급 실전 워크플로

### 1. 파일 타입 및 글롭(glob) 정교하게 필터링

```bash
# 내장된 파일 타입 목록 확인
rg --type-list | head -n 5

# TypeScript와 TSX 파일에서만 useEffect 검색
rg -t ts 'useEffect' src/

# JSON 파일은 빼고, migrations 폴더도 제외
rg -g '*.py' -g '!**/migrations/**' 'raw\('
```

### 2. 멀티라인 검색 (`-U` / `--multiline`)

`grep`은 기본적으로 한 줄씩 처리하므로 여러 줄에 걸친 패턴을 찾기 어렵습니다. `rg -U`는 여러 줄을 하나의 버퍼로 묶어 검색합니다.

```bash
# 여러 줄에 걸쳐 작성된 try ... except: pass 패턴 찾기
rg -U --multiline-dotall 'try:.*?except.*?:\s*pass' -t py

# Go 코드에서 에러를 무시하고 빈 블록을 둔 경우 탐색
rg -U 'if err != nil \{\s*\}' -t go
```

### 3. 검색 결과를 즉시 미리보기 치환 (`-r` / `--replace`)

원본 파일을 건드리지 않고 치환 결과만 안전하게 미리 확인할 수 있습니다.

```bash
# 로그의 이메일을 마스킹해서 표준 출력으로만 확인
rg -o '([A-Za-z0-9._%+-]{2})[A-Za-z0-9._%+-]*(@[A-Za-z0-9.-]+)' \
   -r '${1}***${2}' app.log
```

출력 예시:

```text
ho***@example.co.kr
ad***@company.io
```

> [!NOTE]
> `rg -r`은 원본 파일을 **수정하지 않습니다**. 실제 파일 일괄 수정이 필요하다면 12장의 `sed -i`를 쓰거나, `rg -l`로 대상 파일 목록만 뽑아 Python 스크립트나 `sd` 도구에 넘기는 방식이 가장 안전합니다.

### 4. JSON 구조화 출력 (`--json`)으로 자동화 파이프라인 연동

CI/CD 스크립트나 에디터 플러그인에서 검색 결과를 안정적으로 파싱하고 싶다면 `--json` 옵션을 사용합니다.

```bash
rg --json 'TODO' src/main.py
```

출력 예시 (한 줄당 JSON 객체 1개, NDJSON 형식):

```json
{"type":"begin","data":{"path":{"text":"src/main.py"}}}
{"type":"match","data":{"path":{"text":"src/main.py"},"lines":{"text":"    # TODO: 타임아웃 설정 분리\n"},"line_number":42,"absolute_offset":1120,"submatches":[{"match":{"text":"TODO"},"start":6,"end":10}]}}
{"type":"end","data":{"path":{"text":"src/main.py"},"binary_offset":null,"stats":{"elapsed":{"secs":0,"nanos":215400},"searches":1,"searches_with_match":1,"bytes_searched":2048,"bytes_printed":198,"matched_lines":1,"matches":1}}}
```

이 출력은 `jq`나 Python의 `json.loads()`와 결합해 **코드 품질 리포트**나 **자동 이슈 생성기**를 만들 때 아주 유용합니다.

```bash
# jq로 "파일명:줄번호:내용" 형태만 깔끔하게 추출
rg --json 'TODO' src/ | jq -r 'select(.type=="match") | "\(.data.path.text):\(.data.line_number):\(.data.lines.text | rtrimstr("\n"))"'
```

### 5. 압축 로그(`.gz`) 바로 검색 (`-z`)

서버에 아카이빙된 `.gz` 로그를 일일이 압축 해제하지 않고도 바로 검색할 수 있습니다.

```bash
# zgrep (grep의 압축 파일 래퍼)
zgrep -E '502 Bad Gateway' /var/log/nginx/access.log.*.gz

# ripgrep (-z 옵션)
rg -z '502 Bad Gateway' /var/log/nginx/access.log.*.gz
```

---

## 11.5 대용량 파일·바이너리 검색 시 주의할 점

1. **파일 인코딩 문제**: `grep`과 `rg`는 기본적으로 UTF-8(및 시스템 로캘)을 가정합니다. Windows에서 생성된 `CP949/EUC-KR` 파일은 `rg -E cp949 '검색어' file.txt`처럼 인코딩을 명시해야 한글이 정상적으로 매칭됩니다.
2. **너무 긴 한 줄(Minified JS 등)**: `-o` 없이 검색하면 수십만 자짜리 한 줄이 터미널에 쏟아집니다. `rg -M 120` (`--max-columns 120`) 옵션을 사용하면 너무 긴 줄은 생략하고 요약 메시지만 보여줍니다.
3. **종료 코드(Exit Code) 이해**: `grep`과 `rg` 모두 **매칭 성공 시 `0`, 매칭 없음 시 `1`, 에러 발생 시 `2`**를 반환합니다. 셸 스크립트에서 `set -e`를 켰을 때 매칭 결과가 없다는 이유로 스크립트가 중단되지 않게 주의하세요.

---

## 요약

- `grep`을 사용할 때는 가독성과 호환성을 위해 **ERE 모드(`-E`)**를 기본으로 쓰고, 리터럴 검색에는 **`-F`**를 활용합니다.
- `-i`, `-v`, `-n`, `-c`, `-o`, `-w`, `-C N` 옵션과 파이프라인(`sort | uniq -c | sort -nr`)을 조합하면 별도 스크립트 없이도 강력한 로그 집계가 가능합니다.
- **`ripgrep(rg)`**은 `.gitignore` 자동 무시, 병렬 탐색, 선형 시간 엔진 덕분에 코드베이스 및 대용량 로그 검색에서 사실상 표준 도구로 자리 잡았습니다.
- `rg -t`, `rg -g`, `rg -U`(멀티라인), `rg -r`(치환 미리보기), `rg --json`, `rg -z`(압축 파일) 기능을 익히면 실무 생산성이 크게 향상됩니다.

---

## 연습문제

1. **에러 IP 상위 10개 추출**: Nginx/Apache 로그(`access.log`)에서 HTTP 상태 코드가 `4xx` 또는 `5xx`인 요청을 골라, 클라이언트 IP 주소(줄 맨 앞의 IPv4)별 발생 횟수 상위 10개를 출력하는 `grep` 또는 `rg` 파이프라인 명령어를 작성하세요.
2. **코드베이스 위생 점검**: `rg`를 사용해 현재 디렉터리의 Python(`py`) 파일 중 `tests/` 폴더는 제외하고, `print(` 호출이 있는 파일의 **목록만** 출력하는 명령어를 작성하세요.
3. **멀티라인 주석/함수 검색**: `rg -U`를 사용해 여러 줄에 걸친 Python 함수 정의 중 본문이 `pass`로만 끝나는 빈 함수를 찾는 명령어를 작성해 보세요.
4. **종료 코드 활용**: 셸 스크립트(`bash`)에서 `config.env` 파일에 `DEBUG=true`가 설정되어 있으면 `"경고: 디버그 모드가 켜져 있습니다"`를 출력하고, 없으면 조용히 통과하는 조건문을 `grep -q`로 작성하세요.

---

[◀ 이전: 10장. 백트래킹 폭발, ReDoS와 성능 최적화](ch10-백트래킹폭발_ReDoS와성능최적화.md) | [📖 목차](00-목차.md) | [다음: 12장. sed로 스트림 편집하기 ▶](ch12-sed로스트림편집하기.md)
