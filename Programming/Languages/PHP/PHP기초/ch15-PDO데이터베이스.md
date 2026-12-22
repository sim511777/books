# 15장. PDO로 데이터베이스 안전하게 다루기

📖 [◀ 이전: 14장. HTTP 요청·응답, 폼 처리와 세션](ch14-HTTP폼과세션.md) | [목차](00-목차.md) | [다음: 16장. 웹 보안 기초(XSS, CSRF, SQL 인젝션) ▶](ch16-웹보안기초.md)

---

실제 서비스 데이터는 파일 하나가 아니라 관계형 데이터베이스(RDBMS)에 저장합니다. PHP는 **PDO(PHP Data Objects)**라는 표준 데이터베이스 추상화 계층을 기본 제공합니다. MySQL/MariaDB, PostgreSQL, SQLite 중 어떤 DB를 쓰더라도 거의 동일한 API로 안전하게 쿼리를 실행하고 트랜잭션을 관리할 수 있습니다.

## 15.1 PDO 연결과 필수 옵션

PDO 연결은 **DSN(Data Source Name)** 문자열과 사용자 이름, 비밀번호, 그리고 옵션 배열로 생성합니다.

| 데이터베이스 | DSN 예시 |
| --- | --- |
| SQLite (파일) | `sqlite:/path/to/app.db` |
| SQLite (메모리) | `sqlite::memory:` |
| MySQL / MariaDB | `mysql:host=127.0.0.1;port=3306;dbname=app;charset=utf8mb4` |
| PostgreSQL | `pgsql:host=127.0.0.1;port=5432;dbname=app` |

실무에서는 아래 세 가지 옵션을 **필수로** 지정합니다.

```php
<?php
declare(strict_types=1);

function createPdo(): PDO
{
    $dsn = getenv('DB_DSN') ?: 'sqlite:' . __DIR__ . '/data/app.sqlite';
    $user = getenv('DB_USER') ?: null;
    $pass = getenv('DB_PASS') ?: null;

    return new PDO($dsn, $user, $pass, [
        // 1. SQL 오류를 침묵시키지 않고 PDOException으로 즉시 던지기
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        // 2. 기본적으로 연관 배열로 결과 반환 (숫자/문자 중복 키 방지)
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        // 3. 드라이버가 지원하는 진짜 네이티브 Prepared Statement 사용
        PDO::ATTR_EMULATE_PREPARES => false,
    ]);
}
```

- `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION`: PHP 8부터 기본값이지만, 명시해 두면 의도가 분명해집니다.
- `PDO::ATTR_EMULATE_PREPARES => false`: PDO가 클라이언트에서 문자열을 치환해 에뮬레이션하는 대신, DB 엔진의 실제 Prepared Statement 기능을 사용하도록 강제합니다.
- MySQL DSN에는 반드시 `charset=utf8mb4`를 넣어 이모지와 한글이 깨지지 않게 합니다.
- DB 접속 정보는 코드에 직접 적지 않고 환경 변수(`getenv()`)로 분리합니다.

> **참고**: MySQL/MariaDB를 사용할 때는 연결 오류 발생 시 스택 트레이스에 비밀번호가 노출될 수 있으므로 프로덕션 환경에서는 `display_errors = Off`를 유지하고 예외를 로그 파일에만 기록해야 합니다.

## 15.2 SQL 인젝션 위험과 Prepared Statement

사용자 입력을 문자열 결합으로 SQL에 그대로 넣는 코드는 웹 애플리케이션에서 가장 치명적인 취약점 중 하나인 **SQL 인젝션(SQL Injection)**을 일으킵니다.

```php
<?php
declare(strict_types=1);

// 절대 금지: 문자열 보간으로 SQL 조립
$email = $_POST['email']; // 공격자가 "' OR '1'='1" 입력 시 전체 회원 조회!
$sql = "SELECT id, name FROM users WHERE email = '{$email}'";
$stmt = $pdo->query($sql); // 매우 위험
```

이 문제를 근본적으로 해결하는 방법이 **Prepared Statement(준비된 문장)**입니다.

![PDO Prepared Statement 보안 모델](images/ch15-pdo-prepared.svg)

위 그림처럼 Prepared Statement는 실행을 두 단계로 분리합니다.

1. `prepare()`: 값 자리에 플레이스홀더(`:email` 또는 `?`)를 둔 SQL **구조만** DB 엔진에 먼저 보내 컴파일합니다.
2. `execute()`: 사용자 입력값을 **순수한 데이터(리터럴)**로 따로 전달합니다. DB 엔진은 이 값을 절대 SQL 명령어로 해석하지 않습니다.

### 이름 기반 vs 위치 기반 플레이스홀더

```php
<?php
declare(strict_types=1);

// 이름 기반(Named) 플레이스홀더 — 파라미터가 많을 때 가독성이 좋음
$stmt = $pdo->prepare('SELECT id, name, email FROM users WHERE email = :email AND active = :active');
$stmt->execute([
    ':email' => 'jimin@example.com',
    ':active' => 1,
]);
$user = $stmt->fetch();

// 위치 기반(Positional) 플레이스홀더 — 파라미터가 적고 간결할 때 유용
$stmt = $pdo->prepare('SELECT id, name FROM users WHERE id = ?');
$stmt->execute([42]);
$one = $stmt->fetch();
```

### `LIMIT`, `LIKE`, `ORDER BY`의 주의사항

Prepared Statement는 **값(리터럴)** 자리에만 사용할 수 있습니다.

- `LIMIT`/`OFFSET`에 정수를 넘길 때 일부 드라이버는 문자열 바인딩을 거부하므로 `bindValue(':limit', $limit, PDO::PARAM_INT)`를 명시합니다.
- `LIKE` 검색의 `%` 와일드카드는 SQL이 아니라 바인딩하는 값 쪽에 붙입니다.
- 테이블명, 컬럼명, 정렬 방향(`ASC`/`DESC`)은 플레이스홀더로 바인딩할 수 없으므로 반드시 **화이트리스트(`match` 표현식)**로 검증한 뒤 SQL에 넣습니다.

```php
<?php
declare(strict_types=1);

$sortInput = $_GET['sort'] ?? 'created_at';
$dirInput = $_GET['dir'] ?? 'desc';

$orderColumn = match ($sortInput) {
    'title' => 'title',
    'created_at' => 'created_at',
    default => 'created_at',
};

$orderDir = match (strtolower($dirInput)) {
    'asc' => 'ASC',
    default => 'DESC',
};

$keyword = trim((string) ($_GET['q'] ?? ''));
$limit = max(1, min(100, (int) ($_GET['limit'] ?? 20)));

$stmt = $pdo->prepare(
    "SELECT id, title, created_at
     FROM articles
     WHERE title LIKE :keyword
     ORDER BY {$orderColumn} {$orderDir}
     LIMIT :limit"
);
$stmt->bindValue(':keyword', "%{$keyword}%", PDO::PARAM_STR);
$stmt->bindValue(':limit', $limit, PDO::PARAM_INT);
$stmt->execute();

$articles = $stmt->fetchAll();
```

## 15.3 CRUD 쿼리 작성과 데이터 조회

이제 Create, Read, Update, Delete 네 가지 기본 연산을 익혀 보겠습니다.

```php
<?php
declare(strict_types=1);

// CREATE: INSERT + lastInsertId()
$insert = $pdo->prepare(
    'INSERT INTO users (name, email) VALUES (:name, :email)'
);
$insert->execute([
    ':name' => '김지민',
    ':email' => 'jimin@example.com',
]);
$newId = (int) $pdo->lastInsertId();

// READ (단일 행): fetch() — 결과가 없으면 false 반환
$selectOne = $pdo->prepare('SELECT id, name, email FROM users WHERE id = :id');
$selectOne->execute([':id' => $newId]);
$row = $selectOne->fetch();
if ($row === false) {
    echo '사용자를 찾을 수 없습니다.' . PHP_EOL;
}

// READ (단일 값): fetchColumn()
$count = (int) $pdo->query('SELECT COUNT(*) FROM users')->fetchColumn();

// UPDATE: rowCount()로 영향받은 행 수 확인
$update = $pdo->prepare('UPDATE users SET name = :name WHERE id = :id');
$update->execute([
    ':name' => '김지민(수정)',
    ':id' => $newId,
]);
$updatedRows = $update->rowCount();

// DELETE
$delete = $pdo->prepare('DELETE FROM users WHERE id = :id');
$delete->execute([':id' => $newId]);
$deletedRows = $delete->rowCount();
```

### 동적 `IN (...)` 절 안전하게 만들기

배열 길이만큼 `?` 플레이스홀더를 생성해 바인딩하면 `IN` 절도 SQL 인젝션 없이 깔끔하게 처리할 수 있습니다.

```php
<?php
declare(strict_types=1);

/** @param list<int> $ids */
function findUsersByIds(PDO $pdo, array $ids): array
{
    if ($ids === []) {
        return [];
    }

    $placeholders = implode(', ', array_fill(0, count($ids), '?'));
    $stmt = $pdo->prepare("SELECT id, name, email FROM users WHERE id IN ({$placeholders})");
    $stmt->execute($ids);

    return $stmt->fetchAll();
}
```

## 15.4 트랜잭션으로 데이터 일관성 지키기

계좌 이체처럼 **두 개 이상의 변경 쿼리가 모두 성공하거나 모두 취소되어야 하는 작업**은 반드시 트랜잭션으로 묶어야 합니다. `beginTransaction()`으로 시작해 모든 쿼리가 성공하면 `commit()`, 중간에 하나라도 예외가 발생하면 `rollBack()`을 호출해 원래 상태로 되돌립니다.

```php
<?php
declare(strict_types=1);

function transferMoney(PDO $pdo, int $fromId, int $toId, int $amount): void
{
    if ($amount <= 0) {
        throw new InvalidArgumentException('이체 금액은 0보다 커야 합니다.');
    }

    $pdo->beginTransaction();
    try {
        $withdraw = $pdo->prepare(
            'UPDATE accounts SET balance = balance - :amount
             WHERE id = :id AND balance >= :amount'
        );
        $withdraw->execute([':amount' => $amount, ':id' => $fromId]);

        if ($withdraw->rowCount() !== 1) {
            throw new RuntimeException('출금 계좌가 없거나 잔액이 부족합니다.');
        }

        $deposit = $pdo->prepare(
            'UPDATE accounts SET balance = balance + :amount WHERE id = :id'
        );
        $deposit->execute([':amount' => $amount, ':id' => $toId]);

        if ($deposit->rowCount() !== 1) {
            throw new RuntimeException('입금 계좌를 찾을 수 없습니다.');
        }

        $pdo->commit();
    } catch (Throwable $e) {
        if ($pdo->inTransaction()) {
            $pdo->rollBack();
        }
        throw $e;
    }
}
```

> **참고**: MySQL/MariaDB에서는 `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE` 같은 DDL 문을 트랜잭션 안에서 실행하면 암묵적 커밋(implicit commit)이 발생해 `rollBack()`이 동작하지 않습니다. DDL은 항상 별도 마이그레이션 단계에서 실행하세요.

## 15.5 저장소(Repository) 패턴으로 코드 분리하기

컨트롤러나 스크립트 여기저기에 SQL이 흩어져 있으면 유지보수와 테스트가 어려워집니다. 데이터 접근 로직을 전용 **저장소(Repository)** 클래스로 모으면 비즈니스 로직과 SQL이 깔끔하게 분리됩니다. 아래 예제는 SQLite 인메모리 DB를 사용해 별도 서버 설치 없이 바로 실행해 볼 수 있습니다.

```php
<?php
declare(strict_types=1);

readonly class Todo
{
    public function __construct(
        public int $id,
        public string $title,
        public bool $done,
        public DateTimeImmutable $createdAt,
    ) {}
}

final class TodoRepository
{
    public function __construct(private readonly PDO $pdo) {}

    public function migrate(): void
    {
        $this->pdo->exec(
            'CREATE TABLE IF NOT EXISTS todos (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title TEXT NOT NULL,
                done INTEGER NOT NULL DEFAULT 0,
                created_at TEXT NOT NULL
            )'
        );
    }

    public function create(string $title): Todo
    {
        $now = new DateTimeImmutable('now', new DateTimeZone('UTC'));
        $stmt = $this->pdo->prepare(
            'INSERT INTO todos (title, done, created_at) VALUES (:title, 0, :created_at)'
        );
        $stmt->execute([
            ':title' => $title,
            ':created_at' => $now->format(DATE_ATOM),
        ]);

        return new Todo(
            id: (int) $this->pdo->lastInsertId(),
            title: $title,
            done: false,
            createdAt: $now,
        );
    }

    /** @return list<Todo> */
    public function all(): array
    {
        $stmt = $this->pdo->query('SELECT id, title, done, created_at FROM todos ORDER BY id ASC');
        $rows = $stmt->fetchAll();

        return array_map(
            static fn(array $row): Todo => new Todo(
                id: (int) $row['id'],
                title: (string) $row['title'],
                done: (bool) $row['done'],
                createdAt: new DateTimeImmutable((string) $row['created_at']),
            ),
            $rows
        );
    }

    public function markDone(int $id): bool
    {
        $stmt = $this->pdo->prepare('UPDATE todos SET done = 1 WHERE id = :id');
        $stmt->execute([':id' => $id]);
        return $stmt->rowCount() === 1;
    }
}

$pdo = new PDO('sqlite::memory:', null, null, [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES => false,
]);

$repo = new TodoRepository($pdo);
$repo->migrate();

$first = $repo->create('PDO Prepared Statement 복습하기');
$repo->create('16장 웹 보안 기초 읽기');
$repo->markDone($first->id);

foreach ($repo->all() as $todo) {
    $mark = $todo->done ? '[x]' : '[ ]';
    echo "{$mark} #{$todo->id} {$todo->title}" . PHP_EOL;
}
```

실행 결과:

```text
[x] #1 PDO Prepared Statement 복습하기
[ ] #2 16장 웹 보안 기초 읽기
```

이 구조는 17장에서 PHPUnit 단위·통합 테스트를 작성할 때와 18장의 REST JSON API 메모 서버를 구축할 때 그대로 활용됩니다. 다음 장에서는 SQL 인젝션을 넘어 **XSS**, **CSRF**, 비밀번호 해싱 등 웹 보안의 필수 원칙을 종합적으로 정리합니다.

## 요약

- PDO 연결 시에는 `ERRMODE_EXCEPTION`, `DEFAULT_FETCH_MODE => FETCH_ASSOC`, `EMULATE_PREPARES => false` 세 가지 옵션을 기본으로 지정하고, 접속 정보는 환경 변수로 분리합니다.
- SQL 인젝션을 막으려면 사용자 입력을 절대 SQL 문자열에 결합하지 말고 `prepare()`와 `execute()`로 쿼리 구조와 데이터를 분리합니다.
- `LIMIT`은 `PDO::PARAM_INT`로 바인딩하고, 컬럼명·정렬 방향 등 SQL 식별자는 반드시 `match` 화이트리스트로 검증합니다.
- 여러 변경 쿼리를 원자적으로 처리할 때는 `beginTransaction()`, `commit()`, `catch` 블록 내 `inTransaction()` 확인 후 `rollBack()` 패턴을 사용합니다.
- Repository 패턴으로 SQL을 전용 클래스에 모아 두면 코드의 응집도와 테스트 가능성이 크게 높아집니다.

## 연습문제

1. SQLite 파일 DB에 `users(id, name, email UNIQUE, created_at)` 테이블을 생성하고, 중복 이메일을 `INSERT`했을 때 발생하는 `PDOException`을 잡아 사용자 친화적인 메시지로 변환하는 코드를 작성해 보세요.
2. `TodoRepository`에 `findById(int $id): ?Todo`와 `delete(int $id): bool` 메서드를 추가해 보세요.
3. `TodoRepository`에 키워드 검색(`search(string $keyword, string $sort, int $limit): array`) 메서드를 추가하되, `LIKE` 바인딩, `match` 화이트리스트, `PDO::PARAM_INT`를 모두 적용해 보세요.
4. `transferMoney()` 예제를 SQLite 인메모리 DB에서 직접 실행해 잔액이 부족할 때 두 계좌 모두 원래 잔액을 유지하는지(롤백되는지) 검증해 보세요.
5. `IN` 절 동적 플레이스홀더 함수 `findUsersByIds()`에 빈 배열 `[]`을 넘겼을 때 SQL 문법 오류가 나지 않도록 처리해야 하는 이유를 설명하고, 실제 결과도 확인해 보세요.

---

📖 [◀ 이전: 14장. HTTP 요청·응답, 폼 처리와 세션](ch14-HTTP폼과세션.md) | [목차](00-목차.md) | [다음: 16장. 웹 보안 기초(XSS, CSRF, SQL 인젝션) ▶](ch16-웹보안기초.md)
