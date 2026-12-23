# 5장. SPIR-V 셰이더와 파이프라인 레이아웃

📖 [◀ 이전: 4장. Surface, Swapchain과 Image View](ch04-SurfaceSwapchain과ImageView.md) | [목차](00-목차.md) | [다음: 6장. Dynamic Rendering과 Synchronization2 기초 ▶](ch06-DynamicRendering과Synchronization2.md)

---

4장까지 우리는 창을 열고 GPU에 연결하며 화면에 출력할 스왑체인 이미지와 이미지 뷰를 준비했습니다. 이제 실제로 GPU가 실행할 프로그램인 **셰이더(Shader)**와, 셰이더가 외부 리소스와 데이터를 주고받는 계약서인 **파이프라인 레이아웃(`VkPipelineLayout`)**을 다룰 차례입니다.

OpenGL에서는 애플리케이션 실행 시점에 GLSL 문자열을 드라이버에 넘겨 컴파일했습니다. 하지만 Vulkan은 **SPIR-V(Standard Portable Intermediate Representation - Vulkan)**라는 이진 중간 표현(bytecode)만을 입력으로 받습니다. 이 설계 덕분에 드라이버의 복잡성과 셰이더 컴파일 편차가 줄어들고, 빌드 시점에 문법 오류를 미리 잡아낼 수 있습니다.

---

## 5.1 왜 SPIR-V를 사용하는가?

Vulkan이 런타임 GLSL 컴파일러를 제거하고 SPIR-V를 표준으로 채택한 이유는 크게 세 가지입니다.

1. **드라이버 안정성과 이식성**: OpenGL 시절에는 같은 GLSL 코드가 NVIDIA, AMD, Intel 드라이버마다 다르게 해석되는 일이 잦았습니다. SPIR-V는 엄격한 정적 단일 할당(SSA) 기반 이진 규격이므로 드라이버는 비교적 단순한 검증과 머신 코드 변환만 수행하면 됩니다.
2. **실행 시점 성능**: 텍스트 파싱과 전처리, AST 구성 작업을 개발 단계(오프라인)로 옮겨 런타임 파이프라인 생성 시간을 단축합니다.
3. **언어 독립성**: 최종 산출물이 SPIR-V이기만 하면 GLSL뿐 아니라 HLSL(`dxc`), Slang, Rust-GPU 등 다양한 언어로 셰이더를 작성할 수 있습니다.

| 구분 | OpenGL (런타임 GLSL) | Vulkan (SPIR-V) |
| --- | --- | --- |
| 드라이버 입력 | GLSL 텍스트 문자열 | 이진 바이트코드(`.spv`) |
| 문법 오류 발견 시점 | 주로 프로그램 실행 중 | 빌드 시점(`glslc`) |
| 소스 언어 | GLSL 사실상 고정 | GLSL, HLSL, Slang 등 자유 선택 |
| 디버깅/검증 도구 | 드라이버 로그 의존 | `spirv-val`, `spirv-dis`, RenderDoc |

> **참고**: SPIR-V는 플랫폼에 무관한 이진 포맷이지만 최종 GPU 명령어(ISA)는 아닙니다. `vkCreateGraphicsPipelines()`를 호출할 때 드라이버가 SPIR-V를 해당 GPU 전용 기계어로 컴파일합니다.

---

## 5.2 첫 삼각형을 위한 GLSL 셰이더 작성

5장부터 7장까지는 정점 버퍼 없이도 화면에 삼각형을 그릴 수 있도록 **정점 셰이더(Vertex Shader) 내부에 삼각형 좌표를 내장**합니다. 이렇게 하면 GPU 메모리 할당(9장)과 정점 입력 바인딩(10장)을 배우기 전에 그래픽스 파이프라인 전체 흐름을 빠르게 검증할 수 있습니다.

### 정점 셰이더 (`shaders/triangle.vert`)

```glsl
#version 450

// 출력: 프래그먼트 셰이더의 location = 0과 연결됩니다.
layout(location = 0) out vec3 outColor;

// NDC(Normalized Device Coordinates) 기준 삼각형 정점 3개
// Vulkan의 클립 공간은 Y축이 아래쪽(+Y down)을 향합니다.
const vec2 positions[3] = vec2[](
    vec2( 0.0, -0.5), // 위쪽 꼭짓점
    vec2( 0.5,  0.5), // 오른쪽 아래
    vec2(-0.5,  0.5)  // 왼쪽 아래
);

const vec3 colors[3] = vec3[](
    vec3(1.0, 0.2, 0.2), // 빨강
    vec3(0.2, 1.0, 0.2), // 초록
    vec3(0.2, 0.4, 1.0)  // 파랑
);

void main() {
    gl_Position = vec4(positions[gl_VertexIndex], 0.0, 1.0);
    outColor = colors[gl_VertexIndex];
}
```

OpenGL 경험자가 특히 주의할 점 두 가지가 있습니다.

- `gl_VertexID` 대신 **`gl_VertexIndex`**를 사용합니다.
- Vulkan의 클립 공간은 **Y축이 아래를 향하고**, 깊이(Z) 범위는 **`[0.0, 1.0]`**입니다. 따라서 `vec2(0.0, -0.5)`가 화면의 위쪽 꼭짓점이 됩니다. (3D 카메라와 투영 행렬에서의 Y축 보정은 13장에서 자세히 다룹니다.)

### 프래그먼트 셰이더 (`shaders/triangle.frag`)

```glsl
#version 450

// 입력: 정점 셰이더의 location = 0 출력이 래스터라이저를 거쳐 보간되어 들어옵니다.
layout(location = 0) in vec3 inColor;

// 출력: 컬러 어태치먼트 0번에 기록할 RGBA 색상
layout(location = 0) out vec4 outColor;

void main() {
    outColor = vec4(inColor, 1.0);
}
```

`outColor`의 `location = 0`은 6장에서 설정할 Dynamic Rendering의 첫 번째 컬러 어태치먼트(`pColorAttachments[0]`)에 대응합니다.

---

## 5.3 `glslc`로 SPIR-V 컴파일하기

LunarG Vulkan SDK에는 `glslc`(Shaderc 기반)가 기본 포함되어 있습니다. 터미널에서 다음과 같이 컴파일합니다.

```bash
glslc shaders/triangle.vert -o build/shaders/triangle.vert.spv
glslc shaders/triangle.frag -o build/shaders/triangle.frag.spv
```

유용한 옵션은 다음과 같습니다.

- `-g`: 디버그 정보(소스 라인, 변수 이름)를 SPIR-V에 포함합니다. RenderDoc에서 셰이더를 디버깅할 때 유용합니다.
- `-O`: 성능 최적화를 활성화합니다. 릴리스 빌드에서 권장합니다.
- `--target-env=vulkan1.3`: 대상 환경을 Vulkan 1.3으로 명시합니다.
- `-I <dir>`: `#include` 지시어를 위한 헤더 검색 경로를 지정합니다.

컴파일된 바이트코드는 SDK의 `spirv-val`로 규격 적합성을 검증하거나 `spirv-dis`로 텍스트 디스어셈블리할 수 있습니다.

```bash
spirv-val build/shaders/triangle.vert.spv
spirv-dis build/shaders/triangle.vert.spv
```

### CMake 자동 빌드 연동

매번 수동으로 `glslc`를 실행하지 않도록 `CMakeLists.txt`에 사용자 지정 빌드 규칙을 추가합니다.

```cmake
find_program(GLSLC_EXECUTABLE glslc REQUIRED)

set(SHADER_SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/shaders/triangle.vert
    ${CMAKE_CURRENT_SOURCE_DIR}/shaders/triangle.frag
)

set(SHADER_OUTPUTS "")
set(SHADER_OUTPUT_DIR ${CMAKE_CURRENT_BINARY_DIR}/shaders)
file(MAKE_DIRECTORY ${SHADER_OUTPUT_DIR})

foreach(SHADER_SOURCE ${SHADER_SOURCES})
    get_filename_component(SHADER_NAME ${SHADER_SOURCE} NAME)
    set(SHADER_OUTPUT ${SHADER_OUTPUT_DIR}/${SHADER_NAME}.spv)

    add_custom_command(
        OUTPUT ${SHADER_OUTPUT}
        COMMAND ${GLSLC_EXECUTABLE}
                --target-env=vulkan1.3
                $<$<CONFIG:Debug>:-g>
                $<$<CONFIG:Release>:-O>
                ${SHADER_SOURCE}
                -o ${SHADER_OUTPUT}
        DEPENDS ${SHADER_SOURCE}
        COMMENT "Compiling shader ${SHADER_NAME} to SPIR-V"
        VERBATIM
    )
    list(APPEND SHADER_OUTPUTS ${SHADER_OUTPUT})
endforeach()

add_custom_target(Shaders ALL DEPENDS ${SHADER_OUTPUTS})
add_dependencies(MyVulkanApp Shaders)
```

이제 셰이더 파일이 수정될 때마다 CMake가 변경된 파일만 증분 컴파일합니다.

---

## 5.4 SPIR-V 바이너리 로드와 `VkShaderModule`

Vulkan API의 `VkShaderModuleCreateInfo`는 SPIR-V 코드를 `const uint32_t*` 포인터로 요구합니다. SPIR-V 명세상 모든 명령어는 32비트 워드(word) 단위이기 때문에 **파일 크기가 4의 배수**여야 하며 **메모리 정렬도 4바이트 이상**이어야 합니다.

`std::vector<char>`로 읽은 뒤 `reinterpret_cast<const uint32_t*>`로 캐스팅하는 예제도 흔하지만, `char` 할당은 원칙적으로 4바이트 정렬을 보장하지 않습니다. 처음부터 **`std::vector<uint32_t>`**로 읽는 것이 훨씬 안전합니다.

```cpp
#include <vulkan/vulkan.h>

#include <cstdint>
#include <filesystem>
#include <fstream>
#include <stdexcept>
#include <vector>

std::vector<uint32_t> readSpirvFile(const std::filesystem::path& path) {
    std::ifstream file(path, std::ios::ate | std::ios::binary);
    if (!file.is_open()) {
        throw std::runtime_error("SPIR-V 파일을 열 수 없습니다: " + path.string());
    }

    const auto fileSize = static_cast<std::size_t>(file.tellg());
    if (fileSize == 0 || fileSize % sizeof(uint32_t) != 0) {
        throw std::runtime_error(
            "유효하지 않은 SPIR-V 파일 크기입니다(4바이트 배수 필요): " + path.string());
    }

    std::vector<uint32_t> words(fileSize / sizeof(uint32_t));
    file.seekg(0);
    if (!file.read(reinterpret_cast<char*>(words.data()),
                   static_cast<std::streamsize>(fileSize))) {
        throw std::runtime_error("SPIR-V 파일 읽기에 실패했습니다: " + path.string());
    }

    // SPIR-V 매직 넘버 검증 (0x07230203)
    constexpr uint32_t kSpirvMagic = 0x07230203u;
    if (words[0] != kSpirvMagic) {
        throw std::runtime_error("SPIR-V 매직 넘버가 일치하지 않습니다: " + path.string());
    }

    return words;
}
```

읽어 들인 워드 배열(`std::span<const uint32_t>`)을 사용해 `VkShaderModule`을 생성합니다.

```cpp
#include <span>

VkShaderModule createShaderModule(VkDevice device,
                                  std::span<const uint32_t> spirvCode) {
    VkShaderModuleCreateInfo createInfo{};
    createInfo.sType = VK_STRUCTURE_TYPE_SHADER_MODULE_CREATE_INFO;
    createInfo.codeSize = spirvCode.size_bytes();
    createInfo.pCode = spirvCode.data();

    VkShaderModule shaderModule = VK_NULL_HANDLE;
    if (vkCreateShaderModule(device, &createInfo, nullptr, &shaderModule) != VK_SUCCESS) {
        throw std::runtime_error("VkShaderModule 생성에 실패했습니다.");
    }
    return shaderModule;
}
```

> **참고**: `codeSize`의 단위는 **바이트(bytes)**입니다. `std::span<const uint32_t>`를 사용하면 `spirvCode.size()`가 아니라 `spirvCode.size_bytes()`를 넘겨야 합니다. 또한 `VkShaderModule`은 그래픽스 파이프라인 생성이 끝난 직후 `vkDestroyShaderModule()`로 즉시 파괴해도 됩니다. 파이프라인이 생성된 뒤에는 드라이버 내부에 컴파일된 코드가 이미 보관되기 때문입니다.

---

## 5.5 셰이더 스테이지 설정(`VkPipelineShaderStageCreateInfo`)

생성한 `VkShaderModule`은 `VkPipelineShaderStageCreateInfo` 배열에 담아 파이프라인에 연결합니다.

```cpp
VkPipelineShaderStageCreateInfo vertStage{};
vertStage.sType = VK_STRUCTURE_TYPE_PIPELINE_SHADER_STAGE_CREATE_INFO;
vertStage.stage = VK_SHADER_STAGE_VERTEX_BIT;
vertStage.module = vertShaderModule;
vertStage.pName = "main";
vertStage.pSpecializationInfo = nullptr;

VkPipelineShaderStageCreateInfo fragStage{};
fragStage.sType = VK_STRUCTURE_TYPE_PIPELINE_SHADER_STAGE_CREATE_INFO;
fragStage.stage = VK_SHADER_STAGE_FRAGMENT_BIT;
fragStage.module = fragShaderModule;
fragStage.pName = "main";
fragStage.pSpecializationInfo = nullptr;
```

- `pName`: 진입점(entry point) 함수 이름입니다. 하나의 SPIR-V 모듈에 여러 진입점을 넣을 수 있으므로 어떤 함수를 실행할지 명시합니다.
- `pSpecializationInfo`: **특수화 상수(Specialization Constants)**를 전달하는 필드입니다. GLSL에서 `layout(constant_id = 0) const bool USE_FOG = false;`처럼 선언하면 파이프라인 생성 시점에 값을 주입할 수 있고, 드라이버가 이를 컴파일 타임 상수로 취급해 불필요한 분기를 제거합니다.

### RAII 래퍼 클래스 예시

실무에서는 소멸자에서 자동으로 `vkDestroyShaderModule()`을 호출하도록 RAII 래퍼를 둡니다.

```cpp
class ShaderModule {
public:
    ShaderModule(VkDevice device, std::span<const uint32_t> code)
        : device_(device), module_(createShaderModule(device, code)) {}

    ~ShaderModule() {
        if (module_ != VK_NULL_HANDLE) {
            vkDestroyShaderModule(device_, module_, nullptr);
        }
    }

    ShaderModule(const ShaderModule&) = delete;
    ShaderModule& operator=(const ShaderModule&) = delete;

    ShaderModule(ShaderModule&& other) noexcept
        : device_(other.device_), module_(other.module_) {
        other.module_ = VK_NULL_HANDLE;
    }

    ShaderModule& operator=(ShaderModule&& other) noexcept {
        if (this != &other) {
            if (module_ != VK_NULL_HANDLE) {
                vkDestroyShaderModule(device_, module_, nullptr);
            }
            device_ = other.device_;
            module_ = other.module_;
            other.module_ = VK_NULL_HANDLE;
        }
        return *this;
    }

    VkShaderModule handle() const noexcept { return module_; }

private:
    VkDevice device_ = VK_NULL_HANDLE;
    VkShaderModule module_ = VK_NULL_HANDLE;
};
```

---

## 5.6 파이프라인 레이아웃(`VkPipelineLayout`)

그래픽스 파이프라인을 만들려면 반드시 **`VkPipelineLayout`** 객체가 필요합니다. 파이프라인 레이아웃은 셰이더가 접근할 수 있는 외부 리소스 인터페이스의 "설계도"를 정의합니다.

- **디스크립터 셋 레이아웃(`pSetLayouts`)**: 버퍼(UBO, SSBO), 텍스처, 샘플러 등의 배치(11장에서 자세히 학습)
- **푸시 상수 범위(`pPushConstantRanges`)**: 커맨드 버퍼를 통해 셰이더로 즉시 밀어 넣는 소량 데이터

삼각형 예제에서는 디스크립터 셋도 푸시 상수도 사용하지 않지만, 그렇다고 `VK_NULL_HANDLE`을 넘길 수는 없습니다. 반드시 빈 `VkPipelineLayout`을 생성해야 합니다.

```cpp
VkPipelineLayout createPipelineLayout(
    VkDevice device,
    std::span<const VkDescriptorSetLayout> setLayouts = {},
    std::span<const VkPushConstantRange> pushConstants = {}) {
    VkPipelineLayoutCreateInfo info{};
    info.sType = VK_STRUCTURE_TYPE_PIPELINE_LAYOUT_CREATE_INFO;
    info.setLayoutCount = static_cast<uint32_t>(setLayouts.size());
    info.pSetLayouts = setLayouts.data();
    info.pushConstantRangeCount = static_cast<uint32_t>(pushConstants.size());
    info.pPushConstantRanges = pushConstants.data();

    VkPipelineLayout layout = VK_NULL_HANDLE;
    if (vkCreatePipelineLayout(device, &info, nullptr, &layout) != VK_SUCCESS) {
        throw std::runtime_error("VkPipelineLayout 생성에 실패했습니다.");
    }
    return layout;
}
```

파이프라인 레이아웃은 파이프라인과 독립적으로 관리할 수 있으며, **같은 리소스 레이아웃을 공유하는 여러 파이프라인이 하나의 `VkPipelineLayout`을 재사용**하면 바인딩 전환 비용을 줄일 수 있습니다. 단, 파이프라인과 달리 `VkPipelineLayout`은 렌더 루프에서 커맨드 버퍼가 실행되는 동안 유지되어야 하므로 보통 프로그램 종료 시(또는 파이프라인 파괴 후)에 해제합니다.

---

## 5.7 푸시 상수(Push Constants)

디스크립터 셋을 만들지 않고도 아주 적은 양의 데이터를 매우 빠르게 셰이더로 전달하고 싶을 때 **푸시 상수(Push Constants)**를 사용합니다. 대표적인 용도는 다음과 같습니다.

- 드로우 콜마다 바뀌는 모델 행렬(`mat4`, 64바이트)
- 애니메이션 시간(`float`), 화면 해상도(`vec2`), 재질 인덱스(`uint`)
- 현재 패스에서 사용할 간단한 틴트 색상(`vec4`)

Vulkan 명세는 모든 구현체가 최소 **128바이트**의 푸시 상수 공간을 지원하도록 보장합니다(`VkPhysicalDeviceLimits::maxPushConstantsSize`). 최신 데스크톱 GPU는 256바이트 이상을 지원하기도 하지만, 이식성을 생각하면 **128바이트 이내**로 설계하는 것이 안전합니다.

### GLSL에서 푸시 상수 선언

```glsl
#version 450

layout(push_constant) uniform PushConstants {
    mat4 model;
    vec4 tintColor;
} pc;

void main() {
    // pc.model, pc.tintColor 사용
}
```

> **참고**: 셰이더 전체에서 `layout(push_constant)` 블록은 각 셰이더 스테이지당 하나만 선언할 수 있습니다. 정점 셰이더와 프래그먼트 셰이더가 서로 다른 영역을 쓰려면 `offset`으로 겹치지 않게 나누거나 동일한 구조체를 공유하면 됩니다.

### C++ 측 구조체와 `VkPushConstantRange`

GLSL의 푸시 상수 블록은 기본적으로 `std430` 정렬 규칙을 따릅니다. C++ 구조체는 `alignas`를 사용해 메모리 배치를 정확히 맞추어야 합니다.

```cpp
#include <array>
#include <cstdint>

struct PushConstants {
    alignas(16) std::array<float, 16> model;    // 64바이트 (mat4)
    alignas(16) std::array<float, 4> tintColor; // 16바이트 (vec4)
};

static_assert(sizeof(PushConstants) <= 128,
              "이식성을 위해 푸시 상수 크기는 128바이트 이하를 권장합니다.");
```

`VkPushConstantRange`를 설정하고 `VkPipelineLayout`을 만듭니다.

```cpp
VkPushConstantRange pushRange{};
pushRange.stageFlags = VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT;
pushRange.offset = 0;
pushRange.size = sizeof(PushConstants);

VkPipelineLayout layout = createPipelineLayout(device, {}, std::span(&pushRange, 1));
```

실제 드로우 직전에는 커맨드 버퍼 기록 중에 `vkCmdPushConstants()`를 호출해 데이터를 기록합니다.

```cpp
PushConstants pc{};
pc.tintColor = {1.0f, 0.9f, 0.2f, 1.0f};

vkCmdPushConstants(
    commandBuffer,
    layout,
    VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT,
    0,
    sizeof(PushConstants),
    &pc);
```

### 푸시 상수 vs 유니폼 버퍼(UBO)

| 항목 | 푸시 상수(Push Constants) | 유니폼 버퍼(UBO, 11장) |
| --- | --- | --- |
| 저장 위치 | 커맨드 버퍼 내부 인라인 데이터 | GPU 버퍼 메모리(`VkBuffer`) |
| 최소 보장 크기 | 128바이트 | 16KB 이상 |
| 갱신 비용 | 매우 낮음(디스크립터 바인딩 불필요) | 메모리 쓰기 + 디스크립터 셋 필요 |
| 적합한 데이터 | 드로우별 변환 행렬, 인덱스, 플래그 | 카메라 행렬, 조명 배열, 프레임 공통 데이터 |

---

## 5.8 자주 만나는 실수와 디버깅 팁

1. **`codeSize` 단위 혼동**: `std::vector<uint32_t>`를 쓸 때 `words.size()`를 넘기면 SPIR-V가 잘려서 로드됩니다. 반드시 `words.size() * sizeof(uint32_t)` 또는 `span.size_bytes()`를 사용하세요.
2. **입출력 `location` 불일치**: 정점 셰이더의 `out`과 프래그먼트 셰이더의 `in`은 변수 이름이 달라도 되지만 **`location` 번호와 타입이 일치**해야 합니다. 검증 레이어는 이 불일치를 경고 또는 오류로 잡아줍니다.
3. **푸시 상수 `stageFlags` 불일치**: `VkPushConstantRange`에 `VERTEX_BIT`만 지정해 놓고 `vkCmdPushConstants()`에 `VERTEX_BIT | FRAGMENT_BIT`를 넘기면 검증 오류가 발생합니다.
4. **오래된 `.spv` 파일**: 셰이더를 수정했는데 빌드 시스템이 재컴파일하지 않으면 이전 바이트코드가 계속 실행됩니다. `add_custom_command`의 `DEPENDS`와 `add_dependencies` 연결을 꼭 확인하세요.

---

## 요약

- Vulkan은 드라이버 단순화와 빌드 시점 검증을 위해 GLSL 텍스트가 아닌 **SPIR-V 이진 포맷**만 입력으로 받습니다.
- `glslc`로 `.vert`/`.frag` 파일을 `.spv`로 컴파일하고, CMake의 `add_custom_command`로 자동화할 수 있습니다.
- SPIR-V는 32비트 워드 기반이므로 `std::vector<uint32_t>`로 읽고 `codeSize`는 **바이트 단위**로 전달합니다.
- `VkShaderModule`은 파이프라인 생성 직후 파괴해도 되며, `VkPipelineLayout`은 셰이더가 참조할 디스크립터 셋과 푸시 상수 인터페이스를 정의합니다.
- **푸시 상수**는 128바이트(최소 보장) 이내의 작은 데이터를 커맨드 버퍼에 직접 담아 빠르게 셰이더로 전달하는 수단입니다.

---

## 연습문제

1. `triangle.vert`의 정점 좌표와 색상을 수정해 정삼각형에 가까운 모양으로 바꾸고, `glslc`로 컴파일한 뒤 `spirv-val`로 유효성을 검사해 보세요.
2. `readSpirvFile()` 함수에 4바이트 배수가 아닌 임의의 텍스트 파일을 넘겼을 때와, 잘못된 매직 넘버를 가진 이진 파일을 넘겼을 때 각각 예상한 예외 메시지가 출력되는지 확인해 보세요.
3. `triangle.frag`에 `layout(push_constant)` 블록으로 `vec4 tintColor`를 추가하고, `inColor * pc.tintColor.rgb`를 출력하도록 수정해 보세요. 이에 맞는 `VkPushConstantRange` 설정 코드도 작성해 보세요.
4. 정점 셰이더는 `mat4 model`(64바이트)만 쓰고 프래그먼트 셰이더는 `vec4 baseColor`(16바이트)만 쓸 때, 두 개의 `VkPushConstantRange`를 `offset`이 겹치지 않도록 구성하는 코드를 작성해 보세요.
5. GLSL에서 `pSpecializationInfo`로 분기 상수를 넘기는 방식과 푸시 상수로 런타임 `bool` 플래그를 넘기는 방식의 장단점을 성능 및 파이프라인 개수 관점에서 비교해 보세요.

---

📖 [◀ 이전: 4장. Surface, Swapchain과 Image View](ch04-SurfaceSwapchain과ImageView.md) | [목차](00-목차.md) | [다음: 6장. Dynamic Rendering과 Synchronization2 기초 ▶](ch06-DynamicRendering과Synchronization2.md)
