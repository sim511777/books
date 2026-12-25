# 3장. TDD 사이클: Red → Green → Refactor

[◀ 이전: 2장. 좋은 단위 테스트의 조건: F.I.R.S.T.와 구조](ch02-좋은단위테스트의조건_FIRST와구조.md) | [📖 목차](00-목차.md) | [다음: 4장. 테스트 주도 설계 사고방식과 예제 실전 ▶](ch04-테스트주도설계사고방식과예제실전.md)

---

## 3.1 TDD의 본질: 테스트가 아니라 설계를 이끄는 피드백 루프

**테스트 주도 개발(TDD, Test-Driven Development)**은 켄트 벡(Kent Beck)이 체계화한 개발 워크플로로, 프로덕션 코드를 작성하기 전에 **실패하는 테스트를 먼저 작성**하고, 그 테스트를 통과하는 최소한의 코드를 구현한 뒤, 중복과 구조를 정리하는 **짧은 반복 사이클**입니다.

많은 입문자가 TDD를 "테스트를 미리 짜는 번거로운 습관"으로 오해합니다. 하지만 실무에서 TDD가 주는 가장 큰 가치는 두 가지입니다.

1. **호출자 관점(Client-first)의 인터페이스 설계**: 구현하기 전에 테스트 코드에서 클래스와 함수를 먼저 호출해 보게 되므로, 사용하기 자연스럽고 의존성이 깔끔하게 분리된 API가 만들어집니다.
2. **과잉 설계 방지(YAGNI)**: "나중에 필요할지도 모를 기능"을 미리 만들지 않고, 지금 실패하고 있는 테스트를 통과시키는 데 필요한 만큼만 구현합니다.

---

## 3.2 Red → Green → Refactor 사이클

TDD의 심장은 아래 세 단계의 빠른 반복입니다. 한 사이클은 보통 **1~5분** 정도로 짧게 유지합니다.

![TDD Red-Green-Refactor 사이클](images/tdd-red-green-refactor.svg)

### 1단계: Red — 실패하는 테스트 작성

아직 존재하지 않거나 구현되지 않은 **단 하나의 동작**을 테스트로 표현합니다. 테스트를 실행해서 **반드시 실패(빨간불)**하는 것을 눈으로 확인합니다.

- 컴파일 에러(또는 `ImportError`, `AttributeError`)도 Red 단계의 일부입니다.
- **중요**: 테스트가 **올바른 이유로 실패**하는지 확인하세요. 예상치 못한 오타나 설정 오류로 실패했다면, 나중에 코드를 고쳐도 테스트의 신뢰성이 떨어집니다.

### 2단계: Green — 최소 구현으로 통과

방금 작성한 실패 테스트를 **통과(초록불)**시키는 데 필요한 가장 단순한 코드를 작성합니다.

- 이 단계에서는 코드가 다소 투박하거나 하드코딩되어 있어도 괜찮습니다.
- "우아한 추상화"나 "미래의 확장성"은 지금 고민하지 않습니다. 오직 빠른 초록불에만 집중합니다.

### 3단계: Refactor — 동작을 유지하며 설계 개선

모든 테스트가 초록불인 **안전망** 안에서 프로덕션 코드와 테스트 코드의 품질을 끌어올립니다.

- 중복 코드 제거, 명확한 변수·함수 이름으로 변경, 긴 함수 분리, 매직 넘버 상수화
- **절대 규칙**: 리팩토링 중에는 새로운 기능이나 동작을 추가하지 않습니다. 리팩토링이 끝나면 전체 테스트를 다시 실행해 여전히 초록불인지 확인합니다.

---

## 3.3 TDD의 세 가지 규칙 (Three Laws of TDD)

로버트 C. 마틴은 TDD의 리듬을 몸에 익히기 위한 세 가지 엄격한 규칙을 제시했습니다.

1. **실패하는 단위 테스트를 작성하기 전에는 프로덕션 코드를 한 줄도 작성하지 않는다.**
2. **컴파일이 실패하거나 단언이 실패할 정도의 최소한의 단위 테스트만 작성한다.**
3. **현재 실패하는 단위 테스트를 통과시킬 정도의 최소한의 프로덕션 코드만 작성한다.**

처음에는 이 규칙이 지나치게 느리고 답답하게 느껴질 수 있습니다. 하지만 이 제약 덕분에 개발자는 몇 시간씩 코드를 짜 놓고 한꺼번에 디버깅하는 습관에서 벗어나, **항상 몇 분 전의 동작하는 상태로 되돌아갈 수 있는 리듬**을 얻게 됩니다.

---

## 3.4 초록불을 만드는 세 가지 전략

켄트 벡은 《테스트 주도 개발(Test-Driven Development: By Example)》에서 Green 단계로 넘어가는 세 가지 전술을 소개했습니다.

| 전략 | 설명 | 언제 사용하면 좋은가 |
| :--- | :--- | :--- |
| **가짜로 구현하기 (Fake It)** | 일단 상수 값을 반환해 테스트를 빠르게 통과시킨 뒤, 점진적으로 일반화 | 방향이 불확실하거나 첫 테스트로 뼈대를 잡을 때 |
| **명백한 구현 (Obvious Implementation)** | 구현이 한 줄로 명확하고 실수 여지가 없을 때 곧바로 실제 로직 작성 | 단순 사칙연산, 명확한 변환 규칙 |
| **삼각측량 (Triangulation)** | 서로 다른 두 개 이상의 테스트 예제를 추가해 일반화된 로직을 도출 | 조건 분기나 일반화 규칙이 헷갈릴 때 |

> [!TIP]
> 모든 상황에서 무조건 "가짜로 구현하기"를 할 필요는 없습니다. 자신이 있으면 **명백한 구현**으로 빠르게 나아가고, 막히거나 실수가 나오면 즉시 보폭을 줄여 **가짜로 구현하기**와 **삼각측량**으로 돌아오면 됩니다.

---

## 3.5 실전 워크스루: 비밀번호 강도 검사기 만들기

TDD 사이클이 실제로 어떻게 흘러가는지 **비밀번호 강도 검사기(`check_strength`)** 예제로 단계별 실습해 봅시다.

### 요구사항

- 길이 8자 이상이면 조건 충족
- 숫자를 포함하면 조건 충족
- 영문 대문자를 포함하면 조건 충족
- 충족한 조건 수에 따라:
  - 3개 충족: `"STRONG"`
  - 2개 충족: `"MEDIUM"`
  - 0~1개 충족: `"WEAK"`
- 빈 문자열이거나 `None`이면 `"INVALID"`

### 사이클 1: 빈 문자열 입력 (`"INVALID"`)

**Red** — 가장 단순하고 다루기 쉬운 예외 케이스부터 시작합니다.

```python
# test_password.py
from password import check_strength


def test_empty_password_is_invalid():
    assert check_strength("") == "INVALID"
```

실행하면 `ModuleNotFoundError: No module named 'password'`로 실패합니다. (Red 확인)

**Green** — 테스트를 통과하는 최소 코드만 작성합니다.

```python
# password.py
def check_strength(password: str | None) -> str:
    return "INVALID"
```

```bash
$ pytest -q
.                                                                [100%]
1 passed in 0.01s
```

**Refactor** — 아직 정리할 중복이 없으므로 다음 사이클로 넘어갑니다.

### 사이클 2: 모든 조건을 만족하는 비밀번호 (`"STRONG"`)

**Red**

```python
def test_meets_all_criteria_is_strong():
    assert check_strength("Abc12345") == "STRONG"
```

실행하면 `AssertionError: assert 'INVALID' == 'STRONG'`으로 실패합니다. (Red 확인)

**Green** — 빈 문자열만 분기하고, 나머지는 `"STRONG"`을 돌려줍니다(Fake It).

```python
def check_strength(password: str | None) -> str:
    if not password:
        return "INVALID"
    return "STRONG"
```

이제 테스트 2개가 통과합니다.

### 사이클 3: 2개 조건만 만족 (`"MEDIUM"`) — 길이 부족

**Red**

```python
def test_meets_two_criteria_short_length_is_medium():
    assert check_strength("Ab1234") == "MEDIUM"  # 길이 6(미충족), 숫자(충족), 대문자(충족)
```

실패 확인 후 **Green** — 길이 조건을 실제 로직으로 바꿉니다(삼각측량 시작).

```python
def check_strength(password: str | None) -> str:
    if not password:
        return "INVALID"
    if len(password) < 8:
        return "MEDIUM"
    return "STRONG"
```

### 사이클 4: 숫자 없음(`"MEDIUM"`)과 대문자 없음(`"MEDIUM"`)

**Red** — 두 테스트를 한 번에 하나씩 추가합니다.

```python
def test_meets_two_criteria_no_digit_is_medium():
    assert check_strength("Abcdefgh") == "MEDIUM"


def test_meets_two_criteria_no_uppercase_is_medium():
    assert check_strength("abc12345") == "MEDIUM"
```

**Green** — 세 조건을 모두 검사해 점수를 세는 구조로 일반화합니다.

```python
def check_strength(password: str | None) -> str:
    if not password:
        return "INVALID"

    score = 0
    if len(password) >= 8:
        score += 1
    if any(ch.isdigit() for ch in password):
        score += 1
    if any(ch.isupper() for ch in password):
        score += 1

    if score == 3:
        return "STRONG"
    if score == 2:
        return "MEDIUM"
    return "WEAK"
```

### 사이클 5: 1개 이하 충족(`"WEAK"`)과 `None` 입력 추가 후 Refactor

**Red** — `"WEAK"` 케이스와 `None` 케이스를 추가해 모든 분기를 검증합니다.

```python
def test_only_length_criteria_is_weak():
    assert check_strength("abcdefgh") == "WEAK"


def test_no_criteria_is_weak():
    assert check_strength("abc") == "WEAK"


def test_none_password_is_invalid():
    assert check_strength(None) == "INVALID"
```

이제 전체 테스트가 통과(Green)합니다. 여기서 **Refactor** 단계를 진행합니다.

**Refactor** — 조건 판별을 읽기 좋은 규칙 목록으로 표현하고, 반환값 매핑을 명확하게 정리합니다.

```python
# password.py (리팩토링 후)
from collections.abc import Callable

MIN_LENGTH = 8

_RULES: tuple[Callable[[str], bool], ...] = (
    lambda pw: len(pw) >= MIN_LENGTH,
    lambda pw: any(ch.isdigit() for ch in pw),
    lambda pw: any(ch.isupper() for ch in pw),
)


def check_strength(password: str | None) -> str:
    if not password:
        return "INVALID"

    score = sum(1 for rule in _RULES if rule(password))
    if score == len(_RULES):
        return "STRONG"
    if score == len(_RULES) - 1:
        return "MEDIUM"
    return "WEAK"
```

리팩토링 후 전체 테스트를 실행합니다.

```bash
$ pytest -v test_password.py
========================= test session starts =========================
collected 8 items

test_password.py::test_empty_password_is_invalid PASSED         [ 12%]
test_password.py::test_meets_all_criteria_is_strong PASSED      [ 25%]
test_password.py::test_meets_two_criteria_short_length_is_medium PASSED [ 37%]
test_password.py::test_meets_two_criteria_no_digit_is_medium PASSED [ 50%]
test_password.py::test_meets_two_criteria_no_uppercase_is_medium PASSED [ 62%]
test_password.py::test_only_length_criteria_is_weak PASSED      [ 75%]
test_password.py::test_no_criteria_is_weak PASSED               [ 87%]
test_password.py::test_none_password_is_invalid PASSED          [100%]

========================== 8 passed in 0.02s ==========================
```

코드가 간결해졌을 뿐 아니라, 나중에 "특수문자 포함 조건 추가" 같은 요구사항이 들어와도 `_RULES` 튜플에 한 줄만 추가하면 됩니다.

---

## 3.6 TDD에서 자주 빠지는 함정

| 함정 | 증상 | 해결책 |
| :--- | :--- | :--- |
| **Refactor 단계 생략** | Red → Green만 반복해 코드가 금방 스파게티가 됨 | 초록불이 떴을 때 최소 1분이라도 이름·중복·구조를 점검 |
| **보폭이 너무 큼** | 한 번에 테스트 5개를 쓰거나 200줄을 구현하다 막힘 | 가장 작은 다음 동작 하나만 테스트로 작성(Baby Steps) |
| **실패를 확인하지 않음** | 항상 통과하는 잘못된 테스트를 만들어 버림 | Red 단계에서 테스트가 **기대한 이유로** 실패하는지 반드시 확인 |
| **테스트에 로직을 복사함** | 프로덕션 코드와 똑같은 공식을 테스트에 적어 버그가 같이 숨음 | 테스트 기대값은 구체적인 입력·출력 쌍으로 작성 |

---

## 3.7 언제 TDD를 쓰고, 언제 유연하게 조정할까

TDD는 강력한 도구이지만, 모든 상황에 교조적으로 적용할 필요는 없습니다.

### TDD가 특히 빛나는 상황

- **비즈니스 로직·도메인 규칙**: 할인, 요금 계산, 권한, 파서, 상태 머신
- **버그 수정**: 먼저 버그를 재현하는 실패 테스트(Red)를 만들고, 수정해 통과(Green)시킨 뒤 정리(Refactor)
- **입출력이 분명한 라이브러리/API 설계**: 호출자 관점의 인터페이스가 자연스럽게 다듬어짐

### TDD를 유연하게 조정해도 좋은 상황

- **탐색적 프로토타이핑(Spike)**: 새로운 라이브러리나 기술의 가능성을 1시간 동안 빠르게 실험할 때. 단, 프로토타입을 실제 제품 코드로 승격할 때는 버리고 TDD로 다시 작성하거나 테스트를 보강합니다.
- **레이아웃·CSS·순수 시각적 UI 조정**: 픽셀 위치나 색상 감각은 자동화 단위 테스트보다 실제 브라우저 확인이 빠릅니다.
- **극도로 단순한 CRUD/설정 보일러플레이트**: 통합 테스트 한두 개로 확인하는 편이 가성비가 높을 수 있습니다.

> [!IMPORTANT]
> TDD의 목적은 "규칙을 지켰다는 뿌듯함"이 아니라 **짧은 피드백 루프를 통해 자신감 있게 설계를 개선하는 것**입니다. 상황에 맞게 보폭을 조절하세요.

---

## 요약

- TDD는 **Red(실패 테스트 작성) → Green(최소 구현으로 통과) → Refactor(동작 유지하며 설계 개선)**의 짧은 반복 루프입니다.
- **세 가지 규칙**은 테스트가 프로덕션 코드를 이끌도록 강제해 과잉 설계를 막고 호출자 친화적인 API를 만듭니다.
- Green 단계에서는 **가짜로 구현하기(Fake It)**, **명백한 구현(Obvious Implementation)**, **삼각측량(Triangulation)**을 상황에 맞게 섞어 씁니다.
- Refactor 단계를 빼먹지 말고, 비즈니스 규칙과 버그 수정에 우선적으로 적용하되 프로토타이핑 등에서는 유연하게 조정합니다.

## 연습문제

1. 본장의 `check_strength` 비밀번호 강도 검사기에 **"특수문자(`!@#$%^&*`)를 1개 이상 포함해야 한다"**는 4번째 규칙을 TDD 사이클(Red → Green → Refactor)로 추가해 보세요.
2. **FizzBuzz**를 TDD의 세 가지 규칙을 엄격하게 지켜 구현해 보세요(1→`"1"`, 2→`"2"`, 3→`"Fizz"`, 5→`"Buzz"`, 15→`"FizzBuzz"`). 각 사이클마다 어떤 전략(Fake It / 명백한 구현 / 삼각측량)을 썼는지 메모해 보세요.
3. 자신이 좋아하는 언어(Python, Java, C++, C#)로 **"100원 이상 구매 시 5% 적립, 단 최대 적립액은 5,000원"** 규칙을 테스트 목록으로 먼저 적고 Red → Green → Refactor를 최소 3사이클 진행해 보세요.
4. "테스트를 먼저 작성하면 코드 설계가 어떻게 달라지는가?"를 **구현을 먼저 작성하고 테스트를 나중에 붙였을 때**와 비교해 3가지 관점에서 정리해 보세요.

---

[◀ 이전: 2장. 좋은 단위 테스트의 조건: F.I.R.S.T.와 구조](ch02-좋은단위테스트의조건_FIRST와구조.md) | [📖 목차](00-목차.md) | [다음: 4장. 테스트 주도 설계 사고방식과 예제 실전 ▶](ch04-테스트주도설계사고방식과예제실전.md)
