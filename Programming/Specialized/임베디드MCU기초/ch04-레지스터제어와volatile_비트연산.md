# 4장. 레지스터 제어와 `volatile`, 비트 연산

[◀ 이전: 3장. 크로스 컴파일 툴체인과 링커 스크립트](ch03-크로스컴파일툴체인과링커스크립트.md) | [📖 목차](00-목차.md) | [다음: 5장. GPIO 입력·출력과 버튼 디바운싱 ▶](ch05-GPIO입력출력과버튼디바운싱.md)

---

임베디드 펌웨어 개발에서 주변장치(Peripheral)를 제어하는 가장 근본적인 방법은 **메모리 맵 입출력(MMIO, Memory-Mapped I/O)**을 통해 하드웨어 레지스터를 직접 읽고 쓰는 것이다. HAL(Hardware Abstraction Layer)이나 드라이버 라이브러리를 사용하더라도 그 내부는 결국 특정 주소의 32비트 레지스터에 비트 마스크를 적용하는 코드로 귀결된다.

이 장에서는 ARM Cortex-M4와 STM32F4 시리즈를 기준으로 **MMIO의 원리**, **`volatile` 키워드의 정확한 의미와 한계**, **안전한 비트 연산 패턴**, 그리고 **C 구조체 기반 레지스터 맵 및 원자적 비트 제어(BSRR, 비트 밴딩)** 기법을 실무 수준으로 정리한다.

---

## 4.1 메모리 맵 입출력(MMIO)과 주변장치 주소 공간

ARM Cortex-M4는 폰 노이만 기반의 단일 4GB 주소 공간을 사용한다. Flash, SRAM뿐 아니라 모든 내부·외부 주변장치 제어 레지스터가 동일한 주소 공간에 배치된다.

| 주소 범위 | 영역 이름 | 주요 용도 (STM32F4 예시) |
| :--- | :--- | :--- |
| `0x0000_0000 ~ 0x1FFF_FFFF` | Code | Flash, 시스템 부트 ROM, 별칭 영역 |
| `0x2000_0000 ~ 0x3FFF_FFFF` | SRAM | 메인 SRAM, CCM RAM, SRAM 비트 밴드 |
| `0x4000_0000 ~ 0x5FFF_FFFF` | Peripheral | APB1, APB2, AHB1, AHB2 주변장치 레지스터 |
| `0xE000_0000 ~ 0xE00F_FFFF` | Private Peripheral Bus | NVIC, SysTick, SCB, FPU 등 코어 내장 레지스터 |

CPU 입장에서 `0x40020014`(STM32F4의 `GPIOA->ODR` 주소)에 값을 쓰는 것은 일반 RAM 주소에 `STR` 명령을 실행하는 것과 완전히 같다. 다만 버스 매트릭스가 주소를 디코딩하여 SRAM 대신 GPIOA 하드웨어 블록의 플립플롭으로 데이터를 라우팅한다.

### 주변장치 레지스터 접근 규칙

하드웨어 레지스터는 일반 메모리와 다른 속성을 가진다.

- **접근 크기 제약**: 대부분의 STM32 주변장치 레지스터는 32비트 워드 단위로 설계되어 있다. 반워드(16비트)나 바이트(8비트) 접근을 허용하는지 레퍼런스 매뉴얼에서 반드시 확인해야 한다.
- **읽기/쓰기 속성**: `rw`(읽기/쓰기), `r`(읽기 전용), `w`(쓰기 전용), `rc_w0`/`rc_w1`(0 또는 1을 써서 클리어), `rs`(읽으면 클리어) 등 다양한 속성이 존재한다.
- **부작용(Side Effect)**: 단순히 레지스터를 읽는 것만으로 인터럽트 플래그가 클리어되거나 UART 수신 FIFO에서 데이터가 pop될 수 있다.
- **예약 비트(Reserved)**: 데이터시트에 `Reserved`로 표시된 비트는 쓰기 시 리셋 값을 유지(보통 0)해야 하며, 읽기 결과에 의존해서는 안 된다.

> [!IMPORTANT]
> C 코드에서 특정 절대 주소를 포인터로 캐스팅할 때는 항상 `uint32_t`처럼 크기가 고정된 표준 정수형을 사용하고, 반드시 `volatile` 한정자를 붙여야 한다.

---

## 4.2 `volatile` 키워드의 정확한 의미

컴파일러 최적화(`-O2`, `-Os`)는 프로그램의 관측 가능한 동작이 바뀌지 않는다는 가정 아래 메모리 접근을 생략하거나 순서를 바꾼다. 일반 RAM에서는 이 가정이 성립하지만, **MMIO 레지스터**와 **ISR과 공유하는 전역 변수**에서는 하드웨어 또는 인터럽트가 CPU 몰래 메모리 값을 바꿀 수 있으므로 치명적인 버그가 발생한다.

### `volatile`이 없을 때 발생하는 버그 예시

상태 레지스터의 0번 비트(RXNE: 수신 데이터 준비 완료)가 1이 될 때까지 기다리는 폴링 루프를 보자.

```c
/* 잘못된 코드: volatile 누락 */
uint32_t *status = (uint32_t *)0x40011000U; /* USART1_SR */

while ((*status & 0x20U) == 0U) {
    /* 대기 */
}
```

`-O2`로 컴파일하면 컴파일러는 루프 내부에서 `*status`를 수정하는 코드가 없다고 판단해 다음과 같이 변환할 수 있다.

```c
/* 컴파일러 최적화 결과 (의사 코드) */
uint32_t tmp = *status;
if ((tmp & 0x20U) == 0U) {
    while (1) { } /* 무한 루프! */
}
```

반대로 `volatile`을 붙이면 매 반복마다 실제 버스 읽기(`LDR`) 명령이 생성된다.

```c
/* 올바른 코드: volatile 적용 */
volatile uint32_t *const status = (volatile uint32_t *)0x40011000U;

while ((*status & (1U << 5)) == 0U) {
    /* 매 루프마다 USART1_SR을 실제로 읽음 */
}
```

### `volatile`의 두 가지 보장 사항과 오해

`volatile`은 컴파일러에게 다음 두 가지만 지시한다.

1. 해당 객체에 대한 읽기/쓰기 접근을 **제거하거나 캐싱(레지스터에 올려두고 재사용)하지 말 것**.
2. 다른 `volatile` 접근들과의 **코드 순서(program order)를 컴파일러 수준에서 재배치하지 말 것**.

> [!WARNING]
> `volatile`은 **원자성(Atomicity)**을 보장하지 않으며, **멀티코어/DMA/버스 레벨의 메모리 순서(Memory Barrier)**도 보장하지 않는다. `volatile`은 오직 컴파일러 최적화 억제 수단이다. Read-Modify-Write 연산(`reg |= mask`) 도중 인터럽트가 끼어들면 여전히 경쟁 상태(Race Condition)가 발생할 수 있다.

### `volatile`과 `const` 조합

CMSIS 헤더에서는 레지스터 속성에 따라 세 가지 한정자 매크로를 정의한다.

| CMSIS 매크로 | C 타입 정의 | 의미 |
| :--- | :--- | :--- |
| `__I` | `volatile const` | 읽기 전용(RO) 레지스터. 소프트웨어 쓰기 시 컴파일 에러 유도 |
| `__O` | `volatile` | 쓰기 전용(WO) 레지스터. 가독성과 의도 명확화 |
| `__IO` | `volatile` | 읽기/쓰기(RW) 레지스터 |

포인터 자체와 가리키는 대상의 한정자 위치도 정확히 구분해야 한다.

```c
volatile uint32_t *const reg = (volatile uint32_t *)0x40020014U;
/*
 * reg        : const 포인터 (주소 자체는 변경 불가)
 * *reg       : volatile uint32_t (가리키는 레지스터 값은 매번 실제 접근)
 */
```

---

## 4.3 실무 비트 연산 패턴

하드웨어 레지스터는 하나의 32비트 워드 안에 여러 제어 필드가 패킹되어 있다. 다른 비트 필드를 훼손하지 않으면서 원하는 비트만 조작하려면 표준 비트 연산 패턴을 익혀야 한다.

### 기본 단일 비트 연산

```c
#include <stdint.h>

#define BIT(n)              (1UL << (n))

/* 특정 비트 1로 설정 (Set) */
reg |= BIT(5);

/* 특정 비트 0으로 해제 (Clear) */
reg &= ~BIT(5);

/* 특정 비트 반전 (Toggle) */
reg ^= BIT(5);

/* 특정 비트 상태 확인 (Read) */
if ((reg & BIT(5)) != 0U) {
    /* 5번 비트가 1 */
}
```

### 멀티 비트 필드(Multi-bit Field) 연산

STM32 `GPIOx->MODER`처럼 핀 하나가 2비트씩 차지하는 레지스터는 먼저 해당 필드를 0으로 클리어한 뒤 새 값을 OR 해야 한다.

```c
/* pin 번호에 해당하는 2비트 필드를 mode(0~3)로 설정 */
static inline void set_pin_mode(volatile uint32_t *moder, uint32_t pin, uint32_t mode)
{
    uint32_t shift = pin * 2U;
    uint32_t tmp   = *moder;
    tmp &= ~(0x3UL << shift);          /* 기존 2비트 클리어 */
    tmp |=  ((mode & 0x3UL) << shift); /* 새 2비트 기록 */
    *moder = tmp;                      /* 한 번의 쓰기로 반영 */
}
```

레지스터를 임시 변수 `tmp`에 한 번 읽고, 수정한 뒤 한 번 쓰는 패턴(`read -> modify -> write`)은 두 가지 장점이 있다.

1. 불필요한 버스 트랜잭션이 2회(`&=` + `|=`)에서 1회로 줄어든다.
2. 출력 핀 모드 등이 잠깐 중간 상태(`00`: 입력)로 글리치(Glitch)를 일으키는 현상을 방지한다.

### 실무에서 자주 쓰는 비트 매크로와 안전 주의점

```c
/* 연속된 비트 마스크 생성: 폭 width, 시작 위치 pos */
#define BIT_MASK(width)          ((1UL << (width)) - 1UL)
#define FIELD_PREP(mask, val)    (((uint32_t)(val) << __builtin_ctz(mask)) & (mask))
#define FIELD_GET(mask, reg)     (((uint32_t)(reg) & (mask)) >> __builtin_ctz(mask))

/* 예: MODER의 핀 5 (비트 11:10) 설정 */
#define GPIO_MODER_PIN5_MASK     (0x3UL << 10)
```

> [!TIP]
> 시프트 연산에서 리터럴 `1` 대신 반드시 부호 없는 **`1U` 또는 `1UL`**을 사용하라. C 표준에서 부호 있는 32비트 정수 `1 << 31`은 **정의되지 않은 동작(Undefined Behavior)**이며, GCC/Clang 경고나 의도치 않은 부호 확장 버그를 유발한다.

---

## 4.4 구조체 기반 레지스터 맵 설계

매번 `#define GPIOA_MODER (*(volatile uint32_t *)0x40020000U)`처럼 개별 매크로를 선언하면 주소 계산 실수가 잦고 코드 재사용성이 떨어진다. 주변장치 인스턴스(GPIOA, GPIOB, GPIOC...)는 내부 오프셋 구조가 동일하므로 C `struct`로 추상화하는 것이 CMSIS 및 모든 상용 MCU SDK의 표준이다.

### STM32F4 GPIO 레지스터 맵 구조체

```c
#include <stdint.h>

#define __IO volatile
#define __I  volatile const
#define __O  volatile

typedef struct {
    __IO uint32_t MODER;    /* 오프셋 0x00: 모드 레지스터 */
    __IO uint32_t OTYPER;   /* 오프셋 0x04: 출력 타입 레지스터 */
    __IO uint32_t OSPEEDR;  /* 오프셋 0x08: 출력 속도 레지스터 */
    __IO uint32_t PUPDR;    /* 오프셋 0x0C: 풀업/풀다운 레지스터 */
    __I  uint32_t IDR;      /* 오프셋 0x10: 입력 데이터 레지스터 */
    __IO uint32_t ODR;      /* 오프셋 0x14: 출력 데이터 레지스터 */
    __O  uint32_t BSRR;     /* 오프셋 0x18: 비트 셋/리셋 레지스터 */
    __IO uint32_t LCKR;     /* 오프셋 0x1C: 설정 잠금 레지스터 */
    __IO uint32_t AFR[2];   /* 오프셋 0x20, 0x24: 대체 기능 레지스터 (AFRL/AFRH) */
} GPIO_TypeDef;

/* 버스 베이스 주소 및 인스턴스 포인터 */
#define PERIPH_BASE         (0x40000000UL)
#define AHB1PERIPH_BASE     (PERIPH_BASE + 0x00020000UL)
#define GPIOA_BASE          (AHB1PERIPH_BASE + 0x0000UL)
#define GPIOB_BASE          (AHB1PERIPH_BASE + 0x0400UL)
#define GPIOC_BASE          (AHB1PERIPH_BASE + 0x0800UL)

#define GPIOA               ((GPIO_TypeDef *)GPIOA_BASE)
#define GPIOB               ((GPIO_TypeDef *)GPIOB_BASE)
#define GPIOC               ((GPIO_TypeDef *)GPIOC_BASE)
```

### 구조체 오프셋 검증: `_Static_assert`

레지스터 맵 구조체를 직접 작성할 때는 컴파일 타임에 `offsetof`로 오프셋이 데이터시트와 정확히 일치하는지 검증하는 습관이 매우 중요하다.

```c
#include <stddef.h>

_Static_assert(offsetof(GPIO_TypeDef, ODR)  == 0x14U, "GPIO_TypeDef::ODR offset mismatch");
_Static_assert(offsetof(GPIO_TypeDef, BSRR) == 0x18U, "GPIO_TypeDef::BSRR offset mismatch");
_Static_assert(sizeof(GPIO_TypeDef)         == 0x28U, "GPIO_TypeDef size mismatch");
```

중간에 예약(Reserved) 공간이 있으면 `uint32_t RESERVED0[N];` 필드로 명시적으로 채워 넣어야 한다. 또한 **C 비트 필드(`uint32_t en : 1;`)를 하드웨어 레지스터에 직접 매핑하는 것은 권장하지 않는다**. 비트 배치 순서(MSB/LSB), 패딩, 실제 접근 너비(8/16/32비트 명령 선택)가 컴파일러 구현 의존적이기 때문이다.

---

## 4.5 원자적(Atomic) 레지스터 제어: Read-Modify-Write 문제와 BSRR

메인 루프와 인터럽트 서비스 루틴(ISR)이 **같은 `GPIOA` 포트의 서로 다른 핀**을 제어하는 상황을 가정해 보자.

```mermaid
sequenceDiagram
    participant Main as 메인 루프 (PA5 제어)
    participant ODR as GPIOA->ODR (0x00)
    participant ISR as 타이머 ISR (PA6 제어)

    Main->>ODR: 1. LDR 읽음 (0x00)
    Note over Main: PA5 비트 OR 연산 (예정: 0x20)
    ISR->>ODR: 2. 선점! LDR 읽음 (0x00)
    ISR->>ODR: 3. PA6 세트 후 STR 쓰기 (0x40)
    ISR-->>Main: ISR 종료
    Main->>ODR: 4. STR 쓰기 (0x20) — PA6 변경 소실!
```

`GPIOA->ODR |= (1UL << 5);`는 C 문장 하나지만 어셈블리로는 `LDR` → `ORR` → `STR` 세 명령으로 분해된다. `LDR`과 `STR` 사이에 ISR이 개입하면 ISR이 변경한 `PA6`의 상태가 **조용히 덮어써져 유실(Lost Update)**된다.

### 해결책 1: `BSRR` (Bit Set/Reset Register)

STM32 GPIO는 이 문제를 하드웨어적으로 해결하기 위해 `BSRR` 레지스터를 제공한다.

- 하위 16비트(`[15:0]`): 1을 쓰면 해당 핀 출력 **High(Set)**, 0은 무시
- 상위 16비트(`[31:16]`): 1을 쓰면 해당 핀 출력 **Low(Reset)**, 0은 무시

```c
/* 단일 STR 명령으로 실행되는 완전한 원자적 연산 */
GPIOA->BSRR = (1UL << 5);          /* PA5 High */
GPIOA->BSRR = (1UL << (5 + 16));   /* PA5 Low  */

/* PA5는 High, PA6은 Low로 동시에 변경 (한 사이클, 인터럽트 안전) */
GPIOA->BSRR = (1UL << 5) | (1UL << (6 + 16));
```

`BSRR`에 쓸 때는 `|=`가 아니라 **`=` 대입 연산자**를 써야 한다. 쓰기 전용 레지스터이며 0이 써진 비트는 하드웨어가 무시하므로 읽기 단계 자체가 없다.

### 해결책 2: ARM Cortex-M4 비트 밴딩(Bit-Banding)

Cortex-M4는 선택적 기능으로 `SRAM` (`0x2000_0000~0x200F_FFFF`)과 `Peripheral` (`0x4000_0000~0x400F_FFFF`)의 각 1비트를 별도의 32비트 별칭(Alias) 주소에 1:1 매핑하는 **비트 밴딩**을 지원한다.

```text
alias_addr = alias_base + (byte_offset * 32) + (bit_number * 4)
```

예를 들어 `0x4002_0014`(`GPIOA->ODR`)의 5번 비트에 대응하는 별칭 주소에 `1`을 쓰면 하드웨어 버스 브리지가 자동으로 원자적 Read-Modify-Write를 수행한다. 다만 STM32F4에서도 `BSRR`이 제공되는 GPIO는 `BSRR`을 우선 사용하며, Cortex-M7/M33 등 최신 코어에서는 비트 밴딩이 제거되었으므로 이식성을 고려해 `BSRR` 또는 임계 구역 패턴을 권장한다.

### 해결책 3: 임계 구역(Critical Section)

`BSRR` 같은 전용 셋/리셋 레지스터가 없는 주변장치 레지스터를 여러 컨텍스트에서 공유할 때는 잠시 인터럽트를 마스킹한다.

```c
#include "cmsis_gcc.h" /* 또는 직접 PRIMASK 조작 */

static inline uint32_t enter_critical(void)
{
    uint32_t primask = __get_PRIMASK();
    __disable_irq();
    return primask;
}

static inline void exit_critical(uint32_t primask)
{
    __set_PRIMASK(primask); /* 이전 상태 복원 (중첩 안전) */
}

void safe_update_reg(volatile uint32_t *reg, uint32_t clear_mask, uint32_t set_mask)
{
    uint32_t state = enter_critical();
    uint32_t tmp = *reg;
    tmp &= ~clear_mask;
    tmp |=  set_mask;
    *reg = tmp;
    exit_critical(state);
}
```

단순히 `__enable_irq()`를 호출하지 않고 이전 `PRIMASK` 값을 저장·복원하는 이유는, 이미 인터럽트가 꺼진 상태에서 호출되었을 때 의도치 않게 인터럽트를 다시 켜는 버그를 막기 위해서다.

---

## 4.6 실전 예제: 베어메탈 레지스터 제어로 PA5 LED 깜빡이기

외부 HAL 라이브러리 없이 순수 레지스터 조작만으로 STM32F4(예: Nucleo-F411RE / F446RE의 온보드 LED, `PA5`)를 제어하는 완전한 예제다.

```c
#include <stdint.h>

#define __IO volatile
#define __I  volatile const
#define __O  volatile

typedef struct {
    __IO uint32_t CR;
    __IO uint32_t PLLCFGR;
    __IO uint32_t CFGR;
    __IO uint32_t CIR;
    uint32_t      RESERVED0[8];
    __IO uint32_t AHB1ENR;   /* 오프셋 0x30 */
} RCC_Minimal_TypeDef;

typedef struct {
    __IO uint32_t MODER;     /* 0x00 */
    __IO uint32_t OTYPER;    /* 0x04 */
    __IO uint32_t OSPEEDR;   /* 0x08 */
    __IO uint32_t PUPDR;     /* 0x0C */
    __I  uint32_t IDR;       /* 0x10 */
    __IO uint32_t ODR;       /* 0x14 */
    __O  uint32_t BSRR;      /* 0x18 */
} GPIO_Minimal_TypeDef;

#define RCC     ((RCC_Minimal_TypeDef *)0x40023800UL)
#define GPIOA   ((GPIO_Minimal_TypeDef *)0x40020000UL)

#define RCC_AHB1ENR_GPIOAEN  (1UL << 0)
#define LED_PIN              (5U)

static void delay_cycles(volatile uint32_t count)
{
    while (count-- > 0U) {
        __asm volatile ("nop");
    }
}

int main(void)
{
    /* 1. GPIOA 주변장치 클럭 활성화 (클럭이 꺼져 있으면 쓰기가 무시됨) */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    (void)RCC->AHB1ENR; /* 클럭 활성화 후 짧은 동기화용 더미 읽기 */

    /* 2. PA5를 범용 출력(01) 모드로 설정 */
    uint32_t moder = GPIOA->MODER;
    moder &= ~(0x3UL << (LED_PIN * 2U));
    moder |=  (0x1UL << (LED_PIN * 2U));
    GPIOA->MODER = moder;

    /* 3. Push-Pull 출력 타입, Low Speed, No Pull-up/Pull-down */
    GPIOA->OTYPER  &= ~(1UL << LED_PIN);
    GPIOA->OSPEEDR &= ~(0x3UL << (LED_PIN * 2U));
    GPIOA->PUPDR   &= ~(0x3UL << (LED_PIN * 2U));

    /* 4. BSRR을 이용해 원자적으로 LED 토글 */
    while (1) {
        GPIOA->BSRR = (1UL << LED_PIN);           /* ON  */
        delay_cycles(1000000U);
        GPIOA->BSRR = (1UL << (LED_PIN + 16U));   /* OFF */
        delay_cycles(1000000U);
    }
}
```

> [!NOTE]
> `RCC->AHB1ENR`에 비트를 쓴 직후 `(void)RCC->AHB1ENR;`로 더미 읽기를 수행하는 패턴은 STM32 에라타(Errata) 및 HAL 내부(`__HAL_RCC_GPIOA_CLK_ENABLE()`)에서도 사용되는 기법이다. 버스 파이프라인 지연으로 인해 곧바로 이어지는 `GPIOA->MODER` 쓰기가 무시되는 문제를 확실히 방지한다.

---

## 4.7 흔한 실수와 디버깅 체크리스트

- **클럭 미활성화**: 주변장치 레지스터에 값을 써도 디버거에서 계속 `0x00000000`으로 보인다면 가장 먼저 `RCC` 클럭 활성화 비트를 확인한다.
- **잘못된 비트 시프트**: `1 << 16`을 16비트 변수에 대입하거나, 부호 있는 `1 << 31`로 UB를 유발하는 실수를 피한다.
- **`BSRR`에 `|=` 사용**: 쓰기 전용 레지스터에서 읽기 동작을 수행하는 것은 불필요할 뿐 아니라 의도를 흐린다.
- **오프셋 계산 착오**: 구조체에 `RESERVED` 필드를 빠뜨리거나 `uint16_t`와 `uint32_t`를 혼용해 패딩이 달라지는 문제는 `_Static_assert(offsetof(...))`로 사전 차단한다.

---

## 요약

- ARM Cortex-M의 모든 주변장치 레지스터는 **MMIO**를 통해 4GB 주소 공간 내에 배치된다.
- **`volatile`**은 컴파일러가 레지스터 접근을 제거·캐싱·재배치하지 못하도록 보장하지만, 원자성이나 하드웨어 메모리 배리어는 보장하지 않는다.
- 멀티 비트 필드 수정은 **`임시 변수 읽기 → 마스크 클리어 → 새 값 OR → 쓰기`** 패턴을 사용하고, 리터럴에는 항상 `U`/`UL` 접미사를 붙인다.
- 레지스터 맵은 **C 구조체 + `_Static_assert(offsetof(...))`**로 정의하며, 이식성을 해치는 C 비트 필드 매핑은 피한다.
- Read-Modify-Write 경쟁 상태를 피하려면 **`BSRR` 같은 원자적 셋/리셋 레지스터**나 `PRIMASK` 저장/복원 기반의 **임계 구역**을 사용한다.

---

## 연습문제

1. `volatile`을 누락한 폴링 루프를 `arm-none-eabi-gcc -O0`과 `-O2`로 각각 컴파일하고 `arm-none-eabi-objdump -d`로 어셈블리를 비교하여 최적화 차이를 확인하라.
2. `0x40020800`(STM32F4 `GPIOC`)의 `MODER` 레지스터에서 핀 13(비트 27:26)을 입력(`00`)으로, 핀 6(비트 13:12)을 대체 기능(`10`)으로 **한 번의 쓰기**로 동시에 변경하는 인라인 함수를 작성하라.
3. 위 `GPIO_TypeDef` 구조체에 대해 `AFR[0]`과 `AFR[1]`의 오프셋이 각각 `0x20`, `0x24`인지 `_Static_assert`로 검증하고, 의도적으로 필드를 하나 누락시켰을 때 컴파일 오류 메시지를 확인하라.
4. `PRIMASK`를 저장·복원하는 임계 구역 헬퍼 함수를 이용해 두 개 이상의 핀 모드를 변경할 때 ISR 선점에 안전한 `gpio_set_modes_atomic()` 함수를 작성하라.

---

[◀ 이전: 3장. 크로스 컴파일 툴체인과 링커 스크립트](ch03-크로스컴파일툴체인과링커스크립트.md) | [📖 목차](00-목차.md) | [다음: 5장. GPIO 입력·출력과 버튼 디바운싱 ▶](ch05-GPIO입력출력과버튼디바운싱.md)
