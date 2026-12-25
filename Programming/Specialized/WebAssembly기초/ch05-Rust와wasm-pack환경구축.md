# 5장. Rust와 wasm-pack 환경 구축

[◀ 이전: 4장. 브라우저 JS 연동과 WebAssembly API](ch04-브라우저JS연동과WebAssemblyAPI.md) | [📖 목차](00-목차.md) | [다음: 6장. wasm-bindgen과 타입 바인딩 ▶](ch06-wasm-bindgen과타입바인딩.md)

---

순수 WAT나 수동 `WebAssembly` API만으로 대규모 브라우저 모듈을 작성하면 문자열 변환, 메모리 할당자 관리, 타입 안전한 JS 바인딩 코드가 기하급수적으로 늘어납니다. 현업에서 WebAssembly를 가장 생산적으로 활용하는 언어 조합 중 하나가 **Rust + `wasm-pack` + `wasm-bindgen`**입니다.

이번 장에서는 왜 Rust가 WebAssembly의 대표 언어로 자리 잡았는지 짚어보고, 개발 환경 설치부터 `Cargo.toml` 설정, 첫 프로젝트 빌드 및 산출물 분석, Vite 기반 브라우저 실행까지 전체 워크플로우를 구축합니다.

## 1. 왜 Rust로 WebAssembly를 작성하는가?

| 비교 항목 | Rust | C / C++ (Emscripten) | GC 언어 (Go, C#, Kotlin 등) |
| --- | --- | --- | --- |
| 런타임 오버헤드 | 거의 없음 (GC 없음) | 거의 없음 (GC 없음) | GC/런타임 동봉으로 바이너리 대형화 |
| 메모리 안전성 | 컴파일 타임 소유권 검사 | 개발자 책임 (UB 위험) | GC로 안전 |
| 웹 번들러 통합 | `wasm-pack` + `wasm-bindgen`으로 우수 | Emscripten 글루 코드 중심 | 프레임워크 특화 |
| 기본 바이너리 크기 | 수 KB ~ 수십 KB | 수 KB ~ 수백 KB | 수 MB 단위(최소화 시에도 큼) |

Rust는 **가비지 컬렉터(GC)가 없고 최소 런타임만 필요**하면서도, 소유권(ownership)과 대여 검사기(borrow checker) 덕분에 메모리 버그를 컴파일 타임에 차단합니다. 또한 Cargo 생태계(`wasm-bindgen`, `js-sys`, `web-sys`, `serde-wasm-bindgen`)가 매우 성숙해 JavaScript/TypeScript 프로젝트에 자연스럽게 통합됩니다.

## 2. 개발 환경 설치

다음 도구들을 차례로 설치합니다.

1. **Rust 툴체인 (`rustup`, `rustc`, `cargo`)**
2. **WebAssembly 컴파일 타깃 (`wasm32-unknown-unknown`)**
3. **패키징 도구 (`wasm-pack`)**
4. **Node.js (LTS 권장)** — 프런트엔드 번들러(Vite 등) 및 npm 패키지 연동용

```bash
# 1. Rust 설치 (Linux / macOS)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Windows PowerShell의 경우 https://rustup.rs 에서 rustup-init.exe 실행 권장

# 2. wasm32-unknown-unknown 타깃 추가
rustup target add wasm32-unknown-unknown

# 3. wasm-pack 설치
cargo install wasm-pack

# 4. 설치 버전 확인
rustc --version
cargo --version
wasm-pack --version
node --version
```

정상 설치 시 출력 예시:

```text
rustc 1.83.0 (90b35a623 2024-11-26)
cargo 1.83.0 (5ffbef321 2024-10-29)
wasm-pack 0.13.1
v22.11.0
```

> [!TIP]
> `wasm-pack`은 내부적으로 `wasm-bindgen-cli`와 바이너리 최적화 도구 `wasm-opt`(Binaryen)를 필요에 따라 자동으로 내려받아 실행합니다. 사내 방화벽이나 Windows 환경에서 `wasm-opt` 다운로드가 실패하면 5.6절의 트러블슈팅을 참고하세요.

## 3. 첫 Rust WASM 프로젝트 생성과 구조

`cargo new --lib`으로 라이브러리 크레이트를 생성합니다.

```bash
cargo new --lib hello-wasm
cd hello-wasm
```

생성된 기본 프로젝트 구조:

```text
hello-wasm/
├── Cargo.toml
└── src/
    └── lib.rs
```

### 3.1 `Cargo.toml` 핵심 설정

WebAssembly 동적 라이브러리(`.wasm`)를 생성하려면 **`crate-type = ["cdylib", "rlib"]`**를 반드시 지정해야 합니다.

```toml
[package]
name = "hello-wasm"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib", "rlib"]

[dependencies]
wasm-bindgen = "0.2"
console_error_panic_hook = { version = "0.1", optional = true }

[features]
default = ["console_error_panic_hook"]

[profile.release]
# 바이너리 크기 최적화 (s 또는 z)
opt-level = "s"
lto = true
codegen-units = 1
```

주요 항목의 의미는 다음과 같습니다.

- **`cdylib`**: C/WASM 호환 동적 라이브러리 산출물(`.wasm`)을 만들기 위한 크레이트 타입입니다.
- **`rlib`**: `cargo test` 같은 일반 Rust 단위 테스트나 다른 Rust 크레이트에서 참조할 때 함께 필요합니다.
- **`wasm-bindgen`**: Rust 함수/타입을 JS/TS와 연결하는 바인딩 생성기입니다.
- **`console_error_panic_hook`**: Rust 코드에서 `panic!`이 발생했을 때 단순 `unreachable` 트랩 대신 읽기 쉬운 스택 트레이스를 브라우저 `console.error`에 출력합니다.
- **`opt-level = "s"` / `lto = true`**: 릴리스 빌드에서 WASM 바이너리 크기를 크게 줄여줍니다(세부 기법은 14장에서 다룹니다).

### 3.2 `src/lib.rs` 작성

```rust
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn init_panic_hook() {
    #[cfg(feature = "console_error_panic_hook")]
    console_error_panic_hook::set_once();
}

#[wasm_bindgen]
pub fn greet(name: &str) -> String {
    format!("안녕하세요, {}! Rust + WebAssembly입니다.", name)
}

#[wasm_bindgen]
pub fn fib(n: u32) -> u32 {
    match n {
        0 => 0,
        1 => 1,
        _ => {
            let (mut a, mut b) = (0u32, 1u32);
            for _ in 2..=n {
                let next = a.wrapping_add(b);
                a = b;
                b = next;
            }
            b
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_fib() {
        assert_eq!(fib(0), 0);
        assert_eq!(fib(1), 1);
        assert_eq!(fib(10), 55);
    }
}
```

먼저 일반 Rust 단위 테스트가 통과하는지 확인합니다.

```bash
cargo test
```

## 4. `wasm-pack build`와 `--target` 옵션 이해

브라우저 ES 모듈에서 바로 사용할 수 있도록 `--target web`으로 빌드합니다.

```bash
wasm-pack build --target web
```

빌드가 완료되면 `pkg/` 디렉터리가 생성됩니다.

```text
pkg/
├── hello_wasm.d.ts        # TypeScript 타입 정의 파일
├── hello_wasm.js          # wasm-bindgen이 생성한 JS 글루 코드
├── hello_wasm_bg.wasm     # 실제 컴파일·최적화된 WebAssembly 바이너리
├── hello_wasm_bg.wasm.d.ts
└── package.json           # npm 배포/참조용 메타데이터
```

`--target` 옵션은 산출물 소비 방식에 따라 선택합니다.

| `--target` 값 | 주요 사용 환경 | 특징 |
| --- | --- | --- |
| `web` | 순수 브라우저 ES Modules, 최신 Vite | `init()`을 명시적으로 호출해 비동기 초기화 (권장) |
| `bundler` | Webpack, Vite(`vite-plugin-wasm`) | 탑레벨 `import`만으로 자동 초기화(번들러 설정 필요) |
| `nodejs` | Node.js CommonJS | `fs.readFileSync`로 동기 로드 |
| `no-modules` | 레거시 `<script>` 태그 | 전역 `wasm_bindgen` 객체에 바인딩 |
| `deno` | Deno 런타임 | Deno 표준 ES 모듈 형식 출력 |

개발 중 빠른 컴파일이 필요하다면 `--dev` 플래그를 붙이고(`wasm-pack build --target web --dev`), 배포용 최적화가 필요하면 기본(릴리스) 또는 `--release`로 빌드합니다.

## 5. 브라우저와 Vite에서 실행하기

### 5.1 순수 HTML + ES Modules (무번들러)

`hello-wasm/index.html`을 작성합니다.

```html
<!DOCTYPE html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <title>Hello Rust WASM</title>
  </head>
  <body>
    <h1>Rust + WebAssembly 테스트</h1>
    <p id="output">로딩 중...</p>

    <script type="module">
      import init, { init_panic_hook, greet, fib } from "./pkg/hello_wasm.js";

      async function run() {
        // .wasm 파일 스트리밍 로드 및 인스턴스화
        await init();
        init_panic_hook();

        const msg = greet("개발자");
        const f40 = fib(40);
        document.getElementById("output").textContent = `${msg} | fib(40) = ${f40}`;
      }

      run();
    </script>
  </body>
</html>
```

> [!WARNING]
> HTML 파일을 `file://`로 직접 열면 브라우저 보안 정책(CORS)과 MIME 타입 제약 때문에 `.wasm` 로딩이 실패합니다. 반드시 로컬 HTTP 서버로 제공하세요.

```bash
# Python 간이 서버 실행 (Python 3는 .wasm을 application/wasm으로 서빙하는 경우가 많음)
python3 -m http.server 8080

# 또는 Node.js의 serve 사용
npx serve .
```

### 5.2 Vite 프로젝트와 연동하기

실무에서는 TypeScript와 HMR(Hot Module Replacement)을 지원하는 **Vite** 조합을 많이 사용합니다.

```bash
npm create vite@latest web-app -- --template vanilla-ts
cd web-app
npm install
```

`hello-wasm/pkg`를 로컬 파일 의존성으로 연결합니다.

```bash
npm install ../hello-wasm/pkg
```

`src/main.ts`에서 다음과 같이 호출합니다.

```typescript
import init, { init_panic_hook, greet, fib } from "hello-wasm";

async function bootstrap() {
  await init();
  init_panic_hook();

  const app = document.querySelector<HTMLDivElement>("#app")!;
  app.innerHTML = `
    <h2>${greet("Vite + TypeScript")}</h2>
    <p>fib(40) = <strong>${fib(40)}</strong></p>
  `;
}

bootstrap();
```

`pkg/hello_wasm.d.ts`가 자동으로 포함되어 있으므로 TypeScript 에디터에서 함수 시그니처 자동 완성 및 타입 검사가 즉시 동작합니다.

## 6. 자주 발생하는 환경 오류와 해결 방법

| 증상 / 에러 메시지 | 원인 | 해결 방법 |
| --- | --- | --- |
| `TypeError: Cannot read properties of undefined` | `await init()`을 호출하기 전에 WASM 함수를 실행함 | 앱 진입점에서 반드시 `await init()` 완료 후 호출 |
| `wasm-opt` 다운로드/실행 오류 | 네트워크 차단 또는 구버전 Binaryen 호환 이슈 | `Cargo.toml`의 `[package.metadata.wasm-pack.profile.release]`에 `wasm-opt = false` 설정 |
| `wasm-bindgen` 버전 불일치 오류 | `Cargo.toml`의 버전과 전역 CLI 버전이 다름 | `cargo update -p wasm-bindgen` 또는 동일 버전 CLI 재설치 |
| `Incorrect response MIME type` | 서버가 `.wasm`을 `application/wasm`으로 서빙하지 않음 | Nginx `types { application/wasm wasm; }` 등 MIME 설정 추가 |
| `pkg/`가 git에 잘못 커밋됨 | 빌드 산출물 추적 | `.gitignore`에 `pkg/` 및 `target/` 추가 |

`wasm-opt`를 일시적으로 비활성화할 때는 `Cargo.toml`에 다음 섹션을 추가합니다.

```toml
[package.metadata.wasm-pack.profile.release]
wasm-opt = false
```

## 요약

- Rust는 GC 없는 최소 런타임, 소유권 기반 메모리 안전성, 뛰어난 Cargo 생태계 덕분에 WebAssembly 실무에 매우 적합합니다.
- `rustup target add wasm32-unknown-unknown`과 `wasm-pack`을 설치하고, `Cargo.toml`에 `crate-type = ["cdylib", "rlib"]`를 지정합니다.
- `wasm-pack build --target web`은 `.wasm` 바이너리, JS 글루 코드(`.js`), TypeScript 타입 정의(`.d.ts`), `package.json`을 `pkg/` 폴더에 한 번에 생성합니다.
- 브라우저에서는 `file://` 대신 로컬 HTTP 서버나 Vite로 실행하며, 사용 전 반드시 `await init()`으로 모듈을 초기화합니다.

## 연습문제

1. `hello-wasm` 프로젝트에 `is_prime(n: u64) -> bool` 함수를 추가하고, `cargo test` 단위 테스트와 브라우저 콘솔 실행 결과를 모두 확인하세요.
2. `wasm-pack build --target web --dev`와 기본 릴리스 빌드(`wasm-pack build --target web`)를 각각 실행해 `pkg/hello_wasm_bg.wasm` 파일 크기를 비교해 보세요.
3. Rust 함수에서 고의로 `panic!("테스트 패닉!")`을 발생시켜 보고, `console_error_panic_hook`을 호출했을 때와 호출하지 않았을 때의 브라우저 콘솔 출력 차이를 관찰하세요.
4. `package.json`과 Vite 프로젝트(`npm install ../hello-wasm/pkg`)를 구성하여 TypeScript에서 `greet()` 함수의 타입 추론이 동작하는지 확인하세요.

---

[◀ 이전: 4장. 브라우저 JS 연동과 WebAssembly API](ch04-브라우저JS연동과WebAssemblyAPI.md) | [📖 목차](00-목차.md) | [다음: 6장. wasm-bindgen과 타입 바인딩 ▶](ch06-wasm-bindgen과타입바인딩.md)
