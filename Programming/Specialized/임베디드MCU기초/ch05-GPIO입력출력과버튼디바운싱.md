# 5장. GPIO 입력·출력과 버튼 디바운싱

[◀ 이전: 4장. 레지스터 제어와 `volatile`, 비트 연산](ch04-레지스터제어와volatile_비트연산.md) | [📖 목차](00-목차.md) | [다음: 6장. 클럭 트리와 타이머, PWM 제어 ▶](ch06-클럭트리와타이머_PWM제어.md)

---

GPIO(General-Purpose Input/Output)는 마이크로컨트롤러가 외부 세계와 대화하는 가장 기본적인 통로다. LED를 켜고 버튼을 읽는 작업은 단순해 보이지만, 실제 하드웨어에서는 **출력 드라이버 구조(Push-Pull vs Open-Drain)**, **플로팅(Floating) 핀 방지**, **슬루 레이트와 EMI**, 그리고 **기계식 스위치의 바운싱(Bouncing)** 같은 물리적 특성을 정확히 이해해야 안정적인 시스템을 만들 수 있다.

이 장에서는 STM32F4 GPIO 내부 회로를 바탕으로 각 설정 레지스터의 역할을 정리하고, **재사용 가능한 GPIO 드라이버 API**와 **실무형 버튼 디바운싱 알고리즘**을 C로 구현한다.

---

## 5.1 GPIO 내부 블록 구조와 동작 모드

STM32F4의 각 GPIO 핀은 다음 네 가지 모드(`MODER` 2비트) 중 하나로 동작한다.

| `MODER[1:0]` | 모드 | 내부 동작 | 주요 용도 |
| :---: | :--- | :--- | :--- |
| `00` | Input | 출력 버퍼 비활성, 슈미트 트리거 입력 활성 | 버튼, 리미트 스위치, 디지털 센서 신호 |
| `01` | Output | 출력 버퍼 활성(Push-Pull 또는 Open-Drain) | LED, 릴레이, 부저, CS(Chip Select) |
| `10` | Alternate Function | 내부 주변장치(UART/SPI/I2C/TIM)에 핀 제어권 위임 | 통신 핀, PWM 출력 |
| `11` | Analog | 디지털 입력 버퍼 및 풀업/풀다운 차단 | ADC 입력, DAC 출력, 저전력 미사용 핀 |

```mermaid
flowchart LR
    PAD["외부 핀 (I/O Pad)"]
    PU["내부 Pull-up"]
    PD["내부 Pull-down"]
    ST["슈미트 트리거"]
    IDR["IDR (입력 레지스터)"]
    ODR["ODR / BSRR (출력 레지스터)"]
    DRV["출력 드라이버 (P-MOS / N-MOS)"]

    PAD --> PU
    PAD --> PD
    PAD --> ST --> IDR
    ODR --> DRV --> PAD
```

### Push-Pull vs Open-Drain

- **Push-Pull (`OTYPER = 0`)**: P-MOS와 N-MOS가 상보적으로 동작하여 핀을 `VDD`(High) 또는 `GND`(Low)로 능동 구동한다. 상승·하강 에지가 빨라 LED, SPI, 일반 제어 신호에 적합하다.
- **Open-Drain (`OTYPER = 1`)**: N-MOS만 존재하여 `0`을 쓸 때만 `GND`로 끌어내리고, `1`을 쓸 때는 **하이 임피던스(Hi-Z)** 상태가 된다. 반드시 외부 또는 내부 풀업 저항이 필요하며, 여러 장치가 하나의 라인을 공유하는 **I2C**, **1-Wire**, **Wired-AND 리셋 라인**에 필수적이다.

### 출력 속도(`OSPEEDR`)와 EMI

`OSPEEDR`은 출력 전압의 크기나 토글 횟수 제한이 아니라 **출력 트랜지스터의 슬루 레이트(전압 상승/하강 기울기)**를 결정한다.

- 무작정 `Very High Speed`로 설정하면 신호 에지가 지나치게 날카로워져 PCB 패턴의 기생 인덕턴스와 반응해 **링잉(Ringing), 오버슈트, 방사 노이즈(EMI)**가 커진다.
- LED나 릴레이에는 `Low Speed`, 일반 저속 SPI/UART에는 `Medium`, 고속 SPI/SDIO에는 `High` 이상처럼 필요한 최소 대역폭만 선택한다.

### 풀업/풀다운(`PUPDR`)과 플로팅 입력

입력 핀에 아무 회로도 연결되지 않거나 버튼이 열려 있으면 핀 전압이 주변 정전기·노이즈에 따라 `0`과 `1` 사이를 무작위로 넘나든다. 이를 **플로팅(Floating)** 상태라 하며, 전력 소모 증가와 오동작의 주범이다.

- **Active-Low 버튼**: 핀을 내부 풀업(`Pull-Up`)으로 설정하고 버튼을 `GND`에 연결한다. 평상시 `1`, 눌림 시 `0`.
- **Active-High 버튼**: 핀을 내부 풀다운(`Pull-Down`)으로 설정하고 버튼을 `VDD`에 연결한다. 평상시 `0`, 눌림 시 `1`.

> [!TIP]
> PCB 보드에서 **사용하지 않는 핀**은 입력(플로팅)으로 두면 내부 슈미트 트리거 버퍼에 관통 전류가 흘러 대기 전력이 상승한다. 저전력 설계에서는 미사용 핀을 **`Analog` 모드(`11`)**로 설정해 디지털 입력 버퍼를 완전히 차단한다.

---

## 5.2 재사용 가능한 STM32 GPIO 드라이버 설계

레지스터를 매번 직접 조작하는 대신, 간결하고 타입 안전한 구조체 기반 설정 API를 만들어 두면 상위 애플리케이션 코드가 깔끔해진다.

```c
/* gpio.h */
#ifndef GPIO_H
#define GPIO_H

#include <stdint.h>
#include <stdbool.h>

typedef struct {
    volatile uint32_t MODER;
    volatile uint32_t OTYPER;
    volatile uint32_t OSPEEDR;
    volatile uint32_t PUPDR;
    volatile const uint32_t IDR;
    volatile uint32_t ODR;
    volatile uint32_t BSRR;
    volatile uint32_t LCKR;
    volatile uint32_t AFR[2];
} gpio_reg_t;

typedef enum {
    GPIO_MODE_INPUT  = 0x0U,
    GPIO_MODE_OUTPUT = 0x1U,
    GPIO_MODE_AF     = 0x2U,
    GPIO_MODE_ANALOG = 0x3U
} gpio_mode_t;

typedef enum {
    GPIO_OTYPE_PUSHPULL  = 0x0U,
    GPIO_OTYPE_OPENDRAIN = 0x1U
} gpio_otype_t;

typedef enum {
    GPIO_SPEED_LOW       = 0x0U,
    GPIO_SPEED_MEDIUM    = 0x1U,
    GPIO_SPEED_HIGH      = 0x2U,
    GPIO_SPEED_VERY_HIGH = 0x3U
} gpio_speed_t;

typedef enum {
    GPIO_PULL_NONE = 0x0U,
    GPIO_PULL_UP   = 0x1U,
    GPIO_PULL_DOWN = 0x2U
} gpio_pull_t;

typedef struct {
    uint8_t      pin;      /* 0 ~ 15 */
    gpio_mode_t  mode;
    gpio_otype_t otype;
    gpio_speed_t speed;
    gpio_pull_t  pull;
    uint8_t      af;       /* 0 ~ 15 (GPIO_MODE_AF일 때만 사용) */
} gpio_config_t;

void gpio_init(gpio_reg_t *port, const gpio_config_t *cfg);
void gpio_write(gpio_reg_t *port, uint8_t pin, bool high);
void gpio_toggle(gpio_reg_t *port, uint8_t pin);
bool gpio_read(const gpio_reg_t *port, uint8_t pin);

#endif /* GPIO_H */
```

```c
/* gpio.c */
#include "gpio.h"

void gpio_init(gpio_reg_t *port, const gpio_config_t *cfg)
{
    uint32_t pin = cfg->pin & 0x0FU;
    uint32_t pos2 = pin * 2U;

    /* 1. 모드 설정 */
    uint32_t reg = port->MODER;
    reg &= ~(0x3UL << pos2);
    reg |=  ((uint32_t)cfg->mode << pos2);
    port->MODER = reg;

    /* 2. 출력 타입 설정 */
    reg = port->OTYPER;
    reg &= ~(1UL << pin);
    reg |=  ((uint32_t)cfg->otype << pin);
    port->OTYPER = reg;

    /* 3. 출력 속도 설정 */
    reg = port->OSPEEDR;
    reg &= ~(0x3UL << pos2);
    reg |=  ((uint32_t)cfg->speed << pos2);
    port->OSPEEDR = reg;

    /* 4. 풀업/풀다운 설정 */
    reg = port->PUPDR;
    reg &= ~(0x3UL << pos2);
    reg |=  ((uint32_t)cfg->pull << pos2);
    port->PUPDR = reg;

    /* 5. 대체 기능(AF) 설정 */
    if (cfg->mode == GPIO_MODE_AF) {
        uint32_t idx   = pin >> 3U;          /* 0: AFRL (0~7), 1: AFRH (8~15) */
        uint32_t shift = (pin & 0x7U) * 4U;
        reg = port->AFR[idx];
        reg &= ~(0xFUL << shift);
        reg |=  ((uint32_t)(cfg->af & 0xFUL) << shift);
        port->AFR[idx] = reg;
    }
}

void gpio_write(gpio_reg_t *port, uint8_t pin, bool high)
{
    uint32_t p = pin & 0x0FU;
    port->BSRR = high ? (1UL << p) : (1UL << (p + 16U));
}

void gpio_toggle(gpio_reg_t *port, uint8_t pin)
{
    uint32_t mask = (1UL << (pin & 0x0FU));
    /* 현재 ODR 상태를 기준으로 BSRR에 셋 또는 리셋 기록 */
    uint32_t odr = port->ODR;
    port->BSRR = ((odr & mask) << 16U) | (~odr & mask);
}

bool gpio_read(const gpio_reg_t *port, uint8_t pin)
{
    return (port->IDR & (1UL << (pin & 0x0FU))) != 0U;
}
```

> [!NOTE]
> `gpio_toggle()`에서 `port->ODR ^= mask;` 대신 `port->BSRR = ((odr & mask) << 16U) | (~odr & mask);` 패턴을 사용한 이유는, 다른 핀들의 `ODR` 비트를 건드리지 않고 원자적으로 해당 핀만 반전시키기 위해서다(STM32 HAL의 `HAL_GPIO_TogglePin()`도 동일한 기법을 사용한다).

---

## 5.3 기계식 스위치의 바운싱(Bouncing) 현상

실제 택트 스위치나 푸시 버튼은 금속 접점이 맞닿을 때 탄성 때문에 **수 ms ~ 수십 ms 동안 여러 번 붙었다 떨어지기를 반복**한다.

```text
이상적 신호:   ────────┐               ┌────────
                       └───────────────┘
실제 버튼 신호: ────────┐┌┐┌┐           ┌┐┌┐┌────
                       └┘└┘└───────────┘└┘└┘
                       |<-- 바운싱 -->|
                         (약 5~20 ms)
```

CPU는 100MHz 이상의 속도로 동작하므로, 디바운싱 처리 없이 버튼을 읽으면 **한 번 눌렀는데 카운터가 5~15번 증가**하는 현상이 발생한다.

### 대표적인 디바운싱 기법 비교

| 기법 | 장점 | 단점 | 적합 상황 |
| :--- | :--- | :--- | :--- |
| 하드웨어 RC 필터 (+ 슈미트 트리거) | CPU 부하 0, 노이즈 내성 우수 | 부품 비용, PCB 면적 증가 | 산업용/고신뢰 제품 |
| 블로킹 지연 (`delay_ms(20)`) | 구현 매우 단순 | 지연 동안 CPU 정지, 실시간성 파괴 | 초간단 테스트 외 비권장 |
| 논블로킹 타이머/틱 샘플링 | CPU 낭비 없음, 확장성 우수 | 상태 구조체 및 1ms 틱 필요 | **실무 표준** |
| 시프트 레지스터 적분형 | 노이즈에 매우 강함, 간결 | 반응 지연이 샘플 간격 × 비트 수 | 다중 버튼 매트릭스 |

---

## 5.4 논블로킹 버튼 디바운싱 구현

### 방법 A: 상태 기반 + 시간 경과(Timestamp) 디바운서

`get_tick_ms()`처럼 1ms마다 증가하는 `SysTick` 카운터를 활용하여, 입력 값이 **연속으로 `debounce_ms`(보통 20~30ms) 이상 유지될 때만** 안정 상태로 확정한다. 눌림(`pressed_edge`)과 뗌(`released_edge`) 에지 이벤트까지 깔끔하게 생성할 수 있다.

```c
#include <stdint.h>
#include <stdbool.h>

typedef struct {
    bool     raw_last;      /* 직전 원시 샘플 값 */
    bool     stable_state;  /* 디바운싱이 완료된 안정 상태 (true = 눌림) */
    uint32_t last_change_ms;/* 원시 값이 마지막으로 바뀐 시각 */
    uint32_t debounce_ms;   /* 안정 판정 시간 (예: 25ms) */
} button_t;

typedef enum {
    BTN_EVENT_NONE = 0,
    BTN_EVENT_PRESSED,
    BTN_EVENT_RELEASED
} button_event_t;

void button_init(button_t *btn, bool initial_pressed, uint32_t now_ms, uint32_t debounce_ms)
{
    btn->raw_last       = initial_pressed;
    btn->stable_state   = initial_pressed;
    btn->last_change_ms = now_ms;
    btn->debounce_ms    = debounce_ms;
}

button_event_t button_update(button_t *btn, bool raw_pressed, uint32_t now_ms)
{
    /* 원시 상태가 변하면 타임스탬프 리셋 */
    if (raw_pressed != btn->raw_last) {
        btn->raw_last       = raw_pressed;
        btn->last_change_ms = now_ms;
    }

    /* 부호 없는 뺄셈으로 32비트 틱 오버플로(약 49.7일) 안전 처리 */
    if ((uint32_t)(now_ms - btn->last_change_ms) >= btn->debounce_ms) {
        if (raw_pressed != btn->stable_state) {
            btn->stable_state = raw_pressed;
            return btn->stable_state ? BTN_EVENT_PRESSED : BTN_EVENT_RELEASED;
        }
    }

    return BTN_EVENT_NONE;
}
```

> [!IMPORTANT]
> 시간 비교는 반드시 `if (now_ms >= target_ms)` 대신 **`if ((uint32_t)(now_ms - start_ms) >= duration)`** 형태로 작성해야 한다. `uint32_t` 밀리초 틱은 약 49.7일마다 `0xFFFFFFFF`에서 `0`으로 롤오버되는데, 모듈러 뺄셈을 사용하면 오버플로 시점에도 정확히 동작한다.

### 방법 B: 8비트 시프트 레지스터(이력 기반) 디바운서

5ms마다 버튼 상태를 한 번씩 샘플링해 8비트 시프트 레지스터에 밀어 넣는 방법이다. 8회 연속 `1`(40ms)이면 눌림, 8회 연속 `0`이면 뗌으로 판정한다.

```c
typedef struct {
    uint8_t history;
    bool    stable_pressed;
} sr_button_t;

/* 정확히 5ms 주기로 호출 */
button_event_t sr_button_poll_5ms(sr_button_t *btn, bool raw_pressed)
{
    btn->history = (uint8_t)((btn->history << 1) | (raw_pressed ? 1U : 0U));

    if (!btn->stable_pressed && (btn->history == 0xFFU)) {
        btn->stable_pressed = true;
        return BTN_EVENT_PRESSED;
    }
    if (btn->stable_pressed && (btn->history == 0x00U)) {
        btn->stable_pressed = false;
        return BTN_EVENT_RELEASED;
    }
    return BTN_EVENT_NONE;
}
```

단 몇 줄의 코드로 바운싱뿐 아니라 짧은 EMI 스파이크 노이즈까지 완벽히 걸러내며, 버튼이 16개라도 `uint16_t` 비트 병렬 연산으로 확장하기 쉽다.

---

## 5.5 응용: Active-Low 버튼으로 LED 토글 + 길게 누르기 감지

Nucleo-F4 보드의 사용자 버튼(`PC13`, Active-Low)과 LED(`PA5`)를 결합한 메인 루프 예시다.

```c
/* 가정: SysTick ISR이 1ms마다 g_ms_ticks를 증가시킴 */
extern uint32_t millis(void);

#define GPIOA ((gpio_reg_t *)0x40020000UL)
#define GPIOC ((gpio_reg_t *)0x40020800UL)
#define RCC_AHB1ENR (*(volatile uint32_t *)0x40023830UL)

int main(void)
{
    RCC_AHB1ENR |= (1UL << 0) | (1UL << 2); /* GPIOA, GPIOC 클럭 활성화 */
    (void)RCC_AHB1ENR;

    gpio_config_t led_cfg = {
        .pin   = 5,
        .mode  = GPIO_MODE_OUTPUT,
        .otype = GPIO_OTYPE_PUSHPULL,
        .speed = GPIO_SPEED_LOW,
        .pull  = GPIO_PULL_NONE,
    };
    gpio_init(GPIOA, &led_cfg);

    gpio_config_t btn_cfg = {
        .pin   = 13,
        .mode  = GPIO_MODE_INPUT,
        .otype = GPIO_OTYPE_PUSHPULL,
        .speed = GPIO_SPEED_LOW,
        .pull  = GPIO_PULL_UP, /* 보드 외부 풀업이 없는 환경 대비 */
    };
    gpio_init(GPIOC, &btn_cfg);

    button_t btn;
    uint32_t press_start_ms = 0U;
    bool long_press_handled = false;

    button_init(&btn, !gpio_read(GPIOC, 13), millis(), 25U);

    while (1) {
        uint32_t now = millis();
        bool raw_pressed = !gpio_read(GPIOC, 13); /* Active-Low 반전 */
        button_event_t ev = button_update(&btn, raw_pressed, now);

        if (ev == BTN_EVENT_PRESSED) {
            press_start_ms = now;
            long_press_handled = false;
        } else if (ev == BTN_EVENT_RELEASED) {
            if (!long_press_handled) {
                /* 짧게 누름: LED 토글 */
                gpio_toggle(GPIOA, 5);
            }
        }

        /* 1.5초 이상 길게 누름: LED 강제 OFF */
        if (btn.stable_state && !long_press_handled &&
            ((uint32_t)(now - press_start_ms) >= 1500U)) {
            long_press_handled = true;
            gpio_write(GPIOA, 5, false);
        }
    }
}
```

> [!TIP]
> 실무에서는 **길게 누름(Long Press)**과 **짧게 누름(Short Press)**을 함께 쓸 때, 버튼이 눌린 순간이 아니라 **뗀 순간(`BTN_EVENT_RELEASED`)**에 `long_press_handled`가 `false`일 경우에만 짧은 누름 동작을 수행한다. 그래야 길게 눌렀을 때 짧은 누름 이벤트가 중복 실행되지 않는다.

---

## 요약

- GPIO는 **Input / Output / Alternate Function / Analog** 네 가지 모드로 동작하며, 출력은 **Push-Pull**과 **Open-Drain**을 목적에 맞게 선택한다.
- 입력 핀이 플로팅되지 않도록 반드시 **Pull-up 또는 Pull-down** 저항을 구성하고, 미사용 핀은 전력 절감을 위해 **Analog 모드**로 설정한다.
- 출력 속도(`OSPEEDR`)는 EMI와 링잉을 줄이기 위해 필요한 최소 수준으로 설정한다.
- 구조체 기반 `gpio_config_t` 드라이버와 `BSRR` 원자적 연산을 사용하면 코드의 안전성과 이식성이 크게 향상된다.
- 기계식 버튼은 반드시 **논블로킹 디바운싱**(타임스탬프 기반 또는 시프트 레지스터 기반)을 적용하고, 시간 비교 시 부호 없는 뺄셈으로 **틱 오버플로**를 방지한다.

---

## 연습문제

1. `GPIO_OTYPE_OPENDRAIN`과 `GPIO_PULL_UP`으로 설정된 핀에 `1`과 `0`을 출력할 때 멀티미터 또는 로직 애널라이저로 측정되는 전압 파형이 Push-Pull과 어떻게 다른지 설명하라.
2. `sr_button_poll_5ms()` 함수를 확장하여, **버튼을 눌렀다 떼기 전까지 연속으로 두 번 누르는 더블 클릭(Double Click)** 이벤트를 검출하는 상태 기계를 설계하라.
3. `gpio_toggle()` 함수에서 `BSRR`을 사용하는 코드(`((odr & mask) << 16U) | (~odr & mask)`)를 `pin = 5`, `odr = 0x0020` 및 `odr = 0x0000` 두 경우로 손으로 계산하여 정확성을 검증하라.
4. `button_update()`의 `now_ms`가 `0xFFFFFFF0U`에서 `0x00000010U`로 오버플로되는 경계 조건을 단위 테스트(호스트 PC GCC)로 작성해 검증하라.

---

[◀ 이전: 4장. 레지스터 제어와 `volatile`, 비트 연산](ch04-레지스터제어와volatile_비트연산.md) | [📖 목차](00-목차.md) | [다음: 6장. 클럭 트리와 타이머, PWM 제어 ▶](ch06-클럭트리와타이머_PWM제어.md)
