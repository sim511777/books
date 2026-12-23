# 18장. 실전 프로젝트: PBR 미니 3D 뷰어

📖 [◀ 이전: 17장. 멀티스레드 커맨드 기록, D3D12MA와 PIX 디버깅](ch17-멀티스레드기록과PIX디버깅.md) | [목차](00-목차.md) | [다음: 부록. Direct3D 12 빠른 참조 ▶](appendix-부록.md)

---

지금까지 1장부터 17장까지 Direct3D 12의 모든 핵심 기둥을 하나씩 세웠습니다. 디바이스·스왑 체인·펜스 동기화, 리소스 배리어, 루트 시그니처와 PSO, 디스크립터 힙, 상수 버퍼와 카메라, 깊이 버퍼, 텍스처, PBR(Cook-Torrance) 조명, 섀도우 맵, 메시 로딩, PIX 디버깅까지 모두 익혔습니다.

이번 장에서는 이 모든 퍼즐 조각을 하나의 깔끔한 프로젝트인 **PBR 미니 3D 뷰어(`MiniPBRViewer`)**로 통합합니다. 프레임 리소스 기반 트리플 버퍼링, 구면 좌표 오빗 카메라, 2048x2048 방향광 섀도우 맵, 텍스처 매핑된 Cook-Torrance PBR 셰이딩, ACES 톤 매핑, 그리고 실시간 조명 패널(Dear ImGui 통합 지점)까지 실전에서 바로 확장할 수 있는 구조를 완성합니다.

---

## 18.1 프로젝트 아키텍처와 디렉터리 구조

유지보수가 쉬운 D3D12 애플리케이션은 저수준 그래픽스 컨텍스트(`D3D12Device`, `SwapChain`, `Fence`)와 씬/렌더 패스 로직을 분리합니다.

```text
MiniPBRViewer/
├── CMakeLists.txt
├── src/
│   ├── main.cpp               # Win32 창 생성 및 메인 메시지 루프
│   ├── OrbitCamera.h / .cpp   # 구면 좌표계 마우스 오빗/줌 카메라
│   ├── FrameResource.h        # 프레임별 CommandAllocator, UploadBuffer, Fence값
│   ├── SceneTypes.h           # SceneConstants, ObjectConstants, MaterialConstants
│   └── MiniPBRViewer.h / .cpp # 초기화, 멀티 패스 렌더링, 리사이즈, 종료 처리
└── shaders/
    ├── ShadowPass.hlsl        # 방향광 깊이 전용 셰이더
    └── MainPBR.hlsl           # Cook-Torrance PBR + PCF 그림자 + ACES 톤 매핑
```

한 프레임의 렌더링 파이프라인은 다음 3개 패스로 진행됩니다.

```text
[CPU: Update(dt)]
  └─ 오빗 카메라 갱신 -> 현재 FrameResource의 Scene/Object/Material UploadBuffer 기록
          │
          ▼
[GPU: Pass 1 - Shadow Map (2048x2048 DSV 전용)]
  └─ ShadowMap 상태: GENERIC_READ -> DEPTH_WRITE
  └─ 방향광 직교 투영 행렬로 불투명 메시 깊이 기록
  └─ ShadowMap 상태: DEPTH_WRITE -> PIXEL_SHADER_RESOURCE
          │
          ▼
[GPU: Pass 2 - Main PBR Scene (BackBuffer RTV + Main DSV)]
  └─ BackBuffer 상태: PRESENT -> RENDER_TARGET
  └─ Albedo/Normal/ORM 텍스처 + ShadowMap PCF 3x3 샘플링
  └─ Cook-Torrance BRDF 계산 -> ACES 톤 매핑 -> sRGB 감마 보정
          │
          ▼
[GPU: Pass 3 - UI 패널 오버레이 (ImGui 연동 지점)]
  └─ 조명 방향, 노출(Exposure), Roughness/Metallic 배율 실시간 조정
  └─ BackBuffer 상태: RENDER_TARGET -> PRESENT
  └─ swapChain->Present(1, 0) & Fence Signal
```

---

## 18.2 핵심 데이터 구조 설계

상수 버퍼(CBV)는 하드웨어 요구사항에 따라 항상 **256바이트 배수**로 정렬되어야 하며, `float3` 뒤의 4바이트 패딩에 주의해야 합니다. C++20의 `alignas(256)`과 `DirectXMath`를 사용하면 레이아웃 실수를 방지할 수 있습니다.

```cpp
// SceneTypes.h
#pragma once
#include <DirectXMath.h>
#include <cstdint>

struct alignas(256) SceneConstants
{
    DirectX::XMFLOAT4X4 viewProj;
    DirectX::XMFLOAT4X4 lightViewProj;
    DirectX::XMFLOAT3   cameraPos;
    float               exposure = 1.0f;
    DirectX::XMFLOAT3   lightDir = { -0.577f, -0.577f, 0.577f }; // 정규화 방향광
    float               lightIntensity = 3.5f;
    DirectX::XMFLOAT3   lightColor = { 1.0f, 0.96f, 0.90f };
    float               shadowBias = 0.0015f;
    DirectX::XMFLOAT2   shadowMapTexelSize = { 1.0f / 2048.0f, 1.0f / 2048.0f };
    DirectX::XMFLOAT2   padding{};
};

struct alignas(256) ObjectConstants
{
    DirectX::XMFLOAT4X4 world;
    DirectX::XMFLOAT4X4 worldInvTranspose;
};

struct alignas(256) MaterialConstants
{
    DirectX::XMFLOAT4 albedoFactor = { 1.0f, 1.0f, 1.0f, 1.0f };
    float             metallicFactor = 0.0f;
    float             roughnessFactor = 0.5f;
    uint32_t          useAlbedoMap = 1;
    uint32_t          padding = 0;
};

static_assert(sizeof(SceneConstants) % 256 == 0);
static_assert(sizeof(ObjectConstants) % 256 == 0);
static_assert(sizeof(MaterialConstants) % 256 == 0);
```

### 디스크립터 힙(CBV/SRV/UAV) 레이아웃

셰이더 가시(Shader-Visible) CBV/SRV/UAV 힙은 슬롯 인덱스를 명확하게 약속해 두면 관리가 매우 쉽습니다.

| 슬롯 인덱스 | 용도 |
| --- | --- |
| `0` | `ShadowMap` SRV (`DXGI_FORMAT_R32_FLOAT`) |
| `1` | ImGui 폰트 아틀라스 SRV (UI 오버레이용 예약) |
| `2 ~ N` | 재질별 Albedo / Normal / Roughness-Metallic 텍스처 SRV |

---

## 18.3 오빗 카메라(`OrbitCamera`) 구현

3D 뷰어에서는 모델의 중심점(`target`)을 기준으로 마우스 드래그로 회전하고 휠로 줌인/줌아웃하는 **오빗(Orbit) 카메라**가 가장 직관적입니다. 구면 좌표계`(radius, yaw, pitch)`에서 카테시안 좌표 `(x, y, z)`로 변환해 뷰 행렬을 계산합니다.

```cpp
// OrbitCamera.h
#pragma once
#include <DirectXMath.h>
#include <algorithm>
#include <cmath>

class OrbitCamera
{
public:
    void SetTarget(DirectX::XMFLOAT3 target) { mTarget = target; }
    void SetAspectRatio(float aspect) { mAspect = aspect; }

    void Rotate(float deltaYaw, float deltaPitch)
    {
        mYaw += deltaYaw;
        // 짐벌 락 방지를 위해 pitch를 [-85도, +85도] 근처로 클램핑
        constexpr float kLimit = 1.48f;
        mPitch = std::clamp(mPitch + deltaPitch, -kLimit, kLimit);
    }

    void Zoom(float deltaRadius)
    {
        mRadius = std::clamp(mRadius + deltaRadius, 1.0f, 50.0f);
    }

    DirectX::XMFLOAT3 GetPosition() const
    {
        const float cosPitch = std::cos(mPitch);
        return {
            mTarget.x + mRadius * cosPitch * std::sin(mYaw),
            mTarget.y + mRadius * std::sin(mPitch),
            mTarget.z + mRadius * cosPitch * std::cos(mYaw)
        };
    }

    DirectX::XMMATRIX GetViewMatrix() const
    {
        using namespace DirectX;
        const auto pos = GetPosition();
        return XMMatrixLookAtLH(
            XMLoadFloat3(&pos),
            XMLoadFloat3(&mTarget),
            XMVectorSet(0.0f, 1.0f, 0.0f, 0.0f));
    }

    DirectX::XMMATRIX GetProjMatrix() const
    {
        return DirectX::XMMatrixPerspectiveFovLH(mFovY, mAspect, 0.1f, 200.0f);
    }

private:
    DirectX::XMFLOAT3 mTarget{ 0.0f, 0.5f, 0.0f };
    float mRadius = 5.0f;
    float mYaw = 0.6f;
    float mPitch = 0.35f;
    float mFovY = DirectX::XM_PIDIV4;
    float mAspect = 16.0f / 9.0f;
};
```

---

## 18.4 HLSL SM 6.x PBR 셰이더 (`MainPBR.hlsl`)

12장에서 다룬 Cook-Torrance BRDF 핵심 수식(GGX 법선 분포 `D`, Smith 기하 차폐 `G`, Schlick 프레넬 `F`)과 14장의 3x3 PCF 그림자 필터링, 그리고 HDR 밝기를 자연스럽게 압축하는 **ACES Filmic 톤 매핑**을 하나의 깔끔한 픽셀 셰이더로 통합합니다.

```hlsl
// MainPBR.hlsl
static const float kPi = 3.14159265359f;

cbuffer SceneCB : register(b0)
{
    row_major float4x4 gViewProj;
    row_major float4x4 gLightViewProj;
    float3 gCameraPos;
    float  gExposure;
    float3 gLightDir;
    float  gLightIntensity;
    float3 gLightColor;
    float  gShadowBias;
    float2 gShadowTexelSize;
    float2 gScenePad;
};

cbuffer ObjectCB : register(b1)
{
    row_major float4x4 gWorld;
    row_major float4x4 gWorldInvTranspose;
};

cbuffer MaterialCB : register(b2)
{
    float4 gAlbedoFactor;
    float  gMetallicFactor;
    float  gRoughnessFactor;
    uint   gUseAlbedoMap;
    uint   gMatPad;
};

Texture2D<float4> gAlbedoMap : register(t0);
Texture2D<float>  gShadowMap : register(t1);

SamplerState           gLinearWrap : register(s0);
SamplerComparisonState gShadowCmp  : register(s1);

struct VSInput
{
    float3 pos    : POSITION;
    float3 normal : NORMAL;
    float2 uv     : TEXCOORD0;
};

struct PSInput
{
    float4 clipPos    : SV_POSITION;
    float3 worldPos   : POSITION0;
    float3 worldNorm  : NORMAL0;
    float2 uv         : TEXCOORD0;
    float4 shadowPos  : TEXCOORD1;
};

PSInput VSMain(VSInput vin)
{
    PSInput vout;
    float4 worldPos = mul(float4(vin.pos, 1.0f), gWorld);
    vout.worldPos = worldPos.xyz;
    vout.worldNorm = normalize(mul(vin.normal, (float3x3)gWorldInvTranspose));
    vout.clipPos = mul(worldPos, gViewProj);
    vout.uv = vin.uv;
    vout.shadowPos = mul(worldPos, gLightViewProj);
    return vout;
}

float DistributionGGX(float NdotH, float roughness)
{
    float a = roughness * roughness;
    float a2 = a * a;
    float denom = (NdotH * NdotH) * (a2 - 1.0f) + 1.0f;
    return a2 / max(kPi * denom * denom, 1e-6f);
}

float GeometrySchlickGGX(float NdotV, float roughness)
{
    float r = roughness + 1.0f;
    float k = (r * r) / 8.0f;
    return NdotV / max(NdotV * (1.0f - k) + k, 1e-6f);
}

float GeometrySmith(float NdotV, float NdotL, float roughness)
{
    return GeometrySchlickGGX(NdotV, roughness) * GeometrySchlickGGX(NdotL, roughness);
}

float3 FresnelSchlick(float cosTheta, float3 F0)
{
    return F0 + (1.0f - F0) * pow(saturate(1.0f - cosTheta), 5.0f);
}

float CalcShadowFactor(float4 shadowPos)
{
    float3 projCoords = shadowPos.xyz / max(shadowPos.w, 1e-6f);
    // NDC [-1, 1] -> UV [0, 1] (Y축 반전)
    float2 uv = float2(projCoords.x * 0.5f + 0.5f, -projCoords.y * 0.5f + 0.5f);
    if (uv.x < 0.0f || uv.x > 1.0f || uv.y < 0.0f || uv.y > 1.0f || projCoords.z > 1.0f)
    {
        return 1.0f;
    }

    float shadow = 0.0f;
    float depth = projCoords.z - gShadowBias;
    [unroll]
    for (int y = -1; y <= 1; ++y)
    {
        [unroll]
        for (int x = -1; x <= 1; ++x)
        {
            shadow += gShadowMap.SampleCmpLevelZero(
                gShadowCmp,
                uv + float2(x, y) * gShadowTexelSize,
                depth);
        }
    }
    return shadow / 9.0f;
}

float3 ACESFilm(float3 x)
{
    const float a = 2.51f, b = 0.03f, c = 2.43f, d = 0.59f, e = 0.14f;
    return saturate((x * (a * x + b)) / (x * (c * x + d) + e));
}

float4 PSMain(PSInput pin) : SV_TARGET
{
    float3 N = normalize(pin.worldNorm);
    float3 V = normalize(gCameraPos - pin.worldPos);
    float3 L = normalize(-gLightDir);
    float3 H = normalize(V + L);

    float3 albedo = gAlbedoFactor.rgb;
    if (gUseAlbedoMap != 0)
    {
        // sRGB 텍스처를 선형 공간으로 변환
        albedo *= pow(gAlbedoMap.Sample(gLinearWrap, pin.uv).rgb, 2.2f);
    }

    float metallic = saturate(gMetallicFactor);
    float roughness = clamp(gRoughnessFactor, 0.05f, 1.0f);

    float3 F0 = lerp(float3(0.04f, 0.04f, 0.04f), albedo, metallic);

    float NdotV = max(dot(N, V), 1e-4f);
    float NdotL = max(dot(N, L), 0.0f);
    float NdotH = max(dot(N, H), 0.0f);
    float HdotV = max(dot(H, V), 0.0f);

    float  D = DistributionGGX(NdotH, roughness);
    float  G = GeometrySmith(NdotV, NdotL, roughness);
    float3 F = FresnelSchlick(HdotV, F0);

    float3 specular = (D * G * F) / max(4.0f * NdotV * NdotL, 1e-4f);
    float3 kD = (1.0f - F) * (1.0f - metallic);
    float3 diffuse = kD * albedo / kPi;

    float shadow = CalcShadowFactor(pin.shadowPos);
    float3 radiance = gLightColor * gLightIntensity;
    float3 direct = (diffuse + specular) * radiance * NdotL * shadow;
    float3 ambient = albedo * 0.08f; // IBL 확장 전 간이 환경광

    float3 color = (direct + ambient) * gExposure;
    color = ACESFilm(color);
    // 최종 출력 sRGB 감마 인코딩 (스왑 체인이 _SRGB 포맷이면 생략!)
    color = pow(color, 1.0f / 2.2f);

    return float4(color, 1.0f);
}
```

> **참고**: 스왑 체인의 RTV를 `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`로 생성했다면 하드웨어가 자동으로 감마 인코딩을 수행하므로 셰이더 마지막 줄의 `pow(color, 1.0f / 2.2f)`를 생략해야 합니다. 이중 감마 보정을 하면 화면이 지나치게 밝고 흐릿해집니다.

---

## 18.5 프레임 렌더링 루프와 ImGui 패널 통합

`MiniPBRViewer::RenderFrame()`에서는 현재 프레임 리소스(`mFrameResources[mCurrentFrameIndex]`)의 펜스 완료를 확인한 뒤, Pass 1(섀도우 맵), Pass 2(메인 PBR), Pass 3(UI 패널) 순서로 커맨드를 기록합니다.

```cpp
void MiniPBRViewer::RenderFrame()
{
    auto& frame = mFrameResources[mFrameIndex];

    // 1. 이 프레임 리소스를 GPU가 아직 사용 중이면 대기
    if (frame.fenceValue != 0 && mFence->GetCompletedValue() < frame.fenceValue)
    {
        ThrowIfFailed(mFence->SetEventOnCompletion(frame.fenceValue, mFenceEvent));
        WaitForSingleObject(mFenceEvent, INFINITE);
    }

    // 2. 커맨드 할당자와 리스트 리셋
    ThrowIfFailed(frame.cmdAllocator->Reset());
    ThrowIfFailed(mCmdList->Reset(frame.cmdAllocator.Get(), nullptr));

    ID3D12DescriptorHeap* heaps[] = { mCbvSrvHeap.Get() };
    mCmdList->SetDescriptorHeaps(1, heaps);

    // --- Pass 1: 방향광 섀도우 맵 깊이 전용 패스 ---
    PIXBeginEvent(mCmdList.Get(), PIX_COLOR(80, 160, 255), L"Pass 1: Shadow Map");
    TransitionResource(mCmdList.Get(), mShadowMap.Get(),
        D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE,
        D3D12_RESOURCE_STATE_DEPTH_WRITE);
    mCmdList->ClearDepthStencilView(mShadowDsv, D3D12_CLEAR_FLAG_DEPTH, 1.0f, 0, 0, nullptr);
    mCmdList->RSSetViewports(1, &mShadowViewport);
    mCmdList->RSSetScissorRects(1, &mShadowScissor);
    mCmdList->OMSetRenderTargets(0, nullptr, FALSE, &mShadowDsv);
    mCmdList->SetGraphicsRootSignature(mRootSignature.Get());
    mCmdList->SetPipelineState(mShadowPso.Get());
    mCmdList->SetGraphicsRootConstantBufferView(0, frame.sceneCB->GetGPUVirtualAddress());
    DrawSceneMeshes(mCmdList.Get(), /*bindMaterials=*/false);
    TransitionResource(mCmdList.Get(), mShadowMap.Get(),
        D3D12_RESOURCE_STATE_DEPTH_WRITE,
        D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE);
    PIXEndEvent(mCmdList.Get());

    // --- Pass 2: 메인 PBR 셰이딩 패스 ---
    PIXBeginEvent(mCmdList.Get(), PIX_COLOR(120, 220, 120), L"Pass 2: Main PBR");
    auto* backBuffer = mBackBuffers[mFrameIndex].Get();
    auto rtvHandle = GetCurrentBackBufferRtv();
    TransitionResource(mCmdList.Get(), backBuffer,
        D3D12_RESOURCE_STATE_PRESENT,
        D3D12_RESOURCE_STATE_RENDER_TARGET);
    const float clearColor[4] = { 0.08f, 0.09f, 0.11f, 1.0f };
    mCmdList->ClearRenderTargetView(rtvHandle, clearColor, 0, nullptr);
    mCmdList->ClearDepthStencilView(mMainDsv, D3D12_CLEAR_FLAG_DEPTH, 1.0f, 0, 0, nullptr);
    mCmdList->RSSetViewports(1, &mMainViewport);
    mCmdList->RSSetScissorRects(1, &mMainScissor);
    mCmdList->OMSetRenderTargets(1, &rtvHandle, FALSE, &mMainDsv);
    mCmdList->SetPipelineState(mPbrPso.Get());
    mCmdList->SetGraphicsRootConstantBufferView(0, frame.sceneCB->GetGPUVirtualAddress());
    mCmdList->SetGraphicsRootDescriptorTable(3, mShadowSrvGpu);
    DrawSceneMeshes(mCmdList.Get(), /*bindMaterials=*/true);
    PIXEndEvent(mCmdList.Get());

    // --- Pass 3: ImGui 조명 제어 패널 (예약된 SRV 슬롯 1 사용) ---
    // ImGui::Begin("Lighting & Material");
    // ImGui::SliderFloat("Exposure", &mSceneParams.exposure, 0.1f, 4.0f);
    // ImGui::SliderFloat("Roughness", &mMatParams.roughnessFactor, 0.05f, 1.0f);
    // ImGui::SliderFloat("Metallic", &mMatParams.metallicFactor, 0.0f, 1.0f);
    // ImGui::End();
    // ImGui::Render();
    // ImGui_ImplDX12_RenderDrawData(ImGui::GetDrawData(), mCmdList.Get());

    TransitionResource(mCmdList.Get(), backBuffer,
        D3D12_RESOURCE_STATE_RENDER_TARGET,
        D3D12_RESOURCE_STATE_PRESENT);

    ThrowIfFailed(mCmdList->Close());
    ID3D12CommandList* cmdLists[] = { mCmdList.Get() };
    mCmdQueue->ExecuteCommandLists(1, cmdLists);

    ThrowIfFailed(mSwapChain->Present(1, 0));

    // 3. 펜스 시그널 및 다음 프레임 인덱스로 이동
    const uint64_t signalVal = ++mCurrentFenceValue;
    ThrowIfFailed(mCmdQueue->Signal(mFence.Get(), signalVal));
    frame.fenceValue = signalVal;
    mFrameIndex = mSwapChain->GetCurrentBackBufferIndex();
}
```

### 안전한 종료 절차

애플리케이션 종료(`OnDestroy`) 시에는 GPU가 모든 프레임의 명령을 끝낼 때까지 **`WaitForGpu()`**를 먼저 호출해야 합니다. 그렇지 않으면 GPU가 아직 참조 중인 버퍼나 텍스처가 먼저 `Release()`되어 디버그 레이어 경고가 쏟아지게 됩니다.

### 다음 단계로 확장해 보기

완성된 미니 3D 뷰어를 기반으로 다음과 같은 기능을 하나씩 추가하면 포트폴리오 수준의 3D 엔진으로 발전시킬 수 있습니다.

- **IBL(Image-Based Lighting)**: HDR 환경맵을 큐브맵으로 변환해 확산/정반사 환경광(Irradiance Map, Prefiltered Env Map, BRDF LUT)을 추가합니다.
- **노멀 매핑과 ORM 텍스처**: 접선 공간(Tangent Space) 노멀 맵과 `Occlusion / Roughness / Metallic` 채널 패킹 텍스처를 지원합니다.
- **후처리 패스**: 16장의 컴퓨트 셰이더를 활용해 Bloom, FXAA, 또는 SSAO를 추가합니다.
- **Bindless 디스크립터**: Shader Model 6.6의 `ResourceDescriptorHeap`을 도입해 재질 전환 시 루트 시그니처 바인딩 비용을 제거합니다.

---

## 요약

- `MiniPBRViewer`는 1~17장에서 배운 프레임 리소스, 오빗 카메라, 섀도우 맵, Cook-Torrance PBR 셰이딩, ACES 톤 매핑, PIX 마커를 하나의 실전 프로젝트로 통합합니다.
- `SceneConstants`, `ObjectConstants`, `MaterialConstants`는 `alignas(256)`과 `static_assert`로 256바이트 정렬을 컴파일 시점에 보장합니다.
- 구면 좌표계 기반 `OrbitCamera`는 `yaw`, `pitch` 클램핑과 `radius` 제한으로 자연스러운 3D 뷰어 조작감을 제공합니다.
- `Shadow Map -> Main PBR -> UI Overlay`의 3패스 구조는 리소스 배리어 전환과 PIX 이벤트 마커를 통해 명확하게 구분됩니다.
- 프로그램 종료 시에는 반드시 `WaitForGpu()`를 호출해 GPU 작업 완료를 보장한 뒤 리소스를 해제합니다.

---

## 연습문제

1. `MainPBR.hlsl`에서 스왑 체인 포맷을 `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`로 변경할 때 셰이더의 감마 보정 코드를 어떻게 수정해야 하는지, 그리고 수정하지 않으면 화면이 어떻게 보이는지 설명하세요.
2. `OrbitCamera`에서 `mPitch`를 `-XM_PIDIV2`에서 `+XM_PIDIV2`로 정확히 허용하지 않고 `1.48f` 라디안으로 제한하는 이유를 `XMMatrixLookAtLH`의 `up` 벡터와 관련해 서술하세요.
3. `Pass 1: Shadow Map`의 `OMSetRenderTargets(0, nullptr, FALSE, &mShadowDsv)` 호출에서 RTV 개수를 `0`으로 넘기는 이유와 `mShadowViewport`가 메인 뷰포트와 다른 크기를 가지는 이유를 설명하세요.
4. `MiniPBRViewer`에 **노멀 매핑**을 추가하려면 `VSInput`, `PSInput`, `MaterialConstants`, 그리고 CBV/SRV 디스크립터 테이블에 어떤 항목들이 추가되어야 하는지 설계해 보세요.
5. `WaitForGpu()`를 호출하지 않고 곧바로 창을 닫아 `ComPtr` 멤버들을 소멸시켰을 때 D3D12 디버그 레이어가 어떤 경고를 출력할지 예상하고, 왜 이런 문제가 발생하는지 설명하세요.

---

📖 [◀ 이전: 17장. 멀티스레드 커맨드 기록, D3D12MA와 PIX 디버깅](ch17-멀티스레드기록과PIX디버깅.md) | [목차](00-목차.md) | [다음: 부록. Direct3D 12 빠른 참조 ▶](appendix-부록.md)
