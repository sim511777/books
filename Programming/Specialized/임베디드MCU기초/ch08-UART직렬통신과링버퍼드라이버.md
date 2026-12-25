# 8장. UART 직렬 통신과 링 버퍼 드라이버

[◀ 이전: 인터럽트와 NVIC 우선순위 설계](ch07-인터럽트와NVIC우선순위설계.md) | [📖 목차](00-목차.md) | [다음: I2C와 SPI 통신 — 센서 연동 ▶](ch09-I2C와SPI통신_센서연동.md)

---

MCU가 외부 세계와 가장 먼저 대화하는 수단은 대부분 **UART(Universal Asynchronous Receiver/Transmitter)**입니다. 부팅 로그를 PC 터미널로 출력하고, 명령을 받아 동작을 제어하며, GNSS 모듈·블루투스·셀룰러 모뎀과 통신할 때도 UART가 핵심 역할을 합니다.

이 장에서는 UART 프레임 구조와 보레이트(baud rate) 계산부터 출발해, 폴링 방식의 한계를 짚고, 실무에서 바로 사용할 수 있는 **인터럽트 기반 Lock-Free SPSC 링 버퍼 드라이버**를 STM32(ARM Cortex-M4) C 코드로 직접 구현합니다.

---

## 8.1 UART 통신 원리와 프레임 구조

UART는 **비동기(Asynchronous)** 직렬 통신입니다. 별도의 클럭 선(SCK)이 없으므로 송신기(TX)와 수신기(RX)가 사전에 약속한 전송 속도(**보레이트**)로 각 비트의 폭을 맞춥니다.

### 물리 신호와 프레임 구성

기본적으로 유휴(Idle) 상태에서 신호선은 **High(1)**를 유지합니다. 데이터 전송은 **Start 비트(Low, 0)**로 시작해 데이터 비트(LSB First), 선택적 패리티(Parity) 비트, **Stop 비트(High, 1)** 순으로 끝납니다. 가장 흔한 설정은 **8N1**(데이터 8비트, 패리티 없음, Stop 1비트)입니다.

```text
Idle   Start  b0  b1  b2  b3  b4  b5  b6  b7  Stop  Idle
─────┐      ┌───┐   ┌───┐       ┌───┐       ┌───────────
     └──────┘   └───┘   └───────┘   └───────┘
     |  1T  |1T |1T |1T |  1T   |1T |  1T   |  1T |
     |<--------- 1 프레임 = 10비트 (8N1) --------->|
```

8N1에서는 1바이트(8비트)를 보내기 위해 총 **10비트**가 소모됩니다. 따라서 보레이트가 `115,200 bps`일 때 이론상 최대 바이트 처리량은 다음과 같습니다.

$$\text{Max Throughput} = \frac{115200}{10} = 11520\text{ B/s} \approx 11.25\text{ KiB/s}$$

1바이트 수신 간격은 약 **86.8 µs**입니다. 메인 루프가 100 µs 이상 다른 일에 매달려 있다면 폴링 방식으로는 곧바로 데이터를 놓치게 됩니다.

### UART와 RS-232/RS-485, TTL 레벨의 차이

| 규격 | 논리 1 | 논리 0 | 신호 방식 | 최대 거리 | 주 용도 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TTL UART (MCU 핀)** | 3.3 V (또는 5 V) | 0 V | 단일 종단 | 수십 cm | PCB 내부, USB-UART 브리지 |
| **RS-232** | -3 V ~ -15 V | +3 V ~ +15 V | 단일 종단 | ~15 m | 구형 산업장비, 콘솔 |
| **RS-485** | 차동(A-B < -200 mV) | 차동(A-B > +200 mV) | 차동(Half/Full) | ~1,200 m | 공장 자동화, Modbus RTU |

> [!WARNING]
> MCU의 UART 핀(3.3 V TTL)을 PC 시리얼 포트(RS-232, ±12 V)에 직결하면 MCU가 즉시 손상됩니다. 반드시 USB-to-TTL 어댑터(CP2102, FT232R, CH340 등)나 레벨 트랜시버(MAX3232, MAX485)를 거쳐야 합니다.

---

## 8.2 보레이트 계산과 오차 허용 범위

STM32F4의 `USART2`는 보통 **APB1 버스**에 연결됩니다(예: SYSCLK 84 MHz, APB1 = 42 MHz). `OVER8 = 0`(16배 오버샘플링)일 때 `BRR` 레지스터에 넣는 분주비 `USARTDIV`는 다음과 같습니다.

$$\text{USARTDIV} = \frac{f_{CK}}{16 \times \text{Baud}}$$

예를 들어 $f_{CK} = 42\text{ MHz}$, $\text{Baud} = 115200$이면:

$$\text{USARTDIV} = \frac{42000000}{16 \times 115200} = 22.786458...$$

- **Mantissa(정수부)**: `22` (`0x16`)
- **Fraction(소수부, 1/16 단위)**: `0.786458 × 16 = 12.583...` → 반올림하여 `13` (`0x0D`)
- 따라서 `BRR = (22 << 4) | 13 = 0x016D`
- 실제 보레이트: $42000000 / (16 \times (22 + 13/16)) = 115147.3\text{ bps}$ (오차 약 `-0.046%`)

### 허용 가능한 보레이트 오차

8N1 프레임에서 수신기는 Start 비트 하강 에지를 감지한 뒤 각 비트의 **정중앙(8번째/16 오버샘플)**을 샘플링합니다. 10번째 비트(Stop)가 끝날 때까지 누적 시간 오차가 **±0.5비트 미만**이어야 하므로, 이론상 송수신기 합산 오차는 약 ±5% 이내, 실무에서는 **개별 장비 기준 ±1.5~2% 이내**를 권장합니다.

> [!TIP]
> 내부 RC 오실레이터(HSI)는 온도·전압에 따라 ±1~2% 이상 흔들릴 수 있습니다. 고속 UART(921600 bps 등)나 넓은 온도 범위에서 동작하는 양산 제품은 외부 크리스털(HSE)을 사용하는 것이 안전합니다.

---

## 8.3 에러 플래그와 STM32 레지스터 구조

STM32F4 `USART_SR`(상태 레지스터)의 주요 플래그와 의미는 다음과 같습니다.

| 비트 | 이름 | 의미 | 클리어 방법(STM32F4) |
| :--- | :--- | :--- | :--- |
| 7 | `TXE` | 송신 데이터 레지스터(TDR)가 비어 있음 | `DR`에 다음 바이트 쓰기 |
| 6 | `TC` | 시프트 레지스터까지 포함해 전송 완료 | `SR` 읽기 후 `DR` 쓰기 (또는 0 쓰기) |
| 5 | `RXNE` | 수신 데이터 레지스터(RDR)에 새 바이트 도착 | `DR` 읽기 |
| 4 | `IDLE` | 수신 후 1프레임 시간 동안 라인 유휴 유지 | `SR` 읽기 후 `DR` 읽기 |
| 3 | `ORE` | **Overrun Error**: 이전 바이트를 안 읽었는데 새 바이트 도착 | `SR` 읽기 후 `DR` 읽기 |
| 2 | `NE` | Noise Error: 샘플링 중 노이즈 감지 | `SR` 읽기 후 `DR` 읽기 |
| 1 | `FE` | **Framing Error**: Stop 비트가 High가 아님(보레이트 불일치 등) | `SR` 읽기 후 `DR` 읽기 |
| 0 | `PE` | Parity Error: 패리티 불일치 | `SR` 읽기 후 `DR` 읽기 |

> [!NOTE]
> **STM32 세대별 레지스터 차이**: STM32F1/F2/F4 계열은 `SR`/`DR`을 사용하며 에러 플래그를 **`SR` 읽기 → `DR` 읽기** 시퀀스로 지웁니다. 반면 최신 STM32F0/F3/F7/G4/H7/L4 계열은 `ISR`/`RDR`/`TDR`로 송수신 레지스터가 분리되어 있고, 에러 플래그는 `ICR` 레지스터에 1을 써서 명확히 클리어합니다.

특히 **`ORE`(Overrun Error)**는 반드시 처리해야 합니다. `RXNEIE`만 켠 상태에서 `ORE`가 발생하면 ISR이 계속 재진입하거나 이후 수신이 멈추는 것처럼 보이는 치명적 버그를 유발할 수 있습니다.

---

## 8.4 Lock-Free SPSC 링 버퍼 설계

UART 송수신을 ISR로 처리할 때, 메인 루프(Task)와 ISR 사이에는 **생산자-소비자(Producer-Consumer)** 관계가 성립합니다.

- **RX 경로**: ISR이 **생산자**(push), 메인 루프가 **소비자**(pop)
- **TX 경로**: 메인 루프가 **생산자**(push), ISR이 **소비자**(pop)

각 버퍼가 **단일 생산자 · 단일 소비자(SPSC, Single-Producer Single-Consumer)**이고, 버퍼 크기를 **2의 거듭제곱($2^N$)**으로 잡으면 인터럽트 비활성화(임계 구역) 없이도 안전한 **Lock-Free 링 버퍼**를 만들 수 있습니다.

### 왜 `head`와 `tail`이 충돌하지 않는가?

1. **생산자**는 `head`만 수정하고 `tail`은 읽기만 합니다.
2. **소비자**는 `tail`만 수정하고 `head`는 읽기만 합니다.
3. ARM Cortex-M4에서 `uint32_t` 정렬된 단일 읽기/쓰기는 **원자적(Atomic)**입니다.
4. 나머지 연산(`% size`) 대신 비트 마스크(`& (size - 1)`)를 사용해 ISR 오버헤드를 줄이고, **`head`와 `tail`을 감싸지 않는 단조 증가 인덱스**로 두면 전체 버퍼 `size`칸을 100% 활용할 수 있습니다(비어 있음: `head == tail`, 가득 참: `(head - tail) == size`).

### 링 버퍼 헤더 (`ring_buffer.h`)

```c
#ifndef RING_BUFFER_H
#define RING_BUFFER_H

#include <stdint.h>
#include <stddef.h>
#include <stdbool.h>

typedef struct {
    uint8_t *buf;
    uint32_t size;          /* 반드시 2의 거듭제곱 */
    uint32_t mask;          /* size - 1 */
    volatile uint32_t head; /* 생산자만 갱신 */
    volatile uint32_t tail; /* 소비자만 갱신 */
} spsc_rb_t;

static inline bool rb_init(spsc_rb_t *rb, uint8_t *storage, uint32_t size)
{
    /* 2의 거듭제곱 검증: size != 0 && (size & (size - 1)) == 0 */
    if (rb == NULL || storage == NULL || size == 0U || (size & (size - 1U)) != 0U) {
        return false;
    }
    rb->buf  = storage;
    rb->size = size;
    rb->mask = size - 1U;
    rb->head = 0U;
    rb->tail = 0U;
    return true;
}

static inline uint32_t rb_count(const spsc_rb_t *rb)
{
    return (uint32_t)(rb->head - rb->tail);
}

static inline uint32_t rb_free(const spsc_rb_t *rb)
{
    return rb->size - rb_count(rb);
}

static inline bool rb_is_empty(const spsc_rb_t *rb)
{
    return rb->head == rb->tail;
}

static inline bool rb_is_full(const spsc_rb_t *rb)
{
    return (uint32_t)(rb->head - rb->tail) == rb->size;
}

static inline bool rb_push(spsc_rb_t *rb, uint8_t byte)
{
    uint32_t head = rb->head;
    if ((uint32_t)(head - rb->tail) >= rb->size) {
        return false; /* 버퍼 가득 참 */
    }
    rb->buf[head & rb->mask] = byte;
    /* 컴파일러/CPU 재정렬 방지: 데이터 기록 완료 후 head 공개 */
    __asm volatile("" ::: "memory");
    rb->head = head + 1U;
    return true;
}

static inline bool rb_pop(spsc_rb_t *rb, uint8_t *out)
{
    uint32_t tail = rb->tail;
    if (rb->head == tail) {
        return false; /* 버퍼 비어 있음 */
    }
    *out = rb->buf[tail & rb->mask];
    __asm volatile("" ::: "memory");
    rb->tail = tail + 1U;
    return true;
}

#endif /* RING_BUFFER_H */
```

> [!IMPORTANT]
> Cortex-M4는 순서가 엄격한 싱글 코어라 컴파일러 메모리 배리어(`__asm volatile("" ::: "memory");`)로도 충분한 경우가 많지만, Cortex-M7(DCache·쓰기 버퍼)이나 멀티코어 MCU(RP2040, ESP32, STM32H7 등)에서는 `__DMB()`(Data Memory Barrier) 명령어를 사용해야 `buf` 쓰기가 `head` 갱신보다 먼저 외부에 보이도록 보장할 수 있습니다.

---

## 8.5 STM32F4 인터럽트 기반 UART 드라이버 구현

이제 `USART2`(PA2=TX, PA3=RX, AF7)를 기준으로 완전한 논블로킹 드라이버를 구현합니다. 핵심 포인트는 다음과 같습니다.

1. **RX**: 항상 `RXNEIE = 1`로 켜두고, 바이트가 도착하면 ISR이 `rx_rb`에 밀어 넣습니다.
2. **TX**: `tx_rb`에 데이터를 넣은 뒤 **`TXEIE = 1`**만 켭니다. 송신 버퍼가 비면 ISR이 **즉시 `TXEIE = 0`**으로 끄지 않으면 무한 인터럽트 폭주가 발생합니다!
3. **에러 카운터**: `ORE`/`FE`/`NE`가 발생하면 플래그를 클리어하고 통계 카운터를 증가시켜 디버깅 때 상태를 확인할 수 있게 합니다.

### 드라이버 구현 (`uart2_drv.c`)

```c
#include "stm32f4xx.h"
#include "ring_buffer.h"
#include <stdint.h>
#include <stddef.h>
#include <stdbool.h>

#define UART2_RX_BUF_SIZE  256U
#define UART2_TX_BUF_SIZE  512U

static uint8_t rx_storage[UART2_RX_BUF_SIZE];
static uint8_t tx_storage[UART2_TX_BUF_SIZE];
static spsc_rb_t rx_rb;
static spsc_rb_t tx_rb;

typedef struct {
    volatile uint32_t rx_overrun_cnt;
    volatile uint32_t rx_frame_err_cnt;
    volatile uint32_t rx_noise_err_cnt;
    volatile uint32_t rx_buf_drop_cnt;
} uart_stats_t;

static uart_stats_t g_stats;

static uint32_t uart_calc_brr(uint32_t pclk_hz, uint32_t baud)
{
    /* OVER8 = 0: 반올림을 포함한 정수 연산 (부동소수점 미사용) */
    uint32_t usartdiv_x16 = (pclk_hz + (baud / 2U)) / baud;
    return usartdiv_x16; /* [15:4] Mantissa, [3:0] Fraction과 동일 */
}

void uart2_init(uint32_t apb1_clk_hz, uint32_t baud)
{
    rb_init(&rx_rb, rx_storage, UART2_RX_BUF_SIZE);
    rb_init(&tx_rb, tx_storage, UART2_TX_BUF_SIZE);

    /* 1. 클럭 활성화: GPIOA(AHB1), USART2(APB1) */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    RCC->APB1ENR |= RCC_APB1ENR_USART2EN;

    /* 2. PA2(TX), PA3(RX) -> Alternate Function(AF7) */
    GPIOA->MODER &= ~((3U << (2U * 2U)) | (3U << (3U * 2U)));
    GPIOA->MODER |=  ((2U << (2U * 2U)) | (2U << (3U * 2U)));

    GPIOA->OSPEEDR |= ((3U << (2U * 2U)) | (3U << (3U * 2U))); /* Very High */
    GPIOA->PUPDR   &= ~((3U << (2U * 2U)) | (3U << (3U * 2U)));
    GPIOA->PUPDR   |=  (1U << (3U * 2U)); /* RX(PA3) 풀업: 플로팅 노이즈 방지 */

    GPIOA->AFR[0] &= ~((0xFU << (2U * 4U)) | (0xFU << (3U * 4U)));
    GPIOA->AFR[0] |=  ((7U   << (2U * 4U)) | (7U   << (3U * 4U)));

    /* 3. USART2 비활성화 후 설정 */
    USART2->CR1 = 0U;
    USART2->CR2 = 0U;
    USART2->CR3 = 0U;
    USART2->BRR = uart_calc_brr(apb1_clk_hz, baud);

    /* 4. TX/RX/RXNEIE 및 USART 활성화 */
    USART2->CR1 = USART_CR1_TE | USART_CR1_RE | USART_CR1_RXNEIE | USART_CR1_UE;

    /* 5. NVIC 등록 (우선순위 5: SysTick보다 낮거나 적절히 배치) */
    NVIC_SetPriority(USART2_IRQn, 5U);
    NVIC_EnableIRQ(USART2_IRQn);
}

size_t uart2_write(const uint8_t *data, size_t len)
{
    size_t written = 0U;
    while (written < len) {
        if (!rb_push(&tx_rb, data[written])) {
            break; /* TX 버퍼 가득 참 (논블로킹) */
        }
        written++;
    }
    if (written > 0U) {
        /* 송신 인터럽트 활성화: ISR이 TXE가 될 때마다 꺼내서 전송 */
        USART2->CR1 |= USART_CR1_TXEIE;
    }
    return written;
}

size_t uart2_read(uint8_t *out, size_t max_len)
{
    size_t count = 0U;
    while (count < max_len) {
        if (!rb_pop(&rx_rb, &out[count])) {
            break;
        }
        count++;
    }
    return count;
}

bool uart2_read_line(char *out, size_t max_len)
{
    /* 예제를 단순화한 폴링형 줄 단위 읽기 (메인 루프에서 주기 호출) */
    static size_t pos = 0U;
    uint8_t ch;
    while (rb_pop(&rx_rb, &ch)) {
        if (ch == '\r') {
            continue;
        }
        if (ch == '\n') {
            out[pos] = '\0';
            pos = 0U;
            return true;
        }
        if (pos + 1U < max_len) {
            out[pos++] = (char)ch;
        }
    }
    return false;
}

void USART2_IRQHandler(void)
{
    uint32_t sr = USART2->SR;

    /* 수신 또는 에러 플래그 처리 (SR 읽기 후 DR 읽기로 에러 클리어) */
    if ((sr & (USART_SR_RXNE | USART_SR_ORE | USART_SR_NE | USART_SR_FE)) != 0U) {
        uint8_t byte = (uint8_t)(USART2->DR & 0xFFU);

        if (sr & USART_SR_ORE) {
            g_stats.rx_overrun_cnt++;
        }
        if (sr & USART_SR_FE) {
            g_stats.rx_frame_err_cnt++;
        }
        if (sr & USART_SR_NE) {
            g_stats.rx_noise_err_cnt++;
        }

        if ((sr & USART_SR_RXNE) != 0U) {
            if (!rb_push(&rx_rb, byte)) {
                g_stats.rx_buf_drop_cnt++;
            }
        }
    }

    /* 송신 처리: TXEIE가 켜져 있고 TXE가 1일 때만 실행 */
    if (((USART2->CR1 & USART_CR1_TXEIE) != 0U) && ((sr & USART_SR_TXE) != 0U)) {
        uint8_t next;
        if (rb_pop(&tx_rb, &next)) {
            USART2->DR = next;
        } else {
            /* 보낼 데이터가 없으면 반드시 TXEIE 끄기 */
            USART2->CR1 &= ~USART_CR1_TXEIE;
        }
    }
}
```

### `printf` 리타겟팅(`_write`) 연동

GCC(`newlib-nano`) 환경에서는 `_write` 시스템 콜만 구현하면 표준 `printf()`를 논블로킹 링 버퍼 위로 바로 보낼 수 있습니다.

```c
int _write(int file, char *ptr, int len)
{
    (void)file;
    if (len <= 0) {
        return 0;
    }
    return (int)uart2_write((const uint8_t *)ptr, (size_t)len);
}
```

> [!WARNING]
> **ISR 안에서 `printf` 호출 금지**: `uart2_write`가 SPSC 링 버퍼를 쓰므로, 메인 루프와 ISR이 **동시에** `printf()`를 호출하면 생산자가 둘(MPSC)이 되어 버퍼가 깨집니다. 로깅은 반드시 메인 루프/전용 로깅 태스크에서만 수행하세요.

---

## 8.6 자주 겪는 실수와 디버깅 체크리스트

1. **RX 핀 플로팅**: 보드에서 외부 케이블을 뽑으면 RX 핀이 허공에 떠서 노이즈가 `0x00`, `0xFF`로 끝없이 들어옵니다. 내부 풀업(`PUPDR = 01`)을 켜두세요.
2. **가변 길이 패킷 경계 처리**: UART는 바이트 스트림일 뿐 메시지 경계가 없습니다. `\n` 구분자, 길이 헤더 + CRC16 프레임, 또는 **IDLE 라인 인터럽트 + DMA**(11장 참조)를 결합해 프레임을 끊어야 합니다.
3. **종료 전 `TC` 확인 누락**: 데이터를 `uart2_write()`로 넣자마자 저전력 모드(Stop/Standby)로 들어가거나 RS-485 DE 핀을 Low로 내리면 마지막 바이트가 잘립니다. 이때는 반드시 `TXE`가 아니라 **`TC`(Transmission Complete)** 비트가 1이 될 때까지 기다려야 합니다.
4. **터미널 출력 깨짐**: 보레이트 불일치, 8N1 설정 불일치, 혹은 `SystemCoreClock`과 실제 `apb1_clk_hz` 전달값이 다른 경우가 90%입니다.

### 정상 동작 확인용 터미널 출력 예시

```text
$ picocom -b 115200 /dev/ttyACM0
picocom v3.1
port is        : /dev/ttyACM0
baudrate       : 115200
databits       : 8
parity         : none
stopbits       : 1

Terminal ready
[BOOT] STM32F411 UART2 ring-buffer ready (115200 8N1)
> status
RX_DROP=0 ORE=0 FE=0 NE=0
```

---

## 요약

- UART는 클럭 선 없는 비동기 직렬 통신이며, 8N1 기준 1바이트당 10비트가 필요합니다.
- 보레이트 오차는 개별 장비 기준 ±1.5~2% 이내로 유지하고, 고속 통신에서는 외부 크리스털(HSE)을 사용합니다.
- ISR과 메인 루프 간 데이터 전달에는 2의 거듭제곱 크기의 **Lock-Free SPSC 링 버퍼**가 최적입니다.
- 송신 완료 후 링 버퍼가 비면 `TXEIE`를 즉시 끄고, `ORE`/`FE`/`NE` 에러 플래그를 반드시 클리어합니다.

## 연습문제

1. APB1 클럭이 **45 MHz**이고 보레이트를 **921,600 bps**로 설정할 때 `OVER8 = 0` 기준 `USARTDIV`, `BRR` 값, 실제 보레이트 및 오차율(%)을 손으로 계산해 보세요.
2. `uart2_write()`가 TX 버퍼가 가득 찼을 때 바로 반환(드롭)하지 않고, 타임아웃(`timeout_ms`) 동안 빈 공간이 생기길 기다리는 `uart2_write_timeout()` 함수를 설계하고 구현해 보세요.
3. 위 드라이버의 `uart2_read_line()`은 `static size_t pos`를 사용해 다중 인스턴스(USART1/USART2)에서 재사용할 수 없습니다. 핸들 구조체(`uart_handle_t`)로 상태를 캡슐화해 여러 UART 포트를 동시에 지원하도록 리팩터링해 보세요.
4. RS-485 Half-Duplex 통신을 위해 `USART_CR1_TCIE` 인터럽트를 추가하고, 마지막 바이트 전송이 끝난(`TC == 1`) 시점에 `DE`(Driver Enable) 핀을 Low로 내리는 흐름을 구현해 보세요.

---

[◀ 이전: 인터럽트와 NVIC 우선순위 설계](ch07-인터럽트와NVIC우선순위설계.md) | [📖 목차](00-목차.md) | [다음: I2C와 SPI 통신 — 센서 연동 ▶](ch09-I2C와SPI통신_센서연동.md)
