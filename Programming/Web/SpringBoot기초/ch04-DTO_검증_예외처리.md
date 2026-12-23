# 4장. DTO, 검증, 예외 처리

[◀ 이전: 3장. REST 컨트롤러와 요청 처리](ch03-REST컨트롤러와요청처리.md) | [📖 목차](00-목차.md) | [다음: 5장. 설정 관리와 프로파일 ▶](ch05-설정관리와프로파일.md)

---

REST API가 실제 서비스에서 안정적으로 동작하려면 **요청/응답 데이터 계약(DTO)**을 명확히 분리하고, 잘못된 입력을 진입점에서 즉시 차단(**검증**)하며, 발생한 오류를 일관된 규격으로 클라이언트에게 전달(**전역 예외 처리**)해야 합니다.

이 장에서는 Java 21의 `record`를 활용한 불변 DTO 설계, Jakarta Bean Validation 기반의 선언적 검증, 그리고 `@RestControllerAdvice`와 **RFC 9457 `ProblemDetail`**을 이용한 표준화된 예외 처리 아키텍처를 다룹니다.

---

## 4.1 왜 DTO가 필요한가: 엔티티와 API 계약의 분리

초보자가 자주 범하는 실수는 JPA 엔티티(`@Entity`)를 컨트롤러의 요청 바디(`@RequestBody`)나 응답 바디로 직접 노출하는 것입니다. 이는 다음과 같은 심각한 문제를 유발합니다.

- **보안 취약점 (Mass Assignment)**: 요청 바디에 `role: "ADMIN"`이나 `balance: 999999` 같은 필드를 임의로 담아 전송하면 의도치 않게 엔티티 상태가 변경될 수 있습니다.
- **불필요한 정보 노출**: `passwordHash`, 내부 감사 필드, 민감한 개인정보가 응답 JSON에 그대로 실릴 위험이 있습니다.
- **API 계약과 DB 스키마의 강한 결합**: 테이블 컬럼명을 하나만 바꿔도 프론트엔드와 외부 클라이언트가 모두 깨집니다.
- **직렬화 오류**: 양방향 연관관계를 가진 엔티티를 Jackson으로 직렬화하면 무한 재귀(`StackOverflowError`)나 지연 로딩 예외(`LazyInitializationException`)가 발생합니다.

따라서 계층 간 데이터 전달에는 반드시 용도에 맞는 **DTO(Data Transfer Object)**를 사용합니다.

```mermaid
flowchart LR
    C["클라이언트 (JSON)"] -->|"BookCreateRequest (DTO)"| Ctrl["BookController"]
    Ctrl -->|"검증 완료된 값 전달"| Svc["BookService"]
    Svc -->|"Book (Entity)"| Repo["BookRepository"]
    Repo --> DB[("Database")]
    Svc -->|"BookResponse (DTO)"| Ctrl
    Ctrl -->|"JSON 응답"| C
```

---

## 4.2 Java 21 `record`로 불변 DTO 설계하기

Java 16에서 정식 도입되어 Java 21에서 완전히 자리 잡은 **`record`**는 DTO를 작성하기에 가장 이상적인 문법입니다. 생성자, 접근자(getter), `equals()`, `hashCode()`, `toString()`을 컴팩트하게 자동 생성하며 모든 필드가 `private final`인 **불변(Immutable) 객체**를 보장합니다.

### 요청/응답 DTO 예시

`com.example.bookshop.book.dto` 패키지에 도서 생성·수정 요청과 응답 DTO를 정의합니다.

```java
package com.example.bookshop.book.dto;

import com.example.bookshop.book.Book;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.Size;

import java.math.BigDecimal;
import java.time.LocalDate;

public record BookCreateRequest(
        @NotBlank(message = "도서 제목은 필수입니다.")
        @Size(max = 120, message = "도서 제목은 120자 이하여야 합니다.")
        String title,

        @NotBlank(message = "ISBN은 필수입니다.")
        @Pattern(
                regexp = "^(97[89])\\d{10}$",
                message = "ISBN-13 형식(978 또는 979로 시작하는 13자리 숫자)이어야 합니다."
        )
        String isbn,

        @NotNull(message = "가격은 필수입니다.")
        @Positive(message = "가격은 0보다 커야 합니다.")
        BigDecimal price,

        @NotNull(message = "재고 수량은 필수입니다.")
        @Min(value = 0, message = "재고 수량은 0 이상이어야 합니다.")
        Integer stockQuantity,

        LocalDate publishedDate
) {
    // 콤팩트 생성자로 공백 정리(Normalization) 수행
    public BookCreateRequest {
        title = title != null ? title.strip() : null;
        isbn = isbn != null ? isbn.replace("-", "").strip() : null;
    }
}
```

> [!TIP]
> **콤팩트 생성자(Compact Constructor)의 실행 시점**
> Spring MVC의 Jackson 역직렬화가 `BookCreateRequest` 인스턴스를 생성할 때 콤팩트 생성자가 먼저 실행되고, **그 이후에** Bean Validation(`@Valid`)이 수행됩니다. 따라서 하이픈이 포함된 ISBN(`978-89-1234-567-8`)을 콤팩트 생성자에서 미리 정리해 두면 `@Pattern` 검증을 깔끔하게 통과시킬 수 있습니다.

응답 DTO에는 엔티티를 DTO로 변환하는 정적 팩토리 메서드(`from`)를 두어 변환 책임을 한곳에 모으는 패턴이 깔끔합니다.

```java
package com.example.bookshop.book.dto;

import com.example.bookshop.book.Book;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;

public record BookResponse(
        Long id,
        String title,
        String isbn,
        BigDecimal price,
        int stockQuantity,
        LocalDate publishedDate,
        LocalDateTime createdAt
) {
    public static BookResponse from(Book book) {
        return new BookResponse(
                book.getId(),
                book.getTitle(),
                book.getIsbn(),
                book.getPrice(),
                book.getStockQuantity(),
                book.getPublishedDate(),
                book.getCreatedAt()
        );
    }
}
```

### Java `record` vs 일반 클래스 DTO 비교

| 항목 | `record` DTO | 일반 클래스 (`class` / Lombok) |
|---|---|---|
| 불변성 | 기본 `final` 필드, setter 없음 | 별도 설정(`@Getter`, `final`) 필요 |
| 보일러플레이트 | 최소화 | getter/equals/hashCode 등 추가 코드 또는 Lombok 의존 |
| 상속 | 불가 (`java.lang.Record` 암묵적 상속) | 가능 |
| Jackson 호환 | Spring Boot 3.x에서 기본 완벽 지원 | 기본 지원 |
| Bean Validation | 컴포넌트에 선언한 애노테이션 자동 적용 | 필드에 선언 |

---

## 4.3 Jakarta Bean Validation 심화

Spring Boot 3.x는 `javax.validation` 대신 **`jakarta.validation`** 네임스페이스를 사용합니다. 의존성은 다음과 같이 추가합니다.

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
}
```

### 주요 표준 제약 애노테이션

| 애노테이션 | 적용 타입 | 검증 규칙 |
|---|---|---|
| `@NotNull` | 모든 타입 | `null`이 아니어야 함 (빈 문자열 `""`은 허용) |
| `@NotEmpty` | String, Collection, Map, Array | `null`과 길이/크기 `0`을 허용하지 않음 (공백 `" "`은 허용) |
| `@NotBlank` | String | `null`, `""`, 공백 문자열(`"   "`) 모두 허용하지 않음 |
| `@Size(min, max)` | String, Collection, Map, Array | 길이/크기 범위 검증 |
| `@Min` / `@Max` | 정수, BigDecimal 등 | 최솟값/최댓값 검증 |
| `@Positive` / `@PositiveOrZero` | 숫자 | 양수(`> 0`) / 0 이상(`>= 0`) 검증 |
| `@Email` | String | 이메일 형식 검증 |
| `@Pattern(regexp)` | String | 정규표현식 매칭 |
| `@Past` / `@Future` | 날짜/시간 타입 | 과거 / 미래 시점 검증 |

### 중첩 객체(Nested Object)와 컬렉션 검증

요청 DTO 안에 또 다른 DTO나 리스트가 포함되어 있다면 **`@Valid`를 중첩 필드에 반드시 붙여야** 내부 필드까지 검증됩니다.

```java
package com.example.bookshop.order.dto;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.Positive;
import jakarta.validation.constraints.NotNull;

import java.util.List;

public record OrderCreateRequest(
        @NotBlank(message = "배송지 주소는 필수입니다.")
        String shippingAddress,

        @NotEmpty(message = "주문 상품은 최소 1개 이상이어야 합니다.")
        @Valid
        List<OrderItemRequest> items
) {
    public record OrderItemRequest(
            @NotNull(message = "도서 ID는 필수입니다.")
            Long bookId,

            @NotNull(message = "주문 수량은 필수입니다.")
            @Positive(message = "주문 수량은 1개 이상이어야 합니다.")
            Integer quantity
    ) {}
}
```

### 컨트롤러에서의 `@Valid`와 `@Validated`

컨트롤러 메서드 파라미터에 `@Valid`를 선언하면 요청 바디 검증 실패 시 `MethodArgumentNotValidException`이 발생합니다. 경로 변수(`@PathVariable`)나 쿼리 파라미터(`@RequestParam`)를 직접 검증할 때는 클래스 레벨에 `@Validated`를 선언합니다.

```java
package com.example.bookshop.book;

import com.example.bookshop.book.dto.BookCreateRequest;
import com.example.bookshop.book.dto.BookResponse;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Positive;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/books")
@Validated
public class BookController {

    private final BookService bookService;

    public BookController(BookService bookService) {
        this.bookService = bookService;
    }

    @PostMapping
    public ResponseEntity<BookResponse> create(@Valid @RequestBody BookCreateRequest request) {
        BookResponse created = bookService.createBook(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @GetMapping("/{bookId}")
    public BookResponse getById(@PathVariable @Positive(message = "도서 ID는 양수여야 합니다.") Long bookId) {
        return bookService.getBook(bookId);
    }
}
```

> [!WARNING]
> **검증 실패 시 발생하는 예외 타입 차이**
> - `@RequestBody` + `@Valid` 실패 → `MethodArgumentNotValidException`
> - `@PathVariable` / `@RequestParam` + `@Validated` 실패 → `ConstraintViolationException` (Spring Boot 3.2+ 메서드 검증 모드에서는 `HandlerMethodValidationException`이 발생할 수 있음)
> 전역 예외 처리기에서 이 예외들을 모두 일관된 응답 형식으로 변환해야 합니다.

### 커스텀 검증 애노테이션 만들기

표준 애노테이션으로 표현하기 어려운 도메인 규칙(예: ISBN 체크섬 검증, 허용된 할인 코드 형식 등)은 커스텀 애노테이션과 `ConstraintValidator`로 분리할 수 있습니다.

```java
package com.example.bookshop.common.validation;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.*;

@Documented
@Constraint(validatedBy = Isbn13Validator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidIsbn13 {
    String message() default "유효하지 않은 ISBN-13 체크섬입니다.";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
package com.example.bookshop.common.validation;

import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class Isbn13Validator implements ConstraintValidator<ValidIsbn13, String> {

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        // null이나 빈 값은 @NotBlank에 위임하여 책임 분리
        if (value == null || value.isBlank()) {
            return true;
        }
        String digits = value.replace("-", "").strip();
        if (!digits.matches("\\d{13}")) {
            return false;
        }
        int sum = 0;
        for (int i = 0; i < 12; i++) {
            int digit = digits.charAt(i) - '0';
            sum += (i % 2 == 0) ? digit : digit * 3;
        }
        int checkDigit = (10 - (sum % 10)) % 10;
        return checkDigit == (digits.charAt(12) - '0');
    }
}
```

### 검증 그룹(`groups`) 활용 주의사항

등록(`Create`)과 수정(`Update`)에 동일한 DTO를 쓰고 `groups`로 분기하는 방법도 있지만, 실무에서는 **`BookCreateRequest`와 `BookUpdateRequest`처럼 별도 `record` DTO로 분리하는 것이 훨씬 명확하고 유지보수하기 좋습니다.** `groups`는 필드 간 결합도를 높이고 OpenAPI 문서 자동 생성을 복잡하게 만듭니다.

---

## 4.4 도메인 예외 계층 설계

비즈니스 로직에서 예외를 던질 때는 `IllegalArgumentException`이나 `RuntimeException`을 그대로 던지기보다, **에러 코드와 HTTP 상태 매핑 정보를 담은 명시적인 예외 계층**을 설계하는 것이 좋습니다.

```java
package com.example.bookshop.common.error;

import org.springframework.http.HttpStatus;

public enum ErrorCode {
    INVALID_INPUT(HttpStatus.BAD_REQUEST, "COMMON_400", "입력값이 올바르지 않습니다."),
    BOOK_NOT_FOUND(HttpStatus.NOT_FOUND, "BOOK_404", "도서를 찾을 수 없습니다."),
    DUPLICATE_ISBN(HttpStatus.CONFLICT, "BOOK_409", "이미 등록된 ISBN입니다."),
    OUT_OF_STOCK(HttpStatus.CONFLICT, "ORDER_409", "재고가 부족합니다."),
    INTERNAL_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "COMMON_500", "서버 내부 오류가 발생했습니다.");

    private final HttpStatus status;
    private final String code;
    private final String defaultMessage;

    ErrorCode(HttpStatus status, String code, String defaultMessage) {
        this.status = status;
        this.code = code;
        this.defaultMessage = defaultMessage;
    }

    public HttpStatus status() {
        return status;
    }

    public String code() {
        return code;
    }

    public String defaultMessage() {
        return defaultMessage;
    }
}
```

```java
package com.example.bookshop.common.error;

public class BusinessException extends RuntimeException {

    private final ErrorCode errorCode;

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.defaultMessage());
        this.errorCode = errorCode;
    }

    public BusinessException(ErrorCode errorCode, String detailMessage) {
        super(detailMessage);
        this.errorCode = errorCode;
    }

    public ErrorCode getErrorCode() {
        return errorCode;
    }
}
```

서비스 계층에서는 다음과 같이 간결하게 예외를 발생시킵니다.

```java
if (bookRepository.existsByIsbn(request.isbn())) {
    throw new BusinessException(ErrorCode.DUPLICATE_ISBN,
            "ISBN " + request.isbn() + " 은(는) 이미 등록되어 있습니다.");
}
```

---

## 4.5 RFC 9457 `ProblemDetail`과 `@RestControllerAdvice`

Spring Framework 6 / Spring Boot 3.x는 HTTP API 오류 응답의 국제 표준인 **RFC 9457 (Problem Details for HTTP APIs, 기존 RFC 7807을 대체·개정)**을 `org.springframework.http.ProblemDetail` 클래스로 기본 지원합니다.

### RFC 9457 표준 필드

`Content-Type: application/problem+json` 헤더와 함께 아래 표준 필드를 반환합니다.

- `type`: 오류 유형을 식별하는 URI (기본값 `about:blank`)
- `title`: 오류 유형에 대한 짧은 요약 문구
- `status`: HTTP 상태 코드
- `detail`: 현재 발생한 오류의 구체적인 설명
- `instance`: 오류가 발생한 요청 URI
- 그 외 확장 속성(`code`, `errors`, `traceId` 등)을 `setProperty(...)`로 자유롭게 추가 가능

`application.yml`에서 기본 활성화를 켤 수도 있습니다.

```yaml
spring:
  mvc:
    problemdetails:
      enabled: true
```

### 전역 예외 처리기 구현 (`@RestControllerAdvice`)

```java
package com.example.bookshop.common.error;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.validation.ConstraintViolationException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

import java.net.URI;
import java.time.Instant;
import java.util.List;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(BusinessException.class)
    public ProblemDetail handleBusinessException(BusinessException ex, HttpServletRequest request) {
        ErrorCode errorCode = ex.getErrorCode();
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(errorCode.status(), ex.getMessage());
        problem.setType(URI.create("https://api.bookshop.example/errors/" + errorCode.code().toLowerCase()));
        problem.setTitle(errorCode.status().getReasonPhrase());
        problem.setInstance(URI.create(request.getRequestURI()));
        problem.setProperty("code", errorCode.code());
        problem.setProperty("timestamp", Instant.now());
        return problem;
    }

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request
    ) {
        List<Map<String, String>> fieldErrors = ex.getBindingResult().getFieldErrors().stream()
                .map(error -> Map.of(
                        "field", error.getField(),
                        "rejectedValue", String.valueOf(error.getRejectedValue()),
                        "message", error.getDefaultMessage() != null ? error.getDefaultMessage() : "잘못된 값입니다."
                ))
                .toList();

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST,
                "요청 바디 검증에 실패했습니다."
        );
        problem.setType(URI.create("https://api.bookshop.example/errors/invalid-input"));
        problem.setTitle("Bad Request");
        problem.setProperty("code", ErrorCode.INVALID_INPUT.code());
        problem.setProperty("errors", fieldErrors);
        problem.setProperty("timestamp", Instant.now());

        return handleExceptionInternal(ex, problem, headers, HttpStatus.BAD_REQUEST, request);
    }

    @ExceptionHandler(ConstraintViolationException.class)
    public ProblemDetail handleConstraintViolation(
            ConstraintViolationException ex,
            HttpServletRequest request
    ) {
        List<Map<String, String>> violations = ex.getConstraintViolations().stream()
                .map(v -> Map.of(
                        "field", v.getPropertyPath().toString(),
                        "message", v.getMessage()
                ))
                .toList();

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.BAD_REQUEST,
                "요청 파라미터 검증에 실패했습니다."
        );
        problem.setType(URI.create("https://api.bookshop.example/errors/invalid-parameter"));
        problem.setTitle("Bad Request");
        problem.setInstance(URI.create(request.getRequestURI()));
        problem.setProperty("code", ErrorCode.INVALID_INPUT.code());
        problem.setProperty("errors", violations);
        problem.setProperty("timestamp", Instant.now());
        return problem;
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleUnexpected(Exception ex, HttpServletRequest request) {
        log.error("처리되지 않은 예외 발생: uri={}", request.getRequestURI(), ex);

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
                HttpStatus.INTERNAL_SERVER_ERROR,
                ErrorCode.INTERNAL_ERROR.defaultMessage()
        );
        problem.setType(URI.create("https://api.bookshop.example/errors/internal-error"));
        problem.setTitle("Internal Server Error");
        problem.setInstance(URI.create(request.getRequestURI()));
        problem.setProperty("code", ErrorCode.INTERNAL_ERROR.code());
        problem.setProperty("timestamp", Instant.now());
        return problem;
    }
}
```

### 실제 HTTP 응답 예시

잘못된 도서 등록 요청을 보냈을 때의 `curl` 테스트와 응답입니다.

```bash
curl -i -X POST http://localhost:8080/api/v1/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "   ",
    "isbn": "12345",
    "price": -5000,
    "stockQuantity": -1
  }'
```

```json
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://api.bookshop.example/errors/invalid-input",
  "title": "Bad Request",
  "status": 400,
  "detail": "요청 바디 검증에 실패했습니다.",
  "instance": "/api/v1/books",
  "code": "COMMON_400",
  "errors": [
    {
      "field": "title",
      "rejectedValue": "",
      "message": "도서 제목은 필수입니다."
    },
    {
      "field": "isbn",
      "rejectedValue": "12345",
      "message": "ISBN-13 형식(978 또는 979로 시작하는 13자리 숫자)이어야 합니다."
    },
    {
      "field": "price",
      "rejectedValue": "-5000",
      "message": "가격은 0보다 커야 합니다."
    },
    {
      "field": "stockQuantity",
      "rejectedValue": "-1",
      "message": "재고 수량은 0 이상이어야 합니다."
    }
  ],
  "timestamp": "2026-04-12T05:12:34.123456Z"
}
```

---

## 4.6 자주 하는 실수와 모범 사례

1. **예외 삼키기 금지**: `catch (Exception e) { return null; }`처럼 예외를 무시하면 장애 원인이 사라집니다. 복구할 수 없다면 상위 계층으로 전파해 전역 예외 처리기에서 로깅 및 변환합니다.
2. **내부 스택 트레이스 노출 금지**: 운영 환경에서는 `ex.getMessage()`에 SQL 문장이나 테이블명이 섞일 수 있으므로, 예상치 못한 `500` 에러는 반드시 고정된 일반 메시지만 클라이언트에 반환하고 상세 내용은 서버 로그에만 남깁니다.
3. **4xx와 5xx 로그 레벨 분리**: `BusinessException`(대부분 4xx)은 클라이언트 오류이므로 `WARN` 또는 `INFO`로 기록하고, `5xx` 시스템 오류만 `ERROR`로 기록해야 알림 피로를 줄일 수 있습니다.
4. **`ResponseEntityExceptionHandler` 상속 시 충돌 주의**: 이미 `handleMethodArgumentNotValid`를 내부적으로 처리하므로 `@ExceptionHandler(MethodArgumentNotValidException.class)`를 별도로 선언하면 기동 시 `Ambiguous @ExceptionHandler method` 오류가 발생합니다. 반드시 메서드를 **`@Override`** 해야 합니다.
5. **요청 검증 vs 비즈니스 검증 구분**: "가격은 양수여야 한다" 같은 형식 검증은 Bean Validation으로 처리하고, "이미 존재하는 ISBN인가?", "재고가 충분한가?" 같은 상태 의존 검증은 서비스 계층에서 수행합니다.

---

## 요약

- API 계약과 도메인 엔티티를 분리하기 위해 **Java 21 `record` 기반의 불변 DTO**를 사용합니다.
- **콤팩트 생성자**로 공백 제거 등 입력 정규화를 처리하면 검증 로직이 깔끔해집니다.
- `jakarta.validation` 애노테이션과 `@Valid` / `@Validated`로 컨트롤러 진입점에서 잘못된 입력을 차단하며, 중첩 DTO/리스트에는 반드시 `@Valid`를 추가합니다.
- `ErrorCode` + `BusinessException` 계층을 설계하고, `@RestControllerAdvice`에서 **RFC 9457 `ProblemDetail`** 표준 형식으로 모든 예외를 일관되게 응답합니다.

---

## 연습문제

1. 도서 수정 API용 `BookUpdateRequest` `record`를 작성하세요. `title`(선택, null이 아닐 경우 최대 120자), `price`(필수, 양수), `stockQuantity`(필수, 0 이상) 검증 조건을 적용해 보세요.
2. `OrderCreateRequest`처럼 중첩 리스트(`List<OrderItemRequest>`)를 포함하는 DTO에서 `items`의 2번째 요소의 `quantity`가 `0`일 때, 응답의 `errors` 배열에 어떤 `field` 경로(`items[1].quantity`)가 출력되는지 `curl`로 확인해 보세요.
3. `ValidIsbn13` 커스텀 애노테이션을 `BookCreateRequest`의 `isbn` 필드에 적용하고, 유효하지 않은 체크섬(예: `9788966263150`)을 보냈을 때 `400 Bad Request`와 `application/problem+json` 응답이 반환되는지 검증하세요.
4. `GlobalExceptionHandler`에 `DataIntegrityViolationException`(DB 유니크 제약 위반 등) 핸들러를 추가하여 `409 Conflict` `ProblemDetail`로 변환하고, 실제 DB 제약 메시지가 클라이언트에 노출되지 않도록 처리해 보세요.

---

[◀ 이전: 3장. REST 컨트롤러와 요청 처리](ch03-REST컨트롤러와요청처리.md) | [📖 목차](00-목차.md) | [다음: 5장. 설정 관리와 프로파일 ▶](ch05-설정관리와프로파일.md)
