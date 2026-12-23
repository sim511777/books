# 16장. 컴퓨트 셰이더와 UAV 활용

📖 [◀ 이전: 15장. 메시 로딩과 씬 그래프 구조](ch15-메시로딩과씬그래프구조.md) | [목차](00-목차.md) | [다음: 17장. 멀티스레드 커맨드 기록, D3D12MA와 PIX 디버깅 ▶](ch17-멀티스레드기록과PIX디버깅.md)

---

지금까지 살펴본 그래픽스 파이프라인은 정점 셰이더에서 픽셀 셰이더로 이어지는 정해진 흐름을 따라 3D 삼각형을 화면에 그려 왔습니다. 하지만 현대 GPU의 진정한 강점은 삼각형을 래스터화하는 일에만 머물지 않습니다. 이미지 블러나 톤 매핑 같은 화면 후처리, 수만 개 파티클의 물리 갱신, 컬링(Frustum/Occlusion Culling), 스키닝 애니메이션 계산 등 **일반적인 병렬 연산(GPGPU)**에서도 GPU는 CPU를 압도합니다.

Direct3D 12에서 이러한 범용 병렬 연산을 수행하는 핵심 도구가 바로 **컴퓨트 셰이더(Compute Shader)**와 **UAV(Unordered Access View)**입니다. 이 장에서는 컴퓨트 파이프라인의 실행 모델과 스레드 그룹 구조를 이해하고, 이미지 가우시안 블러 필터와 GPU 파티클 시뮬레이션을 HLSL SM 6.x 및 C++20으로 직접 구현합니다.

---

## 16.1 컴퓨트 파이프라인과 실행 모델

컴퓨트 파이프라인은 그래픽스 파이프라인과 달리 입력 어셈블러(IA), 래스터라이저(RS), 출력 병합기(OM) 같은 고정 기능 단계를 전혀 거치지 않습니다. 오직 하나의 **컴퓨트 셰이더(CS)** 단계만 존재하며, 개발자가 지정한 3차원 격자 크기에 맞춰 수천~수백만 개의 스레드를 병렬로 실행합니다.

| 구분 | 그래픽스 파이프라인 | 컴퓨트 파이프라인 |
| --- | --- | --- |
| PSO 생성 메서드 | `CreateGraphicsPipelineState` | `CreateComputePipelineState` |
| 루트 시그니처 바인딩 | `SetGraphicsRootSignature` | `SetComputeRootSignature` |
| 실행 명령 | `DrawInstanced` / `DrawIndexedInstanced` | `Dispatch(X, Y, Z)` |
| 출력 대상 | RTV, DSV (정해진 픽셀 좌표) | UAV (임의의 버퍼/텍스처 좌표에 읽기·쓰기) |
| 고정 기능 단계 | IA, RS, OM 등 다수 포함 | 없음 (순수 셰이더 실행) |

### 스레드, 스레드 그룹, 디스패치

컴퓨트 셰이더는 계층적인 3차원 격자 구조로 실행됩니다.

```text
Dispatch(GroupCountX, GroupCountY, GroupCountZ)
  └── Thread Group (그룹 ID: SV_GroupID)
        └── [numthreads(ThreadX, ThreadY, ThreadZ)]
              └── 개별 스레드 (SV_GroupThreadID, SV_DispatchThreadID, SV_GroupIndex)
```

HLSL 셰이더 상단의 `[numthreads(x, y, z)]` 특성은 **하나의 스레드 그룹 안에 몇 개의 스레드를 배치할지** 컴파일 시점에 선언합니다. C++에서 호출하는 `commandList->Dispatch(gx, gy, gz)`는 **스레드 그룹을 몇 개 실행할지** 지정합니다. 따라서 전체 실행 스레드 수는 다음과 같습니다.

- X축 총 스레드 수 = `gx * x`
- Y축 총 스레드 수 = `gy * y`
- Z축 총 스레드 수 = `gz * z`

개별 스레드가 자신이 처리할 데이터를 찾을 수 있도록 HLSL은 네 가지 시스템 값을 제공합니다.

| 시스템 값 | 타입 | 의미 |
| --- | --- | --- |
| `SV_GroupID` | `uint3` | 현재 스레드가 속한 스레드 그룹의 3D 인덱스 (`0` ~ `Dispatch - 1`) |
| `SV_GroupThreadID` | `uint3` | 그룹 내부에서의 3D 스레드 인덱스 (`0` ~ `numthreads - 1`) |
| `SV_DispatchThreadID` | `uint3` | 전체 디스패치 공간에서의 전역 3D 스레드 인덱스 (`GroupID * numthreads + GroupThreadID`) |
| `SV_GroupIndex` | `uint` | 그룹 내부 스레드를 1차원으로 펼친 평탄화 인덱스 (`z*X*Y + y*X + x`) |

> **참고**: GPU는 스레드를 단일 단위가 아니라 **워프(Warp, NVIDIA 32스레드)** 또는 **웨이브프론트(Wavefront, AMD 32/64스레드)** 단위로 묶어 실행합니다. 따라서 `[numthreads(x, y, z)]`의 곱(`x * y * z`)은 보통 **64의 배수**(예: `64`, `128`, `256`)로 설정해야 실행 유닛(ALU)의 유휴 낭비를 줄일 수 있습니다. 2D 이미지 처리는 `[numthreads(8, 8, 1)]`이나 `[numthreads(16, 16, 1)]`, 1D 버퍼 처리는 `[numthreads(64, 1, 1)]` 또는 `[numthreads(256, 1, 1)]`이 흔히 쓰이는 관용구입니다.

---

## 16.2 UAV와 컴퓨트 PSO 생성

### UAV(Unordered Access View)란?

SRV(Shader Resource View)는 셰이더에서 **읽기 전용**으로 리소스에 접근합니다. 반면 **UAV(Unordered Access View)**는 여러 스레드가 동시에 **임의의 위치에 읽고 쓰기**를 할 수 있는 뷰입니다. 스레드 실행 순서가 보장되지 않으므로 "Unordered"라는 이름이 붙었습니다.

UAV로 사용할 리소스는 생성 시 반드시 다음 두 조건을 만족해야 합니다.

1. `D3D12_RESOURCE_DESC::Flags`에 `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` 플래그를 포함합니다.
2. 리소스가 `D3D12_HEAP_TYPE_DEFAULT` 힙에 있어야 합니다 (`UPLOAD`/`READBACK` 힙 리소스는 UAV로 사용할 수 없습니다).
3. 컴퓨트 셰이더가 쓰기 작업을 수행하기 전에 리소스 상태를 `D3D12_RESOURCE_STATE_UNORDERED_ACCESS`로 전환해야 합니다.

다음은 컴퓨트 출력용 `RWTexture2D` 텍스처와 UAV를 생성하는 C++20 예제입니다.

```cpp
#include <d3d12.h>
#include <wrl/client.h>

using Microsoft::WRL::ComPtr;

ComPtr<ID3D12Resource> CreateUavTexture2D(
    ID3D12Device* device,
    UINT width,
    UINT height,
    DXGI_FORMAT format,
    D3D12_CPU_DESCRIPTOR_HANDLE uavCpuHandle,
    D3D12_CPU_DESCRIPTOR_HANDLE srvCpuHandle)
{
    D3D12_RESOURCE_DESC desc{};
    desc.Dimension = D3D12_RESOURCE_DIMENSION_TEXTURE2D;
    desc.Width = width;
    desc.Height = height;
    desc.DepthOrArraySize = 1;
    desc.MipLevels = 1;
    desc.Format = format;
    desc.SampleDesc.Count = 1;
    desc.Layout = D3D12_TEXTURE_LAYOUT_UNKNOWN;
    // UAV 허용 플래그 필수 (RTV와 함께 사용하려면 ALLOW_RENDER_TARGET 추가)
    desc.Flags = D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS;

    D3D12_HEAP_PROPERTIES heapProps{};
    heapProps.Type = D3D12_HEAP_TYPE_DEFAULT;

    ComPtr<ID3D12Resource> texture;
    ThrowIfFailed(device->CreateCommittedResource(
        &heapProps,
        D3D12_HEAP_FLAG_NONE,
        &desc,
        D3D12_RESOURCE_STATE_COMMON,
        nullptr,
        IID_PPV_ARGS(&texture)));

    // UAV 생성 (HLSL의 RWTexture2D<float4>와 대응)
    D3D12_UNORDERED_ACCESS_VIEW_DESC uavDesc{};
    uavDesc.Format = format;
    uavDesc.ViewDimension = D3D12_UAV_DIMENSION_TEXTURE2D;
    uavDesc.Texture2D.MipSlice = 0;
    device->CreateUnorderedAccessView(texture.Get(), nullptr, &uavDesc, uavCpuHandle);

    // 같은 텍스처를 이후 픽셀 셰이더에서 읽기 위한 SRV 생성
    D3D12_SHADER_RESOURCE_VIEW_DESC srvDesc{};
    srvDesc.Format = format;
    srvDesc.ViewDimension = D3D12_SRV_DIMENSION_TEXTURE2D;
    srvDesc.Shader4ComponentMapping = D3D12_DEFAULT_SHADER_4_COMPONENT_MAPPING;
    srvDesc.Texture2D.MipLevels = 1;
    device->CreateShaderResourceView(texture.Get(), &srvDesc, srvCpuHandle);

    return texture;
}
```

### UAV 배리어의 역할

일반적인 리소스 배리어(`Transition`)는 리소스 상태가 바뀔 때(예: `SRV` -> `UAV`) 사용합니다. 그런데 **같은 `UNORDERED_ACCESS` 상태에서 연속된 두 `Dispatch`가 동일한 UAV에 쓰기·읽기를 수행**할 때는 상태 전환이 일어나지 않습니다. 이때 GPU가 앞선 `Dispatch`의 쓰기를 마치기 전에 다음 `Dispatch`가 읽기를 시작하면 경쟁 상태(Race Condition)가 발생합니다.

이를 방지하는 것이 `D3D12_RESOURCE_BARRIER_TYPE_UAV` 배리어입니다.

```cpp
D3D12_RESOURCE_BARRIER uavBarrier{};
uavBarrier.Type = D3D12_RESOURCE_BARRIER_TYPE_UAV;
uavBarrier.UAV.pResource = blurTempTexture.Get(); // nullptr이면 모든 UAV 동기화
commandList->ResourceBarrier(1, &uavBarrier);
```

### 컴퓨트 루트 시그니처와 PSO 생성

컴퓨트 파이프라인의 루트 시그니처는 그래픽스 파이프라인과 동일한 `ID3D12RootSignature` 인터페이스를 사용합니다. 다만 컴퓨트 전용 PSO는 `D3D12_COMPUTE_PIPELINE_STATE_DESC` 구조체로 훨씬 간결하게 생성합니다.

```cpp
ComPtr<ID3D12PipelineState> CreateComputePso(
    ID3D12Device* device,
    ID3D12RootSignature* rootSignature,
    IDxcBlob* csBlob)
{
    D3D12_COMPUTE_PIPELINE_STATE_DESC psoDesc{};
    psoDesc.pRootSignature = rootSignature;
    psoDesc.CS = {
        csBlob->GetBufferPointer(),
        csBlob->GetBufferSize()
    };
    psoDesc.Flags = D3D12_PIPELINE_STATE_FLAG_NONE;

    ComPtr<ID3D12PipelineState> pso;
    ThrowIfFailed(device->CreateComputePipelineState(&psoDesc, IID_PPV_ARGS(&pso)));
    return pso;
}
```

> **주의**: 루트 시그니처를 만들 때 `D3D12_ROOT_SIGNATURE_FLAG_ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT` 같은 그래픽스 전용 플래그를 켜지 않는 것이 좋습니다. 컴퓨트 셰이더만 사용하는 루트 시그니처에는 `D3D12_ROOT_SIGNATURE_FLAG_NONE`이 적합합니다.

---

## 16.3 실전 예제 1: 공유 메모리를 활용한 가우시안 블러

이미지 후처리에서 2D 가우시안 블러는 가로 패스(Horizontal)와 세로 패스(Vertical)로 분리(Separable Filter)해 계산 비용을 크게 줄입니다. 이때 각 스레드가 매번 전역 텍스처(VRAM)에서 주변 픽셀을 읽으면 대역폭 낭비가 심합니다. 스레드 그룹 내부의 초고속 온칩 메모리인 `groupshared` 캐시를 사용하면 전역 메모리 읽기를 획기적으로 줄일 수 있습니다.

### HLSL SM 6.x 가로 블러 컴퓨트 셰이더

```hlsl
// GaussianBlurCS.hlsl
cbuffer BlurConstants : register(b0)
{
    uint gWidth;
    uint gHeight;
    int  gBlurRadius; // 예: 4
    uint gPadding;
};

Texture2D<float4>   gInput  : register(t0);
RWTexture2D<float4> gOutput : register(u0);

static const int kGroupSize = 256;
static const int kMaxRadius = 5;
static const int kCacheSize = kGroupSize + 2 * kMaxRadius;

// 스레드 그룹 전체가 공유하는 고속 온칩 메모리
groupshared float4 gCache[kCacheSize];

static const float kWeights[11] =
{
    0.05f, 0.05f, 0.10f, 0.10f, 0.10f,
    0.20f,
    0.10f, 0.10f, 0.10f, 0.05f, 0.05f
};

[numthreads(kGroupSize, 1, 1)]
void HorzBlurCS(uint3 groupThreadID : SV_GroupThreadID,
                uint3 dispatchThreadID : SV_DispatchThreadID)
{
    const int radius = min(gBlurRadius, kMaxRadius);
    const int2 maxCoord = int2(int(gWidth) - 1, int(gHeight) - 1);

    // 1단계: 경계 바깥의 왼쪽·오른쪽 에이프런(Apron) 픽셀을 앞·뒤 스레드가 추가 로드
    if (groupThreadID.x < uint(radius))
    {
        int leftX = max(int(dispatchThreadID.x) - radius, 0);
        gCache[groupThreadID.x] = gInput[int2(leftX, dispatchThreadID.y)];
    }
    if (groupThreadID.x >= uint(kGroupSize - radius))
    {
        int rightX = min(int(dispatchThreadID.x) + radius, maxCoord.x);
        gCache[groupThreadID.x + 2 * radius] = gInput[int2(rightX, dispatchThreadID.y)];
    }

    // 2단계: 자신의 중심 픽셀 로드 (이미지 경계 클램핑)
    int2 clampedCoord = clamp(int2(dispatchThreadID.xy), int2(0, 0), maxCoord);
    gCache[groupThreadID.x + radius] = gInput[clampedCoord];

    // 3단계: 그룹 내 모든 스레드가 캐시 채우기를 마칠 때까지 동기화
    GroupMemoryBarrierWithGroupSync();

    // 화면 밖 스레드는 쓰기 생략 (단, 위의 배리어 이전에는 return하면 안 됨!)
    if (dispatchThreadID.x >= gWidth || dispatchThreadID.y >= gHeight)
    {
        return;
    }

    // 4단계: 공유 메모리에서 가중치 합산
    float4 blurColor = float4(0.0f, 0.0f, 0.0f, 0.0f);
    for (int i = -radius; i <= radius; ++i)
    {
        int cacheIndex = int(groupThreadID.x) + radius + i;
        blurColor += kWeights[i + kMaxRadius] * gCache[cacheIndex];
    }

    gOutput[dispatchThreadID.xy] = blurColor;
}
```

> **경고**: `GroupMemoryBarrierWithGroupSync()` 이전에 조건부 `return`을 넣으면 일부 스레드만 배리어에 도달하지 못해 **GPU 데드락(TDR 발생)**을 일으킬 수 있습니다. 위 예제처럼 모든 스레드가 배리어를 통과한 **이후**에 경계 밖 스레드를 반환해야 합니다.

### C++ 디스패치 호출

가로 블러를 실행할 때 스레드 그룹 수는 올림 나눗셈(`(width + 255) / 256`)으로 계산합니다.

```cpp
void DispatchHorzBlur(
    ID3D12GraphicsCommandList* cmdList,
    ID3D12RootSignature* computeRootSig,
    ID3D12PipelineState* horzBlurPso,
    ID3D12Resource* inputTex,
    ID3D12Resource* outputTex,
    D3D12_GPU_DESCRIPTOR_HANDLE inputSrvGpu,
    D3D12_GPU_DESCRIPTOR_HANDLE outputUavGpu,
    UINT width,
    UINT height)
{
    // 입력은 SRV 상태, 출력은 UAV 상태로 전환
    D3D12_RESOURCE_BARRIER barriers[2]{};
    barriers[0].Type = D3D12_RESOURCE_BARRIER_TYPE_TRANSITION;
    barriers[0].Transition = {
        inputTex, D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES,
        D3D12_RESOURCE_STATE_RENDER_TARGET,
        D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE
    };
    barriers[1].Type = D3D12_RESOURCE_BARRIER_TYPE_TRANSITION;
    barriers[1].Transition = {
        outputTex, D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES,
        D3D12_RESOURCE_STATE_COMMON,
        D3D12_RESOURCE_STATE_UNORDERED_ACCESS
    };
    cmdList->ResourceBarrier(2, barriers);

    cmdList->SetComputeRootSignature(computeRootSig);
    cmdList->SetPipelineState(horzBlurPso);

    struct BlurConstants { UINT w, h; int radius; UINT pad; } constants{ width, height, 4, 0 };
    cmdList->SetComputeRoot32BitConstants(0, 4, &constants, 0);
    cmdList->SetComputeRootDescriptorTable(1, inputSrvGpu);
    cmdList->SetComputeRootDescriptorTable(2, outputUavGpu);

    UINT groupsX = (width + 255) / 256;
    UINT groupsY = height;
    cmdList->Dispatch(groupsX, groupsY, 1);

    // 다음 세로 블러 패스를 위해 UAV 쓰기 완료 대기
    D3D12_RESOURCE_BARRIER uavBarrier{};
    uavBarrier.Type = D3D12_RESOURCE_BARRIER_TYPE_UAV;
    uavBarrier.UAV.pResource = outputTex;
    cmdList->ResourceBarrier(1, &uavBarrier);
}
```

이때 `inputTex`의 전환 대상 상태가 `PIXEL_SHADER_RESOURCE`가 아니라 `NON_PIXEL_SHADER_RESOURCE`라는 점에 주의하세요. 컴퓨트 셰이더에서 SRV를 읽을 때는 `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`가 정확한 상태입니다.

---

## 16.4 실전 예제 2: GPU 파티클 시뮬레이션

컴퓨트 셰이더는 텍스처뿐만 아니라 `RWStructuredBuffer`를 사용해 수만 개 이상의 파티클 상태를 GPU 내부에서 직접 갱신하는 데도 탁월합니다. CPU와 GPU 사이에서 매 프레임 버텍스 버퍼를 복사할 필요가 없기 때문입니다.

### 파티클 구조체와 HLSL 갱신 셰이더

CPU와 GPU에서 동일한 메모리 레이아웃을 유지하려면 `float3` 뒤의 4바이트 패딩을 맞춰 **16바이트 배수**로 정렬하는 습관이 중요합니다.

```hlsl
// ParticleUpdateCS.hlsl
struct Particle
{
    float3 position;
    float  age;
    float3 velocity;
    float  lifetime;
};

cbuffer SimConstants : register(b0)
{
    float gDeltaTime;
    float gGravity;
    uint  gParticleCount;
    float gTime;
};

RWStructuredBuffer<Particle> gParticles : register(u0);

float Hash(uint n)
{
    n = (n << 13U) ^ n;
    n = n * (n * n * 15731U + 789221U) + 1376312589U;
    return float(n & 0x7fffffffU) / float(0x7fffffffU);
}

[numthreads(64, 1, 1)]
void UpdateParticlesCS(uint3 dispatchThreadID : SV_DispatchThreadID)
{
    uint idx = dispatchThreadID.x;
    if (idx >= gParticleCount)
    {
        return;
    }

    Particle p = gParticles[idx];
    p.age += gDeltaTime;

    if (p.age >= p.lifetime)
    {
        // 수명이 다한 파티클을 원점 근처에서 재스폰
        float angle = Hash(idx + uint(gTime * 1000.0f)) * 6.2831853f;
        float speed = 2.0f + Hash(idx * 3U + 17U) * 3.0f;

        p.position = float3(0.0f, 0.2f, 0.0f);
        p.velocity = float3(cos(angle) * speed * 0.4f, speed, sin(angle) * speed * 0.4f);
        p.age = 0.0f;
        p.lifetime = 1.5f + Hash(idx * 7U + 31U) * 2.0f;
    }
    else
    {
        // 오일러 적분(Euler Integration)
        p.velocity.y += gGravity * gDeltaTime;
        p.position += p.velocity * gDeltaTime;
    }

    gParticles[idx] = p;
}
```

### 버퍼 생성과 그래픽스 패스 연계

파티클 버퍼는 `DEFAULT` 힙에 `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`로 만들고, 매 프레임 다음 순서로 처리합니다.

1. `VERTEX_AND_CONSTANT_BUFFER` (또는 `NON_PIXEL_SHADER_RESOURCE`) -> `UNORDERED_ACCESS` 배리어 전환
2. `UpdateParticlesCS` 실행 (`Dispatch((particleCount + 63) / 64, 1, 1)`)
3. `UNORDERED_ACCESS` -> `NON_PIXEL_SHADER_RESOURCE` (또는 버텍스 셰이더 SRV로 읽을 경우 `NON_PIXEL_SHADER_RESOURCE`) 배리어 전환
4. 그래픽스 파이프라인에서 정점 셰이더가 `StructuredBuffer<Particle>`을 읽어 빌보드(Billboard) 쿼드로 인스턴싱 렌더링

```cpp
// 버퍼 UAV 생성 시 StructureByteStride 지정
D3D12_UNORDERED_ACCESS_VIEW_DESC uavDesc{};
uavDesc.Format = DXGI_FORMAT_UNKNOWN; // StructuredBuffer는 항상 UNKNOWN
uavDesc.ViewDimension = D3D12_UAV_DIMENSION_BUFFER;
uavDesc.Buffer.FirstElement = 0;
uavDesc.Buffer.NumElements = particleCount;
uavDesc.Buffer.StructureByteStride = sizeof(Particle); // 32바이트
device->CreateUnorderedAccessView(particleBuffer.Get(), nullptr, &uavDesc, uavCpuHandle);
```

> **참고**: 더 발전된 GPU 파티클 시스템에서는 **비동기 컴퓨트 큐(`D3D12_COMMAND_LIST_TYPE_COMPUTE`)**를 별도로 생성해 그래픽스 패스(예: 그림자 맵)가 래스터화되는 동안 GPU의 남는 연산 유닛에서 파티클이나 블러를 동시에 실행할 수 있습니다. 두 큐 사이의 동기화는 4장에서 배운 `ID3D12Fence`로 `Signal`/`Wait`를 주고받아 처리합니다.

---

## 요약

- 컴퓨트 파이프라인은 고정 기능 단계 없이 `[numthreads(x, y, z)]`와 `Dispatch(gx, gy, gz)`로 지정된 3차원 스레드 격자를 병렬 실행합니다.
- `numthreads`의 총 스레드 수는 워프/웨이브 효율을 위해 보통 64의 배수(64, 128, 256 등)로 설정합니다.
- UAV는 `DEFAULT` 힙 리소스에 `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` 플래그를 주어 생성하며, 컴퓨트 쓰기 시 `D3D12_RESOURCE_STATE_UNORDERED_ACCESS` 상태가 필요합니다.
- 동일한 UAV에 연속으로 쓰기·읽기를 수행하는 패스 사이에는 `D3D12_RESOURCE_BARRIER_TYPE_UAV` 배리어를 배치해 경쟁 상태를 방지합니다.
- `groupshared` 공유 메모리와 `GroupMemoryBarrierWithGroupSync()`를 활용하면 이미지 블러 같은 필터의 전역 메모리 대역폭을 크게 줄일 수 있습니다.
- `RWStructuredBuffer` 기반 GPU 파티클 시스템은 CPU–GPU 데이터 복사 없이 수만 개 이상의 입자를 효율적으로 시뮬레이션합니다.

---

## 연습문제

1. `[numthreads(8, 8, 1)]`로 선언된 2D 컴퓨트 셰이더로 `1920x1080` 이미지를 처리하려면 `Dispatch(gx, gy, gz)`의 인수를 얼마로 전달해야 할까요? 경계 밖 스레드를 셰이더에서 어떻게 처리해야 하는지도 설명하세요.
2. `HorzBlurCS`에서 `GroupMemoryBarrierWithGroupSync()` **이전**에 `if (dispatchThreadID.x >= gWidth) return;`을 작성하면 어떤 문제가 발생할 수 있는지 워프 실행 관점에서 설명하세요.
3. `16.3`절의 가로 블러 셰이더를 참고해 세로 블러 셰이더(`VertBlurCS`)를 작성하고, 두 패스 사이에 왜 `D3D12_RESOURCE_BARRIER_TYPE_UAV` 배리어가 필요한지 서술하세요.
4. `StructuredBuffer`의 UAV를 생성할 때 `DXGI_FORMAT_UNKNOWN`을 지정하고 `StructureByteStride`를 채워야 하는 이유와, C++ 구조체와 HLSL 구조체 사이의 16바이트 정렬 주의점을 정리하세요.
5. GPU 파티클 셰이더에서 중력 외에 **바닥면(`y <= 0`) 충돌 반사**(`velocity.y = -velocity.y * restitution`)를 추가하고, 반사 시마다 속도가 감쇠하도록 수정해 보세요.

---

📖 [◀ 이전: 15장. 메시 로딩과 씬 그래프 구조](ch15-메시로딩과씬그래프구조.md) | [목차](00-목차.md) | [다음: 17장. 멀티스레드 커맨드 기록, D3D12MA와 PIX 디버깅 ▶](ch17-멀티스레드기록과PIX디버깅.md)
