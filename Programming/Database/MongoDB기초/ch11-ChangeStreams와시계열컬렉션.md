# 11장. Change Streams와 시계열 컬렉션

[◀ 이전: 트랜잭션과 ACID 보장](ch10-트랜잭션과ACID보장.md) | [📖 목차](00-목차.md) | [다음: 전문 검색과 벡터 검색 입문 ▶](ch12-전문검색과벡터검색입문.md)

---

현대 백엔드 시스템은 단순한 요청-응답 CRUD를 넘어 **실시간 이벤트 반응(Event-Driven Architecture)**과 **대규모 시계열 데이터 수집·분석(IoT, APM, 금융 틱, 클릭스트림)**을 동시에 요구한다. 과거에는 이를 구현하기 위해 주기적으로 DB를 폴링(polling)하거나 별도의 시계열 전용 데이터베이스를 추가 운영해야 했다.

MongoDB는 이 두 영역을 코어 엔진 수준에서 직접 해결한다. **Change Streams**는 Oplog를 추상화해 실시간 데이터 변경 이벤트를 안전하게 구독하게 해 주고, **Time Series Collections(시계열 컬렉션)**는 내부 컬럼형 압축 버킷을 활용해 저장 공간과 쓰기·범위 조회 성능을 획기적으로 개선한다. 이 장에서는 두 기능의 동작 원리와 실무 활용 패턴을 함께 익힌다.

## 11.1 Change Streams: 실시간 데이터 변경 구독

Change Streams는 애플리케이션이 컬렉션, 데이터베이스, 또는 전체 클러스터의 데이터 변경(`insert`, `update`, `replace`, `delete`, `drop` 등)을 **실시간 푸시(Push) 방식**으로 구독할 수 있는 API다.

```mermaid
flowchart LR
    A["쓰기 요청 (insert/update/delete)"] --> B["Primary Oplog (majority 확정)"]
    B --> C["Change Stream 커서"]
    C --> D["Aggregation 필터 ($match/$project)"]
    D --> E["애플리케이션 컨슈머"]
    E --> F["Resume Token 영속 저장"]
```

### 기본 사용법과 Aggregation 필터링

Change Streams는 내부적으로 Aggregation Pipeline 위에 구축되어 있어, 관심 있는 이벤트만 서버 측에서 필터링하고 불필요한 필드를 제거한 뒤 네트워크로 전송할 수 있다. (Replica Set 또는 Sharded Cluster 환경 필수)

```javascript
// 완료된 주문(insert) 또는 status가 completed로 변경된 이벤트만 구독
const pipeline = [
  {
    $match: {
      $or: [
        { operationType: "insert", "fullDocument.status": "completed" },
        {
          operationType: "update",
          "updateDescription.updatedFields.status": "completed"
        }
      ]
    }
  }
];

const changeStream = db.orders.watch(pipeline, {
  fullDocument: "updateLookup"
});

// 이벤트 수신 루프 (mongosh 실습용)
while (!changeStream.isExhausted()) {
  if (changeStream.hasNext()) {
    const event = changeStream.next();
    printjson({
      op: event.operationType,
      docId: event.documentKey._id,
      status: event.fullDocument?.status,
      resumeToken: event._id
    });
  }
}
```

### `fullDocument`와 Pre/Post Image (MongoDB 6.0+)

`update` 이벤트는 기본적으로 변경된 필드(`updateDescription.updatedFields`)만 포함한다. 변경 전/후 문서 전체가 필요할 때는 다음 옵션을 활용한다.

| 옵션 | 설명 | 특징 |
| --- | --- | --- |
| `fullDocument: "default"` | `insert`/`replace`에만 전체 문서 포함 | 오버헤드 최소 |
| `fullDocument: "updateLookup"` | `update` 발생 시 현재 시점의 문서를 재조회 | 이후 또 수정된 최신 문서일 수 있음 |
| `fullDocument: "whenAvailable"` | 컬렉션의 **Post-Image**가 있으면 반환 | 정확한 변경 시점 스냅샷 (MongoDB 6.0+) |
| `fullDocumentBeforeChange: "whenAvailable"` | 변경 직전 **Pre-Image** 반환 | 감사 로그(Audit Log) 구현에 필수 (MongoDB 6.0+) |

Pre/Post Image를 사용하려면 컬렉션 옵션으로 명시적으로 활성화해야 한다.

```javascript
db.runCommand({
  collMod: "orders",
  changeStreamPreAndPostImages: { enabled: true }
});
```

### Resume Token을 통한 장애 복구(At-Least-Once 보장)

컨슈머 프로세스가 배포나 장애로 재시작되더라도 이벤트를 놓치지 않으려면 **마지막으로 처리한 이벤트의 `_id`(Resume Token)**를 Redis나 별도 컬렉션에 저장해 두고, 재연결 시 `resumeAfter` 옵션으로 넘겨주면 된다.

```javascript
// 저장해 둔 토큰으로 중단 지점부터 재개
const savedToken = db.stream_offsets.findOne({ _id: "orders-notifier" })?.token;

const resumedStream = db.orders.watch([], {
  resumeAfter: savedToken,
  fullDocument: "updateLookup"
});
```

> [!WARNING]
> **Oplog 보존 기간과 재개 가능성**
> Change Streams는 Oplog를 읽는다. 컨슈머가 너무 오래 중단되어 저장된 `resumeToken`에 해당하는 Oplog 엔트리가 덮어쓰여지면(`ChangeStreamHistoryLost` 오류) 재개할 수 없다. 운영 환경에서는 Oplog 크기를 넉넉히 확보하고, 토큰 만료 시 전체 스냅샷 동기화로 폴백(fallback)하는 절차를 마련해 두자.

---

## 11.2 실무 패턴: Transactional Outbox와 캐시 무효화

10장에서 언급했듯 트랜잭션 내부에서 외부 메시지 브로커(Kafka, RabbitMQ)나 이메일 API를 직접 호출하는 것은 위험하다. **Change Streams + Outbox 패턴**을 결합하면 DB 커밋과 이벤트 발행을 원자적으로 보장할 수 있다.

1. 비즈니스 트랜잭션 안에서 `orders` 문서를 저장하면서 같은 트랜잭션으로 `outbox_events` 컬렉션에 발행할 이벤트 문서를 `insertOne` 한다.
2. 별도의 Relay 워커가 `db.outbox_events.watch([{ $match: { operationType: "insert" } }])`로 이벤트를 구독한다.
3. Relay 워커가 Kafka/외부 API로 전송을 성공한 뒤, Resume Token을 저장한다.

이 구조는 별도의 CDC(Change Data Capture) 인프라를 복잡하게 구축하지 않고도 **MongoDB만으로 안정적인 이벤트 기반 파이프라인**을 구현하게 해 준다.

---

## 11.3 시계열 컬렉션(Time Series Collections)의 구조와 이점

IoT 센서 데이터, 서버 메트릭, 금융 시세처럼 **시간 순서로 계속 추가(append-only)되고 기간 범위로 조회되는 데이터**를 일반 컬렉션에 저장하면 인덱스 크기와 스토리지 비용이 빠르게 폭증한다. MongoDB 5.0에서 도입되고 7.0/8.0에서 압축률과 성능이 크게 강화된 **시계열 컬렉션**은 내부적으로 데이터를 시간대별 **버킷(Bucket)**과 컬럼형 구조로 묶어 저장한다.

일반 컬렉션과 시계열 컬렉션의 핵심 차이는 다음과 같다.

| 비교 항목 | 일반 컬렉션 | 시계열 컬렉션 |
| --- | --- | --- |
| 내부 저장 방식 | 문서 1건 = 개별 BSON 레코드 | 시간/메타데이터 기준 **압축 버킷** 저장 |
| 스토리지 사용량 | 기준 (100%) | 보통 **70~90% 절감** |
| 시간 범위 쿼리 | 문서별 인덱스 탐색 | 버킷 단위 스캔 + 자동 클러스터드 인덱스 |
| `update`/`delete` | 빈번한 수정에 적합 | 주로 append-only(수정 제한적, 5.0+ 제한 지원) |
| 자동 만료(TTL) | TTL 인덱스 직접 생성 | 컬렉션 옵션 `expireAfterSeconds` 내장 |

### 시계열 컬렉션 생성

```javascript
db.sensor_metrics.drop();

db.createCollection("sensor_metrics", {
  timeseries: {
    timeField: "timestamp",       // 필수: Date(ISODate) 타입 타임스탬프 필드
    metaField: "device",          // 권장: 디바이스 ID, 리전 등 자주 변하지 않는 메타데이터
    granularity: "seconds"        // "seconds" | "minutes" | "hours"
  },
  expireAfterSeconds: 60 * 60 * 24 * 90  // 90일 후 오래된 버킷 자동 삭제
});
```

> [!TIP]
> **`granularity` 선택 기준**
> `granularity`는 내부 버킷이 덮는 시간 범위를 결정한다.
> - `"seconds"`: 초당/밀리초당 수집되는 고빈도 지표 (버킷 최대 1시간)
> - `"minutes"`: 분 단위 수집 (버킷 최대 24시간)
> - `"hours"`: 시간 단위 수집 (버킷 최대 30일)
>
> **MongoDB 6.3+에서는 `bucketMaxSpanSeconds`와 `bucketRoundingSeconds`를 직접 지정**해 더 세밀하게 튜닝할 수도 있다.

### 데이터 삽입과 시계열 최적화 조회

애플리케이션 관점에서는 일반 컬렉션과 완전히 똑같이 `insertMany()`와 `find()` / `aggregate()`를 사용한다.

```javascript
db.sensor_metrics.insertMany([
  {
    timestamp: ISODate("2025-03-10T09:00:00Z"),
    device: { id: "THERM-01", zone: "datacenter-a" },
    temperature: 22.4,
    humidity: 44.1
  },
  {
    timestamp: ISODate("2025-03-10T09:00:10Z"),
    device: { id: "THERM-01", zone: "datacenter-a" },
    temperature: 22.8,
    humidity: 44.0
  },
  {
    timestamp: ISODate("2025-03-10T09:01:05Z"),
    device: { id: "THERM-01", zone: "datacenter-a" },
    temperature: 23.1,
    humidity: 43.8
  },
  {
    timestamp: ISODate("2025-03-10T09:00:05Z"),
    device: { id: "THERM-02", zone: "datacenter-b" },
    temperature: 25.0,
    humidity: 48.2
  }
]);
```

`metaField`와 `timeField`를 결합한 보조 인덱스를 추가하면 특정 디바이스의 시간 범위 조회가 더욱 빨라진다.

```javascript
db.sensor_metrics.createIndex({ "device.id": 1, timestamp: 1 });
```

### `$dateTrunc`와 `$setWindowFields`를 활용한 다운샘플링

시계열 분석에서 가장 흔한 요구인 **1분 단위 평균/최대 온도 리샘플링**과 **결측 구간 보간(`$densify`, `$fill`)**을 파이프라인으로 작성해 보자.

```javascript
db.sensor_metrics.aggregate([
  {
    $match: {
      "device.id": "THERM-01",
      timestamp: {
        $gte: ISODate("2025-03-10T09:00:00Z"),
        $lt: ISODate("2025-03-10T10:00:00Z")
      }
    }
  },
  {
    $group: {
      _id: {
        minute: {
          $dateTrunc: {
            date: "$timestamp",
            unit: "minute",
            binSize: 1
          }
        }
      },
      avgTemp: { $avg: "$temperature" },
      maxTemp: { $max: "$temperature" },
      sampleCount: { $sum: 1 }
    }
  },
  {
    $project: {
      _id: 0,
      minute: "$_id.minute",
      avgTemp: { $round: ["$avgTemp", 2] },
      maxTemp: 1,
      sampleCount: 1
    }
  },
  { $sort: { minute: 1 } }
]);
```

실행 결과:

```text
[
  { maxTemp: 22.8, sampleCount: 2, minute: 2025-03-10T09:00:00.000Z, avgTemp: 22.6 },
  { maxTemp: 23.1, sampleCount: 1, minute: 2025-03-10T09:01:00.000Z, avgTemp: 23.1 }
]
```

> [!NOTE]
> **시계열 전용 스테이지: `$densify`와 `$fill`**
> MongoDB 5.1+에서는 비어 있는 시간 간격을 채워 주는 **`$densify`**와, 누락된(`null`) 측정값을 직전 값(`locf`) 또는 선형 보간(`linear`)으로 채우는 **`$fill`**을 제공한다. 대시보드 차트에서 빈 구간을 깔끔하게 연결할 때 매우 유용하다.

---

## 11.4 Change Streams와 시계열 컬렉션의 한계 및 주의점

- **Change Streams는 시계열 컬렉션을 직접 감시할 수 없다**: MongoDB의 시계열 컬렉션은 내부 버킷 구조 특성상 `db.sensor_metrics.watch()`를 지원하지 않는다. 센서 이상치 알림이 필요하다면 수집 API에서 임계치 초과 이벤트를 일반 컬렉션(`alerts`)에 함께 쓰고 해당 컬렉션을 Change Streams로 구독해야 한다.
- **높은 카디널리티의 `metaField` 피하기**: `metaField` 안에 요청 ID나 타임스탬프처럼 매번 바뀌는 값을 넣으면 버킷이 쪼개져 압축률이 크게 떨어진다. `device.id`, `region`, `serviceName`처럼 비교적 안정적인 식별자만 넣어야 한다.
- **실시간 변경 이벤트 부하 관리**: 하나의 컬렉션에 수백 개의 애플리케이션 인스턴스가 각각 `watch()`를 열면 Primary 부하가 증가한다. 가능하면 소수의 워커 서비스가 Change Streams를 소비해 내부 메시지 브로커로 팬아웃(fan-out)하는 구조를 권장한다.

---

## 요약

- **Change Streams**는 Oplog 기반의 실시간 변경 이벤트 구독 API로, Aggregation Pipeline 필터링과 Resume Token을 통해 장애 복구 가능한 이벤트 기반 아키텍처를 구현하게 해 준다.
- Pre/Post Image(MongoDB 6.0+)를 활성화하면 감사 로그(Audit Log)를 정확하게 남길 수 있으며, **Outbox 패턴**과 결합하면 트랜잭션과 외부 메시지 발행을 안전하게 분리할 수 있다.
- **Time Series Collections**는 `timeField`, `metaField`, `granularity`를 기반으로 데이터를 압축 버킷으로 저장해 스토리지 비용을 크게 절감하고 시간 범위 쿼리와 자동 TTL 만료를 기본 지원한다.
- 시계열 데이터 분석에는 `$dateTrunc`, `$densify`, `$fill`, `$setWindowFields` 조합이 표준 패턴이며, Change Streams는 시계열 컬렉션에 직접 열 수 없으므로 별도 알림 컬렉션으로 우회해야 한다.

## 연습문제

1. `orders` 컬렉션의 `delete` 및 `status` 변경 이벤트를 감지해 `order_audit_logs` 컬렉션에 기록하는 Change Streams 워커 스크립트를 작성하라. (Pre-Image와 Post-Image 옵션도 함께 설정할 것)
2. Resume Token이 Oplog 보존 기간 초과로 유실(`ChangeStreamHistoryLost`)되었을 때 서비스가 데이터를 복구하는 절차를 단계별로 설계해 보라.
3. 웹 서버 HTTP 로그(`timestamp`, `meta: { service, host, env }`, `latencyMs`, `statusCode`)를 저장하기 위한 시계열 컬렉션을 생성하고(보존 기간 30일), 5분 단위 평균 응답 시간과 95퍼센타일(`$percentile`, MongoDB 7.0+) 지연 시간을 구하는 집계 파이프라인을 작성하라.
4. `metaField`에 `requestId`를 포함하면 시계열 컬렉션의 압축 성능이 왜 급격히 나빠지는지 내부 버킷 구조를 근거로 설명하라.

---

[◀ 이전: 트랜잭션과 ACID 보장](ch10-트랜잭션과ACID보장.md) | [📖 목차](00-목차.md) | [다음: 전문 검색과 벡터 검색 입문 ▶](ch12-전문검색과벡터검색입문.md)
