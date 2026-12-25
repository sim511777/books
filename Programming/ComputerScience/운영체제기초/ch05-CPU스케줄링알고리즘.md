# 5장. CPU 스케줄링 알고리즘

[◀ 이전: 4장. 프로세스 생성: fork, exec, wait](ch04-프로세스생성_fork_exec_wait.md) | [📖 목차](00-목차.md) | [다음: 6장. 스레드와 멀티스레딩 모델 ▶](ch06-스레드와멀티스레딩모델.md)

---

수백 개의 프로세스와 스레드가 실행 대기 중일 때, CPU 코어 수는 보통 몇 개에서 수십 개에 불과합니다. **CPU 스케줄러**는 "준비 큐(Ready Queue)에 있는 작업 중 누구에게 CPU를 얼마나 줄 것인가?"를 결정하는 커널의 핵심 구성 요소입니다.

이 장에서는 스케줄링의 성능 지표, 고전 알고리즘(FIFO, SJF, STCF, Round Robin), 현대 대화형 시스템의 토대인 **MLFQ**, 그리고 실제 Linux 커널이 사용해 온 **CFS**와 Linux 6.6부터 기본 스케줄러로 채택된 **EEVDF**의 동작 원리까지 체계적으로 알아봅니다.

---

## 5.1 스케줄링의 목표와 평가 지표

CPU 스케줄링에는 동시에 모두 극대화할 수 없는 **트레이드오프**가 존재합니다. 배치(batch) 작업은 전체 처리량을, 대화형(interactive) 작업은 빠른 응답 시간을 중시합니다.

| 지표 | 정의 | 공식 / 의미 |
|---|---|---|
| **CPU 이용률** | CPU가 유휴 상태 없이 바쁘게 일한 비율 | 보통 40%~90%+ 목표 |
| **처리량(Throughput)** | 단위 시간당 완료된 작업 수 | `완료 작업 수 / 총 경과 시간` |
| **반환 시간(Turnaround Time)** | 작업 도착부터 완전히 끝날 때까지의 시간 | `T_completion - T_arrival` |
| **응답 시간(Response Time)** | 작업 도착부터 **처음으로** CPU를 할당받을 때까지의 시간 | `T_firstrun - T_arrival` |
| **대기 시간(Waiting Time)** | 준비 큐에서 CPU를 기다린 총 시간 | `Turnaround - 실행 시간` |
| **공정성(Fairness)** | 비슷한 우선순위의 작업들이 고르게 CPU를 받는가 | 기아(starvation) 방지와 직결 |

### 비선점형 vs 선점형 스케줄링

- **비선점형(Non-preemptive)**: 실행 중인 작업이 스스로 CPU를 놓을 때(I/O 대기, 종료, 양보)까지 빼앗지 않습니다. 문맥 교환 오버헤드는 적지만, 긴 작업 하나가 전체 시스템을 멈추게 할 수 있습니다.
- **선점형(Preemptive)**: 타이머 인터럽트를 이용해 일정 시간(타임 슬라이스)이 지나거나 더 급한 작업이 도착하면 커널이 강제로 CPU를 회수합니다. 현대 범용 OS(Linux, Windows, macOS)는 모두 선점형입니다.

---

## 5.2 고전 스케줄링 알고리즘 비교

세 개의 작업 A(도착 0, 실행 10), B(도착 0, 실행 2), C(도착 0, 실행 2)가 동시에 도착했다고 가정해 봅시다.

### 1. FIFO / FCFS (First-In, First-Out)
먼저 도착한 순서대로 실행합니다. 구현은 가장 단순하지만, 긴 작업 A 뒤에 짧은 작업 B, C가 줄을 서는 **호위 효과(Convoy Effect)**가 발생합니다.

- 실행 순서: A(0→10), B(10→12), C(12→14)
- 평균 반환 시간: `(10 + 12 + 14) / 3 = 12.0`
- 평균 응답 시간: `(0 + 10 + 12) / 3 = 7.33`

### 2. SJF (Shortest Job First)
실행 시간이 가장 짧은 작업을 먼저 실행합니다. 모든 작업이 동시에 도착할 때 평균 반환 시간을 최소화하지만, 비선점형이므로 짧은 작업이 뒤늦게 도착하면 여전히 기다려야 합니다.

- 실행 순서: B(0→2), C(2→4), A(4→14)
- 평균 반환 시간: `(2 + 4 + 14) / 3 = 6.67`
- 평균 응답 시간: `(0 + 2 + 4) / 3 = 2.0`

### 3. STCF / SRTF (Shortest Time-to-Completion First)
SJF의 **선점형** 버전입니다. 새 작업이 도착할 때마다 남은 실행 시간이 더 짧으면 현재 작업을 선점합니다. 평균 반환 시간 측면에서는 이론적 최적(optimal)이지만, **운영체제가 미래의 실행 시간을 미리 알 수 없다**는 치명적 한계가 있습니다.

### 4. Round Robin (RR)
모든 작업에 동일한 **타임 슬라이스(time slice, quantum)**를 부여해 순환 실행합니다(예: `quantum = 2`).

- 실행 순서: A(0→2), B(2→4), C(4→6), A(6→14)
- 평균 반환 시간: `(14 + 4 + 6) / 3 = 8.0` (호위 효과 완화, 그러나 반환 시간은 SJF보다 김)
- 평균 응답 시간: `(0 + 2 + 4) / 3 = 2.0` (매우 우수)

> [!NOTE]
> 타임 슬라이스가 너무 짧으면 문맥 교환(Context Switch) 오버헤드가 CPU 시간을 잠식합니다. 반대로 너무 길면 응답 시간이 나빠져 FIFO와 다를 바 없어집니다.

| 알고리즘 | 선점 여부 | 장점 | 단점 |
|---|---|---|---|
| FIFO | 비선점 | 구현 단순, 오버헤드 최소 | 호위 효과(Convoy Effect) |
| SJF | 비선점 | 평균 반환 시간 우수 | 실행 시간 예측 불가, 기아 가능 |
| STCF | 선점 | 평균 반환 시간 이론적 최적 | 실행 시간 예측 불가, 기아 가능 |
| Round Robin | 선점 | 응답 시간 매우 우수, 공정 | 문맥 교환 비용, 반환 시간 손해 |

---

## 5.3 MLFQ (Multi-Level Feedback Queue)

실제 운영체제는 각 작업의 실행 시간을 미리 알 수 없습니다. **MLFQ**는 **과거의 행동(CPU를 오래 썼는가, I/O로 자주 양보했는가)**을 관찰해 작업의 성격을 스스로 학습하는 영리한 알고리즘입니다.

```mermaid
flowchart TD
    New["새 작업 도착"] --> Q0["Q0 (최고 우선순위, quantum=10ms)"]
    Q0 -- "타임 슬라이스 모두 소진" --> Q1["Q1 (중간 우선순위, quantum=20ms)"]
    Q1 -- "타임 슬라이스 모두 소진" --> Q2["Q2 (최저 우선순위, quantum=40ms)"]
    Q0 -- "소진 전 I/O 양보" --> Q0
    Q1 -- "소진 전 I/O 양보" --> Q1
    Q2 -- "일정 주기 S마다 Priority Boost" --> Q0
```

### MLFQ의 5가지 핵심 규칙

1. **우선순위가 다른 여러 큐**를 두고, 우선순위가 높은 큐(`Q0`)의 작업이 낮은 큐(`Q1`, `Q2`)보다 먼저 실행된다.
2. **같은 큐 내**에서는 Round Robin으로 실행한다.
3. 새 작업이 들어오면 일단 **가장 높은 우선순위 큐(`Q0`)**에 배치한다.
4. 작업이 주어진 **CPU 시간 할당량(time allotment)을 모두 소진**하면(중간에 I/O로 양보했다가 돌아온 누적 시간 포함), 우선순위를 한 단계 낮춘다.
   - 이렇게 하면 I/O 바운드(대화형) 작업은 상위 큐에 머물며 빠른 응답성을 유지하고, CPU 바운드 작업은 자연스럽게 하위 큐로 내려가 긴 타임 슬라이스를 받습니다.
5. **기아(Starvation) 방지**: 일정 주기(`S`)가 지나면 시스템의 모든 작업을 최상위 큐(`Q0`)로 다시 올려 보냅니다(Priority Boost).

> [!TIP]
> 규칙 4에서 "연속된 한 번의 타임 슬라이스"가 아니라 **누적 CPU 사용 시간**을 기준으로 강등시키면, 타임 슬라이스가 끝나기 직전에 1ms짜리 I/O를 끼워 넣어 상위 큐에 계속 눌러앉는 **스케줄러 악용(Gaming)**을 막을 수 있습니다.

---

## 5.4 Linux CFS (Completely Fair Scheduler)

Linux 커널은 오랫동안(2.6.23 ~ 6.5) **CFS(완전 공정 스케줄러)**를 기본 스케줄러로 사용했습니다. CFS의 철학은 단순합니다.

> "모든 실행 가능한 태스크가 **이상적인 멀티태스킹 CPU**처럼 정확히 비례하는 양의 CPU 시간을 나누어 갖도록 하자."

### 핵심 개념: `vruntime`과 가중치

- 각 태스크는 자신이 실행한 **가상 실행 시간(`vruntime`)**을 기록합니다.
- 실제 실행 시간(`delta_exec`)에 가중치 비율을 곱해 `vruntime`을 증가시킵니다.
  $$\Delta \text{vruntime} = \Delta \text{exec} \times \frac{W_{\text{nice 0}}}{W_{\text{task}}}$$
- **nice 값**은 `-20`(가장 높은 우선순위, 큰 가중치)부터 `+19`(가장 낮은 우선순위, 작은 가중치)까지 있으며, nice가 1 줄어들 때마다 가중치가 약 **1.25배**(CPU 점유율 약 10% 차이) 증가합니다.
- 따라서 우선순위가 높은 태스크는 `vruntime`이 **느리게** 증가하고, 우선순위가 낮은 태스크는 **빠르게** 증가합니다.

### 레드-블랙 트리(Red-Black Tree)

CFS는 실행 가능한 태스크들을 `vruntime` 기준으로 **레드-블랙 트리**에 정렬합니다.

- 다음으로 실행할 태스크 선택: **가장 왼쪽 노드(최소 `vruntime`)**를 `O(1)`(캐시된 포인터)에 꺼냅니다.
- 태스크 삽입/삭제: `O(log N)` 시간에 수행합니다.

---

## 5.5 Linux 6.6+ EEVDF: CFS의 진화

CFS는 장기적인 공정성은 뛰어났지만, **지연 시간(latency)에 민감한 짧은 작업**을 제어하는 데 한계가 있었습니다. `sched_latency`나 `latency_nice` 같은 임시방편적 휴리스틱이 계속 추가되었고, 결국 **Linux 6.6**부터는 **EEVDF(Earliest Eligible Virtual Deadline First)**가 기본 스케줄러로 CFS를 대체했습니다.

### EEVDF의 3가지 핵심 개념

1. **Lag (지연/빚)**: 각 태스크가 "이상적으로 받았어야 할 CPU 시간"과 "실제로 받은 CPU 시간"의 차이입니다.
   - `lag >= 0`이면 CPU를 아직 덜 받았으므로 **실행 자격 있음(Eligible)**.
   - `lag < 0`이면 CPU를 미리 더 썼으므로 아직 자격 없음.
2. **가상 마감 시한(Virtual Deadline, `vd`)**: 각 태스크는 자신의 `vruntime`에 요청된 타임 슬라이스(`slice / weight`)를 더한 가상 마감 시한을 가집니다.
   $$vd_i = v_i + \frac{r_i}{w_i}$$
3. **선택 규칙**: **실행 자격(`lag >= 0`)이 있는 태스크 중 가상 마감 시한(`vd`)이 가장 이른 태스크**를 선택합니다.

> [!IMPORTANT]
> EEVDF는 "공정성(Eligibility)"과 "응답성(Virtual Deadline)"을 하나의 깔끔한 수학적 모델로 통합했습니다. 짧은 타임 슬라이스를 요청하는 대화형 작업은 `vd`가 짧아 자연스럽게 먼저 선택되며, 무거운 배치 작업도 `lag`가 쌓이면 반드시 실행 자격을 얻어 기아가 발생하지 않습니다.

Linux 커널의 스케줄링 정책(`sched_class`) 계층은 다음과 같은 우선순위로 동작합니다.

| 계층 | 정책 이름 | 용도 |
|---|---|---|
| 1 (최고) | `SCHED_DEADLINE` | 주기적 실시간 마감 시한 보장 (EDF 기반) |
| 2 | `SCHED_FIFO`, `SCHED_RR` | 실시간(RT) 프로세스 (일반 태스크를 항상 선점) |
| 3 (기본) | `SCHED_NORMAL` (EEVDF/CFS), `SCHED_BATCH`, `SCHED_IDLE` | 일반 사용자 프로세스 및 백그라운드 작업 |

---

## 5.6 실전 확인: Linux 스케줄링 제어와 관찰

### 명령줄 도구로 우선순위와 CPU 친화도 확인/변경

```bash
# nice 값 10으로 프로그램 실행 (낮은 우선순위)
nice -n 10 ./cpu_heavy

# 이미 실행 중인 PID의 nice 값 변경
renice -n 5 -p 12345

# 특정 프로세스를 CPU 코어 0, 1에만 고정(CPU Affinity)
taskset -cp 0,1 12345

# 스케줄링 정책 확인 (chrt)
chrt -p 12345
```

```text
pid 12345's current scheduling policy: SCHED_OTHER
pid 12345's current scheduling priority: 0
```

커널의 상세 스케줄링 통계는 `/proc/<pid>/sched`에서 확인할 수 있습니다(커널 설정에 따라 제공).

```bash
grep -E "se\.vruntime|se\.avg\.load_avg|nr_switches" /proc/self/sched
```

### C 코드로 `nice` 값과 스케줄링 정책 조회하기

```c
// sched_info.c
#define _GNU_SOURCE
#include <errno.h>
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/resource.h>
#include <unistd.h>

static const char *policy_name(int p) {
    switch (p) {
        case SCHED_OTHER:    return "SCHED_OTHER (CFS/EEVDF)";
        case SCHED_BATCH:    return "SCHED_BATCH";
        case SCHED_IDLE:     return "SCHED_IDLE";
        case SCHED_FIFO:     return "SCHED_FIFO (RT)";
        case SCHED_RR:       return "SCHED_RR (RT)";
        default:             return "UNKNOWN";
    }
}

int main(void) {
    int policy = sched_getscheduler(0);
    errno = 0;
    int nice_val = getpriority(PRIO_PROCESS, 0);
    if (errno != 0) {
        perror("getpriority");
        return EXIT_FAILURE;
    }

    printf("현재 PID      : %d\n", getpid());
    printf("스케줄링 정책 : %s\n", policy_name(policy));
    printf("현재 nice 값  : %d\n", nice_val);

    // 일반 사용자는 nice 값을 높이는 것(우선순위 낮추기)만 가능
    if (setpriority(PRIO_PROCESS, 0, nice_val + 5) == 0) {
        printf("변경된 nice 값: %d\n", getpriority(PRIO_PROCESS, 0));
    } else {
        perror("setpriority");
    }

    // 현재 실행 중인 CPU 코어 번호 확인
    printf("현재 CPU 코어 : %d\n", sched_getcpu());
    return EXIT_SUCCESS;
}
```

```bash
gcc -Wall -Wextra -std=c11 sched_info.c -o sched_info
./sched_info
```

```text
현재 PID      : 21044
스케줄링 정책 : SCHED_OTHER (CFS/EEVDF)
현재 nice 값  : 0
변경된 nice 값: 5
현재 CPU 코어 : 3
```

---

## 5.7 멀티코어(SMP) 스케줄링에서의 고려사항

현대 서버와 노트북은 멀티코어(SMP) 환경이므로 스케줄러는 다음 두 가지를 함께 고민해야 합니다.

1. **캐시 친화도(Cache Affinity)**: 방금 CPU 2에서 실행된 스레드는 CPU 2의 L1/L2 캐시에 데이터가 따뜻하게 남아 있습니다. 다른 코어로 옮기면 캐시 미스가 급증합니다.
2. **부하 분산(Load Balancing)**: 그렇다고 CPU 2에만 작업이 몰리고 CPU 3이 놀고 있으면 안 됩니다. Linux 커널은 코어별 런큐(per-CPU runqueue)를 두고 주기적으로 work stealing/load balancing을 수행하며, **NUMA** 구조에서는 메모리 노드가 가까운 코어로 이동을 우선합니다.

---

## 요약

- 스케줄링은 **반환 시간, 응답 시간, 처리량, 공정성** 사이의 균형을 맞추는 문제입니다.
- **FIFO**는 호위 효과가 있고, **SJF/STCF**는 평균 반환 시간이 좋지만 실행 시간을 미리 알 수 없으며, **Round Robin**은 응답성이 뛰어나지만 타임 슬라이스 선택이 중요합니다.
- **MLFQ**는 작업의 과거 CPU/I/O 행동을 관찰해 동적으로 우선순위를 조정하고, 주기적인 Priority Boost로 기아를 방지합니다.
- Linux의 **CFS**는 `vruntime`과 레드-블랙 트리로 공정성을 보장했으며, Linux 6.6+의 **EEVDF**는 **lag(실행 자격)**과 **가상 마감 시한(`vd`)**을 도입해 공정성과 짧은 지연 시간을 동시에 달성했습니다.

---

## 연습문제

1. 작업 P1(도착 0, 실행 8), P2(도착 1, 실행 4), P3(도착 2, 실행 2)가 주어졌을 때, **FIFO**, **STCF**, **Round Robin(quantum=2)** 각각의 간트 차트, 평균 반환 시간, 평균 응답 시간을 계산해 비교하세요.
2. MLFQ에서 I/O 바운드 작업이 상위 큐에 계속 머물 수 있는 이유와, 악의적인 프로세스가 이를 악용하는 방식 및 해결책을 설명하세요.
3. Linux에서 두 개의 동일한 CPU 바운드 루프 프로그램을 실행하되 하나는 `nice -n 0`, 다른 하나는 `nice -n 10`으로 동일한 단일 코어(`taskset -c 0`)에 고정해 실행한 뒤, `top` 또는 `htop`으로 CPU 점유율 비율을 관찰하고 가중치(`1.25^10`)와 비교해 보세요.
4. EEVDF에서 `lag >= 0` 조건이 없다면 어떤 문제가 발생할지 기아(starvation) 관점에서 설명하세요.

---

[◀ 이전: 4장. 프로세스 생성: fork, exec, wait](ch04-프로세스생성_fork_exec_wait.md) | [📖 목차](00-목차.md) | [다음: 6장. 스레드와 멀티스레딩 모델 ▶](ch06-스레드와멀티스레딩모델.md)
