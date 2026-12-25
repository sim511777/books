# 14장. 가상 메모리 하드웨어와 MMU, TLB

[◀ 이전: 13장. 캐시 친화적 코드와 SIMD 벡터 연산](ch13-캐시친화적코드와SIMD벡터연산.md) | [📖 목차](00-목차.md) | [다음: 15장. 인터럽트, 예외, DMA와 I/O 버스 ▶](ch15-인터럽트_예외_DMA와IO버스.md)

---

## 14.1 가상 메모리의 하드웨어적 의미

모든 현대 운영체제는 각 프로세스에게 독립적이고 연속적인 **가상 주소 공간(Virtual Address Space)**을 제공합니다. 덕분에 프로세스는 실제 물리 메모리가 얼마나 남았는지, 다른 프로세스가 어느 물리 주소에 올라가 있는지 알 필요 없이 `0x0000...`부터 시작하는 일관된 주소 체계를 사용할 수 있습니다.

이 추상화가 매 명령어와 메모리 접근마다 느려지지 않도록 하드웨어 차원에서 지원하는 핵심 구성 요소가 바로 **MMU(Memory Management Unit)**와 **TLB(Translation Lookaside Buffer)**입니다.

### 가상 메모리가 해결하는 4가지 문제

1. **주소 격리 및 보호**: 프로세스 A가 프로세스 B의 메모리를 읽거나 덮어쓰지 못하도록 하드웨어 권한 비트(`R/W/X`, `U/S`)로 차단합니다.
2. **메모리 효율화**: 실제로 사용하는 페이지만 물리 프레임에 매핑하는 **요구 페이징(Demand Paging)**과 프로세스 간 공유 라이브러리 매핑을 가능하게 합니다.
3. **물리 메모리 단편화 은폐**: 물리 메모리에서 조각나 있는 프레임들을 프로세스 관점에서는 연속된 가상 주소로 보이게 합니다.
4. **확장성**: 물리 RAM보다 큰 주소 공간을 디스크(Swap)나 파일(`mmap`)과 연동해 다룰 수 있습니다.

---

## 14.2 페이징과 다단계 페이지 테이블

가상 주소 공간과 물리 주소 공간은 고정 크기의 블록으로 나뉩니다. 가상 공간의 블록을 **페이지(Page)**, 물리 공간의 블록을 **프레임(Frame)**이라 하며, x86-64와 ARM64의 기본 페이지 크기는 **4KB**($2^{12}$바이트)입니다.

단일 계층 배열로 48비트 가상 주소 공간을 매핑하면 프로세스당 수백 GB의 페이지 테이블이 필요해 불가능합니다. 따라서 실제 하드웨어는 필요한 구간만 할당하는 **다단계 페이지 테이블(Multi-Level Page Table)** 트리를 사용합니다.

### x86-64 4단계 페이징 (48-bit 가상 주소, 4KB 페이지)

```text
63           48 47     39 38     30 29     21 20     12 11          0
+--------------+---------+---------+---------+---------+-------------+
| Sign Extend  |  PML4   |  PDPT   |   PD    |   PT    | Page Offset |
|  (Canonical) | (9 bit) | (9 bit) | (9 bit) | (9 bit) |  (12 bit)   |
+--------------+---------+---------+---------+---------+-------------+
```

각 테이블은 512개($2^9$)의 엔트리를 가지며, 각 엔트리(PTE)가 **8바이트**이므로 `512 × 8B = 4KB`로 정확히 **한 물리 페이지**에 들어맞습니다. 루트 테이블(PML4)의 물리 주소는 CPU 제어 레지스터 **`CR3`**에 저장됩니다.

```mermaid
flowchart LR
    VA["가상 주소 (48-bit)"] --> Off["Offset [11:0]"]
    CR3["CR3 레지스터"] --> PML4["PML4 (L4)<br/>index: [47:39]"]
    PML4 --> PDPT["PDPT (L3)<br/>index: [38:30]"]
    PDPT --> PD["PD (L2)<br/>index: [29:21]"]
    PD --> PT["PT (L1)<br/>index: [20:12]"]
    PT --> PFN["물리 프레임 번호 (PFN)"]
    PFN --> PA["물리 주소 = PFN + Offset"]
    Off --> PA
```

> **Canonical Address**  
> x86-64 4단계 페이징에서 상위 16비트 `[63:48]`는 반드시 비트 47의 부호 확장(모두 `0` 또는 모두 `1`)이어야 합니다. 보통 `0x0000_0000_0000_0000 ~ 0x0000_7FFF_FFFF_FFFF`는 **유저 공간**, `0xFFFF_8000_0000_0000 ~ 0xFFFF_FFFF_FFFF_FFFF`는 **커널 공간**으로 나뉩니다. (5단계 페이징 LA57은 57비트 가상 주소를 사용합니다.)

### 왜 단일 계층 테이블 대신 4단계 트리를 쓰는가?

48비트 가상 주소 공간(256TB)에서 4KB 페이지의 개수는 $2^{36} \approx 687\text{억}$ 개입니다. 단일 배열 페이지 테이블로 각 8바이트 엔트리를 저장하면 **프로세스 하나당 512GB**의 메모리가 필요합니다. 반면 4단계 트리를 쓰면 **실제로 사용하는 영역에 대해서만** 하위 테이블을 할당합니다.

예를 들어 코드 1MB, 데이터 1MB, 스택 1MB만 사용하는 작은 프로세스라면:
- PML4 테이블 1개 (4KB)
- PDPT 테이블 1개 (4KB)
- PD 테이블 1~2개 (4~8KB)
- PT 테이블 3개 (12KB)

총 **24~28KB**만으로 256TB 전체 가상 주소 공간을 표현할 수 있습니다.

### ARM64(AArch64) 주소 변환 구조

ARM64는 두 개의 페이지 테이블 베이스 레지스터를 분리해 유저/커널 공간을 깔끔하게 관리합니다.

- **`TTBR0_EL1`**: 유저 공간 주소(`0x0000...`) 변환용
- **`TTBR1_EL1`**: 커널 공간 주소(`0xFFFF...`) 변환용
- 페이지 크기도 4KB 외에 **16KB(Apple Silicon 기본값)**, **64KB(일부 서버 리눅스)**를 하드웨어 수준에서 지원합니다.
- Linux가 커널/유저 전환 시 `TTBR0`만 바꾸거나 비활성화할 수 있어, x86-64의 KPTI 대비 전환 오버헤드가 상대적으로 작습니다.

### 페이지 테이블 엔트리(PTE) 주요 제어 비트

| 비트(x86-64 기준) | 이름 | 역할 |
| --- | --- | --- |
| `0` | **P** (Present) | `1`이면 해당 페이지가 물리 메모리에 존재. `0`이면 접근 시 **페이지 폴트(#PF)** 발생 |
| `1` | **R/W** (Read/Write) | `0`이면 읽기 전용, `1`이면 쓰기 가능 |
| `2` | **U/S** (User/Supervisor) | `1`이면 유저 모드 접근 허용, `0`이면 커널 모드 전용 |
| `5` | **A** (Accessed) | CPU가 이 페이지를 읽거나 썼을 때 하드웨어가 자동 세팅 |
| `6` | **D** (Dirty) | CPU가 이 페이지에 썼을 때 자동 세팅 (스왑 아웃/파일 동기화 판단용) |
| `7` | **PS** (Page Size) | PDPT에서 `1`이면 **1GB Huge Page**, PD에서 `1`이면 **2MB Huge Page**로 직행 |
| `63` | **NX / XD** (Execute Disable) | `1`이면 해당 페이지의 명령어 실행을 하드웨어적으로 차단 (보안 핵심) |

---

## 14.3 TLB(Translation Lookaside Buffer)와 주소 변환 비용

4단계 페이지 테이블을 매번 메모리에 접근해 따라가면(Page Table Walk), 데이터 1바이트를 읽기 위해 **메모리 접근을 총 5번**(PML4 → PDPT → PD → PT → 실제 데이터) 해야 합니다. 이 치명적인 오버헤드를 없애기 위해 MMU 내부에 최근의 **`가상 페이지 번호(VPN) → 물리 프레임 번호(PFN)`** 매핑을 저장하는 초고속 완전/고연관 캐시를 둡니다. 이것이 **TLB**입니다.

```mermaid
flowchart TD
    CPU["CPU: 가상 주소(VPN | Offset) 요청"] --> TLB{"TLB 조회<br/>(0~1 cycle)"}
    TLB -->|TLB Hit (99%+)| PA["물리 주소(PFN | Offset) 생성<br/>→ L1 캐시 접근"]
    TLB -->|TLB Miss| PTW["하드웨어 Page Walk<br/>(CR3 → PML4 → PDPT → PD → PT)"]
    PTW --> Present{"Present == 1 &<br/>권한 OK?"}
    Present -->|Yes| Fill["TLB 엔트리 갱신 후 재시도"]
    Fill --> PA
    Present -->|No| PF["페이지 폴트 예외(#PF) 발생<br/>→ OS 커널 핸들러 개입"]
```

- **L1 ITLB / DTLB**: 명령어용/데이터용 분리. 일반적으로 64~128 엔트리.
- **L2 STLB(Shared TLB)**: 통합. 보통 1,024~2,048 엔트리.
- **TLB 커버리지 계산**: 4KB 페이지 × 1,536 STLB 엔트리 = **6MB**.  
  워킹 셋이 6MB를 넘는 프로그램이 4KB 페이지로 무작위 접근하면, 캐시 미스 이전에 **TLB 미스(TLB Thrashing)**가 먼저 발생합니다.

---

## 14.4 컨텍스트 스위칭과 ASID / PCID

과거에는 프로세스가 전환(Context Switch)되어 `CR3` 값이 바뀔 때마다, 이전 프로세스의 가상 주소 매핑이 새 프로세스와 충돌하지 않도록 TLB 전체를 비웠습니다(**TLB Flush**). 이 때문에 프로세스 전환 직후 수많은 TLB 미스가 발생했습니다.

현대 CPU는 각 TLB 엔트리에 프로세스 식별자 태그를 붙여 이 문제를 해결합니다.

- **x86-64**: **PCID(Process-Context Identifier)** — 12비트(최대 4,096개 컨텍스트 구분)
- **ARM64**: **ASID(Address Space Identifier)** — 8비트 또는 16비트

덕분에 컨텍스트 스위칭이 일어나더라도 TLB를 통째로 비우지 않고 기존 엔트리를 유지한 채 안전하게 재사용할 수 있습니다. (단, 멜트다운 완화용 KPTI 활성화 환경에서는 유저↔커널 전환 시 `CR3`가 바뀌므로 PCID의 중요성이 더욱 커졌습니다.)

### 멀티코어 환경의 TLB Shootdown

멀티스레드 프로세스에서 한 스레드가 `munmap()`이나 `mprotect()`로 페이지 매핑을 해제/변경하면, **같은 프로세스의 다른 스레드를 실행 중인 모든 CPU 코어의 TLB**에 남아 있는 낡은(Stale) 엔트리도 반드시 무효화해야 합니다.

1. 매핑을 변경한 코어가 해당 주소 공간의 페이지 테이블 엔트리를 수정합니다.
2. 다른 코어들에 **IPI(Inter-Processor Interrupt)**를 보내 TLB 무효화 명령(`invlpg`, ARM64의 `tlbi`) 실행을 요청합니다.
3. 모든 대상 코어가 완료 응답을 보낼 때까지 대기합니다.

이 과정을 **TLB Shootdown**이라 부르며, 코어 수가 수십~수백 개인 서버에서 잦은 `mmap`/`munmap` 호출이 심각한 확장성 병목을 일으키는 대표적인 원인입니다. (glibc `malloc`이 임계치 이상의 큰 할당을 해제할 때 바로 `munmap`하지 않고 캐싱해 두는 이유 중 하나이기도 합니다.)

---

## 14.5 페이지 폴트(Page Fault) 처리 흐름

페이지 폴트(`#PF`, x86-64 벡터 14)는 항상 버그가 아닙니다. 운영체제가 가상 메모리를 영리하게 구현하는 정상적인 메커니즘이기도 합니다.

| 유형 | 발생 상황 | 커널 처리 |
| --- | --- | --- |
| **마이너 폴트(Minor Fault)** | 디스크 I/O 없이 처리 가능 (예: `malloc` 후 첫 쓰기, CoW 쓰기 복사, 이미 메모리 캐시에 있는 파일) | 물리 프레임 할당 / 페이지 테이블 갱신 후 명령어 재실행 |
| **메이저 폴트(Major Fault)** | 물리 메모리에 없어 디스크(Swap/파일)에서 읽어와야 함 | 디스크 I/O 완료까지 프로세스 대기 후 매핑 및 재실행 |
| **무효 폴트(Invalid Fault)** | 권한 위반(쓰기 금지 영역 쓰기, NULL 포인터 역참조, 스택 오버플로) | 프로세스에 `SIGSEGV`(Segmentation Fault) 전달 후 종료 |

---

## 14.6 Huge Pages(대용량 페이지)와 성능 최적화

데이터베이스(PostgreSQL, Oracle), JVM 힙, 인메모리 캐시(Redis), 과학 계산처럼 수십 GB 이상의 메모리를 다루는 워크로드는 4KB 페이지 대신 **2MB 또는 1GB Huge Page**를 사용해 TLB 미스를 극적으로 줄입니다.

- **4KB 페이지**로 1GB를 매핑: `262,144`개 엔트리 필요 → TLB가 순식간에 포화
- **2MB Huge Page**로 1GB를 매핑: `512`개 엔트리만 필요 → STLB 하나에 통째로 수납!
- 페이지 워크 깊이도 4단계(PML4→PDPT→PD→PT)에서 **3단계**(2MB) 또는 **2단계**(1GB)로 단축됩니다.

### 리눅스에서 TLB 관련 정보 및 Huge Pages 확인

```bash
# 시스템의 Huge Page 설정 확인
grep -i huge /proc/meminfo

# Transparent Huge Pages (THP) 상태 확인
cat /sys/kernel/mm/transparent_hugepage/enabled

# 현재 프로세스의 페이지 폴트(마이너/메이저) 확인
/usr/bin/time -v ls -R /usr/include > /dev/null
```

예시 출력(일부 발췌):

```text
AnonHugePages:   1048576 kB
HugePages_Total:       0
Hugepagesize:       2048 kB
[always] madvise never
...
Major (requiring I/O) page faults: 0
Minor (reclaiming a frame) page faults: 412
```

### Huge Page vs 4KB 페이지 TLB 미스 체감 실험 (C 코드)

```c
// tlb_bench.c — 컴파일: gcc -O2 -o tlb_bench tlb_bench.c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <sys/mman.h>
#include <time.h>

static double now_ms(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec * 1000.0 + ts.tv_nsec * 1e-6;
}

int main(void) {
    const size_t size = 512 * 1024 * 1024; // 512 MB
    const size_t stride = 4096;            // 매 접근마다 다른 4KB 페이지 방문
    const size_t steps = size / stride;

    uint8_t *buf = mmap(NULL, size, PROT_READ | PROT_WRITE,
                        MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (buf == MAP_FAILED) { perror("mmap"); return 1; }

    // 4KB 강제(MADV_NOHUGEPAGE) vs THP 힌트(MADV_HUGEPAGE) 테스트
    madvise(buf, size, MADV_NOHUGEPAGE);
    for (size_t i = 0; i < size; i += stride) buf[i] = 1;

    double t0 = now_ms();
    volatile uint64_t sum = 0;
    for (int rep = 0; rep < 20; rep++) {
        for (size_t i = 0; i < size; i += stride) {
            sum += buf[i];
        }
    }
    printf("4KB 페이지 20회 순회 (%zu pages): %.2f ms (sum=%llu)\n",
           steps, now_ms() - t0, (unsigned long long)sum);

    munmap(buf, size);
    return 0;
}
```

리눅스 환경에서 `MADV_NOHUGEPAGE`를 `MADV_HUGEPAGE`로 바꾸어 비교해 보면, 대용량 스트라이드 접근 시 `perf stat -e dTLB-load-misses` 지표가 수십 배 이상 감소하는 것을 직접 확인할 수 있습니다.

> **THP 주의사항**  
> 투명 대용량 페이지(THP)는 지연 시간이 민감한 일부 워크로드(예: Redis의 `fork()` 기반 RDB 스냅샷)에서 CoW(Copy-on-Write) 복사 단위가 4KB에서 2MB로 커져 메모리 스파이크와 지연 급증을 유발할 수 있습니다. 따라서 무작정 `always`로 두지 않고 워크로드 특성에 맞게 `madvise`를 활용하는 것이 좋습니다.

---

## 요약

- **MMU**는 가상 주소를 물리 주소로 변환하며, x86-64는 `CR3` 기반 4단계(PML4→PDPT→PD→PT), ARM64는 `TTBR0/TTBR1` 기반 다단계 페이지 테이블을 사용합니다.
- **TLB**는 최근의 `VPN → PFN` 매핑을 캐싱하여 4단계 페이지 워크의 오버헤드를 제거합니다.
- 컨텍스트 스위칭 시 TLB 전체 플러시를 피하기 위해 x86-64는 **PCID**, ARM64는 **ASID** 태그를 사용합니다.
- **Huge Pages(2MB/1GB)**는 TLB 커버리지를 획기적으로 넓히고 페이지 워크 단계를 줄여 대용량 메모리 워크로드의 성능을 높이지만, CoW 복사 비용 증가 같은 트레이드오프가 있습니다.

## 연습문제

1. x86-64 4단계 페이징에서 가상 주소 `0x00007f1234567890`을 `PML4`, `PDPT`, `PD`, `PT`, `Offset` 각 필드의 16진수 인덱스로 분해하세요.
2. 어떤 프로세스의 워킹 셋이 256MB이고 L2 STLB가 1,536 엔트리일 때, 4KB 페이지와 2MB Huge Page 각각에서의 TLB 커버리지를 계산해 보세요.
3. 페이지 폴트 중 마이너 폴트, 메이저 폴트, 무효 폴트(`SIGSEGV`)의 발생 원인과 커널의 대응 방식을 비교 표로 정리하세요.
4. `tlb_bench.c`에서 `MADV_NOHUGEPAGE`와 `MADV_HUGEPAGE`를 비교 실행하고, `perf stat -e dTLB-loads,dTLB-load-misses,page-faults` 결과 차이를 관찰해 보세요.

---

[◀ 이전: 13장. 캐시 친화적 코드와 SIMD 벡터 연산](ch13-캐시친화적코드와SIMD벡터연산.md) | [📖 목차](00-목차.md) | [다음: 15장. 인터럽트, 예외, DMA와 I/O 버스 ▶](ch15-인터럽트_예외_DMA와IO버스.md)
