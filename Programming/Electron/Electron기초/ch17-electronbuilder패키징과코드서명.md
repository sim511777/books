# 17장. electron-builder 패키징과 코드 서명

📖 [◀ 이전: 16장. 크래시 리포팅과 자동 업데이트](ch16-크래시리포팅과자동업데이트.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 마크다운 노트 앱 ▶](ch18-실전프로젝트마크다운노트앱.md)

---

개발 환경에서 `npm run dev`로 잘 돌아가던 Electron 앱을 실제 사용자에게 전달하려면 운영체제별 설치 파일(Windows `.exe`, macOS `.dmg`, Linux `.AppImage`/`.deb`)로 패키징해야 합니다. 게다가 서명되지 않은 앱을 배포하면 Windows SmartScreen이나 macOS Gatekeeper가 "알 수 없는 개발자" 경고를 띄우며 실행을 차단합니다.

이 장에서는 실무 표준 패키징 도구인 **`electron-builder`**를 이용해 ASAR 아카이브를 구성하고, Windows·macOS·Linux별 빌드 타깃, 코드 서명(Code Signing), macOS 공증(Notarization), 그리고 GitHub Actions 자동화 파이프라인까지 단계별로 익혀보겠습니다.

## 17.1 `electron-builder` 설치와 기본 구조

`electron-builder`는 `electron-vite`나 일반 Vite/TypeScript 프로젝트에서 컴파일된 결과물(`out/`, `dist/` 등)과 Electron 바이너리를 묶어 설치 파일로 만들어 줍니다.

### 설치와 `package.json` 스크립트

```bash
npm install -D electron-builder
```

`package.json`에 빌드 스크립트와 필수 메타데이터를 작성합니다.

```json
{
  "name": "my-electron-app",
  "version": "1.0.0",
  "description": "TypeScript 크로스플랫폼 데스크톱 앱",
  "author": "MyCompany <dev@example.com>",
  "main": "./out/main/index.js",
  "scripts": {
    "build": "electron-vite build",
    "dist:win": "npm run build && electron-builder --win",
    "dist:mac": "npm run build && electron-builder --mac",
    "dist:linux": "npm run build && electron-builder --linux",
    "dist:dir": "npm run build && electron-builder --dir"
  }
}
```

> **참고**: `electron-builder --dir` 명령은 설치 파일(`.exe`, `.dmg`)을 만들지 않고 압축이 풀린 실행 폴더(`dist/win-unpacked` 등)만 생성합니다. 패키지 내용물이나 리소스 누락 여부를 빠르게 점검할 때 매우 유용합니다.

### 아이콘 및 리소스 디렉터리 준비

`build/` 디렉터리에 플랫폼별 아이콘과 추가 리소스를 둡니다.

| 파일 경로 | 용도 | 권장 규격 |
| --- | --- | --- |
| `build/icon.ico` | Windows 앱·인스톨러 아이콘 | 16~256px 멀티 사이즈 ICO |
| `build/icon.icns` | macOS 앱·DMG 아이콘 | 1024×1024px 기반 ICNS |
| `build/icon.png` | Linux 아이콘 | 512×512px PNG |
| `build/entitlements.mac.plist` | macOS Hardened Runtime 권한 목록 | XML plist |
| `resources/` | 외부 바이너리·템플릿 등 정적 리소스 | `extraResources`로 복사 |

## 17.2 ASAR 패키징과 네이티브 모듈 처리

Electron은 기본적으로 앱의 소스 파일들을 **ASAR(Electron Archive)**라는 단일 읽기 전용 아카이브 파일(`app.asar`)로 묶어 배포합니다. 수많은 작은 `node_modules` 파일을 하나로 합치면 Windows 파일 시스템의 경로 길이 제한 문제를 피하고 앱 시작 속도를 개선할 수 있습니다.

### `asarUnpack`이 필요한 경우

`app.asar` 내부 파일은 Electron의 패치된 Node.js `fs` 모듈을 통해 일반 파일처럼 읽을 수 있지만, OS가 직접 로드해야 하는 **네이티브 애드온(`.node`)**, **실행 파일(`.exe`, 바이너리)**, 또는 외부 프로세스에 전달해야 하는 파일은 ASAR 밖에 풀려 있어야 합니다.

```yaml
# electron-builder.yml (발췌)
asar: true
asarUnpack:
  - '**/*.node'
  - '**/better-sqlite3/**'
  - 'resources/bin/**'
```

`asarUnpack`에 지정한 파일은 배포 시 `resources/app.asar.unpacked/` 디렉터리로 분리되어 복사됩니다. `electron-builder`는 `*.node` 파일 등 일부 패턴을 자동으로 언팩하지만, `better-sqlite3`나 외부 CLI 바이너리는 명시적으로 적어주는 것이 안전합니다.

### `extraResources`와 `process.resourcesPath`

ASAR 외부로 완전히 별도 복사하고 싶은 파일(예: 다국어 사전, 기본 SQLite 시드 DB, 라이선스 파일)은 `extraResources`로 지정합니다.

```yaml
# electron-builder.yml (발췌)
extraResources:
  - from: resources/seed.db
    to: seed.db
```

런타임에서는 패키징 여부에 따라 경로를 분기하는 유틸리티 함수를 만들어 사용합니다.

```typescript
// src/main/paths.ts
import { app } from 'electron';
import path from 'node:path';

export function getResourcePath(...segments: string[]): string {
  const basePath = app.isPackaged
    ? process.resourcesPath
    : path.join(app.getAppPath(), 'resources');
  return path.join(basePath, ...segments);
}
```

## 17.3 통합 `electron-builder.yml` 설정

프로젝트 루트에 `electron-builder.yml`을 작성하면 JSON보다 주석을 달기 편하고 가독성이 좋습니다.

```yaml
# electron-builder.yml
appId: com.example.myelectronapp
productName: MyElectronApp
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

# Windows 설정 (NSIS 인스톨러)
win:
  target:
    - target: nsis
      arch:
        - x64
        - arm64
  icon: build/icon.ico
  artifactName: '${productName}-Setup-${version}-${arch}.${ext}'

nsis:
  oneClick: false # 사용자에게 설치 경로 선택 허용
  allowToChangeInstallationDirectory: true
  createDesktopShortcut: true
  createStartMenuShortcut: true
  shortcutName: MyElectronApp
  deleteAppDataOnUninstall: false # 업데이트/재설치 시 사용자 데이터 보존

# macOS 설정 (DMG + ZIP)
mac:
  target:
    - target: dmg
      arch:
        - arm64
        - x64
    - target: zip # electron-updater가 macOS 자동 업데이트에 사용
      arch:
        - arm64
        - x64
  icon: build/icon.icns
  category: public.app-category.productivity
  hardenedRuntime: true
  gatekeeperAssess: false
  entitlements: build/entitlements.mac.plist
  entitlementsInherit: build/entitlements.mac.plist
  notarize: true # Apple 공증 자동 실행 (환경변수 필요)
  artifactName: '${productName}-${version}-${arch}.${ext}'

dmg:
  sign: false
  contents:
    - x: 130
      y: 220
    - x: 410
      y: 220
      type: link
      path: /Applications

# Linux 설정 (AppImage + deb)
linux:
  target:
    - AppImage
    - deb
  icon: build/icon.png
  category: Utility
  maintainer: MyCompany <dev@example.com>
  artifactName: '${productName}-${version}-${arch}.${ext}'

publish:
  provider: github
  owner: my-org
  repo: my-electron-app
```

> **참고**: macOS 자동 업데이트(`electron-updater`)를 사용하려면 `mac.target`에 `dmg`뿐 아니라 **`zip` 타깃을 반드시 포함**해야 합니다. DMG는 최초 설치용이고, 자동 업데이트는 ZIP 아카이브를 내려받아 교체합니다.

## 17.4 플랫폼별 코드 서명과 공증(Notarization)

코드 서명은 앱이 신뢰할 수 있는 개발자에 의해 빌드되었으며, 배포 이후 변조되지 않았음을 운영체제에 증명하는 절차입니다.

### Windows 코드 서명

Windows에서는 **OV(Organization Validation)** 또는 **EV(Extended Validation)** 코드 서명 인증서, 혹은 클라우드 기반 **Azure Trusted Signing**을 사용합니다. 최근 CA/B Forum 규정에 따라 코드 서명 개인 키는 일반 `.pfx` 파일이 아니라 하드웨어 보안 모듈(HSM)이나 클라우드 KMS에 저장하는 것이 표준입니다.

로컬 테스트나 레거시 `.pfx` 인증서를 사용하는 경우 환경변수로 전달합니다.

```powershell
# PowerShell 환경변수 예시 (절대 저장소에 커밋하지 마세요)
$env:CSC_LINK = "C:\secure\cert.pfx"
$env:CSC_KEY_PASSWORD = "your-cert-password"
npm run dist:win
```

| 인증서 유형 | 특징 | SmartScreen 평판 |
| --- | --- | --- |
| OV 인증서 | 조직 검증, 비교적 저렴 | 설치 수 누적에 따라 점진적으로 경고 해소 |
| EV 인증서 | 엄격한 신원 검증, HSM 필수 | 즉시 높은 신뢰도 확보 |
| Azure Trusted Signing | 구독형 클라우드 서명 | HSM 관리 부담 없이 CI/CD 연동 용이 |

### macOS 코드 서명과 공증(Notarization)

macOS는 **Apple Developer Program**(연간 구독) 계정에서 발급받은 **Developer ID Application** 인증서로 서명해야 하며, 배포 전 Apple 공증 서버의 악성코드 검사를 통과(Notarization)해야 합니다.

먼저 Hardened Runtime을 켠 상태에서 Electron(V8 JIT, 네이티브 모듈)이 정상 동작하도록 `build/entitlements.mac.plist`를 작성합니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>com.apple.security.cs.allow-jit</key>
  <true/>
  <key>com.apple.security.cs.allow-unsigned-executable-memory</key>
  <true/>
  <key>com.apple.security.cs.disable-library-validation</key>
  <true/>
  <key>com.apple.security.network.client</key>
  <true/>
</dict>
</plist>
```

> **참고**: `com.apple.security.cs.allow-jit`가 빠지면 Chromium의 V8 엔진이 JIT 컴파일을 하지 못해 앱이 실행 직후 크래시합니다. 네이티브 애드온이나 외부 라이브러리를 쓰지 않는다면 `disable-library-validation`은 제거해도 됩니다.

공증을 위해 App Store Connect API Key 방식을 권장합니다(2FA에 영향을 받지 않아 CI에 적합).

```bash
# macOS / CI 환경변수 예시
export CSC_LINK="base64-encoded-developer-id.p12"
export CSC_KEY_PASSWORD="your-p12-password"
export APPLE_API_KEY="/path/to/AuthKey_XXXXXXXXXX.p8"
export APPLE_API_KEY_ID="XXXXXXXXXX"
export APPLE_API_ISSUER="00000000-0000-0000-0000-000000000000"

npm run dist:mac
```

빌드 후에는 `spctl` 명령으로 서명과 공증이 정상적으로 스테이플(staple)되었는지 검증할 수 있습니다.

```bash
spctl --assess --type execute --verbose dist/mac-arm64/MyElectronApp.app
codesign --verify --deep --strict --verbose=2 dist/mac-arm64/MyElectronApp.app
```

### Linux 패키징

Linux에서는 별도의 중앙 집중식 코드 서명 Gatekeeper가 없으며, 주로 **AppImage**(단일 실행 파일, 자동 업데이트 지원)와 **deb**(Ubuntu/Debian 패키지 매니저 설치)를 함께 제공합니다. Linux 빌드는 Ubuntu 환경뿐 아니라 Docker 컨테이너에서도 손쉽게 수행할 수 있습니다.

## 17.5 GitHub Actions 크로스플랫폼 빌드 파이프라인

개발자 PC 한 대에서 세 OS의 네이티브 모듈과 코드 서명을 모두 처리하기는 어렵습니다. GitHub Actions 매트릭스를 이용하면 태그(`v*`)를 푸시할 때마다 세 OS에서 동시에 빌드하고 GitHub Releases에 업로드할 수 있습니다.

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write

jobs:
  build:
    strategy:
      fail-fast: false
      matrix:
        os: [macos-latest, windows-latest, ubuntu-latest]

    runs-on: ${{ matrix.os }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build Electron app
        run: npm run build

      - name: Package and publish (macOS)
        if: matrix.os == 'macos-latest'
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          CSC_LINK: ${{ secrets.MAC_CSC_LINK }}
          CSC_KEY_PASSWORD: ${{ secrets.MAC_CSC_KEY_PASSWORD }}
          APPLE_ID: ${{ secrets.APPLE_ID }}
          APPLE_APP_SPECIFIC_PASSWORD: ${{ secrets.APPLE_APP_SPECIFIC_PASSWORD }}
          APPLE_TEAM_ID: ${{ secrets.APPLE_TEAM_ID }}
        run: npx electron-builder --mac --publish always

      - name: Package and publish (Windows)
        if: matrix.os == 'windows-latest'
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: npx electron-builder --win --publish always

      - name: Package and publish (Linux)
        if: matrix.os == 'ubuntu-latest'
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: npx electron-builder --linux --publish always
```

> **참고**: 모든 인증서(`.p12`, `.pfx`), 비밀번호, Apple API 키는 **반드시 GitHub Secrets 같은 보안 저장소**에만 보관하세요. 소스 저장소에 커밋하는 순간 인증서 폐기(Revoke) 및 재발급이 필요해집니다.

## 요약

- `electron-builder`는 `out/` 빌드 결과물과 Electron 바이너리를 묶어 Windows NSIS, macOS DMG/ZIP, Linux AppImage/deb 설치 파일을 생성합니다.
- ASAR 아카이브를 기본 활성화하되, `.node` 네이티브 애드온과 외부 바이너리는 `asarUnpack` 또는 `extraResources`로 분리해 런타임 오류를 방지합니다.
- macOS 자동 업데이트(`electron-updater`)를 지원하려면 `mac.target`에 `dmg`와 함께 `zip`을 반드시 포함해야 합니다.
- Windows는 Authenticode(OV/EV/Azure Trusted Signing), macOS는 Developer ID 서명과 Hardened Runtime, entitlements, Apple 공증(Notarization)이 필수입니다.
- GitHub Actions 매트릭스를 구축하면 태그 푸시만으로 세 OS에서 동시 빌드·서명·릴리스를 자동화할 수 있습니다.

## 연습문제

1. `electron-builder --dir` 명령이 실제 릴리스 빌드 전에 어떤 문제를 미리 잡는 데 유용한지 2가지 이상 예를 들어 설명하세요.
2. `better-sqlite3`를 사용하는 앱을 ASAR로 패키징했을 때 발생할 수 있는 런타임 오류와 해결 방법을 설명하세요.
3. `electron-builder.yml`에서 `nsis.deleteAppDataOnUninstall`을 `false`로 두는 이유와, 완전 삭제 옵션을 제공하고 싶을 때의 고려사항을 서술하세요.
4. macOS `entitlements.mac.plist`에서 `com.apple.security.cs.allow-jit` 항목을 제거하고 빌드·실행하면 어떤 현상이 발생하며 그 이유는 무엇인가요?
5. 위 GitHub Actions 워크플로에서 `v1.2.0` 태그를 푸시했을 때 곧바로 일반 사용자에게 공개되지 않고 `draft` 릴리스로 먼저 업로드되도록 수정하는 방법을 설명하세요.

---

📖 [◀ 이전: 16장. 크래시 리포팅과 자동 업데이트](ch16-크래시리포팅과자동업데이트.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 마크다운 노트 앱 ▶](ch18-실전프로젝트마크다운노트앱.md)
