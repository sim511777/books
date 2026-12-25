# 13장. ES 모듈과 패키지 관리, 번들러 기초

[◀ 이전: 12장. Promise와 async/await 심화](ch12-Promise와async_await심화.md) | [📖 목차](00-목차.md) | [다음: 14장. DOM 조작, 이벤트와 브라우저 API ▶](ch14-DOM조작_이벤트와브라우저API.md)

---

애플리케이션이 커지면 코드를 파일 단위로 나누고, 외부 라이브러리를 안전하게 관리하며, 브라우저와 Node.js 환경에 맞게 최적화해 배포해야 한다. 이 장에서는 현대 자바스크립트의 표준 모듈 시스템인 **ES Modules(ESM)**의 핵심 문법과 최신 **Import Attributes**, 기존 **CommonJS(CJS)**와의 상호운용성, `package.json`과 **npm/pnpm**, **SemVer**, 그리고 **Vite/esbuild** 기반 번들링과 트리 셰이킹을 체계적으로 정리한다.

## 13.1 ES Modules(ESM) 핵심 문법

ESM은 정적(static) 구조를 갖는다. 즉, `import`와 `export` 선언은 모듈의 최상위 레벨에 위치해야 하며, 런타임에 코드를 실행하기 전에 의존성 그래프가 확정된다. 덕분에 정적 분석, 순환 참조 탐지, 트리 셰이킹이 가능하다.

### Named Export / Default Export / Re-export

```javascript
// math.js
export const PI = 3.14159265359;

export function add(a, b) {
  return a + b;
}

export default class Calculator {
  sum(...nums) {
    return nums.reduce((acc, n) => add(acc, n), 0);
  }
}
```

```javascript
// index.js (배럴 파일: Re-export)
export { PI, add } from "./math.js";
export { default as Calculator } from "./math.js";
```

```javascript
// app.js
import Calculator, { PI, add as sumPair } from "./index.js";
import * as math from "./math.js";

const calc = new Calculator();
console.log(PI.toFixed(2), sumPair(2, 3), calc.sum(1, 2, 3), math.add(4, 5));
// 출력: 3.14 5 6 9
```

> [!NOTE]
> ESM의 `import`는 값의 복사가 아니라 **읽기 전용 라이브 바인딩(Live Binding)**이다. 내보낸 모듈 내부에서 `export let count = 0;`의 값을 변경하면, 이를 가져온 다른 모듈에서도 최신 값이 그대로 보인다.

### 동적 `import()`와 코드 분할

`import(specifier)`는 Promise를 반환하는 함수형 표현식이다. 조건부 로딩이나 지연 로딩(lazy loading)에 사용하며, 번들러는 이를 자동으로 별도 청크(chunk) 파일로 분할한다.

```javascript
async function formatReport(data, useChart) {
  if (useChart) {
    const { renderChart } = await import("./chart.js");
    return renderChart(data);
  }
  return JSON.stringify(data, null, 2);
}
```

### Top-level `await`

ESM 모듈 최상위에서는 `async` 함수로 감싸지 않고도 `await`를 바로 쓸 수 있다. 해당 모듈을 가져오는 상위 모듈은 이 `await`가 완료될 때까지 실행을 대기한다.

```javascript
// config.js
const res = await fetch("https://example.com/config.json");
export const appConfig = await res.json();
```

### Import Attributes (`with`)

ES2025/최신 런타임(Node.js 20.10+, 최신 Chromium)에서는 JSON 같은 비-자바스크립트 모듈을 안전하게 가져오기 위해 `with { type: "json" }` 구문을 사용한다.

```javascript
import pkg from "./package.json" with { type: "json" };

console.log(`${pkg.name} v${pkg.version}`);
```

## 13.2 CommonJS(CJS)와 ESM 비교 및 상호운용성

| 항목 | ES Modules (ESM) | CommonJS (CJS) |
| --- | --- | --- |
| 문법 | `import` / `export` | `require()` / `module.exports` |
| 로딩 시점 | 정적 분석, 비동기 로딩 | 런타임 동기 로딩 |
| 바인딩 방식 | 읽기 전용 라이브 바인딩 | 값 복사(참조 객체는 공유) |
| 최상위 `this` | `undefined` | `module.exports` |
| 기본 파일 확장자 | `.mjs` (또는 `type: "module"`의 `.js`) | `.cjs` (또는 기본 `.js`) |
| 경로 정보 | `import.meta.dirname` / `import.meta.url` | `__dirname` / `__filename` |

### Node.js에서 ESM과 CJS 함께 쓰기

- **ESM에서 CJS 가져오기**: `import`로 기본(default) 가져오기가 가능하다.
- **CJS에서 ESM 가져오기**: `await import("./mod.mjs")` 동적 import를 사용한다. (최신 Node.js 22+에서는 조건을 만족하는 동기 ESM에 한해 `require(esm)`도 지원한다.)
- **경로 구하기**: Node.js 20.11+에서는 `import.meta.dirname`과 `import.meta.filename`을 바로 쓸 수 있다.

```javascript
// ESM 환경에서 현재 파일과 디렉터리 경로
import path from "node:path";
import { fileURLToPath } from "node:url";

// Node.js 20.11+
console.log(import.meta.dirname, import.meta.filename);

// 구버전 Node.js 호환 방식
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
console.log(__dirname, __filename);
```

## 13.3 Node.js ESM 설정과 `package.json`

프로젝트 루트의 `package.json`에 `"type": "module"`을 선언하면 `.js` 파일이 모두 ESM으로 해석된다.

```json
{
  "name": "my-es2024-app",
  "version": "1.2.0",
  "type": "module",
  "engines": {
    "node": ">=20.11.0"
  },
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "types": "./dist/index.d.ts"
    },
    "./utils": "./dist/utils.js"
  },
  "sideEffects": false,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "node --test"
  },
  "dependencies": {
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "vite": "^5.4.0"
  }
}
```

### 주요 필드 정리

- **`exports`**: 패키지 외부에 공개할 진입점을 명시한다. 여기에 없는 내부 파일은 직접 `import`할 수 없어 캡슐화가 강화된다.
- **`sideEffects: false`**: 모듈이 import 시점에 전역 상태를 변경하지 않음을 번들러에 알려 트리 셰이킹 효율을 높인다.
- **`dependencies` vs `devDependencies`**: 런타임에 필요한 패키지는 `dependencies`, 빌드/테스트 도구처럼 개발 시에만 필요한 패키지는 `devDependencies`에 둔다.

## 13.4 npm, pnpm과 유의적 버전(SemVer)

패키지 매니저는 의존성 설치와 버전 고정(`lockfile`)을 담당한다.

| 명령 | npm | pnpm |
| --- | --- | --- |
| 의존성 설치 | `npm install` | `pnpm install` |
| 패키지 추가 | `npm install zod` | `pnpm add zod` |
| 개발 의존성 추가 | `npm install -D vite` | `pnpm add -D vite` |
| 스크립트 실행 | `npm run build` | `pnpm build` |
| 전역 실행 없이 도구 실행 | `npx esbuild` | `pnpm dlx esbuild` |

`pnpm`은 글로벌 콘텐츠 주소 저장소(Content-addressable store)와 하드 링크를 사용해 디스크 공간을 절약하고, `node_modules`에 선언되지 않은 유령 의존성(phantom dependency) 접근을 원천 차단한다.

### SemVer (`MAJOR.MINOR.PATCH`) 규칙

| 표기 | 예시 | 허용되는 버전 범위 | 의미 |
| --- | --- | --- | --- |
| 정확히 일치 | `3.23.8` | `3.23.8` | 버전 고정 |
| 틸드(`~`) | `~3.23.8` | `>=3.23.8 <3.24.0` | 패치(버그 수정)만 허용 |
| 캐럿(`^`) | `^3.23.8` | `>=3.23.8 <4.0.0` | 하위 호환 마이너/패치 허용 |
| `0.x` 주의 | `^0.4.2` | `>=0.4.2 <0.5.0` | 1.0 이전에는 마이너도 호환 깨짐 가능 |

실무에서는 `package-lock.json` 또는 `pnpm-lock.yaml`을 반드시 Git에 커밋하여 팀원·CI 환경이 동일한 의존성 트리를 재현하도록 한다.

## 13.5 현대 번들러(Vite, esbuild)와 트리 셰이킹

브라우저가 네이티브 ESM을 지원하더라도, 수백 개의 모듈과 TypeScript/JSX 변환, CSS 번들링, 압축(minification)을 위해 여전히 번들러가 필요하다.

```text
[소스 코드 (ESM/TS/JSX)]
   ├── 개발 서버 (Vite): 변경된 모듈만 네이티브 ESM으로 즉시 전송 (초고속 HMR)
   └── 프로덕션 빌드 (esbuild / Rollup): 번들링 + 트리 셰이킹 + 코드 분할 + 압축
```

### esbuild CLI로 빠르게 번들링하기

```bash
npx esbuild src/app.js --bundle --minify --sourcemap --format=esm --outfile=dist/app.js
```

예상 출력:

```text
  dist/app.js      14.2kb
  dist/app.js.map  29.8kb

Done in 18ms
```

### Vite 기본 설정 (`vite.config.js`)

```javascript
import { defineConfig } from "vite";

export default defineConfig({
  server: {
    port: 5173,
    open: false,
  },
  build: {
    target: "es2022",
    sourcemap: true,
    outDir: "dist",
  },
});
```

### 트리 셰이킹(Tree-shaking)

트리 셰이킹은 **사용되지 않는 내보내기(dead code)를 최종 번들에서 제거**하는 최적화다.

```javascript
// utils.js
export function used() {
  return "포함됨";
}

export function unused() {
  return "최종 번들에서 제거됨";
}

// app.js
import { used } from "./utils.js";
console.log(used());
```

트리 셰이킹이 잘 동작하려면 다음 원칙을 지킨다.

1. CommonJS(`require`) 대신 **ESM(`import`/`export`)**을 사용한다.
2. `import * as utils from "./utils.js"` 뒤 동적 키(`utils[key]`)로 접근하지 않는다.
3. 모듈 최상위에서 `window.globalFlag = true` 같은 부수 효과(side effect)를 피하고, 패키지라면 `sideEffects: false`를 명시한다.

## 13.6 자주 하는 실수와 주의점

1. **Node.js ESM에서 확장자 누락**: Node.js는 `./math` 대신 `./math.js`처럼 **파일 확장자를 명시**해야 한다.
2. **순환 참조(Circular Dependency)**: `a.js`와 `b.js`가 서로를 import하고 최상위에서 즉시 값을 읽으면 TDZ(Temporal Dead Zone) `ReferenceError`가 날 수 있다. 공통 타입/유틸은 별도 모듈 `c.js`로 분리한다.
3. **lockfile 충돌을 수동 편집**: Git 병합 충돌 시 `package-lock.json`을 손으로 고치지 말고, `package.json`을 정리한 뒤 `npm install`로 재생성한다.
4. **브라우저에서 `file://`로 ESM 열기**: CORS 보안 정책 때문에 동작하지 않으므로 `vite`나 `npx serve` 같은 로컬 HTTP 서버를 사용한다.

## 요약

- ESM은 정적 `import`/`export`, 라이브 바인딩, 동적 `import()`, Top-level `await`, Import Attributes(`with { type: "json" }`)를 표준으로 제공한다.
- `package.json`의 `"type": "module"`과 `"exports"` 필드로 Node.js ESM 환경과 공개 API를 명확히 정의한다.
- 의존성은 SemVer 규칙을 이해하고 lockfile을 커밋해 재현성을 보장한다.
- Vite와 esbuild는 초고속 개발 경험과 프로덕션 트리 셰이킹·코드 분할·압축을 제공한다.

## 연습문제

1. **모듈 분리 리팩터링**: 하나의 스크립트에 있는 `formatDate`, `clamp`, `slugify` 함수를 `utils.js`로 분리하고, `index.js`에서 배럴 re-export한 뒤 Node.js ESM(`"type": "module"`)으로 실행하시오.
2. **Import Attributes 실습**: `config.json` 파일을 만들고 `import config from "./config.json" with { type: "json" };`로 읽어 출력하는 스크립트를 작성하시오.
3. **SemVer 분석**: `^1.4.2`, `~1.4.2`, `^0.4.2`가 각각 허용하는 최대 버전을 적고, 호환성이 깨질 수 있는 업그레이드를 설명하시오.
4. **트리 셰이킹 확인**: 사용하지 않는 큰 함수를 포함한 `lib.js`를 작성한 뒤 `esbuild --bundle --minify`로 빌드하여 결과 파일(`dist/app.js`)에 해당 함수 문자열이 제거되었는지 확인하시오.

---

[◀ 이전: 12장. Promise와 async/await 심화](ch12-Promise와async_await심화.md) | [📖 목차](00-목차.md) | [다음: 14장. DOM 조작, 이벤트와 브라우저 API ▶](ch14-DOM조작_이벤트와브라우저API.md)
