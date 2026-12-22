# 12장. 네임스페이스, PSR-4와 Composer

📖 [◀ 이전: 11장. 예외 처리와 에러 모델](ch11-예외처리와에러모델.md) | [목차](00-목차.md) | [다음: 13장. 파일 입출력, JSON과 날짜(DateTimeImmutable) ▶](ch13-파일JSON과날짜.md)

---

프로젝트가 커지면 수십, 수백 개의 클래스와 외부 라이브러리가 한 공간에 모이게 됩니다. 이때 서로 다른 두 곳에서 똑같이 `Logger`나 `Client`, `User`라는 이름을 정의하면 이름 충돌로 프로그램이 멈춥니다. 또한 매 파일마다 수십 줄씩 `require_once`를 적는 방식은 유지보수가 불가능합니다.

현대 PHP 생태계는 이 두 문제를 **네임스페이스(Namespace)**, **PSR-4 오토로딩 표준**, 그리고 패키지 관리자 **Composer**의 조합으로 해결합니다. 이 장을 마치면 실무 표준에 맞는 디렉터리 구조를 스스로 설계하고 외부 패키지를 안전하게 관리할 수 있게 됩니다.

---

## 12.1 네임스페이스(`namespace`) 기초

네임스페이스는 클래스, 인터페이스, 트레이트, 열거형, 함수, 상수를 논리적 그룹으로 묶어 주는 **가상 디렉터리**입니다. 파일 시스템에서 같은 이름의 파일이 서로 다른 폴더에 공존할 수 있듯, 같은 이름의 클래스도 서로 다른 네임스페이스에 안전하게 공존할 수 있습니다.

```php
<?php

declare(strict_types=1);

namespace App\Service;

final class UserService
{
    public function greeting(string $name): string
    {
        return "{$name}님, 환영합니다.";
    }
}
```

주의할 규칙은 다음과 같습니다.

- `namespace` 선언은 파일에서 `declare(strict_types=1);` 다음, **가장 첫 번째 문장**이어야 합니다.
- 실무에서는 한 파일에 하나의 네임스페이스와 하나의 클래스만 두는 것이 원칙입니다.
- 계층 구분자는 역슬래시(`\`)입니다. (예: `App\Domain\Order\OrderService`)

---

## 12.2 `use` 가져오기와 이름 해석 규칙

매번 `\App\Service\UserService`처럼 긴 전체 이름을 적는 것은 번거롭습니다. `use` 구문을 사용하면 짧은 이름으로 가져올 수 있으며, 이름이 겹칠 때는 `as`로 별칭을 부여합니다.

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use App\Service\UserService;
use App\Model\{User, Role}; // 그룹 use
use External\Analytics\User as AnalyticsUser; // 별칭 지정
use function App\Support\slugify;
use const App\Config\APP_NAME;

final readonly class HomeController
{
    public function __construct(
        private UserService $userService,
    ) {
    }

    public function welcome(User $user, Role $role): string
    {
        $slug = slugify($user->name);
        $analytics = new AnalyticsUser($user->id);

        return sprintf(
            '[%s] %s (%s, %s, #%d)',
            APP_NAME,
            $this->userService->greeting($user->name),
            $role->name,
            $slug,
            $analytics->id,
        );
    }
}
```

### 이름 해석의 3가지 방식

| 표기 | 예시 | 해석 방식 |
| --- | --- | --- |
| 수식되지 않은 이름 (Unqualified) | `DateTimeImmutable` | 현재 네임스페이스 내부(`App\Controller\DateTimeImmutable`)에서 찾음 |
| 부분 수식 이름 (Qualified) | `Service\UserService` | 현재 네임스페이스 아래(`App\Controller\Service\UserService`)에서 찾음 |
| 완전 수식 이름 (Fully Qualified) | `\DateTimeImmutable` | 전역 루트(`\`)부터 절대 경로로 찾음 |

> **참고**: 네임스페이스 안에서 `RuntimeException`이나 `DateTimeImmutable` 같은 PHP 내장 클래스를 사용할 때는 **`use RuntimeException;`으로 가져오거나 `\RuntimeException`처럼 앞에 역슬래시를 붙여야** 합니다. 그렇지 않으면 현재 네임스페이스 안에 해당 클래스가 없다고 에러가 납니다. 반면 전역 함수(`strlen`, `count`)는 현재 네임스페이스에 없으면 자동으로 전역으로 폴백되지만, 명시적으로 `\strlen()` 또는 `use function strlen;`을 쓰는 코드도 성능과 가독성 면에서 선호됩니다.

### `::class` 매직 상수

클래스 이름 뒤에 `::class`를 붙이면 완전 수식 클래스 이름(FQCN) 문자열을 얻을 수 있습니다. 리팩터링과 정적 분석 도구(PHPStan)에 안전하므로 클래스 이름을 문자열로 직접 적는 것보다 항상 권장됩니다.

```php
<?php

declare(strict_types=1);

namespace App\Example;

use App\Service\UserService;

echo UserService::class . PHP_EOL; // App\Service\UserService
```

---

## 12.3 오토로딩의 원리와 PSR-4 표준

수동으로 `require_once`를 나열하는 대신, PHP의 `spl_autoload_register()` 함수를 이용하면 **클래스가 실제로 처음 사용되는 순간** 필요한 파일을 자동으로 `require`할 수 있습니다.

**PSR-4(PHP Standards Recommendation 4)**는 "네임스페이스 이름을 파일 시스템 경로로 어떻게 매핑할지"에 대한 업계 표준 규약입니다.

규칙은 아주 단순합니다.

1. 네임스페이스 접두사(Prefix)와 기준 디렉터리(Base Directory)를 1:1로 매핑합니다. (예: `App\` → `src/`)
2. 나머지 하위 네임스페이스의 역슬래시(`\`)를 디렉터리 구분자(`/`)로 바꿉니다.
3. 끝에 `.php` 확장자를 붙입니다.

![Composer PSR-4 오토로딩](images/ch12-psr4-autoload.svg)

예를 들어 `"App\\": "src/"`로 매핑되어 있다면 다음과 같이 변환됩니다.

| 완전 수식 클래스 이름 (FQCN) | 실제 파일 경로 |
| --- | --- |
| `App\Service\UserService` | `src/Service/UserService.php` |
| `App\Domain\Order\OrderItem` | `src/Domain/Order/OrderItem.php` |
| `App\Http\Response` | `src/Http/Response.php` |

> **참고**: Windows는 파일 이름 대소문자를 구분하지 않지만, **운영 서버(Linux)는 대소문자를 엄격하게 구분**합니다. `App\Service\UserService`를 `src/service/userservice.php`로 저장하면 로컬에서는 동작하더라도 배포 시 즉시 `Class not found` 오류가 발생하므로, 디렉터리명과 파일명을 클래스명과 정확히 일치시키세요.

### PSR-4 동작을 직접 확인하는 최소 예제

Composer 내부가 어떻게 동작하는지 이해하기 위해 아주 간단한 오토로더를 작성해 볼 수 있습니다. (실무에서는 직접 작성하지 않고 Composer가 생성한 `vendor/autoload.php`를 사용합니다.)

```php
<?php

declare(strict_types=1);

spl_autoload_register(static function (string $class): void {
    $prefix = 'App\\';
    $baseDir = __DIR__ . '/src/';

    if (!str_starts_with($class, $prefix)) {
        return;
    }

    $relativeClass = substr($class, strlen($prefix));
    $file = $baseDir . str_replace('\\', DIRECTORY_SEPARATOR, $relativeClass) . '.php';

    if (is_file($file)) {
        require $file;
    }
});
```

---

## 12.4 Composer 시작하기와 `composer.json`

**Composer**는 PHP의 공식 표준 의존성 관리 도구이자 오토로더 생성기입니다. Node.js의 npm, Python의 pip/uv, Rust의 Cargo와 같은 역할을 합니다.

새 프로젝트 폴더에서 다음 명령어로 초기화합니다.

```bash
composer init
```

실무에서 자주 보는 `composer.json`의 전형적인 구조는 다음과 같습니다.

```json
{
    "name": "acme/memo-api",
    "description": "PHP 8.3 REST API 메모 서버",
    "type": "project",
    "require": {
        "php": "^8.3",
        "monolog/monolog": "^3.7"
    },
    "require-dev": {
        "phpunit/phpunit": "^11.0",
        "phpstan/phpstan": "^1.12"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "Tests\\": "tests/"
        }
    },
    "scripts": {
        "test": "phpunit",
        "analyse": "phpstan analyse src tests"
    }
}
```

각 필드의 역할은 다음과 같습니다.

- **`require`**: 운영 환경에서도 반드시 필요한 PHP 버전과 런타임 라이브러리
- **`require-dev`**: 개발·테스트 시에만 필요한 도구 (PHPUnit, PHPStan 등)
- **`autoload`**: PSR-4 매핑 정의 (`App\` → `src/`)
- **`autoload-dev`**: 테스트 코드 전용 PSR-4 매핑 (`Tests\` → `tests/`)
- **`scripts`**: `composer test`, `composer analyse`처럼 자주 쓰는 명령어 단축 정의

### 진입점 파일에서 단 한 번 `vendor/autoload.php` 로드하기

Composer 설정을 마친 뒤에는 프로젝트 진입점(예: `public/index.php` 또는 CLI 스크립트) 최상단에 단 한 줄만 추가하면 됩니다.

```php
<?php

declare(strict_types=1);

require __DIR__ . '/../vendor/autoload.php';

use App\Service\UserService;

$service = new UserService();
echo $service->greeting('홍길동') . PHP_EOL;
```

---

## 12.5 핵심 Composer 명령어와 버전 제약

실무에서 매일 사용하는 명령어를 표로 정리했습니다.

| 명령어 | 역할 |
| --- | --- |
| `composer require vendor/pkg` | 운영 의존성 추가 및 설치 (`composer.json` + `composer.lock` 갱신) |
| `composer require --dev vendor/pkg` | 개발/테스트 전용 의존성 추가 |
| `composer remove vendor/pkg` | 패키지 제거 |
| `composer install` | **`composer.lock`에 고정된 정확한 버전**으로 설치 (CI·배포 시 사용) |
| `composer update` | `composer.json` 범위 내에서 최신 버전으로 갱신하고 `composer.lock` 업데이트 |
| `composer dump-autoload` | `autoload` 규칙 변경 후 오토로더 재생성 (`-o` 옵션으로 프로덕션 최적화) |

### 버전 제약 표기법 (시맨틱 버저닝)

- **`^3.7`**: `>=3.7.0 <4.0.0` (호환성을 깨지 않는 메이저 버전 내 최신 업데이트 허용, 가장 흔함)
- **`~3.7.2`**: `>=3.7.2 <3.8.0` (마지막 자리 패치 업데이트만 허용)
- **`3.7.2`**: 정확히 `3.7.2` 버전만 고정

> **참고**: `composer.lock` 파일은 **반드시 Git에 커밋**하세요. 그래야 팀원 모두가, 그리고 운영 서버가 완전히 동일한 라이브러리 버전을 사용합니다. 반대로 **`vendor/` 디렉터리는 `.gitignore`에 추가**해 Git에 올리지 않는 것이 원칙입니다.

---

## 12.6 권장 프로젝트 디렉터리 구조

현대 PHP 프로젝트는 보통 다음과 같은 표준 구조를 따릅니다.

```text
my-app/
├── public/
│   └── index.php          # 웹 서버 문서 루트 (유일하게 외부에 공개되는 폴더)
├── src/
│   ├── Controller/
│   ├── Domain/
│   └── Service/           # App\Service\*
├── tests/
│   └── Service/           # Tests\Service\*
├── vendor/                # Composer가 관리 (Git 제외)
├── .gitignore
├── composer.json
└── composer.lock
```

웹 서버의 문서 루트(Document Root)를 프로젝트 최상단이 아니라 **`public/`**으로 지정해야, `composer.json`, 설정 파일, `src/`, `vendor/`가 URL로 직접 노출되는 사고를 막을 수 있습니다.

---

## 요약

- **네임스페이스(`namespace`)**는 클래스·함수·상수의 이름 충돌을 방지하고 코드를 논리적으로 구조화합니다.
- `use` 구문으로 클래스를 가져오며, 이름이 겹치면 `as` 별칭을 사용합니다. 네임스페이스 안에서 내장 클래스를 쓸 때는 `use` 또는 `\ClassName`을 명시해야 합니다.
- **PSR-4**는 네임스페이스 접두사와 디렉터리 경로를 1:1로 매핑하는 오토로딩 표준입니다. 파일명·디렉터리명 대소문자는 클래스명과 정확히 일치해야 합니다.
- **Composer**는 의존성 관리와 `vendor/autoload.php` 생성을 담당합니다. `composer.lock`은 Git에 커밋하고 `vendor/`는 `.gitignore`에 제외합니다.
- 배포 환경에서는 `composer install --no-dev --optimize-autoloader`로 `composer.lock` 기준의 최적화된 설치를 수행하세요.

---

## 연습문제

1. 새 디렉터리를 만들고 `composer.json`에 `"App\\": "src/"` PSR-4 매핑을 설정한 뒤 `composer dump-autoload`를 실행하세요.
2. `src/Domain/Greeter.php`에 `namespace App\Domain;`과 `Greeter` 클래스를 작성하고, `index.php`에서 `vendor/autoload.php`만 `require`하여 호출해 보세요.
3. `App\Service\Mailer`와 `App\Legacy\Mailer` 두 클래스를 만든 뒤, 하나의 파일에서 `as` 별칭으로 둘 다 동시에 `use`하여 인스턴스화해 보세요.
4. `composer.json`의 `require`와 `require-dev`의 차이를 설명하고, `composer install`과 `composer update` 중 CI/CD 배포 파이프라인에서 어떤 명령어를 써야 하는지 이유와 함께 정리하세요.
5. `App\Domain\Order\OrderRepository` 클래스가 PSR-4 규칙(`"App\\": "src/"`)을 따를 때 어느 파일 경로에 저장되어야 하는지 적어 보세요.

---

📖 [◀ 이전: 11장. 예외 처리와 에러 모델](ch11-예외처리와에러모델.md) | [목차](00-목차.md) | [다음: 13장. 파일 입출력, JSON과 날짜(DateTimeImmutable) ▶](ch13-파일JSON과날짜.md)
