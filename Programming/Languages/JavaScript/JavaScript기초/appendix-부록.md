# 부록. JavaScript 빠른 참조 치트시트

[◀ 이전: 18장. 실전 프로젝트: 칸반 보드 및 API 클라이언트](ch18-실전프로젝트_칸반보드및API클라이언트.md) | [📖 목차](00-목차.md)

---

이 부록은 실무에서 바로 찾아볼 수 있도록 **ES2015~ES2024 버전별 핵심 기능**, **내장 객체/배열/문자열 빠른 참조**, **Node.js와 브라우저 API 비교**, **자주 만나는 에러 코드와 디버깅 체크리스트**, **핵심 용어집**, **추천 학습 자료**를 한곳에 정리했습니다.

---

## A.1 ES2015–ES2024 버전별 핵심 기능 치트시트

| 버전 | 핵심 추가 기능 |
| --- | --- |
| **ES2015 (ES6)** | `let`/`const`, 화살표 함수, 클래스, 템플릿 리터럴, 구조 분해, 기본 매개변수, `Promise`, 모듈(`import`/`export`), `Map`/`Set`, `Symbol`, `Proxy`/`Reflect` |
| **ES2016** | `Array.prototype.includes()`, 거듭제곱 연산자(`**`) |
| **ES2017** | `async`/`await`, `Object.values()`, `Object.entries()`, `String.prototype.padStart`/`padEnd`, `SharedArrayBuffer`/`Atomics` |
| **ES2018** | 객체 Rest/Spread(`{ ...a }`), `Promise.prototype.finally()`, 비동기 이터레이션(`for await...of`), 정규식 명명 캡처 그룹 |
| **ES2019** | `Array.prototype.flat`/`flatMap`, `Object.fromEntries()`, `String.prototype.trimStart`/`trimEnd`, 선택적 `catch` 바인딩 |
| **ES2020** | 옵셔널 체이닝(`?.`), 널 병합(`??`), `BigInt`, `Promise.allSettled()`, `globalThis`, 동적 `import()`, `String.prototype.matchAll()` |
| **ES2021** | `String.prototype.replaceAll()`, `Promise.any()`, 논리 할당 연산자(`&&=`, `||=`, `??=`), 숫자 구분자(`1_000_000`), `WeakRef`/`FinalizationRegistry` |
| **ES2022** | 클래스 Private 필드(`#x`), 최상위 `await`, `Array.prototype.at()`, `Object.hasOwn()`, `Error.cause` |
| **ES2023** | 불변 배열 메서드(`toSorted`, `toReversed`, `toSpliced`, `with`), `findLast`/`findLastIndex`, 해시뱅 문법(`#!`) |
| **ES2024** | `Object.groupBy`, `Map.groupBy`, `Promise.withResolvers`, `ArrayBuffer.prototype.resize`/`transfer`, 정규식 `/v` 플래그, `Atomics.waitAsync`, `isWellFormed`/`toWellFormed` |

---

## A.2 내장 객체 · 배열 · 문자열 빠른 참조

### 배열(`Array`) 주요 메서드

| 분류 | 메서드 | 비고 |
| --- | --- | --- |
| 변환 | `map`, `filter`, `flatMap`, `reduce`, `reduceRight` | 새 배열/값 반환 (비파괴) |
| 검색 | `find`, `findLast`, `findIndex`, `some`, `every`, `includes` | 조건 평가 및 단락 평가 지원 |
| 불변 변경 (ES2023) | `toSorted`, `toReversed`, `toSpliced`, `with(idx, val)` | 원본 배열을 변경하지 않음 |
| 파괴적 변경 | `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse` | 원본 배열을 직접 수정 |
| 인덱싱/그룹 | `at(-1)`, `Object.groupBy(arr, fn)`, `Map.groupBy(arr, fn)` | 음수 인덱스, 그룹화 |

### 객체(`Object`) 및 컬렉션 유틸리티

- `Object.keys(obj)` / `Object.values(obj)` / `Object.entries(obj)` / `Object.fromEntries(entries)`
- `Object.hasOwn(obj, key)`: `null`-프로토타입 객체에도 안전한 소유 속성 확인
- `Object.freeze(obj)` / `Object.seal(obj)`: 불변성 제어 (얕은 적용)
- `structuredClone(value)`: `Map`, `Set`, `Date`, `RegExp`, 순환 참조까지 지원하는 깊은 복사
- `Map` / `Set`: 순서 보장, 임의 타입 키(`Map`), 중복 제거(`Set`)

### 문자열(`String`) 주요 메서드

- 검색: `includes`, `startsWith`, `endsWith`, `indexOf`, `matchAll`
- 변환: `trim`/`trimStart`/`trimEnd`, `replaceAll`, `padStart`/`padEnd`, `slice`, `split`
- 유니코드 (ES2024): `isWellFormed()`, `toWellFormed()`

---

## A.3 Node.js vs 브라우저 API 비교표

| 기능 영역 | 브라우저 | Node.js | 공통 표준 여부 |
| --- | --- | --- | --- |
| HTTP 요청 | `fetch()` | `fetch()` (Node 18+ 내장) | 공통 |
| 요청 취소 | `AbortController` / `AbortSignal` | `AbortController` / `AbortSignal` | 공통 |
| UUID / 암호화 | `crypto.randomUUID()`, `SubtleCrypto` | `crypto.randomUUID()`, `node:crypto` | 부분 공통 |
| 타이머 | `setTimeout` / `setInterval` | `setTimeout` / `setInterval` (객체 반환) | 거의 공통 |
| 바이너리/스트림 | `Blob`, `ReadableStream`, `TextEncoder` | `Blob`, `ReadableStream`, `TextEncoder`, `Buffer` | 웹 스트림 공통 |
| 로컬 저장소 | `localStorage`, `sessionStorage`, `IndexedDB` | 없음 (파일/DB 사용) | 브라우저 전용 |
| 파일 시스템 | 제한적 File API / OPFS | `node:fs/promises`, `node:path` | Node 중심 |
| UI / DOM | `document`, `window`, `EventTarget` | `EventTarget`만 내장 (DOM 없음) | `EventTarget` 공통 |
| 전역 객체 | `window` / `globalThis` | `global` / `globalThis` | `globalThis` 공통 |
| 테스트 러너 | 외부 도구 (Vitest, Playwright) | `node:test`, `node:assert/strict` | Node 내장 |

---

## A.4 흔한 에러 유형과 디버깅 체크리스트

| 에러 타입 | 대표 메시지 / 원인 | 해결 체크리스트 |
| --- | --- | --- |
| `TypeError` | `Cannot read properties of undefined` | 옵셔널 체이닝(`?.`), API 응답 스키마, 초기값 확인 |
| `TypeError` | `xxx is not a function` | import 경로(default vs named), `this` 바인딩 유실 확인 |
| `ReferenceError` | `Cannot access 'x' before initialization` | `let`/`const` TDZ(일시적 사각지대) 및 선언 순서 확인 |
| `SyntaxError` | `Unexpected token '<'` in JSON parse | API가 JSON 대신 HTML 에러 페이지(404/500)를 반환했는지 `res.ok`와 `Content-Type` 확인 |
| `RangeError` | `Maximum call stack size exceeded` | 재귀 함수의 기저 조건(base case) 및 무한 순환 참조 확인 |
| `AbortError` | `This operation was aborted` | `AbortController` 타임아웃/언마운트 취소 여부를 정상 흐름으로 분기 처리 |
| `ERR_MODULE_NOT_FOUND` | Node.js ESM 경로 오류 | 상대 경로 확장자(`.js`) 명시, `package.json`의 `"type": "module"` 확인 |

### 빠른 디버깅 체크리스트

1. 브라우저/Node 콘솔의 **최초 에러 스택**의 파일명과 줄 번호를 먼저 확인했는가?
2. `await` 누락으로 `Promise { <pending> }` 객체를 직접 다루고 있지 않은가?
3. 배열이나 객체의 **원본 변이(mutation)** 때문에 예기치 않은 사이드 이펙트가 발생하지 않았는가?
4. 네트워크 탭에서 상태 코드, 요청 헤더(`Content-Type`, CORS), 응답 본문을 직접 확인했는가?
5. 메모리 누수가 의심된다면 `removeEventListener`/`AbortController.signal`과 타이머 정리가 되었는가?

---

## A.5 핵심 용어집

- **클로저(Closure)**: 함수가 선언된 당시의 렉시컬 환경(상위 스코프 변수)을 기억하여 외부에서도 접근할 수 있는 함수 조합.
- **이벤트 루프(Event Loop)**: 콜 스택이 비어 있을 때 마이크로태스크 큐(`Promise.then`)를 우선 처리하고, 이어서 매크로태스크 큐(`setTimeout`, I/O)를 실행하는 동시성 모델.
- **프로토타입(Prototype)**: JavaScript 객체가 상속을 구현하는 위임 객체 체인.
- **반응형(Reactivity)**: 상태 변경을 자동으로 감지하여 의존하는 UI나 계산 로직을 재실행하는 프로그래밍 패턴.
- **TDZ(Temporal Dead Zone)**: `let`/`const` 변수가 스코프에 진입했지만 초기화되기 전까지 접근이 금지되는 구간.
- **XSS / CSRF**: 각각 악성 스크립트 삽입 공격과 인증된 사용자의 권한을 도용하는 위조 요청 공격.
- **트리 셰이킹(Tree Shaking)**: 번들러가 ESM의 정적 `import`/`export` 구조를 분석해 사용되지 않는 코드를 제거하는 최적화.
- **새니타이징(Sanitizing)**: 신뢰할 수 없는 HTML/문자열에서 위험한 태그와 속성을 제거하는 보안 처리.

---

## A.6 추천 학습 자료

- **MDN Web Docs (JavaScript)**: 표준 API, 브라우저 호환성, ES2024+ 메서드 명세 확인의 1차 레퍼런스
- **TC39 Proposals (`github.com/tc39/proposals`)**: Stage 1~4 단계의 차기 ECMAScript 표준 제안 추적
- **Node.js 공식 문서 (`nodejs.org/api`)**: `node:test`, `node:fs/promises`, 스트림, 워커 스레드 가이드
- **OWASP Cheat Sheet Series**: XSS, CSRF, 프로토타입 오염 방지 실무 보안 체크리스트

---

[◀ 이전: 18장. 실전 프로젝트: 칸반 보드 및 API 클라이언트](ch18-실전프로젝트_칸반보드및API클라이언트.md) | [📖 목차](00-목차.md)
