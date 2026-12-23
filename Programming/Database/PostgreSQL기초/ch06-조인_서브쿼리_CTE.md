# 6장. 조인, 서브쿼리, CTE

[◀ 이전: 5장. CRUD와 고급 쿼리](ch05-CRUD와고급쿼리.md) | [📖 목차](00-목차.md) | [다음: 7장. 윈도우 함수와 집계 ▶](ch07-윈도우함수와집계.md)

---

관계형 데이터베이스의 진가는 정규화해 나눈 테이블을 **정확하고 효율적으로 조합**할 때 드러납니다. 이 장에서는 기본 조인(`INNER`, `LEFT`, `FULL`, `CROSS`)부터 PostgreSQL에서 매우 유용한 **`LATERAL` 조인**, `EXISTS` vs `IN`의 결정적 차이, PostgreSQL 12+의 **`WITH` CTE `MATERIALIZED` 제어**, 그리고 계층형 데이터를 다루는 **`WITH RECURSIVE`**를 실무 예제로 익힙니다.

## 6.1 예제 데이터 모델

```sql
CREATE TABLE customers (
    id      bigint PRIMARY KEY,
    name    text NOT NULL,
    tier    text NOT NULL
);

CREATE TABLE orders (
    id          bigint PRIMARY KEY,
    customer_id bigint REFERENCES customers (id),
    amount      integer NOT NULL,
    ordered_at  timestamptz NOT NULL
);

CREATE TABLE departments (
    id        integer PRIMARY KEY,
    name      text NOT NULL,
    parent_id integer REFERENCES departments (id)
);

INSERT INTO customers VALUES
    (1, '김서연', 'gold'),
    (2, '이도현', 'silver'),
    (3, '박지민', 'bronze'); -- 주문 없음

INSERT INTO orders VALUES
    (101, 1, 120000, '2025-05-01 10:00+09'),
    (102, 1,  45000, '2025-05-03 14:30+09'),
    (103, 2,  80000, '2025-05-02 09:15+09');

INSERT INTO departments VALUES
    (1, '전사',       NULL),
    (2, '기술본부',   1),
    (3, '플랫폼팀',   2),
    (4, '데이터팀',   2),
    (5, '비즈니스본부', 1),
    (6, '세일즈팀',   5);
```

## 6.2 조인의 종류와 함정

| 조인 종류 | 반환되는 행 | 주 사용처 |
| --- | --- | --- |
| `INNER JOIN` | 양쪽 모두 매칭되는 행 | 필수 관계 결합 |
| `LEFT JOIN` | 왼쪽 전체 + 오른쪽 매칭 (없으면 `NULL`) | 주문 없는 고객 포함 조회 |
| `FULL OUTER JOIN` | 양쪽 전체 (매칭 없으면 반대쪽 `NULL`) | 두 데이터셋 대사(Reconciliation) |
| `CROSS JOIN` | 카테시안 곱 (`M × N`) | 날짜×매장 기준 테이블 생성 |
| `LATERAL JOIN` | 왼쪽 각 행에 대해 오른쪽 서브쿼리 실행 | **그룹별 Top-N**, JSON/배열 펼치기 |

### `LEFT JOIN`에서 가장 흔한 실수 (`ON` vs `WHERE`)

`LEFT JOIN`을 작성할 때 오른쪽 테이블의 필터를 `WHERE` 절에 쓰면 `NULL` 행이 걸러져 사실상 `INNER JOIN`이 되어 버립니다.

```sql
-- 잘못된 예: 주문이 없는 고객(박지민)이 사라짐
SELECT c.name, o.id AS order_id, o.amount
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.amount >= 50000;

-- 올바른 예: 오른쪽 테이블 조건은 ON 절에 배치
SELECT c.name, o.id AS order_id, o.amount
FROM customers c
LEFT JOIN orders o
       ON o.customer_id = c.id
      AND o.amount >= 50000
ORDER BY c.id, o.id;
```

실행 결과:

```text
  name  | order_id | amount
--------+----------+--------
 김서연 |      101 | 120000
 이도현 |      103 |  80000
 박지민 |     NULL |   NULL
(3 rows)
```

### `FULL OUTER JOIN`으로 데이터 대사하기

두 시스템의 매출 합계나 결제 기록이 일치하는지 찾을 때 `FULL OUTER JOIN`이 깔끔합니다.

```sql
SELECT
    COALESCE(a.order_id, b.order_id) AS order_id,
    a.amount AS pg_amount,
    b.amount AS settlement_amount
FROM internal_payments a
FULL OUTER JOIN pg_settlements b
             ON a.order_id = b.order_id
WHERE a.amount IS DISTINCT FROM b.amount;
```

### `CROSS JOIN`으로 빈 조합 채우기

```sql
SELECT d::date AS dt, c.id AS customer_id
FROM generate_series('2025-05-01'::date, '2025-05-03'::date, '1 day') AS d
CROSS JOIN customers c
ORDER BY dt, c.id;
```

## 6.3 `LATERAL` 조인: 행별 상관 서브쿼리

일반 서브쿼리는 `FROM` 절에서 앞선 테이블의 컬럼을 참조할 수 없습니다. 하지만 **`LATERAL`** 키워드를 붙이면 왼쪽 테이블의 각 행을 변수처럼 넘겨서 오른쪽 서브쿼리를 실행할 수 있습니다.

### 예제: 고객별 가장 최근 주문 2건 조회

```sql
SELECT c.id, c.name, r.order_id, r.amount, r.ordered_at
FROM customers c
LEFT JOIN LATERAL (
    SELECT
        o.id AS order_id,
        o.amount,
        o.ordered_at
    FROM orders o
    WHERE o.customer_id = c.id
    ORDER BY o.ordered_at DESC, o.id DESC
    LIMIT 2
) AS r ON true
ORDER BY c.id, r.ordered_at DESC NULLS LAST;
```

실행 결과:

```text
 id |  name  | order_id | amount |       ordered_at
----+--------+----------+--------+------------------------
  1 | 김서연 |      102 |  45000 | 2025-05-03 14:30:00+09
  1 | 김서연 |      101 | 120000 | 2025-05-01 10:00:00+09
  2 | 이도현 |      103 |  80000 | 2025-05-02 09:15:00+09
  3 | 박지민 |     NULL |   NULL | NULL
(4 rows)
```

`orders (customer_id, ordered_at DESC, id DESC)` 인덱스가 있다면 고객 수가 많을 때 전체 `orders`를 정렬하는 윈도우 함수보다 `LATERAL`이 훨씬 빠르게 인덱스 탑다운 스캔으로 동작합니다.

## 6.4 `EXISTS` vs `IN` (그리고 `NOT EXISTS` vs `NOT IN`)

### `EXISTS`는 첫 매칭 즉시 멈춤 (Semi-Join)

```sql
-- 주문 이력이 1건 이상 있는 고객
SELECT c.id, c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

`EXISTS`는 매칭되는 행을 단 1건만 찾으면 즉시 탐색을 중단하며, 결과가 중복으로 불어나지 않습니다.

### `NOT IN`의 치명적인 `NULL` 함정

> [!WARNING]
> **서브쿼리에 `NULL`이 단 1개라도 섞여 있으면 `NOT IN`은 항상 0건을 반환합니다.**  
> 예를 들어 `1 NOT IN (2, 3, NULL)`은 SQL 3치 논리상 `1 <> 2 AND 1 <> 3 AND 1 <> NULL` = `UNKNOWN`으로 평가되어 `WHERE` 절을 통과하지 못합니다.

```sql
-- 위험: orders.customer_id에 NULL이 하나라도 있으면 결과가 0건!
SELECT c.id, c.name
FROM customers c
WHERE c.id NOT IN (SELECT o.customer_id FROM orders o);

-- 안전하고 빠름: Anti-Join으로 실행됨
SELECT c.id, c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
);
```

실무에서는 **항상 `NOT IN` 대신 `NOT EXISTS`**(또는 `LEFT JOIN ... WHERE right.id IS NULL`)를 사용하세요.

## 6.5 `WITH` CTE와 `MATERIALIZED` 제어

CTE(Common Table Expression)는 복잡한 쿼리를 읽기 쉬운 단계로 나눕니다. PostgreSQL 11 이하에서는 모든 CTE가 **무조건 물질화(Optimization Fence)**되어 조건이 안쪽으로 밀려 들어가지 못했지만, **PostgreSQL 12+부터는 1회만 참조되고 부작용이 없는 CTE를 자동으로 인라인(Inline)**합니다.

```sql
-- 기본: 플래너가 인라인 여부를 최적화
WITH high_value_orders AS (
    SELECT id, customer_id, amount
    FROM orders
    WHERE amount >= 50000
)
SELECT c.name, h.id, h.amount
FROM high_value_orders h
JOIN customers c ON c.id = h.customer_id;
```

필요할 때는 명시적으로 지시할 수 있습니다.

- `WITH x AS MATERIALIZED (...)`: **무조건 1회만 계산해 임시 저장**합니다. 비싼 함수 호출이나 여러 번 참조되는 무거운 집계를 재사용할 때 유용합니다.
- `WITH x AS NOT MATERIALIZED (...)`: **강제로 인라인**해 바깥쪽 `WHERE` 조건이 인덱스 스캔으로 푸시다운되도록 합니다.

```sql
WITH expensive_stats AS MATERIALIZED (
    SELECT customer_id, sum(amount) AS total_amount
    FROM orders
    GROUP BY customer_id
)
SELECT c.name, s.total_amount
FROM customers c
JOIN expensive_stats s ON s.customer_id = c.id
WHERE s.total_amount >= 100000;
```

### 데이터 변경 CTE (Data-Modifying CTE)

PostgreSQL의 독특한 강점은 `WITH` 내부에 `DELETE`, `UPDATE`, `INSERT` + `RETURNING`을 넣어 **원자적 이동(Archive)**을 단일 문장으로 처리할 수 있다는 점입니다.

```sql
WITH moved AS (
    DELETE FROM orders
    WHERE ordered_at < '2024-01-01'::timestamptz
    RETURNING *
)
INSERT INTO orders_archive
SELECT * FROM moved;
```

## 6.6 `WITH RECURSIVE`: 계층형·그래프 데이터

조직도, 카테고리 트리, 댓글 스레드, BOM(자재 명세서)처럼 깊이가 정해지지 않은 계층 구조는 `WITH RECURSIVE`로 조회합니다.

```sql
WITH RECURSIVE dept_tree AS (
    -- 1. Anchor member (시작점: 루트 부서)
    SELECT
        id,
        name,
        parent_id,
        0 AS depth,
        ARRAY[id] AS path_ids,
        name::text AS path_names
    FROM departments
    WHERE parent_id IS NULL

    UNION ALL

    -- 2. Recursive member (직전 단계 결과를 참조)
    SELECT
        d.id,
        d.name,
        d.parent_id,
        t.depth + 1,
        t.path_ids || d.id,
        t.path_names || ' > ' || d.name
    FROM departments d
    JOIN dept_tree t ON d.parent_id = t.id
    WHERE NOT (d.id = ANY(t.path_ids)) -- 순환 참조(Cycle) 무한 루프 방어
)
SELECT id, repeat('  ', depth) || name AS indented_name, depth, path_names
FROM dept_tree
ORDER BY path_ids;
```

실행 결과:

```text
 id |  indented_name   | depth |            path_names
----+------------------+-------+-----------------------------------
  1 | 전사             |     0 | 전사
  2 |   기술본부       |     1 | 전사 > 기술본부
  3 |     플랫폼팀     |     2 | 전사 > 기술본부 > 플랫폼팀
  4 |     데이터팀     |     2 | 전사 > 기술본부 > 데이터팀
  5 |   비즈니스본부   |     1 | 전사 > 비즈니스본부
  6 |     세일즈팀     |     2 | 전사 > 비즈니스본부 > 세일즈팀
(6 rows)
```

PostgreSQL 14+에서는 표준 SQL 문법인 `CYCLE id SET is_cycle USING path` 절을 지원해 순환 탐지를 더 선언적으로 작성할 수도 있습니다.

## 요약

- `LEFT JOIN`에서 오른쪽 테이블 필터를 `WHERE` 절에 두면 `INNER JOIN`으로 변질되므로 반드시 `ON` 절에 작성합니다.
- `LATERAL` 조인은 행별 Top-N 조회와 동적 상관 서브쿼리에서 매우 강력하며, 인덱스를 잘 타는 실행 계획을 만들기 쉽습니다.
- `NOT IN`은 서브쿼리에 `NULL`이 하나만 있어도 빈 결과를 반환하므로, 항상 `NOT EXISTS`를 사용합니다.
- PostgreSQL 12+의 CTE는 기본적으로 인라인 최적화를 시도하며, `MATERIALIZED` / `NOT MATERIALIZED`로 실행 전략을 명시적으로 제어할 수 있습니다.
- `WITH RECURSIVE` 작성 시에는 반드시 `path_ids` 또는 `CYCLE` 절로 무한 루프 방어 장치를 둡니다.

## 연습문제

1. `customers`와 `orders`를 이용해 "주문이 1건도 없는 고객"을 찾는 쿼리를 `NOT EXISTS` 버전과 `LEFT JOIN ... IS NULL` 버전 두 가지로 작성하세요.
2. `LATERAL` 조인을 사용해 각 고객(`customers`)의 **주문 금액이 가장 큰 주문 1건**과 그 주문의 금액(`amount`)을 조회하세요. 주문이 없는 고객도 결과에 포함되어야 합니다.
3. `departments` 테이블에서 특정 부서(`id = 2`, 기술본부)를 시작점으로 하여 하위 모든 부서와 각 부서의 루트 대비 깊이(`depth`)를 조회하는 `WITH RECURSIVE` 쿼리를 작성하세요.
4. `WITH old_orders AS (DELETE ... RETURNING ...)` 패턴을 사용해, 상태가 `'cancelled'`이고 90일이 지난 주문을 `cancelled_orders_archive` 테이블로 이동하고 **이동된 건수**를 반환하는 단일 SQL 문장을 작성하세요.

---

[◀ 이전: 5장. CRUD와 고급 쿼리](ch05-CRUD와고급쿼리.md) | [📖 목차](00-목차.md) | [다음: 7장. 윈도우 함수와 집계 ▶](ch07-윈도우함수와집계.md)
