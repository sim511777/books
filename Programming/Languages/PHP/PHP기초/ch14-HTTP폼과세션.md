# 14장. HTTP 요청·응답, 폼 처리와 세션

📖 [◀ 이전: 13장. 파일 입출력, JSON과 날짜(DateTimeImmutable)](ch13-파일JSON과날짜.md) | [목차](00-목차.md) | [다음: 15장. PDO로 데이터베이스 안전하게 다루기 ▶](ch15-PDO데이터베이스.md)

---

PHP가 오랫동안 웹 백엔드의 핵심 언어로 자리 잡은 이유는 HTTP 요청을 받아 응답을 만드는 과정이 언어 자체에 직관적으로 내장되어 있기 때문입니다. 이번 장에서는 슈퍼글로벌 변수로 요청 데이터를 읽는 법, 상태 코드와 헤더를 제어하는 법, HTML 폼과 **PRG 패턴**, 안전한 파일 업로드, 그리고 쿠키와 세션 관리까지 실무에 바로 쓸 수 있는 흐름을 다룹니다.

## 14.1 HTTP 요청 정보와 슈퍼글로벌

웹 서버가 PHP 스크립트를 실행하면 HTTP 요청에 담긴 정보가 **슈퍼글로벌(superglobal)** 배열에 자동으로 채워집니다. 슈퍼글로벌은 함수 내부에서도 `global` 키워드 없이 접근할 수 있습니다.

| 슈퍼글로벌 | 담기는 정보 |
| --- | --- |
| `$_SERVER` | 요청 메서드, URI, 헤더(`HTTP_*`), 클라이언트 IP 등 서버/요청 메타데이터 |
| `$_GET` | URL 쿼리 스트링(`?page=2&sort=asc`) |
| `$_POST` | `application/x-www-form-urlencoded` 또는 `multipart/form-data` 폼 본문 |
| `$_FILES` | 업로드된 파일의 메타데이터와 임시 경로 |
| `$_COOKIE` | 클라이언트가 보낸 쿠키 |
| `$_SESSION` | 서버 측 세션 저장소의 사용자 데이터 |

### 요청 메서드와 JSON 본문 읽기

REST API처럼 클라이언트가 `Content-Type: application/json`으로 데이터를 보낼 때는 `$_POST`가 **비어 있습니다**. 이때는 `php://input` 스트림에서 원문 본문을 읽어 `json_decode()`로 파싱해야 합니다.

```php
<?php
declare(strict_types=1);

$method = $_SERVER['REQUEST_METHOD'] ?? 'GET';
$path = parse_url($_SERVER['REQUEST_URI'] ?? '/', PHP_URL_PATH) ?: '/';
$contentType = $_SERVER['CONTENT_TYPE'] ?? '';

echo "요청: {$method} {$path}" . PHP_EOL;

if ($method === 'POST' && str_contains($contentType, 'application/json')) {
    $rawBody = file_get_contents('php://input');
    $data = json_decode($rawBody ?: '{}', true, 512, JSON_THROW_ON_ERROR);
    $title = trim((string) ($data['title'] ?? ''));
} else {
    $title = trim((string) ($_POST['title'] ?? ''));
}
```

### 입력값은 절대 신뢰하지 않기

`$_GET`, `$_POST`, `$_COOKIE`, 요청 헤더는 사용자가 얼마든지 조작할 수 있습니다. 값을 꺼낼 때는 항상 null 병합 연산자(`??`)로 기본값을 두고, 타입·범위·형식을 서버에서 다시 검증합니다.

```php
<?php
declare(strict_types=1);

$page = filter_input(INPUT_GET, 'page', FILTER_VALIDATE_INT, [
    'options' => ['default' => 1, 'min_range' => 1],
]);

$email = filter_input(INPUT_POST, 'email', FILTER_VALIDATE_EMAIL);
if ($email === false || $email === null) {
    $errors['email'] = '올바른 이메일 주소를 입력해 주세요.';
}
```

## 14.2 HTTP 응답 제어: 상태 코드, 헤더, 리다이렉트

HTTP 응답은 **상태 코드 + 응답 헤더 + 빈 줄 + 응답 본문** 순서로 전송됩니다. 이 때문에 본문(HTML 출력, `echo`, 심지어 `<?php` 앞의 공백이나 BOM)이 단 한 바이트라도 먼저 출력되면 그 이후에 `header()`나 `setcookie()`, `session_start()`를 호출했을 때 `"headers already sent"` 경고가 발생합니다.

> **참고**: 순수 PHP 파일은 닫는 태그 `?>`를 생략하는 것이 PSR-12 표준입니다. 파일 끝의 불필요한 공백이나 줄바꿈이 먼저 출력되어 헤더 전송이 막히는 사고를 원천적으로 방지할 수 있습니다.

### JSON 응답과 리다이렉트 헬퍼

```php
<?php
declare(strict_types=1);

function sendJson(array $data, int $status = 200): never
{
    http_response_code($status);
    header('Content-Type: application/json; charset=utf-8');
    echo json_encode($data, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);
    exit;
}

function redirect(string $url, int $status = 303): never
{
    http_response_code($status);
    header("Location: {$url}");
    exit;
}
```

반환 타입 `never`는 PHP 8.1+에서 함수가 `exit`하거나 예외를 던져 절대 호출 지점으로 돌아오지 않음을 명시합니다. 특히 `redirect()` 뒤에 `exit;`를 빠뜨리면 리다이렉트 헤더가 나간 뒤에도 아래쪽 코드(예: 관리자 전용 데이터 출력)가 계속 실행되므로 매우 위험합니다.

### 자주 쓰는 HTTP 상태 코드

| 코드 | 의미 | 대표 사용처 |
| --- | --- | --- |
| `200 OK` | 정상 처리 | 조회·일반 응답 |
| `201 Created` | 리소스 생성 완료 | POST 생성 API |
| `302` / `303` | 리다이렉트 | 폼 제출 후 결과 페이지 이동(PRG) |
| `400 Bad Request` | 잘못된 요청 형식 | 깨진 JSON, 필수 값 누락 |
| `401 Unauthorized` | 인증 필요 | 로그인하지 않은 접근 |
| `403 Forbidden` | 권한 없음 | 다른 사용자의 자원 수정 시도 |
| `404 Not Found` | 자원 없음 | 존재하지 않는 URL·게시글 |
| `422 Unprocessable Content` | 유효성 검사 실패 | 이메일 형식 오류, 비밀번호 길이 미달 |

## 14.3 HTML 폼 처리와 PRG 패턴

HTML 폼을 `POST`로 전송한 뒤 서버가 곧바로 HTML을 렌더링해 응답하면, 사용자가 브라우저에서 **새로고침(F5)**을 눌렀을 때 똑같은 `POST` 요청이 다시 전송되어 게시글이나 결제가 중복 등록될 수 있습니다.

이를 방지하는 표준 패턴이 **PRG(Post / Redirect / Get)**입니다.

1. **Post**: 사용자가 폼을 `POST`로 제출합니다. 서버는 입력값을 검증하고 저장합니다.
2. **Redirect**: 성공하면 세션에 짧은 안내 메시지(플래시 메시지)를 담고 `303 See Other`로 결과 페이지에 리다이렉트합니다.
3. **Get**: 브라우저가 새 URL로 `GET` 요청을 보냅니다. 이제 새로고침해도 `GET`만 다시 실행됩니다.

```php
<?php
declare(strict_types=1);

session_start();

$errors = [];
$old = ['name' => '', 'email' => ''];

if (($_SERVER['REQUEST_METHOD'] ?? 'GET') === 'POST') {
    $name = trim((string) ($_POST['name'] ?? ''));
    $email = trim((string) ($_POST['email'] ?? ''));
    $old = ['name' => $name, 'email' => $email];

    if ($name === '' || mb_strlen($name) > 50) {
        $errors['name'] = '이름은 1~50자로 입력해 주세요.';
    }
    if (filter_var($email, FILTER_VALIDATE_EMAIL) === false) {
        $errors['email'] = '유효한 이메일 주소를 입력해 주세요.';
    }

    if ($errors === []) {
        // DB 저장 로직 (15장에서 PDO로 대체)
        $_SESSION['flash'] = "{$name}님의 문의가 정상 접수되었습니다.";
        header('Location: ' . $_SERVER['PHP_SELF'], true, 303);
        exit;
    }
}

$flash = $_SESSION['flash'] ?? null;
unset($_SESSION['flash']);

function e(string $value): string
{
    return htmlspecialchars($value, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}
?>
<!doctype html>
<html lang="ko">
<head>
    <meta charset="utf-8">
    <title>문의하기</title>
</head>
<body>
    <?php if ($flash !== null): ?>
        <p role="status"><?= e($flash) ?></p>
    <?php endif; ?>

    <form method="post" action="">
        <label>
            이름
            <input type="text" name="name" value="<?= e($old['name']) ?>">
        </label>
        <?php if (isset($errors['name'])): ?>
            <p><?= e($errors['name']) ?></p>
        <?php endif; ?>

        <label>
            이메일
            <input type="email" name="email" value="<?= e($old['email']) ?>">
        </label>
        <?php if (isset($errors['email'])): ?>
            <p><?= e($errors['email']) ?></p>
        <?php endif; ?>

        <button type="submit">전송</button>
    </form>
</body>
</html>
```

사용자 입력을 HTML에 다시 출력할 때는 항상 `htmlspecialchars(..., ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`를 통과시켜야 합니다. 이 방어 기법(XSS 방지)과 CSRF 토큰은 16장에서 훨씬 깊이 다룹니다.

## 14.4 파일 업로드 안전하게 처리하기

파일 업로드 폼은 반드시 `method="post"`와 `enctype="multipart/form-data"` 속성을 함께 지정해야 합니다.

```html
<form method="post" enctype="multipart/form-data" action="/upload.php">
    <input type="file" name="avatar" accept="image/png,image/jpeg,image/webp">
    <button type="submit">업로드</button>
</form>
```

업로드된 파일은 먼저 `$_FILES['avatar']['tmp_name']`에 임시 파일로 저장됩니다. 보안을 위해 다음 다섯 가지를 반드시 서버에서 검사해야 합니다.

1. `$_FILES['avatar']['error'] === UPLOAD_ERR_OK` 여부 확인
2. 파일 크기 상한 검사
3. 확장자나 클라이언트 `type`이 아니라 `finfo`로 **실제 파일 내용(MIME 타입)** 검사
4. 원본 파일명을 버리고 `bin2hex(random_bytes(16))`으로 무작위 파일명 생성
5. `rename()` 대신 `move_uploaded_file()`로 웹 루트 밖 또는 실행 권한이 없는 저장소에 이동

```php
<?php
declare(strict_types=1);

function handleImageUpload(array $file, string $uploadDir): string
{
    if (($file['error'] ?? UPLOAD_ERR_NO_FILE) !== UPLOAD_ERR_OK) {
        throw new RuntimeException('파일 업로드 중 오류가 발생했습니다.');
    }

    $maxBytes = 2 * 1024 * 1024; // 2MB
    if (($file['size'] ?? 0) > $maxBytes) {
        throw new InvalidArgumentException('파일 크기는 2MB 이하만 허용됩니다.');
    }

    $finfo = new finfo(FILEINFO_MIME_TYPE);
    $mime = $finfo->file($file['tmp_name']);
    $allowed = [
        'image/jpeg' => 'jpg',
        'image/png' => 'png',
        'image/webp' => 'webp',
    ];

    if (!isset($allowed[$mime])) {
        throw new InvalidArgumentException('JPG, PNG, WEBP 이미지만 업로드할 수 있습니다.');
    }

    if (!is_dir($uploadDir) && !mkdir($uploadDir, 0755, true) && !is_dir($uploadDir)) {
        throw new RuntimeException('업로드 디렉터리를 생성할 수 없습니다.');
    }

    $filename = bin2hex(random_bytes(16)) . '.' . $allowed[$mime];
    $destination = rtrim($uploadDir, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . $filename;

    if (!move_uploaded_file($file['tmp_name'], $destination)) {
        throw new RuntimeException('업로드 파일 저장에 실패했습니다.');
    }

    return $filename;
}
```

## 14.5 쿠키와 세션 관리

HTTP는 기본적으로 상태를 기억하지 않는(stateless) 프로토콜입니다. 로그인 상태나 장바구니처럼 요청 간에 상태를 유지하려면 **쿠키**와 **세션**을 사용합니다.

- **쿠키**: 브라우저에 저장되는 작은 키-값 데이터입니다. 사용자가 직접 수정할 수 있으므로 민감한 정보나 권한 정보는 저장하지 않습니다.
- **세션**: 실제 데이터는 서버에 저장하고, 브라우저에는 세션 ID만 쿠키로 내려보냅니다.

### 안전한 쿠키 설정

```php
<?php
declare(strict_types=1);

setcookie('theme', 'dark', [
    'expires' => time() + 60 * 60 * 24 * 30, // 30일
    'path' => '/',
    'secure' => true,      // HTTPS 연결에서만 전송
    'httponly' => true,    // JavaScript document.cookie 접근 차단
    'samesite' => 'Lax',   // 기본적인 CSRF 완화
]);
```

> **참고**: 로컬 개발 환경(`http://localhost`)에서 HTTPS가 아닌 상태로 테스트하면 `secure => true`인 쿠키가 저장되지 않습니다. 개발 환경에서는 `!empty($_SERVER['HTTPS'])` 조건으로 동적으로 설정하면 편리합니다.

### 안전한 세션 시작, 로그인, 로그아웃

로그인에 성공하면 반드시 `session_regenerate_id(true)`를 호출해 기존 세션 ID를 폐기하고 새 ID를 발급해야 합니다. 이를 빠뜨리면 공격자가 미리 심어 둔 세션 ID를 탈취하는 **세션 고정(Session Fixation)** 공격에 노출됩니다.

```php
<?php
declare(strict_types=1);

function startSecureSession(): void
{
    if (session_status() === PHP_SESSION_ACTIVE) {
        return;
    }

    $isHttps = !empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off';

    session_set_cookie_params([
        'lifetime' => 0,
        'path' => '/',
        'secure' => $isHttps,
        'httponly' => true,
        'samesite' => 'Lax',
    ]);

    session_start();
}

function loginUser(int $userId, string $role): void
{
    startSecureSession();
    session_regenerate_id(true);
    $_SESSION['user_id'] = $userId;
    $_SESSION['role'] = $role;
    $_SESSION['logged_in_at'] = time();
}

function logoutUser(): void
{
    startSecureSession();
    $_SESSION = [];

    if (ini_get('session.use_cookies')) {
        $params = session_get_cookie_params();
        setcookie(
            session_name(),
            '',
            [
                'expires' => time() - 42000,
                'path' => $params['path'],
                'domain' => $params['domain'],
                'secure' => $params['secure'],
                'httponly' => $params['httponly'],
                'samesite' => $params['samesite'] ?: 'Lax',
            ]
        );
    }

    session_destroy();
}
```

다음 장에서는 메모리가 아닌 실제 데이터베이스에 데이터를 안전하게 저장하고 조회하기 위해 **PDO와 Prepared Statement**를 배웁니다.

## 요약

- `$_GET`, `$_POST`, `$_COOKIE`, `$_SERVER`는 모두 신뢰할 수 없는 외부 입력이므로 기본값과 서버 측 검증을 반드시 거칩니다. JSON 본문은 `php://input`에서 읽습니다.
- 응답 헤더(`header()`, `setcookie()`, `session_start()`)는 본문 출력 전에 호출해야 하며, 리다이렉트 직후에는 항상 `exit`로 실행을 종료합니다.
- 폼 제출 후 중복 요청을 막으려면 **PRG(Post/Redirect/Get)** 패턴과 플래시 메시지를 사용합니다.
- 파일 업로드는 `UPLOAD_ERR_OK`, 크기 제한, `finfo` MIME 검증, `random_bytes()` 파일명 재생성, `move_uploaded_file()`의 다섯 단계를 모두 지킵니다.
- 세션 쿠키는 `httponly`, `samesite`, `secure` 옵션을 설정하고, 로그인 시 `session_regenerate_id(true)`로 세션 고정 공격을 방어합니다.

## 연습문제

1. `php -S localhost:8000` 내장 서버를 실행하고, `GET /hello?name=철수` 요청을 받으면 `{"message": "안녕하세요, 철수님!"}` JSON을 반환하는 스크립트를 작성해 보세요.
2. PRG 패턴을 적용한 간단한 **한 줄 메모장** 폼 페이지를 만들고, 제출 직후 새로고침해도 같은 메모가 중복 저장되지 않는지 확인해 보세요.
3. 14.4절의 `handleImageUpload()` 함수를 확장해 업로드된 파일의 가로·세로 해상도를 `getimagesize()`로 확인하고 4000×4000 픽셀을 초과하면 거부하도록 만들어 보세요.
4. `startSecureSession()`, `loginUser()`, `logoutUser()` 함수를 이용해 로그인 상태를 유지하는 3개의 페이지(`login.php`, `me.php`, `logout.php`)를 구성해 보세요.
5. `header()` 호출 전에 `echo`가 실행되면 어떤 경고가 발생하는지 직접 재현해 보고, 순수 PHP 파일에서 `?>`를 생략해야 하는 이유를 설명해 보세요.

---

📖 [◀ 이전: 13장. 파일 입출력, JSON과 날짜(DateTimeImmutable)](ch13-파일JSON과날짜.md) | [목차](00-목차.md) | [다음: 15장. PDO로 데이터베이스 안전하게 다루기 ▶](ch15-PDO데이터베이스.md)
