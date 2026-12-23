# 10장. 실행 계획과 EXPLAIN 분석

[◀ 이전: 9장. 인덱스 종류와 원리](ch09-인덱스종류와원리.md) | [📖 목차](00-목차.md) | [다음: 11장. 트랜잭션과 MVCC ▶](ch11-트랜잭션과MVCC.md)

---

인덱스를 아무리 잘 이해해도 PostgreSQL **옵티마이저(Query Planner)**가 실제로 그 인덱스를 사용했는지, 어떤 순서와 알고리즘으로 테이블을 조인했는지 확인하지 않으면 튜닝은 추측에 불과합니다. PostgreSQL은 **`EXPLAIN`** 명령을 통해 쿼리의 내부 실행 계획과 실제 수행 통계를 투명하게 공개합니다.

이 장에서는 `EXPLAIN (ANALYZE, BUFFERS)` 결과를 읽는 법부터, 4가지 주요 스캔 방식, 3가지 조인 알고리즘, 그리고 실전 슬로우 쿼리를 **수백 밀리초에서 수 밀리초로 줄이는 전/후 튜닝 사례**까지 단계별로 분석합니다.

---

## 1. `EXPLAIN (ANALYZE, BUFFERS)` 읽는 법

`EXPLAIN`만 붙이면 옵티마이저가 **예측한 계획(추정치)**만 보여줍니다. 실제 성능 문제를 진단하려면 **`ANALYZE`**와 **`BUFFERS`** 옵션을 함께 붙여야 합니다.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, customer_id, total_amount
FROM orders
WHERE customer_id = 1042
  AND status = 'PAID';
```

> **주의:** `EXPLAIN ANALYZE`는 쿼리를 **실제로 실행**합니다! `UPDATE`, `DELETE`, `INSERT`를 분석할 때는 반드시 트랜잭션으로 감싸고 마지막에 `ROLLBACK;`을 실행해야 데이터가 변경되지 않습니다.
>
> ```sql
> BEGIN;
> EXPLAIN (ANALYZE, BUFFERS) DELETE FROM orders WHERE status = 'CANCELLED';
> ROLLBACK;
> ```

### 출력 항목 해독

```text
Index Scan using idx_orders_cust_status on orders  (cost=0.43..12.68 rows=8 width=20) (actual time=0.041..0.095 rows=11 loops=1)
  Index Cond: ((customer_id = 1042) AND (status = 'PAID'::text))
  Buffers: shared hit=9 read=2
Planning Time: 0.214 ms
Execution Time: 0.132 ms
```

실행 계획 트리는 **가장 안쪽(들여쓰기가 깊은 노드)에서 바깥쪽으로**, 위에서 아래 순서로 읽습니다.

| 항목 | 의미 | 진단 포인트 |
| --- | --- | --- |
| `cost=0.43..12.68` | 시작 비용..전체 완료 비용 (상대 단위, 디스크 페이지 I/O 기준) | 추정치일 뿐 ms 단위가 아님 |
| `rows=8` (왼쪽) | 플래너가 **예측한** 반환 행 수 | 실제 `rows`와 10배 이상 차이 나면 통계 정보(`ANALYZE`) 점검 |
| `actual time=0.041..0.095` | 첫 행 반환 시간..마지막 행 반환 시간 (ms) | `loops`가 크면 `actual time × loops`가 총 시간 |
| `rows=11` (오른쪽) | **실제로** 반환된 행 수 (loop 1회당 평균) | 예측치와 비교해 플래너 오판 여부 확인 |
| `loops=1` | 해당 노드가 반복 실행된 횟수 | Nested Loop 안쪽에서 수만 번 돌고 있으면 병목 의심 |
| `Buffers: shared hit=9 read=2` | 공유 버퍼(메모리) 적중 9페이지, 디스크(OS 캐시 포함) 읽기 2페이지 | PostgreSQL 기본 페이지 크기 = **8KB**. 읽는 페이지 수 최소화 목표 |
| `Planning Time` / `Execution Time` | 계획 수립 시간 / 실제 실행 시간 (ms) | 단순 쿼리에서 Planning Time이 더 크면 인덱스 과다 점검 |

---

## 2. 4가지 핵심 스캔 방식

### 2.1 Seq Scan (순차 스캔)

테이블의 모든 데이터 페이지를 처음부터 끝까지 읽습니다. 흔히 "Seq Scan은 무조건 나쁘다"고 오해하지만, **작은 테이블**이거나 **전체의 10~20% 이상을 반환하는 쿼리**에서는 랜덤 I/O가 많은 Index Scan보다 Seq Scan이 훨씬 빠릅니다.

### 2.2 Index Scan (인덱스 스캔)

인덱스 트리에서 조건에 맞는 항목을 찾은 뒤, 해당 행의 물리적 위치(`ctid`)를 이용해 테이블 힙(Heap) 페이지에 접근해 나머지 컬럼을 읽어옵니다. 반환 행 수가 **전체 대비 적을 때(선택도가 높을 때)** 가장 유리합니다.

### 2.3 Index Only Scan (인덱스 온리 스캔)

쿼리가 요구하는 모든 컬럼이 인덱스에 들어 있어(일반 인덱스 또는 `INCLUDE` 커버링 인덱스) **힙 페이지를 읽지 않고 인덱스만으로 완료**되는 가장 이상적인 스캔입니다.

```text
Index Only Scan using idx_orders_cust_date_cov on orders  (cost=0.43..4.62 rows=10 width=24) (actual time=0.025..0.033 rows=10 loops=1)
  Index Cond: (customer_id = 1042)
  Heap Fetches: 0
  Buffers: shared hit=4
```

여기서 **`Heap Fetches: 0`**이 핵심입니다. 만약 `Heap Fetches` 숫자가 크다면, 해당 페이지들이 가시성 맵(Visibility Map)에 "모든 트랜잭션에 보임(all-visible)"으로 표시되지 않아 결국 힙을 다시 확인했다는 뜻입니다. `VACUUM orders;`를 실행하면 가시성 맵이 갱신되어 `Heap Fetches`가 0으로 줄어듭니다.

### 2.4 Bitmap Index Scan + Bitmap Heap Scan

조건에 맞는 행이 수백~수천 건으로 애매하게 많을 때 PostgreSQL이 자주 선택하는 방식입니다.

1. **Bitmap Index Scan**: 인덱스에서 조건에 맞는 행 위치들을 **비트맵**에 먼저 모아 페이지 번호 순으로 정렬합니다.
2. **Bitmap Heap Scan**: 정렬된 페이지 번호 순으로 힙 페이지를 **한 번씩만 순차적으로** 읽어 랜덤 I/O를 크게 줄입니다.

또한 `WHERE a = 1 OR b = 2`처럼 두 개의 개별 인덱스를 `BitmapOr` / `BitmapAnd`로 결합해 한 번에 처리할 수도 있습니다.

---

## 3. 3가지 조인 알고리즘

PostgreSQL 옵티마이저는 테이블 크기, 인덱스 유무, 조인 조건에 따라 3가지 조인 알고리즘 중 비용이 가장 낮은 것을 고릅니다.

| 알고리즘 | 동작 방식 | 유리한 상황 | 주의할 점 |
| --- | --- | --- | --- |
| **Nested Loop Join** | 외부(outer) 행마다 내부(inner) 테이블을 반복 탐색 | 외부가 매우 작고(수~수백 행), 내부 조인 키에 **인덱스가 있을 때** | 외부 행 수가 많으면 `loops` 폭증으로 재앙적 성능 저하 |
| **Hash Join** | 작은 테이블로 메모리에 해시 테이블 생성 후 큰 테이블을 스캔하며 매칭 | **등가 조인(`=`)**, 중간~대용량 테이블, 조인 키 인덱스가 없을 때 | 해시 테이블이 `work_mem`을 넘으면 디스크(`temp read/written`)로 스필 |
| **Merge Join** | 양쪽을 조인 키로 정렬한 뒤 한 번씩 병합 스캔 | 양쪽이 이미 **인덱스로 정렬되어 있거나** 매우 큰 두 테이블 조인 | 정렬이 안 되어 있으면 별도의 `Sort` 비용 발생 |

`Hash Join` 실행 계획에서 **`Batches: 4`**처럼 배치가 1보다 크고 `Memory Usage`가 높게 보이면 `work_mem`이 부족해 디스크 임시 파일을 사용했다는 신호입니다.

```text
Hash Join  (cost=15420.00..48210.50 rows=250000 width=64) (actual time=182.4..641.2 rows=248912 loops=1)
  Hash Cond: (oi.order_id = o.order_id)
  Buffers: shared hit=12040 read=8410, temp read=4120 written=4120
  ->  Seq Scan on order_items oi ...
  ->  Hash  (cost=9820.00..9820.00 rows=400000 width=24) (actual time=145.1..145.1 rows=400000 loops=1)
        Buckets: 131072  Batches: 4  Memory Usage: 6145kB
```

이런 경우 세션 레벨에서 `SET work_mem = '64MB';`처럼 메모리를 조정하면 `Batches: 1`로 줄어 디스크 스필이 사라지고 속도가 몇 배 빨라집니다. (단, 전역 `work_mem`을 너무 높이면 동시 쿼리 수 × 연산 노드 수만큼 메모리를 소비해 OOM 위험이 있으므로 주의합니다.)

---

## 4. 실전 튜닝 사례: Before & After

### 시나리오

주문 테이블(`orders`, 200만 건)과 주문 상세(`order_items`, 600만 건)에서 **"최근 7일간 특정 고객의 결제 완료 주문과 상품별 금액"**을 조회하는 API가 평균 **380ms**가 걸려 타임아웃 경고가 발생했습니다.

### 원본 쿼리 (Before)

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.order_id, o.ordered_at, oi.product_id, oi.quantity, oi.unit_price
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.customer_id = 84219
  AND o.status = 'PAID'
  AND o.ordered_at::date >= CURRENT_DATE - 7
ORDER BY o.ordered_at DESC;
```

### Before 실행 계획

```text
Sort  (cost=54820.42..54820.45 rows=12 width=36) (actual time=384.112..384.118 rows=9 loops=1)
  Sort Key: o.ordered_at DESC
  Sort Method: quicksort  Memory: 25kB
  Buffers: shared hit=3120 read=21840
  ->  Nested Loop  (cost=0.86..54820.20 rows=12 width=36) (actual time=214.088..384.072 rows=9 loops=1)
        Buffers: shared hit=3120 read=21840
        ->  Seq Scan on orders o  (cost=0.00..54710.00 rows=10 width=20) (actual time=214.041..383.910 rows=4 loops=1)
              Filter: ((customer_id = 84219) AND (status = 'PAID'::text) AND ((ordered_at)::date >= (CURRENT_DATE - 7)))
              Rows Removed by Filter: 1999996
              Buffers: shared hit=3100 read=21830
        ->  Index Scan using idx_order_items_order_id on order_items oi  (cost=0.43..10.90 rows=3 width=20) (actual time=0.025..0.036 rows=2 loops=4)
              Index Cond: (order_id = o.order_id)
              Buffers: shared hit=20 read=10
Planning Time: 0.412 ms
Execution Time: 384.205 ms
```

### 병목 원인 진단

1. `orders` 테이블에서 **`Rows Removed by Filter: 1999996`** — 200만 건을 전부 읽어 4건만 남겼습니다.
2. `o.ordered_at::date >= CURRENT_DATE - 7`처럼 **컬럼을 타입 캐스팅(`::date`)**하여 일반 `ordered_at` 인덱스를 무력화했습니다.
3. `customer_id`, `status`, `ordered_at`을 함께 다루는 복합 인덱스가 없습니다.
4. `Buffers: read=21840` — 약 **170MB**(`21840 × 8KB`)의 데이터를 매번 읽었습니다.

### 개선 조치 (After)

1. ESR 원칙에 맞는 복합 인덱스를 무중단 생성합니다.
2. `::date` 캐스팅을 제거하고 **범위 비교(`>= date_trunc(...)`)**로 쿼리를 재작성해 인덱스를 탈 수 있게 합니다.

```sql
-- 1) ESR 원칙 복합 인덱스 생성 (Equality: customer_id, status -> Range/Sort: ordered_at DESC)
CREATE INDEX CONCURRENTLY idx_orders_cust_status_ordered
ON orders (customer_id, status, ordered_at DESC);

-- 2) SARGable(인덱스 활용 가능) 조건으로 쿼리 수정
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.order_id, o.ordered_at, oi.product_id, oi.quantity, oi.unit_price
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.customer_id = 84219
  AND o.status = 'PAID'
  AND o.ordered_at >= date_trunc('day', now()) - interval '7 days'
ORDER BY o.ordered_at DESC;
```

### After 실행 계획

```text
Nested Loop  (cost=0.86..28.45 rows=11 width=36) (actual time=0.068..0.141 rows=9 loops=1)
  Buffers: shared hit=21
  ->  Index Scan using idx_orders_cust_status_ordered on orders o  (cost=0.43..12.14 rows=4 width=20) (actual time=0.042..0.061 rows=4 loops=1)
        Index Cond: ((customer_id = 84219) AND (status = 'PAID'::text) AND (ordered_at >= (date_trunc('day', now()) - '7 days'::interval)))
        Buffers: shared hit=7
  ->  Index Scan using idx_order_items_order_id on order_items oi  (cost=0.43..4.06 rows=3 width=20) (actual time=0.014..0.018 rows=2 loops=4)
        Index Cond: (order_id = o.order_id)
        Buffers: shared hit=14
Planning Time: 0.356 ms
Execution Time: 0.198 ms
```

### 튜닝 결과 비교

| 지표 | Before | After | 개선 폭 |
| --- | ---: | ---: | ---: |
| Execution Time | 384.205 ms | **0.198 ms** | **약 1,940배 단축** |
| 읽은 버퍼 페이지 | 24,960 (hit+read) | **21 (shared hit)** | **약 1,188배 감소** |
| `orders` 스캔 방식 | Seq Scan (200만 건 필터링) | Index Scan (4건) | 별도 `Sort` 노드 제거 |

---

## 5. 플래너가 엉뚱한 계획을 고를 때 점검 체크리스트

1. **통계 정보 최신화**: 대량 적재/삭제 직후 추정 `rows`와 실제 `rows`가 크게 다르면 `ANALYZE table_name;`을 실행합니다.
2. **SARGable 조건 확인**: `WHERE date_trunc('day', col) = ...`, `WHERE col + 1 = 10`, `WHERE lower(col) = ...`처럼 컬럼을 가공하지 않도록 조건을 우변으로 옮깁니다.
3. **데이터 타입 일치**: `BIGINT` 컬럼에 문자열 `'123'`이나 `NUMERIC`을 바인딩해 암묵적 형변환이 일어나지 않는지 확인합니다.
4. **핵심 설정 점검**: SSD 환경에서 `random_page_cost`(기본 4.0)를 `1.1` 정도로 낮추면 플래너가 불필요하게 Seq Scan을 선호하는 현상을 줄일 수 있습니다.
5. **실행 계획 시각화**: 복잡한 쿼리는 `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)`으로 출력해 `explain.dalibo.com` 같은 시각화 도구로 보면 병목 노드가 한눈에 들어옵니다.

---

## 요약

- 쿼리 튜닝은 항상 **`EXPLAIN (ANALYZE, BUFFERS)`**로 추정 `rows` vs 실제 `rows`, `actual time`, `Buffers (hit/read)`를 확인하는 것에서 시작합니다.
- `ANALYZE`는 쿼리를 실제로 실행하므로 DML 분석 시에는 `BEGIN ... ROLLBACK;`을 반드시 사용합니다.
- 스캔 방식은 **Seq Scan, Index Scan, Index Only Scan(`Heap Fetches: 0`), Bitmap Scan**이 있으며, 조인은 **Nested Loop, Hash Join(`Batches` 주의), Merge Join** 중 선택됩니다.
- 컬럼을 함수나 캐스팅(`::date`)으로 감싸지 않고 ESR 복합 인덱스와 결합하면 실행 시간과 버퍼 I/O를 수백~수천 배 줄일 수 있습니다.

---

## 연습문제

1. `EXPLAIN (ANALYZE, BUFFERS)` 결과에서 `Index Only Scan`이 나왔는데도 `Heap Fetches: 15200`이 출력되었습니다. 이 현상의 원인과 해결 방법을 설명하세요.
2. `Hash Join` 노드에서 `Batches: 8`, `temp read=9400 written=9400`이 나타났습니다. 어떤 병목이 발생했는지와 안전하게 개선하는 방법을 설명하세요.
3. `WHERE created_at::date = '2026-06-01'` 조건을 `created_at` B-Tree 인덱스를 활용할 수 있도록 SARGable하게 수정하세요.
4. 어떤 노드의 `rows` 추정치가 `12`인데 실제 `rows`가 `48000`으로 나왔습니다. 가장 먼저 실행해 볼 명령과 그 이유를 작성하세요.

---

[◀ 이전: 9장. 인덱스 종류와 원리](ch09-인덱스종류와원리.md) | [📖 목차](00-목차.md) | [다음: 11장. 트랜잭션과 MVCC ▶](ch11-트랜잭션과MVCC.md)
