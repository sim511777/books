# 6장. HLSL 셰이더와 루트 시그니처

📖 [◀ 이전: 5장. 리소스 배리어와 메모리 힙](ch05-리소스배리어와메모리힙.md) | [목차](00-목차.md) | [다음: 7장. 파이프라인 상태 객체(PSO)와 첫 삼각형 ▶](ch07-PSO와첫삼각형.md)

---

5장에서 GPU 메모리 힙과 리소스 배리어를 통해 데이터를 GPU에 안전하게 배치하는 방법을 익혔습니다. 이제 그 데이터를 실제로 가공해 화면의 픽셀 색상으로 바꿀 **HLSL 셰이더(Shader)**와, 셰이더가 어떤 리소스에 접근할지 약속하는 **루트 시그니처(Root Signature)**를 다룹니다.

루트 시그니처를 처음 접하면 복잡해 보이지만, C++의 **함수 선언(시그니처)**과 똑같다고 생각하면 단번에 이해됩니다. 셰이더가 함수 본문이라면, 루트 시그니처는 "이 함수는 0번 매개변수로 상수 4개를, 1번 매개변수로 텍스처 테이블을 받는다"고 정의하는 인터페이스입니다.

이 장에서는 다음 핵심 내용을 다룹니다.

- Shader Model 6.x와 DXC(`dxc.exe` / `IDxcCompiler3`) 컴파일 방식
- 첫 삼각형을 위한 HLSL 버텍스·픽셀 셰이더 구조와 시맨틱
- 루트 시그니처의 3가지 루트 파라미터(Root Constants, Root Descriptor, Descriptor Table)
- 64 DWORD 용량 제한과 비용 트레이드오프, Static Sampler 활용
- C++20으로 루트 시그니처 직렬화 및 생성하기

---

## 6.1 Shader Model 6.x와 DXC 컴파일러

Direct3D 11 시절에는 `fxc.exe`와 `D3DCompileFromFile`을 사용해 DXBC 바이트코드(Shader Model 5.0 이하)를 생성했습니다. 하지만 현대 Direct3D 12는 LLVM/Clang 기반의 **DXC(DirectX Shader Compiler)**가 생성하는 **DXIL** 바이트코드(Shader Model 6.0~6.8+)를 표준으로 사용합니다.

| 구분 | FXC (레거시) | DXC (현대 표준) |
| :--- | :--- | :--- |
| 출력 포맷 | DXBC | DXIL (LLVM IR 기반) |
| 지원 Shader Model | SM 5.1 이하 | SM 6.0 이상 (웨이브 인트린식, 레이트레이싱, 메시 셰이더 등) |
| 도구 / API | `fxc.exe`, `D3DCompileFromFile` | `dxc.exe`, `dxcapi.h` (`IDxcCompiler3`) |
| 최적화 및 유지보수 | 사실상 유지보수 종료 | Microsoft 및 GPU 벤더가 활발히 개발 |

### 오프라인 컴파일 vs 런타임 컴파일

실무에서는 크게 두 가지 방식으로 셰이더를 컴파일합니다.

1. **오프라인(빌드 타임) 컴파일**: CMake나 Visual Studio 빌드 단계에서 `dxc.exe`를 호출해 `.cso`(Compiled Shader Object) 바이너리를 생성합니다. 실행 파일 시작 속도가 빠르고 문법 오류를 빌드 시점에 바로 잡을 수 있습니다.
2. **런타임 컴파일**: 앱 실행 중 `IDxcCompiler3`로 `.hlsl`을 직접 컴파일합니다. 개발 중 셰이더 핫 리로드(Hot Reload)를 구현할 때 매우 편리합니다.

### CMake에서 `dxc.exe`로 SM 6.0 컴파일하기

Windows SDK에 포함된 `dxc.exe`를 터미널이나 CMake 커스텀 명령으로 실행할 수 있습니다.

```bash
# 버텍스 셰이더(vs_6_0) -> .cso
dxc.exe -T vs_6_0 -E VSMain -Zi -Od -Fo shaders/BasicVS.cso shaders/Basic.hlsl

# 픽셀 셰이더(ps_6_0) -> .cso
dxc.exe -T ps_6_0 -E PSMain -Zi -Od -Fo shaders/BasicPS.cso shaders/Basic.hlsl
```

주요 옵션은 다음과 같습니다.
- `-T`: 타깃 프로파일 (`vs_6_0`, `ps_6_0`, `cs_6_0` 등)
- `-E`: 진입점(Entry Point) 함수 이름
- `-Zi -Od`: 디버그 정보 포함 및 최적화 끄기(PIX 디버깅용, 릴리스에서는 `-O3` 권장)
- `-Fo`: 출력 `.cso` 파일 경로
- `-Qembed_debug`: 디버그 정보를 DXIL 내부에 포함해 PIX에서 소스 줄 단위로 추적 가능

### C++20에서 `IDxcCompiler3`로 런타임 컴파일하기

`dxcompiler.lib`를 링크하고 `<dxcapi.h>`를 포함하면 C++ 코드에서 직접 SM 6.x 셰이더를 컴파일할 수 있습니다.

```cpp
#include <d3d12.h>
#include <dxcapi.h>
#include <wrl/client.h>
#include <string>
#include <vector>
#include <stdexcept>

using Microsoft::WRL::ComPtr;

ComPtr<IDxcBlob> CompileShaderDXC(
    const std::wstring& filePath,
    const std::wstring& entryPoint,
    const std::wstring& targetProfile,
    bool enableDebug = true)
{
    ComPtr<IDxcUtils> utils;
    ComPtr<IDxcCompiler3> compiler;
    ThrowIfFailed(DxcCreateInstance(CLSID_DxcUtils, IID_PPV_ARGS(&utils)),
                  "DxcCreateInstance(Utils) failed");
    ThrowIfFailed(DxcCreateInstance(CLSID_DxcCompiler, IID_PPV_ARGS(&compiler)),
                  "DxcCreateInstance(Compiler) failed");

    ComPtr<IDxcIncludeHandler> includeHandler;
    ThrowIfFailed(utils->CreateDefaultIncludeHandler(&includeHandler),
                  "CreateDefaultIncludeHandler failed");

    ComPtr<IDxcBlobEncoding> sourceBlob;
    ThrowIfFailed(utils->LoadFile(filePath.c_str(), nullptr, &sourceBlob),
                  "LoadFile failed");

    DxcBuffer sourceBuffer{};
    sourceBuffer.Ptr      = sourceBlob->GetBufferPointer();
    sourceBuffer.Size     = sourceBlob->GetBufferSize();
    sourceBuffer.Encoding = DXC_CP_UTF8;

    std::vector<LPCWSTR> args = {
        filePath.c_str(),
        L"-E", entryPoint.c_str(),
        L"-T", targetProfile.c_str(),
        L"-HV", L"2021", // HLSL 2021 문법 사용
    };
    if (enableDebug)
    {
        args.push_back(L"-Zi");
        args.push_back(L"-Od");
        args.push_back(L"-Qembed_debug");
    }
    else
    {
        args.push_back(L"-O3");
    }

    ComPtr<IDxcResult> result;
    ThrowIfFailed(compiler->Compile(
        &sourceBuffer,
        args.data(),
        static_cast<UINT32>(args.size()),
        includeHandler.Get(),
        IID_PPV_ARGS(&result)), "DXC Compile failed");

    ComPtr<IDxcBlobUtf8> errors;
    result->GetOutput(DXC_OUT_ERRORS, IID_PPV_ARGS(&errors), nullptr);
    if (errors && errors->GetStringLength() > 0)
    {
        OutputDebugStringA(errors->GetStringPointer());
    }

    HRESULT status = S_OK;
    ThrowIfFailed(result->GetStatus(&status), "DXC GetStatus failed");
    if (FAILED(status))
    {
        throw std::runtime_error("HLSL compilation failed. Check debug output.");
    }

    ComPtr<IDxcBlob> shaderBlob;
    ThrowIfFailed(result->GetOutput(DXC_OUT_OBJECT, IID_PPV_ARGS(&shaderBlob), nullptr),
                  "DXC GetOutput(OBJECT) failed");
    return shaderBlob;
}
```

> **참고**: `IDxcBlob`은 `GetBufferPointer()`와 `GetBufferSize()`를 제공하므로 7장에서 다룰 `D3D12_SHADER_BYTECODE`에 그대로 넘길 수 있습니다. 오프라인으로 빌드한 `.cso` 파일을 사용할 때는 `std::ifstream`으로 바이너리 바이트를 읽어 `std::vector<std::byte>`에 담기만 하면 됩니다.

---

## 6.2 버텍스·픽셀 셰이더 작성

다음은 7장에서 첫 삼각형을 그릴 때 바로 사용할 `Basic.hlsl`입니다. 정점 버퍼로부터 위치(`POSITION`)와 색상(`COLOR`)을 입력받아 클립 공간 위치(`SV_POSITION`)와 보간된 색상을 출력하고, 픽셀 셰이더에서 최종 렌더 타깃 색상(`SV_TARGET`)으로 내보냅니다.

```hlsl
// shaders/Basic.hlsl

struct VSInput
{
    float3 Position : POSITION;
    float4 Color    : COLOR;
};

struct PSInput
{
    float4 Position : SV_POSITION;
    float4 Color    : COLOR;
};

// 루트 상수로 전달받는 간단한 변환/틴트 데이터 (선택 사항)
struct DrawConstants
{
    float2 Offset;
    float  Scale;
    float  Padding;
    float4 Tint;
};

ConstantBuffer<DrawConstants> gDraw : register(b0, space0);

PSInput VSMain(VSInput input)
{
    PSInput output;
    float2 transformed = input.Position.xy * gDraw.Scale + gDraw.Offset;
    output.Position = float4(transformed, input.Position.z, 1.0f);
    output.Color    = input.Color * gDraw.Tint;
    return output;
}

float4 PSMain(PSInput input) : SV_TARGET
{
    return input.Color;
}
```

### 시맨틱(Semantic)과 레지스터 공간(Register Space)

- `POSITION`, `COLOR` 같은 일반 시맨틱은 C++의 **입력 레이아웃(Input Layout)**과 이름을 맞춰 정점 버퍼의 각 필드를 연결합니다.
- `SV_`로 시작하는 **시스템 값(System Value)** 시맨틱은 파이프라인의 고정 기능 단계가 해석합니다. `SV_POSITION`은 래스터라이저가 사용할 클립 공간 좌표이고, `SV_TARGET`은 출력 병합기(OM)가 기록할 0번 렌더 타깃 색상입니다.
- `register(b0, space0)`에서 알파벳은 리소스 종류를 뜻합니다.
  - `b`: 상수 버퍼(CBV)
  - `t`: 셰이더 리소스(SRV — 텍스처, 구조화 버퍼)
  - `u`: 순서 비보장 접근(UAV — 컴퓨트 쓰기 버퍼/텍스처)
  - `s`: 샘플러(Sampler)
- `space0`, `space1`은 같은 종류의 레지스터 번호(`t0` 등)가 겹치지 않도록 분리하는 이름 공간(Namespace)입니다. Bindless 배열(`Texture2D gTex[] : register(t0, space1);`)을 쓸 때 특히 유용합니다.

---

## 6.3 루트 시그니처(Root Signature)의 설계 원칙

셰이더가 어떤 `b`, `t`, `u`, `s` 레지스터를 사용하는지 정해졌다면, GPU에 "이 레지스터들에 데이터를 어떻게 바인딩할 것인가"를 알려주는 객체가 **`ID3D12RootSignature`**입니다.

루트 시그니처는 **최대 64 DWORD(256바이트)**의 고정 크기를 갖는 매우 작은 메모리 구조입니다. 덕분에 드로우 콜마다 변경되는 파라미터를 커맨드 버퍼에 인라인으로 빠르게 기록할 수 있습니다.

### 3가지 루트 파라미터 비교

루트 시그니처의 각 슬롯(Root Parameter)은 다음 세 가지 중 하나로 정의됩니다.

| 파라미터 유형 | 크기(비용) | 간접 참조 | 최대 적합 대상 | 설정 메서드(Graphics) |
| :--- | :--- | :--- | :--- | :--- |
| **Root Constants** (32-bit 값) | 값 1개당 1 DWORD | 없음(0회) | 드로우별 작은 값(행렬 인덱스, 오프셋, 시간, 색상 틴트) | `SetGraphicsRoot32BitConstants` |
| **Root Descriptor** (CBV/SRV/UAV) | 2 DWORD (GPU 가상 주소 64비트) | 1회 | 프레임/오브젝트별 상수 버퍼(CBV), 자주 바뀌는 Raw/Structured 버퍼 | `SetGraphicsRootConstantBufferView` 등 |
| **Descriptor Table** | 1 DWORD (힙 오프셋) | 2회 | 다수의 텍스처(SRV), 샘플러, UAV 묶음 | `SetGraphicsRootDescriptorTable` |

> **참고**: Root Descriptor로는 **텍스처 SRV/UAV나 샘플러를 직접 바인딩할 수 없습니다.** GPU 가상 주소로 직접 참조할 수 있는 버퍼 계열(CBV 및 Raw/Structured Buffer SRV/UAV)만 허용됩니다. 텍스처와 샘플러는 반드시 **디스크립터 테이블**(또는 정적 샘플러)을 거쳐야 합니다.

### 설계 황금률: "자주 바뀌는 것을 앞(낮은 슬롯)에 두라"

드라이버는 루트 파라미터가 바뀔 때 내부적으로 루트 인자 버전을 관리합니다. 따라서 다음 원칙을 지키면 CPU·GPU 오버헤드를 모두 줄일 수 있습니다.

1. **가장 작고 빠르게 변하는 데이터**는 Root Constants로 넣습니다(예: 1~4개의 32-bit 값). 단, 64 DWORD 예산을 초과하지 않도록 아껴 씁니다.
2. **프레임/패스마다 바뀌는 상수 버퍼**는 Root CBV(2 DWORD)로 두어 디스크립터 힙 갱신을 피합니다.
3. **여러 텍스처와 샘플러**는 변경 빈도별로 디스크립터 테이블을 나눕니다(예: 프레임 전역 텍스처 테이블 vs 재질별 텍스처 테이블).
4. **불변하는 샘플러 설정**(예: Linear Wrap, Point Clamp, Anisotropic)은 디스크립터 힙 슬롯을 아끼기 위해 **Static Sampler**로 루트 시그니처에 직접 박아 넣습니다.

---

## 6.4 루트 시그니처 생성하기 (C++20)

앞의 `Basic.hlsl`은 `b0` 상수 버퍼(`DrawConstants`, `float` 8개 = 32바이트 = 8 DWORD)만 사용합니다. 따라서 0번 루트 파라미터를 **Root Constants(8개 32-bit 값)**로 정의하면 디스크립터 힙 없이도 즉시 상수 데이터를 넘길 수 있습니다!

아래 예제는 Root Constants(슬롯 0)와 향후 텍스처 확장을 위한 Static Sampler를 포함하는 루트 시그니처를 순수 SDK 구조체로 직렬화하고 생성하는 코드입니다.

```cpp
#include <d3d12.h>
#include <wrl/client.h>
#include <array>
#include <stdexcept>

using Microsoft::WRL::ComPtr;

ComPtr<ID3D12RootSignature> CreateBasicRootSignature(ID3D12Device* device)
{
    // 슬롯 0: b0, space0에 매핑되는 8개의 32-bit 루트 상수 (DrawConstants)
    D3D12_ROOT_PARAMETER rootParams[1]{};
    rootParams[0].ParameterType            = D3D12_ROOT_PARAMETER_TYPE_32BIT_CONSTANTS;
    rootParams[0].Constants.ShaderRegister = 0; // b0
    rootParams[0].Constants.RegisterSpace  = 0; // space0
    rootParams[0].Constants.Num32BitValues = 8; // float2 + float + float + float4 = 8개
    rootParams[0].ShaderVisibility         = D3D12_SHADER_VISIBILITY_VERTEX;

    // 정적 샘플러 예시 (s0, space0): 선형 필터 + Wrap 모드
    D3D12_STATIC_SAMPLER_DESC staticSampler{};
    staticSampler.Filter           = D3D12_FILTER_MIN_MAG_MIP_LINEAR;
    staticSampler.AddressU         = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
    staticSampler.AddressV         = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
    staticSampler.AddressW         = D3D12_TEXTURE_ADDRESS_MODE_WRAP;
    staticSampler.MipLODBias       = 0.0f;
    staticSampler.MaxAnisotropy    = 1;
    staticSampler.ComparisonFunc   = D3D12_COMPARISON_FUNC_ALWAYS;
    staticSampler.BorderColor      = D3D12_STATIC_BORDER_COLOR_OPAQUE_BLACK;
    staticSampler.MinLOD           = 0.0f;
    staticSampler.MaxLOD           = D3D12_FLOAT32_MAX;
    staticSampler.ShaderRegister   = 0; // s0
    staticSampler.RegisterSpace    = 0;
    staticSampler.ShaderVisibility = D3D12_SHADER_VISIBILITY_PIXEL;

    D3D12_ROOT_SIGNATURE_DESC rootSigDesc{};
    rootSigDesc.NumParameters     = 1;
    rootSigDesc.pParameters       = rootParams;
    rootSigDesc.NumStaticSamplers = 1;
    rootSigDesc.pStaticSamplers   = &staticSampler;
    // 입력 어셈블러(IA)를 사용하므로 반드시 ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT 지정
    rootSigDesc.Flags =
        D3D12_ROOT_SIGNATURE_FLAG_ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT |
        D3D12_ROOT_SIGNATURE_FLAG_DENY_HULL_SHADER_ROOT_ACCESS |
        D3D12_ROOT_SIGNATURE_FLAG_DENY_DOMAIN_SHADER_ROOT_ACCESS |
        D3D12_ROOT_SIGNATURE_FLAG_DENY_GEOMETRY_SHADER_ROOT_ACCESS;

    ComPtr<ID3DBlob> serializedBlob;
    ComPtr<ID3DBlob> errorBlob;
    HRESULT hr = D3D12SerializeRootSignature(
        &rootSigDesc,
        D3D_ROOT_SIGNATURE_VERSION_1,
        &serializedBlob,
        &errorBlob);

    if (errorBlob)
    {
        OutputDebugStringA(static_cast<const char*>(errorBlob->GetBufferPointer()));
    }
    ThrowIfFailed(hr, "D3D12SerializeRootSignature failed");

    ComPtr<ID3D12RootSignature> rootSignature;
    ThrowIfFailed(device->CreateRootSignature(
        0,
        serializedBlob->GetBufferPointer(),
        serializedBlob->GetBufferSize(),
        IID_PPV_ARGS(&rootSignature)),
        "CreateRootSignature failed");

    return rootSignature;
}
```

### `D3D12_ROOT_SIGNATURE_FLAGS` 최적화 팁

- **`ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT`**: 정점 버퍼/입력 레이아웃을 사용하는 일반 그래픽스 파이프라인이라면 **반드시** 설정해야 합니다. 빠뜨리면 PSO 생성이 실패합니다.
- **`DENY_*_ROOT_ACCESS`**: 사용하지 않는 셰이더 스테이지(Hull, Domain, Geometry 등)의 루트 접근을 차단하면 드라이버가 내부 리소스 추적 범위를 줄여 최적화할 수 있습니다.
- `ShaderVisibility` 역시 `ALL` 대신 실제로 참조하는 스테이지(`VERTEX`, `PIXEL` 등)로 좁혀 지정하는 것이 좋습니다.

### Root Signature 1.1과 `DATA_STATIC` 힌트

실제 상용 엔진에서는 `D3D12_VERSIONED_ROOT_SIGNATURE_DESC`(버전 1.1)를 사용해 디스크립터와 데이터의 **불변성(Volatility)**을 드라이버에 알려줍니다. 예를 들어 텍스처를 한 번 올린 뒤 바뀌지 않는다면 `D3D12_DESCRIPTOR_RANGE_FLAG_DATA_STATIC`을 지정해 GPU가 불필요한 캐시 재검증을 건너뛰게 할 수 있습니다. 단, GPU 실행 중에 실제로 데이터가 바뀌면 정의되지 않은 동작(UB)이 발생하므로 주의해야 합니다.

---

## 6.5 드로우 시점에 루트 시그니처와 상수 바인딩하기

생성한 루트 시그니처는 커맨드 리스트에 기록된 그래픽스 명령의 "매개변수 계약"이 됩니다. 따라서 `SetPipelineState`와 함께 `SetGraphicsRootSignature`를 반드시 먼저 호출해야 합니다.

```cpp
struct DrawConstants
{
    float Offset[2];
    float Scale;
    float Padding;
    float Tint[4];
};

// 프레임 기록 중
cmdList->SetGraphicsRootSignature(rootSignature.Get());
cmdList->SetPipelineState(pipelineState.Get());

const DrawConstants constants{
    .Offset  = {0.0f, 0.0f},
    .Scale   = 1.0f,
    .Padding = 0.0f,
    .Tint    = {1.0f, 1.0f, 1.0f, 1.0f},
};
cmdList->SetGraphicsRoot32BitConstants(0, 8, &constants, 0);
```

> **주의**: `SetGraphicsRootSignature`를 호출해 루트 시그니처가 변경되면 **이전에 바인딩해 둔 모든 루트 파라미터 값은 무효화**됩니다. 따라서 새 루트 시그니처를 설정한 뒤에는 해당 시그니처가 요구하는 파라미터를 다시 바인딩해야 합니다.

---

## 요약

- 현대 Direct3D 12는 LLVM 기반 **DXC** 컴파일러와 **DXIL**(Shader Model 6.x) 바이트코드를 표준으로 사용합니다.
- 빌드 타임 `.cso` 컴파일은 시작 속도와 안정성에 유리하며, `IDxcCompiler3` 런타임 컴파일은 핫 리로드에 유리합니다.
- **루트 시그니처**는 셰이더에 전달하는 리소스의 계약(최대 64 DWORD)이며, Root Constants(1 DWORD/값), Root Descriptor(2 DWORD), Descriptor Table(1 DWORD) 세 가지 유형으로 구성됩니다.
- 변경 빈도가 높은 작은 데이터는 Root Constants, 버퍼는 Root Descriptor, 텍스처/샘플러 묶음은 Descriptor Table과 Static Sampler로 배치하는 것이 효율적입니다.
- 입력 레이아웃을 쓰는 그래픽스 파이프라인에는 `D3D12_ROOT_SIGNATURE_FLAG_ALLOW_INPUT_ASSEMBLER_INPUT_LAYOUT` 플래그를 반드시 포함해야 합니다.

---

## 연습문제

1. **용량 계산**: 어떤 루트 시그니처가 다음 파라미터들을 포함합니다. 총 몇 DWORD를 사용하며 64 DWORD 제한 안에 들어갑니까?
   - 슬롯 0: `float4x4` 행렬 1개를 담는 Root Constants
   - 슬롯 1: 프레임 전역 상수 버퍼(Root CBV)
   - 슬롯 2: 오브젝트 상수 버퍼(Root CBV)
   - 슬롯 3: 텍스처 8개가 들어있는 Descriptor Table
   - 슬롯 4: Static Sampler 2개
2. **레지스터 매칭 오류**: HLSL에서는 `ConstantBuffer<DrawConstants> gDraw : register(b0, space1);`로 선언했는데, C++ 루트 시그니처는 `RegisterSpace = 0`으로 설정했습니다. 어떤 단계(컴파일, PSO 생성, 드로우)에서 오류가 발생합니까?
3. **DXC vs FXC**: 레거시 FXC에서 DXC(Shader Model 6.x)로 전환할 때 얻을 수 있는 기술적 이점을 2가지 이상 설명하세요.
4. **Root Descriptor 제약**: `Texture2D`를 Root SRV(`D3D12_ROOT_PARAMETER_TYPE_SRV`)로 직접 바인딩할 수 없는 이유와 올바른 대안을 설명하세요.
5. **실습**: 본문의 `CreateBasicRootSignature`를 확장해 `t0, space0`에 1개의 SRV를 받는 **디스크립터 테이블**(`D3D12_ROOT_PARAMETER_TYPE_DESCRIPTOR_TABLE`)을 슬롯 1에 추가해 보세요.

---

📖 [◀ 이전: 5장. 리소스 배리어와 메모리 힙](ch05-리소스배리어와메모리힙.md) | [목차](00-목차.md) | [다음: 7장. 파이프라인 상태 객체(PSO)와 첫 삼각형 ▶](ch07-PSO와첫삼각형.md)
