# 7장. Electron 보안 체크리스트

📖 [◀ 이전: 6장. IPC 통신 패턴 완벽 가이드](ch06-IPC통신패턴완벽가이드.md) | [목차](00-목차.md) | [다음: 8장. TypeScript 프론트엔드와 상태 관리 ▶](ch08-TypeScript프론트엔드와상태관리.md)

---

Electron 앱은 일반 웹 앱과 달리 **사용자의 OS에 직접 접근할 수 있는 권한**을 가집니다. 웹 브라우저에서는 XSS 취약점이 쿠키 탈취 수준에 그치더라도, 보안이 허술한 Electron 앱에서는 임의 파일 삭제나 악성 프로그램 실행(RCE: Remote Code Execution)으로 직결될 수 있습니다.

5장과 6장에서 `contextIsolation`, `sandbox`, `contextBridge`, 안전한 IPC 패턴의 기틀을 세웠습니다. 이 장에서는 **배포 전 반드시 점검해야 할 Electron 보안 체크리스트**를 공식 보안 권장 사항(Electron Security Checklist)과 실전 TypeScript 코드 중심으로 완성합니다.

## 7.1 Electron 위협 모델 이해하기

보안 설정을 무조건 외우기보다, 어떤 경로로 공격이 들어오는지 머릿속에 그려두면 판단이 명확해집니다.

1. **신뢰할 수 없는 콘텐츠 렌더링**: 마크다운 미리보기, 사용자 입력 HTML, 외부 웹 페이지, 광고·서드파티 스크립트에 악성 JS가 삽입될 수 있습니다.
2. **예상치 못한 내비게이션 / 팝업**: 링크 클릭 한 번으로 앱 창이 외부 피싱 사이트로 이동하거나, 악성 프로토콜(`file://`, `ms-msdt://`, `javascript:` 등)을 실행하려 할 수 있습니다.
3. **IPC 경계 악용**: 공격자가 Renderer에서 IPC 채널을 비정상적인 인자나 허용되지 않은 프레임(`iframe`)으로 호출해 Main 프로세스를 속일 수 있습니다.
4. **과도한 권한 노출**: `nodeIntegration: true`, `webSecurity: false`, `eval()` 허용 등이 작은 버그를 치명적인 시스템 장악으로 키웁니다.

따라서 방어 전략은 **심층 방어(Defense in Depth)**입니다. 하나의 방어막이 뚫려도 다음 방어막이 피해를 막아내도록 여러 겹의 검증을 배치합니다.

## 7.2 콘텐츠 보안 정책(CSP) 설정

**CSP(Content Security Policy)**는 Renderer가 어떤 출처에서 스크립트·스타일·이미지·네트워크 요청을 로드할 수 있는지 브라우저 엔진 수준에서 제한하는 핵심 방어선입니다. 인라인 `<script>` 실행이나 `eval()`을 차단해 XSS 피해를 크게 줄여 줍니다.

### HTTP 응답 헤더로 CSP 주입하기 (권장)

`<meta http-equiv="Content-Security-Policy">` 태그를 `index.html`에 넣는 방법도 있지만, **`session.defaultSession.webRequest.onHeadersReceived`**를 사용하면 모든 로드된 문서에 일관되게 CSP를 강제할 수 있고 `frame-ancestors` 같은 추가 지시어도 지원됩니다.

```ts
// src/main/security.ts
import { app, session } from 'electron'

export function configureContentSecurityPolicy(): void {
  const isDev = !app.isPackaged

  // 개발 모드에서는 Vite HMR을 위해 localhost WebSocket/인라인 스크립트 일부 허용
  // 프로덕션 모드에서는 자기 자신('self')만 엄격하게 허용
  const csp = isDev
    ? [
        "default-src 'self'",
        "script-src 'self' 'unsafe-inline'",
        "style-src 'self' 'unsafe-inline'",
        "img-src 'self' data: blob: https:",
        "font-src 'self' data:",
        "connect-src 'self' ws://localhost:* http://localhost:*"
      ].join('; ')
    : [
        "default-src 'self'",
        "script-src 'self'",
        "style-src 'self' 'unsafe-inline'",
        "img-src 'self' data: blob:",
        "font-src 'self' data:",
        "connect-src 'self'",
        "object-src 'none'",
        "base-uri 'self'",
        "frame-ancestors 'none'"
      ].join('; ')

  session.defaultSession.webRequest.onHeadersReceived((details, callback) => {
    callback({
      responseHeaders: {
        ...details.responseHeaders,
        'Content-Security-Policy': [csp]
      }
    })
  })
}
```

> **주의**: Electron 공식 보안 문서는 프로덕션 빌드에서 `script-src`에 `'unsafe-inline'`과 `'unsafe-eval'`을 절대 넣지 말 것을 권고합니다. Vite로 빌드된 번들은 외부 JS 파일로 분리되므로 프로덕션에서는 `script-src 'self'`만으로 정상 동작합니다. 다만 개발 중 Vite의 React Fast Refresh는 인라인 스크립트와 WebSocket을 쓰므로 `!app.isPackaged` 조건으로 개발/프로덕션을 분리하는 것이 실무 표준입니다.

### `index.html`에 기본 `<meta>` 태그 병행하기

로컬 `file://` 프로토콜로 파일을 로드할 때 일부 환경에서 `onHeadersReceived`가 기대와 다르게 동작하는 경우를 대비해, `src/renderer/index.html`에도 엄격한 `<meta>` 태그를 함께 두면 이중 방어가 됩니다.

```html
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta
      http-equiv="Content-Security-Policy"
      content="default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:"
    />
    <title>My Electron App</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

## 7.3 내비게이션과 새 창 열기 제한하기

사용자가 앱 내부의 `<a href="https://example.com">` 링크를 클릭하거나 악성 스크립트가 `window.open()` / `location.href`를 호출하면, 앱 창 자체가 외부 웹 사이트로 이동해 버릴 수 있습니다. 더 위험하게는 신뢰하지 않는 외부 페이지가 앱의 Preload API를 악용할 여지가 생깁니다.

### `will-navigate`와 `setWindowOpenHandler` 차단

`app.on('web-contents-created', ...)`에 전역 리스너를 등록하면 메인 창뿐만 아니라 나중에 추가되는 보조 창까지 빠짐없이 보호할 수 있습니다.

```ts
// src/main/security.ts (계속)
import { app, shell } from 'electron'

const ALLOWED_EXTERNAL_PROTOCOLS = new Set(['https:', 'http:'])

export function isSafeExternalUrl(rawUrl: string): boolean {
  try {
    const parsed = new URL(rawUrl)
    return ALLOWED_EXTERNAL_PROTOCOLS.has(parsed.protocol)
  } catch {
    return false
  }
}

export function openSafeExternalUrl(rawUrl: string): Promise<void> {
  if (!isSafeExternalUrl(rawUrl)) {
    throw new Error(`허용되지 않은 외부 URL입니다: ${rawUrl}`)
  }
  return shell.openExternal(rawUrl)
}

export function configureNavigationGuards(allowedDevOrigin?: string): void {
  app.on('web-contents-created', (_event, contents) => {
    // 1. 새 창(window.open, target="_blank") 생성 차단
    contents.setWindowOpenHandler(({ url }) => {
      if (isSafeExternalUrl(url)) {
        void shell.openExternal(url)
      }
      return { action: 'deny' }
    })

    // 2. 현재 창 내 예기치 않은 페이지 이동 차단
    contents.on('will-navigate', (event, navigationUrl) => {
      const isAllowedDev =
        allowedDevOrigin !== undefined && navigationUrl.startsWith(allowedDevOrigin)
      const isLocalFile = navigationUrl.startsWith('file://')

      if (!isAllowedDev && !isLocalFile) {
        event.preventDefault()
        if (isSafeExternalUrl(navigationUrl)) {
          void shell.openExternal(navigationUrl)
        }
      }
    })

    // 3. <webview> 태그 생성 원천 차단 (사용하지 않는 경우)
    contents.on('will-attach-webview', (event) => {
      event.preventDefault()
    })
  })
}
```

### `shell.openExternal`을 절대 검증 없이 호출하지 마세요

`shell.openExternal(url)`은 전달된 URL을 **OS의 기본 핸들러**로 실행합니다. 따라서 공격자가 다음과 같은 URL을 전달하면 원격 코드 실행이나 의도치 않은 앱 실행이 일어날 수 있습니다.

- `file:///C:/Windows/System32/calc.exe` (로컬 실행 파일 직접 실행)
- `javascript:alert(1)` (스크립트 스킴)
- `smb://attacker.example/share` (SMB 인증 정보 유출 시도)
- 알 수 없는 커스텀 OS 프로토콜 핸들러

반드시 `new URL(rawUrl)`로 파싱한 뒤 **`https:`와 `http:`(필요 시 `mailto:`) 같은 안전한 프로토콜 화이트리스트**에 속할 때만 호출해야 합니다. `url.startsWith('http')` 같은 단순 문자열 검사는 `http-evil://...` 같은 우회 문자열을 통과시킬 수 있으므로 절대 사용하지 마세요.

> **참고**: 개발 환경에서 Vite 개발 서버를 사용할 때는 `allowedDevOrigin`으로 `process.env['ELECTRON_RENDERER_URL']`을 넘겨 HMR 리로드가 막히지 않게 하고, 프로덕션 빌드에서는 `undefined`로 두어 더욱 엄격하게 제한합니다.

## 7.4 `ipcMain` 발신자(`senderFrame`)와 인자 검증

Renderer를 완전히 신뢰해서는 안 된다는 것이 Electron 보안의 대원칙입니다. Preload를 거치지 않거나, 페이지 내 `iframe` 또는 악성 스크립트가 IPC를 호출할 가능성에 대비해 **Main 프로세스 입구에서 발신자와 인자를 모두 검증**해야 합니다.

### 발신자 프레임 검증 (`validateSender`)

`ipcMain.handle`이나 `ipcMain.on`의 `event` 객체에는 `event.senderFrame`이 들어 있습니다. 이 프레임이 우리가 만든 앱의 로컬 번들(또는 개발 서버)에서 온 것인지 확인합니다.

```ts
// src/main/security.ts (계속)
import type { IpcMainInvokeEvent, WebFrameMain } from 'electron'
import { pathToFileURL } from 'node:url'
import { join } from 'node:path'

function isAllowedFrameUrl(frameUrl: string): boolean {
  if (!frameUrl) return false

  try {
    const parsed = new URL(frameUrl)

    // 개발 환경: electron-vite 개발 서버 출처 허용
    const devServerUrl = process.env['ELECTRON_RENDERER_URL']
    if (devServerUrl) {
      const devOrigin = new URL(devServerUrl).origin
      return parsed.origin === devOrigin
    }

    // 프로덕션 환경: 앱 번들 내부 renderer 디렉터리에서 로드된 file:// 만 허용
    const rendererDirUrl = pathToFileURL(join(__dirname, '../renderer')).href
    return parsed.href.startsWith(rendererDirUrl)
  } catch {
    return false
  }
}

export function assertValidSender(frame: WebFrameMain | null): void {
  if (!frame || !isAllowedFrameUrl(frame.url)) {
    throw new Error('신뢰할 수 없는 프레임에서의 IPC 요청입니다.')
  }
}

// IPC 핸들러에 일괄 적용하기 위한 헬퍼 래퍼
export function createSafeHandler<TArgs extends unknown[], TResult>(
  handler: (event: IpcMainInvokeEvent, ...args: TArgs) => Promise<TResult> | TResult
) {
  return async (event: IpcMainInvokeEvent, ...args: TArgs): Promise<TResult> => {
    assertValidSender(event.senderFrame)
    return handler(event, ...args)
  }
}
```

> **참고**: `event.sender.getURL()` 대신 **`event.senderFrame.url`**을 검사해야 합니다. 페이지 안에 외부 `iframe`이 삽입되었을 때 `event.sender`는 최상위 창을 가리키지만, `event.senderFrame`은 실제로 IPC를 호출한 하위 프레임을 정확히 가리킵니다.

### 런타임 인자 검증

TypeScript 타입은 **컴파일 타임에만 존재**하고 런타임에는 모두 사라집니다. 따라서 IPC로 들어온 인자는 `unknown`으로 취급하고 런타임에 검증해야 합니다.

```ts
// src/main/ipc/settingsHandlers.ts
import { ipcMain } from 'electron'
import { createSafeHandler } from '../security'

type AllowedTheme = 'light' | 'dark' | 'system'
const ALLOWED_THEMES = new Set<string>(['light', 'dark', 'system'])

export function registerSettingsHandlers(): void {
  ipcMain.handle(
    'settings:set-theme',
    createSafeHandler(async (_event, rawTheme: unknown) => {
      if (typeof rawTheme !== 'string' || !ALLOWED_THEMES.has(rawTheme)) {
        throw new Error('유효하지 않은 테마 값입니다.')
      }
      const theme = rawTheme as AllowedTheme
      // 검증된 theme 값만 안전하게 저장/반영
      return { applied: theme }
    })
  )
}
```

인자 구조가 복잡한 경우 `zod` 같은 스키마 검증 라이브러리를 도입하면 코드가 더욱 간결하고 안전해집니다.

```ts
// zod 사용 예시 (선택 사항)
import { z } from 'zod'

const SaveNoteSchema = z.object({
  filePath: z.string().min(1).max(4096),
  content: z.string().max(10 * 1024 * 1024) // 최대 10MB 제한
})

// 핸들러 내부
const parsed = SaveNoteSchema.safeParse(rawPayload)
if (!parsed.success) {
  throw new Error('저장 요청 형식이 올바르지 않습니다.')
}
```

## 7.5 파일 경로 검증과 권한 요청 제어

### 경로 순회(Path Traversal) 방지

Renderer에서 파일 경로를 넘겨받아 읽거나 쓸 때는 `../../../etc/passwd` 같은 상위 디렉터리 탈출 공격을 막아야 합니다. `path.resolve()`로 정규화한 뒤 허용된 기준 디렉터리 아래에 있는지 확인합니다.

```ts
import { resolve, sep } from 'node:path'

export function resolveSafePath(baseDir: string, relativeOrTarget: string): string {
  const normalizedBase = resolve(baseDir)
  const target = resolve(normalizedBase, relativeOrTarget)

  if (target !== normalizedBase && !target.startsWith(normalizedBase + sep)) {
    throw new Error('허용된 디렉터리 밖의 경로에는 접근할 수 없습니다.')
  }
  return target
}
```

`target.startsWith(normalizedBase + sep)`처럼 끝에 구분자(`sep`)를 붙여야 `/app/data-secret` 같은 접두어 우회 경로를 차단할 수 있습니다.

### 권한 요청 핸들러 제한

웹 페이지는 카메라, 마이크, 위치 정보, 알림, 클립보드 읽기 등의 권한을 요청할 수 있습니다. 앱에 필요하지 않은 권한은 기본적으로 거부하세요.

```ts
// src/main/security.ts (계속)
import { session } from 'electron'

const ALLOWED_PERMISSIONS = new Set<string>(['notifications'])

export function configurePermissionHandler(): void {
  session.defaultSession.setPermissionRequestHandler((_webContents, permission, callback) => {
    callback(ALLOWED_PERMISSIONS.has(permission))
  })
}
```

## 7.6 Electron 보안 최종 체크리스트

배포 전에 아래 항목을 하나씩 점검해 보세요.

| 번호 | 점검 항목 | 안전한 상태 | 위험한 상태 |
| --- | --- | --- | --- |
| 1 | `contextIsolation` | `true` (기본값) | `false` |
| 2 | `nodeIntegration` | `false` (기본값) | `true` |
| 3 | `sandbox` | `true` (기본값) | `false` |
| 4 | `webSecurity` | `true` (기본값) | `false` |
| 5 | `allowRunningInsecureContent` | `false` (기본값) | `true` |
| 6 | CSP (`Content-Security-Policy`) | 프로덕션 `script-src 'self'` | 미설정 또는 `'unsafe-eval'` 허용 |
| 7 | `contextBridge` 노출 범위 | 도메인별 최소 메서드만 노출 | `ipcRenderer` 통째 노출 / 범용 `invoke` |
| 8 | 외부 URL (`shell.openExternal`) | `new URL()` + `http:`/`https:` 화이트리스트 | 검증 없이 문자열 그대로 전달 |
| 9 | 내비게이션 / 팝업 | `will-navigate`, `setWindowOpenHandler` 제한 | 기본값 방치 |
| 10 | IPC 핸들러 검증 | `event.senderFrame.url` + 런타임 인자 검증 | 인자와 발신자를 무조건 신뢰 |
| 11 | 파일 경로 | `resolve()` + 기준 디렉터리 접두어(`+ sep`) 확인 | 사용자 문자열로 직접 `readFile`/`writeFile` |
| 12 | Electron 버전 | 최신 보안 패치가 반영된 v30+ 유지 | 지원 종료(EOL)된 구버전 사용 |

> **참고**: 패키징 단계에서는 `@electron/fuses`를 이용해 `runAsNode: false`, `enableNodeOptionsEnvironmentVariable: false`, `enableNodeCliInspectArguments: false` 같은 바이너리 레벨 보안 옵션을 꺼두면 공격자가 앱 실행 파일에 환경 변수를 주입해 Node.js 모드로 악용하는 것까지 방지할 수 있습니다. 또한 `app.whenReady()` 초반에 `configureContentSecurityPolicy()`, `configureNavigationGuards()`, `configurePermissionHandler()`를 한 번에 호출해 두면 앱 전체에 보안 정책이 빠짐없이 적용됩니다.

## 요약

- Electron 보안은 **심층 방어**가 핵심이며, `contextIsolation`·`nodeIntegration`·`sandbox`·`webSecurity` 기본 보안 옵션을 절대 끄지 않습니다.
- 프로덕션 CSP에서 `script-src 'self'`를 강제해 인라인 스크립트와 `eval()` 실행을 차단합니다.
- `will-navigate`, `setWindowOpenHandler`, `will-attach-webview`를 전역(`web-contents-created`)으로 제어해 예상치 못한 페이지 이동과 팝업을 막습니다.
- `shell.openExternal()`은 반드시 `new URL()`로 파싱하고 `https:`/`http:` 같은 허용된 프로토콜만 통과시킵니다.
- 모든 `ipcMain` 핸들러는 `event.senderFrame.url`로 발신자를 확인하고, 런타임에 인자 타입과 범위를 검증합니다.
- 기준 디렉터리 기반 파일 접근 시 `resolve()`와 `baseDir + sep` 검사로 경로 순회 공격을 차단합니다.

## 연습문제

1. `url.startsWith('https')` 대신 `new URL(url)`로 파싱한 뒤 `parsed.protocol === 'https:'`를 검사해야 하는 이유를 우회 예시와 함께 설명해 보세요.
2. `event.sender.getURL()`보다 `event.senderFrame.url`을 검증해야 하는 이유를 `iframe` 시나리오로 설명해 보세요.
3. `src/main/security.ts`의 `configureContentSecurityPolicy()`에서 이미지가 특정 CDN(`https://cdn.example.com`)에서도 로드되어야 한다면 프로덕션 CSP의 어떤 지시어를 어떻게 수정해야 할까요?
4. `resolveSafePath(app.getPath('userData'), userInput)`가 `../secret.txt`와 `../../etc/passwd`를 모두 거부하는지 직접 테스트하는 짧은 TypeScript 코드를 작성해 보세요.
5. `createSafeHandler` 래퍼를 사용해 `app:open-docs` 핸들러를 작성하고, 허용된 도메인(`https://electronjs.org` 하위)만 `shell.openExternal()`로 열도록 제한해 보세요.

---

📖 [◀ 이전: 6장. IPC 통신 패턴 완벽 가이드](ch06-IPC통신패턴완벽가이드.md) | [목차](00-목차.md) | [다음: 8장. TypeScript 프론트엔드와 상태 관리 ▶](ch08-TypeScript프론트엔드와상태관리.md)
