# 2장. 좋은 단위 테스트의 조건: F.I.R.S.T.와 구조

[◀ 이전: 1장. 자동화 테스트와 테스트 피라미드](ch01-자동화테스트와테스트피라미드.md) | [📖 목차](00-목차.md) | [다음: 3장. TDD 사이클: Red → Green → Refactor ▶](ch03-TDD사이클_Red_Green_Refactor.md)

---

## 2.1 나쁜 테스트는 없는 테스트보다 위험할 수 있다

테스트 코드를 많이 작성했는데도 팀의 생산성이 오히려 떨어지는 경우가 있습니다. 내부 변수 이름만 바꿨는데 테스트 30개가 한꺼번에 빨간불이 뜨거나, 어제는 통과했는데 오늘은 아무 이유 없이 실패하거나, 테스트 하나가 끝나는 데 5초씩 걸려 아무도 로컬에서 테스트를 돌리지 않게 되는 상황입니다.

결국 개발자들은 "이 테스트는 원래 자주 깨져"라며 실패를 무시하기 시작하고, 테스트 스위트는 **보호막이 아니라 유지보수 부채**로 전락합니다. 따라서 단위 테스트를 많이 쓰는 것보다 **좋은 단위 테스트를 쓰는 것**이 훨씬 중요합니다.

---

## 2.2 좋은 단위 테스트의 4대 기둥

블라디미르 코리코프(Vladimir Khorikov)는 《단위 테스트(Unit Testing)》에서 좋은 테스트를 평가하는 네 가지 핵심 속성을 제시했습니다.

| 속성 | 의미 | 깨졌을 때 나타나는 증상 |
| :--- | :--- | :--- |
| **회귀 방지 (Protection against regressions)** | 실제 버그가 들어왔을 때 실패로 잡아내는 능력 | 테스트는 다 통과하는데 운영에서 버그가 계속 터짐 |
| **리팩토링 내성 (Resistance to refactoring)** | 동작은 그대로인데 내부 구현을 바꿨을 때 실패하지 않는 능력 | **거짓 양성(False Positive)** 폭증, 리팩토링 기피 |
| **빠른 피드백 (Fast feedback)** | 짧은 시간 안에 결과를 돌려주는 능력 | 개발자가 저장 후 기다리지 않고 테스트 실행을 생략함 |
| **유지보수성 (Maintainability)** | 이해하기 쉽고 수정하기 쉬운 정도 | 테스트 코드를 읽다가 지쳐 결국 삭제하거나 주석 처리함 |

네 가지 속성을 동시에 100% 극대화하기는 어렵습니다. 특히 **회귀 방지**, **리팩토링 내성**, **빠른 피드백**은 서로 트레이드오프 관계에 있습니다.

- **단위 테스트**: 빠른 피드백과 리팩토링 내성이 강점(구현이 아닌 동작 검증 시).
- **E2E 테스트**: 회귀 방지가 가장 강력하지만, 빠른 피드백을 희생.
- **내부 구현에 묶인 테스트(과도한 Mocking)**: 빠르지만 **리팩토링 내성이 매우 낮음**.

> [!WARNING]
> **리팩토링 내성**은 타협하기 어려운 속성입니다. 테스트가 거짓 양성(동작은 멀쩡한데 실패라고 보고함)을 반복하면 개발팀 전체가 테스트 스위트를 신뢰하지 않게 됩니다.

---

## 2.3 F.I.R.S.T. 원칙

로버트 C. 마틴(Robert C. Martin)과 브렛 슈허트(Brett Schuchert) 등이 강조한 **F.I.R.S.T.** 원칙은 좋은 단위 테스트가 갖추어야 할 실무 점검표입니다.

### F — Fast (빠름)

단위 테스트는 밀리초(ms) 단위로 끝나야 합니다. 수백~수천 개의 단위 테스트가 수 초 안에 완료되어야 개발자가 코드를 조금 고칠 때마다 부담 없이 실행할 수 있습니다. `Thread.sleep()`, 실제 네트워크 호출, 디스크 파일 생성, 무거운 DB 연결이 단위 테스트에 들어가면 속도가 무너집니다.

### I — Independent / Isolated (독립적 / 격리됨)

각 테스트는 다른 테스트의 실행 여부나 실행 순서에 의존하지 않아야 합니다.

- A 테스트가 전역 변수나 DB에 넣어 둔 데이터를 B 테스트가 기대해서는 안 됩니다.
- 테스트를 병렬로 실행하거나 단 하나만 골라 실행해도 항상 같은 결과가 나와야 합니다.
- 공유 가변 상태(Shared Mutable State)를 피하고, 각 테스트가 자신만의 픽스처(Fixture)를 새로 생성합니다.

### R — Repeatable (반복 가능함)

내 로컬 노트북, 동료의 맥북, 리눅스 CI 서버, 오늘 밤, 내년 봄 등 **어떤 환경과 시점에 실행해도 동일한 결과**를 내야 합니다.

- `datetime.now()` / `LocalDateTime.now()` / `std::chrono::system_clock::now()` / `DateTime.Now` 같은 현재 시각 직접 참조를 피하고 시계(Clock)를 주입합니다.
- 난수(Random)는 고정 시드(Seed)를 쓰거나 주입합니다.
- 로컬 타임존, OS 파일 경로 구분자(`\`, `/`), 로케일(Locale) 차이에 흔들리지 않도록 명시적으로 제어합니다.

### S — Self-Validating (자가 검증됨)

테스트 결과는 `print()`나 로그 파일을 사람이 눈으로 읽어 판단하는 것이 아니라, **PASS 또는 FAIL**로 자동 판정되어야 합니다. 단언(Assertion)이 없는 테스트는 예외가 나지 않았다는 사실만 확인할 뿐, 진짜 동작을 검증하지 못합니다.

### T — Timely / Thorough (적시성 / 철저함)

- **Timely**: 프로덕션 코드를 다 작성한 뒤 억지로 붙이지 말고, 구현 직전(TDD) 또는 구현과 동시에 작성합니다. 나중에 쓰면 코드가 이미 테스트하기 어려운 구조로 굳어지기 쉽습니다.
- **Thorough**: 정상 경로(Happy Path)만 확인하지 말고, 경계값, 빈 입력, 잘못된 입력, 예외 상황 등 핵심 시나리오를 고루 다룹니다.

### F.I.R.S.T. 위반 vs 개선 예시 (Python)

나쁜 예시 — 현재 시각, 실제 sleep, 전역 상태에 의존합니다.

```python
# BAD: 느리고, 비결정적이며, 테스트 간 상태를 공유함
import time
from datetime import datetime

created_orders = []


def test_order_creation_bad():
    time.sleep(1.5)  # 느림 (Fast 위반)
    order = {"created_at": datetime.now(), "amount": 10000}  # Repeatable 위반
    created_orders.append(order)  # 전역 상태 공유 (Independent 위반)
    print("created:", order)  # 단언 없음 (Self-Validating 위반)
```

개선된 예시 — 시계와 저장소를 격리하고 명확히 단언합니다.

```python
# GOOD: 빠르고, 독립적이며, 반복 가능하고, 스스로 결과를 판정함
from datetime import datetime, timezone


def create_order(amount: int, clock) -> dict:
    if amount <= 0:
        raise ValueError("주문 금액은 0보다 커야 합니다.")
    return {"created_at": clock(), "amount": amount}


def test_create_order_records_timestamp_and_amount():
    # Arrange
    fixed_time = datetime(2026, 5, 1, 12, 0, 0, tzinfo=timezone.utc)
    orders = []

    # Act
    order = create_order(10_000, clock=lambda: fixed_time)
    orders.append(order)

    # Assert
    assert len(orders) == 1
    assert orders[0]["amount"] == 10_000
    assert orders[0]["created_at"] == fixed_time
```

---

## 2.4 AAA(Arrange-Act-Assert)와 Given-When-Then 구조

읽기 좋은 단위 테스트는 일정한 **세 단락 구조**를 따릅니다. 테스트 코드를 처음 보는 동료도 3초 안에 "어떤 상황에서, 무엇을 실행했고, 무엇을 기대하는지" 파악할 수 있어야 합니다.

- **Arrange (Given)**: 테스트 대상(SUT, System Under Test)과 입력 데이터, 필요한 테스트 더블을 준비합니다.
- **Act (When)**: 검증하려는 **단 하나의 동작**을 실행합니다.
- **Assert (Then)**: 실행 결과(반환값, 상태 변화, 예외, 필요한 경우 외부 상호작용)를 검증합니다.

### 언어별 AAA 작성 예시

**Java (JUnit 5 + AssertJ)**

```java
@Test
@DisplayName("잔액이 충분하면 출금 후 잔액이 차감된다")
void withdraw_decreasesBalance_whenSufficientFunds() {
    // Given (Arrange)
    Account account = new Account(50_000);

    // When (Act)
    account.withdraw(20_000);

    // Then (Assert)
    assertThat(account.getBalance()).isEqualTo(30_000);
}
```

**C++ (GoogleTest)**

```cpp
TEST(AccountTest, WithdrawDecreasesBalanceWhenSufficientFunds) {
    // Arrange
    Account account(50000);

    // Act
    account.Withdraw(20000);

    // Assert
    EXPECT_EQ(account.Balance(), 30000);
}
```

**C# (xUnit)**

```csharp
[Fact]
public void Withdraw_DecreasesBalance_WhenSufficientFunds()
{
    // Arrange
    var account = new Account(50_000m);

    // Act
    account.Withdraw(20_000m);

    // Assert
    Assert.Equal(30_000m, account.Balance);
}
```

### AAA 구조를 지킬 때의 실무 규칙

1. **Act 섹션은 가능하면 한 줄로 유지하세요.** Act가 여러 줄이라면 한 테스트가 여러 동작을 섞어 검증하거나, 도메인 API가 불편하게 설계되었다는 신호입니다.
2. **Arrange / Act / Assert를 여러 번 반복하지 마세요.** 한 테스트 안에 `Act → Assert → Act → Assert`가 여러 번 나오면, 앞선 단언이 실패했을 때 뒷부분이 실행되지 않아 원인 파악이 어려워집니다. 테스트를 분리하세요.
3. **테스트 코드 안에 `if`, `for` 같은 복잡한 제어문을 넣지 마세요.** 테스트가 복잡해지면 "테스트를 위한 테스트"가 필요해집니다.

> [!TIP]
> 주석 `// Arrange`, `// Act`, `// Assert`는 익숙해지면 빈 줄 하나만으로 구분해도 충분합니다. 중요한 것은 주석 자체가 아니라 **세 단계의 시각적 분리**입니다.

---

## 2.5 테스트 명명 규칙

테스트 이름은 CI 실패 로그에서 코드를 열어 보지 않고도 **어떤 비즈니스 규칙이 깨졌는지** 알려 주는 첫 번째 단서입니다.

### 피해야 할 이름

- `test1()`, `testWithdraw()` — 무엇을 검증하는지 전혀 알 수 없음
- `testWithdrawCallsBalanceSetter()` — 구현 세부사항을 드러냄

### 권장하는 이름 패턴

언어와 팀 컨벤션에 맞게 다음 중 하나를 일관되게 사용합니다.

| 패턴 | 예시 | 특징 |
| :--- | :--- | :--- |
| **`메서드_기대결과_조건`** | `Withdraw_ThrowsException_WhenBalanceIsInsufficient` | C# / Java에서 널리 쓰임 |
| **`should_기대결과_when_조건`** | `should_throw_exception_when_balance_is_insufficient` | Python / BDD 스타일에서 가독성 우수 |
| **자연어 문장 (한글/영문)** | `@DisplayName("잔액이 부족하면 출금 시 예외가 발생한다")` | JUnit 5 `@DisplayName`, pytest 설명용으로 직관적 |

> [!NOTE]
> 테스트 이름에 **구현 상세**(예: `hashMap에_저장된다`)가 아니라 **도메인 관점의 행동**(예: `중복된_상품은_수량이_증가한다`)을 담으세요. 그래야 내부 자료구조를 바꿔도 테스트 이름을 고칠 필요가 없습니다.

---

## 2.6 과도한 검증(Over-specification)과 구현 결합 피하기

좋은 테스트는 **"어떻게(How)"**가 아니라 **"무엇을(What)"** 검증합니다. 아래 두 코드를 비교해 봅시다.

```python
# 구현: 장바구니 총액 계산
class Cart:
    def __init__(self):
        self._items = []

    def add(self, name: str, price: int):
        self._items.append((name, price))

    def total(self) -> int:
        return sum(price for _, price in self._items)
```

- **나쁜 테스트 (내부 구현에 결합)**:
  ```python
  def test_cart_internal_list():
      cart = Cart()
      cart.add("book", 15_000)
      # _items가 리스트의 튜플 구조라는 내부 구현을 직접 검증!
      assert cart._items == [("book", 15_000)]
  ```
  나중에 성능을 위해 `_items`를 `dict`나 `Item` 데이터 클래스로 리팩토링하면, `total()`은 완벽하게 동작하는데도 이 테스트는 실패합니다.

- **좋은 테스트 (외부 관찰 가능한 동작 검증)**:
  ```python
  def test_cart_total_sums_added_items():
      cart = Cart()
      cart.add("book", 15_000)
      cart.add("pen", 3_000)

      assert cart.total() == 18_000
  ```

### 흔한 함정: 테스트 코드의 과도한 DRY

프로덕션 코드에서는 중복 제거(DRY, Don't Repeat Yourself)가 미덕이지만, 테스트 코드에서는 **DAMP(Descriptive And Meaningful Phrases)**를 우선하는 경우가 많습니다.

- 모든 설정을 거대한 공통 `setUp()` / `fixture`에 숨겨 버리면, 테스트 하나를 읽을 때 파일 위아래를 계속 오가야 합니다.
- 조금 중복되어 보이더라도 **테스트의 의도를 드러내는 핵심 값**(예: 할인율, 금액, 등급)은 각 테스트 본문 안에 직접 드러내는 것이 유지보수에 훨씬 유리합니다.

---

## 2.7 좋은 단위 테스트 체크리스트

코드 리뷰나 PR 제출 전에 다음 7가지를 점검해 보세요.

1. 이 테스트는 외부 I/O 없이 밀리초 단위로 실행되는가?
2. 다른 테스트와 순서가 바뀌거나 병렬로 실행되어도 항상 통과하는가?
3. 현재 시각, 난수, 로컬 환경 변수에 의존하지 않는가?
4. `Arrange` / `Act` / `Assert` 세 단락이 한눈에 구분되는가?
5. 테스트 이름만 읽어도 어떤 조건에서 무엇을 기대하는지 알 수 있는가?
6. 내부 구현(`private` 메서드, 자료구조)이 아니라 외부로 드러난 동작을 검증하는가?
7. 단언(Assertion)이 실패했을 때 원인을 바로 알 수 있는 명확한 메시지를 제공하는가?

---

## 요약

- 좋은 단위 테스트는 **회귀 방지, 리팩토링 내성, 빠른 피드백, 유지보수성**의 4대 기둥을 균형 있게 충족해야 합니다.
- **F.I.R.S.T.**(Fast, Independent, Repeatable, Self-Validating, Timely/Thorough) 원칙은 테스트가 신뢰를 잃지 않도록 지켜 주는 실무 기준입니다.
- **AAA(Arrange-Act-Assert)** / **Given-When-Then** 구조는 테스트의 가독성을 극대화하고 한 테스트에 하나의 동작만 검증하도록 유도합니다.
- 내부 구현("어떻게")이 아니라 관찰 가능한 행동("무엇을")을 검증하고, 테스트에서는 지나친 DRY보다 의미가 분명한 **DAMP**를 지향하세요.

## 연습문제

1. 다음 테스트 코드에서 F.I.R.S.T. 원칙을 위반하는 지점을 모두 찾고, 개선된 코드로 다시 작성해 보세요.
   - 조건: 테스트 대상 함수가 `os.path.exists("report.txt")`를 호출하고, `datetime.date.today()`로 날짜를 기록하며, 전역 리스트 `results`에 결과를 저장한다고 가정합니다.
2. 본인의 최근 프로젝트에서 가장 읽기 어렵거나 자주 깨졌던 테스트 하나를 골라, **AAA 구조**와 **명확한 도메인 기반 이름**으로 리팩토링해 보세요.
3. 하나의 테스트 메서드에 `Act → Assert`가 3번 반복되어 있는 경우와, 이를 3개의 독립된 테스트 메서드로 분리한 경우의 장단점을 비교해 보세요.
4. "리팩토링 내성이 낮은 테스트"가 팀의 장기적인 개발 속도에 어떤 악영향을 미치는지, 거짓 양성(False Positive)의 관점에서 설명해 보세요.

---

[◀ 이전: 1장. 자동화 테스트와 테스트 피라미드](ch01-자동화테스트와테스트피라미드.md) | [📖 목차](00-목차.md) | [다음: 3장. TDD 사이클: Red → Green → Refactor ▶](ch03-TDD사이클_Red_Green_Refactor.md)
