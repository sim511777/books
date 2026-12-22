# 10장. List, Table, Tree 대량 데이터 위젯

📖 [◀ 이전: 9장. 표준 대화상자와 유효성 검사](ch09-표준대화상자와유효성검사.md) | [목차](00-목차.md) | [다음: 11장. 데이터 바인딩(binding) 시스템 ▶](ch11-데이터바인딩시스템.md)

---

수십 개의 항목을 보여 줄 때는 `container.NewVBox`에 `widget.Label`을 넣어 `container.NewVScroll`로 감싸도 문제가 없습니다. 하지만 로그 10만 줄, 데이터베이스 테이블 5만 행, 파일 시스템 트리처럼 데이터가 커지면 모든 항목에 위젯을 생성하는 방식은 메모리 사용량과 초기 렌더링 시간을 급격히 악화시킵니다.

Fyne은 이 문제를 **콜백 기반 가상화(virtualization)와 셀 재사용(cell reuse)** 으로 해결합니다. `widget.List`, `widget.Table`, `widget.Tree`는 현재 화면에 보이는 영역만큼만 위젯을 생성하고, 스크롤이 일어날 때마다 같은 위젯에 새 데이터를 덮어씌웁니다. 이 장에서는 세 가지 컬렉션 위젯의 API와 실전 패턴, 그리고 셀 재사용 시 자주 겪는 함정을 정리합니다.

---

## 10.1 가상화와 셀 재사용의 원리

컬렉션 위젯은 모두 동일한 3단계 콜백 계약으로 동작합니다.

| 콜백 역할 | 질문 | 호출 시점 |
| :--- | :--- | :--- |
| **개수/구조 콜백** (`Length`, `ChildUIDs`, `IsBranch`) | 데이터가 몇 개인가? 계층 구조는 어떠한가? | 초기 배치 및 `Refresh()` 시 |
| **생성 콜백** (`CreateItem`, `CreateCell`, `CreateNode`) | 빈 템플릿 위젯 하나를 어떻게 만들까? | 화면에 보이는 셀 수만큼만 최초 생성 |
| **갱신 콜백** (`UpdateItem`, `UpdateCell`, `UpdateNode`) | 특정 위치의 데이터를 템플릿 위젯에 어떻게 채울까? | 스크롤, 선택, `Refresh()` 시 반복 호출 |

예를 들어 10,000건의 로그가 있더라도 화면 높이에 18줄만 보인다면, Fyne은 약 18~20개의 위젯 객체만 만들고 재사용합니다. 따라서 데이터가 100배 늘어나도 메모리와 프레임 속도가 거의 일정하게 유지됩니다.

> **주의**: `Create*` 콜백에서는 **데이터를 절대 참조하지 않고 빈 껍데기(템플릿)만 반환**해야 합니다. 실제 텍스트, 아이콘, 색상, 체크 상태는 모두 `Update*` 콜백에서 설정합니다.

---

## 10.2 `widget.List`: 1차원 대량 목록

가장 많이 쓰이는 컬렉션 위젯은 `widget.List`입니다. 다음은 아이콘, 제목, 부제목이 있는 커스텀 셀을 구성하고 항목 선택 이벤트를 연결한 예제입니다.

```go
package main

import (
	"fmt"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/theme"
	"fyne.io/fyne/v2/widget"
)

type TaskItem struct {
	Title string
	Owner string
	Done  bool
}

func main() {
	a := app.New()
	w := a.NewWindow("widget.List 예제")
	w.Resize(fyne.NewSize(520, 420))

	// 샘플 데이터 1,000건 생성
	tasks := make([]TaskItem, 0, 1000)
	for i := 1; i <= 1000; i++ {
		tasks = append(tasks, TaskItem{
			Title: fmt.Sprintf("작업 #%04d - 데이터 동기화 점검", i),
			Owner: fmt.Sprintf("담당자 %d", (i%5)+1),
			Done:  i%4 == 0,
		})
	}

	selectedInfo := widget.NewLabel("목록에서 항목을 선택하세요.")

	list := widget.NewList(
		// 1. 전체 항목 수
		func() int {
			return len(tasks)
		},
		// 2. 빈 템플릿 위젯 생성 (데이터 의존 금지)
		func() fyne.CanvasObject {
			icon := widget.NewIcon(theme.DocumentIcon())
			title := widget.NewLabel("템플릿 제목")
			title.TextStyle.Bold = true
			sub := widget.NewLabel("템플릿 부제목")
			return container.NewBorder(nil, nil, icon, nil, container.NewVBox(title, sub))
		},
		// 3. 재사용되는 템플릿에 실제 데이터 반영
		func(id widget.ListItemID, obj fyne.CanvasObject) {
			task := tasks[id]
			border := obj.(*fyne.Container)
			// NewBorder는 [center, left, ...] 순서로 Objects를 보관하지 않으므로 인덱스 주의
			var icon *widget.Icon
			var textBox *fyne.Container
			for _, child := range border.Objects {
				switch c := child.(type) {
				case *widget.Icon:
					icon = c
				case *fyne.Container:
					textBox = c
				}
			}
			title := textBox.Objects[0].(*widget.Label)
			sub := textBox.Objects[1].(*widget.Label)

			if task.Done {
				icon.SetResource(theme.ConfirmIcon())
				sub.SetText(task.Owner + " · 완료")
			} else {
				icon.SetResource(theme.DocumentIcon())
				sub.SetText(task.Owner + " · 진행 중")
			}
			title.SetText(task.Title)
		},
	)

	list.OnSelected = func(id widget.ListItemID) {
		t := tasks[id]
		selectedInfo.SetText(fmt.Sprintf("선택됨: [%d] %s (%s)", id+1, t.Title, t.Owner))
	}

	toggleBtn := widget.NewButton("맨 아래로 이동", func() {
		list.ScrollToBottom()
	})

	bottomBar := container.NewBorder(nil, nil, nil, toggleBtn, selectedInfo)
	w.SetContent(container.NewBorder(nil, bottomBar, nil, nil, list))
	w.ShowAndRun()
}
```

### 자주 쓰는 `widget.List` 메서드

- `list.Select(id)` / `list.Unselect(id)` / `list.UnselectAll()`: 코드로 선택 상태를 제어합니다.
- `list.ScrollTo(id)` / `list.ScrollToTop()` / `list.ScrollToBottom()`: 특정 위치로 스크롤합니다.
- `list.RefreshItem(id)`: 전체 목록이 아니라 특정 항목 하나만 빠르게 다시 그립니다.
- `list.SetItemHeight(id, height)`: Fyne v2.4+에서 특정 항목의 높이를 개별 지정할 수 있습니다.

---

## 10.3 `widget.Table`: 2차원 표 데이터

스프레드시트, CSV 뷰어, 서버 목록처럼 행(row)과 열(column)이 있는 데이터에는 `widget.Table`이 적합합니다. 위치 정보는 `widget.TableCellID{Row, Col}` 구조체로 전달됩니다.

Fyne v2.4부터 추가된 `widget.NewTableWithHeaders`를 사용하면 고정된 행/열 헤더가 자동으로 만들어지고, 일반 셀과 헤더 셀의 스타일을 손쉽게 분리할 수 있습니다.

```go
package main

import (
	"fmt"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

func main() {
	a := app.New()
	w := a.NewWindow("widget.Table 예제")
	w.Resize(fyne.NewSize(640, 400))

	headers := []string{"ID", "서비스명", "상태", "응답 시간"}
	rows := [][]string{
		{"svc-01", "auth-api", "정상", "12 ms"},
		{"svc-02", "billing-worker", "정상", "28 ms"},
		{"svc-03", "search-index", "지연", "310 ms"},
		{"svc-04", "notify-mailer", "정상", "45 ms"},
		{"svc-05", "media-cdn", "점검", "-"},
	}

	status := widget.NewLabel("셀을 클릭해 상세 정보를 확인하세요.")

	table := widget.NewTableWithHeaders(
		func() (int, int) {
			return len(rows), len(headers)
		},
		func() fyne.CanvasObject {
			return widget.NewLabel("wide placeholder")
		},
		func(id widget.TableCellID, obj fyne.CanvasObject) {
			lbl := obj.(*widget.Label)
			lbl.SetText(rows[id.Row][id.Col])
			if id.Col == 0 || id.Col == 3 {
				lbl.Alignment = fyne.TextAlignTrailing
			} else {
				lbl.Alignment = fyne.TextAlignLeading
			}
		},
	)

	// 헤더 텍스트 커스터마이징
	table.UpdateHeader = func(id widget.TableCellID, obj fyne.CanvasObject) {
		lbl := obj.(*widget.Label)
		lbl.TextStyle.Bold = true
		if id.Row == -1 && id.Col >= 0 {
			lbl.SetText(headers[id.Col])
		} else if id.Col == -1 && id.Row >= 0 {
			lbl.SetText(fmt.Sprintf("%d", id.Row+1))
		}
	}

	// 열 너비 지정
	table.SetColumnWidth(0, 90)
	table.SetColumnWidth(1, 180)
	table.SetColumnWidth(2, 90)
	table.SetColumnWidth(3, 120)

	table.OnSelected = func(id widget.TableCellID) {
		if id.Row < 0 || id.Col < 0 {
			return
		}
		status.SetText(fmt.Sprintf("선택 위치: 행 %d, 열 %d (%s = %s)",
			id.Row+1, id.Col+1, headers[id.Col], rows[id.Row][id.Col]))
	}

	w.SetContent(container.NewBorder(nil, status, nil, nil, table))
	w.ShowAndRun()
}
```

### `Table` 사용 시 실무 팁

- **셀 재사용 시 정렬·스타일 초기화**: 위 코드에서 `id.Col == 0`과 `id.Col == 3`에만 `TextAlignTrailing`을 주고 `else`에서 `TextAlignLeading`을 복원하지 않으면, 스크롤 후 재사용된 셀의 정렬이 섞여 버립니다. 모든 분기에서 상태를 명시적으로 설정하세요.
- **초기 열 너비 계산**: `table`은 `CreateCell`에서 반환한 위젯의 `MinSize`를 기준으로 기본 열 너비를 잡습니다. 긴 문자열이 잘린다면 `SetColumnWidth(col, px)`로 넉넉한 폭을 지정하는 편이 깔끔합니다.
- **고정 헤더**: `NewTableWithHeaders`는 `ShowHeaderRow`와 `ShowHeaderColumn`을 기본으로 `true`로 설정합니다. 행 번호가 필요 없다면 `table.ShowHeaderColumn = false`로 숨길 수 있습니다.

---

## 10.4 `widget.Tree`: 계층형 데이터 표현

폴더 구조, 조직도, 카테고리 메뉴처럼 부모-자식 관계가 있는 데이터에는 `widget.Tree`를 사용합니다. 각 노드는 고유 문자열 ID(`widget.TreeNodeID`, 실제 타입은 `string`)로 식별되며, **루트 노드는 빈 문자열 `""`** 입니다.

```go
package main

import (
	"fmt"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/theme"
	"fyne.io/fyne/v2/widget"
)

func main() {
	a := app.New()
	w := a.NewWindow("widget.Tree 예제")
	w.Resize(fyne.NewSize(500, 380))

	// 인접 리스트로 표현한 프로젝트 트리
	treeData := map[string][]string{
		"":            {"cmd", "internal", "go.mod", "README.md"},
		"cmd":         {"cmd/server", "cmd/cli"},
		"cmd/server":  {"cmd/server/main.go"},
		"cmd/cli":     {"cmd/cli/main.go"},
		"internal":    {"internal/api", "internal/store"},
		"internal/api":   {"internal/api/handler.go"},
		"internal/store": {"internal/store/db.go"},
	}

	labels := map[string]string{
		"cmd":                    "cmd",
		"cmd/server":             "server",
		"cmd/server/main.go":     "main.go",
		"cmd/cli":                "cli",
		"cmd/cli/main.go":        "main.go",
		"internal":               "internal",
		"internal/api":           "api",
		"internal/api/handler.go": "handler.go",
		"internal/store":         "store",
		"internal/store/db.go":   "db.go",
		"go.mod":                 "go.mod",
		"README.md":              "README.md",
	}

	info := widget.NewLabel("노드를 클릭해 경로를 확인하세요.")

	tree := widget.NewTree(
		func(uid widget.TreeNodeID) []widget.TreeNodeID {
			return treeData[uid]
		},
		func(uid widget.TreeNodeID) bool {
			_, ok := treeData[uid]
			return ok
		},
		func(branch bool) fyne.CanvasObject {
			return container.NewHBox(
				widget.NewIcon(theme.FileIcon()),
				widget.NewLabel("노드 템플릿"),
			)
		},
		func(uid widget.TreeNodeID, branch bool, obj fyne.CanvasObject) {
			box := obj.(*fyne.Container)
			icon := box.Objects[0].(*widget.Icon)
			lbl := box.Objects[1].(*widget.Label)

			if branch {
				icon.SetResource(theme.FolderIcon())
			} else {
				icon.SetResource(theme.FileIcon())
			}
			lbl.SetText(labels[uid])
		},
	)

	tree.OnSelected = func(uid widget.TreeNodeID) {
		info.SetText(fmt.Sprintf("선택된 경로: %s", uid))
	}

	expandBtn := widget.NewButton("모두 펼치기", func() { tree.OpenAllBranches() })
	collapseBtn := widget.NewButton("모두 접기", func() { tree.CloseAllBranches() })
	topBar := container.NewHBox(expandBtn, collapseBtn)

	w.SetContent(container.NewBorder(topBar, info, nil, nil, tree))
	w.ShowAndRun()
}
```

### `widget.Tree` 핵심 포인트

- `uid`는 화면에 표시할 이름이 아니라 **전체 트리에서 유일한 식별자**여야 합니다. 예를 들어 `cmd/server/main.go`와 `cmd/cli/main.go`는 표시 이름이 둘 다 `main.go`이지만 UID가 다르므로 충돌하지 않습니다.
- `IsBranch`가 `true`를 반환하는 노드만 펼침/접힘 화살표가 나타납니다.
- `OpenBranch(uid)`, `CloseBranch(uid)`, `OpenAllBranches()`, `CloseAllBranches()`로 펼침 상태를 코드에서 제어할 수 있습니다.

---

## 10.5 셀 재사용 시 자주 하는 실수와 해결책

1. **체크박스·버튼 클로저가 오래된 `id`를 기억하는 문제**
   - `CreateItem` 내부에서 `widget.NewCheck("", func(b bool) { ... })`를 만들면 `id`를 알 수 없습니다.
   - 대신 `UpdateItem(id, obj)`에서 `check.OnChanged = nil`로 잠시 비운 뒤 `check.SetChecked(items[id].Checked)`를 호출하고, 그 다음에 새 `id`를 캡처한 `check.OnChanged`를 할당하세요. 이렇게 해야 무한 루프와 잘못된 인덱스 수정을 모두 막을 수 있습니다.
2. **`UpdateItem`에서 이전 스타일을 지우지 않는 문제**
   - 강조 색상, 굵은 글씨, 아이콘, 숨김 여부(`Show()`/`Hide()`)는 반드시 `if`와 `else` 양쪽 모두에서 명시적으로 지정합니다.
3. **데이터 변경 후 `Refresh()` 누락**
   - 백킹 슬라이스나 맵에 항목을 추가·삭제했다면 `list.Refresh()`, `table.Refresh()`, `tree.Refresh()`를 호출해 가상화 레이어에 변경 사실을 알려야 합니다.

---

## 요약

- `widget.List`, `widget.Table`, `widget.Tree`는 화면에 보이는 만큼만 위젯을 생성하고 스크롤 시 재사용하여 대량 데이터를 가볍게 렌더링합니다.
- 모든 컬렉션 위젯은 **개수/구조 콜백**, **템플릿 생성(`Create*`)**, **데이터 바인딩(`Update*`)** 의 3단계 계약으로 동작합니다.
- `Create*`에서는 데이터를 참조하지 말고, `Update*`에서는 모든 시각 상태(텍스트, 아이콘, 정렬, 체크 상태)를 빠짐없이 덮어써야 합니다.
- `Table`은 `NewTableWithHeaders`와 `TableCellID`를 통해 고정 헤더와 셀 단위 제어를 지원합니다.
- `Tree`는 루트 UID `""`에서 시작하며, 모든 노드의 UID는 트리 전체에서 유일해야 합니다.

## 연습문제

1. **실시간 검색 필터가 있는 `widget.List`**: 문자열 슬라이스 500개에서 상단 `Entry`의 입력값과 일치하는 항목만 필터링된 슬라이스에 담아 `widget.List`에 표시하고, 입력할 때마다 `list.Refresh()`가 호출되도록 구현해 보세요.
2. **체크 가능한 할 일 목록**: `widget.List`의 각 행에 `widget.Check`를 배치하고, 체크 상태를 토글해도 스크롤 시 다른 행의 체크박스가 섞이지 않도록 `UpdateItem`에서 `OnChanged`를 안전하게 재할당해 보세요.
3. **구구단/곱셈표 `widget.Table`**: 19x19 곱셈표를 `widget.NewTableWithHeaders`로 만들고, 선택한 셀의 곱셈식(예: `12 x 17 = 204`)을 하단 레이블에 표시해 보세요.
4. **CSV 데이터 뷰어**: 9장에서 배운 `dialog.NewFileOpen`과 10장의 `widget.Table`을 결합하여 `.csv` 파일을 열고 `encoding/csv`로 파싱한 뒤 표로 보여 주는 뷰어를 작성해 보세요.
5. **로컬 디렉터리 탐색기**: `os.ReadDir`을 활용해 사용자가 지정한 폴더의 하위 디렉터리와 파일을 `widget.Tree`로 탐색하는 간단한 파일 브라우저를 구현해 보세요.

---

📖 [◀ 이전: 9장. 표준 대화상자와 유효성 검사](ch09-표준대화상자와유효성검사.md) | [목차](00-목차.md) | [다음: 11장. 데이터 바인딩(binding) 시스템 ▶](ch11-데이터바인딩시스템.md)
