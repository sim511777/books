# 13장. 설정 저장, JSON과 SQLite 연동

📖 [◀ 이전: 12장. 자산 핸들러(AssetServer)와 로컬 리소스](ch12-AssetServer와로컬리소스.md) | [목차](00-목차.md) | [다음: 14장. 백그라운드 워커와 HTTP/SSE 연동 ▶](ch14-백그라운드워커와HTTP연동.md)

---

데스크톱 애플리케이션은 창을 닫았다가 다시 열어도 사용자의 환경 설정, 최근 작업 목록, 메모, 히스토리 같은 데이터가 그대로 남아 있어야 합니다. 웹 앱이라면 서버 DB나 `localStorage`를 떠올리기 쉽지만, Wails 앱에서는 **Go 백엔드가 로컬 파일 시스템을 직접 제어**할 수 있으므로 훨씬 안정적이고 확장 가능한 저장 계층을 설계할 수 있습니다.

물론 프론트엔드의 `localStorage`에도 테마 같은 가벼운 값은 저장할 수 있지만, OS 웹뷰 캐시가 초기화되거나 개발 서버 포트가 바뀔 때 데이터가 유실될 수 있으며 백엔드(Go)에서 직접 읽기 어렵다는 한계가 있습니다. 따라서 Wails 앱의 공식 데이터 저장소로는 **JSON 설정 파일**과 **SQLite 내장 데이터베이스**를 Go 쪽에 두는 패턴을 권장합니다.

| 저장 방식 | 적합한 데이터 | 장점 | 주의할 점 |
| :--- | :--- | :--- | :--- |
| `localStorage` | 일시적 UI 상태, 스크롤 위치 | 구현이 간단함 | Go에서 접근 불가, 웹뷰 데이터 삭제 시 유실 |
| JSON 파일 | 앱 설정, 사용자 환경, 소규모 목록 | 사람이 읽기 쉽고 백업·디버깅 편리 | 동시 쓰기·대량 검색에 취약, 원자적 저장 필요 |
| SQLite | 히스토리, 메모, 캐시, 관계형 데이터 | 트랜잭션, 인덱스, 빠른 검색 지원 | 스키마 마이그레이션과 커넥션 관리 필요 |

이번 장에서는 OS별 표준 디렉터리 경로를 얻는 방법부터, 파일 손상을 막는 **원자적(Atomic) JSON 저장**, 순수 Go 드라이버 기반의 **SQLite CRUD 서비스와 마이그레이션**, 그리고 Wails 바인딩으로 TypeScript와 연동하는 전체 흐름을 구현합니다.

---

## 13.1 OS별 설정·데이터 디렉터리 이해

실행 파일이 있는 디렉터리(`./config.json`)에 설정 파일을 저장하는 것은 초보자가 자주 범하는 실수입니다. macOS의 `.app` 번들 내부나 Windows의 `C:\Program Files\...`, Linux의 `/usr/bin` 아래는 일반 사용자 권한으로 쓰기(Write)가 차단되어 있기 때문입니다. 또한 앱을 업데이트하거나 재설치할 때 사용자 데이터가 함께 삭제되는 문제도 생깁니다.

Go 표준 라이브러리는 운영체제 관례에 맞는 디렉터리를 반환하는 함수를 제공합니다.

| 함수 | Windows 예시 | macOS 예시 | Linux 예시 | 용도 |
| :--- | :--- | :--- | :--- | :--- |
| `os.UserConfigDir()` | `%AppData%` | `~/Library/Application Support` | `$XDG_CONFIG_HOME` 또는 `~/.config` | 앱 설정(`settings.json`) |
| `os.UserCacheDir()` | `%LocalAppData%` | `~/Library/Caches` | `$XDG_CACHE_HOME` 또는 `~/.cache` | 임시 캐시, 썸네일 |
| `os.UserHomeDir()` | `C:\Users\<name>` | `/Users/<name>` | `/home/<name>` | 사용자 홈 기준 경로 |

설정 디렉터리 아래에 앱 고유 이름으로 하위 폴더를 만들어 사용합니다. 다음 헬퍼 함수는 경로를 계산하고 디렉터리가 없으면 자동으로 생성합니다.

```go
// internal/paths/paths.go
package paths

import (
	"fmt"
	"os"
	"path/filepath"
)

const AppDirName = "MyWailsApp"

// ConfigDir는 OS 표준 설정 디렉터리 아래의 앱 전용 경로를 반환합니다.
func ConfigDir() (string, error) {
	base, err := os.UserConfigDir()
	if err != nil {
		return "", fmt.Errorf("사용자 설정 디렉터리 조회 실패: %w", err)
	}
	dir := filepath.Join(base, AppDirName)
	if err := os.MkdirAll(dir, 0o755); err != nil {
		return "", fmt.Errorf("설정 디렉터리 생성 실패 (%s): %w", dir, err)
	}
	return dir, nil
}

// SettingsPath는 settings.json의 절대 경로를 반환합니다.
func SettingsPath() (string, error) {
	dir, err := ConfigDir()
	if err != nil {
		return "", err
	}
	return filepath.Join(dir, "settings.json"), nil
}

// DatabasePath는 app.db의 절대 경로를 반환합니다.
func DatabasePath() (string, error) {
	dir, err := ConfigDir()
	if err != nil {
		return "", err
	}
	return filepath.Join(dir, "app.db"), nil
}
```

> **참고**: Windows에서는 `settings.json`과 `app.db` 모두 `%AppData%\MyWailsApp`에 두는 경우가 많지만, 대용량 캐시 파일이나 재다운로드 가능한 데이터는 `os.UserCacheDir()`을 이용해 별도로 분리하는 것이 백업과 동기화에 유리합니다.

---

## 13.2 원자적(Atomic) JSON 설정 저장소 구현

`os.WriteFile("settings.json", data, 0o600)`처럼 기존 파일에 직접 덮어쓰면, 쓰는 도중 앱이 강제 종료되거나 전원이 차단될 때 파일이 0바이트로 비워지거나 절반만 기록된 깨진 JSON이 남습니다. 이를 방지하는 고전적이면서도 확실한 방법이 **임시 파일에 쓰고 → 디스크에 동기화(`Sync`)한 뒤 → `os.Rename`으로 교체**하는 원자적 저장 패턴입니다.

### 설정 구조체와 스키마 버전

설정 파일은 앱 버전이 올라가면서 필드가 추가되거나 변경됩니다. `Version` 필드를 처음부터 넣어 두면 이후 마이그레이션 로직을 깔끔하게 확장할 수 있습니다.

```go
// internal/settings/store.go
package settings

import (
	"encoding/json"
	"errors"
	"fmt"
	"os"
	"path/filepath"
	"sync"
)

const CurrentVersion = 1

type Settings struct {
	Version      int    `json:"version"`
	Theme        string `json:"theme"`        // "system" | "light" | "dark"
	Language     string `json:"language"`     // "ko" | "en"
	FontSize     int    `json:"fontSize"`
	AutoCheckUpd bool   `json:"autoCheckUpdate"`
	LastOpenDir  string `json:"lastOpenDir"`
}

func Default() Settings {
	return Settings{
		Version:      CurrentVersion,
		Theme:        "system",
		Language:     "ko",
		FontSize:     14,
		AutoCheckUpd: true,
		LastOpenDir:  "",
	}
}
```

### 스레드 안전한 Store와 원자적 쓰기

Wails에서 프론트엔드가 여러 메서드를 동시에 호출할 수 있으므로, 메모리 캐시와 파일 접근은 `sync.RWMutex`로 보호합니다. 임시 파일은 반드시 **대상 파일과 같은 디렉터리**에 만들어야 합니다. 다른 파티션/드라이브에 만들면 `os.Rename`이 실패하기 때문입니다.

```go
type Store struct {
	mu      sync.RWMutex
	path    string
	current Settings
}

func NewStore(path string) (*Store, error) {
	s := &Store{
		path:    path,
		current: Default(),
	}
	if err := s.load(); err != nil {
		return nil, err
	}
	return s, nil
}

func (s *Store) load() error {
	s.mu.Lock()
	defer s.mu.Unlock()

	data, err := os.ReadFile(s.path)
	if err != nil {
		if errors.Is(err, os.ErrNotExist) {
			// 파일이 없으면 기본 설정을 파일로 생성
			return s.saveLocked(s.current)
		}
		return fmt.Errorf("설정 파일 읽기 실패: %w", err)
	}

	loaded := Default()
	if err := json.Unmarshal(data, &loaded); err != nil {
		return fmt.Errorf("설정 JSON 파싱 실패 (%s): %w", s.path, err)
	}

	if loaded.Version == 0 {
		loaded.Version = CurrentVersion
	}
	s.current = loaded
	return nil
}

func (s *Store) Get() Settings {
	s.mu.RLock()
	defer s.mu.RUnlock()
	return s.current
}

func (s *Store) Save(next Settings) error {
	s.mu.Lock()
	defer s.mu.Unlock()

	next.Version = CurrentVersion
	if err := s.saveLocked(next); err != nil {
		return err
	}
	s.current = next
	return nil
}

func (s *Store) saveLocked(cfg Settings) error {
	dir := filepath.Dir(s.path)
	if err := os.MkdirAll(dir, 0o755); err != nil {
		return fmt.Errorf("설정 디렉터리 생성 실패: %w", err)
	}

	data, err := json.MarshalIndent(cfg, "", "  ")
	if err != nil {
		return fmt.Errorf("설정 JSON 직렬화 실패: %w", err)
	}
	data = append(data, '\n')

	tmpFile, err := os.CreateTemp(dir, ".settings-*.tmp")
	if err != nil {
		return fmt.Errorf("임시 설정 파일 생성 실패: %w", err)
	}
	tmpPath := tmpFile.Name()

	// 실패 시 임시 파일 정리
	cleanup := true
	defer func() {
		if cleanup {
			_ = os.Remove(tmpPath)
		}
	}()

	if _, err := tmpFile.Write(data); err != nil {
		_ = tmpFile.Close()
		return fmt.Errorf("임시 설정 파일 쓰기 실패: %w", err)
	}
	if err := tmpFile.Sync(); err != nil {
		_ = tmpFile.Close()
		return fmt.Errorf("임시 설정 파일 동기화 실패: %w", err)
	}
	if err := tmpFile.Close(); err != nil {
		return fmt.Errorf("임시 설정 파일 닫기 실패: %w", err)
	}

	if err := os.Rename(tmpPath, s.path); err != nil {
		return fmt.Errorf("설정 파일 교체 실패: %w", err)
	}
	cleanup = false
	return nil
}
```

> **팁**: `loaded := Default()`로 먼저 기본값을 채워 둔 뒤 `json.Unmarshal(data, &loaded)`를 실행하면, 이전 버전의 JSON 파일에 새로 추가된 필드가 없더라도 제로 값 대신 합리적인 기본값이 유지됩니다.

> **주의**: Windows에서 백신 프로그램이나 파일 인덱서가 기존 `settings.json`을 잠시 점유하고 있으면 `os.Rename`이 드물게 접근 거부 에러를 낼 수 있습니다. `tmpFile.Close()`를 `Rename` 전에 반드시 호출해야 하며, 민감한 환경에서는 짧은 백오프 재시도를 덧붙일 수 있습니다.

---

## 13.3 SQLite 연동 전략: CGO vs 순수 Go

설정 외에 메모, 작업 내역, API 요청 히스토리처럼 레코드가 쌓이고 검색·정렬이 필요한 데이터에는 **SQLite**가 가장 이상적입니다. Go에서 SQLite를 사용하는 대표적인 드라이버는 두 가지입니다.

| 항목 | `github.com/mattn/go-sqlite3` | `modernc.org/sqlite` |
| :--- | :--- | :--- |
| 구현 방식 | C 라이브러리 래핑(CGO) | 순수 Go 변환(Pure Go) |
| C 컴파일러(gcc) 필요 여부 | 필수 | 불필요 (`CGO_ENABLED=0` 가능) |
| 크로스 컴파일 | 복잡함 | 비교적 단순함 |
| 드라이버 이름(`sql.Open`) | `"sqlite3"` | `"sqlite"` |
| 성능 | 매우 우수(원본 C 엔진) | 대부분의 데스크톱 앱에 충분 |

Wails 자체가 OS 웹뷰 연동 때문에 플랫폼별 빌드 도구를 사용하긴 하지만, `modernc.org/sqlite`를 사용하면 Windows에서 `gcc`/MinGW 설치 문제로 막히는 일을 크게 줄일 수 있습니다. 이 책에서는 설치와 배포가 간편한 `modernc.org/sqlite`를 기준으로 설명합니다.

```bash
go get modernc.org/sqlite
```

### 연결 풀과 PRAGMA 초기화

SQLite는 단일 파일 기반 DB이므로 동시에 여러 고루틴이 쓰기 트랜잭션을 열면 `SQLITE_BUSY` 에러가 발생할 수 있습니다. Go의 `database/sql` 풀 설정과 PRAGMA를 함께 조정해 두면 데스크톱 앱에서 매우 안정적으로 동작합니다.

```go
// internal/db/sqlite.go
package db

import (
	"context"
	"database/sql"
	"fmt"
	"time"

	_ "modernc.org/sqlite"
)

func Open(ctx context.Context, dbPath string) (*sql.DB, error) {
	dsn := fmt.Sprintf("file:%s?_pragma=busy_timeout(5000)&_pragma=journal_mode(WAL)&_pragma=foreign_keys(1)", dbPath)
	conn, err := sql.Open("sqlite", dsn)
	if err != nil {
		return nil, fmt.Errorf("SQLite 열기 실패: %w", err)
	}

	// 단일 파일 DB의 쓰기 잠금 충돌을 최소화합니다.
	conn.SetMaxOpenConns(1)
	conn.SetMaxIdleConns(1)
	conn.SetConnMaxLifetime(0)

	pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()
	if err := conn.PingContext(pingCtx); err != nil {
		_ = conn.Close()
		return nil, fmt.Errorf("SQLite 연결 확인 실패: %w", err)
	}

	if err := Migrate(ctx, conn); err != nil {
		_ = conn.Close()
		return nil, fmt.Errorf("SQLite 마이그레이션 실패: %w", err)
	}

	return conn, nil
}
```

여기서 설정한 핵심 옵션의 의미는 다음과 같습니다.

- `journal_mode(WAL)`: Write-Ahead Logging 모드를 활성화하여 읽기와 쓰기 동시성 및 안정성을 높입니다.
- `busy_timeout(5000)`: 잠금 충돌 시 즉시 에러를 내지 않고 최대 5초까지 대기합니다.
- `foreign_keys(1)`: SQLite는 기본적으로 외래 키 제약을 비활성화하므로 명시적으로 켭니다.
- `SetMaxOpenConns(1)`: 데스크톱 앱 규모에서는 단일 커넥션으로 직렬화하는 편이 잠금 오류 없이 가장 예측 가능합니다.

---

## 13.4 SQLite CRUD 서비스와 스키마 마이그레이션

### `PRAGMA user_version` 기반 마이그레이션

별도의 외부 마이그레이션 도구를 끌어들이지 않고도, SQLite 내장 정수 값인 `PRAGMA user_version`을 활용하면 간결하고 안전한 스키마 버저닝이 가능합니다.

```go
// internal/db/migrate.go
package db

import (
	"context"
	"database/sql"
	"fmt"
)

var migrations = []string{
	// version 1: notes 테이블 생성
	`CREATE TABLE IF NOT EXISTS notes (
		id         INTEGER PRIMARY KEY AUTOINCREMENT,
		title      TEXT    NOT NULL,
		content    TEXT    NOT NULL DEFAULT '',
		created_at TEXT    NOT NULL,
		updated_at TEXT    NOT NULL
	);
	CREATE INDEX IF NOT EXISTS idx_notes_updated_at ON notes(updated_at DESC);`,
	// version 2: pinned 컬럼 추가
	`ALTER TABLE notes ADD COLUMN pinned INTEGER NOT NULL DEFAULT 0;`,
}

func Migrate(ctx context.Context, conn *sql.DB) error {
	var currentVersion int
	if err := conn.QueryRowContext(ctx, `PRAGMA user_version`).Scan(&currentVersion); err != nil {
		return fmt.Errorf("현재 DB 버전 조회 실패: %w", err)
	}

	for i := currentVersion; i < len(migrations); i++ {
		nextVersion := i + 1
		tx, err := conn.BeginTx(ctx, nil)
		if err != nil {
			return fmt.Errorf("마이그레이션 v%d 트랜잭션 시작 실패: %w", nextVersion, err)
		}
		if _, err := tx.ExecContext(ctx, migrations[i]); err != nil {
			_ = tx.Rollback()
			return fmt.Errorf("마이그레이션 v%d 실행 실패: %w", nextVersion, err)
		}
		// PRAGMA에는 바인딩 파라미터(?)를 쓸 수 없으므로 정수 포맷팅 사용
		if _, err := tx.ExecContext(ctx, fmt.Sprintf("PRAGMA user_version = %d", nextVersion)); err != nil {
			_ = tx.Rollback()
			return fmt.Errorf("DB 버전 갱신 실패(v%d): %w", nextVersion, err)
		}
		if err := tx.Commit(); err != nil {
			return fmt.Errorf("마이그레이션 v%d 커밋 실패: %w", nextVersion, err)
		}
	}
	return nil
}
```

### 노트 CRUD 저장소 구현

모든 SQL 쿼리에는 문자열 결합(`fmt.Sprintf`) 대신 반드시 **파라미터 바인딩(`?`)**을 사용해 SQL 인젝션과 따옴표 이스케이프 버그를 원천 차단합니다.

```go
// internal/note/repository.go
package note

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"strings"
	"time"
)

type Note struct {
	ID        int64  `json:"id"`
	Title     string `json:"title"`
	Content   string `json:"content"`
	Pinned    bool   `json:"pinned"`
	CreatedAt string `json:"createdAt"`
	UpdatedAt string `json:"updatedAt"`
}

type SaveNoteInput struct {
	ID      int64  `json:"id"` // 0이면 신규 생성, 0보다 크면 수정
	Title   string `json:"title"`
	Content string `json:"content"`
	Pinned  bool   `json:"pinned"`
}

type Repository struct {
	db *sql.DB
}

func NewRepository(db *sql.DB) *Repository {
	return &Repository{db: db}
}

func (r *Repository) List(ctx context.Context, query string) ([]Note, error) {
	q := "%" + strings.TrimSpace(query) + "%"
	rows, err := r.db.QueryContext(ctx, `
		SELECT id, title, content, pinned, created_at, updated_at
		FROM notes
		WHERE title LIKE ? OR content LIKE ?
		ORDER BY pinned DESC, updated_at DESC
	`, q, q)
	if err != nil {
		return nil, fmt.Errorf("노트 목록 조회 실패: %w", err)
	}
	defer rows.Close()

	// nil 슬라이스 대신 빈 슬라이스로 초기화해 JSON에서 null이 아닌 []로 직렬화되도록 합니다.
	result := make([]Note, 0)
	for rows.Next() {
		var n Note
		var pinnedInt int
		if err := rows.Scan(&n.ID, &n.Title, &n.Content, &pinnedInt, &n.CreatedAt, &n.UpdatedAt); err != nil {
			return nil, fmt.Errorf("노트 행 읽기 실패: %w", err)
		}
		n.Pinned = pinnedInt == 1
		result = append(result, n)
	}
	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("노트 목록 순회 실패: %w", err)
	}
	return result, nil
}

func (r *Repository) Save(ctx context.Context, input SaveNoteInput) (Note, error) {
	title := strings.TrimSpace(input.Title)
	if title == "" {
		return Note{}, errors.New("제목은 비워 둘 수 없습니다")
	}

	now := time.Now().UTC().Format(time.RFC3339)
	pinnedInt := 0
	if input.Pinned {
		pinnedInt = 1
	}

	if input.ID == 0 {
		res, err := r.db.ExecContext(ctx, `
			INSERT INTO notes (title, content, pinned, created_at, updated_at)
			VALUES (?, ?, ?, ?, ?)
		`, title, input.Content, pinnedInt, now, now)
		if err != nil {
			return Note{}, fmt.Errorf("노트 생성 실패: %w", err)
		}
		id, err := res.LastInsertId()
		if err != nil {
			return Note{}, fmt.Errorf("생성된 노트 ID 조회 실패: %w", err)
		}
		return Note{
			ID:        id,
			Title:     title,
			Content:   input.Content,
			Pinned:    input.Pinned,
			CreatedAt: now,
			UpdatedAt: now,
		}, nil
	}

	res, err := r.db.ExecContext(ctx, `
		UPDATE notes
		SET title = ?, content = ?, pinned = ?, updated_at = ?
		WHERE id = ?
	`, title, input.Content, pinnedInt, now, input.ID)
	if err != nil {
		return Note{}, fmt.Errorf("노트 수정 실패: %w", err)
	}
	affected, _ := res.RowsAffected()
	if affected == 0 {
		return Note{}, fmt.Errorf("노트를 찾을 수 없습니다 (id=%d)", input.ID)
	}
	return r.GetByID(ctx, input.ID)
}

func (r *Repository) GetByID(ctx context.Context, id int64) (Note, error) {
	var n Note
	var pinnedInt int
	err := r.db.QueryRowContext(ctx, `
		SELECT id, title, content, pinned, created_at, updated_at
		FROM notes WHERE id = ?
	`, id).Scan(&n.ID, &n.Title, &n.Content, &pinnedInt, &n.CreatedAt, &n.UpdatedAt)
	if err != nil {
		if errors.Is(err, sql.ErrNoRows) {
			return Note{}, fmt.Errorf("노트를 찾을 수 없습니다 (id=%d)", id)
		}
		return Note{}, fmt.Errorf("노트 조회 실패: %w", err)
	}
	n.Pinned = pinnedInt == 1
	return n, nil
}

func (r *Repository) Delete(ctx context.Context, id int64) error {
	res, err := r.db.ExecContext(ctx, `DELETE FROM notes WHERE id = ?`, id)
	if err != nil {
		return fmt.Errorf("노트 삭제 실패: %w", err)
	}
	affected, _ := res.RowsAffected()
	if affected == 0 {
		return fmt.Errorf("삭제할 노트가 없습니다 (id=%d)", id)
	}
	return nil
}
```

---

## 13.5 Wails 바인딩과 TypeScript 연동

이제 `App` 구조체(또는 별도의 서비스 구조체)에 `SettingsStore`와 `note.Repository`를 주입하고, `OnStartup`에서 열고 `OnShutdown`에서 안전하게 닫습니다.

```go
// app.go
package main

import (
	"context"
	"database/sql"
	"log"

	"myapp/internal/db"
	"myapp/internal/note"
	"myapp/internal/paths"
	"myapp/internal/settings"
)

type App struct {
	ctx      context.Context
	dbConn   *sql.DB
	settings *settings.Store
	notes    *note.Repository
}

func NewApp() *App {
	return &App{}
}

func (a *App) startup(ctx context.Context) {
	a.ctx = ctx

	cfgPath, err := paths.SettingsPath()
	if err != nil {
		log.Printf("설정 경로 조회 실패: %v", err)
		return
	}
	store, err := settings.NewStore(cfgPath)
	if err != nil {
		log.Printf("설정 로드 실패: %v", err)
		return
	}
	a.settings = store

	dbPath, err := paths.DatabasePath()
	if err != nil {
		log.Printf("DB 경로 조회 실패: %v", err)
		return
	}
	conn, err := db.Open(ctx, dbPath)
	if err != nil {
		log.Printf("DB 초기화 실패: %v", err)
		return
	}
	a.dbConn = conn
	a.notes = note.NewRepository(conn)
}

func (a *App) shutdown(ctx context.Context) {
	if a.dbConn != nil {
		_ = a.dbConn.Close()
	}
}

func (a *App) GetSettings() settings.Settings {
	return a.settings.Get()
}

func (a *App) SaveSettings(next settings.Settings) error {
	return a.settings.Save(next)
}

func (a *App) ListNotes(query string) ([]note.Note, error) {
	return a.notes.List(a.ctx, query)
}

func (a *App) SaveNote(input note.SaveNoteInput) (note.Note, error) {
	return a.notes.Save(a.ctx, input)
}

func (a *App) DeleteNote(id int64) error {
	return a.notes.Delete(a.ctx, id)
}
```

> **참고**: 실무에서는 `a.settings == nil`이나 `a.notes == nil`인 초기화 실패 상태에 대비해 앱 시작 단계에서 다이얼로그를 띄우거나 에러 상태를 프론트엔드에 명확히 전달해야 합니다.

프론트엔드 TypeScript에서는 Wails가 자동 생성한 바인딩 함수를 그대로 호출합니다.

```ts
// frontend/src/services/data.ts
import {
  GetSettings,
  SaveSettings,
  ListNotes,
  SaveNote,
  DeleteNote,
} from '../../wailsjs/go/main/App';
import { settings, note } from '../../wailsjs/go/models';

export async function loadInitialState(): Promise<{
  config: settings.Settings;
  notes: note.Note[];
}> {
  const [config, notes] = await Promise.all([GetSettings(), ListNotes('')]);
  return { config, notes };
}

export async function changeTheme(
  current: settings.Settings,
  theme: 'system' | 'light' | 'dark',
): Promise<settings.Settings> {
  const next = new settings.Settings({ ...current, theme });
  await SaveSettings(next);
  return next;
}

export async function createNote(title: string, content: string): Promise<note.Note> {
  const input = new note.SaveNoteInput({ id: 0, title, content, pinned: false });
  return SaveNote(input);
}

export async function removeNote(id: number): Promise<void> {
  await DeleteNote(id);
}
```

---

## 13.6 자주 발생하는 실수와 모범 사례

1. **실행 파일 옆에 데이터 저장**: macOS `.app` 번들이나 Windows `Program Files`는 쓰기 권한이 없습니다. 항상 `os.UserConfigDir()` 아래의 앱 전용 폴더를 사용하세요.
2. **Go 슬라이스의 `nil` 직렬화**: `var result []Note`로 선언하고 결과가 0건이면 JSON으로 `null`이 반환되어 TypeScript의 `notes.map(...)`이 런타임 오류를 냅니다. 항상 `make([]Note, 0)`으로 초기화하세요.
3. **비원자적 설정 파일 덮어쓰기**: 직접 `os.WriteFile`을 쓰면 충돌 시 설정이 깨집니다. 임시 파일 + `Sync()` + `Close()` + `os.Rename()` 패턴을 기본으로 사용하세요.
4. **DB 커넥션 누수**: `OnShutdown`에서 `db.Close()`를 호출하지 않으면 WAL 파일(`-wal`, `-shm`) 체크포인트가 정상적으로 마무리되지 않을 수 있습니다.
5. **SQLite와 큰 바이너리 파일**: 이미지나 동영상 원본을 SQLite BLOB으로 직접 넣기보다 파일 시스템에 저장하고 DB에는 파일 경로와 메타데이터만 보관하는 편이 백업과 성능 모두 유리합니다.

---

## 요약

- 사용자 설정과 로컬 DB는 실행 파일 경로가 아니라 `os.UserConfigDir()` 기반의 앱 전용 디렉터리에 저장해야 합니다.
- JSON 설정 파일은 `Version` 필드를 포함하고, 임시 파일 쓰기 → `Sync()` → `Close()` → `os.Rename()` 순서의 원자적 저장을 사용합니다.
- SQLite 드라이버 중 `modernc.org/sqlite`는 CGO가 필요 없어 크로스플랫폼 Wails 앱의 빌드 장벽을 크게 낮춰 줍니다.
- `WAL` 모드, `busy_timeout`, `foreign_keys`, `SetMaxOpenConns(1)` 설정과 `PRAGMA user_version` 마이그레이션으로 안정적인 로컬 DB를 운영할 수 있습니다.
- 바인딩 함수는 `make([]T, 0)`으로 빈 슬라이스를 보장하고, SQL 파라미터 바인딩(`?`)과 `OnShutdown` 시점의 `Close()` 호출을 빠뜨리지 않습니다.

## 연습문제

1. **설정 필드 마이그레이션**: `Settings` 구조체의 `CurrentVersion`을 `2`로 올리고 `WindowWidth`, `WindowHeight` 필드를 추가해 보세요. 버전 1 JSON 파일을 읽었을 때 기본 크기(1280×800)로 자동 채워진 뒤 버전 2로 저장되도록 구현합니다.
2. **손상된 JSON 복구**: `settings.json` 파일에 의도적으로 잘못된 문법(`{broken`)을 넣었을 때, 앱이 실행을 중단하지 않도록 기존 파일을 `settings.json.bak`으로 백업하고 기본 설정으로 새로 생성하는 로직을 `Store.load()`에 추가해 보세요.
3. **노트 태그 기능 추가**: `PRAGMA user_version` 마이그레이션 v3를 추가하여 `tags` 컬럼(또는 별도의 `tags`/`note_tags` 다대다 테이블)을 만들고, 태그별 필터링 메서드를 `Repository`에 구현해 보세요.
4. **페이지네이션 지원**: 노트가 1,000건 이상 쌓여도 UI가 느려지지 않도록 `List(ctx, query, limit, offset)` 메서드와 전체 건수를 반환하는 `Count` 메서드를 작성해 보세요.
5. **설정 내보내기/가져오기**: 9장에서 배운 `runtime.SaveFileDialog`와 `runtime.OpenFileDialog`를 결합해 현재 `settings.json`을 사용자가 원하는 경로에 백업하고 다시 불러오는 바인딩 메서드를 추가해 보세요.

---

📖 [◀ 이전: 12장. 자산 핸들러(AssetServer)와 로컬 리소스](ch12-AssetServer와로컬리소스.md) | [목차](00-목차.md) | [다음: 14장. 백그라운드 워커와 HTTP/SSE 연동 ▶](ch14-백그라운드워커와HTTP연동.md)
