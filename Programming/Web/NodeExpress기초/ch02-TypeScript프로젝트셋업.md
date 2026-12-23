# 2장. TypeScript 프로젝트 셋업

[◀ 이전: 1장. Node.js와 Express 개요](ch01-NodeJS와Express개요.md) | [📖 목차](00-목차.md) | [다음: 3장. Express 앱 구조와 라우팅 ▶](ch03-Express앱구조와라우팅.md)

---

## 이 장에서 배우는 것

- Node.js 22 LTS + TypeScript 5.x + **ESM(ECMAScript Modules)** 기반 프로젝트 초기화
- `module: "NodeNext"`와 엄격한 타입 검사를 적용한 `tsconfig.json` 설정 원리
- `tsx`를 활용한 빠른 개발 실행과 `tsc` 기반 프로덕션 빌드 파이프라인 구성
- ESLint(Flat Config)와 Prettier로 일관된 코드 품질 규칙 자동화
- **Zod**를 이용한 타입 안전 환경 변수(`src/config/env.ts`) 로딩 및 실패 빠른 종료(Fail-Fast) 패턴

---

## 2.1 왜 ESM + TypeScript 5.x 조합인가?

오래된 Node.js 프로젝트는 CommonJS(`require`/`module.exports`)를 사용했지만, 현대 Node.js 백엔드 신규 프로젝트는 **ESM(`import`/`export`)**이 표준입니다. ESM을 사용하면 브라우저·프런트엔드·테스트 도구(Vitest 등)와 모듈 시스템이 통일되고, Top-Level `await`와 정적 트리 셰이킹의 이점을 그대로 누릴 수 있습니다.

여기에 **TypeScript 5.x**를 결합하면 다음과 같은 실무 이점을 얻습니다.

- 요청/응답 DTO, 환경 변수, 도메인 모델의 계약이 컴파일 타임에 검증됩니다.
- `undefined`/`null` 누락으로 인한 런타임 오류를 사전에 차단합니다.
- 리팩터링(라우트 분리, 서비스 시그니처 변경) 시 영향 범위를 IDE가 즉시 찾아줍니다.

---

## 2.2 프로젝트 초기화와 의존성 설치

새 디렉터리를 만들고 기본 패키지를 설치합니다.

```bash
mkdir express-ts-api
cd express-ts-api
npm init -y
npm pkg set type="module"
npm pkg set engines.node=">=22.0.0"

# 런타임 의존성
npm install express@^5.1.0 zod@^3.24.0

# 개발 의존성 (TypeScript, 타입 정의, tsx, 린트/포매터)
npm install -D typescript@^5.8.0 tsx@^4.19.0 \
  @types/node@^22.0.0 @types/express@^5.0.0 \
  eslint@^9.20.0 @eslint/js@^9.20.0 typescript-eslint@^8.24.0 prettier@^3.5.0
```

> [!WARNING]
> **Express 5에는 반드시 `@types/express@^5.0.0`을 설치하세요.**
> `@types/express@4.x`가 섞여 설치되면 `req.params`, `res.send`, 미들웨어 반환 타입 등에서 미묘한 타입 불일치가 발생합니다. `package.json`의 `dependencies`와 `devDependencies` 메이저 버전을 항상 일치시켜야 합니다.

### 권장 초기 디렉터리 구조

```text
express-ts-api/
├── src/
│   ├── config/
│   │   └── env.ts          # 환경 변수 검증 및 export
│   ├── app.ts              # Express 앱 조립 (테스트에서 재사용)
│   └── server.ts           # HTTP 서버 기동 및 종료 처리
├── dist/                   # tsc 빌드 산출물 (.gitignore 대상)
├── .env.example            # 환경 변수 템플릿 (Git 포함)
├── .env                    # 로컬 환경 변수 (.gitignore 대상)
├── .gitignore
├── .prettierrc.json
├── eslint.config.js
├── tsconfig.json
└── package.json
```

`app.ts`와 `server.ts`를 분리하는 이유는 3장과 15장에서 자세히 다루겠지만, **Supertest로 통합 테스트를 돌릴 때 포트를 열지 않고 `app` 객체만 직접 주입**할 수 있기 때문입니다.

---

## 2.3 `tsconfig.json` 완벽 이해

프로젝트 루트에 `tsconfig.json`을 생성합니다.

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "lib": ["ES2023"],
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",

    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,

    "esModuleInterop": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "sourceMap": true,
    "declaration": false
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}
```

실무에서 특히 중요한 핵심 옵션을 정리했습니다.

| 옵션 | 역할 | 권장 이유 |
|------|------|-----------|
| `module` / `moduleResolution: "NodeNext"` | Node.js 실제 ESM 해석 규칙을 그대로 따름 | 컴파일 결과와 런타임 동작 불일치 방지 |
| `strict: true` | `noImplicitAny`, `strictNullChecks` 등 핵심 엄격 옵션 일괄 활성화 | 타입 안정성의 최소 기준선 |
| `noUncheckedIndexedAccess: true` | `arr[0]`, `obj[key]` 접근 시 `undefined` 가능성 강제 | 배열·딕셔너리 런타임 에러 예방 |
| `verbatimModuleSyntax: true` | 타입 전용 import에 `import type` 사용 강제 | 런타임에 불필요한 빈 import 제거 및 번들/실행 안정성 향상 |
| `target: "ES2023"` | Node.js 22 LTS가 네이티브 지원하는 최신 문법 출력 | 불필요한 다운레벨링 오버헤드 제거 |
| `sourceMap: true` | 에러 스택 트레이스를 `.ts` 원본 줄 번호로 매핑 | 프로덕션 장애 디버깅 시 필수 |

### `.js` 확장자 규칙에 대한 이해

`moduleResolution: "NodeNext"`에서는 TypeScript 소스 파일 내부의 상대 경로 import에도 **출력 파일 확장자인 `.js`**를 적어야 합니다.

```typescript
// 올바른 예 (src/server.ts -> src/config/env.ts)
import { env } from './config/env.js';

// 잘못된 예 (Node.js 런타임 ESM에서 ERR_MODULE_NOT_FOUND 발생)
import { env } from './config/env';
```

TypeScript는 컴파일 시 import 경로 문자열을 자동으로 고쳐 쓰지 않습니다. 따라서 처음부터 `.js`를 적는 습관을 들이면 `tsc` 빌드 결과(`dist/*.js`)를 별도 번들러 없이 `node dist/server.js`로 바로 실행할 수 있습니다.

> [!TIP]
> **`import type` 활용**
> `verbatimModuleSyntax: true`가 켜져 있으면 Express의 `Request`, `Response`, `NextFunction` 같은 타입은 반드시 `import type { Request, Response, NextFunction } from 'express';`처럼 가져옵니다. 값(`express`)과 타입을 함께 쓸 때는 `import express, { type Request, type Response } from 'express';` 형태로 작성합니다.

---

## 2.4 `package.json` 스크립트 구성

개발, 빌드, 실행, 타입 검사, 린트, 포맷 스크립트를 일관되게 구성합니다.

```json
{
  "name": "express-ts-api",
  "version": "1.0.0",
  "type": "module",
  "engines": {
    "node": ">=22.0.0"
  },
  "scripts": {
    "dev": "tsx watch --env-file=.env src/server.ts",
    "build": "tsc",
    "start": "node --enable-source-maps dist/server.js",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src",
    "lint:fix": "eslint src --fix",
    "format": "prettier --write \"src/**/*.ts\"",
    "format:check": "prettier --check \"src/**/*.ts\""
  }
}
```

| 스크립트 | 용도 | 비고 |
|----------|------|------|
| `npm run dev` | `tsx`로 `.ts`를 즉시 실행하고 변경 감지 | `esbuild` 기반이라 재시작이 매우 빠름 |
| `npm run build` | `tsc`로 `src/` → `dist/` 컴파일 | 프로덕션 이미지 빌드 시 사용 |
| `npm start` | 컴파일된 `dist/server.js` 실행 | `--enable-source-maps`로 `.ts` 줄 번호 출력 |
| `npm run typecheck` | 파일 출력 없이 타입 검사만 수행 | CI 파이프라인 검증 단계에서 유용 |

> [!NOTE]
> `tsx`는 개발 편의를 위해 타입 검사를 생략하고 빠르게 트랜스파일합니다. 따라서 개발 중에도 정기적으로 또는 CI에서 `npm run typecheck`를 실행해 타입 오류를 놓치지 않도록 합니다.

---

## 2.5 ESLint (Flat Config)와 Prettier 설정

ESLint v9부터는 `.eslintrc.*` 대신 `eslint.config.js`(Flat Config)가 기본입니다.

### `eslint.config.js`

```javascript
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  {
    ignores: ['dist/**', 'node_modules/**'],
  },
  eslint.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      '@typescript-eslint/no-unused-vars': [
        'error',
        { argsIgnorePattern: '^_', varsIgnorePattern: '^_' },
      ],
      '@typescript-eslint/consistent-type-imports': [
        'error',
        { prefer: 'type-imports', fixStyle: 'inline-type-imports' },
      ],
      'no-console': ['warn', { allow: ['warn', 'error', 'info'] }],
    },
  },
);
```

Express의 4인자 에러 미들웨어처럼 사용하지 않는 매개변수(`_req`, `_next`)는 언더스코어(`_`) 접두사를 허용하도록 설정했습니다.

### `.prettierrc.json`

```json
{
  "singleQuote": true,
  "semi": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100
}
```

### `.gitignore`

```text
node_modules/
dist/
.env
*.log
coverage/
```

---

## 2.6 타입 안전 환경 변수 관리 (`src/config/env.ts`)

실무에서 가장 흔한 배포 사고 중 하나는 필수 환경 변수(`DATABASE_URL`, `JWT_SECRET` 등)가 누락되거나 잘못된 형식으로 들어왔는데 서버가 일단 기동되었다가, **실제 요청이 들어온 시점에 뒤늦게 터지는 문제**입니다.

**Fail-Fast(빠른 실패)** 원칙에 따라 서버가 시작되기 전에 Zod로 `process.env`를 한 번에 검증하고, 통과한 경우에만 타입이 보장된 `env` 객체를 export 합니다.

### `.env.example`

```dotenv
NODE_ENV=development
PORT=3000
APP_NAME=express-ts-api
LOG_LEVEL=info
```

로컬에서 실행하기 위해 `.env.example`을 `.env`로 복사합니다.

```bash
cp .env.example .env
```

### `src/config/env.ts`

```typescript
import { z } from 'zod';

const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  APP_NAME: z.string().min(1).default('express-ts-api'),
  LOG_LEVEL: z.enum(['fatal', 'error', 'warn', 'info', 'debug', 'trace']).default('info'),
});

export type Env = z.infer<typeof envSchema>;

const parsed = envSchema.safeParse(process.env);

if (!parsed.success) {
  console.error('❌ 환경 변수 검증에 실패했습니다:');
  for (const issue of parsed.error.issues) {
    console.error(`  - ${issue.path.join('.')}: ${issue.message}`);
  }
  process.exit(1);
}

export const env: Env = Object.freeze(parsed.data);
```

포인트는 세 가지입니다.
- `z.coerce.number()`는 문자열 `'3000'`을 숫자 `3000`으로 안전하게 변환하고 정수/포트 범위까지 검사합니다.
- `Object.freeze()`로 런타임 중 다른 모듈이 `env` 값을 임의로 변조하지 못하게 막습니다.
- 검증 실패 시 `process.exit(1)`로 즉시 종료해 컨테이너 오케스트레이터(Docker/Kubernetes)가 잘못된 설정의 배포를 바로 감지하게 합니다.

---

## 2.7 동작 확인: 최소 `app.ts` / `server.ts`

### `src/app.ts`

```typescript
import express, { type Express, type Request, type Response } from 'express';
import { env } from './config/env.js';

export function createApp(): Express {
  const app = express();

  app.disable('x-powered-by');
  app.use(express.json({ limit: '1mb' }));

  app.get('/health', (_req: Request, res: Response) => {
    res.json({
      status: 'ok',
      service: env.APP_NAME,
      environment: env.NODE_ENV,
    });
  });

  return app;
}
```

### `src/server.ts`

```typescript
import { createApp } from './app.js';
import { env } from './config/env.js';

const app = createApp();

app.listen(env.PORT, () => {
  console.info(`[${env.APP_NAME}] running on http://localhost:${env.PORT} (${env.NODE_ENV})`);
});
```

개발 서버 실행 및 프로덕션 빌드 테스트:

```bash
npm run dev
```

출력 예시:

```text
[express-ts-api] running on http://localhost:3000 (development)
```

빌드 및 타입 검사 확인:

```bash
npm run typecheck
npm run lint
npm run build
npm start
```

---

## 자주 겪는 실수와 해결법

| 증상 / 오류 메시지 | 원인 | 해결 방법 |
|--------------------|------|-----------|
| `ERR_MODULE_NOT_FOUND` | 상대 경로 import에 `.js` 확장자 누락 | `import { env } from './config/env.js'`처럼 `.js` 확장자 명시 |
| `SyntaxError: The requested module ... does not provide an export named 'Request'` | 타입 전용 symbol을 값처럼 import | `import type { Request } from 'express'` 사용 |
| `ERR_UNKNOWN_FILE_EXTENSION ".ts"` | `node src/server.ts`로 직접 실행 | 개발은 `npm run dev` (`tsx`), 배포는 `npm run build && npm start` |
| `PORT=abc`인데 서버가 조용히 기동됨 | 환경 변수를 `Number(process.env.PORT) \|\| 3000`으로 처리 | Zod 스키마 검증(`src/config/env.ts`)으로 기동 시점에 차단 |

---

## 요약

- 현대 Node.js 22 백엔드는 **`"type": "module"` + `module: "NodeNext"` + `strict: true`** 조합을 기본으로 합니다.
- 상대 경로 import에 `.js` 확장자를 명시하고 타입은 `import type`으로 분리하면, 빌드 산출물을 별도 번들러 없이 `node`로 즉시 실행할 수 있습니다.
- 개발 속도는 `tsx watch`, 타입 검증은 `tsc --noEmit`, 코드 품질은 ESLint v9(Flat Config)와 Prettier로 분담합니다.
- 환경 변수는 **Zod 스키마**로 서버 기동 초기에 검증(Fail-Fast)해야 설정 오류로 인한 런타임 장애를 막을 수 있습니다.

## 연습문제

1. **환경 변수 확장**: `src/config/env.ts`에 `CORS_ORIGIN`(쉼표로 구분된 허용 도메인 문자열)을 추가하고, `.transform()`을 사용해 `string[]` 배열로 파싱되도록 수정해 보세요.
2. **Fail-Fast 검증**: `.env`에서 `PORT=99999` 또는 `NODE_ENV=staging`으로 값을 바꾼 뒤 `npm run dev`를 실행해, 어떤 에러 메시지와 종료 코드로 실패하는지 확인해 보세요.
3. **Node.js Subpath Imports 실험**: `package.json`의 `"imports"` 필드(`"#config/*": "./dist/config/*.js"` 등)를 활용해 깊은 상대 경로(`../../../config/env.js`)를 줄일 수 있는 방법을 조사하고 장단점을 비교해 보세요.
4. **코드 품질 점검**: `src/app.ts`에 사용하지 않는 변수 `const unused = 123;`을 임시로 추가한 뒤 `npm run lint`와 `npm run format:check`가 어떤 결과를 출력하는지 확인하고 다시 정리해 보세요.

---

[◀ 이전: 1장. Node.js와 Express 개요](ch01-NodeJS와Express개요.md) | [📖 목차](00-목차.md) | [다음: 3장. Express 앱 구조와 라우팅 ▶](ch03-Express앱구조와라우팅.md)
