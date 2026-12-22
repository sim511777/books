# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: REST JSON API 메모 서버](ch18-실전프로젝트RESTAPI.md) | [목차](00-목차.md)

---

이 부록은 PHP 8.3+ 개발 과정에서 자주 찾아보게 되는 핵심 문법 치트시트, 필수 배열·문자열 함수 요약, PHP-FIG PSR 표준 목록, 그리고 학습과 실무에 도움이 되는 공식 참고 자료를 한곳에 정리한 빠른 참조 가이드입니다.

---

## A. PHP 8 핵심 문법 치트시트

### A.1 기본 선언과 타입 시스템

```php
<?php

declare(strict_types=1);

// PHP 8.3 타입 지정 클래스 상수
final class AppConfig
{
    public const string VERSION = '1.0.0';
    public const int MAX_RETRY = 3;
}

// readonly 클래스 + 생성자 프로퍼티 승격
final readonly class UserDto
{
    public function __construct(
        public int $id,
        public string $name,
        public string|null $email = null, // ?string 과 동일
    ) {}
}

// Backed Enum
enum Role: string
{
    case Admin = 'admin';
    case Member = 'member';
    case Guest = 'guest';

    public function label(): string
    {
        return match ($this) {
            self::Admin => '관리자',
            self::Member => '회원',
            self::Guest => '게스트',
        };
    }
}
```

### A.2 PHP 8.0 ~ 8.3 주요 문법 한눈에 보기

| 기능 | 도입 버전 | 예시 |
| :--- | :--- | :--- |
| 명명된 인자(Named Arguments) | 8.0 | `htmlspecialchars(string: $s, encoding: 'UTF-8')` |
| `match` 표현식(엄격 비교 `===`) | 8.0 | `match ($code) { 200 => 'OK', default => 'ERR' }` |
| Nullsafe 연산자 | 8.0 | `$user?->profile?->city` |
| 생성자 프로퍼티 승격 | 8.0 | `public function __construct(public string $name) {}` |
| Union 타입 | 8.0 | `int\|float\|string` |
| 속성(Attributes) | 8.0 | `#[DataProvider('cases')]` |
| 열거형(`enum`) | 8.1 | `enum Status: string { case Open = 'open'; }` |
| `readonly` 프로퍼티 | 8.1 | `public readonly int $id;` |
| 일급 호출 가능 문법 | 8.1 | `$fn = strlen(...);` |
| `readonly` 클래스 | 8.2 | `final readonly class Point {}` |
| DNF 타입 | 8.2 | `(Countable&Traversable)\|null` |
| `true` / `false` / `null` 독립 타입 | 8.2 | `public function ok(): true` |
| 타입 지정 클래스 상수 | 8.3 | `public const string ENV = 'prod';` |
| `#[Override]` 속성 | 8.3 | 자식 메서드 오버라이드 명시 검증 |
| `json_validate()` | 8.3 | JSON 문자열 유효성만 빠르게 검사 |
| 동적 클래스 상수 조회 | 8.3 | `AppConfig::{$constName}` |

### A.3 자주 쓰는 연산자

| 연산자 | 이름 | 동작 요약 |
| :--- | :--- | :--- |
| `===` / `!==` | 엄격 비교 | 값과 타입을 모두 비교 (기본 권장) |
| `<=>` | 우주선(Spaceship) | 왼쪽이 작으면 `-1`, 같으면 `0`, 크면 `1` |
| `??` | Null 병합 | 왼쪽이 정의되지 않았거나 `null`이면 오른쪽 반환 |
| `??=` | Null 병합 할당 | 변수가 `null`이거나 미정의일 때만 할당 |
| `?->` | Nullsafe | 왼쪽이 `null`이면 뒤를 평가하지 않고 `null` 반환 |
| `...` | 스프레드/가변 인자 | 배열 언패킹(`[...$a, ...$b]`) 또는 가변 파라미터 |

---

## B. 자주 쓰는 배열 함수 요약

| 함수 | 역할 | 예시 / 비고 |
| :--- | :--- | :--- |
| `count($arr)` | 원소 개수 반환 | `count([1, 2, 3]) === 3` |
| `in_array($val, $arr, true)` | 값 존재 여부 확인 | **항상 세 번째 인자 `true` 지정 권장** |
| `array_key_exists($k, $arr)` | 키 존재 여부 확인 | 값이 `null`이어도 `true` 반환 |
| `array_map($fn, $arr)` | 각 원소를 변환한 새 배열 | 키 보존(단일 배열 기준) |
| `array_filter($arr, $fn)` | 조건을 만족하는 원소만 필터 | 반환 후 연속 인덱스가 필요하면 `array_values()` |
| `array_reduce($arr, $fn, $init)` | 단일 값으로 누적 축약 | 합계, 그룹핑 등 |
| `array_values($arr)` | 키를 `0, 1, 2...`로 재정렬 | JSON 배열(`[]`) 직렬화 보장 시 유용 |
| `array_keys($arr)` | 모든 키를 배열로 반환 | 키 목록 추출 |
| `array_merge($a, $b)` | 배열 병합 | 문자열 키는 덮어쓰고, 숫자 키는 이어 붙임 |
| `array_column($rows, 'id')` | 2차원 배열에서 특정 열 추출 | 세 번째 인자로 인덱스 키 지정 가능 |
| `array_unique($arr)` | 중복 값 제거 | 키가 유지되므로 필요시 `array_values()` |
| `usort($arr, $cmp)` | 사용자 정의 정렬(제자리) | 우주선 연산자 `<=>`와 함께 자주 사용 |
| `ksort($arr)` / `asort($arr)` | 키 / 값 기준 오름차순 정렬 | 연관 배열 키 유지 |
| `array_is_list($arr)` | `0..n-1` 연속 리스트 여부 확인 | PHP 8.1+ |

---

## C. 자주 쓰는 문자열·다바이트(UTF-8) 함수 요약

한글처럼 멀티바이트 문자를 다룰 때는 반드시 **`mb_*` 함수**를 사용해야 문자 길이나 위치가 깨지지 않습니다.

| 함수 | 역할 | 비고 |
| :--- | :--- | :--- |
| `strlen($s)` / `mb_strlen($s)` | 바이트 수 / **문자 수** | 한글 `'가나다'`: `strlen`은 9, `mb_strlen`은 3 |
| `mb_substr($s, $start, $len)` | 문자 기준 부분 문자열 | 한글 자르기 필수 |
| `str_contains($s, $needle)` | 포함 여부 확인 (`bool`) | PHP 8.0+ |
| `str_starts_with($s, $prefix)` | 접두사 일치 여부 (`bool`) | PHP 8.0+ |
| `str_ends_with($s, $suffix)` | 접미사 일치 여부 (`bool`) | PHP 8.0+ |
| `trim($s)` / `ltrim` / `rtrim` | 앞뒤 공백(또는 지정 문자) 제거 | 사용자 입력 정규화 |
| `str_replace($from, $to, $s)` | 문자열 치환 | 배열로 여러 치환 한 번에 가능 |
| `explode($sep, $s)` / `implode($sep, $arr)` | 문자열 분할 / 배열 결합 | CSV, 태그 파싱 |
| `mb_strtolower($s)` / `mb_strtoupper($s)` | 유니코드 소문자 / 대문자 변환 | 영문 전용이면 `strtolower()` |
| `sprintf($fmt, ...$args)` | 형식화 문자열 생성 | 로그, SQL이 아닌 일반 메시지 포맷 |
| `htmlspecialchars($s, ENT_QUOTES \| ENT_SUBSTITUTE, 'UTF-8')` | HTML 출력 이스케이프 | XSS 방어의 기본 |
| `json_encode($v, JSON_UNESCAPED_UNICODE \| JSON_THROW_ON_ERROR)` | JSON 직렬화 | API 응답 기본 플래그 |
| `json_decode($s, true, 512, JSON_THROW_ON_ERROR)` | JSON 역직렬화 | 연관 배열 반환 |
| `json_validate($s)` | JSON 문법 유효성 검사 | PHP 8.3+ (메모리 절약) |

---

## D. 주요 PSR 표준 정리

**PSR(PHP Standards Recommendations)**은 PHP-FIG(Framework Interop Group)가 제정하는 상호운용성 표준입니다.

| 표준 | 제목 | 핵심 내용 |
| :--- | :--- | :--- |
| **PSR-1** | Basic Coding Standard | 파일 인코딩(UTF-8 without BOM), 클래스명 StudlyCaps, 메서드명 camelCase |
| **PSR-3** | Logger Interface | `Psr\Log\LoggerInterface` (`debug`, `info`, `warning`, `error` 등 8단계 로그 레벨) |
| **PSR-4** | Autoloading Standard | 네임스페이스 접두사와 디렉터리 경로 매핑 규칙 (Composer 표준) |
| **PSR-6 / PSR-16** | Caching Interface / Simple Cache | 캐시 백엔드 교체 가능 인터페이스 |
| **PSR-7** | HTTP Message Interface | 불변(Immutable) `RequestInterface`, `ResponseInterface`, `StreamInterface` |
| **PSR-11** | Container Interface | 의존성 주입 컨테이너 표준 (`get()`, `has()`) |
| **PSR-12** | Extended Coding Style | 들여쓰기 4칸, 중괄호 위치, `declare(strict_types=1)` 등 세부 스타일 |
| **PSR-15** | HTTP Server Request Handlers | 미들웨어(`MiddlewareInterface`) 및 요청 핸들러 표준 |
| **PSR-17 / PSR-18** | HTTP Factories / HTTP Client | PSR-7 객체 팩토리 및 HTTP 클라이언트 표준 |
| **PSR-20** | Clock | 테스트 가능한 현재 시각 추상화(`ClockInterface::now()`) |

> **참고**: PSR-12 이후의 최신 코딩 스타일은 **PER Coding Style 2.0**(PHP Evolving Recommendation)으로 발전해 PHP 8.x 문법(열거형, 속성, `match`, 생성자 승격 등)의 포맷 규칙까지 포괄합니다.

---

## E. 오류·예외 계층 및 HTTP 상태 코드 빠른 참조

### E.1 PHP 기본 예외(`Throwable`) 계층

| 클래스 | 용도 |
| :--- | :--- |
| `Error` | PHP 엔진 수준의 심각한 오류 (`TypeError`, `ValueError`, `DivisionByZeroError`, `ParseError`) |
| `Exception` | 애플리케이션 수준 예외의 최상위 클래스 |
| `InvalidArgumentException` | 잘못된 인자 타입·범위가 전달되었을 때 |
| `LogicException` | 프로그램 논리 오류 (코드 수정으로 예방 가능) |
| `RuntimeException` | 실행 중 발생하는 외부 환경·상태 오류 |
| `PDOException` | PDO 데이터베이스 연결/쿼리 실패 |
| `JsonException` | `JSON_THROW_ON_ERROR` 사용 시 인코딩/디코딩 실패 |

### E.2 API 개발에서 자주 쓰는 HTTP 상태 코드

| 코드 | 이름 | 사용 상황 |
| :--- | :--- | :--- |
| `200` | OK | 일반 조회·수정 성공 |
| `201` | Created | 리소스 생성 성공 (`POST`, `Location` 헤더 권장) |
| `204` | No Content | 삭제 성공 등 응답 본문이 없을 때 |
| `400` | Bad Request | 잘못된 JSON, 필수 파라미터 누락 |
| `401` | Unauthorized | 인증되지 않은 요청(토큰 누락/만료) |
| `403` | Forbidden | 인증은 되었으나 접근 권한 없음, CSRF 검증 실패 |
| `404` | Not Found | 요청한 경로 또는 리소스 없음 |
| `405` | Method Not Allowed | 경로는 존재하나 허용되지 않은 HTTP 메서드 |
| `409` | Conflict | 중복 이메일 등 리소스 상태 충돌 |
| `422` | Unprocessable Content | 문법은 맞지만 도메인 유효성 검사 실패 |
| `429` | Too Many Requests | 요청 횟수 제한(Rate Limit) 초과 |
| `500` | Internal Server Error | 처리되지 않은 서버 내부 예외 |

### E.3 주요 슈퍼글로벌(Superglobals)

| 변수 | 내용 | 보안 유의사항 |
| :--- | :--- | :--- |
| `$_GET` | URL 쿼리 스트링 파라미터 | 신뢰 불가, 검증·이스케이프 필수 |
| `$_POST` | 폼 전송 본문 데이터 | CSRF 토큰 검증 및 타입 확인 |
| `$_FILES` | 업로드된 파일 메타데이터 | 원본 파일명·MIME 불신, `finfo`로 재검사 |
| `$_COOKIE` | 클라이언트가 보낸 쿠키 | `HttpOnly`, `Secure`, `SameSite` 설정 |
| `$_SESSION` | 서버 측 세션 저장소 | 로그인 시 `session_regenerate_id(true)` |
| `$_SERVER` | 요청 헤더, 메서드, 경로, 서버 환경 | `HTTP_*` 값은 클라이언트가 조작 가능 |
| `$_ENV` | 환경 변수 | DB 비밀번호·API 키 등 시크릿 관리 |

---

## F. 자주 사용하는 CLI / Composer 명령어

```bash
# PHP 버전 및 설치된 확장 확인
php -v
php -m

# 문법 오류만 빠르게 검사
php -l src/Example.php

# 내장 개발 서버 실행
php -S 127.0.0.1:8080 -t public

# 대화형 셸 실행
php -a

# Composer 자주 쓰는 명령어
composer init
composer require vendor/package
composer require --dev phpunit/phpunit phpstan/phpstan
composer dump-autoload -o
composer outdated
composer audit
```

### F.1 자주 쓰는 `php.ini` 개발 vs 운영 설정

| 설정 | 개발 환경 | 운영 환경 |
| :--- | :--- | :--- |
| `error_reporting` | `E_ALL` | `E_ALL` |
| `display_errors` | `On` | `Off` |
| `log_errors` | `On` | `On` |
| `expose_php` | `On` 또는 `Off` | `Off` |
| `opcache.enable` | `1` | `1` |
| `opcache.validate_timestamps` | `1` | `0` (배포 시 리로드) |

---

## G. 공식 문서 및 참고 자료

- **PHP 공식 매뉴얼(한국어/영어)**: `https://www.php.net/manual/en/`
- **PHP 마이그레이션 가이드(8.3 변경 사항)**: `https://www.php.net/manual/en/migration83.php`
- **PHP The Right Way**: `https://phptherightway.com/`
- **Composer 공식 문서**: `https://getcomposer.org/doc/`
- **PHP-FIG (PSR 및 PER 표준)**: `https://www.php-fig.org/`
- **PHPUnit 문서**: `https://docs.phpunit.de/`
- **PHPStan 문서**: `https://phpstan.org/user-guide/getting-started`
- **OWASP Cheat Sheet Series (웹 보안)**: `https://cheatsheetseries.owasp.org/`

---

## 요약

- PHP 8.3 환경에서는 `declare(strict_types=1)`, `readonly` 클래스, 열거형(`enum`), `match`, 타입 지정 클래스 상수, `json_validate()` 등을 적극 활용해 타입 안전성과 가독성을 높일 수 있습니다.
- 배열 검색(`in_array`)은 엄격 모드(`true`)를, 한글 문자열 처리는 `mb_*` 함수를, JSON 처리에는 `JSON_THROW_ON_ERROR`를 기본 습관으로 삼습니다.
- PSR-4 오토로딩, PSR-12/PER 코딩 스타일, PSR-7/11/15/18 인터페이스를 익혀 두면 프레임워크와 라이브러리를 자유롭게 넘나들 수 있습니다.

---

## 연습문제

1. **치트시트 활용**: `readonly` 클래스와 Backed Enum(`Priority: Low|Medium|High`)을 조합해 작업(Task) DTO를 작성하고, `match`로 우선순위별 한글 라벨을 반환해 보세요.
2. **배열 함수 조합**: 사용자 목록 배열에서 활성(`active === true`) 사용자만 `array_filter()`로 추리고, `array_column()`으로 이름만 추출해 쉼표로 결합(`implode`)해 보세요.
3. **다바이트 문자열 처리**: 한글 제목이 20자를 넘으면 `mb_substr()`로 20자까지 자르고 `...`을 붙이는 `truncateTitle(string $title, int $maxLength = 20): string` 함수를 작성해 보세요.
4. **JSON 검증**: `json_validate()`로 입력 문자열의 유효성을 먼저 확인한 뒤에만 `json_decode()`를 호출하는 안전한 헬퍼 함수를 작성해 보세요.
5. **보안 점검**: 현재 작성 중인 프로젝트에서 `composer audit`을 실행해 의존성 패키지의 알려진 보안 취약점이 있는지 점검하는 절차를 정리해 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: REST JSON API 메모 서버](ch18-실전프로젝트RESTAPI.md) | [목차](00-목차.md)
