# 8장. 클래스, 생성자 프로퍼티 승격과 readonly

📖 [◀ 이전: 7장. 함수, 타입 선언과 클로저](ch07-함수타입선언과클로저.md) | [목차](00-목차.md) | [다음: 9장. 상속, 인터페이스와 트레이트(Trait) ▶](ch09-상속인터페이스와트레이트.md)

---

연관 배열만으로 데이터를 주고받기 시작하면, 어떤 키가 있는지 기억해야 하고 오타가 나도 실행 시점까지 알기 어렵습니다. **클래스(Class)**를 사용하면 데이터(프로퍼티)와 그 데이터를 다루는 규칙(메서드)을 하나의 명확한 타입으로 묶을 수 있습니다.

특히 PHP 8.0~8.3에서는 **생성자 프로퍼티 승격**, **`readonly` 프로퍼티/클래스**, **동적 프로퍼티 금지**, **타입 있는 클래스 상수**가 차례로 도입되면서, 예전보다 훨씬 짧고 안전하게 현대적인 객체지향 코드를 작성할 수 있게 되었습니다.

---

## 8.1 클래스의 기본 구조와 접근 제어자

클래스는 객체를 찍어 내는 설계도이고, `new` 키워드로 만든 실제 객체가 **인스턴스(Instance)**입니다. 클래스 내부에서는 `$this` 변수로 현재 인스턴스의 프로퍼티와 메서드에 접근합니다.

```php
<?php

declare(strict_types=1);

class BankAccount
{
    private int $balance = 0;

    public function deposit(int $amount): void
    {
        if ($amount <= 0) {
            throw new InvalidArgumentException('입금액은 0보다 커야 합니다.');
        }
        $this->balance += $amount;
    }

    public function getBalance(): int
    {
        return $this->balance;
    }
}

$account = new BankAccount();
$account->deposit(50000);
echo "잔액: " . number_format($account->getBalance()) . "원" . PHP_EOL;
// 잔액: 50,000원
```

### 접근 제어자(Visibility)

캡슐화를 위해 외부에 공개할 부분과 내부에 숨길 부분을 세 가지 접근 제어자로 구분합니다.

| 제어자 | 클래스 내부 | 자식 클래스 | 외부 코드 | 용도 |
| --- | --- | --- | --- | --- |
| `public` | 허용 | 허용 | 허용 | 외부에 공개할 API(메서드, 상수) |
| `protected` | 허용 | 허용 | 불가 | 상속 계층에서 공유할 내부 기능 |
| `private` | 허용 | 불가 | 불가 | 클래스 내부 구현 세부사항, 상태 보호 |

> **참고**: PHP 8.2부터는 클래스에 선언되지 않은 프로퍼티에 값을 대입하는 **동적 프로퍼티**가 폐기 예정(Deprecated) 처리되었습니다. 오타로 `$account->balnce = 100;`처럼 써도 예전처럼 조용히 새 필드가 생기지 않고 경고가 발생하므로 버그를 훨씬 빨리 잡을 수 있습니다.

---

## 8.2 생성자 프로퍼티 승격 (PHP 8.0+)

객체를 생성할 때 자동으로 호출되는 `__construct()` 메서드는 보통 인자를 받아 프로퍼티에 그대로 대입하는 반복 코드가 많습니다. **생성자 프로퍼티 승격(Constructor Property Promotion)**을 사용하면 선언·매개변수·대입을 한 번에 끝낼 수 있습니다.

### 기존 방식 (PHP 7.4)

```php
<?php

declare(strict_types=1);

class UserLegacy
{
    private int $id;
    private string $name;
    private string $email;

    public function __construct(int $id, string $name, string $email)
    {
        $this->id = $id;
        $this->name = $name;
        $this->email = $email;
    }
}
```

### 생성자 프로퍼티 승격 (PHP 8.0+)

```php
<?php

declare(strict_types=1);

class User
{
    public function __construct(
        public int $id,
        public string $name,
        private string $email,
        public bool $active = true,
    ) {
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidArgumentException("올바르지 않은 이메일입니다: {$email}");
        }
    }

    public function getEmail(): string
    {
        return $this->email;
    }
}

$user = new User(id: 1, name: '김하늘', email: 'sky@example.com');
echo "{$user->name} ({$user->getEmail()})" . PHP_EOL;
// 김하늘 (sky@example.com)
```

매개변수 앞에 접근 제어자(`public`, `protected`, `private`)를 붙이기만 하면 PHP가 자동으로 같은 이름의 프로퍼티를 선언하고 인자를 대입해 줍니다. 물론 생성자 본문에서 유효성 검사 로직을 함께 작성할 수도 있고, 접근 제어자가 없는 일반 매개변수를 섞어 쓸 수도 있습니다.

---

## 8.3 불변 객체와 `readonly`

상태가 수시로 바뀌는 객체는 코드가 커질수록 버그를 추적하기 어렵습니다. 한 번 생성된 뒤 값이 바뀌지 않는 **불변(immutable) 객체**를 만들면 값의 일관성을 언어 차원에서 보장할 수 있습니다.

### `readonly` 프로퍼티 (PHP 8.1+)

`readonly`가 붙은 프로퍼티는 초기화 시점에 **딱 한 번만** 값을 대입할 수 있으며, 이후 변경을 시도하면 `Error`가 발생합니다. `readonly` 프로퍼티에는 반드시 타입을 지정해야 하며, 선언과 동시에 기본값을 줄 수는 없습니다(단, 승격된 생성자 매개변수의 기본값은 허용됩니다).

```php
<?php

declare(strict_types=1);

class Post
{
    public function __construct(
        public readonly int $id,
        public readonly string $title,
        public string $status = 'draft',
    ) {
    }
}

$post = new Post(10, 'PHP 8.3 정리');
$post->status = 'published'; // 일반 프로퍼티는 변경 가능
// $post->title = '수정';     // Error: Cannot modify readonly property Post::$title
```

### `readonly` 클래스 (PHP 8.2+)

클래스의 모든 프로퍼티가 읽기 전용이라면, 클래스 선언 자체에 `readonly`를 붙일 수 있습니다. 모든 프로퍼티가 자동으로 `readonly`가 되고, 동적 프로퍼티 생성도 원천적으로 금지됩니다.

```php
<?php

declare(strict_types=1);

readonly class Money
{
    public function __construct(
        public int $amount,
        public string $currency = 'KRW',
    ) {
        if ($amount < 0) {
            throw new InvalidArgumentException('금액은 음수일 수 없습니다.');
        }
    }

    public function add(self $other): self
    {
        if ($this->currency !== $other->currency) {
            throw new InvalidArgumentException('서로 다른 통화는 더할 수 없습니다.');
        }
        return new self($this->amount + $other->amount, $this->currency);
    }

    public function format(): string
    {
        return number_format($this->amount) . ' ' . $this->currency;
    }
}

$price = new Money(15000);
$shipping = new Money(3000);
$total = $price->add($shipping);

echo $price->format() . PHP_EOL; // 15,000 KRW (원본 불변)
echo $total->format() . PHP_EOL; // 18,000 KRW (새 인스턴스)
```

> **참고**: PHP 8.3부터는 `clone`으로 `readonly` 객체를 복제할 때, `__clone()` 메서드 안에서 `readonly` 프로퍼티를 한 번에 한해 재초기화할 수 있게 되어 불변 객체의 "일부 필드만 바꾼 사본 만들기" 패턴이 훨씬 깔끔해졌습니다.

---

## 8.4 타입 있는 클래스 상수(PHP 8.3+)와 정적 멤버

### 타입 있는 클래스 상수 (PHP 8.3+)

PHP 8.3에서는 클래스 상수에도 타입 선언을 붙일 수 있습니다.

```php
<?php

declare(strict_types=1);

class HttpClient
{
    public const int DEFAULT_TIMEOUT = 30;
    public const int MAX_RETRIES = 3;
    private const string USER_AGENT = 'MyApp/1.0';

    public function describe(): string
    {
        return sprintf(
            '%s (timeout=%ds, retries=%d)',
            self::USER_AGENT,
            self::DEFAULT_TIMEOUT,
            self::MAX_RETRIES,
        );
    }
}

echo HttpClient::DEFAULT_TIMEOUT . PHP_EOL; // 30
echo (new HttpClient())->describe() . PHP_EOL;
```

### 정적 팩토리 메서드(`static`)

생성자는 항상 이름이 `__construct`로 고정되지만, `public static function`으로 **의미 있는 이름의 생성 메서드**를 만들면 객체 생성 의도가 훨씬 분명해집니다.

```php
<?php

declare(strict_types=1);

readonly class Email
{
    private function __construct(public string $value)
    {
    }

    public static function fromString(string $raw): self
    {
        $normalized = mb_strtolower(trim($raw), 'UTF-8');
        if (filter_var($normalized, FILTER_VALIDATE_EMAIL) === false) {
            throw new InvalidArgumentException("유효하지 않은 이메일: {$raw}");
        }
        return new self($normalized);
    }
}

$email = Email::fromString('  Dev@Example.COM ');
echo $email->value . PHP_EOL; // dev@example.com
```

`__construct()`를 `private`으로 숨기면 외부에서 검증 없이 `new Email('invalid')`를 호출하는 실수를 컴파일/런타임 차원에서 차단하고, 반드시 `Email::fromString()`을 통하도록 강제할 수 있습니다.

---

## 8.5 자주 쓰이는 매직 메서드

PHP 클래스에서 이중 밑줄(`__`)로 시작하는 메서드는 특정 상황에서 자동으로 호출되는 **매직 메서드(Magic Method)**입니다.

| 매직 메서드 | 호출 시점 |
| --- | --- |
| `__construct()` | `new ClassName(...)`으로 인스턴스 생성 시 |
| `__toString(): string` | 객체를 문자열로 변환할 때(`echo $obj`, `(string) $obj`) |
| `__invoke(...)` | 객체를 함수처럼 호출할 때(`$obj(...)`) |
| `__clone()` | `clone $obj`로 복제된 직후 |
| `__destruct()` | 객체 참조가 모두 사라져 메모리에서 해제될 때 |

```php
<?php

declare(strict_types=1);

readonly class Point implements Stringable
{
    public function __construct(
        public int $x,
        public int $y,
    ) {
    }

    public function __toString(): string
    {
        return "({$this->x}, {$this->y})";
    }
}

$p = new Point(3, 7);
echo "좌표: {$p}" . PHP_EOL; // 좌표: (3, 7)
```

> **참고**: PHP 8.0+에서 `__toString()` 메서드를 구현한 클래스는 자동으로 `Stringable` 인터페이스를 구현한 것으로 간주됩니다. 명시적으로 `implements Stringable`을 적어 두면 의도가 더욱 분명해집니다.

> **주의**: `__get()`, `__set()` 매직 메서드로 모든 프로퍼티를 동적으로 처리하면 IDE 자동 완성, 타입 검사, 정적 분석의 이점을 잃게 됩니다. 특별한 프레임워크 기반 코드가 아니라면 명시적 프로퍼티와 메서드를 사용하세요.

---

## 8.6 실전 예제: `DateRange` 값 객체

지금까지 배운 개념을 모두 모아 예약 기간이나 조회 기간을 안전하게 표현하는 `DateRange` 클래스를 만들어 보겠습니다.

```php
<?php

declare(strict_types=1);

readonly class DateRange
{
    public const int MAX_DAYS = 365;

    public function __construct(
        public DateTimeImmutable $start,
        public DateTimeImmutable $end,
    ) {
        if ($end < $start) {
            throw new InvalidArgumentException('종료일은 시작일보다 빠를 수 없습니다.');
        }

        $days = (int) $start->diff($end)->days;
        if ($days > self::MAX_DAYS) {
            throw new InvalidArgumentException(
                sprintf('조회 기간은 최대 %d일을 넘길 수 없습니다.', self::MAX_DAYS)
            );
        }
    }

    public static function fromStrings(string $start, string $end): self
    {
        return new self(
            new DateTimeImmutable($start),
            new DateTimeImmutable($end),
        );
    }

    public function days(): int
    {
        return (int) $this->start->diff($this->end)->days;
    }

    public function contains(DateTimeImmutable $date): bool
    {
        return $date >= $this->start && $date <= $this->end;
    }
}

$range = DateRange::fromStrings('2026-05-01', '2026-05-15');
echo "기간: {$range->days()}일" . PHP_EOL; // 기간: 14일
var_dump($range->contains(new DateTimeImmutable('2026-05-10'))); // bool(true)
```

---

## 요약

- 클래스는 데이터와 동작을 묶어 타입 안전성과 캡슐화를 제공합니다. `public`, `protected`, `private` 접근 제어자로 공개 범위를 최소화하세요.
- **생성자 프로퍼티 승격**(PHP 8.0+)을 사용하면 프로퍼티 선언·매개변수·대입의 반복 코드를 깔끔하게 줄일 수 있습니다.
- **`readonly` 프로퍼티/클래스**(PHP 8.1/8.2+)는 초기화 이후 상태 변경을 언어 차원에서 막아 안전한 불변 객체·DTO·값 객체를 만들기 좋습니다.
- PHP 8.3+에서는 클래스 상수에도 타입 선언(`public const int MAX_RETRIES = 3;`)을 붙일 수 있습니다.
- `private __construct()`와 정적 팩토리 메서드(`fromString()` 등)를 조합하면 유효하지 않은 객체 생성을 원천적으로 차단할 수 있습니다.

## 연습문제

1. **생성자 프로퍼티 승격**: `Product` 클래스를 만들고 `id`(int), `name`(string), `price`(int), `stock`(int, 기본값 0)을 생성자 프로퍼티 승격으로 정의하세요. 가격이 음수일 때 예외를 던지는 검증 로직을 추가하세요.
2. **불변 값 객체**: RGB 색상(`red`, `green`, `blue`, 각각 0~255)을 표현하는 `readonly class RgbColor`를 작성하고, 범위 검증과 `#RRGGBB` 형식의 문자열을 반환하는 `toHex(): string` 메서드를 구현하세요.
3. **정적 팩토리 메서드**: `RgbColor`에 `'#ff6600'` 같은 16진수 문자열을 받아 `RgbColor` 인스턴스를 생성하는 `public static function fromHex(string $hex): self` 메서드를 추가하세요.
4. **타입 있는 상수**: `Order` 클래스에 `public const string STATUS_PENDING`, `STATUS_PAID`, `STATUS_CANCELLED` 상수를 PHP 8.3 타입 상수로 정의하고, 상태 변경 메서드를 구현해 보세요.
5. **`__toString()`과 `clone`**: `Point` 클래스에 두 점 사이의 거리를 계산하는 `distanceTo(self $other): float` 메서드와 `"(x, y)"`를 반환하는 `__toString()` 메서드를 추가해 테스트하세요.

---

📖 [◀ 이전: 7장. 함수, 타입 선언과 클로저](ch07-함수타입선언과클로저.md) | [목차](00-목차.md) | [다음: 9장. 상속, 인터페이스와 트레이트(Trait) ▶](ch09-상속인터페이스와트레이트.md)
