# 15장. 고루틴 동시성과 UI 스레드 안전성

📖 [◀ 이전: 14장. 커스텀 위젯 작성하기](ch14-커스텀위젯작성하기.md) | [목차](00-목차.md) | [다음: 16장. Preferences, Storage와 SQLite 연동 ▶](ch16-PreferencesStorage와SQLite.md)

---

Go의 가장 큰 강점 중 하나는 가벼운 고루틴(`go`)과 채널(`chan`)로 동시성 프로그래밍을 손쉽게 작성할 수 있다는 점입니다. 하지만 GUI 앱에서는 **고루틴에서 위젯을 아무렇게나 수정하면 안 된다**는 중요한 규칙이 있습니다.

버튼 클릭 핸들러 안에서 HTTP 요청이나 대용량 파일 읽기를 그대로 수행하면 응답이 올 때까지 창 전체가 얼어붙고, 반대로 백그라운드 고루틴에서 직접 `label.SetText(...)`를 호출하면 화면 깨짐·데이터 레이스(data race)·런타임 오류의 원인이 됩니다. 이 장에서는 Fyne의 메인 스레드 업데이트 원칙, `fyne.Do` / `fyne.DoAndWait`, `context.Context` 기반 작업 취소, `time.Ticker`를 이용한 주기적 UI 갱신 패턴을 체계적으로 다룹니다.

---

## 1. 메인 스레드(UI 스레드) 업데이트 원칙

대부분의 네이티브 GUI 툴킷과 마찬가지로 Fyne은 **메인 스레드(UI/이벤트 루프 스레드)**에서 위젯 트리, 캔버스, OpenGL/GPU 렌더링 컨텍스트를 관리합니다.

### 1.1 Fyne v2.5 이하와 v2.6+의 스레드 안전성 정책

과거 Fyne v2.5 이하에서는 내부 뮤텍스 덕분에 백그라운드 고루틴에서 `label.SetText()` 등을 직접 호출해도 대체로 동작하는 것처럼 보였습니다. 그러나 실제로는 UI 프레임 렌더링과 상태 변경이 엇갈리며 미묘한 데이터 레이스나 깜빡임이 발생할 수 있었습니다.

이를 근본적으로 해결하기 위해 **Fyne v2.6부터는 `fyne.Do` API가 도입되었으며, 백그라운드 고루틴에서 UI를 변경할 때는 반드시 `fyne.Do` 또는 `fyne.DoAndWait`를 통해 메인 스레드에 작업을 전달해야 합니다.**(Fyne v2.5 이하에서 개발 중이더라도, 향후 업그레이드 호환성과 데이터 레이스 방지를 위해 같은 패턴을 지키는 것이 모범 사례입니다.)

### 1.2 `fyne.Do` vs `fyne.DoAndWait` 비교

| 함수 | 동작 방식 | 호출 스레드 대기 여부 | 권장 사용처 |
| --- | --- | --- | --- |
| `fyne.Do(fn)` | `fn`을 메인 스레드 작업 큐에 넣고 즉시 반환 | 대기하지 않음 (비동기) | 진행률 갱신, 로그 추가, 텍스트/상태 변경 등 대부분의 경우 |
| `fyne.DoAndWait(fn)` | `fn`을 메인 스레드에서 실행하고 끝날 때까지 대기 | 완료까지 대기 (동기) | UI에서 값을 읽어와 다음 연산에 써야 할 때, 종료 직전 상태 확정 시 |

> **주의**: `fyne.DoAndWait`는 백그라운드 고루틴에서 호출할 때 유용하지만, 이미 메인 스레드에서 실행 중인 콜백(예: `button.OnTapped`) 내부에서 무심코 호출하면 실행 순서에 따라 지연이나 데드락을 유발할 수 있습니다. UI 이벤트 콜백 안에서는 직접 위젯을 수정하고, `go func() { ... }()`로 분리한 작업 내부에서만 `fyne.Do`를 사용하세요.

---

## 2. 고루틴과 `fyne.Do`로 비동기 작업 처리하기

### 2.1 잘못된 예와 올바른 예

버튼을 눌렀을 때 3초 걸리는 작업(예: API 호출, 파일 변환)을 수행한다고 가정해 봅시다.

```go
// 나쁜 예 1: 메인 스레드를 직접 블로킹 (3초 동안 창이 응답 없음 상태가 됨)
btn := widget.NewButton("작업 시작", func() {
	time.Sleep(3 * time.Second)
	status.SetText("완료!")
})

// 나쁜 예 2: 백그라운드 고루틴에서 위젯을 직접 수정 (스레드 안전하지 않음)
btn := widget.NewButton("작업 시작", func() {
	go func() {
		time.Sleep(3 * time.Second)
		status.SetText("완료!") // 데이터 레이스 위험!
	}()
})

// 좋은 예: 무거운 작업은 고루틴에서, UI 갱신만 fyne.Do로 메인 스레드에 전달
btn := widget.NewButton("작업 시작", func() {
	btn.Disable()
	status.SetText("작업 중...")
	go func() {
		time.Sleep(3 * time.Second)
		fyne.Do(func() {
			status.SetText("완료!")
			btn.Enable()
		})
	}()
})
```

좋은 예에서는 버튼 중복 클릭을 막기 위해 시작 시 `btn.Disable()`을 호출하고, 작업이 끝난 뒤 `fyne.Do` 블록 안에서 `status.SetText`와 `btn.Enable()`을 한꺼번에 처리했습니다.

### 2.2 실전 예제: 비동기 파일 다운로드 시뮬레이터

다음 예제는 진행률을 `ProgressBar`와 `Label`에 실시간으로 표시하며, 완료되면 `dialog.ShowInformation`을 띄우는 완전한 코드입니다. `dialog.ShowInformation`과 `dialog.ShowError` 역시 UI 요소를 생성하므로 백그라운드에서 호출할 때는 반드시 `fyne.Do` 내부에 두어야 합니다.

```go
package main

import (
	"fmt"
	"time"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/dialog"
	"fyne.io/fyne/v2/widget"
)

func main() {
	a := app.New()
	w := a.NewWindow("비동기 다운로드")

	status := widget.NewLabel("대기 중")
	bar := widget.NewProgressBar()

	var startBtn *widget.Button
	startBtn = widget.NewButton("다운로드 시작", func() {
		startBtn.Disable()
		bar.SetValue(0)
		status.SetText("연결 중...")

		go func() {
			const totalSteps = 20
			for i := 1; i <= totalSteps; i++ {
				time.Sleep(150 * time.Millisecond)
				progress := float64(i) / float64(totalSteps)

				fyne.Do(func() {
					bar.SetValue(progress)
					status.SetText(fmt.Sprintf("다운로드 중... %.0f%%", progress*100))
				})
			}

			fyne.Do(func() {
				status.SetText("다운로드 완료")
				startBtn.Enable()
				dialog.ShowInformation("완료", "파일을 성공적으로 받았습니다.", w)
			})
		}()
	})

	w.SetContent(container.NewVBox(status, bar, startBtn))
	w.Resize(fyne.NewSize(360, 150))
	w.ShowAndRun()
}
```

> **디버깅 팁**: 개발 중에는 `go run -race .` 명령으로 앱을 실행해 보세요. 고루틴과 메인 스레드 사이에서 보호되지 않은 공유 변수 접근이 있으면 Go 레이스 디텍터가 정확한 파일명과 줄 번호를 알려 줍니다.

---

## 3. `context.Context`로 작업 취소 및 생명주기 관리

비동기 작업은 반드시 **취소할 수 있어야** 합니다. 사용자가 "취소" 버튼을 누르거나 창을 닫았는데도 고루틴이 계속 돌고 있다면 불필요한 네트워크/CPU 자원 낭비와 **고루틴 누수(goroutine leak)**가 발생합니다.

Go 표준 라이브러리의 `context.WithCancel`(또는 `context.WithTimeout`)을 사용하면 이 문제를 깔끔하게 해결할 수 있습니다.

```go
package main

import (
	"context"
	"fmt"
	"time"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

func main() {
	a := app.New()
	w := a.NewWindow("Context 취소 예제")

	status := widget.NewLabel("준비됨")
	bar := widget.NewProgressBar()

	var cancel context.CancelFunc
	var startBtn, cancelBtn *widget.Button

	startBtn = widget.NewButton("작업 시작", func() {
		ctx, c := context.WithCancel(context.Background())
		cancel = c

		startBtn.Disable()
		cancelBtn.Enable()
		bar.SetValue(0)
		status.SetText("진행 중...")

		go func() {
			defer func() {
				c() // 리소스 해제 (항상 호출)
			}()

			const steps = 40
			for i := 1; i <= steps; i++ {
				select {
				case <-ctx.Done():
					fyne.Do(func() {
						status.SetText("사용자에 의해 취소됨")
						startBtn.Enable()
						cancelBtn.Disable()
					})
					return
				case <-time.After(150 * time.Millisecond):
					p := float64(i) / float64(steps)
					fyne.Do(func() {
						bar.SetValue(p)
						status.SetText(fmt.Sprintf("처리 중: %d / %d", i, steps))
					})
				}
			}

			fyne.Do(func() {
				status.SetText("모든 작업 완료!")
				startBtn.Enable()
				cancelBtn.Disable()
			})
		}()
	})

	cancelBtn = widget.NewButton("취소", func() {
		if cancel != nil {
			cancel()
		}
	})
	cancelBtn.Disable()

	// 창이 닫힐 때 실행 중인 작업도 함께 정리
	w.SetCloseIntercept(func() {
		if cancel != nil {
			cancel()
		}
		w.Close()
	})

	buttons := container.NewHBox(startBtn, cancelBtn)
	w.SetContent(container.NewVBox(status, bar, buttons))
	w.Resize(fyne.NewSize(360, 150))
	w.ShowAndRun()
}
```

이 코드에서 핵심은 세 가지입니다.

1. `select` 문으로 `<-ctx.Done()`을 매 반복마다 확인해 취소 신호에 즉시 반응합니다.
2. 작업이 정상 종료되든 취소되든 `defer c()`로 컨텍스트 리소스를 반드시 해제합니다.
3. `w.SetCloseIntercept`를 이용해 창을 닫는 순간에도 실행 중인 백그라운드 작업에 취소 신호를 보냅니다.

---

## 4. `time.Ticker`와 주기적 UI 갱신

시계, 서버 상태 폴링, 시스템 메모리 모니터처럼 일정 주기로 화면을 갱신해야 할 때는 `time.NewTicker`와 `context.Context`를 조합합니다.

다음 예제는 Go 런타임의 `runtime.ReadMemStats`를 1초마다 읽어 현재 메모리 할당량(`Alloc`)과 활성 고루틴 수(`NumGoroutine`)를 실시간으로 표시하는 미니 모니터입니다.

```go
package main

import (
	"context"
	"fmt"
	"runtime"
	"time"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

func main() {
	a := app.New()
	w := a.NewWindow("실시간 런타임 모니터")

	clockLbl := widget.NewLabel("시각: --:--:--")
	memLbl := widget.NewLabel("메모리: - MB")
	goroutineLbl := widget.NewLabel("고루틴: - 개")

	ctx, cancel := context.WithCancel(context.Background())

	updateStats := func() {
		var m runtime.MemStats
		runtime.ReadMemStats(&m)
		now := time.Now().Format("15:04:05")
		allocMB := float64(m.Alloc) / 1024 / 1024
		numG := runtime.NumGoroutine()

		fyne.Do(func() {
			clockLbl.SetText("시각: " + now)
			memLbl.SetText(fmt.Sprintf("메모리(Alloc): %.2f MB", allocMB))
			goroutineLbl.SetText(fmt.Sprintf("활성 고루틴: %d 개", numG))
		})
	}

	go func() {
		ticker := time.NewTicker(1 * time.Second)
		defer ticker.Stop() // 반드시 정지해 누수를 방지!

		updateStats() // 시작 즉시 첫 값 표시
		for {
			select {
			case <-ctx.Done():
				return
			case <-ticker.C:
				updateStats()
			}
		}
	}()

	// 앱/창 종료 시 티커 고루틴을 깔끔히 정지
	w.SetOnClosed(func() {
		cancel()
	})

	w.SetContent(container.NewVBox(
		widget.NewLabelWithStyle("Go 런타임 상태", fyne.TextAlignLeading, fyne.TextStyle{Bold: true}),
		widget.NewSeparator(),
		clockLbl,
		memLbl,
		goroutineLbl,
	))
	w.Resize(fyne.NewSize(300, 170))
	w.ShowAndRun()
}
```

> **참고**: `time.NewTicker`는 `defer ticker.Stop()`을 호출하지 않으면 Go 가비지 컬렉터가 내부 타이머를 회수하지 못해 리소스 누수가 발생합니다. 또한 위 예제처럼 `updateStats()`를 루프 진입 전에 한 번 호출해 두면 앱이 열리자마자 빈 값(`-`) 대신 즉시 실제 데이터를 보여 주어 사용자 경험이 좋아집니다.

---

## 5. 채널(Channel) 워커 패턴과 데이터 바인딩 연계

여러 작업 요청이 연속으로 들어올 때 매번 무제한으로 고루틴을 띄우면 서버나 CPU가 과부하에 걸릴 수 있습니다. 이때는 버퍼가 있는 채널(`chan`)과 단일(또는 고정 개수) 워커 고루틴을 구성하면 처리 순서를 제어하고 UI 코드를 단순화할 수 있습니다.

```go
type jobRequest struct {
	id int
}

type jobResult struct {
	id      int
	summary string
}

func startWorker(ctx context.Context, jobs <-chan jobRequest, onResult func(jobResult)) {
	go func() {
		for {
			select {
			case <-ctx.Done():
				return
			case req := <-jobs:
				// 실제 업무 로직(HTTP 요청, DB 조회 등)
				time.Sleep(500 * time.Millisecond)
				res := jobResult{
					id:      req.id,
					summary: fmt.Sprintf("작업 #%d 처리 완료", req.id),
				}
				fyne.Do(func() {
					onResult(res)
				})
			}
		}
	}()
}
```

또한 11장에서 배운 `binding` 패키지(`binding.String`, `binding.Float` 등)를 함께 쓰는 경우에도 백그라운드 고루틴에서 값을 변경할 때는 **`fyne.Do` 안에서 `data.Set(...)`을 호출하는 습관**을 들이면 리스너로 연결된 모든 위젯의 리프레시가 안전하게 메인 스레드에서 실행됩니다.

---

## 6. 동시성 안전성 체크리스트

실전 앱을 배포하기 전에 아래 항목을 점검해 보세요.

- [ ] 네트워크, 파일 I/O, 무거운 연산은 모두 `go` 고루틴으로 분리했는가?
- [ ] 백그라운드 고루틴에서 위젯, 캔버스, 다이얼로그를 건드릴 때 반드시 `fyne.Do(...)`로 감쌌는가?
- [ ] 장시간 작업마다 `context.Context`를 전달해 버튼 취소 및 창 종료 시 고루틴이 즉시 멈추는가?
- [ ] 모든 `time.NewTicker`에 `defer ticker.Stop()`이 붙어 있는가?
- [ ] 실행 중인 작업의 시작 버튼은 중복 클릭을 막기 위해 `Disable()` 처리하고, 종료·에러·취소 모든 경로에서 다시 `Enable()` 되는가?
- [ ] `go run -race .`로 테스트했을 때 데이터 레이스 경고가 0건인가?

---

## 요약

- Fyne의 UI 위젯과 렌더링은 메인 스레드에서만 갱신해야 하며, 백그라운드 고루틴에서 UI를 변경할 때는 반드시 `fyne.Do(func())`(비동기) 또는 `fyne.DoAndWait(func())`(동기)를 사용합니다.
- `dialog.ShowInformation`, `dialog.ShowError` 같은 대화상자 호출도 UI 작업이므로 백그라운드에서는 `fyne.Do` 내부에서 호출해야 합니다.
- `context.WithCancel`과 `select` 문을 조합하면 사용자 취소 버튼과 창 종료 시점에 고루틴을 안전하게 정리할 수 있습니다.
- `time.NewTicker`로 주기적 UI 갱신을 구현할 때는 `defer ticker.Stop()`과 `ctx.Done()`을 반드시 함께 사용합니다.
- `go run -race .`로 앱을 검증하면 동시성 버그를 사전에 찾아낼 수 있습니다.

---

## 연습문제

1. 본문의 "비동기 다운로드 시뮬레이터"에 **취소 버튼**을 추가하고, `context.WithCancel`을 이용해 다운로드 도중 언제든 중단할 수 있게 확장해 보세요.
2. `context.WithTimeout`을 사용해 2초 안에 끝나지 않으면 자동으로 "시간 초과" 메시지를 `dialog.ShowError`로 띄우는 비동기 작업 예제를 작성해 보세요.
3. 실시간 런타임 모니터 예제에 "일시 정지 / 재개" 버튼을 추가해 `ticker`의 UI 갱신을 켜고 끌 수 있도록 구현해 보세요.
4. `startWorker` 워커 패턴을 완성해, 사용자가 "요청 추가" 버튼을 빠르게 5번 눌러도 작업이 순서대로 하나씩 처리되며 결과가 `widget.Label` 또는 `widget.List`에 누적되도록 만들어 보세요.
5. `go run -race .` 명령으로 고의로 데이터 레이스를 일으키는 코드(`fyne.Do` 없이 고루틴과 UI가 같은 슬라이스를 읽고 쓰는 코드)를 실행해 보고, 레이스 디텍터의 출력을 확인한 뒤 `sync.Mutex`와 `fyne.Do`로 수정해 보세요.

---

📖 [◀ 이전: 14장. 커스텀 위젯 작성하기](ch14-커스텀위젯작성하기.md) | [목차](00-목차.md) | [다음: 16장. Preferences, Storage와 SQLite 연동 ▶](ch16-PreferencesStorage와SQLite.md)
