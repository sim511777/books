# 11장. Go 컨텍스트, 생명주기와 종료 처리

📖 [◀ 이전: 10장. 네이티브 메뉴, 단축키와 컨텍스트](ch10-네이티브메뉴와단축키.md) | [목차](00-목차.md) | [다음: 12장. 자산 핸들러(AssetServer)와 로컬 리소스 ▶](ch12-AssetServer와로컬리소스.md)

---

데스크톱 앱은 시작부터 종료까지 명확한 생명주기(lifecycle)를 가집니다. 백엔드 리소스를 언제 초기화할지, 프론트엔드 DOM이 준비된 시점에 초기 이벤트를 어떻게 보낼지, 사용자가 저장하지 않은 문서를 두고 창 닫기 버튼을 눌렀을 때 어떻게 경고할지, 종료 직전에 백그라운드 고루틴과 데이터베이스 연결을 어떻게 정리할지를 정확히 설계해야 안정적인 앱을 만들 수 있습니다.

이 장에서는 Wails v2의 4대 생명주기 훅(`OnStartup`, `OnDomReady`, `OnBeforeClose`, `OnShutdown`)과 Go `context.Context` 관리 전략, 그리고 미저장 변경 경고와 안전한 종료(graceful shutdown) 패턴을 실전 코드와 함께 살펴봅니다.

## 1. Wails v2 생명주기 훅 전체 흐름

Wails v2는 `options.App` 구조체에 네 개의 생명주기 콜백 필드를 제공합니다. 실행 순서는 항상 다음과 같습니다.

```text
앱 실행(wails.Run)
  └─▶ 1. OnStartup(ctx context.Context)      // 앱 시작, ctx 저장 및 서비스 초기화
        └─▶ 2. OnDomReady(ctx context.Context)   // 프론트엔드 DOM 로드 완료
              └─▶ [앱 실행 중]
                    └─▶ 3. OnBeforeClose(ctx context.Context) bool  // 닫기 요청 가로채기
                          ├─ true 반환  ──▶ 종료 취소 (앱 실행 유지)
                          └─ false 반환 ──▶ 4. OnShutdown(ctx context.Context)  // 리소스 정리 후 종료
```

각 훅의 정확한 역할과 주의사항은 아래 표로 정리할 수 있습니다.

| 생명주기 훅 | 시그니처 | 호출 시점 | 적합한 작업 | 피해야 할 작업 |
| --- | --- | --- | --- | --- |
| `OnStartup` | `func(ctx context.Context)` | 창 생성 직후, 앱 시작 시 | `a.ctx` 저장, 설정 로드, DB 열기, 백그라운드 컨텍스트 생성 | DOM에 의존하는 `EventsEmit` (프론트엔드 리스너 미등록 가능) |
| `OnDomReady` | `func(ctx context.Context)` | 웹뷰 HTML/JS DOM 준비 완료 후 | 초기 상태 이벤트 발행, 업데이트 확인 시작, 창 표시/포커스 | UI 스레드를 오래 막는 무거운 동기 작업 |
| `OnBeforeClose` | `func(ctx context.Context) bool` | 창 닫기 버튼 클릭 또는 `runtime.Quit` 호출 시 | 미저장 변경 확인 대화상자 표시, 종료 허용(`false`) 또는 차단(`true`) | 오래 걸리는 I/O나 데드락 유발 가능성 있는 블로킹 대기 |
| `OnShutdown` | `func(ctx context.Context)` | 종료 확정 직후 | 워커 `cancel()`, `WaitGroup` 대기, DB/파일 핸들 `Close()`, 로그 플러시 | 새 UI 대화상자 띄우기, 이벤트 발행 |

> **참고**: `OnStartup`의 인자로 넘어오는 `ctx`는 Wails 런타임 API(`runtime.EventsEmit`, `runtime.OpenFileDialog` 등)가 내부 정보를 꺼내기 위해 사용하는 **특수한 컨텍스트**입니다. 따라서 `a.ctx = ctx`로 보관한 원본을 절대 덮어쓰지 말고, 백그라운드 고루틴 취소용 컨텍스트는 별도의 필드로 파생해 관리해야 합니다.

## 2. `context.Context` 분리 관리 패턴

실무에서는 Wails 런타임용 컨텍스트(`a.ctx`)와 백그라운드 작업 취소용 컨텍스트(`a.workCtx`, `a.workCancel`)를 분리하면 코드가 매우 명확해집니다.

```go
package main

import (
	"context"
	"log/slog"
	"sync"
	"time"

	"github.com/wailsapp/wails/v2/pkg/runtime"
)

type App struct {
	ctx        context.Context    // Wails runtime API 전용
	workCtx    context.Context    // 백그라운드 워커용 취소 가능 컨텍스트
	workCancel context.CancelFunc // 종료 시 모든 워커 중단 신호
	wg         sync.WaitGroup

	mu      sync.Mutex
	isDirty bool
	closing bool
}

func NewApp() *App {
	return &App{}
}

func (a *App) startup(ctx context.Context) {
	a.ctx = ctx
	a.workCtx, a.workCancel = context.WithCancel(ctx)

	// 예: 10초마다 상태를 점검하는 백그라운드 워커 시작
	a.wg.Add(1)
	go func() {
		defer a.wg.Done()
		a.runHealthTicker(a.workCtx)
	}()

	slog.Info("애플리케이션 시작 완료")
}

func (a *App) domReady(ctx context.Context) {
	// DOM과 JS 이벤트 리스너가 준비된 뒤 초기 데이터 전달
	runtime.EventsEmit(ctx, "app:ready", map[string]any{
		"version": "1.0.0",
		"started": time.Now().Format(time.RFC3339),
	})
}

func (a *App) runHealthTicker(ctx context.Context) {
	ticker := time.NewTicker(10 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			slog.Info("헬스 티커 종료", "reason", ctx.Err())
			return
		case t := <-ticker.C:
			slog.Debug("헬스 체크", "time", t.Format(time.TimeOnly))
		}
	}
}
```

이 구조에서 `a.ctx`는 항상 Wails 런타임 함수 호출용으로 안전하게 유지되고, `a.workCtx`는 종료 시 `a.workCancel()` 한 번으로 모든 하위 고루틴에 종료 신호를 전파할 수 있습니다.

## 3. `OnBeforeClose`와 미저장 변경 경고

문서 편집기, 노트 앱, API 테스터처럼 사용자 입력 데이터가 있는 앱에서는 저장하지 않은 변경 사항이 있을 때 실수로 창을 닫아 데이터가 날아가는 것을 막아야 합니다.

### 동작 원리

1. 프론트엔드가 문서 내용을 수정하면 `SetDirty(true)` Go 메서드를 호출하고, 저장이 완료되면 `SetDirty(false)`를 호출합니다.
2. 사용자가 창 닫기(`X`) 버튼, `Alt+F4`, `Cmd+Q`, 또는 `runtime.Quit(ctx)`를 실행하면 Wails가 `OnBeforeClose(ctx)`를 호출합니다.
3. Go는 `isDirty` 상태를 확인해 변경 사항이 없으면 즉시 `return false`(종료 허용)를 반환합니다.
4. 변경 사항이 있으면 `runtime.MessageDialog`로 사용자에게 확인을 받고, **취소**를 선택하면 `return true`(종료 차단), **저장하지 않고 종료**를 선택하면 `return false`(종료 허용)를 반환합니다.

```go
func (a *App) SetDirty(dirty bool) {
	a.mu.Lock()
	a.isDirty = dirty
	a.mu.Unlock()
}

func (a *App) IsDirty() bool {
	a.mu.Lock()
	defer a.mu.Unlock()
	return a.isDirty
}

func (a *App) beforeClose(ctx context.Context) bool {
	a.mu.Lock()
	dirty := a.isDirty
	alreadyClosing := a.closing
	a.mu.Unlock()

	if alreadyClosing || !dirty {
		return false // 종료 진행
	}

	choice, err := runtime.MessageDialog(ctx, runtime.MessageDialogOptions{
		Type:          runtime.QuestionDialog,
		Title:         "저장하지 않은 변경 사항",
		Message:       "저장하지 않은 변경 사항이 있습니다. 종료하면 변경 내용을 잃게 됩니다.",
		Buttons:       []string{"취소", "저장하지 않고 종료"},
		DefaultButton: "취소",
		CancelButton:  "취소",
	})
	if err != nil {
		slog.Error("종료 확인 대화상자 오류", "err", err)
		return true // 안전하게 종료 취소
	}

	if choice == "저장하지 않고 종료" {
		a.mu.Lock()
		a.closing = true
		a.mu.Unlock()
		return false // 종료 허용
	}

	return true // 취소 선택 시 앱 유지
}
```

### "저장 후 종료"까지 지원하고 싶다면?

`OnBeforeClose`에서 프론트엔드에 저장 요청 이벤트를 보내고 즉시 `return true`로 닫기를 잠시 보류한 뒤, 프론트엔드가 Go의 `SaveDocument`를 완료하고 `ForceQuit()`을 호출하는 방식이 가장 깔끔하고 데드락이 없습니다.

```go
// Go 측 강제 종료 메서드
func (a *App) ForceQuit() {
	a.mu.Lock()
	a.isDirty = false
	a.closing = true
	a.mu.Unlock()

	if a.ctx != nil {
		runtime.Quit(a.ctx)
	}
}
```

프론트엔드에서는 별도의 확인 모달(예: "저장", "저장 안 함", "취소" 3버튼)을 띄우거나, `OnBeforeClose`에서 `EventsEmit(ctx, "app:confirmClose")`만 발행해 UI에서 자유롭게 디자인한 다이얼로그를 보여줄 수도 있습니다.

> **주의**: `beforeClose`에서 `a.mu.Lock()`을 잡은 채로 `runtime.MessageDialog`를 호출하면 절대 안 됩니다. 대화상자가 떠 있는 동안 프론트엔드가 `SetDirty()` 등을 호출하면 그대로 데드락이 발생할 수 있습니다. 반드시 위 코드처럼 `dirty` 값을 지역 변수로 복사하고 즉시 `Unlock()`한 뒤 대화상자를 여세요.

## 4. `OnShutdown`과 안전한 리소스 정리

`OnBeforeClose`가 `false`를 반환하면 Wails는 종료 절차에 들어가며 `OnShutdown`을 호출합니다. 이때 백그라운드 고루틴이 무한히 멈춰서 앱 프로세스가 좀비로 남지 않도록 **타임아웃이 있는 대기**를 적용하는 것이 좋습니다.

```go
func (a *App) shutdown(ctx context.Context) {
	slog.Info("애플리케이션 종료 절차 시작")

	if a.workCancel != nil {
		a.workCancel()
	}

	// 모든 백그라운드 고루틴이 끝날 때까지 최대 3초 대기
	done := make(chan struct{})
	go func() {
		a.wg.Wait()
		close(done)
	}()

	select {
	case <-done:
		slog.Info("모든 백그라운드 워커가 정상 종료되었습니다")
	case <-time.After(3 * time.Second):
		slog.Warn("일부 백그라운드 워커가 시간 내에 종료되지 않았습니다")
	}

	// DB 연결 닫기, 임시 파일 삭제, 설정 저장 등 수행
	slog.Info("애플리케이션 종료 완료")
}
```

## 5. `main.go`에 모든 생명주기 훅 연결하기

작성한 4개의 메서드를 `options.App`에 등록하면 전체 생명주기가 연결됩니다.

```go
package main

import (
	"embed"
	"log"

	"github.com/wailsapp/wails/v2"
	"github.com/wailsapp/wails/v2/pkg/options"
	"github.com/wailsapp/wails/v2/pkg/options/assetserver"
)

//go:embed all:frontend/dist
var assets embed.FS

func main() {
	app := NewApp()

	err := wails.Run(&options.App{
		Title:         "생명주기 데모",
		Width:         960,
		Height:        640,
		AssetServer:   &assetserver.Options{Assets: assets},
		OnStartup:     app.startup,
		OnDomReady:    app.domReady,
		OnBeforeClose: app.beforeClose,
		OnShutdown:    app.shutdown,
		Bind:          []interface{}{app},
	})
	if err != nil {
		log.Fatal(err)
	}
}
```

## 6. TypeScript 프론트엔드 `dirty` 상태 동기화 예제

프론트엔드에서는 문서 내용이 원본과 달라질 때만 Go의 `SetDirty`를 호출해 불필요한 IPC 호출을 줄입니다.

```ts
// frontend/src/services/dirtyTracker.ts
import { SetDirty, ForceQuit } from '../../wailsjs/go/main/App';
import { EventsOn } from '../../wailsjs/runtime/runtime';

export class DirtyTracker {
  private savedSnapshot = '';
  private currentDirty = false;

  resetBaseline(content: string): void {
    this.savedSnapshot = content;
    void this.syncDirty(false);
  }

  async updateContent(content: string): Promise<void> {
    const nextDirty = content !== this.savedSnapshot;
    if (nextDirty !== this.currentDirty) {
      await this.syncDirty(nextDirty);
    }
  }

  private async syncDirty(dirty: boolean): Promise<void> {
    this.currentDirty = dirty;
    await SetDirty(dirty);
  }

  subscribeReady(onReady: (payload: { version: string; started: string }) => void): () => void {
    return EventsOn('app:ready', onReady);
  }

  async forceQuit(): Promise<void> {
    await ForceQuit();
  }
}
```

## 7. 실무에서 자주 만나는 문제와 해결책

- **`OnStartup`에서 보낸 이벤트가 프론트엔드에 도착하지 않음**: `OnStartup` 시점에는 웹뷰의 JavaScript가 아직 로드되지 않아 `EventsOn`이 등록되기 전일 수 있습니다. 초기 데이터는 `OnDomReady`에서 발행하거나, 프론트엔드가 마운트 시점에 Go의 `GetInitialState()` 메서드를 직접 호출(pull)하도록 설계하세요.
- **macOS에서 `Cmd+Q`와 창 닫기(빨간 버튼) 동작 차이**: 창 닫기 버튼은 `OnBeforeClose`를 거치지만, 앱 종료(`HideOthers`, `Quit` 등) 시의 동작은 macOS 메뉴 구성과 `HideWindowOnClose` 옵션에 따라 달라집니다. 트레이 상주 앱이 아니라면 `HideWindowOnClose: false`(기본값)를 유지하세요.
- **종료 중 Go 테스트가 어려운 경우**: `beforeClose`에서 `MessageDialog`를 직접 호출하기보다, 확인 다이얼로그 호출을 함수 필드(`confirmClose func() (bool, error)`)로 주입할 수 있게 만들면 단위 테스트가 쉬워집니다.

## 요약

- Wails v2의 생명주기는 `OnStartup` → `OnDomReady` → `OnBeforeClose` → `OnShutdown` 순서로 실행됩니다.
- Wails 런타임 API 전용 `ctx`와 백그라운드 워커용 취소 가능 `context.WithCancel(ctx)`를 분리해 관리하세요.
- `OnBeforeClose`는 `true`를 반환하면 종료를 취소하고, `false`를 반환하면 `OnShutdown`으로 넘어갑니다.
- `OnBeforeClose`에서 뮤텍스를 잠근 상태로 `MessageDialog`를 호출하지 않도록 주의하고, 미저장 변경 경고 시 `dirty` 상태를 Go와 동기화합니다.
- `OnShutdown`에서는 워커 `cancel()`, `sync.WaitGroup` 대기, 타임아웃을 조합해 안전한 종료(graceful shutdown)를 구현합니다.

## 연습문제

1. `OnBeforeClose`에서 `runtime.MessageDialog` 대신 `EventsEmit(ctx, "app:confirmClose")`를 호출하고 `true`를 반환해, 프론트엔드의 커스텀 모달에서 "저장 후 종료"를 처리한 뒤 `ForceQuit()`을 호출하는 흐름을 구현해보세요.
2. `DirtyTracker` 클래스에 브라우저 창 제목(`WindowSetTitle`)을 함께 업데이트해 변경 사항이 있을 때 `"문서 제목 *"`처럼 별표(`*`)가 표시되도록 확장해보세요.
3. `OnShutdown`에서 현재 열려 있던 창 크기(`runtime.WindowGetSize`)를 가져와 로그로 출력하거나 설정 구조체에 기록하는 코드를 작성해보세요.
4. `runHealthTicker` 워커가 종료 신호(`<-ctx.Done()`)를 받은 뒤 정리 작업에 5초가 걸리도록 시뮬레이션하고, `shutdown`의 3초 타임아웃 로그가 정상적으로 찍히는지 확인해보세요.
5. `app.ready` 이벤트를 `OnStartup`에서 보냈을 때와 `OnDomReady`에서 보냈을 때의 차이를 직접 실험하고, 왜 `OnDomReady` 또는 프론트엔드 pull 패턴이 안전한지 정리해보세요.

---

📖 [◀ 이전: 10장. 네이티브 메뉴, 단축키와 컨텍스트](ch10-네이티브메뉴와단축키.md) | [목차](00-목차.md) | [다음: 12장. 자산 핸들러(AssetServer)와 로컬 리소스 ▶](ch12-AssetServer와로컬리소스.md)
