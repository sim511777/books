# 부록. Vulkan 1.3 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: Vulkan 1.3 미니 3D 렌더러](ch18-실전프로젝트Vulkan13미니3D렌더러.md) | [목차](00-목차.md)

---

이 부록은 Vulkan 1.3으로 프로젝트를 개발하거나 디버깅할 때 자주 찾아보는 핵심 객체, 이미지 레이아웃 및 Synchronization2 전환 패턴, 그리고 OpenGL/Direct3D 12 용어 대응표를 한눈에 볼 수 있도록 정리한 빠른 참조 가이드입니다.

## 1. Vulkan 1.3 핵심 객체·구조체 요약표

| 객체 / 핸들 | 주요 생성 구조체 | 역할 | 생성 시점 / 수명 |
| --- | --- | --- | --- |
| `VkInstance` | `VkInstanceCreateInfo` | Vulkan 로더 연결, 전역 확장/검증 레이어 활성화 | 앱 시작 ~ 종료 |
| `VkDebugUtilsMessengerEXT` | `VkDebugUtilsMessengerCreateInfoEXT` | 검증 레이어 경고/오류 콜백 수신 | 앱 시작 ~ 종료 |
| `VkSurfaceKHR` | GLFW `glfwCreateWindowSurface` 등 | OS 창과 Vulkan 스왑체인 연결 | 앱 시작 ~ 종료 |
| `VkPhysicalDevice` | `vkEnumeratePhysicalDevices`로 열거 | 실제 GPU 하드웨어 표현(명시적 파괴 불필요) | `VkInstance`에 종속 |
| `VkDevice` | `VkDeviceCreateInfo` | 논리 장치, 큐/피처/장치 확장 소유 | 앱 시작 ~ 종료 |
| `VkQueue` | `vkGetDeviceQueue`로 획득 | 그래픽스/컴퓨트/전송/프레젠트 작업 제출 | `VkDevice`에 종속 |
| `VkSwapchainKHR` | `VkSwapchainCreateInfoKHR` | 화면 표시용 이미지 큐 관리 | 창 리사이즈 시 재생성 |
| `VkCommandPool` | `VkCommandPoolCreateInfo` | 커맨드 버퍼 메모리 할당기 (**스레드당 1개**) | 프레임/스레드 수명 |
| `VkCommandBuffer` | `VkCommandBufferAllocateInfo` | GPU 명령 기록 버퍼 | 풀과 함께 수명 관리 |
| `VkBuffer` | `VkBufferCreateInfo` (+ VMA) | 정점/인덱스/UBO/SSBO/스테이징 버퍼 | 리소스/프레임 수명 |
| `VkImage` | `VkImageCreateInfo` (+ VMA) | 텍스처, 깊이 버퍼, 렌더 타깃, 섀도우 맵 | 리소스/스왑체인 수명 |
| `VkImageView` | `VkImageViewCreateInfo` | 이미지의 특정 포맷/미맵/레이어 접근 뷰 | `VkImage`에 종속 |
| `VkSampler` | `VkSamplerCreateInfo` | 텍스처 필터링, 래핑(Address Mode), 비등방성 설정 | 재사용 가능 |
| `VkDescriptorSetLayout` | `VkDescriptorSetLayoutCreateInfo` | 셰이더 바인딩 슬롯 설계도 | 파이프라인과 공유 |
| `VkDescriptorPool` | `VkDescriptorPoolCreateInfo` | 디스크립터 셋 할당 풀 | 프레임/씬 수명 |
| `VkDescriptorSet` | `VkDescriptorSetAllocateInfo` | 실제 버퍼/이미지 핸들 묶음 | 풀 리셋 시 반환 |
| `VkPipelineLayout` | `VkPipelineLayoutCreateInfo` | 디스크립터 셋 레이아웃 + 푸시 상수 범위 | 파이프라인 생성에 필요 |
| `VkPipeline` | `VkGraphicsPipelineCreateInfo` / `VkComputePipelineCreateInfo` | 컴파일된 GPU 상태 및 셰이더 프로그램 | 씬/앱 수명 |
| `VkSemaphore` | `VkSemaphoreCreateInfo` (+ `VkSemaphoreTypeCreateInfo`) | GPU-GPU 동기화(바이너리/타임라인) | 프레임/스왑체인 수명 |
| `VkFence` | `VkFenceCreateInfo` | GPU-CPU 완료 대기 | 프레임 수명 |

### 1.1 Vulkan 1.3 필수 피처 체인 요약

`vkCreateDevice` 호출 시 `VkPhysicalDeviceFeatures2::pNext` 체인에 아래 구조체들을 연결해 핵심 기능을 켭니다.

```cpp
VkPhysicalDeviceVulkan13Features features13{};
features13.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_VULKAN_1_3_FEATURES;
features13.dynamicRendering = VK_TRUE;
features13.synchronization2 = VK_TRUE;

VkPhysicalDeviceVulkan12Features features12{};
features12.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_VULKAN_1_2_FEATURES;
features12.pNext = &features13;
features12.timelineSemaphore = VK_TRUE;
features12.descriptorIndexing = VK_TRUE; // Bindless 사용 시
features12.bufferDeviceAddress = VK_TRUE; // 선택 사항

VkPhysicalDeviceFeatures2 features2{};
features2.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_FEATURES_2;
features2.pNext = &features12;
```

## 2. 이미지 레이아웃 / Synchronization2 치트시트

`vkCmdPipelineBarrier2`에서 자주 사용하는 대표적인 이미지 레이아웃 전환 조합입니다.

| 전환 목적 | `oldLayout` → `newLayout` | `srcStageMask` / `srcAccessMask` | `dstStageMask` / `dstAccessMask` |
| --- | --- | --- | --- |
| 스왑체인 렌더 시작 | `UNDEFINED` → `COLOR_ATTACHMENT_OPTIMAL` | `COLOR_ATTACHMENT_OUTPUT_BIT` / `NONE` | `COLOR_ATTACHMENT_OUTPUT_BIT` / `COLOR_ATTACHMENT_WRITE_BIT` |
| 스왑체인 화면 출력 | `COLOR_ATTACHMENT_OPTIMAL` → `PRESENT_SRC_KHR` | `COLOR_ATTACHMENT_OUTPUT_BIT` / `COLOR_ATTACHMENT_WRITE_BIT` | `NONE` / `NONE` |
| 깊이 버퍼 초기화 | `UNDEFINED` → `DEPTH_ATTACHMENT_OPTIMAL` | `EARLY_FRAGMENT_TESTS_BIT` / `NONE` | `EARLY_FRAGMENT_TESTS_BIT \| LATE_FRAGMENT_TESTS_BIT` / `DEPTH_STENCIL_ATTACHMENT_WRITE_BIT` |
| 버퍼→텍스처 업로드 시작 | `UNDEFINED` → `TRANSFER_DST_OPTIMAL` | `TOP_OF_PIPE_BIT` / `NONE` | `ALL_TRANSFER_BIT` / `TRANSFER_WRITE_BIT` |
| 업로드 완료→샘플링 | `TRANSFER_DST_OPTIMAL` → `SHADER_READ_ONLY_OPTIMAL` | `ALL_TRANSFER_BIT` / `TRANSFER_WRITE_BIT` | `FRAGMENT_SHADER_BIT` / `SHADER_SAMPLED_READ_BIT` |
| 섀도우 맵 쓰기→샘플링 | `DEPTH_ATTACHMENT_OPTIMAL` → `DEPTH_READ_ONLY_OPTIMAL` | `LATE_FRAGMENT_TESTS_BIT` / `DEPTH_STENCIL_ATTACHMENT_WRITE_BIT` | `FRAGMENT_SHADER_BIT` / `SHADER_SAMPLED_READ_BIT` |
| 컴퓨트 이미지 쓰기 준비 | `UNDEFINED` → `GENERAL` | `TOP_OF_PIPE_BIT` / `NONE` | `COMPUTE_SHADER_BIT` / `SHADER_STORAGE_WRITE_BIT` |
| 컴퓨트→프래그먼트 읽기 | `GENERAL` → `SHADER_READ_ONLY_OPTIMAL` | `COMPUTE_SHADER_BIT` / `SHADER_STORAGE_WRITE_BIT` | `FRAGMENT_SHADER_BIT` / `SHADER_SAMPLED_READ_BIT` |
| 컴퓨트→스왑체인 Blit 소스 | `GENERAL` → `TRANSFER_SRC_OPTIMAL` | `COMPUTE_SHADER_BIT` / `SHADER_STORAGE_WRITE_BIT` | `ALL_TRANSFER_BIT` / `TRANSFER_READ_BIT` |

### 2.1 자주 쓰는 Synchronization2 버퍼 배리어 패턴

| 전환 목적 | `srcStageMask` / `srcAccessMask` | `dstStageMask` / `dstAccessMask` |
| --- | --- | --- |
| 스테이징 복사 → 정점 버퍼 | `COPY_BIT` / `TRANSFER_WRITE_BIT` | `VERTEX_ATTRIBUTE_INPUT_BIT` / `VERTEX_ATTRIBUTE_READ_BIT` |
| 스테이징 복사 → 인덱스 버퍼 | `COPY_BIT` / `TRANSFER_WRITE_BIT` | `INDEX_INPUT_BIT` / `INDEX_READ_BIT` |
| 컴퓨트 SSBO 쓰기 → 정점 버퍼 | `COMPUTE_SHADER_BIT` / `SHADER_STORAGE_WRITE_BIT` | `VERTEX_ATTRIBUTE_INPUT_BIT` / `VERTEX_ATTRIBUTE_READ_BIT` |
| 컴퓨트 SSBO 쓰기 → 다음 컴퓨트 읽기 | `COMPUTE_SHADER_BIT` / `SHADER_STORAGE_WRITE_BIT` | `COMPUTE_SHADER_BIT` / `SHADER_STORAGE_READ_BIT` |

### 2.2 재사용 가능한 `transitionImageLayout2` 헬퍼

```cpp
inline void transitionImageLayout2(
    VkCommandBuffer cmd,
    VkImage image,
    VkImageLayout oldLayout,
    VkImageLayout newLayout,
    VkPipelineStageFlags2 srcStage,
    VkAccessFlags2 srcAccess,
    VkPipelineStageFlags2 dstStage,
    VkAccessFlags2 dstAccess,
    VkImageAspectFlags aspectMask = VK_IMAGE_ASPECT_COLOR_BIT,
    uint32_t mipLevels = 1,
    uint32_t layerCount = 1)
{
    VkImageMemoryBarrier2 barrier{};
    barrier.sType = VK_STRUCTURE_TYPE_IMAGE_MEMORY_BARRIER_2;
    barrier.srcStageMask = srcStage;
    barrier.srcAccessMask = srcAccess;
    barrier.dstStageMask = dstStage;
    barrier.dstAccessMask = dstAccess;
    barrier.oldLayout = oldLayout;
    barrier.newLayout = newLayout;
    barrier.srcQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
    barrier.dstQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
    barrier.image = image;
    barrier.subresourceRange = {aspectMask, 0, mipLevels, 0, layerCount};

    VkDependencyInfo depInfo{};
    depInfo.sType = VK_STRUCTURE_TYPE_DEPENDENCY_INFO;
    depInfo.imageMemoryBarrierCount = 1;
    depInfo.pImageMemoryBarriers = &barrier;

    vkCmdPipelineBarrier2(cmd, &depInfo);
}
```

## 3. OpenGL / Direct3D 12 → Vulkan 1.3 용어 대응표

| 개념 | OpenGL | Direct3D 12 | Vulkan 1.3 |
| --- | --- | --- | --- |
| API 진입점 / 장치 | Context | `ID3D12Device` | `VkInstance` + `VkDevice` |
| 명령 큐 | 암묵적 단일 큐 | `ID3D12CommandQueue` | `VkQueue` |
| 명령 할당기 | 없음 | `ID3D12CommandAllocator` | `VkCommandPool` |
| 명령 목록 | 없음 | `ID3D12GraphicsCommandList` | `VkCommandBuffer` |
| 스왑체인 | Default Framebuffer | `IDXGISwapChain3` | `VkSwapchainKHR` |
| GPU 메모리 | 드라이버 자동 관리 | `ID3D12Heap` / D3D12MA | `VkDeviceMemory` / VMA |
| 버퍼 | VBO / EBO / UBO / SSBO | `ID3D12Resource` (Buffer) | `VkBuffer` |
| 텍스처 / 렌더 타깃 | Texture / Renderbuffer | `ID3D12Resource` (Texture) | `VkImage` |
| 리소스 뷰 | 없음 / Texture Handle | SRV / UAV / RTV / DSV | `VkImageView` |
| 셰이더 바인딩 구조 | Uniform/Binding Point | Root Signature | `VkPipelineLayout` + `VkDescriptorSetLayout` |
| 바인딩 인라인 상수 | Uniform (`glUniform*`) | Root Constants | Push Constants (`vkCmdPushConstants`) |
| 리소스 바인딩 테이블 | 바인딩 슬롯 | Descriptor Table / Heap | `VkDescriptorSet` / `VkDescriptorPool` |
| 파이프라인 상태 | 전역 상태 머신 | `ID3D12PipelineState` (PSO) | `VkPipeline` |
| 렌더 타깃 시작/종료 | `glBindFramebuffer` | `OMSetRenderTargets` | `vkCmdBeginRendering` / `vkCmdEndRendering` |
| 리소스 배리어 | 암묵적(드라이버 처리) | `ResourceBarrier` (Enhanced) | `vkCmdPipelineBarrier2` |
| GPU-GPU 동기화 | 암묵적 | `ID3D12Fence` | `VkSemaphore` (Binary/Timeline) |
| GPU-CPU 동기화 | `glFinish` / `GLsync` | `ID3D12Fence` + Event | `VkFence` / Timeline `VkSemaphore` |
| 셰이더 중간 표현 | GLSL 소스 | DXIL (SM 6.x) | SPIR-V |
| 클립 공간 Z 범위 | `-1 .. +1` (기본) | `0 .. +1` | `0 .. +1` |
| NDC Y축 방향 | 위쪽 (`+Y`) | 위쪽 (`+Y`) | 아래쪽 (`-Y`, 투영 행렬 반전 권장) |

## 4. 자주 만나는 검증 레이어 오류와 빠른 해결법

| 오류 메시지 키워드 | 흔한 원인 | 해결 방법 |
| --- | --- | --- |
| `VUID-vkDestroyDevice-device-05137` | 파괴되지 않은 자식 객체가 남아 있음 | `vmaDestroyAllocator` 전에 모든 버퍼/이미지 파괴, 모든 객체 생성 역순 정리 |
| `VUID-vkQueueSubmit-pSignalSemaphores-00067` | 스왑체인 이미지 수보다 적은 `renderFinished` 세마포어 재사용 | `renderFinished` 세마포어를 스왑체인 이미지 개수만큼 배열로 생성 |
| `VUID-vkAcquireNextImageKHR-...` / Fence timeout | `vkAcquireNextImageKHR` 실패 시 이미 리셋된 펜스를 다시 대기 | 펜스 리셋(`vkResetFences`)을 `vkAcquireNextImageKHR` 성공 직후로 이동 |
| `VUID-vkCmdDraw-None-02699` / Descriptor invalid | `vkUpdateDescriptorSets` 누락 또는 `PARTIALLY_BOUND` 미설정 | 바인딩된 셋의 모든 슬롯을 채우거나 Bindless 플래그 활성화 |
| `VUID-VkImageMemoryBarrier2-oldLayout-01197` | 추적 중인 이미지 레이아웃과 실제 이전 레이아웃 불일치 | 이미지별 현재 레이아웃 추적, 초기 생성 직후엔 `UNDEFINED` 사용 |
| `VUID-vkCmdBeginRendering-...` Format mismatch | 파이프라인 생성 시 지정한 컬러/깊이 포맷과 첨부 포맷 불일치 | `VkPipelineRenderingCreateInfo`의 포맷과 실제 `VkRenderingAttachmentInfo` 뷰 포맷 일치 확인 |
| `VUID-vkQueueSubmit2-...` Queue family | `VK_SHARING_MODE_EXCLUSIVE` 리소스를 다른 큐 패밀리에서 배리어 없이 사용 | 릴리스/어콰이어 소유권 이전 배리어 추가 또는 동일 큐 패밀리 사용 |

## 5. 자주 쓰는 포맷(`VkFormat`)과 사용 플래그 참조

### 5.1 대표 `VkFormat` 선택 가이드

| 용도 | 권장 `VkFormat` | 비고 |
| --- | --- | --- |
| 스왑체인 컬러(표준) | `VK_FORMAT_B8G8R8A8_SRGB` | 선형 출력 시 하드웨어 sRGB 자동 인코딩 |
| 알베도/디퓨즈 텍스처 | `VK_FORMAT_R8G8B8A8_SRGB` | 색 공간 텍스처는 반드시 SRGB 사용 |
| 노멀/러프니스/메탈릭 텍스처 | `VK_FORMAT_R8G8B8A8_UNORM` | 데이터 텍스처는 감마 보정 없는 UNORM 사용 |
| HDR 오프스크린 렌더 타깃 | `VK_FORMAT_R16G16B16A16_SFLOAT` | Bloom/톤매핑용 부동소수점 컬러 버퍼 |
| 깊이 전용 버퍼/섀도우 맵 | `VK_FORMAT_D32_SFLOAT` | 가장 넓은 정밀도, 지원 여부 확인 권장 |
| 깊이 + 스텐실 버퍼 | `VK_FORMAT_D24_UNORM_S8_UINT` | 스텐실 필요 시 대안(지원 여부 확인) |

### 5.2 대표 버퍼/이미지 사용 플래그

| 리소스 유형 | 권장 Usage 플래그 조합 |
| --- | --- |
| 스테이징 버퍼(CPU→GPU) | `VK_BUFFER_USAGE_TRANSFER_SRC_BIT` |
| 정점 버퍼(GPU 전용) | `VK_BUFFER_USAGE_VERTEX_BUFFER_BIT \| VK_BUFFER_USAGE_TRANSFER_DST_BIT` |
| 인덱스 버퍼(GPU 전용) | `VK_BUFFER_USAGE_INDEX_BUFFER_BIT \| VK_BUFFER_USAGE_TRANSFER_DST_BIT` |
| 컴퓨트 파티클 버퍼 | `VK_BUFFER_USAGE_STORAGE_BUFFER_BIT \| VK_BUFFER_USAGE_VERTEX_BUFFER_BIT \| VK_BUFFER_USAGE_TRANSFER_DST_BIT` |
| 일반 텍스처(Mipmap 포함) | `VK_IMAGE_USAGE_TRANSFER_SRC_BIT \| VK_IMAGE_USAGE_TRANSFER_DST_BIT \| VK_IMAGE_USAGE_SAMPLED_BIT` |
| 깊이/섀도우 맵 | `VK_IMAGE_USAGE_DEPTH_STENCIL_ATTACHMENT_BIT \| VK_IMAGE_USAGE_SAMPLED_BIT` |
| 컴퓨트 후처리 이미지 | `VK_IMAGE_USAGE_STORAGE_BIT \| VK_IMAGE_USAGE_SAMPLED_BIT \| VK_IMAGE_USAGE_TRANSFER_SRC_BIT` |

## 6. 최소 Vulkan 1.3 초기화 체크리스트

새 프로젝트를 세팅할 때 아래 순서대로 점검하면 초기 시행착오를 크게 줄일 수 있습니다.

- [ ] `VkApplicationInfo::apiVersion = VK_API_VERSION_1_3` 지정
- [ ] 디버그 빌드에서 `VK_LAYER_KHRONOS_validation` 및 `VK_EXT_debug_utils` 활성화
- [ ] `VkPhysicalDeviceVulkan13Features`에서 `dynamicRendering = VK_TRUE`, `synchronization2 = VK_TRUE` 활성화
- [ ] 장치 확장 `VK_KHR_swapchain` 활성화
- [ ] `VmaAllocatorCreateInfo::vulkanApiVersion = VK_API_VERSION_1_3` 지정
- [ ] `renderFinished` 세마포어를 스왑체인 이미지 개수만큼 생성
- [ ] `vkResetFences`를 `vkAcquireNextImageKHR` 성공 이후에 호출
- [ ] 셰이더에서 `GLM_FORCE_DEPTH_ZERO_TO_ONE` 및 `proj[1][1] *= -1.0f` 적용
- [ ] 종료 시 `vkDeviceWaitIdle` → 자식 객체/VMA 리소스 해제 → `vmaDestroyAllocator` → `vkDestroyDevice` 순서 준수

## 7. 추천 공식 문서와 학습 자료

- **Vulkan 1.3 Specification** (`registry.khronos.org/vulkan`): 가장 정확한 공식 명세서
- **Vulkan-Tutorial / vkguide.dev**: Dynamic Rendering과 Sync2 기반의 최신 튜토리얼 참고
- **Khronos Vulkan Samples**: Bindless, Compute, Timeline Semaphore 등 기능별 레퍼런스 코드
- **RenderDoc Documentation**: 캡처 및 셰이더 디버깅 기능 가이드

---

📖 [◀ 이전: 18장. 실전 프로젝트: Vulkan 1.3 미니 3D 렌더러](ch18-실전프로젝트Vulkan13미니3D렌더러.md) | [목차](00-목차.md)
