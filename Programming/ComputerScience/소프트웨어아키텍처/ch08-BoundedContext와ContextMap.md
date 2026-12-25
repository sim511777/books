# 8장. Bounded Context와 Context Map

[◀ 이전: 7장. 도메인 주도 설계 — DDD 전략적 설계](ch07-도메인주도설계_DDD전략적설계.md) | [📖 목차](00-목차.md) | [다음: 9장. DDD 전술적 설계 — 엔티티, 값 객체, 애그리거트 ▶](ch09-DDD전술적설계_엔티티_값객체_애그리거트.md)

---

대규모 소프트웨어 시스템이 무너지는 가장 흔한 원인은 코드의 알고리즘이 틀려서가 아니라, **같은 단어와 같은 모델을 서로 다른 의미로 공유**하기 때문이다. 주문 팀의 `Product`는 가격·재고 예약·할인 대상이고, 배송 팀의 `Product`는 무게·부피·포장 규격이며, 카탈로그 팀의 `Product`는 제목·설명·이미지·카테고리다. 이 세 개념을 억지로 하나의 거대한 `Product` 클래스와 테이블에 우겨 넣으면, 한 팀의 요구사항 변경이 다른 팀의 테스트를 깨뜨리고 배포 주기가 엉키는 **거대한 진흙 덩어리(Big Ball of Mud)**가 탄생한다.

7장에서 살펴본 서브도메인(Subdomain)이 **문제 공간(Problem Space)**을 분류하는 개념이라면, **Bounded Context(바운디드 컨텍스트)**는 이를 해결하기 위해 **해결 공간(Solution Space)**에 긋는 명확한 언어적·모델적·조직적 경계다. 그리고 **Context Map(컨텍스트 맵)**은 시스템 전체에 존재하는 여러 Bounded Context들이 서로 어떤 관계를 맺고 어떻게 협력하며, 변경의 충격을 어떻게 격리할지 시각화하는 전략적 지도다.

---

## 1. Bounded Context란 무엇인가?

**Bounded Context**는 특정 **유비쿼터스 언어(Ubiquitous Language)**와 **도메인 모델**이 일관되고 모호함 없이 적용되는 명시적인 경계다. 경계 안에서는 모든 용어가 정확히 하나의 의미만 가지며, 경계 밖에서는 같은 단어가 전혀 다른 의미나 구조를 가질 수 있다.

### 1.1 문제 공간 vs 해결 공간

| 구분 | 문제 공간 (Problem Space) | 해결 공간 (Solution Space) |
| :--- | :--- | :--- |
| 핵심 개념 | 핵심/지원/일반 서브도메인 | Bounded Context |
| 초점 | 비즈니스가 해결해야 할 문제와 투자 우선순위 | 모델을 일관되게 구현·배포·소유할 경계 |
| 이상적 관계 | 이상적으로는 1:1 매핑을 지향 | 레거시·팀 구조·성능 요구로 1:N 또는 N:1도 발생 |
| 산출물 | 도메인 비전 선언문, 서브도메인 지도 | Context Map, API/이벤트 계약, 팀 토폴로지 |

```mermaid
flowchart LR
    subgraph Problem["문제 공간 (Subdomains)"]
        SD1["주문 관리 (Core)"]
        SD2["카탈로그 (Supporting)"]
        SD3["결제 연동 (Generic)"]
    end

    subgraph Solution["해결 공간 (Bounded Contexts)"]
        BC1["주문 컨텍스트<br/>(Order Context)"]
        BC2["카탈로그 컨텍스트<br/>(Catalog Context)"]
        BC3["배송 컨텍스트<br/>(Shipping Context)"]
        BC4["결제 컨텍스트<br/>(Payment Context)"]
    end

    SD1 --> BC1
    SD1 --> BC3
    SD2 --> BC2
    SD3 --> BC4
```

### 1.2 경계를 식별하는 실무 신호

Bounded Context의 경계는 데이터베이스 정규화나 화면 메뉴 구조가 아니라 **언어의 변화, 변경 주기의 차이, 팀 소유권**에서 찾아야 한다.

1. **동음이의어의 출현**: "고객(Customer)"이 마케팅 팀에서는 리드/세그먼트 대상이고, 주문 팀에서는 구매자이며, 정산 팀에서는 세금계산서 수신 주체라면 별도 컨텍스트 후보이다.
2. **비즈니스 규칙의 독립적 변경**: 할인 정책은 매주 바뀌지만, 물류 송장 규격은 분기마다 바뀐다. 변경 빈도(Rate of Change)가 다른 모델은 분리해야 변경 파급이 줄어든다.
3. **일관성 경계와 트랜잭션 요구**: 강한 일관성(Strong Consistency)이 필요한 규칙은 같은 컨텍스트(그리고 가능하면 같은 애그리거트)에 두고, 결과적 일관성(Eventual Consistency)을 허용할 수 있는 흐름은 컨텍스트 경계로 나눈다.
4. **조직 경계(콘웨이의 법칙)**: 소프트웨어 아키텍처는 조직의 의사소통 구조를 닮는다. 한 Bounded Context는 이상적으로 **한 팀(Single Owning Team)**이 책임지도록 설계한다.

> [!IMPORTANT]
> Bounded Context가 반드시 **별도의 마이크로서비스**여야 하는 것은 아니다. 하나의 배포 단위(모듈러 모놀리스) 안에 여러 Bounded Context를 논리적 모듈·패키지로 명확히 나누어 유지할 수 있으며, 물리적 분리는 팀 규모와 트래픽 요구가 실제로 생겼을 때 진행해도 늦지 않다(12장 참고).

### 1.3 경계 안에서의 모델 분리 예시

같은 이커머스 상품(ID: `P-1001`)도 세 컨텍스트에서 전혀 다른 모델로 표현된다.

```typescript
// 1. 카탈로그 컨텍스트 (Catalog Context) — 전시·검색 중심
export interface CatalogProduct {
  readonly productId: string;
  readonly name: string;
  readonly description: string;
  readonly categoryPath: string[];
  readonly imageUrls: string[];
  readonly isDisplayed: boolean;
}

// 2. 주문 컨텍스트 (Order Context) — 구매 스냅샷·가격 중심
export interface OrderableItem {
  readonly sku: string;
  readonly titleSnapshot: string;
  readonly unitPrice: number; // 주문 시점 기준 단가
  readonly taxRate: number;
  readonly maxOrderQuantity: number;
}

// 3. 배송 컨텍스트 (Shipping Context) — 물리 규격·포장 중심
export interface ShippableParcelItem {
  readonly sku: string;
  readonly weightGrams: number;
  readonly widthMm: number;
  readonly heightMm: number;
  readonly depthMm: number;
  readonly requiresColdChain: boolean;
}
```

각 컨텍스트가 자신에게 필요한 속성만 보유하면 카탈로그에 "동영상 썸네일 URL" 필드가 추가되어도 주문이나 배송 코드는 한 줄도 수정하거나 재배포할 필요가 없다.

---

## 2. Context Map: 컨텍스트 간 관계 패턴

시스템에 존재하는 여러 Bounded Context가 서로 어떻게 상호작용하는지 기술하는 전략적 지도를 **Context Map**이라고 한다. DDD에서는 컨텍스트 간의 기술적·정치적(조직적) 역학 관계를 표현하는 9가지 대표 패턴을 정의한다.

### 2.1 상류(Upstream)와 하류(Downstream)

- **상류(Upstream, U)**: 데이터나 서비스, 이벤트를 **제공**하며 인터페이스 변경의 주도권을 쥔 팀/컨텍스트.
- **하류(Downstream, D)**: 상류의 모델이나 API를 **소비**하며 상류의 변경에 영향을 받는 팀/컨텍스트.

### 2.2 9가지 Context Map 패턴 한눈에 보기

| 패턴 | 약어 | 성격 | 언제 사용하는가? | 주의점 |
| :--- | :--- | :--- | :--- | :--- |
| **파트너십 (Partnership)** | P | 상호 협력 | 두 팀의 성공이 밀접하게 연결되어 있고, 공동 일정으로 인터페이스를 맞출 수 있을 때 | 팀 간 조율 비용이 높음 |
| **공유 커널 (Shared Kernel)** | SK | 모델 일부 공유 | 중복 구현 비용이 너무 큰 핵심 값 객체(예: `Money`, `Currency`)를 아주 작게 공유할 때 | 변경 시 양쪽 팀 모두 합의·테스트 필요. 커질수록 결합도 폭증 |
| **고객-공급자 (Customer-Supplier)** | U/D (CS) | 요구사항 협상 | 하류 팀(고객)의 요구를 상류 팀(공급자)이 백로그에 반영하고 일정을 조율할 때 | 자동화된 계약 테스트(Contract Test)가 필수 |
| **순응주의자 (Conformist)** | CF | 상류 모델 수용 | 상류 팀이 변경 의지가 없거나(외부 SaaS, 레거시 핵심 시스템), 상류 모델이 충분히 깔끔해 그대로 써도 될 때 | 상류 변경이 하류 도메인 내부까지 직접 침투 |
| **부패 방지 계층 (Anticorruption Layer)** | ACL | 변환·격리 | 상류(레거시·외부 PG·ERP 등)의 지저분하거나 이질적인 모델이 우리 핵심 도메인을 오염시키면 안 될 때 | 변환 계층 구현·유지보수 비용 발생 |
| **오픈 호스트 서비스 (Open Host Service)** | OHS | 표준 공개 API | 다수의 하류 컨텍스트가 동일한 상류 기능을 소비해야 할 때(REST, gRPC, GraphQL 등) | 하위 호환성과 API 버저닝 전략 필요 |
| **발행된 언어 (Published Language)** | PL | 표준 스키마 | OHS나 이벤트 브로커와 함께 공유할 명시적 계약(OpenAPI, Protobuf, JSON Schema, Avro)을 정의할 때 | 스키마 진화(하위 호환) 규칙 준수 |
| **별도의 길 (Separate Ways)** | SW | 통합 포기 | 통합 비용이 얻는 비즈니스 가치보다 훨씬 클 때(각자 독립적으로 기능 구현) | 데이터 중복을 의도적으로 감수해야 함 |
| **거대한 진흙 덩어리 (Big Ball of Mud)** | BBoM | 경고 표시 | 경계가 무너진 레거시 시스템을 지도상에 솔직하게 표시하고, 그 주위에 ACL을 두기 위해 사용 | 신규 코드가 내부로 흘러들지 않게 격리 |

### 2.3 이커머스 플랫폼 Context Map 다이어그램

```mermaid
flowchart TB
    LegacyERP["레거시 ERP / 재고<br/>(Big Ball of Mud)"]
    PG["외부 결제 대행사 (PG)<br/>(External System)"]

    subgraph CorePlatform["이커머스 플랫폼"]
        Catalog["카탈로그 컨텍스트<br/>(OHS / PL)"]
        Order["주문 컨텍스트<br/>(Core Domain)"]
        Shipping["배송 컨텍스트<br/>(Supporting)"]
        Payment["결제 컨텍스트<br/>(Generic)"]
        Notify["알림 컨텍스트<br/>(Generic)"]
        Shared["Shared Kernel<br/>(Money, Currency)"]
    end

    Catalog -->|"U / D (OHS, PL)<br/>CF"| Order
    Order -->|"U / D (Published Events)"| Shipping
    Order -->|"U / D (Published Events)"| Notify
    Order <-->|"P (Partnership)"| Payment
    Payment -->|"ACL (Adapter)"| PG
    Shipping -->|"ACL (Translator)"| LegacyERP

    Shared -.->|"SK"| Order
    Shared -.->|"SK"| Payment
```

> [!TIP]
> Context Map은 **현재 상태(As-Is)**와 **목표 상태(To-Be)** 두 장으로 그려야 가장 유용하다. 현재의 고통스러운 결합(예: BBoM에 직접 의존하는 코드)을 숨기지 않고 명시해야 팀이 어디에 ACL을 세우고 어떤 통합을 끊어야 할지 합의할 수 있다.

---

## 3. 실전 구현: 부패 방지 계층(ACL) 설계

핵심 도메인(예: 주문, 결제)이 외부 결제 대행사(PG)나 오래된 ERP API의 응답 형식을 그대로 도메인 모델 내부에서 참조하면, 외부 시스템의 필드명 변경이나 기묘한 상태 코드(`"0000"`, `"E912"`)가 우리 도메인 로직 전체를 오염시킨다. **ACL(Anticorruption Layer)**은 일반적으로 **어댑터(Adapter) + 변환기(Translator) + 파사드(Facade)** 조합으로 구현한다.

### 3.1 외부 PG의 지저분한 응답을 우리 도메인 모델로 격리하기

다음 예제는 결제 컨텍스트의 도메인 인터페이스(포트)와 외부 PG(`LegacyPgClient`) 사이에 ACL을 배치해, 외부 API 스펙과 도메인 언어를 완전히 분리한다.

```typescript
// ─────────────────────────────────────────────────────────────
// 1. 결제 컨텍스트의 순수 도메인 모델 및 포트 (내부 언어)
// ─────────────────────────────────────────────────────────────
export type PaymentStatus = 'APPROVED' | 'DECLINED' | 'RETRYABLE_ERROR';

export interface Money {
  readonly amount: number;
  readonly currency: 'KRW' | 'USD';
}

export interface PaymentAuthorizationResult {
  readonly status: PaymentStatus;
  readonly transactionId: string | null;
  readonly reasonCode: string | null;
  readonly approvedAt: Date | null;
}

export interface PaymentGatewayPort {
  authorize(orderId: string, amount: Money, idempotencyKey: string): Promise<PaymentAuthorizationResult>;
}

// ─────────────────────────────────────────────────────────────
// 2. 외부 PG사의 이질적인 DTO (절대 도메인 계층으로 새어나가면 안 됨)
// ─────────────────────────────────────────────────────────────
export interface LegacyPgApproveResponse {
  RES_CD: string;           // "0000" 성공, "8001" 한도초과, "9999" 시스템오류
  RES_MSG: string;
  TX_NO?: string;
  APPROVAL_DT?: string;     // "20261225143022" (YYYYMMDDHHmmss)
}

export interface LegacyPgHttpClient {
  postApprove(payload: {
    MERCHANT_ORDER_NO: string;
    AMT: string;
    CURR_CD: string;
    REQ_ID: string;
  }): Promise<LegacyPgApproveResponse>;
}

// ─────────────────────────────────────────────────────────────
// 3. ACL Translator: 외부 프로토콜 → 내부 도메인 모델 변환
// ─────────────────────────────────────────────────────────────
export class LegacyPgTranslator {
  static toDomainResult(raw: LegacyPgApproveResponse): PaymentAuthorizationResult {
    switch (raw.RES_CD) {
      case '0000':
        return {
          status: 'APPROVED',
          transactionId: raw.TX_NO ?? null,
          reasonCode: null,
          approvedAt: raw.APPROVAL_DT ? this.parseCompactTimestamp(raw.APPROVAL_DT) : new Date(),
        };
      case '8001':
      case '8002':
        return {
          status: 'DECLINED',
          transactionId: raw.TX_NO ?? null,
          reasonCode: 'CARD_LIMIT_OR_POLICY_DECLINED',
          approvedAt: null,
        };
      default:
        return {
          status: 'RETRYABLE_ERROR',
          transactionId: null,
          reasonCode: `PG_ERROR_${raw.RES_CD}`,
          approvedAt: null,
        };
    }
  }

  private static parseCompactTimestamp(compact: string): Date {
    // "20261225143022" -> ISO 8601 UTC/KST 변환
    const iso =
      `${compact.slice(0, 4)}-${compact.slice(4, 6)}-${compact.slice(6, 8)}` +
      `T${compact.slice(8, 10)}:${compact.slice(10, 12)}:${compact.slice(12, 14)}+09:00`;
    return new Date(iso);
  }
}

// ─────────────────────────────────────────────────────────────
// 4. ACL Adapter: 도메인 포트를 구현하고 외부 클라이언트를 감싼다
// ─────────────────────────────────────────────────────────────
export class LegacyPgAclAdapter implements PaymentGatewayPort {
  constructor(private readonly client: LegacyPgHttpClient) {}

  async authorize(
    orderId: string,
    amount: Money,
    idempotencyKey: string
  ): Promise<PaymentAuthorizationResult> {
    const rawResponse = await this.client.postApprove({
      MERCHANT_ORDER_NO: orderId,
      AMT: String(amount.amount),
      CURR_CD: amount.currency,
      REQ_ID: idempotencyKey,
    });

    return LegacyPgTranslator.toDomainResult(rawResponse);
  }
}
```

### 3.2 ACL 동작 검증 예시

```typescript
const mockClient: LegacyPgHttpClient = {
  async postApprove() {
    return {
      RES_CD: '0000',
      RES_MSG: '정상승인',
      TX_NO: 'PG20261225-9981',
      APPROVAL_DT: '20261225143022',
    };
  },
};

const gateway: PaymentGatewayPort = new LegacyPgAclAdapter(mockClient);
const result = await gateway.authorize('ORD-100', { amount: 45000, currency: 'KRW' }, 'idem-001');
console.log(result);
```

실행 결과:

```json
{
  "status": "APPROVED",
  "transactionId": "PG20261225-9981",
  "reasonCode": null,
  "approvedAt": "2026-12-25T05:30:22.000Z"
}
```

결제 도메인 서비스는 오직 `PaymentStatus`와 `PaymentAuthorizationResult`만 알고 있다. 추후 PG사를 교체하거나 멀티 PG를 지원하더라도 도메인 로직은 전혀 건드리지 않고 새 ACL 어댑터만 추가하면 된다.

---

## 4. Open Host Service(OHS)와 Published Language(PL) 계약 관리

상류 컨텍스트가 여러 하류 컨텍스트에 데이터를 제공할 때, 하류 팀마다 맞춤형 엔드포인트를 만들어 주면 상류 팀이 병목이 된다. 대신 **표준화된 공개 API(OHS)**와 **명시적 스키마(PL)**를 발행한다.

### 4.1 Published Language 스키마 예시 (이벤트 계약)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://schemas.example.com/order/order-placed.v1.json",
  "title": "OrderPlacedEvent",
  "type": "object",
  "required": ["eventId", "eventType", "schemaVersion", "occurredAt", "payload"],
  "properties": {
    "eventId": { "type": "string", "format": "uuid" },
    "eventType": { "const": "order.placed" },
    "schemaVersion": { "const": 1 },
    "occurredAt": { "type": "string", "format": "date-time" },
    "payload": {
      "type": "object",
      "required": ["orderId", "customerId", "totalAmount", "currency", "items"],
      "properties": {
        "orderId": { "type": "string" },
        "customerId": { "type": "string" },
        "totalAmount": { "type": "integer", "minimum": 0 },
        "currency": { "enum": ["KRW", "USD"] },
        "items": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["sku", "quantity", "unitPrice"],
            "properties": {
              "sku": { "type": "string" },
              "quantity": { "type": "integer", "minimum": 1 },
              "unitPrice": { "type": "integer", "minimum": 0 }
            }
          }
        }
      }
    }
  }
}
```

### 4.2 안전한 스키마 진화(Schema Evolution) 원칙

- **추가만 허용(Additive Only)**: 기존 필드의 이름을 바꾸거나 삭제하지 말고 선택(optional) 필드를 추가한다.
- **의미 변경 금지**: 기존 필드(예: `totalAmount`)의 단위를 원에서 달러 센트로 바꾸는 식의 파괴적 변경은 반드시 새 버전(`v2`)으로 발행한다.
- **소비자 주도 계약 테스트(Consumer-Driven Contract Testing)**: Pact 같은 도구로 하류 팀이 실제로 의존하는 필드를 검증해 상류 배포 시 호환성 파괴를 사전에 차단한다.

---

## 5. 실무 안티패턴과 모범 사례

| 흔한 안티패턴 | 발생하는 문제 | 권장 대안 |
| :--- | :--- | :--- |
| **전사 공통 도메인 모델(Canonical Model)** | "모든 팀이 하나의 `Customer` 테이블을 쓰자"는 발상으로 변경 비용 폭발 | 컨텍스트별 전용 모델을 두고 식별자(`customerId`)로만 느슨하게 연결 |
| **Shared Kernel 비대화** | 비즈니스 엔티티·DB 스키마까지 공유 라이브러리에 넣어 동시 배포 강제 | `Money`, `DateRange` 등 불변 값 객체나 순수 계약 DTO로만 최소화 |
| **ACL 없이 외부 DTO 직접 노출** | 외부 PG·레거시 응답이 컨트롤러/도메인까지 퍼져 교체 불가 | 경계에 ACL 어댑터·변환기를 두어 내부 도메인 언어로 번역 |
| **컨텍스트 경계 간 DB 직접 조인** | 다른 팀의 내부 테이블 스키마 변경 시 즉시 장애 발생 | OHS API, 복제된 읽기 모델(Read Model), 또는 도메인 이벤트로 통합 |
| **조직 구조 무시한 경계 설계** | 한 컨텍스트를 3개 팀이 공동 수정하며 PR 충돌과 책임 회피 발생 | 컨텍스트 소유권을 1개 팀에 명확히 귀속(Team Topologies 연계) |

> [!WARNING]
> **공유 데이터베이스(Shared Database)**는 가장 강력하면서도 위험한 암묵적 결합이다. 두 Bounded Context가 물리적으로 같은 DB 서버를 쓰더라도, 스키마(또는 최소한 테이블 접두사와 DB 계정 권한)를 분리하여 서로의 내부 테이블을 직접 조회·수정하지 못하도록 기술적으로 강제해야 한다.

---

## 6. Bounded Context 설계 체크리스트

새 서비스나 대규모 기능을 설계할 때 아래 항목을 점검한다.

- [ ] 이 컨텍스트의 유비쿼터스 언어 용어집이 작성되어 있으며, 동음이의어가 제거되었는가?
- [ ] 소유 팀이 단 하나로 명확히 지정되어 있는가?
- [ ] 외부 시스템 및 레거시와의 접점에 ACL이 배치되어 내부 모델이 보호되는가?
- [ ] 다른 컨텍스트와의 모든 통신이 명시적 계약(OpenAPI, Protobuf, JSON Schema)으로 문서화되어 있는가?
- [ ] 다른 컨텍스트의 내부 테이블을 직접 참조하거나 조인하지 않는가?

---

## 요약

- **Bounded Context**는 특정 유비쿼터스 언어와 도메인 모델이 일관되게 적용되는 해결 공간의 경계다. 같은 상품·고객 개념이라도 컨텍스트마다 필요한 속성과 규칙만 담아 분리한다.
- **Context Map**은 컨텍스트 간의 상류/하류(U/D) 역학과 협력 패턴(Partnership, Shared Kernel, Customer-Supplier, Conformist, ACL, OHS/PL, Separate Ways, BBoM)을 시각화하는 지도다.
- **ACL(부패 방지 계층)**은 외부 PG·레거시 등 이질적인 모델이 핵심 도메인을 오염시키지 못하도록 어댑터와 변환기로 격리한다.
- **OHS와 Published Language**로 표준 API·이벤트 스키마를 제공하고 하위 호환성 원칙을 지키면 다수의 하류 컨텍스트를 안전하게 지원할 수 있다.

## 연습문제

1. **동음이의어 분리 연습**: 온라인 교육 플랫폼(강의, 수강생, 결제, 정산)에서 `Course(강의)`와 `User(사용자)`가 각 Bounded Context에서 어떤 서로 다른 속성과 책임을 가져야 하는지 표로 정리해 보자.
2. **Context Map 작성**: 본인이 현재 참여 중이거나 자주 사용하는 웹 서비스(예: 배달 앱, 항공 예약 시스템)를 선택해 5~6개의 Bounded Context를 식별하고, 각 관계에 적합한 패턴(U/D, ACL, OHS/PL 등)을 Mermaid 다이어그램으로 그려 보자.
3. **ACL 리팩터링**: 외부 배송 추적 API가 `{ "ST_CODE": "DLV_03", "EMP_NM": "김철수", "UPD_YMD": "20261225" }`를 반환한다고 가정하자. 배송 컨텍스트의 순수 도메인 인터페이스와 이를 변환하는 `TrackingAclAdapter` + `TrackingTranslator`를 TypeScript로 구현하고 단위 테스트 시나리오를 3가지 이상 작성해 보자.
4. **트레이드오프 분석**: 주문 컨텍스트와 쿠폰 컨텍스트 사이에서 **Shared Kernel**, **OHS + Customer-Supplier**, **Conformist** 중 어떤 패턴이 가장 적합한지 변경 빈도, 팀 수, 장애 전파 관점에서 비교 평가해 보자.

---

[◀ 이전: 7장. 도메인 주도 설계 — DDD 전략적 설계](ch07-도메인주도설계_DDD전략적설계.md) | [📖 목차](00-목차.md) | [다음: 9장. DDD 전술적 설계 — 엔티티, 값 객체, 애그리거트 ▶](ch09-DDD전술적설계_엔티티_값객체_애그리거트.md)
