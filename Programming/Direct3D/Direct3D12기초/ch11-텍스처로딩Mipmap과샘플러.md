# 11장. 텍스처 로딩, Mipmap과 샘플러

📖 [◀ 이전: 10장. 깊이·스텐실 버퍼와 창 크기 변경](ch10-깊이스텐실과창크기변경.md) | [목차](00-목차.md) | [다음: 12장. 조명 모델: Blinn-Phong과 PBR 입문 ▶](ch12-조명모델BlinnPhong과PBR입문.md)

---

10장까지 우리는 깊이 테스트를 통해 3D 물체를 올바른 앞뒤 순서로 그릴 수 있게 되었습니다. 하지만 단색 정점 컬러만으로는 사실적인 나무, 금속, 벽돌 표면을 표현하기 어렵습니다. 이 장에서는 이미지 데이터를 GPU 메모리에 효율적으로 올리는 **텍스처 업로드 파이프라인(`DEFAULT` + `UPLOAD` 힙)**, 셰이더에서 읽을 수 있게 만드는 **SRV(Shader Resource View)**, 원거리 앨리어싱을 줄이는 **Mipmap**, 그리고 **정적 샘플러(Static Sampler)와 이방성 필터링(Anisotropic Filtering)**을 다룹니다.

Direct3D 12에서는 텍스처의 메모리 정렬과 리소스 상태 전환을 개발자가 직접 책임져야 합니다. 이 장의 원리를 익혀 두면 이후 PBR 재질 텍스처(알베도, 노멀, 러프니스, 메탈릭)와 그림자 맵도 일관된 방식으로 다룰 수 있습니다.

---

## 11.1 텍스처 리소스와 CPU→GPU 업로드 원리

### 왜 텍스처를 `UPLOAD` 힙에 직접 두지 않을까요?

GPU가 텍스처를 빠르게 샘플링하려면 하드웨어 캐시에 친화적인 불투명(Swizzled/Tiled) 레이아웃인 `D3D12_TEXTURE_LAYOUT_UNKNOWN` 상태로 **`D3D12_HEAP_TYPE_DEFAULT`** 힙(전용 VRAM)에 배치해야 합니다. CPU는 `DEFAULT` 힙에 직접 접근할 수 없으므로, 다음 3단계를 거쳐 업로드합니다.

1. GPU 전용 텍스처(`DEFAULT` 힙, 초기 상태 `COPY_DEST` 또는 `COMMON`)를 생성합니다.
2. 임시 스테이징 버퍼(`UPLOAD` 힙, `GENERIC_READ` 상태)를 생성하고, 정렬 규칙에 맞춰 CPU 메모리에서 픽셀 데이터를 복사합니다.
3. 커맨드 리스트에 `CopyTextureRegion` 명령을 기록해 GPU가 `UPLOAD` 버퍼에서 `DEFAULT` 텍스처로 복사하도록 하고, 복사가 끝나면 리소스 배리어로 **`D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE`** 상태로 전환합니다.

> **중요**: `UPLOAD` 스테이징 버퍼는 `ExecuteCommandLists`를 호출한 직후 해제하면 안 됩니다! GPU가 복사 명령을 완전히 끝낼 때까지(펜스 신호 완료까지) 살아 있어야 합니다.

### 행 피치(Row Pitch) 256바이트 정렬

D3D12에서 `CopyTextureRegion`으로 버퍼를 텍스처에 복사할 때, **각 행(row)의 바이트 크기(`Footprint.RowPitch`)는 반드시 `D3D12_TEXTURE_DATA_PITCH_ALIGNMENT`(256바이트)의 배수**여야 합니다. 또한 밉맵 레벨 등 서브리소스 시작 오프셋은 `D3D12_TEXTURE_DATA_PLACEMENT_ALIGNMENT`(512바이트)의 배수여야 합니다.

예를 들어 100×100 RGBA8(픽셀당 4바이트) 텍스처라면 원본 한 줄은 `400`바이트이지만, `UPLOAD` 버퍼 안에서는 `512`바이트(256의 배수) 간격으로 한 줄씩 배치해야 합니다. 이 복잡한 계산을 직접 하지 않으려면 DirectX 헬퍼 헤더(`d3dx12.h`)의 `UpdateSubresources` 함수를 사용하거나, `GetCopyableFootprints` API로 정확한 풋프린트를 얻어 복사합니다.

### 표준 D3D12 API만으로 구현하는 텍스처 업로드 예제

아래 코드는 외부 헬퍼(`d3dx12.h`)에 의존하지 않고, 순수 D3D12 API(`GetCopyableFootprints` + `CopyTextureRegion`)로 2D RGBA8 텍스처를 생성·업로드하는 실전 함수입니다.

```cpp
#include <d3d12.h>
#include <wrl/client.h>
#include <cassert>
#include <cstdint>
#include <cstring>
#include <vector>

struct UploadedTexture
{
    Microsoft::WRL::ComPtr<ID3D12Resource> Resource;     // DEFAULT 힙
    Microsoft::WRL::ComPtr<ID3D12Resource> UploadBuffer; // GPU 완료 시까지 유지
};

UploadedTexture CreateAndUploadTexture2D(
    ID3D12Device* device,
    ID3D12GraphicsCommandList* cmdList,
    UINT width,
    UINT height,
    DXGI_FORMAT format,
    const std::uint8_t* pixelData,
    UINT srcRowPitch)
{
    UploadedTexture result{};

    // 1. DEFAULT 힙에 텍스처 리소스 생성
    D3D12_RESOURCE_DESC texDesc{};
    texDesc.Dimension = D3D12_RESOURCE_DIMENSION_TEXTURE2D;
    texDesc.Width = width;
    texDesc.Height = height;
    texDesc.DepthOrArraySize = 1;
    texDesc.MipLevels = 1;
    texDesc.Format = format;
    texDesc.SampleDesc.Count = 1;
    texDesc.Layout = D3D12_TEXTURE_LAYOUT_UNKNOWN;
    texDesc.Flags = D3D12_RESOURCE_FLAG_NONE;

    D3D12_HEAP_PROPERTIES defaultHeap{};
    defaultHeap.Type = D3D12_HEAP_TYPE_DEFAULT;

    HRESULT hr = device->CreateCommittedResource(
        &defaultHeap,
        D3D12_HEAP_FLAG_NONE,
        &texDesc,
        D3D12_RESOURCE_STATE_COPY_DEST,
        nullptr,
        IID_PPV_ARGS(&result.Resource));
    assert(SUCCEEDED(hr));

    // 2. 필요한 업로드 버퍼 크기 및 256바이트 정렬 풋프린트 계산
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT footprint{};
    UINT numRows = 0;
    UINT64 rowSizeInBytes = 0;
    UINT64 totalUploadSize = 0;

    device->GetCopyableFootprints(
        &texDesc,
        0, 1, 0,
        &footprint,
        &numRows,
        &rowSizeInBytes,
        &totalUploadSize);

    // 3. UPLOAD 스테이징 버퍼 생성
    D3D12_HEAP_PROPERTIES uploadHeap{};
    uploadHeap.Type = D3D12_HEAP_TYPE_UPLOAD;

    D3D12_RESOURCE_DESC bufDesc{};
    bufDesc.Dimension = D3D12_RESOURCE_DIMENSION_BUFFER;
    bufDesc.Width = totalUploadSize;
    bufDesc.Height = 1;
    bufDesc.DepthOrArraySize = 1;
    bufDesc.MipLevels = 1;
    bufDesc.Format = DXGI_FORMAT_UNKNOWN;
    bufDesc.SampleDesc.Count = 1;
    bufDesc.Layout = D3D12_TEXTURE_LAYOUT_ROW_MAJOR;

    hr = device->CreateCommittedResource(
        &uploadHeap,
        D3D12_HEAP_FLAG_NONE,
        &bufDesc,
        D3D12_RESOURCE_STATE_GENERIC_READ,
        nullptr,
        IID_PPV_ARGS(&result.UploadBuffer));
    assert(SUCCEEDED(hr));

    // 4. 행 단위 정렬 복사 (srcRowPitch -> footprint.Footprint.RowPitch)
    std::uint8_t* mapped = nullptr;
    hr = result.UploadBuffer->Map(0, nullptr, reinterpret_cast<void**>(&mapped));
    assert(SUCCEEDED(hr));

    for (UINT row = 0; row < numRows; ++row)
    {
        std::memcpy(
            mapped + footprint.Offset + static_cast<size_t>(row) * footprint.Footprint.RowPitch,
            pixelData + static_cast<size_t>(row) * srcRowPitch,
            static_cast<size_t>(rowSizeInBytes));
    }
    result.UploadBuffer->Unmap(0, nullptr);

    // 5. GPU 복사 명령 기록
    D3D12_TEXTURE_COPY_LOCATION dst{};
    dst.pResource = result.Resource.Get();
    dst.Type = D3D12_TEXTURE_COPY_TYPE_SUBRESOURCE_INDEX;
    dst.SubresourceIndex = 0;

    D3D12_TEXTURE_COPY_LOCATION src{};
    src.pResource = result.UploadBuffer.Get();
    src.Type = D3D12_TEXTURE_COPY_TYPE_PLACED_FOOTPRINT;
    src.PlacedFootprint = footprint;

    cmdList->CopyTextureRegion(&dst, 0, 0, 0, &src, nullptr);

    // 6. 픽셀 셰이더에서 읽을 수 있도록 리소스 상태 전환
    D3D12_RESOURCE_BARRIER barrier{};
    barrier.Type = D3D12_RESOURCE_BARRIER_TYPE_TRANSITION;
    barrier.Transition.pResource = result.Resource.Get();
    barrier.Transition.StateBefore = D3D12_RESOURCE_STATE_COPY_DEST;
    barrier.Transition.StateAfter = D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE;
    barrier.Transition.Subresource = D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES;
    cmdList->ResourceBarrier(1, &barrier);

    return result;
}
```

> **참고**: 여러 밉맵을 가진 텍스처를 올릴 때는 `GetCopyableFootprints`의 세 번째 인자(`NumSubresources`)에 `mipLevels`를 전달하고, 각 서브리소스마다 `CopyTextureRegion`을 반복 호출합니다. Microsoft의 `d3dx12.h`를 쓴다면 `UpdateSubresources`가 내부적으로 이와 동일한 작업을 수행해 줍니다.

---

## 11.2 sRGB 색 공간과 리니어 워크플로

이미지 파일(PNG, JPG 등)의 알베도(색상) 텍스처는 인간의 시각 특성에 맞춰 감마(`~2.2`)가 인코딩된 **sRGB** 공간에 저장되어 있습니다. 반면 조명 계산은 **물리적으로 선형(Linear)** 공간에서 수행해야 정확합니다.

| 텍스처 종류 | 권장 DXGI 포맷 | 이유 |
| :--- | :--- | :--- |
| 알베도 / 디퓨즈(색상) | `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB` | GPU 샘플링 시 자동으로 리니어 공간으로 디코딩 |
| 노멀 맵 | `DXGI_FORMAT_R8G8B8A8_UNORM` | 방향 벡터 데이터이므로 감마 변환하면 왜곡됨 |
| 러프니스 / 메탈릭 / AO | `DXGI_FORMAT_R8_UNORM` 또는 `R8G8B8A8_UNORM` | 물리 파라미터이므로 리니어 유지 필수 |
| 백 버퍼(출력 RTV) | `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB` | 최종 출력 시 자동으로 리니어 → sRGB 인코딩 |

> **팁**: `IDXGISwapChain4`의 플립 모델(`FLIP_DISCARD`) 백 버퍼는 자체적으로 `_SRGB` 포맷으로 생성할 수 없습니다. 대신 스왑 체인은 `DXGI_FORMAT_R8G8B8A8_UNORM`으로 생성하고, **RTV를 만들 때 `D3D12_RENDER_TARGET_VIEW_DESC::Format`에 `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`를 지정**하면 하드웨어가 자동으로 감마 인코딩해 줍니다.

---

## 11.3 SRV(Shader Resource View) 생성과 바인딩

GPU에 올라간 텍스처를 픽셀 셰이더에서 읽으려면 **셰이더 가시(Shader-Visible)** `CBV/SRV/UAV` 디스크립터 힙에 **SRV**를 생성해야 합니다.

```cpp
void CreateTexture2DSRV(
    ID3D12Device* device,
    ID3D12Resource* texture,
    DXGI_FORMAT format,
    UINT mipLevels,
    D3D12_CPU_DESCRIPTOR_HANDLE destCpuHandle)
{
    D3D12_SHADER_RESOURCE_VIEW_DESC srvDesc{};
    srvDesc.Shader4ComponentMapping = D3D12_DEFAULT_SHADER_4_COMPONENT_MAPPING;
    srvDesc.Format = format;
    srvDesc.ViewDimension = D3D12_SRV_DIMENSION_TEXTURE2D;
    srvDesc.Texture2D.MostDetailedMip = 0;
    srvDesc.Texture2D.MipLevels = mipLevels;
    srvDesc.Texture2D.ResourceMinLODClamp = 0.0f;

    device->CreateShaderResourceView(texture, &srvDesc, destCpuHandle);
}
```

커맨드 리스트에서는 `SetDescriptorHeaps`로 셰이더 가시 힙을 먼저 설정한 뒤, 루트 파라미터 인덱스에 맞춰 `SetGraphicsRootDescriptorTable`을 호출해 SRV가 들어 있는 GPU 핸들을 바인딩합니다.

```cpp
ID3D12DescriptorHeap* heaps[] = { m_srvHeap.Get() };
cmdList->SetDescriptorHeaps(_countof(heaps), heaps);

CD3DX12_GPU_DESCRIPTOR_HANDLE texHandle(
    m_srvHeap->GetGPUDescriptorHandleForHeapStart(),
    textureIndex,
    m_cbvSrvUavDescriptorSize);
cmdList->SetGraphicsRootDescriptorTable(2, texHandle); // 루트 슬롯 2 = t0 테이블
```

---

## 11.4 Mipmap과 텍스처 필터링

### Mipmap이 필요한 이유

고해상도 텍스처(예: `1024×1024`)를 멀리 있는 작은 오브젝트에 그대로 매핑하면, 화면의 1픽셀 안에 수백 개의 텍셀(texel)이 들어옵니다. 이때 단 몇 개만 샘플링하면 화면이 심하게 자글거리고 깜박이는 **모아레/앨리어싱 현상**이 발생합니다. 게다가 큰 텍스처를 띄엄띄엄 읽으므로 GPU 텍스처 캐시 미스가 폭증해 성능도 크게 떨어집니다.

**Mipmap**은 원본 텍스처를 절반 크기로 연속 축소한 피라미드(`1024×1024` → `512×512` → `256×256` → ... → `1×1`)를 미리 저장해 두는 기법입니다.

- **메모리 오버헤드**: 원본 대비 정확히 약 **33.3%**(1/4 + 1/16 + 1/64 + ... = 1/3)만 추가됩니다.
- **성능 향상**: 멀리 있는 물체는 작은 밉 레벨을 읽으므로 캐시 적중률이 극적으로 올라갑니다.
- **생성 방법**: 실전 엔진에서는 **DDS 파일**에 오프라인 툴(`texconv`, DirectXTex)로 밉맵과 BC7/BC5 블록 압축을 미리 구워 로딩하거나, 런타임에 **컴퓨트 셰이더**(16장)로 밉맵을 생성합니다.

### 필터링 모드 비교

| 필터링 | `D3D12_FILTER` | 특징 |
| :--- | :--- | :--- |
| 포인트(Point / Nearest) | `MIN_MAG_MIP_POINT` | 가장 가까운 텍셀 1개 선택. 픽셀 아트/데이터 텍스처에 적합 |
| 바이리니어(Bilinear) | `MIN_MAG_LINEAR_MIP_POINT` | 인접 4개 텍셀 보간. 밉 경계에서 이음새가 보일 수 있음 |
| 트라이리니어(Trilinear) | `MIN_MAG_MIP_LINEAR` | 인접 2개 밉 레벨에서 각각 바이리니어 샘플링 후 선형 보간 |
| 이방성(Anisotropic) | `ANISOTROPIC` | 비스듬한 각도(도로, 바닥 등)에서 텍스처가 흐릿해지는 현상을 해결 (`MaxAnisotropy` 최대 16) |

---

## 11.5 정적 샘플러(Static Sampler)와 어드레싱 모드

Direct3D 12에서는 텍스처 샘플링 방식(`D3D12_SAMPLER_DESC`)을 별도의 Sampler 디스크립터 힙에 넣지 않고도, **루트 시그니처 안에 정적 샘플러(Static Sampler)로 직접 내장**할 수 있습니다. 정적 샘플러는 디스크립터 힙을 소모하지 않고 루트 시그니처 바인딩 비용도 줄여 주므로 대부분의 고정 샘플링 규칙에 권장됩니다.

### 주요 어드레싱 모드 (`UV`가 `[0, 1]` 범위를 벗어날 때)

- **`WRAP`**: 타일링처럼 반복합니다 (`1.3 → 0.3`). 벽돌, 잔디, 도로에 사용합니다.
- **`CLAMP`**: 경계 픽셀 색을 늘려 유지합니다 (`1.3 → 1.0`). UI, 스카이박스, 후처리에 사용합니다.
- **`MIRROR`**: 경계를 기준으로 거울처럼 반전하며 반복합니다.
- **`BORDER`**: 지정한 고정 색상(`StaticBorderColor`)을 반환합니다. 섀도우 맵 경계 밖을 "그림자 없음(1.0)"으로 처리할 때 유용합니다.

```cpp
std::array<D3D12_STATIC_SAMPLER_DESC, 2> GetStaticSamplers()
{
    D3D12_STATIC_SAMPLER_DESC linearWrap{};
    linearWrap.Filter = D3D12_FILTER_MIN_MAG_MIP_LINEAR;
    linearWrap.AddressU = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
    linearWrap.AddressV = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
    linearWrap.AddressW = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
    linearWrap.MipLODBias = 0.0f;
    linearWrap.MaxAnisotropy = 1;
    linearWrap.ComparisonFunc = D3D12_COMPARISON_FUNC_ALWAYS;
    linearWrap.BorderColor = D3D12_STATIC_BORDER_COLOR_TRANSPARENT_BLACK;
    linearWrap.MinLOD = 0.0f;
    linearWrap.MaxLOD = D3D12_FLOAT32_MAX;
    linearWrap.ShaderRegister = 0; // s0
    linearWrap.RegisterSpace = 0;
    linearWrap.ShaderVisibility = D3D12_SHADER_VISIBILITY_PIXEL;

    D3D12_STATIC_SAMPLER_DESC anisotropicWrap = linearWrap;
    anisotropicWrap.Filter = D3D12_FILTER_ANISOTROPIC;
    anisotropicWrap.MaxAnisotropy = 16;
    anisotropicWrap.ShaderRegister = 1; // s1

    return { linearWrap, anisotropicWrap };
}
```

생성한 정적 샘플러 배열은 `D3D12_ROOT_SIGNATURE_DESC`의 `NumStaticSamplers`와 `pStaticSamplers`에 전달하면 됩니다.

---

## 11.6 HLSL 텍스처 샘플링 예제

이제 버텍스 셰이더에서 UV 좌표를 전달하고, 픽셀 셰이더에서 `Texture2D`와 정적 샘플러(`s1`, 이방성 필터링)로 텍스처를 샘플링해 봅시다.

```hlsl
// Textured.hlsl (vs_6_0 / ps_6_0)
cbuffer cbObject : register(b0)
{
    float4x4 gWorld;
    float4x4 gWorldInvTranspose;
};

cbuffer cbPass : register(b1)
{
    float4x4 gView;
    float4x4 gProj;
    float4x4 gViewProj;
    float3   gEyePosW;
    float    gTotalTime;
};

Texture2D    gAlbedoMap     : register(t0);
SamplerState gAnisoSampler  : register(s1);

struct VertexIn
{
    float3 PosL : POSITION;
    float2 UV   : TEXCOORD;
};

struct VertexOut
{
    float4 PosH : SV_POSITION;
    float2 UV   : TEXCOORD;
};

VertexOut VSMain(VertexIn vin)
{
    VertexOut vout;
    float4 posW = mul(float4(vin.PosL, 1.0f), gWorld);
    vout.PosH = mul(posW, gViewProj);
    vout.UV = vin.UV;
    return vout;
}

float4 PSMain(VertexOut pin) : SV_TARGET
{
    float4 albedo = gAlbedoMap.Sample(gAnisoSampler, pin.UV);
    return albedo;
}
```

> **참고**: `Sample()`은 GPU가 인접 픽셀의 UV 변화율(편미분 `ddx`/`ddy`)을 이용해 알맞은 Mipmap 레벨을 자동 계산하므로 **픽셀 셰이더**에서만 사용할 수 있습니다. 버텍스 셰이더나 컴퓨트 셰이더에서 텍스처를 읽을 때는 명시적으로 밉 레벨을 지정하는 `SampleLevel(sampler, uv, lod)`를 사용해야 합니다.

---

## 요약

- GPU가 빠르게 샘플링할 수 있도록 텍스처는 **`DEFAULT` 힙**에 생성하고, **`UPLOAD` 스테이징 버퍼 + `CopyTextureRegion`**으로 복사한 뒤 `PIXEL_SHADER_RESOURCE` 상태로 전환합니다.
- 업로드 버퍼의 각 행은 반드시 **256바이트(`D3D12_TEXTURE_DATA_PITCH_ALIGNMENT`) 배수**로 정렬해야 하며, `GetCopyableFootprints`를 통해 정확한 풋프린트를 얻습니다.
- 알베도 텍스처는 `_SRGB` 포맷을 사용하고, 노멀/러프니스/메탈릭 같은 데이터 텍스처는 리니어(`_UNORM`) 포맷을 유지해야 합니다.
- **Mipmap**은 약 33%의 추가 메모리로 원거리 앨리어싱을 제거하고 캐시 효율을 높입니다.
- 고정된 샘플링 규칙은 루트 시그니처의 **정적 샘플러(`D3D12_STATIC_SAMPLER_DESC`)**로 정의하고, 바닥이나 비스듬한 표면에는 **이방성 필터링(Anisotropic Filtering)**을 적용하면 선명한 결과를 얻습니다.

---

## 연습문제

1. 코드로 `256×256` 크기의 흑백 체커보드(RGBA8) 픽셀 배열을 생성하고, 이 장의 `CreateAndUploadTexture2D` 함수로 업로드해 큐브의 6면에 매핑해 보세요.
2. `100×100` `RGBA8` 텍스처를 업로드할 때 원본 `srcRowPitch`와 D3D12가 요구하는 `footprint.Footprint.RowPitch`의 차이를 직접 계산해 보세요.
3. 바닥 평면의 UV 범위를 `(0, 0) ~ (10, 10)`으로 늘린 뒤, `AddressU/V`를 `WRAP`과 `CLAMP`로 바꾸었을 때 결과 차이와 `MIN_MAG_MIP_LINEAR` vs `ANISOTROPIC(16)`의 화질 차이를 비교해 보세요.
4. 알베도 텍스처를 `R8G8B8A8_UNORM`으로 잘못 생성했을 때와 `R8G8B8A8_UNORM_SRGB`로 올바르게 생성했을 때 밝기(특히 중간 톤 회색 `0.5`)가 어떻게 달라지는지 설명해 보세요.
5. `UPLOAD` 스테이징 버퍼를 `ExecuteCommandLists` 호출 직후에 해제하면 어떤 문제가 발생하는지, 그리고 프레임 리소스 패턴에서 언제 안전하게 해제할 수 있는지 정리해 보세요.

---

📖 [◀ 이전: 10장. 깊이·스텐실 버퍼와 창 크기 변경](ch10-깊이스텐실과창크기변경.md) | [목차](00-목차.md) | [다음: 12장. 조명 모델: Blinn-Phong과 PBR 입문 ▶](ch12-조명모델BlinnPhong과PBR입문.md)
