# 11장. Spring Security 기초

[◀ 이전: 10장. Flyway 마이그레이션](ch10-Flyway마이그레이션.md) | [📖 목차](00-목차.md) | [다음: 12장. JWT 인증과 OAuth2 ▶](ch12-JWT인증과OAuth2.md)

---

웹 애플리케이션의 보안은 컨트롤러에 도달하기 **이전** 단계에서 일관되게 처리되어야 한다. **Spring Security 6**는 서블릿 필터 체인(Servlet Filter Chain)을 기반으로 인증(Authentication: 누구인가?)과 인가(Authorization: 무엇을 할 수 있는가?)를 선언적이고 안전하게 적용한다.

이 장에서는 Spring Security의 요청 처리 아키텍처, Security 6의 **Lambda DSL** 기반 `SecurityFilterChain` 구성, `BCryptPasswordEncoder`를 활용한 비밀번호 해싱, **CORS/CSRF** 설정 기준, 그리고 `@PreAuthorize` 메서드 보안까지 실무에 바로 적용할 수 있는 기본기를 다룬다.

---

## 11.1 Spring Security 필터 체인 아키텍처

클라이언트의 HTTP 요청이 Spring MVC의 `DispatcherServlet`에 도달하기 전에, 요청은 `DelegatingFilterProxy`와 `FilterChainProxy`를 거쳐 Spring Security가 관리하는 여러 보안 필터를 순서대로 통과한다.

![Spring Security 필터 체인](images/ch11-security-filter-chain.svg)

핵심 필터의 역할은 다음과 같다.

| 필터 | 역할 |
| --- | --- |
| `CorsFilter` | 허용된 출처(Origin), 메서드, 헤더에 대한 CORS 프리플라이트 및 응답 헤더 처리 |
| `CsrfFilter` | 상태 변경 요청(`POST/PUT/DELETE`)에 대한 CSRF 토큰 검증 |
| `UsernamePasswordAuthenticationFilter` | 폼 로그인 요청의 아이디/비밀번호를 추출해 인증 시도 |
| `ExceptionTranslationFilter` | 인증 실패(`401 Unauthorized`) 및 인가 실패(`403 Forbidden`) 예외를 응답으로 변환 |
| `AuthorizationFilter` | URL·HTTP 메서드별 접근 권한 규칙을 최종 검사 |

인증이 성공하면 사용자의 정보와 권한을 담은 `Authentication` 객체가 `SecurityContextHolder`에 저장된다.

---

## 11.2 의존성 추가와 Spring Security 6 Lambda DSL

Spring Boot 3.x는 Spring Security 6.x를 기본으로 사용한다.

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    testImplementation 'org.springframework.security:spring-security-test'
}
```

### Security 6의 핵심 변화

Spring Security 6에서는 과거의 `WebSecurityConfigurerAdapter` 상속과 메서드 체이닝(`.and()`)이 **완전히 제거**되었다. 모든 설정은 `@Bean SecurityFilterChain`과 **Lambda DSL**로 작성한다.

```java
package com.example.shop.global.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import java.util.List;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity // @PreAuthorize 활성화
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            // CORS 설정 활성화 (아래 corsConfigurationSource 빈 자동 사용)
            .cors(Customizer.withDefaults())
            // Stateless REST API 기준: CSRF 비활성화 (세션/쿠키 기반 웹은 유지 권장)
            .csrf(AbstractHttpConfigurer::disable)
            // 세션을 사용하지 않고 요청마다 인증(JWT 등)을 검증하는 API 서버 설정
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            // 기본 폼 로그인·HTTP Basic 비활성화
            .formLogin(AbstractHttpConfigurer::disable)
            .httpBasic(AbstractHttpConfigurer::disable)
            // URL별 인가 규칙
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**", "/actuator/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/products/**").permitAll()
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            // 인증/인가 예외를 JSON 응답으로 처리
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint((request, response, authException) -> {
                    response.setStatus(401);
                    response.setContentType("application/json;charset=UTF-8");
                    response.getWriter().write("{\"code\":\"UNAUTHORIZED\",\"message\":\"인증이 필요합니다.\"}");
                })
                .accessDeniedHandler((request, response, accessDeniedException) -> {
                    response.setStatus(403);
                    response.setContentType("application/json;charset=UTF-8");
                    response.getWriter().write("{\"code\":\"FORBIDDEN\",\"message\":\"접근 권한이 없습니다.\"}");
                })
            );

        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:3000", "https://shop.example.com"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
}
```

> **참고**: `hasRole("ADMIN")`은 내부적으로 **`ROLE_ADMIN`** 권한을 검사한다. DB나 `GrantedAuthority`에는 `ROLE_` 접두사를 붙여 저장하고, `hasRole`에서는 접두사를 빼고 작성한다. 반대로 `hasAuthority("ROLE_ADMIN")`은 문자열을 정확히 비교한다.

---

## 11.3 `BCryptPasswordEncoder`로 비밀번호 안전하게 저장하기

비밀번호는 절대 평문으로 저장하거나 복호화 가능한 대칭키 암호화로 저장해서는 안 된다. 단방향 해시 함수 중에서도 의도적으로 연산 비용을 높인(Adaptive Cost) **`BCryptPasswordEncoder`** 를 사용한다.

- 내부적으로 매번 랜덤 **솔트(Salt)** 를 생성해 같은 비밀번호라도 해시 결과가 달라진다.
- 기본 cost factor(`strength`)는 `10`이며, 하드웨어 성능에 따라 `10~12` 사이에서 조정한다.

### 회원 가입 및 비밀번호 검증 예시

```java
@Service
@RequiredArgsConstructor
public class AuthService {

    private final MemberRepository memberRepository;
    private final PasswordEncoder passwordEncoder;

    @Transactional
    public Long register(SignUpRequest request) {
        if (memberRepository.existsByEmail(request.email())) {
            throw new DuplicateEmailException(request.email());
        }

        String encodedPassword = passwordEncoder.encode(request.password());
        Member member = Member.createUser(request.email(), encodedPassword, request.name());
        return memberRepository.save(member).getId();
    }

    @Transactional(readOnly = true)
    public Member verifyCredentials(String email, String rawPassword) {
        Member member = memberRepository.findByEmail(email)
            .orElseThrow(() -> new BadCredentialsException("이메일 또는 비밀번호가 올바르지 않습니다."));

        // rawPassword와 DB의 해시값을 비교 (문자열 equals 비교 금지!)
        if (!passwordEncoder.matches(rawPassword, member.getPassword())) {
            throw new BadCredentialsException("이메일 또는 비밀번호가 올바르지 않습니다.");
        }
        return member;
    }
}
```

저장된 해시 문자열의 구조는 다음과 같다.

```text
$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy
└──┘└─┘└─────────────────────┘└──────────────────────────────┘
알고리즘 강도      랜덤 Salt (22자)          해시 결과 (31자)
```

---

## 11.4 CORS와 CSRF 이해하기

두 개념은 이름만 비슷할 뿐 완전히 다른 보안 문제다.

### CORS (Cross-Origin Resource Sharing)

브라우저는 보안상 **동일 출처 정책(Same-Origin Policy)** 을 강제한다. 프론트엔드(`http://localhost:3000`)가 백엔드 API(`http://localhost:8080`)를 호출하면 출처(프로토콜 + 호스트 + 포트)가 다르므로, 백엔드가 `Access-Control-Allow-Origin` 헤더로 명시적으로 허용해야 응답을 읽을 수 있다.

> **흔한 실수**: `allowCredentials(true)`와 `allowedOrigins(List.of("*"))`를 동시에 설정하면 Spring Security가 기동 시 예외를 발생시킨다. 운영 환경에서는 반드시 프론트엔드 도메인을 명시적으로 나열한다.

### CSRF (Cross-Site Request Forgery)

사용자가 로그인된 **세션 쿠키**를 브라우저가 자동으로 요청에 실어 보내는 점을 악용해, 공격자의 사이트에서 피해자 권한으로 상태 변경 요청을 날리는 공격이다.

- **세션/쿠키 기반 웹 앱 (Thymeleaf 등)**: CSRF 보호를 **반드시 활성화**한다. (Spring Security 기본값)
- **Stateless REST API (Authorization: Bearer JWT 헤더 사용)**: 브라우저가 자동으로 인증 헤더를 붙이지 않으므로 CSRF 위험이 없어 비활성화할 수 있다. 단, JWT를 **HttpOnly 쿠키**에 담는다면 다시 CSRF 보호(또는 `SameSite=Lax/Strict` + 토큰 검증)를 설계해야 한다.

---

## 11.5 `@PreAuthorize`로 메서드 단위 인가 제어

URL 패턴만으로 표현하기 어려운 **비즈니스 소유자 확인**이나 세밀한 권한 제어는 `@EnableMethodSecurity`를 켠 뒤 **`@PreAuthorize`** 로 처리한다.

```java
package com.example.shop.domain.order.service;

import lombok.RequiredArgsConstructor;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class OrderAdminService {

    private final OrderRepository orderRepository;

    @PreAuthorize("hasRole('ADMIN')")
    @Transactional
    public void forceCancel(Long orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.cancel();
    }

    // 본인 주문이거나 관리자만 조회 가능
    @PreAuthorize("hasRole('ADMIN') or @orderPermissionEvaluator.isOwner(#orderId, authentication.name)")
    @Transactional(readOnly = true)
    public OrderDetailResponse getOrderDetail(Long orderId) {
        Order order = orderRepository.findById(orderId).orElseThrow();
        return OrderDetailResponse.from(order);
    }
}
```

### 소유권 검증 빈

```java
package com.example.shop.domain.order.service;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Component;

@Component("orderPermissionEvaluator")
@RequiredArgsConstructor
public class OrderPermissionEvaluator {

    private final OrderRepository orderRepository;

    public boolean isOwner(Long orderId, String email) {
        return orderRepository.findById(orderId)
            .map(order -> order.getMember().getEmail().equals(email))
            .orElse(false);
    }
}
```

### 테스트 코드 (`@WithMockUser`)

```java
@SpringBootTest
@AutoConfigureMockMvc
class SecurityAuthorizationTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @DisplayName("비인증 사용자는 상품 목록을 조회할 수 있다")
    void publicProductList() throws Exception {
        mockMvc.perform(get("/api/v1/products"))
            .andExpect(status().isOk());
    }

    @Test
    @DisplayName("비인증 사용자가 관리자 API에 접근하면 401을 반환한다")
    void adminEndpointUnauthorized() throws Exception {
        mockMvc.perform(get("/api/v1/admin/orders"))
            .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(username = "user@example.com", roles = "USER")
    @DisplayName("일반 사용자가 관리자 API에 접근하면 403을 반환한다")
    void adminEndpointForbiddenForUser() throws Exception {
        mockMvc.perform(get("/api/v1/admin/orders"))
            .andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(username = "admin@example.com", roles = "ADMIN")
    @DisplayName("관리자는 관리자 API에 정상 접근한다")
    void adminEndpointAllowedForAdmin() throws Exception {
        mockMvc.perform(get("/api/v1/admin/orders"))
            .andExpect(status().isOk());
    }
}
```

---

## 요약

- Spring Security 6는 `WebSecurityConfigurerAdapter` 대신 `@Bean SecurityFilterChain`과 **Lambda DSL**로 필터 체인을 선언한다.
- 비밀번호는 `BCryptPasswordEncoder`로 해싱하고 `matches(raw, encoded)`로 검증한다.
- CORS는 프론트엔드 출처를 명시적으로 허용하고, CSRF는 세션/쿠키 기반이면 유지하고 Authorization 헤더 기반 Stateless API라면 비활성화한다.
- `@EnableMethodSecurity`와 `@PreAuthorize`를 사용하면 역할 기반 제어뿐 아니라 리소스 소유자 검증까지 깔끔하게 분리할 수 있다.

---

## 연습문제

1. `SecurityFilterChain`에서 `GET /api/v1/products/**`는 모두 허용하고, `POST/PUT/DELETE /api/v1/products/**`는 `ROLE_ADMIN` 또는 `ROLE_SELLER`만 허용하도록 인가 규칙을 추가하라.
2. `BCryptPasswordEncoder`로 같은 문자열 `"P@ssword123!"`을 두 번 `encode()`한 결과가 서로 다른 이유를 설명하고, `matches()`가 이를 어떻게 검증하는지 정리하라.
3. 브라우저 콘솔에서 `CORS policy` 오류가 발생하는 원인을 설명하고, `SecurityConfig`에 `CorsConfigurationSource` 빈을 등록했을 때 프리플라이트(`OPTIONS`) 요청이 `AuthorizationFilter`에 막히지 않도록 하는 방법을 확인하라.
4. `MockMvc`와 `@WithMockUser`를 사용해 `OrderAdminService.forceCancel`이 일반 사용자에게는 `403` 또는 `AccessDeniedException`, 관리자에게는 정상 실행되는 테스트를 작성하라.

---

[◀ 이전: 10장. Flyway 마이그레이션](ch10-Flyway마이그레이션.md) | [📖 목차](00-목차.md) | [다음: 12장. JWT 인증과 OAuth2 ▶](ch12-JWT인증과OAuth2.md)
