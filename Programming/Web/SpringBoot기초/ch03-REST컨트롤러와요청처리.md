# 3장. REST 컨트롤러와 요청 처리

[◀ 이전: 2장. IoC 컨테이너와 DI 원리](ch02-IoC컨테이너와DI원리.md) | [📖 목차](00-목차.md) | [다음: 4장. DTO, 입력 검증과 전역 예외 처리 ▶](ch04-DTO_검증_예외처리.md)

---

웹 백엔드 애플리케이션의 관문은 **HTTP API 컨트롤러**입니다. 이 장에서는 Spring MVC의 `@RestController`를 이용해 RESTful 엔드포인트를 설계하고, **`ResponseEntity`**, **`@PathVariable` / `@RequestParam` / `@RequestBody`**, **Java `record` DTO**, 그리고 **springdoc-openapi(Swagger UI)**를 활용한 API 문서 자동화까지 실무 기준으로 정리합니다.

## 3.1 요청 처리 흐름과 `@RestController`

Spring MVC는 **프론트 컨트롤러 패턴**을 기반으로 동작합니다. 모든 HTTP 요청은 `DispatcherServlet`이 먼저 받은 뒤, `HandlerMapping`으로 적절한 컨트롤러 메서드를 찾고 `HttpMessageConverter`(기본값: Jackson)를 통해 JSON 요청 본문을 Java 객체로 변환(역직렬화)하거나 반환 객체를 JSON으로 변환(직렬화)합니다.

`@RestController`는 `@Controller`와 `@ResponseBody`를 합친 애노테이션으로, 메서드의 반환값을 뷰 이름이 아닌 **HTTP 응답 본문(주로 JSON)**으로 직접 기록합니다.

### REST API URL과 HTTP 메서드 설계 원칙

| 작업 | HTTP 메서드 | URL 예시 | 성공 상태 코드 |
| --- | --- | --- | --- |
| 목록 조회 | `GET` | `/api/v1/orders?page=0&size=20` | `200 OK` |
| 단건 조회 | `GET` | `/api/v1/orders/{orderId}` | `200 OK` |
| 리소스 생성 | `POST` | `/api/v1/orders` | `201 Created` (+ `Location` 헤더) |
| 전체 수정 | `PUT` | `/api/v1/orders/{orderId}` | `200 OK` |
| 부분 수정 | `PATCH` | `/api/v1/orders/{orderId}/status` | `200 OK` |
| 삭제(취소) | `DELETE` | `/api/v1/orders/{orderId}` | `204 No Content` |

- URL에는 동사(`/createOrder`) 대신 **복수형 명사(`/orders`)**를 사용합니다.
- 행위는 HTTP 메서드(`GET`, `POST`, `PATCH`, `DELETE`)로 표현합니다.

## 3.2 Java `record`로 간결한 불변 DTO 정의하기

Java 21 환경에서는 요청/응답 DTO를 **`record`**로 정의하는 것이 사실상 표준입니다. `record`는 생성자, 접근자(`name()`), `equals()`, `hashCode()`, `toString()`을 자동으로 생성하며, 기본적으로 불변(immutable)이라 안전합니다. Jackson도 별도 설정 없이 `record`를 완벽하게 직렬화·역직렬화합니다.

```java
package com.example.order.order.dto;

import java.time.Instant;

public record CreateOrderRequest(
        String customerName,
        String productCode,
        int quantity
) {
}
```

```java
package com.example.order.order.dto;

import java.time.Instant;

public record OrderResponse(
        Long id,
        String customerName,
        String productCode,
        int quantity,
        String status,
        Instant createdAt
) {
}
```

> [!NOTE]
> `record`의 접근자는 `getCustomerName()`이 아니라 필드명 그대로 `customerName()`입니다. JSON 직렬화 시 키 이름은 `"customerName"`으로 정상 출력됩니다.

## 3.3 `@PathVariable`, `@RequestParam`, `@RequestBody`, `ResponseEntity`

실무에서 가장 자주 사용하는 컨트롤러 패턴을 하나의 `OrderController`로 구현해 보겠습니다.

```java
package com.example.order.order.controller;

import com.example.order.order.dto.CreateOrderRequest;
import com.example.order.order.dto.OrderResponse;
import java.net.URI;
import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    // 학습용 인메모리 저장소 (6장에서 JPA Repository로 교체합니다)
    private final Map<Long, OrderResponse> store = new ConcurrentHashMap<>();
    private final AtomicLong sequence = new AtomicLong(1);

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(@RequestBody CreateOrderRequest request) {
        Long id = sequence.getAndIncrement();
        OrderResponse response = new OrderResponse(
                id,
                request.customerName(),
                request.productCode(),
                request.quantity(),
                "CREATED",
                Instant.now()
        );
        store.put(id, response);

        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}")
                .buildAndExpand(id)
                .toUri();

        return ResponseEntity.created(location).body(response);
    }

    @GetMapping("/{orderId}")
    public ResponseEntity<OrderResponse> getOrder(@PathVariable Long orderId) {
        OrderResponse order = store.get(orderId);
        if (order == null) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.ok(order);
    }

    @GetMapping
    public ResponseEntity<List<OrderResponse>> listOrders(
            @RequestParam(required = false) String status,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size
    ) {
        List<OrderResponse> result = store.values().stream()
                .filter(order -> status == null || order.status().equalsIgnoreCase(status))
                .skip((long) page * size)
                .limit(size)
                .toList();

        return ResponseEntity.ok(result);
    }

    @DeleteMapping("/{orderId}")
    public ResponseEntity<Void> deleteOrder(@PathVariable Long orderId) {
        if (store.remove(orderId) == null) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.noContent().build();
    }
}
```

### `curl`로 요청·응답 테스트하기

주문 생성 요청:

```bash
curl -i -X POST http://localhost:8080/api/v1/orders \
  -H "Content-Type: application/json" \
  -d '{"customerName":"홍길동","productCode":"KB-100","quantity":2}'
```

응답 예시:

```text
HTTP/1.1 201 Created
Location: http://localhost:8080/api/v1/orders/1
Content-Type: application/json

{
  "id": 1,
  "customerName": "홍길동",
  "productCode": "KB-100",
  "quantity": 2,
  "status": "CREATED",
  "createdAt": "2026-01-15T06:30:12.418Z"
}
```

목록 조회 요청:

```bash
curl -s "http://localhost:8080/api/v1/orders?status=CREATED&page=0&size=10"
```

```json
[
  {
    "id": 1,
    "customerName": "홍길동",
    "productCode": "KB-100",
    "quantity": 2,
    "status": "CREATED",
    "createdAt": "2026-01-15T06:30:12.418Z"
  }
]
```

## 3.4 `ResponseEntity`를 사용하는 이유

단순히 `OrderResponse`를 반환할 수도 있지만, 실무에서는 `ResponseEntity<T>`를 사용하면 다음을 세밀하게 제어할 수 있습니다.

- HTTP 상태 코드를 상황에 맞게 명시적으로 반환 (`200`, `201`, `204`, `404` 등)
- `Location`, `Cache-Control`, 커스텀 헤더 추가
- 본문 없는 응답(`ResponseEntity.noContent().build()`) 표현

## 3.5 OpenAPI(Swagger UI)로 API 문서 자동화하기

프론트엔드·모바일 팀과 협업할 때 코드와 문서가 따로 놀면 커뮤니케이션 비용이 급증합니다. **springdoc-openapi**를 추가하면 컨트롤러와 `record` DTO를 분석해 OpenAPI 3 스펙과 대화형 Swagger UI를 자동으로 생성합니다.

### 의존성 추가 (`build.gradle.kts`)

```kotlin
implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:2.6.0")
```

### OpenAPI 기본 정보 설정

```java
package com.example.order.global.config;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI orderOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("Order Service API")
                        .description("Spring Boot 3.3+ 기반 주문 API 명세서")
                        .version("v1.0.0"));
    }
}
```

컨트롤러에 `@Tag`와 `@Operation`을 붙이면 문서의 가독성이 크게 높아집니다.

```java
@Tag(name = "Orders", description = "주문 생성, 조회, 삭제 API")
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    @Operation(summary = "주문 생성", description = "신규 주문을 생성하고 Location 헤더를 반환합니다.")
    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(@RequestBody CreateOrderRequest request) {
        // ...
    }
}
```

애플리케이션 실행 후 아래 주소로 접속하면 자동 생성된 문서를 바로 확인할 수 있습니다.

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON 스펙: `http://localhost:8080/v3/api-docs`

> [!TIP]
> 운영 환경(`prod` 프로파일)에서는 보안상 Swagger UI 노출을 끄는 것이 일반적입니다. `springdoc.swagger-ui.enabled: false` 및 `springdoc.api-docs.enabled: false` 설정을 프로파일별로 관리하세요(5장에서 자세히 다룹니다).

## 3.6 베스트 프랙티스와 흔한 실수

### 베스트 프랙티스
- URI에 API 버전(`/api/v1/...`)을 포함하여 향후 스펙 변경 시 하위 호환성을 확보합니다.
- 엔티티(DB 모델)를 컨트롤러에서 직접 반환하지 않고 항상 전용 `record` DTO로 변환해 노출합니다.
- `POST`로 리소스를 생성할 때는 `201 Created`와 함께 `Location` 헤더를 반환합니다.

### 흔한 실수
- **`GET` 요청에 `@RequestBody` 사용**: 일부 클라이언트·프록시·브라우저에서 본문이 무시되거나 오류를 일으킵니다. 검색·필터 조건은 `@RequestParam`으로 전달하세요.
- **모든 응답을 `200 OK`로 반환**: 오류 상황에도 `200`을 주고 JSON 내부에 `"success": false`만 넣으면 HTTP 캐시, 게이트웨이, 모니터링 도구가 장애를 정확히 감지할 수 없습니다.
- **`@PathVariable` 이름 불일치**: URL 템플릿 `{orderId}`와 파라미터 이름이 다르면 `@PathVariable("orderId")`처럼 명시해야 합니다.

---

## 요약

- `@RestController`는 `DispatcherServlet`과 Jackson을 통해 HTTP 요청/응답을 JSON으로 자동 변환합니다.
- Java `record`는 간결하고 불변인 REST API 요청·응답 DTO에 가장 적합합니다.
- `@PathVariable`, `@RequestParam`, `@RequestBody`로 입력 데이터를 명확히 구분하고, `ResponseEntity`로 상태 코드와 헤더를 정확하게 제어합니다.
- `springdoc-openapi`를 적용하면 최신 코드와 동기화된 OpenAPI 3 명세서와 Swagger UI를 손쉽게 제공할 수 있습니다.

## 연습문제

1. `OrderController`에 주문 수량을 수정하는 `PATCH /api/v1/orders/{orderId}` 엔드포인트와 `UpdateOrderQuantityRequest(int quantity)` `record`를 추가해 보세요.
2. `listOrders`에서 `page`와 `size`에 음수가 들어오지 않도록 기본 동작을 점검하고, 4장에서 검증 애노테이션을 적용할 지점을 표시해 보세요.
3. `@PathVariable`과 `@RequestParam`을 각각 언제 사용해야 하는지 URL 예시 2개씩 들어 비교해 보세요.
4. `springdoc-openapi`를 추가한 뒤 `/v3/api-docs` JSON에서 `CreateOrderRequest` 스키마가 어떻게 표현되는지 확인해 보세요.

---

[◀ 이전: 2장. IoC 컨테이너와 DI 원리](ch02-IoC컨테이너와DI원리.md) | [📖 목차](00-목차.md) | [다음: 4장. DTO, 입력 검증과 전역 예외 처리 ▶](ch04-DTO_검증_예외처리.md)
