# 14장. 영속성: RDB와 AOF

[◀ 이전: 13장. Pub/Sub과 Redis Streams](ch13-PubSub과RedisStreams.md) | [📖 목차](00-목차.md) | [다음: 15장. 메모리 관리와 Eviction ▶](ch15-메모리관리와Eviction.md)

---

## 14.1 인메모리 저장소가 디스크에 데이터를 남기는 이유

Redis는 모든 데이터를 RAM에 보관하기 때문에 압도적으로 빠르지만, 프로세스가 종료되거나 서버 전원이 내려가면 메모리의 데이터는 모두 사라집니다. 이를 방지하고 장애 후 데이터를 복구하기 위해 Redis는 두 가지 영속성(Persistence) 메커니즘을 제공합니다.

1. **RDB (Redis Database Snapshot)**: 특정 시점의 메모리 전체를 바이너리 스냅샷 파일(`dump.rdb`)로 저장
2. **AOF (Append Only File)**: Redis의 모든 쓰기 명령어를 순차적으로 로그 파일에 기록

실무에서는 두 방식을 **함께 사용하는 하이브리드 영속성(RDB Preamble + AOF)**이 표준으로 권장됩니다.

---

## 14.2 RDB: 시점 스냅샷과 Copy-on-Write

RDB는 지정한 주기 또는 조건에 따라 전체 데이터셋을 압축된 바이너리 파일로 덤프합니다.

### 주요 설정 (`redis.conf`)

```conf
# "save <초> <변경된 키 개수>" — 하나라도 만족하면 BGSAVE 실행
save 900 1
save 300 10
save 60 10000

# RDB 저장 실패 시 쓰기 명령어 거부 여부
stop-writes-on-bgsave-error yes

# LZF 압축 사용 여부 (CPU 약간 사용, 파일 크기 대폭 절감)
rdbcompression yes

# CRC64 체크섬 검증
rdbchecksum yes

dbfilename dump.rdb
dir /var/lib/redis
```

### `SAVE` vs `BGSAVE`

| 명령어 | 실행 방식 | 메인 스레드 블로킹 | 실무 사용 |
| :--- | :--- | :--- | :--- |
| `SAVE` | 메인 스레드가 직접 디스크에 기록 | **예 (저장 완료까지 전체 중단)** | 운영 환경 절대 금지 (수동 점검용) |
| `BGSAVE` | `fork()`로 자식 프로세스를 생성해 백그라운드 저장 | 순간적 `fork()` 지연만 발생 | **운영 환경 표준** |

### `fork()`와 Copy-on-Write(CoW) 내부 동작

`BGSAVE`가 실행되면 Redis는 운영체제의 `fork()` 시스템 콜을 호출해 자식 프로세스를 생성합니다.

```mermaid
flowchart TD
    Parent["Redis 부모 프로세스 (요청 계속 처리)"] -->|"fork()"| Child["자식 프로세스 (dump.rdb 기록)"]
    Parent --> PT1["메모리 페이지 A (읽기 전용 공유)"]
    Child --> PT1
    Parent -->|"쓰기 발생 시 페이지 복사"| PT2["메모리 페이지 A' (수정본)"]
```

- `fork()` 직후 부모와 자식은 물리 메모리를 복사하지 않고 **페이지 테이블만 공유**하므로 매우 빠르게 생성됩니다.
- 자식 프로세스가 공유 중인 페이지를 읽어 `dump.rdb`로 기록하는 동안, 부모 프로세스가 **특정 키를 수정(쓰기)**하면 OS가 해당 메모리 페이지(보통 4KB)만 새로 복사(Copy-on-Write)해 부모가 수정하도록 허용합니다.
- **위험 포인트**: `BGSAVE` 도중 대규모 쓰기 트래픽이 발생하면 Copy-on-Write로 인해 **메모리 사용량이 이론상 최대 2배**까지 치솟아 OOM Killer에 의해 Redis가 종료될 수 있습니다. 또한 Huge Page(THP: Transparent Huge Pages)가 켜져 있으면 복사 단위가 4KB가 아니라 2MB가 되어 지연과 메모리 증가가 극심해지므로 **Linux에서 THP를 반드시 비활성화(`never`)**해야 합니다.

### `BGSAVE` 상태 확인

```bash
127.0.0.1:6379> BGSAVE
Background saving started

127.0.0.1:6379> INFO persistence
# Persistence
loading:0
rdb_changes_since_last_save:0
rdb_bgsave_in_progress:0
rdb_last_bgsave_status:ok
rdb_last_bgsave_time_sec:1
rdb_last_cow_size:4194304
```

`latest_fork_usec`(INFO stats)와 `rdb_last_cow_size`는 RDB/AOF 백그라운드 작업이 시스템에 준 부담을 측정하는 핵심 지표입니다.

---

## 14.3 AOF: Append Only File과 `appendfsync`

RDB만 사용하면 마지막 스냅샷 이후 장애가 났을 때 **수 분치의 데이터가 유실**됩니다. AOF는 쓰기 명령어(`SET`, `HSET`, `DEL` 등)가 실행될 때마다 로그 파일에 추가하여 데이터 유실을 최소화합니다.

### AOF 기본 설정 (`redis.conf`)

```conf
appendonly yes
appendfilename "appendonly.aof"
appenddirname "appendonlydir" # Redis 7.0+ Multi-Part AOF 디렉터리

# 디스크 동기화(fsync) 전략
appendfsync everysec
```

### `appendfsync` 3가지 옵션 비교

Redis가 쓰기 명령어를 OS 페이지 캐시(버퍼)에 쓴 뒤 실제 디스크로 밀어 넣는(`fsync()`) 주기를 결정합니다.

| 옵션 | 동작 방식 | 최대 유실 가능 범위 | 성능 영향 | 권장 환경 |
| :--- | :--- | :--- | :--- | :--- |
| `always` | 매 쓰기 명령어마다 `fsync()` | 거의 없음 (최대 1개 명령) | 매우 느림 (디스크 I/O 병목) | 유실 절대 불가 금융/원장형 |
| `everysec` | 1초마다 백그라운드 스레드에서 `fsync()` | **최대 약 1초** | 빠름 (실무 표준) | **대부분의 운영 환경** |
| `no` | OS 커널이 알아서 플러시 (보통 30초 내외) | 수십 초 이상 가능 | 가장 빠름 | 유실 허용 가능한 캐시 |

> [!WARNING]
> `everysec`을 사용하더라도 디스크 I/O가 심하게 밀리면(예: `BGSAVE`와 겹침) `fsync()`가 2초 이상 지연되어 메인 스레드가 잠시 블로킹될 수 있습니다. `no-appendfsync-on-rewrite yes` 옵션을 고려할 수 있지만, 이 경우 재작성 동안 유실 범위가 늘어날 수 있다는 트레이드오프가 있습니다.

---

## 14.4 AOF Rewrite와 Multi-Part AOF (Redis 7.0+)

예를 들어 카운터 키에 `INCR hits`를 1,000만 번 실행하면 AOF 파일에는 1,000만 줄이 기록됩니다. 하지만 현재 메모리 상태만 보면 `SET hits 10000000` **한 줄**이면 충분합니다.

`BGREWRITEAOF` 명령어는 기존 AOF 파일을 읽지 않고 **현재 메모리 상태를 기반으로 최소한의 명령어 집합을 새 파일로 재작성(Rewrite)**합니다.

### 자동 재작성 설정 (`redis.conf`)

```conf
# 직전 rewrite 이후 AOF 크기가 100% 증가했고, 최소 64MB 이상일 때 자동 실행
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

### Redis 7.0+ Multi-Part AOF 구조

Redis 7.0부터는 단일 거대 AOF 파일 대신 `appendonlydir/` 디렉터리 아래 세 종류로 분리 관리합니다.

```text
appendonlydir/
├── appendonly.aof.1.base.rdb    # 베이스 파일 (RDB 스냅샷 또는 AOF)
├── appendonly.aof.1.incr.aof    # 베이스 이후의 증분 쓰기 명령어 로그
└── appendonly.aof.manifest      # 현재 활성 파일 목록과 순서를 관리하는 매니페스트
```

이 구조 덕분에 rewrite 중 부모가 메모리에 별도의 거대 rewrite 버퍼를 중복 적재할 필요가 사라져 **메모리 피크가 크게 줄어듭니다**.

---

## 14.5 하이브리드 영속성: RDB Preamble + AOF

RDB는 **복구 속도가 압도적으로 빠르지만** 유실 구간이 크고, AOF는 **유실이 적지만** 파일이 커서 재시작 시 수백만 줄의 명령어를 다시 실행하느라 복구가 느립니다.

`aof-use-rdb-preamble yes`(Redis 5.0+ 기본 활성화)는 두 장점을 결합합니다.

```conf
appendonly yes
aof-use-rdb-preamble yes
```

`AOF rewrite`가 수행될 때 파일의 **앞부분(Preamble)은 RDB 바이너리 포맷**으로 저장하고, rewrite 이후 들어오는 **변경분만 뒤쪽에 AOF 텍스트(RESP) 포맷**으로 이어 붙입니다.

```text
[ RDB 바이너리 스냅샷 (빠른 로드) ] + [ 이후 증분 AOF 명령어들 (최신 상태 보존) ]
```

- **재시작 시**: RDB 구간을 고속으로 메모리에 로드한 뒤, 짧은 증분 AOF만 재생하므로 **복구 시간이 수십 배 단축**됩니다.
- **장애 시**: `everysec` 기준 **최대 1초 내외의 데이터만 유실**됩니다.

---

## 14.6 백업·복구 검증 및 운영 베스트 프랙티스

1. **RDB + AOF 모두 활성화 시 우선순위**
   Redis 재시작 시 RDB와 AOF 파일이 모두 존재하면 **항상 AOF 파일을 우선 로드**합니다(AOF가 보통 더 최신 상태를 담고 있기 때문).
2. **복구 전 무결성 검증 도구 사용**
   비정상 종료로 파일이 손상되었을 때는 서버를 올리기 전에 반드시 검사 도구로 확인합니다.

   ```bash
   # RDB 파일 무결성 검사
   redis-check-rdb /var/lib/redis/dump.rdb

   # AOF 파일 검사 및 손상된 꼬리 부분 복구 (실행 전 반드시 백업!)
   redis-check-aof --fix /var/lib/redis/appendonlydir/appendonly.aof.manifest
   ```

3. **백업은 가능하면 Replica에서 수행**
   쓰기 트래픽이 많은 Primary 노드에서 `BGSAVE`와 `BGREWRITEAOF`가 겹치면 디스크 I/O와 CoW 메모리 압박이 커집니다. 고가용성 구성에서는 Primary의 RDB를 끄거나 주기를 늘리고, Replica에서 주기적으로 백업 파일을 외부 스토리지(S3 등)로 복사하는 전략을 많이 씁니다.
4. **메모리 여유분(Headroom) 확보**
   `fork()` 시 CoW를 고려해 Redis `maxmemory`는 서버 전체 물리 메모리의 **50~70%** 수준으로 보수적으로 잡는 것이 안전합니다.
5. **순수 캐시 용도라면 영속성 끄기**
   DB에서 언제든 재생성 가능한 순수 캐시 Redis라면 `save ""`와 `appendonly no`로 설정해 디스크 I/O와 `fork()` 지연을 완전히 제거할 수 있습니다.

---

## 요약

- **RDB**는 `BGSAVE`(`fork()` + Copy-on-Write)로 전체 스냅샷을 저장해 복구가 빠르고 파일이 작지만, 스냅샷 사이의 데이터 유실 가능성이 있다.
- **AOF**는 쓰기 명령어를 순차 기록하며 `appendfsync everysec`이 성능과 내구성의 실무 표준이다.
- **AOF Rewrite**는 현재 메모리 기준으로 명령어를 압축하고, Redis 7.0+의 Multi-Part AOF는 rewrite 시 메모리 오버헤드를 크게 줄인다.
- **`aof-use-rdb-preamble yes`**(하이브리드 모드)는 RDB의 빠른 복구와 AOF의 낮은 유실률을 동시에 달성한다.
- 운영 환경에서는 Linux **THP 비활성화**, **CoW 메모리 여유분 확보**, **`redis-check-rdb`/`redis-check-aof` 검증**을 습관화해야 한다.

---

## 연습문제

1. Docker 또는 로컬 Redis에서 `save ""`, `appendonly yes`, `appendfsync everysec`, `aof-use-rdb-preamble yes`로 설정을 변경한 뒤, 데이터를 10,000건 넣고 `BGREWRITEAOF`를 실행해 `appendonlydir/` 안의 파일 구성을 확인해 보세요.
2. `INCR counter` 명령어를 1,000번 실행한 뒤 `BGREWRITEAOF` 전후의 AOF 파일 크기 변화를 비교해 보세요.
3. `redis-cli`에서 `INFO persistence`를 조회해 `rdb_last_bgsave_status`, `aof_last_rewrite_time_sec`, `rdb_last_cow_size` 지표가 각각 무엇을 의미하는지 정리해 보세요.
4. 순수 세션/캐시 서버와 장바구니/주문 큐 서버 두 가지 시나리오에 대해 각각 적절한 RDB/AOF 설정 조합과 그 근거를 설계해 보세요.

---

[◀ 이전: 13장. Pub/Sub과 Redis Streams](ch13-PubSub과RedisStreams.md) | [📖 목차](00-목차.md) | [다음: 15장. 메모리 관리와 Eviction ▶](ch15-메모리관리와Eviction.md)
