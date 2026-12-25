# 11장. DMA와 저전력 모드 설계

[◀ 이전: ADC와 DAC 아날로그 신호 처리](ch10-ADC와DAC아날로그신호처리.md) | [📖 목차](00-목차.md) | [다음: RTOS 기초와 FreeRTOS 태스크 설계 ▶](ch12-RTOS기초와FreeRTOS태스크설계.md)

---

CPU가 매 바이트마다 인터럽트에 깨어나 주변장치 레지스터와 RAM 사이를 복사하면 정작 중요한 연산과 제어에 쓸 시간이 사라지고 소비 전력도 치솟습니다. **DMA(Direct Memory Access)**는 CPU 대신 데이터 이동을 전담하는 하드웨어 엔진이며, **저전력 모드**는 CPU와 불필요한 클럭을 잠재워 배터리 수명을 수 시간에서 수 년으로 늘려 주는 핵심 기술입니다.

이 장에서는 STM32F4 DMA 아키텍처와 순환/더블 버퍼 패턴, **ADC+DMA 연속 수집**, **UART RX+IDLE+DMA 가변 길이 수신**, 그리고 **Sleep / Stop / Standby** 저전력 모드 설계와 전류 예산 계산을 다룹니다.

---

## 11.1 DMA 아키텍처와 핵심 설정 요소

DMA는 CPU 코어와 독립된 **버스 마스터**로서, 주변장치(`PAR`)와 메모리(`M0AR`/`M1AR`) 사이 또는 메모리와 메모리 사이에 데이터를 직접 전송합니다.

STM32F4에는 **DMA1**과 **DMA2** 두 컨트롤러가 있으며, 각각 **8개의 스트림(Stream 0~7)**을 가지고 각 스트림은 **8개의 채널(Channel 0~7)** 중 하나를 선택합니다(Memory-to-Memory는 STM32F4에서 **DMA2만** 지원).

### DMA 전송 모드 3가지

| 모드 | `DIR` 비트 | 대표 활용 사례 |
| :--- | :---: | :--- |
| Peripheral → Memory | `00` | ADC 연속 샘플링, UART/SPI RX |
| Memory → Peripheral | `01` | UART/SPI TX, DAC 파형 출력, WS2812B LED 타이머 CCR |
| Memory → Memory | `10` | 대용량 버퍼 복사(`DMA2` 전용) |

### 반드시 챙겨야 할 3가지 인터럽트 플래그

- **HT (Half Transfer)**: `NDTR`의 절반을 전송했을 때 발생. **핑퐁(Ping-Pong) 버퍼**의 전반부를 처리하기 좋은 시점.
- **TC (Transfer Complete)**: 전체 `NDTR`개 전송 완료 시 발생. 순환 모드(`CIRC=1`)에서는 후반부 처리, 일반 모드에서는 전송 완료 알림.
- **TE / DME (Transfer / Direct Mode Error)**: 잘못된 주소 접근, 정렬 위반, FIFO 오류 시 발생. 반드시 에러 카운터를 두세요.

> [!IMPORTANT]
> **스트림 재설정 규칙**: DMA 스트림을 다시 시작하기 전에 반드시 ① `SxCR.EN = 0`으로 끄고 ② `EN` 비트가 실제로 `0`이 될 때까지 대기한 뒤 ③ **`LIFCR`/`HIFCR`로 이전 플래그를 모두 지워야** 합니다. 플래그가 남아 있으면 `EN=1`로 켜자마자 가짜 인터럽트가 발생합니다.

---

## 11.2 ADC1 + DMA2 순환(Circular) 버퍼 예제

10장에서 살펴본 ADC1을 **연속 변환(CONT) + DMA 순환 모드**로 묶으면, CPU가 단 한 번도 개입하지 않아도 RAM 배열이 최신 샘플로 끊임없이 채워집니다. **절반(HT)**이 찰 때 전반부를, **끝(TC)**까지 찰 때 후반부를 처리하면 데이터를 덮어쓸 걱정 없이 실시간 신호 처리가 가능합니다.

```c
#include "stm32f4xx.h"
#include <stdint.h>
#include <stdbool.h>

#define ADC_BUF_LEN   256U /* 전반부 128 + 후반부 128 */
static uint16_t adc_buf[ADC_BUF_LEN];

static volatile bool g_half_ready = false;
static volatile bool g_full_ready = false;

void adc1_dma2_start(void)
{
    /* 1. DMA2 클럭 활성화 */
    RCC->AHB1ENR |= RCC_AHB1ENR_DMA2EN;

    /* 2. STM32F4: ADC1 = DMA2 Stream 0, Channel 0 */
    DMA2_Stream0->CR &= ~DMA_SxCR_EN;
    while ((DMA2_Stream0->CR & DMA_SxCR_EN) != 0U) {}

    /* 이전 플래그 클리어 (Stream 0 -> LIFCR 하위 비트) */
    DMA2->LIFCR = DMA_LIFCR_CTCIF0 | DMA_LIFCR_CHTIF0 |
                  DMA_LIFCR_CTEIF0 | DMA_LIFCR_CDMEIF0 | DMA_LIFCR_CFEIF0;

    DMA2_Stream0->PAR  = (uint32_t)&(ADC1->DR);
    DMA2_Stream0->M0AR = (uint32_t)adc_buf;
    DMA2_Stream0->NDTR = ADC_BUF_LEN;

    DMA2_Stream0->CR =
        (0U << DMA_SxCR_CHSEL_Pos) | /* Channel 0 (ADC1) */
        DMA_SxCR_MSIZE_0 |           /* Memory: 16-bit (uint16_t) */
        DMA_SxCR_PSIZE_0 |           /* Peripheral: 16-bit */
        DMA_SxCR_MINC |              /* 메모리 주소 자동 증가 */
        DMA_SxCR_CIRC |              /* 순환(Circular) 모드 */
        DMA_SxCR_HTIE |              /* Half-Transfer 인터럽트 */
        DMA_SxCR_TCIE;               /* Transfer-Complete 인터럽트 */
        /* DIR = 00: Peripheral -> Memory */

    NVIC_SetPriority(DMA2_Stream0_IRQn, 6U);
    NVIC_EnableIRQ(DMA2_Stream0_IRQn);

    DMA2_Stream0->CR |= DMA_SxCR_EN;

    /* 3. ADC1을 DMA 연속 모드로 활성화 */
    ADC1->CR2 |= ADC_CR2_DMA | ADC_CR2_DDS | ADC_CR2_CONT | ADC_CR2_ADON;
    ADC1->CR2 |= ADC_CR2_SWSTART;
}

void DMA2_Stream0_IRQHandler(void)
{
    uint32_t isr = DMA2->LISR;

    if (isr & DMA_LISR_HTIF0) {
        DMA2->LIFCR = DMA_LIFCR_CHTIF0;
        g_half_ready = true; /* adc_buf[0 .. 127] 안전하게 처리 가능 */
    }
    if (isr & DMA_LISR_TCIF0) {
        DMA2->LIFCR = DMA_LIFCR_CTCIF0;
        g_full_ready = true; /* adc_buf[128 .. 255] 안전하게 처리 가능 */
    }
}

/* 메인 루프에서 호출 */
void adc_process_if_ready(void)
{
    if (g_half_ready) {
        g_half_ready = false;
        /* adc_buf[0 .. 127] 평균/FFT/필터 수행 */
    }
    if (g_full_ready) {
        g_full_ready = false;
        /* adc_buf[128 .. 255] 평균/FFT/필터 수행 */
    }
}
```

> [!WARNING]
> **캐시 일관성(Cache Coherency)**: Cortex-M4에는 데이터 캐시(DCache)가 없으므로 위 코드가 바로 동작합니다. 하지만 **Cortex-M7(STM32F7/H7)**처럼 DCache가 있는 MCU에서는 DMA 버퍼를 **Non-Cacheable 영역(MPU 설정)**에 배치하거나, 읽기 전 `SCB_InvalidateDCache_by_Addr()`(쓰기 전 `SCB_CleanDCache_by_Addr()`)를 반드시 호출해야 합니다.

---

## 11.3 실무 최강 패턴: UART RX + DMA + IDLE 인터럽트

8장에서 배운 링 버퍼 방식도 훌륭하지만, 고속(예: 921600 bps) 가변 길이 패킷을 받을 때는 **DMA 순환 수신 + USART `IDLE` 라인 인터럽트** 조합이 CPU 부하를 극적으로 줄여 줍니다.

- DMA가 알아서 모든 수신 바이트를 `rx_dma_buf[]`에 쌓습니다.
- 한 프레임이 끝나고 라인이 1프레임 시간 동안 조용해지면 **`IDLE` 인터럽트**가 딱 한 번 발생합니다.
- ISR(또는 메인 루프)은 현재 쓰기 위치를 다음 식으로 계산해 `old_pos`부터 `new_pos`까지만 꺼내 처리합니다.

```c
uint32_t new_pos = RX_DMA_BUF_SIZE - DMA1_Stream5->NDTR;
```

`NDTR`은 남은 개수이므로 `BUF_SIZE - NDTR`이 정확히 다음에 쓸 인덱스입니다.

---

## 11.4 저전력 모드 설계: Sleep / Stop / Standby

ARM Cortex-M4 코어와 STM32F4 주변장치는 세 단계의 주요 저전력 모드를 제공합니다.

| 모드 | 진입 조건 | 유지되는 상태 | 깨어나는 방법 | 전류(STM32F4 typ) | 기동 시간 |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Sleep** | `SLEEPDEEP=0` + `WFI`/`WFE` | 코어 클럭만 정지, SRAM/주변장치/클럭 전부 유지 | 모든 인터럽트/이벤트 | 수 mA ~ 수십 mA | 수 사이클 |
| **Stop** | `SLEEPDEEP=1`, `PDDS=0` + `WFI`/`WFE` | 대부분의 클럭 정지, **SRAM & 레지스터 유지** | EXTI(GPIO, RTC Alarm/Wakeup, PVD 등) | ~10~100 µA (저전력 레귤레이터) | 수 µs ~ 수십 µs |
| **Standby** | `SLEEPDEEP=1`, `PDDS=1` + `WFI`/`WFE` | **전원 차단 수준**(Backup domain만 유지) | `WKUP` 핀, RTC Alarm/Wakeup, IWDG/NRST 리셋 | ~2~4 µA | 리셋과 동일(수 ms) |

> [!TIP]
> **`WFI` vs `WFE`**: `WFI`(Wait For Interrupt)는 NVIC 인터럽트 ISR로 깨어나고, `WFE`(Wait For Event)는 인터럽트뿐만 아니라 이벤트 레지스터(`EXTI->EMR`)나 `SEV` 명령으로도 깨어나며 ISR 진입 없이 다음 명령부터 곧바로 실행을 이어갑니다.

### STM32F4 Stop 모드 진입 및 클럭 복구 코드

Stop 모드에 들어갔다가 깨어나면 **시스템 클럭이 자동으로 내부 HSI(16 MHz)로 돌아갑니다.** 이를 잊고 깨어난 직후 바로 UART나 타이머를 쓰면 보레이트와 주기가 전부 틀어집니다.

```c
#include "stm32f4xx.h"

extern void SystemClock_Config(void); /* HSE + PLL 재설정 함수 */

void enter_stop_mode(void)
{
    /* 1. PWR 클럭 활성화 */
    RCC->APB1ENR |= RCC_APB1ENR_PWREN;

    /* 2. Stop 모드 중 저전력 레귤레이터 사용 (LPDS = 1), Standby 아님 (PDDS = 0) */
    PWR->CR &= ~(PWR_CR_PDDS | PWR_CR_LPDS);
    PWR->CR |=  PWR_CR_LPDS;

    /* 3. Wakeup 플래그 클리어 */
    PWR->CR |= PWR_CR_CWUF;

    /* 4. Cortex-M4 SLEEPDEEP 설정 */
    SCB->SCR |= SCB_SCR_SLEEPDEEP_Msk;

    /* 5. SysTick 인터럽트에 의해 의도치 않게 깨어나지 않도록 일시 중지 */
    uint32_t systick_ctrl = SysTick->CTRL;
    SysTick->CTRL &= ~SysTick_CTRL_TICKINT_Msk;

    /* 6. 메모리 배리어 후 Wait For Interrupt */
    __DSB();
    __WFI();
    __ISB();

    /* --- Wakeup 이후 실행 지점 --- */
    SCB->SCR &= ~SCB_SCR_SLEEPDEEP_Msk;

    /* 7. 반드시 HSE/PLL 클럭 복구 (Stop 해제 시 HSI로 리셋됨) */
    SystemClock_Config();

    /* 8. SysTick 복구 */
    SysTick->CTRL = systick_ctrl;
}
```

### 저전력 설계 시 누설 전류(Leakage) 잡는 4가지 수칙

1. **미사용 GPIO는 모두 Analog 모드(`MODER = 11`)로 설정**: 디지털 입력 버퍼(슈미트 트리거)를 끄면 플로팅 핀에서 수백 µA씩 새는 누설 전류를 막을 수 있습니다.
2. **외부 풀업/풀다운 확인**: 버튼이 눌린 채 잠들거나, 오픈 드레인 핀이 Low로 묶인 상태에서 잠들면 $3.3\text{ V} / 10\text{ k}\Omega = 330\text{ }\mu\text{A}$가 계속 샙니다.
3. **외부 센서/모듈 전원 차단**: 센서 자체 슬립 모드 전류가 MCU보다 큰 경우가 많습니다. 하이사이드 MOSFET 또는 로드 스위치로 전원을 아예 끊는 설계를 고려하세요.
4. **디버거(SWD) 분리 후 측정**: ST-Link를 연결한 상태에서는 디버그 도메인(`DBGMCU`)이 살아 있어 실제보다 전류가 훨씬 높게 측정됩니다.

---

## 11.5 배터리 수명 계산 예시

CR2032 코인 셀(용량 약 **220 mAh**)로 10분(600초)마다 깨어나 센서 측정 후 무선 전송을 하는 노드를 계산해 봅시다.

- **활성(Active) 구간**: 0.2초 동안 평균 15 mA → $15\text{ mA} \times 0.2\text{ s} = 3.0\text{ mAs}$
- **슬립(Stop) 구간**: 599.8초 동안 평균 20 µA → $0.02\text{ mA} \times 599.8\text{ s} \approx 12.0\text{ mAs}$
- **평균 소비 전류**:

$$I_{\text{avg}} = \frac{3.0 + 12.0}{600} = 0.025\text{ mA} = 25\text{ }\mu\text{A}$$

- **예상 수명** (자가 방전·온도 마진 80% 적용):

$$\text{Life} = \frac{220\text{ mAh} \times 0.8}{0.025\text{ mA}} = 7040\text{ hours} \approx 293\text{ days}$$

이처럼 **활성 구간의 듀티 사이클**을 줄이고(DMA·고속 처리 후 빨리 재우기), **슬립 전류를 µA 단위로 낮추는 것**이 저전력 펌웨어의 본질입니다.

---

## 요약

- DMA는 CPU 대신 주변장치-메모리 간 대량 데이터를 전송하며, 재설정 전 반드시 `EN=0` 대기 및 `LIFCR`/`HIFCR` 플래그 클리어를 수행해야 합니다.
- **ADC+DMA 순환(HT/TC) 모드**와 **UART RX+DMA+IDLE 패턴**은 실무에서 가장 널리 쓰이는 고효율 아키텍처입니다.
- Stop 모드에서 깨어나면 클럭이 HSI로 초기화되므로 반드시 PLL을 재설정해야 하며, 누설 전류를 줄이려면 미사용 GPIO를 Analog 모드로 둡니다.
- 배터리 수명은 활성 전류 × 듀티 사이클과 슬립 전류의 합으로 결정됩니다.

## 연습문제

1. `enter_stop_mode()`에서 `SysTick`을 끄지 않고 `__WFI()`를 호출하면 어떤 일이 벌어지는지 설명해 보세요.
2. 위 `adc1_dma2_start()` 코드를 참고해 `UART2` 송신(`DMA1_Stream6`, Channel 4)을 위한 메모리 → 주변장치 일반(Normal) 모드 DMA 전송 함수를 작성해 보세요.
3. 평균 소비 전류를 `25 µA`에서 **`10 µA` 이하**로 줄이려면, 11.5절 예시의 활성 시간(0.2초)과 슬립 전류(20 µA) 중 어느 쪽을 개선하는 것이 더 효과적인지 계산해 보세요.
4. `Standby` 모드에서 깨어난 직후, 일반 리셋(전원 인가/NRST)으로 부팅한 것인지 Standby에서 깨어난 것인지 구분하는 `PWR->CSR` 플래그(`SBF`, `WUF`) 확인 코드를 작성해 보세요.

---

[◀ 이전: ADC와 DAC 아날로그 신호 처리](ch10-ADC와DAC아날로그신호처리.md) | [📖 목차](00-목차.md) | [다음: RTOS 기초와 FreeRTOS 태스크 설계 ▶](ch12-RTOS기초와FreeRTOS태스크설계.md)
