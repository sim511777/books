# 14장. 폼과 검증 - RHF와 Zod

[◀ 이전: 13장. 라우팅 - React Router](ch13-라우팅_ReactRouter.md) | [📖 목차](00-목차.md) | [다음: 15장. 스타일링과 접근성 ▶](ch15-스타일링과접근성.md)

---

## 학습 목표

- 제어 컴포넌트 방식 폼의 한계를 이해하고 React Hook Form(RHF)의 비제어 기반 성능 이점을 설명할 수 있다.
- Zod 스키마로 런타임 검증 규칙과 TypeScript 타입(`z.infer`)을 단일 진실의 원천으로 통합할 수 있다.
- `@hookform/resolvers/zod`로 복잡한 교차 필드 검증(비밀번호 확인 등)을 구현할 수 있다.
- `aria-invalid`, `aria-describedby`, `role="alert"`를 연결해 스크린 리더 친화적인 에러 메시지를 제공할 수 있다.
- React 19의 Form Actions 및 `useActionState`와 RHF + Zod의 장단점을 비교해 상황에 맞는 도구를 선택할 수 있다.

---

## 14.1 왜 React Hook Form + Zod인가?

입력 필드가 10~20개에 달하는 실무 폼을 `useState`만으로 관리하면 매 키 입력마다 폼 전체가 리렌더링된다. 또한 검증 로직과 TypeScript 인터페이스를 따로 작성하면 정책이 바뀔 때마다 두 곳을 동시에 수정해야 하는 불일치가 생긴다.

- **React Hook Form(RHF)**: DOM `ref` 기반의 비제어(uncontrolled) 방식을 기본으로 채택해, 사용자가 타이핑할 때 불필요한 컴포넌트 리렌더링을 최소화한다.
- **Zod**: 스키마 선언 한 번으로 **런타임 데이터 검증**과 **정적 TypeScript 타입 추론(`z.infer`)**을 동시에 해결한다.

```bash
npm install react-hook-form zod @hookform/resolvers
```

---

## 14.2 Zod 스키마와 타입 추론

회원가입 폼을 예로 들어 스키마를 먼저 정의한다.

```ts
// src/schemas/signupSchema.ts
import { z } from 'zod';

export const signupSchema = z
  .object({
    name: z
      .string()
      .trim()
      .min(2, '이름은 2자 이상 입력해주세요.')
      .max(30, '이름은 30자 이하로 입력해주세요.'),
    email: z
      .string()
      .trim()
      .email('올바른 이메일 형식이 아닙니다.'),
    password: z
      .string()
      .min(8, '비밀번호는 8자 이상이어야 합니다.')
      .regex(/[A-Za-z]/, '영문자를 최소 1자 이상 포함해주세요.')
      .regex(/[0-9]/, '숫자를 최소 1자 이상 포함해주세요.'),
    confirmPassword: z.string(),
    role: z.enum(['developer', 'designer', 'pm']),
    agreeTerms: z.literal(true, {
      errorMap: () => ({ message: '이용약관에 동의해야 가입할 수 있습니다.' }),
    }),
  })
  .refine((data) => data.password === data.confirmPassword, {
    path: ['confirmPassword'],
    message: '비밀번호가 일치하지 않습니다.',
  });

// 별도 interface를 중복 작성하지 않고 스키마에서 타입 자동 추론
export type SignupFormValues = z.infer<typeof signupSchema>;
```

### `z.infer`의 핵심 장점

- 스키마에 필드를 추가하거나 `enum` 값을 바꾸면 즉시 폼 컴포넌트와 API 호출부에서 TypeScript 컴파일 에러로 누락을 잡아준다.
- `.refine()`의 `path: ['confirmPassword']` 덕분에 교차 필드 에러도 정확히 해당 입력 필드 아래에 매핑된다.

> **참고**: `z.literal(true)`처럼 체크박스 기본값이 `false`인 필드는 `useForm`의 `defaultValues`에서 타입 충돌이 날 수 있다. 이때는 `z.boolean().refine((v) => v === true, { message: '...' })`로 선언하면 `defaultValues: { agreeTerms: false }`를 자연스럽게 허용한다.

---

## 14.3 접근성을 갖춘 RHF + Zod 회원가입 폼

에러 메시지는 단순히 빨간 글씨로만 표시하면 스크린 리더 사용자가 어떤 입력란에서 오류가 났는지 알 수 없다. 모든 입력 요소에 다음 3가지 접근성 연결을 적용한다.

1. `<label htmlFor="...">`와 입력 요소의 `id` 연결
2. 오류 시 `aria-invalid={Boolean(error)}` 지정
3. 오류 메시지 요소에 고유 `id`를 부여하고 `aria-describedby`로 연결 (오류 컨테이너에는 `role="alert"`)

```tsx
// src/components/SignupForm.tsx
import { useId } from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { type SignupFormValues, signupSchema } from '../schemas/signupSchema';

interface SignupFormProps {
  onSuccess: (values: SignupFormValues) => Promise<void>;
}

export function SignupForm({ onSuccess }: SignupFormProps) {
  const formId = useId();
  const {
    register,
    handleSubmit,
    setError,
    reset,
    formState: { errors, isSubmitting },
  } = useForm<SignupFormValues>({
    resolver: zodResolver(signupSchema),
    mode: 'onBlur', // 초기 입력 중 과도한 에러 표시 방지
    reValidateMode: 'onChange', // 한번 틀린 뒤에는 수정 즉시 피드백
    defaultValues: {
      name: '',
      email: '',
      password: '',
      confirmPassword: '',
      role: 'developer',
      agreeTerms: true,
    },
  });

  const onSubmit = async (values: SignupFormValues) => {
    try {
      await onSuccess(values);
      reset();
    } catch (err) {
      const message =
        err instanceof Error ? err.message : '가입 처리 중 오류가 발생했습니다.';
      // 서버 에러를 폼 루트 에러로 연결
      setError('root.serverError', { type: 'server', message });
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      {errors.root?.serverError && (
        <div role="alert" className="form-banner-error">
          {errors.root.serverError.message}
        </div>
      )}

      <div>
        <label htmlFor={`${formId}-name`}>이름</label>
        <input
          id={`${formId}-name`}
          type="text"
          autoComplete="name"
          aria-invalid={Boolean(errors.name)}
          aria-describedby={errors.name ? `${formId}-name-error` : undefined}
          {...register('name')}
        />
        {errors.name && (
          <p id={`${formId}-name-error`} role="alert" className="field-error">
            {errors.name.message}
          </p>
        )}
      </div>

      <div>
        <label htmlFor={`${formId}-email`}>이메일</label>
        <input
          id={`${formId}-email`}
          type="email"
          autoComplete="email"
          aria-invalid={Boolean(errors.email)}
          aria-describedby={errors.email ? `${formId}-email-error` : undefined}
          {...register('email')}
        />
        {errors.email && (
          <p id={`${formId}-email-error`} role="alert" className="field-error">
            {errors.email.message}
          </p>
        )}
      </div>

      <div>
        <label htmlFor={`${formId}-password`}>비밀번호</label>
        <input
          id={`${formId}-password`}
          type="password"
          autoComplete="new-password"
          aria-invalid={Boolean(errors.password)}
          aria-describedby={errors.password ? `${formId}-password-error` : undefined}
          {...register('password')}
        />
        {errors.password && (
          <p id={`${formId}-password-error`} role="alert" className="field-error">
            {errors.password.message}
          </p>
        )}
      </div>

      <div>
        <label htmlFor={`${formId}-confirm`}>비밀번호 확인</label>
        <input
          id={`${formId}-confirm`}
          type="password"
          autoComplete="new-password"
          aria-invalid={Boolean(errors.confirmPassword)}
          aria-describedby={
            errors.confirmPassword ? `${formId}-confirm-error` : undefined
          }
          {...register('confirmPassword')}
        />
        {errors.confirmPassword && (
          <p id={`${formId}-confirm-error`} role="alert" className="field-error">
            {errors.confirmPassword.message}
          </p>
        )}
      </div>

      <div>
        <label htmlFor={`${formId}-role`}>직군</label>
        <select id={`${formId}-role`} {...register('role')}>
          <option value="developer">개발자</option>
          <option value="designer">디자이너</option>
          <option value="pm">프로덕트 매니저</option>
        </select>
      </div>

      <div>
        <label htmlFor={`${formId}-agree`}>
          <input
            id={`${formId}-agree`}
            type="checkbox"
            aria-invalid={Boolean(errors.agreeTerms)}
            aria-describedby={errors.agreeTerms ? `${formId}-agree-error` : undefined}
            {...register('agreeTerms')}
          />
          이용약관에 동의합니다.
        </label>
        {errors.agreeTerms && (
          <p id={`${formId}-agree-error`} role="alert" className="field-error">
            {errors.agreeTerms.message}
          </p>
        )}
      </div>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? '가입 처리 중...' : '회원가입'}
      </button>
    </form>
  );
}
```

> **Tip**: `<form noValidate>`를 지정하면 브라우저 기본 검증 팝업이 디자인·접근성 일관성을 깨는 것을 막고, Zod 에러 메시지로 일관되게 안내할 수 있다.

---

## 14.4 React 19 Form Actions & `useActionState`와의 비교

React 19에서는 `<form action={fn}>`과 `useActionState` 훅이 정식 도입되어 별도 라이브러리 없이도 비동기 폼 제출과 pending 상태를 간단하게 다룰 수 있게 되었다.

```tsx
// src/components/ContactFormReact19.tsx
import { useActionState } from 'react';
import { z } from 'zod';

const contactSchema = z.object({
  email: z.string().email('올바른 이메일을 입력해주세요.'),
  message: z.string().min(10, '문의 내용은 10자 이상 입력해주세요.'),
});

interface ActionState {
  success: boolean;
  error?: string;
}

async function submitContact(
  _prevState: ActionState,
  formData: FormData
): Promise<ActionState> {
  const parsed = contactSchema.safeParse({
    email: formData.get('email'),
    message: formData.get('message'),
  });

  if (!parsed.success) {
    return {
      success: false,
      error: parsed.error.issues[0]?.message ?? '입력값을 확인해주세요.',
    };
  }

  await fetch('/api/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(parsed.data),
  });

  return { success: true };
}

export function ContactFormReact19() {
  const [state, formAction, isPending] = useActionState(submitContact, {
    success: false,
  });

  return (
    <form action={formAction} noValidate>
      <label htmlFor="contact-email">이메일</label>
      <input id="contact-email" name="email" type="email" />

      <label htmlFor="contact-message">문의 내용</label>
      <textarea id="contact-message" name="message" rows={4} />

      {state.error && <p role="alert">{state.error}</p>}
      {state.success && <p role="status">문의가 접수되었습니다.</p>}

      <button type="submit" disabled={isPending}>
        {isPending ? '전송 중...' : '문의 보내기'}
      </button>
    </form>
  );
}
```

### RHF + Zod vs React 19 `useActionState` 선택 기준

| 비교 항목 | React Hook Form + Zod | React 19 Form Actions + `useActionState` |
| --- | --- | --- |
| 번들 크기 | 추가 의존성 필요 (RHF + Zod) | React 내장 (추가 0KB) |
| 실시간/필드별 검증 UX | `onBlur` / `onChange` 정교한 제어 | 제출 시점 중심 검증에 최적화 |
| 동적 배열 필드(`useFieldArray`) | 매우 강력함 | 직접 상태/키 관리 필요 |
| 다단계 마법사·조건부 표시 | `watch`, `trigger`로 손쉽게 구현 | 직접 구현 필요 |
| 서버 컴포넌트(RSC) 연동 | 클라이언트 전용 | Server Actions와 자연스럽게 결합 |
| 추천 사용처 | 회원가입, 결제, 어드민 설정 등 복잡한 폼 | 검색, 뉴스레터, 단순 문의 폼, RSC 앱 |

실무에서는 **복잡한 클라이언트 폼에는 RHF + Zod**, **간단한 제출 폼이나 서버 액션 기반 앱에는 React 19 `useActionState` (+ Zod `safeParse`)**를 선택하는 하이브리드 전략이 가장 합리적이다.

---

## 14.5 흔한 실수와 모범 사례

### 피해야 할 안티패턴

1. **전역 `watch()` 남용**: `const all = watch()`를 폼 최상단에서 호출하면 매 입력마다 전체 폼이 리렌더링되어 RHF의 비제어 장점이 사라진다. 특정 필드만 구독하려면 `watch('role')` 또는 `useWatch`를 사용한다.
2. **숫자 입력에서 `valueAsNumber` 누락**: HTML `<input type="number">`의 기본 값은 문자열(`"42"`)이다. `register('age', { valueAsNumber: true })` 또는 Zod `z.coerce.number()`를 사용해야 한다.
3. **클라이언트 검증만 믿기**: 브라우저 검증은 UX를 위한 것이며, 서버에서도 동일한 Zod 스키마(또는 서버 검증기)로 재검증해야 한다.
4. **에러 시 포커스 미이동**: 긴 폼에서 제출 실패 시 사용자가 어디가 틀렸는지 모를 수 있다. RHF는 기본으로 `shouldFocusError: true`를 제공하므로, 커스텀 입력 컴포넌트에는 반드시 `ref`를 전달한다.

---

## 요약

- React Hook Form은 비제어 `ref` 기반으로 리렌더링을 줄이고, Zod는 런타임 검증과 `z.infer` 정적 타입을 통합한다.
- 모든 입력 요소는 `label`–`id`, `aria-invalid`, `aria-describedby`–`role="alert"`를 연결해 접근성을 보장한다.
- `mode: 'onBlur'`와 `reValidateMode: 'onChange'` 조합은 사용자에게 가장 쾌적한 검증 피드백을 제공한다.
- 간단한 제출 폼이나 Server Actions 환경에서는 React 19 `useActionState`가 훌륭한 대안이며, 복잡하고 동적인 폼에는 RHF + Zod가 유리하다.

---

## 연습문제

1. **체크박스 타입 안전성 개선**: `signupSchema`의 `agreeTerms`를 `z.boolean().refine((v) => v, { message: '...' })`로 리팩토링하고, `defaultValues.agreeTerms`를 `false`로 설정해도 타입 에러 없이 동작하는지 확인하라.
2. **동적 필드 배열(`useFieldArray`)**: 경력 사항(회사명, 시작 연도, 종료 연도)을 자유롭게 추가·삭제할 수 있는 폼을 `useFieldArray`와 Zod `z.array(...)`로 구현하고, 종료 연도가 시작 연도보다 이르면 에러를 표시하라.
3. **재사용 `FormField` 컴포넌트**: `id`, `label`, `error`를 받아 `aria-invalid`, `aria-describedby`, `role="alert"` 연결을 자동화하는 접근성 친화적 `<FormField>` 래퍼 컴포넌트를 설계하라.
4. **아키텍처 비교**: 현재 기획 중인 서비스의 폼 3가지(검색바, 비밀번호 변경, 상품 등록 마법사)를 골라 각각 RHF + Zod와 React 19 `useActionState` 중 무엇이 적합한지 근거와 함께 작성하라.

---

[◀ 이전: 13장. 라우팅 - React Router](ch13-라우팅_ReactRouter.md) | [📖 목차](00-목차.md) | [다음: 15장. 스타일링과 접근성 ▶](ch15-스타일링과접근성.md)
