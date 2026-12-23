# 15장. 테스트 전략 (JUnit 5)

[◀ 이전: 14장. 외부 API 연동과 RestClient](ch14-외부API연동과RestClient.md) | [📖 목차](00-목차.md) | [다음: 16장. Actuator와 관측 가능성 ▶](ch16-Actuator와관측가능성.md)

---

## 학습 목표

- 테스트 피라미드 관점에서 단위 테스트, 슬라이스 테스트, 통합 테스트의 역할을 구분한다.
- JUnit 5, AssertJ, Mockito로 빠르고 가독성 높은 서비스 계층 단위 테스트를 작성한다.
- `@WebMvcTest`와 `@DataJpaTest`로 웹 계층과 영속성 계층을 독립적으로 검증한다.
- `@SpringBootTest`와 **Testcontainers PostgreSQL**로 운영 환경과 동일한 DB 통합 테스트를 구성한다.

---

## 15.1 테스트 피라미드와 Spring Boot 테스트 도구

좋은 테스트 전략은 빠른 피드백과 높은 신뢰도 사이의 균형을 맞춥니다.

```mermaid
flowchart TB
    E2E["통합 테스트: @SpringBootTest + Testcontainers (소수, 높은 신뢰도)"]
    SLICE["슬라이스 테스트: @WebMvcTest / @DataJpaTest (중간 속도)"]
    UNIT["단위 테스트: JUnit 5 + AssertJ + Mockito (다수, 매우 빠름)"]
    E2E --- SLICE --- UNIT
```

### 의존성 설정

Spring Boot 3.4에서는 `@MockBean` 대신 Spring Framework 6.2의 **`@MockitoBean`** 사용이 권장됩니다.

```gradle
dependencies {
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.springframework.security:spring-security-test'

    // Testcontainers (PostgreSQL)
    testImplementation 'org.springframework.boot:spring-boot-testcontainers'
    testImplementation 'org.testcontainers:junit-jupiter'
    testImplementation 'org.testcontainers:postgresql'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

---

## 15.2 JUnit 5 + AssertJ + Mockito 단위 테스트

Spring 컨텍스트를 띄우지 않는 순수 단위 테스트는 수 밀리초 내에 실행됩니다.

```java
package com.example.shop.order;

import com.example.shop.product.Product;
import com.example.shop.product.ProductRepository;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.BDDMockito.given;
import static org.mockito.Mockito.verify;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private ProductRepository productRepository;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderService orderService;

    @Test
    @DisplayName("재고가 충분하면 주문이 생성되고 상품 재고가 차감된다")
    void createOrder_success() {
        // given
        Product product = new Product("스프링 부트 입문", 30_000L, 10);
        given(productRepository.findById(1L)).willReturn(Optional.of(product));
        given(orderRepository.save(any(Order.class))).willAnswer(inv -> inv.getArgument(0));

        // when
        Order result = orderService.createOrder(1L, 3);

        // then
        assertThat(result.getTotalPrice()).isEqualTo(90_000L);
        assertThat(result.getQuantity()).isEqualTo(3);
        assertThat(product.getStock()).isEqualTo(7);
        verify(orderRepository).save(any(Order.class));
    }

    @ParameterizedTest
    @ValueSource(ints = {0, -1, -5})
    @DisplayName("주문 수량이 1 미만이면 예외가 발생한다")
    void createOrder_invalidQuantity(int invalidQty) {
        assertThatThrownBy(() -> orderService.createOrder(1L, invalidQty))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("수량");
    }

    @Test
    @DisplayName("재고보다 많은 수량을 주문하면 예외가 발생한다")
    void createOrder_outOfStock() {
        // given
        Product product = new Product("한정판 굿즈", 50_000L, 2);
        given(productRepository.findById(1L)).willReturn(Optional.of(product));

        // when & then
        assertThatThrownBy(() -> orderService.createOrder(1L, 5))
                .isInstanceOf(IllegalStateException.class)
                .hasMessageContaining("재고");
    }
}
```

### 단위 테스트 작성 원칙

- **Given-When-Then** 구조로 테스트 의도를 명확히 드러냅니다.
- 테스트 메서드 이름과 `@DisplayName`은 실패 로그만 보고도 원인을 알 수 있게 작성합니다.
- 경계값·예외 케이스는 `@ParameterizedTest`로 중복 없이 검증합니다.

---

## 15.3 `@WebMvcTest` 웹 계층 슬라이스 테스트

`@WebMvcTest`는 지정한 컨트롤러와 Spring MVC 설정(필터, Validation, `@RestControllerAdvice`, Jackson 직렬화)만 로드합니다.

```java
package com.example.shop.order;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import static org.mockito.BDDMockito.given;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.csrf;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockitoBean
    private OrderService orderService;

    @Test
    @WithMockUser(roles = "USER")
    @DisplayName("유효한 주문 요청이면 201 Created와 주문 정보를 반환한다")
    void createOrder_returns201() throws Exception {
        // given
        var request = new OrderController.CreateOrderRequest(1L, 2);
        var saved = new OrderController.OrderResponse(100L, 1L, 2, 60_000L);
        given(orderService.placeOrder(1L, 2)).willReturn(saved);

        // when & then
        mockMvc.perform(post("/api/orders")
                        .with(csrf())
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.orderId").value(100L))
                .andExpect(jsonPath("$.totalPrice").value(60_000L));
    }

    @Test
    @WithMockUser(roles = "USER")
    @DisplayName("수량이 0 이하이면 Bean Validation 실패로 400 Bad Request를 반환한다")
    void createOrder_validationError_returns400() throws Exception {
        var invalidRequest = new OrderController.CreateOrderRequest(1L, 0);

        mockMvc.perform(post("/api/orders")
                        .with(csrf())
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(invalidRequest)))
                .andExpect(status().isBadRequest());
    }
}
```

---

## 15.4 `@DataJpaTest` 영속성 계층 슬라이스 테스트

`@DataJpaTest`는 JPA 엔티티, 리포지토리, Hibernate 설정만 로드하며 각 테스트가 끝나면 자동으로 트랜잭션을 롤백합니다.

H2 인메모리 DB는 PostgreSQL 전용 문법(`JSONB`, `ILIKE`, 특정 인덱스/제약조건)과 다르게 동작할 수 있으므로, `@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)`와 Testcontainers를 함께 사용하는 것이 가장 정확합니다.

```java
package com.example.shop.product;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
@Testcontainers
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class ProductRepositoryTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired
    private ProductRepository productRepository;

    @Test
    @DisplayName("재고가 지정 수량 이상인 상품만 조회한다")
    void findByStockGreaterThanEqual() {
        // given
        productRepository.saveAll(List.of(
                new Product("키보드", 120_000L, 5),
                new Product("마우스", 45_000L, 0),
                new Product("모니터", 350_000L, 2)
        ));

        // when
        List<Product> inStock = productRepository.findByStockGreaterThanEqual(1);

        // then
        assertThat(inStock)
                .extracting(Product::getName)
                .containsExactlyInAnyOrder("키보드", "모니터");
    }
}
```

> [!TIP]
> Spring Boot 3.1+의 **`@ServiceConnection`** 을 붙이면 `@DynamicPropertySource`로 `spring.datasource.url/username/password`를 수동 주입하지 않아도 Testcontainers 컨테이너 연결 정보가 자동 설정됩니다.

---

## 15.5 `@SpringBootTest` + Testcontainers 통합 테스트

전체 애플리케이션 컨텍스트와 실제 PostgreSQL 컨테이너를 띄워 API 진입점부터 DB 저장까지 End-to-End로 검증합니다.

### 재사용 가능한 컨테이너 설정 클래스

테스트 클래스마다 PostgreSQL 컨테이너를 새로 띄우면 실행 시간이 길어집니다. `@TestConfiguration`으로 공통 컨테이너를 공유하면 훨씬 빠릅니다.

```java
package com.example.shop;

import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.context.annotation.Bean;
import org.testcontainers.containers.PostgreSQLContainer;

@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfiguration {

    @Bean
    @ServiceConnection
    PostgreSQLContainer<?> postgresContainer() {
        return new PostgreSQLContainer<>("postgres:16-alpine");
    }
}
```

### 통합 테스트 예시

```java
package com.example.shop;

import com.example.shop.order.OrderController;
import com.example.shop.product.Product;
import com.example.shop.product.ProductRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.web.client.TestRestTemplate;
import org.springframework.context.annotation.Import;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.test.context.ActiveProfiles;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Import(TestcontainersConfiguration.class)
@ActiveProfiles("test")
class OrderIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Autowired
    private ProductRepository productRepository;

    private Long savedProductId;

    @BeforeEach
    void setUp() {
        productRepository.deleteAll();
        Product saved = productRepository.save(new Product("통합테스트 도서", 25_000L, 10));
        savedProductId = saved.getId();
    }

    @Test
    @DisplayName("주문 API 호출 시 실제 PostgreSQL에 저장되고 재고가 차감된다")
    void placeOrder_persistsToPostgres() {
        var request = new OrderController.CreateOrderRequest(savedProductId, 4);

        ResponseEntity<OrderController.OrderResponse> response = restTemplate.postForEntity(
                "/api/orders",
                request,
                OrderController.OrderResponse.class
        );

        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody()).isNotNull();
        assertThat(response.getBody().totalPrice()).isEqualTo(100_000L);

        Product reloaded = productRepository.findById(savedProductId).orElseThrow();
        assertThat(reloaded.getStock()).isEqualTo(6);
    }
}
```

### 테스트 실행 및 결과 예시

```bash
./gradlew test
```

```text
> Task :test
OrderServiceTest > 재고가 충분하면 주문이 생성되고 상품 재고가 차감된다 PASSED
OrderServiceTest > 주문 수량이 1 미만이면 예외가 발생한다 PASSED
OrderControllerTest > 유효한 주문 요청이면 201 Created와 주문 정보를 반환한다 PASSED
ProductRepositoryTest > 재고가 지정 수량 이상인 상품만 조회한다 PASSED
OrderIntegrationTest > 주문 API 호출 시 실제 PostgreSQL에 저장되고 재고가 차감된다 PASSED

BUILD SUCCESSFUL in 14s
```

---

## 15.6 테스트 시 흔한 함정

1. **H2만 믿고 PostgreSQL 배포하기**: 방언(Dialect) 차이로 운영에서만 터지는 쿼리 오류를 막으려면 최소한 리포지토리/통합 테스트는 Testcontainers로 실제 DB 엔진을 사용하세요.
2. **테스트 간 상태 오염**: `@SpringBootTest(RANDOM_PORT)`는 실제 HTTP 요청이 별도 스레드에서 처리되므로 테스트 메서드의 `@Transactional` 롤백이 적용되지 않습니다. `@BeforeEach`에서 명시적으로 데이터를 정리하세요.
3. **느린 컨텍스트 재생성**: 테스트 클래스마다 `@MockitoBean` 조합이나 프로파일이 다르면 Spring 컨텍스트 캐시가 깨져 매번 재기동됩니다. 통합 테스트 구성을 표준화하세요.
4. **과도한 Mocking**: 모든 메서드를 모킹하면 구현 리팩터링만으로 깨지는 취약한 테스트가 됩니다. 내부 헬퍼보다는 경계(Repository, 외부 API 클라이언트)를 모킹하세요.

---

## 요약

- 테스트 피라미드에 따라 단위 테스트(빠른 피드백)를 가장 많이, 슬라이스 테스트를 중간에, Testcontainers 통합 테스트(높은 신뢰도)를 핵심 흐름에 배치합니다.
- JUnit 5 + AssertJ + Mockito로 Spring 컨텍스트 없이 서비스 로직을 빠르게 검증할 수 있습니다.
- `@WebMvcTest`와 `@DataJpaTest`로 웹 계층과 영속성 계층을 분리 검증하고, Spring Boot 3.4에서는 `@MockitoBean`과 `@ServiceConnection`을 적극 활용합니다.
- `@SpringBootTest` + Testcontainers PostgreSQL은 운영과 동일한 DB 환경에서 전체 흐름을 검증해 배포 신뢰도를 높입니다.

## 연습문제

1. `OrderServiceTest`에 `ArgumentCaptor<Order>`를 사용해 `orderRepository.save(...)`에 전달된 `Order` 객체의 필드 값을 세밀하게 검증해 보세요.
2. `TestcontainersConfiguration`에 `GenericContainer<?>`로 Redis(`redis:7-alpine`) 컨테이너를 추가하고 13장의 `ProductCacheService` 캐시 적중/무효화를 검증하는 통합 테스트를 작성하세요.
3. `@WebMvcTest`에서 `SecurityFilterChain`이 적용된 상태로 인증 없는 요청이 `401 Unauthorized`, 권한 부족 요청이 `403 Forbidden`을 반환하는지 테스트하세요.
4. `@SpringBootTest`에서 동시성 테스트(`ExecutorService` + `CountDownLatch`)를 작성해 재고가 1개 남은 상품에 10개 스레드가 동시에 주문할 때의 동작을 검증해 보세요.

---

[◀ 이전: 14장. 외부 API 연동과 RestClient](ch14-외부API연동과RestClient.md) | [📖 목차](00-목차.md) | [다음: 16장. Actuator와 관측 가능성 ▶](ch16-Actuator와관측가능성.md)
