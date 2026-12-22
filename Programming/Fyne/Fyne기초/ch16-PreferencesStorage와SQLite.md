# 16장. Preferences, Storage와 SQLite 연동

📖 [◀ 이전: 15장. 고루틴 동시성과 UI 스레드 안전성](ch15-고루틴동시성과UI안전성.md) | [목차](00-목차.md) | [다음: 17장. 테스트, 크로스 컴파일과 패키징 ▶](ch17-테스트크로스컴파일과패키징.md)

---

실무에서 사용하는 데스크톱·모바일 앱은 사용자가 설정한 값이나 작업 데이터를 프로그램 종료 후에도 유지해야 합니다. 창을 닫았다가 다시 열었을 때 테마 설정, 최근 연 파일 목록, 작성 중인 메모, 서버에서 내려받은 캐시 데이터가 그대로 남아 있어야 비로소 완성도 있는 애플리케이션이 됩니다.

이 장에서는 Fyne이 기본 제공하는 경량 저장소인 `app.Preferences()`와 `app.Storage()`를 시작으로, 구조체 기반 JSON 설정 파일 관리, 외부 REST API를 연동하는 HTTP 클라이언트 패턴, 그리고 대용량·관계형 데이터를 안정적으로 다루기 위한 SQLite 연동 방법까지 단계별로 살펴봅니다.

---

## 16.1 저장소 선택 기준: 언제 무엇을 쓸까?

Fyne 앱에서 데이터를 영구 저장하는 방법은 크게 네 가지로 나뉩니다. 각 방식은 적합한 데이터 크기와 복잡도가 다르므로, 앱의 요구사항에 맞춰 올바른 도구를 선택하는 것이 중요합니다.

| 저장 방식 | 적합한 데이터 | 장점 | 주의사항 |
| :--- | :--- | :--- | :--- |
| `app.Preferences()` | 테마, 글꼴 크기, 최근 경로 등 단순 키-값 설정 | 별도 파일 경로 계산 불필요, OS별 표준 위치 자동 저장 | 대량 데이터나 복잡한 관계형 조회에는 부적합 |
| `app.Storage()` | 앱 내부 캐시, 첨부 파일, JSON/바이너리 문서 | 모바일·샌드박스 환경에서도 일관된 URI 기반 접근 | 경로 조작과 디렉터리 생성에 주의 필요 |
| JSON 파일 (`encoding/json`) | 중첩 구조가 있는 설정 프로필, 단일 문서 백업 | 사람이 직접 읽고 편집 가능, Go 표준 라이브러리만 사용 | 동시 쓰기 충돌 방지 및 원자적 저장 처리 필요 |
| SQLite (`database/sql`) | 검색·정렬·필터가 필요한 수천~수십만 건 레코드 | 트랜잭션, 인덱스, SQL 쿼리 지원 | CGO 드라이버(`mattn/go-sqlite3`) vs 순수 Go(`modernc.org/sqlite`) 선택 필요 |

> **참고**: `app.Preferences()`와 `app.Storage()`를 사용하려면 반드시 `app.New()` 대신 고유한 애플리케이션 ID를 지정하는 **`app.NewWithID("com.example.myapp")`** 를 호출해야 합니다. ID가 없으면 Fyne이 저장 경로를 결정하지 못해 실행 시 오류 로그를 출력하거나 데이터가 저장되지 않습니다.

---

## 16.2 `app.Preferences()`로 사용자 설정 관리하기

`fyne.Preferences` 인터페이스는 문자열, 정수, 실수, 불리언 및 각각의 슬라이스를 키-값 형태로 저장하고 읽어 오는 메서드를 제공합니다. 또한 기본값을 함께 지정하는 `*WithFallback` 계열 메서드가 있어 앱을 처음 실행할 때 별도의 초기화 코드를 작성하지 않아도 안전합니다.

### 주요 메서드 요약

| 자료형 | 읽기 | 기본값 포함 읽기 | 쓰기 |
| :--- | :--- | :--- | :--- |
| `string` | `String(key)` | `StringWithFallback(key, def)` | `SetString(key, value)` |
| `int` | `Int(key)` | `IntWithFallback(key, def)` | `SetInt(key, value)` |
| `float64` | `Float(key)` | `FloatWithFallback(key, def)` | `SetFloat(key, value)` |
| `bool` | `Bool(key)` | `BoolWithFallback(key, def)` | `SetBool(key, value)` |
| `[]string` | `StringList(key)` | `StringListWithFallback(key, def)` | `SetStringList(key, value)` |

### 예제: 환경 설정 저장 및 복원 앱

다음 예제는 글꼴 크기, 자동 저장 여부, 기본 작업자 이름을 `Preferences`에 저장하고 앱 재실행 시 그대로 복원하는 프로그램입니다.

```go
package main

import (
	"fmt"
	"strconv"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

const (
	prefUserName = "user.name"
	prefFontSize = "editor.fontSize"
	prefAutoSave = "editor.autoSave"
	prefTheme    = "ui.theme"
)

func main() {
	a := app.NewWithID("com.example.prefsdemo")
	w := a.NewWindow("Preferences 설정 예제")
	w.Resize(fyne.NewSize(420, 320))

	prefs := a.Preferences()

	// 기본값(Fallback)과 함께 이전 설정 복원
	nameEntry := widget.NewEntry()
	nameEntry.SetPlaceHolder("이름을 입력하세요")
	nameEntry.SetText(prefs.StringWithFallback(prefUserName, "홍길동"))

	fontSlider := widget.NewSlider(10, 28)
	fontSlider.Step = 1
	fontSlider.SetValue(prefs.FloatWithFallback(prefFontSize, 14))
	fontLabel := widget.NewLabel(fmt.Sprintf("글꼴 크기: %.0fpt", fontSlider.Value))
	fontSlider.OnChanged = func(v float64) {
		fontLabel.SetText(fmt.Sprintf("글꼴 크기: %.0fpt", v))
	}

	autoSaveCheck := widget.NewCheck("자동 저장 사용", nil)
	autoSaveCheck.SetChecked(prefs.BoolWithFallback(prefAutoSave, true))

	themeSelect := widget.NewSelect([]string{"system", "light", "dark"}, nil)
	themeSelect.SetSelected(prefs.StringWithFallback(prefTheme, "system"))

	statusLabel := widget.NewLabel("설정을 변경한 뒤 저장 버튼을 눌러보세요.")

	saveBtn := widget.NewButton("설정 저장", func() {
		prefs.SetString(prefUserName, nameEntry.Text)
		prefs.SetFloat(prefFontSize, fontSlider.Value)
		prefs.SetBool(prefAutoSave, autoSaveCheck.Checked)
		prefs.SetString(prefTheme, themeSelect.Selected)
		statusLabel.SetText("저장 완료! 앱을 재실행해도 값이 유지됩니다.")
	})
	saveBtn.Importance = widget.HighImportance

	resetBtn := widget.NewButton("기본값 복원", func() {
		prefs.RemoveValue(prefUserName)
		prefs.RemoveValue(prefFontSize)
		prefs.RemoveValue(prefAutoSave)
		prefs.RemoveValue(prefTheme)

		nameEntry.SetText("홍길동")
		fontSlider.SetValue(14)
		autoSaveCheck.SetChecked(true)
		themeSelect.SetSelected("system")
		statusLabel.SetText("기본값으로 초기화되었습니다. (현재 크기: " + strconv.Itoa(14) + "pt)")
	})

	form := container.NewVBox(
		widget.NewLabelWithStyle("사용자 환경 설정", fyne.TextAlignLeading, fyne.TextStyle{Bold: true}),
		widget.NewLabel("작업자 이름"),
		nameEntry,
		fontLabel,
		fontSlider,
		autoSaveCheck,
		widget.NewLabel("테마 모드"),
		themeSelect,
		container.NewHBox(saveBtn, resetBtn),
		statusLabel,
	)

	w.SetContent(container.NewPadded(form))
	w.ShowAndRun()
}
```

### 실무 팁: 키 이름 규칙과 데이터 바인딩 연동

- **키 네임스페이스**: `"editor.fontSize"`, `"network.timeoutSec"`처럼 점(`.`)으로 계층을 구분하면 설정 항목이 늘어나도 충돌하지 않고 관리하기 편합니다.
- **설정 바인딩**: 11장에서 배운 `binding.BindPreferenceString(key, prefs)` 같은 함수를 사용하면 위젯과 `Preferences`가 자동으로 동기화되어 저장 버튼을 따로 두지 않고도 즉시 반영할 수 있습니다.
- **비밀번호 저장 금지**: Fyne의 `Preferences`는 기본적으로 평문 JSON 파일로 저장됩니다. API 토큰이나 비밀번호는 OS 키체인(`go-keyring` 등)을 사용하는 것이 안전합니다.

---

## 16.3 `app.Storage()`로 앱 전용 파일 다루기

단순 키-값으로 담기 어려운 문서, 캐시 파일, JSON 프로필은 `app.Storage()`를 통해 관리할 수 있습니다. `fyne.Storage`는 데스크톱과 모바일(iOS/Android)의 파일 시스템 차이를 추상화하여 **앱 전용 루트 디렉터리(`RootURI()`)** 아래에 안전하게 파일을 생성·열기·삭제하도록 돕습니다.

### `app.Storage()` 기본 API

- `s.RootURI()` : 앱 전용 저장소의 루트 `fyne.URI`를 반환합니다.
- `s.Create(name string) (fyne.URIWriteCloser, error)` : 루트 아래에 새 파일을 생성하고 쓰기 스트림을 엽니다.
- `s.Open(name string) (fyne.URIReadCloser, error)` : 기존 파일을 읽기 스트림으로 엽니다.
- `s.Save(name string)` / `s.Remove(name string)` / `s.List() []string` : 파일 삭제 및 목록 조회를 수행합니다.

### 예제: JSON 설정 프로필 저장과 불러오기

구조체로 표현된 복잡한 설정(예: 최근 연 파일 목록, 단축키 매핑, 서버 주소)은 `encoding/json`과 `app.Storage()`를 조합해 깔끔하게 직렬화할 수 있습니다.

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"os"
	"time"

	"fyne.io/fyne/v2"
)

const profileFileName = "profile.json"

type AppProfile struct {
	ServerURL   string    `json:"server_url"`
	TimeoutSec  int       `json:"timeout_sec"`
	RecentFiles []string  `json:"recent_files"`
	UpdatedAt   time.Time `json:"updated_at"`
}

func DefaultProfile() AppProfile {
	return AppProfile{
		ServerURL:   "https://api.example.com/v1",
		TimeoutSec:  10,
		RecentFiles: []string{},
		UpdatedAt:   time.Now(),
	}
}

func SaveProfile(a fyne.App, p AppProfile) error {
	p.UpdatedAt = time.Now()
	data, err := json.MarshalIndent(p, "", "  ")
	if err != nil {
		return fmt.Errorf("프로필 JSON 직렬화 실패: %w", err)
	}

	w, err := a.Storage().Create(profileFileName)
	if err != nil {
		return fmt.Errorf("저장소 파일 생성 실패: %w", err)
	}
	defer w.Close()

	if _, err := w.Write(data); err != nil {
		return fmt.Errorf("프로필 쓰기 실패: %w", err)
	}
	return nil
}

func LoadProfile(a fyne.App) (AppProfile, error) {
	r, err := a.Storage().Open(profileFileName)
	if err != nil {
		if errors.Is(err, os.ErrNotExist) {
			return DefaultProfile(), nil
		}
		return AppProfile{}, fmt.Errorf("저장소 파일 열기 실패: %w", err)
	}
	defer r.Close()

	raw, err := io.ReadAll(r)
	if err != nil {
		return AppProfile{}, fmt.Errorf("프로필 읽기 실패: %w", err)
	}

	var p AppProfile
	if err := json.Unmarshal(raw, &p); err != nil {
		return AppProfile{}, fmt.Errorf("프로필 JSON 파싱 실패: %w", err)
	}
	return p, nil
}
```

> **주의**: `os.WriteFile`이나 `a.Storage().Create()`로 파일에 직접 덮어쓰는 도중 프로세스가 강제 종료되면 파일이 손상될 수 있습니다. 중요한 문서 파일은 임시 파일(`.tmp`)에 먼저 기록하고 플러시한 뒤 `os.Rename`으로 교체하는 **원자적 저장(Atomic Write)** 패턴을 적용하면 훨씬 안전합니다.

---

## 16.4 HTTP API 클라이언트와 비동기 UI 갱신

데스크톱 앱에서 외부 REST API를 호출할 때는 네트워크 지연으로 UI가 멈추지 않도록 반드시 **고루틴(Goroutine)** 에서 요청을 수행하고, 응답을 받은 뒤 **`fyne.Do()`** 로 위젯 상태를 갱신해야 합니다.

### 핵심 원칙

1. `http.Client`에 항상 `Timeout`을 지정해 무한 대기를 방지합니다.
2. `http.NewRequestWithContext(ctx, ...)`를 사용해 창을 닫거나 사용자가 취소 버튼을 눌렀을 때 진행 중인 요청을 즉시 중단합니다.
3. UI 위젯 업데이트는 `fyne.Do(func() { ... })` 안에서만 수행합니다.

### 예제: REST API 데이터 조회 화면

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"time"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

type TodoItem struct {
	UserID    int    `json:"userId"`
	ID        int    `json:"id"`
	Title     string `json:"title"`
	Completed bool   `json:"completed"`
}

func fetchTodos(ctx context.Context, limit int) ([]TodoItem, error) {
	client := &http.Client{Timeout: 8 * time.Second}
	url := fmt.Sprintf("https://jsonplaceholder.typicode.com/todos?_limit=%d", limit)

	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
	if err != nil {
		return nil, err
	}

	resp, err := client.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("예상하지 못한 응답 코드: %d", resp.StatusCode)
	}

	var items []TodoItem
	if err := json.NewDecoder(resp.Body).Decode(&items); err != nil {
		return nil, err
	}
	return items, nil
}

func main() {
	a := app.NewWithID("com.example.httpdemo")
	w := a.NewWindow("HTTP API 연동 예제")
	w.Resize(fyne.NewSize(520, 400))

	var items []TodoItem
	status := widget.NewLabel("불러오기 버튼을 눌러 API를 호출하세요.")
	progress := widget.NewProgressBarInfinite()
	progress.Hide()

	list := widget.NewList(
		func() int { return len(items) },
		func() fyne.CanvasObject { return widget.NewLabel("템플릿") },
		func(id widget.ListItemID, obj fyne.CanvasObject) {
			it := items[id]
			mark := "[ ]"
			if it.Completed {
				mark = "[x]"
			}
			obj.(*widget.Label).SetText(fmt.Sprintf("%s #%d %s", mark, it.ID, it.Title))
		},
	)

	var fetchBtn *widget.Button
	fetchBtn = widget.NewButton("할 일 목록 불러오기", func() {
		fetchBtn.Disable()
		progress.Show()
		status.SetText("서버에서 데이터를 불러오는 중...")

		go func() {
			ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
			defer cancel()

			result, err := fetchTodos(ctx, 15)
			fyne.Do(func() {
				fetchBtn.Enable()
				progress.Hide()
				if err != nil {
					status.SetText("오류 발생: " + err.Error())
					return
				}
				items = result
				list.Refresh()
				status.SetText(fmt.Sprintf("총 %d건의 데이터를 불러왔습니다.", len(items)))
			})
		}()
	})

	top := container.NewVBox(fetchBtn, progress, status)
	w.SetContent(container.NewBorder(top, nil, nil, nil, container.NewPadded(list)))
	w.ShowAndRun()
}
```

> **참고**: Fyne v2.6 이전 버전을 사용 중이라면 `fyne.Do(...)` 대신 `fyne.CurrentApp().Driver()`의 동작이나 데이터 바인딩(`binding`)을 활용했습니다. v2.6 이상에서는 고루틴에서 UI를 갱신할 때 **`fyne.Do`** 를 사용하는 것이 공식 표준입니다.

---

## 16.5 SQLite 연동: 순수 Go 드라이버 활용

메모, 가계부, 로그, 고객 목록처럼 조건 검색·정렬·수정·삭제(CRUD)가 빈번한 앱은 SQLite 데이터베이스가 최적의 선택입니다. Fyne은 이미 CGO를 사용하지만, Windows 환경에서 크로스 컴파일을 단순화하고 싶다면 순수 Go 구현인 **`modernc.org/sqlite`** 드라이버를 권장합니다.

```bash
go get modernc.org/sqlite
```

### 저장소 경로와 DB 연결

`app.Storage().RootURI().Path()`를 사용하면 OS별 앱 전용 디렉터리에 SQLite 파일(`notes.db`)을 생성할 수 있습니다. Windows, macOS, Linux 어디서나 현재 사용자 권한으로 쓰기 가능한 위치입니다.

```go
package main

import (
	"database/sql"
	"fmt"
	"os"
	"path/filepath"

	"fyne.io/fyne/v2"
	_ "modernc.org/sqlite"
)

type Memo struct {
	ID      int64
	Title   string
	Content string
}

type MemoRepo struct {
	db *sql.DB
}

func OpenMemoRepo(a fyne.App) (*MemoRepo, error) {
	dir := a.Storage().RootURI().Path()
	if err := os.MkdirAll(dir, 0o755); err != nil {
		return nil, fmt.Errorf("저장소 디렉터리 생성 실패: %w", err)
	}

	dbPath := filepath.Join(dir, "memos.db")
	db, err := sql.Open("sqlite", dbPath)
	if err != nil {
		return nil, fmt.Errorf("SQLite 열기 실패: %w", err)
	}
	db.SetMaxOpenConns(1) // SQLite 잠금 충돌 방지

	schema := `
	CREATE TABLE IF NOT EXISTS memos (
		id INTEGER PRIMARY KEY AUTOINCREMENT,
		title TEXT NOT NULL,
		content TEXT NOT NULL,
		created_at DATETIME DEFAULT CURRENT_TIMESTAMP
	);`
	if _, err := db.Exec(schema); err != nil {
		db.Close()
		return nil, fmt.Errorf("테이블 초기화 실패: %w", err)
	}
	return &MemoRepo{db: db}, nil
}

func (r *MemoRepo) Close() error {
	return r.db.Close()
}

func (r *MemoRepo) Add(title, content string) (int64, error) {
	res, err := r.db.Exec(
		`INSERT INTO memos (title, content) VALUES (?, ?)`,
		title, content,
	)
	if err != nil {
		return 0, err
	}
	return res.LastInsertId()
}

func (r *MemoRepo) List(keyword string) ([]Memo, error) {
	query := `SELECT id, title, content FROM memos WHERE title LIKE ? ORDER BY id DESC`
	rows, err := r.db.Query(query, "%"+keyword+"%")
	if err != nil {
		return nil, err
	}
	defer rows.Close()

	var result []Memo
	for rows.Next() {
		var m Memo
		if err := rows.Scan(&m.ID, &m.Title, &m.Content); err != nil {
			return nil, err
		}
		result = append(result, m)
	}
	return result, rows.Err()
}

func (r *MemoRepo) Delete(id int64) error {
	_, err := r.db.Exec(`DELETE FROM memos WHERE id = ?`, id)
	return err
}
```

### SQLite 사용 시 자주 겪는 함정

1. **`database is locked` 오류**: 여러 고루틴에서 동시에 쓰기 쿼리를 보내면 SQLite 잠금 오류가 발생합니다. `db.SetMaxOpenConns(1)`을 설정하거나 WAL 모드(`PRAGMA journal_mode=WAL;`)를 활성화해 해결하세요.
2. **DB 연결 미종료**: 앱 종료 시 `defer repo.Close()`로 연결을 정상 종료해야 미반영 WAL 로그가 깔끔하게 정리됩니다.
3. **UI 스레드에서 대량 쿼리 실행**: 수만 건을 조회하는 쿼리는 UI가 잠깐 멈출 수 있으므로 고루틴에서 조회 후 `fyne.Do`로 `widget.List`를 `Refresh()`하세요.

---

## 요약

- **`app.NewWithID()`** 는 `Preferences()`와 `Storage()` 사용의 필수 전제입니다.
- 단순 설정 값은 `Preferences()`의 `*WithFallback` 메서드로 안전하게 읽고, 구조체 프로필은 `encoding/json`과 `Storage()`를 조합해 저장합니다.
- 외부 REST API 호출은 타임아웃과 `context.Context`가 적용된 `http.Client`로 고루틴에서 실행하고, UI 갱신은 반드시 `fyne.Do()` 안에서 수행합니다.
- 검색·정렬·트랜잭션이 필요한 데이터는 순수 Go SQLite 드라이버(`modernc.org/sqlite`)와 `database/sql`로 깔끔하게 관리할 수 있으며, `SetMaxOpenConns(1)`으로 잠금 충돌을 예방합니다.

---

## 연습문제

1. `Preferences`를 이용해 앱을 닫기 직전의 창 크기(`window.width`, `window.height`)를 저장하고, 다음 실행 시 동일한 크기로 `w.Resize()`하는 코드를 작성해 보세요.
2. `SaveProfile` 함수를 수정하여 `profile.json.tmp` 파일에 먼저 쓴 뒤 `os.Rename`으로 교체하는 원자적 저장 방식을 구현해 보세요.
3. 16.4절의 HTTP API 예제를 확장하여 진행 중인 API 요청을 사용자가 중간에 취소할 수 있는 "요청 취소" 버튼을 추가해 보세요.
4. `MemoRepo`에 기존 메모의 제목과 내용을 수정하는 `Update(id int64, title, content string) error` 메서드를 추가하고, SQL 인젝션을 방지하기 위해 플레이스홀더(`?`)를 사용하는지 확인해 보세요.
5. `widget.Entry`의 `OnChanged` 콜백과 `MemoRepo.List(keyword)`를 연결해 검색어를 입력할 때마다 SQLite에서 일치하는 메모 목록만 실시간으로 보여주는 화면을 만들어 보세요.

---

📖 [◀ 이전: 15장. 고루틴 동시성과 UI 스레드 안전성](ch15-고루틴동시성과UI안전성.md) | [목차](00-목차.md) | [다음: 17장. 테스트, 크로스 컴파일과 패키징 ▶](ch17-테스트크로스컴파일과패키징.md)
