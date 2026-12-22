# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: 타입 안전한 할 일 CLI 앱](ch18-실전프로젝트할일CLI앱.md) | [목차](00-목차.md)

---

이 부록은 실무에서 TypeScript 코드를 작성하거나 설정을 다룰 때 빠르게 찾아볼 수 있는 **핵심 레퍼런스 모음**입니다. 자주 쓰는 `tsconfig.json` 컴파일러 옵션 요약, 내장 유틸리티 타입 치트시트, 기존 JavaScript 프로젝트를 TypeScript로 점진 전환하는 체크리스트, 그리고 학습을 이어 갈 수 있는 공식 참고 자료를 한곳에 정리했습니다.

---

## 부록 A. 주요 `tsconfig.json` 컴파일러 옵션 요약

실무 프로젝트에서 가장 자주 설정하는 `compilerOptions` 항목들입니다.

### 타입 검사(Type Checking)

| 옵션 | 기본값 | 설명 및 권장 용도 |
| :--- | :--- | :--- |
| `strict` | `false` | `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `useUnknownInCatchVariables` 등을 한꺼번에 활성화합니다. 신규 프로젝트는 항상 `true` 권장 |
| `noUncheckedIndexedAccess` | `false` | 배열/인덱스 시그니처 접근 결과에 `undefined`를 추가해 런타임 오류를 예방 |
| `exactOptionalPropertyTypes` | `false` | 선택적 속성(`prop?: string`)에 명시적으로 `undefined`를 대입하는 것을 금지 |
| `noImplicitOverride` | `false` | 부모 클래스 메서드 재정의 시 `override` 키워드 명시 강제 |
| `noFallthroughCasesInSwitch` | `false` | `switch` 문의 `case`에서 `break`/`return` 누락 방지 |
| `noUnusedLocals` / `noUnusedParameters` | `false` | 사용하지 않는 지역 변수/매개변수 경고 (ESLint와 중복 시 한쪽만 사용) |
| `skipLibCheck` | `false` | `node_modules` 내 `.d.ts` 파일의 타입 검사를 건너뛰어 빌드 속도 향상 |

### 모듈과 해석(Modules)

| 옵션 | 설명 및 권장 용도 |
| :--- | :--- |
| `module` | 출력 모듈 형식 (`NodeNext`, `ESNext`, `CommonJS` 등) |
| `moduleResolution` | `import` 경로 탐색 규칙 (`NodeNext`, `Bundler`, `Node10`) |
| `resolveJsonModule` | `.json` 파일의 직접 `import`와 타입 추론 허용 |
| `verbatimModuleSyntax` | 타입 전용 `import`/`export`에 `type` 키워드를 명시하도록 강제 (단일 파일 트랜스파일러 호환) |
| `isolatedModules` | 각 파일이 다른 파일 정보 없이 독립적으로 트랜스파일 가능한지 검증 (`esbuild`/`swc`/`Vite` 사용 시 권장) |
| `paths` / `baseUrl` | `@/*` 같은 경로 별칭 설정 (번들러/테스트 도구에도 동일 별칭 설정 필요) |
| `types` / `typeRoots` | 전역으로 포함할 `@types/*` 패키지 및 선언 디렉터리 지정 |

### 출력과 환경(Emit & Language)

| 옵션 | 설명 및 권장 용도 |
| :--- | :--- |
| `target` | 생성할 JS 문법 버전 (`ES2022`, `ES2023`, `ESNext`) |
| `lib` | 사용 가능한 내장 API 타입 정의 (`["ES2022"]`, `["ES2022", "DOM", "DOM.Iterable"]`) |
| `jsx` | JSX 변환 방식 (`react-jsx`, `preserve` 등) |
| `noEmit` | JS/d.ts 파일을 출력하지 않고 타입 검사만 수행 (`Vite`, `tsup` 등 사용 시) |
| `rootDir` / `outDir` | 입력 소스 루트와 컴파일 결과 출력 디렉터리 지정 |
| `declaration` | `.d.ts` 선언 파일 함께 생성 (라이브러리 배포 시 필수) |
| `declarationMap` | `.d.ts.map` 소스맵 생성 (IDE에서 원본 `.ts`로 이동 지원) |
| `emitDeclarationOnly` | JS 없이 `.d.ts`만 생성 |
| `sourceMap` | 디버깅용 `.js.map` 생성 |
| `incremental` | `.tsbuildinfo`를 활용한 증분 빌드로 재컴파일 속도 개선 |
| `composite` | 프로젝트 레퍼런스(`references`) 대상 패키지에서 활성화 |

---

## 부록 B. 유틸리티 타입 치트시트

TypeScript 5.x 내장 유틸리티 타입의 목적과 동작을 한눈에 볼 수 있도록 정리했습니다.

### 객체 변환 유틸리티

| 유틸리티 타입 | 설명 | 예시 결과 |
| :--- | :--- | :--- |
| `Partial<T>` | 모든 속성을 선택적(`?`)으로 변환 | `Partial<{ a: number; b: string }>` → `{ a?: number; b?: string }` |
| `Required<T>` | 모든 속성을 필수로 변환 | `Required<{ a?: number }>` → `{ a: number }` |
| `Readonly<T>` | 모든 속성을 읽기 전용(`readonly`)으로 변환 | `Readonly<{ a: number }>` → `{ readonly a: number }` |
| `Pick<T, K>` | 지정한 키 `K`만 선택해 새 타입 생성 | `Pick<User, "id" \| "name">` |
| `Omit<T, K>` | 지정한 키 `K`를 제외하고 새 타입 생성 | `Omit<User, "password">` |
| `Record<K, V>` | 키 `K`, 값 `V`를 갖는 객체 타입 생성 | `Record<"ko" \| "en", string>` |

### 유니온 필터링 유틸리티

| 유틸리티 타입 | 설명 | 예시 결과 |
| :--- | :--- | :--- |
| `Exclude<U, E>` | 유니온 `U`에서 `E`에 할당 가능한 멤버 제거 | `Exclude<"a" \| "b" \| "c", "a">` → `"b" \| "c"` |
| `Extract<U, E>` | 유니온 `U`에서 `E`에 할당 가능한 멤버만 추출 | `Extract<string \| number \| boolean, string \| boolean>` → `string \| boolean` |
| `NonNullable<T>` | `null`과 `undefined`를 제거 | `NonNullable<string \| null \| undefined>` → `string` |

### 함수·클래스·비동기 유틸리티

| 유틸리티 타입 | 설명 | 예시 결과 |
| :--- | :--- | :--- |
| `Parameters<F>` | 함수 타입 `F`의 매개변수 목록을 튜플로 추출 | `Parameters<(a: string, b: number) => void>` → `[a: string, b: number]` |
| `ReturnType<F>` | 함수 타입 `F`의 반환 타입을 추출 | `ReturnType<() => boolean>` → `boolean` |
| `ConstructorParameters<C>` | 생성자 타입 `C`의 매개변수 튜플 추출 | `ConstructorParameters<typeof Date>` |
| `InstanceType<C>` | 생성자 타입 `C`의 인스턴스 타입 추출 | `InstanceType<typeof MyClass>` |
| `Awaited<T>` | `Promise`가 중첩되더라도 최종 resolve 타입 추출 | `Awaited<Promise<Promise<number>>>` → `number` |

### 문자열 변환 유틸리티

| 유틸리티 타입 | 예시 결과 |
| :--- | :--- |
| `Uppercase<S>` | `Uppercase<"hello">` → `"HELLO"` |
| `Lowercase<S>` | `Lowercase<"HELLO">` → `"hello"` |
| `Capitalize<S>` | `Capitalize<"user">` → `"User"` |
| `Uncapitalize<S>` | `Uncapitalize<"User">` → `"user"` |

### TypeScript 5.x 실무 보조 키워드·유틸리티

| 항목 | 설명 |
| :--- | :--- |
| `NoInfer<T>` (TS 5.4+) | 제네릭 함수에서 특정 매개변수 위치가 타입 추론에 영향을 주지 않도록 차단 |
| `ThisParameterType<F>` | 함수 타입 `F`의 `this` 매개변수 타입 추출 |
| `OmitThisParameter<F>` | 함수 타입 `F`에서 `this` 매개변수를 제거한 새 함수 타입 반환 |
| `satisfies` (TS 4.9+) | 리터럴 추론(좁은 타입)을 유지하면서 특정 타입 계약 충족 여부만 검사 |

### 타입 지정 방식 빠른 비교: `: Type` vs `satisfies` vs `as`

| 문법 | 리터럴 추론 유지 | 타입 안전성 | 권장 상황 |
| :--- | :--- | :--- | :--- |
| `const x: Config = { ... }` | 아니요 (`Config`로 넓어짐) | 높음 | 변수 자체를 `Config` 계약으로 고정할 때 |
| `const x = { ... } satisfies Config` | 예 (구체적 리터럴 유지) | 높음 | 계약 검증과 정밀한 자동 완성을 모두 원할 때 |
| `const x = { ... } as Config` | 아니요 (단언으로 덮어씀) | 낮음 (주의) | 컴파일러보다 개발자가 타입을 확실히 알 때만 |

### 한눈에 보는 실전 조합 예시

```ts
interface User {
  readonly id: number;
  name: string;
  email: string;
  password: string;
  role: "admin" | "member";
}

// 외부 API 응답용 (민감 정보 제거)
type PublicUser = Omit<User, "password">;

// 사용자 정보 수정 DTO (id와 password 제외, 나머지 선택적)
type UpdateUserInput = Partial<Omit<User, "id" | "password">>;

// 권한별 설명 매핑
const ROLE_LABELS: Record<User["role"], string> = {
  admin: "관리자",
  member: "일반 회원",
};

// 비동기 함수의 반환 데이터 타입 재사용
async function fetchUser(): Promise<PublicUser> {
  throw new Error("구현 생략");
}
type FetchedUser = Awaited<ReturnType<typeof fetchUser>>;
```

---

## 부록 C. JavaScript → TypeScript 점진 전환 체크리스트

기존 JavaScript 프로젝트를 한 번에 모두 바꾸려 하면 일정이 지연되고 리뷰 부담이 커집니다. 아래 순서대로 **점진적 마이그레이션**을 진행하세요.

### 1단계: 기반 준비

- [ ] `typescript` 및 필요한 `@types/*` 패키지를 `devDependencies`에 설치한다.
- [ ] `tsconfig.json`을 생성하고 `"allowJs": true`, `"checkJs": false`, `"noEmit": true`로 설정해 기존 JS 코드와 공존할 수 있게 한다.
- [ ] 빌드·테스트 스크립트에 `typecheck`(`tsc --noEmit`)를 추가하고 CI에 연결한다.
- [ ] ESLint와 Prettier(또는 Biome)가 `.ts` 파일을 인식하도록 설정한다.

### 2단계: 신규 코드와 핵심 모듈부터 전환

- [ ] 새로 작성하는 파일은 처음부터 `.ts`로 작성한다.
- [ ] 다른 파일에서 많이 참조되는 **공통 유틸리티·도메인 타입 파일**부터 `.js` → `.ts`로 확장자를 바꾼다.
- [ ] 의존성 트리에서 **잎(leaf) 노드**(다른 내부 모듈을 거의 import하지 않는 파일)부터 변환한다.
- [ ] 외부 JS 라이브러리 중 타입이 없는 패키지는 `src/types/*.d.ts`에 최소한의 선언을 추가한다.

### 3단계: 엄격도 단계적 상향

한꺼번에 `strict: true`를 켜서 수백 개의 오류를 마주하기보다, 아래 순서대로 옵션을 하나씩 켜는 것이 훨씬 현실적입니다.

- [ ] `"noImplicitAny": true` 활성화 (명확하지 않은 `any` 제거)
- [ ] `"strictNullChecks": true` 활성화 (`null`/`undefined` 방어 코드 보강)
- [ ] `"strictFunctionTypes": true`, `"strictBindCallApply": true` 활성화
- [ ] `"strictPropertyInitialization": true`, `"useUnknownInCatchVariables": true` 활성화
- [ ] 모든 개별 옵션이 정리되면 `"strict": true`로 통합
- [ ] 추가로 `"noUncheckedIndexedAccess": true`, `"verbatimModuleSyntax": true` 도입 검토

### 4단계: 마무리 점검

- [ ] 프로젝트 내 임시 `any`와 `@ts-ignore` 주석을 검색해 제거하거나, 불가피한 경우 사유와 함께 `@ts-expect-error`로 교체한다.
- [ ] 모든 `.js` 파일 전환이 끝나면 `tsconfig.json`에서 `"allowJs": true`를 제거한다.
- [ ] `npm run typecheck`, `npm run lint`, `npm run test`, `npm run build`가 모두 통과하는지 확인한다.

> **참고**: `@ts-ignore`는 이후 타입 오류가 해결되어도 조용히 남아 있지만, `@ts-expect-error`는 오류가 사라지면 오히려 컴파일 오류를 내어 불필요해진 우회 주석을 즉시 정리할 수 있게 해 줍니다.

### 자주 만나는 `tsc` 명령어

```bash
# 프로젝트 타입 검사만 실행 (파일 출력 없음)
npx tsc --noEmit

# 변경 감지 모드(watch)로 실시간 타입 검사
npx tsc --noEmit --watch

# 프로젝트 레퍼런스(모노레포) 전체 증분 빌드
npx tsc -b

# 실제 적용되는 최종 tsconfig.json 결과 확인 (extends 병합 확인)
npx tsc --showConfig

# 특정 파일이 왜 컴파일에 포함되었는지 이유 추적
npx tsc --noEmit --listFilesOnly
```

### 실무에서 자주 만나는 오류 코드 빠른 해결표

| 오류 코드 | 의미 | 대표 해결 방법 |
| :--- | :--- | :--- |
| `TS2307` | 모듈 또는 타입 선언을 찾을 수 없음 | 경로/확장자(`.js`) 확인, `@types/*` 설치 또는 `.d.ts` 작성 |
| `TS2322` | 타입을 대상 타입에 할당할 수 없음 | 리터럴/유니온/선택적 속성 여부와 기대 타입 비교 후 수정 |
| `TS2532` / `TS18048` | 값이 `undefined`일 수 있음 | 옵셔널 체이닝(`?.`), 조건문 타입 좁히기, 기본값(`??`) 적용 |
| `TS4023` | `export` 함수/변수 타입이 비공개 타입을 참조함 | `.d.ts` 생성 시 해당 내부 타입에도 `export` 추가 |
| `TS7006` | 매개변수가 암시적으로 `any` 타입임 | 매개변수에 명시적 타입 지정 또는 콜백 시그니처 연결 |
| `TS7016` | 모듈의 `.d.ts` 선언 파일을 찾을 수 없음 | `npm i -D @types/패키지명` 또는 `declare module` 작성 |
| `TS1484` | 타입 전용 import에 `type` 키워드 필요 | `import type { Foo } from "./foo.js"`로 수정 |

---

## 부록 D. 참고 자료

### 공식 문서 및 사양

- **TypeScript 공식 문서**: `https://www.typescriptlang.org/docs/`
- **The TypeScript Handbook**: `https://www.typescriptlang.org/docs/handbook/intro.html`
- **TSConfig Reference**: `https://www.typescriptlang.org/tsconfig/`
- **TypeScript Playground** (브라우저에서 코드·컴파일 결과·버전별 동작 즉시 확인): `https://www.typescriptlang.org/play/`
- **TypeScript Release Notes** (5.x 신규 기능 확인): `https://www.typescriptlang.org/docs/handbook/release-notes/overview.html`

### 생태계 및 도구

- **DefinitelyTyped (`@types/*` 저장소)**: `https://github.com/DefinitelyTyped/DefinitelyTyped`
- **TSConfig Bases** (Node.js·Vite·React 등 환경별 표준 설정 모음): `https://github.com/tsconfig/bases`
- **typescript-eslint**: `https://typescript-eslint.io/`
- **Vitest**: `https://vitest.dev/`
- **Zod** (런타임 스키마 검증과 정적 타입 추론): `https://zod.dev/`

### 연습 및 심화 학습

- **type-challenges** (유틸리티 타입·조건부 타입 실력 점검): `https://github.com/type-challenges/type-challenges`

---

## 요약

- `tsconfig.json`의 핵심 옵션(`strict`, `module`/`moduleResolution`, `noUncheckedIndexedAccess`, `verbatimModuleSyntax`, `declaration`)을 이해하면 어떤 프로젝트 환경에서도 올바른 설정을 빠르게 구성할 수 있습니다.
- 내장 유틸리티 타입(`Partial`, `Pick`, `Omit`, `Record`, `ReturnType`, `Awaited` 등)을 조합해 중복 없는 타입 모델을 유지하세요.
- 기존 JavaScript 프로젝트는 `allowJs: true`로 시작해 신규·핵심 파일부터 전환하고, 엄격 옵션을 단계적으로 켜며 `strict: true`에 도달하는 전략이 가장 안정적입니다.
- 언어와 생태계가 빠르게 발전하므로 TypeScript 공식 문서, TSConfig Reference, Playground를 즐겨찾기해 두고 새 기능이 필요할 때마다 확인해 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: 타입 안전한 할 일 CLI 앱](ch18-실전프로젝트할일CLI앱.md) | [목차](00-목차.md)
