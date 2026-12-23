# 14장. 외부 API 연동과 RestClient

[◀ 이전: 13장. Redis 캐싱과 비동기 처리](ch13-Redis캐싱과비동기처리.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트 전략 (JUnit 5) ▶](ch15-테스트전략_JUnit5.md)

---

## 학습 목표

- Spring 6.1+에서 도입된 동기식 HTTP 클라이언트 `RestClient`의 설계 배경과 사용법을 이해한다.
- 연결 타임아웃(Connect Timeout)과 응답 타임아웃(Read Timeout)을 반드시 설정해 장애 전파를 막는다.
- Resilience4j의 Circuit Breaker와 Retry로 외부 API 장애에 복원력 있게 대응한다.
- Spring HTTP Interface(`@HttpExchange`)로 선언적 API 클라이언트를 구현한다.

---

## 14.1 `RestTemplate`에서 `RestClient`로

Spring Boot 3.2(Spring Framework 6.1)부터는 기존 `RestTemplate`을 대체하는 현대적인 Fluent API 클라이언트인 **`RestClient`** 가 제공됩니다.

| 클라이언트 | 프로그래밍 모델 | 특징 |
|---|---|---|
| `RestTemplate` | 동기 블로킹 | 유지보수 모드, 메서드 오버로드가 많음 |
| `WebClient` | 논블로킹 리액티브 | WebFlux 의존성 필요, 동기 코드에서 `.block()` 남용 우려 |
| **`RestClient`** | **동기 블로킹** | **WebFlux 없이 Fluent API 제공, 가상 스레드와 높은 궁합** |
| **HTTP Interface** | 선언적 인터페이스 | `@GetExchange`/`@PostExchange`로 OpenFeign처럼 간결하게 작성 |

---

## 14.2 타임아웃 설정과 `RestClient` 빈 구성

외부 API 호출에서 가장 위험한 실수는 **타임아웃 없는 기본 설정**입니다. 외부 결제 서버가 응답하지 않으면 우리 서버의 스레드 풀이 모두 고갈되어 전체 서비스 장애로 번집니다.

```java
package com.example.shop.external;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.MediaType;
import org.springframework.http.client.SimpleClientHttpRequestFactory;
import org.springframework.web.client.RestClient;

import java.time.Duration;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient paymentRestClient(
            RestClient.Builder builder,
            @Value("${external.payment.base-url}") String baseUrl,
            @Value("${external.payment.api-key}") String apiKey
    ) {
        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        factory.setConnectTimeout(Duration.ofSeconds(2));
        factory.setReadTimeout(Duration.ofSeconds(5));

        return builder
                .baseUrl(baseUrl)
                .requestFactory(factory)
                .defaultHeader(HttpHeaders.ACCEPT, MediaType.APPLICATION_JSON_VALUE)
                .defaultHeader("X-API-Key", apiKey)
                .defaultStatusHandler(HttpStatusCode::is4xxClientError, (req, res) -> {
                    throw new PaymentClientException(
                            "결제 API 4xx 오류: status=" + res.getStatusCode().value());
                })
                .defaultStatusHandler(HttpStatusCode::is5xxServerError, (req, res) -> {
                    throw new PaymentServerException(
                            "결제 API 5xx 오류: status=" + res.getStatusCode().value());
                })
                .build();
    }
}
```

```yaml
external:
  payment:
    base-url: https://api.payment.example.com
    api-key: ${PAYMENT_API_KEY:dev-key}
```

> [!TIP]
> Spring Boot가 자동 구성하는 `RestClient.Builder` 빈을 주입받아 `.build()`하면 Micrometer 관측 메트릭, 트레이싱 헤더 전파, Jackson 메시지 컨버터 설정이 자동으로 유지됩니다.

### `RestClient` 요청·응답 처리

```java
package com.example.shop.external;

import org.springframework.http.MediaType;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class PaymentGatewayClient {

    private final RestClient paymentRestClient;

    public PaymentGatewayClient(RestClient paymentRestClient) {
        this.paymentRestClient = paymentRestClient;
    }

    public PaymentResponse approve(PaymentRequest request) {
        return paymentRestClient.post()
                .uri("/v1/payments/approve")
                .contentType(MediaType.APPLICATION_JSON)
                .body(request)
                .retrieve()
                .body(PaymentResponse.class);
    }

    public PaymentStatusResponse getStatus(String paymentKey) {
        return paymentRestClient.get()
                .uri("/v1/payments/{paymentKey}", paymentKey)
                .retrieve()
                .body(PaymentStatusResponse.class);
    }

    public record PaymentRequest(String orderId, long amount, String method) {
    }

    public record PaymentResponse(String paymentKey, String status, long approvedAmount) {
    }

    public record PaymentStatusResponse(String paymentKey, String status) {
    }
}
```

커스텀 예외 클래스도 간결하게 정의합니다.

```java
package com.example.shop.external;

public class PaymentClientException extends RuntimeException {
    public PaymentClientException(String message) {
        super(message);
    }
}

class PaymentServerException extends RuntimeException {
    public PaymentServerException(String message) {
        super(message);
    }
}
```

---

## 14.3 Resilience4j로 Retry와 Circuit Breaker 적용

일시적인 네트워크 순단에는 **Retry(재시도)** 가 효과적이지만, 외부 서버가 완전히 다운되었을 때 계속 재시도하면 오히려 상대 서버를 압박하고 우리 서버의 응답도 늦어집니다. 이때 **Circuit Breaker(서킷 브레이커)** 로 빠르게 실패(Fail-fast)하고 Fallback을 반환합니다.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: 실패율이 임계치(예: 50%) 초과
    OPEN --> HALF_OPEN: 대기 시간(예: 30초) 경과
    HALF_OPEN --> CLOSED: 시험 호출 성공
    HALF_OPEN --> OPEN: 시험 호출 실패
```

### 의존성 및 설정

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-aop'
    implementation 'io.github.resilience4j:resilience4j-spring-boot3:2.2.0'
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentApi:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 3
        ignore-exceptions:
          - com.example.shop.external.PaymentClientException
  retry:
    instances:
      paymentApi:
        max-attempts: 3
        wait-duration: 500ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - org.springframework.web.client.ResourceAccessException
          - com.example.shop.external.PaymentServerException
        ignore-exceptions:
          - com.example.shop.external.PaymentClientException
```

> [!IMPORTANT]
> 4xx 오류(`PaymentClientException`)는 잘못된 요청이므로 재시도하거나 서킷 브레이커 실패율에 포함하지 않는 것이 원칙입니다. 특히 **결제 승인(POST)처럼 멱등성이 보장되지 않는 API**는 서버가 **Idempotency-Key(멱등성 키)** 를 지원할 때만 Retry를 적용하세요.

### 서비스 계층 적용

```java
package com.example.shop.external;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class ResilientPaymentService {

    private static final Logger log = LoggerFactory.getLogger(ResilientPaymentService.class);

    private final PaymentGatewayClient client;

    public ResilientPaymentService(PaymentGatewayClient client) {
        this.client = client;
    }

    @Retry(name = "paymentApi")
    @CircuitBreaker(name = "paymentApi", fallbackMethod = "getStatusFallback")
    public PaymentGatewayClient.PaymentStatusResponse getStatus(String paymentKey) {
        return client.getStatus(paymentKey);
    }

    @SuppressWarnings("unused")
    private PaymentGatewayClient.PaymentStatusResponse getStatusFallback(
            String paymentKey,
            Throwable cause
    ) {
        log.warn("결제 상태 조회 Fallback 실행: paymentKey={}, cause={}", paymentKey, cause.toString());
        return new PaymentGatewayClient.PaymentStatusResponse(paymentKey, "UNKNOWN");
    }
}
```

> [!TIP]
> Spring Resilience4j 기본 AOP 순서에서는 `Retry`가 `CircuitBreaker`보다 **바깥쪽**에 있어 재시도가 서킷 오픈 시에도 동작할 수 있습니다. 의도에 따라 `resilience4j.retry.retry-aspect-order`와 `circuit-breaker-aspect-order`를 명시적으로 조정하세요.

---

## 14.4 HTTP Interface 선언적 클라이언트

Spring Framework 6의 HTTP Interface를 사용하면 인터페이스 선언만으로 외부 API 클라이언트를 자동 생성할 수 있습니다.

```java
package com.example.shop.external;

import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.service.annotation.GetExchange;
import org.springframework.web.service.annotation.HttpExchange;
import org.springframework.web.service.annotation.PostExchange;

@HttpExchange("/v1/payments")
public interface PaymentHttpInterface {

    @PostExchange("/approve")
    PaymentGatewayClient.PaymentResponse approve(
            @RequestBody PaymentGatewayClient.PaymentRequest request
    );

    @GetExchange("/{paymentKey}")
    PaymentGatewayClient.PaymentStatusResponse getStatus(
            @PathVariable String paymentKey
    );
}
```

`RestClientAdapter`와 `HttpServiceProxyFactory`로 프록시 빈을 등록합니다.

```java
package com.example.shop.external;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.support.RestClientAdapter;
import org.springframework.web.service.invoker.HttpServiceProxyFactory;

@Configuration
public class HttpInterfaceConfig {

    @Bean
    public PaymentHttpInterface paymentHttpInterface(RestClient paymentRestClient) {
        RestClientAdapter adapter = RestClientAdapter.create(paymentRestClient);
        HttpServiceProxyFactory factory = HttpServiceProxyFactory.builderFor(adapter).build();
        return factory.createClient(PaymentHttpInterface.class);
    }
}
```

이제 서비스 계층에서는 일반 Spring 빈처럼 `PaymentHttpInterface`를 주입받아 호출하면 됩니다.

---

## 14.5 외부 API 연동 실무 체크리스트

1. **Connect/Read Timeout 필수**: HTTP 클라이언트 빈을 만들 때 항상 명시적으로 지정합니다.
2. **요청·응답 로깅 시 민감 정보 마스킹**: `Authorization`, `X-API-Key`, 카드번호, 주민번호가 로그에 남지 않도록 주의합니다.
3. **멱등성(Idempotency-Key)**: 결제·출금·주문 생성 요청 재시도 시 중복 처리를 막기 위해 고유 키 헤더를 포함합니다.
4. **테스트 격리**: 외부 API를 실제 호출하는 테스트 대신 `MockRestServiceServer`나 WireMock으로 스텁 응답을 검증합니다.

---

## 요약

- `RestClient`는 Spring 6.1+의 현대적인 동기식 HTTP 클라이언트로, `RestClient.Builder`를 주입받아 관측성과 컨버터를 재사용합니다.
- 모든 외부 호출에는 연결·응답 타임아웃을 반드시 설정하고, `defaultStatusHandler`로 4xx/5xx 오류를 도메인 예외로 변환합니다.
- Resilience4j의 `@Retry`와 `@CircuitBreaker`를 조합해 일시적 장애와 연쇄 장애 모두에 대비하며, 4xx 오류는 실패율 집계에서 제외합니다.
- `@HttpExchange` 기반 HTTP Interface를 사용하면 반복적인 호출 보일러플레이트를 크게 줄일 수 있습니다.

## 연습문제

1. `RestClient`에 `ClientHttpRequestInterceptor`를 추가해 요청 메서드, URI, HTTP 상태 코드, 소요 시간(ms)을 로깅해 보세요.
2. 결제 승인 요청에 `Idempotency-Key` 헤더를 자동으로 붙이도록 `PaymentHttpInterface.approve(...)`에 `@RequestHeader`를 추가하세요.
3. `MockRestServiceServer`를 사용해 `PaymentGatewayClient.getStatus()`가 200 OK와 503 Service Unavailable을 반환할 때의 동작을 각각 검증하는 단위 테스트를 작성하세요.
4. `CircuitBreakerRegistry`에서 `paymentApi` 서킷 브레이커의 상태(`CLOSED`, `OPEN`, `HALF_OPEN`)를 로그로 출력하는 테스트를 작성해 상태 전이를 확인하세요.

---

[◀ 이전: 13장. Redis 캐싱과 비동기 처리](ch13-Redis캐싱과비동기처리.md) | [📖 목차](00-목차.md) | [다음: 15장. 테스트 전략 (JUnit 5) ▶](ch15-테스트전략_JUnit5.md)
