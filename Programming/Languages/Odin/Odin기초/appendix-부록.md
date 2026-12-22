# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 데이터 지향 파티클 시뮬레이터](ch18-실전프로젝트파티클시뮬레이터.md) | [목차](00-목차.md)

---

이 부록에서는 Odin 코드를 작성할 때 빠르게 찾아볼 수 있도록 **핵심 문법 치트시트**, **C / Zig / Rust와의 비교**, **주요 `core:` / `base:` / `vendor:` 패키지 요약**, 그리고 **학습 참고 자료**를 한곳에 모았습니다.

---

## A. Odin 문법 치트시트

### 변수, 상수, 기본 타입

```odin
x: int = 10            // 명시적 타입 변수
y := 20                // 타입 추론 변수
a, b := 1, 2           // 다중 선언
PI :: 3.14159265       // 컴파일 타임 상수 (untyped)
MAX_SIZE: int : 1024   // 타입 지정 컴파일 타임 상수
```

| 분류 | 타입 |
| --- | --- |
| 부호 있는 정수 | `i8`, `i16`, `i32`, `i64`, `i128`, `int` (포인터 크기) |
| 부호 없는 정수 | `u8` (`byte`), `u16`, `u32`, `u64`, `u128`, `uint`, `uintptr` |
| 부동소수점 | `f16`, `f32`, `f64` |
| 불리언 / 문자 | `bool`, `rune` (유니코드 코드 포인트, `i32` 기반) |
| 문자열 | `string` (UTF-8, `{ptr, len}`), `cstring` (널 종료 C 문자열) |
| 포인터 | `^T` (단일), `[^]T` (다중), `rawptr` (`void*`) |
| 엔디언 고정 | `i16le`, `i32be`, `u64le`, `f32be` 등 |

### 제어문과 반복문

```odin
if x > 0 {
    // ...
} else if x == 0 {
    // ...
} else {
    // ...
}

// 초기화 구문이 포함된 if
if val, ok := m["key"]; ok {
    fmt.println(val)
}

// 조건 없는 switch (if-else 체인 대체)
switch {
case x < 0: fmt.println("음수")
case x > 0: fmt.println("양수")
case:       fmt.println("0")
}

// 반복문 (Odin의 반복문은 오직 for 하나!)
for i := 0; i < 10; i += 1 {}
for i in 0..<10 {}            // 0..9 (끝 미포함)
for i in 0..=10 {}            // 0..10 (끝 포함)
for val, idx in slice {}      // 값과 인덱스 순회
for &val in slice {}          // 원소 포인터(참조)로 수정
for condition {}              // while 스타일
for {}                        // 무한 루프
```

### 프로시저, 다중 반환, 에러 처리

```odin
// 다중 반환과 이름 있는 반환값
divide :: proc(a, b: f64) -> (result: f64, ok: bool) {
    if b == 0 {
        return 0, false
    }
    return a / b, true
}

// defer, or_return, or_else, or_continue, or_break
load_config :: proc(path: string) -> (data: []u8, err: os.Error) {
    raw := os.read_entire_file_or_err(path) or_return
    return raw, nil
}
```

### 복합 타입과 자료구조

```odin
// 구조체, distinct 타입, enum, bit_set, union
Meters :: distinct f32

Vec2 :: struct { x, y: f32 }
Entity :: struct {
    using base: Transform,    // 필드 승격(임베딩)
    name: string,
}

Direction :: enum u8 { North, East, South, West }
Dir_Set   :: bit_set[Direction]
Value     :: union { int, f64, string }

// 배열, 슬라이스, 동적 배열, 맵, #soa
arr: [4]i32 = {1, 2, 3, 4}
slc: []i32 = arr[1:3]
dyn := make([dynamic]i32, 0, 16)
defer delete(dyn)
append(&dyn, 42)

m := make(map[string]int)
defer delete(m)
m["odin"] = 1

particles := make(#soa[dynamic]Vec2, 0, 1024)
defer delete(particles)
```

### 메모리와 `context`

```odin
// 단일 힙 할당 / 해제
p := new(Vec2)
defer free(p)

// 슬라이스·동적 배열·맵 할당 / 해제
buf := make([]u8, 1024)
defer delete(buf)

// 임시 할당자 사용 및 일괄 정리
tmp := fmt.tprintf("value=%d", 42)
free_all(context.temp_allocator)
```

### 자주 쓰는 컴파일러 명령어

| 명령어 | 설명 |
| --- | --- |
| `odin run .` | 현재 디렉터리 패키지 컴파일 후 즉시 실행 |
| `odin build .` | 현재 디렉터리 패키지 실행 파일 빌드 |
| `odin build . -o:speed` | 속도 최적화 릴리스 빌드 |
| `odin build . -debug` | 디버그 심볼 포함 빌드 |
| `odin check .` | 바이너리 생성 없이 타입·문법 검사만 수행 |
| `odin test .` | `@(test)` 프로시저 실행 |
| `odin doc core:strings` | 특정 패키지 문서 확인 |

### 주요 디렉티브와 속성

| 문법 | 의미 |
| --- | --- |
| `#partial switch` | 모든 enum 케이스를 나열하지 않음을 명시 |
| `#packed` / `#align(N)` / `#raw_union` | C 호환 구조체 레이아웃 제어 |
| `#soa` | Structure of Arrays 메모리 레이아웃 |
| `#load("file")` | 파일을 컴파일 타임에 바이트 배열로 포함 |
| `@(test)` | `odin test` 실행 대상 테스트 프로시저 표시 |
| `@(require_results)` | 반환값을 무시하면 컴파일 경고/오류 발생 |
| `@(default_calling_convention="c")` | `foreign` 블록 기본 호출 규약을 C로 설정 |
| `@(link_prefix="...")` | C 함수 접두사 자동 제거 |

---

## B. C / Zig / Rust ↔ Odin 비교

네 언어는 모두 네이티브 성능과 수동(또는 제어된) 메모리 관리를 목표로 하지만, 설계 철학과 학습 곡선은 뚜렷하게 다릅니다.

| 항목 | C | Zig | Rust | Odin |
| --- | --- | --- | --- | --- |
| 핵심 철학 | 최소한의 추상화, 이식성 | 명시성, 숨은 제어 흐름 없음 | 컴파일 타임 메모리 안전성 | 가독성, 데이터 지향 설계, 실용성 |
| 메모리 관리 | 수동 (`malloc`/`free`) | 수동 + 명시적 `Allocator` 전달 | 소유권 / 빌림 검사기 | 수동 + 암묵적 `context.allocator` |
| 에러 처리 | 반환 코드 / `errno` | 에러 유니온 (`!T`, `try`) | `Result<T, E>`, `?` | 다중 반환값 + `or_return`/`or_else` |
| 제네릭 | 매크로 / `_Generic` | `comptime` 타입 인자 | 트레이트 기반 제네릭 | 파라메트릭 폴리모피즘 (`$T`) |
| `SoA` 지원 | 직접 구현 | `MultiArrayList` | 외부 크레이트/직접 구현 | 언어 내장 `#soa` |
| 배열/벡터 연산 | 직접 구현 / SIMD | `@Vector` | 외부 크레이트 / 직접 구현 | 고정 길이 배열 기본 산술·스위즐링 |
| C 상호운용 | 네이티브 | `@cImport`로 헤더 직접 파싱 | `bindgen` / `extern "C"` | `foreign` 블록 + `vendor:` 내장 |
| 컴파일 속도 | 빠름 | 보통~빠름 | 상대적으로 느림 | 매우 빠름 |
| 학습 곡선 | 낮음 (단, 함정이 많음) | 중간 | 높음 (빌림 검사기 적응 필요) | 낮음~중간 |
| 강점 분야 | OS, 임베디드, 레거시 기반 | 빌드 시스템, 저수준 도구 | 보안 중요 인프라, 웹/CLI | 게임, 그래픽스, 시뮬레이션, 도구 |

### 같은 작업 비교: 동적 배열에 값을 넣고 출력하기

**Odin**

```odin
nums := make([dynamic]i32)
defer delete(nums)
append(&nums, 10, 20, 30)
for n in nums {
    fmt.println(n)
}
```

**Zig**

```zig
var nums = std.ArrayList(i32).init(allocator);
defer nums.deinit();
try nums.appendSlice(&.{ 10, 20, 30 });
for (nums.items) |n| {
    std.debug.print("{d}\n", .{n});
}
```

**Rust**

```rust
let mut nums: Vec<i32> = Vec::new();
nums.extend_from_slice(&[10, 20, 30]);
for n in &nums {
    println!("{n}");
}
```

**C**는 표준 동적 배열이 없으므로 직접 `realloc`, `len`, `cap`을 관리하거나 외부 라이브러리를 가져와야 합니다.

---

## C. 주요 `base:` / `core:` / `vendor:` 패키지 요약

### `base:` 컬렉션 (언어 런타임 기반)

| 패키지 | 설명 |
| --- | --- |
| `base:runtime` | `Context`, `Allocator`, `default_context()`, 기본 런타임 타입 |
| `base:intrinsics` | 컴파일러 내장 저수준 연산 |
| `base:sanitizer` | AddressSanitizer 연동 유틸리티 |

### `core:` 컬렉션 (표준 라이브러리)

| 분류 | 패키지 | 주요 기능 |
| --- | --- | --- |
| 입출력·포맷 | `core:fmt` | `println`, `printf`, `tprintf`, `ctprintf`, `sbprintf` |
| 입출력·포맷 | `core:os` | 파일/디렉터리, 환경 변수, 명령줄 인자(`os.args`), 프로세스 |
| 입출력·포맷 | `core:io` | 스트림, `Reader`, `Writer` 인터페이스 |
| 입출력·포맷 | `core:bufio` | 버퍼링된 입출력 (`Scanner` 등) |
| 문자열 | `core:strings` | 검색, 분할, 결합, `Builder`, `clone_to_cstring` |
| 문자열 | `core:strconv` | 문자열 ↔ 숫자 변환 |
| 문자열 | `core:unicode/utf8` | UTF-8 디코딩/인코딩, 룬(rune) 개수 |
| 메모리 | `core:mem` | `copy`, `set`, `zero`, `Allocator`, 바이트 크기 변환 |
| 메모리 | `core:mem/virtual` | 가상 메모리 기반 `Arena` 할당자 |
| 수학 | `core:math` | 삼각함수, 지수·로그, `PI`, `TAU`, `clamp` |
| 수학 | `core:math/linalg` | 벡터·행렬·쿼터니언 연산 (`length`, `normalize`, `dot`, `cross`) |
| 수학 | `core:math/rand` | 의사 난수 생성 (`float32_range`, `int_max`, `choice`) |
| 자료구조 | `core:slice` | 정렬(`sort`), 검색, `reverse`, 슬라이스 변환 유틸리티 |
| 자료구조 | `core:container/*` | `queue`, `priority_queue`, `bit_array`, `small_array`, `lru` |
| 직렬화 | `core:encoding/json` | JSON 마샬링/언마샬링, 파싱 |
| 직렬화 | `core:encoding/csv` | CSV 읽기/쓰기 |
| 시간·로그 | `core:time` | `now`, `tick_now`, `tick_since`, `Duration`, `sleep` |
| 시간·로그 | `core:log` | 구조화 로깅 (`create_console_logger`, `info`, `error`) |
| 테스트 | `core:testing` | `@(test)`, `expect`, `expect_value` |
| 동시성 | `core:thread` | OS 스레드, `Pool`(스레드 풀) |
| 동시성 | `core:sync` | `Mutex`, `Rw_Mutex`, `Wait_Group`, `atomic_*` |
| C 연동 | `core:c` | `c.int`, `c.double`, `c.size_t`, `c.bool`, `c.char` |

### `vendor:` 컬렉션 (공식 서드파티 바인딩)

| 패키지 | 분야 |
| --- | --- |
| `vendor:raylib` | 2D/3D 그래픽스·게임 입문 |
| `vendor:sdl2` / `vendor:sdl3` | 크로스플랫폼 윈도우·입력·오디오 |
| `vendor:glfw` | OpenGL/Vulkan 윈도우 생성 |
| `vendor:OpenGL` / `vendor:vulkan` | 저수준 3D 그래픽스 API |
| `vendor:directx/*` | Windows Direct3D 11/12 |
| `vendor:miniaudio` | 경량 오디오 재생/녹음 |
| `vendor:stb/image` / `vendor:stb/truetype` | 이미지·폰트 로딩 |
| `vendor:box2d` | 2D 물리 엔진 |
| `vendor:lua/5.4` | Lua 스크립팅 임베딩 |

---

## D. 참고 자료 및 학습 로드맵

### 공식 자료

- **Odin 공식 홈페이지**: `https://odin-lang.org/`
- **Odin Overview (공식 문법 가이드)**: `https://odin-lang.org/docs/overview/`
- **Odin 패키지 문서 (`pkg.odin-lang.org`)**: `https://pkg.odin-lang.org/`
- **Odin GitHub 저장소 (소스·예제·`vendor/` 확인)**: `https://github.com/odin-lang/Odin`
- **Ginger Bill 블로그 (Odin 창시자, 메모리 할당자 시리즈)**: `https://www.gingerbill.org/`

### 이 저장소의 함께 읽기 좋은 책

- [C 기초부터 응용까지](../../C/C기초/00-목차.md) — C ABI와 수동 메모리의 원형을 이해하고 싶을 때
- [Zig 기초부터 응용까지](../../Zig/Zig기초/00-목차.md) — 명시적 할당자와 `comptime` 설계를 비교하고 싶을 때
- [raylib로 배우는 게임 프로그래밍](../../../Raylib/Raylib기초/00-목차.md) — 17·18장에서 다룬 `raylib`을 더 깊이 파고들고 싶을 때

### 다음 단계 학습 제안

1. **커스텀 할당자 실습**: `core:mem/virtual.Arena`로 프레임 단위 임시 메모리와 레벨(스테이지) 단위 영구 메모리를 분리해 보세요.
2. **그래픽스 심화**: `vendor:raylib`에서 셰이더(GLSL)를 작성해 보거나 `vendor:sdl2` + `vendor:OpenGL` 조합으로 직접 렌더링 파이프라인을 구성해 보세요.
3. **실전 도구 제작**: JSON 파서/변환기, 바이너리 파일 뷰어, CLI 검색 도구 같은 작은 유틸리티를 Odin으로 만들어 보면 표준 라이브러리 감각이 빠르게 익습니다.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 데이터 지향 파티클 시뮬레이터](ch18-실전프로젝트파티클시뮬레이터.md) | [목차](00-목차.md)
