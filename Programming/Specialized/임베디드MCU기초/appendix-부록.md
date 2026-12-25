# 부록. 임베디드 실무 치트시트 및 트러블슈팅 가이드

[◀ 이전: 18장. 실전 스마트 온습도 모니터 노드 프로젝트](ch18-실전스마트온습도모니터노드프로젝트.md) | [📖 목차](00-목차.md)

---

현장에서 데이터시트를 뒤지며 자주 다시 확인하게 되는 **Cortex-M Fault 진단 체크리스트, UART/I2C/SPI 통신 비교표, 비트 연산 치트시트, 크로스 툴체인/디버그 명령어, 트러블슈팅 가이드**를 한곳에 모았습니다.

---

## A.1 Cortex-M Fault 진단 체크리스트

`HardFault`가 발생하면 아래 순서대로 SCB 레지스터와 스택 프레임을 확인합니다.

### 주요 Fault 레지스터 주소

| 레지스터 | 주소 | 설명 |
|----------|------|------|
| `SCB->HFSR` | `0xE000ED2C` | HardFault 상태 (`FORCED` 비트 30, `VECTTBL` 비트 1) |
| `SCB->CFSR` | `0xE000ED28` | `UFSR`(상위 16b) + `BFSR`(중간 8b) + `MMFSR`(하위 8b) |
| `SCB->MMFAR` | `0xE000ED34` | MemManage Fault 발생 주소 (`CFSR` 비트 7 `MMARVALID == 1`일 때 유효) |
| `SCB->BFAR` | `0xE000ED38` | BusFault 발생 주소 (`CFSR` 비트 15 `BFARVALID == 1`일 때 유효) |

### 자주 만나는 `CFSR` 비트 의미와 원인

| 비트 위치 | 이름 | 의미 | 흔한 원인 |
|-----------|------|------|-----------|
| `UFSR[0]` (비트 16) | `UNDEFINSTR` | 정의되지 않은 명령어 | 잘못된 함수 포인터 점프, 깨진 바이너리 |
| `UFSR[1]` (비트 17) | `INVSTATE` | 잘못된 실행 상태 | Thumb 비트(LSB=1)가 빠진 주소로 점프 |
| `UFSR[2]` (비트 18) | `INVPC` | 잘못된 `EXC_RETURN` | 스택 오버플로로 복귀 프레임 손상 |
| `UFSR[3]` (비트 19) | `NOCP` | FPU/코프로세서 미활성 | FPU 명령 실행 전 `CPACR` 미설정 |
| `UFSR[8]` (비트 24) | `UNALIGNED` | 정렬되지 않은 메모리 접근 | 패킹 구조체 포인터 캐스팅 등 |
| `UFSR[9]` (비트 25) | `DIVBYZERO` | 0으로 나누기 | `CCR.DIV_0_TRP` 활성 시 발생 |
| `BFSR[1]` (비트 9) | `PRECISERR` | 정확한 버스 에러 | NULL/잘못된 주소, **클럭 꺼진 주변장치 접근** |
| `BFSR[2]` (비트 10) | `IMPRECISERR` | 부정확한 버스 에러 | 쓰기 버퍼 지연(`ACTLR.DISDEFWBUF=1`로 정밀화) |
| `BFSR[4]` (비트 12) | `MSTKERR` | 예외 진입 스태킹 실패 | **스택 오버플로(MSP/PSP가 SRAM 밖으로 벗어남)** |
| `MMFSR[1]` (비트 1) | `DACCVIOL` | 데이터 MPU 위반 | NULL 포인터 역참조 또는 보호 영역 쓰기 |

### `EXC_RETURN` 빠른 확인

`HardFault_Handler` 진입 시 `LR` 값으로 예외 직전 상태를 구분합니다.

- `LR & 0x04 == 0`: `MSP` 사용 (핸들러 모드 또는 메인 스택)
- `LR & 0x04 != 0`: `PSP` 사용 (RTOS 태스크 등 스레드 모드)
- `LR & 0x10 == 0`: FPU 확장 스택 프레임 포함 (S0~S15, FPSCR 자동 푸시됨)

---

## A.2 UART vs I2C vs SPI 핵심 비교표

| 항목 | UART | I2C | SPI |
|------|------|-----|-----|
| 신호선 수 | 2선 (`TX`, `RX`) | 2선 (`SCL`, `SDA`) | 4선 (`SCLK`, `MOSI`, `MISO`, `CS`) |
| 동기/비동기 | 비동기 (공유 클럭 없음) | 동기 | 동기 |
| 통신 방향 | 전이중(Full-Duplex) | 반이중(Half-Duplex) | 전이중(Full-Duplex) |
| 전기적 구조 | Push-Pull | **Open-Drain (외부 풀업 필수)** | Push-Pull (`MISO`는 비선택 시 Hi-Z) |
| 일반 속도 | 9,600 ~ 1,000,000 bps | 100 kHz / 400 kHz / 1 MHz | 수 MHz ~ 수십 MHz |
| 다중 슬레이브 | 1:1 기본 (RS-485로 확장) | 7비트 주소 (최대 112개) | 슬레이브별 `CS` 핀 1개씩 필요 |
| 응답 확인(ACK) | 없음 (프로토콜 레벨 구현) | 매 바이트마다 ACK/NACK 비트 | 없음 |
| 대표 용도 | 디버그 콘솔, GPS, 모뎀, 부트로더 | 온습도·가속도 센서, OLED, EEPROM | SD카드, NOR Flash, LCD, 고속 ADC |
| 최빈 장애 원인 | 보드레이트/오실레이터 오차 | 풀업 저항 누락, 7/8비트 주소 혼동, 버스 고착 | `CPOL`/`CPHA` 모드 불일치, `CS` 타이밍 |

---

## A.3 비트 연산 및 레지스터 제어 치트시트

| 작업 | C 관용구 | 설명 |
|------|----------|------|
| 비트 `n` 세트(1) | `reg \|= (1U << n);` | 다른 비트 보존 |
| 비트 `n` 클리어(0) | `reg &= ~(1U << n);` | 다른 비트 보존 |
| 비트 `n` 토글 | `reg ^= (1U << n);` | 상태 반전 |
| 비트 `n` 읽기 | `(reg >> n) & 1U` | `0` 또는 `1` 반환 |
| 비트 필드 쓰기 | `reg = (reg & ~(mask << pos)) \| ((val & mask) << pos);` | Read-Modify-Write |
| 원자적 GPIO SET | `GPIOA->BSRR = (1U << n);` | ISR 경합 없이 1 설정 |
| 원자적 GPIO RESET | `GPIOA->BSRR = (1U << (n + 16U));` | ISR 경합 없이 0 설정 |
| 리틀엔디안 u16 조합 | `(uint16_t)buf[0] \| ((uint16_t)buf[1] << 8)` | 정렬 오류 없는 안전한 변환 |
| 빅엔디안 u16 조합 | `((uint16_t)buf[0] << 8) \| (uint16_t)buf[1]` | 네트워크/센서 표준 |
| 2의 거듭제곱 정렬 올림 | `(x + (align - 1U)) & ~(align - 1U)` | 버퍼/스택/VTOR 정렬 |

> [!TIP]
> 부호 있는 정수 `1 << 31`은 C 표준에서 **미정의 동작(UB)**입니다. 비트 시프트에는 항상 부호 없는 접미사 **`1U << n`**(또는 64비트일 때 `1ULL << n`)을 사용하세요.

---

## A.4 크로스 툴체인 & 디버그 명령어 치트시트

### GNU ARM Embedded Toolchain

```bash
# 섹션별 Flash/RAM 사용량 요약 (.text + .data = Flash, .data + .bss = RAM)
arm-none-eabi-size build/firmware.elf

# 주소 -> 소스 파일 및 줄 번호 역추적 (HardFault 분석)
arm-none-eabi-addr2line -e build/firmware.elf -f -C -p 0x08001A4C

# 크기 큰 심볼 상위 20개 정렬 (Flash/RAM 다이어트)
arm-none-eabi-nm --size-sort --reverse-sort --print-size build/firmware.elf | head -n 20

# ELF -> 순수 바이너리(.bin) / Intel HEX 변환
arm-none-eabi-objcopy -O binary build/firmware.elf build/firmware.bin
arm-none-eabi-objcopy -O ihex   build/firmware.elf build/firmware.hex

# 역어셈블리(어셈블리 + C 소스 병기)
arm-none-eabi-objdump -d -S build/firmware.elf > build/firmware.lst
```

### OpenOCD / GDB / probe-rs

```bash
# OpenOCD 실행 (GDB 포트 3333, Telnet 포트 4444)
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg

# OpenOCD 단발 플래싱 및 리셋
openocd -f openocd.cfg -c "program build/firmware.elf verify reset exit"

# probe-rs로 빌드 없이 ELF 즉시 플래싱 + RTT 로그 수신
probe-rs run --chip STM32F411RETx build/firmware.elf

# probe-rs로 특정 주변장치 메모리 직접 읽기
probe-rs read --chip STM32F411RETx b32 0x40020814 1

# Rust 임베디드 크기 확인 (cargo-binutils)
cargo size --release -- -A
```

---

## A.5 자주 겪는 증상별 트러블슈팅 가이드

| 증상 | 의심 원인 | 해결 방법 |
|------|-----------|-----------|
| 디버거 연결 실패 (`No target connected`) | 배선/VTref 불량, SWD 핀 재매핑, 저전력 모드 | `NRST` 연결 + `connect_assert_srst`, `BOOT0=HIGH`로 Mass Erase |
| 주변장치 레지스터에 써도 값이 계속 `0` | 해당 주변장치 **버스 클럭(RCC)** 미활성 | `RCC->AHB1ENR` / `APB1ENR` / `APB2ENR` 먼저 세트 |
| `-O0`에선 되는데 `-O2`에서 무한 대기 | 공유 변수/레지스터에 `volatile` 누락 | 하드웨어 레지스터·ISR 공유 플래그에 `volatile` 또는 원자 연산 적용 |
| I2C가 항상 NACK 반환 | 7/8비트 주소 혼동, 풀업 누락, 전원 미인가 | 로직 애널라이저로 주소 바이트 확인, 2.2~4.7kΩ 풀업 확인 |
| 인터럽트가 딱 1번만 실행되고 멈춤 | ISR 내부에서 **Pending 비트 미클리어** | `EXTI->PR`, `TIM->SR` 등 해당 플래그를 규칙에 맞게 클리어 |
| 부트로더 점프 직후 `HardFault` | `SCB->VTOR` 미재배치, 앱 링커 `ORIGIN` 불일치, SysTick 미정지 | 점프 전 인터럽트/SysTick 비활성화, `VTOR = app_vec_addr` + `__DSB(); __ISB();` |
| UART 한글/문자가 외계어로 출력 | 보드레이트 불일치, `HSE_VALUE`/PLL 설정 오차 | `SYSCLK` 실제 주파수 확인 및 GPIO에 클럭 출력(MCO)으로 검증 |
| 저전력 모드에서 깨어난 뒤 타이밍 2배 이상 느림 | STOP 복귀 후 시스템 클럭이 내부 RC(HSI)로 복귀 | 웨이크업 직후 PLL/클럭 재설정 함수 호출 |
| Rust 빌드 시 `out of memory` 링커 에러 | `memory.x` Flash/RAM 크기 불일치, `defmt` 미사용 `format!` 남발 | `cargo size`로 비대한 심볼 확인, `opt-level = "s"`/`"z"`, `lto = true` |

---

## A.6 추천 학습 자료 및 공식 문서

- **ARM 공식 문서**: *ARMv7-M Architecture Reference Manual*, *ARMv6-M Architecture Reference Manual*, Joseph Yiu의 *The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors*
- **실리콘 벤더 문서**: 사용 중인 MCU의 **Datasheet**(전기적 특성·핀맵)과 **Reference Manual**(레지스터 맵·클럭 트리), **Errata Sheet**(칩 하드웨어 버그 목록 — 상용 개발 필수)
- **임베디드 Rust 생태계**: *The Embedded Rust Book*, `embedded-hal` 공식 문서, `embassy.dev`, `probe.rs`, `defmt.ferrous-systems.com`
- **도구 및 표준**: OpenOCD User's Guide, sigrok/PulseView 문서, *Barr Group Embedded C Coding Standard*

---

[◀ 이전: 18장. 실전 스마트 온습도 모니터 노드 프로젝트](ch18-실전스마트온습도모니터노드프로젝트.md) | [📖 목차](00-목차.md)
