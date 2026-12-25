# 14장. 서비스 간 통신: 동기 REST·gRPC와 비동기 메시징

[◀ 이전: 13장. 마이크로서비스 아키텍처(MSA) 기초](ch13-마이크로서비스아키텍처_MSA기초.md) | [📖 목차](00-목차.md) | [다음: 15장. 분산 트랜잭션: Saga와 Outbox 패턴 ▶](ch15-분산트랜잭션_Saga와Outbox패턴.md)

---

모놀리스에서 메서드 호출은 메모리를 통해 나노초(ns) 단위로 끝나고 거의 실패하지 않는다. 반면 마이크로서비스 간 통신은 네트워크를 건너므로 **지연(Latency), 패킷 유실, 타임아웃, 버전 불일치**를 항상 전제해야 한다. 이 장에서는 **동기 통신(REST, gRPC)**과 **비동기 메시징(Kafka 등)**의 특성을 비교하고, 각 상황에 맞는 계약 설계 및 실무 패턴을 다룬다.

## 14.1 동기 통신 vs 비동기 통신

통신 방식을 고를 때 가장 먼저 물어야 할 질문은 **"호출자가 지금 당장 결과를 받아야 다음 단계를 진행할 수 있는가?"**이다.

| 기준 | 동기 통신 (REST / gRPC) | 비동기 메시징 (Kafka / RabbitMQ) |
| :--- | :--- | :--- |
| **시간적 결합** | 높음 (수신자가 살아 있어야 성공) | 낮음 (수신자가 잠시 내려가도 브로커에 적재) |
| **응답 모델** | Request / Response | Fire-and-Forget, Pub/Sub, Event Streaming |
| **장애 전파** | 연쇄 장애 위험 (타임아웃·재시도 필수) | 브로커가 완충 역할(Backpressure 흡수) |
| **구현·디버깅** | 단순함, 추적 직관적 | 복잡함, 최종 일관성·중복 처리 필요 |
| **적합한 사례** | 상품 상세 조회, 결제 승인 요청, 잔액 확인 | 주문 완료 알림, 재고 예약, 검색 색인 갱신, 로그/분석 |

> [!TIP]
> **동기 호출 체인 깊이 제한 원칙**: 동기 호출이 `A → B → C → D`로 깊어지면 **가용성이 곱셈으로 추락**한다. 각 서비스 가용성이 99.9%라도 4개가 직렬로 묶이면 `0.999^4 ≈ 99.6%`(연간 장애 시간 4배 증가)가 된다. 쓰기 작업의 후속 처리는 가급적 비동기 이벤트로 끊어 내라.

## 14.2 REST API 설계와 계약 관리

REST는 HTTP와 JSON 기반의 범용적인 표준으로, 외부 공개 API나 웹/모바일 클라이언트 통신에 가장 적합하다.

### 실무 REST API 체크리스트

- **리소스 중심 URI**: 동사(`/createOrder`) 대신 명사(`POST /api/v1/orders`) 사용.
- **표준 상태 코드**: 생성 `201 Created`, 잘못된 입력 `400`, 인증 실패 `401`, 권한 없음 `403`, 충돌(중복 요청/상태 불일치) `409`, 서버 오류 `500`.
- **명확한 타임아웃 설정**: 연결 타임아웃(Connect Timeout)과 읽기 타임아웃(Read Timeout)을 반드시 지정한다. 기본값(무한 대기)은 스레드 고갈을 부른다.
- **표준 에러 포맷(RFC 9457 Problem Details)**:

```json
{
  "type": "https://api.shop.com/errors/insufficient-stock",
  "title": "재고 부족",
  "status": 409,
  "detail": "상품 1042의 가용 재고가 부족합니다. 요청: 5, 현재: 2",
  "instance": "/api/v1/orders",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736"
}
```

### API 버저닝과 하위 호환성

내부 서비스라도 모든 소비자를 한 번에 배포할 수 없다. 따라서 **기존 필드를 삭제하거나 타입을 바꾸는 Breaking Change** 대신 **Expand and Contract(확장 후 축소)** 전략을 사용한다.

1. 새 필드 추가 (옵셔널/기본값 허용) → 소비자 호환 유지
2. 모든 소비자를 새 필드로 전환
3. 구 필드 사용량 0 확인 후 제거

## 14.3 고성능 내부 통신: gRPC와 Protocol Buffers

내부 마이크로서비스끼리 초당 수천~수만 건의 호출을 주고받을 때는 텍스트 기반 JSON/HTTP1.1 대신 **HTTP/2 + 바이너리 직렬화(Protobuf)** 기반의 **gRPC**가 유리하다.

| 비교 항목 | REST (HTTP/1.1 + JSON) | gRPC (HTTP/2 + Protobuf) |
| :--- | :--- | :--- |
| **페이로드 크기** | 큼 (텍스트, 필드명 반복) | 작음 (바이너리, 필드 번호 사용) |
| **직렬화 비용** | 상대적으로 높음 | 낮음 (CPU·메모리 효율 우수) |
| **계약(스키마)** | 선택적 (OpenAPI 별도 관리) | 필수 (`.proto` 파일에서 코드 자동 생성) |
| **스트리밍** | 제한적 (SSE, WebSocket 필요) | 양방향 스트리밍 기본 지원 |
| **브라우저 지원** | 네이티브 지원 | 제한적 (gRPC-Web 프록시 필요) |

### Protobuf 계약 정의 예시

```protobuf
syntax = "proto3";

package shop.inventory.v1;

option java_package = "com.shop.inventory.grpc.v1";
option java_multiple_files = true;

service InventoryService {
  rpc CheckStock (CheckStockRequest) returns (CheckStockResponse);
}

message CheckStockRequest {
  int64 product_id = 1;
  int32 requested_quantity = 2;
}

message CheckStockResponse {
  int64 product_id = 1;
  int32 available_quantity = 2;
  bool reservable = 3;
}
```

> [!NOTE]
> **Protobuf 필드 번호는 절대 재사용하지 마라.** 필드를 삭제할 때는 `reserved 4;`처럼 예약 처리하여 구버전 클라이언트가 보낸 바이너리 데이터를 오독하는 사고를 방지한다.

## 14.4 비동기 메시징과 Kafka 아키텍처

비동기 메시징에서는 **메시지 큐(RabbitMQ 등)**와 **이벤트 스트리밍 플랫폼(Apache Kafka)**의 차이를 이해해야 한다.

- **RabbitMQ**: 복잡한 라우팅(Exchange/Binding), 작업 큐(Task Queue)에 강점. 소비자가 확인(ACK)하면 메시지가 삭제된다.
- **Kafka**: 대용량 로그·이벤트 스트림, 다수의 독립 컨슈머 그룹, **오프셋 기반 재처리(Replay)**에 강점. 디스크에 설정 기간만큼 이벤트를 보존한다.

```mermaid
flowchart LR
    Order["주문 서비스<br/>(Producer)"] -->|"key: orderId"| Topic["Kafka Topic: order-events<br/>(Partition 0, 1, 2)"]
    Topic --> G1["Consumer Group: inventory-service"]
    Topic --> G2["Consumer Group: notification-service"]
    Topic --> G3["Consumer Group: analytics-service"]
```

### 파티션 키와 순서 보장

Kafka는 **토픽 전체가 아니라 파티션 내부에서만 순서를 보장**한다. 같은 주문에 대한 이벤트(`ORDER_CREATED` → `ORDER_PAID` → `ORDER_CANCELLED`)가 뒤바뀌지 않게 하려면 **메시지 키(Message Key)로 `orderId`를 지정**해 동일한 파티션으로 라우팅해야 한다.

### 표준 이벤트 엔벨로프(Envelope) 설계

```json
{
  "eventId": "evt_01JXYZ8A9B2C3D4E5F6G7H8J9K",
  "eventType": "order.placed.v1",
  "occurredAt": "2026-12-25T20:30:00Z",
  "producer": "order-service",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "partitionKey": "order-98421",
  "payload": {
    "orderId": 98421,
    "customerId": 1004,
    "totalAmount": 54000,
    "currency": "KRW",
    "items": [
      { "productId": 201, "quantity": 2 }
    ]
  }
}
```

### Spring Kafka Producer / Consumer 구현 예시

```java
// Producer: orderId를 파티션 키로 지정해 순서 보장
@Service
public class OrderEventProducer {

    private final KafkaTemplate<String, OrderPlacedMessage> kafkaTemplate;

    public OrderEventProducer(KafkaTemplate<String, OrderPlacedMessage> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(OrderPlacedMessage message) {
        String key = String.valueOf(message.orderId());
        kafkaTemplate.send("order-events", key, message)
            .whenComplete((result, ex) -> {
                if (ex != null) {
                    // 실패 로깅 또는 Outbox 재시도 대기 (15장 참고)
                }
            });
    }
}
```

```java
// Consumer: 중복 수신에 대비한 멱등성 체크 + 수동 ACK(또는 에러 핸들러)
@Component
public class InventoryOrderConsumer {

    private final InventoryService inventoryService;

    public InventoryOrderConsumer(InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }

    @KafkaListener(topics = "order-events", groupId = "inventory-service")
    public void consume(OrderPlacedMessage message) {
        // eventId 기반으로 이미 처리한 이벤트인지 반드시 확인
        inventoryService.reserveIfNotProcessed(
            message.eventId(),
            message.orderId(),
            message.items()
        );
    }
}
```

### 전달 보장 수준(Delivery Semantics)

| 수준 | 의미 | 실무 현실 |
| :--- | :--- | :--- |
| **At-most-once** | 최대 1회 (유실 가능, 중복 없음) | 단순 클릭 로그, 메트릭 수집 |
| **At-least-once** | 최소 1회 (유실 없음, **중복 가능**) | **실무 표준** (컨슈머 멱등성 필수) |
| **Exactly-once** | 정확히 1회 | Kafka 내부 파이프라인에 한정. 외부 DB 연동 시 **At-least-once + 멱등성**으로 구현 |

> [!WARNING]
> **이벤트 페이로드 주의사항**: 이벤트에 너무 적은 정보(예: `orderId`만 전송)를 담으면 컨슈머가 다시 원본 서비스에 HTTP GET을 날리는 **역방향 동기 호출**이 발생한다. 반대로 변경 가능성이 큰 내부 DB 컬럼 전체를 덤프하면 스키마 결합이 심해진다. 소비자가 작업을 완수하는 데 필요한 **핵심 사실 데이터 스냅샷**만 담아라.

## 14.5 스키마 진화와 Dead Letter Queue(DLQ)

메시지 구조는 반드시 바뀐다. Kafka 환경에서는 **Schema Registry(Avro/Protobuf/JSON Schema)**를 사용해 하위 호환성(`BACKWARD` 모드 등)을 강제해야 한다. 또한 파싱 불가 메시지(Poison Pill) 때문에 컨슈머 파티션이 영구히 멈추지 않도록 **재시도 토픽 + DLQ(Dead Letter Queue)**를 구성한다.

```text
order-events  →  실패 시 3회 백오프 재시도  →  order-events.retry-1 / .retry-2  →  order-events.dlq (알림 + 수동 점검)
```

### Spring Kafka 비차단 재시도와 DLT 예시

```java
@Component
public class InventoryOrderRetryConsumer {

    private final InventoryService inventoryService;

    public InventoryOrderRetryConsumer(InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }

    @RetryableTopic(
        attempts = "4",
        backoff = @Backoff(delay = 1000, multiplier = 2.0, maxDelay = 10000),
        dltTopicSuffix = ".dlq"
    )
    @KafkaListener(topics = "order-events", groupId = "inventory-service")
    public void consume(OrderPlacedMessage message) {
        inventoryService.reserveIfNotProcessed(
            message.eventId(),
            message.orderId(),
            message.items()
        );
    }

    @DltHandler
    public void handleDlt(OrderPlacedMessage message, @Header(KafkaHeaders.RECEIVED_TOPIC) String topic) {
        // 슬랙/PagerDuty 알림 발송 및 운영자 수동 재처리 큐 적재
        log.error("DLQ로 이동된 이벤트: topic={}, eventId={}, orderId={}",
            topic, message.eventId(), message.orderId());
    }
}
```

### 컨슈머 멱등성 테이블 패턴 (PostgreSQL)

At-least-once 전달 환경에서 중복 이벤트로 재고가 두 번 차감되는 사고를 막으려면, 비즈니스 변경과 **수신 이력(`processed_events`) INSERT를 단일 로컬 트랜잭션**으로 묶는다.

```sql
CREATE TABLE processed_events (
    event_id     VARCHAR(64) PRIMARY KEY,
    consumer_id  VARCHAR(64) NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

```java
@Transactional
public void reserveIfNotProcessed(String eventId, Long orderId, List<ItemQty> items) {
    // INSERT ... ON CONFLICT DO NOTHING 결과가 0이면 이미 처리된 중복 이벤트
    int inserted = processedEventRepository.tryMarkProcessed(eventId, "inventory-service");
    if (inserted == 0) {
        return; // 중복 수신 안전하게 무시
    }
    for (ItemQty item : items) {
        stockRepository.decreaseAvailable(item.productId(), item.quantity());
    }
}
```

## 14.6 통신 방식 선택 매트릭스

실무 설계 회의에서 빠르게 의사결정할 수 있도록 대표 시나리오를 정리했다.

| 시나리오 | 권장 방식 | 이유 |
| :--- | :--- | :--- |
| 모바일 앱 → 주문 조회 | **REST (JSON)** | 브라우저·모바일 네이티브 지원, 캐싱 및 디버깅 용이 |
| 주문 서비스 → 재고 서비스 실시간 가용 확인 | **gRPC (Protobuf)** | 낮은 지연, 강타입 `.proto` 계약, HTTP/2 멀티플렉싱 |
| 주문 완료 → 알림·포인트·정산·통계 전파 | **Kafka (Pub/Sub)** | 다수 독립 소비자, 느슨한 결합, 장애 시 브로커 버퍼링 |
| 대용량 파일 변환/이메일 발송 작업 분배 | **RabbitMQ (Task Queue)** | 워커 간 공정 분배, 개별 ACK 및 세밀한 라우팅 |

## 요약

- 즉시 응답이 필요한 조회/검증은 **REST 또는 gRPC**, 후속 상태 전파와 느슨한 결합이 필요한 작업은 **비동기 메시징**을 선택한다.
- 외부/웹 통신은 **REST + OpenAPI**, 내부 고성능 서비스 간 통신은 **gRPC + Protobuf**가 강점을 가진다.
- Kafka는 **파티션 키 단위 순서 보장**과 **최소 1회 전달(At-least-once)**을 전제로 하며, 컨슈머는 반드시 **멱등성**을 갖추어야 한다.
- **타임아웃, 하위 호환 스키마 진화, DLQ**는 프로덕션 분산 통신의 최소 안전장치다.

## 연습문제

1. 커머스 주문 생성 플로우(`재고 확인`, `결제 승인`, `주문 완료 알림`, `포인트 적립`, `검색 인기도 갱신`)에서 각 단계가 **동기(REST/gRPC)**여야 하는지 **비동기(Kafka)**여야 하는지 표로 분류하고 근거를 제시하라.
2. `order-events` 토픽의 파티션 수가 6개일 때, 메시지 키를 `null`(라운드 로빈)로 보낼 때와 `orderId`로 보낼 때 발생할 수 있는 **정합성 문제와 핫 파티션(Hot Partition) 문제**를 비교하라.
3. 위 `InventoryService` Protobuf 예제에 `ReserveStock` RPC를 추가하되, 기존 클라이언트의 하위 호환성을 깨뜨리지 않기 위한 필드 추가 규칙을 정리하라.
4. 컨슈머가 특정 `eventId`를 처리하던 중 DB 데드락이나 일시적 네트워크 오류가 났다. 무작정 무한 재시도할 때와 **지수 백오프 + DLQ**를 둘 때의 운영 차이를 설명하라.

---

[◀ 이전: 13장. 마이크로서비스 아키텍처(MSA) 기초](ch13-마이크로서비스아키텍처_MSA기초.md) | [📖 목차](00-목차.md) | [다음: 15장. 분산 트랜잭션: Saga와 Outbox 패턴 ▶](ch15-분산트랜잭션_Saga와Outbox패턴.md)
