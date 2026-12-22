# 17장. WebAssembly(웹) 빌드와 데스크톱 배포

📖 [◀ 이전: 16장. 다중 뷰포트(Viewport)와 창 제어](ch16-다중뷰포트와창제어.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 실시간 시스템 모니터 대시보드 ▶](ch18-실전프로젝트모니터대시보드.md)

---

egui의 가장 큰 매력 중 하나는 **같은 Rust UI 코드**로 Windows·macOS·Linux 네이티브 실행 파일과 브라우저에서 바로 열리는 WebAssembly(WASM) 웹 앱을 동시에 만들 수 있다는 점입니다. 덕분에 별도의 프런트엔드 스택을 중복 개발하지 않고도 데모를 웹 링크 하나로 공유하거나, 사내 도구를 정적 웹 호스팅에 바로 배포할 수 있습니다.

이 장에서는 `eframe` 프로젝트를 WASM으로 빌드하고 `trunk`로 실행·배포하는 전 과정, 웹 환경에서 자주 부딪히는 플랫폼 제약과 해결 패턴, 그리고 데스크톱 릴리스 빌드·패키징·CI 자동화 기본기를 다룹니다.

---

## 17.1 egui의 크로스플랫폼 실행 구조

`eframe`은 하나의 `eframe::App` 구현을 두 가지 진입점으로 감싸서 실행합니다.

| 구분 | 데스크톱(Native) | 웹(WebAssembly) |
| --- | --- | --- |
| 실행기 | `eframe::run_native(...)` | `eframe::WebRunner::new().start(...)` |
| 창/캔버스 | OS 네이티브 창 (`winit`) | HTML `<canvas>` 요소 |
| 그래픽 백엔드 | `glow`(OpenGL) 또는 `wgpu`(Vulkan/Metal/DX12) | WebGL2 (`glow`) 또는 WebGPU (`wgpu`) |
| 이벤트 루프 | OS 메인 스레드 이벤트 루프 | 브라우저 `requestAnimationFrame` |
| 설정 저장소 | OS 앱 데이터 디렉터리 파일 | 브라우저 `localStorage` |

핵심은 **비즈니스 로직과 `App::update` 코드는 플랫폼에 무관하게 작성**하고, 진입점(`main.rs`)과 시스템 API 호출(파일, 스레드, 시간)만 `#[cfg(target_arch = "wasm32")]`로 분리하는 것입니다.

---

## 17.2 WASM 빌드 환경 준비하기

먼저 Rust 툴체인에 WASM 타깃을 추가하고, Rust 기반 웹 번들러인 `trunk`를 설치합니다.

```bash
# 1. WebAssembly 타깃 추가
rustup target add wasm32-unknown-unknown

# 2. trunk 설치 (HTML, WASM, 정적 자산 자동 번들링 도구)
cargo install --locked trunk
```

### `Cargo.toml` 조건부 의존성 구성

네이티브 전용 크레이트와 웹 전용 크레이트를 분리해 두어야 양쪽 빌드가 모두 통과합니다.

```toml
[package]
name = "my_egui_app"
version = "0.1.0"
edition = "2021"

[dependencies]
egui = "0.31"
eframe = { version = "0.31", default-features = false, features = [
    "default_fonts",
    "glow",
    "persistence",
] }
serde = { version = "1", features = ["derive"] }

# 웹과 네이티브 모두에서 안전하게 동작하는 시간 크레이트
web-time = "1"

# 데스크톱(비-WASM) 전용 의존성
[target.'cfg(not(target_arch = "wasm32"))'.dependencies]
env_logger = "0.11"

# 웹(WASM) 전용 의존성
[target.'cfg(target_arch = "wasm32")'.dependencies]
wasm-bindgen = "0.2"
wasm-bindgen-futures = "0.4"
web-sys = { version = "0.3", features = ["Document", "Window", "HtmlCanvasElement", "Element"] }
console_error_panic_hook = "0.1"

[profile.release]
opt-level = "s"       # WASM 파일 크기를 줄이려면 "s" 또는 "z"가 유리
lto = true
codegen-units = 1
strip = "symbols"
```

> **참고**: `eframe`과 `egui`의 버전은 서로 정확히 맞추는 것이 안전합니다. 또한 `web-time` 크레이트를 사용하면 데스크톱에서는 `std::time::Instant`를, 웹에서는 브라우저 `performance.now()` 기반 구현을 동일한 API로 쓸 수 있습니다.

---

## 17.3 `eframe` 앱을 웹에서 실행하기

### 1) `index.html` 작성

프로젝트 루트에 `index.html` 파일을 만듭니다. `trunk`는 이 파일을 읽어 WASM 바이너리를 자동으로 컴파일하고 `<script>`로 연결합니다.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>내 egui 웹 앱</title>
  <!-- Rust 바이너리를 WASM으로 빌드해 연결하라는 trunk 지시문 -->
  <link data-trunk rel="rust" data-wasm-opt="z" />
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #1b1e24;
    }
    #the_canvas_id {
      display: block;
      width: 100%;
      height: 100%;
    }
    #loading_text {
      position: fixed;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #d8dee9;
      font-family: system-ui, sans-serif;
    }
  </style>
</head>
<body>
  <canvas id="the_canvas_id"></canvas>
  <div id="loading_text">애플리케이션을 불러오는 중입니다...</div>
</body>
</html>
```

### 2) `src/main.rs` 이중 진입점 작성

`#[cfg(not(target_arch = "wasm32"))]`와 `#[cfg(target_arch = "wasm32")]`로 `main()`을 분리합니다.

```rust
mod app;

// 데스크톱(Native) 진입점
#[cfg(not(target_arch = "wasm32"))]
fn main() -> eframe::Result<()> {
    env_logger::init();

    let native_options = eframe::NativeOptions {
        viewport: egui::ViewportBuilder::default()
            .with_title("내 egui 앱")
            .with_inner_size([1024.0, 680.0]),
        ..Default::default()
    };

    eframe::run_native(
        "my_egui_app",
        native_options,
        Box::new(|cc| Ok(Box::new(app::MyApp::new(cc)))),
    )
}

// 웹(WebAssembly) 진입점
#[cfg(target_arch = "wasm32")]
fn main() {
    use eframe::wasm_bindgen::JsCast as _;

    // 패닉 발생 시 브라우저 콘솔에 읽기 쉬운 스택 트레이스 출력
    console_error_panic_hook::set_once();

    let web_options = eframe::WebOptions::default();

    wasm_bindgen_futures::spawn_local(async {
        let document = web_sys::window()
            .expect("브라우저 window 객체가 없습니다.")
            .document()
            .expect("document 객체가 없습니다.");

        let canvas = document
            .get_element_by_id("the_canvas_id")
            .expect("the_canvas_id 캔버스를 찾을 수 없습니다.")
            .dyn_into::<web_sys::HtmlCanvasElement>()
            .expect("요소가 HtmlCanvasElement가 아닙니다.");

        let start_result = eframe::WebRunner::new()
            .start(
                canvas,
                web_options,
                Box::new(|cc| Ok(Box::new(app::MyApp::new(cc)))),
            )
            .await;

        // 로딩 안내 요소 제거
        if let Some(loading_text) = document.get_element_by_id("loading_text") {
            match start_result {
                Ok(_) => loading_text.remove(),
                Err(e) => {
                    loading_text.set_inner_html(&format!(
                        "<p>앱 실행에 실패했습니다. 브라우저 콘솔을 확인하세요.</p><pre>{e:?}</pre>"
                    ));
                }
            }
        }
    });
}
```

---

## 17.4 `Trunk.toml`과 로컬 개발·최적화 빌드

`trunk serve`를 실행하면 코드를 수정할 때마다 자동으로 다시 빌드하고 브라우저를 새로고침해 줍니다.

```bash
# 로컬 개발 서버 실행 (기본 주소: http://127.0.0.1:8080)
trunk serve --open

# 배포용 릴리스 번들 생성 (dist/ 디렉터리에 출력)
trunk build --release
```

GitHub Pages처럼 하위 경로(`https://username.github.io/my-app/`)에 배포한다면 `Trunk.toml`에 `public_url`을 지정하거나 CLI 옵션으로 넘겨야 정적 자산 경로가 깨지지 않습니다.

```toml
# Trunk.toml
[build]
target = "index.html"
dist = "dist"
public_url = "./"

[serve]
address = "127.0.0.1"
port = 8080
```

`public_url = "./"`처럼 상대 경로를 사용하면 루트 도메인과 하위 경로 모두에서 무난하게 동작합니다.

---

## 17.5 웹 환경의 제약과 실전 대응 전략

브라우저는 데스크톱 OS보다 보안 샌드박스가 훨씬 엄격합니다. 아래 항목들은 네이티브에서는 잘 동작하지만 WASM 빌드나 실행 시 패닉·오류가 발생하기 쉬운 대표 사례입니다.

| 영역 | 웹 환경의 제약 | 권장 대응 방법 |
| --- | --- | --- |
| 시간 측정 | `std::time::Instant::now()`가 패닉 발생 | `web_time::Instant` 사용 |
| 스레드 | `std::thread::spawn` 기본 미지원 | `wasm_bindgen_futures::spawn_local`, Web Worker, 또는 `#[cfg]` 분기 |
| 파일 입출력 | 로컬 경로 직접 열기·쓰기 불가 | `rfd` 크레이트의 비동기 파일 대화상자(`AsyncFileDialog`) 사용 |
| 다중 창 | OS 새 창 생성 불가 (`ViewportClass::Embedded`) | 16장처럼 `egui::Window`로 폴백 |
| 한글 폰트 용량 | 10MB대 폰트를 `include_bytes!`로 넣으면 초기 로딩이 느려짐 | 서브셋(subset) 폰트 사용 또는 `fetch`로 비동기 로드 |
| HTTP 요청 | `reqwest` 동기 클라이언트 사용 불가 | `ehttp` 또는 비동기 `reqwest` 사용 |

특히 **폰트 용량 최적화**는 한글 egui 웹 앱의 체감 품질을 크게 좌우합니다. 상용 서비스나 공개 데모라면 전체 CJK 폰트 대신 KS X 1001(2,350자) 또는 자주 쓰는 글자만 추린 `woff2`/`ttf` 서브셋 폰트를 `include_bytes!`로 내장하면 수백 KB 수준으로 줄일 수 있습니다.

---

## 17.6 데스크톱 배포: 릴리스 빌드와 패키징

네이티브 데스크톱 배포는 릴리스 빌드부터 시작합니다.

```bash
cargo build --release
```

빌드가 끝나면 `target/release/` 아래에 실행 파일(`my_egui_app.exe` 또는 `my_egui_app`)이 생성됩니다. 여기에 실전 배포에 필요한 기본 설정 몇 가지를 더해 봅시다.

### 1) Windows에서 콘솔 창 숨기기

기본 설정으로 빌드하면 Windows에서 GUI 창 뒤에 검은색 콘솔 창이 함께 뜹니다. `src/main.rs` 맨 위에 아래 속성을 추가하면 릴리스 빌드에서 콘솔 창을 깔끔하게 숨길 수 있습니다.

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]
```

디버그 빌드(`cargo run`)에서는 여전히 콘솔 로그를 볼 수 있고, 릴리스 빌드(`cargo build --release`)에서만 콘솔이 사라지므로 개발 편의성을 해치지 않습니다.

### 2) 실행 파일 아이콘 임베딩

창 제목표시줄 아이콘은 `ViewportBuilder::with_icon(...)`으로 설정할 수 있지만, Windows 탐색기나 macOS Dock에 표시되는 **앱 파일 자체의 아이콘**은 OS별 패키징 단계에서 넣어 주어야 합니다.

- **Windows**: `build.rs`에서 `winres` 또는 `winresource` 크레이트로 `.ico` 파일을 리소스로 임베딩합니다.
- **macOS**: `.app` 번들 디렉터리 구조(`Contents/MacOS/`, `Contents/Resources/`, `Info.plist`)와 `.icns` 아이콘을 구성하거나 `cargo-bundle`을 활용합니다.
- **Linux**: `.desktop` 파일과 PNG 아이콘을 함께 배포하거나 AppImage/Flatpak으로 묶습니다.

### 3) GitHub Actions로 멀티 플랫폼 빌드 자동화

매번 수동으로 빌드하지 않고 GitHub Actions 워크플로로 웹(GitHub Pages)과 데스크톱 산출물을 자동 빌드하는 기본 예시입니다.

```yaml
# .github/workflows/release.yml
name: Build & Deploy

on:
  push:
    branches: ["main"]

jobs:
  build-wasm:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with:
          targets: wasm32-unknown-unknown
      - name: Install trunk
        run: cargo install --locked trunk
      - name: Build WASM bundle
        run: trunk build --release --public-url "./"
      - uses: actions/upload-artifact@v4
        with:
          name: web-dist
          path: dist

  build-desktop:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - name: Install Linux GUI deps
        if: runner.os == 'Linux'
        run: |
          sudo apt-get update
          sudo apt-get install -y libxcb-render0-dev libxcb-shape0-dev \
            libxcb-xfixes0-dev libxkbcommon-dev libgtk-3-dev
      - name: Release build
        run: cargo build --release
```

---

## 17.7 정적 웹 호스팅 배포

`trunk build --release`로 만들어진 `dist/` 폴더는 순수 정적 파일(HTML, JS, WASM)이므로 서버 런타임이 전혀 필요 없습니다.

- **GitHub Pages**: `dist/` 내용을 `gh-pages` 브랜치에 업로드하거나 `actions/deploy-pages`로 배포합니다.
- **Cloudflare Pages / Netlify**: 빌드 명령을 `trunk build --release`, 출력 디렉터리를 `dist`로 지정합니다.
- **MIME 타입 확인**: 자체 웹 서버(Nginx 등)를 쓴다면 `.wasm` 파일이 `application/wasm` MIME 타입으로 내려가는지 확인하세요. 타입이 다르면 브라우저가 스트리밍 컴파일을 거부할 수 있습니다.

---

## 요약

- `eframe`은 동일한 `App` 구현을 데스크톱에서는 `run_native`, 웹에서는 `WebRunner`로 실행합니다.
- `rustup target add wasm32-unknown-unknown`과 `trunk`를 설치하고, `Cargo.toml`에서 네이티브/WASM 전용 의존성을 `cfg(target_arch = "wasm32")`로 분리합니다.
- 웹에서는 `std::time::Instant`, `std::thread::spawn`, 직접 파일 경로 접근 등에 제약이 있으므로 `web-time`, `#[cfg]` 분기, `rfd` 비동기 API 등을 활용합니다.
- 데스크톱 배포에서는 `windows_subsystem = "windows"`, OS별 아이콘 패키징, `release` 프로필 최적화, CI 자동화를 챙기면 안정적입니다.
- `trunk build --release`로 생성된 `dist/` 폴더는 정적 호스팅 어디에나 간편하게 배포할 수 있습니다.

## 연습문제

1. **첫 WASM 빌드**: 앞서 만든 간단한 egui 앱에 `index.html`과 `#[cfg(target_arch = "wasm32")]` 진입점을 추가하고 `trunk serve --open`으로 브라우저에서 실행해 보세요.
2. **번들 크기 비교**: `[profile.release]`의 `opt-level`을 `"3"`, `"s"`, `"z"`로 각각 바꾸어 `trunk build --release`를 실행하고, `dist/` 안의 `.wasm` 파일 크기를 비교해 보세요.
3. **`web-time` 전환**: 앱 내부에서 `std::time::Instant`를 쓰는 부분을 `web_time::Instant`로 교체하고 데스크톱과 웹 양쪽에서 컴파일되는지 확인하세요.
4. **로딩 화면 커스터마이징**: `index.html`의 `#loading_text`에 CSS 스피너를 추가하고, 앱이 성공적으로 시작되면 자연스럽게 사라지도록 다듬어 보세요.
5. **콘솔 창 제어**: Windows 환경(또는 코드 점검)에서 `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]`를 추가했을 때 `cargo run`과 `cargo build --release`의 동작 차이를 설명해 보세요.

---

📖 [◀ 이전: 16장. 다중 뷰포트(Viewport)와 창 제어](ch16-다중뷰포트와창제어.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 실시간 시스템 모니터 대시보드 ▶](ch18-실전프로젝트모니터대시보드.md)
