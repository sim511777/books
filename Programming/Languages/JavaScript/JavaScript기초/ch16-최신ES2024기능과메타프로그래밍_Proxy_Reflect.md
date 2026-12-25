# 16장. 최신 ES2024 기능과 메타프로그래밍(Proxy, Reflect)

[◀ 이전: 15장. Fetch, 웹 스토리지, 네트워크 통신](ch15-Fetch_웹스토리지_네트워크통신.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트, 디버깅, 성능 최적화와 보안 ▶](ch17-테스트_디버깅_성능최적화와보안.md)

---

JavaScript는 매년 ECMAScript 명세(TC39)를 통해 꾸준히 진화하고 있습니다. 2024년에 확정된 **ES2024(ECMAScript 2024)**는 실무에서 자주 작성하던 보일러플레이트를 줄이는 데이터 그룹화 API, 비동기 제어 유틸리티, 바이너리 버퍼 관리 기능, 고도화된 정규식 모드를 추가했습니다. 이어서 살펴볼 **메타프로그래밍(`Proxy`, `Reflect`)**과 **약한 참조(`WeakRef`, `FinalizationRegistry`)**는 객체의 기본 동작 자체를 가로채거나 메모리를 세밀하게 다루는 고급 기법으로, 현대 프런트엔드 프레임워크의 반응형(Reactivity) 시스템과 ORM, 로깅 도구의 기반이 됩니다.

---

## 16.1 ES2024 핵심 신기능

### `Object.groupBy`와 `Map.groupBy`

이전에는 배열을 특정 기준으로 묶으려면 `Array.prototype.reduce`를 반복해서 작성하거나 외부 라이브러리(lodash의 `groupBy`)에 의존해야 했습니다. ES2024에서는 표준 내장 메서드로 `Object.groupBy`와 `Map.groupBy`가 추가되었습니다.

- `Object.groupBy(items, callbackFn)`: 반환값이 **프로퍼티 키(문자열 또는 심볼)**로 변환되는 null-프로토타입 객체를 생성합니다. `Object.prototype`을 상속하지 않으므로 `toString` 같은 키 충돌이 안전하게 방지됩니다.
- `Map.groupBy(items, callbackFn)`: 키로 객체, 숫자, 불리언 등 **임의의 값**을 그대로 사용할 수 있는 `Map`을 반환합니다.

```javascript
const orders = [
  { id: 1, category: 'book', price: 18000 },
  { id: 2, category: 'electronics', price: 120000 },
  { id: 3, category: 'book', price: 25000 },
  { id: 4, category: 'food', price: 12000 },
];

// 1. Object.groupBy: null-프로토타입 객체 반환
const byCategory = Object.groupBy(orders, (order) => order.category);
console.log(Object.getPrototypeOf(byCategory)); // null
console.log(byCategory.book);
// [{ id: 1, category: 'book', price: 18000 }, { id: 3, category: 'book', price: 25000 }]

// 2. Map.groupBy: 객체 키나 심볼/숫자 타입을 보존할 때 유용
const highValue = { label: '고가 주문' };
const normalValue = { label: '일반 주문' };

const byTier = Map.groupBy(orders, (order) =>
  order.price >= 50000 ? highValue : normalValue
);
console.log(byTier.get(highValue));
// [{ id: 2, category: 'electronics', price: 120000 }]
```

> **주의**: `Object.groupBy`가 반환한 객체에는 `hasOwnProperty` 같은 메서드가 없습니다. 속성 존재 여부를 확인할 때는 `Object.hasOwn(byCategory, 'book')`을 사용하세요.

### `Promise.withResolvers()`

`new Promise((resolve, reject) => { ... })` 패턴은 콜백 밖에서 `resolve`나 `reject`를 호출해야 할 때 외부 변수에 함수를 대입하는 번거로운 코드가 필요했습니다. `Promise.withResolvers()`는 `{ promise, resolve, reject }`를 한 번에 구조 분해로 꺼낼 수 있게 해 줍니다.

```javascript
function createDeferredRequest(timeoutMs = 3000) {
  const { promise, resolve, reject } = Promise.withResolvers();

  const timer = setTimeout(() => {
    reject(new Error(`요청 시간 초과 (${timeoutMs}ms)`));
  }, timeoutMs);

  return {
    promise,
    succeed(data) {
      clearTimeout(timer);
      resolve(data);
    },
    fail(err) {
      clearTimeout(timer);
      reject(err);
    },
  };
}

const req = createDeferredRequest(2000);
setTimeout(() => req.succeed({ status: 'ok' }), 100);
const result = await req.promise;
console.log(result); // { status: 'ok' }
```

이벤트 기반 API를 Promise로 래핑하거나 스트림 백프레셔, 큐 제어기를 구현할 때 코드의 가독성이 크게 향상됩니다.

### `ArrayBuffer.prototype.resize` 및 `transfer`

ES2024는 이진 데이터를 다루는 `ArrayBuffer`의 메모리 효율을 크게 개선했습니다.

- **`maxByteLength`와 `resize(newByteLength)`**: 가변 크기 `ArrayBuffer`를 미리 예약해 두고 필요에 따라 크기를 늘리거나 줄일 수 있습니다.
- **`transfer(newByteLength)` / `transferToFixedLength(newByteLength)`**: 기존 버퍼의 소유권을 새 버퍼로 이전(move)하고 원본 버퍼는 즉시 분리(`detached === true`) 상태로 만듭니다. 불필요한 메모리 복사를 줄이고 워커 간 데이터 소유권 이전을 안전하게 표현할 수 있습니다.

```javascript
// 최대 64바이트까지 확장 가능한 8바이트 버퍼 생성
const buffer = new ArrayBuffer(8, { maxByteLength: 64 });
const view = new Uint8Array(buffer);
view.set([10, 20, 30, 40]);

console.log(buffer.byteLength, buffer.resizable); // 8 true

buffer.resize(16);
console.log(buffer.byteLength); // 16
console.log(new Uint8Array(buffer).slice(0, 4)); // Uint8Array(4) [ 10, 20, 30, 40 ]

// 소유권 이전 (원본 버퍼는 detached 상태가 됨)
const moved = buffer.transfer(32);
console.log(buffer.detached, buffer.byteLength); // true 0
console.log(moved.detached, moved.byteLength);   // false 32
```

### 정규식 `/v` 플래그 (`unicodeSets`)

`/v` 플래그는 기존 `/u` 플래그를 확장한 새로운 유니코드 정규식 모드입니다. 문자 클래스(`[...]`) 내부에서 **집합 연산**(차집합 `--`, 교집합 `&&`), **중첩 문자 클래스**, **문자열 속성 이스케이프**(`\p{RGI_Emoji}` 등)를 직접 표현할 수 있습니다.

```javascript
// 숫자(\d) 중에서 0과 1만 제외한 [2-9]를 차집합으로 표현
const nonBinaryDigit = /^[\d--[01]]+$/v;
console.log(nonBinaryDigit.test('2345')); // true
console.log(nonBinaryDigit.test('1010')); // false

// ASCII 영역이면서 대문자인 문자 교집합
const asciiUpper = /^[\p{ASCII}&&\p{Uppercase_Letter}]+$/v;
console.log(asciiUpper.test('HELLO')); // true
console.log(asciiUpper.test('Hello')); // false

// 다중 코드포인트 이모지(국기, 가족 이모지 등) 매칭
const emojiOnly = /^\p{RGI_Emoji}+$/v;
console.log(emojiOnly.test('🚀🔥')); // true
console.log(emojiOnly.test('abc'));  // false
```

### `Atomics.waitAsync`

`SharedArrayBuffer`를 공유하는 메인 스레드와 워커 스레드 간 동기화에 사용됩니다. 기존 `Atomics.wait()`는 호출 스레드를 동기적으로 블로킹하므로 브라우저 메인 스레드에서는 사용할 수 없었지만, `Atomics.waitAsync()`는 블로킹 없이 Promise를 반환하여 이벤트 루프를 막지 않습니다.

```javascript
const sab = new SharedArrayBuffer(4);
const int32 = new Int32Array(sab);

// index 0의 값이 0인 동안 비동기 대기
const waitResult = Atomics.waitAsync(int32, 0, 0);
if (waitResult.async) {
  waitResult.value.then((status) => {
    console.log('대기 해제 상태:', status); // "ok"
  });
}

// 다른 워커(또는 코드)에서 값 변경 후 알림
Atomics.store(int32, 0, 1);
Atomics.notify(int32, 0, 1);
```

### 그 외 ES2024의 유용한 문자열 메서드

- `String.prototype.isWellFormed()`: 문자열에 짝이 맞지 않는 서로게이트(lone surrogate)가 없는지 확인합니다.
- `String.prototype.toWellFormed()`: 잘못된 서로게이트를 대체 문자(`\uFFFD`)로 치환한 새 문자열을 반환합니다. `encodeURI` 호출 전 안전장치로 유용합니다.

```javascript
const broken = 'ab\uD800cd';
console.log(broken.isWellFormed());     // false
console.log(broken.toWellFormed());     // 'abcd'
console.log(broken.toWellFormed().isWellFormed()); // true
```

---

## 16.2 Proxy와 Reflect로 메타프로그래밍

### `Proxy`의 구조: Target, Handler, Trap

`Proxy`는 원본 객체(`target`)를 감싸서 속성 조회(`get`), 할당(`set`), 삭제(`deleteProperty`), `in` 연산자(`has`), 함수 호출(`apply`) 같은 내부 기본 동작을 가로채는 래퍼 객체입니다. 가로채는 각각의 메서드를 **트랩(trap)**이라고 합니다.

### `Reflect`를 함께 사용해야 하는 이유

`Reflect`는 `Proxy`의 모든 트랩과 1:1로 대응되는 정적 메서드를 제공하는 내장 객체입니다. 트랩 내부에서 `target[prop]` 대신 `Reflect.get(target, prop, receiver)`를 사용하면 다음과 같은 이점이 있습니다.

1. **올바른 `this`(`receiver`) 바인딩 유지**: 상속 관계나 getter 내부에서 `this`가 원본 객체가 아닌 프록시 객체를 가리키도록 보장합니다.
2. **예외 대신 불리언 반환**: `Reflect.set`, `Reflect.deleteProperty`는 성공 여부를 `true`/`false`로 반환해 트랩 규약에 그대로 맞출 수 있습니다.
3. **안전한 기본 동작 위임**: 내부 연산의 표준 명세(불변성 검사 등)를 빠짐없이 준수합니다.

```javascript
function createValidatedUser(initialData) {
  return new Proxy(initialData, {
    get(target, prop, receiver) {
      if (!(prop in target)) {
        throw new ReferenceError(`존재하지 않는 속성입니다: ${String(prop)}`);
      }
      return Reflect.get(target, prop, receiver);
    },
    set(target, prop, value, receiver) {
      if (prop === 'age' && (typeof value !== 'number' || value < 0 || value > 150)) {
        throw new RangeError('나이는 0~150 사이의 숫자여야 합니다.');
      }
      return Reflect.set(target, prop, value, receiver);
    },
    deleteProperty(target, prop) {
      if (prop === 'id') {
        throw new Error('id 속성은 삭제할 수 없습니다.');
      }
      return Reflect.deleteProperty(target, prop);
    },
  });
}

const user = createValidatedUser({ id: 1, name: '지민', age: 28 });
user.age = 29;
console.log(user.name, user.age); // 지민 29
// user.age = -5; // RangeError 발생
```

> **주의**: `Proxy`에는 **불변성(invariant)** 제약이 있습니다. 예를 들어 `target`의 특정 속성이 `writable: false, configurable: false`라면, `get` 트랩은 반드시 원본과 동일한 값을 반환해야 합니다. 이를 어기면 `TypeError`가 발생합니다.

---

## 16.3 실전: Proxy 기반 반응형(Reactive) 상태 구현

Vue 3의 반응형 시스템과 같은 원리를 간단한 코드로 직접 만들어 보며 `Proxy`, `Reflect`, `WeakMap`, `Set`의 동작을 이해해 봅시다.

```javascript
const targetMap = new WeakMap(); // target -> Map(key -> Set(effect))
let activeEffect = null;

function track(target, key) {
  if (!activeEffect) return;
  let depsMap = targetMap.get(target);
  if (!depsMap) {
    depsMap = new Map();
    targetMap.set(target, depsMap);
  }
  let dep = depsMap.get(key);
  if (!dep) {
    dep = new Set();
    depsMap.set(key, dep);
  }
  dep.add(activeEffect);
}

function trigger(target, key) {
  const depsMap = targetMap.get(target);
  if (!depsMap) return;
  const dep = depsMap.get(key);
  if (dep) {
    dep.forEach((effect) => effect());
  }
}

function reactive(raw) {
  return new Proxy(raw, {
    get(target, key, receiver) {
      const value = Reflect.get(target, key, receiver);
      track(target, key);
      // 중첩 객체도 지연 반응형으로 변환
      return value !== null && typeof value === 'object' ? reactive(value) : value;
    },
    set(target, key, newValue, receiver) {
      const oldValue = target[key];
      const result = Reflect.set(target, key, newValue, receiver);
      if (result && !Object.is(oldValue, newValue)) {
        trigger(target, key);
      }
      return result;
    },
  });
}

function effect(fn) {
  activeEffect = fn;
  try {
    fn();
  } finally {
    activeEffect = null;
  }
}

// 사용 예시
const state = reactive({ count: 0, user: { name: '민수' } });

effect(() => {
  console.log(`[렌더] ${state.user.name}의 카운트: ${state.count}`);
});
// 출력: [렌더] 민수의 카운트: 0

state.count += 1;
// 출력: [렌더] 민수의 카운트: 1

state.user.name = '서연';
// 출력: [렌더] 서연의 카운트: 1
```

`Object.is(oldValue, newValue)`를 사용하면 `NaN === NaN`이 `false`로 판별되는 엣지 케이스를 안전하게 처리하여 불필요한 재실행을 막을 수 있습니다.

---

## 16.4 메모리 고급 제어: `WeakRef`와 `FinalizationRegistry`

일반 객체 참조는 가비지 컬렉터(GC)가 객체를 수거하지 못하도록 붙잡아 둡니다. **약한 참조(`WeakRef`)**는 GC를 방해하지 않으면서 객체를 가리킬 수 있어, 대용량 캐시나 임시 리소스 관리에 사용됩니다. `FinalizationRegistry`는 대상 객체가 GC에 의해 수거된 직후 정리 콜백을 등록할 수 있는 API입니다.

```javascript
const cache = new Map();
const registry = new FinalizationRegistry((key) => {
  // 캐시 엔트리가 여전히 같은 빈 WeakRef를 가리키는지 확인 후 제거
  const ref = cache.get(key);
  if (ref && ref.deref() === undefined) {
    cache.delete(key);
    console.log(`[GC 정리] 캐시 키 제거: ${key}`);
  }
});

function getCachedResource(key, loader) {
  const existingRef = cache.get(key);
  const existing = existingRef?.deref();
  if (existing) {
    return existing;
  }
  const resource = loader();
  cache.set(key, new WeakRef(resource));
  registry.register(resource, key);
  return resource;
}

let img = getCachedResource('hero-banner', () => ({ bytes: new Uint8Array(1024) }));
console.log(Boolean(cache.get('hero-banner')?.deref())); // true
img = null; // 참조 해제 → 이후 GC 시점에 수거 및 정리 콜백 실행 가능
```

### 흔한 함정(Pitfalls)

1. **GC 시점에 의존하는 비즈니스 로직 작성 금지**: JavaScript 엔진의 GC 타이밍은 비결정적입니다. 파일 핸들, 소켓, DB 커넥션 같은 결정적 자원 해제는 `try...finally`나 명시적 `dispose()` 패턴을 사용해야 합니다.
2. **Proxy 과용으로 인한 성능 저하**: 수십만 개의 요소를 담은 배열이나 핫 루프 내부의 객체를 `Proxy`로 감싸면 V8 인라인 캐싱(IC) 최적화가 깨져 속도가 느려질 수 있습니다.
3. **`Object.groupBy` 결과에 프로토타입 메서드 호출**: `byCategory.hasOwnProperty(...)`는 `TypeError`를 던집니다. 항상 `Object.hasOwn(obj, key)`를 사용하세요.

---

## 요약

- ES2024의 `Object.groupBy` / `Map.groupBy`, `Promise.withResolvers`, `ArrayBuffer.prototype.resize`/`transfer`, 정규식 `/v` 플래그, `Atomics.waitAsync`는 실무 코드의 간결성과 안전성을 높입니다.
- `Proxy`는 객체의 기본 연산을 가로채며, 트랩 내부에서는 반드시 `Reflect`를 사용해 `receiver`와 표준 불변성을 보존해야 합니다.
- `Proxy`, `Reflect`, `WeakMap`, `Set`을 조합하면 현대 프레임워크의 핵심인 의존성 추적 기반 반응형 상태를 직접 구현할 수 있습니다.
- `WeakRef`와 `FinalizationRegistry`는 GC 친화적 캐시 구현에 유용하지만, 결정적 리소스 해제 용도로는 적합하지 않습니다.

## 연습문제

1. 주문 목록 배열을 받아 `Object.groupBy`로 결제 상태(`paid`, `pending`, `refunded`)별 그룹을 만든 뒤, 각 그룹의 총 주문 금액을 계산하는 함수를 작성하세요.
2. `AbortSignal`과 `Promise.withResolvers()`를 결합하여, 외부에서 취소할 수 있는 비동기 지연 함수 `cancellableDelay(ms, signal)`을 구현하세요.
3. `Proxy`와 `Reflect`를 이용해 객체의 모든 속성 읽기/쓰기 호출을 콘솔에 기록(단, `_`로 시작하는 내부 속성은 접근 차단)하는 `createAuditedObject(target)` 함수를 작성하세요.
4. 앞서 만든 `reactive()` 함수를 확장해 `Array`의 `push`/`pop` 동작이나 객체의 `deleteProperty`가 발생할 때도 등록된 `effect`가 정상적으로 다시 실행되도록 개선해 보세요.

---

[◀ 이전: 15장. Fetch, 웹 스토리지, 네트워크 통신](ch15-Fetch_웹스토리지_네트워크통신.md) | [📖 목차](00-목차.md) | [다음: 17장. 테스트, 디버깅, 성능 최적화와 보안 ▶](ch17-테스트_디버깅_성능최적화와보안.md)
