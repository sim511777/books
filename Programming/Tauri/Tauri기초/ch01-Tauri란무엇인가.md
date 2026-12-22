# 1장. Tauri란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 Tauri v2 앱 ▶](ch02-개발환경설정과첫앱.md)

---

웹 기술(HTML, CSS, TypeScript)로 크로스플랫폼 데스크톱 앱을 만드는 일은 이미 오래전부터 실무의 주류가 되었습니다. 하지만 기존의 웹 기반 데스크톱 프레임워크는 "브라우저 엔진과 런타임을 앱마다 통째로 동봉한다"는 구조 때문에 배포 용량이 커지고 메모리 사용량이 높아지는 고질적인 문제를 안고 있었습니다. **Tauri**는 바로 이 지점을 정면으로 해결하기 위해 등장한 차세대 애플리케이션 프레임워크입니다.

이 장에서는 Tauri가 무엇인지, Electron과 아키텍처 측면에서 어떤 본질적인 차이가 있는지, 그리고 **Tauri v2**가 어떤 핵심 기술과 설계 철학을 바탕으로 가볍고 안전한 데스크톱(및 모바일) 앱을 구현하는지 살펴봅니다.

---

## 1.1 데스크톱 앱 개발의 고민과 Tauri의 등장

오늘날 개발 팀이 데스크톱 앱을 만들 때 가장 먼저 마주하는 선택지는 크게 세 가지입니다.

1. **플랫폼별 네이티브 개발**: Windows(WinUI/WPF), macOS(SwiftUI/AppKit), Linux(GTK/Qt)를 각각 구현합니다. 성능과 OS 일체감은 최고지만, 인력과 유지보수 비용이 플랫폼 수만큼 늘어납니다.
2. **크로스플랫폼 네이티브/렌더링 프레임워크**: Flutter, Qt, .NET MAUI 같은 도구로 단일 코드베이스를 유지합니다. 다만 기존 웹 생태계(React, Vue, Svelte, 풍부한 CSS/npm 라이브러리)와 웹 개발 인력을 그대로 재사용하기 어렵습니다.
3. **웹 기반 데스크톱 프레임워크**: Electron, NW.js처럼 UI는 웹 기술로 작성하고, 백엔드는 로컬 런타임에서 OS 기능을 호출합니다. 생산성과 생태계 활용도는 압도적이지만, 앱 하나를 설치해도 수백 MB의 디스크 공간과 상당한 메모리를 요구하는 경우가 흔합니다.

**Tauri**는 세 번째 접근법의 장점인 **웹 프론트엔드 생산성**은 그대로 유지하면서, 런타임 계층을 완전히 재설계했습니다.

- **프론트엔드**: HTML, CSS, TypeScript 및 원하는 모든 웹 프레임워크(React, Vue, Svelte, Solid, Vanilla JS 등)를 그대로 사용합니다.
- **렌더링 엔진**: 앱 안에 Chromium을 번들링하지 않고, **운영체제에 이미 내장된 시스템 웹뷰(WebView)**를 재사용합니다.
- **백엔드(Core)**: Node.js 대신 **Rust**로 작성된 네이티브 바이너리가 시스템 리소스 접근, 파일 I/O, 네트워크, 프로세스 제어, 보안 검증을 담당합니다.

> **참고**: Tauri라는 이름은 뉴질랜드 원주민(마오리) 문화와 별자리 등에서 영감을 받아 지어진 이름으로, 가볍고 튼튼하며 안전한 도구를 지향하는 철학을 담고 있습니다. Tauri 1.0은 2022년 6월 정식 릴리스되었고, 모바일(iOS·Android) 지원과 세분화된 Capabilities 보안 모델을 도입한 **Tauri v2**는 2024년 10월 안정화되었습니다.

---

## 1.2 Tauri vs Electron 아키텍처 비교

Tauri를 가장 직관적으로 이해하는 방법은 Electron과 나란히 놓고 내부 구조를 비교하는 것입니다.

![Tauri vs Electron 아키텍처 비교](images/ch01-tauri-vs-electron.svg)

위 그림에서 볼 수 있듯, 두 프레임워크의 가장 큰 차이는 **번들에 무엇이 포함되는가**와 **백엔드 프로세스가 무엇으로 실행되는가**입니다.

### Electron의 구조

Electron 앱은 배포 패키지 안에 **Chromium 브라우저 엔진**과 **Node.js 런타임**을 모두 포함합니다.

- **장점**: 모든 사용자의 OS 버전과 무관하게 동일한 Chromium 버전에서 UI가 렌더링되므로 브라우저 호환성 이슈가 거의 없습니다. Node.js 생태계(npm 네이티브 애드온 포함)를 그대로 쓸 수 있습니다.
- **트레이드오프**: "Hello, World" 수준의 간단한 앱도 설치 패키지 크기가 80~150MB 이상이 되기 쉽습니다. 또한 앱을 여러 개 실행하면 각각의 앱이 별도의 Chromium과 Node.js 프로세스 묶음을 메모리에 올리게 됩니다.

### Tauri의 구조

Tauri 앱은 운영체제가 이미 제공하고 보안 업데이트를 관리하는 **네이티브 웹뷰**를 빌려 씁니다.

| 운영체제 | Tauri가 사용하는 기본 WebView 엔진 | 기반 기술 |
| --- | --- | --- |
| Windows | Microsoft Edge WebView2 | Chromium(시스템 공유 런타임) |
| macOS / iOS | WKWebView | WebKit(OS 내장) |
| Linux | WebKitGTK | WebKit(시스템 패키지) |
| Android | Android System WebView | Chromium(OS 내장) |

이 덕분에 배포 파일에는 **개발자가 작성한 웹 정적 자산(HTML/JS/CSS)**과 **컴파일된 Rust 바이너리**만 들어갑니다. 단순한 데스크톱 앱 기준으로 번들 크기가 **수 MB(보통 3~10MB 안팎)** 수준으로 줄어듭니다.

### 항목별 비교표

| 비교 항목 | Electron | Tauri v2 |
| --- | --- | --- |
| UI 렌더링 엔진 | 번들링된 Chromium | OS 내장 WebView |
| 백엔드 런타임 | Node.js (JavaScript/TypeScript) | Rust 네이티브 바이너리 |
| 기본 배포 크기(간단한 앱) | 수십~100MB 이상 | 수 MB 수준 |
| 메모리 사용량 | 상대적으로 높음 | 상대적으로 낮음 |
| 지원 플랫폼 | Windows, macOS, Linux | Windows, macOS, Linux, **iOS, Android** |
| 보안 모델 | 프로세스 격리 + contextBridge 수동 설계 | 기본 차단(Deny-by-default) + **Capabilities/ACL** |
| 웹 렌더링 일관성 | 모든 OS에서 매우 높음 | OS WebView 버전에 따라 미세 차이 가능 |
| 백엔드 학습 곡선 | 웹 개발자에게 매우 낮음 | Rust 기초 지식 필요 |
| 멀티스레딩/CPU 집약 작업 | Worker/네이티브 애드온 필요 | Rust의 안전한 병렬성·고성능 기본 제공 |

> **참고**: Windows의 WebView2는 Windows 10 최신 버전과 Windows 11에 기본적으로 포함되어 있거나 설치 관리자를 통해 자동 설치됩니다. 따라서 모든 OS에서 100% 동일한 렌더링 결과를 보장해야 하는 특수한 경우라면 Electron이 유리할 수 있지만, 일반적인 유틸리티·생산성·개발자 도구·대시보드 앱에서는 Tauri의 경량성과 보안성이 매우 큰 강점으로 작용합니다.

---

## 1.3 Tauri의 핵심 구성 요소

Tauri는 거대한 단일 프레임워크가 아니라, 역할이 명확히 분리된 여러 오픈소스 Rust 크레이트(crate)의 조합으로 이루어져 있습니다.

### 1. TAO — 크로스플랫폼 창(Window) 관리

**TAO**는 OS마다 다른 창 생성, 크기 조절, 최소화·최대화, 풀스크린, 메뉴바, 이벤트 루프 API를 추상화하는 크레이트입니다(winit에서 포크되어 Tauri의 요구사항에 맞게 발전했습니다).

- Windows에서는 Win32 API
- macOS에서는 AppKit
- Linux에서는 GTK
- 모바일에서는 각 플랫폼의 액티비티/뷰 컨트롤러

개발자는 Rust나 TypeScript에서 동일한 창 제어 API를 호출하기만 하면 됩니다.

### 2. WRY — 크로스플랫폼 WebView 렌더링

**WRY**는 OS 내장 웹뷰(WebView2, WKWebView, WebKitGTK, Android WebView)를 생성하고, 그 안에서 HTML/JS를 실행하며, 웹뷰와 Rust 사이의 메시지 통로(IPC)를 연결해 주는 크레이트입니다. Tauri는 직접 브라우저 엔진을 유지보수하는 대신, WRY를 통해 각 OS가 제공하는 최신 렌더링 엔진을 활용합니다.

### 3. tauri-runtime 및 tauri 코어

**`tauri` 코어 크레이트**는 TAO와 WRY 위에서 다음과 같은 애플리케이션 수준의 기능을 통합합니다.

- IPC(Inter-Process Communication) 라우팅 및 직렬화(`serde` 기반)
- `#[tauri::command]` 매크로를 통한 프론트엔드–백엔드 함수 호출
- 앱 전역 상태(`State`) 관리 및 생명주기 훅(`setup`, 창 이벤트 등)
- Capabilities 기반 권한 검증(ACL)
- 플러그인 레지스트리 및 커스텀 프로토콜(`tauri://`, `asset://`)

### 4. `@tauri-apps/api` — TypeScript 클라이언트 SDK

프론트엔드에서는 npm으로 설치하는 `@tauri-apps/api`(및 플러그인별 `@tauri-apps/plugin-*`) 패키지를 통해 Rust 백엔드와 통신합니다.

```ts
// 프론트엔드(TypeScript)에서 Rust 커맨드를 호출하는 최소 예제
import { invoke } from "@tauri-apps/api/core";

const greeting = await invoke<string>("greet", { name: "Tauri" });
console.log(greeting);
```

```rust
// 백엔드(Rust)에서 호출을 처리하는 커맨드 예제
#[tauri::command]
fn greet(name: &str) -> String {
    format!("안녕하세요, {name}! Tauri v2입니다.")
}
```

겉으로 보면 마치 일반 비동기 TypeScript 함수를 호출하는 것처럼 간결하지만, 내부에서는 IPC 브리지를 거쳐 타입이 검증되고 직렬화·역직렬화된 데이터가 Rust 네이티브 함수로 전달됩니다.

---

## 1.4 Tauri v1에서 v2로 달라진 핵심 변화

인터넷에서 Tauri 자료를 검색하다 보면 v1 시절의 설정과 코드를 만나는 경우가 많습니다. 이 책은 **Tauri v2**를 기준으로 작성되므로, 어떤 점이 크게 바뀌었는지 미리 짚어두면 혼란을 피할 수 있습니다.

| 영역 | Tauri v1 | Tauri v2 |
| --- | --- | --- |
| 지원 플랫폼 | 데스크톱(Windows/macOS/Linux) | 데스크톱 + **모바일(iOS/Android)** |
| 보안/권한 설정 | `tauri.conf.json`의 `allowlist` | **`src-tauri/capabilities/*.json`** (ACL 기반) |
| 주요 OS API 위치 | 코어 `tauri`에 다수 내장(`fs`, `dialog`, `shell` 등) | **공식 플러그인**으로 분리(`tauri-plugin-fs`, `tauri-plugin-dialog` 등) |
| JS API 임포트 경로 | `@tauri-apps/api/tauri` | **`@tauri-apps/api/core`** |
| IPC 스트리밍 | 이벤트(`emit`/`listen`) 위주 | 이벤트 + **`Channel`** 기반 고속 스트리밍 추가 |
| Rust 엔트리 구조 | `src-tauri/src/main.rs` 중심 | **`lib.rs`(모바일/공통) + `main.rs`(데스크톱 진입점)** 분리 |

> **주의**: 블로그나 AI 답변에서 `tauri.conf.json` 안에 `"allowlist"` 항목을 넣거나 `"@tauri-apps/api/tauri"`에서 `invoke`를 가져오라고 안내한다면 Tauri v1 기준 자료입니다. Tauri v2에서는 반드시 `@tauri-apps/api/core`와 `capabilities/` 권한 파일을 사용해야 합니다.

### 공식 플러그인 생태계 맛보기

Tauri v2는 코어를 최대한 가볍게 유지하고, OS 기능은 필요한 것만 골라 설치하는 **플러그인 아키텍처**를 채택했습니다. 덕분에 사용하지 않는 OS API의 바이너리 크기와 보안 노출 면적을 모두 줄일 수 있습니다.

| 플러그인 이름 | 역할 | 다루는 장 |
| --- | --- | --- |
| `tauri-plugin-fs` | 로컬 파일 읽기·쓰기·감시(경로 스코프 제어) | 11장 |
| `tauri-plugin-dialog` | OS 네이티브 파일 열기/저장 대화상자, 알림창 | 11장 |
| `tauri-plugin-store` | 가벼운 JSON 기반 키-값 로컬 설정 저장소 | 11장 |
| `tauri-plugin-global-shortcut` | 앱 포커스 밖에서도 동작하는 전역 단축키 | 12장 |
| `tauri-plugin-notification` | OS 네이티브 데스크톱 알림 전송 | 12장 |
| `tauri-plugin-clipboard-manager` | 시스템 클립보드 읽기·쓰기 | 12장 |
| `tauri-plugin-updater` | 서명 검증 기반 앱 자동 업데이트 | 17장 |

실제 앱에서는 이처럼 **공식 플러그인**으로 표준 OS 기능을 빠르게 붙이고, 앱 고유의 비즈니스 로직이나 고성능 연산만 직접 작성한 **Rust 커맨드(`#[tauri::command]`)**로 구현하는 하이브리드 전략을 가장 많이 사용합니다.

---

## 1.5 Tauri v2의 프로세스와 WebView 이해

Tauri 앱이 실행되면 OS 위에 어떤 구조가 올라가는지 조금 더 구체적으로 살펴보겠습니다.

### 단일 코어 프로세스 + 하나 이상의 WebView 창

- **Rust 코어 프로세스**: 앱이 시작할 때 단 하나가 실행됩니다. 창 생성, 메뉴·트레이 관리, 파일 시스템 접근, 백그라운드 작업, 앱 전역 상태(`State`)를 모두 이 프로세스가 소유합니다.
- **WebView 창**: `main` 창은 물론 설정 창, 미리보기 창 등 여러 창을 띄울 수 있으며, 각 창은 OS가 제공하는 웹뷰 인스턴스를 통해 독립적으로 HTML/CSS/TypeScript를 렌더링합니다.
- **통신 경로**: 웹뷰에서 UI 이벤트가 발생하면 **IPC 브리지**를 통해 Rust 코어로 요청이 전달되고, Rust가 작업 결과를 직렬화해 다시 웹뷰로 돌려줍니다.

### 웹뷰 버전 차이를 다루는 실무 태도

Windows(WebView2)는 대체로 최신 Chromium 기반이므로 모던 CSS와 ES 기능을 폭넓게 지원합니다. 반면 macOS(WKWebView)와 Linux(WebKitGTK)는 WebKit 엔진을 사용하므로, 다음과 같은 습관을 들이면 OS 간 UI 차이를 크게 줄일 수 있습니다.

- 최신 실험적 CSS 기능(지원 범위가 좁은 속성)을 쓰기 전 WebKit 호환성을 확인합니다.
- 레이아웃은 표준 Flexbox와 CSS Grid 중심으로 설계합니다.
- 스크롤바, 폰트 렌더링, 단축키(`Ctrl` vs `Cmd`)처럼 OS 관습이 다른 부분은 플랫폼별로 자연스럽게 대응합니다.
- 가능하면 배포 전에 실제 Windows, macOS, Linux 환경에서 최소 한 번씩 화면을 확인합니다.

---

## 1.6 Tauri의 보안 철학

데스크톱 앱은 일반 웹페이지와 달리 사용자의 로컬 파일, 환경 변수, 실행 파일, 네트워크에 접근할 수 있습니다. 따라서 프론트엔드에 작은 XSS(Cross-Site Scripting) 취약점이라도 생기면 피해가 OS 전체로 번질 위험이 큽니다.

Tauri는 이를 막기 위해 다음 원칙을 기본으로 채택합니다.

1. **기본 차단(Deny by default)**: 개발자가 명시적으로 허용하지 않은 시스템 API나 플러그인 커맨드는 프론트엔드에서 호출할 수 없습니다.
2. **최소 권한 원칙(Capabilities)**: 앱 안의 모든 창(window)이나 웹뷰(webview)가 같은 권한을 갖지 않습니다. 예를 들어 메인 창에는 파일 저장 권한을 주되, 외부 문서를 미리 보는 보조 창에는 최소한의 권한만 부여할 수 있습니다.
3. **프론트엔드와 백엔드의 물리적 분리**: 프론트엔드 코드는 직접 파일 시스템이나 OS API를 호출할 수 없으며, 반드시 Rust 커맨드나 권한이 검증된 플러그인 IPC를 통과해야 합니다.
4. **엄격한 CSP(Content Security Policy)**: Tauri는 빌드 시점에 스크립트 실행과 외부 리소스 로드를 제한하는 CSP 설정을 지원해 악성 스크립트 주입 위험을 줄입니다.
5. **Rust의 메모리 안전성**: 백엔드 코드가 Rust로 작성되므로 버퍼 오버플로, Use-After-Free 같은 전통적인 네이티브 메모리 취약점이 컴파일 단계에서 원천적으로 차단됩니다.

이 보안 모델은 **8장. Tauri v2 보안 모델과 Capabilities 권한**에서 구조도와 함께 깊이 다룹니다.

---

## 1.7 언제 Tauri를 선택해야 할까?

어떤 프레임워크도 모든 문제의 은탄환은 아닙니다. 프로젝트 성격에 맞춰 현실적으로 판단하는 것이 중요합니다.

### Tauri가 특히 잘 맞는 경우

- **배포 크기와 메모리 효율이 중요한 앱**: 백그라운드에 상주하는 트레이 앱, 생산성 도구, 유틸리티, 개발자 도구
- **로컬 데이터 처리나 고성능 연산이 필요한 앱**: 파일 인덱싱, 마크다운/JSON 파싱, 검색 엔진, 암호화, 이미지/오디오 처리
- **기존 웹 프론트엔드 역량을 살리고 싶은 팀**: React, Vue, Svelte 등으로 이미 대시보드나 SaaS를 운영 중이며 데스크톱 클라이언트가 필요한 경우
- **보안을 최우선으로 두는 앱**: 비밀번호 관리자, 로컬 노트 앱, 금융·사내 업무 도구

### 다른 대안을 고려할 만한 경우

- **모든 OS에서 1픽셀의 오차도 없는 동일한 브라우저 렌더링이 필수인 경우**: Chromium을 번들링하는 Electron이 유리할 수 있습니다.
- **기존 Node.js 네이티브 모듈에 깊게 의존하는 경우**: 백엔드를 Rust로 옮기는 비용이 클 수 있습니다(다만 13장의 Sidecar 패턴으로 외부 바이너리나 런타임을 연동하는 우회 전략도 존재합니다).
- **팀 내에 Rust를 학습할 여력이 전혀 없는 초단기 프로토타입**: 단순 UI만 필요하다면 순수 웹 앱이나 기존에 익숙한 도구가 더 빠를 수 있습니다.

> **팁**: Tauri의 백엔드 코드가 반드시 거대한 Rust 프로젝트일 필요는 없습니다. 간단한 유틸리티 앱이라면 `#[tauri::command]` 함수 몇 개와 공식 플러그인(`fs`, `dialog`, `store` 등) 조합만으로도 충분히 실무 수준의 앱을 완성할 수 있습니다.

---

## 1.8 이 책에서 배울 여정

이 책은 다음과 같은 흐름으로 Tauri v2의 핵심을 단계별로 익히도록 구성되어 있습니다.

| 부 | 장 범위 | 핵심 학습 목표 |
| --- | --- | --- |
| 1부. 시작하기 | 1~2장 | 아키텍처 이해, OS별 개발 환경 구축, 첫 앱 실행·빌드 |
| 2부. 아키텍처와 IPC 통신 | 3~7장 | 프로젝트 구조, `tauri.conf.json`, `#[tauri::command]`, 에러 처리·타입 동기화, 비동기·`State`, 이벤트·`Channel` |
| 3부. 보안, 창 제어와 OS 통합 | 8~12장 | Capabilities 권한, 다중 창·커스텀 타이틀바, 메뉴·시스템 트레이, `fs`/`dialog`/`store`, 단축키·알림·클립보드 |
| 4부. 심화와 실무 | 13~18장 | Sidecar 연동, 프론트엔드 패턴, 디버깅·테스트·최적화, 패키징·코드 서명, 자동 업데이트, 실전 마크다운 노트 앱 |

### 웹 개발자가 Rust 백엔드를 마주하는 팁

처음부터 Rust의 모든 고급 문법(라이프타임, 복잡한 트레이트 바운드, 매크로 작성)을 완벽하게 알 필요는 없습니다. Tauri 입문 단계에서는 다음 네 가지만 익숙해져도 대부분의 기능을 구현할 수 있습니다.

1. **기본 타입과 소유권 감각**: `String` vs `&str`, `Vec<T>`, `Option<T>`
2. **에러 처리**: `Result<T, E>`와 `?` 연산자
3. **데이터 직렬화**: `serde`의 `#[derive(Serialize, Deserialize)]`
4. **기초 비동기**: `async fn`과 `.await`

이 책에서는 새로운 Rust 패턴이 등장할 때마다 TypeScript 개발자 관점에서 직관적으로 비교하며 설명하므로, 부담 없이 첫 장부터 따라오시면 됩니다.

---

## 요약

- **Tauri**는 웹 프론트엔드(HTML/CSS/TypeScript), **OS 내장 WebView**, **Rust 네이티브 백엔드**를 결합한 경량 크로스플랫폼 애플리케이션 프레임워크입니다.
- Chromium과 Node.js를 번들링하는 Electron과 달리 시스템 웹뷰를 재사용하므로 배포 크기(수 MB)와 메모리 사용량이 크게 줄어듭니다.
- 내부는 창 관리(**TAO**), 웹뷰 추상화(**WRY**), IPC·보안·플러그인을 담당하는 **`tauri` 코어**, 프론트엔드 SDK(**`@tauri-apps/api`**)로 구성됩니다.
- **Tauri v2**에서는 모바일(iOS·Android) 지원, **Capabilities 기반 ACL 보안 모델**, 공식 플러그인 분리, `@tauri-apps/api/core` 경로 변경, `Channel` 스트리밍 등이 핵심 변화입니다.
- 기본 차단(Deny by default)과 Rust의 메모리 안전성 덕분에 보안과 성능이 중요한 데스크톱 앱에 특히 강점을 보입니다.

---

## 연습문제

1. Electron과 Tauri가 각각 어떤 렌더링 엔진과 백엔드 런타임을 사용하는지 비교하고, 그 차이가 **배포 크기**와 **OS 간 UI 일관성**에 어떤 영향을 주는지 설명해 보세요.
2. Tauri 내부의 핵심 크레이트인 **TAO**, **WRY**, **`tauri` 코어**가 각각 어떤 책임을 맡고 있는지 한 문장씩 정리해 보세요.
3. 본인이 만들고 싶은 데스크톱 앱 아이디어를 하나 떠올리고, 그 앱에 Tauri가 적합한 이유와 주의해야 할 점(예: WebView 차이, Rust 구현 범위)을 각각 2가지씩 적어 보세요.
4. Tauri v1과 Tauri v2의 주요 차이점 중 `@tauri-apps/api` 임포트 경로와 보안 권한 설정 방식이 어떻게 바뀌었는지 정리해 보세요.
5. "기본 차단(Deny by default)" 원칙이 데스크톱 앱 보안에서 왜 중요한지, 웹 브라우저 환경과 비교하여 설명해 보세요.

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 Tauri v2 앱 ▶](ch02-개발환경설정과첫앱.md)
