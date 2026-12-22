# 8장. object, 튜플과 열거형(enum)

📖 [◀ 이전: 7장. 테이블(Table), 세트(HashSet)와 문자열](ch07-테이블세트와문자열.md) | [목차](00-목차.md) | [다음: 9장. 케이스 오브젝트(Variant Object)와 distinct 타입 ▶](ch09-케이스오브젝트와distinct.md)

---

기본 자료형과 시퀀스만으로는 복잡한 도메인 개념을 안전하게 표현하기 어렵습니다. 예를 들어 사용자 정보를 이름·나이·활성 여부라는 서로 다른 타입의 데이터로 묶어야 할 때, 혹은 HTTP 상태나 주문 단계처럼 정해진 몇 가지 값 중 하나만 허용해야 할 때가 있습니다.

이 장에서는 Nim 타입 시스템의 핵심 주춧돌인 **`object`**(값 타입 구조체), **`tuple`**(가벼운 익명/기명 묶음), 그리고 **`enum`**(열거형)을 살펴봅니다. 이 세 가지를 잘 활용하면 컴파일러가 수많은 논리 오류를 실행 전에 대신 잡아 줍니다.

## 8.1 `object`: 값 타입 구조체

Nim의 `object`는 C의 `struct`나 Rust의 `struct`에 해당하는 **값 타입(value type)** 복합 자료구조입니다. 기본적으로 스택에 인라인으로 저장되며, 다른 변수에 대입하면 복사(또는 move 최적화)됩니다.

```nim
type
  User = object
    name: string
    age: int
    active: bool

var u1 = User(name: "민수", age: 29, active: true)
var u2 = u1          # 값 복사
u2.name = "지영"

echo u1              # (name: "민수", age: 29, active: true)
echo u2              # (name: "지영", age: 29, active: true)
```

실행 결과:

```text
(name: "민수", age: 29, active: true)
(name: "지영", age: 29, active: true)
```

Nim은 `object`를 출력할 때 자동으로 `(필드명: 값, ...)` 형태의 `$` 표현을 만들어 주므로 디버깅이 매우 편리합니다. 또한 필드를 초기화하지 않으면 각 타입의 기본값(`""`, `0`, `false`)으로 안전하게 초기화됩니다.

### Nim 2.0의 필드 기본값 지정

Nim 2.0부터는 `object` 정의 안에 각 필드의 기본값을 직접 선언할 수 있습니다. 설정 구조체나 옵션 타입을 만들 때 특히 유용합니다.

```nim
type
  ServerConfig = object
    host: string = "127.0.0.1"
    port: int = 8080
    useTls: bool = false

let defaultCfg = ServerConfig()
let prodCfg = ServerConfig(host: "api.example.com", port: 443, useTls: true)

echo defaultCfg
echo prodCfg
```

실행 결과:

```text
(host: "127.0.0.1", port: 8080, useTls: false)
(host: "api.example.com", port: 443, useTls: true)
```

### 생성자 관용구와 UFCS 메서드 패턴

Nim에는 클래스나 생성자(`__init__`, `constructor`) 키워드가 따로 없습니다. 대신 **`init`으로 시작하는 프로시저**를 생성자 관용구로 쓰고, 첫 번째 인자를 해당 `object` 타입으로 받는 `proc`/`func`를 정의해 UFCS로 메서드처럼 호출합니다.

```nim
type
  Counter = object
    value: int
    step: int = 1

func initCounter(start = 0; step = 1): Counter =
  Counter(value: start, step: step)

func inc(c: var Counter) =
  c.value += c.step

func current(c: Counter): int =
  c.value

var c = initCounter(start = 10, step = 5)
c.inc()
c.inc()
echo "현재 값: ", c.current
```

실행 결과:

```text
현재 값: 20
```

상태를 변경하는 프로시저는 `c: var Counter`로, 읽기만 하는 프로시저는 `c: Counter`로 선언합니다. 이렇게 하면 함수 시그니처만 보고도 그 호출이 객체를 수정하는지 한눈에 알 수 있습니다.

### 모듈 외부 공개(`*`)

다른 모듈에서 `object` 타입이나 필드에 접근하게 하려면 이름 뒤에 `*`를 붙입니다(모듈과 접근 제어는 12장에서 자세히 다룹니다).

```nim
type
  Point* = object
    x*: float
    y*: float
```

필드에 `*`를 붙이지 않으면 모듈 외부에서 직접 읽거나 쓸 수 없는 비공개(private) 필드가 되어, 자연스럽게 캡슐화가 이루어집니다.

### `object`의 비교와 상속 맛보기

같은 `object` 타입의 두 값은 `==`로 모든 필드를 자동 비교할 수 있습니다. 또한 `RootObj`를 상속해 단일 상속 계층(`of`)을 만들 수도 있습니다. 다만 값 타입 `object`를 상속 계층으로 쓰면 대입 시 하위 필드가 잘리는 슬라이싱(slicing) 문제가 생길 수 있으므로, 다형성이 필요할 때는 보통 10장에서 배울 **`ref object`**나 9장의 **케이스 오브젝트(variant object)**를 사용합니다.

## 8.2 튜플(`tuple`): 가벼운 데이터 묶음

이름 있는 새 `object` 타입을 정의할 정도는 아니지만, 몇 개의 값을 임시로 묶어 다루고 싶을 때 **`tuple`**을 사용합니다. 함수에서 **여러 값을 동시에 반환**할 때 가장 빛을 발합니다.

### 익명 튜플과 기명 튜플

튜플은 필드 이름이 없는 익명 튜플과 필드 이름이 있는 기명 튜플 두 가지 형태로 쓸 수 있습니다.

```nim
# 익명 튜플
let pair = ("Nim", 2.0)
echo pair[0], " ", pair[1]

# 기명 튜플
let user = (name: "현우", age: 30)
echo user.name, " (", user.age, "세)"
echo user[0], ", ", user[1]   # 인덱스로도 접근 가능
```

실행 결과:

```text
Nim 2.0
현우 (30세)
현우, 30
```

### 구조 분해(Destructuring)와 다중 반환값

`let (a, b) = ...` 문법으로 튜플을 여러 변수에 한 번에 풀어서 담을 수 있습니다.

```nim
func divMod(a, b: int): (int, int) =
  (a div b, a mod b)

let (q, r) = divMod(17, 5)
echo "몫: ", q, ", 나머지: ", r

# 사용하지 않는 값은 밑줄(_)로 무시 가능
let (onlyQ, _) = divMod(23, 4)
echo "23 div 4 = ", onlyQ
```

실행 결과:

```text
몫: 3, 나머지: 2
23 div 4 = 5
```

### `object`와 `tuple`은 언제 구분해 쓸까요?

| 비교 항목 | `object` | `tuple` |
|-----------|----------|---------|
| 타입 동등성 | **명목적(nominal)** — 이름이 다르면 다른 타입 | **구조적(structural)** — 필드 이름과 타입이 같으면 호환 |
| 캡슐화(`*`) | 필드별 공개/비공개 제어 가능 | 모든 필드가 항상 공개 |
| 상속/케이스 | `of`, 케이스 오브젝트 지원 | 미지원 |
| 기본값 지정 | 필드별 기본값 지원 (Nim 2) | 미지원 |
| 적합한 용도 | 도메인 모델, API 인터페이스, 상태 구조체 | 함수 다중 반환값, 임시 그룹, 테이블 키 |

특히 `object`는 **명목적 타입**이기 때문에 필드가 완전히 똑같은 `Point2D`와 `Vector2D`를 실수로 섞어 쓰는 버그를 컴파일러가 막아 줍니다. 따라서 공개 API나 핵심 도메인 모델에는 `object`를, 가벼운 내부 반환값에는 `tuple`을 쓰는 것이 정석입니다.

## 8.3 열거형(`enum`): 유한한 선택지를 안전하게

`enum`은 미리 정의된 유한한 값들 중 하나만 가질 수 있는 타입입니다. 문자열이나 매직 넘버(`0`, `1`, `2`) 대신 `enum`을 쓰면 오타가 컴파일 오류로 잡히고, 코드의 의도가 명확해집니다.

```nim
type
  OrderStatus = enum
    osPending
    osPaid
    osShipped
    osCancelled

var status = osPending
status = osPaid
echo status            # osPaid
echo ord(status)       # 1 (0부터 시작하는 내부 정수값)
```

### 문자열 값과 정수 값 지정

각 항목에 `$` 출력용 문자열이나 명시적 정수 값을 붙일 수 있습니다.

```nim
type
  Direction = enum
    dirNorth = "북쪽"
    dirEast  = "동쪽"
    dirSouth = "남쪽"
    dirWest  = "서쪽"

  HttpStatus = enum
    httpOk = 200
    httpNotFound = 404
    httpServerError = 500

echo dirNorth                # 북쪽
echo ord(httpNotFound)       # 404
```

### `{.pure.}` 프래그마로 이름 충돌 방지

기본적으로 Nim의 `enum` 항목은 선언된 스코프에 그대로 노출됩니다. 그래서 `osPending`처럼 접두사를 붙이는 관례를 많이 씁니다. 만약 `Status.pending`처럼 타입 이름을 붙여서만 접근하고 싶다면 `{.pure.}` 프래그마를 사용하세요.

```nim
type
  Color {.pure.} = enum
    Red, Green, Blue

  TrafficLight {.pure.} = enum
    Red, Yellow, Green

let c = Color.Red
let light = TrafficLight.Red
echo c, " / ", light
```

실행 결과:

```text
Red / Red
```

두 `enum`이 모두 `Red`와 `Green`을 갖지만 `{.pure.}` 덕분에 이름 충돌이 전혀 일어나지 않습니다.

### `case` 완전성 검사와 열거형 유틸리티

`enum`의 가장 큰 강점은 `case` 문과 만났을 때 드러납니다. **모든 `enum` 항목을 처리하지 않으면 컴파일러가 오류를 냅니다.** 나중에 새 항목을 추가했는데 어떤 `case` 문을 고치는 걸 잊었다면, 프로그램이 실행되기도 전에 컴파일러가 정확히 그 위치를 알려 줍니다.

```nim
type
  LogLevel {.pure.} = enum
    Debug, Info, Warn, Error

func badge(level: LogLevel): string =
  case level
  of LogLevel.Debug: "[DBG]"
  of LogLevel.Info:  "[INF]"
  of LogLevel.Warn:  "[WRN]"
  of LogLevel.Error: "[ERR]"

echo badge(LogLevel.Warn)

# 순서형(ordinal) 연산: low, high, succ, pred
echo "첫 값: ", low(LogLevel), ", 끝 값: ", high(LogLevel)
echo "Info 다음: ", succ(LogLevel.Info)
```

실행 결과:

```text
[WRN]
첫 값: Debug, 끝 값: Error
Info 다음: Warn
```

### 내장 비트 집합 `set[MyEnum]`

Nim은 열거형이나 `char`, 작은 정수 범위에 대해 **초고속 비트 집합(`set[T]`)**을 언어 차원에서 기본 제공합니다. `std/sets`의 `HashSet`과 달리 힙 할당이 없고 CPU 비트 연산 몇 번으로 포함 여부와 합집합·교집합을 계산합니다.

```nim
type
  Permission {.pure.} = enum
    Read, Write, Execute, Admin

var perms: set[Permission] = {Permission.Read, Permission.Write}
perms.incl(Permission.Execute)

if Permission.Write in perms:
  echo "쓰기 권한이 있습니다."

echo "관리자 권한? ", Permission.Admin in perms
echo "현재 권한: ", perms
```

실행 결과:

```text
쓰기 권한이 있습니다.
관리자 권한? false
현재 권한: {Read, Write, Execute}
```

## 8.4 자주 하는 실수

1. **불변 `object`의 필드 수정 시도**: `let u = User(...)`로 만든 객체는 필드를 바꿀 수 없습니다. 수정이 필요하면 `var`로 선언하고, 변경 프로시저의 매개변수에는 `var User`를 붙이세요.
2. **비공개 필드를 다른 모듈에서 접근**: `type`과 필드에 `*`를 붙이지 않으면 모듈 외부에서 접근할 수 없습니다.
3. **`enum`의 `case` 분기에서 `else` 남용**: 모든 항목을 명시적으로 나열해야 새 항목을 추가했을 때 컴파일러의 완전성 검사를 받을 수 있습니다. `else`를 쓰면 누락된 분기를 컴파일러가 놓치게 됩니다.
4. **불연속 정수 `enum`에 `succ`/`pred` 사용**: `HttpStatus(200, 404, 500)`처럼 값 사이에 빈틈이 있는 열거형은 일부 연산과 `for x in HttpStatus:` 순회에 제약이 있습니다.

## 요약

- `object`는 값 타입 구조체로, Nim 2에서는 필드 기본값을 직접 지정할 수 있으며 `initXxx` 생성자와 UFCS 프로시저로 추상화합니다.
- `tuple`은 구조적 타입의 가벼운 묶음으로, 함수의 다중 반환값과 구조 분해(`let (a, b) = ...`)에 적합합니다.
- `enum`은 유한한 선택지를 안전하게 표현하며, `{.pure.}` 프래그마로 이름 충돌을 막고 `case` 문과 결합해 완전성 검사를 제공합니다.
- `set[MyEnum]`은 힙 할당 없이 동작하는 내장 비트 집합으로 플래그·권한 표현에 매우 빠르고 깔끔합니다.

## 연습문제

1. `width`, `height: float`(기본값 `1.0`)를 필드로 갖는 `Rectangle` `object`와, 넓이(`area`)·둘레(`perimeter`)를 계산하는 UFCS `func`를 작성하세요.
2. 정수 `openArray[int]`를 받아 `(최솟값, 최댓값)` 튜플을 반환하는 `minMax` 함수를 작성하고 구조 분해로 결과를 출력하세요.
3. `Season {.pure.}` 열거형(`Spring`, `Summer`, `Autumn`, `Winter`)을 정의하고, `case` 문으로 계절별 추천 옷차림을 돌려주는 `recommendOutfit` 함수를 작성하세요.
4. `FeatureFlag {.pure.}` 열거형과 `set[FeatureFlag]`를 사용해 기능 플래그를 켜고(`incl`), 끄고(`excl`), 확인(`in`)하는 예제를 작성하세요.
5. `User` `object`에 `initUser` 생성자 관용구와 `rename(u: var User; newName: string)` 프로시저를 구현해 동작을 확인하세요.

---

📖 [◀ 이전: 7장. 테이블(Table), 세트(HashSet)와 문자열](ch07-테이블세트와문자열.md) | [목차](00-목차.md) | [다음: 9장. 케이스 오브젝트(Variant Object)와 distinct 타입 ▶](ch09-케이스오브젝트와distinct.md)
