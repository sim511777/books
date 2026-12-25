# 11장. CQRS와 이벤트 소싱 입문

[◀ 이전: 10장. 도메인 이벤트와 리포지토리 패턴](ch10-도메인이벤트와리포지토리패턴.md) | [📖 목차](00-목차.md) | [다음: 12장. 모듈러 모놀리스 설계와 점진적 분리 ▶](ch12-모듈러모놀리스설계와점진적분리.md)

---

애플리케이션이 성장하면 **쓰기(Write) 요구사항**과 **읽기(Read) 요구사항**의 비대칭성이 급격히 커진다. 쓰기에서는 비즈니스 불변식을 엄격히 검증하고 정규화된 애그리거트를 안전하게 저장해야 한다. 반면 읽기에서는 주문·상품·회원·배송·결제 정보를 한 화면에 엮어 검색·필터·집계·페이징까지 밀리초 단위로 응답해야 한다.

이 서로 다른 두 요구를 억지로 하나의 모델과 하나의 리포지토리에 담다 보면, 애그리거트는 조회 전용 필드와 ORM 지연 로딩으로 얼룩지고 쿼리 성능은 떨어진다. **CQRS(Command Query Responsibility Segregation)**는 쓰기 모델과 읽기 모델을 의도적으로 분리해 각각의 목적에 맞게 최적화하는 아키텍처 패턴이다. 그리고 **이벤트 소싱(Event Sourcing)**은 상태를 덮어쓰는 대신 상태 변화 이벤트를 시간순으로 쌓아 저장하는 영속성 패턴이다. 두 패턴은 **반드시 함께 쓸 필요는 없지만**, 함께 결합할 때 매우 강력한 시너지를 낸다.

---

## 1. CQRS: 명령과 조회의 책임 분리

CQRS의 출발점은 버트런드 마이어(Bertrand Meyer)의 **CQS(Command-Query Separation)** 원칙이다.
- **명령(Command)**: 시스템의 **상태를 변경**하지만, 반환값으로 데이터를 돌려주지 않는다(보통 `void` 또는 생성된 ID).
- **조회(Query)**: 데이터를 **반환**하지만, 시스템의 상태를 절대 변경하지 않는다(부수 효과 없음).

CQRS는 이 원칙을 객체의 메서드 수준에서 **애플리케이션 모델과 아키텍처 수준**으로 확장한 것이다.

```mermaid
flowchart LR
    Client["클라이언트 (UI / API)"]

    subgraph WriteSide["쓰기 측 (Command Side)"]
        Cmd["Command<br/>(PlaceOrder, CancelOrder)"]
        Handler["Command Handler"]
        Agg["Order Aggregate<br/>(불변식 검증)"]
        WriteDB[("쓰기 DB<br/>(정규화 RDB / Event Store)")]
    end

    subgraph ReadSide["읽기 측 (Query Side)"]
        Qry["Query<br/>(GetOrderSummary)"]
        QHandler["Query Handler"]
        ReadDB[("읽기 DB / 프로젝션<br/>(비정규화 View / Search)")]
    end

    Client -->|"상태 변경"| Cmd --> Handler --> Agg --> WriteDB
    WriteDB -.->|"도메인 이벤트 / CDC"| ReadDB
    Client -->|"데이터 조회"| Qry --> QHandler --> ReadDB
```

### 1.1 CQRS의 3단계 적용 수준

CQRS가 처음부터 두 개의 다른 데이터베이스와 Kafka를 요구하는 것은 아니다. 팀과 트래픽 규모에 맞춰 점진적으로 도입한다.

| 수준 | 구조 | 일관성 | 운영 복잡도 | 적합한 상황 |
| :--- | :--- | :--- | :--- | :--- |
| **1단계: 코드/모델 분리** | 동일 DB 사용. 쓰기는 애그리거트+리포지토리, 읽기는 SQL/QueryService로 DTO 직접 조회 | 강한 일관성 | 낮음 | **대부분의 실무 프로젝트의 기본 권장** |
| **2단계: 읽기 모델 테이블/뷰 분리** | 동일 DB 안에 쓰기 정규화 테이블과 읽기 전용 비정규화 테이블/머티리얼라이즈드 뷰 분리 | 강함~결과적 | 중간 | 대시보드·복잡한 목록 조회 성능이 병목일 때 |
| **3단계: 물리 저장소 분리** | 쓰기는 PostgreSQL/EventStore, 읽기는 Elasticsearch/Redis 등으로 이벤트 기반 비동기 동기화 | 결과적 일관성 | 높음 | 대규모 검색, 초당 수만 건 조회, 이기종 저장소 필요 시 |

> [!TIP]
> **대부분의 팀은 1단계 CQRS만으로도 엄청난 이득을 얻는다.** 쓰기 유스케이스는 9~10장에서 배운 순수한 애그리거트와 리포지토리로 보호하고, 조회 유스케이스는 애그리거트를 거치지 않고 곧장 최적화된 SQL로 읽기 전용 DTO를 반환하면 도메인 순수성과 조회 성능을 동시에 챙길 수 있다.

---

## 2. 이벤트 소싱(Event Sourcing): 상태를 덮어쓰지 않고 기록하다

전통적인 CRUD 방식은 현재 상태(State)만 저장하고 이전 상태를 덮어쓴다.

- 예: 주문이 `PENDING_PAYMENT` → `PAID` → `SHIPPED` → `CANCEL_REQUESTED`로 변해도 DB 행에는 마지막 상태만 남는다. "언제, 누가, 어떤 순서로 상태를 바꿨는가?"는 별도 로그를 남기지 않으면 사라진다.

**이벤트 소싱**은 반대로 **애그리거트에 일어난 모든 상태 변화 이벤트를 불변의 추가 전용 로그(Append-Only Log)로 저장**한다. 현재 상태는 과거의 모든 이벤트를 처음부터 순서대로 **재생(Replay)**해 계산한다.

### 2.1 CRUD 저장 방식 vs 이벤트 소싱

| 비교 항목 | 전통적 CRUD (State-based) | 이벤트 소싱 (Event-sourced) |
| :--- | :--- | :--- |
| 저장 대상 | 현재 상태 스냅샷 1행 | 발생한 모든 이벤트의 시퀀스 |
| 감사 추적 (Audit Log) | 별도 이력 테이블 필요 | **기본 내장** (언제 무엇이 왜 일어났는지 완벽 보존) |
| 시간 여행 (Time Travel) | 불가 | 특정 시점 `t`까지의 이벤트만 재생해 과거 상태 재구성 가능 |
| 조회/필터링 | SQL `WHERE`로 즉시 조회 | 이벤트 로그만으로 조회 어려움 → **CQRS 프로젝션 필수** |
| 스키마 변경 | 테이블 `ALTER` 마이그레이션 | 기존 불변 이벤트 호환성 유지·**업캐스팅(Upcasting)** 필요 |
| 구현/운영 난이도 | 낮음 | 높음 (학습 곡선 가파름) |

### 2.2 실전 구현: 이벤트 소싱 `Order`와 `OrderSummaryProjection`

다음 예제는 이벤트 스토어에 이벤트를 순서대로 추가하고, 이벤트를 재생해 주문 상태를 복원하며, 동시에 읽기용 **프로젝션(Projection)**을 갱신하는 전체 흐름을 보여준다.

```typescript
// 1. 주문 이벤트 타입 정의 (과거형, 불변)
export type OrderStreamEvent =
  | {
      type: 'OrderPlaced';
      orderId: string;
      version: number;
      occurredAt: string;
      customerId: string;
      totalAmount: number;
    }
  | {
      type: 'OrderPaid';
      orderId: string;
      version: number;
      occurredAt: string;
      paymentTxId: string;
    }
  | {
      type: 'OrderShipped';
      orderId: string;
      version: number;
      occurredAt: string;
      trackingNumber: string;
    }
  | {
      type: 'OrderCancelled';
      orderId: string;
      version: number;
      occurredAt: string;
      reason: string;
    };

// 2. 이벤트 스토어 (Append-Only + 낙관적 동시성 제어)
export class InMemoryEventStore {
  private readonly streams = new Map<string, OrderStreamEvent[]>();
  private readonly subscribers: Array<(event: OrderStreamEvent) => void> = [];

  subscribe(listener: (event: OrderStreamEvent) => void): void {
    this.subscribers.push(listener);
  }

  getStream(orderId: string): readonly OrderStreamEvent[] {
    return this.streams.get(orderId) ?? [];
  }

  append(orderId: string, expectedVersion: number, newEvents: OrderStreamEvent[]): void {
    const stream = this.streams.get(orderId) ?? [];
    const currentVersion = stream.length;

    if (currentVersion !== expectedVersion) {
      throw new Error(
        `버전 충돌: orderId=${orderId}, expected=${expectedVersion}, actual=${currentVersion}`
      );
    }

    for (const event of newEvents) {
      stream.push(Object.freeze({ ...event }));
    }
    this.streams.set(orderId, stream);

    for (const event of newEvents) {
      for (const listener of this.subscribers) {
        listener(event);
      }
    }
  }
}

// 3. 이벤트 소싱 기반 애그리거트
export class EventSourcedOrder {
  private _id = '';
  private _customerId = '';
  private _status: 'NONE' | 'PENDING_PAYMENT' | 'PAID' | 'SHIPPED' | 'CANCELLED' = 'NONE';
  private _totalAmount = 0;
  private _version = 0;
  private _uncommitted: OrderStreamEvent[] = [];

  static rehydrate(events: readonly OrderStreamEvent[]): EventSourcedOrder {
    const order = new EventSourcedOrder();
    for (const event of events) {
      order.apply(event);
      order._version = event.version;
    }
    return order;
  }

  static place(orderId: string, customerId: string, totalAmount: number): EventSourcedOrder {
    if (totalAmount <= 0) throw new Error('주문 금액은 0보다 커야 합니다.');
    const order = new EventSourcedOrder();
    order.raise({
      type: 'OrderPlaced',
      orderId,
      version: 1,
      occurredAt: new Date().toISOString(),
      customerId,
      totalAmount,
    });
    return order;
  }

  pay(paymentTxId: string): void {
    if (this._status !== 'PENDING_PAYMENT') {
      throw new Error(`결제 대기 상태에서만 결제할 수 있습니다. 현재 상태: ${this._status}`);
    }
    this.raise({
      type: 'OrderPaid',
      orderId: this._id,
      version: this.nextVersion(),
      occurredAt: new Date().toISOString(),
      paymentTxId,
    });
  }

  cancel(reason: string): void {
    if (this._status === 'SHIPPED') {
      throw new Error('이미 배송된 주문은 취소할 수 없습니다.');
    }
    if (this._status === 'CANCELLED') {
      throw new Error('이미 취소된 주문입니다.');
    }
    this.raise({
      type: 'OrderCancelled',
      orderId: this._id,
      version: this.nextVersion(),
      occurredAt: new Date().toISOString(),
      reason,
    });
  }

  pullUncommittedEvents(): OrderStreamEvent[] {
    const copy = [...this._uncommitted];
    this._uncommitted = [];
    return copy;
  }

  get version(): number {
    return this._version;
  }

  get status(): string {
    return this._status;
  }

  private nextVersion(): number {
    return this._version + this._uncommitted.length + 1;
  }

  private raise(event: OrderStreamEvent): void {
    this.apply(event);
    this._uncommitted.push(event);
  }

  private apply(event: OrderStreamEvent): void {
    switch (event.type) {
      case 'OrderPlaced':
        this._id = event.orderId;
        this._customerId = event.customerId;
        this._totalAmount = event.totalAmount;
        this._status = 'PENDING_PAYMENT';
        break;
      case 'OrderPaid':
        this._status = 'PAID';
        break;
      case 'OrderShipped':
        this._status = 'SHIPPED';
        break;
      case 'OrderCancelled':
        this._status = 'CANCELLED';
        break;
    }
  }
}

// 4. CQRS 읽기 모델 프로젝션 (OrderSummary Read Model)
export interface OrderSummaryView {
  orderId: string;
  customerId: string;
  status: string;
  totalAmount: number;
  lastUpdatedAt: string;
  cancelReason: string | null;
}

export class OrderSummaryProjection {
  private readonly views = new Map<string, OrderSummaryView>();

  project(event: OrderStreamEvent): void {
    switch (event.type) {
      case 'OrderPlaced':
        this.views.set(event.orderId, {
          orderId: event.orderId,
          customerId: event.customerId,
          status: 'PENDING_PAYMENT',
          totalAmount: event.totalAmount,
          lastUpdatedAt: event.occurredAt,
          cancelReason: null,
        });
        break;
      case 'OrderPaid': {
        const view = this.views.get(event.orderId);
        if (view) {
          view.status = 'PAID';
          view.lastUpdatedAt = event.occurredAt;
        }
        break;
      }
      case 'OrderShipped': {
        const view = this.views.get(event.orderId);
        if (view) {
          view.status = 'SHIPPED';
          view.lastUpdatedAt = event.occurredAt;
        }
        break;
      }
      case 'OrderCancelled': {
        const view = this.views.get(event.orderId);
        if (view) {
          view.status = 'CANCELLED';
          view.lastUpdatedAt = event.occurredAt;
          view.cancelReason = event.reason;
        }
        break;
      }
    }
  }

  findById(orderId: string): OrderSummaryView | null {
    return this.views.get(orderId) ?? null;
  }
}
```

### 2.3 실행 흐름 및 출력

```typescript
const eventStore = new InMemoryEventStore();
const projection = new OrderSummaryProjection();
eventStore.subscribe((ev) => projection.project(ev));

// 1) 주문 생성
const order = EventSourcedOrder.place('ORD-500', 'CUST-10', 89000);
eventStore.append('ORD-500', 0, order.pullUncommittedEvents());

// 2) 결제 완료 (이벤트 스트림에서 복원 후 상태 변경)
const loaded = EventSourcedOrder.rehydrate(eventStore.getStream('ORD-500'));
loaded.pay('PG-TX-7788');
eventStore.append('ORD-500', loaded.version, loaded.pullUncommittedEvents());

console.log('현재 읽기 모델:', projection.findById('ORD-500'));
console.log('이벤트 스트림 개수:', eventStore.getStream('ORD-500').length);
```

출력:

```text
현재 읽기 모델: {
  orderId: 'ORD-500',
  customerId: 'CUST-10',
  status: 'PAID',
  totalAmount: 89000,
  lastUpdatedAt: '2026-12-25T20:35:10.123Z',
  cancelReason: null
}
이벤트 스트림 개수: 2
```

---

## 3. 스냅샷(Snapshot)과 이벤트 스키마 진화

이벤트 소싱을 실무에 적용하면 반드시 마주치는 두 가지 운영 과제가 있다.

1. **긴 이벤트 스트림 재생 성능 → 스냅샷(Snapshot)**
   - 어떤 계좌나 장바구니에 이벤트가 50,000개 쌓였다면 매 요청마다 50,000개를 재생하는 것은 비효율적이다.
   - 예: 이벤트 100개마다 현재 상태와 당시 `version`을 별도 스냅샷 테이블에 저장한다. 이후 복원할 때는 **최신 스냅샷을 로드한 뒤, 그 이후 버전의 이벤트만 재생**하면 항상 O(100) 이내로 복원할 수 있다.
2. **불변 이벤트의 스키마 변경 → 업캐스팅(Upcasting)**
   - 이미 저장된 과거 이벤트는 절대 `UPDATE`하지 않는다. 대신 이벤트에 `schemaVersion`을 두고, 구버전 이벤트(`v1`)를 읽을 때 메모리 상에서 최신 형식(`v2`)으로 변환하는 **업캐스터(Upcaster)**를 거친다.

```typescript
// 예: v1 OrderPlaced에는 currency 필드가 없었고, v2에서 필수가 된 경우
function upcastOrderPlaced(raw: { type: 'OrderPlaced'; schemaVersion: number; [k: string]: unknown }) {
  if (raw.schemaVersion === 1) {
    return { ...raw, currency: 'KRW', schemaVersion: 2 };
  }
  return raw;
}
```

---

## 4. 언제 CQRS와 이벤트 소싱을 써야 할까? (그리고 쓰지 말아야 할까?)

> [!WARNING]
> 이벤트 소싱은 "멋있어 보여서" 전사 모든 서비스에 도입할 기술이 아니다. 단순한 게시판이나 관리자 설정 CRUD에 이벤트 소싱을 적용하면, 개발 속도가 절반 이하로 떨어지고 스키마 진화 비용만 폭증한다.

| 상황 | 권장 선택 |
| :--- | :--- |
| 단순 CRUD, 낮은 도메인 복잡도 | 일반 상태 기반 저장 + 필요 시 1단계 CQRS(QueryService 분리) |
| 읽기가 쓰기보다 압도적으로 많거나 복잡한 통계/검색 화면 | **CQRS** (2단계 또는 3단계) |
| 금융 원장, 재고 수불부, 포인트 적립/차감, 감사·규제 추적이 핵심 | **CQRS + 이벤트 소싱** 매우 적합 |
| 팀원 대다수가 결과적 일관성/프로젝션 디버깅 경험이 없음 | 먼저 상태 기반 + Outbox + 1단계 CQRS로 시작 |

---

## 요약

- **CQRS**는 쓰기 모델(불변식 검증 중심)과 읽기 모델(조회 최적화 중심)을 분리한다. 실무에서는 동일 DB 내 코드/모델 분리(1단계)만으로도 큰 효과를 볼 수 있다.
- **이벤트 소싱**은 상태를 덮어쓰지 않고 불변 이벤트 로그를 진실의 원천으로 저장하며, 과거 이벤트를 재생해 현재 상태를 복원한다.
- 이벤트 소싱에서는 **프로젝션(Projection)**으로 읽기 모델을 만들고, 긴 스트림은 **스냅샷**, 스키마 변경은 **업캐스팅**으로 다룬다.
- 결과적 일관성과 운영 복잡도를 동반하므로, **감사 추적·시간 여행·원장 무결성**이 진짜 비즈니스 가치인 핵심 서브도메인에만 선택적으로 도입한다.

## 연습문제

1. **CQRS 1단계 설계**: 9~10장의 `Order` 도메인에서 관리자용 "최근 30일 고객별 주문 합계·취소율 목록" 화면을 구현하려 한다. 이를 `OrderRepository`에 넣지 않고 별도의 `OrderQueryService` 인터페이스로 설계해 보자.
2. **프로젝션 확장**: 본 장의 `OrderSummaryProjection` 외에, 같은 `OrderStreamEvent` 스트림을 구독해 "일별 결제 완료 건수 및 총매출"을 집계하는 `DailySalesProjection`을 구현해 보자.
3. **시간 여행(Time Travel) 구현**: `InMemoryEventStore`의 스트림에서 특정 시각(`asOfIso: string`) 이전의 이벤트만 필터링해 재생하는 `rehydrateAsOf(events, asOfIso)` 함수를 작성하고 동작을 확인해 보자.
4. **적합성 판단**: (a) 사내 공지사항 관리, (b) 은행 계좌 잔액 원장, (c) 상품 전시 배너 관리, (d) 실시간 주식 주문 체결 내역 중 이벤트 소싱이 가장 적합한 두 곳과 부적합한 두 곳을 고르고 근거를 서술해 보자.

---

[◀ 이전: 10장. 도메인 이벤트와 리포지토리 패턴](ch10-도메인이벤트와리포지토리패턴.md) | [📖 목차](00-목차.md) | [다음: 12장. 모듈러 모놀리스 설계와 점진적 분리 ▶](ch12-모듈러모놀리스설계와점진적분리.md)
