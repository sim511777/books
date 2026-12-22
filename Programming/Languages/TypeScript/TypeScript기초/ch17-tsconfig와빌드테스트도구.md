# 17장. tsconfig.json과 빌드·테스트 도구

📖 [◀ 이전: 16장. 선언 파일(.d.ts)과 외부 라이브러리 타입](ch16-선언파일과외부라이브러리타입.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 타입 안전한 할 일 CLI 앱 ▶](ch18-실전프로젝트할일CLI앱.md)

---

TypeScript를 프로젝트 규모로 다루기 시작하면 문법보다 먼저 부딪히는 벽이 바로 **설정과 도구 생태계**입니다. "왜 `module`과 `moduleResolution`이 이렇게 복잡할까?", "Vite나 `tsx`를 쓰면 타입 검사는 언제 실행되는 걸까?", "ESLint와 Vitest는 TypeScript와 어떻게 연결할까?" 같은 질문은 실무에서 매일 마주치는 주제입니다.

이 장에서는 `tsconfig.json`의 핵심 구조를 명쾌하게 정리하고, Node.js 백엔드·프론트엔드·라이브러리 등 환경별 권장 설정을 비교합니다. 이어서 현대 빌드·실행 도구(`tsc`, `tsx`, `esbuild`, `Vite`), 린터·포매터(ESLint, Prettier), 그리고 테스트 프레임워크(Vitest)를 조합해 안정적인 개발 워크플로를 구축하는 방법을 살펴봅니다.

---

## 17.1 `tsconfig.json`의 최상위 구조

`tsconfig.json`은 TypeScript 프로젝트의 루트 디렉터리를 정의하고, 컴파일 대상 파일과 검사·출력 규칙을 선언하는 설정 파일입니다. `npx tsc --init` 명령으로 기본 템플릿을 생성할 수 있습니다.

최상위 필드는 크게 다섯 가지로 구성됩니다.

```json
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"],
  "references": [{ "path": "./packages/shared" }]
}
```

- `compilerOptions`: 타입 검사, 모듈 해석, 출력 형식을 결정하는 핵심 옵션 모음입니다.
- `include`: 컴파일에 포함할 파일 글롭(glob) 패턴입니다. 생략하면 디렉터리 내 모든 TS 파일을 포함합니다.
- `exclude`: `include`에 매칭되더라도 제외할 파일 패턴입니다. 단, 다른 파일에서 `import`하는 파일은 `exclude`에 있더라도 여전히 포함됩니다.
- `files`: 글롭 없이 정확한 파일 경로만 나열하고 싶을 때 사용합니다.
- `extends`: 공통 설정 파일(또는 `@tsconfig/node22` 같은 npm 패키지)을 상속해 중복을 줄입니다.
- `references`: 모노레포나 다중 패키지 프로젝트에서 빌드 의존성을 선언합니다.

> **참고**: `tsconfig.json`은 일반 JSON과 달리 주석(`//`, `/* */`)과 마지막 쉼표(trailing comma)를 허용하는 JSONC 형식입니다.

---

## 17.2 핵심 컴파일러 옵션 심층 이해

### 1. `target`과 `lib`

- `target`: 생성할 JavaScript의 문법 버전(예: `ES2022`, `ES2023`, `ESNext`)을 지정합니다. 오래된 문법을 쓰면 컴파일러가 하위 호환 코드로 다운레벨(downlevel) 변환합니다.
- `lib`: 컴파일러가 존재한다고 가정할 **내장 API 타입 정의**를 지정합니다. 브라우저 프로젝트라면 `["ES2022", "DOM", "DOM.Iterable"]`, Node.js 서버라면 `["ES2022"]`처럼 실행 환경에 맞게 설정합니다. `lib`를 생략하면 `target`에 맞는 기본값이 자동 선택됩니다.

### 2. `module`과 `moduleResolution`

실무에서 가장 많이 헷갈리는 두 옵션입니다. 둘은 반드시 짝을 맞춰 설정해야 합니다.

- `module`: 출력되는 JavaScript의 모듈 시스템(`CommonJS`, `NodeNext`, `ESNext` 등)을 정합니다.
- `moduleResolution`: `import` 경로를 컴파일러가 어떤 규칙으로 탐색할지 결정합니다.

| 실행 환경 | 권장 `module` | 권장 `moduleResolution` | 비고 |
| :--- | :--- | :--- | :--- |
| 최신 Node.js (ESM/CJS 혼용) | `"NodeNext"` | `"NodeNext"` | `package.json`의 `"type"`과 파일 확장자(`.js`, `.mjs`, `.cjs`)를 엄격히 따름 |
| 번들러 (Vite, webpack, esbuild) | `"ESNext"` | `"Bundler"` | 확장자 생략 가능, `package.json`의 `exports` 지원 |
| 구형 CommonJS Node.js | `"CommonJS"` | `"Node10"` | 신규 프로젝트에서는 가급적 `"NodeNext"` 권장 |

> **참고**: TypeScript 5.0에서 도입된 `"Bundler"` 모드는 Vite·webpack 같은 현대 번들러의 모듈 해석 규칙을 정확히 반영합니다. 프론트엔드 앱에서는 거의 항상 `"module": "ESNext"`, `"moduleResolution": "Bundler"`, `"noEmit": true` 조합을 사용합니다.

### 3. `strict` 패밀리와 추가 안전 옵션

`"strict": true`는 아래의 엄격한 검사 옵션들을 한꺼번에 활성화합니다.

- `noImplicitAny`: 타입을 추론할 수 없는 암시적 `any`를 금지합니다.
- `strictNullChecks`: `null`과 `undefined`를 모든 타입에서 분리해 검사합니다.
- `strictFunctionTypes`: 함수 매개변수 타입을 안전하게(반공변적으로) 검사합니다.
- `strictBindCallApply`: `bind`, `call`, `apply` 호출 시 인자 타입을 검사합니다.
- `strictPropertyInitialization`: 클래스 필드가 생성자에서 반드시 초기화되도록 강제합니다.
- `noImplicitThis`: 타입이 불분명한 `this` 사용을 금지합니다.
- `useUnknownInCatchVariables`: `catch (err)`의 `err` 타입을 `any` 대신 `unknown`으로 추론합니다.

여기에 실무에서는 다음 추가 옵션을 켜 두면 버그를 한 단계 더 줄일 수 있습니다.

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true
  }
}
```

- `noUncheckedIndexedAccess`: 배열 인덱스(`arr[0]`)나 객체 동적 키(`dict[key]`) 접근 결과에 자동으로 `| undefined`를 붙여 런타임 `TypeError`를 예방합니다.
- `noImplicitOverride`: 부모 클래스 메서드를 재정의할 때 `override` 키워드를 명시하도록 강제합니다.
- `verbatimModuleSyntax`: 타입 전용 import는 반드시 `import type { User } from "./user.js"`로 쓰도록 강제해, `esbuild`·`swc`처럼 단일 파일 단위로 변환하는 도구와의 호환성을 완벽히 보장합니다.

---

## 17.3 환경별 실전 `tsconfig.json` 템플릿

### 1. Node.js 서버 / CLI (직접 `tsc`로 빌드)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "resolveJsonModule": true,
    "sourceMap": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

### 2. 프론트엔드 앱 (Vite 등 번들러 사용)

번들러가 실제 JS 변환을 담당하므로 `tsc`는 **타입 검사 전용(`"noEmit": true`)**으로 설정합니다.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "noEmit": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true,
    "jsx": "react-jsx"
  },
  "include": ["src"]
}
```

### 3. npm 라이브러리 배포용

외부 소비자에게 타입 정의를 제공해야 하므로 `declaration`과 `declarationMap`을 활성화합니다.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "strict": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true
  },
  "include": ["src"],
  "exclude": ["src/**/*.test.ts"]
}
```

---

## 17.4 증분 빌드와 프로젝트 레퍼런스

프로젝트가 커지면 매번 전체 파일을 다시 검사하고 컴파일하는 시간이 부담스러워집니다.

- **증분 빌드(`incremental: true`)**: 이전 빌드 정보를 `.tsbuildinfo` 파일에 저장해 두고, 변경된 파일과 그에 영향을 받는 파일만 다시 검사합니다.
- **프로젝트 레퍼런스(`references`)**: 모노레포에서 `packages/shared`, `packages/api`, `packages/web`처럼 여러 패키지를 나눌 때, 각 패키지의 `tsconfig.json`에 `"composite": true`를 설정하고 의존하는 패키지를 `references`에 연결합니다. 이후 `tsc -b` 명령으로 의존성 순서에 맞게 증분 빌드를 수행합니다.

```json
// packages/api/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "composite": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "references": [{ "path": "../shared" }],
  "include": ["src"]
}
```

---

## 17.5 현대 빌드·실행 도구 비교: 타입 검사와 트랜스파일의 분리

초기 TypeScript 프로젝트는 `tsc` 하나로 타입 검사와 JS 변환을 모두 처리했습니다. 하지만 `esbuild`, `swc`, `tsx`, `Vite` 같은 현대 도구들은 **타입 검사를 하지 않고 타입 구문만 빠르게 제거(strip)**하여 JavaScript로 변환합니다.

| 도구 | 타입 검사 | JS 변환 속도 | 주 용도 |
| :--- | :--- | :--- | :--- |
| `tsc` | 수행 | 보통 | 정밀한 타입 검사(`--noEmit`), `.d.ts` 생성, Node.js 표준 빌드 |
| `tsx` | 안 함 | 매우 빠름 | 개발 중 TypeScript 스크립트 즉시 실행(`npx tsx src/index.ts`) |
| `esbuild` / `tsup` | 안 함 (옵션으로 dts 생성) | 매우 빠름 | 초고속 번들링, CLI/라이브러리 패키징 |
| `Vite` | 안 함 | 매우 빠름 | 프론트엔드 개발 서버 및 프로덕션 번들링 |

따라서 실무 `package.json`의 스크립트는 보통 다음과 같이 **타입 검사와 빌드를 분리**해 둡니다.

```json
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "typecheck": "tsc --noEmit",
    "build": "tsc",
    "test": "vitest run",
    "check": "npm run typecheck && npm run lint && npm run test"
  }
}
```

> **주의**: `tsx`나 `Vite` 개발 서버는 타입 오류가 있어도 코드를 실행합니다. CI/CD 파이프라인이나 PR 검증 단계에는 반드시 `tsc --noEmit`을 포함해 타입 오류가 프로덕션에 유입되지 않도록 막아야 합니다.

---

## 17.6 린팅과 포매팅: ESLint와 Prettier

TypeScript 컴파일러가 타입 안전성을 책임진다면, 린터(ESLint)는 잠재적 버그 패턴·코드 스타일·미사용 변수 등을 잡고, 포매터(Prettier)는 들여쓰기·따옴표·줄바꿈을 일관되게 정렬합니다.

### ESLint Flat Config (`eslint.config.mjs`)

ESLint 9+와 `typescript-eslint`를 함께 사용하는 최소 구성입니다.

```bash
npm install -D eslint @eslint/js typescript-eslint prettier
```

```js
// eslint.config.mjs
import js from "@eslint/js";
import tseslint from "typescript-eslint";

export default tseslint.config(
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    ignores: ["dist/**", "node_modules/**"],
  },
  {
    rules: {
      "@typescript-eslint/no-unused-vars": [
        "error",
        { argsIgnorePattern: "^_" },
      ],
      "@typescript-eslint/consistent-type-imports": "error",
    },
  },
);
```

- `consistent-type-imports`: 타입만 가져올 때 `import type`을 쓰도록 자동 안내합니다.
- `no-unused-vars`의 `argsIgnorePattern: "^_"`: 의도적으로 사용하지 않는 매개변수는 `_`로 시작하게 하여 경고를 피합니다.

> **참고**: 더 빠른 단일 도구를 원한다면 Rust 기반으로 린팅과 포매팅을 동시에 처리하는 **Biome**을 대안으로 도입할 수도 있습니다.

---

## 17.7 Vitest로 TypeScript 테스트 작성하기

**Vitest**는 별도의 복잡한 변환 설정 없이 TypeScript, ESM, 경로 별칭을 기본 지원하는 현대적인 테스트 프레임워크입니다.

```bash
npm install -D vitest
```

### 단위 테스트 작성 예제

```ts
// src/price.ts
export function calculateDiscount(price: number, rate: number): number {
  if (price < 0) throw new Error("가격은 0 이상이어야 합니다.");
  if (rate < 0 || rate > 1) throw new Error("할인율은 0과 1 사이여야 합니다.");
  return Math.round(price * (1 - rate));
}
```

```ts
// src/price.test.ts
import { describe, expect, expectTypeOf, it } from "vitest";
import { calculateDiscount } from "./price.js";

describe("calculateDiscount", () => {
  it("정가와 할인율로 최종 가격을 계산한다", () => {
    expect(calculateDiscount(10000, 0.2)).toBe(8000);
    expect(calculateDiscount(15000, 0)).toBe(15000);
  });

  it("유효하지 않은 입력은 예외를 던진다", () => {
    expect(() => calculateDiscount(-100, 0.1)).toThrow("가격은 0 이상이어야 합니다.");
    expect(() => calculateDiscount(1000, 1.5)).toThrow("할인율은 0과 1 사이여야 합니다.");
  });

  it("반환 타입은 number이다", () => {
    expectTypeOf(calculateDiscount).returns.toBeNumber();
  });
});
```

`npx vitest run`으로 실행하면 다음과 같이 결과를 출력합니다.

```text
 ✓ src/price.test.ts (3 tests) 3ms

 Test Files  1 passed (1)
      Tests  3 passed (3)
```

Vitest의 `expectTypeOf`를 사용하면 런타임 값뿐만 아니라 함수 시그니처나 제네릭 추론 결과 같은 **타입 수준의 계약**도 테스트로 검증할 수 있습니다.

---

## 요약

- `tsconfig.json`은 `compilerOptions`, `include`, `exclude`, `extends`, `references`로 프로젝트의 타입 검사 및 빌드 규칙을 정의합니다.
- 최신 Node.js 환경은 `module`/`moduleResolution: "NodeNext"`, 번들러 환경은 `"ESNext"` + `"Bundler"` + `"noEmit": true` 조합을 권장합니다.
- `strict: true`에 더해 `noUncheckedIndexedAccess`, `noImplicitOverride`, `verbatimModuleSyntax`를 켜면 실무 버그를 크게 줄일 수 있습니다.
- `tsx`, `esbuild`, `Vite`는 초고속 실행·번들링을 제공하지만 타입 검사는 하지 않으므로, `tsc --noEmit`을 스크립트와 CI에 반드시 포함해야 합니다.
- ESLint(`typescript-eslint`)와 Prettier로 코드 품질·스타일을 통일하고, Vitest로 런타임 테스트와 `expectTypeOf` 타입 테스트를 함께 작성할 수 있습니다.

---

## 연습문제

1. **옵션 비교**: `moduleResolution`에서 `"NodeNext"`와 `"Bundler"`의 가장 큰 차이점 두 가지를 설명하고, 각각 어떤 종류의 프로젝트에 적합한지 적어 보세요.
2. **안전 옵션 실험**: `noUncheckedIndexedAccess: true`를 켰을 때 `const names = ["민수", "지연"]; const first = names[0];`에서 `first`의 타입이 어떻게 변하는지 확인하고, 안전하게 `first.toUpperCase()`를 호출하는 코드를 작성하세요.
3. **스크립트 구성**: `tsx`로 개발 서버를 돌리면서도 타입 오류를 놓치지 않기 위해 `package.json`의 `scripts` 섹션을 어떻게 구성해야 하는지 작성하세요.
4. **ESLint 규칙**: `import { User } from "./user.js"`처럼 타입만 가져올 때 `import type { User } from "./user.js"`로 쓰도록 강제하는 `typescript-eslint` 규칙과 `tsconfig.json` 옵션을 각각 하나씩 찾아 적어 보세요.
5. **Vitest 테스트**: 두 수의 평균을 반환하는 `average(nums: number[]): number | null`(빈 배열이면 `null`) 함수를 작성하고, Vitest로 정상 동작, 빈 배열 처리, `expectTypeOf` 반환 타입 검증 테스트를 작성하세요.

---

📖 [◀ 이전: 16장. 선언 파일(.d.ts)과 외부 라이브러리 타입](ch16-선언파일과외부라이브러리타입.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: 타입 안전한 할 일 CLI 앱 ▶](ch18-실전프로젝트할일CLI앱.md)
