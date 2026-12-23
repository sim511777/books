# 12장. PBR(물리 기반 렌더링) 입문

📖 [◀ 이전: 11장. 모델 로딩과 씬 구조 설계](ch11-모델로딩과씬구조설계.md) | [목차](00-목차.md) | [다음: 13장. 깊이·스텐실 테스트와 알파 블렌딩 ▶](ch13-깊이스텐실과알파블렌딩.md)

---

Blinn-Phong은 배우기 쉽고 빠르지만, **조명 환경을 바꿀 때마다 재질 파라미터를 다시 손봐야 하는 근본적 한계**가 있습니다. 빛의 반사량이 입사 에너지를 초과할 수 있어(에너지 보존 위반) 밝은 광원 아래에서 플라스틱이 타버린 것처럼 보이거나, 금속과 비금속의 반사 특성 차이를 일관되게 표현하기 어렵습니다.

현대 게임 엔진과 glTF 2.0 표준은 이러한 한계를 해결하기 위해 **물리 기반 렌더링(PBR, Physically Based Rendering)**을 사용합니다. 이번 장에서는 **Metallic-Roughness 워크플로**의 네 가지 핵심 맵, **Cook-Torrance BRDF**의 직관적 구성 요소(`D`, `G`, `F`), 그리고 실제 빛의 밝기를 화면 범위 `[0, 1]`로 압축하는 **톤 매핑(Reinhard / ACES)**까지 한 번에 정리합니다.

---

## 12.1 PBR의 세 가지 핵심 기둥

PBR이 "더 사실적이다"라고 느껴지는 이유는 다음 세 가지 물리 원리를 지키기 때문입니다.

1. **미세면(Microfacet) 모델**: 매끈해 보이는 표면도 현미경으로 확대하면 수많은 미세한 거울 면(microfacets)으로 이루어져 있습니다. 표면이 거칠수록(Roughness 높음) 미세면의 방향이 제각각이라 하이라이트가 넓고 흐릿하게 퍼지고, 매끄러울수록(Roughness 낮음) 하이라이트가 작고 강렬해집니다.
2. **에너지 보존(Energy Conservation)**: 표면에서 반사되는 빛의 총량은 들어온 빛의 총량을 넘을 수 없습니다. 정반사로 튕겨 나간 비율이 클수록 표면 내부로 들어가 난반사(Diffuse)로 나올 빛은 줄어듭니다.
3. **금속과 비금속의 일관된 구분**:
   - **비금속(Dielectric)** — 플라스틱, 나무, 돌, 피부: 정반사 반사율(`F0`)이 낮고(약 `0.04`, 흰색 계열) 난반사 색상이 뚜렷합니다.
   - **금속(Conductor/Metal)** — 금, 구리, 철: 빛을 표면 내부로 통과시키지 않아 **난반사가 0**이며, 정반사(`F0`)가 재질 고유 색상(Albedo)을 띱니다.

---

## 12.2 Metallic-Roughness 워크플로

glTF 2.0과 대부분의 현대 3D 툴(Substance Painter, Blender)은 다음 4가지 재질 맵을 표준으로 사용합니다.

| 파라미터 | 범위 / 의미 | 텍스처 색 공간 | 비고 |
| --- | --- | --- | --- |
| **Albedo** (Base Color) | 비금속의 난반사색 / 금속의 정반사 색(`F0`) | `GL_SRGB8_ALPHA8` (sRGB) | 조명 그림자가 구워지지 않은 순수 색상 |
| **Metallic** | `0.0`(비금속) ~ `1.0`(순수 금속) | `GL_RGBA8` / `GL_R8` (Linear) | 대부분 0 또는 1 근처 값 사용 |
| **Roughness** | `0.0`(거울) ~ `1.0`(매우 거침) | `GL_RGBA8` / `GL_R8` (Linear) | `0.04` 이상으로 클램핑 권장 |
| **AO** (Ambient Occlusion) | 틈새·모서리의 주변광 차폐 계수 `[0, 1]` | `GL_RGBA8` / `GL_R8` (Linear) | 주변광(Ambient) 항에만 곱함 |

> **참고**: glTF 2.0의 **ORM(Occlusion-Roughness-Metallic)** 패킹 텍스처는 한 장의 RGB 이미지에 세 채널을 묶어 VRAM을 절약합니다. 보통 **R = AO, G = Roughness, B = Metallic** 순서로 저장됩니다.

---

## 12.3 Cook-Torrance BRDF 핵심 직관

렌더링 방정식에서 한 방향 광원(`L`, 복사 휘도 `radiance`)이 표면(`N`)에서 카메라(`V`) 방향으로 내보내는 빛 `Lo`는 다음과 같이 근사합니다.

```text
Lo = (kD * albedo / PI + specularBRDF) * radiance * max(dot(N, L), 0.0)
```

여기서 정반사 항인 **Cook-Torrance BRDF**는 세 개의 함수 `D`, `G`, `F`의 곱을 기하 보정 분모로 나눈 형태입니다.

```text
specularBRDF = (D * G * F) / (4.0 * max(dot(N, V), 0.0) * max(dot(N, L), 0.0) + 0.0001)
```

각 함수의 역할은 직관적으로 다음과 같습니다.

| 기호 | 이름 | 물리적 직관 | 널리 쓰는 근사 |
| --- | --- | --- | --- |
| **D** | Normal Distribution Function (법선 분포) | 미세면 중 하프웨이 벡터 `H`와 정렬된 비율(하이라이트 크기·모양) | GGX / Trowbridge-Reitz |
| **G** | Geometry Function (기하 감쇠) | 미세면끼리 서로 빛을 가리거나(Shadowing) 시선을 막는(Masking) 비율 | Smith-Schlick GGX |
| **F** | Fresnel Equation (프레넬) | 표면을 비스듬히 볼수록 거울처럼 강하게 반사되는 비율 | Schlick 근사 |

### 에너지 보존과 `F0`

```glsl
vec3 F0 = mix(vec3(0.04), albedo, metallic);
vec3 F  = fresnelSchlick(max(dot(H, V), 0.0), F0);

vec3 kS = F;                            // 정반사 비율
vec3 kD = (vec3(1.0) - kS) * (1.0 - metallic); // 남은 에너지 중 비금속만 난반사
```

금속(`metallic = 1.0`)이면 `(1.0 - metallic)`이 `0.0`이 되어 난반사(`kD`)가 완전히 사라지고, 비금속(`metallic = 0.0`)이면 `F0 = 0.04`에서 출발해 비스듬한 각도(grazing angle)로 갈수록 `F`가 `1.0`에 가까워집니다.

---

## 12.4 GLSL 460 실전 PBR 셰이더 (`pbr.frag`)

10장의 노멀 매핑(`TBN`)과 9장의 다중 광원 SSBO 구조를 그대로 이어받아 완전한 Cook-Torrance PBR 프래그먼트 셰이더를 작성해 보겠습니다.

```glsl
#version 460 core

in VS_OUT {
    vec3 fragPos;
    vec2 texCoord;
    vec3 normal;
    vec3 tangent;
} fs_in;

out vec4 FragColor;

const float PI = 3.14159265359;

layout(std140, binding = 0) uniform CameraUBO {
    mat4 view;
    mat4 projection;
    vec4 cameraPos;
};

struct DirLight {
    vec4 direction;
    vec4 color;
};

struct PointLight {
    vec4 position;
    vec4 color;
    vec4 attenuation;
};

layout(std140, binding = 1) uniform LightHeaderUBO {
    uvec4 counts;
    DirLight dirLight;
};

layout(std430, binding = 0) readonly buffer PointLightBuffer {
    PointLight pointLights[];
};

// PBR 텍스처 유닛 (DSA glBindTextureUnit)
layout(binding = 0) uniform sampler2D uAlbedoMap;    // sRGB
layout(binding = 1) uniform sampler2D uMetallicMap;  // Linear (R)
layout(binding = 2) uniform sampler2D uRoughnessMap; // Linear (R)
layout(binding = 3) uniform sampler2D uNormalMap;    // Linear (Tangent space)
layout(binding = 4) uniform sampler2D uAoMap;        // Linear (R)

uniform vec3  uAlbedoFactor    = vec3(1.0);
uniform float uMetallicFactor  = 1.0;
uniform float uRoughnessFactor = 1.0;
uniform float uExposure        = 1.0;
uniform int   uToneMapMode     = 1; // 0: 없음, 1: ACES Filmic, 2: Reinhard

vec3 getNormalFromMap() {
    vec3 N = normalize(fs_in.normal);
    vec3 T = normalize(fs_in.tangent - dot(fs_in.tangent, N) * N);
    vec3 B = cross(N, T);
    mat3 TBN = mat3(T, B, N);

    vec3 tangentNormal = texture(uNormalMap, fs_in.texCoord).xyz * 2.0 - 1.0;
    return normalize(TBN * tangentNormal);
}

// 1. GGX / Trowbridge-Reitz 법선 분포 함수
float distributionGGX(vec3 N, vec3 H, float roughness) {
    float a  = roughness * roughness;
    float a2 = a * a;
    float NdotH  = max(dot(N, H), 0.0);
    float NdotH2 = NdotH * NdotH;

    float denom = NdotH2 * (a2 - 1.0) + 1.0;
    denom = PI * denom * denom;
    return a2 / max(denom, 0.0001);
}

// 2. Smith-Schlick GGX 기하 감쇠 함수
float geometrySchlickGGX(float NdotV, float roughness) {
    float r = roughness + 1.0;
    float k = (r * r) / 8.0;
    return NdotV / max(NdotV * (1.0 - k) + k, 0.0001);
}

float geometrySmith(vec3 N, vec3 V, vec3 L, float roughness) {
    float NdotV = max(dot(N, V), 0.0);
    float NdotL = max(dot(N, L), 0.0);
    return geometrySchlickGGX(NdotV, roughness) * geometrySchlickGGX(NdotL, roughness);
}

// 3. Schlick 프레넬 근사
vec3 fresnelSchlick(float cosTheta, vec3 F0) {
    return F0 + (1.0 - F0) * pow(clamp(1.0 - cosTheta, 0.0, 1.0), 5.0);
}

vec3 evaluateLight(vec3 N, vec3 V, vec3 L, vec3 radiance,
                   vec3 albedo, float metallic, float roughness, vec3 F0) {
    vec3 H = normalize(V + L);

    float D = distributionGGX(N, H, roughness);
    float G = geometrySmith(N, V, L, roughness);
    vec3  F = fresnelSchlick(max(dot(H, V), 0.0), F0);

    vec3 numerator = D * G * F;
    float denominator = 4.0 * max(dot(N, V), 0.0) * max(dot(N, L), 0.0) + 0.0001;
    vec3 specular = numerator / denominator;

    vec3 kS = F;
    vec3 kD = (vec3(1.0) - kS) * (1.0 - metallic);

    float NdotL = max(dot(N, L), 0.0);
    return (kD * albedo / PI + specular) * radiance * NdotL;
}

// Reinhard 톤 매핑
vec3 toneMapReinhard(vec3 color) {
    return color / (color + vec3(1.0));
}

// ACES Filmic 근사 (Krzysztof Narkowicz)
vec3 toneMapACES(vec3 x) {
    const float a = 2.51;
    const float b = 0.03;
    const float c = 2.43;
    const float d = 0.59;
    const float e = 0.14;
    return clamp((x * (a * x + b)) / (x * (c * x + d) + e), 0.0, 1.0);
}

void main() {
    vec3  albedo    = texture(uAlbedoMap, fs_in.texCoord).rgb * uAlbedoFactor;
    float metallic  = clamp(texture(uMetallicMap, fs_in.texCoord).r * uMetallicFactor, 0.0, 1.0);
    float roughness = clamp(texture(uRoughnessMap, fs_in.texCoord).r * uRoughnessFactor, 0.04, 1.0);
    float ao        = texture(uAoMap, fs_in.texCoord).r;

    vec3 N = getNormalFromMap();
    vec3 V = normalize(cameraPos.xyz - fs_in.fragPos);
    vec3 F0 = mix(vec3(0.04), albedo, metallic);

    vec3 Lo = vec3(0.0);

    // 방향광
    if (counts.x > 0u) {
        vec3 L = normalize(-dirLight.direction.xyz);
        vec3 radiance = dirLight.color.rgb * dirLight.color.w;
        Lo += evaluateLight(N, V, L, radiance, albedo, metallic, roughness, F0);
    }

    // 점광 (물리적 역제곱 감쇠)
    for (uint i = 0u; i < counts.y; ++i) {
        vec3 toLight = pointLights[i].position.xyz - fs_in.fragPos;
        float dist = length(toLight);
        vec3 L = toLight / max(dist, 0.0001);

        float attenuation = 1.0 / max(dist * dist, 0.0001);
        vec3 radiance = pointLights[i].color.rgb * pointLights[i].color.w * attenuation;

        Lo += evaluateLight(N, V, L, radiance, albedo, metallic, roughness, F0);
    }

    // 간접광 임시 근사 (향후 IBL로 대체 가능)
    vec3 ambient = vec3(0.03) * albedo * ao;
    vec3 hdrColor = ambient + Lo;

    // 노출(Exposure) 및 톤 매핑 (선형 공간 유지)
    hdrColor *= uExposure;
    vec3 mapped = hdrColor;
    if (uToneMapMode == 1) {
        mapped = toneMapACES(hdrColor);
    } else if (uToneMapMode == 2) {
        mapped = toneMapReinhard(hdrColor);
    }

    // GL_FRAMEBUFFER_SRGB가 활성화된 경우 추가 pow(1/2.2) 불필요
    FragColor = vec4(mapped, 1.0);
}
```

> **주의 (`roughness` 최솟값 클램핑)**: `roughness`가 정확히 `0.0`이면 `a2 = 0.0`이 되어 `distributionGGX`가 완벽한 거울 지점 이외에는 0을 반환하고, 하이라이트가 완전히 사라져 버립니다. `clamp(..., 0.04, 1.0)`처럼 작은 하한선을 두면 이를 방지할 수 있습니다.

---

## 12.5 C++20 `PbrMaterial` 구조체와 바인딩

11장의 `Texture2D`와 `DefaultTextures` 개념을 PBR 재질로 확장하면 다음과 같습니다.

```cpp
// PbrMaterial.hpp
#pragma once
#include "Texture2D.hpp"
#include <glm/glm.hpp>
#include <memory>

struct PbrDefaultTextures {
    std::shared_ptr<Texture2D> whiteLinear;  // Roughness / AO 기본 (1.0)
    std::shared_ptr<Texture2D> blackLinear;  // Metallic 기본 (0.0)
    std::shared_ptr<Texture2D> whiteSrgb;    // Albedo 기본
    std::shared_ptr<Texture2D> flatNormal;   // Normal 기본 (128,128,255)

    static PbrDefaultTextures create() {
        return {
            .whiteLinear = Texture2D::createSolid1x1(255, 255, 255, 255, false),
            .blackLinear = Texture2D::createSolid1x1(0, 0, 0, 255, false),
            .whiteSrgb   = Texture2D::createSolid1x1(255, 255, 255, 255, true),
            .flatNormal  = Texture2D::createSolid1x1(128, 128, 255, 255, false),
        };
    }
};

struct PbrMaterial {
    std::shared_ptr<Texture2D> albedoMap;
    std::shared_ptr<Texture2D> metallicMap;
    std::shared_ptr<Texture2D> roughnessMap;
    std::shared_ptr<Texture2D> normalMap;
    std::shared_ptr<Texture2D> aoMap;

    glm::vec3 albedoFactor{1.0f};
    float metallicFactor  = 0.0f;
    float roughnessFactor = 0.5f;

    void bind(const PbrDefaultTextures& defaults) const {
        (albedoMap    ? albedoMap    : defaults.whiteSrgb)->bindUnit(0);
        (metallicMap  ? metallicMap  : defaults.whiteLinear)->bindUnit(1);
        (roughnessMap ? roughnessMap : defaults.whiteLinear)->bindUnit(2);
        (normalMap    ? normalMap    : defaults.flatNormal)->bindUnit(3);
        (aoMap        ? aoMap        : defaults.whiteLinear)->bindUnit(4);
    }
};
```

> **참고**: `metallicMap`이 없는 비금속 재질은 `metallicFactor = 0.0f`와 기본 흰색(`1.0`) 텍스처를 곱해 결과적으로 `0.0`이 됩니다. 반대로 금속 텍스처가 있는 경우 `metallicFactor = 1.0f`로 설정하면 텍스처 값이 그대로 반영됩니다.

---

## 12.6 HDR과 톤 매핑(Reinhard vs ACES)

물리적 역제곱 감쇠(`1 / d^2`)를 쓰는 PBR 점광은 광원 가까이에서 밝기 값이 `5.0`, `20.0`, `100.0`처럼 `1.0`을 훨씬 넘는 **HDR(High Dynamic Range)** 값을 만듭니다. 이 값을 그대로 기본 모니터(`[0, 1]`)로 보내면 `1.0`보다 큰 모든 픽셀이 하얗게 잘려(Clipping) 하이라이트 디테일이 사라집니다.

**톤 매핑(Tone Mapping)**은 무한대에 가까운 HDR 선형 값을 보기 좋은 `[0, 1]` 범위(LDR)로 부드럽게 눌러 주는 과정입니다.

| 기법 | 수식 특징 | 장점 | 단점 |
| --- | --- | --- | --- |
| **Reinhard** | `c / (c + 1.0)` | 매우 단순하고 빠름 | 밝은 영역이 약간 탁하고 회색빛으로 눌림 |
| **ACES Filmic** | S자(S-Curve) 필름 근사 곡선 | 영화 같은 대비, 채도 유지, 현대 엔진 표준 | 어두운 영역이 미세하게 더 진해짐 |

**적용 순서**를 반드시 기억하세요.

```text
선형 HDR 조명 계산 -> 노출 곱셈(* uExposure) -> 톤 매핑(ACES/Reinhard) -> 감마 보정(GL_FRAMEBUFFER_SRGB)
```

지금은 `pbr.frag` 끝에서 직접 톤 매핑을 수행했지만, 14장에서 **HDR 프레임버퍼(`GL_RGBA16F`)**를 도입하면 씬 전체를 선형 HDR로 먼저 그린 뒤 포스트 프로세싱 패스에서 블룸(Bloom)과 톤 매핑을 훨씬 유연하게 적용할 수 있습니다.

---

## 요약

- PBR은 미세면 모델, 에너지 보존, 금속/비금속의 물리적 구분을 통해 조명 환경이 바뀌어도 일관되게 사실적인 재질을 표현합니다.
- Metallic-Roughness 워크플로는 **Albedo(sRGB)**, **Metallic(Linear)**, **Roughness(Linear)**, **AO(Linear)** 네 가지 핵심 파라미터를 사용합니다.
- Cook-Torrance 정반사 BRDF는 법선 분포(**D**: GGX), 기하 감쇠(**G**: Smith-Schlick GGX), 프레넬(**F**: Schlick 근사)의 조합으로 계산됩니다.
- `kS = F`, `kD = (1.0 - kS) * (1.0 - metallic)`으로 에너지 보존을 유지하며, 순수 금속은 난반사가 0이고 `F0 = albedo`를 가집니다.
- HDR 조명 결과는 `노출 -> 톤 매핑(ACES 또는 Reinhard) -> 감마 보정` 순서로 변환해 최종 화면에 출력합니다.

---

## 연습문제

1. **PBR 구체 그리드(Material Grid)**: 7x7 격자로 구체를 배치하고, 행(Row)마다 `metallicFactor`를 `0.0`에서 `1.0`으로, 열(Column)마다 `roughnessFactor`를 `0.05`에서 `1.0`으로 변화시켜 하나의 점광과 방향광 아래에서 재질 변화를 관찰하세요.
2. **Reinhard vs ACES 비교**: `uToneMapMode`를 키보드 `1`(ACES), `2`(Reinhard), `0`(톤 매핑 없음)으로 전환하며 강한 점광(`color.w = 50.0`)이 비추는 하이라이트의 색감과 대비 차이를 비교해 보세요.
3. **금속성 `F0` 실험**: 금(`vec3(1.0, 0.765, 0.336)`), 구리(`vec3(0.955, 0.637, 0.538)`), 알루미늄(`vec3(0.913, 0.921, 0.925)`)의 물리적 `albedo` 값과 `metallic = 1.0`을 적용해 실제 금속 같은 반사가 나오는지 확인해 보세요.
4. **ORM 패킹 텍스처 지원**: glTF 2.0 모델의 ORM 텍스처를 받아 `ao = orm.r`, `roughness = orm.g`, `metallic = orm.b`로 한 번의 텍스처 샘플링만 수행하도록 `pbr.frag`를 수정해 보세요.
5. **노출(Exposure) 조절**: 키보드 `+`/`-` 키로 `uExposure`를 조절할 수 있게 만들고, 어두운 실내와 밝은 야외에서 같은 PBR 씬이 어떻게 다르게 보이는지 정리해 보세요.

---

📖 [◀ 이전: 11장. 모델 로딩과 씬 구조 설계](ch11-모델로딩과씬구조설계.md) | [목차](00-목차.md) | [다음: 13장. 깊이·스텐실 테스트와 알파 블렌딩 ▶](ch13-깊이스텐실과알파블렌딩.md)
