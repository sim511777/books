# 16장. C/C++ 상호운용(importc)과 표준 라이브러리

📖 [◀ 이전: 15장. 매크로(macro)와 AST 변환 기초](ch15-매크로와AST.md) | [목차](00-목차.md) | [다음: 17장. 비동기(asyncdispatch), unittest와 nimble 배포 ▶](ch17-비동기테스트와배포.md)

---

Nim은 기본적으로 C 코드(또는 C++, JavaScript)를 중간 산출물로 생성한 뒤 네이티브 컴파일러로 빌드됩니다. 이 설계 덕분에 Nim은 별도의 무거운 FFI(Foreign Function Interface) 계층이나 런타임 오버헤드 없이 **기존 C/C++ 라이브러리와 직접 통신**할 수 있습니다. 수십 년 동안 검증된 시스템 라이브러리, 암호화 모듈, 그래픽 엔진, 임베디드 SDK를 Nim 코드에서 거의 네이티브 속도로 호출할 수 있다는 점은 Nim의 가장 강력한 실무 장점 중 하나입니다.

이 장에서는 `importc`와 `exportc`를 중심으로 C 및 C++ 상호운용 기법을 익히고, Nim 2.x에서 자주 사용하는 핵심 표준 라이브러리(`std/` 모듈)를 실용적인 예제와 함께 정리합니다.

---

## 16.1 importc로 C 함수 불러오기

Nim에서 외부 C 함수를 선언할 때는 `{.importc.}` 프래그마를 사용합니다. 이때 함수의 본문은 작성하지 않으며, Nim 컴파일러는 해당 호출을 생성된 C 코드에서 동일한 이름의 C 함수 호출로 그대로 치환합니다.

### 기본 C 표준 라이브러리 함수 호출

가장 간단한 예로 C 표준 라이브러리의 `puts`와 `<math.h>`의 `sqrt`를 호출해 보겠습니다.

```nim
# c_basic.nim
proc cPuts(s: cstring): cint {.importc: "puts", header: "<stdio.h>".}
proc cSqrt(x: cdouble): cdouble {.importc: "sqrt", header: "<math.h>".}

let printed = cPuts("안녕하세요, Nim에서 C 함수를 호출합니다!")
echo "puts 반환값: ", printed
echo "sqrt(144.0) = ", cSqrt(144.0)
```

실행 결과(`nim c -r c_basic.nim`, 리눅스/macOS 환경에서 수학 라이브러리가 필요하면 `--passL:-lm` 추가):

```text
안녕하세요, Nim에서 C 함수를 호출합니다!
puts 반환값: 53
sqrt(144.0) = 12.0
```

위 코드에서 눈여겨볼 점은 다음과 같습니다.

- `importc: "puts"`: Nim 쪽에서는 `cPuts`라는 이름을 쓰더라도, 실제 C 코드에서는 `puts`로 연결됩니다. 이름이 같다면 인자 없이 `{.importc.}`만 써도 됩니다.
- `header: "<stdio.h>"`: 생성된 C 파일 상단에 `#include <stdio.h>`를 자동으로 추가합니다.
- `cstring`, `cint`, `cdouble`: 플랫폼마다 크기가 달라질 수 있는 C 타입에 정확히 대응하기 위해 Nim이 기본 제공하는 C 호환 타입입니다.

> **참고**: `cstring`은 null 문자(`\0`)로 끝나는 C 문자열(`char*`)에 대응합니다. Nim의 `string`은 `cstring`으로 암시적 변환이 가능하지만, **C 함수가 반환한 포인터나 수명이 긴 콜백에 Nim `string`을 넘길 때**는 메모리 해제로 인한 댕글링 포인터가 생기지 않도록 주의해야 합니다. C에서 받은 `cstring`을 Nim 문자열로 안전하게 복사하려면 `$` 연산자(`let nimStr = $cStr`)를 사용하세요.

### C 호환 기본 타입 매핑

| C 타입 | Nim 타입 | 설명 |
|---|---|---|
| `char` | `cchar` | 부호 있는/없는 1바이트 문자 |
| `char*` / `const char*` | `cstring` | null 종료 C 문자열 |
| `int` / `unsigned int` | `cint` / `cuint` | 플랫폼 표준 정수 |
| `long` / `unsigned long` | `clong` / `culong` | 플랫폼 `long` 정수 |
| `long long` | `clonglong` | 64비트 이상 정수 |
| `size_t` | `csize_t` | 메모리 크기·인덱스 타입 |
| `float` / `double` | `cfloat` / `cdouble` | 단정밀도/배정밀도 부동소수 |
| `void*` | `pointer` | 타입이 없는 범용 포인터 |
| `T*` | `ptr T` | 특정 타입 `T`에 대한 비관리 포인터 |

### 동적 라이브러리(dynlib) 로딩

운영체제의 공유 라이브러리(`.so`, `.dylib`, `.dll`)에 담긴 함수를 정적 링크 없이 런타임에 불러올 때는 `dynlib` 프래그마를 사용합니다.

```nim
when defined(windows):
  const libm = "msvcrt.dll"
elif defined(macosx):
  const libm = "libm.dylib"
else:
  const libm = "libm.so.6"

proc cFloor(x: cdouble): cdouble {.importc: "floor", dynlib: libm, cdecl.}

echo "floor(3.75) = ", cFloor(3.75)
```

여기서 `{.cdecl.}`은 C의 기본 호출 규약(calling convention)을 명시한 것입니다. Windows API처럼 다른 호출 규약이 필요한 경우에는 `{.stdcall.}`을 지정합니다.

---

## 16.2 사용자 정의 C 라이브러리 컴파일 및 링크

표준 라이브러리뿐 아니라 프로젝트에 포함된 직접 작성한 `.c` 파일을 함께 컴파일하거나, 시스템에 설치된 외부 라이브러리(`-lz`, `-lsqlite3` 등)를 링크할 수도 있습니다.

### `{.compile.}`로 C 소스 직접 포함하기

다음과 같은 C 헤더(`vec2.h`)와 구현 파일(`vec2.c`)이 있다고 가정해 보겠습니다.

```c
// vec2.h
#ifndef VEC2_H
#define VEC2_H

typedef struct {
    double x;
    double y;
} Vec2;

Vec2 vec2_add(Vec2 a, Vec2 b);
double vec2_dot(const Vec2* a, const Vec2* b);

#endif
```

```c
// vec2.c
#include "vec2.h"

Vec2 vec2_add(Vec2 a, Vec2 b) {
    Vec2 result = { a.x + b.x, a.y + b.y };
    return result;
}

double vec2_dot(const Vec2* a, const Vec2* b) {
    return a->x * b->x + a->y * b->y;
}
```

이제 Nim에서 `{.compile.}`과 `{.importc, bycopy.}`를 사용해 이 C 코드를 매끄럽게 래핑할 수 있습니다.

```nim
# use_vec2.nim
{.compile: "vec2.c".}

type
  Vec2 {.importc: "Vec2", header: "vec2.h", bycopy.} = object
    x*: cdouble
    y*: cdouble

proc vec2Add(a, b: Vec2): Vec2
  {.importc: "vec2_add", header: "vec2.h", cdecl.}

proc vec2Dot(a, b: ptr Vec2): cdouble
  {.importc: "vec2_dot", header: "vec2.h", cdecl.}

# Nim다운 인터페이스(래퍼) 제공
proc `+`(a, b: Vec2): Vec2 = vec2Add(a, b)
proc dot(a, b: Vec2): float =
  var va = a
  var vb = b
  result = vec2Dot(addr va, addr vb).float

let p1 = Vec2(x: 3.0, y: 4.0)
let p2 = Vec2(x: 1.0, y: 2.0)
let sum = p1 + p2

echo "합: (", sum.x, ", ", sum.y, ")"
echo "내적: ", dot(p1, p2)
```

실행 결과:

```text
합: (4.0, 6.0)
내적: 11.0
```

여기서 `{.bycopy.}`는 C 구조체를 포인터로 넘기지 않고 **값 복사(by value)** 로 전달하라고 지시합니다. `Vec2`처럼 크기가 작은 값 타입을 C와 주고받을 때는 `{.bycopy.}`를 붙여야 ABI 불일치를 예방할 수 있습니다.

### 컴파일러·링커 플래그 전달 (`passC`, `passL`)

외부 헤더 경로가 다르거나 시스템 라이브러리를 링크해야 할 때는 `{.passC.}`와 `{.passL.}` 프래그마를 사용합니다.

```nim
{.passC: "-I./include".}
{.passL: "-L./lib -lmycodec -lm".}
```

명령줄에서 `--passC` / `--passL` 옵션으로 넘기는 것과 동일하게 동작하지만, 소스 코드 안에 선언해 두면 빌드 재현성이 훨씬 높아집니다. 플랫폼별로 분기해야 한다면 `when defined(linux):`, `when defined(windows):` 블록과 함께 작성합니다.

---

## 16.3 exportc로 Nim 함수를 C에 노출하기

반대로 **Nim으로 작성한 고성능 로직을 C, Python(`ctypes`), Rust 등에서 호출**하고 싶다면 `{.exportc, dynlib.}` 프래그마를 사용합니다.

```nim
# calc_lib.nim
proc fib(n: cint): clonglong {.exportc: "nim_fib", dynlib.} =
  if n <= 1:
    return n.clonglong
  var a: clonglong = 0
  var b: clonglong = 1
  for _ in 2..n:
    let next = a + b
    a = b
    b = next
  result = b
```

이 파일을 공유 라이브러리로 컴파일할 때는 `--app:lib --noMain` 옵션을 사용합니다.

```bash
nim c --app:lib --noMain -d:release -o:libcalc.so calc_lib.nim
```

C 코드에서 이 공유 라이브러리를 사용할 때는 Nim 런타임을 초기화하는 `NimMain()` 함수를 먼저 한 번 호출해야 합니다.

```c
// caller.c
#include <stdio.h>

extern void NimMain(void);
extern long long nim_fib(int n);

int main(void) {
    NimMain(); // 전역 변수 및 ORC 런타임 초기화 (필수)
    printf("nim_fib(10) = %lld\n", nim_fib(10));
    return 0;
}
```

> **주의**: `--noMain`으로 만든 라이브러리에서 `NimMain()`을 호출하지 않고 전역 변수나 시퀀스/문자열을 사용하는 Nim 함수를 호출하면 초기화되지 않은 메모리 접근으로 크래시가 발생할 수 있습니다. 반드시 프로그램 시작 시점에 한 번 `NimMain()`을 호출하세요.

---

## 16.4 C++ 상호운용(importcpp) 기초

Nim은 `nim cpp` 명령으로 C++ 백엔드를 사용할 수도 있습니다. 이때 `{.importcpp.}` 프래그마를 사용하면 C++ 클래스, 메서드, 생성자, 연산자까지 직접 호출할 수 있습니다.

```nim
# cpp_example.nim
# 실행: nim cpp -r cpp_example.nim
type
  CppString {.importcpp: "std::string", header: "<string>".} = object

proc initCppString(s: cstring): CppString
  {.importcpp: "std::string(@)", constructor, header: "<string>".}

proc cStr(s: CppString): cstring
  {.importcpp: "#.c_str()", header: "<string>".}

proc size(s: CppString): csize_t
  {.importcpp: "#.size()", header: "<string>".}

let s = initCppString("Hello from C++ std::string!")
echo "내용: ", $s.cStr()
echo "길이: ", s.size()
```

`importcpp` 패턴 문자열에서 사용하는 특수 기호는 직관적입니다.

- `#`: 첫 번째 인자(보통 `this` 객체)를 대입합니다.
- `@`: 나머지 인자들을 쉼표로 구분해 펼칩니다.
- `constructor`: C++ 생성자 호출 형식으로 변환합니다.

C++ 예외나 템플릿, 이름 맹글링(name mangling)이 복잡하게 얽혀 있을 때는 C++ 쪽에 얇은 `extern "C"` 래퍼를 두어 `importc`로 연결하는 방식이 유지보수에 유리한 경우도 많습니다.

---

## 16.5 꼭 알아야 할 Nim 2.x 표준 라이브러리

Nim 2.x에서는 대부분의 표준 라이브러리 모듈을 `std/` 접두사와 함께 임포트하는 것이 권장됩니다. 배터리 포함(batteries-included) 철학을 지향하므로 별도의 외부 패키지 없이도 실무에 필요한 기능을 대부분 해결할 수 있습니다.

| 모듈 | 주요 용도 | 대표 심볼 |
|---|---|---|
| `std/os` | 파일·디렉터리, 환경 변수, 실행 인자 | `fileExists`, `walkDir`, `getEnv`, `paramStr`, `commandLineParams` |
| `std/strutils` | 문자열 분리, 치환, 파싱, 포매팅 | `split`, `strip`, `join`, `replace`, `parseInt`, `parseFloat` |
| `std/strformat` | 문자열 보간(f-string 스타일) | `fmt"..."`, `&"..."` |
| `std/times` | 날짜, 시각, 경과 시간 측정 | `now`, `format`, `initDuration`, `getMonoTime` |
| `std/json` | JSON 파싱, 생성, 객체 마샬링 | `parseJson`, `%*`, `to`, `pretty` |
| `std/parseopt` | CLI 플래그·옵션 파싱 | `initOptParser`, `getopt`, `cmdLongOption` |
| `std/streams` | 파일·메모리 스트림 기반 입출력 | `newFileStream`, `readLine`, `writeLine` |
| `std/httpclient` | 동기/비동기 HTTP 클라이언트 | `newHttpClient`, `getContent`, `post` |

### `std/os`, `std/times`, `std/strformat` 활용

```nim
import std/[os, times, strformat]

let currentDir = getCurrentDir()
let timestamp = now().format("yyyy-MM-dd HH:mm:ss")
echo fmt"[{timestamp}] 작업 디렉터리: {currentDir}"

let user = getEnv("USER", getEnv("USERNAME", "anonymous"))
echo fmt"현재 사용자: {user}"

# 실행 시간 측정 (단조 시계 권장)
let start = getMonoTime()
var total = 0
for i in 1..1_000_000:
  total += i
let elapsed = getMonoTime() - start
echo fmt"합계: {total}, 소요 시간: {elapsed.inMicroseconds}µs"
```

> **참고**: 성능 측정에는 시스템 시각 변경의 영향을 받는 `now()` 대신 **단조 증가 시계(`std/monotimes`의 `getMonoTime()`)**를 사용하는 것이 정확합니다.

### `std/json`으로 구조화된 데이터 다루기

Nim의 `std/json` 모듈은 동적 `JsonNode` 조작과 정적 타입 `object`로의 자동 변환(`to`)을 모두 지원합니다.

```nim
import std/[json, strformat]

type
  AppConfig = object
    host: string
    port: int
    debug: bool
    tags: seq[string]

let raw = """
{
  "host": "127.0.0.1",
  "port": 8080,
  "debug": true,
  "tags": ["api", "nim", "v2"]
}
"""

let node = parseJson(raw)
let cfg = node.to(AppConfig)
echo fmt"서버 주소: {cfg.host}:{cfg.port} (debug={cfg.debug})"
echo "태그 목록: ", cfg.tags

# %* 매크로로 간편하게 JSON 생성
let response = %*{
  "status": "ok",
  "version": "2.0",
  "items": [1, 2, 3]
}
echo response.pretty()
```

### `std/parseopt`로 CLI 인자 파싱하기

실전 CLI 도구를 만들 때는 `paramStr`을 직접 인덱싱하기보다 `std/parseopt`를 쓰는 것이 훨씬 깔끔합니다.

```nim
import std/[parseopt, strformat]

var
  inputFile = ""
  verbose = false
  limit = 10

var parser = initOptParser()
for kind, key, val in parser.getopt():
  case kind
  of cmdArgument:
    inputFile = key
  of cmdLongOption, cmdShortOption:
    case key
    of "v", "verbose":
      verbose = true
    of "n", "limit":
      limit = if val.len > 0: val.parseInt() else: 10
    else:
      echo fmt"알 수 없는 옵션: {key}"
  of cmdEnd:
    break

echo fmt"파일='{inputFile}', verbose={verbose}, limit={limit}"
```

`--limit:25 -v access.log`처럼 실행하면 긴 옵션, 짧은 옵션, 위치 인자가 모두 일관되게 파싱됩니다.

---

## 16.6 실전 예제: C 라이브러리와 표준 라이브러리 결합하기

마지막으로 C 표준 `<math.h>` 함수를 래핑한 뒤, 결과를 `std/json`과 `std/strformat`으로 직렬화하는 작은 예제를 살펴보겠습니다.

```nim
import std/[json, strformat]

proc cHypot(x, y: cdouble): cdouble
  {.importc: "hypot", header: "<math.h>".}

type
  Point = object
    name: string
    x: float
    y: float

proc distanceFromOrigin(p: Point): float =
  cHypot(p.x.cdouble, p.y.cdouble).float

let points = @[
  Point(name: "A", x: 3.0, y: 4.0),
  Point(name: "B", x: 5.0, y: 12.0),
  Point(name: "C", x: 8.0, y: 15.0)
]

var results = newJArray()
for p in points:
  let d = p.distanceFromOrigin()
  echo fmt"{p.name}({p.x}, {p.y}) -> 거리: {d:.2f}"
  results.add(%*{"name": p.name, "distance": d})

echo "\nJSON 출력:"
echo results.pretty()
```

이처럼 저수준 계산은 검증된 C 함수에 위임하고, 데이터 구조·JSON 직렬화·CLI 인터페이스는 읽기 쉬운 Nim 표준 라이브러리로 구성하는 패턴이 실무에서 매우 자주 사용됩니다.

---

## 요약

- Nim은 C/C++로 컴파일되므로 `{.importc.}`와 `{.header.}`만으로 별도의 FFI 오버헤드 없이 C 함수를 직접 호출할 수 있습니다.
- C와 데이터를 주고받을 때는 `cint`, `cdouble`, `cstring`, `csize_t`, `ptr T` 같은 C 호환 타입을 사용하고, 값으로 전달되는 구조체에는 `{.bycopy.}`를 붙입니다.
- 직접 작성한 C 파일은 `{.compile.}`로 함께 빌드하고, 외부 헤더/라이브러리 경로는 `{.passC.}`, `{.passL.}`로 지정합니다.
- `{.exportc, dynlib.}`과 `--app:lib --noMain` 옵션을 쓰면 Nim 함수를 공유 라이브러리로 배포할 수 있으며, C 쪽에서 사용 전 반드시 `NimMain()`을 호출해야 합니다.
- `nim cpp`와 `{.importcpp.}`를 사용하면 C++ 클래스와 메서드도 직접 연동할 수 있습니다.
- Nim 2.x의 `std/os`, `std/strutils`, `std/strformat`, `std/times`, `std/json`, `std/parseopt`, `std/streams`, `std/httpclient`를 활용하면 외부 의존성 없이 대부분의 실무 작업을 빠르게 처리할 수 있습니다.

---

## 연습문제

1. `<stdlib.h>`의 `abs` 또는 `<math.h>`의 `pow` 함수를 `{.importc.}`로 불러와 Nim 래퍼 프로시저(`myPow(base, exp: float): float`)를 작성해 보세요.
2. 두 정수의 최대공약수(GCD)를 계산하는 `gcd.c` 파일을 만들고, `{.compile.}` 프래그마를 이용해 Nim 프로그램에서 호출하는 예제를 구현해 보세요.
3. `exportc`를 사용해 문자열의 대문자 개수를 세는 Nim 함수를 공유 라이브러리로 컴파일하고, 간단한 C `main()` 프로그램에서 `NimMain()` 호출 후 실행해 보세요.
4. `std/json`을 이용해 사용자 목록(`name`, `email`, `active`)이 담긴 JSON 문자열을 파싱하고, `active == true`인 사용자의 이름만 정렬해서 출력하는 프로그램을 작성해 보세요.
5. `std/os`의 `walkDir`와 `std/strformat`을 조합하여 특정 디렉터리 내 `.nim` 파일들의 목록과 파일 크기를 보기 좋게 출력하는 미니 유틸리티를 만들어 보세요.

---

📖 [◀ 이전: 15장. 매크로(macro)와 AST 변환 기초](ch15-매크로와AST.md) | [목차](00-목차.md) | [다음: 17장. 비동기(asyncdispatch), unittest와 nimble 배포 ▶](ch17-비동기테스트와배포.md)
