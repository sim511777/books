# 16장. Actuator와 관측 가능성

[◀ 이전: 15장. 테스트 전략과 JUnit 5](ch15-테스트전략_JUnit5.md) | [📖 목차](00-목차.md) | [다음: 17장. Docker 배포와 운영 ▶](ch17-Docker배포와운영.md)

---

애플리케이션을 개발 환경에서 정상적으로 실행하는 것과 프로덕션 환경에서 안정적으로 **운영**하는 것은 완전히 다른 문제입니다. 트래픽이 몰릴 때 응답 시간이 왜 급증하는지, 특정 외부 API 장애가 전체 스레드 풀을 고갈시키고 있지는 않은지, 컨테이너가 재시작되어야 할 상태인지 실시간으로 파악할 수 없다면 장애 대응은 추측에 의존할 수밖에 없습니다.

현대 백엔드 운영에서는 이를 **관측 가능성(Observability)**이라 부르며, 다음 세 가지 축으로 구성됩니다.

- **메트릭(Metrics)**: CPU, 메모리, 요청 수(QPS), 응답 시간(p95/p99), 커넥션 풀 사용량 등 시계열 수치 데이터
- **로그(Logs)**: 요청·예외·비즈니스 이벤트의 구조화된 텍스트 기록
- **트레이스(Traces)**: 분산 서비스 간 하나의 요청이 거치는 전체 호출 경로와 구간별 소요 시간

```mermaid
flowchart LR
    App["Spring Boot 앱<br/>(Actuator + Micrometer + OTel)"]
    Prom["Prometheus<br/>(Metrics 수집)"]
    Loki["Loki / Elasticsearch<br/>(Structured JSON Logs)"]
    Tempo["Tempo / Jaeger<br/>(Distributed Traces)"]
    Grafana["Grafana<br/>(통합 대시보드 · 알림)"]

    App -->|"/actuator/prometheus"| Prom
    App -->|"stdout JSON"| Loki
    App -->|"OTLP gRPC/HTTP"| Tempo
    Prom --> Grafana
    Loki --> Grafana
    Tempo --> Grafana
```

이 장에서는 **Spring Boot 3.4**를 기준으로 Actuator의 헬스 체크(Readiness/Liveness), Micrometer + Prometheus 메트릭 수집, 구조화된 JSON 로깅, OpenTelemetry 기반 분산 추적까지 실무 관측 가능성 체계를 단계별로 구축합니다.

---

## 16.1 Spring Boot Actuator 시작하기

Spring Boot Actuator는 프로덕션 환경에서 애플리케이션의 상태와 내부 정보를 HTTP 또는 JMX 엔드포인트로 노출해 주는 공식 모듈입니다.

### 의존성 추가

`build.gradle.kts`에 Actuator와 Micrometer Prometheus 레지스트리를 추가합니다.

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    runtimeOnly("io.micrometer:micrometer-registry-prometheus")
}
```

### 엔드포인트 노출 및 보안 설정

보안상의 이유로 운영 환경에서는 모든 엔드포인트(`*`)를 외부에 열어 두면 안 됩니다. 필요한 엔드포인트만 선택적으로 노출하고, 가능하면 **관리용 포트(`management.server.port`)**를 서비스 포트와 분리해 내부 네트워크에서만 접근하도록 구성합니다.

```yaml
server:
  port: 8080

management:
  server:
    port: 8081 # 내부망 전용 관리 포트 분리
  endpoints:
    web:
      base-path: /actuator
      exposure:
        include: health, info, metrics, prometheus
  endpoint:
    health:
      show-details: when_authorized # 인증된 요청에만 상세 정보 노출
      probes:
        enabled: true # Kubernetes liveness/readiness 프로브 활성화
  info:
    env:
      enabled: true
    java:
      enabled: true
    os:
      enabled: true

info:
  app:
    name: order-service
    version: 1.0.0
```

> [!WARNING]
> `/actuator/env`, `/actuator/heapdump`, `/actuator/beans`, `/actuator/mappings` 같은 민감한 엔드포인트는 자격 증명, 환경 변수, 내부 구조가 노출될 수 있습니다. 반드시 `exposure.include`로 허용 목록(allowlist)을 지정하고, Spring Security 및 방화벽으로 접근을 제한하세요.

주요 내장 엔드포인트는 다음과 같습니다.

| 엔드포인트 | 용도 | 운영 환경 권장 여부 |
| --- | --- | --- |
| `/actuator/health` | 애플리케이션 및 의존 리소스 상태 요약 | 허용 (상세 정보 제한) |
| `/actuator/health/liveness` | 프로세스 생존 여부 확인 (재시작 판단) | 허용 (내부망) |
| `/actuator/health/readiness` | 트래픽 수신 가능 여부 확인 (LB 편입 판단) | 허용 (내부망) |
| `/actuator/info` | 앱 버전, 빌드/Git 커밋 정보 | 허용 |
| `/actuator/metrics` | Micrometer 메트릭 목록 및 단건 조회 | 내부망 전용 |
| `/actuator/prometheus` | Prometheus 스크랩 포맷 메트릭 노출 | 내부망 전용 |
| `/actuator/env` / `heapdump` | 환경 변수 / JVM 힙 덤프 | 기본 비노출 (필수 시 인증 후 제한 사용) |

---

## 16.2 헬스 체크와 Liveness / Readiness 프로브

Kubernetes나 AWS ECS 같은 오케스트레이터는 컨테이너의 상태를 두 가지 관점에서 구분해 판단합니다.

- **Liveness Probe (`/actuator/health/liveness`)**: 애플리케이션 내부가 복구 불가능한 교착 상태(deadlock 등)에 빠졌는지 확인합니다. 실패 시 오케스트레이터가 **컨테이너를 재시작**합니다.
- **Readiness Probe (`/actuator/health/readiness`)**: DB 연결, 캐시, 초기화 작업이 완료되어 실제 사용자 트래픽을 받을 수 있는지 확인합니다. 실패 시 컨테이너를 죽이지 않고 **로드밸런서(Service) 대상에서 일시 제외**합니다.

### 헬스 그룹(Health Groups) 세분화

Readiness 실패가 Liveness 실패로 번지지 않도록 프로브 그룹에 포함될 헬스 인디케이터를 명확히 분리합니다.

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        liveness:
          include: livenessState, ping
        readiness:
          include: readinessState, db, redis
```

> [!CAUTION]
> Liveness 프로브에 외부 DB나 결제 API 헬스 체크를 절대 포함하지 마세요. DB에 일시적인 장애가 발생했을 때 모든 애플리케이션 파드가 일제히 재시작되는 **연쇄 장애(Cascading Failure)**로 이어집니다.

### 커스텀 HealthIndicator 작성

외부 API 연동 상태나 내부 큐 포화도 등을 직접 점검하려면 `HealthIndicator` 빈을 등록합니다.

```java
package com.example.order.observability;

import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

@Component("paymentGateway")
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentClient paymentClient;

    public PaymentGatewayHealthIndicator(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }

    @Override
    public Health health() {
        long start = System.nanoTime();
        try {
            boolean reachable = paymentClient.ping();
            long elapsedMs = (System.nanoTime() - start) / 1_000_000;

            if (reachable) {
                return Health.up()
                        .withDetail("latencyMs", elapsedMs)
                        .build();
            }
            return Health.down()
                    .withDetail("reason", "Payment gateway returned unhealthy status")
                    .withDetail("latencyMs", elapsedMs)
                    .build();
        } catch (Exception e) {
            return Health.down(e)
                    .withDetail("endpoint", paymentClient.getBaseUrl())
                    .build();
        }
    }
}
```

관리 포트(`8081`)로 `/actuator/health`를 호출하면 다음과 같은 응답을 확인할 수 있습니다.

```bash
curl -s http://localhost:8081/actuator/health | jq .
```

```json
{
  "status": "UP",
  "groups": ["liveness", "readiness"],
  "components": {
    "db": {
      "status": "UP",
      "details": {
        "database": "PostgreSQL",
        "validationQuery": "isValid()"
      }
    },
    "paymentGateway": {
      "status": "UP",
      "details": {
        "latencyMs": 18
      }
    },
    "livenessState": { "status": "UP" },
    "readinessState": { "status": "UP" }
  }
}
```

---

## 16.3 Micrometer와 Prometheus 메트릭

**Micrometer**는 Java 생태계의 메트릭 파사드(SLF4J의 메트릭 버전)입니다. 코드에서 특정 모니터링 벤더에 종속되지 않고 메트릭을 기록하면, 런타임에 Prometheus, Datadog, CloudWatch 등 원하는 백엔드로 내보낼 수 있습니다.

### 공통 태그 및 HTTP 백분위수(Histogram) 설정

서비스 이름과 환경 태그를 공통으로 부여하고, 응답 시간의 p50/p95/p99를 계산할 수 있도록 히스토그램 버킷을 활성화합니다.

```yaml
management:
  metrics:
    tags:
      application: order-service
      environment: ${SPRING_PROFILES_ACTIVE:local}
    distribution:
      percentiles-histogram:
        http.server.requests: true
      sla:
        http.server.requests: 50ms, 100ms, 250ms, 500ms, 1s
```

### 비즈니스 커스텀 메트릭 기록하기

인프라 메트릭(JVM 힙, GC, HikariCP, HTTP 요청 수)은 Spring Boot가 자동 등록하지만, **주문 성공 건수**, **결제 실패 건수**, **처리 대기 큐 크기** 같은 비즈니스 메트릭은 직접 계측해야 합니다.

| 미터(Meter) 타입 | 특징 | 대표 사용 예 |
| --- | --- | --- |
| `Counter` | 단조 증가만 하는 누적 카운터 | 주문 생성 수, 로그인 실패 수 |
| `Gauge` | 현재 시점의 스냅샷 값 (증감 가능) | 재고 캐시 크기, 대기 작업 큐 길이 |
| `Timer` | 작업 횟수 + 총 소요 시간 + 최대값 + 분포 | 외부 결제 API 호출 시간, 배치 소요 시간 |
| `DistributionSummary` | 시간 외 임의 수치의 분포 | 주문 금액 분포, 요청 페이로드 크기 |

```java
package com.example.order.observability;

import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;
import org.springframework.stereotype.Component;

import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.Supplier;

@Component
public class OrderMetrics {

    private final Counter orderCreatedCounter;
    private final MeterRegistry meterRegistry;
    private final Timer orderProcessTimer;
    private final AtomicInteger pendingOrders = new AtomicInteger(0);

    public OrderMetrics(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.orderCreatedCounter = Counter.builder("orders.created")
                .description("Total number of created orders")
                .register(meterRegistry);

        this.orderProcessTimer = Timer.builder("orders.process.duration")
                .description("Time spent processing an order")
                .publishPercentileHistogram()
                .register(meterRegistry);

        meterRegistry.gauge("orders.pending", pendingOrders);
    }

    public void incrementCreated() {
        orderCreatedCounter.increment();
    }

    public void incrementFailed(String reason) {
        Counter.builder("orders.failed")
                .tag("reason", reason) // 저카디널리티 값만 사용!
                .register(meterRegistry)
                .increment();
    }

    public <T> T recordProcessing(Supplier<T> action) {
        pendingOrders.incrementAndGet();
        long start = System.nanoTime();
        try {
            return action.get();
        } finally {
            orderProcessTimer.record(System.nanoTime() - start, TimeUnit.NANOSECONDS);
            pendingOrders.decrementAndGet();
        }
    }
}
```

> [!WARNING]
> **카디널리티 폭발(Cardinality Explosion) 주의**: `userId`, `orderId`, `email`처럼 값의 종류가 무한히 늘어나는 식별자를 메트릭 **태그(label)**로 절대 넣지 마세요. Prometheus는 태그 조합마다 새로운 시계열을 메모리에 생성하므로 OOM 장애로 직결됩니다. 태그에는 `status`, `region`, `reason`처럼 값의 집합이 작고 고정된 항목만 사용하세요.

### Prometheus 스크랩 출력 예시

```bash
curl -s http://localhost:8081/actuator/prometheus | grep "^orders_"
```

```text
# HELP orders_created_total Total number of created orders
# TYPE orders_created_total counter
orders_created_total{application="order-service",environment="prod"} 1248.0
# HELP orders_failed_total
# TYPE orders_failed_total counter
orders_failed_total{application="order-service",environment="prod",reason="OUT_OF_STOCK"} 14.0
# HELP orders_pending
# TYPE orders_pending gauge
orders_pending{application="order-service",environment="prod"} 3.0
```

Prometheus 서버의 `prometheus.yml` 설정 예시는 다음과 같습니다.

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "order-service"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["order-service:8081"]
```

---

## 16.4 구조화된 JSON 로깅

컨테이너 환경에서는 여러 파드의 표준 출력(`stdout`) 로그가 Loki, Elasticsearch, CloudWatch Logs 같은 중앙 저장소로 수집됩니다. 사람이 읽기 좋은 일반 텍스트 로그는 정규식 파싱이 깨지기 쉽고 필드별 검색이 느립니다.

### Spring Boot 3.4 내장 구조화 로깅

Spring Boot 3.4부터는 별도의 Logback 인코더 라이브러리(`logstash-logback-encoder`)를 추가하지 않아도 `application.yml` 한 줄로 **ECS**, **Logstash**, **GELF** 포맷의 JSON 로깅을 지원합니다.

```yaml
logging:
  level:
    root: INFO
    com.example.order: INFO
    org.hibernate.SQL: WARN
  structured:
    format:
      console: logstash # ecs, logstash, gelf 중 선택 가능
    ecs:
      service:
        name: order-service
        version: 1.0.0
        environment: ${SPRING_PROFILES_ACTIVE:prod}
```

출력 결과 예시(가독성을 위해 줄바꿈 표시):

```json
{
  "@timestamp": "2026-12-23T19:45:12.431Z",
  "@version": "1",
  "message": "Order created successfully orderId=1042 amount=49000",
  "logger_name": "com.example.order.service.OrderService",
  "thread_name": "tomcat-handler-18",
  "level": "INFO",
  "traceId": "6769d3f4a1b2c3d4e5f60718293a4b5c",
  "spanId": "8f1e2d3c4b5a6978",
  "userId": "user-101"
}
```

### MDC(Mapped Diagnostic Context)로 요청 컨텍스트 전파

SLF4J의 `MDC`에 사용자 ID나 주문 번호 같은 부가 정보를 담아 두면, 동일 요청 스레드에서 발생하는 모든 JSON 로그에 자동으로 해당 필드가 포함됩니다.

```java
package com.example.order.observability;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.UUID;

@Component
public class RequestContextFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {
        String requestId = request.getHeader("X-Request-Id");
        if (requestId == null || requestId.isBlank()) {
            requestId = UUID.randomUUID().toString();
        }
        MDC.put("requestId", requestId);
        response.setHeader("X-Request-Id", requestId);
        try {
            filterChain.doFilter(request, response);
        } finally {
            MDC.clear(); // 스레드 풀 재사용 시 이전 요청 정보 오염 방지
        }
    }
}
```

> [!IMPORTANT]
> 반드시 `finally` 블록에서 `MDC.clear()`를 호출하세요. 톰캣 스레드 풀은 스레드를 재사용하므로, 정리하지 않으면 다음 요청의 로그에 이전 사용자의 `requestId`나 `userId`가 섞여 기록됩니다.

---

## 16.5 OpenTelemetry 기반 분산 추적(Distributed Tracing)

마이크로서비스 환경에서는 하나의 주문 요청이 **API Gateway → Order Service → Payment Service → Notification Service**를 거칩니다. 어떤 서비스에서 지연이 발생했는지 한눈에 추적하려면 **Trace ID**와 **Span ID**를 HTTP 헤더(`traceparent`)로 전파해야 합니다.

Spring Boot 3는 **Micrometer Tracing**과 **OpenTelemetry(OTel)** 브리지를 공식 지원합니다.

### 의존성 추가

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    implementation("io.micrometer:micrometer-tracing-bridge-otel")
    implementation("io.opentelemetry:opentelemetry-exporter-otlp")
}
```

### 트레이싱 및 샘플링 설정

모든 요청을 100% 수집하면 트래픽이 많을 때 네트워크와 저장 비용이 급증하므로, 운영 환경에서는 샘플링 비율(`probability`)을 조정합니다.

```yaml
spring:
  application:
    name: order-service

management:
  tracing:
    sampling:
      probability: 0.1 # 운영 환경 권장 예: 10% (개발 환경은 1.0)
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
      timeout: 5s
```

### `@Observed`로 핵심 비즈니스 메서드 계측

Spring Boot 3의 Observation API를 사용하면 하나의 `@Observed` 애노테이션으로 **메트릭(Timer)**과 **트레이스(Span)**를 동시에 생성할 수 있습니다.

```java
package com.example.order.service;

import io.micrometer.observation.annotation.Observed;
import org.springframework.stereotype.Service;

@Service
public class PaymentOrchestrator {

    @Observed(
            name = "payment.authorize",
            contextualName = "authorize-payment",
            lowCardinalityKeyValues = {"provider", "pg-main"}
    )
    public boolean authorize(long orderId, long amount) {
        // 외부 PG API 호출 로직
        return true;
    }
}
```

> [!TIP]
> `@Observed` 애노테이션을 활성화하려면 `spring-boot-starter-aop` 의존성이 클래스패스에 포함되어 있거나, `ObservedAspect` 빈이 등록되어 있어야 합니다.

### HTTP 클라이언트의 Trace Context 자동 전파

Spring Boot가 자동 구성하는 `RestClient.Builder` 또는 `WebClient.Builder`를 주입받아 사용하면, 외부 서비스 호출 시 `traceparent` W3C 헤더가 자동으로 전파됩니다.

```java
@Configuration
public class HttpClientConfig {

    @Bean
    RestClient paymentRestClient(RestClient.Builder builder) {
        // builder를 주입받아야 Micrometer Tracing 인터셉터가 자동 적용됨
        return builder
                .baseUrl("http://payment-service:8080")
                .build();
    }
}
```

직접 `new RestTemplate()`이나 `RestClient.create()`로 생성하면 자동 계측 인터셉터가 누락되어 트레이스가 끊어지므로 주의해야 합니다.

---

## 16.6 실무 베스트 프랙티스와 흔한 실수

### 베스트 프랙티스

1. **관리 포트 분리**: `management.server.port: 8081`로 서비스 트래픽과 관측 트래픽을 분리하고, 8081 포트는 클러스터 내부 네트워크에서만 접근하도록 제한합니다.
2. **로그와 트레이스 연결**: JSON 로그에 `traceId`와 `spanId`를 포함시켜 Grafana에서 메트릭 급증 구간 → 트레이스 → 관련 로그로 즉시 드릴다운(drill-down)할 수 있게 만듭니다.
3. **RED 메서드 대시보드**: 모든 핵심 API에 대해 **R**ate(초당 요청 수), **E**rrors(오류율), **D**uration(응답 시간 p95/p99) 패널을 기본으로 구성합니다.

### 흔한 실수

- **민감한 엔드포인트 전체 노출**: `exposure.include: "*"`를 운영 환경에 그대로 배포해 `/actuator/env`에서 DB 비밀번호나 JWT 시크릿이 유출되는 사고가 자주 발생합니다.
- **Liveness에 외부 의존성 포함**: Redis나 외부 API 장애 시 모든 컨테이너가 재시작되어 복구 시간이 오히려 길어집니다.
- **고카디널리티 메트릭 태그**: 주문 ID나 사용자 ID를 `Counter` 태그로 넣어 Prometheus 메모리가 고갈됩니다.
- **MDC 미정리**: 스레드 풀 환경에서 `MDC.clear()`를 누락해 로그 컨텍스트가 뒤섞입니다.

---

## 요약

- Spring Boot Actuator는 헬스 체크, 메트릭, 빌드 정보 등 운영에 필수적인 엔드포인트를 제공하며, 반드시 허용 목록과 내부 포트로 보호해야 합니다.
- Liveness 프로브는 프로세스 생존 여부만, Readiness 프로브는 DB/캐시 등 트래픽 수신 가능 여부를 확인하도록 그룹을 분리합니다.
- Micrometer + Prometheus 조합으로 JVM 기본 메트릭과 커스텀 비즈니스 메트릭(`Counter`, `Gauge`, `Timer`)을 수집할 때는 태그 카디널리티를 낮게 유지해야 합니다.
- Spring Boot 3.4의 내장 구조화 로깅(`logging.structured.format.console: logstash`)과 `MDC`로 검색 가능한 JSON 로그를 출력합니다.
- OpenTelemetry 브리지와 `@Observed`로 메트릭과 분산 트레이스를 통합하고, `RestClient.Builder`를 주입받아 `traceparent` 헤더를 전파합니다.

---

## 연습문제

1. `/actuator/health/liveness`와 `/actuator/health/readiness` 그룹을 분리하고, 커스텀 `HealthIndicator`를 작성해 `readiness` 그룹에만 포함시켜 보세요.
2. 주문 생성 성공(`orders.created`)과 취소(`orders.cancelled`) 건수를 기록하는 `Counter`와, 주문 처리 시간을 측정하는 `Timer`를 `OrderMetrics` 클래스로 구현하고 `/actuator/prometheus` 출력 결과를 확인해 보세요.
3. `application.yml`에 `logging.structured.format.console: ecs` 설정을 적용하고, `OncePerRequestFilter`에서 `X-Request-Id` 헤더를 `MDC`에 기록한 뒤 JSON 로그에 정상 출력되는지 검증해 보세요.
4. `RestClient.create()` 대신 `RestClient.Builder`를 주입받아야 OpenTelemetry 트레이스 컨텍스트가 전파되는 이유를 설명하고, 로컬 환경에서 샘플링 비율(`1.0`)을 설정해 로그의 `traceId`가 두 서비스 간 동일하게 유지되는지 확인해 보세요.

---

[◀ 이전: 15장. 테스트 전략과 JUnit 5](ch15-테스트전략_JUnit5.md) | [📖 목차](00-목차.md) | [다음: 17장. Docker 배포와 운영 ▶](ch17-Docker배포와운영.md)
