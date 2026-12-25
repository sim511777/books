# 18장. 실전 주문·결제 모듈 TDD 프로젝트

[◀ 이전: 17장. CI 파이프라인 연동과 Flaky 테스트 관리](ch17-CI파이프라인연동과Flaky테스트관리.md) | [📖 목차](00-목차.md) | [다음: 부록. 빠른 참조 치트시트와 테스트 스멜 체크리스트 ▶](appendix-부록.md)

---

지금까지 학습한 TDD 사이클, 테스트 더블, 의존성 분리, 경계값 분석, 예외 처리, 그리고 테스트 가능한 설계를 하나의 실전 도메인에 통합해 볼 차례입니다. 이 장에서는 이커머스의 핵심인 **주문·결제(Order & Payment) 모듈**을 처음부터 끝까지 **Red → Green → Refactor** 사이클을 밟아 가며 구현합니다.

언어는 가독성이 높은 **Python 3.12 + pytest**를 사용하지만, 도메인 모델·포트(인터페이스) 설계·테스트 더블 전략은 Java(JUnit 5), C++(GoogleTest), C#(xUnit)에도 그대로 이식할 수 있습니다.

---

## 18.1 요구사항 분석과 테스트 리스트 작성

구현을 시작하기 전, 요구사항을 명확히 분해하고 **테스트 리스트(Test List)** 로 만듭니다. 이것이 TDD의 설계 나침반 역할을 합니다.

### 비즈니스 요구사항

1. **주문 항목(`OrderItem`)과 금액 계산**
   - 상품명, 단가(0 이상), 수량(1 이상)을 가진다.
   - 단가가 음수이거나 수량이 1 미만이면 예외가 발생한다.
   - 소계(subtotal)는 `단가 * 수량`이다.
2. **쿠폰 할인(`Coupon`)**
   - 정액 할인(`FIXED`)과 정률 할인(`PERCENT`)을 지원한다.
   - 할인 금액은 주문 총액을 초과할 수 없다(최종 결제 금액은 최소 `0`원).
   - 정률 할인은 1% ~ 100% 범위만 허용하며 소수점 이하는 버림(`//`)한다.
   - 만료된 쿠폰은 적용할 수 없다.
3. **주문 결제 유스케이스(`OrderService.checkout`)**
   - 주문 항목이 비어 있으면 결제할 수 없다.
   - 재고 서비스(`InventoryPort`)에서 모든 항목의 재고를 확인하고 차감한다. 재고가 부족하면 결제를 호출하지 않고 예외를 발생시킨다.
   - 최종 결제 금액이 `0`원 초과일 때만 결제 게이트웨이(`PaymentGatewayPort`)를 호출한다.
   - 결제가 실패하면(예: 한도 초과) 주문을 저장하지 않고 `PaymentFailedError`를 발생시킨다.
   - 결제가 성공하면 주문 상태가 `PAID`가 되고 저장소(`OrderRepositoryPort`)에 저장되며, 영수증을 반환한다.

### 아키텍처와 의존성 경계

핵심 도메인 로직이 외부 I/O(DB, 결제 PG, 재고 API)를 전혀 모르도록 포트(Protocol)로 경계를 나눕니다.

```mermaid
flowchart LR
    T["pytest 단위 테스트"] --> S["OrderService"]
    S --> D["도메인 모델<br/>OrderItem / Coupon / Order"]
    S --> P1["InventoryPort<br/>(Fake)"]
    S --> P2["PaymentGatewayPort<br/>(Stub / Spy)"]
    S --> P3["OrderRepositoryPort<br/>(Fake)"]
```

---

## 18.2 프로젝트 구조

```text
order_tdd/
├── src/
│   └── order_payment/
│       ├── __init__.py
│       ├── domain.py        # OrderItem, Coupon, Order, 예외 정의
│       ├── ports.py         # InventoryPort, PaymentGatewayPort, OrderRepositoryPort
│       └── service.py       # OrderService (checkout 유스케이스)
└── tests/
    ├── test_domain.py       # 도메인 규칙 단위 테스트
    ├── test_service.py      # OrderService 유스케이스 단위 테스트
    └── fakes.py             # 인메모리 Fake / Stub 테스트 더블
```

---

## 18.3 사이클 1: `OrderItem` 불변식과 소계 계산

### Red: 실패하는 테스트 먼저 작성

```python
# tests/test_domain.py
import pytest
from order_payment.domain import OrderItem

def test_order_item_subtotal():
    item = OrderItem(name="기계식 키보드", unit_price=120_000, quantity=2)
    assert item.subtotal == 240_000

@pytest.mark.parametrize("price, quantity", [
    (-1, 1),
    (10_000, 0),
    (10_000, -3),
])
def test_order_item_invalid_values_raise_error(price: int, quantity: int):
    with pytest.raises(ValueError):
        OrderItem(name="잘못된 상품", unit_price=price, quantity=quantity)
```

아직 `OrderItem`이 없으므로 `pytest`는 `ModuleNotFoundError`로 실패(Red)합니다.

### Green: 테스트를 통과하는 최소 구현

```python
# src/order_payment/domain.py
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum


class OrderStatus(Enum):
    PENDING = "PENDING"
    PAID = "PAID"


class OrderError(Exception):
    """주문·결제 도메인 기본 예외."""


class EmptyOrderError(OrderError):
    pass


class ExpiredCouponError(OrderError):
    pass


class OutOfStockError(OrderError):
    pass


class PaymentFailedError(OrderError):
    pass


@dataclass(frozen=True)
class OrderItem:
    name: str
    unit_price: int
    quantity: int

    def __post_init__(self) -> None:
        if self.unit_price < 0:
            raise ValueError("단가는 0 이상이어야 합니다.")
        if self.quantity < 1:
            raise ValueError("수량은 1 이상이어야 합니다.")

    @property
    def subtotal(self) -> int:
        return self.unit_price * self.quantity
```

`pytest tests/test_domain.py`를 실행해 초록불(Green)을 확인합니다.

---

## 18.4 사이클 2: `Coupon` 할인 규칙과 경계값

### Red: 정액, 정률, 초과 할인, 만료 경계값 테스트

```python
# tests/test_domain.py (추가)
from datetime import datetime
from order_payment.domain import Coupon, DiscountType, ExpiredCouponError

NOW = datetime(2026, 6, 1, 12, 0, 0)

def test_fixed_coupon_discount():
    coupon = Coupon(
        code="WELCOME5000",
        discount_type=DiscountType.FIXED,
        value=5_000,
        expires_at=datetime(2026, 6, 2, 0, 0, 0),
    )
    assert coupon.apply_to(20_000, now=NOW) == 15_000

def test_fixed_coupon_cannot_exceed_total():
    coupon = Coupon(
        code="BIG",
        discount_type=DiscountType.FIXED,
        value=50_000,
        expires_at=datetime(2026, 6, 2, 0, 0, 0),
    )
    assert coupon.apply_to(12_000, now=NOW) == 0

def test_percent_coupon_truncates_fraction():
    coupon = Coupon(
        code="TEN",
        discount_type=DiscountType.PERCENT,
        value=10,
        expires_at=datetime(2026, 6, 2, 0, 0, 0),
    )
    assert coupon.apply_to(1_005, now=NOW) == 905  # 1005 - 100 = 905

def test_expired_coupon_raises_error():
    coupon = Coupon(
        code="OLD",
        discount_type=DiscountType.FIXED,
        value=1_000,
        expires_at=NOW,  # 현재 시각과 같으면 만료 경계
    )
    with pytest.raises(ExpiredCouponError):
        coupon.apply_to(10_000, now=NOW)
```

### Green & Refactor: `Coupon` 구현

`now` 파라미터를 외부에서 주입받아 시간 의존성을 완전히 제거합니다(17장에서 다룬 Flaky 방지 원칙 적용).

```python
# src/order_payment/domain.py (추가)
class DiscountType(Enum):
    FIXED = "FIXED"
    PERCENT = "PERCENT"


@dataclass(frozen=True)
class Coupon:
    code: str
    discount_type: DiscountType
    value: int
    expires_at: datetime

    def __post_init__(self) -> None:
        if self.value < 0:
            raise ValueError("할인 값은 0 이상이어야 합니다.")
        if self.discount_type is DiscountType.PERCENT and not (1 <= self.value <= 100):
            raise ValueError("정률 할인은 1~100 사이여야 합니다.")

    def discount_amount(self, total: int, now: datetime) -> int:
        if now >= self.expires_at:
            raise ExpiredCouponError(f"만료된 쿠폰입니다: {self.code}")
        if self.discount_type is DiscountType.FIXED:
            return min(self.value, total)
        return (total * self.value) // 100

    def apply_to(self, total: int, now: datetime) -> int:
        return max(total - self.discount_amount(total, now), 0)
```

`Order` 애그리거트도 깔끔하게 추가합니다.

```python
# src/order_payment/domain.py (추가)
@dataclass
class Order:
    order_id: str
    items: list[OrderItem]
    status: OrderStatus = OrderStatus.PENDING
    total_amount: int = field(init=False)
    paid_amount: int = field(init=False)

    def __post_init__(self) -> None:
        if not self.items:
            raise EmptyOrderError("주문 항목이 비어 있습니다.")
        self.total_amount = sum(item.subtotal for item in self.items)
        self.paid_amount = self.total_amount

    def apply_coupon(self, coupon: Coupon, now: datetime) -> None:
        self.paid_amount = coupon.apply_to(self.total_amount, now=now)

    def mark_paid(self) -> None:
        self.status = OrderStatus.PAID
```

---

## 18.5 사이클 3: 포트 정의와 인메모리 테스트 더블

실제 DB나 PG사 연동 없이 `OrderService`의 모든 시나리오를 밀리초 단위로 검증하기 위해 `Protocol` 포트와 `Fake` 구현체를 만듭니다.

```python
# src/order_payment/ports.py
from dataclasses import dataclass
from typing import Protocol
from .domain import Order, OrderItem


@dataclass(frozen=True)
class PaymentResult:
    success: bool
    transaction_id: str = ""
    failure_reason: str = ""


class InventoryPort(Protocol):
    def reserve(self, items: list[OrderItem]) -> bool: ...
    def release(self, items: list[OrderItem]) -> None: ...


class PaymentGatewayPort(Protocol):
    def charge(self, order_id: str, amount: int) -> PaymentResult: ...


class OrderRepositoryPort(Protocol):
    def save(self, order: Order) -> None: ...
    def find_by_id(self, order_id: str) -> Order | None: ...
```

```python
# tests/fakes.py
from order_payment.domain import Order, OrderItem
from order_payment.ports import PaymentResult


class FakeInventory:
    def __init__(self, stock: dict[str, int]):
        self.stock = dict(stock)

    def reserve(self, items: list[OrderItem]) -> bool:
        for item in items:
            if self.stock.get(item.name, 0) < item.quantity:
                return False
        for item in items:
            self.stock[item.name] -= item.quantity
        return True

    def release(self, items: list[OrderItem]) -> None:
        for item in items:
            self.stock[item.name] = self.stock.get(item.name, 0) + item.quantity


class StubPaymentGateway:
    def __init__(self, result: PaymentResult):
        self.result = result
        self.charges: list[tuple[str, int]] = []

    def charge(self, order_id: str, amount: int) -> PaymentResult:
        self.charges.append((order_id, amount))
        return self.result


class FakeOrderRepository:
    def __init__(self):
        self.orders: dict[str, Order] = {}

    def save(self, order: Order) -> None:
        self.orders[order.order_id] = order

    def find_by_id(self, order_id: str) -> Order | None:
        return self.orders.get(order_id)
```

---

## 18.6 사이클 4: `OrderService.checkout` 유스케이스 TDD

이제 핵심 오케스트레이션 로직을 테스트부터 작성합니다. **정상 결제**, **재고 부족**, **결제 실패 시 재고 롤백**, **0원 전액 쿠폰 결제(PG 미호출)** 네 가지 시나리오를 모두 검증합니다.

### Red: 서비스 테스트 작성

```python
# tests/test_service.py
from datetime import datetime
import pytest

from order_payment.domain import (
    Coupon,
    DiscountType,
    OrderItem,
    OrderStatus,
    OutOfStockError,
    PaymentFailedError,
)
from order_payment.ports import PaymentResult
from order_payment.service import OrderService
from fakes import FakeInventory, FakeOrderRepository, StubPaymentGateway

NOW = datetime(2026, 6, 1, 12, 0, 0)


def build_service(
    stock: dict[str, int],
    payment_result: PaymentResult = PaymentResult(success=True, transaction_id="tx-100"),
):
    inventory = FakeInventory(stock)
    gateway = StubPaymentGateway(payment_result)
    repository = FakeOrderRepository()
    service = OrderService(
        inventory=inventory,
        payment_gateway=gateway,
        repository=repository,
        clock=lambda: NOW,
    )
    return service, inventory, gateway, repository


def test_checkout_success_charges_and_saves_paid_order():
    service, inventory, gateway, repository = build_service({"키보드": 5})
    items = [OrderItem("키보드", 100_000, 2)]
    coupon = Coupon("SAVE10", DiscountType.PERCENT, 10, datetime(2026, 6, 10))

    order = service.checkout(order_id="ORD-1", items=items, coupon=coupon)

    assert order.status is OrderStatus.PAID
    assert order.total_amount == 200_000
    assert order.paid_amount == 180_000
    assert inventory.stock["키보드"] == 3
    assert gateway.charges == [("ORD-1", 180_000)]
    assert repository.find_by_id("ORD-1") is order


def test_checkout_out_of_stock_skips_payment_and_save():
    service, inventory, gateway, repository = build_service({"키보드": 1})
    items = [OrderItem("키보드", 100_000, 2)]

    with pytest.raises(OutOfStockError):
        service.checkout(order_id="ORD-2", items=items)

    assert inventory.stock["키보드"] == 1
    assert gateway.charges == []
    assert repository.find_by_id("ORD-2") is None


def test_checkout_payment_failure_releases_reserved_inventory():
    service, inventory, gateway, repository = build_service(
        stock={"키보드": 5},
        payment_result=PaymentResult(success=False, failure_reason="한도 초과"),
    )
    items = [OrderItem("키보드", 100_000, 2)]

    with pytest.raises(PaymentFailedError, match="한도 초과"):
        service.checkout(order_id="ORD-3", items=items)

    assert inventory.stock["키보드"] == 5  # 재고 원복 확인!
    assert repository.find_by_id("ORD-3") is None


def test_checkout_zero_amount_skips_payment_gateway():
    service, inventory, gateway, repository = build_service({"스티커": 10})
    items = [OrderItem("스티커", 5_000, 1)]
    coupon = Coupon("FREE", DiscountType.FIXED, 10_000, datetime(2026, 6, 10))

    order = service.checkout(order_id="ORD-4", items=items, coupon=coupon)

    assert order.paid_amount == 0
    assert order.status is OrderStatus.PAID
    assert gateway.charges == []  # 0원이면 외부 PG 호출 안 함
    assert inventory.stock["스티커"] == 9
    assert repository.find_by_id("ORD-4") is order
```

### Green & Refactor: `OrderService` 구현

```python
# src/order_payment/service.py
from collections.abc import Callable
from datetime import datetime

from .domain import (
    Coupon,
    Order,
    OrderItem,
    OutOfStockError,
    PaymentFailedError,
)
from .ports import InventoryPort, OrderRepositoryPort, PaymentGatewayPort


class OrderService:
    def __init__(
        self,
        inventory: InventoryPort,
        payment_gateway: PaymentGatewayPort,
        repository: OrderRepositoryPort,
        clock: Callable[[], datetime] = datetime.now,
    ) -> None:
        self._inventory = inventory
        self._payment_gateway = payment_gateway
        self._repository = repository
        self._clock = clock

    def checkout(
        self,
        order_id: str,
        items: list[OrderItem],
        coupon: Coupon | None = None,
    ) -> Order:
        order = Order(order_id=order_id, items=items)
        if coupon is not None:
            order.apply_coupon(coupon, now=self._clock())

        if not self._inventory.reserve(order.items):
            raise OutOfStockError(f"재고가 부족합니다: {order.order_id}")

        try:
            self._process_payment(order)
        except Exception:
            self._inventory.release(order.items)
            raise

        order.mark_paid()
        self._repository.save(order)
        return order

    def _process_payment(self, order: Order) -> None:
        if order.paid_amount == 0:
            return
        result = self._payment_gateway.charge(order.order_id, order.paid_amount)
        if not result.success:
            raise PaymentFailedError(result.failure_reason or "결제에 실패했습니다.")
```

### 실행 결과 확인

```bash
pytest -v --cov=src/order_payment --cov-branch
```

```text
tests/test_domain.py::test_order_item_subtotal PASSED                    [ 11%]
tests/test_domain.py::test_order_item_invalid_values_raise_error[-1-1] PASSED
tests/test_domain.py::test_order_item_invalid_values_raise_error[10000-0] PASSED
tests/test_domain.py::test_order_item_invalid_values_raise_error[10000--3] PASSED
tests/test_domain.py::test_fixed_coupon_discount PASSED                  [ 44%]
tests/test_domain.py::test_fixed_coupon_cannot_exceed_total PASSED       [ 55%]
tests/test_domain.py::test_percent_coupon_truncates_fraction PASSED      [ 66%]
tests/test_domain.py::test_expired_coupon_raises_error PASSED            [ 77%]
tests/test_service.py::test_checkout_success_charges_and_saves_paid_order PASSED
tests/test_service.py::test_checkout_out_of_stock_skips_payment_and_save PASSED
tests/test_service.py::test_checkout_payment_failure_releases_reserved_inventory PASSED
tests/test_service.py::test_checkout_zero_amount_skips_payment_gateway PASSED

========================= 12 passed in 0.04s =========================
```

> [!IMPORTANT]
> 리팩터링 과정에서 눈여겨볼 설계 포인트입니다.
> 1. `OrderItem`, `Coupon`, `Order`가 **스스로의 불변식**을 지키므로 서비스 계층이 비대해지지 않습니다.
> 2. `FakeInventory`와 `FakeOrderRepository` 덕분에 Mock의 호출 순서를 깨지기 쉽게 검증할 필요 없이 **최종 상태**(재고 복구 여부, 저장 여부)를 명확히 검증합니다.
> 3. `clock` 주입으로 만료 경계값 테스트가 언제 실행해도 동일한 결과를 보장합니다.

---

## 18.7 다음 단계: 통합 테스트로의 확장

단위 테스트가 도메인 규칙과 유스케이스 흐름을 0.04초 만에 검증해 주었다면, 다음 단계는 **얇은 통합 테스트**로 실제 어댑터가 포트 계약을 지키는지 확인하는 것입니다(14장 참고).

1. `PostgresOrderRepository` 어댑터를 Testcontainers PostgreSQL과 연결해 `save()` / `find_by_id()` 계약 테스트를 작성합니다.
2. `HttpPaymentGateway` 어댑터를 로컬 HTTP 목 서버(WireMock / `pytest-httpserver`)와 연결해 200 성공, 402 한도 초과, 타임아웃 응답을 검증합니다.
3. 전체 흐름을 CI 파이프라인(17장)의 Fast Gate(단위)와 PR Check(통합)로 분리해 자동화합니다.

---

## 요약

- 실전 TDD는 **요구사항 → 테스트 리스트 → 도메인 규칙(Red/Green/Refactor) → 포트/테스트 더블 → 유스케이스 조립** 순서로 자연스럽게 설계를 이끌어 냅니다.
- 외부 의존성(재고, 결제 PG, 저장소, 시계)을 `Protocol`/인터페이스로 분리하면 Mock 남용 없이 상태 기반의 깔끔한 단위 테스트를 작성할 수 있습니다.
- 결제 실패 시 **재고 원복(`release`)**, **0원 결제 시 PG 미호출**, **쿠폰 만료 경계(`now >= expires_at`)** 같은 실제 운영 사고 지점을 TDD 테스트로 사전에 차단할 수 있습니다.

---

## 연습문제

1. **중복 결제 방지(Idempotency)**: 동일한 `order_id`로 `checkout()`을 두 번 호출했을 때 중복 결제가 일어나지 않고 기존 주문을 반환하거나 `DuplicateOrderError`가 발생하도록 TDD 사이클로 기능을 추가하세요.
2. **부분 취소/환불 기능**: `OrderService.refund(order_id, reason)` 메서드를 추가하세요. 이미 결제된(`PAID`) 주문만 환불할 수 있고, 환불 성공 시 재고가 복구되며 주문 상태가 `REFUNDED`로 바뀌는 테스트를 먼저 작성하세요.
3. **PG 타임아웃 예외 복구**: `payment_gateway.charge()`가 `TimeoutError`를 던질 때에도 예약된 재고가 정확히 원복(`release`)되는지 검증하는 테스트를 추가하고, 필요하면 코드를 보강하세요.
4. **다른 언어로 포팅**: 본 장의 `OrderItem`, `Coupon`, `OrderService` 중 하나를 골라 JUnit 5(Java), GoogleTest(C++), xUnit(C#) 중 본인의 주력 언어로 TDD 포팅해 보세요.

---

[◀ 이전: 17장. CI 파이프라인 연동과 Flaky 테스트 관리](ch17-CI파이프라인연동과Flaky테스트관리.md) | [📖 목차](00-목차.md) | [다음: 부록. 빠른 참조 치트시트와 테스트 스멜 체크리스트 ▶](appendix-부록.md)
