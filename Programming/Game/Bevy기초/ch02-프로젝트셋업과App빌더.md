# 2장. 프로젝트 셋업과 App 빌더

[◀ 이전: 1장. Bevy와 ECS 개요](ch01-Bevy와ECS개요.md) | [📖 목차](00-목차.md) | [다음: 3장. Entity, Component, System 기초 ▶](ch03-Entity_Component_System기초.md)

---

이 장에서는 Bevy 0.15+ 개발 환경을 구축하고, Rust 게임 개발에서 가장 중요한 **컴파일 속도 최적화 설정**을 적용한 뒤, 첫 번째 실행 가능한 Bevy 애플리케이션을 만들어 봅니다. 아울러 Bevy의 진입점인 **`App` 빌더**의 구조와 `DefaultPlugins` / `MinimalPlugins`, 그리고 스케줄 파이프라인의 큰 그림을 파악합니다.

---

## 2.1 개발 환경 준비

### 2.1.1 Rust 툴체인 설치 및 업데이트

Bevy 0.15+는 Rust **1.83 이상**을 권장합니다. 이미 `rustup`이 설치되어 있다면 최신 안정(stable) 버전으로 업데이트합니다.

```bash
rustup update stable
rustc --version
cargo --version
```

실행 예시:

```text
rustc 1.85.0 (4d91de4e4 2025-02-17)
cargo 1.85.0 (d73d2caf9 2025-02-11)
```

### 2.1.2 운영체제별 필수 시스템 의존성

Windows와 macOS는 별도 패키지 설치 없이 바로 빌드되지만, **Linux(Ubuntu/Debian)** 환경에서는 오디오(ALSA), 입력(udev), 그래픽(X11/Wayland, Vulkan) 관련 개발 라이브러리를 먼저 설치해야 합니다.

| 운영체제 | 필수 설치 항목 |
|----------|----------------|
| **Windows 10/11** | Visual Studio Build Tools (`C++를 사용한 데스크톱 개발` 워크로드) |
| **macOS** | Xcode Command Line Tools (`xcode-select --install`) |
| **Ubuntu / Debian** | `sudo apt-get install g++ pkg-config libx11-dev libasound2-dev libudev-dev libxkbcommon-x11-0 libwayland-dev libxkbcommon-dev` |

---

## 2.2 새 프로젝트 생성과 빠른 컴파일 설정

### 2.2.1 프로젝트 생성

터미널에서 새 Rust 바이너리 프로젝트를 생성합니다.

```bash
cargo new bevy_hello
cd bevy_hello
```

### 2.2.2 `Cargo.toml` 최적화 설정

Bevy의 기본 디버그 빌드는 수백 개의 크레이트를 최적화 없이(`opt-level = 0`) 컴파일하므로, 첫 빌드도 오래 걸리고 실행 시 프레임레이트(FPS)가 크게 떨어질 수 있습니다. `Cargo.toml`에 **내 코드는 빠르게 증분 빌드하고, 외부 의존성(Bevy)은 미리 최적화해 두는** 설정을 반드시 추가하세요.

```toml
[package]
name = "bevy_hello"
version = "0.1.0"
edition = "2021"

[dependencies]
bevy = { version = "0.15", features = ["dynamic_linking"] }

# 개발 모드에서 내 코드의 컴파일 속도와 디버깅 편의성을 유지합니다.
[profile.dev]
opt-level = 1

# Bevy를 포함한 외부 의존성은 최적화 레벨 3으로 빌드해 런타임 FPS를 확보합니다.
[profile.dev.package."*"]
opt-level = 3

# 배포(release) 빌드 시 용량과 성능을 최적화합니다.
[profile.release]
lto = "thin"
codegen-units = 1
```

> [!WARNING]
> `features = ["dynamic_linking"]`은 **개발 중 증분 링크 시간을 극적으로 단축**해 주지만, 배포(`--release`)할 때는 반드시 제거해야 합니다. 동적 링킹이 켜진 상태로 배포하면 `bevy_dylib` 공유 라이브러리를 함께 배포해야 하므로 단일 실행 파일로 동작하지 않습니다.

### 2.2.3 고속 링커 설정 (`.cargo/config.toml`)

기본 링커 대신 **LLD(Windows/Linux)** 또는 **Mold(Linux)**를 사용하면 링크 시간이 수 초에서 1초 미만으로 줄어듭니다. 프로젝트 루트에 `.cargo/config.toml` 파일을 만들고 환경에 맞는 설정을 넣습니다.

```toml
# Windows (rust-lld 사용)
[target.x86_64-pc-windows-msvc]
linker = "rust-lld.exe"

# Linux (clang + lld 또는 mold 사용)
# [target.x86_64-unknown-linux-gnu]
# linker = "clang"
# rustflags = ["-C", "link-arg=-fuse-ld=lld"]
```

---

## 2.3 첫 번째 Bevy 애플리케이션 실행하기

`src/main.rs`를 열고 아래 코드를 작성합니다. 2D 카메라와 중앙에 놓인 파란색 사각형 스프라이트, 그리고 시작 로그를 출력하는 가장 깔끔한 Bevy 0.15+ 예제입니다.

```rust
use bevy::prelude::*;

fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_systems(Startup, setup)
        .add_systems(Update, greet_once_per_second)
        .run();
}

fn setup(mut commands: Commands) {
    // 2D 카메라 스폰 (Required Components로 Transform 등이 자동 부착됨)
    commands.spawn(Camera2d);

    // 텍스처 없이 단색 사각형 스프라이트 스폰
    commands.spawn(Sprite::from_color(
        Color::srgb(0.20, 0.55, 0.95),
        Vec2::new(160.0, 160.0),
    ));

    info!("Bevy 씬 초기화 완료!");
}

fn greet_once_per_second(time: Res<Time>, mut timer: Local<f32>) {
    *timer += time.delta_secs();
    if *timer >= 1.0 {
        *timer = 0.0;
        info!("경과 시간: {:.2}초", time.elapsed_secs());
    }
}
```

> [!NOTE]
> `Local<T>`는 **해당 시스템 함수 전용**으로 유지되는 내부 상태입니다. 전역 리소스를 만들 만큼 중요하지 않은 타이머나 카운터를 보관할 때 매우 유용합니다.

터미널에서 실행합니다.

```bash
cargo run
```

첫 빌드는 Bevy 전체를 컴파일하므로 PC 사양에 따라 1~3분 정도 걸리지만, 이후 `src/main.rs`만 수정하면 1~3초 안에 다시 실행됩니다.

```text
2025-02-20T10:12:04.112841Z  INFO bevy_diagnostic::system_information_diagnostics_plugin: SystemInfo { ... }
2025-02-20T10:12:04.398201Z  INFO bevy_render::renderer: AdapterInfo { name: "...", backend: Vulkan }
2025-02-20T10:12:04.510443Z  INFO bevy_hello: Bevy 씬 초기화 완료!
2025-02-20T10:12:05.512008Z  INFO bevy_hello: 경과 시간: 1.00초
2025-02-20T10:12:06.512914Z  INFO bevy_hello: 경과 시간: 2.00초
```

화면 중앙에 선명한 파란색 사각형이 그려진 창이 열리면 성공입니다!

---

## 2.4 `App` 빌더 완전 해부

Bevy에서 `App`은 게임의 **모든 월드, 리소스, 플러그인, 스케줄, 실행 루프를 조립하는 빌더 객체**입니다. 메서드 체이닝 패턴으로 앱의 구성을 선언적으로 작성합니다.

| 메서드 | 역할 | 대표 사용 예시 |
|--------|------|----------------|
| `App::new()` | 빈 앱 인스턴스 생성 | 모든 Bevy 앱의 시작점 |
| `.add_plugins(...)` | 플러그인 또는 `PluginGroup` 등록 | `.add_plugins(DefaultPlugins)` |
| `.add_systems(Schedule, ...)` | 특정 스케줄에 시스템 등록 | `.add_systems(Update, (move_player, check_hit))` |
| `.insert_resource(val)` | 초기값을 직접 지정해 전역 리소스 등록 | `.insert_resource(ClearColor(Color::BLACK))` |
| `.init_resource::<T>()` | `Default` 구현으로 전역 리소스 등록 | `.init_resource::<Score>()` |
| `.add_event::<T>()` | 이벤트 타입 등록 | `.add_event::<DamageEvent>()` |
| `.init_state::<S>()` | 게임 상태 머신(`States`) 등록 | `.init_state::<GameState>()` |
| `.run()` | 앱 실행 (창 이벤트 루프 소유) | 빌더 체인의 마지막 호출 |

### 2.4.1 `DefaultPlugins` 커스터마이징

`DefaultPlugins`는 창, 입력, 렌더링, 오디오, UI, 에셋 등 게임 개발에 필요한 모든 표준 플러그인 묶음(`PluginGroup`)입니다. `.set(...)` 메서드를 사용하면 특정 플러그인의 기본 설정만 덮어쓸 수 있습니다.

```rust
use bevy::prelude::*;
use bevy::window::{PresentMode, WindowResolution};

fn main() {
    App::new()
        .add_plugins(DefaultPlugins.set(WindowPlugin {
            primary_window: Some(Window {
                title: "나의 첫 Bevy 게임".into(),
                resolution: WindowResolution::new(1280.0, 720.0),
                present_mode: PresentMode::AutoVsync,
                resizable: false,
                ..default()
            }),
            ..default()
        }))
        .insert_resource(ClearColor(Color::srgb(0.08, 0.10, 0.14)))
        .run();
}
```

### 2.4.2 `DefaultPlugins` vs `MinimalPlugins`

모든 Bevy 앱이 창과 GPU를 필요로 하는 것은 아닙니다. 상황에 따라 적합한 플러그인 그룹을 선택합니다.

| 플러그인 그룹 | 포함 기능 | 주요 용도 |
|---------------|-----------|-----------|
| **`DefaultPlugins`** | 창, 입력, 2D/3D 렌더러, 오디오, UI, 에셋, 로그, 시간 | 일반 데스크톱/모바일/웹 게임 |
| **`MinimalPlugins`** | 시간, 태스크 풀, 기본 스케줄 러너 (`ScheduleRunnerPlugin`) | 헤드리스 게임 서버, 시뮬레이션, 유닛 테스트 |

예를 들어 단위 테스트나 멀티플레이어 서버에서는 다음처럼 `MinimalPlugins`만으로 ECS 로직을 초고속으로 구동할 수 있습니다.

```rust
App::new()
    .add_plugins(MinimalPlugins)
    .add_systems(Update, simulate_physics)
    .run();
```

---

## 2.5 Bevy 스케줄 실행 파이프라인 미리 보기

`App::run()`이 호출되면 Bevy는 등록된 시스템들을 정해진 **스케줄(Schedule)** 순서에 따라 실행합니다. 아래 다이어그램은 앱 시작부터 매 프레임 반복되는 실행 흐름을 한눈에 보여줍니다.

![Bevy 스케줄 실행 파이프라인](images/bevy-schedule-pipeline.svg)

- **Startup 스케줄 (앱 시작 시 1회)**: `PreStartup` → `Startup` → `PostStartup`
  - 카메라, 초기 플레이어, UI 레이아웃, 에셋 로드 시작 등은 보통 `Startup`에 등록합니다.
- **Main Loop 스케줄 (매 프레임 반복)**:
  - `First`: 시간(`Time`) 갱신 및 내부 이벤트 초기화
  - `PreUpdate`: 키보드·마우스·창 이벤트 수집 및 에셋 로드 상태 반영
  - `StateTransition`: `OnExit` / `OnEnter` 게임 상태 전환 시스템 실행
  - `FixedMain`: 물리 시뮬레이션처럼 **고정된 시간 간격(기본 64Hz)**이 필요한 로직 실행 (`FixedFirst` → `FixedPreUpdate` → `FixedUpdate` → `FixedPostUpdate` → `FixedLast`)
  - `Update`: 일반 게임 플레이, 입력 반응, 이동, 애니메이션 등 대부분의 시스템 등록
  - `PostUpdate`: `Transform` → `GlobalTransform` 부모-자식 계층 전파, 카메라 투영 계산
  - `Last`: 프레임 종료 직전의 정리 작업

> [!TIP]
> 6장에서는 `SystemSet`, `.before()`/`.after()`, `run_if(...)`를 사용해 같은 스케줄 안에서 시스템 실행 순서를 정밀하게 제어하는 방법을 자세히 배웁니다.

---

## 2.6 프로젝트 폴더 구조 권장안

프로젝트가 커지기 전에 아래처럼 기능(도메인) 단위로 모듈을 나눌 준비를 해두면 15장의 커스텀 플러그인 설계로 자연스럽게 이어집니다.

```text
bevy_hello/
├── .cargo/
│   └── config.toml      # 고속 링커 설정
├── assets/              # 이미지, 폰트, 오디오, 셰이더, 씬 파일
│   ├── sprites/
│   └── audio/
├── src/
│   ├── main.rs          # App 빌더 및 플러그인 조립
│   ├── player.rs        # 플레이어 컴포넌트·시스템·플러그인
│   └── enemy.rs         # 적 컴포넌트·시스템·플러그인
└── Cargo.toml
```

---

## 요약

- Linux 환경에서는 빌드 전 X11, Wayland, ALSA, udev 개발 패키지를 설치해야 한다.
- `Cargo.toml`에서 `[profile.dev] opt-level = 1`, `[profile.dev.package."*"] opt-level = 3`, 개발 중 `dynamic_linking` 기능을 조합하면 **빠른 컴파일과 높은 FPS**를 동시에 얻을 수 있다.
- **`App`** 빌더는 플러그인, 리소스, 이벤트, 상태, 시스템을 체이닝으로 등록하며 `.run()`으로 메인 루프를 시작한다.
- 창/렌더링이 있는 게임은 `DefaultPlugins`, 서버/시뮬레이션은 `MinimalPlugins`를 사용한다.
- Bevy는 `Startup` 3단계 실행 후 `First`부터 `Last`까지의 `Main Loop` 스케줄을 매 프레임 반복한다.

---

## 연습문제

1. `WindowPlugin`을 커스터마이징하여 창 제목을 `"ECS Playground"`, 해상도를 `960 × 540`으로 설정하고 배경색(`ClearColor`)을 어두운 남색(`Color::srgb(0.05, 0.08, 0.16)`)으로 변경해 보세요.
2. 2.3절의 예제에서 `Startup`에 두 개의 시스템을 추가하되 하나는 `PreStartup`, 하나는 `PostStartup`에 등록하고 각각 `info!` 로그를 출력해 **실행 순서가 `PreStartup` → `Startup` → `PostStartup`임을 확인**해 보세요.
3. `cargo run`으로 개발 빌드를 실행한 뒤, `Cargo.toml`의 `[profile.dev.package."*"]` 옵션을 주석 처리했을 때와 비교해 체감 컴파일 시간이나 프레임 반응 차이가 있는지 관찰해 보세요.
4. `Cargo.toml`에서 `dynamic_linking` 기능을 배포(`--release`) 시 제거해야 하는 이유를 설명하고, 이를 실수 없이 관리하기 위한 Cargo feature 설계 방법을 생각해 보세요. (힌트: `[features] dev = ["bevy/dynamic_linking"]` 패턴)

---

[◀ 이전: 1장. Bevy와 ECS 개요](ch01-Bevy와ECS개요.md) | [📖 목차](00-목차.md) | [다음: 3장. Entity, Component, System 기초 ▶](ch03-Entity_Component_System기초.md)
