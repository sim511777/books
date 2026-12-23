# 6장. Spring Data JPA 기초

[◀ 이전: 5장. 설정 관리와 프로파일](ch05-설정관리와프로파일.md) | [📖 목차](00-목차.md) | [다음: 7장. 연관관계와 영속성 컨텍스트 ▶](ch07-연관관계와영속성컨텍스트.md)

---

관계형 데이터베이스를 다룰 때 반복적인 SQL(CRUD)과 결과 매핑 코드를 직접 작성하는 대신, 객체 지향적으로 도메인을 모델링하고 데이터 접근을 추상화하는 기술이 **JPA(Jakarta Persistence)**와 **Spring Data JPA**입니다.

이 장에서는 `@Entity` 매핑 설계 원칙, `JpaRepository`의 기본 제공 기능, 메서드 이름 기반 **파생 쿼리(Derived Query)**, **JPQL** 작성법, **`Pageable` 페이징/정렬**, 그리고 생성/수정 시각을 자동 기록하는 **JPA Auditing**까지 실무 필수 패턴을 익힙니다.

---

## 6.1 ORM과 Spring Data JPA 아키텍처

계층 구조를 이해하면 문제가 발생했을 때 원인을 빠르게 추적할 수 있습니다.

```mermaid
flowchart TB
    Svc["Service 계층 (@Transactional)"] --> Repo["Spring Data JPA (BookRepository 인터페이스)"]
    Repo --> JPA["JPA 표준 API (EntityManager)"]
    JPA --> Hib["Hibernate (ORM 구현체)"]
    Hib --> JDBC["JDBC / HikariCP 커넥션 풀"]
    JDBC --> DB[("PostgreSQL / H2 / MySQL")]
```

- **Spring Data JPA**: `JpaRepository` 인터페이스를 정의하면 런타임에 프록시 구현체를 자동 생성합니다.
- **JPA (`jakarta.persistence`)**: 자바 ORM 표준 명세입니다.
- **Hibernate**: Spring Boot가 기본 채택한 JPA 구현체로, 객체 변경을 감지해 SQL을 생성하고 실행합니다.

### 의존성 추가

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    runtimeOnly 'com.h2database:h2'            // 로컬/테스트용
    runtimeOnly 'org.postgresql:postgresql'    // 운영용
}
```

---

## 6.2 `@Entity` 매핑 기본 원칙

온라인 서점의 핵심 엔티티인 `Book`을 작성하면서 실무에서 지키는 엔티티 설계 원칙을 살펴봅니다.

```java
package com.example.bookshop.book;

import com.example.bookshop.common.jpa.BaseTimeEntity;
import jakarta.persistence.*;

import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
@Table(
        name = "books",
        indexes = {
                @Index(name = "idx_books_status_price", columnList = "status, price")
        },
        uniqueConstraints = {
                @UniqueConstraint(name = "uk_books_isbn", columnNames = "isbn")
        }
)
public class Book extends BaseTimeEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 120)
    private String title;

    @Column(nullable = false, length = 13, unique = true)
    private String isbn;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal price;

    @Column(name = "stock_quantity", nullable = false)
    private int stockQuantity;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private BookStatus status;

    @Column(name = "published_date")
    private LocalDate publishedDate;

    // JPA 프록시 생성을 위한 protected 기본 생성자
    protected Book() {
    }

    public Book(String title, String isbn, BigDecimal price, int stockQuantity, LocalDate publishedDate) {
        this.title = title;
        this.isbn = isbn;
        this.price = price;
        this.stockQuantity = stockQuantity;
        this.status = stockQuantity > 0 ? BookStatus.ON_SALE : BookStatus.OUT_OF_STOCK;
        this.publishedDate = publishedDate;
    }

    // 도메인 비즈니스 메서드 (setter 대신 의도를 드러내는 메서드)
    public void changePrice(BigDecimal newPrice) {
        if (newPrice == null || newPrice.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("가격은 0보다 커야 합니다.");
        }
        this.price = newPrice;
    }

    public void decreaseStock(int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("차감 수량은 양수여야 합니다.");
        }
        if (this.stockQuantity < quantity) {
            throw new IllegalStateException("재고가 부족합니다. 현재 재고: " + this.stockQuantity);
        }
        this.stockQuantity -= quantity;
        if (this.stockQuantity == 0) {
            this.status = BookStatus.OUT_OF_STOCK;
        }
    }

    public void updateInfo(String title, BigDecimal price, int stockQuantity) {
        if (title != null && !title.isBlank()) {
            this.title = title.strip();
        }
        changePrice(price);
        this.stockQuantity = stockQuantity;
        this.status = stockQuantity > 0 ? BookStatus.ON_SALE : BookStatus.OUT_OF_STOCK;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public String getIsbn() { return isbn; }
    public BigDecimal getPrice() { return price; }
    public int getStockQuantity() { return stockQuantity; }
    public BookStatus getStatus() { return status; }
    public LocalDate getPublishedDate() { return publishedDate; }
}
```

```java
package com.example.bookshop.book;

public enum BookStatus {
    ON_SALE,
    OUT_OF_STOCK,
    DISCONTINUED
}
```

### 꼭 지켜야 할 엔티티 설계 체크리스트

1. **기본 생성자는 `protected`**: JPA(Hibernate)가 리플렉션과 프록시를 생성할 때 필요합니다. `private`으로 막으면 지연 로딩 프록시를 만들 수 없고, `public`으로 열어두면 불완전한 객체 생성을 허용하게 됩니다.
2. **무분별한 setter 금지**: `@Setter` 대신 `decreaseStock()`, `changePrice()`처럼 **도메인 행위와 불변식 검증**을 담은 메서드를 제공합니다.
3. **`@Enumerated(EnumType.STRING)` 필수**: 기본값 `ORDINAL`은 enum 상수 순서가 바뀌거나 중간에 값이 추가되면 기존 DB 데이터가 엉망이 됩니다.
4. **금액은 `BigDecimal`**: `double`/`float`는 부동소수점 오차가 발생하므로 결제/가격 컬럼에는 `BigDecimal`과 `precision`/`scale`을 지정합니다.
5. **테이블/컬럼 네이밍**: `Book` 엔티티의 테이블명을 명시적으로 `books`로 지정하면 SQL 예약어 충돌을 피하고 DB 관례(`snake_case`, 복수형)와 깔끔하게 맞출 수 있습니다.

---

## 6.3 JPA Auditing: 생성·수정 시각 자동 관리

거의 모든 테이블에는 `created_at`, `updated_at` 같은 감사(Audit) 컬럼이 필요합니다. `@MappedSuperclass`와 Spring Data JPA의 Auditing 기능을 결합하면 엔티티마다 중복 코드를 작성하지 않아도 됩니다.

### 1. Auditing 활성화 설정

메인 클래스에 직접 `@EnableJpaAuditing`을 붙이면 슬라이스 테스트(`@WebMvcTest`)에서 JPA 빈이 없어 실패할 수 있으므로, **별도 `@Configuration` 클래스**로 분리하는 것이 모범 사례입니다.

```java
package com.example.bookshop.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@Configuration
@EnableJpaAuditing
public class JpaAuditingConfig {
}
```

### 2. 공통 부모 클래스 `BaseTimeEntity`

```java
package com.example.bookshop.common.jpa;

import jakarta.persistence.Column;
import jakarta.persistence.EntityListeners;
import jakarta.persistence.MappedSuperclass;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.LocalDateTime;

@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseTimeEntity {

    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }
}
```

이제 `BaseTimeEntity`를 상속한 모든 엔티티(`Book`, `Member`, `Order` 등)는 `INSERT` 시 `created_at`, `updated_at`이, `UPDATE` 시 `updated_at`이 자동으로 채워집니다.

---

## 6.4 `JpaRepository`, 파생 쿼리, JPQL

`JpaRepository<엔티티타입, ID타입>`을 상속하는 인터페이스만 선언하면 `save`, `findById`, `findAll`, `deleteById`, `existsById`, `count` 등 기본 메서드를 바로 사용할 수 있습니다.

```java
package com.example.bookshop.book;

import com.example.bookshop.book.dto.BookSummaryProjection;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

public interface BookRepository extends JpaRepository<Book, Long> {

    // 1. 파생 쿼리 메서드 (Derived Query Methods)
    Optional<Book> findByIsbn(String isbn);

    boolean existsByIsbn(String isbn);

    List<Book> findByStatusOrderByPublishedDateDesc(BookStatus status);

    Page<Book> findByTitleContainingIgnoreCase(String keyword, Pageable pageable);

    // 2. JPQL (객체 대상 쿼리)
    @Query("""
            SELECT b
            FROM Book b
            WHERE b.status = :status
              AND b.price BETWEEN :minPrice AND :maxPrice
            """)
    Page<Book> searchByStatusAndPriceRange(
            @Param("status") BookStatus status,
            @Param("minPrice") BigDecimal minPrice,
            @Param("maxPrice") BigDecimal maxPrice,
            Pageable pageable
    );

    // 3. DTO 직접 프로젝션 (조회 전용 최적화)
    @Query("""
            SELECT new com.example.bookshop.book.dto.BookSummaryProjection(
                b.id, b.title, b.price, b.status
            )
            FROM Book b
            WHERE b.status = :status
            """)
    List<BookSummaryProjection> findSummariesByStatus(@Param("status") BookStatus status);

    // 4. 벌크 UPDATE (@Modifying 필수)
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("""
            UPDATE Book b
            SET b.status = :newStatus
            WHERE b.stockQuantity = 0
              AND b.status = :currentStatus
            """)
    int markOutOfStockBooks(
            @Param("currentStatus") BookStatus currentStatus,
            @Param("newStatus") BookStatus newStatus
    );
}
```

```java
package com.example.bookshop.book.dto;

import com.example.bookshop.book.BookStatus;
import java.math.BigDecimal;

public record BookSummaryProjection(
        Long id,
        String title,
        BigDecimal price,
        BookStatus status
) {}
```

### 파생 쿼리 vs JPQL 사용 기준

- 조건이 1~2개로 단순하면 **파생 쿼리 메서드**(`findByIsbn`, `existsByIsbn`)가 직관적입니다.
- 조건이 3개 이상이 되어 메서드 이름이 `findByStatusAndTitleContainingIgnoreCaseAndPriceGreaterThanEqualOrderByCreatedAtDesc`처럼 길어지면 **`@Query`(JPQL)**로 작성하세요.
- 조건 자체가 선택적으로 붙는 복잡한 검색(예: 키워드·카테고리·가격 범위·출간일 조합)은 다음 장 이후에 다룰 **QueryDSL**이 훨씬 유리합니다.

> [!WARNING]
> **벌크 연산(`@Modifying`)과 영속성 컨텍스트 불일치**
> JPQL `UPDATE`/`DELETE` 벌크 쿼리는 영속성 컨텍스트를 거치지 않고 DB에 직접 SQL을 실행합니다. `clearAutomatically = true`를 빠뜨리면 같은 트랜잭션 안에서 이미 조회해 둔 엔티티가 과거 값을 그대로 들고 있어 버그가 발생합니다.

---

## 6.5 `Pageable`을 활용한 페이징과 정렬

대량 데이터를 한 번에 `findAll()`로 가져오면 메모리 부족(OOM)과 DB 부하를 일으킵니다. Spring Data JPA는 **`Pageable`**과 **`Page<T>`**로 표준 페이징을 제공합니다.

### 서비스 계층 예시

```java
package com.example.bookshop.book;

import com.example.bookshop.book.dto.BookCreateRequest;
import com.example.bookshop.book.dto.BookResponse;
import com.example.bookshop.common.error.BusinessException;
import com.example.bookshop.common.error.ErrorCode;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional(readOnly = true)
public class BookService {

    private final BookRepository bookRepository;

    public BookService(BookRepository bookRepository) {
        this.bookRepository = bookRepository;
    }

    @Transactional
    public BookResponse createBook(BookCreateRequest request) {
        if (bookRepository.existsByIsbn(request.isbn())) {
            throw new BusinessException(ErrorCode.DUPLICATE_ISBN,
                    "이미 등록된 ISBN입니다: " + request.isbn());
        }
        Book book = new Book(
                request.title(),
                request.isbn(),
                request.price(),
                request.stockQuantity(),
                request.publishedDate()
        );
        Book saved = bookRepository.save(book);
        return BookResponse.from(saved);
    }

    public BookResponse getBook(Long bookId) {
        Book book = bookRepository.findById(bookId)
                .orElseThrow(() -> new BusinessException(ErrorCode.BOOK_NOT_FOUND));
        return BookResponse.from(book);
    }

    public Page<BookResponse> searchBooks(String keyword, Pageable pageable) {
        Page<Book> result = (keyword == null || keyword.isBlank())
                ? bookRepository.findAll(pageable)
                : bookRepository.findByTitleContainingIgnoreCase(keyword.strip(), pageable);
        return result.map(BookResponse::from);
    }
}
```

### 컨트롤러에서 `Pageable` 받기

```java
@GetMapping
public Page<BookResponse> search(
        @RequestParam(required = false) String keyword,
        @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable
) {
    return bookService.searchBooks(keyword, pageable);
}
```

클라이언트는 다음과 같이 쿼리 파라미터로 페이징과 정렬을 요청할 수 있습니다.

```bash
curl "http://localhost:8080/api/v1/books?keyword=Spring&page=0&size=10&sort=price,asc"
```

응답 JSON 예시:

```json
{
  "content": [
    {
      "id": 3,
      "title": "Spring Boot 실무 가이드",
      "isbn": "9788912345678",
      "price": 32000.00,
      "stockQuantity": 15,
      "publishedDate": "2026-02-10",
      "createdAt": "2026-04-12T10:15:30"
    }
  ],
  "pageable": {
    "pageNumber": 0,
    "pageSize": 10,
    "sort": { "sorted": true, "unsorted": false, "empty": false }
  },
  "totalElements": 1,
  "totalPages": 1,
  "size": 10,
  "number": 0,
  "first": true,
  "last": true
}
```

> [!TIP]
> **Spring Data의 `Page` vs `Slice`**
> - `Page<T>`: 전체 건수를 구하기 위해 추가 `COUNT(*)` 쿼리를 실행합니다. 일반 게시판처럼 총 페이지 번호가 필요할 때 사용합니다.
> - `Slice<T>`: 요청한 `size + 1`개만 조회해 `hasNext()` 여부만 계산합니다. 무한 스크롤(모바일 피드)처럼 총 건수가 필요 없을 때 `COUNT` 비용을 아낄 수 있습니다.

---

## 6.6 자주 하는 실수와 모범 사례

1. **클래스 레벨 `@Transactional(readOnly = true)`**: 조회 메서드에서 더티 체킹을 생략해 메모리·CPU를 절약하고, 쓰기/읽기 DB 복제 환경에서 읽기 전용 DB로 라우팅할 수 있는 기반이 됩니다. 쓰기 메서드에만 `@Transactional`을 붙입니다.
2. **생성자/빌더에서 `LocalDateTime.now()` 직접 호출 금지**: Auditing(`@CreatedDate`, `@LastModifiedDate`)을 사용하면 모든 엔티티의 타임스탬프가 일관되게 관리됩니다.
3. **`@Query` 오타 검증**: JPQL 문자열의 오타는 실행 시점이 아닌 **애플리케이션 기동 시점**에 Hibernate가 파싱 검증을 수행하므로 빠르게 발견됩니다.
4. **페이지 `size` 상한 제한**: 클라이언트가 `?size=1000000`을 요청하지 못하도록 `application.yml`에 `spring.data.web.pageable.max-page-size: 100`을 설정하는 것이 안전합니다.

---

## 요약

- `@Entity`는 `protected` 기본 생성자, `@Enumerated(EnumType.STRING)`, `BigDecimal` 금액 타입, setter 대신 의도를 담은 도메인 메서드로 설계합니다.
- `@MappedSuperclass` + `@EnableJpaAuditing`(별도 설정 클래스 분리)으로 `created_at` / `updated_at`을 자동 관리합니다.
- 단순 조회는 파생 쿼리 메서드, 다중 조건은 JPQL, 대량 수정은 `@Modifying(clearAutomatically = true)`를 사용합니다.
- 목록 조회는 반드시 `Pageable`을 적용해 `Page<T>` 또는 `Slice<T>`로 반환하고, 최대 페이지 크기를 제한합니다.

---

## 연습문제

1. `Book` 엔티티에 `changePrice(BigDecimal)`와 `discontinue()` 도메인 메서드를 추가하고, 이미 `DISCONTINUED` 상태인 도서의 재고를 차감하려 할 때 예외가 발생하도록 구현해 보세요.
2. `BookRepository`에 `findTop5ByStatusOrderByPublishedDateDesc(BookStatus status)` 파생 쿼리 메서드를 작성해 최근 출간된 판매 중 도서 5권을 조회해 보세요.
3. `@Query`를 사용해 특정 가격 이상(`minPrice`)이면서 재고가 1개 이상인 도서를 `Slice<Book>`으로 반환하는 메서드를 만들고, 실제 실행되는 SQL에 `COUNT(*)` 쿼리가 포함되지 않는지 로그로 확인해 보세요.
4. `application.yml`에 `spring.data.web.pageable.max-page-size: 50`을 설정하고, `curl "http://localhost:8080/api/v1/books?page=0&size=500"` 요청 시 응답의 `size`가 `50`으로 제한되는지 확인하세요.

---

[◀ 이전: 5장. 설정 관리와 프로파일](ch05-설정관리와프로파일.md) | [📖 목차](00-목차.md) | [다음: 7장. 연관관계와 영속성 컨텍스트 ▶](ch07-연관관계와영속성컨텍스트.md)
