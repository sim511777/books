# 9장. 기본 조명: Phong과 Blinn-Phong

📖 [◀ 이전: 8장. UBO(Uniform Buffer Object)와 SSBO](ch08-UBO와SSBO.md) | [목차](00-목차.md) | [다음: 10장. 재질, 라이팅 맵과 텍스처드 3D ▶](ch10-재질라이팅맵과텍스처드3D.md)

---

8장까지 여러분은 3D 공간에 카메라를 배치하고, UBO와 SSBO로 변환 행렬과 데이터를 셰이더에 효율적으로 전달하는 기반을 완성했습니다. 그런데 지금까지 그린 3D 큐브나 구는 모든 면이 똑같은 밝기로 칠해져 있어 마치 평평한 종이 오려 붙인 것처럼 보입니다. 인간의 눈이 3D 물체의 입체감, 곡률, 거리를 가장 강하게 인지하는 단서는 바로 **빛과 그림자(Shading)**입니다.

이번 장에서는 실시간 3D 그래픽스의 영원한 기초인 **Phong**과 **Blinn-Phong** 조명 모델을 다룹니다. 주변광(Ambient)·난반사(Diffuse)·정반사(Specular)의 직관을 코드로 옮기고, 비균등 스케일링에서 법선을 지켜 주는 **법선 행렬(Normal Matrix)**을 이해합니다. 이어서 방향광·점광·스포트라이트 세 가지 광원 유형을 구현하고, 8장에서 배운 **SSBO(`std430`)**와 OpenGL 4.6 **DSA(Direct State Access)**를 결합해 다중 광원을 깔끔하게 처리해 보겠습니다.

---

## 9.1 빛과 표면의 상호작용: 세 가지 반사 성분

현실 세계의 빛은 광원에서 나와 물체 표면에 수없이 부딪히며 복잡한 반사와 산란을 일으킵니다. 실시간 렌더링에서는 이 복잡한 현상을 다음 세 가지 성분으로 단순화해 근사합니다.

| 성분 | 영문명 | 물리적 의미 | 의존하는 벡터 |
| --- | --- | --- | --- |
| 주변광 | Ambient | 주변 벽·하늘에서 여러 번 튕겨 온 간접광 근사 | 없음(상수 취급) |
| 난반사 | Diffuse | 거친 표면에서 모든 방향으로 고르게 퍼지는 빛 | 표면 법선 `N`, 광원 방향 `L` |
| 정반사 | Specular | 매끄러운 표면에서 카메라 쪽으로 날카롭게 튕기는 하이라이트 | 법선 `N`, 광원 `L`, 시선 `V` |

최종 색상은 이 세 성분을 더해 얻습니다.

```text
finalColor = ambient + diffuse + specular
```

여기서 모든 방향 벡터(`N`, `L`, `V`)는 **반드시 길이가 1인 단위 벡터(Unit Vector)**여야 하며, **같은 좌표 공간**(보통 월드 공간 또는 뷰 공간)에 있어야 합니다. 또한 벡터의 방향 관례를 일관되게 고정해야 합니다. 이 책에서는 다음과 같이 **표면의 프래그먼트(조각)에서 바깥으로 향하는 방향**으로 통일합니다.

- `N`: 표면에서 바깥쪽으로 수직인 단위 법선 벡터
- `L`: 표면 지점에서 **광원 쪽**을 가리키는 단위 벡터
- `V`: 표면 지점에서 **카메라(눈) 쪽**을 가리키는 단위 벡터

> **참고**: 방향 벡터의 부호를 헷갈리는 것은 초보자가 가장 자주 겪는 조명 버그입니다. `N`, `L`, `V` 모두 "표면에서 출발해 바깥으로 나간다"고 기억하면 `dot(N, L)`이 양수일 때 표면이 빛을 마주 보고 있다는 직관이 그대로 유지됩니다.

### 주변광(Ambient)

실시간 조명 셰이더에서 한 번의 광원 계산만 수행하면 빛을 받지 못하는 뒷면이 완전히 검은색(`rgb(0, 0, 0)`)으로 뭉개집니다. 이를 막기 위해 아주 작은 상수 항을 더해 최소한의 밝기를 보장합니다.

```glsl
vec3 ambient = lightColor * ambientStrength * objectColor;
```

보통 `ambientStrength`는 `0.05`~`0.15` 사이의 작은 값을 사용합니다.

### 난반사(Diffuse): 람베르트 코사인 법칙

빛이 표면에 수직으로 들어올 때 단위 면적이 받는 에너지가 가장 크고, 비스듬히 들어올수록 줄어듭니다. 두 단위 벡터 `N`과 `L`의 내적 `dot(N, L)`은 사이각의 코사인(`cos(theta)`)과 같습니다. 빛이 표면 뒤에서 들어오면 내적이 음수가 되므로 `max(..., 0.0)`으로 잘라냅니다.

```glsl
float diff = max(dot(N, L), 0.0);
vec3 diffuse = diff * lightColor * objectColor;
```

### 정반사(Specular): Phong 모델

매끄러운 플라스틱이나 금속 표면에는 광원의 밝은 반짝임(하이라이트)이 맺힙니다. **Phong 모델**은 입사광을 법선 `N` 기준으로 반사한 벡터 `R`과 시선 벡터 `V`의 내적을 이용합니다.

```glsl
vec3 R = reflect(-L, N); // GLSL reflect(I, N)는 입사(광원→표면) 벡터 I를 요구함
float spec = pow(max(dot(V, R), 0.0), shininess);
vec3 specular = specularStrength * spec * lightColor;
```

`reflect` 함수의 첫 번째 인자는 **광원에서 표면으로 들어오는 방향**(`-L`)이라는 점에 주의하세요. `shininess`(광택 지수)가 클수록(예: 16, 32, 64, 128) 하이라이트가 더 작고 날카로워집니다.

---

## 9.2 법선 벡터와 법선 행렬(Normal Matrix)

조명 계산의 정확성은 법선 벡터 `N`에 달려 있습니다. 모델을 월드 공간으로 옮길 때 정점 위치는 `model * vec4(pos, 1.0)`으로 변환합니다. 그렇다면 법선 벡터도 단순히 `mat3(model) * normal`로 변환해도 될까요?

평행이동(Translation)과 회전(Rotation), 그리고 모든 축에 같은 비율을 곱하는 **균등 스케일링(Uniform Scaling)**만 있을 때는 괜찮습니다. 하지만 X축으로만 2배 늘리는 등 **비균등 스케일링(Non-uniform Scaling)**을 적용하면 문제가 생깁니다. 표면이 납작해졌는데 법선도 같은 비율로 늘어나면서 더 이상 표면과 수직(`dot(N, T) == 0`)을 이루지 못하게 되기 때문입니다.

이 직교성을 보존하려면 모델 행렬의 왼쪽 위 `3x3` 부분 행렬에 대해 **역행렬의 전치행렬(Inverse Transpose)**인 **법선 행렬(Normal Matrix)**을 곱해야 합니다.

```text
normalMatrix = transpose(inverse(mat3(model)))
worldNormal  = normalize(normalMatrix * aNormal)
```

> **성능 팁**: 정점 셰이더에서 모든 정점마다 `inverse()`를 호출하는 것은 매우 비효율적입니다. `model` 행렬은 한 드로우콜(오브젝트) 동안 동일하므로, C++ 측에서 GLM으로 한 번만 계산해 `uniform mat3`이나 UBO/SSBO 필드로 넘기는 것이 정석입니다.

```cpp
// C++20 + GLM: 오브젝트당 한 번만 계산
const glm::mat3 normalMatrix = glm::transpose(glm::inverse(glm::mat3(modelMatrix)));
```

비균등 스케일링이 전혀 없다고 보장되는 오브젝트라면 `mat3(model)`을 그대로 써도 무방하지만, 범용 3D 엔진에서는 항상 법선 행렬을 전달해 두면 예상치 못한 조명 왜곡을 원천 차단할 수 있습니다.

---

## 9.3 Blinn-Phong 조명 모델

1977년 Jim Blinn이 제안한 **Blinn-Phong 모델**은 Phong의 정반사 계산에서 반사 벡터 `R` 대신 **하프웨이 벡터(Halfway Vector) `H`**를 사용합니다. `H`는 광원 방향 `L`과 시선 방향 `V`의 정가운데를 가리키는 단위 벡터입니다.

```glsl
vec3 H = normalize(L + V);
float spec = pow(max(dot(N, H), 0.0), shininess);
vec3 specular = specularStrength * spec * lightColor;
```

Phong 모델에서 `shininess`가 낮고 시선 각도가 매우 비스듬할 때, `dot(V, R)`이 `0.0`을 지나 음수로 떨어지는 경계에서 하이라이트가 칼로 자른 듯 뚝 끊기는 아티팩트(Cutoff Artifact)가 생깁니다. 반면 `N`과 `H`의 사이각은 `V`와 `R`의 사이각보다 항상 절반 정도 작기 때문에 내적이 90도를 넘어가기 훨씬 어렵고 하이라이트가 자연스럽게 사라집니다.

| 비교 항목 | Phong | Blinn-Phong |
| --- | --- | --- |
| 핵심 내적 | `dot(V, reflect(-L, N))` | `dot(N, normalize(L + V))` |
| 저각도 하이라이트 끊김 | `shininess`가 낮을 때 발생 가능 | 사실상 발생하지 않음 |
| 하이라이트 크기 체감 | 기준 크기 | 같은 `shininess`에서 더 넓음(보통 2~4배 큰 지수 사용) |
| 연산 직관 및 구현 | 반사 벡터 필요 | `H`는 물리 기반(PBR) 미세면 법선과 직결 |

실무에서는 Phong에서 `shininess = 32`를 쓰던 재질이라면 Blinn-Phong에서 `shininess = 64` 또는 `128` 정도로 맞추면 비슷한 인상을 얻을 수 있습니다.

---

## 9.4 세 가지 기본 광원 유형

실제 씬은 하나의 빛만으로 이루어지지 않습니다. 게임과 3D 뷰어에서 가장 널리 쓰는 세 가지 광원 유형을 정리해 봅시다.

### 방향광(Directional Light)

태양처럼 아주 멀리 있어 모든 광선이 평행하게 들어오는 광원입니다. 광원의 위치는 중요하지 않고 **방향**만 존재하며, 거리에 따른 감쇠(Attenuation)도 없습니다.

```glsl
// light.direction은 광원에서 씬으로 향하는 방향(정규화된 값)으로 저장
vec3 L = normalize(-light.direction);
```

### 점광(Point Light)과 거리 감쇠

전구처럼 한 점에서 모든 방향으로 빛을 퍼뜨리는 광원입니다. 광원에서 멀어질수록 단위 면적에 도달하는 빛의 세기가 약해집니다. 고전 OpenGL/Blinn-Phong에서는 다음 이차 감쇠 공식을 사용합니다.

```text
attenuation = 1.0 / (constant + linear * d + quadratic * d * d)
```

여기서 `d`는 광원과 프래그먼트 사이의 거리 `length(light.position - fragPos)`입니다. 대표적인 도달 거리별 추천 계수는 다음과 같습니다.

| 도달 거리(단위) | constant | linear | quadratic |
| --- | --- | --- | --- |
| 7 | 1.0 | 0.7 | 1.8 |
| 20 | 1.0 | 0.22 | 0.20 |
| 50 | 1.0 | 0.09 | 0.032 |
| 100 | 1.0 | 0.045 | 0.0075 |
| 325 | 1.0 | 0.014 | 0.0007 |

> **참고**: 12장에서 다룰 물리 기반 렌더링(PBR)에서는 주로 `1.0 / max(d * d, 0.0001)` 같은 역제곱 감쇠(Inverse-Square Law)를 사용합니다.

### 스포트라이트(Spot Light)와 소프트 엣지

손전등이나 무대 조명처럼 특정 원뿔(Cone) 영역 안에만 빛을 비추는 광원입니다. 원뿔 경계에서 빛이 갑자기 잘리지 않도록 **내부 컷오프(`innerCutOff`)**와 **외부 컷오프(`outerCutOff`)**의 코사인 값을 저장해 부드럽게 보간합니다.

```glsl
float theta = dot(L, normalize(-light.direction));
float epsilon = light.innerCutOff - light.outerCutOff;
float intensity = clamp((theta - light.outerCutOff) / max(epsilon, 0.0001), 0.0, 1.0);
```

- `theta >= innerCutOff`: `intensity == 1.0` (완전히 밝음)
- `outerCutOff < theta < innerCutOff`: `0.0 < intensity < 1.0` (부드러운 경계)
- `theta <= outerCutOff`: `intensity == 0.0` (원뿔 바깥)

`cos(radians(12.5))`처럼 미리 코사인 값을 계산해 CPU에서 넘겨 주면 프래그먼트마다 비싼 `acos()`를 호출할 필요가 없습니다.

---

## 9.5 C++20과 GLSL 460 다중 광원 구현

이제 8장에서 배운 **UBO(카메라 행렬)**와 **SSBO(`std430`, 광원 배열)**를 함께 활용해 다중 광원을 처리하는 실전 코드를 작성해 봅시다. SSBO를 사용하면 광원 개수가 컴파일 타임 고정 배열 크기에 묶이지 않고 동적으로 늘리거나 줄일 수 있습니다.

### 1단계: C++20 광원 데이터 구조체 (`Lights.hpp`)

GLSL `std430` 레이아웃 규칙에 맞춰 `vec3` 대신 `glm::vec4`로 16바이트 정렬을 명시하면 드라이버 간 패딩 버그를 완벽하게 피할 수 있습니다.

```cpp
// Lights.hpp
#pragma once
#include <glm/glm.hpp>
#include <cstdint>

struct alignas(16) GpuDirLight {
    glm::vec4 direction; // xyz: 빛이 향하는 방향, w: 미사용
    glm::vec4 color;     // rgb: 색상, w: 강도(intensity)
};

struct alignas(16) GpuPointLight {
    glm::vec4 position;    // xyz: 월드 위치, w: range(참고용)
    glm::vec4 color;       // rgb: 색상, w: 강도
    glm::vec4 attenuation; // x: constant, y: linear, z: quadratic, w: 미사용
};

struct alignas(16) GpuSpotLight {
    glm::vec4 position;    // xyz: 월드 위치, w: 미사용
    glm::vec4 direction;   // xyz: 조사 방향, w: 미사용
    glm::vec4 color;       // rgb: 색상, w: 강도
    glm::vec4 params;      // x: cos(inner), y: cos(outer), z: linear, w: quadratic
};

struct alignas(16) LightCounts {
    std::uint32_t dirCount   = 0;
    std::uint32_t pointCount = 0;
    std::uint32_t spotCount  = 0;
    std::uint32_t pad        = 0;
};

static_assert(sizeof(GpuDirLight) == 32);
static_assert(sizeof(GpuPointLight) == 48);
static_assert(sizeof(GpuSpotLight) == 64);
static_assert(sizeof(LightCounts) == 16);
```

### 2단계: DSA로 광원 SSBO 생성 및 갱신

OpenGL 4.6 DSA 함수를 사용하면 버퍼를 전역 타깃에 바인딩하지 않고도 생성하고 데이터를 올릴 수 있습니다.

```cpp
// LightBuffer.hpp (요약)
#pragma once
#include "Lights.hpp"
#include <glad/glad.h>
#include <span>

class LightBuffer {
public:
    LightBuffer(std::size_t maxPoints = 64, std::size_t maxSpots = 16)
        : maxPoints_(maxPoints), maxSpots_(maxSpots)
    {
        glCreateBuffers(1, &headerUbo_);
        glNamedBufferStorage(headerUbo_, sizeof(LightCounts) + sizeof(GpuDirLight),
                             nullptr, GL_DYNAMIC_STORAGE_BIT);

        glCreateBuffers(1, &pointSsbo_);
        glNamedBufferStorage(pointSsbo_, static_cast<GLsizeiptr>(maxPoints_ * sizeof(GpuPointLight)),
                             nullptr, GL_DYNAMIC_STORAGE_BIT);

        glCreateBuffers(1, &spotSsbo_);
        glNamedBufferStorage(spotSsbo_, static_cast<GLsizeiptr>(maxSpots_ * sizeof(GpuSpotLight)),
                             nullptr, GL_DYNAMIC_STORAGE_BIT);
    }

    ~LightBuffer() {
        glDeleteBuffers(1, &spotSsbo_);
        glDeleteBuffers(1, &pointSsbo_);
        glDeleteBuffers(1, &headerUbo_);
    }

    LightBuffer(const LightBuffer&) = delete;
    LightBuffer& operator=(const LightBuffer&) = delete;

    void update(const GpuDirLight& dirLight,
                bool hasDirLight,
                std::span<const GpuPointLight> points,
                std::span<const GpuSpotLight> spots)
    {
        const LightCounts counts{
            .dirCount   = hasDirLight ? 1u : 0u,
            .pointCount = static_cast<std::uint32_t>(std::min(points.size(), maxPoints_)),
            .spotCount  = static_cast<std::uint32_t>(std::min(spots.size(), maxSpots_)),
        };

        glNamedBufferSubData(headerUbo_, 0, sizeof(LightCounts), &counts);
        if (hasDirLight) {
            glNamedBufferSubData(headerUbo_, sizeof(LightCounts), sizeof(GpuDirLight), &dirLight);
        }
        if (counts.pointCount > 0) {
            glNamedBufferSubData(pointSsbo_, 0,
                static_cast<GLsizeiptr>(counts.pointCount * sizeof(GpuPointLight)),
                points.data());
        }
        if (counts.spotCount > 0) {
            glNamedBufferSubData(spotSsbo_, 0,
                static_cast<GLsizeiptr>(counts.spotCount * sizeof(GpuSpotLight)),
                spots.data());
        }
    }

    void bind() const {
        glBindBufferBase(GL_UNIFORM_BUFFER, 1, headerUbo_);
        glBindBufferBase(GL_SHADER_STORAGE_BUFFER, 0, pointSsbo_);
        glBindBufferBase(GL_SHADER_STORAGE_BUFFER, 1, spotSsbo_);
    }

private:
    GLuint headerUbo_ = 0;
    GLuint pointSsbo_ = 0;
    GLuint spotSsbo_  = 0;
    std::size_t maxPoints_ = 0;
    std::size_t maxSpots_  = 0;
};
```

> **참고**: 8장의 `CameraUBO`가 `binding = 0`을 사용한다고 가정하고, 여기서는 `LightHeaderUBO`를 `binding = 1`, 점광/스포트라이트 SSBO를 각각 `binding = 0`, `binding = 1`로 배정했습니다.

### 3단계: 정점 셰이더 (`blinn_phong.vert`)

```glsl
#version 460 core

layout(location = 0) in vec3 aPos;
layout(location = 1) in vec3 aNormal;
layout(location = 2) in vec2 aTexCoord;

layout(std140, binding = 0) uniform CameraUBO {
    mat4 view;
    mat4 projection;
    vec4 cameraPos; // xyz: 월드 카메라 위치
};

uniform mat4 uModel;
uniform mat3 uNormalMatrix;

out VS_OUT {
    vec3 fragPos;
    vec3 normal;
    vec2 texCoord;
} vs_out;

void main() {
    vec4 worldPos = uModel * vec4(aPos, 1.0);
    vs_out.fragPos  = worldPos.xyz;
    vs_out.normal   = uNormalMatrix * aNormal;
    vs_out.texCoord = aTexCoord;

    gl_Position = projection * view * worldPos;
}
```

### 4단계: 프래그먼트 셰이더 (`blinn_phong.frag`)

래스터라이저가 정점 법선을 보간하는 과정에서 길이가 1보다 짧아지므로 프래그먼트 셰이더 시작 부분에서 **반드시 `normalize(fs_in.normal)`**을 다시 수행해야 합니다.

```glsl
#version 460 core

in VS_OUT {
    vec3 fragPos;
    vec3 normal;
    vec2 texCoord;
} fs_in;

out vec4 FragColor;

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

struct SpotLight {
    vec4 position;
    vec4 direction;
    vec4 color;
    vec4 params; // x: cos(inner), y: cos(outer), z: linear, w: quadratic
};

layout(std140, binding = 1) uniform LightHeaderUBO {
    uvec4 counts; // x: dir, y: point, z: spot
    DirLight dirLight;
};

layout(std430, binding = 0) readonly buffer PointLightBuffer {
    PointLight pointLights[];
};

layout(std430, binding = 1) readonly buffer SpotLightBuffer {
    SpotLight spotLights[];
};

uniform vec3  uObjectColor;
uniform float uAmbientStrength;
uniform float uSpecularStrength;
uniform float uShininess;

vec3 calcBlinnPhong(vec3 N, vec3 V, vec3 L, vec3 lightRadiance) {
    float diff = max(dot(N, L), 0.0);
    vec3 diffuse = diff * uObjectColor;

    // 표면이 빛을 받을 때만 정반사 하이라이트를 계산
    vec3 specular = vec3(0.0);
    if (diff > 0.0) {
        vec3 H = normalize(L + V);
        float spec = pow(max(dot(N, H), 0.0), uShininess);
        specular = uSpecularStrength * spec * vec3(1.0);
    }

    return (diffuse + specular) * lightRadiance;
}

void main() {
    vec3 N = normalize(fs_in.normal);
    vec3 V = normalize(cameraPos.xyz - fs_in.fragPos);

    vec3 result = uAmbientStrength * uObjectColor;

    // 1. 방향광
    if (counts.x > 0u) {
        vec3 L = normalize(-dirLight.direction.xyz);
        vec3 radiance = dirLight.color.rgb * dirLight.color.w;
        result += calcBlinnPhong(N, V, L, radiance);
    }

    // 2. 점광
    for (uint i = 0u; i < counts.y; ++i) {
        vec3 toLight = pointLights[i].position.xyz - fs_in.fragPos;
        float dist = length(toLight);
        vec3 L = toLight / max(dist, 0.0001);

        vec3 att = pointLights[i].attenuation.xyz;
        float attenuation = 1.0 / (att.x + att.y * dist + att.z * dist * dist);
        vec3 radiance = pointLights[i].color.rgb * pointLights[i].color.w * attenuation;

        result += calcBlinnPhong(N, V, L, radiance);
    }

    // 3. 스포트라이트
    for (uint i = 0u; i < counts.z; ++i) {
        vec3 toLight = spotLights[i].position.xyz - fs_in.fragPos;
        float dist = length(toLight);
        vec3 L = toLight / max(dist, 0.0001);

        vec3 spotDir = normalize(-spotLights[i].direction.xyz);
        float theta = dot(L, spotDir);
        vec4 p = spotLights[i].params;
        float intensity = clamp((theta - p.y) / max(p.x - p.y, 0.0001), 0.0, 1.0);

        float attenuation = 1.0 / (1.0 + p.z * dist + p.w * dist * dist);
        vec3 radiance = spotLights[i].color.rgb * spotLights[i].color.w * attenuation * intensity;

        result += calcBlinnPhong(N, V, L, radiance);
    }

    FragColor = vec4(result, 1.0);
}
```

`if (diff > 0.0)` 검사는 빛이 표면 **뒷면**을 비추고 있을 때 정반사 하이라이트가 얇은 물체를 뚫고 나오는 현상(Back-side Specular Leak)을 막아 줍니다.

---

## 9.6 자주 겪는 실수와 디버깅 팁

| 증상 | 주요 원인 | 해결 방법 |
| --- | --- | --- |
| 물체 한 면이 아예 까맣거나 뒤집혀 보임 | 법선 방향이 안쪽을 향함 / `dot(N, L)` 부호 오류 | `FragColor = vec4(N * 0.5 + 0.5, 1.0);`으로 법선 시각화 |
| 길게 늘인 상자의 조명이 이상함 | `model` 행렬로 법선을 직접 변환 | `transpose(inverse(mat3(model)))` 법선 행렬 사용 |
| 정반사가 뚝 끊겨 보임 | Phong 모델 + 낮은 `shininess` | Blinn-Phong으로 전환하고 `shininess`를 64~128로 조정 |
| SSBO 광원 값이 0 또는 쓰레기 값 | `std430` 정렬 불일치 | C++에서 `vec4` + `alignas(16)` + `static_assert(sizeof(...))` 적용 |

---

## 요약

- 실시간 기본 조명은 주변광(Ambient), 난반사(Diffuse), 정반사(Specular) 세 성분의 합으로 구성됩니다.
- 모든 조명 벡터(`N`, `L`, `V`)는 같은 좌표 공간의 단위 벡터여야 하며, 보간된 법선은 프래그먼트 셰이더에서 반드시 다시 `normalize`합니다.
- 비균등 스케일링이 포함된 모델의 법선은 `transpose(inverse(mat3(model)))` 법선 행렬로 변환해 표면과의 직교성을 유지해야 합니다.
- Blinn-Phong은 하프웨이 벡터 `H = normalize(L + V)`를 사용해 Phong의 하이라이트 끊김 문제를 해결하고 자연스러운 정반사를 제공합니다.
- 방향광(평행광), 점광(거리 감쇠), 스포트라이트(내·외부 컷오프 코사인 보간)를 UBO와 SSBO(`std430`)로 묶으면 다중 광원을 유연하고 빠르게 처리할 수 있습니다.

---

## 연습문제

1. **법선 시각화 셰이더**: `blinn_phong.frag`에 `uniform int uDebugMode;`를 추가해, `1`일 때는 월드 법선을 RGB(`N * 0.5 + 0.5`)로, `2`일 때는 난반사 성분만, `3`일 때는 정반사 성분만 화면에 출력하도록 확장해 보세요.
2. **비균등 스케일링 실험**: 정육면체에 `(3.0, 0.5, 1.0)` 스케일을 적용한 뒤, `mat3(uModel)`로 변환한 경우와 `uNormalMatrix`로 변환한 경우의 조명 차이를 나란히 비교해 보세요.
3. **Phong vs Blinn-Phong 전환 키**: `uUseBlinnPhong` bool 유니폼을 추가하고 키보드 `B` 키로 실시간 전환할 수 있게 만든 뒤, 낮은 `shininess`(예: `4.0`)에서 정반사 경계 차이를 관찰하세요.
4. **손전등 스포트라이트**: 카메라 위치(`cameraPos.xyz`)와 카메라 전방 벡터를 매 프레임 `GpuSpotLight`에 넣어 1인칭 손전등처럼 작동하도록 구현하세요. `F` 키로 켜고 끌 수 있게 만드세요.
5. **감쇠 계수 분석**: 같은 점광에 대해 `(1.0, 0.09, 0.032)`와 `(1.0, 0.22, 0.20)` 두 세트의 감쇠 계수를 적용했을 때, 거리 `d = 5, 10, 20`에서 각각의 감쇠 비율이 얼마인지 계산하고 시각적 차이를 설명해 보세요.

---

📖 [◀ 이전: 8장. UBO(Uniform Buffer Object)와 SSBO](ch08-UBO와SSBO.md) | [목차](00-목차.md) | [다음: 10장. 재질, 라이팅 맵과 텍스처드 3D ▶](ch10-재질라이팅맵과텍스처드3D.md)
