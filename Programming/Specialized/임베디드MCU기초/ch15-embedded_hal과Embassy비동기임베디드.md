# 15장. embedded-hal과 Embassy 비동기 임베디드

[◀ 이전: 14장. 임베디드 Rust와 no_std 환경 구축](ch14-임베디드Rust와no_std환경구축.md) | [📖 목차](00-목차.md) | [다음: 16장. 하드웨어 디버깅: SWD, OpenOCD, 로직 애널라이저 ▶](ch16-하드웨어디버깅_SWD_OpenOCD_로직애널라이저.md)

---

임베디드 C에서 가장 번거로운 작업 중 하나는 MCU를 STM32에서 nRF52나 ESP32로 바꿀 때 센서 드라이버 코드를 다시 작성하는 일이다. Rust 생태계는 **`embedded-hal` 1.0** 트레이트 표준으로 이 문제를 해결한다. 나아가 **Embassy** 비동기 프레임워크는 별도의 RTOS 태스크 스택을 쪼개지 않고도 Rust의 `async`/`await` 상태 머신으로 다중 동시 작업을 초저전력으로 수행하게 해 준다. 이 장에서는 `embedded-hal` 기반 칩 독립 드라이버 작성법과 Embassy 실전 패턴을 익힌다.

---

## 15.1 `embedded-hal` 1.0 트레이트 설계

`embedded-hal` 1.0은 특정 벤더(STM32, nRF, RP2040, ESP32)에 의존하지 않는 하드웨어 인터페이스 규격이다.

| 모듈 / 트레이트 | 핵심 메서드 | 역할 |
| :--- | :--- | :--- |
| `digital::OutputPin` | `set_high()`, `set_low()` | 디지털 출력 제어 |
| `digital::InputPin` | `is_high()`, `is_low()` | 디지털 입력 읽기 |
| `delay::DelayNs` | `delay_ns()`, `delay_us()`, `delay_ms()` | 정밀 블로킹 지연 |
| `i2c::I2c` | `read()`, `write()`, `write_read()` | I2C 버스 트랜잭션 |
| `spi::SpiDevice` | `transaction()`, `write()`, `transfer()` | CS(Chip Select) 관리 포함 SPI 장치 |
| `pwm::SetDutyCycle` | `set_duty_cycle()`, `max_duty_cycle()` | PWM 듀티 제어 |

> [!IMPORTANT]
> `embedded-hal` 1.0에서는 **`SpiBus`**(공유 버스)와 **`SpiDevice`**(CS 핀까지 포함한 단일 슬레이브)를 명확히 구분한다. 센서 드라이버 크레이트를 작성할 때는 `SpiBus`가 아니라 **`SpiDevice`**를 제네릭 바운드로 받아야 여러 센서가 하나의 SPI 버스를 안전하게 공유할 수 있다.

---

## 15.2 칩 독립 I2C 센서 드라이버 작성 (SHT3x 예시)

아래 코드는 STM32든 nRF52든 RP2040이든 **`I2c`와 `DelayNs`만 구현되어 있으면 그대로 동작**하는 온습도 센서 드라이버다.

```rust
use embedded_hal::{delay::DelayNs, i2c::I2c};

pub const SHT3X_ADDR: u8 = 0x44;

#[derive(Debug, Clone, Copy)]
pub struct Measurement {
    pub temp_x100: i16, // 24.53°C -> 2453
    pub hum_x100: u16,  // 55.12%  -> 5512
}

#[derive(Debug)]
pub enum Error<E> {
    I2c(E),
    CrcMismatch,
}

pub struct Sht3x<I2C> {
    i2c: I2C,
    addr: u8,
}

impl<I2C: I2c> Sht3x<I2C> {
    pub fn new(i2c: I2C, addr: u8) -> Self {
        Self { i2c, addr }
    }

    pub fn read_once<D: DelayNs>(
        &mut self,
        delay: &mut D,
    ) -> Result<Measurement, Error<I2C::Error>> {
        // 단발 측정, High Repeatability 명령 (0x2400)
        self.i2c.write(self.addr, &[0x24, 0x00]).map_err(Error::I2c)?;
        delay.delay_ms(15);

        let mut buf = [0u8; 6];
        self.i2c.read(self.addr, &mut buf).map_err(Error::I2c)?;

        if crc8(&buf[0..2]) != buf[2] || crc8(&buf[3..5]) != buf[5] {
            return Err(Error::CrcMismatch);
        }

        let raw_t = u16::from_be_bytes([buf[0], buf[1]]) as i32;
        let raw_h = u16::from_be_bytes([buf[3], buf[4]]) as u32;

        // T(°C) = -45 + 175 * raw / 65535 (x100 정수 스케일)
        let temp_x100 = (-4500 + (17500 * raw_t) / 65535) as i16;
        let hum_x100 = ((10000 * raw_h) / 65535) as u16;

        Ok(Measurement { temp_x100, hum_x100 })
    }
}

fn crc8(data: &[u8]) -> u8 {
    let mut crc: u8 = 0xFF;
    for &byte in data {
        crc ^= byte;
        for _ in 0..8 {
            crc = if (crc & 0x80) != 0 {
                (crc << 1) ^ 0x31
            } else {
                crc << 1
            };
        }
    }
    crc
}
```

이 드라이버는 단 하나의 `unsafe`도, 단 하나의 벤더 특정 레지스터도 포함하지 않는다.

---

## 15.3 왜 RTOS 대신 Embassy 비동기 임베디드인가?

전통적인 선점형 RTOS는 태스크마다 독립된 고정 크기 스택을 할당해야 한다. 반면 **Embassy**는 Rust 컴파일러가 `async fn`을 **정확한 크기의 상태 머신(Future)**으로 변환해 단일 메인 스택에서 협력적으로 스케줄링한다.

| 비교 항목 | FreeRTOS (선점형 스레드) | Embassy (`async`/`await`) |
| :--- | :--- | :--- |
| 태스크 메모리 모델 | 태스크당 고정 스택 할당 (추정치) | Future 상태 머신 (컴파일 타임 정확 계산) |
| 컨텍스트 스위칭 | PendSV + 전체 레지스터 저장/복원 | `poll()` 함수 호출 수준 |
| 대기 중 전력 소모 | `Idle` 태스크 틱리스 설정 필요 | 기본으로 **WFE(Wait For Event)** 저전력 수면 |
| DMA / 인터럽트 연동 | 콜백 + 세마포어/알림 직접 연결 | `uart.read(&mut buf).await`처럼 직관적 |
| 동시 취소 / 타임아웃 | 직접 상태 플래그 관리 | `select()` / `with_timeout()` 한 줄 처리 |
| 선점 실행 | 하드웨어 우선순위 즉시 선점 | 다중 우선순위 `InterruptExecutor` 지원 |

```mermaid
flowchart LR
    EX["Embassy Executor"] -->|"Ready 큐 poll"| T1["sensor_task Future"]
    EX -->|"Ready 큐 poll"| T2["led_task Future"]
    T1 -->|"Timer::after().await -> Pending"| HW["HW Timer / DMA IRQ"]
    HW -->|"Waker.wake()"| EX
    EX -->|"대기 태스크 없으면"| WFE["CPU WFE 저전력 수면"]
```

---

## 15.4 Embassy 실전 예제: 태스크, 채널, 타임아웃

아래 예제는 **Embassy**(`embassy-executor`, `embassy-time`, `embassy-sync`, `embassy-stm32`)를 사용해 센서 측정 태스크와 로거 태스크가 채널로 통신하고, LED 하트비트를 동시에 깜박이는 구조다.

```rust
#![no_std]
#![no_main]

use defmt::info;
use defmt_rtt as _;
use embassy_executor::Spawner;
use embassy_stm32::gpio::{Level, Output, Speed};
use embassy_sync::blocking_mutex::raw::CriticalSectionRawMutex;
use embassy_sync::channel::Channel;
use embassy_time::{Duration, Ticker, Timer};
use panic_probe as _;

#[derive(Clone, Copy)]
struct Sample {
    seq: u32,
    temp_x100: i16,
}

/* 최대 8개 샘플을 보관하는 무할당(no-heap) 비동기 채널 */
static SAMPLE_CH: Channel<CriticalSectionRawMutex, Sample, 8> = Channel::new();

#[embassy_executor::task]
async fn heartbeat_task(mut led: Output<'static>) {
    let mut ticker = Ticker::every(Duration::from_millis(500));
    loop {
        led.toggle();
        ticker.next().await;
    }
}

#[embassy_executor::task]
async fn sensor_task() {
    let mut ticker = Ticker::every(Duration::from_secs(1));
    let mut seq: u32 = 0;

    loop {
        ticker.next().await;
        seq = seq.wrapping_add(1);

        // 실제 환경에서는 embedded-hal-async 기반 I2C read().await 호출
        let sample = Sample {
            seq,
            temp_x100: 2450 + (seq % 10) as i16,
        };

        if SAMPLE_CH.try_send(sample).is_err() {
            info!("Channel full, dropped seq={=u32}", seq);
        }
    }
}

#[embassy_executor::main]
async fn main(spawner: Spawner) {
    let p = embassy_stm32::init(Default::default());
    info!("Embassy runtime started");

    let led = Output::new(p.PC13, Level::High, Speed::Low);
    spawner.spawn(heartbeat_task(led)).unwrap();
    spawner.spawn(sensor_task()).unwrap();

    // 메인 루프는 채널 수신을 비동기로 대기
    loop {
        let s = SAMPLE_CH.receive().await;
        info!(
            "RX seq={=u32}, temp={=i16}.{=i16:02} C",
            s.seq,
            s.temp_x100 / 100,
            (s.temp_x100 % 100).abs()
        );
        Timer::after(Duration::from_millis(10)).await;
    }
}
```

> [!TIP]
> `Timer::after()`는 상대 지연(FreeRTOS의 `vTaskDelay`와 유사)이고, **`Ticker::every()`**는 누적 드리프트 없는 정밀 주기 타이머(FreeRTOS의 `vTaskDelayUntil`과 유사)다.

---

## 15.5 `embassy-futures::select`와 `with_timeout`

비동기 임베디드의 진가는 **경쟁(Race) 조건과 타임아웃을 한 줄로 표현**할 때 드러난다. 예를 들어 "버튼이 눌리거나 5초 타임아웃이 지나면 즉시 깨어나기"를 다음처럼 작성한다.

```rust
use embassy_futures::select::{select, Either};
use embassy_time::{with_timeout, Duration, TimeoutError, Timer};

async fn wait_button_or_timeout(
    btn: &mut embassy_stm32::exti::ExtiInput<'_>,
) {
    match select(btn.wait_for_falling_edge(), Timer::after(Duration::from_secs(5))).await {
        Either::First(()) => info!("Button pressed!"),
        Either::Second(()) => info!("Idle timeout (5s)"),
    }
}

async fn read_with_deadline<F, T>(fut: F) -> Result<T, TimeoutError>
where
    F: core::future::Future<Output = T>,
{
    with_timeout(Duration::from_millis(200), fut).await
}
```

`select()`는 먼저 완료된 쪽이 선택되는 순간 **아직 끝나지 않은 다른 Future를 자동으로 드롭(취소)**하므로, 타이머 정리나 상태 플래그 누락 버그가 구조적으로 생기지 않는다.

---

## 15.6 C + FreeRTOS와 Rust + Embassy 선택 기준

| 상황 | 권장 스택 |
| :--- | :--- |
| 기존 벤더 SDK(STM32Cube, ESP-IDF) 및 C 팀 역량 중심 | C + FreeRTOS |
| 기능 안전 인증(ISO 26262 등) 레거시 툴체인 필수 | C + FreeRTOS (또는 인증 Rust 컴파일러 Ferrocene) |
| 신규 저전력 IoT 센서 노드, 메모리 제약이 큰 MCU | **Rust + Embassy** |
| 다중 프로토콜(BLE/UART/I2C) 동시 처리와 높은 신뢰성 요구 | **Rust + Embassy** |

---

## 요약

- **`embedded-hal` 1.0**은 `OutputPin`, `DelayNs`, `I2c`, `SpiDevice` 등 벤더 독립 트레이트를 표준화하여 드라이버 재사용성을 극대화한다.
- SPI 드라이버는 CS 제어를 포함하는 **`SpiDevice`** 트레이트를 기준으로 작성해야 다중 슬레이브 버스를 안전하게 공유할 수 있다.
- **Embassy**는 고정 태스크 스택 없이 `async`/`await` 상태 머신과 **WFE 자동 수면**으로 적은 RAM과 초저전력을 달성한다.
- 정밀 주기에는 **`Ticker::every()`**, 동시 이벤트 경쟁에는 **`select()`**, 작업 시간 제한에는 **`with_timeout()`**을 사용한다.

## 연습문제

1. `Sht3x` 드라이버를 `embedded_hal_async::i2c::I2c`와 `embedded_hal_async::delay::DelayNs` 기반의 `async fn read_once` 버전으로 변환해 보라.
2. Embassy 예제에 `sensor_task`보다 낮은 주기의 `display_task`(2초 주기)를 추가하고, `embassy_sync::signal::Signal`로 최신 온도 값만 덮어쓰는 방식으로 전달해 보라.
3. `select()`를 사용해 버튼 입력이 3초 동안 없으면 LED를 끄고, 눌릴 때마다 3초 타이머를 재시작하는 절전 상태 표시 로직을 작성해 보라.
4. FreeRTOS 3개 태스크(스택 각 1KB) 구조와 동일한 동작을 Embassy로 구현하고, `cargo size`로 `.bss` 영역 크기를 비교해 보라.

---

[◀ 이전: 14장. 임베디드 Rust와 no_std 환경 구축](ch14-임베디드Rust와no_std환경구축.md) | [📖 목차](00-목차.md) | [다음: 16장. 하드웨어 디버깅: SWD, OpenOCD, 로직 애널라이저 ▶](ch16-하드웨어디버깅_SWD_OpenOCD_로직애널라이저.md)
