# 12장. 트랜잭션과 Lua 스크립트

[◀ 이전: 11장. 분산 락과 원자적 연산](ch11-분산락과원자적연산.md) | [📖 목차](00-목차.md) | [다음: 13장. Pub/Sub과 Redis Streams ▶](ch13-PubSub과RedisStreams.md)

---

## 12.1 왜 단일 명령어만으로는 부족한가

Redis는 단일 스레드 이벤트 루프를 기반으로 동작하기 때문에 `INCR`, `HSET`, `LPUSH`, `ZADD` 같은 **개별 명령어**는 항상 원자적(Atomic)으로 실행됩니다. 하지만 실무에서 자주 마주치는 비즈니스 로직은 대부분 여러 명령어를 묶어야 합니다.

- 계좌 A에서 10,000원을 차감하고 계좌 B에 10,000원을 입금한다.
- 재고가 1개 이상일 때만 재고를 1 감소시키고 주문 로그를 기록한다.
- 사용자별 일일 호출 횟수를 증가시키고, 첫 호출이라면 만료 시간(TTL)을 설정한다.

이런 흐름을 애플리케이션에서 개별 Redis 명령어로 나눠 보내면, 두 명령어 사이에 다른 클라이언트의 명령어가 끼어들어 **경쟁 상태(Race Condition)**가 발생합니다. Redis는 이 문제를 해결하기 위해 **트랜잭션(`MULTI`/`EXEC`/`WATCH`)**, **파이프라이닝(Pipelining)**, **Lua 스크립트(`EVAL`/`EVALSHA`)**, **Redis Functions**라는 네 가지 도구를 제공합니다.

| 기법 | 왕복 횟수(RTT) | 원자성 | 조건부 분기 | 롤백 지원 | 주 용도 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 파이프라이닝 | 1회(일괄) | 없음 | 불가 | 없음 | 대량 읽기/쓰기 처리량 극대화 |
| `MULTI` / `EXEC` | N+2회 (파이프라인 결합 가능) | 일괄 순차 실행 | 불가 | 없음 | 단순 명령 묶음의 원자적 실행 |
| `WATCH` + `MULTI`/`EXEC` | 최소 N+3회 (재시도 가능) | 낙관적 락 기반 | 클라이언트 측 | 중단(`EXEC` -> `nil`) | 충돌이 드문 조건부 갱신 |
| Lua (`EVAL`/`EVALSHA`) | 1회 | 완전 원자적 | 서버 측 가능 | 없음 | 복잡한 조건부 원자 연산 |
| Redis Functions | 1회 | 완전 원자적 | 서버 측 가능 | 없음 | 재사용·배포·관리되는 서버 로직 |

---

## 12.2 Redis 트랜잭션: `MULTI`, `EXEC`, `DISCARD`

Redis 트랜잭션은 `MULTI`로 시작해 여러 명령어를 큐에 적재한 뒤, `EXEC`로 한 번에 순차 실행하는 구조입니다.

```bash
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379> SET account:A 90000
QUEUED
127.0.0.1:6379> SET account:B 110000
QUEUED
127.0.0.1:6379> INCR tx:count
QUEUED
127.0.0.1:6379> EXEC
1) OK
2) OK
3) (integer) 1
```

실행 도중 큐에 담긴 작업을 취소하려면 `DISCARD`를 호출합니다.

```bash
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379> SET temp:key "draft"
QUEUED
127.0.0.1:6379> DISCARD
OK
127.0.0.1:6379> GET temp:key
(nil)
```

### Redis 트랜잭션이 RDBMS와 다른 핵심 차이: 롤백이 없다

Redis 트랜잭션에서 가장 흔히 오해하는 부분이 **오류 처리**입니다. Redis는 두 종류의 오류를 서로 다르게 다룹니다.

1. **큐 적재 시점의 오류(문법 오류, 존재하지 않는 명령어)**
   `MULTI` 이후 `EXEC`를 호출하기 전에 발생한 오류는 트랜잭션 자체가 실행되지 않고 전체가 폐기됩니다.

   ```bash
   127.0.0.1:6379> MULTI
   OK
   127.0.0.1:6379> SET k1 "hello"
   QUEUED
   127.0.0.1:6379> INCR
   (error) ERR wrong number of arguments for 'incr' command
   127.0.0.1:6379> EXEC
   (error) EXECABORT Transaction discarded because of previous errors.
   127.0.0.1:6379> GET k1
   (nil)
   ```

2. **실행 시점의 오류(타입 불일치 등 런타임 오류)**
   문법적으로는 정상이라 `QUEUED`되었지만, `EXEC` 시점에 자료구조 타입이 맞지 않아 실패한 경우 **오류가 난 명령어만 실패하고 나머지 명령어는 그대로 실행**됩니다.

   ```bash
   127.0.0.1:6379> SET user:name "alice"
   OK
   127.0.0.1:6379> MULTI
   OK
   127.0.0.1:6379> INCR user:name
   QUEUED
   127.0.0.1:6379> SET user:status "active"
   QUEUED
   127.0.0.1:6379> EXEC
   1) (error) ERR value is not an integer or out of range
   2) OK
   127.0.0.1:6379> GET user:status
   "active"
   ```

> [!IMPORTANT]
> Redis가 롤백을 지원하지 않는 이유는 단순성과 성능 때문입니다. Redis의 철학상 런타임 오류는 대부분 프로그래밍 실수에서 비롯되므로, 이를 위해 되돌리기 로그(Undo Log)를 유지하는 비용을 지불하지 않습니다. 따라서 RDBMS식 ACID 롤백이 필요하다고 가정해서는 안 됩니다.

---

## 12.3 `WATCH`를 이용한 낙관적 락(Optimistic Locking)

`MULTI`/`EXEC`만으로는 **읽은 값에 따라 쓰기 여부를 결정하는(Check-and-Set)** 로직을 안전하게 처리할 수 없습니다. 이때 `WATCH` 명령어로 감시할 키를 지정하면 낙관적 락을 구현할 수 있습니다.

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant R as Redis
    participant C2 as Client 2

    C1->>R: WATCH stock:item1
    R-->>C1: OK
    C1->>R: GET stock:item1
    R-->>C1: "1"
    C2->>R: DECR stock:item1
    R-->>C2: (integer) 0 (키 변경 감지!)
    C1->>R: MULTI
    C1->>R: DECR stock:item1
    C1->>R: EXEC
    R-->>C1: (nil) — 트랜잭션 중단
```

`WATCH`로 감시 중인 키가 `EXEC` 직전까지 다른 클라이언트에 의해 수정(또는 삭제/만료)되면, Redis는 `EXEC`를 실행하지 않고 `(nil)`을 반환합니다. 클라이언트는 이를 감지하고 처음부터 재시도하면 됩니다.

### CLI 실습: `WATCH` 충돌 재현

터미널 두 개를 열어 확인해 볼 수 있습니다.

```bash
# [클라이언트 1]
127.0.0.1:6379> SET balance:100 5000
OK
127.0.0.1:6379> WATCH balance:100
OK
127.0.0.1:6379> GET balance:100
"5000"
```

```bash
# [클라이언트 2] — 클라이언트 1이 EXEC하기 전에 값 변경
127.0.0.1:6379> SET balance:100 2000
OK
```

```bash
# [클라이언트 1]
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379> DECRBY balance:100 3000
QUEUED
127.0.0.1:6379> EXEC
(nil)
```

- `EXEC` 또는 `DISCARD`가 호출되면 `WATCH` 목록은 자동으로 해제됩니다.
- 트랜잭션을 시작하기 전에 감시를 취소하려면 `UNWATCH`를 호출합니다.

### Python(`redis-py`) 재시도 패턴

```python
import redis
from redis.exceptions import WatchError

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

def deduct_stock(item_key: str, amount: int, max_retries: int = 5) -> bool:
    for attempt in range(1, max_retries + 1):
        with r.pipeline() as pipe:
            try:
                pipe.watch(item_key)
                current = int(pipe.get(item_key) or 0)
                if current < amount:
                    pipe.unwatch()
                    return False

                pipe.multi()
                pipe.decrby(item_key, amount)
                pipe.execute()
                return True
            except WatchError:
                # 다른 클라이언트가 키를 변경했으므로 재시도
                print(f"[Attempt {attempt}] Conflict detected, retrying...")
                continue
    raise RuntimeError("최대 재시도 횟수를 초과했습니다.")

r.set("stock:sku-101", 10)
print("차감 성공:", deduct_stock("stock:sku-101", 3))
print("남은 재고:", r.get("stock:sku-101"))
```

```text
차감 성공: True
남은 재고: 7
```

> [!WARNING]
> **인기 키(Hot Key)에서의 `WATCH` 한계**: 선착순 쿠폰이나 한정판 상품처럼 수천 명의 요청이 하나의 키에 동시에 몰리면, 거의 모든 요청이 `WatchError`를 맞고 무한 재시도에 빠질 수 있습니다. 경합이 심한 경우에는 Lua 스크립트나 `DECR` 같은 단일 원자적 명령어를 사용해야 합니다.

---

## 12.4 파이프라이닝(Pipelining)

Redis는 요청-응답(Request-Response) 프로토콜로 동작합니다. 10,000개의 `SET` 명령어를 하나씩 보내면 네트워크 왕복 지연(RTT)이 10,000번 발생합니다. 예를 들어 RTT가 0.5ms라면 순수 네트워크 대기 시간만 5초입니다.

파이프라이닝은 응답을 기다리지 않고 여러 명령어를 한꺼번에 버퍼에 담아 전송하고, 서버가 처리한 응답들을 한 번에 읽어오는 기법입니다.

```text
일반 모드:   [CMD1] -> (대기) -> [RESP1] -> [CMD2] -> (대기) -> [RESP2] ...
파이프라인:   [CMD1][CMD2][CMD3] ... [CMD10000] -> [RESP1][RESP2]...[RESP10000]
```

### Python 파이프라이닝 성능 비교

```python
import time
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)
N = 5000

# 1. 일반 실행
start = time.perf_counter()
for i in range(N):
    r.set(f"plain:{i}", i)
print(f"일반 실행: {time.perf_counter() - start:.3f}s")

# 2. 파이프라이닝 (transaction=False: MULTI/EXEC 오버헤드 없음)
start = time.perf_counter()
with r.pipeline(transaction=False) as pipe:
    for i in range(N):
        pipe.set(f"pipe:{i}", i)
    pipe.execute()
print(f"파이프라인: {time.perf_counter() - start:.3f}s")
```

```text
일반 실행: 1.482s
파이프라인: 0.041s
```

> [!TIP]
> 파이프라이닝은 **원자성을 보장하지 않습니다.** Redis 서버는 다른 클라이언트의 명령어를 파이프라인 명령어들 사이에 끼워 넣어 실행할 수 있습니다. 또한 한 번에 수십만 건을 파이프라인에 담으면 Redis 출력 버퍼 메모리가 급증하므로, **500~2,000개 단위(Chunk)**로 나눠 실행하는 것이 안전합니다.

---

## 12.5 Lua 스크립트: `EVAL`과 `EVALSHA`

복잡한 조건부 로직을 **단일 네트워크 왕복(1 RTT)**과 **완전한 원자성**으로 실행하는 가장 강력한 수단이 Lua 스크립트입니다. Redis는 내장된 Lua 5.1 인터프리터를 통해 스크립트를 실행하며, 스크립트가 실행되는 동안 다른 어떤 명령어도 끼어들지 못합니다.

### `EVAL` 기본 문법

```text
EVAL script numkeys [key [key ...]] [arg [arg ...]]
```

- `numkeys`: 뒤따르는 인자 중 Redis 키(`KEYS[]`)의 개수
- `KEYS[1]`, `KEYS[2]`, ...: 키 목록 (Lua는 인덱스가 **1부터 시작**)
- `ARGV[1]`, `ARGV[2]`, ...: 일반 인자 목록

```bash
127.0.0.1:6379> EVAL "return {KEYS[1], ARGV[1]}" 1 user:100 "hello"
1) "user:100"
2) "hello"
```

### 실전 예제 1: 안전한 재고 차감(Check-and-Decrement)

```bash
127.0.0.1:6379> SET stock:item1 5
OK
127.0.0.1:6379> EVAL "
  local current = tonumber(redis.call('GET', KEYS[1]) or '0')
  local qty = tonumber(ARGV[1])
  if current >= qty then
    return redis.call('DECRBY', KEYS[1], qty)
  else
    return -1
  end
" 1 stock:item1 2
(integer) 3
```

### 실전 예제 2: 고정 윈도우 속도 제한(Rate Limiter)

`INCR`과 `EXPIRE`를 분리해서 보내면 장애 시 TTL이 빠진 영구 키가 생길 수 있습니다. Lua 스크립트로 묶으면 항상 원자적입니다.

```lua
-- rate_limit.lua
local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], tonumber(ARGV[2]))
end

if current > tonumber(ARGV[1]) then
    return 0 -- 차단
else
    return 1 -- 허용
end
```

### `SCRIPT LOAD`와 `EVALSHA`: 대역폭 절약

매 요청마다 긴 Lua 스크립트 본문을 전송하면 네트워크 대역폭과 파싱 비용이 낭비됩니다. 스크립트를 서버에 등록해 SHA-1 해시를 받고, 이후에는 `EVALSHA`로 해시만 전송합니다.

```bash
127.0.0.1:6379> SCRIPT LOAD "local c = redis.call('INCR', KEYS[1]); if c == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end; return c"
"7a2c9e8b3f1a4d5c6e7f8a9b0c1d2e3f4a5b6c7d"

127.0.0.1:6379> EVALSHA 7a2c9e8b3f1a4d5c6e7f8a9b0c1d2e3f4a5b6c7d 1 rl:user:42 60
(integer) 1
```

Redis가 재시작되거나 `SCRIPT FLUSH`가 실행되면 캐시된 스크립트가 사라져 `NOSCRIPT No matching script. Please use EVAL.` 오류가 발생합니다. `redis-py`의 `register_script()`는 이를 자동으로 처리합니다(`EVALSHA` 시도 후 `NOSCRIPT`면 `EVAL`로 폴백).

```python
import redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

rate_limit_lua = """
local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], tonumber(ARGV[2]))
end
if current > tonumber(ARGV[1]) then
    return 0
else
    return 1
end
"""

rate_limit = r.register_script(rate_limit_lua)

for i in range(1, 5):
    allowed = rate_limit(keys=["rl:ip:1.2.3.4"], args=[3, 60])
    print(f"요청 {i}: {'허용' if allowed == 1 else '차단'}")
```

```text
요청 1: 허용
요청 2: 허용
요청 3: 허용
요청 4: 차단
```

### `redis.call()` vs `redis.pcall()`

- `redis.call()`: Redis 명령어가 오류를 반환하면 즉시 스크립트 실행을 중단하고 오류를 클라이언트에 전달합니다.
- `redis.pcall()`: 오류를 잡아 테이블(`{err = "..."}`)로 반환하므로 스크립트 내부에서 예외 처리를 할 수 있습니다.

---

## 12.6 Lua 스크립트 작성 시 주의사항과 함정

1. **Redis를 블로킹하는 느린 스크립트 금지**
   Lua 스크립트가 도는 동안 단일 스레드 이벤트 루프가 멈춥니다. `KEYS *`, 대량 루프, 무거운 문자열 연산을 절대 넣지 마세요. 기본 타임아웃(`lua-time-limit`, 기본값 `5000`ms)을 넘으면 다른 클라이언트의 요청은 `BUSY` 오류를 받으며, 읽기 전용 스크립트는 `SCRIPT KILL`, 쓰기가 이미 발생한 스크립트는 `SHUTDOWN NOSAVE`로만 강제 중단할 수 있습니다.
2. **하드코딩된 키 금지 (Cluster 호환성)**
   모든 키는 반드시 `KEYS[]` 인자로 전달해야 합니다. 스크립트 내부에서 문자열을 조합해 키를 만들면 Redis Cluster가 슬롯 라우팅을 검증할 수 없어 `CROSSSLOT` 오류나 잘못된 샤드 접근이 발생합니다.
3. **비결정적(Non-deterministic) 동작 주의**
   Redis 5+부터는 기본적으로 **Verbatim Replication**이 적용되지만, 구버전 호환성이나 AOF 재생 일관성을 위해 현재 시각(`TIME`)이나 난수(`math.random`) 대신 클라이언트에서 생성한 값을 `ARGV[]`로 넘기는 것이 권장됩니다.
4. **Lua의 빈 결과 변환 규칙**
   Redis의 `nil`은 Lua에서 `false`로 변환됩니다. 따라서 존재하지 않는 키를 비교할 때는 `if val == false then` 또는 `or '0'` 패턴을 사용하세요.

---

## 12.7 Redis Functions 개요 (Redis 7.0+)

기존 Lua 스크립트는 **애플리케이션에 종속**되어 있으며, 캐시가 휘발되거나 여러 서비스가 같은 스크립트를 공유할 때 버전 관리와 배포가 번거로웠습니다. Redis 7.0에서 도입된 **Redis Functions**는 이 한계를 극복하기 위해 설계되었습니다.

| 항목 | Lua 스크립트 (`EVAL`/`EVALSHA`) | Redis Functions (`FCALL`) |
| :--- | :--- | :--- |
| 영속성 | 메모리 캐시 (재시작 시 사라짐) | **데이터의 일부로 RDB/AOF/복제본에 영속 저장** |
| 관리 단위 | 개별 스크립트 해시(SHA-1) | 네임스페이스 기반 라이브러리(`#!lua name=...`) |
| 호출 방식 | `EVAL` / `EVALSHA` | `FCALL 함수명 numkeys ...` |
| 배포 주체 | 각 클라이언트가 부팅 시 로드 | 서버 측에서 한 번 배포(`FUNCTION LOAD`) |

### 간단한 Redis Function 등록 및 호출

```bash
127.0.0.1:6379> FUNCTION LOAD "#!lua name=inventory\n redis.register_function('decr_if_enough', function(keys, args)\n local cur = tonumber(redis.call('GET', keys[1]) or '0')\n local qty = tonumber(args[1])\n if cur >= qty then return redis.call('DECRBY', keys[1], qty) end\n return -1\n end)"
"inventory"

127.0.0.1:6379> SET stock:pen 10
OK
127.0.0.1:6379> FCALL decr_if_enough 1 stock:pen 4
(integer) 6
127.0.0.1:6379> FUNCTION LIST
1) 1) "library_name"
   2) "inventory"
   3) "engine"
   4) "LUA"
   5) "functions"
   6) 1) 1) "name"
         2) "decr_if_enough"
         ...
```

복잡하고 여러 마이크로서비스에서 공통으로 사용하는 서버 측 로직이라면 Redis Functions로 표준화하는 것이 유지보수에 유리합니다. 읽기 전용 함수는 `redis.register_function{..., flags={'no-writes'}}`로 선언해 복제본에서 `FCALL_RO`로 안전하게 실행할 수도 있습니다.

---

## 요약

- `MULTI`/`EXEC`는 여러 명령어를 일괄 순차 실행하지만, RDBMS식 **런타임 오류 롤백은 지원하지 않는다**.
- `WATCH`는 낙관적 락을 제공하지만 충돌이 잦은 핫 키에서는 재시도 폭주가 발생할 수 있다.
- **파이프라이닝**은 RTT를 줄여 처리량을 극대화하지만 원자성은 보장하지 않는다.
- **Lua 스크립트(`EVAL`/`EVALSHA`)**는 1 RTT와 완전한 원자성을 제공하며, 서버 블로킹을 피하기 위해 항상 짧고 간결하게 유지하고 모든 키를 `KEYS[]`로 전달해야 한다.
- **Redis Functions(7.0+)**는 스크립트를 라이브러리 단위로 영속화·복제하여 운영 관리성을 높인다.

---

## 연습문제

1. `WATCH` + `MULTI`/`EXEC`를 사용해 두 계좌(`acc:A`, `acc:B`) 간 잔액 검증이 포함된 송금 함수를 Python으로 구현하고, 멀티스레드로 동시 요청 시 잔액이 음수가 되지 않는지 검증해 보세요.
2. 10,000개의 `HSET` 명령어를 일반 호출과 1,000개 단위 청크 파이프라이닝으로 각각 실행하여 소요 시간을 비교해 보세요.
3. "지정된 TTL 내에 사용자당 최대 5회까지만 쿠폰을 발급한다"는 요구사항을 `KEYS[]`와 `ARGV[]`만 사용하는 Lua 스크립트로 작성하고, `redis-py`의 `register_script()`로 테스트해 보세요.
4. Redis 7 환경에서 `FUNCTION LOAD`로 포인트 적립/차감 라이브러리를 등록하고, Redis 서버를 재시작한 뒤에도 `FCALL`이 정상 동작하는지 확인해 보세요.

---

[◀ 이전: 11장. 분산 락과 원자적 연산](ch11-분산락과원자적연산.md) | [📖 목차](00-목차.md) | [다음: 13장. Pub/Sub과 Redis Streams ▶](ch13-PubSub과RedisStreams.md)
