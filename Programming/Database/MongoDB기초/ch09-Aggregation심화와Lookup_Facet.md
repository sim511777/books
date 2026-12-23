# 9장. Aggregation 심화와 Lookup/Facet

[◀ 이전: Aggregation Pipeline 기초](ch08-AggregationPipeline기초.md) | [📖 목차](00-목차.md) | [다음: 트랜잭션과 ACID 보장 ▶](ch10-트랜잭션과ACID보장.md)

---

8장에서는 단일 컬렉션 내부의 문서를 변환하고 그룹화하는 기초 스테이지를 익혔다. 그러나 실무의 분석·조회 요구는 단일 컬렉션에 머무르지 않는다. 주문과 고객·상품 정보를 결합해야 하고(조인), 검색 화면 하나를 그리기 위해 필터별 집계와 페이징된 목록을 동시에 내려줘야 하며(다중 패싯), 일자별 매출의 이동 평균이나 누적 합계를 계산해야 한다(윈도우 함수).

이 장에서는 Aggregation Pipeline의 심화 기능인 **`$lookup`과 `$graphLookup`**, **`$facet`**, **`$setWindowFields`**, 그리고 집계 결과를 영속화하는 **`$merge`와 `$out`**을 실제 이커머스 데이터로 실습한다.

## 9.1 실습용 보조 컬렉션 준비

8장에서 만든 `orders` 컬렉션에 더해 고객 정보(`customers`)와 상품 정보(`products`) 컬렉션을 생성하자.

```javascript
db.customers.drop();
db.customers.insertMany([
  { customerId: "CUST-01", name: "김민수", grade: "VIP", referrerId: null },
  { customerId: "CUST-02", name: "이서연", grade: "GOLD", referrerId: "CUST-01" },
  { customerId: "CUST-03", name: "박지훈", grade: "SILVER", referrerId: "CUST-02" },
  { customerId: "CUST-04", name: "최유진", grade: "GOLD", referrerId: "CUST-01" }
]);

db.products.drop();
db.products.insertMany([
  { sku: "NB-001", name: "울트라북 14인치", brand: "NovaTech", stock: 12, category: "electronics" },
  { sku: "MS-010", name: "무선 마우스", brand: "NovaTech", stock: 85, category: "electronics" },
  { sku: "NB-002", name: "게이밍 노트북", brand: "ApexGear", stock: 5, category: "electronics" },
  { sku: "BK-101", name: "MongoDB 실무 입문", brand: "TechPress", stock: 40, category: "books" },
  { sku: "BK-205", name: "분산 시스템 설계", brand: "TechPress", stock: 22, category: "books" },
  { sku: "CH-050", name: "인체공학 의자", brand: "ComfortLab", stock: 9, category: "furniture" }
]);

// 조인 성능 확보를 위한 인덱스 생성
db.customers.createIndex({ customerId: 1 }, { unique: true });
db.products.createIndex({ sku: 1 }, { unique: true });
```

> [!IMPORTANT]
> **`$lookup`의 대상 컬렉션 인덱스**
> `$lookup`에서 `foreignField`에 인덱스가 없으면 입력 문서 한 건마다 대상 컬렉션을 풀 스캔(Collection Scan)하게 되어 성능이 급격히 저하된다. 조인 키(`customerId`, `sku`)에는 반드시 인덱스를 미리 생성해야 한다.

---

## 9.2 컬렉션 간 조인: `$lookup`과 `$graphLookup`

### 기본 동등 조인(Equality Join)

`$lookup`은 관계형 데이터베이스의 `LEFT OUTER JOIN`과 동일하게 동작한다. 매칭되는 문서가 없더라도 원본 문서는 유지되며, 지정한 `as` 필드에 빈 배열 `[]`가 들어간다.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $lookup: {
      from: "customers",
      localField: "customerId",
      foreignField: "customerId",
      as: "customer"
    }
  },
  // customerId는 고유하므로 배열을 단일 객체로 풀어냄
  { $unwind: { path: "$customer", preserveNullAndEmptyArrays: true } },
  {
    $project: {
      _id: 0,
      orderId: 1,
      region: 1,
      customerName: "$customer.name",
      customerGrade: "$customer.grade"
    }
  }
]);
```

실행 결과:

```text
[
  { orderId: 'ORD-1001', region: 'Seoul', customerName: '김민수', customerGrade: 'VIP' },
  { orderId: 'ORD-1002', region: 'Busan', customerName: '이서연', customerGrade: 'GOLD' },
  { orderId: 'ORD-1004', region: 'Seoul', customerName: '박지훈', customerGrade: 'SILVER' },
  { orderId: 'ORD-1005', region: 'Daegu', customerName: '최유진', customerGrade: 'GOLD' }
]
```

### 서브 파이프라인 조인 (`let` + `pipeline`)

단순 키 일치를 넘어 **조건 필터링, 프로젝션, 정렬, 개수 제한**을 조인 대상 컬렉션 쪽에 밀어 넣고(pushdown) 싶을 때는 `let`과 `pipeline` 옵션을 함께 사용한다. MongoDB 5.0부터는 `localField`/`foreignField`와 `pipeline`을 동시에 결합하는 Correlated Subquery도 지원해 옵티마이저가 인덱스를 훨씬 잘 활용한다.

아래 예제는 각 고객이 완료한(`status: "completed"`) 최근 주문 1건과 총 주문 건수를 함께 조회한다.

```javascript
db.customers.aggregate([
  {
    $lookup: {
      from: "orders",
      localField: "customerId",
      foreignField: "customerId",
      pipeline: [
        { $match: { status: "completed" } },
        { $sort: { orderedAt: -1 } },
        {
          $project: {
            _id: 0,
            orderId: 1,
            orderedAt: 1,
            region: 1
          }
        }
      ],
      as: "completedOrders"
    }
  },
  {
    $project: {
      _id: 0,
      customerId: 1,
      name: 1,
      orderCount: { $size: "$completedOrders" },
      latestOrder: { $arrayElemAt: ["$completedOrders", 0] }
    }
  }
]);
```

### 재귀 탐색: `$graphLookup`

추천인 네트워크, 조직도, 카테고리 트리처럼 **자기 참조(self-referencing) 계층 구조**를 한 번의 쿼리로 탐색하려면 `$graphLookup`을 사용한다.

```javascript
db.customers.aggregate([
  { $match: { customerId: "CUST-01" } },
  {
    $graphLookup: {
      from: "customers",
      startWith: "$customerId",
      connectFromField: "customerId",
      connectToField: "referrerId",
      as: "referralNetwork",
      maxDepth: 5,
      depthField: "level"
    }
  },
  {
    $project: {
      _id: 0,
      name: 1,
      network: {
        $map: {
          input: "$referralNetwork",
          as: "r",
          in: { name: "$$r.name", level: "$$r.level" }
        }
      }
    }
  }
]);
```

실행 결과:

```text
[
  {
    name: '김민수',
    network: [
      { name: '이서연', level: 0 },
      { name: '최유진', level: 0 },
      { name: '박지훈', level: 1 }
    ]
  }
]
```

> [!WARNING]
> **조인 남용에 대한 경계**
> `$lookup`은 강력하지만 관계형 DB의 정규화된 스키마를 그대로 옮겨와 매 요청마다 4~5번씩 `$lookup`을 거는 설계는 MongoDB의 강점을 잃게 만든다. 자주 함께 조회되는 소규모 데이터는 **임베딩(Embedding)**이나 **확장 참조 패턴(Extended Reference Pattern)**으로 모델링하고, `$lookup`은 정규화가 불가피하거나 분석 배치에 한정해 사용하자.

---

## 9.3 다중 집계 파이프라인: `$facet`

이커머스 상품 검색 화면이나 관리자 대시보드에서는 **동일한 입력 데이터셋**을 바탕으로 여러 가지 집계 결과(예: 총 개수, 페이지네이션된 데이터 목록, 카테고리별 건수)를 한 번의 네트워크 왕복으로 받아야 하는 경우가 많다. `$facet`은 단일 스테이지 안에서 여러 개의 독립된 하위 파이프라인을 병렬 개념으로 실행하고 결과를 하나의 문서로 묶어 반환한다.

```mermaid
flowchart TD
    A["orders ($match: completed)"] --> B["$facet"]
    B --> C["summary (총 주문 수, 총 매출)"]
    B --> D["byRegion (지역별 집계)"]
    B --> E["pagedOrders (최신순 페이지)"]
    C --> F["단일 결과 문서"]
    D --> F
    E --> F
```

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $set: {
      netTotal: {
        $subtract: [
          {
            $sum: {
              $map: {
                input: "$items",
                as: "i",
                in: { $multiply: ["$$i.qty", "$$i.price"] }
              }
            }
          },
          "$discount"
        ]
      }
    }
  },
  {
    $facet: {
      summary: [
        {
          $group: {
            _id: null,
            totalOrders: { $sum: 1 },
            totalRevenue: { $sum: "$netTotal" },
            avgOrderValue: { $avg: "$netTotal" }
          }
        },
        { $project: { _id: 0, totalOrders: 1, totalRevenue: 1, avgOrderValue: { $round: ["$avgOrderValue", 0] } } }
      ],
      byRegion: [
        { $group: { _id: "$region", orders: { $sum: 1 }, revenue: { $sum: "$netTotal" } } },
        { $sort: { revenue: -1 } }
      ],
      pagedOrders: [
        { $sort: { orderedAt: -1 } },
        { $skip: 0 },
        { $limit: 2 },
        { $project: { _id: 0, orderId: 1, region: 1, netTotal: 1 } }
      ]
    }
  }
]);
```

실행 결과:

```text
[
  {
    summary: [ { totalOrders: 4, totalRevenue: 4216000, avgOrderValue: 1054000 } ],
    byRegion: [
      { _id: 'Seoul', orders: 2, revenue: 3382000 },
      { _id: 'Daegu', orders: 1, revenue: 730000 },
      { _id: 'Busan', orders: 1, revenue: 104000 }
    ],
    pagedOrders: [
      { orderId: 'ORD-1005', region: 'Daegu', netTotal: 730000 },
      { orderId: 'ORD-1004', region: 'Seoul', netTotal: 1912000 }
    ]
  }
]
```

> [!TIP]
> **`$facet` 사용 시 주의사항 두 가지**
> 1. `$facet`의 출력은 **단일 BSON 문서**이므로 모든 하위 파이프라인 결과의 합계가 **16MB를 넘으면 실패**한다. 따라서 목록 반환 하위 파이프라인에는 반드시 `$limit`을 걸어야 한다.
> 2. `$facet` 내부의 하위 파이프라인은 컬렉션 인덱스를 직접 사용하지 못한다. 앞단 `$match`에서 필터링 범위를 최대한 좁힌 뒤 `$facet`으로 진입해야 한다.

---

## 9.4 윈도우 함수: `$setWindowFields`

SQL의 `OVER (PARTITION BY ... ORDER BY ... ROWS/RANGE BETWEEN ...)`에 해당하는 스테이지가 MongoDB 5.0에서 도입된 **`$setWindowFields`**다. `$group`처럼 문서를 하나로 압축하지 않고 **개별 문서를 유지한 채** 누적 합계, 이동 평균, 순위(`$rank`, `$denseRank`, `$documentNumber`), 직전/직후 값(`$shift`)을 계산할 수 있다.

일자별 완료 주문을 기준으로 **누적 매출액**, **최근 2건 이동 평균**, **매출 순위**를 동시에 구해 보자.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $set: {
      netTotal: {
        $subtract: [
          {
            $sum: {
              $map: {
                input: "$items",
                as: "i",
                in: { $multiply: ["$$i.qty", "$$i.price"] }
              }
            }
          },
          "$discount"
        ]
      }
    }
  },
  {
    $setWindowFields: {
      sortBy: { orderedAt: 1 },
      output: {
        runningTotal: {
          $sum: "$netTotal",
          window: { documents: ["unbounded", "current"] }
        },
        movingAvg2: {
          $avg: "$netTotal",
          window: { documents: [-1, 0] }
        },
        prevOrderTotal: {
          $shift: { output: "$netTotal", by: -1, default: null }
        }
      }
    }
  },
  {
    $setWindowFields: {
      sortBy: { netTotal: -1 },
      output: {
        revenueRank: { $denseRank: {} }
      }
    }
  },
  {
    $project: {
      _id: 0,
      orderId: 1,
      orderedAt: 1,
      netTotal: 1,
      runningTotal: 1,
      movingAvg2: { $round: ["$movingAvg2", 0] },
      prevOrderTotal: 1,
      revenueRank: 1
    }
  },
  { $sort: { orderedAt: 1 } }
]);
```

실행 결과:

```text
[
  { orderId: 'ORD-1001', orderedAt: 2025-03-01T10:15:00.000Z, netTotal: 1470000, runningTotal: 1470000, movingAvg2: 1470000, prevOrderTotal: null, revenueRank: 2 },
  { orderId: 'ORD-1002', orderedAt: 2025-03-02T14:30:00.000Z, netTotal: 104000, runningTotal: 1574000, movingAvg2: 787000, prevOrderTotal: 1470000, revenueRank: 4 },
  { orderId: 'ORD-1004', orderedAt: 2025-03-05T18:45:00.000Z, netTotal: 1912000, runningTotal: 3486000, movingAvg2: 1008000, prevOrderTotal: 104000, revenueRank: 1 },
  { orderId: 'ORD-1005', orderedAt: 2025-03-10T11:20:00.000Z, netTotal: 730000, runningTotal: 4216000, movingAvg2: 1321000, prevOrderTotal: 1912000, revenueRank: 3 }
]
```

시간 기반 윈도우(`range: [-7, 0], unit: "day"`)를 지정하면 문서 개수가 아닌 **날짜 간격 기준**으로 "최근 7일 이동 평균" 같은 분석도 간단하게 작성할 수 있다. 또한 `partitionBy: "$region"`을 추가하면 지역별로 독립된 윈도우가 계산된다.

---

## 9.5 결과 영속화: `$merge`와 `$out`

무거운 집계 쿼리를 대시보드가 열릴 때마다 매번 실행하면 운영 클러스터에 큰 부담을 준다. 배치 스케줄러로 집계 결과를 **머티리얼라이즈드 뷰(Materialized View)** 성격의 요약 컬렉션에 저장해 두고 조회하면 응답 속도를 밀리초 단위로 유지할 수 있다.

| 비교 항목 | `$out` | `$merge` |
| --- | --- | --- |
| 대상 컬렉션 처리 | **기존 컬렉션 전체를 교체** | 기존 문서와 **병합(Insert / Merge / Replace / Keep)** |
| 증분 업데이트 | 불가능 | 가능 (`on` 키 기준) |
| Sharded Collection 출력 | 불가 | 가능 |
| 출력 위치 | 동일 DB만 가능 | 다른 DB로도 출력 가능 |
| 권장 용도 | 소규모 임시 스냅샷 교체 | **실무 배치·일별/월별 롤업 컬렉션 유지** |

아래는 일별·지역별 매출 요약을 `daily_sales_summary` 컬렉션에 멱등(idempotent)하게 병합하는 예제다.

```javascript
// 최초 1회: $merge의 on 키에는 반드시 유니크 인덱스가 있어야 함
db.daily_sales_summary.createIndex({ day: 1, region: 1 }, { unique: true });

db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $set: {
      day: { $dateToString: { format: "%Y-%m-%d", date: "$orderedAt", timezone: "Asia/Seoul" } },
      netTotal: {
        $subtract: [
          {
            $sum: {
              $map: { input: "$items", as: "i", in: { $multiply: ["$$i.qty", "$$i.price"] } }
            }
          },
          "$discount"
        ]
      }
    }
  },
  {
    $group: {
      _id: { day: "$day", region: "$region" },
      orderCount: { $sum: 1 },
      totalRevenue: { $sum: "$netTotal" }
    }
  },
  {
    $project: {
      _id: 0,
      day: "$_id.day",
      region: "$_id.region",
      orderCount: 1,
      totalRevenue: 1,
      updatedAt: "$$NOW"
    }
  },
  {
    $merge: {
      into: "daily_sales_summary",
      on: ["day", "region"],
      whenMatched: "replace",
      whenNotMatched: "insert"
    }
  }
]);
```

> [!NOTE]
> `$$NOW`는 파이프라인이 실행되는 현재 시각을 반환하는 시스템 변수다. 배치 재실행 시점이 언제인지 `updatedAt`으로 추적할 수 있어 운영 모니터링에 유용하다.

### 재사용 가능한 Aggregation View 생성

물리적 저장 공간 없이 읽기 전용 가상 컬렉션을 만들고 싶다면 **Standard View**를 생성한다. 뷰를 조회할 때마다 내부 파이프라인이 실행된다.

```javascript
db.createView("v_completed_orders", "orders", [
  { $match: { status: "completed" } },
  { $unset: ["discount"] }
]);

db.v_completed_orders.find({ region: "Seoul" });
```

---

## 요약

- `$lookup`은 컬렉션 간 `LEFT OUTER JOIN`을 수행하며, `foreignField`에 인덱스를 반드시 생성해야 한다. `pipeline`과 결합하면 조인 대상 문서를 조기에 필터링·정렬할 수 있다.
- `$graphLookup`은 추천인 네트워크나 조직도 같은 재귀 계층 구조를 단일 쿼리로 탐색한다.
- `$facet`은 한 번의 파이프라인 실행으로 여러 집계와 페이징 목록을 동시에 반환하지만, 결과 크기가 16MB 한도를 넘지 않도록 주의해야 한다.
- `$setWindowFields`는 문서를 압축하지 않고 누적 합계, 이동 평균, 순위, 이전 행 비교(`$shift`) 같은 윈도우 분석을 제공한다.
- 반복적인 무거운 집계는 `$merge`를 이용해 요약 컬렉션(On-demand Materialized View)에 증분 저장하여 조회 성능을 극대화한다.

## 연습문제

1. `orders`의 `items`를 `$unwind`한 뒤 `products` 컬렉션과 `sku` 기준으로 `$lookup`하여, 브랜드(`brand`)별 총 판매 수량과 총 매출을 구하는 파이프라인을 작성하라.
2. `customers` 컬렉션에서 각 고객의 `completed` 주문 총액과 주문 수를 `$lookup`으로 결합하고, `$facet`을 이용해 등급별(`grade`) 요약 통계와 매출 상위 3명의 고객 목록을 한 번에 반환하라.
3. `$setWindowFields`의 `partitionBy`를 활용해 `region`별로 주문 금액 기준 순위(`$rank`)를 부여하고, 각 주문이 해당 지역 최고 주문 금액 대비 차지하는 비율(%)을 소수점 첫째 자리까지 계산하라.
4. `monthly_category_summary` 컬렉션을 설계하고 유니크 인덱스를 생성한 뒤, `$merge`로 월별·카테고리별 매출 요약이 멱등하게 갱신되는 파이프라인을 작성하라.

---

[◀ 이전: Aggregation Pipeline 기초](ch08-AggregationPipeline기초.md) | [📖 목차](00-목차.md) | [다음: 트랜잭션과 ACID 보장 ▶](ch10-트랜잭션과ACID보장.md)
