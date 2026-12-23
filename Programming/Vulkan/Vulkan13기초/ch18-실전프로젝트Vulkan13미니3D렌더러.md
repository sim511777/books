# 18장. 실전 프로젝트: Vulkan 1.3 미니 3D 렌더러

📖 [◀ 이전: 17장. Bindless 개요, 멀티스레딩과 RenderDoc 디버깅](ch17-Bindless멀티스레딩과RenderDoc디버깅.md) | [목차](00-목차.md) | [다음: 부록. Vulkan 1.3 빠른 참조 ▶](appendix-부록.md)

---

이 장에서는 1장부터 17장까지 익힌 모든 핵심 기술을 하나의 동작하는 아키텍처로 통합해 **Vulkan 1.3 미니 3D 렌더러(`MiniVulkanRenderer`)**를 완성합니다. 레거시 `VkRenderPass`와 `VkFramebuffer`를 전혀 사용하지 않고, 오직 **Dynamic Rendering**, **Synchronization2**, **VMA(Vulkan Memory Allocator)**, **Frames in Flight(2프레임)**, **텍스처/샘플러**, **깊이 버퍼**, **Blinn-Phong 조명**, **오빗 카메라**로만 이루어진 깔끔한 C++20 코드베이스를 설계하고 구현해 보겠습니다.

## 1. 프로젝트 구조와 빌드 설정

실전 프로젝트는 관리와 확장이 쉽도록 파일 역할을 분리합니다.

```text
MiniVulkanRenderer/
├── CMakeLists.txt
├── shaders/
│   ├── mini3d.vert
│   └── mini3d.frag
├── assets/
│   └── albedo.png
└── src/
    ├── main.cpp
    ├── VulkanContext.hpp      // Instance, Device, Queue, Swapchain, VMA
    ├── Camera.hpp             // 오빗 카메라 (GLM_FORCE_DEPTH_ZERO_TO_ONE)
    ├── Renderer.hpp           // 파이프라인, 디스크립터, 프레임 루프
    └── Renderer.cpp
```

### 1.1 `CMakeLists.txt` (셰이더 자동 컴파일 포함)

`glslc`로 GLSL 셰이더를 SPIR-V로 자동 변환하고, C++20 표준과 Vulkan 1.3 의존성을 연결합니다.

```cmake
cmake_minimum_required(VERSION 3.22)
project(MiniVulkanRenderer LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Vulkan REQUIRED)
find_package(glfw3 CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)
find_package(VulkanMemoryAllocator CONFIG REQUIRED)

add_executable(MiniVulkanRenderer
    src/main.cpp
    src/Renderer.cpp
)

target_compile_definitions(MiniVulkanRenderer PRIVATE
    GLM_FORCE_RADIANS
    GLM_FORCE_DEPTH_ZERO_TO_ONE
    GLFW_INCLUDE_VULKAN
)

target_link_libraries(MiniVulkanRenderer PRIVATE
    Vulkan::Vulkan
    glfw
    glm::glm
    GPUOpen::VulkanMemoryAllocator
)

# GLSL -> SPIR-V 자동 컴파일
find_program(GLSLC_EXECUTABLE glslc REQUIRED)
set(SHADER_DIR ${CMAKE_CURRENT_SOURCE_DIR}/shaders)
set(SPIRV_DIR ${CMAKE_CURRENT_BINARY_DIR}/shaders)
file(MAKE_DIRECTORY ${SPIRV_DIR})

foreach(SHADER mini3d.vert mini3d.frag)
    set(IN_SHADER ${SHADER_DIR}/${SHADER})
    set(OUT_SPV ${SPIRV_DIR}/${SHADER}.spv)
    add_custom_command(
        OUTPUT ${OUT_SPV}
        COMMAND ${GLSLC_EXECUTABLE} ${IN_SHADER} -o ${OUT_SPV}
        DEPENDS ${IN_SHADER}
        COMMENT "Compiling shader ${SHADER}"
    )
    list(APPEND SPV_FILES ${OUT_SPV})
endforeach()

add_custom_target(Shaders ALL DEPENDS ${SPV_FILES})
add_dependencies(MiniVulkanRenderer Shaders)
```

## 2. 데이터 구조와 프레임 리소스 설계

Vulkan 1.3 렌더러의 핵심은 **GPU가 읽는 데이터 구조**와 **프레임별 동기화 자원**을 명확히 분리하는 것입니다.

```cpp
// src/Renderer.hpp (핵심 구조체 발췌)
#pragma once
#include <vulkan/vulkan.h>
#include <vk_mem_alloc.h>
#include <glm/glm.hpp>
#include <array>
#include <vector>

constexpr uint32_t kMaxFramesInFlight = 2;

struct Vertex {
    glm::vec3 pos;
    glm::vec3 normal;
    glm::vec2 uv;

    static VkVertexInputBindingDescription bindingDesc() {
        return {0, sizeof(Vertex), VK_VERTEX_INPUT_RATE_VERTEX};
    }

    static std::array<VkVertexInputAttributeDescription, 3> attributeDescs() {
        return {{
            {0, 0, VK_FORMAT_R32G32B32_SFLOAT, offsetof(Vertex, pos)},
            {1, 0, VK_FORMAT_R32G32B32_SFLOAT, offsetof(Vertex, normal)},
            {2, 0, VK_FORMAT_R32G32_SFLOAT,    offsetof(Vertex, uv)},
        }};
    }
};

struct GlobalUBO {
    alignas(16) glm::mat4 view;
    alignas(16) glm::mat4 proj;
    alignas(16) glm::vec4 lightPos;   // xyz: 광원 위치, w: 세기
    alignas(16) glm::vec4 cameraPos;  // xyz: 카메라 위치
};

struct PushConstants {
    alignas(16) glm::mat4 model;
    alignas(16) glm::vec4 baseColor;
};

struct AllocatedBuffer {
    VkBuffer buffer = VK_NULL_HANDLE;
    VmaAllocation allocation = VK_NULL_HANDLE;
};

struct AllocatedImage {
    VkImage image = VK_NULL_HANDLE;
    VkImageView view = VK_NULL_HANDLE;
    VmaAllocation allocation = VK_NULL_HANDLE;
    VkFormat format = VK_FORMAT_UNDEFINED;
};

struct FrameResources {
    VkCommandPool commandPool = VK_NULL_HANDLE;
    VkCommandBuffer commandBuffer = VK_NULL_HANDLE;
    VkSemaphore imageAvailable = VK_NULL_HANDLE;
    VkFence inFlightFence = VK_NULL_HANDLE;

    AllocatedBuffer uboBuffer{};
    void* uboMapped = nullptr;
    VkDescriptorSet descriptorSet = VK_NULL_HANDLE;
};
```

> **참고**: `renderFinished` 세마포어는 프레젠트 엔진이 이전 이미지가 화면에 표시되기 전까지 참조할 수 있으므로, `kMaxFramesInFlight` 개수가 아니라 **스왑체인 이미지 개수만큼**(`std::vector<VkSemaphore> m_renderFinishedPerImage`) 생성해 두는 것이 검증 레이어 오류를 피하는 최신 베스트 프랙티스입니다.

## 3. 오빗 카메라 (`Camera.hpp`)

Vulkan의 클립 공간은 **Y축이 아래쪽을 향하고 깊이(Z)가 `0.0 ~ 1.0`**입니다. `GLM_FORCE_DEPTH_ZERO_TO_ONE`을 정의한 상태에서 투영 행렬의 `proj[1][1]` 부호만 반전해 줍니다.

```cpp
// src/Camera.hpp
#pragma once
#include <glm/glm.hpp>
#include <glm/gtc/matrix_transform.hpp>
#include <algorithm>
#include <cmath>

class OrbitCamera {
public:
    float yaw = 0.6f;
    float pitch = 0.4f;
    float distance = 4.5f;
    glm::vec3 target{0.0f, 0.0f, 0.0f};

    void rotate(float dx, float dy) {
        yaw += dx * 0.008f;
        pitch = std::clamp(pitch + dy * 0.008f, -1.4f, 1.4f);
    }

    void zoom(float delta) {
        distance = std::clamp(distance - delta * 0.35f, 1.2f, 20.0f);
    }

    glm::vec3 position() const {
        return target + glm::vec3(
            distance * std::cos(pitch) * std::sin(yaw),
            distance * std::sin(pitch),
            distance * std::cos(pitch) * std::cos(yaw)
        );
    }

    glm::mat4 viewMatrix() const {
        return glm::lookAt(position(), target, glm::vec3(0.0f, 1.0f, 0.0f));
    }

    glm::mat4 projMatrix(float aspect) const {
        glm::mat4 proj = glm::perspective(glm::radians(50.0f), aspect, 0.1f, 100.0f);
        proj[1][1] *= -1.0f; // Vulkan Y축 반전
        return proj;
    }
};
```

## 4. 통합 셰이더 (`mini3d.vert` / `mini3d.frag`)

### 4.1 정점 셰이더 (`shaders/mini3d.vert`)

```glsl
#version 460

layout(location = 0) in vec3 inPos;
layout(location = 1) in vec3 inNormal;
layout(location = 2) in vec2 inUV;

layout(set = 0, binding = 0) uniform GlobalUBO {
    mat4 view;
    mat4 proj;
    vec4 lightPos;
    vec4 cameraPos;
} ubo;

layout(push_constant) uniform PushConstants {
    mat4 model;
    vec4 baseColor;
} pc;

layout(location = 0) out vec3 outWorldPos;
layout(location = 1) out vec3 outNormal;
layout(location = 2) out vec2 outUV;

void main() {
    vec4 worldPos = pc.model * vec4(inPos, 1.0);
    outWorldPos = worldPos.xyz;
    outNormal = mat3(transpose(inverse(pc.model))) * inNormal;
    outUV = inUV;
    gl_Position = ubo.proj * ubo.view * worldPos;
}
```

### 4.2 프래그먼트 셰이더 (`shaders/mini3d.frag`)

```glsl
#version 460

layout(location = 0) in vec3 inWorldPos;
layout(location = 1) in vec3 inNormal;
layout(location = 2) in vec2 inUV;

layout(set = 0, binding = 0) uniform GlobalUBO {
    mat4 view;
    mat4 proj;
    vec4 lightPos;
    vec4 cameraPos;
} ubo;

layout(set = 0, binding = 1) uniform sampler2D albedoTex;

layout(push_constant) uniform PushConstants {
    mat4 model;
    vec4 baseColor;
} pc;

layout(location = 0) out vec4 outColor;

void main() {
    vec3 N = normalize(inNormal);
    vec3 L = normalize(ubo.lightPos.xyz - inWorldPos);
    vec3 V = normalize(ubo.cameraPos.xyz - inWorldPos);
    vec3 H = normalize(L + V);

    vec3 albedo = texture(albedoTex, inUV).rgb * pc.baseColor.rgb;
    float diff = max(dot(N, L), 0.0);
    float spec = pow(max(dot(N, H), 0.0), 48.0);

    vec3 ambient = albedo * 0.15;
    vec3 diffuse = albedo * diff * ubo.lightPos.w;
    vec3 specular = vec3(0.4) * spec * ubo.lightPos.w;

    outColor = vec4(ambient + diffuse + specular, 1.0);
}
```

스왑체인 포맷으로 `VK_FORMAT_B8G8R8A8_SRGB`를 선택했기 때문에, 셰이더가 선형(Linear) 색 공간을 출력하면 GPU가 프레젠트 직전에 자동으로 sRGB 감마 인코딩을 적용해 줍니다.

## 5. 핵심 프레임 루프 (`drawFrame`)

아래 코드는 Dynamic Rendering과 Synchronization2를 이용해 한 프레임을 안전하게 기록하고 제출하는 핵심 흐름입니다.

```cpp
void Renderer::drawFrame(float timeSec) {
    FrameResources& frame = m_frames[m_currentFrame];

    // 1. 이전 프레임의 GPU 작업 완료 대기
    vkWaitForFences(m_device, 1, &frame.inFlightFence, VK_TRUE, UINT64_MAX);

    // 2. 스왑체인 이미지 획득
    uint32_t imageIndex = 0;
    VkResult acquireResult = vkAcquireNextImageKHR(
        m_device, m_swapchain, UINT64_MAX,
        frame.imageAvailable, VK_NULL_HANDLE, &imageIndex);

    if (acquireResult == VK_ERROR_OUT_OF_DATE_KHR) {
        recreateSwapchain();
        return;
    }

    // 실제 제출이 확실할 때만 펜스 리셋 (리사이즈 데드락 방지)
    vkResetFences(m_device, 1, &frame.inFlightFence);

    // 3. 프레임별 UBO 갱신 (Persistent Mapped 메모리)
    const float aspect = static_cast<float>(m_swapchainExtent.width)
                       / static_cast<float>(m_swapchainExtent.height);
    GlobalUBO ubo{};
    ubo.view = m_camera.viewMatrix();
    ubo.proj = m_camera.projMatrix(aspect);
    ubo.lightPos = glm::vec4(3.0f, 4.0f, 3.0f, 1.15f);
    ubo.cameraPos = glm::vec4(m_camera.position(), 1.0f);
    std::memcpy(frame.uboMapped, &ubo, sizeof(ubo));

    // 4. 커맨드 버퍼 기록 시작
    vkResetCommandPool(m_device, frame.commandPool, 0);
    VkCommandBufferBeginInfo beginInfo{};
    beginInfo.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_BEGIN_INFO;
    beginInfo.flags = VK_COMMAND_BUFFER_USAGE_ONE_TIME_SUBMIT_BIT;
    vkBeginCommandBuffer(frame.commandBuffer, &beginInfo);

    // 5. 스왑체인 이미지: UNDEFINED -> COLOR_ATTACHMENT_OPTIMAL
    transitionImageLayout2(
        frame.commandBuffer, m_swapchainImages[imageIndex],
        VK_IMAGE_LAYOUT_UNDEFINED, VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL,
        VK_PIPELINE_STAGE_2_COLOR_ATTACHMENT_OUTPUT_BIT, VK_ACCESS_2_NONE,
        VK_PIPELINE_STAGE_2_COLOR_ATTACHMENT_OUTPUT_BIT, VK_ACCESS_2_COLOR_ATTACHMENT_WRITE_BIT,
        VK_IMAGE_ASPECT_COLOR_BIT);

    // 6. Dynamic Rendering 설정
    VkRenderingAttachmentInfo colorAttachment{};
    colorAttachment.sType = VK_STRUCTURE_TYPE_RENDERING_ATTACHMENT_INFO;
    colorAttachment.imageView = m_swapchainImageViews[imageIndex];
    colorAttachment.imageLayout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL;
    colorAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
    colorAttachment.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
    colorAttachment.clearValue.color = {{0.06f, 0.08f, 0.12f, 1.0f}};

    VkRenderingAttachmentInfo depthAttachment{};
    depthAttachment.sType = VK_STRUCTURE_TYPE_RENDERING_ATTACHMENT_INFO;
    depthAttachment.imageView = m_depthImage.view;
    depthAttachment.imageLayout = VK_IMAGE_LAYOUT_DEPTH_ATTACHMENT_OPTIMAL;
    depthAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
    depthAttachment.storeOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
    depthAttachment.clearValue.depthStencil = {1.0f, 0};

    VkRenderingInfo renderingInfo{};
    renderingInfo.sType = VK_STRUCTURE_TYPE_RENDERING_INFO;
    renderingInfo.renderArea = {{0, 0}, m_swapchainExtent};
    renderingInfo.layerCount = 1;
    renderingInfo.colorAttachmentCount = 1;
    renderingInfo.pColorAttachments = &colorAttachment;
    renderingInfo.pDepthAttachment = &depthAttachment;

    vkCmdBeginRendering(frame.commandBuffer, &renderingInfo);

    // 동적 Viewport / Scissor 설정
    VkViewport viewport{0.0f, 0.0f,
                        static_cast<float>(m_swapchainExtent.width),
                        static_cast<float>(m_swapchainExtent.height), 0.0f, 1.0f};
    VkRect2D scissor{{0, 0}, m_swapchainExtent};
    vkCmdSetViewport(frame.commandBuffer, 0, 1, &viewport);
    vkCmdSetScissor(frame.commandBuffer, 0, 1, &scissor);

    // 파이프라인, 디스크립터, 버텍스/인덱스 버퍼 바인딩
    vkCmdBindPipeline(frame.commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, m_pipeline);
    vkCmdBindDescriptorSets(frame.commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS,
                            m_pipelineLayout, 0, 1, &frame.descriptorSet, 0, nullptr);

    VkDeviceSize offset = 0;
    vkCmdBindVertexBuffers(frame.commandBuffer, 0, 1, &m_meshVertexBuffer.buffer, &offset);
    vkCmdBindIndexBuffer(frame.commandBuffer, m_meshIndexBuffer.buffer, 0, VK_INDEX_TYPE_UINT32);

    // 회전하는 오브젝트 드로우
    PushConstants pc{};
    pc.model = glm::rotate(glm::mat4(1.0f), timeSec * 0.7f, glm::vec3(0.0f, 1.0f, 0.0f));
    pc.baseColor = glm::vec4(1.0f, 0.92f, 0.85f, 1.0f);
    vkCmdPushConstants(frame.commandBuffer, m_pipelineLayout,
                       VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT,
                       0, sizeof(pc), &pc);
    vkCmdDrawIndexed(frame.commandBuffer, m_meshIndexCount, 1, 0, 0, 0);

    vkCmdEndRendering(frame.commandBuffer);

    // 7. 스왑체인 이미지: COLOR_ATTACHMENT_OPTIMAL -> PRESENT_SRC_KHR
    transitionImageLayout2(
        frame.commandBuffer, m_swapchainImages[imageIndex],
        VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL, VK_IMAGE_LAYOUT_PRESENT_SRC_KHR,
        VK_PIPELINE_STAGE_2_COLOR_ATTACHMENT_OUTPUT_BIT, VK_ACCESS_2_COLOR_ATTACHMENT_WRITE_BIT,
        VK_PIPELINE_STAGE_2_NONE, VK_ACCESS_2_NONE,
        VK_IMAGE_ASPECT_COLOR_BIT);

    vkEndCommandBuffer(frame.commandBuffer);

    // 8. Synchronization2 기반 큐 제출
    VkSemaphoreSubmitInfo waitInfo{};
    waitInfo.sType = VK_STRUCTURE_TYPE_SEMAPHORE_SUBMIT_INFO;
    waitInfo.semaphore = frame.imageAvailable;
    waitInfo.stageMask = VK_PIPELINE_STAGE_2_COLOR_ATTACHMENT_OUTPUT_BIT;

    VkSemaphoreSubmitInfo signalInfo{};
    signalInfo.sType = VK_STRUCTURE_TYPE_SEMAPHORE_SUBMIT_INFO;
    signalInfo.semaphore = m_renderFinishedPerImage[imageIndex];
    signalInfo.stageMask = VK_PIPELINE_STAGE_2_ALL_GRAPHICS_BIT;

    VkCommandBufferSubmitInfo cmdInfo{};
    cmdInfo.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_SUBMIT_INFO;
    cmdInfo.commandBuffer = frame.commandBuffer;

    VkSubmitInfo2 submitInfo{};
    submitInfo.sType = VK_STRUCTURE_TYPE_SUBMIT_INFO_2;
    submitInfo.waitSemaphoreInfoCount = 1;
    submitInfo.pWaitSemaphoreInfos = &waitInfo;
    submitInfo.commandBufferInfoCount = 1;
    submitInfo.pCommandBufferInfos = &cmdInfo;
    submitInfo.signalSemaphoreInfoCount = 1;
    submitInfo.pSignalSemaphoreInfos = &signalInfo;

    vkQueueSubmit2(m_graphicsQueue, 1, &submitInfo, frame.inFlightFence);

    // 9. 화면 프레젠트
    VkPresentInfoKHR presentInfo{};
    presentInfo.sType = VK_STRUCTURE_TYPE_PRESENT_INFO_KHR;
    presentInfo.waitSemaphoreCount = 1;
    presentInfo.pWaitSemaphores = &m_renderFinishedPerImage[imageIndex];
    presentInfo.swapchainCount = 1;
    presentInfo.pSwapchains = &m_swapchain;
    presentInfo.pImageIndices = &imageIndex;

    VkResult presentResult = vkQueuePresentKHR(m_presentQueue, &presentInfo);
    if (presentResult == VK_ERROR_OUT_OF_DATE_KHR || presentResult == VK_SUBOPTIMAL_KHR || m_framebufferResized) {
        m_framebufferResized = false;
        recreateSwapchain();
    }

    m_currentFrame = (m_currentFrame + 1) % kMaxFramesInFlight;
}
```

## 6. 안전한 리소스 해제 순서 (`cleanup`)

Vulkan은 객체 간 의존 관계를 검증 레이어로 엄격하게 검사합니다. 종료 시에는 반드시 **`vkDeviceWaitIdle(m_device)`**를 먼저 호출해 GPU가 모든 작업을 끝낸 뒤, **생성 역순**으로 파괴해야 합니다.

1. `vkDeviceWaitIdle(m_device)`
2. 프레임별 리소스 (`uboBuffer`, `commandPool`, `imageAvailable`, `inFlightFence`) 및 스왑체인별 `renderFinished` 세마포어
3. `m_pipeline`, `m_pipelineLayout`
4. `m_descriptorPool`, `m_descriptorSetLayout`
5. 텍스처 샘플러/이미지 뷰/이미지, 메시 정점·인덱스 버퍼(VMA)
6. 깊이 이미지 뷰/이미지, 스왑체인 이미지 뷰, `m_swapchain`
7. **`vmaDestroyAllocator(m_allocator)`** (모든 VMA 버퍼·이미지가 먼저 해제된 뒤!)
8. `vkDestroyDevice(m_device)`
9. `vkDestroySurfaceKHR(m_instance, m_surface)`, 디버그 메신저, `vkDestroyInstance(m_instance)`
10. `glfwDestroyWindow`, `glfwTerminate`

## 7. 다음 단계 확장 로드맵

이제 탄탄한 Vulkan 1.3 베이스가 완성되었습니다. 여기서 다음 기능들을 하나씩 얹어 보면 훌륭한 포트폴리오 3D 엔진으로 발전시킬 수 있습니다.

- **glTF 2.0 로더 연동**: `fastgltf` 또는 `tinygltf`로 다중 메시/노드 계층/PBR 텍스처를 불러오기
- **섀도우 맵 통합**: 15장의 오프스크린 깊이 패스를 `drawFrame`의 메인 패스 앞에 연결
- **Bindless 머티리얼 시스템**: 17장의 Descriptor Indexing을 적용해 모든 glTF 텍스처를 한 배열에 관리
- **GUI 디버그 패널**: Dear ImGui(`imgui_impl_vulkan` Dynamic Rendering 모드)로 광원 위치와 FPS 확인
- **컴퓨트 후처리**: 16장의 스토리지 이미지와 타임라인 세마포어로 Bloom/ACES 톤매핑 패스 추가

## 요약

- Vulkan 1.3 미니 3D 렌더러는 **Dynamic Rendering + Synchronization2 + VMA + Frames in Flight** 조합으로 레거시 보일러플레이트를 크게 줄일 수 있습니다.
- `renderFinished` 세마포어는 스왑체인 이미지 개수만큼 생성하고, `vkResetFences`는 `vkAcquireNextImageKHR` 성공 이후에 호출해야 리사이즈 시 데드락을 피할 수 있습니다.
- `GLM_FORCE_DEPTH_ZERO_TO_ONE`과 `proj[1][1] *= -1.0f` 조합으로 Vulkan 클립 공간(Y축 반전, 깊이 0~1)에 맞춘 오빗 카메라를 구현했습니다.
- 종료 시 `vkDeviceWaitIdle` 후 모든 VMA 리소스를 먼저 해제하고 `vmaDestroyAllocator` → `vkDestroyDevice` 순으로 정리해야 검증 레이어 오류 0건을 달성할 수 있습니다.

## 연습문제

1. 본문의 `drawFrame`에서 `PushConstants`를 바꿔, 서로 다른 위치와 색상을 가진 큐브 3개를 한 프레임에 렌더링해 보세요.
2. 마우스 왼쪽 드래그로 `OrbitCamera::rotate`, 스크롤 휠로 `OrbitCamera::zoom`이 동작하도록 GLFW 콜백을 연결해 보세요.
3. 14장의 PBR(Cook-Torrance) 프래그먼트 셰이더로 `mini3d.frag`를 교체하고, 금속도(metallic)와 거칠기(roughness)를 `PushConstants`로 조절해 보세요.
4. `MiniVulkanRenderer`를 창 최소화(크기 `0 x 0`) 후 복원했을 때 크래시 없이 복구되도록 `recreateSwapchain()`에 대기 루프(`while (width == 0 || height == 0) glfwWaitEvents();`)를 구현해 보세요.
5. 17장의 `ScopedDebugLabel`을 `drawFrame()`에 추가해 RenderDoc에서 `Main Pass`와 모든 버퍼/이미지가 읽기 좋은 이름으로 표시되는지 검증해 보세요.

---

📖 [◀ 이전: 17장. Bindless 개요, 멀티스레딩과 RenderDoc 디버깅](ch17-Bindless멀티스레딩과RenderDoc디버깅.md) | [목차](00-목차.md) | [다음: 부록. Vulkan 1.3 빠른 참조 ▶](appendix-부록.md)
