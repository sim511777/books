# 12장. 자산 핸들러(AssetServer)와 로컬 리소스

📖 [◀ 이전: 11장. Go 컨텍스트, 생명주기와 종료 처리](ch11-Go컨텍스트생명주기와종료처리.md) | [목차](00-목차.md) | [다음: 13장. 설정 저장, JSON과 SQLite 연동 ▶](ch13-설정저장JSON과SQLite연동.md)

---

지금까지 프론트엔드와 Go 사이의 데이터 교환은 주로 바인딩 메서드(JSON IPC)와 이벤트로 처리했습니다. 하지만 이미지 갤러리, 마크다운 뷰어의 로컬 첨부 이미지, 동영상/오디오 플레이어, PDF 미리보기처럼 **대용량 바이너리 리소스**를 JSON Base64 문자열로 인코딩해 IPC로 주고받으면 메모리 사용량과 직렬화 비용이 급격히 커집니다.

Wails v2는 `assetserver.Options`를 통해 내장 웹 서버(`http.Handler`)를 제공합니다. 별도의 TCP 포트를 열지 않고도 OS 웹뷰의 요청을 Go 표준 `net/http` 핸들러로 직접 처리할 수 있습니다. 이 장에서는 `embed.FS` 정적 자산 제공 원리부터 커스텀 `Middleware`와 `Handler`, 그리고 안전한 로컬 이미지·미디어 스트리밍 패턴을 살펴봅니다.

## 1. `AssetServer`의 구조와 동작 방식

Wails v2의 `github.com/wailsapp/wails/v2/pkg/options/assetserver` 패키지는 `Options` 구조체를 통해 웹뷰의 모든 리소스 요청을 처리합니다.

```go
type Options struct {
    Assets     fs.FS
    Handler    http.Handler
    Middleware Middleware
}
```

각 필드의 역할은 다음과 같습니다.

| 필드 | 타입 | 역할 |
| --- | --- | --- |
| `Assets` | `fs.FS` | 일반적으로 `//go:embed all:frontend/dist`로 포함된 빌드 산출물(HTML, JS, CSS, 아이콘) |
| `Handler` | `http.Handler` | `Assets`에서 찾지 못한 요청(예: 동적 API, 로컬 미디어)을 처리하는 폴백 핸들러 |
| `Middleware` | `func(next http.Handler) http.Handler` | 모든 요청의 앞단에서 가로채어 로깅, 보안 헤더 추가, 특정 경로 라우팅을 수행하는 미들웨어 |

### 요청 처리 순서

웹뷰가 `/index.html`이나 `/local-media/abc123` 같은 경로를 요청하면 다음 순서로 처리됩니다.

1. `Middleware`가 등록되어 있다면 가장 먼저 실행됩니다.
2. 미들웨어가 `next.ServeHTTP(w, r)`를 호출하면 Wails는 먼저 `Assets`(`embed.FS`)에서 파일을 찾습니다.
3. 파일이 존재하면 올바른 `Content-Type`과 함께 응답합니다.
4. 파일이 존재하지 않으면 `Handler`가 등록되어 있을 경우 `Handler.ServeHTTP(w, r)`로 요청을 넘깁니다.

> **참고**: `//go:embed all:frontend/dist`에서 `all:` 접두사를 붙이는 이유는 점(`.`)으로 시작하는 숨김 파일이나 밑줄(`_`)로 시작하는 빌드 산출물까지 빠짐없이 임베드하기 위해서입니다.

## 2. 로컬 이미지·미디어 스트리밍이 필요한 이유

예를 들어 사용자가 `OpenFileDialog`로 200MB짜리 MP4 동영상을 열었을 때, 두 가지 방법을 비교해 보겠습니다.

| 방식 | 장점 | 단점 |
| --- | --- | --- |
| Go 바인딩 + Base64 반환 | 구현이 단순함 | 메모리 약 33% 증가, IPC 병목, 동영상 탐색(Range) 불가 |
| `AssetServer` + `http.ServeContent` | **스트리밍**, 메모리 최소화, HTTP Range 탐색 자동 지원 | 경로 검증 및 보안 토큰 설계 필요 |

즉, 작은 아이콘이나 짧은 텍스트는 바인딩으로 충분하지만, 사용자 디스크의 이미지·오디오·비디오·대용량 파일은 반드시 `AssetServer`로 제공하는 것이 올바른 선택입니다.

## 3. 안전한 로컬 파일 제공 핸들러 설계

커스텀 `AssetServer` 핸들러를 작성할 때 가장 흔하고 위험한 실수는 다음과 같이 쿼리 파라미터로 받은 경로를 검증 없이 바로 여는 것입니다.

```go
// 나쁜 예: 임의의 시스템 파일이 그대로 노출되는 취약한 코드
func badHandler(w http.ResponseWriter, r *http.Request) {
    path := r.URL.Query().Get("path")
    http.ServeFile(w, r, path) // 절대 사용하지 마세요!
}
```

이 대신 **등록된 토큰(ID) 기반 방식**을 사용하면 보안과 편의성을 모두 챙길 수 있습니다.

1. 사용자가 `OpenFileDialog` 등으로 파일을 선택하면 Go가 파일 경로에 랜덤 ID(토큰)를 발급해 `map[string]string`에 저장합니다.
2. Go는 프론트엔드에 실제 파일 경로 대신 **`/local-media/<id>`** URL만 돌려줍니다.
3. 웹뷰가 `<img src="/local-media/<id>">` 또는 `<video src="/local-media/<id>" controls>`를 요청하면, Go 핸들러는 `map`에서 ID에 해당하는 실제 경로를 찾아 `http.ServeContent`로 안전하게 스트리밍합니다.

### Go 구현 예제 (`MediaServer`)

```go
package main

import (
	"crypto/rand"
	"encoding/hex"
	"net/http"
	"os"
	"path/filepath"
	"strings"
	"sync"
)

const mediaRoutePrefix = "/local-media/"

type MediaServer struct {
	mu      sync.RWMutex
	entries map[string]string // token -> 절대 경로
}

func NewMediaServer() *MediaServer {
	return &MediaServer{
		entries: make(map[string]string),
	}
}

// Register는 로컬 파일 경로를 등록하고 웹뷰에서 사용할 안전한 URL을 반환합니다.
func (m *MediaServer) Register(absPath string) (string, error) {
	cleaned := filepath.Clean(absPath)
	info, err := os.Stat(cleaned)
	if err != nil {
		return "", err
	}
	if info.IsDir() {
		return "", os.ErrInvalid
	}

	buf := make([]byte, 16)
	if _, err := rand.Read(buf); err != nil {
		return "", err
	}
	token := hex.EncodeToString(buf)

	m.mu.Lock()
	m.entries[token] = cleaned
	m.mu.Unlock()

	return mediaRoutePrefix + token, nil
}

// Clear는 등록된 모든 미디어 토큰을 해제합니다.
func (m *MediaServer) Clear() {
	m.mu.Lock()
	clear(m.entries) // Go 1.21+ 내장 clear 함수
	m.mu.Unlock()
}

func (m *MediaServer) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet && r.Method != http.MethodHead {
		http.Error(w, "허용되지 않은 메서드", http.StatusMethodNotAllowed)
		return
	}

	token := strings.TrimPrefix(r.URL.Path, mediaRoutePrefix)
	if token == "" || strings.Contains(token, "/") {
		http.NotFound(w, r)
		return
	}

	m.mu.RLock()
	filePath, ok := m.entries[token]
	m.mu.RUnlock()
	if !ok {
		http.NotFound(w, r)
		return
	}

	file, err := os.Open(filePath)
	if err != nil {
		http.NotFound(w, r)
		return
	}
	defer file.Close()

	info, err := file.Stat()
	if err != nil || info.IsDir() {
		http.NotFound(w, r)
		return
	}

	// 캐시 제어 및 MIME 스니핑 방지 헤더
	w.Header().Set("X-Content-Type-Options", "nosniff")
	w.Header().Set("Cache-Control", "no-store")

	// http.ServeContent는 Content-Type 추론과 HTTP Range(스트리밍 탐색)를 자동 처리합니다.
	http.ServeContent(w, r, info.Name(), info.ModTime(), file)
}
```

`http.ServeContent`를 사용하면 다음 이점을 별도 코드 없이 얻습니다.

- 파일 확장자와 내용에 따른 `Content-Type` 자동 설정
- `206 Partial Content` 및 `Accept-Ranges: bytes` 지원으로 동영상·오디오 구간 이동(Seek) 가능
- `HEAD` 요청 자동 처리

## 4. `Middleware` 활용: 보안 헤더, 로깅, 경로 분기

`assetserver.Options.Middleware`는 모든 요청을 감싸기 때문에 로깅, 보안 헤더 주입, 특정 경로 가로채기에 매우 유용합니다.

```go
package main

import (
	"log/slog"
	"net/http"
	"strings"
	"time"

	"github.com/wailsapp/wails/v2/pkg/options/assetserver"
)

func buildAssetServerOptions(assets fs.FS, media *MediaServer) *assetserver.Options {
	return &assetserver.Options{
		Assets:  assets,
		Handler: media,
		Middleware: func(next http.Handler) http.Handler {
			return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
				start := time.Now()

				// 공통 보안 헤더 부여
				w.Header().Set("X-Content-Type-Options", "nosniff")

				// /local-media/ 경로는 embed.FS 탐색을 건너뛰고 즉시 MediaServer로 전달
				if strings.HasPrefix(r.URL.Path, mediaRoutePrefix) {
					media.ServeHTTP(w, r)
					slog.Debug("로컬 미디어 요청",
						"method", r.Method,
						"path", r.URL.Path,
						"elapsed", time.Since(start),
					)
					return
				}

				next.ServeHTTP(w, r)
			})
		},
	}
}
```

위처럼 `Middleware`에서 `strings.HasPrefix(r.URL.Path, mediaRoutePrefix)`를 먼저 분기하면, 정적 자산(`embed.FS`)을 뒤질 필요 없이 곧바로 `MediaServer`가 응답하므로 성능과 명확성이 높아집니다.

### `main.go` 및 `App` 바인딩 연결

```go
func (a *App) OpenMediaFile() (map[string]string, error) {
	path, err := runtime.OpenFileDialog(a.ctx, runtime.OpenDialogOptions{
		Title: "이미지 또는 동영상 선택",
		Filters: []runtime.FileFilter{
			{DisplayName: "미디어 (*.png;*.jpg;*.jpeg;*.webp;*.mp4;*.webm)", Pattern: "*.png;*.jpg;*.jpeg;*.webp;*.mp4;*.webm"},
		},
	})
	if err != nil || path == "" {
		return nil, err
	}

	mediaURL, err := a.media.Register(path)
	if err != nil {
		return nil, err
	}

	return map[string]string{
		"name": filepath.Base(path),
		"url":  mediaURL,
	}, nil
}
```

`main.go`에서는 `MediaServer`를 생성해 `App`과 `AssetServer` 양쪽에 주입합니다.

```go
func main() {
	media := NewMediaServer()
	app := NewApp(media)

	err := wails.Run(&options.App{
		Title:       "로컬 미디어 뷰어",
		Width:       1080,
		Height:      720,
		AssetServer: buildAssetServerOptions(assets, media),
		OnStartup:   app.startup,
		OnShutdown:  app.shutdown,
		Bind:        []interface{}{app},
	})
	if err != nil {
		log.Fatal(err)
	}
}
```

## 5. TypeScript 프론트엔드 연동 예제

프론트엔드는 반환받은 `url`(`/local-media/<token>`)을 일반 웹 리소스처럼 `<img>`나 `<video>` 태그의 `src`에 그대로 대입합니다.

```ts
// frontend/src/services/mediaClient.ts
import { OpenMediaFile } from '../../wailsjs/go/main/App';

export interface MediaSelection {
  name: string;
  url: string;
}

export async function selectLocalMedia(): Promise<MediaSelection | null> {
  const result = await OpenMediaFile();
  if (!result || !result.url) {
    return null;
  }
  return {
    name: result.name,
    url: result.url,
  };
}

export function isVideoFile(name: string): boolean {
  return /\.(mp4|webm|mov|mkv)$/i.test(name);
}

export function renderMediaPreview(container: HTMLElement, media: MediaSelection): void {
  container.replaceChildren();

  if (isVideoFile(media.name)) {
    const video = document.createElement('video');
    video.src = media.url;
    video.controls = true;
    video.style.maxWidth = '100%';
    video.style.maxHeight = '70vh';
    container.appendChild(video);
    return;
  }

  const img = document.createElement('img');
  img.src = media.url;
  img.alt = media.name;
  img.style.maxWidth = '100%';
  img.style.maxHeight = '70vh';
  img.style.objectFit = 'contain';
  container.appendChild(img);
}
```

## 6. 개발 모드(`wails dev`)와 프로덕션 빌드 차이점

`wails dev`를 실행할 때는 Vite 같은 프론트엔드 개발 서버가 먼저 요청을 받고, 정적 파일이 없는 경로를 Wails의 `AssetServer`로 포워딩합니다. 따라서 `/local-media/<token>` 같은 경로는 개발 모드와 프로덕션 빌드 양쪽에서 동일한 상대 경로로 동작합니다.

> **팁**: 만약 `fetch('/local-media/...')` 요청이 개발 모드에서 Vite의 SPA 폴백(`index.html`)에 가로채인다면, Vite 설정의 `server.proxy` 옵션이나 Wails가 제공하는 dev server 프록시 동작을 확인해 보세요. 일반적으로 확장자가 없는 경로(`/local-media/<token>`)는 개발 환경에서도 문제없이 `AssetServer`로 전달되지만, `.png` 같은 확장자를 URL 끝에 직접 붙이면 개발 서버가 정적 파일로 오인해 404를 돌려줄 수 있으므로 **확장자 없는 토큰 URL**이 훨씬 안전합니다.

## 7. 실무 팁과 체크리스트

- **토큰 수명 관리**: 앱을 오래 실행하면서 수백 장의 이미지를 여는 갤러리 앱이라면, 더 이상 화면에 표시하지 않는 토큰을 제거하는 `Unregister(token)` 메서드를 함께 두세요.
- **MIME 타입 확인**: `http.ServeContent`는 파일 확장자 기반으로 `Content-Type`을 추정합니다. 드물게 확장자가 없거나 특이한 포맷(`.webp`, `.avif` 등)이 OS에 등록되어 있지 않으면 `mime.AddExtensionType(".webp", "image/webp")`를 초기화 시점에 호출해 보완할 수 있습니다.
- **CSP(Content Security Policy)**: 15장에서 자세히 다루겠지만, `AssetServer`로 제공하는 리소스는 앱과 **동일 출처(same-origin)**이므로 `img-src 'self'`, `media-src 'self'` 정책 아래에서도 안전하게 로드됩니다.

## 요약

- Wails v2의 `assetserver.Options`는 별도 포트 없이 Go 표준 `net/http` 핸들러로 웹뷰 요청을 처리합니다.
- `Assets`는 `//go:embed all:frontend/dist`, `Handler`는 미일치 경로 폴백, `Middleware`는 전처리·보안 헤더·라우팅 분기에 사용합니다.
- 로컬 이미지·오디오·비디오는 Base64 IPC 대신 `AssetServer`와 `http.ServeContent`를 이용해 스트리밍하면 메모리 효율과 Range 탐색 지원이 크게 좋아집니다.
- 커스텀 핸들러에서 쿼리 파라미터 경로를 그대로 열면 임의 파일 노출 취약점이 생기므로, 반드시 토큰(ID) 기반 매핑을 사용하세요.

## 연습문제

1. `MediaServer`에 `Unregister(token string)` 메서드를 추가하고, 프론트엔드에서 다른 파일로 전환할 때 이전 미디어 토큰을 해제하도록 구현해보세요.
2. `MediaServer.ServeHTTP`에서 이미지/비디오 외에 허용하지 않은 확장자가 등록되지 않도록 `Register` 메서드에 확장자 화이트리스트 검사를 추가해보세요.
3. `Middleware`를 확장해 `Content-Security-Policy` 헤더(`default-src 'self'; img-src 'self' data:; media-src 'self'`)를 모든 HTML 응답에 추가하고 개발자 도구(DevTools) Network 탭에서 확인해보세요.
4. `OpenMultipleFilesDialog`(9장)와 `MediaServer`를 결합해 여러 로컬 이미지를 한 번에 등록하고, TypeScript 그리드 갤러리로 표시하는 기능을 만들어보세요.
5. `http.ServeContent`를 사용할 때 동영상 재생 중 탐색 바(Seek)를 이동하면 Network 탭에 어떤 HTTP 상태 코드(`206 Partial Content`)와 헤더(`Range`, `Content-Range`)가 오가는지 관찰하고 정리해보세요.

---

📖 [◀ 이전: 11장. Go 컨텍스트, 생명주기와 종료 처리](ch11-Go컨텍스트생명주기와종료처리.md) | [목차](00-목차.md) | [다음: 13장. 설정 저장, JSON과 SQLite 연동 ▶](ch13-설정저장JSON과SQLite연동.md)
