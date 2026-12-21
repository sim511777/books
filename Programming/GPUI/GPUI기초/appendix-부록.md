# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 마크다운 메모 앱 만들기](ch18-실전프로젝트마크다운메모앱만들기.md) | [목차](00-목차.md)

---

이 부록은 실전에서 GPUI 프로젝트를 구축하고 유지보수할 때 빠르게 찾아볼 수 있도록 정리한 종합 레퍼런스입니다. 플랫폼별 빌드 환경 설정과 트러블슈팅, 핵심 타입·트레이트·메서드 치트시트, `Styled` 메서드와 CSS/Tailwind 대응표, Rust GUI 프레임워크 4종 상세 비교, 구버전 GPUI API 변천사, 그리고 공식 참고 자료를 담았습니다.

---

## A. 플랫폼별 빌드 환경 빠른 설정표

GPUI는 각 운영체제의 네이티브 창 시스템과 GPU 백엔드(macOS Metal, Windows DirectX 11, Linux Vulkan)에 직접 링크하므로 OS별 시스템 개발 패키지 설치가 선행되어야 합니다.

| 플랫폼 | 렌더링 백엔드 | 필수 도구 및 시스템 패키지 | 참고 환경변수 / 주의사항 |
| --- | --- | --- | --- |
| **macOS** (Apple Silicon / Intel) | Metal (AppKit) | `xcode-select --install` 및 전체 Xcode 설치 권장 (`xcrun metal` 셰이더 컴파일러 포함) | `DEVELOPER_DIR`이 CommandLineTools만 가리키면 Metal 셰이더 빌드 실패 → `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` |
| **Windows** (10 / 11, x64 / ARM64) | DirectX 11 (Win32) | Visual Studio Build Tools("C++를 사용한 데스크톱 개발" 워크로드 + Windows 10/11 SDK), MSVC 툴체인 (`x86_64-pc-windows-msvc`) | 릴리스 콘솔 창 숨김: `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]`. GNU 툴체인보다 MSVC 권장 |
| **Ubuntu / Debian** | Vulkan (Wayland / X11) | `sudo apt install build-essential pkg-config cmake libasound2-dev libfontconfig1-dev libwayland-dev libxkbcommon-dev libxkbcommon-x11-dev libxcb1-dev libvulkan-dev vulkan-validationlayers` | Wayland/X11 자동 감지. GPU 벤더별 Vulkan ICD(`mesa-vulkan-drivers` 등) 필수 |
| **Fedora** | Vulkan (Wayland / X11) | `sudo dnf install gcc-c++ pkgconf-pkg-config cmake alsa-lib-devel fontconfig-devel wayland-devel libxkbcommon-devel libxkbcommon-x11-devel libxcb-devel vulkan-loader-devel` | 기본 Wayland 세션 지원. NVIDIA 환경은 최신 독점 Vulkan 드라이버 확인 |
| **Arch Linux** | Vulkan (Wayland / X11) | `sudo pacman -S base-devel pkgconf cmake alsa-lib fontconfig wayland libxkbcommon libxkbcommon-x11 libxcb vulkan-icd-loader` | GPU에 맞춰 `vulkan-radeon`, `vulkan-intel`, `nvidia-utils` 중 하나 필수 설치 |

### 플랫폼별 환경 검증과 자주 겪는 빌드 오류 해결

```bash
# 1. Rust 안정(stable) 툴체인 최신화
rustup update stable
rustc --version

# 2. Linux에서 Vulkan 드라이버 정상 인식 여부 확인
vulkaninfo --summary

# 3. 상세 런타임 로그 확인 (창 생성·Vulkan 초기화 디버깅)
RUST_LOG=gpui=debug cargo run
```

- **macOS `metal: error: cannot execute tool 'metal'`**: Command Line Tools만 설치되어 있을 때 발생합니다. App Store에서 Xcode를 설치한 뒤 `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`를 실행하고 `sudo xcodebuild -license accept`로 라이선스에 동의하세요.
- **Windows `link.exe not found`**: Visual Studio Installer에서 "MSVC v143 빌드 도구"와 "Windows 10/11 SDK"가 체크되어 있는지 확인하고, 새 터미널을 열어 다시 빌드하세요.
- **Linux 가상 머신/원격 환경 Vulkan 초기화 실패**: 하드웨어 GPU 패스스루가 없는 VM이라면 `mesa-vulkan-drivers`에 포함된 소프트웨어 Vulkan 드라이버(`lavapipe`)가 활성화되어 있는지 확인하세요. Wayland 문제가 의심되면 `WAYLAND_DISPLAY="" cargo run`으로 X11 백엔드를 강제 시험해 볼 수 있습니다.

### 빠른 개발 증분 빌드를 위한 `.cargo/config.toml` 예시

GPUI는 의존 크레이트가 많으므로 개발 중 링크 시간을 줄이기 위해 프로젝트 루트의 `.cargo/config.toml`에 고속 링커(`lld` 또는 `mold`)를 설정해 두면 반복 빌드 속도가 크게 개선됩니다.

```toml
# Linux (mold 또는 lld 설치 시)
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# Windows (llvm-tools 또는 rust-lld 활용 시)
[target.x86_64-pc-windows-msvc]
rustflags = ["-C", "link-arg=/DEBUG:FASTLINK"]
```

> **참고**: `.cargo/config.toml`의 `rustflags` 설정은 팀원마다 설치된 링커가 다를 수 있으므로 개인 환경 파일로 관리하거나 CI와 분리하는 편이 안전합니다.

---

## B. GPUI 핵심 타입·트레이트·메서드 치트시트

현대 GPUI(0.2+ 통합 `Entity` API)에서 자주 사용하는 핵심 타입, 트레이트, 메서드를 역할별로 정리했습니다.

| 분류 | 타입 / 트레이트 | 핵심 메서드·패턴 | 역할 및 설명 |
| --- | --- | --- | --- |
| **컨텍스트** | `App` | `cx.new(...)`, `cx.open_window(...)`, `cx.bind_keys(...)`, `cx.set_global(...)` | 앱 전역 상태와 모든 `Entity<T>` 저장소를 소유하는 최상위 컨텍스트 |
| **컨텍스트** | `Window` | `window.focus(&handle, cx)`, `window.bounds()`, `window.refresh()`, `window.dispatch_action(...)` | 특정 OS 창의 레이아웃·페인트·포커스·입력 상태를 관리하는 컨텍스트 |
| **컨텍스트** | `Context<T>` | `cx.notify()`, `cx.emit(ev)`, `cx.listener(...)`, `cx.observe(...)`, `cx.subscribe(...)`, `cx.spawn(...)` | 엔티티 `T`의 메서드·`Render` 내부에서 전달되는 전용 컨텍스트 (`Deref<Target = App>`) |
| **상태 핸들** | `Entity<T>` | `entity.read(cx)`, `entity.update(cx, \|this, cx\| ...)`, `entity.downgrade()` | `App` 내부 상태 `T`에 대한 강한 참조 핸들 (복제 비용 O(1)) |
| **상태 핸들** | `WeakEntity<T>` | `weak.upgrade()`, `weak.update(cx, \|this, cx\| ...)` | 순환 참조 방지 및 비동기 태스크 안전 접근용 약한 참조 핸들 |
| **렌더링** | `Render` | `fn render(&mut self, window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement` | 상태를 유지하는 뷰(`Entity<V>`)가 매 갱신 시 요소 트리를 반환하기 위해 구현 |
| **렌더링** | `RenderOnce` | `#[derive(IntoElement)]`, `fn render(self, window: &mut Window, cx: &mut App) -> impl IntoElement` | 자체 상태 없이 소비되며 한 번 그려지는 경량 재사용 컴포넌트 |
| **저수준 UI** | `Element` | `request_layout`, `prepaint`, `paint` | Taffy 레이아웃 요청부터 GPU 페인트 명령까지 직접 제어하는 저수준 트레이트 |
| **이벤트** | `EventEmitter<E>` | `impl EventEmitter<MyEvent> for MyEntity {}` + `cx.emit(MyEvent)` | 엔티티가 타입 안전한 도메인 이벤트를 외부 구독자에게 발행하도록 선언 |
| **생명주기** | `Subscription` | `_subs: Vec<Subscription>` 보관 또는 `.detach()` | `observe`/`subscribe` 등록 핸들. 드롭 시 자동 해제되므로 필드에 보관 필수 |
| **전역 상태** | `Global` | `cx.set_global(v)`, `cx.global::<G>()`, `cx.global_mut::<G>()`, `cx.observe_global::<G>(...)` | 테마·설정·서비스 싱글톤을 앱 전역에 저장하고 변경을 구독 |
| **입력·액션** | `FocusHandle` / `Focusable` | `cx.focus_handle()`, `.track_focus(&handle)`, `window.focus(&handle, cx)` | 키보드 포커스 트리와 액션 버블링 경로를 구성하는 핸들 |
| **입력·액션** | `KeyBinding` / `actions!` | `actions!(ns, [ActA]);`, `KeyBinding::new("cmd-s", ActA, Some("Ctx"))` | 단축키 문자열과 컨텍스트를 타입 안전한 액션에 매핑 |
| **비동기** | `AsyncApp` / `Task<T>` | `cx.spawn(async move \|this, cx\| ...)`, `cx.background_executor().spawn(...)`, `.detach()` | UI 스레드와 백그라운드 스레드 풀 간 비동기 작업 관리. `Task` 드롭 시 자동 취소 |
| **가상화** | `uniform_list` | `uniform_list("id", count, cx.processor(\|this, range, w, cx\| ...))` | 고정 높이 대량 항목 중 뷰포트에 보이는 범위만 생성·렌더링 |
| **테스트** | `TestAppContext` / `VisualTestContext` | `#[gpui::test]`, `cx.run_until_parked()`, `advance_clock(...)`, `simulate_keystrokes(...)` | GPU/디스플레이 없이 결정론적으로 엔티티와 UI를 검증하는 테스트 컨텍스트 |

### 상황별 핵심 코드 패턴 빠른 참조

```rust
// 1. 엔티티 생성, 읽기, 갱신
let counter: Entity<Counter> = cx.new(|_cx| Counter { value: 0 });
let current = counter.read(cx).value;
counter.update(cx, |this, cx| {
    this.value += 1;
    cx.notify();
});

// 2. 관찰(observe)과 이벤트 구독(subscribe) — 반환된 Subscription 반드시 보관
let sub1 = cx.observe(&counter, |_this, _entity, cx| cx.notify());
let sub2 = cx.subscribe(&counter, |this, _emitter, event: &CounterEvent, cx| {
    this.handle_event(event, cx);
});

// 3. 백그라운드 연산 후 UI 스레드에서 안전하게 상태 반영
cx.spawn(async move |this: WeakEntity<Self>, cx: &mut AsyncApp| {
    let result = cx.background_executor().spawn(async move {
        heavy_computation()
    }).await;

    let _ = this.update(cx, |this, cx| {
        this.data = result;
        cx.notify();
    });
}).detach();
```

### 키 바인딩 문자열 표기법 요약

`KeyBinding::new("키 조합", Action, Some("Context"))`에서 사용하는 대표적인 수식 키와 표기 규칙입니다.

| 표기 | macOS 매핑 | Windows / Linux 매핑 | 예시 |
| --- | --- | --- | --- |
| `cmd` | Command (`⌘`) | Windows / Super 키 | `"cmd-s"` |
| `secondary` | Command (`⌘`) | Ctrl | `"secondary-s"` (크로스플랫폼 단축키에 권장) |
| `ctrl` | Control (`⌃`) | Ctrl | `"ctrl-c"` |
| `alt` | Option (`⌥`) | Alt | `"alt-left"` |
| `shift` | Shift (`⇧`) | Shift | `"shift-enter"` |
| 공백 구분 시퀀스 | 순차 입력 | 순차 입력 | `"g g"`, `"cmd-k cmd-s"` |

### 자주 만나는 컴파일·런타임 오류 빠른 진단표

| 증상 / 오류 | 가장 흔한 원인 | 해결 방법 |
| --- | --- | --- |
| `observe` 또는 `subscribe` 콜백이 한 번도 호출되지 않음 | 반환된 `Subscription`을 변수에 저장하지 않아 즉시 드롭됨 | 구조체 필드 `_subscriptions: Vec<Subscription>`에 보관하거나 의도적으로 영구 유지 시 `.detach()` 호출 |
| 런타임 패닉: 이미 빌려진 엔티티에 재진입 `update` | `entity.update(cx, ...)` 내부에서 같은 `entity`를 다시 `read`/`update`함 | 필요한 값을 먼저 복사하거나 `cx.defer(...)`로 다음 틱에 갱신을 예약 |
| `.on_click(...)` 컴파일 오류 (`StatefulInteractiveElement` 미구현) | `div()`에 `.id("...")`를 지정하지 않음 | `.id("unique-id")` 또는 `.id(("row", ix))`를 호출해 `Stateful<Div>`로 전환 |
| Flex 자식에서 `.truncate()`나 스크롤이 동작하지 않고 화면 밖으로 넘침 | Flexbox 기본값 `min-width: auto` / `min-height: auto` 때문 | 부모·자식 Flex 컨테이너 체인에 `.min_w_0()` 또는 `.min_h_0()` 추가 |
| 단축키(`KeyBinding`)를 눌러도 `on_action`이 실행되지 않음 | 포커스 핸들 미연결 또는 `key_context` 문자열 불일치 | `.track_focus(&self.focus_handle)`와 `.key_context("...")` 확인 후 `window.focus(&handle, cx)` 호출 |
| `background_executor().spawn`에서 `Send` 트레이트 오류 | `Entity<T>`가 아닌 비-`Send` 타입(`Rc`, `RefCell`, `&mut App`)을 백그라운드 클로저로 이동 | 백그라운드에는 순수 `Send + 'static` 데이터만 넘기고, 결과 반영은 포그라운드 `this.update(cx, ...)`에서 수행 |
| `#[gpui::test]` 매크로를 찾을 수 없음 | `Cargo.toml`에 `test-support` 피처 누락 | `[dev-dependencies]`에 `gpui = { version = "0.2", features = ["test-support"] }` 추가 |

---

## C. 자주 쓰는 `Styled` 메서드 ↔ CSS / Tailwind 대응표

GPUI의 `Styled` 트레이트 메서드는 Tailwind CSS 명명 규칙과 Taffy(CSS Flexbox/Grid 엔진)를 따르므로 웹 프런트엔드 지식을 그대로 활용할 수 있습니다.

### 레이아웃과 배치

| GPUI (`Styled`) | Tailwind CSS | CSS 대응 속성 | 설명 |
| --- | --- | --- | --- |
| `.flex()` | `flex` | `display: flex;` | Flexbox 컨테이너 활성화 |
| `.flex_row()` / `.flex_col()` | `flex-row` / `flex-col` | `flex-direction: row \| column;` | 주축 방향 지정 |
| `.flex_1()` | `flex-1` | `flex: 1 1 0%;` | 남은 공간을 균등 확장 |
| `.flex_shrink_0()` | `shrink-0` | `flex-shrink: 0;` | 공간 부족 시 축소 방지 |
| `.flex_wrap()` | `flex-wrap` | `flex-wrap: wrap;` | 자식 요소 줄바꿈 허용 |
| `.items_center()` / `.items_start()` | `items-center` / `items-start` | `align-items: center \| flex-start;` | 교차축 정렬 |
| `.justify_between()` / `.justify_center()` | `justify-between` / `justify-center` | `justify-content: space-between \| center;` | 주축 간격·정렬 |
| `.grid()` / `.grid_cols(3)` | `grid` / `grid-cols-3` | `display: grid; grid-template-columns: repeat(3, ...);` | Grid 컨테이너 및 열 개수 |
| `.gap_2()` / `.gap(px(12.))` | `gap-2` / `gap-[12px]` | `gap: 0.5rem;` / `12px;` | 자식 요소 간 간격 |
| `.relative()` / `.absolute()` | `relative` / `absolute` | `position: relative \| absolute;` | 위치 기준 지정 |
| `.inset_0()` / `.top_2()` / `.right_2()` | `inset-0` / `top-2` / `right-2` | `top/right/bottom/left` | 절대 위치 오프셋 |

### 크기, 여백과 오버플로

| GPUI (`Styled`) | Tailwind CSS | CSS 대응 속성 | 설명 |
| --- | --- | --- | --- |
| `.size_full()` | `size-full` | `width: 100%; height: 100%;` | 부모 영역 전체 채우기 |
| `.w_full()` / `.h_full()` | `w-full` / `h-full` | `width: 100%;` / `height: 100%;` | 가로 또는 세로 100% |
| `.w(px(240.))` / `.h(px(44.))` | `w-[240px]` / `h-[44px]` | `width: 240px;` / `height: 44px;` | 고정 픽셀 크기 |
| `.min_w_0()` / `.min_h_0()` | `min-w-0` / `min-h-0` | `min-width: 0;` / `min-height: 0;` | Flex 자식의 넘침·스크롤 깨짐 방지 |
| `.p_4()` / `.px_3()` / `.py_2()` | `p-4` / `px-3` / `py-2` | `padding` (전체 / 좌우 / 상하) | 안쪽 여백 (1단위 = 0.25rem = 4px 기준) |
| `.m_2()` / `.mt_4()` / `.ml_auto()` | `m-2` / `mt-4` / `ml-auto` | `margin` | 바깥쪽 여백 |
| `.overflow_hidden()` | `overflow-hidden` | `overflow: hidden;` | 영역 밖 콘텐츠 클리핑 |

### 색상, 테두리, 타이포그래피와 인터랙션

| GPUI (`Styled`) | Tailwind CSS | CSS 대응 속성 | 설명 |
| --- | --- | --- | --- |
| `.bg(rgb(0x1e2128))` | `bg-[#1e2128]` | `background-color` | 배경색 (`Hsla`, `Rgba`, `rgb(...)`, `rgba(...)`) |
| `.text_color(rgb(0xe6edf3))` | `text-[#e6edf3]` | `color` | 글자색 |
| `.border_1()` / `.border_b_1()` | `border` / `border-b` | `border-width: 1px;` | 전체 또는 한쪽 테두리 두께 |
| `.border_color(...)` | `border-[...]` | `border-color` | 테두리 색상 |
| `.rounded_md()` / `.rounded_full()` | `rounded-md` / `rounded-full` | `border-radius` | 모서리 둥글기 |
| `.shadow_md()` | `shadow-md` | `box-shadow` | 그림자 효과 |
| `.text_xs()` / `.text_sm()` / `.text_lg()` | `text-xs` / `text-sm` / `text-lg` | `font-size` | 사전 정의 글자 크기 (또는 `.text_size(px(15.))`) |
| `.font_weight(FontWeight::BOLD)` | `font-bold` | `font-weight: 700;` | 글꼴 굵기 |
| `.truncate()` | `truncate` | `overflow: hidden; text-overflow: ellipsis; white-space: nowrap;` | 한 줄 말줄임표 처리 |
| `.cursor_pointer()` | `cursor-pointer` | `cursor: pointer;` | 마우스 커서 손가락 모양 |
| `.hover(\|s\| s.bg(...))` | `hover:bg-...` | `:hover { ... }` | 호버 상태 스타일 덮어쓰기 |
| `.active(\|s\| s.opacity(0.8))` | `active:opacity-80` | `:active { ... }` | 클릭 누름 상태 스타일 |
| `.group("card")` + `.group_hover("card", ...)` | `group` + `group-hover:...` | `.card:hover .child { ... }` | 부모 호버 시 자식 요소 스타일 변경 |

### 자주 쓰는 단위·색상 헬퍼 함수

| 헬퍼 함수 | 예시 | 의미 |
| --- | --- | --- |
| `px(f32)` | `px(16.)` | 논리 픽셀(HiDPI 배율 자동 적용) |
| `rems(f32)` | `rems(1.25)` | 루트 폰트 크기(기본 16px) 기준 상대 단위 |
| `relative(f32)` | `relative(0.5)` | 부모 크기 대비 비율 (`0.5` = 50%) |
| `rgb(u32)` / `rgba(u32)` | `rgb(0x0969da)`, `rgba(0x0969da80)` | 16진수 불투명/반투명 색상 생성 |
| `hsla(h, s, l, a)` | `hsla(0.6, 0.8, 0.5, 1.0)` | 색상·채도·명도·투명도 기반 색상 (0.0~1.0 정규화) |

### 주요 인터랙션·이벤트 핸들러 빠른 참조

| 메서드 | 요구 트레이트 / 선행 호출 | 콜백 시그니처 요약 (`cx.listener` 기준) | 주된 용도 |
| --- | --- | --- | --- |
| `.on_click(...)` | `.id(...)` (`StatefulInteractiveElement`) | `\|this, ev: &ClickEvent, window, cx\|` | 버튼·목록 행 클릭 처리 (더블 클릭 횟수 `ev.click_count()` 확인) |
| `.on_mouse_down(btn, ...)` | `InteractiveElement` | `\|this, ev: &MouseDownEvent, window, cx\|` | 좌·우·가운데 버튼 누름 즉시 반응, 컨텍스트 메뉴·포커스 부여 |
| `.on_mouse_move(...)` | `InteractiveElement` | `\|this, ev: &MouseMoveEvent, window, cx\|` | 커서 좌표 추적, 드래그 리사이즈 (중복 `cx.notify()` 주의) |
| `.on_hover(...)` | `.id(...)` (`StatefulInteractiveElement`) | `\|this, hovered: &bool, window, cx\|` | 마우스 진입/이탈 상태 변화 감지 |
| `.on_scroll_wheel(...)` | `InteractiveElement` | `\|this, ev: &ScrollWheelEvent, window, cx\|` | 커스텀 스크롤·줌 인터랙션 처리 |
| `.on_key_down(...)` | `.track_focus(&handle)` 권장 | `\|this, ev: &KeyDownEvent, window, cx\|` | 키 입력 직접 처리 (`ev.keystroke.key`, `ev.keystroke.key_char`) |
| `.on_action(...)` | `.track_focus(&handle)` + `.key_context(...)` | `\|this, action: &MyAction, window, cx\|` | 단축키·메뉴바에서 디스패치된 타입 안전 액션 처리 |

---

## D. Rust GUI 프레임워크 4종 상세 비교 (GPUI vs Slint vs egui vs iced)

Rust 생태계에는 설계 철학이 뚜렷하게 다른 네 가지 대표 GUI 프레임워크가 있습니다. 프로젝트의 대상 플랫폼, UI 복잡도, 팀의 작업 방식에 따라 적합한 도구를 선택하세요.

| 비교 항목 | **GPUI** | **Slint** | **egui** | **iced** |
| --- | --- | --- | --- | --- |
| **핵심 아키텍처** | 하이브리드 (유지 상태 `Entity<T>` + 매 프레임 경량 `Element` 트리) | 선언적 Retained Mode (반응형 속성 바인딩) | 순수 즉시 모드 (Immediate Mode) | Elm 아키텍처 (Model–Message–Update–View) |
| **UI 정의 방식** | 순수 Rust 빌더 메서드 체인 (Tailwind 유사) | 전용 `.slint` DSL (컴파일 타임 Rust 코드 생성) | 순수 Rust 절차적 호출 (`ui.button(...)`) | 순수 Rust 선언적 뷰 트리 (`column![...]`) |
| **렌더링 백엔드** | 네이티브 GPU 직접 가속 (Metal / DirectX 11 / Vulkan) | Skia, FemtoVG(OpenGL), 소프트웨어 렌더러(임베디드) | `glow`(OpenGL), `wgpu`, WebGL/WebGPU | `wgpu`(Vulkan/Metal/DX12), `tiny-skia` 소프트웨어 폴백 |
| **위젯 성숙도** | 코어는 최소 프리미티브 중심, `gpui-component` 생태계로 빠르게 확장 중 | 표준 데스크톱/모바일/머티리얼 위젯 기본 내장, 완성도 높음 | 개발자 도구·인스펙터용 위젯 매우 풍부 (테이블, 플롯 등) | 기본 폼·리스트·캔버스 위젯 안정적, 커스텀 테마 지원 |
| **임베디드 / 웹 지원** | 데스크톱(macOS·Windows·Linux) 특화. 임베디드·WASM 미지원 | **임베디드 MCU(`no_std`)**·데스크톱·모바일·WASM 광범위 지원 | 데스크톱·**WASM 웹**·게임 엔진 오버레이 탁월 | 데스크톱·WASM(실험적) 지원 |
| **학습 곡선** | `Entity`/`Context` 빌림 규칙과 포커스·액션 시스템 이해 필요 | `.slint` 문법은 직관적, Rust 콜백 바인딩 학습 필요 | **가장 낮음** — 몇 분 만에 화면 구성 가능 | Elm 패턴에 익숙하면 매우 명쾌하고 예측 가능 |
| **추천 사용 사례** | IDE·에디터·생산성 도구 등 120Hz 고성능·키보드 중심 데스크톱 앱 | 산업용 HMI, 임베디드 터치스크린, 디자이너와 협업하는 크로스플랫폼 앱 | 게임 디버그 UI, 시뮬레이터, 사내 엔지니어링 툴, 빠른 프로토타입 | 순수 함수형 상태 전이를 선호하는 깔끔한 데스크톱 유틸리티 앱 |

### 실무 선택 가이드

- **고성능 데스크톱 생산성 앱·에디터·클라이언트**를 순수 Rust로 만들며 정교한 키보드 단축키와 120Hz 스크롤 성능이 최우선이라면 **GPUI**(+ `gpui-component`)가 가장 잘 맞습니다.
- **임베디드 디스플레이(MCU/라즈베리 파이)**나 UI 디자이너와 분리된 마크업 협업, 그리고 상용 수준의 표준 위젯이 바로 필요하다면 **Slint**가 유리합니다.
- **웹(WASM)과 데스크톱에서 동시에 도는 엔지니어링·디버그·시각화 도구**를 최소한의 보일러플레이트로 빠르게 만들고 싶다면 **egui**가 탁월합니다.
- **예측 가능한 단방향 데이터 흐름(Elm 아키텍처)**과 깔끔한 순수 Rust 선언적 API를 선호한다면 **iced**가 좋은 선택입니다.

> **함께 읽기**: 별도 `.slint` DSL과 컴파일 타임 코드 생성 방식이 GPUI의 순수 Rust 하이브리드 방식과 어떻게 다른지 직접 비교해 보려면 이 저장소의 [Slint로 배우는 Rust GUI 프로그래밍](../../Slint/SlintRust기초/00-목차.md)을 함께 읽어 보세요.

---

## E. GPUI API 변천사 메모 (구버전 문서 읽을 때 주의점)

GPUI는 Zed 개발 과정에서 대대적인 API 통합 리팩터링을 거쳤습니다. 블로그 글, 옛 GitHub 이슈, 또는 2024년 이전 예제를 참고할 때 아래의 구버전 명칭이 보이면 현대 API(0.2+)로 치환해서 읽어야 합니다.

| 구버전 GPUI API (레거시) | 현대 GPUI API (0.2+ 통합 `Entity`) | 변경 이유와 핵심 차이 |
| --- | --- | --- |
| `Model<T>` / `View<V>` | `Entity<T>` | 데이터 모델과 렌더링 가능한 뷰의 핸들을 단일 `Entity<T>`로 통합 (`Render` 구현 여부로만 구분) |
| `WeakModel<T>` / `WeakView<V>` | `WeakEntity<T>` | 약한 참조 핸들 역시 `WeakEntity<T>` 하나로 통합 |
| `AppContext` | `App` | 전역 컨텍스트 이름 단순화 (`AppContext`는 이제 `new`/`update` 등을 제공하는 트레이트 역할) |
| `ModelContext<T>` / `ViewContext<V>` | `Context<T>` | 모델·뷰 전용 컨텍스트를 단일 `Context<T>`로 통합 |
| `WindowContext` | `window: &mut Window, cx: &mut App` (또는 `&mut Context<Self>`) | 창 상태(`Window`)와 앱/엔티티 상태(`App`/`Context`)를 두 개의 독립 매개변수로 분리해 빌림 충돌 대폭 감소 |
| `cx.new_model(...)` / `cx.new_view(...)` | `cx.new(\|cx\| ...)` | 생성 메서드 단일화 |
| `fn render(&mut self, cx: &mut ViewContext<Self>)` | `fn render(&mut self, window: &mut Window, cx: &mut Context<Self>)` | `window`와 `cx`가 명시적으로 분리되어 전달됨 |
| `fn render(self, cx: &mut WindowContext)` (`RenderOnce`) | `fn render(self, window: &mut Window, cx: &mut App)` | `RenderOnce` 역시 `Window`와 `App` 분리 시그니처 사용 |
| `AsyncWindowContext` / `AsyncAppContext` | `AsyncWindowContext` / `AsyncApp` | 비동기 클로저가 `async move \|this: WeakEntity<Self>, cx: &mut AsyncApp\|` 형태로 간결화 |
| `cx.open_window(opts, \|cx\| ...)` | `cx.open_window(opts, \|window, cx\| ...)` | 창 생성 클로저도 `(window, cx)` 두 인자를 받음 |

### 구버전 vs 현대 API 코드 대조 예시

```rust
// [구버전 레거시 코드 — 오래된 블로그 글에서 볼 수 있는 형태]
// struct MyView { data: Model<MyData> }
// impl Render for MyView {
//     fn render(&mut self, cx: &mut ViewContext<Self>) -> impl IntoElement {
//         div().on_click(cx.listener(|this, _ev, cx| {
//             this.data.update(cx, |d, cx| { d.count += 1; cx.notify(); });
//         }))
//     }
// }

// [현대 GPUI 0.2+ 코드 — 이 책에서 다루는 표준 형태]
struct MyView {
    data: Entity<MyData>,
}

impl Render for MyView {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .id("my-btn")
            .on_click(cx.listener(|this, _ev, _window, cx| {
                this.data.update(cx, |d, cx| {
                    d.count += 1;
                    cx.notify();
                });
            }))
    }
}
```

> **참고**: 오래된 예제에서 `cx.listener(|this, event, cx| ...)`처럼 인자가 3개뿐이거나 `cx.new_view(...)`를 호출하고 있다면, `window` 인자를 추가하고 `cx.new(...)`로 바꾸는 것만으로 대부분 현대 API로 마이그레이션할 수 있습니다.

---

## F. 참고 자료

GPUI 생태계는 Zed와 함께 지금도 활발하게 발전하고 있습니다. 최신 API 시그니처와 실전 활용 예제는 다음 공식 저장소와 문서를 우선 참고하세요.

### 공식 사이트 및 핵심 저장소

- **GPUI 공식 웹사이트**: [https://www.gpui.rs](https://www.gpui.rs) — 공식 소개, 아키텍처 개요, 최신 릴리스 정보
- **Zed 공식 GitHub 저장소 (`crates/gpui`)**: [https://github.com/zed-industries/zed](https://github.com/zed-industries/zed) — GPUI 전체 소스 코드, `crates/gpui/examples/`의 실행 가능한 공식 예제, Zed 에디터의 대규모 실전 패턴

### 생태계 라이브러리와 기반 엔진

- **`gpui-component` UI 컴포넌트 라이브러리**: [https://github.com/longbridge/gpui-component](https://github.com/longbridge/gpui-component) — 16장에서 다룬 버튼·입력창·테이블·도킹·테마·모달 등 실무용 고수준 위젯 모음
- **Taffy 레이아웃 엔진**: [https://github.com/DioxusLabs/taffy](https://github.com/DioxusLabs/taffy) — GPUI 내부에서 Flexbox 및 CSS Grid 레이아웃을 계산하는 순수 Rust 엔진

### Rust 언어 및 관련 도서

- **Rust 공식 문서 (The Rust Programming Language)**: [https://doc.rust-lang.org/book/](https://doc.rust-lang.org/book/) — 소유권, 빌림, 라이프타임, 트레이트, 비동기 프로그래밍 공식 지침서
- **이 저장소의 연관 도서**:
  - [Rust 기초부터 응용까지](../../Languages/Rust/Rust기초/00-목차.md)
  - [Slint로 배우는 Rust GUI 프로그래밍](../../Slint/SlintRust기초/00-목차.md)

---

📖 [◀ 이전: 18장. 실전 프로젝트: 마크다운 메모 앱 만들기](ch18-실전프로젝트마크다운메모앱만들기.md) | [목차](00-목차.md)
