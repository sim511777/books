# 12장. Promise와 async/await 심화

[◀ 이전: 11장. 비동기 기초 — 콜백과 이벤트 루프](ch11-비동기기초_콜백과이벤트루프.md) | [📖 목차](00-목차.md) | [다음: 13장. ES 모듈과 패키지 관리, 번들러 기초 ▶](ch13-ES모듈과패키지관리_번들러기초.md)

---

콜백 기반 비동기 코드는 중첩이 깊어질수록 흐름을 추적하기 어렵고 예외 처리도 분산된다. **Promise**는 비동기 작업의 최종 결과를 하나의 값으로 추상화하여 이 문제를 해결하며, **async/await**는 그 위에 동기 코드처럼 읽히는 문법을 얹는다. 이 장에서는 Promise의 내부 상태 전이부터 조합자(combinator), ES2024 `Promise.withResolvers()`, 병렬/직렬 실행 제어, `AbortController` 취소, 재시도(retry)와 타임아웃 패턴까지 실무에서 바로 쓰는 수준으로 깊이 있게 다룬다.

## 12.1 Promise의 상태와 체이닝

### 3가지 상태와 불변성

Promise 객체는 항상 다음 세 상태 중 하나에 놓이며, 한 번 결정(settled)된 상태는 **절대 바뀌지 않는다**.

| 상태 | 의미 | 결과 값 |
| --- | --- | --- |
| `pending` | 대기 중 (초기 상태) | 아직 없음 |
| `fulfilled` | 이행됨 (성공) | `resolve(value)`로 전달된 값 |
| `rejected` | 거부됨 (실패) | `reject(reason)`으로 전달된 오류 |

```javascript
const task = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("완료");
    reject(new Error("무시됨")); // 이미 fulfilled 상태이므로 효력 없음
  }, 50);
});

task.then((value) => console.log("결과:", value));
// 출력: 결과: 완료
```

`new Promise()`의 실행자(executor) 함수는 **동기적으로 즉시 실행**된다. 반면 `.then()`, `.catch()`, `.finally()`에 등록한 콜백은 항상 마이크로태스크 큐(Microtask Queue)를 거쳐 비동기로 실행된다.

### 체이닝 규칙과 값 전달

`.then()`은 항상 **새로운 Promise**를 반환한다. 콜백 내부에서 무엇을 반환하느냐에 따라 다음 체인이 결정된다.

```javascript
function fetchUserId(name) {
  return Promise.resolve(name === "mina" ? 42 : null);
}

function fetchProfile(id) {
  if (!id) return Promise.reject(new Error("유효하지 않은 사용자 ID"));
  return Promise.resolve({ id, role: "maintainer" });
}

fetchUserId("mina")
  .then((id) => fetchProfile(id))          // Promise 반환 → 해제(unwrap) 후 전달
  .then((profile) => profile.role)         // 일반 값 반환 → 다음 then으로 그대로 전달
  .then((role) => role.toUpperCase())
  .then((upper) => console.log("역할:", upper))
  .catch((err) => console.error("실패:", err.message))
  .finally(() => console.log("요청 정리 완료"));
```

실행 결과:

```text
역할: MAINTAINER
요청 정리 완료
```

> [!TIP]
> `.finally()`는 성공과 실패 모두에서 실행되며, 원래 Promise의 결과 값을 그대로 통과시킨다. 단, `.finally()` 안에서 예외를 던지거나 거부된 Promise를 반환하면 체인의 결과가 그 오류로 덮어쓰인다.

## 12.2 Promise 조합자(Combinators)

여러 비동기 작업을 동시에 다룰 때는 4가지 정적 조합자 메서드를 상황에 맞게 고른다.

| 메서드 | 이행 조건 | 거부 조건 | 대표 사용처 |
| --- | --- | --- | --- |
| `Promise.all(iter)` | **모두** 이행될 때 (배열 반환) | **하나라도** 거부되면 즉시 거부 | 모든 데이터가 필수인 대시보드 초기화 |
| `Promise.allSettled(iter)` | **모두** 결정될 때 (상태 객체 배열) | 거부되지 않음 | 부분 실패를 허용하는 배치 요청 |
| `Promise.race(iter)` | **가장 먼저** 결정(이행/거부)된 결과 | 가장 먼저 거부될 때 | 타임아웃 구현, 빠른 캐시/네트워크 경쟁 |
| `Promise.any(iter)` | **가장 먼저** 이행된 결과 | **모두** 거부될 때 (`AggregateError`) | 다중 미러/CDN 서버 폴백 요청 |

```javascript
const fast = new Promise((r) => setTimeout(() => r("A"), 40));
const fail = new Promise((_, rej) => setTimeout(() => rej(new Error("B 실패")), 20));
const slow = new Promise((r) => setTimeout(() => r("C"), 80));

// 1) allSettled: 부분 실패까지 결과 배열로 수집
const settled = await Promise.allSettled([fast, fail, slow]);
console.log(settled);
/*
[
  { status: 'fulfilled', value: 'A' },
  { status: 'rejected', reason: Error: B 실패 },
  { status: 'fulfilled', value: 'C' }
]
*/

// 2) any: 가장 먼저 성공한 결과만 채택 (B의 실패는 무시)
const firstSuccess = await Promise.any([fast, fail, slow]);
console.log("any:", firstSuccess); // any: A

// 3) race: 가장 먼저 결정된 결과가 B 실패이므로 예외 발생
try {
  await Promise.race([fast, fail, slow]);
} catch (err) {
  console.log("race 실패:", err.message); // race 실패: B 실패
}
```

### `AggregateError` 다루기

`Promise.any()`에 전달한 모든 Promise가 거부되면 `AggregateError`가 발생하며, 개별 실패 원인은 `err.errors` 배열에 순서대로 담긴다.

```javascript
try {
  await Promise.any([
    Promise.reject(new Error("서버 1 다운")),
    Promise.reject(new Error("서버 2 타임아웃")),
  ]);
} catch (err) {
  if (err instanceof AggregateError) {
    console.error("모든 요청 실패:", err.errors.map((e) => e.message));
  }
}
// 출력: 모든 요청 실패: [ '서버 1 다운', '서버 2 타임아웃' ]
```

## 12.3 ES2024 `Promise.withResolvers()`

기존에는 `resolve`와 `reject` 함수를 생성자 콜백 바깥으로 꺼내기 위해 변수를 미리 선언해야 했다. ES2024에서 추가된 `Promise.withResolvers()`는 `{ promise, resolve, reject }` 객체를 한 번에 반환한다.

```javascript
// 기존 패턴 (장황함)
let legacyResolve, legacyReject;
const legacyPromise = new Promise((resolve, reject) => {
  legacyResolve = resolve;
  legacyReject = reject;
});

// ES2024 패턴
function createDeferred() {
  return Promise.withResolvers();
}

// 실전 예: 한 번만 기다리는 이벤트 리스너 유틸리티
function onceEvent(target, eventName, signal) {
  const { promise, resolve, reject } = Promise.withResolvers();

  const onEvent = (e) => {
    cleanup();
    resolve(e);
  };
  const onAbort = () => {
    cleanup();
    reject(signal.reason ?? new DOMException("Aborted", "AbortError"));
  };
  const cleanup = () => {
    target.removeEventListener(eventName, onEvent);
    signal?.removeEventListener("abort", onAbort);
  };

  target.addEventListener(eventName, onEvent, { once: true });
  signal?.addEventListener("abort", onAbort, { once: true });

  return promise;
}
```

스트림 큐, WebSocket 요청-응답 매칭, 모달 확인 다이얼로그처럼 외부 이벤트가 Promise를 완료시켜야 할 때 코드가 훨씬 간결해진다.

## 12.4 `async` / `await`와 직렬·병렬 실행 제어

`async` 함수는 항상 Promise를 반환한다. 함수 안에서 일반 값을 `return`하면 이행된 Promise로 감싸고, `throw`하면 거부된 Promise로 반환한다.

### 흔한 성능 함정: 불필요한 직렬 `await`

서로 의존성이 없는 비동기 작업을 `await`로 이어 쓰면 전체 대기 시간이 각 작업 시간의 합이 된다.

```javascript
const delay = (ms, label) =>
  new Promise((resolve) => setTimeout(() => resolve(label), ms));

// 나쁜 예: 직렬 실행 (약 300ms 소요)
async function loadSequential() {
  console.time("serial");
  const user = await delay(100, "user");
  const posts = await delay(100, "posts");
  const stats = await delay(100, "stats");
  console.timeEnd("serial");
  return { user, posts, stats };
}

// 좋은 예: 병렬 실행 (약 100ms 소요)
async function loadParallel() {
  console.time("parallel");
  const [user, posts, stats] = await Promise.all([
    delay(100, "user"),
    delay(100, "posts"),
    delay(100, "stats"),
  ]);
  console.timeEnd("parallel");
  return { user, posts, stats };
}

await loadSequential();
await loadParallel();
```

출력 예시:

```text
serial: 304.12ms
parallel: 101.85ms
```

### 동시성 제한(Concurrency Limit) 패턴

수백 개의 URL을 `Promise.all()`로 한꺼번에 요청하면 서버 과부하나 소켓 고갈이 발생한다. 간단한 워커 풀로 동시 실행 개수를 제한할 수 있다.

```javascript
async function mapWithConcurrency(items, limit, worker) {
  const results = new Array(items.length);
  let nextIndex = 0;

  async function runWorker() {
    while (nextIndex < items.length) {
      const current = nextIndex++;
      results[current] = await worker(items[current], current);
    }
  }

  const workers = Array.from(
    { length: Math.min(limit, items.length) },
    () => runWorker()
  );
  await Promise.all(workers);
  return results;
}

const ids = [1, 2, 3, 4, 5, 6];
const output = await mapWithConcurrency(ids, 2, async (id) => {
  await delay(50, id);
  return id * 10;
});
console.log(output); // [10, 20, 30, 40, 50, 60]
```

## 12.5 오류 처리의 정석

`async` 함수 안에서는 `try / catch / finally`를 사용해 동기·비동기 예외를 모두 잡을 수 있다. 단, **`return promise`와 `return await promise`의 차이**를 반드시 이해해야 한다.

```javascript
async function parseJsonSafe(raw) {
  try {
    // await가 있어야 reject된 오류가 이 try/catch 블록에서 잡힌다!
    return await Promise.resolve().then(() => JSON.parse(raw));
  } catch (err) {
    console.warn("파싱 실패:", err.message);
    return null;
  }
}

console.log(await parseJsonSafe("{bad json")); // null
```

`try` 블록 안에서 `return`할 때 `await`를 생략하면 Promise가 이미 바깥 호출자에게 반환된 뒤에 reject되므로 내부 `catch` 블록이 **실행되지 않는다**.

### 전역 미처리 거부(Unhandled Rejection) 감시

```javascript
// 브라우저
window.addEventListener("unhandledrejection", (event) => {
  console.error("미처리 Promise 거부:", event.reason);
});

// Node.js
process.on("unhandledRejection", (reason) => {
  console.error("미처리 Promise 거부:", reason);
});
```

## 12.6 `AbortController`로 비동기 작업 취소하기

자바스크립트의 Promise 자체에는 `cancel()` 메서드가 없다. 대신 표준 `AbortController`와 `AbortSignal`을 전달해 취소 신호를 전파한다.

```javascript
function cancellableDelay(ms, signal) {
  if (signal?.aborted) {
    return Promise.reject(signal.reason ?? new DOMException("Aborted", "AbortError"));
  }

  const { promise, resolve, reject } = Promise.withResolvers();
  const timer = setTimeout(() => {
    signal?.removeEventListener("abort", onAbort);
    resolve("타이머 완료");
  }, ms);

  const onAbort = () => {
    clearTimeout(timer);
    reject(signal.reason ?? new DOMException("Aborted", "AbortError"));
  };

  signal?.addEventListener("abort", onAbort, { once: true });
  return promise;
}

const controller = new AbortController();
setTimeout(() => controller.abort(new Error("사용자 취소")), 40);

try {
  await cancellableDelay(200, controller.signal);
} catch (err) {
  console.log("취소됨:", err.message); // 취소됨: 사용자 취소
}
```

## 12.7 실전 패턴: 타임아웃과 지수 백오프 재시도

네트워크 장애는 일시적인 경우가 많다. 타임아웃(`AbortSignal.timeout()`)과 지수 백오프(Exponential Backoff) + 지터(Jitter)를 결합한 재시도 함수를 작성해 보자.

```javascript
async function withRetry(fn, { retries = 3, baseDelayMs = 150, signal } = {}) {
  let lastError;

  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      signal?.throwIfAborted();
      return await fn(attempt);
    } catch (err) {
      lastError = err;
      if (signal?.aborted || attempt === retries) {
        throw err;
      }
      const backoff = baseDelayMs * 2 ** attempt;
      const jitter = Math.random() * 50;
      await cancellableDelay(backoff + jitter, signal);
    }
  }

  throw lastError;
}

// 사용 예시
let count = 0;
const data = await withRetry(async (attempt) => {
  count++;
  if (attempt < 2) throw new Error(`일시적 오류 (${attempt + 1}회차)`);
  return { ok: true, tries: count };
});
console.log(data); // { ok: true, tries: 3 }
```

> [!WARNING]
> 4xx 클라이언트 오류(`400`, `401`, `404`)처럼 다시 시도해도 성공하지 않는 오류는 재시도 대상에서 제외해야 한다. `fn` 내부에서 영구 오류를 구분해 재시도 여부를 결정하는 콜백(`shouldRetry`)을 추가하면 더욱 안전하다.

## 12.8 자주 하는 실수와 주의점

1. **`forEach` 안에서 `await` 사용**: `Array.prototype.forEach()`는 콜백의 Promise를 기다리지 않는다. 순차 실행이 필요하면 `for...of`, 병렬 실행이 필요하면 `Promise.all(arr.map(...))`을 사용한다.
2. **생성자 안티패턴**: 이미 Promise를 반환하는 함수를 `new Promise((resolve) => resolve(fetch(...)))`처럼 다시 감싸지 않는다.
3. **`.then()` 체인에서 `return` 누락**: 중괄호 `{ ... }`를 쓰고 `return`을 빠뜨리면 다음 `.then()`은 `undefined`를 받는다.
4. **미사용 타이머 누수**: `Promise.race`로 타임아웃을 구현할 때는 승자와 관계없이 `clearTimeout()`으로 타이머를 정리한다. Node.js 프로세스가 불필요하게 종료되지 않도록 막아 준다.

## 요약

- Promise는 `pending` → `fulfilled`/`rejected`로 단 한 번만 전이되며, `.then()`은 항상 새 Promise를 반환해 체이닝을 구성한다.
- 다중 비동기 작업에는 `all`, `allSettled`, `race`, `any` 조합자를 요구 사항에 맞게 선택한다.
- ES2024 `Promise.withResolvers()`는 `{ promise, resolve, reject }`를 간결하게 생성한다.
- 독립 작업은 `Promise.all()`로 병렬 실행하고, 대량 작업은 동시성 제한 워커 풀로 제어한다.
- 취소는 `AbortController`/`AbortSignal`, 안정성은 타임아웃과 지수 백오프 재시도 패턴으로 확보한다.

## 연습문제

1. **타임아웃 래퍼 작성**: 임의의 `promise`와 `ms`를 받아 `ms` 안에 완료되지 않으면 `TimeoutError`로 거부하는 `withTimeout(promise, ms)` 함수를 작성하고, 성공 시 반드시 `clearTimeout()`이 호출되도록 구현하시오.
2. **배치 상태 리포터**: `Promise.allSettled()`를 사용해 여러 작업 배열을 실행한 뒤 `{ succeeded: [], failed: [] }` 형태로 분리해 반환하는 `partitionResults(promises)` 함수를 작성하시오.
3. **`Promise.withResolvers()` 응용**: 최대 N개의 비동기 작업이 동시에 실행되도록 제어하는 `Semaphore` 클래스를 `Promise.withResolvers()`로 구현하고, `acquire()`와 `release()` 메서드를 작성하시오.
4. **재시도 조건 필터링**: 본문의 `withRetry()`를 확장해 `shouldRetry(error)` 옵션을 추가하고, `TypeError`는 즉시 던지며 일시적 오류만 재시도하도록 테스트하시오.

---

[◀ 이전: 11장. 비동기 기초 — 콜백과 이벤트 루프](ch11-비동기기초_콜백과이벤트루프.md) | [📖 목차](00-목차.md) | [다음: 13장. ES 모듈과 패키지 관리, 번들러 기초 ▶](ch13-ES모듈과패키지관리_번들러기초.md)
