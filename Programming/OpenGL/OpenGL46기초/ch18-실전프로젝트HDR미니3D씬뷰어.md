# 18장. 실전 프로젝트: HDR 미니 3D 씬 뷰어

📖 [◀ 이전: 17장. 프로파일링, RenderDoc 디버깅과 이식성](ch17-프로파일링RenderDoc디버깅과이식성.md) | [목차](00-목차.md) | [다음: 부록. OpenGL 4.6 빠른 참조 ▶](appendix-부록.md)

---

지금까지 우리는 GLFW/GLAD 초기화, DSA 기반 버퍼·텍스처 관리, GLSL 460 셰이더, UBO, Blinn-Phong 조명, 텍스처드 메시, 프레임버퍼 기반 HDR 후처리, 3×3 PCF 섀도우 맵, 인스턴싱, RenderDoc 디버깅까지 현대 OpenGL 4.6의 핵심 축을 하나씩 익혔습니다.

이번 장에서는 이 모든 조각을 하나의 깔끔한 실전 프로젝트인 **HDR 미니 3D 씬 뷰어**로 통합합니다. 복잡한 프레임워크 대신 읽기 쉬운 C++20 클래스와 3개의 렌더 패스(섀도우 맵 → HDR 씬 렌더링 → ACES 톤 매핑)로 구성해, 처음부터 끝까지 동작 원리를 완전히 장악할 수 있도록 설계했습니다.

---

## 18.1 전체 아키텍처와 3패스 렌더링 파이프라인

뷰어의 프로젝트 디렉터리 구조는 다음과 같습니다.

```text
hdr-mini-viewer/
├── CMakeLists.txt
├── src/
│   ├── main.cpp              # 창 생성, 메인 루프, 입력·리사이즈 처리
│   ├── OrbitCamera.hpp       # 마우스 드래그/휠 기반 오빗 카메라
│   ├── RenderTargets.hpp     # DSA ShadowMap 및 HdrFramebuffer RAII 래퍼
│   └── SceneData.hpp         # UBO 구조체(std140) 및 렌더링 상수
└── shaders/
    ├── shadow.vert           # 1패스: 광원 시점 깊이 렌더링
    ├── scene.vert            # 2패스: 월드/법선/광원 공간 좌표 변환
    ├── scene.frag            # 2패스: 텍스처 + Blinn-Phong + 3x3 PCF 그림자
    ├── tonemap.vert          # 3패스: 풀스크린 삼각형 생성(VAO 속성 없음)
    └── tonemap.frag          # 3패스: 노출 조절 + ACES 톤 매핑 + 감마 보정
```

매 프레임은 정확히 다음 세 패스로 진행됩니다.

| 패스 | 렌더 타깃 | 해상도 | 핵심 작업 |
|---|---|---|---|
| **Pass 1. Shadow Pass** | `ShadowMap` (Depth32F) | `2048 × 2048` | 방향광 시점에서 깊이만 기록, 전면 컬링으로 섀도우 여드름 완화 |
| **Pass 2. HDR Scene Pass** | `HdrFramebuffer` (RGBA16F + Depth24) | 창 크기 (`width × height`) | UBO 카메라·광원 공유, Blinn-Phong 조명, 3×3 PCF 그림자 적용 |
| **Pass 3. Tone Mapping Pass** | 기본 프레임버퍼 (`0`) | 창 크기 (`width × height`) | 풀스크린 삼각형으로 HDR → LDR(ACES Filmic) 변환 및 감마 보정 |

> **참고**: 3패스에서 버텍스 버퍼를 전혀 만들지 않고 **빈 VAO + `glDrawArrays(GL_TRIANGLES, 0, 3)`**으로 화면 전체를 덮는 큰 삼각형 1개를 그리는 기법(Fullscreen Triangle)은 사각형(2삼각형) 대비 대각선 이음새에서의 쿼드 오버셰이딩이 없어 현대 렌더러에서 표준처럼 쓰입니다.

---

## 18.2 공통 데이터 구조(`std140`)와 오빗 카메라

### `SceneData.hpp`

C++ 구조체와 GLSL `std140` 유니폼 블록의 정렬을 정확히 일치시킵니다. `glm::vec3` 뒤에 `float` 패딩을 명시해 16바이트 경계를 지킵니다.

```cpp
// src/SceneData.hpp (C++20)
#pragma once
#include <glm/glm.hpp>

struct alignas(16) CameraBlock {
    glm::mat4 view{1.0f};
    glm::mat4 proj{1.0f};
    glm::vec3 viewPos{0.0f};
    float pad0 = 0.0f;
};

struct alignas(16) LightBlock {
    glm::mat4 lightSpaceMatrix{1.0f};
    glm::vec3 direction{-0.5f, -1.0f, -0.4f};
    float intensity = 3.5f; // HDR 범위 광원 세기 (> 1.0)
    glm::vec3 color{1.0f, 0.96f, 0.90f};
    float ambientStrength = 0.08f;
};

static_assert(sizeof(CameraBlock) == 144, "CameraBlock std140 size mismatch");
static_assert(sizeof(LightBlock) == 96, "LightBlock std140 size mismatch");

namespace Binding {
    constexpr unsigned int CameraUbo = 0;
    constexpr unsigned int LightUbo = 1;
    constexpr unsigned int AlbedoTex = 0;
    constexpr unsigned int ShadowMapTex = 1;
}
```

`static_assert`로 UBO 크기를 컴파일 타임에 검증해 두면 정렬 실수로 인한 기괴한 조명 버그를 원천 차단할 수 있습니다.

### `OrbitCamera.hpp`

마우스 왼쪽 드래그로 회전(Yaw/Pitch), 휠로 줌(Distance)하는 오빗 카메라입니다.

```cpp
// src/OrbitCamera.hpp (C++20)
#pragma once
#include <algorithm>
#include <cmath>
#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>

class OrbitCamera {
public:
    glm::vec3 target{0.0f, 0.5f, 0.0f};
    float distance = 7.0f;
    float yawDeg = 35.0f;
    float pitchDeg = 22.0f;
    float fovDeg = 45.0f;

    void rotate(float deltaYaw, float deltaPitch) {
        yawDeg += deltaYaw;
        pitchDeg = std::clamp(pitchDeg + deltaPitch, -80.0f, 80.0f);
    }

    void zoom(float deltaScroll) {
        distance = std::clamp(distance - deltaScroll * 0.6f, 2.0f, 30.0f);
    }

    [[nodiscard]] glm::vec3 position() const {
        const float yaw = glm::radians(yawDeg);
        const float pitch = glm::radians(pitchDeg);
        const float cp = std::cos(pitch);
        return target + distance * glm::vec3(
            cp * std::cos(yaw),
            std::sin(pitch),
            cp * std::sin(yaw)
        );
    }

    [[nodiscard]] glm::mat4 viewMatrix() const {
        return glm::lookAt(position(), target, glm::vec3(0.0f, 1.0f, 0.0f));
    }

    [[nodiscard]] glm::mat4 projMatrix(float aspect) const {
        return glm::perspective(glm::radians(fovDeg), std::max(aspect, 0.01f), 0.1f, 100.0f);
    }
};
```

---

## 18.3 DSA 기반 `ShadowMap`과 `HdrFramebuffer`

창 크기가 바뀔 때 `HdrFramebuffer`를 안전하게 재생성하는 `resize()` 메서드까지 포함합니다.

```cpp
// src/RenderTargets.hpp (C++20, OpenGL 4.6 DSA)
#pragma once
#include <glad/glad.h>
#include <array>
#include <stdexcept>

class ShadowMap {
public:
    explicit ShadowMap(GLsizei size = 2048) : size_(size) {
        glCreateTextures(GL_TEXTURE_2D, 1, &depthTex_);
        glTextureStorage2D(depthTex_, 1, GL_DEPTH_COMPONENT32F, size_, size_);
        glTextureParameteri(depthTex_, GL_TEXTURE_MIN_FILTER, GL_NEAREST);
        glTextureParameteri(depthTex_, GL_TEXTURE_MAG_FILTER, GL_NEAREST);
        glTextureParameteri(depthTex_, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_BORDER);
        glTextureParameteri(depthTex_, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_BORDER);
        const std::array<float, 4> border{1.0f, 1.0f, 1.0f, 1.0f};
        glTextureParameterfv(depthTex_, GL_TEXTURE_BORDER_COLOR, border.data());

        glCreateFramebuffers(1, &fbo_);
        glNamedFramebufferTexture(fbo_, GL_DEPTH_ATTACHMENT, depthTex_, 0);
        glNamedFramebufferDrawBuffer(fbo_, GL_NONE);
        glNamedFramebufferReadBuffer(fbo_, GL_NONE);

        if (glCheckNamedFramebufferStatus(fbo_, GL_FRAMEBUFFER) != GL_FRAMEBUFFER_COMPLETE) {
            throw std::runtime_error("ShadowMap FBO is incomplete");
        }
    }

    ~ShadowMap() {
        if (fbo_) glDeleteFramebuffers(1, &fbo_);
        if (depthTex_) glDeleteTextures(1, &depthTex_);
    }

    ShadowMap(const ShadowMap&) = delete;
    ShadowMap& operator=(const ShadowMap&) = delete;

    [[nodiscard]] GLuint fbo() const noexcept { return fbo_; }
    [[nodiscard]] GLuint depthTexture() const noexcept { return depthTex_; }
    [[nodiscard]] GLsizei size() const noexcept { return size_; }

private:
    GLuint fbo_ = 0;
    GLuint depthTex_ = 0;
    GLsizei size_ = 2048;
};

class HdrFramebuffer {
public:
    HdrFramebuffer(GLsizei width, GLsizei height) { create(width, height); }

    ~HdrFramebuffer() { destroy(); }

    HdrFramebuffer(const HdrFramebuffer&) = delete;
    HdrFramebuffer& operator=(const HdrFramebuffer&) = delete;

    void resize(GLsizei width, GLsizei height) {
        if (width <= 0 || height <= 0 || (width == width_ && height == height_)) {
            return;
        }
        destroy();
        create(width, height);
    }

    [[nodiscard]] GLuint fbo() const noexcept { return fbo_; }
    [[nodiscard]] GLuint colorTexture() const noexcept { return colorTex_; }
    [[nodiscard]] GLsizei width() const noexcept { return width_; }
    [[nodiscard]] GLsizei height() const noexcept { return height_; }

private:
    void create(GLsizei width, GLsizei height) {
        width_ = width;
        height_ = height;

        glCreateTextures(GL_TEXTURE_2D, 1, &colorTex_);
        glTextureStorage2D(colorTex_, 1, GL_RGBA16F, width_, height_);
        glTextureParameteri(colorTex_, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
        glTextureParameteri(colorTex_, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
        glTextureParameteri(colorTex_, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);
        glTextureParameteri(colorTex_, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_EDGE);

        glCreateRenderbuffers(1, &depthRbo_);
        glNamedRenderbufferStorage(depthRbo_, GL_DEPTH_COMPONENT24, width_, height_);

        glCreateFramebuffers(1, &fbo_);
        glNamedFramebufferTexture(fbo_, GL_COLOR_ATTACHMENT0, colorTex_, 0);
        glNamedFramebufferRenderbuffer(fbo_, GL_DEPTH_ATTACHMENT, GL_RENDERBUFFER, depthRbo_);

        if (glCheckNamedFramebufferStatus(fbo_, GL_FRAMEBUFFER) != GL_FRAMEBUFFER_COMPLETE) {
            throw std::runtime_error("HdrFramebuffer FBO is incomplete");
        }
    }

    void destroy() {
        if (fbo_) { glDeleteFramebuffers(1, &fbo_); fbo_ = 0; }
        if (depthRbo_) { glDeleteRenderbuffers(1, &depthRbo_); depthRbo_ = 0; }
        if (colorTex_) { glDeleteTextures(1, &colorTex_); colorTex_ = 0; }
    }

    GLuint fbo_ = 0;
    GLuint colorTex_ = 0;
    GLuint depthRbo_ = 0;
    GLsizei width_ = 0;
    GLsizei height_ = 0;
};
```

---

## 18.4 핵심 GLSL 460 셰이더 5종

### 1) `shadow.vert` (Pass 1)

```glsl
#version 460 core
layout(location = 0) in vec3 aPos;

layout(std140, binding = 1) uniform LightBlock {
    mat4 uLightSpaceMatrix;
    vec3 uLightDir;
    float uLightIntensity;
    vec3 uLightColor;
    float uAmbientStrength;
};

layout(location = 0) uniform mat4 uModel;

void main() {
    gl_Position = uLightSpaceMatrix * uModel * vec4(aPos, 1.0);
}
```

### 2) `scene.vert` (Pass 2)

```glsl
#version 460 core
layout(location = 0) in vec3 aPos;
layout(location = 1) in vec3 aNormal;
layout(location = 2) in vec2 aUV;

layout(std140, binding = 0) uniform CameraBlock {
    mat4 uView;
    mat4 uProj;
    vec3 uViewPos;
    float _pad0;
};

layout(std140, binding = 1) uniform LightBlock {
    mat4 uLightSpaceMatrix;
    vec3 uLightDir;
    float uLightIntensity;
    vec3 uLightColor;
    float uAmbientStrength;
};

layout(location = 0) uniform mat4 uModel;

layout(location = 0) out vec3 vWorldPos;
layout(location = 1) out vec3 vNormal;
layout(location = 2) out vec2 vUV;
layout(location = 3) out vec4 vLightSpacePos;

void main() {
    vec4 worldPos = uModel * vec4(aPos, 1.0);
    vWorldPos = worldPos.xyz;
    vNormal = normalize(transpose(inverse(mat3(uModel))) * aNormal);
    vUV = aUV;
    vLightSpacePos = uLightSpaceMatrix * worldPos;
    gl_Position = uProj * uView * worldPos;
}
```

### 3) `scene.frag` (Pass 2: 선형 색공간 Blinn-Phong + 3×3 PCF)

```glsl
#version 460 core
layout(location = 0) in vec3 vWorldPos;
layout(location = 1) in vec3 vNormal;
layout(location = 2) in vec2 vUV;
layout(location = 3) in vec4 vLightSpacePos;

layout(std140, binding = 0) uniform CameraBlock {
    mat4 uView;
    mat4 uProj;
    vec3 uViewPos;
    float _pad0;
};

layout(std140, binding = 1) uniform LightBlock {
    mat4 uLightSpaceMatrix;
    vec3 uLightDir;
    float uLightIntensity;
    vec3 uLightColor;
    float uAmbientStrength;
};

layout(binding = 0) uniform sampler2D uAlbedoMap;
layout(binding = 1) uniform sampler2D uShadowMap;

layout(location = 1) uniform vec3 uBaseColor;
layout(location = 2) uniform float uShininess;

layout(location = 0) out vec4 FragColor;

float computeShadowPcf(vec4 lightSpacePos, vec3 normal, vec3 lightDir) {
    vec3 projCoords = lightSpacePos.xyz / lightSpacePos.w;
    projCoords = projCoords * 0.5 + 0.5;

    if (projCoords.z > 1.0) {
        return 0.0;
    }

    float currentDepth = projCoords.z;
    float bias = max(0.005 * (1.0 - dot(normal, lightDir)), 0.0005);

    vec2 texelSize = 1.0 / vec2(textureSize(uShadowMap, 0));
    float shadow = 0.0;
    for (int x = -1; x <= 1; ++x) {
        for (int y = -1; y <= 1; ++y) {
            float pcfDepth = texture(uShadowMap, projCoords.xy + vec2(x, y) * texelSize).r;
            shadow += (currentDepth - bias > pcfDepth) ? 1.0 : 0.0;
        }
    }
    return shadow / 9.0;
}

void main() {
    vec3 albedo = texture(uAlbedoMap, vUV).rgb * uBaseColor;
    vec3 N = normalize(vNormal);
    vec3 L = normalize(-uLightDir);
    vec3 V = normalize(uViewPos - vWorldPos);
    vec3 H = normalize(L + V);

    vec3 radiance = uLightColor * uLightIntensity;
    vec3 ambient = uAmbientStrength * albedo;

    float NdotL = max(dot(N, L), 0.0);
    vec3 diffuse = NdotL * albedo * radiance;

    float spec = (NdotL > 0.0) ? pow(max(dot(N, H), 0.0), uShininess) : 0.0;
    vec3 specular = spec * radiance * 0.4;

    float shadow = computeShadowPcf(vLightSpacePos, N, L);
    vec3 color = ambient + (1.0 - shadow) * (diffuse + specular);

    FragColor = vec4(color, 1.0); // HDR 선형 공간 출력
}
```

### 4) `tonemap.vert` & `tonemap.frag` (Pass 3: ACES Filmic 톤 매핑)

```glsl
// tonemap.vert
#version 460 core
layout(location = 0) out vec2 vUV;

void main() {
    // 버텍스 버퍼 없이 gl_VertexID(0, 1, 2)만으로 풀스크린 삼각형 생성
    vec2 pos = vec2((gl_VertexID << 1) & 2, gl_VertexID & 2);
    vUV = pos;
    gl_Position = vec4(pos * 2.0 - 1.0, 0.0, 1.0);
}
```

```glsl
// tonemap.frag
#version 460 core
layout(location = 0) in vec2 vUV;
layout(binding = 0) uniform sampler2D uHdrColor;
layout(location = 0) uniform float uExposure;

layout(location = 0) out vec4 FragColor;

// ACES Filmic 근사 곡선 (Narkowicz 2015)
vec3 acesFilm(vec3 x) {
    const float a = 2.51;
    const float b = 0.03;
    const float c = 2.43;
    const float d = 0.59;
    const float e = 0.14;
    return clamp((x * (a * x + b)) / (x * (c * x + d) + e), 0.0, 1.0);
}

void main() {
    vec3 hdr = texture(uHdrColor, vUV).rgb;
    vec3 mapped = acesFilm(hdr * uExposure);
    // 선형 -> sRGB 감마 보정
    vec3 srgb = pow(mapped, vec3(1.0 / 2.2));
    FragColor = vec4(srgb, 1.0);
}
```

---

## 18.5 메인 렌더 루프 통합 (`main.cpp` 핵심부)

프레임버퍼 리사이즈 콜백에서 `hdrFbo.resize(w, h)`를 호출하고, 매 프레임 UBO 갱신 후 3개의 패스를 순서대로 실행합니다. `glBindTextureUnit`은 OpenGL 4.5+ DSA 함수로, `glActiveTexture` + `glBindTexture` 2줄을 1줄로 줄여 줍니다.

```cpp
// 메인 루프 핵심 코드 (초기화 및 셰이더/메시 로드는 앞 장의 RAII 클래스 재사용)
GLuint cameraUbo = 0, lightUbo = 0, emptyVao = 0;
glCreateBuffers(1, &cameraUbo);
glNamedBufferStorage(cameraUbo, sizeof(CameraBlock), nullptr, GL_DYNAMIC_STORAGE_BIT);
glCreateBuffers(1, &lightUbo);
glNamedBufferStorage(lightUbo, sizeof(LightBlock), nullptr, GL_DYNAMIC_STORAGE_BIT);
glCreateVertexArrays(1, &emptyVao);

glBindBufferBase(GL_UNIFORM_BUFFER, Binding::CameraUbo, cameraUbo);
glBindBufferBase(GL_UNIFORM_BUFFER, Binding::LightUbo, lightUbo);

ShadowMap shadowMap(2048);
HdrFramebuffer hdrFbo(fbWidth, fbHeight);
float exposure = 1.0f;

while (!glfwWindowShouldClose(window)) {
    glfwPollEvents();
    glfwGetFramebufferSize(window, &fbWidth, &fbHeight);
    if (fbWidth == 0 || fbHeight == 0) {
        continue; // 최소화 상태 보호
    }
    hdrFbo.resize(fbWidth, fbHeight);

    // 키보드로 노출(Exposure) 실시간 조절 (Up/Down 또는 Q/E)
    if (glfwGetKey(window, GLFW_KEY_E) == GLFW_PRESS) exposure += 0.02f;
    if (glfwGetKey(window, GLFW_KEY_Q) == GLFW_PRESS) exposure = std::max(0.1f, exposure - 0.02f);

    // UBO 업데이트
    const float aspect = static_cast<float>(fbWidth) / static_cast<float>(fbHeight);
    CameraBlock cam{};
    cam.view = camera.viewMatrix();
    cam.proj = camera.projMatrix(aspect);
    cam.viewPos = camera.position();
    glNamedBufferSubData(cameraUbo, 0, sizeof(cam), &cam);

    LightBlock light{};
    light.direction = glm::normalize(glm::vec3(-0.5f, -1.0f, -0.4f));
    const glm::vec3 lightPos = -light.direction * 12.0f;
    const glm::mat4 lightView = glm::lookAt(lightPos, glm::vec3(0.0f), glm::vec3(0.0f, 1.0f, 0.0f));
    const glm::mat4 lightProj = glm::ortho(-10.0f, 10.0f, -10.0f, 10.0f, 1.0f, 30.0f);
    light.lightSpaceMatrix = lightProj * lightView;
    glNamedBufferSubData(lightUbo, 0, sizeof(light), &light);

    // --- Pass 1: Shadow Map ---
    glBindFramebuffer(GL_FRAMEBUFFER, shadowMap.fbo());
    glViewport(0, 0, shadowMap.size(), shadowMap.size());
    glEnable(GL_DEPTH_TEST);
    glEnable(GL_CULL_FACE);
    glCullFace(GL_FRONT); // 섀도우 여드름 완화
    glClear(GL_DEPTH_BUFFER_BIT);
    glUseProgram(shadowShader.id());
    drawSceneGeometry(shadowShader);

    // --- Pass 2: HDR Scene Pass ---
    glBindFramebuffer(GL_FRAMEBUFFER, hdrFbo.fbo());
    glViewport(0, 0, fbWidth, fbHeight);
    glCullFace(GL_BACK);
    glClearColor(0.04f, 0.05f, 0.08f, 1.0f);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
    glUseProgram(sceneShader.id());
    glBindTextureUnit(Binding::ShadowMapTex, shadowMap.depthTexture());
    drawSceneGeometry(sceneShader);

    // --- Pass 3: Tone Mapping (HDR -> Default Framebuffer) ---
    glBindFramebuffer(GL_FRAMEBUFFER, 0);
    glViewport(0, 0, fbWidth, fbHeight);
    glDisable(GL_DEPTH_TEST);
    glUseProgram(tonemapShader.id());
    glUniform1f(0, exposure);
    glBindTextureUnit(0, hdrFbo.colorTexture());
    glBindVertexArray(emptyVao);
    glDrawArrays(GL_TRIANGLES, 0, 3);

    glfwSwapBuffers(window);
}
```

---

## 18.6 완성 점검 체크리스트와 흔한 실수

| 증상 | 점검할 위치 |
|---|---|
| 창 최소화 후 복귀 시 크래시 | `fbWidth == 0 \|\| fbHeight == 0` 방어 코드 및 `HdrFramebuffer::resize()` 확인 |
| 씬이 어둡거나 노출 조절이 안 먹힘 | `uExposure` 유니폼 위치(`location = 0`)와 `GL_RGBA16F` 포맷 확인 |
| 그림자가 아예 안 보이거나 반대편에 찍힘 | `light.direction` 부호(`-uLightDir`)와 `lightProj` 직교 볼륨(`-10 ~ 10`) 범위 확인 |
| 화면 좌하단 일부만 그려짐 | Pass 2·3 진입 시 `glViewport(0, 0, fbWidth, fbHeight)` 복구 여부 확인 |
| 리소스 색상이 너무 하얗게 뜸(이중 감마) | 알베도 텍스처를 `GL_SRGB8_ALPHA8`로 로드했는지 확인(이미 `sRGB`를 선형으로 샘플링해야 함) |

---

## 요약

- 18장 뷰어는 **섀도우 맵(Pass 1) → HDR 씬 렌더링(Pass 2) → ACES 톤 매핑(Pass 3)**의 3패스 구조로 현대 OpenGL 4.6 핵심 기능을 모두 통합합니다.
- `CameraBlock`과 `LightBlock`에 `alignas(16)` 및 `static_assert`를 적용해 C++과 GLSL `std140` 레이아웃 불일치를 컴파일 타임에 방지합니다.
- DSA 기반 `ShadowMap`과 `HdrFramebuffer`는 창 크기 변경에 안전한 `resize()`를 제공하며, `glBindTextureUnit`으로 텍스처 바인딩을 단순화합니다.
- Pass 3의 **풀스크린 삼각형(`emptyVao`, 3정점)**과 **ACES Filmic 톤 매핑 + 감마 보정**으로 밝은 하이라이트가 자연스럽게 압축된 HDR 출력을 얻습니다.

## 연습문제

1. **스카이박스/그라데이션 배경 추가**: Pass 2에서 `glClearColor` 단색 배경 대신 카메라 시선 방향(`rayDir`)을 이용한 간단한 절차적 하늘 그라데이션을 추가해 보세요.
2. **톤 매핑 곡선 비교**: `tonemap.frag`에 Reinhard(`hdr / (hdr + 1.0)`)와 ACES Filmic 두 모드를 추가하고, 숫자 키 `1`/`2`로 전환하며 하이라이트(광원 반사)의 차이를 비교해 보세요.
3. **인스턴싱 오브젝트 결합**: 16장의 `InstanceBuffer`를 활용해 바닥 위에 작은 장식 큐브 500개를 인스턴싱으로 배치하고, Shadow Pass와 HDR Scene Pass 모두에 그림자가 드리워지도록 확장해 보세요.
4. **GPU 프로파일링 통합**: 17장의 `ScopedDebugGroup`과 `GpuTimer`를 3개 패스에 모두 연결하고, RenderDoc으로 프레임을 캡처해 각 패스의 텍스처와 실행 시간을 확인해 보세요.
5. **블룸(Bloom) 확장**: Pass 2와 Pass 3 사이에 밝은 픽셀 추출 → 가우시안 블러(Ping-Pong FBO) → `tonemap.frag` 합성 단계를 추가하여 HDR 광원 주변이 은은하게 번지도록 만들어 보세요.

---

📖 [◀ 이전: 17장. 프로파일링, RenderDoc 디버깅과 이식성](ch17-프로파일링RenderDoc디버깅과이식성.md) | [목차](00-목차.md) | [다음: 부록. OpenGL 4.6 빠른 참조 ▶](appendix-부록.md)
