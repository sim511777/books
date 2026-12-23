# 2장. IoC 컨테이너와 DI 원리

[◀ 이전: 1장. Spring Boot 소개와 개발 환경 설정](ch01-SpringBoot소개와환경설정.md) | [📖 목차](00-목차.md) | [다음: 3장. REST 컨트롤러와 요청 처리 ▶](ch03-REST컨트롤러와요청처리.md)

---

Spring 프레임워크의 가장 근본적인 핵심은 **제어의 역전(IoC, Inversion of Control)**과 **의존성 주입(DI, Dependency Injection)**입니다. 이 장에서는 Spring의 `ApplicationContext`가 객체를 생성하고 연결하는 내부 구조를 이해하고, 실무에서 권장하는 **생성자 주입**, 빈의 **생명주기와 스코프**, 그리고 **AOP(관점 지향 프로그래밍)**의 개요를 살펴봅니다.

## 2.1 IoC와 DI의 핵심 개념

전통적인 객체지향 코드에서는 객체가 필요한 협력 객체를 `new` 연산자로 직접 생성합니다. 이 경우 구현체가 바뀔 때마다 호출부 코드도 함께 수정해야 하고, 단위 테스트에서 가짜 객체(Mock/Stub)로 교체하기도 어렵습니다.

- **IoC (Inversion of Control)**: 객체의 생성, 조립, 생명주기 관리 권한을 개발자가 아닌 **Spring 컨테이너(`ApplicationContext`)**에 위임하는 설계 원칙입니다.
- **DI (Dependency Injection)**: 컨테이너가 관리하는 객체(Bean) 사이의 의존 관계를 외부에서 주입해 주는 구체적인 구현 방식입니다.

![Spring IoC/DI 컨테이너 구조](images/ch02-spring-di.svg)

위 그림처럼 애플리케이션이 시작되면 `ApplicationContext`는 다음 단계를 수행합니다.

1. `@Component`, `@Service`, `@Repository`, `@RestController`, `@Configuration` / `@Bean` 선언을 읽어 **BeanDefinition**을 등록합니다.
2. 빈들 사이의 의존성 그래프를 분석하여 생성 순서를 결정하고 순환 참조 여부를 검증합니다.
3. 빈을 생성하면서 필요한 의존성을 **생성자 주입**으로 전달합니다.
4. 초기화 과정에서 `BeanPostProcessor`를 통해 AOP 프록시(`@Transactional`, `@Async`, `@Cacheable` 등)를 감싸 싱글톤 빈 레지스트리에 보관합니다.

## 2.2 생성자 주입(Constructor Injection)이 표준인 이유

의존성 주입 방법에는 생성자 주입, 수정자(Setter) 주입, 필드 주입(`@Autowired`)이 있습니다. Spring 공식 문서와 실무에서는 **생성자 주입**을 일관되게 권장합니다.

```java
package com.example.order.order.service;

import com.example.order.order.repository.OrderRepository;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    // 생성자가 하나만 있으면 @Autowired를 생략할 수 있습니다.
    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public long countOrders() {
        return orderRepository.count();
    }
}
```

생성자 주입의 실무적 장점은 명확합니다.

1. **불변성(Immutability) 보장**: 필드를 `private final`로 선언할 수 있어 실행 도중 의존성이 의도치 않게 변경되지 않습니다.
2. **필수 의존성 누락 방지**: 객체 생성 시점에 의존성이 반드시 전달되어야 하므로 `NullPointerException`을 원천 차단합니다.
3. **순환 참조의 조기 발견**: `A → B → A`처럼 서로 참조하는 잘못된 설계가 있으면 애플리케이션 기동 시점에 즉시 실패합니다.
4. **순수 Java 단위 테스트 용이**: Spring 컨테이너 없이도 `new OrderService(fakeRepository)` 형태로 손쉽게 테스트할 수 있습니다.

> [!TIP]
> 필드 주입(`@Autowired private OrderRepository orderRepository;`)은 리플렉션에 의존하므로 테스트 시 mocking이 번거롭고 `final` 키워드를 사용할 수 없습니다. 테스트 코드 일부를 제외하면 프로덕션 코드에서는 피하는 것이 좋습니다.

### 인터페이스와 다형성을 활용한 DI

결제 수단처럼 구현체가 여러 개일 때는 인터페이스에 의존하도록 설계하고, `@Primary` 또는 `@Qualifier`로 주입 대상을 명확히 지정합니다.

```java
public interface PaymentGateway {
    void pay(long amount);
}

@Component
@Primary
public class CardPaymentGateway implements PaymentGateway {
    @Override
    public void pay(long amount) {
        // 카드 결제 처리
    }
}

@Component("bankTransfer")
public class BankTransferPaymentGateway implements PaymentGateway {
    @Override
    public void pay(long amount) {
        // 계좌이체 처리
    }
}
```

특정 구현체가 필요하면 생성자 파라미터에 `@Qualifier("bankTransfer")`를 붙여 명시적으로 선택합니다.

## 2.3 빈 등록 방식: 컴포넌트 스캔 vs 수동 `@Bean` 등록

- **자동 등록 (`@Component`, `@Service`, `@Repository`, `@RestController`)**: 우리가 직접 작성한 애플리케이션 클래스에 주로 사용합니다.
- **수동 등록 (`@Configuration` + `@Bean`)**: 외부 라이브러리 객체(`ObjectMapper`, `RestClient`, `Clock`, `PasswordEncoder` 등)를 빈으로 등록하거나 조건부 생성이 필요할 때 사용합니다.

```java
package com.example.order.global.config;

import java.time.Clock;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class TimeConfig {

    @Bean
    public Clock systemClock() {
        return Clock.systemUTC();
    }
}
```

`Clock`을 빈으로 주입받으면 현재 시각에 의존하는 비즈니스 로직도 테스트에서 `Clock.fixed(...)`로 결정론적으로 검증할 수 있습니다.

## 2.4 빈 스코프와 생명주기

Spring 빈의 기본 스코프는 **싱글톤(Singleton)**입니다. 즉, 하나의 `ApplicationContext` 안에 타입별(또는 이름별) 인스턴스가 **단 하나만** 생성되어 모든 요청이 공유합니다.

| 스코프 | 설명 | 대표 사용처 |
| --- | --- | --- |
| `singleton` (기본값) | 컨테이너당 1개 인스턴스 공유 | Controller, Service, Repository |
| `prototype` | 요청할 때마다 새 인스턴스 생성 | 상태를 잠시 보유하는 작업 객체 |
| `request` | HTTP 요청 하나당 1개 생성·소멸 | 요청 추적 컨텍스트 |
| `session` | HTTP 세션당 1개 유지 | 장바구니 등 세션 상태 (주의 필요) |

> [!WARNING]
> **싱글톤 빈은 반드시 무상태(Stateless)로 설계해야 합니다.** 여러 스레드가 동시에 하나의 서비스 빈을 호출하므로, 요청별 데이터(예: 현재 주문 금액, 사용자 ID)를 인스턴스 필드에 저장하면 심각한 동시성 버그가 발생합니다.

### 빈 생명주기 콜백

초기화 작업이나 자원 정리가 필요한 경우 Jakarta 표준 애노테이션인 `@PostConstruct`와 `@PreDestroy`를 사용합니다.

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Component
public class CacheWarmupRunner {

    private static final Logger log = LoggerFactory.getLogger(CacheWarmupRunner.class);

    @PostConstruct
    public void init() {
        log.info("초기 캐시 데이터 워밍업을 수행합니다.");
    }

    @PreDestroy
    public void cleanup() {
        log.info("애플리케이션 종료 전 리소스를 정리합니다.");
    }
}
```

## 2.5 AOP(관점 지향 프로그래밍) 개요

애플리케이션에는 비즈니스 로직 외에 로깅, 실행 시간 측정, 트랜잭션 관리, 권한 검사처럼 여러 계층에 걸쳐 반복되는 **횡단 관심사(Cross-Cutting Concerns)**가 존재합니다. Spring AOP는 프록시 패턴을 이용해 핵심 로직을 수정하지 않고도 이러한 부가 기능을 깔끔하게 분리합니다.

먼저 `build.gradle.kts`에 AOP 스타터를 추가합니다.

```kotlin
implementation("org.springframework.boot:spring-boot-starter-aop")
```

다음은 서비스 메서드의 실행 시간을 측정하는 간단한 Aspect 예제입니다.

```java
package com.example.order.global.aop;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class ExecutionTimeAspect {

    private static final Logger log = LoggerFactory.getLogger(ExecutionTimeAspect.class);

    @Around("execution(* com.example.order..service.*.*(..))")
    public Object measureTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return joinPoint.proceed();
        } finally {
            long elapsed = System.currentTimeMillis() - start;
            log.info("[AOP] {} 실행 시간: {} ms", joinPoint.getSignature().toShortString(), elapsed);
        }
    }
}
```

```text
INFO ... c.e.o.g.aop.ExecutionTimeAspect : [AOP] OrderService.countOrders() 실행 시간: 4 ms
```

> [!CAUTION]
> **프록시 기반 AOP의 자기 호출(Self-Invocation) 주의**: 같은 클래스 내부에서 `this.otherMethod()`를 직접 호출하면 프록시를 거치지 않으므로 `@Transactional`, `@Async`, `@Cacheable` 및 커스텀 AOP가 동작하지 않습니다. 이 경우 메서드를 별도 빈으로 분리해야 합니다.

## 2.6 베스트 프랙티스와 흔한 실수

- 모든 비즈니스 빈은 생성자 주입 + `private final` 필드로 작성합니다.
- Lombok을 사용하는 경우 `@RequiredArgsConstructor`로 생성자 보일러플레이트를 줄일 수 있지만, 필드가 2~3개 이하라면 일반 생성자를 직접 작성하는 것도 명확합니다.
- 동일 타입의 빈이 2개 이상 존재해 발생하는 `NoUniqueBeanDefinitionException`은 `@Primary` 또는 `@Qualifier`로 해결합니다.
- `prototype` 빈을 `singleton` 빈에 직접 주입하면 최초 1회만 생성되어 사실상 싱글톤처럼 동작합니다. 매번 새 인스턴스가 필요하면 `ObjectProvider<T>`를 사용하세요.

---

## 요약

- `ApplicationContext`는 빈의 생성, 의존성 주입, 생명주기, 프록시 적용을 담당하는 Spring IoC 컨테이너입니다.
- 생성자 주입은 불변성, 필수 의존성 보장, 순환 참조 조기 탐지, 단위 테스트 용이성을 모두 만족하는 표준 주입 방식입니다.
- 싱글톤 빈은 멀티스레드 환경에서 공유되므로 반드시 무상태로 유지해야 합니다.
- Spring AOP는 프록시를 통해 횡단 관심사를 분리하며, 같은 클래스 내부의 자기 호출 시에는 프록시가 적용되지 않는다는 점을 유의해야 합니다.

## 연습문제

1. 필드 주입(`@Autowired`) 대신 생성자 주입을 사용해야 하는 이유 3가지를 실제 테스트 작성 관점에서 설명해 보세요.
2. `NotificationSender` 인터페이스와 `EmailSender`, `SmsSender` 구현체를 만들고, 기본값은 `EmailSender`로 두되 특정 서비스에서 `SmsSender`를 `@Qualifier`로 주입받아 보세요.
3. 싱글톤 빈에 `private int count = 0;` 같은 가변 필드를 두고 동시 요청을 보냈을 때 어떤 문제가 생기는지 추론해 보세요.
4. `OrderService.createOrder()` 내부에서 같은 클래스의 `@Transactional` 메서드 `saveItem()`을 직접 호출했을 때 트랜잭션이 기대대로 동작하지 않는 이유를 프록시 구조와 연결해 설명해 보세요.

---

[◀ 이전: 1장. Spring Boot 소개와 개발 환경 설정](ch01-SpringBoot소개와환경설정.md) | [📖 목차](00-목차.md) | [다음: 3장. REST 컨트롤러와 요청 처리 ▶](ch03-REST컨트롤러와요청처리.md)
