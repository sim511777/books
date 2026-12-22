# 11장. CTE(WITH 절)와 재귀 쿼리

📖 [◀ 이전: 10장. 서브쿼리(Subquery)](ch10-서브쿼리.md) | [목차](00-목차.md) | [다음: 12장. 윈도우 함수(Window Functions) ▶](ch12-윈도우함수.md)

---

10장에서 배운 서브쿼리는 매우 강력하지만, 로직이 복잡해져 서브쿼리가 3단계, 4단계로 중첩되면 쿼리를 **안쪽에서 바깥쪽으로** 거슬러 올라가며 읽어야 합니다. 작성한 본인조차 며칠 뒤에 보면 의도를 파악하기 어려워집니다.

**CTE(Common Table Expression, 공통 테이블 식)**는 `WITH` 절로 중간 결과에 의미 있는 이름을 붙여, 복잡한 쿼리를 **위에서 아래로 자연스럽게** 읽히는 단계별 파이프라인으로 나누어 주는 기능입니다. 더 나아가 **`WITH RECURSIVE`**를 사용하면 조직도, 카테고리 트리, 날짜 시계열 생성처럼 일반 SQL로는 풀기 어려운 **재귀(계층) 문제**까지 깔끔하게 해결할 수 있습니다.

---

## 11.1 CTE의 기본 문법과 장점

CTE는 단일 SQL 문이 실행되는 동안만 존재하는 **임시 이름 붙은 결과 집합**입니다.

```sql
WITH cte_name AS (
    -- 중간 결과를 만드는 SELECT 문
    SELECT ...
)
SELECT *
FROM cte_name;
```

### 중첩 서브쿼리 vs CTE 비교

"고객별 총 주문 금액을 구하고, 전체 고객 평균 주문 총액보다 많이 쓴 VIP 고객을 찾는다"는 문제를 두 방식으로 비교해 보겠습니다.

**중첩 서브쿼리 방식 (안쪽에서 바깥쪽으로 읽어야 함):**

```sql
SELECT c.name, cs.total_spent
FROM (
    SELECT customer_id, SUM(total_amt) AS total_spent
    FROM orders
    WHERE customer_id IS NOT NULL
    GROUP BY customer_id
) cs
INNER JOIN customers c ON c.customer_id = cs.customer_id
WHERE cs.total_spent > (
    SELECT AVG(total_spent)
    FROM (
        SELECT customer_id, SUM(total_amt) AS total_spent
        FROM orders
        WHERE customer_id IS NOT NULL
        GROUP BY customer_id
    ) sub
);
```

똑같은 집계 서브쿼리가 두 번 중복 작성되어 유지보수하기 어렵습니다.

**CTE 방식 (위에서 아래로 읽히고 재사용 가능):**

```sql
WITH customer_sales AS (
    SELECT
        customer_id,
        SUM(total_amt) AS total_spent
    FROM orders
    WHERE customer_id IS NOT NULL
    GROUP BY customer_id
),
avg_sales AS (
    SELECT AVG(total_spent) AS avg_spent
    FROM customer_sales
)
SELECT
    c.name,
    cs.total_spent
FROM customer_sales cs
INNER JOIN customers c ON c.customer_id = cs.customer_id
CROSS JOIN avg_sales a
WHERE cs.total_spent > a.avg_spent
ORDER BY cs.total_spent DESC;
```

**실행 결과:**

| name | total_spent |
| --- | --- |
| 박지훈 | 240000 |
| 김민수 | 176000 |

`customer_sales`를 한 번 정의해 두면 뒤이은 `avg_sales` CTE와 본 쿼리에서 **여러 번 재사용**할 수 있고, 각 단계가 이름(`customer_sales`, `avg_sales`)을 갖기 때문에 주석이 없어도 의도가 명확합니다.

---

## 11.2 다중 CTE 체이닝

여러 개의 CTE를 정의할 때는 `WITH` 키워드를 한 번만 쓰고 **쉼표(`,`)로 구분**해 이어 씁니다. 뒤에 나오는 CTE는 앞에 정의된 CTE를 일반 테이블처럼 참조할 수 있습니다.

```sql
WITH filtered_orders AS (
    -- 1단계: 비회원 주문을 제외한 유효 주문
    SELECT order_id, customer_id, product_id, order_date, total_amt
    FROM orders
    WHERE customer_id IS NOT NULL
),
category_revenue AS (
    -- 2단계: 카테고리별 매출 집계
    SELECT
        p.category,
        COUNT(*) AS order_cnt,
        SUM(f.total_amt) AS revenue
    FROM filtered_orders f
    INNER JOIN products p ON p.product_id = f.product_id
    GROUP BY p.category
),
total_revenue AS (
    -- 3단계: 전체 매출 합계
    SELECT SUM(revenue) AS grand_total
    FROM category_revenue
)
SELECT
    cr.category,
    cr.order_cnt,
    cr.revenue,
    ROUND(cr.revenue * 100.0 / tr.grand_total, 1) AS revenue_pct
FROM category_revenue cr
CROSS JOIN total_revenue tr
ORDER BY cr.revenue DESC;
```

**실행 결과:**

| category | order_cnt | revenue | revenue_pct |
| --- | --- | --- | --- |
| 전자기기 | 3 | 405000 | 81.7 |
| 도서 | 1 | 56000 | 11.3 |
| 액세서리 | 1 | 35000 | 7.1 |

> **참고**: 각 CTE 정의 사이에는 쉼표(`,`)를 쓰지만, **마지막 CTE와 메인 `SELECT` 사이에는 쉼표를 쓰지 않습니다.** 또 CTE 컬럼 목록을 `WITH customer_sales (cid, spent) AS (...)`처럼 괄호로 미리 지정할 수도 있습니다.

---

## 11.3 CTE, 서브쿼리, 뷰, 임시 테이블 비교

비슷해 보이는 네 가지 도구의 차이를 정리하면 상황에 맞는 도구를 고르기 쉽습니다.

| 구분 | 유효 범위 | 재사용성 | 재귀 가능 | 저장 여부 |
| --- | --- | --- | --- | --- |
| 서브쿼리 | 해당 위치 내부 | 불가 | 불가 | 저장 안 함 |
| CTE (`WITH`) | **단일 쿼리** | 같은 쿼리 내 여러 번 가능 | **가능** (`RECURSIVE`) | 저장 안 함 |
| 뷰 (`VIEW`) | DB에 영구 정의 | 모든 쿼리에서 가능 | 불가(내부 사용 가능) | 정의만 저장 |
| 임시 테이블 | 현재 세션(연결) | 여러 쿼리에서 가능 | 불가 | 임시 저장(인덱스 가능) |

### CTE의 실체화(Materialization) 참고

과거 PostgreSQL(11 이하)에서는 CTE가 항상 임시 결과로 먼저 계산(최적화 장벽)되는 특성이 있어 `WHERE` 조건이 안쪽으로 내려가지 못하는 성능 이슈가 있었습니다. **PostgreSQL 12 이상**에서는 CTE가 한 번만 참조되고 부작용이 없으면 옵티마이저가 자동으로 인라인화(서브쿼리처럼 합쳐서 최적화)합니다. 필요할 때는 명시적으로 제어할 수 있습니다.

```sql
-- PostgreSQL 12+: 강제로 한 번만 계산해 재사용
WITH heavy_cte AS MATERIALIZED (
    SELECT ...
)
SELECT ... FROM heavy_cte;

-- PostgreSQL 12+: 인라인화 허용
WITH light_cte AS NOT MATERIALIZED (
    SELECT ...
)
SELECT ... FROM light_cte;
```

---

## 11.4 재귀 CTE(WITH RECURSIVE)의 원리

재귀 CTE는 자기 자신을 참조하며 결과를 반복적으로 만들어 내는 CTE입니다. SQLite와 PostgreSQL 모두 `WITH RECURSIVE` 문법을 지원합니다.

기본 구조는 항상 **세 부분**으로 이루어집니다.

```sql
WITH RECURSIVE cte_name (col1, col2, ...) AS (
    -- 1. 앵커 멤버(Anchor Member): 재귀의 시작점이 되는 초기 행
    SELECT ...

    UNION ALL

    -- 2. 재귀 멤버(Recursive Member): 직전 단계의 cte_name을 참조해 다음 행 생성
    SELECT ...
    FROM cte_name
    WHERE <계속 진행할 조건 = 종료 조건의 반대>
)
-- 3. 최종 결과 조회
SELECT * FROM cte_name;
```

실행 흐름을 머릿속으로 따라가면 매우 단순합니다.

1. 앵커 멤버를 실행해 초기 결과 집합 `W0`를 작업 테이블에 넣습니다.
2. 작업 테이블의 행을 입력으로 삼아 재귀 멤버를 실행해 새 행 집합 `W1`을 만듭니다.
3. `W1`이 비어 있지 않으면 결과에 추가하고, 다시 `W1`을 입력으로 재귀 멤버를 실행합니다.
4. 재귀 멤버가 **0행을 반환하는 순간** 반복을 멈추고 누적된 전체 결과를 반환합니다.

> **주의**: 재귀 멤버에 종료 조건이 없거나 데이터에 순환(A → B → A)이 있으면 무한 루프에 빠질 수 있습니다. 반드시 `WHERE depth < 10` 같은 안전장치를 두는 습관을 들이세요.

---

## 11.5 재귀 CTE 예제 1: 연속 숫자와 날짜 시계열 생성

1부터 5까지 연속된 숫자를 생성하는 가장 단순한 재귀 CTE입니다.

```sql
WITH RECURSIVE numbers(n) AS (
    SELECT 1               -- 앵커: 1에서 시작
    UNION ALL
    SELECT n + 1           -- 재귀: 직전 값에 1 더하기
    FROM numbers
    WHERE n < 5            -- 종료 조건: n이 5가 되면 중단
)
SELECT n FROM numbers;
```

**실행 결과:**

| n |
| --- |
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |

이 원리를 응용하면 **주문이 없는 날짜까지 빠짐없이 0원으로 표시하는 일별 매출 리포트**를 만들 수 있습니다.

**SQLite 버전:**

```sql
WITH RECURSIVE dates(dt) AS (
    SELECT DATE('2026-01-01')
    UNION ALL
    SELECT DATE(dt, '+1 day')
    FROM dates
    WHERE dt < DATE('2026-01-07')
)
SELECT
    d.dt,
    COALESCE(SUM(o.total_amt), 0) AS daily_sales
FROM dates d
LEFT JOIN orders o ON o.order_date = d.dt
GROUP BY d.dt
ORDER BY d.dt;
```

**PostgreSQL 버전:**

```sql
WITH RECURSIVE dates(dt) AS (
    SELECT DATE '2026-01-01'
    UNION ALL
    SELECT (dt + INTERVAL '1 day')::date
    FROM dates
    WHERE dt < DATE '2026-01-07'
)
SELECT
    d.dt,
    COALESCE(SUM(o.total_amt), 0) AS daily_sales
FROM dates d
LEFT JOIN orders o ON o.order_date::date = d.dt
GROUP BY d.dt
ORDER BY d.dt;
```

PostgreSQL에서는 `generate_series('2026-01-01'::date, '2026-01-07'::date, '1 day')`라는 전용 함수로 더 간결하게 생성할 수도 있지만, `WITH RECURSIVE`는 SQLite와 MySQL 8.0+ 등 표준 SQL을 지원하는 대부분의 DBMS에서 동일하게 활용할 수 있는 범용 기법입니다.

---

## 11.6 재귀 CTE 예제 2: 조직도(계층 구조) 탐색

재귀 CTE가 가장 빛나는 실무 예제는 자기 참조 테이블(`manager_id`가 같은 테이블의 `emp_id`를 가리키는 구조)에서 전체 조직 트리를 펼치는 작업입니다.

```sql
CREATE TABLE employees (
    emp_id     INT PRIMARY KEY,
    name       TEXT NOT NULL,
    title      TEXT NOT NULL,
    manager_id INT
);

INSERT INTO employees VALUES
    (1, '김대표', 'CEO',     NULL),
    (2, '이본부', '개발본부장', 1),
    (3, '박본부', '영업본부장', 1),
    (4, '최팀장', '백엔드팀장', 2),
    (5, '정사원', '백엔드개발', 4),
    (6, '강사원', '영업매니저', 3);
```

최상위 CEO부터 아래로 내려가며 계층 깊이(`depth`)와 경로(`path`)를 함께 계산해 보겠습니다.

```sql
WITH RECURSIVE org_tree AS (
    -- 앵커 멤버: 상사가 없는 최상위 관리자(CEO)
    SELECT
        emp_id,
        name,
        title,
        manager_id,
        0 AS depth,
        name AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- 재귀 멤버: 직전 계층의 직속 부하 직원 연결
    SELECT
        e.emp_id,
        e.name,
        e.title,
        e.manager_id,
        t.depth + 1 AS depth,
        t.path || ' > ' || e.name AS path
    FROM employees e
    INNER JOIN org_tree t ON e.manager_id = t.emp_id
    WHERE t.depth < 10
)
SELECT
    depth,
    name,
    title,
    path
FROM org_tree
ORDER BY path;
```

**실행 결과:**

| depth | name | title | path |
| --- | --- | --- | --- |
| 0 | 김대표 | CEO | 김대표 |
| 1 | 이본부 | 개발본부장 | 김대표 > 이본부 |
| 2 | 최팀장 | 백엔드팀장 | 김대표 > 이본부 > 최팀장 |
| 3 | 정사원 | 백엔드개발 | 김대표 > 이본부 > 최팀장 > 정사원 |
| 1 | 박본부 | 영업본부장 | 김대표 > 박본부 |
| 2 | 강사원 | 영업매니저 | 김대표 > 박본부 > 강사원 |

> **참고**: MySQL에서는 문자열 결합에 `||` 대신 `CONCAT(t.path, ' > ', e.name)`을 사용합니다.

같은 원리로 방향만 반대로 바꾸면(특정 직원을 앵커로 두고 `e.emp_id = t.manager_id`로 조인하면) **정사원부터 CEO까지의 보고 라인**을 거슬러 올라가는 쿼리도 손쉽게 작성할 수 있습니다.

---

## 11.7 DML 문과 함께 쓰는 CTE

CTE는 `SELECT`뿐 아니라 `INSERT`, `UPDATE`, `DELETE` 앞에도 붙일 수 있습니다.

```sql
-- '전자기기' 카테고리 평균보다 비싼 상품을 별도 조회 후 가격 조정 예시
WITH avg_elec AS (
    SELECT AVG(price) AS avg_price
    FROM products
    WHERE category = '전자기기'
)
UPDATE products
SET price = price - 5000
WHERE category = '전자기기'
  AND price > (SELECT avg_price FROM avg_elec);
```

PostgreSQL에서는 한 단계 더 나아가 `WITH deleted AS (DELETE FROM ... RETURNING *) INSERT INTO archive_table SELECT * FROM deleted;`처럼 **삭제한 행을 동시에 백업 테이블로 이동**하는 원자적 패턴도 지원합니다.

---

## 11.8 자주 하는 실수와 주의점

1. **마지막 CTE 뒤에 쉼표(`,`)를 남김**: `WITH a AS (...), SELECT ...` 형태는 문법 오류입니다.
2. **CTE가 여러 쿼리에 걸쳐 유지될 것이라 생각함**: CTE는 바로 뒤에 오는 **단 하나의 SQL 문**이 끝나면 즉시 사라집니다. 세미콜론(`;`) 뒤의 다음 쿼리에서는 참조할 수 없습니다.
3. **재귀 쿼리에서 `UNION` 대신 `UNION ALL` 선택 미숙**: 일반적인 트리나 숫자 생성은 중복이 없으므로 `UNION ALL`을 써야 빠릅니다. 단, 순환(사이클) 가능성이 있는 그래프 탐색에서 무한 루프를 피하려면 `UNION`을 쓰거나 방문 경로를 검사해야 합니다.
4. **재귀 종료 조건 누락**: 실수로 `WHERE n < 10`을 빼먹으면 DBMS의 최대 재귀 깊이 제한에 걸려 오류가 발생하거나 오랜 시간 리소스를 소모합니다.

---

## 요약

- **CTE(`WITH` 절)**는 복잡한 쿼리를 이름 붙은 단계별 결과 집합으로 나누어 **가독성과 재사용성**을 크게 높여 줍니다.
- 여러 CTE는 `WITH` 한 번 뒤에 쉼표로 연결하며, 뒤 CTE에서 앞 CTE를 참조할 수 있습니다.
- **`WITH RECURSIVE`**는 **앵커 멤버 + `UNION ALL` + 재귀 멤버** 구조로 이루어지며, 재귀 멤버가 0행을 반환할 때 종료됩니다.
- 재귀 CTE를 활용하면 **연속 숫자·날짜 시계열 생성**, **조직도/카테고리 트리 계층 탐색**, **보고 라인 추적**을 표준 SQL만으로 해결할 수 있습니다.
- 무한 루프를 막기 위해 재귀 쿼리에는 항상 `depth` 제한 등 명확한 **종료 조건**을 넣습니다.

---

## 연습문제

1. `orders`와 `products`를 사용해, 1단계 CTE에서 카테고리별 주문 건수와 총 매출을 구하고, 2단계 CTE에서 평균 매출보다 높은 카테고리만 추리는 쿼리를 작성하세요.
2. `WITH RECURSIVE`를 사용해 1부터 10까지의 짝수만 생성하는 쿼리를 작성하세요.
3. `employees` 테이블에서 `'정사원'(emp_id = 5)`을 시작점으로 하여 직속 상사를 따라 CEO까지 거슬러 올라가는 보고 라인을 조회하는 재귀 쿼리를 작성하세요.
4. 재귀 CTE에서 `UNION ALL`과 `UNION`의 차이점을 성능 및 중복/사이클 방지 관점에서 설명하세요.
5. `orders` 테이블과 재귀 CTE 날짜 시계열을 `LEFT JOIN`하여, `2026-01-20`부터 `2026-01-26`까지 모든 날짜의 주문 건수(주문이 없으면 `0`)를 출력하는 쿼리를 작성하세요.

---

📖 [◀ 이전: 10장. 서브쿼리(Subquery)](ch10-서브쿼리.md) | [목차](00-목차.md) | [다음: 12장. 윈도우 함수(Window Functions) ▶](ch12-윈도우함수.md)
