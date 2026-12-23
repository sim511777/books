# 17장. 성능 최적화, WASM과 배포

[◀ 이전: 16장. 셰이더와 WGSL 기초](ch16-셰이더와WGSL기초.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 2D 탑다운 슈터 프로젝트 ▶](ch18-실전2D탑다운슈터프로젝트.md)

---

Bevy는 Rust 기반의 고성능 엔진이지만, 개발 과정에서 흔히 마주치는 두 가지 벽이 있습니다. 하나는 **느린 증분 컴파일 속도**, 다른 하나는 **웹(WASM) 빌드 및 배포 시 발생하는 플랫폼 제약**입니다.

이 장에서는 개발 생산성을 극적으로 끌어올리는 컴파일 최적화 설정, 런타임 ECS/렌더링 프로파일링 기법, 그리고 `trunk`와 `wasm-bindgen`을 이용해 브라우저에 게임을 배포하는 실전 워크플로우를 정리합니다.

---

## 17.1 컴파일 속도 최적화 (개발 환경 필수 세팅)

Rust 프로젝트에서 `bevy`는 의존성이 크기 때문에 기본 설정 그대로 빌드하면 디버그 모드에서도 프레임이 떨어지거나 링크 시간이 길어집니다.

### 1) `Cargo.toml` 최적화 프로파일

가장 효과가 큰 설정은 **내 코드는 빠르게 컴파일(`opt-level = 1`)하고, Bevy와 의존성 크레이트는 한 번만 강하게 최적화(`opt-level = 3`)**하는 것입니다.

```toml
[package]
name = "my_bevy_game"
version = "0.1.0"
edition = "2021"

[dependencies]
bevy = { version = "0.15", features = ["dynamic_linking"] }

# 내 코드는 약한 최적화로 빠른 증분 컴파일 + 적절한 런타임 속도
[profile.dev]
opt-level = 1

# Bevy와 외부 의존성은 최대 최적화 (최초 1회만 컴파일됨)
[profile.dev.package."*"]
opt-level = 3
```

> [!WARNING]
> **`dynamic_linking`은 배포 시 반드시 제거하세요.** `dynamic_linking` 피처는 `libbevy_dylib`를 동적 링크해 재컴파일 시간을 수 초 단위로 줄여 주지만, 릴리스 빌드나 WASM 빌드에서는 지원되지 않거나 DLL/so 파일 배포가 복잡해집니다.

권장 패턴은 `Cargo.toml`의 `dev` 프로파일 실행 시에만 `--features bevy/dynamic_linking`을 넘기거나, 아래와 같이 커스텀 피처를 두는 것입니다.

```toml
[features]
default = []
dev = ["bevy/dynamic_linking", "bevy/file_watcher"]
```

```bash
# 개발 중 실행
cargo run --features dev

# 릴리스 빌드 (dynamic_linking 자동 제외)
cargo build --release
```

### 2) 고속 링커(`lld`, `mold`) 설정

컴파일의 마지막 단계인 링크(link)가 전체 대기 시간의 절반 이상을 차지할 수 있습니다. `.cargo/config.toml`에 OS별 고속 링커를 지정하면 체감 속도가 크게 빨라집니다.

```toml
# .cargo/config.toml

# Windows (rustup/LLVM lld 사용 권장: cargo install -f cargo-binutils 또는 Visual Studio LLVM)
[target.x86_64-pc-windows-msvc]
linker = "rust-lld.exe"

# Linux (mold 또는 clang + lld)
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# macOS (기본 링커 ld가 이미 빠르며 필요시 lld 사용)
[target.aarch64-apple-darwin]
rustflags = ["-C", "link-arg=-fuse-ld=/opt/homebrew/opt/lld/bin/ld64.lld"]
```

### 3) 불필요한 Bevy 기본 피처 제거

2D 전용 게임이라면 3D PBR, glTF, 애니메이션 등 쓰지 않는 모듈을 꺼서 컴파일 시간과 바이너리 크기를 동시에 줄일 수 있습니다.

```toml
[dependencies]
bevy = { version = "0.15", default-features = false, features = [
    "bevy_winit",
    "bevy_render",
    "bevy_core_pipeline",
    "bevy_sprite",
    "bevy_asset",
    "bevy_text",
    "bevy_ui",
    "bevy_audio",
    "png",
    "vorbis",
    "default_font",
] }
```

---

## 17.2 런타임 성능 최적화와 프로파일링

측정 없는 최적화는 금물입니다. 먼저 프레임 타임과 병목 시스템을 눈으로 확인하는 것부터 시작합니다.

### 1) 내장 진단 플러그인 (`FrameTimeDiagnosticsPlugin`)

가장 간편하게 FPS와 엔티티 수를 로그로 확인하는 방법입니다.

```rust
use bevy::diagnostic::{
    EntityCountDiagnosticsPlugin, FrameTimeDiagnosticsPlugin, LogDiagnosticsPlugin,
};
use bevy::prelude::*;

fn main() {
    App::new()
        .add_plugins((
            DefaultPlugins,
            FrameTimeDiagnosticsPlugin,
            EntityCountDiagnosticsPlugin,
            LogDiagnosticsPlugin::default(),
        ))
        .run();
}
```

출력 예시:

```text
INFO bevy_diagnostic::system_information_diagnostics_plugin: SystemInfo { ... }
INFO bevy_diagnostic: fps                        : 144.012412 (avg 143.920115)
INFO bevy_diagnostic: frame_time                 :   6.943821ms (avg   6.948102ms)
INFO bevy_diagnostic: entity_count               : 1240.000000
```

더 정밀한 시스템별 실행 시간 추적이 필요하다면 `trace_tracy` 피처를 켜고 [Tracy Profiler](https://github.com/wolfpld/tracy)로 연결해 각 시스템이 몇 마이크로초(µs)를 소비하는지 타임라인으로 확인합니다.

```bash
cargo run --release --features bevy/trace_tracy
```

### 2) ECS 성능 베스트 프랙티스

| 최적화 항목 | 피해야 할 패턴 | 권장 패턴 |
|-------------|----------------|-----------|
| 변경 감지 | 매 프레임 모든 엔티티의 UI 텍스트/머티리얼 덮어쓰기 | `Query<..., Changed<Health>>` 필터로 변경된 엔티티만 갱신 |
| 저장소 선택 | 수시로 추가/삭제되는 버프·상태 컴포넌트에 기본 `Table` 사용 | `#[component(storage = "SparseSet")]` 지정해 아키타입 이동 비용 제거 |
| 대량 연산 | 수만 개 파티클/총알의 단일 스레드 `for` 루프 | `query.par_iter_mut().for_each(...)` 병렬 반복 |
| `Commands` 남발 | 수천 개 엔티티를 매 프레임 `spawn`/`despawn` | 오브젝트 풀링(비활성 컴포넌트/`Visibility::Hidden`) 또는 배치 스폰 |
| 쿼리 충돌 방지 | 동일 엔티티의 같은 컴포넌트에 중복 `&mut` 쿼리 | `ParamSet` 또는 `With`/`Without` 서로소 필터 적용 |

> [!TIP]
> `Changed<T>`는 컴포넌트에 `DerefMut`(&mut)로 **접근만 해도** 변경 플래그를 세웁니다. 값이 실제로 달라졌을 때만 `if *hp != new_hp { *hp = new_hp; }`처럼 대입하면 불필요한 후속 시스템 실행을 막을 수 있습니다.

---

## 17.3 WASM 빌드와 웹 배포 (`trunk` + `wasm-bindgen`)

Bevy 게임은 WebAssembly(`wasm32-unknown-unknown`)로 컴파일해 설치 없이 브라우저에서 바로 실행할 수 있습니다.

### 1) 필수 도구 설치

```bash
rustup target add wasm32-unknown-unknown
cargo install --locked trunk
```

### 2) `index.html`과 `Trunk.toml` 작성

프로젝트 루트에 `index.html`을 만듭니다. `data-trunk` 지시어를 통해 `assets/` 폴더를 결과물 디렉터리(`dist/`)로 자동 복사합니다.

```html
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Bevy WASM 게임</title>
    <link data-trunk rel="copy-dir" href="assets" />
    <style>
      html, body {
        margin: 0;
        padding: 0;
        width: 100%;
        height: 100%;
        overflow: hidden;
        background-color: #11131a;
        display: flex;
        align-items: center;
        justify-content: center;
      }
      canvas {
        display: block;
        outline: none;
      }
    </style>
  </head>
  <body></body>
</html>
```

`Trunk.toml`에서 개발 서버 포트와 공개 경로(GitHub Pages 등 서브 경로 배포 시 유용)를 설정합니다.

```toml
[build]
target = "index.html"
dist = "dist"
# GitHub Pages 저장소 이름이 my-game이라면 public_url = "/my-game/"
public_url = "/"

[serve]
port = 8080
open = false
```

### 3) WASM 전용 `Cargo.toml` 조정

브라우저에서는 `meta` 파일 체크(`AssetMetaCheck`)가 불필요한 404 콘솔 경고를 내므로 코드에서 끄고, WASM 바이너리 크기를 줄이기 위한 릴리스 프로파일을 추가합니다.

```rust
fn main() {
    App::new()
        .add_plugins(
            DefaultPlugins
                .set(AssetPlugin {
                    meta_check: bevy::asset::AssetMetaCheck::Never,
                    ..default()
                })
                .set(WindowPlugin {
                    primary_window: Some(Window {
                        title: "My Bevy Game".into(),
                        fit_canvas_to_parent: true,
                        prevent_default_event_handling: false,
                        ..default()
                    }),
                    ..default()
                }),
        )
        .run();
}
```

```toml
[profile.wasm-release]
inherits = "release"
opt-level = "z"      # 바이너리 크기 최소화 (속도 우선이면 "s" 또는 3)
lto = "fat"
codegen-units = 1
strip = "debuginfo"
```

### 4) 로컬 실행 및 배포 빌드

```bash
# 로컬 개발 서버 실행 (http://127.0.0.1:8080)
trunk serve

# 배포용 WASM 번들 생성 (dist/ 폴더에 index.html, .wasm, .js, assets/ 생성)
trunk build --release --cargo-profile wasm-release
```

> [!IMPORTANT]
> **웹 환경 주의사항 3가지**
> 1. **오디오 자동 재생 차단**: 브라우저 정책상 사용자 클릭/키 입력 전에는 `AudioContext`가 일시정지 상태입니다. 타이틀 화면에서 "시작" 버튼을 누른 뒤에 BGM을 재생하세요.
> 2. **파일 시스템 접근 불가**: `std::fs` 대신 반드시 `AssetServer`를 사용하세요.
> 3. **스레드 제약**: 기본 WASM 빌드는 단일 스레드(`SharedArrayBuffer` 미사용)로 동작하므로, `std::thread::spawn`은 패닉을 일으킵니다.

---

## 17.4 데스크톱 릴리스 패키징 체크리스트

데스크톱 실행 파일을 배포할 때는 다음 릴리스 프로파일로 빌드하면 성능과 용량 균형이 좋습니다.

```toml
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
strip = true
```

```bash
cargo build --release
```

배포 폴더 구성 예시:

```text
my_game_release/
├── my_game.exe          # (Linux/macOS는 실행 권한 포함된 바이너리)
└── assets/              # 이미지, 오디오, 폰트, 셰이더 파일
```

| 점검 항목 | 확인 내용 |
|-----------|-----------|
| `dynamic_linking` 제거 | `Cargo.toml` 기본 피처에 남아 있지 않은지 확인 |
| 에셋 경로 | Windows/Linux/macOS 대소문자 구분 일치 (`Hero.png` vs `hero.png`) |
| Windows 콘솔 창 숨김 | 릴리스 시 `main.rs` 상단에 `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` 추가 |
| `wasm-opt` | WASM 배포 시 `trunk`가 자동으로 `wasm-opt` 최적화를 수행하는지 확인 (`data-wasm-opt="z"`) |

---

## 요약

- 개발 중에는 `profile.dev`를 `opt-level = 1`, `profile.dev.package."*"`를 `opt-level = 3`으로 두고 `dynamic_linking`과 고속 링커(`lld`/`mold`)를 사용하면 컴파일과 실행 속도 모두 잡을 수 있습니다.
- `FrameTimeDiagnosticsPlugin`, `EntityCountDiagnosticsPlugin`, `trace_tracy`로 병목을 먼저 측정한 뒤 `Changed<T>`, `SparseSet`, `par_iter_mut` 등을 적용합니다.
- `trunk serve` / `trunk build --release`로 Bevy 게임을 손쉽게 WASM으로 빌드해 웹에 배포할 수 있으며, `AssetMetaCheck::Never`와 `fit_canvas_to_parent: true`를 설정하는 것이 좋습니다.
- 릴리스 패키징 시에는 `dynamic_linking`을 제외하고 에셋 폴더를 함께 묶으며 대소문자 일치 여부를 꼭 검증하세요.

## 연습문제

1. 현재 프로젝트의 `.cargo/config.toml`에 OS에 맞는 고속 링커를 설정하고, `src/main.rs`의 주석 한 줄을 바꾼 뒤의 증분 컴파일 시간을 설정 전후로 비교해 보세요.
2. `FrameTimeDiagnosticsPlugin`과 `EntityCountDiagnosticsPlugin`을 추가해 실행 로그에서 평균 프레임 타임(ms)과 엔티티 수를 확인해 보세요.
3. `Changed<T>` 필터 없이 매 프레임 텍스트를 갱신하는 시스템과 `Changed<T>`를 적용한 시스템의 차이를 코드로 작성하고, `DerefMut` 접근만으로 변경 플래그가 세워지는 함정을 피하는 조건문을 넣어 보세요.
4. `index.html`과 `Trunk.toml`을 추가한 뒤 `trunk serve`로 브라우저에서 Bevy 앱을 실행해 보고, `dist/` 폴더에 생성된 `.wasm` 파일 크기를 확인해 보세요.

---

[◀ 이전: 16장. 셰이더와 WGSL 기초](ch16-셰이더와WGSL기초.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 2D 탑다운 슈터 프로젝트 ▶](ch18-실전2D탑다운슈터프로젝트.md)
