# 12장. 폼 검증: VeeValidate와 Zod

[◀ 이전: 11장. 서버 상태 관리와 TanStack Query](ch11-서버상태관리와TanStackQuery.md) | [📖 목차](00-목차.md) | [다음: 13장. 스타일링: Tailwind CSS와 접근성 ▶](ch13-스타일링_TailwindCSS와접근성.md)

---

실무 프론트엔드에서 폼(Form)은 단순한 `v-model` 바인딩을 넘어 **복잡한 유효성 검증, 비동기 중복 확인, 조건부 필드, 동적 배열 필드, 서버 에러 매핑, 타입 안전성**까지 동시에 요구합니다. 이 장에서는 Vue 3 생태계의 대표 폼 라이브러리인 **VeeValidate v4**와 스키마 검증 라이브러리 **Zod**를 조합해 선언적이고 타입 안전한 폼 아키텍처를 구축하는 방법을 익힙니다.

---

## 12.1 왜 VeeValidate + Zod인가?

네이티브 HTML5 검증이나 수동 `ref` + `if` 문 방식은 필드가 5개를 넘어가면 유지보수가 급격히 어려워집니다. 특히 TypeScript 프로젝트에서는 **런타임 검증 규칙**과 **컴파일 타임 타입 정의**가 따로 놀기 쉽습니다.

| 접근 방식 | 타입 추론 | 동적 배열 필드 | 비동기 검증 | 검증 시점 제어 | 유지보수성 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 수동 `ref` + `if` | 수동 작성 | 번거로움 | 직접 구현 | 직접 구현 | 낮음 |
| HTML5 기본 속성 | 없음 | 불가 | 불가 | 브라우저 의존 | 낮음 |
| VeeValidate v4 (단독) | 제한적 | 우수 (`useFieldArray`) | 우수 | 우수 | 보통 |
| **VeeValidate v4 + Zod** | **자동 추론 (`z.infer`)** | **우수** | **우수 (`refine`)** | **우수** | **매우 높음** |

> **Single Source of Truth(단일 진실 공급원)**
> Zod 스키마를 한 번 정의하면 런타임 유효성 검사, TypeScript 요청 DTO 타입(`z.infer<typeof schema>`), 그리고 에러 메시지까지 모두 한 곳에서 파생됩니다. API 명세가 바뀌면 스키마 한 곳만 수정하면 됩니다.

### 패키지 설치

```bash
npm install vee-validate @vee-validate/zod zod
```

> **버전 참고**: `@vee-validate/zod`는 Zod v3(`^3.23.0`)와 호환성이 가장 널리 검증되어 있으며, 최신 `@vee-validate/zod`는 Zod v4 스키마도 점진적으로 지원합니다. 프로젝트의 `package.json`에서 `zod`와 `@vee-validate/zod` 메이저 버전을 맞춰 설치하세요.

---

## 12.2 Zod 스키마 설계 기초

Zod는 체이닝 메서드로 데이터 구조와 제약 조건을 선언합니다. 한국어 에러 메시지를 지정해 사용자에게 친절한 피드백을 제공할 수 있습니다.

```typescript
// src/schemas/auth.ts
import { z } from 'zod'

export const signUpSchema = z
  .object({
    name: z
      .string({ required_error: '이름을 입력해 주세요.' })
      .trim()
      .min(2, '이름은 2자 이상이어야 합니다.')
      .max(20, '이름은 20자 이하로 입력해 주세요.'),
    email: z
      .string({ required_error: '이메일을 입력해 주세요.' })
      .trim()
      .email('올바른 이메일 형식이 아닙니다.'),
    password: z
      .string({ required_error: '비밀번호를 입력해 주세요.' })
      .min(8, '비밀번호는 8자 이상이어야 합니다.')
      .regex(/[A-Z]/, '영문 대문자를 최소 1자 포함해야 합니다.')
      .regex(/[0-9]/, '숫자를 최소 1자 포함해야 합니다.'),
    passwordConfirm: z.string({ required_error: '비밀번호 확인을 입력해 주세요.' }),
    role: z.enum(['member', 'manager', 'admin'], {
      errorMap: () => ({ message: '유효한 역할을 선택해 주세요.' }),
    }),
    agreeTerms: z.literal(true, {
      errorMap: () => ({ message: '서비스 이용약관에 동의해 주세요.' }),
    }),
  })
  .refine((data) => data.password === data.passwordConfirm, {
    message: '비밀번호가 서로 일치하지 않습니다.',
    path: ['passwordConfirm'], // 에러가 귀속될 필드 지정
  })

export type SignUpFormValues = z.infer<typeof signUpSchema>
```

### 자주 쓰는 Zod 패턴 정리

| 패턴 | 예시 | 설명 |
| :--- | :--- | :--- |
| 문자열 전처리 | `z.string().trim().min(1)` | 공백만 입력된 값 차단 |
| 숫자 변환 | `z.coerce.number().int().min(1)` | `<input>`의 문자열 숫자를 숫자로 자동 파싱 |
| 선택적 빈 문자열 허용 | `z.string().url().or(z.literal(''))` | 선택 입력 URL 필드 처리 |
| 교차 필드 검증 | `.refine((d) => ..., { path: [...] })` | 비밀번호 확인, 시작일 <= 종료일 |
| 조건부 필수 검증 | `.superRefine((d, ctx) => ...)` | 여러 필드에 동적 에러 추가 |

> **주의**: `<input type="number">`나 `v-model`을 거친 값이 문자열 `"12"`로 들어올 수 있으므로, 숫자 필드는 `z.coerce.number()` 또는 VeeValidate의 `number` 변환을 활용해 타입 불일치를 방지하세요.

---

## 12.3 `useForm`과 `defineField` 핵심 패턴

VeeValidate v4.12+에서는 보일러플레이트를 크게 줄여 주는 `defineField` Composable을 제공합니다. Vue 3.5 `<script setup lang="ts">` 환경에서 가장 권장되는 방식입니다.

### 회원가입 폼 실전 구현

```vue
<!-- src/components/SignUpForm.vue -->
<script setup lang="ts">
import { useForm } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { signUpSchema, type SignUpFormValues } from '@/schemas/auth'

const emit = defineEmits<{
  submitted: [payload: SignUpFormValues]
}>()

const {
  handleSubmit,
  defineField,
  errors,
  meta,
  isSubmitting,
  resetForm,
  setFieldError,
} = useForm({
  validationSchema: toTypedSchema(signUpSchema),
  initialValues: {
    name: '',
    email: '',
    password: '',
    passwordConfirm: '',
    role: 'member',
    agreeTerms: undefined,
  },
})

// blur 시점까지 에러 표시를 미뤄 공격적(aggressive) 검증 피로도를 낮춤
const [name, nameAttrs] = defineField('name', {
  validateOnModelUpdate: false,
})
const [email, emailAttrs] = defineField('email', {
  validateOnModelUpdate: false,
})
const [password, passwordAttrs] = defineField('password')
const [passwordConfirm, passwordConfirmAttrs] = defineField('passwordConfirm')
const [role, roleAttrs] = defineField('role')
const [agreeTerms, agreeTermsAttrs] = defineField('agreeTerms')

const onSubmit = handleSubmit(
  async (values) => {
    try {
      // 실제 API 호출 시뮬레이션
      await new Promise((resolve) => setTimeout(resolve, 600))
      if (values.email === 'taken@example.com') {
        setFieldError('email', '이미 사용 중인 이메일입니다.')
        return
      }
      emit('submitted', values)
      resetForm()
    } catch {
      setFieldError('email', '회원가입 요청 처리 중 오류가 발생했습니다.')
    }
  },
  ({ errors: invalidErrors }) => {
    console.warn('검증 실패 필드:', Object.keys(invalidErrors))
  },
)
</script>

<template>
  <form @submit="onSubmit" novalidate class="space-y-4 max-w-md">
    <div>
      <label for="name" class="block text-sm font-medium">이름</label>
      <input
        id="name"
        v-model="name"
        v-bind="nameAttrs"
        type="text"
        :aria-invalid="Boolean(errors.name)"
        :aria-describedby="errors.name ? 'name-error' : undefined"
      />
      <p v-if="errors.name" id="name-error" role="alert" class="text-sm text-red-600">
        {{ errors.name }}
      </p>
    </div>

    <div>
      <label for="email" class="block text-sm font-medium">이메일</label>
      <input
        id="email"
        v-model="email"
        v-bind="emailAttrs"
        type="email"
        autocomplete="email"
        :aria-invalid="Boolean(errors.email)"
      />
      <p v-if="errors.email" role="alert" class="text-sm text-red-600">
        {{ errors.email }}
      </p>
    </div>

    <div>
      <label for="password" class="block text-sm font-medium">비밀번호</label>
      <input
        id="password"
        v-model="password"
        v-bind="passwordAttrs"
        type="password"
        autocomplete="new-password"
      />
      <p v-if="errors.password" role="alert" class="text-sm text-red-600">
        {{ errors.password }}
      </p>
    </div>

    <div>
      <label for="passwordConfirm" class="block text-sm font-medium">비밀번호 확인</label>
      <input
        id="passwordConfirm"
        v-model="passwordConfirm"
        v-bind="passwordConfirmAttrs"
        type="password"
        autocomplete="new-password"
      />
      <p v-if="errors.passwordConfirm" role="alert" class="text-sm text-red-600">
        {{ errors.passwordConfirm }}
      </p>
    </div>

    <div>
      <label for="role" class="block text-sm font-medium">역할</label>
      <select id="role" v-model="role" v-bind="roleAttrs">
        <option value="member">일반 멤버</option>
        <option value="manager">매니저</option>
        <option value="admin">관리자</option>
      </select>
      <p v-if="errors.role" role="alert" class="text-sm text-red-600">
        {{ errors.role }}
      </p>
    </div>

    <label class="flex items-center gap-2">
      <input v-model="agreeTerms" v-bind="agreeTermsAttrs" type="checkbox" :value="true" />
      <span>이용약관에 동의합니다.</span>
    </label>
    <p v-if="errors.agreeTerms" role="alert" class="text-sm text-red-600">
      {{ errors.agreeTerms }}
    </p>

    <div class="flex gap-2">
      <button type="submit" :disabled="isSubmitting || !meta.dirty">
        {{ isSubmitting ? '가입 처리 중...' : '회원가입' }}
      </button>
      <button type="button" @click="resetForm()">초기화</button>
    </div>
  </form>
</template>
```

> **왜 `novalidate`를 붙이나요?**
> `<form novalidate>`를 선언하면 브라우저 기본 말풍선 검증 UI가 VeeValidate의 커스텀 에러 메시지를 가로채는 현상을 막을 수 있습니다.

### `defineField`의 검증 트리거 전략

사용자 경험(UX)을 높이는 대표적인 전략은 **"첫 제출 또는 `blur` 전까지는 조용히, 에러가 생긴 뒤에는 입력 즉시 재검증(eager)"**입니다.

```typescript
const [email, emailAttrs] = defineField('email', {
  validateOnModelUpdate: false,
  validateOnBlur: true,
  validateOnChange: true,
  props: (state) => ({
    'data-touched': state.touched,
    'data-valid': state.valid,
  }),
})
```

---

## 12.4 동적 배열 필드 (`useFieldArray`)와 조건부 검증

할 일 목록, 주문 품목, 프로젝트 팀원 초대처럼 개수가 가변적인 폼은 `useFieldArray`로 깔끔하게 관리할 수 있습니다.

```typescript
// src/schemas/project.ts
import { z } from 'zod'

export const projectInviteSchema = z
  .object({
    projectName: z.string().trim().min(2, '프로젝트 이름은 2자 이상이어야 합니다.'),
    isPublic: z.boolean(),
    accessCode: z.string().optional(),
    members: z
      .array(
        z.object({
          email: z.string().email('유효한 이메일을 입력해 주세요.'),
          role: z.enum(['viewer', 'editor']),
        }),
      )
      .min(1, '최소 1명의 멤버를 추가해 주세요.')
      .max(5, '최대 5명까지 초대할 수 있습니다.'),
  })
  .superRefine((data, ctx) => {
    if (!data.isPublic && (!data.accessCode || data.accessCode.trim().length < 4)) {
      ctx.addIssue({
        code: z.ZodIssueCode.custom,
        path: ['accessCode'],
        message: '비공개 프로젝트는 4자 이상의 접근 코드가 필요합니다.',
      })
    }
  })

export type ProjectInviteValues = z.infer<typeof projectInviteSchema>
```

```vue
<!-- src/components/ProjectInviteForm.vue -->
<script setup lang="ts">
import { useForm, useFieldArray, Field } from 'vee-validate'
import { toTypedSchema } from '@vee-validate/zod'
import { projectInviteSchema } from '@/schemas/project'

const { handleSubmit, errors, values, defineField } = useForm({
  validationSchema: toTypedSchema(projectInviteSchema),
  initialValues: {
    projectName: '',
    isPublic: true,
    accessCode: '',
    members: [{ email: '', role: 'viewer' as const }],
  },
})

const [projectName, projectNameAttrs] = defineField('projectName')
const [isPublic, isPublicAttrs] = defineField('isPublic')
const [accessCode, accessCodeAttrs] = defineField('accessCode')

const { fields, push, remove } = useFieldArray<{ email: string; role: 'viewer' | 'editor' }>('members')

const onSubmit = handleSubmit((payload) => {
  console.log('전송할 프로젝트 초대 데이터:', payload)
})
</script>

<template>
  <form @submit="onSubmit" novalidate class="space-y-4">
    <div>
      <label for="projectName">프로젝트 이름</label>
      <input id="projectName" v-model="projectName" v-bind="projectNameAttrs" type="text" />
      <p v-if="errors.projectName">{{ errors.projectName }}</p>
    </div>

    <label>
      <input v-model="isPublic" v-bind="isPublicAttrs" type="checkbox" />
      공개 프로젝트로 설정
    </label>

    <div v-if="!values.isPublic">
      <label for="accessCode">접근 코드</label>
      <input id="accessCode" v-model="accessCode" v-bind="accessCodeAttrs" type="text" />
      <p v-if="errors.accessCode">{{ errors.accessCode }}</p>
    </div>

    <fieldset>
      <legend>초대 멤버 ({{ fields.length }}/5)</legend>
      <div v-for="(field, idx) in fields" :key="field.key" class="flex gap-2 items-center">
        <Field :name="`members[${idx}].email`" type="email" placeholder="user@example.com" />
        <Field :name="`members[${idx}].role`" as="select">
          <option value="viewer">뷰어</option>
          <option value="editor">편집자</option>
        </Field>
        <button type="button" :disabled="fields.length === 1" @click="remove(idx)">삭제</button>
        <p v-if="errors[`members[${idx}].email`]">{{ errors[`members[${idx}].email`] }}</p>
      </div>
      <button
        type="button"
        :disabled="fields.length >= 5"
        @click="push({ email: '', role: 'viewer' })"
      >
        + 멤버 추가
      </button>
      <p v-if="errors.members">{{ errors.members }}</p>
    </fieldset>

    <button type="submit">초대 전송</button>
  </form>
</template>
```

> **핵심 팁**: `v-for`의 `:key`에는 인덱스 `idx`가 아니라 반드시 **`field.key`**를 사용하세요. 중간 항목을 삭제할 때 Vue가 DOM 상태와 입력값을 잘못 재사용하는 버그를 방지합니다.

---

## 12.5 서버 에러 매핑과 재사용 입력 컴포넌트

백엔드에서 `{ fieldErrors: { email: '중복된 이메일입니다.', name: '금지어 포함' } }` 형태로 응답할 때 `setErrors`로 한 번에 폼 필드에 반영할 수 있습니다.

```typescript
// src/composables/useServerFormErrors.ts
import type { GenericObject } from 'vee-validate'

interface ApiValidationError {
  fieldErrors?: Record<string, string>
  message?: string
}

export function applyServerErrors(
  error: unknown,
  setErrors: (fields: Partial<GenericObject>) => void,
): string {
  const apiError = error as ApiValidationError | undefined
  if (apiError?.fieldErrors) {
    setErrors(apiError.fieldErrors)
  }
  return apiError?.message ?? '요청을 처리하는 중 오류가 발생했습니다.'
}
```

### 자주 하는 실수와 해결책

1. **`toTypedSchema`로 감싸지 않고 Zod 스키마를 직접 넘김**: VeeValidate는 자체 스키마 인터페이스를 기대하므로 반드시 `toTypedSchema(schema)`로 변환해야 합니다.
2. **체크박스 그룹이나 단일 체크박스의 타입 불일치**: 단일 동의 체크박스는 `initialValues`를 `false` 또는 `undefined`로 두고 Zod에서 `z.literal(true)`로 검증해야 초기 상태에서 불필요한 타입 에러가 나지 않습니다.
3. **비동기 `refine`의 과도한 API 호출**: 이메일 중복 검사처럼 네트워크 요청을 수반하는 규칙은 `validateOnModelUpdate: false`로 설정하거나 디바운스를 적용해 불필요한 트래픽을 줄이세요.

---

## 요약

- **VeeValidate v4 + Zod** 조합은 런타임 검증과 TypeScript 타입 추론을 단일 스키마(`z.infer`)로 통합합니다.
- **`defineField`**는 `v-model`과 접근성/검증 이벤트 속성(`attrs`)을 간결하게 바인딩하는 최신 Vue 3.5+ 권장 API입니다.
- **교차/조건부 검증**은 `.refine()`과 `.superRefine()`으로 선언하며 `path`로 에러 대상 필드를 정확히 지정합니다.
- **동적 배열 폼**은 `useFieldArray`와 고유 `field.key`를 사용해 삭제·추가 시 상태 꼬임을 방지합니다.
- 서버 검증 실패 응답은 `setFieldError` 또는 `setErrors`로 클라이언트 에러 UI와 일관되게 연동합니다.

## 연습문제

1. `signUpSchema`에 선택 입력 필드 `phone`을 추가하고, 빈 문자열이거나 `010-0000-0000` 형식일 때만 통과하도록 Zod 규칙을 작성해 보세요.
2. `ProjectInviteForm.vue`에서 중복된 멤버 이메일이 입력되면 `superRefine`으로 `"이미 목록에 추가된 이메일입니다."` 에러를 표시하도록 확장해 보세요.
3. `defineField`의 `validateOnModelUpdate`를 동적으로 제어하여, 필드가 한 번 제출(submit)된 이후에만 실시간 검증되도록 개선해 보세요.

---

[◀ 이전: 11장. 서버 상태 관리와 TanStack Query](ch11-서버상태관리와TanStackQuery.md) | [📖 목차](00-목차.md) | [다음: 13장. 스타일링: Tailwind CSS와 접근성 ▶](ch13-스타일링_TailwindCSS와접근성.md)
