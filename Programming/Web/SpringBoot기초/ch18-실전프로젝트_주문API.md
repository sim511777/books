# 18장. 실전 프로젝트: 주문 API

[◀ 이전: 17장. Docker 배포와 운영](ch17-Docker배포와운영.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 배운 Spring Boot 핵심 기술을 하나로 엮어 **프로덕션 수준의 주문(Order) 백엔드 API**를 처음부터 끝까지 구현합니다. 이 프로젝트는 다음 요구사항을 모두 만족하도록 설계합니다.

- **인증/인가**: Spring Security 6 + stateless **JWT** (Access Token 발급 및 검증)
- **영속성 및 스키마 관리**: **PostgreSQL** + Spring Data **JPA** + **Flyway** 마이그레이션
- **동시성 제어**: `@Version` 기반 **낙관적 락(Optimistic Lock)**으로 동시 주문 시 재고 초과 판매(Overselling) 방지
- **캐싱**: **Redis** 캐시로 상품 단건 조회 성능 최적화 및 재고 변경 시 캐시 무효화
- **예외 처리**: RFC 7807 `ProblemDetail` 기반 표준 오류 응답
- **통합 테스트**: **Testcontainers**로 실제 PostgreSQL·Redis 컨테이너를 띄워 동시성 재고 차감까지 검증
- **배포**: `compose.yaml` (Docker Compose)로 앱, PostgreSQL, Redis를 한 번에 기동

---

## 18.1 아키텍처와 프로젝트 구조

```mermaid
flowchart LR
    Client["클라이언트"]
    Filter["JwtAuthenticationFilter<br/>(Spring Security)"]
    OrderCtrl["OrderController /<br/>ProductController"]
    OrderSvc["OrderService<br/>(@Transactional + Optimistic Lock)"]
    ProdSvc["ProductService<br/>(@Cacheable / @CacheEvict)"]
    PG[("PostgreSQL<br/>(Flyway + JPA)")]
    Redis[("Redis<br/>(상품 캐시)")]

    Client -->|"Authorization: Bearer JWT"| Filter
    Filter --> OrderCtrl
    OrderCtrl --> OrderSvc
    OrderCtrl --> ProdSvc
    ProdSvc <-->|"캐시 조회/저장"| Redis
    ProdSvc --> PG
    OrderSvc --> PG
    OrderSvc -.->|"재고 차감 시 캐시 무효화"| Redis
```

주문 생성 시 재고 동시성 제어 흐름은 다음과 같습니다.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as OrderService
    participant DB as PostgreSQL
    participant R as Redis

    C->>S: POST /api/v1/orders (productId, quantity)
    S->>DB: SELECT product (version = 1, stock = 10)
    S->>S: product.decreaseStock(qty)
    S->>DB: UPDATE products SET stock=8, version=2 WHERE id=? AND version=1
    alt 동시 수정 충돌 (0 rows updated)
        DB-->>S: ObjectOptimisticLockingFailureException
        S-->>C: 409 Conflict (ProblemDetail)
    else 정상 커밋
        S->>DB: INSERT INTO orders / order_items
        S->>R: EVICT cache "products::productId"
        S-->>C: 201 Created (OrderResponse)
    end
```

### 패키지 구조

```text
src/
├── main/
│   ├── java/com/example/orderapi/
│   │   ├── OrderApiApplication.java
│   │   ├── config/
│   │   │   ├── SecurityConfig.java
│   │   │   └── RedisCacheConfig.java
│   │   ├── security/
│   │   │   ├── JwtProvider.java
│   │   │   └── JwtAuthenticationFilter.java
│   │   ├── domain/
│   │   │   ├── Member.java
│   │   │   ├── Product.java
│   │   │   ├── Order.java
│   │   │   ├── OrderItem.java
│   │   │   └── OrderStatus.java
│   │   ├── repository/
│   │   │   ├── MemberRepository.java
│   │   │   ├── ProductRepository.java
│   │   │   └── OrderRepository.java
│   │   ├── dto/
│   │   │   ├── AuthDtos.java
│   │   │   ├── ProductResponse.java
│   │   │   └── OrderDtos.java
│   │   ├── service/
│   │   │   ├── AuthService.java
│   │   │   ├── ProductService.java
│   │   │   └── OrderService.java
│   │   ├── controller/
│   │   │   ├── AuthController.java
│   │   │   ├── ProductController.java
│   │   │   └── OrderController.java
│   │   └── exception/
│   │       ├── InsufficientStockException.java
│   │       ├── ResourceNotFoundException.java
│   │       └── GlobalExceptionHandler.java
│   └── resources/
│       ├── application.yml
│       └── db/migration/
│           └── V1__init.sql
└── test/
    └── java/com/example/orderapi/
        └── OrderIntegrationTest.java
```

---

## 18.2 Gradle 의존성 및 설정 파일

### `build.gradle.kts`

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.4.1"
    id("io.spring.dependency-management") version "1.1.7"
}

group = "com.example"
version = "1.0.0"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-data-redis")
    implementation("org.springframework.boot:spring-boot-starter-security")
    implementation("org.springframework.boot:spring-boot-starter-actuator")

    // Flyway + PostgreSQL
    implementation("org.flywaydb:flyway-core")
    implementation("org.flywaydb:flyway-database-postgresql")
    runtimeOnly("org.postgresql:postgresql")

    // JJWT (JSON Web Token)
    implementation("io.jsonwebtoken:jjwt-api:0.12.6")
    runtimeOnly("io.jsonwebtoken:jjwt-impl:0.12.6")
    runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.12.6")

    // Metrics
    runtimeOnly("io.micrometer:micrometer-registry-prometheus")

    // Test + Testcontainers
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.springframework.boot:spring-boot-testcontainers")
    testImplementation("org.springframework.security:spring-security-test")
    testImplementation("org.testcontainers:junit-jupiter")
    testImplementation("org.testcontainers:postgresql")
    testImplementation("com.redis:testcontainers-redis:2.2.2")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

### `application.yml`

```yaml
server:
  port: 8080
  shutdown: graceful

spring:
  application:
    name: order-api
  threads:
    virtual:
      enabled: true
  lifecycle:
    timeout-per-shutdown-phase: 30s
  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5432/orderdb}
    username: ${DB_USER:order}
    password: ${DB_PASSWORD:orderpass}
    hikari:
      maximum-pool-size: 20
      connection-timeout: 5000
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate # 스키마 변경은 Flyway가 전담
    properties:
      hibernate:
        jdbc:
          time_zone: UTC
  flyway:
    enabled: true
    baseline-on-migrate: true
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      timeout: 2s

jwt:
  secret: ${JWT_SECRET:change-this-secret-key-to-at-least-32-bytes-long-value}
  expiration-seconds: 3600

management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus
  endpoint:
    health:
      probes:
        enabled: true
```

---

## 18.3 Flyway 데이터베이스 마이그레이션

`src/main/resources/db/migration/V1__init.sql`에 초기 스키마와 시드 상품을 정의합니다. `products` 테이블의 `version` 컬럼은 JPA 낙관적 락(`@Version`)에 사용됩니다.

```sql
CREATE TABLE members (
    id          BIGSERIAL    PRIMARY KEY,
    email       VARCHAR(120) NOT NULL UNIQUE,
    password    VARCHAR(255) NOT NULL,
    name        VARCHAR(80)  NOT NULL,
    role        VARCHAR(20)  NOT NULL DEFAULT 'USER',
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE products (
    id          BIGSERIAL    PRIMARY KEY,
    name        VARCHAR(150) NOT NULL,
    price       BIGINT       NOT NULL CHECK (price >= 0),
    stock       INTEGER      NOT NULL CHECK (stock >= 0),
    version     BIGINT       NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE orders (
    id           BIGSERIAL    PRIMARY KEY,
    member_id    BIGINT       NOT NULL REFERENCES members (id),
    status       VARCHAR(20)  NOT NULL,
    total_amount BIGINT       NOT NULL CHECK (total_amount >= 0),
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE TABLE order_items (
    id          BIGSERIAL PRIMARY KEY,
    order_id    BIGINT    NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
    product_id  BIGINT    NOT NULL REFERENCES products (id),
    quantity    INTEGER   NOT NULL CHECK (quantity > 0),
    unit_price  BIGINT    NOT NULL CHECK (unit_price >= 0)
);

CREATE INDEX idx_orders_member_id ON orders (member_id);
CREATE INDEX idx_order_items_order_id ON order_items (order_id);

-- 초기 테스트용 상품 데이터
INSERT INTO products (name, price, stock, version) VALUES
    ('기계식 키보드', 129000, 50, 0),
    ('버티컬 마우스',  69000, 30, 0),
    ('모니터 조명',    49000, 10, 0);
```

---

## 18.4 JPA 도메인 모델과 `@Version` 낙관적 락

```java
package com.example.orderapi.domain;

import jakarta.persistence.*;
import java.time.Instant;

@Entity
@Table(name = "members")
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 120)
    private String email;

    @Column(nullable = false)
    private String password;

    @Column(nullable = false, length = 80)
    private String name;

    @Column(nullable = false, length = 20)
    private String role = "USER";

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt = Instant.now();

    protected Member() {}

    public Member(String email, String password, String name) {
        this.email = email;
        this.password = password;
        this.name = name;
    }

    public Long getId() { return id; }
    public String getEmail() { return email; }
    public String getPassword() { return password; }
    public String getName() { return name; }
    public String getRole() { return role; }
}
```

`Product` 엔티티에 `@Version` 필드를 선언해 두면 Hibernate가 `UPDATE` 시 `WHERE id = ? AND version = ?` 조건을 자동으로 추가하고, 영향받은 행이 0건이면 `ObjectOptimisticLockingFailureException`을 발생시킵니다.

```java
package com.example.orderapi.domain;

import com.example.orderapi.exception.InsufficientStockException;
import jakarta.persistence.*;
import java.time.Instant;

@Entity
@Table(name = "products")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 150)
    private String name;

    @Column(nullable = false)
    private long price;

    @Column(nullable = false)
    private int stock;

    @Version
    private Long version;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt = Instant.now();

    protected Product() {}

    public Product(String name, long price, int stock) {
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    public void decreaseStock(int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("주문 수량은 1 이상이어야 합니다.");
        }
        if (this.stock < quantity) {
            throw new InsufficientStockException(id, stock, quantity);
        }
        this.stock -= quantity;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public long getPrice() { return price; }
    public int getStock() { return stock; }
    public Long getVersion() { return version; }
}
```

```java
package com.example.orderapi.domain;

public enum OrderStatus {
    CREATED, CANCELLED
}
```

```java
package com.example.orderapi.domain;

import jakarta.persistence.*;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "member_id", nullable = false)
    private Member member;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private OrderStatus status = OrderStatus.CREATED;

    @Column(name = "total_amount", nullable = false)
    private long totalAmount;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt = Instant.now();

    protected Order() {}

    public Order(Member member) {
        this.member = member;
    }

    public void addItem(Product product, int quantity) {
        OrderItem item = new OrderItem(this, product, quantity, product.getPrice());
        this.items.add(item);
        this.totalAmount += product.getPrice() * quantity;
    }

    public Long getId() { return id; }
    public Member getMember() { return member; }
    public OrderStatus getStatus() { return status; }
    public long getTotalAmount() { return totalAmount; }
    public List<OrderItem> getItems() { return items; }
    public Instant getCreatedAt() { return createdAt; }
}
```

```java
package com.example.orderapi.domain;

import jakarta.persistence.*;

@Entity
@Table(name = "order_items")
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    @Column(nullable = false)
    private int quantity;

    @Column(name = "unit_price", nullable = false)
    private long unitPrice;

    protected OrderItem() {}

    OrderItem(Order order, Product product, int quantity, long unitPrice) {
        this.order = order;
        this.product = product;
        this.quantity = quantity;
        this.unitPrice = unitPrice;
    }

    public Long getId() { return id; }
    public Product getProduct() { return product; }
    public int getQuantity() { return quantity; }
    public long getUnitPrice() { return unitPrice; }
}
```

---

## 18.5 Spring Security 6 + JWT 인증

### `JwtProvider`

```java
package com.example.orderapi.security;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.JwtException;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.time.Instant;
import java.util.Date;

@Component
public class JwtProvider {

    private final SecretKey key;
    private final long expirationSeconds;

    public JwtProvider(
            @Value("${jwt.secret}") String secret,
            @Value("${jwt.expiration-seconds}") long expirationSeconds
    ) {
        this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
        this.expirationSeconds = expirationSeconds;
    }

    public String createToken(Long memberId, String email, String role) {
        Instant now = Instant.now();
        return Jwts.builder()
                .subject(String.valueOf(memberId))
                .claim("email", email)
                .claim("role", role)
                .issuedAt(Date.from(now))
                .expiration(Date.from(now.plusSeconds(expirationSeconds)))
                .signWith(key)
                .compact();
    }

    public Claims parseClaims(String token) throws JwtException {
        return Jwts.parser()
                .verifyWith(key)
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }
}
```

### `JwtAuthenticationFilter`

```java
package com.example.orderapi.security;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.JwtException;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpHeaders;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.List;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtProvider jwtProvider;

    public JwtAuthenticationFilter(JwtProvider jwtProvider) {
        this.jwtProvider = jwtProvider;
    }

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {
        String header = request.getHeader(HttpHeaders.AUTHORIZATION);
        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            try {
                Claims claims = jwtProvider.parseClaims(token);
                Long memberId = Long.valueOf(claims.getSubject());
                String role = claims.get("role", String.class);

                var auth = new UsernamePasswordAuthenticationToken(
                        memberId,
                        null,
                        List.of(new SimpleGrantedAuthority("ROLE_" + role))
                );
                SecurityContextHolder.getContext().setAuthentication(auth);
            } catch (JwtException | IllegalArgumentException ignored) {
                SecurityContextHolder.clearContext();
            }
        }
        filterChain.doFilter(request, response);
    }
}
```

### `SecurityConfig`

```java
package com.example.orderapi.config;

import com.example.orderapi.security.JwtAuthenticationFilter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http, JwtAuthenticationFilter jwtFilter) throws Exception {
        return http
                .csrf(AbstractHttpConfigurer::disable)
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/v1/auth/**").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/v1/products/**").permitAll()
                        .requestMatchers("/actuator/health/**", "/actuator/info").permitAll()
                        .anyRequest().authenticated()
                )
                .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
                .build();
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

---

## 18.6 Redis 캐시 설정과 서비스·컨트롤러

### `RedisCacheConfig`

JDK 직렬화 대신 가독성과 호환성이 뛰어난 JSON 직렬화(`GenericJackson2JsonRedisSerializer`)를 사용하고 기본 TTL을 10분으로 지정합니다.

```java
package com.example.orderapi.config;

import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.cache.RedisCacheManager;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializationContext;

import java.time.Duration;

@Configuration
@EnableCaching
public class RedisCacheConfig {

    @Bean
    RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(
                        RedisSerializationContext.SerializationPair.fromSerializer(
                                new GenericJackson2JsonRedisSerializer()
                        )
                );

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(config)
                .build();
    }
}
```

### Repository & DTO

```java
package com.example.orderapi.repository;

import com.example.orderapi.domain.Member;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

public interface MemberRepository extends JpaRepository<Member, Long> {
    Optional<Member> findByEmail(String email);
    boolean existsByEmail(String email);
}
```

```java
package com.example.orderapi.repository;

import com.example.orderapi.domain.Product;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository extends JpaRepository<Product, Long> {}
```

```java
package com.example.orderapi.repository;

import com.example.orderapi.domain.Order;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;

public interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = {"items", "items.product"})
    List<Order> findByMemberIdOrderByIdDesc(Long memberId);
}
```

```java
package com.example.orderapi.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public final class AuthDtos {
    public record SignupRequest(
            @Email @NotBlank String email,
            @NotBlank @Size(min = 8, max = 100) String password,
            @NotBlank @Size(max = 80) String name
    ) {}

    public record LoginRequest(
            @Email @NotBlank String email,
            @NotBlank String password
    ) {}

    public record TokenResponse(String accessToken) {}
}
```

```java
package com.example.orderapi.dto;

import com.example.orderapi.domain.Product;
import java.io.Serializable;

public record ProductResponse(Long id, String name, long price, int stock) implements Serializable {
    public static ProductResponse from(Product product) {
        return new ProductResponse(product.getId(), product.getName(), product.getPrice(), product.getStock());
    }
}
```

```java
package com.example.orderapi.dto;

import com.example.orderapi.domain.Order;
import com.example.orderapi.domain.OrderStatus;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.NotNull;
import java.time.Instant;
import java.util.List;

public final class OrderDtos {
    public record OrderItemRequest(
            @NotNull Long productId,
            @Min(1) int quantity
    ) {}

    public record CreateOrderRequest(
            @NotEmpty List<@Valid OrderItemRequest> items
    ) {}

    public record OrderItemResponse(Long productId, String productName, int quantity, long unitPrice) {}

    public record OrderResponse(
            Long id,
            OrderStatus status,
            long totalAmount,
            Instant createdAt,
            List<OrderItemResponse> items
    ) {
        public static OrderResponse from(Order order) {
            var itemResponses = order.getItems().stream()
                    .map(i -> new OrderItemResponse(
                            i.getProduct().getId(),
                            i.getProduct().getName(),
                            i.getQuantity(),
                            i.getUnitPrice()
                    ))
                    .toList();
            return new OrderResponse(order.getId(), order.getStatus(), order.getTotalAmount(), order.getCreatedAt(), itemResponses);
        }
    }
}
```

### Services

```java
package com.example.orderapi.service;

import com.example.orderapi.domain.Member;
import com.example.orderapi.dto.AuthDtos.*;
import com.example.orderapi.repository.MemberRepository;
import com.example.orderapi.security.JwtProvider;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class AuthService {

    private final MemberRepository memberRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtProvider jwtProvider;

    public AuthService(MemberRepository memberRepository, PasswordEncoder passwordEncoder, JwtProvider jwtProvider) {
        this.memberRepository = memberRepository;
        this.passwordEncoder = passwordEncoder;
        this.jwtProvider = jwtProvider;
    }

    @Transactional
    public TokenResponse signup(SignupRequest request) {
        if (memberRepository.existsByEmail(request.email())) {
            throw new IllegalArgumentException("이미 가입된 이메일입니다.");
        }
        Member saved = memberRepository.save(
                new Member(request.email(), passwordEncoder.encode(request.password()), request.name())
        );
        return new TokenResponse(jwtProvider.createToken(saved.getId(), saved.getEmail(), saved.getRole()));
    }

    @Transactional(readOnly = true)
    public TokenResponse login(LoginRequest request) {
        Member member = memberRepository.findByEmail(request.email())
                .orElseThrow(() -> new IllegalArgumentException("이메일 또는 비밀번호가 올바르지 않습니다."));
        if (!passwordEncoder.matches(request.password(), member.getPassword())) {
            throw new IllegalArgumentException("이메일 또는 비밀번호가 올바르지 않습니다.");
        }
        return new TokenResponse(jwtProvider.createToken(member.getId(), member.getEmail(), member.getRole()));
    }
}
```

```java
package com.example.orderapi.service;

import com.example.orderapi.dto.ProductResponse;
import com.example.orderapi.exception.ResourceNotFoundException;
import com.example.orderapi.repository.ProductRepository;
import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class ProductService {

    private final ProductRepository productRepository;

    public ProductService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }

    @Transactional(readOnly = true)
    public List<ProductResponse> findAll() {
        return productRepository.findAll().stream()
                .map(ProductResponse::from)
                .toList();
    }

    @Cacheable(cacheNames = "products", key = "#productId")
    @Transactional(readOnly = true)
    public ProductResponse findById(Long productId) {
        return productRepository.findById(productId)
                .map(ProductResponse::from)
                .orElseThrow(() -> new ResourceNotFoundException("상품을 찾을 수 없습니다. id=" + productId));
    }

    @CacheEvict(cacheNames = "products", key = "#productId")
    public void evictCache(Long productId) {
        // 재고 변경 후 캐시 무효화 전용 메서드
    }
}
```

```java
package com.example.orderapi.service;

import com.example.orderapi.domain.Member;
import com.example.orderapi.domain.Order;
import com.example.orderapi.domain.Product;
import com.example.orderapi.dto.OrderDtos.*;
import com.example.orderapi.exception.ResourceNotFoundException;
import com.example.orderapi.repository.MemberRepository;
import com.example.orderapi.repository.OrderRepository;
import com.example.orderapi.repository.ProductRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final MemberRepository memberRepository;
    private final ProductRepository productRepository;
    private final ProductService productService;

    public OrderService(
            OrderRepository orderRepository,
            MemberRepository memberRepository,
            ProductRepository productRepository,
            ProductService productService
    ) {
        this.orderRepository = orderRepository;
        this.memberRepository = memberRepository;
        this.productRepository = productRepository;
        this.productService = productService;
    }

    @Transactional
    public OrderResponse createOrder(Long memberId, CreateOrderRequest request) {
        Member member = memberRepository.findById(memberId)
                .orElseThrow(() -> new ResourceNotFoundException("회원을 찾을 수 없습니다. id=" + memberId));

        Order order = new Order(member);

        for (OrderItemRequest itemReq : request.items()) {
            Product product = productRepository.findById(itemReq.productId())
                    .orElseThrow(() -> new ResourceNotFoundException("상품을 찾을 수 없습니다. id=" + itemReq.productId()));

            // 재고 차감 (@Version 낙관적 락 적용)
            product.decreaseStock(itemReq.quantity());
            order.addItem(product, itemReq.quantity());
            productService.evictCache(product.getId());
        }

        Order saved = orderRepository.save(order);
        return OrderResponse.from(saved);
    }

    @Transactional(readOnly = true)
    public List<OrderResponse> findMyOrders(Long memberId) {
        return orderRepository.findByMemberIdOrderByIdDesc(memberId).stream()
                .map(OrderResponse::from)
                .toList();
    }
}
```

### Controllers & 예외 처리 (`ProblemDetail`)

```java
package com.example.orderapi.controller;

import com.example.orderapi.dto.AuthDtos.*;
import com.example.orderapi.service.AuthService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/auth")
public class AuthController {

    private final AuthService authService;

    public AuthController(AuthService authService) {
        this.authService = authService;
    }

    @PostMapping("/signup")
    @ResponseStatus(HttpStatus.CREATED)
    public TokenResponse signup(@Valid @RequestBody SignupRequest request) {
        return authService.signup(request);
    }

    @PostMapping("/login")
    public TokenResponse login(@Valid @RequestBody LoginRequest request) {
        return authService.login(request);
    }
}
```

```java
package com.example.orderapi.controller;

import com.example.orderapi.dto.ProductResponse;
import com.example.orderapi.service.ProductService;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/v1/products")
public class ProductController {

    private final ProductService productService;

    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    @GetMapping
    public List<ProductResponse> list() {
        return productService.findAll();
    }

    @GetMapping("/{productId}")
    public ProductResponse detail(@PathVariable Long productId) {
        return productService.findById(productId);
    }
}
```

```java
package com.example.orderapi.controller;

import com.example.orderapi.dto.OrderDtos.*;
import com.example.orderapi.service.OrderService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderResponse create(
            @AuthenticationPrincipal Long memberId,
            @Valid @RequestBody CreateOrderRequest request
    ) {
        return orderService.createOrder(memberId, request);
    }

    @GetMapping
    public List<OrderResponse> myOrders(@AuthenticationPrincipal Long memberId) {
        return orderService.findMyOrders(memberId);
    }
}
```

```java
package com.example.orderapi.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.orm.ObjectOptimisticLockingFailureException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler({InsufficientStockException.class, ObjectOptimisticLockingFailureException.class})
    public ProblemDetail handleConflict(Exception e) {
        String message = e instanceof ObjectOptimisticLockingFailureException
                ? "동시 주문 요청이 충돌했습니다. 잠시 후 다시 시도해 주세요."
                : e.getMessage();
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, message);
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ProblemDetail handleBadRequest(IllegalArgumentException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, e.getMessage());
    }
}
```

---

## 18.7 Testcontainers 통합 테스트와 동시성 검증

Spring Boot 3.1+의 `@ServiceConnection`을 사용하면 컨테이너의 호스트·포트를 수동으로 `DynamicPropertyRegistry`에 등록할 필요 없이 자동으로 DataSource와 Redis 연결 정보가 바인딩됩니다.

```java
package com.example.orderapi;

import com.example.orderapi.domain.Member;
import com.example.orderapi.domain.Product;
import com.example.orderapi.dto.OrderDtos.CreateOrderRequest;
import com.example.orderapi.dto.OrderDtos.OrderItemRequest;
import com.example.orderapi.repository.MemberRepository;
import com.example.orderapi.repository.ProductRepository;
import com.example.orderapi.service.OrderService;
import com.redis.testcontainers.RedisContainer;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.springframework.orm.ObjectOptimisticLockingFailureException;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import org.testcontainers.utility.DockerImageName;

import java.util.List;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
@SpringBootTest
class OrderIntegrationTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Container
    @ServiceConnection
    static RedisContainer redis = new RedisContainer(DockerImageName.parse("redis:7-alpine"));

    @Autowired OrderService orderService;
    @Autowired MemberRepository memberRepository;
    @Autowired ProductRepository productRepository;

    @Test
    void concurrentOrdersPreventOversellingWithOptimisticLock() throws InterruptedException {
        Member member = memberRepository.save(new Member("buyer@example.com", "encoded-pw", "구매자"));
        Product product = productRepository.save(new Product("한정판 굿즈", 10000, 1));

        int threadCount = 5;
        var latch = new CountDownLatch(threadCount);
        var successCount = new AtomicInteger(0);
        var conflictCount = new AtomicInteger(0);

        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < threadCount; i++) {
                executor.submit(() -> {
                    try {
                        orderService.createOrder(
                                member.getId(),
                                new CreateOrderRequest(List.of(new OrderItemRequest(product.getId(), 1)))
                        );
                        successCount.incrementAndGet();
                    } catch (ObjectOptimisticLockingFailureException e) {
                        conflictCount.incrementAndGet();
                    } catch (RuntimeException e) {
                        // 재고 부족 예외도 중복 판매 방지 결과로 집계
                        conflictCount.incrementAndGet();
                    } finally {
                        latch.countDown();
                    }
                });
            }
            latch.await();
        }

        Product refreshed = productRepository.findById(product.getId()).orElseThrow();
        assertThat(successCount.get()).isEqualTo(1);
        assertThat(conflictCount.get()).isEqualTo(threadCount - 1);
        assertThat(refreshed.getStock()).isZero();
    }
}
```

---

## 18.8 Docker Compose로 전체 스택 실행 및 검증

### `compose.yaml`

17장의 멀티 스테이지 `Dockerfile`을 그대로 활용해 전체 스택을 한 번에 기동합니다.

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: orderdb
      POSTGRES_USER: order
      POSTGRES_PASSWORD: orderpass
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U order -d orderdb"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  order-api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DB_URL: jdbc:postgresql://postgres:5432/orderdb
      DB_USER: order
      DB_PASSWORD: orderpass
      REDIS_HOST: redis
      REDIS_PORT: 6379
      JWT_SECRET: prod-like-secret-key-with-more-than-32-characters
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    stop_grace_period: 35s

volumes:
  pgdata:
```

### 기동 및 동작 확인

```bash
# 전체 빌드 및 백그라운드 실행
docker compose up -d --build

# 1. 회원가입 후 JWT 발급
TOKEN=$(curl -s -X POST http://localhost:8080/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"user1@example.com","password":"password123","name":"홍길동"}' | jq -r '.accessToken')

# 2. 상품 단건 조회 (첫 요청: DB 조회, 두 번째 요청: Redis 캐시 히트)
curl -s http://localhost:8080/api/v1/products/1 | jq .

# 3. 주문 생성
curl -s -X POST http://localhost:8080/api/v1/orders \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productId":1,"quantity":2}]}' | jq .
```

응답 예시:

```json
{
  "id": 1,
  "status": "CREATED",
  "totalAmount": 258000,
  "createdAt": "2026-12-23T19:50:11.204Z",
  "items": [
    {
      "productId": 1,
      "productName": "기계식 키보드",
      "quantity": 2,
      "unitPrice": 129000
    }
  ]
}
```

---

## 18.9 실무 확장 포인트와 흔한 실수

### 베스트 프랙티스

1. **`spring.jpa.open-in-view: false` 유지**: 컨트롤러/뷰 계층까지 DB 커넥션을 점유하지 않도록 끄고, 필요한 연관 엔티티는 `@EntityGraph`나 fetch join으로 서비스 레이어에서 명시적으로 조회합니다.
2. **스키마 변경은 Flyway 단일화**: `ddl-auto: validate`로 설정해 엔티티와 DB 스키마 불일치를 애플리케이션 기동 시점에 조기 탐지합니다.
3. **낙관적 락 vs 비관적 락 선택**: 충돌이 드문 상품 주문은 `@Version` 낙관적 락 + 재시도(또는 409 응답)가 유리하고, 선착순 쿠폰처럼 충돌이 극심한 워크로드는 비관적 락(`PESSIMISTIC_WRITE`)이나 Redis 분산 락을 검토합니다.

### 흔한 실수

- **캐시 무효화 타이밍 문제**: `@Transactional` 메서드 내부에서 `evictCache()`를 먼저 호출하면 트랜잭션이 롤백되거나 커밋되기 전에 다른 스레드가 이전 재고를 다시 캐시에 적재할 수 있습니다. 고트래픽 환경에서는 `@TransactionalEventListener(phase = AFTER_COMMIT)`로 커밋 이후에 캐시를 제거하세요.
- **JWT 시크릿 길이 부족**: HMAC-SHA256 서명 키가 32바이트 미만이면 JJWT가 `WeakKeyException`을 발생시킵니다.
- **Docker Compose `depends_on` 미설정**: `condition: service_healthy` 없이 기동하면 PostgreSQL이 준비되기 전에 Spring Boot가 먼저 떠서 Flyway/커넥션 오류가 납니다.

---

## 요약

- Flyway(`ddl-auto: validate`), JPA `@Version`, Redis JSON 캐시, Spring Security 6 stateless JWT를 결합해 실무형 주문 API를 완성했습니다.
- 동시 주문 충돌 시 `ObjectOptimisticLockingFailureException`을 `409 Conflict` `ProblemDetail`로 변환하고, 재고 초과 판매가 발생하지 않음을 Testcontainers 통합 테스트로 검증했습니다.
- `compose.yaml`에 PostgreSQL과 Redis 헬스 체크를 연동해 로컬에서도 운영과 유사한 환경을 한 줄 명령으로 재현할 수 있습니다.

---

## 연습문제

1. 주문 취소 API(`DELETE /api/v1/orders/{orderId}`)를 추가해 `OrderStatus.CANCELLED`로 변경하고, 차감했던 상품 재고를 원복하며 Redis 캐시도 무효화해 보세요.
2. `ObjectOptimisticLockingFailureException`이 발생했을 때 곧바로 409를 반환하는 대신 최대 3회까지 짧은 백오프 후 재시도하는 파사드(`OrderRetryFacade`)를 구현하고, `OrderIntegrationTest`에서 재고 5개에 동시 주문 5건이 모두 성공하는지 검증해 보세요.
3. `ProductService`의 캐시 무효화를 `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` 기반 이벤트 리스너로 리팩터링해 보세요.
4. `compose.yaml`에 Prometheus와 Grafana 컨테이너를 추가하고(16장 참고), `order-api`의 `/actuator/prometheus` 메트릭이 정상 수집되는지 확인해 보세요.

---

[◀ 이전: 17장. Docker 배포와 운영](ch17-Docker배포와운영.md) | [📖 목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
