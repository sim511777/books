# 11장. 트랜잭션과 MVCC

[◀ 이전: 10장. 실행 계획과 EXPLAIN 분석](ch10-실행계획과EXPLAIN분석.md) | [📖 목차](00-목차.md) | [다음: 12장. 락과 동시성 제어 ▶](ch12-락과동시성제어.md)

---

수백 명의 사용자가 동시에 계좌를 이체하고 재고를 차감하는 환경에서도 데이터가 깨지지 않으려면 **트랜잭션(Transaction)**과 **동시성 제어**가 필수입니다. PostgreSQL은 **"읽기는 쓰기를 막지 않고, 쓰기는 읽기를 막지 않는다"**는 철학을 **MVCC(Multi-Version Concurrency Control, 다중 버전 동시성 제어)**로 구현합니다.

이 장에서는 트랜잭션의 ACID 속성, PostgreSQL MVCC의 내부 구조(`xmin`/`xmax`와 튜플 버전), 4가지 격리 수준과 **`REPEATABLE READ`**, **SSI 기반 `SERIALIZABLE`**, 그리고 실무에서 놓치기 쉬운 **Write Skew(쓰기 왜곡)** 이상 현상까지 자세히 다룹니다.

---

## 1. 트랜잭션과 ACID

트랜잭션은 **모두 성공하거나(`COMMIT`) 모두 실패해 원상 복구(`ROLLBACK`)되는 논리적 작업 단위**입니다.

| 속성 | 영문 | 의미 |
| --- | --- | --- |
| **원자성** | Atomicity | 트랜잭션 내 연산은 전부 반영되거나 전혀 반영되지 않음 |
| **일관성** | Consistency | 트랜잭션 전후로 PK/FK/CHECK/UNIQUE 등 모든 무결성 규칙 유지 |
| **격리성** | Isolation | 동시에 실행되는 트랜잭션들이 서로의 중간 상태에 간섭하지 않음 |
| **지속성** | Durability | `COMMIT`이 완료된 데이터는 장애/재시작 후에도 WAL을 통해 보존 |

```sql
BEGIN;

UPDATE accounts SET balance = balance - 10000 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 10000 WHERE account_id = 2;

-- 중간 지점 복구가 필요하면 SAVEPOINT 활용
SAVEPOINT sp_before_log;
INSERT INTO transfer_logs (from_id, to_id, amount) VALUES (1, 2, 10000);
-- 문제가 생기면 ROLLBACK TO SAVEPOINT sp_before_log;

COMMIT;
```

---

## 2. PostgreSQL MVCC 구조와 `xmin`/`xmax`

![PostgreSQL MVCC 구조](images/ch11-mvcc.svg)

PostgreSQL은 `UPDATE`를 수행할 때 기존 행을 제자리에서 덮어쓰지 않고 **새로운 버전의 행(튜플, tuple)을 추가**합니다. `DELETE` 역시 행을 물리적으로 지우지 않고 **삭제 표시**만 남깁니다. 각 행의 숨겨진 시스템 컬럼이 이 버전을 구분합니다.

- **`xmin`**: 이 행 버전을 **생성(`INSERT` 또는 `UPDATE`의 새 버전)**한 트랜잭션 ID(XID)
- **`xmax`**: 이 행 버전을 **삭제하거나 수정(`DELETE` 또는 `UPDATE`의 이전 버전)**한 트랜잭션 ID(XID). 살아 있는 행은 `0`
- **`ctid`**: 테이블 내 `(페이지 번호, 행 오프셋)` 형태의 물리적 위치

### 실습으로 `xmin`, `xmax`, `ctid` 확인하기

```sql
CREATE TABLE accounts (
    account_id BIGINT PRIMARY KEY,
    owner      TEXT NOT NULL,
    balance    INTEGER NOT NULL
);

INSERT INTO accounts VALUES (1, '김철수', 50000);

SELECT ctid, xmin, xmax, account_id, owner, balance
FROM accounts;
```

```text
 ctid  | xmin | xmax | account_id | owner  | balance
-------+------+------+------------+--------+---------
 (0,1) |  742 |    0 |          1 | 김철수 |   50000
(1 row)
```

이제 `balance`를 업데이트하고 다시 확인해 보겠습니다.

```sql
UPDATE accounts SET balance = 40000 WHERE account_id = 1;

SELECT ctid, xmin, xmax, account_id, owner, balance
FROM accounts;
```

```text
 ctid  | xmin | xmax | account_id | owner  | balance
-------+------+------+------------+--------+---------
 (0,2) |  743 |    0 |          1 | 김철수 |   40000
(1 row)
```

`ctid`가 `(0,1)`에서 `(0,2)`로 바뀌고 `xmin`이 새 트랜잭션 ID(`743`)로 갱신되었습니다. 이때 이전 버전 `(0,1)`은 즉시 사라지지 않고, **`xmin=742, xmax=743`**인 상태로 힙 페이지에 남아 **트랜잭션 743 시작 전에 스냅샷을 찍은 오래된 조회 트랜잭션**에게 계속 `50000`을 보여줍니다.

모든 트랜잭션이 더 이상 `(0,1)`을 볼 필요가 없어지면, 이 튜플은 **데드 튜플(Dead Tuple)**이 되며 백그라운드의 **Autovacuum**이 나중에 재사용 가능하도록 회수합니다. (이 과정 때문에 오래된 미종료 트랜잭션 `idle in transaction`은 테이블 비대화 Bloat의 주원인이 됩니다.)

---

## 3. 트랜잭션 격리 수준(Isolation Levels)

SQL 표준은 4가지 격리 수준을 정의하며, PostgreSQL은 각 수준에서 다음과 같은 현상을 방지합니다.

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read | Serialization Anomaly (예: Write Skew) |
| --- | :---: | :---: | :---: | :---: |
| `READ UNCOMMITTED` *(PostgreSQL에서는 `READ COMMITTED`와 동일)* | 불가 | 발생 가능 | 발생 가능 | 발생 가능 |
| **`READ COMMITTED`** *(기본값)* | 불가 | 발생 가능 | 발생 가능 | 발생 가능 |
| **`REPEATABLE READ`** | 불가 | 불가 | 불가 *(표준보다 강력)* | **발생 가능** |
| **`SERIALIZABLE`** *(SSI 기반)* | 불가 | 불가 | 불가 | **불가** |

PostgreSQL은 `READ UNCOMMITTED`를 선택해도 내부적으로 **`READ COMMITTED`**로 동작하므로, 어떤 격리 수준에서도 커밋되지 않은 데이터(Dirty Read)를 읽지 않습니다.

### 3.1 `READ COMMITTED` (기본값)

트랜잭션 내 **각 SQL 문장(statement)이 시작될 때마다** 새로운 스냅샷을 찍습니다. 따라서 같은 트랜잭션 안에서 동일한 `SELECT`를 두 번 실행했을 때, 그 사이에 다른 트랜잭션이 `COMMIT`한 변경 내용이 보일 수 있습니다(Non-Repeatable Read / Phantom Read).

### 3.2 `REPEATABLE READ`

**트랜잭션의 첫 번째 SQL 문장이 실행될 때** 단 한 번만 스냅샷을 찍고 트랜잭션이 끝날 때까지 동일한 데이터를 바라봅니다. PostgreSQL의 MVCC 구현 덕분에 `REPEATABLE READ`는 표준 요구사항 이상으로 Phantom Read까지 방지합니다.

또한 두 트랜잭션이 **같은 행**을 동시에 수정하려 하면 두 번째 트랜잭션은 커밋 시점에 실패합니다.

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
UPDATE accounts SET balance = balance - 5000 WHERE account_id = 1;
-- 만약 다른 REPEATABLE READ 트랜잭션이 먼저 같은 행을 수정해 COMMIT했다면:
-- ERROR:  could not serialize access due to concurrent update
```

### 3.3 `SERIALIZABLE` (SSI: Serializable Snapshot Isolation)

PostgreSQL은 성능이 떨어지는 전통적 락 방식(2PL) 대신 **SSI(Serializable Snapshot Isolation)** 알고리즘을 사용합니다. 스냅샷으로 읽기는 계속 논블로킹으로 유지하면서, 트랜잭션 간 읽기-쓰기 의존성 그래프(`rw-antidependency`)를 추적해 직렬화 순서가 깨질 위험이 있는 사이클을 감지하면 한쪽 트랜잭션을 중단시킵니다.

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
-- ... 비즈니스 로직 ...
COMMIT;
-- 직렬화 충돌 감지 시:
-- ERROR:  could not serialize access due to read/write dependencies among transactions
-- HINT:  The transaction might succeed if retried.
```

> **핵심:** `REPEATABLE READ`와 `SERIALIZABLE`을 사용할 때는 애플리케이션 계층에 **SQLSTATE `40001`(serialization_failure) 발생 시 트랜잭션을 재시도(retry)하는 로직**이 반드시 있어야 합니다.

---

## 4. `REPEATABLE READ`도 막지 못하는 Write Skew(쓰기 왜곡)

**Write Skew**는 두 트랜잭션이 **같은 조건의 데이터를 읽은 뒤, 서로 다른 행을 수정**하여 전체 비즈니스 불변식이 깨지는 현상입니다.

### 상황 예시: 최소 1명의 당직 의사 유지 규칙

병원 당직 테이블(`on_call_doctors`)에 두 명의 의사(`Alice`, `Bob`)가 근무 중입니다. 규칙상 **"최소 1명은 반드시 당직(`on_call = true`)이어야 한다"**고 가정합니다.

```sql
CREATE TABLE on_call_doctors (
    doctor_id INTEGER PRIMARY KEY,
    name      TEXT NOT NULL,
    on_call   BOOLEAN NOT NULL
);

INSERT INTO on_call_doctors VALUES (1, 'Alice', true), (2, 'Bob', true);
```

두 의사가 동시에 `REPEATABLE READ` 격리 수준으로 당직 취소를 시도합니다.

| 시간 | 세션 A (`Alice`) | 세션 B (`Bob`) |
| --- | --- | --- |
| T1 | `BEGIN ISOLATION LEVEL REPEATABLE READ;` | `BEGIN ISOLATION LEVEL REPEATABLE READ;` |
| T2 | `SELECT count(*) FROM on_call_doctors WHERE on_call;` → **2** | `SELECT count(*) FROM on_call_doctors WHERE on_call;` → **2** |
| T3 | (2명이므로 취소 가능 판단) `UPDATE on_call_doctors SET on_call = false WHERE doctor_id = 1;` | (2명이므로 취소 가능 판단) `UPDATE on_call_doctors SET on_call = false WHERE doctor_id = 2;` |
| T4 | `COMMIT;` → **성공!** | `COMMIT;` → **성공!** |

결과를 조회해 보면 **두 명 모두 `false`**가 되어 병원에 당직 의사가 한 명도 없는 심각한 버그가 발생합니다!

```sql
SELECT * FROM on_call_doctors;
```

```text
 doctor_id | name  | on_call
-----------+-------+---------
         1 | Alice | f
         2 | Bob   | f
(2 rows)
```

세션 A는 `doctor_id = 1`, 세션 B는 `doctor_id = 2`로 **서로 다른 행**을 수정했기 때문에 `REPEATABLE READ`의 동시 수정 감지(row conflict)에 걸리지 않았습니다.

### 해결 방법 2가지

1. **`SERIALIZABLE` 격리 수준 사용**: 세션 A와 B 모두 `BEGIN ISOLATION LEVEL SERIALIZABLE;`로 실행하면, T4 시점에 세션 B가 아래와 같이 실패하며 규칙이 지켜집니다.
   ```text
   ERROR:  could not serialize access due to read/write dependencies among transactions
   DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
   ```
2. **비관적 락(`SELECT ... FOR UPDATE`)**: 읽는 시점에 관련 행에 명시적 잠금을 겁니다.
   ```sql
   BEGIN;
   SELECT doctor_id FROM on_call_doctors WHERE on_call FOR UPDATE;
   -- 여기서 현재 당직 인원을 다시 확인한 뒤 2명 이상일 때만 UPDATE
   UPDATE on_call_doctors SET on_call = false WHERE doctor_id = 1;
   COMMIT;
   ```

(명시적 락과 데드락 대응 전략은 다음 **12장. 락과 동시성 제어**에서 더 자세히 다룹니다.)

---

## 5. 트랜잭션 사용 시 주의할 실무 수칙

1. **트랜잭션을 최대한 짧게 유지하세요.** 트랜잭션 안에 외부 HTTP API 호출, 결제 게이트웨이 대기, 이메일 발송을 절대 넣지 마세요.
2. **`idle in transaction`을 방치하지 마세요.** 방치된 트랜잭션은 `VACUUM`을 막아 테이블 비대화(Bloat)와 락 대기를 유발합니다. 운영 DB에는 타임아웃을 설정하는 것이 안전합니다.
   ```sql
   ALTER SYSTEM SET idle_in_transaction_session_timeout = '30s';
   ```
3. **`40001` 오류에 대한 재시도 로직을 준비하세요.** `REPEATABLE READ` 또는 `SERIALIZABLE`을 쓰는 코드는 멱등성(idempotency)을 갖추고 제한된 횟수만큼 재시도해야 합니다.
4. **현재 트랜잭션 ID 확인**: 디버깅 시 현재 세션의 트랜잭션 ID는 `pg_current_xact_id()`(PostgreSQL 13+, 이전 버전은 `txid_current()`)로 확인할 수 있습니다.

---

## 요약

- PostgreSQL의 **MVCC**는 `UPDATE`/`DELETE` 시 기존 행을 덮어쓰지 않고 **`xmin`/`xmax`**로 버전을 관리하여 **읽기와 쓰기가 서로 차단하지 않도록** 합니다.
- 정리되지 않은 이전 버전 튜플(데드 튜플)은 **Autovacuum**이 회수합니다.
- 기본 격리 수준은 **`READ COMMITTED`**이며, **`REPEATABLE READ`**는 트랜잭션 시작 시점의 스냅샷을 유지해 Non-Repeatable Read와 Phantom Read를 방지합니다.
- 서로 다른 행을 수정해 불변식이 깨지는 **Write Skew**는 `REPEATABLE READ`로 막을 수 없으며, **SSI 기반 `SERIALIZABLE`** 또는 `SELECT ... FOR UPDATE`로 해결해야 합니다.
- `REPEATABLE READ`/`SERIALIZABLE` 사용 시에는 **SQLSTATE `40001` 재시도 로직**이 필수입니다.

---

## 연습문제

1. `accounts` 테이블에 행을 하나 `INSERT`한 뒤 `UPDATE`를 실행했을 때 `ctid`, `xmin`, `xmax`가 어떻게 변하는지 설명하세요.
2. 한 개발자가 외부 PG사 결제 API 호출(평균 2~5초 소요)을 `BEGIN ... COMMIT` 블록 안에 넣어 두었습니다. MVCC와 운영 안정성 관점에서 어떤 문제가 발생할 수 있는지 2가지 이상 설명하세요.
3. 두 사용자가 동시에 서로 다른 행을 수정해 비즈니스 규칙이 깨지는 이상 현상의 이름을 쓰고, 이를 해결하는 두 가지 방법을 비교하세요.
4. `REPEATABLE READ` 격리 수준에서 `ERROR: could not serialize access due to concurrent update`가 발생했을 때 애플리케이션은 어떻게 대응해야 하는지 설명하세요.

---

[◀ 이전: 10장. 실행 계획과 EXPLAIN 분석](ch10-실행계획과EXPLAIN분석.md) | [📖 목차](00-목차.md) | [다음: 12장. 락과 동시성 제어 ▶](ch12-락과동시성제어.md)
