# 3장. 변수, 기본 자료형과 strict_types

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 스크립트](ch02-개발환경설정과첫스크립트.md) | [목차](00-목차.md) | [다음: 4장. 연산자와 제어문(match 포함) ▶](ch04-연산자와제어문.md)

---

프로그래밍 언어의 신뢰성은 **데이터를 얼마나 명확하게 표현하고 검증하는가**에 달려 있습니다. 과거 PHP는 문자열 `"123"`과 정수 `123`을 지나치게 관대하게 섞어 쓰다가 예상치 못한 버그를 일으키는 일이 잦았습니다. 하지만 현대 PHP 8.3+는 강력한 타입 선언과 **`declare(strict_types=1);`**를 통해 이런 함정을 원천적으로 줄일 수 있습니다.

이 장에서는 변수와 상수, PHP의 기본 자료형, 타입 확인과 형 변환, 그리고 실무 코드 품질을 결정짓는 `strict_types=1`의 정확한 동작 원리를 살펴봅니다.

## 3.1 변수와 명명 규칙

PHP에서 모든 변수는 `$` 기호로 시작합니다. 변수를 따로 선언하지 않고 값을 대입하면 즉시 만들어지며, 변수 이름은 **대소문자를 구분**합니다.

```php
<?php

declare(strict_types=1);

$userName = '민수';
$userAge = 28;
$UserAge = 35; // $userAge와는 완전히 다른 변수입니다!

echo "이름: {$userName}" . PHP_EOL;
echo "나이 1: {$userAge}, 나이 2: {$UserAge}" . PHP_EOL;
```

```text
이름: 민수
나이 1: 28, 나이 2: 35
```

### 올바른 변수 이름 규칙

- `$` 바로 다음 문자는 영문자 또는 밑줄(`_`)이어야 합니다(`$1count`처럼 숫자로 시작할 수 없습니다).
- 이후에는 영문자, 숫자, 밑줄(`_`)을 사용할 수 있습니다.
- 현대 PHP 생태계(PSR 관례)에서는 변수와 메서드 이름에 **camelCase**(`$totalPrice`, `$isLoggedIn`)를 주로 사용합니다.
- `$this`는 객체 내부에서 현재 인스턴스를 가리키는 예약어이므로 일반 변수 이름으로 쓸 수 없습니다.

### 값 복사 vs 참조 대입

기본적으로 변수에 다른 변수를 대입하면 **값이 복사**됩니다. `&`를 붙이면 두 변수가 같은 메모리 공간을 가리키는 참조(Reference)가 되지만, 일반 코드에서는 흐름을 예측하기 어렵게 만드므로 특별한 이유가 없다면 사용하지 않는 것이 좋습니다.

```php
<?php

declare(strict_types=1);

$a = 10;
$b = $a; // 값 복사
$b = 20;

echo "a = {$a}, b = {$b}" . PHP_EOL; // a = 10, b = 20
```

## 3.2 상수(Constants)

실행 중에 바뀌지 않아야 하는 고정 값은 **상수**로 정의합니다. 상수는 변수와 달리 `$` 기호를 붙이지 않으며, 관례적으로 대문자와 밑줄(`UPPER_SNAKE_CASE`)을 사용합니다.

```php
<?php

declare(strict_types=1);

const APP_NAME = '메모 서비스';
const MAX_UPLOAD_MB = 10;
const TAX_RATE = 0.1;

// 런타임에 조건부로 정의해야 할 때는 define() 사용
define('BUILD_TIME', date('Y-m-d H:i:s'));

echo APP_NAME . ' (최대 업로드: ' . MAX_UPLOAD_MB . 'MB)' . PHP_EOL;
echo '빌드 시각: ' . BUILD_TIME . PHP_EOL;
```

`const`는 컴파일 시점에 평가되므로 표현식이 제한되지만 코드가 간결하고 네임스페이스 친화적입니다. 반면 `define()`은 `if`문 안이나 함수 호출 결과를 상수로 지정할 때 사용할 수 있습니다.

PHP는 환경 정보를 담은 **미리 정의된 상수**도 많이 제공합니다.

- `PHP_VERSION`: 현재 PHP 버전 문자열 (예: `'8.3.14'`)
- `PHP_INT_MAX` / `PHP_INT_MIN`: 정수형의 최댓값과 최솟값
- `PHP_EOL`: 현재 운영체제의 줄바꿈 문자
- `__FILE__`, `__DIR__`, `__LINE__`: 현재 파일 경로, 디렉터리 경로, 줄 번호를 나타내는 매직 상수

## 3.3 PHP의 기본 자료형

PHP의 자료형은 크게 **스칼라 타입(4종)**, **복합 타입(2종+)**, **특수 타입(2종)**으로 나뉩니다.

| 분류 | 자료형 | 설명 및 예시 |
| --- | --- | --- |
| 스칼라 | `bool` | 참/거짓 논리값 (`true`, `false`) |
| 스칼라 | `int` | 정수 (`42`, `-7`, `0`, `1_000_000`) |
| 스칼라 | `float` | 부동소수점 실수 (`3.14`, `-0.5`, `1.2e3`) |
| 스칼라 | `string` | 문자열 (`'hello'`, `"안녕하세요"`) |
| 복합 | `array` | 순서 있는 맵/리스트 (`[1, 2, 3]`, `['a' => 1]`) — 5장 |
| 복합 | `object` | 클래스 인스턴스 — 8장 |
| 특수 | `null` | "값이 없음"을 나타내는 유일한 값 (`null`) |
| 특수 | `resource` | 파일 핸들 등 외부 자원 참조 |

### 1. 불리언 (`bool`)

`true`와 `false` 두 가지 값만 가집니다. 대소문자를 구분하지 않지만 PSR-12 표준에 따라 항상 소문자로 작성합니다.

### 2. 정수 (`int`)와 숫자 구분자

PHP 7.4부터는 큰 숫자를 읽기 쉽게 밑줄(`_`)로 구분할 수 있습니다. 실행 시 밑줄은 무시됩니다.

```php
<?php

declare(strict_types=1);

$decimal = 1_000_000; // 10진수 100만
$hex = 0xFF;          // 16진수 255
$octal = 0o755;       // 8진수 493 (PHP 8.1+ 권장 표기)
$binary = 0b1010;     // 2진수 10

var_dump($decimal, $hex, $octal, $binary);
```

```text
int(1000000)
int(255)
int(493)
int(10)
```

### 3. 실수 (`float`)와 정밀도 주의사항

`float`은 IEEE 754 배정밀도 부동소수점을 사용하므로, 10진수 소수를 완벽하게 표현하지 못하는 경우가 있습니다. 따라서 **금액 계산이나 정밀한 비교에는 `float` 동등 비교(`==`)를 직접 쓰면 안 됩니다.**

```php
<?php

declare(strict_types=1);

$sum = 0.1 + 0.2;
var_dump($sum);
var_dump($sum === 0.3); // false! (0.30000000000000004)

// 올바른 실수 비교: 허용 오차(epsilon) 사용
$epsilon = 0.00001;
var_dump(abs($sum - 0.3) < $epsilon); // true
```

```text
float(0.30000000000000004)
bool(false)
bool(true)
```

> **참고**: 금융·결제 금액을 다룰 때는 원 단위를 정수(`int`, 예: `15000`)로 저장하거나 `bcmath` 확장 모듈의 임의 정밀도 함수를 사용하는 것이 안전합니다.

### 4. 문자열 (`string`)

작은따옴표(`'...'`)와 큰따옴표(`"..."`)의 차이는 **변수 보간과 이스케이프 시퀀스 해석 여부**입니다.

```php
<?php

declare(strict_types=1);

$lang = 'PHP';
echo '작은따옴표: {$lang}\n';
echo PHP_EOL;
echo "큰따옴표: {$lang}\n";
```

```text
작은따옴표: {$lang}\n
큰따옴표: PHP
```

문자열이 길거나 여러 줄일 때는 **Heredoc**(`<<<EOT`, 변수 보간 O)이나 **Nowdoc**(`<<<'EOT'`, 변수 보간 X) 문법을 사용하면 따옴표 이스케이프 없이 깔끔하게 작성할 수 있습니다. (문자열 처리 함수와 정규표현식은 6장에서 깊이 다룹니다.)

### 5. `null`

변수가 아무런 값도 가리키지 않음을 명시적으로 나타냅니다. `null` 타입은 오직 `null` 값 하나만 가질 수 있습니다. 존재하지 않는 변수를 읽으면 PHP 8에서는 `Warning: Undefined variable` 경고가 발생하며 `null`로 취급됩니다.

## 3.4 디버깅과 타입 확인 함수

값이 어떤 자료형인지 눈으로 확인하고 싶을 때 가장 자주 쓰는 함수는 `var_dump()`입니다.

```php
<?php

declare(strict_types=1);

$age = 30;
$price = 19.99;
$title = 'PHP 8.3 가이드';
$isActive = true;
$nickname = null;

var_dump($age, $price, $title, $isActive, $nickname);
echo 'get_debug_type: ' . get_debug_type($title) . PHP_EOL;
```

```text
int(30)
float(19.99)
string(16) "PHP 8.3 가이드"
bool(true)
NULL
get_debug_type: string
```

`string(16)`에서 길이가 16인 이유는 PHP의 `string` 길이가 글자 수가 아니라 **UTF-8 바이트 수** 기준이기 때문입니다. 한글 한 글자는 UTF-8에서 3바이트를 차지합니다.

조건문에서 타입을 검사할 때는 아래 내장 함수들을 사용합니다.

- `is_int()`, `is_float()`, `is_bool()`, `is_string()`, `is_array()`, `is_object()`, `is_null()`
- `is_numeric()`: 숫자 또는 숫자 형태의 문자열(`'42'`, `'3.14'`)인지 확인
- `isset($var)`: 변수가 정의되어 있고 **`null`이 아닌지** 확인
- `empty($var)`: 변수가 없거나 `false`, `0`, `0.0`, `'0'`, `''`, `null`, `[]` 같은 "비어 있는 값"인지 확인
- `get_debug_type($var)` (PHP 8.0+): `gettype()`보다 훨씬 정확한 타입 이름(클래스명 포함)을 반환

## 3.5 형 변환(Type Casting)과 Truthy/Falsy 규칙

필요에 따라 값을 명시적으로 다른 타입으로 변환할 수 있습니다.

```php
<?php

declare(strict_types=1);

$rawAge = '25';
$age = (int) $rawAge;       // int(25)
$ratio = (float) '3.14';    // float(3.14)
$text = (string) 100;       // string("100")
$flag = (bool) 1;           // bool(true)

var_dump($age, $ratio, $text, $flag);
```

조건식에서 값이 불리언으로 평가될 때 **거짓(Falsy)**으로 취급되는 값은 정해져 있습니다. 이 목록 외의 거의 모든 값은 **참(Truthy)**입니다.

| Falsy로 평가되는 값 | 주의할 Truthy 값 |
| --- | --- |
| `false` | `'false'` (비어 있지 않은 문자열!) |
| `0`, `-0` | `-1` (0이 아닌 모든 숫자) |
| `0.0`, `-0.0` | `'0.0'` (문자열 `'0'`만 Falsy!) |
| `''` (빈 문자열), `'0'` | `' '` (공백이 하나라도 있는 문자열) |
| `[]` (빈 배열) | `[0]`, `[false]` (원소가 있는 배열) |
| `null` | 모든 객체 인스턴스 |

> **참고**: PHP에서 문자열 `'0'`은 Falsy지만 `'false'`와 `' '`는 Truthy입니다. 이 특성 때문에 조건식에서는 가능하면 명시적인 비교(`===`, `!==`, `count($arr) === 0`)를 쓰는 것이 훨씬 안전합니다.

## 3.6 `declare(strict_types=1);` 완전 이해하기

이 장에서 가장 중요한 주제입니다. PHP는 기본적으로 **약한 타입(Coercive Mode)**으로 동작합니다. 이 모드에서는 함수가 `int`를 요구해도 문자열 `'42'`나 실수 `3.9`를 넘기면 PHP가 조용히 `42`와 `3`으로 바꿔 버립니다.

```php
<?php

// strict_types=1이 없을 때 (약한 타입 모드)
function add(int $a, int $b): int
{
    return $a + $b;
}

echo add(10, '20') . PHP_EOL;   // 30 (문자열을 정수로 암묵적 변환!)
echo add(1.9, 2.8) . PHP_EOL;   // 3  (소수점을 조용히 버림!)
```

이런 암묵적 변환은 개발자가 타입 실수를 했을 때 에러를 숨기고 엉뚱한 계산 결과를 만들어 냅니다. 이제 파일 최상단에 **`declare(strict_types=1);`**를 추가해 봅시다.

```php
<?php

declare(strict_types=1);

function add(int $a, int $b): int
{
    return $a + $b;
}

echo add(10, 20) . PHP_EOL;   // 30 (정상)
echo add(10, '20') . PHP_EOL; // TypeError 발생!
```

실행 결과:

```text
30
Fatal error: Uncaught TypeError: add(): Argument #2 ($b) must be of type int, string given ...
```

실수를 실행 시점에 즉시 **명확한 `TypeError`**로 잡아낼 수 있습니다!

### `strict_types=1`의 꼭 알아야 할 규칙 3가지

1. **파일 단위로 적용됩니다**: 프로젝트 전체가 아니라, **`declare(strict_types=1);`을 선언한 파일 안에서 일어나는 함수 호출과 반환**에 적용됩니다. 그래서 모든 새 PHP 파일 상단에 빠짐없이 적어 두는 습관이 중요합니다.
2. **예외는 `int` → `float` 허용뿐입니다**: 엄격 모드에서도 `float` 매개변수에 `int` 값을 넘기는 것(예: `calcArea(5)` → `5.0`)은 데이터 손실이 없으므로 유일하게 허용됩니다. 반대로 `int` 매개변수에 `float`을 넘기면 `TypeError`가 발생합니다.
3. **외부 입력은 경계에서 명시적으로 변환합니다**: `$_GET`, `$_POST`, CLI `$argv`, JSON 파일에서 들어오는 값은 대부분 문자열입니다. 엄격 모드에서는 코드를 지저분하게 만드는 것이 아니라, 입력을 받는 경계에서 `(int)`나 검증 함수로 명확하게 변환한 뒤 내부 비즈니스 로직에 안전한 타입만 전달하게 됩니다.

### 널러블 타입(`?`)과 유니언 타입(`|`) 맛보기

PHP 8에서는 변수·매개변수·반환값에 훨씬 표현력 있는 타입을 붙일 수 있습니다. (자세한 내용은 7장과 8장에서 다룹니다.)

```php
<?php

declare(strict_types=1);

// ?string은 "string 또는 null"을 의미합니다.
function greet(?string $name): string
{
    if ($name === null || $name === '') {
        return '안녕하세요, 손님!';
    }

    return "안녕하세요, {$name}님!";
}

// int|float은 "int 또는 float"을 의미하는 유니언 타입입니다.
function doubleValue(int|float $number): int|float
{
    return $number * 2;
}

echo greet(null) . PHP_EOL;
echo greet('하늘') . PHP_EOL;
echo doubleValue(7) . PHP_EOL;
echo doubleValue(2.5) . PHP_EOL;
```

```text
안녕하세요, 손님!
안녕하세요, 하늘님!
14
5
```

## 요약

- PHP 변수는 `$`로 시작하고 대소문자를 구분하며, 상수는 `const` 또는 `define()`으로 선언하고 `$` 없이 대문자로 작성합니다.
- 기본 자료형은 스칼라(`bool`, `int`, `float`, `string`), 복합(`array`, `object`), 특수(`null`, `resource`)로 구성됩니다.
- `float` 연산은 부동소수점 오차가 생길 수 있으므로 `===` 직접 비교를 피하고, 허용 오차(epsilon)나 정수/BCMath를 사용합니다.
- `var_dump()`와 `get_debug_type()`으로 값과 타입을 확인하고, 문자열의 `strlen()`/`var_dump()` 길이는 글자 수가 아닌 **UTF-8 바이트 수**임을 기억하세요.
- `declare(strict_types=1);`는 파일 단위로 적용되며 암묵적 형 변환을 막아 타입 버그를 즉시 `TypeError`로 드러냅니다. 단, `int` 값을 `float` 위치에 전달하는 것만 예외로 허용됩니다.

## 연습문제

1. **타입 확인**: 다음 값들을 변수에 담아 `var_dump()`로 출력하고, 각각의 자료형과 `(bool)` 변환 결과를 예상해 본 뒤 실제 결과와 비교해 보세요: `0`, `'0'`, `'false'`, `''`, `' '`, `[]`, `null`.
2. **부동소수점 실험**: `0.1 + 0.7`의 결과를 `var_dump()`로 확인하고, `(int) ((0.1 + 0.7) * 10)`이 기대와 다른 이유를 생각해 보세요.
3. **strict_types 실습**: `strict_types=1`이 선언된 파일에서 `function multiply(int $a, int $b): int`를 정의한 뒤, `multiply(3, '4')`와 `multiply(3, 4.0)`을 각각 호출해 어떤 오류가 발생하는지 확인하고, 외부 입력을 `(int)`로 안전하게 변환해 호출하도록 고쳐 보세요.
4. **예외 규칙 확인**: `function square(float $x): float`에 정수 `5`를 전달했을 때 `strict_types=1` 모드에서도 오류가 나지 않는지 직접 테스트하고, 그 이유를 정리해 보세요.
5. **널러블 함수 작성**: `function formatPrice(?int $price): string` 함수를 작성하세요. `$price`가 `null`이면 `'가격 미정'`을 반환하고, 정수가 들어오면 `number_format($price) . '원'` 형태로 반환하도록 구현해 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 스크립트](ch02-개발환경설정과첫스크립트.md) | [목차](00-목차.md) | [다음: 4장. 연산자와 제어문(match 포함) ▶](ch04-연산자와제어문.md)
