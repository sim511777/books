# 2장. 개발 환경(Node.js, 브라우저 콘솔)과 기초 문법

[◀ 이전: 1장. JavaScript 역사와 엔진](ch01-JavaScript역사와엔진_ECMAScript표준.md) | [📖 목차](00-목차.md) | [다음: 3장. 자료형, 변수, 연산자와 형변환 ▶](ch03-자료형_변수_연산자와형변환.md)

---

JavaScript를 배우는 가장 빠른 방법은 코드를 직접 작성하고 즉시 결과를 확인하는 것입니다. 이 장에서는 **Node.js 22 LTS**와 **브라우저 개발자 도구(DevTools)** 로 실습 환경을 구성하고, 앞으로 모든 장의 토대가 되는 기초 문법 규칙(Strict Mode, 문과 표현식, 세미콜론과 ASI, 주석, 콘솔 출력)을 정리합니다.

## 2.1 Node.js 22 LTS 설치와 기본 실행

**Node.js**는 Chrome의 V8 엔진을 브라우저 밖으로 꺼내 운영체제에서 JavaScript를 실행할 수 있게 해 주는 런타임입니다. 이 책의 모든 표준 JavaScript 예제는 **Node.js 22 LTS** 이상을 기준으로 작성했습니다.

### 설치 확인 및 버전 점검

Node.js 공식 홈페이지(https://nodejs.org)에서 **22 LTS** 버전을 설치하거나, 버전 관리자(`nvm`, `fnm`, `volta` 등)로 설치한 뒤 터미널에서 버전을 확인합니다.

```bash
node -v
npm -v
```

```text
v22.14.0
10.9.2
```

> **참고 (ES 모듈 모드 기본 활용)**  
> Node.js에서 최신 `import`/`export` 문법과 최상위 `await`를 쓰려면 파일 확장자를 `.mjs`로 저장하거나, 프로젝트 루트의 `package.json`에 `"type": "module"`을 추가합니다.

실습용 폴더를 만들고 `package.json`을 초기화해 봅시다.

```bash
mkdir js-es2024-study
cd js-es2024-study
npm init -y
```

생성된 `package.json`을 열어 `"type": "module"` 항목을 추가하면 `.js` 파일도 모두 ES 모듈(기본적으로 Strict Mode 적용)로 실행됩니다.

```json
{
  "name": "js-es2024-study",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/hello.js"
  }
}
```

### Node.js REPL(대화형 셸)과 `--watch` 모드

파일을 만들지 않고 짧은 식을 바로 테스트하고 싶다면 터미널에 `node`만 입력해 **REPL(Read-Eval-Print Loop)** 을 실행합니다.

```bash
node
```

```text
Welcome to Node.js v22.14.0.
Type ".help" for more information.
> 2 ** 10
1024
> [10, 20, 30].map(n => n * 2)
[ 20, 40, 60 ]
> .exit
```

Node.js 22 LTS에서는 파일을 수정할 때마다 자동으로 재실행해 주는 내장 `--watch` 플래그도 사용할 수 있습니다.

```bash
node --watch src/hello.js
```

## 2.2 브라우저 개발자 도구(DevTools) 콘솔 활용

웹 브라우저(Chrome, Edge, Firefox)는 모두 강력한 개발자 도구를 내장하고 있습니다.

1. 브라우저에서 `F12` 또는 `Ctrl + Shift + I` (macOS: `Cmd + Option + I`)를 누릅니다.
2. **Console** 탭을 선택합니다.
3. 여러 줄을 입력하려면 `Shift + Enter`, 실행하려면 `Enter`를 누릅니다.

콘솔에서는 단순한 `console.log()` 외에도 디버깅 효율을 높이는 다양한 메서드를 제공합니다.

```js
// console-methods.js
const users = [
  { id: 1, name: "지민", role: "admin" },
  { id: 2, name: "현우", role: "editor" },
  { id: 3, name: "서연", role: "viewer" },
];

console.log("일반 로그:", users.length, "명");
console.info("정보 메시지: 서버 연결 준비 완료");
console.warn("경고 메시지: 곧 deprecated될 옵션입니다.");
console.error("에러 메시지: 필수 설정 값이 누락되었습니다.");

// 배열/객체를 표 형태로 보기 좋게 출력
console.table(users);

// 실행 시간 측정
console.time("합계 계산");
let sum = 0;
for (let i = 1; i <= 1_000_000; i++) sum += i;
console.timeEnd("합계 계산");

// 조건이 거짓일 때만 에러 출력
console.assert(sum > 0, "합계는 양수여야 합니다.");
```

```bash
node console-methods.js
```

```text
일반 로그: 3 명
정보 메시지: 서버 연결 준비 완료
경고 메시지: 곧 deprecated될 옵션입니다.
에러 메시지: 필수 설정 값이 누락되었습니다.
┌─────────┬────┬────────┬──────────┐
│ (index) │ id │ name   │ role     │
├─────────┼────┼────────┼──────────┤
│ 0       │ 1  │ '지민' │ 'admin'  │
│ 1       │ 2  │ '현우' │ 'editor' │
│ 2       │ 3  │ '서연' │ 'viewer' │
└─────────┴────┴────────┴──────────┘
합계 계산: 2.18ms
```

### 브라우저에서 HTML로 스크립트 연결하기

브라우저에서 직접 파일로 실행할 때는 `<script type="module">` 태그를 사용하는 것이 현대적인 표준입니다.

```html
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <title>JavaScript 첫 실행</title>
    <script type="module" src="./hello.js"></script>
  </head>
  <body>
    <h1>DevTools Console을 열어 결과를 확인하세요.</h1>
  </body>
</html>
```

`<script type="module">`은 문서 파싱을 막지 않고(기본 `defer` 동작) 자동으로 **Strict Mode**를 활성화합니다.

## 2.3 Strict Mode (엄격 모드)

ES5에서 도입된 **Strict Mode(`"use strict";`)** 는 JavaScript의 느슨하고 위험한 레거시 동작을 금지하여 버그를 조기에 발견하게 해 줍니다.

- 선언하지 않은 변수에 값을 대입하면 암묵적 전역 변수를 만들지 않고 `ReferenceError`를 발생시킵니다.
- 읽기 전용 속성이나 삭제할 수 없는 속성을 변경·삭제하려 할 때 조용히 무시하지 않고 `TypeError`를 던집니다.
- 함수의 일반 호출 시 `this`가 전역 객체(`globalThis`)가 아닌 `undefined`가 됩니다.
- 중복된 매개변수 이름(`function fn(a, a) {}`)을 허용하지 않습니다.

```js
"use strict";

// 1. 선언 없는 변수 할당 → ReferenceError
try {
  undeclaredVar = 123;
} catch (err) {
  console.log("에러 포착:", err.name, "-", err.message);
}

// 2. 일반 함수 호출 시 this는 undefined
function showThis() {
  return this;
}
console.log("Strict Mode this:", showThis());
```

```text
에러 포착: ReferenceError - undeclaredVar is not defined
Strict Mode this: undefined
```

> **알아두기:** ES 모듈(`import`/`export`, `.mjs`, `"type": "module"`)과 `class` 내부 코드는 `"use strict";`를 직접 적지 않아도 **항상 자동으로 Strict Mode**가 적용됩니다.

## 2.4 문(Statement)과 표현식(Expression)

JavaScript 코드를 정확히 읽고 쓰려면 **문(Statement)** 과 **표현식(Expression)** 의 차이를 구분해야 합니다.

- **표현식(Expression):** 평가되면 **하나의 값(value)** 을 만들어 내는 코드 조각입니다. 변수에 할당하거나 함수 인자로 넘길 수 있습니다.
  - 예: `42`, `"안녕"`, `10 + 20`, `user.name`, `x > 5 ? "크다" : "작다"`, `Math.max(1, 2)`
- **문(Statement):** 어떤 **동작(action)** 을 수행하는 단위입니다. 일반적으로 그 자체로 값이 되지 않으므로 변수에 직접 할당할 수 없습니다.
  - 예: `let x = 10;`, `if (x > 0) { ... }`, `for (...) { ... }`, `return x;`

```js
// 표현식은 값으로 평가되므로 템플릿 리터럴이나 변수 할당 자리에 올 수 있습니다.
const age = 23;
const status = age >= 20 ? "성인" : "미성년자"; // 삼항 연산자 = 표현식
console.log(`상태: ${status}, 내년 나이: ${age + 1}`);

// 문(if문)은 값 자리에 직접 넣을 수 없습니다.
// const invalid = if (age >= 20) { "성인" }; // SyntaxError!
```

이 구분은 React(JSX), 화살표 함수의 암시적 반환(`x => x * 2`), 템플릿 리터럴(`${...}`)을 이해할 때 매우 중요합니다.

## 2.5 세미콜론과 자동 세미콜론 삽입(ASI)

JavaScript는 대부분의 문 끝에 세미콜론(`;`)을 생략해도 엔진이 **자동 세미콜론 삽입(ASI, Automatic Semicolon Insertion)** 규칙으로 줄바꿈을 해석합니다. 하지만 ASI가 개발자의 의도와 다르게 동작하는 **유명한 함정**이 몇 가지 있습니다.

### 함정 1: 다음 줄이 `(`, `[`, `` ` ``, `/`, `+`, `-`로 시작할 때

```js
// ❌ 위험한 코드: 세미콜론이 없으면 함수 호출로 오해함
const name = "Minji"
["안녕", "반가워"].forEach((msg) => console.log(msg))
// 엔진 해석: const name = "Minji"["안녕", "반가워"].forEach(...) → TypeError!
```

### 함정 2: `return` 뒤에 줄바꿈이 올 때

```js
// ❌ 의도와 다르게 undefined를 반환
function getUser() {
  return
  {
    name: "Minji"
  }
}
console.log(getUser()); // undefined
```

엔진이 `return` 바로 뒤에 세미콜론을 삽입해 `return;`으로 해석하기 때문입니다.

```js
// ✅ 올바른 작성: 세미콜론을 일관되게 붙이고, 여는 중괄호는 같은 줄에 둡니다.
function getUser() {
  return {
    name: "Minji",
  };
}
console.log(getUser()); // { name: 'Minji' }
```

> **실무 권장:** 팀 코드 스타일은 **Prettier**나 **ESLint**로 통일합니다. 입문 단계에서는 모든 문 끝에 세미콜론(`;`)을 명시하는 습관이 ASI 함정을 피하는 데 유리합니다.

## 2.6 주석과 JSDoc 스타일 문서화

코드를 설명할 때는 "무엇을 하는가"보다 **"왜 이렇게 했는가"** 를 주석으로 남기는 것이 좋습니다.

```js
// 한 줄 주석: 간단한 의도 설명
const TAX_RATE = 0.1; // 부가가치세 10% (2025년 기준)

/*
  여러 줄 주석:
  복잡한 알고리즘 개요나 임시 주의 사항을 적을 때 사용합니다.
*/

/**
 * 상품 가격에 세금을 더한 최종 금액을 계산합니다. (JSDoc)
 * @param {number} price - 세전 가격 (원)
 * @param {number} [taxRate=TAX_RATE] - 적용할 세율 (0~1)
 * @returns {number} 반올림된 세후 가격
 */
function calculateTotalPrice(price, taxRate = TAX_RATE) {
  return Math.round(price * (1 + taxRate));
}

console.log("최종 결제 금액:", calculateTotalPrice(15000));
```

`/** ... */` 형태의 **JSDoc** 주석은 VS Code가 자동으로 읽어 코드 자동완성과 매개변수 타입 힌트를 제공해 줍니다.

## 2.7 첫 번째 실용 스크립트 작성하기

배운 내용을 모아 Node.js 22 LTS에서 실행 가능한 간단한 주문 영수증 출력 스크립트 `src/receipt.js`를 작성해 봅시다.

```js
// src/receipt.js
const storeName = "코딩 북스토어";
const items = [
  { title: "모던 JavaScript 입문", qty: 1, unitPrice: 28000 },
  { title: "알고리즘 노트", qty: 2, unitPrice: 12000 },
];

const TAX_RATE = 0.1;

function formatKRW(amount) {
  return `${amount.toLocaleString("ko-KR")}원`;
}

let subtotal = 0;
console.log(`=== ${storeName} 영수증 ===`);

for (const item of items) {
  const lineTotal = item.qty * item.unitPrice;
  subtotal += lineTotal;
  console.log(`- ${item.title} x${item.qty}: ${formatKRW(lineTotal)}`);
}

const tax = Math.round(subtotal * TAX_RATE);
const grandTotal = subtotal + tax;

console.log("-------------------------");
console.log(`소계: ${formatKRW(subtotal)}`);
console.log(`부가세(10%): ${formatKRW(tax)}`);
console.log(`총 합계: ${formatKRW(grandTotal)}`);
```

```bash
node src/receipt.js
```

```text
=== 코딩 북스토어 영수증 ===
- 모던 JavaScript 입문 x1: 28,000원
- 알고리즘 노트 x2: 24,000원
-------------------------
소계: 52,000원
부가세(10%): 5,200원
총 합계: 57,200원
```

## 2.8 흔한 실수와 주의 사항

- **대소문자 구분 실수:** JavaScript는 식별자의 대소문자를 엄격하게 구분합니다. `userName`과 `username`은 완전히 다른 변수입니다.
- **전역 오염:** Strict Mode 없이 변수를 선언하지 않고 대입하면 전역 객체에 붙어 디버깅하기 어려운 버그를 만듭니다. 항상 ES 모듈(`"type": "module"` 또는 `.mjs`)과 `const`/`let`을 사용하세요.
- **콘솔 로그 방치:** 디버깅용 `console.log()`를 운영 코드에 대량으로 남기면 로그 가독성과 보안(민감 정보 노출)에 악영향을 줍니다.

## 요약

- 실습 환경은 **Node.js 22 LTS**(`node --watch`, REPL 포함)와 **브라우저 DevTools Console**(`console.table`, `console.time` 등)을 함께 활용합니다.
- **Strict Mode**는 선언 없는 변수 할당 등 위험한 레거시 동작을 차단하며, ES 모듈과 `class` 내부에서는 자동 적용됩니다.
- **표현식**은 값으로 평가되는 코드 조각이고, **문**은 동작을 수행하는 코드 단위입니다.
- **ASI** 때문에 `return` 뒤 줄바꿈이나 `[`, `(`로 시작하는 다음 줄에서 예기치 않은 오류가 생길 수 있으므로 세미콜론을 일관되게 작성합니다.

## 연습문제

1. Node.js REPL을 실행해 `(1 + 2 + 3 + 4 + 5) / 5`와 `new Date().toLocaleDateString("ko-KR")`을 계산해 보세요.
2. `src/receipt.js`에 할인율(`discountRate = 0.05`)을 추가해 소계에서 할인을 적용한 뒤 부가세를 계산하도록 수정해 보세요.
3. 다음 코드가 왜 `undefined`를 출력하는지 ASI 규칙으로 설명하고, 올바르게 수정해 보세요.
   ```js
   function makeConfig() {
     return
     {
       theme: "dark",
       fontSize: 16
     }
   }
   ```
4. 브라우저 DevTools Console에서 3개 이상의 책 객체를 배열로 만들고 `console.table()`로 표 형태 출력을 확인해 보세요.

---

[◀ 이전: 1장. JavaScript 역사와 엔진](ch01-JavaScript역사와엔진_ECMAScript표준.md) | [📖 목차](00-목차.md) | [다음: 3장. 자료형, 변수, 연산자와 형변환 ▶](ch03-자료형_변수_연산자와형변환.md)
