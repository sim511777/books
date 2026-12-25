# 14장. WASM 바이너리 크기 최적화

[◀ 이전: 13장. SIMD 벡터 연산과 성능 최적화](ch13-SIMD벡터연산과성능최적화.md) | [📖 목차](00-목차.md) | [다음: 15장. WASI와 서버사이드·엣지 런타임 ▶](ch15-WASI와서버사이드_엣지런타임.md)

---

브라우저 환경에서 WebAssembly 모듈의 크기는 곧 **초기 다운로드 시간, 파싱/컴파일 시간, 그리고 메모리 점유량**으로 직결됩니다. 간단한 유틸리티 라이브러리를 Rust로 빌드했는데도 `.wasm` 파일이 300 KB에서 1 MB 이상으로 부풀어 오르는 경우는 매우 흔합니다. 반대로 컴파일러 옵션, 의존성 관리, `wasm-opt`, 그리고 정밀 프로파일링 도구(`twiggy`)를 체계적으로 적용하면 같은 기능을 **10~30 KB 수준(Brotli 압축 시 수 KB)**까지 줄일 수 있습니다.

이 장에서는 WASM 바이너리가 커지는 원인을 분석하는 방법부터 Rust/C++의 크기 최적화 플래그, `wasm-opt` 패스, `twiggy`와 `wasm-bloat` 분석, 그리고 전송 최적화까지 실전 체크리스트를 다룹니다.

---

## 14.1 왜 WASM 바이너리는 예상보다 커지는가?

초보자가 가장 많이 놀라는 지점은 `println!`, `format!`, `panic!`을 한 줄 썼을 뿐인데 바이너리가 수십~수백 KB 증가하는 현상입니다. 주요 원인은 다음과 같습니다.

1. **패닉 포매팅 인프라(`core::fmt`)**: Rust의 기본 패닉 핸들러는 파일명, 줄 번호, 에러 메시지 포매팅 코드를 통째로 끌어옵니다.
2. **메모리 할당자(Allocator)**: Rust 기본 `dlmalloc`이나 C++ 표준 할당자는 수~십여 KB를 차지합니다.
3. **제네릭 단형화(Monomorphization)**: 다양한 타입 파라미터로 같은 제네릭 함수가 여러 번 복사되어 생성됩니다.
4. **불필요한 디버그 섹션과 네임 섹션**: 릴리스 빌드에서도 도구 설정에 따라 `name` 섹션이나 DWARF 정보가 남아 있을 수 있습니다.
5. **무거운 크레이트 전이 의존성**: `regex`, `serde_json`, `chrono` 등 풀 기능 크레이트는 유니코드 테이블이나 타임존 데이터를 함께 포함합니다.

---

## 14.2 Rust `Cargo.toml` 크기 최적화 프로필

가장 효과가 크고 안전한 첫 단계는 `Cargo.toml`의 `[profile.release]` 설정을 최적화하는 것입니다.

```toml
[profile.release]
# 코드 크기 우선 최적화 ("s": 균형, "z": 최소 크기 우선)
opt-level = "z"

# 링크 타임 최적화: 모든 크레이트를 한 번에 분석해 죽은 코드 제거
lto = true

# 병렬 코드젠 유닛을 1개로 줄여 최적화 기회 극대화 (빌드 시간 소폭 증가)
codegen-units = 1

# 스택 언와인딩 인프라 제거, 패닉 시 즉시 중단(trap)
panic = "abort"

# 디버그 심볼 및 name 섹션 제거
strip = true
```

| 옵션 | 역할 | 예상 효과 | 주의사항 |
|---|---|---|---|
| `opt-level = "z"` | 인라인·루프 언롤링을 억제해 바이너리 축소 | 큼 (15~35%↓) | 핫 루프 속도가 떨어지면 `"s"` 또는 `"3"`과 비교 |
| `lto = true` | 크레이트 경계를 넘나드는 Dead Code Elimination | 큼 (10~30%↓) | CI 빌드 시간이 길어짐 |
| `codegen-units = 1` | 단일 컴파일 단위로 전역 최적화 수행 | 중간 | `lto = true`와 함께 사용할 때 효과 극대화 |
| `panic = "abort"` | unwinding 테이블 제거 | 중간 | JS에서 WASM 패닉을 복구하지 못함(기본 동작과 부합) |
| `strip = true` | 불필요한 심볼/커스텀 섹션 제거 | 중간~큼 | 프로덕션 디버깅용 심볼은 별도 보관 필요 |

> [!TIP]
> **크기와 속도 사이의 균형 잡기**: 전체 크레이트는 `opt-level = "z"`로 줄이되, SIMD 이미지 필터처럼 병목이 되는 핵심 크레이트만 `[profile.release.package.my-hot-kernel]`에 `opt-level = 3`을 지정하는 **하이브리드 전략**이 실무에서 가장 뛰어납니다.

### 할당자 및 패닉 인프라 점검

과거에는 `wee_alloc`을 많이 사용했지만, 현재는 **유지보수 중단 및 메모리 누수/정렬 이슈**로 인해 프로덕션 사용이 권장되지 않습니다. 대신 기본 `dlmalloc`을 유지하되, 다음 습관으로 크기를 줄이는 것이 훨씬 안전합니다.

- `no_std` + `alloc`이 가능한 소형 라이브러리는 `std` 의존성 제거 고려
- 프로덕션 코드에서 `unwrap()`/`expect()` 대신 에러 타입 반환으로 포매팅 문자열 감소
- `wasm-bindgen`의 `console_error_panic_hook`은 개발/스테이징 빌드에서만 `feature` 플래그로 활성화

```toml
[features]
default = []
debug-hook = ["console_error_panic_hook"]
```

---

## 14.3 `wasm-opt` (Binaryen)으로 후처리 최적화

LLVM이 만든 WASM 바이너리를 Binaryen의 **`wasm-opt`**로 한 번 더 최적화하면, WASM 고유 구조(스택 머신 명령어, 지역 변수 재사용, 불필요한 블록, 중복 타입/함수)를 정리해 추가로 **10~25%** 더 줄일 수 있습니다.

`wasm-pack`은 기본적으로 릴리스 빌드 시 `wasm-opt`를 실행합니다. 명시적으로 제어하거나 CI에서 직접 실행할 수도 있습니다.

```toml
# Cargo.toml (wasm-pack 연동 설정)
[package.metadata.wasm-pack.profile.release]
wasm-opt = ["-Oz", "--enable-simd", "--enable-bulk-memory"]
```

직접 실행하는 경우:

```bash
wasm-opt -Oz --strip-debug --strip-producers \
  --enable-bulk-memory --enable-simd \
  -o dist/engine_opt.wasm \
  pkg/engine_bg.wasm
```

| `wasm-opt` 플래그 | 설명 |
|---|---|
| `-Oz` | 크기 최우선 최적화 (속도 중시는 `-O3` 또는 `-O4`) |
| `-Os` | 크기와 속도 균형 최적화 |
| `--strip-debug` | 디버그 정보 커스텀 섹션 제거 |
| `--strip-producers` | 컴파일러/버전 메타데이터 제거 |
| `--enable-simd` | WASM SIMD(`v128`) 명령어가 포함된 모듈 처리 허용 |
| `--enable-threads` | WASM Threads(`atomics`) 모듈 처리 허용 |

---

## 14.4 `twiggy`로 바이너리 뚱보 함수 범인 찾기

최적화를 적용하기 전에 먼저 **어떤 함수와 데이터가 용량을 차지하는지** 측정해야 합니다. Binaryen과 함께 Rust 생태계에서 필수적으로 쓰이는 정적 분석 도구가 **`twiggy`**입니다.

```bash
cargo install twiggy
```

> [!IMPORTANT]
> `twiggy`로 함수 이름을 정확히 보려면 **일시적으로 `strip = false` 또는 `debug = true`**로 빌드한 WASM 파일을 분석해야 합니다. 프로덕션 배포본에만 `strip = true`를 적용합니다.

### 1) 상위 크기 차지 항목 조회 (`twiggy top`)

```bash
twiggy top -n 15 target/wasm32-unknown-unknown/release/my_wasm.wasm
```

전형적인 출력 예시:

```text
 Shallow Bytes │ Shallow % │ Item
───────────────┼───────────┼────────────────────────────────────────────────────────
        19842  │    19.45% │ data[0]
         8412  │     8.25% │ core::fmt::float::float_to_decimal_common_shortest
         5230  │     5.13% │ dlmalloc::dlmalloc::Dlmalloc::malloc
         4120  │     4.04% │ core::unicode::unicode_data::alphabetic::lookup
         3110  │     3.05% │ wasm_bindgen::convert::impls::<impl ...>
         ...
```

### 2) 특정 함수를 누가 끌고 왔는지 역추적 (`twiggy paths`)

```bash
twiggy paths "core::fmt::float::float_to_decimal_common_shortest" \
  target/wasm32-unknown-unknown/release/my_wasm.wasm
```

이처럼 `paths`를 실행하면 의도치 않게 `format!("{}", x)` 또는 `serde_json` 한 줄이 `core::fmt::float` 8 KB를 통째로 끌어온 경로를 한눈에 파악할 수 있습니다.

### 3) 특정 심볼을 지우면 얼마나 줄어드는지 확인 (`twiggy dominators`)

```bash
twiggy dominators -r 10 target/wasm32-unknown-unknown/release/my_wasm.wasm
```

`dominators`는 어떤 진입점(또는 함수)을 제거했을 때 연쇄적으로 함께 제거되는 **Retained Bytes**를 계산해 줍니다.

---

## 14.5 C++ / Emscripten 크기 최적화 옵션

Emscripten에서도 같은 원리로 컴파일 플래그를 조합합니다.

```bash
em++ engine.cpp -Oz -flto \
  -fno-exceptions \
  -fno-rtti \
  -sENVIRONMENT=web \
  -sFILESYSTEM=0 \
  -sMALLOC=emmalloc \
  -sMINIMAL_RUNTIME=1 \
  -o engine.js
```

| Emscripten 옵션 | 효과 |
|---|---|
| `-Oz -flto` | 최소 크기 최적화 + 링크 타임 최적화 |
| `-fno-exceptions` | C++ 예외 처리 런타임 제거 (크기 절감 매우 큼) |
| `-fno-rtti` | 런타임 타입 정보(`dynamic_cast`, `typeid`) 제거 |
| `-sFILESYSTEM=0` | 사용하지 않는 가상 파일시스템(MEMFS) 제거 |
| `-sMALLOC=emmalloc` | 기본 `dlmalloc` 대신 더 작은 `emmalloc` 할당자 사용 |
| `-sENVIRONMENT=web` | Node.js/Worker 등 불필요한 환경 분기 JS 글루 코드 제거 |

---

## 14.6 네트워크 전송 최적화와 단계별 절감 효과

브라우저가 내려받는 실제 전송량은 원본 `.wasm` 크기가 아니라 **Gzip / Brotli 압축 후 크기**입니다. WASM 바이너리는 구조적으로 반복 패턴이 많아 압축률이 매우 높습니다.

### 서버 압축 및 캐싱 헤더 설정 (Nginx 예시)

```nginx
# .wasm MIME 타입 및 장기 캐싱(파일명에 해시가 포함된 경우)
location ~* \.[0-9a-f]+\.wasm$ {
    types { application/wasm wasm; }
    add_header Cache-Control "public, max-age=31536000, immutable";
    gzip on;
    gzip_types application/wasm;
    # brotli 모듈 사용 시
    # brotli on;
    # brotli_types application/wasm;
}
```

### 최적화 단계별 현실적인 크기 변화 예시

이미지 메타데이터 파서 + 필터 Rust 모듈의 실제 최적화 흐름 예시입니다.

```mermaid
flowchart LR
    S0["기본 release 빌드<br/>412 KB (br: 158 KB)"]
    S1["opt-level=z, lto=true,<br/>panic=abort, strip=true<br/>168 KB (br: 64 KB)"]
    S2["의존성 다이어트<br/>(불필요한 fmt/regex 제거)<br/>76 KB (br: 29 KB)"]
    S3["wasm-opt -Oz<br/>58 KB (br: 22 KB)"]

    S0 --> S1 --> S2 --> S3
```

### 스트리밍 컴파일 유지하기

아무리 파일 크기를 줄여도 서버가 `Content-Type: application/wasm` 헤더를 올바르게 내려주지 않으면 `WebAssembly.instantiateStreaming()`이 실패하고 느린 `ArrayBuffer` 폴백으로 떨어집니다. **크기 최적화와 `application/wasm` MIME 타입 확인은 항상 한 세트**입니다.

---

## 요약

- WASM 바이너리가 커지는 주범은 패닉/포매팅(`core::fmt`), 할당자, 제네릭 단형화, 디버그 섹션, 무거운 전이 의존성입니다.
- Rust는 `opt-level = "z"`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = true` 조합을 기본 출발점으로 삼고, 성능 병목 크레이트만 `opt-level = 3`으로 예외 처리합니다.
- Binaryen의 `wasm-opt -Oz`는 LLVM 이후 WASM 수준에서 10~25%의 추가 크기 절감을 제공합니다.
- `twiggy top` / `paths` / `dominators`로 정확한 용량 점유 원인을 찾아 제거하는 것이 맹목적인 플래그 튜닝보다 훨씬 효과적입니다.
- C++ Emscripten에서는 `-Oz -flto -fno-exceptions -fno-rtti -sFILESYSTEM=0 -sMALLOC=emmalloc` 조합이 핵심입니다.
- 배포 시에는 Brotli/Gzip 압축과 `Content-Type: application/wasm`, `immutable` 캐시 헤더를 반드시 적용합니다.

## 연습문제

1. 기존 Rust WASM 프로젝트 하나를 선택해 기본 `--release` 빌드 크기와 `[profile.release]` 최적화(`opt-level = "z"`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, `strip = true`) + `wasm-opt -Oz` 적용 후 크기를 비교 표로 정리해 보세요.
2. `debug = true`를 켠 상태로 빌드한 뒤 `twiggy top -n 15`를 실행하고, 가장 큰 비중을 차지하는 상위 3개 항목이 무엇인지 분석해 보세요.
3. 코드에서 `format!()`이나 `panic!("에러: {}", code)` 호출을 제거하거나 에러 코드 열거형(`enum`) 반환으로 변경했을 때 `twiggy paths`와 최종 `.wasm` 크기가 어떻게 바뀌는지 확인해 보세요.
4. `gzip -9 -c pkg/my_module_bg.wasm | wc -c` 명령으로 압축 전/후 크기를 측정해 보고, 압축률이 약 몇 %인지 계산해 보세요.

---

[◀ 이전: 13장. SIMD 벡터 연산과 성능 최적화](ch13-SIMD벡터연산과성능최적화.md) | [📖 목차](00-목차.md) | [다음: 15장. WASI와 서버사이드·엣지 런타임 ▶](ch15-WASI와서버사이드_엣지런타임.md)
