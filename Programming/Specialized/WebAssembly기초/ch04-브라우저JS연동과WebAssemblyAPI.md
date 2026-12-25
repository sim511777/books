# 4장. 브라우저 JS 연동과 WebAssembly API

[◀ 이전: 3장. 선형 메모리와 타입, 제어 흐름](ch03-선형메모리와타입_제어흐름.md) | [📖 목차](00-목차.md) | [다음: 5장. Rust와 wasm-pack 환경 구축 ▶](ch05-Rust와wasm-pack환경구축.md)

---

앞 장들에서 WAT 텍스트 형식과 스택 머신, 선형 메모리, 제어 흐름의 원리를 익혔습니다. 이제 컴파일된 `.wasm` 바이너리를 실제 브라우저 환경에 불러와 JavaScript와 데이터를 주고받을 차례입니다. 브라우저는 전역 `WebAssembly` 네임스페이스를 통해 모듈 컴파일, 인스턴스화, 메모리 공유, 함수 테이블 연결, 예외 처리를 표준 API로 제공합니다.

이번 장에서는 프레임워크나 바인딩 생성기(`wasm-bindgen`, Emscripten 등)의 도움 없이 순수 `WebAssembly` JavaScript API만으로 모듈을 제어하는 방법을 단계별로 살펴봅니다. 이 저수준 동작을 이해해야 이후 Rust나 C++ 툴체인이 자동 생성하는 글루(glue) 코드를 정확히 디버깅하고 최적화할 수 있습니다.

## 1. WebAssembly JavaScript API 전체 구조

브라우저(및 Node.js, Deno, Cloudflare Workers 등 주요 런타임)의 `WebAssembly` 객체는 크게 **팩토리 메서드**와 **클래스(생성자)**, **에러 타입**으로 구성됩니다.

| 구분 | API | 역할 |
| --- | --- | --- |
| 검증 | `WebAssembly.validate(bytes)` | 바이트 배열이 유효한 WASM 바이너리인지 `boolean` 반환 |
| 컴파일 | `WebAssembly.compile(bytes)` | `BufferSource`를 `Promise<WebAssembly.Module>`로 컴파일 |
| 스트리밍 컴파일 | `WebAssembly.compileStreaming(source)` | `Response` 스트림을 받는 즉시 `Module`로 컴파일 |
| 인스턴스화 | `WebAssembly.instantiate(bytesOrModule, importObject)` | 컴파일 및/또는 인스턴스화 수행 |
| 스트리밍 인스턴스화 | `WebAssembly.instantiateStreaming(source, importObject)` | 네트워크 다운로드와 동시에 컴파일·인스턴스화 (권장) |
| 모듈 | `WebAssembly.Module` | 상태가 없는(stateless) 컴파일 결과물. 캐싱 및 Worker 전달 가능 |
| 인스턴스 | `WebAssembly.Instance` | 실제 실행 상태(`exports`)를 가진 `Module`의 실체 |
| 메모리 | `WebAssembly.Memory` | JS와 WASM이 공유하는 확장 가능한 선형 메모리 |
| 테이블 | `WebAssembly.Table` | 함수 참조(`funcref`) 등을 담는 가변 배열 (간접 호출용) |
| 전역 변수 | `WebAssembly.Global` | JS와 WASM 간에 공유할 수 있는 단일 스칼라 전역 값 |
| 에러 | `CompileError` / `LinkError` / `RuntimeError` | 컴파일 실패, 임포트 연결 실패, 실행 중 트랩(trap) 예외 |

```mermaid
flowchart LR
    A[".wasm 바이너리 (HTTP Response)"] -->|instantiateStreaming| B["WebAssembly.Module<br/>(컴파일된 머신코드, 상태 없음)"]
    I["importObject<br/>(JS 함수, Memory, Table, Global)"] --> C
    B -->|new Instance / instantiate| C["WebAssembly.Instance<br/>(실행 상태 보유)"]
    C --> E["instance.exports<br/>(WASM 함수, Memory, Global)"]
    E <-->|호출 및 버퍼 공유| J["JavaScript 애플리케이션"]
```

## 2. 스트리밍 컴파일과 `instantiateStreaming`

브라우저에서 `.wasm` 모듈을 로드할 때는 `arrayBuffer()`를 끝까지 내려받은 뒤 컴파일하는 방식보다 **`WebAssembly.instantiateStreaming()`**을 사용하는 것이 표준이자 권장 방식입니다. 브라우저 엔진은 네트워크 패킷이 도착하는 즉시 백그라운드 스레드에서 파싱과 JIT 컴파일을 병렬로 진행합니다.

### 2.1 기본 사용법과 MIME 타입 요구 사항

```javascript
// main.js
async function loadWasm(url, importObject = {}) {
  const response = fetch(url);

  // 스트리밍 API 지원 여부와 응답 헤더 확인
  if (typeof WebAssembly.instantiateStreaming === "function") {
    try {
      const { instance, module } = await WebAssembly.instantiateStreaming(
        response,
        importObject
      );
      return { instance, module };
    } catch (err) {
      // 로컬 개발 서버가 application/wasm 헤더를 내려주지 않을 때의 폴백
      console.warn("instantiateStreaming 실패, ArrayBuffer 폴백으로 전환:", err);
      const fallbackRes = await fetch(url);
      const bytes = await fallbackRes.arrayBuffer();
      return await WebAssembly.instantiate(bytes, importObject);
    }
  }

  const res = await response;
  const bytes = await res.arrayBuffer();
  return await WebAssembly.instantiate(bytes, importObject);
}

// 사용 예
(async () => {
  const { instance } = await loadWasm("./math.wasm");
  console.log("add(10, 32) =", instance.exports.add(10, 32));
})();
```

> [!IMPORTANT]
> `instantiateStreaming()` 및 `compileStreaming()`은 서버 응답의 `Content-Type` 헤더가 정확히 **`application/wasm`** 이어야 동작합니다. `application/octet-stream`이나 `text/plain`으로 응답하면 명세상 `TypeError`가 발생하며 스트리밍 컴파일이 거부됩니다.

### 2.2 `Module`과 `Instance`의 분리 및 재사용

`WebAssembly.Module`은 상태를 갖지 않으므로, 한 번 컴파일한 뒤 여러 개의 독립적인 `Instance`를 생성하거나 `postMessage()`로 Web Worker에 그대로 전달할 수 있습니다.

```javascript
// 한 번만 스트리밍 컴파일
const module = await WebAssembly.compileStreaming(fetch("./worker_task.wasm"));

// 독립된 상태를 가진 두 인스턴스 생성
const instA = await WebAssembly.instantiate(module, { env: { id: 1 } });
const instB = await WebAssembly.instantiate(module, { env: { id: 2 } });

// Web Worker에 컴파일된 Module 객체 전달 (직렬화 복사 없이 효율적)
const worker = new Worker("./worker.js");
worker.postMessage({ module });
```

Worker 내부에서는 전달받은 `event.data.module`을 다시 컴파일할 필요 없이 곧바로 `WebAssembly.instantiate(module, imports)`로 인스턴스화하면 됩니다.

## 3. `importObject`와 `exports`: 함수 상호 호출

WASM 모듈은 샌드박스 안에서 실행되므로 DOM, 콘솔 로그, 현재 시간 등 외부 환경에 직접 접근할 수 없습니다. 외부 기능이 필요하다면 모듈이 `import`를 선언하고, JS 측이 `importObject`로 실제 구현을 주입합니다.

### 3.1 예제 WAT 모듈 작성

```wat
;; greet.wat
(module
  ;; JS에서 주입할 로깅 함수
  (import "env" "log_number" (func $log_number (param i32)))
  (import "env" "factor" (global $factor i32))

  ;; JS로 내보낼 함수
  (func (export "calc_and_log") (param $x i32) (result i32)
    (local $res i32)
    local.get $x
    global.get $factor
    i32.mul
    local.tee $res
    call $log_number
    local.get $res
  )
)
```

`wat2wasm greet.wat -o greet.wasm`으로 컴파일한 뒤 JS에서 다음과 같이 연결합니다.

```javascript
const importObject = {
  env: {
    log_number: (value) => {
      console.log(`[WASM -> JS] 계산 결과: ${value}`);
    },
    factor: new WebAssembly.Global({ value: "i32", mutable: false }, 3),
  },
};

const { instance } = await WebAssembly.instantiateStreaming(
  fetch("./greet.wasm"),
  importObject
);

const result = instance.exports.calc_and_log(14);
console.log("[JS 반환값]", result);
```

실행 출력:

```text
[WASM -> JS] 계산 결과: 42
[JS 반환값] 42
```

`importObject`는 2단계 객체 구조(`moduleName -> fieldName`)를 따릅니다. 만약 WAT에서 `(import "env" "log_number" ...)`라고 선언했는데 `importObject.env.log_number`가 없거나 타입이 맞지 않으면 `WebAssembly.LinkError`가 발생합니다.

## 4. `WebAssembly.Memory`로 바이너리 데이터와 문자열 공유하기

WASM의 핵심 타입은 숫자(`i32`, `i64`, `f32`, `f64`)이므로 문자열이나 배열을 주고받으려면 **선형 메모리(`WebAssembly.Memory`)**를 공유 버퍼로 사용해야 합니다. JS가 생성해 주입(import)할 수도 있고, WASM이 직접 생성해 내보낼(export) 수도 있습니다.

### 4.1 JS에서 메모리 생성 및 문자열 전달

```javascript
// 초기 1페이지(64 KiB), 최대 10페이지(640 KiB) 메모리 생성
const memory = new WebAssembly.Memory({ initial: 1, maximum: 10 });
const encoder = new TextEncoder();
const decoder = new TextDecoder("utf-8");

function writeString(mem, offset, str) {
  const bytes = encoder.encode(str);
  const view = new Uint8Array(mem.buffer, offset, bytes.length);
  view.set(bytes);
  return bytes.length;
}

function readString(mem, offset, length) {
  const view = new Uint8Array(mem.buffer, offset, length);
  return decoder.decode(view);
}

const { instance } = await WebAssembly.instantiateStreaming(
  fetch("./strings.wasm"),
  {
    env: {
      memory,
      log_str: (ptr, len) => {
        console.log("[WASM 메시지]", readString(memory, ptr, len));
      },
    },
  }
);

const text = "안녕하세요, WebAssembly!";
const len = writeString(memory, 0, text);
instance.exports.process_utf8(0, len);
```

> [!WARNING]
> **`memory.grow()` 이후 기존 TypedArray 뷰는 즉시 무효화(detached)됩니다.**
> WASM 내부에서 `memory.grow` 명령이 실행되거나 JS에서 `memory.grow(n)`을 호출하면, 내부 `ArrayBuffer`가 재할당될 수 있으며 이전에 만들어 둔 `const u8 = new Uint8Array(memory.buffer)`는 길이가 `0`인 detached 버퍼가 됩니다.

이를 방지하려면 다음 두 가지 원칙을 지킵니다.

1. TypedArray 뷰를 장기 캐싱하지 말고, 접근 시점에 `new Uint8Array(memory.buffer)`로 생성하거나
2. 버퍼 참조 변경을 감지하는 헬퍼를 둡니다.

```javascript
class MemoryAccessor {
  constructor(memory) {
    this.memory = memory;
    this._buffer = memory.buffer;
    this._u8 = new Uint8Array(this._buffer);
  }

  get u8() {
    // memory.grow() 등으로 buffer 객체가 교체되면 뷰를 재생성
    if (this.memory.buffer !== this._buffer) {
      this._buffer = this.memory.buffer;
      this._u8 = new Uint8Array(this._buffer);
    }
    return this._u8;
  }
}
```

### 4.2 숫자 배열 처리와 `DataView` 엔디언 주의사항

WebAssembly 선형 메모리는 항상 **리틀 엔디언(Little-Endian)**입니다. `Int32Array`, `Float32Array` 등 TypedArray는 호스트 CPU 엔디언을 따르므로 대부분 리틀 엔디언 환경에서는 문제없지만, 이기종 이식성이 중요하거나 정렬되지 않은(unaligned) 오프셋에 접근할 때는 `DataView`를 명시적으로 사용하는 것이 안전합니다.

```javascript
const view = new DataView(memory.buffer);
// offset 1처럼 4바이트 정렬이 깨진 위치에서도 안전하게 리틀 엔디언 읽기/쓰기
view.setInt32(1, 0x12345678, true); // true = littleEndian
const val = view.getInt32(1, true);
```

## 5. `WebAssembly.Table`과 `WebAssembly.Global`

### 5.1 `Table`: 함수 참조와 동적 콜백

`WebAssembly.Table`은 타입이 지정된 참조(`anyfunc`/`funcref` 또는 `externref`)를 저장하는 가변 길이 배열입니다. C/C++의 함수 포인터나 Rust의 트레이트 객체 동적 디스패치(`call_indirect`)가 내부적으로 이 테이블을 사용합니다.

```javascript
const table = new WebAssembly.Table({
  initial: 2,
  maximum: 10,
  element: "anyfunc",
});

// WASM 모듈에서 테이블을 import하여 사용
const { instance } = await WebAssembly.instantiateStreaming(
  fetch("./table_demo.wasm"),
  { js: { tbl: table } }
);

// WASM이 export한 함수를 테이블 슬롯에 등록하거나 JS에서 직접 호출
table.set(0, instance.exports.double);
table.set(1, instance.exports.square);

console.log(table.get(0)(7)); // 14
console.log(table.get(1)(7)); // 49
```

### 5.2 `Global`: 스칼라 상태 공유

`WebAssembly.Global`은 `i32`, `i64`, `f32`, `f64` 등의 단일 값을 JS와 WASM이 양방향으로 공유할 때 유용합니다. `mutable: true`로 선언하면 `.value` 프로퍼티로 읽고 쓸 수 있습니다.

```javascript
const counter = new WebAssembly.Global({ value: "i32", mutable: true }, 0);
counter.value = 100;
console.log(counter.value); // 100
```

참고로 `i64` 타입의 `Global`이나 함수 파라미터/반환값은 JS에서 `BigInt`로 자동 매핑됩니다(예: `123n`).

## 6. 에러 타입과 실전 디버깅

WebAssembly API는 실패 지점에 따라 명확히 구분된 세 가지 에러 클래스를 던집니다.

| 에러 클래스 | 발생 시점 | 주요 원인 |
| --- | --- | --- |
| `WebAssembly.CompileError` | 파싱·검증·컴파일 단계 | 손상된 `.wasm` 파일, 지원하지 않는 제안(SIMD, threads 등) 명령어 사용 |
| `WebAssembly.LinkError` | 인스턴스화(`importObject` 연결) | 누락된 import 항목, 함수 시그니처 불일치, 메모리 `maximum` 범위 초과 |
| `WebAssembly.RuntimeError` | WASM 함수 실행 중 (Trap) | 0으로 나누기, 메모리 범위 초과 접근(out of bounds), `unreachable`, 스택 오버플로우 |

```javascript
try {
  const { instance } = await WebAssembly.instantiateStreaming(
    fetch("./app.wasm"),
    imports
  );
  instance.exports.divide(10, 0);
} catch (err) {
  if (err instanceof WebAssembly.CompileError) {
    console.error("모듈 컴파일 오류:", err.message);
  } else if (err instanceof WebAssembly.LinkError) {
    console.error("임포트 연결 오류 (importObject 확인):", err.message);
  } else if (err instanceof WebAssembly.RuntimeError) {
    console.error("WASM 실행 트랩 발생:", err.message);
  } else {
    console.error("네트워크/기타 오류:", err);
  }
}
```

> [!TIP]
> 브라우저 개발자 도구(DevTools)에서 `WebAssembly.validate(bytes)`를 먼저 호출하거나, 에러 발생 시 `err.stack`을 확인하면 어느 WASM 함수 오프셋에서 트랩이 발생했는지 추적할 수 있습니다.

## 7. 실무 모범 사례 및 자주 하는 실수

- **로딩 최적화**: 항상 `instantiateStreaming`을 우선 사용하고, 웹 서버(Nginx, Caddy, Vite, S3/CloudFront 등)에서 `.wasm`의 MIME 타입을 `application/wasm`으로 지정합니다.
- **경계 호출(boundary crossing) 최소화**: `instance.exports.fn()`을 수십만 번 루프로 호출하는 것보다, 입력 배열을 선형 메모리에 한 번 써두고 WASM 내부에서 루프를 도는 편이 훨씬 빠릅니다.
- **메모리 누수 및 재할당 주의**: `memory.grow()` 이후 기존 TypedArray 뷰를 재사용하지 말고, JS와 WASM 간에 메모리 소유권(누가 할당하고 누가 해제하는지)을 명확히 규정합니다.
- **초기 로딩 시 `importObject` 누락 방지**: 툴체인이 만든 `.wasm` 파일을 직접 `WebAssembly.instantiate`로 로드하면 `wbg`나 `env` 네임스페이스의 헬퍼 함수들이 빠져 `LinkError`가 발생합니다. 툴체인 산출물은 반드시 함께 생성된 JS 로더를 통해 초기화해야 합니다.

## 요약

- `WebAssembly` JS API는 검증(`validate`), 컴파일(`compileStreaming`), 인스턴스화(`instantiateStreaming`), 그리고 공유 리소스(`Memory`, `Table`, `Global`)를 제공합니다.
- `instantiateStreaming()`은 다운로드와 컴파일을 병렬화하지만, 서버가 `Content-Type: application/wasm`을 반환해야 합니다.
- `Module`은 무상태 객체이므로 캐싱하거나 Web Worker에 `postMessage()`로 공유할 수 있습니다.
- 선형 메모리(`Memory`)로 문자열과 배열을 주고받을 때는 `TextEncoder`/`TextDecoder`와 `Uint8Array`를 사용하되, `memory.grow()` 시 뷰가 무효화되는 점에 주의합니다.
- 예외는 `CompileError`, `LinkError`, `RuntimeError`로 세분화하여 원인을 진단합니다.

## 연습문제

1. `fetch()` 응답의 `Content-Type` 헤더가 `application/wasm`이 아닌 경우에도 안전하게 폴백하는 `loadWasmModule(url, imports)` 유틸리티 함수를 작성하고, `CompileError`/`LinkError`를 구분해 로그를 출력하세요.
2. JS에서 `TextEncoder`로 UTF-8 문자열을 선형 메모리에 기록하고, WASM 함수가 해당 바이트들의 XOR 체크섬을 계산해 반환하는 간단한 테스트 하네스를 구현하세요.
3. `memory.grow(1)`을 호출하기 전과 후의 `Uint8Array.byteLength` 변화를 확인하는 스니펫을 작성하고, `MemoryAccessor` 클래스가 정상적으로 새 버퍼 뷰를 반환하는지 검증하세요.
4. `WebAssembly.Module`을 한 번만 컴파일해 메인 스레드와 2개의 Web Worker에서 각각 독립적인 `Instance`로 초기화하는 아키텍처 흐름을 설계해 보세요.

---

[◀ 이전: 3장. 선형 메모리와 타입, 제어 흐름](ch03-선형메모리와타입_제어흐름.md) | [📖 목차](00-목차.md) | [다음: 5장. Rust와 wasm-pack 환경 구축 ▶](ch05-Rust와wasm-pack환경구축.md)
