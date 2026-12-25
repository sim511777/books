# 8장. 문자열, 정규표현식, Map, Set, Symbol

[◀ 이전: 7장. 배열 고차 메서드와 ES2023/2024 메서드](ch07-배열_고차메서드와ES2023_2024메서드.md) | [📖 목차](00-목차.md) | [다음: 9장. 디스트럭처링, 스프레드, 이터러블과 제너레이터 ▶](ch09-디스트럭처링_스프레드_이터러블과제너레이터.md)

JavaScript에서 텍스트 처리와 자료구조 선택은 코드의 정확성과 성능에 직접적인 영향을 미칩니다. 이 장에서는 ES2024+ 기준으로 문자열과 유니코드 처리, 최신 정규표현식 기능(`v` 플래그, 이름 있는 캡처 그룹, 후방탐색, `matchAll`), 그리고 일반 객체를 보완하는 컬렉션(`Map`, `Set`, `WeakMap`, `WeakSet`)과 고유 식별자 `Symbol`을 살펴봅니다.

---

## 8.1 템플릿 리터럴과 태그드 템플릿

템플릿 리터럴(Template Literal)은 백틱(`` ` ``)으로 감싼 문자열로, 표현식 보간(`${...}`)과 멀티라인 문자열을 자연스럽게 지원합니다.

```javascript
const user = { name: "지민", role: "백엔드 개발자" };
const greeting = `안녕하세요, ${user.name}님!
현재 역할: ${user.role.toUpperCase()}`;

console.log(greeting);
// 안녕하세요, 지민님!
// 현재 역할: 백엔드 개발자
```

### 태그드 템플릿 (Tagged Template)

템플릿 리터럴 앞에 함수 이름을 붙이면 해당 함수가 정적 문자열 조각 배열(`strings`)과 보간된 값들(`...values`)을 분리하여 전달받습니다. 이를 **태그드 템플릿**이라 하며, SQL 파라미터 바인딩, XSS 방지용 HTML 이스케이프, 다국어 포맷팅(i18n) 등에 매우 유용합니다.

```javascript
function escapeHtml(strings, ...values) {
  const escape = (str) =>
    String(str)
      .replaceAll("&", "&amp;")
      .replaceAll("<", "&lt;")
      .replaceAll(">", "&gt;")
      .replaceAll('"', "&quot;")
      .replaceAll("'", "&#39;");

  return strings.reduce((result, part, i) => {
    const safeValue = i < values.length ? escape(values[i]) : "";
    return result + part + safeValue;
  }, "");
}

const untrusted = '<script>alert("XSS")</script>';
const html = escapeHtml`<p>입력값: ${untrusted}</p>`;
console.log(html);
// <p>입력값: &lt;script&gt;alert(&quot;XSS&quot;)&lt;/script&gt;</p>
```

태그 함수의 첫 번째 인자인 `strings`에는 `strings.raw` 프로퍼티가 존재하며, 이스케이프 시퀀스(`\n`, `\t`)가 해석되기 전의 원본 문자열을 그대로 담고 있습니다. 내장 함수인 `String.raw`는 이를 그대로 반환합니다.

```javascript
console.log(String.raw`C:\Users\jimin\new_file.txt`);
// C:\Users\jimin\new_file.txt
```

---

## 8.2 유니코드, UTF-16, ES2024 Well-Formed 문자열

JavaScript 문자열은 내부적으로 **UTF-16 코드 유닛(16비트)**의 시퀀스로 저장됩니다. 한글과 영문은 대부분 단일 코드 유닛(BMP 영역)에 담기지만, 이모지나 일부 확장 한자는 **서로게이트 페어(Surrogate Pair)**라는 2개의 코드 유닛으로 표현됩니다.

```javascript
const emoji = "🚀";
console.log(emoji.length);          // 2 (코드 유닛 개수)
console.log(emoji.charCodeAt(0));   // 55357 (0xD83D, 상위 서로게이트)
console.log(emoji.codePointAt(0));  // 128640 (0x1F680, 실제 유니코드 코드 포인트)
console.log(String.fromCodePoint(0x1F680)); // "🚀"
```

문자열을 코드 유닛이 아닌 **실제 문자(코드 포인트) 단위**로 순회하려면 `for...of`나 스프레드 연산자(`[...str]`)를 사용하세요.

```javascript
console.log([..."Hello 🚀"]); // ['H', 'e', 'l', 'l', 'o', ' ', '🚀'] (길이 7)
```

### `isWellFormed()`와 `toWellFormed()` (ES2024)

쌍을 이루지 못한 **고립 서로게이트(lone surrogate)**가 포함된 문자열은 `encodeURI()` 등을 호출할 때 `URIError`를 발생시킬 수 있습니다. ES2024에서는 이를 안전하게 검사하고 교정하는 메서드가 추가되었습니다.

```javascript
const broken = "abc\uD800def"; // 상위 서로게이트만 단독으로 존재
const valid = "abc🚀def";

console.log(broken.isWellFormed()); // false
console.log(valid.isWellFormed());  // true

console.log(broken.toWellFormed()); // "abcdef" (U+FFFD 대체 문자로 치환)
console.log(encodeURIComponent(broken.toWellFormed())); // "abc%EF%BF%BDdef"
```

> **팁**: 외부 입력이나 잘린 UTF-16 버퍼에서 온 문자열을 직렬화·인코딩하기 전에 `str.toWellFormed()`로 정규화하면 예상치 못한 `URIError`를 예방할 수 있습니다.

---

## 8.3 모던 정규표현식 (ES2018~ES2024)

정규표현식은 문자열 검증, 추출, 치환에 강력한 도구입니다. 최신 JavaScript는 가독성과 표현력을 크게 높여 주는 기능을 제공합니다.

### 이름 있는 캡처 그룹과 후방탐색(Lookbehind)

숫자 인덱스(`$1`, `match[1]`) 대신 이름(`(?<name>...)`)을 붙이면 유지보수성이 크게 좋아집니다.

```javascript
const logLine = "2026-05-12 [ERROR] 결제 실패: 금액 ₩15000";
const pattern = /(?<date>\d{4}-\d{2}-\d{2}) \[(?<level>\w+)\].*?(?<=₩)(?<amount>\d+)/;

const match = logLine.match(pattern);
console.log(match.groups);
// { date: '2026-05-12', level: 'ERROR', amount: '15000' }
```

- **긍정 후방탐색** `(?<=₩)`: 앞에 `₩`가 있는 위치만 매칭하되, `₩` 자체는 결과에 포함하지 않습니다.
- **부정 후방탐색** `(?<!-)`: 앞에 `-`가 없는 위치만 매칭합니다.

### `matchAll()`로 모든 매치와 그룹 순회

전역 플래그(`g`)와 함께 `match()`를 쓰면 캡처 그룹 정보가 사라집니다. 대신 `matchAll()`을 사용하면 모든 매치 객체(캡처 그룹 포함)의 이터레이터를 얻을 수 있습니다.

```javascript
const text = "가격: 1000원, 배송비: 3000원, 할인: 500원";
const priceRegex = /(?<label>[가-힣]+):\s*(?<value>\d+)원/g;

for (const m of text.matchAll(priceRegex)) {
  console.log(`${m.groups.label} -> ${Number(m.groups.value)}`);
}
// 가격 -> 1000
// 배송비 -> 3000
// 할인 -> 500
```

> **주의**: `String.prototype.matchAll()`에 전달하는 정규표현식은 반드시 `g` 플래그를 포함해야 합니다. 누락하면 `TypeError`가 발생합니다.

### `v` 플래그: Unicode Sets (ES2024)

ES2024의 `v` 플래그는 기존 `u` 플래그를 확장하여 문자 클래스 내 **집합 연산(차집합 `--`, 교집합 `&&`)**과 **다중 문자 문자열 프로퍼티**를 지원합니다.

```javascript
// 십진수 숫자 중 '0'~'3'을 제외한 숫자 집합 (차집합 --)
const highDigits = /[\d--[0-3]]/v;
console.log(highDigits.test("2")); // false
console.log(highDigits.test("7")); // true

// ASCII 범위이면서 동시에 문자인 집합 (교집합 &&)
const asciiLetter = /[\p{ASCII}&&\p{Letter}]/v;
console.log(asciiLetter.test("A"));  // true
console.log(asciiLetter.test("가")); // false
console.log(asciiLetter.test("1"));  // false

// 다중 코드 포인트 이모지 시퀀스 매칭 (RGI_Emoji)
const emojiSeq = /^\p{RGI_Emoji}$/v;
console.log(emojiSeq.test("👨‍👩‍👧‍👦")); // true
```

> **주의**: `v` 플래그는 `u` 플래그와 동시에 사용할 수 없으며(`new RegExp("", "uv")`는 `SyntaxError`), 문자 클래스 안에서 `-` 같은 메타 문자를 리터럴로 쓸 때는 이스케이프(`\-`)해야 합니다.

---

## 8.4 `Map`과 `Set`

### `Map`: 모든 타입을 키로 갖는 해시 맵

일반 객체(`{}`)는 키가 문자열이나 심볼로 강제 변환되고, 프로토타입 체인과 충돌할 수 있으며, `size`를 바로 얻기 어렵습니다. `Map`은 이 문제를 깔끔하게 해결합니다.

```javascript
const userRoles = new Map();
const alice = { id: 1, name: "Alice" };
const bob = { id: 2, name: "Bob" };

userRoles.set(alice, "admin").set(bob, "editor");

console.log(userRoles.size);       // 2
console.log(userRoles.get(alice)); // "admin"
console.log(userRoles.has(bob));   // true

for (const [user, role] of userRoles) {
  console.log(`${user.name}: ${role}`);
}
// Alice: admin
// Bob: editor
```

`Map`은 키를 **SameValueZero** 알고리즘으로 비교합니다. 따라서 `NaN`을 키로 넣어도 `NaN`으로 정확히 조회되며(`map.get(NaN)`), `+0`과 `-0`은 같은 키로 취급합니다. 또한 **삽입 순서를 보장**합니다.

### `Set`: 중복 없는 값의 집합

`Set`은 고유한 값만 저장하는 컬렉션입니다. 배열의 중복 제거에 자주 사용됩니다.

```javascript
const tags = ["js", "es2024", "js", "node", "es2024"];
const uniqueTags = [...new Set(tags)];
console.log(uniqueTags); // ['js', 'es2024', 'node']

const visited = new Set([101, 102]);
visited.add(103);
visited.delete(101);
console.log(visited.has(102)); // true
console.log(visited.size);     // 2
```

| 구분 | 일반 객체 `{}` | `Map` | `Set` |
|---|---|---|---|
| 키/요소 타입 | 문자열, Symbol | 모든 값 (객체 포함) | 모든 값 (중복 불가) |
| 크기 조회 | `Object.keys(obj).length` | `map.size` (O(1)) | `set.size` (O(1)) |
| 삽입 순서 | 정수 키 우선 정렬 | 삽입 순서 엄격 보장 | 삽입 순서 엄격 보장 |
| 순회 | `Object.entries()` 등 | 직접 이터러블 | 직접 이터러블 |

---

## 8.5 `WeakMap`과 `WeakSet`

`WeakMap`과 `WeakSet`은 키(또는 요소)로 **객체(및 등록되지 않은 Symbol)**만 허용하며, **약한 참조(Weak Reference)**를 유지합니다. 즉, 해당 객체에 대한 다른 강한 참조가 모두 사라지면 가비지 컬렉터(GC)가 메모리를 회수할 수 있습니다.

```javascript
const cache = new WeakMap();

function computeExpensive(obj) {
  if (cache.has(obj)) {
    return cache.get(obj);
  }
  const result = Object.keys(obj).length * 42;
  cache.set(obj, result);
  return result;
}

let data = { a: 1, b: 2 };
console.log(computeExpensive(data)); // 84 (계산)
console.log(computeExpensive(data)); // 84 (캐시 적중)

data = null; // 이제 기존 객체는 GC 대상이 되며 cache 항목도 자동 회수됨
```

`WeakMap`은 GC 타이밍이 비결정적이므로 **`size` 프로퍼티와 순회 메서드(`keys()`, `for...of`)를 제공하지 않습니다.** 객체별 비공개 메타데이터, DOM 요소에 연결된 상태, 메모이제이션 캐시에 적합합니다. `WeakSet` 역시 객체가 이미 처리되었는지(예: 순환 참조 탐지, 중복 이벤트 방지) 추적할 때 유용합니다.

```javascript
const seen = new WeakSet();

function trackNode(node) {
  if (seen.has(node)) return false;
  seen.add(node);
  return true;
}

const el = { tag: "DIV" };
console.log(trackNode(el)); // true
console.log(trackNode(el)); // false
```

---

## 8.6 `Symbol`: 충돌 없는 고유 식별자

`Symbol`은 절대 중복되지 않는 원시 타입입니다. 라이브러리나 프레임워크가 기존 객체에 프로퍼티를 추가할 때 이름 충돌을 방지하거나, JavaScript의 내부 프로토콜(Well-Known Symbols)을 구현할 때 사용합니다.

```javascript
const id1 = Symbol("userId");
const id2 = Symbol("userId");
console.log(id1 === id2);       // false
console.log(id1.description);   // "userId"

const user = {
  name: "민수",
  [id1]: 42,
};

console.log(user[id1]);               // 42
console.log(Object.keys(user));       // ['name'] (열거에서 제외)
console.log(Object.getOwnPropertySymbols(user)); // [Symbol(userId)]
```

### 전역 심볼 레지스트리

여러 모듈이나 렐름(iframe, worker 등)에서 같은 심볼을 공유하려면 `Symbol.for()`와 `Symbol.keyFor()`를 사용합니다.

```javascript
const globalSym1 = Symbol.for("app.logger");
const globalSym2 = Symbol.for("app.logger");

console.log(globalSym1 === globalSym2); // true
console.log(Symbol.keyFor(globalSym1)); // "app.logger"
```

### 주요 Well-Known Symbols

- `Symbol.iterator`: 객체를 `for...of`와 스프레드에서 순회 가능하게 만듭니다(9장에서 자세히 다룹니다).
- `Symbol.toStringTag`: `Object.prototype.toString.call(obj)`의 반환 문자열을 커스터마이즈합니다.
- `Symbol.toPrimitive`: 객체가 원시값으로 변환될 때의 동작을 정의합니다.

---

## 흔한 실수와 주의사항

1. **정규표현식 `g` 플래그의 `lastIndex` 상태 공유**: `const re = /\d+/g;`를 여러 번 `re.test()`에 재사용하면 `lastIndex`가 유지되어 번갈아 `false`가 반환될 수 있습니다. `test()` 전용이라면 `g` 플래그를 빼세요.
2. **문자열 길이로 글자 수 검증**: `"🚀".length`는 `2`입니다. 이모지나 확장 문자를 포함한 입력 길이 제한은 `[...str].length` 또는 `Intl.Segmenter`를 사용하세요.
3. **JSON 직렬화 시 `Map`/`Set`/`Symbol` 손실**: `JSON.stringify(new Map([["a", 1]]))`은 `"{}"`를 반환합니다. 직렬화 전에 `Object.fromEntries(map)`이나 `Array.from(set)`으로 변환해야 합니다.

---

## 요약

- 태그드 템플릿은 정적 문자열과 보간 값을 분리해 XSS 방지, SQL 바인딩, i18n 등을 안전하게 구현할 수 있습니다.
- JavaScript 문자열은 UTF-16 기반이므로 `codePointAt()`, 스프레드(`[...str]`), ES2024의 `isWellFormed()`/`toWellFormed()`로 유니코드를 안전하게 다룹니다.
- 모던 정규표현식은 이름 있는 캡처 그룹, 후방탐색, `matchAll()`, ES2024 `v` 플래그(집합 연산, `RGI_Emoji`)를 지원합니다.
- `Map`/`Set`은 임의 타입 키, 빠른 크기 조회, 삽입 순서 보장을 제공하며, `WeakMap`/`WeakSet`은 메모리 누수 없는 객체 메타데이터·캐시에 적합합니다.
- `Symbol`은 이름 충돌 없는 고유 프로퍼티 키와 언어 내부 프로토콜 확장을 가능하게 합니다.

## 연습문제

1. **SQL-safe 태그드 템플릿 만들기**: ``sql`SELECT * FROM users WHERE name = ${name} AND age >= ${age}` ``를 호출하면 `{ text: "SELECT * FROM users WHERE name = $1 AND age >= $2", params: [name, age] }`를 반환하는 `sql` 태그 함수를 구현하세요.
2. **문자열 정제기 작성**: 고립 서로게이트가 섞인 문자열 배열을 받아 유효한 문자열만 필터링하고, 손상된 문자열은 `toWellFormed()`로 교정한 뒤 실제 코드 포인트 길이를 함께 반환하는 함수를 작성하세요.
3. **정규표현식 파서**: `"2026-01-01 INFO 시작\n2026-01-02 ERROR 타임아웃"` 문자열에서 `matchAll()`과 이름 있는 캡처 그룹을 사용해 `{ date, level, message }` 객체 배열로 파싱하세요.
4. **메모이제이션 캐시**: `WeakMap`을 사용하여 객체의 프로퍼티 값 합계를 캐싱하는 `sumValues(obj)` 함수를 구현하고, 같은 객체를 두 번 전달했을 때 재계산하지 않는지 확인하세요.

[◀ 이전: 7장. 배열 고차 메서드와 ES2023/2024 메서드](ch07-배열_고차메서드와ES2023_2024메서드.md) | [📖 목차](00-목차.md) | [다음: 9장. 디스트럭처링, 스프레드, 이터러블과 제너레이터 ▶](ch09-디스트럭처링_스프레드_이터러블과제너레이터.md)
