# 부록. Redis 실무 빠른 참조 가이드

[◀ 이전: 18장. 실전 프로젝트: 캐시와 큐 통합](ch18-실전프로젝트_캐시큐통합.md) | [📖 목차](00-목차.md)

---

실무에서 자주 찾는 Redis CLI 명령 치트시트, 시간 복잡도 요약표, 메모리 Eviction 정책, 핵심 설정, 트러블슈팅 가이드를 한곳에 정리했습니다.

---

## A. 자료구조별 CLI 명령 치트시트

### String / 키 공통

```bash
SET key value [EX sec | PX ms] [NX | XX]   # 값 저장 (NX: 없을 때만, XX: 있을 때만)
GET key                                    # 값 조회
MGET k1 k2 k3                              # 다중 조회 (단일 RTT)
INCR key / DECR key / INCRBY key 5         # 원자적 정수 증감
EXISTS key                                 # 존재 여부 (1/0)
TTL key / PTTL key                         # 남은 만료 시간 (초/밀리초)
EXPIRE key 300 / PERSIST key               # TTL 설정 / 해제
UNLINK key                                 # 비동기(논블로킹) 삭제 (큰 키에 권장)
SCAN 0 MATCH "user:*" COUNT 100            # 운영 환경 안전한 키 순회 (KEYS 금지)
TYPE key / OBJECT ENCODING key             # 타입 및 내부 인코딩 확인
```

### Hash

```bash
HSET user:1 name "kim" age 30              # 필드 저장
HGET user:1 name                           # 단일 필드 조회
HMGET user:1 name age                      # 여러 필드 조회
HGETALL user:1                             # 전체 조회 (필드가 수천 개 이상이면 주의)
HINCRBY user:1 login_count 1               # 정수 필드 증가
HDEL user:1 age                            # 필드 삭제
HSCAN user:1 0 COUNT 100                   # 필드 안전 순회
```

### List

```bash
LPUSH q job1 / RPUSH q job2                # 좌/우 삽입
LPOP q / RPOP q                            # 좌/우 꺼내기
BLPOP q 5 / BRPOP q 5                      # 블로킹 팝 (최대 5초 대기)
LRANGE q 0 9                               # 범위 조회 (0부터 9까지)
LLEN q                                     # 길이 조회
LTRIM q 0 99                               # 지정 범위만 유지 (최근 N개 로그용)
```

### Set

```bash
SADD tags redis cache db                   # 원소 추가
SREM tags db                               # 원소 삭제
SISMEMBER tags redis                       # 포함 여부 (1/0)
SCARD tags                                 # 원소 개수
SMEMBERS tags                              # 전체 원소 조회 (큰 Set은 SSCAN 사용)
SINTER s1 s2 / SUNION s1 s2 / SDIFF s1 s2  # 교집합 / 합집합 / 차집합
```

### Sorted Set (ZSet)

```bash
ZADD rank 1500 "alice" 1800 "bob"          # 점수와 함께 추가/갱신
ZINCRBY rank 100 "alice"                   # 점수 증가
ZSCORE rank "alice"                        # 점수 조회
ZRANK rank "alice" / ZREVRANK rank "alice" # 오름차순 / 내림차순 순위 (0-based)
ZREVRANGE rank 0 9 WITHSCORES              # 상위 10명 조회 (Redis 6.2+: ZRANGE ... REV)
ZRANGEBYSCORE rank 1000 2000               # 점수 범위 조회
ZREMRANGEBYSCORE rank 0 500                # 점수 범위 삭제 (슬라이딩 윈도우 등)
ZCARD rank                                 # 원소 개수
```

### Stream

```bash
XADD s MAXLEN ~ 10000 * field val          # 메시지 추가 (근사치 길이 제한)
XLEN s                                     # 메시지 수
XRANGE s - + COUNT 10                      # 범위 조회
XGROUP CREATE s grp $ MKSTREAM             # Consumer Group 생성
XREADGROUP GROUP grp c1 COUNT 10 BLOCK 2000 STREAMS s >   # 새 메시지 소비
XACK s grp <msg-id>                        # 처리 완료 확인
XPENDING s grp                             # 미처리(PEL) 요약
XAUTOCLAIM s grp c2 30000 0-0 COUNT 10     # 오래된 Pending 메시지 회수
```

### Pub/Sub & Lua

```bash
SUBSCRIBE ch1 ch2                          # 채널 구독
PUBLISH ch1 "hello"                        # 메시지 발행 (휘발성)
EVAL "return redis.call('GET', KEYS[1])" 1 mykey   # Lua 실행
SCRIPT LOAD "<lua>"                        # 스크립트 캐시 후 SHA1 반환
EVALSHA <sha1> 1 mykey                     # 캐시된 Lua 실행
```

---

## B. 주요 명령 시간 복잡도 표

| 명령 | 시간 복잡도 | 비고 |
| :--- | :---: | :--- |
| `GET`, `SET`, `INCR`, `DEL`(단일) | `O(1)` | 문자열 크기와 무관하게 빠름 |
| `MGET`, `MSET` | `O(N)` | N = 키 개수 |
| `HGET`, `HSET`, `HDEL` | `O(1)` | 단일 필드 기준 |
| `HGETALL` | `O(N)` | N = Hash 필드 수 (Big Key 주의) |
| `LPUSH`, `RPUSH`, `LPOP`, `RPOP` | `O(1)` | 양 끝 연산 |
| `LRANGE key start stop` | `O(S + N)` | S = 시작 오프셋, N = 반환 원소 수 |
| `SADD`, `SREM`, `SISMEMBER`, `SCARD` | `O(1)` | 집합 멤버 연산 |
| `SMEMBERS` | `O(N)` | N = Set 크기 (Big Key 주의) |
| `ZADD`, `ZREM`, `ZSCORE`, `ZINCRBY` | `O(log N)` | Skip List 기반 |
| `ZRANGE` / `ZREVRANGE` | `O(log N + M)` | M = 반환 원소 수 |
| `XADD`, `XACK`, `XLEN` | `O(1)` | Stream 기본 연산 |
| `KEYS pattern` | `O(N)` | **전체 키 스캔, 운영 금지** |
| `FLUSHALL` / `FLUSHDB` | `O(N)` | `ASYNC` 옵션 권장 |

---

## C. Eviction 정책 및 핵심 설정 빠른 참조

### `maxmemory-policy` 8종

| 정책 | 대상 키 | 동작 방식 | 추천 용도 |
| :--- | :--- | :--- | :--- |
| `noeviction` | - | 쓰기 시 OOM 에러 반환 (기본값) | 세션/큐/재고 등 **유실 불가** 데이터 |
| `allkeys-lru` | 전체 | 가장 오래 사용하지 않은 키 삭제 | **일반 캐시 (가장 많이 사용)** |
| `allkeys-lfu` | 전체 | 사용 빈도가 가장 낮은 키 삭제 | 인기 편중이 큰 캐시 |
| `allkeys-random` | 전체 | 무작위 키 삭제 | 접근 분포가 완전히 균등할 때 |
| `volatile-lru` | TTL 있음 | TTL 키 중 LRU 삭제 | 영구 키와 캐시 혼재 환경 |
| `volatile-lfu` | TTL 있음 | TTL 키 중 LFU 삭제 | 영구 키와 핫 캐시 혼재 환경 |
| `volatile-random` | TTL 있음 | TTL 키 중 무작위 삭제 | 단순 TTL 캐시 |
| `volatile-ttl` | TTL 있음 | 만료 임박 키부터 삭제 | 짧은 수명 데이터 우선 정리 |

### 프로덕션 `redis.conf` 핵심 체크 항목

```conf
bind 127.0.0.1 <private-ip>
protected-mode yes
maxmemory 4gb
maxmemory-policy allkeys-lru          # 용도에 따라 noeviction 선택
tcp-backlog 1024
timeout 300
tcp-keepalive 60
maxclients 10000
appendonly yes
appendfsync everysec
repl-backlog-size 64mb
slowlog-log-slower-than 10000         # 10ms
slowlog-max-len 256
latency-monitor-threshold 100         # 100ms
activedefrag yes                      # 메모리 단편화 자동 해소 (jemalloc 환경)
```

---

## D. 자주 겪는 장애 트러블슈팅

| 증상 / 에러 메시지 | 흔한 원인 | 즉시 점검 및 해결 |
| :--- | :--- | :--- |
| `OOM command not allowed when used memory > 'maxmemory'` | 메모리 한도 도달 + `noeviction` | `INFO memory`, `--bigkeys` 확인 → 불필요 키 정리, TTL 점검, `maxmemory` 증설 |
| `MISCONF Redis is configured to save RDB snapshots...` | 디스크 용량 부족/권한 문제로 `BGSAVE` 실패 | `df -h`, Redis 로그 확인 → 디스크 확보 후 정상화 |
| `CROSSSLOT Keys in request don't hash to the same slot` | Cluster에서 다중 키 명령의 슬롯 불일치 | `{hash_tag}`로 관련 키를 같은 슬롯에 배치 |
| `READONLY You can't write against a read only replica` | Failover 후 클라이언트가 구 Master/Replica에 쓰기 시도 | Sentinel/Cluster 엔드포인트 재연결, 커넥션 풀 갱신 |
| `LOADING Redis is loading the dataset in memory` | 재시작 직후 RDB/AOF 로딩 중 | `INFO persistence`의 `loading` 지표 및 로딩 완료 대기 |
| 간헐적 수백 ms 지연 스파이크 | `KEYS`/`HGETALL`(Big Key), `BGSAVE` `fork()` + THP | `SLOWLOG GET`, `LATENCY DOCTOR`, THP 비활성화 확인 |
| `mem_fragmentation_ratio > 1.8` | 잦은 크기 변경/삭제로 단편화 누적 | `MEMORY PURGE` 시도 또는 `activedefrag yes` 활성화 |
| `mem_fragmentation_ratio < 1.0` | 물리 메모리 부족으로 OS **Swap 사용** | 즉시 `maxmemory` 축소 또는 인스턴스 메모리 증설 |

---

## E. 참고 자료

- [Redis 공식 문서 (Commands & Data Types)](https://redis.io/docs/latest/)
- [Redis University (무료 공식 강좌)](https://university.redis.io/)
- [Redis Security 가이드 (ACL & TLS)](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
- [Redis Cluster 사양서](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [redis-py 공식 문서](https://redis-py.readthedocs.io/)
- [oliver006/redis_exporter (Prometheus)](https://github.com/oliver006/redis_exporter)

---

[◀ 이전: 18장. 실전 프로젝트: 캐시와 큐 통합](ch18-실전프로젝트_캐시큐통합.md) | [📖 목차](00-목차.md)
