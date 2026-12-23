# 15장. 섀도우 맵(Shadow Mapping)과 PCF

📖 [◀ 이전: 14장. 프레임버퍼(FBO)와 포스트 프로세싱](ch14-프레임버퍼와포스트프로세싱.md) | [목차](00-목차.md) | [다음: 16장. 인스턴싱과 컴퓨트 셰이더 ▶](ch16-인스턴싱과컴퓨트셰이더.md)

---

아무리 정교한 PBR 재질과 HDR 블룸을 적용해도 물체 아래에 그림자가 없으면 오브젝트가 허공에 떠 있는 것처럼 보입니다. 14장에서 오프스크린 프레임버퍼(FBO)를 익혔으니, 이제 그 지식을 활용해 실시간 3D 그래픽스에서 가장 널리 쓰이는 그림자 기법인 **섀도우 매핑(Shadow Mapping)**을 구현할 차례입니다.

이번 장에서는 깊이 전용 FBO를 DSA로 구축하는 방법, 광원 공간 행렬(`lightSpaceMatrix`) 구성, 섀도우 여드름(Shadow Acne)과 피터 패닝(Peter Panning) 같은 고질적인 아티팩트 완화 기법, 그리고 계단 현상을 부드럽게 다듬어 주는 **3x3 PCF(Percentage-Closer Filtering)**까지 실전 코드로 완성합니다.

---

## 15.1 섀도우 매핑의 원리와 2-패스 구조

섀도우 매핑의 핵심 아이디어는 놀라울 정도로 직관적입니다. **"광원의 눈으로 씬을 바라보았을 때 보이지 않는 곳은 빛이 닿지 않으므로 그림자다."**

이를 GPU에서 구현하기 위해 한 프레임을 두 번의 패스로 나눕니다.

1. **패스 1 — 깊이 패스(Shadow Depth Pass)**: 카메라를 **광원의 위치와 방향**으로 옮겨 씬을 그립니다. 이때 색상은 필요 없고, 가장 가까운 물체까지의 **깊이 값**만 깊이 전용 텍스처(섀도우 맵)에 기록합니다.
2. **패스 2 — 메인 렌더 패스(Main Lighting Pass)**: 평소대로 **메인 카메라** 시점에서 씬을 그리되, 각 픽셀의 월드 좌표를 광원 공간으로 변환합니다. 그런 다음 섀도우 맵에 기록된 깊이(`closestDepth`)와 현재 픽셀의 광원 기준 깊이(`currentDepth`)를 비교합니다.
   - `currentDepth > closestDepth`: 광원과 픽셀 사이에 다른 물체가 가로막고 있음 → **그림자 영역** (직접광 차단, 주변광만 유지)
   - `currentDepth <= closestDepth`: 광원이 직접 보임 → **조명 영역**

### 광원 종류에 따른 투영 행렬

- **방향광(Directional Light, 태양)**: 빛이 무한히 먼 곳에서 평행하게 들어오므로 **정투영(`glm::ortho`)**을 사용합니다.
- **스포트라이트(Spot Light)**: 한 점에서 원뿔 형태로 퍼지므로 **원근 투영(`glm::perspective`)**을 사용합니다.
- **전방향 점광(Point Light)**: 사방으로 빛이 퍼지므로 6면 큐브맵 깊이 텍스처(Omnidirectional Shadow Map)가 필요합니다.

이번 장에서는 가장 대표적인 **방향광 섀도우 맵**을 기준으로 구현합니다.

---

## 15.2 DSA 기반 깊이 전용 FBO 구축

섀도우 맵에는 컬러 버퍼가 전혀 필요하지 않습니다. 14장에서 배운 FBO를 만들되 **깊이 텍스처 하나만 연결**하고, 컬러 읽기/쓰기 버퍼를 `GL_NONE`으로 명시적으로 비활성화합니다.

```cpp
// ShadowMap.hpp
#pragma once

#include <glad/glad.h>
#include <stdexcept>
#include <string>

class ShadowMap {
public:
    explicit ShadowMap(int resolution = 2048)
        : mResolution(resolution)
    {
        glCreateTextures(GL_TEXTURE_2D, 1, &mDepthTex);
        glTextureStorage2D(mDepthTex, 1, GL_DEPTH_COMPONENT24, mResolution, mResolution);

        // PCF를 직접 구현할 때는 GL_NEAREST 또는 GL_LINEAR 사용
        glTextureParameteri(mDepthTex, GL_TEXTURE_MIN_FILTER, GL_NEAREST);
        glTextureParameteri(mDepthTex, GL_TEXTURE_MAG_FILTER, GL_NEAREST);

        // 광원 프러스텀 바깥 영역이 그림자로 칠해지지 않도록 흰색(1.0) 보더 설정
        glTextureParameteri(mDepthTex, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_BORDER);
        glTextureParameteri(mDepthTex, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_BORDER);
        const float borderColor[4] = {1.0f, 1.0f, 1.0f, 1.0f};
        glTextureParameterfv(mDepthTex, GL_TEXTURE_BORDER_COLOR, borderColor);

        glCreateFramebuffers(1, &mFbo);
        glNamedFramebufferTexture(mFbo, GL_DEPTH_ATTACHMENT, mDepthTex, 0);

        // 컬러 어태치먼트가 없음을 반드시 명시해야 FBO 완전성 통과
        glNamedFramebufferDrawBuffer(mFbo, GL_NONE);
        glNamedFramebufferReadBuffer(mFbo, GL_NONE);

        const GLenum status = glCheckNamedFramebufferStatus(mFbo, GL_FRAMEBUFFER);
        if (status != GL_FRAMEBUFFER_COMPLETE) {
            throw std::runtime_error("ShadowMap FBO 생성 실패! 상태: " + std::to_string(status));
        }
    }

    ~ShadowMap()
    {
        if (mDepthTex) glDeleteTextures(1, &mDepthTex);
        if (mFbo) glDeleteFramebuffers(1, &mFbo);
    }

    ShadowMap(const ShadowMap&) = delete;
    ShadowMap& operator=(const ShadowMap&) = delete;

    void BeginPass() const
    {
        glBindFramebuffer(GL_FRAMEBUFFER, mFbo);
        glViewport(0, 0, mResolution, mResolution);
        glClear(GL_DEPTH_BUFFER_BIT);
    }

    static void EndPass(int screenWidth, int screenHeight)
    {
        glBindFramebuffer(GL_FRAMEBUFFER, 0);
        glViewport(0, 0, screenWidth, screenHeight);
    }

    GLuint GetDepthTexture() const { return mDepthTex; }
    int GetResolution() const { return mResolution; }

private:
    GLuint mFbo = 0;
    GLuint mDepthTex = 0;
    int mResolution = 2048;
};
```

> **참고**: `GL_CLAMP_TO_BORDER`와 보더 컬러 `{1.0, 1.0, 1.0, 1.0}`를 지정해 두면, 광원의 직사각형 시야(UV `[0, 1]`) 바깥의 픽셀은 깊이 `1.0`(가장 멀다)으로 샘플링되어 억울하게 그림자로 처리되는 일을 막을 수 있습니다.

---

## 15.3 깊이 패스 셰이더와 광원 공간 행렬

### 광원 공간 행렬(`lightSpaceMatrix`) 계산

방향광은 실제 위치가 없지만, 섀도우 맵을 찍기 위한 가상의 카메라를 씬 중심에서 빛의 반대 방향으로 적당히 띄워 배치합니다.

```cpp
#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>

glm::mat4 ComputeLightSpaceMatrix(const glm::vec3& lightDir,
                                  const glm::vec3& sceneCenter = glm::vec3(0.0f))
{
    const glm::vec3 dir = glm::normalize(lightDir);
    const glm::vec3 lightPos = sceneCenter - dir * 25.0f;

    // 빛이 수직 아래(-Y)를 향할 때 up 벡터가 평행하지 않도록 방어
    const glm::vec3 up = (std::abs(dir.y) > 0.99f)
        ? glm::vec3(0.0f, 0.0f, 1.0f)
        : glm::vec3(0.0f, 1.0f, 0.0f);

    const float orthoExtent = 15.0f;
    const glm::mat4 lightProj = glm::ortho(
        -orthoExtent, orthoExtent,
        -orthoExtent, orthoExtent,
        1.0f, 60.0f
    );
    const glm::mat4 lightView = glm::lookAt(lightPos, sceneCenter, up);

    return lightProj * lightView;
}
```

> **팁**: `orthoExtent`와 `near`/`far` 범위는 **그림자가 필요한 영역에 가능한 한 타이트하게** 잡는 것이 좋습니다. 정투영 박스를 무작정 크게 잡으면 똑같은 `2048x2048` 텍스처 픽셀이 넓은 땅에 흩어져 그림자가 뭉개집니다.

### 깊이 전용 GLSL 460 셰이더

패스 1에서는 프래그먼트의 색상을 출력할 필요가 없으므로 프래그먼트 셰이더는 완전히 비어 있어도 됩니다. (OpenGL이 자동으로 깊이 버퍼에 `gl_FragCoord.z`를 기록합니다.)

```glsl
// shadow_depth.vert
#version 460 core

layout(location = 0) in vec3 aPos;

uniform mat4 uLightSpaceMatrix;
uniform mat4 uModel;

void main()
{
    gl_Position = uLightSpaceMatrix * uModel * vec4(aPos, 1.0);
}
```

```glsl
// shadow_depth.frag
#version 460 core

void main()
{
    // 컬러 어태치먼트가 GL_NONE이므로 깊이 버퍼만 자동 기록됩니다.
    // 알파 컷아웃(나뭇잎 등) 그림자를 지원하려면 여기서 alpha < 0.5 일 때 discard 합니다.
}
```

---

## 15.4 섀도우 아티팩트와 완화 기법

순진하게 `currentDepth > closestDepth`로만 비교하면 화면 전체에 줄무늬가 생기는 끔찍한 결과를 마주하게 됩니다. 실무에서 반드시 알아야 할 대표적인 문제들과 해결책입니다.

### 1. 섀도우 여드름(Shadow Acne)

섀도우 맵은 유한한 해상도(`2048x2048`)의 격자이므로, 비스듬한 표면의 여러 프래그먼트가 같은 섀도우 맵 텍셀을 공유합니다. 그중 절반은 기록된 깊이보다 살짝 멀리 떨어져 있어 **자기 자신이 자기 자신에게 그림자를 드리우는** 줄무늬 현상이 발생합니다.

해결책은 표면의 법선 `N`과 광원 방향 `L`의 각도에 따라 동적으로 **경사 기반 바이어스(Slope-Scaled Bias)**를 주는 것입니다.

```glsl
vec3 N = normalize(vNormal);
vec3 L = normalize(-uLightDir); // 표면 -> 광원 방향
float bias = max(0.005 * (1.0 - dot(N, L)), 0.0005);

float shadow = (currentDepth - bias > closestDepth) ? 1.0 : 0.0;
```

빛이 표면에 수직으로 들어올 때는 아주 작은 바이어스(`0.0005`)만 주고, 비스듬히 스칠 때만 바이어스를 키워 여드름을 깔끔하게 제거합니다.

### 2. 피터 패닝(Peter Panning)

바이어스를 너무 크게 주면, 이번에는 물체 바닥과 그림자 사이에 틈이 생겨 오브젝트가 둥둥 떠 보이는 **피터 패닝**이 발생합니다.

- 1차 해결책: 경사 기반 바이어스 계수를 최대한 작게 튜닝합니다.
- 2차 보조 기법(전면 컬링): 닫힌 두께감 있는 메시라면 깊이 패스에서만 `glCullFace(GL_FRONT)`로 **뒷면 깊이**를 기록합니다. 자기 표면과의 충돌을 크게 줄여 주지만, 벽이 얇은 단일 평면(바닥, 나뭇잎)에는 사용하면 안 됩니다.

### 3. 원평면(`far`) 바깥 영역 처리

픽셀이 광원의 원평면보다 더 멀리 있으면 `projCoords.z > 1.0`이 됩니다. 이때는 무조건 그림자가 아닌(`0.0`) 상태로 반환해야 광원 박스 끝에서 뜬금없는 그림자 경계가 생기지 않습니다.

| 아티팩트 | 원인 | 주요 해결책 |
| --- | --- | --- |
| 섀도우 여드름(줄무늬) | 섀도우 맵 텍셀 해상도 한계로 자기 자신과 충돌 | 경사 기반 바이어스(Slope-scaled bias) |
| 피터 패닝(공중 부양) | 과도하게 큰 바이어스 값 | 바이어스 최소화, (닫힌 메시 한정) 깊이 패스 `GL_FRONT` 컬링 |
| 프러스텀 바깥이 전부 어두움 | UV가 `[0, 1]` 범위를 벗어남 | `GL_CLAMP_TO_BORDER`(흰색), `projCoords.z > 1.0` 예외 처리 |
| 톱니 모양 계단 현상 | 단일 텍셀 이진(0/1) 비교 | **PCF 필터링**, 해상도 상향, 프러스텀 타이트닝 |

---

## 15.5 PCF(Percentage-Closer Filtering)와 부드러운 그림자

단일 텍셀만 검사하면 그림자 경계가 항상 `0.0`(완전 밝음) 또는 `1.0`(완전 어두움)이라서 톱니처럼 거칩니다. **PCF(Percentage-Closer Filtering)**는 주변 텍셀(예: 3x3 = 9개)을 각각 깊이 비교한 뒤, **그림자로 판정된 비율을 평균**내어 경계를 부드럽게 만드는 기법입니다.

> **참고**: 깊이 값 자체를 먼저 평균 낸 뒤 비교하면 안 됩니다! 반드시 **각 샘플마다 깊이 비교(0 또는 1)를 먼저 수행한 다음 그 결과를 평균**내야 올바른 부드러운 그림자가 나옵니다.

### 3x3 PCF GLSL 460 구현

```glsl
// lighting_shadow.frag (일부)
#version 460 core

layout(location = 0) in vec3 vWorldPos;
layout(location = 1) in vec3 vNormal;
layout(location = 2) in vec4 vLightSpacePos;

layout(binding = 1) uniform sampler2D uShadowMap;
uniform vec3 uLightDir;

float CalculateShadowPCF(vec4 lightSpacePos, vec3 normal, vec3 lightDir)
{
    // 원근 나눗셈 (방향광 정투영에서는 w == 1.0이지만, 스포트라이트 겸용으로 유지)
    vec3 projCoords = lightSpacePos.xyz / lightSpacePos.w;

    // [-1, 1] NDC -> [0, 1] 텍스처 UV 및 깊이 범위 변환
    projCoords = projCoords * 0.5 + 0.5;

    // 광원 원평면 바깥은 그림자 없음
    if (projCoords.z > 1.0) {
        return 0.0;
    }

    float currentDepth = projCoords.z;
    float bias = max(0.005 * (1.0 - dot(normal, lightDir)), 0.0005);

    vec2 texelSize = 1.0 / vec2(textureSize(uShadowMap, 0));
    float shadow = 0.0;

    // 3x3 주변 텍셀 샘플링
    for (int x = -1; x <= 1; ++x) {
        for (int y = -1; y <= 1; ++y) {
            float pcfDepth = texture(uShadowMap, projCoords.xy + vec2(x, y) * texelSize).r;
            shadow += (currentDepth - bias > pcfDepth) ? 1.0 : 0.0;
        }
    }

    return shadow / 9.0;
}
```

### 메인 조명 계산과 결합

계산된 `shadow` 값(`[0.0, 1.0]`)은 **주변광(Ambient)에는 곱하지 않고, 직접광(Diffuse + Specular)에만 `(1.0 - shadow)`를 곱해** 차단합니다. 그래야 그림자 영역도 완전히 까맣게 죽지 않고 하늘빛/주변광으로 자연스럽게 보입니다.

```glsl
vec3 L = normalize(-uLightDir);
vec3 N = normalize(vNormal);

float shadow = CalculateShadowPCF(vLightSpacePos, N, L);

vec3 ambient = ComputeAmbient();
vec3 directLighting = ComputeDiffuseAndSpecular(N, L); // Blinn-Phong 또는 PBR 직접광

vec3 finalColor = ambient + (1.0 - shadow) * directLighting;
```

### 하드웨어 비교 샘플러(`sampler2DShadow`) 팁

OpenGL 4.6에서는 섀도우 텍스처에 `GL_TEXTURE_COMPARE_MODE = GL_COMPARE_REF_TO_TEXTURE`, `GL_TEXTURE_COMPARE_FUNC = GL_LEQUAL`, `GL_LINEAR` 필터를 설정하고 GLSL에서 `sampler2DShadow`를 사용하면 GPU가 **하드웨어 수준에서 2x2 PCF를 단일 `texture()` 호출로 가속**해 줍니다.

```cpp
// 하드웨어 2x2 PCF용 파라미터 예시
glTextureParameteri(mDepthTex, GL_TEXTURE_COMPARE_MODE, GL_COMPARE_REF_TO_TEXTURE);
glTextureParameteri(mDepthTex, GL_TEXTURE_COMPARE_FUNC, GL_LEQUAL);
glTextureParameteri(mDepthTex, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTextureParameteri(mDepthTex, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
```

### 2-패스 통합 렌더 루프

```cpp
const glm::mat4 lightSpaceMatrix = ComputeLightSpaceMatrix(sunDirection);

// === 패스 1: 깊이 전용 섀도우 패스 ===
shadowMap.BeginPass();
glEnable(GL_DEPTH_TEST);
shadowDepthShader.Use();
shadowDepthShader.SetMat4("uLightSpaceMatrix", lightSpaceMatrix);
DrawSceneGeometry(shadowDepthShader); // 바닥 및 모든 그림자 캐스터
ShadowMap::EndPass(windowWidth, windowHeight);

// === 패스 2: 메인 렌더링 패스 ===
glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
mainShader.Use();
mainShader.SetMat4("uLightSpaceMatrix", lightSpaceMatrix);
mainShader.SetVec3("uLightDir", sunDirection);
glBindTextureUnit(1, shadowMap.GetDepthTexture());
DrawSceneGeometry(mainShader);
```

---

## 15.6 실전 팁: 섀도우 맵 품질 향상과 캐스케이드(CSM) 개요

실제 게임처럼 카메라가 넓은 월드를 자유롭게 돌아다니는 환경에서는 두 가지 고급 주제를 만나게 됩니다.

1. **텍셀 스내핑(Texel Snapping)**: 광원 프러스텀을 카메라 위치에 따라 움직이면, 섀도우 맵 텍셀 경계와 월드 좌표가 미세하게 어긋나 그림자 가장자리가 지글거리며 떨리는(Shadow Swimming) 현상이 생깁니다. 광원 뷰 공간에서 `sceneCenter`를 텍셀 크기(`worldUnitsPerTexel`)의 정수 배수로 반올림해 고정하면 이 떨림을 깔끔하게 없앨 수 있습니다.
2. **캐스케이드 섀도우 맵(CSM, Cascaded Shadow Maps)**: 카메라의 시야 프러스텀을 근거리/중거리/원거리(예: 3~4구간)로 쪼개어 각 구간마다 별도의 섀도우 맵을 렌더링합니다. 가까이 있는 오브젝트는 고해상도 선명한 그림자를 얻고, 먼 산과 빌딩은 넓은 범위를 효율적으로 덮을 수 있어 현대 오픈월드 엔진의 표준 기법으로 자리 잡았습니다.

---

## 요약

- 섀도우 매핑은 **1) 광원 시점 깊이 전용 FBO 패스**와 **2) 카메라 시점 깊이 비교 패스**로 구성된 2-패스 기법입니다.
- 깊이 전용 FBO는 `GL_DEPTH_COMPONENT24` 텍스처 하나만 연결하고 `glNamedFramebufferDrawBuffer`/`ReadBuffer`를 모두 `GL_NONE`으로 설정해 완성합니다.
- `GL_CLAMP_TO_BORDER`와 흰색 보더 컬러 `{1, 1, 1, 1}`, 그리고 `projCoords.z > 1.0` 예외 처리를 해 주면 광원 프러스텀 밖이 어둡게 깨지지 않습니다.
- **섀도우 여드름**은 경사 기반 바이어스(Slope-scaled bias)로 완화하고, 바이어스가 지나쳐 생기는 **피터 패닝**에 주의하세요.
- **3x3 PCF**는 각 주변 텍셀마다 깊이 비교(0/1)를 먼저 수행한 뒤 결과를 평균내어 계단 현상을 부드럽게 만듭니다. 그림자는 **직접광(Diffuse + Specular)에만** `(1.0 - shadow)`로 적용합니다.

---

## 연습문제

1. 본문의 `ShadowMap` 클래스와 `ComputeLightSpaceMatrix`를 연결해, 섀도우 맵 깊이 버퍼를 화면 구석의 작은 사각형에 흑백으로 디버깅 출력해 보세요.
2. `CalculateShadowPCF`에서 `bias`를 `0.0`, `0.005`, `0.05`로 바꿔 가며 섀도우 여드름과 피터 패닝이 나타나는 임계점을 직접 관찰하세요.
3. PCF 샘플링 커널을 `3x3`(9회)에서 `5x5`(25회)로 확장해 보고, 그림자 경계의 부드러움과 프레임 타임 변화를 비교해 보세요.
4. `ShadowMap`을 `GL_TEXTURE_COMPARE_MODE = GL_COMPARE_REF_TO_TEXTURE`와 `sampler2DShadow`를 사용하도록 리팩터링해 하드웨어 2x2 PCF 가속의 결과를 확인해 보세요.
5. **보너스**: `ShadowMap`을 14장의 `HdrFramebuffer`와 결합해 `섀도우 깊이 패스 → HDR 씬 렌더링 패스 → 톤 매핑 출력`으로 이어지는 3-패스 파이프라인을 완성해 보세요.

---

📖 [◀ 이전: 14장. 프레임버퍼(FBO)와 포스트 프로세싱](ch14-프레임버퍼와포스트프로세싱.md) | [목차](00-목차.md) | [다음: 16장. 인스턴싱과 컴퓨트 셰이더 ▶](ch16-인스턴싱과컴퓨트셰이더.md)
