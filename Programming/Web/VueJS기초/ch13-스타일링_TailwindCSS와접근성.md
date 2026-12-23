# 13장. 스타일링: Tailwind CSS와 접근성

[◀ 이전: 12장. 폼 검증: VeeValidate와 Zod](ch12-폼검증_VeeValidate와Zod.md) | [📖 목차](00-목차.md) | [다음: 14장. 트랜지션과 애니메이션 ▶](ch14-트랜지션과애니메이션.md)

---

아름다운 인터페이스를 만드는 것과 **누구나 편리하게 사용할 수 있는 인터페이스**를 만드는 것은 동전의 양면입니다. 이 장에서는 **Tailwind CSS v4**의 CSS 우선(CSS-first) 설정과 디자인 토큰 시스템을 Vue 3 컴포넌트에 통합하는 방법, 그리고 **WCAG 2.2 / WAI-ARIA** 기준을 지키는 실전 웹 접근성(a11y) 구현 전략을 다룹니다.

---

## 13.1 Tailwind CSS v4와 Vite 연동

Tailwind CSS v4는 별도의 `tailwind.config.js` 없이 `@import "tailwindcss";`와 `@theme` 블록으로 모든 디자인 토큰을 CSS에서 직접 정의합니다. Vite 전용 플러그인(`@tailwindcss/vite`)을 사용하면 빌드 속도가 훨씬 빠릅니다.

### 설치 및 Vite 설정

```bash
npm install tailwindcss @tailwindcss/vite
```

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [vue(), tailwindcss()],
})
```

### `@theme` 블록으로 디자인 토큰 정의

```css
/* src/assets/main.css */
@import "tailwindcss";

@theme {
  --color-brand-50: #eef2ff;
  --color-brand-500: #4f46e5;
  --color-brand-600: #4338ca;
  --color-brand-700: #3730a3;
  --color-surface: #ffffff;
  --color-surface-muted: #f8fafc;
  --font-sans: "Pretendard Variable", "Pretendard", system-ui, sans-serif;
  --radius-card: 0.75rem;
}

/* 클래스 기반 다크 모드 활성화 */
@custom-variant dark (&:where(.dark, .dark *));

/* 접근성: 포커스 링 기본 스타일 강화 */
@layer base {
  :focus-visible {
    outline: 2px solid var(--color-brand-500);
    outline-offset: 2px;
  }
}
```

> **Tailwind v3와의 차이점**
> v4에서는 `tailwind.config.js`의 `content` 배열이 자동 감지되며, `@tailwind base/components/utilities;` 대신 단일 `@import "tailwindcss";`를 사용합니다. 커스텀 색상(`--color-brand-600`)을 `@theme`에 추가하면 `bg-brand-600`, `text-brand-600`, `border-brand-600` 유틸리티가 자동 생성됩니다.

---

## 13.2 Vue 3 컴포넌트와 유틸리티 클래스 설계 패턴

유틸리티 클래스가 길어지는 것을 막고 일관된 변형(variant)을 제공하려면 **타입 안전한 variant 맵**을 컴포넌트 내부에 캡슐화하는 것이 좋습니다.

```vue
<!-- src/components/ui/BaseButton.vue -->
<script setup lang="ts">
import { computed } from 'vue'

type ButtonVariant = 'primary' | 'secondary' | 'danger' | 'ghost'
type ButtonSize = 'sm' | 'md' | 'lg'

const props = withDefaults(
  defineProps<{
    variant?: ButtonVariant
    size?: ButtonSize
    loading?: boolean
    disabled?: boolean
    type?: 'button' | 'submit' | 'reset'
  }>(),
  {
    variant: 'primary',
    size: 'md',
    loading: false,
    disabled: false,
    type: 'button',
  },
)

const variantClasses: Record<ButtonVariant, string> = {
  primary: 'bg-brand-600 text-white hover:bg-brand-700 disabled:bg-slate-300',
  secondary:
    'bg-white text-slate-900 border border-slate-300 hover:bg-slate-50 dark:bg-slate-800 dark:text-slate-100 dark:border-slate-600',
  danger: 'bg-red-600 text-white hover:bg-red-700 disabled:bg-red-300',
  ghost: 'bg-transparent text-slate-700 hover:bg-slate-100 dark:text-slate-200 dark:hover:bg-slate-800',
}

const sizeClasses: Record<ButtonSize, string> = {
  sm: 'px-3 py-1.5 text-sm rounded-md',
  md: 'px-4 py-2 text-sm rounded-lg',
  lg: 'px-5 py-2.5 text-base rounded-lg',
}

const buttonClasses = computed(() => [
  'inline-flex items-center justify-center gap-2 font-medium transition-colors cursor-pointer disabled:cursor-not-allowed',
  variantClasses[props.variant],
  sizeClasses[props.size],
])
</script>

<template>
  <button
    :type="props.type"
    :class="buttonClasses"
    :disabled="props.disabled || props.loading"
    :aria-busy="props.loading || undefined"
  >
    <span
      v-if="props.loading"
      class="size-4 animate-spin rounded-full border-2 border-current border-t-transparent"
      aria-hidden="true"
    />
    <slot />
  </button>
</template>
```

> **동적 클래스 작성 시 주의**
> Tailwind는 소스 코드를 정적 문자열로 스캔합니다. `` `bg-${color}-600` ``처럼 문자열을 조립하면 빌드에 CSS가 포함되지 않으므로, 반드시 `variantClasses`처럼 **완전한 클래스 이름**을 매핑해 두세요.

---

## 13.3 다크 모드 전환 Composable (`useTheme`)

`prefers-color-scheme` 미디어 쿼리를 존중하면서도 사용자가 직접 테마를 전환하고 `localStorage`에 저장하는 Composable 예제입니다.

```typescript
// src/composables/useTheme.ts
import { ref, watchEffect } from 'vue'

type Theme = 'light' | 'dark'
const STORAGE_KEY = 'vue-app-theme'

const initialTheme = (): Theme => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved === 'light' || saved === 'dark') return saved
  return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'
}

const theme = ref<Theme>(initialTheme())

export function useTheme() {
  watchEffect(() => {
    const root = document.documentElement
    root.classList.toggle('dark', theme.value === 'dark')
    localStorage.setItem(STORAGE_KEY, theme.value)
  })

  const toggleTheme = () => {
    theme.value = theme.value === 'light' ? 'dark' : 'light'
  }

  return { theme, toggleTheme }
}
```

---

## 13.4 웹 접근성(WCAG / WAI-ARIA) 실전 원칙

스크린 리더 사용자, 키보드 전용 사용자, 저시력 사용자를 배려하는 접근성은 선택이 아니라 품질의 기본입니다.

| WCAG 원칙 | 핵심 점검 항목 | Vue + Tailwind 실전 적용 |
| :--- | :--- | :--- |
| **인식의 용이성** | 텍스트 명도 대비 4.5:1 이상 | 본문 `text-slate-700` 이상, 아이콘 버튼에 `aria-label` |
| **운용의 용이성** | 모든 기능 키보드 조작 가능 | `<div @click>` 금지, `<button>` / `<a>` 사용, `Esc` 닫기 |
| **이해의 용이성** | 명확한 라벨과 에러 안내 | `<label for>`, `aria-invalid`, `role="alert"` |
| **견고성** | 시맨틱 마크업과 유효한 ARIA | `<main>`, `<nav>`, `aria-expanded`, `aria-live` |

### 스크린 리더 전용 텍스트 (`sr-only`)

아이콘만 있는 버튼은 시각적으로는 깔끔하지만 스크린 리더가 의미를 읽을 수 없습니다. Tailwind의 `sr-only` 또는 `aria-label`을 반드시 부여하세요.

```vue
<button
  type="button"
  class="p-2 rounded-lg text-slate-600 hover:bg-slate-100"
  aria-label="알림 설정 열기"
>
  <BellIcon class="size-5" aria-hidden="true" />
</button>
```

### 접근성을 갖춘 모달 다이얼로그 (`BaseModal.vue`)

모달은 **포커스 관리, `Esc` 키 닫기, `role="dialog"`, `aria-modal="true"`, 제목 연결(`aria-labelledby`)**을 모두 챙겨야 합니다. Vue 3.5의 `useId()`와 `useTemplateRef()`를 활용하면 고유 ID 충돌 없이 깔끔하게 구현할 수 있습니다.

```vue
<!-- src/components/ui/BaseModal.vue -->
<script setup lang="ts">
import { watch, onBeforeUnmount, useId, useTemplateRef, nextTick } from 'vue'

const props = defineProps<{
  open: boolean
  title: string
}>()

const emit = defineEmits<{
  close: []
}>()

const titleId = useId()
const panelRef = useTemplateRef<HTMLElement>('panel')
let lastFocusedElement: HTMLElement | null = null

const onKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Escape') {
    emit('close')
  }
}

watch(
  () => props.open,
  async (isOpen) => {
    if (isOpen) {
      lastFocusedElement = document.activeElement as HTMLElement | null
      document.addEventListener('keydown', onKeydown)
      document.body.style.overflow = 'hidden'
      await nextTick()
      panelRef.value?.focus()
    } else {
      document.removeEventListener('keydown', onKeydown)
      document.body.style.overflow = ''
      lastFocusedElement?.focus()
    }
  },
)

onBeforeUnmount(() => {
  document.removeEventListener('keydown', onKeydown)
  document.body.style.overflow = ''
})
</script>

<template>
  <Teleport to="body">
    <div
      v-if="props.open"
      class="fixed inset-0 z-50 flex items-center justify-center bg-black/50 p-4"
      @click.self="emit('close')"
    >
      <div
        ref="panel"
        role="dialog"
        aria-modal="true"
        :aria-labelledby="titleId"
        tabindex="-1"
        class="w-full max-w-lg rounded-xl bg-white p-6 shadow-xl outline-none dark:bg-slate-900 dark:text-slate-100"
      >
        <div class="flex items-center justify-between gap-4 border-b border-slate-200 pb-3 dark:border-slate-700">
          <h2 :id="titleId" class="text-lg font-semibold">{{ props.title }}</h2>
          <button
            type="button"
            class="rounded-md px-2 py-1 text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800"
            aria-label="모달 닫기"
            @click="emit('close')"
          >
            ✕
          </button>
        </div>

        <div class="py-4">
          <slot />
        </div>

        <div v-if="$slots.footer" class="flex justify-end gap-2 border-t border-slate-200 pt-3 dark:border-slate-700">
          <slot name="footer" />
        </div>
      </div>
    </div>
  </Teleport>
</template>
```

> **Tip: 더 강력한 헤드리스 접근성 컴포넌트가 필요하다면**
> 복잡한 Combobox, Select, Tooltip, Tabs, Focus Trap 등은 직접 구현하기보다 **Reka UI**(구 Radix Vue)나 **Headless UI** 같은 검증된 Unstyled + Accessible 라이브러리를 Tailwind CSS와 조합하는 것이 실무 표준입니다.

---

## 13.5 접근성 검증 도구와 체크리스트

- **eslint-plugin-vuejs-accessibility**: 템플릿 단계에서 누락된 `alt`, `label`, 키보드 이벤트 등을 정적 분석
- **브라우저 DevTools Accessibility Tree**: 실제 스크린 리더가 읽는 `role`과 `name` 확인
- **키보드 단독 테스트**: 마우스 없이 `Tab`, `Shift+Tab`, `Enter`, `Space`, `Esc`만으로 전체 플로우 완주 테스트

---

## 요약

- **Tailwind CSS v4**는 `@tailwindcss/vite` 플러그인과 CSS `@theme` 블록으로 설정 파일 없이 디자인 토큰을 관리합니다.
- 동적 클래스는 문자열 결합 대신 **완전한 클래스 이름 맵**으로 정의해야 빌드에 안전하게 포함됩니다.
- **웹 접근성**은 시맨틱 HTML(`button`, `nav`, `main`), 명확한 포커스 표시(`:focus-visible`), `aria-*` 속성, 키보드 조작 지원을 기본으로 설계합니다.
- Vue 3.5의 **`useId()`**와 **`useTemplateRef()`**는 모달, 폼 라벨 등 접근성 속성을 안전하게 연결하는 데 매우 유용합니다.

## 연습문제

1. `BaseButton.vue`에 `outline` 변형과 아이콘 전용(`iconOnly`) 모드를 추가하고, `iconOnly`일 때 `aria-label`이 없으면 개발 모드에서 `console.warn`을 출력하도록 개선해 보세요.
2. `useTheme`에 `'system'` 모드를 추가해 OS 테마 변경(`matchMedia.addEventListener('change', ...)`)을 실시간으로 반영하도록 구현해 보세요.
3. `BaseModal.vue` 내부에서 `Tab` 키가 모달 바깥으로 빠져나가지 않도록 간단한 **포커스 트랩(Focus Trap)** 로직을 추가해 보세요.

---

[◀ 이전: 12장. 폼 검증: VeeValidate와 Zod](ch12-폼검증_VeeValidate와Zod.md) | [📖 목차](00-목차.md) | [다음: 14장. 트랜지션과 애니메이션 ▶](ch14-트랜지션과애니메이션.md)
