# 부록. Wails 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: REST API 테스터](ch18-실전프로젝트RESTAPI테스터.md) | [목차](00-목차.md)

---

이 부록은 Wails v2 프로젝트를 개발·디버깅·배포할 때 자주 찾는 CLI 명령어, Go/TypeScript 런타임 API 대응표, `wails.json` 기본 템플릿, 그리고 Electron·Tauri·Wails 비교표를 한눈에 볼 수 있도록 정리한 참조 문서입니다.

---

## A.1 `wails` CLI 명령어 표

| 명령어 | 주요 플래그 | 설명 |
| :--- | :--- | :--- |
| `wails doctor` | — | Go, Node.js, WebView2/WebKitGTK, NSIS 등 필수 도구 설치 상태 점검 |
| `wails init` | `-n <name> -t <template>` | 새 Wails 프로젝트 생성 (예: `react-ts`, `vue-ts`, `svelte-ts`, `vanilla-ts`) |
| `wails dev` | `-loglevel Debug`, `-s` | 핫 리로드 개발 서버와 데스크톱 앱 동시 실행 (`http://localhost:34115` 포함) |
| `wails build` | `-clean`, `-platform`, `-ldflags`, `-tags`, `-nsis`, `-devtools`, `-debug`, `-trimpath`, `-webview2`, `-s` | 프로덕션 실행 파일 및 OS 번들/인스톨러 생성 |
| `wails generate module` | — | Go 바인딩 구조체/메서드를 스캔해 `frontend/wailsjs/` TypeScript 타입·래퍼 재생성 |
| `wails generate template` | `-n <name> -f <dir>` | 현재 프로젝트 기반으로 재사용 가능한 커스텀 템플릿 생성 |
| `wails show releasenotes` | — | 설치된 Wails CLI 버전의 릴리스 노트 표시 |
| `wails update` | — | Wails CLI를 최신 버전으로 업데이트 |
| `wails version` | — | 현재 설치된 Wails 버전 출력 |

> **자주 쓰는 릴리스 빌드 조합**
>
> ```bash
> wails build -clean -trimpath -ldflags "-s -w"
> ```

---

## A.2 핵심 `runtime` API 대응표 (Go ↔ TypeScript)

Go에서는 `github.com/wailsapp/wails/v2/pkg/runtime` 패키지를 import해 첫 인자로 `ctx`를 넘깁니다. TypeScript에서는 `frontend/wailsjs/runtime/runtime`에서 import하며 `ctx` 인자 없이 호출합니다.

### 창(Window) 제어

| 기능 | Go (`runtime.*`) | TypeScript (`wailsjs/runtime`) |
| :--- | :--- | :--- |
| 제목 변경 | `WindowSetTitle(ctx, title)` | `WindowSetTitle(title)` |
| 크기 변경 | `WindowSetSize(ctx, w, h)` | `WindowSetSize(w, h)` |
| 최소/최대 크기 | `WindowSetMinSize(ctx, w, h)` / `WindowSetMaxSize` | `WindowSetMinSize(w, h)` / `WindowSetMaxSize` |
| 화면 중앙 이동 | `WindowCenter(ctx)` | `WindowCenter()` |
| 최소화/복원 | `WindowMinimise(ctx)` / `WindowUnminimise(ctx)` | `WindowMinimise()` / `WindowUnminimise()` |
| 최대화 토글 | `WindowToggleMaximise(ctx)` | `WindowToggleMaximise()` |
| 전체 화면 토글 | `WindowFullscreen(ctx)` / `WindowUnfullscreen(ctx)` | `WindowFullscreen()` / `WindowUnfullscreen()` |
| 창 숨김/표시 | `WindowHide(ctx)` / `WindowShow(ctx)` | `WindowHide()` / `WindowShow()` |
| 항상 위 | `WindowSetAlwaysOnTop(ctx, b)` | `WindowSetAlwaysOnTop(b)` |
| 앱 종료 | `Quit(ctx)` | `Quit()` |

### 이벤트(Events) 버스

| 기능 | Go (`runtime.*`) | TypeScript (`wailsjs/runtime`) |
| :--- | :--- | :--- |
| 이벤트 발행 | `EventsEmit(ctx, name, data...)` | `EventsEmit(name, ...data)` |
| 이벤트 구독 | `EventsOn(ctx, name, fn)` | `EventsOn(name, fn)` (해제 함수 반환) |
| 1회성 구독 | `EventsOnce(ctx, name, fn)` | `EventsOnce(name, fn)` |
| 다중 1회 구독 | `EventsOnMultiple(ctx, name, fn, count)` | `EventsOnMultiple(name, fn, count)` |
| 구독 해제 | `EventsOff(ctx, name, extra...)` | `EventsOff(name, ...extra)` |
| 전체 구독 해제 | `EventsOffAll(ctx)` | `EventsOffAll()` |

### 대화상자, 브라우저, 클립보드, 로깅

| 기능 | Go (`runtime.*`) | TypeScript (`wailsjs/runtime`) |
| :--- | :--- | :--- |
| 파일 열기 창 | `OpenFileDialog(ctx, opts)` | — (Go 바인딩으로 감싸서 호출) |
| 파일 저장 창 | `SaveFileDialog(ctx, opts)` | — (Go 바인딩으로 감싸서 호출) |
| 폴더 선택 창 | `OpenDirectoryDialog(ctx, opts)` | — (Go 바인딩으로 감싸서 호출) |
| 메시지 창 | `MessageDialog(ctx, opts)` | — (Go 바인딩으로 감싸서 호출) |
| 외부 브라우저 열기 | `BrowserOpenURL(ctx, url)` | `BrowserOpenURL(url)` |
| 클립보드 읽기/쓰기 | `ClipboardGetText(ctx)` / `ClipboardSetText(ctx, text)` | `ClipboardGetText()` / `ClipboardSetText(text)` |
| 모니터 정보 | `ScreenGetAll(ctx)` | `ScreenGetAll()` |
| 로그 기록 | `LogDebug` / `LogInfo` / `LogWarning` / `LogError` | `LogDebug` / `LogInfo` / `LogWarning` / `LogError` |
| 환경 정보 | `Environment(ctx)` | `Environment()` |

---

## A.3 `wails.json` 기본 템플릿

프로젝트 루트의 `wails.json`은 프론트엔드 빌드 스크립트, 산출물 이름, 앱 메타데이터를 정의합니다.

```json
{
  "$schema": "https://wails.io/schemas/config.v2.json",
  "name": "restpilot",
  "outputfilename": "restpilot",
  "frontend:install": "npm install",
  "frontend:build": "npm run build",
  "frontend:dev:watcher": "npm run dev",
  "frontend:dev:serverUrl": "auto",
  "wailsjsdir": "./frontend",
  "author": {
    "name": "Example Studio",
    "email": "dev@example.com"
  },
  "info": {
    "companyName": "Example Studio",
    "productName": "RestPilot",
    "productVersion": "1.2.0",
    "copyright": "Copyright © 2026 Example Studio",
    "comments": "REST API Tester built with Wails v2"
  }
}
```

| 필드 | 설명 |
| :--- | :--- |
| `name` | Wails 프로젝트 식별 이름 |
| `outputfilename` | `build/bin/` 아래 생성될 실행 파일 기본 이름 |
| `frontend:install` | 의존성 설치 명령어 (pnpm/yarn 사용 시 변경 가능) |
| `frontend:build` | 프로덕션 빌드 전 실행할 프론트엔드 명령어 |
| `frontend:dev:watcher` | `wails dev` 시 백그라운드로 띄울 Vite 등 개발 서버 |
| `frontend:dev:serverUrl` | `"auto"`로 두면 Vite 출력에서 자동으로 URL을 감지 |
| `wailsjsdir` | `wailsjs/` 디렉터리가 생성될 상위 경로 |

---

## A.4 Tauri vs Electron vs Wails 비교표

| 항목 | Electron | Tauri (v2) | Wails (v2) |
| :--- | :--- | :--- | :--- |
| 백엔드 언어 | Node.js (JavaScript/TypeScript) | Rust | Go |
| 렌더링 엔진 | 번들 Chromium | OS 네이티브 WebView | OS 네이티브 WebView |
| 기본 바이너리 크기 | 큼 (~100MB+ 수준) | 매우 작음 (~3~10MB 수준) | 작음 (~8~20MB 수준) |
| 유휴 메모리 사용량 | 높음 (Chromium 프로세스 포함) | 낮음 | 낮음 |
| 컴파일/개발 속도 | 매우 빠름 (인터프리터) | 빌드 시간 다소 김 | 매우 빠름 (Go 컴파일러) |
| 프론트엔드 생태계 | 모든 웹 프레임워크 | 모든 웹 프레임워크 | 모든 웹 프레임워크 |
| IPC 타입 생성 | 수동 또는 별도 도구 | 명령어/스펙 기반 | `wailsjs` TypeScript 자동 생성 |
| 내장 자동 업데이터 | `electron-updater` 등 성숙 | 공식 업데이터 플러그인 | 직접 구현 필요 |
| 생태계/레퍼런스 | 매우 풍부 (VS Code, Slack 등) | 빠르게 성장 중 | Go 개발자 중심 성장 중 |
| 추천 시나리오 | JS 단일 스택, 브라우저 렌더링 완전 통일 필요 | 극소 바이너리·Rust 보안/성능 중시 | Go 백엔드/네트워크 도구, 빠른 생산성과 가벼운 배포 중시 |

> **선택 팁**: 이미 Go로 CLI 도구, API 서버, 동시성 워커를 작성해 둔 팀이라면 기존 패키지를 거의 그대로 재사용해 데스크톱 UI를 붙일 수 있는 **Wails**가 가장 높은 개발 효율을 제공합니다.

---

## A.5 `options.App` 주요 필드 빠른 참조

`main.go`의 `wails.Run(&options.App{...})`에서 자주 설정하는 핵심 필드입니다.

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `Title` | `string` | 앱 창의 기본 제목 |
| `Width`, `Height` | `int` | 시작 시 창 너비/높이(논리 픽셀) |
| `MinWidth`, `MinHeight` | `int` | 창 최소 크기 제한 |
| `MaxWidth`, `MaxHeight` | `int` | 창 최대 크기 제한 |
| `DisableResize` | `bool` | 창 크기 조절 비활성화 |
| `Fullscreen` | `bool` | 전체 화면으로 시작 |
| `Frameless` | `bool` | OS 기본 타이틀바 제거 (커스텀 타이틀바 구현 시 사용) |
| `AlwaysOnTop` | `bool` | 항상 다른 창 위에 표시 |
| `AssetServer` | `*assetserver.Options` | `embed.FS` 자산 및 커스텀 미들웨어/핸들러 설정 |
| `BackgroundColour` | `*options.RGBA` | 웹뷰 로드 전 표시되는 기본 배경색 |
| `Menu` | `*menu.Menu` | 네이티브 메뉴바 및 단축키 등록 |
| `Logger` | `logger.Logger` | 커스텀 로거 구현체 주입 |
| `LogLevel` / `LogLevelProduction` | `logger.LogLevel` | 개발/프로덕션 환경별 기본 로그 레벨 |
| `OnStartup` | `func(context.Context)` | 앱 시작 직후 실행 (`ctx` 저장용) |
| `OnDomReady` | `func(context.Context)` | 프론트엔드 DOM 로드 완료 후 실행 |
| `OnBeforeClose` | `func(context.Context) bool` | 닫기 직전 호출 (`true` 반환 시 종료 취소) |
| `OnShutdown` | `func(context.Context)` | 프로세스 종료 직전 리소스 정리 |
| `Bind` | `[]any` | 프론트엔드에 노출할 Go 구조체 포인터 목록 |

---

## A.6 자주 겪는 문제 해결 체크리스트

| 증상 | 주요 원인 | 해결 방법 |
| :--- | :--- | :--- |
| 프론트엔드에서 Go 메서드가 보이지 않음 | `Bind` 누락, 소문자(비공개) 메서드, 바인딩 미갱신 | 메서드를 대문자로 시작하게 만들고 `wails generate module` 실행 |
| `go test`에서 `runtime.*` 패닉 발생 | 유효한 Wails `ctx` 없이 런타임 함수 직접 호출 | 런타임 호출을 인터페이스로 추상화하고 테스트용 가짜 구현체 주입 |
| Linux 빌드 시 `webkit2gtk` 헤더 없음 오류 | GTK3/WebKit2GTK 개발 패키지 미설치 또는 버전 불일치 | `libwebkit2gtk-4.1-dev` 설치 후 `-tags webkit2_41`로 빌드 |
| `wails dev` 중 화면이 하얗게 나옴 | 프론트엔드 dev 서버 포트 감지 실패 또는 JS 런타임 예외 | `wails.json`의 `frontend:dev:serverUrl` 확인 및 `Ctrl+Shift+I` 콘솔 점검 |
| Windows에서 스마트스크린 경고 발생 | 미서명 실행 파일/인스톨러 배포 | `signtool`로 SHA-256 타임스탬프 코드 서명 적용 |
| React StrictMode에서 이벤트가 2번 실행됨 | `useEffect`에서 `EventsOn` 구독 해제 누락 | `const off = EventsOn(...); return () => off();` 형태로 cleanup 반환 |

---

📖 [◀ 이전: 18장. 실전 프로젝트: REST API 테스터](ch18-실전프로젝트RESTAPI테스터.md) | [목차](00-목차.md)
