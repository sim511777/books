# 3장. 문서 모델과 BSON 데이터 타입

[◀ 이전: 2장. 아키텍처와 로컬 환경 구축](ch02-아키텍처와로컬환경구축.md) | [📖 목차](00-목차.md) | [다음: 4장. CRUD 기본과 쿼리 연산자 ▶](ch04-CRUD기본과쿼리연산자.md)

---

흔히 "MongoDB는 JSON을 저장하는 데이터베이스"라고 말합니다. 입문 단계에서는 틀리지 않은 비유지만, 실무에서 가격을 부동소수점(`Double`)으로 저장해 1원 오차가 생기거나, 날짜를 문자열로 넣어 범위 검색이 망가지거나, 16MB 문서 제한에 부딪혀 보면 JSON만으로는 부족하다는 사실을 금세 깨닫게 됩니다.

MongoDB는 내부적으로 JSON을 이진 직렬화 포맷인 **BSON(Binary JSON)**으로 변환해 저장합니다. 이 장에서는 데이터베이스-컬렉션-문서 계층과 네이밍 규칙, BSON 데이터 타입의 정확한 활용법, **`ObjectId`의 12바이트 내부 구조**, 그리고 **JSON Schema Validation**으로 유연한 스키마에 안전장치를 다는 방법을 다룹니다.

---

## 3.1 Database, Collection, Document 계층과 제약 사항

MongoDB의 논리적 데이터 구조는 3계층입니다.

```text
MongoDB Server (mongod)
 ├── Database: shopdb
 │    ├── Collection: products
 │    │    ├── Document { _id: ObjectId(...), sku: "KB-001", ... }
 │    │    └── Document { _id: ObjectId(...), sku: "MS-014", ... }
 │    ├── Collection: orders
 │    └── Collection: users
 └── Database: analyticsdb
      └── Collection: page_views
```

### 실무 핵심 제약 사항 (MongoDB 7.0 / 8.0)

| 항목 | 제한 | 실무 시사점 |
|---|---|---|
| **단일 문서 최대 크기** | **16 MB** (BSON 기준) | 무한히 자라는 로그·댓글 배열을 임베딩 금지. 대용량 파일은 S3/Object Storage 또는 GridFS 사용 |
| **문서 중첩 최대 깊이** | **100 레벨** | 일반적으로 3~5단계 이내로 유지하는 것이 인덱싱과 쿼리 가독성에 유리 |
| **필드 이름 규칙** | UTF-8 문자열 (null 문자 금지) | 카멜케이스(`createdAt`) 또는 스네이크케이스(`created_at`)를 프로젝트 전역에서 통일 |
| **컬렉션/DB 이름** | 최대 255바이트(네임스페이스 기준), 대소문자 구분 | Linux/Docker에서는 `Users`와 `users`가 다른 컬렉션. 소문자 + 언더스코어/복수형 권장 |
| **`_id` 필드** | 모든 문서에 필수, 불변(Immutable) | 생략 시 자동 `ObjectId` 생성. 기본 고유 인덱스(`_id_`)가 항상 자동 생성됨 |

> [!TIP]
> `_id` 필드에는 자동 생성되는 `ObjectId` 외에도 문자열(`"ORD-2025-0001"`), UUID, 숫자, 심지어 복합 객체(`{ tenantId: "t1", code: "A01" }`)를 직접 넣을 수 있습니다. 단, `_id`는 한 번 삽입되면 수정할 수 없으며 반드시 컬렉션 내에서 유일해야 합니다.

---

## 3.2 왜 JSON이 아니라 BSON인가?

표준 JSON(RFC 8259)은 사람이 읽기 쉽고 언어 독립적이지만, 데이터베이스 저장 포맷으로는 세 가지 한계가 있습니다.

1. **파싱 비용**: 텍스트 기반이라 `"age"` 필드를 찾으려면 앞선 문자들을 처음부터 끝까지 파싱해야 합니다.
2. **빈약한 데이터 타입**: 숫자가 정수(32/64비트)인지 부동소수점인지 고정소수점인지 구분이 없고, 날짜(Date)나 바이너리(Binary), 정규식 타입이 없습니다.
3. **길이 정보 부재**: 문서나 하위 객체의 바이트 길이를 미리 알 수 없어 건너뛰기(Skip) 탐색이 비효율적입니다.

**BSON(Binary JSON)**은 이 문제를 해결합니다. 각 문서와 필드에 **길이(Length) 프리픽스와 타입 바이트**를 함께 인코딩해 고속 탐색이 가능하며, MongoDB에서 필요한 풍부한 네이티브 타입을 지원합니다.

| JSON 값 예시 | BSON 저장 개념 | 특징 |
|---|---|---|
| `100` | `Int32` / `Int64` / `Double` | `mongosh`는 기본적으로 숫자를 `Double`로 취급 (명시적 래퍼로 구분 가능) |
| `"2025-03-15T..."` | `ISODate` (`Date`) | UTC 밀리초(64비트 정수)로 저장되어 정확한 범위·시간 연산 가능 |
| `"67d5..."` | `ObjectId` | 12바이트 이진 고유 식별자 (문자열 24바이트 대비 절반 크기) |
| `가격 "19.99"` | `Decimal128` | 128비트 십진 부동소수점. 금융·결제 금액 오차 방지 |

---

## 3.3 주요 BSON 데이터 타입 총정리

| BSON 타입 | Type 번호 | `mongosh` 표현 | 실무 권장 용도 및 주의사항 |
|---|---:|---|---|
| **String** | 2 | `"hello"` | UTF-8 텍스트. 코드/식별자, 이름, 설명 등 |
| **Object (Embedded Doc)** | 3 | `{ city: "서울" }` | 배송지, 메타데이터 등 중첩 구조 |
| **Array** | 4 | `["a", "b"]` | 태그, 옵션, 소규모 주문 품목 배열 |
| **Binary Data** | 5 | `BinData(...)`, `UUID(...)` | 이미지 썸네일(소량), 해시값, UUID |
| **ObjectId** | 7 | `ObjectId("...")` | 기본 PK(`_id`). 12바이트 |
| **Boolean** | 8 | `true` / `false` | 활성 여부, 삭제 여부 등 플래그 |
| **Date** | 9 | `new Date()`, `ISODate(...)` | UTC 기준 타임스탬프 (밀리초 정밀도) |
| **Null** | 10 | `null` | 명시적인 "값 없음" |
| **Regular Expression** | 11 | `/^PRD-/i` | 패턴 매칭 쿼리 |
| **32-bit Integer** | 16 | `Int32(42)` | 수량, 나이, 상태 코드 |
| **Timestamp** | 17 | `Timestamp(...)` | **내부 Oplog/복제 전용**. 앱 시각에는 `Date` 사용! |
| **64-bit Integer** | 18 | `Long("9007199254740993")` | 대용량 카운터, 외부 Long ID |
| **Double** | 1 | `3.14` | 과학/통계 수치, 좌표(위도·경도) |
| **Decimal128** | 19 | `Decimal128("12900.50")` | **금액, 단가, 세금, 환율** (부동소수점 오차 제거) |

### `mongosh`에서 타입 확인하기

`$type` 연산자나 JavaScript 표현식으로 실제 BSON 타입을 검증할 수 있습니다.

```javascript
use shopdb

db.type_demo.insertOne({
  title: "노트북 거치대",
  quantity: Int32(15),            // 32비트 정수
  views: Long("1500000"),         // 64비트 정수
  rating: 4.8,                    // Double
  price: Decimal128("39500.00"),  // 정확한 십진 금액
  inStock: true,                  // Boolean
  createdAt: new Date(),          // UTC Date
  externalId: UUID(),             // BinData(subtype 4)
  tags: ["데스크테리어", "알루미늄"]
})

db.type_demo.aggregate([
  {
    $project: {
      _id: 0,
      qtyType: { $type: "$quantity" },
      viewsType: { $type: "$views" },
      ratingType: { $type: "$rating" },
      priceType: { $type: "$price" },
      dateType: { $type: "$createdAt" },
      uuidType: { $type: "$externalId" }
    }
  }
])
```

출력 결과:

```text
[
  {
    qtyType: 'int',
    viewsType: 'long',
    ratingType: 'double',
    priceType: 'decimal',
    dateType: 'date',
    uuidType: 'binData'
  }
]
```

> [!WARNING]
> **금액을 절대 `Double`로 저장하지 마세요.** IEEE 754 이진 부동소수점은 `0.1 + 0.2 = 0.30000000000000004` 같은 오차를 만듭니다. 원화(KRW)처럼 소수점이 없는 통화는 `Long`/`Int32`(또는 일관되게 `Decimal128`), 달러/유로/수수료율처럼 소수점이 있는 금액은 반드시 **`Decimal128`**을 사용하세요.

---

## 3.4 `ObjectId`의 12바이트 내부 구조 해부

MongoDB에서 `_id`를 지정하지 않으면 자동 생성되는 `ObjectId`는 단순한 랜덤 문자열이 아닙니다. **12바이트(24자리 16진수 문자열)**가 세 구역으로 나뉘어 있습니다.

```text
예: 67d5a1b2  c3d4e5f6a7  b8c9d0
    [4 Bytes] [ 5 Bytes ] [3 Bytes]
    ├──┬────┤ ├───┬─────┤ ├──┬────┤
    │         │           └── 24비트 증가 카운터 (랜덤 시드로 초기화)
    │         └── 5바이트 랜덤 값 (프로세스/머신별 고유 시드)
    └── 4바이트 Unix Epoch 초(Seconds) 타임스탬프
```

### `ObjectId`의 실무적 특징

1. **별도 중앙 시퀀스 없이 분산 생성 가능**: 각 드라이버와 서버가 독립적으로 충돌 확률이 극히 낮은 ID를 생성하므로 수평 확장에 매우 유리합니다.
2. **생성 시각 추출 가능**: 별도의 `createdAt` 필드가 없어도 `ObjectId.getTimestamp()`로 초 단위 생성 시각을 즉시 알 수 있습니다.
3. **대략적인 시간순 정렬**: 앞 4바이트가 타임스탬프이므로 `_id`로 정렬하면 거의 생성 시간순으로 정렬됩니다. (단, 1초 내 순서는 서버 시계 차이와 프로세스별 랜덤 값 때문에 완벽히 보장되지 않습니다.)
4. **보안 주의**: 앞 4바이트가 타임스탬프이므로, URL에 노출된 `ObjectId`만 보고도 다른 리소스의 생성 시점이나 서비스 성장량을 유추할 수 있습니다. 공개 API에서는 별도의 `UUID`나 슬러그(slug) 노출을 검토하세요.

```javascript
const id = ObjectId("67d5a1b2c3d4e5f6a7b8c9d0")
id.getTimestamp()
// ISODate('2025-03-15T17:17:38.000Z')

// 특정 시각을 기준으로 _id 범위 쿼리도 가능 (인덱스 _id_ 활용!)
const cutoff = ObjectId.createFromTime(Math.floor(new Date("2025-03-01T00:00:00Z").getTime() / 1000))
db.orders.find({ _id: { $gte: cutoff } })
```

---

## 3.5 JSON Schema Validation으로 데이터 품질 지키기

"유연한 스키마"는 장점인 동시에 양날의 검입니다. 여러 마이크로서비스나 개발자가 하나의 컬렉션에 쓰기 작업을 하다 보면, 어떤 문서는 `price`가 문자열 `"15000"`으로 들어가고 어떤 문서는 `status`가 오타 `"PAYED"`로 들어가는 사고가 발생합니다.

MongoDB는 컬렉션 레벨에서 **표준 JSON Schema Draft-4 기반의 문서 검증(`$jsonSchema`)**을 지원합니다.

### 검증 옵션 이해하기

| 옵션 | 값 | 동작 |
|---|---|---|
| **`validationLevel`** | `"strict"` (기본) | 모든 insert 및 update에 검증 적용 |
| | `"moderate"` | 기존에 이미 유효했던 문서의 update와 새 insert만 적용 (레거시 데이터 점진적 전환 시 유용) |
| **`validationAction`** | `"error"` (기본) | 검증 실패 시 쓰기를 거부하고 오류 반환 |
| | `"warn"` | 쓰기는 허용하되 서버 로그에 경고 기록 (운영 중 신규 스키마 도입 전 드라이런 용도) |

### 실습: `products` 컬렉션에 JSON Schema 적용하기

```javascript
db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["sku", "name", "category", "price", "stock", "status", "createdAt"],
      additionalProperties: true, // 확장 속성(예: color, specs)은 자유롭게 허용!
      properties: {
        sku: {
          bsonType: "string",
          pattern: "^[A-Z]{2,4}-[0-9]{3,6}$",
          description: "SKU는 대문자 2~4자-숫자 3~6자 형식이어야 합니다."
        },
        name: {
          bsonType: "string",
          minLength: 2,
          maxLength: 120
        },
        category: {
          enum: ["electronics", "fashion", "living", "books"]
        },
        price: {
          bsonType: ["decimal", "int", "long"],
          minimum: 0,
          description: "가격은 0 이상의 정수 또는 Decimal128이어야 합니다."
        },
        stock: {
          bsonType: "int",
          minimum: 0
        },
        status: {
          enum: ["DRAFT", "ACTIVE", "OUT_OF_STOCK", "ARCHIVED"]
        },
        tags: {
          bsonType: "array",
          maxItems: 10,
          items: { bsonType: "string" }
        },
        createdAt: {
          bsonType: "date"
        }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
})
```

### 정상 삽입 vs 검증 실패 확인

```javascript
// 1. 정상 삽입 (category별 가변 속성 specs 포함)
db.products.insertOne({
  sku: "KB-001",
  name: "무선 기계식 키보드",
  category: "electronics",
  price: Decimal128("129000"),
  stock: Int32(50),
  status: "ACTIVE",
  tags: ["키보드", "블루투스"],
  specs: { switch: "적축", layout: "87키" },
  createdAt: new Date()
})

// 2. 잘못된 삽입 테스트 (price를 문자열로, status를 오타로 입력)
db.products.insertOne({
  sku: "kb-bad",
  name: "오류 테스트 상품",
  category: "electronics",
  price: "129000",
  stock: Int32(-3),
  status: "PAYED",
  createdAt: new Date()
})
```

두 번째 삽입은 아래와 같이 정확한 실패 사유(MongoDB 5.0+ 상세 검증 오류)를 반환하며 차단됩니다.

```text
MongoServerError[DocumentValidationFailure]: Document failed validation
Additional information: {
  failingDocumentId: ObjectId('...'),
  details: {
    operatorName: '$jsonSchema',
    schemaRulesNotSatisfied: [
      { operatorName: 'properties', propertiesNotSatisfied: [
          { propertyName: 'sku', details: [{ operatorName: 'pattern', ... }] },
          { propertyName: 'price', details: [{ operatorName: 'bsonType', ... }] },
          { propertyName: 'stock', details: [{ operatorName: 'minimum', ... }] },
          { propertyName: 'status', details: [{ operatorName: 'enum', ... }] }
      ]}
    ]
  }
}
```

> [!TIP]
> 핵심 공통 필드(`sku`, `price`, `status`, `createdAt`)만 `$jsonSchema`로 엄격하게 검증하고 `additionalProperties: true`로 열어 두면, **데이터 무결성**과 **NoSQL의 유연성**이라는 두 마리 토끼를 동시에 잡을 수 있습니다.

---

## 3.6 자주 겪는 BSON & 문서 모델 함정

1. **JavaScript `Date`와 타임존 혼동**: MongoDB는 모든 `Date`를 항상 **UTC**로 저장합니다. 한국 시간(KST, `UTC+9`) 문자열 `"2025-03-15 09:00:00"`을 로컬 타임존 없이 파싱하면 9시간 시차 버그가 생깁니다. 항상 ISO 8601 UTC(`2025-03-15T00:00:00Z`)로 저장하고, 화면 표시 시점에만 KST로 변환하세요.
2. **숫자 타입 혼재로 인한 쿼리 누락**: 어떤 문서는 `stock: 10`(`Double`), 어떤 문서는 `stock: Int32(10)`처럼 들어가도 동등 비교는 호환되지만, `$type` 조회나 엄격한 드라이버 역직렬화(예: Java/Go)에서 런타임 예외가 발생할 수 있습니다.
3. **`null`과 필드 부재(missing)의 혼동**: `{ nickname: null }` 쿼리는 `nickname`이 `null`인 문서뿐 아니라 **`nickname` 필드 자체가 없는 문서까지 모두 매칭**합니다. 두 경우를 구분하려면 `{ nickname: { $type: "null" } }` 또는 `$exists` 연산자를 써야 합니다(4장에서 자세히 다룹니다).
4. **기존 컬렉션에 바로 `strict` 검증 추가**: 이미 레거시 문서가 가득한 운영 컬렉션에 `collMod`로 `validationLevel: "strict", validationAction: "error"`를 걸면 정상적인 수정 요청까지 대거 실패할 수 있습니다. 반드시 **`warn` 모드로 먼저 모니터링**하고 데이터를 정리한 뒤 `error`로 전환하세요.

---

## 요약

- MongoDB는 **Database → Collection → Document** 계층을 가지며, 단일 문서는 최대 **16MB**, 중첩 깊이는 최대 **100레벨**로 제한된다.
- **BSON**은 길이 정보와 풍부한 네이티브 타입을 포함하는 이진 직렬화 포맷으로, 고속 탐색과 정확한 타입 표현(`Int32`, `Long`, `Decimal128`, `Date`, `ObjectId`, `BinData/UUID`)을 가능하게 한다.
- **`ObjectId`**는 4바이트 타임스탬프 + 5바이트 랜덤 값 + 3바이트 카운터로 구성된 12바이트 식별자이며, 분산 생성에 유리하고 생성 시각을 내포한다.
- **`$jsonSchema` 검증**을 핵심 필드에 적용하고 `additionalProperties: true`로 열어 두면, 유연한 스키마의 장점을 유지하면서도 데이터 품질을 지킬 수 있다.

---

## 연습문제

1. `ObjectId("67d5a1b2c3d4e5f6a7b8c9d0")`의 앞 4바이트(`67d5a1b2`)를 10진수 Unix 타임스탬프로 변환한 뒤, `mongosh`의 `.getTimestamp()` 결과와 일치하는지 확인해 보세요.
2. 아래 요구사항을 만족하는 `orders` 컬렉션을 `$jsonSchema` 검증과 함께 생성해 보세요.
   - 필수 필드: `orderNo`(문자열), `userId`(ObjectId 또는 문자열), `status`(`PENDING`, `PAID`, `CANCELLED` 중 하나), `totalAmount`(`Decimal128` 또는 정수, 0 이상), `items`(배열, 최소 1개 이상)
   - 그 외 확장 필드는 자유롭게 허용
3. `mongosh`에서 `0.1 + 0.2`를 `Double`로 계산한 결과와 `Decimal128("0.1")`, `Decimal128("0.2")`를 `$add`로 더한 결과를 비교해 보고, 결제 금액 저장에 `Decimal128`이 필요한 이유를 정리해 보세요.
4. 이미 수백만 건의 레거시 문서가 저장된 `users` 컬렉션에 새로운 JSON Schema 검증 규칙을 무중단으로 도입하려 합니다. `validationAction`과 `validationLevel`을 어떤 순서로 전환하는 것이 안전한지 설명해 보세요.

---

[◀ 이전: 2장. 아키텍처와 로컬 환경 구축](ch02-아키텍처와로컬환경구축.md) | [📖 목차](00-목차.md) | [다음: 4장. CRUD 기본과 쿼리 연산자 ▶](ch04-CRUD기본과쿼리연산자.md)
