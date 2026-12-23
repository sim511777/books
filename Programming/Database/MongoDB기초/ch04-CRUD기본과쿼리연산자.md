# 4장. CRUD 기본과 쿼리 연산자

[◀ 이전: 3장. 문서 모델과 BSON 데이터 타입](ch03-문서모델과BSON데이터타입.md) | [📖 목차](00-목차.md) | [다음: 5장. 업데이트 연산자와 배열 처리 ▶](ch05-업데이트연산자와배열처리.md)

---

MongoDB의 모든 데이터 조작은 컬렉션(Collection)을 대상으로 하는 CRUD(Create, Read, Update, Delete) 연산으로 이루어집니다. 이 장에서는 MongoDB 7.0/8.0의 `mongosh` 환경을 기준으로 문서의 삽입, 조회, 삭제 기본기와 실무에서 자주 사용하는 비교·논리·요소·배열·평가 쿼리 연산자, 그리고 커서(Cursor) 제어 기법을 체계적으로 다룹니다. 업데이트 연산자와 배열 심화 조작은 5장에서 집중적으로 살펴봅니다.

## 4.1 실습 데이터베이스와 샘플 데이터 준비

이 장의 모든 예제는 `shopdb` 데이터베이스의 `products`와 `orders` 컬렉션을 기준으로 진행합니다. 먼저 `mongosh`에서 데이터베이스를 선택하고 샘플 문서를 삽입합니다.

```javascript
use shopdb

db.products.drop()
db.orders.drop()

db.products.insertMany([
  {
    _id: "P001",
    name: "무선 기계식 키보드",
    category: "electronics",
    brand: "KeyCraft",
    price: 129000,
    stock: 45,
    tags: ["wireless", "mechanical", "bluetooth"],
    specs: { switch: "brown", layout: "TKL", weightGram: 820 },
    rating: { avg: 4.7, count: 128 },
    active: true,
    createdAt: ISODate("2025-01-10T09:00:00Z")
  },
  {
    _id: "P002",
    name: "초경량 무선 마우스",
    category: "electronics",
    brand: "GlideLab",
    price: 69000,
    stock: 120,
    tags: ["wireless", "ergonomic", "usb-c"],
    specs: { dpi: 26000, weightGram: 58 },
    rating: { avg: 4.5, count: 214 },
    active: true,
    createdAt: ISODate("2025-02-05T11:30:00Z")
  },
  {
    _id: "P003",
    name: "4K 27인치 모니터",
    category: "electronics",
    brand: "ViewPro",
    price: 459000,
    stock: 0,
    tags: ["4k", "ips", "usb-c"],
    specs: { sizeInch: 27, refreshHz: 60, panel: "IPS" },
    rating: { avg: 4.8, count: 64 },
    active: false,
    createdAt: ISODate("2025-02-20T03:00:00Z")
  },
  {
    _id: "P004",
    name: "에르고노믹 데스크 매트",
    category: "accessories",
    brand: "DeskMood",
    price: 29000,
    stock: 200,
    tags: ["desk", "felt", "large"],
    specs: { widthCm: 90, heightCm: 40 },
    rating: { avg: 4.3, count: 89 },
    active: true,
    createdAt: ISODate("2025-03-01T08:00:00Z")
  },
  {
    _id: "P005",
    name: "노트북 알루미늄 거치대",
    category: "accessories",
    brand: "DeskMood",
    price: 42000,
    stock: 30,
    tags: ["aluminum", "portable", "ergonomic"],
    specs: { adjustable: true, weightGram: 610 },
    rating: { avg: 4.6, count: 152 },
    active: true,
    createdAt: ISODate("2025-03-12T10:15:00Z")
  }
])
```

실행 결과로 삽입된 문서의 `_id` 맵이 반환됩니다.

```text
{
  acknowledged: true,
  insertedIds: { '0': 'P001', '1': 'P002', '2': 'P003', '3': 'P004', '4': 'P005' }
}
```

## 4.2 문서 삽입: `insertOne`과 `insertMany`

MongoDB는 존재하지 않는 컬렉션에 첫 문서를 삽입하는 순간 컬렉션을 자동으로 생성합니다. 또한 문서에 `_id` 필드를 생략하면 드라이버나 서버가 고유한 `ObjectId`를 자동 생성합니다.

### 단건 삽입 (`insertOne`)

```javascript
db.orders.insertOne({
  orderNo: "ORD-2025-1001",
  customerId: "U100",
  status: "PAID",
  items: [
    { productId: "P001", qty: 1, unitPrice: 129000 },
    { productId: "P004", qty: 2, unitPrice: 29000 }
  ],
  totalAmount: 187000,
  orderedAt: ISODate("2025-03-20T06:20:00Z")
})
```

출력 예시:

```text
{
  acknowledged: true,
  insertedId: ObjectId('67dbaff08a1c2e3f4b901234')
}
```

### 다건 삽입 (`insertMany`)과 `ordered` 옵션

`insertMany()`는 한 번의 네트워크 왕복(Round-trip)으로 여러 문서를 삽입하므로 대량 적재 시 성능 이점이 큽니다. 기본값 `ordered: true`에서는 중간에 `_id` 중복 같은 오류가 발생하면 이후 문서는 삽입되지 않고 중단됩니다.

```javascript
db.products.insertMany(
  [
    { _id: "P006", name: "USB-C 허브", category: "accessories", price: 54000, stock: 75, active: true },
    { _id: "P001", name: "중복 테스트", category: "electronics", price: 1000, stock: 1, active: true },
    { _id: "P007", name: "웹캠 FHD", category: "electronics", price: 89000, stock: 40, active: true }
  ],
  { ordered: false }
)
```

`ordered: false`로 지정하면 `P001` 중복 오류만 기록하고 `P006`과 `P007`은 모두 정상 삽입됩니다. 병렬 처리나 부분 실패를 허용하는 배치 적재에서는 `ordered: false`가 유용합니다.

> **참고 (Write Concern)**
> `insertOne`, `insertMany`에는 `{ writeConcern: { w: "majority", j: true } }`처럼 내구성 수준을 지정할 수 있습니다. 프로덕션 Replica Set 환경에서는 중요한 결제·주문 데이터에 `w: "majority"`를 사용하는 것이 권장됩니다(13장에서 자세히 다룹니다).

## 4.3 문서 조회 기본: `find`, `findOne`, 프로젝션

조회 API의 핵심은 필터(Filter) 문서와 프로젝션(Projection) 문서입니다.

```javascript
db.collection.find(filter, projection)
db.collection.findOne(filter, projection)
```

- `find()`는 결과를 담는 **커서(Cursor)**를 반환합니다. `mongosh`는 기본적으로 최대 20건까지만 화면에 출력하고, `it` 명령으로 다음 배치를 읽습니다.
- `findOne()`은 조건에 맞는 첫 번째 문서(또는 `null`)를 즉시 반환합니다.

### 기본 조회와 점 표기법(Dot Notation)

중첩 문서(Embedded Document) 내부 필드는 반드시 따옴표로 감싼 점 표기법으로 접근합니다.

```javascript
// electronics 카테고리이면서 무게가 800g 미만인 상품
db.products.find({
  category: "electronics",
  "specs.weightGram": { $lt: 800 }
})
```

### 프로젝션(Projection)으로 필요한 필드만 반환

네트워크 대역폭과 메모리 사용량을 줄이기 위해 필요한 필드만 선택합니다. `1`은 포함(Inclusion), `0`은 제외(Exclusion)입니다.

```javascript
// 이름, 가격, 평균 평점만 조회 (_id는 기본 포함이므로 명시적으로 제외 가능)
db.products.find(
  { active: true },
  { _id: 0, name: 1, price: 1, "rating.avg": 1 }
)
```

출력 예시:

```text
[
  { name: '무선 기계식 키보드', price: 129000, rating: { avg: 4.7 } },
  { name: '초경량 무선 마우스', price: 69000, rating: { avg: 4.5 } },
  { name: '에르고노믹 데스크 매트', price: 29000, rating: { avg: 4.3 } },
  { name: '노트북 알루미늄 거치대', price: 42000, rating: { avg: 4.6 } },
  { name: 'USB-C 허브', price: 54000 },
  { name: '웹캠 FHD', price: 89000 }
]
```

> **주의 (프로젝션 혼합 금지)**
> 동일한 프로젝션 객체 안에서 포함(`1`)과 제외(`0`)를 섞어 쓸 수 없습니다. 유일한 예외는 `_id: 0`입니다. `{ name: 1, stock: 0 }`처럼 작성하면 `Cannot do exclusion on field stock in inclusion projection` 오류가 발생합니다.

## 4.4 핵심 쿼리 연산자

### 비교 연산자(Comparison Operators)

| 연산자 | 의미 | SQL 대응 | 예시 |
| --- | --- | --- | --- |
| `$eq` | 같음 | `=` | `{ price: { $eq: 69000 } }` |
| `$ne` | 같지 않음 | `!=` / `<>` | `{ category: { $ne: "accessories" } }` |
| `$gt` / `$gte` | 초과 / 이상 | `>` / `>=` | `{ price: { $gte: 50000 } }` |
| `$lt` / `$lte` | 미만 / 이하 | `<` / `<=` | `{ stock: { $lte: 50 } }` |
| `$in` | 목록 중 하나와 일치 | `IN (...)` | `{ brand: { $in: ["KeyCraft", "GlideLab"] } }` |
| `$nin` | 목록의 어떤 값과도 불일치 | `NOT IN (...)` | `{ category: { $nin: ["accessories"] } }` |

```javascript
// 40,000원 이상 150,000원 미만이며 재고가 있는 상품
db.products.find({
  price: { $gte: 40000, $lt: 150000 },
  stock: { $gt: 0 }
})
```

### 논리 연산자(Logical Operators)

필드에 여러 조건을 나열하면 암묵적 `$and`로 동작합니다. 명시적 `$and`, `$or`, `$nor`, `$not`은 서로 다른 필드를 묶거나 같은 필드에 복합 조건을 적용할 때 사용합니다.

```javascript
// (카테고리가 accessories 이고 가격 <= 35,000) OR (평균 평점 >= 4.7 이고 판매 중)
db.products.find({
  $or: [
    { category: "accessories", price: { $lte: 35000 } },
    { "rating.avg": { $gte: 4.7 }, active: true }
  ]
})

// active가 true가 아니고, 재고도 없는 문서가 아닌 것 ($not은 필드 단위 부정)
db.products.find({
  price: { $not: { $gt: 100000 } }
})
```

### 요소 연산자(Element Operators)

스키마가 유연한 MongoDB에서는 필드 존재 여부와 BSON 타입 확인이 매우 중요합니다.

- `$exists`: 필드가 문서에 존재하는지 확인합니다(`null` 값을 가진 필드도 `true`입니다).
- `$type`: 필드의 BSON 타입(`"string"`, `"int"`, `"double"`, `"array"`, `"date"` 등)으로 필터링합니다.

```javascript
// rating 필드가 없는 상품 찾기
db.products.find({ rating: { $exists: false } })

// price가 숫자 타입인 상품 찾기 (MongoDB 타입 별칭 "number" 활용 가능)
db.products.find({ price: { $type: "number" } })
```

> **팁 (`null` vs `$exists: false`)**
> `{ field: null }` 조건은 `field`의 값이 `null`인 문서뿐 아니라 **`field` 자체가 아예 없는 문서**까지 함께 반환합니다. 정확히 `null` 값만 찾고 싶다면 `{ field: { $type: "null" } }`을 사용하세요.

### 배열 쿼리 연산자(Array Operators)

배열 필드에 대한 기본 조회는 배열 안에 해당 원소가 하나라도 포함되면 일치합니다.

```javascript
// tags 배열에 "wireless"가 포함된 상품
db.products.find({ tags: "wireless" })

// tags 배열에 "wireless"와 "usb-c"가 모두 포함된 상품 ($all)
db.products.find({ tags: { $all: ["wireless", "usb-c"] } })

// tags 배열의 길이가 정확히 3인 상품 ($size)
db.products.find({ tags: { $size: 3 } })
```

객체 배열(Array of Embedded Documents)을 조회할 때는 **`$elemMatch`**를 반드시 이해해야 합니다. 점 표기법으로 두 조건을 각각 나열하면 서로 다른 원소가 각 조건을 만족해도 문서가 반환됩니다.

```javascript
db.orders.insertOne({
  orderNo: "ORD-2025-1002",
  customerId: "U200",
  status: "PAID",
  items: [
    { productId: "P001", qty: 1, unitPrice: 129000 },
    { productId: "P004", qty: 5, unitPrice: 29000 }
  ],
  totalAmount: 274000,
  orderedAt: ISODate("2025-03-21T02:10:00Z")
})

// ❌ 의도와 다른 결과: P001이 있고(qty 1), 다른 원소(P004)의 qty가 2 이상이므로 일치함
db.orders.find({ "items.productId": "P001", "items.qty": { $gte: 2 } })

// ✅ 정확한 결과: 동일한 단일 원소가 productId="P001" AND qty>=2 를 동시에 만족해야 함
db.orders.find({
  items: {
    $elemMatch: { productId: "P001", qty: { $gte: 2 } }
  }
})
```

### 평가 연산자(Evaluation Operators)

- `$regex`: 정규표현식 패턴 검색. 인덱스를 타게 하려면 접두어 앵커(`^`)를 사용하고 대소문자 구분 옵션(`i`)을 남용하지 않는 것이 좋습니다.
- `$expr`: 문서 내부의 두 필드를 서로 비교하거나 Aggregation 표현식을 `find()` 필터에서 사용할 수 있게 해줍니다.

```javascript
// 이름이 "무선"으로 시작하는 상품 (접두어 앵커 사용)
db.products.find({ name: { $regex: "^무선" } })

// 할인 전 가격이나 재고 임계치 비교 등 필드 간 비교 ($expr)
db.products.find({
  $expr: { $gt: ["$stock", "$rating.count"] }
})
```

## 4.5 커서(Cursor) 제어와 페이지네이션

`find()`가 반환하는 커서에 메서드를 체이닝하여 정렬, 건수 제한, 건너뛰기, 개수 집계를 수행할 수 있습니다.

```javascript
// 판매 중인 상품을 가격 내림차순으로 정렬하고, 상위 3건만 출력
db.products
  .find({ active: true }, { _id: 0, name: 1, price: 1 })
  .sort({ price: -1, _id: 1 })
  .limit(3)
```

> **모범 사례 (결정적 정렬)**
> `price`처럼 중복 값이 생길 수 있는 필드로만 정렬하면 페이지 간 문서가 누락되거나 중복 노출될 수 있습니다. `sort({ price: -1, _id: 1 })`처럼 고유 필드(`_id`)를 보조 정렬 키로 추가하세요.

### 오프셋 페이지네이션의 한계와 Range 기반 페이지네이션

`skip(10000).limit(20)` 방식은 내부적으로 앞선 10,000건을 모두 스캔한 뒤 버리므로 페이지 번호가 깊어질수록 급격히 느려집니다. 실무 API에서는 마지막으로 조회한 정렬 키 값을 기준점으로 넘기는 **키셋(Keyset) / Range 기반 페이지네이션**을 권장합니다.

```javascript
// 1페이지 (페이지 크기 2)
db.products
  .find({ active: true }, { name: 1, price: 1 })
  .sort({ price: -1, _id: 1 })
  .limit(2)

// 2페이지: 이전 페이지 마지막 문서가 { price: 89000, _id: "P007" } 라면
db.products
  .find({
    active: true,
    $or: [
      { price: { $lt: 89000 } },
      { price: 89000, _id: { $gt: "P007" } }
    ]
  }, { name: 1, price: 1 })
  .sort({ price: -1, _id: 1 })
  .limit(2)
```

### 문서 개수 조회

MongoDB에서 `count()`는 레거시로 폐기(Deprecated)되었습니다. 상황에 따라 다음 두 메서드를 사용합니다.

- `db.products.countDocuments({ active: true })`: 필터 조건을 정확히 만족하는 문서 수를 반환합니다.
- `db.products.estimatedDocumentCount()`: 필터 없이 컬렉션 메타데이터에서 전체 문서 수를 O(1)에 가깝게 빠르게 추정합니다.

## 4.6 문서 삭제: `deleteOne`, `deleteMany`, `findOneAndDelete`

삭제 연산은 반드시 필터 조건을 먼저 `find()`로 검증한 뒤 실행하는 습관이 중요합니다.

```javascript
// 단건 삭제
db.products.deleteOne({ _id: "P007" })

// 조건에 맞는 모든 문서 삭제 (필터 {}를 주면 전체 문서가 삭제되므로 주의)
db.products.deleteMany({ active: false, stock: 0 })

// 삭제함과 동시에 삭제된 문서를 반환 (작업 큐 소비, 멱등성 처리 등에 유용)
db.orders.findOneAndDelete(
  { status: "CANCELLED" },
  { sort: { orderedAt: 1 } }
)
```

컬렉션 전체를 비우고 인덱스까지 초기화해야 한다면 `deleteMany({})`보다 `db.collection.drop()`이 훨씬 빠릅니다. `deleteMany({})`는 문서마다 개별 삭제 로그(Oplog)와 인덱스 정리를 수행하기 때문입니다.

## 4.7 흔한 실수와 주의사항

1. **타입 불일치 조회**: MongoDB는 BSON 타입을 엄격하게 구분합니다. `price`가 숫자인데 `{ price: "69000" }`으로 조회하면 결과가 0건입니다.
2. **객체 배열에 `$elemMatch` 누락**: 서로 다른 배열 원소가 조건을 나누어 만족하는 버그는 테스트 데이터가 적을 때 발견하기 어렵습니다.
3. **빈 필터로 `deleteMany({})` 실행**: 프로덕션 셸에서는 삭제 전 항상 `find(filter).count()` 대신 `countDocuments(filter)`로 대상 건수를 확인하세요.
4. **대용량 `skip()` 남용**: 게시판이나 관리자 화면에서 깊은 페이지가 성능 저하의 주범이 됩니다.

## 요약

- `insertOne()`과 `insertMany()`로 문서를 삽입하며, 부분 실패를 허용하는 배치 삽입에는 `{ ordered: false }`를 사용합니다.
- `find(filter, projection)`은 커서를 반환하며, 중첩 필드는 점 표기법으로 접근하고 프로젝션에서 포함(`1`)과 제외(`0`)는 `_id: 0`을 제외하고 혼합할 수 없습니다.
- 객체 배열에서 단일 원소가 여러 조건을 동시에 만족해야 할 때는 반드시 `$elemMatch`를 사용합니다.
- 정렬 시 고유 필드(`_id`)를 보조 키로 포함하고, 깊은 페이지네이션에서는 `skip()` 대신 Range 기반 키셋 페이지네이션을 사용합니다.
- 삭제 시 `countDocuments()`로 대상을 확인하고, 전체 삭제는 `deleteMany({})`보다 `drop()`을 고려합니다.

## 연습문제

1. `products` 컬렉션에서 카테고리가 `"electronics"`이고 `active`가 `true`이며, 가격이 `50000` 이상 `150000` 이하인 상품의 `name`, `price`, `brand`만(`_id` 제외) 가격 오름차순으로 조회하는 쿼리를 작성하세요.
2. `products` 컬렉션에서 `tags` 배열에 `"wireless"`는 포함되지만 `"bluetooth"`는 포함되지 않은 상품을 찾는 쿼리를 작성하세요.
3. `orders` 컬렉션에서 `items` 배열의 동일한 원소 안에 `productId`가 `"P004"`이면서 `qty`가 `2` 이상인 주문을 조회하세요. `$elemMatch`를 사용하지 않았을 때와 결과가 어떻게 다른지 비교해 보세요.
4. `products` 컬렉션에서 `rating` 필드가 존재하지 않는 문서를 모두 찾아 개수를 출력하고(`countDocuments`), 그중 `_id`가 `"P006"`인 문서를 `findOneAndDelete()`로 삭제해 보세요.

---

[◀ 이전: 3장. 문서 모델과 BSON 데이터 타입](ch03-문서모델과BSON데이터타입.md) | [📖 목차](00-목차.md) | [다음: 5장. 업데이트 연산자와 배열 처리 ▶](ch05-업데이트연산자와배열처리.md)
