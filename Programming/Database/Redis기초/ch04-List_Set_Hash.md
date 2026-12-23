# 4장. List, Set, Hash

[◀ 이전: 3장. String과 TTL 기초](ch03-String과TTL기초.md) | [📖 목차](00-목차.md) | [다음: 5장. Sorted Set과 랭킹 ▶](ch05-SortedSet과랭킹.md)

String은 단일 값을 저장하기에 훌륭하지만, 실무에서 다루는 데이터는 단순한 문자열보다 목록(List), 중복 없는 집합(Set), 여러 필드를 묶은 객체(Hash)인 경우가 훨씬 많습니다. String 하나에 JSON을 통째로 직렬화해 넣으면 특정 필드 하나만 수정하려 해도 전체를 읽고, 역직렬화하고, 수정한 뒤 다시 직렬화해 덮어써야 합니다.

이번 장에서는 Redis의 대표적인 컬렉션 자료구조인 **List**, **Set**, **Hash**의 내부 구조, 핵심 명령어, 실전 활용 패턴을 살펴봅니다. 특히 Hash에서는 Redis 7.4에서 도입된 **Hash 필드별 만료(Hash Field Expiration)** 기능까지 다룹니다.

---

## 4.1 List: 순서가 있는 큐와 스택

Redis의 **List**는 삽입 순서를 유지하는 문자열의 이중 연결 리스트(실제로는 압축된 `quicklist` 구조)입니다. 양쪽 끝(`head`와 `tail`)에서의 삽입과 삭제가 모두 $O(1)$ 시간 복잡도로 매우 빠르기 때문에 **큐(Queue)**, **스택(Stack)**, **최근 활동 로그(Recent Feed)** 구현에 자주 쓰입니다.

### 내부 구조: listpack과 quicklist

Redis 초기에는 일반 이중 연결 리스트(`linkedlist`)와 연속 메모리 구조(`ziplist`)를 전환해 사용했으나, 최신 Redis(7.x 이상)에서는 **`quicklist`**를 사용합니다. `quicklist`는 각 노드가 **`listpack`**(기존 `ziplist`의 연쇄 갱신 문제를 해결한 압축 리스트)으로 이루어진 이중 연결 리스트입니다.

- **장점**: 포인터 오버헤드를 크게 줄이면서도 양 끝의 $O(1)$ 삽입/삭제 성능을 유지합니다.
- **주의**: 중간 인덱스 접근(`LINDEX`, `LSET`)이나 긴 범위 조회(`LRANGE`)는 $O(N)$이 걸리므로 List를 배열처럼 임의 접근 용도로 쓰지 않아야 합니다.

### 핵심 명령어

```bash
# 오른쪽(tail) / 왼쪽(head) 삽입
redis-cli RPUSH queue:email "job:101" "job:102" "job:103"
(integer) 3

redis-cli LPUSH queue:email "job:100"
(integer) 4

# 범위 조회 (0부터 -1까지 전체 조회)
redis-cli LRANGE queue:email 0 -1
1) "job:100"
2) "job:101"
3) "job:102"
4) "job:103"

# 왼쪽/오른쪽 꺼내기 (Queue: RPUSH + LPOP, Stack: LPUSH + LPOP)
redis-cli LPOP queue:email
"job:100"

redis-cli RPOP queue:email
"job:103"

# 블로킹 팝 (데이터가 들어올 때까지 최대 5초 대기, 0은 무기한 대기)
redis-cli BLPOP queue:email 5
1) "queue:email"
2) "job:101"

# 길이 확인
redis-cli LLEN queue:email
(integer) 1

# 고정 크기 유지 (최근 100개 로그만 남기기)
redis-cli LPUSH logs:user:42 "2026-12-23 login"
redis-cli LTRIM logs:user:42 0 99
OK
```

| 패턴 | 삽입 명령 | 조회/소비 명령 | 특징 |
| :--- | :--- | :--- | :--- |
| **FIFO 큐** | `RPUSH` | `LPOP` / `BLPOP` | 작업 대기열, 비동기 이메일 발송 |
| **LIFO 스택** | `LPUSH` | `LPOP` | 실행 취소(Undo) 이력, 최근 방문 페이지 |
| **고정 길이 피드** | `LPUSH` + `LTRIM` | `LRANGE 0 19` | 최근 검색어, 최근 알림 N개 유지 |
| **원자적 이동 큐** | `RPUSH` | `LMOVE` / `BLMOVE` | 작업 처리 중 장애 복구용 백업 큐 이동 |

### 실전 예제: Python 기반 안전한 작업 큐(Worker)

단순히 `BLPOP`만 사용하면 워커가 메시지를 꺼낸 직후 비정상 종료될 때 작업이 유실됩니다. Redis 6.2부터 도입된 **`BLMOVE`**를 사용하면 대기 큐에서 작업을 꺼내는 동시에 `processing` 큐로 원자적으로 이동할 수 있습니다.

```python
import json
import time
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

PENDING_KEY = "queue:orders:pending"
PROCESSING_KEY = "queue:orders:processing"

def enqueue_order(order_id: str, amount: int) -> None:
    payload = json.dumps({"order_id": order_id, "amount": amount})
    r.rpush(PENDING_KEY, payload)

def worker_loop() -> None:
    print("주문 처리 워커 시작...")
    while True:
        # pending의 왼쪽(head)에서 꺼내 processing의 오른쪽(tail)으로 원자적 이동
        item = r.blmove(
            first_list=PENDING_KEY,
            second_list=PROCESSING_KEY,
            timeout=5,
            src="LEFT",
            dest="RIGHT",
        )
        if item is None:
            continue

        order = json.loads(item)
        try:
            print(f"처리 중: {order['order_id']} ({order['amount']}원)")
            time.sleep(0.2)  # 실제 결제/재고 처리 로직
            # 처리 완료 시 processing 큐에서 제거
            r.lrem(PROCESSING_KEY, 1, item)
            print(f"완료: {order['order_id']}")
        except Exception as exc:
            print(f"실패: {order['order_id']} -> {exc}")
            # 재처리를 위해 pending으로 되돌리거나 별도 DLQ(Dead Letter Queue)로 이동
            r.lrem(PROCESSING_KEY, 1, item)
            r.rpush("queue:orders:dlq", item)

if __name__ == "__main__":
    enqueue_order("ORD-1001", 29000)
    enqueue_order("ORD-1002", 54000)
    worker_loop()
```

> **Tip**: 메시지 유실 방지와 소비자 그룹(Consumer Group), ACK 기반 재처리가 본격적으로 필요하다면 List 대신 11장에서 다루는 **Redis Streams**를 사용하는 것이 적합합니다.

---

## 4.2 Set: 중복 없는 집합과 집합 연산

**Set**은 **순서가 없고 중복을 허용하지 않는** 문자열 집합입니다. 특정 요소가 집합에 존재하는지 확인(`SISMEMBER`)하거나 추가/삭제(`SADD`/`SREM`)하는 연산이 모두 $O(1)$입니다.

### 내부 구조: intset, listpack, hashtable

Redis Set은 저장하는 데이터 특성에 따라 메모리를 절약하는 내부 인코딩을 자동으로 선택합니다.

- **`intset`**: 모든 원소가 정수이고 개수(`set-max-intset-entries`, 기본 512) 이하일 때 사용합니다. 정렬된 정수 배열로 메모리를 극도로 아낍니다.
- **`listpack`**: Redis 7.2부터 도입되었으며, 원소가 모두 문자열이고 개수(`set-max-listpack-entries`, 기본 128) 및 크기 제한 이내일 때 사용합니다.
- **`hashtable`**: 위 조건을 벗어나면 일반 해시 테이블로 전환됩니다.

### 핵심 명령어

```bash
# 요소 추가 (이미 존재하는 값은 무시됨)
redis-cli SADD post:101:tags "redis" "database" "cache" "redis"
(integer) 3

redis-cli SADD post:102:tags "redis" "nosql" "performance"
(integer) 3

# 멤버 존재 여부 확인 O(1)
redis-cli SISMEMBER post:101:tags "cache"
(integer) 1

# 다중 멤버 존재 여부 확인 (Redis 6.2+)
redis-cli SMISMEMBER post:101:tags "redis" "mysql" "cache"
1) (integer) 1
2) (integer) 0
3) (integer) 1

# 원소 개수 확인 O(1)
redis-cli SCARD post:101:tags
(integer) 3

# 집합 연산: 교집합(SINTER), 합집합(SUNION), 차집합(SDIFF)
redis-cli SINTER post:101:tags post:102:tags
1) "redis"

redis-cli SUNION post:101:tags post:102:tags
1) "redis"
2) "database"
3) "cache"
4) "nosql"
5) "performance"

redis-cli SDIFF post:101:tags post:102:tags
1) "database"
2) "cache"

# 교집합 개수만 계산 (Redis 7.0+, 대용량에서 메모리 절약)
redis-cli SINTERCARD 2 post:101:tags post:102:tags
(integer) 1

# 무작위 추첨 (중복 없이 2명 뽑기, 원소 유지)
redis-cli SADD event:raffle "user:1" "user:2" "user:3" "user:4"
redis-cli SRANDMEMBER event:raffle 2
1) "user:3"
2) "user:1"

# 무작위 추출 및 제거 (중복 당첨 방지)
redis-cli SPOP event:raffle 1
1) "user:2"
```

### 실전 활용 사례와 대용량 조회 주의사항

Set은 다음과 같은 문제에 매우 깔끔하게 들어맞습니다.

- **게시글 태그 및 역색인**: `post:{id}:tags`와 `tag:{name}:posts`를 함께 유지하면 태그별 게시글 교집합 검색이 즉시 가능합니다.
- **팔로우 / 공통 친구 계산**: `SINTER user:A:following user:B:following`으로 공통 팔로우 목록을 구합니다.
- **좋아요 / 중복 참여 방지**: `SADD article:50:likes user:123`의 반환값이 `1`이면 새로 좋아요를 누른 것이고, `0`이면 이미 누른 상태입니다.

> **주의 (`SMEMBERS` vs `SSCAN`)**: Set에 원소가 수십만 개 이상 들어 있다면 `SMEMBERS`는 단일 스레드를 오래 블로킹하고 응답 버퍼 메모리를 폭증시킵니다. 운영 환경에서는 반드시 `SSCAN`으로 커서 기반 분할 조회를 수행하세요.

```bash
# 커서 기반 안전한 순회 (한 번에 대략 100개씩)
redis-cli SSCAN post:101:tags 0 COUNT 100
1) "0"
2) 1) "redis"
   2) "database"
   3) "cache"
```

---

## 4.3 Hash: 객체 저장과 부분 업데이트

**Hash**는 하나의 키 아래에 여러 개의 `field -> value` 쌍을 저장하는 자료구조입니다. 관계형 데이터베이스의 **행(Row)**이나 Python의 `dict`, Java의 `Map`을 그대로 옮겨 놓은 것과 같습니다.

### String(JSON) vs Hash 비교

| 비교 항목 | String (JSON 직렬화) | Hash (`field -> value`) |
| :--- | :--- | :--- |
| **단일 필드 수정** | 전체 읽기 → 역직렬화 → 수정 → 재직렬화 → 쓰기 | `HSET user:1 name "Kim"` ($O(1)$) |
| **단일 필드 증가** | 동시성 제어(Watch/Lua) 필요 | `HINCRBY user:1 points 10` (원자적) |
| **중첩 객체 표현** | 자연스럽게 표현 가능 | 평면(Flat) 구조만 기본 지원 |
| **메모리 효율** | 키가 많으면 오버헤드 발생 | 작은 Hash는 `listpack`으로 매우 효율적 |
| **만료(TTL) 단위** | 키 단위만 가능 | 키 단위 + **필드 단위(Redis 7.4+)** |

### 내부 구조: listpack과 hashtable

Hash 역시 필드 수(`hash-max-listpack-entries`, 기본 512)와 각 필드/값의 바이트 길이(`hash-max-listpack-value`, 기본 64)가 임계값 이하일 때는 **`listpack`** 인코딩을 사용해 해시 테이블 포인터 오버헤드를 피합니다. 임계값을 넘으면 **`hashtable`**로 자동 전환됩니다.

### 핵심 명령어

```bash
# 여러 필드 한 번에 저장 (HMSET은 deprecated, HSET 사용)
redis-cli HSET user:1001 name "김민수" email "minsu@example.com" grade "gold" points 1200
(integer) 4

# 단일 / 다중 필드 조회
redis-cli HGET user:1001 name
"김민수"

redis-cli HMGET user:1001 name grade points
1) "김민수"
2) "gold"
3) "1200"

# 모든 필드와 값 조회 (필드가 매우 많다면 HSCAN 사용)
redis-cli HGETALL user:1001
1) "name"
2) "김민수"
3) "email"
4) "minsu@example.com"
5) "grade"
6) "gold"
7) "points"
8) "1200"

# 원자적 숫자 증감
redis-cli HINCRBY user:1001 points 300
(integer) 1500

# 필드가 없을 때만 설정
redis-cli HSETNX user:1001 nickname "minsu"
(integer) 1

# 필드 삭제 및 개수 확인
redis-cli HDEL user:1001 email
(integer) 1

redis-cli HLEN user:1001
(integer) 4
```

### Redis 7.4 신규 기능: Hash 필드별 만료(Hash Field Expiration)

과거 Redis에서는 TTL을 **최상위 키(Key) 단위**로만 설정할 수 있었습니다. 예를 들어 사용자별 OTP 코드, 장바구니 상품별 프로모션 정보, 세션 내 개별 토큰에 서로 다른 만료 시간을 주려면 키를 여러 개로 쪼개거나(`otp:user:1:login`, `otp:user:1:pay`) 별도의 타임스탬프 필드를 두고 애플리케이션이 직접 청소해야 했습니다.

**Redis 7.4**부터는 Hash 내부의 개별 필드에 TTL을 직접 부여하는 명령어군(`HEXPIRE`, `HPEXPIRE`, `HEXPIREAT`, `HTTL`, `HPTTL`, `HPERSIST` 등)이 추가되었습니다.

```bash
# 사용자 세션 Hash에 여러 보안 토큰 저장
redis-cli HSET session:user:1001 access_token "tok_a" otp_code "482910" device "iOS"
(integer) 3

# otp_code 필드에만 180초(3분) 만료 설정
redis-cli HEXPIRE session:user:1001 180 FIELDS 1 otp_code
1) (integer) 1

# 각 필드의 남은 TTL 확인 (-1: 만료 없음, -2: 필드 없음)
redis-cli HTTL session:user:1001 FIELDS 3 access_token otp_code unknown_field
1) (integer) -1
2) (integer) 176
3) (integer) -2

# 특정 필드의 만료 제거 (영구 보존)
redis-cli HPERSIST session:user:1001 FIELDS 1 otp_code
1) (integer) 1
```

> **참고**: `HEXPIRE` 반환값 `1`은 만료 설정 성공, `0`은 조건(`NX`/`XX`/`GT`/`LT`) 불충족으로 미적용, `-2`는 해당 필드가 존재하지 않음을 의미합니다. 또한 Hash의 **모든 필드**가 만료되면 Redis는 최상위 Hash 키 자체도 자동으로 삭제합니다.

### 실전 예제: Python으로 장바구니(Hash) 구현

```python
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

class ShoppingCart:
    def __init__(self, client: redis.Redis, user_id: int) -> None:
        self.r = client
        self.key = f"cart:{user_id}"

    def add_item(self, sku: str, qty: int = 1) -> int:
        new_qty = self.r.hincrby(self.key, sku, qty)
        if new_qty <= 0:
            self.r.hdel(self.key, sku)
            return 0
        # 장바구니 키 자체는 마지막 활동 기준 7일 유지
        self.r.expire(self.key, 60 * 60 * 24 * 7)
        return new_qty

    def remove_item(self, sku: str) -> None:
        self.r.hdel(self.key, sku)

    def get_items(self) -> dict[str, int]:
        raw = self.r.hgetall(self.key)
        return {sku: int(qty) for sku, qty in raw.items()}

    def total_sku_count(self) -> int:
        return self.r.hlen(self.key)

if __name__ == "__main__":
    cart = ShoppingCart(r, user_id=1001)
    cart.add_item("SKU-BOOK-01", 2)
    cart.add_item("SKU-MUG-05", 1)
    cart.add_item("SKU-BOOK-01", 1)
    cart.add_item("SKU-MUG-05", -1)  # 수량 0 -> 자동 삭제
    print("장바구니:", cart.get_items())       # {'SKU-BOOK-01': 3}
    print("상품 종류 수:", cart.total_sku_count())  # 1
```

---

## 4.4 자료구조 선택 가이드와 흔한 실수

| 요구사항 | 권장 자료구조 | 이유 |
| :--- | :--- | :--- |
| 작업 대기열, 최근 N개 활동 로그 | **List** | 양 끝 $O(1)$ 삽입/삭제, `LTRIM`으로 크기 제한 가능 |
| 중복 제거, 태그, 공통 친구/교집합 | **Set** | $O(1)$ 멤버십 검사, 서버 측 집합 연산 지원 |
| 사용자 프로필, 장바구니, 세션 속성 | **Hash** | 필드 단위 부분 업데이트, 원자적 카운터, Redis 7.4 필드별 TTL |

### 흔한 실수 (Pitfalls)

1. **Big Key 방치**: 하나의 List/Set/Hash에 수백만 개의 원소를 넣으면 `LRANGE 0 -1`, `SMEMBERS`, `HGETALL`, 심지어 일반 `DEL` 호출 시에도 Redis 메인 스레드가 수백 밀리초 이상 멈출 수 있습니다. 키를 샤딩하거나 `UNLINK`(비동기 삭제)와 `SCAN` 계열 명령을 사용하세요.
2. **인코딩 확인 없이 메모리 예측**: 작은 Hash/Set은 `listpack`으로 압축되지만, 임계값을 1개라도 초과해 `hashtable`로 승격되면 메모리 사용량이 갑자기 몇 배로 뛸 수 있습니다. `OBJECT ENCODING <key>` 명령으로 실제 인코딩을 수시로 점검하세요.
3. **List에 TTL을 잊는 패턴**: 최근 검색어 목록 같은 기능에서 `LPUSH`와 `LTRIM`만 하고 `EXPIRE`를 걸지 않으면 비활성 사용자 키가 메모리에 영원히 남습니다.

---

## 요약

- **List**는 `quicklist` 기반의 양 끝 $O(1)$ 큐/스택 자료구조입니다. 안전한 작업 처리를 위해서는 `BLMOVE`로 처리 중 큐(`processing`)를 함께 운영하고, 고정 크기 피드는 `LPUSH` + `LTRIM`으로 유지합니다.
- **Set**은 중복 없는 집합으로 $O(1)$ 멤버십 검사(`SISMEMBER`)와 `SINTER`/`SUNION`/`SDIFF` 같은 집합 연산을 제공합니다. 대용량 Set에는 `SMEMBERS` 대신 `SSCAN`을 사용합니다.
- **Hash**는 평면 객체를 저장하기에 이상적이며, 부분 수정(`HSET`)과 원자적 증감(`HINCRBY`)이 가능합니다. Redis 7.4부터는 `HEXPIRE`/`HTTL`을 통해 필드별 개별 만료 시간을 설정할 수 있습니다.
- 모든 컬렉션에서 `LRANGE 0 -1`, `SMEMBERS`, `HGETALL` 같은 전체 조회 명령은 키 크기 상한이 보장될 때만 사용해야 합니다.

---

## 연습문제

1. **최근 검색어 기능 설계**: 사용자별 최근 검색어를 최대 10개까지만 유지하고, 30일 동안 검색 활동이 없으면 키가 자동으로 만료되도록 Redis 명령어 흐름을 작성하세요. (중복 검색어가 있을 때 Set 대신 List를 쓴다면 어떤 처리가 추가로 필요한지도 설명하세요.)
2. **공통 관심사 추천**: `user:1:interests`와 `user:2:interests` 두 Set이 있을 때, (a) 두 사용자의 공통 관심사 목록, (b) 사용자 1만 가진 관심사 목록, (c) 공통 관심사 개수만 반환하는 명령어를 각각 작성하세요.
3. **Hash 필드 만료 활용**: Redis 7.4의 `HEXPIRE`를 이용해 사용자 `user:77`의 인증 Hash(`auth:user:77`)에 `email_otp`는 300초, `sms_otp`는 180초의 만료를 각각 부여하고, 두 필드의 남은 TTL을 한 번에 조회하는 명령어를 작성하세요.
4. **안전한 대용량 조회**: 원소가 50만 개인 Hash `product:inventory`에서 재고가 `0`인 SKU를 찾으려 합니다. `HGETALL`을 사용하면 어떤 문제가 발생하며, 이를 대체할 수 있는 Python 코드 스케치를 `hscan_iter`로 작성하세요.

[◀ 이전: 3장. String과 TTL 기초](ch03-String과TTL기초.md) | [📖 목차](00-목차.md) | [다음: 5장. Sorted Set과 랭킹 ▶](ch05-SortedSet과랭킹.md)
