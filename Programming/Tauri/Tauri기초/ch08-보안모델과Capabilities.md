# 8장. Tauri v2 보안 모델과 Capabilities 권한

📖 [◀ 이전: 7장. 양방향 이벤트(emit/listen)와 Channel 스트리밍](ch07-이벤트와Channel.md) | [목차](00-목차.md) | [다음: 9장. 창 관리, 다중 창과 커스텀 타이틀바 ▶](ch09-창관리와다중창.md)

---

Tauri는 HTML/CSS/JavaScript 웹뷰를 OS 네이티브 기능(파일 시스템, 셸, 클립보드, 알림)과 연결하는 프레임워크입니다. 따라서 프론트엔드에 작은 XSS(교차 사이트 스크립팅) 취약점이나 오염된 외부 스크립트가 하나만 섞여 들어와도, 아무런 방어 장치가 없다면 사용자의 파일을 통째로 지우거나 임의의 명령을 실행하는 심각한 보안 사고로 이어질 수 있습니다.

Tauri v2는 이 문제를 해결하기 위해 v1의 단순 `allowlist`를 완전히 폐기하고, 훨씬 세밀하고 명시적인 **ACL(Access Control List)과 Capabilities 기반 보안 모델**을 도입했습니다. 기본 철학은 단 하나입니다. **"명시적으로 허용하지 않은 것은 모두 거부한다(Deny by Default)."**

이 장에서는 Tauri v2의 Capabilities, Permissions, Scopes가 어떻게 맞물려 동작하는지 이해하고, `src-tauri/capabilities/*.json` 작성법, 창(Window)별 최소 권한 분리, 원격 URL 제한, 커스텀 커맨드 권한 정의, 그리고 CSP(Content Security Policy) 설정까지 실전 기준으로 정리합니다.

---

## 1. Tauri v2 Capabilities 보안 모델의 큰 그림

Tauri v2에서 모든 프론트엔드 IPC 호출은 실행되기 전에 반드시 **권한 검사(Capability Check)**를 통과해야 합니다. 아래 다이어그램은 `main` 창이 `fs:write-text` 같은 권한이 필요한 명령을 호출할 때의 흐름을 보여 줍니다.

![Tauri v2 Capabilities 보안 모델](images/ch08-capabilities-security.svg)

이 모델의 핵심 개념은 세 가지입니다.

1. **Permission (권한)**: 특정 커맨드를 허용(`allow`)하거나 거부(`deny`)하는 최소 단위 규칙입니다. 예: `core:window:allow-close`, `fs:allow-read-text-file`.
2. **Scope (범위)**: 권한이 적용되는 **리소스 범위**를 제한합니다. 예: 파일 읽기를 허용하되 `$APPDATA/**` 디렉터리 내부로만 한정합니다.
3. **Capability (역량 파일)**: **어떤 창(또는 웹뷰)**이 **어떤 플랫폼**에서 **어떤 Permission과 Scope 세트**를 가질지 묶어 선언하는 JSON/TOML 파일입니다. 위치는 `src-tauri/capabilities/` 아래입니다.

| 개념 | 질문 | 예시 |
| --- | --- | --- |
| Window / Webview | 누가 호출하는가? | `"main"`, `"settings"`, `"preview-*"` |
| Platform | 어느 OS에서 허용하는가? | `"linux"`, `"macOS"`, `"windows"` |
| Permission | 어떤 명령을 호출하는가? | `"core:default"`, `"fs:allow-write-text-file"` |
| Scope | 어디까지 접근할 수 있는가? | `{ "path": "$DOCUMENT/MyNotes/**" }` |

---

## 2. `capabilities/default.json` 해부하기

새 Tauri v2 프로젝트를 생성하면 `src-tauri/capabilities/default.json` 파일이 자동으로 만들어집니다.

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "default",
  "description": "메인 창의 기본 권한",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "opener:default"
  ]
}
```

각 필드의 의미는 다음과 같습니다.

- **`$schema`**: 빌드 시 자동 생성되는 JSON 스키마입니다. VS Code에서 오타 검출과 자동 완성을 제공합니다.
- **`identifier`**: 앱 안에서 고유한 Capability 식별자입니다.
- **`description`**: 이 파일이 부여하는 권한의 목적을 적습니다. 보안 감사 시 매우 유용합니다.
- **`windows`**: 권한을 적용할 창 라벨 배열입니다. 글로브 패턴(`"editor-*"`)도 지원합니다.
- **`webviews`**: 창이 아닌 개별 웹뷰 단위로 지정할 때 사용합니다.
- **`platforms`**: 선택 사항입니다. 생략하면 모든 플랫폼에 적용되며, 특정 OS에만 허용하려면 `["macOS", "windows"]`처럼 명시합니다.
- **`permissions`**: 허용할 권한 문자열 또는 Scope가 포함된 객체 배열입니다.

> **참고**: `src-tauri/capabilities/` 디렉터리 안의 JSON/TOML 파일은 기본적으로 모두 자동 로드됩니다. 특정 환경에서만 일부 Capability만 활성화하려면 `tauri.conf.json`의 `app.security.capabilities` 배열에 원하는 `identifier` 목록을 명시하세요.

### `core:default`에 포함된 주요 권한

`core:default`는 다음과 같은 핵심 권한 세트를 묶어 둔 별칭(permission set)입니다.

- `core:app:default` (앱 이름, 버전 조회 등)
- `core:event:default` (`emit`, `listen`, `unlisten`)
- `core:window:default` (창 상태 조회 등 읽기 위주 기본 기능)
- `core:webview:default`
- `core:path:default`
- `core:resources:default`
- `core:menu:default` / `core:tray:default`
- `core:image:default`

창을 닫거나(`close`), 최소화하거나(`minimize`), 크기를 바꾸는(`setSize`) 등의 **변경(write) 작업**은 `core:window:default`에 들어 있지 않으므로 `core:window:allow-close`처럼 개별 권한을 명시적으로 추가해야 합니다.

---

## 3. Scope로 파일 시스템·URL 접근 범위 제한하기

권한을 `allow`하는 것만으로는 충분하지 않을 때가 많습니다. 예를 들어 메모 앱에 `fs:allow-read-text-file`만 주면 프론트엔드가 이론상 사용자의 SSH 키(`~/.ssh/id_rsa`)까지 읽으려 시도할 수 있습니다. 이를 막는 장치가 **Scope**입니다.

### 3.1 파일 시스템 Scope 작성하기

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "notes-fs",
  "description": "노트 폴더 내부 파일만 읽고 쓸 수 있는 권한",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "fs:allow-read-text-file",
    "fs:allow-write-text-file",
    {
      "identifier": "fs:scope",
      "allow": [
        { "path": "$DOCUMENT/MyNotes/**" },
        { "path": "$APPDATA/cache/**" }
      ],
      "deny": [
        { "path": "$DOCUMENT/MyNotes/secrets/**" }
      ]
    }
  ]
}
```

### 3.2 `allow`와 `deny`의 우선순위

Tauri의 Scope와 권한 평가에서 **`deny`는 항상 `allow`보다 우선합니다.**

- `$DOCUMENT/MyNotes/hello.md` → 허용
- `$DOCUMENT/MyNotes/secrets/api.key` → **거부** (`deny`가 우선)
- `$HOME/.ssh/id_rsa` → **거부** (어떤 `allow`에도 매치되지 않음)

또한 Tauri v2는 기본적으로 `fs` 경로에서 상위 디렉터리 탐색(`../`)을 정규화해 Scope 이탈을 방지합니다. `$DOCUMENT`, `$APPDATA`, `$APPCONFIG`, `$TEMP` 같은 경로 변수를 사용하면 Windows, macOS, Linux 어디서나 일관된 보안 경계를 유지할 수 있습니다.

### 3.3 `tauri-plugin-fs`를 쓸 때 흔히 만나는 권한 오류

플러그인을 설치하고 프론트엔드에서 API를 호출했는데 다음과 같은 에러가 발생한다면 거의 100% Capabilities 설정 누락입니다.

```text
fs.read_text_file not allowed. Permissions associated with this command: fs:allow-read-text-file
```

에러 메시지가 **정확히 어떤 권한 문자열을 추가해야 하는지** 친절하게 알려 줍니다. 이때 `fs:default`나 광범위한 `$HOME/**`를 무작정 열기보다는, 실제로 필요한 명령과 최소 디렉터리만 추가하는 습관을 들이세요.

---

## 4. 다중 창(Multi-Window)별 최소 권한 분리 전략

앱에 창이 여러 개 있다면 모든 창에 똑같은 권한을 주는 대신 **역할별로 Capability 파일을 분리**합니다.

- **`main` 창**: 로컬 UI, 파일 읽기/쓰기, 창 제어 권한 부여
- **`preview` 창**: 외부 마크다운/HTML을 렌더링할 수도 있으므로 **읽기 전용 최소 권한**만 부여
- **`settings` 창**: 스토어(설정) 읽기와 저장 권한만 부여

```json
// src-tauri/capabilities/preview.json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "preview-readonly",
  "description": "미리보기 창은 최소한의 이벤트 수신 권한만 가집니다.",
  "windows": ["preview"],
  "permissions": [
    "core:event:allow-listen"
  ]
}
```

이렇게 분리하면 혹시 `preview` 창에 악성 스크립트가 주입되더라도 파일 시스템이나 설정 저장소, 창 종료 API에 전혀 접근할 수 없습니다.

### 원격 URL(Remote)과 `remote.urls`

Tauri v2는 기본적으로 앱에 번들된 로컬 자산(`tauri://localhost` 등)에만 IPC 권한을 부여합니다. 만약 특정 창이 외부 웹페이지(`https://docs.example.com`)를 직접 로드하고 그 페이지에서 Tauri IPC를 써야 한다면 `remote.urls`를 명시해야 합니다.

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "remote-docs",
  "windows": ["docs"],
  "remote": {
    "urls": ["https://docs.example.com/*"]
  },
  "permissions": [
    "core:event:allow-emit"
  ]
}
```

> **주의**: `https://*`처럼 지나치게 넓은 패턴으로 `remote.urls`를 열면 어떤 웹사이트든 앱의 네이티브 권한을 호출할 수 있습니다. 꼭 필요한 도메인만 지정하고, 가능하면 신뢰할 수 없는 외부 페이지는 별도 창 + 최소 권한 또는 기본 브라우저(`opener` 플러그인)로 여세요.

---

## 5. 커스텀 앱 커맨드에 대한 권한 설정

지금까지 `#[tauri::command]`로 만든 **앱 자체 커맨드**는 기본적으로 별도 Capability 선언 없이도 호출할 수 있었습니다. 하지만 규모가 큰 앱이나 플러그인, 다중 창 앱에서는 앱 커맨드 역시 **창별로 허용/거부**할 수 있습니다.

### 5.1 `build.rs`에서 앱 매니페스트 선언하기

`src-tauri/build.rs`에서 `tauri_build::AppManifest`를 사용해 커맨드를 등록하면 빌드 시점에 권한 파일이 자동 생성됩니다.

```rust
// src-tauri/build.rs
fn main() {
    tauri_build::try_build(
        tauri_build::Attributes::new().app_manifest(
            tauri_build::AppManifest::new().commands(&[
                "read_note",
                "write_note",
                "delete_note",
            ]),
        ),
    )
    .expect("Tauri 빌드 설정에 실패했습니다.");
}
```

이제 `src-tauri/capabilities/default.json`에서는 `allow-read-note`, `allow-write-note`, `deny-delete-note` 같은 이름으로 창별 제어할 수 있습니다.

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "editor-commands",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "allow-read-note",
    "allow-write-note",
    "deny-delete-note"
  ]
}
```

> **참고**: `AppManifest::commands`에 등록된 커맨드는 `allow-*`와 `deny-*` 권한이 생성됩니다. 밑줄(`_`)은 하이픈(`-`)으로 바뀝니다(예: `read_note` → `allow-read-note`).

---

## 6. CSP(Content Security Policy)로 웹뷰 단 방어 강화하기

Capabilities가 **"Rust 백엔드 문앞의 경비원"**이라면, **CSP(Content Security Policy)**는 **"웹뷰 내부에서 악성 스크립트 실행과 외부 요청을 차단하는 방패"**입니다. 두 가지를 함께 써야 심층 방어(Defense in Depth)가 완성됩니다.

`src-tauri/tauri.conf.json`의 `app.security.csp`에 정책을 설정합니다.

```json
{
  "app": {
    "security": {
      "csp": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' asset: https://asset.localhost data:; connect-src 'self' ipc: http://ipc.localhost"
    }
  }
}
```

주요 지시어는 다음과 같습니다.

| 지시어 | 의미 | 권장 설정 |
| --- | --- | --- |
| `default-src` | 명시되지 않은 모든 리소스의 기본 출처 | `'self'` |
| `script-src` | JavaScript 실행 허용 출처 | `'self'` (`'unsafe-eval'` 지양) |
| `style-src` | CSS 허용 출처 | `'self'` (필요 시 `'unsafe-inline'`) |
| `img-src` | 이미지 로딩 출처 | `'self' asset: https://asset.localhost data:` |
| `connect-src` | `fetch`/WebSocket/IPC 허용 출처 | `'self' ipc: http://ipc.localhost` + 필요한 API 도메인 |

> **주의**: 개발 중 에러가 난다고 `csp: null`로 비워 둔 채 배포하지 마세요. `null`로 두면 XSS 방어막이 완전히 사라집니다. 필요한 도메인이나 스킴(`asset:`, `data:`)만 최소한으로 추가하세요.

---

## 7. 권한 오류 디버깅과 플랫폼별 분리 팁

실무에서 권한 설정을 처음 구성할 때 가장 시간을 많이 아끼는 방법은 두 가지입니다.

### 7.1 `gen/schemas/`로 자동 완성·검증하기

`pnpm tauri dev` 또는 `cargo build`를 한 번 실행하면 `src-tauri/gen/schemas/` 아래에 플랫폼별 JSON 스키마(`desktop-schema.json`, `capabilities.json`, `acl-manifests.json`)가 생성됩니다. VS Code나 IntelliJ에서 `$schema` 경로를 연결해 두면 존재하지 않는 권한 이름이나 오타를 즉시 빨간 밑줄로 확인할 수 있습니다.

### 7.2 플랫폼별 Capability 파일 분리

OS마다 요구하는 권한이 다를 때는 `platforms` 필드로 분리합니다.

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "desktop-only-window-controls",
  "description": "데스크톱 전용 창 제어 권한",
  "windows": ["main"],
  "platforms": ["linux", "macOS", "windows"],
  "permissions": [
    "core:window:allow-minimize",
    "core:window:allow-toggle-maximize",
    "core:window:allow-close"
  ]
}
```

### 7.3 권한 오류 빠른 진단 순서

1. 콘솔의 에러 메시지에서 **누락된 정확한 권한 이름**(예: `fs:allow-read-text-file`)을 확인합니다.
2. 호출한 창의 라벨이 해당 Capability 파일의 `windows` 배열에 포함되어 있는지 확인합니다.
3. `fs` 계열이라면 `allow` 경로 변수(`$DOCUMENT`, `$APPDATA` 등)와 실제 대상 경로가 일치하고 `deny` 규칙에 걸리지 않았는지 확인합니다.
4. `tauri.conf.json`의 `app.security.capabilities`를 수동 지정했다면 새 Capability의 `identifier`가 목록에 빠져 있지 않은지 확인합니다.

---

## 8. 보안 점검 체크리스트

배포 전 아래 항목을 꼭 확인하세요.

1. `tauri.conf.json`에서 `app.security.csp`가 `null`이 아닌 엄격한 정책으로 설정되어 있는가?
2. `capabilities/*.json`에 쓰지 않는 플러그인 권한이나 와일드카드 Scope(`**`, `$HOME/**`)가 남아 있지 않은가?
3. `preview`처럼 외부 콘텐츠를 보여 주는 창이 `main` 창과 동일한 권한을 공유하고 있지는 않은가?
4. `shell` 플러그인처럼 임의 실행 위험이 있는 기능은 허용 인자(`args`)까지 엄격히 고정했는가?
5. 프론트엔드에서 사용자 입력을 `innerHTML`이나 `dangerouslySetInnerHTML`에 그대로 넣을 때 DOMPurify 같은 살균(sanitize) 라이브러리를 거치는가?

---

## 요약

- Tauri v2는 **Deny by Default(기본 거부)** 철학을 따르는 ACL/Capabilities 모델로 프론트엔드의 네이티브 접근을 통제합니다.
- **Permission**은 허용/거부할 명령을, **Scope**는 접근 가능한 리소스 범위를, **Capability**는 이를 적용할 창과 플랫폼을 묶어 선언합니다.
- 모든 `allow`보다 **`deny`가 항상 우선**하며, 파일 시스템 Scope에는 `$APPDATA`, `$DOCUMENT` 같은 경로 변수를 사용해 크로스플랫폼 보안을 유지합니다.
- 다중 창 앱은 창별 최소 권한으로 Capability 파일을 분리하고, 원격 URL은 `remote.urls`로 엄격히 제한하세요.
- `build.rs`의 `AppManifest`로 커스텀 커맨드에도 권한을 부여할 수 있으며, `tauri.conf.json`의 **CSP**와 함께 사용해 심층 방어를 구성합니다.

---

## 연습문제

1. `settings` 창에서만 `core:event:default`와 `core:window:allow-close`를 허용하는 `src-tauri/capabilities/settings.json` 파일을 작성하세요.
2. `$DOCUMENT/Projects/**` 폴더는 읽기와 쓰기를 모두 허용하되, 그 안의 `*.env` 파일은 거부(`deny`)하는 `fs:scope` 설정을 작성하세요.
3. 앱 실행 중 `window.close not allowed` 에러가 발생했을 때, 어떤 파일에 어떤 권한 문자열을 추가해야 하는지 설명하세요.
4. 왜 Tauri v2에서 `csp: null` 설정과 광범위한 `remote.urls`가 위험한지 XSS 공격 시나리오와 함께 설명하세요.
5. `src-tauri/build.rs`에 `export_notes` 커맨드를 `AppManifest`로 등록했을 때, Capability 파일에서 허용/거부할 때 쓰는 권한 이름 두 가지를 적어 보세요.

---

📖 [◀ 이전: 7장. 양방향 이벤트(emit/listen)와 Channel 스트리밍](ch07-이벤트와Channel.md) | [목차](00-목차.md) | [다음: 9장. 창 관리, 다중 창과 커스텀 타이틀바 ▶](ch09-창관리와다중창.md)
