# 3장. Instance, Physical Device, Logical Device와 Queue

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 창(Vulkan SDK/GLFW)](ch02-개발환경설정과첫창.md) | [목차](00-목차.md) | [다음: 4장. Surface, Swapchain과 Image View ▶](ch04-SurfaceSwapchain과ImageView.md)

---

Vulkan에는 OpenGL처럼 전역적으로 하나만 존재하는 숨겨진 컨텍스트가 없습니다. 애플리케이션이 Vulkan 드라이버와 대화하고 실제 GPU에 명령을 보내려면 먼저 **객체 계층**을 하나씩 명시적으로 생성해야 합니다.

이번 장에서는 다음 순서로 Vulkan 1.3의 핵심 초기화 파이프라인을 C++20 코드로 구축합니다.

1. **`VkInstance`**: 애플리케이션과 Vulkan 로더를 연결하고 확장·검증 레이어를 활성화
2. **`VkDebugUtilsMessengerEXT`**: 검증 레이어의 경고/오류 메시지를 받는 콜백 연결
3. **`VkPhysicalDevice`**: 시스템에 장착된 GPU 목록을 열거하고 최적의 GPU를 점수화해 선택
4. **Queue Family 탐색**: 그래픽스(Graphics)·전송(Transfer)·컴퓨트(Compute) 작업을 처리할 큐 패밀리 확인
5. **`VkDevice`와 `VkQueue`**: Vulkan 1.3 핵심 기능(`Dynamic Rendering`, `Synchronization2`, `Buffer Device Address`)을 켠 논리 장치와 명령 제출용 큐 생성

아래 다이어그램은 3장과 4장에 걸쳐 완성하는 전체 초기화 객체 계층을 한눈에 보여줍니다.

![Vulkan 1.3 초기화 객체 계층](images/ch03-vulkan-init.svg)

그림에서 보듯이 `VkInstance`에서 `VkPhysicalDevice`를 고르고, Vulkan 1.3 핵심 기능을 `pNext` 체인으로 활성화해 `VkDevice`와 `VkQueue`를 생성한 뒤, 다음 장(4장)에서 화면 출력용 `VkSwapchainKHR`와 `VkImageView`로 이어집니다.

---

## 3.1 `VkInstance`: 애플리케이션과 Vulkan 로더 연결

`VkInstance`는 Vulkan 애플리케이션의 최상위 핸들입니다. 어떤 API 버전(`VK_API_VERSION_1_3`)을 사용할지, 어떤 **인스턴스 확장**(예: GLFW 표면 확장, 디버그 유틸리티 확장)과 **레이어**(예: `VK_LAYER_KHRONOS_validation`)를 켤지를 여기서 결정합니다.

### 인스턴스 확장과 검증 레이어 준비

Debug 빌드에서는 `VK_LAYER_KHRONOS_validation`과 `VK_EXT_debug_utils` 확장을 추가로 활성화합니다. 이때 **인스턴스 생성과 파괴 자체의 오류**도 놓치지 않으려면 `VkDebugUtilsMessengerCreateInfoEXT`를 `VkInstanceCreateInfo::pNext`에 연결해 두는 것이 모범 사례입니다.

```cpp
// src/core/VulkanContext.hpp
#pragma once

#define GLFW_INCLUDE_VULKAN
#include <GLFW/glfw3.h>

#include <cstdint>
#include <optional>
#include <vector>

struct QueueFamilyIndices
{
    std::optional<uint32_t> graphicsFamily;
    std::optional<uint32_t> presentFamily;
    std::optional<uint32_t> transferFamily;

    [[nodiscard]] bool isComplete(bool requirePresent = false) const noexcept
    {
        if (!graphicsFamily.has_value())
        {
            return false;
        }
        return requirePresent ? presentFamily.has_value() : true;
    }
};

class VulkanContext
{
public:
    VulkanContext() = default;
    ~VulkanContext();

    VulkanContext(const VulkanContext&) = delete;
    VulkanContext& operator=(const VulkanContext&) = delete;

    // 3장에서는 surface 없이도 초기화 가능하고, 4장에서 surface를 생성해 연동합니다.
    void init(GLFWwindow* window);
    void cleanup();

    [[nodiscard]] VkInstance instance() const noexcept { return instance_; }
    [[nodiscard]] VkSurfaceKHR surface() const noexcept { return surface_; }
    [[nodiscard]] VkPhysicalDevice physicalDevice() const noexcept { return physicalDevice_; }
    [[nodiscard]] VkDevice device() const noexcept { return device_; }
    [[nodiscard]] VkQueue graphicsQueue() const noexcept { return graphicsQueue_; }
    [[nodiscard]] VkQueue presentQueue() const noexcept { return presentQueue_; }
    [[nodiscard]] QueueFamilyIndices queueFamilies() const noexcept { return queueFamilies_; }

private:
    VkInstance instance_ = VK_NULL_HANDLE;
    VkDebugUtilsMessengerEXT debugMessenger_ = VK_NULL_HANDLE;
    VkSurfaceKHR surface_ = VK_NULL_HANDLE;
    VkPhysicalDevice physicalDevice_ = VK_NULL_HANDLE;
    VkDevice device_ = VK_NULL_HANDLE;

    VkQueue graphicsQueue_ = VK_NULL_HANDLE;
    VkQueue presentQueue_ = VK_NULL_HANDLE;
    QueueFamilyIndices queueFamilies_{};

    void createInstance();
    void setupDebugMessenger();
    void createSurface(GLFWwindow* window);
    void pickPhysicalDevice();
    void createLogicalDevice();

    [[nodiscard]] bool checkValidationLayerSupport() const;
    [[nodiscard]] std::vector<const char*> getRequiredExtensions() const;
    [[nodiscard]] int rateDeviceSuitability(VkPhysicalDevice device) const;
    [[nodiscard]] QueueFamilyIndices findQueueFamilies(VkPhysicalDevice device) const;
    [[nodiscard]] bool checkDeviceExtensionSupport(VkPhysicalDevice device) const;
    [[nodiscard]] bool checkVulkan13Features(VkPhysicalDevice device) const;
};
```

---

## 3.2 `VK_EXT_debug_utils` 디버그 메신저 연결

`vkCreateDebugUtilsMessengerEXT`와 `vkDestroyDebugUtilsMessengerEXT`는 확장 함수이므로 기본 로더에서 바로 링크되지 않습니다. `vkGetInstanceProcAddr`로 함수 포인터를 직접 조회해 호출해야 합니다.

```cpp
// src/core/VulkanContext.cpp (일부)
#include "VulkanContext.hpp"

#include <cstring>
#include <iostream>
#include <set>
#include <stdexcept>
#include <string>

namespace
{
#ifdef VK_ENABLE_VALIDATION
constexpr bool kEnableValidationLayers = true;
#else
constexpr bool kEnableValidationLayers = false;
#endif

constexpr const char* kValidationLayerName = "VK_LAYER_KHRONOS_validation";

const std::vector<const char*> kRequiredDeviceExtensions = {
    VK_KHR_SWAPCHAIN_EXTENSION_NAME,
};

VKAPI_ATTR VkBool32 VKAPI_CALL debugCallback(
    VkDebugUtilsMessageSeverityFlagBitsEXT severity,
    VkDebugUtilsMessageTypeFlagsEXT /*type*/,
    const VkDebugUtilsMessengerCallbackDataEXT* callbackData,
    void* /*userData*/)
{
    const char* prefix = "[INFO]";
    if (severity & VK_DEBUG_UTILS_MESSAGE_SEVERITY_ERROR_BIT_EXT)
    {
        prefix = "[ERROR]";
    }
    else if (severity & VK_DEBUG_UTILS_MESSAGE_SEVERITY_WARNING_BIT_EXT)
    {
        prefix = "[WARN]";
    }

    std::cerr << prefix << " [Validation] " << callbackData->pMessage << "\n\n";
    return VK_FALSE; // VK_TRUE를 반환하면 해당 호출이 VK_ERROR_VALIDATION_FAILED_EXT로 중단됨
}

void populateDebugMessengerCreateInfo(VkDebugUtilsMessengerCreateInfoEXT& createInfo)
{
    createInfo = {};
    createInfo.sType = VK_STRUCTURE_TYPE_DEBUG_UTILS_MESSENGER_CREATE_INFO_EXT;
    createInfo.messageSeverity =
        VK_DEBUG_UTILS_MESSAGE_SEVERITY_WARNING_BIT_EXT |
        VK_DEBUG_UTILS_MESSAGE_SEVERITY_ERROR_BIT_EXT;
    createInfo.messageType =
        VK_DEBUG_UTILS_MESSAGE_TYPE_GENERAL_BIT_EXT |
        VK_DEBUG_UTILS_MESSAGE_TYPE_VALIDATION_BIT_EXT |
        VK_DEBUG_UTILS_MESSAGE_TYPE_PERFORMANCE_BIT_EXT;
    createInfo.pfnUserCallback = debugCallback;
}

VkResult createDebugUtilsMessengerEXT(
    VkInstance instance,
    const VkDebugUtilsMessengerCreateInfoEXT* createInfo,
    const VkAllocationCallbacks* allocator,
    VkDebugUtilsMessengerEXT* debugMessenger)
{
    auto func = reinterpret_cast<PFN_vkCreateDebugUtilsMessengerEXT>(
        vkGetInstanceProcAddr(instance, "vkCreateDebugUtilsMessengerEXT"));
    if (func != nullptr)
    {
        return func(instance, createInfo, allocator, debugMessenger);
    }
    return VK_ERROR_EXTENSION_NOT_PRESENT;
}

void destroyDebugUtilsMessengerEXT(
    VkInstance instance,
    VkDebugUtilsMessengerEXT debugMessenger,
    const VkAllocationCallbacks* allocator)
{
    auto func = reinterpret_cast<PFN_vkDestroyDebugUtilsMessengerEXT>(
        vkGetInstanceProcAddr(instance, "vkDestroyDebugUtilsMessengerEXT"));
    if (func != nullptr)
    {
        func(instance, debugMessenger, allocator);
    }
}
} // namespace
```

> **참고**: `VK_DEBUG_UTILS_MESSAGE_SEVERITY_VERBOSE_BIT_EXT`나 `INFO_BIT_EXT`까지 켜면 로더 초기화 로그가 수십 줄씩 쏟아질 수 있으므로, 평소에는 `WARNING`과 `ERROR`만 활성화하고 문제 추적 시에만 `VERBOSE`를 켜는 것이 좋습니다.

### `createInstance()` 구현

```cpp
bool VulkanContext::checkValidationLayerSupport() const
{
    uint32_t layerCount = 0;
    vkEnumerateInstanceLayerProperties(&layerCount, nullptr);
    std::vector<VkLayerProperties> availableLayers(layerCount);
    vkEnumerateInstanceLayerProperties(&layerCount, availableLayers.data());

    for (const auto& layer : availableLayers)
    {
        if (std::strcmp(layer.layerName, kValidationLayerName) == 0)
        {
            return true;
        }
    }
    return false;
}

std::vector<const char*> VulkanContext::getRequiredExtensions() const
{
    uint32_t glfwExtensionCount = 0;
    const char** glfwExtensions = glfwGetRequiredInstanceExtensions(&glfwExtensionCount);

    std::vector<const char*> extensions(glfwExtensions, glfwExtensions + glfwExtensionCount);
    if (kEnableValidationLayers)
    {
        extensions.push_back(VK_EXT_DEBUG_UTILS_EXTENSION_NAME);
    }
    return extensions;
}

void VulkanContext::createInstance()
{
    if (kEnableValidationLayers && !checkValidationLayerSupport())
    {
        throw std::runtime_error("요청한 검증 레이어(VK_LAYER_KHRONOS_validation)를 찾을 수 없습니다.");
    }

    VkApplicationInfo appInfo{};
    appInfo.sType = VK_STRUCTURE_TYPE_APPLICATION_INFO;
    appInfo.pApplicationName = "Vulkan 1.3 Renderer";
    appInfo.applicationVersion = VK_MAKE_API_VERSION(0, 1, 0, 0);
    appInfo.pEngineName = "CustomEngine";
    appInfo.engineVersion = VK_MAKE_API_VERSION(0, 1, 0, 0);
    appInfo.apiVersion = VK_API_VERSION_1_3;

    auto extensions = getRequiredExtensions();
    std::vector<const char*> layers;
    if (kEnableValidationLayers)
    {
        layers.push_back(kValidationLayerName);
    }

    VkInstanceCreateInfo createInfo{};
    createInfo.sType = VK_STRUCTURE_TYPE_INSTANCE_CREATE_INFO;
    createInfo.pApplicationInfo = &appInfo;
    createInfo.enabledExtensionCount = static_cast<uint32_t>(extensions.size());
    createInfo.ppEnabledExtensionNames = extensions.data();
    createInfo.enabledLayerCount = static_cast<uint32_t>(layers.size());
    createInfo.ppEnabledLayerNames = layers.data();

    VkDebugUtilsMessengerCreateInfoEXT debugCreateInfo{};
    if (kEnableValidationLayers)
    {
        populateDebugMessengerCreateInfo(debugCreateInfo);
        createInfo.pNext = &debugCreateInfo;
    }

    if (vkCreateInstance(&createInfo, nullptr, &instance_) != VK_SUCCESS)
    {
        throw std::runtime_error("VkInstance 생성에 실패했습니다.");
    }
}

void VulkanContext::setupDebugMessenger()
{
    if (!kEnableValidationLayers)
    {
        return;
    }

    VkDebugUtilsMessengerCreateInfoEXT createInfo{};
    populateDebugMessengerCreateInfo(createInfo);

    if (createDebugUtilsMessengerEXT(instance_, &createInfo, nullptr, &debugMessenger_) != VK_SUCCESS)
    {
        throw std::runtime_error("Debug Utils Messenger 설정에 실패했습니다.");
    }
}
```

> **macOS (MoltenVK) 참고**: macOS에서 MoltenVK를 사용할 때는 `VK_KHR_PORTABILITY_ENUMERATION_EXTENSION_NAME` 확장을 추가하고 `createInfo.flags |= VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR`를 설정해야 `VK_ERROR_INCOMPATIBLE_DRIVER`를 피할 수 있습니다.

---

## 3.3 `VkPhysicalDevice` 선택과 GPU 점수화

노트북이나 워크스테이션에는 종종 **내장 GPU(Integrated GPU)**와 **외장 GPU(Discrete GPU)**가 함께 존재합니다. 무조건 첫 번째 GPU(`devices[0]`)를 선택하면 고성능 외장 GPU를 두고 느린 내장 GPU에서 렌더링하는 실수를 저지를 수 있습니다.

따라서 다음 **필수 조건**을 먼저 검증한 뒤, **적합도 점수(score)**가 가장 높은 GPU를 고르는 방식이 정석입니다.

- **필수 조건**:
  1. `properties.apiVersion >= VK_API_VERSION_1_3`
  2. 그래픽스 큐 패밀리와 프레젠트 큐 패밀리가 존재
  3. 필수 장치 확장(`VK_KHR_swapchain`) 지원
  4. Vulkan 1.3 핵심 기능(`dynamicRendering`, `synchronization2`) 지원
- **가산점 예시**:
  - 외장 GPU(`VK_PHYSICAL_DEVICE_TYPE_DISCRETE_GPU`): `+1000`
  - 최대 2D 이미지 크기(`limits.maxImageDimension2D`): 해상도 상한 반영
  - Buffer Device Address 지원(`bufferDeviceAddress`): `+100`

### Queue Family(큐 패밀리) 이해하기

GPU 내부에는 서로 다른 종류의 명령을 처리하는 하드웨어 실행 엔진(큐 패밀리)들이 있습니다.

| 플래그 | 역할 |
| --- | --- |
| `VK_QUEUE_GRAPHICS_BIT` | 정점/프래그먼트 렌더링(드로우 콜) 처리 |
| `VK_QUEUE_COMPUTE_BIT` | 컴퓨트 셰이더(`vkCmdDispatch`) 처리 |
| `VK_QUEUE_TRANSFER_BIT` | 버퍼·이미지 복사 등 전송 명령 전용 처리 |

그래픽스 큐는 스펙상 항상 전송(Transfer) 기능도 포함합니다. 다만 대형 GPU는 **전용 전송 큐(Transfer-only Queue)**를 별도로 제공해 렌더링과 백그라운드 리소스 업로드를 병렬로 수행할 수 있습니다.

```cpp
QueueFamilyIndices VulkanContext::findQueueFamilies(VkPhysicalDevice device) const
{
    QueueFamilyIndices indices;

    uint32_t queueFamilyCount = 0;
    vkGetPhysicalDeviceQueueFamilyProperties(device, &queueFamilyCount, nullptr);
    std::vector<VkQueueFamilyProperties> queueFamilies(queueFamilyCount);
    vkGetPhysicalDeviceQueueFamilyProperties(device, &queueFamilyCount, queueFamilies.data());

    for (uint32_t i = 0; i < queueFamilyCount; ++i)
    {
        const auto& family = queueFamilies[i];
        if (family.queueCount == 0)
        {
            continue;
        }

        if ((family.queueFlags & VK_QUEUE_GRAPHICS_BIT) && !indices.graphicsFamily.has_value())
        {
            indices.graphicsFamily = i;
        }

        // 그래픽스 기능이 없는 전용 전송 큐가 있으면 우선 선택
        if ((family.queueFlags & VK_QUEUE_TRANSFER_BIT) &&
            !(family.queueFlags & VK_QUEUE_GRAPHICS_BIT) &&
            !indices.transferFamily.has_value())
        {
            indices.transferFamily = i;
        }

        // surface가 생성되어 있다면 프레젠트(화면 출력) 지원 여부 검사
        if (surface_ != VK_NULL_HANDLE)
        {
            VkBool32 presentSupport = VK_FALSE;
            vkGetPhysicalDeviceSurfaceSupportKHR(device, i, surface_, &presentSupport);
            if (presentSupport == VK_TRUE && !indices.presentFamily.has_value())
            {
                indices.presentFamily = i;
            }
        }
    }

    if (!indices.transferFamily.has_value())
    {
        indices.transferFamily = indices.graphicsFamily;
    }

    return indices;
}

bool VulkanContext::checkDeviceExtensionSupport(VkPhysicalDevice device) const
{
    uint32_t extCount = 0;
    vkEnumerateDeviceExtensionProperties(device, nullptr, &extCount, nullptr);
    std::vector<VkExtensionProperties> available(extCount);
    vkEnumerateDeviceExtensionProperties(device, nullptr, &extCount, available.data());

    std::set<std::string> required(kRequiredDeviceExtensions.begin(), kRequiredDeviceExtensions.end());
    for (const auto& ext : available)
    {
        required.erase(ext.extensionName);
    }
    return required.empty();
}

bool VulkanContext::checkVulkan13Features(VkPhysicalDevice device) const
{
    VkPhysicalDeviceVulkan13Features vk13Features{};
    vk13Features.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_VULKAN_1_3_FEATURES;

    VkPhysicalDeviceFeatures2 features2{};
    features2.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_FEATURES_2;
    features2.pNext = &vk13Features;

    vkGetPhysicalDeviceFeatures2(device, &features2);

    return vk13Features.dynamicRendering == VK_TRUE &&
           vk13Features.synchronization2 == VK_TRUE;
}

int VulkanContext::rateDeviceSuitability(VkPhysicalDevice device) const
{
    VkPhysicalDeviceProperties props{};
    vkGetPhysicalDeviceProperties(device, &props);

    if (props.apiVersion < VK_API_VERSION_1_3)
    {
        return -1;
    }
    if (!checkDeviceExtensionSupport(device) || !checkVulkan13Features(device))
    {
        return -1;
    }

    QueueFamilyIndices indices = findQueueFamilies(device);
    if (!indices.isComplete(surface_ != VK_NULL_HANDLE))
    {
        return -1;
    }

    int score = 0;
    if (props.deviceType == VK_PHYSICAL_DEVICE_TYPE_DISCRETE_GPU)
    {
        score += 1000;
    }
    score += static_cast<int>(props.limits.maxImageDimension2D / 1024);

    return score;
}

void VulkanContext::pickPhysicalDevice()
{
    uint32_t deviceCount = 0;
    vkEnumeratePhysicalDevices(instance_, &deviceCount, nullptr);
    if (deviceCount == 0)
    {
        throw std::runtime_error("Vulkan을 지원하는 GPU를 찾을 수 없습니다.");
    }

    std::vector<VkPhysicalDevice> devices(deviceCount);
    vkEnumeratePhysicalDevices(instance_, &deviceCount, devices.data());

    int bestScore = -1;
    VkPhysicalDevice bestDevice = VK_NULL_HANDLE;

    for (VkPhysicalDevice dev : devices)
    {
        int score = rateDeviceSuitability(dev);
        if (score > bestScore)
        {
            bestScore = score;
            bestDevice = dev;
        }
    }

    if (bestDevice == VK_NULL_HANDLE)
    {
        throw std::runtime_error("Vulkan 1.3 필수 기능을 지원하는 GPU가 없습니다.");
    }

    physicalDevice_ = bestDevice;
    queueFamilies_ = findQueueFamilies(physicalDevice_);

    VkPhysicalDeviceProperties props{};
    vkGetPhysicalDeviceProperties(physicalDevice_, &props);
    std::cout << "선택된 GPU: " << props.deviceName
              << " (점수: " << bestScore << ")\n";
}
```

---

## 3.4 `VkDevice`와 `VkQueue` 생성 (Vulkan 1.3 핵심 기능 활성화)

물리 장치(`VkPhysicalDevice`)가 "어떤 GPU를 쓸 것인가"를 나타낸다면, 논리 장치(`VkDevice`)는 **우리 애플리케이션이 실제로 사용할 기능·확장·큐를 활성화한 제어 핸들**입니다.

Vulkan 1.3에서는 **`pNext` 체인**을 통해 `VkPhysicalDeviceVulkan12Features`와 `VkPhysicalDeviceVulkan13Features`를 연결하여 다음 핵심 기능들을 한 번에 켭니다.

- **`dynamicRendering`** (1.3): `VkRenderPass` 없이 `vkCmdBeginRendering`으로 즉시 렌더링
- **`synchronization2`** (1.3): 64비트 스테이지/액세스 마스크의 `vkCmdPipelineBarrier2`, `vkQueueSubmit2`
- **`bufferDeviceAddress`** (1.2): 셰이더에서 GPU 버퍼 주소를 포인터처럼 직접 접근할 수 있는 기반 (Bindless·레이 트레이싱 등에서 필수)

```cpp
void VulkanContext::createLogicalDevice()
{
    std::set<uint32_t> uniqueQueueFamilies = {
        queueFamilies_.graphicsFamily.value(),
    };
    if (queueFamilies_.presentFamily.has_value())
    {
        uniqueQueueFamilies.insert(queueFamilies_.presentFamily.value());
    }

    constexpr float kQueuePriority = 1.0f;
    std::vector<VkDeviceQueueCreateInfo> queueCreateInfos;
    queueCreateInfos.reserve(uniqueQueueFamilies.size());

    for (uint32_t familyIndex : uniqueQueueFamilies)
    {
        VkDeviceQueueCreateInfo queueInfo{};
        queueInfo.sType = VK_STRUCTURE_TYPE_DEVICE_QUEUE_CREATE_INFO;
        queueInfo.queueFamilyIndex = familyIndex;
        queueInfo.queueCount = 1;
        queueInfo.pQueuePriorities = &kQueuePriority;
        queueCreateInfos.push_back(queueInfo);
    }

    // Vulkan 1.3 핵심 기능 활성화
    VkPhysicalDeviceVulkan13Features vk13Features{};
    vk13Features.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_VULKAN_1_3_FEATURES;
    vk13Features.dynamicRendering = VK_TRUE;
    vk13Features.synchronization2 = VK_TRUE;

    // Vulkan 1.2 핵심 기능 연결 (pNext 체이닝)
    VkPhysicalDeviceVulkan12Features vk12Features{};
    vk12Features.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_VULKAN_1_2_FEATURES;
    vk12Features.pNext = &vk13Features;
    vk12Features.bufferDeviceAddress = VK_TRUE;
    vk12Features.descriptorIndexing = VK_TRUE;

    // 기본 기능 (VkPhysicalDeviceFeatures2의 pNext에 체인 시작점 연결)
    VkPhysicalDeviceFeatures2 features2{};
    features2.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_FEATURES_2;
    features2.pNext = &vk12Features;
    features2.features.samplerAnisotropy = VK_TRUE; // 12장 텍스처 이방성 필터링 대비

    VkDeviceCreateInfo createInfo{};
    createInfo.sType = VK_STRUCTURE_TYPE_DEVICE_CREATE_INFO;
    createInfo.pNext = &features2; // 주의: pEnabledFeatures는 반드시 nullptr
    createInfo.queueCreateInfoCount = static_cast<uint32_t>(queueCreateInfos.size());
    createInfo.pQueueCreateInfos = queueCreateInfos.data();
    createInfo.enabledExtensionCount = static_cast<uint32_t>(kRequiredDeviceExtensions.size());
    createInfo.ppEnabledExtensionNames = kRequiredDeviceExtensions.data();
    createInfo.pEnabledFeatures = nullptr;

    if (vkCreateDevice(physicalDevice_, &createInfo, nullptr, &device_) != VK_SUCCESS)
    {
        throw std::runtime_error("VkDevice 생성에 실패했습니다.");
    }

    vkGetDeviceQueue(device_, queueFamilies_.graphicsFamily.value(), 0, &graphicsQueue_);
    if (queueFamilies_.presentFamily.has_value())
    {
        vkGetDeviceQueue(device_, queueFamilies_.presentFamily.value(), 0, &presentQueue_);
    }
}
```

> **주의**: `VkDeviceCreateInfo::pNext`에 `VkPhysicalDeviceFeatures2`를 연결했다면 `pEnabledFeatures`는 **반드시 `nullptr`**이어야 합니다. 둘 다 채우면 검증 레이어가 즉시 오류를 보고합니다.

### 객체 파괴 순서와 `cleanup()`

Vulkan 객체는 항상 **생성한 역순**으로 파괴해야 합니다.

```cpp
VulkanContext::~VulkanContext()
{
    cleanup();
}

void VulkanContext::createSurface(GLFWwindow* window)
{
    if (glfwCreateWindowSurface(instance_, window, nullptr, &surface_) != VK_SUCCESS)
    {
        throw std::runtime_error("VkSurfaceKHR 생성에 실패했습니다.");
    }
}

void VulkanContext::init(GLFWwindow* window)
{
    createInstance();
    setupDebugMessenger();
    createSurface(window);
    pickPhysicalDevice();
    createLogicalDevice();
}

void VulkanContext::cleanup()
{
    if (device_ != VK_NULL_HANDLE)
    {
        vkDestroyDevice(device_, nullptr);
        device_ = VK_NULL_HANDLE;
    }
    if (surface_ != VK_NULL_HANDLE)
    {
        vkDestroySurfaceKHR(instance_, surface_, nullptr);
        surface_ = VK_NULL_HANDLE;
    }
    if (kEnableValidationLayers && debugMessenger_ != VK_NULL_HANDLE)
    {
        destroyDebugUtilsMessengerEXT(instance_, debugMessenger_, nullptr);
        debugMessenger_ = VK_NULL_HANDLE;
    }
    if (instance_ != VK_NULL_HANDLE)
    {
        vkDestroyInstance(instance_, nullptr);
        instance_ = VK_NULL_HANDLE;
    }
}
```

`VkQueue`는 논리 장치(`VkDevice`)가 소유하므로 별도의 `vkDestroyQueue`가 없으며, `vkDestroyDevice`를 호출할 때 함께 정리됩니다.

---

## 3.5 `vulkan.hpp` (C++ 공식 바인딩) 간단히 알아보기

Vulkan SDK에는 표준 C 헤더(`vulkan/vulkan.h`) 외에도 C++ 공식 바인딩 헤더 **`vulkan/vulkan.hpp`**가 포함되어 있습니다. `vulkan.hpp`를 사용하면 다음과 같은 장점이 있습니다.

- `vk::Instance`, `vk::Device`, `vk::UniqueDevice` 등 타입 안전한 C++ 래퍼와 RAII 제공
- `vk::Result` 반환값을 자동으로 예외로 변환(설정 가능)
- `sType` 자동 설정 및 지정 초기화/메서드 체이닝 지원

```cpp
// 참고: vulkan.hpp 스타일 예시 (책 본문은 투명한 학습을 위해 C API 기준 유지)
#include <vulkan/vulkan.hpp>

vk::ApplicationInfo appInfo(
    "Vulkan 1.3 Renderer", VK_MAKE_API_VERSION(0, 1, 0, 0),
    "CustomEngine", VK_MAKE_API_VERSION(0, 1, 0, 0),
    VK_API_VERSION_1_3);
```

다만 컴파일 속도가 다소 느려지고 에러 메시지가 길어지며, 공식 스펙·RenderDoc·검증 레이어 메시지가 모두 C API 이름(`vkCmdPipelineBarrier2` 등)을 사용하므로, **입문·중급 단계에서는 C API를 C++20 클래스로 깔끔하게 감싸 쓰는 방식**이 원리 이해와 디버깅에 가장 유리합니다.

---

## 요약

- Vulkan 초기화는 **`VkInstance` → `VkDebugUtilsMessengerEXT` → `VkSurfaceKHR` → `VkPhysicalDevice` → `VkDevice`/`VkQueue`**의 명확한 계층 순서를 따릅니다.
- `VK_EXT_debug_utils`의 디버그 메신저는 `vkGetInstanceProcAddr`로 함수 포인터를 얻어 등록하며, 인스턴스 생성/파괴 시점의 검증까지 놓치지 않으려면 `VkInstanceCreateInfo::pNext`에도 동일한 구조체를 연결합니다.
- `VkPhysicalDevice`는 무조건 첫 번째 장치를 쓰지 말고, API 1.3 지원·큐 패밀리·필수 확장·`dynamicRendering`/`synchronization2` 여부를 검증한 뒤 외장 GPU 등에 가산점을 주어 점수화해 선택합니다.
- **`VkDevice`** 생성 시 `VkPhysicalDeviceFeatures2` → `VkPhysicalDeviceVulkan12Features` → `VkPhysicalDeviceVulkan13Features`의 **`pNext` 체인**으로 최신 핵심 기능을 활성화합니다(`pEnabledFeatures`는 `nullptr`).
- 모든 Vulkan 객체는 `vkDestroy*`로 **생성의 역순**으로 파괴해야 합니다.

---

## 연습문제

1. `pickPhysicalDevice()`에서 선택된 GPU의 **이름, 종류(외장/내장), VRAM 크기(`vkGetPhysicalDeviceMemoryProperties`), 최대 2D 텍스처 크기**를 콘솔에 보기 좋게 출력해 보세요.
2. `findQueueFamilies()`에서 모든 큐 패밀리의 `queueCount`와 지원 플래그(`GRAPHICS`, `COMPUTE`, `TRANSFER`, `PRESENT`)를 표 형태로 출력하는 진단 함수를 추가해 보세요.
3. `checkVulkan13Features()`에 `samplerAnisotropy`와 `bufferDeviceAddress` 실제 지원 여부 검사 로직을 추가해 보세요.
4. `cleanup()`에서 `vkDestroyDevice`와 `vkDestroyInstance`의 호출 순서를 일부러 바꿔 실행한 뒤, 검증 레이어가 어떤 오류 메시지를 출력하는지 직접 확인하고 원상 복구해 보세요.
5. `VulkanContext` 클래스의 `VkPhysicalDevice` 점수화 기준에서 "통합 GPU 환경에서도 정상 동작하도록 보장하면서 외장 GPU를 우선 선택"하는 로직이 왜 중요한지 설명해 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정과 첫 창(Vulkan SDK/GLFW)](ch02-개발환경설정과첫창.md) | [목차](00-목차.md) | [다음: 4장. Surface, Swapchain과 Image View ▶](ch04-SurfaceSwapchain과ImageView.md)
