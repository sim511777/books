# 부록. Direct3D 12 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: PBR 미니 3D 뷰어](ch18-실전프로젝트PBR미니3D뷰어.md) | [목차](00-목차.md)

---

이 부록은 Direct3D 12 코드를 작성하고 디버깅할 때 자주 찾아보는 핵심 COM 인터페이스, 리소스 상태(`D3D12_RESOURCE_STATES`)와 배리어 전환 규칙, 그리고 Vulkan·OpenGL과의 용어 대응표를 한곳에 정리한 빠른 참조(Quick Reference)입니다.

---

## A.1 핵심 COM 인터페이스 요약표

| 분류 | 인터페이스 | 핵심 역할 | 주요 메서드 |
| --- | --- | --- | --- |
| **DXGI** | `IDXGIFactory6` | GPU 어댑터 열거 및 스왑 체인 생성 | `EnumAdapterByGpuPreference`, `CreateSwapChainForHwnd` |
| **DXGI** | `IDXGIAdapter1` | 물리/소프트웨어 GPU 정보 조회 | `GetDesc1` |
| **DXGI** | `IDXGISwapChain4` | 프론트/백 버퍼 관리 및 화면 출력 | `Present`, `ResizeBuffers`, `GetCurrentBackBufferIndex` |
| **디바이스** | `ID3D12Device` | 모든 D3D12 리소스·PSO·뷰의 팩토리 | `CreateCommandQueue`, `CreateCommittedResource`, `CreateGraphicsPipelineState`, `CreateComputePipelineState` |
| **실행 큐** | `ID3D12CommandQueue` | GPU에 커맨드 리스트 제출 및 펜스 동기화 | `ExecuteCommandLists`, `Signal`, `Wait` |
| **커맨드** | `ID3D12CommandAllocator` | 기록된 GPU 명령의 백킹 메모리 소유 | `Reset` |
| **커맨드** | `ID3D12GraphicsCommandList` | 그리기·컴퓨트·복사·배리어 명령 기록 | `Reset`, `Close`, `ResourceBarrier`, `DrawIndexedInstanced`, `Dispatch` |
| **동기화** | `ID3D12Fence` | CPU–GPU 및 큐 간 동기화 카운터 | `GetCompletedValue`, `SetEventOnCompletion`, `Signal` |
| **리소스** | `ID3D12Heap` | GPU 메모리 블록(서브 할당용) | `GetDesc` |
| **리소스** | `ID3D12Resource` | 버퍼(1D) 및 텍스처(1D/2D/3D) 메모리 | `Map`, `Unmap`, `GetGPUVirtualAddress`, `GetDesc` |
| **디스크립터** | `ID3D12DescriptorHeap` | RTV, DSV, CBV/SRV/UAV, Sampler 배열 저장소 | `GetCPUDescriptorHandleForHeapStart`, `GetGPUDescriptorHandleForHeapStart` |
| **파이프라인** | `ID3D12RootSignature` | 셰이더 바인딩 슬롯(CBV/SRV/UAV/Sampler) 레이아웃 | `D3D12SerializeRootSignature` + `CreateRootSignature` |
| **파이프라인** | `ID3D12PipelineState` | 불변(Immutable) 그래픽스/컴퓨트 파이프라인 상태 | `CreateGraphicsPipelineState`, `CreateComputePipelineState` |
| **디버그** | `ID3D12Debug` | API 유효성 검사 디버그 레이어 활성화 | `EnableDebugLayer` |
| **디버그** | `ID3D12DeviceRemovedExtendedData` | GPU 크래시(`DEVICE_REMOVED`) 원인 조회 | `GetAutoBreadcrumbsOutput`, `GetPageFaultAllocationOutput` |

---

## A.2 리소스 상태(`D3D12_RESOURCE_STATES`) 및 배리어 치트시트

### 주요 리소스 상태 플래그

| 상태 플래그 | 접근 유형 | 설명 |
| --- | --- | --- |
| `D3D12_RESOURCE_STATE_COMMON` | 기본 | 생성 직후 또는 큐 전환 시의 기본 상태 (`0`) |
| `D3D12_RESOURCE_STATE_PRESENT` | 읽기 | `SwapChain::Present()` 호출 시 백버퍼 필수 상태 (`COMMON`과 동일 값) |
| `D3D12_RESOURCE_STATE_RENDER_TARGET` | 쓰기 | RTV를 통해 픽셀 셰이더가 출력하는 상태 |
| `D3D12_RESOURCE_STATE_DEPTH_WRITE` | 쓰기 | DSV를 통해 깊이·스텐실 테스트 및 쓰기를 수행하는 상태 |
| `D3D12_RESOURCE_STATE_DEPTH_READ` | 읽기 | 깊이 테스트만 수행하고 쓰기는 비활성화 (다른 읽기 상태와 OR 결합 가능) |
| `D3D12_RESOURCE_STATE_UNORDERED_ACCESS` | 읽기·쓰기 | UAV를 통해 컴퓨트/픽셀 셰이더가 임의 접근하는 상태 |
| `D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE` | 읽기 | 픽셀 셰이더에서 SRV로 샘플링하는 상태 |
| `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE` | 읽기 | VS/CS/GS/HS/DS 등 픽셀 외 단계에서 SRV로 읽는 상태 |
| `D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER` | 읽기 | 버텍스 버퍼(IA) 또는 상수 버퍼(CBV)로 읽는 상태 |
| `D3D12_RESOURCE_STATE_INDEX_BUFFER` | 읽기 | 인덱스 버퍼(IA)로 읽는 상태 |
| `D3D12_RESOURCE_STATE_COPY_DEST` | 쓰기 | `CopyResource`/`CopyBufferRegion`/`CopyTextureRegion`의 대상 |
| `D3D12_RESOURCE_STATE_COPY_SOURCE` | 읽기 | 복사 명령의 원본 |
| `D3D12_RESOURCE_STATE_GENERIC_READ` | 읽기 | `UPLOAD` 힙 리소스의 필수 고정 상태 (여러 읽기 플래그의 OR 조합) |

### 자주 쓰는 배리어 전환 패턴

| 시나리오 | `StateBefore` | `StateAfter` |
| --- | --- | --- |
| 백버퍼 그리기 시작 | `PRESENT` | `RENDER_TARGET` |
| 백버퍼 화면 출력 준비 | `RENDER_TARGET` | `PRESENT` |
| 섀도우 맵 기록 시작 | `PIXEL_SHADER_RESOURCE` | `DEPTH_WRITE` |
| 섀도우 맵 샘플링 전환 | `DEPTH_WRITE` | `PIXEL_SHADER_RESOURCE` |
| 텍스처 업로드 완료 | `COPY_DEST` | `PIXEL_SHADER_RESOURCE` |
| 정점/인덱스 버퍼 업로드 완료 | `COPY_DEST` | `VERTEX_AND_CONSTANT_BUFFER` / `INDEX_BUFFER` |
| 컴퓨트 셰이더 입력 전환 | `RENDER_TARGET` / `COMMON` | `NON_PIXEL_SHADER_RESOURCE` |
| 컴퓨트 셰이더 UAV 출력 전환 | `COMMON` / `NON_PIXEL_SHADER_RESOURCE` | `UNORDERED_ACCESS` |
| 연속된 두 `Dispatch`의 UAV 동기화 | *(전환 아님)* | `D3D12_RESOURCE_BARRIER_TYPE_UAV` 사용 |

> **참고**: `UPLOAD` 힙 리소스는 `GENERIC_READ` 상태로, `READBACK` 힙 리소스는 `COPY_DEST` 상태로 생성되며 이후 상태를 바꿀 수 없습니다. 또한 `ALL_SHADER_RESOURCE`는 `PIXEL_SHADER_RESOURCE | NON_PIXEL_SHADER_RESOURCE`의 조합으로, 픽셀 셰이더와 컴퓨트 셰이더가 동시에 읽는 텍스처에 유용합니다.

---

## A.3 Direct3D 12 vs Vulkan vs OpenGL 용어 대응표

| 개념 | Direct3D 12 | Vulkan | OpenGL 4.6 |
| --- | --- | --- | --- |
| **API 인스턴스/팩토리** | `IDXGIFactory6` | `VkInstance` | *(컨텍스트 암묵적)* |
| **물리 GPU** | `IDXGIAdapter1` | `VkPhysicalDevice` | *(드라이버 선택)* |
| **논리 디바이스** | `ID3D12Device` | `VkDevice` | OpenGL Context |
| **명령 제출 큐** | `ID3D12CommandQueue` | `VkQueue` | *(단일 즉시 컨텍스트)* |
| **명령 메모리 풀** | `ID3D12CommandAllocator` | `VkCommandPool` | *(드라이버 내부)* |
| **명령 버퍼/리스트** | `ID3D12GraphicsCommandList` | `VkCommandBuffer` | *(즉시 모드 호출)* |
| **스왑 체인** | `IDXGISwapChain4` | `VkSwapchainKHR` | Default Framebuffer |
| **파이프라인 상태 객체** | `ID3D12PipelineState` (PSO) | `VkPipeline` | Shader Program + 전역 상태 |
| **셰이더 바인딩 레이아웃** | `ID3D12RootSignature` | `VkPipelineLayout` + `VkDescriptorSetLayout` | Program Interface / Binding Point |
| **디스크립터 저장소** | `ID3D12DescriptorHeap` | `VkDescriptorPool` / `VkDescriptorSet` | *(바인딩 슬롯 테이블)* |
| **GPU 메모리 블록** | `ID3D12Heap` | `VkDeviceMemory` | *(드라이버 내부)* |
| **리소스(버퍼/이미지)** | `ID3D12Resource` | `VkBuffer` / `VkImage` | `GLuint` (VBO/Texture) |
| **리소스 상태 전환** | `ResourceBarrier` (`Transition`) | `vkCmdPipelineBarrier` (Image/Buffer Memory Barrier) | `glMemoryBarrier` (대부분 암묵적) |
| **CPU–GPU 동기화** | `ID3D12Fence` | `VkFence` / `VkSemaphore` (Timeline) | `glFenceSync` |
| **셰이더 언어 / 바이트코드** | HLSL / DXIL (DXC) | GLSL·HLSL / SPIR-V | GLSL / 드라이버 컴파일 |
| **대표 디버거/프로파일러** | PIX on Windows | RenderDoc / Nsight Graphics | RenderDoc |

---

## A.4 자주 발생하는 `HRESULT` 오류와 디버깅 체크리스트

| 오류 코드 | 대표 원인 | 해결 체크리스트 |
| --- | --- | --- |
| `E_INVALIDARG` | 구조체 필드 오기입, `Size`/정렬 불일치, 호환되지 않는 포맷 | Visual Studio 출력 창의 **D3D12 Debug Layer** 메시지 원문 확인 |
| `E_OUTOFMEMORY` | VRAM 고갈 또는 리소스 생성 파라미터 과대(예: `Width = 0`) | 창 최소화 시 `ResizeBuffers` 호출 방지, `D3D12MA` 통계 확인 |
| `DXGI_ERROR_DEVICE_REMOVED` | 셰이더 무한 루프(TDR), 해제된 리소스 참조, 잘못된 GPU 주소 | `device->GetDeviceRemovedReason()` 및 **DRED** 활성화(17장 참고) |
| `DXGI_ERROR_DEVICE_HUNG` | GPU가 제한 시간 내 명령을 끝내지 못함 | 컴퓨트 `GroupMemoryBarrierWithGroupSync()` 이전 `return` 여부 확인 |
| `DXGI_ERROR_WAS_STILL_DRAWING` | 이전 프레임 GPU 작업 미완료 상태에서의 동기 호출 | 펜스 대기 또는 `Present` 플래그 점검 |

---

## A.5 HLSL Shader Model 6.x 자주 쓰는 리소스·시스템 값

| HLSL 선언 | 대응 D3D12 뷰 | 용도 |
| --- | --- | --- |
| `cbuffer Name : register(b0)` | CBV | 256바이트 정렬 상수 데이터 (읽기 전용) |
| `Texture2D<float4> : register(t0)` | SRV | 2D 텍스처 샘플링 (읽기 전용) |
| `StructuredBuffer<T> : register(t1)` | SRV | 구조체 배열 버퍼 (읽기 전용) |
| `RWTexture2D<float4> : register(u0)` | UAV | 컴퓨트 셰이더 2D 이미지 읽기·쓰기 |
| `RWStructuredBuffer<T> : register(u1)` | UAV | GPU 파티클·버퍼 읽기·쓰기 |
| `SamplerState : register(s0)` | Sampler | 선형/이방성 텍스처 샘플링 |
| `SamplerComparisonState : register(s1)` | Sampler | 섀도우 맵 PCF 하드웨어 깊이 비교 샘플링 |

| 시스템 값 | 단계 | 의미 |
| --- | --- | --- |
| `SV_VertexID` | VS | 현재 정점의 인덱스 (풀스크린 삼각형 생성 시 활용) |
| `SV_InstanceID` | VS | 인스턴싱 드로우의 인스턴스 번호 |
| `SV_POSITION` | VS→PS | 클립 공간 출력 위치(VS) / 화면 픽셀 좌표(PS) |
| `SV_TARGET` | PS | 픽셀 셰이더 렌더 타깃(RTV) 출력 색상 |
| `SV_DispatchThreadID` | CS | 전체 디스패치 격자 내 전역 3D 스레드 ID |
| `SV_GroupThreadID` | CS | 스레드 그룹 내 로컬 3D 스레드 ID |
| `SV_GroupID` | CS | 디스패치 격자 내 스레드 그룹 ID |
| `SV_GroupIndex` | CS | 그룹 내 평탄화 1D 스레드 인덱스 |

---

## A.6 메모리 힙 타입 및 자주 쓰는 `DXGI_FORMAT` 요약

### D3D12 기본 메모리 힙(`D3D12_HEAP_TYPE`)

| 힙 타입 | CPU 접근 | GPU 대역폭 | 필수 초기 상태 | 주 용도 |
| --- | --- | --- | --- | --- |
| `DEFAULT` | 불가 | 최고 | 용도별 자유 지정 | 정적 메시, 텍스처, 렌더 타깃, 깊이 버퍼, UAV |
| `UPLOAD` | 쓰기 전용 (`Map`) | 보통 (PCIe) | `GENERIC_READ` 고정 | 매 프레임 갱신 상수 버퍼, 스테이징 업로드 버퍼 |
| `READBACK` | 읽기 전용 (`Map`) | 보통 (PCIe) | `COPY_DEST` 고정 | 스크린샷 저장, GPU 연산 결과 CPU 회수 |
| `CUSTOM` | 직접 설정 | 플랫폼 의존 | 용도별 자유 지정 | 통합 메모리(UMA) 최적화, 고급 메모리 제어 |

### 자주 쓰는 `DXGI_FORMAT` 치트시트

| 포맷 | 채널/비트 | 주요 용도 |
| --- | --- | --- |
| `DXGI_FORMAT_R8G8B8A8_UNORM` | RGBA 32-bit | 일반 텍스처, 노멀 맵, 선형 백버퍼 |
| `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB` | RGBA 32-bit (sRGB) | Albedo(색상) 텍스처, 감마 자동 인코딩 백버퍼 |
| `DXGI_FORMAT_R16G16B16A16_FLOAT` | RGBA 64-bit Float | HDR 오프스크린 렌더 타깃, Bloom 버퍼 |
| `DXGI_FORMAT_R32G32B32_FLOAT` | RGB 96-bit Float | 정점 위치/법선 입력 레이아웃 |
| `DXGI_FORMAT_R32G32_FLOAT` | RG 64-bit Float | 정점 UV 좌표 입력 레이아웃 |
| `DXGI_FORMAT_D32_FLOAT` | D 32-bit Float | 고정밀 깊이 버퍼, 섀도우 맵 DSV |
| `DXGI_FORMAT_R32_TYPELESS` | 32-bit Typeless | 섀도우 맵 리소스(DSV=`D32_FLOAT`, SRV=`R32_FLOAT` 겸용) |
| `DXGI_FORMAT_D24_UNORM_S8_UINT` | D24 + S8 | 표준 깊이+스텐실 버퍼 |
| `DXGI_FORMAT_R32_UINT` / `R16_UINT` | 32 / 16-bit Uint | 인덱스 버퍼(IBV) 포맷 |
| `DXGI_FORMAT_UNKNOWN` | 없음 | 버퍼 리소스(`StructuredBuffer` 포함) 생성 시 |

---

## A.7 루트 시그니처 파라미터와 정렬 규칙

| 파라미터 유형 | 최대 크기 / 비용 | 적합한 데이터 |
| --- | --- | --- |
| **Root 32-bit Constants** | 1 DWORD/값 (가장 빠름) | 드로우콜별 행렬 인덱스, 패스 플래그, 소량 스칼라 |
| **Root Descriptor (CBV/SRV/UAV)** | 2 DWORDs (1회 간접 참조) | 프레임별 `SceneCB`, 오브젝트별 `ObjectCB` |
| **Descriptor Table** | 1 DWORD (2회 간접 참조) | 재질 텍스처 묶음, 수백~수천 개 SRV/UAV 배열 |
| **Static Sampler** | 0 DWORD (루트 슬롯 미소모) | 선형 래핑, 이방성 필터링, 섀도우 PCF 비교 샘플러 |

> **참고**: 루트 시그니처 전체 크기는 최대 **64 DWORDs(256바이트)**입니다. 자주 바뀌는 소량 데이터일수록 앞쪽 슬롯에 배치해 캐시 효율을 높이세요.

### 자주 쓰는 C++20 정렬 및 오류 체크 유틸리티

```cpp
#pragma once
#include <d3d12.h>
#include <cstdint>
#include <stdexcept>
#include <string>

inline void ThrowIfFailed(HRESULT hr)
{
    if (FAILED(hr))
    {
        throw std::runtime_error("Direct3D 12 HRESULT 실패: 0x" +
            std::to_string(static_cast<unsigned long>(hr)));
    }
}

// 상수 버퍼 256바이트 정렬 등 2의 거듭제곱 배수 올림 계산
constexpr uint64_t AlignUp(uint64_t value, uint64_t alignment)
{
    return (value + (alignment - 1)) & ~(alignment - 1);
}

// 예: sizeof(SceneConstants)를 256바이트 배수로 올림
constexpr uint64_t kAlignedCBSize = AlignUp(192, D3D12_CONSTANT_BUFFER_DATA_PLACEMENT_ALIGNMENT);
```

### 디버그 빌드 핵심 체크리스트

1. 디바이스 생성 전에 `ID3D12Debug::EnableDebugLayer()`를 활성화하고 Visual Studio **출력(Output)** 창을 확인합니다.
2. 모든 주요 `ID3D12Resource`, `ID3D12PipelineState`, `ID3D12GraphicsCommandList`에 `SetName(L"...")`을 호출합니다.
3. 창 크기 변경(`ResizeBuffers`) 및 프로그램 종료 시 반드시 `WaitForGpu()`로 GPU 작업 완료를 대기합니다.
4. `DXGI_ERROR_DEVICE_REMOVED` 발생 시 **DRED**와 **PIX on Windows** GPU 캡처로 직전 커맨드를 추적합니다.
5. `UPLOAD` 힙 상수 버퍼는 `AlignUp(size, 256)` 크기로 할당하고, CPU–GPU 구조체 패딩이 일치하는지 `static_assert`로 검증합니다.

---

📖 [◀ 이전: 18장. 실전 프로젝트: PBR 미니 3D 뷰어](ch18-실전프로젝트PBR미니3D뷰어.md) | [목차](00-목차.md)
