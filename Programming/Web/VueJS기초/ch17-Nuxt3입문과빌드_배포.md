# 17장. Nuxt 3 입문과 빌드/배포

[◀ 이전: 16장. 테스트: Vitest와 Vue Test Utils](ch16-테스트_Vitest와VueTestUtils.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트 관리 대시보드 ▶](ch18-실전프로젝트관리대시보드.md)

순수 Vue 3 + Vite로 만든 SPA(Single Page Application)는 관리자 도구나 사내 대시보드에는 매우 적합하지만, **검색 엔진 최적화(SEO)**, **빠른 첫 화면 표시(FCP/LCP)**, **소셜 공유 메타태그(Open Graph)**가 중요한 공개 서비스에는 서버 사이드 렌더링(SSR)이 필요합니다. **Nuxt 3**는 Vue 3, Vite, TypeScript, Nitro 서버 엔진을 통합한 공식 풀스택 메타 프레임워크입니다.

이 장에서는 Nuxt 3의 렌더링 전략과 핵심 디렉터리 구조를 이해하고, 데이터 페칭(`useFetch`, `useAsyncData`), Nitro API 라우트, 그리고 프로덕션 환경에서 자주 사용하는 **Docker 멀티스테이지 빌드 및 Nginx 배포** 구성을 실습합니다.

---

## 17.1 렌더링 전략 비교: SPA vs SSR vs SSG vs ISR

Nuxt 3는 프로젝트 전체뿐만 아니라 **라우트 단위(`routeRules`)**로도 서로 다른 렌더링 모드를 혼합할 수 있습니다.

| 전략 | 렌더링 시점 | 장점 | 적합한 페이지 |
| :--- | :--- | :--- | :--- |
| CSR (SPA) | 브라우저(클라이언트) | 서버 부하 낮음, 정적 호스팅 가능 | 로그인 후 대시보드, 관리자 화면 |
| SSR | 매 요청마다 서버 | 최신 데이터, 우수한 SEO 및 초기 로딩 | 상품 상세, 뉴스, 커뮤니티 |
| SSG (Prerender) | 빌드 타임 | CDN 캐싱으로 매우 빠름, 서버 불필요 | 문서 사이트, 마케팅 랜딩 페이지 |
| ISR / SWR | 주기적 백그라운드 재생성 | 정적 속도와 최신 데이터의 균형 | 자주 바뀌지만 실시간성은 불필요한 목록 |

```mermaid
flowchart LR
    Req["브라우저 요청"] --> Nuxt["Nuxt 3 (Nitro 서버)"]
    Nuxt -->|SSR| HTML["HTML 렌더링 + 초기 데이터 직렬화"]
    HTML --> Browser["브라우저: 즉시 화면 표시"]
    Browser --> Hydration["Hydration (Vue 이벤트 연결)"]
```

---

## 17.2 Nuxt 3 프로젝트 시작과 디렉터리 구조

### 17.2.1 프로젝트 생성

```bash
npx nuxi@latest init my-nuxt-app
cd my-nuxt-app
npm install
npm run dev
```

개발 서버는 기본적으로 `http://localhost:3000`에서 실행됩니다.

### 17.2.2 컨벤션 기반 디렉터리 구조

Nuxt 3는 별도 설정 없이 폴더 이름만으로 라우팅, 레이아웃, 자동 임포트(Auto-imports), 서버 API를 제공합니다.

```text
my-nuxt-app/
├── nuxt.config.ts        # Nuxt 전역 설정
├── app.vue               # 루트 컴포넌트
├── pages/                # 파일 기반 라우팅 (index.vue -> /, projects/[id].vue -> /projects/:id)
├── layouts/              # 공통 레이아웃 (default.vue, auth.vue)
├── components/           # 자동 임포트되는 Vue 컴포넌트
├── composables/          # 자동 임포트되는 Composable (use*.ts)
├── server/
│   ├── api/              # Nitro API 엔드포인트 (/api/*)
│   └── middleware/       # 서버 미들웨어
└── public/               # 정적 파일 (그대로 서빙)
```

### 17.2.3 `nuxt.config.ts` 기본 설정

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  compatibilityDate: '2025-01-01',
  devtools: { enabled: true },
  modules: ['@pinia/nuxt'],
  runtimeConfig: {
    // 서버 전용 비밀 값 (클라이언트 번들에 포함되지 않음)
    apiSecret: '',
    // public 하위 값은 클라이언트에서도 접근 가능
    public: {
      apiBase: '/api',
    },
  },
  routeRules: {
    '/': { prerender: true },
    '/dashboard/**': { ssr: false },
    '/blog/**': { swr: 3600 },
  },
  typescript: {
    strict: true,
    typeCheck: false,
  },
})
```

> [!IMPORTANT]
> `runtimeConfig`의 최상위 키(`apiSecret`)는 **서버 코드에서만** 접근 가능하며 `NUXT_API_SECRET` 환경 변수로 런타임에 주입됩니다. 클라이언트에서 접근해야 하는 값은 `public` 아래(`NUXT_PUBLIC_API_BASE`)에 두어야 합니다.

---

## 17.3 파일 기반 라우팅과 레이아웃

`pages/` 디렉터리의 파일 경로가 곧 Vue Router 경로가 됩니다.

```vue
<!-- pages/projects/[id].vue -->
<script setup lang="ts">
const route = useRoute()
const projectId = computed(() => String(route.params.id))

definePageMeta({
  layout: 'default',
})

const { data: project, pending, error } = await useFetch(
  () => `/api/projects/${projectId.value}`,
)

useSeoMeta({
  title: () => project.value ? `${project.value.name} | 프로젝트 관리` : '프로젝트 상세',
  description: () => project.value?.summary ?? '팀 프로젝트 진행 현황을 확인하세요.',
})
</script>

<template>
  <section class="mx-auto max-w-4xl p-6">
    <p v-if="pending">프로젝트 정보를 불러오는 중...</p>
    <p v-else-if="error" role="alert">프로젝트를 찾을 수 없습니다.</p>
    <article v-else-if="project">
      <h1 class="text-2xl font-bold">{{ project.name }}</h1>
      <p class="mt-2 text-slate-600">{{ project.summary }}</p>
    </article>
  </section>
</template>
```

---

## 17.4 데이터 페칭과 Nitro 서버 API

### 17.4.1 왜 `fetch()` 대신 `useFetch()` / `useAsyncData()`를 쓰나요?

SSR 환경에서 일반 `fetch`를 `setup`에 직접 호출하면 **서버에서 1번, 클라이언트 Hydration 시 1번, 총 2번 중복 호출**이 발생하고 Hydration 불일치가 생길 수 있습니다. Nuxt의 `useFetch`와 `useAsyncData`는 서버 응답 페이로드를 HTML에 직렬화해 클라이언트로 전달하므로 중복 호출을 방지합니다.

| 컴포저블 | 용도 |
| :--- | :--- |
| `useFetch('/api/...')` | `$fetch` + `useAsyncData`를 합친 축약형 (대부분의 API 호출에 권장) |
| `useAsyncData(key, fn)` | 여러 API를 병렬 조합하거나 커스텀 SDK를 호출할 때 |
| `$fetch('/api/...')` | 버튼 클릭, 폼 제출 등 클라이언트 이벤트 핸들러 내부 호출 |

### 17.4.2 Nitro API 라우트 예제

`server/api/` 아래에 파일을 생성하면 즉시 REST API 엔드포인트가 됩니다.

```typescript
// server/api/projects/[id].get.ts
export default defineEventHandler((event) => {
  const id = getRouterParam(event, 'id')

  const projects = new Map([
    ['alpha', { id: 'alpha', name: 'Alpha 웹 리뉴얼', summary: 'Vue 3 + Nuxt 3 마이그레이션' }],
    ['beta', { id: 'beta', name: 'Beta 디자인 시스템', summary: '공통 UI 컴포넌트 구축' }],
  ])

  const project = id ? projects.get(id) : undefined
  if (!project) {
    throw createError({
      statusCode: 404,
      statusMessage: 'Project Not Found',
    })
  }

  return project
})
```

---

## 17.5 프로덕션 빌드와 배포 전략

### 17.5.1 빌드 명령어

```bash
# 1) SSR Node 서버 빌드 (.output/server/index.mjs 생성)
npm run build

# 2) SSG 정적 사이트 생성 (.output/public 생성)
npm run generate

# 3) 로컬에서 프로덕션 결과 미리보기
npm run preview
```

### 17.5.2 Docker 멀티스테이지 빌드 (SSR 배포)

프로덕션 이미지 크기를 줄이고 보안을 높이기 위해 빌드 스테이지와 런타임 스테이지를 분리합니다.

```dockerfile
# Dockerfile
FROM node:22-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV HOST=0.0.0.0
ENV PORT=3000

COPY --from=builder /app/.output ./.output

EXPOSE 3000
CMD ["node", ".output/server/index.mjs"]
```

```bash
docker build -t my-nuxt-app:latest .
docker run -d -p 3000:3000 -e NUXT_API_SECRET=change-me my-nuxt-app:latest
```

### 17.5.3 Nginx 리버스 프록시 / 정적 SPA 배포

Vue 3 + Vite **정적 빌드(`dist/`)** 또는 Nuxt `generate` 결과물을 Nginx로 서빙할 때는 History 모드 라우팅을 위해 `try_files` 설정이 필수입니다.

```nginx
# nginx.conf (Vite SPA / Nuxt SSG 정적 배포)
server {
    listen 80;
    server_name example.com;
    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;

    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Nuxt SSR 서버 앞단에 Nginx를 두는 경우 `proxy_pass`로 전달합니다.

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

---

## 17.6 실무 체크리스트 및 자주 겪는 문제

- **Hydration Mismatch 경고**: 서버와 클라이언트에서 다른 값(`Math.random()`, `new Date().toLocaleString()`, `window` 접근)을 초기 템플릿에 바로 출력하지 마세요. 브라우저 전용 UI는 `<ClientOnly>`로 감싸거나 `onMounted()` 내부에서 값을 설정합니다.
- **환경 변수 미반영**: `VITE_*` 변수는 **빌드 타임**에 번들에 고정되지만, Nuxt의 `runtimeConfig`는 `NUXT_*` 환경 변수를 통해 **런타임**에 변경할 수 있습니다.
- **캐시 무효화**: 해시가 붙은 `/assets/` 파일은 `immutable`로 장기 캐시하고, `index.html`은 짧은 캐시 또는 `no-cache` 정책을 적용해야 배포 후 사용자가 즉시 새 버전을 받습니다.

---

## 요약

- Nuxt 3는 파일 기반 라우팅, 자동 임포트, Nitro 서버 엔진, 하이브리드 렌더링(`routeRules`)을 제공하는 Vue 3 풀스택 프레임워크입니다.
- SSR 환경에서는 중복 호출과 Hydration 불일치를 막기 위해 `useFetch` / `useAsyncData`를 사용하고, 이벤트 핸들러 내부에서만 `$fetch`를 호출합니다.
- `Dockerfile` 멀티스테이지 빌드로 `.output`만 런타임 이미지에 담으면 가볍고 안전한 SSR 컨테이너를 구성할 수 있습니다.
- Nginx로 정적 SPA를 배포할 때는 `try_files $uri $uri/ /index.html;` 설정과 `/assets/` 장기 캐시 정책이 핵심입니다.

## 연습문제

1. `pages/about.vue`와 `pages/projects/index.vue`를 만들고, `routeRules`에서 `/about`은 `prerender: true`, `/projects`는 `swr: 60`으로 설정해 빌드 결과를 비교하세요.
2. `server/api/tasks.post.ts` 핸들러를 작성해 요청 본문(`readBody(event)`)을 검증하고, 유효하지 않을 때 `400` 에러를 반환하도록 구현하세요.
3. 위 `Dockerfile`을 작성해 로컬에서 컨테이너를 빌드하고, `docker image ls`로 이미지 크기를 확인한 뒤 `http://localhost:3000` 접속을 검증하세요.
4. Vite SPA 프로젝트를 Nginx 컨테이너(`nginx:alpine`)에 배포하기 위한 `Dockerfile`과 `nginx.conf`를 작성하세요.

---

[◀ 이전: 16장. 테스트: Vitest와 Vue Test Utils](ch16-테스트_Vitest와VueTestUtils.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 프로젝트 관리 대시보드 ▶](ch18-실전프로젝트관리대시보드.md)
