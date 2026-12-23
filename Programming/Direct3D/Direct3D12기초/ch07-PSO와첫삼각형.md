# 7장. 파이프라인 상태 객체(PSO)와 첫 삼각형

📖 [◀ 이전: 6장. HLSL 셰이더와 루트 시그니처](ch06-HLSL셰이더와루트시그니처.md) | [목차](00-목차.md) | [다음: 8장. 디스크립터와 디스크립터 힙 ▶](ch08-디스크립터와디스크립터힙.md)

---

드디어 지금까지 쌓아 올린 모든 요소가 하나로 결합됩니다. 3장의 스왑 체인, 4장의 커맨드 리스트와 펜스, 5장의 메모리 힙과 리소스 배리어, 6장의 HLSL 셰이더와 루트 시그니처가 **파이프라인 상태 객체(Pipeline State Object, PSO)** 안에서 만나 화면에 **첫 번째 삼각형**을 그립니다.

Direct3D 11에서는 블렌드 상태, 래스터라이저 상태, 깊이 상태, 셰이더, 입력 레이아웃을 각각 따로 바인딩했기 때문에, 드라이버가 실제 `Draw` 호출 시점에 조합의 호환성을 검사하고 마이크로코드를 재컴파일하는 **드로우 타임 스톨(Draw-time Stall)**이 잦았습니다. Direct3D 12는 이 모든 고정 기능 상태와 셰이더를 **불변 객체(PSO)** 하나로 미리 묶어 컴파일함으로써 예측 가능하고 빠른 렌더링 성능을 달성합니다.

이 장에서는 다음 핵심 내용을 다룹니다.

- 그래픽스 파이프라인 단계 개관 (IA → VS → RS → PS → OM)
- `D3D12_GRAPHICS_PIPELINE_STATE_DESC` 주요 필드 설정과 PSO 생성
- 정점 구조체, 입력 레이아웃(`D3D12_INPUT_ELEMENT_DESC`), 버텍스·인덱스 버퍼 뷰
- 뷰포트(`D3D12_VIEWPORT`)와 시저 렉트(`D3D12_RECT`) 설정
- 첫 삼각형과 사각형을 그리는 전체 프레임 기록 루프
- 화면이 검게 나올 때 점검하는 실전 디버깅 체크리스트

---

## 7.1 그래픽스 파이프라인 개관

삼각형 하나가 메모리의 정점 배열에서 모니터의 픽셀이 되기까지 거치는 핵심 단계는 다음과 같습니다.

1. **IA (Input Assembler)**: 버텍스 버퍼와 인덱스 버퍼를 읽어 기본 도형(Primitive, 예: 삼각형 리스트)으로 조립합니다.
2. **VS (Vertex Shader)**: 각 정점을 변환합니다(6장의 `VSMain`).
3. **RS (Rasterizer)**: 클리핑, 백페이스 컬링(Backface Culling), 뷰포트 변환을 거쳐 삼각형이 덮는 픽셀(프래그먼트)을 생성하고 정점 속성을 보간합니다.
4. **PS (Pixel Shader)**: 각 픽셀의 최종 색상을 계산합니다(6장의 `PSMain`).
5. **OM (Output Merger)**: 깊이·스텐실 테스트와 알파 블렌딩을 수행해 렌더 타깃(백버퍼)에 기록합니다.

---

## 7.2 PSO(`ID3D12PipelineState`) 생성하기

그래픽스 PSO는 `D3D12_GRAPHICS_PIPELINE_STATE_DESC` 구조체를 채운 뒤 `ID3D12Device::CreateGraphicsPipelineState`를 호출해 생성합니다.

> **중요**: `RTVFormats[0]`, `DSVFormat`, `SampleDesc`는 **실제 렌더 타깃/깊이 버퍼의 포맷 및 멀티샘플링 설정과 정확히 일치**해야 합니다. 스왑 체인 백버퍼를 `DXGI_FORMAT_R8G8B8A8_UNORM`으로 만들었다면 PSO의 `RTVFormats[0]`도 같은 값이어야 합니다.

```cpp
#include <d3d12.h>
#include <dxcapi.h>
#include <wrl/client.h>
#include <DirectXMath.h>
#include <array>

using Microsoft::WRL::ComPtr;

struct Vertex
{
    DirectX::XMFLOAT3 Position;
    DirectX::XMFLOAT4 Color;
};

// 기본 불투명 블렌드 상태
inline D3D12_BLEND_DESC MakeDefaultBlendDesc() noexcept
{
    D3D12_BLEND_DESC desc{};
    desc.AlphaToCoverageEnable  = FALSE;
    desc.IndependentBlendEnable = FALSE;

    D3D12_RENDER_TARGET_BLEND_DESC rt{};
    rt.BlendEnable           = FALSE;
    rt.LogicOpEnable         = FALSE;
    rt.SrcBlend              = D3D12_BLEND_ONE;
    rt.DestBlend             = D3D12_BLEND_ZERO;
    rt.BlendOp               = D3D12_BLEND_OP_ADD;
    rt.SrcBlendAlpha         = D3D12_BLEND_ONE;
    rt.DestBlendAlpha        = D3D12_BLEND_ZERO;
    rt.BlendOpAlpha          = D3D12_BLEND_OP_ADD;
    rt.LogicOp               = D3D12_LOGIC_OP_NOOP;
    rt.RenderTargetWriteMask = D3D12_COLOR_WRITE_ENABLE_ALL;

    for (auto& target : desc.RenderTarget)
    {
        target = rt;
    }
    return desc;
}

// 기본 래스터라이저 상태 (시계 방향이 앞면, 뒷면 컬링)
inline D3D12_RASTERIZER_DESC MakeDefaultRasterizerDesc() noexcept
{
    D3D12_RASTERIZER_DESC desc{};
    desc.FillMode              = D3D12_FILL_MODE_SOLID;
    desc.CullMode              = D3D12_CULL_MODE_BACK;
    desc.FrontCounterClockwise = FALSE; // Direct3D 기본: CW(시계 방향)가 앞면
    desc.DepthBias             = D3D12_DEFAULT_DEPTH_BIAS;
    desc.DepthBiasClamp        = D3D12_DEFAULT_DEPTH_BIAS_CLAMP;
    desc.SlopeScaledDepthBias  = D3D12_DEFAULT_SLOPE_SCALED_DEPTH_BIAS;
    desc.DepthClipEnable       = TRUE;
    desc.MultisampleEnable     = FALSE;
    desc.AntialiasedLineEnable = FALSE;
    desc.ForcedSampleCount     = 0;
    desc.ConservativeRaster    = D3D12_CONSERVATIVE_RASTERIZATION_MODE_OFF;
    return desc;
}

// 첫 삼각형용: 깊이 테스트 비활성화
inline D3D12_DEPTH_STENCIL_DESC MakeDisabledDepthDesc() noexcept
{
    D3D12_DEPTH_STENCIL_DESC desc{};
    desc.DepthEnable   = FALSE;
    desc.StencilEnable = FALSE;
    return desc;
}

ComPtr<ID3D12PipelineState> CreateTrianglePSO(
    ID3D12Device* device,
    ID3D12RootSignature* rootSignature,
    IDxcBlob* vsBlob,
    IDxcBlob* psBlob,
    DXGI_FORMAT rtvFormat = DXGI_FORMAT_R8G8B8A8_UNORM)
{
    // C++ Vertex 구조체와 HLSL VSInput의 시맨틱을 연결
    const std::array<D3D12_INPUT_ELEMENT_DESC, 2> inputLayout = {{
        {
            "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT,
            0, offsetof(Vertex, Position),
            D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0
        },
        {
            "COLOR", 0, DXGI_FORMAT_R32G32B32A32_FLOAT,
            0, offsetof(Vertex, Color),
            D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0
        },
    }};

    D3D12_GRAPHICS_PIPELINE_STATE_DESC psoDesc{};
    psoDesc.pRootSignature        = rootSignature;
    psoDesc.VS                    = { vsBlob->GetBufferPointer(), vsBlob->GetBufferSize() };
    psoDesc.PS                    = { psBlob->GetBufferPointer(), psBlob->GetBufferSize() };
    psoDesc.BlendState            = MakeDefaultBlendDesc();
    psoDesc.SampleMask            = UINT_MAX;
    psoDesc.RasterizerState       = MakeDefaultRasterizerDesc();
    psoDesc.DepthStencilState     = MakeDisabledDepthDesc();
    psoDesc.InputLayout           = { inputLayout.data(), static_cast<UINT>(inputLayout.size()) };
    psoDesc.PrimitiveTopologyType = D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE;
    psoDesc.NumRenderTargets      = 1;
    psoDesc.RTVFormats[0]         = rtvFormat;
    psoDesc.DSVFormat             = DXGI_FORMAT_UNKNOWN;
    psoDesc.SampleDesc.Count      = 1;
    psoDesc.SampleDesc.Quality    = 0;

    ComPtr<ID3D12PipelineState> pso;
    ThrowIfFailed(device->CreateGraphicsPipelineState(&psoDesc, IID_PPV_ARGS(&pso)),
                  "CreateGraphicsPipelineState failed");
    return pso;
}
```

> **참고**: `offsetof(Vertex, Color)`를 사용하면 구조체 멤버 크기가 바뀌어도 오프셋을 손으로 다시 계산할 필요가 없습니다. `SampleMask`를 `0`으로 두면 기본값(모든 샘플 마스킹)이 되어 **아무 픽셀도 그려지지 않으므로** 반드시 `UINT_MAX`로 설정해야 합니다.

### PSO 상태는 초기화 시점에 미리 만들어 두기

`CreateGraphicsPipelineState`는 셰이더 바이트코드와 고정 상태를 GPU 머신 코드로 최종 컴파일하므로 수 밀리초 이상 걸릴 수 있습니다. 게임 루프 도중에 PSO를 생성하면 프레임 드롭(스터터링)이 발생하므로, 로딩 단계에서 필요한 PSO들을 미리 생성하고 캐싱해 두세요.

---

## 7.3 버텍스 버퍼와 인덱스 버퍼 준비

이제 화면 중앙에 그릴 삼각형의 정점 데이터를 정의하고, 5장에서 만든 `CreateDefaultBufferFromData`로 GPU의 `DEFAULT` 힙에 업로드합니다.

Direct3D의 **NDC(Normalized Device Coordinates, 정규화 장치 좌표)** 공간은 다음과 같습니다.
- `X`: `-1.0`(왼쪽) ~ `+1.0`(오른쪽)
- `Y`: `-1.0`(아래쪽) ~ `+1.0`(위쪽)
- `Z`: `0.0`(가까운 평면) ~ `1.0`(먼 평면)

기본 래스터라이저 설정(`FrontCounterClockwise = FALSE`)에서는 **화면상 시계 방향(CW)**으로 정점을 배치해야 앞면(Front-face)으로 인식되어 백페이스 컬링에 걸리지 않습니다.

```cpp
#include <span>

// 시계 방향(CW): 상단 -> 우하단 -> 좌하단
const std::array<Vertex, 3> triangleVertices = {{
    { {  0.0f,  0.5f, 0.0f }, { 1.0f, 0.2f, 0.2f, 1.0f } }, // 빨강 (위)
    { {  0.5f, -0.5f, 0.0f }, { 0.2f, 1.0f, 0.2f, 1.0f } }, // 초록 (오른쪽 아래)
    { { -0.5f, -0.5f, 0.0f }, { 0.2f, 0.4f, 1.0f, 1.0f } }, // 파랑 (왼쪽 아래)
}};

UploadedBuffer vbUpload = CreateDefaultBufferFromData(
    device.Get(),
    cmdList.Get(),
    std::as_bytes(std::span{triangleVertices}),
    D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER);

// 버텍스 버퍼 뷰(VBV): 디스크립터 힙에 저장하지 않고 스택에 만들어 바로 전달 가능
D3D12_VERTEX_BUFFER_VIEW vbv{};
vbv.BufferLocation = vbUpload.defaultBuffer->GetGPUVirtualAddress();
vbv.SizeInBytes    = static_cast<UINT>(sizeof(triangleVertices));
vbv.StrideInBytes  = sizeof(Vertex);
```

### 인덱스 버퍼로 정점 중복 줄이기

사각형(Quad)은 삼각형 2개로 이루어집니다. 정점 버퍼만 쓰면 정점 6개가 필요하지만, **인덱스 버퍼(Index Buffer)**를 함께 쓰면 정점 4개와 인덱스 6개만으로 그릴 수 있습니다. 3D 메시에서는 공유 정점이 훨씬 많으므로 메모리와 버텍스 셰이더 실행 횟수를 크게 절약할 수 있습니다.

```cpp
const std::array<Vertex, 4> quadVertices = {{
    { { -0.5f,  0.5f, 0.0f }, { 1.0f, 0.2f, 0.2f, 1.0f } }, // 0: 좌상
    { {  0.5f,  0.5f, 0.0f }, { 0.2f, 1.0f, 0.2f, 1.0f } }, // 1: 우상
    { {  0.5f, -0.5f, 0.0f }, { 0.2f, 0.4f, 1.0f, 1.0f } }, // 2: 우하
    { { -0.5f, -0.5f, 0.0f }, { 1.0f, 0.9f, 0.2f, 1.0f } }, // 3: 좌하
}};

// 두 삼각형 모두 시계 방향(CW)
const std::array<std::uint16_t, 6> quadIndices = { 0, 1, 2, 0, 2, 3 };

UploadedBuffer ibUpload = CreateDefaultBufferFromData(
    device.Get(),
    cmdList.Get(),
    std::as_bytes(std::span{quadIndices}),
    D3D12_RESOURCE_STATE_INDEX_BUFFER);

D3D12_INDEX_BUFFER_VIEW ibv{};
ibv.BufferLocation = ibUpload.defaultBuffer->GetGPUVirtualAddress();
ibv.SizeInBytes    = static_cast<UINT>(sizeof(quadIndices));
ibv.Format         = DXGI_FORMAT_R16_UINT; // uint32_t를 쓰면 R32_UINT
```

> **참고**: 정점이 65,535개 이하라면 `std::uint16_t`(`DXGI_FORMAT_R16_UINT`)가 메모리와 대역폭 면에서 유리합니다. 대규모 메시는 `std::uint32_t`(`DXGI_FORMAT_R32_UINT`)를 사용하세요.

---

## 7.4 뷰포트와 시저 렉트

Direct3D 12에서 **뷰포트(Viewport)**와 **시저 렉트(Scissor Rect)**는 PSO에 포함되지 않고 커맨드 리스트에서 동적으로 설정합니다. 덕분에 창 크기가 바뀌어도 PSO를 다시 만들 필요가 없습니다.

- **뷰포트(`D3D12_VIEWPORT`)**: NDC 좌표(`-1~1`)를 실제 백버퍼 픽셀 좌표(`0~Width`, `0~Height`)로 매핑하는 영역입니다.
- **시저 렉트(`D3D12_RECT`)**: 픽셀 단위의 잘라내기 사각형입니다. 이 영역 밖의 픽셀은 래스터라이저 단계에서 즉시 폐기됩니다.

```cpp
D3D12_VIEWPORT viewport{};
viewport.TopLeftX = 0.0f;
viewport.TopLeftY = 0.0f;
viewport.Width    = static_cast<float>(clientWidth);
viewport.Height   = static_cast<float>(clientHeight);
viewport.MinDepth = 0.0f;
viewport.MaxDepth = 1.0f;

D3D12_RECT scissorRect{};
scissorRect.left   = 0;
scissorRect.top    = 0;
scissorRect.right  = static_cast<LONG>(clientWidth);
scissorRect.bottom = static_cast<LONG>(clientHeight);
```

커맨드 리스트는 `Reset()`될 때마다 뷰포트/시저 상태를 잃어버리므로 **매 프레임 드로우 전에 반드시 다시 설정**해야 합니다.

---

## 7.5 첫 삼각형 렌더링 루프 완성

이제 매 프레임 호출할 `RenderFrame()` 함수의 전체 흐름을 살펴봅시다. 모든 명령이 4~7장의 개념과 정확히 맞물려 돌아갑니다.

```cpp
void Renderer::RenderFrame()
{
    // 1. 현재 백버퍼 인덱스와 리소스/RTV 핸들 획득
    const UINT backBufferIdx = m_swapChain->GetCurrentBackBufferIndex();
    ID3D12Resource* backBuffer = m_backBuffers[backBufferIdx].Get();
    const D3D12_CPU_DESCRIPTOR_HANDLE rtvHandle = GetRtvHandle(backBufferIdx);

    // 2. Allocator와 Command List 리셋 (이전 제출이 완료된 상태여야 함)
    ThrowIfFailed(m_cmdAllocators[backBufferIdx]->Reset(), "Allocator Reset failed");
    ThrowIfFailed(m_cmdList->Reset(m_cmdAllocators[backBufferIdx].Get(), m_pso.Get()),
                  "CommandList Reset failed");

    // 3. 배리어: PRESENT -> RENDER_TARGET
    const auto toRenderTarget = MakeTransitionBarrier(
        backBuffer,
        D3D12_RESOURCE_STATE_PRESENT,
        D3D12_RESOURCE_STATE_RENDER_TARGET);
    m_cmdList->ResourceBarrier(1, &toRenderTarget);

    // 4. 렌더 타깃 바인딩 및 배경색 클리어
    m_cmdList->OMSetRenderTargets(1, &rtvHandle, FALSE, nullptr);
    const float clearColor[4] = { 0.08f, 0.11f, 0.18f, 1.0f }; // 짙은 남색
    m_cmdList->ClearRenderTargetView(rtvHandle, clearColor, 0, nullptr);

    // 5. 루트 시그니처, 루트 상수, 뷰포트/시저 설정
    m_cmdList->SetGraphicsRootSignature(m_rootSignature.Get());
    m_cmdList->SetPipelineState(m_pso.Get());

    const DrawConstants drawConsts{
        .Offset  = { 0.0f, 0.0f },
        .Scale   = 1.0f,
        .Padding = 0.0f,
        .Tint    = { 1.0f, 1.0f, 1.0f, 1.0f },
    };
    m_cmdList->SetGraphicsRoot32BitConstants(0, 8, &drawConsts, 0);

    m_cmdList->RSSetViewports(1, &m_viewport);
    m_cmdList->RSSetScissorRects(1, &m_scissorRect);

    // 6. 프리미티브 토폴로지, 버텍스 버퍼 설정 후 드로우
    m_cmdList->IASetPrimitiveTopology(D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
    m_cmdList->IASetVertexBuffers(0, 1, &m_triangleVbv);
    m_cmdList->DrawInstanced(3, 1, 0, 0);

    // (사각형을 인덱스 버퍼로 그릴 경우)
    // m_cmdList->IASetVertexBuffers(0, 1, &m_quadVbv);
    // m_cmdList->IASetIndexBuffer(&m_quadIbv);
    // m_cmdList->DrawIndexedInstanced(6, 1, 0, 0, 0);

    // 7. 배리어: RENDER_TARGET -> PRESENT
    const auto toPresent = MakeTransitionBarrier(
        backBuffer,
        D3D12_RESOURCE_STATE_RENDER_TARGET,
        D3D12_RESOURCE_STATE_PRESENT);
    m_cmdList->ResourceBarrier(1, &toPresent);

    // 8. 기록 종료 및 큐 제출
    ThrowIfFailed(m_cmdList->Close(), "CommandList Close failed");
    ID3D12CommandList* cmdLists[] = { m_cmdList.Get() };
    m_cmdQueue->ExecuteCommandLists(1, cmdLists);

    // 9. 화면 표시(VSync ON) 및 Fence 신호
    ThrowIfFailed(m_swapChain->Present(1, 0), "Present failed");
    SignalAndAdvanceFrame(backBufferIdx);
}
```

### `CommandList->Reset`의 두 번째 인자

`m_cmdList->Reset(allocator, m_pso.Get())`에 초기 PSO를 넘기면 `Reset`과 동시에 PSO가 설정되므로 효율적입니다. 본문에서는 흐름을 명확히 보여주기 위해 `SetPipelineState`도 함께 표시했지만, 첫 드로우에 사용할 PSO가 이미 바인딩되어 있다면 중복 호출은 생략해도 됩니다.

---

## 7.6 화면이 검거나 삼각형이 안 보일 때 체크리스트

첫 삼각형을 띄울 때 개발자의 90%가 겪는 실수들을 표로 정리했습니다. 배경색은 보이는데 삼각형만 안 보인다면 위에서부터 순서대로 확인하세요.

| 점검 항목 | 증상 | 해결 방법 |
| :--- | :--- | :--- |
| **정점 감기 순서(Winding)** | 배경만 보이고 삼각형이 사라짐 | `FrontCounterClockwise = FALSE` 기준 CW(시계 방향)로 정점 배치, 또는 테스트 시 `D3D12_CULL_MODE_NONE` |
| **뷰포트 / 시저 렉트** | 아무것도 그려지지 않음 | `RSSetViewports`, `RSSetScissorRects`를 매 프레임 호출하고 `Width`/`Height`가 0이 아닌지 확인 |
| **`SampleMask`** | 배경만 클리어되고 픽셀 출력 0 | `psoDesc.SampleMask = UINT_MAX;` 확인 |
| **`RTVFormats` 불일치** | PSO 생성 실패 또는 디버그 오류 | 스왑 체인 포맷과 `psoDesc.RTVFormats[0]` 일치 확인 |
| **입력 레이아웃 오프셋** | 삼각형이 찌그러지거나 화면 밖으로 사라짐 | `offsetof(Vertex, ...)` 및 `StrideInBytes == sizeof(Vertex)` 확인 |
| **리소스 배리어 누락** | 검은 화면 또는 디버그 레이어 오류 | `PRESENT`→`RENDER_TARGET` 및 `RENDER_TARGET`→`PRESENT` 짝 확인 |
| **NDC 범위 초과** | 삼각형이 화면 밖에 있음 | `x, y`가 `[-1, 1]`, `z`가 `[0, 1]` 범위 안인지 확인 |

> **팁**: `ClearRenderTargetView`로 **눈에 잘 띄는 배경색(예: 남색 또는 마젠타)**을 먼저 칠하세요. 배경색조차 안 보이면 스왑 체인/RTV/Present 문제이고, 배경색은 보이는데 삼각형만 안 보이면 파이프라인/정점/컬링 문제로 원인을 즉시 반으로 좁힐 수 있습니다.

---

## 요약

- **PSO(`ID3D12PipelineState`)**는 셰이더, 루트 시그니처, 입력 레이아웃, 블렌드/래스터라이저/깊이 상태를 하나로 묶어 드라이버가 사전 컴파일하는 불변 객체입니다.
- 정점 구조체와 HLSL `VSInput`은 `D3D12_INPUT_ELEMENT_DESC`의 시맨틱 이름과 `offsetof` 오프셋으로 정확히 매핑해야 합니다.
- `D3D12_VERTEX_BUFFER_VIEW`와 `D3D12_INDEX_BUFFER_VIEW`는 디스크립터 힙을 거치지 않고 커맨드 리스트에 직접 전달할 수 있습니다.
- 뷰포트와 시저 렉트는 동적 상태이므로 커맨드 리스트를 `Reset`한 뒤 매 프레임 다시 설정해야 합니다.
- 기본 `CullMode = BACK` 환경에서 삼각형이 보이지 않을 때는 시계 방향(CW) 감기 순서와 `SampleMask = UINT_MAX`를 가장 먼저 점검하세요.

---

## 연습문제

1. **PSO 재사용 이해**: 창 크기가 `1280x720`에서 `1920x1080`으로 바뀌었습니다. 이때 PSO를 다시 생성해야 하는지 여부와 그 이유를 설명하세요.
2. **인덱스 버퍼 설계**: 정점 5개와 인덱스 버퍼(`DXGI_FORMAT_R16_UINT`)를 사용해 화면 중앙의 오각형을 **시계 방향(CW) 삼각형 리스트**로 구성하는 정점·인덱스 배열을 작성해 보세요.
3. **와이어프레임 모드**: 삼각형의 외곽선만 그리도록 `MakeDefaultRasterizerDesc()`를 수정하는 방법을 설명하고, `CullMode`와 `FillMode`를 어떻게 조합해야 앞면/뒷면 선이 모두 보이는지 답하세요.
4. **루트 상수 애니메이션**: `RenderFrame()`에서 `time` 변수(초 단위)를 이용해 삼각형이 화면 안에서 원형 궤도로 움직이도록 `DrawConstants.Offset`을 `std::cos(time)`, `std::sin(time)`으로 갱신해 보세요.
5. **디버깅 시나리오**: `ClearRenderTargetView`로 남색 배경은 정상 출력되지만 삼각형이 보이지 않고 디버그 레이어에는 오류가 없습니다. 가장 가능성 높은 원인 3가지를 제시하세요.

---

📖 [◀ 이전: 6장. HLSL 셰이더와 루트 시그니처](ch06-HLSL셰이더와루트시그니처.md) | [목차](00-목차.md) | [다음: 8장. 디스크립터와 디스크립터 힙 ▶](ch08-디스크립터와디스크립터힙.md)
