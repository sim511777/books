# 3장. DXGI, Device, Command Queue와 Swap Chain

📖 [◀ 이전: 2장. 개발 환경 설정과 Win32 창](ch02-개발환경설정과Win32창.md) | [목차](00-목차.md) | [다음: 4장. Command Allocator, Command List와 Fence 동기화 ▶](ch04-CommandList와Fence동기화.md)

---

2장에서 Win32 창과 논블로킹 메시지 루프를 준비했으니, 이제 실제로 GPU와 통신할 수 있는 **Direct3D 12 실행 기반**을 초기화할 차례입니다. Direct3D 12의 초기화는 크게 다음 다섯 단계로 이루어집니다.

1. **디버그 레이어 활성화**: 개발 중 발생하는 모든 API 규칙 위반을 즉시 포착합니다.
2. **DXGI 팩토리 및 어댑터 열거**: 시스템에 장착된 고성능 GPU(또는 WARP 소프트웨어 어댑터)를 선택합니다.
3. **`ID3D12Device` 생성**: 선택한 GPU를 대표하는 논리적 디바이스(리소스 공장)를 만듭니다.
4. **`ID3D12CommandQueue` 생성**: GPU에게 명령 목록을 제출할 대기열을 생성합니다.
5. **`IDXGISwapChain4` 및 RTV 생성**: 화면 출력용 백 버퍼(트리플 버퍼링)를 만들고, GPU가 이를 렌더 타깃으로 인식할 수 있도록 렌더 타깃 뷰(RTV)를 연결합니다.

본격적인 코드에 들어가기 전에, 이 장과 다음 장(4장)에서 완성할 전체 **커맨드 제출 및 프레임 동기화 흐름**을 먼저 그림으로 살펴봅시다.

![Direct3D 12 커맨드 제출 및 프레임 동기화 흐름](images/ch03-d3d12-pipeline.svg)

위 그림처럼 CPU는 `CommandAllocator`와 `CommandList`에 그리기 명령을 기록한 뒤 `CommandQueue`에 제출합니다. GPU가 비동기적으로 이를 실행해 백 버퍼에 결과를 출력하면 `SwapChain4`의 `Present()`가 화면에 표시합니다. 그리고 4장에서 배울 `ID3D12Fence`가 GPU 완료 시점을 CPU로 돌려주어 안전하게 다음 프레임을 준비하게 해 줍니다.

---

## 3.1 디버그 레이어와 정보 큐(InfoQueue)

Direct3D 12는 릴리스 빌드에서 최대한의 성능을 끌어내기 위해 런타임 검증을 거의 수행하지 않습니다. 따라서 개발 중(`_DEBUG`)에 **디버그 레이어**를 켜지 않고 작업하면, 잘못된 리소스 상태나 누수된 객체가 있어도 아무 경고 없이 화면이 깨지거나 GPU가 멈춰(Hang) 버립니다.

```cpp
UINT dxgiFactoryFlags = 0;

#if defined(_DEBUG)
{
    ComPtr<ID3D12Debug> debugController;
    if (SUCCEEDED(D3D12GetDebugInterface(IID_PPV_ARGS(&debugController))))
    {
        debugController->EnableDebugLayer();
        dxgiFactoryFlags |= DXGI_CREATE_FACTORY_DEBUG;

        // 선택 사항: GPU 기반 검증(GBV). 매우 강력하지만 프레임 속도가 크게 느려집니다.
        ComPtr<ID3D12Debug1> debugController1;
        if (SUCCEEDED(debugController.As(&debugController1)))
        {
            debugController1->SetEnableGPUBasedValidation(FALSE);
        }
    }
}
#endif
```

> **중요**: 디버그 레이어는 반드시 **`D3D12CreateDevice()`를 호출하기 전에** 활성화해야 합니다. 디바이스를 생성한 뒤에 `EnableDebugLayer()`를 호출하면 디바이스가 즉시 제거(`DXGI_ERROR_DEVICE_REMOVED`)됩니다.

### `ID3D12InfoQueue`로 오류 시 즉시 중단점 걸기

디버그 레이어는 Visual Studio 출력 창에 메시지를 찍어주지만, 실수로 로그를 놓치기 쉽습니다. 디바이스 생성 직후 `ID3D12InfoQueue`를 질의하면 심각한 오류(`CORRUPTION`, `ERROR`)가 발생할 때 **자동으로 디버거가 중단**되도록 설정할 수 있습니다.

```cpp
#if defined(_DEBUG)
ComPtr<ID3D12InfoQueue> infoQueue;
if (SUCCEEDED(m_device.As(&infoQueue)))
{
    infoQueue->SetBreakOnSeverity(D3D12_MESSAGE_SEVERITY_CORRUPTION, TRUE);
    infoQueue->SetBreakOnSeverity(D3D12_MESSAGE_SEVERITY_ERROR, TRUE);
    // 경고(WARNING)까지 즉시 멈추고 싶다면 아래 주석을 해제합니다.
    // infoQueue->SetBreakOnSeverity(D3D12_MESSAGE_SEVERITY_WARNING, TRUE);
}
#endif
```

또한 프로그램 종료 시 아직 해제되지 않은 D3D12/DXGI 객체가 남아 있는지 확인하고 싶다면 `DXGIGetDebugInterface1`으로 `IDXGIDebug1::ReportLiveObjects()`를 호출하면 매우 정확하게 메모리 누수를 잡아낼 수 있습니다.

---

## 3.2 DXGI 팩토리와 GPU 어댑터 열거

**DXGI(DirectX Graphics Infrastructure)**는 Direct3D 버전과 독립적으로 GPU 어댑터, 모니터 출력, 스왑 체인을 관리하는 저수준 인프라입니다. 노트북처럼 내장 GPU(iGPU)와 외장 GPU(dGPU)가 함께 있는 환경에서는 **성능이 가장 뛰어난 GPU**를 명시적으로 선택해야 합니다.

`IDXGIFactory6`의 `EnumAdapterByGpuPreference()`를 사용하면 `DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE` 기준으로 어댑터를 손쉽게 정렬해 열거할 수 있습니다.

```cpp
ComPtr<IDXGIFactory6> factory;
ThrowIfFailed(CreateDXGIFactory2(dxgiFactoryFlags, IID_PPV_ARGS(&factory)));

ComPtr<IDXGIAdapter1> adapter;
for (UINT i = 0;
     factory->EnumAdapterByGpuPreference(
         i,
         DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE,
         IID_PPV_ARGS(&adapter)) != DXGI_ERROR_NOT_FOUND;
     ++i)
{
    DXGI_ADAPTER_DESC1 desc{};
    adapter->GetDesc1(&desc);

    // 소프트웨어 렌더러(Microsoft Basic Render Driver)는 건너뜁니다.
    if (desc.Flags & DXGI_ADAPTER_FLAG_SOFTWARE)
    {
        continue;
    }

    // 실제 디바이스를 생성하지 않고 D3D12 지원 여부만 테스트합니다 (마지막 인자가 nullptr).
    if (SUCCEEDED(D3D12CreateDevice(
            adapter.Get(), D3D_FEATURE_LEVEL_12_0, __uuidof(ID3D12Device), nullptr)))
    {
        const double vramGB = static_cast<double>(desc.DedicatedVideoMemory) / (1024.0 * 1024.0 * 1024.0);
        OutputDebugStringW(std::format(
            L"[D3D12] 선택된 GPU: {} (전용 VRAM: {:.2f} GB)\n", desc.Description, vramGB).c_str());
        break;
    }
}

// 하드웨어 어댑터를 찾지 못한 경우(예: 가상 머신, 원격 데스크톱) WARP로 폴백합니다.
if (!adapter)
{
    ThrowIfFailed(factory->EnumWarpAdapter(IID_PPV_ARGS(&adapter)));
    OutputDebugStringW(L"[D3D12] 하드웨어 GPU를 찾지 못해 WARP 소프트웨어 어댑터를 사용합니다.\n");
}
```

### `D3D12CreateDevice`의 마지막 인자 트릭

어댑터 열거 루프 안에서 `D3D12CreateDevice(..., __uuidof(ID3D12Device), nullptr)`처럼 마지막 포인터를 `nullptr`로 넘기면 **디바이스를 실제로 생성하지 않고 해당 피처 레벨(Feature Level)을 지원하는지만 빠르게 검사**할 수 있습니다. 이를 통해 불필요한 디바이스 생성·해제 비용을 피합니다.

---

## 3.3 `ID3D12Device` 생성과 기능 지원 확인

적절한 어댑터를 선택했다면 이제 `ID3D12Device`를 생성합니다. `ID3D12Device`는 직접 화면에 그림을 그리지 않지만, 버퍼·텍스처·커맨드 큐·커맨드 리스트·펜스·루트 시그니처·PSO·디스크립터 힙 등 **거의 모든 D3D12 객체를 만들어내는 핵심 공장** 역할을 합니다.

```cpp
ComPtr<ID3D12Device> device;
ThrowIfFailed(D3D12CreateDevice(
    adapter.Get(),
    D3D_FEATURE_LEVEL_12_0,
    IID_PPV_ARGS(&device)));
```

### 피처 레벨(Feature Level)과 `CheckFeatureSupport`

`D3D_FEATURE_LEVEL_12_0`을 최소 요구 사항으로 두면 Windows 10/11을 지원하는 거의 모든 현대 GPU에서 동작합니다. 더 최신 기능(예: 레이 트레이싱 DXR, 메시 셰이더, Shader Model 6.x)이 필요한 경우에는 디바이스 생성 후 `CheckFeatureSupport()`로 하드웨어 지원 여부를 확인합니다.

```cpp
// 예시: 지원하는 최고 Shader Model 확인
D3D12_FEATURE_DATA_SHADER_MODEL shaderModel{ D3D_SHADER_MODEL_6_6 };
if (SUCCEEDED(device->CheckFeatureSupport(
        D3D12_FEATURE_SHADER_MODEL, &shaderModel, sizeof(shaderModel))))
{
    const UINT major = (shaderModel.HighestShaderModel >> 4) & 0xF;
    const UINT minor = shaderModel.HighestShaderModel & 0xF;
    OutputDebugStringW(std::format(L"[D3D12] 지원 최고 Shader Model: {}.{:d}\n", major, minor).c_str());
}
```

> **참고**: 디버깅 편의를 위해 모든 주요 D3D12 객체에는 `SetName(L"...")`으로 이름을 붙여두면 디버그 레이어 경고와 PIX GPU 캡처에서 객체가 어떤 용도인지 즉시 알아볼 수 있습니다.

---

## 3.4 `ID3D12CommandQueue` 생성

GPU는 CPU가 던져주는 명령을 곧바로 하나씩 실행하지 않고, **커맨드 큐(Command Queue)**에 쌓인 커맨드 리스트를 순서대로 꺼내어 처리합니다. D3D12에는 세 가지 주요 큐 타입이 있습니다.

| 큐 타입 (`D3D12_COMMAND_LIST_TYPE`) | 실행 가능한 작업 | 대표 용도 |
| --- | --- | --- |
| `DIRECT` | 그래픽스, 컴퓨트, 복사 모두 가능 | 메인 렌더링 루프, 스왑 체인 연결 |
| `COMPUTE` | 컴퓨트, 복사만 가능 | 비동기 컴퓨트(Async Compute), 파티클·조명 타일링 |
| `COPY` | 복사 명령만 가능 | CPU→GPU 텍스처/메시 스트리밍 |

**스왑 체인의 `Present()`는 반드시 `DIRECT` 큐를 사용해야 합니다.** 따라서 기본 큐는 다음과 같이 생성합니다.

```cpp
D3D12_COMMAND_QUEUE_DESC queueDesc{};
queueDesc.Type = D3D12_COMMAND_LIST_TYPE_DIRECT;
queueDesc.Priority = D3D12_COMMAND_QUEUE_PRIORITY_NORMAL;
queueDesc.Flags = D3D12_COMMAND_QUEUE_FLAG_NONE;
queueDesc.NodeMask = 0; // 단일 GPU 환경

ComPtr<ID3D12CommandQueue> commandQueue;
ThrowIfFailed(device->CreateCommandQueue(&queueDesc, IID_PPV_ARGS(&commandQueue)));
ThrowIfFailed(commandQueue->SetName(L"Main Direct Command Queue"));
```

---

## 3.5 `IDXGISwapChain4`와 트리플 버퍼링

화면에 그림을 그리는 도중 모니터가 그 화면을 읽어버리면 위아래가 어긋나 찢어지는 **티어링(Tearing)** 현상이 발생합니다. 이를 방지하기 위해 GPU는 화면에 보이는 **프론트 버퍼(Front Buffer)**와 다음 프레임을 그리는 **백 버퍼(Back Buffer)**를 분리해 번갈아 교체합니다.

### 왜 Flip Model과 트리플 버퍼링(`BufferCount = 3`)인가?

D3D12에서는 레거시 BitBlt 방식(`DISCARD`)이 지원되지 않으며, 반드시 **플립 모델(`DXGI_SWAP_EFFECT_FLIP_DISCARD`)**을 사용해야 합니다. 플립 모델은 백 버퍼를 복사하지 않고 디스플레이 컨트롤러의 포인터만 전환하므로 빠르고 효율적입니다.

| 버퍼 수 | 명칭 | 특징 |
| --- | --- | --- |
| 2 | 더블 버퍼링 | 메모리 절약. GPU가 프레임을 조금만 늦게 끝내도 VSync 대기 때문에 프레임이 급락할 수 있음 |
| **3** | **트리플 버퍼링** | **권장 기본값.** 한 버퍼가 화면 출력 중이어도 GPU가 다음 프레임을 여유롭게 병렬 기록 가능 |

### 티어링(가변 주사율/VSync OFF) 지원 확인

G-Sync/FreeSync 모니터나 VSync를 끈 창 모드에서 낮은 지연 시간을 얻으려면 `DXGI_SWAP_CHAIN_FLAG_ALLOW_TEARING`을 함께 확인합니다.

```cpp
BOOL allowTearing = FALSE;
if (FAILED(factory->CheckFeatureSupport(
        DXGI_FEATURE_PRESENT_ALLOW_TEARING, &allowTearing, sizeof(allowTearing))))
{
    allowTearing = FALSE;
}
```

### 스왑 체인 생성 코드

```cpp
static constexpr std::uint32_t kFrameCount = 3; // 트리플 버퍼링

DXGI_SWAP_CHAIN_DESC1 swapChainDesc{};
swapChainDesc.Width = width;
swapChainDesc.Height = height;
swapChainDesc.Format = DXGI_FORMAT_R8G8B8A8_UNORM;
swapChainDesc.Stereo = FALSE;
swapChainDesc.SampleDesc = { 1, 0 }; // Flip 모델에서는 반드시 MSAA 1x
swapChainDesc.BufferUsage = DXGI_USAGE_RENDER_TARGET_OUTPUT;
swapChainDesc.BufferCount = kFrameCount;
swapChainDesc.Scaling = DXGI_SCALING_STRETCH;
swapChainDesc.SwapEffect = DXGI_SWAP_EFFECT_FLIP_DISCARD;
swapChainDesc.AlphaMode = DXGI_ALPHA_MODE_UNSPECIFIED;
swapChainDesc.Flags = allowTearing ? DXGI_SWAP_CHAIN_FLAG_ALLOW_TEARING : 0;

ComPtr<IDXGISwapChain1> swapChain1;
ThrowIfFailed(factory->CreateSwapChainForHwnd(
    commandQueue.Get(), // D3D12에서는 Device가 아니라 CommandQueue를 넘깁니다!
    hwnd,
    &swapChainDesc,
    nullptr,
    nullptr,
    &swapChain1));

// Alt+Enter 자동 전체 화면 전환을 막아 앱이 직접 창 크기를 제어하도록 합니다.
ThrowIfFailed(factory->MakeWindowAssociation(hwnd, DXGI_MWA_NO_ALT_ENTER));

ComPtr<IDXGISwapChain4> swapChain;
ThrowIfFailed(swapChain1.As(&swapChain));
```

> **자주 하는 실수**: D3D11에서는 `CreateSwapChainForHwnd` 첫 번째 인자에 `ID3D11Device*`를 넘겼지만, **D3D12에서는 반드시 `ID3D12CommandQueue*`를 넘겨야 합니다.** 스왑 체인이 `Present()` 시점에 내부적으로 큐에 플러시를 요청하기 때문입니다.

---

## 3.6 백 버퍼용 RTV 디스크립터 힙 생성

스왑 체인이 생성되면 3개의 백 버퍼 리소스(`ID3D12Resource`)가 자동으로 만들어집니다. 그러나 GPU 파이프라인은 리소스 자체를 곧바로 렌더 타깃으로 바인딩하지 않고, 리소스의 포맷과 용도를 설명하는 **RTV(Render Target View) 디스크립터**를 통해 접근합니다.

디스크립터의 자세한 이론은 8장에서 깊게 다루지만, 백 버퍼를 지우고 그리기 위해 최소한의 RTV 힙과 3개의 RTV를 지금 만들어 둡니다.

```cpp
// 1. RTV 디스크립터 힙 생성 (CPU에서만 접근하므로 SHADER_VISIBLE 아님)
D3D12_DESCRIPTOR_HEAP_DESC rtvHeapDesc{};
rtvHeapDesc.NumDescriptors = kFrameCount;
rtvHeapDesc.Type = D3D12_DESCRIPTOR_HEAP_TYPE_RTV;
rtvHeapDesc.Flags = D3D12_DESCRIPTOR_HEAP_FLAG_NONE;

ComPtr<ID3D12DescriptorHeap> rtvHeap;
ThrowIfFailed(device->CreateDescriptorHeap(&rtvHeapDesc, IID_PPV_ARGS(&rtvHeap)));

// GPU 벤더마다 디스크립터 1개의 크기가 다르므로 반드시 런타임에 조회합니다.
const UINT rtvDescriptorSize =
    device->GetDescriptorHandleIncrementSize(D3D12_DESCRIPTOR_HEAP_TYPE_RTV);

// 2. 각 백 버퍼를 꺼내 RTV 생성
D3D12_CPU_DESCRIPTOR_HANDLE rtvHandle = rtvHeap->GetCPUDescriptorHandleForHeapStart();
ComPtr<ID3D12Resource> backBuffers[kFrameCount];

for (UINT i = 0; i < kFrameCount; ++i)
{
    ThrowIfFailed(swapChain->GetBuffer(i, IID_PPV_ARGS(&backBuffers[i])));
    ThrowIfFailed(backBuffers[i]->SetName(std::format(L"BackBuffer[{}]", i).c_str()));

    device->CreateRenderTargetView(backBuffers[i].Get(), nullptr, rtvHandle);
    rtvHandle.ptr += rtvDescriptorSize;
}
```

### 디스크립터 크기(`IncrementSize`)를 하드코딩하면 안 되는 이유

RTV, DSV, CBV/SRV/UAV 디스크립터 하나의 바이트 크기는 GPU 제조사(NVIDIA, AMD, Intel)와 드라이버 버전에 따라 달라질 수 있습니다. 따라서 항상 `device->GetDescriptorHandleIncrementSize()`로 얻은 값을 사용해 핸들 오프셋(`rtvHandle.ptr += i * rtvDescriptorSize`)을 계산해야 합니다.

---

## 3.7 `D3D12Context` 헤더 설계

이 장에서 구현한 모든 초기화 요소를 하나의 깔끔한 C++20 클래스로 묶어두면 4장에서 커맨드 리스트와 펜스 동기화를 곧바로 얹을 수 있습니다.

```cpp
// src/D3D12Context.h
#pragma once

#include "Core.h"
#include <array>

class D3D12Context
{
public:
    static constexpr std::uint32_t kFrameCount = 3;

    D3D12Context(HWND hwnd, std::uint32_t width, std::uint32_t height);
    ~D3D12Context() = default;

    D3D12Context(const D3D12Context&) = delete;
    D3D12Context& operator=(const D3D12Context&) = delete;

    [[nodiscard]] ID3D12Device* GetDevice() const noexcept { return m_device.Get(); }
    [[nodiscard]] ID3D12CommandQueue* GetCommandQueue() const noexcept { return m_commandQueue.Get(); }
    [[nodiscard]] IDXGISwapChain4* GetSwapChain() const noexcept { return m_swapChain.Get(); }
    [[nodiscard]] std::uint32_t GetCurrentBackBufferIndex() const noexcept
    {
        return m_swapChain->GetCurrentBackBufferIndex();
    }
    [[nodiscard]] ID3D12Resource* GetBackBuffer(std::uint32_t index) const noexcept
    {
        return m_backBuffers[index].Get();
    }
    [[nodiscard]] D3D12_CPU_DESCRIPTOR_HANDLE GetRtvHandle(std::uint32_t index) const noexcept
    {
        D3D12_CPU_DESCRIPTOR_HANDLE handle = m_rtvHeap->GetCPUDescriptorHandleForHeapStart();
        handle.ptr += static_cast<SIZE_T>(index) * m_rtvDescriptorSize;
        return handle;
    }
    [[nodiscard]] bool IsTearingSupported() const noexcept { return m_allowTearing; }

private:
    void EnableDebugLayer(UINT& dxgiFactoryFlags);
    ComPtr<IDXGIAdapter1> SelectAdapter(IDXGIFactory6* factory);
    void CreateCommandQueue();
    void CreateSwapChain(IDXGIFactory6* factory, HWND hwnd, std::uint32_t width, std::uint32_t height);
    void CreateRtvHeapAndViews();

    ComPtr<ID3D12Device> m_device;
    ComPtr<ID3D12CommandQueue> m_commandQueue;
    ComPtr<IDXGISwapChain4> m_swapChain;
    ComPtr<ID3D12DescriptorHeap> m_rtvHeap;
    std::array<ComPtr<ID3D12Resource>, kFrameCount> m_backBuffers{};

    UINT m_rtvDescriptorSize{};
    bool m_allowTearing{};
};
```

> **참고**: `DXGI_FORMAT_R8G8B8A8_UNORM` 스왑 체인은 가장 보편적인 포맷입니다. 향후 12장에서 감마 보정(sRGB)을 다룰 때는 `CreateRenderTargetView()`의 두 번째 인자(`D3D12_RENDER_TARGET_VIEW_DESC`)에서 `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`를 지정해 Flip 모델의 호환성 제약 없이 자동 선형→sRGB 변환을 활용할 수 있습니다.

---

## 요약

- **`ID3D12Debug` 디버그 레이어**는 반드시 `D3D12CreateDevice()` 이전에 활성화해야 하며, `ID3D12InfoQueue`와 함께 사용하면 심각한 오류를 즉시 중단점으로 포착할 수 있습니다.
- **`IDXGIFactory6::EnumAdapterByGpuPreference`**로 고성능 GPU 어댑터를 선택하고, 소프트웨어 어댑터(`DXGI_ADAPTER_FLAG_SOFTWARE`)를 건너뛰되 실패 시 WARP로 폴백합니다.
- **`ID3D12Device`**는 거의 모든 D3D12 객체를 생성하는 공장이며, **`ID3D12CommandQueue`**는 GPU가 실행할 커맨드 리스트를 제출받는 대기열입니다.
- D3D12 스왑 체인은 **플립 모델(`DXGI_SWAP_EFFECT_FLIP_DISCARD`)**과 **트리플 버퍼링(`BufferCount = 3`)**을 기본으로 사용하며, `CreateSwapChainForHwnd`에 디바이스가 아닌 **커맨드 큐**를 전달합니다.
- 백 버퍼를 렌더 타깃으로 쓰려면 **RTV 디스크립터 힙**을 만들고 `GetDescriptorHandleIncrementSize()`로 오프셋을 계산해 각 버퍼의 RTV를 생성합니다.

---

## 연습문제

1. `D3D12CreateDevice()`를 호출한 **이후**에 `EnableDebugLayer()`를 호출하면 어떤 문제가 발생하는지 설명해 보세요.
2. 노트북(내장 GPU + 외장 GPU) 환경에서 `EnumAdapters1()` 대신 `EnumAdapterByGpuPreference(..., DXGI_GPU_PREFERENCE_HIGH_PERFORMANCE, ...)`를 사용하는 이유를 설명해 보세요.
3. D3D12에서 `CreateSwapChainForHwnd()`의 첫 번째 매개변수에 `ID3D12Device*`가 아닌 `ID3D12CommandQueue*`를 넘겨야 하는 이유를 설명해 보세요.
4. `DXGI_SWAP_EFFECT_FLIP_DISCARD`를 사용할 때 더블 버퍼링(2개)보다 트리플 버퍼링(3개)이 프레임 안정성 측면에서 유리한 이유를 서술해 보세요.
5. `DXGI_ADAPTER_DESC1` 정보를 활용해 애플리케이션 시작 시 시스템의 **모든** GPU 어댑터 이름, 전용 VRAM(MB/GB), 벤더 ID, 소프트웨어 어댑터 여부를 출력 창(`OutputDebugStringW`)에 나열하는 디버그 함수를 작성해 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정과 Win32 창](ch02-개발환경설정과Win32창.md) | [목차](00-목차.md) | [다음: 4장. Command Allocator, Command List와 Fence 동기화 ▶](ch04-CommandList와Fence동기화.md)
