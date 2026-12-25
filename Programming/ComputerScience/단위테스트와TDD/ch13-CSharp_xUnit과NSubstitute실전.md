# 13장. C# xUnit과 NSubstitute 실전

[◀ 이전: 12장. C++ GoogleTest와 GMock 실전](ch12-Cpp_GoogleTest와GMock실전.md) | [📖 목차](00-목차.md) | [다음: 14장. 통합 테스트와 Testcontainers ▶](ch14-통합테스트와Testcontainers.md)

.NET 8 생태계에서 **xUnit.net**은 가장 널리 사용되는 단위 테스트 프레임워크입니다. NUnit이나 MSTest와 달리 어트리뷰트 기반의 `[SetUp]`/`[TearDown]`을 과감히 없애고 **생성자/Dispose 패턴**을 채택해 테스트 격리와 가독성을 높였습니다. 여기에 직관적인 문법의 모킹 라이브러리 **NSubstitute**와 읽기 쉬운 어서션 스타일(**FluentAssertions 스타일**)을 결합하면, 자연어처럼 읽히는 C# 테스트 스위트를 구축할 수 있습니다.

---

## 13.1 .NET 8 테스트 프로젝트 구성

솔루션 아래 프로덕션 프로젝트와 테스트 프로젝트를 분리하고, 필요한 NuGet 패키지를 추가합니다.

```bash
dotnet new sln -n OrderSystem
dotnet new classlib -n OrderSystem.Core -f net8.0
dotnet new xunit -n OrderSystem.Tests -f net8.0

dotnet sln add OrderSystem.Core/OrderSystem.Core.csproj
dotnet sln add OrderSystem.Tests/OrderSystem.Tests.csproj

dotnet add OrderSystem.Tests reference OrderSystem.Core
dotnet add OrderSystem.Tests package NSubstitute
dotnet add OrderSystem.Tests package FluentAssertions
```

!!! note "FluentAssertions 라이선스 참고"
    FluentAssertions 8.x부터 상업적 사용 시 라이선스 정책이 변경되었습니다. 무료 오픈소스 환경이 필요한 팀에서는 `FluentAssertions 7.x` 버전을 고정하거나, `Shouldly` / xUnit 기본 `Assert` 확장 메서드를 사용하는 것도 실무에서 흔한 선택입니다. 이 장의 예제는 가장 널리 알려진 `Should()` 스타일 문법으로 표현합니다.

테스트 실행은 다음 명령으로 수행합니다.

```bash
dotnet test --verbosity normal
# 특정 클래스/메서드만 필터링 실행
dotnet test --filter "FullyQualifiedName~PricingCalculatorTests"
```

---

## 13.2 `[Fact]`, `[Theory]`와 데이터 공급

xUnit의 핵심 어트리뷰트는 단 두 가지입니다.

- **`[Fact]`**: 인자 없이 항상 참이어야 하는 단일 테스트 케이스.
- **`[Theory]`**: 다양한 입력 데이터 집합에 대해 동일한 검증 로직을 반복 실행하는 파라미터화 테스트.

### 대상 도메인 코드

```csharp
// OrderSystem.Core/PricingCalculator.cs
namespace OrderSystem.Core;

public enum CustomerTier { Standard, Silver, Gold }

public sealed record PriceBreakdown(decimal Subtotal, decimal Discount, decimal Total);

public sealed class PricingCalculator
{
    public PriceBreakdown Calculate(decimal unitPrice, int quantity, CustomerTier tier)
    {
        if (unitPrice < 0m)
            throw new ArgumentOutOfRangeException(nameof(unitPrice), "단가는 0 이상이어야 합니다.");
        if (quantity <= 0)
            throw new ArgumentOutOfRangeException(nameof(quantity), "수량은 1 이상이어야 합니다.");

        var subtotal = unitPrice * quantity;
        var discountRate = tier switch
        {
            CustomerTier.Standard => 0.00m,
            CustomerTier.Silver   => 0.05m,
            CustomerTier.Gold     => 0.10m,
            _ => throw new ArgumentOutOfRangeException(nameof(tier))
        };

        var discount = decimal.Round(subtotal * discountRate, 0, MidpointRounding.AwayFromZero);
        return new PriceBreakdown(subtotal, discount, subtotal - discount);
    }
}
```

### `[Fact]`, `[InlineData]`, `[MemberData]` 활용

```csharp
// OrderSystem.Tests/PricingCalculatorTests.cs
using FluentAssertions;
using OrderSystem.Core;
using Xunit;

namespace OrderSystem.Tests;

public class PricingCalculatorTests
{
    private readonly PricingCalculator _sut = new(); // System Under Test

    [Fact]
    public void Calculate_GoldTier_AppliesTenPercentDiscount()
    {
        // Act
        var result = _sut.Calculate(10_000m, 3, CustomerTier.Gold);

        // Assert
        result.Subtotal.Should().Be(30_000m);
        result.Discount.Should().Be(3_000m);
        result.Total.Should().Be(27_000m);
    }

    [Theory]
    [InlineData(10_000, 1, CustomerTier.Standard, 0,     10_000)]
    [InlineData(10_000, 1, CustomerTier.Silver,   500,    9_500)]
    [InlineData(10_000, 1, CustomerTier.Gold,     1_000,  9_000)]
    public void Calculate_ByTier_ReturnsExpectedAmounts(
        decimal unitPrice, int quantity, CustomerTier tier,
        decimal expectedDiscount, decimal expectedTotal)
    {
        var result = _sut.Calculate(unitPrice, quantity, tier);

        result.Discount.Should().Be(expectedDiscount);
        result.Total.Should().Be(expectedTotal);
    }

    public static TheoryData<decimal, int> InvalidInputs => new()
    {
        { -1m, 1 },
        { 1_000m, 0 },
        { 1_000m, -5 }
    };

    [Theory]
    [MemberData(nameof(InvalidInputs))]
    public void Calculate_InvalidInput_ThrowsArgumentOutOfRangeException(
        decimal unitPrice, int quantity)
    {
        var act = () => _sut.Calculate(unitPrice, quantity, CustomerTier.Standard);

        act.Should().Throw<ArgumentOutOfRangeException>();
    }
}
```

!!! tip "`TheoryData<T1, T2>`의 장점"
    과거에는 `IEnumerable<object[]>`를 반환하는 `[MemberData]`를 많이 썼지만, 타입 안전성이 떨어집니다. `TheoryData<...>`를 사용하면 컴파일 타임에 인자 타입과 개수가 검증됩니다.

---

## 13.3 테스트 수명 주기와 Fixture 공유

xUnit은 **테스트 메서드마다 테스트 클래스의 새 인스턴스를 생성**합니다. 생성자가 곧 Setup이고, `IDisposable.Dispose()`(비동기는 `IAsyncLifetime`)가 곧 Teardown입니다.

| 범위 | 구현 방식 | 생성/해제 시점 | 권장 용도 |
|---|---|---|---|
| 메서드별 | 테스트 클래스 생성자 + `IDisposable` | 매 테스트마다 | 가벼운 SUT, Mock 초기화 (기본값) |
| 클래스 내 공유 | `IClassFixture<T>` | 클래스당 1회 | DB 스키마 초기화, 무거운 읽기 전용 설정 |
| 여러 클래스 공유 | `[CollectionDefinition]` + `ICollectionFixture<T>` | 컬렉션당 1회 | 여러 테스트 클래스가 공유하는 Docker 컨테이너 |

```csharp
public sealed class DatabaseFixture : IAsyncLifetime
{
    public string ConnectionString { get; private set; } = string.Empty;

    public async Task InitializeAsync()
    {
        // 테스트용 리소스 초기화 (예: Testcontainers 시작)
        ConnectionString = "Host=localhost;Port=5432;Database=testdb";
        await Task.CompletedTask;
    }

    public async Task DisposeAsync()
    {
        // 정리 작업
        await Task.CompletedTask;
    }
}

public class OrderRepositoryTests : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;

    public OrderRepositoryTests(DatabaseFixture fixture)
    {
        _fixture = fixture;
    }

    [Fact]
    public void ConnectionString_IsInitialized()
    {
        _fixture.ConnectionString.Should().Contain("testdb");
    }
}
```

---

## 13.4 NSubstitute로 간결한 테스트 더블 작성

NSubstitute는 Moq보다 보일러플레이트(`.Object` 호출, 복잡한 `Setup` 체이닝)가 적고, 반환값 지정(`Returns`)과 호출 검증(`Received`)이 코드 흐름 그대로 읽히는 것이 큰 장점입니다.

```csharp
// OrderSystem.Core/OrderService.cs
namespace OrderSystem.Core;

public interface IPaymentGateway
{
    Task<bool> ChargeAsync(string orderId, decimal amount, CancellationToken ct = default);
}

public interface IOrderRepository
{
    Task SaveAsync(string orderId, decimal total, CancellationToken ct = default);
}

public sealed class OrderService(
    PricingCalculator calculator,
    IPaymentGateway paymentGateway,
    IOrderRepository repository)
{
    public async Task<bool> PlaceOrderAsync(
        string orderId, decimal unitPrice, int quantity, CustomerTier tier,
        CancellationToken ct = default)
    {
        var breakdown = calculator.Calculate(unitPrice, quantity, tier);
        if (breakdown.Total == 0m)
            return false;

        var paid = await paymentGateway.ChargeAsync(orderId, breakdown.Total, ct);
        if (!paid)
            return false;

        await repository.SaveAsync(orderId, breakdown.Total, ct);
        return true;
    }
}
```

### Stubbing(`Returns`), 검증(`Received`), 인자 매칭(`Arg.*`)

```csharp
// OrderSystem.Tests/OrderServiceTests.cs
using FluentAssertions;
using NSubstitute;
using NSubstitute.ExceptionExtensions;
using OrderSystem.Core;
using Xunit;

namespace OrderSystem.Tests;

public class OrderServiceTests
{
    private readonly IPaymentGateway _payment = Substitute.For<IPaymentGateway>();
    private readonly IOrderRepository _repository = Substitute.For<IOrderRepository>();
    private readonly OrderService _sut;

    public OrderServiceTests()
    {
        _sut = new OrderService(new PricingCalculator(), _payment, _repository);
    }

    [Fact]
    public async Task PlaceOrderAsync_PaymentSucceeds_SavesDiscountedOrder()
    {
        // Arrange
        _payment
            .ChargeAsync("ORD-100", 27_000m, Arg.Any<CancellationToken>())
            .Returns(true);

        // Act
        var ok = await _sut.PlaceOrderAsync("ORD-100", 10_000m, 3, CustomerTier.Gold);

        // Assert
        ok.Should().BeTrue();
        await _payment.Received(1)
            .ChargeAsync("ORD-100", 27_000m, Arg.Any<CancellationToken>());
        await _repository.Received(1)
            .SaveAsync("ORD-100", 27_000m, Arg.Any<CancellationToken>());
    }

    [Fact]
    public async Task PlaceOrderAsync_PaymentDeclined_DoesNotSaveOrder()
    {
        _payment
            .ChargeAsync(Arg.Any<string>(), Arg.Is<decimal>(a => a > 0m), Arg.Any<CancellationToken>())
            .Returns(false);

        var ok = await _sut.PlaceOrderAsync("ORD-101", 10_000m, 1, CustomerTier.Standard);

        ok.Should().BeFalse();
        await _repository.DidNotReceiveWithAnyArgs()
            .SaveAsync(default!, default, default);
    }

    [Fact]
    public async Task PlaceOrderAsync_GatewayThrowsTimeout_PropagatesException()
    {
        _payment
            .ChargeAsync(Arg.Any<string>(), Arg.Any<decimal>(), Arg.Any<CancellationToken>())
            .ThrowsAsync(new TimeoutException("PG timeout"));

        var act = () => _sut.PlaceOrderAsync("ORD-102", 5_000m, 2, CustomerTier.Silver);

        await act.Should().ThrowAsync<TimeoutException>()
            .WithMessage("*timeout*");
    }
}
```

### 호출 순서 검증과 인자 캡처

`Received.InOrder`로 협력 객체 호출 순서를 검증하고, `Arg.Do<T>`로 전달된 복합 DTO를 캡처해 세밀하게 검증할 수 있습니다.

```csharp
Received.InOrder(async () =>
{
    await _payment.ChargeAsync("ORD-100", 27_000m, Arg.Any<CancellationToken>());
    await _repository.SaveAsync("ORD-100", 27_000m, Arg.Any<CancellationToken>());
});
```

---

## 13.5 비동기 테스트와 시간 의존성 제어 (`TimeProvider`)

.NET 8부터는 `System.TimeProvider`가 표준 라이브러리에 포함되었습니다. `DateTimeOffset.UtcNow`를 직접 호출하는 대신 `TimeProvider`를 주입하면, `Microsoft.Extensions.TimeProvider.Testing` 패키지의 `FakeTimeProvider`로 만료 시각·재시도 백오프 같은 시간 의존 로직을 결정적으로 테스트할 수 있습니다.

```csharp
public sealed class CouponValidator(TimeProvider timeProvider)
{
    public bool IsExpired(DateTimeOffset expiresAt)
        => timeProvider.GetUtcNow() > expiresAt;
}
```

```csharp
using Microsoft.Extensions.Time.Testing;

[Fact]
public void IsExpired_AfterExpiration_ReturnsTrue()
{
    var fakeTime = new FakeTimeProvider(new DateTimeOffset(2026, 12, 1, 9, 0, 0, TimeSpan.Zero));
    var validator = new CouponValidator(fakeTime);
    var expiresAt = fakeTime.GetUtcNow().AddMinutes(10);

    validator.IsExpired(expiresAt).Should().BeFalse();

    fakeTime.Advance(TimeSpan.FromMinutes(11));

    validator.IsExpired(expiresAt).Should().BeTrue();
}
```

!!! warning "`async void` 테스트 금지"
    xUnit 테스트 메서드는 비동기 작업 시 반드시 `async Task`를 반환해야 합니다. `async void`로 선언하면 예외가 정상적으로 테스트 러너에 포착되지 않거나 러너가 종료되지 않을 수 있습니다.

---

## 13.6 자주 겪는 함정과 모범 사례

1. **`Received()`와 `Arg.Any` 혼합 실수**: NSubstitute는 특정 인자라도 `Arg.*` 매처를 쓰기 시작하면 **모든 인자에 `Arg.*`를 쓰거나 리터럴 값과 명확히 구분**해야 합니다. 예상치 못한 매칭 오류가 나면 `Received().Method(Arg.Is(expected), Arg.Any<CancellationToken>())`처럼 통일하세요.
2. **비동기 메서드에 `Returns(Task.FromResult(...))` 남용**: NSubstitute는 `Task<T>` 반환 메서드에 대해 `.Returns(true)`처럼 값만 넘겨도 내부적으로 `Task.FromResult`로 감싸줍니다. 예외를 던질 때는 `ThrowsAsync(...)`를 사용하세요.
3. **병렬 실행 충돌**: xUnit은 기본적으로 **서로 다른 테스트 클래스들을 병렬로 실행**합니다. 정적 상태나 로컬 파일을 공유하는 클래스들은 같은 `[Collection("...")]`으로 묶거나, 애초에 상태를 격리하는 것이 정답입니다.
4. **`ITestOutputHelper` 활용**: `Console.WriteLine` 대신 생성자로 `ITestOutputHelper`를 주입받아 로그를 남기면, CI 리포트에서 실패한 테스트에 해당하는 출력만 깔끔하게 분리되어 보입니다.

---

## 요약

- xUnit은 `[Fact]` / `[Theory]`와 **생성자 + `IDisposable`(`IAsyncLifetime`)** 수명 주기로 테스트 격리를 기본 강제합니다.
- `TheoryData<...>`와 `[MemberData]`를 사용하면 타입 안전한 파라미터화 테스트를 작성할 수 있습니다.
- NSubstitute는 `Substitute.For<T>()`, `Returns()`, `Received()`, `DidNotReceive()`, `Arg.*`로 직관적인 테스트 더블을 제공합니다.
- .NET 8의 `TimeProvider`와 `FakeTimeProvider`를 활용하면 시간 의존 로직을 대기 시간 없이 100% 결정적으로 검증할 수 있습니다.

## 연습문제

1. **복합 할인 정책 테스트**: `PricingCalculator`에 5만 원 이상 구매 시 추가 1,000원 정액 할인을 도입하고, `[Theory]` + `TheoryData`로 경계값(49,999원 / 50,000원 / 50,001원)을 검증하세요.
2. **결제 실패 시 보상 로직**: `OrderService`에서 `repository.SaveAsync`가 실패하면 `paymentGateway.RefundAsync`를 호출하도록 수정하고, NSubstitute의 `ThrowsAsync`와 `Received(1)`로 검증하세요.
3. **만료 쿠폰 테스트**: `FakeTimeProvider`를 사용해 발급 후 정확히 24시간 시점과 24시간 1초 시점의 쿠폰 유효성을 검증하는 테스트를 작성하세요.
4. **병렬 실행 안전성 점검**: 의도적으로 공유 정적 카운터를 사용하는 두 테스트 클래스를 작성해 병렬 실패를 재현한 뒤, 상태 격리로 해결해 보세요.

[◀ 이전: 12장. C++ GoogleTest와 GMock 실전](ch12-Cpp_GoogleTest와GMock실전.md) | [📖 목차](00-목차.md) | [다음: 14장. 통합 테스트와 Testcontainers ▶](ch14-통합테스트와Testcontainers.md)
