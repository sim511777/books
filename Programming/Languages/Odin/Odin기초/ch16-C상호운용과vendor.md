# 16장. C 상호운용(foreign)과 vendor 라이브러리

📖 [◀ 이전: 15장. 패키지 구조, 파일 입출력과 테스트](ch15-패키지파일입출력과테스트.md) | [목차](00-목차.md) | [다음: 17장. 그래픽스 맛보기: raylib(vendor:raylib) 연동 ▶](ch17-raylib연동.md)

---

시스템 프로그래밍과 게임 개발의 세계는 지난 수십 년간 C 언어 생태계 위에 쌓아 올려졌습니다. 운영체제 API, 그래픽스 드라이버, 오디오 엔진, 물리 라이브러리, 이미지 디코더까지 핵심 기반 라이브러리의 대부분이 C ABI(Application Binary Interface)를 기준으로 제공됩니다.

Odin은 "C의 현대적 대안"을 표방하는 만큼, C 라이브러리를 별도의 래퍼(wrapper) 생성기나 복잡한 빌드 스크립트 없이 직접 호출할 수 있는 강력한 `foreign` 기능을 언어 차원에서 지원합니다. 또한 자주 쓰이는 인기 C 라이브러리들을 미리 바인딩해 둔 `vendor:` 컬렉션을 공식 배포판에 포함하고 있습니다.

이번 장에서는 다음 내용을 살펴봅니다.

- `core:c` 패키지와 C 호환 타입 매핑
- `cstring`, 다중 포인터(`[^]T`), 슬라이스 간의 안전한 변환
- `foreign import`와 `foreign` 블록으로 C 함수 바인딩하기
- C 구조체 레이아웃 맞추기와 콜백 함수(`proc "c"`) 작성법
- `vendor:` 컬렉션의 구성과 활용 방법

---

## 16.1 왜 C 상호운용이 중요한가?

Odin에서 C 코드를 직접 호출할 수 있으면 크게 두 가지 이점을 얻습니다.

1. **검증된 생태계 재활용**: `zlib`, `SQLite`, `OpenGL`, `Vulkan`, `SDL2`, `raylib` 같은 성숙한 라이브러리를 Odin으로 다시 구현할 필요 없이 즉시 사용할 수 있습니다.
2. **점진적 전환(Incremental Adoption)**: 기존 C/C++ 코드베이스의 성능 병목이나 신규 모듈만 Odin으로 작성해 링크할 수 있습니다.

Odin은 C와 동일한 메모리 모델(수동 메모리 관리, 값 중심 구조체, 단순한 호출 규약)을 공유하기 때문에 C 함수를 호출할 때 추가적인 런타임 오버헤드가 거의 없습니다.

---

## 16.2 C 호환 타입: `core:c` 패키지

플랫폼마다 C 타입의 크기가 다를 수 있습니다. 예를 들어 `long`은 Linux 64비트(LP64)에서는 8바이트지만, Windows 64비트(LLP64)에서는 4바이트입니다. 또한 Odin의 기본 `int`는 64비트 환경에서 8바이트이지만 C의 `int`는 보통 4바이트(`i32`)입니다.

이런 차이를 안전하게 다루려면 항상 `core:c` 패키지가 제공하는 별칭 타입을 사용해야 합니다.

| C 타입 | Odin `core:c` 타입 | 비고 |
| --- | --- | --- |
| `char` | `c.char` | 플랫폼에 따라 부호 유무가 다를 수 있음 |
| `signed char` / `unsigned char` | `c.schar` / `c.uchar` | 보통 `i8` / `u8` |
| `short` / `unsigned short` | `c.short` / `c.ushort` | 보통 `i16` / `u16` |
| `int` / `unsigned int` | `c.int` / `c.uint` | 보통 `i32` / `u32` (Odin `int`와 다름!) |
| `long` / `unsigned long` | `c.long` / `c.ulong` | Windows(32비트) vs Linux(64비트) 차이 주의 |
| `long long` / `unsigned long long` | `c.longlong` / `c.ulonglong` | 보통 `i64` / `u64` |
| `size_t` / `ssize_t` | `c.size_t` / `c.ssize_t` | 포인터 크기에 대응 |
| `float` / `double` | `c.float` / `c.double` | `f32` / `f64` |
| `bool` (`_Bool`) | `c.bool` | C99 `stdbool.h` 호환 |
| `void*` | `rawptr` | 모든 포인터와 호환되는 범용 포인터 |
| `const char*` / `char*` | `cstring` | 널 종료(null-terminated) 문자열 |
| `T*` (단일 객체) | `^T` | 단일 값 포인터 |
| `T*` (배열) | `[^]T` | 포인터 산술·인덱싱 가능한 다중 포인터 |

> **참고**: `c.int`와 Odin의 `int`를 혼동해 64비트 값을 넘기면 스택이 깨지거나 잘못된 값이 전달됩니다. `foreign` 프로시저 시그니처를 선언할 때는 반드시 `c.int`, `c.double`, `c.size_t` 같은 `core:c` 타입을 명시하세요.

---

## 16.3 문자열과 포인터 변환 패턴

C API를 다룰 때 가장 자주 마주치는 작업이 Odin의 `string` / `[]T`와 C의 `cstring` / `[^]T`를 변환하는 일입니다.

### `string`과 `cstring`

Odin의 `string`은 내부적으로 `{ data: [^]u8, len: int }` 형태이며 끝에 널 문자(`\x00`)가 보장되지 않습니다. 반면 C 문자열인 `cstring`은 `\x00`으로 끝나는 바이트 시퀀스를 가리키는 단일 포인터입니다.

```odin
package main

import "core:fmt"
import "core:strings"

main :: proc() {
    // 1. 리터럴은 문맥상 cstring으로 바로 변환됩니다.
    //    (Odin 컴파일러가 문자열 리터럴 끝에 \0을 자동으로 붙입니다.)
    c_literal: cstring = "Hello, C World!"
    fmt.println("리터럴 길이:", len(c_literal))

    // 2. 런타임에 만들어진 string -> cstring (힙 할당 발생, 반드시 해제!)
    odin_str := fmt.tprintf("점수: %d", 42)
    c_str := strings.clone_to_cstring(odin_str)
    defer delete(c_str)
    fmt.println("변환된 cstring:", c_str)

    // 3. 임시 할당자를 쓰면 개별 delete 없이 프레임/스코프 끝에 일괄 해제 가능
    c_temp := strings.clone_to_cstring(odin_str, context.temp_allocator)
    defer free_all(context.temp_allocator)
    fmt.println("임시 cstring:", c_temp)

    // 4. cstring -> Odin string (복사 없음, c_str의 수명이 유지되는 동안만 안전!)
    back_to_odin := string(c_temp)
    fmt.println("다시 Odin string:", back_to_odin, "길이:", len(back_to_odin))

    // 만약 cstring 메모리가 곧 해제된다면 복사본을 만듭니다.
    owned_str := strings.clone_from_cstring(c_temp)
    defer delete(owned_str)
    fmt.println("독립 복사본:", owned_str)
}
```

### 슬라이스(`[]T`)와 다중 포인터(`[^]T`)

Odin의 단일 포인터 `^T`는 오직 하나의 값만 가리키며 인덱싱(`p[i]`)이나 포인터 연산이 불가능합니다. C처럼 배열의 첫 원소를 가리키는 포인터가 필요할 때는 **다중 포인터(`[^]T`)**를 사용합니다.

```odin
package main

import "core:fmt"

// C의 void print_ints(const int* data, int count)와 같은 시그니처 흉내
inspect_raw_array :: proc(ptr: [^]i32, count: int) {
    // 방법 1: 직접 인덱싱
    for i in 0..<count {
        fmt.printf("%d ", ptr[i])
    }
    fmt.println()

    // 방법 2: 길이 정보를 붙여 Odin 슬라이스로 복원 (가장 안전한 패턴!)
    view := ptr[:count]
    fmt.println("슬라이스 뷰:", view)
}

main :: proc() {
    nums := []i32{10, 20, 30, 40, 50}

    // 슬라이스의 내부 데이터 포인터 얻기: raw_data()
    inspect_raw_array(raw_data(nums), len(nums))
}
```

`raw_data(slice)`는 빈 슬라이스(`len == 0`)일 때 `nil`을 반환할 수 있습니다. C 함수가 비어 있지 않은 포인터를 요구한다면 사전에 `len(slice) > 0`을 확인하세요.

---

## 16.4 `foreign import`와 `foreign` 블록

C 함수를 호출하는 기본 단계는 두 가지입니다.

1. `foreign import`로 링크할 라이브러리를 선언합니다.
2. `foreign` 블록 안에 호출할 함수의 시그니처를 적습니다.

### 시스템 C 표준 라이브러리 호출하기

가장 간단한 예제로 C 표준 라이브러리의 `puts`와 `sqrt` 함수를 직접 호출해 보겠습니다.

```odin
package main

import "core:c"
import "core:fmt"

// OS별로 링크할 C 런타임 / 수학 라이브러리 이름을 지정합니다.
when ODIN_OS == .Windows {
    foreign import libc "system:libucrt.lib"
} else when ODIN_OS == .Linux {
    foreign import libc {
        "system:c",
        "system:m",
    }
} else when ODIN_OS == .Darwin {
    foreign import libc "system:System.framework"
}

@(default_calling_convention="c")
foreign libc {
    puts :: proc(s: cstring) -> c.int ---
    sqrt :: proc(x: c.double) -> c.double ---
    abs  :: proc(n: c.int) -> c.int ---
}

main :: proc() {
    puts("Odin에서 C의 puts()를 직접 호출했습니다!")

    value: c.double = 2.0
    fmt.printf("sqrt(%.1f) = %.6f\n", value, sqrt(value))
    fmt.printf("abs(-42) = %d\n", abs(-42))
}
```

코드의 핵심 요소를 하나씩 살펴봅시다.

- **`when ODIN_OS == ...`**: 컴파일 타임 조건문입니다. 해당 OS에 맞는 라이브러리 이름만 링크 대상으로 선택됩니다.
- **`@(default_calling_convention="c")`**: 블록 안의 모든 프로시저가 Odin 기본 규약(`"odin"`) 대신 C 호출 규약(`"c"`)을 쓰도록 지정합니다. `"c"` 규약에서는 암묵적 `context` 포인터를 전달하지 않습니다.
- **`---`**: 프로시저 본문 대신 `---`를 적으면 "구현은 외부(foreign) 라이브러리에 있다"는 뜻이 됩니다.

> **참고**: Windows에서 `ucrt`를 링크할 때 Visual Studio 빌드 도구(MSVC)나 Windows SDK가 설치되어 있어야 합니다. 보통 `odin`을 설치하고 기본 컴파일이 된다면 이미 준비된 상태입니다.

### 접두사 제거와 심볼 이름 매핑

C는 네임스페이스가 없기 때문에 `mylib_init`, `mylib_update`, `mylib_close`처럼 함수 이름마다 접두사(prefix)를 붙입니다. Odin에서는 `@(link_prefix="...")` 속성으로 깔끔하게 제거할 수 있습니다.

```odin
foreign import mylib "libmylib.a"

@(default_calling_convention="c", link_prefix="mylib_")
foreign mylib {
    // 실제 C 심볼 이름은 mylib_init, mylib_update, mylib_close
    init   :: proc(width, height: c.int) -> c.bool ---
    update :: proc(dt: c.float) ---
    close  :: proc() ---

    // 특정 함수만 다른 실제 심볼 이름으로 연결하고 싶을 때
    @(link_name="mylib_get_version_str")
    version :: proc() -> cstring ---
}
```

패키지 이름이 `mylib`라면 호출하는 쪽에서는 `mylib.init(800, 600)`, `mylib.update(dt)`, `mylib.close()`처럼 자연스러운 Odin 스타일로 쓸 수 있습니다. `vendor:raylib`도 정확히 이 패턴을 사용합니다.

---

## 16.5 직접 만든 C 코드를 Odin에서 호출하기

외부 정적 라이브러리(`.a` 또는 `.lib`)를 만들어 Odin 프로젝트와 링크하는 과정을 살펴보겠습니다.

먼저 간단한 C 소스 파일 `math_util.c`를 작성합니다.

```c
// math_util.c
#include <stdint.h>

typedef struct {
    float x;
    float y;
} Vec2C;

float vec2_dot(Vec2C a, Vec2C b) {
    return a.x * b.x + a.y * b.y;
}

int32_t sum_array(const int32_t* arr, int32_t count) {
    int32_t total = 0;
    for (int32_t i = 0; i < count; i++) {
        total += arr[i];
    }
    return total;
}
```

이 파일을 정적 라이브러리로 컴파일합니다.

- **Linux / macOS**:
  ```bash
  cc -c -O2 math_util.c -o math_util.o
  ar rcs libmath_util.a math_util.o
  ```
- **Windows (MSVC Developer Command Prompt)**:
  ```bat
  cl /c /O2 math_util.c
  lib math_util.obj /OUT:math_util.lib
  ```

이제 Odin 코드에서 이를 불러옵니다.

```odin
package main

import "core:c"
import "core:fmt"

when ODIN_OS == .Windows {
    foreign import math_util "math_util.lib"
} else {
    foreign import math_util "libmath_util.a"
}

Vec2C :: struct {
    x: c.float,
    y: c.float,
}

@(default_calling_convention="c")
foreign math_util {
    vec2_dot  :: proc(a, b: Vec2C) -> c.float ---
    sum_array :: proc(arr: [^]c.int32_t, count: c.int32_t) -> c.int32_t ---
}

main :: proc() {
    a := Vec2C{3.0, 4.0}
    b := Vec2C{1.0, 2.0}
    fmt.printf("내적 결과: %.2f\n", vec2_dot(a, b))

    nums := []c.int32_t{1, 2, 3, 4, 5}
    total := sum_array(raw_data(nums), c.int32_t(len(nums)))
    fmt.printf("배열 합계: %d\n", total)
}
```

Odin의 `struct`는 기본적으로 C ABI와 동일한 필드 배치와 정렬(alignment) 규칙을 따르므로, 필드 타입과 순서만 정확히 맞추면 `Vec2C`를 값으로 그대로 주고받을 수 있습니다.

### 특수 레이아웃 디렉티브

C 헤더에 `__attribute__((packed))`, `alignas(16)`, `union`, 비트 필드가 있다면 아래 Odin 디렉티브로 동일하게 표현합니다.

```odin
// 1. 패딩 없는 구조체 (C의 __attribute__((packed)))
PacketHeader :: struct #packed {
    magic:  u16,
    kind:   u8,
    length: u32,
}

// 2. 특정 바이트 경계 정렬 (C의 alignas(16))
SimdBlock :: struct #align(16) {
    values: [4]f32,
}

// 3. 태그 없는 C 공용체 (union)
ValueUnion :: struct #raw_union {
    as_int:   i32,
    as_float: f32,
    as_bytes: [4]u8,
}

// 4. C 비트 필드
Flags :: bit_field u32 {
    enabled:  bool | 1,
    priority: u8   | 3,
    reserved: u32  | 28,
}
```

---

## 16.6 콜백 함수(`proc "c"`)와 `context` 복원

C 라이브러리의 많은 API는 정렬 비교 함수(`qsort`)나 이벤트 리스너처럼 함수 포인터(콜백)를 요구합니다. Odin 프로시저를 C에 콜백으로 넘길 때는 반드시 두 가지를 지켜야 합니다.

1. 프로시저 호출 규약을 `"c"`로 지정합니다: `proc "c" (...)`.
2. 콜백 내부에서 `fmt.println`, 동적 배열, `make`, `new` 등 암묵적 `context`를 사용하는 Odin 기능을 호출하려면 **`context = runtime.default_context()`**를 먼저 설정해야 합니다.

C 코드는 Odin의 `context` 포인터를 알지 못하므로, `"c"` 프로시저 내부에서는 `context`가 초기화되지 않은 상태로 시작하기 때문입니다.

```odin
package main

import "base:runtime"
import "core:c"
import "core:fmt"

when ODIN_OS == .Windows {
    foreign import libc "system:libucrt.lib"
} else when ODIN_OS == .Linux {
    foreign import libc "system:c"
} else {
    foreign import libc "system:System.framework"
}

Compare_Proc :: #type proc "c" (a, b: rawptr) -> c.int

@(default_calling_convention="c")
foreign libc {
    qsort :: proc(base: rawptr, nmemb, size: c.size_t, compar: Compare_Proc) ---
}

// 오름차순 비교 콜백
compare_int :: proc "c" (a, b: rawptr) -> c.int {
    // 단순 포인터 역참조만 한다면 context 복원이 없어도 됩니다.
    x := (^c.int)(a)^
    y := (^c.int)(b)^
    if x < y { return -1 }
    if x > y { return  1 }
    return 0
}

// 로깅이 필요한 콜백이라면 반드시 default_context()를 복원합니다.
compare_int_verbose :: proc "c" (a, b: rawptr) -> c.int {
    context = runtime.default_context()
    x := (^c.int)(a)^
    y := (^c.int)(b)^
    fmt.printf("비교 중: %d vs %d\n", x, y)
    return x - y
}

main :: proc() {
    data := []c.int{42, 7, 19, 3, 25}
    qsort(raw_data(data), len(data), size_of(c.int), compare_int)
    fmt.println("정렬 결과:", data)
}
```

만약 `user_data: rawptr`를 함께 받을 수 있는 C 콜백이라면, 호출 전에 `context`의 주소를 `user_data`로 넘긴 뒤 콜백 안에서 `context = (^runtime.Context)(user_data)^`로 복원하는 패턴도 실무에서 매우 자주 사용됩니다. 이렇게 하면 호출자의 커스텀 할당자와 로거까지 콜백 내부로 그대로 전달할 수 있습니다.

---

## 16.7 `vendor:` 컬렉션 소개

Odin의 가장 큰 장점 중 하나는 `core:`(표준 라이브러리) 외에 **`vendor:`** 컬렉션이 공식 배포판에 기본 포함되어 있다는 점입니다. 복잡한 패키지 매니저 설정 없이 `import` 한 줄만으로 업계 표준 C 라이브러리를 바로 쓸 수 있습니다.

| `vendor:` 패키지 | 용도 |
| --- | --- |
| `vendor:raylib` | 입문 친화적인 2D/3D 게임 및 그래픽스 라이브러리 |
| `vendor:sdl2` / `vendor:sdl3` | 크로스플랫폼 창, 입력, 오디오, 컨트롤러 관리 |
| `vendor:glfw` | OpenGL/Vulkan 컨텍스트 생성용 경량 창 라이브러리 |
| `vendor:OpenGL` | OpenGL 함수 로더 및 상수 정의 |
| `vendor:vulkan` | Vulkan API 바인딩 |
| `vendor:directx/*` | Windows Direct3D 11/12, DXGI 바인딩 |
| `vendor:miniaudio` | 단일 헤더 기반 경량 오디오 재생/녹음 엔진 |
| `vendor:stb/image` | PNG, JPEG, BMP 등 이미지 디코딩/인코딩 |
| `vendor:stb/truetype` | TTF 폰트 파싱 및 래스터화 |
| `vendor:box2d` | 2D 물리 엔진 |
| `vendor:lua/5.4` | Lua 스크립팅 엔진 임베딩 |

`vendor:` 라이브러리는 대부분 플랫폼별 정적 라이브러리와 Odin 바인딩 파일이 함께 들어 있으므로, 다음 장에서 살펴볼 `raylib`처럼 별도 설치 과정 없이 즉시 컴파일하고 실행할 수 있습니다.

> **참고**: 사용하는 Odin 버전에 따라 포함된 `vendor:` 패키지 목록이나 세부 시그니처는 조금씩 다를 수 있습니다. 설치된 Odin 폴더의 `vendor/` 디렉터리를 직접 열어보면 바인딩 파일 전체를 읽을 수 있어 훌륭한 학습 자료가 됩니다.

---

## 16.8 C 상호운용 시 흔한 실수

1. **Odin `int`와 `c.int` 혼용**: 64비트 환경에서 Odin `int`는 8바이트, `c.int`는 보통 4바이트입니다. `foreign` 시그니처에는 항상 `c.*` 타입을 쓰세요.
2. **널 종료 보장 없는 `string` 포인터 전달**: `raw_data(str)`를 `cstring` 자리에 억지로 캐스팅하면 문자열 끝이 아닌 엉뚱한 메모리까지 읽어 버립니다. `strings.clone_to_cstring`을 사용하세요.
3. **임시 `cstring` 해제 누락**: `clone_to_cstring`은 기본적으로 힙 메모리를 할당합니다. `defer delete(cstr)`를 붙이거나 `context.temp_allocator`를 활용해 주기적으로 `free_all` 하세요.
4. **콜백에서 `context` 누락**: `proc "c"` 내부에서 `fmt`, `make`, `log` 등을 호출하기 전에 `context = runtime.default_context()`를 설정하지 않으면 크래시가 발생합니다.

---

## 요약

- Odin은 `foreign import`와 `foreign` 블록을 통해 별도 도구 없이 C ABI 라이브러리를 직접 호출합니다.
- 플랫폼별 크기 차이를 피하려면 `core:c` 패키지의 `c.int`, `c.double`, `c.size_t`, `c.bool` 같은 타입을 사용합니다.
- `string` ↔ `cstring` 변환에는 `strings.clone_to_cstring`과 `string(cstr)`/`strings.clone_from_cstring`을 사용하며, 메모리 수명을 명확히 관리합니다.
- C 배열 포인터는 `[^]T`(다중 포인터)로 표현하고, `raw_data(slice)`와 `ptr[:count]`로 Odin 슬라이스와 안전하게 오갑니다.
- C 콜백은 `proc "c"`로 선언하며, 내부에서 Odin 런타임 기능을 쓰려면 `context = runtime.default_context()`(또는 `user_data`로 전달받은 컨텍스트)를 복원합니다.
- `vendor:` 컬렉션은 `raylib`, `sdl2`, `OpenGL`, `vulkan`, `miniaudio`, `stb` 등 인기 C 라이브러리를 즉시 사용할 수 있도록 공식 제공합니다.

---

## 연습문제

1. `core:c`와 `foreign import`를 사용해 C 표준 라이브러리의 `strlen` 함수를 바인딩하고, Odin 문자열을 `cstring`으로 변환해 길이를 출력해 보세요.
2. `foreign` 블록에 `@(link_prefix="...")` 속성을 사용하는 이유와, C 함수 하나만 별도 심볼 이름으로 매핑하고 싶을 때 어떤 속성을 사용하는지 정리해 보세요.
3. `raw_data(slice)`가 빈 슬라이스에 대해 어떤 값을 반환할 수 있는지 확인하고, 이를 C 함수에 넘길 때 안전하게 방어하는 코드를 작성해 보세요.
4. `qsort` 예제에서 내림차순으로 정렬하는 `compare_int_desc` 콜백을 추가하고, `compare_int_verbose`를 사용해 비교가 몇 번 호출되는지 출력해 보세요. (단, `context = runtime.default_context()`를 잊지 마세요.)
5. 본인이 설치한 Odin 디렉터리의 `vendor/` 폴더를 열어 어떤 라이브러리가 포함되어 있는지 5개 이상 찾아 적고, 관심 있는 라이브러리 하나의 바인딩 파일을 읽어 `@(default_calling_convention="c")`와 `@(link_prefix=...)` 사용 패턴을 확인해 보세요.

---

📖 [◀ 이전: 15장. 패키지 구조, 파일 입출력과 테스트](ch15-패키지파일입출력과테스트.md) | [목차](00-목차.md) | [다음: 17장. 그래픽스 맛보기: raylib(vendor:raylib) 연동 ▶](ch17-raylib연동.md)
