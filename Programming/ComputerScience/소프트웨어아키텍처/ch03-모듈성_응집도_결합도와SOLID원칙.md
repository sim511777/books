# 3장. 모듈성, 응집도, 결합도와 SOLID 원칙

[이전: 2장. 품질 속성과 아키텍처 결정 기록(ADR)](ch02-품질속성과아키텍처결정기록_ADR.md) | [목차](00-목차.md) | [다음: 4장. 계층형 아키텍처와 한계](ch04-계층형아키텍처와한계.md)

---

## 3.1 왜 모듈성이 모든 아키텍처의 출발점인가

복잡한 시스템을 인간이 이해하고 수정할 수 있는 유일한 방법은 **적절한 크기의 부품(모듈)으로 나누고, 부품 사이의 약속(인터페이스)을 단순하게 유지하는 것**입니다. 클린 아키텍처도, DDD의 Bounded Context도, 마이크로서비스도 결국은 모두 **"좋은 모듈 경계를 어떻게 그을 것인가?"**라는 같은 질문의 변주입니다.

좋은 모듈화의 목표는 단 하나의 문장으로 요약됩니다.

> **응집도는 높게(High Cohesion), 결합도는 낮게(Low Coupling).**

이 문장은 너무 유명해서 지나치기 쉽지만, 실제 코드에서 무엇이 높은 응집도이고 무엇이 위험한 결합도인지 구분하지 못하면 구호에 그칩니다. 이 장에서는 실무 코드와 지표(Connascence, Afferent/Efferent Coupling)를 통해 모듈성을 구체적으로 측정하고 개선하는 방법을 살펴봅니다.

---

## 3.2 응집도(Cohesion): "함께 바뀌는 코드가 함께 모여 있는가?"

**응집도**란 한 모듈(패키지, 클래스, 함수) 내부의 요소들이 얼마나 하나의 목적을 위해 긴밀하게 묶여 있는지를 뜻합니다. 실무에서는 **변경의 이유**로 판별하는 것이 가장 정확합니다.

- **높은 응집도(바람직)**: "환불 정책이 바뀌었다" → `refund` 모듈 안의 2~3개 파일만 수정하면 끝남.
- **낮은 응집도(위험)**: "환불 정책이 바뀌었다" → `CommonUtil.java`, `OrderHelper.ts`, `AdminController.java`, `BatchService.java`를 모두 뒤져서 고쳐야 함.

### 응집도 수준 (낮음 → 높음)

| 수준 | 이름 | 특징 및 실무 예시 |
| --- | --- | --- |
| 1 (최악) | 우연적(Coincidental) | 아무 관련 없는 함수들을 `utils.ts`, `CommonService`에 몰아넣음 |
| 2 | 논리적(Logical) | "파싱"이나 "검증"이라는 이름 아래 서로 다른 도메인 로직을 한곳에 모음 |
| 3 | 시간적(Temporal) | "서버 시작 시 실행"이라는 이유만으로 DB 초기화·캐시 워밍·알림 발송을 묶음 |
| 4 | 절차적(Procedural) | 특정 순서대로 실행된다는 이유로 여러 단계 로직을 한 거대 함수에 작성 |
| 5 | 통신적(Communicational) | 같은 데이터 구조(예: 주문 DTO)를 읽고 쓰는 작업들이 모여 있음 |
| 6 | 순차적(Sequential) | 한 작업의 출력이 다음 작업의 입력으로 자연스럽게 이어짐 |
| 7 (최상) | **기능적(Functional)** | 모듈의 모든 요소가 **단일하고 명확한 비즈니스 책임** 하나에 기여 |

> [!TIP]
> 파일 이름이나 클래스 이름에 **`Manager`, `Helper`, `Util`, `Common`, `Processor`** 같은 단어가 자주 보인다면 낮은 응집도의 신호일 가능성이 높습니다. 도메인 언어로 이름을 다시 지어 보세요(예: `OrderUtil` → `OrderPriceCalculator`).

---

## 3.3 결합도(Coupling): "한 모듈을 바꿀 때 다른 모듈도 고쳐야 하는가?"

**결합도**란 두 모듈이 서로 얼마나 깊이 알고 의존하는지를 나타냅니다. 결합도가 아예 0이면 모듈끼리 통신할 수 없으므로 목표는 "무결합"이 아니라 **약한 결합과 통제된 의존 방향**입니다.

### 실무에서 경계해야 할 결합 유형 (약함 → 강함)

1. **메시지/이벤트 결합**: 이름과 스키마(계약)만 알고 호출 상대의 존재조차 모름 (가장 느슨함).
2. **데이터/인터페이스 결합**: 공개 인터페이스를 통해 필요한 값(DTO/원시값)만 주고받음.
3. **스탬프(구조) 결합**: `user_id` 하나만 필요한데 30개 필드를 가진 `User` 엔티티 전체를 넘김.
4. **제어 결합**: `boolean isExpress`, `mode = "FAST"` 같은 플래그를 넘겨 상대 모듈 내부 분기 흐름을 조종함.
5. **공통(전역) 결합**: 여러 모듈이 전역 상태, 정적 싱글턴, 또는 **동일한 DB 테이블을 공유**하며 직접 수정함.
6. **내용 결합(최악)**: 다른 모듈의 `private` 내부 구현이나 내부 배열 인덱스를 직접 참조함.

### 패키지의 안정성과 불안정성 측정: Ca, Ce, Instability(I)

로버트 C. 마틴이 제시한 간단한 지표로 패키지(모듈)의 결합 방향을 숫자로 확인할 수 있습니다.

- **구심 결합($C_a$, Afferent Coupling)**: 이 모듈에 **의존하는 외부 모듈 수** (들어오는 화살표). 많을수록 바꾸기 어려운 **안정된** 모듈입니다.
- **원심 결합($C_e$, Efferent Coupling)**: 이 모듈이 **의존하는 외부 모듈 수** (나가는 화살표). 많을수록 외부 변화에 흔들리는 **불안정한** 모듈입니다.
- **불안정성 지표**:
  $$I = \frac{C_e}{C_a + C_e}$$
  - $I = 0$: 아무것도 의존하지 않고 다른 모듈만 참조하는 **최대 안정 모듈** (예: 도메인 핵심 모델, 표준 인터페이스)
  - $I = 1$: 누구도 참조하지 않고 바깥만 많이 참조하는 **최대 불안정 모듈** (예: 컨트롤러, 배치 엔트리포인트)

**안정된 의존성 원칙(SDP)**: 의존성 화살표는 항상 **$I$가 높은 쪽(불안정)에서 $I$가 낮은 쪽(안정)**으로 흘러야 합니다. 핵심 도메인 모듈($I \approx 0$)이 자주 바뀌는 UI나 외부 SDK($I \approx 1$)를 참조하면, 바깥이 흔들릴 때마다 핵심 도메인까지 깨집니다.

---

## 3.4 SOLID 원칙을 아키텍처 관점으로 다시 읽기

SOLID는 흔히 "면접용 OOP 원칙 5가지"로 외우지만, 아키텍처에서는 **모듈 경계와 변경의 파급력을 통제하는 실무 도구**입니다.

| 원칙 | 한 줄 정의 | 아키텍처에서의 의미 |
| --- | --- | --- |
| **SRP** (단일 책임) | 모듈을 변경하는 이유는 단 하나(단일 액터)여야 한다 | 회계팀 정책 변경 때문에 주문 처리 코드가 깨지지 않게 분리 |
| **OCP** (개방-폐쇄) | 확장에는 열려 있고 수정에는 닫혀 있어야 한다 | 새 결제 수단(카카오페이, 네이버페이) 추가 시 기존 코어 로직 무수정 |
| **LSP** (리스코프 치환) | 하위 타입은 상위 타입 계약을 깨뜨리지 않고 대체 가능해야 한다 | 어댑터/리포지토리 구현체 교체 시(MySQL → PostgreSQL, Mock) 호출부 무변경 |
| **ISP** (인터페이스 분리) | 클라이언트가 쓰지 않는 메서드에 의존하게 만들지 말라 | 읽기 전용 조회 모듈에 쓰기·삭제까지 들어 있는 거대 `Repository` 강요 금지 |
| **DIP** (의존성 역전) | 고수준 정책은 저수준 세부사항이 아니라 추상화(포트)에 의존한다 | 클린/헥사고날 아키텍처의 핵심 엔진 |

### Java/TypeScript 수준의 실전 리팩터링 예시 (SRP + OCP + DIP)

결제 할인 계산과 PG 호출, 알림 발송이 한 클래스에 섞여 있는 전형적인 레거시 코드를 봅시다.

```java
// 변경 전: SRP/OCP/DIP 위반 — 할인 규칙, 외부 PG, 이메일 발송이 한곳에 결합
public class OrderPaymentServiceBad {
    private final TossPaymentsClient tossClient = new TossPaymentsClient();
    private final SmtpMailer mailer = new SmtpMailer();

    public void pay(Order order, String couponType) {
        long finalAmount = order.getAmount();
        if ("FIXED_5000".equals(couponType)) {
            finalAmount -= 5000;
        } else if ("VIP_10".equals(couponType)) {
            finalAmount = Math.round(finalAmount * 0.9);
        }
        // 새 쿠폰이 생길 때마다 이 클래스를 계속 수정해야 함 (OCP 위반)
        tossClient.charge(order.getId(), finalAmount); // 저수준 SDK에 직접 의존 (DIP 위반)
        mailer.send(order.getCustomerEmail(), "결제 완료: " + finalAmount);
    }
}
```

이 코드를 **역할(SRP), 확장 지점(OCP), 포트 인터페이스(DIP)** 기준으로 분리해 봅시다.

```java
// 변경 후: 정책·포트·응용 서비스 분리
public interface DiscountPolicy {
    Money apply(Order order);
}

public interface PaymentGatewayPort {
    PaymentReceipt charge(OrderId orderId, Money amount);
}

public interface OrderPaidNotifier {
    void notifyPaid(OrderId orderId, CustomerEmail email, Money amount);
}

public class VipPercentDiscount implements DiscountPolicy {
    private final double rate;

    public VipPercentDiscount(double rate) {
        this.rate = rate;
    }

    @Override
    public Money apply(Order order) {
        return order.amount().multiply(1.0 - rate);
    }
}

public class PayOrderUseCase {
    private final PaymentGatewayPort paymentGateway;
    private final OrderPaidNotifier notifier;

    public PayOrderUseCase(PaymentGatewayPort paymentGateway, OrderPaidNotifier notifier) {
        this.paymentGateway = paymentGateway;
        this.notifier = notifier;
    }

    public PaymentReceipt execute(Order order, DiscountPolicy discountPolicy) {
        Money finalAmount = discountPolicy.apply(order);
        PaymentReceipt receipt = paymentGateway.charge(order.id(), finalAmount);
        notifier.notifyPaid(order.id(), order.customerEmail(), finalAmount);
        return receipt;
    }
}
```

변경 후 구조에서 얻는 실무적 이득은 분명합니다.
1. 새 할인 정책(예: 첫 구매 20% 할인)이 추가되어도 `PayOrderUseCase`는 **단 한 줄도 수정하지 않습니다(OCP)**.
2. PG사를 Toss에서 다른 PG로 바꾸거나 단위 테스트에서 Fake/Stub으로 대체해도 코어 로직이 그대로 동작합니다(DIP & LSP).
3. 결제/할인/알림의 변경 이유가 각각 다른 클래스로 격리됩니다(SRP).

---

## 3.5 결합을 더 정교하게 보는 눈: Connascence(동반성)

실무에서는 단순히 "결합도가 높다"보다 **무엇이 함께 바뀌어야 하는가**를 말할 수 있으면 리뷰가 훨씬 날카로워집니다. 이를 **동반성(Connascence)**이라고 합니다.

- **이름의 동반성(Name)**: 메서드/필드 이름을 양쪽이 똑같이 알아야 함 (약함, IDE 리팩터링 쉬움)
- **타입의 동반성(Type)**: 타입 계약을 맞춰야 함 (약함)
- **의미의 동반성(Meaning)**: 매직 넘버(`status = 3`이 '취소됨'을 뜻함)를 양쪽이 암묵적으로 공유함 (위험 → Enum/상수로 대체)
- **위치의 동반성(Position)**: 함수 인자나 CSV 컬럼 순서를 양쪽이 외워야 함 (위험 → DTO/키워드 인자로 대체)
- **알고리즘의 동반성(Algorithm)**: 양쪽 서비스가 똑같은 해시/암호화/요금 계산 공식을 각자 복제해서 가짐 (매우 위험 → 단일 모듈/공유 계약으로 통합)

> [!WARNING]
> **같은 모듈 안에서의 강한 동반성은 괜찮지만, 경계(패키지/서비스)를 넘는 강한 동반성은 반드시 약화시켜야 합니다.**
> 예를 들어 주문 서비스와 정산 서비스가 각자 부가가치세 반올림 규칙을 중복 구현해 두었다면(알고리즘의 동반성), 세법이나 반올림 정책이 바뀔 때 조용히 금액 불일치 장애가 발생합니다.

---

## 3.6 과도한 추상화와 모듈 쪼개기의 함정

좋은 원칙도 극단으로 밀면 독이 됩니다.

- **인터페이스 남발(Speculative Generality)**: 구현체가 평생 하나뿐인 내부 클래스마다 `FooService` + `FooServiceImpl`을 만들면 코드 탐색 비용만 두 배로 늘어납니다. **실제 교체 가능성이 있는 외부 경계(DB, PG, 메시지 큐, 외부 API)나 다형성 정책**부터 인터페이스를 두세요.
- **나노 모듈/과도한 파일 쪼개기**: 15줄짜리 로직을 8개 파일로 쪼개면 오히려 응집도가 떨어지고 인지 부하가 커집니다. **함께 읽고 함께 고치는 코드는 가까이(Package by Feature)** 두는 것이 낫습니다.
- **계층별 패키지(Package by Layer)만 고집**: `controllers/`, `services/`, `repositories/`로만 나누면 도메인 하나를 수정할 때마다 모든 폴더를 넘나들어야 합니다. `order/`, `payment/`, `inventory/`처럼 **기능·도메인 단위로 먼저 나누는 구조**가 응집도에 훨씬 유리합니다.

---

## 3.7 패키지 구조 비교: 계층형(By Layer) vs 기능·도메인형(By Feature)

같은 코드라도 폴더 구조가 다르면 팀의 수정 습관과 결합도가 완전히 달라집니다.

```text
# 계층형 구조 (Package by Layer) — 도메인 하나 수정 시 모든 폴더를 넘나듦
src/
├── controllers/
│   ├── OrderController.ts
│   ├── PaymentController.ts
│   └── InventoryController.ts
├── services/
│   ├── OrderService.ts
│   ├── PaymentService.ts
│   └── InventoryService.ts
└── repositories/
    ├── OrderRepository.ts
    ├── PaymentRepository.ts
    └── InventoryRepository.ts

# 기능·도메인형 구조 (Package by Feature) — 높은 응집도, 향후 모듈/서비스 분리 용이
src/
├── order/
│   ├── api/OrderController.ts
│   ├── application/PlaceOrderUseCase.ts
│   ├── domain/Order.ts
│   └── infra/PostgresOrderRepository.ts
├── payment/
│   └── ...
└── inventory/
    └── ...
```

도메인형 구조의 가장 큰 장점은 **가시성과 분리 용이성**입니다. `order/` 디렉터리 안에서 `inventory/infra/`를 직접 import하는 순간 코드 리뷰에서 한눈에 위반이 보이고, 나중에 재고 모듈을 별도 서비스로 떼어 낼 때도 폴더 경계가 그대로 서비스 경계가 됩니다.

---

## 요약

- 좋은 모듈 설계의 핵심은 **높은 응집도(함께 바뀌는 코드를 가까이)**와 **낮은 결합도(경계를 넘는 의존성을 최소·단순하게)**입니다.
- **불안정성 지표($I = C_e / (C_a + C_e)$)**를 통해 의존성이 불안정한 바깥 모듈에서 안정된 핵심 도메인으로 흐르는지 점검할 수 있습니다.
- **SOLID 원칙**은 클래스 수준의 기교가 아니라 변경 이유 분리(SRP), 확장 지점 확보(OCP), 경계 대체 가능성(LSP/DIP), 최소 인터페이스 계약(ISP)을 지키는 아키텍처 원칙입니다.
- **의미/위치/알고리즘의 동반성**처럼 숨은 결합을 식별해 Enum, DTO, 명확한 인터페이스로 약화시키되, 교체 가능성이 없는 곳에 무의미한 인터페이스를 남발하지 마세요.

---

## 연습문제

1. **응집도 진단**: 현재 프로젝트에서 가장 자주 수정되는 파일 상위 5개(`git log --name-only` 활용)를 뽑아 보고, 각 파일의 변경 이유가 몇 가지인지(SRP 위반 여부) 적어 보세요.
2. **불안정성($I$) 계산**: 프로젝트의 주요 패키지 3개(예: `controller`, `domain`, `infra`)의 $C_a$, $C_e$, $I$를 대략 세어 보고, 의존성 화살표가 안정된 쪽을 향하고 있는지 점검해 보세요.
3. **OCP/DIP 리팩터링**: 코드베이스에 있는 긴 `if / else if` 또는 `switch` 분기(결제 수단, 알림 채널, 할인 규칙 등) 하나를 골라 인터페이스와 구현체 구조로 분리해 보세요.
4. **동반성 개선**: 서로 다른 모듈이나 서비스 사이에서 매직 넘버·문자열 상태 코드(`"S01"`, `3` 등)나 중복된 계산 로직이 공유되는 지점을 찾아 어떻게 약한 동반성으로 바꿀지 설계해 보세요.

---

[이전: 2장. 품질 속성과 아키텍처 결정 기록(ADR)](ch02-품질속성과아키텍처결정기록_ADR.md) | [목차](00-목차.md) | [다음: 4장. 계층형 아키텍처와 한계](ch04-계층형아키텍처와한계.md)
