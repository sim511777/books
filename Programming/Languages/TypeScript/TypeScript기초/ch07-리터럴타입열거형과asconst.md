# 7장. 리터럴 타입, 열거형과 as const

📖 [◀ 이전: 6장. 유니온, 인터섹션과 타입 좁히기](ch06-유니온인터섹션과타입좁히기.md) | [목차](00-목차.md) | [다음: 8장. 인터페이스와 타입 별칭 ▶](ch08-인터페이스와타입별칭.md)

---

HTTP 메서드가 아무 문자열이나 되어도 될까요? 주문 상태가 `"pendng"`처럼 오타가 난 채로 서버에 저장되면 어떤 일이 벌어질까요? 단순히 `string`이나 `number`처럼 넓은 타입을 쓰면 컴파일러는 허용된 값의 집합을 알 수 없기 때문에 이런 버그를 막아 주지 못합니다.

이번 장에서는 값 자체를 타입으로 고정하는 **리터럴 타입(Literal Type)**, 명명된 상수 집합을 만드는 **열거형(Enum)**, 그리고 리터럴 추론을 극대화하는 **`as const` 단언**을 다룹니다. 또한 현대 TypeScript 실무에서 왜 `enum`보다 `as const` 객체 + 유니온 타입 패턴을 더 선호하는지도 함께 살펴봅니다.

---

## 7.1 리터럴 타입(Literal Type)

리터럴 타입은 `string`, `number`, `boolean` 전체가 아니라 **딱 그 하나의 구체적인 값**만 허용하는 타입입니다.

```ts
let direction: "north" | "south" | "east" | "west";

direction = "north"; // OK
direction = "east";  // OK
// direction = "up"; // 오류 TS2322: Type '"up"' is not assignable to type ...
```

숫자 리터럴과 불리언 리터럴도 똑같이 사용할 수 있습니다.

```ts
type HttpStatusOk = 200 | 201 | 204;
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;

function rollResult(value: DiceRoll): string {
  return value === 6 ? "대성공!" : `${value}이(가) 나왔습니다.`;
}

console.log(rollResult(6)); // 대성공!
console.log(rollResult(3)); // 3이(가) 나왔습니다.
```

### `const`와 `let`의 타입 추론 차이(타입 넓히기)

TypeScript는 변수를 어떻게 선언하느냐에 따라 추론의 폭을 다르게 결정합니다.

```ts
const appName = "TypeScript Guide"; // 타입: "TypeScript Guide" (리터럴 타입)
let currentTab = "home";            // 타입: string (타입 넓히기 발생)
```

`const` 변수는 재할당이 불가능하므로 값 자체가 타입으로 추론되지만, `let` 변수는 나중에 다른 문자열로 바뀔 수 있으므로 더 넓은 `string`으로 추론됩니다. 이 현상을 **타입 넓히기(Type Widening)**라고 합니다.

객체 프로퍼티는 `const`로 선언해도 프로퍼티 자체는 수정할 수 있기 때문에 타입 넓히기가 일어납니다.

```ts
const config = {
  method: "GET", // 타입: string (리터럴 "GET"이 아님!)
  timeout: 3000, // 타입: number
};

function sendRequest(url: string, method: "GET" | "POST"): void {
  console.log(`${method} ${url}`);
}

// sendRequest("/api/users", config.method);
// 오류 TS2345: Argument of type 'string' is not assignable to parameter of type '"GET" | "POST"'.
```

이 문제를 가장 깔끔하게 해결하는 도구가 바로 잠시 뒤 배울 `as const`입니다.

---

## 7.2 템플릿 리터럴 타입 맛보기

문자열 리터럴 타입을 백틱(`` ` ``)으로 조합하면 정해진 패턴을 따르는 문자열 타입을 만들 수 있습니다.

```ts
type Size = "sm" | "md" | "lg";
type Variant = "primary" | "secondary";
type ButtonClass = `btn-${Variant}-${Size}`;

const cls: ButtonClass = "btn-primary-md"; // OK
// const bad: ButtonClass = "btn-danger-xl"; // 오류!
console.log(cls);
```

템플릿 리터럴 타입의 심화 활용은 12장(고급 타입과 타입 연산)에서 더 깊이 다룹니다.

---

## 7.3 열거형(Enum)

TypeScript는 C#, Java 등의 언어에 익숙한 개발자를 위해 `enum` 키워드를 제공합니다. 관련 있는 상수들을 하나의 이름으로 묶어 관리할 수 있습니다.

### 숫자 열거형(Numeric Enum)

값을 지정하지 않으면 `0`부터 1씩 자동으로 증가합니다.

```ts
enum Direction {
  Up,    // 0
  Down,  // 1
  Left,  // 2
  Right, // 3
}

const move: Direction = Direction.Up;
console.log(move);              // 0
console.log(Direction[0]);      // "Up" (역방향 매핑 지원)
```

숫자 열거형은 **역방향 매핑(Reverse Mapping)**을 제공하므로 값으로 이름 문자열을 찾을 수 있습니다. 하지만 이 때문에 컴파일 결과에 런타임 객체 코드가 추가됩니다.

```ts
// 시작 숫자를 직접 지정할 수도 있음
enum HttpCode {
  OK = 200,
  Created = 201,
  BadRequest = 400,
  NotFound = 404,
}

console.log(HttpCode.NotFound); // 404
```

### 문자열 열거형(String Enum)

디버깅과 로그 가독성 측면에서는 문자열 열거형이 숫자 열거형보다 훨씬 낫습니다.

```ts
enum Role {
  Admin = "ADMIN",
  Editor = "EDITOR",
  Viewer = "VIEWER",
}

function canEdit(role: Role): boolean {
  return role === Role.Admin || role === Role.Editor;
}

console.log(canEdit(Role.Editor)); // true
console.log(Role.Admin);           // "ADMIN"
```

문자열 열거형은 역방향 매핑을 생성하지 않습니다.

### `const enum`

`const enum`은 컴파일 시점에 열거형 객체 자체를 제거하고, 사용된 자리에 리터럴 값만 직접 인라인(Inline) 치환합니다.

```ts
const enum LogLevel {
  Info = "INFO",
  Warn = "WARN",
  Error = "ERROR",
}

const level = LogLevel.Warn;
// 컴파일된 JS: const level = "WARN";
console.log(level);
```

> **주의**: `const enum`은 `isolatedModules: true` 옵션(Vite, esbuild, SWC, tsx 등 단일 파일 트랜스파일러의 기본 동작)이나 `.d.ts` 배포 환경에서 제약을 받기 때문에 일반 라이브러리 코드에서는 사용을 피하는 것이 권장됩니다.

---

## 7.4 `enum`의 단점과 현대 TypeScript의 권장 패턴

TypeScript의 `enum`은 컴파일 후 사라지는 순수 타입 문법이 아니라, **JavaScript 런타임 코드를 생성하는 몇 안 되는 문법** 중 하나입니다. 그로 인해 몇 가지 단점이 있습니다.

| 항목 | `enum` | `as const` 객체 + 유니온 타입 |
| --- | --- | --- |
| 런타임 오버헤드 | 추가 IIFE 래퍼 코드 생성 (숫자 enum은 역방향 매핑까지) | 일반 JS 객체 리터럴 그대로 유지 |
| 문자열 값 직접 대입 | 문자열 enum이라도 리터럴 `"ADMIN"` 직접 대입 불가 | `"ADMIN"` 문자열 직접 대입 가능 (구조적 타이핑) |
| 번들러·트랜스파일러 호환성 | `const enum`은 `isolatedModules`와 충돌 가능 | 모든 도구에서 100% 표준 JS로 동작 |
| TypeScript 5.8+ `erasableSyntaxOnly` | 일반 `enum` 사용 불가 | 완전히 호환 |
| 값 순회 (`Object.values`) | 숫자 enum은 숫자+문자열이 섞여 주의 필요 | 깔끔하게 값 목록만 순회 가능 |

실제로 문자열 `enum`을 사용하면 다음과 같은 불편이 생깁니다.

```ts
enum Status {
  Open = "OPEN",
  Closed = "CLOSED",
}

function setStatus(s: Status): void {
  console.log(s);
}

setStatus(Status.Open); // OK
// setStatus("OPEN");   // 오류! 같은 문자열인데도 허용되지 않음
```

---

## 7.5 `as const` 단언과 실무 표준 패턴

`as const`(const assertion)는 값에 붙여 **"이 값과 내부의 모든 프로퍼티·배열 요소를 가능한 가장 좁은 리터럴 타입과 읽기 전용(`readonly`)으로 추론하라"**고 지시하는 문법입니다.

```ts
const config = {
  method: "GET",
  timeout: 3000,
  retries: [100, 300, 1000],
} as const;

// config의 추론된 타입:
// {
//   readonly method: "GET";
//   readonly timeout: 3000;
//   readonly retries: readonly [100, 300, 1000];
// }

function sendRequest(url: string, method: "GET" | "POST"): void {
  console.log(`${method} ${url}`);
}

sendRequest("/api/users", config.method); // 이제 OK!
// config.timeout = 5000; // 오류! readonly 프로퍼티
```

`as const`의 특징은 **깊은(Deep) `readonly`**가 적용된다는 점입니다. 배열은 일반 배열이 아니라 `readonly` 튜플로 추론됩니다.

### `as const` 객체 + 유니온 타입 추출 패턴

현대 TypeScript 코드베이스에서 `enum`을 대체하는 사실상의 표준 패턴입니다.

```ts
export const ORDER_STATUS = {
  Pending: "PENDING",
  Paid: "PAID",
  Shipped: "SHIPPED",
  Delivered: "DELIVERED",
} as const;

// 객체의 값 타입들만 유니온으로 추출
export type OrderStatus = (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS];
// 추론 결과: "PENDING" | "PAID" | "SHIPPED" | "DELIVERED"

function printOrderStatus(status: OrderStatus): void {
  console.log(`현재 주문 상태: ${status}`);
}

printOrderStatus(ORDER_STATUS.Paid); // OK
printOrderStatus("SHIPPED");         // OK (문자열 리터럴도 허용!)
// printOrderStatus("CANCELLED");    // 오류!

// 런타임 순회도 깔끔함
console.log(Object.values(ORDER_STATUS));
// ["PENDING", "PAID", "SHIPPED", "DELIVERED"]
```

배열과 `as const`를 결합해 리터럴 유니온 타입을 한 줄로 뽑아내는 패턴도 자주 쓰입니다.

```ts
const SUPPORTED_LOCALES = ["ko", "en", "ja"] as const;
type Locale = (typeof SUPPORTED_LOCALES)[number];
// 추론 결과: "ko" | "en" | "ja"

function isSupportedLocale(value: string): value is Locale {
  return (SUPPORTED_LOCALES as readonly string[]).includes(value);
}

console.log(isSupportedLocale("ko")); // true
console.log(isSupportedLocale("fr")); // false
```

런타임 값 목록(`SUPPORTED_LOCALES`)과 컴파일 타임 타입(`Locale`)의 **단일 진실 공급원(Single Source of Truth)**을 유지할 수 있어 중복 정의를 없애 줍니다.

---

## 7.6 `satisfies` 연산자로 검증과 리터럴 추론 동시에 잡기

TypeScript 4.9에서 도입된 `satisfies` 연산자는 **타입 검사는 수행하면서도 원래 값의 좁은 리터럴 추론은 그대로 유지**해 줍니다.

```ts
type RGB = [red: number, green: number, blue: number];
type ColorValue = string | RGB;

// 타입 표기(:)를 쓰면 palette.red가 string | RGB로 넓어짐
const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
  blue: [0, 0, 255],
} satisfies Record<string, ColorValue>;

// palette.red는 튜플 [number, number, number]로 유지되어 배열 메서드 사용 가능!
const redHex = palette.red.map((v) => v.toString(16).padStart(2, "0")).join("");
// palette.green은 string으로 유지되어 문자열 메서드 사용 가능!
const greenUpper = palette.green.toUpperCase();

console.log(redHex);     // ff0000
console.log(greenUpper); // #00FF00
```

`as const satisfies ...`처럼 두 문법을 함께 쓰면 값의 불변성, 리터럴 추론, 구조 검증이라는 세 가지 이점을 한꺼번에 얻을 수 있습니다.

---

## 요약

- **리터럴 타입**은 특정 문자열·숫자·불리언 값 하나만 허용하여 허용 값 집합을 타입 수준에서 엄격히 제한합니다.
- `const` 원시 변수는 리터럴 타입으로 추론되지만, `let` 변수와 일반 객체 프로퍼티는 타입 넓히기(Type Widening)가 일어납니다.
- **열거형(`enum`)**은 숫자·문자열·`const enum` 형태로 사용할 수 있지만, 런타임 코드를 생성하고 구조적 타이핑 및 최신 트랜스파일러 옵션과 마찰이 있을 수 있습니다.
- **`as const`**는 객체와 배열에 깊은 `readonly`와 리터럴 타입 추론을 적용하며, `as const` 객체 + `(typeof OBJ)[keyof typeof OBJ]` 패턴은 `enum`을 대체하는 현대 TypeScript의 표준 관용구입니다.
- **`satisfies`** 연산자를 사용하면 값의 타입 계약을 검증하면서도 구체적인 리터럴 추론을 잃지 않습니다.

## 연습문제

1. HTTP 메서드 `"GET" | "POST" | "PUT" | "DELETE"`를 리터럴 유니온 타입 `HttpMethod`로 정의하고, 메서드에 따라 안전한지(읽기 전용인지) 여부를 반환하는 `isSafeMethod(method: HttpMethod): boolean` 함수를 작성하세요.
2. `const settings = { theme: "dark", fontSize: 14 }`를 수정하지 않고 `setTheme(theme: "light" | "dark")`에 `settings.theme`을 전달하면 왜 오류가 발생하는지 설명하고, `as const`로 해결하세요.
3. 요일을 표현하는 `WEEKDAY` 객체를 `as const`로 정의하고, `(typeof WEEKDAY)[keyof typeof WEEKDAY]`로 `Weekday` 타입을 추출하세요. 그다음 주말인지 판별하는 `isWeekend` 함수를 작성하세요.
4. `["pending", "running", "done", "failed"]` 배열을 `as const`로 선언하고 `TaskState` 타입을 `[number]` 인덱스 접근으로 추출해 보세요.
5. `Record<string, string | number>` 구조를 만족하면서 각 프로퍼티의 실제 타입(`string` 또는 `number`)이 그대로 유지되도록 `satisfies`를 사용해 `envConfig` 객체를 작성하세요.

---

📖 [◀ 이전: 6장. 유니온, 인터섹션과 타입 좁히기](ch06-유니온인터섹션과타입좁히기.md) | [목차](00-목차.md) | [다음: 8장. 인터페이스와 타입 별칭 ▶](ch08-인터페이스와타입별칭.md)
