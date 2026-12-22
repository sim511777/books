# 6장. Wails 런타임(Runtime) API

📖 [◀ 이전: 5장. TypeScript 프론트엔드 통합](ch05-TypeScript프론트엔드통합.md) | [목차](00-목차.md) | [다음: 7장. 이벤트 시스템(EventsOn / EventsEmit) ▶](ch07-이벤트시스템.md)

---

바인딩 메서드가 여러분이 직접 작성한 비즈니스 로직을 호출하는 통로라면, **Wails 런타임(Runtime) API**는 OS 창(Window), 모니터 화면 정보, 기본 웹 브라우저, 시스템 클립보드 같은 데스크톱 환경 자체를 제어하기 위해 Wails가 기본 제공하는 표준 API입니다.

특이하게도 Wails 런타임 API는 **Go 백엔드**(`github.com/wailsapp/wails/v2/pkg/runtime`)와 **TypeScript 프론트엔드**(`wailsjs/runtime/runtime`) 양쪽 모두에서 거의 동일한 이름으로 호출할 수 있습니다. 이 장에서는 두 진영의 호출 방식 차이를 명확히 비교하고, 창 제어, 멀티 모니터 화면 조회, 외부 브라우저 열기, 클립보드 연동까지 실전 예제와 함께 익혀 봅니다.

---

## 6.1 런타임 API 개요와 양쪽 호출 방식

Go 측과 프론트엔드 측 런타임 API의 가장 큰 차이는 **컨텍스트(`context.Context`) 전달 여부**와 **반환 방식**입니다.

- **Go 백엔드**: `wails.Run`의 `OnStartup` 생명주기 콜백에서 전달받은 `ctx`를 **항상 첫 번째 인자**로 넘겨야 합니다.
- **TypeScript 프론트엔드**: `wailsjs/runtime/runtime`에서 함수를 바로 임포트해 호출합니다. 내부적으로 Wails 브리지를 거쳐 실행되며, 값을 반환하는 함수는 대부분 `Promise`를 돌려줍니다.

| 기능 분류 | Go (`pkg/runtime`) | TypeScript (`wailsjs/runtime/runtime`) | 비고 |
| :--- | :--- | :--- | :--- |
| 창 크기 설정/조회 | `WindowSetSize(ctx, w, h)` / `WindowGetSize(ctx)` | `WindowSetSize(w, h)` / `WindowGetSize()` | 논리 픽셀 기준 |
| 창 최소화/최대화 | `WindowMinimise(ctx)` / `WindowToggleMaximise(ctx)` | `WindowMinimise()` / `WindowToggleMaximise()` | 영국식 철자 주의 |
| 창 제목 변경 | `WindowSetTitle(ctx, title)` | `WindowSetTitle(title)` | |
| 항상 위 고정 | `WindowSetAlwaysOnTop(ctx, b)` | `WindowSetAlwaysOnTop(b)` | |
| 화면 정보 조회 | `ScreenGetAll(ctx)` | `ScreenGetAll()` | 멀티 모니터 지원 |
| 브라우저 열기 | `BrowserOpenURL(ctx, url)` | `BrowserOpenURL(url)` | OS 기본 브라우저 |
| 클립보드 읽기/쓰기 | `ClipboardGetText(ctx)` / `ClipboardSetText(ctx, text)` | `ClipboardGetText()` / `ClipboardSetText(text)` | 텍스트 전용 |
| 앱 종료 | `Quit(ctx)` | `Quit()` | `OnBeforeClose` 거침 |

> **참고**: Wails v2 런타임 API는 영국식 철자(`Minimise`, `Maximise`, `Unmaximise`, `IsMaximised`)를 사용합니다. 단, `WindowCenter`는 미국식 철자(`Center`)이므로 에디터 자동완성을 적극 활용하세요.

### 언제 Go에서 호출하고 언제 TypeScript에서 호출할까?

- **TypeScript에서 직접 호출**: 버튼 클릭으로 창을 최소화하거나 최대화하기, 현재 테마에 맞춰 창 제목 바꾸기, 복사 버튼으로 클립보드에 텍스트 넣기처럼 **순수 UI 반응**은 Go를 거칠 필요 없이 프론트엔드에서 바로 호출하면 코드가 간결합니다.
- **Go에서 호출**: 외부 URL을 열기 전에 허용된 스킴인지 검증해야 하거나, 설정 파일에서 이전 창 크기를 불러와 복원해야 할 때, 또는 네이티브 메뉴 단축키에서 창을 제어해야 할 때는 **Go 백엔드**에서 호출하는 것이 안전하고 일관됩니다.

---

## 6.2 창 제어 API: 크기·위치·최소화·최대화·항상 위

커스텀 타이틀바나 위젯형 데스크톱 앱을 만들 때 창 제어 API는 필수입니다. 주요 함수를 카테고리별로 살펴보겠습니다.

### 크기와 위치 제어

- `WindowSetSize(width, height)` / `WindowGetSize()`: 창의 현재 크기를 설정하거나 `{ w, h }`로 조회합니다.
- `WindowSetMinSize(width, height)` / `WindowSetMaxSize(width, height)`: 사용자가 창을 너무 작거나 크게 줄이지 못하도록 제한합니다.
- `WindowSetPosition(x, y)` / `WindowGetPosition()`: 화면 좌상단 기준 창의 위치를 이동하거나 조회합니다.
- `WindowCenter()`: 현재 창을 모니터 중앙에 배치합니다.

### 창 상태 제어

- `WindowMinimise()` / `WindowUnminimise()` / `WindowIsMinimised()`
- `WindowMaximise()` / `WindowUnmaximise()` / `WindowToggleMaximise()` / `WindowIsMaximised()`
- `WindowFullscreen()` / `WindowUnfullscreen()` / `WindowIsFullscreen()`
- `WindowSetAlwaysOnTop(on: boolean)`: 타이머·모니터링 위젯처럼 다른 창 위에 항상 떠 있어야 할 때 유용합니다.
- `WindowShow()` / `WindowHide()`: 창을 숨기거나 다시 표시합니다.

### TypeScript에서 창 제어하기

```ts
// frontend/src/services/windowControl.ts
import {
  Quit,
  WindowCenter,
  WindowGetSize,
  WindowIsMaximised,
  WindowMinimise,
  WindowSetAlwaysOnTop,
  WindowSetSize,
  WindowSetTitle,
  WindowToggleMaximise,
} from '@wails/runtime/runtime';

export const windowControl = {
  minimise: () => WindowMinimise(),
  toggleMaximise: () => WindowToggleMaximise(),
  isMaximised: () => WindowIsMaximised(),
  center: () => WindowCenter(),
  setTitle: (title: string) => WindowSetTitle(title),
  setAlwaysOnTop: (pinned: boolean) => WindowSetAlwaysOnTop(pinned),
  quit: () => Quit(),

  async ensureMinimumReadableSize(): Promise<void> {
    const size = await WindowGetSize();
    if (size.w < 900 || size.h < 600) {
      WindowSetSize(Math.max(size.w, 900), Math.max(size.h, 600));
      WindowCenter();
    }
  },
};
```

> **참고**: `WindowSetSize`와 `WindowGetSize`가 다루는 좌표와 크기는 물리 픽셀이 아니라 OS 스케일(DPI)이 반영된 **논리 픽셀** 기준입니다. 따라서 고해상도(HiDPI / Retina) 모니터에서도 보통 별도의 배율 계산 없이 그대로 사용할 수 있습니다.

---

## 6.3 화면(Screen) 정보 조회와 멀티 모니터 배치

멀티 모니터 환경에서는 창을 무조건 `(100, 100)`이나 특정 크기로 띄우면 작은 노트북 화면에서 창이 잘리거나, 이미 분리된 보조 모니터 영역에 창이 사라지는 문제가 생길 수 있습니다. 이때 `ScreenGetAll()`로 현재 연결된 모니터 정보를 조회해 안전하게 배치해야 합니다.

### `runtime.Screen` 구조체

Go의 `runtime.ScreenGetAll(ctx)`는 `[]runtime.Screen`을 반환합니다. 주요 필드는 다음과 같습니다.

| 필드 | 타입 | 설명 |
| :--- | :--- | :--- |
| `IsCurrent` | `bool` | 현재 앱 창이 놓여 있는 모니터인지 여부 |
| `IsPrimary` | `bool` | OS에서 지정된 주 모니터인지 여부 |
| `Width`, `Height` | `int` | 논리 해상도(작업 표시줄/독 포함) |
| `Size`, `PhysicalSize` | `runtime.ScreenSize` | 논리 크기 및 실제 물리 픽셀 크기(버전에 따라 제공) |

TypeScript에서 현재 모니터 정보를 조회해 화면 크기의 80%로 창을 맞추는 예제입니다.

```ts
import { ScreenGetAll, WindowCenter, WindowSetSize } from '@wails/runtime/runtime';

export async function fitWindowToCurrentScreen(ratio = 0.8): Promise<void> {
  const screens = await ScreenGetAll();
  const target = screens.find((s) => s.isCurrent) ?? screens.find((s) => s.isPrimary) ?? screens[0];
  if (!target) return;

  const clampedRatio = Math.min(Math.max(ratio, 0.4), 0.95);
  const width = Math.max(800, Math.floor(target.width * clampedRatio));
  const height = Math.max(560, Math.floor(target.height * clampedRatio));

  WindowSetSize(width, height);
  WindowCenter();
}
```

Go 백엔드에서도 동일한 정보를 활용해 "현재 어떤 모니터에서 실행 중인지" 진단 문자열로 만들거나, 저장된 창 크기가 현재 모니터보다 크지 않도록 보정할 수 있습니다.

```go
func (a *App) ClampWindowToScreen(desiredW, desiredH int) error {
	screens, err := runtime.ScreenGetAll(a.ctx)
	if err != nil {
		return err
	}
	if len(screens) == 0 {
		return nil
	}

	target := screens[0]
	for _, s := range screens {
		if s.IsCurrent || s.IsPrimary {
			target = s
			if s.IsCurrent {
				break
			}
		}
	}

	w := min(max(desiredW, 640), target.Width)
	h := min(max(desiredH, 480), target.Height)
	runtime.WindowSetSize(a.ctx, w, h)
	runtime.WindowCenter(a.ctx)
	return nil
}
```

> **참고**: Go 1.21 이상에서는 내장 `min`·`max` 함수를 사용할 수 있어 범위 제한 코드가 훨씬 간결해집니다.

---

## 6.4 외부 브라우저 열기와 클립보드 제어

데스크톱 앱에서 도움말 문서나 GitHub 링크를 클릭했을 때 앱 창 자체가 해당 웹페이지로 이동해 버리면 사용자가 원래 화면으로 돌아오기 어려워집니다. 외부 링크는 반드시 OS 기본 브라우저로 열어야 합니다.

### 외부 브라우저 열기(`BrowserOpenURL`)와 URL 스킴 검증

`BrowserOpenURL`은 전달한 URL을 OS 기본 브라우저로 열어 줍니다. 보안상 **허용된 스킴(`http`, `https`)만 통과시키도록 Go에서 검증**하는 습관을 들이세요. 사용자 입력이나 외부 데이터에서 넘어온 `file://`이나 임의 프로토콜을 그대로 넘기면 의도치 않은 로컬 프로그램이 실행될 수 있습니다.

```go
package main

import (
	"errors"
	"net/url"
	"strings"

	"github.com/wailsapp/wails/v2/pkg/runtime"
)

func (a *App) OpenExternalURL(rawURL string) error {
	parsed, err := url.Parse(strings.TrimSpace(rawURL))
	if err != nil {
		return errors.New("올바른 URL 형식이 아닙니다")
	}

	scheme := strings.ToLower(parsed.Scheme)
	if scheme != "http" && scheme != "https" {
		return errors.New("http 또는 https URL만 열 수 있습니다")
	}
	if parsed.Host == "" {
		return errors.New("URL 호스트가 비어 있습니다")
	}

	runtime.BrowserOpenURL(a.ctx, parsed.String())
	return nil
}
```

프론트엔드에서 내부 `<a>` 태그 클릭을 가로채 Go의 `OpenExternalURL`을 호출하면 안전한 외부 링크 처리가 완성됩니다.

### 클립보드 읽기·쓰기(`ClipboardGetText`, `ClipboardSetText`)

브라우저의 `navigator.clipboard` API는 포커스 상태나 보안 컨텍스트(HTTP vs HTTPS) 제약 때문에 웹뷰에서 간헐적으로 실패할 수 있습니다. Wails 런타임의 클립보드 API는 OS 네이티브 클립보드에 직접 접근하므로 훨씬 안정적입니다.

```ts
import { ClipboardGetText, ClipboardSetText } from '@wails/runtime/runtime';

export async function copyTextSafely(text: string): Promise<boolean> {
  if (!text) return false;
  return await ClipboardSetText(text);
}

export async function pasteTextSafely(): Promise<string> {
  try {
    return await ClipboardGetText();
  } catch {
    return '';
  }
}
```

Go 백엔드에서도 로그를 복사하거나 클립보드의 URL을 즉시 읽어 분석하는 기능을 손쉽게 구현할 수 있습니다.

```go
func (a *App) ReadTrimmedClipboard() (string, error) {
	text, err := runtime.ClipboardGetText(a.ctx)
	if err != nil {
		return "", err
	}
	return strings.TrimSpace(text), nil
}
```

---

## 6.5 실전 예제: 창 상태 기억 및 커스텀 창 제어기 구현

앞에서 배운 API들을 조합해 **미니 위젯 모드 전환**, **항상 위 고정**, **화면 정보 요약**, **창 크기 복원** 기능을 갖춘 Go + TypeScript 연동 예제를 만들어 보겠습니다.

### Go 백엔드(`app.go`)

```go
package main

import (
	"context"
	"fmt"
	"sync"

	"github.com/wailsapp/wails/v2/pkg/runtime"
)

type WindowState struct {
	Width       int  `json:"width"`
	Height      int  `json:"height"`
	CompactMode bool `json:"compactMode"`
	AlwaysOnTop bool `json:"alwaysOnTop"`
}

type App struct {
	ctx       context.Context
	mu        sync.Mutex
	lastState WindowState
}

func NewApp() *App {
	return &App{
		lastState: WindowState{Width: 1024, Height: 700},
	}
}

func (a *App) startup(ctx context.Context) {
	a.ctx = ctx
}

func (a *App) ToggleCompactMode(enable bool) WindowState {
	a.mu.Lock()
	defer a.mu.Unlock()

	if enable && !a.lastState.CompactMode {
		w, h := runtime.WindowGetSize(a.ctx)
		a.lastState.Width = w
		a.lastState.Height = h
		runtime.WindowSetSize(a.ctx, 360, 480)
		runtime.WindowSetAlwaysOnTop(a.ctx, true)
		a.lastState.CompactMode = true
		a.lastState.AlwaysOnTop = true
		runtime.WindowSetTitle(a.ctx, "미니 모드")
	} else if !enable && a.lastState.CompactMode {
		runtime.WindowSetSize(a.ctx, a.lastState.Width, a.lastState.Height)
		runtime.WindowSetAlwaysOnTop(a.ctx, false)
		runtime.WindowCenter(a.ctx)
		a.lastState.CompactMode = false
		a.lastState.AlwaysOnTop = false
		runtime.WindowSetTitle(a.ctx, "기본 작업 모드")
	}

	return a.lastState
}

func (a *App) GetScreenSummary() (string, error) {
	screens, err := runtime.ScreenGetAll(a.ctx)
	if err != nil {
		return "", err
	}
	return fmt.Sprintf("연결된 모니터 수: %d개", len(screens)), nil
}
```

### TypeScript 프론트엔드(React 컴포넌트 예시)

```tsx
import { useState } from 'react';
import { GetScreenSummary, ToggleCompactMode } from '@wails/go/main/App';
import { ClipboardSetText, WindowMinimise, WindowToggleMaximise } from '@wails/runtime/runtime';

export function WindowToolbar() {
  const [compact, setCompact] = useState(false);
  const [notice, setNotice] = useState('');

  const handleToggleCompact = async () => {
    const next = await ToggleCompactMode(!compact);
    setCompact(next.compactMode);
    setNotice(next.compactMode ? '미니 모드(항상 위)로 전환했습니다.' : '기본 크기로 복원했습니다.');
  };

  const handleCopyScreenInfo = async () => {
    const summary = await GetScreenSummary();
    await ClipboardSetText(summary);
    setNotice(`클립보드 복사 완료: ${summary}`);
  };

  return (
    <header className="toolbar">
      <div className="toolbar-actions">
        <button type="button" onClick={() => void handleToggleCompact()}>
          {compact ? '기본 모드로 복귀' : '미니 모드'}
        </button>
        <button type="button" onClick={() => void handleCopyScreenInfo()}>
          모니터 정보 복사
        </button>
        <button type="button" onClick={() => WindowMinimise()}>
          최소화
        </button>
        <button type="button" onClick={() => WindowToggleMaximise()}>
          최대화
        </button>
      </div>
      {notice && <p className="notice">{notice}</p>}
    </header>
  );
}
```

---

## 6.6 자주 발생하는 실수와 플랫폼별 주의사항

1. **`OnStartup` 이전에 런타임 API 호출하기**
   - `NewApp()`이나 `main()`에서 `wails.Run` 호출 전에 `runtime.WindowSetTitle` 등을 부르면 `ctx`가 `nil`이거나 런타임이 초기화되지 않아 패닉 또는 무반응이 발생합니다. 창 제어는 반드시 `OnStartup` 또는 `OnDomReady` 이후에 호출하세요.
2. **Wayland(Linux) 환경의 창 위치 제약**
   - Linux Wayland 세션에서는 보안 정책상 앱이 임의로 자기 창 위치(`WindowSetPosition`)를 지정하거나 읽는 기능이 제한될 수 있습니다. 위치 복원 코드가 실패해도 앱이 멈추지 않도록 방어적으로 작성하세요.
3. **macOS 전체 화면(`WindowFullscreen`)과 최대화(`WindowMaximise`)의 차이**
   - macOS에서 최대화는 독(Dock)과 메뉴 바를 남긴 채 확대하는 반면, 전체 화면은 별도 Space로 전환합니다. 사용자 경험을 고려해 두 버튼을 구분하거나 `WindowToggleMaximise()`를 기본으로 사용하세요.
4. **Windows `WindowSetAlwaysOnTop`과 모달 대화상자**
   - 창이 `AlwaysOnTop` 상태일 때 외부 OS 창이 앱 뒤에 가려져 사용자가 멈춘 것처럼 느낄 수 있습니다. 미니 모드를 벗어날 때는 반드시 `WindowSetAlwaysOnTop(false)`로 해제하세요.

---

## 요약

- Wails 런타임 API는 Go(`pkg/runtime`, 첫 인자 `ctx` 필수)와 TypeScript(`wailsjs/runtime/runtime`) 양쪽에서 일관된 이름으로 제공됩니다.
- 창 제어 메서드는 `Minimise`, `Maximise`, `Unmaximise`처럼 영국식 철자를 사용하며 `WindowCenter`는 미국식 철자입니다.
- 멀티 모니터 환경에서는 `ScreenGetAll()`로 현재 모니터 해상도를 확인해 창 크기와 위치를 안전하게 제한하세요.
- 외부 링크는 Go에서 `http`/`https` 스킴을 검증한 뒤 `BrowserOpenURL`로 열고, 클립보드는 웹뷰 API 대신 `ClipboardGetText`/`ClipboardSetText`를 사용하세요.
- `OnStartup` 이전에는 런타임 API를 호출할 수 없으며, Wayland의 창 위치 제한 같은 플랫폼 차이를 염두에 두어야 합니다.

---

## 연습문제

1. **화면 비율 맞추기 버튼**: TypeScript에서 `ScreenGetAll()`을 사용해 현재 모니터 해상도의 70%, 90% 크기로 창을 즉시 전환하고 중앙에 배치하는 두 개의 버튼을 구현해 보세요.
2. **안전한 외부 링크 검증기**: `OpenExternalURL`에 `file:///etc/passwd`, `javascript:alert(1)`, `https://wails.io`를 각각 전달해 허용된 스킴만 열리는지 확인하는 Go 단위 테스트(검증 함수 분리)를 작성해 보세요.
3. **창 제목에 작업 상태 표시**: 5장의 메모 앱에서 현재 저장되지 않은 편집 내용이 있을 때 `WindowSetTitle("* 메모 앱")`처럼 별표(`*`)를 표시하고, 저장하면 원래 제목으로 돌아오게 만들어 보세요.
4. **항상 위 토글과 미니 모드 개선**: 6.5절의 `ToggleCompactMode`에 `WindowGetPosition`과 `WindowSetPosition`을 추가해, 미니 모드로 들어갔다가 복귀할 때 원래 위치로 돌아가도록 확장해 보세요.
5. **개념 정리**: 브라우저 내장 `navigator.clipboard.writeText()` 대신 Wails의 `ClipboardSetText()`를 우선 사용하는 이유와, Go와 TypeScript 중 어디서 `BrowserOpenURL()`을 호출하는 것이 보안상 유리한지 설명해 보세요.

---

📖 [◀ 이전: 5장. TypeScript 프론트엔드 통합](ch05-TypeScript프론트엔드통합.md) | [목차](00-목차.md) | [다음: 7장. 이벤트 시스템(EventsOn / EventsEmit) ▶](ch07-이벤트시스템.md)
