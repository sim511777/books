# 13장. Redis 캐싱과 비동기 처리

[◀ 이전: 12장. JWT 인증과 OAuth2](ch12-JWT인증과OAuth2.md) | [📖 목차](00-목차.md) | [다음: 14장. 외부 API 연동과 RestClient ▶](ch14-외부API연동과RestClient.md)

---

## 학습 목표

- `StringRedisTemplate`을 활용해 TTL, 원자적 카운터, JSON 직렬화 등 Redis 기본 연산을 구현한다.
- Spring Cache 추상화(`@Cacheable`, `@CachePut`, `@CacheEvict`)와 `RedisCacheManager`로 조회 성능을 최적화한다.
- `@Async`와 커스텀 `ThreadPoolTaskExecutor`, 그리고 Java 21 가상 스레드(Virtual Threads)를 비교·적용한다.
- `@Scheduled`로 주기적 배치 작업을 안전하게 실행하고 주의점을 파악한다.

---

## 13.1 의존성 및 Redis 설정

Spring Boot 3.4는 기본적으로 고성능 논블로킹 드라이버인 **Lettuce**를 사용합니다.

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    implementation 'org.springframework.boot:spring-boot-starter-cache'
}
```

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      timeout: 2s
      lettuce:
        pool:
          max-active: 16
          max-idle: 8
          min-idle: 2
  threads:
    virtual:
      enabled: true   # Java 21 가상 스레드 활성화
```

로컬 개발용 Redis는 Docker로 간편하게 띄울 수 있습니다.

```bash
docker run -d --name local-redis -p 6379:6379 redis:7-alpine
```

---

## 13.2 `StringRedisTemplate` 실무 패턴

객체를 직접 저장하는 `RedisTemplate<Object, Object>`는 기본 JDK 직렬화를 사용해 가독성이 떨어지고 클래스 변경 시 역직렬화가 깨집니다. 실무에서는 **`StringRedisTemplate`** 과 `ObjectMapper` 조합을 권장합니다.

```java
package com.example.shop.cache;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.util.Optional;

@Service
public class RedisValueService {

    private final StringRedisTemplate redisTemplate;
    private final ObjectMapper objectMapper;

    public RedisValueService(StringRedisTemplate redisTemplate, ObjectMapper objectMapper) {
        this.redisTemplate = redisTemplate;
        this.objectMapper = objectMapper;
    }

    public void setJson(String key, Object value, Duration ttl) {
        try {
            String json = objectMapper.writeValueAsString(value);
            redisTemplate.opsForValue().set(key, json, ttl);
        } catch (JsonProcessingException e) {
            throw new IllegalStateException("Redis JSON 직렬화 실패: " + key, e);
        }
    }

    public <T> Optional<T> getJson(String key, Class<T> type) {
        String raw = redisTemplate.opsForValue().get(key);
        if (raw == null) {
            return Optional.empty();
        }
        try {
            return Optional.of(objectMapper.readValue(raw, type));
        } catch (JsonProcessingException e) {
            throw new IllegalStateException("Redis JSON 역직렬화 실패: " + key, e);
        }
    }

    /**
     * 고정 윈도우 방식의 간단한 Rate Limit / 일일 카운터 예시
     */
    public long incrementWithTtl(String key, Duration ttl) {
        Long count = redisTemplate.opsForValue().increment(key);
        if (count != null && count == 1L) {
            redisTemplate.expire(key, ttl);
        }
        return count == null ? 0L : count;
    }
}
```

### Redis 키 설계 팁

- **네임스페이스 구분**: `서비스:도메인:식별자` 형식(예: `shop:product:1024`, `shop:ratelimit:user:42:20261224`)
- **TTL 필수**: 만료 시간이 없는 캐시 키는 메모리를 계속 점유해 장애로 이어집니다.
- **Hot Key 주의**: 초당 수만 건이 몰리는 키는 로컬 캐시(Caffeine)와 2계층(L1/L2) 구성을 고려합니다.

---

## 13.3 Spring Cache 추상화: `@Cacheable`과 `@CacheEvict`

캐시 조회-미스-저장-무효화(Look-aside) 패턴을 어노테이션으로 선언적으로 처리할 수 있습니다.

```mermaid
flowchart LR
    A[Controller] --> B["@Cacheable Service"]
    B -->|Cache Hit| C[Redis]
    C -->|즉시 반환| B
    B -->|Cache Miss| D[DB 조회]
    D -->|Redis 저장 + 반환| C
```

### `RedisCacheManager` 설정

JSON 직렬화와 캐시별 TTL을 명시적으로 구성합니다.

```java
package com.example.shop.cache;

import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.cache.RedisCacheManager;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializationContext;
import org.springframework.data.redis.serializer.StringRedisSerializer;

import java.time.Duration;
import java.util.Map;

@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration defaults = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeKeysWith(
                        RedisSerializationContext.SerializationPair.fromSerializer(new StringRedisSerializer()))
                .serializeValuesWith(
                        RedisSerializationContext.SerializationPair.fromSerializer(new GenericJackson2JsonRedisSerializer()));

        Map<String, RedisCacheConfiguration> perCache = Map.of(
                "productDetail", defaults.entryTtl(Duration.ofMinutes(30)),
                "categoryTree", defaults.entryTtl(Duration.ofHours(6))
        );

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(defaults)
                .withInitialCacheConfigurations(perCache)
                .build();
    }
}
```

### 서비스에 캐시 어노테이션 적용

```java
package com.example.shop.product;

import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ProductCacheService {

    private final ProductRepository productRepository;

    public ProductCacheService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }

    @Cacheable(cacheNames = "productDetail", key = "#productId", sync = true)
    @Transactional(readOnly = true)
    public ProductDto getProduct(Long productId) {
        return productRepository.findById(productId)
                .map(ProductDto::from)
                .orElseThrow(() -> new IllegalArgumentException("상품을 찾을 수 없습니다: " + productId));
    }

    @CacheEvict(cacheNames = "productDetail", key = "#productId")
    @Transactional
    public void updatePrice(Long productId, long newPrice) {
        Product product = productRepository.findById(productId)
                .orElseThrow(() -> new IllegalArgumentException("상품을 찾을 수 없습니다: " + productId));
        product.changePrice(newPrice);
    }

    @CacheEvict(cacheNames = "categoryTree", allEntries = true)
    public void clearCategoryCache() {
        // 카테고리 구조 변경 시 전체 엔트리 무효화
    }

    public record ProductDto(Long id, String name, long price) {
        static ProductDto from(Product p) {
            return new ProductDto(p.getId(), p.getName(), p.getPrice());
        }
    }
}
```

> [!TIP]
> `@Cacheable(..., sync = true)`를 지정하면 동일 키에 캐시 미스가 동시에 몰릴 때 한 스레드만 DB를 조회하고 나머지는 대기합니다(Cache Stampede 완화). 단, 분산 환경에서는 서버 인스턴스마다 1회씩 DB 조회가 일어날 수 있습니다.

> [!WARNING]
> **Self-Invocation(자기 호출) 함정**: `@Cacheable`은 Spring AOP 프록시로 동작합니다. 같은 클래스 내부에서 `this.getProduct(id)`를 호출하면 프록시를 거치지 않아 캐시가 적용되지 않습니다. 별도 빈으로 분리하거나 외부에서 호출하세요.

---

## 13.4 비동기 처리: `@Async`, 커스텀 스레드 풀, Virtual Threads

주문 완료 후 이메일 발송, 알림 전송, 통계 집계처럼 응답 속도에 필수가 아닌 부가 작업은 `@Async`로 비동기 처리해 API 응답 지연(Latency)을 줄일 수 있습니다.

### 커스텀 `ThreadPoolTaskExecutor` 설정

Spring의 기본 `@Async` 실행기(`SimpleAsyncTaskExecutor`)는 스레드를 재사용하지 않고 매번 새로 생성해 부하 시 장애를 유발합니다. 반드시 커스텀 풀을 정의하세요.

```java
package com.example.shop.config;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.aop.interceptor.AsyncUncaughtExceptionHandler;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.AsyncConfigurer;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.concurrent.Executor;
import java.util.concurrent.ThreadPoolExecutor;

@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    private static final Logger log = LoggerFactory.getLogger(AsyncConfig.class);

    @Bean(name = "notificationExecutor")
    public Executor notificationExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("async-notif-");
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);
        executor.initialize();
        return executor;
    }

    @Override
    public Executor getAsyncExecutor() {
        return notificationExecutor();
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
                log.error("비동기 작업 실패: method={}, params={}", method.getName(), params, ex);
    }
}
```

### Java 21 Virtual Threads와 `@Async`

I/O 대기(외부 API, DB, Redis, 메일 서버)가 많은 작업은 Java 21 가상 스레드가 훨씬 적은 메모리로 높은 동시성을 제공합니다.

```java
package com.example.shop.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.task.AsyncTaskExecutor;
import org.springframework.core.task.support.TaskExecutorAdapter;

import java.util.concurrent.Executors;

@Configuration
public class VirtualThreadExecutorConfig {

    @Bean(name = "virtualIoExecutor")
    public AsyncTaskExecutor virtualIoExecutor() {
        return new TaskExecutorAdapter(Executors.newVirtualThreadPerTaskExecutor());
    }
}
```

| 구분 | `ThreadPoolTaskExecutor` | Java 21 Virtual Threads |
|---|---|---|
| 적합한 작업 | CPU 바운드, 동시성 상한 제어가 필요한 작업 | I/O 바운드(외부 HTTP, 메일, 알림 등) |
| 메모리 비용 | 플랫폼 스레드당 ~1MB 스택 | 매우 작음(수 KB 수준) |
| 주의점 | 큐 포화·스레드 고갈 시 지연/거부 발생 | `synchronized` 내 장시간 I/O(pinning) 및 DB 커넥션 풀 고갈 주의 |

### 비동기 알림 서비스 사용 예시

```java
package com.example.shop.notification;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

import java.util.concurrent.CompletableFuture;

@Service
public class NotificationService {

    private static final Logger log = LoggerFactory.getLogger(NotificationService.class);

    @Async("notificationExecutor")
    public void sendOrderConfirmation(Long orderId, String email) {
        log.info("[{}] 주문 확인 메일 발송 시작: orderId={}, email={}",
                Thread.currentThread().getName(), orderId, email);
        // 외부 메일 API 호출 시뮬레이션
    }

    @Async("virtualIoExecutor")
    public CompletableFuture<Boolean> sendPushAsync(Long userId, String message) {
        log.info("[{}] 푸시 알림 발송: userId={}", Thread.currentThread(), userId);
        return CompletableFuture.completedFuture(true);
    }
}
```

---

## 13.5 `@Scheduled` 주기적 작업

`@EnableScheduling`을 활성화하면 Cron 표현식, 고정 지연(`fixedDelay`), 고정 간격(`fixedRate`)으로 작업을 예약할 수 있습니다.

```java
package com.example.shop.scheduler;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Configuration
@EnableScheduling
class SchedulingConfig {
}

@Component
public class OrderCleanupScheduler {

    private static final Logger log = LoggerFactory.getLogger(OrderCleanupScheduler.class);

    /**
     * 매일 새벽 3시(서울 시간) 미결제 만료 주문 정리
     */
    @Scheduled(cron = "0 0 3 * * *", zone = "Asia/Seoul")
    public void cancelExpiredOrders() {
        log.info("만료된 미결제 주문 정리 시작");
        // 만료 주문 상태 변경 로직
    }

    /**
     * 이전 실행 종료 후 60초 뒤에 다시 실행 (중복 실행 방지)
     */
    @Scheduled(fixedDelay = 60_000, initialDelay = 10_000)
    public void syncInventoryMetrics() {
        log.debug("재고 메트릭 동기화 실행");
    }
}
```

> [!WARNING]
> **다중 인스턴스 중복 실행 문제**: 서버를 3대 띄우면 `@Scheduled` 작업도 3대에서 동시에 실행됩니다. 실무에서는 **ShedLock(Redis/JDBC 분산 락)** 이나 Spring Batch, 별도 스케줄러 워커를 사용해 단 한 인스턴스만 실행되도록 보장해야 합니다.

---

## 요약

- `StringRedisTemplate` + `ObjectMapper` 조합으로 가독성 높고 안전한 JSON 캐시를 다룰 수 있으며, 모든 키에는 TTL을 설정합니다.
- `@Cacheable`/`@CacheEvict`와 `RedisCacheManager`로 선언적 Look-aside 캐싱을 구현하되, Self-Invocation과 Cache Stampede에 유의합니다.
- `@Async`에는 반드시 커스텀 `ThreadPoolTaskExecutor` 또는 Java 21 가상 스레드 실행기를 지정하고 예외 핸들러를 구성합니다.
- `@Scheduled`는 단일 스레드·다중 인스턴스 중복 실행을 고려해 `fixedDelay`와 분산 락(ShedLock 등)을 함께 적용합니다.

## 연습문제

1. `RedisValueService`를 이용해 특정 IP/사용자당 1분에 60회까지만 요청을 허용하는 간단한 Fixed Window Rate Limiter 인터셉터를 작성하세요.
2. `ProductCacheService`에 `@CachePut`을 적용해 상품 수정 시 캐시를 삭제하는 대신 즉시 갱신하도록 변경하고, 장단점을 비교해 보세요.
3. `@Async` 메서드가 `void`를 반환할 때와 `CompletableFuture<T>`를 반환할 때 예외 처리 방식이 어떻게 다른지 테스트 코드로 확인하세요.
4. `ThreadPoolTaskExecutor`의 `CallerRunsPolicy`, `AbortPolicy`, `DiscardOldestPolicy`가 큐가 가득 찼을 때 각각 어떻게 동작하는지 정리해 보세요.

---

[◀ 이전: 12장. JWT 인증과 OAuth2](ch12-JWT인증과OAuth2.md) | [📖 목차](00-목차.md) | [다음: 14장. 외부 API 연동과 RestClient ▶](ch14-외부API연동과RestClient.md)
