# 6장. Dynamic Rendering과 Synchronization2 기초

📖 [◀ 이전: 5장. SPIR-V 셰이더와 파이프라인 레이아웃](ch05-SPIRV셰이더와파이프라인레이아웃.md) | [목차](00-목차.md) | [다음: 7장. 그래픽스 파이프라인과 첫 삼각형 ▶](ch07-그래픽스파이프라인과첫삼각형.md)

---

기존 Vulkan 1.0 입문서에서 가장 악명 높았던 구간은 **`VkRenderPass`**와 **`VkFramebuffer`**였습니다. 단순히 화면에 삼각형 하나를 그리기 위해서도 어태치먼트 기술, 서브패스, 서브패스 의존성, 스왑체인 이미지마다 생성하는 프레임버퍼 등 수백 줄의 보일러플레이트가 필요했습니다.

**Vulkan 1.3**은 이 문제를 근본적으로 해결하는 두 가지 핵심 기능을 표준(Core)으로 승격시켰습니다.

1. **Dynamic Rendering**: `VkRenderPass`와 `VkFramebuffer` 없이 커맨드 버퍼에서 곧바로 렌더링 대상 이미지 뷰를 지정합니다.
2. **Synchronization2**: 더 명확하고 정밀한 64비트 스테이지·액세스 플래그로 이미지 레이아웃 전환과 실행/메모리 배리어를 기술합니다.

이 장에서는 두 기능의 원리와 실전 C++20 헬퍼 함수 구현을 익힙니다.

---

## 6.1 Vulkan 1.3 기능 활성화 확인

`vkCmdBeginRendering()`과 `vkCmdPipelineBarrier2()`를 사용하려면 `VkDevice` 생성 시(3장) `VkPhysicalDeviceVulkan13Features` 구조체로 두 기능을 명시적으로 활성화해야 합니다.

```cpp
VkPhysicalDeviceVulkan13Features features13{};
features13.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_VULKAN_1_3_FEATURES;
features13.dynamicRendering = VK_TRUE;
features13.synchronization2 = VK_TRUE;

VkDeviceCreateInfo deviceInfo{};
deviceInfo.sType = VK_STRUCTURE_TYPE_DEVICE_CREATE_INFO;
deviceInfo.pNext = &features13;
// ... queueCreateInfos, enabledExtensionNames 설정
```

> **참고**: Vulkan 1.3 지원 드라이버라도 `pNext` 체인에 `dynamicRendering = VK_TRUE`, `synchronization2 = VK_TRUE`를 켜지 않으면 검증 레이어가 기능 미활성화 오류를 보고합니다. 물리 디바이스가 해당 기능을 지원하는지도 `vkGetPhysicalDeviceFeatures2()`로 미리 확인해 두는 것이 안전합니다.

---

## 6.2 Dynamic Rendering: RenderPass와 Framebuffer의 대체

기존 방식과 Dynamic Rendering의 차이는 한눈에 비교됩니다.

| 항목 | 레거시 Vulkan 1.0~1.2 | Vulkan 1.3 Dynamic Rendering |
| --- | --- | --- |
| 렌더링 대상 정의 | `VkRenderPass` + `VkSubpassDescription` | `VkRenderingInfo` (커맨드 기록 시 직접 지정) |
| 이미지 뷰 묶음 | 스왑체인 이미지마다 `VkFramebuffer` 생성 | 별도 객체 불필요(`VkImageView` 직접 전달) |
| 레이아웃 전환 | RenderPass `initialLayout`/`finalLayout`에 암묵적 의존 | Synchronization2 배리어로 명시적 전환 |
| 파이프라인 연결 | `VkGraphicsPipelineCreateInfo::renderPass` | `pNext`에 `VkPipelineRenderingCreateInfo` 연결 |
| 스왑체인 리사이즈 | `VkFramebuffer` 전부 파괴 후 재생성 | 이미지 뷰만 새로 만들면 끝 |

이제 파이프라인과 프레임워크 코드가 훨씬 단순해지고, 렌더링 패스를 추가하거나 변경할 때도 `VkRenderPass` 호환성 규칙에 얽매일 필요가 없습니다.

### `VkRenderingAttachmentInfo`와 `VkRenderingInfo`

컬러 어태치먼트 하나에 그리는 기본 설정은 다음과 같습니다.

```cpp
VkClearValue clearValue{};
clearValue.color = {{0.08f, 0.10f, 0.14f, 1.0f}}; // 어두운 남색 배경

VkRenderingAttachmentInfo colorAttachment{};
colorAttachment.sType = VK_STRUCTURE_TYPE_RENDERING_ATTACHMENT_INFO;
colorAttachment.imageView = swapchainImageViews[imageIndex];
colorAttachment.imageLayout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL;
colorAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
colorAttachment.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
colorAttachment.clearValue = clearValue;

VkRenderingInfo renderingInfo{};
renderingInfo.sType = VK_STRUCTURE_TYPE_RENDERING_INFO;
renderingInfo.renderArea.offset = {0, 0};
renderingInfo.renderArea.extent = swapchainExtent;
renderingInfo.layerCount = 1;
renderingInfo.colorAttachmentCount = 1;
renderingInfo.pColorAttachments = &colorAttachment;
renderingInfo.pDepthAttachment = nullptr;
renderingInfo.pStencilAttachment = nullptr;

vkCmdBeginRendering(commandBuffer, &renderingInfo);
// 이곳에서 파이프라인 바인딩, 동적 상태 설정, 드로우 콜 실행
vkCmdEndRendering(commandBuffer);
```

각 필드의 의미는 다음과 같습니다.

- **`loadOp`**: 렌더링 시작 시 기존 이미지 내용을 어떻게 처리할지 지정합니다.
  - `LOAD_OP_CLEAR`: `clearValue` 색상으로 지우고 시작합니다.
  - `LOAD_OP_LOAD`: 이전 내용을 유지한 채 그 위에 덧붙여 그립니다(예: UI 오버레이 패스).
  - `LOAD_OP_DONT_CARE`: 기존 내용을 버립니다(화면 전체를 불투명하게 덮어 그릴 때 유리).
- **`storeOp`**: 렌더링 종료 후 결과를 메모리에 기록할지 지정합니다. 화면에 출력할 컬러 어태치먼트는 반드시 `STORE_OP_STORE`여야 합니다.
- **`layerCount`**: 일반 2D 렌더링에서는 `1`입니다. 큐브맵이나 텍스처 배열 다중 레이어 렌더링 시에만 1보다 큰 값을 사용합니다.

---

## 6.3 이미지 레이아웃(Image Layout)이란?

GPU는 텍스처나 렌더 타깃을 용도에 맞게 서로 다른 내부 메모리 배치(타일링, 압축 방식)로 저장할 때 가장 빠릅니다. Vulkan은 현재 이미지가 어떤 용도로 쓰이는지 **이미지 레이아웃(`VkImageLayout`)**으로 명시하도록 요구합니다.

| 레이아웃 | 주된 용도 |
| --- | --- |
| `VK_IMAGE_LAYOUT_UNDEFINED` | 초기 상태 또는 이전 내용이 필요 없을 때의 전환 출발점 |
| `VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL` | 컬러 렌더 타깃으로 쓰기/블렌딩할 때 |
| `VK_IMAGE_LAYOUT_DEPTH_ATTACHMENT_OPTIMAL` | 깊이 버퍼로 읽기/쓰기할 때(13장) |
| `VK_IMAGE_LAYOUT_PRESENT_SRC_KHR` | 스왑체인 이미지를 화면에 출력(`vkQueuePresentKHR`)하기 직전 |
| `VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL` | 셰이더에서 텍스처로 샘플링할 때(12장) |
| `VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL` | 버퍼→이미지 복사 등 전송 명령의 목적지일 때(12장) |
| `VK_IMAGE_LAYOUT_GENERAL` | 컴퓨트 셰이더 스토리지 이미지 등 범용 접근(16장) |

> **참고**: `VK_IMAGE_LAYOUT_UNDEFINED`는 **출발(`oldLayout`)**에만 사용할 수 있으며, 이전 이미지 내용을 보존하지 않아도 된다는 뜻입니다. 만약 이전 프레임이나 이전 패스의 픽셀을 유지해야 한다면 `oldLayout`에 실제 현재 레이아웃을 정확히 지정해야 합니다.

---

## 6.4 Synchronization2와 `VkImageMemoryBarrier2`

레이아웃 전환과 작업 순서 보장은 **파이프라인 배리어(Pipeline Barrier)**로 수행합니다. Vulkan 1.0의 `vkCmdPipelineBarrier()`는 스테이지 마스크를 명령어 인자로 한꺼번에 받아 여러 배리어의 의도가 섞이는 단점이 있었습니다.

**Synchronization2**의 `vkCmdPipelineBarrier2()`는 각 배리어 구조체(`VkImageMemoryBarrier2`) 안에 `srcStageMask`, `srcAccessMask`, `dstStageMask`, `dstAccessMask`를 직접 담으며, 64비트 플래그(`VK_PIPELINE_STAGE_2_*`, `VK_ACCESS_2_*`)를 사용해 훨씬 정밀하게 동기화할 수 있습니다.

배리어의 4가지 핵심 마스크는 다음 질문에 답한다고 생각하면 쉽습니다.

1. **`srcStageMask`**: 배리어 **이전**의 어떤 GPU 파이프라인 단계가 끝나야 하는가?
2. **`srcAccessMask`**: 그 단계가 수행한 어떤 **메모리 접근(보통 쓰기)**을 가시화(flush)해야 하는가?
3. **`dstStageMask`**: 배리어 **이후**의 어떤 GPU 파이프라인 단계가 대기해야 하는가?
4. **`dstAccessMask`**: 그 단계가 수행할 어떤 **메모리 접근(읽기/쓰기)**을 준비(invalidate)해야 하는가?

### 범용 이미지 레이아웃 전환 헬퍼 함수

프로젝트 전반(스왑체인, 텍스처, 섀도우 맵 등)에서 재사용할 수 있도록 C++20 헬퍼 함수를 작성해 둡니다.

```cpp
#include <vulkan/vulkan.h>

struct ImageTransition {
    VkImage image = VK_NULL_HANDLE;
    VkImageLayout oldLayout = VK_IMAGE_LAYOUT_UNDEFINED;
    VkImageLayout newLayout = VK_IMAGE_LAYOUT_UNDEFINED;
    VkPipelineStageFlags2 srcStageMask = VK_PIPELINE_STAGE_2_NONE;
    VkAccessFlags2 srcAccessMask = VK_ACCESS_2_NONE;
    VkPipelineStageFlags2 dstStageMask = VK_PIPELINE_STAGE_2_NONE;
    VkAccessFlags2 dstAccessMask = VK_ACCESS_2_NONE;
    VkImageAspectFlags aspectMask = VK_IMAGE_ASPECT_COLOR_BIT;
    uint32_t baseMipLevel = 0;
    uint32_t levelCount = 1;
    uint32_t baseArrayLayer = 0;
    uint32_t layerCount = 1;
};

void cmdTransitionImageLayout(VkCommandBuffer commandBuffer,
                              const ImageTransition& t) {
    VkImageMemoryBarrier2 barrier{};
    barrier.sType = VK_STRUCTURE_TYPE_IMAGE_MEMORY_BARRIER_2;
    barrier.srcStageMask = t.srcStageMask;
    barrier.srcAccessMask = t.srcAccessMask;
    barrier.dstStageMask = t.dstStageMask;
    barrier.dstAccessMask = t.dstAccessMask;
    barrier.oldLayout = t.oldLayout;
    barrier.newLayout = t.newLayout;
    barrier.srcQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
    barrier.dstQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
    barrier.image = t.image;
    barrier.subresourceRange.aspectMask = t.aspectMask;
    barrier.subresourceRange.baseMipLevel = t.baseMipLevel;
    barrier.subresourceRange.levelCount = t.levelCount;
    barrier.subresourceRange.baseArrayLayer = t.baseArrayLayer;
    barrier.subresourceRange.layerCount = t.layerCount;

    VkDependencyInfo dependencyInfo{};
    dependencyInfo.sType = VK_STRUCTURE_TYPE_DEPENDENCY_INFO;
    dependencyInfo.imageMemoryBarrierCount = 1;
    dependencyInfo.pImageMemoryBarriers = &barrier;

    vkCmdPipelineBarrier2(commandBuffer, &dependencyInfo);
}
```

`VK_QUEUE_FAMILY_IGNORED`는 큐 패밀리 소유권 이전(Queue Family Ownership Transfer)을 하지 않는다는 의미입니다. 같은 그래픽스 큐 안에서 레이아웃만 바꿀 때는 항상 `VK_QUEUE_FAMILY_IGNORED`를 지정합니다.

---

## 6.5 Dynamic Rendering 전후의 필수 배리어

스왑체인 이미지에 한 프레임을 그릴 때 필요한 레이아웃 전환은 딱 두 번입니다.

### 1) 렌더링 시작 전: `UNDEFINED` → `COLOR_ATTACHMENT_OPTIMAL`

매 프레임 화면을 `LOAD_OP_CLEAR`로 지우고 새로 그리므로 이전 내용은 필요하지 않습니다.

```cpp
cmdTransitionImageLayout(commandBuffer, ImageTransition{
    .image = swapchainImages[imageIndex],
    .oldLayout = VK_IMAGE_LAYOUT_UNDEFINED,
    .newLayout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL,
    .srcStageMask = VK_PIPELINE_STAGE_2_COLOR_ATTACHMENT_OUTPUT_BIT,
    .srcAccessMask = VK_ACCESS_2_NONE,
    .dstStageMask = VK_PIPELINE_STAGE_2_COLOR_ATTACHMENT_OUTPUT_BIT,
    .dstAccessMask = VK_ACCESS_2_COLOR_ATTACHMENT_WRITE_BIT,
});
```

여기서 `srcStageMask`에 `TOP_OF_PIPE_BIT` 대신 `COLOR_ATTACHMENT_OUTPUT_BIT`을 지정한 점이 중요합니다. 8장에서 `vkQueueSubmit2()`로 `imageAvailable` 세마포어를 대기할 때 대기 스테이지를 `COLOR_ATTACHMENT_OUTPUT_BIT`으로 설정하면, **이전 프레젠테이션 엔진이 이미지를 놓아주기 전까지 레이아웃 전환이 앞당겨 실행되지 않도록** 안전하게 맞물립니다.

### 2) 렌더링 종료 후: `COLOR_ATTACHMENT_OPTIMAL` → `PRESENT_SRC_KHR`

드로우 콜이 끝난 뒤에는 `vkQueuePresentKHR()`로 넘길 수 있도록 레이아웃을 `PRESENT_SRC_KHR`로 바꿉니다.

```cpp
cmdTransitionImageLayout(commandBuffer, ImageTransition{
    .image = swapchainImages[imageIndex],
    .oldLayout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL,
    .newLayout = VK_IMAGE_LAYOUT_PRESENT_SRC_KHR,
    .srcStageMask = VK_PIPELINE_STAGE_2_COLOR_ATTACHMENT_OUTPUT_BIT,
    .srcAccessMask = VK_ACCESS_2_COLOR_ATTACHMENT_WRITE_BIT,
    .dstStageMask = VK_PIPELINE_STAGE_2_BOTTOM_OF_PIPE_BIT,
    .dstAccessMask = VK_ACCESS_2_NONE,
});
```

- `srcStageMask`/`srcAccessMask`: 컬러 어태치먼트 출력 단계의 쓰기가 모두 끝나고 가시화될 때까지 기다립니다.
- `dstStageMask = BOTTOM_OF_PIPE_BIT`, `dstAccessMask = NONE`: 이후의 동기화는 `vkQueuePresentKHR()`에 전달하는 `renderFinished` 세마포어가 책임집니다.

### 전체 흐름 코드 스케치

```cpp
// 1. 스왑체인 이미지를 렌더 타깃 레이아웃으로 전환
cmdTransitionImageLayout(cmd, { /* UNDEFINED -> COLOR_ATTACHMENT_OPTIMAL */ });

// 2. Dynamic Rendering 시작
vkCmdBeginRendering(cmd, &renderingInfo);

// 3. 파이프라인 바인딩, Viewport/Scissor 설정, vkCmdDraw(cmd, 3, 1, 0, 0)
recordTriangleDraw(cmd, pipeline, swapchainExtent);

// 4. Dynamic Rendering 종료
vkCmdEndRendering(cmd);

// 5. 스왑체인 이미지를 출력용 레이아웃으로 전환
cmdTransitionImageLayout(cmd, { /* COLOR_ATTACHMENT_OPTIMAL -> PRESENT_SRC_KHR */ });
```

---

## 6.6 자주 쓰는 Synchronization2 전환 패턴 요약

이미지 레이아웃 전환은 12장(텍스처), 13장(깊이 버퍼), 15장(섀도우 맵)에서도 계속 반복됩니다. 대표적인 전환 패턴을 미리 정리해 두면 필요할 때마다 바로 참고할 수 있습니다.

| 전환 목적 | `oldLayout` → `newLayout` | `srcStageMask` / `srcAccessMask` | `dstStageMask` / `dstAccessMask` |
| --- | --- | --- | --- |
| 스왑체인 렌더 시작 | `UNDEFINED` → `COLOR_ATTACHMENT_OPTIMAL` | `COLOR_ATTACHMENT_OUTPUT` / `NONE` | `COLOR_ATTACHMENT_OUTPUT` / `COLOR_ATTACHMENT_WRITE` |
| 스왑체인 화면 출력 | `COLOR_ATTACHMENT_OPTIMAL` → `PRESENT_SRC_KHR` | `COLOR_ATTACHMENT_OUTPUT` / `COLOR_ATTACHMENT_WRITE` | `BOTTOM_OF_PIPE` / `NONE` |
| 깊이 버퍼 초기화 | `UNDEFINED` → `DEPTH_ATTACHMENT_OPTIMAL` | `EARLY_FRAGMENT_TESTS` / `NONE` | `EARLY_FRAGMENT_TESTS` / `DEPTH_STENCIL_ATTACHMENT_WRITE` |
| 텍스처 업로드 준비 | `UNDEFINED` → `TRANSFER_DST_OPTIMAL` | `TOP_OF_PIPE` / `NONE` | `COPY` / `TRANSFER_WRITE` |
| 텍스처 샘플링 준비 | `TRANSFER_DST_OPTIMAL` → `SHADER_READ_ONLY_OPTIMAL` | `COPY` / `TRANSFER_WRITE` | `FRAGMENT_SHADER` / `SHADER_SAMPLED_READ` |

> **참고**: `VK_PIPELINE_STAGE_2_COPY_BIT`와 `VK_ACCESS_2_SHADER_SAMPLED_READ_BIT`처럼 더 세밀해진 이름들은 Synchronization2에서 새로 도입된 플래그입니다.

---

## 6.7 `VkPipelineRenderingCreateInfo` 미리 보기

Dynamic Rendering을 사용할 때는 그래픽스 파이프라인을 만들 때도 `VkRenderPass` 대신 **"이 파이프라인은 어떤 포맷의 어태치먼트에 그릴 것인가"**를 알려주어야 합니다. 7장에서 사용할 구조체를 미리 살펴보면 다음과 같습니다.

```cpp
VkFormat colorFormat = swapchainImageFormat;

VkPipelineRenderingCreateInfo renderingCreateInfo{};
renderingCreateInfo.sType = VK_STRUCTURE_TYPE_PIPELINE_RENDERING_CREATE_INFO;
renderingCreateInfo.colorAttachmentCount = 1;
renderingCreateInfo.pColorAttachmentFormats = &colorFormat;
// 깊이/스텐실을 아직 쓰지 않으면 VK_FORMAT_UNDEFINED로 둡니다.
renderingCreateInfo.depthAttachmentFormat = VK_FORMAT_UNDEFINED;
renderingCreateInfo.stencilAttachmentFormat = VK_FORMAT_UNDEFINED;
```

이 구조체의 포인터를 `VkGraphicsPipelineCreateInfo::pNext`에 연결하고 `renderPass = VK_NULL_HANDLE`로 두면 됩니다.

---

## 6.8 자주 만나는 실수와 디버깅 팁

1. **배리어 레이아웃과 `VkRenderingAttachmentInfo::imageLayout` 불일치**: 배리어로 `COLOR_ATTACHMENT_OPTIMAL`로 전환해 놓고 `colorAttachment.imageLayout`에 다른 값을 넣으면 검증 레이어가 즉시 오류를 출력합니다.
2. **Dynamic Rendering 범위 안에서 배리어 호출**: `vkCmdBeginRendering()`과 `vkCmdEndRendering()` 사이에서는 일반적인 `vkCmdPipelineBarrier2()` 이미지 레이아웃 전환을 호출할 수 없습니다. 반드시 렌더링 시작 전이나 종료 후에 호출하세요.
3. **`srcStageMask = TOP_OF_PIPE_BIT` 습관적 사용**: 이미지 획득 세마포어 대기와 맞물리지 않아 경쟁 조건(race condition)이 생길 수 있습니다. 가급적 실제 리소스를 쓰는 스테이지(`COLOR_ATTACHMENT_OUTPUT_BIT` 등)를 지정하세요.
4. **지정된 초기화(Designated Initializers) 순서 주의**: C++20 지정된 초기화는 **구조체 멤버 선언 순서와 정확히 일치**해야 컴파일됩니다.

---

## 요약

- Vulkan 1.3의 **Dynamic Rendering**은 `VkRenderPass`와 `VkFramebuffer`를 대체하여 `vkCmdBeginRendering()`만으로 렌더링 패스를 시작합니다.
- `dynamicRendering`과 `synchronization2`는 `VkPhysicalDeviceVulkan13Features`를 통해 `VkDevice` 생성 시 활성화해야 합니다.
- 이미지가 GPU 내에서 효율적으로 사용되도록 용도가 바뀔 때마다 **이미지 레이아웃 전환**을 명시해야 합니다.
- **Synchronization2**(`vkCmdPipelineBarrier2`, `VkImageMemoryBarrier2`)는 64비트 스테이지·액세스 마스크로 명확하고 안전한 동기화를 제공합니다.
- 스왑체인 출력의 기본 전환 쌍은 `UNDEFINED → COLOR_ATTACHMENT_OPTIMAL`(렌더 전)과 `COLOR_ATTACHMENT_OPTIMAL → PRESENT_SRC_KHR`(렌더 후)입니다.

---

## 연습문제

1. `cmdTransitionImageLayout()`을 활용해 `clearValue.color`를 프레임마다 서서히 바뀌는 색상으로 계산하고(예: `std::sin(time)`), 삼각형 없이도 화면 배경색이 부드럽게 변하는 구조를 구상해 보세요.
2. 이전 패스에서 이미 그려진 이미지 위에 반투명 UI를 덧붙여 그리려고 합니다. `oldLayout`, `newLayout`, `loadOp`, `srcStageMask`, `srcAccessMask`를 각각 어떻게 설정해야 하는지 설명해 보세요.
3. 깊이 버퍼(`VK_FORMAT_D32_SFLOAT`)를 추가해 `UNDEFINED → DEPTH_ATTACHMENT_OPTIMAL`로 전환할 때 `ImageTransition` 구조체의 `aspectMask`, `dstStageMask`, `dstAccessMask`는 어떻게 바뀌어야 하는지 작성해 보세요.
4. `vkCmdBeginRendering()`과 `vkCmdEndRendering()` 사이에서 이미지 레이아웃을 전환할 수 없는 이유를 GPU의 타일 기반 렌더링 및 렌더 패스 실행 모델 관점에서 생각해 보세요.
5. 기존 `VkRenderPass` 방식과 비교했을 때 Dynamic Rendering이 엔진 아키텍처(예: 멀티 패스, 포스트 프로세싱, 스왑체인 리사이즈)에 주는 장점 두 가지를 정리해 보세요.

---

📖 [◀ 이전: 5장. SPIR-V 셰이더와 파이프라인 레이아웃](ch05-SPIRV셰이더와파이프라인레이아웃.md) | [목차](00-목차.md) | [다음: 7장. 그래픽스 파이프라인과 첫 삼각형 ▶](ch07-그래픽스파이프라인과첫삼각형.md)
