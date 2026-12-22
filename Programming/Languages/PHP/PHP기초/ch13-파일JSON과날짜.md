# 13장. 파일 입출력, JSON과 날짜(DateTimeImmutable)

📖 [◀ 이전: 12장. 네임스페이스, PSR-4와 Composer](ch12-네임스페이스와Composer.md) | [목차](00-목차.md) | [다음: 14장. HTTP 요청·응답, 폼 처리와 세션 ▶](ch14-HTTP폼과세션.md)

---

4부에서는 언어 문법과 객체지향 설계를 넘어 실제 웹 백엔드와 CLI 도구에서 매일 마주치는 실무 기술을 다룹니다. 그 첫 번째 주제는 **파일 입출력**, **JSON 직렬화·역직렬화**, 그리고 **불변 날짜·시간 객체(`DateTimeImmutable`)**입니다.

설정 파일을 읽거나 로그를 남기고, 외부 API와 JSON 데이터를 주고받으며, 만료 시간과 타임존을 정확히 계산하는 작업은 모든 PHP 애플리케이션의 기본기입니다. PHP 8.3 기준으로 안전하고 예측 가능한 패턴을 하나씩 살펴보겠습니다.

## 13.1 파일 시스템 기초와 안전한 경로 다루기

파일을 읽고 쓰기 전에 먼저 **경로(path)**를 올바르게 구성해야 합니다. 상대 경로(`'./data/app.log'`)는 스크립트가 실행된 현재 작업 디렉터리(CWD)에 따라 다른 위치를 가리킬 수 있습니다. 실행 위치에 관계없이 일관되게 동작하게 하려면 매직 상수 `__DIR__`을 기준으로 경로를 조립합니다.

```php
<?php
declare(strict_types=1);

$dataDir = __DIR__ . '/data';
$logFile = $dataDir . '/app.log';

if (!is_dir($dataDir)) {
    // 0755 권한, recursive=true로 중간 디렉터리까지 함께 생성
    if (!mkdir($dataDir, 0755, true) && !is_dir($dataDir)) {
        throw new RuntimeException("디렉터리를 생성할 수 없습니다: {$dataDir}");
    }
}

echo '절대 디렉터리: ' . realpath($dataDir) . PHP_EOL;
echo '파일명: ' . basename($logFile) . PHP_EOL;
echo '확장자: ' . pathinfo($logFile, PATHINFO_EXTENSION) . PHP_EOL;
echo '존재 여부: ' . (is_file($logFile) ? '있음' : '없음') . PHP_EOL;
```

> **참고**: `mkdir()` 직전에 `!is_dir($dataDir)`을 확인했더라도 동시에 실행된 다른 요청이 그사이에 디렉터리를 먼저 만들 수 있습니다. 따라서 실패 시 `!is_dir($dataDir)`을 한 번 더 확인하는 패턴이 동시성 환경에서 안전합니다.

### 경로 탐색(Path Traversal) 공격 방지

사용자로부터 파일명을 입력받아 바로 경로에 이어 붙이면 `../../etc/passwd` 같은 입력으로 허용되지 않은 시스템 파일에 접근할 수 있습니다. 이를 **경로 탐색 공격**이라고 합니다. 파일명만 허용해야 한다면 `basename()`을 적용하고, 하위 디렉터리까지 허용해야 한다면 `realpath()`로 정규화한 뒤 기준 디렉터리 접두사를 반드시 검증합니다.

```php
<?php
declare(strict_types=1);

function resolveSafePath(string $baseDir, string $userInput): string
{
    $realBase = realpath($baseDir);
    if ($realBase === false) {
        throw new RuntimeException('기준 디렉터리가 존재하지 않습니다.');
    }

    $target = realpath($realBase . DIRECTORY_SEPARATOR . $userInput);
    if ($target === false) {
        throw new InvalidArgumentException('존재하지 않는 파일입니다.');
    }

    $prefix = rtrim($realBase, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR;
    if (!str_starts_with($target, $prefix)) {
        throw new InvalidArgumentException('허용되지 않은 경로 접근입니다.');
    }

    return $target;
}
```

### 자주 쓰는 파일 시스템 함수 요약

| 함수 | 역할 |
| --- | --- |
| `is_file()` / `is_dir()` | 일반 파일/디렉터리 존재 여부 확인 |
| `is_readable()` / `is_writable()` | 읽기/쓰기 권한 확인 |
| `filesize()` | 파일 크기(바이트) 반환 |
| `mkdir($path, 0755, true)` | 디렉터리 재귀 생성 |
| `copy()` / `rename()` / `unlink()` | 파일 복사, 이동·이름 변경, 삭제 |
| `glob($pattern)` | 와일드카드 패턴으로 파일 목록 조회 |

## 13.2 파일 읽기와 쓰기

PHP는 파일 크기가 작을 때 쓰는 간편 함수와 대용량 파일을 한 줄씩 처리하는 스트림 함수를 모두 제공합니다.

### 간편 함수: `file_get_contents()`와 `file_put_contents()`

설정 파일이나 작은 JSON 파일처럼 메모리에 한 번에 올려도 무리가 없는 파일은 두 함수로 간결하게 다룰 수 있습니다.

```php
<?php
declare(strict_types=1);

$path = __DIR__ . '/data/memo.txt';

// 덮어쓰기 + 배타적 잠금(LOCK_EX)
$bytes = file_put_contents($path, "첫 번째 줄\n", LOCK_EX);
if ($bytes === false) {
    throw new RuntimeException('파일 쓰기에 실패했습니다.');
}

// 끝에 이어 쓰기(FILE_APPEND) + 잠금(LOCK_EX)
file_put_contents($path, "두 번째 줄\n", FILE_APPEND | LOCK_EX);

$content = file_get_contents($path);
if ($content === false) {
    throw new RuntimeException('파일 읽기에 실패했습니다.');
}

echo $content;
```

여러 HTTP 요청이 동시에 같은 파일에 쓰기를 시도하면 내용이 섞이거나 깨질 수 있습니다. `file_put_contents()` 호출 시 `LOCK_EX` 플래그를 함께 지정하면 쓰기 동안 다른 프로세스가 같은 파일을 덮어쓰지 못하도록 배타적 잠금을 겁니다.

### 스트림 방식: 대용량 파일 처리

수백 MB짜리 로그 파일을 `file_get_contents()`로 통째로 읽으면 PHP의 `memory_limit`을 초과해 치명적 오류가 발생합니다. 이럴 때는 `fopen()`과 `fgets()`로 한 줄씩 스트리밍 처리하고, 예외가 발생해도 자원이 반드시 해제되도록 `try ... finally`에서 `fclose()`를 호출합니다.

```php
<?php
declare(strict_types=1);

$logPath = __DIR__ . '/data/app.log';
$handle = fopen($logPath, 'rb');
if ($handle === false) {
    throw new RuntimeException("파일을 열 수 없습니다: {$logPath}");
}

$errorCount = 0;
try {
    while (($line = fgets($handle)) !== false) {
        if (str_contains($line, '[ERROR]')) {
            $errorCount++;
        }
    }
} finally {
    fclose($handle);
}

echo "에러 로그 줄 수: {$errorCount}" . PHP_EOL;
```

> **참고**: `while ($line = fgets($handle))`처럼 느슨한 비교를 쓰면 빈 줄이나 `'0'`만 있는 줄에서 반복이 조기 종료될 수 있습니다. 반드시 `!== false`로 엄격하게 비교하세요.

### CSV 파일 읽기와 쓰기

엑셀이나 스프레드시트와 데이터를 주고받을 때는 CSV가 널리 쓰입니다. 직접 쉼표로 문자열을 자르면 따옴표 안에 포함된 쉼표나 줄바꿈에서 깨지므로 `fputcsv()`와 `fgetcsv()`를 사용합니다.

```php
<?php
declare(strict_types=1);

$csvPath = __DIR__ . '/data/users.csv';

$writer = fopen($csvPath, 'wb');
if ($writer === false) {
    throw new RuntimeException('CSV 쓰기 열기 실패');
}

try {
    fputcsv($writer, ['id', 'name', 'note'], ',', '"', '');
    fputcsv($writer, [1, '김지민', '개발팀, 백엔드'], ',', '"', '');
    fputcsv($writer, [2, '박서준', '운영팀'], ',', '"', '');
} finally {
    fclose($writer);
}

$reader = fopen($csvPath, 'rb');
if ($reader === false) {
    throw new RuntimeException('CSV 읽기 열기 실패');
}

try {
    $header = fgetcsv($reader, 0, ',', '"', '');
    while (($row = fgetcsv($reader, 0, ',', '"', '')) !== false) {
        $record = array_combine($header, $row);
        echo "{$record['name']}: {$record['note']}" . PHP_EOL;
    }
} finally {
    fclose($reader);
}
```

실행 결과:

```text
김지민: 개발팀, 백엔드
박서준: 운영팀
```

`escape` 인자에 빈 문자열 `''`을 명시하면 RFC 4180 표준과 더 잘 호환되며 향후 PHP 8.4+에서의 deprecation 경고도 미리 피할 수 있습니다.

## 13.3 JSON 인코딩과 디코딩

현대 웹 개발에서 설정 파일, API 요청·응답 본문, 캐시 데이터의 사실상 표준 형식은 JSON입니다. PHP의 `json_encode()`와 `json_decode()`는 기본값이 조용히 실패(`false` 또는 `null` 반환)하도록 설계되어 있으므로, 실무에서는 반드시 `JSON_THROW_ON_ERROR` 플래그를 함께 사용해야 합니다.

### 안전한 인코딩과 디코딩

```php
<?php
declare(strict_types=1);

$payload = [
    'user' => '이민지',
    'roles' => ['editor', 'reviewer'],
    'active' => true,
    'score' => 98.5,
];

// 한글 유지 + 보기 좋은 들여쓰기 + 오류 시 JsonException 발생
$json = json_encode(
    $payload,
    JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT
);

echo $json . PHP_EOL;

// 두 번째 인자 true => 연관 배열로 디코딩
$decoded = json_decode($json, true, 512, JSON_THROW_ON_ERROR);
echo "사용자: {$decoded['user']}" . PHP_EOL;
```

실행 결과:

```text
{
    "user": "이민지",
    "roles": [
        "editor",
        "reviewer"
    ],
    "active": true,
    "score": 98.5
}
사용자: 이민지
```

자주 사용하는 JSON 플래그를 정리하면 다음과 같습니다.

| 플래그 | 설명 |
| --- | --- |
| `JSON_THROW_ON_ERROR` | 실패 시 `false`/`null` 대신 `JsonException` 발생 (필수 권장) |
| `JSON_UNESCAPED_UNICODE` | 한글 등을 `\uXXXX`로 이스케이프하지 않고 원문 유지 |
| `JSON_UNESCAPED_SLASHES` | URL의 `/`를 `\/`로 바꾸지 않음 |
| `JSON_PRETTY_PRINT` | 사람에게 읽기 좋은 들여쓰기 적용 (파일 저장·디버깅용) |
| `JSON_PRESERVE_ZERO_FRACTION` | `10.0` 같은 실수가 정수 `10`으로 바뀌는 것을 방지 |

### 예외 처리와 `json_validate()` (PHP 8.3)

잘못된 JSON을 디코딩하면 `JsonException`이 발생합니다. 특히 **PHP 8.3**에는 문자열이 유효한 JSON인지 메모리 부담 없이 검사하는 `json_validate()` 함수가 새로 추가되었습니다. 단순히 형식만 검증하고 바로 저장하거나 전달할 때는 `json_decode()`보다 훨씬 적은 메모리를 사용합니다.

```php
<?php
declare(strict_types=1);

function parseJsonObject(string $raw): array
{
    if (!json_validate($raw)) {
        throw new InvalidArgumentException('유효하지 않은 JSON 형식입니다.');
    }

    $data = json_decode($raw, true, 512, JSON_THROW_ON_ERROR);
    if (!is_array($data)) {
        throw new InvalidArgumentException('최상위 JSON 값은 객체 또는 배열이어야 합니다.');
    }

    return $data;
}

try {
    $bad = '{"name": "kim",}'; // 후행 쉼표는 JSON 문법 오류
    parseJsonObject($bad);
} catch (InvalidArgumentException|JsonException $e) {
    echo '파싱 실패: ' . $e->getMessage() . PHP_EOL;
}
```

### 빈 객체 `{}` vs 빈 배열 `[]`

PHP에서는 연관 배열과 인덱스 배열이 모두 `array` 타입입니다. 따라서 빈 배열 `[]`을 `json_encode([])`하면 JSON 배열 `[]`로 변환됩니다. 만약 API 스펙에서 빈 JSON 객체 `{}`가 필요하다면 `(object) []` 또는 `new stdClass()`를 전달하세요.

```php
<?php
declare(strict_types=1);

echo json_encode(['meta' => []], JSON_THROW_ON_ERROR) . PHP_EOL;
// {"meta":[]}

echo json_encode(['meta' => new stdClass()], JSON_THROW_ON_ERROR) . PHP_EOL;
// {"meta":{}}
```

## 13.4 불변 날짜·시간 객체: DateTimeImmutable

PHP에는 `DateTime`과 `DateTimeImmutable` 두 클래스가 있습니다. `DateTime`은 `modify()`나 `add()`를 호출할 때 **원본 객체 자체가 변경**되어 예기치 않은 버그를 만들기 쉽습니다. 반면 `DateTimeImmutable`은 변경 메서드를 호출할 때마다 새로운 객체를 반환하고 원본은 그대로 유지합니다. 실무에서는 특별한 이유가 없는 한 항상 `DateTimeImmutable`을 사용합니다.

```php
<?php
declare(strict_types=1);

// 가변 DateTime의 함정
$mutable = new DateTime('2026-01-10 09:00:00', new DateTimeZone('Asia/Seoul'));
$nextWeekMutable = $mutable->modify('+7 days');
echo '가변 원본: ' . $mutable->format('Y-m-d') . PHP_EOL; // 2026-01-17 (원본도 바뀜!)

// 불변 DateTimeImmutable의 안전성
$createdAt = new DateTimeImmutable('2026-01-10 09:00:00', new DateTimeZone('Asia/Seoul'));
$expiresAt = $createdAt->modify('+7 days');
echo '불변 원본: ' . $createdAt->format('Y-m-d') . PHP_EOL; // 2026-01-10
echo '만료 시각: ' . $expiresAt->format('Y-m-d') . PHP_EOL; // 2026-01-17
```

### 타임존, ISO-8601 포맷과 파싱

서버 저장이나 API 통신에는 항상 타임존 오프셋이 포함된 ISO-8601(`DATE_ATOM`) 형식을 사용하고, 데이터베이스에는 UTC 기준으로 통일해 저장하는 것이 안전합니다.

```php
<?php
declare(strict_types=1);

$seoul = new DateTimeZone('Asia/Seoul');
$utc = new DateTimeZone('UTC');

$nowSeoul = new DateTimeImmutable('now', $seoul);
$nowUtc = $nowSeoul->setTimezone($utc);

echo '서울: ' . $nowSeoul->format(DATE_ATOM) . PHP_EOL;
echo 'UTC : ' . $nowUtc->format(DATE_ATOM) . PHP_EOL;

// 특정 형식의 문자열 파싱 (실패 시 false 반환)
$parsed = DateTimeImmutable::createFromFormat('!Y-m-d', '2026-05-01', $seoul);
if ($parsed === false) {
    throw new InvalidArgumentException('날짜 형식이 올바르지 않습니다.');
}
echo '파싱 결과: ' . $parsed->format('Y-m-d H:i:s') . PHP_EOL;
```

포맷 문자열 맨 앞의 `!`는 지정하지 않은 시·분·초를 현재 시각이 아니라 `00:00:00`으로 초기화하라는 의미입니다. 날짜만 비교할 때 매우 유용한 관용구입니다.

### 날짜 비교, 차이 계산(`diff`)과 반복(`DatePeriod`)

`DateTimeImmutable` 객체는 `<`, `>`, `==` 연산자로 직접 비교할 수 있으며, `diff()` 메서드는 `DateInterval` 객체를 반환합니다.

```php
<?php
declare(strict_types=1);

$tz = new DateTimeZone('Asia/Seoul');
$start = new DateTimeImmutable('2026-03-01', $tz);
$end = new DateTimeImmutable('2026-03-05', $tz);

$diff = $start->diff($end);
echo "차이 일수: {$diff->days}일" . PHP_EOL;

// 시작일 포함, 종료일 포함(INCLUDE_END_DATE) 하루 간격 순회
$period = new DatePeriod(
    $start,
    new DateInterval('P1D'),
    $end,
    DatePeriod::INCLUDE_END_DATE
);

foreach ($period as $date) {
    echo $date->format('Y-m-d (D)') . PHP_EOL;
}
```

실행 결과:

```text
차이 일수: 4일
2026-03-01 (Sun)
2026-03-02 (Mon)
2026-03-03 (Tue)
2026-03-04 (Wed)
2026-03-05 (Thu)
```

## 13.5 종합 예제: JSON 기반 작업 로그 저장소

지금까지 배운 `LOCK_EX`, `JsonException`, `DateTimeImmutable`, 그리고 8장의 `readonly class`를 결합해 작은 작업 로그 저장소를 만들어 보겠습니다.

```php
<?php
declare(strict_types=1);

readonly class TaskLog
{
    public function __construct(
        public string $title,
        public string $level,
        public DateTimeImmutable $createdAt,
    ) {}

    public function toArray(): array
    {
        return [
            'title' => $this->title,
            'level' => $this->level,
            'created_at' => $this->createdAt->format(DATE_ATOM),
        ];
    }

    public static function fromArray(array $data): self
    {
        $createdAt = DateTimeImmutable::createFromFormat(DATE_ATOM, $data['created_at']);
        if ($createdAt === false) {
            throw new RuntimeException('잘못된 created_at 형식입니다.');
        }

        return new self(
            title: (string) $data['title'],
            level: (string) $data['level'],
            createdAt: $createdAt,
        );
    }
}

final class JsonTaskLogRepository
{
    public function __construct(private readonly string $filePath) {}

    /** @return list<TaskLog> */
    public function all(): array
    {
        if (!is_file($this->filePath)) {
            return [];
        }

        $raw = file_get_contents($this->filePath);
        if ($raw === false || trim($raw) === '') {
            return [];
        }

        $rows = json_decode($raw, true, 512, JSON_THROW_ON_ERROR);
        return array_map(
            static fn(array $row): TaskLog => TaskLog::fromArray($row),
            $rows
        );
    }

    public function append(TaskLog $log): void
    {
        $dir = dirname($this->filePath);
        if (!is_dir($dir) && !mkdir($dir, 0755, true) && !is_dir($dir)) {
            throw new RuntimeException("디렉터리 생성 실패: {$dir}");
        }

        $items = array_map(
            static fn(TaskLog $item): array => $item->toArray(),
            $this->all()
        );
        $items[] = $log->toArray();

        $json = json_encode(
            $items,
            JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT
        );

        if (file_put_contents($this->filePath, $json . PHP_EOL, LOCK_EX) === false) {
            throw new RuntimeException("파일 저장 실패: {$this->filePath}");
        }
    }
}

$repo = new JsonTaskLogRepository(__DIR__ . '/data/task_logs.json');
$repo->append(new TaskLog(
    title: '일일 백업 완료',
    level: 'INFO',
    createdAt: new DateTimeImmutable('now', new DateTimeZone('UTC')),
));

foreach ($repo->all() as $log) {
    $local = $log->createdAt->setTimezone(new DateTimeZone('Asia/Seoul'));
    echo "[{$log->level}] {$local->format('Y-m-d H:i:s')} - {$log->title}" . PHP_EOL;
}
```

이 예제는 파일이 없어도 안전하게 빈 배열을 반환하며, 저장 시에는 항상 UTC 기준의 ISO-8601 문자열로 기록하고 출력할 때만 서울 타임존으로 변환합니다. 다음 장에서는 이 개념을 웹 환경으로 확장해 HTTP 요청·응답, 폼 처리, 파일 업로드, 세션을 살펴보겠습니다.

## 요약

- 파일 경로는 항상 `__DIR__`을 기준으로 만들고, 사용자 입력을 경로에 쓸 때는 `realpath()`와 접두사 검증으로 경로 탐색 공격을 막습니다.
- 작은 파일은 `file_get_contents()`/`file_put_contents(..., LOCK_EX)`를, 대용량 파일은 `fopen()`/`fgets()` + `try ... finally` 패턴을 사용합니다.
- `json_encode()`와 `json_decode()`에는 항상 `JSON_THROW_ON_ERROR`를 지정해 `JsonException`으로 오류를 명시적으로 처리하며, PHP 8.3의 `json_validate()`로 형식만 가볍게 검증할 수 있습니다.
- `DateTime`은 원본을 변경하는 가변 객체이므로 실무에서는 항상 `DateTimeImmutable`을 사용하고, 저장 시에는 UTC + `DATE_ATOM`으로 통일합니다.

## 연습문제

1. 지정한 디렉터리 안에서 확장자가 `.log`인 파일만 찾아 총 바이트 크기를 출력하는 CLI 스크립트를 작성해 보세요.
2. `resolveSafePath()` 함수에 `../../composer.json`을 넘겼을 때 예외가 발생하는지 확인하고, 존재하지 않는 파일과 허용 범위 밖의 경로를 각각 다른 메시지로 구분해 보세요.
3. 사용자 목록 배열을 CSV 파일로 저장한 뒤 다시 읽어 JSON 파일(`JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR`)로 변환하는 스크립트를 만들어 보세요.
4. `json_validate()`를 사용해 표준 입력 또는 문자열 배열의 각 항목이 유효한 JSON인지 검사하고, 유효한 항목만 디코딩해 출력하는 함수를 작성해 보세요.
5. `DateTimeImmutable`과 `DatePeriod`를 사용해 특정 연도·월의 모든 **평일(월~금)** 날짜 목록을 배열로 반환하는 `getWeekdays(int $year, int $month): array` 함수를 구현해 보세요.

---

📖 [◀ 이전: 12장. 네임스페이스, PSR-4와 Composer](ch12-네임스페이스와Composer.md) | [목차](00-목차.md) | [다음: 14장. HTTP 요청·응답, 폼 처리와 세션 ▶](ch14-HTTP폼과세션.md)
