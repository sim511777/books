# 10장. this 바인딩과 실행 컨텍스트

[◀ 이전: 9장. 디스트럭처링, 스프레드, 이터러블과 제너레이터](ch09-디스트럭처링_스프레드_이터러블과제너레이터.md) | [📖 목차](00-목차.md) | [다음: 11장. 비동기 기초: 콜백과 이벤트 루프 ▶](ch11-비동기기초_콜백과이벤트루프.md)

JavaScript에서 예측하기 어려운 버그 상당수는 실행 컨텍스트(Execution Context)와 `this` 바인딩 규칙을 정확히 이해하지 못한 데서 비롯됩니다. 이 장에서는 엔진이 코드를 실행하는 내부 모델인 실행 컨텍스트와 렉시컬 환경, `this`의 5가지 바인딩 규칙, `globalThis`, 그리고 가비지 컬렉션 기초를 다룹니다.

---

## 10.1 실행 컨텍스트와 렉시컬 환경

JavaScript 엔진은 코드를 실행할 때 **실행 컨텍스트(Execution Context)**라는 추상 환경을 생성해 **콜 스택(Call Stack)**에 쌓아 관리합니다.

- **전역 실행 컨텍스트(Global Execution Context)**: 스크립트 시작 시 단 하나 생성됩니다.
- **함수 실행 컨텍스트(Function Execution Context)**: 함수가 호출될 때마다 새로 생성되어 스택에 push되고, 반환되면 pop됩니다.

각 실행 컨텍스트는 핵심적으로 **렉시컬 환경(Lexical Environment)**을 가지며, 렉시컬 환경은 두 부분으로 구성됩니다.

1. **환경 레코드(Environment Record)**: 현재 스코프의 변수, 함수 선언, 매개변수를 저장하는 공간
2. **외부 렉시컬 환경 참조(Outer Lexical Environment Reference)**: 상위(정의된) 스코프를 가리키는 링크 — 이 연결이 **스코프 체인**과 **클로저**의 기반이 됩니다.

```javascript
const globalVar = "전역";

function outer() {
  const outerVar = "외부";
  function inner() {
    const innerVar = "내부";
    console.log(innerVar, outerVar, globalVar);
  }
  inner();
}

outer();
// 내부 외부 전역
```

위 코드에서 `inner`가 실행될 때 콜 스택은 아래에서부터 `Global → outer → inner` 순으로 쌓이며, `outerVar`는 `inner`의 외부 참조를 따라 `outer`의 환경 레코드에서 찾습니다.

```mermaid
flowchart BT
    G["전역 실행 컨텍스트<br/>(globalVar = '전역')"]
    O["outer 실행 컨텍스트<br/>(outerVar = '외부')"]
    I["inner 실행 컨텍스트<br/>(innerVar = '내부')"]
    I -->|"outer 참조"| O
    O -->|"outer 참조"| G
```

### 생성 단계와 실행 단계 (호이스팅의 실제 원인)

각 실행 컨텍스트는 두 단계를 거칩니다.

1. **생성 단계(Creation Phase)**: 환경 레코드에 식별자를 미리 등록합니다. `function` 선언문은 함수 객체 전체가 초기화되고, `var`는 `undefined`로 초기화되지만, `let`/`const`/`class`는 **초기화되지 않은 상태(TDZ: Temporal Dead Zone)**로 등록됩니다.
2. **실행 단계(Execution Phase)**: 코드를 한 줄씩 실행하며 변수에 값을 할당하고 함수를 호출합니다.

```javascript
console.log(hoistedFn()); // "호출 가능" (함수 선언문은 전체 초기화)
console.log(legacyVar);   // undefined (var는 undefined로 초기화)
// console.log(modernLet); // ReferenceError: Cannot access 'modernLet' before initialization (TDZ)

function hoistedFn() {
  return "호출 가능";
}
var legacyVar = 1;
let modernLet = 2;
```

### 클로저가 살아남는 이유

함수가 실행을 마치고 콜 스택에서 pop되더라도, 내부 함수가 외부 렉시컬 환경을 계속 참조하고 있으면 해당 환경 레코드는 가비지 컬렉션 대상에서 제외됩니다.

```javascript
function createCounter(initial = 0) {
  let count = initial;
  return {
    inc() {
      count += 1;
      return count;
    },
    get() {
      return count;
    },
  };
}

const c = createCounter(10);
console.log(c.inc()); // 11
console.log(c.get()); // 11
```

---

## 10.2 `this` 바인딩 5가지 규칙

`this`는 **함수가 정의된 위치가 아니라 호출된 방식**에 따라 결정됩니다(화살표 함수 제외). 다음 5가지 규칙을 우선순위와 함께 기억하면 혼란이 사라집니다.

### 1. 기본 바인딩 (Default Binding)

일반 함수를 단독으로 호출하면 `this`는 비엄격 모드에서 전역 객체(`globalThis`), 엄격 모드(`"use strict"`)나 ES 모듈에서는 `undefined`가 됩니다.

```javascript
"use strict";
function showThis() {
  console.log(this);
}
showThis(); // undefined
```

### 2. 암시적 바인딩 (Implicit Binding)

함수를 객체의 메서드로 호출하면 `.` 앞의 객체가 `this`가 됩니다.

```javascript
const counter = {
  count: 0,
  increment() {
    this.count += 1;
    return this.count;
  },
};

console.log(counter.increment()); // 1

// 흔한 함정: 메서드를 변수에 분리하면 암시적 바인딩이 사라짐!
const fn = counter.increment;
// fn(); // 엄격 모드에서 TypeError: Cannot read properties of undefined (reading 'count')
```

### 3. 명시적 바인딩 (`call`, `apply`, `bind`)

`Function.prototype`의 세 메서드로 `this`를 직접 지정할 수 있습니다.

- `fn.call(thisArg, arg1, arg2)`: 인자를 나열해 **즉시 호출**
- `fn.apply(thisArg, [arg1, arg2])`: 인자를 배열로 묶어 **즉시 호출**
- `fn.bind(thisArg, arg1)`: `this`가 영구 고정된 **새 함수 반환**

```javascript
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}

const user = { name: "도윤" };
console.log(greet.call(user, "안녕하세요", "!"));    // 안녕하세요, 도윤!
console.log(greet.apply(user, ["반가워요", "."]));   // 반가워요, 도윤.

const greetDoyun = greet.bind(user, "어서 오세요");
console.log(greetDoyun("!")); // 어서 오세요, 도윤!
```

### 4. `new` 바인딩

생성자 함수나 클래스를 `new`와 함께 호출하면 엔진이 새 빈 객체를 생성하고, 그 객체를 `this`로 바인딩한 뒤 명시적 객체 반환이 없는 한 자동으로 반환합니다.

```javascript
function Person(name) {
  this.name = name;
}
const p = new Person("수아");
console.log(p.name); // 수아
```

### 5. 화살표 함수의 렉시컬 `this`

화살표 함수(`=>`)는 자신만의 `this`를 만들지 않고, **선언 시점의 상위 스코프 `this`를 그대로 캡처**합니다. 따라서 콜백 내부에서 `this` 손실을 막을 때 매우 유용합니다.

```javascript
const timer = {
  label: "업로드 완료",
  start() {
    setTimeout(() => {
      // 상위 start() 메서드의 this(timer)를 그대로 사용
      console.log(this.label);
    }, 50);
  },
};

timer.start(); // 업로드 완료
```

> **주의**: 화살표 함수에는 `call`, `apply`, `bind`로 `this`를 덮어쓸 수 없으며, `new`와 함께 생성자로 호출할 수도 없습니다. 객체의 메서드로 화살표 함수를 쓰면 예상과 다르게 상위 스코프(전역/`undefined`)를 가리키므로 피해야 합니다.

### 우선순위 요약

`new 바인딩 > 명시적 바인딩(call/apply/bind) > 암시적 바인딩 > 기본 바인딩` (단, 화살표 함수는 이 규칙을 따르지 않고 상위 스코프의 `this`를 따름).

| 호출 형태 | 예시 | `this` 값 (엄격 모드) |
|---|---|---|
| 기본 바인딩 | `fn()` | `undefined` (비엄격: `globalThis`) |
| 암시적 바인딩 | `obj.fn()` | `obj` |
| 명시적 바인딩 | `fn.call(ctx)` / `apply` / `bind` | `ctx` |
| `new` 바인딩 | `new Fn()` | 새로 생성된 인스턴스 |
| 화살표 함수 | `() => this` | 정의 시점 상위 스코프의 `this` |

### `class`와 이벤트 핸들러에서의 `this` 패턴

클래스 메서드를 콜백으로 넘길 때는 생성자에서 바인딩하거나 클래스 필드에 화살표 함수를 사용하는 두 가지 패턴이 흔합니다.

```javascript
class SearchBox {
  constructor(prefix) {
    this.prefix = prefix;
    // 방법 1: 생성자에서 명시적 바인딩 (프로토타입 메서드 공유)
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleSubmit(query) {
    return `${this.prefix}:${query}`;
  }

  // 방법 2: 클래스 필드 화살표 함수 (인스턴스마다 함수 생성)
  handleReset = () => `${this.prefix}:reset`;
}

const box = new SearchBox("books");
const { handleSubmit, handleReset } = box;
console.log(handleSubmit("js")); // books:js
console.log(handleReset());      // books:reset
```

메모리 효율(인스턴스가 수천 개 이상)이 중요하면 `constructor` 바인딩이나 호출부 래핑(`() => obj.method()`)을, 소수의 UI 컴포넌트라면 클래스 필드 화살표 함수를 선호합니다.

---

## 10.3 `globalThis`: 환경 독립적 전역 객체

JavaScript는 실행 환경마다 전역 객체의 이름이 달랐습니다.

- 브라우저: `window` (Web Worker에서는 `self`)
- Node.js: `global`

ES2020에서 도입된 **`globalThis`**는 어떤 환경에서든 동일한 방식으로 전역 객체에 접근하게 해 줍니다.

```javascript
console.log(typeof globalThis); // "object"
// 브라우저: globalThis === window (true)
// Node.js:  globalThis === global (true)
```

라이브러리 코드에서 환경 분기(`typeof window !== "undefined" ? window : global`) 대신 `globalThis`를 사용하는 것이 현대적 표준입니다.

---

## 10.4 메모리 관리와 가비지 컬렉션 기초

JavaScript는 자동으로 메모리를 관리하지만, 동작 원리를 알면 메모리 누수를 예방할 수 있습니다.

### 도달 가능성(Reachability)과 Mark-and-Sweep

현대 JavaScript 엔진(V8 등)의 가비지 컬렉터는 **도달 가능성(Reachability)**을 기준으로 수거 대상을 결정합니다.

1. **루트(Root)** 집합에서 출발합니다(전역 변수, 현재 콜 스택의 지역 변수·매개변수 등).
2. 루트에서 참조를 따라 도달할 수 있는 모든 객체를 **표시(Mark)**합니다.
3. 표시되지 않은(도달 불가능한) 객체를 **회수(Sweep)**합니다.

과거의 단순 참조 카운팅 방식과 달리, 서로를 참조하는 **순환 참조(Circular Reference)**도 루트에서 끊기면 안전하게 수거됩니다.

```javascript
function makeCycle() {
  const a = {};
  const b = {};
  a.ref = b;
  b.ref = a;
}
makeCycle(); // 함수 종료 후 a, b는 루트에서 도달 불가능 -> GC 회수 대상
```

### 자주 발생하는 메모리 누수 패턴

- **의도치 않은 전역 변수**: `globalThis`나 선언 없는 할당으로 객체가 루트에 계속 붙어 있음
- **해제하지 않은 타이머·이벤트 리스너**: `clearInterval()` 또는 `removeEventListener()`를 호출하지 않음
- **무한히 커지는 캐시**: 만료 정책이나 `WeakMap` 없이 일반 객체/`Map`에 계속 누적
- **클로저가 큰 객체를 불필요하게 붙잡고 있음**: 필요한 원시값만 추출해 캡처하는 것이 안전함

### `AbortController`로 이벤트 리스너 일괄 정리

여러 이벤트 리스너를 개별적으로 `removeEventListener`로 지우는 대신, `AbortController`의 `signal`을 공유하면 `abort()` 한 번으로 깔끔하게 해제할 수 있습니다.

```javascript
function mountWidget(target) {
  const controller = new AbortController();
  const { signal } = controller;

  target.addEventListener("click", () => console.log("클릭"), { signal });
  target.addEventListener("keydown", () => console.log("키 입력"), { signal });

  return function unmount() {
    controller.abort(); // 등록된 모든 리스너 한 번에 해제
  };
}
```

Node.js(16+)와 모든 최신 브라우저에서 동일하게 동작하는 표준 패턴입니다.

---

## 흔한 실수와 주의사항

1. **메서드 콜백 전달 시 `this` 손실**: `button.addEventListener("click", obj.handle)`처럼 넘기면 `this`는 `obj`가 아니라 `button`이 됩니다. `obj.handle.bind(obj)` 또는 `() => obj.handle()`로 감싸세요.
2. **객체 메서드를 화살표 함수로 정의**: `{ name: "A", getName: () => this.name }`에서 `this`는 해당 객체가 아닙니다. 축약 메서드 문법(`getName() { return this.name; }`)을 사용하세요.
3. **고정된 `bind` 재바인딩 시도**: 한 번 `bind()`된 함수에 다시 `bind()`를 호출해도 최초 바인딩된 `this`는 바뀌지 않습니다.

---

## 요약

- 실행 컨텍스트는 렉시컬 환경(환경 레코드 + 외부 참조)을 통해 스코프 체인과 클로저를 구현합니다.
- 일반 함수의 `this`는 호출 방식(`new` > 명시적 > 암시적 > 기본)으로 결정되며, 화살표 함수는 선언 시점의 상위 `this`를 유지합니다.
- `globalThis`는 브라우저·Node.js·Worker 어디서나 동일한 전역 객체 참조를 제공합니다.
- 가비지 컬렉션은 도달 가능성(Mark-and-Sweep)을 기준으로 동작하며, 타이머·리스너·무제한 캐시 관리가 누수 방지의 핵심입니다.

## 연습문제

1. **호출 방식별 `this` 예측**: 일반 메서드, 변수에 분리된 메서드, `call()`, `bind()`, 화살표 함수 콜백을 각각 호출하고 엄격 모드에서의 `this` 값을 예측한 뒤 실행으로 검증하세요.
2. **`bind` 직접 구현하기**: `Function.prototype.myBind(thisArg, ...presetArgs)`를 클로저와 `apply()`를 사용해 구현하세요(단, `new` 호출 지원은 선택 사항).
3. **`this` 손실 수정**: `setTimeout(user.sayHi, 100)`이 `undefined`를 출력하는 이유를 설명하고, 두 가지 방법(`bind`와 화살표 함수)으로 고치세요.
4. **메모리 누수 진단**: 이벤트 리스너와 `setInterval`이 컴포넌트 해제 후에도 유지되는 예제에서 `AbortController`나 정리 함수(cleanup)로 누수를 방지하는 코드를 작성하세요.

[◀ 이전: 9장. 디스트럭처링, 스프레드, 이터러블과 제너레이터](ch09-디스트럭처링_스프레드_이터러블과제너레이터.md) | [📖 목차](00-목차.md) | [다음: 11장. 비동기 기초: 콜백과 이벤트 루프 ▶](ch11-비동기기초_콜백과이벤트루프.md)
