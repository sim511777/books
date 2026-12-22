# 16장. C 라이브러리 바인딩(lib)

📖 [◀ 이전: 15장. 컴파일 타임 매크로 기초](ch15-컴파일타임매크로.md) | [목차](00-목차.md) | [다음: 17장. HTTP 서버, spec 테스트와 shards 배포 ▶](ch17-HTTP서버spec과배포.md)

---

Crystal의 가장 큰 강점 가운데 하나는 별도의 무거운 래퍼 계층이나 런타임 오버헤드 없이 C 라이브러리를 직접 호출할 수 있다는 점입니다. Crystal 컴파일러 자체가 LLVM 기반의 네이티브 코드를 생성하므로, C 함수를 선언만 하면 거의 C 코드와 동일한 비용으로 호출할 수 있습니다. 실제로 Crystal 표준 라이브러리의 파일 입출력, 네트워킹, 암호화(OpenSSL), 정규표현식(PCRE2), 이벤트 루프(libevent) 등이 모두 이 C 바인딩 기능 위에서 구현되어 있습니다.

이 장에서는 `lib` 블록과 `@[Link]` 어노테이션, `LibC` 타입 매핑, 구조체·공용체·열거형 바인딩, 포인터와 `Slice` 처리, 콜백(`Proc`) 전달 패턴까지 단계별로 살펴보고, 안전한 Crystal 스타일 래퍼 클래스를 설계하는 방법을 익혀 보겠습니다.

---

## 16.1 `lib` 선언과 `@[Link]` 어노테이션

C 라이브러리의 함수와 타입을 Crystal에 알릴 때는 `lib` 블록을 사용합니다. 관례적으로 이름은 `Lib` 접두사로 시작하는 대문자 식별자(`LibC`, `LibM`, `LibSqlite3` 등)를 씁니다.

```crystal
@[Link("m")]
lib LibM
  fun sqrt(x : Float64) : Float64
  fun pow(base : Float64, exp : Float64) : Float64
  fun sin(x : Float64) : Float64
end

puts LibM.sqrt(16.0)
puts LibM.pow(2.0, 10.0)
puts LibM.sin(Math::PI / 2).round(6)
```

실행 결과:

```text
4.0
1024.0
1.0
```

`@[Link("m")]` 어노테이션은 링커에게 `-lm` 옵션을 전달해 수학 라이브러리(`libm`)를 연결하라는 지시입니다. 참고로 `libc`(C 표준 라이브러리)는 모든 Crystal 프로그램에 자동으로 링크되므로 `@[Link]`를 생략할 수 있습니다.

### 다양한 `@[Link]` 옵션

플랫폼이나 라이브러리 설치 환경에 따라 링크 방식이 달라질 수 있으므로, `@[Link]`는 여러 키워드 인자를 지원합니다.

| 형태 | 의미 |
| --- | --- |
| `@[Link("z")]` | `-lz` 옵션으로 동적/정적 라이브러리 링크 |
| `@[Link("sqlite3", pkg_config: "sqlite3")]` | 가능하면 `pkg-config`로 컴파일·링크 플래그를 조회하고, 없으면 `-lsqlite3` 사용 |
| `@[Link(ldflags: "-L/usr/local/lib -lfoo")]` | 링커 플래그를 직접 지정 |
| `@[Link(framework: "CoreFoundation")]` | macOS 프레임워크 링크 |
| `@[Link(dll: "kernel32.dll")]` | Windows 환경의 DLL 지정 |

> **참고**: 여러 운영체제를 지원하는 shard를 작성할 때는 `{% if flag?(:linux) %}` 같은 컴파일 타임 조건문(15장)과 `@[Link]`를 조합해 플랫폼별 링크 옵션을 분기할 수 있습니다.

```crystal
{% if flag?(:darwin) %}
  @[Link(framework: "Security")]
{% elsif flag?(:unix) %}
  @[Link("ssl")]
{% end %}
lib LibMyCrypto
  # 플랫폼 공통 함수 선언
end
```

---

## 16.2 `fun` 선언과 함수 시그니처 매핑

`lib` 블록 내부에서는 `fun` 키워드로 C 함수의 시그니처를 선언합니다.

```crystal
lib LibExample
  # 반환값이 void인 함수는 반환 타입을 생략할 수 있습니다.
  fun puts(str : LibC::Char*) : LibC::Int
  fun strlen(str : LibC::Char*) : LibC::SizeT

  # 별칭(alias)을 사용하면 Crystal 쪽 이름을 더 자연스럽게 바꿀 수 있습니다.
  fun c_abs = abs(n : LibC::Int) : LibC::Int

  # 가변 인자(variadic) 함수는 ... 로 표현합니다.
  fun printf(format : LibC::Char*, ...) : LibC::Int
end

message = "Hello, Crystal FFI!"
LibExample.puts(message)
puts "길이: #{LibExample.strlen(message)}"
puts "절댓값: #{LibExample.c_abs(-42)}"
LibExample.printf("정수: %d, 실수: %.2f\n", 7, 3.14159)
```

실행 결과:

```text
Hello, Crystal FFI!
길이: 19
절댓값: 42
정수: 7, 실수: 3.14
```

위 코드에서 눈여겨볼 점은 Crystal의 `String` 값인 `message`를 `LibC::Char*` 매개변수에 그대로 전달했다는 사실입니다. Crystal에서는 `to_unsafe` 메서드를 구현한 객체를 C 함수에 넘기면 컴파일러가 자동으로 `to_unsafe`를 호출해 포인터로 변환합니다. `String#to_unsafe`는 널 종료 문자(`\0`)가 보장된 내부 바이트 버퍼의 시작 포인터(`UInt8*`)를 반환하므로, C 문자열을 받는 함수에 `String`을 그대로 넘길 수 있습니다.

> **주의**: `String` 내부에 널 바이트(`'\0'`)가 포함되어 있으면 C 함수는 첫 번째 널 바이트에서 문자열이 끝난 것으로 오인합니다. 외부에서 들어온 문자열을 C 함수에 넘기기 전에는 `check_no_null_byte` 메서드로 검증하는 것이 안전합니다.

```crystal
safe_str = "crystal"
safe_str.check_no_null_byte # 문제 없으면 그대로 통과, '\0' 포함 시 ArgumentError 발생
```

---

## 16.3 Crystal 타입과 `LibC` 타입 매핑

C의 기본 자료형(`int`, `long`, `size_t` 등)은 운영체제와 CPU 아키텍처에 따라 바이트 크기가 달라집니다. 따라서 `lib` 선언에서는 `Int32` 대신 `LibC::Int`, `UInt64` 대신 `LibC::SizeT`처럼 `LibC` 모듈에 정의된 이식성 있는 타입 별칭을 사용하는 것이 원칙입니다.

| C 타입 | Crystal `LibC` 타입 | 일반적인 매핑 (64비트 Linux/macOS) |
| --- | --- | --- |
| `void` | (반환 타입 생략) | 반환값 없음 |
| `void*` | `Void*` | `Pointer(Void)` |
| `char` | `LibC::Char` | `UInt8` 또는 `Int8` (플랫폼 의존) |
| `char*` / `const char*` | `LibC::Char*` | `Pointer(LibC::Char)` |
| `short` / `unsigned short` | `LibC::Short` / `LibC::UShort` | `Int16` / `UInt16` |
| `int` / `unsigned int` | `LibC::Int` / `LibC::UInt` | `Int32` / `UInt32` |
| `long` / `unsigned long` | `LibC::Long` / `LibC::ULong` | `Int64` / `UInt64` (Windows는 32비트) |
| `long long` | `LibC::LongLong` | `Int64` |
| `size_t` / `ssize_t` | `LibC::SizeT` / `LibC::SSizeT` | `UInt64` / `Int64` |
| `float` / `double` | `LibC::Float` / `LibC::Double` | `Float32` / `Float64` |
| `bool` (`stdbool.h`) | `Bool` | 1바이트 논리값 |
| `int32_t` / `uint64_t` | `Int32` / `UInt64` | 고정 크기 정수 |

C의 `const` 키워드는 Crystal의 `lib` 선언에서 별도로 표기하지 않습니다. 대신 Crystal 래퍼 계층에서 반환된 포인터를 함부로 수정하지 않도록 캡슐화합니다.

---

## 16.4 C 구조체(`struct`), 공용체(`union`), 열거형(`enum`) 바인딩

C 라이브러리는 함수 인자와 반환값으로 구조체, 공용체, 열거형, 그리고 불투명 핸들(opaque pointer)을 자주 사용합니다. `lib` 블록 안에서 이들을 그대로 선언할 수 있습니다.

### 구조체와 공용체

```crystal
lib LibTimeEx
  struct TimeVal
    tv_sec : LibC::TimeT
    tv_usec : LibC::SusecondsT
  end

  union NumberBox
    i : LibC::Int
    f : LibC::Float
  end

  enum StatusCode
    OK        = 0
    NOT_FOUND = 1
    IO_ERROR  = 2
  end

  fun gettimeofday(tv : TimeVal*, tz : Void*) : LibC::Int
end

# out 키워드로 스택 변수를 초기화하고 그 주소를 C 함수에 넘깁니다.
result = LibTimeEx.gettimeofday(out tv, Pointer(Void).null)
if result == 0
  puts "현재 Unix 초: #{tv.tv_sec}, 마이크로초: #{tv.tv_usec}"
end

box = LibTimeEx::NumberBox.new
box.f = 1.5_f32
puts "공용체 float: #{box.f}, int 비트 해석: #{box.i}"
```

`out tv` 문법은 C 함수에 출력 매개변수(`TimeVal*`)를 전달할 때 매우 유용합니다. 컴파일러가 스택에 `TimeVal` 공간을 확보하고 그 주소를 함수에 넘겨 주며, 함수 호출이 끝난 뒤 `tv` 변수를 `LibTimeEx::TimeVal` 타입으로 바로 사용할 수 있게 해 줍니다.

### 불투명 타입(`type`)과 C 열거형

라이브러리 내부 구현이 감춰진 구조체(예: `FILE*`, `sqlite3*`)는 필드를 일일이 적을 필요 없이 `type`으로 선언합니다.

```crystal
@[Link("sqlite3")]
lib LibSqlite3
  type Database = Void
  type Statement = Void

  OK   = 0
  ROW  = 100
  DONE = 101

  fun open = sqlite3_open(filename : LibC::Char*, pp_db : Database**) : LibC::Int
  fun close = sqlite3_close(db : Database*) : LibC::Int
  fun errmsg = sqlite3_errmsg(db : Database*) : LibC::Char*
end
```

`type Database = Void`라고 선언하면 `Database*`는 의미상 `Void*`와 같지만, 컴파일러가 `Statement*`와 서로 섞어 쓰는 실수를 컴파일 타임에 막아 줍니다. 또한 C의 `#define` 정수 상수는 `OK = 0`처럼 `lib` 블록 안의 상수로 옮길 수 있습니다.

---

## 16.5 포인터 다루기와 메모리 안전성

Crystal의 `Pointer(T)`는 C 포인터와 동일한 성능과 표현력을 가지지만, 잘못 다루면 세그멘테이션 폴트(Segmentation Fault)나 메모리 누수로 이어집니다. 따라서 안전하게 다루는 관용구를 익혀 두어야 합니다.

```crystal
# 1. 가비지 컬렉터가 관리하는 메모리 할당
ptr = Pointer(Int32).malloc(4) do |i|
  (i + 1) * 10
end

# 2. Slice로 감싸서 경계 검사를 수행하며 안전하게 사용
slice = ptr.to_slice(4)
slice.each_with_index do |val, idx|
  puts "slice[#{idx}] = #{val}"
end

# 3. nil(NULL) 포인터 검사
empty_ptr = Pointer(UInt8).null
puts "null 여부: #{empty_ptr.null?}"

# 4. C 문자열(UInt8*)을 Crystal String으로 복사 변환
raw = "Crystal"
c_ptr = raw.to_unsafe
crystal_str = String.new(c_ptr)
puts "복원된 문자열: #{crystal_str}"
```

실행 결과:

```text
slice[0] = 10
slice[1] = 20
slice[2] = 30
slice[3] = 40
null 여부: true
복원된 문자열: Crystal
```

| 메서드 | 설명 |
| --- | --- |
| `Pointer(T).malloc(count)` | GC가 관리하는 힙 메모리를 할당하고 0으로 초기화 |
| `Pointer(T).null` | 널 포인터 생성 |
| `ptr.null?` | 널 포인터인지 검사 |
| `ptr.value` / `ptr.value = v` | 포인터가 가리키는 값 읽기/쓰기 |
| `ptr[index]` | 포인터 오프셋 접근 (경계 검사 없음, 주의) |
| `ptr.to_slice(size)` | 길이를 아는 `Slice(T)` 뷰 생성 (경계 검사 있음) |
| `String.new(c_ptr)` | 널 종료 C 문자열을 복사해 새 Crystal `String` 생성 |
| `String.new(c_ptr, bytesize)` | 길이를 알고 있을 때 바이너리/문자열 복사 |

> **중요**: `String.new(c_ptr)`은 C 버퍼의 내용을 Crystal 힙으로 **복사**합니다. 만약 C 라이브러리가 `malloc`으로 할당한 문자열을 반환했다면, `String.new`로 복사한 뒤 반드시 해당 라이브러리의 해제 함수(예: `LibC.free(c_ptr)`)를 호출해 메모리 누수를 막아야 합니다.

---

## 16.6 콜백 함수 전달 (`Proc`와 `Box`)

정렬 함수(`qsort`)나 이벤트 루프 같은 C API는 함수 포인터를 콜백으로 요구합니다. Crystal의 `Proc`는 C 함수 포인터로 직접 변환할 수 있지만, **외부 변수를 캡처(클로저)하지 않는 `Proc`만** C에 넘길 수 있다는 제약이 있습니다.

```crystal
lib LibC
  fun qsort(
    base : Void*,
    nel : SizeT,
    width : SizeT,
    compar : (Void*, Void*) -> Int
  )
end

numbers = [42, 7, 19, 3, 25]

# 외부 변수를 캡처하지 않는 순수 Proc
comparator = ->(a : Void*, b : Void*) do
  x = a.as(Int32*).value
  y = b.as(Int32*).value
  x <=> y
end

LibC.qsort(
  numbers.to_unsafe,
  numbers.size,
  sizeof(Int32),
  comparator
)

puts "정렬 결과: #{numbers}"
```

실행 결과:

```text
정렬 결과: [3, 7, 19, 25, 42]
```

만약 콜백 안에서 Crystal 객체나 상태(클로저)에 접근해야 한다면, 대부분의 C API가 제공하는 `void* user_data` 매개변수와 Crystal의 `Box` 도우미를 조합합니다.

```crystal
class Counter
  property count = 0
end

# 가상의 C API 래퍼 예시: 콜백과 user_data를 함께 받는 형태
def invoke_c_callback(callback : (Int32, Void*) ->, user_data : Void*)
  [10, 20, 30].each do |value|
    callback.call(value, user_data)
  end
end

counter = Counter.new
boxed = Box.box(counter)

cb = ->(value : Int32, data : Void*) do
  # Void*에서 원래 Counter 객체로 복원
  target = Box(Counter).unbox(data)
  target.count += value
end

invoke_c_callback(cb, boxed)
puts "누적 합계: #{counter.count}"
```

실행 결과:

```text
누적 합계: 60
```

> **주의**: `Box.box(obj)`로 만든 `Void*` 포인터를 C 라이브러리가 오랫동안 보관한다면, GC가 해당 `obj`를 수거하지 않도록 Crystal 쪽 컬렉션(예: `Array`나 `Set`)에 참조를 유지해 두어야 합니다.

---

## 16.7 실전 예제: 안전한 Crystal 래퍼 모듈 만들기

`lib` 블록의 함수와 포인터를 애플리케이션 코드 곳곳에서 직접 호출하면 오류가 나기 쉽고 테스트하기도 어렵습니다. 실무에서는 낮은 수준의 `Lib*` 선언을 감추고, 예외 처리·`nil` 안전성·`finalize`(자원 해제)를 갖춘 고수준 래퍼 모듈을 작성합니다.

다음은 `libc`의 환경 변수 읽기(`getenv`)와 `libm`의 수학 함수를 안전한 Crystal API로 감싼 예제입니다.

```crystal
@[Link("m")]
lib LibMathRaw
  fun hypot(x : LibC::Double, y : LibC::Double) : LibC::Double
  fun ceil(x : LibC::Double) : LibC::Double
  fun floor(x : LibC::Double) : LibC::Double
end

lib LibEnvRaw
  fun getenv(name : LibC::Char*) : LibC::Char*
end

module SafeNative
  # 두 직각변의 길이로 빗변 길이를 계산합니다.
  def self.hypotenuse(a : Float64, b : Float64) : Float64
    raise ArgumentError.new("길이는 음수일 수 없습니다.") if a < 0 || b < 0
    LibMathRaw.hypot(a, b)
  end

  # C의 NULL 반환을 Crystal의 String? 으로 변환합니다.
  def self.get_env(name : String) : String?
    name.check_no_null_byte
    ptr = LibEnvRaw.getenv(name)
    return nil if ptr.null?
    String.new(ptr)
  end
end

puts "빗변(3, 4): #{SafeNative.hypotenuse(3.0, 4.0)}"
puts "HOME 존재 여부: #{!SafeNative.get_env("HOME").nil?}"
puts "없는 변수: #{SafeNative.get_env("CRYSTAL_BOOK_NO_SUCH_VAR").inspect}"
```

실행 결과:

```text
빗변(3, 4): 5.0
HOME 존재 여부: true
없는 변수: nil
```

이처럼 래퍼 계층을 두면 호출자는 `Pointer`, `null?`, `check_no_null_byte` 같은 저수준 세부 사항을 전혀 신경 쓰지 않고 순수한 Crystal 타입(`String?`, `Float64`, `ArgumentError`)만으로 코드를 작성할 수 있습니다.

C가 할당한 리소스(파일 디스크립터, DB 커넥션 등)를 감싸는 클래스에서는 `close` 메서드와 함께 `finalize` 메서드를 정의해 GC 시점에 자동 해제를 보장할 수 있습니다.

```crystal
class NativeResource
  @closed = false

  def initialize(@handle : Void*)
    raise "리소스 초기화 실패" if @handle.null?
  end

  def close : Nil
    return if @closed
    @closed = true
    # 예: LibFoo.destroy(@handle)
  end

  def finalize
    close
  end
end
```

---

## 16.8 흔한 실수와 주의사항

C 바인딩을 작성할 때 자주 마주치는 문제들을 미리 점검해 두면 디버깅 시간을 크게 줄일 수 있습니다.

1. **GC와 C 메모리의 혼동**: `Pointer.malloc`으로 할당한 메모리는 Crystal GC가 관리합니다. 이를 C 함수의 `free()`에 넘기거나, 반대로 GC가 추적하지 않는 C 포인터의 소유권을 잘못 가정하면 즉시 크래시나 이중 해제(double free)가 발생합니다.
2. **스택 변수 주소의 외부 유출**: `out`이나 `pointerof(local_var)`로 얻은 주소를 C 라이브러리가 함수 종료 후에도 보관하도록 넘기면 댕글링 포인터(dangling pointer)가 됩니다.
3. **링크 오류(`undefined reference`)**: `@[Link("...")]` 이름을 빠뜨렸거나, 시스템에 개발 헤더/라이브러리 패키지(예: `libsqlite3-dev`)가 설치되지 않은 경우입니다.
4. **구조체 필드 정렬 및 타입 불일치**: C 헤더의 `long`과 `int`를 잘못 매핑하면 메모리 오프셋이 어긋나 엉뚱한 값이 읽힙니다. 항상 `LibC` 타입과 실제 C 헤더를 대조해야 합니다.
5. **Fiber 스케줄링 블로킹**: C 함수가 내부에서 오래 대기(블로킹 I/O 등)하면 같은 스레드의 다른 Fiber도 함께 멈출 수 있습니다. 가능한 한 Crystal의 논블로킹 표준 라이브러리(`Socket`, `File`, `IO`)를 우선 사용하세요.

---

## 요약

- `lib` 블록과 `@[Link("이름")]` 어노테이션을 사용하면 별도의 오버헤드 없이 C 라이브러리를 직접 링크하고 호출할 수 있습니다.
- `fun` 선언으로 C 함수 시그니처를 매핑하며, 별칭(`fun c_name = original_name`)과 가변 인자(`...`)를 지원합니다.
- 운영체제 간 이식성을 위해 `Int32` 같은 고정 타입 대신 `LibC::Int`, `LibC::SizeT`, `LibC::Char*` 같은 `LibC` 타입을 사용해야 합니다.
- `struct`, `union`, `enum`, 불투명 핸들(`type Foo = Void`)과 `out` 매개변수로 C 데이터 구조를 깔끔하게 다룰 수 있습니다.
- 포인터는 `null?` 검사와 `to_slice(size)`, `String.new(ptr)`로 안전하게 변환하며, 캡처 없는 `Proc`와 `Box.box`/`Box.unbox`로 콜백과 상태를 전달합니다.
- 실무에서는 저수준 `Lib*` 선언을 직접 노출하지 않고, `nil` 안전성·예외 처리·`close`/`finalize`를 갖춘 Crystal 래퍼 계층을 두는 것이 좋습니다.

## 연습문제

1. `LibM`(`@[Link("m")]`)을 선언해 `ceil`, `floor`, `log10`, `atan2` 함수를 바인딩하고, 각 함수의 결과를 출력하는 프로그램을 작성해 보세요.
2. `LibC`의 `strlen`과 `strcmp` 함수를 `lib` 블록에 선언하고, 두 개의 Crystal `String`을 비교해 같으면 `0`, 사전순으로 앞이면 음수, 뒤면 양수를 반환하는 래퍼 메서드 `safe_compare(a : String, b : String) : Int32`를 구현해 보세요.
3. `LibC.qsort`를 사용해 `Float64` 배열을 내림차순으로 정렬하는 예제를 작성해 보세요. (부동소수점 비교 시 `NaN` 또는 정밀도 손실이 없도록 `y <=> x`를 활용하세요.)
4. `Box.box`와 `Box.unbox`를 활용해, 콜백을 여러 번 호출하는 가상의 함수에서 호출 횟수와 누적 최댓값을 객체(`Stats`)에 기록하는 프로그램을 만들어 보세요.
5. `LibC`의 `time` 함수(`fun time(tloc : LibC::TimeT*) : LibC::TimeT`)를 바인딩하고, 현재 Unix 타임스탬프를 반환하는 `SafeClock.unix_now : Int64` 래퍼 메서드를 작성해 보세요.

---

📖 [◀ 이전: 15장. 컴파일 타임 매크로 기초](ch15-컴파일타임매크로.md) | [목차](00-목차.md) | [다음: 17장. HTTP 서버, spec 테스트와 shards 배포 ▶](ch17-HTTP서버spec과배포.md)
