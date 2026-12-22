# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 로컬 마크다운 노트 데스크톱 앱](ch18-실전프로젝트마크다운노트앱.md) | [목차](00-목차.md)

---

이 부록에서는 Tauri v2 데스크톱 앱을 개발하고 배포할 때 자주 찾아보게 되는 핵심 레퍼런스를 한곳에 정리했습니다. Tauri CLI 치트시트, Electron과 Tauri의 구조적 비교, 공식 플러그인 목록, 그리고 학습을 이어 갈 수 있는 공식 참고 자료를 필요할 때마다 빠르게 확인해 보세요.

---

## A.1 Tauri v2 CLI 치트시트

패키지 매니저에 따라 `npx tauri`, `pnpm tauri`, `cargo tauri` 형태로 동일하게 실행할 수 있습니다.

### 프로젝트 생성 및 정보 확인

| 명령 | 설명 |
|---|---|
| `npm create tauri-app@latest` | 대화형 마법사로 새 Tauri v2 프로젝트 생성 |
| `npx tauri info` | OS, Node, Rust, WebView, 플러그인 버전 등 환경 진단 정보 출력 |
| `npx tauri add <plugin>` | 공식 플러그인 설치(Rust 크레이트, npm 패키지, 기본 권한 일괄 추가) |
| `npx tauri icon <image.png>` | 1024×1024 원본 이미지로 모든 플랫폼용 아이콘 일괄 생성 |

### 개발 및 디버깅

| 명령 | 설명 |
|---|---|
| `npx tauri dev` | 프런트엔드 개발 서버와 Rust 백엔드를 함께 실행(HMR 지원) |
| `npx tauri dev --release` | 릴리스 최적화 모드로 개발 실행 |
| `npx tauri dev --no-watch` | Rust 파일 감시(자동 재컴파일) 비활성화 |
| `npx tauri dev --features <feat>` | 특정 Cargo feature 플래그 활성화 후 실행 |
| `npx tauri dev -- --open` | 브라우저 등 추가 인자 전달 |

### 빌드, 서명 및 배포

| 명령 | 설명 |
|---|---|
| `npx tauri build` | 현재 OS용 프로덕션 바이너리 및 설치 파일 빌드 |
| `npx tauri build --debug` | 디버그 심볼이 포함된 번들 빌드(크래시 분석용) |
| `npx tauri build --bundles nsis,msi` | 지정한 번들 형식만 선택 빌드 |
| `npx tauri build --target universal-apple-darwin` | macOS Universal(arm64 + x86_64) 번들 빌드 |
| `npx tauri build --config src-tauri/tauri.staging.conf.json` | 스테이징 등 보조 설정 파일을 병합해 빌드 |
| `npx tauri signer generate -w ~/.tauri/app.key` | Updater용 비대칭 서명 키 쌍 생성 |
| `npx tauri signer sign <file>` | 특정 파일에 Updater 서명(`.sig`) 수동 생성 |

### 모바일(참고)

| 명령 | 설명 |
|---|---|
| `npx tauri android init` / `npx tauri android dev` | Android 프로젝트 초기화 및 에뮬레이터/기기 실행 |
| `npx tauri ios init` / `npx tauri ios dev` | iOS 프로젝트 초기화 및 시뮬레이터/기기 실행(macOS 전용) |

---

## A.2 Electron vs Tauri v2 비교

두 프레임워크는 모두 웹 기술로 크로스플랫폼 데스크톱 앱을 만든다는 공통점이 있지만, 아키텍처와 런타임 선택이 정반대에 가깝습니다.

| 비교 항목 | Tauri v2 | Electron |
|---|---|---|
| **백엔드 언어** | Rust | Node.js (JavaScript / TypeScript) |
| **렌더링 엔진** | OS 기본 WebView (WebView2 / WKWebView / WebKitGTK) | 앱마다 Chromium 번들 포함 |
| **기본 설치 파일 크기** | 약 3~10 MB (플랫폼/의존성에 따라 상이) | 약 80~150 MB 이상 |
| **유휴 메모리 사용량** | 상대적으로 매우 낮음 | Chromium 다중 프로세스로 인해 상대적으로 높음 |
| **모바일 지원** | v2부터 Android / iOS 공식 지원 | 미지원(데스크톱 전용) |
| **렌더링 일관성** | OS별 WebView 버전 차이 고려 필요 | 모든 OS에서 동일한 Chromium 버전 보장 |
| **보안 모델** | Capabilities 기반 최소 권한 제어, IPC 기본 격리 | Node 통합/preload/contextIsolation 직접 엄격 관리 필요 |
| **생태계 및 성숙도** | 빠르게 성장 중(v2 안정화) | 매우 성숙하고 방대한 레퍼런스/엔터프라이즈 사례 |
| **자동 업데이트** | `tauri-plugin-updater` (서명 검증 강제) | `electron-updater` 등 다양한 커뮤니티 도구 |
| **적합한 경우** | 경량 유틸리티, 고성능 로컬 도구, 보안 중시 앱, 낮은 메모리 점유율 | 기존 Node.js 백엔드 코드 재사용, 완벽히 동일한 Chromium 렌더링 필요 |

> **참고**: 어느 한쪽이 절대적으로 우월하지는 않습니다. 팀이 이미 Rust에 익숙하거나 경량·고성능·모바일 확장이 중요하다면 Tauri v2가 매우 강력하며, 기존 대형 Node.js 네이티브 모듈에 강하게 결합되어 있거나 모든 플랫폼에서 픽셀 단위로 동일한 Chromium 엔진이 필수적이라면 Electron이 합리적인 선택이 될 수 있습니다.

---

## A.3 주요 공식 플러그인 목록 (`tauri-plugin-*`)

Tauri v2는 핵심 코어를 가볍게 유지하기 위해 대부분의 OS 기능을 공식 플러그인으로 분리했습니다. `npx tauri add <이름>`으로 손쉽게 설치할 수 있습니다.

### 파일, 데이터 및 시스템

| 플러그인 (`tauri-plugin-*`) | npm 패키지 | 주요 기능 |
|---|---|---|
| `fs` | `@tauri-apps/plugin-fs` | 스코프 기반 파일 및 디렉터리 읽기/쓰기/감시 |
| `dialog` | `@tauri-apps/plugin-dialog` | OS 네이티브 파일 열기·저장, 알림·확인 대화상자 |
| `store` | `@tauri-apps/plugin-store` | JSON 기반 키-값 로컬 설정 영속화 |
| `sql` | `@tauri-apps/plugin-sql` | SQLite, MySQL, PostgreSQL 연동 |
| `clipboard-manager` | `@tauri-apps/plugin-clipboard-manager` | 시스템 클립보드 텍스트/이미지 읽기·쓰기 |
| `os` | `@tauri-apps/plugin-os` | OS 종류, 버전, 아키텍처, 로캘 정보 조회 |
| `process` | `@tauri-apps/plugin-process` | 현재 앱 종료(`exit`) 및 재시작(`relaunch`) |
| `shell` | `@tauri-apps/plugin-shell` | 허용된 외부 프로그램, 사이드카, 기본 브라우저 실행 |
| `opener` | `@tauri-apps/plugin-opener` | 파일/URL을 OS 기본 앱으로 열기(v2 권장) |
| `http` | `@tauri-apps/plugin-http` | Rust 계층을 통한 CORS 없는 HTTP 요청 |

### 윈도우, UI 및 사용자 경험

| 플러그인 (`tauri-plugin-*`) | npm 패키지 | 주요 기능 |
|---|---|---|
| `notification` | `@tauri-apps/plugin-notification` | OS 네이티브 데스크톱 알림 전송 |
| `global-shortcut` | `@tauri-apps/plugin-global-shortcut` | 앱이 포커스되지 않았을 때도 동작하는 전역 단축키 |
| `window-state` | `@tauri-apps/plugin-window-state` | 창 크기·위치·최대화 상태 자동 저장 및 복원 |
| `single-instance` | `@tauri-apps/plugin-single-instance` | 앱 중복 실행 방지 및 두 번째 인자 전달 |
| `autostart` | `@tauri-apps/plugin-autostart` | OS 로그인 시 앱 자동 실행 등록 |
| `deep-link` | `@tauri-apps/plugin-deep-link` | 커스텀 URL 스킴(`myapp://...`) 처리 |
| `positioner` | `@tauri-apps/plugin-positioner` | 화면 중앙/트레이 근처 등 창 위치 간편 배치 |

### 배포, 관측성 및 보안

| 플러그인 (`tauri-plugin-*`) | npm 패키지 | 주요 기능 |
|---|---|---|
| `updater` | `@tauri-apps/plugin-updater` | 서명 검증 기반 인앱 자동 업데이트 |
| `log` | `@tauri-apps/plugin-log` | 콘솔/파일/웹뷰 통합 로깅 |
| `stronghold` | `@tauri-apps/plugin-stronghold` | 암호화된 로컬 시크릿·자격 증명 저장소 |
| `upload` | `@tauri-apps/plugin-upload` | 진행률 콜백을 지원하는 파일 업로드/다운로드 |

> **팁**: 플러그인을 설치한 뒤에는 반드시 `src-tauri/capabilities/` 아래의 권한 파일에 필요한 최소 권한만 추가되어 있는지 확인하세요.

---

## A.4 Capabilities 및 권한(Permission) 빠른 참조

Tauri v2의 보안 모델은 **"기본 거부(Deny by default)"** 원칙을 따릅니다. 모든 창(window)과 웹뷰(webview)가 어떤 IPC 커맨드나 플러그인 API를 호출할 수 있는지는 `src-tauri/capabilities/*.json`에 명시해야 합니다.

### 기본 Capability 파일 예시

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-capability",
  "description": "메인 창 최소 권한 설정",
  "windows": ["main"],
  "platforms": ["macOS", "windows", "linux"],
  "permissions": [
    "core:default",
    "dialog:allow-open",
    "fs:allow-read-text-file",
    {
      "identifier": "fs:scope",
      "allow": [{ "path": "$APPDATA/**" }]
    }
  ]
}
```

### 자주 쓰는 권한 식별자 패턴

| 패턴 | 의미 | 예시 |
|---|---|---|
| `<plugin>:default` | 플러그인의 기본 안전 권한 묶음 | `updater:default`, `process:default` |
| `<plugin>:allow-<cmd>` | 특정 커맨드 하나만 명시적 허용 | `dialog:allow-open`, `fs:allow-write-text-file` |
| `<plugin>:deny-<cmd>` | 허용된 묶음에서 특정 커맨드만 차단 | `fs:deny-remove` |
| `core:window:allow-*` | 창 제어(최소화, 닫기, 드래그 등) | `core:window:allow-start-dragging` |

> **참고**: `fs` 플러그인을 사용할 때는 항상 `fs:scope`로 접근 가능한 경로(`$APPDATA`, `$DOCUMENT`, `$RESOURCE` 등)를 좁게 제한하세요. 임의 경로(`**`)를 열어 주면 XSS 발생 시 시스템 전체 파일이 노출될 수 있습니다.

---

## A.5 자주 쓰는 설정 환경 변수 요약

| 환경 변수 | 용도 |
|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | Updater 아티팩트 서명용 개인 키 문자열 또는 파일 경로 |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Updater 개인 키 비밀번호 |
| `APPLE_SIGNING_IDENTITY` | macOS `Developer ID Application` 인증서 이름 |
| `APPLE_CERTIFICATE` / `APPLE_CERTIFICATE_PASSWORD` | CI용 Base64 `.p12` 인증서 및 비밀번호 |
| `APPLE_API_ISSUER` / `APPLE_API_KEY_ID` / `APPLE_API_KEY` | Apple 공증(Notarization)용 App Store Connect API 키 |
| `NO_STRIP=true` | 일부 Linux 환경에서 AppImage 빌드 시 `strip` 충돌 우회 |
| `RUST_LOG` | 개발/디버깅 시 Rust 로그 레벨 제어(예: `RUST_LOG=info,my_app=debug`) |

---

## A.6 자주 겪는 문제 빠른 해결표

| 증상 | 주요 원인 | 해결 방법 |
|---|---|---|
| `Command <name> not allowed by ACL` | Capability에 권한 누락 | `src-tauri/capabilities/default.json`에 필요한 권한 추가 |
| `invoke()` 호출 시 인자 불일치 오류 | Rust 스네이크 케이스 vs TS 카멜 케이스 | Tauri는 기본적으로 TS에서 `camelCase`로 전달하므로 키 이름 확인 |
| 배포 빌드에서만 빈 화면(화이트 스크린) | `frontendDist` 경로 불일치 또는 절대 경로 에셋 | Vite `base: "./"` 또는 `tauri.conf.json`의 `frontendDist` 경로 확인 |
| `tauri dev` 컴파일이 느림 | 최초 빌드 또는 대형 의존성 | `sccache` 도입, 불필요한 Cargo feature 비활성화 |
| macOS Gatekeeper 경고/차단 | `Developer ID` 미서명 또는 공증 누락 | 16장의 Hardened Runtime + `notarytool` 공증 절차 수행 |
| Windows WebView2 누락 오류 | 구형 Windows 10 환경 | `bundle.windows.webviewInstallMode` 설정 점검 |
| Linux `AppImage` 빌드 중 `strip` 에러 | 시스템 `strip`과 `linuxdeploy` 충돌 | `NO_STRIP=true npx tauri build --bundles appimage` 실행 |
| Updater 업데이트 확인 실패 | 공개 키 불일치 또는 `latest.json` 접근 불가 | `pubkey` 문자열, HTTPS 응답, `.sig` 서명 파일 여부 확인 |

---

## A.7 참고 자료 및 공식 문서

- **Tauri v2 공식 문서**: <https://v2.tauri.app/>
- **Tauri v2 공식 플러그인 저장소**: <https://github.com/tauri-apps/plugins-workspace>
- **Tauri GitHub Action (`tauri-action`)**: <https://github.com/tauri-apps/tauri-action>
- **Tauri 보안 및 Capabilities 가이드**: <https://v2.tauri.app/security/>
- **The Rust Programming Language (공식 러스트 북)**: <https://doc.rust-lang.org/book/>
- **Serde 직렬화 공식 문서**: <https://serde.rs/>
- **Tokio 비동기 런타임 문서**: <https://tokio.rs/>
- **Microsoft Edge WebView2 문서**: <https://learn.microsoft.com/en-us/microsoft-edge/webview2/>
- **Apple Code Signing & Notarization 문서**: <https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution>

---

## 요약

- Tauri CLI(`tauri dev`, `tauri build`, `tauri add`, `tauri icon`, `tauri signer`)는 프로젝트 생성부터 서명까지 전체 개발 주기를 일관되게 지원합니다.
- Tauri v2는 OS 기본 WebView와 Rust 백엔드를 사용해 작은 번들 크기, 낮은 메모리 사용량, 강력한 보안 모델을 제공하는 반면, Electron은 번들된 Chromium과 성숙한 Node.js 생태계가 강점입니다.
- 파일 시스템, 다이얼로그, 저장소, 알림, 업데이터 등 핵심 기능은 `tauri-plugin-*` 공식 플러그인으로 모듈화되어 있으며 Capabilities로 권한을 세밀하게 제어합니다.
- 빠르게 변화하는 보안·패키징·플러그인 세부 옵션은 공식 문서와 함께 확인하는 습관이 중요합니다.

---

## 연습문제

1. 자신의 개발 환경에서 `npx tauri info`를 실행하고, OS·Rust·Node·WebView 버전 정보를 확인해 정리해 보세요.
2. 현재 구상 중인 데스크톱 앱 아이디어를 하나 선정하고, A.3 표에서 필요한 공식 플러그인 3~5개를 골라 각각의 역할과 부여해야 할 최소 권한을 설계해 보세요.
3. A.2의 Electron vs Tauri v2 비교표를 바탕으로, 본인의 팀이나 프로젝트에 Tauri v2가 적합한 이유(또는 Electron이 더 적합한 이유)를 3가지 근거로 정리해 보세요.
4. `npx tauri dev`와 `npx tauri build --debug`의 차이점을 설명하고, 배포 환경에서만 재현되는 버그를 추적할 때 어떤 명령을 먼저 선택할지 작성하세요.
5. `tauri-plugin-shell`과 `tauri-plugin-opener`의 용도 차이를 공식 문서에서 찾아보고, 외부 웹 브라우저로 링크를 여는 단순 기능에는 어떤 플러그인을 쓰는 것이 보안상 유리한지 설명하세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 로컬 마크다운 노트 데스크톱 앱](ch18-실전프로젝트마크다운노트앱.md) | [목차](00-목차.md)
