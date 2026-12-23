# 12장. JWT 인증과 OAuth2

[◀ 이전: 11장. Spring Security 기초](ch11-SpringSecurity기초.md) | [📖 목차](00-목차.md) | [다음: 13장. Redis 캐싱과 비동기 처리 ▶](ch13-Redis캐싱과비동기처리.md)

---

## 학습 목표

- 세션 기반 인증과 무상태(Stateless) JWT 인증의 차이 및 장단점을 이해한다.
- Access Token과 Refresh Token의 역할, 만료 전략, Rotation(재발급·폐기) 메커니즘을 설계한다.
- `OncePerRequestFilter`로 JWT 검증 필터를 구현하고 Spring Security 6 `SecurityFilterChain`에 통합한다.
- Spring Security OAuth2 Client로 Google·Kakao 등 소셜 로그인을 연동하는 흐름을 파악한다.
- JWT 운영 시 흔한 보안 취약점과 실무 대응 전략을 익힌다.

---

## 12.1 세션 인증에서 무상태 JWT 인증으로

11장에서 살펴본 기본 폼 로그인·세션 인증은 서버가 세션 저장소(메모리 또는 Redis)에 사용자 인증 상태를 보관합니다. 반면 REST API 서버나 마이크로서비스, 모바일 앱 백엔드에서는 **JWT(JSON Web Token)** 를 활용한 무상태(Stateless) 인증을 널리 사용합니다.

| 항목 | 세션 기반 인증 | JWT 기반 인증 |
|---|---|---|
| 상태 저장 위치 | 서버(메모리 / Redis / DB) | 클라이언트(토큰 자체에 클레임 포함) |
| 수평 확장(Scale-out) | 세션 클러스터링·Sticky Session 필요 | 서버 간 공유 저장소 없이 확장 용이 |
| 토큰 폐기(로그아웃) | 서버 세션 삭제로 즉시 무효화 | 만료 전까지 폐기 어려움(Refresh Store·블랙리스트 보완) |
| 요청 크기 | 쿠키에 세션 ID만 전송(작음) | 서명·클레임 포함(상대적으로 큼) |
| 주요 사용처 | SSR 웹 앱, 어드민 콘솔 | SPA, 모바일 앱, MSA API 게이트웨이 |

### JWT 구조

JWT는 `.`으로 구분된 세 부분(`Header.Payload.Signature`)을 Base64URL로 인코딩한 문자열입니다.

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMDAxIiwicm9sZXMiOlsiUk9MRV9VU0VSIl0sImlhdCI6MTczNTY4OTYwMCwiZXhwIjoxNzM1NjkwNTAwfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

- **Header**: 서명 알고리즘(`alg`, 예: `HS256`, `RS256`)과 토큰 타입(`typ: "JWT"`)
- **Payload(Claims)**: 사용자 식별자(`sub`), 권한(`roles`), 발급 시각(`iat`), 만료 시각(`exp`) 등
- **Signature**: `HMACSHA256(base64Url(header) + "." + base64Url(payload), secretKey)`

> [!WARNING]
> JWT의 Payload는 암호화가 아니라 단순 **Base64URL 인코딩**입니다. 누구나 디코딩해 내용을 읽을 수 있으므로 비밀번호, 주민등록번호, 카드번호 같은 민감 정보는 절대 클레임에 넣지 마세요.

### Access Token과 Refresh Token Rotation 흐름

JWT의 단점인 "즉시 폐기 어려움"을 완화하기 위해 **짧은 수명의 Access Token(예: 15~30분)** 과 **긴 수명의 Refresh Token(예: 7~14일)** 을 함께 사용합니다.

```mermaid
sequenceDiagram
    autonumber
    actor C as 클라이언트
    participant S as API 서버
    participant R as Redis (Refresh Store)

    C->>S: POST /api/auth/login (email, password)
    S->>R: refresh:{userId}:{jti} 저장 (TTL 14일)
    S-->>C: Access Token (15분) + Refresh Token (HttpOnly Cookie)

    C->>S: GET /api/orders (Authorization: Bearer AT)
    S-->>C: 200 OK

    Note over C,S: Access Token 만료 시
    C->>S: POST /api/auth/reissue (Refresh Token Cookie)
    S->>R: RT 유효성 및 jti 일치 여부 검증
    S->>R: 기존 RT 삭제 + 새 RT 저장 (Rotation)
    S-->>C: 새 Access Token + 새 Refresh Token
```

**Refresh Token Rotation(RTR)** 은 재발급할 때마다 기존 Refresh Token을 폐기하고 새 토큰을 발급합니다. 만약 탈취된 이전 Refresh Token이 다시 제출되면 재사용(Reuse) 공격으로 간주하여 해당 사용자의 모든 Refresh Token을 즉시 폐기합니다.

---

## 12.2 의존성 및 설정

Spring Boot 3.4 기준 `build.gradle`에 JJWT(`0.12.x`)와 Spring Security 의존성을 추가합니다.

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    implementation 'org.springframework.boot:spring-boot-starter-validation'

    // JJWT 0.12.x
    implementation 'io.jsonwebtoken:jjwt-api:0.12.6'
    runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.12.6'
    runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.12.6'
}
```

`application.yml`에 시크릿 키와 만료 시간을 외부 환경 변수로 주입하도록 구성합니다. HS256을 사용할 때 시크릿 키는 최소 **256비트(32바이트 이상)** 여야 합니다.

```yaml
jwt:
  secret: ${JWT_SECRET:Y2hhbmdlLXRoaXMtc2VjcmV0LWtleS1pbi1wcm9kdWN0aW9uLW1pbi0zMi1ieXRlcw==}
  access-token-expiration-ms: 900000       # 15분
  refresh-token-expiration-ms: 1209600000  # 14일
  issuer: shop-api
```

설정 값을 타입 안전하게 바인딩하는 `@ConfigurationProperties` 레코드를 정의합니다.

```java
package com.example.shop.auth.jwt;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "jwt")
public record JwtProperties(
        String secret,
        long accessTokenExpirationMs,
        long refreshTokenExpirationMs,
        String issuer
) {
}
```

메인 애플리케이션 또는 설정 클래스에 `@EnableConfigurationProperties(JwtProperties.class)`를 선언합니다.

---

## 12.3 JwtTokenProvider 구현

토큰 생성, 서명 검증, 클레임 추출을 담당하는 컴포넌트를 작성합니다.

```java
package com.example.shop.auth.jwt;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.JwtException;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.time.Instant;
import java.util.Date;
import java.util.List;
import java.util.UUID;

@Component
public class JwtTokenProvider {

    private static final String CLAIM_ROLES = "roles";
    private static final String CLAIM_TOKEN_TYPE = "typ";

    private final JwtProperties props;
    private final SecretKey signingKey;

    public JwtTokenProvider(JwtProperties props) {
        this.props = props;
        byte[] keyBytes = Decoders.BASE64.decode(props.secret());
        this.signingKey = Keys.hmacShaKeyFor(keyBytes);
    }

    public String createAccessToken(Long userId, String email, List<String> roles) {
        Instant now = Instant.now();
        Instant expiry = now.plusMillis(props.accessTokenExpirationMs());

        return Jwts.builder()
                .issuer(props.issuer())
                .subject(String.valueOf(userId))
                .id(UUID.randomUUID().toString())
                .claim("email", email)
                .claim(CLAIM_ROLES, roles)
                .claim(CLAIM_TOKEN_TYPE, "access")
                .issuedAt(Date.from(now))
                .expiration(Date.from(expiry))
                .signWith(signingKey)
                .compact();
    }

    public RefreshTokenResult createRefreshToken(Long userId) {
        Instant now = Instant.now();
        Instant expiry = now.plusMillis(props.refreshTokenExpirationMs());
        String jti = UUID.randomUUID().toString();

        String token = Jwts.builder()
                .issuer(props.issuer())
                .subject(String.valueOf(userId))
                .id(jti)
                .claim(CLAIM_TOKEN_TYPE, "refresh")
                .issuedAt(Date.from(now))
                .expiration(Date.from(expiry))
                .signWith(signingKey)
                .compact();

        return new RefreshTokenResult(token, jti, props.refreshTokenExpirationMs());
    }

    public Claims parseClaims(String token) {
        return Jwts.parser()
                .verifyWith(signingKey)
                .requireIssuer(props.issuer())
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    public boolean validateAccessToken(String token) {
        try {
            Claims claims = parseClaims(token);
            return "access".equals(claims.get(CLAIM_TOKEN_TYPE, String.class));
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }

    @SuppressWarnings("unchecked")
    public Authentication getAuthentication(String token) {
        Claims claims = parseClaims(token);
        Long userId = Long.valueOf(claims.getSubject());
        String email = claims.get("email", String.class);
        List<String> roles = claims.get(CLAIM_ROLES, List.class);

        List<SimpleGrantedAuthority> authorities = roles == null
                ? List.of()
                : roles.stream().map(SimpleGrantedAuthority::new).toList();

        AuthPrincipal principal = new AuthPrincipal(userId, email, authorities);
        return new UsernamePasswordAuthenticationToken(principal, null, authorities);
    }

    public record RefreshTokenResult(String token, String jti, long expirationMs) {
    }
}
```

> [!TIP]
> `typ` 클레임(`"access"` / `"refresh"`)을 분리해 검증하면 공격자가 Refresh Token을 `Authorization: Bearer` 헤더에 넣어 API를 호출하는 혼동 공격(Token Confusion)을 차단할 수 있습니다.

컨트롤러에서 `@AuthenticationPrincipal`로 바로 주입받을 수 있는 가벼운 Principal 레코드를 정의합니다.

```java
package com.example.shop.auth.jwt;

import org.springframework.security.core.GrantedAuthority;

import java.util.Collection;

public record AuthPrincipal(
        Long userId,
        String email,
        Collection<? extends GrantedAuthority> authorities
) {
}
```

---

## 12.4 `OncePerRequestFilter` 기반 JWT 필터 구현

Spring Security 필터 체인에서 포워드(forward)나 에러 디스패치가 발생해도 요청당 **단 한 번만** 실행되도록 `OncePerRequestFilter`를 상속합니다.

```java
package com.example.shop.auth.jwt;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpHeaders;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContext;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.util.StringUtils;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private static final String BEARER_PREFIX = "Bearer ";

    private final JwtTokenProvider jwtTokenProvider;

    public JwtAuthenticationFilter(JwtTokenProvider jwtTokenProvider) {
        this.jwtTokenProvider = jwtTokenProvider;
    }

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {
        String token = resolveBearerToken(request);

        if (token != null && jwtTokenProvider.validateAccessToken(token)) {
            Authentication authentication = jwtTokenProvider.getAuthentication(token);
            SecurityContext context = SecurityContextHolder.createEmptyContext();
            context.setAuthentication(authentication);
            SecurityContextHolder.setContext(context);
        }

        filterChain.doFilter(request, response);
    }

    private String resolveBearerToken(HttpServletRequest request) {
        String header = request.getHeader(HttpHeaders.AUTHORIZATION);
        if (StringUtils.hasText(header) && header.startsWith(BEARER_PREFIX)) {
            return header.substring(BEARER_PREFIX.length()).trim();
        }
        return null;
    }
}
```

> [!IMPORTANT]
> `JwtAuthenticationFilter`를 `@Component`로 등록하면 Spring Boot가 서블릿 필터에도 자동으로 중복 등록할 수 있습니다. `SecurityConfig` 내부에서 `new JwtAuthenticationFilter(jwtTokenProvider)`로 직접 생성해 `addFilterBefore`로만 추가하는 패턴이 안전합니다.

### 무상태 `SecurityFilterChain` 구성

```java
package com.example.shop.auth.config;

import com.example.shop.auth.jwt.JwtAuthenticationFilter;
import com.example.shop.auth.jwt.JwtProperties;
import com.example.shop.auth.jwt.JwtTokenProvider;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpStatus;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.HttpStatusEntryPoint;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@EnableConfigurationProperties(JwtProperties.class)
public class SecurityConfig {

    @Bean
    public SecurityFilterChain apiFilterChain(
            HttpSecurity http,
            JwtTokenProvider jwtTokenProvider
    ) throws Exception {
        return http
                .csrf(AbstractHttpConfigurer::disable)
                .formLogin(AbstractHttpConfigurer::disable)
                .httpBasic(AbstractHttpConfigurer::disable)
                .sessionManagement(session ->
                        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/auth/login", "/api/auth/reissue", "/api/auth/signup").permitAll()
                        .requestMatchers("/actuator/health").permitAll()
                        .requestMatchers("/api/admin/**").hasRole("ADMIN")
                        .anyRequest().authenticated())
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED))
                        .accessDeniedHandler((req, res, e) -> res.sendError(HttpStatus.FORBIDDEN.value())))
                .addFilterBefore(
                        new JwtAuthenticationFilter(jwtTokenProvider),
                        UsernamePasswordAuthenticationFilter.class)
                .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

---

## 12.5 Refresh Token Rotation 구현

Redis에 사용자별 현재 유효한 Refresh Token의 `jti`를 저장하고, 재발급 요청 시 검증·교체합니다.

```java
package com.example.shop.auth.service;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;

@Service
public class RefreshTokenStore {

    private static final String KEY_PREFIX = "auth:rt:";

    private final StringRedisTemplate redisTemplate;

    public RefreshTokenStore(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public void save(Long userId, String jti, long ttlMs) {
        redisTemplate.opsForValue()
                .set(key(userId), jti, Duration.ofMillis(ttlMs));
    }

    public boolean matches(Long userId, String jti) {
        String stored = redisTemplate.opsForValue().get(key(userId));
        return jti.equals(stored);
    }

    public void revoke(Long userId) {
        redisTemplate.delete(key(userId));
    }

    private String key(Long userId) {
        return KEY_PREFIX + userId;
    }
}
```

로그인·재발급·로그아웃을 담당하는 컨트롤러입니다. Refresh Token은 자바스크립트에서 접근할 수 없도록 **`HttpOnly; Secure; SameSite=Lax`** 쿠키로 내려보냅니다.

```java
package com.example.shop.auth.controller;

import com.example.shop.auth.jwt.JwtTokenProvider;
import com.example.shop.auth.service.RefreshTokenStore;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.JwtException;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseCookie;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.CookieValue;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

import java.time.Duration;
import java.util.List;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private static final String REFRESH_COOKIE_NAME = "refresh_token";

    private final JwtTokenProvider jwtTokenProvider;
    private final RefreshTokenStore refreshTokenStore;

    public AuthController(
            JwtTokenProvider jwtTokenProvider,
            RefreshTokenStore refreshTokenStore
    ) {
        this.jwtTokenProvider = jwtTokenProvider;
        this.refreshTokenStore = refreshTokenStore;
    }

    @PostMapping("/reissue")
    public ResponseEntity<TokenResponse> reissue(
            @CookieValue(name = REFRESH_COOKIE_NAME, required = false) String refreshToken
    ) {
        if (refreshToken == null) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Refresh token is missing");
        }

        Claims claims;
        try {
            claims = jwtTokenProvider.parseClaims(refreshToken);
        } catch (JwtException e) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid refresh token");
        }

        if (!"refresh".equals(claims.get("typ", String.class))) {
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid token type");
        }

        Long userId = Long.valueOf(claims.getSubject());
        String jti = claims.getId();

        if (!refreshTokenStore.matches(userId, jti)) {
            // 탈취된 이전 Refresh Token 재사용 가능성 -> 즉시 폐기
            refreshTokenStore.revoke(userId);
            throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Refresh token reuse detected");
        }

        // 실무에서는 DB에서 최신 사용자 이메일·권한을 다시 조회합니다.
        String email = "user" + userId + "@example.com";
        List<String> roles = List.of("ROLE_USER");

        String newAccess = jwtTokenProvider.createAccessToken(userId, email, roles);
        var newRefresh = jwtTokenProvider.createRefreshToken(userId);
        refreshTokenStore.save(userId, newRefresh.jti(), newRefresh.expirationMs());

        ResponseCookie cookie = ResponseCookie.from(REFRESH_COOKIE_NAME, newRefresh.token())
                .httpOnly(true)
                .secure(true)
                .sameSite("Lax")
                .path("/api/auth")
                .maxAge(Duration.ofMillis(newRefresh.expirationMs()))
                .build();

        return ResponseEntity.ok()
                .header(HttpHeaders.SET_COOKIE, cookie.toString())
                .body(new TokenResponse(newAccess));
    }

    public record TokenResponse(String accessToken) {
    }
}
```

### 동작 확인 (curl 예시)

```bash
curl -i -X POST http://localhost:8080/api/auth/reissue \
  -H "Cookie: refresh_token=eyJhbGciOiJIUzI1NiJ9..."
```

```text
HTTP/1.1 200 OK
Set-Cookie: refresh_token=eyJhbGciOiJIUzI1NiJ9.NEW...; Path=/api/auth; Max-Age=1209600; Secure; HttpOnly; SameSite=Lax
Content-Type: application/json

{"accessToken":"eyJhbGciOiJIUzI1NiJ9.NEW_ACCESS..."}
```

---

## 12.6 Spring OAuth2 Client 소셜 로그인 개요

소셜 로그인(Google, GitHub, Kakao 등)은 **OAuth 2.0 Authorization Code Grant** 흐름을 기반으로 동작합니다. Spring Security의 `spring-boot-starter-oauth2-client`를 추가하면 인가 코드 요청, 토큰 교환, 사용자 정보 조회까지 프레임워크가 자동 처리합니다.

```mermaid
sequenceDiagram
    actor U as 사용자 브라우저
    participant B as Spring Boot 서버
    participant P as OAuth2 제공자 (Google/Kakao)

    U->>B: GET /oauth2/authorization/google
    B-->>U: 302 Redirect (Google 로그인 화면)
    U->>P: 로그인 및 동의
    P-->>U: 302 Redirect (/login/oauth2/code/google?code=AUTH_CODE)
    U->>B: GET /login/oauth2/code/google?code=AUTH_CODE
    B->>P: Access Token 교환 (client_id + client_secret + code)
    P-->>B: Provider Access Token
    B->>P: 사용자 프로필 조회 (UserInfo Endpoint)
    P-->>B: email, name, sub
    B->>B: CustomOAuth2UserService 회원 조회/가입
    B-->>U: OAuth2SuccessHandler (자체 JWT 발급 + 프론트 리다이렉트)
```

### 의존성 및 `application.yml` 설정

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'
}
```

Google은 Spring Security에 기본 `CommonOAuth2Provider`로 등록되어 있어 `client-id`, `client-secret`만 설정하면 됩니다. Kakao처럼 기본 제공되지 않는 프로바이더는 `provider` 블록을 명시합니다.

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope:
              - openid
              - email
              - profile
          kakao:
            client-id: ${KAKAO_CLIENT_ID}
            client-secret: ${KAKAO_CLIENT_SECRET}
            client-authentication-method: client_secret_post
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
            scope:
              - profile_nickname
              - account_email
        provider:
          kakao:
            authorization-uri: https://kauth.kakao.com/oauth/authorize
            token-uri: https://kauth.kakao.com/oauth/token
            user-info-uri: https://kapi.kakao.com/v2/user/me
            user-name-attribute: id
```

### OAuth2 로그인 성공 시 JWT 발급 연동

`SecurityFilterChain`에 `oauth2Login`을 추가하고, 성공 핸들러에서 자체 Access/Refresh Token을 발급해 프론트엔드로 리다이렉트합니다.

```java
http.oauth2Login(oauth2 -> oauth2
        .userInfoEndpoint(userInfo -> userInfo.userService(customOAuth2UserService))
        .successHandler(oAuth2JwtSuccessHandler)
);
```

```java
package com.example.shop.auth.oauth2;

import com.example.shop.auth.jwt.JwtTokenProvider;
import com.example.shop.auth.service.RefreshTokenStore;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpHeaders;
import org.springframework.http.ResponseCookie;
import org.springframework.security.core.Authentication;
import org.springframework.security.oauth2.core.user.OAuth2User;
import org.springframework.security.web.authentication.AuthenticationSuccessHandler;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.time.Duration;
import java.util.List;

@Component
public class OAuth2JwtSuccessHandler implements AuthenticationSuccessHandler {

    private final JwtTokenProvider jwtTokenProvider;
    private final RefreshTokenStore refreshTokenStore;

    public OAuth2JwtSuccessHandler(
            JwtTokenProvider jwtTokenProvider,
            RefreshTokenStore refreshTokenStore
    ) {
        this.jwtTokenProvider = jwtTokenProvider;
        this.refreshTokenStore = refreshTokenStore;
    }

    @Override
    public void onAuthenticationSuccess(
            HttpServletRequest request,
            HttpServletResponse response,
            Authentication authentication
    ) throws IOException {
        OAuth2User oAuth2User = (OAuth2User) authentication.getPrincipal();
        String email = oAuth2User.getAttribute("email");
        // 실무에서는 CustomOAuth2User에 저장한 DB userId를 사용합니다.
        Long userId = 1001L;

        var refresh = jwtTokenProvider.createRefreshToken(userId);
        refreshTokenStore.save(userId, refresh.jti(), refresh.expirationMs());

        ResponseCookie refreshCookie = ResponseCookie.from("refresh_token", refresh.token())
                .httpOnly(true)
                .secure(true)
                .sameSite("Lax")
                .path("/api/auth")
                .maxAge(Duration.ofMillis(refresh.expirationMs()))
                .build();

        response.addHeader(HttpHeaders.SET_COOKIE, refreshCookie.toString());
        // URL 쿼리에 Access Token을 직접 노출하는 대신 프론트엔드 콜백에서 /api/auth/reissue를 호출하게 합니다.
        response.sendRedirect("https://app.example.com/oauth2/callback");
    }
}
```

> [!TIP]
> 소셜 로그인 성공 직후 Access Token을 URL 쿼리 파라미터(`?token=...`)로 넘기면 브라우저 히스토리, 프록시 로그, `Referer` 헤더에 토큰이 유출될 수 있습니다. 위 예시처럼 **HttpOnly Refresh Cookie만 내려주고, 프론트엔드가 콜백 페이지에서 `/api/auth/reissue`로 Access Token을 교환**하는 패턴이 훨씬 안전합니다.

---

## 12.7 흔한 함정과 보안 체크리스트

1. **약한 시크릿 키 / 하드코딩**: 시크릿 키를 Git 저장소에 커밋하지 말고 환경 변수·Vault·AWS Secrets Manager로 주입하세요.
2. **JWT 저장 위치 실수**: `localStorage`는 XSS에 취약합니다. Refresh Token은 반드시 `HttpOnly` + `Secure` + `SameSite` 쿠키로 관리하고, Access Token은 메모리 상태에 두는 것이 권장됩니다.
3. **만료 시간 미검증 또는 너무 긴 Access Token**: Access Token은 15~30분 내외로 짧게 유지하세요.
4. **알고리즘 혼동 공격**: JJWT 0.12+의 `verifyWith(SecretKey)`는 서명 키 타입과 알고리즘을 엄격히 검증하므로 `none` 알고리즘이나 위조 서명을 차단합니다.
5. **멀티 디바이스 로그인 고려**: 위 단순 `auth:rt:{userId}` 키 구조는 단일 기기 로그인만 허용합니다. PC·모바일 동시 로그인을 지원하려면 `auth:rt:{userId}:{deviceId}` 키 구조를 사용하세요.

---

## 요약

- JWT는 서버 세션 없이 요청을 인증할 수 있는 무상태 토큰이지만, Payload는 암호화되지 않으므로 민감 정보를 담아서는 안 됩니다.
- 짧은 수명의 Access Token과 긴 수명의 Refresh Token을 분리하고, **Refresh Token Rotation**으로 재사용 공격을 감지·차단합니다.
- `OncePerRequestFilter`로 Bearer 토큰을 검증해 `SecurityContextHolder`에 `Authentication`을 설정하며, `SessionCreationPolicy.STATELESS`로 세션을 비활성화합니다.
- Spring OAuth2 Client를 활용하면 Google·Kakao 등 소셜 로그인을 손쉽게 연동하고, 자체 JWT 발급 흐름과 결합할 수 있습니다.

## 연습문제

1. `AuthController`에 `POST /api/auth/logout` 엔드포인트를 추가하여 Redis의 Refresh Token을 삭제하고 브라우저의 `refresh_token` 쿠키(`maxAge(0)`)를 만료시키세요.
2. 멀티 디바이스 환경을 지원하도록 `RefreshTokenStore`의 Redis 키를 `auth:rt:{userId}:{deviceId}`로 확장하고, "모든 기기에서 로그아웃" 기능을 설계해 보세요.
3. 만료된 Access Token(`ExpiredJwtException`)과 변조된 토큰(`SignatureException`)을 구분해 각각 다른 에러 코드(`TOKEN_EXPIRED`, `TOKEN_INVALID`)를 JSON으로 반환하도록 `JwtAuthenticationFilter`와 `AuthenticationEntryPoint`를 개선하세요.
4. `CustomOAuth2UserService`를 구현하여 Google과 Kakao의 서로 다른 응답 JSON 구조(`email` vs `kakao_account.email`)를 공통 `OAuthAttributes` DTO로 정규화해 보세요.

---

[◀ 이전: 11장. Spring Security 기초](ch11-SpringSecurity기초.md) | [📖 목차](00-목차.md) | [다음: 13장. Redis 캐싱과 비동기 처리 ▶](ch13-Redis캐싱과비동기처리.md)
