# 16장. 하드웨어 디버깅: SWD, OpenOCD, 로직 애널라이저

[◀ 이전: 15장. embedded-hal과 Embassy 비동기 임베디드](ch15-embedded_hal과Embassy비동기임베디드.md) | [📖 목차](00-목차.md) | [다음: 17장. 펌웨어 신뢰성, 워치독, 부트로더와 OTA ▶](ch17-펌웨어신뢰성_워치독_부트로더와OTA.md)

---

데스크톱 애플리케이션은 예외가 발생하면 스택 트레이스를 터미널에 출력하고 종료됩니다. 하지만 임베디드 MCU는 화면도, 표준 출력도, 운영체제도 없는 환경에서 동작합니다. 펌웨어가 멈추거나 센서가 응답하지 않을 때 "대충 `printf`를 찍어 보자"는 접근만으로는 타이밍 버그, 하드웨어 배선 불량, 인터럽트 우선순위 역전, `HardFault` 같은 문제를 해결하기 어렵습니다.

이 장에서는 ARM Cortex-M 기반 MCU의 **온칩 디버그 아키텍처(SWD/CoreSight)**를 이해하고, **OpenOCD + GDB**, **probe-rs + RTT/defmt**, 그리고 **로직 애널라이저(Logic Analyzer)**를 결합해 하드웨어와 펌웨어의 경계에서 발생하는 문제를 과학적으로 진단하는 방법을 다룹니다.

---

## 16.1 왜 임베디드 디버깅은 다른가?

MCU를 디버깅할 때는 소프트웨어 실행 흐름뿐 아니라 물리적 시간과 전기적 신호를 함께 봐야 합니다.

- **실시간성 붕괴**: 브레이크포인트로 CPU를 멈추는 순간에도 모터, 통신 버스, 외부 센서, 워치독(Watchdog)은 계속 동작하거나 타임아웃을 일으킵니다.
- **관측 효과(Heisenbug)**: 버그를 찾겠다고 느린 UART `printf`를 추가하는 순간 ISR 실행 시간이 늘어나 경쟁 상태(Race Condition)가 사라지거나 반대로 새로 생깁니다.
- **제한된 하드웨어 자원**: Flash 메모리에 브레이크포인트 명령을 직접 덮어쓰기 어렵고, CPU 내부의 **FPB(Flash Patch and Breakpoint)**와 **DWT(Data Watchpoint and Trace)** 유닛이 제공하는 한정된 개수의 하드웨어 슬롯을 사용합니다.

ARM Cortex-M의 디버그 하위 시스템은 다음 구성요소로 이루어집니다.

```mermaid
flowchart LR
    Host["호스트 PC\n(GDB / probe-rs / PulseView)"]
    Probe["디버그 프로브\n(ST-Link / J-Link / CMSIS-DAP)"]
    DP["SW-DP\n(Serial Wire Debug Port)"]
    AP["AHB-AP\n(메모리 버스 접근)"]
    CPU["Cortex-M 코어\n(FPB / DWT / ITM)"]
    Bus["메모리 & 주변장치\n(SRAM / Flash / GPIO / UART)"]

    Host <-->|USB| Probe
    Probe <-->|"SWDIO / SWCLK"| DP
    DP <--> AP
    AP <--> Bus
    CPU <--> Bus
```

호스트 PC는 USB로 디버그 프로브에 명령을 보내고, 프로브는 이를 2선식 **SWD 프로토콜**로 변환해 MCU 내부의 `SW-DP`로 전달합니다. 핵심은 **`AHB-AP` 덕분에 CPU가 실행 중인 상태에서도 SRAM과 주변장치 레지스터를 직접 읽고 쓸 수 있다**는 점입니다. 뒤에서 다룰 RTT(Real-Time Transfer)가 CPU를 멈추지 않고 초고속 로그를 빼낼 수 있는 이유가 바로 여기에 있습니다.

---

## 16.2 JTAG vs SWD와 물리 연결

과거에는 4~5개 핀이 필요한 JTAG(IEEE 1149.1)가 표준이었지만, 핀 수가 귀한 Cortex-M MCU 환경에서는 2핀만으로 동일한 디버그 기능을 제공하는 **SWD(Serial Wire Debug)**가 사실상 표준입니다.

| 항목 | JTAG | SWD |
|------|------|-----|
| 필수 신호선 | `TCK`, `TMS`, `TDI`, `TDO` (4핀 + 옵션 `nTRST`) | `SWCLK`, `SWDIO` (2핀) |
| 선택 추적 핀 | 없음 (별도 ETM 필요) | `SWO` (ITM/트레이스 출력) |
| 다중 디바이스 데이지체인 | 기본 지원 | 원칙적으로 1:1 점대점 연결 |
| 최대 클럭 및 신뢰성 | 보드 배선에 따라 상이 | 고속(수 MHz~수십 MHz), 패리티 검사 내장 |
| Cortex-M 실무 채택률 | 낮음(경계 스캔 용도) | **매우 높음(표준)** |

### 표준 10핀 ARM Cortex 디버그 헤더 연결

커스텀 PCB를 설계하거나 브레드보드에 프로브를 연결할 때 아래 핀을 반드시 확인하세요.

| 신호 | 방향 (프로브 기준) | 설명 및 배선 주의사항 |
|------|--------------------|----------------------|
| `VTref` | 입력 | 타깃 보드의 로직 전압(예: 3.3V) 기준선. **전원 공급용이 아님** |
| `SWDIO` | 양방향 | 데이터 입출력. 배선은 가급적 짧게(10cm 이내 권장) |
| `SWCLK` | 출력 | 디버그 클럭. 노이즈가 많으면 OpenOCD 속도를 낮춤 |
| `GND` | 공통 | 프로브와 타깃의 기준 전위 일치 필수 |
| `NRST` | 출력(오픈드레인) | 하드웨어 리셋. MCU가 슬립/벽돌 상태일 때 복구에 필수 |
| `SWO` | 입력 | 선택 사항. ITM 로그 출력 시 사용 |

> [!WARNING]
> **전원 역류(Back-powering) 주의**: 프로브의 3.3V 출력 핀과 외부 배터리가 연결된 타깃 보드의 `VDD`를 동시에 직결하면 전위차로 보드나 프로브가 손상될 수 있습니다. 자체 전원이 있는 타깃에는 `VTref`와 `GND`만 연결하고 전원 공급 핀은 분리하세요.

---

## 16.3 OpenOCD와 GDB로 타깃 디버깅하기

**OpenOCD(Open On-Chip Debugger)**는 다양한 디버그 프로브(ST-Link, CMSIS-DAP, J-Link 등)와 MCU를 연결하고, 호스트에 **GDB 서버(기본 포트 `3333`)**와 **Telnet 관리 콘솔(기본 포트 `4444`)**을 열어 주는 오픈소스 도구입니다.

### 1. OpenOCD 설정 파일과 실행

프로젝트 루트에 `openocd.cfg`를 작성해 두면 매번 긴 옵션을 외우지 않아도 됩니다.

```tcl
# openocd.cfg - STM32F4 / ST-Link V2-1 예시
source [find interface/stlink.cfg]
transport select hla_swd

source [find target/stm32f4x.cfg]

# 배선이 길거나 불안정할 때 SWD 클럭을 보수적으로 설정 (kHz)
adapter speed 1800

# 리셋 시 SWD 연결 유지 (저전력 모드 대응에 유리)
reset_config srst_only srst_nogate connect_assert_srst
```

터미널에서 OpenOCD를 실행합니다.

```bash
openocd -f openocd.cfg
```

정상적으로 연결되면 아래와 유사한 로그가 출력됩니다.

```text
Open On-Chip Debugger 0.12.0
Info : STLINK V2J37M26 (API v2) VID:PID 0483:374B
Info : Target voltage: 3.264301
Info : [stm32f4x.cpu] Cortex-M4 r0p1 processor detected
Info : [stm32f4x.cpu] target has 6 breakpoints, 4 watchpoints
Info : starting gdb server for stm32f4x.cpu on 3333
Info : Listening on port 3333 for gdb connections
```

이 출력에서 주목할 부분은 **`6 breakpoints, 4 watchpoints`**입니다. Cortex-M4 하드웨어 FPB 슬롯이 6개, DWT 워치포인트 슬롯이 4개라는 의미입니다.

### 2. GDB 연결과 핵심 명령어

다른 터미널에서 ELF 파일(디버그 심볼 `-g` 포함)과 함께 크로스 GDB를 실행합니다.

```bash
arm-none-eabi-gdb build/firmware.elf
```

실무에서 가장 많이 쓰는 GDB 명령 흐름입니다.

```gdb
(gdb) target extended-remote :3333
(gdb) monitor reset halt
(gdb) load
(gdb) hbreak main
(gdb) continue

# 실행이 멈췄을 때 상태 확인
(gdb) backtrace full
(gdb) info registers
(gdb) list

# 특정 전역 변수가 덮어씌워지는 순간 잡기 (하드웨어 워치포인트)
(gdb) watch g_sensor_state

# 특정 주변장치 레지스터(예: GPIOC ODR = 0x40020814) 직접 조회
(gdb) x/1wx 0x40020814

# 메모리 덤프 (링 버퍼 32바이트를 16진수로 확인)
(gdb) x/32xb &g_rx_buf
```

- **소프트웨어 브레이크포인트(`break`)**: SRAM의 명령을 `BKPT` 명령어로 교체합니다. Flash 영역에서는 동작하지 않으므로 OpenOCD가 자동으로 하드웨어 브레이크포인트로 변환해 줍니다.
- **하드웨어 브레이크포인트(`hbreak`)**: FPB 비교기에 주소를 등록하므로 Flash 코드를 건드리지 않습니다. 최대 개수(보통 6개)를 넘기면 더 이상 추가할 수 없습니다.
- **데이터 워치포인트(`watch`, `rwatch`)**: "누군가 내 전역 버퍼의 17번째 바이트를 망가뜨리고 있다" 같은 메모리 오염 버그를 잡을 때 결정적입니다.

> [!TIP]
> 매번 같은 명령을 입력하는 수고를 줄이려면 프로젝트에 `.gdbinit`을 두고 `gdb -x .gdbinit build/firmware.elf`로 실행하세요. `monitor reset halt`, `load`, `thbreak main`, `continue`를 자동화할 수 있습니다.

---

## 16.4 현대적 워크플로: probe-rs, RTT, defmt

OpenOCD + GDB 조합은 강력하지만 설정 파일이 복잡하고, Rust/C++ 프로젝트에서 플래싱과 로그 확인을 한 번에 처리하기에는 번거로운 면이 있습니다. 최근 임베디드 생태계(특히 Rust와 모던 C/C++)에서는 **`probe-rs`**가 빠르게 표준 도구로 자리 잡고 있습니다.

### 1. probe-rs로 단일 명령 플래싱 + 로그 + 백트레이스

```bash
# 칩 이름을 지정해 펌웨어 빌드, 플래싱, RTT 로그 수신, 패닉 백트레이스까지 한 번에 수행
cargo run --release

# ELF 파일(C 프로젝트 포함)을 직접 플래싱하고 실행
probe-rs run --chip STM32F411RETx build/firmware.elf

# 칩에 연결해 특정 메모리 주소 읽기 (OpenOCD 불필요)
probe-rs read --chip STM32F411RETx b32 0x40020814 1
```

### 2. 로그 출력 방식 비교: UART vs SWO(ITM) vs RTT

| 방식 | 추가 핀 필요 여부 | 속도 및 CPU 부하 | 단방향/양방향 | 특징 |
|------|-------------------|------------------|---------------|------|
| **UART `printf`** | TX/RX (2핀) | 느림(115200bps 기준 약 11KB/s) | 양방향 | 별도 프로브 없이 USB-UART로 확인 가능 |
| **SWO / ITM** | `SWO` (1핀) | 빠름(수 Mbps) | MCU→PC 단방향 | Cortex-M3/M4/M7 지원(M0/M0+ 미지원) |
| **SEGGER RTT** | **추가 핀 0개** | **매우 빠름(메모리 복사 수준)** | 양방향 | SWD만으로 모든 Cortex-M에서 동작, ISR 내 사용 가능 |

RTT는 SRAM 안에 `Up Buffer`(MCU → PC)와 `Down Buffer`(PC → MCU) 링 버퍼를 두고, 디버그 프로브가 `AHB-AP`로 주기적으로 읽어 가는 방식입니다. MCU 입장에서는 SRAM에 바이트 몇 개를 복사하고 쓰기 포인터만 올리면 끝나므로 **ISR 안에서 로그를 남겨도 실시간성이 거의 깨지지 않습니다.**

여기에 Rust의 **`defmt`(deferred formatting)**를 결합하면 문자열 포맷팅 자체를 호스트 PC로 미룰 수 있습니다. MCU는 `"temp={=f32}C"` 문자열 대신 **4바이트 인덱스 ID와 원시 `f32` 값만** RTT 버퍼로 전송하므로 Flash 용량과 실행 시간이 극적으로 줄어듭니다.

```rust
// Rust + defmt + RTT 최소 사용 예
defmt::info!("I2C read ok: temp={=f32}C, hum={=u16}%", temp_c, hum_pct);
```

---

## 16.5 HardFault 역추적 실무

임베디드 개발자가 가장 자주 마주하는 치명적 예외는 `HardFault`입니다. 무조건 무한 루프(`while(1);`)로 멈춰 두면 원인을 알 수 없으므로, **개발 빌드에서는 반드시 Fault 상태 레지스터와 예외 스택 프레임을 캡처**해야 합니다.

Cortex-M3/M4/M7에서 핵심이 되는 레지스터(SCB 영역)는 다음과 같습니다.

| 레지스터 | 주소 | 확인 포인트 |
|----------|------|-------------|
| `HFSR` | `0xE000ED2C` | 비트 30(`FORCED`): 다른 Fault가 승격되어 `HardFault`가 됨 |
| `CFSR` | `0xE000ED28` | `UFSR`(상위 16비트: `UNDEFINSTR`, `INVSTATE`, `UNALIGNED`, `DIVBYZERO`), `BFSR`(중간 8비트: `PRECISERR`, `IMPRECISERR`), `MMFSR`(하위 8비트) |
| `BFAR` | `0xE000ED38` | `BFSR.BFARVALID == 1`일 때, 잘못된 메모리 접근을 일으킨 정확한 주소 |
| `MMFAR` | `0xE000ED34` | `MMFSR.MMARVALID == 1`일 때, MPU 위반 주소 |

예외가 발생하는 순간 하드웨어가 스택에 자동 푸시하는 8개 워드는 `[R0, R1, R2, R3, R12, LR, PC, xPSR]`입니다. 이 중 **`PC`**는 Fault를 일으킨 명령어 주소이고, **`LR`**은 직전 호출자 주소입니다.

```c
#include <stdint.h>

typedef struct {
    volatile uint32_t r0, r1, r2, r3, r12, lr, pc, psr;
} ExcFrame;

void hardfault_capture_c(ExcFrame *frame) {
    volatile uint32_t cfsr  = *(volatile uint32_t *)0xE000ED28UL;
    volatile uint32_t hfsr  = *(volatile uint32_t *)0xE000ED2CUL;
    volatile uint32_t bfar  = *(volatile uint32_t *)0xE000ED38UL;
    volatile uint32_t mmfar = *(volatile uint32_t *)0xE000ED34UL;

    (void)frame; (void)cfsr; (void)hfsr; (void)bfar; (void)mmfar;

    /* 디버거가 연결되어 있으면 즉시 정지시켜 스택/레지스터를 검사 */
    __asm volatile ("bkpt #0");
    while (1) { }
}

__attribute__((naked)) void HardFault_Handler(void) {
    __asm volatile (
        "tst lr, #4                \n" // EXC_RETURN 비트 2 확인 (MSP vs PSP)
        "ite eq                    \n"
        "mrseq r0, msp             \n"
        "mrsne r0, psp             \n"
        "b hardfault_capture_c     \n"
    );
}
```

이 코드가 `bkpt #0`에서 멈췄다면 GDB에서 `p/x *frame`으로 `pc`와 `lr`을 확인한 뒤, 다음 명령으로 정확한 소스 코드 줄 번호를 찾아냅니다.

```bash
arm-none-eabi-addr2line -e build/firmware.elf -f -C -p 0x08001A4C
```

```text
i2c_read_reg at src/drivers/i2c.c:84
```

> [!NOTE]
> `CFSR`에 `IMPRECISERR`(부정확한 버스 에러)가 뜨면 쓰기 버퍼 지연 때문에 `frame->pc`가 실제 문제 줄보다 몇 명령어 뒤에 찍힙니다. 이때는 부팅 초기에 `SCnSCB->ACTLR`의 `DISDEFWBUF` 비트를 `1`로 설정해 쓰기 버퍼를 끄면 `PRECISERR`로 바뀌어 정확한 줄을 잡을 수 있습니다.

---

## 16.6 로직 애널라이저와 오실로스코프 활용

디버거가 CPU 내부의 "소프트웨어 진실"을 보여 준다면, **로직 애널라이저(Logic Analyzer)**와 **오실로스코프**는 핀 밖으로 나오는 "전기적 진실"을 보여 줍니다.

- **로직 애널라이저**: 8~16채널의 디지털 `0`/`1` 상태를 고속으로 샘플링해 I2C, SPI, UART 프로토콜로 디코딩합니다. (저가형 24MHz FX2LP 보드 + 오픈소스 `sigrok/PulseView` 또는 Saleae Logic 2 추천)
- **오실로스코프**: 실제 전압 레벨, 상승/하강 시간(RC 시정수), 노이즈, 링잉, 전원 강하(Brown-out) 같은 **아날로그 현상**을 측정합니다.

### 1. 샘플링 속도 원칙

신호의 변화를 왜곡 없이 보려면 **통신 클럭 주파수의 최소 4~10배 이상**으로 샘플링해야 합니다.

- I2C 400 kHz (Fast Mode) → 최소 4 MHz 이상 권장 (여유 있게 8~16 MHz)
- SPI 8 MHz → 24 MHz 로직 애널라이저로는 엣지 타이밍이 빠듯하므로 50~100 MHz 이상 필요

### 2. I2C / SPI 파형에서 가장 먼저 볼 것

1. **I2C NACK 발생**: MCU가 7비트 주소를 보냈는데 9번째 클럭에서 `SDA`가 LOW로 당겨지지 않으면(HIGH 유지), 슬레이브 주소가 7비트/8비트 시프트 실수이거나 전원/풀업 저항/배선 문제입니다.
2. **I2C 상승 시간(Rise Time) 부족**: 오실로스코프에서 `SCL`/`SDA`가 네모 파형이 아니라 둥근 상어 지느러미 모양이라면 풀업 저항이 너무 크거나(예: 47kΩ) 버스 정전용량이 과다한 것입니다. (3.3V 400kHz 기준 보통 2.2kΩ~4.7kΩ)
3. **SPI `CPOL` / `CPHA` 불일치**: 데이터가 1비트씩 밀려 읽히거나 짝수/홀수 바이트가 깨진다면 `CS` 하강 직전의 `SCLK` 유휴 레벨(`CPOL`)과 어느 엣지에서 `MISO`/`MOSI`가 변하는지(`CPHA`)를 센서 데이터시트와 1:1로 대조하세요.

### 3. 디버거 없는 초정밀 프로파일링: GPIO 토글 기법

ISR 실행 시간이나 제어 루프의 지터(Jitter)를 측정할 때는 여분의 GPIO 핀 하나를 로직 애널라이저에 물리고 진입/탈출 시점에 토글하는 것이 가장 정확하고 부하가 적습니다(단 수 나노초).

```c
void TIM2_IRQHandler(void) {
    GPIOC->BSRR = (1U << 13);        // 측정 핀 HIGH (진입)
    /* 실제 제어 및 필터 연산 */
    process_control_loop();
    GPIOC->BSRR = (1U << (13 + 16)); // 측정 핀 LOW (탈출)
}
```

PulseView에서 HIGH 구간의 폭을 측정하면 평균 실행 시간은 물론 최악 실행 시간(WCET)까지 한눈에 파악할 수 있습니다.

---

## 16.7 실무에서 자주 겪는 디버깅 함정

1. **SWD 핀을 일반 GPIO로 재설정해 버림(벽돌 현상)**: 부팅 코드에서 `PA13`/`PA14`를 일반 출력으로 바꿔 버리면 다음부터 디버거가 붙지 않습니다. 복구하려면 `NRST` 핀을 누른 상태에서 OpenOCD `connect_assert_srst`로 연결하거나 `BOOT0` 핀을 HIGH로 묶어 시스템 부트로더 모드로 부팅한 뒤 전체 소거(Mass Erase)하세요.
2. **저전력 모드(SLEEP/STOP)에서 디버거 연결 끊김**: MCU가 `WFI`로 클럭을 끄면 디버그 블록도 멈춥니다. STM32 기준 `DBGMCU->CR` 레지스터에 `DBG_SLEEP`/`DBG_STOP`/`DBG_STANDBY` 비트를 켜 두면 디버거 연결이 유지됩니다.
3. **최적화(`-O2`/`-Os`)로 인한 `<optimized out>`**: 지역 변수가 레지스터에만 머물다 사라져 GDB에서 값이 보이지 않을 수 있습니다. 디버깅이 필요하면 `-Og`(디버깅 친화 최적화) 빌드를 별도로 두거나, 의심되는 변수만 일시적으로 `volatile`로 선언하세요.
4. **워치독으로 인한 디버깅 중 리셋**: 브레이크포인트에서 멈춘 동안 워치독 카운터가 0이 되어 칩이 리셋됩니다. 디버그 빌드에서는 `DBGMCU->APB1FZ` 등으로 **디버거 정지 시 워치독도 함께 멈추도록(`DBG_IWDG_STOP`)** 설정합니다.

---

## 요약

- ARM Cortex-M의 **SWD(2핀)**와 `AHB-AP`는 CPU를 멈추지 않고도 메모리에 접근할 수 있게 해 주며, 이는 **RTT** 초고속 로깅의 기반이 됩니다.
- **OpenOCD + GDB**는 하드웨어 브레이크포인트(`hbreak`), 데이터 워치포인트(`watch`), 주변장치 레지스터 조회의 정석 도구이며, **`probe-rs` + `defmt`**는 플래싱·로깅·백트레이스를 단일 명령으로 통합합니다.
- `HardFault`는 `CFSR`/`HFSR`/`BFAR`과 예외 스택 프레임(`PC`, `LR`)을 캡처하고 `addr2line`으로 역추적하면 원인을 빠르게 좁힐 수 있습니다.
- 소프트웨어 디버거로 보이지 않는 타이밍, I2C NACK, 풀업 지연, ISR 실행 시간은 **로직 애널라이저, 오실로스코프, GPIO 토글**로 검증합니다.

---

## 연습문제

1. **OpenOCD와 하드웨어 워치포인트 실습**: 전역 카운터 배열 `uint8_t buf[16]`의 `buf[8]`을 의도치 않게 덮어쓰는 버그 코드를 작성한 뒤, GDB의 `watch buf[8]`을 사용해 정확히 어떤 함수의 몇 번째 줄에서 값이 변경되는지 찾아보세요.
2. **HardFault 원인 분석**: 의도적으로 0으로 나누기(또는 정렬되지 않은 주소 접근/NULL 역참조) 코드를 실행해 `HardFault_Handler`를 발생시키고, `CFSR`, `BFAR`, `frame->pc` 값을 읽어 `arm-none-eabi-addr2line`으로 문제 위치를 복원하세요.
3. **ISR 실행 시간 프로파일링**: 타이머 인터럽트 진입/탈출에 `BSRR` 레지스터 기반 GPIO 토글을 추가하고, 로직 애널라이저(또는 오실로스코프)로 최적화 옵션 `-O0`과 `-O2`일 때 ISR 펄스 폭이 얼마나 달라지는지 측정해 비교하세요.
4. **RTT vs UART 부하 비교**: 1kHz 주기 타이머 안에서 짧은 상태 로그를 출력할 때 UART(`115200bps`) 블로킹 전송과 RTT(또는 `defmt`) 전송이 메인 루프 주기에 미치는 영향을 기록해 보세요.

---

[◀ 이전: 15장. embedded-hal과 Embassy 비동기 임베디드](ch15-embedded_hal과Embassy비동기임베디드.md) | [📖 목차](00-목차.md) | [다음: 17장. 펌웨어 신뢰성, 워치독, 부트로더와 OTA ▶](ch17-펌웨어신뢰성_워치독_부트로더와OTA.md)
