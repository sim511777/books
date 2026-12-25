# 15장. JavaScript, Go, Rust 정규식 비교

[◀ 이전: Python re와 regex 모듈 실전](ch14-Python_re와regex모듈실전.md) | [📖 목차](00-목차.md) | [다음: CSV, JSON, 로그 파싱 실무 ▶](ch16-CSV_JSON_로그파싱실무.md)

---

정규 표현식은 언어마다 문법이 비슷해 보이지만, **내부 엔진과 지원 기능은 크게 다르다.** Python에서 잘 돌아가던 역참조나 전방 탐색을 Go나 Rust로 그대로 옮기면 컴파일 에러가 나고, JavaScript의 `/g` 플래그 상태를 깜빡하면 같은 입력에 대해 매칭 결과가 번갈아 `true`/`false`로 뒤집힌다.

이 장에서는 실무에서 자주 함께 쓰이는 세 언어—**JavaScript(ES2024+)**, **Go(`regexp`)**, **Rust(`regex` / `fancy-regex`)**—의 정규식 엔진 특성과 문법, API, 주의점을 한눈에 비교한다.

---

## 15.1 세 언어의 엔진과 기능 지원 비교표

| 항목 | JavaScript (V8 / ES2024+) | Go (`regexp`) | Rust (`regex` 크레이트) |
| --- | --- | --- | --- |
| 엔진 계열 | 백트래킹 NFA | **RE2 계열 (선형 시간 보장)** | **하이브리드 NFA/DFA (선형 시간 보장)** |
| 시간 복잡도 | 최악 지수 시간 (ReDoS 위험) | **O(n·m) 선형 시간** | **O(n) 선형 시간** |
| 역참조 (`\1`) | 지원 | 미지원 | 미지원 |
| Lookaround (`(?=)`, `(?<=)`) | 지원 (가변 길이 후방 탐색 포함) | 미지원 | 미지원 (`fancy-regex`로 가능) |
| 유니코드 속성 (`\p{Hangul}`) | 지원 (`/u` 또는 `/v` 플래그) | 지원 (`\p{Hangul}`) | 지원 (`\p{Hangul}`) |
| 명명된 캡처 그룹 | `(?<name>...)` | `(?P<name>...)` | `(?P<name>...)` 또는 `(?<name>...)` |
| 문자열 인덱스 기준 | UTF-16 코드 유닛 | UTF-8 바이트 | UTF-8 바이트 |
| 원자적 그룹 / 소유적 수량자 | 미지원 | 미지원 (불필요) | 미지원 (불필요) |

> [!IMPORTANT]
> Go의 표준 `regexp`와 Rust의 `regex` 크레이트는 **역참조와 Lookaround를 의도적으로 빼고**, 대신 모든 패턴에 대해 ReDoS가 원천 불가능한 **선형 시간 매칭**을 보장한다. 신뢰할 수 없는 사용자 입력이나 대용량 서버 로그를 다루는 백엔드 서비스에 매우 안전한 선택이다.

---

## 15.2 JavaScript(TypeScript) 정규식 실전

JavaScript는 리터럴 문법(`/pattern/flags`)이 내장되어 있고, ES2018 이후 명명된 그룹, `dotAll`(`/s`), 후방 탐색, 유니코드 속성(`\p{...}`), ES2024의 `unicodeSets`(`/v`)까지 현대적인 기능을 폭넓게 지원한다.

### 반드시 알아야 할 `/g` 플래그의 `lastIndex` 함정

`/g` 또는 `/y` 플래그가 붙은 `RegExp` 객체는 **내부 상태(`lastIndex`)를 보관**한다. 같은 정규식 객체로 `.test()`나 `.exec()`를 반복 호출하면 매번 이전 매칭 끝에서부터 다시 검색한다.

```typescript
const re = /error/g;

console.log(re.test("error 500")); // true  (lastIndex가 5로 이동)
console.log(re.test("error 500")); // false (인덱스 5부터 검색 -> 실패 -> lastIndex 0으로 초기화)
console.log(re.test("error 500")); // true  (다시 성공!)
```

해결책:

- 단순 존재 확인(`.test()`)에는 `/g` 플래그를 붙이지 않는다.
- 전체 매칭을 순회할 때는 `String.prototype.matchAll()`을 사용한다(복사본을 사용하므로 원본 `lastIndex`를 오염시키지 않음).

### 유니코드(`/u`, `/v`)와 `matchAll()` 예제

```typescript
const text = "주문: 아메리카노 4,500원, 카페라떼 5,000원 (CODE: A102)";

// /u 플래그를 붙여야 \p{Hangul} 같은 유니코드 속성 이스케이프가 동작한다.
const itemRe = /(?<name>\p{Hangul}+)\s+(?<price>[\d,]+)원/gu;

for (const match of text.matchAll(itemRe)) {
  const { name, price } = match.groups!;
  console.log(`${name} -> ${price} KRW`);
}

// ES2024 /v 플래그: 문자 클래스 차집합(--), 교집합(&&) 지원
const nonZeroDigit = /[\d--0]/v;
console.log(nonZeroDigit.test("0"), nonZeroDigit.test("7")); // false true
```

출력:

```text
아메리카노 -> 4,500 KRW
카페라떼 -> 5,000 KRW
false true
```

---

## 15.3 Go(`regexp`) 정규식 실전

Go 표준 라이브러리 `regexp`는 RE2 알고리즘을 구현하여 ReDoS로부터 안전하다. 패턴 컴파일 비용이 있으므로 반드시 패키지 레벨에서 `regexp.MustCompile()`로 한 번만 컴파일해 두고 재사용한다.

```go
package main

import (
	"fmt"
	"regexp"
)

var (
	// 백틱(`) raw string을 쓰면 백슬래시 이스케이프가 깔끔하다.
	logRe  = regexp.MustCompile(`^(?P<level>INFO|WARN|ERROR)\s+(?P<svc>[\w-]+):\s+(?P<msg>.*)$`)
	hangul = regexp.MustCompile(`\p{Hangul}+`)
)

func main() {
	line := "ERROR billing-api: 결제 타임아웃 발생"

	if m := logRe.FindStringSubmatch(line); m != nil {
		names := logRe.SubexpNames()
		fields := make(map[string]string)
		for i, name := range names {
			if i != 0 && name != "" {
				fields[name] = m[i]
			}
		}
		fmt.Printf("level=%s svc=%s msg=%s\n", fields["level"], fields["svc"], fields["msg"])
	}

	fmt.Println("한글 토큰:", hangul.FindAllString(line, -1))
}
```

출력:

```text
level=ERROR svc=billing-api msg=결제 타임아웃 발생
한글 토큰: [결제 타임아웃 발생]
```

### Go 실무 팁

- 외부 입력으로 들어온 패턴을 컴파일할 때는 `regexp.MustCompile()` 대신 `regexp.Compile()`을 사용해 패닉을 방지한다.
- 리터럴 문자열을 패턴에 안전하게 넣으려면 `regexp.QuoteMeta(s)`를 쓴다.
- 바이트 슬라이스(`[]byte`)를 이미 갖고 있다면 `FindSubmatch` 계열을 써서 불필요한 `string` 변환 복사를 줄인다.

---

## 15.4 Rust(`regex`) 정규식 실전

Rust의 대표 정규식 크레이트 `regex`는 컴파일 타임/런타임 성능을 극대화한 하이브리드 엔진을 사용하며, 멀티스레드 환경에서 `Regex` 인스턴스를 `Send + Sync`로 안전하게 공유할 수 있다.

```rust
use regex::Regex;
use std::sync::OnceLock;

fn log_regex() -> &'static Regex {
    static RE: OnceLock<Regex> = OnceLock::new();
    RE.get_or_init(|| {
        Regex::new(r"^(?<level>INFO|WARN|ERROR)\s+(?<svc>[\w-]+):\s+(?<msg>.*)$")
            .expect("유효한 정규식이어야 합니다")
    })
}

fn main() {
    let line = "WARN order-api: 재고 부족 알림";

    if let Some(caps) = log_regex().captures(line) {
        println!(
            "level={} svc={} msg={}",
            &caps["level"], &caps["svc"], &caps["msg"]
        );
    }

    // 유니코드 스크립트 속성(\p{Hangul}) 기본 지원
    let ko_re = Regex::new(r"\p{Hangul}+").unwrap();
    let words: Vec<&str> = ko_re.find_iter(line).map(|m| m.as_str()).collect();
    println!("한글 토큰: {:?}", words);
}
```

출력:

```text
level=WARN svc=order-api msg=재고 부족 알림
한글 토큰: ["재고", "부족", "알림"]
```

### Rust 실무 팁

- 루프 내부에서 `Regex::new()`를 호출하면 치명적인 성능 저하가 발생한다. `std::sync::OnceLock` (Rust 1.70+)이나 `std::sync::LazyLock` (Rust 1.80+)으로 최초 1회만 컴파일하자.
- 여러 패턴 중 **어느 것이 매칭되는지 한 번의 스캔으로** 찾고 싶다면 `regex::RegexSet`이 압도적으로 빠르다.
- 꼭 역참조나 Lookaround가 필요하다면 `fancy-regex` 크레이트를 쓰되, 내부적으로 백트래킹으로 폴백할 수 있다는 점을 명심하자.

```rust
use regex::RegexSet;

fn main() {
    let set = RegexSet::new([
        r"timeout",
        r"connection refused",
        r"502 Bad Gateway",
    ]).unwrap();

    let log = "upstream error: 502 Bad Gateway (timeout after 5s)";
    let matches: Vec<_> = set.matches(log).into_iter().collect();
    println!("매칭된 패턴 인덱스: {:?}", matches); // [0, 2]
}
```

---

## 15.5 동일 문제 3개 언어 비교: 민감 토큰 마스킹

같은 실무 과제—"로그에서 `token=<값>`이나 `Bearer <값>`을 찾아 값을 `***`로 마스킹하기"—를 세 언어로 나란히 작성해 보면 API 철학의 차이가 선명하게 드러난다.

**JavaScript (TypeScript)**

```typescript
const SECRET_RE = /\b(token=|Bearer\s+)([A-Za-z0-9._-]+)/gi;

function redact(line: string): string {
  return line.replace(SECRET_RE, "$1***");
}

console.log(redact("GET /api Authorization: Bearer eyJhbGci.abc token=sk_live_99"));
// GET /api Authorization: Bearer *** token=***
```

**Go**

```go
var secretRe = regexp.MustCompile(`(?i)\b(token=|Bearer\s+)([A-Za-z0-9._-]+)`)

func redact(line string) string {
    return secretRe.ReplaceAllString(line, "${1}***")
}
```

**Rust**

```rust
use regex::Regex;
use std::sync::OnceLock;

fn redact(line: &str) -> String {
    static RE: OnceLock<Regex> = OnceLock::new();
    let re = RE.get_or_init(|| {
        Regex::new(r"(?i)\b(token=|Bearer\s+)([A-Za-z0-9._-]+)").unwrap()
    });
    re.replace_all(line, "${1}***").into_owned()
}
```

세 코드의 공통점과 차이점:

- Go와 Rust는 인라인 플래그 `(?i)`로 대소문자 무시를 패턴 안에 직접 적는다.
- 치환 문자열에서 캡처 그룹 뒤에 숫자나 문자가 바로 붙을 때는 `$1` 대신 `${1}`처럼 중괄호로 경계를 명확히 해야 모호함을 피할 수 있다.
- Lookbehind(`(?<=token=)`) 없이 캡처 그룹 `$1`으로 접두사를 보존하는 방식은 **세 언어 모두에서 선형 시간으로 동일하게 동작**한다.

---

## 15.6 언어 간 포팅 시 체크리스트

Python이나 JavaScript에서 작성한 정규식을 Go/Rust로 옮길 때는 다음 4가지를 먼저 점검한다.

1. **전방/후방 탐색(`(?=...)`, `(?<=...)`) 제거**: 대신 캡처 그룹으로 앞뒤 문맥을 포함해 매칭한 뒤 그룹만 꺼낸다.
2. **역참조(`\1`) 제거**: 따옴표 쌍(`(['"]).*?\1`) 같은 패턴은 대안 분기(`"[^"]*"|'[^']*'`)로 풀어 쓰거나 간단한 상태 머신 파서로 바꾼다.
3. **인덱스 단위 확인**: JavaScript는 UTF-16 코드 유닛, Go/Rust는 UTF-8 바이트 인덱스를 돌려준다. 이모지나 한글이 포함된 문자열을 슬라이싱할 때 언어별 인덱스 규칙을 섞어 쓰면 문자가 깨진다.
4. **이스케이프 함수 이름**: Python `re.escape()`, Go `regexp.QuoteMeta()`, Rust `regex::escape()`, JavaScript는 `RegExp.escape()`(ES2025+) 또는 수동 헬퍼 `s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")`.

---

## 요약

- **JavaScript**는 `/u`·`/v` 플래그, Lookaround, 역참조까지 가장 풍부한 문법을 제공하지만 ReDoS와 `/g` 플래그의 `lastIndex` 상태 버그를 주의해야 한다.
- **Go(`regexp`)**와 **Rust(`regex`)**는 역참조와 Lookaround를 포기하는 대신 선형 시간 매칭으로 ReDoS를 원천 차단한다.
- Go에서는 패키지 변수 + `regexp.MustCompile()`, Rust에서는 `OnceLock`/`LazyLock`으로 패턴을 한 번만 컴파일해 재사용하자.
- 다중 언어 코드베이스에서는 `\p{Hangul}` 같은 유니코드 속성, 캡처 그룹 이름 문법, 문자열 인덱스 단위(UTF-16 vs UTF-8 바이트) 차이를 반드시 점검한다.

---

## 연습문제

1. JavaScript에서 `const re = /\d+/g;`를 선언하고 `re.test("a1b2")`를 세 번 연속 호출했을 때 출력되는 값과 그 이유를 설명하시오.
2. 다음 Python 정규식을 Go(`regexp`)와 Rust(`regex`)에서 동작하도록 Lookaround 없이 재작성하시오.
   ```python
   r"(?<=price=)\d+"
   ```
3. Rust에서 여러 개의 에러 키워드 패턴(`timeout`, `refused`, `502 Bad Gateway`) 중 어떤 패턴이 로그 줄에 포함되는지 한 번의 스캔으로 판별하기에 가장 적합한 타입은 무엇인지 적고, 간단한 사용 예시를 작성하시오.
4. 사용자 입력 문자열이 들어갈 때 JavaScript, Go, Rust 각각의 정규식 메타문자 이스케이프 방법을 비교 정리하시오.

---

[◀ 이전: Python re와 regex 모듈 실전](ch14-Python_re와regex모듈실전.md) | [📖 목차](00-목차.md) | [다음: CSV, JSON, 로그 파싱 실무 ▶](ch16-CSV_JSON_로그파싱실무.md)
