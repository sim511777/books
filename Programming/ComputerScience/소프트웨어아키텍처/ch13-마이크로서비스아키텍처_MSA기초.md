# 13장. 마이크로서비스 아키텍처(MSA) 기초

[◀ 이전: 12장. 모듈러 모놀리스 설계와 점진적 분리](ch12-모듈러모놀리스설계와점진적분리.md) | [📖 목차](00-목차.md) | [다음: 14장. 서비스 간 통신: 동기 REST·gRPC와 비동기 메시징 ▶](ch14-서비스간통신_동기REST_gRPC와비동기메시징.md)

---

마이크로서비스 아키텍처(MSA)는 단순히 "작은 서비스 여러 개를 만드는 것"이 아니다. **비즈니스 역량별로 독립된 팀이, 독립된 데이터 저장소와 배포 파이프라인을 가지고, 다른 팀의 일정에 구애받지 않고 빠르게 가치를 전달하기 위한 아키텍처 스타일**이다. 이 장에서는 MSA를 언제 도입해야 하는지, 어떻게 서비스 경계를 도출하는지, 그리고 필수 인프라 구성 요소가 무엇인지 살펴본다.

## 13.1 MSA의 핵심 특성과 현실적인 트레이드오프

마이크로서비스의 본질은 **자율성(Autonomy)**과 **격리(Isolation)**다. 하지만 이 이점을 얻기 위해 분산 시스템의 모든 복잡성을 비용으로 지불해야 한다.

| 얻는 것 (장점) | 지불해야 하는 비용 (단점) |
| :--- | :--- |
| **독립 배포**: 주문팀이 결제팀 배포를 기다리지 않음 | **배포·운영 복잡도**: 수십 개 파이프라인, 컨테이너 오케스트레이션 |
| **선택적 확장**: 트래픽이 몰리는 검색/카탈로그만 스케일 아웃 | **네트워크 지연과 부분 실패**: 로컬 호출(ns) → 네트워크 호출(ms) |
| **장애 격리**: 추천 서비스가 죽어도 결제는 동작 | **데이터 일관성 관리**: ACID 대신 최종 일관성(Eventual Consistency) |
| **기술 다양성**: 검색은 Rust/Go, 정산은 Java/Kotlin 선택 가능 | **관측성 비용**: 분산 추적, 중앙 로깅, 메트릭 없이는 장애 원인 파악 불가 |

> [!IMPORTANT]
> **MSA 도입을 정당화하는 신호**:
> - 여러 팀이 하나의 코드베이스에 동시에 머지하면서 배포 병목과 충돌이 일상화되었다.
> - 특정 도메인의 트래픽 패턴이 극단적으로 달라 독립 스케일링이 비용 효율적이다.
> - 보안·규제(예: PCI-DSS 결제 영역) 때문에 물리적/네트워크 격리가 필수다.
>
> 반대로 **개발자 5~10명의 초기 제품**이나 **요구사항이 매주 뒤바뀌는 단계**라면 MSA보다 모듈러 모놀리스가 훨씬 합리적이다.

## 13.2 서비스 분해 전략과 적정 크기

MSA 실패의 1순위 원인은 **너무 잘게 쪼갠 나노서비스(Nanoservice)** 또는 **데이터베이스 테이블 단위로 쪼갠 엔티티 서비스**다. 서비스를 나누는 검증된 기준은 다음 두 가지다.

### 1. 비즈니스 역량 및 DDD Bounded Context 기반 분해

"사용자 테이블 서비스", "주문 테이블 서비스"처럼 CRUD 단위로 나누지 말고, **유비쿼터스 언어와 변경 주기가 일치하는 비즈니스 경계**로 나눈다.

- **카탈로그/검색 서비스**: 읽기 비중 95%, 상품 설명·이미지·색인 중심
- **주문 서비스**: 주문 생명주기 상태 머신, 취소/환불 규칙
- **결제 서비스**: 외부 PG 연동, 승인/취소/정산, 높은 보안 등급
- **재고 서비스**: 동시성 제어, 선점(Reservation), 입출고 이력
- **알림 서비스**: 이메일/SMS/푸시 발송, 높은 실패 허용 및 재시도

### 2. 콘웨이의 법칙과 역 콘웨이 기동

시스템 구조는 조직의 커뮤니케이션 구조를 닮는다(**콘웨이의 법칙**). 프론트엔드팀, 백엔드팀, DBA팀으로 나뉜 조직에서 MSA를 도입하면 하나의 기능을 추가할 때마다 세 팀을 거쳐야 하는 병목이 생긴다. 따라서 아키텍처에 맞게 **특정 Bounded Context를 끝까지 책임지는 크로스펑셔널 팀(Two-Pizza Team)**을 구성하는 **역 콘웨이 기동(Inverse Conway Maneuver)**이 필요하다.

## 13.3 Database per Service 원칙

MSA에서 가장 타협하기 어려운 핵심 원칙은 **서비스마다 독립된 데이터 저장소를 소유해야 한다**는 것이다. 여기서 "독립"은 반드시 물리 서버가 달라야 한다는 뜻은 아니며, **다른 서비스가 이 서비스의 DB 테이블에 직접 SQL을 날리지 못하고 오직 공개 API/이벤트로만 접근한다**는 의미다.

```mermaid
flowchart TB
    subgraph OrderSvc["주문 서비스"]
        OAPI["Order API"]
        ODB[("Order DB<br/>(PostgreSQL)")]
        OAPI --> ODB
    end

    subgraph CatalogSvc["카탈로그 서비스"]
        CAPI["Catalog API"]
        CDB[("Catalog DB<br/>(MongoDB / ES)")]
        CAPI --> CDB
    end

    subgraph InventorySvc["재고 서비스"]
        IAPI["Inventory API"]
        IDB[("Inventory DB<br/>(PostgreSQL + Redis)")]
        IAPI --> IDB
    end

    OAPI -->|"상품 정보 조회 (HTTP/gRPC)"| CAPI
    OAPI -->|"주문 생성 이벤트 발행"| Broker(("Kafka"))
    Broker -->|"이벤트 구독"| IAPI
```

### 공유 데이터베이스(Shared DB)가 치명적인 이유

- **스키마 결합**: 주문팀이 컬럼 이름을 바꿨는데 알림팀 배치 쿼리가 깨진다.
- **성능 간섭**: 리포트 서비스의 무거운 `JOIN` 쿼리가 주문 서비스의 트랜잭션 락을 잡는다.
- **폴리글랏 퍼시스턴스 불가**: 서비스 특성에 맞는 저장소(예: 검색용 OpenSearch, 세션용 Redis, 정산용 PostgreSQL)를 고를 수 없다.

> [!TIP]
> **데이터 조인이 필요할 때의 3가지 해법**:
> 1. **API 조합(API Composition)**: API 게이트웨이나 BFF가 여러 서비스의 응답을 병렬 호출해 합친다.
> 2. **이벤트 기반 로컬 복제**: 주문 서비스가 자주 참조하는 상품명·가격 스냅샷을 이벤트로 받아 자체 DB에 읽기 전용으로 보관한다.
> 3. **CQRS 읽기 전용 뷰**: 대시보드·관리자 검색처럼 복잡한 교차 조회는 별도의 조회 전용 서비스/인덱스로 분리한다.

## 13.4 MSA 핵심 인프라 구성 요소

서비스가 늘어나면 비즈니스 로직만큼이나 **주변 인프라 패턴**이 중요해진다.

```mermaid
flowchart LR
    Client["웹 / 모바일 앱"] --> GW["API Gateway<br/>(인증·라우팅·속도제한)"]
    GW --> BFF["BFF (선택)<br/>(화면 맞춤 응답 조합)"]
    BFF --> S1["주문 서비스"]
    BFF --> S2["카탈로그 서비스"]
    BFF --> S3["결제 서비스"]

    S1 --- SD["서비스 디스커버리<br/>(Kubernetes DNS)"]
    S2 --- SD
    S3 --- SD

    S1 --- CFG["설정/시크릿 관리<br/>(ConfigMap / Vault)"]
    S1 -.-> OBS["관측성 스택<br/>(OTel · Prometheus · Grafana)"]
    S2 -.-> OBS
    S3 -.-> OBS
```

| 구성 요소 | 역할 | 대표 도구 |
| :--- | :--- | :--- |
| **API Gateway** | 단일 진입점, JWT 인증 검증, Rate Limiting, 라우팅, SSL 종료 | Kong, Envoy, Spring Cloud Gateway |
| **BFF (Backend for Frontend)** | 웹·iOS·안드로이드 등 클라이언트 특성에 맞춘 API 응답 조합 | Node.js/NestJS, Kotlin, Go |
| **Service Discovery** | 동적으로 변하는 컨테이너 IP 대신 논리 이름으로 서비스 탐색 | Kubernetes DNS/Service, Consul |
| **Externalized Config** | 재빌드 없이 환경별 설정·비밀키 주입 | Kubernetes ConfigMap/Secret, HashiCorp Vault |
| **Observability** | 로그·메트릭·분산 트레이스를 상관관계 ID로 연결 | OpenTelemetry, Jaeger, Prometheus, Loki |

### API Gateway 라우팅 예시 (Spring Cloud Gateway)

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: http://order-service.commerce.svc.cluster.local:8080
          predicates:
            - Path=/api/v1/orders/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50
                redis-rate-limiter.burstCapacity: 100
        - id: catalog-service
          uri: http://catalog-service.commerce.svc.cluster.local:8080
          predicates:
            - Path=/api/v1/products/**
```

### API 조합(API Composition) 예시

주문 상세 화면을 그리기 위해 주문·상품·배송 세 서비스의 정보를 합쳐야 한다면, BFF나 조회 조합 계층에서 **병렬 호출 + 부분 실패 허용** 방식으로 응답을 만든다.

```java
@Service
public class OrderDetailComposer {

    private final OrderClient orderClient;
    private final DeliveryClient deliveryClient;
    private final ExecutorService ioExecutor;

    public OrderDetailComposer(
        OrderClient orderClient,
        DeliveryClient deliveryClient,
        ExecutorService ioExecutor
    ) {
        this.orderClient = orderClient;
        this.deliveryClient = deliveryClient;
        this.ioExecutor = ioExecutor;
    }

    public OrderDetailResponse compose(Long orderId) {
        CompletableFuture<OrderSummary> orderFuture =
            CompletableFuture.supplyAsync(() -> orderClient.getOrder(orderId), ioExecutor);

        // 배송 조회 실패는 전체 주문 상세 실패로 번지지 않게 폴백(빈 상태) 처리
        CompletableFuture<DeliveryStatus> deliveryFuture =
            CompletableFuture.supplyAsync(() -> deliveryClient.getStatus(orderId), ioExecutor)
                .exceptionally(ex -> DeliveryStatus.unavailable());

        OrderSummary order = orderFuture.join();
        DeliveryStatus delivery = deliveryFuture.join();

        return OrderDetailResponse.of(order, delivery);
    }
}
```

### 서비스 배포·운영 필수 계약: 헬스 체크와 우아한 종료

독립 배포가 잦은 MSA 환경에서는 컨테이너가 안전하게 뜨고 내려가도록 **Liveness/Readiness 프로브**와 **Graceful Shutdown**을 기본으로 구성한다.

```yaml
# Kubernetes Deployment 프로브 설정 예시
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 20
  periodSeconds: 10
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

```yaml
# Spring Boot Graceful Shutdown 설정
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
management:
  endpoint:
    health:
      probes:
        enabled: true
```

> [!WARNING]
> **Smart Endpoints and Dumb Pipes**: API Gateway에 복잡한 비즈니스 로직(결제 분기, 주문 상태 검증 등)을 넣기 시작하면 게이트웨이가 거대한 병목이자 단일 장애점(SPOF)이 된다. 게이트웨이는 인증, 라우팅, 로깅, 속도 제한 같은 **횡단 관심사**만 처리해야 한다.

## 13.5 서비스 계약과 팀 경계 운영 원칙

기술 아키텍처가 잘 나뉘어 있어도 협업 방식이 맞지 않으면 금세 결합도가 높아진다.

| 원칙 | 실무 적용 방법 |
| :--- | :--- |
| **API-First 계약** | 구현 전에 OpenAPI/Protobuf/AsyncAPI 스펙을 먼저 합의해 병렬 개발 |
| **하위 호환성 보장** | 기존 필드 삭제·변경 금지, 신규 필드는 옵셔널로 추가 |
| **SLA/SLO 명시** | 각 서비스 소유 팀이 p99 지연·가용성 목표(예: 99.9%)와 온콜 책임을 문서화 |
| **독립 테스트 전략** | 계약 테스트(Pact 등)로 상대 서비스 실제 기동 없이 인터페이스 검증 |

> [!NOTE]
> **Twelve-Factor App과 무상태(Stateless) 설계**: 마이크로서비스 컨테이너는 언제든 종료되고 다른 노드에서 재시작될 수 있다. 로컬 디스크에 업로드 파일을 저장하거나 JVM 메모리에 사용자 세션을 두지 말고, 객체 스토리지(S3 등)와 분산 세션/JWT를 사용하라.

## 13.6 분산 모놀리스 징후 체크리스트

MSA를 구축했는데도 아래 항목 중 2개 이상에 해당한다면 **분산 모놀리스**에 빠졌을 가능성이 높다.

1. **동시 배포(Lockstep Deployment)**: 작은 기능 하나를 수정했는데 서비스 3~4개를 같은 날짜에 맞춰 배포해야 한다.
2. **긴 동기 호출 체인**: 클라이언트 요청 하나가 `A → B → C → D → E`처럼 4단계 이상 동기 HTTP 호출로 이어진다.
3. **데이터베이스 공유**: 서로 다른 서비스가 같은 테이블에 `INSERT`/`UPDATE`를 수행한다.
4. **공통 도메인 라이브러리 강결합**: 도메인 로직이 든 공유 JAR/패키지 버전이 바뀌면 모든 서비스를 재배포해야 한다.
5. **로컬/통합 테스트 불가**: 하나의 서비스를 검증하려면 나머지 10개 서비스를 전부 띄워야 한다.

## 요약

- MSA의 본질은 작은 코드 크기가 아니라 **팀의 자율성, 독립 배포, 장애 격리**다.
- **Database per Service**와 **Bounded Context 기반 분해**가 핵심 원칙이며, 공유 DB는 분산 모놀리스로 가는 지름길이다.
- API Gateway, Service Discovery, 중앙 설정 관리, 관측성 같은 인프라 기반이 준비되어야 운영 복잡도를 감당할 수 있다.
- 동시 배포나 긴 동기 호출 체인이 보인다면 서비스 경계와 통신 방식을 즉시 재설계해야 한다.

## 연습문제

1. 커머스 플랫폼에서 "쿠폰 발급 및 적용" 기능을 별도 마이크로서비스로 분리할지, 기존 `order` 서비스나 `promotion` 서비스에 포함할지 **변경 주기, 트래픽, 팀 소유권, 데이터 결합도** 관점에서 의사결정 기준을 작성하라.
2. `order-service`가 `product-service`의 DB를 직접 `SELECT`해서 상품명을 가져오는 구조를 발견했다. 이를 `Database per Service` 원칙에 맞게 개선하는 두 가지 방법(동기 API 호출, 이벤트 복제)을 설계하고 비교하라.
3. 웹과 모바일 앱이 동일한 마이크로서비스들을 사용할 때 **BFF(Backend for Frontend)** 패턴이 왜 유용한지 구체적인 응답 페이로드 차이 예시와 함께 설명하라.
4. 현재 팀(또는 가상의 조직)에 위 "분산 모놀리스 징후 체크리스트"를 적용해 보고, 가장 시급히 개선할 1순위 항목과 해결책을 ADR 요약 형식으로 정리하라.

---

[◀ 이전: 12장. 모듈러 모놀리스 설계와 점진적 분리](ch12-모듈러모놀리스설계와점진적분리.md) | [📖 목차](00-목차.md) | [다음: 14장. 서비스 간 통신: 동기 REST·gRPC와 비동기 메시징 ▶](ch14-서비스간통신_동기REST_gRPC와비동기메시징.md)
