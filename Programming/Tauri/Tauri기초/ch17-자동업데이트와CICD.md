# 17장. 자동 업데이트(Updater)와 CI/CD 배포

📖 [◀ 이전: 16장. 크로스플랫폼 패키징과 코드 서명](ch16-패키징과코드서명.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 로컬 마크다운 노트 데스크톱 앱 ▶](ch18-실전프로젝트마크다운노트앱.md)

---

데스크톱 앱은 웹 앱과 달리 새 버전을 서버에 올린다고 해서 사용자에게 즉시 반영되지 않습니다. 사용자가 매번 웹사이트에 방문해 새 설치 파일을 내려받고 다시 설치하도록 기대하는 것은 현실적이지 않습니다. Tauri v2는 이러한 문제를 해결하기 위해 보안 서명 검증이 내장된 **자동 업데이트 플러그인(`tauri-plugin-updater`)**을 공식 제공합니다.

여기에 **GitHub Actions** 기반의 CI/CD 파이프라인을 결합하면, 저장소에 버전 태그(`v1.1.0`)를 푸시하는 것만으로 macOS(Apple Silicon + Intel), Windows, Linux 빌드가 병렬로 수행되고, 코드 서명과 업데이트 서명까지 마친 뒤, GitHub Releases와 업데이트 매니페스트(`latest.json`)가 자동으로 배포되는 완전 자동화 체계를 완성할 수 있습니다.

---

## 17.1 Tauri Updater의 동작 원리와 보안 모델

Tauri 업데이터는 단순히 원격 URL에서 실행 파일을 내려받아 덮어쓰는 위험한 방식을 사용하지 않습니다. **비대칭 키(Ed25519/minisign) 서명 검증**을 강제합니다.

전체 흐름은 다음과 같습니다.

1. 개발자가 업데이트 전용 **개인 키(private key)**와 **공개 키(public key)** 쌍을 생성합니다.
2. 공개 키는 `tauri.conf.json`에 내장되어 모든 사용자 앱에 배포됩니다. 개인 키는 CI 시크릿 등 안전한 곳에만 보관합니다.
3. CI가 새 버전을 빌드할 때, 설치 파일과 업데이트 아티팩트를 개인 키로 서명하여 `.sig` 서명 파일을 만들고, 버전·플랫폼별 다운로드 URL·서명 문자열이 담긴 **`latest.json`** 파일을 생성합니다.
4. 사용자 앱이 시작되거나 사용자가 "업데이트 확인" 버튼을 누르면 `endpoints`에 등록된 `latest.json`을 가져와 현재 버전보다 높은 버전이 있는지 비교합니다.
5. 새 버전이 있으면 아티팩트를 내려받은 뒤, 앱에 내장된 **공개 키로 서명을 검증**합니다. 서명이 1비트라도 다르거나 누락되면 설치를 즉시 거부합니다.

> **주의**: Updater의 업데이트 서명 키는 16장의 OS 코드 서명 인증서(Authenticode, Developer ID)와는 **별개의 키**입니다. OS 코드 서명은 운영체제(Gatekeeper/SmartScreen)가 신뢰하기 위한 것이고, Updater 서명은 Tauri 앱 자체가 업데이트 변조(중간자 공격, 서버 침해)를 방어하기 위한 것입니다.

---

## 17.2 업데이터 키 생성과 플러그인 설치

### 1) 서명 키 쌍 생성

Tauri CLI로 업데이터용 키 쌍을 생성합니다.

```bash
# 홈 디렉터리 아래 ~/.tauri/ 경로에 개인 키와 공개 키 생성
npx tauri signer generate -w ~/.tauri/markdownnote.key
```

명령을 실행하면 비밀번호 입력 프롬프트가 나타납니다. 생성이 완료되면 두 파일이 만들어집니다.

- `~/.tauri/markdownnote.key`: 개인 키 (**절대로 Git 저장소에 커밋하지 마세요.**)
- `~/.tauri/markdownnote.key.pub`: 공개 키 (`tauri.conf.json`에 붙여 넣을 문자열)

### 2) 플러그인 의존성 추가

`tauri-plugin-updater`와 설치 후 앱을 재시작하기 위한 `tauri-plugin-process`를 함께 설치합니다.

```bash
# Tauri CLI로 Rust/npm 의존성 및 기본 권한 일괄 추가
npx tauri add updater
npx tauri add process
```

`src-tauri/src/lib.rs`에 플러그인을 등록합니다.

```rust
// src-tauri/src/lib.rs
#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_process::init())
        .setup(|app| {
            #[cfg(desktop)]
            app.handle()
                .plugin(tauri_plugin_updater::Builder::new().build())?;
            Ok(())
        })
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

### 3) `tauri.conf.json`과 Capabilities 설정

`createUpdaterArtifacts: true`를 설정해야 빌드 시 업데이트용 서명 아티팩트(`.sig` 포함)가 함께 생성됩니다.

```json
{
  "bundle": {
    "createUpdaterArtifacts": true
  },
  "plugins": {
    "updater": {
      "pubkey": "dW50cnVzdGVkIGNvbW1lbnQ6IG1pbmlzaWduIHB1YmxpYyBrZXk6IC4uLg==",
      "endpoints": [
        "https://github.com/your-org/markdown-note/releases/latest/download/latest.json"
      ],
      "windows": {
        "installMode": "passive"
      }
    }
  }
}
```

`windows.installMode`는 업데이트 중 설치 창을 어떻게 보여줄지 결정합니다.
- `passive` (기본값): 진행률 표시줄만 보여주고 사용자 클릭 없이 자동으로 설치합니다.
- `quiet`: UI 없이 백그라운드에서 조용히 설치합니다.
- `basicUi`: 기본 설치 마법사 창을 표시합니다.

`src-tauri/capabilities/default.json`에도 권한을 추가합니다.

```json
{
  "permissions": [
    "core:default",
    "updater:default",
    "process:default"
  ]
}
```

---

## 17.3 프런트엔드에서 업데이트 확인·다운로드·재시작 구현

TypeScript에서 `@tauri-apps/plugin-updater`의 `check()` 함수를 호출하면 서버의 `latest.json`을 조회하고 현재 버전과 비교해 줍니다. 다운로드 진행률(`Started`, `Progress`, `Finished`)을 실시간으로 UI에 표시하는 실전 유틸리티를 작성해 보겠습니다.

```typescript
// src/lib/updater.ts
import { check, type Update } from "@tauri-apps/plugin-updater";
import { relaunch } from "@tauri-apps/plugin-process";

export interface UpdateProgress {
  downloadedBytes: number;
  totalBytes: number | null;
  percent: number | null;
}

export async function checkForAppUpdate(): Promise<Update | null> {
  try {
    const update = await check();
    if (!update) {
      return null;
    }
    console.info(`새 버전 발견: ${update.version} (현재: ${update.currentVersion})`);
    return update;
  } catch (error) {
    console.error("업데이트 확인 실패:", error);
    return null;
  }
}

export async function downloadAndInstallUpdate(
  update: Update,
  onProgress?: (progress: UpdateProgress) => void
): Promise<void> {
  let downloadedBytes = 0;
  let totalBytes: number | null = null;

  await update.downloadAndInstall((event) => {
    switch (event.event) {
      case "Started":
        totalBytes = event.data.contentLength ?? null;
        onProgress?.({ downloadedBytes: 0, totalBytes, percent: totalBytes ? 0 : null });
        break;
      case "Progress":
        downloadedBytes += event.data.chunkLength;
        const percent = totalBytes
          ? Math.min(100, Math.round((downloadedBytes / totalBytes) * 100))
          : null;
        onProgress?.({ downloadedBytes, totalBytes, percent });
        break;
      case "Finished":
        onProgress?.({ downloadedBytes, totalBytes, percent: 100 });
        break;
    }
  });

  // 설치가 완료되면 앱을 자동으로 다시 실행
  await relaunch();
}
```

### 사용자 친화적인 업데이트 UX 설계 팁

- **앱 시작 시 비차단(non-blocking) 확인**: 네트워크 지연이나 오프라인 환경 때문에 앱 시작이 멈추면 안 됩니다. 메인 화면이 렌더링된 뒤 백그라운드에서 조용히 `checkForAppUpdate()`를 호출하세요.
- **수동 확인 메뉴 제공**: 설정 화면이나 트레이/애플리케이션 메뉴에 "업데이트 확인" 버튼을 두고, 이미 최신 버전일 때 명확한 피드백을 보여줍니다.
- **릴리스 노트 표시**: `update.body`에 포함된 변경 사항을 모달이나 배너로 먼저 보여주고, 사용자가 "지금 업데이트"를 눌렀을 때 다운로드하도록 하면 작업 중 데이터 유실을 막을 수 있습니다.

---

## 17.4 `latest.json` 매니페스트 구조

업데이터가 바라보는 `latest.json`은 다음과 같은 구조를 가집니다.

```json
{
  "version": "1.1.0",
  "notes": "검색 속도 개선 및 마크다운 내보내기 오류 수정",
  "pub_date": "2026-12-20T09:00:00Z",
  "platforms": {
    "darwin-aarch64": {
      "signature": "dW50cnVzdGVkIGNvbW1lbnQ6...",
      "url": "https://github.com/your-org/markdown-note/releases/download/v1.1.0/MarkdownNote_aarch64.app.tar.gz"
    },
    "darwin-x86_64": {
      "signature": "dW50cnVzdGVkIGNvbW1lbnQ6...",
      "url": "https://github.com/your-org/markdown-note/releases/download/v1.1.0/MarkdownNote_x64.app.tar.gz"
    },
    "windows-x86_64": {
      "signature": "dW50cnVzdGVkIGNvbW1lbnQ6...",
      "url": "https://github.com/your-org/markdown-note/releases/download/v1.1.0/MarkdownNote_1.1.0_x64-setup.exe"
    },
    "linux-x86_64": {
      "signature": "dW50cnVzdGVkIGNvbW1lbnQ6...",
      "url": "https://github.com/your-org/markdown-note/releases/download/v1.1.0/MarkdownNote_1.1.0_amd64.AppImage"
    }
  }
}
```

이 파일은 수동으로 작성할 필요 없이, 다음 절에서 살펴볼 공식 **`tauri-apps/tauri-action`** GitHub Action이 모든 플랫폼의 빌드와 서명을 마친 뒤 자동으로 생성해 GitHub Release에 업로드해 줍니다.

---

## 17.5 GitHub Actions를 활용한 크로스플랫폼 CI/CD 파이프라인

로컬 PC 한 대에서는 모든 운영체제의 네이티브 빌드를 수행할 수 없습니다. GitHub Actions의 **전략 매트릭스(matrix)**를 사용하면 클라우드 러너에서 4개의 타깃(macOS arm64, macOS x64, Windows x64, Linux x64)을 동시에 빌드하고 하나의 드래프트 릴리스로 모을 수 있습니다.

### 필요한 GitHub Repository Secrets

저장소의 **Settings → Secrets and variables → Actions**에 다음 시크릿을 등록합니다.

| 시크릿 이름 | 용도 |
|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | `~/.tauri/markdownnote.key` 파일 내용 전체 |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 업데이터 개인 키 비밀번호 |
| `APPLE_CERTIFICATE` | Base64 인코딩된 `.p12` 인증서 (macOS 서명) |
| `APPLE_CERTIFICATE_PASSWORD` | `.p12` 비밀번호 |
| `APPLE_SIGNING_IDENTITY` | `Developer ID Application: ...` |
| `APPLE_API_ISSUER` / `APPLE_API_KEY_ID` / `APPLE_API_KEY` | Apple 공증(Notarization) API 정보 |

### `.github/workflows/release.yml` 작성

```yaml
name: Release

on:
  push:
    tags:
      - "v*"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  publish-tauri:
    strategy:
      fail-fast: false
      matrix:
        include:
          - platform: macos-latest
            args: --target aarch64-apple-darwin
          - platform: macos-latest
            args: --target x86_64-apple-darwin
          - platform: ubuntu-22.04
            args: ""
          - platform: windows-latest
            args: ""

    runs-on: ${{ matrix.platform }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 9

      - name: Install Rust stable
        uses: dtolnay/rust-toolchain@stable
        with:
          targets: ${{ matrix.platform == 'macos-latest' && 'aarch64-apple-darwin,x86_64-apple-darwin' || '' }}

      - name: Rust cache
        uses: swatinem/rust-cache@v2
        with:
          workspaces: "./src-tauri -> target"

      - name: Install Linux system dependencies
        if: matrix.platform == 'ubuntu-22.04'
        run: |
          sudo apt-get update
          sudo apt-get install -y \
            libwebkit2gtk-4.1-dev \
            libappindicator3-dev \
            librsvg2-dev \
            patchelf

      - name: Install frontend dependencies
        run: pnpm install --frozen-lockfile

      - name: Build and publish Tauri app
        uses: tauri-apps/tauri-action@v0
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
          TAURI_SIGNING_PRIVATE_KEY_PASSWORD: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY_PASSWORD }}
          APPLE_CERTIFICATE: ${{ secrets.APPLE_CERTIFICATE }}
          APPLE_CERTIFICATE_PASSWORD: ${{ secrets.APPLE_CERTIFICATE_PASSWORD }}
          APPLE_SIGNING_IDENTITY: ${{ secrets.APPLE_SIGNING_IDENTITY }}
          APPLE_API_ISSUER: ${{ secrets.APPLE_API_ISSUER }}
          APPLE_API_KEY_ID: ${{ secrets.APPLE_API_KEY_ID }}
          APPLE_API_KEY: ${{ secrets.APPLE_API_KEY }}
        with:
          tagName: v__VERSION__
          releaseName: "MarkdownNote v__VERSION__"
          releaseBody: "변경 사항은 아래 아티팩트와 릴리스 노트를 확인하세요."
          releaseDraft: true
          prerelease: false
          args: ${{ matrix.args }}
```

### 버전 관리와 릴리스 절차

Tauri 앱의 버전은 `package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml` 세 곳에 기록되어 있습니다. 한 곳만 바꾸고 나머지를 잊으면 빌드와 릴리스 태그가 어긋날 수 있습니다. 실무에서는 릴리스 스크립트나 수동 체크리스트로 세 파일의 버전을 일치시킨 뒤 태그를 푸시합니다.

```bash
# 버전 변경 커밋 후 태그 생성 및 푸시
git commit -am "chore: release v1.1.0"
git tag v1.1.0
git push origin main --tags
```

GitHub Actions가 모든 매트릭스 잡을 완료하면 GitHub Releases에 Draft 릴리스가 생성됩니다. 내용을 검토하고 **Publish release**를 누르는 순간, `releases/latest/download/latest.json`이 갱신되고 기존 사용자 앱들은 다음 업데이트 확인 시점에 새 버전을 자동으로 내려받습니다.

> **팁**: `releaseDraft: true`를 기본으로 두면 4개 플랫폼 중 하나라도 서명이나 테스트에 실패했을 때 깨진 버전이 사용자에게 배포되는 사고를 방지할 수 있습니다.

---

## 17.6 로컬에서 업데이터 테스트하기

릴리스 때마다 GitHub에 태그를 푸시하며 테스트할 수는 없습니다. 로컬에서는 다음 절차로 업데이터 동작을 빠르게 검증할 수 있습니다.

1. 현재 앱을 `1.0.0` 버전으로 빌드(`TAURI_SIGNING_PRIVATE_KEY` 환경 변수 포함)합니다.
2. 버전을 `1.0.1`로 올려 다시 빌드하고 생성된 설치 파일과 `.sig` 파일 내용을 확인합니다.
3. 로컬 디렉터리에 `latest.json`을 작성해 URL을 `http://127.0.0.1:8080/...`으로 지정합니다.
4. `npx http-server ./update-test -p 8080`으로 정적 서버를 띄운 뒤, `1.0.0` 앱을 실행해 업데이트 확인·다운로드·서명 검증·재시작 흐름이 정상 작동하는지 확인합니다.

---

## 요약

- Tauri v2의 `tauri-plugin-updater`는 비대칭 키 서명 검증을 통해 업데이트 파일의 위변조를 원천 차단합니다.
- Updater 서명 키는 `npx tauri signer generate`로 생성하며, 공개 키는 `tauri.conf.json`에, 개인 키는 CI 시크릿에만 보관합니다.
- `createUpdaterArtifacts: true`와 `endpoints`를 설정하면 빌드 시 업데이트 아티팩트와 서명 파일(`.sig`)이 자동 생성됩니다.
- 프런트엔드에서는 `check()`로 업데이트 여부를 확인하고 `downloadAndInstall()` 콜백으로 진행률을 표시한 뒤 `relaunch()`로 앱을 재시작합니다.
- GitHub Actions 매트릭스와 `tauri-apps/tauri-action`을 결합하면 태그 푸시 한 번으로 macOS, Windows, Linux 빌드·서명·공증·`latest.json` 발행을 자동화할 수 있습니다.

---

## 연습문제

1. `npx tauri signer generate` 명령으로 테스트용 키 쌍을 생성하고, 개인 키를 저장소에 올리지 않도록 `.gitignore`에 추가해야 하는 이유를 보안 관점에서 설명하세요.
2. OS 코드 서명 인증서(Authenticode, Developer ID)와 Tauri Updater 서명 키가 각각 어떤 위협을 방어하는지 비교 표로 정리하세요.
3. `src/lib/updater.ts`를 확장해 사용자가 "나중에"를 눌렀을 때 해당 버전을 24시간 동안 다시 알리지 않도록 `localStorage`에 기록하는 로직을 구현해 보세요.
4. GitHub Actions 워크플로에서 `fail-fast: false` 옵션을 설정하는 이유와, `ubuntu-22.04` 러너를 선택하는 이유를 각각 설명하세요.
5. `releaseDraft: true` 상태에서 모든 플랫폼 빌드가 완료된 뒤 최종 배포 전에 확인해야 할 릴리스 체크리스트 4가지를 작성하세요.

---

📖 [◀ 이전: 16장. 크로스플랫폼 패키징과 코드 서명](ch16-패키징과코드서명.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 로컬 마크다운 노트 데스크톱 앱 ▶](ch18-실전프로젝트마크다운노트앱.md)
