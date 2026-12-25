# 13장. RTOS 동기화: 큐, 뮤텍스, ISR 통신

[◀ 이전: 12장. RTOS 기초와 FreeRTOS 태스크 설계](ch12-RTOS기초와FreeRTOS태스크설계.md) | [📖 목차](00-목차.md) | [다음: 14장. 임베디드 Rust와 no_std 환경 구축 ▶](ch14-임베디드Rust와no_std환경구축.md)

---

여러 태스크와 인터럽트가 동시에 동작하기 시작하면 곧바로 **공유 자원 충돌**, **데이터 유실**, **우선순위 역전**, **데드락** 같은 동시성 문제가 나타난다. FreeRTOS는 이를 안전하게 다루기 위해 **큐(Queue)**, **뮤텍스(Mutex)**, **세마포어(Semaphore)**, **이벤트 그룹(Event Group)**, **태스크 알림(Task Notification)**을 제공한다. 이 장에서는 각 도구의 내부 동작과 선택 기준, 그리고 ISR에서 태스크로 데이터를 넘기는 표준 패턴을 실전 코드로 정리한다.

---

## 13.1 동기화 프리미티브 선택 가이드

모든 문제를 뮤텍스나 전역 변수로 해결하려 하면 성능과 안정성이 모두 나빠진다. 전달할 데이터의 형태와 소유권 개념에 따라 적절한 프리미티브를 선택해야 한다.

| 도구 | 주요 용도 | 데이터 전달 | 우선순위 상속 | RAM 오버헤드 |
| :--- | :--- | :--- | :--- | :--- |
| **Queue** | 태스크 간/ISR→태스크 데이터 패킷 전달 | 가능 (값 복사 FIFO) | 없음 | 큼 (항목 크기 × 길이) |
| **Mutex** | 공유 자원 보호 (I2C/SPI 버스, LCD 등) | 불가 (소유권 잠금) | **지원** | 중간 |
| **Binary Semaphore** | 단순 사건 신호 (ISR→태스크 깨우기) | 불가 | 없음 | 중간 |
| **Counting Semaphore** | 가용 자원 개수 추적, 다중 이벤트 누적 | 개수만 | 없음 | 중간 |
| **Event Group** | 여러 조건의 AND/OR 조합 대기 | 비트 플래그 (24비트) | 없음 | 중간 |
| **Task Notification** | 단일 수신 태스크 대상 초고속 신호/값 전달 | 32비트 값 1개 | 없음 | **추가 할당 없음** |

> [!TIP]
> 인터럽트에서 **단 하나의 처리 태스크**를 깨우는 용도라면 바이너리 세마포어보다 **Task Notification**이 RAM을 아끼면서도 약 45% 더 빠르다.

---

## 13.2 Queue: 값 복사 기반 스레드 안전 FIFO

FreeRTOS 큐는 포인터가 아니라 **데이터 자체를 복사(Copy-by-value)**하여 저장한다. 따라서 송신 측이 지역 변수나 임시 버퍼를 큐에 넣은 직후 덮어써도 수신 측 데이터는 안전하다.

```c
#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"
#include <stdint.h>
#include <stdio.h>

typedef struct {
    uint32_t timestamp_ms;
    int16_t  temp_x100;   /* 25.34°C -> 2534 */
    uint16_t hum_x100;    /* 61.20%  -> 6120 */
} SensorSample_t;

static QueueHandle_t s_sensor_queue = NULL;

static void vProducerTask(void *pvParameters)
{
    (void)pvParameters;
    TickType_t xLastWake = xTaskGetTickCount();
    SensorSample_t sample;

    for (;;)
    {
        sample.timestamp_ms = xTaskGetTickCount();
        sample.temp_x100    = read_temp_x100();
        sample.hum_x100     = read_hum_x100();

        /* 큐가 가득 차면 최대 10ms 대기 */
        if (xQueueSend(s_sensor_queue, &sample, pdMS_TO_TICKS(10)) != pdPASS)
        {
            /* 드롭 카운터 증가 등 장애 계측 */
            stats_inc_queue_drop();
        }
        vTaskDelayUntil(&xLastWake, pdMS_TO_TICKS(100));
    }
}

static void vLoggerTask(void *pvParameters)
{
    (void)pvParameters;
    SensorSample_t rx;

    for (;;)
    {
        /* 데이터가 올 때까지 CPU를 0% 사용하며 Blocked 대기 */
        if (xQueueReceive(s_sensor_queue, &rx, portMAX_DELAY) == pdPASS)
        {
            printf("[%lu ms] T=%d.%02d C, H=%u.%02u %%\r\n",
                   (unsigned long)rx.timestamp_ms,
                   rx.temp_x100 / 100, (rx.temp_x100 >= 0 ? rx.temp_x100 % 100 : (-rx.temp_x100) % 100),
                   rx.hum_x100 / 100, rx.hum_x100 % 100);
        }
    }
}

void app_queue_init(void)
{
    s_sensor_queue = xQueueCreate(8U, sizeof(SensorSample_t));
    configASSERT(s_sensor_queue != NULL);

    xTaskCreate(vProducerTask, "producer", 192U, NULL, 2U, NULL);
    xTaskCreate(vLoggerTask,   "logger",   320U, NULL, 1U, NULL);
}
```

### 큰 버퍼를 전달할 때의 패턴

프레임 크기가 256~1500바이트처럼 크다면 큐에 직접 복사하면 RAM 낭비와 복사 비용이 커진다. 이때는 **정적 메모리 풀(Memory Pool)에서 확보한 버퍼의 포인터**만 큐에 전달하고, 수신 태스크가 처리를 마친 뒤 풀에 반납하는 방식을 사용한다.

---

## 13.3 Mutex와 우선순위 역전(Priority Inversion)

여러 태스크가 동일한 **I2C 버스**를 공유한다면, 한 태스크가 트랜잭션을 수행하는 도중 다른 태스크가 끼어들지 못하도록 **뮤텍스**로 보호해야 한다.

### 우선순위 역전과 우선순위 상속

```mermaid
sequenceDiagram
    participant L as Low 태스크 (우선순위 1)
    participant M as Medium 태스크 (우선순위 2)
    participant H as High 태스크 (우선순위 3)
    Note over L: 뮤텍스 획득 (I2C 사용)
    H->>L: 선점 시도 -> 뮤텍스 대기 (Blocked)
    Note over L: 우선순위 상속: L이 임시로 3으로 상승!
    M->>L: 선점 불가 (3 > 2)
    Note over L: I2C 작업 완료 후 뮤텍스 해제 (우선순위 1로 복원)
    L->>H: 뮤텍스 전달 -> H 즉시 실행
```

만약 뮤텍스 대신 **바이너리 세마포어**로 I2C 버스를 보호하면 우선순위 상속이 동작하지 않는다. 그 결과 중간 우선순위 태스크 `M`이 `L`을 선점하여 `H`가 무한정 밀리는 **무한 우선순위 역전(Unbounded Priority Inversion)**이 발생한다.

### I2C 버스 보호 예제

```c
#include "semphr.h"

static SemaphoreHandle_t s_i2c_mutex = NULL;

void i2c_bus_init(void)
{
    s_i2c_mutex = xSemaphoreCreateMutex();
    configASSERT(s_i2c_mutex != NULL);
}

int i2c_write_read_safe(uint8_t addr, const uint8_t *tx, size_t tx_len,
                        uint8_t *rx, size_t rx_len, uint32_t timeout_ms)
{
    if (xSemaphoreTake(s_i2c_mutex, pdMS_TO_TICKS(timeout_ms)) != pdTRUE)
    {
        return -1; /* 버스 점유 타임아웃 */
    }

    int rc = hal_i2c_write_read(addr, tx, tx_len, rx, rx_len);

    xSemaphoreGive(s_i2c_mutex);
    return rc;
}
```

> [!WARNING]
> **뮤텍스는 ISR에서 사용할 수 없다.** 뮤텍스는 "소유한 태스크만 해제한다"는 개념과 우선순위 상속 로직을 포함하기 때문이다. 또한 데드락을 방지하려면 두 개 이상의 뮤텍스를 잡는 모든 코드 경로에서 **획득 순서를 항상 동일하게 고정**해야 한다(예: 항상 `i2c_mutex` → `flash_mutex` 순).

---

## 13.4 ISR과 태스크 통신: `FromISR` API와 Deferred Interrupt

ISR은 가능한 한 짧게 유지하고, 무거운 파싱·통신·연산은 태스크로 넘기는 **지연 인터럽트 처리(Deferred Interrupt Processing)**가 RTOS의 핵심 설계 패턴이다.

### `pxHigherPriorityTaskWoken`과 `portYIELD_FROM_ISR()`

ISR 내부에서 호출하는 FreeRTOS API는 반드시 `FromISR` 접미사가 붙은 함수를 써야 하며, 절대 블로킹(타임아웃) 인자를 받지 않는다.

```c
static TaskHandle_t s_uart_rx_task = NULL;

void USART2_IRQHandler(void)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    if (USART2->SR & USART_SR_RXNE)
    {
        uint8_t ch = (uint8_t)(USART2->DR & 0xFFU);
        ringbuf_push_isr(&g_uart_rx_rb, ch);

        if (ch == '\n' && s_uart_rx_task != NULL)
        {
            /* 한 줄이 완성되었으므로 수신 파싱 태스크에 알림 */
            vTaskNotifyGiveFromISR(s_uart_rx_task, &xHigherPriorityTaskWoken);
        }
    }

    /* 깨어난 태스크가 현재 태스크보다 우선순위가 높으면 즉시 PendSV 요청 */
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

static void vUartRxTask(void *pvParameters)
{
    (void)pvParameters;
    char line[128];

    for (;;)
    {
        /* ISR이 알림을 보낼 때까지 대기 (누적 횟수 반환) */
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);

        while (ringbuf_read_line(&g_uart_rx_rb, line, sizeof(line)) > 0)
        {
            command_parser_handle(line);
        }
    }
}
```

`portYIELD_FROM_ISR(xHigherPriorityTaskWoken)`을 빼먹으면, 방금 깨운 높은 우선순위 태스크가 다음 SysTick(최대 1ms 뒤)이 올 때까지 실행되지 않아 응답성이 크게 떨어진다.

---

## 13.5 Event Group으로 다중 조건 조합 대기

"네트워크 연결 완료 **AND** NTP 시각 동기화 완료 **AND** 초기 센서 보정 완료"처럼 여러 비동기 사건이 모두 만족될 때 동작을 시작하려면 **Event Group**이 깔끔하다.

```c
#include "event_groups.h"

#define EVT_SENSOR_READY   (1U << 0)
#define EVT_NET_CONNECTED  (1U << 1)
#define EVT_TIME_SYNCED    (1U << 2)
#define EVT_ALL_READY      (EVT_SENSOR_READY | EVT_NET_CONNECTED | EVT_TIME_SYNCED)

static EventGroupHandle_t s_sys_events = NULL;

static void vUploaderTask(void *pvParameters)
{
    (void)pvParameters;

    for (;;)
    {
        /* 세 비트가 모두 1이 될 때까지 대기, 깨어난 뒤 자동 클리어하지 않음 */
        EventBits_t bits = xEventGroupWaitBits(
            s_sys_events,
            EVT_ALL_READY,
            pdFALSE,      /* xClearOnExit */
            pdTRUE,       /* xWaitForAllBits (AND 조건) */
            pdMS_TO_TICKS(5000)
        );

        if ((bits & EVT_ALL_READY) == EVT_ALL_READY)
        {
            upload_pending_batch();
            vTaskDelay(pdMS_TO_TICKS(10000));
        }
        else
        {
            /* 아직 준비되지 않은 하위 시스템 상태 로그 */
            printf("Waiting subsystems, bits=0x%02lx\r\n", (unsigned long)bits);
        }
    }
}
```

---

## 13.6 임계 영역(Critical Section)과 `portENTER_CRITICAL`

매우 짧은 전역 카운터 증감(수 사이클)처럼 뮤텍스를 잡는 오버헤드가 과한 경우에는 임계 영역을 사용한다.

```c
static volatile uint32_t g_drop_count = 0;

void stats_inc_queue_drop(void)
{
    taskENTER_CRITICAL();
    g_drop_count++;
    taskEXIT_CRITICAL();
}
```

- `taskENTER_CRITICAL()`은 `BASEPRI`를 올려 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 이하 인터럽트와 컨텍스트 스위칭을 일시 차단한다.
- 따라서 임계 영역 안에서 **`vTaskDelay()`, `xQueueReceive()` 같은 블로킹 API를 호출하거나 긴 루프를 돌면 절대 안 된다.**
- ISR 내부에서는 반드시 `taskENTER_CRITICAL_FROM_ISR()` / `taskEXIT_CRITICAL_FROM_ISR()` 짝을 사용한다.

---

## 요약

- 데이터 자체를 안전하게 넘기려면 **Queue**, 공유 하드웨어 버스를 잠그려면 **Mutex**, ISR→단일 태스크 고속 알림에는 **Task Notification**, 다중 조건 AND/OR 대기에는 **Event Group**을 쓴다.
- 공유 버스 보호에 바이너리 세마포어가 아닌 **Mutex**를 써야 **우선순위 상속**으로 무한 우선순위 역전을 막을 수 있다.
- ISR 내부에서는 반드시 **`*FromISR()`** API와 **`portYIELD_FROM_ISR()`**를 사용하고, 무거운 처리는 태스크로 위임한다.
- 데드락 예방의 제1원칙은 **뮤텍스 획득 순서의 전역적 일관성**과 **짧은 보유 시간**이다.

## 연습문제

1. `SensorSample_t`를 생산하는 태스크 2개와 소비하는 태스크 1개가 하나의 큐를 공유할 때, 송신 실패(드롭) 횟수를 안전하게 누적하고 5초마다 출력하도록 구현해 보라.
2. 우선순위 `1`, `2`, `3` 태스크 세 개로 바이너리 세마포어를 쓸 때의 우선순위 역전 상황을 재현하고, 뮤텍스로 바꿨을 때 로그 순서가 어떻게 달라지는지 비교하라.
3. UART `USART2_IRQHandler`에서 `xQueueSendFromISR()`을 사용하는 방식과 링버퍼 + `vTaskNotifyGiveFromISR()`을 사용하는 방식의 ISR 실행 시간 및 RAM 사용량을 비교하라.
4. `EVT_SENSOR_READY`, `EVT_NET_CONNECTED`, `EVT_LOW_BATTERY` 세 비트를 정의하고, 정상 업로드(앞의 둘 AND)와 비상 저장(`EVT_LOW_BATTERY`)이 동시에 동작하도록 Event Group을 설계해 보라.

---

[◀ 이전: 12장. RTOS 기초와 FreeRTOS 태스크 설계](ch12-RTOS기초와FreeRTOS태스크설계.md) | [📖 목차](00-목차.md) | [다음: 14장. 임베디드 Rust와 no_std 환경 구축 ▶](ch14-임베디드Rust와no_std환경구축.md)
