# 2장. 설치와 redis-cli 기초

[◀ 이전: 1장. Redis 소개와 메모리 모델](ch01-Redis소개와메모리모델.md) | [📖 목차](00-목차.md) | [다음: 3장. String과 TTL 기초 ▶](ch03-String과TTL기초.md)

---

이 장에서는 **Docker Compose**로 로컬 실습용 Redis 7.x 환경을 구성하고, 필수 CLI 도구인 `redis-cli`의 사용법을 익힙니다. 또한 서버 상태를 확인하는 `PING`/`INFO`, 운영 환경에서 안전하게 키를 탐색하는 `SCAN`과 위험한 `KEYS`의 차이, 그리고 협업에 필수적인 **키 네이밍 컨벤션**을 다룹니다.

## 2.1 Docker Compose로 Redis 7.x 실행하기

로컬 개발과 실습에는 컨테이너 환경이 가장 깔끔합니다. 작업 디렉터리에 `compose.yml` 파일을 작성합니다.

```yaml
services:
  redis:
    image: redis:7.2-alpine
    container_name: redis-study
    ports:
      - "6379:6379"
    command:
      - redis-server
      - --appendonly yes
      - --maxmemory 256mb
      - --maxmemory-policy noeviction
      - --save 60 1
    volumes:
      - redis_data:/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3

volumes:
  redis_data:
```

> [!TIP]
> 순수 오픈소스(BSD 3-Clause) 환경으로 실습하고 싶다면 `image: redis:7.2-alpine` 대신 `image: valkey/valkey:7.2-alpine`으로 변경해도 이 책의 모든 명령이 동일하게 동작합니다.

컨테이너를 백그라운드로 실행하고 상태를 확인합니다.

```bash
docker compose up -d
docker compose ps
```

출력 예시:

```text
NAME          IMAGE              COMMAND                  SERVICE   CREATED         STATUS                   PORTS
redis-study   redis:7.2-alpine   "docker-entrypoint.s…"   redis     5 seconds ago   Up 4 seconds (healthy)   0.0.0.0:6379->6379/tcp
```

실습이 끝나면 데이터를 유지한 채 중지하거나(`docker compose stop`), 볼륨까지 포함해 완전히 정리(`docker compose down -v`)할 수 있습니다.

## 2.2 redis-cli 접속과 기본 사용법

컨테이너 내부의 `redis-cli`로 바로 접속하거나, 로컬에 설치된 `redis-cli`로 접속할 수 있습니다.

```bash
# 방법 1: Docker 컨테이너 내부의 redis-cli 실행
docker exec -it redis-study redis-cli

# 방법 2: 로컬에 redis-cli가 설치된 경우
redis-cli -h 127.0.0.1 -p 6379

# 비밀번호가 설정된 서버 접속 (보안상 -a 대신 환경 변수 사용 권장)
REDISCLI_AUTH="your_password" redis-cli -h 127.0.0.1 -p 6379
```

접속 후 가장 먼저 `PING`으로 연결 상태를 확인합니다.

```bash
127.0.0.1:6379> PING
PONG
127.0.0.1:6379> PING "hello redis"
"hello redis"
```

### 자주 쓰는 redis-cli 옵션

대화형 셸에 들어가지 않고 셸에서 바로 명령이나 진단을 수행할 수 있습니다.

```bash
# 단발성 명령 실행
docker exec redis-study redis-cli PING

# 실시간 지연 시간 측정 (Ctrl+C로 종료)
docker exec redis-study redis-cli --latency

# 초당 명령 수, 메모리, 연결 클라이언트 수 요약 모니터링 (1초 간격)
docker exec redis-study redis-cli --stat

# 자료구조별 큰 키(Big Key) 샘플링 진단
docker exec redis-study redis-cli --bigkeys
```

`--stat` 출력 예시:

```text
------- data ------ --------------------- load -------------------- - child -
keys       mem      clients blocked requests            connections
12         1.25M    2       0       45 (+0)             5
12         1.25M    2       0       46 (+1)             5
```

> [!WARNING]
> `redis-cli --bigkeys`는 내부적으로 `SCAN`을 사용하므로 `KEYS *`보다는 안전하지만, 트래픽이 매우 높은 운영 서버에서는 부하를 줄 수 있습니다. 피크 시간대를 피하거나 복제본(Replica)에서 실행하세요.

## 2.3 서버 상태 확인: INFO 명령

`INFO` 명령은 Redis 서버의 버전, 메모리, 클라이언트, 영속성, 통계 정보를 섹션별로 보여줍니다.

```bash
127.0.0.1:6379> INFO server
# Server
redis_version:7.2.5
os:Linux 6.6.x x86_64
uptime_in_seconds:128
tcp_port:6379

127.0.0.1:6379> INFO memory
# Memory
used_memory:1310720
used_memory_human:1.25M
used_memory_rss_human:12.40M
maxmemory:268435456
maxmemory_human:256.00M
maxmemory_policy:noeviction
mem_fragmentation_ratio:9.92

127.0.0.1:6379> INFO clients
# Clients
connected_clients:1
blocked_clients:0

127.0.0.1:6379> INFO stats
# Stats
total_commands_processed:120
instantaneous_ops_per_sec:1
keyspace_hits:15
keyspace_misses:4
```

실무에서 가장 먼저 확인하는 지표는 다음과 같습니다.

- **`used_memory_human` / `maxmemory_human`**: 메모리 사용률 파악
- **`mem_fragmentation_ratio`**: `used_memory_rss / used_memory` 비율(데이터가 매우 적을 때는 기본 프로세스 오버헤드 때문에 높게 나올 수 있음)
- **`connected_clients`**: 커넥션 누수 여부 확인
- **`keyspace_hits` / `keyspace_misses`**: 캐시 적중률(`hits / (hits + misses)`) 계산

현재 데이터베이스의 전체 키 개수는 `DBSIZE`로 `O(1)`에 확인할 수 있습니다.

```bash
127.0.0.1:6379> DBSIZE
(integer) 12
```

## 2.4 키 탐색: KEYS vs SCAN

개발 초기에는 테스트용 키 몇 개를 확인하려고 `KEYS *`를 쓰기 쉽습니다. 하지만 **운영 환경에서 `KEYS` 명령은 금기**입니다.

### KEYS의 위험성

- 시간 복잡도가 **`O(N)`**입니다.
- 키가 500만 개라면 전체 해시 테이블을 한 번에 순회하는 동안 단일 메인 스레드가 완전히 멈춥니다.
- 이 시간 동안 애플리케이션의 모든 읽기/쓰기 요청이 타임아웃되고, Sentinel이 장애로 오인해 페일오버를 일으킬 수도 있습니다.

### 안전한 대안: SCAN

`SCAN`은 커서(Cursor)를 이용해 키 공간을 조금씩 나누어 순회합니다. 한 번의 호출은 짧은 시간만 메인 스레드를 점유하므로 다른 클라이언트 요청과 번갈아 실행됩니다.

```bash
# 테스트 데이터 생성
127.0.0.1:6379> MSET user:1:name "Kim" user:2:name "Lee" user:3:name "Park" order:100:status "PAID"
OK

# 0번 커서부터 user:* 패턴을 대략 100개 단위로 탐색
127.0.0.1:6379> SCAN 0 MATCH user:* COUNT 100
1) "0"
2) 1) "user:1:name"
   2) "user:2:name"
   3) "user:3:name"
```

반환 값의 첫 번째 원소가 `"0"`이면 전체 순회가 끝난 것입니다. `"0"`이 아닌 숫자(예: `"48"`)가 오면 다음 호출에 그 커서를 그대로 넘깁니다.

```bash
# 다음 커서가 "48"로 반환된 경우 예시
127.0.0.1:6379> SCAN 48 MATCH user:* COUNT 100
```

| 구분 | `KEYS pattern` | `SCAN cursor [MATCH] [COUNT]` |
| --- | --- | --- |
| 시간 복잡도 | 한 번에 `O(N)` | 호출당 `O(1)` (전체 순회는 `O(N)`) |
| 블로킹 위험 | **매우 높음** (운영 금지) | 낮음 (요청 사이사이 양보) |
| 중복/누락 | 순회 시점 스냅샷 | 순회 중 리해싱 시 **중복 반환 가능** |
| `COUNT` 의미 | 없음 | 반환 개수 **힌트** (정확히 일치하지 않음) |

> [!NOTE]
> `SCAN`은 순회 도중 키가 추가/삭제되거나 해시 테이블이 리해싱되면 같은 키를 두 번 반환할 수 있습니다. 따라서 호출 측에서 결과를 Set으로 중복 제거하고, `MATCH` 조건에 맞는 키가 없더라도 커서가 `"0"`이 될 때까지 빈 배열이 반환될 수 있음을 염두에 두어야 합니다.

Hash, Set, Sorted Set에도 같은 방식의 `HSCAN`, `SSCAN`, `ZSCAN`이 제공됩니다. 또한 키 타입을 확인할 때는 `TYPE key`를, 키 삭제 시 큰 자료구조라면 `DEL` 대신 비동기 삭제인 `UNLINK`를 사용하세요.

## 2.5 실무 키 네이밍 컨벤션

Redis는 RDB의 테이블이나 스키마 같은 강제 계층 구조가 없습니다. 모든 키가 하나의 평면적인 네임스페이스에 놓이기 때문에, 일관된 규칙이 없으면 키 충돌, 디버깅 어려움, 메모리 분석 불가 문제를 겪게 됩니다.

### 권장 규칙

1. **구분자는 콜론(`:`)을 사용**한다. (가장 널리 쓰이는 관례이며 GUI 툴에서도 폴더 트리로 자동 시각화됨)
2. **일반화에서 구체화로 계층을 배치**한다: `서비스:도메인:엔티티:식별자:속성`
3. **모든 키는 소문자와 하이픈(`-`) 또는 언더스코어(`_`)로 통일**한다.
4. **키 길이를 과도하게 길게 만들지 않는다.** 키 자체도 메모리를 차지합니다(수천만 건이면 수 GB 차이).
5. **캐시/세션/락처럼 용도가 다른 키는 접두사로 분리**한다.

```text
# 좋은 예
shop:user:1042:profile
shop:product:8821:stock
cache:v2:home:banner
ratelimit:api:login:192.0.2.10
lock:order:90012
session:9f8a7c6b...

# 피해야 할 예
user_1042                          # 서비스/용도 불명확
UserProfile_1042_Name_Email_Addr   # 대소문자 혼용, 불필요하게 김
cache_user_list_page_1_sort_desc   # 버전/구분자 불명확
```

> [!TIP]
> 캐시 데이터 구조(JSON 필드 등)가 호환되지 않게 바뀔 때를 대비해 **`cache:v1:...`처럼 버전 접두사**를 넣어 두면, 배포 시점에 기존 키를 일괄 삭제하지 않고도 안전하게 전환할 수 있습니다.

## 2.6 논리 데이터베이스(SELECT 0~15) 사용 주의

Redis는 기본적으로 0번부터 15번까지 16개의 논리 데이터베이스를 제공합니다.

```bash
127.0.0.1:6379> SELECT 1
OK
127.0.0.1:6379[1]> SET temp "only in db 1"
OK
```

하지만 실무에서는 **별도 DB 번호로 환경을 분리하는 것을 권장하지 않습니다.**

- **Redis Cluster는 0번 DB만 지원**합니다(`SELECT` 불가).
- 모든 논리 DB가 **하나의 단일 스레드와 메모리 공간을 공유**하므로 한쪽 부하가 다른 쪽에 그대로 전파됩니다.
- 서비스/환경(dev/staging/prod)은 **인스턴스를 분리**하고, 동일 인스턴스 내 논리 구분은 **키 접두사(`prefix:`)**로 해결하세요.

## 요약

- Docker Compose와 `redis:7.2-alpine`(또는 `valkey/valkey:7.2-alpine`)으로 로컬 실습 환경을 빠르게 구성할 수 있습니다.
- `redis-cli`의 `PING`, `INFO`, `--stat`, `--latency`, `--bigkeys`로 서버 상태와 성능을 진단합니다.
- 운영 환경에서는 `O(N)` 블로킹을 유발하는 `KEYS`를 절대 사용하지 말고, 커서 기반 `SCAN`을 사용합니다.
- 콜론(`:`) 기반의 일관된 키 네이밍과 캐시 버전 접두사를 사용하면 충돌 방지와 운영 분석이 쉬워집니다.
- `SELECT 1~15` 대신 키 접두사와 인스턴스 분리를 사용해야 Cluster 전환과 장애 격리에 유리합니다.

## 연습문제

1. `compose.yml`을 작성해 Redis 7.2를 실행하고, `redis-cli`로 접속해 `PING`과 `INFO memory` 결과를 확인해 보세요.
2. `MSET`으로 `dev:user:1`, `dev:user:2`, `prod:user:1`, `prod:order:1` 키를 만든 뒤 `SCAN 0 MATCH prod:* COUNT 10`으로 `prod:` 접두사 키만 조회해 보세요.
3. 전자상거래 서비스에서 다음 네 가지 용도의 Redis 키 이름을 일관된 컨벤션으로 설계해 보세요.
   - 501번 사용자의 최근 로그인 세션
   - 99번 상품의 상세 정보 캐시 (스키마 v2)
   - 777번 주문의 결제 중복 방지 락
   - 특정 IP(`203.0.113.5`)의 회원가입 API 분당 호출 수 카운터
4. 운영 중인 Redis에 `KEYS *` 대신 `SCAN`을 써야 하는 이유와, `SCAN` 결과를 애플리케이션에서 처리할 때 반드시 주의해야 할 특성 한 가지를 설명하세요.

---

[◀ 이전: 1장. Redis 소개와 메모리 모델](ch01-Redis소개와메모리모델.md) | [📖 목차](00-목차.md) | [다음: 3장. String과 TTL 기초 ▶](ch03-String과TTL기초.md)
