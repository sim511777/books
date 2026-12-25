# 10장. ADC와 DAC 아날로그 신호 처리

[◀ 이전: I2C와 SPI 통신 — 센서 연동](ch09-I2C와SPI통신_센서연동.md) | [📖 목차](00-목차.md) | [다음: DMA와 저전력 모드 설계 ▶](ch11-DMA와저전력모드설계.md)

---

온도(NTC 서미스터), 배터리 전압, 조도, 전류 션트 저항, 마이크 신호는 모두 연속적인 **아날로그 전압**입니다. MCU가 이를 숫자로 읽는 장치가 **ADC(Analog-to-Digital Converter)**이고, 반대로 숫자를 아날로그 전압으로 내보내는 장치가 **DAC(Digital-to-Analog Converter)**입니다.

이 장에서는 STM32 내장 **SAR(Successive Approximation Register) ADC**의 동작 원리와 정확도를 좌우하는 샘플링 시간·소스 임피던스·기준 전압(`VREFINT`) 보정, **오버샘플링(Oversampling)으로 유효 분해능을 높이는 기법**, 그리고 타이머 트리거 기반 **DAC 파형 출력**을 실전 C 코드로 다룹니다.

---

## 10.1 SAR ADC 동작 원리와 양자화

대부분의 ARM Cortex-M MCU는 **12비트 SAR ADC**를 내장합니다. 12비트는 `0` ~ `4095`($2^{12}-1$)의 정수 코드로 표현됩니다.

$$\text{LSB} = \frac{V_{\text{REF+}}}{2^{12}} = \frac{3.3\text{ V}}{4096} \approx 0.806\text{ mV}$$

$$V_{\text{in}} = \frac{\text{ADC\_CODE}}{4095} \times V_{\text{REF+}}$$

### 변환 단계: 샘플링과 홀드(S&H)

SAR ADC는 한 번 변환할 때 두 단계를 거칩니다.

1. **샘플링(Sampling)**: 내부 스위치($R_{\text{ADC}}$)가 닫혀 내부 샘플 커패시터($C_{\text{ADC}}$, STM32F4 기준 약 4~8 pF)를 입력 전압으로 충전합니다.
2. **변환(Conversion)**: 스위치가 열리고 이진 탐색(Successive Approximation)으로 12비트를 결정합니다. 12비트 기준 **12 ADC 클럭**이 걸립니다.

따라서 총 변환 시간은 다음과 같습니다.

$$t_{\text{conv}} = t_{\text{sampling}} + 12 \times T_{\text{ADCCLK}}$$

예를 들어 `ADCCLK = 21 MHz`, `SMP = 84 cycles`일 때:

$$t_{\text{conv}} = \frac{84 + 12}{21\text{ MHz}} \approx 4.57\text{ }\mu\text{s} \quad (\approx 218.8\text{ kSPS})$$

### 소스 임피던스와 샘플링 시간의 함정

배터리 전압을 측정하려고 **100 kΩ / 100 kΩ 분압 저항**을 달았다고 가정해 봅시다. 테브난 등가 출력 임피던스($R_{\text{AIN}}$)는 **50 kΩ**입니다. 샘플링 시간을 최소값(예: 3사이클)으로 두면 $C_{\text{ADC}}$가 1/2 LSB 이내로 충전되기도 전에 스위치가 열려 값이 크게 흔들리거나 실제보다 낮게 측정됩니다.

**해결책**:
- 샘플링 시간(`SMPR`)을 충분히 길게 늘립니다(예: `144` 또는 `480` 사이클).
- 입력 핀에 **10 nF ~ 100 nF 바이패스 커패시터**를 병렬로 추가해 순간 충전 전류를 공급합니다(정적/저속 신호).
- 고속 신호라면 레일-투-레일 **Op-Amp 전압 팔로워(버퍼)**를 앞에 둡니다.

---

## 10.2 ADC 초기화 및 `VREFINT` 기반 정밀 전압 측정

배터리 구동 보드에서는 `VDD`(= `VDDA` = `VREF+`)가 항상 3.300 V로 고정되지 않고 3.4 V에서 2.8 V까지 떨어집니다. 이때 고정 상수 `3.3f`로 계산하면 **최대 15% 이상의 오차**가 생깁니다.

STM32 내부에는 전원 전압과 무관하게 일정한 **내부 기준 전압(`VREFINT`, STM32F4 typ 1.21 V)** 채널이 들어 있습니다. 매 측정 주기(또는 주기적으로) `VREFINT` 채널을 같이 읽어 실제 `VDDA`를 역산하면 오차를 크게 줄일 수 있습니다.

> [!NOTE]
> 일부 STM32 제품군은 공장에서 `VDDA = 3.3 V`에서 측정한 `VREFINT_CAL` 보정값을 ROM에 저장해 둡니다. 이를 사용하면 온도·개체 편차까지 보정할 수 있습니다.

### STM32F4 ADC1 단일 변환 및 `VREFINT` 보정 코드

```c
#include "stm32f4xx.h"
#include <stdint.h>

/* STM32F411/F407 기준 typ 1.21V (1210 mV) */
#define VREFINT_TYP_MV   1210U

void adc1_init(void)
{
    /* 1. 클럭 활성화: GPIOA(AHB1), ADC1(APB2) */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    RCC->APB2ENR |= RCC_APB2ENR_ADC1EN;

    /* 2. PA0(ADC1_IN0)을 Analog 모드(MODER = 11), 풀업/풀다운 없음 */
    GPIOA->MODER |=  (3U << (0U * 2U));
    GPIOA->PUPDR &= ~(3U << (0U * 2U));

    /* 3. ADC 프리스케일러: PCLK2 / 4 (예: 84 MHz / 4 = 21 MHz, F4 최대 36 MHz) */
    ADC->CCR &= ~ADC_CCR_ADCPRE;
    ADC->CCR |=  ADC_CCR_ADCPRE_0; /* 01 = PCLK2 / 4 */

    /* 4. 내부 VREFINT 및 온도 센서 채널 활성화 */
    ADC->CCR |= ADC_CCR_TSVREFE;

    /* 5. 샘플링 시간: 채널 0, 채널 17(VREFINT) 모두 480 cycles (고임피던스 안전) */
    ADC1->SMPR2 &= ~(7U << (0U * 3U));
    ADC1->SMPR2 |=  (7U << (0U * 3U)); /* 111 = 480 cycles */

    ADC1->SMPR1 &= ~(7U << ((17U - 10U) * 3U));
    ADC1->SMPR1 |=  (7U << ((17U - 10U) * 3U)); /* 480 cycles */

    /* 6. 12비트, 단일 변환 모드, ADC ON */
    ADC1->CR1 = 0U;
    ADC1->CR2 = ADC_CR2_ADON;

    /* VREFINT 안정화 대기 (~10 us) */
    for (volatile int i = 0; i < 1000; i++) {
        __NOP();
    }
}

uint16_t adc1_read_channel(uint8_t ch)
{
    /* 정규 시퀀스 길이 = 1, 첫 번째 채널 = ch */
    ADC1->SQR1 = 0U;
    ADC1->SQR3 = (uint32_t)(ch & 0x1FU);

    /* 소프트웨어 변환 시작 */
    ADC1->CR2 |= ADC_CR2_SWSTART;
    while ((ADC1->SR & ADC_SR_EOC) == 0U) {}
    return (uint16_t)ADC1->DR;
}

uint32_t adc1_measure_vdda_mv(void)
{
    uint16_t raw_vref = adc1_read_channel(17U); /* CH17 = VREFINT */
    if (raw_vref == 0U) {
        return 3300U;
    }
    return ((uint32_t)VREFINT_TYP_MV * 4095U) / (uint32_t)raw_vref;
}

uint32_t adc1_read_voltage_mv(uint8_t ch, uint32_t vdda_mv)
{
    uint16_t raw = adc1_read_channel(ch);
    return ((uint32_t)raw * vdda_mv) / 4095U;
}
```

---

## 10.3 오버샘플링과 데시메이션 (유효 분해능 확장)

외부 16비트 ADC 없이도 백색 노이즈가 조금 섞여 있는 신호를 반복 측정해 평균/누적하면 **유효 분해능(ENOB)**을 높일 수 있습니다.

추가하고 싶은 비트 수를 $n$이라 할 때, 필요한 샘플 수 $N$은 다음과 같습니다.

$$N = 4^n, \qquad \text{Result} = \left(\sum_{i=0}^{N-1} x_i\right) \gg n$$

| 목표 분해능 | 추가 비트($n$) | 필요 샘플 수($4^n$) | 우측 시프트 | 최대 출력 값 |
| :---: | :---: | :---: | :---: | :---: |
| 12비트(기본) | 0 | 1 | 0 | 4,095 |
| **13비트** | 1 | 4 | `>> 1` | 8,190 |
| **14비트** | 2 | 16 | `>> 2` | 16,380 |
| **15비트** | 3 | 64 | `>> 3` | 32,760 |
| **16비트** | 4 | 256 | `>> 4` | 65,520 |

```c
/* 12비트 ADC -> 16배 오버샘플링 -> 14비트 결과 (0 ~ 16380) */
uint16_t adc1_read_oversampled_14bit(uint8_t ch)
{
    uint32_t sum = 0U;
    for (uint32_t i = 0U; i < 16U; i++) {
        sum += adc1_read_channel(ch);
    }
    return (uint16_t)(sum >> 2); /* 반올림이 필요하면 (sum + 2U) >> 2 */
}
```

> [!TIP]
> **오버샘플링이 작동하는 조건**: 입력 신호에 최소 1~2 LSB 수준의 **무작위 노이즈(디더, Dither)**가 있어야 합니다. 완전히 조용한 신호를 16번 더해도 똑같은 정수값만 반복되어 분해능이 늘어나지 않습니다.

---

## 10.4 간단한 이동 평균과 IIR 저역통과 필터

센서 노이즈를 줄이기 위해 MCU에서 가장 가볍게 쓰는 두 가지 디지털 필터입니다.

### 1. 이동 평균(Moving Average) — 최근 $2^N$ 샘플 평균

```c
#define MA_SHIFT   3U
#define MA_SIZE    (1U << MA_SHIFT) /* 8 샘플 */

typedef struct {
    uint16_t buf[MA_SIZE];
    uint32_t sum;
    uint8_t  idx;
} ma_filter_t;

uint16_t ma_update(ma_filter_t *f, uint16_t sample)
{
    f->sum -= f->buf[f->idx];
    f->buf[f->idx] = sample;
    f->sum += sample;
    f->idx = (uint8_t)((f->idx + 1U) & (MA_SIZE - 1U));
    return (uint16_t)(f->sum >> MA_SHIFT);
}
```

### 2. 정수형 1차 IIR(EMA) 필터 — 메모리 1워드

$$y[n] = y[n-1] + \alpha (x[n] - y[n-1])$$

$\alpha = 1/8$로 두면 나눗셈 없이 비트 시프트만으로 구현할 수 있습니다.

```c
typedef struct {
    int32_t acc; /* Q3 고정소수점 누적값 */
} ema_filter_t;

int16_t ema_update(ema_filter_t *f, int16_t x)
{
    /* alpha = 1/8 */
    f->acc += ((int32_t)x - (f->acc >> 3));
    return (int16_t)(f->acc >> 3);
}
```

---

## 10.5 DAC와 타이머 트리거 사인파 출력

DAC는 숫자를 아날로그 전압으로 바꿉니다. CPU가 루프 안에서 매번 `DAC->DHR12R1`에 값을 쓰면 지터(시간 오차)가 생겨 파형이 찌그러집니다. 실무에서는 **타이머 `TRGO` 이벤트 → DAC 변환(또는 DMA 전송)**으로 CPU 개입 없이 일정한 주파수의 파형을 생성합니다.

> [!NOTE]
> STM32F407 등에는 12비트 DAC가 2채널(`PA4`, `PA5`) 내장되어 있지만, STM32F411 같은 일부 라인업에는 DAC가 없으므로 PWM + RC 저역통과 필터를 대신 사용합니다.

```c
#include "stm32f4xx.h"
#include <stdint.h>

/* 32샘플 12비트 사인파 룩업 테이블 (0 ~ 4095, 중심 2048) */
static const uint16_t sine_lut[32] = {
    2048, 2447, 2831, 3185, 3495, 3750, 3939, 4056,
    4095, 4056, 3939, 3750, 3495, 3185, 2831, 2447,
    2048, 1648, 1264,  910,  600,  345,  156,   39,
       0,   39,  156,  345,  600,  910, 1264, 1648
};

void dac1_init(void)
{
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    RCC->APB1ENR |= RCC_APB1ENR_DACEN;

    /* PA4(DAC_OUT1) Analog 모드 */
    GPIOA->MODER |=  (3U << (4U * 2U));
    GPIOA->PUPDR &= ~(3U << (4U * 2U));

    /* 출력 버퍼 활성화(BOFF1=0), 채널 1 활성화 */
    DAC->CR = DAC_CR_EN1;
}

static inline void dac1_set_raw(uint16_t val)
{
    DAC->DHR12R1 = (val & 0x0FFFU);
}

/* 타이머 인터럽트 등에서 주기적으로 호출하여 사인파 생성 */
void dac1_sine_step(void)
{
    static uint8_t idx = 0U;
    dac1_set_raw(sine_lut[idx]);
    idx = (uint8_t)((idx + 1U) & 31U);
}
```

출력 주파수는 $f_{\text{out}} = f_{\text{TIM\_TRGO}} / 32$입니다. 예를 들어 타이머가 **32 kHz**로 `TRGO`(또는 인터럽트)를 발생시키면 **1 kHz** 사인파가 출력됩니다.

---

## 요약

- 12비트 SAR ADC의 총 변환 시간은 $t_{\text{sampling}} + 12 \cdot T_{\text{ADCCLK}}$이며, 고임피던스 입력에서는 샘플링 시간을 충분히 늘려야 합니다.
- `VDDA` 변동 오차를 없애려면 내부 기준 전압(`VREFINT`) 채널로 실제 `VDDA`를 역산해 보정합니다.
- $4^n$회 오버샘플링 후 `>> n` 시프트하면 유효 분해능을 $n$비트 확장할 수 있습니다.
- 정수형 이동 평균/EMA 필터와 타이머 트리거 DAC를 결합하면 CPU 부하를 낮추면서도 깨끗한 아날로그 입출력이 가능합니다.

## 연습문제

1. NTC 서미스터(10 kΩ, B=3950)와 10 kΩ 풀업 저항이 `VDDA`와 `GND` 사이에 분압되어 있을 때, `ADC_CODE`로부터 저항값 $R_{\text{NTC}}$를 구하는 식이 **`VDDA` 변화와 무관하게 상쇄되는 이유**를 수식으로 설명해 보세요.
2. 위 `adc1_init()` 코드를 수정하여 `PA0`(IN0), `PA1`(IN1), `VREFINT`(IN17) 세 채널을 연속 스캔(Scan Mode)으로 변환하는 설정 레지스터를 설계해 보세요.
3. 12비트 ADC로 16비트 수준의 값(0 ~ 65,520)을 얻기 위한 오버샘플링 함수를 작성하고, `sum` 변수에 `uint16_t` 대신 `uint32_t`를 써야 하는 이유를 계산으로 확인해 보세요.
4. `dac1_sine_step()` 대신 `DMA1_Stream5`를 연동해 CPU 개입 없이 1 kHz 사인파를 출력하기 위한 DMA 방향(`DIR`), 메모리 증가(`MINC`), 순환 모드(`CIRC`) 설정값을 정리해 보세요.

---

[◀ 이전: I2C와 SPI 통신 — 센서 연동](ch09-I2C와SPI통신_센서연동.md) | [📖 목차](00-목차.md) | [다음: DMA와 저전력 모드 설계 ▶](ch11-DMA와저전력모드설계.md)
