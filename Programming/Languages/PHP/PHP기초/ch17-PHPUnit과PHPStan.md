# 17장. PHPUnit 테스트, PHPStan과 코드 품질

📖 [◀ 이전: 16장. 웹 보안 기초(XSS, CSRF, SQL 인젝션)](ch16-웹보안기초.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: REST JSON API 메모 서버 ▶](ch18-실전프로젝트RESTAPI.md)

---

코드가 처음 작성한 순간에 잘 돌아가는 것보다 더 중요한 것은, **몇 달 뒤 요구사항이 바뀌거나 리팩터링할 때도 기존 기능이 깨지지 않는다는 확신**입니다. 수동으로 브라우저를 열고 매번 버튼을 눌러보는 방식으로는 프로젝트가 커질수록 검증 비용이 기하급수적으로 늘어납니다.

이 장에서는 현대 PHP 생태계의 코드 품질 3요소인 **PHPUnit(자동화 테스트)**, **PHPStan(정적 분석)**, **코드 스타일 검사(PSR-12 / PER Coding Style)**를 Composer 프로젝트에 도입하고 실무처럼 활용하는 방법을 배웁니다.

---

## 17.1 현대 PHP 품질 도구 생태계

PHP 프로젝트에서는 보통 아래 도구들을 조합해 코드를 자동으로 검증합니다.

| 도구 | 역할 | 잡아내는 문제 |
| :--- | :--- | :--- |
| **PHPUnit** | 단위/통합 테스트 실행기 | 비즈니스 로직 오류, 엣지 케이스 누락, 회귀 버그 |
| **PHPStan** | 정적 분석기 (실행 없이 코드 분석) | 타입 불일치, 정의되지 않은 메서드/변수, 잘못된 반환 타입, `null` 참조 위험 |
| **PHP-CS-Fixer / PHPCS** | 코드 스타일 검사 및 자동 포맷팅 | 들여쓰기, `declare(strict_types=1)`, `use` 정렬 등 스타일 불일치 |
| **Composer scripts** | 위 도구들을 단일 명령으로 통합 실행 | 팀원 간 실행 옵션 차이 방지, CI 연동 단순화 |

---

## 17.2 개발 의존성 설치와 프로젝트 설정

13장에서 배운 Composer를 사용해 개발 전용 의존성(`--dev`)으로 PHPUnit과 PHPStan을 설치합니다. (PHP 8.3 환경에서는 PHPUnit 11, PHPStan 2 계열이 널리 쓰입니다.)

```bash
composer require --dev phpunit/phpunit phpstan/phpstan
```

프로젝트 루트 디렉터리 구조는 다음과 같이 구성하는 것이 표준적입니다.

```text
my-app/
├── composer.json
├── phpunit.xml
├── phpstan.neon
├── src/
│   ├── Calculator.php
│   ├── DiscountPolicy.php
│   └── PriceService.php
└── tests/
    ├── CalculatorTest.php
    └── PriceServiceTest.php
```

`composer.json`에 PSR-4 오토로드와 편리한 실행 스크립트를 추가합니다.

```json
{
    "name": "example/quality-demo",
    "require": {
        "php": ">=8.3"
    },
    "require-dev": {
        "phpunit/phpunit": "^11.0",
        "phpstan/phpstan": "^2.0"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "App\\Tests\\": "tests/"
        }
    },
    "scripts": {
        "test": "phpunit",
        "analyse": "phpstan analyse",
        "check": [
            "@analyse",
            "@test"
        ]
    }
}
```

설정을 바꾼 뒤에는 `composer dump-autoload`를 실행해 오토로더를 갱신하세요. 이제 `composer test`, `composer analyse`, `composer check` 한 줄로 검증을 수행할 수 있습니다.

---

## 17.3 PHPUnit 11 단위 테스트 작성하기

### 17.3.1 `phpunit.xml` 설정 파일

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
         bootstrap="vendor/autoload.php"
         colors="true"
         failOnWarning="true"
         failOnNotice="true"
         failOnDeprecation="true">
    <testsuites>
        <testsuite name="Unit">
            <directory>tests</directory>
        </testsuite>
    </testsuites>
    <source>
        <include>
            <directory>src</directory>
        </include>
    </source>
</phpunit>
```

`failOnWarning`, `failOnNotice`, `failOnDeprecation`을 켜두면 PHP 경고나 deprecated 기능 사용을 테스트 단계에서 조기에 발견할 수 있습니다.

### 17.3.2 테스트 대상 클래스 작성

먼저 간단한 계산기 클래스를 `src/Calculator.php`에 작성합니다.

```php
<?php

declare(strict_types=1);

namespace App;

use InvalidArgumentException;

final class Calculator
{
    public function add(int|float $a, int|float $b): int|float
    {
        return $a + $b;
    }

    public function divide(float $dividend, float $divisor): float
    {
        if ($divisor === 0.0) {
            throw new InvalidArgumentException('0으로 나눌 수 없습니다.');
        }

        return $dividend / $divisor;
    }
}
```

### 17.3.3 테스트 클래스와 AAA 패턴

좋은 단위 테스트는 **AAA(Arrange–Act–Assert)** 패턴을 따릅니다.

1. **Arrange(준비)**: 테스트 대상 객체와 입력값을 준비합니다.
2. **Act(실행)**: 검증하려는 메서드를 호출합니다.
3. **Assert(단언)**: 반환값이나 발생한 예외가 기대와 일치하는지 확인합니다.

```php
<?php

declare(strict_types=1);

namespace App\Tests;

use App\Calculator;
use InvalidArgumentException;
use PHPUnit\Framework\Attributes\DataProvider;
use PHPUnit\Framework\TestCase;

final class CalculatorTest extends TestCase
{
    private Calculator $calculator;

    protected function setUp(): void
    {
        $this->calculator = new Calculator();
    }

    #[DataProvider('additionCases')]
    public function testAdd(int|float $a, int|float $b, int|float $expected): void
    {
        // Act
        $result = $this->calculator->add($a, $b);

        // Assert
        $this->assertSame($expected, $result);
    }

    /**
     * @return iterable<string, array{int|float, int|float, int|float}>
     */
    public static function additionCases(): iterable
    {
        yield '양수 덧셈' => [2, 3, 5];
        yield '음수 포함 덧셈' => [-4, 10, 6];
        yield '실수 덧셈' => [1.5, 2.5, 4.0];
    }

    public function testDivideByZeroThrowsException(): void
    {
        $this->expectException(InvalidArgumentException::class);
        $this->expectExceptionMessage('0으로 나눌 수 없습니다.');

        $this->calculator->divide(10.0, 0.0);
    }
}
```

> **참고**: PHPUnit 11부터는 독블록(`@dataProvider`) 대신 PHP 8 속성(`#[DataProvider('additionCases')]`) 사용이 표준입니다. 또한 `assertEquals()`는 느슨한 비교(`==`)를 수행하므로 타입까지 엄격하게 검사하는 **`assertSame()`을 기본으로 사용**하세요.

터미널에서 테스트를 실행해 봅니다.

```bash
composer test
```

예상 출력:

```text
PHPUnit 11.x.x by Sebastian Bergmann and contributors.

Runtime:       PHP 8.3.x
Configuration: phpunit.xml

....                                                                4 / 4 (100%)

Time: 00:00.012, Memory: 8.00 MB

OK (4 tests, 5 assertions)
```

### 17.3.4 의존성 주입과 테스트 대역(Stub / Mock)

실무 코드는 DB, 결제 API, 메일 발송기 같은 외부 의존성과 맞물려 있습니다. **인터페이스에 의존하도록 설계(의존성 주입)**하면 단위 테스트에서 실제 외부 시스템을 호출하지 않고도 **Stub**이나 **Mock**으로 대체할 수 있습니다.

```php
<?php

declare(strict_types=1);

namespace App;

interface DiscountPolicy
{
    public function discountAmount(int $price): int;
}

final readonly class PriceService
{
    public function __construct(private DiscountPolicy $policy) {}

    public function finalPrice(int $originalPrice): int
    {
        $discount = $this->policy->discountAmount($originalPrice);
        return max(0, $originalPrice - $discount);
    }
}
```

```php
<?php

declare(strict_types=1);

namespace App\Tests;

use App\DiscountPolicy;
use App\PriceService;
use PHPUnit\Framework\TestCase;

final class PriceServiceTest extends TestCase
{
    public function testFinalPriceAppliesDiscount(): void
    {
        $policy = $this->createStub(DiscountPolicy::class);
        $policy->method('discountAmount')->willReturn(3000);

        $service = new PriceService($policy);

        $this->assertSame(7000, $service->finalPrice(10000));
    }

    public function testFinalPriceNeverGoesBelowZero(): void
    {
        $policy = $this->createStub(DiscountPolicy::class);
        $policy->method('discountAmount')->willReturn(15000);

        $service = new PriceService($policy);

        $this->assertSame(0, $service->finalPrice(10000));
    }

    public function testDiscountPolicyIsCalledWithOriginalPrice(): void
    {
        $policy = $this->createMock(DiscountPolicy::class);
        $policy->expects($this->once())
            ->method('discountAmount')
            ->with(12000)
            ->willReturn(2000);

        $service = new PriceService($policy);

        $this->assertSame(10000, $service->finalPrice(12000));
    }
}
```

- **Stub(`createStub`)**: 미리 정해진 값을 반환하도록 설정하는 가짜 객체입니다. **결과(상태)**를 검증할 때 씁니다.
- **Mock(`createMock`)**: 특정 메서드가 몇 번, 어떤 인자로 호출되었는지까지 검증하는 객체입니다. **상호작용(행위)**을 검증할 때 씁니다.

---

## 17.4 PHPStan으로 정적 분석하기

PHP는 동적 언어 특성상 실행되기 전까지 일부 오류를 놓치기 쉽습니다. **PHPStan**은 코드를 실행하지 않고 추상 구문 트리(AST)와 타입 정보를 분석해 잠재적 버그를 사전에 찾아냅니다.

### 17.4.1 `phpstan.neon` 설정

```neon
parameters:
    level: 6
    paths:
        - src
        - tests
```

PHPStan은 레벨 `0`부터 가장 엄격한 `9`(PHPStan 2에서는 `10`/`max` 포함)까지 점진적으로 강도를 높일 수 있습니다.

| 레벨 | 주요 검사 내용 |
| :--- | :--- |
| Level 0 | 알 수 없는 클래스/함수/메서드, 잘못된 인자 개수 |
| Level 2 | 모든 표현식에서 알 수 없는 메서드·프로퍼티 검사, PHPDoc 검증 |
| Level 5 | 메서드·함수에 전달되는 인자 타입 검사 |
| Level 6 | **누락된 타입힌트 보고** (신규 프로젝트 기본 권장) |
| Level 8 | nullable 값에 대한 안전하지 않은 메서드/프로퍼티 접근 차단 |
| Level 9+ | `mixed` 타입에 대한 엄격한 검증 |

> **참고**: 기존 레거시 프로젝트에 PHPStan을 처음 도입할 때는 `level: 2`부터 시작해 `phpstan analyse --generate-baseline`으로 기존 경고를 베이스라인 파일에 고정한 뒤, 새로 작성하는 코드부터 높은 레벨을 적용하는 전략이 현실적입니다.

### 17.4.2 제네릭 PHPDoc으로 배열 타입 정밀하게 표현하기

PHP 네이티브 타입 시스템만으로는 "문자열 배열"이나 "특정 키를 가진 연관 배열(Array Shape)"을 표현할 수 없습니다. PHPStan의 PHPDoc 어노테이션을 활용하면 IDE 자동완성과 정적 분석 정확도가 크게 높아집니다.

```php
<?php

declare(strict_types=1);

namespace App;

final class UserFormatter
{
    /**
     * @param array{id: int, name: string, email: string|null} $user
     */
    public function formatBadge(array $user): string
    {
        $contact = $user['email'] ?? '이메일 미등록';
        return sprintf('#%d %s (%s)', $user['id'], $user['name'], $contact);
    }

    /**
     * @param list<array{id: int, name: string, email: string|null}> $users
     * @return list<string>
     */
    public function formatAll(array $users): array
    {
        return array_map(
            fn (array $user): string => $this->formatBadge($user),
            $users
        );
    }
}
```

### 17.4.3 실행 결과 확인

```bash
composer analyse
```

문제가 없다면 아래와 같이 통과 메시지가 출력됩니다.

```text
 [OK] No errors
```

만약 `formatBadge(['id' => 1, 'name' => '김철수'])`처럼 `'email'` 키를 빠뜨리거나 `'id' => '1'`처럼 잘못된 타입을 넘기면, PHPStan은 런타임에 가기 전에 즉시 정확한 파일명과 라인 번호를 알려줍니다.

---

## 17.5 코드 스타일 통일과 CI 자동화

팀 프로젝트에서는 코드 스타일 논쟁에 시간을 쓰지 않도록 자동 포맷터를 도입합니다. PHP 공식 표준인 **PSR-12**와 이를 확장한 **PER Coding Style 2.0**을 따르는 도구를 많이 사용합니다.

```bash
# PHP-CS-Fixer 설치 예시
composer require --dev friendsofphp/php-cs-fixer

# 변경 예정 사항만 확인 (CI용)
vendor/bin/php-cs-fixer fix --dry-run --diff

# 실제 자동 수정 적용
vendor/bin/php-cs-fixer fix
```

마지막으로 GitHub Actions 같은 CI 파이프라인에 `.github/workflows/ci.yml`을 추가하면, 모든 Pull Request에서 정적 분석과 테스트가 자동으로 실행됩니다.

```yaml
name: PHP Quality Check

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          coverage: none
      - run: composer install --prefer-dist --no-progress
      - run: composer check
```

---

## 요약

- **PHPUnit 11**은 `#[DataProvider]` 속성, `assertSame()`, `expectException()`을 통해 비즈니스 로직과 예외 처리를 자동으로 검증합니다.
- 외부 의존성을 인터페이스로 추상화하고 의존성 주입을 적용하면, **Stub**(상태 검증)과 **Mock**(행위 검증)으로 빠르고 안정적인 단위 테스트를 작성할 수 있습니다.
- **PHPStan**은 코드를 실행하지 않고 타입 오류, 누락된 키, nullable 접근 위험을 사전에 발견하며, `list<T>`와 `array{...}` 같은 PHPDoc으로 배열 타입을 정밀하게 표현합니다.
- Composer `scripts`와 **GitHub Actions CI**를 결합하면 팀 전체가 동일한 품질 기준을 자동으로 유지할 수 있습니다.

---

## 연습문제

1. **DataProvider 활용**: 문자열이 팰린드롬(회문)인지 판별하는 `isPalindrome(string $text): bool` 메서드를 작성하고, `#[DataProvider]`로 한글·영문·공백·특수문자 포함 케이스 5가지 이상을 테스트해 보세요.
2. **예외 테스트 작성**: 금액이 음수이거나 할인율이 `0..100` 범위를 벗어날 때 `InvalidArgumentException`을 던지는 `DiscountCalculator`를 구현하고, 정상 계산과 예외 케이스를 모두 PHPUnit으로 검증해 보세요.
3. **Mock vs Stub 구분**: 회원가입 성공 시 환영 메일을 정확히 1회 보내고, 중복 이메일일 때는 메일을 보내지 않는(`expects($this->never())`) `RegistrationService` 테스트를 작성해 보세요.
4. **PHPStan 오류 수정**: `level: 6`으로 설정한 프로젝트에서 `function firstItem(array $items)`의 반환 타입과 PHPDoc(`list<string>` 등)을 보완해 `composer analyse`가 `[OK] No errors`를 출력하도록 만들어 보세요.
5. **CI 스크립트 확장**: `composer.json`의 `check` 스크립트에 `php-cs-fixer fix --dry-run --diff` 검사를 추가하고, 코드 스타일 위반 시 빌드가 실패하는 흐름을 구성해 보세요.

---

📖 [◀ 이전: 16장. 웹 보안 기초(XSS, CSRF, SQL 인젝션)](ch16-웹보안기초.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: REST JSON API 메모 서버 ▶](ch18-실전프로젝트RESTAPI.md)
