# 9장. I2C와 SPI 통신 — 센서 연동

[◀ 이전: UART 직렬 통신과 링 버퍼 드라이버](ch08-UART직렬통신과링버퍼드라이버.md) | [📖 목차](00-목차.md) | [다음: ADC와 DAC 아날로그 신호 처리 ▶](ch10-ADC와DAC아날로그신호처리.md)

---

실제 임베디드 보드에서 온도·습도·기압 센서, IMU(가속도/자이로), EEPROM, OLED 디스플레이, NOR 플래시 같은 주변 소자들은 대부분 **I2C** 또는 **SPI** 버스로 연결됩니다. 두 프로토콜 모두 클럭을 공유하는 **동기식(Synchronous)** 직렬 버스지만, 배선 수·속도·전기적 특성이 크게 다릅니다.

이 장에서는 I2C와 SPI의 물리 계층과 프로토콜을 비교하고, 실무에서 가장 자주 만나는 트러블슈팅(풀업 저항, 버스 행 복구, SPI 모드 불일치)과 함께 **온습도/기압 센서(BME280/BMP280 계열) 및 SPI 플래시/센서 연동 C 코드**를 다룹니다.

---

## 9.1 I2C vs SPI 한눈에 비교하기

| 항목 | I2C (Inter-Integrated Circuit) | SPI (Serial Peripheral Interface) |
| :--- | :--- | :--- |
| **신호선 수** | 2선 (`SCL`, `SDA`) | 4선 (`SCLK`, `MOSI`, `MISO`, `CS/NSS`) |
| **장치 추가 시 배선** | 배선 추가 없음(주소로 구분) | 장치마다 `CS` 핀 1개씩 추가 |
| **전이 방식** | 반이중(Half-Duplex) | 전이중(Full-Duplex) |
| **출력 드라이버** | 오픈 드레인(Open-Drain) + 외부 풀업 | 푸시-풀(Push-Pull) |
| **표준 속도** | 100 kHz(Std), 400 kHz(Fast), 1 MHz(Fm+) | 수 MHz ~ 50+ MHz |
| **응답 확인(ACK)** | 바이트마다 ACK/NACK 하드웨어 확인 | 없음(상위 프로토콜로 확인) |
| **적합한 장치** | 저속 센서, RTC, PMIC, EEPROM | 고속 디스플레이, SD카드, NOR 플래시, 고속 ADC/IMU |

---

## 9.2 I2C 프로토콜과 전기적 특성

I2C는 **오픈 드레인(Open-Drain)** 버스를 사용합니다. 장치는 선을 Low(0)로 끌어내릴 수는 있지만, 스스로 High(1)로 밀어 올리지 못합니다. High 상태는 반드시 외부 **풀업 저항($R_p$)**이 만들어 줍니다.

### 풀업 저항($R_p$) 선정 기준

- 저항이 너무 크면: 버스 기생 커패시턴스($C_b$)와 만나 RC 상승 시간($t_r$)이 길어져 고속(400 kHz) 파형이 둥글게 무너집니다.
- 저항이 너무 작으면: Low로 내릴 때 소비 전류가 커지고(3.3 V / 1 kΩ = 3.3 mA), MCU 오픈 드레인 싱크 한계에 부담을 줍니다.
- **실무 기본값**: 3.3 V 시스템의 짧은 PCB 배선에서 100 kHz는 **4.7 kΩ**, 400 kHz는 **2.2 kΩ**을 출발점으로 삼고 오실로스코프로 상승 시간을 확인합니다.

> [!NOTE]
> MCU 내부 풀업 저항(보통 30~50 kΩ)은 너무 커서 I2C 통신에 적합하지 않습니다. 테스트용 초저속 동작이 아니라면 반드시 **외부 풀업 저항**을 PCB에 실장하세요.

### 프레임 구조와 Repeated Start

I2C 트랜잭션은 다음과 같은 요소로 구성됩니다.

1. **START (`S`)**: `SCL = High`인 상태에서 `SDA`가 `High → Low`로 하강.
2. **주소(7비트) + R/W(1비트)**: `0`은 쓰기(Write), `1`은 읽기(Read).
   - **주의**: 데이터시트에 7비트 주소 `0x76`이라고 적혀 있으면, 버스 위에 실리는 8비트 값은 `(0x76 << 1) | 0 = 0xEC`(쓰기), `(0x76 << 1) | 1 = 0xED`(읽기)입니다.
3. **ACK/NACK**: 9번째 클럭에서 수신자가 `SDA = Low`로 당기면 `ACK`, 놓아두면 `NACK`.
4. **Repeated Start (`Sr`)**: 레지스터를 읽을 때는 `STOP`을 보내지 않고 `START`를 다시 발생시켜 버스 소유권을 유지한 채 쓰기(레지스터 주소 지정)에서 읽기(데이터 수신)로 전환합니다.
5. **STOP (`P`)**: `SCL = High`인 상태에서 `SDA`가 `Low → High`로 상승.

```text
[센서 레지스터 1바이트 읽기 시퀀스]
Master: S | Addr+W |   | RegAddr |   | Sr | Addr+R |   |      | NACK | P
Slave :   |        |ACK|         |ACK|    |        |ACK| Data |      |
```

### 실전 I2C 레지스터 읽기/쓰기 및 버스 스캔 예제

```c
#include "stm32f4xx.h"
#include <stdint.h>
#include <stdbool.h>

#define I2C_TIMEOUT_LOOPS  100000U

typedef enum {
    I2C_OK = 0,
    I2C_ERR_TIMEOUT,
    I2C_ERR_NACK,
    I2C_ERR_BUS
} i2c_status_t;

static i2c_status_t i2c_wait_flag_set(volatile uint32_t *reg, uint32_t flag)
{
    uint32_t cnt = I2C_TIMEOUT_LOOPS;
    while ((*reg & flag) == 0U) {
        if (I2C1->SR1 & I2C_SR1_AF) { /* Acknowledge Failure (NACK) */
            I2C1->SR1 &= ~I2C_SR1_AF;
            I2C1->CR1 |= I2C_CR1_STOP;
            return I2C_ERR_NACK;
        }
        if (--cnt == 0U) {
            return I2C_ERR_TIMEOUT;
        }
    }
    return I2C_OK;
}

i2c_status_t i2c1_read_reg(uint8_t dev_addr7, uint8_t reg, uint8_t *buf, uint16_t len)
{
    i2c_status_t st;

    if (len == 0U || buf == NULL) {
        return I2C_ERR_BUS;
    }

    /* 버스 사용 중 확인 */
    uint32_t cnt = I2C_TIMEOUT_LOOPS;
    while (I2C1->SR2 & I2C_SR2_BUSY) {
        if (--cnt == 0U) {
            return I2C_ERR_TIMEOUT;
        }
    }

    /* 1. START + Slave Addr(Write) */
    I2C1->CR1 |= I2C_CR1_START;
    if ((st = i2c_wait_flag_set(&I2C1->SR1, I2C_SR1_SB)) != I2C_OK) return st;

    I2C1->DR = (uint8_t)(dev_addr7 << 1);
    if ((st = i2c_wait_flag_set(&I2C1->SR1, I2C_SR1_ADDR)) != I2C_OK) return st;
    (void)I2C1->SR1;
    (void)I2C1->SR2; /* ADDR 클리어 */

    /* 2. 읽을 레지스터 주소 전송 */
    if ((st = i2c_wait_flag_set(&I2C1->SR1, I2C_SR1_TXE)) != I2C_OK) return st;
    I2C1->DR = reg;
    if ((st = i2c_wait_flag_set(&I2C1->SR1, I2C_SR1_BTF)) != I2C_OK) return st;

    /* 3. Repeated START + Slave Addr(Read) */
    I2C1->CR1 |= I2C_CR1_START;
    if ((st = i2c_wait_flag_set(&I2C1->SR1, I2C_SR1_SB)) != I2C_OK) return st;

    I2C1->DR = (uint8_t)((dev_addr7 << 1) | 1U);
    if ((st = i2c_wait_flag_set(&I2C1->SR1, I2C_SR1_ADDR)) != I2C_OK) return st;

    if (len == 1U) {
        /* 1바이트 수신 시 ADDR 클리어 전에 ACK=0, 클리어 직후 STOP=1 */
        I2C1->CR1 &= ~I2C_CR1_ACK;
        __disable_irq();
        (void)I2C1->SR1;
        (void)I2C1->SR2;
        I2C1->CR1 |= I2C_CR1_STOP;
        __enable_irq();

        if ((st = i2c_wait_flag_set(&I2C1->SR1, I2C_SR1_RXNE)) != I2C_OK) return st;
        buf[0] = (uint8_t)I2C1->DR;
    } else {
        I2C1->CR1 |= I2C_CR1_ACK;
        (void)I2C1->SR1;
        (void)I2C1->SR2;

        for (uint16_t i = 0U; i < len; i++) {
            if (i == (uint16_t)(len - 1U)) {
                /* 마지막 바이트 직전 NACK + STOP */
                I2C1->CR1 &= ~I2C_CR1_ACK;
                I2C1->CR1 |= I2C_CR1_STOP;
            }
            if ((st = i2c_wait_flag_set(&I2C1->SR1, I2C_SR1_RXNE)) != I2C_OK) return st;
            buf[i] = (uint8_t)I2C1->DR;
        }
    }

    I2C1->CR1 |= I2C_CR1_ACK; /* 다음 통신을 위해 ACK 복구 */
    return I2C_OK;
}
```

### I2C 버스 행(Bus Hang) 9-클럭 복구 루틴

I2C에서 가장 악명 높은 장애는 **통신 도중 MCU만 리셋**되었을 때 슬레이브가 여전히 `SDA`를 Low로 물고 놓지 않는 현상입니다. 이 상태에서는 `BUSY` 플래그가 영원히 풀리지 않습니다.

**해결책**: 부팅 시(또는 타임아웃 감지 시) I2C 주변장치를 끄고 `SCL`/`SDA`를 일반 GPIO 오픈 드레인으로 전환한 뒤, `SDA`가 High가 될 때까지 **`SCL` 토글을 최대 9회** 보내고 `STOP` 조건을 강제로 생성합니다.

```c
static void i2c_delay_us(void)
{
    for (volatile int i = 0; i < 100; i++) {
        __NOP();
    }
}

void i2c1_bus_recovery(void)
{
    /* PB6 = SCL, PB7 = SDA 가정 */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;

    /* I2C1 비활성화 */
    I2C1->CR1 &= ~I2C_CR1_PE;

    /* PB6, PB7을 Open-Drain 출력으로 임시 전환 */
    GPIOB->MODER &= ~((3U << (6U * 2U)) | (3U << (7U * 2U)));
    GPIOB->MODER |=  ((1U << (6U * 2U)) | (1U << (7U * 2U)));
    GPIOB->OTYPER |= (1U << 6U) | (1U << 7U);
    GPIOB->ODR |= (1U << 6U) | (1U << 7U);
    i2c_delay_us();

    /* SDA가 Low로 묶여 있으면 SCL을 최대 9회 토글 */
    for (int i = 0; i < 9; i++) {
        if ((GPIOB->IDR & (1U << 7U)) != 0U) {
            break; /* SDA 해제됨 */
        }
        GPIOB->ODR &= ~(1U << 6U);
        i2c_delay_us();
        GPIOB->ODR |= (1U << 6U);
        i2c_delay_us();
    }

    /* 강제 STOP 조건 생성: SCL High 상태에서 SDA Low -> High */
    GPIOB->ODR &= ~(1U << 7U);
    i2c_delay_us();
    GPIOB->ODR |= (1U << 6U);
    i2c_delay_us();
    GPIOB->ODR |= (1U << 7U);
    i2c_delay_us();
}
```

### 센서 연동 예시: BME280/BMP280 Chip ID 확인

```c
#define BME280_ADDR     0x76U  /* SDO=GND -> 0x76, SDO=VDD -> 0x77 */
#define BME280_REG_ID   0xD0U

bool bme280_probe(void)
{
    uint8_t chip_id = 0U;
    if (i2c1_read_reg(BME280_ADDR, BME280_REG_ID, &chip_id, 1U) != I2C_OK) {
        return false;
    }
    /* BME280 = 0x60, BMP280 = 0x58 */
    return (chip_id == 0x60U) || (chip_id == 0x58U);
}
```

---

## 9.3 SPI 프로토콜과 CPOL/CPHA 모드

SPI는 마스터가 클럭(`SCLK`)을 생성하고, 동시에 `MOSI`로 1비트를 내보내면서 `MISO`로 1비트를 받아들이는 **전이중(Full-Duplex) 시프트 레지스터** 구조입니다. 따라서 **읽기만 하고 싶어도 반드시 더미 바이트(`0x00` 또는 `0xFF`)를 송신**해야 클럭이 나갑니다.

### 4가지 SPI 모드 (CPOL, CPHA)

| SPI 모드 | CPOL | CPHA | 유휴 시 SCLK | 데이터 샘플링 에지 | 대표 소자 |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **Mode 0** | 0 | 0 | Low | 첫 번째(상승) 에지 | SD카드, W25Q 플래시, 다수 센서 |
| **Mode 1** | 0 | 1 | Low | 두 번째(하강) 에지 | 일부 ADC/DAC |
| **Mode 2** | 1 | 0 | High | 첫 번째(하강) 에지 | 일부 디스플레이/센서 |
| **Mode 3** | 1 | 1 | High | 두 번째(상승) 에지 | BME280, MPU6050, LIS3DH |

> [!TIP]
> 새 SPI 센서가 응답하지 않으면 가장 먼저 **데이터시트 타이밍 다이어그램의 CPOL/CPHA**와 **CS(Chip Select) 활성 극성**(대부분 Active-Low)을 확인하세요.

### 소프트웨어 NSS(CS) 제어 원칙

STM32 하드웨어 NSS 핀은 멀티바이트 트랜잭션 도중 예상치 못하게 토글되는 경우가 있어, 실무에서는 거의 항상 **`SSM = 1`, `SSI = 1`(소프트웨어 NSS)**로 설정하고 일반 GPIO 핀으로 `CS`를 직접 제어합니다.

### STM32F4 SPI1 드라이버 및 센서/플래시 연동 예제

```c
#include "stm32f4xx.h"
#include <stdint.h>
#include <stddef.h>

/* PA4=CS(GPIO), PA5=SCK, PA6=MISO, PA7=MOSI (AF5) */
static inline void spi1_cs_low(void)  { GPIOA->BSRR = (1U << (4U + 16U)); }
static inline void spi1_cs_high(void) { GPIOA->BSRR = (1U << 4U); }

void spi1_init_mode0(void)
{
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    RCC->APB2ENR |= RCC_APB2ENR_SPI1EN;

    /* PA4: 일반 출력 (CS), 초기값 High */
    GPIOA->MODER &= ~(3U << (4U * 2U));
    GPIOA->MODER |=  (1U << (4U * 2U));
    GPIOA->OSPEEDR |= (3U << (4U * 2U));
    spi1_cs_high();

    /* PA5/PA6/PA7: Alternate Function AF5 */
    GPIOA->MODER &= ~((3U << (5U * 2U)) | (3U << (6U * 2U)) | (3U << (7U * 2U)));
    GPIOA->MODER |=  ((2U << (5U * 2U)) | (2U << (6U * 2U)) | (2U << (7U * 2U)));
    GPIOA->OSPEEDR |= ((3U << (5U * 2U)) | (3U << (6U * 2U)) | (3U << (7U * 2U)));

    GPIOA->AFR[0] &= ~((0xFU << (5U * 4U)) | (0xFU << (6U * 4U)) | (0xFU << (7U * 4U)));
    GPIOA->AFR[0] |=  ((5U   << (5U * 4U)) | (5U   << (6U * 4U)) | (5U   << (7U * 4U)));

    /* Master, Mode 0 (CPOL=0, CPHA=0), 8-bit, fPCLK/16, Software NSS */
    SPI1->CR1 = SPI_CR1_MSTR | SPI_CR1_SSM | SPI_CR1_SSI | (3U << SPI_CR1_BR_Pos);
    SPI1->CR1 |= SPI_CR1_SPE;
}

uint8_t spi1_transfer_byte(uint8_t tx)
{
    while ((SPI1->SR & SPI_SR_TXE) == 0U) {}
    SPI1->DR = tx;
    while ((SPI1->SR & SPI_SR_RXNE) == 0U) {}
    return (uint8_t)SPI1->DR;
}

void spi1_transfer(const uint8_t *tx, uint8_t *rx, size_t len)
{
    for (size_t i = 0U; i < len; i++) {
        uint8_t out = (tx != NULL) ? tx[i] : 0xFFU;
        uint8_t in  = spi1_transfer_byte(out);
        if (rx != NULL) {
            rx[i] = in;
        }
    }
    /* 마지막 비트가 물리적으로 나갈 때까지 BSY 해제 대기 */
    while ((SPI1->SR & SPI_SR_BSY) != 0U) {}
}

/* 예시 1: W25Qxx SPI NOR Flash JEDEC ID 읽기 (명령 0x9F -> 3바이트 응답) */
void w25q_read_jedec_id(uint8_t id[3])
{
    uint8_t cmd[4] = { 0x9FU, 0x00U, 0x00U, 0x00U };
    uint8_t rx[4]  = { 0U };

    spi1_cs_low();
    spi1_transfer(cmd, rx, 4U);
    spi1_cs_high();

    id[0] = rx[1]; /* Manufacturer ID (Winbond: 0xEF) */
    id[1] = rx[2]; /* Memory Type */
    id[2] = rx[3]; /* Capacity */
}

/* 예시 2: MEMS 센서 레지스터 연속 읽기 (비트 7 = 1이면 Read 관례) */
void imu_read_regs(uint8_t start_reg, uint8_t *buf, size_t len)
{
    uint8_t cmd = (uint8_t)(start_reg | 0x80U);

    spi1_cs_low();
    (void)spi1_transfer_byte(cmd);
    spi1_transfer(NULL, buf, len);
    spi1_cs_high();
}
```

> [!WARNING]
> **`TXE`와 `BSY` 혼동 주의**: `SPI_SR_TXE`가 1이 된 직후 곧바로 `spi1_cs_high()`를 호출하면, 마지막 바이트의 시프트가 끝나기도 전에 CS가 올라가 통신이 깨집니다. 반드시 `RXNE`로 수신을 비우고 **`SPI_SR_BSY == 0`**을 확인한 뒤에 CS를 올리세요.

---

## 9.4 센서 버스트 읽기와 엔디안·보정 처리

가속도계·자이로·기압 센서에서 다축 데이터를 읽을 때는 **반드시 한 번의 연속 읽기(Burst Read)**로 묶어야 합니다. `ACCEL_X_H`를 읽고 잠시 뒤 `ACCEL_X_L`을 따로 읽으면 두 읽기 사이에 센서가 값을 갱신해 상위 바이트와 하위 바이트가 서로 다른 시점의 값으로 섞이는 **티어링(Tearing)** 현상이 발생합니다.

```c
/* 예: 빅 엔디안(Big-Endian) 16비트 부호 있는 3축 가속도 데이터 변환 */
int16_t raw_to_i16_be(const uint8_t *p)
{
    return (int16_t)(((uint16_t)p[0] << 8) | (uint16_t)p[1]);
}

void accel_read_xyz(int16_t out_xyz[3])
{
    uint8_t buf[6];
    /* 0x3B부터 X_H, X_L, Y_H, Y_L, Z_H, Z_L 6바이트를 한 번에 버스트 읽기 */
    imu_read_regs(0x3BU, buf, 6U);

    out_xyz[0] = raw_to_i16_be(&buf[0]);
    out_xyz[1] = raw_to_i16_be(&buf[2]);
    out_xyz[2] = raw_to_i16_be(&buf[4]);
}
```

---

## 요약

- **I2C**는 2선 오픈 드레인 버스로 외부 풀업 저항(100 kHz: 4.7 kΩ, 400 kHz: 2.2 kΩ)이 필수이며, 7비트 주소를 1비트 왼쪽 시프트해 전송합니다.
- I2C 슬레이브가 `SDA`를 물고 놓지 않을 때는 `SCL` 9-클럭 토글 + 강제 `STOP` 복구 루틴을 수행합니다.
- **SPI**는 전이중 고속 버스로 CPOL/CPHA 모드 일치와 소프트웨어 `CS` 제어, 그리고 CS를 올리기 전 `BSY == 0` 확인이 핵심입니다.
- 다축 센서 데이터는 티어링을 막기 위해 항상 **버스트 읽기**로 한 번에 가져옵니다.

## 연습문제

1. I2C 버스에 연결된 모든 7비트 주소(`0x03` ~ `0x77`)를 순회하며 ACK가 돌아오는 장치를 UART로 출력하는 `i2c1_scan_bus()` 함수를 작성해 보세요.
2. BME280 데이터시트의 20비트 압력·온도 원시 데이터를 읽고, 보정 레지스터(`0x88`~`0xA1`) 값을 활용한 정수형 온도 보정 함수를 구현해 보세요.
3. SPI로 `W25Q64` 플래시에 페이지 쓰기(Page Program, `0x02`)를 수행하기 전 반드시 거쳐야 하는 `Write Enable (0x06)`과 `Read Status Register-1 (0x05)`의 `BUSY` 비트 폴링 흐름을 코드로 작성해 보세요.
4. 오실로스코프 없이도 I2C 통신 실패 원인을 `NACK`, `TIMEOUT`, `BUSY Stuck`으로 구분해 진단할 수 있는 에러 로깅 래퍼 함수를 설계해 보세요.

---

[◀ 이전: UART 직렬 통신과 링 버퍼 드라이버](ch08-UART직렬통신과링버퍼드라이버.md) | [📖 목차](00-목차.md) | [다음: ADC와 DAC 아날로그 신호 처리 ▶](ch10-ADC와DAC아날로그신호처리.md)
