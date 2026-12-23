# 14장. Sharding과 수평 확장

[◀ 이전: 13장. Replica Set과 고가용성](ch13-ReplicaSet과고가용성.md) | [📖 목차](00-목차.md) | [다음: 15장. 보안, 인증, 접근 제어 ▶](ch15-보안_인증_접근제어.md)

---

Replica Set은 **고가용성(HA)** 과 일정 수준의 **읽기 확장**을 제공하지만, 모든 데이터가 각 노드에 그대로 복제되므로 **디스크 용량과 쓰기 처리량(Write Throughput)** 은 여전히 단일 Primary 노드의 한계에 묶입니다.

데이터 크기가 수 TB를 넘어가거나, 활성 워킹셋(Working Set)이 한 노드의 메모리에 더 이상 들어가지 않거나, 쓰기 트래픽이 단일 Primary의 CPU/IOPS를 포화시킬 때 MongoDB의 **Sharding(샤딩)** 으로 **수평 확장(Scale-out)** 을 수행합니다. 이 장에서는 Sharded Cluster 아키텍처, 가장 중요한 **Shard Key 설계 원칙**, Range/Hashed/Zone 샤딩, Chunk·Balancer 동작, 그리고 MongoDB 8.0의 리샤딩(Resharding) 기능까지 실무 중심으로 살펴봅니다.

---

## 1. 언제 샤딩을 도입해야 하는가?

샤딩은 클러스터 운영 복잡도를 크게 높입니다. 따라서 "미리 샤딩해 두는 것"보다 명확한 병목 신호가 보일 때 도입하는 것이 현명합니다.

- **워킹셋 > RAM**: 자주 조회하는 인덱스와 데이터가 WiredTiger 캐시에 올라가지 못해 디스크 I/O가 급증할 때
- **단일 쓰기 병목**: Replica Set의 Primary CPU, 디스크 IOPS 또는 네트워크 대역폭이 쓰기 부하로 포화될 때
- **스토리지 물리 한계**: 압축을 적용해도 단일 서버의 최대 볼륨 크기나 백업/복구 시간(RTO)이 감당 범위를 벗어날 때
- **데이터 주권/지리적 격리**: 특정 국가 사용자의 데이터를 해당 리전의 물리 샤드에만 저장해야 할 때(Zone Sharding)

> [!TIP]
> 샤딩을 도입하기 전에 먼저 **쿼리/인덱스 튜닝**, **스키마 최적화**, **불필요한 데이터 아카이빙(TTL)**, **적절한 수직 확장(Scale-up)** 을 검토하세요. 대부분의 서비스는 잘 튜닝된 단일 Replica Set만으로 수백 GB~1TB 수준까지 충분히 운영할 수 있습니다.

---

## 2. Sharded Cluster 아키텍처

MongoDB Sharded Cluster는 크게 세 가지 컴포넌트로 구성됩니다.

```mermaid
flowchart TB
    App["애플리케이션 / 드라이버"] --> M1["mongos (쿼리 라우터 1)"]
    App --> M2["mongos (쿼리 라우터 2)"]

    M1 -.->|"메타데이터 조회·캐시"| CSRS["Config Server Replica Set (CSRS, 3노드)"]
    M2 -.->|"메타데이터 조회·캐시"| CSRS

    M1 --> S1["Shard 1 (Replica Set)"]
    M1 --> S2["Shard 2 (Replica Set)"]
    M1 --> S3["Shard 3 (Replica Set)"]

    M2 --> S1
    M2 --> S2
    M2 --> S3
```

| 컴포넌트 | 역할 | 운영 권장 구성 |
| --- | --- | --- |
| **`mongos`** | 애플리케이션의 진입점. Shard Key를 기준으로 요청을 적절한 샤드로 라우팅하고 결과를 병합 | 애플리케이션 서버와 가깝게 **최소 2대 이상** 무상태(Stateless) 배치 |
| **Config Server (CSRS)** | 어떤 컬렉션의 어느 데이터 범위(Chunk)가 어떤 샤드에 있는지 **메타데이터** 보관 및 Balancer 조율 | 반드시 **3노드 Replica Set**으로 구성 |
| **Shard** | 실제 데이터를 분할 저장하는 저장소 | 각 샤드를 **3노드 Replica Set**으로 구성해 장애 대비 |

> [!NOTE]
> Sharded Cluster 환경에서 애플리케이션은 개별 샤드 `mongod`가 아니라 반드시 **`mongos`** 에 연결해야 합니다.

---

## 3. 핵심 중의 핵심: Shard Key 설계

샤딩의 성패는 90% 이상 **Shard Key(샤드 키)** 설계에 달려 있습니다. MongoDB는 모든 샤드된 컬렉션의 문서를 샤드 키 값에 따라 **범위(Range)** 또는 **해시(Hash)** 로 나누어 각 샤드에 배치합니다.

좋은 샤드 키는 다음 세 가지 기준을 모두 만족해야 합니다.

### 3.1 카디널리티 (Cardinality)
고유한 값의 개수가 많아야 합니다.
- **나쁜 예**: `status` (`"PENDING"`, `"PAID"`, `"CANCELLED"` 3개뿐) → 샤드가 10개여도 최대 3개 샤드에만 데이터가 몰립니다.
- **좋은 예**: `tenantId`, `userId`, `deviceId`처럼 고유 값이 수만~수억 개인 필드.

### 3.2 빈도 분포 (Frequency)
특정 값에 문서가 과도하게 몰리지 않아야 합니다.
- **나쁜 예**: 대부분의 주문이 기본 테넌트(`tenantId: "FREE"`)에 집중된 경우, 해당 값의 Chunk가 계속 커져 쪼개지지 않는 **Jumbo Chunk**가 됩니다.
- **해결책**: `{ tenantId: 1, orderId: 1 }`처럼 복합 샤드 키를 사용해 고빈도 값을 세분화합니다.

### 3.3 단조 증가 방지 (Monotonicity / Hotspotting)
시간순으로 계속 증가하는 값(`ObjectId`, `createdAt`, 자동 증가 `seq`)을 **Ranged Sharding** 키로 쓰면, 모든 신규 `insert`가 마지막 Chunk를 가진 **단 하나의 샤드(Hot Shard)** 로 몰립니다.
- 쓰기 부하를 여러 샤드에 분산시키려면 **Hashed Sharding**(`{ orderId: "hashed" }`) 또는 **복합 키**(`{ region: 1, createdAt: 1 }`)를 선택하세요.

### 3.4 쿼리 격리 (Query Isolation)
자주 실행되는 읽기/쓰기 쿼리의 필터 조건에 샤드 키가 포함되어야 합니다.

| 쿼리 유형 | 조건 | 동작 |
| --- | --- | --- |
| **Targeted Query** | 쿼리에 샤드 키(또는 복합 샤드 키의 접두사)가 포함 | `mongos`가 해당 샤드 **1개**에만 요청 전달 (고성능) |
| **Scatter-Gather Query** | 샤드 키가 빠진 쿼리 | `mongos`가 **모든 샤드**에 요청을 뿌리고 결과를 병합 (샤드 수만큼 부하 증가) |

```javascript
// 복합 샤드 키 예시: { tenantId: 1, createdAt: 1 }
// Good: Targeted Query (tenantId가 접두사에 포함됨)
db.events.find({ tenantId: "acme", createdAt: { $gte: ISODate("2026-12-01") } });

// Bad: Scatter-Gather Query (tenantId 누락)
db.events.find({ createdAt: { $gte: ISODate("2026-12-01") } });
```

---

## 4. 샤딩 전략: Ranged vs Hashed vs Zone

### 4.1 Hashed Sharding
샤드 키 값에 해시 함수를 적용해 난수처럼 고르게 분산합니다.

```javascript
// 먼저 해당 필드의 hashed 인덱스 생성 (또는 shardCollection 시 자동 생성)
sh.shardCollection("ecommerce.orders", { orderId: "hashed" });
```

- **장점**: 단조 증가하는 `ObjectId`나 `orderId`도 모든 샤드에 **쓰기가 완벽하게 균등 분산**됩니다.
- **단점**: 범위 쿼리(`$gte`, `$lte`)는 해시 값이 연속적이지 않아 **Scatter-Gather**로 실행됩니다.

### 4.2 Ranged Sharding
샤드 키 값의 정렬 순서를 그대로 따라 연속적인 구간으로 분할합니다.

```javascript
sh.shardCollection("ecommerce.metrics", { sensorId: 1, timestamp: 1 });
```

- **장점**: `{ sensorId: "S-101", timestamp: { $gte: ..., $lte: ... } }` 같은 **범위 쿼리가 단일/소수 샤드로 격리**됩니다.
- **단점**: 접두사 카디널리티가 낮거나 키가 단조 증가하면 쓰기가 한 샤드로 몰릴 수 있습니다.

### 4.3 Zone Sharding (지역·티어별 데이터 배치)
특정 샤드 키 범위를 특정 태그(Zone)를 가진 샤드 그룹에 고정합니다. GDPR 등 데이터 거주 요건 충족에 매우 유용합니다.

```javascript
// 1) 샤드에 Zone 태그 부여
sh.addShardToZone("shard01RS", "KR");
sh.addShardToZone("shard02RS", "EU");

// 2) 컬렉션 샤딩 (region 접두사 포함)
sh.shardCollection("globalApp.users", { region: 1, userId: 1 });

// 3) 샤드 키 범위를 Zone에 매핑
sh.updateZoneKeyRange(
  "globalApp.users",
  { region: "KR", userId: MinKey },
  { region: "KR", userId: MaxKey },
  "KR"
);
sh.updateZoneKeyRange(
  "globalApp.users",
  { region: "EU", userId: MinKey },
  { region: "EU", userId: MaxKey },
  "EU"
);
```

---

## 5. Chunk, Split, Balancer 그리고 Resharding

### 5.1 Range(Chunk)와 Balancer
MongoDB는 샤드된 컬렉션의 데이터를 일정 크기의 논리적 구간(Chunk/Range, **MongoDB 6.0+ 기본 크기: 128MB**)으로 관리합니다.
- 데이터가 쌓여 구간 크기가 128MB를 초과하면 자동으로 두 구간으로 **분할(Split)** 됩니다.
- **Balancer**는 Config Server Primary에서 동작하며, 샤드 간 데이터 크기(MongoDB 6.0+부터 Chunk 개수가 아닌 **실제 데이터 크기 기준**)가 불균형할 때 구간을 다른 샤드로 온라인 마이그레이션합니다.
- 마이그레이션 도중에는 애플리케이션 중단 없이 변경분을 동기화한 뒤 메타데이터를 원자적으로 전환합니다.

> [!NOTE]
> 마이그레이션이 끝난 뒤 원본 샤드에 남아 있던 이전 데이터(**Orphan Documents**)는 백그라운드에서 정리됩니다.

### 5.2 샤딩 활성화 및 상태 점검 실습

`mongos`에 접속해 데이터베이스와 컬렉션 샤딩을 구성하고 분포를 확인합니다.

```javascript
// 1) 데이터베이스 샤딩 활성화 (primary shard 지정 가능)
sh.enableSharding("ecommerce");

// 2) 컬렉션 샤딩
sh.shardCollection("ecommerce.orders", { customerId: 1, orderDate: 1 });

// 3) 클러스터 전체 상태 확인
sh.status();

// 4) 특정 컬렉션의 샤드별 데이터·문서 분포 확인
db.orders.getShardDistribution();
```

`getShardDistribution()` 출력 예시:

```text
Shard shard01RS at shard01RS/s1-a:27017,s1-b:27017,s1-c:27017
 data : 12.4GiB docs : 4200150 chunks : 102
 estimated data per chunk : 124MiB

Shard shard02RS at shard02RS/s2-a:27017,s2-b:27017,s2-c:27017
 data : 12.1GiB docs : 4110820 chunks : 99
 estimated data per chunk : 125MiB

Totals
 data : 24.5GiB docs : 8310970 chunks : 201
```

`explain("executionStats")`로 쿼리가 Targeted인지 Scatter-Gather인지 반드시 검증하세요.

```javascript
db.orders.find({ customerId: "C-9001" }).explain("executionStats").queryPlanner.winningPlan;
```
- `winningPlan.stage`가 **`SINGLE_SHARD`** 이면 Targeted Query입니다.
- `winningPlan.stage`가 **`SHARD_MERGE`** 이며 모든 샤드가 나열되면 Scatter-Gather Query입니다.

### 5.3 온라인 리샤딩 (`reshardCollection`)과 언샤딩 (`unshardCollection`)

과거에는 샤드 키를 잘못 고르면 데이터를 덤프·재적재하는 고통스러운 작업을 해야 했습니다. MongoDB 5.0+부터는 온라인 **리샤딩(`reshardCollection`)** 을 지원하며, **MongoDB 8.0**에서는 같은 샤드 키로 **데이터 재분배만 다시 수행(`forceRedistribution: true`)** 하거나 샤드된 컬렉션을 다시 단일 샤드로 되돌리는 **`unshardCollection`** 까지 지원합니다.

```javascript
// 샤드 키를 { orderId: "hashed" }로 온라인 변경
db.adminCommand({
  reshardCollection: "ecommerce.orders",
  key: { orderId: "hashed" }
});

// MongoDB 8.0+: 샤드 키 변경 없이 새 샤드로 균등 재분배
db.adminCommand({
  reshardCollection: "ecommerce.orders",
  key: { orderId: "hashed" },
  forceRedistribution: true
});

// MongoDB 8.0+: 샤드된 컬렉션을 다시 단일 샤드로 전환 (언샤딩)
db.adminCommand({
  unshardCollection: "ecommerce.small_lookup",
  toShard: "shard01RS"
});
```

---

## 6. 운영 모범 사례와 자주 하는 실수

1. **초기에는 비샤드(Unsharded) 유지**: 참조용 코드 테이블이나 수백 MB 이하의 작은 컬렉션은 굳이 샤딩하지 마세요. MongoDB 6.0+부터는 Unsharded 컬렉션을 `moveCollection`(MongoDB 8.0)으로 다른 샤드로 옮겨 부하를 분산할 수 있습니다.
2. **샤드 키 고유 제약 주의**: MongoDB에서 샤드된 컬렉션의 **Unique 인덱스**는 반드시 **샤드 키를 접두사로 포함**해야 합니다. (예외: `_id`는 샤드별 고유성만 보장하므로 글로벌 유니크가 필요하면 `_id`를 샤드 키에 포함하거나 별도 전략을 사용하세요.)
3. **업데이트 시 샤드 키 포함**: `updateOne` / `deleteOne` 쿼리에서도 샤드 키가 빠지면 모든 샤드를 뒤지는 Scatter-Gather가 발생합니다.
4. **Chunk Size 임의 축소 금지**: 128MB 기본값을 너무 작게 줄이면 메타데이터와 마이그레이션 횟수가 폭증해 클러스터가 불안정해집니다.
5. **대량 적재 전 Pre-split 고려**: Hashed Sharding은 기본적으로 샤드별 빈 구간을 미리 만들어 주지만, Ranged Sharding으로 초기 대량 마이그레이션을 할 때는 `sh.splitAt()`으로 미리 분할하면 Hot Shard 현상을 피할 수 있습니다.

---

## 요약

- **Sharding**은 워킹셋이 메모리를 초과하거나 쓰기 처리량이 단일 Replica Set 한계에 달했을 때 선택하는 수평 확장 전략입니다.
- Sharded Cluster는 **`mongos`(라우터)**, **CSRS(메타데이터)**, **Shard(Replica Set 데이터 저장소)** 로 구성됩니다.
- 좋은 **Shard Key**는 **높은 카디널리티**, **고른 빈도 분포**, **단조 증가 방지**, **쿼리 격리(`SINGLE_SHARD`)** 를 만족해야 합니다.
- **Hashed Sharding**은 균등한 쓰기 분산에, **Ranged Sharding**은 범위 쿼리 격리에, **Zone Sharding**은 지리적·티어별 배치에 적합합니다.
- MongoDB 8.0에서는 `reshardCollection`, `forceRedistribution`, `unshardCollection`으로 초기 설계 변경에도 훨씬 유연하게 대응할 수 있습니다.

---

## 연습문제

1. **샤드 키 평가**: 초당 5,000건의 IoT 센서 로그가 적재되는 `sensor_logs` 컬렉션(`sensorId`, `region`, `timestamp`, `temperature`)에서 아래 세 후보 샤드 키의 장단점을 카디널리티·빈도·Hotspotting·쿼리 격리 관점에서 비교하세요.
   - (a) `{ timestamp: 1 }`
   - (b) `{ region: 1 }`
   - (c) `{ sensorId: 1, timestamp: 1 }`
2. **Targeted vs Scatter-Gather**: 샤드 키가 `{ tenantId: 1, orderId: 1 }`인 `orders` 컬렉션에 대해 다음 세 쿼리 중 어떤 것이 `SINGLE_SHARD`이고 어떤 것이 `SHARD_MERGE`인지 판별하세요.
   - (a) `db.orders.find({ tenantId: "T10", orderId: "O99" })`
   - (b) `db.orders.find({ orderId: "O99" })`
   - (c) `db.orders.find({ tenantId: "T10" })`
3. **Hashed vs Ranged 선택**: 글로벌 결제 원장 시스템에서 `transactionId`(UUID)로 단건 조회와 균등 쓰기 분산이 가장 중요할 때 어떤 샤딩 전략을 선택해야 하는지 이유와 `sh.shardCollection` 명령어를 작성하세요.
4. **리샤딩 시나리오**: 초기 설계 실수로 `{ createdAt: 1 }`을 Ranged 샤드 키로 사용해 1개 샤드에만 쓰기가 집중되고 있습니다. 서비스 중단 없이 이 문제를 해결하기 위한 MongoDB 명령어와 사전에 점검해야 할 사항을 정리하세요.

---

[◀ 이전: 13장. Replica Set과 고가용성](ch13-ReplicaSet과고가용성.md) | [📖 목차](00-목차.md) | [다음: 15장. 보안, 인증, 접근 제어 ▶](ch15-보안_인증_접근제어.md)
