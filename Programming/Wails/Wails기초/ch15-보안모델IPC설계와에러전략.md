# 15장. 보안 모델, IPC 설계와 에러 전략

📖 [◀ 이전: 14장. 백그라운드 워커와 HTTP/SSE 연동](ch14-백그라운드워커와HTTP연동.md) | [목차](00-목차.md) | [다음: 16장. 테스트, 로깅과 디버깅 ▶](ch16-테스트로깅과디버깅.md)

---

Wails 앱은 겉보기에는 HTML/CSS/TypeScript 웹 앱이지만, 내부적으로는 **OS 파일 시스템과 네트워크에 자유롭게 접근하는 Go 바이너리**와 직결되어 있습니다. 만약 프론트엔드에서 XSS(Cross-Site Scripting) 취약점이 발생했는데 백엔드 바인딩 API가 너무 포괄적으로 열려 있다면, 단순한 스크립트 삽입이 곧 **임의 파일 열람이나 명령 실행**으로 이어질 수 있습니다.

또한 에러 처리 전략이 없으면 Go 내부의 데이터베이스 경로, SQL 쿼리, 스택 정보가 그대로 UI에 노출되거나 프론트엔드가 에러 종류별로 적절한 안내를 보여 주지 못합니다. 이번 장에서는 **최소 권한 원칙의 IPC 설계**, **입력 검증과 경로 탐색 방어**, **CSP(Content Security Policy) 설정**, **민감 정보 보호**, 그리고 **구조화된 에러 응답 전략**을 정리합니다.

---

## 15.1 최소 권한 원칙과 바인딩 API 설계

Wails에서 `Bind`로 노출한 구조체의 **모든 공개(대문자 시작) 메서드**는 프론트엔드에서 호출할 수 있는 IPC 엔드포인트가 됩니다. 따라서 Go 백엔드는 신뢰할 수 없는 클라이언트(웹뷰) 요청을 받는 서버와 동일한 기준으로 설계해야 합니다.

| 안티패턴 (위험) | 권장 패턴 (안전) | 이유 |
| :--- | :--- | :--- |
| `RunShell(cmd string)` | `ExportReport(format string)` | 임의 OS 명령 실행 차단 |
| `ReadAnyFile(path string)` | `ReadProjectFile(relPath string)` | 허용된 루트 디렉터리 외 접근 차단 |
| `ExecSQL(query string)` | `ListNotes(filter NoteFilter)` | 임의 SQL 실행 및 인젝션 차단 |
| `Fetch(url, method, ...)` (무제한) | 허용된 스킴(`http`/`https`) 및 호스트 정책 적용 | `file://` 등 내부 프로토콜 접근 차단 |

### 도메인 중심의 좁은 인터페이스 설계

아래처럼 범용 유틸리티가 아니라 **앱의 기능 단위**로 메서드를 정의하면 공격 표면(Attack Surface)이 극적으로 줄어듭니다.

```go
// 나쁜 예: 프론트엔드에 파일 시스템 전체 권한을 넘기는 바인딩
type UnsafeFSService struct{}

func (s *UnsafeFSService) ReadFile(absPath string) ([]byte, error) {
	return os.ReadFile(absPath) // 사용자가 ~/.ssh/id_rsa를 읽어도 막을 수 없음
}

// 좋은 예: 허용된 작업 디렉터리 안의 문서만 다루는 바인딩
type DocumentService struct {
	baseDir string
}

func (s *DocumentService) ReadDocument(docName string) (string, error) {
	safePath, err := ResolveWithinBase(s.baseDir, docName)
	if err != nil {
		return "", err
	}
	data, err := os.ReadFile(safePath)
	if err != nil {
		return "", err
	}
	return string(data), nil
}
```

> **참고**: 백엔드 내부에서만 쓰는 헬퍼 메서드는 소문자로 시작하게 하거나, 별도의 내부 패키지(`internal/`) 구조체에 배치해 `Bind` 대상에서 제외하세요.

---

## 15.2 입력 검증과 경로 탐색(Path Traversal) 방어

TypeScript의 타입 검사는 컴파일 시점에만 동작하므로 런타임에는 전혀 보장되지 않습니다. Go 바인딩 메서드는 들어오는 모든 문자열, 숫자, 경로, URL을 직접 검증해야 합니다.

### 경로 탐색(`../`) 방어 함수

`filepath.Join(baseDir, userInput)`만 쓰면 `../../etc/passwd` 같은 입력으로 기준 디렉터리 밖을 쉽게 벗어날 수 있습니다. `filepath.Clean`, `filepath.Abs`, `filepath.Rel`을 조합해 기준 경로 안에 실제로 포함되는지 검사합니다.

```go
// internal/security/path.go
package security

import (
	"errors"
	"path/filepath"
	"strings"
)

var ErrInvalidPath = errors.New("허용되지 않은 파일 경로입니다")

// ResolveWithinBase는 relPath가 baseDir 내부를 가리키는지 검증하고 절대 경로를 반환합니다.
func ResolveWithinBase(baseDir, relPath string) (string, error) {
	if strings.TrimSpace(relPath) == "" || strings.ContainsRune(relPath, '\x00') {
		return "", ErrInvalidPath
	}
	if filepath.IsAbs(relPath) {
		return "", ErrInvalidPath
	}

	absBase, err := filepath.Abs(filepath.Clean(baseDir))
	if err != nil {
		return "", ErrInvalidPath
	}
	absTarget, err := filepath.Abs(filepath.Join(absBase, relPath))
	if err != nil {
		return "", ErrInvalidPath
	}

	rel, err := filepath.Rel(absBase, absTarget)
	if err != nil {
		return "", ErrInvalidPath
	}
	// rel이 ".."이거나 "../"로 시작하면 기준 디렉터리를 벗어난 것입니다.
	if rel == ".." || strings.HasPrefix(rel, ".."+string(filepath.Separator)) {
		return "", ErrInvalidPath
	}

	// 심볼릭 링크를 통한 우회를 막기 위해 기존 파일인 경우 실제 경로도 확인합니다.
	if realBase, err := filepath.EvalSymlinks(absBase); err == nil {
		if realTarget, err := filepath.EvalSymlinks(absTarget); err == nil {
			realRel, err := filepath.Rel(realBase, realTarget)
			if err != nil || realRel == ".." || strings.HasPrefix(realRel, ".."+string(filepath.Separator)) {
				return "", ErrInvalidPath
			}
			return realTarget, nil
		}
	}

	return absTarget, nil
}
```

### 외부 URL 및 OS 명령 검증

- `runtime.BrowserOpenURL(ctx, targetURL)`로 링크를 열기 전에는 반드시 `http` 또는 `https` 스킴인지 검사합니다. `javascript:`나 `file://` 같은 스킴을 무심코 열면 위험합니다.
- 부득이하게 외부 프로그램을 실행할 때는 `exec.Command("sh", "-c", userCmd)`처럼 셸을 거치지 말고, 실행 파일과 인자를 반드시 분리해 전달합니다.

```go
func ValidateExternalURL(raw string) (string, error) {
	u, err := url.Parse(strings.TrimSpace(raw))
	if err != nil {
		return "", errors.New("올바른 URL 형식이 아닙니다")
	}
	if u.Scheme != "http" && u.Scheme != "https" {
		return "", errors.New("http 또는 https 주소만 열 수 있습니다")
	}
	if u.Host == "" {
		return "", errors.New("호스트가 비어 있는 URL입니다")
	}
	return u.String(), nil
}
```

---

## 15.3 CSP(Content Security Policy)와 웹뷰 보안 설정

외부 API 응답이나 사용자가 입력한 마크다운/HTML을 화면에 렌더링할 때 XSS가 발생할 수 있습니다. **CSP**는 웹뷰가 어떤 출처의 스크립트·스타일·이미지·네트워크 요청만 허용할지 선언하는 강력한 방어선입니다.

`frontend/index.html`의 `<head>` 안에 `<meta>` 태그로 설정하거나, 12장에서 다룬 `AssetServer` 미들웨어에서 HTTP 응답 헤더로 주입할 수 있습니다.

```go
// main.go 내부 AssetServer 미들웨어 예시
func securityHeadersMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("X-Content-Type-Options", "nosniff")
		w.Header().Set("Referrer-Policy", "no-referrer")
		// 프로덕션 기준 엄격한 CSP (외부 이미지가 필요하면 img-src에 명시)
		w.Header().Set(
			"Content-Security-Policy",
			"default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self'",
		)
		next.ServeHTTP(w, r)
	})
}
```

> **주의**: `wails dev` 개발 모드에서는 Vite 핫 리로드(HMR)를 위해 웹소켓(`ws://localhost:...`)과 인라인 스크립트가 필요합니다. 개발 모드와 프로덕션 빌드의 CSP를 동일하게 잠그면 HMR이 동작하지 않으므로, 빌드 태그(`//go:build production` 등)나 환경으로 개발용 정책과 배포용 정책을 분리하는 것이 좋습니다.

프론트엔드 코드에서도 다음 기본 수칙을 지킵니다.

- React의 `dangerouslySetInnerHTML`, Vue의 `v-html`, 바닐라 JS의 `innerHTML`에 신뢰할 수 없는 문자열을 직접 넣지 않습니다.
- 꼭 HTML을 렌더링해야 한다면 `DOMPurify` 같은 검증된 새니타이저(sanitizer)를 거칩니다.

---

## 15.4 시크릿과 민감 정보 보호

데스크톱 앱은 사용자가 실행 파일 바이너리를 직접 보유합니다. 따라서 **프론트엔드 번들에 하드코딩한 API 키는 물론, Go 코드에 상수로 박아 둔 비밀 키도 리버스 엔지니어링으로 추출할 수 있습니다.**

- **공용 서비스 API 키**: 데스크톱 앱에 직접 넣지 말고, 별도의 백엔드 서버(BFF)를 두어 사용자 인증 토큰으로 중계합니다.
- **사용자 개인 토큰·비밀번호**: 평문 `settings.json`이나 `localStorage` 대신 OS 기본 키 저장소(Windows Credential Manager, macOS Keychain, Linux Secret Service)를 사용합니다. Go에서는 `github.com/zalando/go-keyring` 같은 라이브러리를 흔히 활용합니다.
- **로그 및 응답 마스킹**: 에러 메시지나 디버그 로그에 `Authorization: Bearer ...` 헤더나 비밀번호가 그대로 찍히지 않도록 마스킹 헬퍼를 둡니다.

```go
func MaskSecret(secret string) string {
	if len(secret) <= 4 {
		return "****"
	}
	return strings.Repeat("*", len(secret)-4) + secret[len(secret)-4:]
}
```

---

## 15.5 구조화된 에러 응답 전략

Wails는 Go 바인딩 메서드가 `(T, error)`를 반환했을 때 `error != nil`이면 프론트엔드 `Promise`를 **reject**하며, 전달되는 값은 주로 `err.Error()` 문자열입니다. 단순히 `fmt.Errorf(...)` 문자열만 내려보내면 프론트엔드가 다음을 구분하기 어렵습니다.

- 사용자 입력 오류인지, 네트워크 장애인지, 권한 부족인지
- 재시도 버튼이 의미가 있는지
- 어떤 번역 문구를 화면에 표시해야 하는지

### 구조화된 `AppError`와 `Result[T]` 패턴

명시적인 에러 코드 체계와 `Result[T]` 응답 봉투(Envelope)를 사용하면 Go와 TypeScript 사이에서 **타입 안전한 에러 처리**가 가능합니다.

```go
// internal/apperr/error.go
package apperr

import "fmt"

type Code string

const (
	CodeInvalidInput Code = "INVALID_INPUT"
	CodeNotFound     Code = "NOT_FOUND"
	CodeUnauthorized Code = "UNAUTHORIZED"
	CodeNetwork      Code = "NETWORK_ERROR"
	CodeStorage      Code = "STORAGE_ERROR"
	CodeInternal     Code = "INTERNAL_ERROR"
)

type AppError struct {
	Code      Code   `json:"code"`
	Message   string `json:"message"`   // 사용자에게 보여 줄 안전한 메시지
	Retryable bool   `json:"retryable"` // 재시도 가능 여부
}

func (e AppError) Error() string {
	return fmt.Sprintf("[%s] %s", e.Code, e.Message)
}

func InvalidInput(msg string) *AppError {
	return &AppError{Code: CodeInvalidInput, Message: msg, Retryable: false}
}

func NotFound(msg string) *AppError {
	return &AppError{Code: CodeNotFound, Message: msg, Retryable: false}
}

func Network(msg string) *AppError {
	return &AppError{Code: CodeNetwork, Message: msg, Retryable: true}
}

func Internal() *AppError {
	// 내부 스택/SQL 오류는 로그에만 남기고 사용자에게는 일반화된 문구를 반환합니다.
	return &AppError{
		Code:      CodeInternal,
		Message:   "일시적인 내부 오류가 발생했습니다. 잠시 후 다시 시도해 주세요.",
		Retryable: true,
	}
}

type Result[T any] struct {
	OK    bool      `json:"ok"`
	Data  *T        `json:"data,omitempty"`
	Error *AppError `json:"error,omitempty"`
}

func OK[T any](data T) Result[T] {
	return Result[T]{OK: true, Data: &data}
}

func Fail[T any](err *AppError) Result[T] {
	return Result[T]{OK: false, Error: err}
}
```

> **참고**: `Result[T]` 패턴을 쓸지 `(T, error)` 패턴을 쓸지는 팀 취향에 따라 선택할 수 있습니다. `Result[T]`는 Wails `Promise`의 `try/catch` 대신 명시적 `if (!res.ok)` 분기와 타입 자동완성을 얻기 좋습니다. 단, 내부 예외 정보(SQL 구문, 파일 시스템 전체 경로)는 어느 쪽을 선택하든 로그에만 기록하고 사용자 응답에는 포함하지 않습니다.

### TypeScript에서의 에러 매핑

Go가 반환한 에러 코드에 따라 UI 메시지를 일관되게 처리할 수 있습니다.

```ts
// frontend/src/utils/errors.ts
export interface AppErrorDTO {
  code: string;
  message: string;
  retryable: boolean;
}

export interface ApiResult<T> {
  ok: boolean;
  data?: T;
  error?: AppErrorDTO;
}

const FALLBACK_MESSAGES: Record<string, string> = {
  INVALID_INPUT: '입력 값을 다시 확인해 주세요.',
  NOT_FOUND: '요청한 항목을 찾을 수 없습니다.',
  UNAUTHORIZED: '인증이 필요합니다. 토큰을 확인해 주세요.',
  NETWORK_ERROR: '네트워크 연결을 확인한 뒤 다시 시도해 주세요.',
  STORAGE_ERROR: '로컬 데이터를 저장하거나 읽지 못했습니다.',
  INTERNAL_ERROR: '예기치 않은 오류가 발생했습니다.',
};

export function toUserMessage(err?: AppErrorDTO): string {
  if (!err) return '알 수 없는 오류가 발생했습니다.';
  return err.message || FALLBACK_MESSAGES[err.code] || '작업 처리에 실패했습니다.';
}
```

---

## 15.6 자주 발생하는 실수와 보안 체크리스트

앱을 배포하기 전에 아래 항목을 빠르게 점검해 보세요.

| 점검 항목 | 확인 기준 |
| :--- | :--- |
| 바인딩 최소화 | `Bind` 대상 구조체에 범용 셸 실행·임의 파일 읽기 메서드가 없는가? |
| 입력 검증 | 모든 경로·URL·숫자 범위를 Go 백엔드에서 재검증하는가? |
| 경로 탐색 방어 | 파일 작업 시 `ResolveWithinBase` 등 기준 디렉터리 검증을 통과하는가? |
| CSP 적용 | 프로덕션 빌드에 적절한 CSP 헤더/메타 태그가 설정되어 있는가? |
| XSS 방지 | `dangerouslySetInnerHTML`/`v-html`/`innerHTML`을 무단으로 사용하지 않는가? |
| 시크릿 보호 | API 키나 토큰이 프론트엔드 코드·평문 로그에 남지 않는가? |
| 에러 정보 노출 | SQL 에러, 내부 절대 경로, 스택 트레이스가 UI로 전달되지 않는가? |

---

## 요약

- Wails 바인딩 메서드는 신뢰할 수 없는 웹뷰 요청의 진입점이므로, 최소 권한 원칙에 따라 도메인 중심의 좁은 API만 노출해야 합니다.
- 모든 파일 경로와 외부 URL은 Go 백엔드에서 재검증하며, 경로 탐색(`../`)과 심볼릭 링크 우회를 막는 `ResolveWithinBase` 패턴을 적용합니다.
- 프로덕션 빌드에는 CSP를 적용해 XSS 피해를 최소화하고, 개발 모드(HMR)와는 정책을 분리해 운영합니다.
- 민감한 토큰과 비밀 키는 프론트엔드 번들이나 평문 JSON 대신 OS 키링과 안전한 서버 중계 패턴으로 보호합니다.
- 구조화된 `AppError` 코드와 `Result[T]` 패턴을 도입하면 내부 정보를 감추면서도 프론트엔드가 일관된 에러 안내와 재시도 UI를 제공할 수 있습니다.

## 연습문제

1. **바인딩 감사(Audit)**: 현재 작성 중인 Wails 프로젝트의 `Bind` 목록을 확인하고, 너무 넓은 권한을 가진 메서드가 있다면 도메인 전용 메서드로 쪼개는 리팩터링 안을 작성해 보세요.
2. **경로 검증 테스트 작성**: `ResolveWithinBase` 함수에 `"../secret.txt"`, `"/etc/passwd"`, `"subdir/../../outside.txt"`, `"normal/doc.md"` 같은 입력을 넣어 기대대로 차단·허용되는지 확인하는 단위 테스트를 작성해 보세요.
3. **CSP 헤더 분리**: `AssetServer` 미들웨어에서 빌드 태그(`//go:build production`)를 사용해 개발 모드에서는 Vite HMR을 허용하고 프로덕션 빌드에서는 엄격한 CSP 헤더를 적용하도록 구성해 보세요.
4. **구조화된 에러 적용**: 13장의 `NoteRepository.Save`와 `Delete`에서 발생하는 에러를 `apperr.Result[T]` 형식으로 감싸 반환하고, 프론트엔드에서 `code === 'INVALID_INPUT'`일 때 입력 필드에 포커스를 주도록 구현해 보세요.
5. **로그 마스킹**: 14장의 `httpproxy.Client.Do` 요청 로그를 출력할 때 `Authorization`, `X-API-Key`, `Cookie` 헤더 값이 `MaskSecret`을 거쳐 마스킹되도록 만들어 보세요.

---

📖 [◀ 이전: 14장. 백그라운드 워커와 HTTP/SSE 연동](ch14-백그라운드워커와HTTP연동.md) | [목차](00-목차.md) | [다음: 16장. 테스트, 로깅과 디버깅 ▶](ch16-테스트로깅과디버깅.md)
