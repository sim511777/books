# 1장. JavaScript 역사와 엔진, ECMAScript 표준

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 개발 환경과 기초 문법 ▶](ch02-개발환경_Node_브라우저콘솔과기초문법.md)

---

JavaScript는 단순히 "웹 페이지의 버튼을 움직이게 만드는 스크립트 언어"에서 출발해, 오늘날 브라우저·서버(Node.js, Deno, Bun)·모바일·데스크톱·엣지 런타임 전반을 지탱하는 범용 언어로 성장했습니다. 이 장에서는 JavaScript가 어떻게 탄생하고 표준화되었는지, TC39가 새로운 기능을 어떤 절차로 채택하는지, 그리고 V8을 비롯한 JavaScript 엔진이 코드를 얼마나 빠르게 실행하는지 살펴봅니다.

## 1.1 JavaScript의 탄생과 진화

1995년 넷스케이프(Netscape)는 정적이던 HTML 페이지에 간단한 상호작용을 더하기 위해 브렌던 아이크(Brendan Eich)에게 새 언어 설계를 맡겼습니다. 불과 10일 만에 초기 프로토타입이 만들어졌고, **Mocha → LiveScript → JavaScript** 순으로 이름이 바뀌었습니다. 당시 마케팅적 이유로 Java의 이름을 빌려왔지만, 언어의 뿌리는 Java와 전혀 다릅니다.

| 시기 | 핵심 사건 | 의의 |
|---|---|---|
| **1995** | Netscape Navigator 2.0에 LiveScript/JavaScript 탑재 | 브라우저 내장 스크립트 언어의 시작 |
| **1996~1997** | Microsoft의 JScript 등장 및 ECMA International 표준화 | 브라우저 파편화 방지를 위해 **ECMAScript(ES1)** 제정 |
| **1999** | ECMAScript 3 (ES3) 발표 | 정규표현식, `try/catch` 등 약 10년간 유지된 기반 완성 |
| **2005~2008** | Ajax 열풍, Google **V8 엔진** 공개 | 웹 앱의 부상과 JIT 컴파일로 성능 비약적 향상 |
| **2009** | **ES5** 발표, **Node.js** 등장 | Strict Mode, `JSON`, 배열 고차 메서드 + 서버 사이드 JavaScript 시대 개막 |
| **2015** | **ES6 (ES2015)** 발표 | `let`/`const`, `class`, 화살표 함수, `Promise`, ES 모듈 등 현대 문법의 전환점 |
| **2016~2024** | 연례 릴리스 체제 (**ES2016 ~ ES2024**) | 매년 6월 작고 예측 가능한 표준 업데이트 지속 |

> **JavaScript vs ECMAScript**  
> **ECMAScript(ECMA-262)** 는 언어의 문법·타입·동작 규칙을 정의한 *표준 명세*이고, **JavaScript** 는 그 명세를 따르며 브라우저 Web API나 Node.js API 같은 호스트 환경까지 포함하는 *실제 언어 생태계*를 가리키는 경우가 많습니다. 예를 들어 `Array.prototype.map`은 ECMAScript 표준이지만, `fetch()`나 `document.querySelector()`는 브라우저/런타임 API입니다.

## 1.2 TC39와 ECMAScript 제안 단계 (Stage 0~4)

2015년 ES2015 이후 ECMAScript는 수년마다 거대한 버전을 내놓는 방식 대신, 매년 6월 새 표준을 확정하는 **연례 릴리스(Train Model)** 를 채택했습니다. 이 과정을 주도하는 위원회가 **TC39(Technical Committee 39)** 이며, 브라우저 벤더·런타임 개발사·대형 IT 기업·초청 전문가들이 참여합니다.

새로운 문법이나 API는 다음 5단계를 거쳐 표준이 됩니다.

| 단계 | 명칭 | 진입 조건 및 의미 | 실무 활용 기준 |
|---|---|---|---|
| **Stage 0** | Strawperson | 아이디어 제안 단계 | 참고용 (언제든 폐기 가능) |
| **Stage 1** | Proposal | 문제 정의, 해결 방향, 챔피언(담당자) 지정 | 트렌드 파악용 |
| **Stage 2** | Draft | 초기 정식 명세 작성, 핵심 문법 확정 | 실험적 도입 주의 |
| **Stage 2.7** | Approved for Implementation | 명세 검증 완료, 테스트(Test262) 작성과 구현체 피드백 단계 | 최신 엔진 프리뷰 테스트 |
| **Stage 3** | Candidate | 명세 거의 확정, 최소 2개 이상 구현체 피드백 수집 | 폴리필/트랜스파일과 함께 제한적 사용 |
| **Stage 4** | Finished | Test262 통과, 2개 이상 독립 구현 완료, 차기 연례 표준 편입 | 실무 사용 권장 |

> **참고:** 2024년 TC39 프로세스 개정으로 Stage 2와 Stage 3 사이에 **Stage 2.7** 이 도입되었습니다. 명세가 사실상 준비되었음을 표시하고 구현체 테스트를 유도해, Stage 3 진입 이후 불필요한 설계 변경을 줄이기 위한 장치입니다.

### ES2023과 ES2024의 대표적인 변화

최근 표준에 편입된 대표적인 Stage 4 기능들은 "기존 데이터의 안전한 처리"와 "비동기·집합 연산의 편의성"을 크게 높였습니다.

- **ES2023 (ES14):** 원본 배열을 변경하지 않는 `toSorted()`, `toReversed()`, `toSpliced()`, `with()`, 뒤에서 찾는 `findLast()` / `findLastIndex()`
- **ES2024 (ES15):** 그룹화 메서드 `Object.groupBy()` / `Map.groupBy()`, 외부에서 제어 가능한 `Promise.withResolvers()`, 유니코드 확장 정규식 플래그 `/v`, `String.prototype.isWellFormed()` / `toWellFormed()`, `Atomics.waitAsync()`

실제 Node.js 22 LTS 환경에서 바로 실행해 봅시다.

```js
// es2024-check.js
const orders = [
  { id: 1, category: "book", price: 18000 },
  { id: 2, category: "device", price: 45000 },
  { id: 3, category: "book", price: 22000 },
];

// ES2024: Object.groupBy로 카테고리별 묶기
const grouped = Object.groupBy(orders, (item) => item.category);
console.log("카테고리별 주문:", grouped);

// ES2023: 원본을 보존하는 toSorted
const sortedPrices = orders.map((o) => o.price).toSorted((a, b) => a - b);
console.log("정렬된 가격:", sortedPrices);

// ES2024: Promise.withResolvers
const { promise, resolve } = Promise.withResolvers();
setTimeout(() => resolve("준비 완료!"), 100);
console.log("Promise 결과:", await promise);
```

위 파일이 ES 모듈로 인식되도록 `es2024-check.mjs`로 저장하고 실행하면 다음과 같은 출력이 나타납니다.

```bash
node es2024-check.mjs
```

```text
카테고리별 주문: [Object: null prototype] {
  book: [
    { id: 1, category: 'book', price: 18000 },
    { id: 3, category: 'book', price: 22000 }
  ],
  device: [ { id: 2, category: 'device', price: 45000 } ]
}
정렬된 가격: [ 18000, 22000, 45000 ]
Promise 결과: 준비 완료!
```

## 1.3 주요 JavaScript 엔진

JavaScript 코드는 운영체제가 직접 실행할 수 있는 기계어가 아니라 텍스트 소스 코드입니다. 이 소스를 파싱하고, 최적화하고, 실행하는 소프트웨어 구성 요소가 **JavaScript 엔진**입니다.

| 엔진 | 개발 주체 | 대표 탑재 환경 | 특징 |
|---|---|---|---|
| **V8** | Google | Chrome, Edge, Node.js, Deno, Electron | C++ 기반, 인라인 캐싱·히든 클래스, Ignition/Sparkplug/Maglev/TurboFan 계층화 컴파일 |
| **SpiderMonkey** | Mozilla | Firefox | 최초의 JavaScript 엔진, IonMonkey/Warp 최적화 파이프라인 |
| **JavaScriptCore (JSC)** | Apple | Safari, Bun, React Native(iOS) | LLInt → Baseline → DFG → FTL 4단계 티어링으로 빠른 기동과 높은 처리량 균형 |

엔진이 달라도 ECMAScript 표준을 준수하므로 기본 문법과 결과는 동일해야 합니다. 하지만 가비지 컬렉션 주기, JIT 최적화 조건, 호스트 API 구현 차이 때문에 성능 특성은 조금씩 다를 수 있습니다.

### 주요 JavaScript 런타임과 `globalThis`

엔진만으로 파일 입출력이나 HTTP 서버를 다룰 수는 없습니다. 엔진을 감싸는 **호스트 런타임**이 시스템 API를 제공합니다.

| 런타임 | 탑재 엔진 | 주요 용도 | 특징 |
|---|---|---|---|
| **브라우저** | V8 / SpiderMonkey / JSC | 프론트엔드 웹 앱 | DOM, CSSOM, Web APIs(`fetch`, `localStorage`) |
| **Node.js** | V8 | 백엔드 서버, CLI, 빌드 도구 | `libuv` 기반 비동기 I/O, 방대한 npm 생태계 |
| **Deno** | V8 | 보안 중심 서버/엣지 런타임 | 기본 권한 격리, TypeScript/Web APIs 기본 내장 |
| **Bun** | JavaScriptCore | 초고속 런타임·번들러·테스트 | Zig 기반 빠른 기동, npm 호환 및 내장 번들러 |

런타임마다 전역 객체 이름이 달랐습니다(브라우저 `window`, Node.js `global`, Web Worker `self`). ES2020에서 도입된 **`globalThis`** 를 사용하면 어느 환경에서나 일관되게 전역 객체에 접근할 수 있습니다.

```js
// runtime-check.mjs
const runtime =
  typeof globalThis.process !== "undefined"
    ? `Node.js ${globalThis.process.version}`
    : typeof globalThis.window !== "undefined"
      ? "Web Browser"
      : "Other JS Runtime";

console.log("현재 실행 환경:", runtime);
console.log("fetch 지원 여부:", typeof globalThis.fetch === "function");
console.log("globalThis === self/global:", typeof globalThis === "object");
```

```bash
node runtime-check.mjs
```

```text
현재 실행 환경: Node.js v22.14.0
fetch 지원 여부: true
globalThis === self/global: true
```

## 1.4 인터프리터와 JIT(Just-In-Time) 컴파일러

과거의 JavaScript는 코드를 한 줄씩 해석하는 느린 인터프리터 언어였습니다. 하지만 현대 엔진은 **인터프리터의 빠른 시작 속도**와 **컴파일러의 빠른 실행 속도**를 결합한 **JIT(Just-In-Time) 컴파일** 전략을 사용합니다.

V8 엔진의 실행 파이프라인을 단순화하면 다음과 같습니다.

1. **파싱(Parsing) → AST 생성:** 소스 코드를 토큰 단위로 쪼개고(렉싱), 문법 구조를 표현하는 추상 구문 트리(AST, Abstract Syntax Tree)를 만듭니다.
2. **Ignition (인터프리터):** AST를 가볍고 빠른 바이트코드(Bytecode)로 변환해 즉시 실행합니다. 동시에 어떤 함수와 타입이 자주 쓰이는지 프로파일링 정보를 수집합니다.
3. **Sparkplug / Maglev (중간 계층 JIT):** 자주 실행되는("뜨거운", hot) 코드를 빠르게 비최적화/중간 최적화 기계어로 컴파일해 바이트코드 해석 오버헤드를 줄입니다.
4. **TurboFan (최적화 컴파일러):** 반복 횟수가 매우 높고 타입 패턴이 안정적인 코드를 공격적으로 최적화한 네이티브 기계어로 컴파일합니다.
5. **역최적화(Deoptimization):** 만약 "항상 숫자만 들어오던 함수"에 갑자기 문자열이나 객체가 전달되어 가정이 깨지면, 엔진은 안전한 바이트코드 실행으로 되돌아갑니다.

아래 코드로 엔진이 일관된 타입과 객체 구조를 얼마나 선호하는지 체감해 볼 수 있습니다.

```js
// jit-demo.mjs
function sumNumbers(limit) {
  let total = 0;
  for (let i = 0; i < limit; i++) {
    total += i;
  }
  return total;
}

// 워밍업(프로파일링 및 JIT 최적화 유도)
sumNumbers(100_000);

console.time("단일 타입(숫자) 반복");
const result1 = sumNumbers(50_000_000);
console.timeEnd("단일 타입(숫자) 반복");
console.log("합계:", result1);

// 항상 같은 속성 순서로 객체를 생성하면 히든 클래스(Shape)를 공유하기 유리합니다.
function createPoint(x, y) {
  return { x, y };
}
const p1 = createPoint(10, 20);
const p2 = createPoint(30, 40);
console.log("좌표 예시:", p1, p2);
```

```bash
node jit-demo.mjs
```

```text
단일 타입(숫자) 반복: 41.2ms
합계: 1249999975000000
좌표 예시: { x: 10, y: 20 } { x: 30, y: 40 }
```

실행 시간은 CPU 사양과 Node.js 버전에 따라 다르지만, 수천만 번의 숫자 덧셈이 수십 밀리초 안에 끝나는 것은 바로 JIT 최적화 덕분입니다.

> **엔진 친화적 코드를 작성하는 간단한 습관**  
> 1. 객체의 속성은 생성 시점에 모두 초기화하고, 조건에 따라 나중에 동적으로 속성을 추가·삭제(`delete`)하는 패턴은 가급적 피합니다.  
> 2. 하나의 함수나 배열에는 일관된 자료형을 담아 전달하면 엔진의 타입 추론(인라인 캐싱)이 안정적으로 유지됩니다.

## 1.5 JavaScript 런타임과 이벤트 루프 개요

JavaScript 엔진 자체는 **단일 스레드(Single Thread)** 로 동작하며, 하나의 **콜 스택(Call Stack)** 과 **메모리 힙(Memory Heap)** 만 가지고 있습니다. 그럼에도 브라우저나 Node.js에서 네트워크 요청, 타이머, 파일 읽기를 논블로킹(Non-blocking)으로 동시에 처리할 수 있는 이유는 **호스트 런타임(Web APIs / libuv)** 과 **이벤트 루프(Event Loop)** 가 엔진을 감싸고 있기 때문입니다.

![JavaScript 이벤트 루프](images/js-event-loop.svg)

위 다이어그램에서 핵심 흐름을 요약하면 다음과 같습니다.

1. **동기 코드 실행:** 호출된 함수는 `Call Stack`에 쌓이고(push), 실행이 끝나면 빠집니다(pop).
2. **비동기 작업 위임:** `setTimeout`, `fetch`, `fs.readFile` 같은 작업은 엔진이 직접 기다리지 않고 호스트 환경(브라우저의 Web APIs, Node.js의 libuv)에 위임합니다.
3. **큐 대기:** 비동기 작업이 끝나면 콜백은 성격에 따라 **Microtask Queue**(Promise `.then`, `queueMicrotask`, `async/await` 후속 코드) 또는 **Macrotask Queue**(`setTimeout`, `setInterval`, I/O, UI 이벤트)에 들어갑니다.
4. **이벤트 루프 스케줄링:** `Call Stack`이 완전히 비면 이벤트 루프는 먼저 **Microtask Queue를 전부 비운 뒤**, **Macrotask Queue에서 작업 하나**를 꺼내 실행합니다.

이 실행 순서는 다음 예제로 바로 확인할 수 있습니다.

```js
// event-loop-preview.mjs
console.log("1. 동기 시작");

setTimeout(() => {
  console.log("4. Macrotask (setTimeout 0ms)");
}, 0);

Promise.resolve().then(() => {
  console.log("3. Microtask (Promise.then)");
});

console.log("2. 동기 종료");
```

```bash
node event-loop-preview.mjs
```

```text
1. 동기 시작
2. 동기 종료
3. Microtask (Promise.then)
4. Macrotask (setTimeout 0ms)
```

`setTimeout(..., 0)`이 `Promise.then()`보다 먼저 작성되었지만, 마이크로태스크 큐가 매크로태스크 큐보다 우선순위가 높기 때문에 항상 `3 → 4` 순서로 출력됩니다. 이벤트 루프의 세부 규칙과 Node.js 단계별 차이는 11장에서 자세히 다룹니다.

## 1.6 자주 하는 오해와 함정

- **오해 1: "JavaScript는 Java의 가벼운 버전이다."**  
  두 언어는 문법의 중괄호 스타일이 비슷할 뿐, 타입 시스템·프로토타입 객체 모델·일급 함수·단일 스레드 비동기 모델 등 근본 설계가 완전히 다릅니다.
- **오해 2: "JavaScript는 인터프리터 언어라서 느리다."**  
  현대 엔진(V8, SpiderMonkey, JSC)은 모두 다계층 JIT 컴파일러를 내장하여 대부분의 웹·I/O 중심 애플리케이션에서 매우 높은 성능을 냅니다.
- **오해 3: "`setTimeout(fn, 0)`은 정확히 0밀리초 뒤에 실행된다."**  
  0ms는 "최소 대기 시간"을 뜻할 뿐, 현재 콜 스택과 마이크로태스크 큐가 비워진 뒤에야 실행됩니다.

## 요약

- JavaScript는 1995년 브라우저 스크립트 언어로 시작해 **ECMAScript(ECMA-262)** 표준을 통해 연례 릴리스(**ES2024**) 체제로 진화하고 있습니다.
- **TC39**는 Stage 0부터 Stage 4(최종 표준)까지 단계별 검증을 거쳐 언어 기능을 채택합니다.
- V8, SpiderMonkey, JavaScriptCore 같은 엔진은 **인터프리터 + JIT 컴파일러** 파이프라인을 결합해 빠른 기동과 높은 실행 속도를 동시에 달성합니다.
- 단일 스레드 엔진이 비동기 작업을 매끄럽게 처리하는 핵심은 호스트 환경(Web APIs / libuv)과 **이벤트 루프(Microtask 우선 처리)** 입니다.

## 연습문제

1. ECMAScript와 JavaScript의 차이를 설명하고, `Array.prototype.toSorted()`와 `fetch()` 중 어느 쪽이 ECMAScript 표준인지 판별해 보세요.
2. TC39의 Stage 0~4 중 실무 프로젝트에서 별도의 경고 없이 바로 사용해도 좋은 단계는 무엇이며, 그 이유는 무엇인지 적어 보세요.
3. 위 `event-loop-preview.mjs` 코드에 `queueMicrotask(() => console.log("A"))`를 `Promise.resolve().then(...)` 아래에 추가했을 때 출력 순서를 먼저 예측하고, Node.js로 실행해 검증해 보세요.
4. `node -v` 명령으로 현재 설치된 Node.js 버전을 확인하고, `Object.groupBy`가 지원하는지 터미널에서 테스트해 보세요. (Node.js 21+ / 22 LTS 이상에서 기본 지원)

---

[◀ 이전: 목차](00-목차.md) | [📖 목차](00-목차.md) | [다음: 2장. 개발 환경과 기초 문법 ▶](ch02-개발환경_Node_브라우저콘솔과기초문법.md)
