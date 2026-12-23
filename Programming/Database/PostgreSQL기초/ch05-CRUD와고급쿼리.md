# 5장. CRUD와 고급 쿼리

[◀ 이전: 4장. 제약 조건과 스키마 관리](ch04-제약조건과스키마관리.md) | [📖 목차](00-목차.md) | [다음: 6장. 조인, 서브쿼리, CTE ▶](ch06-조인_서브쿼리_CTE.md)

---

기본적인 `SELECT`, `INSERT`, `UPDATE`, `DELETE`만으로도 데이터를 다룰 수 있지만, 실무 백엔드에서는 **동시성 안전한 UPSERT**, **불필요한 왕복(Round-trip) 제거**, **대량 적재**, **느려지지 않는 페이지네이션**이 성능을 결정짓습니다. 이 장에서는 PostgreSQL이 제공하는 고급 DML 기능인 `ON CONFLICT`, `RETURNING`, `MERGE`(PG 15+), `COPY`, 그리고 키셋(Keyset) 페이지네이션을 실습합니다.

## 5.1 예제 테이블 준비

이 장과 다음 장에서 공통으로 사용할 간단한 이커머스 테이블입니다.

```sql
CREATE TABLE products (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku         text NOT NULL UNIQUE,
    name        text NOT NULL,
    category    text NOT NULL,
    price_cents integer NOT NULL CHECK (price_cents >= 0),
    stock_qty   integer NOT NULL DEFAULT 0 CHECK (stock_qty >= 0),
    updated_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     bigint NOT NULL,
    status      text NOT NULL,
    total_cents integer NOT NULL,
    created_at  timestamptz NOT NULL DEFAULT now()
);
```

## 5.2 UPSERT: `INSERT ... ON CONFLICT`

"없으면 삽입하고, 이미 있으면 갱신"하는 작업을 애플리케이션에서 `SELECT` 후 `INSERT`/`UPDATE`로 나누어 구현하면 **경쟁 조건(Race Condition)**이 발생해 `23505`(unique_violation) 에러가 터집니다. PostgreSQL은 이를 단일 원자적 구문으로 처리합니다.

### `DO UPDATE`와 `EXCLUDED` 의사 테이블

```sql
INSERT INTO products (sku, name, category, price_cents, stock_qty)
VALUES
    ('SKU-100', '기계식 키보드', 'peripheral', 129000, 10),
    ('SKU-101', '무선 마우스',   'peripheral',  79000, 25)
ON CONFLICT (sku) DO UPDATE
SET
    name        = EXCLUDED.name,
    price_cents = EXCLUDED.price_cents,
    stock_qty   = products.stock_qty + EXCLUDED.stock_qty,
    updated_at  = now()
WHERE products.price_cents IS DISTINCT FROM EXCLUDED.price_cents
   OR EXCLUDED.stock_qty > 0;
```

- `EXCLUDED`: 삽입하려던 새 행의 값을 담고 있는 특수 참조입니다.
- `products.stock_qty`: 이미 테이블에 저장된 기존 행의 값입니다.
- `WHERE` 절을 붙이면 **실제로 변경된 값이 있을 때만** `UPDATE`를 수행합니다. 덕분에 불필요한 데드 튜플(MVCC bloat) 생성과 락 경합을 줄일 수 있습니다.

### `DO NOTHING`

중복이면 조용히 무시하고 싶을 때 사용합니다(멱등성 보장 이벤트 적재 등).

```sql
INSERT INTO products (sku, name, category, price_cents, stock_qty)
VALUES ('SKU-100', '기계식 키보드', 'peripheral', 129000, 5)
ON CONFLICT (sku) DO NOTHING;
```

> [!TIP]
> **부분 유니크 인덱스를 타깃으로 지정할 때**  
> `CREATE UNIQUE INDEX uq_users_email_active ON users (lower(email)) WHERE deleted_at IS NULL;` 같은 인덱스를 타깃으로 삼으려면 `ON CONFLICT (lower(email)) WHERE deleted_at IS NULL DO UPDATE ...`처럼 인덱스 표현식과 `WHERE` 조건을 그대로 명시해야 합니다.

## 5.3 `RETURNING`으로 왕복 줄이기

`INSERT`, `UPDATE`, `DELETE` 뒤에 `RETURNING`을 붙이면 변경된 행의 값을 즉시 돌려받습니다. 생성된 `id`나 서버에서 계산된 `updated_at`을 얻기 위해 `SELECT`를 한 번 더 실행할 필요가 없습니다.

### 단일 행 삽입 후 메타데이터 수신

```sql
INSERT INTO products (sku, name, category, price_cents, stock_qty)
VALUES ('SKU-102', 'USB-C 허브', 'accessory', 49000, 40)
RETURNING id, sku, updated_at;
```

실행 결과:

```text
 id |   sku   |          updated_at
----+---------+-------------------------------
  3 | SKU-102 | 2025-05-10 11:20:15.482103+09
(1 row)
```

### UPSERT에서 삽입 여부(`xmax = 0`) 판별하기

PostgreSQL의 시스템 컬럼 `xmax`를 활용하면 `ON CONFLICT` 결과 각 행이 **새로 삽입(`inserted`)**되었는지 **기존 행이 갱신(`updated`)**되었는지 한 번에 알 수 있습니다.

```sql
INSERT INTO products (sku, name, category, price_cents, stock_qty)
VALUES
    ('SKU-102', 'USB-C 허브 Pro', 'accessory', 59000, 10),
    ('SKU-103', '모니터 암',      'accessory', 89000, 15)
ON CONFLICT (sku) DO UPDATE
SET
    name        = EXCLUDED.name,
    price_cents = EXCLUDED.price_cents,
    updated_at  = now()
RETURNING
    id,
    sku,
    (xmax = 0) AS inserted;
```

```text
 id |   sku   | inserted
----+---------+----------
  3 | SKU-102 | f
  4 | SKU-103 | t
(2 rows)
```

### 원자적 재고 차감 (`UPDATE ... RETURNING`)

재고 차감처럼 동시 요청이 몰리는 로직은 `SELECT`로 잔여 재고를 확인하지 말고 단일 `UPDATE`로 처리합니다.

```sql
UPDATE products
SET stock_qty = stock_qty - 3,
    updated_at = now()
WHERE sku = 'SKU-100'
  AND stock_qty >= 3
RETURNING id, sku, stock_qty;
```

행이 0건 반환되면 재고 부족(또는 없는 상품)으로 판단하면 됩니다.

## 5.4 `MERGE` 문 (PostgreSQL 15+)

PostgreSQL 15에서 SQL 표준 `MERGE` 문이 도입되었습니다. `ON CONFLICT`가 단일 유니크 키 충돌에 특화되어 있다면, `MERGE`는 **원본 테이블과 대상 테이블을 조인해 `INSERT`, `UPDATE`, `DELETE`를 한 문장에서 조건별로 분기**할 때 강력합니다.

```sql
CREATE TEMP TABLE product_feed (
    sku         text PRIMARY KEY,
    name        text,
    category    text,
    price_cents integer,
    stock_qty   integer,
    action      text -- 'upsert' 또는 'delete'
);

INSERT INTO product_feed VALUES
    ('SKU-100', '기계식 키보드 V2', 'peripheral', 135000, 5, 'upsert'),
    ('SKU-101', NULL,               NULL,         NULL,   0, 'delete'),
    ('SKU-200', '웹캠 4K',          'peripheral', 119000, 12, 'upsert');

MERGE INTO products AS target
USING product_feed AS src
   ON target.sku = src.sku
WHEN MATCHED AND src.action = 'delete' THEN
    DELETE
WHEN MATCHED AND src.action = 'upsert' THEN
    UPDATE SET
        name        = src.name,
        price_cents = src.price_cents,
        stock_qty   = target.stock_qty + src.stock_qty,
        updated_at  = now()
WHEN NOT MATCHED AND src.action = 'upsert' THEN
    INSERT (sku, name, category, price_cents, stock_qty)
    VALUES (src.sku, src.name, src.category, src.price_cents, src.stock_qty);
```

PostgreSQL 17부터는 `MERGE` 문에서도 `RETURNING merge_action(), target.*`을 사용할 수 있어 어떤 행이 `INSERT`/`UPDATE`/`DELETE` 되었는지 바로 확인할 수 있습니다.

| 기준 | `INSERT ... ON CONFLICT` | `MERGE` (PG 15+) |
| --- | --- | --- |
| 동시성/경쟁 조건 방어 | 유니크 인덱스 기반 원자적 보장 | PG 15~16에서는 고유 키 충돌 가능 (재시도 고려) |
| 다중 조건 분기 | `DO UPDATE` / `DO NOTHING` 중심 | `INSERT`/`UPDATE`/`DELETE` 자유 조합 |
| 주 사용처 | 단건·배치 API UPSERT | ETL 배치 동기화, 일괄 머지 작업 |

## 5.5 대량 데이터 적재·추출: `COPY`

수만~수백만 건의 데이터를 넣을 때 개별 `INSERT`를 반복하면 파싱·트랜잭션·네트워크 오버헤드가 급증합니다. PostgreSQL의 `COPY` 명령은 바이너리/텍스트 스트림으로 데이터를 고속 전송합니다.

### 서버 측 `COPY` vs 클라이언트 측 `\copy`

- `COPY table FROM '/path/file.csv'`: **PostgreSQL 서버 프로세스**가 파일 시스템에 직접 접근합니다. 보통 슈퍼유저나 `pg_read_server_files` 권한이 필요합니다.
- `\copy table FROM './file.csv'`: **`psql` 클라이언트**가 로컬 파일을 읽어 서버로 스트리밍합니다. 개발자 PC나 CI 환경에서 주로 사용합니다.

```sql
-- CSV 내보내기 (헤더 포함)
\copy (SELECT id, sku, name, price_cents FROM products ORDER BY id) TO './products.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');

-- CSV 적재
\copy products (sku, name, category, price_cents, stock_qty) FROM './products_import.csv' WITH (FORMAT csv, HEADER true, NULL '');
```

대량 적재 시 속도를 극대화하는 팁:

1. **인덱스/외래 키 전략**: 빈 테이블에 초기 적재할 때는 데이터 적재 후 인덱스를 생성(`CREATE INDEX`)하는 편이 훨씬 빠릅니다.
2. **트랜잭션 묶기**: `BEGIN; \copy ...; COMMIT;`으로 WAL 플러시 횟수를 줄입니다.
3. **잘못된 행 무시 (PG 17+)**: `ON_ERROR ignore` 옵션을 사용하면 포맷이 깨진 일부 행 때문에 수백만 건 적재 전체가 롤백되는 일을 막을 수 있습니다.

## 5.6 페이지네이션: `OFFSET` vs Keyset(커서)

### `OFFSET` 페이지네이션의 문제

```sql
-- 페이지 5000 조회 (한 페이지 20건)
SELECT id, user_id, total_cents, created_at
FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20 OFFSET 100000;
```

`OFFSET 100000`은 PostgreSQL이 **앞선 100,020건을 모두 읽고 정렬한 뒤 100,000건을 버리는** 방식으로 동작합니다. 페이지가 깊어질수록 응답 시간이 선형으로 느려지고, 그 사이에 새 주문이 들어오면 이전 페이지의 행이 다음 페이지에 중복 노출됩니다.

### Keyset(Seek / 커서 기반) 페이지네이션

마지막으로 본 행의 `(created_at, id)` 튜플을 다음 요청의 조건으로 넘기는 방식입니다. **복합 인덱스만 있으면 1페이지든 100,000페이지든 항상 동일한 속도**로 동작합니다.

```sql
-- 필수 복합 인덱스 (타이브레이커 id 포함)
CREATE INDEX idx_orders_created_id_desc
    ON orders (created_at DESC, id DESC);

-- 1페이지
SELECT id, user_id, total_cents, created_at
FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- 2페이지: 1페이지 마지막 행이 ('2025-05-10 10:12:00+09', 9981)일 때
SELECT id, user_id, total_cents, created_at
FROM orders
WHERE (created_at, id) < ('2025-05-10 10:12:00+09', 9981)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

> [!NOTE]
> 정렬 기준 컬럼(`created_at`)이 중복될 수 있으므로 반드시 유니크한 컬럼(`id`)을 **타이브레이커(Tie-breaker)**로 함께 넣어야 합니다. 그래야 같은 시각에 생성된 주문이 누락되거나 중복되지 않습니다.

| 비교 항목 | `OFFSET / LIMIT` | Keyset (커서 기반) |
| --- | --- | --- |
| 깊은 페이지 성능 | 느림 (선형 저하) | 일정함 (`O(log N)`) |
| 데이터 삽입/삭제 중 일관성 | 중복·누락 발생 가능 | 안정적 |
| 임의 페이지 점프(예: 1 → 47페이지) | 가능 | 불가 (이전/다음만 가능) |
| 적합 UI | 관리자 소규모 테이블 | 무한 스크롤, 피드, 공개 API |

### 실무 팁: `LIMIT + 1` 기법

다음 페이지 존재 여부(`hasNext`)를 알기 위해 `COUNT(*)`를 따로 실행하는 것은 비쌉니다. 대신 `LIMIT 21`로 1건을 더 조회하고, 21건이 돌아오면 `hasNext = true`로 응답하면서 클라이언트에는 앞선 20건만 전달합니다.

## 요약

- 동시성이 있는 UPSERT는 `SELECT` 후 `INSERT`가 아니라 `INSERT ... ON CONFLICT` 단일 문장으로 작성합니다.
- `RETURNING`을 활용하면 추가 조회 없이 생성된 키와 변경 결과를 즉시 얻고, `(xmax = 0)`으로 삽입/갱신을 구분할 수 있습니다.
- PostgreSQL 15+의 `MERGE`는 ETL 배치처럼 여러 테이블을 비교해 `INSERT`/`UPDATE`/`DELETE`를 분기할 때 유용합니다.
- 대량 데이터 적재·추출은 개별 `INSERT` 대신 `COPY`/`\copy` 스트림을 사용합니다.
- 대용량 목록 조회는 `OFFSET` 대신 복합 인덱스와 타이브레이커를 활용한 **Keyset 페이지네이션**과 `LIMIT + 1` 패턴을 적용합니다.

## 연습문제

1. `products` 테이블에 `SKU-300`을 삽입하되, 이미 존재하면 `price_cents`가 기존보다 낮을 때만 가격과 `updated_at`을 갱신하는 `INSERT ... ON CONFLICT` 구문을 작성하세요. `RETURNING`으로 최종 가격과 삽입/갱신 여부(`inserted`)를 출력하세요.
2. `orders` 테이블에서 상태가 `'pending'`이고 생성된 지 30분이 지난 주문을 한 번의 `UPDATE ... RETURNING`으로 `'expired'`로 변경하고, 만료된 주문 ID 목록을 돌려받는 쿼리를 작성하세요.
3. PostgreSQL 15+의 `MERGE` 문으로 스테이징 테이블 `product_price_updates(sku, new_price_cents)`의 가격을 `products`에 반영하되, `new_price_cents = 0`이면 해당 상품을 삭제하고, 기존에 없는 `sku`는 건너뛰는 쿼리를 작성하세요.
4. `created_at`이 동일한 주문 100건이 있을 때 `WHERE created_at < $1`만 사용한 Keyset 페이지네이션에서 발생하는 버그를 설명하고, 이를 해결하는 인덱스 및 쿼리를 작성하세요.

---

[◀ 이전: 4장. 제약 조건과 스키마 관리](ch04-제약조건과스키마관리.md) | [📖 목차](00-목차.md) | [다음: 6장. 조인, 서브쿼리, CTE ▶](ch06-조인_서브쿼리_CTE.md)
