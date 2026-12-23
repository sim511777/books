# 1장. Vulkan 1.3이란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 창(Vulkan SDK/GLFW) ▶](ch02-개발환경설정과첫창.md)

---

현대의 실시간 3D 그래픽스 프로그래밍은 과거와 전혀 다른 출발선에 서 있습니다. 한때 업계 표준으로 군림하던 OpenGL은 드라이버가 수많은 상태를 추측하고 대신 관리해 주는 덕분에 첫 삼각형을 그리기는 쉬웠지만, CPU 오버헤드와 예측 불가능한 프레임 드랍, 멀티스레딩의 한계에 부딪혔습니다. 이에 Khronos Group은 하드웨어의 실제 동작 방식을 가감 없이 드러내고 애플리케이션 개발자에게 완전한 제어권을 부여하는 차세대 크로스플랫폼 API, **Vulkan**을 발표했습니다.

이 책은 레거시 Vulkan 1.0의 장황한 보일러플레이트가 아니라, 현대 GPU 개발의 실질적 기준이 된 **Vulkan 1.3**과 **C++20**을 기반으로 저수준 3D 그래픽스 프로그래밍의 본질을 다룹니다. 이번 장에서는 Vulkan이 왜 탄생했는지, Vulkan 1.0에서 1.3으로 오면서 무엇이 획기적으로 개선되었는지, 그리고 OpenGL·Direct3D 12·Metal과 어떤 차이가 있는지를 명확하게 정리합니다.

---

## 1.1 왜 Vulkan이 필요한가: 암묵적 제어에서 명시적 제어로

### 기존 그래픽스 API(OpenGL)의 구조적 한계

OpenGL은 1990년대 고정 기능 파이프라인 시대에 설계되어 수십 년간 확장을 거듭했습니다. 그 결과 내부적으로 거대한 전역 상태 머신(Global State Machine)이 되었고, 드라이버는 다음과 같은 무거운 작업을 매 프레임 대신 수행해야 했습니다.

- **상태 추적과 유효성 검증**: 애플리케이션이 `glDrawElements`를 호출하는 순간, 드라이버는 현재 바인딩된 버퍼·텍스처·셰이더·블렌드 상태가 유효한지 검사해야 합니다.
- **숨겨진 동기화와 메모리 관리**: GPU가 아직 이전 드로우 콜에서 버퍼를 읽고 있는데 CPU가 새 데이터를 덮어쓰면, 드라이버가 이를 감지해 내부적으로 대기(stall)시키거나 버퍼 복사본을 만듭니다.
- **셰이더 재컴파일**: OpenGL은 런타임에 GLSL 문자열을 파싱하고 컴파일하며, 때로는 드로우 시점에 파이프라인 상태 조합에 맞춰 셰이더를 다시 컴파일해 **셰이더 스터터링(stuttering)**을 일으킵니다.
- **단일 스레드 중심 설계**: 컨텍스트(Context)가 스레드에 종속되므로 멀티코어 CPU를 활용해 여러 스레드에서 동시에 렌더링 명령을 기록하기가 매우 까다롭습니다.

> **참고**: OpenGL에서 "그리기는 쉽지만 빠르게 만들기는 어렵다"고 말하는 이유가 바로 여기에 있습니다. 성능 병목이 내 코드에 있는지 드라이버 내부의 추측 로직에 있는지 파악하기 힘들기 때문입니다.

### 명시적(Explicit) 저수준 GPU 제어의 철학

Vulkan은 정반대의 철학을 택했습니다. **"드라이버는 최대한 얇고 예측 가능하게 유지하고, 어려운 결정과 최적화는 애플리케이션이 직접 책임진다"**는 것입니다.

| 구분 | OpenGL (암묵적) | Vulkan (명시적) |
| --- | --- | --- |
| 오류 검사 | 런타임에 드라이버가 항상 수행 | 개발 시에만 검증 레이어(`Validation Layer`) 활성화 |
| 셰이더 입력 | 런타임에 GLSL 텍스트 파싱 | 사전 컴파일된 바이너리 중간 표현(`SPIR-V`) |
| 렌더링 상태 | 전역 상태 머신에 개별 설정 | 불변 객체(`VkPipeline`)로 사전에 묶어 컴파일 |
| 메모리 관리 | 드라이버가 알아서 할당·이관 | 개발자가 힙/타입을 고르고 직접 할당(`VMA` 활용 가능) |
| 동기화 | 드라이버가 암묵적으로 삽입 | 세마포어·펜스·파이프라인 배리어로 명시적 선언 |
| 멀티스레딩 | 단일 컨텍스트 제약 | 스레드별 커맨드 풀에서 병렬 명령 기록 가능 |

이러한 구조 덕분에 릴리스 빌드에서 드라이버 오버헤드가 극단적으로 줄어들고, 개발자가 원하는 타이밍에 정확하게 메모리와 동기화를 제어할 수 있습니다. 반면 초기 설정 코드가 길고, 작은 실수도 즉시 화면 깨짐이나 크래시(또는 검증 레이어 에러)로 이어진다는 트레이드오프가 있습니다.

---

## 1.2 Vulkan 1.0에서 1.3까지의 진화

많은 입문자가 "Vulkan은 첫 삼각형 하나를 그리는데 1,000줄이 넘는다"며 부담을 느낍니다. 사실 이 악명의 상당 부분은 **Vulkan 1.0** 시절에 설계된 `VkRenderPass`, `VkFramebuffer`, 구형 배리어 API, 필수 기능별 확장 활성화 코드 때문입니다. Vulkan은 1.1, 1.2, 1.3을 거치면서 실무에서 검증된 핵심 확장을 코어(Core)로 편입해 개발자 경험을 대폭 개선했습니다.

### 버전별 핵심 개선 요약

| 버전 | 주요 코어 편입 기능 | 실무에서의 의미 |
| --- | --- | --- |
| **Vulkan 1.0** (2016) | 기본 명시적 API, `VkRenderPass`, SPIR-V 1.0 | 크로스플랫폼 저수준 제어의 기반 마련 |
| **Vulkan 1.1** (2018) | 서브그룹(Subgroup) 연산, 멀티뷰(Multiview), `vkGetPhysicalDeviceFeatures2` | VR/모바일 최적화 및 확장 기능 질의 표준화 |
| **Vulkan 1.2** (2020) | **Timeline Semaphore**, **Buffer Device Address**, **Descriptor Indexing**, `vkCreateRenderPass2` | GPU-CPU/큐 간 동기화 단순화, Bindless 렌더링 기반 확보 |
| **Vulkan 1.3** (2022) | **Dynamic Rendering**, **Synchronization2**, Dynamic State 확장, Shader Demote | RenderPass/Framebuffer 제거, 명확하고 안전한 배리어 API |

이 책에서 **Vulkan 1.3을 기본 타깃**으로 삼는 이유는 분명합니다. 레거시 API를 먼저 배웠다가 나중에 다시 Modern Vulkan으로 고쳐 쓰는 것보다, 처음부터 간결하고 현대적인 표준을 익히는 편이 훨씬 효율적이기 때문입니다.

### Dynamic Rendering: RenderPass의 번거로움 제거

Vulkan 1.0에서는 화면에 무언가를 그리려면 `VkRenderPass`(첨부물과 서브패스의 추상화)와 `VkFramebuffer`(실제 `VkImageView` 묶음)를 미리 생성하고, 파이프라인을 만들 때도 어떤 `VkRenderPass`와 호환될지 지정해야 했습니다. 씬 구조가 조금만 바뀌어도 조합이 폭발하는 문제가 있었죠.

Vulkan 1.3의 **Dynamic Rendering**을 사용하면 `VkRenderPass`와 `VkFramebuffer`를 전혀 만들지 않고, 커맨드 버퍼를 기록하는 시점에 곧바로 컬러/깊이 첨부물을 지정할 수 있습니다.

```cpp
// Vulkan 1.3 Dynamic Rendering 개념 예시 (6장에서 상세 구현)
VkRenderingAttachmentInfo colorAttachment{};
colorAttachment.sType = VK_STRUCTURE_TYPE_RENDERING_ATTACHMENT_INFO;
colorAttachment.imageView = swapchainImageViews[imageIndex];
colorAttachment.imageLayout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL;
colorAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
colorAttachment.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
colorAttachment.clearValue.color = {{0.05f, 0.08f, 0.14f, 1.0f}};

VkRenderingInfo renderingInfo{};
renderingInfo.sType = VK_STRUCTURE_TYPE_RENDERING_INFO;
renderingInfo.renderArea = {{0, 0}, swapchainExtent};
renderingInfo.layerCount = 1;
renderingInfo.colorAttachmentCount = 1;
renderingInfo.pColorAttachments = &colorAttachment;

vkCmdBeginRendering(cmd, &renderingInfo);
// 이곳에서 파이프라인 바인딩 및 드로우 콜 수행
vkCmdEndRendering(cmd);
```

코드만 보아도 직관적입니다. "이 이미지 뷰를 초기화(`CLEAR`)해서 컬러 타깃으로 쓰고, 끝나면 저장(`STORE`)하겠다"는 의도가 한눈에 들어옵니다.

> **참고**: 모바일 타일 기반 GPU(TBDR)에서 복잡한 서브패스 병합이 꼭 필요한 특수한 경우를 제외하면, 데스크톱·콘솔·최신 모바일 렌더러의 대부분은 Dynamic Rendering으로 깔끔하게 설계합니다.

### Synchronization2: 더 안전하고 읽기 쉬운 배리어

Vulkan에서 이미지 레이아웃을 전환하거나 메모리 가시성(visibility)을 보장할 때는 배리어(Barrier)를 사용합니다. 구형 `vkCmdPipelineBarrier`는 `srcStageMask`와 `dstStageMask`를 배리어 전체에 한 번만 지정하고, 32비트 플래그의 한계 때문에 새로운 파이프라인 스테이지를 추가하기 어려웠습니다.

Vulkan 1.3의 **Synchronization2**는 `vkCmdPipelineBarrier2`와 `VkImageMemoryBarrier2`를 도입해 **64비트 스테이지/액세스 마스크**를 제공하고, 각 배리어마다 개별적으로 소스/목적지 스테이지를 명시할 수 있도록 개선했습니다. 덕분에 GPU 동기화 버그가 줄어들고 코드의 의도가 훨씬 선명해집니다.

```cpp
// Vulkan 1.3 Synchronization2 이미지 레이아웃 전환 개념 예시
VkImageMemoryBarrier2 barrier{};
barrier.sType = VK_STRUCTURE_TYPE_IMAGE_MEMORY_BARRIER_2;
barrier.srcStageMask = VK_PIPELINE_STAGE_2_TOP_OF_PIPE_BIT;
barrier.srcAccessMask = VK_ACCESS_2_NONE;
barrier.dstStageMask = VK_PIPELINE_STAGE_2_COLOR_ATTACHMENT_OUTPUT_BIT;
barrier.dstAccessMask = VK_ACCESS_2_COLOR_ATTACHMENT_WRITE_BIT;
barrier.oldLayout = VK_IMAGE_LAYOUT_UNDEFINED;
barrier.newLayout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL;
barrier.image = swapchainImages[imageIndex];
barrier.subresourceRange = {VK_IMAGE_ASPECT_COLOR_BIT, 0, 1, 0, 1};

VkDependencyInfo depInfo{};
depInfo.sType = VK_STRUCTURE_TYPE_DEPENDENCY_INFO;
depInfo.imageMemoryBarrierCount = 1;
depInfo.pImageMemoryBarriers = &barrier;

vkCmdPipelineBarrier2(cmd, &depInfo);
```

### Extended Dynamic State와 기타 편의 기능

파이프라인을 수백 개씩 복제하는 주범이었던 상태들(컬링 모드, 프론트 페이스, 토폴로지, 깊이 테스트/쓰기 켜고 끄기 등)을 Vulkan 1.3에서는 커맨드 버퍼 기록 시점에 동적으로 바꿀 수 있습니다. 따라서 파이프라인 객체 수를 획기적으로 줄이고 셰이더 컴파일 시간을 단축할 수 있습니다.

---

## 1.3 주요 그래픽스 API 비교: Vulkan, Direct3D 12, Metal, OpenGL

실무에서 그래픽스 API를 선택할 때는 플랫폼 지원, 생태계, 학습 난이도, 유지보수 비용을 함께 고려합니다. 아래 표는 현재 널리 쓰이는 4대 그래픽스 API를 비교한 것입니다.

| 항목 | Vulkan 1.3 | Direct3D 12 | Metal 3 | OpenGL 4.6 |
| --- | --- | --- | --- | --- |
| 지원 플랫폼 | Windows, Linux, Android (macOS는 MoltenVK) | Windows, Xbox | macOS, iOS, iPadOS | Windows, Linux (macOS는 4.1에서 중단) |
| 설계 세대 | 명시적 저수준 | 명시적 저수준 | 명시적·중간 수준 | 암묵적 고수준 |
| 셰이더 언어/IR | GLSL/HLSL → SPIR-V | HLSL → DXIL | MSL (Metal Shading Language) | GLSL (텍스트) |
| 디버깅 도구 | RenderDoc, Nsight, Validation Layer | PIX, RenderDoc, Debug Layer | Xcode Metal Debugger | RenderDoc, Nsight |
| 난이도 | 높음 (1.3에서 상당히 완화) | 높음 | 보통 | 낮음 |

Vulkan의 가장 큰 강점은 **단일 코드베이스로 Windows, Linux, Android(그리고 MoltenVK를 통한 macOS)**를 모두 아우를 수 있다는 점입니다. 또한 Vulkan을 제대로 이해하면 Direct3D 12나 Metal로 옮겨갈 때도 개념이 1:1로 대응되므로(커맨드 큐, 커맨드 버퍼, 펜스/세마포어, 파이프라인 상태 객체, 디스크립터 힙 등) 전이 학습 비용이 매우 낮습니다.

### OpenGL/D3D12 경험자를 위한 멘탈 모델 전환

이미 다른 API를 접해 보았다면 다음 대응 관계를 먼저 머릿속에 그려두면 1부~2부가 훨씬 수월합니다.

- **OpenGL `Context`** → Vulkan에서는 `VkInstance` + `VkDevice` + `VkQueue`로 역할이 분리됩니다.
- **OpenGL `VAO` + 셰이더 프로그램 + 블렌드/깊이 상태** → Vulkan에서는 불변 객체 `VkPipeline` 하나로 합쳐집니다.
- **OpenGL `glDraw*` 즉시 호출** → Vulkan에서는 `VkCommandBuffer`에 명령을 기록한 뒤 `vkQueueSubmit2`로 GPU에 제출합니다.
- **D3D12 `ID3D12CommandList`** → Vulkan `VkCommandBuffer`와 같은 역할입니다.
- **D3D12 `Root Signature`** → Vulkan `VkPipelineLayout`과 대응합니다.

---

## 1.4 Vulkan 애플리케이션의 전체 렌더링 흐름 미리보기

2장부터 세부 구현에 들어가기 전에, 한 장의 이미지가 모니터에 출력되기까지 Vulkan이 어떤 단계를 거치는지 큰 그림을 살펴봅시다.

1. **초기화 단계 (앱 시작 시 1회)**
   - `VkInstance` 생성 및 검증 레이어 연결 (3장)
   - OS 창과 연결된 `VkSurfaceKHR` 생성 (4장)
   - 적합한 GPU(`VkPhysicalDevice`) 선택 및 논리 장치(`VkDevice`)와 큐(`VkQueue`) 생성 (3장)
   - 화면 표시용 이미지 묶음(`VkSwapchainKHR`)과 `VkImageView` 생성 (4장)
   - SPIR-V 셰이더 모듈(`VkShaderModule`), 파이프라인 레이아웃(`VkPipelineLayout`), 그래픽스 파이프라인(`VkPipeline`) 생성 (5~7장)
   - 커맨드 풀(`VkCommandPool`), 커맨드 버퍼(`VkCommandBuffer`), 동기화 객체(`VkFence`, `VkSemaphore`) 생성 (8장)
2. **프레임 루프 단계 (매 프레임 반복)**
   - GPU가 이전 프레임 작업을 마쳤는지 `vkWaitForFences`로 대기
   - 스왑체인에서 그릴 수 있는 빈 이미지 인덱스 획득 (`vkAcquireNextImageKHR`)
   - 커맨드 버퍼 초기화 및 기록 시작
   - Sync2 배리어로 이미지 레이아웃을 `COLOR_ATTACHMENT_OPTIMAL`로 전환
   - `vkCmdBeginRendering` → 파이프라인 바인딩 → 정점/디스크립터 바인딩 → `vkCmdDraw*` → `vkCmdEndRendering`
   - Sync2 배리어로 이미지 레이아웃을 `PRESENT_SRC_KHR`로 전환
   - 커맨드 버퍼 기록 종료 후 큐에 제출 (`vkQueueSubmit2`)
   - 화면 출력 요청 (`vkQueuePresentKHR`)
3. **정리 단계 (앱 종료 시 1회)**
   - `vkDeviceWaitIdle`로 GPU 작업이 완전히 끝날 때까지 대기
   - 생성한 역순으로 모든 Vulkan 객체 파괴 (`vkDestroy*`)

> **참고**: Vulkan은 C API이므로 생성(`vkCreate*`)과 파괴(`vkDestroy*`)가 항상 쌍을 이룹니다. 이 책에서는 C++20의 **RAII(Resource Acquisition Is Initialization)** 패턴과 소멸자(또는 `vk::Unique*`)를 적극 활용해 메모리 누수와 파괴 순서 버그를 원천 차단합니다.

---

## 1.5 이 책의 코드 스타일과 C++20 활용 전략

Vulkan은 기본적으로 C99 스타일의 API(`vulkan/vulkan.h`)이지만, C++20과 함께 사용하면 놀라울 정도로 깔끔하고 안전하게 다룰 수 있습니다. 이 책에서는 다음과 같은 원칙으로 예제를 작성합니다.

1. **기본은 표준 C API(`vulkan.h`)로 원리를 투명하게 설명**합니다. 그래야 공식 스펙 문서, Khronos 예제, 검증 레이어 메시지, RenderDoc 출력과 이름·필드가 정확히 일치합니다.
2. **C++20의 강력한 표현력**을 적극 활용합니다.
   - `std::span`으로 버퍼·배열을 안전하게 전달
   - `std::optional`로 GPU 선택 결과나 큐 패밀리 인덱스 표현
   - `std::vector`, `std::array`로 동적/정적 컨테이너 관리
   - `[[nodiscard]]`로 오류 코드 누락 방지
   - Designated Initializer(지정 초기화)를 통한 가독성 높은 구조체 초기화
3. **오류 검사 매크로/헬퍼 함수**를 일관되게 사용해 `VkResult`를 절대 무시하지 않습니다.

간단한 C++20 기반 `VkResult` 검사 유틸리티 예시를 살펴보겠습니다.

```cpp
#include <vulkan/vulkan.h>
#include <source_location>
#include <stdexcept>
#include <string>

inline const char* vkResultToString(VkResult result) noexcept
{
    switch (result)
    {
    case VK_SUCCESS: return "VK_SUCCESS";
    case VK_NOT_READY: return "VK_NOT_READY";
    case VK_TIMEOUT: return "VK_TIMEOUT";
    case VK_SUBOPTIMAL_KHR: return "VK_SUBOPTIMAL_KHR";
    case VK_ERROR_OUT_OF_HOST_MEMORY: return "VK_ERROR_OUT_OF_HOST_MEMORY";
    case VK_ERROR_OUT_OF_DEVICE_MEMORY: return "VK_ERROR_OUT_OF_DEVICE_MEMORY";
    case VK_ERROR_INITIALIZATION_FAILED: return "VK_ERROR_INITIALIZATION_FAILED";
    case VK_ERROR_DEVICE_LOST: return "VK_ERROR_DEVICE_LOST";
    case VK_ERROR_LAYER_NOT_PRESENT: return "VK_ERROR_LAYER_NOT_PRESENT";
    case VK_ERROR_EXTENSION_NOT_PRESENT: return "VK_ERROR_EXTENSION_NOT_PRESENT";
    case VK_ERROR_INCOMPATIBLE_DRIVER: return "VK_ERROR_INCOMPATIBLE_DRIVER";
    case VK_ERROR_SURFACE_LOST_KHR: return "VK_ERROR_SURFACE_LOST_KHR";
    case VK_ERROR_OUT_OF_DATE_KHR: return "VK_ERROR_OUT_OF_DATE_KHR";
    default: return "VK_RESULT_UNKNOWN";
    }
}

inline void vkCheck(
    VkResult result,
    const char* expr,
    std::source_location loc = std::source_location::current())
{
    if (result != VK_SUCCESS)
    {
        throw std::runtime_error(
            std::string("Vulkan 오류 [") + vkResultToString(result) +
            "] (" + expr + ") at " + loc.file_name() + ":" + std::to_string(loc.line()));
    }
}

#define VK_CHECK(expr) vkCheck((expr), #expr)
```

> **참고**: `VK_SUBOPTIMAL_KHR`나 `VK_ERROR_OUT_OF_DATE_KHR`처럼 스왑체인 재생성으로 정상 복구할 수 있는 결과 코드는 `VK_CHECK`로 예외를 던지지 않고, 4장과 8장에서 설명할 것처럼 반환값을 직접 분기해 처리합니다.

### Vulkan 핸들의 종류: Dispatchable vs Non-Dispatchable

Vulkan API를 읽다 보면 모든 객체가 `VkInstance`, `VkBuffer`, `VkImage`처럼 `Vk`로 시작하는 핸들로 표현됩니다. 내부적으로는 두 종류로 나뉩니다.

| 구분 | 예시 | 특징 |
| --- | --- | --- |
| **Dispatchable Handle** | `VkInstance`, `VkPhysicalDevice`, `VkDevice`, `VkQueue`, `VkCommandBuffer` | 항상 포인터 크기(64비트). 레이어가 호출을 가로챌 수 있도록 내부 디스패치 테이블을 가리킴 |
| **Non-Dispatchable Handle** | `VkBuffer`, `VkImage`, `VkImageView`, `VkPipeline`, `VkSemaphore`, `VkFence` | 항상 **64비트 정수**(`uint64_t`). 32비트 환경에서도 64비트로 정의됨 |

이 차이를 알고 있으면 `std::vector`나 해시맵(`std::unordered_map`)의 키로 핸들을 저장하거나, 초기화되지 않은 핸들을 `VK_NULL_HANDLE`로 비교할 때 혼란을 피할 수 있습니다.

C++20의 `std::source_location`을 사용하면 어떤 파일의 몇 번째 줄에서 어떤 Vulkan 호출이 실패했는지 예외 메시지에 자동으로 기록됩니다. 매크로의 역할을 최소화하면서도 디버깅 생산성을 크게 끌어올릴 수 있는 실전 기법입니다.

### C++20 Designated Initializer와 `sType` 주의사항

Vulkan의 거의 모든 설정 구조체는 첫 번째 필드가 `sType`이며, 두 번째 필드가 `pNext`입니다. C++20의 지정 초기자를 사용하면 명시적으로 필드를 지정해 가독성을 높일 수 있고, 빠진 필드는 자동으로 `0` 또는 `nullptr`로 초기화됩니다.

```cpp
// C++20 지정 초기화 예시 (선언 순서대로 작성해야 함)
VkApplicationInfo appInfo{
    .sType = VK_STRUCTURE_TYPE_APPLICATION_INFO,
    .pNext = nullptr,
    .pApplicationName = "Vulkan 1.3 Renderer",
    .applicationVersion = VK_MAKE_API_VERSION(0, 1, 0, 0),
    .pEngineName = "No Engine",
    .engineVersion = VK_MAKE_API_VERSION(0, 1, 0, 0),
    .apiVersion = VK_API_VERSION_1_3,
};
```

> **주의**: C++20 지정 초기화는 C99와 달리 **구조체에 선언된 필드 순서**를 반드시 지켜야 합니다. 순서를 바꾸면 컴파일 오류가 발생하므로, 순서를 외우기보다 IDE의 자동완성이나 기본 생성(`VkApplicationInfo appInfo{}; appInfo.sType = ...;`) 방식 중 프로젝트에 맞는 스타일을 일관되게 선택하세요.

---

## 1.6 Vulkan 학습 시 자주 겪는 오해와 마음가짐

처음 Vulkan을 공부할 때 가장 많이 하는 오해 몇 가지를 짚고 넘어가겠습니다.

1. **"Vulkan 코드는 무조건 느려도 내가 직접 짜면 빠르다?"**
   - 그렇지 않습니다. Vulkan은 성능이 아니라 **성능을 낼 수 있는 제어권**을 줍니다. 매 프레임 버퍼를 새로 할당하거나 모든 배리어에 `ALL_COMMANDS`를 넣으면 오히려 OpenGL보다 훨씬 느려집니다.
2. **"검증 레이어(Validation Layer)는 귀찮으니 꺼두고 싶다?"**
   - 절대 금물입니다. 검증 레이어는 드라이버가 생략한 수천 가지 규칙 검사를 개발 중에 대신해 주는 **가장 강력한 선생님**입니다. 경고가 하나라도 남아 있다면 반드시 원인을 해결하고 다음 장으로 넘어가세요.
3. **"Vulkan의 모든 구조체 필드를 외워야 한다?"**
   - 그럴 필요 없습니다. 각 객체의 **역할, 수명(생성/파괴 시점), 그리고 상호 의존 관계**를 이해하는 것이 핵심입니다. 세부 필드는 부록의 요약표와 IDE 자동완성, Vulkan 공식 스펙 문서를 참고하면 충분합니다.

이제 다음 장에서는 실제로 **LunarG Vulkan SDK**, **CMake**, **GLFW**, **검증 레이어**를 설치하고, C++20 프로젝트에서 Vulkan 1.3 환경이 정상적으로 동작하는 첫 창을 띄워 보겠습니다.

---

## 요약

- OpenGL은 드라이버가 상태 추적·메모리 관리·동기화를 대신 수행하는 **암묵적 API**인 반면, Vulkan은 개발자가 명시적으로 제어해 예측 가능한 고성능과 멀티스레딩 효율을 얻는 **명시적 저수준 API**입니다.
- **Vulkan 1.3**은 레거시 1.0의 복잡성을 크게 줄인 **Dynamic Rendering**(`VkRenderPass`/`VkFramebuffer` 대체), **Synchronization2**(64비트 스테이지/액세스 마스크와 명확한 배리어), 확장 동적 상태를 코어 표준으로 제공합니다.
- Vulkan은 **Windows, Linux, Android(및 MoltenVK 기반 macOS)**를 지원하는 유일한 현대 크로스플랫폼 저수준 그래픽스 API이며, 개념이 Direct3D 12·Metal과 1:1로 대응해 확장성이 뛰어납니다.
- Vulkan의 초기화와 프레임 루프는 길어 보이지만 **초기화 → 커맨드 기록/제출/프레젠트 → 역순 정리**라는 명확한 계층 구조를 따릅니다.
- C++20의 RAII, `std::source_location`, `std::span`, 지정 초기자와 `VK_CHECK` 헬퍼를 결합하면 안전하고 읽기 쉬운 Vulkan 코드를 작성할 수 있습니다.

---

## 연습문제

1. OpenGL에서 드로우 콜 직전에 발생할 수 있는 "드라이버의 암묵적 작업" 3가지를 들고, Vulkan이 이를 어떻게 해결하는지 설명해 보세요.
2. Vulkan 1.0의 `VkRenderPass`/`VkFramebuffer` 방식과 비교할 때, Vulkan 1.3의 **Dynamic Rendering**이 갖는 장점 2가지와 여전히 `VkRenderPass`가 고려될 수 있는 예외 상황 1가지를 조사해 정리해 보세요.
3. Vulkan 1.3의 **Synchronization2**에서 배리어 API가 구형 `vkCmdPipelineBarrier`보다 안전하고 명확해진 이유를 스테이지/액세스 마스크 관점에서 서술해 보세요.
4. Direct3D 12 또는 OpenGL의 개념 중 `Context`, `Root Signature`, `ID3D12CommandList`, `VAO + Shader Program`에 해당하는 Vulkan 객체를 각각 짝지어 보세요.
5. 본문의 `vkCheck` 헬퍼 함수를 확장해 `VK_ERROR_OUT_OF_DATE_KHR`나 `VK_SUBOPTIMAL_KHR`처럼 복구 가능한 코드가 들어왔을 때 예외를 던지지 않고 호출자에게 bool 값으로 알리는 `vkCheckSwapchain(VkResult)` 유틸리티를 설계해 보세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 창(Vulkan SDK/GLFW) ▶](ch02-개발환경설정과첫창.md)
