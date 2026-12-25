# 2장. WAT 텍스트 형식과 스택 머신

[◀ 이전: 1장 WebAssembly 개요와 아키텍처](ch01-WebAssembly개요와아키텍처.md) | [📖 목차](00-목차.md) | [다음: 3장 선형 메모리와 타입, 제어 흐름 ▶](ch03-선형메모리와타입_제어흐름.md)

---

## 2.1 왜 WAT를 배워야 할까?

실무에서는 대부분의 코드를 Rust나 C++로 작성하고 컴파일합니다. 그런데도 **WAT(WebAssembly Text Format, 확장자 `.wat`)**를 이해해야 하는 이유는 분명합니다.

- 컴파일된 `.wasm` 바이너리를 역어셈블해 **최적화 결과나 병목 원인을 직접 확인**할 수 있습니다.
- `wasm-bindgen`이나 `emcc`가 만든 Import/Export 시그니처와 메모리 레이아웃을 **정확히 디버깅**할 수 있습니다.
- 브라우저 DevTools의 Sources 패널에서 브레이크포인트를 걸면 바로 WAT 형태의 코드가 표시됩니다.

WAT는 `.wasm` 바이너리와 **1:1로 정확히 대응되는 사람이 읽을 수 있는 텍스트 표현**입니다.

---

## 2.2 WABT 도구 준비하기

WAT를 `.wasm` 바이너리로 변환하거나(`wat2wasm`), 반대로 바이너리를 텍스트로 풀어보는(`wasm2wat`) 데는 **WABT(The WebAssembly Binary Toolkit)**가 표준처럼 쓰입니다.

```bash
# macOS (Homebrew)
brew install wabt

# Ubuntu / Debian
sudo apt update && sudo apt install -y wabt

# Windows (winget 또는 Chocolatey)
winget install WebAssembly.wabt
```

설치 후 자주 사용하는 명령어는 다음과 같습니다.

| 명령어 | 역할 |
| --- | --- |
| `wat2wasm` | `.wat` 텍스트 파일을 `.wasm` 바이너리로 어셈블 |
| `wasm2wat` | `.wasm` 바이너리를 `.wat` 텍스트 형식으로 역어셈블 |
| `wasm-objdump` | `.wasm` 바이너리의 섹션 헤더, Import/Export 목록, 디스어셈블 출력 |
| `wasm-validate` | 바이너리의 타입 안전성과 구조적 유효성 검사 |

---

## 2.3 S-표현식(S-expression) 기본 문법

WAT는 Lisp 계열에서 익숙한 **S-표현식(괄호 트리 구조)**으로 작성됩니다. 모든 요소는 `(키워드 내용...)` 형태를 따릅니다.

```wat
;; 한 줄 주석입니다.
(; 블록 주석도
   지원합니다. ;)

(module
  ;; 모듈 내부에 함수, 메모리, Import, Export 등을 배치합니다.
  (func (export "add") (param $a i32) (param $b i32) (result i32)
    local.get $a
    local.get $b
    i32.add
  )
)
```

위 코드는 **플랫(flat) 명령어 나열 형식**입니다. WAT는 같은 로직을 함수 호출처럼 중첩한 **폴디드(folded) 형식**으로도 쓸 수 있습니다.

```wat
(module
  (func (export "add") (param $a i32) (param $b i32) (result i32)
    (i32.add
      (local.get $a)
      (local.get $b)
    )
  )
)
```

두 형식은 `wat2wasm`으로 컴파일하면 **완전히 동일한 바이트코드**를 만들어 냅니다. 입문 단계에서는 중첩 구조로 의미가 한눈에 들어오는 폴디드 형식이 편하고, 실제 실행 순서를 따라갈 때는 플랫 형식이 스택의 변화를 직관적으로 보여줍니다.

---

## 2.4 WebAssembly의 기본 값 타입

WebAssembly Core 2.0은 간결하고 명확한 기본 숫자 타입과 SIMD 벡터 타입을 제공합니다.

| 타입 | 비트 폭 | 설명 | 비고 |
| --- | --- | --- | --- |
| `i32` | 32비트 | 정수 | 부호 없음/있음 구분 없음 (연산자가 결정: `i32.div_s` vs `i32.div_u`) |
| `i64` | 64비트 | 정수 | JS와 주고받을 때는 `BigInt`로 매핑됨 |
| `f32` | 32비트 | IEEE 754 단정밀도 부동소수점 | 그래픽/오디오/ML 연산에 자주 사용 |
| `f64` | 64비트 | IEEE 754 배정밀도 부동소수점 | JS의 `number` 타입과 동일 |
| `v128` | 128비트 | SIMD 벡터 타입 | 13장에서 상세히 다룸 |
| `funcref` / `externref` | 불투명 참조 | 함수 참조 / 호스트 객체 참조 | GC/바인딩 연동용 |

> **핵심 포인트**: WebAssembly의 정수 타입(`i32`, `i64`)에는 자체적인 "부호 있음/없음" 속성이 없습니다. 같은 32비트 비트 패턴을 `i32.lt_s`(부호 있는 비교)로 다루면 음수로, `i32.lt_u`(부호 없는 비교)로 다루면 큰 양수로 해석합니다.

---

## 2.5 가상 스택 머신(Stack Machine) 동작 원리

WebAssembly는 레지스터 머신(x86, ARM)이 아니라 **가상 스택 머신**으로 정의되어 있습니다. 대부분의 명령어는 피연산자를 **값 스택(value stack)**에서 꺼내(pop) 연산한 뒤 결과를 다시 스택에 넣습니다(push).

예를 들어 `(a + b) * c`를 계산하는 함수의 스택 변화를 단계별로 추적해 보겠습니다.

```wat
(module
  (func (export "add_and_mul") (param $a i32) (param $b i32) (param $c i32) (result i32)
    local.get $a    ;; 스택: [a]
    local.get $b    ;; 스택: [a, b]
    i32.add         ;; pop b, a -> push (a + b)   스택: [a+b]
    local.get $c    ;; 스택: [a+b, c]
    i32.mul         ;; pop c, (a+b) -> push (a+b)*c  스택: [(a+b)*c]
  )
)
```

`$a = 3`, `$b = 4`, `$c = 5`로 호출하면 스택 상태는 다음과 같이 변합니다.

| 단계 | 실행 명령어 | 스택 상태 (아래 → 위) |
| --- | --- | --- |
| 0 | (함수 진입) | `[]` |
| 1 | `local.get $a` | `[3]` |
| 2 | `local.get $b` | `[3, 4]` |
| 3 | `i32.add` | `[7]` |
| 4 | `local.get $c` | `[7, 5]` |
| 5 | `i32.mul` | `[35]` |
| 6 | (함수 종료) | 반환값 `35` (`result i32`와 정확히 일치) |

함수가 끝날 때 스택에 남아 있는 값의 개수와 타입은 반드시 함수 시그니처의 `(result ...)`와 정확히 일치해야 합니다. 하나라도 더 남아 있거나 타입이 다르면 `wat2wasm` 검증 단계에서 즉시 오류가 발생합니다.

> **참고**: 명세는 스택 머신이지만, 실제 브라우저 엔진(V8 등)은 이 바이트코드를 **실제 CPU의 레지스터 머신 코드로 컴파일**합니다. 스택 머신은 바이너리 크기를 줄이고 검증을 단순하게 만드는 *전달 형식*일 뿐, 런타임에 진짜 스택에 매번 push/pop하며 느리게 도는 것이 아닙니다.

---

## 2.6 지역 변수, 전역 변수, Import와 Export

### 지역 변수 (`local`)
함수 내부의 매개변수(`param`)와 지역 변수(`local`)는 모두 같은 인덱스 공간을 공유합니다. `local.get`으로 읽고, `local.set`으로 덮어쓰며, `local.tee`는 값을 스택에 남긴 채로 지역 변수에도 저장합니다.

```wat
(func (export "square_plus_one") (param $x i32) (result i32)
  (local $sq i32)         ;; 기본값 0으로 자동 초기화됨
  local.get $x
  local.get $x
  i32.mul
  local.tee $sq           ;; $sq에 저장하면서 스택 위에도 유지
  i32.const 1
  i32.add
)
```

### 전역 변수 (`global`)
모듈 수준에서 상태를 유지하려면 `global`을 선언합니다. 변경 가능한 전역 변수는 `(mut 타입)`으로 감쌉니다.

```wat
(global $counter (mut i32) (i32.const 0))

(func (export "next_id") (result i32)
  global.get $counter
  i32.const 1
  i32.add
  global.set $counter
  global.get $counter
)
```

### Import와 Export
WebAssembly 모듈은 외부 함수를 `import`로 받아와 `call`로 호출하고, 내부 함수를 `export`로 외부에 공개합니다. 아래의 완전한 `counter.wat` 예제를 살펴보겠습니다.

```wat
;; counter.wat
(module
  ;; 1. Import 섹션은 반드시 함수 정의보다 먼저 작성해야 합니다.
  (import "env" "log" (func $log (param i32)))

  ;; 2. 변경 가능한 전역 변수 선언
  (global $count (mut i32) (i32.const 0))

  ;; 3. 내부 헬퍼 함수 (외부에 노출되지 않음)
  (func $add_one (result i32)
    global.get $count
    i32.const 1
    i32.add
    global.set $count
    global.get $count
  )

  ;; 4. 외부로 공개할 함수
  (func (export "increment_and_log") (result i32)
    (local $new_val i32)
    call $add_one
    local.tee $new_val
    call $log
    local.get $new_val
  )
)
```

---

## 2.7 실습: `wat2wasm`으로 컴파일하고 Node.js에서 실행하기

방금 작성한 `counter.wat`을 `.wasm`으로 변환하고 Node.js로 실행해 보겠습니다.

```bash
# WAT -> WASM 변환
wat2wasm counter.wat -o counter.wasm

# 바이너리 섹션 구조 확인
wasm-objdump -x counter.wasm
```

`wasm-objdump -x counter.wasm` 출력 예시:

```text
counter.wasm:   file format wasm 0x1

Section Details:

Type[2]:
 - type[0] (i32) -> nil
 - type[1] () -> i32
Import[1]:
 - func[0] sig=0 <env.log> <- env.log
Function[2]:
 - func[1] sig=1
 - func[2] sig=1
Global[1]:
 - global[0] i32 mutable=1 - init i32=0
Export[1]:
 - func[2] -> "increment_and_log"
Code[2]:
 - func[1] size=10
 - func[2] size=11
```

`counter.wat`에서 사용한 `$log`, `$count`, `$add_one` 같은 사람이 읽기 쉬운 이름이 바이너리에서는 `func[0]`, `global[0]`, `func[1]` 같은 정수 인덱스로 바뀐 것을 확인할 수 있습니다.

이제 Node.js 스크립트로 실행해 봅니다.

```javascript
// run-counter.mjs
import { readFile } from "node:fs/promises";

const wasmBytes = await readFile("./counter.wasm");

const imports = {
  env: {
    log: (value) => console.log(`[JS에서 수신] 현재 카운트: ${value}`),
  },
};

const { instance } = await WebAssembly.instantiate(wasmBytes, imports);

console.log("반환값 1:", instance.exports.increment_and_log());
console.log("반환값 2:", instance.exports.increment_and_log());
console.log("반환값 3:", instance.exports.increment_and_log());
```

실행 결과:

```text
[JS에서 수신] 현재 카운트: 1
반환값 1: 1
[JS에서 수신] 현재 카운트: 2
반환값 2: 2
[JS에서 수신] 현재 카운트: 3
반환값 3: 3
```

---

## 2.8 자주 발생하는 WAT 오류

1. **Import 순서 위반**: WAT에서 `(import ...)`는 반드시 모듈 내부의 `(func ...)`, `(global ...)`, `(memory ...)`, `(table ...)` 정의보다 먼저 나와야 합니다.
2. **타입 불일치**: `i32`와 `i64`는 암묵적 형 변환이 전혀 일어나지 않습니다. `i64.extend_i32_s`나 `i32.wrap_i64` 같은 명시적 변환 명령어를 써야 합니다.
3. **스택 잔여 값 오류**: `call $log`처럼 반환값이 없는 함수는 스택을 소비하지만, 반환값이 있는 함수를 호출해 결과를 사용하지 않을 때는 반드시 `drop` 명령어로 스택에서 제거해야 합니다.

---

## 요약

- WAT는 `.wasm` 바이너리와 1:1 대응하는 S-표현식 기반 텍스트 형식으로, 역어셈블과 디버깅의 핵심 도구입니다.
- WebAssembly는 `i32`, `i64`, `f32`, `f64`, `v128` 및 참조 타입을 제공하는 정적 타입 가상 스택 머신입니다.
- 모든 `import` 선언은 모듈 정의보다 앞에 위치해야 하며, 함수 종료 시 스택의 값 개수·타입은 시그니처의 `result`와 정확히 일치해야 합니다.
- `wat2wasm`, `wasm2wat`, `wasm-objdump`를 통해 텍스트와 바이너리를 자유롭게 오가며 모듈 내부를 검증할 수 있습니다.

---

## 연습문제

1. 두 개의 `i32` 매개변수 `$a`, `$b`를 받아 `($a * $a) + ($b * $b)`를 반환하는 `sum_of_squares` 함수를 WAT(플랫 형식)로 작성하고, `wat2wasm`으로 컴파일해 보세요.
2. `counter.wat`에 카운터를 0으로 초기화하는 `reset` 함수를 추가하고, `export`하여 Node.js에서 동작을 확인해 보세요.
3. `counter.wasm`을 `wasm2wat counter.wasm`으로 다시 역어셈블했을 때 원본 `counter.wat`과 어떤 부분이 달라졌는지(변수명, 타입 섹션 표현 등) 비교해 보세요.
4. `f64` 두 개를 받아 평균을 반환하는 `avg` 함수를 작성해 보고, `i32.const 2` 대신 왜 `f64.const 2.0`을 써야 하는지 타입 시스템 관점에서 설명해 보세요.

---

[◀ 이전: 1장 WebAssembly 개요와 아키텍처](ch01-WebAssembly개요와아키텍처.md) | [📖 목차](00-목차.md) | [다음: 3장 선형 메모리와 타입, 제어 흐름 ▶](ch03-선형메모리와타입_제어흐름.md)
