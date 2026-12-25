# 16장. CSV, JSON, 로그 파싱 실무

[◀ 이전: JavaScript, Go, Rust 정규식 비교](ch15-JavaScript_Go_Rust정규식비교.md) | [📖 목차](00-목차.md) | [다음: 인코딩, UTF-8, BOM과 정규화 ▶](ch17-인코딩_UTF8_BOM과정규화.md)

실무에서 텍스트 처리를 하다 보면 정규 표현식이 만능 망치처럼 보일 때가 있습니다. 쉼표로 구분된 CSV, 중괄호로 감싸인 JSON, 공백으로 나뉜 웹 서버 로그를 보면 "정규식 한 줄이면 끝나겠는데?"라는 유혹을 받기 쉽습니다. 하지만 **정규식을 쓰지 말아야 할 곳**을 정확히 아는 것이 실무자의 핵심 역량입니다. 이 장에서는 정규 표현식과 전용 파서(parser)의 경계를 명확히 긋고, CSV·JSON/JSONL·비정형 로그를 안전하고 효율적으로 파싱하는 실전 패턴을 다룹니다.

## 16.1 정규 표현식과 전용 파서의 경계

이론적으로 정규 표현식은 **정규 언어(regular language)**를 인식합니다. 짝이 맞는 괄호나 임의 깊이로 중첩된 구조는 **문맥 자유 언어(context-free language)** 이상에 속하므로, 표준 정규식(재귀 확장을 사용하지 않는 한)으로 안전하게 파싱할 수 없습니다.

> [!WARNING]
> 흔히 "HTML/XML이나 중첩된 JSON을 정규식으로 파싱하지 말라"고 조언하는 이유는 단순한 취향 문제가 아니라 계산 이론적 한계와 이스케이프(escape) 규칙의 복잡성 때문입니다. 정규식으로 임시 해결하면 공백 하나, 주석 하나, 따옴표 이스케이프 하나로 프로덕션 장애가 발생합니다.

```mermaid
flowchart TD
    A[입력 텍스트 수신] --> B{구조가 중첩되거나<br/>복잡한 이스케이프가 있는가?}
    B -->|예: JSON, XML, HTML, YAML| C[전용 파서 사용<br/>json / jq / lxml / yaml]
    B -->|예: RFC 4180 CSV| D[CSV 파서 사용<br/>csv / Miller / DuckDB]
    B -->|아니오: 평탄한 라인 형식| E{정형 구분자만 있는가?}
    E -->|예: 단순 TSV, 키=값| F[split / awk / cut]
    E -->|아니오: 반정형 로그, 패턴 추출| G[정규 표현식 사용<br/>re / rg / sed]
    C --> H[추출된 문자열 필드 내부 검증·정제에 정규식 결합]
    D --> H
```

가장 이상적인 실무 전략은 **하이브리드 접근법**입니다. 전체 구조는 전용 파서에게 맡기고, 파서가 꺼내 준 **개별 문자열 필드의 검증·치환·세부 추출**에만 정규 표현식을 사용합니다.

| 데이터 형식 | 권장 1차 도구 | 정규 표현식 사용이 적합한 지점 |
| :--- | :--- | :--- |
| **CSV / TSV** | Python `csv`, `pandas`, `mlr`(Miller) | 개별 컬럼 값의 형식 검증(이메일, 전화번호), 정제 |
| **JSON / JSONL** | Python `json`, `jq`, `orjson` | 특정 문자열 값 내부에서 버전·코드·경로 추출 |
| **HTML / XML** | `BeautifulSoup`, `lxml`, `html.parser` | 태그에서 추출한 텍스트 노드의 패턴 매칭 |
| **Nginx / Apache 로그** | 컴파일된 정규 표현식(`re`) | 전체 라인 구조 분해(명명된 캡처 그룹) |
| **애플리케이션 멀티라인 로그** | 상태 기반 라인 누적기 + 정규식 | 새 로그 엔트리의 시작(타임스탬프) 판별 |
| **SQL / 소스 코드** | AST 파서(`sqlglot`, `tree-sitter`) | 단순 토큰 검색(리팩터링 후보 탐색) |

---

## 16.2 CSV 파싱 실무: 단순 분할이 실패하는 이유

많은 개발자가 CSV를 처리할 때 `line.split(",")`이나 `[^,]+` 같은 정규식을 먼저 떠올립니다. 하지만 실제 업무용 CSV(RFC 4180 기준)에는 다음 세 가지 지뢰가 항상 숨어 있습니다.

1. **따옴표 안의 쉼표**: `"서울특별시 강남구, 테헤란로 123"`
2. **이스케이프된 큰따옴표(`""`)**: `"상품명: ""초경량"" 노트북"`
3. **셀 내부의 줄바꿈(`\n`)**: 한 레코드가 여러 줄에 걸쳐 이어짐

### 잘못된 접근 vs 올바른 접근 비교

다음과 같은 CSV 데이터가 있다고 가정해 봅시다.

```text
id,name,address,note
1,"김민수","서울시 강남구, 역삼동","배송 시 ""문 앞"" 요청"
2,"이서연","부산시 해운대구","부재 시
경비실 보관"
```

정규식과 `csv.DictReader`의 결과를 Python으로 비교해 보겠습니다.

```python
import csv
import io
import re

raw_csv = '''id,name,address,note
1,"김민수","서울시 강남구, 역삼동","배송 시 ""문 앞"" 요청"
2,"이서연","부산시 해운대구","부재 시
경비실 보관"
'''

# 1) 잘못된 방식: 단순 split / 단순 정규식
print("=== 단순 split 결과 (오류) ===")
for line in raw_csv.strip().splitlines()[1:]:
    print(re.split(r",", line))

# 2) 올바른 방식: 표준 csv 모듈
print("\n=== csv.DictReader 결과 (정상) ===")
reader = csv.DictReader(io.StringIO(raw_csv))
for row in reader:
    print(dict(row))
```

실행 결과는 다음과 같습니다.

```text
=== 단순 split 결과 (오류) ===
['1', '"김민수"', '"서울시 강남구', ' 역삼동"', '"배송 시 ""문 앞"" 요청"']
['2', '"이서연"', '"부산시 해운대구"', '"부재 시']
['경비실 보관"']

=== csv.DictReader 결과 (정상) ===
{'id': '1', 'name': '김민수', 'address': '서울시 강남구, 역삼동', 'note': '배송 시 "문 앞" 요청'}
{'id': '2', 'name': '이서연', 'address': '부산시 해운대구', 'note': '부재 시\n경비실 보관'}
```

단순 `split`은 1번 행의 주소를 두 컬럼으로 쪼개고, 2번 행의 멀티라인 메모를 아예 별도의 행으로 파괴해 버립니다.

> [!TIP]
> Python에서 CSV 파일을 열 때는 항상 `newline=""` 옵션을 지정하세요. `open("data.csv", "r", encoding="utf-8-sig", newline="")`처럼 열어야 `csv` 모듈이 셀 내부의 `\r\n`과 `\n`을 정확히 처리합니다. `encoding="utf-8-sig"`는 17장에서 자세히 다룰 BOM 문제도 자동으로 해결해 줍니다.

### 파싱 후 정규식으로 컬럼 검증하기

CSV 파싱이 끝난 뒤에야 정규식이 안전하게 빛을 발합니다. 아래 예제는 `csv.DictReader`로 데이터를 읽은 뒤, 이메일과 휴대폰 번호 형식을 정규식으로 검증하고 하이픈을 정규화합니다.

```python
import csv
import io
import re

EMAIL_RE = re.compile(r"^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$")
PHONE_RE = re.compile(r"^(?:010|011|016|017|018|019)[-\s]?(\d{3,4})[-\s]?(\d{4})$")

sample = """name,email,phone
박지훈,jh.park@example.com,010-1234-5678
최유리,invalid-email,010 9876 5432
정우성,ws.jung@company.co.kr,02-123-4567
"""

for idx, row in enumerate(csv.DictReader(io.StringIO(sample)), start=2):
    email_ok = bool(EMAIL_RE.match(row["email"].strip()))
    phone_m = PHONE_RE.match(row["phone"].strip())
    norm_phone = f"010-{phone_m.group(1)}-{phone_m.group(2)}" if phone_m else "형식오류"
    print(f"행 {idx}: {row['name']} | 이메일={email_ok} | 전화={norm_phone}")
```

```text
행 2: 박지훈 | 이메일=True | 전화=010-1234-5678
행 3: 최유리 | 이메일=False | 전화=010-9876-5432
행 4: 정우성 | 이메일=True | 전화=형식오류
```

### 구분자 자동 감지와 `csv.Sniffer`

외부 기관에서 받은 CSV 파일이 쉼표(`,`) 대신 탭(`\t`)이나 세미콜론(`;`)을 쓸 때도 있습니다. `csv.Sniffer`를 활용하면 첫 몇 KB를 샘플링해 구분자를 추정할 수 있습니다. 다만 샘플이 너무 짧거나 불규칙하면 오판할 수 있으므로 후보 구분자를 `delimiters=",;\t|"`로 제한하는 것이 안전합니다.

```python
import csv

def open_dialect(sample_text: str) -> csv.Dialect:
    return csv.Sniffer().sniff(sample_text, delimiters=",;\t|")
```

---

## 16.3 JSON과 JSONL(NDJSON) 파싱 실무

JSON은 **키 순서가 보장되지 않고**, **임의 깊이로 중첩**될 수 있으며, **유니코드 이스케이프(`\uD55C`)**와 **문자열 내부의 `\"`, `}`, `,`**를 허용합니다. 따라서 `"user"\s*:\s*"([^"]+)"` 같은 정규식은 다음 상황에서 즉시 깨집니다.

- 값 내부에 이스케이프된 따옴표(`"He said \"hi\""`)가 있을 때
- 같은 이름의 키(`"id"`)가 상위 객체와 하위 객체 모두에 존재할 때
- 한글이 `\ud55c\uae00`처럼 유니코드 이스케이프 형태로 직렬화되어 있을 때

### 대용량 스트리밍에는 JSONL과 `json` 모듈

최근 로그와 데이터 파이프라인은 거대한 JSON 배열 대신 한 줄에 하나의 JSON 객체를 담는 **JSONL(JSON Lines / NDJSON)** 형식을 널리 사용합니다. 줄 단위로 처리할 수 있어 메모리 사용량이 O(1)에 가깝고, 깨진 줄 하나를 건너뛰기도 쉽습니다.

```python
import json
import re

ERROR_CODE_RE = re.compile(r"\b(ERR-[A-Z]{2,4}-\d{3,4})\b")

jsonl_stream = [
    '{"ts":"2026-03-10T09:00:01Z","level":"INFO","msg":"started"}',
    '{"ts":"2026-03-10T09:00:05Z","level":"ERROR","msg":"DB failed: [ERR-DB-0501] timeout"}',
    'corrupted line not json',
    '{"ts":"2026-03-10T09:00:08Z","level":"ERROR","msg":"Auth \\"token\\" expired (ERR-AUTH-102)"}',
]

for lineno, line in enumerate(jsonl_stream, start=1):
    try:
        record = json.loads(line)
    except json.JSONDecodeError:
        print(f"[경고] {lineno}행 JSON 파싱 실패: {line!r}")
        continue

    if record.get("level") == "ERROR":
        m = ERROR_CODE_RE.search(record.get("msg", ""))
        code = m.group(1) if m else "UNKNOWN"
        print(f"[{record['ts']}] 에러코드={code} | 메시지={record['msg']}")
```

```text
[2026-03-10T09:00:05Z] 에러코드=ERR-DB-0501 | 메시지=DB failed: [ERR-DB-0501] timeout
[경고] 3행 JSON 파싱 실패: 'corrupted line not json'
[2026-03-10T09:00:08Z] 에러코드=ERR-AUTH-102 | 메시지=Auth "token" expired (ERR-AUTH-102)
```

### CLI에서는 `jq`와 정규식(`test`/`match`) 결합

터미널에서 JSONL 로그를 빠르게 필터링할 때는 `grep`으로 JSON 키를 억지로 긁기보다 **`jq`**를 쓰는 것이 압도적으로 정확합니다. `jq`는 내장 정규식 함수(`test`, `match`, `capture`, `sub`)를 제공합니다.

```bash
# level이 ERROR이고 msg 안에 ERR-DB-로 시작하는 코드가 있는 항목만 추출
jq -c 'select(.level == "ERROR" and (.msg | test("ERR-DB-\\d{3,4}")))' app.jsonl

# 명명된 캡처 그룹으로 에러 코드만 뽑아 TSV로 출력
jq -r 'select(.level == "ERROR") | [.ts, (.msg | capture("(?<code>ERR-[A-Z]+-\\d+)").code)] | @tsv' app.jsonl
```

> [!NOTE]
> `jq`의 정규식 엔진은 Oniguruma 기반이므로 14~15장에서 본 PCRE 호환 기능 상당수를 지원합니다. 다만 JSON 문자열 리터럴 안에 쓰기 때문에 역슬래시를 두 번(`\\d`, `\\s`) 이스케이프해야 합니다.

---

## 16.4 HTML·XML은 왜 정규식으로 파싱하면 안 되는가

간단한 웹 스크래핑이나 설정 XML을 다룰 때 `<title>(.*?)</title>` 같은 정규식을 쓰기 쉽지만, 다음 상황만 되어도 매칭이 실패합니다.

- `<title lang="ko">소개</title>`처럼 속성이 추가된 경우
- 주석 `<!-- <title>임시</title> -->` 안에 같은 태그가 들어 있는 경우
- `<title>`과 `</title>` 사이에 줄바꿈이 있는 경우
- `<script>`나 CDATA 블록 안에 태그 모양의 문자열이 들어 있는 경우

Python에서는 표준 라이브러리인 `html.parser`·`xml.etree.ElementTree`, 또는 외부 라이브러리인 `BeautifulSoup`·`lxml`로 DOM 트리를 만든 뒤 텍스트 노드에만 정규식을 적용하세요.

```python
from bs4 import BeautifulSoup
import re

html = """
<html><body>
  <!-- <span class="price">999,999원</span> -->
  <div class="item">
    <span class="name">기계식 키보드</span>
    <span class="price">129,000원 (무료배송)</span>
  </div>
</body></html>
"""

soup = BeautifulSoup(html, "html.parser")
for span in soup.select("span.price"):
    m = re.search(r"([\d,]+)원", span.get_text())
    if m:
        price = int(m.group(1).replace(",", ""))
        print(f"추출된 가격: {price}")
```

```text
추출된 가격: 129000
```

주석 처리된 `999,999원`은 파서가 자동으로 무시했고, 실제 상품 가격 `129000`만 정수형으로 깔끔하게 추출되었습니다.

---

## 16.5 실전 로그 파싱: 단일 라인과 멀티라인 스택 트레이스

로그는 정규 표현식이 진가를 발휘하는 대표적인 영역입니다. 다만 **한 줄짜리 정형 로그**와 **여러 줄로 이어지는 스택 트레이스 로그**는 접근법이 다릅니다.

### Nginx Combined Log Format 파싱

표준 Combined Log Format은 다음과 같습니다.

```text
192.168.1.10 - - [10/Mar/2026:14:22:01 +0900] "GET /api/items?page=2 HTTP/1.1" 200 1543 "https://example.com/" "Mozilla/5.0"
```

명명된 캡처 그룹과 `re.VERBOSE` 플래그를 사용하면 가독성과 유지보수성이 뛰어난 파서를 만들 수 있습니다. 이스케이프된 따옴표(`\"`)가 User-Agent나 Referer에 포함될 가능성도 고려해 `(?P<ua>(?:\\.|[^"\\])*)` 대신 실무에서는 안전한 부정 문자 클래스 `[^"]*` 또는 이스케이프 허용 패턴을 사용하되 백트래킹 폭발이 없는지 반드시 점검해야 합니다.

```python
import re

LOG_PATTERN = re.compile(
    r"""
    ^(?P<ip>\S+)                        # 클라이언트 IP
    \s+(?P<ident>\S+)                   # ident (보통 -)
    \s+(?P<user>\S+)                    # 인증 사용자
    \s+\[(?P<time>[^\]]+)\]             # [타임스탬프]
    \s+"(?P<method>[A-Z]+)              # HTTP 메서드
        \s+(?P<path>\S+)                # 요청 경로
        \s+HTTP/(?P<http_ver>[\d.]+)"   # HTTP 버전
    \s+(?P<status>\d{3})                # 상태 코드
    \s+(?P<bytes>\d+|-)                 # 응답 바이트
    \s+"(?P<referer>(?:\\.|[^"\\])*)"   # Referer (이스케이프 허용)
    \s+"(?P<ua>(?:\\.|[^"\\])*)"        # User-Agent
    $
    """,
    re.VERBOSE,
)

line = (
    '203.0.113.42 - kim [10/Mar/2026:14:22:01 +0900] '
    '"GET /search?q=regex HTTP/1.1" 200 4096 "-" "curl/8.5.0"'
)
m = LOG_PATTERN.match(line)
if m:
    print(m.groupdict())
```

### 멀티라인 로그(스택 트레이스) 상태 기반 파싱

Java, Python, Go 애플리케이션의 예외 로그는 타임스탬프로 시작하는 본문 아래에 수십 줄의 스택 트레이스가 들여쓰기되어 이어집니다. 이때 파일 전체를 메모리에 올려 `re.DOTALL`로 긁으려 하면 **메모리 낭비**와 **백트래킹 지연**이 발생합니다. 대신 **"새 로그 시작 패턴을 만날 때마다 이전 버퍼를 방출(flush)하는 상태 기반 누적기"**를 작성하세요.

```python
import re
from typing import Iterator

LOG_START_RE = re.compile(
    r"^(?P<ts>\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2})\s+"
    r"\[(?P<level>INFO|WARN|ERROR|DEBUG)\]\s+(?P<msg>.*)$"
)

def iter_log_entries(lines: Iterator[str]) -> Iterator[dict]:
    current = None
    for raw_line in lines:
        line = raw_line.rstrip("\r\n")
        m = LOG_START_RE.match(line)
        if m:
            if current is not None:
                yield current
            current = {
                "ts": m.group("ts"),
                "level": m.group("level"),
                "msg": m.group("msg"),
                "extra": [],
            }
        elif current is not None:
            current["extra"].append(line)
    if current is not None:
        yield current

sample_lines = [
    "2026-03-10 14:30:01 [INFO] 요청 처리 시작",
    "2026-03-10 14:30:02 [ERROR] 주문 생성 실패",
    "Traceback (most recent call last):",
    '  File "order.py", line 42, in create_order',
    "ValueError: 재고가 부족합니다",
    "2026-03-10 14:30:03 [INFO] 롤백 완료",
]

for entry in iter_log_entries(iter(sample_lines)):
    print(entry["ts"], entry["level"], entry["msg"], f"(추가줄: {len(entry['extra'])})")
```

```text
2026-03-10 14:30:01 INFO 요청 처리 시작 (추가줄: 0)
2026-03-10 14:30:02 ERROR 주문 생성 실패 (추가줄: 3)
2026-03-10 14:30:03 INFO 롤백 완료 (추가줄: 0)
```

이 방식은 파일 크기가 수 GB여도 한 번에 한 엔트리만큼의 메모리만 사용하므로 프로덕션 환경에서 매우 안전합니다.

---

## 요약

- 정규 표현식은 **정규 언어** 기반이므로 중첩 구조(JSON, HTML, XML, 소스 코드)나 복잡한 이스케이프 규칙(RFC 4180 CSV)을 전체 파싱하는 데 적합하지 않습니다.
- 실무에서는 **전용 파서(`csv`, `json`, `jq`, `BeautifulSoup`)로 구조를 분해한 뒤, 추출된 개별 필드의 검증·세부 추출에만 정규식을 결합**하는 하이브리드 패턴을 기본으로 삼습니다.
- 정형 단일 라인 로그(Nginx/Apache)는 `re.VERBOSE`와 명명된 캡처 그룹으로 파싱하고, 멀티라인 스택 트레이스 로그는 시작 패턴을 감지하는 **상태 기반 스트리밍 누적기**로 처리합니다.

## 연습문제

1. 본문의 RFC 4180 CSV 예제에 `email` 컬럼을 추가하고, Python `csv.DictReader`와 정규식을 사용해 잘못된 이메일이나 셀 내부 줄바꿈이 포함된 행 번호만 리포트하는 스크립트를 작성해 보세요.
2. `app.jsonl` 파일에서 `status` 값이 `500` 이상이면서 `path` 필드가 `/api/v\d+/orders` 패턴에 일치하는 레코드만 필터링하는 `jq` 명령어를 작성해 보세요.
3. 멀티라인 로그 파서 `iter_log_entries`를 수정하여, 로그 레벨이 `ERROR`인 엔트리만 추출하고 `extra` 줄에서 가장 마지막 예외 라인(예: `ValueError: ...`)을 정규식으로 분리해 출력해 보세요.
4. `LOG_PATTERN`에서 HTTP 요청 경로가 `"GET /a\"b HTTP/1.1"`처럼 비정상적으로 따옴표가 포함된 악성 라인을 입력했을 때 안전하게 거부(매칭 실패)되는지 테스트하고, 그 결과를 바탕으로 파싱 실패 라인 처리 전략을 설계해 보세요.

[◀ 이전: JavaScript, Go, Rust 정규식 비교](ch15-JavaScript_Go_Rust정규식비교.md) | [📖 목차](00-목차.md) | [다음: 인코딩, UTF-8, BOM과 정규화 ▶](ch17-인코딩_UTF8_BOM과정규화.md)
