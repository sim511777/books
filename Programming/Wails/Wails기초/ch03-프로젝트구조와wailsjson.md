# 3장. 프로젝트 구조와 wails.json

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. Go–프론트엔드 바인딩 기초 ▶](ch04-Go프론트엔드바인딩기초.md)

---

2장에서 `wails init`으로 첫 프로젝트를 만들고 실행해 보았습니다. 이제는 그 안에 생성된 파일과 디렉터리가 각각 어떤 책임을 맡고 있으며, `wails.json`이 Go 빌드와 프론트엔드 번들러를 어떻게 연결하는지 명확히 이해할 차례입니다.

프로젝트 구조를 제대로 파악해 두면 프론트엔드 빌드 도구를 교체하거나, 앱 아이콘·윈도우 설정을 바꾸거나, 백엔드 서비스를 `internal/` 패키지로 분리하는 등 실무적인 확장을 막힘없이 진행할 수 있습니다.

---

## Wails v2 프로젝트 디렉터리 구조

`wails init -n my-first-app -t vanilla-ts`로 생성한 프로젝트의 전체 구조는 다음과 같습니다.

```text
my-first-app/
├── build/                      # 빌드 산출물과 플랫폼별 패키징 리소스
│   ├── appicon.png             # 앱 기본 아이콘 (1024x1024 권장)
│   ├── darwin/                 # macOS Info.plist, 아이콘 설정
│   ├── windows/                # Windows manifest, 아이콘, NSIS 인스톨러 설정
│   └── bin/                    # wails build 최종 실행 파일 출력 위치
├── frontend/                   # TypeScript / 웹 프론트엔드 워크스페이스
│   ├── dist/                   # Vite 프로덕션 빌드 결과물 (embed.FS 대상)
│   ├── index.html              # SPA 진입 HTML
│   ├── package.json            # 프론트엔드 의존성 및 npm 스크립트
│   ├── package-lock.json
│   ├── src/                    # 개발자가 작성하는 TS/CSS/컴포넌트 소스
│   │   ├── main.ts
│   │   └── style.css
│   ├── tsconfig.json           # TypeScript 컴파일러 설정
│   ├── vite.config.ts          # Vite 번들러 설정
│   └── wailsjs/                # Wails가 자동 생성하는 Go 바인딩 및 런타임 API
│       ├── go/
│       └── runtime/
├── .gitignore
├── app.go                      # 바인딩 대상 애플리케이션 구조체와 메서드
├── go.mod                      # Go 모듈 정의 및 의존성 목록
├── go.sum                      # Go 의존성 체크섬
├── main.go                     # 프로그램 진입점과 Wails 앱 옵션 설정
└── wails.json                  # Wails CLI 프로젝트 설정 파일
```

핵심 경계는 매우 깔끔합니다. **루트 디렉터리는 Go 프로젝트**, **`frontend/` 디렉터리는 Node.js/TypeScript 프로젝트**, **`build/` 디렉터리는 OS 패키징 자산**, 그리고 **`wails.json`은 이 셋을 묶는 오케스트레이션 설정**입니다.

---

## `main.go`와 `embed.FS`

`main.go`는 데스크톱 애플리케이션의 진입점입니다. 프론트엔드 빌드 결과물을 바이너리에 포함하고, 창 크기·제목·자산 서버·생명주기 훅·바인딩 객체를 설정한 뒤 `wails.Run`을 호출합니다.

```go
package main

import (
	"embed"

	"github.com/wailsapp/wails/v2"
	"github.com/wailsapp/wails/v2/pkg/options"
	"github.com/wailsapp/wails/v2/pkg/options/assetserver"
)

//go:embed all:frontend/dist
var assets embed.FS

func main() {
	// 애플리케이션 구조체 인스턴스를 생성합니다.
	app := NewApp()

	// Wails 앱 옵션을 구성해 실행합니다.
	err := wails.Run(&options.App{
		Title:  "my-first-app",
		Width:  1024,
		Height: 768,
		AssetServer: &assetserver.Options{
			Assets: assets,
		},
		BackgroundColour: &options.RGBA{R: 27, G: 38, B: 54, A: 1},
		OnStartup:        app.startup,
		Bind: []interface{}{
			app,
		},
	})
	if err != nil {
		println("Error:", err.Error())
	}
}
```

### 꼭 이해해야 할 핵심 포인트

1. **`//go:embed all:frontend/dist`**:
   - Go 1.16+의 표준 파일 임베딩 지시어입니다. `wails build` 시 Vite가 `frontend/dist`에 빌드한 HTML/JS/CSS/이미지 파일이 Go 실행 파일 안에 그대로 내장됩니다.
   - `all:` 접두사는 이름이 `.`이나 `_`로 시작하는 숨김 파일까지 빠짐없이 포함하도록 보장합니다.
   - 주의: 주석처럼 보이지만 `//go:embed` 사이에 공백이 들어가면(`// go:embed`) 컴파일러 지시어로 인식되지 않습니다.
2. **`AssetServer: &assetserver.Options{Assets: assets}`**:
   - 웹뷰가 `/`나 `/assets/index.js` 같은 경로를 요청할 때 내장된 `assets`에서 파일을 찾아 응답합니다. 12장에서 커스텀 미들웨어와 핸들러를 연결해 로컬 미디어 스트리밍 같은 고급 기능을 구현합니다.
3. **`OnStartup: app.startup`**:
   - Wails 앱이 시작될 때 `context.Context`를 `app` 구조체에 전달해 주는 생명주기 훅입니다. 파일 대화상자나 이벤트 발행 같은 런타임 API는 모두 이 컨텍스트를 필요로 합니다.
4. **`Bind: []interface{}{app}`**:
   - 여기에 등록한 Go 구조체 포인터의 공개(exported) 메서드만 프론트엔드에 바인딩됩니다. 여러 개의 서비스 구조체를 동시에 등록할 수도 있습니다(4장에서 자세히 다룹니다).

---

## `app.go`와 애플리케이션 구조체

`app.go`는 프론트엔드와 통신하는 핵심 Go 구조체를 담습니다. 기본 형태는 다음과 같습니다.

```go
package main

import (
	"context"
	"fmt"
)

// App 구조체는 애플리케이션의 상태와 바인딩 메서드를 보유합니다.
type App struct {
	ctx context.Context
}

// NewApp은 새로운 App 인스턴스를 생성합니다.
func NewApp() *App {
	return &App{}
}

// startup은 앱이 시작될 때 호출되며, 런타임 API 호출에 필요한 컨텍스트를 저장합니다.
func (a *App) startup(ctx context.Context) {
	a.ctx = ctx
}

// Greet는 대문자 G로 시작하는 공개 메서드이므로 프론트엔드에 노출됩니다.
func (a *App) Greet(name string) string {
	return fmt.Sprintf("Hello %s, It's show time!", name)
}

// formatInternal은 소문자 f로 시작하는 비공개 메서드이므로 프론트엔드에 노출되지 않습니다.
func (a *App) formatInternal(raw string) string {
	return "[" + raw + "]"
}
```

Go의 가시성 규칙이 곧 Wails의 노출 규칙입니다.

- **대문자로 시작하는 메서드(Exported)**: `wailsjs/go/`에 TypeScript 함수로 자동 생성되어 프론트엔드에서 호출할 수 있습니다.
- **소문자로 시작하는 메서드(Unexported)**: `startup`, `shutdown`, 내부 헬퍼 함수처럼 Go 내부에서만 사용되며 프론트엔드에 노출되지 않습니다.

> **참고**: `startup` 메서드를 반드시 소문자로 두어야 하는 것은 보안과 API 깔끔함 때문입니다. 프론트엔드가 임의로 `startup`을 호출할 필요가 없기 때문입니다.

---

## `frontend/` 디렉터리와 `wailsjs/`

`frontend/` 디렉터리는 완전히 표준적인 웹 프로젝트입니다. 따라서 npm 패키지 설치, ESLint/Prettier, Tailwind CSS, Vite 플러그인 설정을 일반 웹 앱과 똑같이 사용할 수 있습니다.

- **`frontend/src/`**: 개발자가 실제로 편집하는 TypeScript, CSS, 이미지, UI 컴포넌트 소스입니다.
- **`frontend/dist/`**: `npm run build`(Vite 빌드)의 결과물이 생성되는 폴더입니다. `main.go`의 `//go:embed all:frontend/dist`가 바로 이 폴더를 읽습니다.
- **`frontend/wailsjs/`**: Wails CLI가 자동 생성하는 브리지 코드입니다.
  - `wailsjs/go/`: Go `Bind` 대상 구조체의 메서드 래퍼(`.js`)와 타입 정의(`.d.ts`), 그리고 구조체 모델(`models.ts`).
  - `wailsjs/runtime/`: `WindowSetSize`, `EventsOn`, `EventsEmit`, `OpenFileDialog` 등 Wails 런타임 함수 정의.

### Git 관리 팁

- `frontend/node_modules/`와 `frontend/dist/`는 빌드 산출물이므로 `.gitignore`에 포함합니다.
- `frontend/wailsjs/`는 환경마다 자동 생성 가능하지만, 팀 프로젝트에서는 IDE 타입 자동완성 편의를 위해 저장소에 **커밋하는 경우가 많습니다**. 다만 코드를 수정할 때는 반드시 Go 쪽을 고치고 `wails dev` 또는 `wails generate module`로 재생성하세요.

---

## `build/` 디렉터리와 플랫폼 자산

`build/` 디렉터리는 배포와 OS 통합에 필요한 자산을 보관합니다.

- **`build/appicon.png`**: 앱의 기본 아이콘입니다. 보통 `1024x1024` 해상도의 PNG 파일을 두면 `wails build`가 플랫폼별 아이콘 형식(`.ico`, `.icns`)으로 자동 변환합니다.
- **`build/windows/`**: Windows 전용 리소스입니다.
  - `icon.ico`: 실행 파일 및 작업 표시줄 아이콘
  - `info.json`: 파일 속성(회사명, 버전, 저작권, 제품 설명) 메타데이터
  - `wails.exe.manifest`: DPI 인식, 시각 스타일 설정
  - `installer/`: NSIS 인스톨러 스크립트 템플릿(`wails build -nsis` 사용)
- **`build/darwin/`**: macOS 전용 리소스입니다.
  - `Info.plist`: 번들 ID, 앱 이름, 권한 설명 문자열(카메라/마이크/파일 접근 등)
  - `icons.icns`: macOS `.app` 번들 아이콘
- **`build/bin/`**: `wails build`가 최종 바이너리를 저장하는 디렉터리입니다. 보통 `.gitignore`에 등록합니다.

---

## `wails.json` 핵심 설정 완벽 정리

프로젝트 루트의 `wails.json`은 Wails CLI가 개발 서버를 띄우고 빌드를 수행할 때 읽는 핵심 설정 파일입니다. `vanilla-ts` 템플릿에서 생성된 기본 형태에 주요 옵션을 추가해 살펴보겠습니다.

```json
{
  "$schema": "https://wails.io/schemas/config.v2.json",
  "name": "my-first-app",
  "outputfilename": "my-first-app",
  "frontend:install": "npm install",
  "frontend:build": "npm run build",
  "frontend:dev:watcher": "npm run dev",
  "frontend:dev:serverUrl": "auto",
  "wailsjsdir": "./frontend",
  "author": {
    "name": "Gildong Hong",
    "email": "gildong@example.com"
  },
  "info": {
    "companyName": "Example Studio",
    "productName": "My First Wails App",
    "productVersion": "0.1.0",
    "copyright": "Copyright © 2026 Example Studio",
    "comments": "Wails v2로 만든 데스크톱 앱"
  }
}
```

각 필드의 의미와 실무 활용법은 아래 표와 같습니다.

| 필드 | 역할 | 기본/권장 값 및 설명 |
| :--- | :--- | :--- |
| `$schema` | JSON 스키마 자동완성 | VS Code 등에서 오타 검증과 자동완성을 제공 |
| `name` | 프로젝트 식별 이름 | Wails CLI 내부 식별 및 기본 앱 이름 |
| `outputfilename` | 최종 실행 파일 이름 | Windows에서는 `.exe`가 자동 부여됨 |
| `frontend:install` | 프론트엔드 패키지 설치 명령 | 기본 `npm install` (pnpm/bun 사용 시 `pnpm install` 등으로 변경) |
| `frontend:build` | 프론트엔드 프로덕션 빌드 명령 | 기본 `npm run build` (`frontend/dist` 생성) |
| `frontend:dev:watcher` | 개발 모드 프론트엔드 감시 명령 | 기본 `npm run dev` (Vite 개발 서버 기동) |
| `frontend:dev:serverUrl` | 개발 서버 URL 감지 방식 | `"auto"`면 CLI 출력에서 URL을 자동 감지 (수동 지정 예: `"http://localhost:5173"`) |
| `wailsjsdir` | `wailsjs/` 생성 상위 경로 | 기본 `"./frontend"` (`frontend/wailsjs`에 생성) |
| `author` | 작성자 정보 | 플랫폼 패키징 메타데이터 생성에 사용 |
| `info` | 제품 버전 및 메타데이터 | Windows 파일 속성, macOS `Info.plist` 등에 반영 |

> **참고**: `npm` 대신 `pnpm`을 쓰고 싶다면 `wails.json`의 세 명령어(`frontend:install`, `frontend:build`, `frontend:dev:watcher`)만 `pnpm install`, `pnpm build`, `pnpm dev`로 바꾸면 즉시 전환됩니다. 별도의 플러그인이나 복잡한 설정이 필요하지 않습니다.

---

## `go.mod`와 `package.json`의 협업 구조

Wails 프로젝트는 두 개의 패키지 매니저가 나란히 공존하지만 역할이 명확히 분리되어 있습니다.

### 루트 `go.mod` (Go 백엔드)

```go
module my-first-app

go 1.22

require github.com/wailsapp/wails/v2 v2.9.2
```

- Wails v2 런타임 라이브러리와 SQLite 드라이버, HTTP 유틸리티 등 Go 백엔드 의존성을 관리합니다.
- `wails build`는 내부적으로 `go build`를 호출하며 이 파일을 참조합니다.

### `frontend/package.json` (TypeScript 프론트엔드)

```json
{
  "name": "frontend",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "devDependencies": {
    "typescript": "^5.5.0",
    "vite": "^5.4.0"
  }
}
```

- `"build": "tsc && vite build"` 스크립트가 중요합니다. Vite는 기본적으로 타입 검사를 생략하므로, 빌드 전에 `tsc`를 먼저 실행해 TypeScript 타입 오류가 있으면 빌드를 즉시 중단하도록 구성되어 있습니다.
- `wails build`를 실행하면 Wails CLI가 자동으로 `frontend:build`를 먼저 실행해 `frontend/dist`를 최신 상태로 만든 뒤, 그 결과물을 Go 바이너리에 임베드합니다.

---

## 실전 팁: 권장 확장 폴더 구조

앱이 커지면 모든 로직을 `app.go` 한 파일에 넣는 것은 유지보수에 불리합니다. 실무에서는 다음처럼 `internal/` 아래에 도메인별 패키지를 나누어 구성하는 방식을 권장합니다.

```text
my-app/
├── main.go                     # 옵션 조립 및 서비스 Bind 등록
├── app.go                      # 생명주기 훅(startup, shutdown) 및 공통 기능
├── internal/
│   ├── config/                 # 설정 파일 로드/저장 (JSON)
│   ├── notes/                  # 메모 도메인 모델과 서비스
│   ├── httpclient/             # 외부 REST API 호출기
│   └── storage/                # SQLite 등 영속 계층
├── frontend/
│   ├── src/
│   │   ├── components/         # UI 컴포넌트
│   │   ├── services/           # wailsjs 호출을 감싸는 프론트엔드 어댑터
│   │   ├── types/              # UI 전용 타입
│   │   └── main.ts
│   └── wailsjs/                # 자동 생성 바인딩
├── build/
├── go.mod
└── wails.json
```

이 구조의 장점은 두 가지입니다.

1. `internal/` 아래 서비스들은 Wails 런타임 없이도 순수 Go `go test ./...`로 단위 테스트하기 쉽습니다.
2. `main.go`에서 필요한 서비스만 골라 `Bind`에 등록할 수 있어, 프론트엔드에 노출되는 API 경계가 명확해집니다.

---

## 요약

- Wails v2 프로젝트는 **Go 루트**, **`frontend/` 웹 워크스페이스**, **`build/` OS 패키징 자산**, 그리고 이를 연결하는 **`wails.json`**으로 구성됩니다.
- `main.go`는 `//go:embed all:frontend/dist`로 빌드된 웹 자산을 내장하고, `options.App`에 창 설정·`AssetServer`·`OnStartup`·`Bind`를 등록합니다.
- `app.go`에서 대문자로 시작하는(exported) 메서드만 프론트엔드에 노출되며, `startup(ctx context.Context)` 같은 생명주기 훅은 소문자로 유지합니다.
- `wails.json`의 `frontend:install`, `frontend:build`, `frontend:dev:watcher`, `outputfilename`, `info` 옵션을 수정하면 패키지 매니저 교체와 배포 메타데이터 관리를 손쉽게 할 수 있습니다.
- 프로젝트 규모가 커지면 `internal/` 아래로 도메인 서비스를 분리해 테스트 가능성과 유지보수성을 높이는 것이 좋습니다.

---

## 연습문제

1. `main.go`의 `//go:embed all:frontend/dist`에서 `all:` 접두사가 하는 역할을 설명하고, 주석과 `go:embed` 사이에 공백을 넣으면 어떤 일이 생기는지 확인해 보세요.
2. `app.go`에 대문자로 시작하는 메서드 하나와 소문자로 시작하는 메서드 하나를 각각 추가한 뒤, `frontend/wailsjs/go/main/App.d.ts`에 어느 메서드만 생성되는지 확인해 보세요.
3. `wails.json`의 `outputfilename`을 `hello-desktop`으로 변경하고 `wails build`를 실행해 `build/bin/` 아래 생성되는 파일 이름이 바뀌는지 확인해 보세요.
4. `frontend/package.json`의 `"build"` 스크립트에서 `vite build` 앞에 `tsc`가 함께 실행되는 이유를 TypeScript 안정성 관점에서 설명해 보세요.
5. 메모장과 설정 관리 기능이 있는 중형 데스크톱 앱을 만든다고 가정하고, `internal/` 아래에 어떤 패키지 구조를 설계할지 디렉터리 트리로 작성해 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. Go–프론트엔드 바인딩 기초 ▶](ch04-Go프론트엔드바인딩기초.md)
