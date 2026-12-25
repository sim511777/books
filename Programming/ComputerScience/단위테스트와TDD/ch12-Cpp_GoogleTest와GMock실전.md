# 12장. C++ GoogleTest와 GMock 실전

[◀ 이전: 11장. Java JUnit 5와 Mockito 실전](ch11-Java_JUnit5와Mockito실전.md) | [📖 목차](00-목차.md) | [다음: 13장. C# xUnit과 NSubstitute 실전 ▶](ch13-CSharp_xUnit과NSubstitute실전.md)

C++ 환경에서의 단위 테스트는 Java나 Python과는 결이 다른 도전을 동반합니다. 정적 컴파일, 헤더/소스 분리, 수동 메모리 및 수명 주기 관리, 템플릿 기반 제네릭 설계, 그리고 빌드 시스템(CMake) 연동까지 모두 테스트 전략에 직접 영향을 미칩니다. 이 장에서는 현대 C++(C++20) 프로젝트의 사실상 표준 테스트 프레임워크인 **GoogleTest(GTest)**와 모킹 프레임워크 **GoogleMock(GMock)**, 그리고 **CMake + CTest** 조합을 실무 수준으로 다룹니다.

---

## 12.1 CMake + FetchContent + CTest 환경 구성

과거에는 GoogleTest를 시스템 패키지로 설치하거나 서브모듈로 관리하는 경우가 많았지만, 현대 CMake(3.24+)에서는 `FetchContent`로 테스트 의존성을 선언적으로 고정하고 `GoogleTest` 모듈의 `gtest_discover_tests`로 CTest와 자동 연동하는 패턴이 깔끔합니다.

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.24)
project(order_engine VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 프로덕션 코드 라이브러리 (테스트 타깃이 링크할 수 있도록 실행 파일과 분리)
add_library(order_lib STATIC
    src/pricing_calculator.cpp
    src/order_service.cpp
)
target_include_directories(order_lib PUBLIC include)
target_compile_options(order_lib PRIVATE -Wall -Wextra -Wpedantic -Werror)

option(BUILD_TESTING "Build unit tests" ON)
if(BUILD_TESTING)
    include(FetchContent)
    FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG        v1.15.2
    )
    # Windows MSVC 런타임 라이브러리 충돌 방지
    set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(googletest)

    enable_testing()

    add_executable(order_tests
        tests/pricing_calculator_test.cpp
        tests/order_service_test.cpp
    )
    target_link_libraries(order_tests
        PRIVATE
            order_lib
            GTest::gtest_main
            GTest::gmock_main
    )

    include(GoogleTest)
    gtest_discover_tests(order_tests)
endif()
```

!!! tip "프로덕션 코드와 테스트 타깃의 분리"
    `main()`을 포함한 실행 파일에 테스트를 직접 링크하지 말고, 비즈니스 로직을 정적 라이브러리(`order_lib`)로 분리한 뒤 실행 파일과 테스트 바이너리가 모두 해당 라이브러리를 링크하도록 구성하세요. 또한 GoogleTest v1.15+에서는 `GTest::gmock_main` 하나만 링크해도 `gtest`와 `gmock`가 모두 포함되므로, 간결하게 유지할 수 있습니다.

빌드 및 테스트 실행은 다음 명령으로 수행합니다.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j
ctest --test-dir build --output-on-failure
```

실행 결과 예시는 다음과 같습니다.

```text
Test project /workspace/order_engine/build
    Start 1: PricingCalculatorTest.AppliesMemberDiscount
1/6 Test #1: PricingCalculatorTest.AppliesMemberDiscount ...   Passed    0.01 sec
    Start 2: PricingCalculatorTest.RejectsNegativePrice
2/6 Test #2: PricingCalculatorTest.RejectsNegativePrice ....   Passed    0.01 sec
...
100% tests passed, 0 tests failed out of 6

Total Test time (real) = 0.04 sec
```

---

## 12.2 TEST 매크로와 어서션 체계

GoogleTest의 기본 테스트는 `TEST(TestSuiteName, TestName)` 매크로로 정의합니다. 어서션은 크게 치명적 실패를 일으키는 `ASSERT_*`와, 실패를 기록한 뒤 현재 테스트 함수를 계속 진행하는 `EXPECT_*`로 나뉩니다.

| 구분 | 매크로 | 용도 |
|---|---|---|
| 동등/부등 | `EXPECT_EQ(a, b)`, `EXPECT_NE(a, b)` | 정수, 문자열, 커스텀 `operator==` 비교 |
| 대소 비교 | `EXPECT_LT`, `EXPECT_LE`, `EXPECT_GT`, `EXPECT_GE` | 경계값 및 순서 검증 |
| 불리언 | `EXPECT_TRUE(cond)`, `EXPECT_FALSE(cond)` | 조건식 참/거짓 검증 |
| 부동소수점 | `EXPECT_DOUBLE_EQ(a, b)`, `EXPECT_NEAR(a, b, abs_err)` | 오차 허용 비교 (금액·물리 계산) |
| 예외 | `EXPECT_THROW(stmt, ex_type)`, `EXPECT_NO_THROW(stmt)` | 예외 발생 여부 검증 |
| 사망 테스트 | `EXPECT_DEATH(stmt, regex)` | `assert`/크래시/종료 코드 검증 |

### 언제 `ASSERT_*` vs `EXPECT_*`를 쓸까?

- **사전 조건(Precondition) 검증에는 `ASSERT_*`**: 예컨대 포인터가 `nullptr`이 아닌지 확인한 뒤 역참조해야 하거나, `std::optional`이 값을 가지고 있는지 확인한 뒤 `.value()`를 호출해야 하는 경우입니다.
- **결과 검증(Postcondition)에는 `EXPECT_*`**: 하나의 테스트에서 연관된 여러 필드를 확인하면 첫 실패에서 멈추지 않고 실패한 모든 필드를 한 번에 리포트합니다.

```cpp
// include/pricing_calculator.hpp
#pragma once
#include <cstdint>
#include <stdexcept>
#include <string>

enum class Tier { Standard, Silver, Gold };

struct PriceBreakdown {
    std::int64_t subtotal;
    std::int64_t discount;
    std::int64_t total;
};

class PricingCalculator {
public:
    PriceBreakdown calculate(std::int64_t unit_price, int quantity, Tier tier) const;
};
```

```cpp
// src/pricing_calculator.cpp
#include "pricing_calculator.hpp"

PriceBreakdown PricingCalculator::calculate(
    std::int64_t unit_price, int quantity, Tier tier) const {
    if (unit_price < 0 || quantity <= 0) {
        throw std::invalid_argument("unit_price must be >= 0 and quantity > 0");
    }

    const std::int64_t subtotal = unit_price * quantity;
    int rate = 0;
    switch (tier) {
        case Tier::Standard: rate = 0;  break;
        case Tier::Silver:   rate = 5;  break;
        case Tier::Gold:     rate = 10; break;
    }

    const std::int64_t discount = (subtotal * rate) / 100;
    return PriceBreakdown{
        .subtotal = subtotal,
        .discount = discount,
        .total = subtotal - discount,
    };
}
```

```cpp
// tests/pricing_calculator_test.cpp
#include "pricing_calculator.hpp"
#include <gtest/gtest.h>

TEST(PricingCalculatorTest, AppliesGoldTierDiscount) {
    // Arrange
    const PricingCalculator calc;

    // Act
    const auto result = calc.calculate(10'000, 3, Tier::Gold);

    // Assert
    EXPECT_EQ(result.subtotal, 30'000);
    EXPECT_EQ(result.discount, 3'000);
    EXPECT_EQ(result.total, 27'000);
}

TEST(PricingCalculatorTest, RejectsInvalidInput) {
    const PricingCalculator calc;

    EXPECT_THROW(calc.calculate(-1, 1, Tier::Standard), std::invalid_argument);
    EXPECT_THROW(calc.calculate(1'000, 0, Tier::Standard), std::invalid_argument);
}
```

---

## 12.3 테스트 픽스처(`TEST_F`)와 파라미터화 테스트(`TEST_P`)

### 픽스처로 공통 준비 코드 공유

동일한 초기화/정리가 반복되면 `::testing::Test`를 상속한 픽스처 클래스를 만들고 `TEST_F` 매크로를 사용합니다. GoogleTest는 **각 테스트마다 새로운 픽스처 인스턴스를 생성하고 소멸**시키므로 테스트 간 상태 오염이 원천 차단됩니다.

```cpp
class OrderFixture : public ::testing::Test {
protected:
    void SetUp() override {
        base_price_ = 10'000;
        default_qty_ = 2;
    }

    PricingCalculator calc_;
    std::int64_t base_price_{};
    int default_qty_{};
};

TEST_F(OrderFixture, StandardTierHasNoDiscount) {
    const auto result = calc_.calculate(base_price_, default_qty_, Tier::Standard);
    EXPECT_EQ(result.discount, 0);
    EXPECT_EQ(result.total, 20'000);
}
```

!!! warning "`SetUpTestSuite` 공유 상태 주의"
    정적 멤버와 `SetUpTestSuite()` / `TearDownTestSuite()`는 읽기 전용의 비싼 리소스(예: 테스트용 대용량 사전 파일 로드)에만 제한적으로 사용하세요. 가변 상태를 공유하면 테스트 실행 순서(`--gtest_shuffle`)에 따라 간헐적으로 실패하는 Flaky 테스트가 됩니다.

### 값 파라미터화 테스트 (`TEST_P`)

경계값이나 등급별 할인율 테이블을 검증할 때는 `::testing::TestWithParam<T>`와 `INSTANTIATE_TEST_SUITE_P`를 사용합니다.

```cpp
struct TierCase {
    std::string name;
    Tier tier;
    std::int64_t unit_price;
    int quantity;
    std::int64_t expected_discount;
    std::int64_t expected_total;
};

class TierPricingTest : public ::testing::TestWithParam<TierCase> {};

TEST_P(TierPricingTest, CalculatesDiscountByTier) {
    const auto& tc = GetParam();
    const PricingCalculator calc;

    const auto result = calc.calculate(tc.unit_price, tc.quantity, tc.tier);

    EXPECT_EQ(result.discount, tc.expected_discount);
    EXPECT_EQ(result.total, tc.expected_total);
}

INSTANTIATE_TEST_SUITE_P(
    AllTiers,
    TierPricingTest,
    ::testing::Values(
        TierCase{"Standard", Tier::Standard, 10'000, 1, 0,     10'000},
        TierCase{"Silver",   Tier::Silver,   10'000, 1, 500,    9'500},
        TierCase{"Gold",     Tier::Gold,     10'000, 1, 1'000,  9'000},
        TierCase{"Truncate", Tier::Silver,      999, 1, 49,       950}
    ),
    [](const ::testing::TestParamInfo<TierCase>& info) {
        return info.param.name; // 사람이 읽기 쉬운 테스트 이름 부여
    }
);
```

마지막 람다(Name Generator)를 지정하면 실패 시 `AllTiers/CalculatesDiscountByTier/2` 대신 `AllTiers/CalculatesDiscountByTier/Gold`처럼 명확한 이름이 출력됩니다.

---

## 12.4 GMock으로 인터페이스 모킹과 상호작용 검증

외부 결제 게이트웨이나 이메일 발송기처럼 비결정적이거나 느린 협력 객체는 순수 가상 인터페이스 뒤에 숨기고 GMock의 `MOCK_METHOD` 매크로로 대체합니다.

```cpp
// include/payment_gateway.hpp
#pragma once
#include <cstdint>
#include <string>

class PaymentGateway {
public:
    virtual ~PaymentGateway() = default;
    virtual bool charge(const std::string& order_id, std::int64_t amount) = 0;
};
```

```cpp
// include/order_service.hpp
#pragma once
#include "payment_gateway.hpp"
#include "pricing_calculator.hpp"
#include <string>

class OrderService {
public:
    OrderService(PricingCalculator calc, PaymentGateway& gateway)
        : calc_(calc), gateway_(gateway) {}

    bool place_order(const std::string& order_id,
                     std::int64_t unit_price,
                     int quantity,
                     Tier tier);

private:
    PricingCalculator calc_;
    PaymentGateway& gateway_;
};
```

```cpp
// src/order_service.cpp
#include "order_service.hpp"

bool OrderService::place_order(const std::string& order_id,
                               std::int64_t unit_price,
                               int quantity,
                               Tier tier) {
    const auto breakdown = calc_.calculate(unit_price, quantity, tier);
    if (breakdown.total <= 0) {
        return false;
    }
    return gateway_.charge(order_id, breakdown.total);
}
```

### Modern `MOCK_METHOD`와 `EXPECT_CALL`

GMock의 현대적 문법은 반환 타입, 메서드 이름, 인자 목록, 한정자(`const`, `override`, `noexcept`)를 괄호로 구분하는 4인자 `MOCK_METHOD`입니다.

```cpp
// tests/order_service_test.cpp
#include "order_service.hpp"
#include <gmock/gmock.h>
#include <gtest/gtest.h>

using ::testing::_;
using ::testing::AllOf;
using ::testing::Gt;
using ::testing::HasSubstr;
using ::testing::InSequence;
using ::testing::NiceMock;
using ::testing::Return;
using ::testing::StrictMock;

class MockPaymentGateway : public PaymentGateway {
public:
    MOCK_METHOD(bool, charge, (const std::string& order_id, std::int64_t amount), (override));
};

TEST(OrderServiceTest, ChargesDiscountedTotalToGateway) {
    MockPaymentGateway mock_gateway;
    OrderService service{PricingCalculator{}, mock_gateway};

    EXPECT_CALL(mock_gateway, charge("ORD-100", 27'000))
        .Times(1)
        .WillOnce(Return(true));

    EXPECT_TRUE(service.place_order("ORD-100", 10'000, 3, Tier::Gold));
}

TEST(OrderServiceTest, SkipsPaymentWhenTotalIsZero) {
    StrictMock<MockPaymentGateway> mock_gateway;
    OrderService service{PricingCalculator{}, mock_gateway};

    // StrictMock이므로 charge()가 한 번이라도 호출되면 즉시 실패
    EXPECT_FALSE(service.place_order("ORD-FREE", 0, 1, Tier::Standard));
}

TEST(OrderServiceTest, MatchesArgumentsWithGMockMatchers) {
    NiceMock<MockPaymentGateway> mock_gateway;
    OrderService service{PricingCalculator{}, mock_gateway};

    EXPECT_CALL(mock_gateway, charge(HasSubstr("ORD-"), AllOf(Gt(0), ::testing::Le(50'000))))
        .WillOnce(Return(true));

    EXPECT_TRUE(service.place_order("ORD-2026-01", 10'000, 2, Tier::Silver));
}
```

### `NiceMock`, `NaggyMock`, `StrictMock` 선택 기준

| 래퍼 | 기대하지 않은 호출 발생 시 동작 | 권장 용도 |
|---|---|---|
| `NiceMock<T>` | 조용히 무시하고 기본값 반환 | 상태 검증 위주 테스트, 부수적 로그/메트릭 의존성 |
| `NaggyMock<T>` (기본값) | 경고 메시지 출력 | 일반적인 모킹 상황 |
| `StrictMock<T>` | 즉시 테스트 실패 | 절대 호출되면 안 되는 보안/결제 가드 검증 |

### 호출 순서 검증과 `ON_CALL` vs `EXPECT_CALL`

- **`ON_CALL`**: 기본 동작(Stub)만 정의할 때 사용합니다. 호출 횟수는 검증하지 않습니다.
- **`EXPECT_CALL`**: 호출 여부, 횟수, 인자, 순서(Mock)를 계약으로 검증할 때 사용합니다.

호출 순서가 중요할 때는 블록 스코프에 `InSequence seq;`를 선언합니다.

```cpp
{
    InSequence seq;
    EXPECT_CALL(mock_repo, find_order("ORD-1")).WillOnce(Return(order));
    EXPECT_CALL(mock_gateway, charge("ORD-1", 10'000)).WillOnce(Return(true));
    EXPECT_CALL(mock_repo, mark_paid("ORD-1")).Times(1);
}
```

---

## 12.5 C++ 고유 테스트 기법: 매처, 수명 관리, 산니타이저(ASan/UBSan)

### 커스텀 `PrintTo`와 구조체 매처

테스트 실패 로그에 구조체 메모리 덤프 대신 의미 있는 값을 출력하려면 같은 네임스페이스에 `PrintTo`를 정의합니다.

```cpp
inline void PrintTo(const PriceBreakdown& b, std::ostream* os) {
    *os << "{subtotal=" << b.subtotal
        << ", discount=" << b.discount
        << ", total=" << b.total << "}";
}
```

또한 GMock의 `Field` 매처를 조합하면 여러 필드를 선언적으로 검증할 수 있습니다.

```cpp
using ::testing::Field;

EXPECT_THAT(
    result,
    AllOf(
        Field(&PriceBreakdown::subtotal, 30'000),
        Field(&PriceBreakdown::discount, 3'000),
        Field(&PriceBreakdown::total, 27'000)
    )
);
```

### 템플릿 기반 정적 다형성(Static Polymorphism)과 테스트

저지연 C++ 코드에서는 가상 함수 오버헤드를 피하려고 템플릿/Concept 기반 정적 다형성을 자주 씁니다.

```cpp
template <typename T>
concept GatewayConcept = requires(T g, const std::string& id, std::int64_t amount) {
    { g.charge(id, amount) } -> std::same_as<bool>;
};

template <GatewayConcept Gateway>
class FastOrderService {
public:
    explicit FastOrderService(Gateway& gw) : gw_(gw) {}
    bool checkout(const std::string& id, std::int64_t amount) {
        return amount > 0 && gw_.charge(id, amount);
    }
private:
    Gateway& gw_;
};
```

이 경우 GMock 객체가 인터페이스를 상속할 필요가 없으며, 동일한 시그니처의 `MOCK_METHOD`를 가진 경량 클래스(`struct MockGw`)를 템플릿 인자로 그대로 전달하면 런타임 가상 호출 없이도 GMock 검증을 그대로 활용할 수 있습니다.

### AddressSanitizer / UndefinedBehaviorSanitizer 결합

C++ 단위 테스트의 진가는 **메모리 안전성 검사 도구**와 함께 실행할 때 극대화됩니다. 테스트 빌드에서만 산니타이저를 켜면 Dangling Reference, Heap-use-after-free, signed integer overflow를 CI 단계에서 즉시 잡아낼 수 있습니다.

```bash
cmake -S . -B build-asan \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer"
cmake --build build-asan -j
ctest --test-dir build-asan --output-on-failure
```

---

## 12.6 자주 겪는 함정과 모범 사례

1. **`EXPECT_CALL`을 `Act` 이후에 작성하는 실수**: GMock은 `EXPECT_CALL`이 호출된 **시점 이후**의 상호작용만 감시합니다. 반드시 실행(`Act`) 전에 설정하세요.
2. **Mock 객체 수명보다 긴 기대값**: `EXPECT_CALL` 검증은 Mock 객체의 **소멸 시점**에 이루어집니다. 동적 할당한 Mock을 `delete`하지 않거나 전역으로 두면 기대값 미충족을 놓칠 수 있습니다. 지역 변수로 선언하거나 `Mock::VerifyAndClearExpectations(&mock)`를 명시적으로 호출하세요.
3. **문자열 포인터 비교**: `const char*` 두 개를 `EXPECT_EQ`로 비교하면 내용 대신 주소를 비교합니다. 반드시 `EXPECT_STREQ`를 쓰거나 `std::string` / `std::string_view`로 변환하여 비교하세요.
4. **지나친 Mock 남용**: 내부 구현 메서드 호출 순서까지 일일이 `EXPECT_CALL`로 고정하면 리팩터링할 때마다 테스트가 깨집니다. 외부 경계(네트워크, DB, 파일, 시계)에만 Mock을 사용하고 도메인 로직은 상태 검증으로 테스트하세요.
5. **테스트 필터링 적극 활용**: 디버깅할 때는 전체 스위트 대신 `./build/order_tests --gtest_filter="PricingCalculatorTest.*" --gtest_repeat=10 --gtest_shuffle`처럼 필터와 셔플 옵션을 활용하면 순서 의존 버그를 빠르게 발견할 수 있습니다.

---

## 요약

- 현대 C++ 테스트 환경은 **CMake + FetchContent + GoogleTest/GMock + CTest** 조합으로 선언적이고 재현 가능하게 구성합니다.
- 사전 조건에는 `ASSERT_*`, 결과 검증에는 `EXPECT_*`를 사용하고, 반복 테스트는 `TEST_F` 픽스처와 `TEST_P` 파라미터화 테스트로 정리합니다.
- 외부 협력 객체는 `MOCK_METHOD`로 대체하되 `NiceMock` / `StrictMock`을 의도에 맞게 선택하고 `EXPECT_CALL`은 반드시 `Act` 전에 등록합니다.
- `ASan` / `UBSan`을 테스트 빌드에 결합하면 단위 테스트가 메모리 및 미정의 동작 버그 탐지기 역할까지 수행합니다.

## 연습문제

1. **파라미터화 경계값 테스트**: `PricingCalculator::calculate`에 대해 `unit_price == 0`, `quantity == 1`, `INT64_MAX` 근접 값 등의 경계 케이스를 `TEST_P`와 커스텀 이름 생성기로 작성하세요.
2. **오버플로 방어와 예외 검증**: `unit_price * quantity`에서 정수 오버플로가 발생할 때 `std::overflow_error`를 던지도록 수정하고, `EXPECT_THROW`로 검증하세요.
3. **호출 순서 검증**: `OrderService`에 `InventoryService::reserve(sku, qty)`와 `PaymentGateway::charge(order_id, amount)`를 연동한 뒤, 반드시 재고 예약 후 결제가 호출되는지 `InSequence`로 검증하세요.
4. **산니타이저 실행**: 위 테스트 스위트를 `-fsanitize=address,undefined` 플래그로 빌드하고 CTest로 통과 결과를 확인하세요.

[◀ 이전: 11장. Java JUnit 5와 Mockito 실전](ch11-Java_JUnit5와Mockito실전.md) | [📖 목차](00-목차.md) | [다음: 13장. C# xUnit과 NSubstitute 실전 ▶](ch13-CSharp_xUnit과NSubstitute실전.md)
