# 17장. 프로파일링, RenderDoc 디버깅과 이식성

📖 [◀ 이전: 16장. 인스턴싱과 컴퓨트 셰이더](ch16-인스턴싱과컴퓨트셰이더.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: HDR 미니 3D 씬 뷰어 ▶](ch18-실전프로젝트HDR미니3D씬뷰어.md)

---

화면이 검게 나오거나 섀도우 맵이 이상하게 깨질 때, 그래픽스 프로그래밍에서는 `std::cout` 출력이나 일반 CPU 디버거만으로는 원인을 찾기 어렵습니다. GPU는 CPU와 별도로 비동기 실행되기 때문에 "코드가 문제없이 실행됐는데 왜 화면에 아무것도 안 나오지?"라는 상황에 자주 부딪힙니다.

성능 최적화도 마찬가지입니다. `std::chrono::steady_clock`으로 `glDrawElements` 호출 시간을 재면 GPU가 실제 그림을 그린 시간이 아니라 **드라이버가 명령을 큐에 넣는 시간**만 측정됩니다. 이번 장에서는 정확한 GPU 시간을 측정하는 타임스탬프 쿼리, 프레임 내부를 현미경처럼 들여다보는 **RenderDoc** 캡처 분석법, 그리고 macOS OpenGL 4.1 제약과 향후 **Vulkan**으로 넘어갈 때 유용한 설계 습관을 정리합니다.

---

## 17.1 CPU 타이밍 vs GPU 타이밍: 왜 쿼리 객체가 필요한가

OpenGL 호출은 대부분 GPU 명령 버퍼에 작업을 기록한 뒤 곧바로 CPU로 리턴합니다. 따라서 프레임 루프에서 다음처럼 시간을 재면 심각하게 왜곡된 결과가 나옵니다.

```cpp
// 잘못된 GPU 시간 측정 예시
auto t0 = std::chrono::steady_clock::now();
renderShadowPass();
auto t1 = std::chrono::steady_clock::now(); // 실제 섀도우 패스 GPU 시간이 아님!
```

GPU 내부에서 실제로 패스가 시작되고 끝난 시간을 재려면 OpenGL **쿼리 객체(Query Object)**인 `GL_TIME_ELAPSED` 또는 `GL_TIMESTAMP`를 사용해야 합니다.

### 더블 버퍼링(지연 읽기)이 필수인 이유

`glGetQueryObjectui64v(query, GL_QUERY_RESULT, &elapsedNs)`를 같은 프레임에 곧바로 호출하면, GPU가 해당 쿼리 결과를 쓸 때까지 **CPU가 강제로 대기(Pipeline Stall)**합니다. 이 스톨은 측정 자체를 망가뜨릴 뿐 아니라 프레임 레이트까지 떨어뜨립니다.

이를 피하려면 쿼리를 **2개(더블 버퍼) 또는 3개(트리플 버퍼)**로 만들어 **이번 프레임은 버퍼 A에 기록하고, 지난 프레임(1~2프레임 전)의 버퍼 B 결과를 읽는 링 버퍼 구조**를 사용해야 합니다.

```cpp
// GpuTimer.hpp (C++20, OpenGL 4.6 DSA)
#pragma once
#include <glad/glad.h>
#include <array>
#include <cstdint>

class GpuTimer {
public:
    GpuTimer() {
        glCreateQueries(GL_TIME_ELAPSED, static_cast<GLsizei>(queries_.size()), queries_.data());
    }

    ~GpuTimer() {
        glDeleteQueries(static_cast<GLsizei>(queries_.size()), queries_.data());
    }

    GpuTimer(const GpuTimer&) = delete;
    GpuTimer& operator=(const GpuTimer&) = delete;

    void begin() {
        // 이전 프레임 결과가 준비되었는지 스톨 없이 확인
        if (initialized_) {
            const GLuint readQuery = queries_[readIndex_];
            GLint available = 0;
            glGetQueryObjectiv(readQuery, GL_QUERY_RESULT_AVAILABLE, &available);
            if (available) {
                GLuint64 elapsedNs = 0;
                glGetQueryObjectui64v(readQuery, GL_QUERY_RESULT, &elapsedNs);
                lastMs_ = static_cast<double>(elapsedNs) * 1.0e-6;
            }
        }

        glBeginQuery(GL_TIME_ELAPSED, queries_[writeIndex_]);
    }

    void end() {
        glEndQuery(GL_TIME_ELAPSED);
        // 쓰기/읽기 인덱스 교체 (더블 버퍼)
        readIndex_ = writeIndex_;
        writeIndex_ = (writeIndex_ + 1) % queries_.size();
        initialized_ = true;
    }

    [[nodiscard]] double lastMilliseconds() const noexcept { return lastMs_; }

private:
    std::array<GLuint, 2> queries_{0, 0};
    std::size_t writeIndex_ = 0;
    std::size_t readIndex_ = 1;
    bool initialized_ = false;
    double lastMs_ = 0.0;
};
```

> **참고**: `GL_TIME_ELAPSED`는 한 번에 하나의 영역만 중첩 없이 활성화할 수 있습니다. 섀도우 패스, 지오메트리 패스, 포스트 프로세싱 패스를 동시에 중첩 계측하고 싶다면 `GL_TIMESTAMP`와 `glQueryCounter(query, GL_TIMESTAMP)`를 사용하는 것이 더 유연합니다.

### 다중 패스 프로파일링: `GL_TIMESTAMP` 기반 계측

실제 렌더러에서는 한 프레임 안에 여러 패스가 이어집니다. 각 패스의 시작/끝에 `glQueryCounter(..., GL_TIMESTAMP)`를 찍어 두면 중첩된 구간까지 정확히 분리해서 측정할 수 있습니다.

```cpp
// TimestampProfiler.hpp (C++20, OpenGL 4.6 DSA)
#pragma once
#include <glad/glad.h>
#include <array>
#include <string>
#include <unordered_map>
#include <vector>

class TimestampProfiler {
public:
    explicit TimestampProfiler(std::size_t maxSamplesPerFrame = 16)
        : maxSamples_(maxSamplesPerFrame) {
        for (auto& frameQueries : queryPools_) {
            frameQueries.resize(maxSamples_, 0);
            glCreateQueries(GL_TIMESTAMP, static_cast<GLsizei>(maxSamples_), frameQueries.data());
        }
    }

    ~TimestampProfiler() {
        for (auto& frameQueries : queryPools_) {
            glDeleteQueries(static_cast<GLsizei>(frameQueries.size()), frameQueries.data());
        }
    }

    TimestampProfiler(const TimestampProfiler&) = delete;
    TimestampProfiler& operator=(const TimestampProfiler&) = delete;

    void beginFrame() {
        // 직전 프레임(읽기 버퍼)의 결과를 스톨 없이 수거
        if (frameCount_ > 0) {
            const auto& readPool = queryPools_[readIndex_];
            for (const auto& [name, pair] : pendingRanges_[readIndex_]) {
                GLint ready = 0;
                glGetQueryObjectiv(readPool[pair.second], GL_QUERY_RESULT_AVAILABLE, &ready);
                if (ready) {
                    GLuint64 tStart = 0, tEnd = 0;
                    glGetQueryObjectui64v(readPool[pair.first], GL_QUERY_RESULT, &tStart);
                    glGetQueryObjectui64v(readPool[pair.second], GL_QUERY_RESULT, &tEnd);
                    lastMs_[name] = static_cast<double>(tEnd - tStart) * 1.0e-6;
                }
            }
        }
        pendingRanges_[writeIndex_].clear();
        nextSlot_ = 0;
    }

    void beginPass(const std::string& name) {
        if (nextSlot_ + 1 >= maxSamples_) return;
        const std::size_t s = nextSlot_++;
        glQueryCounter(queryPools_[writeIndex_][s], GL_TIMESTAMP);
        pendingRanges_[writeIndex_][name] = {s, s};
    }

    void endPass(const std::string& name) {
        if (nextSlot_ >= maxSamples_) return;
        auto it = pendingRanges_[writeIndex_].find(name);
        if (it == pendingRanges_[writeIndex_].end()) return;
        const std::size_t e = nextSlot_++;
        glQueryCounter(queryPools_[writeIndex_][e], GL_TIMESTAMP);
        it->second.second = e;
    }

    void endFrame() {
        readIndex_ = writeIndex_;
        writeIndex_ = (writeIndex_ + 1) % queryPools_.size();
        ++frameCount_;
    }

    [[nodiscard]] double passMs(const std::string& name) const {
        auto it = lastMs_.find(name);
        return (it != lastMs_.end()) ? it->second : 0.0;
    }

private:
    std::size_t maxSamples_ = 16;
    std::array<std::vector<GLuint>, 2> queryPools_{};
    std::array<std::unordered_map<std::string, std::pair<std::size_t, std::size_t>>, 2> pendingRanges_{};
    std::unordered_map<std::string, double> lastMs_{};
    std::size_t writeIndex_ = 0;
    std::size_t readIndex_ = 1;
    std::size_t nextSlot_ = 0;
    std::size_t frameCount_ = 0;
};
```

프레임 루프에서 `beginFrame()` → 각 패스 전후 `beginPass`/`endPass` → `endFrame()`만 호출하면 1프레임 지연으로 모든 패스의 정확한 GPU 시간을 안정적으로 얻을 수 있습니다.

---

## 17.2 디버그 라벨과 그룹: RenderDoc을 읽기 쉽게 만들기

RenderDoc이나 드라이버 프로파일러를 열었을 때 `glDrawElements #47` 같은 이름만 나열되어 있으면 어느 패스가 섀도우 맵이고 어느 패스가 블룸인지 한눈에 알기 어렵습니다. OpenGL 4.3+ 코어에는 **디버그 그룹**과 **객체 라벨** 기능이 내장되어 있습니다.

```cpp
// DebugMarkers.hpp (C++20, OpenGL 4.6)
#pragma once
#include <glad/glad.h>
#include <string_view>

class ScopedDebugGroup {
public:
    explicit ScopedDebugGroup(GLuint id, std::string_view label) {
        glPushDebugGroup(
            GL_DEBUG_SOURCE_APPLICATION,
            id,
            static_cast<GLsizei>(label.size()),
            label.data()
        );
    }

    ~ScopedDebugGroup() {
        glPopDebugGroup();
    }

    ScopedDebugGroup(const ScopedDebugGroup&) = delete;
    ScopedDebugGroup& operator=(const ScopedDebugGroup&) = delete;
};

inline void setObjectLabel(GLenum identifier, GLuint name, std::string_view label) {
    glObjectLabel(identifier, name, static_cast<GLsizei>(label.size()), label.data());
}
```

프레임 루프에서 RAII 가드를 한 줄씩만 감싸 주면 RenderDoc 이벤트 브라우저에 계층형 폴더가 깔끔하게 만들어집니다.

```cpp
{
    ScopedDebugGroup group(1, "Shadow Pass");
    shadowTimer.begin();
    renderShadowMap();
    shadowTimer.end();
}
{
    ScopedDebugGroup group(2, "HDR Main Pass");
    mainTimer.begin();
    renderSceneToHdrFbo();
    mainTimer.end();
}
{
    ScopedDebugGroup group(3, "ToneMapping Pass");
    postTimer.begin();
    renderToneMappingQuad();
    postTimer.end();
}
```

또한 주요 리소스 생성 직후에 다음처럼 이름을 붙여 두면 디버그 콜백 메시지와 RenderDoc 리소스 뷰어에서 즉시 알아볼 수 있습니다.

```cpp
setObjectLabel(GL_FRAMEBUFFER, hdrFbo, "HDR_Main_FBO");
setObjectLabel(GL_TEXTURE, hdrColorTex, "HDR_Color_RGBA16F");
setObjectLabel(GL_TEXTURE, shadowDepthTex, "ShadowMap_Depth32F");
```

릴리스 빌드에서 디버그 마커 오버헤드조차 제거하고 싶다면 매크로나 `constexpr bool` 플래그로 감싸 비활성화할 수 있습니다.

---

## 17.3 RenderDoc 프레임 캡처와 분석 워크플로

**RenderDoc**은 OpenGL 4.6(및 Vulkan/D3D11/D3D12)을 지원하는 대표적인 무료 그래픽스 디버거입니다. 실행 파일의 프레임을 통째로 캡처해 모든 드로우 콜, 버퍼 내용, 텍스처, 셰이더 변수, 파이프라인 상태를 오프라인에서 검사할 수 있습니다.

### 캡처 절차

1. RenderDoc을 실행하고 **Launch Application** 탭에서 빌드된 실행 파일 경로(`Executable Path`)와 작업 디렉터리(`Working Directory`, 셰이더·에셋 기준 경로)를 지정합니다.
2. **Launch**를 클릭하면 앱 창 좌상단에 `Overlay: API OpenGL` 문구가 표시됩니다.
3. 문제가 보이는 시점에 `F12` 또는 `PrintScreen` 키를 눌러 프레임을 캡처합니다.
4. 앱을 닫거나 RenderDoc에서 캡처 썸네일을 더블클릭해 분석 화면을 엽니다.

### 가장 먼저 확인하는 5가지 패널

| 패널 | 확인해야 할 핵심 항목 | 흔한 버그 징후 |
|---|---|---|
| **Event Browser** | `Shadow Pass`, `HDR Main Pass` 등 드로우 콜 순서와 호출 횟수 | 섀도우 패스가 빠졌거나, 기대한 객체가 컬링됨 |
| **Mesh Viewer** | `VS Input` / `VS Output` / `GS Output` 정점 위치와 와이어프레임 | 정점이 모두 `(0,0,0)`에 뭉침, `W <= 0`으로 클리핑됨, 앞/뒤 와인딩 반전 |
| **Pipeline State** | 현재 바인딩된 FBO, 뷰포트, 깊이/스텐실 테스트, 블렌딩, 컬링, 텍스처 유닛 | 뷰포트가 섀도우 해상도(`2048x2048`)에 머물러 있음, 깊이 쓰기 꺼짐 |
| **Texture Viewer** | 각 패스 출력 텍스처(`Depth`, `HDR Color`, `Bloom`)의 실제 값과 범위 | 섀도우 맵이 전부 흰색(`1.0`), HDR 값이 `NaN`/`Inf`로 오염됨 |
| **Pixel History** | 특정 픽셀이 최종 색상이 되기까지 거쳐 간 모든 프래그먼트와 통과/탈락 사유 | `Failed Depth Test`, `Back-face culled`, `Alpha discarded` |

### 증상별 빠른 진단 체크리스트

- **화면이 완전히 단색(배경색)일 때**: `Mesh Viewer`에서 `VS Output`이 화면 안에 들어오는지 봅니다. 안 보인다면 MVP 행렬(특히 근/원평면, 카메라 방향, 행/열 우선)을 의심합니다. 보인다면 `Pipeline State`에서 페이스 컬링 방향과 깊이 테스트 조건을 확인합니다.
- **오브젝트가 검게 나올 때**: `Texture Viewer`에서 바인딩된 텍스처 슬롯이 비어 있는지 확인합니다. 또한 셰이더에서 `dot(N, L)`이 음수가 되거나 법선 벡터가 정규화되지 않았을 가능성을 점검합니다.
- **후처리 결과가 화면 좌하단 일부만 나올 때**: 섀도우 패스(`glViewport(0, 0, shadowSize, shadowSize)`) 이후 메인 패스 뷰포트(`glViewport(0, 0, width, height)`) 복구를 빼먹은 전형적인 증상입니다.
- **간헐적 깜빡임/검은 점(`NaN`)**: `Texture Viewer`에서 **Range / Highlight NaN/Inf** 옵션을 켜면 `0`으로 나누기나 음수의 `pow()`/`sqrt()`가 발생한 픽셀을 즉시 빨간색으로 찾을 수 있습니다.

---

## 17.4 macOS(OpenGL 4.1) 제약과 이식성 전략

크로스플랫폼 프로젝트를 만들 때 가장 많이 부딪히는 벽이 **macOS의 OpenGL 지원 버전 한계**입니다. Apple은 OpenGL을 deprecated 처리했고 **OpenGL 4.1 Core Profile까지만** 지원합니다. 따라서 이 책의 핵심 기능 중 상당수가 macOS 기본 드라이버에서는 동작하지 않습니다.

| 기능 | Windows / Linux (OpenGL 4.6) | macOS (OpenGL 4.1) |
|---|---|---|
| DSA (`glCreateBuffers`, `glNamedBufferStorage` 등) | 코어 지원 (4.5+) | **미지원** (기존 Bind-to-Edit 사용) |
| 컴퓨트 셰이더 (`GL_COMPUTE_SHADER`) | 코어 지원 (4.3+) | **미지원** |
| SSBO (`std430`, `GL_SHADER_STORAGE_BUFFER`) | 코어 지원 (4.3+) | **미지원** (UBO/텍스처 버퍼로 대체) |
| `glDebugMessageCallback` / `glObjectLabel` | 코어 지원 (4.3+) | **미지원** (`glGetError()` 폴백) |
| `layout(binding = N)` in GLSL | 코어 지원 (4.2+) | **미지원** (C++에서 `glUniform1i` 등 호출) |
| `glMemoryBarrier` | 코어 지원 (4.2+) | **미지원** |
| GLSL 버전 선언 | `#version 460 core` | `#version 410 core` |

### 실용적인 이식성 전략

1. **초기화 단계에서 플랫폼/버전을 분기합니다**: macOS에서는 `GLFW_CONTEXT_VERSION_MAJOR = 4`, `MINOR = 1`, `GLFW_OPENGL_FORWARD_COMPAT = GL_TRUE`가 필수입니다.
2. **하위 래퍼를 추상화합니다**: 이 책의 `Buffer`, `Texture`, `Framebuffer` 클래스처럼 OpenGL 호출을 RAII 클래스 내부에 감추면, 나중에 Windows/Linux용 DSA 백엔드와 macOS용 4.1 백엔드를 교체하기 훨씬 쉽습니다.
3. **고급 기능은 선택적 폴백을 둡니다**: 컴퓨트 셰이더 기반 파티클이나 후처리는 CPU 업데이트나 프래그먼트 셰이더 경로를 대체 수단으로 유지하면 macOS에서도 앱이 죽지 않습니다.
4. **macOS에서 현대 그래픽스 API가 필요하다면**: MoltenVK를 통해 Vulkan을 사용하거나 Metal 백엔드를 고려합니다.

---

## 17.5 Vulkan으로 넘어가기 위한 설계 팁

OpenGL 4.6 + DSA + 명시적 `layout(binding = N)` + `glMemoryBarrier`는 사실상 **Vulkan으로 넘어가기 위한 최고의 징검다리**입니다. 이 책의 스타일로 코드를 작성했다면 이미 Vulkan의 핵심 개념 절반을 경험한 셈입니다.

| OpenGL 4.6 (이 책의 방식) | Vulkan 대응 개념 | 핵심 차이점 |
|---|---|---|
| DSA 객체 생성 (`glCreateBuffers`, `glCreateTextures`) | `VkBuffer`, `VkImage` + 메모리 할당 | Vulkan은 객체 생성과 GPU 메모리 바인딩이 분리됨 |
| `glNamedBufferStorage` (불변 저장소) | `VkBuffer` + `VkDeviceMemory` | 크기/용도가 생성 시점에 고정됨 |
| `layout(std140, binding = 0)` / `UBO`·`SSBO` | `VkDescriptorSet` + `VkDescriptorSetLayout` | 리소스 바인딩이 상태 머신이 아닌 디스크립터 셋으로 명시됨 |
| `glMemoryBarrier` | `vkCmdPipelineBarrier` / `VkImageMemoryBarrier` | Vulkan은 메모리 가시성뿐 아니라 이미지 레이아웃 전환까지 명시 |
| FBO (`hdrFbo`, `shadowFbo`) | `VkRenderPass` / Dynamic Rendering | 서브패스 의존성과 Load/Store 동작을 사전에 명시 |
| `glPushDebugGroup` / `glObjectLabel` | `VK_EXT_debug_utils` | 거의 1:1로 대응됨 |
| `GL_TIME_ELAPSED` / `GL_TIMESTAMP` | `VkQueryPool` (`VK_QUERY_TYPE_TIMESTAMP`) | 프레임 버퍼링(지연 읽기) 패턴이 동일함 |

다음 세 가지 습관을 지금부터 들여 두면 나중에 Vulkan 코드를 처음 읽을 때 훨씬 수월합니다.

1. **전역 상태 변경을 최소화하고 패스 단위로 렌더 상태를 묶습니다** (섀도우 패스 상태, HDR 패스 상태, 포스트 패스 상태).
2. **가변 크기 버퍼 재할당보다 `glNamedBufferStorage` 같은 불변 버퍼 할당을 선호합니다.**
3. **텍스처/버퍼 바인딩 슬롯과 `std140`/`std430` 레이아웃을 C++와 GLSL에서 상수로 일관되게 관리합니다.**

---

## 요약

- GPU는 비동기로 동작하므로 CPU `std::chrono` 대신 **`GL_TIME_ELAPSED` / `GL_TIMESTAMP` 쿼리 객체**를 사용해야 실제 패스 시간을 잴 수 있습니다.
- `glGetQueryObjectui64v`를 같은 프레임에 호출하면 파이프라인 스톨이 발생하므로, **더블 버퍼링(지연 읽기)**으로 `GL_QUERY_RESULT_AVAILABLE`을 먼저 확인한 뒤 결과를 읽어야 합니다.
- `ScopedDebugGroup`(`glPushDebugGroup`/`glPopDebugGroup`)과 `glObjectLabel`을 붙여 두면 RenderDoc에서 패스와 리소스를 즉시 식별할 수 있습니다.
- RenderDoc에서는 **Event Browser → Mesh Viewer → Pipeline State → Texture Viewer → Pixel History** 순서로 점검하면 대부분의 검은 화면/깨진 섀도우 버그를 몇 분 안에 찾을 수 있습니다.
- macOS는 **OpenGL 4.1까지만** 지원하므로 DSA·컴퓨트·SSBO가 불가능합니다. RAII 래퍼 계층을 유지하고, OpenGL 4.6의 명시적 스타일을 익혀 두면 Vulkan 전환이 훨씬 매끄럽습니다.

## 연습문제

1. **더블 버퍼링 이유 설명**: `GpuTimer`에서 쿼리 객체를 1개만 사용해 `glEndQuery` 직후에 바로 `glGetQueryObjectui64v`를 호출하면 성능 측정과 프레임 레이트에 어떤 문제가 발생하는지 설명하세요.
2. **다중 패스 타임스탬프 계측**: 17.1절의 `GpuTimer`를 응용하여 `GL_TIMESTAMP`와 `glQueryCounter` 기반으로 섀도우 패스, HDR 메인 패스, 톤 매핑 패스의 소요 시간을 각각 측정하고 창 제목(또는 콘솔)에 ms 단위로 출력해 보세요.
3. **RenderDoc 디버그 라벨 적용**: 이전 장에서 작성한 섀도우 맵 또는 포스트 프로세싱 프로그램에 `ScopedDebugGroup`과 `setObjectLabel`을 추가하고, RenderDoc으로 프레임을 캡처해 계층 구조가 정상적으로 표시되는지 확인하세요.
4. **버그 진단 시나리오**: 화면 전체가 검은색으로 나오고 RenderDoc의 `Texture Viewer`에서 섀도우 맵은 정상인데 `HDR_Color_RGBA16F` 텍스처에 `NaN` 픽셀이 다량 발견되었습니다. 원인이 될 수 있는 GLSL 연산 3가지와 수정 방법을 적어 보세요.
5. **크로스플랫폼 검토**: 16장의 인스턴싱·컴퓨트 셰이더 코드에서 macOS OpenGL 4.1 환경에서 컴파일 또는 런타임 오류를 일으키는 API/GLSL 문법을 4가지 이상 찾아내고, 각각의 대체(폴백) 전략을 설계해 보세요.

---

📖 [◀ 이전: 16장. 인스턴싱과 컴퓨트 셰이더](ch16-인스턴싱과컴퓨트셰이더.md) | [목차](00-목차.md) | [다음: 18장. 실전 프로젝트: HDR 미니 3D 씬 뷰어 ▶](ch18-실전프로젝트HDR미니3D씬뷰어.md)
