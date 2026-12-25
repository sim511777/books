# 13장. awk로 구조화 텍스트 분석하기

[◀ 이전: sed로 스트림 편집하기](ch12-sed로스트림편집하기.md) | [📖 목차](00-목차.md) | [다음: Python re와 regex 모듈 실전 ▶](ch14-Python_re와regex모듈실전.md)

---

`sed`가 줄 단위 편집에 강하다면, `awk`는 **열(필드)로 나뉜 구조화 텍스트를 집계·필터링·재구성**하는 미니 프로그래밍 언어다. CSV, TSV, 공백으로 구분된 시스템 명령 출력(`ps`, `df`, `ss`), 그리고 웹 서버 액세스 로그처럼 레코드와 필드 구조를 가진 데이터는 `awk` 한 줄이면 별도의 Python 스크립트 없이도 즉시 분석할 수 있다.

이 장에서는 `awk`의 `패턴 { 액션 }` 모델, 핵심 내장 변수, 정규 표현식 연산자, 연관 배열을 이용한 그룹 집계, 다중 파일 조인 패턴, 그리고 GNU `awk`(`gawk`) 확장 기능을 다룬다.

---

## 13.1 awk의 실행 모델: `패턴 { 액션 }`

`awk` 프로그램은 기본적으로 **패턴과 액션 쌍의 나열**이다.

```text
BEGIN { 처리 시작 전 1회 실행 }
패턴1 { 액션1 }
패턴2 { 액션2 }
END   { 모든 입력 처리 후 1회 실행 }
```

- 패턴만 있고 액션이 없으면 기본 액션 `{ print }`가 실행된다.
- 액션만 있고 패턴이 없으면 모든 레코드(줄)에 대해 액션이 실행된다.
- 레코드(기본: 한 줄)는 자동으로 필드 구분자(`FS`)로 쪼개져 `$1`, `$2`, ..., `$NF`에 저장되며, `$0`은 레코드 전체를 담는다.

간단한 예제로 시작해 보자. 다음과 같은 주문 로그 `orders.txt`가 있다고 하자.

```text
2026-03-15 api   200 120 15.2
2026-03-15 auth  500 45  310.5
2026-03-15 api   200 98  18.9
2026-03-15 pay   502 12  850.0
2026-03-15 auth  200 210 22.1
```

500번대 상태 코드의 서비스명과 응답 시간만 출력하려면 다음과 같이 실행한다.

```bash
awk '$3 >= 500 { print $2, $3, $5 "ms" }' orders.txt
```

출력:

```text
auth 500 310.5ms
pay 502 850.0ms
```

숫자 비교(`>=`), 문자열 결합(공백으로 나란히 적기), 필드 선택(`$2`, `$3`, `$5`)이 별도 파싱 코드 없이 자연스럽게 동작한다.

---

## 13.2 핵심 내장 변수와 구분자 제어

실무에서 `awk`를 자유자재로 쓰기 위해 반드시 기억해야 할 내장 변수들이다.

| 변수 | 의미 | 기본값 |
| --- | --- | --- |
| `FS` | 입력 필드 구분자 (Input Field Separator, `-F` 옵션으로도 지정) | 공백/탭 연속 (`" "`) |
| `OFS` | 출력 필드 구분자 (Output Field Separator) | 공백 (`" "`) |
| `RS` | 입력 레코드 구분자 (Input Record Separator) | 개행 (`"\n"`) |
| `ORS` | 출력 레코드 구분자 (Output Record Separator) | 개행 (`"\n"`) |
| `NF` | 현재 레코드의 필드 개수 (`$NF`는 마지막 필드) | 자동 계산 |
| `NR` | 전체 입력을 통틀어 현재 레코드 번호 | 1부터 증가 |
| `FNR` | 현재 파일 내에서의 레코드 번호 (다중 파일 처리 시 초기화) | 파일마다 1 |
| `FILENAME` | 현재 처리 중인 입력 파일 이름 | 파일명 |

### `FS`와 `OFS` 활용

콜론(`:`)으로 구분된 `/etc/passwd`에서 일반 사용자 계정(UID ≥ 1000)의 이름과 로그인 셸을 탭으로 출력해 보자.

```bash
awk -F: 'BEGIN { OFS="\t" } $3 >= 1000 && $1 != "nobody" { print $1, $3, $7 }' /etc/passwd
```

`FS`에는 정규 표현식도 지정할 수 있다. 예를 들어 쉼표나 세미콜론 뒤의 선택적 공백까지 구분자로 삼고 싶다면 `-F'[,;][[:space:]]*'`처럼 쓴다.

> [!TIP]
> 기본 `FS=" "`는 **특별한 규칙**을 가진다. 단순히 스페이스 한 칸이 아니라 "앞뒤 공백을 무시하고 연속된 공백/탭을 하나의 구분자로 취급"한다. 반대로 `-F' '`는 문자 그대로 스페이스 한 칸마다 필드를 나눈다.

### `RS`를 바꿔 멀티라인 레코드 다루기

빈 줄로 구분된 블록(문단) 데이터를 처리할 때는 `RS=""`를 지정하면 된다. 이 모드에서는 빈 줄이 레코드 구분자가 되고, 각 줄의 개행이 필드 구분자가 된다.

```bash
cat <<'EOF' | awk 'BEGIN { RS=""; FS="\n"; OFS=" | " } /ERROR/ { print $1, $2 }'
host=web-01
status=OK

host=web-02
status=ERROR timeout
EOF
```

출력:

```text
host=web-02 | status=ERROR timeout
```

---

## 13.3 정규 표현식 매칭과 문자열 함수

`awk`는 확장 정규 표현식(ERE)을 기본으로 사용한다.

- `필드 ~ /정규식/`: 해당 필드가 정규식에 매칭되면 참
- `필드 !~ /정규식/`: 매칭되지 않으면 참
- `/정규식/` (필드 생략): `$0 ~ /정규식/`과 동일

```bash
# 2번째 필드(서비스명)가 api 또는 auth로 시작하고, 상태 코드가 2xx가 아닌 줄
awk '$2 ~ /^(api|auth)/ && $3 !~ /^2/ { print }' orders.txt
```

### 주요 내장 문자열 함수

| 함수 | 설명 |
| --- | --- |
| `length(s)` | 문자열 `s`의 길이 (인자 없으면 `$0`) |
| `substr(s, start, len)` | `start`(1-based)부터 `len`글자 추출 |
| `index(s, target)` | `target`의 첫 위치 반환 (없으면 0) |
| `split(s, arr, sep)` | `sep`로 쪼개 배열 `arr[1]..arr[n]`에 저장, 개수 반환 |
| `sub(r, repl, s)` | `s`에서 `r`의 첫 매칭을 `repl`로 치환 |
| `gsub(r, repl, s)` | `s`에서 `r`의 모든 매칭을 `repl`로 치환 |
| `tolower(s)` / `toupper(s)` | 소문자 / 대문자 변환 |
| `match(s, r)` | 정규식 매칭 시작 위치를 반환하고 `RSTART`, `RLENGTH` 설정 |

예제: 로그의 URL 쿼리 스트링(`?token=...`)을 제거하고 경로만 집계하기 전에 정규화한다.

```bash
echo "GET /api/v1/users?token=secret123&page=2 HTTP/1.1" | \
  awk '{
    url = $2
    sub(/\?.*$/, "", url)
    print $1, url
  }'
```

출력:

```text
GET /api/v1/users
```

---

## 13.4 연관 배열로 그룹별 집계하기

`awk`가 진짜 강력한 이유는 **연관 배열(associative array, 해시맵)**을 별도 선언 없이 바로 쓸 수 있다는 점이다. 존재하지 않는 키에 `++`나 `+=`를 수행하면 자동으로 0에서 시작한다.

앞서 본 `orders.txt`에서 서비스별 요청 건수, 평균 응답 시간, 5xx 에러 건수를 한 번에 구해 보자.

```bash
awk '
{
  svc = $2
  count[svc]++
  sum[svc] += $5
  if ($3 >= 500) err[svc]++
}
END {
  printf "%-8s %6s %8s %10s\n", "SERVICE", "COUNT", "ERR_5XX", "AVG_MS"
  printf "%s\n", "-----------------------------------"
  for (s in count) {
    printf "%-8s %6d %8d %10.2f\n", s, count[s], err[s]+0, sum[s]/count[s]
  }
}' orders.txt
```

출력:

```text
SERVICE   COUNT  ERR_5XX     AVG_MS
-----------------------------------
api           2        0      17.05
auth          2        1     166.30
pay           1        1     850.00
```

`err[s]+0`에 주목하자. 에러가 없는 서비스(`api`)는 `err["api"]`가 빈 문자열이므로 `+0`을 붙여 숫자 `0`으로 출력했다.

### 상위 N개(Top-N) 구하기

`awk`의 `for (k in arr)` 순서는 기본적으로 보장되지 않는다. 결과를 정렬하려면 파이프로 `sort`에 넘기면 깔끔하다.

```bash
awk '{ cnt[$1]++ } END { for (ip in cnt) print cnt[ip], ip }' access.log | \
  sort -rn | head -n 10
```

### 중복 줄 제거(순서 유지!)

`sort -u`는 전체 순서를 바꿔 버리지만, `awk`의 한 줄 관용구(`!seen[$0]++`)는 **원래 순서를 유지**하면서 중복을 제거한다.

```bash
awk '!seen[$0]++' raw_urls.txt
```

이 짧은 표현은 실무에서 매우 자주 쓰인다. 처음 보는 줄은 `seen[$0]`이 0(거짓)이므로 `!`로 참이 되어 출력되고, 후위 증가 `++`에 의해 1이 저장된다. 두 번째 등장부터는 `seen[$0]`이 1 이상(참)이므로 `!`가 거짓이 되어 출력되지 않는다.

---

## 13.5 다중 파일 처리와 `NR == FNR` 조인 패턴

두 개의 텍스트 파일을 특정 키로 조인(SQL `JOIN`처럼)할 때 `awk`의 `NR == FNR` 관용구가 압도적으로 편리하다.

- `users.tsv` (매핑 테이블): `user_id  department`
- `events.tsv` (이벤트 로그): `timestamp  user_id  action`

```bash
awk -F'\t' '
BEGIN { OFS="\t" }
NR == FNR {
  dept[$1] = $2
  next
}
{
  d = ($2 in dept) ? dept[$2] : "UNKNOWN"
  print $1, $2, d, $3
}' users.tsv events.tsv
```

동작 원리:

1. 첫 번째 파일(`users.tsv`)을 읽는 동안에는 전체 레코드 번호(`NR`)와 현재 파일 레코드 번호(`FNR`)가 항상 같다.
2. `NR == FNR` 블록에서 `dept` 배열에 매핑을 적재하고 `next`로 다음 줄로 넘어간다.
3. 두 번째 파일(`events.tsv`)로 넘어가면 `NR > FNR`이 되므로 두 번째 블록이 실행된다. `($2 in dept)`로 키 존재 여부를 안전하게 확인한 뒤(불필요한 빈 키 생성 방지) 부서명을 붙여 출력한다.

> [!IMPORTANT]
> 배열에 키가 있는지 확인할 때는 `if (arr[key] != "")` 대신 `if (key in arr)`를 사용하자. 전자는 존재하지 않는 키를 조회하는 순간 빈 문자열 항목을 배열에 새로 만들어 메모리를 낭비한다.

---

## 13.6 GNU awk(`gawk`) 실전 확장 기능

Linux 환경에 기본 설치된 GNU `awk`(`gawk`)는 POSIX `awk`보다 훨씬 풍부한 기능을 제공한다.

- **캡처 그룹이 있는 `match()`**: 세 번째 인자로 배열을 넘기면 캡처 그룹이 `arr[1]`, `arr[2]`에 들어온다.
- **`FPAT` (필드 패턴 정의)**: 구분자가 아니라 **필드 자체의 모양**을 정규식으로 지정한다. 큰따옴표로 감싼 필드에 쉼표가 섞인 간단한 CSV를 다룰 때 유용하다.
- **`strftime()`**: 타임스탬프 포맷 변환
- **`PROCINFO["sorted_in"]`**: 배열 순회 정렬 순서 제어

예제: `gawk`의 3인자 `match()`로 키=값 쌍 파싱

```bash
echo 'req_id=abc-123 status=500 latency=420ms' | \
  gawk 'match($0, /latency=([0-9]+)ms/, m) { print m[1] }'
```

출력:

```text
420
```

예제: `FPAT`으로 따옴표가 포함된 단순 CSV 읽기

```bash
echo '101,"Seoul, KR",45000' | \
  gawk 'BEGIN { FPAT = "([^,]+)|(\"[^\"]+\")" } { print $1, "|", $2, "|", $3 }'
```

출력:

```text
101 | "Seoul, KR" | 45000
```

> [!WARNING]
> `FPAT`은 큰따옴표 이스케이프(`""`)나 필드 내부 개행 같은 RFC 4180 엣지 케이스까지는 완벽히 처리하지 못한다. 복잡한 CSV는 16장에서 다룰 Python `csv` 모듈 같은 전용 파서를 사용하자.

---

## 13.7 실무 `awk` 원라이너 모음

```bash
# 1. 응답 시간(5번째 열)의 최솟값, 최댓값, 평균 구하기
awk 'NR==1 { min=max=$5 } { if($5<min) min=$5; if($5>max) max=$5; sum+=$5; n++ }
     END { printf "min=%.2f max=%.2f avg=%.2f\n", min, max, sum/n }' orders.txt

# 2. HTTP 상태 코드 대역별(2xx, 4xx, 5xx) 카운트 (Combined Log Format: $9)
awk '{ cls=int($9/100)"xx"; c[cls]++ } END { for (k in c) print k, c[k] }' access.log | sort

# 3. 빈 줄 제거
awk 'NF' input.txt

# 4. 특정 열의 값이 0이 아닌 줄만 합산
awk -F, 'NR>1 && $4 > 0 { total += $4 } END { print total }' sales.csv

# 5. 탭으로 구분된 파일에서 2번째 열과 3번째 열의 위치 바꾸기
awk -F'\t' 'BEGIN { OFS="\t" } { t=$2; $2=$3; $3=t; print }' data.tsv

# 6. 파일별 줄 수 요약 (END가 아닌 ENDFILE 사용, gawk)
gawk 'ENDFILE { print FILENAME, FNR }' *.log
```

---

## 요약

- `awk`는 `패턴 { 액션 }` 구조로 입력 레코드를 필드로 자동 분리해 필터링·변환·집계를 수행한다.
- `FS`/`OFS`, `RS`/`ORS`, `NF`, `NR`, `FNR`를 이해하면 구분자가 제각각인 텍스트도 손쉽게 다룰 수 있다.
- 연관 배열로 그룹별 합계·평균·에러율 집계를 코드 몇 줄로 구현할 수 있으며, `!seen[$0]++`는 순서 유지 중복 제거 관용구다.
- `NR == FNR` 패턴은 두 텍스트 파일을 키 기준으로 조인할 때 필수적이다.
- GNU `awk`(`gawk`)의 3인자 `match()`와 `FPAT`은 정규식 추출과 단순 CSV 처리에 매우 유용하지만, 정식 RFC 4180 CSV/JSON은 전용 파서를 써야 한다.

---

## 연습문제

1. 콜론(`:`)으로 구분된 파일에서 마지막 필드(`$NF`)가 `/bin/bash`인 줄의 첫 번째 필드(`$1`)만 출력하고, 총 몇 개 인지 마지막 줄에 `Total: N` 형식으로 출력하는 `awk` 명령을 작성하시오.
2. 다음과 같은 `metrics.log`에서 서비스별 평균 지연 시간(ms)을 계산하고, 평균이 100ms 이상인 서비스만 출력하는 `awk` 스크립트를 작성하시오.
   ```text
   api 45
   search 120
   api 55
   search 180
   auth 90
   ```
3. `NR == FNR` 관용구를 사용해 `blocklist.txt`(한 줄에 IP 하나)에 포함된 IP가 `access.log`(첫 번째 필드가 IP)에 등장할 때만 출력하는 `awk` 명령을 작성하시오.
4. `awk`에서 키 존재 여부를 확인할 때 `if (arr[k] != "")`보다 `if (k in arr)`를 권장하는 이유를 설명하시오.

---

[◀ 이전: sed로 스트림 편집하기](ch12-sed로스트림편집하기.md) | [📖 목차](00-목차.md) | [다음: Python re와 regex 모듈 실전 ▶](ch14-Python_re와regex모듈실전.md)
