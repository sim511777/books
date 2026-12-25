# 6장. 클럭 트리와 타이머, PWM 제어

[◀ 이전: 5장. GPIO 입력·출력과 버튼 디바운싱](ch05-GPIO입력출력과버튼디바운싱.md) | [📖 목차](00-목차.md) | [다음: 7장. 인터럽트와 NVIC 우선순위 설계 ▶](ch07-인터럽트와NVIC우선순위설계.md)

---

마이크로컨트롤러의 모든 디지털 회로와 주변장치는 **클럭(Clock)**의 심장 박동에 맞춰 동작한다. 클럭 설정이 잘못되면 타이머 주기가 어긋나고, UART 통신 속도가 맞지 않아 문자가 깨지며, 심하면 시스템이 하드폴트(HardFault)를 일으키거나 부팅되지 않는다.

이 장에서는 STM32F4의 **클럭 트리(Clock Tree)와 PLL 설정 절차**, **하드웨어 타이머(TIM)의 프리스케일러·오토 리로드 계산**, 그리고 **PWM(Pulse Width Modulation) 신호 생성 및 LED 디밍·서보 모터 제어**를 다룬다.

---

## 6.1 STM32F4 클럭 트리(Clock Tree) 이해

STM32F4는 다양한 클럭 소스를 조합해 코어(HCLK)와 각 버스(APB1, APB2)에 최적의 주파수를 공급한다.

### 주요 클럭 소스

| 소스 | 타입 | 대표 주파수 | 특징 |
| :--- | :--- | :--- | :--- |
| **HSI** | 내부 RC 발진기 | 16 MHz | 외부 부품 불필요, 리셋 직후 기본 클럭. 온도 편차 있음(±1% 내외) |
| **HSE** | 외부 크리스털/오실레이터 | 8 ~ 25 MHz | 고정밀. UART/USB/CAN 정밀 통신 시 권장 |
| **PLL** | 위상 고정 루프 체배기 | 최대 84~180 MHz | HSI/HSE를 분주(M)·체배(N)·분주(P/Q)하여 고속 `SYSCLK` 생성 |
| **LSI** | 내부 저속 RC | ~32 kHz | 독립 워치독(IWDG), 저전력 RTC용 |
| **LSE** | 외부 저속 크리스털 | 32.768 kHz | 정밀 RTC(실시간 시계)용 |

```mermaid
flowchart LR
    HSI["HSI (16MHz)"] --> PLLMUX["PLL 소스 선택"]
    HSE["HSE (8MHz)"] --> PLLMUX
    PLLMUX --> PLL["PLL ( /M ×N /P )"]
    HSI --> SYSMUX["SYSCLK 선택"]
    HSE --> SYSMUX
    PLL --> SYSMUX
    SYSMUX --> AHB["AHB Prescaler → HCLK (CPU/DMA/SRAM)"]
    AHB --> APB1["APB1 Prescaler (저속 버스)"]
    AHB --> APB2["APB2 Prescaler (고속 버스)"]
    APB1 --> T1["APB1 Timer 클럭 (×2 규칙)"]
    APB2 --> T2["APB2 Timer 클럭 (×2 규칙)"]
```

### APB 버스 및 타이머 클럭의 ×2 규칙

STM32에서 매우 자주 실수하는 부분이 **타이머 입력 클럭**이다.

- `APB1` 또는 `APB2` 프리스케일러가 **`1`이면**: 타이머 클럭 = 해당 `PCLK`
- `APB1` 또는 `APB2` 프리스케일러가 **`1`이 아니면 (`2, 4, 8, 16`)**: 타이머 클럭 = **`2 × PCLK`**

예를 들어 STM32F407에서 `SYSCLK = 168MHz`, `APB1 Prescaler = /4`라면:
- `PCLK1` = 168 / 4 = **42 MHz** (APB1 최대 한계 42MHz 준수)
- `TIM2~TIM7`, `TIM12~TIM14` 입력 클럭 = 42 × 2 = **84 MHz**

### Flash 대기 사이클(Wait State)

CPU 속도가 Flash 메모리 읽기 속도보다 빨라지면 CPU가 잘못된 명령어를 읽게 된다. 따라서 **클럭을 올리기 전에 반드시 `FLASH->ACR`의 `LATENCY`(Wait State)를 먼저 올려야 한다.**

(STM32F4, VDD = 2.7~3.6V 기준 예시)
- 0 < `HCLK` ≤ 30 MHz → `0 WS`
- 30 < `HCLK` ≤ 60 MHz → `1 WS`
- 60 < `HCLK` ≤ 90 MHz → `2 WS` (예: 84MHz STM32F411)
- 150 < `HCLK` ≤ 168 MHz → `5 WS` (예: 168MHz STM32F407)

---

## 6.2 HSI 16MHz → PLL 84MHz 클럭 초기화 코드

STM32F411 / F401 기준으로 외부 크리스털 없이 내부 HSI 16MHz를 사용해 `SYSCLK = 84MHz`, `APB1 = 42MHz`(타이머 84MHz), `APB2 = 84MHz`로 올리는 베어메탈 초기화 코드다.

계산 검증:
- `f_VCO_in = HSI / PLLM = 16 MHz / 16 = 1 MHz`
- `f_VCO_out = f_VCO_in × PLLN = 1 MHz × 336 = 336 MHz`
- `f_SYSCLK = f_VCO_out / PLLP = 336 MHz / 4 = 84 MHz`
- `f_USB = f_VCO_out / PLLQ = 336 MHz / 7 = 48 MHz`

```c
#include <stdint.h>

#define RCC_CR          (*(volatile uint32_t *)0x40023800UL)
#define RCC_PLLCFGR     (*(volatile uint32_t *)0x40023804UL)
#define RCC_CFGR        (*(volatile uint32_t *)0x40023808UL)
#define RCC_APB1ENR     (*(volatile uint32_t *)0x40023840UL)
#define FLASH_ACR       (*(volatile uint32_t *)0x40023C00UL)

void system_clock_84mhz_hsi(void)
{
    /* 1. HSI 활성화 및 안정화 대기 */
    RCC_CR |= (1UL << 0);                   /* HSION */
    while ((RCC_CR & (1UL << 1)) == 0U) {}  /* HSIRDY */

    /* 2. Flash Wait State(2 WS) + 프리페치/캐시 활성화 (클럭 상승 전 필수!) */
    FLASH_ACR = (2UL << 0)      /* LATENCY = 2 WS */
              | (1UL << 8)      /* PRFTEN */
              | (1UL << 9)      /* ICEN (Instruction Cache) */
              | (1UL << 10);    /* DCEN (Data Cache) */

    /* 3. 버스 프리스케일러 설정: AHB=/1, APB1=/2 (42MHz), APB2=/1 (84MHz) */
    uint32_t cfgr = RCC_CFGR;
    cfgr &= ~((0xFUL << 4) | (0x7UL << 10) | (0x7UL << 13));
    cfgr |=  (0x4UL << 10);     /* PPRE1 = /2 */
    RCC_CFGR = cfgr;

    /* 4. PLL 설정: HSI 소스(bit 22=0), M=16, N=336, P=4(코드 01), Q=7 */
    RCC_PLLCFGR = (16UL << 0)   /* PLLM */
                | (336UL << 6)  /* PLLN */
                | (1UL << 16)   /* PLLP = /4 */
                | (0UL << 22)   /* PLLSRC = HSI */
                | (7UL << 24);  /* PLLQ */

    /* 5. PLL 활성화 및 Lock 대기 */
    RCC_CR |= (1UL << 24);                   /* PLLON */
    while ((RCC_CR & (1UL << 25)) == 0U) {}  /* PLLRDY */

    /* 6. SYSCLK 소스를 PLL로 전환하고 전환 완료 대기 */
    cfgr = RCC_CFGR;
    cfgr &= ~(0x3UL << 0);
    cfgr |=  (0x2UL << 0);      /* SW = PLL */
    RCC_CFGR = cfgr;
    while ((RCC_CFGR & (0x3UL << 2)) != (0x2UL << 2)) {} /* SWS == PLL */
}
```

> [!WARNING]
> PLL 파라미터(`RCC_PLLCFGR`)는 반드시 **PLL이 꺼진 상태(`PLLON = 0`)**에서만 수정할 수 있다. 또한 `SystemCoreClock` 전역 변수를 사용하는 라이브러리(CMSIS, FreeRTOS)가 있다면 클럭 변경 후 반드시 `SystemCoreClock = 84000000U;`로 갱신해야 한다.

---

## 6.3 범용 타이머(TIM)의 동작 원리와 주기 계산

소프트웨어 `for` 루프 지연은 컴파일러 최적화와 인터럽트에 따라 시간이 달라지므로 실무에서는 절대 사용하지 않는다. 대신 하드웨어 타이머의 **프리스케일러(`PSC`)**와 **오토 리로드 레지스터(`ARR`)**로 정확한 시간을 생성한다.

### 카운터 주기 공식

타이머는 `0`부터 `ARR`까지 총 **`ARR + 1`**번 카운트하며, `PSC` 역시 `0`부터 세므로 실제 분주비는 **`PSC + 1`**이다.

$$
f_{\text{cnt}} = \frac{f_{\text{TIM}}}{PSC + 1}
$$

$$
f_{\text{update}} = \frac{f_{\text{TIM}}}{(PSC + 1) \times (ARR + 1)}
$$

$$
T_{\text{update}} = \frac{(PSC + 1) \times (ARR + 1)}{f_{\text{TIM}}}
$$

#### 계산 예시 (`f_TIM = 84 MHz`일 때)

| 목표 주기 / 주파수 | `PSC` | 카운터 클럭 `f_cnt` | `ARR` | 비고 |
| :--- | :---: | :---: | :---: | :--- |
| 1 ms (1 kHz) | `84 - 1` (83) | 1 MHz (1 µs/tick) | `1000 - 1` (999) | 정밀한 밀리초 틱 |
| 100 ms (10 Hz) | `8400 - 1` (8399) | 10 kHz (100 µs/tick) | `1000 - 1` (999) | 센서 폴링 타이머 |
| 1 s (1 Hz) | `8400 - 1` (8399) | 10 kHz | `10000 - 1` (9999) | 16비트 `ARR` 한계(65535) 내 |
| PWM 20 kHz | `0` | 84 MHz | `4200 - 1` (4199) | 모터 제어 (가청 대역 밖, 4200단계) |
| 서보 PWM 50 Hz (20 ms) | `84 - 1` (83) | 1 MHz (1 µs/tick) | `20000 - 1` (19999) | `CCR = 1000~2000` (1~2ms) 직관적 제어 |

> [!TIP]
> **`PSC = f_TIM_MHz - 1`**로 맞춰 카운터 클럭을 **1 MHz (1 tick = 1 µs)**로 정규화하면 `ARR`과 `CCR` 값이 곧바로 마이크로초(µs) 단위가 되어 가독성과 디버깅 편의성이 극대화된다.

### 섀도우 레지스터(Preload)와 업데이트 이벤트(UEV)

`ARR`과 `CCR`은 프리로드 버퍼(`ARPE`, `OCxPE`)를 활성화하는 것이 안전하다. 실행 도중 `ARR`을 현재 `CNT`보다 작은 값으로 바꾸면 프리로드가 꺼져 있을 경우 카운터가 16비트 끝(65535)까지 돌아버리는 **긴 글리치**가 발생한다. 프리로드를 켜면 새 값은 현재 주기가 끝나고 다음 업데이트 이벤트(UEV)가 발생할 때 깔끔하게 반영된다.

---

## 6.4 PWM (펄스 폭 변조) 생성 원리

PWM은 일정한 주파수를 유지하면서 한 주기 중 **High 구간의 비율(듀티 사이클, Duty Cycle)**을 조절해 평균 전압·전력을 제어하는 기법이다.

```text
듀티 25%:  ┌──┐      ┌──┐      ┌──┐
           ┘  └──────┘  └──────┘  └──────
듀티 75%:  ┌──────┐  ┌──────┐  ┌──────┐
           ┘      └──┘      └──┘      └──
           |<--T-->| (주기 = ARR+1)
           |<t_on->| (High = CCR)
```

$$
\text{Duty (\%)} = \frac{CCR}{ARR + 1} \times 100
$$

STM32 출력 비교 모드 **PWM Mode 1** (`OCxM = 110`):
- 상향 카운팅 기준, `CNT < CCR`이면 출력 **Active(High)**, `CNT >= CCR`이면 **Inactive(Low)**.

### 실전 예제: `TIM2_CH1` (`PA5`, AF1)으로 LED 디밍 PWM 구현

Nucleo-F411RE / F446RE의 온보드 LED가 연결된 **`PA5`**는 `TIM2_CH1`의 대체 기능(`AF1`)을 지원한다. 하드웨어 PWM으로 1kHz 밝기 조절을 구현해 보자.

```c
#include <stdint.h>

typedef struct {
    volatile uint32_t CR1;      /* 0x00 */
    volatile uint32_t CR2;      /* 0x04 */
    volatile uint32_t SMCR;     /* 0x08 */
    volatile uint32_t DIER;     /* 0x0C */
    volatile uint32_t SR;       /* 0x10 */
    volatile uint32_t EGR;      /* 0x14 */
    volatile uint32_t CCMR1;    /* 0x18 */
    volatile uint32_t CCMR2;    /* 0x1C */
    volatile uint32_t CCER;     /* 0x20 */
    volatile uint32_t CNT;      /* 0x24 */
    volatile uint32_t PSC;      /* 0x28 */
    volatile uint32_t ARR;      /* 0x2C */
    uint32_t RESERVED0;
    volatile uint32_t CCR1;     /* 0x34 */
    volatile uint32_t CCR2;     /* 0x38 */
    volatile uint32_t CCR3;     /* 0x3C */
    volatile uint32_t CCR4;     /* 0x40 */
} tim_reg_t;

#define RCC_AHB1ENR   (*(volatile uint32_t *)0x40023830UL)
#define RCC_APB1ENR   (*(volatile uint32_t *)0x40023840UL)
#define GPIOA_MODER   (*(volatile uint32_t *)0x40020000UL)
#define GPIOA_AFRL    (*(volatile uint32_t *)0x40020020UL)
#define TIM2          ((tim_reg_t *)0x40000000UL)

void pwm_led_init(uint32_t tim_clk_hz, uint32_t pwm_hz)
{
    /* 1. GPIOA 및 TIM2 클럭 활성화 */
    RCC_AHB1ENR |= (1UL << 0);  /* GPIOAEN */
    RCC_APB1ENR |= (1UL << 0);  /* TIM2EN */
    (void)RCC_APB1ENR;

    /* 2. PA5를 Alternate Function(10) 및 AF1(TIM2_CH1)으로 설정 */
    GPIOA_MODER &= ~(0x3UL << (5U * 2U));
    GPIOA_MODER |=  (0x2UL << (5U * 2U));
    GPIOA_AFRL  &= ~(0xFUL << (5U * 4U));
    GPIOA_AFRL  |=  (0x1UL << (5U * 4U));

    /* 3. 타이머 카운터 1MHz(1us/tick) 기준 설정 */
    TIM2->CR1 = 0U;
    TIM2->PSC = (tim_clk_hz / 1000000U) - 1U;
    TIM2->ARR = (1000000U / pwm_hz) - 1U;
    TIM2->CCR1 = 0U; /* 초기 듀티 0% */

    /* 4. CH1: PWM Mode 1 (OC1M = 110) + Preload 활성화 (OC1PE = 1) */
    uint32_t ccmr1 = TIM2->CCMR1;
    ccmr1 &= ~((0x3UL << 0) | (0x7UL << 4));
    ccmr1 |=  (0x6UL << 4) | (1UL << 3);
    TIM2->CCMR1 = ccmr1;

    /* 5. CH1 출력 활성화 */
    TIM2->CCER |= (1UL << 0); /* CC1E */

    /* 6. ARR Preload 활성화(ARPE) 및 업데이트 이벤트 강제 발생으로 PSC/ARR 즉시 적재 */
    TIM2->CR1 |= (1UL << 7);  /* ARPE */
    TIM2->EGR |= (1UL << 0);  /* UG */

    /* 7. 카운터 시작 (CEN) */
    TIM2->CR1 |= (1UL << 0);
}

/* 0 ~ 1000 (0.0% ~ 100.0%) 단위로 듀티 사이클 변경 */
void pwm_led_set_permille(uint16_t permille)
{
    if (permille > 1000U) {
        permille = 1000U;
    }
    uint32_t arr_plus_1 = TIM2->ARR + 1U;
    TIM2->CCR1 = (arr_plus_1 * permille) / 1000U;
}
```

### 사람의 눈에 자연스러운 감마 보정

사람의 눈은 밝기를 로그 스케일로 인식하므로 듀티를 `0 → 100%`로 선형 증가시키면 초반에는 확 밝아지고 후반에는 변화가 거의 느껴지지 않는다. 간단한 제곱 근사(`gamma ≈ 2`)만 적용해도 호흡(Breathing) LED 효과가 훨씬 부드러워진다.

```c
/* input: 0 ~ 1000 */
uint16_t gamma2_duty(uint16_t linear_permille)
{
    uint32_t v = linear_permille;
    return (uint16_t)((v * v) / 1000U);
}
```

---

## 6.5 타이머 설정 시 자주 겪는 함정

- **APB 타이머 ×2 규칙 망각**: `PCLK1 = 42MHz`라고 계산식에 42MHz를 넣으면 PWM과 인터럽트 주기가 모두 정확히 **2배 빨라진다**.
- **`EGR.UG` 누락**: `PSC`는 프리로드 레지스터이므로, `TIMx->EGR |= 1;`로 업데이트 이벤트를 한 번 발생시키지 않으면 **첫 주기 동안만 `PSC = 0`으로 동작**해 초기 펄스가 비정상적으로 짧아진다.
- **고급 타이머(`TIM1`, `TIM8`)의 `BDTR.MOE`**: 범용 타이머(`TIM2~TIM5`)와 달리 `TIM1`/`TIM8`은 `TIM1->BDTR |= (1UL << 15);` (Main Output Enable)를 켜지 않으면 핀으로 PWM 파형이 전혀 출력되지 않는다.
- **16비트 vs 32비트 타이머 혼동**: STM32F4에서 `TIM2`와 `TIM5`만 32비트 카운터이고, `TIM3`, `TIM4` 등 나머지는 16비트(`ARR ≤ 65535`)다.

---

## 요약

- 클럭 트리는 `HSI/HSE → PLL → SYSCLK → AHB/APB` 순서로 흐르며, **클럭을 높이기 전 Flash Wait State를 먼저 설정**해야 한다.
- `APB` 프리스케일러가 `1`이 아니면 해당 버스의 타이머 클럭은 **`2 × PCLK`**로 공급된다.
- 타이머 주기는 **`T = (PSC + 1) × (ARR + 1) / f_TIM`**이며, `ARPE`와 `OCxPE` 프리로드를 켜 글리치를 방지한다.
- PWM은 `CCR / (ARR + 1)`로 듀티 사이클을 제어하며, `EGR.UG`로 초기 프리스케일러 값을 즉시 반영한다.

---

## 연습문제

1. `f_TIM = 84 MHz` 환경에서 **50 Hz 서보 모터 PWM**을 만들기 위한 `PSC`, `ARR` 값을 구하고, 0°(1.0 ms), 90°(1.5 ms), 180°(2.0 ms)에 해당하는 `CCR1` 값을 계산하라.
2. `pwm_led_init(84000000U, 20000U)`로 20 kHz DC 모터 PWM을 구동할 때 듀티 분해능(단계 수)이 몇 단계인지, 몇 비트 해상도에 해당하는지 계산하라.
3. 위 `pwm_led_init()`에서 `TIM2` 대신 고급 타이머 `TIM1_CH1`(`PA8`, `AF1`)을 사용할 경우 추가로 설정해야 하는 레지스터와 비트를 조사해 정리하라.
4. `TIM2`를 인터럽트 없이 폴링(`TIM2->SR & 1`)으로 사용해 정확히 500 ms마다 LED를 토글하는 함수를 작성하라(힌트: 플래그 확인 후 `TIM2->SR &= ~1U;`).

---

[◀ 이전: 5장. GPIO 입력·출력과 버튼 디바운싱](ch05-GPIO입력출력과버튼디바운싱.md) | [📖 목차](00-목차.md) | [다음: 7장. 인터럽트와 NVIC 우선순위 설계 ▶](ch07-인터럽트와NVIC우선순위설계.md)
