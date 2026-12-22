# 13장. defer, or_else와 or_return 에러 처리

📖 [◀ 이전: 12장. SOA(#soa)와 데이터 지향 설계](ch12-SOA와데이터지향설계.md) | [목차](00-목차.md) | [다음: 14장. 암묵적 context와 Allocator / Arena 패턴 ▶](ch14-context와Allocator.md)

---

시스템 프로그래밍 언어에서 자원 정리와 에러 처리는 프로그램의 안정성을 결정짓는 핵심 요소입니다. Odin은 숨겨진 제어 흐름을 만드는 예외(`try`/`catch`)를 의도적으로 배제하고, 대신 **값으로서의 에러(다중 반환값)**, **스코프 종료 시점에 실행되는 `defer`**, 그리고 보일러플레이트를 줄여 주는 **`or_else`, `or_return`, `or_break`, `or_continue`** 구문을 제공합니다.

이 장에서는 메모리·파일 핸들 등 자원을 누수 없이 정리하는 `defer`의 동작 원리부터, Odin다운 간결하고 안전한 에러 처리 패턴까지 차례대로 살펴봅니다.

---

## 13.1 defer: 스코프 종료 시 자동 정리

`defer`는 뒤따르는 문장(또는 블록)의 실행을 **현재 스코프가 끝나는 시점**까지 미루어 두는 키워드입니다. 자원을 획득한 직후에 해제 코드를 바로 옆에 적어 두면, 중간에 여러 개의 `return`이나 `break`가 있더라도 정리가 빠지지 않고 수행됩니다.

```odin
package main

import "core:fmt"
import "core:os"

read_header :: proc(path: string) -> (header: [4]u8, ok: bool) {
	fd, err := os.open(path)
	if err != nil {
		return {}, false
	}
	defer os.close(fd) // 이 함수가 어느 경로로 끝나든 항상 닫힙니다.

	buf := make([]u8, 64)
	defer delete(buf) // 동적 할당된 슬라이스도 자동으로 해제합니다.

	n, read_err := os.read(fd, buf)
	if read_err != nil || n < 4 {
		return {}, false
	}

	copy(header[:], buf[:4])
	return header, true
}

main :: proc() {
	if hdr, ok := read_header("sample.bin"); ok {
		fmt.printfln("헤더: %v", hdr)
	} else {
		fmt.println("파일을 읽을 수 없습니다.")
	}
}
```

### 후입선출(LIFO) 실행 순서

같은 스코프 안에 `defer`가 여러 개 등록되어 있으면 **나중에 등록된 것부터 역순(LIFO, Last-In First-Out)**으로 실행됩니다. 자원은 생성한 역순으로 해제하는 것이 안전하기 때문입니다.

```odin
package main

import "core:fmt"

main :: proc() {
	fmt.println("시작")
	defer fmt.println("defer 1 (가장 마지막에 실행)")
	defer fmt.println("defer 2 (두 번째로 실행)")
	defer fmt.println("defer 3 (가장 먼저 실행)")
	fmt.println("본문 끝")
}
```

실행 결과는 다음과 같습니다.

```text
시작
본문 끝
defer 3 (가장 먼저 실행)
defer 2 (두 번째로 실행)
defer 1 (가장 마지막에 실행)
```

### Go와 다른 점: 함수가 아닌 **블록 스코프**

> **주의**: Go 언어의 `defer`는 함수가 끝날 때 실행되지만, Odin의 `defer`는 **`{ ... }` 블록이 끝날 때** 실행됩니다. `for` 반복문이나 `if` 블록 안에 `defer`를 쓰면 각 반복이 끝날 때마다 바로 실행됩니다.

```odin
package main

import "core:fmt"

main :: proc() {
	for i in 0..<3 {
		buf := make([]int, 10)
		defer delete(buf) // 매 반복의 끝에서 즉시 해제됩니다.
		buf[0] = i
		fmt.printfln("반복 %d: buf[0] = %d", i, buf[0])
	}
	// 여기서 세 개의 buf는 모두 해제된 상태입니다.
}
```

이 특성 덕분에 반복문 안에서 임시 버퍼를 할당하고 `defer delete(buf)`를 작성해도 메모리가 누적되지 않습니다. 반대로, `if` 블록 안에서 선언한 `defer`는 `if` 블록을 벗어나는 즉시 실행되므로 함수 끝까지 유지하려는 자원이라면 바깥 스코프에 선언해야 합니다.

### 조건부 `defer` 패턴 (에러 시에만 롤백)

객체를 생성해 호출자에게 반환하는 팩토리 프로시저에서는 **실패했을 때만** 지금까지 할당한 자원을 해제해야 합니다. 이때 `defer if`와 이름 있는 반환값을 조합하면 매우 깔끔합니다.

```odin
package main

import "core:fmt"

Buffer :: struct {
	data: []byte,
	meta: []int,
}

create_buffer :: proc(n: int) -> (b: Buffer, ok: bool) {
	b.data = make([]byte, n)
	defer if !ok {
		delete(b.data)
		b.data = nil
	}

	if n <= 0 {
		return {}, false // ok == false이므로 위 defer가 b.data를 정리합니다.
	}

	b.meta = make([]int, n)
	defer if !ok {
		delete(b.meta)
		b.meta = nil
	}

	return b, true // ok == true이므로 두 defer 모두 실행되지 않습니다.
}

destroy_buffer :: proc(b: ^Buffer) {
	delete(b.meta)
	delete(b.data)
	b^ = {}
}

main :: proc() {
	if buf, ok := create_buffer(8); ok {
		defer destroy_buffer(&buf)
		fmt.printfln("생성 성공: data=%d, meta=%d", len(buf.data), len(buf.meta))
	}
}
```

또한 `defer`는 `return` 문이 반환식을 평가한 직후, 실제로 호출자로 복귀하기 직전에 실행됩니다. 만약 이름 있는 반환값을 `defer` 안에서 수정하면 수정된 값이 반환되므로, 의도한 경우(예: 에러 로깅/변환)가 아니라면 반환값을 건드리지 않도록 주의해야 합니다.

---

## 13.2 값으로서의 에러: 다중 반환값과 에러 타입

Odin의 표준 라이브러리와 관용 코드는 다음 두 가지 반환 형식을 가장 널리 사용합니다.

| 패턴 | 시그니처 예시 | 적합한 상황 |
|------|---------------|-------------|
| 불리언 성공 여부 | `proc(...) -> (T, bool)` | 맵 조회, 단순 파싱처럼 실패 이유가 하나뿐인 경우 |
| 열거형/공용체 에러 | `proc(...) -> (T, Error)` | 파일 입출력, 네트워크, 컴파일러 등 실패 원인을 구분해야 하는 경우 |

### 열거형 에러와 제로 값(`None = 0`)

에러 타입을 `enum`으로 정의할 때는 첫 번째 항목을 `None = 0`으로 두는 것이 관례입니다. Odin의 모든 변수는 기본적으로 0으로 초기화되므로 `err == .None`은 곧 "에러 없음"을 뜻합니다.

```odin
package main

import "core:fmt"

Math_Error :: enum {
	None = 0,
	Divide_By_Zero,
	Negative_Input,
}

safe_div :: proc(a, b: f64) -> (result: f64, err: Math_Error) {
	if b == 0 {
		return 0, .Divide_By_Zero
	}
	return a / b, .None
}

main :: proc() {
	val, err := safe_div(10, 0)
	if err != .None {
		fmt.printfln("계산 실패: %v", err)
		return
	}
	fmt.printfln("결과: %f", val)
}
```

### 여러 에러 타입 결합: `union #shared_nil`

여러 하위 모듈의 에러를 하나의 반환 타입으로 묶고 싶을 때는 `union #shared_nil`을 사용합니다. `enum`의 `None = 0`과 `union`의 `nil`을 하나로 공유해 주기 때문에, 호출자가 `if err != nil` 한 줄로 모든 에러를 검사할 수 있습니다.

```odin
package main

import "core:fmt"

Parse_Error :: enum {
	None = 0,
	Empty_Input,
	Invalid_Number,
}

Range_Error :: enum {
	None = 0,
	Too_Small,
	Too_Large,
}

Config_Error :: union #shared_nil {
	Parse_Error,
	Range_Error,
}

check_port :: proc(port: int) -> Config_Error {
	if port < 1 {
		return Range_Error.Too_Small
	}
	if port > 65535 {
		return Range_Error.Too_Large
	}
	return nil
}

main :: proc() {
	err := check_port(70000)
	if err != nil {
		fmt.printfln("포트 오류: %v", err)
	}
}
```

`core:os`의 `os.Error`처럼 표준 라이브러리에서도 `union #shared_nil`이 널리 사용됩니다. `switch e in err` 문으로 세부 에러 종류를 안전하게 분기할 수 있습니다.

---

## 13.3 or_else: 기본값과 폴백(Fallback)

`or_else`는 `(T, bool)`(또는 맵 조회처럼 선택적 값을 돌려주는 표현식)의 결과가 실패(`false`)일 때 지정한 **기본값**을 대신 사용하게 해 줍니다.

```odin
package main

import "core:fmt"
import "core:strconv"

main :: proc() {
	scores := map[string]int{
		"민수": 92,
		"지영": 88,
	}
	defer delete(scores)

	// 맵에 키가 없으면 0을 기본값으로 사용합니다.
	s1 := scores["민수"] or_else 0
	s2 := scores["철수"] or_else 0
	fmt.printfln("민수: %d, 철수: %d", s1, s2)

	// 프로시저가 (T, bool)을 반환할 때도 동일하게 동작합니다.
	raw := "not-a-number"
	port := strconv.parse_int(raw) or_else 8080
	fmt.printfln("사용할 포트: %d", port)
}
```

실행 결과:

```text
민수: 92, 철수: 0
사용할 포트: 8080
```

### 단락 평가(Short-circuit)와 중첩

`or_else`의 오른쪽 표현식은 왼쪽이 실패했을 때만 평가됩니다. 따라서 오른쪽에 비용이 큰 계산이나 로그 출력을 두어도 성공 경로에서는 전혀 실행되지 않습니다.

```odin
val := cache[key] or_else compute_expensive_default(key)
```

또한 여러 폴백을 순서대로 시도할 수도 있습니다.

```odin
port := parse_env_port() or_else parse_file_port() or_else 8080
```

> **참고**: `or_else`는 `(T, bool)` 형태나 맵 조회, 타입 단언(`x.(T)`)에 사용할 수 있습니다. `(T, Some_Error)`처럼 `bool`이 아닌 에러 값을 반환하는 경우에는 아래에서 배울 `or_return`을 사용합니다.

---

## 13.4 or_return: 간결한 에러 전파

함수가 실패를 직접 처리할 수 없고 호출자에게 그대로 돌려주어야 할 때는 매번 `if err != nil { return ..., err }`를 반복하게 됩니다. `or_return`은 이 보일러플레이트를 한 단어로 줄여 줍니다.

```odin
package main

import "core:fmt"
import "core:strconv"

Parse_Err :: enum {
	None = 0,
	Bad_Pair,
	Bad_Value,
}

parse_positive :: proc(s: string) -> (val: int, err: Parse_Err) {
	v, ok := strconv.parse_int(s)
	if !ok || v <= 0 {
		return 0, .Bad_Value
	}
	return v, .None
}

// or_return 사용 전
sum_two_verbose :: proc(a, b: string) -> (sum: int, err: Parse_Err) {
	x, err1 := parse_positive(a)
	if err1 != .None {
		return 0, err1
	}
	y, err2 := parse_positive(b)
	if err2 != .None {
		return 0, err2
	}
	return x + y, .None
}

// or_return 사용 후
sum_two_clean :: proc(a, b: string) -> (sum: int, err: Parse_Err) {
	x := parse_positive(a) or_return
	y := parse_positive(b) or_return
	return x + y, .None
}

main :: proc() {
	if total, err := sum_two_clean("12", "30"); err == .None {
		fmt.printfln("합계: %d", total)
	}
	if _, err := sum_two_clean("12", "-5"); err != .None {
		fmt.printfln("오류 발생: %v", err)
	}
}
```

### `or_return`의 규칙

1. **마지막 반환값이 에러(또는 `bool`)여야 합니다.** `or_return`은 호출한 프로시저의 마지막 반환값이 제로 값(`false`, `.None`, `nil`)이 아니면, 현재 프로시저의 반환값 중 **마지막 값**에 그 에러를 대입하고 즉시 `return`합니다.
2. **이름 없는 반환값도 가능합니다.** 다만 `proc(a: string) -> (int, Parse_Err)`처럼 반환값이 여러 개라면 `or_return`을 사용할 때 Odin이 **이름 있는 반환값**을 요구하는 경우가 있습니다(나머지 반환값을 기본값인 0/제로 값으로 돌려주기 위해서입니다). 따라서 `or_return`을 적극 활용할 프로시저는 `(result: T, err: E)` 형태로 이름을 붙여 두는 것이 좋습니다.
3. **반환값이 하나뿐인 에러 프로시저**에서도 바로 사용할 수 있습니다.

```odin
validate_pair :: proc(a, b: string) -> (err: Parse_Err) {
	_ = parse_positive(a) or_return
	_ = parse_positive(b) or_return
	return .None
}
```

### `defer`와 `or_return`의 시너지

`or_return`으로 함수를 일찍 빠져나가더라도 이전에 등록해 둔 `defer`는 모두 실행됩니다. 덕분에 에러 경로가 많아져도 메모리나 파일 핸들 누수를 걱정하지 않아도 됩니다.

```odin
copy_data :: proc(src_path, dst_path: string) -> (err: os.Error) {
	src := os.open(src_path) or_return
	defer os.close(src)

	dst := os.create(dst_path) or_return
	defer os.close(dst)

	buf := make([]byte, 4096)
	defer delete(buf)

	for {
		n := os.read(src, buf) or_return
		if n == 0 {
			break
		}
		_ = os.write(dst, buf[:n]) or_return
	}
	return nil
}
```

---

## 13.5 or_break, or_continue와 @(require_results)

### 반복문 제어: `or_break`와 `or_continue`

Odin은 반복문 안에서 실패 시 바로 탈출하거나 다음 반복으로 건너뛰는 `or_break`와 `or_continue`도 제공합니다.

```odin
package main

import "core:fmt"
import "core:strconv"

main :: proc() {
	tokens := []string{"10", "bad", "25", "oops", "5"}
	total := 0

	for tok in tokens {
		n := strconv.parse_int(tok) or_continue
		total += n
	}
	fmt.printfln("유효한 숫자 합계: %d", total)

	// 첫 번째 실패에서 중단하려면 or_break를 사용합니다.
	prefix_sum := 0
	for tok in tokens {
		n := strconv.parse_int(tok) or_break
		prefix_sum += n
	}
	fmt.printfln("실패 전까지 합계: %d", prefix_sum)
}
```

실행 결과:

```text
유효한 숫자 합계: 40
실패 전까지 합계: 10
```

### `@(require_results)`로 에러 무시 방지

호출자가 반환된 에러를 실수로 무시하는 버그를 컴파일 타임에 막고 싶다면 프로시저에 `@(require_results)` 어트리뷰트를 붙입니다.

```odin
@(require_results)
save_score :: proc(name: string, score: int) -> (err: Save_Error) {
	// ...
	return .None
}
```

이 프로시저를 `save_score("민수", 100)`처럼 반환값을 받지 않고 호출하면 컴파일러가 오류를 보고합니다.

### 에러 반환 vs `panic` / `assert`

| 상황 | 권장 도구 |
|------|-----------|
| 파일 없음, 잘못된 사용자 입력, 네트워크 끊김 등 런타임에 충분히 일어날 수 있는 실패 | 다중 반환값(`bool` 또는 `Error`) + `or_return` |
| 개발 중 불변식(invariant) 검증, 절대 일어나선 안 되는 프로그래밍 버그 | `assert(cond, "메시지")` (릴리스 빌드에서 제거 가능) |
| 복구 불가능한 치명적 상태 | `panic("메시지")` 또는 `ensure(cond, "메시지")` |
| 논리적으로 도달할 수 없는 분기 | `unreachable()` |

---

## 13.6 실전 예제: 설정 파서(Config Parser) 작성

지금까지 배운 `union #shared_nil`, `defer`, `or_else`, `or_return`, `or_continue`, `@(require_results)`를 모두 조합해 작은 `key=value` 설정 파서를 작성해 봅시다.

```odin
package main

import "core:fmt"
import "core:strconv"
import "core:strings"

Config :: struct {
	host:  string,
	port:  int,
	debug: bool,
}

Parse_Error :: enum {
	None = 0,
	Missing_Equals,
	Invalid_Port,
	Invalid_Bool,
}

@(require_results)
parse_bool :: proc(s: string) -> (val: bool, err: Parse_Error) {
	switch s {
	case "true", "1", "yes":
		return true, .None
	case "false", "0", "no":
		return false, .None
	}
	return false, .Invalid_Bool
}

@(require_results)
parse_config :: proc(text: string) -> (cfg: Config, err: Parse_Error) {
	// 기본값 설정
	cfg.host = "127.0.0.1"
	cfg.port = 8080

	lines := text
	for raw_line in strings.split_lines_iterator(&lines) {
		line := strings.trim_space(raw_line)
		if len(line) == 0 || strings.has_prefix(line, "#") {
			continue
		}

		eq_idx := strings.index_byte(line, '=')
		if eq_idx < 0 {
			return {}, .Missing_Equals
		}

		key := strings.trim_space(line[:eq_idx])
		val := strings.trim_space(line[eq_idx + 1:])

		switch key {
		case "host":
			if len(val) > 0 {
				cfg.host = val
			}
		case "port":
			p, ok := strconv.parse_int(val)
			if !ok || p < 1 || p > 65535 {
				return {}, .Invalid_Port
			}
			cfg.port = p
		case "debug":
			cfg.debug = parse_bool(val) or_return
		}
	}

	return cfg, .None
}

main :: proc() {
	sample := `# 서버 설정
host = 0.0.0.0
port = 9000
debug = true
`
	cfg, err := parse_config(sample)
	if err != .None {
		fmt.printfln("설정 파싱 실패: %v", err)
		return
	}
	fmt.printfln("host=%s, port=%d, debug=%v", cfg.host, cfg.port, cfg.debug)

	bad_sample := "debug = maybe\n"
	if _, b_err := parse_config(bad_sample); b_err != .None {
		fmt.printfln("예상된 오류 감지: %v", b_err)
	}
}
```

실행 결과:

```text
host=0.0.0.0, port=9000, debug=true
예상된 오류 감지: Invalid_Bool
```

예외 처리 없이도 에러의 발생 지점과 전파 경로가 코드에 투명하게 드러나며, 읽기 쉽고 안전한 코드를 작성할 수 있습니다.

---

## 요약

- `defer`는 **현재 블록 스코프**가 끝날 때 **LIFO(역순)**으로 실행되며, 메모리 해제·파일 닫기 같은 자원 정리를 누락 없이 수행하게 해 줍니다.
- 실패 시에만 자원을 되돌려야 할 때는 `defer if !ok { ... }` 패턴과 이름 있는 반환값을 조합합니다.
- Odin의 관용적 에러 처리는 `(T, bool)` 또는 `None = 0`을 갖는 열거형/공용체(`union #shared_nil`)를 값으로 반환하는 것입니다.
- `or_else`는 실패 시 기본값(단락 평가)을 사용하고, `or_return`은 마지막 반환값으로 에러를 즉시 전파합니다.
- 반복문에서는 `or_break`/`or_continue`가 유용하며, `@(require_results)`로 호출자의 에러 무시를 컴파일 타임에 방지할 수 있습니다.

---

## 연습문제

1. 파일이나 동적 배열 3개를 순서대로 열고 `defer`를 등록했을 때, 어떤 순서로 해제되는지 직접 출력해서 확인하는 프로그램을 작성해 보세요.
2. `for` 반복문 안에 `defer`를 둔 경우와 반복문 바깥에 둔 경우의 실행 시점 차이를 실험해 보고, 왜 Odin이 블록 스코프를 선택했는지 정리해 보세요.
3. 두 개의 `enum` 에러(`IO_Error`, `Format_Error`)를 `union #shared_nil`로 묶고, `switch e in err`로 각 에러에 맞는 한글 메시지를 출력하는 코드를 작성해 보세요.
4. `map[string]string`에서 `"host"`, `"port"`, `"mode"` 값을 조회하되, `or_else`와 `strconv.parse_int`를 사용해 기본값을 채워 넣는 함수를 만들어 보세요.
5. 13.6절의 `parse_config`를 확장해 `max_conn` 키(1~10000 범위)를 지원하고, 알 수 없는 키가 들어오면 `Unknown_Key` 에러를 반환하도록 수정해 보세요.

---

📖 [◀ 이전: 12장. SOA(#soa)와 데이터 지향 설계](ch12-SOA와데이터지향설계.md) | [목차](00-목차.md) | [다음: 14장. 암묵적 context와 Allocator / Arena 패턴 ▶](ch14-context와Allocator.md)
