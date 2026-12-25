# 15장. Fetch, 웹 스토리지와 네트워크 통신

[◀ 이전: 14장. DOM 조작, 이벤트와 브라우저 API](ch14-DOM조작_이벤트와브라우저API.md) | [📖 목차](00-목차.md) | [다음: 16장. 최신 ES2024 기능과 메타프로그래밍 — Proxy, Reflect ▶](ch16-최신ES2024기능과메타프로그래밍_Proxy_Reflect.md)

---

현대 웹 애플리케이션은 서버와 HTTP·스트림·양방향 소켓으로 데이터를 주고받으며, 오프라인이나 재방문 시 빠른 응답을 위해 브라우저 스토리지를 적절히 활용한다. 이 장에서는 표준 **`fetch()` API**와 `Headers`/`Request`/`Response`, **스트리밍 응답**, `AbortSignal.timeout()`, **CORS**, 브라우저 저장소(`localStorage`, `sessionStorage`, `IndexedDB`, 쿠키), 그리고 실시간 통신인 **WebSocket**과 **Server-Sent Events(SSE)**를 실전 코드와 함께 정리한다.

## 15.1 `fetch()` API와 HTTP 핵심 객체

`fetch()`는 브라우저뿐 아니라 Node.js 18+에서도 기본 내장된 표준 HTTP 클라이언트다. 요청과 응답은 `Headers`, `Request`, `Response` 객체로 표현된다.

```javascript
async function createPost(post) {
  const headers = new Headers({
    "Content-Type": "application/json",
    Accept: "application/json",
  });

  const request = new Request("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers,
    body: JSON.stringify(post),
    signal: AbortSignal.timeout(5000), // 5초 초과 시 자동 TimeoutError
  });

  const response = await fetch(request);

  // 중요: fetch는 404/500에서도 reject되지 않으므로 response.ok를 직접 검사해야 한다!
  if (!response.ok) {
    const errorText = await response.text();
    throw new Error(`HTTP ${response.status} ${response.statusText}: ${errorText}`);
  }

  return response.json();
}
```

### `AbortSignal.timeout()`과 `AbortSignal.any()`

최신 런타임에서는 `setTimeout` + `AbortController`를 직접 조합하는 대신 **`AbortSignal.timeout(ms)`** 한 줄로 타임아웃 신호를 만들 수 있다. 사용자 취소 신호와 타임아웃 신호를 함께 쓰려면 **`AbortSignal.any([userController.signal, AbortSignal.timeout(5000)])`**로 결합한다.

> [!IMPORTANT]
> `fetch()`가 반환하는 Promise는 네트워크 단절, DNS 오류, 요청 취소(abort), CORS 차단 같은 경우에만 `reject`된다. HTTP `400`, `401`, `404`, `500` 응답은 정상 완료(`fulfilled`)로 처리되므로 **반드시 `if (!response.ok)` 체크**를 넣어야 한다.

### 응답 본문 소비 주의점

`response.json()`, `response.text()`, `response.blob()`, `response.arrayBuffer()`는 모두 스트림을 **단 한 번만** 읽을 수 있다. 같은 응답을 두 번 읽어야 한다면 소비 전에 `response.clone()`으로 복제한다.

## 15.2 스트리밍 응답(Streams API)

AI 응답 생성이나 대용량 파일 다운로드처럼 데이터가 순차적으로 도착할 때는 `response.json()`으로 끝까지 기다리지 않고 `response.body.getReader()` 또는 `for await...of`로 청크(chunk) 단위로 읽는다.

```javascript
async function readTextStream(url, onChunk, signal) {
  const response = await fetch(url, { signal });
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  if (!response.body) {
    throw new Error("응답 스트림을 지원하지 않습니다.");
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder("utf-8");
  let fullText = "";

  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      const text = decoder.decode(value, { stream: true });
      fullText += text;
      onChunk(text);
    }
    fullText += decoder.decode(); // 버퍼에 남은 멀티바이트 문자 마무리
  } finally {
    reader.releaseLock();
  }

  return fullText;
}
```

`decoder.decode(value, { stream: true })`를 지정해야 UTF-8 한글 문자(3바이트)가 청크 경계에서 잘렸을 때 깨지지 않는다.

## 15.3 CORS(교차 출처 리소스 공유) 이해하기

브라우저는 보안상 **동일 출처 정책(Same-Origin Policy)**을 적용한다. 프로토콜(`https`), 호스트(`api.example.com`), 포트(`443`) 중 하나라도 다르면 교차 출처(Cross-Origin)다.

| 요청 유형 | 브라우저 동작 |
| --- | --- |
| 단순 요청 (`GET`/`POST` + 기본 헤더) | 요청 전송 후 응답의 `Access-Control-Allow-Origin` 검사 |
| 사전 요청 필요 (JSON `POST`, `Authorization` 헤더, `PUT`/`DELETE`) | 먼저 `OPTIONS` 프리플라이트(preflight) 요청으로 서버 허용 여부 확인 |
| 쿠키 포함 (`credentials: "include"`) | 서버가 `Access-Control-Allow-Credentials: true`와 구체적 Origin을 반환해야 함 (`*` 불가) |

CORS 오류는 **클라이언트 코드가 아니라 서버 응답 헤더**에서 해결해야 한다.

```text
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
```

## 15.4 브라우저 저장소 비교: Storage, Cookie, IndexedDB

| 저장소 | 용량(대략) | 수명 | 서버 자동 전송 | 비동기 여부 | 대표 용도 |
| --- | --- | --- | --- | --- | --- |
| `localStorage` | ~5 MB | 영구 (직접 삭제 전까지) | 아니오 | 동기 | 테마, 언어 설정, UI 선호도 |
| `sessionStorage` | ~5 MB | 탭/창 닫을 때 삭제 | 아니오 | 동기 | 일회성 폼 임시 저장, 탭 상태 |
| Cookie | ~4 KB | `Max-Age`/`Expires` | **예** (매 요청) | 동기 | 세션 ID (`HttpOnly`+`Secure` 권장) |
| `IndexedDB` | 수십 MB~수 GB | 영구 (쿼터 내) | 아니오 | **비동기** | 대용량 캐시, 오프라인 앱 데이터 |

### `localStorage` 안전 래퍼

```javascript
function saveJson(key, value) {
  try {
    localStorage.setItem(key, JSON.stringify(value));
    return true;
  } catch (err) {
    // 시크릿 모드 제한 또는 QuotaExceededError 대비
    console.warn("저장 실패:", err.message);
    return false;
  }
}

function loadJson(key, fallback = null) {
  try {
    const raw = localStorage.getItem(key);
    return raw === null ? fallback : JSON.parse(raw);
  } catch {
    return fallback;
  }
}

saveJson("prefs", { theme: "dark", fontSize: 15 });
console.log(loadJson("prefs")); // { theme: 'dark', fontSize: 15 }
```

### `IndexedDB` 기본 흐름 (Promise 래핑)

```javascript
function openAppDB() {
  const { promise, resolve, reject } = Promise.withResolvers();
  const req = indexedDB.open("app-cache", 1);

  req.addEventListener("upgradeneeded", () => {
    const db = req.result;
    if (!db.objectStoreNames.contains("notes")) {
      db.createObjectStore("notes", { keyPath: "id" });
    }
  });

  req.addEventListener("success", () => resolve(req.result));
  req.addEventListener("error", () => reject(req.error));
  return promise;
}

async function putNote(note) {
  const db = await openAppDB();
  const { promise, resolve, reject } = Promise.withResolvers();
  const tx = db.transaction("notes", "readwrite");
  tx.objectStore("notes").put(note);
  tx.addEventListener("complete", () => resolve(true));
  tx.addEventListener("error", () => reject(tx.error));
  return promise;
}
```

## 15.5 실시간 통신: Server-Sent Events(SSE)와 WebSocket

| 항목 | SSE (`EventSource`) | WebSocket |
| --- | --- | --- |
| 통신 방향 | 서버 → 클라이언트 (단방향) | 클라이언트 ↔ 서버 (양방향) |
| 프로토콜 | 표준 HTTP/HTTPS | `ws://` / `wss://` (업그레이드) |
| 자동 재연결 | **기본 내장** | 직접 구현 필요 |
| 데이터 형식 | UTF-8 텍스트 | 텍스트 및 바이너리 |
| 적합 사례 | 알림 피드, 주식 시세, AI 스트리밍 | 채팅, 협업 편집, 멀티플레이 게임 |

### SSE (`EventSource`)

```javascript
const stream = new EventSource("https://example.com/events");

stream.addEventListener("message", (event) => {
  const payload = JSON.parse(event.data);
  console.log("수신:", payload);
});

stream.addEventListener("notice", (event) => {
  console.log("커스텀 이벤트:", event.data);
});

stream.addEventListener("error", () => {
  console.warn("연결 끊김 — 브라우저가 자동 재연결을 시도합니다.");
});
```

### WebSocket

```javascript
function connectSocket(url) {
  const ws = new WebSocket(url);

  ws.addEventListener("open", () => {
    ws.send(JSON.stringify({ type: "join", room: "general" }));
  });

  ws.addEventListener("message", (event) => {
    console.log("서버 메시지:", event.data);
  });

  ws.addEventListener("close", (event) => {
    console.log(`연결 종료 (code: ${event.code}, reason: ${event.reason})`);
  });

  ws.addEventListener("error", (event) => {
    console.error("소켓 오류:", event);
  });

  return ws;
}
```

## 15.6 자주 하는 실수와 주의점

1. **인증 토큰을 `localStorage`에 평문 저장**: XSS 공격 한 번으로 탈취될 수 있다. 민감한 세션/리프레시 토큰은 서버가 발급하는 **`HttpOnly; Secure; SameSite=Lax`** 쿠키로 관리하는 것이 안전하다.
2. **`fetch()` 타임아웃 누락**: 느리거나 응답 없는 서버가 요청을 영구 대기시키지 않도록 `AbortSignal.timeout()`을 기본으로 설정한다.
3. **`GET` 요청에 `body` 전달**: 브라우저 `fetch()`는 `GET`/`HEAD` 메서드에 `body`를 허용하지 않고 `TypeError`를 던진다. 검색 조건은 `URLSearchParams`로 쿼리 스트링에 붙인다.
4. **대용량 JSON을 `localStorage`에 저장**: 동기 API라 메인 스레드를 막고 5MB 제한을 쉽게 초과한다. 큰 데이터는 `IndexedDB`를 사용한다.

## 요약

- `fetch()`는 `response.ok`로 HTTP 오류를 직접 검사하고, `AbortSignal.timeout()` 및 `AbortSignal.any()`로 취소/타임아웃을 제어한다.
- 대용량·실시간 텍스트 응답은 `ReadableStream`과 `TextDecoder(..., { stream: true })`로 청크 단위 처리한다.
- 브라우저 저장소는 용량·수명·보안·비동기 여부에 따라 `localStorage`, `sessionStorage`, 쿠키(`HttpOnly`), `IndexedDB` 중 알맞은 도구를 고른다.
- 단방향 스트림은 SSE(`EventSource`), 양방향 실시간 통신은 WebSocket을 선택한다.

## 연습문제

1. **공통 HTTP 클라이언트**: `baseURL`, 기본 헤더, `AbortSignal.timeout(5000)`, `!response.ok` 예외 처리를 내장한 `apiFetch(path, options)` 래퍼 함수를 작성하시오.
2. **쿼리 파라미터 빌더**: 객체 `{ q: "자바스크립트", page: 2, tag: undefined }`를 받아 `undefined`/`null` 값을 제외한 안전한 쿼리 스트링을 생성해 `fetch()`에 전달하는 코드를 작성하시오.
3. **만료 시간이 있는 스토리지**: `localStorage`에 TTL(초 단위 만료 시간)과 함께 데이터를 저장하고, 만료 시 자동으로 삭제 후 `null`을 반환하는 `setWithTTL` / `getWithTTL` 함수를 작성하시오.
4. **WebSocket 자동 재연결**: 연결이 비정상 종료(`close` 이벤트의 `!event.wasClean`)되면 지수 백오프로 재연결을 시도하는 `createReconnectingSocket(url)` 함수를 작성하시오.

---

[◀ 이전: 14장. DOM 조작, 이벤트와 브라우저 API](ch14-DOM조작_이벤트와브라우저API.md) | [📖 목차](00-목차.md) | [다음: 16장. 최신 ES2024 기능과 메타프로그래밍 — Proxy, Reflect ▶](ch16-최신ES2024기능과메타프로그래밍_Proxy_Reflect.md)
