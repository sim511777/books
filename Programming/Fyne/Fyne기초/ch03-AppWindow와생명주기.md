# 3장. App, Window와 생명주기

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 기본 위젯과 이벤트 콜백 ▶](ch04-기본위젯과이벤트콜백.md)

---

2장에서 우리는 `app.New()`와 `NewWindow()`를 호출해 첫 번째 창을 띄워 보았습니다. 하지만 실제 데스크톱 애플리케이션은 단일 창 하나로 끝나지 않는 경우가 많습니다. 메인 창 외에 환경설정 창이나 도움말 창을 열기도 하고, 저장하지 않은 문서가 있을 때 사용자가 닫기(X) 버튼을 눌러도 바로 종료되지 않게 막아야 하며, 앱이 시작되거나 종료될 때 데이터베이스 연결·임시 파일 정리 같은 **생명주기(Lifecycle)** 작업을 수행해야 합니다.

이 장에서는 Fyne 애플리케이션의 두 기둥인 `fyne.App`과 `fyne.Window`의 핵심 메서드를 깊이 있게 다루고, 다중 창 관리와 종료 가로채기(`SetCloseIntercept`), 생명주기 훅(`Lifecycle`)을 실전 예제로 익혀 봅니다.

## 3.1 `fyne.App`: 애플리케이션 인스턴스 생성과 역할

`fyne.App`은 실행 중인 전체 GUI 프로그램을 대표하는 인터페이스입니다. 하나의 프로세스 안에서 **단 하나**만 생성해야 하며, `fyne.io/fyne/v2/app` 패키지의 두 생성 함수를 통해 만듭니다.

### `app.New()` vs `app.NewWithID(id string)`

| 함수 | 특징 및 용도 |
| :--- | :--- |
| `app.New()` | 고유 ID 없이 앱 인스턴스를 생성합니다. 간단한 학습용 예제나 설정 저장이 필요 없는 유틸리티에 사용합니다. |
| `app.NewWithID(id)` | 역방향 도메인 형식(예: `"com.example.mynote"`)의 고유 ID를 부여합니다. `Preferences()`, `Storage()`, OS 알림 식별 등에 **필수**입니다. |

```go
// 간단한 예제용
myApp := app.New()

// 실전 앱 권장 방식 (고유 ID 지정)
myApp := app.NewWithID("com.example.taskmanager")
```

> **참고**: `app.New()`로 만든 앱에서 `myApp.Preferences()`나 `myApp.Storage()`를 호출하면 고유 저장 경로를 결정할 수 없어 경고가 출력되거나 데이터가 영속적으로 저장되지 않습니다. 실무 프로젝트라면 처음부터 `app.NewWithID()`를 습관화하는 것이 좋습니다.

### `fyne.App`의 주요 기능

`fyne.App`은 창 생성 외에도 OS 수준 기능을 추상화한 편리한 메서드를 제공합니다.

- `NewWindow(title string) fyne.Window`: 새 창을 생성합니다.
- `Run()`: 이벤트 루프를 시작합니다. (보통 `mainWindow.ShowAndRun()`을 대신 사용합니다.)
- `Quit()`: 열려 있는 모든 창을 닫고 애플리케이션을 정상 종료합니다.
- `Lifecycle() fyne.Lifecycle`: 앱 생명주기 콜백을 등록할 객체를 반환합니다.
- `SendNotification(n *fyne.Notification)`: OS 네이티브 데스크톱 알림(Toast/Banner)을 띄웁니다.
- `OpenURL(u *url.URL) error`: 사용자의 기본 웹 브라우저로 URL을 엽니다.
- `Preferences() fyne.Preferences`: 키-값 형태의 사용자 설정을 저장/로드합니다. (16장 상세)
- `Storage() fyne.Storage`: 앱 전용 데이터 폴더에 파일을 읽고 씁니다. (16장 상세)
- `SetIcon(res fyne.Resource)`: 앱 전체 기본 아이콘을 설정합니다.
- `UniqueID() string`: `NewWithID`로 지정한 고유 ID를 반환합니다.

### 데스크톱 알림 및 외부 링크 열기 예제

```go
u, err := url.Parse("https://fyne.io")
if err == nil {
	_ = myApp.OpenURL(u)
}

myApp.SendNotification(fyne.NewNotification(
	"작업 완료",
	"파일 내보내기가 성공적으로 끝났습니다.",
))
```

단 몇 줄만으로 Windows 알림 센터, macOS 알림 배너, Linux 데스크톱 알림을 별도 플랫폼 분기 없이 모두 지원할 수 있습니다.

## 3.2 `fyne.Window`: 창 생성과 속성 제어

`myApp.NewWindow("제목")`으로 생성한 `fyne.Window`는 운영체제의 실제 창 하나에 대응합니다. 창을 띄우기 전후로 자주 사용하는 핵심 메서드를 정리해 봅시다.

| 메서드 | 설명 |
| :--- | :--- |
| `SetTitle(title string)` | 창 제목 표시줄의 텍스트를 동적으로 변경합니다. (예: 수정 시 `"* 문서.md"`) |
| `Resize(size fyne.Size)` | 창의 내부 콘텐츠 영역 크기를 논리적 픽셀 단위로 설정합니다. |
| `SetFixedSize(fixed bool)` | `true`로 설정하면 사용자가 창 크기를 드래그해 바꿀 수 없습니다. |
| `CenterOnScreen()` | 창을 현재 모니터의 정중앙에 배치합니다. |
| `SetFullScreen(full bool)` | 전체 화면 모드를 켜거나 끕니다. |
| `SetPadded(padded bool)` | 창 가장자리의 기본 여백(Padding) 사용 여부를 지정합니다. (기본값 `true`) |
| `SetIcon(res fyne.Resource)` | 이 창에만 개별 아이콘을 지정합니다. |
| `SetContent(c fyne.CanvasObject)` | 창에 표시할 최상위 위젯 또는 컨테이너를 설정합니다. |
| `SetMaster()` | 이 창을 **마스터 창**으로 지정합니다. 마스터 창이 닫히면 앱 전체가 종료됩니다. |
| `SetCloseIntercept(func())` | 사용자가 닫기(X) 버튼을 눌렀을 때 실행할 콜백을 가로채 등록합니다. |
| `Show()` | 창을 화면에 표시합니다. (이벤트 루프를 블로킹하지 않음) |
| `ShowAndRun()` | 창을 표시하고 동시에 앱 이벤트 루프를 시작합니다. (블로킹) |
| `Hide()` | 창을 화면에서 숨깁니다. (파괴하지 않고 나중에 다시 `Show()` 가능) |
| `Close()` | 창을 닫고 리소스를 해제합니다. |
| `RequestFocus()` | 이미 열려 있는 창을 맨 앞으로 가져와 포커스를 줍니다. |

### `Show()` vs `ShowAndRun()`

초보자가 가장 많이 헷갈리는 부분입니다.

- **`ShowAndRun()`**: 프로그램 전체에서 **딱 한 번**, 메인 창에서만 호출합니다. 내부적으로 `w.Show()`를 호출한 뒤 `app.Run()`을 실행하므로, 사용자가 앱을 종료하기 전까지 이 줄 아래의 코드는 실행되지 않습니다.
- **`Show()`**: 보조 창(설정 창, 정보 창, 검색 창 등)을 열 때 사용합니다. 즉시 반환되므로 이벤트 루프를 막지 않습니다.

```go
// 올바른 패턴
mainWin := myApp.NewWindow("메인 창")
mainWin.SetMaster()
// ...
mainWin.ShowAndRun() // 맨 마지막에 딱 한 번만!
```

> **주의**: 보조 창을 열겠다고 `subWin.ShowAndRun()`을 호출하면 이미 이벤트 루프가 돌고 있으므로 예상치 못한 동작이나 오류가 발생합니다. 보조 창에는 반드시 `subWin.Show()`를 사용하세요.

## 3.3 다중 창 관리와 `SetMaster()`의 중요성

기본적으로 Fyne 데스크톱 앱은 **모든 창이 닫혀야** 종료됩니다. 하지만 다음과 같은 상황을 생각해 봅시다.

1. 사용자가 메인 창을 실행했습니다.
2. 메인 창의 버튼으로 **설정 창**(`subWin`)을 열었습니다.
3. 사용자가 작업이 끝났다고 생각해 **메인 창만 닫았습니다**.

이때 `SetMaster()`를 호출해 두지 않았다면, 메인 창은 사라졌지만 설정 창이 여전히 남아 있어 프로그램이 종료되지 않습니다. 반대로 `mainWin.SetMaster()`를 설정해 두면, 메인 창을 닫는 순간 열려 있던 모든 보조 창도 함께 정리되며 앱이 깔끔하게 종료됩니다.

또한 보조 창을 열 때마다 매번 `myApp.NewWindow(...)`를 호출하면 같은 설정 창이 5개, 10개씩 중복으로 열릴 수 있습니다. 실무에서는 **창 포인터를 저장해 두고 이미 열려 있다면 `RequestFocus()`로 앞으로 가져오는 패턴**을 자주 사용합니다.

```go
var settingsWin fyne.Window

openSettings := func() {
	if settingsWin != nil {
		settingsWin.RequestFocus()
		settingsWin.Show()
		return
	}

	settingsWin = myApp.NewWindow("환경설정")
	settingsWin.Resize(fyne.NewSize(360, 220))
	settingsWin.SetContent(widget.NewLabel("여기에서 앱 설정을 변경합니다."))
	settingsWin.SetOnClosed(func() {
		// 창이 닫히면 포인터를 비워 다음에 다시 열 수 있게 함
		settingsWin = nil
	})
	settingsWin.Show()
}
```

## 3.4 종료 가로채기: `SetCloseIntercept`

메모장이나 코드 에디터를 사용할 때, 수정한 내용을 저장하지 않고 창 닫기(X) 버튼을 누르면 *"저장하지 않은 변경 사항이 있습니다. 정말 닫으시겠습니까?"*라는 확인 창이 뜹니다. Fyne에서는 `SetCloseIntercept()`로 이 동작을 간단히 구현할 수 있습니다.

`SetCloseIntercept(func())`를 등록하면 Fyne은 창을 **자동으로 닫지 않고** 지정한 콜백 함수만 호출합니다. 따라서 실제로 창을 닫아야 하는 조건이라면 콜백 내부에서 직접 `w.Close()`를 호출해야 합니다.

```go
isDirty := true // 저장되지 않은 변경 사항이 있다고 가정

mainWin.SetCloseIntercept(func() {
	if !isDirty {
		mainWin.Close()
		return
	}

	dialog.ShowConfirm(
		"종료 확인",
		"저장하지 않은 변경 사항이 있습니다.\n정말 창을 닫으시겠습니까?",
		func(confirmed bool) {
			if confirmed {
				mainWin.Close()
			}
		},
		mainWin,
	)
})
```

> **참고**: `dialog.ShowConfirm`은 9장에서 자세히 다루겠지만, 마지막 인자로 부모 창(`mainWin`)을 넘기면 해당 창 위에 모달(Modal) 형태로 깔끔하게 표시됩니다.

### `SetCloseIntercept` vs `SetOnClosed`

두 메서드는 이름과 시점이 비슷해 보이지만 역할이 완전히 다릅니다.

- **`SetCloseIntercept(func())`**: 창이 닫히기 **직전**에 닫기 요청을 **가로챕니다**. 콜백에서 `w.Close()`를 부르지 않으면 창은 닫히지 않고 계속 열려 있습니다.
- **`SetOnClosed(func())`**: 창이 이미 닫힌 **직후**에 호출됩니다. 닫기를 취소할 수는 없으며, `settingsWin = nil`처럼 후처리 정리 작업에 사용합니다.

## 3.5 `Lifecycle`: 앱 생명주기 훅

`myApp.Lifecycle()`은 앱 전체의 상태 변화를 감지하는 4가지 훅(Hook)을 제공합니다.

| 훅 메서드 | 호출 시점 | 대표적인 활용 |
| :--- | :--- | :--- |
| `SetOnStarted(func())` | 이벤트 루프가 시작되어 앱이 실행 준비를 마친 직후 | 백그라운드 워커 시작, 초기 데이터 로딩, 로그 기록 |
| `SetOnStopped(func())` | 모든 창이 닫히고 이벤트 루프가 종료되기 직전 | DB 연결 종료, 설정 파일 플러시, 임시 파일 삭제 |
| `SetOnEnteredForeground(func())` | 앱이 화면 전면에 활성화될 때 (모바일 중심) | 일시 정지했던 타이머/폴링 재개 |
| `SetOnExitedForeground(func())` | 앱이 백그라운드로 전환될 때 (모바일 중심) | 배터리 절약을 위해 애니메이션/통신 일시 정지 |

```go
lc := myApp.Lifecycle()

lc.SetOnStarted(func() {
	log.Println("[Lifecycle] 앱이 시작되었습니다.")
})

lc.SetOnStopped(func() {
	log.Println("[Lifecycle] 앱이 종료됩니다. 리소스를 정리합니다.")
})

lc.SetOnEnteredForeground(func() {
	log.Println("[Lifecycle] 앱이 포그라운드로 전환되었습니다.")
})

lc.SetOnExitedForeground(func() {
	log.Println("[Lifecycle] 앱이 백그라운드로 이동했습니다.")
})
```

> **참고**: 데스크톱 환경에서는 `SetOnStarted`와 `SetOnStopped`가 주로 사용되며, `SetOnEnteredForeground` / `SetOnExitedForeground`는 주로 Android/iOS 모바일 환경이나 일부 데스크톱 포커스 전환에서 호출됩니다.

### `SetOnStopped` 사용 시 주의점

`main()` 함수에서 `mainWin.ShowAndRun()` 호출 **직후**에 `defer`나 정리 코드를 두는 것과 `SetOnStopped`의 차이는 무엇일까요?

`ShowAndRun()`은 OS가 앱을 정상 종료시키면 반환되지만, 모바일 OS나 일부 데스크톱 종료 시그널에서는 `ShowAndRun()` 이후 코드에 도달하기 전에 프로세스가 종료될 수 있습니다. 반면 `SetOnStopped`는 Fyne 드라이버가 종료 절차 안에서 직접 호출하므로, 크로스플랫폼 환경에서 리소스 해제 로직을 넣기에 더 안전합니다.

## 3.6 실전 예제: 생명주기와 다중 창을 갖춘 작업 관리 껍데기 앱

지금까지 배운 `NewWithID`, `SetMaster`, 다중 창 단일 인스턴스 패턴, `SetCloseIntercept`, `Lifecycle` 훅, 데스크톱 알림을 하나로 묶은 완전한 예제를 작성해 봅시다.

```go
package main

import (
	"fmt"
	"log"
	"time"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/dialog"
	"fyne.io/fyne/v2/widget"
)

func main() {
	// 1. 고유 ID로 앱 생성
	myApp := app.NewWithID("com.example.lifecycle-demo")

	// 2. 생명주기 훅 등록
	setupLifecycle(myApp)

	// 3. 메인 창 생성 및 마스터 지정
	mainWin := myApp.NewWindow("생명주기 및 다중 창 예제")
	mainWin.Resize(fyne.NewSize(460, 260))
	mainWin.CenterOnScreen()
	mainWin.SetMaster()

	// 상태 변수
	hasUnsavedWork := false
	statusLabel := widget.NewLabel("상태: 모든 변경 사항이 저장되었습니다.")

	// 보조 창 참조 (중복 열림 방지)
	var helpWin fyne.Window

	// 저장되지 않은 변경 사항 토글 버튼
	toggleBtn := widget.NewButton("편집 상태 전환 (저장됨 ↔ 미저장)", func() {
		hasUnsavedWork = !hasUnsavedWork
		if hasUnsavedWork {
			mainWin.SetTitle("* 생명주기 및 다중 창 예제 (미저장)")
			statusLabel.SetText("상태: 저장되지 않은 작업이 있습니다.")
		} else {
			mainWin.SetTitle("생명주기 및 다중 창 예제")
			statusLabel.SetText("상태: 모든 변경 사항이 저장되었습니다.")
		}
	})

	// 보조 창 열기 버튼
	helpBtn := widget.NewButton("도움말 창 열기", func() {
		if helpWin != nil {
			helpWin.RequestFocus()
			helpWin.Show()
			return
		}

		helpWin = myApp.NewWindow("도움말")
		helpWin.Resize(fyne.NewSize(320, 180))
		helpWin.SetFixedSize(true)

		closeHelpBtn := widget.NewButton("닫기", func() {
			helpWin.Close()
		})
		helpWin.SetContent(container.NewVBox(
			widget.NewLabel("이 창은 보조 창(Sub-window)입니다."),
			widget.NewLabel("메인 창을 닫으면 함께 종료됩니다."),
			closeHelpBtn,
		))
		helpWin.SetOnClosed(func() {
			log.Println("도움말 창이 닫혔습니다.")
			helpWin = nil
		})
		helpWin.Show()
	})

	// 알림 보내기 버튼
	notifyBtn := widget.NewButton("데스크톱 알림 보내기", func() {
		msg := fmt.Sprintf("현재 시각: %s", time.Now().Format("15:04:05"))
		myApp.SendNotification(fyne.NewNotification("Fyne 알림", msg))
	})

	// 닫기 가로채기 설정
	mainWin.SetCloseIntercept(func() {
		if !hasUnsavedWork {
			mainWin.Close()
			return
		}

		dialog.ShowConfirm(
			"종료 확인",
			"저장하지 않은 작업이 있습니다.\n그래도 앱을 종료하시겠습니까?",
			func(ok bool) {
				if ok {
					mainWin.Close()
				}
			},
			mainWin,
		)
	})

	// 레이아웃 구성 및 실행
	content := container.NewVBox(
		widget.NewLabel("App, Window, Lifecycle 동작을 직접 테스트해 보세요."),
		statusLabel,
		toggleBtn,
		container.NewHBox(helpBtn, notifyBtn),
	)

	mainWin.SetContent(content)
	mainWin.ShowAndRun()
}

func setupLifecycle(a fyne.App) {
	lc := a.Lifecycle()

	lc.SetOnStarted(func() {
		log.Println("[Lifecycle] Started: 앱 초기화 완료")
	})
	lc.SetOnStopped(func() {
		log.Println("[Lifecycle] Stopped: 리소스 정리 완료")
	})
	lc.SetOnEnteredForeground(func() {
		log.Println("[Lifecycle] EnteredForeground")
	})
	lc.SetOnExitedForeground(func() {
		log.Println("[Lifecycle] ExitedForeground")
	})
}
```

이 코드를 실행해 보고 다음 시나리오를 직접 테스트해 보세요.

1. 터미널에 `[Lifecycle] Started` 로그가 출력되는지 확인합니다.
2. **도움말 창 열기**를 두 번 연속 눌러 창이 중복으로 생기지 않고 기존 창이 앞으로 오는지 확인합니다.
3. **편집 상태 전환**을 눌러 제목에 `*`가 붙은 상태에서 메인 창 X 버튼을 눌러 봅니다. 확인 대화상자가 뜨고 **Cancel**을 누르면 창이 닫히지 않습니다.
4. 다시 닫기(X) 버튼을 눌러 **Confirm**을 선택하면 도움말 창도 함께 닫히며 터미널에 `[Lifecycle] Stopped` 로그가 출력됩니다.

---

## 요약

- 실전 Fyne 앱은 환경설정(`Preferences`)과 저장소(`Storage`) 사용을 위해 `app.New()` 대신 **`app.NewWithID("com.example.app")`**로 생성합니다.
- 메인 창에서는 **`ShowAndRun()`**을 단 한 번 호출하고, 보조 창은 **`Show()`**로 엽니다.
- 메인 창에 **`SetMaster()`**를 지정하면 메인 창이 닫힐 때 열려 있던 모든 보조 창과 함께 앱이 깔끔하게 종료됩니다.
- **`SetCloseIntercept()`**는 창 닫기 요청을 가로채 저장 확인 대화상자를 띄울 수 있게 하며, 실제 종료 시에는 콜백 내부에서 `w.Close()`를 직접 호출해야 합니다. **`SetOnClosed()`**는 이미 닫힌 직후의 정리 작업용입니다.
- **`myApp.Lifecycle()`**의 `SetOnStarted`, `SetOnStopped`, `SetOnEnteredForeground`, `SetOnExitedForeground` 훅으로 앱 시작·종료 시점의 리소스 관리를 안전하게 처리할 수 있습니다.

## 연습문제

1. **개념 비교**: `app.New()`와 `app.NewWithID()`의 차이점을 설명하고, 어떤 기능을 사용할 때 `NewWithID()`가 반드시 필요한지 적어 보세요.
2. **버그 찾기**: 보조 창을 여는 버튼 콜백 안에서 `subWin.Show()` 대신 `subWin.ShowAndRun()`을 호출했을 때 발생할 수 있는 문제를 설명해 보세요.
3. **다중 창 실습**: 3.6절 예제에 **"정보(About)"** 창을 여는 버튼을 추가해 보세요. 정보 창은 크기 고정(`SetFixedSize(true)`), 화면 중앙 배치(`CenterOnScreen()`), 중복 열림 방지 패턴이 모두 적용되어야 합니다.
4. **종료 가로채기 응용**: `SetCloseIntercept`를 사용해 메인 창의 닫기(X) 버튼을 눌러도 앱이 종료되지 않고 대신 `Hide()` 처리되어 숨겨지는 창(나중에 다시 띄우는 트레이 앱의 기초 패턴)을 구상하고 핵심 코드를 작성해 보세요.
5. **생명주기 활용**: 앱이 시작될 때 `app_start.log` 파일에 시작 시각을 기록하고, 종료될 때 종료 시각을 기록하도록 `setupLifecycle` 함수를 확장해 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. 기본 위젯과 이벤트 콜백 ▶](ch04-기본위젯과이벤트콜백.md)
