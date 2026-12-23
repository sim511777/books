# 17장. Bindless 개요, 멀티스레딩과 RenderDoc 디버깅

📖 [◀ 이전: 16장. 컴퓨트 셰이더와 타임라인 세마포어](ch16-컴퓨트셰이더와타임라인세마포어.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: Vulkan 1.3 미니 3D 렌더러 ▶](ch18-실전프로젝트Vulkan13미니3D렌더러.md)

---

씬에 등장하는 오브젝트와 텍스처가 수십 개를 넘어 수천 개로 늘어나면, 기존의 "오브젝트마다 디스크립터 셋을 바인딩하고 드로우 콜을 호출"하는 방식은 CPU 오버헤드가 빠르게 커집니다. 또한 단일 스레드에서 모든 커맨드 버퍼를 기록하다 보면 멀티코어 CPU의 성능을 제대로 활용하지 못하게 됩니다. 여기에 렌더링 결과가 검은 화면으로 나오거나 텍스처가 깨질 때, 눈으로 코드만 들여다보며 원인을 찾는 것은 매우 비효율적입니다.

이 장에서는 현대 게임 엔진과 Vulkan 1.3 렌더러에서 폭넓게 쓰이는 세 가지 실전 기법인 **Bindless 렌더링(Descriptor Indexing)**, **멀티스레딩 커맨드 버퍼 기록**, 그리고 **`VK_EXT_debug_utils` 라벨을 활용한 RenderDoc 디버깅**을 정리해 보겠습니다.

## 1. Bindless 렌더링 개요 (Descriptor Indexing)

전통적인(Bindful) 렌더링에서는 재질이 바뀔 때마다 `vkCmdBindDescriptorSets`를 호출합니다. 반면 **Bindless(바인드리스) 렌더링**에서는 프레임 시작 시 거대한 텍스처(또는 버퍼) 디스크립터 배열을 **단 한 번** 바인딩하고, 각 드로우 콜은 푸시 상수나 인스턴스 버퍼로 **"몇 번 인덱스의 텍스처를 쓸지"** 정수 번호만 셰이더에 넘깁니다.

| 비교 항목 | 전통적 방식(Bindful) | Bindless 방식(Descriptor Indexing) |
| --- | --- | --- |
| 디스크립터 셋 바인딩 | 재질/오브젝트마다 반복 호출 | 프레임당 사실상 1회 바인딩 |
| 텍스처 추가 시 | 새 셋 할당 및 레이아웃 고민 | 배열의 빈 슬롯만 업데이트 |
| 드로우 배칭 / Indirect Draw | 재질 변경 때문에 배칭이 끊김 | 재질이 달라도 한 번에 배칭 가능 |
| GPU 요구사항 | Vulkan 1.0 | Vulkan 1.2+ `descriptorIndexing` |

### 1.1 필요한 Vulkan 1.2/1.3 피처 활성화

Vulkan 1.3에서는 Descriptor Indexing이 코어(Vulkan 1.2 승격) 기능이므로, 논리 장치 생성 시 `VkPhysicalDeviceVulkan12Features`에서 다음 필드를 활성화합니다.

```cpp
VkPhysicalDeviceVulkan12Features features12{};
features12.sType = VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_VULKAN_1_2_FEATURES;
features12.descriptorIndexing = VK_TRUE;
features12.runtimeDescriptorArray = VK_TRUE;
features12.descriptorBindingPartiallyBound = VK_TRUE;
features12.descriptorBindingVariableDescriptorCount = VK_TRUE;
features12.descriptorBindingSampledImageUpdateAfterBind = VK_TRUE;
features12.shaderSampledImageArrayNonUniformIndexing = VK_TRUE;
```

각 플래그의 의미는 다음과 같습니다.

- **`descriptorBindingPartiallyBound`**: 배열 크기(예: 1024)보다 적은 수의 텍스처만 채워져 있어도 검증 오류가 발생하지 않도록 허용합니다(단, 셰이더가 실제로 비어 있는 슬롯을 읽지 않아야 합니다).
- **`descriptorBindingSampledImageUpdateAfterBind`**: 커맨드 버퍼에 디스크립터 셋을 이미 바인딩한 뒤에도, GPU가 사용하지 않는 슬롯을 동적으로 갱신할 수 있게 합니다.
- **`shaderSampledImageArrayNonUniformIndexing`**: 같은 워프/웨이브프론트 안의 서로 다른 픽셀이 서로 다른 텍스처 인덱스를 참조할 수 있게 합니다.

### 1.2 Bindless 디스크립터 셋 레이아웃과 풀

레이아웃과 풀 생성 시 `UPDATE_AFTER_BIND` 플래그를 함께 지정해야 합니다.

```cpp
constexpr uint32_t kMaxBindlessTextures = 1024;

VkDescriptorSetLayoutBinding textureBinding{};
textureBinding.binding = 0;
textureBinding.descriptorType = VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER;
textureBinding.descriptorCount = kMaxBindlessTextures;
textureBinding.stageFlags = VK_SHADER_STAGE_FRAGMENT_BIT;

VkDescriptorBindingFlags bindingFlags =
    VK_DESCRIPTOR_BINDING_PARTIALLY_BOUND_BIT |
    VK_DESCRIPTOR_BINDING_UPDATE_AFTER_BIND_BIT;

VkDescriptorSetLayoutBindingFlagsCreateInfo flagsInfo{};
flagsInfo.sType = VK_STRUCTURE_TYPE_DESCRIPTOR_SET_LAYOUT_BINDING_FLAGS_CREATE_INFO;
flagsInfo.bindingCount = 1;
flagsInfo.pBindingFlags = &bindingFlags;

VkDescriptorSetLayoutCreateInfo layoutInfo{};
layoutInfo.sType = VK_STRUCTURE_TYPE_DESCRIPTOR_SET_LAYOUT_CREATE_INFO;
layoutInfo.pNext = &flagsInfo;
layoutInfo.flags = VK_DESCRIPTOR_SET_LAYOUT_CREATE_AFTER_BIND_POOL_BIT;
layoutInfo.bindingCount = 1;
layoutInfo.pBindings = &textureBinding;

VkDescriptorSetLayout bindlessLayout = VK_NULL_HANDLE;
vkCreateDescriptorSetLayout(device, &layoutInfo, nullptr, &bindlessLayout);
```

디스크립터 풀(`VkDescriptorPoolCreateInfo`)에도 `VK_DESCRIPTOR_POOL_CREATE_UPDATE_AFTER_BIND_BIT` 플래그를 반드시 넣어야 합니다. 이후 새 텍스처가 로드되면 `vkUpdateDescriptorSets`로 `dstArrayElement = textureIndex` 슬롯에 텍스처와 샘플러를 기록하면 끝입니다.

### 1.3 GLSL에서의 Non-Uniform 인덱싱

GLSL 셰이더에서 드로우마다 달라지는 인덱스로 텍스처 배열을 샘플링할 때는 `GL_EXT_nonuniform_qualifier` 확장과 `nonuniformEXT()`를 사용해야 합니다. 그렇지 않으면 일부 GPU에서 서로 다른 픽셀의 텍스처 핸들이 섞여 화면이 깨질 수 있습니다.

```glsl
#version 460
#extension GL_EXT_nonuniform_qualifier : require

layout(set = 1, binding = 0) uniform sampler2D globalTextures[];

layout(push_constant) uniform DrawPushConstants {
    mat4 model;
    uint albedoIndex;
    uint normalIndex;
} pc;

layout(location = 0) in vec2 inUV;
layout(location = 0) out vec4 outColor;

void main() {
    vec4 albedo = texture(globalTextures[nonuniformEXT(pc.albedoIndex)], inUV);
    outColor = albedo;
}
```

> **참고**: 모든 드로우 콜에서 푸시 상수로 인덱스만 바꿔 주면 되므로, 씬 전체가 서로 다른 수백 장의 텍스처를 쓰더라도 `vkCmdBindDescriptorSets`는 프레임당 한 번만 호출하면 됩니다.

## 2. 멀티스레딩 커맨드 버퍼 기록

OpenGL은 컨텍스트가 단일 스레드에 묶여 있어 병렬 드로우 호출이 거의 불가능했습니다. 반면 Vulkan은 설계 단계부터 멀티스레드 커맨드 기록을 염두에 두고 만들어졌습니다. 다만 반드시 지켜야 할 **외부 동기화(External Synchronization)** 규칙이 있습니다.

### 2.1 핵심 스레드 안전 규칙

1. **`VkCommandPool`은 스레드당 하나씩(Per-Thread)** 생성해야 합니다. 같은 `VkCommandPool`에서 동시에 두 스레드가 커맨드 버퍼를 할당하거나 기록하면 즉시 데이터 레이스가 발생합니다.
2. **`VkQueue` 제출(`vkQueueSubmit2`, `vkQueuePresentKHR`)**은 스레드 안전하지 않습니다. 보통 모든 워커 스레드의 기록이 끝난 뒤 메인 스레드(렌더 스레드) 한 곳에서 제출하거나, 뮤텍스로 보호해야 합니다.
3. 파이프라인, 셰이더 모듈, 버퍼, 이미지 등 읽기 전용으로 참조하는 객체는 여러 스레드에서 동시에 바인딩해도 안전합니다.

### 2.2 Dynamic Rendering과 세컨더리 커맨드 버퍼

메인 스레드의 프라이머리 커맨드 버퍼(`VK_COMMAND_BUFFER_LEVEL_PRIMARY`)가 `vkCmdBeginRendering`을 연 상태에서, 여러 워커 스레드가 각자 **세컨더리 커맨드 버퍼(`VK_COMMAND_BUFFER_LEVEL_SECONDARY`)**에 드로우 콜을 병렬 기록하고, 마지막에 메인 스레드가 `vkCmdExecuteCommands`로 합칠 수 있습니다.

Vulkan 1.3 Dynamic Rendering에서는 `VkCommandBufferInheritanceInfo`의 `pNext` 체인에 **`VkCommandBufferInheritanceRenderingInfo`**를 연결하여 현재 렌더링 패스의 포맷 정보를 알려 주어야 합니다.

```cpp
struct WorkerContext {
    VkCommandPool pool = VK_NULL_HANDLE;
    VkCommandBuffer secondaryCmd = VK_NULL_HANDLE;
};

void recordSecondaryChunk(
    const WorkerContext& worker,
    VkFormat colorFormat,
    VkFormat depthFormat,
    VkPipeline pipeline,
    VkPipelineLayout layout,
    std::span<const DrawItem> items)
{
    vkResetCommandPool(device, worker.pool, 0);

    VkCommandBufferInheritanceRenderingInfo renderingInheritance{};
    renderingInheritance.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_INHERITANCE_RENDERING_INFO;
    renderingInheritance.colorAttachmentCount = 1;
    renderingInheritance.pColorAttachmentFormats = &colorFormat;
    renderingInheritance.depthAttachmentFormat = depthFormat;
    renderingInheritance.rasterizationSamples = VK_SAMPLE_COUNT_1_BIT;

    VkCommandBufferInheritanceInfo inheritance{};
    inheritance.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_INHERITANCE_INFO;
    inheritance.pNext = &renderingInheritance;

    VkCommandBufferBeginInfo beginInfo{};
    beginInfo.sType = VK_STRUCTURE_TYPE_COMMAND_BUFFER_BEGIN_INFO;
    beginInfo.flags = VK_COMMAND_BUFFER_USAGE_ONE_TIME_SUBMIT_BIT
                    | VK_COMMAND_BUFFER_USAGE_RENDER_PASS_CONTINUE_BIT;
    beginInfo.pInheritanceInfo = &inheritance;

    vkBeginCommandBuffer(worker.secondaryCmd, &beginInfo);
    vkCmdBindPipeline(worker.secondaryCmd, VK_PIPELINE_BIND_POINT_GRAPHICS, pipeline);

    for (const auto& item : items) {
        vkCmdPushConstants(worker.secondaryCmd, layout, VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT,
                           0, sizeof(DrawPushConstants), &item.pc);
        vkCmdBindVertexBuffers(worker.secondaryCmd, 0, 1, &item.vertexBuffer, &item.vertexOffset);
        vkCmdBindIndexBuffer(worker.secondaryCmd, item.indexBuffer, item.indexOffset, VK_INDEX_TYPE_UINT32);
        vkCmdDrawIndexed(worker.secondaryCmd, item.indexCount, 1, 0, 0, 0);
    }

    vkEndCommandBuffer(worker.secondaryCmd);
}
```

### 2.3 C++20 `std::jthread`로 병렬 기록 후 실행

```cpp
std::vector<VkCommandBuffer> recordedCmds(workers.size());
{
    std::vector<std::jthread> threads;
    threads.reserve(workers.size());

    const size_t chunkSize = (allItems.size() + workers.size() - 1) / workers.size();
    for (size_t i = 0; i < workers.size(); ++i) {
        size_t begin = i * chunkSize;
        size_t end = std::min(begin + chunkSize, allItems.size());
        if (begin >= end) break;

        recordedCmds[i] = workers[i].secondaryCmd;
        threads.emplace_back([&, i, begin, end] {
            recordSecondaryChunk(
                workers[i], colorFormat, depthFormat, pipeline, layout,
                std::span(allItems).subspan(begin, end - begin));
        });
    }
} // std::jthread 소멸 시 모든 워커 자동 join

// 메인 스레드: Dynamic Rendering 내부에서 세컨더리 커맨드 버퍼 일괄 실행
VkRenderingInfo renderingInfo{};
// ... (생략) ...
renderingInfo.flags = VK_RENDERING_CONTENTS_SECONDARY_COMMAND_BUFFERS_BIT;

vkCmdBeginRendering(primaryCmd, &renderingInfo);
vkCmdExecuteCommands(primaryCmd, static_cast<uint32_t>(recordedCmds.size()), recordedCmds.data());
vkCmdEndRendering(primaryCmd);
```

`renderingInfo.flags`에 **`VK_RENDERING_CONTENTS_SECONDARY_COMMAND_BUFFERS_BIT`**를 반드시 지정해야 한다는 점과, 프라이머리 커맨드 버퍼에서 세컨더리 실행 중에는 직접 `vkCmdDraw`를 섞어 쓸 수 없다는 점을 기억해 두세요.

## 3. `VK_EXT_debug_utils`로 객체 이름과 라벨 붙이기

RenderDoc 같은 GPU 디버거를 열었을 때 `Image 1284`, `CommandBuffer 47` 같은 숫자만 보이면 어느 리소스인지 알기 어렵습니다. 인스턴스 확장 `VK_EXT_debug_utils`를 활성화하면 Vulkan 객체에 사람이 읽기 쉬운 이름을 붙이고, 커맨드 버퍼 구간을 계층적으로 묶어 색상 라벨로 표시할 수 있습니다.

### 3.1 함수 포인터 로드와 객체 이름 지정

`VK_EXT_debug_utils`는 확장 함수이므로 `vkGetInstanceProcAddr`로 함수 포인터를 로드합니다.

```cpp
class DebugUtils {
public:
    void init(VkInstance instance) {
        m_setObjectName = reinterpret_cast<PFN_vkSetDebugUtilsObjectNameEXT>(
            vkGetInstanceProcAddr(instance, "vkSetDebugUtilsObjectNameEXT"));
        m_cmdBeginLabel = reinterpret_cast<PFN_vkCmdBeginDebugUtilsLabelEXT>(
            vkGetInstanceProcAddr(instance, "vkCmdBeginDebugUtilsLabelEXT"));
        m_cmdEndLabel = reinterpret_cast<PFN_vkCmdEndDebugUtilsLabelEXT>(
            vkGetInstanceProcAddr(instance, "vkCmdEndDebugUtilsLabelEXT"));
    }

    template <typename HandleT>
    void setName(VkDevice device, VkObjectType type, HandleT handle, const char* name) const {
        if (!m_setObjectName) return;
        VkDebugUtilsObjectNameInfoEXT info{};
        info.sType = VK_STRUCTURE_TYPE_DEBUG_UTILS_OBJECT_NAME_INFO_EXT;
        info.objectType = type;
        info.objectHandle = reinterpret_cast<uint64_t>(handle);
        info.pObjectName = name;
        m_setObjectName(device, &info);
    }

    void beginLabel(VkCommandBuffer cmd, const char* name, std::array<float, 4> color) const {
        if (!m_cmdBeginLabel) return;
        VkDebugUtilsLabelEXT label{};
        label.sType = VK_STRUCTURE_TYPE_DEBUG_UTILS_LABEL_EXT;
        label.pLabelName = name;
        label.color[0] = color[0];
        label.color[1] = color[1];
        label.color[2] = color[2];
        label.color[3] = color[3];
        m_cmdBeginLabel(cmd, &label);
    }

    void endLabel(VkCommandBuffer cmd) const {
        if (m_cmdEndLabel) m_cmdEndLabel(cmd);
    }

private:
    PFN_vkSetDebugUtilsObjectNameEXT m_setObjectName = nullptr;
    PFN_vkCmdBeginDebugUtilsLabelEXT m_cmdBeginLabel = nullptr;
    PFN_vkCmdEndDebugUtilsLabelEXT m_cmdEndLabel = nullptr;
};
```

### 3.2 RAII `ScopedDebugLabel` 활용

중간에 `return`하거나 예외가 발생해도 라벨 짝이 어긋나지 않도록 RAII 래퍼를 두는 것이 깔끔합니다.

```cpp
class ScopedDebugLabel {
public:
    ScopedDebugLabel(const DebugUtils& dbg, VkCommandBuffer cmd, const char* name,
                     std::array<float, 4> color = {0.2f, 0.7f, 1.0f, 1.0f})
        : m_dbg(dbg), m_cmd(cmd) {
        m_dbg.beginLabel(m_cmd, name, color);
    }
    ~ScopedDebugLabel() { m_dbg.endLabel(m_cmd); }

    ScopedDebugLabel(const ScopedDebugLabel&) = delete;
    ScopedDebugLabel& operator=(const ScopedDebugLabel&) = delete;

private:
    const DebugUtils& m_dbg;
    VkCommandBuffer m_cmd;
};

// 사용 예시
{
    ScopedDebugLabel pass(debugUtils, cmd, "Shadow Pass", {1.0f, 0.5f, 0.2f, 1.0f});
    recordShadowPass(cmd);
}
{
    ScopedDebugLabel pass(debugUtils, cmd, "Main PBR Pass", {0.2f, 0.8f, 0.4f, 1.0f});
    recordMainPass(cmd);
}
```

## 4. RenderDoc 캡처와 실전 분석 워크플로우

**RenderDoc**은 무료 오픈소스 프레임 디버거로, Vulkan 1.3 Dynamic Rendering과 Synchronization2를 훌륭하게 지원합니다. 릴리스/디버그 빌드 모두에서 실행 파일을 등록해 한 프레임을 통째로 캡처하고, GPU 내부에서 무슨 일이 일어났는지 한 드로우 콜씩 되짚어 볼 수 있습니다.

### 4.1 캡처 절차

1. RenderDoc을 실행하고 `File -> Launch Application`을 엽니다.
2. `Executable Path`에 빌드된 Vulkan 실행 파일 경로를, `Working Directory`에 셰이더/에셋이 있는 디렉터리를 지정합니다.
3. **Launch** 버튼을 눌러 앱을 실행하면 화면 왼쪽 위에 RenderDoc 오버레이가 표시됩니다.
4. 분석할 장면에서 **`F12`**(또는 `Print Screen`)를 누르면 해당 프레임의 캡처 파일(`.rdc`)이 생성됩니다.
5. 앱을 닫고 캡처 썸네일을 더블 클릭해 분석 화면을 엽니다.

### 4.2 자주 쓰는 4가지 핵심 패널

| 패널 | 무엇을 확인하나? | 대표 문제 해결 사례 |
| --- | --- | --- |
| **Event Browser** | `Shadow Pass`, `Main PBR Pass` 등 라벨별 드로우 콜/디스패치 목록 | 드로우 콜이 아예 호출되었는지, 순서가 맞는지 확인 |
| **Texture Viewer** | 각 이벤트 직후의 컬러/깊이/섀도우 맵/스토리지 이미지 픽셀 값 | 깊이 버퍼가 0 또는 1로 고정되었는지, 섀도우 맵이 비어 있는지 확인 |
| **Mesh Viewer** | Vertex Shader 입력(`VS In`)과 클립 공간 출력(`VS Out`) | 정점 버퍼 스트라이드 오류, MVP 행렬 곱 순서 오류, Y축 반전 확인 |
| **Pipeline State** | 현재 바인딩된 셰이더, 뷰포트, 컬링 모드, 디스크립터, 블렌딩 상태 | Back-face Culling으로 메시가 통째로 사라진 경우, 잘못된 텍스처 바인딩 |

### 4.3 화면이 아무것도 안 나올 때의 빠른 진단 순서

1. **Event Browser**에서 `vkCmdDrawIndexed`가 실제로 호출되고 있고 `indexCount > 0`인지 확인합니다.
2. **Pipeline State → Rasterizer**에서 `Viewport`/`Scissor` 크기가 0이 아닌지, `Cull Mode` 때문에 뒤집힌 삼각형이 모두 잘려 나가지 않는지 확인합니다.
3. **Mesh Viewer → VS Out**에서 변환된 정점 좌표가 Vulkan 클립 공간(X/Y: `-1..1`, Z: `0..1`) 안에 들어오는지 확인합니다.
4. **Texture Viewer**에서 Depth Attachment와 Color Attachment를 각각 클릭하고, 특정 픽셀을 우클릭해 **Pixel History**로 왜 프래그먼트가 버려졌는지(깊이 테스트 실패, 알파 블렌딩, 시저 등) 추적합니다.

> **참고**: RenderDoc과 Vulkan Validation Layer를 동시에 켜면 캡처 속도가 느려질 수 있지만, 초기 개발 단계에서는 동기화 오류와 잘못된 레이아웃을 한눈에 잡아낼 수 있어 매우 유용합니다. 배포 직전 성능 프로파일링 시에는 둘 다 끄고 측정하세요.

## 요약

- **Bindless(Descriptor Indexing)**는 거대한 텍스처 배열을 한 번 바인딩하고 푸시 상수 인덱스로 참조하여, 재질 전환 오버헤드를 크게 줄입니다.
- GLSL에서 동적 인덱스로 텍스처 배열을 샘플링할 때는 반드시 `GL_EXT_nonuniform_qualifier`와 `nonuniformEXT()`를 사용해야 합니다.
- 멀티스레딩 커맨드 기록 시에는 **스레드당 하나의 `VkCommandPool`**을 두고, Dynamic Rendering에서는 `VkCommandBufferInheritanceRenderingInfo`와 `VK_RENDERING_CONTENTS_SECONDARY_COMMAND_BUFFERS_BIT`를 사용합니다.
- `VK_EXT_debug_utils`로 모든 주요 버퍼/이미지에 이름을 붙이고 RAII `ScopedDebugLabel`로 패스를 구분하면 디버깅 생산성이 비약적으로 향상됩니다.
- RenderDoc의 Event Browser, Mesh Viewer, Texture Viewer, Pipeline State, Pixel History를 순서대로 점검하면 대부분의 렌더링 버그를 몇 분 안에 찾아낼 수 있습니다.

## 연습문제

1. 본문의 `bindlessLayout` 코드를 확장하여, 텍스처 배열(`binding = 0`)과 재질 파라미터 SSBO(`binding = 1`)를 하나의 Bindless 셋으로 묶어 보세요.
2. 현재 사용 중인 렌더러의 `VkDevice`, `VkSwapchainKHR`, 주요 `VkImage`, `VkBuffer`, `VkPipeline`에 `DebugUtils::setName`으로 이름을 지정하고 RenderDoc에서 이름이 정상 표시되는지 확인해 보세요.
3. `Shadow Pass`와 `Main PBR Pass`를 `ScopedDebugLabel`로 감싼 뒤 RenderDoc의 Event Browser에서 계층 구조를 캡처해 확인해 보세요.
4. 씬의 오브젝트 1,000개를 1개 스레드에서 기록할 때와 4개 워커 스레드(`std::jthread` + 세컨더리 커맨드 버퍼)로 기록할 때의 CPU 기록 시간을 `std::chrono::steady_clock`으로 비교해 보세요.
5. 의도적으로 프론트/백 페이스 컬링 방향을 뒤집어 화면에서 메시가 사라지게 한 뒤, RenderDoc의 Mesh Viewer와 Pipeline State만 보고 원인을 찾아내는 연습을 해 보세요.

---

📖 [◀ 이전: 16장. 컴퓨트 셰이더와 타임라인 세마포어](ch16-컴퓨트셰이더와타임라인세마포어.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: Vulkan 1.3 미니 3D 렌더러 ▶](ch18-실전프로젝트Vulkan13미니3D렌더러.md)
