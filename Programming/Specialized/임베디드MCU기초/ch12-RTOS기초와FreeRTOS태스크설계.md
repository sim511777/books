# 12장. RTOS 기초와 FreeRTOS 태스크 설계

[◀ 이전: 11장. DMA와 저전력 모드 설계](ch11-DMA와저전력모드설계.md) | [📖 목차](00-목차.md) | [다음: 13장. RTOS 동기화: 큐, 뮤텍스, ISR 통신 ▶](ch13-RTOS동기화_큐_뮤텍스_ISR통신.md)

---

펌웨어 규모가 커지면 슈퍼루프(`while (1)`) 하나에 모든 기능을 넣는 방식은 빠르게 한계에 부딪힌다. 센서 읽기, 통신 프로토콜 파싱, 디스플레이 갱신, 버튼 입력 처리를 단일 루프로 엮다 보면 어느 한 작업이 지연되는 순간 다른 작업의 타이밍이 무너진다. 이 장에서는 실시간 운영체제(RTOS, Real-Time Operating System)가 이 문제를 어떻게 해결하는지 살펴보고, 임베디드 현장에서 가장 널리 쓰이는 FreeRTOS의 태스크 설계, 스케줄링, 메모리 관리, 스택 오버플로 대응 전략을 다룬다.

---

## 12.1 슈퍼루프의 한계와 RTOS가 필요한 시점

### 슈퍼루프(베어메탈) 구조의 전형적인 병목

슈퍼루프 방식은 구조가 단순하고 오버헤드가 없다는 장점이 있지만, **실시간성(Determinism)** 요구가 서로 다른 작업들이 섞이면 관리 비용이 급증한다.

| 구분 | 슈퍼루프 (Bare-metal) | 선점형 RTOS (FreeRTOS 등) |
| :--- | :--- | :--- |
| 실행 모델 | 단일 스레드 순차 폴링 + ISR | 우선순위 기반 다중 태스크 + ISR |
| 응답 지연 제어 | 가장 긴 루프 구간에 종속 | 최고 우선순위 준비 태스크로 즉시 전환 |
| 지연 처리 | 상태 머신 + 비차단 타이머 직접 구현 | `vTaskDelayUntil()`로 직관적 주기 제어 |
| RAM 오버헤드 | 거의 없음 | 태스크당 TCB + 독립 스택 필요 |
| 디버깅 난이도 | 단순 | 동기화 버그·스택 부족 고려 필요 |
| 적합한 규모 | 단순 센서 노드, 단일 기능 제어기 | 통신 스택 + UI + 다중 센서 + 제어 루프 |

> [!NOTE]
> RTOS는 "빠른 운영체제"가 아니라 **"예측 가능한 운영체제"**다. 평균 처리량은 오히려 컨텍스트 스위칭 오버헤드 때문에 베어메탈보다 약간 낮을 수 있지만, **최악의 경우 응답 시간(Worst-Case Execution Time, WCET)**을 설계자가 통제할 수 있다는 것이 핵심 가치다.

### Hard Real-Time vs Soft Real-Time

- **Hard Real-Time**: 마감 시한(Deadline)을 한 번이라도 놓치면 시스템 실패나 안전 사고로 이어진다(모터 FOC 제어, 에어백 전개, 산업용 PLC).
- **Soft Real-Time**: 간헐적인 지연이 품질 저하로 이어지지만 치명적이지 않다(BLE 센서 로그 전송, OLED 화면 갱신, 배터리 잔량 표시).

---

## 12.2 FreeRTOS 스케줄러와 Cortex-M 컨텍스트 스위칭

FreeRTOS는 ARM Cortex-M에서 세 가지 핵심 예외(Exception)를 활용해 선점형 멀티태스킹을 구현한다.

1. **SysTick**: 일정 주기(예: 1ms, `configTICK_RATE_HZ = 1000`)마다 인터럽트를 발생시켜 틱 카운트를 증가시키고, 대기 시간이 끝난 태스크를 깨운다.
2. **PendSV**: 실제 컨텍스트 스위칭을 수행하는 예외다. 가장 낮은 인터럽트 우선순위로 설정하여, 다른 긴급 ISR이 모두 끝난 뒤 안전하게 레지스터를 교체한다.
3. **SVC**: 스케줄러를 최초 기동(`vTaskStartScheduler()`)할 때 첫 번째 태스크의 컨텍스트를 복원하는 데 사용한다.

```mermaid
flowchart LR
    A["Running 태스크 A"] -->|"SysTick / ISR에서 깨어남"| B["PendSV 요청 (SCB->ICSR)"]
    B -->|"현재 진행 중인 ISR 종료 대기"| C["PendSV Handler 실행"]
    C -->|"R4-R11 저장, PSP 갱신"| D["pxCurrentTCB 변경"]
    D -->|"새 태스크 R4-R11 복원"| E["Running 태스크 B"]
```

Cortex-M 하드웨어는 예외 진입 시 `R0-R3, R12, LR, PC, xPSR` 8개 레지스터를 자동으로 스택에 푸시한다. FreeRTOS의 `PendSV_Handler`는 나머지 `R4-R11`(FPU 사용 시 `S16-S31` 포함)을 현재 태스크의 **PSP(Process Stack Pointer)**에 저장하고, 다음 실행할 태스크의 PSP로 교체한 뒤 예외에서 복귀한다.

> [!IMPORTANT]
> Cortex-M에서 **MSP(Main Stack Pointer)**는 부팅 초기화와 모든 인터럽트/예외 핸들러(Handler Mode)에서 공유하며, 각 FreeRTOS 태스크(Thread Mode)는 각자의 **PSP**를 사용한다. 따라서 ISR 내부에서 지역 변수를 크게 잡으면 태스크 스택이 아니라 MSP(링커 스크립트의 `_estack` 영역)가 고갈된다.

---

## 12.3 태스크 상태 머신과 우선순위 설계

FreeRTOS 태스크는 항상 다음 네 가지 상태 중 하나에 놓인다.

```mermaid
stateDiagram-v2
    [*] --> Ready : xTaskCreate()
    Ready --> Running : 스케줄러 선택
    Running --> Ready : 선점 / 타임슬라이스 만료
    Running --> Blocked : vTaskDelay() / 큐·세마포어 대기
    Blocked --> Ready : 타임아웃 / 이벤트 발생
    Running --> Suspended : vTaskSuspend()
    Ready --> Suspended : vTaskSuspend()
    Blocked --> Suspended : vTaskSuspend()
    Suspended --> Ready : vTaskResume()
```

### 우선순위 배치 원칙

FreeRTOS는 숫자가 **클수록 높은 우선순위**를 가진다(`0`은 항상 `Idle` 태스크). 이는 숫자가 작을수록 우선순위가 높은 ARM Cortex-M **NVIC**와 반대 방향이므로 혼동하지 않도록 주의해야 한다.

| 계층 | 권장 우선순위 | 대표 태스크 | 특징 |
| :--- | :--- | :--- | :--- |
| 긴급 제어 | `configMAX_PRIORITIES - 1` (예: 4) | 비상 정지 처리, 모터 제어 루프 | 실행 시간 극단적으로 짧게 유지 |
| 고속 통신 수신 | 3 | UART/CAN 프레임 파싱 태스크 | ISR에서 깨워 즉시 버퍼 비우기 |
| 주기 센서 측정 | 2 | I2C/SPI 센서 샘플링, 필터링 | `vTaskDelayUntil()`로 지터 최소화 |
| 일반 로직/UI | 1 | OLED 갱신, 상태 표시 LED, 로깅 | 다소 지연되어도 시스템 안정 |
| 유휴 작업 | 0 | `Idle` 태스크 | 저전력 `WFI` 진입, 삭제된 태스크 메모리 회수 |

---

## 12.4 `FreeRTOSConfig.h` 핵심 설정

실무 프로젝트에서 반드시 검토해야 하는 `FreeRTOSConfig.h` 설정은 다음과 같다.

```c
#ifndef FREERTOS_CONFIG_H
#define FREERTOS_CONFIG_H

#include <stdint.h>
extern uint32_t SystemCoreClock;

/* 스케줄링 기본 설정 */
#define configUSE_PREEMPTION                    1
#define configUSE_TIME_SLICING                  1
#define configCPU_CLOCK_HZ                      ( SystemCoreClock )
#define configTICK_RATE_HZ                      ( ( TickType_t ) 1000 )
#define configMAX_PRIORITIES                    ( 5 )
#define configMINIMAL_STACK_SIZE                ( ( uint16_t ) 128 )

/* 메모리 할당 */
#define configSUPPORT_STATIC_ALLOCATION         1
#define configSUPPORT_DYNAMIC_ALLOCATION        1
#define configTOTAL_HEAP_SIZE                   ( ( size_t ) ( 16 * 1024 ) )

/* 안정성 및 디버깅 훅 */
#define configCHECK_FOR_STACK_OVERFLOW          2
#define configUSE_MALLOC_FAILED_HOOK            1
#define configUSE_IDLE_HOOK                     0
#define configUSE_TICK_HOOK                     0

/* Cortex-M NVIC 우선순위 매핑 (4비트 구현 MCU 기준, 예: STM32F4) */
#define configPRIO_BITS                         4
#define configLIBRARY_LOWEST_INTERRUPT_PRIORITY         15
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY    5
#define configKERNEL_INTERRUPT_PRIORITY         ( configLIBRARY_LOWEST_INTERRUPT_PRIORITY << (8 - configPRIO_BITS) )
#define configMAX_SYSCALL_INTERRUPT_PRIORITY    ( configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY << (8 - configPRIO_BITS) )

/* FreeRTOS 핸들러 매핑 */
#define vPortSVCHandler     SVC_Handler
#define xPortPendSVHandler  PendSV_Handler
#define xPortSysTickHandler SysTick_Handler

#endif /* FREERTOS_CONFIG_H */
```

> [!WARNING]
> `configMAX_SYSCALL_INTERRUPT_PRIORITY`보다 **더 높은 우선순위**(STM32 기준 숫자 `0~4`)를 가진 ISR 내부에서는 절대로 `xQueueSendFromISR()` 같은 FreeRTOS API를 호출하면 안 된다. 해당 인터럽트는 FreeRTOS의 임계 영역(`BASEPRI` 마스킹)을 무시하고 진입하므로 커널 자료구조가 손상된다.

---

## 12.5 태스크 생성: 동적 할당 vs 정적 할당

FreeRTOS는 힙(`heap_4.c` 등)을 사용하는 `xTaskCreate()`와, 컴파일 시점에 정적 배열로 TCB와 스택을 확정하는 `xTaskCreateStatic()`을 모두 제공한다.

### 정밀한 주기 실행: `vTaskDelay()` vs `vTaskDelayUntil()`

- `vTaskDelay(ticks)`: **호출 시점부터** 지정한 틱만큼 대기한다. 작업 수행 시간만큼 다음 주기가 계속 밀리는 **누적 드리프트(Drift)**가 발생한다.
- `vTaskDelayUntil(&last_wake, period)`: **이전 기상 시각 기준**으로 정확한 주기를 유지한다.

```c
#include "FreeRTOS.h"
#include "task.h"
#include <stdint.h>

/* 정적 할당용 TCB 및 스택 버퍼 (단위: StackType_t, Cortex-M에서 4바이트) */
#define SENSOR_STACK_WORDS   256U
static StaticTask_t s_sensor_tcb;
static StackType_t  s_sensor_stack[SENSOR_STACK_WORDS];

static void vHeartbeatTask(void *pvParameters)
{
    (void)pvParameters;
    const TickType_t xPeriod = pdMS_TO_TICKS(500);

    for (;;)
    {
        /* LED 토글: 상대 지연으로도 충분 */
        board_led_toggle();
        vTaskDelay(xPeriod);
    }
}

static void vSensorTask(void *pvParameters)
{
    (void)pvParameters;
    const TickType_t xPeriod = pdMS_TO_TICKS(10); /* 정확한 100Hz 샘플링 */
    TickType_t xLastWakeTime = xTaskGetTickCount();

    for (;;)
    {
        /* 수행 시간이 1~3ms로 변동되어도 10ms 주기를 유지 */
        sensor_sample_once();
        vTaskDelayUntil(&xLastWakeTime, xPeriod);
    }
}

int main(void)
{
    board_clock_and_gpio_init();

    /* 동적 생성: 단순 하트비트 태스크 (스택 128 words = 512 bytes) */
    BaseType_t ok = xTaskCreate(
        vHeartbeatTask,
        "heartbeat",
        128U,
        NULL,
        1U,
        NULL
    );
    configASSERT(ok == pdPASS);

    /* 정적 생성: RAM 부족이나 단편화가 허용되지 않는 핵심 태스크 */
    TaskHandle_t hSensor = xTaskCreateStatic(
        vSensorTask,
        "sensor",
        SENSOR_STACK_WORDS,
        NULL,
        2U,
        s_sensor_stack,
        &s_sensor_tcb
    );
    configASSERT(hSensor != NULL);

    /* 스케줄러 기동 (정상 상황에서는 반환되지 않음) */
    vTaskStartScheduler();

    for (;;)
    {
        /* 힙 부족 등으로 스케줄러 시작 실패 시 도달 */
    }
}
```

> [!TIP]
> `xTaskCreate()`의 `usStackDepth` 인자는 **바이트(byte)가 아니라 워드(`StackType_t`, 32비트 Cortex-M에서 4바이트) 단위**다. `256`을 전달하면 실제 스택 크기는 `1024바이트`가 된다.

---

## 12.6 FreeRTOS 힙 구현체 비교 (`heap_1` ~ `heap_5`)

| 구현체 | 특징 | 권장 사용처 |
| :--- | :--- | :--- |
| `heap_1.c` | 할당만 가능, 해제(`vPortFree`) 불가 | 부팅 시 태스크 고정 생성, 인증 요구 시스템 |
| `heap_2.c` | 해제 가능, 인접 블록 병합 없음(단편화 발생) | 레거시 유지보수(신규 프로젝트 비권장) |
| `heap_3.c` | 표준 `malloc`/`free`를 스케줄러 잠금으로 래핑 | libc 힙과 통합이 필요한 특수 환경 |
| `heap_4.c` | 해제 가능 + 인접 빈 블록 병합 | **대부분의 실무 STM32/ESP32 프로젝트 기본값** |
| `heap_5.c` | `heap_4`와 동일 + 비연속 RAM 영역 통합 관리 | 내부 SRAM + 외부 SDRAM 혼합 사용 시 |

---

## 12.7 스택 오버플로 감지와 워터마크 측정

RTOS에서 가장 흔하고 진단하기 어려운 버그는 태스크 스택 오버플로다. 인접한 다른 태스크의 TCB나 전역 변수를 조용히 덮어써서 수 분 뒤에 엉뚱한 `HardFault`를 유발하기 때문이다.

### `uxTaskGetStackHighWaterMark()`로 여유 공간 점검

태스크가 시작된 이후 **가장 많이 스택을 사용했을 때 남아 있던 최소 여유 워드 수**를 반환한다. 값이 `0`에 가까워지면 즉시 스택을 늘려야 한다.

```c
#include <stdio.h>

void diag_print_stack_usage(TaskHandle_t handle, const char *name)
{
    UBaseType_t remain_words = uxTaskGetStackHighWaterMark(handle);
    printf("[%s] stack min free: %lu words (%lu bytes)\r\n",
           name,
           (unsigned long)remain_words,
           (unsigned long)(remain_words * sizeof(StackType_t)));
}
```

### 스택 오버플로 및 malloc 실패 훅

```c
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName)
{
    (void)xTask;
    /* 실무에서는 UART/RTT로 긴급 로그를 남기고 안전한 상태로 리셋 */
    uart_polling_puts("FATAL: Stack overflow in task: ");
    uart_polling_puts(pcTaskName);
    uart_polling_puts("\r\n");

    taskDISABLE_INTERRUPTS();
    for (;;)
    {
    }
}

void vApplicationMallocFailedHook(void)
{
    uart_polling_puts("FATAL: FreeRTOS heap allocation failed\r\n");
    taskDISABLE_INTERRUPTS();
    for (;;)
    {
    }
}
```

출력 예시:

```text
[heartbeat] stack min free: 82 words (328 bytes)
[sensor] stack min free: 114 words (456 bytes)
FATAL: Stack overflow in task: sensor
```

`configCHECK_FOR_STACK_OVERFLOW`는 `2`로 설정하는 것을 권장한다. `1`은 컨텍스트 스위칭 시점에 SP가 범위를 벗어났는지만 검사하지만, `2`는 스택 끝부분 16바이트에 채워둔 `0xA5A5A5A5` 패턴이 손상되었는지까지 확인하므로 일시적 오버플로도 놓치지 않는다.

---

## 12.8 흔한 실수와 안티패턴

1. **태스크 함수에서 `return` 하기**: FreeRTOS 태스크는 반드시 무한 루프(`for (;;)`)로 실행되거나, 종료 직전 `vTaskDelete(NULL)`을 호출해야 한다.
2. **태스크 내부에서 바쁜 대기(`while` 폴링)**: 높은 우선순위 태스크가 `vTaskDelay()` 없이 폴링하면 낮은 우선순위 태스크는 영원히 실행되지 못한다(**기아 상태, Starvation**).
3. **`printf` 호출과 과소 스택**: `newlib-nano`의 `printf`라도 포맷 문자열 파싱에 수백 바이트 이상의 스택을 사용한다. 로그 출력이 있는 태스크는 최소 256~512 words 이상으로 잡아야 한다.
4. **ISR과 태스크 우선순위 혼동**: NVIC 우선순위는 낮을수록 긴급하고, FreeRTOS 태스크 우선순위는 클수록 긴급하다.

---

## 요약

- RTOS는 평균 속도가 아니라 **최악의 경우 응답 시간의 예측 가능성**을 확보하기 위해 사용한다.
- ARM Cortex-M에서 FreeRTOS는 **SysTick**, **PendSV**, **SVC** 예외와 **PSP/MSP 분리 구조**로 컨텍스트 스위칭을 수행한다.
- 정확한 주기 작업에는 `vTaskDelay()` 대신 **`vTaskDelayUntil()`**을 사용하여 누적 드리프트를 방지한다.
- 메모리 단편화 방지를 위해 **`heap_4.c`**를 기본으로 쓰고, 핵심 태스크에는 **`xTaskCreateStatic()`**을 고려한다.
- `configCHECK_FOR_STACK_OVERFLOW = 2`, `vApplicationMallocFailedHook`, `uxTaskGetStackHighWaterMark()`는 양산 펌웨어의 필수 안전장치다.

## 연습문제

1. `vHeartbeatTask`가 LED 토글에 `2ms`를 소모한다고 가정할 때, `vTaskDelay(pdMS_TO_TICKS(500))`과 `vTaskDelayUntil(&last, pdMS_TO_TICKS(500))`을 100회 실행한 뒤 누적 시간 차이를 계산해 보라.
2. 4비트 NVIC 우선순위 비트(`configPRIO_BITS = 4`)를 사용하는 MCU에서, DMA 수신 완료 ISR이 `xQueueSendFromISR()`을 호출한다. `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY = 5`일 때 이 DMA ISR에 안전하게 부여할 수 있는 우선순위 범위를 구하라.
3. 기존 `xTaskCreate()` 기반 태스크 2개를 `xTaskCreateStatic()`으로 전환하고, `vApplicationGetIdleTaskMemory()`까지 구현해 보라.
4. `vSensorTask` 내부에 `uint8_t buf[1024];` 지역 배열을 선언하고 `configCHECK_FOR_STACK_OVERFLOW = 2`로 실행했을 때 훅 함수가 호출되는지 확인하라.

---

[◀ 이전: 11장. DMA와 저전력 모드 설계](ch11-DMA와저전력모드설계.md) | [📖 목차](00-목차.md) | [다음: 13장. RTOS 동기화: 큐, 뮤텍스, ISR 통신 ▶](ch13-RTOS동기화_큐_뮤텍스_ISR통신.md)
