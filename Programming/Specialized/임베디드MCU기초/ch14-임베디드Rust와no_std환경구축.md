# 14장. 임베디드 Rust와 no_std 환경 구축

[◀ 이전: 13장. RTOS 동기화: 큐, 뮤텍스, ISR 통신](ch13-RTOS동기화_큐_뮤텍스_ISR통신.md) | [📖 목차](00-목차.md) | [다음: 15장. embedded-hal과 Embassy 비동기 임베디드 ▶](ch15-embedded_hal과Embassy비동기임베디드.md)

---

C 언어는 임베디드 개발의 사실상 표준이지만, 널 포인터 역참조, 버퍼 오버플로, 데이터 레이스, 미초기화 레지스터 접근 같은 버그를 컴파일러가 막아주지 못한다. **Rust**는 가비지 컬렉터나 런타임 오버헤드 없이 **소유권(Ownership)**과 **타입 시스템**으로 이러한 메모리·동시성 버그를 컴파일 타임에 차단한다. 이 장에서는 표준 라이브러리(`std`)가 없는 베어메탈 MCU 환경(`#![no_std]`)을 구축하고, `cortex-m-rt`, `memory.x`, `probe-rs`, `defmt`를 이용해 첫 번째 펌웨어를 빌드·플래시·로깅하는 전체 워크플로를 다룬다.

---

## 14.1 왜 임베디드에서 Rust인가?

| 비교 항목 | 임베디드 C (C11) | 임베디드 Rust (`no_std`) |
| :--- | :--- | :--- |
| 런타임 오버헤드 | 없음 | 없음 (Zero-cost Abstraction) |
| 메모리 안전성 | 개발자 규율과 정적 분석기에 의존 | 컴파일 타임 소유권·빌림 검사 |
| 데이터 레이스 방지 | 수동 임계 영역/뮤텍스 관리 | `Send`/`Sync` + 타입 기반 `Mutex<RefCell<T>>` |
| 주변장치 상태 표현 | 런타임 플래그, 주석 문서 | **타입스테이트(Typestate)** 패턴으로 컴파일 타임 검증 |
| 빌드·의존성 관리 | CMake/Makefile 파편화 | `cargo` 단일 생태계 (`crates.io`) |
| 기존 자산 연동 | 기본 | `extern "C"`, `bindgen`으로 기존 C 드라이버 호출 가능 |

### `std`와 `core`의 차이

일반 OS 환경의 Rust는 파일 시스템, 스레드, 힙 할당기, 네트워킹을 포함하는 `std` 크레이트를 링크한다. 반면 베어메탈 MCU에는 OS가 없으므로, OS에 의존하지 않는 최소 핵심부 **`core`**만 사용하는 `#![no_std]` 모드로 컴파일한다.

- 사용 가능: 기본 타입, 슬라이스, `Option`, `Result`, 이터레이터, 제네릭, 트레이트
- 사용 불가: `std::fs`, `std::net`, `std::thread`, `std::io`
- 선택 사용: 힙 할당기가 있는 경우 `alloc` (`Vec`, `String`), 없는 경우 **`heapless`** (`heapless::Vec<u8, 64>`)

---

## 14.2 크로스 컴파일 타겟과 툴체인 설치

ARM Cortex-M 코어별로 Rust 타겟 트리플이 다르다.

| MCU 예시 | 코어 아키텍처 | Rust 타겟 트리플 |
| :--- | :--- | :--- |
| STM32F0 / G0, RP2040 | Cortex-M0 / M0+ | `thumbv6m-none-eabi` |
| STM32F1 / F2 | Cortex-M3 | `thumbv7m-none-eabi` |
| STM32F4 / G4 (FPU 사용) | Cortex-M4F | `thumbv7em-none-eabihf` |
| STM32H7 (배정밀도 FPU) | Cortex-M7F | `thumbv7em-none-eabihf` |
| nRF52840 | Cortex-M4F | `thumbv7em-none-eabihf` |
| STM32U5 / nRF5340 | Cortex-M33 | `thumbv8m.main-none-eabihf` |

STM32F411(Cortex-M4F) 기준으로 타겟과 플래싱/디버깅 도구 `probe-rs`를 설치한다.

```bash
# 1. Cortex-M4F(하드웨어 FPU) 타겟 추가
rustup target add thumbv7em-none-eabihf

# 2. 바이너리 크기 분석 및 objcopy 유틸리티
cargo install cargo-binutils
rustup component add llvm-tools-preview

# 3. 플래시·RTT 로깅·디버깅 통합 도구 (probe-rs)
cargo install probe-rs-tools --locked
```

> [!NOTE]
> 기존 OpenOCD + GDB 조합 대신 **`probe-rs`**를 사용하면 `cargo run` 한 번으로 빌드 → SWD 플래시 → RTT 실시간 로그 출력까지 단일 명령으로 처리할 수 있다.

---

## 14.3 프로젝트 디렉터리 구조와 설정 파일

```text
blinky-rust/
├── .cargo/
│   └── config.toml      # 기본 타겟, 링커 스크립트, probe-rs runner
├── Cargo.toml           # 의존성 및 release 최적화 옵션
├── build.rs             # memory.x를 링커 검색 경로에 복사
├── memory.x             # MCU Flash / RAM 메모리 맵
└── src/
    └── main.rs          # #![no_std], #![no_main] 진입점
```

### `Cargo.toml`

```toml
[package]
name = "blinky-rust"
version = "0.1.0"
edition = "2021"

[dependencies]
cortex-m = { version = "0.7", features = ["critical-section-single-core"] }
cortex-m-rt = "0.7"
panic-probe = { version = "0.3", features = ["print-defmt"] }
defmt = "0.3"
defmt-rtt = "0.4"
stm32f4xx-hal = { version = "0.21", features = ["stm32f411"] }

[profile.release]
debug = true         # defmt 및 디버거용 심볼 유지 (Flash 크기에는 영향 없음)
lto = true           # 링크 타임 최적화
opt-level = "s"      # 코드 크기 최적화 ("z"는 더 공격적)
codegen-units = 1
```

### `memory.x` (STM32F411CEU6: Flash 512KB, RAM 128KB)

```ld
MEMORY
{
  FLASH : ORIGIN = 0x08000000, LENGTH = 512K
  RAM   : ORIGIN = 0x20000000, LENGTH = 128K
}
```

### `build.rs`

```rust
use std::env;
use std::fs::File;
use std::io::Write;
use std::path::PathBuf;

fn main() {
    let out = &PathBuf::from(env::var_os("OUT_DIR").unwrap());
    File::create(out.join("memory.x"))
        .unwrap()
        .write_all(include_bytes!("memory.x"))
        .unwrap();
    println!("cargo:rustc-link-search={}", out.display());
    println!("cargo:rerun-if-changed=memory.x");
}
```

### `.cargo/config.toml`

```toml
[target.thumbv7em-none-eabihf]
runner = "probe-rs run --chip STM32F411CEUx"
rustflags = [
  "-C", "link-arg=-Tlink.x",
  "-C", "link-arg=-Tdefmt.x",
]

[build]
target = "thumbv7em-none-eabihf"
```

---

## 14.4 `#![no_std]` 진입점과 첫 번째 펌웨어

`src/main.rs`는 일반 `fn main()` 대신 `cortex-m-rt`의 `#[entry]` 매크로를 사용한다. 또한 `std`가 없으므로 패닉 핸들러(`panic_probe`)와 RTT 백엔드(`defmt_rtt`)를 명시적으로 링크해야 한다.

```rust
#![no_std]
#![no_main]

use cortex_m_rt::entry;
use defmt::info;
use defmt_rtt as _;
use panic_probe as _;

use stm32f4xx_hal::{
    pac,
    prelude::*,
};

#[entry]
fn main() -> ! {
    info!("STM32F411 Rust firmware boot");

    let dp = pac::Peripherals::take().unwrap();
    let cp = cortex_m::Peripherals::take().unwrap();

    // 클럭 설정: HSI(16MHz) -> SYSCLK 84MHz
    let rcc = dp.RCC.constrain();
    let clocks = rcc.cfgr.sysclk(84.MHz()).freeze();

    // PC13 핀을 Push-Pull 출력으로 설정
    let gpioc = dp.GPIOC.split();
    let mut led = gpioc.pc13.into_push_pull_output();

    // SysTick 기반 블로킹 딜레이
    let mut delay = cp.SYST.delay(&clocks);

    let mut count: u32 = 0;
    loop {
        led.set_low(); // Black Pill LED는 Active-Low
        delay.delay_ms(200);

        led.set_high();
        delay.delay_ms(800);

        count = count.wrapping_add(1);
        info!("Heartbeat count={=u32}", count);
    }
}
```

### 빌드 및 실행

```bash
cargo run --release
```

예상 출력:

```text
   Compiling blinky-rust v0.1.0
    Finished `release` profile [optimized + debuginfo] target(s) in 3.42s
     Running `probe-rs run --chip STM32F411CEUx target/thumbv7em-none-eabihf/release/blinky-rust`
      Erasing ✔ [00:00:00] [##################################] 16.00 KiB/16.00 KiB @ 48.20 KiB/s
  Programming ✔ [00:00:00] [##################################] 16.00 KiB/16.00 KiB @ 36.11 KiB/s
    Finished in 0.72s
0.000000 INFO  STM32F411 Rust firmware boot
1.000120 INFO  Heartbeat count=1
2.000240 INFO  Heartbeat count=2
```

---

## 14.5 임베디드 Rust의 핵심 추상화 3계층

임베디드 Rust 생태계는 하드웨어 접근을 명확한 계층으로 분리한다.

```mermaid
flowchart TB
    APP["애플리케이션 로직 (센서·제어·프로토콜)"]
    DRV["외부 디바이스 드라이버 크레이트 (embedded-hal 의존)"]
    HAL["HAL (stm32f4xx-hal, embassy-stm32 등)"]
    PAC["PAC (레지스터 맵, svd2rust 자동 생성)"]
    HW["MCU 하드웨어 레지스터 (MMIO)"]

    APP --> DRV
    APP --> HAL
    DRV --> HAL
    HAL --> PAC
    PAC --> HW
```

1. **PAC (Peripheral Access Crate)**: 제조사가 제공하는 SVD(System View Description) XML에서 `svd2rust`로 자동 생성한 레지스터 구조체다. `dp.GPIOA.odr.modify(...)`처럼 타입 안전한 비트필드 조작을 제공한다.
2. **HAL (Hardware Abstraction Layer)**: PAC를 감싸 `into_push_pull_output()` 같은 고수준 API와 **타입스테이트(Typestate)**를 제공한다.
   - `pac::Peripherals::take()`는 싱글톤으로 한 번만 `Some`을 반환한다.
   - `pc13.into_push_pull_output()`는 `pc13`의 소유권을 **소비(move)**하므로, 같은 핀을 실수로 입력과 출력으로 동시에 사용하는 버그가 컴파일되지 않는다.
3. **`embedded-hal` 트레이트 계층**: 칩 제조사에 무관한 공통 인터페이스(15장에서 자세히 다룸).

---

## 14.6 인터럽트와 전역 상태 안전 공유

`static mut` 전역 변수는 데이터 레이스를 유발할 수 있으므로 Rust에서는 `unsafe` 없이 접근할 수 없다. 대신 `critical_section::Mutex<RefCell<Option<T>>>` 패턴을 사용한다.

```rust
use core::cell::RefCell;
use critical_section::Mutex;
use stm32f4xx_hal::gpio::{Output, PushPull, PC13};

static LED: Mutex<RefCell<Option<PC13<Output<PushPull>>>>> =
    Mutex::new(RefCell::new(None));

// 초기화 시점 (main)
fn store_led(led: PC13<Output<PushPull>>) {
    critical_section::with(|cs| {
        LED.borrow(cs).replace(Some(led));
    });
}

// 인터럽트 핸들러 또는 다른 컨텍스트
fn toggle_led_safe() {
    critical_section::with(|cs| {
        if let Some(led) = LED.borrow(cs).borrow_mut().as_mut() {
            led.toggle();
        }
    });
}
```

`cs: CriticalSection` 토큰이 없으면 `LED.borrow(cs)`를 호출할 수 없도록 타입 시스템이 강제하므로, 임계 영역 밖에서의 실수 접근이 원천 차단된다.

---

## 14.7 `cargo-size`로 Flash/RAM 점유율 확인

```bash
cargo size --release -- -A
```

예상 출력:

```text
blinky-rust  :
section               size        addr
.vector_table          408   0x8000000
.text                 5140   0x8000198
.rodata                612   0x80015ac
.data                   12  0x20000000
.bss                  1064  0x2000000c
.uninit                  0  0x20000434
Total                 7236
```

`defmt`는 포맷 문자열 자체를 Flash에 넣지 않고 **문자열 인덱스 ID와 인자만 RTT 버퍼에 전송**하며, 호스트의 `probe-rs`가 ELF 심볼 테이블로 복원한다. 덕분에 Flash와 CPU 사이클을 C의 `printf`보다 훨씬 적게 사용한다.

---

## 요약

- 임베디드 Rust는 `#![no_std]`로 OS 의존성 없이 `core`만 사용하며, 소유권과 타입스테이트로 메모리·핀 충돌·데이터 레이스를 컴파일 타임에 방지한다.
- **`probe-rs` + `defmt`** 조합은 단일 `cargo run` 명령으로 빌드, SWD 플래싱, 초저오버헤드 RTT 로깅을 제공한다.
- `memory.x`, `build.rs`, `.cargo/config.toml` 세 파일로 타겟 메모리 맵과 링커 스크립트(`link.x`, `defmt.x`)를 정확히 연결한다.
- 공유 전역 상태는 `static mut` 대신 **`critical_section::Mutex<RefCell<Option<T>>>`**로 안전하게 보호한다.

## 연습문제

1. `blinky-rust` 프로젝트에서 `cargo size --release -- -A`로 `opt-level = "s"`, `"z"`, `"3"` 세 가지 설정의 `.text` 크기를 비교해 보라.
2. `let mut led = gpioc.pc13.into_push_pull_output();` 다음에 `let btn = gpioc.pc13.into_pull_up_input();`를 추가하고, 어떤 컴파일 에러 메시지가 나오는지 확인하라.
3. `heapless::Vec<u32, 16>`을 이용해 최근 16개의 하트비트 카운트를 저장하고, 가득 차면 비우면서 합계를 `defmt::info!`로 출력하도록 수정하라.
4. `defmt::panic!()` 또는 의도적인 `unwrap()` 실패를 발생시켜 `panic-probe`가 출력하는 백트레이스를 확인해 보라.

---

[◀ 이전: 13장. RTOS 동기화: 큐, 뮤텍스, ISR 통신](ch13-RTOS동기화_큐_뮤텍스_ISR통신.md) | [📖 목차](00-목차.md) | [다음: 15장. embedded-hal과 Embassy 비동기 임베디드 ▶](ch15-embedded_hal과Embassy비동기임베디드.md)
