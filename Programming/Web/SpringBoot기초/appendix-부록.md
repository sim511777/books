# 부록

[◀ 이전: 18장. 실전 프로젝트: 주문 API](ch18-실전프로젝트_주문API.md) | [📖 목차](00-목차.md)

---

실무 개발 중 빠르게 찾아볼 수 있도록 Spring Boot 핵심 애노테이션 치트 시트, `application.yml` 주요 프로퍼티, JPA/JPQL 요약, 자주 발생하는 오류 트러블슈팅 가이드, 추천 학습 리소스를 정리했습니다.

---

## A. Spring Boot 핵심 애노테이션 치트 시트

### 웹 / REST 컨트롤러

| 애노테이션 | 역할 | 비고 |
| --- | --- | --- |
| `@RestController` | `@Controller` + `@ResponseBody` | JSON 응답 API 컨트롤러 |
| `@RequestMapping("/api/v1/...")` | 클래스/메서드 공통 URL 매핑 | HTTP 메서드는 `@GetMapping` 등 권장 |
| `@GetMapping` / `@PostMapping` / `@PutMapping` / `@PatchMapping` / `@DeleteMapping` | HTTP 메서드별 핸들러 매핑 | 경로 변수와 함께 사용 |
| `@PathVariable` | URL 경로 변수 바인딩 | 예: `/products/{id}` |
| `@RequestParam` | 쿼리 파라미터 바인딩 | `required = false`, `defaultValue` 지정 가능 |
| `@RequestBody` | JSON 요청 본문을 객체로 역직렬화 | `@Valid`와 함께 검증 |
| `@ResponseStatus(HttpStatus.CREATED)` | 기본 응답 HTTP 상태 코드 지정 | `ResponseEntity`로 동적 제어 가능 |
| `@RestControllerAdvice` + `@ExceptionHandler` | 전역 예외 처리 | RFC 7807 `ProblemDetail` 반환 권장 |

### 빈 등록 / DI / 설정

| 애노테이션 | 역할 | 비고 |
| --- | --- | --- |
| `@SpringBootApplication` | 부트스트랩 진입점 | `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan` |
| `@Component` / `@Service` / `@Repository` | 계층별 스테레오타입 빈 등록 | `@Repository`는 영속성 예외 변환 지원 |
| `@Configuration` + `@Bean` | 외부 라이브러리/커스텀 객체 빈 등록 | 싱글톤 보장(프록시) |
| `@ConfigurationProperties(prefix = "...")` | 타입 안전한 설정 바인딩 | Java `record`와 조합 권장 |
| `@Profile("prod")` | 특정 프로파일에서만 빈 활성화 | 환경별 구현체 분리 |
| `@Value("${prop.key}")` | 단일 프로퍼티 주입 | 단순 값에만 제한적으로 사용 |

### 트랜잭션 / 캐시 / 보안 / 검증

| 애노테이션 | 역할 | 비고 |
| --- | --- | --- |
| `@Transactional` | 선언적 트랜잭션 경계 | 조회 전용은 `readOnly = true` |
| `@Cacheable` / `@CachePut` / `@CacheEvict` | Spring Cache 추상화 | Redis 연동 시 JSON 직렬화 권장 |
| `@Valid` / `@Validated` | Bean Validation 실행 | `@NotBlank`, `@Min`, `@Email` 등 |
| `@AuthenticationPrincipal` | 현재 인증 사용자 정보 주입 | `SecurityContext`에서 추출 |
| `@Observed` | Micrometer 메트릭 + 트레이스 동시 계측 | `ObservedAspect`/AOP 필요 |

### 테스트

| 애노테이션 | 역할 | 비고 |
| --- | --- | --- |
| `@SpringBootTest` | 전체 애플리케이션 컨텍스트 로드 | 통합 테스트용 |
| `@WebMvcTest` | 웹 계층 슬라이스 테스트 | 서비스는 `@MockitoBean`(Spring Boot 3.4+) |
| `@DataJpaTest` | JPA/리포지토리 슬라이스 테스트 | 기본 롤백, 인메모리 DB 또는 Testcontainers |
| `@Testcontainers` + `@Container` | Docker 컨테이너 수명 주기 자동 관리 | JUnit 5 확장 |
| `@ServiceConnection` | 컨테이너 연결 정보 자동 주입 | PostgreSQL, Redis 등 |

---

## B. `application.yml` 주요 프로퍼티 요약

```yaml
server:
  port: 8080
  shutdown: graceful                    # 우아한 종료 활성화 (기본: immediate)

spring:
  application:
    name: my-service
  threads:
    virtual:
      enabled: true                     # Java 21 가상 스레드 활성화
  lifecycle:
    timeout-per-shutdown-phase: 30s     # 종료 대기 최대 시간
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: app
    password: secret
    hikari:
      maximum-pool-size: 20             # 동시 DB 커넥션 상한
      minimum-idle: 5
      connection-timeout: 5000          # ms
  jpa:
    open-in-view: false                 # OSIV 비활성화 권장
    hibernate:
      ddl-auto: validate                # 운영: validate (또는 none)
    properties:
      hibernate:
        default_batch_fetch_size: 100   # IN 절 배치 조회로 N+1 완화
  flyway:
    enabled: true
    baseline-on-migrate: false          # 신규 DB는 false 권장
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 2s

management:
  server:
    port: 8081                          # 관리 포트 분리 권장
  endpoints:
    web:
      exposure:
        include: health, info, prometheus
  endpoint:
    health:
      show-details: when_authorized
      probes:
        enabled: true
  tracing:
    sampling:
      probability: 0.1                  # 운영 샘플링 비율

logging:
  structured:
    format:
      console: logstash                 # Spring Boot 3.4+ 내장 JSON 로그 (ecs/logstash/gelf)
```

---

## C. JPA / JPQL 빠른 참조

### 핵심 매핑 규칙

- **`@ManyToOne` / `@OneToOne`**: 기본 `FetchType.EAGER`이므로 실무에서는 반드시 `fetch = FetchType.LAZY`를 명시하세요.
- **`@OneToMany`**: 기본 `FetchType.LAZY`. `mappedBy`로 연관관계 주인(외래 키 보유 측)을 지정합니다.
- **`@Version`**: 낙관적 락 버전 컬럼(`Long` 또는 `Integer`). `UPDATE` 시 자동으로 버전 조건 검사 및 증가.
- **`@Enumerated(EnumType.STRING)`**: 기본 `ORDINAL`은 enum 순서 변경 시 데이터가 손상되므로 반드시 `STRING` 사용.

### Spring Data JPA 쿼리 메서드 키워드

| 키워드 | 예시 | 생성되는 WHERE 조건 |
| --- | --- | --- |
| `And` / `Or` | `findByEmailAndStatus` | `email = ? AND status = ?` |
| `Between` | `findByPriceBetween` | `price BETWEEN ? AND ?` |
| `LessThan` / `GreaterThanEqual` | `findByStockLessThan` | `stock < ?` |
| `Containing` / `StartingWith` | `findByNameContaining` | `name LIKE %?%` / `?%` |
| `In` | `findByIdIn` | `id IN (...)` |
| `OrderBy...Desc` | `findByMemberIdOrderByIdDesc` | `ORDER BY id DESC` |
| `IsNull` / `IsNotNull` | `findByDeletedAtIsNull` | `deleted_at IS NULL` |

### 자주 쓰는 JPQL / `@EntityGraph` 패턴

```java
// 1. N+1 방지를 위한 fetch join
@Query("select o from Order o join fetch o.items i join fetch i.product where o.member.id = :memberId")
List<Order> findWithItemsByMemberId(@Param("memberId") Long memberId);

// 2. @EntityGraph로 간결하게 즉시 로딩 지정
@EntityGraph(attributePaths = {"items", "items.product"})
List<Order> findByMemberIdOrderByIdDesc(Long memberId);

// 3. DTO 프로젝션 (조회 전용 성능 최적화)
@Query("select new com.example.orderapi.dto.ProductResponse(p.id, p.name, p.price, p.stock) from Product p where p.stock > 0")
List<ProductResponse> findAvailableProducts();
```

---

## D. 자주 발생하는 오류 트러블슈팅

| 증상 / 예외 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| `Port 8080 was already in use` | 이전 프로세스가 포트를 점유 | `lsof -i :8080` 또는 Windows `netstat -ano \| findstr :8080`으로 PID 확인 후 종료 |
| `LazyInitializationException` | 트랜잭션 종료 후(`open-in-view: false`) 지연 로딩 컬렉션 접근 | 서비스 레이어에서 `join fetch`, `@EntityGraph`, 또는 DTO 변환 완료 후 반환 |
| N+1 쿼리 성능 저하 | 목록 조회 후 루프에서 연관 엔티티 개별 조회 | `join fetch`, `@EntityGraph`, 또는 `default_batch_fetch_size: 100` 적용 |
| `ObjectOptimisticLockingFailureException` | `@Version` 엔티티에 동시 수정 충돌 발생 | 정상 동작. 409 Conflict 반환 또는 짧은 백오프 재시도 적용 |
| `SQLTransientConnectionException: Connection is not available` | HikariCP 커넥션 풀 고갈 | 긴 트랜잭션/외부 HTTP 호출을 `@Transactional` 밖으로 분리, 슬로우 쿼리 튜닝 |
| `FlywayValidateException: Migration checksum mismatch` | 이미 적용된 `V1__...sql` 파일을 직접 수정 | 기존 마이그레이션 파일은 절대 수정하지 말고 새 버전(`V2__...sql`)으로 변경 작성 |
| `WeakKeyException` (JJWT) | HMAC-SHA256 시크릿 키 길이 32바이트 미만 | 최소 32바이트(256비트) 이상의 랜덤 시크릿 키 사용 |
| `401 Unauthorized` / `403 Forbidden` | JWT 누락/만료, 또는 권한(`ROLE_`) 불일치 | `Authorization: Bearer <token>` 형식, 시계 오차, `SecurityFilterChain` 경로 매칭 순서 확인 |
| 컨테이너 `exit code 137` (`OOMKilled`) | 힙 + 비힙 메모리가 컨테이너 한도 초과 | `-XX:MaxRAMPercentage` 하향(60~70%), `-XX:MaxMetaspaceSize` 제한, 컨테이너 메모리 증설 |
| `SIGTERM` 시 Graceful Shutdown 미동작 | Dockerfile에서 셸 형식 `ENTRYPOINT` 사용 | `ENTRYPOINT ["java", ...]` exec 형식으로 변경하고 `server.shutdown: graceful` 확인 |
| `@Cacheable` 역직렬화 오류 | Redis에 JDK 직렬화 데이터와 JSON 데이터 혼재 또는 기본 생성자 누락 | `GenericJackson2JsonRedisSerializer` 통일, 기존 Redis 캐시 flush 후 재확인 |

---

## E. 추천 학습 리소스

### 공식 문서

- **Spring Boot Reference Documentation**: <https://docs.spring.io/spring-boot/reference/>
- **Spring Security Reference**: <https://docs.spring.io/spring-security/reference/>
- **Spring Data JPA Reference**: <https://docs.spring.io/spring-data/jpa/reference/>
- **Micrometer Documentation**: <https://docs.micrometer.io/>
- **Testcontainers for Java**: <https://java.testcontainers.org/>
- **Flyway Documentation**: <https://documentation.red-gate.com/fd>

### 추천 도서 및 도구

- **도서**: *Spring Boot in Action* / *자바 ORM 표준 JPA 프로그래밍* / *데이터 중심 애플리케이션 설계(DDIA)*
- **모니터링/테스트 도구**: Prometheus, Grafana, OpenTelemetry Collector, k6(부하 테스트), Insomnia/HTTPie
- **컨테이너/인프라**: Docker Compose, Kubernetes, Dive(Docker 이미지 레이어 분석기)

---

[◀ 이전: 18장. 실전 프로젝트: 주문 API](ch18-실전프로젝트_주문API.md) | [📖 목차](00-목차.md)
