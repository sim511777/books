# 18장. 실전 프로젝트: REST API 테스터

📖 [◀ 이전: 17장. 프로덕션 빌드, 서명과 패키징](ch17-프로덕션빌드서명과패키징.md) | [목차](00-목차.md) | [다음: 부록. Wails 빠른 참조 ▶](appendix-부록.md)

---

지금까지 배운 Go–TypeScript 자동 바인딩, 컨텍스트 생명주기, 파일 대화상자, 원자적 JSON 저장, HTTP 프록시(CORS 회피), 에러 전략을 하나의 완성된 데스크톱 앱으로 묶어 봅니다. 이번 장에서 만들 앱은 Postman이나 Insomnia의 핵심 기능을 가볍게 구현한 **RestPilot(REST API 테스터)**입니다.

### 프로젝트 요구 사항

- HTTP 메서드(`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), URL, 헤더, 요청 본문 입력
- Go `net/http` 실행기를 통한 요청 전송 (브라우저 CORS 제약 완전 회피, 타임아웃·응답 시간 측정)
- 응답 상태 코드, 헤더, 포맷팅된 본문(JSON), 바이트 크기 표시
- 요청 히스토리의 원자적 JSON 저장(`os.UserConfigDir`) 및 재불러오기/삭제
- 네이티브 `SaveFileDialog`를 이용한 응답 본문 파일 내보내기

---

## 18.1 아키텍처와 디렉터리 구조

역할을 명확히 분리해 서비스 계층을 단위 테스트 가능하게 유지합니다.

```text
restpilot/
├── main.go                    # Wails 앱 진입점, 옵션 및 바인딩 등록
├── app.go                     # 얇은 IPC 어댑터 (Bind 대상)
├── wails.json
├── internal/
│   ├── model/
│   │   └── http.go            # 요청/응답/히스토리 DTO
│   ├── httpclient/
│   │   └── runner.go          # Go net/http 실행기
│   └── history/
│       └── store.go           # 원자적 JSON 히스토리 저장소
└── frontend/
    └── src/
        ├── App.tsx            # 요청 편집기, 응답 뷰어, 히스토리 사이드바
        └── types.ts           # UI 보조 타입
```

---

## 18.2 데이터 모델 정의 (`internal/model/http.go`)

Go 구조체 태그(`json:"..."`)를 정확히 지정하면 `wails generate module`이 같은 이름의 TypeScript 인터페이스를 자동 생성합니다.

```go
// internal/model/http.go
package model

// KeyValue는 HTTP 헤더 편집기에서 사용하는 키-값 쌍입니다.
type KeyValue struct {
    Key   string `json:"key"`
    Value string `json:"value"`
}

// RequestInput은 프론트엔드에서 전송하는 API 요청 스펙입니다.
type RequestInput struct {
    Method     string     `json:"method"`
    URL        string     `json:"url"`
    Headers    []KeyValue `json:"headers"`
    Body       string     `json:"body"`
    TimeoutSec int        `json:"timeoutSec"`
}

// ResponseOutput은 Go 실행기가 반환하는 HTTP 응답 결과입니다.
type ResponseOutput struct {
    StatusCode int        `json:"statusCode"`
    StatusText string     `json:"statusText"`
    DurationMs int64      `json:"durationMs"`
    SizeBytes  int        `json:"sizeBytes"`
    Headers    []KeyValue `json:"headers"`
    Body       string     `json:"body"`
    IsJSON     bool       `json:"isJson"`
}

// HistoryItem은 디스크에 저장되는 최근 요청 기록입니다.
type HistoryItem struct {
    ID         string       `json:"id"`
    CreatedAt  string       `json:"createdAt"`
    Request    RequestInput `json:"request"`
    StatusCode int          `json:"statusCode"`
    DurationMs int64        `json:"durationMs"`
}
```

---

## 18.3 Go `net/http` 실행기 (`internal/httpclient/runner.go`)

데스크톱 API 테스터의 큰 장점은 **브라우저 CORS 정책과 금지 헤더 제한을 받지 않는다는 점**입니다. 동시에 악의적이거나 잘못된 입력으로 메모리가 폭발하지 않도록 **응답 본문 최대 크기(예: 5MB)**와 **타임아웃**을 반드시 제한합니다.

```go
// internal/httpclient/runner.go
package httpclient

import (
    "bytes"
    "context"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "net/url"
    "sort"
    "strings"
    "time"

    "restpilot/internal/model"
)

const maxResponseBytes = 5 << 20 // 5MB

type Runner struct {
    client *http.Client
}

func NewRunner() *Runner {
    return &Runner{
        client: &http.Client{
            Transport: &http.Transport{
                MaxIdleConns:        20,
                IdleConnTimeout:     60 * time.Second,
                TLSHandshakeTimeout: 10 * time.Second,
            },
        },
    }
}

func (r *Runner) Execute(parent context.Context, input model.RequestInput) (*model.ResponseOutput, error) {
    method := strings.ToUpper(strings.TrimSpace(input.Method))
    switch method {
    case http.MethodGet, http.MethodPost, http.MethodPut, http.MethodPatch, http.MethodDelete, http.MethodHead:
    default:
        return nil, fmt.Errorf("지원하지 않는 HTTP 메서드입니다: %s", method)
    }

    rawURL := strings.TrimSpace(input.URL)
    parsed, err := url.Parse(rawURL)
    if err != nil || (parsed.Scheme != "http" && parsed.Scheme != "https") || parsed.Host == "" {
        return nil, fmt.Errorf("올바른 http/https URL을 입력하세요: %s", rawURL)
    }

    timeout := input.TimeoutSec
    if timeout <= 0 || timeout > 120 {
        timeout = 15
    }
    ctx, cancel := context.WithTimeout(parent, time.Duration(timeout)*time.Second)
    defer cancel()

    var bodyReader io.Reader
    if method != http.MethodGet && method != http.MethodHead && input.Body != "" {
        bodyReader = strings.NewReader(input.Body)
    }

    req, err := http.NewRequestWithContext(ctx, method, parsed.String(), bodyReader)
    if err != nil {
        return nil, fmt.Errorf("요청 생성 실패: %w", err)
    }

    for _, kv := range input.Headers {
        k := strings.TrimSpace(kv.Key)
        if k == "" {
            continue
        }
        req.Header.Add(k, kv.Value)
    }

    start := time.Now()
    resp, err := r.client.Do(req)
    elapsed := time.Since(start).Milliseconds()
    if err != nil {
        return nil, fmt.Errorf("요청 실행 실패: %w", err)
    }
    defer resp.Body.Close()

    limited := io.LimitReader(resp.Body, maxResponseBytes)
    rawBody, err := io.ReadAll(limited)
    if err != nil {
        return nil, fmt.Errorf("응답 본문 읽기 실패: %w", err)
    }

    formatted := string(rawBody)
    isJSON := false
    if len(rawBody) > 0 && json.Valid(rawBody) {
        var pretty bytes.Buffer
        if err := json.Indent(&pretty, rawBody, "", "  "); err == nil {
            formatted = pretty.String()
            isJSON = true
        }
    }

    headers := make([]model.KeyValue, 0, len(resp.Header))
    for k, values := range resp.Header {
        headers = append(headers, model.KeyValue{
            Key:   k,
            Value: strings.Join(values, ", "),
        })
    }
    sort.Slice(headers, func(i, j int) bool {
        return headers[i].Key < headers[j].Key
    })

    return &model.ResponseOutput{
        StatusCode: resp.StatusCode,
        StatusText: resp.Status,
        DurationMs: elapsed,
        SizeBytes:  len(rawBody),
        Headers:    headers,
        Body:       formatted,
        IsJSON:     isJSON,
    }, nil
}
```

---

## 18.4 원자적 JSON 히스토리 저장소 (`internal/history/store.go`)

요청을 보낼 때마다 히스토리를 저장하므로 쓰기 도중 앱이 종료되더라도 파일이 깨지지 않도록 **임시 파일에 쓰고 `os.Rename`으로 교체하는 원자적 저장** 패턴을 사용합니다. 최대 보관 개수는 50건으로 제한합니다.

```go
// internal/history/store.go
package history

import (
    "encoding/json"
    "errors"
    "os"
    "path/filepath"
    "sync"

    "restpilot/internal/model"
)

const maxItems = 50

type Store struct {
    mu   sync.Mutex
    path string
}

func NewStore(appName string) (*Store, error) {
    dir, err := os.UserConfigDir()
    if err != nil {
        return nil, err
    }
    base := filepath.Join(dir, appName)
    if err := os.MkdirAll(base, 0o750); err != nil {
        return nil, err
    }
    return &Store{path: filepath.Join(base, "history.json")}, nil
}

func (s *Store) List() ([]model.HistoryItem, error) {
    s.mu.Lock()
    defer s.mu.Unlock()
    return s.loadLocked()
}

func (s *Store) Add(item model.HistoryItem) ([]model.HistoryItem, error) {
    s.mu.Lock()
    defer s.mu.Unlock()

    items, err := s.loadLocked()
    if err != nil {
        return nil, err
    }
    items = append([]model.HistoryItem{item}, items...)
    if len(items) > maxItems {
        items = items[:maxItems]
    }
    if err := s.saveLocked(items); err != nil {
        return nil, err
    }
    return items, nil
}

func (s *Store) Delete(id string) ([]model.HistoryItem, error) {
    s.mu.Lock()
    defer s.mu.Unlock()

    items, err := s.loadLocked()
    if err != nil {
        return nil, err
    }
    filtered := make([]model.HistoryItem, 0, len(items))
    for _, item := range items {
        if item.ID != id {
            filtered = append(filtered, item)
        }
    }
    if err := s.saveLocked(filtered); err != nil {
        return nil, err
    }
    return filtered, nil
}

func (s *Store) loadLocked() ([]model.HistoryItem, error) {
    data, err := os.ReadFile(s.path)
    if errors.Is(err, os.ErrNotExist) {
        return []model.HistoryItem{}, nil
    }
    if err != nil {
        return nil, err
    }
    var items []model.HistoryItem
    if err := json.Unmarshal(data, &items); err != nil {
        return nil, err
    }
    return items, nil
}

func (s *Store) saveLocked(items []model.HistoryItem) error {
    data, err := json.MarshalIndent(items, "", "  ")
    if err != nil {
        return err
    }
    tmp := s.path + ".tmp"
    if err := os.WriteFile(tmp, data, 0o600); err != nil {
        return err
    }
    return os.Rename(tmp, s.path)
}
```

---

## 18.5 `App` 바인딩과 네이티브 파일 내보내기 (`app.go`, `main.go`)

`App` 구조체는 프론트엔드에 노출할 최소한의 메서드 4개(`SendRequest`, `GetHistory`, `DeleteHistory`, `ExportResponse`)만 제공합니다.

```go
// app.go
package main

import (
    "context"
    "fmt"
    "os"
    "time"

    "github.com/wailsapp/wails/v2/pkg/runtime"

    "restpilot/internal/history"
    "restpilot/internal/httpclient"
    "restpilot/internal/model"
)

type App struct {
    ctx     context.Context
    runner  *httpclient.Runner
    history *history.Store
}

func NewApp(store *history.Store) *App {
    return &App{
        runner:  httpclient.NewRunner(),
        history: store,
    }
}

func (a *App) startup(ctx context.Context) {
    a.ctx = ctx
}

func (a *App) SendRequest(input model.RequestInput) (*model.ResponseOutput, error) {
    resp, err := a.runner.Execute(a.ctx, input)
    if err != nil {
        return nil, err
    }

    item := model.HistoryItem{
        ID:         fmt.Sprintf("%d", time.Now().UnixNano()),
        CreatedAt:  time.Now().Format(time.RFC3339),
        Request:    input,
        StatusCode: resp.StatusCode,
        DurationMs: resp.DurationMs,
    }
    if _, err := a.history.Add(item); err == nil {
        runtime.EventsEmit(a.ctx, "history:updated", true)
    }
    return resp, nil
}

func (a *App) GetHistory() ([]model.HistoryItem, error) {
    return a.history.List()
}

func (a *App) DeleteHistory(id string) ([]model.HistoryItem, error) {
    return a.history.Delete(id)
}

func (a *App) ExportResponse(content string, isJSON bool) (string, error) {
    defaultName := "response.txt"
    filter := runtime.FileFilter{DisplayName: "Text Files (*.txt)", Pattern: "*.txt"}
    if isJSON {
        defaultName = "response.json"
        filter = runtime.FileFilter{DisplayName: "JSON Files (*.json)", Pattern: "*.json"}
    }

    savePath, err := runtime.SaveFileDialog(a.ctx, runtime.SaveDialogOptions{
        Title:           "응답 본문 저장",
        DefaultFilename: defaultName,
        Filters:         []runtime.FileFilter{filter},
    })
    if err != nil {
        return "", err
    }
    if savePath == "" {
        return "", nil // 사용자가 취소함
    }
    if err := os.WriteFile(savePath, []byte(content), 0o600); err != nil {
        return "", err
    }
    return savePath, nil
}
```

```go
// main.go
package main

import (
    "embed"
    "log"

    "github.com/wailsapp/wails/v2"
    "github.com/wailsapp/wails/v2/pkg/options"
    "github.com/wailsapp/wails/v2/pkg/options/assetserver"

    "restpilot/internal/history"
)

//go:embed all:frontend/dist
var assets embed.FS

func main() {
    store, err := history.NewStore("RestPilot")
    if err != nil {
        log.Fatal(err)
    }
    app := NewApp(store)

    err = wails.Run(&options.App{
        Title:     "RestPilot — REST API 테스터",
        Width:     1200,
        Height:    780,
        MinWidth:  880,
        MinHeight: 560,
        AssetServer: &assetserver.Options{
            Assets: assets,
        },
        OnStartup: app.startup,
        Bind: []any{
            app,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
}
```

---

## 18.6 TypeScript 프론트엔드 (`frontend/src/App.tsx`)

자동 생성된 `wailsjs/go/main/App` 함수와 `wailsjs/runtime/runtime` 이벤트 구독을 연결해 UI를 구성합니다.

```tsx
import { useEffect, useState } from "react";
import {
  DeleteHistory,
  ExportResponse,
  GetHistory,
  SendRequest,
} from "../wailsjs/go/main/App";
import { model } from "../wailsjs/go/models";
import { EventsOn } from "../wailsjs/runtime/runtime";

const METHODS = ["GET", "POST", "PUT", "PATCH", "DELETE"];

export function App() {
  const [method, setMethod] = useState("GET");
  const [url, setUrl] = useState("https://httpbin.org/get");
  const [body, setBody] = useState("");
  const [headers, setHeaders] = useState<model.KeyValue[]>([
    { key: "Accept", value: "application/json" },
  ]);
  const [response, setResponse] = useState<model.ResponseOutput | null>(null);
  const [history, setHistory] = useState<model.HistoryItem[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [notice, setNotice] = useState<string | null>(null);

  const loadHistory = async () => {
    const items = await GetHistory();
    setHistory(items ?? []);
  };

  useEffect(() => {
    void loadHistory();
    const off = EventsOn("history:updated", () => {
      void loadHistory();
    });
    return () => off();
  }, []);

  const handleSend = async () => {
    setLoading(true);
    setError(null);
    setNotice(null);
    try {
      const req = new model.RequestInput({
        method,
        url,
        headers,
        body,
        timeoutSec: 15,
      });
      const res = await SendRequest(req);
      setResponse(res);
    } catch (err) {
      setError(String(err));
    } finally {
      setLoading(false);
    }
  };

  const handleExport = async () => {
    if (!response) return;
    const saved = await ExportResponse(response.body, response.isJson);
    if (saved) {
      setNotice(`저장 완료: ${saved}`);
    }
  };

  const handleSelectHistory = (item: model.HistoryItem) => {
    setMethod(item.request.method);
    setUrl(item.request.url);
    setHeaders(item.request.headers ?? []);
    setBody(item.request.body ?? "");
  };

  const handleDeleteHistory = async (id: string) => {
    const updated = await DeleteHistory(id);
    setHistory(updated ?? []);
  };

  return (
    <div className="layout">
      <aside className="sidebar">
        <h2>히스토리</h2>
        <ul>
          {history.map((item) => (
            <li key={item.id}>
              <button onClick={() => handleSelectHistory(item)}>
                <strong>{item.request.method}</strong> {item.request.url}
                <small>
                  {item.statusCode} · {item.durationMs}ms
                </small>
              </button>
              <button
                aria-label="기록 삭제"
                onClick={() => void handleDeleteHistory(item.id)}
              >
                ×
              </button>
            </li>
          ))}
        </ul>
      </aside>

      <main className="workspace">
        <div className="request-bar">
          <select value={method} onChange={(e) => setMethod(e.target.value)}>
            {METHODS.map((m) => (
              <option key={m} value={m}>
                {m}
              </option>
            ))}
          </select>
          <input
            type="url"
            value={url}
            onChange={(e) => setUrl(e.target.value)}
            placeholder="https://api.example.com/v1/items"
          />
          <button disabled={loading} onClick={() => void handleSend()}>
            {loading ? "전송 중..." : "전송"}
          </button>
        </div>

        {method !== "GET" && (
          <textarea
            value={body}
            onChange={(e) => setBody(e.target.value)}
            placeholder='{"hello": "wails"}'
            rows={6}
          />
        )}

        {error && <p className="error">{error}</p>}
        {notice && <p className="notice">{notice}</p>}

        {response && (
          <section className="response-panel">
            <header>
              <span>{response.statusText}</span>
              <span>{response.durationMs} ms</span>
              <span>{response.sizeBytes} bytes</span>
              <button onClick={() => void handleExport()}>파일로 저장</button>
            </header>
            <pre>{response.body}</pre>
          </section>
        )}
      </main>
    </div>
  );
}
```

> **팁**: `useEffect`에서 `EventsOn`이 반환하는 구독 해제 함수(`off`)를 cleanup에서 호출해야 React StrictMode의 이중 마운트 환경에서도 히스토리가 두 번 조회되는 일을 막을 수 있습니다.

---

## 요약

- Go 도메인 모델(`internal/model`), HTTP 실행기(`internal/httpclient`), 히스토리 저장소(`internal/history`)를 분리하고 `App`을 얇은 바인딩 어댑터로 설계했습니다.
- Go `net/http` 실행기로 요청을 보내므로 브라우저 CORS 제약을 받지 않으며, 타임아웃과 최대 응답 크기(5MB) 제한으로 안정성을 지켰습니다.
- 히스토리는 `sync.Mutex`와 임시 파일 + `os.Rename` 원자적 저장으로 데이터 손상을 방지했습니다.
- `EventsOn` / `EventsEmit`으로 백엔드 저장 완료와 UI 목록 갱신을 느슨하게 결합하고, `SaveFileDialog`로 네이티브 파일 내보내기를 완성했습니다.

---

## 연습문제

1. **요청 헤더 편집 UI 추가**: `App.tsx`에 헤더 행 추가/삭제/수정 UI를 구현해 `Authorization: Bearer <token>` 헤더를 손쉽게 넣고 보낼 수 있게 확장해 보세요.
2. **요청 취소 기능**: `Runner.Execute`에 전달되는 컨텍스트를 `context.WithCancel`로 감싸고, `App.CancelCurrentRequest()` 바인딩 메서드를 추가해 느린 API 호출을 UI 버튼으로 중단할 수 있게 만들어 보세요.
3. **민감 헤더 마스킹**: 히스토리를 JSON으로 저장할 때 `Authorization`, `Cookie`, `X-API-Key` 헤더 값은 `"***"`로 마스킹해 저장하도록 `internal/history/store.go`를 보완해 보세요.
4. **cURL 명령어 복사**: 현재 요청 스펙을 `curl -X POST ...` 문자열로 변환해 `runtime.ClipboardSetText`로 복사하는 기능을 추가해 보세요.
5. **단위 테스트 작성**: `net/http/httptest.NewServer`를 사용해 `httpclient.Runner`가 상태 코드, JSON 자동 들여쓰기, 타임아웃 에러, 5MB 초과 응답 절단을 올바르게 처리하는지 테스트해 보세요.

---

📖 [◀ 이전: 17장. 프로덕션 빌드, 서명과 패키징](ch17-프로덕션빌드서명과패키징.md) | [목차](00-목차.md) | [다음: 부록. Wails 빠른 참조 ▶](appendix-부록.md)
