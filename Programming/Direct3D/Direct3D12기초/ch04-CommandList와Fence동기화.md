# 4장. Command Allocator, Command List와 Fence 동기화

📖 [◀ 이전: 3장. DXGI, Device, Command Queue와 Swap Chain](ch03-DXGIDeviceCommandQueue와SwapChain.md) | [목차](00-목차.md) | [다음: 5장. 리소스 배리어와 메모리 힙 ▶](ch05-리소스배리어와메모리힙.md)

---

3장에서 `ID3D12Device`, `ID3D12CommandQueue`, `IDXGISwapChain4`, 그리고 백 버퍼용 RTV 디스크립터 힙을 만들었습니다. 이제 드디어 **GPU에 실제 명령을 기록하고 제출하여 화면에 색을 출력하는 순간**입니다.

이를 위해 Direct3D 12의 핵심 삼총사인 **`ID3D12CommandAllocator`**, **`ID3D12GraphicsCommandList`**, **`ID3D12Fence`**를 깊이 이해해야 합니다. 이 장을 마치면 트리플 버퍼링과 **프레임 리소스(Frame Resource)** 패턴으로 CPU와 GPU가 동시에 겹쳐 일하는 고효율 렌더링 루프를 완성하게 됩니다.

---

## 4.1 왜 Command Allocator와 Command List가 분리되어 있을까?

D3D12를 처음 접하는 개발자가 가장 궁금해하는 점은 "명령 목록 하나만 있으면 될 텐데 왜 `CommandAllocator`와 `CommandList` 두 개로 쪼개 두었는가?"입니다.

| 객체 | 역할 | 재사용 및 수명 규칙 |
| --- | --- | --- |
| **`ID3D12CommandAllocator`** | 기록된 GPU 명령들이 실제로 저장되는 **메모리 풀(Backing Memory)** | GPU가 해당 메모리의 명령을 **모두 실행 완료한 뒤에만** `Reset()` 가능 |
| **`ID3D12GraphicsCommandList`** | GPU 명령을 기록하는 **가벼운 인터페이스(기록기)** | `ExecuteCommandLists()`로 제출한 **직후에도** 다른 Allocator를 연결해 즉시 `Reset()` 가능 |

핵심 이유는 **메모리 할당과 병렬 실행의 효율성** 때문입니다.

- `CommandList`는 제출 직후 GPU가 내부 메모리(Allocator에 저장된 바이트열)를 읽는 동안에도, CPU는 같은 `CommandList` 객체를 **다른 빈 `CommandAllocator`**에 연결해 다음 프레임 명령을 곧바로 기록할 수 있습니다.
- `CommandAllocator`는 프레임마다 3개(트리플 버퍼링)씩 준비해 두고, GPU가 이전 프레임 작업을 끝낸 슬롯의 할당자만 순환하며 `Reset()`합니다. 이렇게 하면 매 프레임 커맨드 버퍼 메모리를 새로 할당·해제하지 않아도 됩니다.

> **비유**: `CommandAllocator`는 **카세트 테이프(실제 데이터가 담기는 공간)**이고, `CommandList`는 **녹음기(기록 인터페이스)**입니다. 녹음기로 테이프 A에 녹음해 GPU 플레이어에 넘겨준 뒤, GPU가 테이프 A를 재생하는 동안에도 CPU는 같은 녹음기에 새 테이프 B를 끼워 곧바로 다음 곡을 녹음할 수 있습니다.

---

## 4.2 커맨드 기록·제출 생명주기

`CommandAllocator`와 `CommandList`를 생성하고 사용하는 정확한 생명주기는 다음과 같습니다.

1. **생성**: `CreateCommandAllocator()`와 `CreateCommandList()`를 호출합니다.
   - 주의: `CreateCommandList()`는 생성 직후 **열림(Open/Recording)** 상태입니다. 루프 시작 전에 `Reset()`을 호출할 수 있도록 반드시 직후에 **`Close()`**를 한 번 호출해 두어야 합니다.
2. **초기화 (`Reset`)**:
   - `allocator->Reset()`: 할당자가 보유한 메모리를 비우고 처음부터 다시 기록할 준비를 합니다. (**GPU가 해당 할당자를 완전히 다 쓴 상태여야 합니다!**)
   - `commandList->Reset(allocator, initialPso)`: 커맨드 리스트를 열림(Open) 상태로 전환하고 새 할당자에 연결합니다. 아직 그리기용 PSO가 없으므로 이 장에서는 `nullptr`을 넘깁니다.
3. **명령 기록**: `ResourceBarrier()`, `ClearRenderTargetView()`, `DrawIndexedInstanced()` 등의 명령을 기록합니다.
4. **닫기 (`Close`)**: `commandList->Close()`를 호출해 기록을 마칩니다. 닫히지 않은 리스트는 제출할 수 없습니다.
5. **제출 (`ExecuteCommandLists`)**: `commandQueue->ExecuteCommandLists(1, lists)`로 GPU에 작업을 넘깁니다.

```cpp
// 생성 예제 (초기 프레임용)
ComPtr<ID3D12CommandAllocator> allocator;
ThrowIfFailed(device->CreateCommandAllocator(
    D3D12_COMMAND_LIST_TYPE_DIRECT,
    IID_PPV_ARGS(&allocator)));

ComPtr<ID3D12GraphicsCommandList> commandList;
ThrowIfFailed(device->CreateCommandList(
    0,                              // 단일 GPU 노드 마스크
    D3D12_COMMAND_LIST_TYPE_DIRECT, // 할당자와 같은 타입이어야 함
    allocator.Get(),
    nullptr,                        // 초기 PSO (화면 지우기만 할 때는 nullptr 가능)
    IID_PPV_ARGS(&commandList)));

// CreateCommandList는 열린 상태로 생성되므로, 루프에서 Reset()하기 위해 바로 닫아둡니다.
ThrowIfFailed(commandList->Close());
```

> **자주 하는 실수**: `CreateCommandList()` 직후 `Close()`를 잊어버리고 첫 프레임에서 `commandList->Reset()`을 호출하면 디버그 레이어가 즉시 `Reset called on an already open command list` 오류를 발생시킵니다.

---

## 4.3 `ID3D12Fence`를 이용한 CPU–GPU 동기화

CPU가 `ExecuteCommandLists()`를 호출해도 GPU는 한참 뒤에나 그 명령을 실행합니다. CPU가 GPU의 작업 진행도를 안전하게 확인하기 위해 사용하는 객체가 **`ID3D12Fence`**입니다.

### Fence의 원리: 단조 증가하는 64비트 숫자

`ID3D12Fence`는 내부적으로 **64비트 부호 없는 정수(`UINT64`)**를 하나 유지하는 동기화 카운터입니다. 동작 원리는 놀라울 정도로 단순합니다.

1. CPU가 `commandQueue->Signal(fence.Get(), value)`를 호출하면, **큐에 앞서 제출된 모든 GPU 명령이 끝난 시점에 Fence의 값을 `value`로 갱신하라**는 마커가 GPU 큐에 삽입됩니다.
2. CPU는 언제든 `fence->GetCompletedValue()`로 **GPU가 현재까지 완료한 가장 큰 값**을 읽을 수 있습니다.
3. 아직 `GetCompletedValue() < targetValue`라면, Windows 이벤트 핸들(`HANDLE`)과 `fence->SetEventOnCompletion(targetValue, fenceEvent)`를 이용해 GPU가 `targetValue`에 도달할 때까지 CPU 스레드를 효율적으로 재워(`WaitForSingleObject`) 기다립니다.

```cpp
// Fence 및 Win32 이벤트 생성
ComPtr<ID3D12Fence> fence;
UINT64 nextFenceValue = 1;
ThrowIfFailed(device->CreateFence(0, D3D12_FENCE_FLAG_NONE, IID_PPV_ARGS(&fence)));

HANDLE fenceEvent = CreateEventW(nullptr, FALSE, FALSE, nullptr);
if (!fenceEvent)
{
    ThrowIfFailed(HRESULT_FROM_WIN32(GetLastError()));
}
```

### 특정 Fence 값까지 대기하는 헬퍼 함수

```cpp
void WaitForFenceValue(ID3D12Fence* fence, HANDLE fenceEvent, UINT64 targetValue)
{
    if (fence->GetCompletedValue() < targetValue)
    {
        ThrowIfFailed(fence->SetEventOnCompletion(targetValue, fenceEvent));
        WaitForSingleObject(fenceEvent, INFINITE);
    }
}
```

> **주의**: `fence->GetCompletedValue()`가 `UINT64_MAX`(`0xFFFFFFFFFFFFFFFF`)를 반환했다면 GPU가 충돌하거나 디바이스가 제거(`DXGI_ERROR_DEVICE_REMOVED`)되었다는 뜻입니다. 실무 엔진에서는 이를 감지해 오류 로그와 GPU 브레드크럼(DRED) 정보를 남깁니다.

---

## 4.4 왜 매 프레임 GPU를 끝까지 기다리면(Flush) 안 될까?

초보자가 가장 먼저 떠올리는 동기화 방식은 매 프레임 끝에 `WaitForGpu()`를 호출해 GPU가 완전히 끝날 때까지 CPU를 멈추는 것입니다.

```text
[나쁜 예: 매 프레임 WaitForGpu() 호출 — 직렬화]
프레임 1: [CPU 기록] ──► [GPU 실행] ──► (CPU 유휴 대기...)
프레임 2:                               [CPU 기록] ──► [GPU 실행] ──► (CPU 유휴 대기...)
```

이렇게 하면 동기화 버그는 피할 수 있지만 **CPU와 GPU가 절대 동시에 일하지 못해** 프레임 타임이 `CPU 시간 + GPU 시간`으로 늘어납니다.

반면 트리플 버퍼링과 함께 **프레임 리소스(Frame Resource)** 패턴을 사용하면 CPU와 GPU가 자연스럽게 겹쳐서(Overlap) 실행됩니다.

```text
[좋은 예: Frame Resource (N = 3) — CPU/GPU 병렬 파이프라인]
CPU: [기록 F0][기록 F1][기록 F2][F0 완료 확인 → 기록 F3][기록 F4]
GPU:          [실행 F0][실행 F1][실행 F2][실행 F3][실행 F4]
```

- CPU는 GPU가 아직 F0, F1을 실행하는 동안 여유롭게 F2를 기록합니다.
- **오직** 같은 슬롯(예: F0의 `CommandAllocator`)을 다시 재사용해야 하는 시점에만 `WaitForFenceValue(frame.fenceValue)`를 호출합니다.
- GPU가 이미 F0을 끝내놓았다면 대기 시간은 **0ms**가 됩니다.

---

## 4.5 프레임 리소스(Frame Resource) 패턴 구현

각 백 버퍼 슬롯(`0, 1, 2`)마다 독립적인 `CommandAllocator`와 완료 기준 `fenceValue`를 묶어 `FrameContext` 구조체로 관리합니다. (9장에서는 여기에 프레임별 상수 버퍼도 추가합니다.)

```cpp
struct FrameContext
{
    ComPtr<ID3D12CommandAllocator> commandAllocator;
    UINT64 fenceValue = 0;
};
```

### `D3D12Renderer` 전체 구현 예시

3장의 `D3D12Context` 기반 위에 `CommandList`, `FrameContext[3]`, `Fence`, 그리고 **시간에 따라 부드럽게 변하는 배경색으로 화면을 지우는 `Render()`** 메서드를 갖춘 완성된 클래스입니다.

```cpp
// src/D3D12Renderer.h
#pragma once

#include "Core.h"
#include <array>

class D3D12Renderer
{
public:
    static constexpr std::uint32_t kFrameCount = 3;

    D3D12Renderer(HWND hwnd, std::uint32_t width, std::uint32_t height);
    ~D3D12Renderer();

    D3D12Renderer(const D3D12Renderer&) = delete;
    D3D12Renderer& operator=(const D3D12Renderer&) = delete;

    void Render(float totalTimeSeconds);
    void WaitForGpu();

private:
    struct FrameContext
    {
        ComPtr<ID3D12CommandAllocator> commandAllocator;
        UINT64 fenceValue = 0;
    };

    void InitDeviceAndSwapChain(HWND hwnd, std::uint32_t width, std::uint32_t height);
    void InitCommandObjectsAndFence();
    void WaitForFenceValue(UINT64 targetValue);

    ComPtr<ID3D12Device> m_device;
    ComPtr<ID3D12CommandQueue> m_commandQueue;
    ComPtr<IDXGISwapChain4> m_swapChain;
    ComPtr<ID3D12DescriptorHeap> m_rtvHeap;
    std::array<ComPtr<ID3D12Resource>, kFrameCount> m_backBuffers{};
    UINT m_rtvDescriptorSize{};
    bool m_allowTearing{};

    std::array<FrameContext, kFrameCount> m_frames{};
    ComPtr<ID3D12GraphicsCommandList> m_commandList;

    ComPtr<ID3D12Fence> m_fence;
    UINT64 m_nextFenceValue = 1;
    HANDLE m_fenceEvent{};
};
```

```cpp
// src/D3D12Renderer.cpp (핵심 메서드 발췌)
#include "D3D12Renderer.h"
#include <cmath>

D3D12Renderer::D3D12Renderer(HWND hwnd, std::uint32_t width, std::uint32_t height)
{
    InitDeviceAndSwapChain(hwnd, width, height);
    InitCommandObjectsAndFence();
}

D3D12Renderer::~D3D12Renderer()
{
    // 소멸 시 GPU가 아직 사용 중인 리소스를 해제하지 않도록 반드시 모든 작업을 대기합니다!
    WaitForGpu();

    if (m_fenceEvent)
    {
        CloseHandle(m_fenceEvent);
        m_fenceEvent = nullptr;
    }
}

void D3D12Renderer::InitCommandObjectsAndFence()
{
    for (std::uint32_t i = 0; i < kFrameCount; ++i)
    {
        ThrowIfFailed(m_device->CreateCommandAllocator(
            D3D12_COMMAND_LIST_TYPE_DIRECT,
            IID_PPV_ARGS(&m_frames[i].commandAllocator)));
        ThrowIfFailed(m_frames[i].commandAllocator->SetName(
            std::format(L"CommandAllocator[{}]", i).c_str()));
    }

    ThrowIfFailed(m_device->CreateCommandList(
        0,
        D3D12_COMMAND_LIST_TYPE_DIRECT,
        m_frames[0].commandAllocator.Get(),
        nullptr,
        IID_PPV_ARGS(&m_commandList)));
    ThrowIfFailed(m_commandList->SetName(L"Main Graphics CommandList"));

    // 첫 프레임의 Reset()을 위해 열린 상태로 생성된 리스트를 즉시 닫아둡니다.
    ThrowIfFailed(m_commandList->Close());

    ThrowIfFailed(m_device->CreateFence(0, D3D12_FENCE_FLAG_NONE, IID_PPV_ARGS(&m_fence)));
    ThrowIfFailed(m_fence->SetName(L"Main Frame Fence"));

    m_fenceEvent = CreateEventW(nullptr, FALSE, FALSE, nullptr);
    if (!m_fenceEvent)
    {
        ThrowIfFailed(HRESULT_FROM_WIN32(GetLastError()));
    }
}

void D3D12Renderer::WaitForFenceValue(UINT64 targetValue)
{
    if (m_fence->GetCompletedValue() < targetValue)
    {
        ThrowIfFailed(m_fence->SetEventOnCompletion(targetValue, m_fenceEvent));
        WaitForSingleObject(m_fenceEvent, INFINITE);
    }
}

void D3D12Renderer::WaitForGpu()
{
    if (!m_commandQueue || !m_fence || !m_fenceEvent)
    {
        return;
    }

    const UINT64 valueToWait = m_nextFenceValue++;
    ThrowIfFailed(m_commandQueue->Signal(m_fence.Get(), valueToWait));
    WaitForFenceValue(valueToWait);
}

void D3D12Renderer::Render(float totalTimeSeconds)
{
    // 1. 이번에 그릴 백 버퍼 인덱스 확인 및 해당 슬롯의 이전 GPU 작업 완료 대기
    const std::uint32_t frameIndex = m_swapChain->GetCurrentBackBufferIndex();
    FrameContext& frame = m_frames[frameIndex];
    WaitForFenceValue(frame.fenceValue);

    // 2. Allocator와 CommandList 재설정 (명령 기록 시작)
    ThrowIfFailed(frame.commandAllocator->Reset());
    ThrowIfFailed(m_commandList->Reset(frame.commandAllocator.Get(), nullptr));

    ID3D12Resource* backBuffer = m_backBuffers[frameIndex].Get();

    // 3. 리소스 상태 전환: PRESENT -> RENDER_TARGET (자세한 원리는 5장)
    D3D12_RESOURCE_BARRIER toRenderTarget{};
    toRenderTarget.Type = D3D12_RESOURCE_BARRIER_TYPE_TRANSITION;
    toRenderTarget.Flags = D3D12_RESOURCE_BARRIER_FLAG_NONE;
    toRenderTarget.Transition.pResource = backBuffer;
    toRenderTarget.Transition.StateBefore = D3D12_RESOURCE_STATE_PRESENT;
    toRenderTarget.Transition.StateAfter = D3D12_RESOURCE_STATE_RENDER_TARGET;
    toRenderTarget.Transition.Subresource = D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES;
    m_commandList->ResourceBarrier(1, &toRenderTarget);

    // 4. 현재 백 버퍼의 RTV 핸들을 계산하고 부드럽게 변하는 색으로 화면 지우기
    D3D12_CPU_DESCRIPTOR_HANDLE rtvHandle = m_rtvHeap->GetCPUDescriptorHandleForHeapStart();
    rtvHandle.ptr += static_cast<SIZE_T>(frameIndex) * m_rtvDescriptorSize;

    const float clearColor[4] = {
        0.10f + 0.10f * std::sin(totalTimeSeconds),
        0.18f + 0.12f * std::sin(totalTimeSeconds + 2.094f),
        0.35f + 0.15f * std::sin(totalTimeSeconds + 4.188f),
        1.0f
    };
    m_commandList->ClearRenderTargetView(rtvHandle, clearColor, 0, nullptr);

    // 5. 리소스 상태 전환: RENDER_TARGET -> PRESENT
    D3D12_RESOURCE_BARRIER toPresent{};
    toPresent.Type = D3D12_RESOURCE_BARRIER_TYPE_TRANSITION;
    toPresent.Flags = D3D12_RESOURCE_BARRIER_FLAG_NONE;
    toPresent.Transition.pResource = backBuffer;
    toPresent.Transition.StateBefore = D3D12_RESOURCE_STATE_RENDER_TARGET;
    toPresent.Transition.StateAfter = D3D12_RESOURCE_STATE_PRESENT;
    toPresent.Transition.Subresource = D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES;
    m_commandList->ResourceBarrier(1, &toPresent);

    // 6. 기록 종료 및 커맨드 큐에 제출
    ThrowIfFailed(m_commandList->Close());
    ID3D12CommandList* commandLists[] = { m_commandList.Get() };
    m_commandQueue->ExecuteCommandLists(1, commandLists);

    // 7. 화면 표시 (VSync ON: syncInterval = 1)
    ThrowIfFailed(m_swapChain->Present(1, 0));

    // 8. 현재 프레임의 완료 Fence 마커 삽입 (다음에 이 슬롯을 쓸 때 확인)
    frame.fenceValue = m_nextFenceValue++;
    ThrowIfFailed(m_commandQueue->Signal(m_fence.Get(), frame.fenceValue));
}
```

### `main.cpp` 연결 및 실행 결과

2장의 `main.cpp` 루프에서 누적 시간 `totalTime`을 계산해 `renderer.Render(totalTime)`을 호출하면, **디버그 레이어 경고 0개**로 부드러운 파란빛 그라데이션 색상이 변하는 첫 번째 Direct3D 12 창이 완성됩니다!

```cpp
D3D12Renderer renderer(window.GetHandle(), window.GetWidth(), window.GetHeight());
float totalTime = 0.0f;

while (window.PumpMessages())
{
    // deltaTime 계산 생략
    totalTime += deltaTime;

    if (!window.IsMinimized())
    {
        renderer.Render(totalTime);
    }
}
```

> **참고**: `Present(1, 0)`에서 첫 번째 인자 `1`은 **수직 동기화(VSync) 1주기 대기**를 의미합니다. 만약 3장에서 확인한 `m_allowTearing`이 `true`이고 VSync를 끄고 싶다면 `Present(0, DXGI_PRESENT_ALLOW_TEARING)`을 호출할 수 있습니다.

---

## 4.6 흔히 겪는 동기화 및 커맨드 리스트 실수 체크리스트

1부 코드를 직접 작성하다가 디버그 레이어 오류를 만난다면 아래 5가지를 먼저 확인하세요.

| 증상 / 오류 | 원인 | 해결 방법 |
| --- | --- | --- |
| `Reset called on an already open command list` | `CreateCommandList()` 직후 `Close()`를 누락 | 생성 직후 `commandList->Close()` 호출 |
| `Command allocator is still in use by the GPU` | GPU가 아직 실행 중인 프레임의 `CommandAllocator`를 `Reset()` | `WaitForFenceValue(frame.fenceValue)` 이후에 `Reset()` |
| `ResourceBarrier` 상태 불일치 오류 | `PRESENT`로 전환하지 않고 `Present()` 호출 | 드로우/클리어 후 반드시 `RENDER_TARGET → PRESENT` 전환 |
| 프로그램 종료 시 디버그 레이어 크래시/누수 | 소멸자에서 GPU가 끝날 때까지 기다리지 않음 | `~D3D12Renderer()` 첫 줄에서 `WaitForGpu()` 호출 |
| `ExecuteCommandLists` 실패 | 기록 중인(`Close()` 안 된) 리스트 제출 | `ExecuteCommandLists()` 전에 반드시 `Close()` 호출 |

---

## 요약

- **`ID3D12CommandAllocator`**는 GPU 명령의 실제 메모리 풀이며 GPU가 실행을 마쳐야 `Reset()`할 수 있고, **`ID3D12GraphicsCommandList`**는 제출 직후에도 다른 할당자와 함께 즉시 재사용할 수 있습니다.
- `CreateCommandList()`는 **열림(Open)** 상태로 생성되므로, 렌더링 루프 진입 전에 반드시 `Close()`를 한 번 호출해야 합니다.
- **`ID3D12Fence`**는 단조 증가하는 64비트 숫자로 CPU–GPU 완료 시점을 추적하며, `Signal()`, `GetCompletedValue()`, `SetEventOnCompletion()` 조합으로 안전하게 대기합니다.
- 매 프레임 `WaitForGpu()`로 GPU를 비우면 병렬성이 무너지므로, **`FrameContext` 배열(트리플 버퍼링)**로 프레임별 할당자와 `fenceValue`를 분리하는 **프레임 리소스 패턴**을 사용합니다.
- 프로그램 종료 시에는 반드시 **`WaitForGpu()`**를 호출해 GPU가 모든 리소스 참조를 놓은 뒤 COM 객체가 해제되도록 합니다.

---

## 연습문제

1. `CommandAllocator`와 `CommandList`를 별도의 객체로 분리한 설계가 멀티스레드 커맨드 기록과 프레임 재사용에 어떤 이점을 주는지 설명해 보세요.
2. `FrameContext`의 `fenceValue`를 초기값 `0`으로 두었을 때, 첫 프레임(`Render()` 최초 호출)에서 `WaitForFenceValue(0)`이 대기하지 않고 즉시 통과하는 이유를 `CreateFence(0, ...)`의 초기값과 연결해 설명해 보세요.
3. `m_swapChain->Present(1, 0)`과 `m_commandQueue->Signal(m_fence.Get(), frame.fenceValue)`의 순서를 이해하고, `Present()` 호출 시점에 내부적으로 어떤 일이 일어나는지 조사해 보세요.
4. `D3D12Renderer::Render()`에서 `m_allowTearing`이 `true`일 때 `V` 키를 눌러 VSync ON(`Present(1, 0)`) / OFF(`Present(0, DXGI_PRESENT_ALLOW_TEARING)`)를 실시간으로 토글하도록 확장하고, 창 제목의 FPS 변화를 관찰해 보세요.
5. `~D3D12Renderer()`에서 `WaitForGpu()` 호출을 주석 처리한 뒤 디버그 빌드로 프로그램을 종료해 보고, Visual Studio 출력 창에 어떤 디버그 레이어 경고가 나오는지 확인해 보세요.

---

📖 [◀ 이전: 3장. DXGI, Device, Command Queue와 Swap Chain](ch03-DXGIDeviceCommandQueue와SwapChain.md) | [목차](00-목차.md) | [다음: 5장. 리소스 배리어와 메모리 힙 ▶](ch05-리소스배리어와메모리힙.md)
