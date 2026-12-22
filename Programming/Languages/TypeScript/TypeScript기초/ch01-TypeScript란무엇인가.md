# 1장. TypeScript란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 프로그램 ▶](ch02-개발환경설정과첫프로그램.md)

---

웹 브라우저에서 실행되는 작은 스크립트 언어로 출발한 **JavaScript**는 이제 프론트엔드, 백엔드(Node.js), 데스크톱 앱, 모바일 앱, CLI 도구까지 아우르는 범용 언어가 되었습니다. 그러나 애플리케이션 규모가 커지면서 JavaScript의 동적 타입 특성 때문에 발생하는 런타임 오류와 유지보수 어려움이 큰 과제로 떠올랐습니다.

**TypeScript**는 이러한 문제를 해결하기 위해 Microsoft가 개발하고 오픈소스로 공개한 프로그래밍 언어입니다. 한 문장으로 정의하면 **“JavaScript에 정적 타입 시스템을 더한 상위 집합(Superset)”**입니다. 이 장에서는 TypeScript가 왜 필요한지, JavaScript와 어떤 관계인지, 그리고 TypeScript 코드가 실제로 어떻게 검사되고 실행되는지 전체 그림을 살펴봅니다.

---

## 1.1 왜 TypeScript를 사용할까요?

JavaScript는 변수에 어떤 값이든 자유롭게 대입할 수 있는 **동적 타입(Dynamic Typing)** 언어입니다. 작은 프로토타입을 빠르게 만들 때는 편리하지만, 코드가 수만 줄을 넘어가고 여러 개발자가 협업하기 시작하면 다음과 같은 문제가 반복됩니다.

### 동적 타입 언어에서 자주 겪는 문제

다음 JavaScript 코드를 살펴보세요.

```javascript
function calculateTotal(price, quantity, discountRate) {
  return price * quantity * (1 - discountRate);
}

console.log(calculateTotal(10000, 3, 0.1));     // 27000
console.log(calculateTotal("10000", 3, 0.1));   // 27000 (암묵적 형변환)
console.log(calculateTotal(10000, 3));          // NaN (discountRate가 undefined)
console.log(calculateTotal(10000, "세 개", 0)); // NaN
```

JavaScript는 함수를 호출하기 전까지 인자의 타입이나 개수가 올바른지 확인하지 않습니다. 심지어 잘못된 값을 넘겨도 예외를 던지지 않고 `NaN`이나 예상치 못한 문자열을 반환하며 조용히 다음 로직으로 넘어갑니다. 이런 버그는 사용자가 실제로 해당 화면을 클릭하고 결제 버튼을 눌러야 비로소 발견됩니다.

### TypeScript로 같은 코드 작성하기

이제 같은 함수를 TypeScript로 작성해 보겠습니다.

```typescript
function calculateTotal(
  price: number,
  quantity: number,
  discountRate: number = 0
): number {
  return price * quantity * (1 - discountRate);
}

console.log(calculateTotal(10000, 3, 0.1));     // 27000
console.log(calculateTotal(10000, 3));          // 30000
// calculateTotal("10000", 3, 0.1);
// 오류: 'string' 형식의 인수는 'number' 형식의 매개 변수에 할당할 수 없습니다.
// calculateTotal(10000, "세 개", 0);
// 오류: 'string' 형식의 인수는 'number' 형식의 매개 변수에 할당할 수 없습니다.
```

TypeScript는 코드를 실행하기 **전**, 즉 작성하고 컴파일하는 시점에 오류를 즉시 잡아냅니다. 코드를 저장하거나 IDE에서 타이핑하는 순간 빨간 밑줄로 문제를 알려 주기 때문에 런타임 장애를 획기적으로 줄일 수 있습니다.

### 실무에서 TypeScript가 주는 핵심 이점

| 장점 | 설명 |
| --- | --- |
| **조기 오류 발견** | 오타, `null`/`undefined` 접근, 잘못된 인자 전달 등을 실행 전에 탐지합니다. |
| **강력한 IDE 지원** | 자동 완성, 타입 힌트, 정의로 이동, 안전한 리팩토링(이름 변경 등)이 정확하게 동작합니다. |
| **살아 있는 문서화** | 함수 시그니처와 객체 타입 자체가 최신 상태를 유지하는 인터페이스 문서 역할을 합니다. |
| **안전한 대규모 리팩토링** | 데이터 구조가 바뀌면 영향을 받는 모든 파일과 라인을 컴파일러가 빠짐없이 찾아 줍니다. |
| **점진적 도입 가능** | 기존 JavaScript 프로젝트에 한 파일씩 천천히 적용할 수 있습니다. |

---

## 1.2 JavaScript의 상위 집합(Superset)

TypeScript는 JavaScript를 대체하는 완전히 새로운 언어가 아니라, **JavaScript의 문법과 실행 의미를 그대로 포함하는 상위 집합(Superset)**입니다.

```text
+-----------------------------------------------+
|  TypeScript                                   |
|  - 정적 타입 표기 (: string, : number 등)      |
|  - 인터페이스(interface), 타입 별칭(type)      |
|  - 제네릭(Generics), 열거형(enum)             |
|  - 접근 제어자(public, private, protected)     |
|  +-----------------------------------------+  |
|  |  JavaScript (ECMAScript)                |  |
|  |  - 변수, 함수, 클래스, 모듈              |  |
|  |  - Promise, async/await, 구조 분해       |  |
|  |  - 런타임 동작 및 표준 라이브러리        |  |
|  +-----------------------------------------+  |
+-----------------------------------------------+
```

이 관계 덕분에 두 가지 중요한 사실이 성립합니다.

1. **유효한 JavaScript 코드는 기본적으로 유효한 TypeScript 코드입니다.** 다만 TypeScript의 타입 검사는 JavaScript보다 엄격하므로, 기존 `.js` 파일의 이름을 `.ts`로 바꾸면 타입 오류가 보고될 수 있습니다. 문법 자체는 유효하더라도 잠재적 버그를 미리 알려 주는 것입니다.
2. **런타임 동작은 JavaScript와 완전히 동일합니다.** TypeScript는 JavaScript 위에 새로운 런타임 엔진을 올리지 않습니다. 최종적으로는 순수 JavaScript로 변환되어 브라우저나 Node.js에서 실행됩니다.

> **참고**: TypeScript는 최신 ECMAScript 표준(ES2022, ES2023, ES2024 등)을 빠르게 지원합니다. 아직 모든 브라우저에 기본 지원되지 않는 최신 문법도 컴파일 옵션(`target`)을 통해 이전 버전의 JavaScript로 변환할 수 있습니다.

---

## 1.3 TypeScript 컴파일 파이프라인

브라우저와 대부분의 JavaScript 런타임은 `.ts` 파일을 직접 이해하지 못합니다. 따라서 TypeScript 소스 코드는 **타입 검사(Type Checking)**와 **트랜스파일(Transpilation)** 과정을 거쳐 `.js` 파일로 변환됩니다.

![TypeScript 컴파일 파이프라인](images/ch01-ts-compilation.svg)

위 파이프라인의 각 단계를 차례대로 살펴보겠습니다.

1. **파싱(Parsing)**: TypeScript 컴파일러(`tsc`)가 `.ts` 파일을 읽어 토큰으로 분해하고 **추상 구문 트리(AST, Abstract Syntax Tree)**를 생성합니다.
2. **바인딩(Binding)**: AST를 순회하며 변수, 함수, 클래스 같은 식별자의 스코프와 심볼(Symbol) 정보를 연결합니다.
3. **타입 검사(Type Checking)**: 코드의 모든 표현식과 선언에 대해 타입 규칙이 만족되는지 검증합니다. 타입 오류가 발견되면 파일명, 줄 번호, 오류 코드(예: `TS2322`)와 함께 상세한 메시지를 출력합니다.
4. **방출(Emit)**: 타입 표기(`: string`, `interface`, `type` 등)를 모두 **제거(Type Erasure)**하고, 설정된 `target` 버전에 맞는 순수 JavaScript(`.js`), 필요시 선언 파일(`.d.ts`)과 소스맵(`.js.map`)을 생성합니다.

### 타입 소거(Type Erasure) 이해하기

TypeScript에서 가장 중요한 개념 중 하나는 **타입 정보가 런타임에 남아 있지 않는다**는 점입니다. 다음 TypeScript 코드를 보세요.

```typescript
interface User {
  id: number;
  name: string;
}

function greet(user: User): string {
  return `안녕하세요, ${user.name}님!`;
}

const alice: User = { id: 1, name: "김서연" };
console.log(greet(alice));
```

`tsc`로 컴파일하면 다음과 같은 순수 JavaScript가 생성됩니다.

```javascript
function greet(user) {
    return `안녕하세요, ${user.name}님!`;
}
const alice = { id: 1, name: "김서연" };
console.log(greet(alice));
```

보시는 것처럼 `interface User`와 모든 `: User`, `: string` 표기가 완전히 사라졌습니다. 따라서 다음과 같은 점에 유의해야 합니다.

- TypeScript 타입을 추가해도 **런타임 성능 부담이 전혀 없습니다.**
- 반면, **외부에서 들어오는 데이터(API 응답, 사용자 입력, 파일 내용 등)는 런타임에 TypeScript가 자동으로 검증해 주지 않습니다.** 이런 값은 6장과 14장에서 배울 타입 가드(Type Guard)나 Zod 같은 런타임 검증 라이브러리로 직접 확인해야 합니다.

> **참고**: `tsc`는 기본적으로 타입 오류가 있더라도 `.js` 파일을 생성합니다. 타입 오류가 있을 때 빌드를 실패시키려면 `tsconfig.json`에 `"noEmitOnError": true` 옵션을 설정하거나, CI 파이프라인에서 `tsc --noEmit`으로 타입 검사를 별도 실행합니다.

---

## 1.4 정적 타입 vs 동적 타입, 그리고 구조적 타입 시스템

프로그래밍 언어의 타입 시스템을 이해할 때 자주 등장하는 개념을 정리해 보겠습니다.

### 정적 타입과 동적 타입

- **동적 타입(JavaScript, Python, Ruby)**: 변수의 타입이 실행 시점에 값에 의해 결정됩니다. 유연하지만 타입 오류를 실행 전에 찾기 어렵습니다.
- **정적 타입(TypeScript, Java, Go, Rust)**: 컴파일 시점에 타입을 검사합니다. 코드의 신뢰성과 유지보수성이 높습니다.

### 타입 추론(Type Inference)

정적 타입이라고 해서 모든 변수에 일일이 타입을 적어야 하는 것은 아닙니다. TypeScript는 뛰어난 **타입 추론** 능력을 갖추고 있습니다.

```typescript
let message = "반갑습니다"; // string으로 자동 추론
let count = 42;             // number로 자동 추론
const scores = [90, 85, 95]; // number[]로 자동 추론

// message = 123;
// 오류: 'number' 형식은 'string' 형식에 할당할 수 없습니다.
```

초기값을 보고 타입을 명확하게 알 수 있는 경우에는 타입 표기를 생략해도 TypeScript가 동일하게 엄격한 검사를 수행합니다. 덕분에 코드는 JavaScript만큼 간결하게 유지하면서도 정적 타입의 안전성을 누릴 수 있습니다.

### 구조적 타입 시스템(Structural Type System)

Java나 C# 같은 언어는 이름이 같은 타입만 호환되는 **명목적 타입 시스템(Nominal Type System)**을 사용합니다. 반면 TypeScript는 **구조(속성과 메서드의 형태)**가 일치하면 같은 타입으로 인정하는 **구조적 타입 시스템(Structural Type System)**을 사용합니다. 흔히 “덕 타이핑(Duck Typing)”이라고도 부릅니다.

```typescript
interface Point {
  x: number;
  y: number;
}

function printPoint(p: Point): void {
  console.log(`(${p.x}, ${p.y})`);
}

const dot = { x: 10, y: 20 };
printPoint(dot); // 정상! Point라고 명시하지 않았지만 x, y 구조를 만족함

const dot3D = { x: 10, y: 20, z: 30 };
printPoint(dot3D); // 정상! 필요한 x, y 속성을 모두 가지고 있음
```

JavaScript는 원래 객체 리터럴을 자유롭게 주고받는 문화가 강하기 때문에, 구조적 타입 시스템은 JavaScript 생태계와 매우 자연스럽게 어울립니다.

---

## 1.5 TypeScript의 주요 사용 영역

TypeScript는 현재 웹 개발 생태계의 사실상 표준 언어입니다.

- **프론트엔드 개발**: React, Vue, Angular, Svelte, Next.js, Nuxt 등 대부분의 현대 프레임워크가 TypeScript를 기본 지원합니다.
- **백엔드 개발**: Node.js(Express, NestJS, Fastify, Hono), Deno, Bun 등 서버 런타임에서 안정적인 API 서버를 구축할 때 널리 쓰입니다.
- **도구 및 SDK 개발**: 라이브러리 작성자가 타입 정의(`.d.ts`)를 함께 제공하면, 사용자들은 별도 문서를 뒤지지 않아도 정확한 자동 완성을 활용할 수 있습니다.
- **풀스택 타입 공유**: 프론트엔드와 백엔드가 같은 API 요청·응답 타입을 공유하여, 서버 스펙 변경 시 클라이언트에서 즉시 컴파일 오류를 확인할 수 있습니다.

---

## 1.6 TypeScript와 JavaScript의 주요 차이 정리

| 항목 | JavaScript | TypeScript |
| --- | --- | --- |
| **타입 검사 시점** | 런타임 (실행 중) | 컴파일 타임 (작성·빌드 중) |
| **파일 확장자** | `.js`, `.mjs`, `.cjs` | `.ts`, `.mts`, `.cts`, `.tsx` |
| **실행 방식** | 브라우저·Node.js가 직접 실행 | `tsc` 등으로 JS 변환 후 실행 (또는 `tsx` 등 도구 사용) |
| **타입 추론 및 표기** | 없음 | 타입 표기 + 강력한 타입 추론 |
| **IDE 자동 완성** | 제한적 | 타입 기반의 정확한 자동 완성 및 리팩토링 |
| **추가 문법** | ECMAScript 표준 | `interface`, `type`, 제네릭, `enum`, 접근 제어자 등 |
| **학습 곡선** | 낮음 | 중간 (JavaScript 기초가 있으면 빠르게 습득 가능) |

---

## 1.7 흔한 오해와 주의할 점

입문자가 TypeScript를 시작할 때 자주 빠지는 오해 몇 가지를 미리 짚고 넘어가겠습니다.

1. **“TypeScript를 쓰면 런타임 에러가 완전히 사라진다.”**
   아닙니다. 타입 검사는 컴파일 시점에만 동작합니다. 네트워크 단절, 잘못된 JSON 응답, 0으로 나누기, 배열 범위 초과 접근 등은 런타임에도 여전히 발생할 수 있습니다.
2. **“모든 변수에 타입을 다 적어야 한다.”**
   그렇지 않습니다. 타입 추론이 잘 동작하는 곳은 생략하고, 함수 매개변수·반환값·공개 인터페이스처럼 경계가 되는 곳에 타입을 명시하는 것이 가장 좋은 관행입니다.
3. **“TypeScript는 JavaScript보다 느리다.”**
   타입은 컴파일 시점에 모두 사라지므로 실행 속도는 변환된 JavaScript와 같습니다. 다만 프로젝트가 매우 크면 컴파일·타입 검사 시간이 길어질 수 있으며, 현대 빌드 도구(esbuild, SWC, Vite 등)는 트랜스파일과 타입 검사를 분리해 빠르게 처리합니다.
4. **“당장 모든 코드에 `any`를 붙여 넘어가도 된다.”**
   `any`를 남발하면 TypeScript를 쓰는 의미가 사라집니다. 3장에서 배우는 것처럼 어쩔 수 없는 경우라도 `any` 대신 `unknown`과 타입 좁히기를 사용하는 습관을 들이는 것이 좋습니다.

> **참고**: TypeScript는 버전 5.x 시대에 접어들며 성능, 표준 ECMAScript 데코레이터 지원, `const` 타입 매개변수 등 실무 생산성을 높이는 기능이 꾸준히 강화되고 있습니다. 이 책의 모든 예제는 **TypeScript 5.x** 기준으로 작성되었습니다.

---

## 1.8 JavaScript에서 TypeScript로 점진적 전환 맛보기

기존 JavaScript 프로젝트가 있더라도 모든 파일을 한 번에 바꿀 필요는 없습니다. 다음처럼 아주 작은 함수 하나부터 타입을 붙여 나가며 안전성을 높일 수 있습니다.

**변환 전 (`user.js`)**:

```javascript
function getUserGreeting(user) {
  if (!user || !user.name) {
    return "손님님, 안녕하세요.";
  }
  return `${user.name}님(${user.role}), 안녕하세요.`;
}

console.log(getUserGreeting({ name: "이서현", role: "관리자" }));
console.log(getUserGreeting({}));
```

**변환 후 (`user.ts`)**:

```typescript
interface SimpleUser {
  name?: string;
  role?: "관리자" | "일반 회원";
}

function getUserGreeting(user: SimpleUser | null | undefined): string {
  if (!user?.name) {
    return "손님님, 안녕하세요.";
  }
  const roleLabel = user.role ?? "일반 회원";
  return `${user.name}님(${roleLabel}), 안녕하세요.`;
}

console.log(getUserGreeting({ name: "이서현", role: "관리자" }));
console.log(getUserGreeting({ name: "김도윤" }));
console.log(getUserGreeting(null));
```

실행 결과:

```text
이서현님(관리자), 안녕하세요.
김도윤님(일반 회원), 안녕하세요.
손님님, 안녕하세요.
```

전환 과정에서 `role`이 누락된 경우 `"일반 회원"` 기본값을 처리하게 되었고, `null`이나 `undefined`가 들어오는 경우도 시그니처에 명시적으로 드러나게 되었습니다.

---

## 요약

- **TypeScript**는 JavaScript에 정적 타입 시스템을 더한 **상위 집합(Superset)** 언어입니다.
- 실행 전 **컴파일 타임**에 타입 오류를 검출하므로 버그를 일찍 발견하고, IDE 자동 완성과 안전한 리팩토링을 크게 강화합니다.
- TypeScript 코드는 `tsc`를 통해 **파싱 → 바인딩 → 타입 검사 → 방출** 과정을 거쳐 순수 JavaScript로 변환됩니다.
- **타입 소거(Type Erasure)** 원칙에 따라 타입 정보는 런타임에 남아 있지 않으며, 외부 데이터는 런타임에 별도로 검증해야 합니다.
- **타입 추론** 덕분에 모든 곳에 타입을 적지 않아도 되며, **구조적 타입 시스템**을 통해 객체의 형태가 일치하면 호환됩니다.

---

## 연습문제

1. **개념 확인**: TypeScript가 “JavaScript의 상위 집합(Superset)”이라는 말이 의미하는 바를 두 가지 관점(문법, 런타임 동작)에서 설명해 보세요.
2. **오류 예측**: 다음 JavaScript 코드에서 발생할 수 있는 문제를 모두 찾고, TypeScript로 바꿨을 때 어떤 부분이 컴파일 시점에 잡히는지 적어 보세요.
   ```javascript
   function formatPrice(amount, currency) {
     return currency + " " + amount.toFixed(2);
   }

   formatPrice("15000", "KRW");
   formatPrice(15000);
   ```
3. **타입 소거 이해**: 아래 TypeScript 코드를 컴파일했을 때 생성될 JavaScript 코드를 직접 예측해 작성해 보세요. 어떤 요소가 남고 어떤 요소가 사라지나요?
   ```typescript
   type Role = "admin" | "member";

   interface Account {
     username: string;
     role: Role;
   }

   function isAdmin(account: Account): boolean {
     return account.role === "admin";
   }
   ```
4. **구조적 타입 시스템**: `interface Size { width: number; height: number; }`가 있을 때, `{ width: 100, height: 200, depth: 50 }` 객체를 받는 함수 호출이 허용되는 이유를 설명해 보세요.
5. **실무 판단**: TypeScript를 도입했는데도 API 응답 데이터의 필드가 누락되어 런타임 오류가 발생했습니다. 왜 컴파일 시점에 이 오류를 잡지 못했는지, 그리고 어떤 방식으로 해결할 수 있는지 간단히 서술해 보세요.

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 프로그램 ▶](ch02-개발환경설정과첫프로그램.md)
