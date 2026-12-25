# 11장. 페이징, TLB와 페이지 교체 알고리즘

[◀ 이전: 10장. 메모리 관리와 가상 메모리 개요](ch10-메모리관리와가상메모리개요.md) | [📖 목차](00-목차.md) | [다음: 12장. 메모리 할당기와 mmap, Copy-On-Write ▶](ch12-메모리할당기와mmap_CopyOnWrite.md)

---

앞 장에서 가상 메모리의 큰 그림을 보았다면, 이번 장에서는 주소 변환을 실제로 구동하는 하드웨어·커널 메커니즘을 깊이 파고든다. **다단계 페이지 테이블(Multi-level Page Table)**이 왜 필요한지, **TLB(Translation Lookaside Buffer)**가 변환 속도를 어떻게 끌어올리는지, 그리고 물리 메모리가 가득 찼을 때 커널이 어떤 페이지를 내보내는지(**LRU, Clock, 스래싱**) 코드와 함께 정리한다.

## 11.1 단일 페이지 테이블의 한계와 다단계 페이징

4KB($2^{12}$) 페이지를 사용하는 64비트 시스템(가상 주소 48비트 사용)에서 단일 1차원 페이지 테이블을 만든다고 가정해 보자. 가상 페이지 수는 $2^{48} / 2^{12} = 2^{36}$개이며, 페이지 테이블 엔트리(PTE) 하나가 8바이트라면 **프로세스 하나당 페이지 테이블 크기만 512GB**가 필요하다.

대부분의 프로세스는 주소 공간의 극히 일부(코드, 힙, 스택 등)만 사용하므로 **다단계 페이지 테이블(트리 구조)**을 도입해 실제로 사용되는 영역의 하위 테이블만 할당한다.

### x86-64 4단계 페이징 주소 분할 (4KB 페이지)

48비트 가상 주소는 다음과 같이 9비트씩 4단계 인덱스와 12비트 오프셋으로 나뉜다.

```text
 63    48 47     39 38     30 29     21 20     12 11         0
+--------+---------+---------+---------+---------+------------+
| 부호확장 |   PGD   |   PUD   |   PMD   |   PTE   |   Offset   |
| (16b)  |  (9b)   |  (9b)   |  (9b)   |  (9b)   |   (12b)    |
+--------+---------+---------+---------+---------+------------+
           512개     512개     512개     512개     4,096 바이트
```

- `CR3` 레지스터가 최상위 테이블(PGD, Page Global Directory)의 물리 주소를 가리킨다.
- 각 테이블은 정확히 512개 엔트리 × 8바이트 = **4KB(페이지 1개)** 크기다.
- 512TB 주소 공간을 지원할 때는 5단계 페이징(P4D 추가, 57비트 가상 주소)을 사용한다.

### PTE(Page Table Entry) 주요 플래그 비트

| 비트 | 이름 | 의미 |
|---|---|---|
| `P` (0) | Present | `1`이면 물리 RAM에 존재, `0`이면 접근 시 페이지 폴트 |
| `R/W` (1) | Read/Write | `0`이면 읽기 전용, `1`이면 읽기/쓰기 가능 |
| `U/S` (2) | User/Supervisor | `1`이면 사용자 모드 접근 허용, `0`이면 커널 전용 |
| `A` (5) | Accessed | CPU가 해당 페이지를 읽거나 썼을 때 하드웨어가 자동으로 `1`로 설정 |
| `D` (6) | Dirty | CPU가 해당 페이지에 **쓰기**를 수행했을 때 자동으로 `1`로 설정 |
| `NX` (63) | No-Execute | `1`이면 해당 페이지의 명령어 실행 금지(스택/힙 코드 실행 방어) |

## 11.2 TLB(Translation Lookaside Buffer)와 실효 접근 시간

다단계 페이징은 메모리를 극적으로 아껴주지만, 주소 변환 한 번에 메모리를 4번(PGD→PUD→PMD→PTE) 더 읽어야 한다. 이 오버헤드를 없애기 위해 MMU 내부에는 최근에 변환된 가상 페이지 번호(VPN)→물리 프레임 번호(PFN) 매핑을 캐싱하는 **TLB**가 존재한다.

```mermaid
flowchart LR
    VA["가상 주소 (VPN | Offset)"] --> TLB{"TLB 조회"}
    TLB -- "Hit (99%+)" --> PA1["PFN | Offset → 물리 RAM"]
    TLB -- "Miss" --> PTW["Page Table Walk (4단계 조회)"]
    PTW --> Update["TLB 갱신"] --> PA1
```

### 실효 접근 시간(EAT, Effective Access Time) 계산

RAM 접근 시간을 100ns, TLB 조회 시간을 1ns, TLB 히트율을 99%라고 가정하자.

- TLB Hit: `1 + 100 = 101ns`
- TLB Miss (4단계 워킹): `1 + 4×100 + 100 = 501ns`
- **평균 EAT** = `0.99 × 101 + 0.01 × 501 = 105ns`

히트율이 99%에서 90%로만 떨어져도 평균 메모리 접근 시간은 `141ns`로 34% 이상 느려진다. 컨텍스트 스위칭 시 `CR3`가 바뀌면 TLB 엔트리가 무효화될 수 있으므로, 현대 x86-64 CPU는 **PCID(Process-Context Identifier)**를 사용해 프로세스별로 TLB 엔트리를 태깅하여 불필요한 플러시를 줄인다.

> [!TIP]
> 대용량 메모리(예: DB 버퍼 풀, JVM 힙)를 다루는 워크로드에서는 **Huge Pages (2MB 또는 1GB)**를 사용하면 같은 메모리 크기를 커버하는 TLB 엔트리 수가 512배 줄어들어 TLB 미스가 극적으로 감소한다. Linux에서는 Transparent Huge Pages(THP) 또는 `hugetlbfs`로 활용할 수 있다.

## 11.3 페이지 교체 알고리즘(Page Replacement Algorithms)

물리 RAM이 가득 찬 상태에서 페이지 폴트가 발생하면 커널은 기존 물리 프레임 중 하나를 **희생자(Victim)**로 선택해 내보내야 한다. Dirty 비트가 `1`이면 디스크에 써야(Swap-out) 하고, `0`이면 그냥 덮어쓸 수 있다.

| 알고리즘 | 핵심 원리 | 장점 | 단점 |
|---|---|---|---|
| **OPT (Belady 최적)** | 앞으로 가장 오랫동안 쓰이지 않을 페이지 교체 | 이론상 최소 폴트 횟수 | 미래 참조를 알아야 하므로 구현 불가(기준선) |
| **FIFO** | 가장 먼저 메모리에 올라온 페이지 교체 | 구현이 극히 단순 | 자주 쓰는 페이지도 교체, **벨라디의 모순(Belady's Anomaly)** 발생 |
| **LRU (Least Recently Used)** | 가장 오랫동안 참조되지 않은 페이지 교체 | 시간 지역성 반영, 우수한 성능 | 매 메모리 접근마다 타임스탬프/리스트 갱신 비용 큼 |
| **Clock (Second-Chance)** | 원형 큐에서 `Accessed(Reference)` 비트를 검사하며 순회 | 하드웨어 지원으로 오버헤드가 매우 작음 | 완전한 LRU보다는 근사치 |

### Belady의 모순(Belady's Anomaly)

FIFO에서는 물리 프레임 수를 **늘렸는데도 페이지 폴트가 오히려 증가**하는 역설이 발생할 수 있다. 반면 OPT와 LRU는 프레임 수 증가가 항상 폴트 감소로 이어지는 **스택 알고리즘(Stack Algorithm)** 성질을 만족한다.

### C로 구현하는 FIFO / LRU / Clock 시뮬레이터

아래 코드는 동일한 페이지 참조 열(Reference String)과 프레임 개수에 대해 FIFO, LRU, Clock 세 알고리즘의 페이지 폴트 횟수를 비교한다.

```c
// page_replace_sim.c
// 컴파일: gcc -O2 -Wall page_replace_sim.c -o page_replace_sim
#include <stdbool.h>
#include <stdio.h>

#define FRAMES 3

int sim_fifo(const int *refs, int n) {
    int f[FRAMES];
    for (int i = 0; i < FRAMES; i++) f[i] = -1;
    int faults = 0, hand = 0;

    for (int i = 0; i < n; i++) {
        bool hit = false;
        for (int j = 0; j < FRAMES; j++)
            if (f[j] == refs[i]) { hit = true; break; }
        if (!hit) {
            f[hand] = refs[i];
            hand = (hand + 1) % FRAMES;
            faults++;
        }
    }
    return faults;
}

int sim_lru(const int *refs, int n) {
    int f[FRAMES], last_used[FRAMES];
    for (int i = 0; i < FRAMES; i++) { f[i] = -1; last_used[i] = -1; }
    int faults = 0;

    for (int t = 0; t < n; t++) {
        int hit_idx = -1;
        for (int j = 0; j < FRAMES; j++)
            if (f[j] == refs[t]) { hit_idx = j; break; }

        if (hit_idx != -1) {
            last_used[hit_idx] = t;
        } else {
            int victim = 0;
            for (int j = 1; j < FRAMES; j++)
                if (last_used[j] < last_used[victim]) victim = j;
            f[victim] = refs[t];
            last_used[victim] = t;
            faults++;
        }
    }
    return faults;
}

int sim_clock(const int *refs, int n) {
    int f[FRAMES], ref_bit[FRAMES];
    for (int i = 0; i < FRAMES; i++) { f[i] = -1; ref_bit[i] = 0; }
    int faults = 0, hand = 0;

    for (int i = 0; i < n; i++) {
        bool hit = false;
        for (int j = 0; j < FRAMES; j++) {
            if (f[j] == refs[i]) {
                ref_bit[j] = 1; // 두 번째 기회 부여
                hit = true;
                break;
            }
        }
        if (!hit) {
            while (ref_bit[hand] == 1) {
                ref_bit[hand] = 0; // 비트 클리어 후 다음 칸으로 이동
                hand = (hand + 1) % FRAMES;
            }
            f[hand] = refs[i];
            ref_bit[hand] = 1;
            hand = (hand + 1) % FRAMES;
            faults++;
        }
    }
    return faults;
}

int main(void) {
    const int refs[] = {7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1};
    int n = (int)(sizeof(refs) / sizeof(refs[0]));

    printf("프레임 수=%d, 참조 길이=%d\n", FRAMES, n);
    printf("FIFO  페이지 폴트: %d\n", sim_fifo(refs, n));
    printf("LRU   페이지 폴트: %d\n", sim_lru(refs, n));
    printf("Clock 페이지 폴트: %d\n", sim_clock(refs, n));
    return 0;
}
```

실행 결과:

```text
프레임 수=3, 참조 길이=20
FIFO  페이지 폴트: 15
LRU   페이지 폴트: 12
Clock 페이지 폴트: 14
```

### Linux 커널의 실제 페이지 회수(Page Reclaim)

Linux는 단일 Clock이나 엄밀한 LRU 대신 **Active List**와 **Inactive List** 두 개의 리스트(또는 최신 커널의 **MGLRU, Multi-Gen LRU**)를 사용한다.

- 새로 들어온 페이지는 Inactive List에 배치되고, 한 번 더 참조되면 Active List로 승격된다.
- 메모리가 부족해지면 커널 스레드 **`kswapd`**가 Inactive List의 꼬리부터 훑어 회수 대상을 찾는다.
- 스왑 공간과 파일 페이지 캐시 중 어떤 쪽을 우선 회수할지는 `/proc/sys/vm/swappiness` 파라미터로 조절한다.

## 11.4 스래싱(Thrashing)과 워킹 셋(Working Set)

프로세스들이 현재 활발히 접근하는 페이지 집합인 **워킹 셋(Working Set)**의 총합이 물리 RAM 크기를 초과하면, 시스템은 **스래싱(Thrashing)** 상태에 빠진다.

```mermaid
flowchart LR
    Low["가용 RAM 부족"] --> PF["페이지 폴트 폭증"]
    PF --> Swap["지속적 Swap In/Out (I/O 대기)"]
    Swap --> Drop["CPU 사용률 급락"]
    Drop --> Sched["OS가 새 프로세스 추가(오판)"]
    Sched --> Low
```

스래싱이 발생하면 CPU는 1%대 이하로 놀고 디스크 I/O 대기(`%wa`)와 `kswapd0` 점유율이 100%에 치솟는다. 이를 해결하려면:

1. **멀티프로그래밍 정도(Degree of Multiprogramming) 제한**: 동시 실행 프로세스 수를 줄인다.
2. **Linux OOM Killer**: 물리 RAM과 스왑이 모두 바닥나면 커널은 `oom_score`가 높은 프로세스를 강제 종료해 시스템 전체의 멈춤을 막는다.
3. **진단 명령어**: `vmstat 1`에서 `si`(Swap In)/`so`(Swap Out) 수치가 지속적으로 0보다 크고 `wa`가 높다면 스래싱을 의심해야 한다.

```bash
vmstat 1
# procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
#  r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
#  2  4 982140  18432  12040 120312 1840 2120  2400  2300 4120 8900  8 12  2 78  0
```

## 11.5 실전 팁: Huge Pages와 `madvise`로 TLB/교체 성능 튜닝

시스템 프로그래머는 커널의 페이징 동작에 힌트를 주어 성능을 크게 개선할 수 있다.

```c
// madvise_demo.c
// 컴파일: gcc -O2 -Wall madvise_demo.c -o madvise_demo
#include <stdio.h>
#include <stdlib.h>
#include <sys/mman.h>

int main(void) {
    const size_t size = 16UL * 1024 * 1024; // 16MB
    void *buf = mmap(NULL, size, PROT_READ | PROT_WRITE,
                     MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (buf == MAP_FAILED) {
        perror("mmap");
        return EXIT_FAILURE;
    }

    // 1) Transparent Huge Page(2MB) 병합 힌트 -> TLB 미스 감소
    if (madvise(buf, size, MADV_HUGEPAGE) == -1) {
        perror("madvise(MADV_HUGEPAGE)");
    }

    // 2) 순차 접근 패턴임을 알려 공격적인 리드어헤드 유도
    if (madvise(buf, size, MADV_SEQUENTIAL) == -1) {
        perror("madvise(MADV_SEQUENTIAL)");
    }

    // 3) 사용이 끝난 페이지의 물리 프레임을 즉시 반납하고 싶을 때
    if (madvise(buf, size, MADV_DONTNEED) == -1) {
        perror("madvise(MADV_DONTNEED)");
    }

    munmap(buf, size);
    printf("madvise 힌트 적용 및 해제 완료\n");
    return EXIT_SUCCESS;
}
```

| `madvise` 플래그 | 의미 | 적합한 워크로드 |
|---|---|---|
| `MADV_SEQUENTIAL` | 낮은→높은 주소로 순차 접근 | 대용량 로그 스캔, 파일 스트리밍 |
| `MADV_RANDOM` | 임의 접근(리드어헤드 비활성화) | 해시 테이블, B-Tree 인덱스 |
| `MADV_HUGEPAGE` | 2MB Huge Page 병합 요청 | JVM 힙, DB 버퍼 풀, 대규모 행렬 |
| `MADV_DONTNEED` | 당장 필요 없는 물리 프레임 즉시 회수 | 커스텀 메모리 할당기의 빈 페이지 반납 |

> [!WARNING]
> **Huge Pages의 트레이드오프**: 2MB 페이지는 TLB 효율을 높여주지만, 반대로 1바이트만 수정해도 2MB 전체가 Copy-On-Write되거나 내부 단편화가 커질 수 있다. 지연 시간 민감형 인메모리 DB(예: Redis의 `fork()` 기반 RDB 스냅샷)에서는 THP가 오히려 지연 스파이크의 원인이 되기도 한다.

## 요약

- 64비트 시스템은 페이지 테이블 크기 폭발을 막기 위해 **다단계 페이징(x86-64: 4단계/5단계)**을 사용한다.
- **TLB**는 최근 가상→물리 주소 변환을 캐싱해 다단계 페이지 테이블 워킹 오버헤드를 숨기며, **Huge Pages**와 **PCID**로 히트율을 높인다.
- 페이지 교체에서 **FIFO**는 벨라디의 모순을 일으킬 수 있고, 실무 OS는 **LRU의 근사(Clock, Active/Inactive 리스트, MGLRU)**를 사용한다.
- 워킹 셋의 합이 물리 RAM을 넘으면 **스래싱**이 발생하며, `vmstat`의 `si`/`so` 지표로 빠르게 진단할 수 있다.

## 연습문제

1. `page_replace_sim.c`에 벨라디의 모순을 일으키는 참조 열 `{1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5}`를 넣고, `FRAMES`를 `3`과 `4`로 바꿔 FIFO와 LRU의 폴트 횟수를 비교하라.
2. **OPT(Belady 최적) 알고리즘** 함수를 `page_replace_sim.c`에 추가하여 세 알고리즘의 결과를 이론상 최솟값과 비교하라.
3. 4KB 페이지에서 2GB 배열을 **순차 접근**할 때와 **4KB 간격 무작위 접근**할 때의 실행 시간 차이를 측정하고, TLB 미스 관점에서 설명하라.
4. `perf stat -e dTLB-loads,dTLB-load-misses,page-faults ./your_program` 명령어로 TLB 미스율을 직접 측정해 보라.

---

[◀ 이전: 10장. 메모리 관리와 가상 메모리 개요](ch10-메모리관리와가상메모리개요.md) | [📖 목차](00-목차.md) | [다음: 12장. 메모리 할당기와 mmap, Copy-On-Write ▶](ch12-메모리할당기와mmap_CopyOnWrite.md)
