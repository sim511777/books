# 13장. VACUUM과 저장 구조

[◀ 이전: 12장. 락과 동시성 제어](ch12-락과동시성제어.md) | [📖 목차](00-목차.md) | [다음: 14장. 파티셔닝과 대용량 처리 ▶](ch14-파티셔닝과대용량처리.md)

---

PostgreSQL에서 `UPDATE`나 `DELETE`를 실행하면 기존 행이 즉시 디스크에서 지워지지 않습니다. MVCC 모델 덕분에 기존 버전은 **데드 튜플(Dead Tuple)** 로 남아 이전 트랜잭션 스냅샷에게 계속 보이다가, 더 이상 어떤 트랜잭션도 참조하지 않을 때 비로소 정리 대상이 됩니다. 이 정리 작업을 담당하는 엔진이 바로 **VACUUM** 입니다.

이 장에서는 PostgreSQL의 힙 페이지(Heap Page), 튜플 헤더, TOAST 저장 구조를 먼저 이해한 뒤, 테이블 블로트(Bloat)가 생기는 이유, `VACUUM`과 `VACUUM FULL`의 차이, `autovacuum` 튜닝 전략, 그리고 운영 장애 중 가장 치명적인 **트랜잭션 ID 랩어라운드(Transaction ID Wraparound)** 예방 방법을 다룹니다.

---

## 13.1 힙 페이지, 튜플, TOAST 저장 구조

PostgreSQL은 테이블 데이터를 기본적으로 **8KB(8,192바이트)** 크기의 **페이지(Page, 블록)** 단위로 관리합니다.

```mermaid
flowchart TB
    subgraph Page["힙 페이지 (8KB)"]
        H["Page Header (24B)<br/>LSN, checksum, lower, upper, special"]
        LP["Line Pointer Array (ItemId, 각 4B)<br/>→ 아래쪽 튜플 위치/길이 가리킴"]
        FREE["여유 공간 (Free Space)"]
        TUP["Tuples (실제 행 데이터)<br/>아래에서 위로 채워짐"]
    end
    H --> LP --> FREE --> TUP
```

- **Line Pointer(ItemId)**: 각 행의 물리적 오프셋과 길이를 가리키는 포인터입니다. `ctid`(예: `(0, 1)`)는 `(페이지 번호, 라인 포인터 번호)`를 의미합니다.
- **Tuple Header**: 최소 23바이트이며, MVCC의 핵심인 `xmin`(생성 트랜잭션 ID), `xmax`(삭제/수정 트랜잭션 ID), `t_ctid`(새 버전 위치) 등을 저장합니다.

### 숨겨진 시스템 컬럼으로 직접 확인하기

```sql
CREATE TABLE vacuum_demo (
    id      INT PRIMARY KEY,
    payload TEXT NOT NULL
);

INSERT INTO vacuum_demo VALUES (1, 'initial'), (2, 'second');

SELECT ctid, xmin, xmax, id, payload
FROM vacuum_demo;
```

```text
 ctid  | xmin | xmax | id | payload
-------+------+------+----+---------
 (0,1) |  742 |    0 |  1 | initial
 (0,2) |  742 |    0 |  2 | second
(2 rows)
```

이제 1번 행을 `UPDATE` 해 보겠습니다.

```sql
UPDATE vacuum_demo SET payload = 'updated' WHERE id = 1;

SELECT ctid, xmin, xmax, id, payload
FROM vacuum_demo;
```

```text
 ctid  | xmin | xmax | id | payload
-------+------+------+----+---------
 (0,2) |  742 |    0 |  2 | second
 (0,3) |  743 |    0 |  1 | updated
(2 rows)
```

`(0,1)`은 사라진 것이 아니라 `xmax = 743`으로 마킹된 데드 튜플로 페이지 안에 남아 있으며, 새 버전이 `(0,3)`에 추가되었습니다.

### TOAST (The Oversized-Attribute Storage Technique)

PostgreSQL은 하나의 행이 여러 페이지에 걸쳐 저장되는 것을 허용하지 않습니다. 그래서 큰 `TEXT`, `JSONB`, `BYTEA` 컬럼이 행 크기를 임계치(기본 약 2KB) 이상으로 키우면 **TOAST** 메커니즘이 자동으로 동작합니다.

1. 컬럼 값을 압축(기본 `pglz` 또는 PG 14+ `lz4`)하여 본 페이지에 넣기를 시도합니다.
2. 그래도 크면 값을 약 2KB 조각(Chunk)으로 쪼개어 별도의 **TOAST 테이블**에 저장하고, 본 행에는 포인터(약 18바이트)만 남깁니다.

| TOAST 전략 | 설명 |
| :--- | :--- |
| `PLAIN` | 압축·외부 저장 금지 (고정 길이 타입 기본) |
| `EXTENDED` | 압축 후 그래도 크면 외부 TOAST 테이블 저장 (`TEXT`, `JSONB` 기본) |
| `EXTERNAL` | 압축 없이 외부 저장 (이미 압축된 이미지/영상 `BYTEA`에 유리) |
| `MAIN` | 압축만 시도하고 가능하면 본 페이지 유지 |

```sql
-- 특정 컬럼의 TOAST 압축 전략 확인 및 변경 (PostgreSQL 14+ lz4 지원)
ALTER TABLE vacuum_demo
    ALTER COLUMN payload SET COMPRESSION lz4;

SELECT attname, attstorage, attcompression
FROM pg_attribute
WHERE attrelid = 'vacuum_demo'::regclass
  AND attnum > 0;
```

```text
 attname | attstorage | attcompression
---------+------------+----------------
 id      | p          |
 payload | x          | l
(2 rows)
```

(`p` = PLAIN, `x` = EXTENDED, `l` = lz4)

---

## 13.2 테이블 블로트(Table Bloat)란?

대량 `UPDATE`나 `DELETE` 후 데드 튜플이 정리되면 그 자리는 **테이블 내부의 재사용 가능한 빈 공간**이 됩니다. 그러나 일반 `VACUUM`은 이 공간을 **OS 디스크로 반환하지 않습니다**(파일 끝부분의 완전히 비어 있는 페이지가 잘려나가는 경우 제외).

그 결과 실제 살아 있는 데이터는 1GB인데 디스크 파일은 20GB로 부풀어 오르는 **블로트(Bloat)** 현상이 발생합니다. 블로트가 심해지면:
- 풀 스캔(`Seq Scan`) 시 빈 페이지까지 읽어야 해서 디스크 I/O가 급증합니다.
- 공유 버퍼(`shared_buffers`)가 빈 공간으로 채워져 캐시 히트율이 떨어집니다.
- 인덱스 블로트로 인해 `Index Scan` 효율도 함께 저하됩니다.

### 데드 튜플 및 테이블 크기 확인 쿼리

```sql
SELECT
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    round(100.0 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) AS dead_ratio_pct,
    pg_size_pretty(pg_relation_size(relid))       AS table_size,
    pg_size_pretty(pg_total_relation_size(relid)) AS total_size,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;
```

```text
 schemaname |   relname    | n_live_tup | n_dead_tup | dead_ratio_pct | table_size | total_size | last_autovacuum
------------+--------------+------------+------------+----------------+------------+------------+-----------------
 public     | orders       |    1200000 |     340000 |          22.08 | 412 MB     | 688 MB     | 2026-12-23 ...
 public     | job_queue    |       4500 |      82000 |          94.80 | 64 MB      | 112 MB     | 2026-12-23 ...
```

---

## 13.3 `VACUUM` vs `VACUUM FULL` vs `pg_repack`

| 구분 | 일반 `VACUUM` | `VACUUM FULL` | `pg_repack` (확장) |
| :--- | :--- | :--- | :--- |
| **획득 락** | `SHARE UPDATE EXCLUSIVE` | **`ACCESS EXCLUSIVE` (전체 차단!)** | 순간적 락만 사용 |
| **서비스 중단** | 없음 (읽기/쓰기 가능) | **있음 (읽기/쓰기 모두 차단)** | 거의 없음 (온라인) |
| **디스크 반환** | 원칙적으로 X (내부 재사용) | O (파일 재작성 후 반환) | O (백그라운드 재작성) |
| **인덱스 재작성** | 데드 엔트리만 제거 | 전체 재작성 | 전체 재작성 |
| **추가 디스크 필요** | 거의 없음 | 테이블 크기만큼 추가 필요 | 테이블 크기만큼 추가 필요 |

### 일반 `VACUUM (VERBOSE, ANALYZE)` 실행

```sql
VACUUM (VERBOSE, ANALYZE) vacuum_demo;
```

```text
INFO:  vacuuming "public.vacuum_demo"
INFO:  launched 0 parallel vacuum workers for index cleanup
INFO:  table "vacuum_demo": found 1 removable, 2 nonremovable row versions in 1 out of 1 pages
DETAIL:  0 dead row versions cannot be removed yet, oldest xmin: 744
...
INFO:  analyzing "public.vacuum_demo"
INFO:  "vacuum_demo": scanned 1 of 1 pages, containing 2 live rows and 0 dead rows; 2 rows in sample, 2 estimated total rows
VACUUM
```

`0 dead row versions cannot be removed yet` 메시지는 현재 열려 있는 오래된 트랜잭션 때문에 못 지운 튜플이 없다는 뜻입니다. 만약 이 숫자가 크다면 **장기 실행 트랜잭션이나 `idle in transaction` 세션**을 찾아 종료해야 합니다.

### `VACUUM FULL`의 주의점

`VACUUM FULL`은 테이블 전체를 새로 복사하면서 `ACCESS EXCLUSIVE` 락을 오래 잡으므로 **트래픽이 있는 운영 테이블에서는 절대 함부로 실행하면 안 됩니다.** 점검 시간(Maintenance Window)이나 소규모 테이블에서만 사용하며, 무중단으로 디스크를 회수해야 할 때는 `pg_repack` 확장을 사용합니다.

---

## 13.4 `autovacuum` 동작 원리와 튜닝

PostgreSQL은 백그라운드에서 `autovacuum` 데몬이 자동으로 `VACUUM`과 `ANALYZE`를 수행합니다.

### 기본 실행 임계치 공식

테이블의 데드 튜플 수(`n_dead_tup`)가 아래 값을 넘으면 `autovacuum`이 트리거됩니다.

```text
VACUUM 임계치  = autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × 테이블 행 수
ANALYZE 임계치 = autovacuum_analyze_threshold + autovacuum_analyze_scale_factor × 테이블 행 수
```

기본값은 다음과 같습니다.
- `autovacuum_vacuum_threshold` = `50`
- `autovacuum_vacuum_scale_factor` = `0.2` (20%)
- `autovacuum_analyze_threshold` = `50`
- `autovacuum_analyze_scale_factor` = `0.1` (10%)

### 왜 기본값은 대용량 테이블에서 위험한가?

행이 **1억 건**인 테이블이라면 기본값(`0.2`) 기준으로 **2,000만 건의 데드 튜플이 쌓일 때까지 `autovacuum`이 아예 시작되지 않습니다.** 한번 시작되면 수십 분 동안 I/O를 잡아먹고, 그동안 통계도 낡아서 쿼리 플랜이 망가집니다.

### 실무 튜닝 1: 대용량·고빈도 변경 테이블별 개별 설정

전역 값을 무작정 낮추는 대신 쓰기·수정이 많은 테이블에 직접 설정하는 것이 가장 안전합니다.

```sql
-- 1억 건 규모 테이블: 1%만 변경되어도(또는 5만 건) VACUUM, 0.5%에서 ANALYZE
ALTER TABLE orders SET (
    autovacuum_vacuum_scale_factor = 0.01,
    autovacuum_vacuum_threshold = 50000,
    autovacuum_analyze_scale_factor = 0.005,
    autovacuum_analyze_threshold = 10000
);

-- 작업 큐처럼 행 수는 적지만 UPDATE/DELETE가 극도로 많은 테이블
ALTER TABLE job_queue SET (
    autovacuum_vacuum_scale_factor = 0.0,
    autovacuum_vacuum_threshold = 1000,
    autovacuum_analyze_scale_factor = 0.0,
    autovacuum_analyze_threshold = 500
);
```

### 실무 튜닝 2: `postgresql.conf` 주요 전역 파라미터

| 파라미터 | 기본값 | 실무 권장 방향 |
| :--- | :--- | :--- |
| `autovacuum_max_workers` | `3` | 대형 DB는 `5`~`8`로 상향 |
| `autovacuum_work_mem` | `-1` (`maintenance_work_mem` 따름) | 워커당 `512MB`~`1GB` 지정 |
| `autovacuum_vacuum_cost_limit` | `200` (전 워커 합산!) | SSD/NVMe 환경에서는 `1000`~`2000`으로 상향 |
| `autovacuum_naptime` | `1min` | 고빈도 워크로드는 `15s`~`30s` |

> **참고:** PostgreSQL 13+에서는 `INSERT`만 많이 발생하는 append-only 테이블도 `autovacuum_vacuum_insert_scale_factor`(기본 `0.2`)와 `autovacuum_vacuum_insert_threshold`(기본 `1000`) 덕분에 자동으로 `VACUUM`되어 Visibility Map(인덱스 온리 스캔 가속용)과 Freeze 상태가 갱신됩니다.

---

## 13.5 트랜잭션 ID 랩어라운드 (Transaction ID Wraparound)

PostgreSQL의 트랜잭션 ID(XID)는 **32비트 부호 없는 정수(약 42억 개)** 이며, 원형(모듈러 산술)으로 동작합니다. 어떤 트랜잭션 ID가 다른 ID보다 과거인지 미래인지를 절반 범위인 **약 21억(`2^31`)** 기준으로 판별합니다.

```mermaid
flowchart LR
    A["XID 1 생성<br/>(오래된 행)"] --> B["XID 21억 경과<br/>미동결(Unfrozen) 상태"]
    B --> C["미래 XID로 오인!<br/>데이터가 갑자기 사라짐(데이터 손상)"]
```

이를 막기 위해 PostgreSQL은 오래된 행의 `xmin`을 특수한 **Frozen 상태**로 표시하는 **Anti-Wraparound Vacuum**을 수행합니다. 만약 방치되어 남은 XID 여유분이 **약 300만 개** 이하로 떨어지면, 데이터 손상을 막기 위해 PostgreSQL은 **모든 쓰기 쿼리를 강제 거부**하며 데이터베이스를 멈춥니다.

### XID 나이(Age) 모니터링 쿼리

이 쿼리는 모든 운영 PostgreSQL에서 알람(예: 10억 초과 시 경고, 15억 초과 시 긴급)으로 반드시 모니터링해야 합니다.

```sql
-- 1. 데이터베이스 단위 XID age 확인
SELECT
    datname,
    age(datfrozenxid) AS xid_age,
    round(100.0 * age(datfrozenxid) / 2147483647, 2) AS wraparound_pct
FROM pg_database
ORDER BY xid_age DESC;

-- 2. 현재 DB에서 가장 오래된(age가 큰) 테이블 TOP 10
SELECT
    c.oid::regclass AS table_name,
    age(c.relfrozenxid) AS xid_age,
    pg_size_pretty(pg_total_relation_size(c.oid)) AS total_size
FROM pg_class AS c
WHERE c.relkind IN ('r', 'm')
ORDER BY xid_age DESC
LIMIT 10;
```

```text
 datname | xid_age  | wraparound_pct
---------+----------+----------------
 app_db  | 48219044 |           2.25
 postgres|  1204812 |           0.06
```

### Anti-Wraparound 방해 요소와 대응

- **장기 실행 트랜잭션 / `idle in transaction`**: `VACUUM`이 행을 지우거나 동결하지 못하게 막습니다.
- **방치된 논리/물리 복제 슬롯(Replication Slot)**: `pg_replication_slots`에 `active = false`로 남은 슬롯이 있으면 `xmin` 고정이 풀리지 않을 수 있습니다.
- **대응**: 장애 직전이라면 `VACUUM (FREEZE, VERBOSE) 문제의_테이블;`을 수동 실행하고, `autovacuum_freeze_max_age`(기본 `200,000,000`)를 점검합니다.

---

## 13.6 흔한 실수와 모범 사례

- **실수 1: `autovacuum`을 꺼 두는 것**
  - *해결*: 성능 저하가 걱정되어 `autovacuum = off`로 끄면 블로트와 XID 랩어라운드 장애로 직결됩니다. 절대 끄지 말고 `cost_limit`과 테이블별 `scale_factor`를 조정하세요.
- **실수 2: 주기적으로 `VACUUM FULL`을 크론에 등록**
  - *해결*: 서비스 전체를 멈추게 만듭니다. 일반 `VACUUM`은 `autovacuum`에 맡기고, 꼭 필요한 블로트 회수만 `pg_repack`으로 온라인 수행하세요.
- **실수 3: 대량 `UPDATE`/`DELETE` 후 `ANALYZE` 생략**
  - *해결*: 대량 변경 직후 `ANALYZE 테이블명;`을 실행해 옵티마이저가 최신 통계로 올바른 실행 계획을 세우게 합니다.

---

## 요약

- PostgreSQL은 8KB 힙 페이지 안에 라인 포인터와 튜플을 저장하며, 큰 컬럼은 **TOAST**로 압축·분할 저장합니다.
- `UPDATE`/`DELETE`는 데드 튜플을 남기므로 적절한 정리가 되지 않으면 **블로트(Bloat)** 가 발생합니다.
- 일반 `VACUUM`은 온라인으로 내부 공간을 재사용 가능하게 만들고, `VACUUM FULL`은 `ACCESS EXCLUSIVE` 락을 잡고 파일을 재작성해 OS로 공간을 반환합니다.
- 대용량·고빈도 변경 테이블은 `autovacuum_vacuum_scale_factor`를 낮추거나 고정 `threshold`를 지정해 개별 튜닝합니다.
- `age(datfrozenxid)`와 `age(relfrozenxid)` 모니터링은 **트랜잭션 ID 랩어라운드** 재난을 막는 필수 안전장치입니다.

---

## 연습문제

1. `vacuum_demo` 테이블에서 `ctid`, `xmin`, `xmax`를 조회한 뒤, 한 행을 3번 연속 `UPDATE`하고 `VACUUM (VERBOSE, ANALYZE) vacuum_demo;`를 실행해 `found N removable` 메시지와 최종 `ctid` 변화를 확인하세요.
2. 행이 5,000만 건인 주문 테이블(`orders`)에 대해 데드 튜플이 25만 건 쌓일 때마다 `autovacuum`이 돌도록 `ALTER TABLE ... SET (...)` 구문을 작성하세요.
3. 현재 실습 데이터베이스의 모든 사용자 테이블에 대해 `n_live_tup`, `n_dead_tup`, 데드 튜플 비율, 그리고 `age(relfrozenxid)`를 한 번에 조회하는 모니터링 SQL을 작성하세요.
4. `VACUUM`과 `VACUUM FULL`의 락 수준, 디스크 반환 여부, 서비스 영향도를 비교하고, 운영 DB에서 블로트가 심한 100GB 테이블을 안전하게 줄이는 절차를 정리하세요.

---

[◀ 이전: 12장. 락과 동시성 제어](ch12-락과동시성제어.md) | [📖 목차](00-목차.md) | [다음: 14장. 파티셔닝과 대용량 처리 ▶](ch14-파티셔닝과대용량처리.md)
