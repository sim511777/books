# 1장. Electron이란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

웹 개발을 하다 보면 한 번쯤은 "우리가 매일 쓰는 HTML, CSS, TypeScript로 설치형 데스크톱 앱을 만들 수 없을까?"라는 생각을 하게 됩니다. **Electron**은 바로 그 질문에 가장 현실적이고 검증된 답을 제시하는 크로스플랫폼 데스크톱 프레임워크입니다. Windows, macOS, Linux에서 동일한 웹 기술 스택으로 네이티브 수준의 데스크톱 애플리케이션을 구축할 수 있으며, 오늘날 수많은 개발자와 기업이 사용하는 **VS Code**, **Slack**, **Discord**, **Notion**, **Postman**, **Obsidian** 등이 모두 Electron 위에 서 있습니다.

이 장에서는 Electron이 내부적으로 어떤 기술의 결합으로 동작하는지, 왜 현대 데스크톱 앱 생태계에서 확고한 위치를 차지하게 되었는지, 그리고 **Tauri**, **Wails**, **Qt** 같은 대안과 비교했을 때 어떤 장단점이 있는지 체계적으로 살펴봅니다.

---

## 1.1 Electron의 탄생과 핵심 아이디어

Electron은 2013년 GitHub이 자사의 크로스플랫폼 텍스트 에디터인 **Atom**을 만들기 위해 시작한 **Atom Shell** 프로젝트에서 출발했습니다. 초기 목적은 단순했습니다. "웹 기술의 빠른 생산성과 풍부한 UI 표현력을 유지하면서도, 로컬 파일 시스템을 읽고 쓰고 OS 네이티브 메뉴를 제어할 수 있는 실행 환경을 만들자"는 것이었습니다.

2015년 **Electron**으로 이름이 바뀌어 독립 오픈소스 프로젝트로 공개되었고, 현재는 **OpenJS Foundation** 산하에서 활발히 유지보수되고 있습니다. GitHub이 직접 관리하는 시절부터 지금까지 수주 단위의 안정적인 릴리스 주기를 유지하며, 최신 Chromium과 Node.js를 빠르게 반영하고 있습니다.

### 왜 일반 브라우저가 아니라 Electron인가?

웹 앱도 브라우저에서 실행되지만, 브라우저에는 보안상 의도적으로 막아 둔 영역이 많습니다.

- 사용자의 로컬 파일 시스템에 임의로 접근하거나 디렉터리를 감시하기 어렵습니다.
- OS 네이티브 시스템 트레이, 전역 단축키, 앱 메뉴 바, Dock/작업 표시줄 배지 등을 자유롭게 제어할 수 없습니다.
- 사용자마다 Chrome, Safari, Firefox 등 서로 다른 브라우저와 버전을 사용하므로 CSS/API 호환성을 항상 신경 써야 합니다.
- 웹 앱은 네트워크 없이 완전히 독립된 바이너리로 배포하거나 OS 수준 자동 업데이트를 붙이는 데 한계가 있습니다.

Electron은 **애플리케이션 전용 Chromium 브라우저 엔진**과 **Node.js 런타임**을 하나의 실행 파일 묶음 안에 내장함으로써 이 제약을 해결합니다. 개발자는 "사용자의 브라우저가 어떤 버전인지" 걱정할 필요 없이, 특정 버전의 Chromium에서 정확히 같은 화면과 성능을 보장하는 데스크톱 앱을 만들 수 있습니다.

---

## 1.2 Chromium + Node.js 결합 구조

Electron을 한 문장으로 요약하면 **"Chromium의 렌더링 엔진 + Node.js의 시스템 런타임 + 네이티브 OS API 바인딩 계층"**입니다.

| 구성 요소 | 역할 |
| --- | --- |
| **Chromium** | HTML/CSS/JavaScript 파싱, 레이아웃, GPU 가속 렌더링, 웹 API(Canvas, WebGL, Audio 등) 제공 |
| **Node.js** | 파일 시스템(`fs`), 네트워크, 암호화(`crypto`), 자식 프로세스, npm 생태계 모듈 실행 |
| **V8 엔진** | Chromium과 Node.js가 모두 공유하는 JavaScript 실행 엔진 (Electron이 단일 V8 인스턴스로 통합) |
| **네이티브 C++ 바인딩** | `app`, `BrowserWindow`, `dialog`, `Menu`, `Tray`, `Notification` 등 Windows/macOS/Linux OS API 연결 |

일반적인 웹 서버 환경에서 Node.js는 `libuv` 이벤트 루프를 돌리며, Chromium은 자체 메시지 루프를 돌립니다. Electron의 핵심 기술적 성취 중 하나는 이 **두 이벤트 루프를 하나로 통합**해, JavaScript 코드에서 브라우저 기능과 Node.js/OS 기능을 자연스럽게 조합할 수 있게 만든 점입니다.

> **참고**: 최신 Electron 보안 표준에서는 보안 경계를 지키기 위해 화면을 그리는 Renderer 프로세스에서 Node.js 직접 접근을 **차단**하고, OS·파일 시스템 작업은 Main 프로세스로 분리해 IPC(프로세스 간 통신)로 연결합니다. 이 구조는 3장과 5장에서 자세히 다룹니다.

### Electron v30+ 버전 체계 이해하기

Electron은 Chromium의 릴리스 주기에 맞춰 **약 8주마다 새로운 메이저 버전**을 발표합니다. 각 메이저 버전은 특정 Chromium, Node.js, V8 버전과 1:1로 고정 매핑됩니다.

예를 들어 **Electron 30** 이상(v30~v35+ 등 최신 안정화 계열)에서는 ES2022+ 문법과 최신 CSS 기능(Container Queries, `:has()`, Subgrid 등), 그리고 현대적인 Node.js LTS 기능을 별도의 폴리필 없이 그대로 활용할 수 있습니다.

실제 프로젝트에서 현재 실행 중인 Electron·Chromium·Node.js·V8 버전은 다음과 같이 TypeScript 코드로 간단히 확인할 수 있습니다.

```typescript
// 실행 환경의 주요 엔진 버전 정보를 출력하는 예제
export interface RuntimeVersions {
  electron: string
  chrome: string
  node: string
  v8: string
  platform: NodeJS.Platform
}

export function getRuntimeVersions(): RuntimeVersions {
  return {
    electron: process.versions.electron,
    chrome: process.versions.chrome,
    node: process.versions.node,
    v8: process.versions.v8,
    platform: process.platform
  }
}

const info = getRuntimeVersions()
console.log(
  `Electron ${info.electron} | Chromium ${info.chrome} | Node.js ${info.node} | V8 ${info.v8}`
)
```

위 코드는 Node.js의 전역 `process.versions` 객체를 읽습니다. Electron 환경에서는 표준 Node.js의 `node`, `v8` 속성 외에 `electron`과 `chrome` 속성이 추가로 제공됩니다.

실행 환경에 따라 대략 다음과 같은 형태로 출력됩니다.

```text
Electron 34.x.x | Chromium 132.x.x.x | Node.js 20.x.x | V8 13.2.x.x
```

### 릴리스 주기 및 지원 정책 (EOL)

Electron은 보안 취약점이 발견되기 쉬운 **Chromium**을 내장하고 있기 때문에, 구버전을 오래 방치하면 위험합니다. Electron 팀은 동시에 **최신 3개의 안정(stable) 메이저 버전**에만 보안 패치와 버그 수정을 백포트합니다.

| 단계 | 설명 | 권장 대응 |
| --- | --- | --- |
| **Latest Stable** | 최신 Chromium·Node.js가 반영된 안정 버전 | 신규 프로젝트 시작 권장 |
| **Previous Stable (N-1, N-2)** | 보안 패치 및 중요 버그 수정 유지 | 정기적인 업그레이드 계획 수립 |
| **End of Life (N-3 이하)** | 공식 보안 패치 종료 | 가능한 한 빠르게 상위 버전으로 마이그레이션 |

따라서 실무에서는 분기별 또는 반기별로 `electron` 버전을 한 메이저씩 올리고, 각 메이저의 **Breaking Changes(주요 변경사항)** 문서를 확인하는 습관이 중요합니다.

### TypeScript와 Electron의 시너지

Electron의 가장 큰 특징 중 하나는 **프론트엔드와 시스템 계층이 모두 JavaScript/TypeScript**라는 점입니다. TypeScript를 전면 도입하면 다음과 같은 실질적인 이점이 생깁니다.

1. **Main ↔ Preload ↔ Renderer 간 계약(Contract) 공유**
   IPC 채널 이름, 요청 파라미터 타입, 반환값 타입을 하나의 공용 인터페이스(`shared/ipc.ts`)에 정의해 두면, 한쪽 시그니처를 바꿨을 때 다른 쪽에서 즉시 컴파일 오류가 발생합니다.
2. **런타임 환경 오용 방지**
   Node.js 전용 타입(`fs`, `Buffer`, `BrowserWindow`)과 브라우저 전용 타입(`HTMLElement`, `window`, `document`)을 `tsconfig`로 분리해 엉뚱한 계층에서 API를 호출하는 실수를 줄여 줍니다.
3. **자동 완성과 안전한 리팩터링**
   `BrowserWindowConstructorOptions`나 `webPreferences`처럼 옵션이 방대한 Electron API도 IDE 자동 완성과 JSDoc으로 훨씬 빠르고 정확하게 다룰 수 있습니다.

---

## 1.3 대표 사례로 보는 Electron의 가능성

"웹 기술로 만든 데스크톱 앱은 느리고 무겁지 않을까?"라는 선입견과 달리, 올바르게 설계된 Electron 앱은 전 세계 수천만 명의 개발자와 지식 근로자가 매일 몇 시간씩 사용하는 핵심 도구로 자리 잡았습니다.

- **Visual Studio Code (Microsoft)**: Electron의 대표적인 성공 사례입니다. Monaco 에디터, 확장 프로그램 호스트 프로세스 분리, 지연 로딩, GPU 가속 렌더링을 조합해 빠른 체감 속도와 방대한 생태계를 동시에 달성했습니다.
- **Slack / Discord**: 웹 버전과 데스크톱 버전의 UI 코드베이스를 공유하면서, OS 알림·시스템 트레이·자동 시작·화면 공유 같은 네이티브 기능을 통합해 개발 비용을 획기적으로 줄였습니다.
- **Notion / Obsidian**: 풍부한 리치 텍스트·마크다운 편집기와 로컬 캐시/파일 시스템 연동을 결합했습니다. 특히 Obsidian은 사용자의 로컬 볼트(폴더)를 직접 읽고 쓰면서 수많은 커뮤니티 플러그인을 지원합니다.
- **Postman / Insomnia**: API 클라이언트 도구로서 CORS 제약 없이 HTTP/gRPC/WebSocket 요청을 자유롭게 보내기 위해 Node.js 네트워킹 계층을 적극 활용합니다.
- **Figma Desktop**: 웹 기반 디자인 툴에 로컬 폰트 접근, 탭 관리, 네이티브 메뉴를 결합해 브라우저보다 더 쾌적한 작업 환경을 제공합니다.

이 앱들의 공통점은 **복잡하고 유연한 UI가 핵심 경쟁력**이며, **웹 서비스와 데스크톱 앱 간 코드 재사용 가치가 높다**는 것입니다.

---

## 1.4 Electron의 장점과 한계

모든 기술에는 트레이드오프가 있습니다. Electron을 실무에 도입하기 전에 강점과 약점을 객관적으로 파악해야 합니다.

### 주요 장점

1. **압도적인 개발 생산성과 웹 생태계 활용**
   React, Vue, Svelte, Tailwind CSS, TypeScript 등 이미 익숙한 웹 도구와 수십만 개의 npm 패키지를 그대로 쓸 수 있습니다.
2. **단일 코드베이스 크로스플랫폼 지원**
   하나의 저장소로 Windows, macOS(Intel/Apple Silicon), Linux용 인스톨러를 동시에 빌드할 수 있습니다. OS별 분기 처리는 필요한 네이티브 지점에만 최소화할 수 있습니다.
3. **일관된 렌더링 환경**
   내장된 Chromium 버전이 고정되어 있으므로 브라우저 파편화로 인한 CSS 버그나 JavaScript 호환성 문제가 거의 사라집니다.
4. **검증된 성숙도와 풍부한 생태계**
   `electron-vite`, `electron-builder`, `electron-updater`, `electron-store`, Playwright 기반 E2E 테스트 등 실무에 필요한 주변 도구가 매우 잘 갖춰져 있습니다.
5. **로컬·네트워크 혼합 아키텍처에 강점**
   CORS 제한 없는 요청, 로컬 SQLite/파일 I/O, 오프라인 우선(Offline-first) 동기화 등을 유연하게 구현할 수 있습니다.

### 주요 한계와 주의점

1. **설치 파일 크기(번들 용량)**
   Chromium과 Node.js를 앱마다 포함하므로, 아주 단순한 앱이라도 기본 압축 용량이 대략 70~100MB 내외, 압축 해제 시 200MB 이상을 차지합니다.
2. **메모리 사용량**
   앱 자체뿐만 아니라 Main, Renderer, GPU, Utility 등 여러 Chromium 프로세스가 뜨기 때문에, 유휴 상태에서도 네이티브 C++/Rust 앱보다 메모리를 더 많이 사용합니다. 다중 창을 무분별하게 열면 사용량이 빠르게 커집니다.
3. **CPU·배터리 소모와 부주의한 코드의 파급력**
   React/DOM 리렌더링이 과도하거나 Main 프로세스에서 동기식 무거운 연산을 수행하면 앱이 버벅이거나 노트북 배터리를 빠르게 소모할 수 있습니다.
4. **소스 코드 노출 가능성**
   기본적으로 번들된 JavaScript 코드가 `app.asar` 아카이브 안에 들어가므로, 일반 사용자에겐 보이지 않지만 역공학을 완전히 막지는 못합니다. 중요한 비밀 키나 핵심 서버 로직은 반드시 원격 백엔드에 두어야 합니다.
5. **보안 책임**
   웹 콘텐츠(특히 외부 URL이나 사용자 입력 마크다운/HTML)가 Node.js 및 OS API와 연결될 수 있으므로, `contextIsolation`, `sandbox`, CSP 등 보안 설정을 소홀히 하면 일반 웹 사이트의 XSS가 로컬 시스템 장악으로 이어질 수 있습니다.

> **참고**: Electron의 용량과 메모리 단점은 **"아무것도 안 해도 크다"**는 초기 고정 비용에 가깝습니다. 대규모 애플리케이션으로 갈수록 앱 자체 로직이 차지하는 비중이 커지며, 반대로 **성능·메모리 관리가 정말 중요한 앱**이라면 14장에서 다룰 `UtilityProcess` 분리, 지연 로딩, 번들 슬림화로 충분히 개선할 수 있습니다.

---

## 1.5 대안 프레임워크와의 비교

데스크톱 앱을 웹 기술로 만드는 도구가 Electron만 있는 것은 아닙니다. 최근 몇 년 사이 **Tauri**와 **Wails**가 가벼운 대안으로 주목받고 있으며, 전통적인 네이티브 크로스플랫폼 영역에는 **Qt**가 자리 잡고 있습니다.

| 항목 | Electron (v30+) | Tauri (v2) | Wails (v2) | Qt (QML / C++) |
| --- | --- | --- | --- | --- |
| **UI 렌더링 엔진** | 앱에 내장된 **Chromium** | OS 기본 **WebView** (WebView2 / WebKit) | OS 기본 **WebView** | 자체 네이티브 렌더링 엔진 |
| **백엔드 언어** | **TypeScript / JavaScript (Node.js)** | **Rust** | **Go** | **C++** (Python 바인딩 가능) |
| **기본 설치 용량** | 약 80~120 MB+ | 약 3~15 MB | 약 5~20 MB | 약 20~60 MB |
| **초기 메모리 사용량** | 보통 100~200 MB+ | 보통 30~80 MB | 보통 40~90 MB | 매우 낮음 (수십 MB) |
| **브라우저 일관성** | **매우 높음** (버전 고정) | OS별 WebView 차이 존재 | OS별 WebView 차이 존재 | 해당 없음 (동일 엔진) |
| **프론트엔드 생산성** | 매우 높음 (npm 생태계 직접 사용) | 높음 (단, 백엔드는 Rust 학습 필요) | 높음 (단, 백엔드는 Go 학습 필요) | 중간 (QML/C++ 생태계) |
| **네이티브 연동/성숙도** | 매우 높음 (10년+ 검증) | 빠르게 성장 중 | 중소형 도구에 적합 | 최상 (산업/임베디드 표준) |

### Tauri / Wails와 무엇이 가장 크게 다른가?

핵심 차이는 두 가지입니다.

1. **렌더링 엔진을 내장하는가, OS의 것을 빌려 쓰는가?**
   - **Tauri / Wails**는 Windows의 WebView2, macOS의 Safari WebKit, Linux의 WebKitGTK를 빌려 쓰기 때문에 바이너리가 놀라울 정도로 작습니다. 대신 Linux 환경이나 구형 OS에서 CSS 렌더링, 미디어 코덱, 폰트 렌더링, Web API 지원 차이가 발생할 수 있어 세 OS 모두에서 꼼꼼히 테스트해야 합니다.
   - **Electron**은 Chromium을 통째로 포함해 용량이 크지만, 세 OS 어디서나 **동일한 최신 웹 엔진**을 보장합니다. 복잡한 캔버스 편집기, PDF 뷰어, WebRTC 영상 통화, 리치 에디터처럼 렌더링 일관성이 치명적인 앱에서는 이 점이 결정적입니다.
2. **백엔드 언어가 TypeScript/Node.js인가?**
   - **Tauri**는 Rust, **Wails**는 Go로 시스템 계층을 작성합니다. Rust나 Go를 이미 잘 다루는 팀이라면 Tauri/Wails는 훌륭한 선택입니다.
   - 반면 웹 개발자 중심 팀이거나, 이미 검증된 npm 라이브러리(마크다운 파서, 파일 처리, SQLite 바인딩 등)를 단일 언어로 통합하고 싶다면 **Electron + TypeScript**가 학습 비용과 유지보수 비용 면에서 유리합니다.

---

## 1.6 실무에서의 프레임워크 선택 기준

프로젝트 초기에 어떤 도구를 선택해야 할지 고민된다면 아래 기준을 참고해 보세요.

### Electron이 적합한 경우

- 이미 React/Vue/TypeScript 기반 **웹 서비스가 있고** 이를 데스크톱 앱으로 확장해야 하는 경우
- 에디터, 협업 툴, API 클라이언트, 대시보드처럼 **UI가 복잡하고 세 OS 간 동일한 렌더링**이 중요한 경우
- 팀 내에 Rust/C++ 인력 없이 **TypeScript와 Node.js만으로 빠르게 MVP와 제품**을 출시해야 하는 경우
- 자동 업데이트, 코드 서명, 크래시 리포팅, E2E 테스트 등 **성숙한 상용 배포 파이프라인**이 필요한 경우

### Tauri / Wails / 네이티브가 더 적합한 경우

- 백그라운드에 상주하는 초경량 유틸리티, 단일 기능 위젯 등 **설치 크기 10MB 이하와 최소 메모리**가 최우선인 경우
- 저사양 임베디드 기기나 3D CAD/영상 편집기처럼 **하드웨어 제어와 극한의 C++/Rust 성능**이 필수인 경우
- 팀이 이미 **Rust 또는 Go**에 익숙하고 OS WebView 차이로 인한 검증 비용을 감당할 수 있는 경우

---

## 1.7 웹 개발자에서 데스크톱 개발자로의 관점 전환

웹 서비스 개발에 익숙한 분이라면 Electron에서 다음 네 가지 관점을 새로 익혀 두면 이후 장들이 훨씬 수월해집니다.

1. **서버가 아니라 사용자 PC에서 실행됩니다.**
   웹에서는 API 서버가 DB와 비밀 키를 안전하게 보관하지만, 데스크톱 앱에서는 사용자 컴퓨터 안에 실행 파일이 설치됩니다. 따라서 OAuth 시크릿, 유료 API 키, 결제 검증 로직은 절대 Electron 코드에 하드코딩하면 안 됩니다.
2. **네트워크 없이도 동작할 수 있어야 합니다.**
   데스크톱 사용자는 오프라인 상태에서도 앱이 켜지고, 기존 로컬 파일이 열리며, 작업 내용이 안전하게 저장되기를 기대합니다.
3. **OS마다 고유한 사용자 관례가 있습니다.**
   단축키(`Ctrl` vs `Cmd`), 창 닫기 동작(종료 vs Dock 유지), 파일 경로 구분자(`\`, `/`), 메뉴바 위치가 OS마다 다릅니다. 4장, 9장, 10장에서 이 차이를 체계적으로 다룹니다.
4. **배포와 업데이트가 개발의 일부입니다.**
   웹처럼 서버에 배포하고 새로고침을 누르면 끝나지 않습니다. Windows/macOS/Linux용 설치 파일 패키징, 코드 서명·공증, 자동 업데이트(16~17장)까지 설계해야 비로소 제품이 완성됩니다.

### 이 책에서 익힐 핵심 방향

Electron 입문서가 과거(Electron 10~15 시절) 자료에 머물러 있는 경우가 많습니다. 과거에는 빠른 데모를 위해 `nodeIntegration: true`와 `contextIsolation: false`를 켜 두고, Renderer에서 바로 `require('fs')`를 호출하는 예제가 흔했습니다. 하지만 **Electron v30+ 시대에는 이러한 방식이 심각한 보안 안티패턴**입니다.

이 책은 처음부터 끝까지 **현대적인 실무 표준**을 따릅니다.

1. **TypeScript 전면 사용**: Main, Preload, Renderer 세 계층 모두 엄격한 타입 시스템으로 연결합니다.
2. **보안 기본값 준수**: `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`를 기본으로 두고 `contextBridge`와 타입 안전한 IPC로만 통신합니다.
3. **`electron-vite` 기반 개발 환경**: 빠른 HMR(Hot Module Replacement)과 깔끔한 번들링을 갖춘 최신 빌드 도구를 사용합니다.
4. **배포까지 완성하는 실전 흐름**: 개발 서버에서 끝내지 않고 `UtilityProcess`, 테스트, 자동 업데이트, `electron-builder` 패키징과 코드 서명, 그리고 마지막 18장의 마크다운 노트 앱까지 단계적으로 완성합니다.

### 한눈에 보는 지원 OS 및 아키텍처

| 운영체제 | 지원 아키텍처 | 대표 배포 포맷 |
| --- | --- | --- |
| **Windows** (10 / 11) | `x64`, `arm64` | NSIS 인스톨러 (`.exe`), Portable |
| **macOS** (최신 및 직전 주요 버전) | `x64` (Intel), `arm64` (Apple Silicon), Universal | `.dmg`, `.zip` (코드 서명 및 공증 권장) |
| **Linux** (주요 데스크톱 배포판) | `x64`, `arm64` | `.AppImage`, `.deb`, `.rpm` |

다음 장에서는 실제로 개발 환경을 구성하고 `electron-vite` + TypeScript로 첫 번째 Electron 앱을 만들어 실행해 보겠습니다.

---

## 요약

- **Electron**은 **Chromium**(렌더링 엔진)과 **Node.js**(시스템 런타임)를 단일 V8 엔진과 통합 이벤트 루프로 결합해, 웹 기술로 Windows/macOS/Linux 데스크톱 앱을 만드는 프레임워크입니다.
- VS Code, Slack, Discord, Notion, Obsidian, Postman 등 수많은 대표 데스크톱 앱이 **높은 UI 유연성**과 **웹/데스크톱 코드 재사용성**을 위해 Electron을 사용합니다.
- Electron은 OS 간 **일관된 렌더링**과 **TypeScript/npm 단일 생태계**가 큰 장점이지만, 내장 Chromium 때문에 **설치 파일 크기와 기본 메모리 사용량이 크다**는 트레이드오프가 있습니다.
- **Tauri / Wails**는 OS 기본 WebView를 활용해 매우 가볍지만 OS별 렌더링 차이와 Rust/Go 학습 비용이 따릅니다. 복잡한 UI와 빠른 TypeScript 생산성이 중요하다면 Electron이 여전히 강력한 선택지입니다.
- 현대 Electron(v30+) 개발에서는 **보안 기본값(`contextIsolation`, `sandbox`)**과 **명확한 IPC 분리**를 첫 장부터 습관화해야 합니다.

---

## 연습문제

1. 일반 웹 브라우저에서 실행되는 웹 애플리케이션과 비교했을 때, Electron 데스크톱 앱이 추가로 해결할 수 있는 문제 3가지를 들어 설명하세요.
2. Electron 내부에서 **Chromium**, **Node.js**, **V8 엔진**, **네이티브 C++ 바인딩**이 각각 어떤 역할을 담당하는지 자신의 말로 정리해 보세요.
3. Electron에서 설치 파일 용량과 기본 메모리 사용량이 Tauri나 Wails보다 큰 **근본적인 기술 이유**를 설명하세요.
4. 다음 두 프로젝트를 새로 기획한다고 가정할 때, 각각 Electron과 Tauri/Qt 중 어떤 도구가 더 적합할지 이유와 함께 선택해 보세요.
   - (a) 사내 웹 디자인 협업 툴의 데스크톱 버전 (리치 캔버스 UI, 웹 프론트엔드 팀이 3개월 내 출시)
   - (b) OS 메뉴바에 상주하며 네트워크 속도만 표시하는 초경량 유틸리티 (목표 용량 5MB 이하, 상시 메모리 30MB 이하)
5. `process.versions`를 출력하는 TypeScript 예제 코드가 일반 Node.js 환경과 Electron 환경에서 어떤 출력 차이를 보이는지 설명하세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
