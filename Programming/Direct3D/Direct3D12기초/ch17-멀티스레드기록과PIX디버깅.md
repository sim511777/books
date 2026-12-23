# 17장. 멀티스레드 커맨드 기록, D3D12MA와 PIX 디버깅

📖 [◀ 이전: 16장. 컴퓨트 셰이더와 UAV 활용](ch16-컴퓨트셰이더와UAV활용.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: PBR 미니 3D 뷰어 ▶](ch18-실전프로젝트PBR미니3D뷰어.md)

---

수천 개의 오브젝트가 등장하는 실제 3D 게임이나 뷰어에서는 GPU가 그리기 명령을 실행하는 시간보다 CPU가 그 명령을 준비해 제출하는 시간이 더 길어지는 **CPU 병목(CPU-bound)** 현상이 자주 발생합니다. Direct3D 12는 애초에 **멀티코어 CPU에서 커맨드 리스트를 병렬로 기록**할 수 있도록 설계되었으며, 메모리 역시 개발자가 직접 풀링·관리해 드라이버 오버헤드를 줄일 수 있습니다.

이 장에서는 C++20의 `std::jthread`를 활용한 멀티스레드 커맨드 기록 패턴, 업계 표준 메모리 할당자 **D3D12MA(D3D12MemoryAllocator)**, 그리고 GPU 버그와 병목을 추적하는 **PIX on Windows** 및 **DRED** 디버깅 워크플로를 다룹니다.

---

## 17.1 D3D12 멀티스레드 커맨드 기록 아키텍처

Direct3D 11에서는 단일 `ID3D11DeviceContext`에 의존해야 했고, `Deferred Context`는 드라이버 내부 락(Lock)과 명령 번역 비용 때문에 기대만큼 확장되지 않았습니다. 반면 Direct3D 12는 **커맨드 기록(`ID3D12GraphicsCommandList`)**과 **메모리 저장소(`ID3D12CommandAllocator`)**와 **GPU 제출(`ID3D12CommandQueue`)**을 완전히 분리합니다.

멀티스레드 기록의 핵심 원칙은 매우 단순합니다.

1. **스레드마다 독립적인 `CommandAllocator`와 `CommandList` 쌍**을 가집니다.
2. 프레임 리소스(더블/트리플 버퍼링)를 고려해 총 **`FrameCount * WorkerCount`**개의 할당자를 미리 생성합니다.
3. 워커 스레드는 자신에게 할당된 오브젝트 청크(Chunk)를 병렬로 기록한 뒤 `Close()` 합니다.
4. 모든 워커가 끝나면 **메인 스레드**가 커맨드 리스트 포인터 배열을 모아 `commandQueue->ExecuteCommandLists()`를 한 번에 호출합니다.

```text
[프레임 N 시작 - 메인 스레드]
  ├─ 프리 패스 커맨드 리스트 기록 (리소스 배리어, 렌더 타깃/깊이 클리어)
  ├─ 워커 스레드 0 (CmdAlloc[N][0], CmdList[N][0]) ── 오브젝트 0 ~ 499 기록 ──┐
  ├─ 워커 스레드 1 (CmdAlloc[N][1], CmdList[N][1]) ── 오브젝트 500 ~ 999 기록 ─┼─ 동기화 (std::latch)
  ├─ 워커 스레드 2 (CmdAlloc[N][2], CmdList[N][2]) ── 오브젝트 1000 ~ 1499 ───┘
  ├─ 포스트 패스 커맨드 리스트 기록 (UI 오버레이, Present 전 배리어)
  └─ ExecuteCommandLists([Pre, Worker0, Worker1, Worker2, Post]) -> Present()
```

### 스레드 안전성 규칙

| 객체 | 동시 접근 안전 여부 | 주의사항 |
| --- | --- | --- |
| `ID3D12Device` | **안전** | PSO, 리소스, 디스크립터 생성은 여러 스레드에서 호출 가능 |
| `ID3D12CommandAllocator` | **안전하지 않음** | 두 개의 커맨드 리스트가 동시에 같은 할당자에 기록 금지 |
| `ID3D12GraphicsCommandList` | **안전하지 않음** | 반드시 단일 스레드에서만 기록하고 `Close()` |
| `ID3D12CommandQueue` | **제한적 안전** | `ExecuteCommandLists` 호출 자체는 스레드 안전하지만 제출 순서 보장을 위해 메인 스레드에서 일괄 제출 권장 |

### C++20 워커 스레드 병렬 기록 예제

다음 코드는 `std::jthread`와 `std::latch`를 이용해 씬의 렌더 아이템 목록을 여러 워커 스레드에 나누어 기록하는 실전 패턴입니다.

```cpp
#include <d3d12.h>
#include <wrl/client.h>
#include <vector>
#include <thread>
#include <latch>
#include <algorithm>

using Microsoft::WRL::ComPtr;

struct WorkerCommandContext
{
    ComPtr<ID3D12CommandAllocator> allocator;
    ComPtr<ID3D12GraphicsCommandList> cmdList;
};

struct FrameThreadData
{
    std::vector<WorkerCommandContext> workers;
    WorkerCommandContext prePass;
    WorkerCommandContext postPass;
};

void RecordSceneParallel(
    FrameThreadData& frameData,
    ID3D12CommandQueue* cmdQueue,
    ID3D12RootSignature* rootSig,
    ID3D12PipelineState* pso,
    ID3D12DescriptorHeap* cbvSrvHeap,
    D3D12_CPU_DESCRIPTOR_HANDLE rtvHandle,
    D3D12_CPU_DESCRIPTOR_HANDLE dsvHandle,
    const D3D12_VIEWPORT& viewport,
    const D3D12_RECT& scissorRect,
    const std::vector<RenderItem>& items)
{
    const size_t workerCount = frameData.workers.size();
    const size_t itemsPerWorker = (items.size() + workerCount - 1) / workerCount;

    // 1단계: 프리 패스 (렌더 타깃 전환, 클리어)
    ThrowIfFailed(frameData.prePass.allocator->Reset());
    ThrowIfFailed(frameData.prePass.cmdList->Reset(frameData.prePass.allocator.Get(), nullptr));
    RecordPrePass(frameData.prePass.cmdList.Get(), rtvHandle, dsvHandle);
    ThrowIfFailed(frameData.prePass.cmdList->Close());

    // 2단계: 워커 스레드 병렬 기록
    std::latch doneLatch(static_cast<std::ptrdiff_t>(workerCount));
    std::vector<std::jthread> threads;
    threads.reserve(workerCount);

    for (size_t w = 0; w < workerCount; ++w)
    {
        const size_t beginIdx = w * itemsPerWorker;
        const size_t endIdx = std::min(beginIdx + itemsPerWorker, items.size());

        threads.emplace_back([&, w, beginIdx, endIdx]()
        {
            auto& ctx = frameData.workers[w];
            ThrowIfFailed(ctx.allocator->Reset());
            ThrowIfFailed(ctx.cmdList->Reset(ctx.allocator.Get(), pso));

            // 주의: 각 커맨드 리스트마다 루트 시그니처, 힙, 뷰포트, 렌더 타깃을 다시 설정해야 함!
            ID3D12GraphicsCommandList* cmd = ctx.cmdList.Get();
            cmd->SetGraphicsRootSignature(rootSig);
            ID3D12DescriptorHeap* heaps[] = { cbvSrvHeap };
            cmd->SetDescriptorHeaps(1, heaps);
            cmd->RSSetViewports(1, &viewport);
            cmd->RSSetScissorRects(1, &scissorRect);
            cmd->OMSetRenderTargets(1, &rtvHandle, FALSE, &dsvHandle);
            cmd->IASetPrimitiveTopology(D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST);

            for (size_t i = beginIdx; i < endIdx; ++i)
            {
                DrawRenderItem(cmd, items[i]);
            }

            ThrowIfFailed(cmd->Close());
            doneLatch.count_down();
        });
    }

    // 3단계: 포스트 패스 (Present 전 배리어)
    ThrowIfFailed(frameData.postPass.allocator->Reset());
    ThrowIfFailed(frameData.postPass.cmdList->Reset(frameData.postPass.allocator.Get(), nullptr));
    RecordPostPass(frameData.postPass.cmdList.Get());
    ThrowIfFailed(frameData.postPass.cmdList->Close());

    // 모든 워커가 기록을 마칠 때까지 대기
    doneLatch.wait();

    // 4단계: 실행 순서대로 제출
    std::vector<ID3D12CommandList*> submitList;
    submitList.reserve(workerCount + 2);
    submitList.push_back(frameData.prePass.cmdList.Get());
    for (auto& w : frameData.workers)
    {
        submitList.push_back(w.cmdList.Get());
    }
    submitList.push_back(frameData.postPass.cmdList.Get());

    cmdQueue->ExecuteCommandLists(
        static_cast<UINT>(submitList.size()),
        submitList.data());
}
```

> **참고**: 실전 엔진에서는 매 프레임 `std::jthread`를 생성·소멸하지 않고, 프로그램 시작 시 워커 스레드 풀(Thread Pool)을 미리 만들어 둔 뒤 작업 큐(Task Queue)에 커맨드 기록 작업을 넣는 방식을 사용합니다. 또한 워커가 끝난 뒤에도 `CommandList` 상태는 다음 리스트로 **상속되지 않으므로**, 각 워커 커맨드 리스트의 시작 부분에서 `SetDescriptorHeaps`, `RSSetViewports`, `OMSetRenderTargets` 등을 반드시 다시 호출해야 합니다.

---

## 17.2 메모리 관리의 핵심: D3D12MA(D3D12MemoryAllocator)

### 왜 `CreateCommittedResource`만 쓰면 안 될까요?

지금까지 예제에서는 편의를 위해 `CreateCommittedResource`를 사용해 왔습니다. 하지만 실전 프로젝트에서 수천 개의 메시 버퍼와 텍스처를 모두 `Committed Resource`로 만들면 두 가지 문제가 생깁니다.

1. **드라이버/커널 오버헤드**: 리소스 하나당 GPU 메모리 힙이 별도로 생성되어 할당 속도가 느려집니다.
2. **메모리 낭비(Alignment Padding)**: 기본 리소스는 보통 **64KB(MSAA는 4MB)** 단위로 정렬됩니다. 예를 들어 4KB짜리 작은 상수 버퍼나 텍스처를 `Committed Resource`로 1,000개 만들면 실제 필요한 4MB 대신 **64MB**의 VRAM을 차지하게 됩니다.

이를 해결하는 정석은 큰 `ID3D12Heap` 블록(예: 64MB~256MB)을 미리 확보한 뒤, 그 위에 여러 리소스를 서브 할당(`CreatePlacedResource`)하는 것입니다. 하지만 단편화 방지, 힙 타입 관리, 스레드 안전성까지 직접 구현하는 것은 매우 까다롭습니다. 그래서 현업에서는 AMD가 오픈소스로 제공하는 **D3D12MA(`D3D12MemAlloc.h`)** 라이브러리를 사실상 표준으로 사용합니다.

### D3D12MA 초기화, 할당, 해제

D3D12MA는 `D3D12MemAlloc.h`와 `D3D12MemAlloc.cpp` 두 파일만 프로젝트에 추가하면 바로 사용할 수 있습니다.

```cpp
#include "D3D12MemAlloc.h"
#include <wrl/client.h>

using Microsoft::WRL::ComPtr;

// 1. Allocator 생성 (디바이스당 1개)
ComPtr<D3D12MA::Allocator> allocator;
{
    D3D12MA::ALLOCATOR_DESC allocDesc{};
    allocDesc.pDevice = device.Get();
    allocDesc.pAdapter = adapter.Get(); // IDXGIAdapter*
    ThrowIfFailed(D3D12MA::CreateAllocator(&allocDesc, &allocator));
}

// 2. 버퍼 또는 텍스처 할당 (내부적으로 Placed Resource 서브 할당 수행)
D3D12_RESOURCE_DESC bufDesc{};
bufDesc.Dimension = D3D12_RESOURCE_DIMENSION_BUFFER;
bufDesc.Width = 4096; // 4KB 버퍼도 64KB 낭비 없이 패킹됨
bufDesc.Height = 1;
bufDesc.DepthOrArraySize = 1;
bufDesc.MipLevels = 1;
bufDesc.Format = DXGI_FORMAT_UNKNOWN;
bufDesc.SampleDesc.Count = 1;
bufDesc.Layout = D3D12_TEXTURE_LAYOUT_ROW_MAJOR;

D3D12MA::ALLOCATION_DESC allocationDesc{};
allocationDesc.HeapType = D3D12_HEAP_TYPE_DEFAULT;

ComPtr<D3D12MA::Allocation> allocation;
ComPtr<ID3D12Resource> resource;
ThrowIfFailed(allocator->CreateResource(
    &allocationDesc,
    &bufDesc,
    D3D12_RESOURCE_STATE_COMMON,
    nullptr,
    &allocation,
    IID_PPV_ARGS(&resource)));

// 3. 해제 순서 주의: Resource -> Allocation -> Allocator
// ComPtr을 사용하는 경우 선언의 역순으로 안전하게 Release됩니다.
```

> **참고**: `D3D12MA::Allocator`는 자체적으로 뮤텍스를 관리하므로 여러 스레드에서 동시에 `CreateResource`를 호출해도 안전합니다. 또한 `allocator->CalculateStatistics()`로 현재 GPU 메모리 사용량과 단편화 비율을 실시간으로 모니터링할 수 있습니다.

---

## 17.3 PIX on Windows와 디버깅 워크플로

Direct3D 12에서 디버그 레이어는 잘못된 API 호출이나 배리어 불일치를 빠르게 잡아 주지만, **"왜 화면이 검게 나오는지"**, **"어느 드로우콜이 12ms나 잡아먹는지"** 같은 시각적·성능적 문제는 **PIX on Windows** 같은 GPU 프레임 캡처 도구가 있어야 정확히 진단할 수 있습니다.

### 1. 리소스 이름과 PIX 마커 심기

PIX에서 캡처를 열었을 때 `Resource 0x000001A3F...` 대신 의미 있는 이름이 보이도록 모든 주요 리소스에 이름을 붙이고, 렌더 패스마다 `WinPixEventRuntime`의 마커를 추가하세요.

```cpp
// 리소스·파이프라인 디버그 이름 지정
shadowMapTexture->SetName(L"ShadowMap_2048x2048");
pbrPipelineState->SetName(L"PSO_MainPBR");
frameCmdList->SetName(L"CmdList_MainFrame");

// WinPixEventRuntime (pix3.h) 마커 기록
// 프로젝트 링크 시 WinPixEventRuntime.lib 추가, Release 빌드에서 USE_PIX 매크로로 제어 가능
#include <pix3.h>

PIXBeginEvent(cmdList, PIX_COLOR(64, 180, 255), L"Pass 1: Shadow Map");
RenderShadowMapPass(cmdList);
PIXEndEvent(cmdList);

PIXBeginEvent(cmdList, PIX_COLOR(120, 230, 120), L"Pass 2: Main PBR Scene");
RenderMainScenePass(cmdList);
PIXEndEvent(cmdList);

PIXSetMarker(cmdList, PIX_COLOR(255, 200, 64), L"UI Overlay Start");
```

### 2. PIX GPU 캡처 분석 절차

1. PIX 실행 -> **Launch Process**에서 실행 파일 경로 지정 (또는 **Attach**로 실행 중인 프로세스 연결).
2. **Take GPU Capture** 버튼을 눌러 문제의 프레임을 캡처합니다.
3. **Event List**에서 `Pass 1: Shadow Map`, `Pass 2: Main PBR Scene` 마커를 펼쳐 각 드로우콜을 클릭합니다.
4. **Pipeline** 탭에서 다음 항목을 순서대로 확인합니다.
   - **IA**: 정점/인덱스 버퍼와 토폴로지가 올바르게 바인딩되었는가?
   - **VS / PS**: Constant Buffer(CBV)의 행렬·조명 값이 `NaN`이나 `0`이 아닌가?
   - **OM**: 렌더 타깃(RTV)과 깊이 버퍼(DSV)가 의도한 크기로 바인딩되었는가?
5. 화면이 검게 나온다면 **Pixel History** 기능으로 특정 픽셀을 클릭해 깊이 테스트 실패, 알파 블렌딩, 또는 셰이더 출력 색상을 단계별로 추적합니다.
6. 성능 분석 시에는 **Timing Capture** 탭을 통해 GPU 하드웨어 카운터와 패스별 소요 시간(ms)을 측정합니다.

### 3. GPU 크래시 추적: DRED(Device Removed Extended Data)

`Present()`나 `Map()` 중 갑자기 `DXGI_ERROR_DEVICE_REMOVED`가 발생하면 GPU가 드라이버 타임아웃(TDR)이나 잘못된 메모리 접근으로 리셋된 것입니다. D3D12는 **DRED**를 통해 GPU가 죽기 직전에 어느 커맨드를 실행하고 있었는지 역추적할 수 있게 해 줍니다.

```cpp
// ID3D12Device 생성 전에 DRED 자동 브레드크럼과 페이지 폴트 보고 활성화
ComPtr<ID3D12DeviceRemovedExtendedDataSettings> dredSettings;
if (SUCCEEDED(D3D12GetDebugInterface(IID_PPV_ARGS(&dredSettings))))
{
    dredSettings->SetAutoBreadcrumbsEnablement(D3D12_DRED_ENABLEMENT_FORCED_ON);
    dredSettings->SetPageFaultEnablement(D3D12_DRED_ENABLEMENT_FORCED_ON);
}

// DEVICE_REMOVED 발생 시 원인 조회
void LogDeviceRemovedReason(ID3D12Device* device)
{
    ComPtr<ID3D12DeviceRemovedExtendedData> dred;
    if (SUCCEEDED(device->QueryInterface(IID_PPV_ARGS(&dred))))
    {
        D3D12_DRED_AUTO_BREADCRUMBS_OUTPUT breadcrumbs{};
        if (SUCCEEDED(dred->GetAutoBreadcrumbsOutput(&breadcrumbs)))
        {
            // pHeadAutoBreadcrumbNode를 순회하며 마지막 실행 명령 확인
            for (const auto* node = breadcrumbs.pHeadAutoBreadcrumbNode;
                 node != nullptr; node = node->pNext)
            {
                if (node->pCommandListDebugNameW)
                {
                    OutputDebugStringW(node->pCommandListDebugNameW);
                    OutputDebugStringW(L"\n");
                }
            }
        }
    }
}
```

---

## 요약

- D3D12는 `CommandAllocator`와 `CommandList`가 분리되어 있어 스레드별로 독립적인 쌍(`FrameCount * WorkerCount`)을 할당하면 오버헤드 없이 병렬 커맨드 기록이 가능합니다.
- 워커 커맨드 리스트 사이에는 파이프라인 상태가 상속되지 않으므로 루트 시그니처, 디스크립터 힙, 뷰포트, 렌더 타깃을 각 리스트에서 다시 설정해야 합니다.
- `CreateCommittedResource` 남발은 드라이버 오버헤드와 64KB 정렬 낭비를 초래합니다. **D3D12MA**를 도입하면 `Placed Resource` 서브 할당을 스레드 안전하고 간편하게 처리할 수 있습니다.
- `SetName()`과 `PIXBeginEvent`/`PIXEndEvent` 마커를 습관적으로 심어 두면 PIX GPU 캡처와 Timing Capture에서 시각적 버그와 병목 패스를 몇 초 만에 찾을 수 있습니다.
- `DXGI_ERROR_DEVICE_REMOVED` 오류는 **DRED**의 Auto Breadcrumbs와 Page Fault 정보를 켜 두어 사망 직전의 커맨드를 역추적할 수 있습니다.

---

## 연습문제

1. 트리플 버퍼링(`FrameCount = 3`)을 사용하는 렌더러에서 워커 스레드를 `4`개 운영할 때, 필요한 `ID3D12CommandAllocator`의 최소 개수는 몇 개이며 왜 그런지 설명하세요.
2. `RecordSceneParallel` 예제에서 프리 패스(Pre-pass) 커맨드 리스트가 왜 필요하며, 만약 각 워커 스레드가 동시에 `ClearRenderTargetView`를 호출하면 어떤 문제가 발생하는지 서술하세요.
3. 4KB 크기의 상수 버퍼 500개를 `CreateCommittedResource`로 생성했을 때와 **D3D12MA**를 통해 `DEFAULT`/`UPLOAD` 힙에 서브 할당했을 때의 대략적인 VRAM 사용량 차이를 계산해 보세요.
4. PIX on Windows에서 특정 드로우콜의 결과물이 화면에 전혀 보이지 않을 때 확인해야 할 파이프라인 단계 3가지와 **Pixel History**의 활용 방법을 정리하세요.
5. `D3D12MA::Allocation`과 `ID3D12Resource`를 멤버 변수로 가진 C++ 래퍼 클래스를 설계하고, 왜 소멸 시점에 `ID3D12Resource`가 `D3D12MA::Allocation`보다 먼저 해제되어야 하는지 설명하세요.

---

📖 [◀ 이전: 16장. 컴퓨트 셰이더와 UAV 활용](ch16-컴퓨트셰이더와UAV활용.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: PBR 미니 3D 뷰어 ▶](ch18-실전프로젝트PBR미니3D뷰어.md)
