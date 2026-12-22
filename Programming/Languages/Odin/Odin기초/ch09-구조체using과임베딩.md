# 9장. 구조체(struct), using과 임베딩

📖 [◀ 이전: 8장. 포인터, 값 복사와 명시적 메모리](ch08-포인터값복사와메모리.md) | [목차](00-목차.md) | [다음: 10장. enum, bit_set과 union(태그 공용체) ▶](ch10-enum-bit_set과union.md)

---

8장에서 포인터와 값 복사, 명시적 메모리 관리를 살펴보았습니다. 이제 여러 종류의 데이터를 하나의 의미 있는 단위로 묶어 다루는 **구조체(`struct`)**를 배울 차례입니다. Odin은 클래스나 상속 계층이 없는 대신, 간결한 구조체와 **임베딩(`using`)** 을 통해 데이터를 조합(composition)합니다. 이 방식은 코드 구조를 단순하게 유지할 뿐만 아니라 메모리 레이아웃을 프로그래머가 명확히 예측할 수 있게 해 주어 데이터 지향 설계(DOD)의 탄탄한 토대가 됩니다.

이 장에서는 구조체 정의와 초기화, 제로 초기화 원칙, 메모리 정렬과 태그(`#packed`, `#align`, `#raw_union`), 그리고 Odin의 핵심 조합 문법인 `using`의 동작과 주의점을 깊이 있게 다룹니다.

---

## 9.1 구조체 정의와 초기화

Odin에서 구조체는 `이름 :: struct { ... }` 형태로 선언합니다. 컴파일 타임 상수(`::`)로 타입을 정의한다는 점이 변수 선언(`:=`)과 일관됩니다.

```odin
package main

import "core:fmt"

Vec2 :: struct {
    x: f32,
    y: f32,
}

Player :: struct {
    name:   string,
    pos:    Vec2,
    hp:     i32,
    active: bool,
}

main :: proc() {
    // 1. 제로 초기화: 모든 필드가 0, false, "", nil 등으로 초기화됩니다.
    p0: Player
    fmt.println("p0:", p0)

    // 2. 지정 필드 리터럴(권장)
    p1 := Player{
        name   = "Aria",
        pos    = Vec2{x = 10, y = 20},
        hp     = 100,
        active = true,
    }
    fmt.println("p1:", p1)

    // 3. 위치 기반 리터럴(필드 순서에 의존)
    p2 := Player{"Bram", {3, 4}, 80, false}
    fmt.println("p2:", p2)

    // 4. 일부 필드만 지정: 나머지는 제로값
    p3 := Player{name = "Cora", hp = 50}
    fmt.println("p3:", p3)
}
```

실행 결과는 다음과 같습니다.

```text
p0: Player{name = "", pos = Vec2{x = 0, y = 0}, hp = 0, active = false}
p1: Player{name = "Aria", pos = Vec2{x = 10, y = 20}, hp = 100, active = true}
p2: Player{name = "Bram", pos = Vec2{x = 3, y = 4}, hp = 80, active = false}
p3: Player{name = "Cora", pos = Vec2{x = 0, y = 0}, hp = 50, active = false}
```

### 제로 초기화(Zero Is Initialization) 철학

Odin은 별도의 생성자(constructor) 문법이 없습니다. 대신 **"0으로 채워진 상태가 곧 유효한 기본 상태(Zero Is Initialization)"**가 되도록 구조체를 설계하는 것이 관용적입니다. 위 예제에서 `p0: Player`처럼 선언만 해도 쓰레기 값이 들어가지 않고 모든 필드가 안전한 기본값(`0`, `false`, `""`, `nil`)으로 채워집니다.

또한 중첩 구조체 리터럴에서는 `pos = {x = 10, y = 20}`처럼 이미 타입이 문맥상 명확한 경우 타입 이름을 생략할 수 있습니다. 프로시저 인자나 반환값에서도 타입을 추론할 수 있다면 `Vec2{1, 2}` 대신 `{1, 2}`로 간결하게 작성할 수 있습니다.

### 같은 타입 필드 묶기

```odin
Color :: struct {
    r, g, b, a: u8,
}

Rect :: struct {
    x, y, w, h: f32,
}
```

같은 타입의 필드가 연속으로 올 때는 쉼표로 묶어 선언할 수 있습니다.

### 구조체는 값 타입

Odin의 구조체는 **값 타입(value type)**입니다. 대입(`b := a`)이나 프로시저 인자 전달 시 기본적으로 복사 semantics를 따릅니다. 단, 프로시저 매개변수는 Odin 컴파일러가 읽기 전용 참조로 최적화할 수 있는 불변(immutable) 매개변수이기 때문에, 큰 구조체를 값으로 넘겨도 C처럼 무조건 스택에 통째로 복사되지는 않습니다. 반면 **필드를 수정해야 하는 프로시저**에는 반드시 포인터(`^Player`)를 넘겨야 합니다.

```odin
package main

import "core:fmt"

Counter :: struct {
    value: int,
}

// 값(불변)으로 받으면 c.value를 수정할 수 없습니다.
print_counter :: proc(c: Counter) {
    fmt.println("현재 값:", c.value)
}

// 포인터로 받아야 원본을 수정할 수 있습니다.
increment :: proc(c: ^Counter, delta := 1) {
    // Odin은 구조체 포인터에 대해 자동 역참조(.)를 지원합니다.
    c.value += delta
}

main :: proc() {
    c := Counter{value = 10}
    increment(&c, 5)
    print_counter(c)
}
```

실행 결과:

```text
현재 값: 15
```

Odin에는 C의 `->` 연산자가 없습니다. `c`가 `Counter`이든 `^Counter`이든 항상 점(`.`) 연산자로 필드에 접근합니다.

---

## 9.2 익명 구조체와 구조체 비교

한 번만 사용하는 임시 데이터 묶음이 필요할 때는 타입 이름 없이 익명 구조체를 정의할 수 있습니다.

```odin
package main

import "core:fmt"

main :: proc() {
    pair := struct {
        id:    int,
        label: string,
    }{
        id    = 7,
        label = "checkpoint",
    }

    fmt.println(pair.id, pair.label)
}
```

구조체의 모든 필드가 비교 가능(`==`, `!=`)한 타입이라면 구조체 전체도 `==`와 `!=`로 직접 비교할 수 있습니다. `f32`, `int`, `string`, `bool`, 고정 배열, 포인터 등으로 구성된 구조체는 별도의 비교 함수를 작성하지 않아도 값 비교가 됩니다. 다만 **슬라이스, 동적 배열, 맵**을 포함한 구조체는 `==`로 비교할 수 없으므로 직접 비교 프로시저를 작성해야 합니다.

> **참고**: `struct` 안에 포인터가 있다면 `==`는 포인터가 가리키는 내용(값)이 아니라 **주소**가 같은지 비교합니다. 문자열(`string`)은 예외적으로 내용을 비교합니다.

---

## 9.3 메모리 레이아웃, 패딩과 구조체 디렉티브

시스템 프로그래밍과 데이터 지향 설계에서는 구조체가 메모리에서 정확히 몇 바이트를 차지하고 각 필드가 어느 오프셋에 놓이는지가 중요합니다. Odin은 `size_of`, `align_of`, `offset_of` 내장 프로시저를 제공합니다.

```odin
package main

import "core:fmt"

BadLayout :: struct {
    a: u8,   // 1바이트 + 패딩 7바이트
    b: u64,  // 8바이트
    c: u8,   // 1바이트 + 패딩 7바이트
}

GoodLayout :: struct {
    b: u64,  // 8바이트
    a: u8,   // 1바이트
    c: u8,   // 1바이트 + 패딩 6바이트
}

main :: proc() {
    fmt.printf("BadLayout : size=%d, align=%d, offset(b)=%d\n",
        size_of(BadLayout), align_of(BadLayout), offset_of(BadLayout, b))
    fmt.printf("GoodLayout: size=%d, align=%d, offset(b)=%d\n",
        size_of(GoodLayout), align_of(GoodLayout), offset_of(GoodLayout, b))
}
```

실행 결과:

```text
BadLayout : size=24, align=8, offset(b)=8
GoodLayout: size=16, align=8, offset(b)=0
```

같은 필드 세 개를 담고 있지만, 필드 순서만 **큰 정렬 단위에서 작은 정렬 단위 순**으로 배치해도 구조체 크기가 24바이트에서 16바이트로 33% 줄어듭니다. 배열에 수백만 개의 원소를 담을 때는 이 차이가 캐시 적중률과 메모리 사용량에 큰 영향을 줍니다.

### 구조체 레이아웃 디렉티브

Odin은 필요에 따라 기본 C 호환 정렬 규칙을 바꿀 수 있는 구조체 디렉티브를 제공합니다.

| 디렉티브 | 의미 | 주요 용도 |
|---|---|---|
| `struct #packed` | 필드 사이 패딩을 제거합니다(정렬 1바이트). | 네트워크 패킷, 바이너리 파일 헤더 |
| `struct #align(N)` | 구조체 전체의 최소 정렬을 `N`(2의 거듭제곱) 바이트로 지정합니다. | SIMD 정렬, GPU 유니폼 버퍼, 캐시 라인 분리 |
| `struct #raw_union` | 모든 필드가 오프셋 0을 공유하는 C 스타일 공용체입니다. | 저수준 비트 재해석, C ABI 호환 |
| `struct #no_copy` | 실수로 값 복사되는 것을 컴파일러가 경고/차단합니다. | 소유권이 있는 리소스 핸들 보호 |

```odin
package main

import "core:fmt"

PacketHeader :: struct #packed {
    magic:   u16,
    version: u8,
    length:  u32,
}

CacheAligned :: struct #align(64) {
    counter: i64,
}

// 벡터 성분을 배열로도, 이름으로 접근할 때도 쓰는 #raw_union
Float4 :: struct #raw_union {
    xyzw: [4]f32,
    using _: struct {
        x, y, z, w: f32,
    },
}

main :: proc() {
    fmt.printf("PacketHeader: size=%d, align=%d\n", size_of(PacketHeader), align_of(PacketHeader))
    fmt.printf("CacheAligned: size=%d, align=%d\n", size_of(CacheAligned), align_of(CacheAligned))

    v := Float4{x = 1, y = 2, z = 3, w = 4}
    fmt.println("xyzw:", v.xyzw)
    fmt.println("v.z :", v.z)
}
```

실행 결과:

```text
PacketHeader: size=7, align=1
CacheAligned: size=64, align=64
xyzw: [1, 2, 3, 4]
v.z : 3
```

> **참고**: `#packed` 구조체의 필드 주소를 취해 일반 포인터로 전달하면 정렬되지 않은(unaligned) 메모리 접근이 발생할 수 있습니다. 네트워크나 파일 파싱 경계에서만 `#packed`를 쓰고, 내부 연산용 구조체는 기본 정렬을 유지하는 것이 안전합니다. 또한 안전한 태그 공용체가 필요하다면 10장에서 배울 `union`을 사용하세요.

---

## 9.4 구조체 임베딩(`using`)과 조합(Composition)

객체지향 언어에서는 `class Player : Entity`처럼 상속을 사용해 공통 필드를 물려받습니다. Odin에는 상속이 없지만, 구조체 필드 앞에 `using`을 붙이는 **서브타입 다형성(subtype polymorphism) / 임베딩**으로 더 단순하고 유연한 조합을 제공합니다.

```odin
package main

import "core:fmt"

Vec2 :: struct {
    x, y: f32,
}

Entity :: struct {
    id:  u64,
    pos: Vec2,
    hp:  i32,
}

Player :: struct {
    using entity: Entity, // Entity의 필드들을 Player에 승격(임베딩)
    name:         string,
}

// Entity를 받는 프로시저에 ^Player를 바로 전달할 수 있습니다!
damage :: proc(e: ^Entity, amount: i32) {
    e.hp -= amount
    if e.hp < 0 {
        e.hp = 0
    }
}

main :: proc() {
    p := Player{
        id   = 1,
        pos  = {10, 20},
        hp   = 100,
        name = "Aria",
    }

    // p.entity.pos 대신 p.pos로 직접 접근할 수 있습니다.
    p.pos.x += 5
    fmt.printf("%s 위치: (%.1f, %.1f), HP: %d\n", p.name, p.pos.x, p.pos.y, p.hp)

    // ^Player는 첫 번째 임베딩 필드인 ^Entity로 암묵 변환됩니다.
    damage(&p, 35)
    fmt.printf("피격 후 HP: %d\n", p.hp)
}
```

실행 결과:

```text
Aria 위치: (15.0, 20.0), HP: 100
피격 후 HP: 65
```

`Player` 안에 `using entity: Entity`를 선언하면 두 가지 일이 일어납니다.

1. **필드 승격(field promotion)**: `p.entity.id`뿐 아니라 `p.id`, `p.pos`, `p.hp`처럼 바깥 구조체의 필드인 것처럼 직접 접근하고 리터럴로 초기화할 수 있습니다.
2. **서브타입 포인터 변환**: `^Player`가 `^Entity`를 기대하는 프로시저 인자 자리에 자동으로 전달됩니다. 이는 메모리상에서 `Entity`가 `Player` 안에 그대로 포함되어 있고 컴파일러가 정확한 오프셋(`offset_of`)을 알고 있기 때문입니다.

이름 없이 `using _: Entity`로도 선언할 수 있습니다. 다만 필드에 이름(`entity`)을 붙여 두면 필요할 때 `p.entity`로 명시적으로 꺼내 쓰기 편리합니다.

### 다중 임베딩과 이름 충돌

한 구조체 안에 여러 구조체를 `using`으로 임베딩할 수도 있습니다. 이때 서로 다른 임베딩 구조체에 같은 이름의 필드가 있다면 모호함(ambiguity) 컴파일 오류가 발생합니다.

```odin
Transform :: struct {
    x, y: f32,
}

Physics :: struct {
    vx, vy: f32,
}

Bullet :: struct {
    using transform: Transform,
    using physics:   Physics,
    lifetime:        f32,
}
```

`using`은 포인터 필드(`using entity: ^Entity`)에도 사용할 수 있습니다. 다만 이 경우 `entity`가 `nil`일 때 승격된 필드에 접근하면 널 포인터 역참조가 일어나므로 주의해야 합니다.

### 문맥상 `using`의 다양한 쓰임과 주의점

Odin에서 `using`은 구조체 필드 외에도 프로시저 매개변수나 블록 내부에서 이름을 현재 스코프로 끌어올 때 쓸 수 있습니다.

```odin
update_pos :: proc(using v: ^Vec2, dx, dy: f32) {
    x += dx // v.x와 동일
    y += dy // v.y와 동일
}
```

하지만 **현대 Odin 커뮤니티에서는 `using`의 남용을 지양**합니다. 특히 다음 사항을 기억해 두세요.

- 프로시저 본문이나 패키지 스코프에서 `using`을 남발하면 `x`가 지역 변수인지, 매개변수인지, 임베딩된 필드인지 코드만 보고 알기 어려워집니다.
- 실무에서는 구조체의 **명확한 has-a 관계(임베딩)**나, 짧은 수학 유틸리티 함수처럼 문맥이 한눈에 보이는 곳에만 제한적으로 사용하는 것이 좋습니다.
- 단순한 데이터 그룹화라면 `using` 없이 `p.transform.pos.x`처럼 경로를 드러내는 편이 오히려 가독성과 유지보수성이 높습니다.

> **참고**: 최근 Odin 버전에서는 `using`을 스코프 문장(`using obj`)이나 매개변수에 쓰는 스타일이 점점 줄어드는 추세이며, 컴파일러 플래그(`-vet-using-stmt`, `-vet-using-param`)로 이를 검사할 수도 있습니다. 반대로 구조체 필드의 `using`은 Odin의 고유한 조합 도구로 여전히 널리 쓰입니다.

---

## 9.5 필드 태그(Tag)와 리플렉션 기초

구조체 필드 뒤에는 백틱(`` `...` ``)으로 감싼 **태그 문자열**을 붙일 수 있습니다. 태그는 런타임 동작에는 직접 영향을 주지 않지만, `core:encoding/json` 같은 직렬화 라이브러리가 필드 이름을 매핑할 때 활용됩니다.

```odin
package main

import "core:fmt"
import "core:encoding/json"

User :: struct {
    id:        int    `json:"user_id"`,
    name:      string `json:"user_name"`,
    secret:    string `json:"-"`, // 직렬화에서 제외
}

main :: proc() {
    u := User{id = 42, name = "Minho", secret = "top-secret"}
    data, err := json.marshal(u)
    if err != nil {
        fmt.eprintln("직렬화 실패:", err)
        return
    }
    defer delete(data)

    fmt.println(string(data))
}
```

실행 결과:

```text
{"user_id":42,"user_name":"Minho"}
```

`core:encoding/json`은 컴파일 시점에 생성되는 타입 정보(`type_info_of(User)`)와 필드 태그를 읽어 구조체를 JSON으로 변환합니다. 별도의 코드 생성기나 매크로 없이도 깔끔한 직렬화가 가능합니다.

---

## 9.6 흔한 실수와 관용적 패턴

구조체를 다룰 때 초보자가 자주 겪는 함정을 정리합니다.

1. **기본값에 0이 아닌 값이 필요하다고 착각하는 경우**: 예를 들어 `scale`이 `0`이면 안 되는 경우, 구조체를 만든 직후 수동 초기화 함수를 제공하거나(`make_transform`), `0`을 기본값(`1.0`)으로 해석하는 방식으로 **Zero Is Initialization**을 유지하면 편리합니다.
2. **메서드를 찾으려는 습관**: Odin의 구조체에는 메서드가 없습니다. `player.damage(10)` 대신 `damage(&player, 10)`처럼 데이터(구조체)와 동작(프로시저)을 분리합니다. 이 덕분에 새로운 기능을 추가할 때 기존 구조체 정의를 건드리지 않아도 되며, 여러 구조체에 걸친 연산도 자연스럽게 작성할 수 있습니다.
3. **정렬되지 않은 필드 배치**: `bool`, `u8`, `f64`를 무작위로 섞으면 구조체 크기가 불필요하게 커집니다. 자주 배열로 묶어 순회할 구조체라면 필드 순서를 한 번씩 점검해 보세요.

---

## 요약

- Odin 구조체는 `Name :: struct { ... }`로 선언하며, 별도의 생성자 없이 **제로 초기화(Zero Is Initialization)**를 기본 원칙으로 삼습니다.
- 지정 필드 리터럴(`Player{name = "Aria"}`)을 사용하면 가독성이 높고 필드 순서 변경에 안전합니다.
- 구조체 포인터에서도 점(`.`) 연산자로 자동 역참조하여 필드에 접근합니다(`->` 없음).
- `size_of`, `align_of`, `offset_of`로 메모리 레이아웃을 정확히 확인할 수 있으며, 큰 정렬 단위부터 배치하면 패딩을 줄일 수 있습니다.
- `#packed`, `#align(N)`, `#raw_union`, `#no_copy` 디렉티브로 특수한 메모리 레이아웃 요구사항을 충족할 수 있습니다.
- 상속 대신 구조체 필드에 `using`을 붙여 **임베딩과 서브타입 변환**을 구현할 수 있으나, 스코프/매개변수 `using`은 가독성을 위해 절제해서 사용합니다.
- 백틱 필드 태그(`` `json:"..."` ``)는 JSON 직렬화 등 리플렉션 기반 라이브러리와 자연스럽게 연동됩니다.

---

## 연습문제

1. **패딩 비교**: `u8`, `u32`, `bool`, `f64`, `u16` 다섯 개의 필드를 가진 구조체를 두 가지 순서(비효율적 순서, 효율적 순서)로 작성하고, `size_of`, `align_of`, 각 필드의 `offset_of`를 출력해 차이를 확인하세요.
2. **직사각형 유틸리티**: `Vec2`와 `Rect`(위치 `pos: Vec2`, 크기 `size: Vec2`) 구조체를 정의하고, 점 `Vec2`가 `Rect` 안에 있는지 검사하는 `contains(r: Rect, p: Vec2) -> bool`과 두 `Rect`의 겹침 여부를 반환하는 `intersects(a, b: Rect) -> bool`을 작성하세요.
3. **임베딩으로 게임 오브젝트 구성**: `Transform`(`pos: Vec2`, `scale: f32`)을 `using`으로 임베딩하는 `Sprite`와 `Collider` 구조체를 만들고, `move_transform(t: ^Transform, delta: Vec2)` 프로시저에 `^Sprite`와 `^Collider`를 각각 전달해 보세요.
4. **#raw_union 연습**: `u32` 색상 값(`rgba: u32`)과 `u8` 4개 성분(`r, g, b, a`)을 공유하는 `Color32 :: struct #raw_union`을 정의하고, `0xFF_80_40_20`을 대입한 뒤 각 바이트 값이 어떻게 출력되는지 리틀 엔디안 환경에서 확인하세요.
5. **JSON 직렬화**: `Book` 구조체(`title`, `author`, `pages`, `internal_note`)에 JSON 태그를 붙여 `internal_note`는 제외하고 `pages`는 `"page_count"`로 직렬화·역직렬화해 보세요.

---

📖 [◀ 이전: 8장. 포인터, 값 복사와 명시적 메모리](ch08-포인터값복사와메모리.md) | [목차](00-목차.md) | [다음: 10장. enum, bit_set과 union(태그 공용체) ▶](ch10-enum-bit_set과union.md)
