# 11장. 제네릭(parapoly)과 distinct 타입

📖 [◀ 이전: 10장. enum, bit_set과 union(태그 공용체)](ch10-enum-bit_set과union.md) | [목차](00-목차.md) | [다음: 12장. SOA(#soa)와 데이터 지향 설계 ▶](ch12-SOA와데이터지향설계.md)

---

지금까지 배운 구조체와 프로시저는 모두 구체적인 타입(`i32`, `f32`, `Player` 등)을 다루었습니다. 그런데 슬라이스에서 값을 찾는 함수, 두 값을 바꾸는 함수, 고정 크기 링 버퍼 같은 자료구조는 타입이 달라져도 로직이 완전히 같습니다. 반대로 `user_id`와 `order_id`처럼 내부 표현은 똑같이 `u64`이지만 서로 절대 섞이면 안 되는 값들도 있습니다.

Odin은 이 두 가지 상반된 요구를 각각 **매개변수 다형성(Parametric Polymorphism, 줄여서 parapoly)**과 **`distinct` 타입**으로 해결합니다. 둘 다 **런타임 비용이 0**이며, 문법이 매우 간결하고 직관적입니다.

---

## 11.1 매개변수 다형성(parapoly) 기초

Odin의 제네릭 프로시저는 타입이나 컴파일 타임 상수 이름 앞에 **`$`** 기호를 붙여 선언합니다. C++의 `template<typename T>`나 Rust의 `<T>`에 비해 훨씬 가볍고 읽기 쉽습니다.

```odin
package main

import "core:fmt"

// $T는 컴파일 타임에 인자 타입으로부터 추론됩니다.
swap :: proc(a, b: ^$T) {
    tmp := a^
    a^ = b^
    b^ = tmp
}

// 슬라이스 원소 타입과 반환 타입을 연결
first :: proc(items: []$T) -> (val: T, ok: bool) {
    if len(items) == 0 {
        return
    }
    return items[0], true
}

// 고정 배열의 길이($N)와 원소 타입($T)을 동시에 추론
sum_array :: proc(arr: [$N]$T) -> T {
    total: T
    for v in arr {
        total += v
    }
    return total
}

main :: proc() {
    x, y := 10, 20
    swap(&x, &y)
    fmt.println("swap int:", x, y)

    s1, s2 := "hello", "world"
    swap(&s1, &s2)
    fmt.println("swap string:", s1, s2)

    if f, ok := first([]f64{3.14, 2.71}); ok {
        fmt.println("first f64:", f)
    }

    fmt.println("sum_array:", sum_array([4]int{1, 2, 3, 4}))
}
```

실행 결과:

```text
swap int: 20 10
swap string: world hello
first f64: 3.14
sum_array: 10
```

### 명시적 타입 매개변수(`$T: typeid`)

함수의 인자만으로 타입을 추론할 수 없는 경우(예: 반환 타입이나 내부 생성 타입만 제네릭인 경우)에는 `$T: typeid`를 직접 매개변수로 받습니다.

```odin
package main

import "core:fmt"

make_slice_filled :: proc($T: typeid, n: int, value: T) -> []T {
    res := make([]T, n)
    for i in 0..<n {
        res[i] = value
    }
    return res
}

main :: proc() {
    nums := make_slice_filled(f32, 4, 1.5)
    defer delete(nums)

    fmt.println(nums)
}
```

실행 결과:

```text
[1.5, 1.5, 1.5, 1.5]
```

Odin에서는 `int`, `f32`, `Player` 같은 **타입 자체가 컴파일 타임 값(`typeid`)**으로 다뤄집니다. 그래서 별도의 꺾쇠괄호(`<f32>`) 없이 일반 함수 인자 자리에 `f32`를 그대로 넘기면 됩니다.

---

## 11.2 `where` 절과 타입 제약

제네릭 프로시저를 작성할 때 아무 타입이나 들어오면 컴파일 오류가 함수 본문 깊은 곳에서 발생해 읽기 어려워질 수 있습니다. **`where` 절**과 `base:intrinsics` 패키지를 사용하면 허용할 타입의 조건을 프로시저 선언부에 명확히 적을 수 있습니다.

```odin
package main

import "core:fmt"
import "base:intrinsics"

// 수치 타입(정수, 실수)만 허용
clamp_val :: proc(v, lo, hi: $T) -> T
    where intrinsics.type_is_numeric(T)
{
    if v < lo { return lo }
    if v > hi { return hi }
    return v
}

// 배열의 길이와 정수 타입 제약 조합
is_power_of_two :: proc(n: $T) -> bool
    where intrinsics.type_is_integer(T)
{
    return n > 0 && (n & (n - 1)) == 0
}

// 비교 가능한 타입(==)만 검색 가능
index_of :: proc(slice: []$T, target: T) -> int
    where intrinsics.type_is_comparable(T)
{
    for item, i in slice {
        if item == target {
            return i
        }
    }
    return -1
}

main :: proc() {
    fmt.println("clamp:", clamp_val(15, 0, 10))
    fmt.println("clamp f32:", clamp_val(f32(-0.5), 0, 1))
    fmt.println("8 is pow2:", is_power_of_two(8))
    fmt.println("index_of:", index_of([]string{"a", "b", "c"}, "b"))
}
```

실행 결과:

```text
clamp: 10
clamp f32: 0
8 is pow2: true
index_of: 1
```

자주 쓰이는 `base:intrinsics` 타입 제약 함수는 다음과 같습니다.

| 함수 | 의미 |
|---|---|
| `intrinsics.type_is_integer(T)` | 부호 있는/없는 정수 타입(및 기반이 정수인 `distinct` 타입) |
| `intrinsics.type_is_float(T)` | 부동소수점 타입(`f16`, `f32`, `f64`) |
| `intrinsics.type_is_numeric(T)` | 정수, 실수, 복소수 등 수치 타입 |
| `intrinsics.type_is_ordered(T)` | `<`, `<=`, `>`, `>=` 비교가 가능한 타입 |
| `intrinsics.type_is_comparable(T)` | `==`, `!=` 비교가 가능한 타입 |
| `intrinsics.type_is_pointer(T)` | 포인터 타입 |
| `intrinsics.type_is_enum(T)` | 열거형 타입 |

> **참고**: `where` 절은 컴파일 타임에 평가되므로 런타임 오버헤드가 전혀 없으며, `proc` 오버로딩과 함께 쓰면 타입별 최적화된 구현을 깔끔하게 분기할 수 있습니다.

---

## 11.3 제네릭 구조체와 제네릭 `union`

프로시저뿐 아니라 `struct`와 `union`에도 매개변수 다형성을 적용할 수 있습니다.

```odin
package main

import "core:fmt"

// 타입 매개변수($T)와 컴파일 타임 정수($N)를 함께 받는 고정 크기 스택
FixedStack :: struct($N: int, $T: typeid) where N > 0 {
    data: [N]T,
    len:  int,
}

stack_push :: proc(s: ^FixedStack($N, $T), value: T) -> bool {
    if s.len >= N {
        return false
    }
    s.data[s.len] = value
    s.len += 1
    return true
}

stack_pop :: proc(s: ^FixedStack($N, $T)) -> (value: T, ok: bool) {
    if s.len == 0 {
        return
    }
    s.len -= 1
    return s.data[s.len], true
}

// Rust의 Result<T, E>와 비슷한 제네릭 태그 공용체
Result :: union($T, $E: typeid) #no_nil {
    T,
    E,
}

main :: proc() {
    s: FixedStack(4, int)
    stack_push(&s, 10)
    stack_push(&s, 20)
    stack_push(&s, 30)

    for {
        v, ok := stack_pop(&s)
        if !ok { break }
        fmt.println("pop:", v)
    }

    r: Result(string, int) = "성공 데이터"
    switch v in r {
    case string: fmt.println("OK:", v)
    case int:    fmt.println("ERR 코드:", v)
    }
}
```

실행 결과:

```text
pop: 30
pop: 20
pop: 10
OK: 성공 데이터
```

`FixedStack(4, int)`처럼 선언하면 힙 할당 없이 스택 메모리에 정확히 `int` 4개 크기의 배열을 가진 타입 안전 스택이 만들어집니다.

---

## 11.4 `distinct` 타입: 같은 표현, 다른 의미

프로그램이 커지면 `int`나 `u64` 같은 기본 타입이 온갖 의미를 떠안게 됩니다.

```odin
// 위험한 코드: user_id와 product_id가 둘 다 u64라 순서를 바꿔 넘겨도 컴파일됩니다!
create_order :: proc(user_id: u64, product_id: u64, quantity: int) { ... }
```

Odin의 **`distinct`** 키워드는 기존 타입과 **메모리 표현은 100% 같지만 컴파일 타임에는 완전히 다른 새 타입**을 만들어 줍니다.

```odin
package main

import "core:fmt"

UserId    :: distinct u64
ProductId :: distinct u64

// 일반 별칭(alias): int와 완전히 같은 타입으로 취급됩니다.
MyInt :: int

// distinct 타입: 별도의 타입이므로 서로 암묵 변환되지 않습니다.
Meters  :: distinct f32
Seconds :: distinct f32

create_order :: proc(user: UserId, product: ProductId) {
    fmt.printf("주문 생성: user=%d, product=%d\n", user, product)
}

main :: proc() {
    uid := UserId(1001)
    pid := ProductId(5002)

    create_order(uid, pid)
    // create_order(pid, uid) // 컴파일 오류! ProductId와 UserId는 다른 타입입니다.

    // 같은 distinct 타입끼리는 기본 연산(+, -, == 등)을 그대로 쓸 수 있습니다.
    d1 := Meters(12.5)
    d2 := Meters(7.5)
    fmt.println("총 거리:", d1 + d2, "m")

    // 서로 다른 distinct 타입끼리의 연산은 명시적 변환이 필요합니다.
    t := Seconds(4.0)
    speed := f32(d1 + d2) / f32(t)
    fmt.printf("속도: %.2f m/s\n", speed)

    // 별칭은 기존 타입과 구분되지 않습니다.
    a: MyInt = 5
    b: int   = a
    fmt.println("alias b:", b)
}
```

실행 결과:

```text
주문 생성: user=1001, product=5002
총 거리: 20 m
속도: 5.00 m/s
alias b: 5
```

### 별칭(Alias) vs `distinct` 비교

| 구분 | 선언 | 같은 타입인가? | 런타임 비용 | 용도 |
|---|---|---|---|---|
| **타입 별칭** | `MyInt :: int` | 예 (완벽히 호환) | 0 | 긴 타입 이름 축약, 가독성 개선 |
| **`distinct` 타입** | `UserId :: distinct u64` | 아니요 (별도 타입) | 0 | ID, 단위(m/s/rad/deg), 핸들, 도메인 개념 분리 |

### `union`과 함께 쓰는 `distinct`

10장에서 `union`에는 같은 타입을 두 번 넣을 수 없다고 배웠습니다. 예를 들어 `f32` 하나를 "섭씨"로도, "화씨"로도 `union`에 담고 싶다면 `distinct`가 깔끔한 해법입니다.

```odin
package main

import "core:fmt"

Celsius    :: distinct f64
Fahrenheit :: distinct f64

Temperature :: union #no_nil {
    Celsius,
    Fahrenheit,
}

to_celsius :: proc(t: Temperature) -> Celsius {
    switch v in t {
    case Celsius:    return v
    case Fahrenheit: return Celsius((f64(v) - 32.0) * 5.0 / 9.0)
    }
    return 0
}

main :: proc() {
    t1: Temperature = Celsius(25.0)
    t2: Temperature = Fahrenheit(98.6)
    fmt.printf("t1: %.1f°C\n", to_celsius(t1))
    fmt.printf("t2: %.1f°C\n", to_celsius(t2))
}
```

실행 결과:

```text
t1: 25.0°C
t2: 37.0°C
```

### `core:encoding`과 `distinct` 문자열/슬라이스

`distinct`는 숫자뿐 아니라 `string`, 슬라이스, 배열, 구조체, 포인터 등 거의 모든 타입에 붙일 수 있습니다. 예를 들어 `SanitizedHTML :: distinct string`이나 `EntityHandle :: distinct u32`처럼 선언하면, 검증을 거친 문자열과 일반 문자열을 컴파일러 수준에서 확실히 구분할 수 있습니다.

---

## 11.5 Odin의 제네릭 철학: 꼭 필요할 때만

Odin은 제네릭을 강력하게 지원하지만, **과도한 추상화를 권장하지 않습니다.** 매개변수 다형성(parapoly)은 사용된 타입 조합마다 별도의 코드를 생성(단형화, monomorphization)하므로, 남발하면 컴파일 시간이 길어지고 실행 파일 크기가 커질 수 있습니다.

실무에서는 다음 기준을 떠올려 보세요.

- **좋은 사용처**: `core:slice` 같은 범용 알고리즘(`sort`, `filter`, `reverse`), 컨테이너 자료구조(`FixedStack`, `RingBuffer`), 수학 유틸리티(`clamp`, `lerp`, `min`, `max`).
- **피해야 할 사용처**: 실제로는 한두 타입에만 쓰이는 비즈니스 로직, 지나치게 깊은 `$T` 중첩 타입 추론.

대부분의 경우 구체적인 타입(`Entity`, `[]Particle`)으로 작성하는 것이 훨씬 읽기 쉽고 빠르며, 12장에서 다룰 `#soa` 같은 데이터 지향 도구와도 자연스럽게 어우러집니다.

---

## 요약

- Odin의 제네릭(매개변수 다형성, parapoly)은 타입이나 컴파일 타임 상수 앞에 **`$`**를 붙여 표현합니다(`swap :: proc(a, b: ^$T)`).
- 추론이 불가능한 타입 매개변수는 `$T: typeid`로 명시적으로 전달합니다.
- **`where` 절**과 `base:intrinsics`(`type_is_numeric`, `type_is_integer`, `type_is_comparable` 등)를 사용하면 컴파일 타임에 타입 조건을 안전하게 제한할 수 있습니다.
- `struct($N: int, $T: typeid)`나 `union($T, $E: typeid)`처럼 데이터 타입 자체도 제네릭으로 설계할 수 있습니다.
- **`distinct`** 타입은 메모리 레이아웃과 성능은 동일하지만 컴파일 타임에 서로 다른 타입으로 취급되어 ID 혼동, 단위 오류, `union` 내 타입 중복을 깔끔하게 방지합니다.

---

## 연습문제

1. **제네릭 `min`/`max`와 `lerp`**: 수치 타입 `$T`에 대해 동작하는 `min_val`, `max_val`과 부동소수점 타입에 대해 선형 보간을 수행하는 `lerp(a, b, t: $T) -> T`를 `where` 절과 함께 작성하세요.
2. **제네릭 `RingBuffer`**: `RingBuffer :: struct($N: int, $T: typeid)`를 정의하고 `push`, `pop`, `is_full`, `is_empty` 프로시저를 구현해 보세요.
3. **안전한 단위 타입**: `Degrees :: distinct f64`와 `Radians :: distinct f64`를 정의하고, 두 타입을 상호 변환하는 `to_radians(d: Degrees) -> Radians`, `to_degrees(r: Radians) -> Degrees` 프로시저를 작성하세요.
4. **`distinct` ID로 실수 방지**: `EntityId :: distinct u32`와 `TextureId :: distinct u32`를 사용하는 간단한 `Sprite` 구조체를 만들고, 잘못된 ID를 대입할 때 컴파일러가 어떤 오류 메시지를 출력하는지 확인해 보세요.
5. **제네릭 `contains`와 `distinct` 조합**: 슬라이스에 특정 값이 있는지 확인하는 `contains(items: []$T, target: T) -> bool`을 작성하고, `[]UserId`와 `[]string` 모두에서 동작하는지 테스트하세요.

---

📖 [◀ 이전: 10장. enum, bit_set과 union(태그 공용체)](ch10-enum-bit_set과union.md) | [목차](00-목차.md) | [다음: 12장. SOA(#soa)와 데이터 지향 설계 ▶](ch12-SOA와데이터지향설계.md)
