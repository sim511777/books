# 15장. 메모리 관리와 Eviction

[◀ 이전: 14장. 영속성: RDB와 AOF](ch14-영속성_RDB와AOF.md) | [📖 목차](00-목차.md) | [다음: 16장. 복제, Sentinel, Cluster ▶](ch16-복제_Sentinel_Cluster.md)

---

## 15.1 `maxmemory` 설정의 중요성

Redis는 기본적으로 64비트 시스템에서 **`maxmemory` 제한이 없습니다(`0`)**. 이 상태로 운영하다가 캐시 키가 계속 쌓이거나 트래픽이 급증하면 서버의 물리 메모리를 모두 소진하고, 결국 Linux OS의 **OOM Killer**가 Redis 프로세스를 강제로 종료(`SIGKILL`)해 버립니다.

따라서 운영 환경에서는 반드시 `maxmemory`와 퇴출 정책(`maxmemory-policy`)을 명시적으로 설정해야 합니다.

```conf
# 예: 8GB RAM 서버에서 CoW·OS 버퍼·단편화를 고려해 5GB로 설정
maxmemory 5gb
maxmemory-policy allkeys-lru

# LRU/LFU 근사 샘플링 개수 (기본 5, 10으로 올리면 정확도 향상)
maxmemory-samples 5
```

런타임에도 `CONFIG SET`으로 즉시 변경할 수 있습니다(영구 반영을 위해 `redis.conf` 수정 또는 `CONFIG REWRITE` 필수).

```bash
127.0.0.1:6379> CONFIG SET maxmemory 5gb
OK
127.0.0.1:6379> CONFIG SET maxmemory-policy allkeys-lru
OK
```

---

## 15.2 Redis의 8가지 Eviction(퇴출) 정책

사용 메모리가 `maxmemory`에 도달하면 Redis는 쓰기 명령어를 처리하기 전에 `maxmemory-policy`에 따라 기존 키를 제거합니다.

| 정책 이름 | 대상 키 범위 | 선택 기준 | 권장 사용 시나리오 |
| :--- | :--- | :--- | :--- |
| `noeviction` *(기본값)* | 없음 | 퇴출하지 않고 **쓰기 오류(`OOM`) 반환** | 데이터 유실이 절대 안 되는 DB/큐 용도 |
| `allkeys-lru` | 모든 키 | 가장 오래 참조되지 않은 키 (LRU) | **일반적인 캐시 (가장 많이 사용)** |
| `volatile-lru` | TTL이 있는 키 | 가장 오래 참조되지 않은 키 (LRU) | 캐시와 영속 키를 한 인스턴스에 섞어 쓸 때 |
| `allkeys-lfu` | 모든 키 | 가장 적게 참조된 키 (LFU) | **접근 빈도 편차가 큰 핫/콜드 데이터 캐시** |
| `volatile-lfu` | TTL이 있는 키 | 가장 적게 참조된 키 (LFU) | TTL 키 중 장기 인기 데이터를 오래 유지할 때 |
| `allkeys-random` | 모든 키 | 무작위 키 | 모든 키의 접근 확률이 균일한 경우 |
| `volatile-random` | TTL이 있는 키 | 무작위 키 | TTL 키의 접근 확률이 균일한 경우 |
| `volatile-ttl` | TTL이 있는 키 | 남은 만료 시간(TTL)이 가장 짧은 키 | 곧 만료될 데이터부터 우선 정리할 때 |

### LRU vs LFU: 무엇을 선택할까?

- **LRU(Least Recently Used)**: "가장 최근에 쓰였으면 곧 다시 쓰일 것이다"라는 가정. 하지만 배치 작업이 한 번에 수십만 개의 콜드 키를 훑고 지나가면, 원래 인기 있던 핫 키가 한꺼번에 밀려나는 **캐시 오염(Cache Pollution)**이 생길 수 있습니다.
- **LFU(Least Frequently Used, Redis 4.0+)**: Morris Counter(로그 기반 확률적 카운터)를 사용해 각 키의 **접근 빈도**를 8비트에 압축 저장하고, 시간이 지나면 감쇠(`lfu-decay-time`)시킵니다. 인기 상품·공지사항처럼 꾸준히 자주 조회되는 키를 지켜야 할 때 LRU보다 훨씬 유리합니다.

> [!NOTE]
> Redis의 LRU와 LFU는 메모리 오버헤드를 줄이기 위해 전체 키를 정렬하지 않고, **`maxmemory-samples`(기본 5개)만큼 무작위로 뽑아 그중 가장 오래되거나 덜 쓰인 키를 퇴출하는 근사(Approximated) 알고리즘**을 사용합니다.

---

## 15.3 만료 키(TTL) 삭제 메커니즘

퇴출(Eviction)은 메모리가 꽉 찼을 때 일어나지만, TTL이 만료된 키는 다음 두 가지 방식으로 평소에도 꾸준히 정리됩니다.

1. **수동 만료(Passive Expiration / Lazy Deletion)**: 클라이언트가 어떤 키에 접근할 때 만료 여부를 확인하고, 이미 만료되었으면 즉시 삭제 후 `nil`을 반환합니다.
2. **능동 만료(Active Expiration)**: Redis가 주기적으로(기본 `hz 10`, 초당 10회) 만료 시간이 설정된 키 중 일부를 무작위로 샘플링해 만료된 키를 삭제합니다.

따라서 `EXPIRE`를 걸어둔 키가 만료 시점에 즉시 메모리에서 사라지지 않을 수 있으며, 이는 정상 동작입니다.

### 대량 키 삭제 시 블로킹 방지: `UNLINK`

수백만 개의 원소를 가진 Hash나 Set을 `DEL`로 삭제하면 메인 스레드가 해제 작업 동안 멈춥니다. `UNLINK`는 키스페이스에서 키를 즉시 끊어낸 뒤, **실제 메모리 해제는 백그라운드 스레드(Lazy Free)**에 위임합니다.

```bash
127.0.0.1:6379> UNLINK huge:session:set
(integer) 1
```

`redis.conf`에서 `lazyfree-lazy-eviction yes`, `lazyfree-lazy-expire yes`를 켜면 퇴출과 만료 삭제에도 백그라운드 해제가 자동 적용됩니다.

---

## 15.4 메모리 단편화(Fragmentation) 진단과 해결

Redis가 운영체제(jemalloc)에 요청한 메모리보다 더 큰 물리 메모리(RSS)를 점유하는 현상을 **메모리 단편화**라고 합니다.

```bash
127.0.0.1:6379> INFO memory
# Memory
used_memory:1073741824
used_memory_human:1.00G
used_memory_rss:1825361100
used_memory_rss_human:1.70G
mem_fragmentation_ratio:1.70
mem_allocator:jemalloc-5.3.0
```

핵심 지표는 **`mem_fragmentation_ratio = used_memory_rss / used_memory`**입니다.

- **1.0 ~ 1.2**: 매우 건강한 상태
- **1.5 이상**: **단편화가 심함**. 대량의 키 생성/삭제·크기 변경이 반복되었거나 값 크기가 들쭉날쭉할 때 발생
- **1.0 미만**: Redis 데이터가 물리 메모리(RAM)에 다 들어가지 못해 **OS 스왑(Swap)이 발생** 중이라는 위험 신호 (성능 급락)

### 해결 방법: Active Defragmentation (`activedefrag`)

Redis 4.0+는 서버를 재시작하지 않고도 단편화된 메모리를 점진적으로 정리하는 Active Defragmentation을 지원합니다(jemalloc 사용 시).

```conf
activedefrag yes
# 단편화 비율이 10%를 넘고, 최소 100MB 이상 낭비될 때 시작
active-defrag-ignore-bytes 100mb
active-defrag-threshold-lower 10
active-defrag-threshold-upper 100
# CPU 사용률 상한(1%~25%)으로 서비스 지연 방지
active-defrag-cycle-min 1
active-defrag-cycle-max 25
```

단편화가 극단적이고 즉시 메모리를 확보해야 한다면, 복제본(Replica)이 있는 환경에서 페일오버 후 문제가 된 노드를 재시작하는 것이 가장 확실합니다.

---

## 15.5 메모리 사용량 정밀 진단과 Big Key 탐지

특정 키 하나가 수백 MB를 차지하는 **Big Key**는 네트워크 대역폭 고갈, 단일 스레드 블로킹, 복제 지연, 클러스터 데이터 쏠림의 주범입니다.

### 1. 개별 키 메모리 측정: `MEMORY USAGE`

```bash
127.0.0.1:6379> MEMORY USAGE user:profile:1001
(integer) 248

# 컬렉션 키의 경우 샘플링 개수를 늘려 정확도 향상 (기본 SAMPLES 5)
127.0.0.1:6379> MEMORY USAGE feed:user:999 SAMPLES 20
(integer) 4829104
```

### 2. 전체 메모리 리포트: `MEMORY STATS` & `MEMORY DOCTOR`

```bash
127.0.0.1:6379> MEMORY DOCTOR
Sam, I detected a few issues in this Redis instance memory implants:
 * High fragmentation: This instance has a memory fragmentation greater than 1.4...
```

### 3. Big Key 스캔: `--bigkeys`와 `--memkeys`

운영 환경에서는 절대 `KEYS *`를 쓰지 말고, `SCAN` 기반으로 안전하게 도는 `redis-cli` 옵션을 사용합니다.

```bash
# 타입별 가장 큰 키(원소 개수 기준) 탐지 (-i 옵션으로 부하 조절)
redis-cli --bigkeys -i 0.1

# 바이트 크기 기준 메모리 상위 키 탐지
redis-cli --memkeys -i 0.1
```

예시 출력:

```text
Biggest string found 'cache:home:banner' has 2048576 bytes
Biggest   hash found 'session:legacy:all' has 152400 fields
Biggest   list found 'audit:logs' has 482100 items
```

### 4. Big Key를 피하는 설계 패턴

- **Hash/Set 분할(Sharding)**: 100만 필드를 가진 단일 Hash(`user:data`) 대신 `user:data:0` ~ `user:data:99`처럼 키를 해시 버킷으로 나눕니다.
- **String 값 압축 및 크기 제한**: 단일 String은 보통 **10KB~100KB 이하**로 유지하고, 이미지나 대용량 JSON 원본은 S3 등 오브젝트 스토리지에 저장하고 Redis에는 URL/메타데이터만 보관합니다.
- **Stream/List 상한 유지**: `MAXLEN ~` 또는 `LTRIM`으로 길이를 항상 제한합니다.

---

## 요약

- 운영 환경에서는 OOM Killer를 피하기 위해 **`maxmemory`를 물리 메모리의 50~70%** 수준으로 반드시 설정합니다.
- 8가지 퇴출 정책 중 일반 캐시는 **`allkeys-lru`**, 핫/콜드 편차가 큰 캐시는 **`allkeys-lfu`**, 데이터 유실이 불가한 저장소는 **`noeviction`**을 선택합니다.
- **`mem_fragmentation_ratio`**가 1.5 이상이면 단편화, 1.0 미만이면 OS 스왑을 의심하고 `activedefrag` 또는 메모리 증설로 대응합니다.
- 대용량 키는 `UNLINK`로 비동기 삭제하고, `MEMORY USAGE`와 `redis-cli --bigkeys --memkeys`로 주기적으로 **Big Key**를 진단·분할합니다.

---

## 연습문제

1. 테스트 Redis 인스턴스에서 `maxmemory 10mb`와 `maxmemory-policy allkeys-lru`를 설정한 뒤, Python으로 1KB짜리 키를 20,000개 저장하고 `INFO stats`의 `evicted_keys` 값이 증가하는 것을 확인해 보세요.
2. 같은 실험을 `noeviction` 정책으로 바꿔 실행하고, 어떤 예외(`OOM command not allowed`)가 발생하는지 확인해 보세요.
3. 50,000개의 필드를 가진 Hash 키를 생성한 뒤 `MEMORY USAGE key SAMPLES 10`과 `redis-cli --bigkeys`로 해당 키가 탐지되는지 확인하고, `UNLINK`로 삭제해 보세요.
4. `INFO memory` 출력에서 `used_memory`, `used_memory_rss`, `mem_fragmentation_ratio`, `used_memory_peak` 값을 확인하고, 현재 인스턴스의 메모리 건강 상태를 진단해 보세요.

---

[◀ 이전: 14장. 영속성: RDB와 AOF](ch14-영속성_RDB와AOF.md) | [📖 목차](00-목차.md) | [다음: 16장. 복제, Sentinel, Cluster ▶](ch16-복제_Sentinel_Cluster.md)
