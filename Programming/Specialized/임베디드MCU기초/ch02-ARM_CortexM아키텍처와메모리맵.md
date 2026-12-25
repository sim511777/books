# 2장. ARM Cortex-M 아키텍처와 메모리 맵

[◀ 이전: 1장. 임베디드 시스템과 MCU 개요](ch01-임베디드시스템과MCU개요.md) | [📖 목차](00-목차.md) | [다음: 3장. 크로스 컴파일 툴체인과 링커 스크립트 ▶](ch03-크로스컴파일툴체인과링커스크립트.md)

---

## 2.1 ARM Cortex-M 패밀리 개요

ARM 프로세서 라인업은 크게 세 가지 프로파일로 나뉩니다.

- **Cortex-A (Application)**: 스마트폰, 서버, Embedded Linux용 고성능 코어 (MMU 탑재)
- **Cortex-R (Real-Time)**: 자동차 브레이크, 통신 모뎀용 초고신뢰 실시간 코어
- **Cortex-M (Microcontroller)**: 이 책이 다루는 저전력·결정론적 인터럽트 중심 MCU 코어

Cortex-M 계열은 명령어 집합과 성능에 따라 다음과 같이 구분됩니다.

| 코어 | 아키텍처 | 대표 특징 | 흔한 MCU 예시 |
| --- | --- | --- | --- |
| **Cortex-M0 / M0+** | ARMv6-M | 최소 면적·초저전력, 단순한 Thumb 명령어 | STM32G0, RP2040, nRF51 |
| **Cortex-M3** | ARMv7-M | 32비트 나눗셈, 비트밴딩, 강화된 인터럽트 | STM32F1, STM32L1 |
| **Cortex-M4 / M4F** | ARMv7E-M | DSP 명령어 + 단정밀도 FPU(M4F) | STM32F4, nRF52840, TM4C123 |
| **Cortex-M7** | ARMv7E-M | 슈퍼스칼라 파이프라인, 캐시, 배정밀도 FPU | STM32F7, STM32H7, i.MX RT |
| **Cortex-M33** | ARMv8-M | TrustZone 보안 확장, DSP/FPU | STM32U5, RP2350, nRF5340 |

모든 Cortex-M 코어는 **Thumb-2** 명령어 집합을 사용합니다. 16비트와 32비트 명령어를 혼합해 코드 밀도(Flash 절약)와 성능을 동시에 잡은 것이 특징입니다.

---

## 2.2 레지스터 세트와 동작 모드

Cortex-M 코어 내부에는 고속 연산을 위한 **코어 레지스터(Core Registers)** 가 있습니다.

```text
+-------------------------------------------------------+
|  R0 ~ R12  : 범용 레지스터 (R0~R3: 인자/반환, R4~R11: 보존) |
+-------------------------------------------------------+
|  R13 (SP)  : 스택 포인터 (MSP 또는 PSP로 뱅킹)            |
|  R14 (LR)  : 링크 레지스터 (함수 복귀 주소 / EXC_RETURN)   |
|  R15 (PC)  : 프로그램 카운터 (다음 실행할 명령어 주소)      |
+-------------------------------------------------------+
|  xPSR      : 상태 레지스터 (APSR + IPSR + EPSR)         |
|  PRIMASK   : 1비트 설정 시 일반 인터럽트 전체 마스킹        |
|  FAULTMASK : NMI 제외 모든 예외 마스킹                    |
|  BASEPRI   : 특정 우선순위 이하 인터럽트만 선택적 마스킹     |
|  CONTROL   : 특권 레벨 및 사용 스택 포인터(MSP/PSP) 선택   |
+-------------------------------------------------------+
```

### MSP와 PSP (이중 스택 포인터)
- **MSP (Main Stack Pointer)**: 리셋 직후 기본으로 사용되며, **예외/인터럽트 핸들러(ISR)** 는 항상 MSP를 사용합니다.
- **PSP (Process Stack Pointer)**: 주로 RTOS(12장)에서 각 **사용자 태스크**의 스택으로 분리해 사용합니다. 태스크 스택이 망가져도 인터럽트와 커널 스택을 보호할 수 있습니다.

### Thread 모드 vs Handler 모드
- **Thread 모드**: 일반 애플리케이션 코드(`main()`, RTOS 태스크)가 실행되는 모드입니다. `CONTROL` 레지스터로 특권(Privileged) 또는 비특권(Unprivileged) 수준을 선택할 수 있습니다.
- **Handler 모드**: 인터럽트나 예외(HardFault, SysTick, IRQ)가 실행되는 모드이며, **항상 특권(Privileged) 수준 + MSP**로 동작합니다.

---

## 2.3 ARM Cortex-M 4GB 고정 메모리 맵

Cortex-M의 가장 큰 장점 중 하나는 32비트 주소 공간(4GB, `0x0000_0000` ~ `0xFFFF_FFFF`)의 **역할이 ARM 표준으로 고정**되어 있다는 점입니다. 제조사가 STM32든 NXP든 Nordic이든 큰 지도(Map)는 동일합니다.

![ARM Cortex-M 4GB 메모리 맵](images/mcu-memory-map.svg)

| 주소 범위 | 영역 이름 | 주요 용도 |
| --- | --- | --- |
| `0x0000_0000` ~ `0x1FFF_FFFF` | **Code** (512MB) | 명령어 코드와 벡터 테이블. STM32는 `0x0800_0000`의 내장 Flash를 부팅 시 `0x0000_0000`에 별칭(alias) 매핑합니다. |
| `0x2000_0000` ~ `0x3FFF_FFFF` | **SRAM** (512MB) | 내장 램. `.data`, `.bss`, Heap, Stack이 배치됩니다. |
| `0x4000_0000` ~ `0x5FFF_FFFF` | **Peripherals** (512MB) | GPIO, UART, SPI, I2C, TIM, ADC, RCC 등 메모리 매핑 I/O(MMIO) 레지스터 |
| `0x6000_0000` ~ `0x9FFF_FFFF` | **External RAM** (1GB) | 외부 SDRAM 등 |
| `0xA000_0000` ~ `0xDFFF_FFFF` | **External Device** (1GB) | 외부 버스 연결 장치 |
| `0xE000_0000` ~ `0xE00F_FFFF` | **PPB (Private Peripheral Bus)** | 코어 내부 제어 장치: **NVIC, SysTick, SCB, MPU, FPU** |
| `0xE010_0000` ~ `0xFFFF_FFFF` | **Vendor-specific** | 제조사 전용 확장/예약 영역 |

> **Tip**: Cortex-M에서 주변장치 레지스터에 접근할 때 별도의 `in`/`out` 어셈블리 명령이 필요 없습니다. 일반 메모리 읽기/쓰기처럼 포인터 역참조(`*addr`)로 제어하는 방식을 **MMIO(Memory-Mapped I/O)** 라고 부릅니다.

---

## 2.4 리셋 시퀀스와 벡터 테이블 (Vector Table)

전원이 인가되거나 리셋 핀이 눌리면 ARM Cortex-M 코어는 **딱 두 가지 주소**를 하드웨어적으로 자동 로드하며 시작합니다.

1. 주소 `0x0000_0000` (Flash 별칭 기준 `0x0800_0000`)의 32비트 값을 **MSP(Main Stack Pointer)** 에 넣습니다.
2. 주소 `0x0000_0004` (`0x0800_0004`)의 32비트 값을 **PC(Program Counter)** 에 넣고 점프합니다. 이것이 **`Reset_Handler`** 입니다.

> **주의**: Cortex-M은 Thumb 명령어만 실행하므로 벡터 테이블에 기록된 모든 함수 주소의 **최하위 비트(LSB, bit 0)는 반드시 `1`** 이어야 합니다. C 컴파일러와 링커는 Thumb 함수 심볼을 자동으로 홀수 주소로 기록해 주지만, 직접 어셈블리나 함수 포인터를 캐스팅할 때 LSB가 `0`이면 즉시 **UsageFault / HardFault** 가 발생합니다.

```text
주소 오프셋   벡터 내용
+-----------+---------------------------------------+
| 0x0000    | Initial MSP 값 (보통 SRAM 최상단 _estack) |
| 0x0004    | Reset_Handler 주소 (LSB = 1)           |
| 0x0008    | NMI_Handler                            |
| 0x000C    | HardFault_Handler                      |
| 0x0010    | MemManage_Handler                      |
| 0x0014    | BusFault_Handler                       |
| 0x0018    | UsageFault_Handler                     |
| ...       | 예약 영역 (0x001C ~ 0x002B)             |
| 0x002C    | SVC_Handler                            |
| ...       | DebugMon, 예약                         |
| 0x0038    | PendSV_Handler (RTOS 컨텍스트 스위칭)    |
| 0x003C    | SysTick_Handler (시스템 틱 타이머)      |
| 0x0040~   | 외부 인터럽트 IRQ0, IRQ1, ...           |
+-----------+---------------------------------------+
```

### Reset_Handler가 `main()` 호출 전에 하는 일
우리가 짠 `main()` 함수가 실행되기 직전, 스타트업 코드의 `Reset_Handler`는 다음 3단계를 반드시 수행합니다.

1. Flash의 **`.data` 초기값(LMA)** 을 SRAM의 **`.data` 영역(VMA)** 으로 복사합니다.
2. SRAM의 **`.bss` 영역**을 모두 `0`으로 초기화합니다.
3. 시스템 클럭 초기화(`SystemInit()`) 후 `main()`을 호출합니다.

---

## 2.5 메모리 섹션(`.text`, `.rodata`, `.data`, `.bss`), 스택, 힙

C 소스 코드에 선언한 변수와 함수는 컴파일러에 의해 역할별 섹션으로 분류됩니다.

```c
#include <stdint.h>

const uint32_t MAGIC_ID = 0xDEADBEEF; /* .rodata (Flash에 상주) */
uint32_t g_baudrate = 115200;         /* .data   (초기값은 Flash, 실행 시 SRAM) */
uint8_t  g_rx_buf[256];               /* .bss    (SRAM, 부팅 시 0 초기화) */

void process_sample(uint16_t raw) {   /* .text   (Flash에서 실행) */
    uint32_t scaled = raw * 3300UL;   /* Stack   (함수 호출 시 생성/해제) */
    (void)scaled;
}
```

| 섹션 | 저장 위치 (LMA) | 실행 위치 (VMA) | 설명 |
| --- | --- | --- | --- |
| `.isr_vector` | Flash | Flash | 초기 MSP와 예외/인터럽트 함수 주소 배열 |
| `.text` | Flash | Flash | 실행 가능한 기계어 코드 |
| `.rodata` | Flash | Flash | `const` 상수, 문자열 리터럴 |
| `.data` | Flash | SRAM | 0이 아닌 초기값을 가진 전역/정적 변수 |
| `.bss` | (크기 정보만) | SRAM | 초기값이 없거나 0인 전역/정적 변수 |
| Heap | - | SRAM | 동적 할당(`malloc`), 낮은 주소 → 높은 주소로 증가 |
| Stack | - | SRAM | 지역 변수, 함수 복귀 주소, ISR 레지스터 백업. **높은 주소 → 낮은 주소로 감소** |

---

## 2.6 인터럽트 진입 시 하드웨어 자동 스태킹 (Stacking)

ARM Cortex-M이 실시간 제어에 강한 이유는 인터럽트 발생 시 **하드웨어가 자동으로 8개의 레지스터를 스택에 저장(Stacking)** 하기 때문입니다. 일반 C 함수를 그대로 ISR로 쓸 수 있는 이유도 여기에 있습니다.

인터럽트가 발생하면 코어는 현재 실행 중이던 스택(MSP 또는 PSP)에 다음 순서로 32바이트(8워드)를 자동 푸시합니다.

```text
높은 주소
  +------------+
  |    xPSR    |
  |     PC     |  <-- 인터럽트 복귀 시 되돌아갈 명령어 주소
  |     LR     |
  |    R12     |
  |     R3     |
  |     R2     |
  |     R1     |
  |     R0     |  <-- 스택 포인터 (SP)
  +------------+
낮은 주소
```

그리고 `LR` 레지스터에는 일반 복귀 주소 대신 **`EXC_RETURN`** 이라는 특수 값(예: `0xFFFFFFF9` 또는 `0xFFFFFFFD`)이 들어갑니다. ISR 함수가 끝나고 `EXC_RETURN` 값으로 복귀하면 하드웨어가 스택에서 8개 레지스터를 자동으로 복구(Unstacking)하고 이전 작업을 재개합니다.

---

## 2.7 엔디안(Endianness)과 메모리 정렬(Alignment)

- **엔디안**: ARM Cortex-M MCU의 대다수(STM32 포함)는 **리틀 엔디안(Little-Endian)** 입니다. `0x12345678`을 메모리에 저장하면 낮은 주소부터 `78 56 34 12` 순서로 배치됩니다.
- **정렬(Alignment)**: 32비트(`uint32_t`) 값은 4바이트 배수 주소에 놓는 것이 가장 빠르고 안전합니다.
  - Cortex-M0/M0+는 비정렬(Unaligned) 접근 시 즉시 **HardFault** 가 발생합니다.
  - Cortex-M3/M4는 일부 명령어에서 하드웨어가 비정렬 접근을 처리해 주지만 속도 저하가 생기며, `LDM`/`STM` 다중 로드 명령이나 DMA 버퍼에서는 여전히 정렬 오류가 발생합니다.

```c
/* 안전한 바이트 → 32비트 리틀 엔디안 디코딩 */
static inline uint32_t read_u32_le(const uint8_t *buf) {
    return ((uint32_t)buf[0]) |
           ((uint32_t)buf[1] << 8) |
           ((uint32_t)buf[2] << 16) |
           ((uint32_t)buf[3] << 24);
}
```

> **Warning**: 수신 바이트 배열 `uint8_t buf[10]`을 `*(uint32_t *)&buf[1]`처럼 강제 캐스팅하지 마세요. 비정렬 접근 크래시와 Strict Aliasing 최적화 버그의 대표적인 원인입니다. 위 `read_u32_le()`처럼 시프트 연산으로 조합하는 것이 이식성과 안전성 모두에서 우수합니다.

---

## 요약

- ARM Cortex-M은 저전력·결정론적 인터럽트에 최적화된 Thumb-2 기반 32비트 MCU 코어 패밀리입니다.
- 4GB 주소 공간은 **Code(`0x0000_0000` / Flash `0x0800_0000`), SRAM(`0x2000_0000`), Peripherals(`0x4000_0000`), PPB/NVIC(`0xE000_0000`)** 으로 표준화되어 있습니다.
- 리셋 시 하드웨어는 벡터 테이블 첫 두 워드에서 **Initial MSP** 와 **`Reset_Handler`** 를 읽어 부팅을 시작합니다.
- `Reset_Handler`는 `.data` 복사 및 `.bss` 0 초기화를 마친 뒤 `main()`을 호출합니다.
- 인터럽트 진입 시 하드웨어가 `R0~R3, R12, LR, PC, xPSR` 8개 레지스터를 자동 스태킹하여 일반 C 함수를 ISR로 사용할 수 있습니다.

## 연습문제

1. 어떤 STM32 보드의 벡터 테이블 `0x0800_0000`에 `0x2002_0000`, `0x0800_0185`가 저장되어 있습니다. 이 MCU의 초기 스택 포인터 주소와 `Reset_Handler`의 실제 코드 시작 주소(LSB 제외)는 각각 얼마인가요?
2. `const uint8_t font[512]` 배열을 선언할 때 `const` 키워드를 빼먹으면 Flash와 SRAM 사용량에 각각 어떤 변화가 생기나요?
3. Cortex-M4에서 인터럽트 처리 도중 `PC`가 `0xFFFFFFF9`로 분기(복귀)되는 순간 하드웨어는 어떤 동작을 수행하는지 설명해 보세요.
4. `read_u32_le()`를 참고하여 **빅 엔디안(Big-Endian)** 네트워크 패킷을 읽는 `read_u16_be()` 함수를 작성해 보세요.

---

[◀ 이전: 1장. 임베디드 시스템과 MCU 개요](ch01-임베디드시스템과MCU개요.md) | [📖 목차](00-목차.md) | [다음: 3장. 크로스 컴파일 툴체인과 링커 스크립트 ▶](ch03-크로스컴파일툴체인과링커스크립트.md)
