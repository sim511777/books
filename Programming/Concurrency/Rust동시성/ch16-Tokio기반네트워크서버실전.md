# 16장. Tokio 기반 네트워크 서버 실전

[◀ 이전: 15장. 블로킹 작업과 백프레셔, 취소 안전성](ch15-블로킹작업과백프레셔_취소안전성.md) | [📖 목차](00-목차.md) | [다음: 17장. 디버깅, Loom, Tracing과 테스트 ▶](ch17-디버깅_Loom_Tracing과테스트.md)

---

지금까지 우리는 Future의 동작 원리, Tokio 런타임, 채널과 `select!`, `Pin`/`Unpin`, `Stream`, 그리고 백프레셔와 취소 안전성까지 비동기 Rust의 핵심 구성 요소를 모두 살펴보았습니다. 이제 이 퍼즐 조각들을 하나로 모아 **실제 프로덕션 환경에서 버틸 수 있는 네트워크 서버**를 직접 설계하고 구현해 볼 차례입니다.

TCP 서버를 처음 작성할 때는 `TcpListener::bind`로 소켓을 열고 `accept()` 루프를 돌리는 것만으로 충분해 보입니다. 그러나 실제 서비스에 투입하면 곧바로 다음 문제들을 마주합니다.

1. **TCP는 메시지 경계가 없는 바이트 스트림이다**: 한 번의 `read`로 메시지가 반만 올 수도, 두 개가 붙어서 올 수도 있습니다.
2. **연결 수 폭주와 느린 클라이언트**: 악의적이거나 비정상적으로 느린 클라이언트가 서버 메모리와 파일 디스크립터를 고갈시킬 수 있습니다.
3. **종료 시 데이터 유실**: 배포나 재시작으로 `SIGTERM`이 떨어졌을 때, 처리 중인 요청을 무작정 끊어 버리면 클라이언트가 에러를 받습니다.
4. **타임아웃과 자원 회수**: 응답하지 않는 피어(peer) 때문에 태스크가 영원히 대기하는 좀비 연결을 차단해야 합니다.

이 장에서는 **프레이밍(Framing)**, **연결 수 제한(`Semaphore`)과 타임아웃**, **우아한 종료(Graceful Shutdown)**, 그리고 **`tokio_util::codec`**을 활용한 깔끔한 프로토콜 추상화까지 단계별로 다룹니다.

---

## 16.1 실전 TCP 서버 아키텍처 개요

본격적인 코드 작성에 앞서, Tokio 기반 TCP 서버의 전체 구조를 먼저 그려 봅시다.

```mermaid
flowchart TD
    L["TcpListener (accept loop)"] --> S["Semaphore (최대 연결 수 제한)"]
    S --> T["tokio::spawn (연결별 태스크)"]
    T --> C["Framed<TcpStream, Codec> (프레이밍)"]
    C --> H["요청 핸들러 + 타임아웃"]
    SIG["Ctrl+C / SIGTERM"] --> CT["CancellationToken"]
    CT -.-> L
    CT -.-> T
    T --> TT["TaskTracker (완료 대기)"]
```

핵심 설계 원칙은 네 가지입니다.

- **Accept 루프 분리**: `listener.accept().await`은 최대한 가볍게 유지하고, 각 연결은 `tokio::spawn`으로 별도 태스크에 위임합니다.
- **동시 연결 상한(Admission Control)**: `Arc<Semaphore>`로 최대 동시 연결 수를 제한하여 메모리와 FD(File Descriptor) 고갈을 방지합니다.
- **명시적 프레이밍**: 원시 바이트 배열(`Vec<u8>`)을 직접 자르고 붙이는 대신, 길이 접두사(Length-Prefixed)나 줄바꿈 구분(Lines) 같은 명확한 프로토콜 계층을 둡니다.
- **협조적 종료(Cooperative Shutdown)**: `CancellationToken`으로 새 연결 수락을 멈추고, 기존 태스크들이 작업을 마무리하도록 `TaskTracker`로 기다립니다.

> [!NOTE]
> `Cargo.toml`에서 이 장의 예제들을 실행하려면 다음 의존성이 필요합니다.
> ```toml
> [dependencies]
> tokio = { version = "1.40", features = ["full"] }
> tokio-util = { version = "0.7", features = ["codec", "rt"] }
> bytes = "1.7"
> futures = "0.3"
> serde = { version = "1.0", features = ["derive"] }
> serde_json = "1.0"
> ```

---

## 16.2 TCP 바이트 스트림과 프레이밍(Framing)

TCP는 **연결 지향 바이트 스트림** 프로토콜입니다. 송신 측이 `write_all(b"HELLO")`와 `write_all(b"WORLD")`를 두 번 호출했더라도, 수신 측의 `read`는 다음과 같은 모든 형태로 데이터를 받을 수 있습니다.

- `"HE"` → `"LLOWO"` → `"RLD"` (쪼개져 도착)
- `"HELLOWORLD"` (합쳐져 도착)
- `"HELLO"` → `"WORLD"` (운 좋게 나뉘어 도착)

따라서 애플리케이션 계층에서는 반드시 **프레임(Frame) 경계**를 정의해야 합니다. 실무에서 자주 쓰이는 방식은 크게 세 가지입니다.

| 프레이밍 방식 | 장점 | 단점 | 대표 사례 |
| :--- | :--- | :--- | :--- |
| 구분자 기반 (`\n`, `\r\n`) | 사람이 읽기 쉽고 디버깅이 간편 | 페이로드에 구분자 포함 시 이스케이프 필요 | Redis RESP, SMTP, 줄 단위 로그 |
| 길이 접두사 (Length-Prefixed) | 임의의 바이너리 페이로드 전송 가능, 파싱이 빠름 | 사람이 직접 읽기 어려움 | gRPC(HTTP/2), PostgreSQL, 게임 프로토콜 |
| 고정 길이 (Fixed-Size) | 오프셋 계산이 단순, 할당 최소화 | 가변 길이 데이터에 비효율적 | 금융 전문 일부, 저수준 텔레메트리 |

### 수동 길이 접두사 프레이밍 구현

먼저 내부 동작을 확실히 이해하기 위해 **4바이트 빅엔디안 길이 헤더 + 페이로드** 형식을 `TcpStream`과 `BytesMut`로 직접 구현해 봅시다.

```text
+-------------------------------+-------------------------------+
|  Length (4 bytes, Big-Endian) |   Payload (Length bytes)      |
+-------------------------------+-------------------------------+
```

```rust
use bytes::{Buf, BufMut, Bytes, BytesMut};
use std::io;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;

const MAX_FRAME_LEN: usize = 64 * 1024; // DoS 방어용 64 KiB 상한

pub struct FrameConn {
    stream: TcpStream,
    buf: BytesMut,
}

impl FrameConn {
    pub fn new(stream: TcpStream) -> Self {
        Self {
            stream,
            buf: BytesMut::with_capacity(4096),
        }
    }

    /// 하나의 완전한 프레임을 읽습니다. EOF면 Ok(None)을 반환합니다.
    pub async fn read_frame(&mut self) -> io::Result<Option<Bytes>> {
        loop {
            // 1. 버퍼에 이미 완전한 프레임이 있는지 먼저 확인
            if let Some(frame) = self.try_parse_frame()? {
                return Ok(Some(frame));
            }

            // 2. 부족하면 소켓에서 더 읽음
            let n = self.stream.read_buf(&mut self.buf).await?;
            if n == 0 {
                if self.buf.is_empty() {
                    return Ok(None); // 정상 종료
                }
                return Err(io::Error::new(
                    io::ErrorKind::UnexpectedEof,
                    "불완전한 프레임 상태에서 연결 종료",
                ));
            }
        }
    }

    fn try_parse_frame(&mut self) -> io::Result<Option<Bytes>> {
        if self.buf.len() < 4 {
            return Ok(None);
        }

        let len = u32::from_be_bytes([self.buf[0], self.buf[1], self.buf[2], self.buf[3]]) as usize;
        if len > MAX_FRAME_LEN {
            return Err(io::Error::new(
                io::ErrorKind::InvalidData,
                format!("프레임 크기 초과: {len} > {MAX_FRAME_LEN}"),
            ));
        }

        if self.buf.len() < 4 + len {
            // 앞으로 필요한 만큼 버퍼를 미리 예약해 재할당을 줄임
            self.buf.reserve(4 + len - self.buf.len());
            return Ok(None);
        }

        self.buf.advance(4); // 헤더 소비
        let payload = self.buf.split_to(len).freeze();
        Ok(Some(payload))
    }

    /// 프레임을 길이 헤더와 함께 기록합니다.
    pub async fn write_frame(&mut self, data: &[u8]) -> io::Result<()> {
        if data.len() > MAX_FRAME_LEN {
            return Err(io::Error::new(
                io::ErrorKind::InvalidInput,
                "전송 프레임이 최대 크기를 초과했습니다",
            ));
        }

        let mut header = [0u8; 4];
        header.copy_from_slice(&(data.len() as u32).to_be_bytes());
        self.stream.write_all(&header).await?;
        self.stream.write_all(data).await?;
        self.stream.flush().await?;
        Ok(())
    }
}
```

> [!WARNING]
> **항상 프레임 최대 크기(`MAX_FRAME_LEN`)를 검증하세요.**
> 악의적인 클라이언트가 헤더에 `0xFFFF_FFFF`(4 GiB)를 보내면, 검증 없는 서버는 `reserve(4 GiB)`를 호출하다가 즉시 OOM(Out of Memory)으로 죽습니다.

---

## 16.3 `tokio_util::codec`으로 깔끔하게 추상화하기

수동 버퍼 관리는 원리를 이해하는 데 훌륭하지만, 실무에서는 `tokio_util::codec`의 `Decoder`, `Encoder` 트레이트와 `Framed` 래퍼를 사용하는 편이 훨씬 간결하고 안전합니다. `Framed<TcpStream, MyCodec>`은 `Stream`(수신)과 `Sink`(송신)를 동시에 구현하므로 14장에서 배운 스트림 조합기와 자연스럽게 연동됩니다.

JSON 메시지를 길이 접두사 프레임에 담아 주고받는 커스텀 `Codec`을 만들어 봅시다.

```rust
use bytes::{Buf, BufMut, BytesMut};
use serde::{Deserialize, Serialize};
use std::io;
use tokio_util::codec::{Decoder, Encoder};

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum Command {
    Ping,
    Echo { text: String },
    Pong,
    Echoed { text: String },
    Error { message: String },
}

pub struct JsonFrameCodec {
    max_len: usize,
}

impl JsonFrameCodec {
    pub fn new(max_len: usize) -> Self {
        Self { max_len }
    }
}

impl Decoder for JsonFrameCodec {
    type Item = Command;
    type Error = io::Error;

    fn decode(&mut self, src: &mut BytesMut) -> Result<Option<Self::Item>, Self::Error> {
        if src.len() < 4 {
            return Ok(None);
        }

        let len = u32::from_be_bytes([src[0], src[1], src[2], src[3]]) as usize;
        if len > self.max_len {
            return Err(io::Error::new(
                io::ErrorKind::InvalidData,
                format!("최대 프레임 크기 초과: {len}바이트"),
            ));
        }

        if src.len() < 4 + len {
            src.reserve(4 + len - src.len());
            return Ok(None);
        }

        src.advance(4);
        let raw = src.split_to(len);
        let cmd = serde_json::from_slice::<Command>(&raw)
            .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
        Ok(Some(cmd))
    }
}

impl Encoder<Command> for JsonFrameCodec {
    type Error = io::Error;

    fn encode(&mut self, item: Command, dst: &mut BytesMut) -> Result<(), Self::Error> {
        let payload = serde_json::to_vec(&item)
            .map_err(|e| io::Error::new(io::ErrorKind::InvalidData, e))?;
        if payload.len() > self.max_len {
            return Err(io::Error::new(
                io::ErrorKind::InvalidInput,
                "인코딩된 프레임이 너무 큽니다",
            ));
        }

        dst.reserve(4 + payload.len());
        dst.put_u32(payload.len() as u32);
        dst.extend_from_slice(&payload);
        Ok(())
    }
}
```

단순한 텍스트/바이너리 프레임이라면 직접 구현할 필요도 없이 `tokio_util::codec`에 기본 내장된 `LinesCodec`과 `LengthDelimitedCodec`을 바로 조합할 수 있습니다.

---

## 16.4 연결 제한, 타임아웃, 그리고 우아한 종료(Graceful Shutdown)

실무 서버가 반드시 갖춰야 할 세 가지 방어 장치를 통합한 전체 서버 예제를 작성해 봅시다.

1. **`Semaphore` 기반 연결 수 제한**: `acquire_owned().await`로 퍼밋을 획득하고, 연결 태스크 내부로 소유권을 `move`합니다. 태스크가 정상 종료되든 패닉하든 `Drop` 시점에 퍼밋이 자동 반환됩니다.
2. **유휴 타임아웃**: `tokio::time::timeout`으로 클라이언트 요청 대기가 일정 시간을 넘으면 연결을 정리합니다.
3. **우아한 종료**: `tokio_util::sync::CancellationToken`과 `tokio_util::task::TaskTracker`를 조합해 새 연결 수락을 중단하고, 진행 중인 모든 연결 태스크가 끝날 때까지 안전하게 대기합니다.

```rust
use futures::{SinkExt, StreamExt};
use std::io;
use std::sync::Arc;
use std::time::Duration;
use tokio::net::{TcpListener, TcpStream};
use tokio::sync::Semaphore;
use tokio::time::timeout;
use tokio_util::codec::Framed;
use tokio_util::sync::CancellationToken;
use tokio_util::task::TaskTracker;

const MAX_CONNECTIONS: usize = 1024;
const IDLE_TIMEOUT: Duration = Duration::from_secs(30);
const SHUTDOWN_TIMEOUT: Duration = Duration::from_secs(10);

pub async fn run_server(addr: &str, token: CancellationToken) -> io::Result<()> {
    let listener = TcpListener::bind(addr).await?;
    println!("[서버] {addr} 에서 대기 중 (최대 연결: {MAX_CONNECTIONS})");

    let limiter = Arc::new(Semaphore::new(MAX_CONNECTIONS));
    let tracker = TaskTracker::new();

    loop {
        // 연결 수 제한 퍼밋을 먼저 확보(백프레셔)하거나 종료 시그널에 즉시 반응
        let permit = tokio::select! {
            _ = token.cancelled() => {
                println!("[서버] 종료 신호 수신: 새 연결 수락을 중단합니다.");
                break;
            }
            res = limiter.clone().acquire_owned() => {
                match res {
                    Ok(permit) => permit,
                    Err(_) => break,
                }
            }
        };

        let accepted = tokio::select! {
            _ = token.cancelled() => {
                drop(permit);
                println!("[서버] 종료 신호 수신: accept 루프를 빠져나옵니다.");
                break;
            }
            res = listener.accept() => res,
        };

        match accepted {
            Ok((stream, peer_addr)) => {
                let child_token = token.child_token();
                tracker.spawn(async move {
                    // 태스크가 끝날 때 퍼밋이 자동으로 반납됨
                    let _permit = permit;
                    if let Err(err) = handle_connection(stream, child_token).await {
                        eprintln!("[연결 {peer_addr}] 오류 종료: {err}");
                    }
                });
            }
            Err(err) => {
                drop(permit);
                eprintln!("[서버] accept 오류: {err}");
                // EMFILE 등 일시적 리소스 고갈 시 CPU 스핀 방지
                tokio::time::sleep(Duration::from_millis(50)).await;
            }
        }
    }

    // 더 이상 새 태스크가 추적기에 추가되지 않음을 알림
    tracker.close();

    println!("[서버] 진행 중인 연결 {}개 종료 대기 중...", tracker.len());
    match timeout(SHUTDOWN_TIMEOUT, tracker.wait()).await {
        Ok(()) => println!("[서버] 모든 연결이 안전하게 종료되었습니다."),
        Err(_) => eprintln!("[서버] 종료 제한 시간({SHUTDOWN_TIMEOUT:?}) 초과!"),
    }

    Ok(())
}

async fn handle_connection(stream: TcpStream, token: CancellationToken) -> io::Result<()> {
    // Nagle 알고리즘 비활성화: 작은 요청-응답 지연 감소
    stream.set_nodelay(true)?;

    let mut framed = Framed::new(stream, JsonFrameCodec::new(64 * 1024));

    loop {
        let next_frame = tokio::select! {
            _ = token.cancelled() => {
                // 종료 전 클라이언트에 안내하거나 즉시 정상 종료
                return Ok(());
            }
            res = timeout(IDLE_TIMEOUT, framed.next()) => {
                match res {
                    Ok(Some(frame_res)) => frame_res?,
                    Ok(None) => return Ok(()), // 클라이언트가 FIN 전송
                    Err(_) => {
                        let _ = framed.send(Command::Error {
                            message: "유휴 시간 초과로 연결을 종료합니다.".into(),
                        }).await;
                        return Ok(());
                    }
                }
            }
        };

        let response = match next_frame {
            Command::Ping => Command::Pong,
            Command::Echo { text } => Command::Echoed { text },
            _ => Command::Error {
                message: "지원하지 않는 명령입니다.".into(),
            },
        };

        framed.send(response).await?;
    }
}
```

### OS 종료 시그널(`Ctrl+C` / `SIGTERM`) 연결

리눅스 컨테이너(Kubernetes 등) 환경에서는 `Ctrl+C`(`SIGINT`)뿐만 아니라 `SIGTERM`도 반드시 처리해야 합니다.

```rust
pub async fn shutdown_signal(token: CancellationToken) {
    let ctrl_c = async {
        tokio::signal::ctrl_c()
            .await
            .expect("Ctrl+C 핸들러 등록 실패");
    };

    #[cfg(unix)]
    let terminate = async {
        tokio::signal::unix::signal(tokio::signal::unix::SignalKind::terminate())
            .expect("SIGTERM 핸들러 등록 실패")
            .recv()
            .await;
    };

    #[cfg(not(unix))]
    let terminate = std::future::pending::<()>();

    tokio::select! {
        _ = ctrl_c => println!("[시그널] SIGINT 수신"),
        _ = terminate => println!("[시그널] SIGTERM 수신"),
    }

    token.cancel();
}
```

`main` 함수에서는 `shutdown_signal`을 별도 태스크로 띄워 두고 `run_server`를 실행합니다.

```rust
#[tokio::main]
async fn main() -> io::Result<()> {
    let token = CancellationToken::new();
    tokio::spawn(shutdown_signal(token.clone()));
    run_server("0.0.0.0:8080", token).await
}
```

실행 후 클라이언트를 붙였다가 `Ctrl+C`를 누르면 다음과 유사한 로그를 확인할 수 있습니다.

```text
[서버] 0.0.0.0:8080 에서 대기 중 (최대 연결: 1024)
[시그널] SIGINT 수신
[서버] 종료 신호 수신: accept 루프를 빠져나옵니다.
[서버] 진행 중인 연결 3개 종료 대기 중...
[서버] 모든 연결이 안전하게 종료되었습니다.
```

---

## 16.5 자주 저지르는 실수와 베스트 프랙티스

> [!TIP]
> **`accept` 루프 안의 `TCP_NODELAY`와 버퍼 풀링**
> RPC나 채팅처럼 작은 프레임을 빠르게 주고받는 서버에서는 `stream.set_nodelay(true)`가 p99 지연 시간을 수십 밀리초 줄여 줍니다. 반대로 대용량 파일 전송 위주라면 기본값을 유지하는 편이 패킷 수와 헤더 오버헤드를 줄입니다.

1. **`accept` 오류 시 즉시 `loop` 재진입 금지**: 파일 디스크립터 상한(`ulimit -n`)에 도달하면 `listener.accept()`가 에러를 즉시 반환하며 CPU 100%를 태우는 busy loop에 빠집니다. 짧은 백오프(`tokio::time::sleep`)를 넣으세요.
2. **읽기/쓰기 타임아웃을 항상 설정**: `read`는 클라이언트가 패킷을 안 보내면 영원히 멈춥니다. `write`도 상대방 수신 윈도우가 꽉 차면 멈춥니다. `timeout`으로 상한을 두지 않으면 느린 클라이언트 몇 개가 전체 `Semaphore` 퍼밋을 점유합니다.
3. **취소 안전성 재확인**: `tokio::select!` 분기 안에서 `framed.next()`는 취소 안전하지만, 프레임 절반만 읽은 뒤 버리는 직접 `read_exact` 코드는 취소 안전하지 않습니다. `Framed`처럼 내부 버퍼(`BytesMut`)를 보유한 구조를 사용해야 `select!`와 안전하게 결합할 수 있습니다.
4. **TLS 적용**: 평문 TCP는 사설망 테스트용일 뿐입니다. 프로덕션 환경에서는 `tokio-rustls`로 `TcpStream`을 감싼 `TlsStream<TcpStream>`을 그대로 `Framed`에 넘기면 프레이밍 코드를 한 줄도 고치지 않고 TLS를 적용할 수 있습니다.

---

## 요약

- TCP는 메시지 경계가 없는 바이트 스트림이므로, 구분자 기반 또는 길이 접두사 기반 **프레이밍**이 필수입니다.
- **최대 프레임 크기 검증**을 빠뜨리면 단 하나의 비정상 패킷으로 OOM이 발생할 수 있습니다.
- `tokio_util::codec`의 `Decoder`/`Encoder`와 `Framed`는 내부 버퍼를 안전하게 관리하고 `Stream`/`Sink` 인터페이스를 제공합니다.
- `Semaphore::acquire_owned`로 최대 동시 연결 수를 제한하고, `timeout`으로 유휴 연결을 회수합니다.
- `CancellationToken`과 `TaskTracker`를 조합하면 `SIGINT`/`SIGTERM` 수신 시 진행 중인 요청을 유실하지 않는 **우아한 종료(Graceful Shutdown)**를 구현할 수 있습니다.

## 연습문제

1. **줄바꿈 기반 프로토콜 변환**: `JsonFrameCodec`을 `LinesCodec`으로 교체하여 `nc 127.0.0.1 8080`으로 직접 `{"type":"ping"}`을 입력해 테스트할 수 있는 서버를 작성하세요. 최대 줄 길이는 4096바이트로 제한합니다.
2. **쓰기 타임아웃 추가**: `handle_connection`의 `framed.send(response).await?`에도 5초 쓰기 타임아웃을 적용하고, 느린 클라이언트가 응답을 읽지 않을 때 연결이 정상 정리되는지 테스트 코드를 작성해 검증하세요.
3. **읽기/쓰기 태스크 분리**: `framed.split()`을 사용하여 수신(Stream)과 송신(Sink)을 별도 태스크로 분리하고, 서버가 클라이언트의 요청과 무관하게 10초마다 `Command::Ping` 하트비트를 보내도록 확장하세요.
4. **통합 종료 테스트**: 서버를 `127.0.0.1:0`으로 바인딩하고, 느린 요청을 보낸 직후 `token.cancel()`을 호출했을 때 진행 중이던 응답이 정상 도착한 뒤 서버 `JoinHandle`이 종료되는 `#[tokio::test]`를 작성하세요.

---

[◀ 이전: 15장. 블로킹 작업과 백프레셔, 취소 안전성](ch15-블로킹작업과백프레셔_취소안전성.md) | [📖 목차](00-목차.md) | [다음: 17장. 디버깅, Loom, Tracing과 테스트 ▶](ch17-디버깅_Loom_Tracing과테스트.md)
