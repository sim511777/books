# 1장. PHP란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 스크립트 ▶](ch02-개발환경설정과첫스크립트.md)

---

웹 개발을 시작하거나 백엔드 생태계를 살펴볼 때 한 번쯤은 PHP에 대한 상반된 이야기를 들어 보셨을 것입니다. "오래된 레거시 언어다"라는 인식과 "여전히 전 세계 웹의 상당수를 지탱하는 실용적인 언어다"라는 평가가 공존합니다. 이 장에서는 PHP가 어떤 배경에서 탄생해 어떻게 현대적인 **PHP 8.3+**로 진화했는지, 웹 요청과 응답 사이에서 PHP 엔진이 정확히 어떤 일을 수행하는지, 그리고 지금 PHP를 배우면 어떤 강점을 얻을 수 있는지 차근차근 살펴봅니다.

## 1.1 PHP의 탄생과 진화

PHP는 1994년 라스무스 러도프(Rasmus Lerdorf)가 개인 홈페이지의 방문자 수를 세고 이력서를 관리하기 위해 만든 작은 도구 모음인 **Personal Home Page Tools**에서 출발했습니다. 현재 PHP라는 이름은 재귀 약어인 **PHP: Hypertext Preprocessor**를 뜻합니다.

초기 PHP는 HTML 문서 사이에 간단한 코드를 끼워 넣어 동적인 웹 페이지를 빠르게 만드는 데 초점을 두었습니다. 진입 장벽이 낮고 공유 호스팅 환경에서 바로 실행할 수 있다는 장점 덕분에 2000년대 초반 폭발적으로 성장했습니다. 하지만 초창기의 느슨한 타입 체계와 일관성 없는 함수 이름, 객체지향 기능의 부족 때문에 여러 비판을 받기도 했습니다.

### 현대 PHP로의 대전환

오늘날의 PHP는 PHP 5 시절의 코드와 전혀 다른 언어라고 해도 과언이 아닙니다. 특히 PHP 7과 PHP 8 시리즈를 거치며 성능, 타입 안전성, 개발자 경험이 비약적으로 발전했습니다.

| 버전 | 출시 연도 | 주요 변화 |
| --- | --- | --- |
| PHP 5.x | 2004~2014 | 본격적인 객체지향 모델, 네임스페이스, 트레이트, Composer 생태계 등장 |
| PHP 7.0~7.4 | 2015~2019 | 실행 엔진(Zend Engine 3) 재작성으로 약 2배 성능 향상, 스칼라 타입 선언, 반환 타입, 화살표 함수, 타입 지정 프로퍼티 |
| PHP 8.0 | 2020 | JIT 컴파일러, 명명된 인수(Named Arguments), `match` 표현식, 생성자 프로퍼티 승격, 속성(Attributes), 유니언 타입 |
| PHP 8.1 | 2021 | 열거형(Enum), `readonly` 프로퍼티, 파이버(Fibers), 교차 타입(Intersection Types) |
| PHP 8.2 | 2022 | `readonly` 클래스, DNF 타입, 동적 프로퍼티 생성 deprecated |
| PHP 8.3 | 2023 | 타입이 지정된 클래스 상수(Typed Class Constants), `#[\Override]` 속성, `json_validate()`, `readonly` 객체 깊은 복사 개선 |

> **참고**: 이 책의 모든 예제는 **PHP 8.3+** 기준의 현대적인 문법을 사용하며, 엄격한 타입 검사를 활성화하는 `declare(strict_types=1);` 선언을 기본 습관으로 삼습니다.

## 1.2 PHP는 어디에 쓰일까요?

PHP는 본질적으로 **서버 사이드 스크립트 언어**이지만, 활용 범위는 단순한 HTML 템플릿 생성을 훨씬 넘어섭니다.

1. **웹 애플리케이션과 백엔드 API**
   Laravel, Symfony 같은 성숙한 프레임워크를 활용해 대규모 SaaS, 커머스 플랫폼, REST·GraphQL API 서버를 구축합니다.
2. **콘텐츠 관리 시스템(CMS)과 전자상거래**
   WordPress, Drupal, Magento(Adobe Commerce), WooCommerce 등 전 세계 수많은 웹사이트의 핵심 엔진이 PHP로 작성되어 있습니다.
3. **CLI 도구와 배치 작업**
   웹 서버 없이 터미널에서 실행되는 스크립트, 데이터 마이그레이션 도구, 큐 워커(Queue Worker) 등을 작성할 수 있습니다. 정적 분석 도구 PHPStan, 패키지 관리자 Composer 자체도 PHP CLI 애플리케이션입니다.

### PHP가 여전히 사랑받는 이유

- **낮은 배포 복잡도**: 별도의 무거운 런타임 설정이나 컴파일 단계 없이, 표준 웹 서버(Nginx + PHP-FPM)나 Docker 컨테이너에 코드를 올리는 것만으로 빠르게 운영할 수 있습니다.
- **성숙한 패키지 생태계**: Composer와 Packagist를 통해 수십만 개의 품질 좋은 라이브러리를 손쉽게 가져다 쓸 수 있습니다.
- **표준화(PSR)**: PHP-FIG가 제정한 PSR(PHP Standards Recommendations) 덕분에 프레임워크가 달라도 코딩 스타일, 오토로딩, 로깅, HTTP 메시지 규격을 일관되게 공유합니다.
- **강력해진 타입 시스템**: 선택적으로 시작하되 엄격하게 확장할 수 있는 타입 시스템을 갖추어, 소규모 스크립트부터 대규모 엔터프라이즈 코드베이스까지 유연하게 대응합니다.

## 1.3 PHP의 실행 모델: HTTP 요청-응답 흐름

Node.js나 Java Spring, Go 서버와 비교할 때 PHP가 가진 가장 뚜렷한 특징은 **공유하지 않는 아키텍처(Shared-Nothing Architecture)**입니다. HTTP 요청이 들어올 때마다 PHP는 깨끗한 상태에서 요청을 처리하고, 응답을 돌려준 뒤 사용하던 메모리와 상태를 정리합니다.

![PHP HTTP 요청-응답 흐름](images/ch01-php-request-cycle.svg)

위 흐름을 단계별로 풀어 보면 다음과 같습니다.

1. **브라우저/클라이언트의 요청**
   사용자가 브라우저 주소창에 `https://example.com/users/42`를 입력하거나 API 클라이언트가 HTTP GET/POST 요청을 보냅니다.
2. **웹 서버 수신 (Nginx / Apache)**
   웹 서버가 요청을 가장 먼저 받습니다. 이미지·CSS·JavaScript 같은 정적 파일은 웹 서버가 직접 빠르게 응답하고, `.php` 처리가 필요한 동적 요청은 **PHP-FPM(FastCGI Process Manager)**으로 전달합니다.
3. **PHP 엔진 실행 (파싱 → 컴파일 → 실행)**
   PHP 엔진은 코드를 읽어 바이트코드(Opcodes)로 컴파일한 뒤 Zend Engine에서 실행합니다. 운영 환경에서는 보통 **OPcache**가 켜져 있어 매번 파일을 다시 파싱하지 않고 메모리에 캐싱된 바이트코드를 바로 실행하므로 매우 빠릅니다.
4. **응답 생성 및 반환**
   PHP 스크립트는 데이터베이스를 조회하거나 비즈니스 로직을 수행한 뒤, HTML 문서나 JSON 문자열 같은 응답 본문과 HTTP 상태 코드·헤더를 웹 서버를 거쳐 클라이언트에 돌려줍니다.
5. **상태 정리**
   요청 처리가 끝나면 해당 요청에서 만든 변수, 객체, 임시 메모리는 자동으로 해제됩니다. 다음 요청은 이전 요청의 잔여 상태에 오염되지 않습니다.

### Shared-Nothing 모델의 장단점

이 실행 모델 덕분에 개발자가 한 요청의 메모리 누수나 전역 변수 충돌로 서버 전체를 마비시킬 걱정이 크게 줄어듭니다. 반대로 요청마다 프레임워크 부트스트랩과 데이터베이스 연결 비용이 발생할 수 있기 때문에, 실무에서는 OPcache, 연결 풀링 프록시, Redis 캐시, 혹은 필요 시 FrankenPHP·Swoole·RoadRunner 같은 상주형 런타임을 함께 검토하기도 합니다.

## 1.4 정적 페이지와 동적 PHP 스크립트 비교

HTML만 사용하는 정적 페이지는 누가 언제 접속하더라도 똑같은 내용을 보여 줍니다. 반면 PHP는 서버에서 실행된 결과만을 브라우저로 보냅니다. 중요한 점은 **브라우저는 PHP 원본 코드를 절대 볼 수 없다**는 것입니다.

예를 들어 서버에 다음과 같은 PHP 파일이 있다고 해 봅시다.

```php
<?php

declare(strict_types=1);

$userName = '지민';
$currentHour = (int) date('G');
$greeting = $currentHour < 12 ? '좋은 아침입니다' : '안녕하세요';

header('Content-Type: text/html; charset=UTF-8');
?>
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>인사 페이지</title>
</head>
<body>
    <h1><?= htmlspecialchars($greeting, ENT_QUOTES, 'UTF-8') ?>, <?= htmlspecialchars($userName, ENT_QUOTES, 'UTF-8') ?>님!</h1>
    <p>현재 서버 시각: <?= date('Y-m-d H:i:s') ?></p>
</body>
</html>
```

사용자가 이 페이지에 접속했을 때 브라우저가 실제로 받는 응답 본문은 아래와 같은 순수 HTML입니다.

```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>인사 페이지</title>
</head>
<body>
    <h1>안녕하세요, 지민님!</h1>
    <p>현재 서버 시각: 2026-12-22 14:30:05</p>
</body>
</html>
```

코드에서 눈여겨볼 부분이 세 가지 있습니다.

- `<?php ... ?>` 태그 안의 코드만 서버의 PHP 엔진이 실행합니다.
- `<?= ... ?>`는 `<?php echo ... ?>`의 짧은 표현으로, 값을 그대로 출력할 때 사용합니다.
- `htmlspecialchars()`는 사용자 데이터나 변수에 포함된 `<`, `>`, `&` 같은 문자를 안전하게 이스케이프하여 XSS(교차 사이트 스크립팅) 취약점을 예방합니다. 보안에 관한 자세한 내용은 16장에서 다룹니다.

> **참고**: 파일 전체가 순수 PHP 로직(클래스, 함수, 설정 등)으로만 이루어져 있다면 닫는 태그 `?>`를 **생략하는 것이 표준 관례(PSR-12)**입니다. 닫는 태그 뒤에 실수로 공백이나 줄바꿈이 들어가면 HTTP 헤더 전송 오류(`headers already sent`)의 원인이 되기 때문입니다.

## 1.5 CLI 모드와 웹 모드의 차이

PHP는 웹 서버(PHP-FPM 등)와 연결해 실행하는 방식뿐 아니라, 터미널에서 명령줄 인터페이스로 직접 실행할 수도 있습니다. 이를 **PHP CLI(Command Line Interface)**라고 합니다.

```php
<?php

declare(strict_types=1);

echo "안녕하세요, PHP CLI입니다!\n";
echo "현재 PHP 버전: " . PHP_VERSION . "\n";
echo "실행 환경(SAPI): " . PHP_SAPI . "\n";
```

이 스크립트를 터미널에서 실행하면 다음과 같은 결과가 출력됩니다.

```text
안녕하세요, PHP CLI입니다!
현재 PHP 버전: 8.3.14
실행 환경(SAPI): cli
```

| 구분 | 웹 모드 (PHP-FPM / 내장 서버) | CLI 모드 |
| --- | --- | --- |
| 실행 주체 | HTTP 요청을 받은 웹 서버 | 터미널 사용자, 크론(Cron), 큐 워커 |
| 출력 대상 | HTTP 응답 본문(브라우저/API 클라이언트) | 표준 출력(터미널 화면) |
| 줄바꿈 | HTML `<br>` 또는 JSON/텍스트 `\n` | `PHP_EOL` 또는 `\n` |
| 실행 시간 제한 | 보통 기본 30초(`max_execution_time`) | 기본적으로 무제한(`0`) |
| `PHP_SAPI` 값 | `fpm-fcgi`, `cli-server`, `apache2handler` 등 | `cli` |

입문 단계에서는 복잡한 Nginx 설정 없이도 CLI와 PHP 내장 개발 서버(`php -S`)만으로 이 책의 거의 모든 예제를 즉시 실행해 볼 수 있습니다. 다음 장에서 직접 환경을 구축해 보겠습니다.

## 1.6 PHP 8.3+ 현대 문법 미리 보기

아직 세부 문법을 배우기 전이지만, 현대 PHP가 과거의 이미지와 얼마나 달라졌는지 짧은 예제로 미리 느껴 봅시다. 아래 코드에는 **생성자 프로퍼티 승격**, **`readonly` 클래스**, **열거형(Enum)**, **`match` 표현식**, **타입이 지정된 클래스 상수(PHP 8.3)**가 모두 담겨 있습니다.

```php
<?php

declare(strict_types=1);

enum OrderStatus: string
{
    case Pending = 'pending';
    case Paid = 'paid';
    case Cancelled = 'cancelled';

    public function label(): string
    {
        return match ($this) {
            self::Pending => '결제 대기',
            self::Paid => '결제 완료',
            self::Cancelled => '주문 취소',
        };
    }
}

readonly class Order
{
    public const string CURRENCY = 'KRW';

    public function __construct(
        public int $id,
        public int $amount,
        public OrderStatus $status,
    ) {
    }

    public function summary(): string
    {
        $formatted = number_format($this->amount);
        return "주문 #{$this->id} | {$formatted} " . self::CURRENCY . " | {$this->status->label()}";
    }
}

$order = new Order(id: 1001, amount: 45_000, status: OrderStatus::Paid);
echo $order->summary() . PHP_EOL;
```

실행 결과:

```text
주문 #1001 | 45,000 KRW | 결제 완료
```

불필요한 보일러플레이트 코드가 거의 없고, 타입과 의도가 한눈에 읽힙니다. 이 책의 3~12장을 따라가면 위 코드의 모든 요소를 자연스럽게 작성하고 응용할 수 있게 됩니다.

## 1.7 PHP-FPM, OPcache, 그리고 현대 생태계

실무에서 PHP 애플리케이션을 배포할 때 가장 흔히 만나는 핵심 구성 요소 세 가지를 미리 알아 둡시다.

### Nginx + PHP-FPM

**PHP-FPM(FastCGI Process Manager)**은 PHP 프로세스 풀을 미리 띄워 두고, Nginx 같은 웹 서버가 넘기는 동적 요청을 빠르게 처리하는 데몬입니다. 요청마다 새 OS 프로세스를 무겁게 생성하지 않고 준비된 워커 프로세스를 재사용하므로 높은 동시성에서도 안정적으로 동작합니다.

### OPcache와 JIT

PHP는 스크립트 언어이지만 내부적으로 소스코드를 바이트코드(Opcode)로 컴파일해 실행합니다. **OPcache**는 컴파일된 바이트코드를 공유 메모리에 캐싱해 두어, 매 요청마다 파일을 다시 읽고 파싱하는 비용을 없애 줍니다. PHP 8.0부터 포함된 **JIT(Just-In-Time)** 컴파일러는 CPU 연산이 많은 작업에서 바이트코드를 네이티브 기계어로 한 번 더 변환해 성능을 끌어올립니다.

### PSR 표준과 Composer

과거 PHP 프로젝트는 프레임워크마다 폴더 구조, 코딩 스타일, 오토로딩 방식이 제각각이었습니다. **PHP-FIG** 그룹이 만든 **PSR(PHP Standards Recommendations)** 표준은 이 문제를 크게 해결했습니다.

| 표준 | 역할 |
| --- | --- |
| PSR-1 / PSR-12 | 기본 코딩 표준 및 확장 코딩 스타일 가이드 (PER Coding Style로 진화 중) |
| PSR-3 | 공통 로거(Logger) 인터페이스 |
| PSR-4 | 네임스페이스와 디렉터리 경로를 매핑하는 오토로딩 표준 |
| PSR-7 / PSR-15 | HTTP 메시지(요청/응답) 및 미들웨어 인터페이스 |

패키지 관리자인 **Composer**는 이러한 PSR-4 오토로딩과 외부 라이브러리 의존성 관리를 자동으로 처리해 줍니다.

## 1.8 현대 PHP의 핵심 철학: 레거시와 구분하기

인터넷에서 PHP 예제를 검색할 때는 작성 시점을 주의 깊게 살펴봐야 합니다. 10년 이상 된 블로그 글에는 이미 삭제되었거나 보안상 위험한 코드가 남아 있는 경우가 많기 때문입니다. 이 책에서 지향하는 현대 PHP와 피해야 할 레거시 패턴을 미리 비교해 둡시다.

| 항목 | 피해야 할 레거시 패턴 | 권장하는 현대 PHP 8.3+ 패턴 |
| --- | --- | --- |
| 타입 선언 | 타입 없이 모든 값을 암묵적으로 변환 | `declare(strict_types=1);` + 매개변수/반환/프로퍼티 타입 선언 |
| 데이터베이스 조회 | `mysql_*` 함수, 문자열 결합으로 SQL 작성 | **PDO**와 Prepared Statement 사용 |
| 배열 선언 | `array(1, 2, 3)` | 짧은 문법 `[1, 2, 3]` |
| 값 분기 | 긴 `switch`문과 `break` 누락 위험 | 엄격한 비교와 반환값을 갖는 `match` 표현식 |
| 클래스 로딩 | 파일 상단에 수십 개의 `require_once` | **Composer**와 **PSR-4** 네임스페이스 오토로딩 |
| 코드 품질 | 실행해 봐야 오타를 알 수 있음 | PHPStan·Psalm 정적 분석과 PHPUnit 자동화 테스트 |

PHP의 진짜 힘은 **"필요한 만큼 엄격하게, 필요한 만큼 간결하게"** 작성할 수 있다는 점에 있습니다. 1장부터 이 현대적인 기준을 몸에 익히면, 나중에 어떤 프레임워크나 프로젝트를 만나도 탄탄하게 적응할 수 있습니다.

### 이 책의 학습 로드맵

- **1부(1~2장)**: PHP의 동작 원리와 개발 환경 구축, 첫 스크립트 실행
- **2부(3~7장)**: 자료형과 `strict_types`, 연산자와 `match`, 배열, 문자열·정규표현식, 함수와 클로저
- **3부(8~12장)**: 현대 OOP(`readonly`, 생성자 승격), 상속·인터페이스·트레이트, `enum`과 속성, 예외 처리, 네임스페이스와 Composer
- **4부(13~18장)**: 파일·JSON·날짜, HTTP·폼·세션, PDO 데이터베이스, 웹 보안, PHPUnit·PHPStan, REST JSON API 실전 프로젝트

## 요약

- PHP는 1994년 웹 페이지를 동적으로 만들기 위해 시작되었으며, PHP 7의 성능 혁신과 PHP 8.x의 현대적 타입·문법(속성, Enum, `match`, `readonly` 등)을 거쳐 성숙한 백엔드 언어로 자리 잡았습니다.
- 웹 서버(Nginx/Apache)는 정적 파일은 직접 처리하고 동적 PHP 요청은 PHP-FPM으로 넘깁니다. PHP 엔진이 스크립트를 실행해 HTML이나 JSON 같은 응답을 만들며, 브라우저는 PHP 원본 코드를 볼 수 없습니다.
- PHP의 기본 실행 모델은 요청마다 상태를 초기화하는 **Shared-Nothing** 아키텍처이며, 운영 환경에서는 OPcache로 바이트코드를 캐싱해 빠른 성능을 유지합니다.
- PHP는 웹 모드뿐 아니라 CLI 모드로도 실행할 수 있으며, 순수 PHP 파일에서는 닫는 태그 `?>`를 생략하는 것이 표준입니다.
- 학습 초기부터 `declare(strict_types=1);`, 짧은 배열 문법, PDO Prepared Statement, Composer/PSR 표준 등 현대 PHP 관례를 익히는 것이 중요합니다.

## 연습문제

1. **개념 확인**: 브라우저에서 `.php` 페이지의 "소스 보기"를 눌렀을 때 PHP 코드가 보이지 않고 HTML만 보이는 이유를 HTTP 요청-응답 흐름과 연결해 설명해 보세요.
2. **아키텍처 비교**: PHP의 Shared-Nothing 실행 모델이 가지는 장점 1가지와, 이를 보완하기 위해 실무에서 사용하는 기술(예: OPcache, 캐시 등) 1가지를 정리해 보세요.
3. **코드 점검**: 다음 코드에서 현대 PHP 관례에 비추어 개선할 수 있는 부분을 2가지 이상 찾아 수정해 보세요.
   ```php
   <?php
   $items = array('PHP', 'Composer', 'PDO');
   echo "<h1>" . $items[0] . "</h1>";
   ?>
   ```
4. **SAPI 이해**: `PHP_SAPI` 상수가 웹 모드(내장 서버 포함)와 CLI 모드에서 어떤 역할을 하는지 조사하고, 동일한 스크립트를 두 환경에서 실행할 때 출력 줄바꿈 처리가 어떻게 달라질 수 있는지 생각해 보세요.
5. **조사하기**: [PHP 공식 문서의 Supported Versions 페이지](https://www.php.net/supported-versions.php)를 참고하여, 현재 보안 지원이 유지되는 PHP 버전과 이미 지원이 종료된(EOL) 버전을 확인해 보세요.

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 스크립트 ▶](ch02-개발환경설정과첫스크립트.md)
