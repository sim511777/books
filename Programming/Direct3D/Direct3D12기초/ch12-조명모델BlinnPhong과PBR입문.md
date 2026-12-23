# 12장. 조명 모델: Blinn-Phong과 PBR 입문

📖 [◀ 이전: 11장. 텍스처 로딩, Mipmap과 샘플러](ch11-텍스처로딩Mipmap과샘플러.md) | [목차](00-목차.md) | [다음: 13장. 블렌딩, 래스터라이저 상태와 투명도 ▶](ch13-블렌딩래스터라이저와투명도.md)

---

11장까지 우리는 3D 변환, 깊이 버퍼, 텍스처 매핑을 결합해 선명한 텍스처가 입혀진 3D 오브젝트를 렌더링할 수 있게 되었습니다. 하지만 아직 **빛과 그림자의 상호작용**이 없어 모든 면이 평평한 밝기로 보입니다. 이 장에서는 3D 그래픽스의 핵심인 **법선 벡터와 세 가지 기본 광원(방향광·점광·스포트라이트)**, 고전 실시간 조명의 표준인 **Blinn-Phong 셰이딩**, 그리고 현대 게임 엔진이 채택하는 **물리 기반 렌더링(PBR, Cook-Torrance BRDF)**의 핵심 직관과 HLSL Shader Model 6.x 구현을 배웁니다.

---

## 12.1 법선 벡터와 기본 광원 3종

### 표면 법선(Normal)의 중요성

조명 계산에서 가장 중요한 기하 정보는 표면이 어느 방향을 향하는지 나타내는 단위 벡터인 **법선 벡터 `N`**입니다. 빛이 들어오는 방향을 `L`(표면에서 **광원 쪽을 향하는** 단위 벡터), 카메라 방향을 `V`(표면에서 **카메라 쪽을 향하는** 단위 벡터)라고 정의합니다.

```text
   N (법선)
   ^     L (광원 방향)
   |   /
   |  /   V (카메라 방향)
   | /  /
---+---/-------- 표면
```

> **자주 하는 실수**: 정점 셰이더에서 법선을 월드 공간으로 변환한 뒤, 래스터라이저가 픽셀 단위로 선형 보간하면 법선의 길이가 `1.0`보다 짧아집니다. 따라서 픽셀 셰이더에서 조명 계산을 시작할 때 **반드시 `N = normalize(pin.NormalW);`를 다시 호출**해야 합니다.

### 세 가지 기본 광원

| 광원 | 물리적 비유 | 방향 벡터 `L` | 거리 감쇠(Attenuation) |
| :--- | :--- | :--- | :--- |
| **방향광(Directional Light)** | 태양빛 | 모든 지점에서 동일(`-lightDir`) | 없음 |
| **점광(Point Light)** | 전구, 횃불 | `normalize(lightPos - posW)` | 거리에 따라 감소 |
| **스포트라이트(Spot Light)** | 손전등, 가로등 | `normalize(lightPos - posW)` | 거리 감쇠 + 원뿔 각도 감쇠 |

C++와 HLSL에서 공유할 수 있는 광원 구조체를 16바이트 경계에 맞춰 정의하면 다음과 같습니다.

```cpp
struct alignas(16) LightData
{
    DirectX::XMFLOAT3 Strength{ 1.0f, 1.0f, 1.0f }; // RGB 밝기
    float             FalloffStart = 1.0f;          // 감쇠 시작 거리 (점광/스포트)
    DirectX::XMFLOAT3 Direction{ 0.0f, -1.0f, 0.0f }; // 진행 방향 (방향광/스포트)
    float             FalloffEnd = 20.0f;           // 감쇠 종료 거리
    DirectX::XMFLOAT3 Position{ 0.0f, 5.0f, 0.0f }; // 위치 (점광/스포트)
    float             SpotPower = 16.0f;            // 스포트 원뿔 집중도
};
```

거리 감쇠는 물리적으로 역제곱 법칙(`1 / (d * d)`)을 따르지만, 실시간 엔진에서는 특정 반경(`FalloffEnd`)에서 자연스럽게 `0`으로 떨어지도록 선형 감쇠나 부드러운 윈도잉 함수를 함께 씁니다.

```hlsl
float CalcAttenuation(float d, float falloffStart, float falloffEnd)
{
    return saturate((falloffEnd - d) / max(falloffEnd - falloffStart, 0.0001f));
}
```

---

## 12.2 Blinn-Phong 조명 모델

**Blinn-Phong** 모델은 계산이 가볍고 직관적이어서 오랫동안 실시간 그래픽스의 표준으로 쓰였습니다. 빛의 반사를 세 가지 성분으로 단순화해 더합니다.

```text
최종 색상 = Ambient(환경광) + Diffuse(난반사) + Specular(정반사)
```

1. **Ambient(환경광)**: 직접 빛이 닿지 않는 곳도 완전히 까맣지 않도록 더하는 미세한 상수 빛입니다.
2. **Diffuse(난반사, Lambertian)**: 표면이 빛을 정면으로 받을수록 밝아집니다. 밝기는 `max(dot(N, L), 0.0)`에 비례합니다.
3. **Specular(정반사, 하이라이트)**: 반사 벡터를 직접 계산하는 Phong 모델 대신, 빛 방향 `L`과 시선 방향 `V`의 중간 벡터인 **하프 벡터 `H = normalize(L + V)`**를 사용해 `pow(max(dot(N, H), 0.0), shininess)`를 계산합니다.

### Blinn-Phong HLSL 구현

```hlsl
struct MaterialBP
{
    float3 Albedo;
    float  Shininess;   // 8(거침) ~ 256(매끄러움)
    float3 SpecularColor;
    float  Padding;
};

float3 ComputeBlinnPhong(
    float3 lightColor,
    float3 L,
    float3 N,
    float3 V,
    MaterialBP mat)
{
    float NdotL = max(dot(N, L), 0.0f);
    if (NdotL <= 0.0f)
        return float3(0.0f, 0.0f, 0.0f);

    float3 H = normalize(L + V);
    float NdotH = max(dot(N, H), 0.0f);

    float3 diffuse = mat.Albedo;
    float3 specular = mat.SpecularColor * pow(NdotH, mat.Shininess);

    return (diffuse + specular) * lightColor * NdotL;
}
```

Blinn-Phong의 한계는 **에너지 보존 법칙(Energy Conservation)**을 엄밀히 지키지 않는다는 점입니다. `shininess`가 높거나 낮아져도 스펙큘러 총량을 자동으로 보정하지 않으며, 금속과 비금속(플라스틱, 나무, 돌)을 일관된 파라미터로 제어하기 어렵습니다.

---

## 12.3 PBR(물리 기반 렌더링) 핵심 직관

현대 엔진(Unreal, Unity, Frostbite 등)은 **PBR(Physically Based Rendering)**을 표준으로 삼습니다. PBR의 핵심 원칙은 다음 세 가지입니다.

1. **미세면(Microfacet) 모델**: 매끄러워 보이는 표면도 현미경으로 보면 수많은 미세 거울 조각으로 이루어져 있습니다. 표면이 **거칠수록(`Roughness` ↑)** 미세면 방향이 흩어져 하이라이트가 넓고 흐릿해집니다.
2. **에너지 보존**: 표면에 도달한 빛 에너지는 **반사(`kS`)**되거나 표면 내부로 **굴절·확산(`kD`)**됩니다. 나가는 빛은 들어오는 빛보다 클 수 없습니다(`kD + kS <= 1.0`).
3. **금속성(`Metallic`) 워크플로**:
   - **비금속(Dielectric, `Metallic = 0`)**: 기본 정반사율 `F0`가 약 `0.04`(회색빛 4%)로 거의 고정이며, 고유 색상은 `Diffuse(Albedo)`에서 나옵니다.
   - **금속(Conductor, `Metallic = 1`)**: 빛이 내부로 확산되지 않고 즉시 흡수되므로 **`kD = 0`**이며, 반사광 색상 `F0`가 바로 **`Albedo`** 색상이 됩니다(예: 금은 노란빛 반사, 구리는 붉은빛 반사).

### Cook-Torrance BRDF 구조

직접광 하나가 표면에 반사되는 비율 `BRDF`는 난반사 항과 정반사 항의 합으로 표현됩니다.

```text
f_lambert = Albedo / PI
f_cook_torrance = (D * G * F) / max(4.0 * NdotV * NdotL, 0.0001)

kS = F
kD = (1.0 - kS) * (1.0 - Metallic)

Lo = (kD * f_lambert + f_cook_torrance) * LightRadiance * NdotL
```

각 항의 직관적인 의미는 다음과 같습니다.

- **`D` (Normal Distribution Function, Trowbridge-Reitz GGX)**: 미세면 중 방향이 하프 벡터 `H`와 일치하는 비율입니다. `Roughness`가 작을수록 날카롭고 강한 정반사 피크가 생깁니다.
- **`G` (Geometry Function, Smith-Schlick GGX)**: 미세면들이 서로 그림자를 드리우거나 시야를 가리는 비율입니다(Self-shadowing / Masking). `Roughness`가 크거나 시선이 표면을 비스듬히 스칠 때 `0`에 가까워집니다.
- **`F` (Fresnel Equation, Schlick 근사)**: 표면을 정면으로 볼 때보다 **비스듬한 각도(Grazing angle)로 볼수록 반사율이 급격히 높아지는 현상**입니다.

```text
F0 = lerp(float3(0.04, 0.04, 0.04), Albedo, Metallic)
F(V, H) = F0 + (1.0 - F0) * pow(1.0 - NdotH_or_VdotH, 5.0)
```

---

## 12.4 PBR (Cook-Torrance) HLSL 셰이더 구현

아래 코드는 HLSL Shader Model 6.x에서 바로 컴파일해 사용할 수 있는 깔끔하고 실전적인 Cook-Torrance PBR 셰이더입니다.

```hlsl
// PBRCommon.hlsl
static const float PI = 3.14159265359f;

struct PBRMaterial
{
    float3 Albedo;    // 리니어 공간 기본 색상
    float  Metallic;  // 0.0(비금속) ~ 1.0(금속)
    float  Roughness; // 0.04(매끄러움) ~ 1.0(거침)
    float  AO;        // Ambient Occlusion (0.0 ~ 1.0)
};

// D: Trowbridge-Reitz GGX 정규 분포 함수
float DistributionGGX(float3 N, float3 H, float roughness)
{
    float a  = roughness * roughness;
    float a2 = a * a;
    float NdotH = max(dot(N, H), 0.0f);
    float NdotH2 = NdotH * NdotH;

    float denom = (NdotH2 * (a2 - 1.0f) + 1.0f);
    denom = PI * denom * denom;
    return a2 / max(denom, 0.00001f);
}

// G: Schlick-GGX 기하 감쇠 함수 (단일 방향)
float GeometrySchlickGGX(float NdotX, float roughness)
{
    float r = (roughness + 1.0f);
    float k = (r * r) / 8.0f;
    return NdotX / max(NdotX * (1.0f - k) + k, 0.00001f);
}

// G: Smith 모델 (빛 방향 + 시선 방향)
float GeometrySmith(float3 N, float3 V, float3 L, float roughness)
{
    float NdotV = max(dot(N, V), 0.0f);
    float NdotL = max(dot(N, L), 0.0f);
    return GeometrySchlickGGX(NdotV, roughness) * GeometrySchlickGGX(NdotL, roughness);
}

// F: Fresnel-Schlick 근사
float3 FresnelSchlick(float cosTheta, float3 F0)
{
    return F0 + (1.0f - F0) * pow(saturate(1.0f - cosTheta), 5.0f);
}

// 단일 광원에 대한 PBR 직접광 계산
float3 EvaluatePBRLight(
    float3 lightRadiance,
    float3 L,
    float3 N,
    float3 V,
    PBRMaterial mat)
{
    float NdotL = max(dot(N, L), 0.0f);
    if (NdotL <= 0.0f)
        return float3(0.0f, 0.0f, 0.0f);

    float NdotV = max(dot(N, V), 0.0f);
    float3 H = normalize(V + L);

    float roughness = clamp(mat.Roughness, 0.04f, 1.0f);
    float3 F0 = lerp(float3(0.04f, 0.04f, 0.04f), mat.Albedo, mat.Metallic);

    float  D = DistributionGGX(N, H, roughness);
    float  G = GeometrySmith(N, V, L, roughness);
    float3 F = FresnelSchlick(max(dot(H, V), 0.0f), F0);

    float3 specular = (D * G * F) / max(4.0f * NdotV * NdotL, 0.0001f);

    float3 kS = F;
    float3 kD = (1.0f - kS) * (1.0f - mat.Metallic);
    float3 diffuse = kD * mat.Albedo / PI;

    return (diffuse + specular) * lightRadiance * NdotL;
}
```

### 픽셀 셰이더에서 방향광·점광·톤 매핑 통합

PBR 조명 결과는 `1.0`을 훨씬 넘는 **HDR(High Dynamic Range)** 값이 나올 수 있습니다. 이 값을 그대로 8비트 백 버퍼에 쓰면 밝은 부분이 하얗게 뭉개지므로, 간단한 **Reinhard 톤 매핑**으로 `[0, 1]` 범위로 압축합니다. (11장에서 배운 것처럼 RTV가 `_SRGB`라면 마지막 감마 인코딩은 하드웨어가 자동 처리하므로 셰이더에서 `pow(color, 1/2.2)`를 중복 적용하지 않도록 주의하세요.)

```hlsl
struct PixelIn
{
    float4 PosH    : SV_POSITION;
    float3 PosW    : POSITION;
    float3 NormalW : NORMAL;
    float2 UV      : TEXCOORD;
};

float4 PSMain(PixelIn pin) : SV_TARGET
{
    float3 N = normalize(pin.NormalW);
    float3 V = normalize(gEyePosW - pin.PosW);

    PBRMaterial mat;
    mat.Albedo    = gAlbedoMap.Sample(gAnisoSampler, pin.UV).rgb;
    mat.Metallic  = gMetallic;
    mat.Roughness = gRoughness;
    mat.AO        = 1.0f;

    float3 Lo = float3(0.0f, 0.0f, 0.0f);

    // 1. 방향광(태양)
    float3 dirL = normalize(-gDirLight.Direction);
    Lo += EvaluatePBRLight(gDirLight.Strength, dirL, N, V, mat);

    // 2. 점광
    float3 toPoint = gPointLight.Position - pin.PosW;
    float dist = length(toPoint);
    if (dist < gPointLight.FalloffEnd)
    {
        float3 ptL = toPoint / max(dist, 0.0001f);
        float att = saturate((gPointLight.FalloffEnd - dist)
            / max(gPointLight.FalloffEnd - gPointLight.FalloffStart, 0.0001f));
        Lo += EvaluatePBRLight(gPointLight.Strength * att, ptL, N, V, mat);
    }

    // 3. 간이 환경광(IBL 대체)
    float3 ambient = float3(0.03f, 0.03f, 0.04f) * mat.Albedo * mat.AO;
    float3 color = ambient + Lo;

    // 4. 간단한 Reinhard 톤 매핑
    color = color / (color + float3(1.0f, 1.0f, 1.0f));

    return float4(color, 1.0f);
}
```

> **팁**: 18장 미니 3D 뷰어에서는 이 PBR 셰이더에 오빗 카메라, 텍스처 매핑, 섀도우 맵을 결합해 완성도 높은 렌더링 결과를 확인할 수 있습니다.

---

## 요약

- 조명 계산에서는 **픽셀 셰이더 진입 시 보간된 월드 법선 `N`을 반드시 다시 `normalize`**해야 합니다.
- 기본 광원 3종은 **방향광(감쇠 없음)**, **점광(거리 감쇠)**, **스포트라이트(거리 + 원뿔 각도 감쇠)**입니다.
- **Blinn-Phong**은 `Ambient + Diffuse(NdotL) + Specular(pow(NdotH, shininess))`로 가볍지만 에너지 보존이 엄밀하지 않습니다.
- **PBR(Cook-Torrance BRDF)**은 미세면 분포(`D`), 기하 감쇠(`G`), 프레넬 반사(`F`)와 에너지 보존(`kD = (1 - F) * (1 - Metallic)`)을 통해 금속과 비금속을 물리적으로 일관되게 표현합니다.
- PBR 출력은 HDR 범위이므로 **톤 매핑**(예: Reinhard 또는 ACES)을 적용하고, `_SRGB` RTV 사용 시 수동 감마 보정을 중복 적용하지 않도록 주의합니다.

---

## 연습문제

1. 방향광, 점광, 스포트라이트를 모두 계산할 수 있도록 `EvaluateSpotLight` 함수를 추가해 보세요. (빛의 진행 방향 `D`와 `-L`의 내적에 `pow(saturate(dot(-L, D)), spotPower)`를 곱해 원뿔 감쇠를 구현합니다.)
2. `Roughness`를 `0.1, 0.3, 0.5, 0.7, 0.9`로, `Metallic`을 `0.0, 0.5, 1.0`으로 배치한 3×5 구체 격자를 렌더링해 Blinn-Phong과 PBR의 반사 하이라이트 차이를 비교해 보세요.
3. 픽셀 셰이더에서 `normalize(pin.NormalW)`를 생략했을 때 구체 표면의 밝기가 어떻게 어긋나는지 확인하고, 원인을 설명해 보세요.
4. `EvaluatePBRLight`에서 `roughness`를 `0.0f`로 그대로 허용하면 `DistributionGGX`에 어떤 수학적 문제(0으로 나누기, 하이라이트 사라짐 등)가 생기는지 분석해 보세요.
5. `_SRGB` RTV를 사용하는 상태에서 픽셀 셰이더 끝에 `pow(color, 1.0 / 2.2)`까지 추가로 호출하면 화면이 어떻게 변하는지 설명해 보세요.

---

📖 [◀ 이전: 11장. 텍스처 로딩, Mipmap과 샘플러](ch11-텍스처로딩Mipmap과샘플러.md) | [목차](00-목차.md) | [다음: 13장. 블렌딩, 래스터라이저 상태와 투명도 ▶](ch13-블렌딩래스터라이저와투명도.md)
