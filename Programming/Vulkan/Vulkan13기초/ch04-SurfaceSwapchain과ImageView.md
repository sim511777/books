# 4장. Surface, Swapchain과 Image View

📖 [◀ 이전: 3장. Instance, Physical Device, Logical Device와 Queue](ch03-InstanceDevice와Queue.md) | [목차](00-목차.md) | [다음: 5장. SPIR-V 셰이더와 파이프라인 레이아웃 ▶](ch05-SPIRV셰이더와파이프라인레이아웃.md)

---

Vulkan은 운영체제의 창(Window) 시스템을 전혀 모르는 플랫폼 독립적 API입니다. 따라서 3장에서 만든 `VkDevice`로 아무리 열심히 그림을 그려도, 그것을 실제 모니터 창에 출력하려면 두 가지 다리가 필요합니다.

- **`VkSurfaceKHR`**: GLFW가 만든 OS 창과 Vulkan을 연결하는 추상 표면
- **`VkSwapchainKHR`**: 모니터 주사율에 맞춰 화면에 번갈아 표시할 **이미지 큐(Queue of Images)**

그리고 Vulkan은 `VkImage`를 셰이더나 렌더링 첨부물로 직접 사용하지 않고, 항상 **`VkImageView`**라는 "이미지 해석 창구"를 통해 접근합니다. 이번 장에서는 Surface의 기능을 질의해 최적의 포맷·프레젠트 모드·해상도를 선택하고, Swapchain과 Image View를 안전하게 생성·재생성하는 `Swapchain` 클래스를 구현하겠습니다.

---

## 4.1 `VkSurfaceKHR`와 Swapchain 지원 정보 질의

3장의 `VulkanContext::createSurface()`에서 `glfwCreateWindowSurface`로 이미 `VkSurfaceKHR`를 생성했습니다. 이제 스왑체인을 만들기 전에, 선택한 `VkPhysicalDevice`가 이 `VkSurfaceKHR`에서 어떤 설정을 지원하는지 **3가지 정보**를 조회해야 합니다.

1. **`VkSurfaceCapabilitiesKHR`**: 최소/최대 이미지 개수, 현재/최소/최대 창 해상도(`extent`)
2. **`std::vector<VkSurfaceFormatKHR>`**: 지원하는 픽셀 포맷과 색 공간(Color Space) 조합
3. **`std::vector<VkPresentModeKHR>`**: 화면 출력 동기화 방식(V-Sync, 트리플 버퍼링 등)

```cpp
struct SwapchainSupportDetails
{
    VkSurfaceCapabilitiesKHR capabilities{};
    std::vector<VkSurfaceFormatKHR> formats;
    std::vector<VkPresentModeKHR> presentModes;
};

SwapchainSupportDetails querySwapchainSupport(VkPhysicalDevice device, VkSurfaceKHR surface)
{
    SwapchainSupportDetails details;
    vkGetPhysicalDeviceSurfaceCapabilitiesKHR(device, surface, &details.capabilities);

    uint32_t formatCount = 0;
    vkGetPhysicalDeviceSurfaceFormatsKHR(device, surface, &formatCount, nullptr);
    if (formatCount != 0)
    {
        details.formats.resize(formatCount);
        vkGetPhysicalDeviceSurfaceFormatsKHR(device, surface, &formatCount, details.formats.data());
    }

    uint32_t presentModeCount = 0;
    vkGetPhysicalDeviceSurfacePresentModesKHR(device, surface, &presentModeCount, nullptr);
    if (presentModeCount != 0)
    {
        details.presentModes.resize(presentModeCount);
        vkGetPhysicalDeviceSurfacePresentModesKHR(device, surface, &presentModeCount, details.presentModes.data());
    }

    return details;
}
```

> **참고**: `details.formats`나 `details.presentModes`가 비어 있다면 해당 GPU는 현재 창에 화면을 출력할 수 없으므로 `VkPhysicalDevice` 선택 단계에서 제외해야 합니다.

---

## 4.2 최적의 Surface Format, Present Mode, Extent 선택

스왑체인의 품질과 부드러움은 아래 세 가지 선택 함수에 달려 있습니다.

### 1) Surface Format (픽셀 포맷과 색 공간)

가장 권장되는 표준 조합은 **`VK_FORMAT_B8G8R8A8_SRGB`**와 **`VK_COLOR_SPACE_SRGB_NONLINEAR_KHR`**입니다.

- **왜 `SRGB` 포맷을 쓸까?** 셰이더에서는 물리적으로 정확한 **선형(Linear) 색 공간**으로 조명 계산을 수행하고, 결과를 sRGB 스왑체인 이미지에 저장할 때 GPU 하드웨어가 자동으로 감마 인코딩을 적용해 주기 때문입니다. 반대로 `UNORM`을 쓰면 직접 감마 보정(`pow(color, 1.0/2.2)`)을 셰이더 끝에 넣어야 합니다.
- 만약 선호 포맷이 없다면 목록의 첫 번째(`availableFormats[0]`)를 폴백으로 사용합니다.

```cpp
VkSurfaceFormatKHR chooseSurfaceFormat(const std::vector<VkSurfaceFormatKHR>& availableFormats)
{
    for (const auto& format : availableFormats)
    {
        if (format.format == VK_FORMAT_B8G8R8A8_SRGB &&
            format.colorSpace == VK_COLOR_SPACE_SRGB_NONLINEAR_KHR)
        {
            return format;
        }
    }
    return availableFormats[0];
}
```

### 2) Present Mode (화면 출력 방식)

Vulkan의 대표적인 프레젠트 모드는 4가지입니다.

| 모드 | 동작 방식 | 화면 찢어짐(Tearing) | 지연(Latency) | 특징 |
| --- | --- | --- | --- | --- |
| `IMMEDIATE` | 준비 즉시 화면에 출력 | 발생 가능 | 매우 낮음 | 벤치마크·초저지연 |
| `FIFO` | 큐가 가득 차면 대기 (V-Sync) | 없음 | 보통 | **모든 Vulkan GPU가 필수 지원** |
| `FIFO_RELAXED` | 늦은 프레임만 즉시 출력 | 드물게 발생 | 보통 | 프레임 드랍 시 끊김 완화 |
| `MAILBOX` | 큐의 대기 이미지를 최신 프레임으로 교체 (트리플 버퍼링) | 없음 | 낮음 | 데스크톱 게임/렌더러 최선호 |

실무에서는 **`MAILBOX`를 최우선으로 선택**하고, 지원하지 않으면(또는 전력 절약이 중요한 노트북/모바일 환경이라면) 언제나 보장되는 **`FIFO`**로 폴백합니다.

```cpp
VkPresentModeKHR choosePresentMode(const std::vector<VkPresentModeKHR>& availableModes)
{
    for (VkPresentModeKHR mode : availableModes)
    {
        if (mode == VK_PRESENT_MODE_MAILBOX_KHR)
        {
            return mode;
        }
    }
    return VK_PRESENT_MODE_FIFO_KHR; // 스펙상 항상 지원됨
}
```

### 3) Swap Extent (실제 렌더링 픽셀 해상도)

고해상도 DPI 디스플레이(Windows 배율 125%/150%, macOS Retina 등)에서는 **논리적 창 크기(스크린 좌표)**와 **실제 프레임버퍼 픽셀 크기**가 다릅니다. 따라서 반드시 `glfwGetFramebufferSize`로 픽셀 크기를 가져온 뒤 `minImageExtent`~`maxImageExtent` 범위로 클램프(`std::clamp`)해야 합니다.

```cpp
VkExtent2D chooseSwapExtent(const VkSurfaceCapabilitiesKHR& capabilities, GLFWwindow* window)
{
    // currentExtent.width가 UINT32_MAX가 아니면 OS가 고정 크기를 강제하는 상태
    if (capabilities.currentExtent.width != std::numeric_limits<uint32_t>::max())
    {
        return capabilities.currentExtent;
    }

    int width = 0;
    int height = 0;
    glfwGetFramebufferSize(window, &width, &height);

    VkExtent2D actualExtent{
        static_cast<uint32_t>(width),
        static_cast<uint32_t>(height),
    };

    actualExtent.width = std::clamp(
        actualExtent.width,
        capabilities.minImageExtent.width,
        capabilities.maxImageExtent.width);
    actualExtent.height = std::clamp(
        actualExtent.height,
        capabilities.minImageExtent.height,
        capabilities.maxImageExtent.height);

    return actualExtent;
}
```

---

## 4.3 `VkSwapchainKHR`와 `VkImageView` 구현

### 이미지 개수 결정

`minImageCount`만 요청하면 드라이버 내부 작업이 끝날 때까지 다음 이미지를 기다려야 하는 병목이 생길 수 있습니다. 보통 **`minImageCount + 1`**을 요청하되, `maxImageCount > 0`인 경우(`0`은 상한 없음을 의미) `maxImageCount`를 넘지 않도록 제한합니다.

### `VkImageView`란 무엇인가?

`VkSwapchainKHR`를 생성하면 GPU 드라이버가 화면 출력용 `VkImage`들을 내부적으로 자동 생성합니다. 우리는 이 이미지를 직접 픽셀 배열로 다루지 않고, **`VkImageView`**를 통해 다음 정보를 Vulkan에 알려줍니다.

- 이미지 차원: `VK_IMAGE_VIEW_TYPE_2D`
- 픽셀 포맷: 스왑체인의 `imageFormat_`
- 접근할 영역(`subresourceRange`): 컬러 채널(`VK_IMAGE_ASPECT_COLOR_BIT`), 밉 레벨 0번부터 1개, 배열 레이어 0번부터 1개

### 전체 `Swapchain` 클래스 코드

```cpp
// src/core/Swapchain.hpp
#pragma once

#include "VulkanContext.hpp"

#include <GLFW/glfw3.h>
#include <vector>

class Swapchain
{
public:
    Swapchain(const VulkanContext& context, GLFWwindow* window);
    ~Swapchain();

    Swapchain(const Swapchain&) = delete;
    Swapchain& operator=(const Swapchain&) = delete;

    // 창 크기 변경 또는 VK_ERROR_OUT_OF_DATE_KHR 발생 시 호출
    void recreate(GLFWwindow* window);
    void cleanup();

    [[nodiscard]] VkSwapchainKHR handle() const noexcept { return swapchain_; }
    [[nodiscard]] VkFormat imageFormat() const noexcept { return imageFormat_; }
    [[nodiscard]] VkExtent2D extent() const noexcept { return extent_; }
    [[nodiscard]] const std::vector<VkImage>& images() const noexcept { return images_; }
    [[nodiscard]] const std::vector<VkImageView>& imageViews() const noexcept { return imageViews_; }

private:
    const VulkanContext& context_;
    VkSwapchainKHR swapchain_ = VK_NULL_HANDLE;
    VkFormat imageFormat_ = VK_FORMAT_UNDEFINED;
    VkExtent2D extent_{};

    std::vector<VkImage> images_;         // Swapchain이 소유 (직접 파괴 금지)
    std::vector<VkImageView> imageViews_; // 애플리케이션이 소유 (직접 파괴 필수)

    void createSwapchain(GLFWwindow* window, VkSwapchainKHR oldSwapchain = VK_NULL_HANDLE);
    void createImageViews();
};
```

```cpp
// src/core/Swapchain.cpp
#include "Swapchain.hpp"

#include <algorithm>
#include <cstdint>
#include <limits>
#include <stdexcept>

Swapchain::Swapchain(const VulkanContext& context, GLFWwindow* window)
    : context_(context)
{
    createSwapchain(window);
    createImageViews();
}

Swapchain::~Swapchain()
{
    cleanup();
}

void Swapchain::createSwapchain(GLFWwindow* window, VkSwapchainKHR oldSwapchain)
{
    SwapchainSupportDetails support =
        querySwapchainSupport(context_.physicalDevice(), context_.surface());

    if (support.formats.empty() || support.presentModes.empty())
    {
        throw std::runtime_error("Swapchain 지원 포맷 또는 프레젠트 모드가 비어 있습니다.");
    }

    VkSurfaceFormatKHR surfaceFormat = chooseSurfaceFormat(support.formats);
    VkPresentModeKHR presentMode = choosePresentMode(support.presentModes);
    VkExtent2D extent = chooseSwapExtent(support.capabilities, window);

    uint32_t imageCount = support.capabilities.minImageCount + 1;
    if (support.capabilities.maxImageCount > 0 &&
        imageCount > support.capabilities.maxImageCount)
    {
        imageCount = support.capabilities.maxImageCount;
    }

    VkSwapchainCreateInfoKHR createInfo{};
    createInfo.sType = VK_STRUCTURE_TYPE_SWAPCHAIN_CREATE_INFO_KHR;
    createInfo.surface = context_.surface();
    createInfo.minImageCount = imageCount;
    createInfo.imageFormat = surfaceFormat.format;
    createInfo.imageColorSpace = surfaceFormat.colorSpace;
    createInfo.imageExtent = extent;
    createInfo.imageArrayLayers = 1;
    // 컬러 첨부물로 직접 렌더링 (컴퓨트 셰이더에서 복사할 경우 TRANSFER_DST_BIT 추가)
    createInfo.imageUsage = VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT;

    const auto indices = context_.queueFamilies();
    uint32_t queueFamilyIndices[] = {
        indices.graphicsFamily.value(),
        indices.presentFamily.value(),
    };

    if (indices.graphicsFamily != indices.presentFamily)
    {
        // 그래픽스 큐와 프레젠트 큐가 서로 다른 패밀리인 경우
        createInfo.imageSharingMode = VK_SHARING_MODE_CONCURRENT;
        createInfo.queueFamilyIndexCount = 2;
        createInfo.pQueueFamilyIndices = queueFamilyIndices;
    }
    else
    {
        // 대부분의 데스크톱 GPU는 같은 패밀리 → 최고 성능인 EXCLUSIVE 사용
        createInfo.imageSharingMode = VK_SHARING_MODE_EXCLUSIVE;
    }

    createInfo.preTransform = support.capabilities.currentTransform;
    createInfo.compositeAlpha = VK_COMPOSITE_ALPHA_OPAQUE_BIT_KHR;
    createInfo.presentMode = presentMode;
    createInfo.clipped = VK_TRUE; // 다른 창에 가려진 픽셀의 렌더링 생략 허용
    createInfo.oldSwapchain = oldSwapchain;

    VkSwapchainKHR newSwapchain = VK_NULL_HANDLE;
    if (vkCreateSwapchainKHR(context_.device(), &createInfo, nullptr, &newSwapchain) != VK_SUCCESS)
    {
        throw std::runtime_error("VkSwapchainKHR 생성에 실패했습니다.");
    }

    swapchain_ = newSwapchain;
    imageFormat_ = surfaceFormat.format;
    extent_ = extent;

    // 스왑체인 내부 이미지 핸들 획득 (드라이버가 실제 개수 결정)
    uint32_t actualImageCount = 0;
    vkGetSwapchainImagesKHR(context_.device(), swapchain_, &actualImageCount, nullptr);
    images_.resize(actualImageCount);
    vkGetSwapchainImagesKHR(context_.device(), swapchain_, &actualImageCount, images_.data());
}

void Swapchain::createImageViews()
{
    imageViews_.resize(images_.size(), VK_NULL_HANDLE);

    for (size_t i = 0; i < images_.size(); ++i)
    {
        VkImageViewCreateInfo viewInfo{};
        viewInfo.sType = VK_STRUCTURE_TYPE_IMAGE_VIEW_CREATE_INFO;
        viewInfo.image = images_[i];
        viewInfo.viewType = VK_IMAGE_VIEW_TYPE_2D;
        viewInfo.format = imageFormat_;
        viewInfo.components = {
            VK_COMPONENT_SWIZZLE_IDENTITY,
            VK_COMPONENT_SWIZZLE_IDENTITY,
            VK_COMPONENT_SWIZZLE_IDENTITY,
            VK_COMPONENT_SWIZZLE_IDENTITY,
        };
        viewInfo.subresourceRange.aspectMask = VK_IMAGE_ASPECT_COLOR_BIT;
        viewInfo.subresourceRange.baseMipLevel = 0;
        viewInfo.subresourceRange.levelCount = 1;
        viewInfo.subresourceRange.baseArrayLayer = 0;
        viewInfo.subresourceRange.layerCount = 1;

        if (vkCreateImageView(context_.device(), &viewInfo, nullptr, &imageViews_[i]) != VK_SUCCESS)
        {
            throw std::runtime_error("VkImageView 생성에 실패했습니다.");
        }
    }
}

void Swapchain::recreate(GLFWwindow* window)
{
    // 창이 최소화되어 프레임버퍼 크기가 (0, 0)인 동안은 대기
    int width = 0;
    int height = 0;
    glfwGetFramebufferSize(window, &width, &height);
    while (width == 0 || height == 0)
    {
        glfwGetFramebufferSize(window, &width, &height);
        glfwWaitEvents();
    }

    // 진행 중인 GPU 작업이 끝날 때까지 대기
    vkDeviceWaitIdle(context_.device());

    VkSwapchainKHR oldSwapchain = swapchain_;
    for (VkImageView view : imageViews_)
    {
        vkDestroyImageView(context_.device(), view, nullptr);
    }
    imageViews_.clear();

    createSwapchain(window, oldSwapchain);

    if (oldSwapchain != VK_NULL_HANDLE)
    {
        vkDestroySwapchainKHR(context_.device(), oldSwapchain, nullptr);
    }

    createImageViews();
}

void Swapchain::cleanup()
{
    VkDevice device = context_.device();
    for (VkImageView view : imageViews_)
    {
        vkDestroyImageView(device, view, nullptr);
    }
    imageViews_.clear();
    images_.clear(); // VkImage 자체는 vkDestroySwapchainKHR가 해제함

    if (swapchain_ != VK_NULL_HANDLE)
    {
        vkDestroySwapchainKHR(device, swapchain_, nullptr);
        swapchain_ = VK_NULL_HANDLE;
    }
}
```

> **주의**: `images_` 벡터에 담긴 `VkImage` 핸들은 **Swapchain이 소유**합니다. 직접 `vkDestroyImage`를 호출하면 즉시 검증 레이어 오류와 크래시가 발생합니다. 반대로 **`imageViews_`는 우리가 직접 만들었으므로 반드시 `vkDestroyImageView`로 파괴해야 합니다.**

---

## 4.4 Swapchain 재생성 전략과 `oldSwapchain`

실제 애플리케이션에서는 창 크기가 수시로 바뀌거나, 모니터를 옮기거나, 전체 화면을 전환합니다. 이때 기존 Swapchain은 더 이상 유효하지 않으며 `vkAcquireNextImageKHR` 또는 `vkQueuePresentKHR` 호출이 다음 값을 반환합니다.

- **`VK_ERROR_OUT_OF_DATE_KHR`**: 스왑체인이 현재 창 표면과 호환되지 않음 → **즉시 재생성 필수**
- **`VK_SUBOPTIMAL_KHR`**: 아직 출력은 가능하지만 창 크기/변환 등이 정확히 맞지 않음 → 프레임 종료 후 재생성 권장

위 `recreate()` 코드의 핵심 전략을 정리하면 다음과 같습니다.

1. **최소화 대응**: 창이 최소화되면 프레임버퍼 크기가 `(0, 0)`이 됩니다. 크기 0짜리 스왑체인은 만들 수 없으므로 `glfwWaitEvents()`로 크기가 다시 양수가 될 때까지 CPU를 쉬며 대기합니다.
2. **`vkDeviceWaitIdle`**: 기존 이미지 뷰와 스왑체인을 파괴하기 전에 GPU가 해당 이미지를 더 이상 참조하지 않도록 보장합니다.
3. **`oldSwapchain` 전달**: 새 `VkSwapchainKHR`를 만들 때 `createInfo.oldSwapchain = oldSwapchain;`을 넘기면 드라이버가 내부 메모리를 효율적으로 재활용하거나 부드럽게 전환할 수 있습니다.
4. **이전 `VkSwapchainKHR` 파괴**: 새 스왑체인이 성공적으로 만들어진 직후 `oldSwapchain`을 파괴해야 누수가 없습니다.

> **참고**: Vulkan 1.3 **Dynamic Rendering**을 사용하면 `VkFramebuffer`가 전혀 없기 때문에, 창 크기가 바뀌어도 **스왑체인과 이미지 뷰(그리고 깊이 버퍼 사용 시 깊이 이미지)만 재생성**하면 끝납니다. 레거시 Vulkan 1.0처럼 프레임버퍼 배열을 매번 다시 만들 필요가 없어 코드가 훨씬 간결해집니다.

---

## 4.5 1부 통합 테스트: `main.cpp`에 연결하기

지금까지 만든 `VulkanContext`(3장)와 `Swapchain`(4장)을 `src/main.cpp`에서 함께 생성하고, 창 크기를 바꿀 때마다 검증 레이어 오류 없이 스왑체인이 깔끔하게 재생성되는지 확인해 봅시다.

```cpp
// src/main.cpp (1부 통합 확인용 핵심 부분)
#include "core/VulkanContext.hpp"
#include "core/Swapchain.hpp"

#include <GLFW/glfw3.h>
#include <iostream>
#include <memory>

int main()
{
    glfwInit();
    glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);
    glfwWindowHint(GLFW_RESIZABLE, GLFW_TRUE);

    GLFWwindow* window = glfwCreateWindow(1280, 720, "Vulkan 1.3 - Part 1 Complete", nullptr, nullptr);
    bool framebufferResized = false;
    glfwSetWindowUserPointer(window, &framebufferResized);
    glfwSetFramebufferSizeCallback(window, [](GLFWwindow* win, int /*w*/, int /*h*/) {
        auto* flag = static_cast<bool*>(glfwGetWindowUserPointer(win));
        *flag = true;
    });

    {
        VulkanContext context;
        context.init(window);

        Swapchain swapchain(context, window);
        std::cout << "Swapchain 생성 완료: "
                  << swapchain.extent().width << "x" << swapchain.extent().height
                  << " (이미지 " << swapchain.images().size() << "장)\n";

        while (!glfwWindowShouldClose(window))
        {
            glfwPollEvents();
            if (framebufferResized)
            {
                framebufferResized = false;
                swapchain.recreate(window);
                std::cout << "Swapchain 재생성: "
                          << swapchain.extent().width << "x" << swapchain.extent().height << '\n';
            }
        }

        vkDeviceWaitIdle(context.device());
    } // 스코프 종료 시 역순 파괴: Swapchain → VulkanContext

    glfwDestroyWindow(window);
    glfwTerminate();
    return 0;
}
```

중괄호 `{}` 스코프 덕분에 `Swapchain` 소멸자가 먼저 호출된 뒤 `VulkanContext` 소멸자가 호출됩니다. 프로그램을 실행해 창 크기를 이리저리 조절하거나 최소화했다가 복원해도 검증 레이어 경고/오류가 **0개**라면 1부를 완벽하게 통과하신 것입니다!

---

## 요약

- **`VkSurfaceKHR`**는 OS 창과 Vulkan을 잇는 추상 표면이며, 스왑체인 생성 전에 Capabilities, Surface Formats, Present Modes를 모두 질의해야 합니다.
- 표면 포맷은 하드웨어 감마 인코딩이 자동 적용되는 **`VK_FORMAT_B8G8R8A8_SRGB` + `VK_COLOR_SPACE_SRGB_NONLINEAR_KHR`**를, 프레젠트 모드는 **`MAILBOX`(폴백 `FIFO`)**를 우선 선택합니다.
- 고해상도 DPI 디스플레이에서는 `glfwGetFramebufferSize`로 **실제 픽셀 해상도**를 얻고 `minImageExtent`~`maxImageExtent` 범위로 클램프합니다.
- **`VkImage`**는 스왑체인이 소유하므로 직접 파괴하지 않으며, 애플리케이션이 생성한 **`VkImageView`**만 `vkDestroyImageView`로 파괴합니다.
- 창 크기 변경 시에는 최소화 `(0, 0)` 대기 → `vkDeviceWaitIdle` → 기존 뷰 파괴 → **`oldSwapchain` 전달 후 새 스왑체인 생성** → 이전 스왑체인 파괴 → 새 뷰 생성 순서로 안전하게 재생성합니다.

---

## 연습문제

1. `chooseSurfaceFormat`과 `choosePresentMode`에서 실제로 어떤 포맷과 프레젠트 모드가 선택되었는지 콘솔에 출력하고, 자신의 GPU가 `MAILBOX` 모드를 지원하는지 확인해 보세요.
2. `VK_SHARING_MODE_EXCLUSIVE`와 `VK_SHARING_MODE_CONCURRENT`의 성능 차이와, 어떤 하드웨어/큐 구성에서 `CONCURRENT`가 필요한지 설명해 보세요.
3. 창을 최소화했다가 복원했을 때 `recreate()` 내부의 `while (width == 0 || height == 0)` 대기 루프를 제거하면 어떤 검증 레이어 오류가 발생하는지 실험해 보세요.
4. `VK_FORMAT_B8G8R8A8_SRGB` 대신 `VK_FORMAT_B8G8R8A8_UNORM`을 사용할 경우, 셰이더에서 색상을 출력할 때 어떤 추가 처리를 해야 올바른 밝기로 보이는지 조사해 보세요.
5. `Swapchain::recreate()`가 `vkCreateSwapchainKHR` 실패 시에도 기존 상태가 안전하도록 예외 안전성(Exception Safety)을 개선하는 방법을 생각해 보세요.

---

📖 [◀ 이전: 3장. Instance, Physical Device, Logical Device와 Queue](ch03-InstanceDevice와Queue.md) | [목차](00-목차.md) | [다음: 5장. SPIR-V 셰이더와 파이프라인 레이아웃 ▶](ch05-SPIRV셰이더와파이프라인레이아웃.md)
