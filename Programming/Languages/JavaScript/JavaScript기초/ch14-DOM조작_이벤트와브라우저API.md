# 14장. DOM 조작, 이벤트와 브라우저 API

[◀ 이전: 13장. ES 모듈과 패키지 관리, 번들러 기초](ch13-ES모듈과패키지관리_번들러기초.md) | [📖 목차](00-목차.md) | [다음: 15장. Fetch, 웹 스토리지와 네트워크 통신 ▶](ch15-Fetch_웹스토리지_네트워크통신.md)

---

브라우저는 HTML 문서를 **DOM(Document Object Model)** 트리로 파싱하고, 자바스크립트가 이 트리를 조회·수정하며 사용자 이벤트에 반응할 수 있게 한다. 이 장에서는 안전한 DOM 조작과 `DocumentFragment` 성능 최적화, 이벤트 버블링·캡처링·위임(delegation), `CustomEvent`, 3대 Observer API(`MutationObserver`, `IntersectionObserver`, `ResizeObserver`), `history` API, 그리고 메인 스레드를 막지 않는 **Web Workers**의 기초를 다룬다.

## 14.1 DOM 트리 탐색과 안전한 변경

### 요소 선택과 탐색

| 메서드 / 속성 | 반환값 | 특징 |
| --- | --- | --- |
| `document.querySelector(sel)` | 첫 번째 `Element \| null` | CSS 선택자 지원 |
| `document.querySelectorAll(sel)` | 정적 `NodeList` | `forEach`, 전개 연산자(`[...]`) 지원 |
| `el.closest(sel)` | 가장 가까운 조상 `Element \| null` | 이벤트 위임에서 핵심 역할 |
| `el.matches(sel)` | `boolean` | 요소가 선택자와 일치하는지 검사 |
| `el.children` | 라이브 `HTMLCollection` | 텍스트 노드를 제외한 자식 요소만 |

### DOM 생성·삽입과 `DocumentFragment`

수백 개의 노드를 반복문 안에서 `parent.appendChild()`로 바로 붙이면 매번 리플로우(reflow)가 유발될 수 있다. 메모리상의 가벼운 컨테이너인 **`DocumentFragment`**에 먼저 모은 뒤 한 번에 삽입한다.

```javascript
function renderTodoList(container, items) {
  const fragment = document.createDocumentFragment();

  for (const item of items) {
    const li = document.createElement("li");
    li.dataset.id = String(item.id);
    li.className = item.done ? "todo-item done" : "todo-item";

    // XSS 방지: 사용자 입력은 innerHTML이 아닌 textContent로 삽입
    const span = document.createElement("span");
    span.textContent = item.title;

    const btn = document.createElement("button");
    btn.type = "button";
    btn.dataset.action = "remove";
    btn.textContent = "삭제";

    li.append(span, btn);
    fragment.append(li);
  }

  container.replaceChildren(fragment);
}
```

`replaceChildren()`은 기존 자식을 모두 지우고 새 노드를 한 번에 채우는 현대적 메서드다.

> [!CAUTION]
> 신뢰할 수 없는 사용자 입력을 `el.innerHTML = userInput`으로 삽입하면 `<img src=x onerror=...>` 같은 스크립트가 실행되는 **XSS(Cross-Site Scripting)** 취약점이 발생한다. 일반 텍스트는 항상 `textContent`를 사용한다.

## 14.2 이벤트 전파, 위임, `CustomEvent`

DOM 이벤트는 세 단계를 거쳐 전파된다.

```text
1. 캡처링(Capturing): window → document → html → body → ... → target
2. 타깃(Target): 이벤트가 실제 발생한 요소
3. 버블링(Bubbling): target → ... → body → html → document → window
```

### 이벤트 위임(Event Delegation)

동적으로 추가되는 수십~수백 개의 버튼에 개별 리스너를 붙이는 대신, 공통 부모 요소에 **단 하나의 리스너**를 등록하고 `event.target.closest()`로 대상을 판별한다.

```javascript
const listEl = document.querySelector("#todo-list");

listEl.addEventListener("click", (event) => {
  const removeBtn = event.target.closest('button[data-action="remove"]');
  if (!removeBtn || !listEl.contains(removeBtn)) return;

  const itemEl = removeBtn.closest("li[data-id]");
  if (!itemEl) return;

  const id = Number(itemEl.dataset.id);
  itemEl.remove();

  // 커스텀 이벤트 발행 (버블링 허용)
  listEl.dispatchEvent(
    new CustomEvent("todo:removed", {
      bubbles: true,
      detail: { id, removedAt: Date.now() },
    })
  );
});

// 상위 컴포넌트에서 커스텀 이벤트 구독
document.addEventListener("todo:removed", (event) => {
  console.log("삭제됨:", event.detail.id, new Date(event.detail.removedAt));
});
```

### 유용한 `addEventListener` 옵션

- `{ once: true }`: 이벤트가 한 번 실행되면 자동으로 리스너 제거
- `{ passive: true }`: `event.preventDefault()`를 호출하지 않음을 브라우저에 알려 스크롤 성능 향상
- `{ signal: controller.signal }`: `AbortController.abort()` 호출 시 여러 이벤트 리스너를 한 번에 일괄 해제

```javascript
const ac = new AbortController();

window.addEventListener("resize", () => console.log("resize"), { signal: ac.signal });
window.addEventListener("scroll", () => console.log("scroll"), {
  passive: true,
  signal: ac.signal,
});

// 컴포넌트 언마운트 시 모든 리스너 한 번에 정리
ac.abort();
```

## 14.3 3대 Observer API

과거에는 스크롤이나 리사이즈 이벤트에 `getBoundingClientRect()`를 반복 호출해 성능이 크게 떨어졌다. 현대 브라우저는 비동기적이고 가벼운 Observer API를 제공한다.

| API | 감시 대상 | 대표 활용 |
| --- | --- | --- |
| `MutationObserver` | DOM 트리·속성·텍스트 변경 | 서드파티 위젯 변경 감지, 접근성 동기화 |
| `IntersectionObserver` | 뷰포트(또는 조상)와의 교차 여부 | 이미지 지연 로딩, 무한 스크롤, 노출 통계 |
| `ResizeObserver` | 개별 요소의 크기(content/border box) 변화 | 반응형 차트/캔버스 리사이즈, 그리드 레이아웃 |

### `IntersectionObserver`: 이미지 지연 로딩

```javascript
const imgObserver = new IntersectionObserver(
  (entries, observer) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      const img = entry.target;
      img.src = img.dataset.src;
      img.removeAttribute("data-src");
      observer.unobserve(img);
    }
  },
  { rootMargin: "100px 0px", threshold: 0.01 }
);

document.querySelectorAll("img[data-src]").forEach((img) => {
  imgObserver.observe(img);
});
```

### `ResizeObserver`: 요소 크기 추적

```javascript
const resizeObserver = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width, height } = entry.contentRect;
    console.log(`크기 변경: ${Math.round(width)}×${Math.round(height)}px`);
  }
});

const chartBox = document.querySelector("#chart-box");
if (chartBox) resizeObserver.observe(chartBox);
```

### `MutationObserver`: 자식 노드 변경 감지

```javascript
const mutationObserver = new MutationObserver((mutations) => {
  for (const m of mutations) {
    if (m.type === "childList" && m.addedNodes.length > 0) {
      console.log("추가된 노드 수:", m.addedNodes.length);
    }
  }
});

const feedEl = document.querySelector("#live-feed");
if (feedEl) {
  mutationObserver.observe(feedEl, { childList: true, subtree: false });
}
```

> [!TIP]
> SPA에서 페이지나 컴포넌트를 벗어날 때는 반드시 `observer.disconnect()`를 호출해 메모리 누수를 방지한다.

## 14.4 `history` API와 클라이언트 라우팅 기초

`history.pushState()`와 `popstate` 이벤트를 사용하면 페이지를 새로고침하지 않고도 브라우저 주소창과 뒤로/앞으로 기록을 제어할 수 있다.

```javascript
function navigate(path, state = {}) {
  if (location.pathname === path) return;
  history.pushState(state, "", path);
  renderRoute(path);
}

function renderRoute(path) {
  const view = document.querySelector("#app");
  if (!view) return;

  const routes = {
    "/": "홈 화면",
    "/docs": "문서 화면",
    "/settings": "설정 화면",
  };
  view.textContent = routes[path] ?? "404: 페이지를 찾을 수 없습니다.";
}

window.addEventListener("popstate", (event) => {
  console.log("이동한 상태:", event.state);
  renderRoute(location.pathname);
});
```

주의할 점은 `history.pushState()` 자체는 `popstate` 이벤트를 발생시키지 않는다는 것이다. 따라서 `navigate()` 안에서 직접 `renderRoute(path)`를 호출해야 한다.

## 14.5 Web Workers 입문

자바스크립트의 UI 렌더링과 이벤트 처리는 **단일 메인 스레드**에서 실행된다. 대용량 JSON 파싱이나 암호화, 이미지 처리처럼 무거운 동기 작업을 메인 스레드에서 돌리면 화면이 멈춘다. **Web Worker**는 별도 백그라운드 스레드에서 코드를 실행해 UI 응답성을 지킨다.

```javascript
// worker.js (별도 스레드: DOM 접근 불가)
self.addEventListener("message", (event) => {
  const { limit } = event.data;
  let sum = 0;
  for (let i = 1; i <= limit; i++) {
    sum += i;
  }
  self.postMessage({ limit, sum });
});
```

```javascript
// main.js (메인 스레드)
const worker = new Worker(new URL("./worker.js", import.meta.url), {
  type: "module",
});

worker.addEventListener("message", (event) => {
  console.log("계산 결과:", event.data);
  worker.terminate(); // 작업 완료 후 워커 정리
});

worker.addEventListener("error", (event) => {
  console.error("워커 오류:", event.message);
});

worker.postMessage({ limit: 50_000_000 });
```

메인 스레드와 워커는 기본적으로 데이터를 **구조적 복제(Structured Clone)**로 주고받는다. 대용량 `ArrayBuffer`를 복사 비용 없이 넘기려면 `postMessage(msg, [buffer])`처럼 Transferable 객체 목록을 두 번째 인자로 전달한다.

## 14.6 자주 하는 실수와 주의점

1. **강제 동기 레이아웃(Layout Thrashing)**: 반복문 안에서 스타일 변경(`el.style.width = ...`)과 레이아웃 읽기(`el.offsetWidth`)를 번갈아 수행하면 매번 리플로우가 일어난다. 읽기와 쓰기를 분리해 일괄 처리한다.
2. **`stopPropagation()` 남용**: 상위 분석 도구, 모달 바깥 클릭 닫기, 이벤트 위임 리스너까지 차단해 버그 원인을 찾기 어렵게 만든다.
3. **워커에서 `document`/`window` 접근**: Web Worker에는 DOM API가 없다. 계산 결과만 메시지로 돌려주고 DOM 갱신은 메인 스레드가 담당한다.
4. **`pushState()`의 서버 설정 누락**: `/docs` 같은 경로에서 사용자가 직접 새로고침하면 서버가 `404`를 반환할 수 있다. SPA 서버는 알 수 없는 경로를 `index.html`로 폴백(fallback)하도록 설정한다.

## 요약

- DOM 대량 갱신에는 `DocumentFragment`와 `replaceChildren()`을, 사용자 입력 삽입에는 XSS 방지를 위해 `textContent`를 사용한다.
- 이벤트 위임(`closest()` + 단일 리스너)과 `CustomEvent`로 확장 가능하고 가벼운 이벤트 구조를 만든다.
- `MutationObserver`, `IntersectionObserver`, `ResizeObserver`로 성능 저하 없이 DOM/가시성/크기 변화를 감시한다.
- `history.pushState()`와 `popstate`로 SPA 라우팅을, Web Worker로 무거운 연산의 백그라운드 분리를 구현한다.

## 연습문제

1. **이벤트 위임 실습**: 동적으로 항목이 추가·삭제·완료 토글되는 할 일 목록을 만들고, `<ul>` 요소에 **단 하나의 `click` 리스너**만 붙여 모든 동작을 처리하시오.
2. **무한 스크롤 센티널**: 목록 하단에 빈 `<div id="sentinel">` 요소를 두고 `IntersectionObserver`로 화면에 들어올 때마다 새 항목 10개를 `DocumentFragment`로 추가하시오.
3. **`AbortController` 리스너 정리**: 마우스 이동(`mousemove`)과 키 입력(`keydown`) 리스너를 하나의 `AbortController`의 `signal`로 등록하고, 버튼 클릭 시 모두 해제되도록 구현하시오.
4. **Web Worker 오프로딩**: 소수(prime number) 개수를 세는 무거운 계산을 `worker.js`로 분리해 메인 스레드의 버튼 클릭 애니메이션이 멈추지 않음을 확인하시오.

---

[◀ 이전: 13장. ES 모듈과 패키지 관리, 번들러 기초](ch13-ES모듈과패키지관리_번들러기초.md) | [📖 목차](00-목차.md) | [다음: 15장. Fetch, 웹 스토리지와 네트워크 통신 ▶](ch15-Fetch_웹스토리지_네트워크통신.md)
