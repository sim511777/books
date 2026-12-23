# 9장. GPU 메모리와 VMA(Vulkan Memory Allocator)

📖 [◀ 이전: 8장. 커맨드 풀, 동기화와 프레임 루프](ch08-커맨드풀동기화와프레임루프.md) | [목차](00-목차.md) | [다음: 10장. 정점 버퍼, 인덱스 버퍼와 입력 바인딩 ▶](ch10-정점버퍼인덱스버퍼와입력바인딩.md)

---

지금까지는 셰이더 코드에 하드코딩한 정점 데이터만으로 첫 삼각형을 그렸습니다. 실제 3D 애플리케이션에서는 수십만 개의 정점, 인덱스, 유니폼 데이터, 텍스처 이미지를 CPU에서 GPU 메모리로 올려야 합니다. Vulkan은 OpenGL과 달리 버퍼나 이미지를 생성해도 메모리를 자동으로 할당해 주지 않습니다. **리소스 핸들(`VkBuffer`, `VkImage`)과 실제 물리 메모리(`VkDeviceMemory`)의 할당·바인딩이 완전히 분리**되어 있기 때문입니다.

이 장에서는 Vulkan의 메모리 힙(Heap)과 메모리 타입(Type) 구조를 이해하고, GPU 전용 고속 메모리로 데이터를 전송하는 **스테이징 버퍼(Staging Buffer)** 패턴을 익힌 뒤, 실무 표준 메모리 할당기인 **VMA(Vulkan Memory Allocator)**를 C++20 프로젝트에 통합해 안전하고 깔끔한 RAII 래퍼를 설계합니다.

---

## 9.1 Vulkan 메모리 모델: 힙(Heap)과 타입(Type)

GPU가 접근할 수 있는 메모리는 하드웨어 구조(외장 GPU, 내장 GPU, 통합 메모리 등)에 따라 여러 종류로 나뉩니다. Vulkan은 이를 **메모리 힙(Memory Heap)**과 **메모리 타입(Memory Type)**이라는 두 계층으로 추상화합니다.

- **메모리 힙(`VkMemoryHeap`)**: 실제 물리적 메모리 영역과 총 용량을 나타냅니다. 예를 들어 외장 GPU에서는 VRAM(수 GB ~ 수십 GB)이 `VK_MEMORY_HEAP_DEVICE_LOCAL_BIT` 힙으로 잡히고, 시스템 RAM은 일반 힙으로 잡힙니다.
- **메모리 타입(`VkMemoryType`)**: 특정 힙에 속하면서 **접근 속성 플래그(`VkMemoryPropertyFlags`)**의 조합을 정의합니다. 하나의 힙에 여러 메모리 타입이 연결될 수 있습니다.

`vkGetPhysicalDeviceMemoryProperties()` 함수를 호출하면 현재 GPU의 모든 힙과 타입 목록을 조회할 수 있습니다.

```cpp
#include <vulkan/vulkan.h>
#include <iostream>

void printMemoryProperties(VkPhysicalDevice physicalDevice) {
    VkPhysicalDeviceMemoryProperties memProps{};
    vkGetPhysicalDeviceMemoryProperties(physicalDevice, &memProps);

    std::cout << "=== Memory Heaps (" << memProps.memoryHeapCount << ") ===\n";
    for (uint32_t i = 0; i < memProps.memoryHeapCount; ++i) {
        const auto& heap = memProps.memoryHeaps[i];
        double sizeMB = static_cast<double>(heap.size) / (1024.0 * 1024.0);
        std::cout << "  Heap[" << i << "]: " << sizeMB << " MB"
                  << ((heap.flags & VK_MEMORY_HEAP_DEVICE_LOCAL_BIT) ? " [DEVICE_LOCAL]" : "")
                  << '\n';
    }

    std::cout << "=== Memory Types (" << memProps.memoryTypeCount << ") ===\n";
    for (uint32_t i = 0; i < memProps.memoryTypeCount; ++i) {
        const auto& type = memProps.memoryTypes[i];
        auto f = type.propertyFlags;
        std::cout << "  Type[" << i << "] (Heap " << type.heapIndex << "): ";
        if (f & VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT)  std::cout << "DEVICE_LOCAL ";
        if (f & VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT)  std::cout << "HOST_VISIBLE ";
        if (f & VK_MEMORY_PROPERTY_HOST_COHERENT_BIT) std::cout << "HOST_COHERENT ";
        if (f & VK_MEMORY_PROPERTY_HOST_CACHED_BIT)   std::cout << "HOST_CACHED ";
        std::cout << '\n';
    }
}
```

자주 사용하는 메모리 속성 플래그는 다음과 같습니다.

| 플래그 | 의미 | 주된 용도 |
| :--- | :--- | :--- |
| `VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT` | GPU에서 가장 빠르게 접근 가능한 메모리(VRAM) | 정점/인덱스 버퍼, 텍스처, 렌더 타깃 |
| `VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT` | CPU가 `vkMapMemory`로 주소를 매핑해 읽고 쓸 수 있음 | 스테이징 버퍼, 매 프레임 갱신 UBO |
| `VK_MEMORY_PROPERTY_HOST_COHERENT_BIT` | CPU 쓰기가 별도 flush 없이 GPU에 일관되게 반영됨 | 일반 업로드 버퍼(편의성 높음) |
| `VK_MEMORY_PROPERTY_HOST_CACHED_BIT` | CPU 캐시를 활용하므로 CPU 쪽 읽기 속도가 빠름 | GPU → CPU 리드백(스크린샷, 피킹 결과) |

> **참고**: 최신 외장 GPU 중 ReBAR(Resizable BAR) 또는 SAM(Smart Access Memory)이 활성화된 환경에서는 `DEVICE_LOCAL | HOST_VISIBLE | HOST_COHERENT` 조합을 가진 메모리 타입(보통 256MB 제한 없이 VRAM 전체)이 노출되기도 합니다. 하지만 모든 PC에서 이를 보장할 수 없으므로 **스테이징 버퍼 + GPU 전용 버퍼** 패턴은 여전히 필수적인 기본기입니다.

---

## 9.2 수동 메모리 할당의 원리와 한계

VMA를 쓰기 전에, Vulkan이 저수준에서 버퍼에 메모리를 연결하는 5단계를 먼저 살펴보면 이후 VMA가 대신해 주는 일을 명확히 이해할 수 있습니다.

1. `vkCreateBuffer()`로 버퍼 핸들을 생성합니다. (아직 메모리가 없습니다.)
2. `vkGetBufferMemoryRequirements()`로 필요한 **바이트 크기(`size`)**, **정렬 요구사항(`alignment`)**, **허용 가능한 메모리 타입 비트마스크(`memoryTypeBits`)**를 얻습니다.
3. 원하는 `VkMemoryPropertyFlags`와 `memoryTypeBits`를 모두 만족하는 메모리 타입 인덱스를 찾습니다.
4. `vkAllocateMemory()`로 `VkDeviceMemory`를 할당합니다.
5. `vkBindBufferMemory()`로 버퍼 핸들과 할당된 메모리의 특정 오프셋을 결합합니다.

```cpp
#include <vulkan/vulkan.h>
#include <stdexcept>

uint32_t findMemoryType(VkPhysicalDevice physicalDevice,
                        uint32_t typeFilter,
                        VkMemoryPropertyFlags properties) {
    VkPhysicalDeviceMemoryProperties memProps{};
    vkGetPhysicalDeviceMemoryProperties(physicalDevice, &memProps);

    for (uint32_t i = 0; i < memProps.memoryTypeCount; ++i) {
        bool typeSupported = (typeFilter & (1u << i)) != 0;
        bool propsMatched  = (memProps.memoryTypes[i].propertyFlags & properties) == properties;
        if (typeSupported && propsMatched) {
            return i;
        }
    }
    throw std::runtime_error("적합한 GPU 메모리 타입을 찾을 수 없습니다.");
}
```

이 방식으로 정점 버퍼 하나, 텍스처 하나마다 `vkAllocateMemory()`를 호출하면 실전 프로젝트에서 즉시 심각한 문제에 부딪힙니다.

1. **할당 횟수 제한**: Vulkan 명세상 `maxMemoryAllocationCount` 최소 보장치는 **4096회**뿐입니다. 텍스처와 메시가 수천 개를 넘어서면 메모리가 남아 있어도 `VK_ERROR_TOO_MANY_OBJECTS`로 크래시가 발생합니다.
2. **할당 오버헤드와 정렬 낭비**: `vkAllocateMemory()`는 OS/드라이버 커널 호출을 수반하며 매우 느립니다. 또한 작은 버퍼를 개별 할당하면 페이지 단위(보통 64KB)로 메모리가 낭비됩니다.
3. **단편화(Fragmentation)**: 다양한 크기의 리소스를 반복 생성·해제하면 빈 공간이 흩어져 큰 리소스를 할당하지 못하게 됩니다.

따라서 실무에서는 드라이버로부터 **큰 메모리 블록(예: 64MB~256MB)**을 몇 번만 할당해 두고, 애플리케이션 내부에서 서브 할당(Sub-allocation)하는 메모리 풀 관리자가 필수입니다. 이 역할을 검증된 표준 라이브러리로 제공하는 것이 바로 AMD가 개발한 **VMA(Vulkan Memory Allocator)**입니다.

---

## 9.3 스테이징 버퍼(Staging Buffer) 전송 패턴

GPU에서 가장 빠르게 읽을 수 있는 `DEVICE_LOCAL` 메모리는 일반적으로 CPU에서 직접 매핑할 수 없습니다. 반대로 CPU에서 쓰기 편한 `HOST_VISIBLE` 메모리는 PCIe 버스를 거쳐야 하므로 GPU에서 매 프레임 정점이나 텍스처를 읽기에 너무 느립니다.

이 문제를 해결하는 표준 패턴이 **스테이징 버퍼(Staging Buffer)**입니다.

1. CPU에서 접근 가능한 임시 버퍼(`HOST_VISIBLE | HOST_COHERENT`, 용도 `VK_BUFFER_USAGE_TRANSFER_SRC_BIT`)를 생성합니다.
2. CPU 데이터를 스테이징 버퍼에 `std::memcpy`로 복사합니다.
3. GPU 전용 최종 버퍼(`DEVICE_LOCAL`, 용도 `VK_BUFFER_USAGE_TRANSFER_DST_BIT | ...`)를 생성합니다.
4. 커맨드 버퍼에 `vkCmdCopyBuffer()`를 기록하고 제출하여 GPU의 고속 DMA 엔진으로 복사합니다.
5. GPU 작업이 완료되면(Fence 대기) 임시 스테이징 버퍼를 파괴합니다.

```cpp
// 단발성 전송 커맨드를 실행하는 헬퍼 구조 (Immediate Submit)
struct ImmediateSubmitContext {
    VkDevice device = VK_NULL_HANDLE;
    VkQueue queue = VK_NULL_HANDLE;
    VkCommandPool commandPool = VK_NULL_HANDLE;
    VkCommandBuffer commandBuffer = VK_NULL_HANDLE;
    VkFence fence = VK_NULL_HANDLE;

    template <typename RecordFunc>
    void submit(RecordFunc&& record) const {
        VkCommandBufferBeginInfo beginInfo{
            .sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_BEGIN_INFO,
            .flags = VK_COMMAND_BUFFER_USAGE_ONE_TIME_SUBMIT_BIT,
        };
        vkResetCommandBuffer(commandBuffer, 0);
        vkBeginCommandBuffer(commandBuffer, &beginInfo);

        record(commandBuffer);

        vkEndCommandBuffer(commandBuffer);

        VkCommandBufferSubmitInfo cmdInfo{
            .sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_SUBMIT_INFO,
            .commandBuffer = commandBuffer,
        };
        VkSubmitInfo2 submitInfo{
            .sType = VK_STRUCTURE_TYPE_SUBMIT_INFO_2,
            .commandBufferInfoCount = 1,
            .pCommandBufferInfos = &cmdInfo,
        };

        vkResetFences(device, 1, &fence);
        vkQueueSubmit2(queue, 1, &submitInfo, fence);
        vkWaitForFences(device, 1, &fence, VK_TRUE, UINT64_MAX);
    }
};
```

> **팁**: 위 코드는 Vulkan 1.3의 **Synchronization2(`vkQueueSubmit2`)**를 사용합니다. 초기 로딩 단계에서는 `vkWaitForFences`로 단순하게 대기해도 충분하지만, 런타임 중 대량의 애셋을 스트리밍할 때는 전용 **Transfer Queue 패밀리**와 타임라인 세마포어(16장)를 조합해 렌더링을 멈추지 않고 비동기 업로드를 수행합니다.

---

## 9.4 VMA(Vulkan Memory Allocator) 통합과 초기화

VMA는 헤더 온리(Header-only) 라이브러리(`vk_mem_alloc.h`)로 제공되며, Vulkan SDK에 기본 포함되어 있거나 vcpkg / CMake FetchContent로 쉽게 추가할 수 있습니다.

### CMakeLists.txt 연동 예시

```cmake
# vcpkg 사용 시
find_package(VulkanMemoryAllocator CONFIG REQUIRED)
target_link_libraries(VulkanApp PRIVATE GPUOpen::VulkanMemoryAllocator)
```

프로젝트의 **정확히 하나의 `.cpp` 파일**(예: `vma_impl.cpp`)에 구현 매크로를 정의합니다.

```cpp
// src/vma_impl.cpp
#define VMA_IMPLEMENTATION
#include <vk_mem_alloc.h>
```

> **주의**: `VMA_IMPLEMENTATION`을 헤더 파일이나 여러 `.cpp` 파일에 정의하면 링크 시 중복 심볼 오류가 발생합니다. 반드시 하나의 번역 단위(`.cpp`)에만 두어야 합니다.

### VmaAllocator 생성

`VkInstance`, `VkPhysicalDevice`, `VkDevice`를 만든 직후 `VmaAllocator`를 초기화합니다.

```cpp
#include <vk_mem_alloc.h>
#include <stdexcept>

VmaAllocator createVmaAllocator(VkInstance instance,
                                VkPhysicalDevice physicalDevice,
                                VkDevice device) {
    VmaAllocatorCreateInfo allocatorInfo{
        .flags = VMA_ALLOCATOR_CREATE_BUFFER_DEVICE_ADDRESS_BIT, // 64비트 GPU 주소 활용 시
        .physicalDevice = physicalDevice,
        .device = device,
        .instance = instance,
        .vulkanApiVersion = VK_API_VERSION_1_3,
    };

    VmaAllocator allocator = VK_NULL_HANDLE;
    if (vmaCreateAllocator(&allocatorInfo, &allocator) != VK_SUCCESS) {
        throw std::runtime_error("VMA 할당기 생성에 실패했습니다.");
    }
    return allocator;
}
```

`VMA_ALLOCATOR_CREATE_BUFFER_DEVICE_ADDRESS_BIT` 플래그를 사용하려면 `VkDevice` 생성 시 `VkPhysicalDeviceVulkan12Features::bufferDeviceAddress = VK_TRUE`가 활성화되어 있어야 합니다. 사용하지 않을 경우 `.flags = 0`으로 두면 됩니다.

---

## 9.5 VMA 할당 전략과 RAII 래퍼 설계

VMA는 `vmaCreateBuffer()`, `vmaCreateImage()` 한 번으로 리소스 생성, 최적의 메모리 타입 선택, 서브 할당, 바인딩을 모두 처리해 줍니다. VMA 3.x 이상에서는 직접 메모리 타입을 고민하는 대신 **`VMA_MEMORY_USAGE_AUTO`**와 생성 플래그 조합을 사용하는 것이 권장됩니다.

| 용도 | `usage` | `flags` |
| :--- | :--- | :--- |
| GPU 전용 정점/인덱스/텍스처 | `VMA_MEMORY_USAGE_AUTO_PREFER_DEVICE` | `0` (큰 렌더 타깃은 `DEDICATED_MEMORY_BIT`) |
| 스테이징 버퍼 (CPU → GPU) | `VMA_MEMORY_USAGE_AUTO` | `VMA_ALLOCATION_CREATE_HOST_ACCESS_SEQUENTIAL_WRITE_BIT \| VMA_ALLOCATION_CREATE_MAPPED_BIT` |
| 매 프레임 갱신 UBO/SSBO | `VMA_MEMORY_USAGE_AUTO` | `VMA_ALLOCATION_CREATE_HOST_ACCESS_SEQUENTIAL_WRITE_BIT \| VMA_ALLOCATION_CREATE_MAPPED_BIT` |
| 리드백 버퍼 (GPU → CPU) | `VMA_MEMORY_USAGE_AUTO` | `VMA_ALLOCATION_CREATE_HOST_ACCESS_RANDOM_BIT \| VMA_ALLOCATION_CREATE_MAPPED_BIT` |

### `AllocatedBuffer` RAII 래퍼 구현

```cpp
#pragma once
#include <vk_mem_alloc.h>
#include <cstring>
#include <span>
#include <stdexcept>
#include <utility>

class AllocatedBuffer {
public:
    AllocatedBuffer() = default;

    AllocatedBuffer(VmaAllocator allocator,
                    VkDeviceSize size,
                    VkBufferUsageFlags bufferUsage,
                    VmaMemoryUsage memoryUsage,
                    VmaAllocationCreateFlags allocFlags = 0)
        : allocator_(allocator), size_(size) {
        VkBufferCreateInfo bufferInfo{
            .sType = VK_STRUCTURE_TYPE_BUFFER_CREATE_INFO,
            .size = size,
            .usage = bufferUsage,
            .sharingMode = VK_SHARING_MODE_EXCLUSIVE,
        };

        VmaAllocationCreateInfo allocInfo{
            .flags = allocFlags,
            .usage = memoryUsage,
        };

        if (vmaCreateBuffer(allocator_, &bufferInfo, &allocInfo,
                            &buffer_, &allocation_, &allocInfo_) != VK_SUCCESS) {
            throw std::runtime_error("VMA 버퍼 생성에 실패했습니다.");
        }
    }

    ~AllocatedBuffer() { reset(); }

    AllocatedBuffer(const AllocatedBuffer&) = delete;
    AllocatedBuffer& operator=(const AllocatedBuffer&) = delete;

    AllocatedBuffer(AllocatedBuffer&& other) noexcept
        : allocator_(std::exchange(other.allocator_, VK_NULL_HANDLE)),
          buffer_(std::exchange(other.buffer_, VK_NULL_HANDLE)),
          allocation_(std::exchange(other.allocation_, VK_NULL_HANDLE)),
          allocInfo_(other.allocInfo_),
          size_(std::exchange(other.size_, 0)) {}

    AllocatedBuffer& operator=(AllocatedBuffer&& other) noexcept {
        if (this != &other) {
            reset();
            allocator_  = std::exchange(other.allocator_, VK_NULL_HANDLE);
            buffer_     = std::exchange(other.buffer_, VK_NULL_HANDLE);
            allocation_ = std::exchange(other.allocation_, VK_NULL_HANDLE);
            allocInfo_  = other.allocInfo_;
            size_       = std::exchange(other.size_, 0);
        }
        return *this;
    }

    void reset() noexcept {
        if (buffer_ != VK_NULL_HANDLE && allocator_ != VK_NULL_HANDLE) {
            vmaDestroyBuffer(allocator_, buffer_, allocation_);
            buffer_ = VK_NULL_HANDLE;
            allocation_ = VK_NULL_HANDLE;
            size_ = 0;
        }
    }

    void write(const void* data, VkDeviceSize size, VkDeviceSize offset = 0) const {
        if (allocInfo_.pMappedData != nullptr) {
            // Persistent Mapping: 매핑/해제 오버헤드 없이 즉시 복사
            auto* dst = static_cast<std::byte*>(allocInfo_.pMappedData) + offset;
            std::memcpy(dst, data, static_cast<size_t>(size));
            vmaFlushAllocation(allocator_, allocation_, offset, size);
        } else {
            // 매핑되지 않은 경우 VMA 헬퍼가 map/memcpy/flush/unmap 처리
            vmaCopyMemoryToAllocation(allocator_, data, allocation_, offset, size);
        }
    }

    template <typename T>
    void write(std::span<const T> items, VkDeviceSize offset = 0) const {
        write(items.data(), items.size_bytes(), offset);
    }

    VkBuffer handle() const noexcept { return buffer_; }
    VmaAllocation allocation() const noexcept { return allocation_; }
    VkDeviceSize size() const noexcept { return size_; }
    void* mappedData() const noexcept { return allocInfo_.pMappedData; }

private:
    VmaAllocator allocator_ = VK_NULL_HANDLE;
    VkBuffer buffer_ = VK_NULL_HANDLE;
    VmaAllocation allocation_ = VK_NULL_HANDLE;
    VmaAllocationInfo allocInfo_{};
    VkDeviceSize size_ = 0;
};
```

> **참고**: `VMA_ALLOCATION_CREATE_MAPPED_BIT`로 생성하면 버퍼가 존재하는 동안 메모리가 계속 매핑된 상태(**Persistent Mapping**)로 유지됩니다. `vmaFlushAllocation()`은 메모리가 이미 `HOST_COHERENT`라면 내부적으로 아무 작업도 하지 않으므로(No-op) 안심하고 호출할 수 있으며, 비-Coherent 메모리에서도 안전성을 보장합니다.

---

## 9.6 VMA로 구현한 스테이징 업로드와 메모리 누수 점검

이제 `AllocatedBuffer`와 `ImmediateSubmitContext`를 결합해 GPU 전용 버퍼에 데이터를 업로드하는 실전 함수를 작성해 보겠습니다.

```cpp
AllocatedBuffer createDeviceLocalBufferWithData(
    VmaAllocator allocator,
    const ImmediateSubmitContext& submitCtx,
    const void* srcData,
    VkDeviceSize size,
    VkBufferUsageFlags usage) {
    // 1. CPU에서 쓰기 가능한 임시 스테이징 버퍼 생성 (Persistent Mapping)
    AllocatedBuffer staging(
        allocator,
        size,
        VK_BUFFER_USAGE_TRANSFER_SRC_BIT,
        VMA_MEMORY_USAGE_AUTO,
        VMA_ALLOCATION_CREATE_HOST_ACCESS_SEQUENTIAL_WRITE_BIT |
            VMA_ALLOCATION_CREATE_MAPPED_BIT);
    staging.write(srcData, size);

    // 2. GPU 전용 최종 버퍼 생성
    AllocatedBuffer deviceBuffer(
        allocator,
        size,
        usage | VK_BUFFER_USAGE_TRANSFER_DST_BIT,
        VMA_MEMORY_USAGE_AUTO_PREFER_DEVICE);

    // 3. GPU 복사 커맨드 기록 및 동기 실행
    submitCtx.submit([&](VkCommandBuffer cmd) {
        VkBufferCopy copyRegion{
            .srcOffset = 0,
            .dstOffset = 0,
            .size = size,
        };
        vkCmdCopyBuffer(cmd, staging.handle(), deviceBuffer.handle(), 1, &copyRegion);
    });

    // 함수 반환 시 staging 소멸자가 자동으로 임시 버퍼를 해제합니다.
    return deviceBuffer;
}
```

### 메모리 누수 진단 및 해제 순서

`vmaDestroyAllocator()`를 호출할 때 아직 파괴되지 않은 `VmaAllocation`이 하나라도 남아 있다면 VMA는 디버그 출력/검증 레이어에서 어설션(Assertion)으로 알려줍니다. 또한 실행 중 메모리 사용 현황을 확인하고 싶다면 JSON 통계를 덤프할 수 있습니다.

```cpp
void dumpVmaStats(VmaAllocator allocator) {
    char* statsString = nullptr;
    vmaBuildStatsString(allocator, &statsString, VK_TRUE);
    if (statsString) {
        std::cout << statsString << '\n';
        vmaFreeStatsString(allocator, statsString);
    }
}
```

올바른 종료 순서는 항상 다음과 같습니다.

1. `vkDeviceWaitIdle(device)`로 GPU가 모든 작업을 끝낼 때까지 대기합니다.
2. 모든 `AllocatedBuffer` 및 `AllocatedImage`를 파괴합니다.
3. `vmaDestroyAllocator(allocator)`를 호출합니다.
4. `vkDestroyDevice(device, nullptr)`를 호출합니다.

---

## 요약

- Vulkan은 리소스 핸들(`VkBuffer`, `VkImage`)과 물리 메모리(`VkDeviceMemory`)를 분리하며, 하드웨어 메모리 구조를 **힙(Heap)**과 **타입(Type)** 두 계층으로 노출합니다.
- `vkAllocateMemory()`는 최소 보장 횟수가 4096회에 불과하고 느리므로, 실무에서는 대용량 블록을 서브 할당하는 **VMA(Vulkan Memory Allocator)**를 사용합니다.
- CPU 데이터를 GPU 전용 고속 메모리(`DEVICE_LOCAL`)로 옮길 때는 **스테이징 버퍼 + `vkCmdCopyBuffer()`** 패턴을 사용합니다.
- VMA 3.x에서는 `VMA_MEMORY_USAGE_AUTO`와 `HOST_ACCESS_SEQUENTIAL_WRITE_BIT | MAPPED_BIT` 조합으로 Persistent Mapping 버퍼를 간결하게 생성할 수 있습니다.
- RAII 래퍼(`AllocatedBuffer`)와 올바른 파괴 순서(`DeviceWaitIdle` → 리소스 해제 → `vmaDestroyAllocator` → `vkDestroyDevice`)를 지키면 메모리 누수를 원천 차단할 수 있습니다.

---

## 연습문제

1. 자신의 개발 PC에서 `printMemoryProperties()` 함수를 실행해 메모리 힙과 타입 목록을 출력해 보고, `DEVICE_LOCAL | HOST_VISIBLE` 조합을 지원하는 메모리 타입이 존재하는지 확인해 보세요.
2. `vkAllocateMemory()`를 리소스마다 직접 호출할 때 발생하는 세 가지 문제(할당 횟수 제한, 오버헤드/정렬 낭비, 단편화)를 VMA가 어떻게 해결하는지 설명해 보세요.
3. `AllocatedBuffer`의 이동 대입 연산자(`operator=`)에서 `if (this != &other)` 자기 대입 방지가 왜 필요한지 설명하고, 이를 제거했을 때 발생할 수 있는 버그를 서술해 보세요.
4. `createDeviceLocalBufferWithData()` 함수에서 `staging` 버퍼가 함수 반환 전에 안전하게 파괴될 수 있는 이유는 무엇인지 `submitCtx.submit()`의 동기화 동작과 연관 지어 설명해 보세요.
5. `vmaCreateBuffer()`로 생성한 **매 프레임 갱신용 버퍼**에 `HOST_ACCESS_SEQUENTIAL_WRITE_BIT` 대신 `HOST_ACCESS_RANDOM_BIT`을 지정하면 성능과 메모리 선택 면에서 어떤 차이가 발생하는지 조사해 보세요.

---

📖 [◀ 이전: 8장. 커맨드 풀, 동기화와 프레임 루프](ch08-커맨드풀동기화와프레임루프.md) | [목차](00-목차.md) | [다음: 10장. 정점 버퍼, 인덱스 버퍼와 입력 바인딩 ▶](ch10-정점버퍼인덱스버퍼와입력바인딩.md)
