# 9장. 속성 기반 테스트(Property-Based Testing)

[◀ 이전: 8장. 예외·에러와 비동기 코드 테스트](ch08-예외_에러와비동기코드테스트.md) | [📖 목차](00-목차.md) | [다음: 10장. Python pytest 실전 ▶](ch10-Python_pytest실전.md)

---

예제 기반 테스트(Example-Based Testing)는 개발자가 떠올린 입력 사례 몇 개를 검증한다. 하지만 빈 문자열, 서로게이트 쌍이 섞인 유니코드, 정수 오버플로 경계, 중복 키가 있는 리스트처럼 사람이 미처 상상하지 못한 엣지 케이스는 예제 목록에서 자주 빠진다. **속성 기반 테스트(Property-Based Testing, PBT)**는 구체적인 입출력 쌍 대신 **모든 유효한 입력에서 항상 성립해야 하는 불변식(Property)**을 선언하고, 테스트 라이브러리가 수백~수천 개의 무작위 입력을 생성해 그 성질을 깨뜨리는 반례(Counterexample)를 자동으로 찾아낸다. 이 장에서는 PBT의 원리와 대표적인 속성 패턴, 축소(Shrinking) 메커니즘, 그리고 Python의 `Hypothesis`를 활용한 실전 예제를 다룬다.

## 9.1 예제 기반 테스트의 한계와 PBT의 사고방식

정렬 함수 `my_sort(xs)`를 테스트한다고 가정해 보자.

- **예제 기반 테스트**: `my_sort([3, 1, 2]) == [1, 2, 3]`처럼 입력과 기대 출력을 직접 나열한다.
- **속성 기반 테스트**: "임의의 정수 리스트 `xs`에 대해 다음 성질이 항상 참이다"라고 선언한다.
  1. **길이 보존**: `len(my_sort(xs)) == len(xs)`
  2. **순서 불변식**: 인접한 모든 원소에 대해 `result[i] <= result[i + 1]`
  3. **다중 집합 보존**: `Counter(my_sort(xs)) == Counter(xs)`
  4. **멱등성(Idempotence)**: `my_sort(my_sort(xs)) == my_sort(xs)`

| 비교 항목 | 예제 기반 테스트 | 속성 기반 테스트 |
| :--- | :--- | :--- |
| 검증 대상 | 개발자가 직접 고른 특정 사례 | 입력 공간 전체에 대한 불변 속성 |
| 문서화 효과 | 구체적 요구사항 시나리오 전달에 강함 | 수학적·도메인 규칙 명세에 강함 |
| 엣지 케이스 발견 | 개발자의 경험과 상상력에 의존 | 생성기가 자동으로 기묘한 입력 탐색 |
| 실패 시 출력 | 특정 입력에서의 AssertionError | **축소(Shrink)된 최소 반례** 제시 |
| 실행 속도 | 매우 빠름(밀리초) | 수백 회 반복으로 상대적으로 느림 |

> [!NOTE]
> PBT는 예제 기반 테스트를 **대체**하지 않고 **보완**한다. 핵심 비즈니스 시나리오는 읽기 쉬운 예제 테스트로 두고, 파서·직렬화기·알고리즘·할인 계산·데이터 변환처럼 입력 공간이 넓은 모듈에 PBT를 결합할 때 효과가 극대화된다.

## 9.2 축소(Shrinking)의 원리

무작위 테스트가 실패했을 때 길이 83짜리 복잡한 문자열이나 `[-928374, 18273, 0, -55, ...]` 같은 거대한 리스트만 던져준다면 디버깅이 매우 고통스럽다. PBT 라이브러리의 핵심 강점은 **축소(Shrinking)** 알고리즘에 있다.

```mermaid
flowchart LR
    A["무작위 입력 생성<br/>[-948, 0, 77, -12, 501]"] --> B["속성 위반 발견!"]
    B --> C["원소 제거 / 크기 축소<br/>[-948, -12]"]
    C --> D["계속 재검증"]
    D --> E["최소 반례 도출<br/>[0, -1]"]
```

실패가 발견되면 `Hypothesis`(또는 QuickCheck 계열 라이브러리)는 입력의 크기를 줄이거나 원소를 0, 빈 문자열, 단순한 ASCII 문자로 바꾸어가며 **여전히 실패를 재현하는 가장 작고 단순한 입력**을 찾아 보고한다.

## 9.3 실전에서 바로 쓰는 6가지 속성 패턴

"기대 출력을 모르면 어떻게 단언하나?"라는 질문이 PBT를 처음 접할 때 가장 많이 나온다. 실제로는 다음 6가지 패턴만 알아도 대부분의 도메인에 적용할 수 있다.

| 속성 패턴 | 설명 | 대표 예시 |
| :--- | :--- | :--- |
| **왕복(Round-trip)** | 인코딩 후 디코딩하면 원본과 같아야 한다 | `decode(encode(x)) == x`, JSON/Base64/압축 |
| **불변식(Invariant)** | 연산 전후로 반드시 유지되는 제약 조건 | 정렬 후 길이 동일, 계좌 이체 시 총액 합계 보존 |
| **멱등성(Idempotence)** | 한 번 적용하나 두 번 적용하나 결과가 같다 | `normalize(normalize(s)) == normalize(s)` |
| **오라클(Oracle / Differential)** | 느리지만 단순하고 확실한 기준 구현과 비교 | 최적화 검색 알고리즘 vs 전체 선형 탐색 |
| **가환·결합 법칙(Algebraic)** | 연산 순서나 묶음을 바꿔도 결과가 같다 | 가격 합산 순서, 필터 조합 |
| **예외 부재(No-crash)** | 유효한 입력에 예상치 못한 예외가 나지 않는다 | 파서에 임의의 UTF-8 바이트 전달 시 지정 예외만 허용 |

## 9.4 Python `Hypothesis` 실전

`Hypothesis`는 Python 생태계에서 가장 성숙한 PBT 라이브러리이며 `pytest`와 자연스럽게 통합된다.

```bash
pip install hypothesis pytest
```

### 예제 1: 왕복(Round-trip) 속성으로 런렝스 인코딩(RLE) 검증

간단한 문자열 압축기 `rle_encode` / `rle_decode`를 작성하고, 실제로 흔히 저지르는 버그(숫자가 포함된 문자열 처리 실패)를 Hypothesis가 어떻게 잡아내는지 보자.

```python
# rle.py
def rle_encode(text: str) -> str:
    if not text:
        return ""
    result: list[str] = []
    prev = text[0]
    count = 1
    for ch in text[1:]:
        if ch == prev:
            count += 1
        else:
            result.append(f"{prev}{count}")
            prev = ch
            count = 1
    result.append(f"{prev}{count}")
    return "".join(result)


def rle_decode(encoded: str) -> str:
    result: list[str] = []
    i = 0
    while i < len(encoded):
        ch = encoded[i]
        i += 1
        num_start = i
        while i < len(encoded) and encoded[i].isdigit():
            i += 1
        count = int(encoded[num_start:i])
        result.append(ch * count)
    return "".join(result)
```

```python
# test_rle.py
from hypothesis import given, strategies as st
from rle import rle_decode, rle_encode


@given(st.text())
def test_rle_round_trip(text: str):
    assert rle_decode(rle_encode(text)) == text
```

`pytest`를 실행하면 Hypothesis가 **최소 반례**인 `'01'`처럼 두 번째 위치에 숫자가 오는 가장 짧은 문자열을 단번에 찾아낸다!

```text
$ pytest test_rle.py
...
Falsifying example: test_rle_round_trip(
    text='01',
)
AssertionError: assert '000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000' == '01'
```

원인은 명확하다. `rle_encode("01")`이 `"0111"`이 되는데, `rle_decode`는 첫 문자 `'0'` 뒤에 이어지는 모든 숫자(`"111"`)를 개수로 해석해 버리기 때문이다. 구분자나 이스케이프 없는 포맷 자체가 모호하다. 이처럼 Hypothesis는 개발자가 "알파벳만 들어오겠지"라고 무의식중에 가정한 입력을 즉시 폭로한다.

실전에서는 도메인 제약을 `st.text(alphabet=...)`로 명시하거나, 인코딩 포맷 자체를 이스케이프 가능하도록 개선하면 된다.

```python
import string
from hypothesis import given, strategies as st

ALPHA_TEXT = st.text(alphabet=string.ascii_letters)


@given(ALPHA_TEXT)
def test_rle_round_trip_on_ascii_letters(text: str):
    assert rle_decode(rle_encode(text)) == text
```

### 예제 2: 복합 도메인 객체 생성 (`st.builds` / `@st.composite`)

실무에서는 단순 정수나 문자열보다 `Order`, `CartItem` 같은 도메인 객체를 생성해야 하는 경우가 많다. 이때 `@st.composite` 전략을 정의한다.

```python
# test_cart_pbt.py
from dataclasses import dataclass
from hypothesis import given, settings, strategies as st


@dataclass(frozen=True)
class CartItem:
    sku: str
    unit_price: int
    quantity: int


def calculate_total(items: list[CartItem], discount_rate: float) -> int:
    subtotal = sum(item.unit_price * item.quantity for item in items)
    discounted = round(subtotal * (1.0 - discount_rate))
    return max(0, discounted)


@st.composite
def cart_items(draw: st.DrawFn) -> CartItem:
    sku = draw(st.text(alphabet="ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789", min_size=3, max_size=8))
    unit_price = draw(st.integers(min_value=100, max_value=1_000_000))
    quantity = draw(st.integers(min_value=1, max_value=50))
    return CartItem(sku=sku, unit_price=unit_price, quantity=quantity)


@given(
    items=st.lists(cart_items(), max_size=30),
    discount_rate=st.floats(min_value=0.0, max_value=1.0, allow_nan=False, allow_infinity=False),
)
@settings(max_examples=200)
def test_total_is_always_between_zero_and_subtotal(
    items: list[CartItem], discount_rate: float
):
    subtotal = sum(item.unit_price * item.quantity for item in items)
    total = calculate_total(items, discount_rate)

    assert 0 <= total <= subtotal
```

### 재현성과 CI 운영: `@example`과 데이터베이스

무작위 기반 테스트가 CI에서 가끔만 실패하면 디버깅이 어렵다. Hypothesis는 다음 세 가지 장치로 이를 해결한다.

1. **자동 회귀 DB(`.hypothesis/examples`)**: 이전 실행에서 실패한 반례를 저장해 다음 실행 때 가장 먼저 다시 검사한다.
2. **`@example(...)` 고정**: 발견된 핵심 반례는 코드에 `@example(...)`로 영구 박제하여 모든 개발자와 CI 환경에서 항상 검증되게 한다.
3. **프로파일 분리**: 로컬 개발에서는 빠르게(`max_examples=50`), CI 야간 빌드에서는 깊게(`max_examples=1000`) 돌릴 수 있다.

```python
from hypothesis import example, given, settings, strategies as st

settings.register_profile("ci", max_examples=500, deadline=None)
settings.register_profile("dev", max_examples=50)
settings.load_profile("dev")


@given(st.text())
@example("")
@example("01")
@example("a0b12")
def test_parser_never_crashes_unexpectedly(raw: str):
    # 파서 검증 로직
    ...
```

> [!TIP]
> **타 언어 생태계의 PBT 라이브러리**: Java에서는 `jqwik`, C#에서는 `FsCheck` / `CsCheck`, C++에서는 `RapidCheck`, Rust에서는 `proptest`가 Hypothesis와 동일한 철학과 축소(Shrinking) 기능을 제공한다.

## 9.5 PBT 작성 시 흔한 실수

- **구현 로직을 테스트에 그대로 복사하기**: `assert add(a, b) == a + b`처럼 테스트가 구현과 똑같은 식을 재구현하면 버그도 함께 복사된다. 왕복·불변식·단순 오라클 등 **다른 관점의 성질**을 검증해야 한다.
- **`assume()` 남용**: 생성한 입력의 90% 이상을 `assume(조건)`으로 걸러내면 테스트가 극단적으로 느려지거나 `FailedHealthCheck` 에러가 난다. 필터링 대신 `st.integers(min_value=1)`처럼 처음부터 **유효한 입력만 생성하는 전략**을 작성한다.
- **부동소수점의 `NaN` / `Infinity` 간과**: `st.floats()`는 기본적으로 `NaN`과 `inf`를 생성한다. 도메인상 허용하지 않는 값이라면 `allow_nan=False, allow_infinity=False`를 명시한다.
- **상태를 공유하는 테스트**: 수백 번 반복 호출되는 테스트 함수가 전역 변수나 외부 리스트를 변경하면 이전 반복이 다음 반복을 오염시킨다.

## 요약

- 속성 기반 테스트(PBT)는 구체적 예제 대신 모든 입력에 성립해야 하는 불변식(Property)을 선언하고, 무작위 입력 생성으로 엣지 케이스를 자동 탐색한다.
- 실패 시 **축소(Shrinking)** 과정을 통해 문제를 재현하는 최소한의 반례를 보고한다.
- 왕복(Round-trip), 불변식(Invariant), 멱등성(Idempotence), 오라클(Oracle), 대수적 법칙, 예외 부재의 6가지 패턴이 실무의 핵심이다.
- `Hypothesis`에서 발견한 중요한 반례는 `@example`로 고정하고, `assume()` 대신 정밀한 전략(Strategy)을 작성해 빠른 실행과 높은 재현성을 유지한다.

## 연습문제

1. **정렬 불변식 테스트**: Python의 `sorted` (또는 직접 구현한 정렬 함수)에 대해 길이 보존, 비감소 순서, 다중 집합(`Counter`) 보존, 멱등성 4가지 속성을 모두 검증하는 Hypothesis 테스트를 작성하라.
2. **JSON 직렬화 왕복 테스트**: `UserProfile(name, age, tags)` 데이터클래스의 `to_dict()` / `from_dict()` 메서드를 구현하고, `@st.composite` 전략으로 생성한 임의의 객체에 대해 왕복 속성이 성립하는지 검증하라.
3. **금액 배분 불변식**: 총액 `total`원을 `n`명에게 최대한 균등하게 나누고 나머지는 앞사람부터 1원씩 분배하는 함수 `split_amount(total, n)`을 구현한 뒤, "분배 결과의 합 == `total`", "최대값 - 최소값 <= 1", "원소 개수 == `n`" 세 가지 속성을 검증하라.
4. **이스케이프 버그 수정**: 9.4절의 `rle_encode` / `rle_decode`가 숫자 문자가 포함된 임의의 `st.text()`에서도 왕복 속성을 통과하도록 포맷을 개선(예: `\` 이스케이프 도입)하고 검증하라.

---

[◀ 이전: 8장. 예외·에러와 비동기 코드 테스트](ch08-예외_에러와비동기코드테스트.md) | [📖 목차](00-목차.md) | [다음: 10장. Python pytest 실전 ▶](ch10-Python_pytest실전.md)
