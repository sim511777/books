# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 고속 로그 파서 CLI 도구](ch18-실전프로젝트로그파서CLI.md) | [목차](00-목차.md)

---

이 부록은 Nim 2.x를 실무에서 사용할 때 빠르게 찾아볼 수 있도록 핵심 문법 치트시트, 다른 언어(Python, C, Zig)와의 비교, 주요 프래그마와 컴파일러 옵션 요약, 추천 참고 자료를 한곳에 정리한 레퍼런스입니다.

---

## A.1 Nim 2.x 문법 치트시트

### 변수와 상수

```nim
let name = "Nim"          # 불변 변수 (런타임에 1회 대입 가능)
var count = 0             # 가변 변수
const MaxSize = 1024      # 컴파일 타임 상수
```

### 제어문과 반복문

```nim
# if / elif / else (표현식으로 값 반환 가능)
let label = if count == 0: "없음"
            elif count < 10: "적음"
            else: "많음"

# case 문 (모든 분기를 빠짐없이 처리해야 함)
case count
of 0: echo "zero"
of 1..5: echo "small"
else: echo "large"

# 반복문
for i in 0 ..< 5:         # 0, 1, 2, 3, 4
  echo i
for idx, item in @["a", "b", "c"]:
  echo idx, ": ", item
```

### 프로시저, `func`와 UFCS

```nim
proc add(a, b: int): int =
  a + b                   # 마지막 표현식이 암시적 반환값

func pureDouble(x: int): int =
  x * 2                   # 부수 효과 금지 ({.noSideEffect.})

# UFCS (Uniform Function Call Syntax)
let r = 3.add(4).pureDouble()   # pureDouble(add(3, 4)) == 14
```

### 컬렉션

```nim
let arr: array[3, int] = [1, 2, 3]          # 고정 크기 배열 (스택)
var s: seq[string] = @["nim", "2.x"]        # 가변 시퀀스 (힙)
s.add("fast")

import std/[tables, sets]
var t = {"a": 1, "b": 2}.toTable            # 해시 테이블
var hs = toHashSet([1, 2, 3])               # 집합
```

### 타입 정의 (`object`, `ref object`, `enum`, `distinct`)

```nim
type
  Color = enum
    colRed, colGreen, colBlue

  Meters = distinct float                   # 단위가 다른 실수 구분

  Point = object                            # 값 타입 (스택)
    x*, y*: float                           # * 붙이면 외부 모듈 공개

  Node = ref object                         # 참조 타입 (ORC 관리)
    value: int
    next: Node

  ShapeKind = enum
    skCircle, skRect

  Shape = object                            # 케이스 오브젝트 (Variant Object)
    case kind: ShapeKind
    of skCircle:
      radius: float
    of skRect:
      width, height: float
```

### 제네릭, 이터레이터와 에러 처리

```nim
import std/options

proc firstItem[T](items: openArray[T]): Option[T] =
  if items.len > 0: some(items[0]) else: none(T)

iterator countdown(n: int): int =
  for i in countdown(n, 1, 1):
    yield i

try:
  raise newException(ValueError, "잘못된 입력")
except ValueError as e:
  echo "에러: ", e.msg
finally:
  echo "정리 작업"
```

---

## A.2 Python / C / Zig ↔ Nim 비교

| 항목 | Python | C | Zig | Nim 2.x |
|---|---|---|---|---|
| **실행 방식** | 인터프리터 (바이트코드) | 네이티브 컴파일 | 네이티브 컴파일 | C/C++/JS 거쳐 네이티브 컴파일 |
| **문법 스타일** | 들여쓰기, 간결함 | 중괄호, 저수준 | 중괄호, 명시적 | 들여쓰기, Python처럼 간결 |
| **타입 시스템** | 동적 타입 (+ 타입 힌트) | 정적 약한 타입 | 정적 강한 타입 | 정적 강한 타입 + 타입 추론 |
| **메모리 관리** | 참조 카운팅 + GC | 수동 (`malloc`/`free`) | 수동 (Allocator 명시) | 기본 **ORC** (결정적 참조 카운팅 + 사이클 수집), 수동도 가능 |
| **제네릭** | 런타임 동적 / typing | 매크로 / `_Generic` | `comptime` 타입 인자 | 강력한 정적 제네릭 + `concept` |
| **메타프로그래밍** | 런타임 리플렉션·데코레이터 | 전처리기 매크로 | `comptime` 코드 생성 | **템플릿 + 위생적 AST 매크로** |
| **C 상호운용** | `ctypes` / C 확장 필요 | 기본 (동일 언어) | `@cImport`로 직접 | `importc`로 **오버헤드 없이 직접** |
| **비동기/동시성** | `asyncio` | OS 스레드 / 외부 라이브러리 | async(진화 중) / 스레드 | `std/asyncdispatch` / 스레드 |
| **대표 활용** | 데이터·웹·스크립팅 | OS·임베디드·고성능 엔진 | 시스템·저수준 도구 | CLI·게임·시스템·백엔드·고속 스크립트 |

### 간단한 코드 비교: 짝수 제곱의 합

**Python**

```python
total = sum(x * x for x in range(1, 11) if x % 2 == 0)
print(total)
```

**C**

```c
#include <stdio.h>
int main(void) {
    int total = 0;
    for (int x = 1; x <= 10; x++) {
        if (x % 2 == 0) total += x * x;
    }
    printf("%d\n", total);
    return 0;
}
```

**Nim**

```nim
import std/sequtils

let total = (1..10).toSeq.filterIt(it mod 2 == 0).mapIt(it * it).foldl(a + b)
echo total
```

Nim은 Python처럼 표현력 있는 코드를 작성하면서도, 컴파일 결과물은 C에 준하는 속도로 실행됩니다.

---

## A.3 주요 프래그마(`{. ... .}`) 요약

프래그마는 Nim 컴파일러에 추가 지시나 메타데이터를 전달하는 문법입니다.

### C/C++ 상호운용

| 프래그마 | 설명 |
|---|---|
| `{.importc.}` / `{.importc: "name".}` | 외부 C 함수·변수·타입을 가져옴 |
| `{.importcpp: "pattern".}` | 외부 C++ 클래스·메서드·생성자를 가져옴 |
| `{.exportc.}` / `{.exportc: "name".}` | Nim 심볼을 C에서 부를 수 있도록 이름 그대로 노출 |
| `{.header: "<foo.h>".}` | 생성된 C 코드에 `#include` 추가 |
| `{.dynlib: "libfoo.so".}` | 런타임에 동적 라이브러리에서 심볼 로드 |
| `{.compile: "foo.c".}` | 지정한 C/C++ 소스를 함께 컴파일·링크 |
| `{.passC: "...".}` / `{.passL: "...".}` | C 컴파일러 / 링커 플래그 전달 |
| `{.cdecl.}` / `{.stdcall.}` | 함수 호출 규약 지정 |
| `{.bycopy.}` / `{.byref.}` | 구조체를 값 복사 / 참조로 전달 |
| `{.packed.}` | 구조체 필드 패딩 제거 |
| `{.nodecl.}` | C 코드에 별도 선언을 생성하지 않음 |

### 안전성·효과(Effect)·동시성

| 프래그마 | 설명 |
|---|---|
| `{.noSideEffect.}` | 전역 상태 변경 등 부수 효과 금지 (`func`와 동일) |
| `{.raises: [IOError].}` | 프로시저가 던질 수 있는 예외 타입 제한 |
| `{.tags: [RootEffect].}` | 이펙트 태그 추적 |
| `{.gcsafe.}` | 스레드 간 공유 가능한 안전한 프로시저임을 보장 |
| `{.async.}` | 비동기 프로시저로 변환 (`Future[T]` 반환, `await` 허용) |
| `{.thread.}` | 스레드 진입점 프로시저 표시 |
| `{.global.}` | 프로시저 내부 지역 변수를 전역 수명으로 유지 |

### 컴파일러·성능·스타일

| 프래그마 | 설명 |
|---|---|
| `{.inline.}` | 호출 오버헤드를 줄이도록 인라인 전개 힌트 |
| `{.pure.}` | `enum` 접근 시 타입 접두사를 필수로 강제 |
| `{.discardable.}` | 반환값을 `discard` 없이 버려도 경고하지 않음 |
| `{.deprecated: "메시지".}` | 사용 중단 예정임을 경고로 표시 |
| `{.used.}` | 사용하지 않는 심볼 경고를 억제 |
| `{.compileTime.}` | 컴파일 타임 전용 변수·프로시저 표시 |
| `{.push ... .}` / `{.pop.}` | 블록 범위에 프래그마를 일괄 적용·해제 |
| `{.hint[Name]: off.}` / `{.warning[Name]: off.}` | 특정 힌트·경고 제어 |
| `{.emit: "C code".}` | 생성된 C 코드에 원시 C 문장 삽입(최후의 수단) |

---

## A.4 컴파일러 명령줄 옵션 요약

| 명령 / 옵션 | 설명 |
|---|---|
| `nim c file.nim` | C 백엔드로 컴파일 |
| `nim cpp file.nim` | C++ 백엔드로 컴파일 |
| `nim c -r file.nim` | 컴파일 후 즉시 실행 (`run`) |
| `nim check file.nim` | 코드 생성 없이 문법·타입 검사만 빠르게 수행 |
| `nim doc file.nim` | 소스 주석(`##`)을 기반으로 HTML 문서 생성 |
| `-d:release` | 릴리스 최적화 활성화(기본 안전 검사 유지) |
| `-d:danger` | 모든 런타임 안전 검사 제거(최고 속도, 주의 필요) |
| `--opt:speed` / `--opt:size` | 속도 우선 / 바이너리 크기 우선 최적화 |
| `--mm:orc` / `--mm:arc` | 메모리 관리 모델 선택(Nim 2.x 기본값: `orc`) |
| `--app:lib --noMain` | 공유 라이브러리(`.so`/`.dll`/`.dylib`) 빌드 |
| `-o:path/to/out` | 출력 실행 파일 경로 지정 |
| `--hints:off` / `--warnings:off` | 힌트·경고 메시지 숨기기 |
| `--path:"dir"` | 모듈 검색 경로 추가 |
| `--os:windows --cpu:amd64` | 크로스 컴파일 대상 OS·아키텍처 지정 |

---

## A.5 추천 참고 자료와 커뮤니티

- **Nim 공식 웹사이트**: `https://nim-lang.org/` — 최신 릴리스 노트, 설치 안내, 공식 문서 진입점
- **Nim Manual (언어 명세)**: `https://nim-lang.org/docs/manual.html` — 문법, 타입 시스템, 프래그마의 가장 정확한 기준 문서
- **Nim Standard Library API**: `https://nim-lang.org/docs/lib.html` — 모든 `std/` 모듈 레퍼런스
- **Nim by Example**: `https://nim-by-example.github.io/` — 짧은 예제로 문법을 빠르게 복습하기 좋은 가이드
- **Nimble 패키지 디렉터리**: `https://nimble.directory/` — 커뮤니티 라이브러리 검색
- **Awesome Nim**: `https://github.com/ringabout/awesome-nim` — 웹, 게임, CLI, 데이터 처리 분야별 추천 라이브러리 모음
- **Nim Forum**: `https://forum.nim-lang.org/` — 질문과 설계 토론이 활발한 공식 커뮤니티

이것으로 **『Nim 기초부터 응용까지』**를 마칩니다. 작은 CLI 도구나 스크립트부터 시작해 `std/` 라이브러리, 매크로, C 상호운용을 하나씩 적용해 보시면 Nim만의 간결함과 성능의 조화를 금세 체감하실 수 있을 것입니다.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 고속 로그 파서 CLI 도구](ch18-실전프로젝트로그파서CLI.md) | [목차](00-목차.md)
