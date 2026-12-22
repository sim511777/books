# 18장. 실전 프로젝트: REST JSON API 메모 서버

📖 [◀ 이전: 17장. PHPUnit 테스트, PHPStan과 코드 품질](ch17-PHPUnit과PHPStan.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)

---

지금까지 배운 PHP 8.3 문법, 객체지향 설계, Composer 오토로딩, PDO 데이터베이스 연동, 보안 원칙, 테스트 사고방식을 하나로 묶어 실제 동작하는 **REST JSON API 메모 서버**를 만들어 봅니다. 프레임워크에 의존하지 않고 순수 PHP 8.3과 SQLite만으로 구성하므로, 요청이 진입해 JSON 응답으로 나가기까지의 전체 흐름을 투명하게 이해할 수 있습니다.

---

## 18.1 프로젝트 설계와 API 명세

### 18.1.1 디렉터리 구조

웹 루트(`public/`)에는 프런트 컨트롤러 `index.php`만 두고, 소스 코드와 데이터베이스 파일은 외부에 배치합니다.

```text
memo-api/
├── composer.json
├── public/
│   └── index.php          # 단일 진입점(프런트 컨트롤러)
├── src/
│   ├── Database.php       # SQLite PDO 연결 및 스키마 초기화
│   ├── HttpException.php  # HTTP 상태 코드를 포함한 예외
│   ├── JsonResponse.php   # JSON 응답 헬퍼
│   ├── MemoRepository.php # PDO CRUD 계층
│   └── Router.php         # 간단한 HTTP 메서드/경로 라우터
└── storage/
    └── memos.sqlite       # 자동 생성되는 SQLite DB 파일
```

### 18.1.2 API 엔드포인트 명세

| 메서드 | 경로 | 설명 | 성공 상태 코드 |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/memos` | 메모 목록 조회 (`?q=` 검색 지원) | `200 OK` |
| `GET` | `/api/memos/{id}` | 단일 메모 조회 | `200 OK` |
| `POST` | `/api/memos` | 새 메모 생성 | `201 Created` |
| `PUT` | `/api/memos/{id}` | 기존 메모 수정 | `200 OK` |
| `DELETE` | `/api/memos/{id}` | 메모 삭제 | `204 No Content` |

에러 응답은 일관된 JSON 형식을 반환합니다.

```json
{
    "error": {
        "code": 404,
        "message": "메모를 찾을 수 없습니다."
    }
}
```

### 18.1.3 `composer.json` 설정

```json
{
    "name": "example/memo-api",
    "require": {
        "php": ">=8.3",
        "ext-pdo": "*",
        "ext-pdo_sqlite": "*"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    }
}
```

프로젝트 폴더에서 `composer dump-autoload`를 실행해 오토로더를 생성합니다.

---

## 18.2 기반 클래스 구현

### 18.2.1 `src/HttpException.php`

컨트롤러나 저장소에서 발생한 비즈니스 오류를 HTTP 상태 코드와 함께 깔끔하게 전파하기 위한 예외 클래스입니다.

```php
<?php

declare(strict_types=1);

namespace App;

use RuntimeException;

final class HttpException extends RuntimeException
{
    public function __construct(
        public readonly int $statusCode,
        string $message,
    ) {
        parent::__construct($message, $statusCode);
    }
}
```

### 18.2.2 `src/JsonResponse.php`

응답 헤더와 UTF-8 JSON 인코딩 플래그를 한곳에서 일관되게 관리합니다.

```php
<?php

declare(strict_types=1);

namespace App;

final class JsonResponse
{
    /**
     * @param array<mixed>|null $data
     */
    public static function send(?array $data, int $status = 200): never
    {
        http_response_code($status);
        header('X-Content-Type-Options: nosniff');

        if ($status === 204 || $data === null) {
            exit;
        }

        header('Content-Type: application/json; charset=utf-8');
        echo json_encode(
            $data,
            JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR
        );
        exit;
    }

    public static function error(int $status, string $message): never
    {
        self::send([
            'error' => [
                'code' => $status,
                'message' => $message,
            ],
        ], $status);
    }
}
```

> **참고**: `JSON_UNESCAPED_UNICODE`를 지정하면 한글이 `\uXXXX`로 이스케이프되지 않고 읽기 쉬운 UTF-8 문자열로 응답됩니다. `JSON_THROW_ON_ERROR`는 인코딩 실패 시 조용히 `false`를 반환하는 대신 즉시 예외를 던집니다.

### 18.2.3 `src/Database.php`

SQLite 파일을 열고 `memos` 테이블이 없으면 자동으로 생성합니다.

```php
<?php

declare(strict_types=1);

namespace App;

use PDO;

final class Database
{
    public static function connect(string $sqlitePath): PDO
    {
        $directory = dirname($sqlitePath);
        if (!is_dir($directory)) {
            mkdir($directory, 0755, true);
        }

        $pdo = new PDO(
            'sqlite:' . $sqlitePath,
            null,
            null,
            [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES => false,
            ]
        );

        $pdo->exec(<<<'SQL'
            CREATE TABLE IF NOT EXISTS memos (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title TEXT NOT NULL,
                content TEXT NOT NULL,
                created_at TEXT NOT NULL,
                updated_at TEXT NOT NULL
            )
        SQL);

        return $pdo;
    }
}
```

---

## 18.3 데이터 계층: `src/MemoRepository.php`

모든 SQL 쿼리에 Prepared Statement를 적용하고, `LIKE` 검색 시 와일드카드 문자도 안전하게 이스케이프합니다.

```php
<?php

declare(strict_types=1);

namespace App;

use PDO;

final readonly class MemoRepository
{
    public function __construct(private PDO $pdo) {}

    /**
     * @return list<array<string, mixed>>
     */
    public function findAll(?string $query = null): array
    {
        if ($query !== null && $query !== '') {
            $escaped = str_replace(['\\', '%', '_'], ['\\\\', '\\%', '\\_'], $query);
            $stmt = $this->pdo->prepare(
                "SELECT id, title, content, created_at, updated_at
                 FROM memos
                 WHERE title LIKE :q ESCAPE '\\' OR content LIKE :q ESCAPE '\\'
                 ORDER BY id DESC"
            );
            $stmt->execute(['q' => "%{$escaped}%"]);
            return $stmt->fetchAll();
        }

        $stmt = $this->pdo->query(
            'SELECT id, title, content, created_at, updated_at FROM memos ORDER BY id DESC'
        );

        return $stmt === false ? [] : $stmt->fetchAll();
    }

    /**
     * @return array<string, mixed>|null
     */
    public function findById(int $id): ?array
    {
        $stmt = $this->pdo->prepare(
            'SELECT id, title, content, created_at, updated_at FROM memos WHERE id = :id'
        );
        $stmt->execute(['id' => $id]);
        $row = $stmt->fetch();

        return $row === false ? null : $row;
    }

    /**
     * @return array<string, mixed>
     */
    public function create(string $title, string $content): array
    {
        $now = (new \DateTimeImmutable('now', new \DateTimeZone('UTC')))->format(DATE_ATOM);

        $stmt = $this->pdo->prepare(
            'INSERT INTO memos (title, content, created_at, updated_at)
             VALUES (:title, :content, :created_at, :updated_at)'
        );
        $stmt->execute([
            'title' => $title,
            'content' => $content,
            'created_at' => $now,
            'updated_at' => $now,
        ]);

        $id = (int) $this->pdo->lastInsertId();
        return $this->findById($id) ?? throw new HttpException(500, '메모 생성 후 조회에 실패했습니다.');
    }

    /**
     * @return array<string, mixed>|null
     */
    public function update(int $id, string $title, string $content): ?array
    {
        $now = (new \DateTimeImmutable('now', new \DateTimeZone('UTC')))->format(DATE_ATOM);

        $stmt = $this->pdo->prepare(
            'UPDATE memos
             SET title = :title, content = :content, updated_at = :updated_at
             WHERE id = :id'
        );
        $stmt->execute([
            'id' => $id,
            'title' => $title,
            'content' => $content,
            'updated_at' => $now,
        ]);

        if ($stmt->rowCount() === 0) {
            return null;
        }

        return $this->findById($id);
    }

    public function delete(int $id): bool
    {
        $stmt = $this->pdo->prepare('DELETE FROM memos WHERE id = :id');
        $stmt->execute(['id' => $id]);

        return $stmt->rowCount() > 0;
    }
}
```

---

## 18.4 라우터와 프런트 컨트롤러

### 18.4.1 `src/Router.php`

정규 표현식을 사용해 `/api/memos/{id}` 같은 동적 경로 파라미터를 추출하고 등록된 핸들러를 호출합니다.

```php
<?php

declare(strict_types=1);

namespace App;

final class Router
{
    /** @var list<array{method: string, pattern: string, handler: callable}> */
    private array $routes = [];

    public function add(string $method, string $pattern, callable $handler): void
    {
        $this->routes[] = [
            'method' => strtoupper($method),
            'pattern' => $pattern,
            'handler' => $handler,
        ];
    }

    public function dispatch(string $method, string $path): void
    {
        $upperMethod = strtoupper($method);
        $pathMatched = false;

        foreach ($this->routes as $route) {
            if (preg_match($route['pattern'], $path, $matches) !== 1) {
                continue;
            }

            $pathMatched = true;
            if ($route['method'] !== $upperMethod) {
                continue;
            }

            array_shift($matches);
            ($route['handler'])(...$matches);
            return;
        }

        if ($pathMatched) {
            throw new HttpException(405, '허용되지 않는 HTTP 메서드입니다.');
        }

        throw new HttpException(404, '요청한 경로를 찾을 수 없습니다.');
    }
}
```

경로는 맞지만 메서드가 다를 때 `404`가 아닌 **`405 Method Not Allowed`**를 반환하도록 처리한 점이 포인트입니다.

### 18.4.2 `public/index.php`

입력 파싱·검증, 라우트 등록, 전역 예외 처리를 한 곳에 연결합니다.

```php
<?php

declare(strict_types=1);

require dirname(__DIR__) . '/vendor/autoload.php';

use App\Database;
use App\HttpException;
use App\JsonResponse;
use App\MemoRepository;
use App\Router;

/**
 * @return array{title: string, content: string}
 */
function readMemoPayload(): array
{
    $raw = file_get_contents('php://input');
    if ($raw === false || trim($raw) === '') {
        throw new HttpException(400, '요청 본문이 비어 있습니다.');
    }

    try {
        $data = json_decode($raw, true, 512, JSON_THROW_ON_ERROR);
    } catch (JsonException) {
        throw new HttpException(400, '올바른 JSON 형식이 아닙니다.');
    }

    if (!is_array($data)) {
        throw new HttpException(400, 'JSON 객체가 필요합니다.');
    }

    $title = isset($data['title']) && is_string($data['title']) ? trim($data['title']) : '';
    $content = isset($data['content']) && is_string($data['content']) ? trim($data['content']) : '';

    if ($title === '' || mb_strlen($title) > 100) {
        throw new HttpException(422, 'title은 1자 이상 100자 이하 문자열이어야 합니다.');
    }

    if ($content === '' || mb_strlen($content) > 5000) {
        throw new HttpException(422, 'content는 1자 이상 5000자 이하 문자열이어야 합니다.');
    }

    return ['title' => $title, 'content' => $content];
}

try {
    $pdo = Database::connect(dirname(__DIR__) . '/storage/memos.sqlite');
    $repository = new MemoRepository($pdo);
    $router = new Router();

    $router->add('GET', '#^/api/memos$#', static function () use ($repository): void {
        $q = $_GET['q'] ?? null;
        $memos = $repository->findAll(is_string($q) ? trim($q) : null);
        JsonResponse::send(['data' => $memos]);
    });

    $router->add('GET', '#^/api/memos/(\d+)$#', static function (string $id) use ($repository): void {
        $memo = $repository->findById((int) $id);
        if ($memo === null) {
            throw new HttpException(404, '메모를 찾을 수 없습니다.');
        }
        JsonResponse::send(['data' => $memo]);
    });

    $router->add('POST', '#^/api/memos$#', static function () use ($repository): void {
        $payload = readMemoPayload();
        $created = $repository->create($payload['title'], $payload['content']);
        header('Location: /api/memos/' . $created['id']);
        JsonResponse::send(['data' => $created], 201);
    });

    $router->add('PUT', '#^/api/memos/(\d+)$#', static function (string $id) use ($repository): void {
        $payload = readMemoPayload();
        $updated = $repository->update((int) $id, $payload['title'], $payload['content']);
        if ($updated === null) {
            throw new HttpException(404, '수정할 메모를 찾을 수 없습니다.');
        }
        JsonResponse::send(['data' => $updated]);
    });

    $router->add('DELETE', '#^/api/memos/(\d+)$#', static function (string $id) use ($repository): void {
        if (!$repository->delete((int) $id)) {
            throw new HttpException(404, '삭제할 메모를 찾을 수 없습니다.');
        }
        JsonResponse::send(null, 204);
    });

    $method = $_SERVER['REQUEST_METHOD'] ?? 'GET';
    $path = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH) ?: '/';
    $router->dispatch($method, $path);
} catch (HttpException $e) {
    JsonResponse::error($e->statusCode, $e->getMessage());
} catch (Throwable $e) {
    error_log((string) $e);
    JsonResponse::error(500, '서버 내부 오류가 발생했습니다.');
}
```

> **참고**: `catch (Throwable $e)` 블록에서는 내부 예외 메시지를 클라이언트에게 그대로 노출하지 않고 `error_log()`로 서버 로그에만 기록한 뒤 일반 메시지(`서버 내부 오류가 발생했습니다.`)를 반환합니다.

---

## 18.5 서버 실행 및 동작 검증

PHP 내장 웹 서버로 `public/` 디렉터리를 지정해 실행합니다.

```bash
php -S 127.0.0.1:8080 -t public
```

다른 터미널에서 `curl`로 전체 CRUD 흐름을 확인합니다.

```bash
# 1. 메모 생성 (201 Created)
curl -i -X POST http://127.0.0.1:8080/api/memos \
  -H "Content-Type: application/json" \
  -d '{"title":"첫 메모","content":"PHP 8.3 REST API 테스트입니다."}'

# 2. 목록 조회 (200 OK)
curl -s http://127.0.0.1:8080/api/memos

# 3. 키워드 검색 (200 OK)
curl -s "http://127.0.0.1:8080/api/memos?q=REST"

# 4. 메모 수정 (200 OK)
curl -s -X PUT http://127.0.0.1:8080/api/memos/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"수정된 메모","content":"내용을 업데이트했습니다."}'

# 5. 메모 삭제 (204 No Content)
curl -i -X DELETE http://127.0.0.1:8080/api/memos/1
```

잘못된 요청에 대한 응답도 확인해 보세요.

```bash
# 존재하지 않는 메모 조회 (404 Not Found)
curl -i http://127.0.0.1:8080/api/memos/999

# 유효성 검사 실패 (422 Unprocessable Content)
curl -i -X POST http://127.0.0.1:8080/api/memos \
  -H "Content-Type: application/json" \
  -d '{"title":"","content":"제목이 비어 있습니다."}'
```

---

## 18.6 다음 단계로 확장하기

이 프로젝트를 실무 수준으로 발전시키려면 다음 기능을 차례로 추가해 볼 수 있습니다.

- **인증·인가**: Bearer 토큰(API 키 또는 JWT) 검증을 라우터 앞단에 추가하고, 사용자별 메모 소유권을 검사합니다.
- **페이지네이션**: `GET /api/memos?page=1&limit=20` 쿼리 파라미터를 받아 `LIMIT`/`OFFSET` 및 `total` 메타데이터를 응답합니다.
- **자동화 테스트**: SQLite 인메모리 DB(`:memory:`)로 `MemoRepository` 단위 테스트를 작성해 17장의 PHPUnit·PHPStan 워크플로를 적용합니다.
- **프레임워크 전환**: 이 구조가 익숙해졌다면 Laravel이나 Symfony로 넘어가도 라우팅·미들웨어·컨트롤러·리포지토리 개념이 그대로 이어집니다.

---

## 요약

- 프런트 컨트롤러(`public/index.php`)만 웹 루트에 공개하고 소스 코드와 SQLite DB는 외부에 분리합니다.
- `JsonResponse`, `HttpException`, `Database`, `MemoRepository`, `Router`로 책임을 분리하면 프레임워크 없이도 읽기 쉽고 유지보수하기 좋은 API 서버를 만들 수 있습니다.
- `JSON_THROW_ON_ERROR`·`JSON_UNESCAPED_UNICODE`, Prepared Statement, `mb_strlen()` 입력 검증, HTTP 상태 코드(`200`, `201`, `204`, `400`, `404`, `405`, `422`, `500`)를 일관되게 사용합니다.
- 예상치 못한 예외는 `error_log()`에만 기록하고 응답에는 안전한 일반 오류 메시지만 반환합니다.

---

## 연습문제

1. **부분 수정(`PATCH`) 지원**: `PATCH /api/memos/{id}` 엔드포인트를 추가해 `title` 또는 `content` 중 전달된 필드만 수정되도록 구현해 보세요.
2. **페이지네이션 구현**: `GET /api/memos?page=1&limit=10`을 지원하고, 응답 JSON에 `meta: { page, limit, total }` 정보를 포함시켜 보세요.
3. **인메모리 테스트 작성**: `Database::connect(':memory:')`를 활용해 `MemoRepository`의 생성·조회·수정·삭제·검색을 검증하는 `MemoRepositoryTest`를 PHPUnit으로 작성해 보세요.
4. **API 키 인증 추가**: `Authorization: Bearer <token>` 헤더를 검사해 환경변수(`MEMO_API_KEY`)와 `hash_equals()`로 비교하고, 실패 시 `401 Unauthorized`를 반환하는 검사를 추가해 보세요.
5. **태그 기능 확장**: `tags` 컬럼(또는 `memo_tags` 다대다 테이블)을 추가해 특정 태그가 포함된 메모만 필터링(`?tag=php`)하는 기능을 설계해 보세요.

---

📖 [◀ 이전: 17장. PHPUnit 테스트, PHPStan과 코드 품질](ch17-PHPUnit과PHPStan.md) | [목차](00-목차.md) | [다음: 부록 ▶](appendix-부록.md)
