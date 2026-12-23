# 1장. Direct3D 12란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 Win32 창 ▶](ch02-개발환경설정과Win32창.md)

---

현대의 실시간 3D 그래픽스 애플리케이션은 수천에서 수만 개에 이르는 드로우 콜(Draw Call)과 복잡한 컴퓨트 패스(Compute Pass)를 매 프레임 16.6ms(60FPS) 또는 8.3ms(120FPS) 안에 처리해야 합니다. 그러나 오랜 기간 널리 쓰였던 Direct3D 11이나 OpenGL 같은 고수준 그래픽스 API는 **개발자 편의성**을 위해 내부 드라이버가 수많은 추상화와 숨겨진 상태 추적을 수행하도록 설계되었습니다. CPU 코어 수는 계속 늘어나는데 단일 스레드에서 드라이버가 병목을 일으키는 현상이 심화되자, 그래픽스 업계는 패러다임을 근본적으로 전환했습니다.

이 장에서는 **Direct3D 12(이하 D3D12)**가 왜 등장했는지, Direct3D 11과 무엇이 본질적으로 다른지, 그리고 Vulkan·OpenGL·Metal 같은 다른 그래픽스 API와 어떤 위치 관계에 있는지 살펴봅니다. 코드를 작성하기 전에 D3D12의 **명시적 제어(Explicit Control)** 철학을 머릿속에 단단히 잡아두면 이후 장에서 만나는 복잡한 COM 인터페이스와 동기화 개념이 훨씬 자연스럽게 연결될 것입니다.

---

## 1.1 왜 Direct3D 12가 등장했는가?

Direct3D 11 시대에는 GPU 성능이 비약적으로 향상되었음에도, 많은 게임과 3D 엔진이 GPU가 아닌 **CPU의 그래픽스 드라이버 계층**에서 병목을 겪었습니다. 그 원인은 크게 세 가지였습니다.

### 드라이버의 과도한 추상화와 런타임 검증

D3D11에서 개발자가 리소스를 바인딩하고 `DrawIndexed()`를 호출하면, 그래픽스 드라이버는 내부적으로 다음과 같은 일을 매번 자동으로 추측하고 처리해야 했습니다.

- 현재 셰이더가 읽으려는 텍스처가 이전 드로우 콜에서 쓰기 작업 중이었는가? (자동 의존성 추적)
- 현재 GPU 메모리에 해당 리소스가 올라와 있는가, 아니면 CPU 메모리에서 옮겨야 하는가? (암묵적 메모리 관리)
- 현재 설정된 블렌드·래스터라이저·깊이·셰이더 조합에 맞는 GPU 기계어 파이프라인 상태가 이미 컴파일되어 있는가? (드로우 시점의 동적 조합 및 컴파일)
- CPU가 수정하려는 버퍼를 GPU가 아직 읽고 있지는 않은가? (암묵적 동기화 및 버퍼 리네이밍)

이러한 자동화는 생산성을 높여주었지만, 드로우 콜마다 CPU 사이클을 크게 소모하고 **프레임 타임 스파이크(Stutter)**를 예측하기 어렵게 만들었습니다.

### 멀티코어 CPU 활용의 한계

D3D11의 핵심 인터페이스인 `ID3D11DeviceContext`는 **즉시 컨텍스트(Immediate Context)** 기반의 싱글 스레드 실행 모델을 전제로 합니다. 지연 컨텍스트(Deferred Context)를 통해 멀티스레드 기록을 시도할 수 있었지만, 실제 드라이버 구현에서는 결국 메인 스레드에서 명령을 병합할 때 큰 오버헤드가 발생하거나 드라이버 내부 락(Lock)으로 인해 기대한 만큼의 병렬성이 나오지 않았습니다.

### 콘솔 수준의 저수준 접근성 요구

Xbox·PlayStation 같은 게임 콘솔 환경에서는 개발자가 GPU 하드웨어에 가까운 API로 메모리 배치와 명령 제출을 직접 최적화해 같은 하드웨어에서도 훨씬 높은 성능을 끌어내 왔습니다. Microsoft는 이러한 설계 철학을 Windows PC 플랫폼으로 가져와 **콘솔에 가까운 저수준·고효율(Close-to-the-Metal) API**인 Direct3D 12를 2015년 Windows 10과 함께 출시했습니다.

> **핵심 통찰**: D3D12는 "GPU가 더 빨라지게 만드는 마법의 API"가 아닙니다. **GPU를 기다리게 만들고 CPU를 낭비하던 드라이버 오버헤드를 제거하고, 그 제어권과 책임을 개발자에게 돌려주는 API**입니다.

---

## 1.2 Direct3D 11과 Direct3D 12 비교

D3D12의 성격을 가장 직관적으로 이해하는 방법은 D3D11과 핵심 영역을 나란히 비교해 보는 것입니다.

| 구분 | Direct3D 11 | Direct3D 12 |
| --- | --- | --- |
| **설계 철학** | 추상화·편의성 중심 (드라이버 주도) | 명시적 제어·성능 중심 (애플리케이션 주도) |
| **명령 제출 모델** | `ID3D11DeviceContext` (상태 머신 기반 즉시 실행) | `Command Allocator` + `Command List` + `Command Queue` |
| **멀티스레드 기록** | 제한적 (Deferred Context 오버헤드 큼) | 네이티브 지원 (스레드별 독립 `Command List` 기록) |
| **파이프라인 상태** | 개별 상태(RS, Blend, Depth, Shader)를 수시로 변경 | **PSO(Pipeline State Object)**로 사전 묶음 컴파일 |
| **리소스 상태 전환** | 드라이버가 읽기/쓰기 충돌을 자동 추적 | **리소스 배리어(Resource Barrier)**로 개발자가 명시 |
| **메모리 관리** | 드라이버가 자동 배치·가상화 | `DEFAULT` / `UPLOAD` / `READBACK` 힙 및 배치 직접 제어 |
| **리소스 바인딩** | 고정 슬롯(`t0`, `b0`, `s0` 등)에 직접 바인딩 | **루트 시그니처(Root Signature)** + **디스크립터 힙(Descriptor Heap)** |
| **CPU–GPU 동기화** | 드라이버가 암묵적으로 처리 | **`ID3D12Fence`**를 이용해 프레임별 완료 시점을 직접 추적 |
| **런타임 검증** | 릴리스 빌드에서도 일정 수준 드라이버가 방어 | 기본 검증 최소화 (개발 중 **디버그 레이어** 활성화 필수) |
| **오류 시 동작** | 잘못된 호출이 무시되거나 경고 후 복구 시도 | GPU Hang, 화면 깨짐, 디바이스 제거(`DEVICE_REMOVED`) |

### 상태 머신에서 명령 기록·제출 모델로

D3D11 코드는 흔히 다음과 같은 **전역 상태 변경** 스타일로 작성됩니다.

```cpp
// 개념 예시: D3D11의 즉시 컨텍스트 방식
context->VSSetShader(vs, nullptr, 0);
context->PSSetShader(ps, nullptr, 0);
context->OMSetBlendState(blendState, nullptr, 0xFFFFFFFF);
context->PSSetShaderResources(0, 1, &textureSRV);
context->DrawIndexed(indexCount, 0, 0);
```

이 방식은 직관적이지만, `DrawIndexed()`가 호출되는 순간 드라이버가 앞서 변경된 개별 상태들을 조합해 실제 GPU 하드웨어 상태를 계산해야 합니다.

반면 D3D12에서는 모든 상태를 미리 하나의 불변 객체인 **PSO(Pipeline State Object)**로 만들어 두고, GPU가 실행할 명령들을 **커맨드 리스트(Command List)**에 기록한 뒤 **커맨드 큐(Command Queue)**에 제출합니다.

```cpp
// 개념 예시: D3D12의 명시적 명령 기록 및 제출 방식
commandAllocator->Reset();
commandList->Reset(commandAllocator.Get(), pso.Get());

// 리소스 상태를 RENDER_TARGET으로 명시적 전환
commandList->ResourceBarrier(1, &toRenderTargetBarrier);

commandList->SetGraphicsRootSignature(rootSignature.Get());
commandList->SetDescriptorHeaps(1, heaps);
commandList->SetGraphicsRootDescriptorTable(0, srvGpuHandle);
commandList->DrawIndexedInstanced(indexCount, 1, 0, 0, 0);

// 화면 표시(PRESENT) 상태로 명시적 전환
commandList->ResourceBarrier(1, &toPresentBarrier);
commandList->Close();

ID3D12CommandList* lists[] = { commandList.Get() };
commandQueue->ExecuteCommandLists(1, lists);
```

처음 보면 코드가 길고 번거롭게 느껴질 수 있습니다. 하지만 이 구조 덕분에 다음과 같은 강력한 이점을 얻습니다.

1. **사전 컴파일**: PSO를 로딩 시점에 미리 컴파일하므로 드로우 시점의 셰이더 재컴파일 끊김(Stutter)을 크게 줄일 수 있습니다.
2. **예측 가능한 성능**: 드라이버가 몰래 메모리를 복사하거나 스레드를 잠그는 일이 줄어듭니다.
3. **진정한 병렬화**: 워커 스레드 8개가 각자의 `Command Allocator`와 `Command List`에 동시에 드로우 명령을 기록한 뒤, 메인 스레드가 한 번의 `ExecuteCommandLists()`로 제출할 수 있습니다.

---

## 1.3 명시적 제어(Explicit Control)의 4가지 기둥

D3D12를 제대로 다루려면 개발자가 직접 책임져야 하는 4가지 핵심 영역을 이해해야 합니다. 이 책의 1부~2부는 바로 이 4가지 기둥을 하나씩 구현하는 과정입니다.

### 1. 명시적 명령 제출 (Command Model)

CPU는 GPU에게 명령을 하나씩 바로 보내지 않고, **커맨드 리스트**에 명령을 모아 기록한 뒤 **커맨드 큐**에 배치(Batch)로 제출합니다. D3D12는 작업 성격에 따라 세 종류의 큐를 구분합니다.

- **Direct(Graphics) Queue**: 그래픽스, 컴퓨트, 복사 명령을 모두 실행하는 주력 큐입니다.
- **Compute Queue**: 그래픽스 파이프라인을 거치지 않는 비동기 컴퓨트(Async Compute) 작업을 병렬로 처리할 때 사용합니다.
- **Copy Queue**: CPU 메모리와 GPU 메모리 사이의 대량 데이터 전송을 렌더링과 겹쳐 수행할 때 사용합니다.

### 2. 명시적 동기화 (Synchronization)

CPU와 GPU는 **완전히 비동기적으로** 동작합니다. `ExecuteCommandLists()`가 반환되었다는 것은 "GPU에게 작업 목록을 넘겼다"는 뜻이지, "GPU가 그리기를 끝냈다"는 뜻이 아닙니다. 따라서 GPU가 아직 읽고 있는 상수 버퍼를 CPU가 덮어쓰거나, 아직 실행 중인 커맨드 할당자(`Command Allocator`)를 `Reset()`하면 심각한 버그가 발생합니다.

D3D12에서는 이를 막기 위해 두 가지 수준의 동기화를 직접 관리합니다.

- **CPU–GPU 동기화**: `ID3D12Fence` 객체를 사용해 GPU가 특정 지점까지 작업을 완료했는지 숫자로 추적합니다.
- **GPU–GPU 동기화**: 같은 커맨드 리스트 내부의 작업 순서 의존성은 **리소스 배리어(Resource Barrier)**로, 서로 다른 큐 간의 의존성은 큐 레벨 `Wait()` / `Signal()`로 제어합니다.

### 3. 명시적 메모리 및 리소스 상태 관리

D3D12의 리소스(버퍼, 텍스처)는 어떤 물리적 메모리 성격을 지닌 **힙(Heap)**에 놓일지 개발자가 직접 지정합니다.

- `D3D12_HEAP_TYPE_DEFAULT`: GPU 전용 고속 메모리(VRAM)입니다. CPU가 직접 읽고 쓸 수 없지만 GPU 성능이 가장 뛰어납니다.
- `D3D12_HEAP_TYPE_UPLOAD`: CPU에서 쓰고 GPU가 읽는 스테이징/상수 버퍼용 메모리입니다.
- `D3D12_HEAP_TYPE_READBACK`: GPU가 쓴 결과를 CPU가 다시 읽어올 때(스크린샷, 피킹, 컴퓨트 결과 확인 등) 사용하는 메모리입니다.

또한 하나의 텍스처라도 어떤 시점에는 **렌더 타깃(`RENDER_TARGET`)**으로 쓰기 작업을 하고, 다음 시점에는 **셰이더 리소스(`PIXEL_SHADER_RESOURCE`)**로 읽기 작업을 하며, 마지막에는 **화면 출력(`PRESENT`)** 상태로 넘겨야 합니다. 이러한 전환을 `ResourceBarrier()`로 명시해야 GPU가 적절한 캐시 플러시와 파이프라인 대기를 수행합니다.

### 4. 명시적 파이프라인과 바인딩 모델

D3D12는 셰이더에 리소스를 연결하는 계약을 **루트 시그니처(Root Signature)**로 명확히 정의합니다. 이는 마치 C++ 함수의 매개변수 시그니처와 같습니다. 실제 리소스에 대한 GPU 포인터(뷰 정보)는 **디스크립터(Descriptor)**라는 작은 데이터 블록으로 표현되며, 이 디스크립터들을 연속된 배열로 담는 공간이 **디스크립터 힙(Descriptor Heap)**입니다.

---

## 1.4 Vulkan, OpenGL, Metal과의 비교

현대 3D 그래픽스를 공부하다 보면 Direct3D 12 외에도 Vulkan, OpenGL, Metal을 자주 마주치게 됩니다. 네 API의 특징과 용도를 표로 정리해 보겠습니다.

| 항목 | Direct3D 12 | Vulkan | Metal | OpenGL |
| --- | --- | --- | --- | --- |
| **주도 기관** | Microsoft | Khronos Group | Apple | Khronos Group |
| **지원 플랫폼** | Windows 10/11, Xbox | Windows, Linux, Android | macOS, iOS, iPadOS | Windows, Linux, macOS(구버전) |
| **추상화 수준** | 저수준 (명시적) | 저수준 (명시적) | 중~저수준 (명시적) | 고수준 (상태 머신) |
| **셰이더 언어** | HLSL (SM 6.x, DXC) | GLSL/HLSL → SPIR-V | MSL (Metal Shading Language) | GLSL |
| **API 스타일** | C++ COM 인터페이스 | C 스타일 구조체·핸들 | Objective-C / C++ (metal-cpp) | C 스타일 전역 상태 함수 |
| **초기 코드량** | 많음 (삼각형까지 수백 줄) | 매우 많음 (장황한 보일러플레이트) | 보통 (상대적으로 간결) | 적음 (삼각형까지 수십 줄) |
| **최신 기능 도입** | 매우 빠름 (DXR, Mesh Shader 등) | 매우 빠름 (Cross-Vendor 확장) | Apple 실리콘 최적화 최상 | 신규 기능 사실상 동결 |

### 어떤 API를 배워야 할까?

- **Windows PC 게임 개발, 언리얼/유니티 엔진 심화, 상용 3D 엔진 취업**이 목표라면 **Direct3D 12**가 사실상 표준입니다. Visual Studio, PIX, RenderDoc 같은 강력한 디버깅·프로파일링 도구가 매우 성숙해 있습니다.
- **크로스 플랫폼(Linux/Android 포함)**이 필수라면 **Vulkan**이 적합합니다. 다행히 D3D12와 Vulkan은 핵심 개념(Command Queue/List, Fence, Barrier, Pipeline State, Descriptor)이 **1:1로 거의 그대로 대응**하므로, D3D12를 깊이 익혀두면 Vulkan으로 옮겨가기가 매우 수월합니다.
- 이 책의 부록에는 **D3D12 vs Vulkan vs OpenGL 용어 대응표**를 수록해 두었으니 학습 중 언제든 참고할 수 있습니다.

> **참고**: 오늘날 많은 크로스 플랫폼 엔진은 셰이더를 **HLSL**로 작성한 뒤, Direct3D 12에서는 DXC로 DXIL을 생성하고 Vulkan에서는 같은 DXC 컴파일러로 SPIR-V를 생성하는 단일 파이프라인을 사용합니다. 따라서 HLSL을 익혀두는 것은 두 생태계 모두에 큰 자산이 됩니다.

---

## 1.5 CPU–GPU 비동기 실행 모델 직관

D3D12의 모든 설계 결정(커맨드 큐, 할당자, 배리어, 펜스)은 결국 **CPU와 GPU가 서로 다른 시계(Clock)로 동시에 달린다**는 하드웨어 현실에서 출발합니다. 이를 타임라인으로 그려 보면 왜 명시적 제어가 필수적인지 한눈에 보입니다.

```text
시간(t) ────────────────────────────────────────────────────────────►

CPU:  [프레임 N 기록] [Execute] [Present]  [프레임 N+1 기록] [Execute]
                        │                     ▲
                        │ (명령 큐 제출)        │ (Fence 완료 확인 후
                        ▼                     │  할당자 재사용)
GPU:                   [ 큐 대기 ] [프레임 N 실행 (VS→RS→PS)] ──► [화면 출력]
```

위 그림에서 알 수 있듯이 **CPU는 GPU보다 보통 1~2프레임 앞서 달립니다.**

- CPU가 `DrawIndexedInstanced()`를 호출하는 순간에는 아직 GPU가 그 삼각형을 그리지 않았습니다. 단지 커맨드 리스트에 "나중에 이 삼각형을 그려라"라는 명령 바이트를 적었을 뿐입니다.
- `ExecuteCommandLists()`가 반환되어도 GPU는 이전 프레임의 픽셀 셰이더를 실행하고 있을 수 있습니다.
- 따라서 **리소스를 CPU에서 덮어쓰거나, `CommandAllocator`를 `Reset()`하거나, 리소스를 `Release()`할 때**는 반드시 "GPU가 그 작업에 더 이상 손대고 있지 않은가?"를 스스로 보장해야 합니다.

이 비동기 모델을 처음 이해하면 3장의 트리플 버퍼링과 4장의 `ID3D12Fence`, 그리고 5장의 리소스 배리어가 더 이상 외워야 할 규칙이 아니라 **당연한 물리적 제약에 대한 합리적인 해법**으로 보이게 됩니다.

---

## 1.6 Direct3D 12의 주요 현대 기술 생태계

기초 파이프라인을 넘어 실무에서는 **Direct3D 12 Ultimate**로 통칭되는 현대 GPU 기능들이 적극적으로 사용됩니다. 이 책에서는 기초부터 PBR 미니 뷰어까지를 탄탄하게 다루지만, D3D12가 열어주는 확장 영역을 미리 알아두면 큰 그림을 그리는 데 도움이 됩니다.

- **DXR (DirectX Raytracing)**: 실시간 레이 트레이싱 파이프라인을 지원하며, 반사·그림자·글로벌 일루미네이션을 물리 기반으로 계산합니다.
- **Mesh Shaders**: 기존의 고정된 Input Assembler → Vertex Shader → Geometry Shader 흐름을 컴퓨트 친화적인 Task/Mesh 파이프라인으로 대체해 수백만 폴리곤을 효율적으로 컬링·렌더링합니다.
- **Variable Rate Shading (VRS)**: 화면의 중요도(시선 중심부, 움직임이 큰 영역 등)에 따라 픽셀 셰이더 실행 밀도를 동적으로 조절해 성능을 확보합니다.
- **DirectStorage**: NVMe SSD에서 GPU 메모리로 압축된 에셋을 CPU 병목 없이 고속 전송하는 I/O 파이프라인입니다.
- **DirectX 12 Agility SDK**: Windows OS 대규모 업데이트를 기다리지 않고도 최신 D3D12 런타임 기능(`D3D12Core.dll`)을 애플리케이션과 함께 배포할 수 있는 공식 메커니즘입니다.

| 기능 | 핵심 목적 | 관련 개념 |
| --- | --- | --- |
| **DXR** | 실시간 레이 트레이싱 | 가속 구조(BLAS/TLAS), 셰이더 테이블 |
| **Mesh Shaders** | 대규모 지오메트리 최적화 | 메시렛(Meshlet), GPU 컬링 |
| **VRS** | 셰이딩 비용 절감 | 2×2, 4×4 셰이딩 레이트 이미지 |
| **DirectStorage** | 고속 에셋 로딩 | GPU 압축 해제, DMA 전송 |
| **Agility SDK** | 최신 D3D12 기능 배포 | `D3D12SDKVersion`, 앱 동봉 런타임 |

---

## 1.7 Direct3D 12 핵심 객체 지도

본격적인 환경 설정과 코딩에 들어가기에 앞서, 앞으로 이 책에서 반복해서 등장할 핵심 객체들의 관계를 한눈에 정리해 봅시다.

| 객체 / 인터페이스 | 역할 요약 | 처음 등장하는 장 |
| --- | --- | --- |
| `IDXGIFactory6` / `IDXGIAdapter1` | 시스템의 GPU 어댑터 열거 및 스왑 체인 생성 | 3장 |
| `ID3D12Device` | D3D12의 공장(Factory) 역할. 리소스·큐·힙·PSO 생성 | 3장 |
| `ID3D12CommandQueue` | GPU가 실제로 실행할 커맨드 리스트를 제출하는 대기열 | 3장 |
| `IDXGISwapChain4` | 화면에 출력할 프론트/백 버퍼(트리플 버퍼링) 관리 | 3장 |
| `ID3D12CommandAllocator` | 커맨드 리스트가 기록하는 명령들의 실제 backing 메모리 | 4장 |
| `ID3D12GraphicsCommandList` | 그리기·복사·배리어 명령을 기록하는 객체 | 4장 |
| `ID3D12Fence` | CPU와 GPU 간 작업 완료 여부를 동기화하는 카운터 | 4장 |
| `ID3D12Resource` | 버퍼, 텍스처 등 실제 GPU 메모리에 상주하는 데이터 | 5장 |
| `ID3D12RootSignature` | 셰이더가 어떤 리소스/상수를 어떤 슬롯으로 받을지 정의 | 6장 |
| `ID3D12PipelineState` (PSO) | 셰이더, 블렌드, 래스터라이저, 입력 레이아웃의 불변 묶음 | 7장 |
| `ID3D12DescriptorHeap` | RTV, DSV, CBV/SRV/UAV, Sampler 디스크립터 배열 | 8장 |

### 전형적인 한 프레임의 실행 흐름

D3D12 애플리케이션의 렌더링 루프는 매 프레임 다음 단계를 반복합니다.

1. 현재 프레임 슬롯의 `CommandAllocator`를 GPU가 더 이상 사용하지 않는지 `ID3D12Fence`로 확인(필요 시 대기)합니다.
2. `CommandAllocator`와 `CommandList`를 `Reset()`하여 새 프레임 명령 기록을 시작합니다.
3. 백 버퍼의 리소스 상태를 `PRESENT` → `RENDER_TARGET`으로 전환하는 배리어를 기록합니다.
4. 렌더 타깃(RTV)과 깊이 버퍼(DSV)를 지정하고, 화면을 지운 뒤(`ClearRenderTargetView`), 뷰포트·시저·루트 시그니처·PSO·정점 버퍼를 설정해 드로우 콜을 기록합니다.
5. 백 버퍼의 리소스 상태를 `RENDER_TARGET` → `PRESENT`로 전환하는 배리어를 기록합니다.
6. `CommandList->Close()`로 기록을 마치고, `CommandQueue->ExecuteCommandLists()`로 GPU에 제출합니다.
7. `SwapChain->Present()`로 화면 출력을 예약합니다.
8. `CommandQueue->Signal(fence, nextValue)`로 현재 프레임의 완료 마커를 큐에 삽입합니다.

3장과 4장에서는 이 흐름 중 **초기화, 화면 지우기(Clear), 트리플 버퍼링, Fence 동기화**까지를 실제 동작하는 C++20 코드로 완성할 것입니다.

---

## 1.8 D3D12를 언제 선택하고, 어떻게 학습해야 할까?

D3D12는 매우 강력하지만 초기 진입 장벽이 높습니다. 다음과 같은 현실적인 관점을 가지고 학습하면 훨씬 지치지 않고 완주할 수 있습니다.

- **첫 삼각형을 그리기까지의 거리**: D3D11이나 OpenGL은 수십 줄이면 첫 삼각형을 화면에 띄울 수 있지만, D3D12는 디바이스·큐·스왑 체인·할당자·리스트·펜스·배리어·루트 시그니처·PSO·디스크립터 힙을 모두 갖추어야 첫 삼각형이 나옵니다. 이 책에서는 **각 단계가 왜 존재하는지**를 이해하며 천천히 계단을 밟아 올라갑니다.
- **디버그 레이어는 최고의 스승**: D3D12는 잘못된 호출을 조용히 넘기지 않습니다. 개발 중에는 항상 디버그 레이어(`ID3D12Debug`)를 켜고 Visual Studio 출력 창에 나타나는 경고·오류 메시지를 꼼꼼히 읽는 습관을 들여야 합니다.
- **단순하게 시작해서 점진적으로 최적화**: 처음부터 완벽한 메모리 할당자나 멀티스레드 렌더 그래프를 만들려 하지 마세요. 먼저 싱글 스레드 커맨드 리스트와 `CreateCommittedResource`로 정확하게 동작하는 렌더러를 완성한 뒤, 17장에서 멀티스레드 기록과 D3D12MA·PIX 최적화를 얹는 것이 가장 올바른 학습 순서입니다.
- **컴퓨터 그래픽스 원리는 그대로 유지**: API가 바뀌어도 벡터·행렬 변환, 래스터라이제이션, Z-버퍼, 텍스처 필터링, PBR 조명 수식은 변하지 않습니다. D3D12는 이러한 원리를 **현대 GPU 구조에 가장 정직하게 매핑해 주는 도구**입니다.

### 초심자를 위한 용어 빠른 확인

앞으로의 장에서 자주 등장할 핵심 용어를 미리 가볍게 익혀 둡니다.

- **COM (Component Object Model)**: Direct3D가 사용하는 언어 독립적 객체 모델입니다. 참조 카운트로 수명을 관리하며 `ComPtr<T>`로 안전하게 다룹니다.
- **디스크립터 (Descriptor)**: 리소스(텍스처, 버퍼 등)를 셰이더나 렌더 타깃으로 어떻게 해석할지 설명하는 작은 메타데이터입니다. D3D11의 `SRV`/`RTV`/`DSV`/`CBV` 뷰(View)에 대응합니다.
- **리소스 배리어 (Resource Barrier)**: 같은 리소스에 대해 "이전 단계의 쓰기가 끝나길 기다리고, 이제 읽기 상태로 전환하라"고 GPU에 지시하는 명시적 동기화 명령입니다.
- **프레임 인 플라이트 (Frame in Flight)**: CPU가 기록하거나 GPU가 실행 중인 **동시 진행 프레임 수**를 뜻합니다. 트리플 버퍼링에서는 보통 3으로 설정합니다.
- **워프 (WARP)**: Windows Advanced Rasterization Platform의 약자로, 하드웨어 GPU가 없는 환경에서도 Direct3D를 소프트웨어로 에뮬레이션하는 어댑터입니다.

---

## 요약

- **Direct3D 12**는 D3D11의 드라이버 오버헤드와 싱글 스레드 병목을 해소하기 위해 등장한 **저수준·명시적 제어** 그래픽스 API입니다.
- 개발자는 **명령 제출(Queue/List/Allocator)**, **동기화(Fence/Barrier)**, **메모리 힙과 리소스 상태**, **파이프라인(PSO)과 바인딩(Root Signature/Descriptor Heap)**을 직접 관리합니다.
- 이 덕분에 CPU 오버헤드 감소, 사전 컴파일을 통한 끊김 완화, 멀티스레드 커맨드 기록의 네이티브 병렬화가 가능합니다.
- D3D12는 **Vulkan**과 핵심 개념이 매우 유사하며, Windows PC 및 Xbox 환경의 표준 그래픽스 API입니다.
- 개발 초기에는 반드시 **디버그 레이어**를 활성화해 규칙 위반을 즉시 잡는 습관을 들이는 것이 중요합니다.

---

## 연습문제

1. Direct3D 11에서 드로우 콜이 많아질수록 CPU 병목이 발생하는 대표적인 원인 3가지를 설명하고, Direct3D 12가 이를 각각 어떤 구조로 해결하는지 서술해 보세요.
2. **PSO(Pipeline State Object)**를 드로우 콜 직전에 조합하지 않고 사전에 생성해 두면 프레임 타임 측면에서 어떤 장점이 있는지 설명해 보세요.
3. `CommandQueue->ExecuteCommandLists()`가 반환된 직후 `CommandAllocator->Reset()`을 호출하면 왜 위험한지, CPU–GPU 비동기 실행 관점에서 설명해 보세요.
4. Direct3D 12의 세 가지 주요 메모리 힙(`DEFAULT`, `UPLOAD`, `READBACK`)의 용도를 구분하고, 각각 어떤 데이터(정적 텍스처, 프레임별 상수 버퍼, GPU 연산 결과 캡처 등)를 배치하는 것이 적절한지 짝지어 보세요.
5. 본인의 학습 목표(Windows 게임 개발, 크로스 플랫폼 엔진, 3D 시각화 도구 등)에 비추어 Direct3D 12, Vulkan, OpenGL 중 어떤 API를 우선 학습하는 것이 유리한지 이유와 함께 정리해 보세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 Win32 창 ▶](ch02-개발환경설정과Win32창.md)
