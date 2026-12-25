# 7장. 인터럽트와 NVIC 우선순위 설계

[◀ 이전: 6장. 클럭 트리와 타이머, PWM 제어](ch06-클럭트리와타이머_PWM제어.md) | [📖 목차](00-목차.md) | [다음: 8장. UART 직렬 통신과 링 버퍼 드라이버 ▶](ch08-UART직렬통신과링버퍼드라이버.md)

---

폴링(Polling)만으로는 버튼 입력, 고속 센서 데이터, 통신 수신, 주기 제어처럼 **비동기적으로 발생하는 여러 이벤트**를 놓치지 않고 처리하기 어렵다. 인터럽트(Interrupt)는 하드웨어 이벤트가 발생한 순간 CPU가 현재 작업을 잠시 멈추고 **ISR(Interrupt Service Routine)**을 즉시 실행한 뒤 원래 위치로 복귀하게 만드는 메커니즘이다.

이 장에서는 ARM Cortex-M4 코어의 핵심 인터럽트 컨트롤러인 **NVIC(Nested Vectored Interrupt Controller)**의 동작 원리, **선점(Preemption)과 서브 우선순위(Subpriority) 설계**, **EXTI 외부 인터럽트 설정**, 그리고 **안전하고 빠른 ISR 작성 원칙**을 다룬다.

---

## 7.1 예외(Exception)와 인터럽트 진입·복귀 과정

ARM Cortex-M에서는 리셋, HardFault, SysTick 같은 코어 예외와 UART/TIM/EXTI 같은 외부 주변장치 인터럽트를 모두 **벡터 테이블(Vector Table)**로 통합 관리한다.

- 예외 번호 `1 ~ 15`: 코어 시스템 예외 (`Reset`, `NMI`, `HardFault`, `MemManage`, `BusFault`, `UsageFault`, `SVCall`, `PendSV`, `SysTick`)
- 예외 번호 `16 ~`: 외부 인터럽트 (`IRQ0`, `IRQ1`, ...) — STM32F4에서는 최대 80개 이상

### 하드웨어 자동 스태킹(Auto-Stacking)

인터럽트가 수락되면 Cortex-M4 하드웨어는 소프트웨어 개입 없이 약 **12클럭 사이클** 안에 현재 실행 중인 레지스터 8개를 스택(`MSP` 또는 `PSP`)에 자동 저장한다.

```text
높은 주소  ┌──────────┐
           │   xPSR   │
           │    PC    │  ← 복귀 주소
           │    LR    │
           │   R12    │
           │   R3~R0  │  ← Caller-saved 레지스터
낮은 주소  └──────────┘  ← 진입 시 새 SP (하드웨어 저장)
```

이 덕분에 일반 C 함수와 똑같이 ISR을 작성할 수 있으며(`__attribute__((interrupt))` 불필요), 복귀 시에는 `LR`에 담긴 특수 값 **`EXC_RETURN`**(`0xFFFFFFF9` 등)이 `PC`로 로드되면서 하드웨어가 8개 레지스터를 자동 복원한다.

- **테일 체이닝(Tail-Chaining)**: ISR이 끝날 때 대기 중인 다른 인터럽트가 있으면 스택 복원→재저장 과정을 생략하고 곧바로 다음 ISR로 점프한다(지연 시간 약 6사이클).
- **레이트 어라이벌(Late Arrival)**: 스태킹 도중 더 높은 우선순위 인터럽트가 들어오면 먼저 들어온 것 대신 높은 우선순위 ISR을 즉시 실행한다.

---

## 7.2 NVIC 우선순위 구조와 그룹핑

Cortex-M 아키텍처의 인터럽트 우선순위는 **숫자가 작을수록 우선순위가 높다(`0`이 최고 우선순위)**.

STM32F4는 8비트 우선순위 레지스터(`NVIC->IP[n]`) 중 **상위 4비트만 구현**하므로 총 16단계(`0 ~ 15`)를 사용할 수 있다. `SCB->AIRCR`의 **`PRIGROUP`** 비트를 통해 이 4비트를 다음 두 영역으로 분할한다.

- **Preemption Priority (선점 우선순위)**: 현재 실행 중인 낮은 우선순위 ISR을 **가로채어 중첩 실행(Nesting)**할 수 있는 권한.
- **Subpriority (서브 우선순위)**: 선점 우선순위가 **동일한** 두 인터럽트가 동시에 대기 중일 때, 먼저 실행할 순서를 결정한다. 서로 선점하지는 못한다.

| `PRIGROUP` | CMSIS 상수 | 선점 비트 (범위) | 서브 비트 (범위) | 권장 용도 |
| :---: | :--- | :---: | :---: | :--- |
| `0x3` | `NVIC_PRIORITYGROUP_4` | 4비트 (`0 ~ 15`) | 0비트 | **FreeRTOS 환경 필수 권장** |
| `0x4` | `NVIC_PRIORITYGROUP_3` | 3비트 (`0 ~ 7`) | 1비트 (`0 ~ 1`) | 대부분 선점, 일부 동시성 타이브레이크 |
| `0x5` | `NVIC_PRIORITYGROUP_2` | 2비트 (`0 ~ 3`) | 2비트 (`0 ~ 3`) | 베어메탈 균형형 |
| `0x7` | `NVIC_PRIORITYGROUP_0` | 0비트 | 4비트 (`0 ~ 15`) | 중첩 인터럽트 완전 금지 |

> [!IMPORTANT]
> FreeRTOS를 사용할 때는 **반드시 `NVIC_PRIORITYGROUP_4`(4비트 전부 선점 우선순위, 서브 우선순위 0비트)**로 설정해야 한다. `FromISR` API의 임계 구역 마스킹(`BASEPRI`)이 선점 우선순위 비트만을 기준으로 동작하기 때문이다.

### 실무 우선순위 설계 원칙

| 등급 | 숫자 범위 (예: Group 4) | 대상 인터럽트 예시 |
| :---: | :---: | :--- |
| 초고속/안전 | `0 ~ 1` | 모터 과전류 보호, 비상 정지(E-Stop) |
| 실시간 제어 | `2 ~ 4` | 고속 FOC 제어 루프, 엔코더 캡처 |
| RTOS 관리 범위 | `5 ~ 13` | UART/SPI/I2C/DMA 통신, 일반 버튼 EXTI (`FromISR` API 호출 가능) |
| 최하위 | `14 ~ 15` | `SysTick`(일부 설계), `PendSV`(컨텍스트 스위칭) |

---

## 7.3 EXTI (외부 인터럽트) 구조와 핀 매핑

STM32F4의 **EXTI(External Interrupt/Event Controller)**는 GPIO 핀의 상승/하강 에지를 감지해 NVIC로 인터럽트를 보낸다.

### 중요한 제약 사항: 핀 번호 공유

EXTI 라인 `0 ~ 15`는 포트와 무관하게 **같은 핀 번호끼리 멀티플렉서를 공유**한다.

- `EXTI0` ← `PA0`, `PB0`, `PC0`, ... 중 **오직 하나만** 연결 가능
- `EXTI13` ← `PA13`, `PB13`, `PC13`, ... 중 **오직 하나만** 연결 가능

따라서 `PA5`와 `PB5`를 **동시에** 외부 인터럽트로 사용할 수는 없다. PCB 회로 설계 단계에서 반드시 피해야 할 제약이다.

### NVIC IRQ 번호 공유

`EXTI0 ~ EXTI4`는 각각 독립된 IRQ를 갖지만, 나머지 라인은 묶여서 공유한다.

- `EXTI0_IRQn` (라인 0) ~ `EXTI4_IRQn` (라인 4): 개별
- `EXTI9_5_IRQn`: 라인 5 ~ 9 공유 (ISR에서 `EXTI->PR` 비트를 확인해 구분)
- `EXTI15_10_IRQn`: 라인 10 ~ 15 공유

---

## 7.4 실전 예제: `PC13` 버튼 EXTI 인터럽트 설정 (CMSIS / 베어메탈)

Nucleo-F4 보드의 사용자 버튼(`PC13`, Active-Low → 하강 에지)을 EXTI13 인터럽트로 받아 메인 루프에 플래그를 전달하는 예제다.

```c
#include <stdint.h>
#include <stdbool.h>

/* 주요 레지스터 주소 (STM32F4 기준) */
#define RCC_AHB1ENR    (*(volatile uint32_t *)0x40023830UL)
#define RCC_APB2ENR    (*(volatile uint32_t *)0x40023844UL)
#define GPIOC_MODER    (*(volatile uint32_t *)0x40020800UL)
#define GPIOC_PUPDR    (*(volatile uint32_t *)0x4002080CUL)

#define SYSCFG_EXTICR4 (*(volatile uint32_t *)0x40013814UL) /* EXTI12~15 */

#define EXTI_IMR       (*(volatile uint32_t *)0x40013C00UL)
#define EXTI_RTSR      (*(volatile uint32_t *)0x40013C08UL)
#define EXTI_FTSR      (*(volatile uint32_t *)0x40013C0CUL)
#define EXTI_PR        (*(volatile uint32_t *)0x40013C14UL)

#define SCB_AIRCR      (*(volatile uint32_t *)0xE000ED0CUL)
#define NVIC_ISER1     (*(volatile uint32_t *)0xE000E104UL) /* IRQ 32~63 */
#define NVIC_IPR       ((volatile uint8_t *)0xE000E400UL)

#define EXTI15_10_IRQn (40U)

/* ISR과 메인 루프 간 공유 플래그: 반드시 volatile! */
static volatile bool g_button_irq_pending = false;

void button_exti_init(void)
{
    /* 1. GPIOC 및 SYSCFG 클럭 활성화 (SYSCFG 클럭 누락은 단골 버그!) */
    RCC_AHB1ENR |= (1UL << 2);   /* GPIOCEN */
    RCC_APB2ENR |= (1UL << 14);  /* SYSCFGEN */
    (void)RCC_APB2ENR;

    /* 2. PC13 입력 모드, 내부 Pull-Up */
    GPIOC_MODER &= ~(0x3UL << (13U * 2U));
    GPIOC_PUPDR &= ~(0x3UL << (13U * 2U));
    GPIOC_PUPDR |=  (0x1UL << (13U * 2U));

    /* 3. SYSCFG_EXTICR4에서 EXTI13 소스를 Port C (값 0x2)로 선택 */
    uint32_t exticr4 = SYSCFG_EXTICR4;
    exticr4 &= ~(0xFUL << 4);    /* EXTI13 필드는 비트 [7:4] */
    exticr4 |=  (0x2UL << 4);    /* 0:PA, 1:PB, 2:PC, 3:PD ... */
    SYSCFG_EXTICR4 = exticr4;

    /* 4. EXTI13 마스크 해제, 하강 에지 트리거 활성화 */
    EXTI_IMR  |=  (1UL << 13);
    EXTI_FTSR |=  (1UL << 13);
    EXTI_RTSR &= ~(1UL << 13);

    /* 5. 기존 대기 플래그 클리어 (Write-1-to-Clear) */
    EXTI_PR = (1UL << 13);

    /* 6. NVIC 우선순위 그룹 4 설정 (AIRCR 쓰기 시 VECTKEY 0x05FA 필수) */
    SCB_AIRCR = (0x05FAUL << 16) | (0x3UL << 8);

    /* 7. EXTI15_10 우선순위를 6으로 설정 (상위 4비트만 유효하므로 << 4) */
    NVIC_IPR[EXTI15_10_IRQn] = (uint8_t)(6U << 4);

    /* 8. NVIC에서 EXTI15_10_IRQn 활성화 (IRQ 40 -> ISER1 비트 8) */
    NVIC_ISER1 = (1UL << (EXTI15_10_IRQn - 32U));
}

/* 벡터 테이블에 등록된 정확한 이름과 일치해야 함 */
void EXTI15_10_IRQHandler(void)
{
    if ((EXTI_PR & (1UL << 13)) != 0U) {
        /* 1을 써서 펜딩 비트 클리어 (|= 가 아니라 = 사용!) */
        EXTI_PR = (1UL << 13);

        g_button_irq_pending = true;
    }
}
```

### ISR에서 `EXTI_PR`을 `=`로 지우는 이유

`EXTI->PR`은 **rc_w1(읽기 가능, 1을 써서 클리어)** 레지스터다. 만약 `EXTI->PR |= (1UL << 13);`이라고 쓰면, 읽는 순간 동시에 세워져 있던 **다른 라인(예: `EXTI10`)의 펜딩 비트까지 `1`이 다시 써져서 의도치 않게 클리어**된다. 반드시 `EXTI_PR = (1UL << 13);`처럼 대입(`=`) 연산을 사용해야 한다.

---

## 7.5 실전 응용: `SysTick` 1ms 틱과 `BASEPRI` 선택적 마스킹

실무 펌웨어에서는 `EXTI` 외에도 코어 내장 24비트 다운카운터인 **`SysTick`**을 이용해 1ms 시스템 틱을 생성하고, 필요에 따라 `PRIMASK` 대신 **`BASEPRI`**로 특정 우선순위 이하 인터럽트만 선택적으로 차단한다.

### `SysTick` 1ms 인터럽트 설정 (84 MHz 기준)

```c
#define SYST_CSR  (*(volatile uint32_t *)0xE000E010UL)
#define SYST_RVR  (*(volatile uint32_t *)0xE000E014UL)
#define SYST_CVR  (*(volatile uint32_t *)0xE000E018UL)

static volatile uint32_t g_ms_ticks = 0U;

void systick_init_1ms(uint32_t sysclk_hz)
{
    SYST_RVR = (sysclk_hz / 1000U) - 1U; /* 84MHz -> 83999 (정확히 1ms) */
    SYST_CVR = 0U;                        /* 현재 카운터 및 COUNTFLAG 클리어 */
    /* CLKSOURCE=1 (프로세서 클럭), TICKINT=1 (인터럽트 허용), ENABLE=1 */
    SYST_CSR = (1UL << 2) | (1UL << 1) | (1UL << 0);
}

void SysTick_Handler(void)
{
    g_ms_ticks++;
}

uint32_t millis(void)
{
    return g_ms_ticks; /* Cortex-M4에서 정렬된 32비트 읽기는 원자적 */
}
```

### `PRIMASK` vs `BASEPRI` 선택적 마스킹

- **`PRIMASK = 1`**: `NMI`와 `HardFault`를 제외한 **모든 인터럽트**를 차단한다. 모터 과전류 보호 같은 최상위 안전 인터럽트까지 잠시 지연된다.
- **`BASEPRI = (N << 4)`**: 우선순위 숫자가 **`N` 이상(즉, 중요도가 낮거나 같은)** 인터럽트만 차단한다. 우선순위 `0 ~ N-1`의 긴급 인터럽트는 여전히 정상 선점 실행된다.

```c
/* 우선순위 5 이상(5~15)의 인터럽트만 잠시 마스킹 */
static inline uint32_t lock_below_prio5(void)
{
    uint32_t prev;
    __asm volatile ("mrs %0, basepri" : "=r" (prev));
    __asm volatile ("msr basepri, %0" :: "r" (5U << 4) : "memory");
    return prev;
}

static inline void unlock_basepri(uint32_t prev)
{
    __asm volatile ("msr basepri, %0" :: "r" (prev) : "memory");
}
```

---

## 7.6 실무 ISR 작성 원칙

인터럽트 핸들러는 시스템 전체의 실시간성과 안정성에 직접적인 영향을 준다. 다음 5가지 원칙을 지킨다.

1. **최대한 짧게 유지한다(Top-Half / Bottom-Half 분리)**: ISR에서는 플래그 설정, 링 버퍼에 데이터 push, RTOS 태스크 알림 같은 최소한의 작업만 수행한다. 무거운 파싱·연산·디스플레이 갱신은 메인 루프나 태스크로 넘긴다.
2. **절대 블로킹하지 않는다**: ISR 내부에서 `delay_ms()`, `while (!ready)` 무한 대기, `printf()`(특히 블로킹 UART), `malloc()`/`free()` 호출을 금지한다.
3. **펜딩 플래그를 먼저 확실히 클리어한다**: 플래그를 클리어하지 않으면 ISR에서 리턴하는 즉시 같은 인터럽트가 무한 재진입해 시스템이 완전히 멈춘다(**인터럽트 스톰**).
4. **공유 데이터는 `volatile` + 원자성 확보**: ISR과 메인 루프가 공유하는 단일 워드 이하 플래그는 `volatile`, 여러 필드로 구성된 구조체나 64비트 변수는 **임계 구역(`PRIMASK`/`BASEPRI`)** 또는 **링 버퍼**로 보호한다.
5. **기계식 버튼에 EXTI를 쓸 때는 디바운싱과 결합한다**: 버튼 한 번에 수십 번 EXTI가 트리거될 수 있다. ISR에서는 시각만 기록하거나 `EXTI_IMR`을 잠시 꺼두고, 25ms 뒤 타이머/메인 루프에서 확정 후 다시 활성화하는 패턴이 안정적이다.

```c
/* 메인 루프에서의 안전한 이벤트 소비 패턴 */
void process_button_event(void)
{
    if (g_button_irq_pending) {
        /* 플래그를 클리어하고 실제 처리는 메인 컨텍스트에서 수행 */
        g_button_irq_pending = false;
        /* 디바운싱 타이머 시작 또는 작업 실행 */
    }
}
```

> [!WARNING]
> ISR이 메인 루프로 `bool` 플래그 하나를 넘기는 경우와 달리, **생산자(ISR)가 데이터를 카운터(`g_count++`)로 누적하고 소비자(메인)가 감소(`g_count--`)**시킨다면 반드시 메인 루프의 감소 구간을 임계 구역(`__disable_irq()`/`__enable_irq()`)으로 감싸야 한다. `g_count--`는 원자적이지 않은 Read-Modify-Write이기 때문이다.

---

## 7.7 자주 발생하는 인터럽트 버그

- **`SYSCFG` 클럭 누락**: `SYSCFG_EXTICR` 레지스터에 값을 써도 `RCC->APB2ENR`의 `SYSCFGEN` 비트가 꺼져 있으면 모든 EXTI 라인이 기본값(`PAx`)에 고정된다.
- **핸들러 함수 이름 오타**: 스타트업 파일(`startup_stm32f4xx.s`)의 weak 심볼 이름과 단 한 글자라도 다르면 기본 `Default_Handler` 무한 루프로 빠진다.
- **C++ 프로젝트에서 `extern "C"` 누락**: 네임 맹글링 때문에 링커가 벡터 테이블의 C 심볼에 사용자 핸들러를 연결하지 못한다.
- **`BASEPRI` vs `PRIMASK` 혼동**: `PRIMASK`는 NMI/HardFault를 제외한 모든 인터럽트를 끄고, `BASEPRI`는 지정한 우선순위 이하만 선택적으로 마스킹한다.

---

## 요약

- Cortex-M4의 NVIC는 하드웨어 자동 스태킹, **테일 체이닝**, **레이트 어라이벌** 덕분에 극히 짧은 지연 시간으로 인터럽트를 처리한다.
- 우선순위는 **숫자가 작을수록 높으며**, FreeRTOS 환경에서는 **`NVIC_PRIORITYGROUP_4`(4비트 선점, 0비트 서브)**를 사용한다.
- STM32 **EXTI**는 동일 핀 번호끼리 라인을 공유하며, `SYSCFG` 클럭을 반드시 활성화해야 한다.
- `EXTI->PR` 같은 **rc_w1** 레지스터는 다른 비트를 실수로 지우지 않도록 반드시 **`=` 대입**으로 클리어한다.
- ISR은 **짧고 논블로킹**하게 작성하고, 무거운 처리는 메인 루프/RTOS 태스크로 위임한다.

---

## 연습문제

1. `NVIC_PRIORITYGROUP_2`에서 `(선점=1, 서브=2)` 인터럽트가 실행 중일 때, `(선점=1, 서브=0)` 인터럽트와 `(선점=0, 서브=3)` 인터럽트가 각각 도착하면 선점(중첩 실행)이 발생하는지 판별하고 이유를 설명하라.
2. `EXTI_PR`을 `EXTI_PR |= (1UL << 13);`으로 클리어할 때 발생할 수 있는 구체적인 시나리오(동시에 `EXTI10`이 펜딩된 상황)를 단계별로 서술하라.
3. 버튼 `PC13`에서 EXTI 인터럽트가 발생했을 때 `g_last_irq_ms = millis();`만 기록하고, 메인 루프에서 `25 ms` 간 추가 인터럽트가 없으면 유효한 누름으로 확정하는 **EXTI + 타임스탬프 디바운싱** 코드를 구현하라.
4. `SysTick`과 `EXTI15_10`이 공유하는 32비트 이벤트 카운터 `g_events`를 안전하게 읽고 0으로 초기화하는 `take_events_atomic()` 함수를 임계 구역(`PRIMASK` 저장·복원)으로 작성하라.

---

[◀ 이전: 6장. 클럭 트리와 타이머, PWM 제어](ch06-클럭트리와타이머_PWM제어.md) | [📖 목차](00-목차.md) | [다음: 8장. UART 직렬 통신과 링 버퍼 드라이버 ▶](ch08-UART직렬통신과링버퍼드라이버.md)
