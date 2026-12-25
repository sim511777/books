# 14장. Python re와 regex 모듈 실전

[◀ 이전: awk로 구조화 텍스트 분석하기](ch13-awk로구조화텍스트분석하기.md) | [📖 목차](00-목차.md) | [다음: JavaScript, Go, Rust 정규식 비교 ▶](ch15-JavaScript_Go_Rust정규식비교.md)

---

CLI 도구(`grep`, `sed`, `awk`)로 탐색과 일회성 분석을 마쳤다면, 애플리케이션 코드와 안정적인 데이터 파이프라인으로 옮겨 갈 차례다. Python의 표준 `re` 모듈은 간결한 API와 명확한 `Match` 객체를 제공하지만, 유니코드 속성(`\p{Hangul}`), 가변 길이 후방 탐색, 원자적 그룹 등 고급 기능이 필요할 때는 서드파티 `regex` 모듈이 훌륭한 확장 선택지가 된다.

이 장에서는 `re` 모듈의 핵심 함수와 플래그, `re.compile()`과 캐싱 동작, 콜백 기반 치환과 제로카피 대용량 처리, 그리고 `re`와 `regex` 모듈의 실무 비교를 코드 중심으로 살펴본다.

---

## 14.1 `re` 모듈의 핵심 함수와 매칭 범위 차이

Python에서 정규 표현식 패턴을 작성할 때는 백슬래시 이중 이스케이프를 피하기 위해 항상 **raw string(`r"..."`)**을 사용한다.

| 함수 | 검색 위치 | 반환값 | 대표 용도 |
| --- | --- | --- | --- |
| `re.search(pat, s)` | 문자열 **전체** | 첫 `Match` 또는 `None` | 본문 내 패턴 존재 확인/추출 |
| `re.match(pat, s)` | 문자열 **시작**만 | `Match` 또는 `None` | 접두사 검증 |
| `re.fullmatch(pat, s)` | 문자열 **전체 일치** | `Match` 또는 `None` | 이메일·코드·ID 형식 검증 |
| `re.findall(pat, s)` | 전체 (비중첩) | `list[str]` 또는 `list[tuple]` | 모든 매칭 값 목록 추출 |
| `re.finditer(pat, s)` | 전체 (비중첩) | `Iterator[Match]` | 메모리 절약, 위치 정보 필요 |
| `re.sub(pat, repl, s)` | 전체 치환 | 치환된 `str` | 마스킹·정규화 |
| `re.subn(pat, repl, s)` | 전체 치환 | `(str, count)` | 치환 건수까지 필요할 때 |
| `re.split(pat, s)` | 구분자 매칭 | `list[str]` | 다중 구분자 분할 |

> [!WARNING]
> 입력값 검증에 `re.match()`를 쓰면 흔한 보안/검증 버그가 발생한다. 예를 들어 `re.match(r"\d{4}", "2026abc")`는 성공해 버린다. 문자열 전체가 형식에 맞는지 검사하려면 반드시 `re.fullmatch()`(또는 `\A...\Z`)를 사용하자.

### `Match` 객체와 명명된 그룹

`re.finditer()`나 `re.search()`가 반환하는 `Match` 객체는 캡처 그룹과 오프셋 정보를 깔끔하게 제공한다.

```python
import re

LOG_LINE = re.compile(
    r"""
    ^(?P<ts>\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2})  # 타임스탬프
    \s+\[(?P<level>DEBUG|INFO|WARN|ERROR)\]         # 로그 레벨
    \s+(?P<service>[\w-]+):                         # 서비스명
    \s+(?P<msg>.*)$                                 # 메시지
    """,
    re.VERBOSE,
)

line = "2026-03-15 14:22:09 [ERROR] payment-api: timeout after 3000ms"
if m := LOG_LINE.fullmatch(line):
    print(m.groupdict())
    print("level span:", m.span("level"))
```

출력:

```text
{'ts': '2026-03-15 14:22:09', 'level': 'ERROR', 'service': 'payment-api', 'msg': 'timeout after 3000ms'}
level span: (21, 26)
```

`re.VERBOSE`(`re.X`) 플래그를 사용하면 정규식을 여러 줄로 나누고 주석을 달 수 있어, 팀 코드 리뷰 시 가독성이 극적으로 좋아진다. 단, `re.VERBOSE` 모드에서는 공백이 무시되므로 실제 공백을 매칭하려면 `\s` 또는 `[ ]`를 써야 한다.

---

## 14.2 주요 플래그와 `re.compile()` 캐싱

| 플래그 | 축약 | 설명 |
| --- | --- | --- |
| `re.IGNORECASE` | `re.I` | 대소문자 무시 |
| `re.MULTILINE` | `re.M` | `^`, `$`가 각 줄의 시작/끝에도 매칭 |
| `re.DOTALL` | `re.S` | `.`이 개행 문자(`\n`)까지 포함해 매칭 |
| `re.VERBOSE` | `re.X` | 공백 무시 및 `#` 주석 허용 |
| `re.ASCII` | `re.A` | `\w`, `\d`, `\s`, `\b`를 ASCII 범위로 제한 |
| `re.UNICODE` | `re.U` | Python 3의 기본값 (명시 불필요) |

Python의 `re` 모듈은 내부적으로 최근 사용한 패턴을 캐시한다(기본 512개). 그럼에도 반복문 안에서 같은 패턴을 수만 번 호출하거나 여러 모듈에서 재사용할 때는 모듈 최상단에 `re.compile()`로 상수화하는 것이 좋다.

- 매 호출마다 캐시 딕셔너리 조회 비용이 사라진다.
- 패턴과 플래그가 한 곳에 모여 중복 정의와 오타를 막아 준다.
- 잘못된 정규식 문법 오류(`re.error`)를 런타임 중간이 아니라 임포트 시점에 즉시 발견할 수 있다.

---

## 14.3 `re.sub()` 콜백과 `re.findall()` 주의점

### 콜백 함수로 동적 치환하기

치환 문자열만으로 해결하기 어려운 마스킹, 단위 변환, 템플릿 치환은 `re.sub()`의 `repl` 인자에 함수를 넘기면 된다.

```python
import re

CARD_RE = re.compile(r"\b(\d{4})-(\d{4})-(\d{4})-(\d{4})\b")

def mask_card(m: re.Match[str]) -> str:
    return f"{m.group(1)}-****-****-{m.group(4)}"

text = "결제 카드: 4532-1234-5678-9010 (보조: 5111-2222-3333-4444)"
masked, count = CARD_RE.subn(mask_card, text)
print(f"{count}건 마스킹:", masked)
```

출력:

```text
2건 마스킹: 결제 카드: 4532-****-****-9010 (보조: 5111-****-****-4444)
```

### `re.findall()`의 함정

`re.findall()`은 패턴에 **캡처 그룹이 하나라도 있으면 전체 매칭 대신 그룹 내용만 반환**한다.

```python
import re

text = "v1.2, v2.10, v3.0"

# 캡처 그룹 () 때문에 ('1', '2') 같은 튜플만 반환되지 않도록 (?:...) 사용
print(re.findall(r"v(\d+)\.(\d+)", text))      # [('1', '2'), ('2', '10'), ('3', '0')]
print(re.findall(r"v(?:\d+)\.(?:\d+)", text))  # ['v1.2', 'v2.10', 'v3.0']
```

> [!TIP]
> 그룹화가 필요하지만 캡처 결과를 따로 꺼내지 않을 때는 항상 비캡처 그룹 `(?:...)`을 사용하자. `re.findall()`의 반환 타입이 꼬이는 문제를 원천 차단한다.

### 사용자 입력 이스케이프: `re.escape()`

검색어를 외부 입력으로 받을 때 `.`, `+`, `(`, `[` 같은 메타문자가 섞여 있으면 의도치 않은 매칭이나 `re.error`가 발생한다. 항상 `re.escape()`로 감싸야 한다.

```python
import re

keyword = "C++ (v2.0)"
pattern = re.compile(re.escape(keyword), re.IGNORECASE)
print(bool(pattern.search("Support for c++ (v2.0) added.")))  # True
```

---

## 14.4 파이썬 3.11+ 소유적 수량자와 원자적 그룹

10장에서 다룬 ReDoS(재앙적 백트래킹)를 방어하기 위해 **Python 3.11**부터 표준 `re` 모듈도 원자적 그룹 `(?>...)`과 소유적 수량자(`*+`, `++`, `?+`, `{m,n}+`)를 공식 지원한다.

```python
import re

# 소유적 수량자 ++ : 매칭한 숫자를 백트래킹하며 되돌려주지 않음
safe_pat = re.compile(r"\d++(?=\s*ms)")
print(safe_pat.findall("latency=120ms, timeout=3000 ms"))
```

출력:

```text
['120', '3000']
```

Python 3.10 이하 환경이거나 여전히 복잡한 중첩 수량자를 다뤄야 한다면, 아래에 소개할 `regex` 모듈의 `timeout` 옵션을 고려하는 것이 안전하다.

---

## 14.5 서드파티 `regex` 모듈 실전

`pip install regex`로 설치하는 `regex` 모듈은 표준 `re`와 100%에 가까운 API 호환성을 유지하면서 다음과 같은 강력한 기능을 추가한다.

| 기능 | 표준 `re` (3.11+) | `regex` 모듈 |
| --- | --- | --- |
| 유니코드 속성 (`\p{Hangul}`, `\p{L}`) | 미지원 | **지원** |
| 가변 길이 후방 탐색 (`(?<=a|bc)`, `(?<=\d+)`) | 미지원 (고정 길이만) | **지원** |
| 겹치는 매칭 (`overlapped=True`) | 미지원 (수동 lookahead) | **지원** |
| 퍼지 매칭 (오타 허용: `{e<=1}`) | 미지원 | **지원** |
| 실행 타임아웃 (`timeout=0.1`) | 미지원 | **지원** |
| 부분 매칭 (`partial=True`) | 미지원 | **지원** |

실무에서 특히 빛나는 `regex` 예제 세 가지를 보자.

```python
import regex

# 1. 유니코드 스크립트 속성으로 한글 음절만 깔끔하게 추출
sample = "주문번호 ORD-2026: 강남점 아메리카노 2잔 (ICE)"
print("한글 단어:", regex.findall(r"\p{Hangul}+", sample))

# 2. 가변 길이 후방 탐색 (표준 re에서는 re.error 발생)
price_text = "KRW 12,000 / USD 9.50 / ₩5,000"
print("KRW 금액:", regex.findall(r"(?<=(?:KRW\s+|₩))[\d,]+", price_text))

# 3. 타임아웃으로 ReDoS 방어 (악의적 입력으로부터 워커 보호)
try:
    regex.search(r"(a+)+b", "a" * 35 + "c", timeout=0.05)
except TimeoutError:
    print("타임아웃 발생: 백트래킹 폭발을 안전하게 차단했습니다.")
```

출력:

```text
한글 단어: ['주문번호', '강남점', '아메리카노', '잔']
KRW 금액: ['12,000', '5,000']
타임아웃 발생: 백트래킹 폭발을 안전하게 차단했습니다.
```

> [!NOTE]
> `regex` 모듈의 `timeout`은 Python 메인 스레드에서 악성 패턴으로부터 서비스를 지키는 마지막 안전망으로 훌륭하다. 하지만 근본적인 해결책은 언제나 10장에서 배운 대로 백트래킹이 폭발하지 않는 패턴을 설계하거나, RE2 계열 엔진(`google-re2`)을 사용하는 것이다.

---

## 14.6 대용량 파일 처리 시 실무 패턴

Python에서 수 GB짜리 로그 파일을 읽을 때 `f.read()`로 파일 전체를 메모리에 올리면 OOM으로 죽기 쉽다. 한 줄씩 스트리밍하면서 `re.compile()` + `finditer()`(또는 `search()`)를 조합하면 메모리 사용량을 일정하게 유지할 수 있다.

```python
import re
from collections import Counter
from pathlib import Path

STATUS_RE = re.compile(r'"\s+(\d{3})\s+\d+')

def count_status_codes(log_path: Path) -> Counter[str]:
    counts: Counter[str] = Counter()
    with log_path.open("r", encoding="utf-8", errors="replace") as f:
        for line in f:
            if m := STATUS_RE.search(line):
                counts[m.group(1)] += 1
    return counts
```

- `encoding="utf-8", errors="replace"`: 로그에 깨진 바이트가 섞여 있어도 `UnicodeDecodeError`로 배치가 중단되지 않게 한다.
- `search()` + 명명된/단순 그룹 1개: 불필요한 리스트 할당 없이 즉시 카운터에 누적한다.

---

## 요약

- Python에서는 항상 raw string(`r"..."`)을 쓰고, 입력 검증에는 `match()`가 아니라 `fullmatch()`를 사용하자.
- 반복 사용하는 패턴은 `re.compile()`로 상수화하고, 복잡한 패턴은 `re.VERBOSE`로 줄바꿈과 주석을 붙인다.
- `re.sub()`/`re.subn()`의 콜백 함수로 동적 치환을 깔끔하게 작성할 수 있으며, `re.escape()`로 외부 입력을 안전하게 이스케이프한다.
- Python 3.11+에서는 `(?>...)`와 소유적 수량자를 쓸 수 있다.
- `\p{Hangul}` 같은 유니코드 속성, 가변 길이 후방 탐색, `timeout` 방어가 필요하다면 `regex` 모듈을 도입하자.

---

## 연습문제

1. 사용자 ID가 "영문 소문자로 시작하고 영문 소문자·숫자·밑줄만 포함하며 전체 길이 4~16자"인지 검증하는 함수를 `re.fullmatch()`로 작성하고, `"abc123\n"`이 거부되는지 확인하시오.
2. 본문 속 이메일 주소의 로컬 파트 앞 2글자만 남기고 나머지를 `*`로 마스킹하는 함수를 `re.sub()`와 콜백 함수로 구현하시오. (예: `gildong@example.com` → `gi*****@example.com`)
3. `re.findall(r"(foo|bar)-\d+", "foo-1 bar-2")`가 `['foo', 'bar']`만 반환하는 이유를 설명하고, `['foo-1', 'bar-2']`를 얻는 방법을 두 가지 제시하시오.
4. 표준 `re` 모듈에서는 에러가 나지만 `regex` 모듈에서는 동작하는 정규 표현식 패턴을 하나 작성하고, 실무에서 어떤 상황에 유용한지 정리하시오.

---

[◀ 이전: awk로 구조화 텍스트 분석하기](ch13-awk로구조화텍스트분석하기.md) | [📖 목차](00-목차.md) | [다음: JavaScript, Go, Rust 정규식 비교 ▶](ch15-JavaScript_Go_Rust정규식비교.md)
