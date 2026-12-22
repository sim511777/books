# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 실시간 시스템 모니터 대시보드](ch18-실전프로젝트모니터대시보드.md) | [목차](00-목차.md)

---

이 부록은 실전에서 egui 코드를 작성할 때 빠르게 찾아볼 수 있는 **핵심 API 치트시트**, Rust 및 C++ 생태계의 **대표 GUI 프레임워크 비교**, 자주 겪는 **트러블슈팅 체크리스트**, 그리고 학습을 이어 갈 수 있는 **참고 자료**를 모았습니다.

---

## A. egui 핵심 타입 및 위젯 치트시트

### A.1 `eframe::App`과 `egui::Context`

| 항목 | 시그니처 / 용도 |
| --- | --- |
| `App::update` | `fn update(&mut self, ctx: &egui::Context, frame: &mut eframe::Frame)` — 매 프레임 UI를 기술 |
| `App::save` | `fn save(&mut self, storage: &mut dyn eframe::Storage)` — 종료·주기적으로 상태 저장 |
| `ctx.request_repaint()` | 다음 프레임에 즉시 다시 그리기 요청 (백그라운드 스레드에서 호출 가능) |
| `ctx.request_repaint_after(dur)` | 지정한 `Duration` 뒤 다시 그리기 요청 (주기적 갱신) |
| `ctx.request_repaint_of(id)` | 특정 `ViewportId`만 선택적으로 다시 그리기 요청 |
| `ctx.set_fonts(fonts)` | 커스텀 폰트(예: 한글 TTF) 등록 |
| `ctx.set_visuals(visuals)` | 라이트/다크 테마 및 전역 색상·스타일 변경 |
| `ctx.input(\|i\| ...)` | 키보드, 마우스, 드래그 앤 드롭, 뷰포트 상태 조회 |
| `ctx.send_viewport_cmd(cmd)` | 현재 창에 `ViewportCommand` 전송 |

### A.2 패널과 레이아웃

패널 배치 순서는 반드시 **`TopBottomPanel` / `SidePanel` → `CentralPanel`** 순서를 지킵니다.

| API | 용도 |
| --- | --- |
| `TopBottomPanel::top("id").show(ctx, \|ui\| ...)` | 상단 메뉴바·툴바 |
| `TopBottomPanel::bottom("id").show(ctx, \|ui\| ...)` | 하단 상태표시줄 |
| `SidePanel::left("id").show(ctx, \|ui\| ...)` | 좌측 탐색/사이드바 |
| `SidePanel::right("id").show(ctx, \|ui\| ...)` | 우측 속성 검사기(Inspector) |
| `CentralPanel::default().show(ctx, \|ui\| ...)` | 남은 모든 영역을 채우는 메인 영역 |
| `egui::Window::new("제목").show(ctx, \|ui\| ...)` | 드래그 가능한 부유 창 |
| `ui.horizontal(\|ui\| ...)` | 가로 배치 |
| `ui.vertical(\|ui\| ...)` | 세로 배치 |
| `ui.horizontal_wrapped(\|ui\| ...)` | 공간이 부족하면 다음 줄로 자동 감싸는 가로 배치 |
| `ui.columns(n, \|cols\| ...)` | 동일 너비 `n`개의 열 분할 |
| `egui::Grid::new("id").striped(true).show(ui, \|ui\| ...)` | 폼·설정 화면용 격자 레이아웃 (`ui.end_row()`로 줄바꿈) |
| `egui::ScrollArea::vertical().show(ui, \|ui\| ...)` | 수직 스크롤 영역 (`.show_rows(...)`로 가상화) |

### A.3 자주 쓰는 위젯

| 위젯 | 예시 코드 |
| --- | --- |
| 텍스트 | `ui.label("일반")`, `ui.heading("제목")`, `ui.monospace("코드")`, `ui.weak("보조")` |
| 버튼 | `if ui.button("확인").clicked() { ... }` |
| 체크박스 | `ui.checkbox(&mut enabled, "활성화")` |
| 라디오 버튼 | `ui.radio_value(&mut mode, Mode::A, "모드 A")` |
| 슬라이더 | `ui.add(egui::Slider::new(&mut val, 0.0..=100.0).text("값"))` |
| 숫자 드래그 | `ui.add(egui::DragValue::new(&mut count).speed(1.0))` |
| 한 줄/여러 줄 입력 | `ui.text_edit_singleline(&mut s)`, `ui.text_edit_multiline(&mut s)` |
| 콤보박스 | `egui::ComboBox::from_label("선택").selected_text(...).show_ui(ui, ...)` |
| 진행 막대 | `ui.add(egui::ProgressBar::new(0.65).show_percentage())` |
| 구분선 / 여백 | `ui.separator()`, `ui.add_space(8.0)` |
| 접기/펼치기 | `ui.collapsing("상세 보기", \|ui\| { ... })` |

### A.4 `Response` 상호작용 메서드

| 메서드 | 의미 |
| --- | --- |
| `.clicked()` | 왼쪽 마우스 클릭 완료 |
| `.double_clicked()` | 더블 클릭 |
| `.secondary_clicked()` | 오른쪽 마우스 클릭 |
| `.hovered()` | 마우스 커서가 위에 있음 |
| `.changed()` | 위젯 값이 이번 프레임에 변경됨 |
| `.drag_started()` / `.dragged()` / `.drag_stopped()` | 드래그 시작/진행/종료 |
| `.on_hover_text("도움말")` | 마우스를 올렸을 때 툴팁 표시 |
| `.context_menu(\|ui\| ...)` | 우클릭 컨텍스트 메뉴 |

### A.5 `Painter`와 기하 타입

- **좌표/크기**: `Pos2::new(x, y)`, `Vec2::new(w, h)`, `Rect::from_min_size(pos, size)`
- **색상/선**: `Color32::from_rgb(r, g, b)`, `Color32::from_rgba_unmultiplied(r, g, b, a)`, `Stroke::new(width, color)`
- **그리기**: `painter.line_segment(...)`, `painter.rect_filled(...)`, `painter.rect_stroke(...)`, `painter.circle_filled(...)`, `painter.circle_stroke(...)`, `painter.text(...)`

### A.6 권장 크레이트 생태계

| 크레이트 | 용도 |
| --- | --- |
| `egui` / `eframe` | 핵심 즉시 모드 UI 및 크로스플랫폼 앱 프레임워크 |
| `egui_extras` | `TableBuilder`, `StripBuilder`, 이미지 로더 |
| `egui_plot` | 실시간 2D 선·막대·산점도 차트 |
| `rfd` | OS 네이티브 파일 열기/저장 대화상자 (WASM 비동기 지원) |
| `web-time` | 네이티브/WASM 공용 `Instant` |
| `serde` / `serde_json` | `eframe::Storage` 및 설정 파일 직렬화 |
| `sysinfo` | CPU, 메모리, 디스크, 네트워크, 프로세스 정보 수집 |

---

## B. 주요 GUI 프레임워크 비교: egui vs Dear ImGui vs GPUI vs Slint vs iced

어떤 프로젝트를 시작할 때 egui가 최선인지, 아니면 다른 프레임워크가 더 잘 맞는지 비교해 봅시다.

| 비교 항목 | **egui** | **Dear ImGui** | **GPUI** | **Slint** | **iced** |
| --- | --- | --- | --- | --- | --- |
| 주 언어 | Rust | C++ | Rust | Rust (전용 DSL 포함) | Rust |
| 패러다임 | 즉시 모드 (IMGUI) | 즉시 모드 (IMGUI) | 하이브리드/선언형 (엔티티 기반) | 선언형 (`.slint` 마크업) | Elm 아키텍처 (MVU) |
| 렌더링 백엔드 | `wgpu`, `glow`(OpenGL), WebGL/WebGPU | OpenGL, Vulkan, DX, Metal 등 | 플랫폼 GPU (Metal, Blade/Vulkan 등) | Skia, FemtoVG, 소프트웨어 렌더러 | `wgpu`, `tiny-skia` |
| 웹(WASM) 지원 | 매우 우수 (`trunk`로 간편 배포) | Emscripten으로 가능 | 제한적 | 지원 | 지원 |
| 스타일링 자유도 | 보통~높음 (커스텀 `Painter` 강점) | 보통 (디버그·툴 UI에 특화) | 매우 높음 (Tailwind풍 빌더) | 높음 (디자이너 친화적 DSL) | 높음 (테마·스타일 시트) |
| 학습 곡선 | 매우 낮음 | 매우 낮음 | 중간~높음 | 낮음~중간 | 중간 (메시지 설계 필요) |
| 강점 | 빠른 프로토타이핑, 게임 툴, 대시보드, 웹 데모 | 게임 엔진 에디터, C++ 프로젝트 통합 | Zed 에디터 수준의 초고성능 텍스트·복합 앱 | 임베디드/가전 UI, 낮은 메모리 사용 | 명확한 단방향 상태 흐름, 데스크톱 앱 |
| 약점 | 아주 복잡한 OS 네이티브 UX/접근성 구현은 추가 작업 필요 | Rust 사용 시 바인딩(`imgui-rs`) 필요 | API 변화가 빠르고 생태계가 형성 중 | 동적 UI는 DSL과 Rust 간 브리지 설계 필요 | 즉시 모드 대비 보일러플레이트가 많음 |

### 선택 가이드

- **게임 엔진 툴, 과학 시각화, 사내 대시보드, WASM 웹 데모** → **egui**가 가장 빠르게 결과를 냅니다.
- **기존 C++ 엔진이나 그래픽 파이프라인에 얹는 디버그 UI** → **Dear ImGui**가 표준입니다.
- **대규모 코드 에디터나 극단적으로 복잡한 데스크톱 앱** → **GPUI**를 검토해 볼 수 있습니다.
- **임베디드 디바이스나 메모리 제약이 큰 상용 제품 UI** → **Slint**가 강점을 발휘합니다.
- **상태 변화가 복잡하고 Elm 스타일의 엄격한 단방향 아키텍처를 선호한다면** → **iced**가 잘 맞습니다.

---

## C. 자주 만나는 트러블슈팅 요약

| 증상 | 가장 흔한 원인 | 해결 방법 |
| --- | --- | --- |
| 한글이 `□□□`(네모)로 보임 | 기본 폰트에 CJK 글리프 없음 | 9장처럼 한글 `.ttf`를 `FontDefinitions`에 등록하고 `families`에 삽입 |
| 패널이 겹치거나 영역이 사라짐 | `CentralPanel`을 먼저 호출함 | `TopBottomPanel`·`SidePanel`을 먼저 배치하고 `CentralPanel`을 마지막에 호출 |
| 아무것도 안 하는데 CPU가 100% 근처 | `update()` 안에서 무조건 `ctx.request_repaint()` 호출 | 데이터가 바뀔 때만 리페인트 요청하거나 `request_repaint_after(dur)` 사용 |
| 자식 뷰포트가 깜빡이며 다시 열림 | `show_viewport_*` 조건 플래그를 `close_requested()` 때 끄지 않음 | 닫기 요청을 감지하면 부모 상태 플래그를 `false`로 변경 |
| WASM 실행 직후 패닉 | `std::time::Instant::now()` 또는 `std::thread::spawn` 호출 | `web_time::Instant`로 교체하고 플랫폼 전용 코드는 `#[cfg]`로 분리 |
| Windows 배포 파일 뒤에 검은 콘솔 창 표시 | 기본 서브시스템이 콘솔로 설정됨 | `main.rs` 상단에 `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` 추가 |

---

## D. 참고 자료

- **egui 공식 저장소 및 예제 모음**: `https://github.com/emilk/egui` (`examples/` 디렉터리와 `crates/egui_demo_lib/`에 거의 모든 위젯의 모범 코드가 있습니다.)
- **egui 온라인 데모**: `https://www.egui.rs`
- **API 문서 (`docs.rs`)**: `https://docs.rs/egui`, `https://docs.rs/eframe`, `https://docs.rs/egui_plot`, `https://docs.rs/egui_extras`
- **eframe 공식 템플릿 (`eframe_template`)**: `https://github.com/emilk/eframe_template` (WASM + 데스크톱 + CI 기본 구성이 들어 있습니다.)
- **Trunk 공식 문서**: `https://trunkrs.dev`
- **이 저장소의 함께 읽으면 좋은 책**:
  - [Rust 기초부터 응용까지](../../Languages/Rust/Rust기초/00-목차.md)
  - [Dear ImGui (C++)](../../ImGui/ImGui기초/00-목차.md)
  - [GPUI (Rust)](../../GPUI/GPUI기초/00-목차.md)

---

## 요약

- 이 부록은 `eframe::App`, 패널, 위젯, `Response`, `Painter`, 권장 크레이트를 빠르게 찾을 수 있는 치트시트입니다.
- egui는 즉시 모드 기반의 단순성과 뛰어난 WASM 지원으로 프로토타이핑, 도구, 실시간 대시보드에 특히 강합니다.
- 문제가 생겼을 때는 C절의 트러블슈팅 표에서 폰트·패널 순서·리페인트·뷰포트 플래그·WASM 제약을 먼저 점검해 보세요.

## 연습문제

1. **프레임워크 선택 연습**: 만들고 싶은 앱 아이디어 하나(예: 음악 플레이어, IoT 장비 제어판, 로그 분석기)를 정하고, B절의 비교표를 근거로 egui와 다른 프레임워크 중 무엇을 선택할지 정리해 보세요.
2. **나만의 치트시트 확장**: 지금까지 작성한 예제에서 자주 반복해서 쓴 스니펫(예: 한글 폰트 로더, 확인 모달, `HistoryBuffer`)을 별도 유틸리티 크레이트나 템플릿 저장소로 정리해 보세요.
3. **공식 예제 탐독**: `eframe_template`을 클론해 실행하고, 17장에서 배운 `Trunk.toml` 및 CI 설정과 어떤 점이 같고 다른지 비교해 보세요.
4. **트러블슈팅 실습**: 일부러 `CentralPanel`을 `SidePanel`보다 먼저 배치해 화면이 어떻게 깨지는지 직접 확인하고 다시 수정해 보세요.
5. **다음 프로젝트 기획**: 18장의 시스템 모니터에 네트워크 인터페이스별 선택 기능이나 알림 기록 뷰포트를 추가하는 설계 문서를 작성해 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 실시간 시스템 모니터 대시보드](ch18-실전프로젝트모니터대시보드.md) | [목차](00-목차.md)
