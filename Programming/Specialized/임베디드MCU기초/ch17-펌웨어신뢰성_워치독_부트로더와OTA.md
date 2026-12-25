# 17장. 펌웨어 신뢰성, 워치독, 부트로더와 OTA

[◀ 이전: 16장. 하드웨어 디버깅: SWD, OpenOCD, 로직 애널라이저](ch16-하드웨어디버깅_SWD_OpenOCD_로직애널라이저.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 스마트 온습도 모니터 노드 프로젝트 ▶](ch18-실전스마트온습도모니터노드프로젝트.md)

---

실험실 책상 위에서 10분 동안 잘 도는 펌웨어와, 공장이나 옥외에서 3년 동안 무중단으로 버티는 펌웨어는 완전히 다른 수준의 엔지니어링을 요구합니다. 현장의 MCU는 언제든 전원 강하, 정전기 방전(ESD), I2C 버스 고착, 네트워크 단절, 업데이트 도중 정전 같은 최악의 상황을 맞닥뜨립니다.

이 장에서는 펌웨어가 스스로 이상을 감지하고 복구하게 만드는 **워치독(IWDG/WWDG)**과 **리셋 원인 진단**, 그리고 원격지에서도 벽돌(Brick) 위험 없이 펌웨어를 갱신하는 **A/B 듀얼 슬롯 부트로더, CRC32 무결성 검증, 자동 롤백 OTA 아키텍처**를 설계합니다.

---

## 17.1 현장 펌웨어의 신뢰성 원칙

신뢰성 높은 임베디드 시스템은 "버그가 절대 없을 것"이라고 가정하지 않습니다. 대신 다음 세 가지 방어선을 겹쳐 둡니다.

1. **예방**: 정적 분석, 스택 오버플로 감지, `volatile`/원자적 접근 준수, 타임아웃 없는 무한 대기(`while (!flag);`) 전면 금지.
2. **감지 및 격리**: 하드웨어 워치독, CRC32 체크섬, 브라운아웃 감지기(BOR), Fault 핸들러 로그 기록.
3. **자동 복구**: 이상 발생 시 안전 상태(Fail-Safe) 출력으로 전환 후 리셋, 부팅 실패 시 이전 정상 펌웨어로 자동 롤백.

---

## 17.2 독립 워치독(IWDG)과 윈도 워치독(WWDG)

**워치독 타이머(Watchdog Timer)**는 일정 시간 안에 소프트웨어가 "아직 정상 동작 중"이라는 신호(Feed / Kick / Refresh)를 주지 않으면 MCU 전체를 강제 하드웨어 리셋하는 장치입니다.

| 구분 | IWDG (Independent Watchdog) | WWDG (Window Watchdog) |
|------|-----------------------------|------------------------|
| 클럭 소스 | 별도 내부 저속 RC(LSI, 예: ~32kHz) | 시스템 APB 클럭(PCLK) |
| 메인 클럭 정지 시 동작 | **동작함(독립 클럭)** | 동작 안 함 |
| 리프레시 조건 | 만료 전 아무 때나 | **허용된 시간 창(Window) 내부에서만** |
| 리셋 직전 인터럽트 | 없음 | 조기 경고 인터럽트(EWI) 지원 |
| 주 용도 | 전체 시스템 행업 복구 | 너무 빠르거나 느린 비정상 루프 감지 |

### 잘못된 워치독 사용법 vs 올바른 헬스 체크 패턴

가장 흔한 안티패턴은 **100ms 타이머 인터럽트 안에서 무조건 워치독을 리프레시하는 것**입니다. 이렇게 하면 메인 제어 태스크나 센서 태스크가 데드락에 빠져 죽어도 타이머 ISR만 살아 있으면 워치독이 평생 리셋되지 않습니다.

올바른 방법은 각 핵심 태스크가 자신의 임무를 정상 완료할 때마다 비트마스크(Health Flag)를 세우고, **감시자(Supervisor) 루프가 모든 비트가 켜졌을 때만** 워치독을 갱신한 뒤 비트를 지우는 것입니다.

```c
#include <stdint.h>
#include <stdbool.h>

#define HEALTH_SENSOR_TASK  (1U << 0)
#define HEALTH_COMMS_TASK   (1U << 1)
#define HEALTH_UI_TASK      (1U << 2)
#define HEALTH_ALL          (HEALTH_SENSOR_TASK | HEALTH_COMMS_TASK | HEALTH_UI_TASK)

static volatile uint32_t g_health_bits = 0;

/* 각 태스크는 실제 작업(I2C 읽기, 프레임 송신 등)이 성공한 직후에만 호출 */
void watchdog_report_alive(uint32_t task_bit) {
    /* 멀티태스크/ISR 환경에서는 크리티컬 섹션 보호 */
    __disable_irq();
    g_health_bits |= task_bit;
    __enable_irq();
}

/* STM32 IWDG 리프레시 (키 레지스터에 0xAAAA 기록) */
static inline void iwdg_kick(void) {
    IWDG->KR = 0xAAAAU;
}

void watchdog_supervisor_tick(void) {
    uint32_t bits;
    __disable_irq();
    bits = g_health_bits;
    if ((bits & HEALTH_ALL) == HEALTH_ALL) {
        g_health_bits = 0;
        __enable_irq();
        iwdg_kick();
    } else {
        __enable_irq();
        /* 일부 태스크가 응답하지 않으면 의도적으로 kick 하지 않아 리셋 유도 */
    }
}
```

### 부팅 직후 리셋 원인(`RCC->CSR`) 기록하기

워치독으로 리셋이 일어났다면 원격 진단 로그나 EEPROM/Backup SRAM에 **왜 리셋되었는지** 남겨야 합니다.

```c
typedef enum {
    RESET_POWER_ON = 0,
    RESET_PIN,
    RESET_SOFTWARE,
    RESET_IWDG,
    RESET_BROWNOUT,
    RESET_UNKNOWN
} ResetReason;

ResetReason read_and_clear_reset_reason(void) {
    uint32_t csr = RCC->CSR;
    ResetReason reason = RESET_UNKNOWN;

    if (csr & RCC_CSR_IWDGRSTF)      reason = RESET_IWDG;
    else if (csr & RCC_CSR_BORRSTF)  reason = RESET_BROWNOUT;
    else if (csr & RCC_CSR_SFTRSTF)  reason = RESET_SOFTWARE;
    else if (csr & RCC_CSR_PINRSTF)  reason = RESET_PIN;
    else if (csr & RCC_CSR_PORRSTF)  reason = RESET_POWER_ON;

    /* 다음 부팅 시 플래그가 누적되지 않도록 반드시 클리어 */
    RCC->CSR |= RCC_CSR_RMVF;
    return reason;
}
```

---

## 17.3 브라운아웃 감지기(BOR)와 안전 상태

배터리 전압이 서서히 떨어져 MCU 동작 전압 경계(예: 1.8V~2.1V)에 걸치면, 코어가 오동작하면서 플래시에 쓰레기 값을 쓰거나 엉뚱한 주소로 점프할 수 있습니다. 이를 막는 하드웨어가 **BOR(Brown-Out Reset)**입니다.

- 옵션 바이트(Option Bytes)에서 전원 사양(예: 3.3V 시스템이라면 2.7V)에 맞는 BOR 레벨을 활성화합니다.
- 리셋 직후에는 모터 PWM, 히터 릴레이, 밸브 같은 모든 액추에이터 제어 핀이 **안전 상태(OFF/High-Z + 외부 풀다운 저항)**를 유지하도록 회로를 설계해야 합니다.

---

## 17.4 플래시 파티션과 A/B 듀얼 슬롯 부트로더

원격 업데이트(OTA) 중 전원이 끊겨도 기기가 벽돌이 되지 않으려면 **실행 중인 펌웨어 영역을 직접 덮어쓰지 않아야 합니다.** 대표적인 안전한 레이아웃이 **A/B 듀얼 슬롯(Dual-Slot / Ping-Pong)** 구조입니다.

```mermaid
flowchart LR
    Boot["Bootloader\n0x08000000 (32KB)\n검증 & 점프만 담당"]
    Meta["Metadata / Boot Ctrl\n0x08008000 (32KB)\n활성 슬롯, 부팅 카운트"]
    SlotA["Slot A (Active App)\n0x08010000 (224KB)\nHeader + App Binary"]
    SlotB["Slot B (Staging/Backup)\n0x08048000 (224KB)\nHeader + New Binary"]

    Boot --> Meta
    Boot --> SlotA
    Boot --> SlotB
```

### 이미지 헤더와 CRC32 무결성 검증

각 슬롯의 앞부분(예: 256바이트, 벡터 테이블 정렬 고려)에 고정 크기 헤더를 두어 부트로더가 이미지의 유효성을 기계적으로 검증하게 합니다.

```c
#include <stdint.h>

#define FW_MAGIC 0x4D435542UL /* "MCUB" */

typedef struct __attribute__((packed)) {
    uint32_t magic;         // FW_MAGIC
    uint32_t version;       // 예: 0x00010200 (v1.2.0)
    uint32_t image_size;    // 헤더 이후 순수 바이너리 바이트 크기
    uint32_t image_crc32;   // 페이로드의 CRC32
    uint32_t header_crc32;  // 위 필드들의 CRC32
} ImageHeader;
```

표준 IEEE 802.3 CRC32(다항식 `0xEDB88320`)는 코드가 짧고 RAM을 거의 쓰지 않으며 플래시 비트 오류나 다운로드 끊김을 99.9999% 이상 검출합니다.

```c
uint32_t crc32_update(uint32_t crc, const uint8_t *data, uint32_t len) {
    crc = ~crc;
    for (uint32_t i = 0; i < len; i++) {
        crc ^= data[i];
        for (uint32_t b = 0; b < 8; b++) {
            uint32_t mask = -(crc & 1U);
            crc = (crc >> 1) ^ (0xEDB88320UL & mask);
        }
    }
    return ~crc;
}
```

> [!IMPORTANT]
> **무결성(CRC32)과 진본성(Signature)은 다릅니다.** CRC32는 통신 노이즈나 플래시 손상은 잡아 주지만 악의적인 펌웨어 변조는 막지 못합니다. 인터넷에 연결된 상용 제품이라면 부트로더에 **비대칭 서명 검증(Ed25519 또는 ECDSA-P256)**을 반드시 추가하고, 공개키는 부트로더 영역에 읽기 전용으로 박아 두세요.

---

## 17.5 부트로더에서 애플리케이션으로 안전하게 점프하기

부트로더가 검증을 마치고 `Slot A`의 애플리케이션(예: 벡터 테이블 시작 주소 `0x08010100`)으로 점프할 때는 **CPU 상태를 "막 리셋된 것 같은 깨끗한 상태"로 정리**해야 합니다. 이를 소홀히 하면 앱이 부팅하자마자 `HardFault`가 발생합니다.

```c
#include <stdint.h>

typedef void (*AppEntry)(void);

void jump_to_application(uint32_t app_vec_addr) {
    uint32_t app_sp    = *(volatile uint32_t *)(app_vec_addr + 0U);
    uint32_t app_reset = *(volatile uint32_t *)(app_vec_addr + 4U);

    /* 1. 스택 포인터가 유효한 SRAM 범위인지 방어 검사 */
    if ((app_sp & 0x2FFE0000UL) != 0x20000000UL) {
        return; /* 손상된 이미지: 점프 거부 */
    }

    /* 2. 모든 인터럽트 비활성화 및 SysTick 중지 */
    __disable_irq();
    SysTick->CTRL = 0;
    SysTick->LOAD = 0;
    SysTick->VAL  = 0;

    /* 3. NVIC 인터럽트 Enable/Pending 클리어 */
    for (uint32_t i = 0; i < 8; i++) {
        NVIC->ICER[i] = 0xFFFFFFFFUL;
        NVIC->ICPR[i] = 0xFFFFFFFFUL;
    }

    /* 4. 벡터 테이블을 애플리케이션 주소로 재배치 */
    SCB->VTOR = app_vec_addr;
    __DSB();
    __ISB();

    /* 5. MSP를 앱의 초기 스택 포인터로 교체 후 Reset_Handler 호출 */
    __set_MSP(app_sp);
    AppEntry entry = (AppEntry)app_reset;
    entry();

    while (1) { }
}
```

> [!WARNING]
> **앱 링커 스크립트(`FLASH` ORIGIN)도 반드시 일치시켜야 합니다.** 예를 들어 헤더가 `0x08010000`부터 `0x100`바이트라면, 애플리케이션 링커 스크립트의 `FLASH` 시작 주소는 `0x08010100`이어야 하며, 벡터 테이블(`VTOR`)이 128/256/512바이트 정렬 조건을 만족해야 합니다.

---

## 17.6 OTA 상태 머신과 자동 롤백

새 펌웨어가 CRC 검증을 통과해 부팅에 성공하더라도, 막상 실행해 보니 **센서 초기화 실패로 멈추거나 서버에 접속하지 못하는 논리 버그**가 있을 수 있습니다. 이런 "부팅은 되는데 쓸 수 없는 펌웨어"를 자동으로 되돌리려면 **Confirm(확정) 메커니즘 + 부팅 시도 카운터**를 사용합니다.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> DOWNLOADING: 새 버전 수신 시작
    DOWNLOADING --> STAGED: CRC32/서명 검증 통과
    DOWNLOADING --> IDLE: 전송 실패/오류
    STAGED --> PENDING_VERIFY: 부트로더가 새 슬롯으로 부팅 (tries = 3)
    PENDING_VERIFY --> CONFIRMED: 앱이 자가진단 성공 후 Confirm 기록
    PENDING_VERIFY --> PENDING_VERIFY: 리셋/워치독 발생 (tries--)
    PENDING_VERIFY --> ROLLBACK: tries == 0
    ROLLBACK --> CONFIRMED: 이전 정상 슬롯으로 복귀
```

1. **다운로드**: 실행 중인 앱이 `Slot B`(비활성 슬롯)에 새 펌웨어를 청크 단위로 쓰고, 전체 CRC32/서명을 검증한 뒤 메타데이터에 `state = STAGED`를 기록하고 리셋합니다.
2. **시험 부팅**: 부트로더는 `STAGED`를 보면 상태를 `PENDING_VERIFY`, `tries = 3`으로 바꾸고 `Slot B`로 점프합니다.
3. **확정 또는 롤백**: 새 펌웨어가 핵심 기능(주변장치 자가진단, 서버 통신 등)을 통과하면 메타데이터에 `CONFIRMED`를 씁니다. 반대로 3번 연속 크래시나 워치독 리셋이 발생하면 부트로더가 `tries == 0`을 감지하고 자동으로 `Slot A`로 되돌립니다.

---

## 17.7 실무 함정 체크리스트

- **부팅 직후 워치독 타임아웃**: 부트로더에서 CRC32 계산이나 플래시 섹터 소거(수백 ms~수 초 소요)를 할 때 IWDG가 이미 켜져 있다면 작업 중간에 리셋될 수 있습니다. 루프 안에서 적절히 `iwdg_kick()`을 호출하세요.
- **플래시 쓰기 중 전원 차단**: 메타데이터 섹터를 **이중 버퍼(Ping-Pong 2섹터 + 시퀀스 번호 + CRC)**로 두면, 메타데이터 갱신 도중 정전이 와도 직전 정상 레코드로 안전하게 복구됩니다.
- **부트로더 수정 불가 원칙**: 부트로더는 현장에서 자기 자신을 덮어쓰지 않는 것이 원칙입니다. 따라서 부트로더는 최대한 작고 단순하게(통신 스택, RTOS 제외) 유지하고 철저히 검증하세요.
- **다운그레이드 공격 방지**: 보안이 중요한 시스템에서는 `new_header.version > current_version` 조건을 검사해 취약한 구버전으로의 강제 롤백을 차단합니다.

---

## 요약

- **IWDG**는 독립 클럭(LSI)으로 전체 시스템 행업을, **WWDG**는 허용 시간 창 검사로 타이밍 이상을 감지합니다. 태스크별 **헬스 비트마스크**를 확인한 뒤에만 워치독을 갱신하세요.
- 부팅 직후 `RCC->CSR`로 **리셋 원인**을 기록하고 클리어해야 현장에서 발생하는 간헐적 리셋의 원인을 추적할 수 있습니다.
- **A/B 듀얼 슬롯 부트로더**는 실행 중인 펌웨어를 건드리지 않고 새 이미지를 받아 **CRC32/서명 검증** 후 점프합니다. 점프 전 인터럽트·SysTick 정리와 `SCB->VTOR` 재배치가 필수입니다.
- **Confirm + 부팅 카운터 기반 롤백**은 논리 버그가 있는 펌웨어가 배포되었을 때 원격지 기기를 자동으로 정상 상태로 복구합니다.

---

## 연습문제

1. **헬스 체크 기반 워치독 구현**: 센서 읽기 루틴과 UART 보고 루틴 2개가 있는 프로젝트에 비트마스크 기반 `watchdog_report_alive()`를 적용하고, 한쪽 루틴에 의도적 무한 루프를 넣어 IWDG가 리셋을 일으킨 뒤 부팅 시 `RESET_IWDG`가 출력되는지 확인하세요.
2. **링커 스크립트 분할**: 사용 중인 보드의 플래시 메모리를 `BOOTLOADER(32KB)` + `APP(나머지)`로 나누고, 앱의 `FLASH` 시작 주소와 `SCB->VTOR`를 수정해 부트로더에서 앱으로 점프시켜 보세요.
3. **CRC32 검증기 작성**: 호스트 PC용 Python 스크립트로 빌드된 `app.bin` 앞에 `ImageHeader`를 붙여 패킹하고, MCU 부트로더가 이를 읽어 CRC32를 검증하도록 연결한 뒤, 바이너리의 임의의 1바이트를 변조해 부팅이 거부되는지 테스트하세요.
4. **롤백 시나리오 테스트**: 메타데이터에 `state`와 `boot_tries`를 저장하고, `Slot B`의 테스트 펌웨어가 `confirm()`을 호출하지 않고 리셋되도록 만들어 3회 실패 후 자동으로 `Slot A`로 복귀하는 과정을 검증하세요.

---

[◀ 이전: 16장. 하드웨어 디버깅: SWD, OpenOCD, 로직 애널라이저](ch16-하드웨어디버깅_SWD_OpenOCD_로직애널라이저.md) | [📖 목차](00-목차.md) | [다음: 18장. 실전 스마트 온습도 모니터 노드 프로젝트 ▶](ch18-실전스마트온습도모니터노드프로젝트.md)
