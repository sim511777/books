# 부록. Electron 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: 마크다운 노트 앱](ch18-실전프로젝트마크다운노트앱.md) | [목차](00-목차.md)

---

이 부록은 실무에서 Electron(v30+)과 TypeScript로 데스크톱 앱을 개발할 때 자주 찾아보는 핵심 모듈, IPC 통신 패턴, `electron-builder.yml` 설정 템플릿, 그리고 보안 필수 옵션 요약표를 한눈에 볼 수 있도록 정리한 빠른 참조서입니다.

## A.1 핵심 모듈 치트시트

### Main 프로세스 전용 모듈

| 모듈 | 주요 용도 | 대표 메서드 / 이벤트 |
| --- | --- | --- |
| `app` | 앱 생명주기, 경로 조회, 단일 인스턴스 | `whenReady()`, `quit()`, `getPath('userData')`, `requestSingleInstanceLock()`, `isPackaged` |
| `BrowserWindow` | 앱 창 생성 및 제어 | `loadURL()`, `loadFile()`, `show()`, `on('ready-to-show')`, `webContents` |
| `ipcMain` | Renderer → Main 요청 수신 | `handle()`, `removeHandler()`, `on()`, `once()` |
| `dialog` | 네이티브 파일/메시지 대화상자 | `showOpenDialog()`, `showSaveDialog()`, `showMessageBox()`, `showErrorBox()` |
| `Menu` | 앱 상단 메뉴·컨텍스트 메뉴 | `buildFromTemplate()`, `setApplicationMenu()`, `popup()` |
| `Tray` | 시스템 트레이(알림 영역) 아이콘 | `setToolTip()`, `setContextMenu()`, `on('click')` |
| `globalShortcut` | 전역 단축키 등록/해제 | `register()`, `unregisterAll()`, `isRegistered()` |
| `safeStorage` | OS 키체인 기반 암호화 | `isEncryptionAvailable()`, `encryptString()`, `decryptString()` |
| `protocol` | 커스텀 URL 스킴 핸들러 | `registerSchemesAsPrivileged()`, `handle()` |
| `crashReporter` | 네이티브 minidump 크래시 수집 | `start()`, `addExtraParameter()` |
| `utilityProcess` | 무거운 연산 분리 자식 프로세스 | `fork()` |

### Preload / 공용 모듈

| 모듈 | 실행 위치 | 주요 용도 |
| --- | --- | --- |
| `contextBridge` | Preload | 격리된 Renderer의 `window`에 안전한 API 객체 노출 (`exposeInMainWorld`) |
| `ipcRenderer` | Preload | Main 프로세스로 `invoke()`, `send()`, 구독 `on()` / `removeListener()` |
| `clipboard` | Main / Preload | 시스템 클립보드 텍스트·이미지 읽기/쓰기 |
| `shell` | Main (권장) | 외부 기본 브라우저 열기 (`openExternal`), 파일 탐색기 표시 (`showItemInFolder`) |
| `nativeTheme` | Main | OS 다크/라이트 테마 감지 및 강제 지정 (`themeSource`, `shouldUseDarkColors`) |

### `app.getPath(name)` 자주 쓰는 경로

| 키 | Windows 예시 | macOS 예시 | 용도 |
| --- | --- | --- | --- |
| `userData` | `%APPDATA%\<App>` | `~/Library/Application Support/<App>` | 설정 JSON, SQLite DB, 사용자 캐시 |
| `logs` | `%USERPROFILE%\AppData\Roaming\<App>\logs` | `~/Library/Logs/<App>` | 앱 로그 파일 |
| `crashDumps` | `%APPDATA%\<App>\Crashpad` | `~/Library/Application Support/<App>/Crashpad` | 네이티브 크래시 `.dmp` |
| `temp` | `%TEMP%` | `/var/folders/...` | 임시 파일 |
| `downloads` | `%USERPROFILE%\Downloads` | `~/Downloads` | 기본 다운로드 위치 |

## A.2 IPC 통신 패턴 치트시트

| 패턴 | Renderer / Preload | Main 프로세스 | 언제 쓰나요? |
| --- | --- | --- | --- |
| **양방향 요청/응답** (권장) | `ipcRenderer.invoke(ch, ...args)` | `ipcMain.handle(ch, async (e, ...args) => ...)` | 파일 열기/저장, DB 조회, 설정 읽기 |
| **단방향 알림** | `ipcRenderer.send(ch, payload)` | `ipcMain.on(ch, (e, payload) => ...)` | 창 제목 변경, 로그 전송 등 응답 불필요 시 |
| **Main → Renderer 푸시** | `ipcRenderer.on(ch, listener)` (+ 해제 반환) | `win.webContents.send(ch, payload)` | 메뉴 클릭, 업데이트 진행률, 백그라운드 이벤트 |

### 안전한 Preload 구독 해제 템플릿

```typescript
// src/preload/index.ts
import { contextBridge, ipcRenderer } from 'electron';

type Unsubscribe = () => void;

contextBridge.exposeInMainWorld('api', {
  getVersion: (): Promise<string> => ipcRenderer.invoke('app:get-version'),
  notifyTitle: (title: string): void => ipcRenderer.send('window:set-title', title),
  onProgress: (cb: (percent: number) => void): Unsubscribe => {
    const listener = (_e: Electron.IpcRendererEvent, percent: number) => cb(percent);
    ipcRenderer.on('task:progress', listener);
    return () => ipcRenderer.removeListener('task:progress', listener);
  },
});
```

> **참고**: `ipcRenderer.on` 래퍼를 `contextBridge`로 노출할 때는 `event` 객체를 절대 그대로 Renderer에 넘기지 말고, 필요한 데이터 인자만 콜백에 전달하세요.

## A.3 `electron-builder.yml` 설정 템플릿

새 프로젝트를 시작할 때 복사해 프로젝트명과 `appId`, 저장소 정보만 바꿔 바로 사용할 수 있는 템플릿입니다.

```yaml
appId: com.example.app
productName: MyApp
copyright: Copyright © 2026 MyCompany

directories:
  buildResources: build
  output: dist

files:
  - out/**/*
  - package.json
  - '!**/*.map'
  - '!**/*.ts'

asar: true
asarUnpack:
  - '**/*.node'

win:
  target:
    - target: nsis
      arch: [x64, arm64]
  icon: build/icon.ico
  artifactName: '${productName}-Setup-${version}-${arch}.${ext}'

nsis:
  oneClick: false
  allowToChangeInstallationDirectory: true
  createDesktopShortcut: true
  deleteAppDataOnUninstall: false

mac:
  target:
    - target: dmg
      arch: [arm64, x64]
    - target: zip
      arch: [arm64, x64]
  icon: build/icon.icns
  category: public.app-category.productivity
  hardenedRuntime: true
  gatekeeperAssess: false
  entitlements: build/entitlements.mac.plist
  entitlementsInherit: build/entitlements.mac.plist
  notarize: true
  artifactName: '${productName}-${version}-${arch}.${ext}'

linux:
  target: [AppImage, deb]
  icon: build/icon.png
  category: Utility
  artifactName: '${productName}-${version}-${arch}.${ext}'

publish:
  provider: github
  owner: my-org
  repo: my-app
  releaseType: draft
```

## A.4 보안 필수 옵션 요약표

Electron 앱을 배포하기 전에 아래 항목이 모두 지켜졌는지 반드시 점검하세요.

| 항목 | 필수 설정 / 규칙 | 위험(위반 시) |
| --- | --- | --- |
| `nodeIntegration` | `false` | XSS 발생 시 즉시 임의 OS 명령 실행(RCE) |
| `contextIsolation` | `true` | Preload/Electron 내부 객체 오염 및 권한 상승 |
| `sandbox` | `true` | Renderer 침해 시 OS 자원 직접 접근 위험 |
| `webSecurity` | `true` (기본값 유지) | 동일 출처 정책(SOP) 우회 및 로컬 파일 탈취 |
| `allowRunningInsecureContent` | `false` (기본값 유지) | HTTPS 페이지에 HTTP 스크립트 혼합 로드 |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self'` 등 엄격 제한 | 인라인 스크립트 및 외부 악성 스크립트 실행 |
| `setWindowOpenHandler` | `http://`/`https://`만 검증 후 `openExternal`, 반환은 `{ action: 'deny' }` | `file://` 등 임의 스킴 실행 및 새 창 악용 |
| `will-navigate` | 허용된 출처(origin) 이외 내비게이션 차단 | 외부 피싱 페이지로 앱 창 전환 |
| IPC 발신자 검증 | `event.sender === win.webContents` 및 인자 타입·경로 검증 | 의도치 않은 프레임/창의 권한 남용 |
| `contextBridge` API | `ipcRenderer` 원본 대신 최소한의 전용 메서드만 노출 | 임의 IPC 채널 호출 및 리스너 탈취 |
| `safeStorage` | 토큰/비밀번호는 평문 JSON 대신 암호화 저장 | 로컬 사용자 파일 유출 시 자격 증명 노출 |

## A.5 자주 쓰는 명령어

```bash
# 개발 서버 실행 (electron-vite)
npm run dev

# 프로덕션 번들 빌드
npm run build

# 설치 파일 없이 언팩 폴더만 생성 (리소스/ASAR 점검용)
npx electron-builder --dir

# 플랫폼별 패키징
npx electron-builder --win
npx electron-builder --mac
npx electron-builder --linux
```

## A.6 빠른 트러블슈팅 체크리스트

| 증상 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| `window.api is undefined` | `preload` 경로 오류 또는 `contextIsolation: false` | `path.join(__dirname, '../preload/index.js')` 확인 및 `contextIsolation: true` 설정 |
| 패키징 후 `.node` 모듈 로드 실패 | 네이티브 애드온이 `app.asar` 내부에 묶임 | `electron-builder.yml`의 `asarUnpack`에 `**/*.node` 또는 해당 패키지 추가 |
| macOS 자동 업데이트가 동작하지 않음 | `zip` 타깃 누락 또는 코드 서명/공증 미완료 | `mac.target`에 `dmg`와 함께 `zip`을 추가하고 Developer ID로 서명·공증 수행 |
| Windows에서 개발 중 화면이 하얗게 뜸 | DevTools 콘솔의 CSP 차단 또는 `ELECTRON_RENDERER_URL` 누락 | `index.html`의 CSP 정책과 `loadURL`/`loadFile` 분기 조건 확인 |
| 창 닫기 시 앱이 종료되지 않음 | 트레이/숨김 창이 남아 있거나 `window-all-closed` 분기 | `app.quit()` 호출 전 `win.destroy()` 또는 플랫폼별 종료 정책 점검 |

### 배포 직전 최종 점검

- `process.versions.electron` 기준 최신 보안 패치 버전인지 확인합니다.
- 개발 전용 코드(`process.crash()`, `forceDevUpdateConfig`, `ELECTRON_RENDERER_URL`)가 프로덕션에서 비활성화되는지 점검합니다.
- GitHub Secrets에 저장된 코드 서명 인증서, API 키, 토큰이 저장소에 커밋되지 않았는지 확인합니다.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 마크다운 노트 앱](ch18-실전프로젝트마크다운노트앱.md) | [목차](00-목차.md)
