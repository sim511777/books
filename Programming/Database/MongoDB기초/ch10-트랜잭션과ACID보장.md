# 10장. 트랜잭션과 ACID 보장

[◀ 이전: Aggregation 심화와 Lookup/Facet](ch09-Aggregation심화와Lookup_Facet.md) | [📖 목차](00-목차.md) | [다음: Change Streams와 시계열 컬렉션 ▶](ch11-ChangeStreams와시계열컬렉션.md)

---

"MongoDB는 트랜잭션을 지원하지 않는다"는 말은 오래된 편견이다. MongoDB는 초기부터 **단일 문서(Single Document) 단위의 원자성(Atomicity)**을 보장해 왔으며, MongoDB 4.0(레플리카 셋)과 4.2(샤드 클러스터)부터는 관계형 데이터베이스와 동일한 **다중 문서 분산 ACID 트랜잭션(Multi-Document ACID Transactions)**을 정식으로 지원한다.

그러나 문서 지향 데이터베이스에서 트랜잭션은 "무조건 남발하는 기본 도구"가 아니다. 올바른 스키마 설계로 단일 문서 원자성을 우선 확보하고, 복수 문서 간 강한 일관성이 **반드시** 필요한 경계에만 트랜잭션을 적용해야 높은 처리량과 정합성을 동시에 달성할 수 있다. 이 장에서는 단일 문서 원자성, Write Concern / Read Concern / Read Preference의 정합성 모델, 다중 문서 트랜잭션 구현, 그리고 충돌 재시도와 성능 튜닝 전략을 다룬다.

## 10.1 단일 문서 원자성과 트랜잭션이 필요한 순간

MongoDB에서 단일 문서에 대한 쓰기 작업(`insertOne`, `updateOne`, `findOneAndUpdate`, `deleteOne`)은 내부에 중첩된 배열이나 서브도큐먼트를 몇 개 수정하든 **항상 원자적**이다. 따라서 "주문 문서 내부에 주문 상품 목록과 배송 상태를 함께 임베딩"하면 단일 쓰기 연산만으로 트랜잭션 없이도 ACID 수준의 원자성을 확보할 수 있다.

반면 다음과 같은 상황에서는 여러 컬렉션(또는 여러 문서)을 동시에 갱신해야 하므로 다중 문서 트랜잭션이 필요하다.

- **계좌 이체**: 출금 계좌 잔액 차감 + 입금 계좌 잔액 증가 + 이체 원장 기록
- **주문 생성과 재고 차감**: `orders` 컬렉션 삽입 + `products` 컬렉션 재고 수량 차감 (재고 부족 시 전체 롤백)
- **결제와 포인트 적립**: `payments` 상태 변경 + `members` 포인트 가감

> [!NOTE]
> **트랜잭션의 전제 조건**
> MongoDB의 다중 문서 트랜잭션은 내부적으로 Oplog와 스냅샷 격리를 사용하므로 **Replica Set 또는 Sharded Cluster** 환경에서만 실행할 수 있다. 단일 standalone 노드로 띄운 개발 환경에서는 `Transaction numbers are only allowed on a replica set member or mongos` 오류가 발생한다. 로컬에서도 `rs.initiate()`로 단일 노드 레플리카 셋을 구성하면 트랜잭션을 그대로 실습할 수 있다.

---

## 10.2 Read/Write Concern과 Read Preference

트랜잭션을 제대로 이해하려면 MongoDB가 분산 환경에서 일관성과 내구성을 제어하는 세 가지 축인 **Write Concern**, **Read Concern**, **Read Preference**를 먼저 정리해야 한다.

```mermaid
sequenceDiagram
    participant App as 애플리케이션
    participant P as Primary
    participant S1 as Secondary 1
    participant S2 as Secondary 2
    App->>P: Write (w: "majority", j: true)
    P->>P: WiredTiger 저널 기록
    P-->>S1: Oplog 복제
    P-->>S2: Oplog 복제
    S1-->>P: 복제 완료 ACK
    Note over P,S1: 과반수(Primary+S1 = 2/3) 확정
    P-->>App: Write ACK 반환
```

### Write Concern (`w`, `j`, `wtimeout`)

쓰기 작업이 몇 대의 멤버에 복제되고 저널에 기록된 뒤 성공을 응답할지 결정한다.

| 옵션 | 설명 | 특징 |
| --- | --- | --- |
| `w: 1` | Primary에만 반영되면 즉시 응답 | 지연은 짧지만 장애 시 롤백 가능 |
| `w: "majority"` | 데이터 보유 멤버의 과반수에 반영 후 응답 | **롤백 방지**, 운영 환경 권장 기본값 |
| `j: true` | 디스크 저널(Journal)에 기록 완료 후 응답 | 전원 차단 등 크래시 내구성 강화 |
| `wtimeout` | 복제 대기 제한 시간(ms) | 무한 블로킹 방지 |

### Read Concern (`level`)

읽기 작업이 어떤 일관성 수준의 데이터를 볼 수 있는지 결정한다.

| 레벨 | 설명 | 트랜잭션/운영 적합성 |
| --- | --- | --- |
| `"local"` | 현재 멤버의 최신 데이터 반환 (롤백 가능 데이터 포함) | 기본값(일반 조회) |
| `"majority"` | 과반수 멤버에 확정된 데이터만 반환 | 롤백되지 않는 안정적 읽기 |
| `"linearizable"` | 읽기 시작 시점 이전에 완료된 모든 과반수 쓰기를 반영 | Primary 전용, 강한 일관성 필요 시 |
| `"snapshot"` | **트랜잭션 시작 시점의 일관된 스냅샷**을 읽음 | 다중 문서 트랜잭션 권장 |

> [!TIP]
> **데이터 정합성의 황금 조합**
> 다중 문서 트랜잭션에서는 **`readConcern: { level: "snapshot" }`** 과 **`writeConcern: { w: "majority" }`** 조합을 사용해야 장애·롤백 상황에서도 완벽한 ACID 격리와 내구성을 유지할 수 있다. 또한 MongoDB 5.0+부터 클러스터 기본 Write Concern은 `"majority"`로 설정되어 있다.

---

## 10.3 `mongosh`로 실습하는 다중 문서 트랜잭션

계좌 이체 시나리오를 통해 트랜잭션의 시작, 커밋, 중단(롤백) 흐름을 직접 확인해 보자.

### 테스트 데이터 생성

```javascript
db.accounts.drop();
db.ledger.drop();

db.accounts.insertMany([
  { accountId: "ACC-A", owner: "김민수", balance: 1000000 },
  { accountId: "ACC-B", owner: "이서연", balance: 200000 }
]);
```

### Core API (`startSession` / `startTransaction` / `commitTransaction` / `abortTransaction`)

```javascript
function transferFunds(fromId, toId, amount) {
  const session = db.getMongo().startSession();
  const accountsCol = session.getDatabase(db.getName()).accounts;
  const ledgerCol = session.getDatabase(db.getName()).ledger;

  try {
    session.startTransaction({
      readConcern: { level: "snapshot" },
      writeConcern: { w: "majority", j: true },
      readPreference: "primary"
    });

    // 1. 출금 계좌 잔액 확인 및 차감 (조건부 업데이트로 음수 잔액 방지)
    const debitResult = accountsCol.updateOne(
      { accountId: fromId, balance: { $gte: amount } },
      { $inc: { balance: -amount } }
    );

    if (debitResult.modifiedCount !== 1) {
      throw new Error(`출금 실패: 계좌(${fromId})가 없거나 잔액이 부족합니다.`);
    }

    // 2. 입금 계좌 잔액 증가
    const creditResult = accountsCol.updateOne(
      { accountId: toId },
      { $inc: { balance: amount } }
    );

    if (creditResult.modifiedCount !== 1) {
      throw new Error(`입금 실패: 계좌(${toId})를 찾을 수 없습니다.`);
    }

    // 3. 이체 원장 기록
    ledgerCol.insertOne({
      from: fromId,
      to: toId,
      amount: amount,
      createdAt: new Date()
    });

    // 모든 작업이 성공하면 커밋
    session.commitTransaction();
    print(`이체 완료: ${fromId} -> ${toId} (${amount}원)`);
  } catch (err) {
    // 예외 발생 시 전체 롤백
    if (session.inTransaction()) {
      session.abortTransaction();
    }
    print(`트랜잭션 롤백: ${err.message}`);
  } finally {
    session.endSession();
  }
}

// 정상 이체 실행
transferFunds("ACC-A", "ACC-B", 300000);

// 잔액 부족으로 롤백되는 케이스
transferFunds("ACC-B", "ACC-A", 9999999);

db.accounts.find().toArray();
```

실행 결과:

```text
이체 완료: ACC-A -> ACC-B (300000원)
트랜잭션 롤백: 출금 실패: 계좌(ACC-B)가 없거나 잔액이 부족합니다.
[
  { _id: ObjectId('...'), accountId: 'ACC-A', owner: '김민수', balance: 700000 },
  { _id: ObjectId('...'), accountId: 'ACC-B', owner: '이서연', balance: 500000 }
]
```

> [!WARNING]
> **트랜잭션 컨텍스트를 반드시 전달하자**
> `session.getDatabase(...)`가 아닌 일반 `db.accounts.updateOne(...)`을 호출하면 해당 연산은 **트랜잭션 밖에서 즉시 커밋**된다. 애플리케이션 드라이버(Node.js, Python, Java 등)에서는 모든 CRUD 호출 옵션에 `{ session }`을 명시적으로 넘겨야 한다.

---

## 10.4 일시적 오류 재시도와 Callback API

분산 환경에서 트랜잭션은 다음과 같은 이유로 일시적으로 실패할 수 있다.

- **`TransientTransactionError`**: 두 트랜잭션이 같은 문서를 동시에 수정하여 Write Conflict가 발생하거나, 일시적 Primary 선출(Election)이 발생한 경우 → **트랜잭션 전체를 처음부터 재시도**
- **`UnknownTransactionCommitResult`**: 커밋 응답을 받는 도중 네트워크가 끊겨 성공 여부를 모르는 경우 → **커밋만 안전하게 재시도**

Node.js, Java, Python, Go 등 공식 드라이버가 제공하는 **`session.withTransaction(callback, options)` (Callback API)**는 이 두 가지 오류 라벨을 자동으로 감지하여 **최대 120초 동안 지수 백오프 없이 안전하게 재시도**한다. 실무 애플리케이션에서는 Core API 대신 `withTransaction()`을 사용하는 것이 표준 권장 사항이다.

```javascript
// Node.js 공식 드라이버(mongodb v6+)에서의 표준 패턴 예시
await session.withTransaction(async () => {
  const debit = await accounts.updateOne(
    { accountId: fromId, balance: { $gte: amount } },
    { $inc: { balance: -amount } },
    { session }
  );
  if (debit.modifiedCount !== 1) {
    throw new Error("INSUFFICIENT_FUNDS");
  }
  await accounts.updateOne(
    { accountId: toId },
    { $inc: { balance: amount } },
    { session }
  );
  await ledger.insertOne(
    { from: fromId, to: toId, amount, createdAt: new Date() },
    { session }
  );
}, {
  readConcern: { level: "snapshot" },
  writeConcern: { w: "majority" },
  readPreference: "primary"
});
```

> [!IMPORTANT]
> **콜백 함수의 멱등성(Idempotency)과 부수효과 금지**
> `withTransaction()`은 충돌 시 콜백을 여러 번 재실행할 수 있다. 따라서 콜백 내부에는 **외부 API 호출, 이메일 발송, 메시지 큐 발행 같은 비DB 부수효과(Side Effect)를 절대 넣지 말아야 한다.** 외부 알림은 트랜잭션 커밋이 완전히 성공한 뒤에(또는 11장의 Change Streams / Outbox 패턴을 통해) 처리한다.

---

## 10.5 트랜잭션 제약 사항과 성능 모범 사례

트랜잭션을 운영 환경에 안정적으로 적용하기 위해 반드시 지켜야 할 규칙과 한계는 다음과 같다.

| 제약/권장 항목 | 내용 |
| --- | --- |
| 기본 실행 시간 한도 | **`transactionLifetimeLimitSeconds` 기본 60초** (초과 시 자동 abort) |
| 잠금 획득 대기 시간 | `maxTransactionLockRequestTimeoutMillis` 기본 5ms (충돌 시 즉시 재시도 유도) |
| 변경 가능한 작업 수 | 단일 트랜잭션이 수정하는 문서 수와 Oplog 크기는 작을수록 유리 (수백 건 이하 권장) |
| 허용되지 않는 작업 | 인덱스 생성/삭제(`createIndex`), 일부 관리 명령 등 DDL 성격 작업 |
| 샤드 클러스터 제약 | 트랜잭션 시작 전 모든 참여 컬렉션과 인덱스가 존재해야 함 (4.4+에서는 암묵적 컬렉션 생성 허용) |

### 운영 체크리스트

1. **트랜잭션은 짧게 유지한다**: 외부 네트워크 호출이나 사용자 입력 대기 시간을 트랜잭션 안에 포함하지 않는다.
2. **수정할 문서를 먼저 검증/잠근다**: 경쟁이 심한 자원(예: 인기 상품 재고)은 조건부 업데이트(`stock: { $gte: qty }`)로 충돌을 조기에 검출한다.
3. **모니터링 지표를 추적한다**: `db.serverStatus().transactions`에서 `currentActive`, `totalAborted`, `totalCommitted` 수치를 확인해 충돌 급증 여부를 감시한다.
4. **대량 배치에는 트랜잭션을 쓰지 않는다**: 수만~수백만 건의 마이그레이션은 멱등한 청크 단위 `bulkWrite`로 나누어 처리하는 것이 훨씬 빠르고 안전하다.

---

## 요약

- MongoDB는 단일 문서 쓰기 원자성을 기본으로 제공하며, 4.0/4.2부터 Replica Set과 Sharded Cluster에서 다중 문서 ACID 트랜잭션을 지원한다.
- **`readConcern: "snapshot"` + `writeConcern: "majority"`** 조합은 장애·롤백 상황에서도 강한 격리와 내구성을 보장한다.
- Core API(`startTransaction`/`commitTransaction`/`abortTransaction`)는 흐름 제어에 유용하지만, 애플리케이션 실무에서는 자동 재시도를 내장한 **`withTransaction()` Callback API**가 표준이다.
- 트랜잭션 콜백은 재실행될 수 있으므로 외부 부수효과를 포함하지 말고, 실행 시간을 수십 밀리초 이내로 짧게 유지하며, 대량 배치에는 사용하지 않는다.

## 연습문제

1. `orders`, `products`, `customers` 컬렉션을 이용해 **주문 생성 트랜잭션** 함수를 `mongosh`로 작성하라. (재고 확인 및 차감 → 주문 문서 삽입 → 고객 포인트 적립 순으로 구성하고, 재고 부족 시 전체 롤백되는지 검증하라.)
2. `writeConcern: { w: 1 }`과 `writeConcern: { w: "majority", j: true }`의 차이를 장애/네트워크 파티션 시나리오를 들어 설명하라.
3. `withTransaction()` 콜백 내부에서 결제 PG사 HTTP API를 호출하면 어떤 문제가 발생할 수 있는지 분석하고, 이를 안전하게 분리하는 아키텍처 대안(Outbox 패턴 등)을 제시하라.
4. 로컬 단일 노드 레플리카 셋에서 두 개의 `mongosh` 세션을 열고, 동일한 `accountId` 문서를 동시에 수정하는 트랜잭션을 실행해 Write Conflict 오류와 `TransientTransactionError` 라벨이 어떻게 발생하는지 관찰하라.

---

[◀ 이전: Aggregation 심화와 Lookup/Facet](ch09-Aggregation심화와Lookup_Facet.md) | [📖 목차](00-목차.md) | [다음: Change Streams와 시계열 컬렉션 ▶](ch11-ChangeStreams와시계열컬렉션.md)
