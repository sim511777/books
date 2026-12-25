# 9장. DDD 전술적 설계 — 엔티티, 값 객체, 애그리거트

[◀ 이전: 8장. Bounded Context와 Context Map](ch08-BoundedContext와ContextMap.md) | [📖 목차](00-목차.md) | [다음: 10장. 도메인 이벤트와 리포지토리 패턴 ▶](ch10-도메인이벤트와리포지토리패턴.md)

---

8장에서 Bounded Context라는 **큰 경계**를 그었다면, 이제 그 경계 안쪽의 코드를 어떻게 구조화할지 다룰 차례다. 많은 프로젝트가 DDD를 표방하면서도 실제로는 데이터베이스 테이블을 그대로 복사한 getter/setter 데이터 덩어리(DTO)만 만들고, 모든 비즈니스 규칙을 거대한 `OrderService`에 절차적으로 몰아넣는 함정에 빠진다. 이를 **빈약한 도메인 모델(Anemic Domain Model)**이라 부른다.

**DDD 전술적 설계(Tactical Design)**의 목표는 비즈니스 규칙과 불변식(Invariant)을 도메인 객체 자체에 캡슐화하여, **유효하지 않은 상태가 애초에 메모리에 존재할 수 없는 풍부한 도메인 모델(Rich Domain Model)**을 만드는 것이다. 이 장에서는 그 핵심 빌딩 블록인 **값 객체(Value Object)**, **엔티티(Entity)**, **애그리거트(Aggregate)**, **도메인 서비스(Domain Service)**를 실전 코드와 함께 깊이 살펴본다.

---

## 1. 빈약한 도메인 모델 vs 풍부한 도메인 모델

```typescript
// ❌ 빈약한 도메인 모델: 아무나 상태를 바꿀 수 있고 불변식이 곳곳에 흩어짐
interface AnemicOrder {
  id: string;
  status: string; // 'DRAFT' | 'PAID' | 'SHIPPED' | 'CANCELLED'
  items: { price: number; qty: number }[];
  totalAmount: number;
}

// 서비스마다 중복되는 검증 로직
function cancelOrderInService(order: AnemicOrder) {
  if (order.status === 'SHIPPED') throw new Error('이미 배송됨');
  order.status = 'CANCELLED'; // 다른 개발자가 직접 order.status = 'CANCELLED' 하면 우회 가능
}
```

빈약한 모델은 프로젝트가 커질수록 다음과 같은 문제를 일으킨다.
- 같은 비즈니스 규칙(예: "배송 시작 후에는 취소 불가")이 5개 서비스에 중복 작성되고, 결국 한 곳에서 누락되어 버그가 발생한다.
- 코드만 봐서는 도메인의 상태 전이 규칙을 파악할 수 없고, 모든 서비스 파일을 뒤져야 한다.
- 데이터 무결성이 애플리케이션 로직의 "선의"에 의존한다.

반면 **풍부한 도메인 모델**에서는 `order.cancel()`처럼 **유비쿼터스 언어를 메서드로 드러내고**, 객체 스스로 불변식을 검증하며 상태 전이를 통제한다.

---

## 2. 전술적 빌딩 블록 한눈에 보기

| 빌딩 블록 | 동등성 기준 | 가변성 | 핵심 역할 | 이커머스 예시 |
| :--- | :--- | :--- | :--- | :--- |
| **값 객체 (Value Object)** | 속성 값 전체 | 불변 (Immutable) | 개념의 측정·설명·표현, 자가 검증 | `Money`, `ShippingAddress`, `Quantity`, `Sku` |
| **엔티티 (Entity)** | 고유 식별자 (ID) | 가변 (통제된 전이) | 연속적인 생명주기와 상태 변화 관리 | `Order`, `OrderLine`, `Shipment` |
| **애그리거트 루트 (Aggregate Root)** | 고유 식별자 (ID) | 가변 (트랜잭션 단위) | 일관성 경계의 유일한 진입점, 불변식 수호 | `Order` (내부 `OrderLine` 보호) |
| **도메인 서비스 (Domain Service)** | 상태 없음 (Stateless) | 무상태 | 단일 엔티티에 두기 어색한 복합 도메인 규칙 | `DiscountCalculator`, `PricingPolicy` |

---

## 3. 값 객체(Value Object): 원시 타입 집착에서 벗어나기

초보 설계에서 가장 흔한 실수는 금액, 수량, 이메일, 우편번호를 모두 `number`나 `string`으로 다루는 **원시 타입 집착(Primitive Obsession)**이다. `function applyDiscount(price: number, rate: number)`는 파라미터 순서가 바뀌어도 컴파일러가 잡지 못하며, 음수 금액이 들어오는 것을 막기 위해 모든 함수에 방어 코드를 써야 한다.

### 3.1 값 객체의 4대 특성

1. **불변성(Immutability)**: 생성 이후 내부 값을 바꿀 수 없다. 연산 결과는 항상 새로운 값 객체를 반환한다.
2. **값 기반 동등성(Structural Equality)**: 두 객체의 모든 속성 값이 같으면 같은 객체로 취급한다(`1000 KRW === 1000 KRW`).
3. **자가 검증(Self-Validation)**: 생성 시점에 유효성을 검사하므로, 존재하는 모든 인스턴스는 항상 유효하다.
4. **부수 효과 없는 연산(Side-Effect-Free Behavior)**: `add`, `multiply` 같은 도메인 연산이 기존 인스턴스를 훼손하지 않고 새 값을 돌려준다.

### 3.2 `Money`와 `ShippingAddress` 구현

```typescript
export type Currency = 'KRW' | 'USD';

export class Money {
  private constructor(
    public readonly amount: number,
    public readonly currency: Currency
  ) {
    Object.freeze(this);
  }

  static of(amount: number, currency: Currency = 'KRW'): Money {
    if (!Number.isFinite(amount) || !Number.isInteger(amount)) {
      throw new Error(`금액은 정수여야 합니다: ${amount}`);
    }
    if (amount < 0) {
      throw new Error(`금액은 0 이상이어야 합니다: ${amount}`);
    }
    return new Money(amount, currency);
  }

  static zero(currency: Currency = 'KRW'): Money {
    return new Money(0, currency);
  }

  add(other: Money): Money {
    this.assertSameCurrency(other);
    return Money.of(this.amount + other.amount, this.currency);
  }

  subtract(other: Money): Money {
    this.assertSameCurrency(other);
    if (this.amount < other.amount) {
      throw new Error(`차감 결과 금액이 음수가 될 수 없습니다: ${this.amount} - ${other.amount}`);
    }
    return Money.of(this.amount - other.amount, this.currency);
  }

  multiply(quantity: number): Money {
    if (!Number.isInteger(quantity) || quantity < 0) {
      throw new Error(`곱할 수량은 0 이상의 정수여야 합니다: ${quantity}`);
    }
    return Money.of(this.amount * quantity, this.currency);
  }

  equals(other: Money): boolean {
    return this.amount === other.amount && this.currency === other.currency;
  }

  private assertSameCurrency(other: Money): void {
    if (this.currency !== other.currency) {
      throw new Error(`통화가 일치하지 않습니다: ${this.currency} vs ${other.currency}`);
    }
  }

  toString(): string {
    return `${this.amount.toLocaleString('ko-KR')} ${this.currency}`;
  }
}

export class ShippingAddress {
  private constructor(
    public readonly recipientName: string,
    public readonly postalCode: string,
    public readonly roadAddress: string,
    public readonly detailAddress: string
  ) {
    Object.freeze(this);
  }

  static create(params: {
    recipientName: string;
    postalCode: string;
    roadAddress: string;
    detailAddress: string;
  }): ShippingAddress {
    if (!params.recipientName.trim()) {
      throw new Error('수령인 이름은 필수입니다.');
    }
    if (!/^\d{5}$/.test(params.postalCode)) {
      throw new Error(`우편번호는 5자리 숫자여야 합니다: ${params.postalCode}`);
    }
    if (!params.roadAddress.trim()) {
      throw new Error('도로명 주소는 필수입니다.');
    }
    return new ShippingAddress(
      params.recipientName.trim(),
      params.postalCode,
      params.roadAddress.trim(),
      params.detailAddress.trim()
    );
  }

  equals(other: ShippingAddress): boolean {
    return (
      this.recipientName === other.recipientName &&
      this.postalCode === other.postalCode &&
      this.roadAddress === other.roadAddress &&
      this.detailAddress === other.detailAddress
    );
  }
}
```

> [!TIP]
> 값 객체는 `private constructor`와 정적 팩토리 메서드(`Money.of`, `ShippingAddress.create`)로 생성 경로를 하나로 모으면, 유효성 검증을 우회해 잘못된 객체를 만드는 실수를 컴파일 타임에 방지할 수 있다.

---

## 4. 엔티티(Entity)와 식별자(Identity)

**엔티티**는 속성 값이 바뀌더라도 **고유 식별자(ID)**가 같으면 동일한 객체로 취급되는 모델이다. 예를 들어 주문(`Order`)의 배송지가 바뀌거나 상태가 `PENDING_PAYMENT`에서 `PAID`로 바뀌어도 주문번호 `ORD-2026-0001`은 여전히 같은 주문이다.

### 4.1 강타입 식별자(Strongly-Typed ID)

TypeScript나 Java/Kotlin에서 모든 ID를 `string`으로 두면 `orderId` 자리에 `customerId`를 잘못 넘겨도 컴파일 오류가 나지 않는다. 값 객체 기반의 강타입 ID로 이를 원천 차단할 수 있다.

```typescript
export class OrderId {
  private constructor(public readonly value: string) {
    Object.freeze(this);
  }

  static of(value: string): OrderId {
    if (!value || !value.trim()) {
      throw new Error('OrderId는 비어 있을 수 없습니다.');
    }
    return new OrderId(value.trim());
  }

  equals(other: OrderId): boolean {
    return this.value === other.value;
  }
}
```

---

## 5. 애그리거트(Aggregate)와 불변식 수호

**애그리거트**는 **데이터 변경의 단위로 취급되는 연관된 엔티티·값 객체의 묶음**이다. 각 애그리거트에는 단 하나의 **애그리거트 루트(Aggregate Root)**가 있으며, 외부의 모든 객체는 반드시 루트를 통해서만 내부에 접근하고 상태를 변경할 수 있다.

```mermaid
flowchart TB
    subgraph OrderAggregate["Order Aggregate (트랜잭션 일관성 경계)"]
        Root["<<Aggregate Root>><br/>Order<br/>- id: OrderId<br/>- status: OrderStatus<br/>- totalAmount: Money"]
        Line1["<<Entity / VO>><br/>OrderLine<br/>- sku: string<br/>- quantity: number<br/>- unitPrice: Money"]
        Addr["<<Value Object>><br/>ShippingAddress"]
        Root --> Line1
        Root --> Addr
    end

    Customer["Customer Aggregate<br/>(customerId로만 참조)"]
    Product["Product Aggregate<br/>(sku로만 참조)"]

    Root -.->|"ID 참조 (customerId)"| Customer
    Line1 -.->|"ID 참조 (sku)"| Product
```

### 5.1 Vaughn Vernon의 애그리거트 설계 4원칙

1. **진정한 불변식(True Invariants)을 일관성 경계 안에서 보호하라**: 즉시 일관성을 지켜야 하는 규칙(예: "주문 총액은 항상 주문 항목 합계와 일치한다", "주문 항목은 최소 1개 이상 최대 20개 이하이다")만 같은 애그리거트에 묶는다.
2. **애그리거트는 최대한 작게 설계하라**: 거대한 애그리거트(예: `Customer` 안에 수천 개의 `Order` 목록을 통째로 보유)는 메모리 낭비, DB 락 경합, 낙관적 락 충돌을 유발한다.
3. **다른 애그리거트는 객체 참조가 아니라 ID로만 참조하라**: `Order`는 `Customer` 객체를 직접 보유하지 않고 `customerId: string`만 가진다. 그래야 애그리거트 경계와 트랜잭션 범위가 명확해진다.
4. **애그리거트 바깥의 변경은 결과적 일관성(Eventual Consistency)을 사용하라**: 한 트랜잭션에서 여러 애그리거트를 동시에 수정하기보다, 도메인 이벤트(10장)를 발행해 다른 애그리거트가 비동기(또는 별도 트랜잭션)로 반응하게 설계한다.

### 5.2 `Order` 애그리거트 루트 구현

다음 코드는 주문 생성, 품목 추가/변경, 결제 완료, 배송 시작, 취소의 전 생명주기에서 비즈니스 불변식을 스스로 지키는 `Order` 애그리거트다.

```typescript
export type OrderStatus = 'PENDING_PAYMENT' | 'PAID' | 'SHIPPED' | 'CANCELLED';

export interface OrderLineProps {
  readonly sku: string;
  readonly productName: string;
  readonly unitPrice: Money;
  readonly quantity: number;
}

export class OrderLine {
  private constructor(
    public readonly sku: string,
    public readonly productName: string,
    public readonly unitPrice: Money,
    public readonly quantity: number
  ) {
    Object.freeze(this);
  }

  static create(props: OrderLineProps): OrderLine {
    if (!props.sku.trim()) throw new Error('SKU는 필수입니다.');
    if (!Number.isInteger(props.quantity) || props.quantity < 1) {
      throw new Error(`주문 수량은 1 이상의 정수여야 합니다: ${props.quantity}`);
    }
    if (props.quantity > 99) {
      throw new Error(`단일 품목 최대 주문 수량(99개)을 초과했습니다: ${props.quantity}`);
    }
    return new OrderLine(props.sku, props.productName, props.unitPrice, props.quantity);
  }

  get lineTotal(): Money {
    return this.unitPrice.multiply(this.quantity);
  }
}

export class Order {
  private static readonly MAX_DISTINCT_ITEMS = 20;

  private _status: OrderStatus;
  private _lines: OrderLine[];
  private _shippingAddress: ShippingAddress;
  private _discountAmount: Money;

  private constructor(
    public readonly id: OrderId,
    public readonly customerId: string,
    lines: OrderLine[],
    shippingAddress: ShippingAddress,
    status: OrderStatus = 'PENDING_PAYMENT',
    discountAmount: Money = Money.zero('KRW')
  ) {
    if (lines.length === 0) {
      throw new Error('주문에는 최소 1개 이상의 품목이 포함되어야 합니다.');
    }
    if (lines.length > Order.MAX_DISTINCT_ITEMS) {
      throw new Error(`한 번에 최대 ${Order.MAX_DISTINCT_ITEMS}개 품목만 주문할 수 있습니다.`);
    }
    this._lines = [...lines];
    this._shippingAddress = shippingAddress;
    this._status = status;
    this._discountAmount = discountAmount;
  }

  static place(params: {
    id: OrderId;
    customerId: string;
    lines: OrderLine[];
    shippingAddress: ShippingAddress;
  }): Order {
    if (!params.customerId.trim()) {
      throw new Error('customerId는 필수입니다.');
    }
    return new Order(params.id, params.customerId, params.lines, params.shippingAddress);
  }

  // 외부에서 내부 배열을 직접 수정하지 못하도록 방어적 복사본 반환
  get lines(): readonly OrderLine[] {
    return [...this._lines];
  }

  get status(): OrderStatus {
    return this._status;
  }

  get shippingAddress(): ShippingAddress {
    return this._shippingAddress;
  }

  get subtotal(): Money {
    return this._lines.reduce(
      (acc, line) => acc.add(line.lineTotal),
      Money.zero('KRW')
    );
  }

  get discountAmount(): Money {
    return this._discountAmount;
  }

  get totalAmount(): Money {
    return this.subtotal.subtract(this._discountAmount);
  }

  applyDiscount(discount: Money): void {
    this.assertModifiable('할인 적용');
    if (discount.amount > this.subtotal.amount) {
      throw new Error('할인 금액이 주문 합계를 초과할 수 없습니다.');
    }
    this._discountAmount = discount;
  }

  changeShippingAddress(newAddress: ShippingAddress): void {
    if (this._status === 'SHIPPED' || this._status === 'CANCELLED') {
      throw new Error(`현재 상태(${this._status})에서는 배송지를 변경할 수 없습니다.`);
    }
    this._shippingAddress = newAddress;
  }

  markAsPaid(): void {
    if (this._status !== 'PENDING_PAYMENT') {
      throw new Error(`결제 대기 상태에서만 결제 완료 처리할 수 있습니다. 현재 상태: ${this._status}`);
    }
    this._status = 'PAID';
  }

  startShipping(): void {
    if (this._status !== 'PAID') {
      throw new Error(`결제 완료 상태에서만 배송을 시작할 수 있습니다. 현재 상태: ${this._status}`);
    }
    this._status = 'SHIPPED';
  }

  cancel(): void {
    if (this._status === 'SHIPPED') {
      throw new Error('이미 배송이 시작된 주문은 취소할 수 없습니다.');
    }
    if (this._status === 'CANCELLED') {
      throw new Error('이미 취소된 주문입니다.');
    }
    this._status = 'CANCELLED';
  }

  private assertModifiable(action: string): void {
    if (this._status !== 'PENDING_PAYMENT') {
      throw new Error(`결제 대기 상태에서만 '${action}'이 가능합니다. 현재 상태: ${this._status}`);
    }
  }
}
```

### 5.3 사용 예시 및 불변식 검증

```typescript
const order = Order.place({
  id: OrderId.of('ORD-2026-0001'),
  customerId: 'CUST-42',
  lines: [
    OrderLine.create({
      sku: 'BOOK-ARCH-01',
      productName: '소프트웨어 아키텍처 실무',
      unitPrice: Money.of(32000),
      quantity: 2,
    }),
  ],
  shippingAddress: ShippingAddress.create({
    recipientName: '홍길동',
    postalCode: '06236',
    roadAddress: '서울시 강남구 테헤란로 123',
    detailAddress: '8층 801호',
  }),
});

order.applyDiscount(Money.of(4000));
console.log('결제 예정 금액:', order.totalAmount.toString()); // 60,000 KRW

order.markAsPaid();
order.startShipping();
// order.cancel(); -> Error: 이미 배송이 시작된 주문은 취소할 수 없습니다.
```

---

## 6. 도메인 서비스(Domain Service)는 언제 사용하는가?

비즈니스 로직이 본질적으로 **단일 엔티티나 값 객체에 속하지 않거나, 여러 도메인 개념의 조합**을 필요로 할 때 도메인 서비스를 사용한다. 반면 데이터베이스 조회·트랜잭션 시작·외부 API 호출·이메일 발송 같은 오케스트레이션은 **애플리케이션 서비스(Application Service / Use Case)**의 책임이다.

| 구분 | 도메인 서비스 (Domain Service) | 애플리케이션 서비스 (Use Case) |
| :--- | :--- | :--- |
| 위치 | Domain 계층 | Application 계층 |
| I/O·인프라 의존 | 없음 (100% 순수 로직) | 리포지토리, 메시지 브로커, 트랜잭션 조율 |
| 책임 | 비즈니스 계산·규칙 판정 | 유스케이스 흐름 제어 및 애그리거트 로드/저장 |
| 예시 | `MemberGradeDiscountPolicy` | `PlaceOrderUseCase` |

```typescript
export type MemberGrade = 'BASIC' | 'GOLD' | 'VIP';

export class MemberGradeDiscountPolicy {
  calculate(subtotal: Money, grade: MemberGrade): Money {
    const rateMap: Record<MemberGrade, number> = {
      BASIC: 0,
      GOLD: 0.05,
      VIP: 0.1,
    };
    const discount = Math.floor(subtotal.amount * rateMap[grade]);
    return Money.of(discount, subtotal.currency);
  }
}
```

---

## 7. 흔한 실수와 안티패턴

1. **공개 setter 남발**: `order.setStatus('SHIPPED')`를 열어두면 상태 머신 검증이 무력화된다. 항상 의도를 드러내는 메서드(`startShipping()`, `cancel()`)를 제공한다.
2. **내부 컬렉션 직접 노출**: `get lines(): OrderLine[]`로 원본 배열을 그대로 반환하면 외부에서 `order.lines.push(...)`로 최대 품목 수 불변식을 깨뜨릴 수 있다. 항상 `readonly` 방어 복사본을 반환한다.
3. **ORM 엔티티에 도메인 모델을 억지로 끼워 맞추기**: 단순한 경우 같은 클래스를 쓸 수 있지만, 복잡한 도메인에서는 ORM 제약(기본 생성자 필수, public 필드, 지연 로딩 프록시)이 도메인 순수성을 해치므로 **영속성 모델(Persistence Model)과 도메인 모델을 분리**해 매퍼로 변환한다.
4. **지나치게 큰 애그리거트**: "조회 화면에 필요하니까"라는 이유로 연관 엔티티를 모두 한 애그리거트에 넣지 마라. 조회용 데이터는 별도의 읽기 모델(11장 CQRS)로 해결한다.

---

## 요약

- **풍부한 도메인 모델**은 비즈니스 규칙과 불변식을 객체 내부에 캡슐화하여, 유효하지 않은 상태가 생성·유지되는 것을 막는다.
- **값 객체(Value Object)**는 불변성, 값 기반 동등성, 자가 검증으로 원시 타입 집착을 제거한다.
- **엔티티(Entity)**는 고유 식별자(강타입 ID)로 연속성과 생명주기를 추적한다.
- **애그리거트(Aggregate)**는 트랜잭션 일관성 경계이며, 모든 변경은 애그리거트 루트를 통해서만 수행한다. 다른 애그리거트는 **ID로만 참조**하고 작게 유지한다.
- 여러 객체에 걸친 순수 비즈니스 계산은 무상태 **도메인 서비스**에 둔다.

## 연습문제

1. **값 객체 설계**: 이커머스에서 사용할 `Email`과 `DateRange`(시작일·종료일) 값 객체를 TypeScript로 구현해 보자. `DateRange`는 종료일이 시작일보다 빠를 수 없다는 불변식과 `overlaps(other: DateRange): boolean` 메서드를 포함해야 한다.
2. **애그리거트 불변식 추가**: 본 장의 `Order` 애그리거트에 "주문 총액이 500,000원 이상이면 최소 2개 이상의 다른 품목을 포함해야 한다"거나 "같은 SKU를 중복 추가하면 수량을 합산한다"는 요구사항을 `addLine(newLine: OrderLine)` 메서드로 구현해 보자.
3. **경계 리팩터링**: `Cart`(장바구니) 애그리거트와 `Product`(상품), `Member`(회원) 사이의 관계를 검토하자. `Cart`가 `Product`와 `Member` 객체를 직접 들고 있을 때 발생하는 문제를 3가지 적고, ID 참조 기반으로 재설계해 보자.
4. **도메인 서비스 vs 애플리케이션 서비스 구분**: 쿠폰 적용 주문 유스케이스에서 (a) 쿠폰 만료 여부 판정, (b) 쿠폰 할인액 계산, (c) DB에서 주문·쿠폰 로드, (d) 변경 사항 저장 및 알림 발행이 각각 어느 계층에 속하는지 정리해 보자.

---

[◀ 이전: 8장. Bounded Context와 Context Map](ch08-BoundedContext와ContextMap.md) | [📖 목차](00-목차.md) | [다음: 10장. 도메인 이벤트와 리포지토리 패턴 ▶](ch10-도메인이벤트와리포지토리패턴.md)
