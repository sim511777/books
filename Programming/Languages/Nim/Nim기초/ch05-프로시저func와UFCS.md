# 5장. 프로시저(proc), func와 UFCS

📖 [◀ 이전: 4장. 연산자, 제어문과 반복문](ch04-연산자제어문과반복문.md) | [목차](00-목차.md) | [다음: 6장. 배열, 시퀀스(seq)와 슬라이스 ▶](ch06-배열시퀀스와슬라이스.md)

---

프로그램이 커지면 같은 로직을 여러 곳에서 반복해서 작성하게 됩니다. 코드를 재사용하고, 의도가 드러나는 이름으로 추상화하며, 컴파일러의 정적 검증을 적극 활용하는 가장 기본적인 단위가 바로 프로시저(procedure)입니다. Nim에서는 `proc` 키워드로 일반 프로시저를, `func` 키워드로 부수 효과(side effect)가 없는 순수 함수를 정의합니다.

특히 Nim을 처음 접하는 개발자들이 가장 매력을 느끼는 기능 중 하나가 **UFCS(Uniform Function Call Syntax)**입니다. 별도의 클래스나 메서드 문법을 쓰지 않아도, 첫 번째 매개변수의 타입이 맞기만 하면 어떤 프로시저든 점(`.`) 표기법으로 메서드처럼 호출하고 체이닝할 수 있습니다. 이 장에서는 Nim 2.x 기준으로 `proc`와 `func`, 매개변수 전달 방식, 오버로딩, UFCS, 그리고 Nim 특유의 명령 구문(command syntax)까지 차근차근 살펴봅니다.

## 5.1 proc 정의와 호출

Nim에서 프로시저는 `proc` 키워드로 선언합니다. 매개변수 타입과 반환 타입을 명시하는 것이 기본이며, 반환값이 없는 프로시저는 반환 타입을 생략합니다(내부적으로는 `void`에 해당합니다).

```nim
proc greet(name: string): string =
  return "안녕하세요, " & name & "님!"

proc printBanner(title: string) =
  echo "=== " & title & " ==="

let msg = greet("지민")
echo msg
printBanner("Nim 2 시작")
```

실행 결과:

```text
안녕하세요, 지민님!
=== Nim 2 시작 ===
```

### 암묵적 반환 변수 `result`와 마지막 표현식

Nim의 모든 반환 타입이 있는 프로시저에는 `result`라는 특수 지역 변수가 자동으로 선언됩니다. `result`는 반환 타입의 기본값(`0`, `""`, `false`, 빈 `seq` 등)으로 초기화되어 있으며, `return` 문을 쓰지 않아도 프로시저가 끝날 때 `result`의 값이 반환됩니다.

```nim
proc sumUpTo(n: int): int =
  for i in 1 .. n:
    result += i

proc classify(score: int): string =
  if score >= 90:
    "A"
  elif score >= 80:
    "B"
  else:
    "C"

echo sumUpTo(10)   # 55
echo classify(85)  # B
```

실행 결과:

```text
55
B
```

`classify`처럼 본문 전체가 하나의 표현식(여기서는 `if ... elif ... else` 표현식)일 때는 마지막 표현식의 값이 자동으로 반환됩니다. 이 방식은 간결하고 가독성이 좋습니다. 반대로 여러 문장이 이어지는 절차적 코드에서는 `result`에 값을 누적하거나 조기 반환이 필요할 때 `return`을 명시하면 의도가 뚜렷해집니다.

> **참고**: `return` 없이 마지막 표현식이 반환되는 규칙은 프로시저의 반환 타입이 지정되어 있을 때만 동작합니다. 또한 `if` 분기의 중간에서 값을 돌려주고 싶다면 반드시 `return`을 써야 합니다.

### `discard` 키워드

Nim 컴파일러는 반환값이 있는 프로시저를 호출하고 그 결과를 사용하지 않으면 컴파일 오류를 발생시킵니다. 실수로 중요한 반환값(예: 오류 코드나 새 시퀀스)을 무시하는 버그를 컴파일 타임에 막기 위한 설계입니다.

```nim
proc saveRecord(id: int): bool =
  echo "레코드 저장: ", id
  true

# saveRecord(42)          # 컴파일 오류: value of type 'bool' has to be used (or discarded)
discard saveRecord(42)    # 의도적으로 반환값을 무시함을 명시
```

실행 결과:

```text
레코드 저장: 42
```

반환값이 사실상 없어도 무방한 프로시저(예: 상태만 바꾸고 편의를 위해 자신을 반환하는 빌더 함수)라면 `{.discardable.}` 프래그마를 붙일 수 있습니다. 다만 오류 여부를 반환하는 중요한 함수에는 `{.discardable.}`를 남용하지 않는 것이 좋습니다.

### 전방 선언(Forward Declaration)

Nim은 위에서 아래로 코드를 분석합니다. 따라서 프로시저 `a`가 파일 아래쪽에 정의된 프로시저 `b`를 호출해야 한다면(대표적으로 상호 재귀), 먼저 본문 없는 선언을 적어 두어야 합니다.

```nim
proc isOdd(n: int): bool  # 전방 선언

proc isEven(n: int): bool =
  if n == 0: true else: isOdd(n - 1)

proc isOdd(n: int): bool =
  if n == 0: false else: isEven(n - 1)

echo isEven(10)  # true
echo isOdd(10)   # false
```

## 5.2 매개변수와 반환 방식

Nim의 매개변수는 **기본적으로 불변(immutable)**입니다. 함수 안에서 매개변수에 새 값을 대입하거나 내용을 변경하려 하면 컴파일 오류가 발생합니다.

```nim
proc addOne(x: int): int =
  # x += 1  # 컴파일 오류: 'x' cannot be assigned to
  x + 1
```

같은 타입의 매개변수가 연속해서 나오면 타입을 한 번만 적어 줄 수 있습니다.

```nim
proc rectArea(width, height: float): float =
  width * height

echo rectArea(3.5, 4.0)  # 14.0
```

### `var` 매개변수 (가변 참조 전달)

호출한 쪽의 변수를 프로시저 내부에서 직접 수정하려면 매개변수 타입 앞에 `var`를 붙입니다. C++의 참조(`&`) 매개변수와 비슷하지만, 불변 `let` 변수나 리터럴을 넘길 수 없도록 컴파일러가 엄격하게 검사합니다.

```nim
proc doubleInPlace(x: var int) =
  x *= 2

var count = 5
doubleInPlace(count)
echo count  # 10

let fixed = 5
# doubleInPlace(fixed)  # 컴파일 오류: 'fixed' is immutable
```

값을 여러 개 바꿔야 하거나 큰 구조체를 복사하지 않고 갱신해야 할 때 `var` 매개변수가 유용합니다.

### 기본값 매개변수와 이름 지정 인자

매개변수에 기본값을 지정할 수 있으며, 호출할 때 매개변수 이름을 명시해 순서를 자유롭게 바꾸거나 일부 인자만 지정할 수 있습니다.

```nim
proc connect(host: string; port = 8080; useTls = false; timeoutMs = 3000) =
  echo host, ":", port, " tls=", useTls, " timeout=", timeoutMs, "ms"

connect("localhost")
connect("example.com", useTls = true)
connect("api.example.com", port = 443, useTls = true, timeoutMs = 1500)
```

실행 결과:

```text
localhost:8080 tls=false timeout=3000ms
example.com:8080 tls=true timeout=3000ms
api.example.com:443 tls=true timeout=1500ms
```

기본값이 있는 매개변수를 지정하면 타입 추론이 동작하므로 `: int`나 `: bool`을 생략해도 됩니다. 물론 타입을 함께 적어 두면(`port: int = 8080`) 문서화 효과가 더 커집니다.

> **참고**: 매개변수 구분자로 쉼표(`,`)와 세미콜론(`;`)을 모두 쓸 수 있습니다. 서로 다른 타입의 매개변수 그룹을 시각적으로 나누고 싶을 때 세미콜론을 쓰는 관용구가 Nim 표준 라이브러리에서도 자주 보입니다.

### 가변 인자(`varargs`)

개수가 정해지지 않은 인자를 받고 싶을 때는 `varargs[T]`를 사용합니다. `echo`가 대표적인 예입니다.

```nim
proc sumAll(nums: varargs[int]): int =
  for n in nums:
    result += n

echo sumAll(1, 2, 3, 4)  # 10
echo sumAll()            # 0
```

`varargs[string, `$`]`처럼 두 번째 타입 인자로 변환 프로시저를 지정하면, 호출할 때 어떤 타입이든 자동으로 `$`를 거쳐 문자열로 변환해 받을 수 있습니다.

```nim
proc logInfo(parts: varargs[string, `$`]) =
  var line = "[INFO] "
  for p in parts:
    line.add(p)
  echo line

logInfo("사용자 수: ", 42, ", 활성 상태: ", true)
```

실행 결과:

```text
[INFO] 사용자 수: 42, 활성 상태: true
```

## 5.3 func: 부수 효과 없는 순수 함수

Nim에서 `func`는 `proc {.noSideEffect.}`의 축약 키워드입니다. 즉, **전역 변수를 읽거나 쓰지 않고, 파일이나 네트워크 I/O를 하지 않으며, `echo` 같은 부수 효과 프로시저를 호출하지 않는 순수 함수**임을 컴파일러에 약속하고 검증받습니다.

```nim
var counter = 0

func square(n: int): int =
  n * n

func badFunc(n: int): int =
  # counter += 1       # 컴파일 오류: 'badFunc' can have side effects
  # echo "debug: ", n  # 컴파일 오류: 'badFunc' can have side effects
  n + 1

echo square(7)  # 49
```

`func`는 다음과 같은 장점이 있습니다.

| 구분 | `proc` | `func` |
|------|--------|--------|
| 전역 변수 읽기/쓰기 | 허용 | **불허** |
| I/O(`echo`, 파일, 네트워크 등) | 허용 | **불허** |
| `var` 매개변수 수정 | 허용 | **허용** (호출자가 명시적으로 넘긴 인자만) |
| 컴파일 타임 실행 가능 여부 | 부수 효과가 없으면 가능 | 기본적으로 매우 적합 |
| 병렬성 및 테스트 용이성 | 상태 의존 가능 | 예측 가능하고 테스트하기 쉬움 |

주의할 점은 `func`라도 `var` 매개변수를 받아 그 인자를 수정하는 것은 허용된다는 것입니다. 여기서 말하는 부수 효과는 "외부(전역) 상태에 의존하거나 변경하는 것"을 의미하기 때문입니다.

```nim
func clampInPlace(value: var int; low, high: int) =
  if value < low: value = low
  elif value > high: value = high

var score = 120
clampInPlace(score, 0, 100)
echo score  # 100
```

Nim 2에서는 `func` 사용이 널리 권장됩니다. 비즈니스 로직이나 계산 함수를 `func`로 분리해 두면, 코드가 커져도 상태 변경이 일어나는 지점을 한눈에 파악할 수 있습니다.

> **참고**: 디버깅할 때 잠깐 `func` 안에서 `echo`를 찍고 싶다면 `{.noSideEffect.}` 검사를 잠시 우회하는 `debugEcho`를 사용할 수 있습니다. `debugEcho`는 표준 출력이 아니라 디버그 전용으로 허용된 특수 프로시저입니다.

## 5.4 프로시저 오버로딩

Nim은 매개변수의 타입과 개수가 다르면 **같은 이름의 프로시저를 여러 개 정의(오버로딩)**할 수 있습니다. 컴파일러가 호출 지점의 인자 타입을 보고 가장 잘 맞는 오버로드를 정적으로 선택하므로 런타임 비용이 전혀 없습니다.

```nim
func formatValue(x: int): string =
  "정수(" & $x & ")"

func formatValue(x: float): string =
  "실수(" & $x & ")"

func formatValue(x: bool): string =
  if x: "참" else: "거짓"

echo formatValue(42)
echo formatValue(3.14)
echo formatValue(true)
```

실행 결과:

```text
정수(42)
실수(3.14)
참
```

다만 두 오버로드가 암묵적 변환 등으로 인해 똑같이 적합하다고 판단되면, 컴파일러는 추측하지 않고 **모호한 호출(ambiguous call)** 오류를 발생시킵니다. 이때는 인자 타입을 명확히 지정하거나 프로시저 이름을 구분하면 됩니다.

## 5.5 UFCS (Uniform Function Call Syntax)

**UFCS(Uniform Function Call Syntax)**는 함수 호출의 첫 번째 인자를 점(`.`) 앞에 적을 수 있게 해 주는 문법입니다. 즉, `f(a, b)`와 `a.f(b)`는 완전히 동일한 의미를 가지며, 컴파일러는 둘을 똑같은 코드로 변환합니다.

![UFCS 호출 변환 흐름](images/ch05-ufcs-flow.svg)

위 그림처럼 메서드 호출 스타일(`x.foo(y).bar()`), 중첩 호출 스타일(`bar(foo(x, y))`), 그리고 명령 구문(`echo x.foo y`)은 모두 같은 프로시저 호출로 귀결됩니다.

```nim
import std/strutils

func addPrefix(s, prefix: string): string =
  prefix & s

func emphasize(s: string): string =
  s & "!"

# 중첩 호출 스타일
let a = emphasize(addPrefix(strip("  nim  "), "hello "))

# UFCS 메서드 체이닝 스타일
let b = "  nim  "
  .strip()
  .addPrefix("hello ")
  .emphasize()

echo a
echo b
```

실행 결과:

```text
hello nim!
hello nim!
```

두 결과는 완전히 같지만, 읽는 순서를 생각해 보세요. 중첩 호출은 안쪽(`strip`)에서 바깥쪽(`emphasize`)으로 거꾸로 읽어야 하는 반면, UFCS 체이닝은 데이터가 흘러가는 순서(위에서 아래로, 왼쪽에서 오른쪽으로) 그대로 읽힙니다.

### UFCS가 강력한 이유

객체지향 언어에서는 보통 클래스 정의 안에 메서드를 넣어야만 `x.method()` 형태로 쓸 수 있습니다. 이미 배포된 표준 라이브러리의 `string`이나 `seq` 타입에 새 메서드를 추가하려면 래퍼 클래스를 만들거나 확장 메서드 문법을 따로 배워야 합니다.

하지만 Nim에서는 **첫 번째 매개변수가 `string`인 일반 `proc`나 `func`를 정의하기만 하면** 즉시 `"hello".myFunc()`처럼 사용할 수 있습니다.

```nim
import std/strutils

func slugify(text: string): string =
  text.strip().toLowerAscii().replace(" ", "-")

let title = "  Nim 2 Language Guide  "
echo title.slugify()  # nim-2-language-guide
```

### 인자가 하나일 때의 괄호 생략

UFCS로 호출할 때 첫 번째 인자 외에 추가 인자가 없으면 `()`를 생략할 수 있습니다. 프로퍼티(getter)처럼 보이지만 실제로는 일반 프로시저 호출입니다.

```nim
let s = "Nim"
echo s.len        # len(s) -> 3
echo s.toUpperAscii  # toUpperAscii(s) -> NIM
```

단, 가독성을 위해 부수 효과가 없는 단순 조회(`s.len`, `s.isEmpty`)는 괄호를 생략하고, 변형이나 동작을 수행하는 호출(`s.strip()`, `list.add(x)`)은 괄호를 붙이는 것이 일관된 관용구입니다.

## 5.6 명령 구문(Command Syntax)과 파이프 스타일

Nim은 호출 시 바깥쪽 괄호를 생략할 수 있는 **명령 구문(command syntax)**을 지원합니다. 우리가 1장부터 써 온 `echo "Hello"`가 바로 명령 구문입니다. 원래는 `echo("Hello")`이지만 괄호를 생략해 명령어처럼 적을 수 있습니다.

```nim
import std/strutils

proc greet(name: string; times = 1) =
  for _ in 0 ..< times:
    echo "안녕, ", name, "!"

greet "민수"
greet "서연", 2
echo "  hello nim  ".strip.toUpperAscii
```

실행 결과:

```text
안녕, 민수!
안녕, 서연!
안녕, 서연!
HELLO NIM
```

명령 구문과 UFCS가 결합되면 DSL(도메인 특화 언어)처럼 읽기 쉬운 코드를 작성할 수 있습니다. 다만 중첩된 식에서 명령 구문을 과도하게 쓰면 어떤 인자가 어느 프로시저에 속하는지 헷갈릴 수 있습니다.

```nim
# 헷갈리기 쉬운 형태:
# echo greet "민수", 2

# 권장: 가장 바깥쪽 호출(echo, assert, log 등)에만 명령 구문을 사용하고
# 내부 호출에는 괄호를 명시합니다.
echo "Nim".repeat(3)
```

## 5.7 연산자 프로시저와 식별자 스타일 불감성

Nim에서는 `+`, `-`, `*`, `&` 같은 연산자도 사실은 일반 프로시저입니다. 역따옴표(backtick)로 연산자를 감싸면 사용자 정의 연산자를 직접 만들 수도 있습니다.

```nim
func `~=`(a, b: float): bool =
  abs(a - b) < 1e-6

echo 0.1 + 0.2 == 0.3   # false (부동소수점 오차)
echo 0.1 + 0.2 ~= 0.3   # true
```

또한 Nim에는 **식별자 스타일 불감성(style insensitivity)** 규칙이 있습니다. 프로시저 이름의 첫 글자를 제외한 대소문자와 밑줄(`_`)을 무시합니다. 따라서 `toUpperAscii`, `to_upper_ascii`, `toupperascii`는 Nim 컴파일러에게 모두 같은 이름으로 취급됩니다.

> **참고**: 다른 사람이 작성한 라이브러리를 사용할 때 카멜케이스(`myFunc`)와 스네이크케이스(`my_func`)가 충돌하지 않도록 해 주는 기능이지만, 한 프로젝트 안에서는 **카멜케이스(`camelCase`)**처럼 한 가지 스타일로 통일하는 것이 좋습니다. Nim 표준 라이브러리와 공식 스타일 가이드는 프로시저와 변수에 `camelCase`, 타입에 `PascalCase`를 권장합니다.

## 5.8 일급 함수와 익명 프로시저 맛보기

Nim에서 프로시저는 변수에 저장하거나 다른 프로시저의 인자로 전달할 수 있는 일급 값(first-class value)입니다. 본격적인 클로저와 제네릭은 11장에서 다루지만, 기본 형태를 미리 익혀 두면 유용합니다.

```nim
proc applyTwice(f: proc(x: int): int; value: int): int =
  f(f(value))

func inc(n: int): int = n + 1

echo applyTwice(inc, 5)                          # 7
echo applyTwice(proc(x: int): int = x * 2, 3)    # 12
```

실행 결과:

```text
7
12
```

여기서 `proc(x: int): int`는 "정수를 받아 정수를 반환하는 프로시저 타입"을 의미합니다. 이름이 없는 익명 프로시저(`proc(x: int): int = x * 2`)를 인자 자리에 바로 넘겨 코드를 간결하게 만들 수도 있습니다.

## 5.9 자주 하는 실수와 모범 사례

1. **반환값 무시 오류**: `seq.add`는 반환값이 없지만 `strutils.replace`는 새 문자열을 반환합니다. `s.replace("a", "b")`만 호출하면 오류가 나므로 반드시 결과를 변수에 대입하거나 `discard`해야 합니다.
2. **`let` 변수를 `var` 매개변수에 넘기기**: `var` 매개변수는 호출자의 변수를 직접 수정하므로 `let`이나 `const`를 넘길 수 없습니다. 변경이 필요하면 `var`로 선언하세요.
3. **재귀 종료 조건 누락**: 재귀 `proc`/`func`를 작성할 때는 기저 사례(base case)를 가장 먼저 작성해 스택 오버플로를 방지합니다.
4. **명확한 순수성 분리**: 계산과 데이터 변환은 `func`로, 출력·파일·네트워크 같은 부수 효과는 `proc`로 분리하면 테스트와 유지보수가 훨씬 쉬워집니다.

## 요약

- `proc`는 일반 프로시저, `func`는 부수 효과가 없는 순수 함수(`{.noSideEffect.}`)를 정의합니다.
- 모든 반환 프로시저에는 암묵적 변수 `result`가 제공되며, 마지막 표현식의 값이 자동으로 반환됩니다.
- 반환값을 의도적으로 버릴 때는 `discard`를 사용해야 합니다.
- 매개변수는 기본적으로 불변이며, 호출자의 값을 수정하려면 `var` 매개변수를 사용합니다.
- 기본값 매개변수, 이름 지정 인자, `varargs`, 오버로딩을 통해 유연하고 안전한 인터페이스를 설계할 수 있습니다.
- **UFCS** 덕분에 첫 번째 인자 타입만 맞으면 어떤 프로시저든 `x.foo(y)` 형태로 호출하고 체이닝할 수 있습니다.

## 연습문제

1. 정수 하나를 받아 짝수이면 `true`, 홀수이면 `false`를 반환하는 `isEven`을 `func`로 작성하세요. `return` 없이 마지막 표현식만 사용해 보세요.
2. 두 개의 `var int` 매개변수를 받아 값을 서로 바꾸는 `swapInts` 프로시저를 작성하고, 동작을 확인하는 예제를 만드세요.
3. `std/strutils`의 `strip`, `toLowerAscii`, `split`과 사용자 정의 `func`를 결합해 `"  Apple, BANANA , cherry  "`를 `"apple | banana | cherry"`로 바꾸는 UFCS 체이닝 코드를 작성하세요.
4. `formatLabel`이라는 이름으로 `int`, `float`, `string`을 각각 받아 다른 형식으로 문자열을 돌려주는 오버로딩 프로시저 3개를 구현하세요.
5. `varargs[int]`를 받아 최댓값을 반환하는 `maxAll`을 작성하세요. 인자가 하나도 없을 때는 `0`을 반환하도록 처리하세요.

---

📖 [◀ 이전: 4장. 연산자, 제어문과 반복문](ch04-연산자제어문과반복문.md) | [목차](00-목차.md) | [다음: 6장. 배열, 시퀀스(seq)와 슬라이스 ▶](ch06-배열시퀀스와슬라이스.md)
