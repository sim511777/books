# 8장. QueryDSL과 동적 쿼리

[◀ 이전: 7장. 연관관계와 영속성 컨텍스트](ch07-연관관계와영속성컨텍스트.md) | [📖 목차](00-목차.md) | [다음: 9장. 트랜잭션과 동시성 제어 ▶](ch09-트랜잭션과동시성제어.md)

---

Spring Data JPA의 쿼리 메서드는 단순한 조회에서는 매우 생산적이지만, 검색 조건이 4~5개 이상 붙거나 조건의 유무에 따라 `WHERE` 절이 달라지는 **동적 쿼리(Dynamic Query)** 앞에서는 빠르게 한계에 부딪힌다. JPQL을 문자열로 조립하면 오타를 런타임이 되어서야 발견할 수 있고, `Criteria API`는 지나치게 장황해 유지보수가 어렵다.

이 장에서는 Java 코드로 타입 안전한(Type-safe) JPQL을 작성할 수 있는 **QueryDSL 5.x(Jakarta)** 의 설정부터 `JPAQueryFactory`, `BooleanExpression`을 활용한 동적 쿼리 조합, DTO 프로젝션, 그리고 실무 성능에 직결되는 **페이징 카운트 쿼리 최적화**까지 다룬다.

---

## 8.1 QueryDSL 5.x (Jakarta) 설정

Spring Boot 3.x는 `javax.persistence` 대신 **`jakarta.persistence`** 네임스페이스를 사용한다. 따라서 QueryDSL 의존성에도 반드시 `jakarta` 분류자(classifier)를 명시해야 한다.

### Gradle 설정 (`build.gradle`)

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

    // QueryDSL 5.x (Jakarta)
    implementation 'com.querydsl:querydsl-jpa:5.1.0:jakarta'
    annotationProcessor 'com.querydsl:querydsl-apt:5.1.0:jakarta'
    annotationProcessor 'jakarta.annotation:jakarta.annotation-api'
    annotationProcessor 'jakarta.persistence:jakarta.persistence-api'
}

// Q-타입 생성 경로 지정 (선택: IDE 인식 개선)
def querydslDir = layout.buildDirectory.dir("generated/querydsl")

sourceSets {
    main.java.srcDirs += [querydslDir]
}

tasks.withType(JavaCompile).configureEach {
    options.generatedSourceOutputDirectory = querydslDir.get().asFile
}

clean {
    delete querydslDir
}
```

> **주의**: `querydsl-apt`에 `:jakarta` 분류자를 빠뜨리면 `javax.persistence.Entity`만 탐색해 Q-클래스가 전혀 생성되지 않는다.

### Q-클래스 생성 확인

```bash
./gradlew compileJava
```

빌드가 성공하면 `build/generated/querydsl` 아래에 `@Entity`가 붙은 도메인 클래스마다 `QProduct`, `QOrder`, `QMember` 같은 메타모델 클래스가 생성된다.

### `JPAQueryFactory` 빈 등록

`JPAQueryFactory`는 `EntityManager`를 통해 JPQL 쿼리를 생성·실행하는 핵심 진입점이다. Spring이 주입하는 `EntityManager`는 트랜잭션 단위로 바인딩되는 프록시 객체이므로, `JPAQueryFactory`를 싱글턴 빈으로 등록해도 스레드 안전하게 사용할 수 있다.

```java
package com.example.shop.global.config;

import com.querydsl.jpa.impl.JPAQueryFactory;
import jakarta.persistence.EntityManager;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@RequiredArgsConstructor
public class QueryDslConfig {

    private final EntityManager entityManager;

    @Bean
    public JPAQueryFactory jpaQueryFactory() {
        return new JPAQueryFactory(entityManager);
    }
}
```

---

## 8.2 기본 문법과 Q-타입 활용

QueryDSL은 SQL/JPQL과 거의 동일한 메서드 체이닝을 제공한다. Q-타입은 static import 해서 간결하게 사용한다.

```java
package com.example.shop.domain.product.repository;

import com.example.shop.domain.product.entity.Product;
import com.example.shop.domain.product.entity.ProductStatus;
import com.querydsl.jpa.impl.JPAQueryFactory;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

import static com.example.shop.domain.product.entity.QProduct.product;

@Repository
@RequiredArgsConstructor
public class ProductQueryRepository {

    private final JPAQueryFactory queryFactory;

    public Optional<Product> findActiveById(Long productId) {
        Product result = queryFactory
            .selectFrom(product)
            .where(
                product.id.eq(productId),
                product.status.eq(ProductStatus.ON_SALE)
            )
            .fetchOne();
        return Optional.ofNullable(result);
    }

    public List<Product> findTopSellingByPriceRange(int minPrice, int maxPrice) {
        return queryFactory
            .selectFrom(product)
            .where(
                product.price.goe(minPrice),
                product.price.loe(maxPrice)
            )
            .orderBy(product.salesCount.desc(), product.id.desc())
            .limit(10)
            .fetch();
    }
}
```

### 주요 조회 메서드 비교

| 메서드 | 반환 타입 | 특징 및 주의점 |
| --- | --- | --- |
| `fetch()` | `List<T>` | 결과가 없으면 빈 리스트 반환 |
| `fetchOne()` | `T` (nullable) | 결과가 2건 이상이면 `NonUniqueResultException` 발생 |
| `fetchFirst()` | `T` (nullable) | 내부적으로 `limit(1).fetchOne()` 실행 |
| `fetchResults()` | `QueryResults<T>` | **Deprecated** (QueryDSL 5.0). 복잡한 쿼리에서 count 쿼리 오류 가능 |
| `fetchCount()` | `long` | **Deprecated** (QueryDSL 5.0). 별도 count 쿼리 작성 권장 |

---

## 8.3 동적 쿼리: `BooleanBuilder` vs `BooleanExpression`

검색 API에서는 키워드, 카테고리, 가격 범위, 판매 상태 등 사용자가 입력한 값만 조건으로 걸어야 한다.

### 검색 조건 DTO

```java
package com.example.shop.domain.product.dto;

import com.example.shop.domain.product.entity.ProductStatus;

public record ProductSearchCondition(
    String keyword,
    String category,
    Integer minPrice,
    Integer maxPrice,
    ProductStatus status
) {
}
```

### 방법 1: `BooleanBuilder`

조건을 `if` 문으로 누적하는 방식이다. 직관적이지만 조건이 많아지면 한 메서드에 로직이 길게 뭉쳐 가독성이 떨어진다.

```java
public List<Product> searchWithBuilder(ProductSearchCondition cond) {
    BooleanBuilder builder = new BooleanBuilder();

    if (StringUtils.hasText(cond.keyword())) {
        builder.and(product.name.containsIgnoreCase(cond.keyword()));
    }
    if (StringUtils.hasText(cond.category())) {
        builder.and(product.category.eq(cond.category()));
    }
    if (cond.minPrice() != null) {
        builder.and(product.price.goe(cond.minPrice()));
    }
    if (cond.maxPrice() != null) {
        builder.and(product.price.loe(cond.maxPrice()));
    }
    if (cond.status() != null) {
        builder.and(product.status.eq(cond.status()));
    }

    return queryFactory
        .selectFrom(product)
        .where(builder)
        .fetch();
}
```

### 방법 2: `BooleanExpression` (실무 권장)

QueryDSL의 `where(...)` 절은 **전달된 `null` 인자를 자동으로 무시**하고, 나머지 조건을 `AND`로 연결한다. 각 조건을 `BooleanExpression` 반환 메서드로 분리하면 쿼리 구조가 한눈에 읽히고, 조건을 다른 쿼리에서 **재사용**하거나 **조합**할 수 있다.

```java
package com.example.shop.domain.product.repository;

import com.example.shop.domain.product.dto.ProductSearchCondition;
import com.example.shop.domain.product.entity.Product;
import com.example.shop.domain.product.entity.ProductStatus;
import com.querydsl.core.types.dsl.BooleanExpression;
import com.querydsl.jpa.impl.JPAQueryFactory;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Repository;
import org.springframework.util.StringUtils;

import java.util.List;

import static com.example.shop.domain.product.entity.QProduct.product;

@Repository
@RequiredArgsConstructor
public class ProductSearchRepository {

    private final JPAQueryFactory queryFactory;

    public List<Product> search(ProductSearchCondition cond) {
        return queryFactory
            .selectFrom(product)
            .where(
                nameContains(cond.keyword()),
                categoryEq(cond.category()),
                priceGoe(cond.minPrice()),
                priceLoe(cond.maxPrice()),
                statusEq(cond.status())
            )
            .orderBy(product.id.desc())
            .fetch();
    }

    private BooleanExpression nameContains(String keyword) {
        return StringUtils.hasText(keyword) ? product.name.containsIgnoreCase(keyword) : null;
    }

    private BooleanExpression categoryEq(String category) {
        return StringUtils.hasText(category) ? product.category.eq(category) : null;
    }

    private BooleanExpression priceGoe(Integer minPrice) {
        return minPrice != null ? product.price.goe(minPrice) : null;
    }

    private BooleanExpression priceLoe(Integer maxPrice) {
        return maxPrice != null ? product.price.loe(maxPrice) : null;
    }

    private BooleanExpression statusEq(ProductStatus status) {
        return status != null ? product.status.eq(status) : null;
    }

    // 조건 조합 예시 (null 방어 필수)
    private BooleanExpression isPurchasable(ProductStatus status, Integer minPrice) {
        BooleanExpression statusCond = statusEq(status);
        BooleanExpression priceCond = priceGoe(minPrice);
        if (statusCond == null) {
            return priceCond;
        }
        return priceCond != null ? statusCond.and(priceCond) : statusCond;
    }
}
```

> **주의**: `BooleanExpression.and(...)`를 호출할 때 앞쪽 표현식이 `null`이면 `NullPointerException`이 발생한다. 조합 메서드를 만들 때는 반드시 null 방어 코드를 작성한다.

---

## 8.4 DTO 프로젝션: 필요한 컬럼만 조회하기

목록 조회 API에서 엔티티 전체를 가져오면 불필요한 컬럼 전송, 영속성 컨텍스트 스냅샷 관리 비용, 그리고 의도치 않은 지연 로딩(N+1) 위험이 생긴다. QueryDSL은 3가지 대표적인 DTO 프로젝션 방식을 제공한다.

### 조회용 DTO

```java
package com.example.shop.domain.product.dto;

import com.querydsl.core.annotations.QueryProjection;

public record ProductSummaryDto(
    Long id,
    String name,
    String category,
    int price,
    String sellerName
) {
    @QueryProjection
    public ProductSummaryDto {
    }
}
```

### 3가지 방식 비교

| 방식 | 동작 원리 | 컴파일 타임 검증 | QueryDSL 의존성 |
| --- | --- | --- | --- |
| `Projections.bean` | 기본 생성자 + Setter 호출 | X (런타임) | 없음 |
| `Projections.fields` | 리플렉션으로 필드에 직접 주입 (이름 일치 필요) | X (런타임) | 없음 |
| `Projections.constructor` | 생성자 파라미터 타입·순서 매칭 | X (런타임) | 없음 |
| `@QueryProjection` | Q-DTO 클래스 생성 후 생성자 직접 호출 | **O (컴파일 타임)** | DTO에 어노테이션 존재 |

```java
// 1) Projections.constructor: DTO를 순수하게 유지하고 싶을 때
public List<ProductSummaryDto> findSummariesByConstructor(ProductSearchCondition cond) {
    return queryFactory
        .select(Projections.constructor(
            ProductSummaryDto.class,
            product.id,
            product.name,
            product.category,
            product.price,
            seller.name
        ))
        .from(product)
        .join(product.seller, seller)
        .where(categoryEq(cond.category()))
        .fetch();
}

// 2) @QueryProjection: 타입·인자 개수 오류를 컴파일 시점에 잡고 싶을 때
public List<ProductSummaryDto> findSummariesByQueryProjection(ProductSearchCondition cond) {
    return queryFactory
        .select(new QProductSummaryDto(
            product.id,
            product.name,
            product.category,
            product.price,
            seller.name
        ))
        .from(product)
        .join(product.seller, seller)
        .where(categoryEq(cond.category()))
        .fetch();
}
```

> **실무 팁**: 아키텍처 계층 분리(Controller/Service가 QueryDSL에 의존하지 않기)를 중시하면 `Projections.constructor`를 사용하고, 쿼리 안정성과 리팩터링 편의성을 최우선으로 두면 `@QueryProjection`을 선택한다.

---

## 8.5 페이징과 카운트 쿼리 최적화

QueryDSL 5.0에서 `fetchResults()`가 deprecated 된 이후, 실무 표준은 **콘텐츠 쿼리와 카운트 쿼리를 명확히 분리**하고 Spring Data의 `PageableExecutionUtils.getPage(...)`를 사용하는 것이다.

### `PageableExecutionUtils`가 해주는 최적화

`PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne)`는 다음 두 경우 **카운트 쿼리 자체를 실행하지 않는다**.

1. 첫 번째 페이지(`offset == 0`)이면서 조회된 데이터 수가 `pageSize`보다 작을 때 → 전체 건수는 `content.size()`로 즉시 확정
2. 마지막 페이지(`offset > 0`)이면서 조회된 데이터 수가 `pageSize`보다 작고 0보다 클 때 → 전체 건수는 `offset + content.size()`로 즉시 확정

### Spring Data JPA 커스텀 리포지토리 통합

```java
package com.example.shop.domain.product.repository;

import com.example.shop.domain.product.dto.ProductSearchCondition;
import com.example.shop.domain.product.dto.ProductSummaryDto;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

public interface ProductRepositoryCustom {
    Page<ProductSummaryDto> searchProducts(ProductSearchCondition cond, Pageable pageable);
}
```

```java
package com.example.shop.domain.product.repository;

import com.example.shop.domain.product.dto.ProductSearchCondition;
import com.example.shop.domain.product.dto.ProductSummaryDto;
import com.example.shop.domain.product.dto.QProductSummaryDto;
import com.querydsl.core.types.Order;
import com.querydsl.core.types.OrderSpecifier;
import com.querydsl.core.types.dsl.BooleanExpression;
import com.querydsl.jpa.impl.JPAQuery;
import com.querydsl.jpa.impl.JPAQueryFactory;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.data.support.PageableExecutionUtils;
import org.springframework.util.StringUtils;

import java.util.ArrayList;
import java.util.List;

import static com.example.shop.domain.member.entity.QMember.member;
import static com.example.shop.domain.product.entity.QProduct.product;

@RequiredArgsConstructor
public class ProductRepositoryImpl implements ProductRepositoryCustom {

    private final JPAQueryFactory queryFactory;

    @Override
    public Page<ProductSummaryDto> searchProducts(ProductSearchCondition cond, Pageable pageable) {
        // 1. 콘텐츠 조회 쿼리
        List<ProductSummaryDto> content = queryFactory
            .select(new QProductSummaryDto(
                product.id,
                product.name,
                product.category,
                product.price,
                member.name
            ))
            .from(product)
            .join(product.seller, member)
            .where(
                nameContains(cond.keyword()),
                categoryEq(cond.category()),
                priceGoe(cond.minPrice()),
                priceLoe(cond.maxPrice())
            )
            .orderBy(toOrderSpecifiers(pageable.getSort()))
            .offset(pageable.getOffset())
            .limit(pageable.getPageSize())
            .fetch();

        // 2. 카운트 쿼리 (불필요한 seller 조인 제거!)
        JPAQuery<Long> countQuery = queryFactory
            .select(product.count())
            .from(product)
            .where(
                nameContains(cond.keyword()),
                categoryEq(cond.category()),
                priceGoe(cond.minPrice()),
                priceLoe(cond.maxPrice())
            );

        return PageableExecutionUtils.getPage(content, pageable, countQuery::fetchOne);
    }

    // 허용된 정렬 필드만 화이트리스트로 매핑
    private OrderSpecifier<?>[] toOrderSpecifiers(Sort sort) {
        List<OrderSpecifier<?>> orders = new ArrayList<>();
        for (Sort.Order order : sort) {
            Order direction = order.isAscending() ? Order.ASC : Order.DESC;
            switch (order.getProperty()) {
                case "price" -> orders.add(new OrderSpecifier<>(direction, product.price));
                case "name" -> orders.add(new OrderSpecifier<>(direction, product.name));
                case "createdAt" -> orders.add(new OrderSpecifier<>(direction, product.createdAt));
                default -> { /* 허용되지 않은 정렬 필드는 무시하거나 예외 발생 */ }
            }
        }
        if (orders.isEmpty()) {
            orders.add(new OrderSpecifier<>(Order.DESC, product.id));
        }
        return orders.toArray(OrderSpecifier[]::new);
    }

    private BooleanExpression nameContains(String keyword) {
        return StringUtils.hasText(keyword) ? product.name.containsIgnoreCase(keyword) : null;
    }

    private BooleanExpression categoryEq(String category) {
        return StringUtils.hasText(category) ? product.category.eq(category) : null;
    }

    private BooleanExpression priceGoe(Integer minPrice) {
        return minPrice != null ? product.price.goe(minPrice) : null;
    }

    private BooleanExpression priceLoe(Integer maxPrice) {
        return maxPrice != null ? product.price.loe(maxPrice) : null;
    }
}
```

### 실행되는 SQL 로그 예시

검색 결과가 1페이지에 3건(페이지 크기 20)만 나온 경우:

```sql
select p1_0.id, p1_0.name, p1_0.category, p1_0.price, m1_0.name
from products p1_0
join members m1_0 on m1_0.id = p1_0.seller_id
where p1_0.category = ?
order by p1_0.id desc
limit ?, ?
-- 카운트 쿼리는 실행되지 않음! (PageableExecutionUtils 최적화)
```

검색 결과가 많아 카운트 쿼리가 필요한 경우:

```sql
-- 콘텐츠 쿼리 (seller 조인 포함)
select p1_0.id, p1_0.name, p1_0.category, p1_0.price, m1_0.name
from products p1_0
join members m1_0 on m1_0.id = p1_0.seller_id
where p1_0.category = ?
order by p1_0.id desc
limit ?, ?

-- 카운트 쿼리 (불필요한 seller 조인 제거로 훨씬 빠름)
select count(p1_0.id)
from products p1_0
where p1_0.category = ?
```

---

## 8.6 실무 베스트 프랙티스와 흔한 함정

1. **카운트 쿼리에서 조인 최적화**: `LEFT JOIN` 대상이 `WHERE` 절에 쓰이지 않고 `SELECT` 프로젝션에만 쓰인다면 카운트 쿼리에서는 과감히 제거한다.
2. **동적 정렬은 반드시 화이트리스트 방식**: `PathBuilder`로 클라이언트가 넘긴 `sort` 문자열을 그대로 넘기면 존재하지 않는 컬럼이나 내부 필드 노출로 이어질 수 있다. `switch` 문으로 허용 컬럼만 매핑한다.
3. **존재 여부 확인은 `exists()` 대신 `fetchFirst()`**: QueryDSL의 `fetchCount() > 0`은 전체 행을 센다. `selectOne().from(product).where(...).fetchFirst() != null`을 사용하면 `LIMIT 1`로 첫 행만 확인하고 즉시 종료한다.
4. **대량 업데이트/삭제 시 영속성 컨텍스트 동기화**: QueryDSL의 `update(...)` / `delete(...)` 벌크 연산은 영속성 컨텍스트를 거치지 않고 DB에 직접 SQL을 날린다. 벌크 연산 직후에는 `em.flush(); em.clear();`로 영속성 컨텍스트를 비워야 1차 캐시 불일치를 막을 수 있다.
5. **Offset 페이징의 한계 인지**: 페이지 번호가 수천 단위로 커지면 `OFFSET 100000`은 앞쪽 행을 모두 읽고 버리므로 급격히 느려진다. 무한 스크롤 UI에서는 **No-Offset(커서 기반) 페이징**(`where(product.id.lt(lastId)).limit(pageSize)`)을 사용한다.

---

## 요약

- Spring Boot 3.x에서는 QueryDSL 5.x의 `:jakarta` 분류자 의존성을 사용해 Q-클래스를 생성하고, `JPAQueryFactory`를 빈으로 등록해 사용한다.
- `BooleanExpression`을 반환하는 조건 메서드를 분리하면 `where(...)` 절의 `null` 무시 특성을 활용해 읽기 쉽고 재사용 가능한 동적 쿼리를 작성할 수 있다.
- 목록 조회는 엔티티 대신 DTO 프로젝션(`Projections.constructor` 또는 `@QueryProjection`)으로 필요한 컬럼만 조회한다.
- Deprecated 된 `fetchResults()` 대신 콘텐츠 쿼리와 카운트 쿼리를 분리하고 `PageableExecutionUtils.getPage(...)`로 불필요한 카운트 쿼리와 조인을 제거한다.

---

## 연습문제

1. `OrderSearchCondition(String orderNumber, OrderStatus status, LocalDateTime from, LocalDateTime to, String memberEmail)`을 받아 주문을 동적 검색하는 `OrderRepositoryImpl.searchOrders` 메서드를 `BooleanExpression`으로 작성하라.
2. 위 주문 검색에서 `from`과 `to`가 모두 있을 때, 하나만 있을 때, 둘 다 없을 때 각각 어떤 SQL `WHERE` 절이 생성되는지 설명하고, 날짜 범위 검색 시 인덱스를 태우기 위해 `to` 조건을 `loe` 대신 `lt(to.plusDays(1))`로 쓰는 이유를 정리하라.
3. offset 기반 페이징을 No-Offset(커서 기반) 페이징으로 전환하여 `findNextProducts(Long lastId, String category, int size)` 메서드를 구현하고, `Slice<ProductSummaryDto>`로 반환해 보라.
4. `ProductRepositoryImpl`의 `searchProducts`에 대한 `@DataJpaTest` 슬라이스 테스트를 작성해, 조건 조합·정렬·`PageableExecutionUtils`의 카운트 쿼리 생략 동작을 검증하라.

---

[◀ 이전: 7장. 연관관계와 영속성 컨텍스트](ch07-연관관계와영속성컨텍스트.md) | [📖 목차](00-목차.md) | [다음: 9장. 트랜잭션과 동시성 제어 ▶](ch09-트랜잭션과동시성제어.md)
