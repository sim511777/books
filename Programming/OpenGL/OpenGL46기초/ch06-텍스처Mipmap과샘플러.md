# 6장. 텍스처, Mipmap과 샘플러

📖 [◀ 이전: 5장. 정점 속성과 인덱스 버퍼 심화](ch05-정점속성과인덱스버퍼심화.md) | [목차](00-목차.md) | [다음: 7장. 좌표계, GLM 행렬과 3D 카메라 ▶](ch07-좌표계GLM행렬과3D카메라.md)

---

삼각형에 정점 색상만 입혀서는 현실적인 표면을 표현하기 어렵습니다. 벽돌, 나무, 금속, 콘크리트 같은 재질의 세밀한 무늬를 표현하려면 수십만 개의 삼각형을 쪼개는 대신 **텍스처(Texture)** 이미지를 표면에 입히는 것이 훨씬 효율적입니다.

OpenGL 4.6 DSA에서는 전통적인 `glBindTexture` + `glTexImage2D` 조합 대신 **`glCreateTextures` + `glTextureStorage2D` + `glTextureSubImage2D`**를 사용해 상태 머신 실수를 줄이고 불변(Immutable) 텍스처 저장소를 확보할 수 있습니다. 또한 **샘플러(Sampler) 객체**를 분리하면 같은 텍스처를 서로 다른 필터링·래핑 설정으로 재사용할 수 있습니다. 이 장에서는 `stb_image`를 이용한 이미지 로딩부터 Mipmap, 이방성 필터링, 멀티 텍스처 바인딩, 그리고 C++20 RAII `Texture2D`/`Sampler` 래퍼까지 단계별로 살펴봅니다.

---

## 6.1 텍스처 좌표계(UV)와 이미지 로딩(`stb_image`)

### UV 좌표계와 Y축 반전 문제

OpenGL의 텍스처 좌표계 `(u, v)`는 **왼쪽 아래가 `(0.0, 0.0)`**, **오른쪽 위가 `(1.0, 1.0)`**입니다. 반면 PNG, JPG, BMP 같은 대부분의 이미지 파일은 **왼쪽 위**가 첫 번째 픽셀(행 0)입니다. 따라서 이미지를 그대로 올리면 화면에 위아래가 뒤집혀서 나옵니다.

`stb_image`는 헤더 파일 하나(`stb_image.h`)로 PNG/JPG/TGA/BMP/HDR 등을 손쉽게 디코딩해 주는 표준적인 경량 라이브러리입니다. 로딩 전에 `stbi_set_flip_vertically_on_load(true)`를 한 번 호출해 두면 OpenGL 좌표계에 맞춰 행을 뒤집어 읽어옵니다.

```cpp
// 프로젝트의 딱 한 개의 .cpp 파일에서만 정의해야 합니다.
#define STB_IMAGE_IMPLEMENTATION
#include <stb_image.h>

#include <iostream>
#include <string>

struct LoadedImage {
    unsigned char* pixels = nullptr;
    int width = 0;
    int height = 0;
    int channels = 0;

    ~LoadedImage() {
        if (pixels != nullptr) {
            stbi_image_free(pixels);
        }
    }
};

LoadedImage loadImageFile(const std::string& path, bool flipY = true) {
    stbi_set_flip_vertically_on_load(flipY ? 1 : 0);

    LoadedImage img;
    // 마지막 인자 4를 넘기면 원본이 RGB든 Grayscale이든 항상 RGBA 4채널로 변환합니다.
    img.pixels = stbi_load(path.c_str(), &img.width, &img.height, &img.channels, 4);
    if (img.pixels == nullptr) {
        std::cerr << "이미지 로딩 실패 (" << path << "): "
                  << stbi_failure_reason() << '\n';
    }
    return img;
}
```

> **참고**: `stbi_load`의 마지막 인자 `desired_channels`를 `4`로 강제하면 3채널(RGB) 이미지 때문에 생기기 쉬운 **`GL_UNPACK_ALIGNMENT` 행 정렬 버그**를 피할 수 있고, 최신 GPU 하드웨어에서도 RGBA8 포맷이 RGB8보다 훨씬 친화적입니다. 다만 대용량 씬에서 VRAM을 절약하고 싶다면 실제 채널 수에 맞춰 `GL_R8`/`GL_RG8`/`GL_RGBA8`을 선택하고, 업로드 직전에 `glPixelStorei(GL_UNPACK_ALIGNMENT, 1)`을 설정하면 됩니다.

---

## 6.2 DSA 불변 텍스처 생성: `glTextureStorage2D`

전통적인 `glTexImage2D`는 Mipmap 레벨마다 크기를 수동으로 지정해야 했고, 도중에 다른 크기나 포맷을 넣으면 텍스처가 불완전(Incomplete)해져 검은 화면이 나오는 문제가 잦았습니다.

OpenGL 4.6 DSA에서는 **불변 저장소(`glTextureStorage2D`)**를 먼저 확보한 뒤 **`glTextureSubImage2D`**로 픽셀 데이터를 채웁니다.

### 주요 내부 포맷(Internal Format)

| 내부 포맷 | 용도 | 비고 |
| :--- | :--- | :--- |
| `GL_SRGB8_ALPHA8` | Albedo/Diffuse 등 사람이 보는 색상 텍스처 | 샘플링 시 자동으로 선형 공간(Linear) 변환 |
| `GL_RGBA8` | 노멀 맵, 러프니스/메탈릭, 마스크, UI 데이터 | 감마 변환 없이 원시 값 그대로 읽기 |
| `GL_R8` / `GL_RG8` | AO, 러프니스, 2채널 데이터 | 메모리 절약형 |
| `GL_RGBA16F` | HDR 환경 맵, 프레임버퍼 컬러 버퍼 | 14장/18장에서 활용 |

> **주의**: 색상(Color) 텍스처에 `GL_SRGB8_ALPHA8`을 쓰고, 노멀 맵 같은 데이터 텍스처에는 반드시 `GL_RGBA8` 같은 선형 포맷을 써야 합니다. 노멀 맵을 sRGB로 잘못 읽으면 조명 방향이 전부 틀어집니다. sRGB와 감마 보정은 10장에서 더 자세히 다룹니다.

### Mipmap 레벨 개수 계산

`glTextureStorage2D`의 두 번째 인자 `levels`에는 생성할 전체 Mipmap 단계 수를 넣습니다. 가로 `W`, 세로 `H`일 때 최대 Mipmap 레벨 수는 `floor(log2(max(W, H))) + 1`입니다.

```cpp
#include <algorithm>
#include <bit>
#include <cstdint>

constexpr GLsizei calcMipLevels(int width, int height) noexcept {
    const auto maxDim = static_cast<std::uint32_t>(std::max(width, height));
    return static_cast<GLsizei>(std::bit_width(maxDim));
}
```

C++20의 `<bit>` 헤더에 있는 `std::bit_width(x)`는 부호 없는 정수 `x`를 표현하는 데 필요한 최소 비트 수를 반환하므로, `x >= 1`일 때 정확히 `floor(log2(x)) + 1`과 같습니다. 예를 들어 `1024 x 1024` 텍스처는 `11`단계(1024, 512, 256, 128, 64, 32, 16, 8, 4, 2, 1)가 됩니다.

### DSA로 2D 텍스처 만들고 데이터 올리기

```cpp
GLuint texture = 0;
glCreateTextures(GL_TEXTURE_2D, 1, &texture);

const GLsizei levels = calcMipLevels(img.width, img.height);
glTextureStorage2D(texture, levels, GL_SRGB8_ALPHA8, img.width, img.height);

// 0번 기본 레벨(가장 큰 원본 해상도)에 픽셀 업로드
glTextureSubImage2D(texture,
                    0,                  // mip level
                    0, 0,               // xoffset, yoffset
                    img.width, img.height,
                    GL_RGBA,            // 업로드 데이터의 채널 구성
                    GL_UNSIGNED_BYTE,   // 업로드 데이터의 채널 타입
                    img.pixels);

// 1번 레벨부터 마지막 레벨까지 GPU가 자동으로 다운샘플링
glGenerateTextureMipmap(texture);
```

`glGenerateTextureMipmap`을 호출하면 `glTextureStorage2D`로 미리 잡아 둔 나머지 Mipmap 레벨들이 한 번에 채워집니다.

---

## 6.3 필터링, 래핑, Mipmap, 이방성 필터링

텍스처의 픽셀(텍셀, Texel) 크기와 화면의 픽셀 크기가 정확히 1:1로 일치하는 경우는 거의 없습니다. 카메라가 가까이 오면 확대(Magnification), 멀어지면 축소(Minification)가 일어납니다.

### 확대/축소 필터링

| 옵션 | 동작 | 특징 |
| :--- | :--- | :--- |
| `GL_NEAREST` | 가장 가까운 텍셀 1개 선택 | 픽셀 아트처럼 각진 느낌, 빠름 |
| `GL_LINEAR` | 인접 4개 텍셀의 이중선형(Bilinear) 보간 | 부드러운 결과 |
| `GL_NEAREST_MIPMAP_NEAREST` | 가장 가까운 Mipmap 선택 후 `NEAREST` | 거칠고 단계 경계가 보임 |
| `GL_LINEAR_MIPMAP_NEAREST` | 가장 가까운 Mipmap 선택 후 `LINEAR` | 경계 전환이 보일 수 있음 |
| `GL_NEAREST_MIPMAP_LINEAR` | 인접 2개 Mipmap 사이 보간 + `NEAREST` | 특수 목적 |
| `GL_LINEAR_MIPMAP_LINEAR` | 인접 2개 Mipmap 사이 삼선형(Trilinear) 보간 | 일반 3D 렌더링의 기본 권장값 |

> **참고**: `GL_TEXTURE_MAG_FILTER`(확대)에는 Mipmap 옵션(`*_MIPMAP_*`)을 쓸 수 없습니다. 확대 시에는 원본 0번 레벨보다 더 높은 해상도가 없기 때문에 `GL_NEAREST` 또는 `GL_LINEAR`만 허용됩니다.

### 이방성 필터링 (Anisotropic Filtering)

바닥이나 도로처럼 카메라 시선과 비스듬한 각도로 누워 있는 표면은 가로와 세로의 축소 비율이 크게 다릅니다. 일반 Trilinear Mipmap은 정사각형으로 축소된 이미지를 고르므로 멀리 있는 바닥이 지나치게 흐릿해집니다.

**이방성 필터링**은 OpenGL 4.6 코어에 정식으로 포함되었습니다. 시선 방향에 맞춰 여러 번 샘플링해 비스듬한 표면도 선명하게 유지합니다.

```cpp
float maxAniso = 1.0f;
glGetFloatv(GL_MAX_TEXTURE_MAX_ANISOTROPY, &maxAniso);
// 보통 16.0f까지 지원되며, 4.0f~16.0f 사이 값을 사용합니다.
glTextureParameterf(texture, GL_TEXTURE_MAX_ANISOTROPY, std::min(maxAniso, 8.0f));
```

### 래핑(Wrapping) 모드

UV 좌표가 `[0.0, 1.0]` 범위를 벗어날 때 텍스처를 어떻게 처리할지 결정합니다.

| 모드 | 동작 | 대표 용도 |
| :--- | :--- | :--- |
| `GL_REPEAT` | 타일처럼 반복 (기본값) | 바닥, 벽면 타일링 |
| `GL_MIRRORED_REPEAT` | 거울처럼 반전하며 반복 | 이음새가 눈에 띄는 패턴 완화 |
| `GL_CLAMP_TO_EDGE` | 가장자리 텍셀 색상으로 고정 | 스카이박스, UI, 스프라이트, 알파 텍스처 |
| `GL_CLAMP_TO_BORDER` | 지정한 테두리 색상 반환 | 섀도우 맵(15장) |

```cpp
glTextureParameteri(texture, GL_TEXTURE_WRAP_S, GL_REPEAT);
glTextureParameteri(texture, GL_TEXTURE_WRAP_T, GL_REPEAT);
glTextureParameteri(texture, GL_TEXTURE_MIN_FILTER, GL_LINEAR_MIPMAP_LINEAR);
glTextureParameteri(texture, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
```

---

## 6.4 텍스처와 샘플러(Sampler) 객체의 분리

앞에서처럼 `glTextureParameteri`로 필터링과 래핑을 텍스처 자체에 저장할 수도 있지만, OpenGL 3.3+ / 4.6에서는 **샘플러 객체(`glCreateSamplers`)**를 별도로 만들 수 있습니다.

- **텍스처 객체**: 순수 이미지 데이터(해상도, 포맷, Mipmap 레벨, 텍셀)
- **샘플러 객체**: 데이터를 **어떻게 읽을지**에 대한 규칙(필터링, 래핑, 이방성, 테두리 색상)

이렇게 분리하면 다음과 같은 장점이 있습니다.
1. 같은 텍스처를 UI에서는 `GL_CLAMP_TO_EDGE`로, 3D 바닥에서는 `GL_REPEAT`로 샘플링할 수 있습니다.
2. 프로젝트 전체의 텍스처가 단 몇 개의 공유 샘플러(예: `LinearRepeat`, `LinearClamp`, `NearestClamp`)만 재사용하므로 관리가 단순해집니다.
3. Vulkan(`VkSampler`)과 Direct3D 12(`D3D12_SAMPLER_DESC`)의 설계 철학과 정확히 일치합니다.

```cpp
GLuint linearRepeatSampler = 0;
glCreateSamplers(1, &linearRepeatSampler);
glSamplerParameteri(linearRepeatSampler, GL_TEXTURE_WRAP_S, GL_REPEAT);
glSamplerParameteri(linearRepeatSampler, GL_TEXTURE_WRAP_T, GL_REPEAT);
glSamplerParameteri(linearRepeatSampler, GL_TEXTURE_MIN_FILTER, GL_LINEAR_MIPMAP_LINEAR);
glSamplerParameteri(linearRepeatSampler, GL_TEXTURE_MAG_FILTER, GL_LINEAR);

float maxAniso = 1.0f;
glGetFloatv(GL_MAX_TEXTURE_MAX_ANISOTROPY, &maxAniso);
glSamplerParameterf(linearRepeatSampler, GL_TEXTURE_MAX_ANISOTROPY, std::min(maxAniso, 8.0f));
```

주의할 점은 **샘플러 객체가 해당 텍스처 유닛에 바인딩되어 있으면, 텍스처 객체 자체의 파라미터보다 샘플러 객체의 설정이 우선**한다는 것입니다.

---

## 6.5 멀티 텍스처 유닛과 GLSL 460 샘플링

실제 3D 재질은 보통 하나의 텍스처가 아니라 여러 장(Diffuse, Normal, Specular/Roughness, Detail 등)을 동시에 사용합니다. OpenGL에서는 **텍스처 이미지 유닛(Texture Unit)** 번호로 각 텍스처를 구분합니다.

과거에는 `glActiveTexture(GL_TEXTURE0 + unit)`을 호출한 뒤 `glBindTexture(GL_TEXTURE_2D, tex)`를 호출해야 했지만, OpenGL 4.6 DSA에서는 단 한 줄로 끝납니다.

```cpp
// 텍스처 유닛 0: 벽돌 Diffuse
glBindTextureUnit(0, brickTexture.handle());
glBindSampler(0, linearRepeatSampler.handle());

// 텍스처 유닛 1: 이끼/먼지 오버레이 텍스처
glBindTextureUnit(1, mossTexture.handle());
glBindSampler(1, linearRepeatSampler.handle());
```

GLSL 460에서는 `layout(binding = k)`를 이용해 셰이더 코드 안에 유닛 번호를 직접 명시할 수 있으므로, C++에서 매번 `glGetUniformLocation`으로 샘플러 인덱스를 설정할 필요가 없습니다.

```glsl
#version 460 core

layout(location = 0) in vec2 vTexCoord;

layout(binding = 0) uniform sampler2D uBaseTex;
layout(binding = 1) uniform sampler2D uOverlayTex;

uniform float uBlendFactor; // 0.0 ~ 1.0

out vec4 FragColor;

void main() {
    vec4 baseColor    = texture(uBaseTex, vTexCoord);
    vec4 overlayColor = texture(uOverlayTex, vTexCoord);

    // 두 텍스처를 선형 보간해 혼합
    FragColor = mix(baseColor, overlayColor, uBlendFactor);
}
```

> **팁**: `uBaseTex`와 `uOverlayTex`처럼 `sampler2D`에 `layout(binding = k)`를 지정하는 습관을 들이면 셰이더와 C++ 코드 사이의 바인딩 규약이 한눈에 보입니다. 이 패턴은 8장의 UBO/SSBO 바인딩에서도 그대로 쓰입니다.

---

## 6.6 C++20 RAII `Texture2D`와 `Sampler` 래퍼 클래스

5장의 `Buffer`, `VertexArray`와 동일한 이동 전용(Move-only) RAII 스타일로 `Sampler`와 `Texture2D` 클래스를 작성해 봅시다.

```cpp
// gl_texture.hpp
#pragma once

#include <glad/glad.h>
#include <algorithm>
#include <bit>
#include <cstdint>
#include <string>
#include <utility>

class Sampler {
public:
    Sampler() { glCreateSamplers(1, &handle_); }
    ~Sampler() { reset(); }

    Sampler(const Sampler&) = delete;
    Sampler& operator=(const Sampler&) = delete;

    Sampler(Sampler&& other) noexcept
        : handle_(std::exchange(other.handle_, 0)) {}

    Sampler& operator=(Sampler&& other) noexcept {
        if (this != &other) {
            reset();
            handle_ = std::exchange(other.handle_, 0);
        }
        return *this;
    }

    void setWrap(GLenum wrapS, GLenum wrapT) const noexcept {
        glSamplerParameteri(handle_, GL_TEXTURE_WRAP_S, static_cast<GLint>(wrapS));
        glSamplerParameteri(handle_, GL_TEXTURE_WRAP_T, static_cast<GLint>(wrapT));
    }

    void setFilter(GLenum minFilter, GLenum magFilter) const noexcept {
        glSamplerParameteri(handle_, GL_TEXTURE_MIN_FILTER, static_cast<GLint>(minFilter));
        glSamplerParameteri(handle_, GL_TEXTURE_MAG_FILTER, static_cast<GLint>(magFilter));
    }

    void setAnisotropy(float requested) const noexcept {
        float maxAniso = 1.0f;
        glGetFloatv(GL_MAX_TEXTURE_MAX_ANISOTROPY, &maxAniso);
        glSamplerParameterf(handle_, GL_TEXTURE_MAX_ANISOTROPY,
                            std::clamp(requested, 1.0f, maxAniso));
    }

    void bind(GLuint unit) const noexcept {
        glBindSampler(unit, handle_);
    }

    void reset() noexcept {
        if (handle_ != 0) {
            glDeleteSamplers(1, &handle_);
            handle_ = 0;
        }
    }

    [[nodiscard]] GLuint handle() const noexcept { return handle_; }

private:
    GLuint handle_ = 0;
};

class Texture2D {
public:
    Texture2D() = default;
    ~Texture2D() { reset(); }

    Texture2D(const Texture2D&) = delete;
    Texture2D& operator=(const Texture2D&) = delete;

    Texture2D(Texture2D&& other) noexcept
        : handle_(std::exchange(other.handle_, 0)),
          width_(std::exchange(other.width_, 0)),
          height_(std::exchange(other.height_, 0)),
          levels_(std::exchange(other.levels_, 0)) {}

    Texture2D& operator=(Texture2D&& other) noexcept {
        if (this != &other) {
            reset();
            handle_ = std::exchange(other.handle_, 0);
            width_  = std::exchange(other.width_, 0);
            height_ = std::exchange(other.height_, 0);
            levels_ = std::exchange(other.levels_, 0);
        }
        return *this;
    }

    static Texture2D fromRGBA8(int width, int height, const void* pixels,
                               bool srgb = true, bool generateMipmaps = true) {
        Texture2D tex;
        tex.width_  = width;
        tex.height_ = height;
        tex.levels_ = generateMipmaps
            ? static_cast<GLsizei>(std::bit_width(static_cast<std::uint32_t>(std::max(width, height))))
            : 1;

        const GLenum internalFormat = srgb ? GL_SRGB8_ALPHA8 : GL_RGBA8;

        glCreateTextures(GL_TEXTURE_2D, 1, &tex.handle_);
        glTextureStorage2D(tex.handle_, tex.levels_, internalFormat, width, height);

        if (pixels != nullptr) {
            glTextureSubImage2D(tex.handle_, 0, 0, 0, width, height,
                                GL_RGBA, GL_UNSIGNED_BYTE, pixels);
            if (generateMipmaps && tex.levels_ > 1) {
                glGenerateTextureMipmap(tex.handle_);
            }
        }
        return tex;
    }

    void bindUnit(GLuint unit) const noexcept {
        glBindTextureUnit(unit, handle_);
    }

    void reset() noexcept {
        if (handle_ != 0) {
            glDeleteTextures(1, &handle_);
            handle_ = 0;
            width_  = 0;
            height_ = 0;
            levels_ = 0;
        }
    }

    [[nodiscard]] GLuint  handle() const noexcept { return handle_; }
    [[nodiscard]] int     width()  const noexcept { return width_; }
    [[nodiscard]] int     height() const noexcept { return height_; }
    [[nodiscard]] GLsizei levels() const noexcept { return levels_; }

private:
    GLuint  handle_ = 0;
    int     width_  = 0;
    int     height_ = 0;
    GLsizei levels_ = 0;
};
```

### 자주 겪는 텍스처 오류 체크리스트

1. **텍스처가 온통 검은색으로 나옴**: `glTextureStorage2D`로 여러 Mipmap 레벨을 할당했는데 `glGenerateTextureMipmap`을 호출하지 않으면, `GL_LINEAR_MIPMAP_LINEAR` 필터가 빈 Mipmap 레벨을 읽으려 해 텍스처가 불완전(Incomplete) 판정을 받고 검은색을 반환합니다.
2. **이미지가 대각선으로 찢어지거나 기울어짐**: 3채널 RGB 이미지의 가로 바이트 수가 4의 배수가 아닐 때 기본 `GL_UNPACK_ALIGNMENT(4)` 때문에 발생합니다. `stbi_load(..., 4)`로 RGBA로 변환하거나 `glPixelStorei(GL_UNPACK_ALIGNMENT, 1)`을 설정하세요.
3. **색상이 지나치게 밝거나 물 빠진 것처럼 보임**: `GL_SRGB8_ALPHA8`로 올렸다면, 프레임버퍼 출력 단계에서 감마 보정(`glEnable(GL_FRAMEBUFFER_SRGB)`)이 켜져 있는지 확인해야 합니다. 아직 선형/sRGB 파이프라인을 도입하기 전이라면 일시적으로 `srgb = false`(`GL_RGBA8`)로 테스트해 비교해 보세요.
4. **알파가 있는 스프라이트 가장자리에 반대편 픽셀이 번짐**: `GL_REPEAT` 대신 **`GL_CLAMP_TO_EDGE`** 래핑 모드를 사용해야 합니다.

---

## 요약

- OpenGL 텍스처 좌표계 `(0, 0)`은 왼쪽 아래이므로 `stb_image` 로딩 시 `stbi_set_flip_vertically_on_load(1)`로 Y축을 반전하는 것이 편리합니다.
- 현대 OpenGL 4.6에서는 `glCreateTextures`, `glTextureStorage2D`, `glTextureSubImage2D`, `glGenerateTextureMipmap` 조합으로 불변(Immutable) 텍스처를 생성합니다.
- Mipmap 레벨 수는 C++20의 `std::bit_width(max(width, height))`로 간결하게 계산할 수 있습니다.
- `GL_LINEAR_MIPMAP_LINEAR`와 이방성 필터링(`GL_TEXTURE_MAX_ANISOTROPY`)을 적용하면 원거리 및 비스듬한 표면의 텍스처 품질이 크게 좋아집니다.
- **샘플러(Sampler) 객체**를 텍스처 데이터와 분리하면 필터링·래핑 설정을 여러 텍스처에 걸쳐 깔끔하게 재사용할 수 있습니다.
- 멀티 텍스처는 C++의 `glBindTextureUnit` / `glBindSampler`와 GLSL 460의 `layout(binding = k) uniform sampler2D`로 짝지어 관리합니다.

## 연습문제

1. 코드로 `8 x 8` 체커보드(흰색/회색 교차) `RGBA8` 픽셀 배열을 직접 생성해 `Texture2D::fromRGBA8`로 올린 뒤, `GL_NEAREST` 샘플러와 `GL_LINEAR` 샘플러를 전환했을 때 사각형의 경계선이 어떻게 달라지는지 비교해 보세요.
2. UV 좌표를 `(0.0 ~ 4.0)`으로 확장한 사각형에 `GL_REPEAT`, `GL_MIRRORED_REPEAT`, `GL_CLAMP_TO_EDGE`, `GL_CLAMP_TO_BORDER` 4가지 래핑 모드를 각각 적용해 결과를 관찰해 보세요.
3. 두 장의 텍스처를 각각 유닛 `0`, `1`에 바인딩하고, 프래그먼트 셰이더에서 `uBlendFactor`를 `0.5 + 0.5 * sin(time)`으로 매 프레임 변화시켜 부드럽게 크로스페이드(Cross-fade)되는 사각형을 만들어 보세요.
4. `glTextureParameteri`로 `GL_TEXTURE_BASE_LEVEL`과 `GL_TEXTURE_MAX_LEVEL`을 특정 레벨(예: 0, 2, 4)로 고정해 보면서, Mipmap 레벨이 올라갈수록 텍스처 해상도가 절반씩 줄어드는 현상을 눈으로 확인해 보세요.
5. `Sampler` 클래스에 `GL_CLAMP_TO_BORDER` 사용 시 테두리 색상을 지정하는 `setBorderColor(float r, float g, float b, float a)` 메서드(`glSamplerParameterfv`)를 추가해 보세요.

---

📖 [◀ 이전: 5장. 정점 속성과 인덱스 버퍼 심화](ch05-정점속성과인덱스버퍼심화.md) | [목차](00-목차.md) | [다음: 7장. 좌표계, GLM 행렬과 3D 카메라 ▶](ch07-좌표계GLM행렬과3D카메라.md)
