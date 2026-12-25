# 11장. Java JUnit 5와 Mockito 실전

[◀ 이전: 10장. Python pytest 실전](ch10-Python_pytest실전.md) | [📖 목차](00-목차.md) | [다음: 12장. C++ GoogleTest와 GMock 실전 ▶](ch12-Cpp_GoogleTest와GMock실전.md)

---

Java 생태계에서 **JUnit 5(Jupiter)**는 현대적인 단위 테스트의 기준이며, **AssertJ**는 읽기 쉬운 유창한 단언(Fluent Assertion)을, **Mockito**는 깔끔한 테스트 더블(Stub/Mock/Spy)을 제공한다. 특히 Java 21 환경에서는 `record`, `sealed interface`, 패턴 매칭 덕분에 테스트 코드와 도메인 모델이 훨씬 간결해졌다. 이 장에서는 JUnit 5의 아키텍처와 `@Nested`, `@ParameterizedTest`, AssertJ, Mockito 실전 패턴, 그리고 흔한 안티패턴까지 단계별로 다룬다.

## 11.1 JUnit 5 구조와 Gradle 설정

JUnit 5는 다음 세 개의 하위 프로젝트로 구성된다.

```mermaid
flowchart TB
    P["JUnit Platform<br/>(테스트 탐색·실행 엔진, IDE/Gradle 연동)"]
    J["JUnit Jupiter<br/>(JUnit 5 새 프로그래밍·확장 모델)"]
    V["JUnit Vintage<br/>(JUnit 3/4 하위 호환 엔진)"]
    P --> J
    P --> V
```

Gradle Kotlin DSL(`build.gradle.kts`) 기본 설정은 다음과 같다.

```kotlin
dependencies {
    testImplementation(platform("org.junit:junit-bom:5.11.4"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testImplementation("org.assertj:assertj-core:3.27.3")
    testImplementation("org.mockito:mockito-junit-jupiter:5.15.2")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.test {
    useJUnitPlatform()
}
```

## 11.2 `@Nested`와 `@DisplayName`으로 살아있는 명세 작성

JUnit 5의 가장 강력한 가독성 도구는 `@Nested`와 `@DisplayName`이다. BDD(Given-When-Then) 스타일로 **메서드별·상황별 테스트 계층**을 구조화하면 실패 리포트 자체가 요구사항 문서 역할을 한다.

```java
package com.example.order;

import java.time.Instant;

public record OrderRequest(String customerId, long amount, boolean vip) {
    public OrderRequest {
        if (customerId == null || customerId.isBlank()) {
            throw new IllegalArgumentException("고객 ID는 필수입니다.");
        }
        if (amount <= 0) {
            throw new IllegalArgumentException("주문 금액은 0보다 커야 합니다.");
        }
    }
}

public record OrderReceipt(String orderId, long finalAmount, Instant createdAt) {}
```

```java
package com.example.order;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

@DisplayName("OrderRequest 생성 검증")
class OrderRequestTest {

    @Nested
    @DisplayName("유효한 입력인 경우")
    class WhenValid {

        @Test
        @DisplayName("필드 값이 그대로 저장된다")
        void createsOrderRequest() {
            var request = new OrderRequest("CUST-1", 30_000L, true);

            assertThat(request.customerId()).isEqualTo("CUST-1");
            assertThat(request.amount()).isEqualTo(30_000L);
            assertThat(request.vip()).isTrue();
        }
    }

    @Nested
    @DisplayName("유효하지 않은 입력인 경우")
    class WhenInvalid {

        @Test
        @DisplayName("금액이 0 이하이면 IllegalArgumentException이 발생한다")
        void rejectsNonPositiveAmount() {
            assertThatThrownBy(() -> new OrderRequest("CUST-1", 0L, false))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("0보다 커야");
        }
    }
}
```

### 생명주기(Lifecycle) 어노테이션 요약

| 어노테이션 | 실행 시점 | 기본 요구사항 |
| :--- | :--- | :--- |
| `@BeforeAll` | 테스트 클래스 전체 실행 전 1회 | 기본 `static` 메서드 |
| `@BeforeEach` | 각 테스트 메서드 실행 전 | 테스트 간 격리 초기화 |
| `@AfterEach` | 각 테스트 메서드 실행 후 | 리소스 정리 |
| `@AfterAll` | 테스트 클래스 전체 실행 후 1회 | 기본 `static` 메서드 |

## 11.3 `@ParameterizedTest` 실전 패턴

JUnit 5는 `@ValueSource`, `@CsvSource`, `@EnumSource`, `@MethodSource` 등 다양한 데이터 공급자를 기본 제공한다.

```java
package com.example.order;

import java.util.stream.Stream;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.Arguments;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.MethodSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

class DiscountPolicyTest {

    private final DiscountPolicy policy = new DiscountPolicy();

    @ParameterizedTest(name = "빈 고객 ID [{0}] 는 거부된다")
    @ValueSource(strings = {"", " ", "\t"})
    void rejectsBlankCustomerId(String blankId) {
        assertThatThrownBy(() -> new OrderRequest(blankId, 10_000L, false))
            .isInstanceOf(IllegalArgumentException.class);
    }

    @ParameterizedTest(name = "금액 {0}원, VIP={1} -> 최종 {2}원")
    @CsvSource({
        "10000, false, 10000",
        "10000, true,  9000",
        "50000, true,  45000"
    })
    void calculatesDiscountedAmount(long amount, boolean vip, long expected) {
        assertThat(policy.apply(amount, vip)).isEqualTo(expected);
    }

    @ParameterizedTest
    @MethodSource("provideBoundaryCases")
    void handlesBoundaryCases(OrderRequest request, long expectedFinal) {
        assertThat(policy.apply(request.amount(), request.vip())).isEqualTo(expectedFinal);
    }

    private static Stream<Arguments> provideBoundaryCases() {
        return Stream.of(
            Arguments.of(new OrderRequest("C1", 1L, false), 1L),
            Arguments.of(new OrderRequest("C2", 1L, true), 1L)
        );
    }
}
```

## 11.4 AssertJ로 읽기 쉽고 정확한 단언 작성

JUnit의 `assertEquals(expected, actual)`은 인자 순서를 헷갈리기 쉽고 컬렉션 검증이 장황하다. AssertJ는 `assertThat(actual)...`로 자연어처럼 읽히며, 훨씬 풍부한 실패 메시지를 제공한다.

```java
import java.util.List;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.tuple;

List<OrderReceipt> receipts = List.of(
    new OrderReceipt("ORD-1", 10_000L, Instant.EPOCH),
    new OrderReceipt("ORD-2", 20_000L, Instant.EPOCH)
);

assertThat(receipts)
    .hasSize(2)
    .extracting(OrderReceipt::orderId, OrderReceipt::finalAmount)
    .containsExactly(
        tuple("ORD-1", 10_000L),
        tuple("ORD-2", 20_000L)
    );
```

여러 속성을 한 번에 검증하고 실패한 항목을 모두 보고 싶다면 `assertAll`(JUnit 5) 또는 `SoftAssertions`(AssertJ)를 사용한다.

```java
import static org.junit.jupiter.api.Assertions.assertAll;

assertAll("주문 영수증 검증",
    () -> assertThat(receipt.orderId()).isEqualTo("ORD-1"),
    () -> assertThat(receipt.finalAmount()).isEqualTo(9_000L),
    () -> assertThat(receipt.createdAt()).isEqualTo(fixedNow)
);
```

## 11.5 Mockito 실전: `@ExtendWith(MockitoExtension.class)`

Mockito는 **엄격한 스터빙(Strict Stubbing)**을 기본 모드로 제공하는 `@ExtendWith(MockitoExtension.class)`와 함께 사용하는 것이 모범 사례다. 사용하지 않은 스터빙(`when(...)`)이 남아 있거나 인자가 틀리면 즉시 실패시켜 죽은 테스트 코드를 방지한다.

```java
package com.example.order;

import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;
import java.util.UUID;

public interface PaymentGateway {
    boolean charge(String customerId, long amount);
}

public interface OrderRepository {
    void save(OrderReceipt receipt);
}

public class OrderService {
    private final DiscountPolicy discountPolicy;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;
    private final Clock clock;

    public OrderService(
        DiscountPolicy discountPolicy,
        PaymentGateway paymentGateway,
        OrderRepository orderRepository,
        Clock clock
    ) {
        this.discountPolicy = discountPolicy;
        this.paymentGateway = paymentGateway;
        this.orderRepository = orderRepository;
        this.clock = clock;
    }

    public OrderReceipt placeOrder(OrderRequest request) {
        long finalAmount = discountPolicy.apply(request.amount(), request.vip());
        boolean paid = paymentGateway.charge(request.customerId(), finalAmount);
        if (!paid) {
            throw new IllegalStateException("결제 승인에 실패했습니다.");
        }
        var receipt = new OrderReceipt("ORD-" + UUID.randomUUID(), finalAmount, Instant.now(clock));
        orderRepository.save(receipt);
        return receipt;
    }
}
```

```java
package com.example.order;

import java.time.Clock;
import java.time.Instant;
import java.time.ZoneOffset;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.BDDMockito.given;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    private static final Instant FIXED_NOW = Instant.parse("2026-01-15T09:00:00Z");

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    private OrderService orderService;

    @BeforeEach
    void setUp() {
        // 순수 값 객체(DiscountPolicy)와 고정 시계(Clock.fixed)는 실제 객체를 사용한다.
        var discountPolicy = new DiscountPolicy();
        var fixedClock = Clock.fixed(FIXED_NOW, ZoneOffset.UTC);
        orderService = new OrderService(discountPolicy, paymentGateway, orderRepository, fixedClock);
    }

    @Test
    @DisplayName("VIP 주문 결제 성공 시 할인 금액으로 저장되고 영수증을 반환한다")
    void placesVipOrderSuccessfully() {
        // given
        var request = new OrderRequest("CUST-1", 10_000L, true);
        given(paymentGateway.charge("CUST-1", 9_000L)).willReturn(true);

        // when
        OrderReceipt receipt = orderService.placeOrder(request);

        // then
        assertThat(receipt.finalAmount()).isEqualTo(9_000L);
        assertThat(receipt.createdAt()).isEqualTo(FIXED_NOW);

        ArgumentCaptor<OrderReceipt> captor = ArgumentCaptor.forClass(OrderReceipt.class);
        verify(orderRepository).save(captor.capture());
        assertThat(captor.getValue().finalAmount()).isEqualTo(9_000L);
    }

    @Test
    @DisplayName("결제 실패 시 예외가 발생하고 주문은 저장되지 않는다")
    void doesNotSaveOrderWhenPaymentFails() {
        // given
        var request = new OrderRequest("CUST-1", 10_000L, false);
        given(paymentGateway.charge("CUST-1", 10_000L)).willReturn(false);

        // when & then
        assertThatThrownBy(() -> orderService.placeOrder(request))
            .isInstanceOf(IllegalStateException.class)
            .hasMessageContaining("결제 승인");

        verify(orderRepository, never()).save(any());
    }
}
```

### Mockito 핵심 검증 패턴 요약

| 목적 | 코드 |
| :--- | :--- |
| 반환값 스터빙(BDD 스타일) | `given(repo.findById(1L)).willReturn(Optional.of(item));` |
| 예외 발생 스터빙 | `given(gateway.charge(any(), anyLong())).willThrow(new RuntimeException("timeout"));` |
| 호출 횟수 검증 | `verify(repo, times(1)).save(any());` / `verify(repo, never()).delete(any());` |
| 인자 캡처 검증 | `ArgumentCaptor<OrderReceipt> captor = ArgumentCaptor.forClass(OrderReceipt.class);` |
| 불필요한 상호작용 금지 | `verifyNoMoreInteractions(paymentGateway);` |

## 11.6 `@TempDir`와 흔한 안티패턴

JUnit 5는 파일 시스템 테스트를 위한 `@TempDir` 확장을 기본 제공한다. 테스트가 끝나면 디렉터리와 내부 파일을 자동으로 삭제한다.

```java
@Test
void writesReportFile(@TempDir Path tempDir) throws IOException {
    Path report = tempDir.resolve("summary.txt");
    Files.writeString(report, "OK");
    assertThat(Files.readString(report)).isEqualTo("OK");
}
```

> [!WARNING]
> **Mockito 남용 주의**:
> - **순수 도메인 객체(`DiscountPolicy`, `OrderRequest`, `LocalDate`, `Clock`)까지 `@Mock`으로 만들지 마라.** `Clock.fixed(...)`나 실제 객체를 쓰는 편이 훨씬 단순하고 리팩터링에 강하다.
> - **구현 세부 사항을 과도하게 `verify()` 하지 마라.** 테스트가 내부 메서드 호출 순서에 묶여 리팩터링할 때마다 깨지는 취약한 테스트(Brittle Test)가 된다.
> - **`lenient()`로 Strict Stubbing을 무력화하지 마라.** 불필요한 스터빙이 있다는 신호이므로 테스트 설정을 분리하는 편이 낫다.

## 요약

- JUnit 5는 Platform·Jupiter·Vintage 구조로 구성되며, Gradle에서는 `useJUnitPlatform()`으로 실행한다.
- `@Nested`와 `@DisplayName`을 결합해 요구사항 명세처럼 읽히는 테스트 계층을 구성한다.
- `@ParameterizedTest`(`@ValueSource`, `@CsvSource`, `@MethodSource`)로 중복 없는 경계값 테스트를 작성한다.
- AssertJ의 유창한 단언(`assertThat`, `extracting`, `tuple`, `assertThatThrownBy`)으로 실패 메시지의 품질을 높인다.
- Mockito는 `@ExtendWith(MockitoExtension.class)`의 Strict Stubbing을 기본으로 사용하고, 외부 경계(PG, Repository)만 목으로 교체하며 도메인 객체와 `Clock`은 실제/고정 객체를 사용한다.

## 연습문제

1. **DiscountPolicy 구현 및 `@Nested` 테스트**: 11장의 `DiscountPolicy`를 구현하되(VIP 10% 할인, 100,000원 이상 구매 시 추가 5% 할인, 단 최종 금액은 최소 1원), `@Nested`와 `@CsvSource`를 활용해 모든 조합을 검증하라.
2. **예외 스터빙 검증**: `PaymentGateway.charge()`가 네트워크 예외(`RuntimeException("PG timeout")`)를 던질 때 `OrderService.placeOrder()`가 예외를 전파하고 `orderRepository.save()`를 호출하지 않음을 `BDDMockito`로 검증하라.
3. **AssertJ 컬렉션 검증**: 여러 건의 `OrderReceipt` 목록을 반환하는 메서드를 작성하고, `extracting`과 `tuple`을 사용해 순서와 금액을 한 번에 단언하라.
4. **`@TempDir` 파일 리포트 테스트**: `List<OrderReceipt>`를 CSV 형식으로 임시 파일에 저장하는 메서드를 구현하고, `@TempDir`을 이용해 생성된 파일 내용과 행 개수를 검증하라.

---

[◀ 이전: 10장. Python pytest 실전](ch10-Python_pytest실전.md) | [📖 목차](00-목차.md) | [다음: 12장. C++ GoogleTest와 GMock 실전 ▶](ch12-Cpp_GoogleTest와GMock실전.md)
