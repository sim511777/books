# 13장. Replica Set과 고가용성

[◀ 이전: 12장. 전문 검색과 벡터 검색 입문](ch12-전문검색과벡터검색입문.md) | [📖 목차](00-목차.md) | [다음: 14장. Sharding과 수평 확장 ▶](ch14-Sharding과수평확장.md)

---

단일 `mongod` 인스턴스는 개발 환경에서는 편리하지만, 운영 환경에서는 치명적인 단일 장애점(SPOF, Single Point of Failure)이 됩니다. 서버 디스크가 고장 나거나 운영체제 패치로 재부팅되는 순간 서비스 전체가 중단되기 때문입니다.

MongoDB는 이를 해결하기 위해 동일한 데이터셋을 여러 노드에 복제하고 장애 발생 시 자동으로 새 리더를 선출하는 **Replica Set(레플리카 셋)** 아키텍처를 제공합니다. 이 장에서는 Replica Set의 내부 동작(선출, oplog), 읽기/쓰기 일관성 제어 옵션, Docker 기반 3노드 실습, 그리고 운영 시 주의점을 다룹니다.

---

## 1. Replica Set 토폴로지와 멤버 역할

가장 표준적인 운영 토폴로지는 **PSS(Primary-Secondary-Secondary)** 구조의 3노드 클러스터입니다.

```mermaid
flowchart TB
    App["애플리케이션 / 드라이버"] -->|"기본 쓰기·읽기"| P["Primary (투표 1, priority: 1)"]
    P -->|"oplog 비동기 복제"| S1["Secondary 1 (투표 1, priority: 1)"]
    P -->|"oplog 비동기 복제"| S2["Secondary 2 (투표 1, priority: 1)"]
    S1 -.->|"2초마다 Heartbeat"| P
    S2 -.->|"2초마다 Heartbeat"| P
    S1 -.->|"2초마다 Heartbeat"| S2
```

### 1.1 멤버 유형

| 멤버 유형 | 데이터 보유 | 투표권 | Primary 후보 | 주 용도 |
| --- | :---: | :---: | :---: | --- |
| **Primary** | O | 1 | - | 모든 쓰기 연산 수신, 기본 읽기 대상 |
| **Secondary** | O | 1 (기본) | O (`priority > 0`) | 데이터 복제, 장애 시 승격, 읽기 분산 |
| **Arbiter** | X | 1 | X (`priority: 0`) | 비용 절감용 타이브레이커 (운영 환경 비권장) |
| **Hidden** | O | 0 또는 1 | X (`priority: 0`) | 드라이버에 숨겨진 백업/리포팅 전용 노드 |
| **Delayed** | O | 0 또는 1 | X (`priority: 0`) | 실수(DROP 등) 복구용 지연 복제 노드 |

> [!WARNING]
> **PSA(Primary-Secondary-Arbiter)** 구성은 데이터 사본이 2개뿐이므로 Secondary 1대가 내려가면 `w: "majority"` 쓰기가 정상적으로 완료될 수 있는 노드가 1대만 남아 쓰기 가용성이 깨지거나 캐시 압박(Cache Pressure)이 발생할 수 있습니다. 가급적 모든 투표 멤버가 데이터를 보유하는 **홀수 개의 PSS 구성(3노드 또는 5노드)** 을 사용하세요.

---

## 2. 내부 동작 원리: 선출(Election)과 Oplog

### 2.1 Heartbeat와 자동 선출 (Protocol Version 1)

Replica Set의 모든 멤버는 기본적으로 **2초마다** 서로에게 Heartbeat 핑을 보냅니다.
- Secondary가 **10초(`electionTimeoutMillis`)** 동안 Primary로부터 응답을 받지 못하면 Primary 장애로 판단합니다.
- 투표권이 있는 멤버가 **과반수(Majority)** 이상 살아 있을 때만 새 Primary 선출을 진행합니다.
  - 3노드 클러스터: 최소 **2노드** 필요 (1노드 장애 허용)
  - 5노드 클러스터: 최소 **3노드** 필요 (2노드 장애 허용)
- 선출은 Raft 합의 알고리즘을 변형한 프로토콜을 사용하며, **가장 최신의 oplog 타임스탬프를 가진 멤버** 중에서 `priority`가 높은 노드가 새 Primary로 승격됩니다.
- 반대로 네트워크 단절로 고립된 구(舊) Primary는 과반수와 통신할 수 없음을 감지하면 스스로 Secondary로 강등(`stepDown`)해 **스플릿 브레인(Split-Brain)** 을 방지합니다.

### 2.2 Oplog (`local.oplog.rs`)

**Oplog(Operations Log)** 는 데이터 변경 이력을 시간순으로 기록하는 특별한 **Capped Collection**(`local.oplog.rs`)입니다.
- 모든 쓰기 연산은 **멱등성(Idempotency)** 을 갖도록 변환되어 기록됩니다. 예를 들어 `$inc: { count: 1 }` 연산은 oplog에 `$set: { count: 42 }` 형태로 저장되므로, Secondary가 같은 로그를 두 번 적용해도 결과가 달라지지 않습니다.
- Secondary는 Primary의 oplog를 tailing cursor로 지속적으로 읽어와 자신의 데이터에 적용합니다.
- Oplog 크기가 너무 작으면 일시적 장애로 멈췄다 복구된 Secondary가 따라잡지 못해 전체 데이터를 다시 복사하는 **Initial Sync**를 수행해야 합니다.

`mongosh`에서 현재 oplog 보관 기간(Oplog Window)을 점검할 수 있습니다.

```javascript
// oplog 크기 및 보관 가능 시간 확인
rs.printReplicationInfo();
```

출력 예시:

```text
actual oplog size
'4096 MB'
---
configured oplog size
'4096 MB'
---
log length start to end: 259200 secs (72 hrs)
---
oplog first event time:  Sun Dec 20 2026 09:00:00 GMT+0900
oplog last event time:   Wed Dec 23 2026 09:00:00 GMT+0900
now:                     Wed Dec 23 2026 09:00:01 GMT+0900
```

> [!TIP]
> 운영 환경에서는 최소 **24~72시간 이상**의 Oplog Window를 확보하는 것을 권장합니다. 주말에 장애가 발생한 노드를 월요일 아침에 복구하더라도 Initial Sync 없이 빠르게 재동기화할 수 있기 때문입니다.

Secondary의 복제 지연(Replication Lag)을 확인하려면 다음 명령을 실행합니다.

```javascript
rs.printSecondaryReplicationInfo();
```

---

## 3. 읽기/쓰기 일관성 제어: Concern과 Preference

Replica Set에서는 성능과 데이터 내구성·일관성 사이의 균형을 **Write Concern**, **Read Concern**, **Read Preference** 세 가지 옵션으로 정밀하게 제어합니다.

### 3.1 Write Concern (쓰기 내구성 보장 수준)

| 옵션 | 의미 | 장점 / 단점 |
| --- | --- | --- |
| `w: 1` | Primary 메모리에만 기록되면 성공 반환 | 가장 빠름, 장애 시 미복제 데이터 롤백 가능 |
| `w: "majority"` | 과반수 데이터 보유 멤버에 기록 후 반환 | **권장 기본값** (MongoDB 5.0+ 기본값), 롤백 방지 |
| `j: true` | 디스크 저널(Journal)에 fsync 완료 후 반환 | 전원 차단에도 안전, 약간의 지연 시간 증가 |
| `wtimeout` | 지정 시간(ms) 초과 시 에러 반환 | 무한 대기 방지 (예: `wtimeout: 5000`) |

```javascript
db.orders.insertOne(
  { orderId: "ORD-2026-001", total: 129000, status: "PAID" },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
);
```

### 3.2 Read Concern (읽기 격리·일관성 수준)

| 옵션 | 의미 | 사용 시점 |
| --- | --- | --- |
| `local` | 노드의 최신 데이터 반환 (롤백 가능성 있음) | 지연 최소화가 최우선일 때 |
| `available` | Sharded 클러스터에서 고아 문서(orphan)까지 포함 가능 | 일관성보다 초고속 응답이 중요할 때 |
| `majority` | 과반수에 커밋되어 **절대 롤백되지 않는** 데이터만 반환 | 결제·주문·상태 확인 등 안전한 읽기 |
| `linearizable` | Primary에서 모든 이전 majority 쓰기를 반영한 최신 값 반환 | 단일 문서에 대한 엄격한 선형성 필요 시 |
| `snapshot` | 트랜잭션/특정 시점의 일관된 스냅샷 읽기 | 다중 문서 트랜잭션, 정합성 리포트 |

```javascript
db.orders.findOne(
  { orderId: "ORD-2026-001" },
  { readConcern: { level: "majority" } }
);
```

### 3.3 Read Preference (읽기 대상 노드 선택)

| 옵션 | 동작 | 주의점 |
| --- | --- | --- |
| `primary` | 항상 Primary에서만 읽기 (기본값) | Read-Your-Writes 보장 |
| `primaryPreferred` | Primary 우선, 장애 시 Secondary | 가용성 우선 읽기 |
| `secondary` | Secondary에서만 읽기 | 복제 지연으로 오래된 데이터(Stale Read) 가능 |
| `secondaryPreferred` | Secondary 우선, 없을 때만 Primary | 분석/조회 트래픽 분산용 |
| `nearest` | 네트워크 지연이 가장 짧은 노드에서 읽기 | 지리적 분산 클러스터 |

```javascript
// 통계 조회 시 Secondary에서 읽기 분산
db.orders.find({ status: "PAID" }).readPref("secondaryPreferred");
```

> [!CAUTION]
> 회원가입 직후 프로필을 조회하는 것처럼 **방금 쓴 데이터를 바로 읽어야 하는 흐름(Read-Your-Writes)** 에서는 절대 `secondary` / `secondaryPreferred`를 사용하지 마세요. 수 밀리초의 복제 지연 때문에 "방금 저장한 데이터가 없다"는 버그가 간헐적으로 발생합니다.

---

## 4. Docker Compose로 3노드 Replica Set 구축하기

로컬에서 PSS 3노드 Replica Set(`rs0`)을 직접 띄우고 장애 조치(Failover)를 실험해 봅시다.

### 4.1 `docker-compose.yml` 작성

```yaml
services:
  mongo1:
    image: mongo:8.0
    container_name: mongo1
    command: ["--replSet", "rs0", "--bind_ip_all", "--port", "27017"]
    ports:
      - "27017:27017"
    volumes:
      - mongo1_data:/data/db
    networks:
      - mongo_rs

  mongo2:
    image: mongo:8.0
    container_name: mongo2
    command: ["--replSet", "rs0", "--bind_ip_all", "--port", "27017"]
    ports:
      - "27018:27017"
    volumes:
      - mongo2_data:/data/db
    networks:
      - mongo_rs

  mongo3:
    image: mongo:8.0
    container_name: mongo3
    command: ["--replSet", "rs0", "--bind_ip_all", "--port", "27017"]
    ports:
      - "27019:27017"
    volumes:
      - mongo3_data:/data/db
    networks:
      - mongo_rs

volumes:
  mongo1_data:
  mongo2_data:
  mongo3_data:

networks:
  mongo_rs:
    driver: bridge
```

컨테이너를 실행합니다.

```bash
docker compose up -d
```

### 4.2 Replica Set 초기화 및 상태 확인

`mongo1`에 접속해 `rs.initiate()`를 실행합니다.

```bash
docker exec -it mongo1 mongosh
```

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017", priority: 2 },
    { _id: 1, host: "mongo2:27017", priority: 1 },
    { _id: 2, host: "mongo3:27017", priority: 1 }
  ]
});
```

잠시 후 프롬프트가 `rs0 [primary] test>`로 바뀌면 상태를 점검합니다.

```javascript
rs.status().members.map(m => ({
  name: m.name,
  stateStr: m.stateStr,
  health: m.health
}));
```

출력 예시:

```json
[
  { "name": "mongo1:27017", "stateStr": "PRIMARY", "health": 1 },
  { "name": "mongo2:27017", "stateStr": "SECONDARY", "health": 1 },
  { "name": "mongo3:27017", "stateStr": "SECONDARY", "health": 1 }
]
```

### 4.3 계획된 전환(`rs.stepDown`)과 자동 Failover 테스트

Primary인 `mongo1`에서 수동으로 강등을 요청하면 몇 초 안에 `mongo2` 또는 `mongo3`이 새 Primary로 선출됩니다.

```javascript
// Primary를 60초간 선거에서 제외하고 즉시 Secondary로 강등
rs.stepDown(60);

// 이후 다시 상태 확인
rs.hello().primary;
```

실제 장애를 흉내 내려면 다른 터미널에서 `docker stop mongo1`을 실행한 뒤, `mongo2`에 접속해 `rs.status()`를 확인해 보세요. 약 10~12초 이내에 자동 선출이 완료되고 쓰기 요청이 새 Primary로 처리됩니다.

### 4.4 애플리케이션 연결 문자열

운영 애플리케이션에서는 단일 호스트가 아니라 모든 멤버와 `replicaSet` 이름을 함께 지정해야 드라이버가 토폴로지를 자동 탐색하고 Failover 시 재연결합니다.

```text
mongodb://mongo1:27017,mongo2:27017,mongo3:27017/ecommerce?replicaSet=rs0&w=majority&readPreference=primary
```

---

## 5. 운영 모범 사례와 자주 하는 실수

1. **기본 Write Concern 확인**: MongoDB 5.0+에서는 기본 Write Concern이 `w: "majority"`(데이터 보유 노드가 과반수일 때)로 설정됩니다. 다만 애플리케이션에서 `w: 1`로 덮어쓰고 있지 않은지 반드시 점검하세요.
2. **동일 데이터센터·단일 호스트에 3노드 배치 금지**: 물리 서버나 가용 영역(AZ)을 분리해야 진정한 고가용성이 보장됩니다.
3. **Hidden / Delayed 노드 설정 예시**: 실수로 인한 `dropCollection` 복구용 Delayed 노드는 다음과 같이 `priority: 0`, `hidden: true`, `secondaryDelaySecs`를 함께 설정합니다.
   ```javascript
   // 예: 1시간(3600초) 지연 복제 노드 설정 시 (rs.reconfig 활용)
   { _id: 3, host: "mongo-delayed:27017", priority: 0, hidden: true, secondaryDelaySecs: 3600 }
   ```
4. **롤백 모니터링**: `w: 1`로 쓰기가 수락된 직후 Primary가 고립되면 복구 시 미복제 데이터가 **rollback 디렉터리(BSON 파일)** 로 빠집니다. 중요 데이터는 항상 `w: "majority"`로 기록하고 `majority`로 읽으세요.
5. **DNS/호스트명 일관성**: `rs.initiate()`에 넣는 `host` 이름은 컨테이너 간 통신뿐 아니라 드라이버가 접근할 수 있는 정확한 FQDN/호스트명을 사용해야 합니다.

---

## 요약

- **Replica Set**은 동일한 데이터를 여러 노드에 복제해 단일 장애점을 제거하고 자동 장애 조치(Failover)를 제공합니다.
- 투표 멤버는 **홀수 개(권장: PSS 3노드 또는 5노드)** 로 구성해 과반수 합의 기반의 안전한 선출과 스플릿 브레인 방지를 달성합니다.
- **Oplog(`local.oplog.rs`)** 는 멱등적 변경 이력을 담는 Capped Collection이며, 최소 24~72시간의 Oplog Window를 유지해야 합니다.
- 데이터 정합성과 성능 균형은 **Write Concern**(`w: "majority"`), **Read Concern**(`majority`), **Read Preference**(`primary`) 조합으로 제어합니다.

---

## 연습문제

1. **선출 시나리오 계산**: 5노드 PSS(모두 투표권 1) 클러스터에서 2노드가 동시에 다운되었을 때 새 Primary 선출이 가능한지 답하고, 3노드가 다운되면 어떤 상태가 되는지 설명하세요.
2. **일관성 옵션 선택**: 다음 세 가지 요구사항에 가장 적합한 `(Write Concern, Read Concern, Read Preference)` 조합을 제시하세요.
   - (a) 결제 승인 결과 저장 및 직후 주문 상세 조회
   - (b) 전일 매출 요약 대시보드 조회(약간의 지연 허용)
   - (c) 대량 사용자 클릭 로그 적재(일부 유실 허용, 최고 쓰기 속도 우선)
3. **로컬 Failover 실험**: 4절의 Docker Compose 환경에서 `docker stop`으로 현재 Primary를 중지한 뒤, 몇 초 만에 새 Primary가 선출되는지 확인하고, 중지했던 노드를 `docker start`로 복구했을 때 어떤 상태로 재합류하는지 관찰하세요.
4. **Delayed 노드 활용**: 실수로 `db.users.deleteMany({})`가 실행되는 사고에 대비하기 위해 `secondaryDelaySecs: 3600`인 Hidden Delayed 노드를 구성해야 합니다. 이 노드에 `priority: 0`과 `hidden: true`를 반드시 설정해야 하는 이유를 설명하세요.

---

[◀ 이전: 12장. 전문 검색과 벡터 검색 입문](ch12-전문검색과벡터검색입문.md) | [📖 목차](00-목차.md) | [다음: 14장. Sharding과 수평 확장 ▶](ch14-Sharding과수평확장.md)
