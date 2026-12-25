# 15장. 레거시 코드 테스트와 Characterization Test

[◀ 이전: 14장. 통합 테스트와 Testcontainers](ch14-통합테스트와Testcontainers.md) | [📖 목차](00-목차.md) | [다음: 16장. 코드 커버리지와 뮤테이션 테스트 ▶](ch16-코드커버리지와뮤테이션테스트.md)

마이클 페더스(Michael Feathers)는 그의 고전 《레거시 코드 활용 전략》에서 레거시 코드를 **"테스트가 없는 코드"**라고 정의했습니다. 아무리 깔끔해 보이는 코드라도 테스트가 없다면 변경할 때마다 기존 동작이 깨졌는지 알 길이 없고, 반대로 지저분해 보여도 든든한 테스트 안전망이 있다면 안심하고 리팩터링할 수 있습니다. 이 장에서는 테스트하기 불가능해 보이는 거대한 레거시 코드를 안전하게 보호막으로 감싸는 **Characterization Test(특성화 테스트)**, **Seam(봉합선)** 추출 기법, 그리고 **Sprout/Wrap 메서드** 전략을 실전 예제로 익힙니다.

---

## 15.1 레거시 코드 변경의 딜레마

레거시 코드를 수정할 때 마주치는 전형적인 악순환은 다음과 같습니다.

1. 코드를 안전하게 바꾸려면 **테스트**가 있어야 합니다.
2. 테스트를 작성하려면 코드를 분리해 의존성을 끊어야(**리팩터링**) 합니다.
3. 그런데 테스트 없이 리팩터링을 하면 **버그를 심을 위험**이 있습니다.

이 딜레마를 푸는 열쇠는 **"최소한의 안전한 수정으로 테스트를 끼워 넣은 뒤, 특성화 테스트로 현재 동작을 고정하고 나서 점진적으로 리팩터링한다"**는 순서입니다.

```mermaid
flowchart LR
    A["1. 변경 지점 식별"] --> B["2. 테스트 지점(Seam) 확보"]
    B --> C["3. Characterization Test로<br/>현재 동작 고정"]
    C --> D["4. 기능 추가 / 리팩터링"]
    D --> E["5. 테스트 재실행 및 검증"]
```

---

## 15.2 Characterization Test(특성화 테스트)란?

일반적인 단위 테스트는 **"이 코드는 무엇을 해야 하는가(설계 의도)"**를 검증합니다. 반면 **Characterization Test**는 설계 문서가 없거나 담당자가 퇴사한 상황에서 **"이 코드가 실제로 지금 무엇을 하는가(현행 동작)"**를 있는 그대로 기록하는 테스트입니다.

### 작성 5단계 (Feathers의 알고리즘)

1. 테스트할 코드 조각을 테스트 하네스에서 호출합니다.
2. 어서션에 **일부러 틀릴 것이 확실한 값**(예: `expected = "__UNKNOWN__"`)을 넣습니다.
3. 테스트를 실행해 실패 메시지에 찍힌 **실제 출력값**을 확인합니다.
4. 그 출력값이 현재 시스템이 유지해야 할 동작인지 검토한 뒤, 어서션을 실제 값으로 바꿉니다.
5. 분기 조건을 커버하는 다양한 입력으로 1~4단계를 반복합니다.

!!! warning "버그처럼 보이는 동작도 일단 기록하세요"
    레거시 코드의 기묘한 반올림 규칙이나 경계값 처리에 다른 하위 시스템이 암묵적으로 의존하고 있을 수 있습니다. 특성화 테스트 단계에서는 "고치는 일"과 "기록하는 일"을 분리하세요. 의심스러운 동작은 테스트 이름이나 주석에 `// 현행 동작 기록: 버그 여부 PO 확인 필요`라고 표시해 둡니다.

### 실전 예제: 정체불명의 레거시 할인 함수

아래와 같은 Python 레거시 함수가 있다고 가정해 봅시다.

```python
# legacy_billing.py
from datetime import datetime
import smtplib  # 직접 외부 SMTP 호출

def calculate_and_notify(amount: int, code: str, email: str) -> int:
    # 2019년 프로모션 코드와 2022년 개편 규칙이 뒤엉켜 있음
    total = amount
    if code == "VIP10":
        total = int(amount * 0.9)
    elif code == "WELCOME" and amount >= 20000:
        total = amount - 3000
    elif code == "SUMMER":
        if datetime.now().month in (6, 7, 8):
            total = int(amount * 0.85)
        else:
            total = amount

    if total < 0:
        total = 0

    # 부수 효과: 이메일 발송 (테스트 실행을 막는 원인!)
    server = smtplib.SMTP("mail.internal.local", 25)
    server.sendmail("noreply@company.local", [email], f"Total: {total}")
    server.quit()

    return total
```

이 함수는 `datetime.now()`와 `smtplib.SMTP`에 강하게 결합되어 있어 그대로는 단위 테스트가 불가능합니다.

---

## 15.3 Seam(봉합선): 코드를 뜯어고치지 않고 동작을 바꾸는 지점

**Seam**이란 프로그램의 소스를 직접 수정하지 않고도 다른 곳에서 동작을 바꿀 수 있는 지점입니다.

| Seam 유형 | 원리 | 언어별 예시 |
|---|---|---|
| **Object Seam** | 상속/오버라이드 또는 인터페이스 주입으로 협력 객체를 교체 | Java/C# 가상 메서드, C++ `virtual`, Python 팩토리 메서드 |
| **Parameter Seam** | 기본값을 가진 매개변수로 의존성을 선택적으로 주입 | Python `sender=default_sender`, C# `TimeProvider? clock = null` |
| **Link Seam** | 빌드/링크 시점에 동일 시그니처의 다른 구현을 링크 | C/C++ 테스트용 스텁 `.cpp` 파일 링크 |
| **Preprocessor Seam** | 매크로 치환으로 호출 대상을 바꿈 | C/C++ `#ifdef UNIT_TEST` (최후의 수단) |

### 최소 변경으로 Seam 만들기 (Subclass and Override / Parameter Seam)

기존 호출처(`calculate_and_notify(amount, code, email)`)를 **단 한 줄도 깨지 않으면서** 기본값을 가진 매개변수로 Seam을 엽니다.

```python
# legacy_billing.py (Seam 도입: 기존 시그니처 100% 하위 호환)
from datetime import datetime
import smtplib
from typing import Callable

def _default_send_email(email: str, total: int) -> None:
    server = smtplib.SMTP("mail.internal.local", 25)
    server.sendmail("noreply@company.local", [email], f"Total: {total}")
    server.quit()

def calculate_and_notify(
    amount: int,
    code: str,
    email: str,
    *,
    now_fn: Callable[[], datetime] = datetime.now,
    send_email_fn: Callable[[str, int], None] = _default_send_email,
) -> int:
    total = amount
    if code == "VIP10":
        total = int(amount * 0.9)
    elif code == "WELCOME" and amount >= 20000:
        total = amount - 3000
    elif code == "SUMMER":
        if now_fn().month in (6, 7, 8):
            total = int(amount * 0.85)
        else:
            total = amount

    if total < 0:
        total = 0

    send_email_fn(email, total)
    return total
```

이제 외부 SMTP와 시스템 시계 없이도 모든 분기를 특성화 테스트로 고정할 수 있습니다.

```python
# test_legacy_billing.py
from datetime import datetime
import pytest
from legacy_billing import calculate_and_notify

@pytest.mark.parametrize(
    "amount, code, month, expected_total",
    [
        (10000, "VIP10",    1, 9000),
        (10001, "VIP10",    1, 9000),   # int() 버림 동작 기록
        (19999, "WELCOME",  1, 19999),  # 경계값 미만
        (20000, "WELCOME",  1, 17000),  # 경계값 포함
        (10000, "SUMMER",   7, 8500),   # 성수기
        (10000, "SUMMER",   5, 10000),  # 비수기
        (-5000, "NONE",     1, 0),      # 음수 클램핑 기록
    ],
)
def test_characterize_legacy_billing(amount, code, month, expected_total):
    sent = []
    result = calculate_and_notify(
        amount,
        code,
        "user@example.com",
        now_fn=lambda: datetime(2026, month, 15),
        send_email_fn=lambda email, total: sent.append((email, total)),
    )

    assert result == expected_total
    assert sent == [("user@example.com", expected_total)]
```

---

## 15.4 Approval Testing(승인 테스트)으로 대규모 출력 고정

입력/출력 조합이 수십~수백 개이거나 JSON·HTML·리포트처럼 출력 문자열이 긴 경우, 일일이 `assert`를 손으로 쓰는 대신 **Approval Testing(Golden Master)**을 사용합니다.

- 입력 조합 전체를 한 번 실행해 결과를 파일(`approved.txt` / `.verified.txt`)로 저장합니다.
- 리팩터링 후 다시 실행해 **이전 승인 파일과 diff가 0줄**인지 자동으로 비교합니다.
- 대표 도구: Python `approvaltests`, Java `ApprovalTests.Java`, C# `Verify.Xunit`.

```python
# pytest + 간단한 Golden Master 패턴
import json
from pathlib import Path
from datetime import datetime
from legacy_billing import calculate_and_notify

GOLDEN_FILE = Path(__file__).parent / "golden" / "billing_matrix.json"

def test_billing_golden_master():
    matrix = []
    for code in ("NONE", "VIP10", "WELCOME", "SUMMER"):
        for amount in (-100, 0, 10000, 19999, 20000, 35555):
            for month in (5, 7):
                total = calculate_and_notify(
                    amount, code, "u@test.local",
                    now_fn=lambda m=month: datetime(2026, m, 1),
                    send_email_fn=lambda _e, _t: None,
                )
                matrix.append({"code": code, "amount": amount, "month": month, "total": total})

    actual = json.dumps(matrix, indent=2, ensure_ascii=False)
    expected = GOLDEN_FILE.read_text(encoding="utf-8")
    assert actual == expected
```

---

## 15.5 새 기능을 안전하게 추가하는 두 가지 전략

레거시 함수 전체를 당장 리팩터링할 시간이 없다면 다음 두 기법을 사용합니다.

### 1. Sprout Method (새싹 메서드)

추가해야 할 새 로직을 **완전히 독립된 순수 함수/메서드**로 새로 작성하고, 그 새 메서드에 TDD로 100% 단위 테스트를 작성한 뒤 레거시 메서드에서는 한 줄로 호출만 합니다.

```java
// 기존 300줄짜리 레거시 메서드 안에는 단 1줄만 추가
public void processOrder(Order order) {
    // ... 기존 레거시 로직 ...
    int extraFee = calculateRemoteAreaFee(order.getZipCode()); // Sprout Method
    order.addFee(extraFee);
    // ... 기존 레거시 로직 ...
}

// 새로 만든 순수 메서드: 단위 테스트 100% 가능
int calculateRemoteAreaFee(String zipCode) {
    if (zipCode != null && zipCode.startsWith("63")) {
        return 3000;
    }
    return 0;
}
```

### 2. Wrap Method (래핑 메서드)

기존 메서드의 내부 로직을 건드리지 않고, 기존 메서드를 `private`으로 이름을 바꾼 뒤 원래 이름의 메서드가 전후에 새 로직을 감싸도록 만듭니다.

```csharp
// 변경 전: 기존 메서드
public void Pay(Order order) { /* 기존 로직 */ }

// 변경 후: 기존 로직을 감싸는 Wrap Method
public void Pay(Order order)
{
    ValidateBlacklisted(order); // 새 로직 (단위 테스트 대상)
    DispatchPay(order);         // 기존 로직 그대로 보존
}

private void DispatchPay(Order order) { /* 기존 로직 한 글자도 안 건드림 */ }
```

---

## 15.6 자주 겪는 함정과 모범 사례

1. **테스트 없는 상태에서 "예쁘게 정리하기" 금지**: 변수명 하나, 조건문 순서 하나를 바꾸는 것조차 동작 변경 위험이 있습니다. 먼저 Seam을 최소한으로 열고 특성화 테스트가 초록불이 된 뒤에 리팩터링을 시작하세요.
2. **빅뱅 리라이트(Big Bang Rewrite)의 유혹**: 레거시 시스템을 통째로 새로 짜는 프로젝트는 대부분 기존 시스템에 쌓인 수년간의 엣지 케이스를 놓쳐 실패합니다. Characterization Test + 점진적 리팩터링(Strangler Fig 패턴)이 훨씬 안전합니다.
3. **Golden Master 파일 무검토 승인**: diff가 발생했을 때 내용을 읽지 않고 무조건 승인 파일을 덮어쓰면 버그를 새 정답으로 굳히게 됩니다. 코드 리뷰에서 승인 파일의 diff를 반드시 검토하세요.

---

## 요약

- 레거시 코드 변경의 핵심 순서는 **Seam 확보 → Characterization Test로 현재 동작 고정 → 안전한 리팩터링/기능 추가**입니다.
- **Characterization Test**는 "이상적인 동작"이 아니라 "현재 시스템의 실제 동작"을 기록하는 안전망이며, 대량 입출력 조합에는 **Approval Testing(Golden Master)**이 효율적입니다.
- 기존 호출처를 깨지 않고 테스트 지점을 여는 **Parameter Seam** / **Object Seam**을 우선 활용하세요.
- 시간이 부족할 때는 **Sprout Method**와 **Wrap Method**로 신규 로직만이라도 깔끔하게 테스트 가능한 상태로 격리하세요.

## 연습문제

1. **Characterization Test 작성**: 팀에서 자주 건드리지만 테스트가 없는 함수 하나를 골라(또는 15.2절 예제를 확장해) 최소 6개의 입력/경계값 분기를 특성화 테스트로 고정하세요.
2. **Seam 추출 리팩터링**: 전역 상태(`System.currentTimeMillis()`, `os.environ`, 싱글톤 로거 등)에 직접 의존하는 함수에 하위 호환되는 Parameter Seam을 추가해 테스트를 통과시키세요.
3. **Sprout Method 적용**: 레거시 결제 메서드에 "주말 추가 적립금 2% 계산" 기능을 본문 수정 최소화(1~2줄)로 추가하고, 새 순수 메서드에 대한 단위 테스트를 작성하세요.

[◀ 이전: 14장. 통합 테스트와 Testcontainers](ch14-통합테스트와Testcontainers.md) | [📖 목차](00-목차.md) | [다음: 16장. 코드 커버리지와 뮤테이션 테스트 ▶](ch16-코드커버리지와뮤테이션테스트.md)
