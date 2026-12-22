# 14장. 트랜잭션, ACID와 격리 수준

📖 [◀ 이전: 13장. 데이터베이스 모델링과 정규화](ch13-모델링과정규화.md) | [목차](00-목차.md) | [다음: 15장. 인덱스(Index)와 실행 계획(EXPLAIN) ▶](ch15-인덱스와실행계획.md)

---

김민수가 이서연에게 10만 원을 계좌 이체한다고 상상해 봅시다. 데이터베이스 안에서는 최소 두 개의 SQL 문이 실행됩니다.

1. 김민수 계좌에서 `100,000`원을 차감한다(`UPDATE`).
2. 이서연 계좌에 `100,000`원을 입금한다(`UPDATE`).

만약 1번 문장은 성공했는데 2번 문장 직전에 서버 전원이 나가거나 오류가 발생하면 어떻게 될까요? 김민수의 돈 10만 원은 사라졌는데 이서연의 계좌에는 들어오지 않은 최악의 상황이 벌어집니다. 이런 일을 막기 위해 **여러 SQL 문을 "모두 성공하거나 모두 실패하는 하나의 작업 단위"** 로 묶는 장치가 바로 **트랜잭션(Transaction)** 입니다.

이 장에서는 트랜잭션의 생명주기와 제어 문법, 신뢰성을 보장하는 **ACID 원칙**, 여러 사용자가 동시에 데이터를 다룰 때 발생하는 **동시성 문제와 격리 수준(Isolation Level)**, 그리고 **잠금(Lock)과 교착 상태(Deadlock)** 의 기초를 익힙니다.

## 14.1 트랜잭션 생명주기와 기본 문법

트랜잭션은 다음 네 가지 명령어로 제어합니다.

- `BEGIN` (또는 `START TRANSACTION`): 트랜잭션을 시작합니다.
- `COMMIT`: 지금까지의 변경 사항을 데이터베이스에 영구적으로 확정합니다.
- `ROLLBACK`: 트랜잭션 시작 이후의 모든 변경 사항을 취소하고 이전 상태로 되돌립니다.
- `SAVEPOINT <이름>`: 트랜잭션 중간에 되돌아갈 수 있는 체크포인트를 만듭니다. 이후 `ROLLBACK TO <이름>`으로 그 지점까지만 부분 취소할 수 있습니다.

아래 다이어그램은 트랜잭션이 시작(`Active`)해서 확정(`Committed`)되거나 취소(`Rolled Back`)되는 상태 전이 흐름을 보여 줍니다.

![트랜잭션 생명주기](images/ch14-transaction-lifecycle.svg)

> **참고**: 대부분의 DBMS와 SQL 클라이언트는 기본적으로 **자동 커밋(Autocommit)** 모드입니다. `BEGIN` 없이 실행한 단일 `INSERT`, `UPDATE`, `DELETE` 문은 실행 직후 곧바로 자동 `COMMIT`되어 되돌릴 수 없습니다. 여러 문을 하나로 묶고 싶을 때는 반드시 `BEGIN`으로 명시적 트랜잭션을 여세요. (MySQL은 `START TRANSACTION`, SQLite/PostgreSQL은 `BEGIN`을 주로 사용하며 SQLite의 `BEGIN`은 생략 시 문장 단위 자동 커밋으로 동작합니다.)

### 계좌 이체 예제

실습용 `accounts` 테이블을 만들고 계좌 이체를 트랜잭션으로 감싸 보겠습니다.

```sql
CREATE TABLE accounts (
    account_id BIGINT PRIMARY KEY,
    owner_name VARCHAR(50) NOT NULL,
    balance    INTEGER NOT NULL CHECK (balance >= 0)
);

INSERT INTO accounts VALUES
    (1, '김민수', 500000),
    (2, '이서연', 200000);

-- 정상 이체 트랜잭션
BEGIN;

UPDATE accounts
SET balance = balance - 100000
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 100000
WHERE account_id = 2;

-- 잔액 확인 (현재 트랜잭션 안에서만 보임)
SELECT account_id, owner_name, balance
FROM accounts
ORDER BY account_id;

COMMIT;
```

**`COMMIT` 이후 조회 결과:**

| account_id | owner_name | balance |
|------------|------------|---------|
| 1 | 김민수 | 400000 |
| 2 | 이서연 | 300000 |

만약 두 번째 `UPDATE` 전에 문제가 생겨 `ROLLBACK`을 실행하면 첫 번째 `UPDATE`까지 함께 취소되어 김민수 `500000`, 이서연 `200000` 상태로 돌아갑니다. PostgreSQL처럼 엄격한 트랜잭션 모델에서는 트랜잭션 도중 `CHECK (balance >= 0)` 같은 제약 조건 위반 오류가 한 번 발생하면 트랜잭션이 중단(aborted) 상태가 되어, 이후에는 `ROLLBACK`으로 정리한 뒤 다시 시작해야 합니다.

### `SAVEPOINT`로 부분 롤백하기

트랜잭션 전체를 취소하기는 아깝고, 중간의 특정 작업만 되돌리고 싶을 때 `SAVEPOINT`를 사용합니다.

```sql
BEGIN;

INSERT INTO orders (order_id, customer_id, ordered_at)
VALUES (201, 1, '2025-03-10');

SAVEPOINT sp_before_bonus;

-- 선택 작업: 사은품 재고 차감 시도가 실패했다고 가정
UPDATE products
SET current_price = current_price - 5000
WHERE product_id = 999;

-- 방금 시도한 사은품 관련 작업만 취소
ROLLBACK TO SAVEPOINT sp_before_bonus;

-- 세이브포인트가 필요 없으면 해제
RELEASE SAVEPOINT sp_before_bonus;

-- 주문 생성(201번)은 유지된 채로 확정
COMMIT;
```

`ROLLBACK TO SAVEPOINT sp_before_bonus`를 실행해도 `orders` 테이블에 넣은 `201`번 주문은 살아 있습니다. 단, 아직 `COMMIT` 전이므로 최종적으로 `COMMIT`을 호출해야 데이터베이스에 영구 반영됩니다.

### 주문 생성과 재고 차감 실전 패턴

실무에서는 두 개 이상의 테이블을 동시에 변경하는 경우가 훨씬 많습니다. 예를 들어 온라인 서점에서 주문을 확정할 때는 (1) 주문 헤더 생성, (2) 주문 상세 추가, (3) 상품 재고 차감이 **모두 성공하거나 모두 취소**되어야 합니다.

```sql
BEGIN;

-- 1. 주문 생성
INSERT INTO orders (order_id, customer_id, ordered_at)
VALUES (301, 1, '2025-03-12');

-- 2. 주문 상세 추가
INSERT INTO order_items (order_id, product_id, qty, unit_price)
VALUES (301, 10, 2, 25000);

-- 3. 재고 차감 (CHECK (stock >= 0) 또는 WHERE stock >= 2 조건과 함께 사용)
UPDATE products
SET stock = stock - 2
WHERE product_id = 10
  AND stock >= 2;

-- 애플리케이션에서 UPDATE의 영향받은 행 수가 1인지 확인!
-- 1이면 COMMIT, 0이면(재고 부족) ROLLBACK
COMMIT;
```

만약 3번 `UPDATE`에서 영향받은 행 수가 `0`이라면(다른 고객이 먼저 사 가서 재고가 부족한 상황), 애플리케이션은 즉시 `ROLLBACK`을 호출합니다. 그러면 1번과 2번 `INSERT`까지 깨끗하게 취소되어 "재고는 없는데 주문서만 남은" 데이터 불일치를 막을 수 있습니다.

## 14.2 ACID 원칙

데이터베이스가 신뢰할 수 있는 트랜잭션을 제공하려면 다음 네 가지 성질을 만족해야 합니다. 머리글자를 따서 **ACID** 라고 부릅니다.

| 원칙 | 영문 | 의미 | 계좌 이체 예시 |
|------|------|------|----------------|
| **원자성** | Atomicity | 모두 성공하거나 모두 실패(All or Nothing) | 출금만 성공하고 입금이 실패할 수 없음 |
| **일관성** | Consistency | 트랜잭션 전후로 모든 제약·규칙 유지 | 이체 전후 두 계좌의 잔액 합계는 항상 동일, `balance >= 0` 유지 |
| **격리성** | Isolation | 동시 실행 트랜잭션은 서로 간섭하지 않음 | 이체 도중의 중간 상태를 다른 조회가 보지 못함 |
| **지속성** | Durability | `COMMIT`된 결과는 장애가 나도 유실되지 않음 | `COMMIT` 직후 정전이 나도 이체 내역이 유지됨 |

DBMS는 원자성과 지속성을 지키기 위해 주로 **WAL(Write-Ahead Logging)** 기법을 사용합니다. 실제 데이터 파일을 덮어쓰기 전에 변경 로그를 디스크에 먼저 기록해 두어, 장애가 발생했을 때 완료된 트랜잭션은 복구(Redo)하고 미완료 트랜잭션은 되돌립니다(Undo).

## 14.3 동시성 문제와 세 가지 이상 현상

실제 서비스에서는 수십, 수백 명의 사용자가 동시에 같은 테이블을 읽고 씁니다. **격리성**을 가장 완벽하게 지키려면 모든 트랜잭션을 한 줄로 세워 하나씩 실행하면 되지만, 그러면 성능이 심각하게 떨어집니다. 반대로 격리 수준을 낮추면 동시성은 좋아지지만 다음과 같은 **읽기 이상 현상(Read Phenomena)** 이 나타납니다.

1. **더티 리드(Dirty Read)**: 트랜잭션 A가 수정하고 아직 `COMMIT`하지 않은 데이터를 트랜잭션 B가 읽어 버리는 현상입니다. A가 나중에 `ROLLBACK`하면 B는 존재하지도 않은 "더러운 데이터"를 본 셈이 됩니다.
2. **반복 불가능 읽기(Non-Repeatable Read)**: 트랜잭션 A가 같은 행을 두 번 `SELECT`했는데, 그 사이에 트랜잭션 B가 해당 행을 `UPDATE`(또는 `DELETE`)하고 `COMMIT`해 버려 두 번의 조회 결과가 달라지는 현상입니다.
3. **팬텀 리드(Phantom Read)**: 트랜잭션 A가 같은 `WHERE` 조건으로 두 번 `SELECT`했는데, 그 사이에 트랜잭션 B가 조건에 맞는 새 행을 `INSERT`하고 `COMMIT`해 버려 두 번째 조회에 없던 "유령 행(Phantom)"이 나타나는 현상입니다.

두 트랜잭션의 시간 흐름으로 비교해 보면 이해가 쉽습니다.

| 이상 현상 | 시점 1 (Tx A) | 시점 2 (Tx B) | 시점 3 (Tx A) |
|-----------|---------------|---------------|---------------|
| Dirty Read | — | `UPDATE` (미커밋) | `SELECT` → **미커밋 값 읽음** (이후 Tx B `ROLLBACK`) |
| Non-Repeatable Read | `SELECT` → 잔액 `500000` | `UPDATE` 잔액 `400000` + `COMMIT` | 같은 행 `SELECT` → **`400000`으로 바뀜** |
| Phantom Read | `SELECT ... WHERE city='서울'` → 2건 | `INSERT` 서울 고객 + `COMMIT` | 같은 조건 `SELECT` → **3건으로 늘어남** |

## 14.4 트랜잭션 격리 수준(Isolation Level)

SQL 표준은 성능과 일관성 사이의 균형을 조절할 수 있도록 네 가지 **격리 수준**을 정의합니다.

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read | 동시성 / 성능 |
|-----------|------------|---------------------|--------------|---------------|
| `READ UNCOMMITTED` | 발생 가능 | 발생 가능 | 발생 가능 | 가장 높음 |
| `READ COMMITTED` | 방지 | 발생 가능 | 발생 가능 | 높음 |
| `REPEATABLE READ` | 방지 | 방지 | 발생 가능(표준 기준) | 보통 |
| `SERIALIZABLE` | 방지 | 방지 | 방지 | 가장 낮음 |

DBMS마다 기본 격리 수준과 실제 구현 방식(특히 **MVCC: Multi-Version Concurrency Control**)이 조금씩 다릅니다.

| DBMS | 기본 격리 수준 | 특징 |
|------|----------------|------|
| PostgreSQL | `READ COMMITTED` | `READ UNCOMMITTED`를 지정해도 내부적으로 `READ COMMITTED`처럼 동작하며, `REPEATABLE READ`에서 팬텀 리드도 방지됨 |
| MySQL (InnoDB) | `REPEATABLE READ` | MVCC와 넥스트 키 락(Next-Key Lock)으로 팬텀 리드를 대부분 방지 |
| SQLite | `SERIALIZABLE` (기본 단일 쓰기) | 파일 단위 잠금을 사용하며 WAL 모드에서 읽기와 쓰기 동시성 개선 |

> **참고**: **MVCC(다중 버전 동시성 제어)** 는 데이터를 수정할 때 기존 값을 덮어쓰지 않고 새 버전(스냅샷)을 만들어 보관하는 기술입니다. 덕분에 읽는 쪽(`SELECT`)이 쓰는 쪽(`UPDATE`)을 막지 않고, 쓰는 쪽도 읽는 쪽을 막지 않아 동시성이 크게 높아집니다.

### 격리 수준 설정 SQL (PostgreSQL)

현재 트랜잭션의 격리 수준을 바꾸거나 확인하는 방법은 다음과 같습니다.

```sql
-- 현재 격리 수준 확인 (PostgreSQL)
SHOW transaction_isolation;

-- 특정 트랜잭션에만 REPEATABLE READ 적용
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT COUNT(*) FROM orders WHERE ordered_at = '2025-03-10';
-- 이 사이에 다른 세션이 2025-03-10 주문을 INSERT + COMMIT해도
-- 현재 트랜잭션의 스냅샷에서는 동일한 건수가 조회됩니다.
SELECT COUNT(*) FROM orders WHERE ordered_at = '2025-03-10';

COMMIT;
```

## 14.5 잠금(Lock)과 교착 상태(Deadlock) 기초

격리 수준을 높이기만 한다고 모든 동시성 버그가 자동으로 사라지는 것은 아닙니다. 대표적인 예가 **재고 차감**입니다. 두 사용자가 동시에 마지막 남은 재고 1개를 주문하면, 둘 다 `stock = 1`을 읽은 뒤 각각 `UPDATE`를 시도해 재고가 `-1`이 되는 갱신 손실(Lost Update) 문제가 생길 수 있습니다.

이럴 때 가장 실용적인 해법은 두 가지입니다.

### 1) 비관적 잠금: `SELECT ... FOR UPDATE`

읽는 순간부터 해당 행에 배타적 잠금(Exclusive Lock)을 걸어, 다른 트랜잭션이 수정하지 못하고 대기하게 만듭니다. (PostgreSQL, MySQL 지원)

```sql
BEGIN;

-- product_id = 10 행을 잠그고 현재 재고를 읽음
SELECT stock
FROM products
WHERE product_id = 10
FOR UPDATE;

-- 애플리케이션에서 stock >= 1 확인 후 차감
UPDATE products
SET stock = stock - 1
WHERE product_id = 10;

COMMIT;
```

### 2) 원자적 조건부 `UPDATE` (가장 간단하고 안전)

조회와 수정을 두 번의 문장으로 나누지 않고, `WHERE` 절에 재고 조건을 넣어 한 문장으로 처리하면 잠금 대기 시간을 최소화할 수 있습니다.

```sql
UPDATE products
SET stock = stock - 1
WHERE product_id = 10
  AND stock >= 1;
```

이 쿼리의 **영향받은 행 수(affected rows)** 가 `1`이면 차감 성공, `0`이면 품절입니다.

### 교착 상태(Deadlock)와 예방

**교착 상태(Deadlock)** 는 두 트랜잭션이 서로가 들고 있는 잠금을 기다리며 영원히 멈춰 버리는 현상입니다.

- Tx A: 계좌 `1`번 잠금 획득 → 계좌 `2`번 잠금 대기
- Tx B: 계좌 `2`번 잠금 획득 → 계좌 `1`번 잠금 대기

대부분의 DBMS는 교착 상태를 자동으로 감지해 둘 중 한 트랜잭션을 강제로 `ROLLBACK`시키고 오류를 반환합니다. 하지만 애초에 발생하지 않게 예방하는 습관이 훨씬 중요합니다.

1. **항상 같은 순서로 자원에 접근한다**: 계좌 이체 시 `account_id`가 작은 계좌(`1`번)를 먼저 잠그고 큰 계좌(`2`번)를 잠그도록 규칙을 통일합니다.
2. **트랜잭션을 짧게 유지한다**: 트랜잭션 안에서 외부 API 호출, 파일 I/O, 사용자 입력 대기 같은 느린 작업을 절대 하지 않습니다.
3. **필요한 행만 잠근다**: 인덱스가 없는 조건으로 `FOR UPDATE`를 실행하면 테이블 전체에 불필요한 잠금이 걸릴 수 있습니다.

## 요약

- **트랜잭션**은 여러 SQL 문을 하나로 묶어 모두 성공(`COMMIT`)하거나 모두 취소(`ROLLBACK`)하는 작업 단위이며, `SAVEPOINT`로 부분 롤백이 가능합니다.
- **ACID** 원칙(원자성·일관성·격리성·지속성)은 데이터베이스가 장애와 동시 접근 환경에서도 신뢰성을 유지하는 핵심 기준입니다.
- 격리 수준이 낮으면 **Dirty Read, Non-Repeatable Read, Phantom Read** 같은 이상 현상이 발생할 수 있으며, 4단계 격리 수준으로 성능과 일관성의 균형을 맞춥니다.
- 재고 차감처럼 경쟁이 치열한 작업은 `SELECT ... FOR UPDATE` 또는 조건부 원자적 `UPDATE`로 갱신 손실을 방지합니다.
- **교착 상태(Deadlock)** 를 줄이려면 잠금 순서를 일관되게 유지하고 트랜잭션 길이를 최대한 짧게 가져가세요.

## 연습문제

1. 자동 커밋(Autocommit) 모드에서 `DELETE FROM orders;`를 실행한 뒤 곧바로 `ROLLBACK;`을 실행하면 데이터가 복구될까요? 이유를 설명하세요.
2. `SAVEPOINT`를 사용해 하나의 트랜잭션 안에서 (1) 신규 고객 추가, (2) 임시 주문 추가, (3) 임시 주문만 취소, (4) 신규 고객 추가는 확정하는 SQL 스크립트를 작성하세요.
3. **Non-Repeatable Read**와 **Phantom Read**의 차이를 "두 번의 `SELECT` 사이에 다른 트랜잭션이 수행한 작업"을 기준으로 설명하세요.
4. PostgreSQL에서 두 사용자가 동시에 마지막 1개 남은 상품을 주문할 때, 재고가 `-1`이 되는 것을 막는 원자적 `UPDATE` 문을 작성하고 성공/품절 판별 방법을 설명하세요.
5. 계좌 이체 트랜잭션에서 A→B 이체와 B→A 이체가 동시에 실행될 때 교착 상태(Deadlock)가 발생하지 않도록 방지하는 간단한 설계 규칙을 제안하세요.

---

📖 [◀ 이전: 13장. 데이터베이스 모델링과 정규화](ch13-모델링과정규화.md) | [목차](00-목차.md) | [다음: 15장. 인덱스(Index)와 실행 계획(EXPLAIN) ▶](ch15-인덱스와실행계획.md)
