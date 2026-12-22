# 10장. enum, bit_set과 union(태그 공용체)

📖 [◀ 이전: 9장. 구조체(struct), using과 임베딩](ch09-구조체using과임베딩.md) | [목차](00-목차.md) | [다음: 11장. 제네릭(parapoly)과 distinct 타입 ▶](ch11-제네릭과distinct타입.md)

---

구조체가 여러 필드를 **"그리고(AND)"** 관계로 묶는 타입이라면, `enum`과 `union`은 여러 선택지 중 하나를 **"또는(OR)"** 관계로 표현하는 타입입니다. 그리고 여기에 Odin이 일급 문법으로 제공하는 **`bit_set`**을 더하면, C에서 흔히 비트 시프트(`1 << 3`)와 매크로로 어렵게 작성하던 플래그 집합을 타입 안전하고 읽기 쉽게 다룰 수 있습니다.

이 장에서는 열거형(`enum`)과 열거 배열(enumerated array), 타입 안전한 비트 집합(`bit_set`), 그리고 태그 공용체(`union`)와 타입 스위치를 차례대로 살펴봅니다.

---

## 10.1 열거형(`enum`)

`enum`은 서로 연관된 이름 있는 상수 집합을 정의합니다.

```odin
package main

import "core:fmt"

Direction :: enum {
    North,
    South,
    East,
    West,
}

// 기반 정수 타입을 명시할 수 있습니다.
HttpStatus :: enum u16 {
    OK        = 200,
    NotFound  = 404,
    ServerErr = 500,
}

main :: proc() {
    dir := Direction.North
    // 타입이 문맥상 명확하면 암묵적 선택자(.North)를 쓸 수 있습니다.
    dir = .East

    fmt.println("dir:", dir, "정수값:", int(dir))

    status: HttpStatus = .NotFound
    fmt.println("status:", status, "코드:", u16(status), "크기:", size_of(status))
}
```

실행 결과:

```text
dir: East 정수값: 2
status: NotFound 코드: 404 크기: 2
```

Odin의 `enum`에는 실무에서 매우 반가운 특징들이 있습니다.

- **암묵적 선택자(implicit selector)**: 변수 타입이나 매개변수 타입이 이미 `Direction`으로 알려져 있으면 `Direction.East` 대신 `.East`로 간결하게 적을 수 있습니다.
- **제로 초기화 안전성**: `enum`의 기본값은 `0`입니다. 그래서 첫 번째 열거자를 `None`이나 가장 안전한 기본 상태로 두는 관례가 자주 쓰입니다.
- **출력 친화적**: `core:fmt`가 열거자 이름을 그대로 문자열로 출력해 주므로 디버깅이 훨씬 편합니다.
- **기반 타입 지정**: `enum u8`, `enum i32`처럼 저장 크기를 직접 정할 수 있으며, 생략하면 기본값은 `int`입니다.

### 완전한 `switch`와 `#partial switch`

`enum` 값으로 `switch`를 작성하면 컴파일러가 **모든 열거자를 처리했는지** 검사해 줍니다.

```odin
package main

import "core:fmt"

State :: enum {
    Idle,
    Running,
    Paused,
    GameOver,
}

describe :: proc(s: State) -> string {
    // 모든 케이스를 다루지 않으면 컴파일 오류가 발생합니다.
    switch s {
    case .Idle:     return "대기 중"
    case .Running:  return "실행 중"
    case .Paused:   return "일시 정지"
    case .GameOver: return "게임 종료"
    }
    return ""
}

is_active :: proc(s: State) -> bool {
    // 일부 케이스만 처리하고 싶다면 #partial을 명시합니다.
    #partial switch s {
    case .Running, .Paused:
        return true
    }
    return false
}

main :: proc() {
    fmt.println(describe(.Running), "활성?", is_active(.Running))
    fmt.println(describe(.Idle),    "활성?", is_active(.Idle))
}
```

실행 결과:

```text
실행 중 활성? true
대기 중 활성? false
```

`State`에 나중에 `.Loading` 같은 새 상태를 추가하면, 컴파일러가 `#partial`이 없는 모든 `switch` 문을 즉시 알려 줍니다. 덕분에 누락된 분기로 인한 런타임 버그를 크게 줄일 수 있습니다.

### 열거 배열(Enumerated Array)

Odin에서는 `enum`을 배열의 인덱스 타입으로 바로 사용할 수 있습니다.

```odin
package main

import "core:fmt"

Direction :: enum {
    North,
    East,
    South,
    West,
}

Vec2 :: struct {
    x, y: f32,
}

// 모든 Direction 값이 채워졌는지 컴파일러가 검사합니다!
dir_vectors := [Direction]Vec2{
    .North = { 0, -1},
    .East  = { 1,  0},
    .South = { 0,  1},
    .West  = {-1,  0},
}

main :: proc() {
    for vec, dir in dir_vectors {
        fmt.printf("%v -> (%.0f, %.0f)\n", dir, vec.x, vec.y)
    }

    // 인덱스로 바로 접근
    fmt.println("East:", dir_vectors[.East])
}
```

실행 결과:

```text
North -> (0, -1)
East -> (1, 0)
South -> (0, 1)
West -> (-1, 0)
East: Vec2{x = 1, y = 0}
```

`switch` 문 대신 테이블 조회(lookup table)로 코드를 깔끔하게 바꿀 수 있고, 새 열거자가 추가될 때 빠뜨린 항목도 컴파일 타임에 잡힙니다. 일부만 초기화하고 나머지를 제로값으로 두고 싶다면 `#partial [Direction]Vec2{ ... }`를 사용합니다.

---

## 10.2 비트 집합(`bit_set`)

C나 C++에서 권한 플래그, 키 입력 상태, 충돌 레이어 등을 표현할 때는 보통 다음과 같이 작성합니다.

```c
// C 방식: 비트 위치를 직접 계산하고, 잘못된 조합을 컴파일러가 못 잡습니다.
#define PERM_READ  (1 << 0)
#define PERM_WRITE (1 << 1)
#define PERM_EXEC  (1 << 2)
unsigned int flags = PERM_READ | PERM_WRITE;
if (flags & PERM_READ) { ... }
```

Odin에서는 이 문제를 **언어 차원의 `bit_set` 타입**으로 해결합니다. 내부적으로는 비트마스크와 똑같이 1바이트~수 바이트 정수 연산으로 컴파일되므로 **성능 손실이 전혀 없으면서도** 완벽한 타입 안전성과 가독성을 제공합니다.

```odin
package main

import "core:fmt"

Permission :: enum {
    Read,
    Write,
    Execute,
}

// 기반 저장 타입을 u8로 지정 (생략하면 가장 작은 적합한 정수 타입 자동 선택)
Permissions :: bit_set[Permission; u8]

main :: proc() {
    // 집합 리터럴로 초기화
    p: Permissions = {.Read, .Write}
    fmt.println("초기 권한:", p, "크기:", size_of(p))

    // 원소 포함 여부 확인 (in / not_in)
    if .Read in p {
        fmt.println("읽기 권한이 있습니다.")
    }
    if .Execute not_in p {
        fmt.println("실행 권한이 없습니다.")
    }

    // 합집합(+) 또는 (|) — 권한 추가
    p += {.Execute}
    fmt.println("추가 후:", p)

    // 차집합(-) — 권한 제거
    p -= {.Write}
    fmt.println("제거 후:", p)

    // 대칭 차집합(~) — 토글
    p ~= {.Read, .Write}
    fmt.println("토글 후:", p)

    // 원소 개수: card()
    fmt.println("켜진 권한 수:", card(p))

    // 두 집합의 교집합(&)
    required: Permissions = {.Write, .Execute}
    fmt.println("교집합:", p & required)
    fmt.println("모든 필수 권한 포함?", required <= p)
}
```

실행 결과:

```text
초기 권한: Permissions{.Read, .Write} 크기: 1
읽기 권한이 있습니다.
실행 권한이 없습니다.
추가 후: Permissions{.Read, .Write, .Execute}
제거 후: Permissions{.Read, .Execute}
토글 후: Permissions{.Write, .Execute}
켜진 권한 수: 2
교집합: Permissions{.Write, .Execute}
모든 필수 권한 포함? true
```

### `bit_set` 연산자 한눈에 보기

| 연산 | 의미 |
|---|---|
| `a \| b`, `a + b` | 합집합(원소 추가) |
| `a & b` | 교집합(공통 원소 확인) |
| `a - b`, `a &~ b` | 차집합(원소 제거) |
| `a ~ b` | 대칭 차집합(XOR, 토글) |
| `x in a`, `x not_in a` | 원소 포함 여부 |
| `a <= b`, `a >= b` | 부분집합 / 상위집합 검사 |
| `card(a)` | 켜져 있는 비트(원소)의 개수 |
| `incl(&a, x)`, `excl(&a, x)` | 원소 하나를 제자리에서 추가/제거 |

`bit_set`은 `enum`뿐 아니라 **정수 범위**에도 바로 쓸 수 있습니다. 예를 들어 `Digits :: bit_set['0'..='9']`나 `AsciiLower :: bit_set['a'..='z']`처럼 선언하면 문자 분류기를 극도로 빠르고 읽기 쉽게 만들 수 있습니다.

> **참고**: `bit_set`에 사용하는 `enum`의 값은 비트 위치로 매핑되므로 연속적이고 작은 값(예: 0~63, 최대 128비트)이어야 합니다. `HttpStatus`처럼 `200`, `404` 같은 큰 값을 가진 `enum`은 `bit_set`으로 사용할 수 없습니다.

---

## 10.3 태그 공용체(`union`)

C의 일반 공용체(raw union)는 현재 어떤 필드가 유효한지 타입 자체가 기억하지 못해 잘못된 필드를 읽어도 아무도 막아 주지 못합니다. 반면 Odin의 `union`은 **태그 공용체(tagged union / sum type)**로서, 현재 담긴 값의 타입 태그를 함께 보관하고 런타임·컴파일타임에 안전하게 검사합니다.

```odin
package main

import "core:fmt"

Value :: union {
    int,
    f64,
    string,
    bool,
}

print_value :: proc(v: Value) {
    // 타입 스위치: v의 실제 타입에 따라 안전하게 분기합니다.
    switch inner in v {
    case int:
        fmt.printf("정수: %d\n", inner)
    case f64:
        fmt.printf("실수: %.2f\n", inner)
    case string:
        fmt.printf("문자열: %q\n", inner)
    case bool:
        fmt.printf("불리언: %v\n", inner)
    case nil:
        fmt.println("비어 있음(nil)")
    }
}

main :: proc() {
    v: Value // 제로값은 nil
    print_value(v)

    v = 42
    print_value(v)

    v = 3.14159
    print_value(v)

    v = "Odin"
    print_value(v)

    // 타입 단언(type assertion)으로 특정 타입 꺼내기
    if s, ok := v.(string); ok {
        fmt.println("문자열 길이:", len(s))
    }
}
```

실행 결과:

```text
비어 있음(nil)
정수: 42
실수: 3.14
문자열: "Odin"
문자열 길이: 4
```

### `union`의 기본 메모리 구조와 크기

일반 `union`은 내부적으로 다음 두 부분을 합친 크기를 가집니다.

- 가장 큰 변형(variant) 타입의 크기
- 어떤 타입이 저장되어 있는지 기록하는 태그 정수(보통 1~8바이트, 정렬 패딩 포함)

```odin
package main

import "core:fmt"

Small :: union {
    u8,
    u16,
}

Large :: union {
    u8,
    [16]u8,
}

main :: proc() {
    fmt.printf("Small: size=%d, align=%d\n", size_of(Small), align_of(Small))
    fmt.printf("Large: size=%d, align=%d\n", size_of(Large), align_of(Large))
}
```

실행 결과:

```text
Small: size=4, align=2
Large: size=17, align=1
```

### `union` 태그 디렉티브: `#no_nil`, `#shared_nil`, `#maybe`

기본 `union`은 제로값이 `nil`(어느 변형도 들어 있지 않은 상태)입니다. 상황에 따라 이 규칙을 바꾸고 싶을 때 디렉티브를 붙입니다.

| 디렉티브 | 의미 |
|---|---|
| `union { ... }` | 기본. `nil` 상태를 허용하며, 제로값은 `nil`입니다. |
| `union #no_nil { ... }` | `nil` 상태를 금지합니다. 제로값은 첫 번째 변형의 제로값입니다. |
| `union #shared_nil { ... }` | 포인터/슬라이스/맵 등 자체가 `nil`을 가질 수 있는 타입의 `nil`과 union의 `nil`을 공유합니다. |
| `union #maybe { ... }` | 단일 변형 `union #maybe { T }`처럼 Optional(`Maybe(T)`)을 표현할 때 사용합니다. |

`#no_nil`은 상태 머신이나 에러 타입에서 "빈 상태(`nil`)가 있을 수 없다"는 불변식을 타입으로 보장할 때 유용합니다.

```odin
package main

import "core:fmt"

IdleState :: struct {}
MoveState :: struct { target_x, target_y: f32 }
AttackState :: struct { target_id: u64 }

// 반드시 세 상태 중 하나여야 하므로 nil을 허용하지 않습니다.
AIState :: union #no_nil {
    IdleState,
    MoveState,
    AttackState,
}

update_ai :: proc(state: AIState) {
    switch s in state {
    case IdleState:
        fmt.println("주변을 경계하는 중...")
    case MoveState:
        fmt.printf("(%.0f, %.0f)로 이동 중...\n", s.target_x, s.target_y)
    case AttackState:
        fmt.printf("대상 #%d 공격 중!\n", s.target_id)
    }
}

main :: proc() {
    s: AIState // 첫 번째 변형인 IdleState{}로 초기화됨
    update_ai(s)

    s = MoveState{target_x = 12, target_y = 34}
    update_ai(s)

    s = AttackState{target_id = 99}
    update_ai(s)
}
```

실행 결과:

```text
주변을 경계하는 중...
(12, 34)로 이동 중...
대상 #99 공격 중!
```

### Odin의 `Maybe(T)` 타입

`core`에 기본 내장된 `Maybe(T)`는 사실 매우 단순한 `union`입니다.

```odin
Maybe :: union($T: typeid) { T }
```

값이 있을 수도 있고 없을 수도 있는(`nil`) 상황을 표현할 때 `int` 대신 `Maybe(int)`를 사용하면, 호출자가 반드시 `if v, ok := opt.?; ok` 또는 `switch`로 존재 여부를 확인하게 만들 수 있습니다.

```odin
package main

import "core:fmt"

find_positive :: proc(nums: []int) -> Maybe(int) {
    for n in nums {
        if n > 0 {
            return n
        }
    }
    return nil
}

main :: proc() {
    res := find_positive([]int{-3, -1, 7, 2})
    if val, ok := res.?; ok {
        fmt.println("찾은 양수:", val)
    } else {
        fmt.println("양수가 없습니다.")
    }
}
```

실행 결과:

```text
찾은 양수: 7
```

`.?` 문법은 `Maybe(T)`에서 값과 성공 여부(`ok`)를 간결하게 꺼낼 때 쓰며, `res.(int)` 타입 단언의 축약형입니다.

---

## 10.4 실전 예제: UI 이벤트 모델링

`enum`, `bit_set`, `union` 세 가지를 조합하면 UI나 게임 입력 이벤트를 매우 표현력 있고 안전하게 모델링할 수 있습니다.

```odin
package main

import "core:fmt"

Modifier :: enum { Shift, Ctrl, Alt }
Modifiers :: bit_set[Modifier; u8]

KeyEvent :: struct {
    code: rune,
    mods: Modifiers,
}

MouseMoveEvent :: struct {
    x, y: f32,
}

QuitEvent :: struct {}

Event :: union {
    KeyEvent,
    MouseMoveEvent,
    QuitEvent,
}

handle_event :: proc(ev: Event) {
    switch e in ev {
    case KeyEvent:
        if .Ctrl in e.mods && e.code == 's' {
            fmt.println("[명령] 저장 실행 (Ctrl+S)")
        } else {
            fmt.printf("[키] %r (mods=%v)\n", e.code, e.mods)
        }
    case MouseMoveEvent:
        fmt.printf("[마우스] 이동 (%.0f, %.0f)\n", e.x, e.y)
    case QuitEvent:
        fmt.println("[종료] 프로그램을 종료합니다.")
    case nil:
        // 무시
    }
}

main :: proc() {
    events := []Event{
        MouseMoveEvent{120, 80},
        KeyEvent{code = 's', mods = {.Ctrl}},
        KeyEvent{code = 'A', mods = {.Shift}},
        QuitEvent{},
    }

    for ev in events {
        handle_event(ev)
    }
}
```

실행 결과:

```text
[마우스] 이동 (120, 80)
[명령] 저장 실행 (Ctrl+S)
[키] 'A' (mods=Modifiers{.Shift})
[종료] 프로그램을 종료합니다.
```

클래스 상속이나 가상 함수 테이블(vtable), 힙 할당(`new`)이 전혀 필요 없습니다. 모든 이벤트가 값 타입으로 연속된 슬라이스에 저장되어 캐시 친화적이고, 새로운 이벤트 타입을 추가할 때 `switch`에서 누락된 분기를 컴파일러가 즉시 잡아 줍니다.

---

## 10.5 흔한 실수

1. **같은 타입을 `union`에 두 번 넣기**: Odin의 `union`은 **타입**을 태그로 사용합니다. `union { int, int }`처럼 같은 타입이 중복되면 컴파일 오류가 납니다. 의미가 다른 두 개의 `int`라면 각각 별도의 구조체로 감싸거나, 11장에서 배울 `distinct` 타입을 사용하세요.
2. **타입 스위치에서 `case` 누락**: `#partial` 없이 작성한 `switch v in u`는 모든 변형 타입(그리고 `#no_nil`이 아니라면 `nil`)을 다뤄야 합니다. 일부만 확인하고 싶다면 `if val, ok := u.(TargetType); ok` 형태가 더 간결합니다.
3. **고정 크기를 잊고 큰 구조체를 `union`에 넣기**: `union`의 크기는 항상 **가장 큰 변형**의 크기를 기준으로 결정됩니다. 4바이트 `i32`와 1KB 버퍼를 한 `union`에 넣으면 모든 원소가 1KB 이상을 차지합니다. 큰 변형은 포인터(`^LargeData`)나 별도 배열 인덱스로 저장하는 것이 좋습니다.

---

## 요약

- `enum`은 이름 있는 정수 상수 집합이며, 암묵적 선택자(`.North`), 완전성 검사 `switch`, 열거 배열(`[Direction]Vec2`)과 함께 강력한 타입 안전성을 제공합니다.
- `bit_set`은 `enum`이나 범위를 기반으로 하는 언어 내장 비트마스크 집합으로, `|`, `&`, `-`, `~`, `in`, `not_in`, `card()` 연산자를 통해 가독성과 성능을 동시에 챙깁니다.
- `union`은 태그 공용체(합 타입)로, 타입 스위치(`switch v in u`)와 타입 단언(`u.(T)`)을 통해 안전하게 내부 값을 꺼낼 수 있습니다.
- `#no_nil`, `#shared_nil`, `#maybe` 디렉티브로 `nil` 동작을 제어하며, `Maybe(T)`로 선택적 값을 명확하게 표현합니다.
- `enum` + `bit_set` + `union` 조합은 상속과 힙 할당 없이 이벤트, AST 노드, 상태 머신 등을 표현하는 Odin의 대표적 관용구입니다.

---

## 연습문제

1. **열거 배열 매핑**: `Weekday :: enum { Mon, Tue, Wed, Thu, Fri, Sat, Sun }`을 정의하고, `[Weekday]bool` 열거 배열로 주말 여부를, `[Weekday]string`으로 한국어 요일 이름을 매핑하여 출력해 보세요.
2. **파일 열기 옵션 `bit_set`**: `OpenFlag :: enum { Read, Write, Create, Truncate, Append }`와 `OpenFlags :: bit_set[OpenFlag; u8]`를 정의하고, 플래그 조합의 유효성(예: `.Read`와 `.Write`가 모두 없는지, `.Append`와 `.Truncate`가 동시에 켜졌는지)을 검사하는 `validate_flags(f: OpenFlags) -> bool`을 작성하세요.
3. **간단한 도형 넓이 계산기**: `Circle{radius: f64}`, `Rectangle{w, h: f64}`, `Triangle{base, height: f64}`를 묶는 `Shape :: union #no_nil`을 정의하고, 넓이를 계산하는 `area(s: Shape) -> f64` 프로시저를 작성하세요.
4. **크기 비교 실험**: `union { u8, u64 }`, `union #no_nil { u8, u64 }`, `union #shared_nil { ^u8, ^u64 }`의 `size_of`와 `align_of`를 출력하고, 왜 그런 크기가 나오는지 메모해 보세요.
5. **파싱 결과 `Maybe` 활용**: 문자열을 받아 양의 정수라면 그 값을, 그렇지 않으면 `nil`을 반환하는 `parse_positive(s: string) -> Maybe(int)`를 작성해 보세요(`core:strconv`의 `parse_int` 참고).

---

📖 [◀ 이전: 9장. 구조체(struct), using과 임베딩](ch09-구조체using과임베딩.md) | [목차](00-목차.md) | [다음: 11장. 제네릭(parapoly)과 distinct 타입 ▶](ch11-제네릭과distinct타입.md)
