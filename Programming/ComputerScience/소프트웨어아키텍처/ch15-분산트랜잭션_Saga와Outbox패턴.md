# 15장. 분산 트랜잭션: Saga와 Outbox 패턴

[◀ 이전: 14장. 서비스 간 통신: 동기 REST·gRPC와 비동기 메시징](ch14-서비스간통신_동기REST_gRPC와비동기메시징.md) | [📖 목차](00-목차.md) | [다음: 16장. 회복탄력성: 서킷브레이커·재시도·멱등성 ▶](ch16-회복탄력성_서킷브레이커_재시도_멱등성.md)

---

단일 데이터베이스에서는 `BEGIN ... COMMIT` 한 줄로 주문 생성, 재고 차감, 결제 기록의 **원자성(Atomicity)**을 보장할 수 있었다. 그러나 Database per Service 원칙을 따르는 마이크로서비스에서는 각 서비스가 자기 DB만 소유하므로, 로컬 ACID 트랜잭션이 서비스 경계를 넘을 수 없다. 이 장에서는 분산 환경에서 데이터 정합성을 지키는 핵심 패턴인 **Saga(코레오그래피·오케스트레이션)**와 **Transactional Outbox 패턴**을 실무 코드와 함께 익힌다.

## 15.1 왜 2PC(Two-Phase Commit)는 MSA에 부적합한가?

전통적인 분산 트랜잭션 프로토콜인 **2PC(XA 트랜잭션)**는 모든 참여 서비스가 락을 잡은 채 코디네이터의 `PREPARE`와 `COMMIT` 신호를 기다린다.

- **가용성 저하**: 참여자 중 하나만 느려지거나 응답하지 않아도 모든 DB 행 락(Row Lock)이 장시간 풀리지 않는다.
- **확장성 한계**: 동기 블로킹 방식이라 마이크로서비스의 높은 처리량과 맞지 않는다.
- **이기종 저장소 미지원**: PostgreSQL과 Kafka, 외부 PG API를 하나의 2PC 트랜잭션으로 묶을 수 없다.

따라서 현대 MSA에서는 **즉시 일관성(Strong Consistency)** 대신 **최종 일관성(Eventual Consistency)**을 수용하고, 실패 시 이전 단계를 업무적으로 되돌리는 **보상 트랜잭션(Compensating Transaction)** 기반의 **Saga 패턴**을 사용한다.

## 15.2 Saga 패턴의 두 가지 구현 방식

Saga는 하나의 비즈니스 거래를 여러 서비스의 **로컬 트랜잭션 시퀀스(T1, T2, T3...)**로 쪼개고, 중간 단계(예: T3)가 실패하면 앞선 단계의 **보상 트랜잭션(C2, C1)**을 실행해 상태를 복구하는 패턴이다.

### 1. 코레오그래피(Choreography) 기반 Saga

중앙 지휘자 없이, 각 서비스가 도메인 이벤트를 발행하고 다음 서비스가 이를 구독해 동작한다.

```mermaid
sequenceDiagram
    participant Order as 주문 서비스
    participant Broker as Kafka
    participant Inv as 재고 서비스
    participant Pay as 결제 서비스

    Order->>Order: T1: 주문 생성 (PENDING)
    Order->>Broker: OrderCreated 발행
    Broker->>Inv: OrderCreated 수신
    Inv->>Inv: T2: 재고 선점
    Inv->>Broker: StockReserved 발행
    Broker->>Pay: StockReserved 수신
    Pay--xPay: T3: 결제 실패!
    Pay->>Broker: PaymentFailed 발행
    Broker->>Inv: PaymentFailed 수신
    Inv->>Inv: C2: 재고 선점 해제 (보상)
    Inv->>Broker: StockReleased 발행
    Broker->>Order: StockReleased 수신
    Order->>Order: C1: 주문 취소 (CANCELLED)
```

### 2. 오케스트레이션(Orchestration) 기반 Saga

별도의 **Saga 오케스트레이터**가 전체 워크플로우 상태를 저장하고 각 서비스에 명령(Command)과 보상 명령을 지시한다.

```mermaid
flowchart TD
    Orch["Order Saga Orchestrator<br/>(상태 머신 영속화)"]
    Order["주문 서비스"]
    Inv["재고 서비스"]
    Pay["결제 서비스"]

    Orch -->|"1. CreatePendingOrder"| Order
    Orch -->|"2. ReserveStock"| Inv
    Orch -->|"3. AuthorizePayment"| Pay
    Pay -.->|"결제 실패 응답"| Orch
    Orch -.->|"C2. ReleaseStock"| Inv
    Orch -.->|"C1. CancelOrder"| Order
```

### 코레오그래피 vs 오케스트레이션 비교

| 비교 항목 | 코레오그래피 (Choreography) | 오케스트레이션 (Orchestration) |
| :--- | :--- | :--- |
| **결합 구조** | 이벤트 기반 느슨한 결합 | 오케스트레이터가 전체 흐름 인지 |
| **워크플로우 가시성** | 낮음 (코드가 여러 서비스에 분산) | 높음 (상태 머신 한곳에서 확인 가능) |
| **단계 수 2~3개** | 매우 단순하고 적합 | 약간의 보일러플레이트 발생 |
| **단계 수 4개 이상 / 분기 복잡** | 이벤트 핑퐁·순환 참조 위험 | **강력 권장** (디버깅·모니터링 용이) |
| **장애 복구·타임아웃** | 각 서비스가 개별 추적해야 함 | 오케스트레이터가 중앙에서 재시도/보상 제어 |

### Saga 오케스트레이터 상태 모델 예시 (Java)

```java
public enum OrderSagaStatus {
    STARTED,
    STOCK_RESERVED,
    PAYMENT_AUTHORIZED,
    COMPLETED,
    COMPENSATING,
    FAILED
}

@Service
public class OrderSagaOrchestrator {

    private final OrderSagaRepository sagaRepository;
    private final InventoryClient inventoryClient;
    private final PaymentClient paymentClient;
    private final OrderRepository orderRepository;

    // 생성자 생략

    public void execute(Long orderId, ReserveCommand stockCmd, PayCommand payCmd) {
        OrderSagaState saga = sagaRepository.save(OrderSagaState.start(orderId));

        try {
            // 1. 재고 선점 (T2)
            inventoryClient.reserve(stockCmd);
            saga.markStockReserved();
            sagaRepository.save(saga);

            // 2. 결제 승인 (T3)
            paymentClient.authorize(payCmd);
            saga.markCompleted();
            orderRepository.markConfirmed(orderId);
            sagaRepository.save(saga);

        } catch (Exception ex) {
            // 실패 시 진행된 단계의 역순으로 보상 트랜잭션 실행
            compensate(saga, stockCmd, ex.getMessage());
        }
    }

    private void compensate(OrderSagaState saga, ReserveCommand stockCmd, String reason) {
        saga.markCompensating(reason);
        sagaRepository.save(saga);

        if (saga.isStockReserved()) {
            // C2: 재고 선점 해제 (반드시 멱등해야 함)
            inventoryClient.release(stockCmd.reservationKey());
        }
        // C1: 주문 취소
        orderRepository.markCancelled(saga.getOrderId(), reason);
        saga.markFailed();
        sagaRepository.save(saga);
    }
}
```

> [!IMPORTANT]
> **보상 트랜잭션은 완벽한 롤백이 아니라 '업무적 취소'다.** 이메일을 이미 보냈다면 회수할 수 없고, 결제 승인 후라면 `DELETE`가 아니라 **취소/환불 거래 내역을 새로 추가**해야 한다. 또한 모든 보상 트랜잭션은 **재시도되어도 결과가 동일한 멱등(Idempotent) 연산**으로 설계해야 한다.

## 15.3 이중 쓰기(Dual Write) 문제

분산 트랜잭션에서 가장 교묘하고 치명적인 버그는 **DB 저장과 메시지 브로커 발행을 같은 비즈니스 메서드에서 동시에 수행하는 이중 쓰기(Dual Write)**다.

```java
// 위험한 코드: DB 커밋과 Kafka 전송은 원자적이지 않다!
@Transactional
public void placeOrder(PlaceOrderCommand cmd) {
    Order order = orderRepository.save(Order.create(cmd));   // (1) DB 저장
    kafkaTemplate.send("order-events", toEvent(order));      // (2) Kafka 발행
    // 케이스 A: (2)는 성공했는데 (1) DB 커밋이 제약조건 오류로 롤백됨 -> 유령 이벤트!
    // 케이스 B: (1)은 커밋됐는데 (2) 직전에 서버가 죽음 -> 이벤트 영구 유실!
}
```

이 문제를 해결하는 표준 패턴이 **Transactional Outbox 패턴**이다.

## 15.4 Transactional Outbox 패턴

핵심 아이디어는 단순하다. **비즈니스 테이블(`orders`)과 이벤트 발송 대기 테이블(`outbox_events`)을 같은 데이터베이스의 단일 로컬 트랜잭션으로 함께 저장**하고, 별도의 릴레이(Relay) 프로세스가 `outbox_events`를 읽어 Kafka에 발행한다.

```mermaid
flowchart LR
    subgraph OrderService["주문 서비스"]
        Svc["OrderService"]
        Relay["Outbox Relay<br/>(Polling 또는 Debezium CDC)"]
    end

    subgraph OrderDB["Order PostgreSQL (단일 로컬 트랜잭션)"]
        Orders[("orders")]
        Outbox[("outbox_events")]
    end

    Kafka(("Kafka"))

    Svc -->|"1. 단일 트랜잭션 COMMIT"| Orders
    Svc -->|"1. 단일 트랜잭션 COMMIT"| Outbox
    Relay -->|"2. 미발행 이벤트 조회 / WAL 캡처"| Outbox
    Relay -->|"3. 발행"| Kafka
    Relay -->|"4. published_at 갱신"| Outbox
```

### Outbox 테이블 설계 (PostgreSQL)

```sql
CREATE TABLE outbox_events (
    id             UUID         PRIMARY KEY,
    aggregate_type VARCHAR(60)  NOT NULL,       -- 예: 'ORDER'
    aggregate_id   VARCHAR(100) NOT NULL,       -- 예: '98421' (Kafka 파티션 키로 활용)
    event_type     VARCHAR(100) NOT NULL,       -- 예: 'order.placed.v1'
    payload        JSONB        NOT NULL,
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    published_at   TIMESTAMPTZ  NULL
);

-- 미발행 레코드만 빠르게 스캔하는 부분 인덱스(Partial Index)
CREATE INDEX idx_outbox_unpublished
    ON outbox_events (created_at)
    WHERE published_at IS NULL;
```

### Outbox 저장과 폴링 릴레이 구현

```java
@Transactional
public Order placeOrder(PlaceOrderCommand cmd) {
    Order order = orderRepository.save(Order.create(cmd));

    // 같은 DB 트랜잭션 안에서 Outbox 레코드 INSERT -> 유령 이벤트/유실 원천 차단
    OutboxEvent outbox = OutboxEvent.pending(
        UUID.randomUUID(),
        "ORDER",
        String.valueOf(order.getId()),
        "order.placed.v1",
        objectMapper.writeValueAsString(OrderPlacedPayload.from(order))
    );
    outboxRepository.save(outbox);

    return order;
}
```

```java
@Component
public class OutboxPollingRelay {

    private final OutboxRepository outboxRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    // 생성자 생략

    @Scheduled(fixedDelay = 500)
    @Transactional
    public void publishPendingEvents() {
        // SKIP LOCKED: 멀티 인스턴스 환경에서도 동일 행을 중복 선점하지 않음
        List<OutboxEvent> batch = outboxRepository.findBatchForUpdateSkipLocked(100);

        for (OutboxEvent event : batch) {
            kafkaTemplate.send("order-events", event.getAggregateId(), event.getPayload()).join();
            event.markPublished();
        }
    }
}
```

### Polling Relay vs CDC(Debezium) 비교

| 방식 | 장점 | 단점 |
| :--- | :--- | :--- |
| **Polling Relay** | 구현이 단순, 추가 인프라 불필요 | DB 폴링 부하 발생, 초단위 발행 지연 |
| **CDC (Debezium + Kafka Connect)** | DB WAL/Binlog를 실시간 읽어 **지연 최소화**, 폴링 부하 없음 | Kafka Connect/Debezium 운영 복잡도 증가 |

> [!TIP]
> **Outbox 테이블 청소(Purge)를 잊지 마라.** 발행 완료된 이벤트(`published_at IS NOT NULL`)가 계속 쌓이면 테이블과 백업 크기가 폭증한다. 보관 주기(예: 7~30일)가 지난 행을 배치로 삭제하거나 날짜별 파티션 `DROP`으로 정리한다.

## 15.5 격리성 결여(Lack of Isolation)와 실무 대책

Saga에는 ACID의 **격리성(Isolation)**이 없다. 주문 A가 재고 1개를 선점하고 결제 승인 대기 중일 때, 다른 조회 API가 그 중간 상태를 볼 수 있다. 이를 **시맨틱 락(Semantic Lock)**으로 완화한다.

- **명시적 중간 상태**: 주문 상태를 `PENDING`, `RESERVED`, `PAYMENT_AUTHORIZED`, `CONFIRMED`, `CANCELLED`처럼 세분화해 다른 트랜잭션이 "아직 확정되지 않은 건"임을 즉시 알게 한다.
- **최종 상태 전이 가드**: `UPDATE orders SET status = 'CONFIRMED' WHERE id = ? AND status = 'PENDING'`처럼 조건부 업데이트로 동시성 충돌(예: 취소와 결제 완료 경합)을 차단한다.
- **만료(Timeout) 배치**: 결제 창을 닫아 버린 `PENDING` 주문의 선점 재고를 일정 시간(예: 15분) 후 자동 해제한다.

## 요약

- 2PC는 락 점유와 낮은 가용성 때문에 MSA에 부적합하며, **Saga(보상 트랜잭션)**와 **최종 일관성**으로 대체한다.
- 2~3단계의 단순한 흐름은 **코레오그래피**, 분기와 복구가 복잡한 흐름은 **오케스트레이션**이 관리하기 좋다.
- DB 저장과 메시지 발행을 동시에 하는 **이중 쓰기(Dual Write)**는 반드시 **Transactional Outbox 패턴**으로 해결한다.
- Outbox 릴레이는 최소 1회 발행을 보장하므로, 소비자는 `eventId` 기반의 **멱등성**을 함께 구현해야 완성된다.

## 연습문제

1. "주문 → 쿠폰 사용 → 재고 차감 → 결제 승인 → 배송 요청" 5단계 트랜잭션을 코레오그래피와 오케스트레이션으로 각각 스케치하고, **배송 요청 실패 시** 보상 순서를 정리하라.
2. `OutboxPollingRelay`가 Kafka 전송(`send`)에는 성공했지만 `markPublished()`를 DB에 커밋하기 직전에 프로세스가 강제 종료되었다. 이때 어떤 현상이 벌어지며, 소비자는 이를 어떻게 방어해야 하는가?
3. 위 `orders` 테이블에서 사용자가 결제 승인 직전에 "주문 취소" 버튼을 눌렀다. 두 요청이 동시에 도착할 때 발생할 수 있는 경쟁 상태(Race Condition)와 이를 막는 SQL 조건부 업데이트를 작성하라.
4. `outbox_events` 테이블에 하루 500만 건의 이벤트가 쌓이는 서비스를 운영한다고 가정할 때, 폴링 방식과 Debezium CDC 방식 중 무엇을 선택할지 근거를 들어 설명하라.

---

[◀ 이전: 14장. 서비스 간 통신: 동기 REST·gRPC와 비동기 메시징](ch14-서비스간통신_동기REST_gRPC와비동기메시징.md) | [📖 목차](00-목차.md) | [다음: 16장. 회복탄력성: 서킷브레이커·재시도·멱등성 ▶](ch16-회복탄력성_서킷브레이커_재시도_멱등성.md)
