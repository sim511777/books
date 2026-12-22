# 14장. 백그라운드 워커와 HTTP/SSE 연동

📖 [◀ 이전: 13장. 설정 저장, JSON과 SQLite 연동](ch13-설정저장JSON과SQLite연동.md) | [목차](00-목차.md) | [다음: 15장. 보안 모델, IPC 설계와 에러 전략 ▶](ch15-보안모델IPC설계와에러전략.md)

---

데스크톱 앱은 파일 일괄 변환, 대용량 검색, 외부 REST API 호출, 실시간 스트리밍 수신처럼 시간이 오래 걸리는 작업을 자주 수행합니다. 이런 작업을 TypeScript 프론트엔드에서 직접 처리하면 브라우저와 동일한 **CORS(Cross-Origin Resource Sharing) 제약**에 부딪히거나, API 키가 프론트엔드 번들에 그대로 노출되며, UI 스레드가 버벅이는 문제가 발생합니다.

Wails 앱의 큰 강점은 **Go의 고루틴(goroutine)과 `net/http` 표준 라이브러리**를 백그라운드 엔진으로 사용할 수 있다는 점입니다. Go에서 실행하는 HTTP 요청은 OS 웹뷰의 CORS 정책을 받지 않으며, 고루틴과 `context.WithCancel`을 조합하면 여러 작업을 안전하게 실행·취소하면서 `runtime.EventsEmit`으로 진행률을 프론트엔드에 실시간 스트리밍할 수 있습니다.

이번 장에서는 장시간 백그라운드 워커 관리, 동시성 제한 작업 풀, CORS를 완전히 회피하는 Go REST API 프록시, 그리고 SSE(Server-Sent Events) 스트리밍 연동 패턴을 차례로 구현합니다.

---

## 14.1 고루틴 워커 패턴과 `context.WithCancel`

바인딩 메서드가 동기적으로 오래 실행되면 프론트엔드의 `await`가 끝날 때까지 응답을 기다릴 뿐 중간 진행률을 알 수 없고, 사용자가 **취소 버튼**을 눌러도 작업을 멈추기 어렵습니다. 따라서 시간이 걸리는 작업은 다음과 같은 비동기 패턴으로 설계합니다.

1. 프론트엔드가 `StartJob(jobID, ...)`을 호출합니다.
2. Go 백엔드는 `context.WithCancel`로 작업 전용 컨텍스트를 만들고 고루틴을 시작한 뒤 **즉시 반환**합니다.
3. 고루틴은 작업 진행률과 최종 결과를 `runtime.EventsEmit`으로 프론트엔드에 전달합니다.
4. 사용자가 취소를 누르거나 앱이 종료(`OnShutdown`)될 때 `cancel()`을 호출해 고루틴을 깨끗하게 정리합니다.

```go
// internal/worker/manager.go
package worker

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/wailsapp/wails/v2/pkg/runtime"
)

type JobEvent struct {
	JobID    string `json:"jobId"`
	Status   string `json:"status"`   // "running" | "completed" | "canceled" | "failed"
	Progress int    `json:"progress"` // 0 ~ 100
	Message  string `json:"message"`
}

type Manager struct {
	appCtx  context.Context
	mu      sync.Mutex
	cancels map[string]context.CancelFunc
	wg      sync.WaitGroup
}

func NewManager(appCtx context.Context) *Manager {
	return &Manager{
		appCtx:  appCtx,
		cancels: make(map[string]context.CancelFunc),
	}
}

func (m *Manager) StartSyncJob(jobID string, totalSteps int) error {
	if totalSteps <= 0 {
		return fmt.Errorf("totalSteps는 1 이상이어야 합니다")
	}

	m.mu.Lock()
	if _, exists := m.cancels[jobID]; exists {
		m.mu.Unlock()
		return fmt.Errorf("이미 실행 중인 작업입니다: %s", jobID)
	}
	jobCtx, cancel := context.WithCancel(m.appCtx)
	m.cancels[jobID] = cancel
	m.wg.Add(1)
	m.mu.Unlock()

	go func() {
		defer m.wg.Done()
		defer func() {
			m.mu.Lock()
			delete(m.cancels, jobID)
			m.mu.Unlock()
		}()

		for step := 1; step <= totalSteps; step++ {
			select {
			case <-jobCtx.Done():
				runtime.EventsEmit(m.appCtx, "job:progress", JobEvent{
					JobID:    jobID,
					Status:   "canceled",
					Progress: (step - 1) * 100 / totalSteps,
					Message:  "사용자에 의해 작업이 취소되었습니다.",
				})
				return
			case <-time.After(150 * time.Millisecond):
				// 실제 파일 처리나 네트워크 작업 위치
				progress := step * 100 / totalSteps
				runtime.EventsEmit(m.appCtx, "job:progress", JobEvent{
					JobID:    jobID,
					Status:   "running",
					Progress: progress,
					Message:  fmt.Sprintf("%d / %d 단계 처리 중", step, totalSteps),
				})
			}
		}

		runtime.EventsEmit(m.appCtx, "job:progress", JobEvent{
			JobID:    jobID,
			Status:   "completed",
			Progress: 100,
			Message:  "작업이 완료되었습니다.",
		})
	}()

	return nil
}

func (m *Manager) CancelJob(jobID string) bool {
	m.mu.Lock()
	cancel, exists := m.cancels[jobID]
	m.mu.Unlock()
	if !exists {
		return false
	}
	cancel()
	return true
}

// Shutdown은 앱 종료 시 실행 중인 모든 워커에 취소를 요청하고 종료를 대기합니다.
func (m *Manager) Shutdown() {
	m.mu.Lock()
	for _, cancel := range m.cancels {
		cancel()
	}
	m.mu.Unlock()
	m.wg.Wait()
}
```

> **참고**: `time.After`는 루프에서 짧은 간격으로 반복될 때 타이머가 GC될 때까지 메모리를 잠깐 유지할 수 있습니다. 매우 빠른 루프라면 `time.NewTicker`를 생성하고 `defer ticker.Stop()`으로 정리하는 편이 더 효율적입니다.

---

## 14.2 작업 풀과 동시성 제어

파일 1,000개를 동시에 변환하거나 외부 API 500건을 한꺼번에 호출하면 메모리 급증이나 원격 서버의 속도 제한(Rate Limit, HTTP 429)을 유발합니다. 이럴 때는 **버퍼드 채널을 세마포어(semaphore)처럼 사용**하거나 고정 크기 워커 풀로 동시 실행 개수를 제한합니다.

```go
// internal/worker/pool.go
package worker

import (
	"context"
	"sync"
)

type TaskResult[T any] struct {
	Index int
	Value T
	Err   error
}

// RunLimited는 items를 최대 concurrency개씩 동시에 처리합니다.
func RunLimited[In any, Out any](
	ctx context.Context,
	items []In,
	concurrency int,
	fn func(ctx context.Context, item In) (Out, error),
) []TaskResult[Out] {
	if concurrency <= 0 {
		concurrency = 1
	}

	results := make([]TaskResult[Out], len(items))
	sem := make(chan struct{}, concurrency)
	var wg sync.WaitGroup

	for i, item := range items {
		if ctx.Err() != nil {
			results[i] = TaskResult[Out]{Index: i, Err: ctx.Err()}
			continue
		}

		wg.Add(1)
		sem <- struct{}{} // 슬롯 확보 (가득 차 있으면 대기)

		go func(idx int, v In) {
			defer wg.Done()
			defer func() { <-sem }() // 슬롯 반환

			out, err := fn(ctx, v)
			results[idx] = TaskResult[Out]{
				Index: idx,
				Value: out,
				Err:   err,
			}
		}(i, item)
	}

	wg.Wait()
	return results
}
```

Go 1.22+ 제네릭으로 작성했기 때문에 URL 헬스 체크, 이미지 썸네일 생성, 파일 해시 계산 등 어떤 작업에도 동일한 동시성 제어 코드를 재사용할 수 있습니다.

---

## 14.3 Go HTTP 클라이언트를 이용한 REST API 프록시

Wails 프론트엔드(WebView)는 일반적으로 `wails://wails.localhost`나 `http://wails.localhost` 같은 출처(origin)에서 실행됩니다. 따라서 프론트엔드가 `fetch("https://api.example.com/data")`를 직접 호출하면 상대 서버가 CORS 헤더를 내려주지 않는 이상 브라우저가 응답을 차단합니다.

이를 해결하는 가장 깔끔한 패턴은 **Go 백엔드를 내부 REST API 프록시로 사용**하는 것입니다.

| 비교 항목 | 프론트엔드 `fetch()` 직접 호출 | Go 백엔드 프록시 호출 |
| :--- | :--- | :--- |
| CORS 제약 | 적용됨 (외부 API 차단 가능) | 적용되지 않음 |
| 인증 토큰/API 키 관리 | 번들에 노출될 위험 | Go 메모리·OS 키링에 보관 가능 |
| 타임아웃/재시도/캐싱 | 웹뷰 제한을 받음 | `http.Client`로 정밀 제어 |
| 바이너리/대용량 응답 | JS 메모리 부담 큼 | 파일로 직접 스트리밍 가능 |

### 타임아웃과 응답 크기 제한이 있는 HTTP 클라이언트

Go의 기본 `http.DefaultClient`는 **타임아웃이 무제한(0)**입니다. 프로덕션 데스크톱 앱에서는 반드시 전용 `http.Client`를 만들고, 예상치 못한 초대형 응답으로 메모리가 고갈되지 않도록 `io.LimitReader`로 본문 크기를 제한합니다.

```go
// internal/httpproxy/client.go
package httpproxy

import (
	"bytes"
	"context"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"strings"
	"time"
)

const MaxResponseBodyBytes = 5 * 1024 * 1024 // 5MB

type Request struct {
	Method  string            `json:"method"`
	URL     string            `json:"url"`
	Headers map[string]string `json:"headers"`
	Body    string            `json:"body"`
	Timeout int               `json:"timeoutMs"` // 0이면 기본 15초
}

type Response struct {
	StatusCode int               `json:"statusCode"`
	Status     string            `json:"status"`
	Headers    map[string]string `json:"headers"`
	Body       string            `json:"body"`
	DurationMs int64             `json:"durationMs"`
	Truncated  bool              `json:"truncated"`
}

type Client struct {
	http *http.Client
}

func NewClient() *Client {
	transport := &http.Transport{
		MaxIdleConns:        100,
		MaxIdleConnsPerHost: 10,
		IdleConnTimeout:     90 * time.Second,
	}
	return &Client{
		http: &http.Client{
			Transport: transport,
			Timeout:   30 * time.Second,
		},
	}
}

func (c *Client) Do(ctx context.Context, req Request) (Response, error) {
	parsedURL, err := url.Parse(strings.TrimSpace(req.URL))
	if err != nil || (parsedURL.Scheme != "http" && parsedURL.Scheme != "https") {
		return Response{}, errors.New("올바른 http 또는 https URL을 입력해 주세요")
	}

	method := strings.ToUpper(strings.TrimSpace(req.Method))
	if method == "" {
		method = http.MethodGet
	}

	timeout := 15 * time.Second
	if req.Timeout > 0 {
		timeout = time.Duration(req.Timeout) * time.Millisecond
	}
	reqCtx, cancel := context.WithTimeout(ctx, timeout)
	defer cancel()

	var bodyReader io.Reader
	if req.Body != "" {
		bodyReader = bytes.NewBufferString(req.Body)
	}

	httpReq, err := http.NewRequestWithContext(reqCtx, method, parsedURL.String(), bodyReader)
	if err != nil {
		return Response{}, fmt.Errorf("HTTP 요청 생성 실패: %w", err)
	}
	for k, v := range req.Headers {
		if strings.TrimSpace(k) != "" {
			httpReq.Header.Set(k, v)
		}
	}

	start := time.Now()
	resp, err := c.http.Do(httpReq)
	if err != nil {
		return Response{}, fmt.Errorf("HTTP 요청 실패: %w", err)
	}
	defer resp.Body.Close()

	limited := io.LimitReader(resp.Body, MaxResponseBodyBytes+1)
	rawBody, err := io.ReadAll(limited)
	if err != nil {
		return Response{}, fmt.Errorf("응답 본문 읽기 실패: %w", err)
	}

	truncated := false
	if len(rawBody) > MaxResponseBodyBytes {
		rawBody = rawBody[:MaxResponseBodyBytes]
		truncated = true
	}

	respHeaders := make(map[string]string, len(resp.Header))
	for k, vals := range resp.Header {
		respHeaders[k] = strings.Join(vals, ", ")
	}

	return Response{
		StatusCode: resp.StatusCode,
		Status:     resp.Status,
		Headers:    respHeaders,
		Body:       string(rawBody),
		DurationMs: time.Since(start).Milliseconds(),
		Truncated:  truncated,
	}, nil
}
```

> **참고**: 18장에서 만들 실전 프로젝트(REST API 테스터)에서도 이와 거의 동일한 프록시 구조를 확장해 히스토리 저장 및 내보내기를 결합하게 됩니다.

---

## 14.4 SSE(Server-Sent Events) 스트리밍 연동

AI 채팅 응답이나 실시간 로그 스트림처럼 서버가 **한 번의 HTTP 요청으로 데이터를 계속 흘려보내는 경우**에는 SSE(`text/event-stream`)를 많이 사용합니다. Go에서 SSE 스트림을 읽고 Wails 이벤트 버스로 프론트엔드에 중계하면, CORS 걱정 없이 깔끔한 실시간 UI를 구성할 수 있습니다.

SSE 응답은 빈 줄(`\n\n`)로 각 이벤트를 구분하며 `event:`와 `data:` 필드를 포함합니다.

```go
// internal/httpproxy/sse.go
package httpproxy

import (
	"bufio"
	"context"
	"fmt"
	"net/http"
	"strings"
)

type SSEMessage struct {
	Event string `json:"event"`
	Data  string `json:"data"`
}

// StreamSSE는 text/event-stream 응답을 읽어 이벤트 단위로 onMessage를 호출합니다.
func StreamSSE(
	ctx context.Context,
	client *http.Client,
	targetURL string,
	headers map[string]string,
	onMessage func(SSEMessage),
) error {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, targetURL, nil)
	if err != nil {
		return fmt.Errorf("SSE 요청 생성 실패: %w", err)
	}
	req.Header.Set("Accept", "text/event-stream")
	req.Header.Set("Cache-Control", "no-cache")
	for k, v := range headers {
		req.Header.Set(k, v)
	}

	resp, err := client.Do(req)
	if err != nil {
		return fmt.Errorf("SSE 연결 실패: %w", err)
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("SSE 서버 오류: %s", resp.Status)
	}

	scanner := bufio.NewScanner(resp.Body)
	// 기본 64KB 버퍼보다 큰 JSON 라인도 받을 수 있도록 최대 1MB로 확장
	scanner.Buffer(make([]byte, 0, 64*1024), 1024*1024)

	var eventName string
	var dataLines []string

	flush := func() {
		if len(dataLines) == 0 && eventName == "" {
			return
		}
		if eventName == "" {
			eventName = "message"
		}
		onMessage(SSEMessage{
			Event: eventName,
			Data:  strings.Join(dataLines, "\n"),
		})
		eventName = ""
		dataLines = nil
	}

	for scanner.Scan() {
		line := scanner.Text()
		if line == "" {
			flush()
			continue
		}
		if strings.HasPrefix(line, ":") {
			// 서버 주석/하트비트 무시
			continue
		}
		if val, ok := strings.CutPrefix(line, "event:"); ok {
			eventName = strings.TrimSpace(val)
		} else if val, ok := strings.CutPrefix(line, "data:"); ok {
			dataLines = append(dataLines, strings.TrimSpace(val))
		}
	}

	// 스트림이 끝날 때 버퍼에 남은 이벤트 처리
	flush()
	if err := scanner.Err(); err != nil && ctx.Err() == nil {
		return fmt.Errorf("SSE 스트림 읽기 실패: %w", err)
	}
	return nil
}
```

> **주의**: SSE 스트림 전용 `http.Client`에는 `Timeout`을 전체 요청 시간(예: 15초)으로 걸면 연결이 정상인 상태에서도 15초 뒤 강제로 끊어집니다. 대신 `http.Transport`의 `ResponseHeaderTimeout`을 설정하고, 전체 수명은 `context.WithCancel`로 제어하세요.

---

## 14.5 TypeScript 프론트엔드 연동과 생명주기 정리

프론트엔드에서는 작업 시작/취소 바인딩을 호출하고, `EventsOn`으로 수신한 이벤트를 상태에 반영합니다. 컴포넌트가 언마운트될 때는 반드시 `EventsOn`이 반환한 **구독 해제 함수**를 호출해 중복 리스너와 메모리 누수를 방지해야 합니다.

```ts
// frontend/src/services/jobs.ts
import { EventsOn } from '../../wailsjs/runtime/runtime';
import { StartSyncJob, CancelJob, ProxyHTTP } from '../../wailsjs/go/main/App';

export interface JobEvent {
  jobId: string;
  status: 'running' | 'completed' | 'canceled' | 'failed';
  progress: number;
  message: string;
}

export function subscribeJobProgress(handler: (ev: JobEvent) => void): () => void {
  // 반환되는 함수를 컴포넌트 cleanup 시점에 호출하면 리스너가 해제됩니다.
  return EventsOn('job:progress', (payload: JobEvent) => {
    handler(payload);
  });
}

export async function runSyncWithCancel(jobId: string, steps: number): Promise<void> {
  await StartSyncJob(jobId, steps);
}

export async function abortSync(jobId: string): Promise<boolean> {
  return CancelJob(jobId);
}

export async function fetchViaGo(url: string) {
  return ProxyHTTP({
    method: 'GET',
    url,
    headers: { Accept: 'application/json' },
    body: '',
    timeoutMs: 10000,
  });
}
```

React를 사용하는 경우 `useEffect`의 cleanup 함수로 구독 해제 함수를 그대로 돌려주면 됩니다.

```ts
import { useEffect, useState } from 'react';
import { JobEvent, subscribeJobProgress } from '../services/jobs';

export function useJobStatus() {
  const [event, setEvent] = useState<JobEvent | null>(null);

  useEffect(() => {
    const unsubscribe = subscribeJobProgress((ev) => setEvent(ev));
    return () => {
      unsubscribe();
    };
  }, []);

  return event;
}
```

---

## 14.6 자주 발생하는 실수와 모범 사례

1. **`resp.Body.Close()` 누락**: HTTP 응답 본문을 닫지 않으면 TCP 커넥션과 파일 디스크립터가 누수되어 잠시 뒤 모든 요청이 멈출 수 있습니다.
2. **타임아웃 없는 `http.DefaultClient` 사용**: 응답 없는 서버에 걸리면 고루틴이 영구히 대기합니다. 요청별 `context.WithTimeout`을 반드시 설정하세요.
3. **고루틴 간 맵(Map) 동시 접근**: Go의 기본 `map`은 동시 쓰기에 안전하지 않으며 패닉을 일으킵니다. 작업 취소 맵은 `sync.Mutex`로 보호하세요.
4. **과도한 이벤트 발행(Event Flooding)**: 초당 수천 번 `EventsEmit`을 호출하면 WebView 직렬화 비용 때문에 UI가 느려집니다. 진행률은 최소 50~100ms 간격 또는 1% 이상 변했을 때만 발행(Throttle)하세요.
5. **앱 종료 시 워커 미정리**: `OnShutdown`에서 `manager.Shutdown()`을 호출하지 않으면 파일이 절반만 쓰인 채 프로세스가 강제 종료될 수 있습니다.

---

## 요약

- 장시간 작업은 바인딩 메서드를 블로킹하지 말고 `context.WithCancel` 기반 고루틴으로 실행한 뒤 `runtime.EventsEmit`으로 진행률을 전달합니다.
- 여러 작업을 병렬로 처리할 때는 버퍼드 채널 세마포어나 워커 풀로 동시 실행 개수를 제한합니다.
- 외부 REST API 호출을 Go 백엔드 프록시로 옮기면 CORS 제약을 회피하고 타임아웃·응답 크기 제한·인증 정보 관리를 안전하게 수행할 수 있습니다.
- SSE(`text/event-stream`)는 `http.Client` 전체 `Timeout` 대신 컨텍스트로 취소하고, `bufio.Scanner` 버퍼 크기를 넉넉히 잡아 안정적으로 파싱합니다.
- TypeScript에서는 `EventsOn`이 반환하는 구독 해제 함수를 반드시 호출해 중복 이벤트 수신과 메모리 누수를 예방합니다.

## 연습문제

1. **진행률 스로틀링**: `StartSyncJob`이 `totalSteps = 10000`처럼 매우 큰 값으로 호출되어도 `job:progress` 이벤트가 최소 100ms 간격으로만 발행되도록 `time.Time` 기반 스로틀링을 추가해 보세요.
2. **REST API 재시도 정책**: `httpproxy.Client.Do`에 `502`/`503`/`504` 응답 또는 일시적 네트워크 에러가 발생했을 때 최대 2회 지수 백오프(예: 300ms → 900ms)로 재시도하는 옵션을 추가해 보세요. (단, `POST` 등 멱등하지 않은 메서드는 기본 제외)
3. **워커 풀과 UI 연동**: `RunLimited`를 이용해 여러 URL의 응답 상태 코드와 소요 시간을 동시성 3으로 검사하고, 완료될 때마다 개별 결과를 이벤트로 UI 테이블에 스트리밍하는 도구를 구현해 보세요.
4. **SSE 재연결(Last-Event-ID)**: `StreamSSE`에서 `id:` 필드를 파싱해 저장하고, 일시적 연결 끊김 시 `Last-Event-ID` 헤더를 포함해 자동 재연결하도록 확장해 보세요.
5. **안전한 종료 테스트**: 실행 중인 백그라운드 작업이 있는 상태에서 창을 닫을 때, `OnShutdown`의 `manager.Shutdown()`이 `canceled` 상태를 정리하고 정상 종료되는지 로그로 확인해 보세요.

---

📖 [◀ 이전: 13장. 설정 저장, JSON과 SQLite 연동](ch13-설정저장JSON과SQLite연동.md) | [목차](00-목차.md) | [다음: 15장. 보안 모델, IPC 설계와 에러 전략 ▶](ch15-보안모델IPC설계와에러전략.md)
