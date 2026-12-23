# 8장. Aggregation Pipeline 기초

[◀ 이전: 인덱스 전략과 쿼리 최적화](ch07-인덱스전략과쿼리최적화.md) | [📖 목차](00-목차.md) | [다음: Aggregation 심화와 Lookup/Facet ▶](ch09-Aggregation심화와Lookup_Facet.md)

---

단순한 `find()` 쿼리는 조건에 맞는 문서를 찾아 반환하는 데 최적화되어 있다. 하지만 실무에서는 "지난달 카테고리별 총매출과 평균 주문 금액을 구하고, 매출 상위 5개 카테고리만 내림차순으로 정렬해 보고서로 출력"하는 식의 **데이터 가공·집계·분석** 요구가 훨씬 자주 등장한다. 관계형 데이터베이스에서 `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `SELECT` 절이 담당하던 역할을 MongoDB에서는 **Aggregation Pipeline(집계 파이프라인)**이 수행한다.

Aggregation Pipeline은 유닉스 셸의 파이프(`|`)와 같은 개념이다. 하나의 스테이지(stage)를 통과한 문서 스트림이 다음 스테이지의 입력으로 전달되며, 각 스테이지는 필터링, 필드 변형, 배열 분해, 그룹화, 정렬 등의 단일 변환 작업을 책임진다. 이 장에서는 MongoDB 7.0/8.0 환경에서 Aggregation Pipeline의 핵심 동작 원리와 필수 스테이지(`$match`, `$project`, `$addFields`, `$group`, `$unwind`, `$sort`, `$limit`, `$skip`), 표현식(Expression)과 누적기(Accumulator), 그리고 파이프라인 최적화 전략을 체계적으로 다룬다.

## 8.1 Aggregation Pipeline의 구조와 실행 원리

Aggregation Pipeline은 문서 배열을 인자로 받는 `db.collection.aggregate(pipeline, options)` 메서드로 실행한다. 파이프라인 내부의 각 객체는 `$`로 시작하는 하나의 스테이지 연산자를 키로 가진다.

```mermaid
flowchart LR
    A["원본 컬렉션 (orders)"] --> B["$match (필터링)"]
    B --> C["$unwind (배열 분해)"]
    C --> D["$group (그룹 집계)"]
    D --> E["$project (필드 가공)"]
    E --> F["$sort / $limit (정렬 및 제한)"]
    F --> G["결과 커서"]
```

### 실습용 샘플 데이터 준비

이 장과 다음 장의 예제에서 공통으로 사용할 이커머스 주문 컬렉션(`orders`)을 구성해 보자. `mongosh`에서 아래 스크립트를 실행하면 이후 모든 쿼리를 직접 재현할 수 있다.

```javascript
db.orders.drop();

db.orders.insertMany([
  {
    orderId: "ORD-1001",
    customerId: "CUST-01",
    status: "completed",
    orderedAt: ISODate("2025-03-01T10:15:00Z"),
    region: "Seoul",
    items: [
      { sku: "NB-001", name: "울트라북 14인치", category: "electronics", qty: 1, price: 1450000 },
      { sku: "MS-010", name: "무선 마우스", category: "electronics", qty: 2, price: 35000 }
    ],
    discount: 50000
  },
  {
    orderId: "ORD-1002",
    customerId: "CUST-02",
    status: "completed",
    orderedAt: ISODate("2025-03-02T14:30:00Z"),
    region: "Busan",
    items: [
      { sku: "BK-101", name: "MongoDB 실무 입문", category: "books", qty: 2, price: 32000 },
      { sku: "BK-205", name: "분산 시스템 설계", category: "books", qty: 1, price: 40000 }
    ],
    discount: 0
  },
  {
    orderId: "ORD-1003",
    customerId: "CUST-01",
    status: "cancelled",
    orderedAt: ISODate("2025-03-03T09:00:00Z"),
    region: "Seoul",
    items: [
      { sku: "CH-050", name: "인체공학 의자", category: "furniture", qty: 1, price: 380000 }
    ],
    discount: 20000
  },
  {
    orderId: "ORD-1004",
    customerId: "CUST-03",
    status: "completed",
    orderedAt: ISODate("2025-03-05T18:45:00Z"),
    region: "Seoul",
    items: [
      { sku: "NB-002", name: "게이밍 노트북", category: "electronics", qty: 1, price: 1980000 },
      { sku: "BK-101", name: "MongoDB 실무 입문", category: "books", qty: 1, price: 32000 }
    ],
    discount: 100000
  },
  {
    orderId: "ORD-1005",
    customerId: "CUST-04",
    status: "completed",
    orderedAt: ISODate("2025-03-10T11:20:00Z"),
    region: "Daegu",
    items: [
      { sku: "CH-050", name: "인체공학 의자", category: "furniture", qty: 2, price: 380000 }
    ],
    discount: 30000
  }
]);
```

### SQL과 Aggregation Pipeline의 대응 관계

관계형 데이터베이스에 익숙한 개발자라면 아래 대응표를 통해 스테이지의 역할을 직관적으로 이해할 수 있다.

| SQL 절 / 기능 | Aggregation Pipeline 스테이지 | 비고 |
| --- | --- | --- |
| `WHERE` | `$match` (앞부분 배치) | 인덱스 활용 가능 |
| `GROUP BY` | `$group` | `_id`에 그룹 기준 명시 |
| `HAVING` | `$match` (`$group` 이후 배치) | 집계 결과 필터링 |
| `SELECT` / 컬럼 별칭 | `$project` / `$set` (`$addFields`) | 필드 선택, 제외, 계산 필드 추가 |
| `ORDER BY` | `$sort` | `1`(오름차순), `-1`(내림차순) |
| `LIMIT` / `OFFSET` | `$limit` / `$skip` | 페이지네이션 구현 |
| `COUNT(*)` | `$count` 또는 `$group` + `$sum: 1` | 문서 수 계산 |
| `DISTINCT` | `$group` (`_id: "$field"`) | 고유 값 추출 |

> [!NOTE]
> **Slot-Based Execution Engine(SBE)과 MongoDB 7.0/8.0**
> MongoDB 5.2부터 도입되고 7.0/8.0에서 성숙해진 **SBE(Slot-Based Execution Engine)**는 `$group`, `$match`, `$lookup` 등 핵심 집계 연산을 더 낮은 오버헤드로 실행한다. 특히 8.0에서는 정렬과 해시 기반 그룹화 성능이 크게 향상되어 대용량 분석 워크로드에서도 집계 파이프라인의 응답성이 안정적으로 유지된다.

---

## 8.2 핵심 변환 스테이지: `$match`, `$project`, `$addFields`, `$unset`

### `$match`: 파이프라인의 문지기

`$match`는 `find()`와 동일한 쿼리 문법으로 문서를 걸러낸다. **가능하면 파이프라인의 가장 앞단에 배치**해야 두 가지 이점을 모두 얻는다.

1. 컬렉션 인덱스를 사용해 디스크/메모리에서 읽는 문서 수를 줄인다.
2. 후속 스테이지(`$unwind`, `$group`, `$lookup` 등)가 처리해야 할 데이터 크기를 줄인다.

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed",
      orderedAt: {
        $gte: ISODate("2025-03-01T00:00:00Z"),
        $lt: ISODate("2025-04-01T00:00:00Z")
      }
    }
  }
]);
```

> [!WARNING]
> `$match` 내부에서 `$expr`을 사용해 두 필드를 비교하거나 계산식을 쓰면 일반 쿼리와 달리 일부 인덱스 최적화가 제한될 수 있다. 정적인 범위 조건은 항상 일반 연산자(`$gte`, `$lt`, `$in` 등)로 분리해 작성하자.

### `$project`: 출력 형태 재구성

`$project`는 출력 문서에 포함할 필드(`1`), 제외할 필드(`0`), 그리고 표현식으로 새로 계산한 필드를 지정한다. `_id`는 명시적으로 `0`을 주지 않는 한 기본으로 포함된다.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $project: {
      _id: 0,
      orderId: 1,
      region: 1,
      itemCount: { $size: "$items" },
      orderYearMonth: {
        $dateToString: { format: "%Y-%m", date: "$orderedAt", timezone: "Asia/Seoul" }
      }
    }
  }
]);
```

실행 결과:

```text
[
  { orderId: 'ORD-1001', region: 'Seoul', itemCount: 2, orderYearMonth: '2025-03' },
  { orderId: 'ORD-1002', region: 'Busan', itemCount: 2, orderYearMonth: '2025-03' },
  { orderId: 'ORD-1004', region: 'Seoul', itemCount: 2, orderYearMonth: '2025-03' },
  { orderId: 'ORD-1005', region: 'Daegu', itemCount: 1, orderYearMonth: '2025-03' }
]
```

### `$addFields` / `$set`과 `$unset`

기존 필드를 모두 유지하면서 계산 필드만 몇 개 추가하거나 덮어쓰고 싶다면 `$project`에 모든 필드를 일일이 `1`로 적는 대신 **`$set`**(또는 별칭인 `$addFields`)을 사용하는 것이 훨씬 간결하고 안전하다. 반대로 민감하거나 불필요한 필드만 제거할 때는 **`$unset`**을 쓴다.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $set: {
      grossTotal: {
        $reduce: {
          input: "$items",
          initialValue: 0,
          in: { $add: ["$$value", { $multiply: ["$$this.qty", "$$this.price"] }] }
        }
      }
    }
  },
  {
    $set: {
      netTotal: { $subtract: ["$grossTotal", "$discount"] }
    }
  },
  { $unset: ["items", "discount"] }
]);
```

`$set`을 연속으로 두 번 사용하면 두 번째 `$set`에서 방금 계산한 `$grossTotal`을 바로 참조할 수 있다. 한 스테이지 안에서 새로 정의한 필드를 같은 스테이지의 다른 필드 계산에 참조할 수 없기 때문에 의존성이 있는 계산은 스테이지를 분리하는 것이 정석이다.

---

## 8.3 배열 분해와 그룹 집계: `$unwind`와 `$group`

### `$unwind`: 배열 필드를 개별 문서로 펼치기

이커머스 주문 문서처럼 `items` 배열 안에 여러 상품이 중첩되어 있는 경우, 상품별 또는 카테고리별 매출을 집계하려면 먼저 배열을 분해해야 한다. `$unwind`는 배열 요소 하나당 문서 하나를 복제해 생성한다.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $unwind: {
      path: "$items",
      includeArrayIndex: "itemIndex",
      preserveNullAndEmptyArrays: false
    }
  },
  {
    $project: {
      _id: 0,
      orderId: 1,
      itemIndex: 1,
      sku: "$items.sku",
      category: "$items.category",
      lineTotal: { $multiply: ["$items.qty", "$items.price"] }
    }
  }
]);
```

- `preserveNullAndEmptyArrays: true`: 배열 필드가 없거나(`null`), 빈 배열(`[]`)이어도 원본 문서를 버리지 않고 유지한다(SQL의 `LEFT OUTER JOIN`과 유사). 기본값은 `false`이므로 누락 방지가 필요한 보고서 쿼리에서는 주의해야 한다.
- `includeArrayIndex`: 분해 전 배열에서의 인덱스(0, 1, 2...)를 지정한 필드에 저장한다.

### `$group`과 핵심 누적기(Accumulator)

`$group`은 `_id` 필드에 지정한 기준 값으로 문서를 묶고, 각 그룹에 대해 누적기 연산자를 계산한다. `_id: null`을 지정하면 전체 문서를 하나의 그룹으로 집계한다.

자주 쓰이는 누적기는 다음과 같다.

| 누적기 | 설명 |
| --- | --- |
| `$sum` | 숫자 합계 (`$sum: 1`은 문서 개수 카운트) |
| `$avg` | 숫자 평균 (숫자가 아닌 값은 무시) |
| `$min` / `$max` | 그룹 내 최솟값 / 최댓값 |
| `$first` / `$last` | 그룹 내 첫 번째 / 마지막 값 (직전 `$sort`와 함께 사용) |
| `$topN` / `$bottomN` | 그룹 내 상위/하위 N개 요소 반환 (MongoDB 5.2+) |
| `$push` | 값을 배열에 추가 (중복 허용) |
| `$addToSet` | 고유 값만 배열에 추가 (중복 제거) |
| `$count` | 그룹 내 문서 수 (MongoDB 5.0+, `$sum: 1`과 동일) |

카테고리별 총매출, 판매 수량, 평균 단가, 그리고 고유 주문 수를 구해 보자.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $unwind: "$items" },
  {
    $group: {
      _id: "$items.category",
      totalRevenue: { $sum: { $multiply: ["$items.qty", "$items.price"] } },
      totalQty: { $sum: "$items.qty" },
      avgUnitPrice: { $avg: "$items.price" },
      orderIds: { $addToSet: "$orderId" }
    }
  },
  {
    $project: {
      _id: 0,
      category: "$_id",
      totalRevenue: 1,
      totalQty: 1,
      avgUnitPrice: { $round: ["$avgUnitPrice", 0] },
      uniqueOrders: { $size: "$orderIds" }
    }
  },
  { $sort: { totalRevenue: -1 } }
]);
```

실행 결과:

```text
[
  { totalRevenue: 3500000, totalQty: 4, avgUnitPrice: 1155000, category: 'electronics', uniqueOrders: 2 },
  { totalRevenue: 760000, totalQty: 2, avgUnitPrice: 380000, category: 'furniture', uniqueOrders: 1 },
  { totalRevenue: 136000, totalQty: 4, avgUnitPrice: 34667, category: 'books', uniqueOrders: 2 }
]
```

> [!TIP]
> **복합 키로 그룹화하기**
> 지역과 카테고리의 조합으로 집계하려면 `_id`에 문서를 지정하면 된다.
> ```javascript
> { $group: { _id: { region: "$region", category: "$items.category" }, revenue: { $sum: "$lineTotal" } } }
> ```
> 그리고 `$addToSet`으로 수만 개 이상의 ID를 모으면 BSON 문서 16MB 한도에 걸릴 수 있다. 대용량 데이터에서 고유 개수(distinct count)가 필요하다면 2단계 `$group`(먼저 `{ _id: { category: ..., orderId: ... } }`로 중복 제거 후 다시 `category`로 `$sum: 1`) 패턴을 사용하자.

---

## 8.4 정렬·제한·조건 표현식과 `$bucket`

### `$sort`, `$skip`, `$limit`, `$sortByCount`

파이프라인에서 `$sort` 바로 뒤에 `$limit`을 두면 MongoDB는 **Top-K Sort 최적화**를 자동으로 적용한다. 전체 문서를 메모리에 정렬하는 대신 상위 K개만 유지하는 힙(Heap)을 사용해 메모리 사용량과 CPU 시간을 대폭 줄인다.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $unwind: "$items" },
  { $sortByCount: "$items.category" }
]);
```

`$sortByCount`는 `{ $group: { _id: "$expr", count: { $sum: 1 } } }` + `{ $sort: { count: -1 } }`을 한 줄로 줄여 주는 편의 스테이지다. 탐색적 데이터 분석 시 매우 유용하다.

### 조건 표현식: `$cond`와 `$switch`

금액 구간이나 상태에 따라 동적으로 등급을 부여할 때는 `$cond`(이분법 `if-then-else`) 또는 `$switch`(다중 분기)를 사용한다.

```javascript
db.orders.aggregate([
  { $match: { status: "completed" } },
  {
    $set: {
      grossTotal: {
        $sum: {
          $map: {
            input: "$items",
            as: "item",
            in: { $multiply: ["$$item.qty", "$$item.price"] }
          }
        }
      }
    }
  },
  {
    $project: {
      _id: 0,
      orderId: 1,
      grossTotal: 1,
      tier: {
        $switch: {
          branches: [
            { case: { $gte: ["$grossTotal", 1500000] }, then: "VIP" },
            { case: { $gte: ["$grossTotal", 500000] }, then: "GOLD" }
          ],
          default: "STANDARD"
        }
      }
    }
  }
]);
```

여기서는 `$reduce` 대신 `$sum` + `$map` 조합을 사용했다. 가독성 면에서 단순 합산은 `$sum` + `$map`이 더 직관적인 경우가 많다.

### 구간별 집계: `$bucket`

매출액을 일정 구간(히스토그램)으로 묶어 주문 분포를 확인하고 싶다면 `$bucket`을 사용한다.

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
    $bucket: {
      groupBy: "$netTotal",
      boundaries: [0, 200000, 1000000, 2000000],
      default: "200만원 이상",
      output: {
        orderCount: { $sum: 1 },
        orders: { $push: "$orderId" }
      }
    }
  }
]);
```

`boundaries`의 각 구간은 하한 포함(`>=`), 상한 미포함(`<`)으로 동작한다. 예를 들어 `0`과 `200000` 사이는 `[0, 200000)` 구간이다.

---

## 8.5 파이프라인 최적화와 메모리 한계 관리

### 1. 실행 계획(`explain`)으로 인덱스 사용 여부 확인

Aggregation Pipeline도 `explain("executionStats")`를 통해 인덱스 사용 여부와 각 스테이지의 실행 통계를 점검할 수 있다.

```javascript
db.orders.explain("executionStats").aggregate([
  { $match: { status: "completed", region: "Seoul" } },
  { $group: { _id: "$customerId", cnt: { $sum: 1 } } }
]);
```

MongoDB 옵티마이저는 내부적으로 다음과 같은 자동 최적화를 수행한다.

- **스테이지 병합**: 인접한 `$match` 스테이지 병합, `$sort` + `$limit` 코얼레싱(Coalescing)
- **스테이지 재배치**: 필드 의존성이 없다면 `$project`나 `$addFields` 뒤의 `$match`를 앞으로 끌어올림
- **불필요한 필드 제거(Projection Pushdown)**: 파이프라인 전체에서 사용하지 않는 필드를 조기에 제외

### 2. 100MB 메모리 한계와 `allowDiskUse`

`$group`, `$sort` 등 블로킹 스테이지(blocking stage)는 기본적으로 **스테이지당 100MB의 메모리 제한**이 있다. MongoDB 6.0부터는 `allowDiskUse: true`가 기본값으로 활성화되어 한도를 넘으면 임시 디스크 파일로 스필(spill)하여 쿼리 실패를 방지한다.

> [!IMPORTANT]
> **디스크 스필에 의존하지 말 것**
> `allowDiskUse: true`가 쿼리 오류는 막아 주지만, 디스크 I/O가 발생하면 응답 시간이 수십 배 느려질 수 있다. 운영 환경에서 디스크 스필이 자주 관측된다면 `$match` 범위 축소, 복합 인덱스 추가, 또는 사전 집계 패턴(Computed Pattern / Bucket Pattern) 도입을 검토해야 한다.

### 흔히 저지르는 실수

1. **`$unwind`를 `$match`보다 먼저 배치**: 불필요한 `cancelled` 상태 문서의 배열까지 모두 분해해 CPU와 메모리를 낭비한다.
2. **문자열 날짜 비교**: `orderedAt`을 ISODate가 아닌 문자열로 저장해 두면 `$dateToString`, `$dateTrunc` 같은 날짜 연산자를 바로 쓸 수 없다.
3. **16MB 결과 문서 한도 간과**: `$group`에서 `$push: "$$ROOT"`로 전체 문서를 배열에 모으다 보면 BSON 최대 문서 크기(16MB) 초과 오류가 발생한다. 꼭 필요한 필드만 추려 `$push`하자.

---

## 요약

- Aggregation Pipeline은 문서를 여러 스테이지에 순차 통과시켜 필터링·변형·집계·정렬을 수행하는 데이터 처리 엔진이다.
- `$match`를 가능한 앞단에 배치해 인덱스 활용과 처리 데이터 축소를 이끌어내고, `$project`와 `$set`/`$unset`으로 문서 형태를 간결하게 다듬는다.
- `$unwind`로 배열을 분해하고 `$group`의 누적기(`$sum`, `$avg`, `$addToSet`, `$count` 등)로 그룹 통계를 계산한다.
- `$sort` + `$limit`은 Top-K Sort 최적화가 적용되며, `$cond`/`$switch`/`$bucket`으로 유연한 조건 분기와 구간 집계를 작성할 수 있다.
- `explain("executionStats")`로 인덱스 사용과 병목 스테이지를 점검하고, 100MB 메모리 한계와 16MB 문서 한계를 항상 염두에 두자.

## 연습문제

1. `orders` 컬렉션에서 `status`가 `"completed"`이고 `region`이 `"Seoul"`인 주문만 대상으로, 고객(`customerId`)별 총 구매 건수와 총 할인액(`discount` 합계)을 구하는 파이프라인을 작성하라.
2. 각 주문 문서의 `items` 배열에서 단가(`price`)가 100,000원 이상인 상품만 골라내어 카테고리별 총 판매 수량(`qty` 합계)을 내림차순으로 출력하라. (`$match` → `$unwind` → `$match` → `$group` → `$sort` 흐름을 활용할 것)
3. `$bucket`을 사용하지 않고 `$switch`와 `$group`만으로 주문 총액(할인 전 금액) 기준 `"고가(100만원 이상)"`, `"중가(30만원~100만원 미만)"`, `"소액(30만원 미만)"` 등급별 주문 수와 평균 주문 금액을 계산하라.
4. `orderedAt`을 `"Asia/Seoul"` 시간대 기준 요일(`%u` 또는 `$dayOfWeek`)로 변환하여, 요일별 주문 건수가 가장 많은 상위 3개 요일을 출력하는 파이프라인을 작성하고 `explain("executionStats")`로 실행 계획을 확인하라.

---

[◀ 이전: 인덱스 전략과 쿼리 최적화](ch07-인덱스전략과쿼리최적화.md) | [📖 목차](00-목차.md) | [다음: Aggregation 심화와 Lookup/Facet ▶](ch09-Aggregation심화와Lookup_Facet.md)
