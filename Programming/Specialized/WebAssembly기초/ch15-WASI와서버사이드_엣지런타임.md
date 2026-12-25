# 15장. WASI와 서버사이드·엣지 런타임

[◀ 이전: 14장. WASM 바이너리 크기 최적화](ch14-WASM바이너리크기최적화.md) | [📖 목차](00-목차.md) | [다음: 16장. 컴포넌트 모델과 WIT 인터페이스 ▶](ch16-컴포넌트모델과WIT인터페이스.md)

---

지금까지는 브라우저 안에서 실행되는 WebAssembly를 중심으로 살펴보았습니다. 그러나 WebAssembly의 빠른 콜드 스타트, 플랫폼 독립성, 그리고 강력한 메모리 샌드박스는 **서버사이드 마이크로서비스, 플러그인 시스템, 그리고 엣지(Edge) 컴퓨팅**에서도 매우 매력적입니다. 브라우저가 없는 환경에서 WASM 모듈이 파일, 소켓, 시계, 난수 같은 운영체제 자원에 안전하게 접근하도록 정의한 표준 시스템 인터페이스가 바로 **WASI(WebAssembly System Interface)**입니다.

이 장에서는 컨테이너와 WASI의 차이, WASI Preview 1과 Preview 2(0.2)의 핵심 변화, **`wasmtime`**을 이용한 빌드·실행·Capability 기반 권한 제어, Rust/C++의 WASI 타깃 컴파일, 그리고 Cloudflare Workers·Fastly Compute 같은 엣지 런타임 활용 패턴을 다룹니다.

---

## 15.1 왜 서버와 엣지에서 WebAssembly를 쓰는가?

Docker 컨테이너는 호스트 OS 커널을 공유하면서 프로세스를 격리하지만, 여전히 수십~수백 MB의 이미지와 수백 ms~수 초의 기동 시간을 요구합니다. 반면 WASM + WASI 모듈은 **수십 KB~수 MB의 바이너리 크기와 1 ms 미만의 콜드 스타트**를 달성합니다.

```mermaid
flowchart TB
    subgraph VM["가상 머신 (VM)"]
        V1["앱 + 런타임 + 라이브러리"]
        V2["게스트 OS 커널"]
        V3["하이퍼바이저"]
    end

    subgraph CTR["컨테이너 (Docker)"]
        C1["앱 + 런타임 + 라이브러리"]
        C2["호스트 OS 커널 공유 (cgroups/namespaces)"]
    end

    subgraph WASM["WASM + WASI"]
        W1["순수 WASM 모듈 (아키텍처 무관)"]
        W2["WASM 런타임 (Wasmtime / WasmEdge 등)"]
    end
```

| 비교 항목 | 컨테이너 (Docker) | WASI 모듈 |
|---|---|---|
| 콜드 스타트 | 수백 ms ~ 수 초 | **1 ms 미만 ~ 수 ms** |
| 아티팩트 크기 | 수십 MB ~ 수백 MB | **수십 KB ~ 수 MB** |
| 이식성 | OS/CPU 아키텍처별 이미지 필요 (amd64/arm64) | **단일 바이너리로 어디서나 실행** |
| 권한 모델 | 기본적 시스템콜 노출 후 seccomp 등으로 제한 | **기본 거부(Deny-by-default) Capability 기반** |
| 적합한 용도 | 레거시 서버, DB, 복잡한 데몬 | 엣지 함수, 서버리스, 서드파티 플러그인 실행 |

---

## 15.2 WASI Preview 1 vs Preview 2 (0.2)

WASI는 단순한 POSIX 흉내가 아니라 **권한 기반(Capability-based) 보안**을 핵심 철학으로 삼습니다. 모듈은 자신이 임포트하고 호스트가 명시적으로 넘겨준 핸들(디렉터리, 소켓, HTTP 클라이언트 등) 외에는 어떤 자원에도 접근할 수 없습니다.

### Preview 1 (`wasi_snapshot_preview1`) → Preview 2 (`wasip2` / 0.2)

| 구분 | WASI Preview 1 (`wasm32-wasip1`) | WASI Preview 2 (`wasm32-wasip2`) |
|---|---|---|
| 인터페이스 정의 | C 스타일 저수준 함수 집합 (ABI) | **WIT(WebAssembly Interface Types)** 기반 컴포넌트 모델 |
| 주요 지원 영역 | CLI, 기본 파일 I/O, 환경변수, 시계, 난수 | CLI, 파일시스템, **HTTP(`wasi:http`), 소켓(`wasi:sockets`), 스트림** |
| 타입 표현 | 정수/포인터(선형 메모리 직접 규약) | 문자열, 레코드, 리스트, 리소스 등 고수준 타입 |
| 호환성 | 거의 모든 기존 런타임 지원 | Wasmtime 최신, JCO, Spin, wasmCloud 등 적극 지원 |

> [!NOTE]
> Rust 1.78+부터 기존 `wasm32-wasi` 타깃 이름이 **`wasm32-wasip1`**으로 명확히 정리되었고, 컴포넌트 모델 기반의 Preview 2 타깃 **`wasm32-wasip2`**가 공식 Tier 2 타깃으로 제공됩니다.

---

## 15.3 `wasmtime` 설치와 Rust WASI 빌드·실행

**Wasmtime**은 Bytecode Alliance가 주도하는 대표적이고 빠른 표준 준수 WASM/WASI 런타임입니다.

### 1) Wasmtime 및 Rust 타깃 설치

```bash
# macOS / Linux
curl https://wasmtime.dev/install.sh -sSf | bash

# Windows (PowerShell 또는 winget)
winget install BytecodeAlliance.Wasmtime

# Rust WASI 타깃 추가
rustup target add wasm32-wasip1
rustup target add wasm32-wasip2
```

### 2) 파일 I/O와 Capability 제어를 테스트하는 Rust CLI 예제

```rust
// src/main.rs
use std::env;
use std::fs;
use std::io::Write;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let args: Vec<String> = env::args().collect();
    if args.len() < 3 {
        eprintln!("사용법: {} <입력파일> <출력파일>", args[0]);
        std::process::exit(1);
    }

    let input_path = &args[1];
    let output_path = &args[2];

    let content = fs::read_to_string(input_path)?;
    let line_count = content.lines().count();
    let word_count = content.split_whitespace().count();

    let report = format!("lines={line_count}, words={word_count}\n");
    let mut out = fs::File::create(output_path)?;
    out.write_all(report.as_bytes())?;

    println!("완료: {report}");
    Ok(())
}
```

### 3) 컴파일 및 기본 거부(Deny-by-default) 검증

```bash
# 빌드 (Preview 2 컴포넌트)
cargo build --target wasm32-wasip2 --release

# 테스트 입력 파일 준비
mkdir -p sandbox
echo "hello webassembly world" > sandbox/input.txt

# 1. 권한 없이 실행 -> 접근 거부됨!
wasmtime target/wasm32-wasip2/release/wasi_wc.wasm sandbox/input.txt sandbox/out.txt
```

권한을 주지 않았을 때의 출력 예시:

```text
Error: Os { code: 44, kind: NotFound, message: "failed to find a pre-opened file descriptor through which \"sandbox/input.txt\" could be opened" }
```

이제 `--dir` 옵션으로 **`./sandbox` 디렉터리만** 명시적으로 허용해 실행합니다.

```bash
# 2. ./sandbox 디렉터리를 게스트의 /data로 매핑해 허용
wasmtime --dir=./sandbox::/data \
  target/wasm32-wasip2/release/wasi_wc.wasm /data/input.txt /data/out.txt
```

출력:

```text
완료: lines=1, words=3
```

게스트 모듈이 `/etc/passwd`나 호스트의 다른 디렉터리를 읽으려 시도해도, 호스트가 부여한 `/data` 핸들 밖의 경로에는 구조적으로 접근할 수 없습니다.

### 환경변수 및 주요 `wasmtime` CLI 플래그

```bash
# 특정 환경변수만 전달
wasmtime --env LOG_LEVEL=debug --dir=./sandbox::/data app.wasm

# 읽기 전용 디렉터리 매핑
wasmtime --dir=./config::/cfg,perms=read app.wasm

# AOT(Ahead-of-Time) 사전 컴파일로 기동 시간 추가 단축
wasmtime compile app.wasm -o app.cwasm
wasmtime --allow-precompiled app.cwasm
```

---

## 15.4 C++에서 WASI SDK로 컴파일하기

C++ 코드는 브라우저 타깃인 Emscripten 대신 **`wasi-sdk`**(`clang++` + `wasi-libc`)를 사용하면 Node/JS 글루 코드 없는 순수 WASI 바이너리로 컴파일됩니다.

```cpp
// hello_wasi.cpp
#include <iostream>
#include <numeric>
#include <vector>

int main() {
    std::vector<int> v(10);
    std::iota(v.begin(), v.end(), 1);
    int sum = std::accumulate(v.begin(), v.end(), 0);
    std::cout << "1..10 sum = " << sum << std::endl;
    return 0;
}
```

```bash
# wasi-sdk 설치 경로를 WASI_SDK_PATH로 지정했다고 가정
$WASI_SDK_PATH/bin/clang++ hello_wasi.cpp -O2 -o hello_wasi.wasm
wasmtime hello_wasi.wasm
# 출력: 1..10 sum = 55
```

---

## 15.5 호스트 애플리케이션에 WASM 런타임 임베딩하기

WASI는 CLI 실행뿐만 아니라, **Rust·Go·Node.js·Python으로 작성된 메인 서버 내부에 사용자 정의 플러그인을 안전하게 실행**할 때 매우 유용합니다. `wasmtime` 크레이트를 사용해 CPU 시간(fuel)과 메모리 제한을 건 샌드박스 실행 예시입니다.

```rust
use wasmtime::*;

fn run_untrusted_plugin(wasm_bytes: &[u8]) -> Result<i32> {
    let mut config = Config::new();
    // 무한 루프 방지를 위한 Fuel(연산 예산) 활성화
    config.consume_fuel(true);

    let engine = Engine::new(&config)?;
    let module = Module::new(&engine, wasm_bytes)?;

    let mut store = Store::new(&engine, ());
    // 최대 1,000,000 단위의 명령어만 실행 허용
    store.set_fuel(1_000_000)?;

    let instance = Instance::new(&mut store, &module, &[])?;
    let transform = instance.get_typed_func::<i32, i32>(&mut store, "transform")?;

    let result = transform.call(&mut store, 42)?;
    Ok(result)
}
```

> [!TIP]
> 멀티테넌트 SaaS에서 고객이 작성한 커스텀 필터나 웹훅 스크립트를 실행할 때 **Fuel 제한 + 메모리 상한(`StoreLimitsBuilder`) + Epoch 인터럽트**를 조합하면, 악의적인 무한 루프나 OOM 공격으로부터 호스트 서버를 안전하게 보호할 수 있습니다.

---

## 15.6 엣지 컴퓨팅 런타임 생태계

주요 엣지 플랫폼은 전 세계 PoP(Point of Presence)에서 사용자 요청을 수 ms 안에 처리하기 위해 WASM/WASI를 적극 채택하고 있습니다.

| 플랫폼 | 주요 특징 | 활용 방식 |
|---|---|---|
| **Cloudflare Workers** | V8 Isolate 기반, JS/TS와 WASM 모듈 결합 실행 | `workers-rs` 또는 `wasm-pack` 모듈을 엣지 라우터에서 호출 |
| **Fastly Compute** | Wasmtime 기반의 순수 WASM 엣지 실행 환경 | Rust/JS/Go 코드를 WASI 바이너리로 컴파일해 배포 |
| **Fermyon Spin** | WASI Preview 2 + `wasi:http` 기반 마이크로서비스 프레임워크 | `spin.toml`에 HTTP 라우트와 권한(`allowed_outbound_hosts`) 선언 |
| **WasmEdge** | AI 추론(WASI-NN) 및 클라우드 네이티브 특화 런타임 | 컨테이너 런타임(containerd/crun)과 통합해 경량 워크로드 실행 |

엣지 런타임에서는 브라우저의 `window`나 서버의 로컬 디스크를 가정하지 말고, 플랫폼이 제공하는 HTTP 요청/응답 객체, KV 스토리지, 스트리밍 API만 사용하도록 코어 로직과 I/O 어댑터를 분리해 설계하는 것이 이식성을 높이는 지름길입니다.

---

## 요약

- WASI는 브라우저 밖에서 WebAssembly 모듈이 파일, 네트워크, 환경변수 등 OS 자원에 **Capability 기반(기본 거부)**으로 접근하도록 하는 표준 인터페이스입니다.
- Preview 1(`wasm32-wasip1`)은 저수준 C 스타일 ABI이며, Preview 2(`wasm32-wasip2`)는 컴포넌트 모델과 WIT를 기반으로 HTTP, 소켓, 스트림 등 현대적 서버·엣지 인터페이스를 제공합니다.
- `wasmtime --dir=./sandbox::/data`처럼 필요한 디렉터리·환경변수만 최소 권한으로 주입해 모듈을 안전하게 실행할 수 있습니다.
- `wasmtime` 크레이트를 호스트 서버에 임베딩하고 `fuel` 제한을 걸면 신뢰할 수 없는 서드파티 플러그인의 무한 루프와 자원 독점을 효과적으로 차단할 수 있습니다.
- C++ 모듈은 `wasi-sdk`를 사용하면 JS 글루 없이 순수 WASI 바이너리로 컴파일됩니다.

## 연습문제

1. `wasi_wc` 예제를 `wasm32-wasip2`로 빌드하고, `--dir` 없이 실행했을 때의 에러와 `--dir=./sandbox::/data`로 실행했을 때의 결과를 비교해 보세요.
2. `wasi_wc`에 `--dir=./sandbox::/data,perms=read` 읽기 전용 권한을 주고 출력 파일 생성을 시도했을 때 어떤 오류가 발생하는지 확인해 보세요.
3. Rust의 `wasmtime` 크레이트에서 `consume_fuel(true)`를 활성화하고, 의도적으로 무한 루프를 도는 WAT/WASM 함수를 호출해 Fuel 고갈(trap) 에러가 안전하게 포착되는지 테스트해 보세요.
4. 서버리스·엣지 환경에서 이미지 리사이징이나 JSON 검증 기능을 WASM 모듈로 분리한다고 가정하고, 순수 계산 코어와 I/O 어댑터(`wasi:http` 또는 Cloudflare Workers) 경계를 어떻게 설계할지 다이어그램으로 그려 보세요.

---

[◀ 이전: 14장. WASM 바이너리 크기 최적화](ch14-WASM바이너리크기최적화.md) | [📖 목차](00-목차.md) | [다음: 16장. 컴포넌트 모델과 WIT 인터페이스 ▶](ch16-컴포넌트모델과WIT인터페이스.md)
