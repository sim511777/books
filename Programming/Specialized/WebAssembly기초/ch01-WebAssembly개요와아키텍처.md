# 1장. WebAssembly 개요와 아키텍처

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장 WAT 텍스트 형식과 스택 머신 ▶](ch02-WAT텍스트형식과스택머신.md)

---

## 1.1 WebAssembly란 무엇인가?

**WebAssembly(줄여서 WASM)**는 최신 웹 브라우저와 서버·엣지 런타임에서 네이티브에 가까운 속도로 실행할 수 있도록 설계된 **이식 가능한 저수준 바이너리 명령어 형식(binary instruction format)**입니다. W3C(World Wide Web Consortium)가 HTML, CSS, JavaScript에 이은 **네 번째 공식 웹 언어**로 표준화했으며, 2019년 12월 Core 1.0 권고안에 이어 2022년 이후 SIMD, Bulk Memory, Reference Types 등을 포함한 Core 2.0 사양이 주요 브라우저와 런타임에 폭넓게 구현되어 있습니다.

많은 입문자가 WebAssembly를 "JavaScript를 대체하는 새로운 프로그래밍 언어"로 오해하곤 합니다. 하지만 실제로 WebAssembly는 사람이 직접 손으로 길게 작성하는 언어가 아니라, **Rust, C, C++, Go, Zig, C# 같은 언어가 컴파일되는 타깃(compilation target)**입니다.

### 탄생 배경: asm.js에서 WebAssembly로

웹에서 고성능 연산을 수행하려는 시도는 2013년 Mozilla가 제안한 **asm.js**에서 본격화되었습니다. asm.js는 JavaScript의 엄격한 부분 집합을 이용해 `x | 0` 같은 비트 연산 힌트로 변수 타입을 고정함으로써 JIT 컴파일러가 예측 가능한 기계어를 생성하게 만든 기법이었습니다.

하지만 asm.js는 근본적인 한계를 안고 있었습니다.

1. **파싱 비용**: 여전히 거대한 JavaScript 텍스트 소스를 다운로드하고 구문 분석(Parsing)해야 했습니다.
2. **표현력 제약**: 64비트 정수(`i64`), 정밀한 부동소수점 비트 연산, SIMD 벡터 명령어를 JS 문법으로 우회해야 했습니다.
3. **GC 및 동적 타입 엔진 의존**: 본질적으로 동적 언어 엔진 위에서 동작하므로 성능 편차가 발생했습니다.

WebAssembly는 이러한 한계를 해결하기 위해 처음부터 **바이너리 형식**으로 설계되었습니다. 텍스트 파싱 대신 스트리밍 디코딩과 즉각적인 JIT/AOT 컴파일이 가능하며, 컴팩트한 크기로 네트워크 전송 비용도 크게 줄일 수 있습니다.

---

## 1.2 JavaScript를 대체하는 것이 아니라 보완하는 기술

브라우저 환경에서 WebAssembly와 JavaScript는 경쟁 관계가 아니라 **서로 다른 강점을 가진 협업 파트너**입니다.

| 구분 | JavaScript | WebAssembly |
| --- | --- | --- |
| **주요 역할** | UI 렌더링, DOM 제어, 이벤트 처리, 비동기 워크플로우, 비즈니스 로직 | CPU 집약적 연산, 이미지/영상/오디오 처리, 암호화, 물리 엔진, 기존 C/C++/Rust 라이브러리 재사용 |
| **전달 형식** | 텍스트 소스 (`.js`) | 컴팩트한 바이너리 (`.wasm`) |
| **타입 시스템** | 동적 타입 | 정적 타입 (`i32`, `i64`, `f32`, `f64`, `v128`, 참조 타입) |
| **메모리 관리** | 자동 가비지 컬렉션(GC) | 선형 메모리(수동 관리; WasmGC 확장 지원 중) |
| **성능 특성** | 워밍업(JIT 최적화) 후 빠르나 GC 일시 중지 발생 가능 | 일관되고 예측 가능한 실행 속도(낮은 테일 레이턴시) |
| **웹 API 접근** | DOM, Fetch, WebGL 등 직접 접근 | 호스트가 Import로 제공한 함수를 통해 간접 접근 |

### 언제 WebAssembly를 도입해야 할까?

실무에서 무조건 모든 로직을 WASM으로 옮기면 오히려 느려지거나 유지보수 비용만 커질 수 있습니다.

- **WASM이 빛나는 경우**
  - 수백만 픽셀을 순회하는 이미지 필터링, 압축/해제(WebP, AVIF, Zstd), PDF 렌더링
  - 실시간 오디오 DSP(AudioWorklet), 비디오 트랜스코딩(FFmpeg 포팅)
  - 3D CAD, 게임 물리 엔진, GIS 지도 타일 연산, 암호화/해싱, SQLite 같은 내장 DB
  - 여러 언어/플랫폼(iOS, Android, Desktop, Web, Edge)에서 동일한 핵심 알고리즘 코드를 공유해야 할 때
- **JavaScript가 더 나은 경우**
  - 일반적인 웹 폼 검증, REST API 호출, 상태 관리, 대량의 DOM 노드 생성·수정
  - 한 번의 호출당 연산량이 매우 작은 함수를 수십만 번 JS ↔ WASM 경계 너머로 왕복 호출해야 하는 경우

> **주의**: JS와 WASM 경계를 넘나드는 호출(boundary crossing)과 문자열 변환에는 오버헤드가 따릅니다. 핵심 원칙은 **"경계는 드물게, 한 번 들어오면 큰 단위의 연산을 오래 수행한다"**입니다.

---

## 1.3 전체 컴파일 및 실행 아키텍처

WebAssembly 모듈이 개발자의 소스 코드에서 출발해 브라우저나 엣지 런타임에서 실행되기까지의 전체 흐름은 아래와 같습니다.

![WebAssembly 컴파일 및 실행 아키텍처](images/wasm-architecture.svg)

각 단계의 역할을 구체적으로 살펴보겠습니다.

### 1) 소스 코드 (Source Code)
가장 성숙한 1군 생태계는 **Rust**와 **C/C++**입니다. 두 언어 모두 가비지 컬렉터(GC) 런타임을 내장할 필요가 없어 `.wasm` 바이너리가 작고 예측 가능한 성능을 냅니다. 이 외에도 Go(특히 TinyGo), Zig, AssemblyScript(TypeScript 유사 문법), Kotlin/Wasm, .NET(Blazor) 등 다양한 언어가 WASM 타깃을 지원합니다.

### 2) 컴파일러 툴체인 (Compiler Toolchain)
Rust(`rustc`)와 C/C++(`clang` / Emscripten)는 모두 **LLVM 백엔드**를 통해 `wasm32` 가상 명령어 집합을 타깃으로 코드를 생성합니다.
- **Rust 생태계**: `rustc` + `wasm32-unknown-unknown` + `wasm-bindgen` / `wasm-pack`
- **C/C++ 생태계**: `Emscripten (emcc)` + `Embind` (또는 순수 `clang --target=wasm32`)
- **후처리 최적화**: Binaryen 툴킷의 `wasm-opt`로 죽은 코드 제거, 명령어 축소, 인라이닝 수행

### 3) `.wasm` 바이너리 모듈
컴파일 산출물인 `.wasm` 파일은 특정 CPU(x86_64, ARM64) 기계어가 아닌 **플랫폼 중립적 중간 바이너리**입니다. 브라우저가 네트워크로 이 파일을 내려받는 즉시(다운로드가 끝나기도 전에) **스트리밍 컴파일(streaming compilation)**을 수행해 현재 실행 중인 기기의 네이티브 기계어로 변환합니다.

### 4) 샌드박스 런타임 (Sandbox Runtime)
- **브라우저 런타임**: Chrome/Edge/Node.js의 **V8**, Firefox의 **SpiderMonkey**, Safari의 **JavaScriptCore**
- **독립형 / 서버·엣지 런타임**: **Wasmtime**, **Wasmer**, **WasmEdge**, **Wazero** 등

모든 런타임은 WebAssembly 코드를 **완전히 격리된 샌드박스** 안에서 실행합니다. 코드 영역과 데이터 영역(선형 메모리)이 엄격히 분리되어 있으며, 모든 메모리 접근은 경계 검사(bounds check)를 거칩니다.

### 5) 호스트 API (Host APIs)
WebAssembly Core 사양 자체에는 `console.log`, `fetch`, 파일 열기, 소켓 통신 같은 입출력 기능이 **전혀 없습니다**. 런타임(호스트)이 모듈 초기화 시점에 명시적으로 주입(Import)해 준 함수만 호출할 수 있습니다.
- 브라우저에서는 JS 글루 코드를 통해 DOM, Canvas, WebGL, Fetch 등을 호출합니다.
- 서버·엣지에서는 **WASI(WebAssembly System Interface)** 표준 인터페이스를 통해 파일·네트워크·시간·환경변수에 권한 기반으로 접근합니다.

---

## 1.4 `.wasm` 바이너리의 내부 섹션 구조

`.wasm` 파일은 항상 8바이트 헤더로 시작하며, 그 뒤에 번호가 매겨진 여러 **섹션(section)**이 순서대로 배치됩니다.

- **매직 넘버 (4바이트)**: `0x00 0x61 0x73 0x6d` (ASCII로 `\0asm`)
- **버전 (4바이트)**: `0x01 0x00 0x00 0x00` (버전 1, 리틀 엔디언)

헤더 이후에 나타나는 주요 표준 섹션은 다음과 같습니다.

| ID | 섹션 이름 | 설명 |
| --- | --- | --- |
| `0` | Custom | 디버그 이름(`name`), DWARF, 프로듀서 정보 등 실행에 필수가 아닌 메타데이터 |
| `1` | Type | 함수 시그니처(매개변수 타입, 반환 타입) 목록 |
| `2` | Import | 호스트나 다른 모듈에서 가져오는 함수, 메모리, 테이블, 전역 변수 선언 |
| `3` | Function | 모듈 내부에 정의된 각 함수가 어떤 Type 인덱스를 사용하는지 매핑 |
| `4` | Table | 함수 참조(`funcref`) 등 간접 호출을 위한 테이블 정의 |
| `5` | Memory | 선형 메모리의 초기 페이지 크기와 최대 페이지 크기(1페이지 = 64 KiB) |
| `6` | Global | 모듈 전체에서 공유되는 전역 변수 정의 |
| `7` | Export | 호스트(JS/WASI)에 공개할 함수, 메모리, 테이블, 전역 변수 이름 |
| `8` | Start | 인스턴스화 직후 자동으로 실행할 진입점 함수 인덱스 |
| `9` | Element | Table을 초기화할 함수 참조 목록 |
| `10` | Code | 각 함수의 지역 변수 선언과 실제 바이트코드 명령어 본문 |
| `11` | Data | 선형 메모리의 특정 오프셋에 미리 복사해 둘 정적 바이트 데이터 |

이 구조 덕분에 엔진은 파일 전체를 다 읽지 않아도 `Type` → `Import` → `Function` → `Export` 순으로 한 번의 패스(single-pass)로 검증(validation)과 스트리밍 컴파일을 끝낼 수 있습니다.

---

## 1.5 결정론적 실행과 보안 샌드박스 모델

WebAssembly가 브라우저뿐 아니라 클라우드 엣지(Cloudflare Workers, Fastly Compute), 플러그인 시스템(Envoy, Figma, Shopify Functions)에서 주목받는 가장 큰 이유는 **설계 자체에 내장된 강력한 보안 모델**입니다.

1. **메모리 격리 (Memory Isolation)**
   - 모듈의 선형 메모리는 호스트 프로세스의 일반 힙과 분리된 연속 바이트 배열입니다.
   - 포인터가 0보다 작거나 메모리 크기를 벗어나면 즉시 트랩(trap)이 발생해 실행이 중단됩니다. 버퍼 오버플로우로 호스트 메모리를 덮어쓸 수 없습니다.
2. **제어 흐름 무결성 (Control-Flow Integrity, CFI)**
   - 함수 호출 스택(call stack)은 선형 메모리에 존재하지 않고 런타임 내부의 보호된 영역에 따로 관리됩니다.
   - 따라서 스택 버퍼 오버플로우로 복귀 주소(return address)를 변조하는 전통적인 공격(ROP 등)이 원천적으로 불가능합니다.
3. **권한 기반 접근 제어 (Capability-based Security)**
   - 기본적으로 모듈은 아무런 외부 자원에도 접근할 수 없습니다.
   - 호스트가 허용한 디렉터리나 API 함수만 Import로 전달되므로, 신뢰할 수 없는 서드파티 플러그인을 안전하게 격리 실행할 수 있습니다.
4. **이식성과 일관된 콜드 스타트**
   - 수십 MB~수 GB의 컨테이너 이미지 대신 수 KB~수 MB의 `.wasm` 바이너리로 밀리초(ms) 단위의 콜드 스타트를 달성할 수 있습니다.

> **참고**: WebAssembly도 부채널 공격(Spectre 등)이나 무한 루프로 인한 DoS(서비스 거부)까지 혼자 막아주지는 못합니다. 실무에서는 브라우저의 Cross-Origin Isolation 정책, 서버 런타임의 연료 제한(`fuel`)·에포크 인터럽트(epoch interruption)·메모리 상한 설정을 함께 사용해야 합니다.

---

## 1.6 주요 실행 환경과 도구 미리 보기

본서에서 다룰 주요 CLI 도구들이 잘 동작하는지 간단히 점검하는 명령어입니다. 지금은 설치되어 있지 않아도 괜찮으며, 각 파트(2장, 5장, 9장, 15장)에서 설치 방법을 단계별로 다룹니다.

```bash
# Node.js 버전 확인 (WebAssembly API 기본 내장)
node -v

# Rust wasm32 타깃 확인
rustc --version
rustup target list --installed | grep wasm

# WABT(wat2wasm / wasm2wat / wasm-objdump) 확인
wat2wasm --version

# Wasmtime (독립형 WASI 런타임) 확인
wasmtime --version
```

예상 출력 예시:

```text
v20.17.0
rustc 1.81.0 (eeb90cda1 2024-09-04)
wasm32-unknown-unknown
1.0.35
wasmtime-cli 24.0.0
```

Node.js 환경에서 아주 간단한 `.wasm` 헤더를 직접 만들어 `WebAssembly.validate()`로 유효성을 검사해 볼 수 있습니다.

```javascript
// 최소한의 유효한 WebAssembly 모듈 (매직 넘버 + 버전 1, 총 8바이트)
const emptyWasm = new Uint8Array([
  0x00, 0x61, 0x73, 0x6d, // \0asm
  0x01, 0x00, 0x00, 0x00, // version 1
]);

console.log("유효한 WASM 모듈인가?", WebAssembly.validate(emptyWasm));

const module = new WebAssembly.Module(emptyWasm);
const instance = new WebAssembly.Instance(module);
console.log("내보낸 항목:", Object.keys(instance.exports));
```

실행 결과:

```text
유효한 WASM 모듈인가? true
내보낸 항목: []
```

단 8바이트만으로 완전히 유효한 WebAssembly 모듈을 구성하고 인스턴스화할 수 있습니다. 이는 섹션 구조가 극도로 단순하고 명료하게 설계되었기 때문입니다.

---

## 1.7 흔히 하는 오해와 함정

1. **"WASM으로 바꾸면 무조건 10배 빨라진다."**
   - 단순 DOM 조작이나 문자열을 빈번히 오가는 코드는 JS ↔ WASM 변환 비용 때문에 오히려 느려질 수 있습니다. 반드시 프로파일링을 통해 CPU 병목 구간부터 파악해야 합니다.
2. **"WASM은 JS 엔진 없이 브라우저에서 혼자 돈다."**
   - 브라우저에서는 여전히 JS가 `.wasm`을 로드·인스턴스화하고 DOM/웹 API를 중개하는 역할을 맡습니다.
3. **"Rust/C++ 코드를 컴파일하면 메모리 버그가 완전히 사라진다."**
   - 호스트 메모리 침범은 막아주지만, 모듈 *내부* 선형 메모리에서의 논리적 버퍼 오버플로우나 메모리 누수(`malloc` 후 `free` 누락)는 여전히 발생합니다.

---

## 요약

- WebAssembly는 Rust, C/C++ 등 정적 언어가 컴파일되는 **저수준 바이너리 타깃**으로, 브라우저와 엣지 런타임에서 예측 가능한 고성능을 제공합니다.
- JavaScript를 대체하는 것이 아니라 **UI·비동기(JS)와 고성능 연산(WASM)**으로 역할을 분담해 협업합니다.
- `.wasm` 모듈은 8바이트 헤더(`\0asm` + 버전)와 `Type`, `Import`, `Function`, `Memory`, `Export`, `Code`, `Data` 등의 섹션으로 구성되어 스트리밍 컴파일에 최적화되어 있습니다.
- 선형 메모리 격리, 보호된 호출 스택, Capability 기반 권한 제어로 강력한 보안 샌드박스를 제공합니다.

---

## 연습문제

1. 본인이 현재 개발하거나 관심 있는 웹 애플리케이션에서 WebAssembly 도입이 **적합한 기능 2가지**와 **부적합한 기능 2가지**를 선정하고, 그 이유를 데이터 전달 비용과 연산 복잡도 관점에서 정리해 보세요.
2. 위 1.6절의 8바이트 `emptyWasm` 예제에서 매직 넘버 중 한 바이트를 `0x62`로 바꾸고 `WebAssembly.validate()`가 어떤 결과를 반환하는지 확인해 보세요.
3. 브라우저와 서버/엣지(WASI) 런타임에서 WebAssembly 모듈이 호스트 API에 접근하는 방식이 어떻게 다른지 표로 비교해 보세요.
4. `.wasm` 바이너리의 섹션 순서가 왜 "단일 패스(single-pass) 스트리밍 컴파일"에 유리한지 `Type` → `Function` → `Code` 섹션의 관계를 들어 설명해 보세요.

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장 WAT 텍스트 형식과 스택 머신 ▶](ch02-WAT텍스트형식과스택머신.md)
