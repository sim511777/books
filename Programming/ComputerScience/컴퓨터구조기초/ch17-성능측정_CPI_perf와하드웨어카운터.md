# 17장. 성능 측정: CPI, perf와 하드웨어 카운터

[◀ 이전: 16장. 멀티코어와 캐시 일관성, 메모리 배리어](ch16-멀티코어와캐시일관성_메모리배리어.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 미니 CPU 시뮬레이터와 최적화 프로젝트 ▶](ch18-실전미니CPU시뮬레이터와최적화프로젝트.md)

---

최적화는 추측이 아니라 **측정(Measurement)**에서 시작해야 합니다. 코드가 느릴 때 "캐시 미스 때문일 것이다", "분기 예측이 실패했을 것이다"라고 짐작만 해서는 엉뚱한 곳을 고치기 쉽습니다. 현대 CPU는 내부 파이프라인, 분기 예측기, 캐시, TLB에서 일어나는 사건을 실시간으로 세어 주는 **하드웨어 성능 카운터(Performance Monitoring Counter, PMC)**를 내장하고 있습니다.

이 장에서는 CPU 성능의 기본 방정식인 CPI/IPC 개념을 정리하고, Linux의 `perf` 도구로 하드웨어 카운터를 측정하며, 인텔이 제안한 **Top-Down 마이크로아키텍처 분석(TMAM)**으로 병목의 정확한 위치를 찾아내는 방법을 실습합니다.

---

## 17.1 CPU 성능 방정식: CPI와 IPC

프로그램 실행 시간을 결정하는 가장 유명한 공식은 다음과 같습니다.

$$\text{실행 시간} = \text{명령어 수 (IC)} \times \text{CPI} \times \text{클럭 주기 (}T_{\text{clk}}\text{)} = \frac{\text{IC} \times \text{CPI}}{\text{주파수 (}f\text{)}}$$

- **IC (Instruction Count)**: 프로그램이 실행한 총 동적 명령어 수. 알고리즘과 컴파일러 최적화의 영향을 받습니다.
- **CPI (Cycles Per Instruction)**: 명령어 하나를 처리하는 데 걸린 평균 클럭 사이클 수. 파이프라인 스톨, 캐시 미스, 분기 예측 실패가 늘어날수록 CPI가 커집니다.
- **IPC (Instructions Per Cycle)**: CPI의 역수($1 / \text{CPI}$). 슈퍼스칼라 CPU는 한 사이클에 여러 명령어를 동시에 완료할 수 있으므로 현대 CPU에서는 IPC가 `1.0`을 넘어 `2.5 ~ 4.0` 이상 나오기도 합니다.

> **핵심 포인트**: "명령어 수를 줄였다"고 해서 항상 빨라지는 것은 아닙니다. 예를 들어 SIMD나 복잡한 명령어 때문에 CPI가 더 크게 악화되거나, 반대로 분기를 제거하려고 명령어를 조금 더 썼지만 분기 예측 실패가 사라져 IPC가 두 배로 오르는 경우가 흔합니다.

### 유효 CPI 계산 예시

이상적인 파이프라인의 기본 CPI가 `1.0`인 CPU에서 다음 통계가 측정되었다고 가정합시다.

- 전체 명령어의 20%가 메모리 접근이고, 그중 5%가 LLC 미스(페널티 200 사이클)
- 전체 명령어의 15%가 분기 명령어이고, 그중 4%가 예측 실패(페널티 15 사이클)

$$\text{CPI}_{\text{실제}} = 1.0 + (0.20 \times 0.05 \times 200) + (0.15 \times 0.04 \times 15) = 1.0 + 2.0 + 0.09 = 3.09$$

이 경우 전체 실행 시간의 약 **65%**($2.0 / 3.09$)가 메모리 미스 때문에 소모되고 있으므로, 분기 최적화보다 캐시 최적화가 훨씬 효과적입니다.

---

## 17.2 하드웨어 성능 카운터(PMC)와 PMU

현대 CPU 코어에는 **PMU(Performance Monitoring Unit)**가 있으며, 수십 개의 고정/프로그래밍 가능 카운터 레지스터(MSR)를 제공합니다.

- **고정 카운터(Fixed Counters)**: `cycles`(동작 사이클), `instructions`(완료된 명령어), `ref-cycles`(참조 클럭 사이클) 등 가장 자주 쓰이는 이벤트를 항상 측정합니다.
- **프로그래밍 가능 카운터(General-Purpose Counters)**: 코어당 보통 4~8개가 있으며, `L1-dcache-load-misses`, `branch-misses`, `dTLB-load-misses`, `frontend_bound` 등 수백 가지 마이크로아키텍처 이벤트 중 원하는 것을 선택해 측정합니다.

> **참고 (멀티플렉싱)**: 동시에 8개 이상의 이벤트를 요청하면 Linux 커널이 이벤트를 시분할(Multiplexing)하여 측정한 뒤 비율로 보정합니다. 출력 끝에 `(62.45%)` 같은 비율이 보이면 해당 시간만큼만 샘플링되었다는 뜻입니다.

---

## 17.3 `perf stat`으로 전체 성능 프로파일 확인하기

Linux에서 `perf`를 사용하려면 시스템에 따라 커널 파라미터를 확인해야 할 수 있습니다.

```bash
# 권한 확인 (개발 환경에서 일시적 허용 시)
cat /proc/sys/kernel/perf_event_paranoid
# 필요 시: sudo sysctl -w kernel.perf_event_paranoid=1
```

### 기본 실행과 출력 해석

```bash
perf stat -d ./my_benchmark
```

**실제와 유사한 출력 예시**:

```text
 Performance counter stats for './my_benchmark':

          1,245.32 msec task-clock                       #    0.998 CPUs utilized
                12      context-switches                 #    9.636 /sec
                 1      cpu-migrations                   #    0.803 /sec
             1,042      page-faults                      #  836.733 /sec
     4,120,540,118      cycles                           #    3.309 GHz
     2,890,112,450      instructions                     #    0.70  insn per cycle
       412,330,109      branches                         #  331.104 M/sec
        18,940,211      branch-misses                    #    4.59% of all branches
     1,120,445,890      L1-dcache-loads                  #  899.725 M/sec
       148,210,332      L1-dcache-load-misses            #   13.23% of all L1-dcache accesses
        34,112,890      LLC-loads                        #   27.393 M/sec
        11,880,442      LLC-load-misses                  #   34.83% of all LL-cache accesses

       1.248102341 seconds time elapsed
       1.242110000 seconds user
       0.004120000 seconds sys
```

이 출력에서 주목해야 할 **적신호(Red Flag)**는 세 가지입니다.

| 지표 | 정상 범위 (참고) | 위 출력의 값 | 진단 |
| --- | --- | --- | --- |
| **IPC (`insn per cycle`)** | 1.5 ~ 3.5+ | **0.70** | 심각한 스톨 발생 중 |
| **branch-misses** | < 1% | **4.59%** | 예측하기 어려운 분기 패턴 존재 |
| **L1d / LLC miss rate** | < 3% / < 10% | **13.23% / 34.83%** | 메모리 바운드 가능성 매우 높음 |

### `perf record`와 `perf report`로 핫스팟 찾기

어느 함수와 어느 어셈블리 줄이 병목을 일으키는지 찾으려면 샘플링 프로파일링을 사용합니다.

```bash
# 1. CPU 사이클 및 LLC 미스 샘플 수집
perf record -g -e cycles ./my_benchmark

# 2. 함수별 핫스팟 확인 (터미널 TUI)
perf report --stdio --sort=symbol | head -n 25

# 3. 특정 함수의 어셈블리 라인별 비용 확인
perf annotate -s hot_function
```

---

## 17.4 Top-Down 마이크로아키텍처 분석(TMAM)

단순히 카운터 수십 개를 나열하는 대신, 현대 CPU(Intel, AMD, ARM 모두 지원)는 파이프라인 슬롯(uop 발행 슬롯)을 기준으로 병목을 계층적으로 분류하는 **Top-Down 방법론**을 사용합니다.

```mermaid
flowchart TD
    Root["전체 파이프라인 슬롯 (100%)"]
    Ret["Retiring<br/>(유용한 작업 완료)"]
    Bad["Bad Speculation<br/>(분기 예측 실패, 폐기된 uop)"]
    FE["Frontend Bound<br/>(명령어 페치·디코드 지연)"]
    BE["Backend Bound<br/>(실행 유닛·메모리 대기)"]

    Root --> Ret
    Root --> Bad
    Root --> FE
    Root --> BE

    BE --> Mem["Memory Bound<br/>(캐시/DRAM/TLB 대기)"]
    BE --> Core["Core Bound<br/>(실행 포트 경합, 의존성 체인)"]
```

- **Retiring (완료됨)**: 실제로 유용한 명령어가 완료된 비율. 높을수록 좋지만, 불필요한 명령어가 많을 수 있으므로 절대 시간과 함께 봐야 합니다.
- **Frontend Bound (프런트엔드 병목)**: I-캐시 미스, iTLB 미스, 디코더 대역폭 부족으로 실행 엔진에 명령어를 제때 공급하지 못한 비율입니다.
- **Bad Speculation (잘못된 투기 실행)**: 분기 예측 실패로 인해 파이프라인을 비우고 다시 채우는 데 낭비된 슬롯입니다.
- **Backend Bound (백엔드 병목)**: 명령어는 잘 도착했지만 **Memory Bound**(데이터 캐시/DRAM/TLB 대기) 또는 **Core Bound**(나눗셈, SIMD 포트 포화, 긴 데이터 의존성) 때문에 실행하지 못한 비율입니다.

### `perf stat --topdown` 실행 예시

```bash
perf stat --topdown -a -- ./my_benchmark
```

```text
#        retiring   bad speculation   frontend bound   backend bound
S0-D0-C0   22.4%         18.6%            7.1%            51.9%
```

위 결과처럼 `backend bound`가 51.9%, `bad speculation`이 18.6%라면 최적화 순서는 명확합니다.
1. `Memory Bound`인지 `Core Bound`인지 세부 카운터를 확인해 데이터 구조/메모리 접근 패턴부터 개선합니다.
2. 분기 예측 실패율이 높은 조건문을 브랜치리스(Branchless) 코드나 정렬된 데이터 처리로 바꿉니다.

---

## 17.5 실전 `perf` 비교 실험: 분기 예측과 메모리 접근 패턴

실제로 `perf stat`의 숫자가 코드 변경에 따라 어떻게 반응하는지 확인하기 위해, 정렬 여부에 따른 분기 예측 실패율 차이와 순차/스트라이드 접근에 따른 캐시 미스 차이를 측정하는 간단한 C 벤치마크를 실행해 봅니다.

```c
// perf_lab.c
// 컴파일: gcc -O2 perf_lab.c -o perf_lab
// 실행:
//   perf stat -d ./perf_lab unsorted
//   perf stat -d ./perf_lab sorted
//   perf stat -d ./perf_lab strided
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define SIZE (1 << 20) // 1M 원소 (4MB)

static int cmp_int(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y);
}

static uint64_t bench_branch(const int *arr, int n) {
    uint64_t sum = 0;
    for (int r = 0; r < 100; r++) {
        for (int i = 0; i < n; i++) {
            if (arr[i] >= 128) {
                sum += (uint64_t)arr[i];
            }
        }
    }
    return sum;
}

static uint64_t bench_strided(const int *arr, int n) {
    uint64_t sum = 0;
    for (int r = 0; r < 200; r++) {
        for (int offset = 0; offset < 64; offset++) {
            for (int i = offset; i < n; i += 64) {
                sum += (uint64_t)arr[i];
            }
        }
    }
    return sum;
}

int main(int argc, char **argv) {
    const char *mode = (argc > 1) ? argv[1] : "unsorted";
    int *arr = malloc((size_t)SIZE * sizeof(int));
    if (!arr) return 1;

    srand(42);
    for (int i = 0; i < SIZE; i++) {
        arr[i] = rand() % 256;
    }

    uint64_t result = 0;
    if (strcmp(mode, "sorted") == 0) {
        qsort(arr, SIZE, sizeof(int), cmp_int);
        result = bench_branch(arr, SIZE);
    } else if (strcmp(mode, "strided") == 0) {
        result = bench_strided(arr, SIZE);
    } else {
        result = bench_branch(arr, SIZE);
    }

    printf("mode=%s result=%llu\n", mode, (unsigned long long)result);
    free(arr);
    return 0;
}
```

### 예상 측정 결과 비교

| 실행 모드 | `IPC` | `branch-misses` | `L1-dcache-load-misses` | 주된 병목 (Top-Down) |
| --- | ---: | ---: | ---: | --- |
| `unsorted` | ~0.85 | **~18.5%** | ~0.4% | **Bad Speculation** |
| `sorted` | **~2.60** | **~0.02%** | ~0.4% | Retiring |
| `strided` | **~0.42** | ~0.01% | **~24.8%** | **Backend / Memory Bound** |

같은 배열과 거의 같은 연산량인데도, `unsorted`는 예측 불가능한 분기 때문에 `Bad Speculation`으로, `strided`는 64개(`256B`) 간격의 점프 접근 때문에 `Memory Bound`로 무너집니다.

### 자주 쓰는 `perf` 명령어 치트시트

| 목적 | 명령어 |
| --- | --- |
| 지원 이벤트 목록 조회 | `perf list` |
| 기본 통계 및 캐시/분기 상세 측정 | `perf stat -d ./bin` |
| 특정 이벤트 지정 측정 | `perf stat -e cycles,instructions,branch-misses,dTLB-load-misses ./bin` |
| CPU 코어 고정 측정 | `taskset -c 0 perf stat -d ./bin` |
| Top-Down 병목 비율 확인 | `perf stat --topdown -a -- ./bin` |
| 콜 그래프 포함 샘플 수집 | `perf record -g -e cycles ./bin` |
| 함수별 핫스팟 리포트 | `perf report --stdio --sort=symbol` |
| 어셈블리 줄 단위 비용 확인 | `perf annotate -s func_name` |

> **팁 (macOS / Windows 환경)**: Linux가 아닌 환경에서는 macOS의 **Xcode Instruments (CPU Profiler / Counters)**, **Apple Silicon용 `xctrace`**, Windows의 **Visual Studio Profiler**, **Intel VTune Profiler**, 또는 **AMD uProf**가 동일한 하드웨어 성능 카운터를 제공합니다.

---

## 17.6 측정할 때 흔히 빠지는 함정

벤치마크와 `perf` 결과를 신뢰하려면 다음 변수를 반드시 통제해야 합니다.

1. **CPU 주파수 스케일링(Turbo Boost / Power Saving)**: 실행마다 클럭이 달라집니다. 측정 시에는 `performance` 거버너를 사용하거나 최소한 중앙값과 분산을 확인하세요.
2. **컴파일러의 죽은 코드 제거(Dead Code Elimination)**: 계산 결과를 사용하지 않으면 `-O2`/`-O3`에서 루프 전체가 사라집니다. 결과값을 출력하거나 `volatile` 싱크에 누적하세요.
3. **콜드 캐시 vs 웜 캐시**: 첫 번째 실행은 파일 I/O와 명령어 캐시 워밍업 비용이 섞이므로 워밍업(Warm-up) 반복 후 본 측정을 수행합니다.
4. **백그라운드 노이즈와 코어 이동**: `taskset -c 0 ./my_benchmark`로 특정 코어에 고정(CPU Pinning)하면 코어 마이그레이션으로 인한 캐시 오염을 줄일 수 있습니다.
5. **측정 코드 자체의 오버헤드**: `rdtsc`나 `clock_gettime()`을 너무 짧은 루프 안에 넣으면 측정 비용이 본 작업보다 커집니다.

---

## 요약

- CPU 실행 시간은 $\text{IC} \times \text{CPI} / f$로 결정되며, 실제 성능 개선을 위해서는 명령어 수뿐 아니라 **IPC**와 **미스 페널티**를 함께 분석해야 합니다.
- `perf stat -d`는 사이클, 명령어 수, IPC, 분기 미스, L1/LLC 캐시 미스를 한눈에 보여 주는 기본 진단 도구이며, `perf record`/`annotate`는 어셈블리 수준까지 병목을 좁혀 줍니다.
- **Top-Down(TMAM)** 분석은 모든 병목을 `Retiring`, `Bad Speculation`, `Frontend Bound`, `Backend Bound(Memory/Core)` 4가지 버킷으로 나누어 최적화 우선순위를 객관적으로 정해 줍니다.

## 연습문제

1. **유효 CPI 계산**: 기본 CPI가 `0.5`(2-wide 슈퍼스칼라)인 프로세서에서, 명령어의 25%가 load/store이고 L1 미스율이 8%(L2 히트 12사이클), 그중 20%가 DRAM까지 간다(200사이클)고 가정할 때 평균 유효 CPI를 구해 보세요.
2. **`perf stat` 실습**: 정렬되지 않은 난수 배열에서 `arr[i] >= 128`인 원소를 더하는 프로그램과, 먼저 `qsort()`로 정렬한 뒤 같은 루프를 도는 프로그램의 `branch-misses`와 `IPC`를 `perf stat`으로 비교해 보세요.
3. **핫스팟 분석**: 자신이 작성한 C/Python 프로그램 하나에 대해 `perf record -g`와 `perf report`를 실행해 상위 3개 함수의 CPU 점유율을 정리해 보세요.
4. **Top-Down 해석**: 어떤 서버 프로그램의 Top-Down 결과가 `Retiring 35%, Bad Speculation 5%, Frontend Bound 45%, Backend Bound 15%`로 나왔습니다. 이 경우 데이터 구조 패딩과 I-캐시/코드 레이아웃(PGO, LTO) 중 어떤 최적화부터 시도해야 할지 근거와 함께 설명해 보세요.

---

[◀ 이전: 16장. 멀티코어와 캐시 일관성, 메모리 배리어](ch16-멀티코어와캐시일관성_메모리배리어.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 미니 CPU 시뮬레이터와 최적화 프로젝트 ▶](ch18-실전미니CPU시뮬레이터와최적화프로젝트.md)
