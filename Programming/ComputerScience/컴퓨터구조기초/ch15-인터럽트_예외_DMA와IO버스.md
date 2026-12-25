# 15장. 인터럽트, 예외, DMA와 I/O 버스

[◀ 이전: 14장. 가상 메모리 하드웨어와 MMU, TLB](ch14-가상메모리하드웨어와MMU_TLB.md) | [📖 목차](00-목차.md) | [다음: 16장. 멀티코어와 캐시 일관성, 메모리 배리어 ▶](ch16-멀티코어와캐시일관성_메모리배리어.md)

---

## 15.1 CPU가 외부 세계와 소통하는 방법

CPU와 메모리만 있으면 어떤 계산도 가능하지만, 네트워크 카드(NIC), NVMe SSD, 키보드, GPU 같은 외부 장치가 없으면 데이터를 주고받을 수 없습니다. 이 입출력(I/O) 장치들은 CPU보다 수천~수백만 배 느리기도 하고, 반대로 초당 수백 기가비트의 데이터를 쏟아내기도 합니다.

컴퓨터 구조는 CPU가 I/O 장치의 레지스터를 읽고 쓰는 **주소 지정 방식**과, 장치의 완료 여부를 파악하는 **제어 방식**으로 이 문제를 체계화합니다.

### I/O 주소 지정: MMIO vs PMIO

| 방식 | 원리 | 특징 및 사용처 |
| --- | --- | --- |
| **MMIO** (Memory-Mapped I/O) | 장치 제어 레지스터를 물리 주소 공간의 특정 영역에 매핑 | 일반 `load`/`store` 명령어로 접근 가능. ARM64의 유일한 방식이며 현대 PCIe 장치(NVMe, GPU, NIC)의 표준 |
| **PMIO** (Port-Mapped I/O) | 메모리와 분리된 16비트 I/O 포트 주소 공간 사용 | x86 전용 `IN`/`OUT` 명령어 사용. 레거시 PIC, PS/2 키보드, 시리얼 포트 등에서 사용 |

> **캐싱 금지(Uncacheable / Device Memory)**  
> MMIO 영역의 레지스터를 읽는 행위는 단순 메모리 조회가 아니라 "상태 플래그 초기화"나 "FIFO에서 다음 데이터 팝" 같은 **부작용(Side Effect)**을 동반합니다. 따라서 OS는 MMIO 페이지를 페이지 테이블에서 반드시 **Uncacheable(UC)** / **Device Memory** 속성으로 설정해 CPU 캐시와 쓰기 재정렬을 막습니다.

---

## 15.2 인터럽트(Interrupt)와 예외(Exception)

CPU가 매번 장치 상태 레지스터를 반복 확인하는 **폴링(Polling)** 방식은 구현이 단순하지만 CPU 시간을 낭비합니다. 그래서 대부분의 I/O는 장치가 할 일이 생겼을 때만 CPU에 신호를 보내는 **인터럽트(Interrupt)** 방식을 사용합니다.

### 동기적 예외 vs 비동기적 인터럽트

| 분류 | 세부 종류 | 발생 원인 | 대표 예시(x86-64) |
| --- | --- | --- | --- |
| **예외 (Exception)**<br/>(동기적) | **Fault** | 명령어 실행 중 복구 가능한 오류. 핸들러 후 **문제의 명령어 재실행** | 페이지 폴트(`#PF`), 0으로 나누기(`#DE`) |
| **예외 (Exception)**<br/>(동기적) | **Trap** | 의도적 트랩/디버깅. 핸들러 후 **다음 명령어 실행** | 브레이크포인트(`#BP`, `int3`), 시스템 콜(`syscall`) |
| **예외 (Exception)**<br/>(동기적) | **Abort** | 복구 불가능한 치명적 하드웨어 오류 | 머신 체크(`#MC`), 더블 폴트(`#DF`) |
| **인터럽트 (Interrupt)**<br/>(비동기적) | 외부 장치 / 타이머 | 현재 명령어 흐름과 무관하게 하드웨어 신호로 발생 | 타이머, NVMe 완료, NIC 패킷 수신, 키보드 |

### x86-64 IDT(Interrupt Descriptor Table)와 처리 시퀀스

x86-64는 0~255번까지 총 256개의 인터럽트/예외 벡터를 가지며, 각 벡터의 핸들러 진입 주소와 권한은 **`IDTR`** 레지스터가 가리키는 **IDT**에 등록됩니다.

```mermaid
sequenceDiagram
    participant Dev as I/O 장치 (PCIe)
    participant APIC as Local APIC / GIC
    participant CPU as CPU 코어
    participant ISR as OS 인터럽트 핸들러 (ISR)

    Dev->>APIC: MSI-X 인터럽트 메시지 전송
    APIC->>CPU: 인터럽트 요청 (IRQ)
    CPU->>CPU: 현재 명령어 완료 후 컨텍스트 저장 (SS, RSP, RFLAGS, CS, RIP)
    CPU->>ISR: IDT[vector] 주소로 커널 모드 점프
    ISR->>Dev: 상태 확인 및 작업 큐 등록 (Top Half)
    ISR-->>CPU: IRETQ 실행 (컨텍스트 복원)
    CPU-->>CPU: 중단되었던 프로세스 재개
```

### APIC(x86-64)와 GIC(ARM64)

- **x86-64**: 각 코어마다 내장된 **Local APIC**와 외부 인터럽트를 라우팅하는 **I/O APIC**를 사용합니다. 현대 PCIe 장치는 별도의 물리 인터럽트 핀(INTx) 대신 메모리에 특정 값을 쓰는 방식으로 인터럽트를 전달하는 **MSI / MSI-X(Message Signaled Interrupts)**를 사용하여 코어별 인터럽트 분산(RSS 등)을 지원합니다.
- **ARM64**: **GIC(Generic Interrupt Controller)**가 동일한 역할을 수행하며, `VBAR_EL1` 레지스터가 예외 벡터 테이블의 시작 주소를 가리킵니다.

### 시스템 콜: `int 0x80`에서 `syscall` / `svc`로

과거 32비트 x86 리눅스는 소프트웨어 인터럽트 `int 0x80`으로 커널에 진입했지만, IDT 조회와 세그먼트 체크 등 오버헤드가 컸습니다. 현대 64비트 프로세서는 빠른 시스템 콜 전용 명령어를 제공합니다.

- **x86-64**: `syscall` / `sysret` — IDT를 거치지 않고 MSR(`IA32_LSTAR`)에 미리 저장된 커널 진입점으로 즉시 점프합니다.
- **ARM64**: `svc #0` / `eret` — 예외 레벨을 `EL0`(유저)에서 `EL1`(커널)로 전환합니다.

---

## 15.3 인터럽트 폭풍과 Top Half / Bottom Half, NAPI

초당 수백만 개의 패킷이 들어오는 10GbE/100GbE 네트워크 환경에서 패킷마다 인터럽트를 걸면, CPU가 컨텍스트 저장/복원만 하다가 정작 애플리케이션을 돌리지 못하는 **인터럽트 폭풍(Interrupt Storm / Livelock)**에 빠집니다.

운영체제 커널은 이를 두 가지 전략으로 완화합니다.

1. **Top Half / Bottom Half 분리**: 인터럽트 핸들러(Top Half)에서는 인터럽트 비활성화 시간을 최소화하기 위해 필수 하드웨어 확인만 빠르게 수행하고, 무거운 후속 처리는 SoftIRQ/Workqueue 같은 Bottom Half로 미룹니다.
2. **인터럽트 병합(Coalescing)과 하이브리드 폴링(Linux NAPI)**: 평소에는 인터럽트로 깨어나지만, 패킷이 몰리면 일시적으로 인터럽트를 끄고 **폴링 모드**로 전환해 한 번에 수십~수백 개의 패킷을 배치 처리한 뒤 큐가 비면 다시 인터럽트를 켭니다.

### 현대 비동기 I/O 패러다임: 링 버퍼와 `io_uring`

최근 고속 NVMe SSD와 초저지연 네트워크 서버는 매 요청마다 시스템 콜과 인터럽트를 발생시키지 않기 위해, 유저 공간과 커널 공간이 **공유 링 버퍼(Submission Queue / Completion Queue)**를 주고받는 방식을 사용합니다.

| 구분 | 전통적 블로킹 I/O | `epoll` + 논블로킹 | `io_uring` (Linux) |
| --- | --- | --- | --- |
| I/O 제출 | 스레드마다 `read`/`write` 시스템 콜 | 준비 확인 후 개별 `read`/`write` | SQ(제출 큐)에 여러 요청 일괄 등록 |
| 완료 통지 | 스레드 웨이크업(컨텍스트 스위치) | `epoll_wait` 이벤트 수신 | CQ(완료 큐) 확인(폴링 모드 지원) |
| 핵심 이점 | 구현 단순 | 많은 소켓 동시 관리 | 시스템 콜·복사·인터럽트 오버헤드 극소화 |

---

## 15.4 PIO의 한계와 DMA(Direct Memory Access)

인터럽트가 "언제" 처리할지를 해결했다면, **DMA(직접 메모리 접근)**는 "누가 데이터를 옮길지"를 해결합니다.

- **PIO(Programmed I/O)**: CPU가 `for` 루프를 돌며 장치 레지스터에서 4~8바이트씩 읽어 메모리에 복사합니다. 1GB SSD 데이터를 읽는 동안 CPU가 완전히 묶입니다.
- **DMA**: CPU는 DMA 컨트롤러(또는 PCIe 장치 내부 DMA 엔진)에 **출발 주소, 도착 주소, 전송 크기**만 설정하고 곧바로 다른 프로세스를 실행합니다. 실제 데이터 전송은 DMA가 메모리 버스를 통해 직접 수행한 뒤, 완료 시 **단 한 번의 인터럽트**로 CPU에 알립니다.

```mermaid
flowchart LR
    CPU["CPU 코어<br/>(1. 디스크립터 설정)"] -->|명령/도어벨 쓰기| DMA["장치 내 DMA 엔진<br/>(NVMe / NIC / GPU)"]
    DMA <-->|2. PCIe를 통해 직접 읽기/쓰기| RAM["메인 메모리 (DRAM)<br/>(링 버퍼 / 데이터)"]
    DMA -->|3. 완료 인터럽트 (MSI-X)| CPU
```

### NVMe SSD의 DMA 요청-완료 사이클

현대 NVMe SSD는 PCIe 위에서 CPU 코어별 큐 쌍(Submission Queue + Completion Queue)을 사용해 수십만 IOPS를 달성합니다.

1. **요청 작성**: OS 드라이버가 메인 메모리의 **Submission Queue(SQ)**에 64바이트 읽기 명령(LBA, 길이, 대상 버퍼 물리 주소)을 기록합니다.
2. **도어벨(Doorbell) 쓰기**: MMIO로 매핑된 NVMe 컨트롤러의 **SQ Tail Doorbell** 레지스터에 새 꼬리 인덱스를 한 번 씁니다.
3. **DMA 페치 및 데이터 전송**: NVMe 컨트롤러가 DMA로 SQ 명령을 읽고, 낸드 플래시에서 읽은 데이터를 **Scatter-Gather(PRP/SGL)** 방식으로 메인 메모리 버퍼에 직접 기록합니다.
4. **완료 기록 및 인터럽트**: 컨트롤러가 **Completion Queue(CQ)**에 완료 엔트리를 DMA로 쓴 뒤, MSI-X 인터럽트를 해당 코어에 보냅니다.
5. **회수**: OS 핸들러가 CQ를 확인하고 **CQ Head Doorbell**을 갱신합니다.

### Scatter-Gather DMA와 IOMMU

- **Scatter-Gather DMA**: 가상 메모리에서는 연속된 버퍼라도 물리 메모리에서는 여러 4KB 페이지로 흩어져 있습니다. Scatter-Gather DMA는 `(물리 주소, 길이)` 쌍의 **디스크립터 리스트**를 한 번에 넘겨받아 흩어진 페이지들을 CPU 개입 없이 연속으로 전송합니다.
- **IOMMU(Input-Output Memory Management Unit)**: Intel VT-d / AMD-Vi / ARM SMMU로 불립니다. CPU의 MMU처럼 **장치(DMA)가 접근하는 I/O 가상 주소(IOVA)를 물리 주소로 변환**합니다. 덕분에 잘못된 드라이버나 악성 장치가 허가되지 않은 물리 메모리를 덮어쓰는 것을 차단하고, KVM/VFIO 같은 가상화 환경에서 장치 패스스루(Passthrough)를 안전하게 구현할 수 있습니다.

---

## 15.5 PCIe I/O 버스 아키텍처

과거의 PCI 버스는 모든 장치가 하나의 전선을 공유(Shared Bus)했으나, 현대의 **PCIe(PCI Express)**는 스위치 기반의 **점대점(Point-to-Point) 직렬 차동 신호 링크**입니다.

- 각 링크는 송신(TX)과 수신(RX)이 분리된 **레인(Lane)**의 묶음(`x1`, `x4`, `x8`, `x16`)으로 구성됩니다.
- NVMe SSD는 주로 `x4`, GPU나 고속 NIC는 `x8` 또는 `x16`을 사용합니다.

### PCIe 세대별 대역폭 (단방향 기준, 양방향은 ×2)

| PCIe 세대 | 인코딩 방식 | 레인당(x1) 대역폭 | x4 (NVMe SSD) | x16 (GPU) |
| --- | --- | --- | --- | --- |
| PCIe 3.0 | 128b/130b | ~0.985 GB/s | ~3.94 GB/s | ~15.75 GB/s |
| PCIe 4.0 | 128b/130b | ~1.969 GB/s | ~7.88 GB/s | ~31.51 GB/s |
| PCIe 5.0 | 128b/130b | ~3.938 GB/s | ~15.75 GB/s | ~63.02 GB/s |
| PCIe 6.0 | PAM4 (FLIT) | ~7.56 GB/s | ~30.25 GB/s | ~121.0 GB/s |

> **PCIe와 캐시 일관성**  
> DMA가 DRAM에 데이터를 기록할 때 CPU 캐시에 옛날 값이 남아 있으면 문제가 됩니다. x86-64에서는 PCIe 컨트롤러가 하드웨어적으로 캐시를 스눕(Snoop)하여 일관성을 보장합니다. 현대 Intel 서버의 **DDIO(Data Direct I/O)**는 심지어 NIC에서 DMA로 들어온 패킷을 DRAM을 거치지 않고 **L3 캐시(LLC)에 직접 적재**해 초저지연 네트워킹을 달성합니다.

---

## 15.6 리눅스에서 인터럽트와 PCIe 장치 확인 실습

현재 시스템의 인터럽트 발생 횟수와 코어별 분산 상태를 직접 확인해 봅시다.

```bash
# 인터럽트 번호별, CPU 코어별 누적 횟수 및 MSI-X 이름 확인
head -n 20 /proc/interrupts

# 연결된 PCIe 장치 목록과 링크 속도/폭 확인
lspci -tv
```

예시 출력(`/proc/interrupts` 발췌):

```text
           CPU0       CPU1       CPU2       CPU3
  0:         18          0          0          0   IO-APIC   2-edge      timer
128:          0      48210          0          0   PCI-MSI 524288-edge  nvme0q1
129:          0          0      51904          0   PCI-MSI 524289-edge  nvme0q2
130:          0          0          0      49322   PCI-MSI 524290-edge  nvme0q3
LOC:    1428910    1398421    1402190    1389004   Local timer interrupts
```

`nvme0q1`, `nvme0q2`, `nvme0q3`처럼 각 NVMe 큐가 **서로 다른 CPU 코어**에 `PCI-MSI` 인터럽트로 분산되어 있음을 볼 수 있습니다. 이는 멀티코어 환경에서 락 경합을 줄이고 병렬 I/O 처리량을 높이기 위한 전형적인 하드웨어-OS 협력 설계입니다.

특정 PCIe 장치의 실제 협상된 링크 속도와 레인 폭을 보려면 다음 명령어를 사용합니다.

```bash
sudo lspci -vv -s <버스주소> | grep -E "LnkCap:|LnkSta:"
```

예시 출력:

```text
LnkCap: Port #0, Speed 16GT/s, Width x4, ASPM not supported
LnkSta: Speed 16GT/s (ok), Width x4 (ok)
```

`Speed 16GT/s, Width x4`는 **PCIe 4.0 x4**로 정상 협상되었음을 의미합니다. (8GT/s = 3.0, 16GT/s = 4.0, 32GT/s = 5.0)

---

## 요약

- CPU는 **MMIO**(일반 메모리 명령어, Uncacheable 매핑) 또는 x86 레거시 **PMIO**(`IN`/`OUT`)로 장치 레지스터를 제어합니다.
- **예외(Fault/Trap/Abort)**는 명령어 실행 중 동기적으로, **인터럽트**는 외부 장치/타이머에서 비동기적으로 발생하며 IDT(x86-64) 또는 VBAR(ARM64)를 통해 커널 핸들러로 진입합니다.
- **MSI/MSI-X**와 **NAPI(하이브리드 폴링)**, **Top/Bottom Half** 분리는 고속 I/O에서 인터럽트 폭풍을 방지합니다.
- **DMA**와 **Scatter-Gather**, **IOMMU**는 CPU 개입 없이 흩어진 물리 페이지에 안전하게 대량 데이터를 전송하며, 현대 고속 장치는 점대점 직렬 버스인 **PCIe**로 연결됩니다.

## 연습문제

1. 예외 중 **Fault**(예: `#PF`)와 **Trap**(예: `int3`, `syscall`)이 핸들러 종료 후 복귀하는 명령어 주소(`RIP`)에서 어떤 차이를 보이는지 설명하세요.
2. MMIO 영역을 일반 Write-Back 캐시 가능(Cacheable) 메모리로 잘못 매핑하면 발생할 수 있는 버그 두 가지를 서술하세요.
3. PCIe 4.0 x4 링크의 단방향 이론 최대 대역폭이 `8 GB/s`가 아닌 약 `7.88 GB/s`인 이유를 **128b/130b 인코딩** 오버헤드와 연결 지어 계산해 보세요.
4. Linux 환경에서 `/proc/interrupts`를 2초 간격으로 확인(`watch -n 2 head -n 20 /proc/interrupts`)하여, 실행 중인 시스템에서 가장 빈번하게 발생하는 인터럽트 상위 3가지를 찾아 역할을 정리하세요.

---

[◀ 이전: 14장. 가상 메모리 하드웨어와 MMU, TLB](ch14-가상메모리하드웨어와MMU_TLB.md) | [📖 목차](00-목차.md) | [다음: 16장. 멀티코어와 캐시 일관성, 메모리 배리어 ▶](ch16-멀티코어와캐시일관성_메모리배리어.md)
