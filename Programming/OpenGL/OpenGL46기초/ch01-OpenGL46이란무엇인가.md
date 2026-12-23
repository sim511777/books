# 1장. OpenGL 4.6이란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 창(GLFW/GLAD) ▶](ch02-개발환경설정과첫창.md)

---

3D 그래픽스 프로그래밍에 처음 발을 내디딜 때 가장 먼저 마주하는 질문은 "어떤 그래픽스 API로 시작해야 하는가?"입니다. Direct3D 12, Vulkan, Metal처럼 현대 GPU 하드웨어의 구조를 그대로 드러내는 저수준 API가 주목받고 있지만, 삼각형 하나를 화면에 그리기 위해 수백에서 천 줄 가까운 보일러플레이트 코드를 작성해야 하는 진입 장벽이 있습니다. **OpenGL 4.6**은 이러한 부담을 크게 줄이면서도, 현대 GPU 파이프라인의 핵심 원리(프로그래머블 셰이더, 버퍼/텍스처 관리, 인스턴싱, 컴퓨트 셰이더, DSA 등)를 정확하고 직관적으로 배울 수 있는 최적의 출발점입니다.

이 장에서는 OpenGL 4.6이 정확히 무엇인지, 과거 레거시 OpenGL과 현대 **Core Profile**이 어떻게 다른지, OpenGL의 근간인 **상태 머신(State Machine)** 모델과 이를 현대적으로 개선한 **Direct State Access(DSA)**의 장점, 그리고 Direct3D 12·Vulkan·Metal과의 비교를 살펴봅니다.

## 1.1 OpenGL의 정체와 사양(Specification)

OpenGL(Open Graphics Library)은 Khronos Group이 관리하는 **크로스플랫폼 2D/3D 그래픽스 API 명세(Specification)**입니다. 여기서 중요한 점은 OpenGL 자체가 특정 라이브러리 파일이나 실행 코드가 아니라 "어떤 함수가 어떤 시그니처와 동작 규칙을 가져야 하는지"를 정의한 **문서 표준**이라는 것입니다.

실제 구현체는 GPU 제조사(NVIDIA, AMD, Intel)나 운영체제 벤더가 제공하는 **그래픽 드라이버** 안에 들어 있습니다. 여러분이 C++ 코드에서 `glDrawArrays` 같은 함수를 호출하면, 그 호출은 OS의 창 시스템 계층을 거쳐 GPU 드라이버로 전달되고, 드라이버가 이를 GPU가 이해하는 명령 버퍼(Command Buffer)로 번역해 실행합니다.

### OpenGL 버전의 진화와 4.6의 위치

OpenGL은 1992년 1.0이 발표된 이후 25년 넘게 발전해 왔으며, 마지막 주요 메이저/마이너 버전이 바로 **OpenGL 4.6**(2017년 발표)입니다.

| 버전 | 발표 연도 | 핵심 변화 |
| --- | --- | --- |
| OpenGL 1.x ~ 2.0 | 1992 ~ 2004 | 고정 기능 파이프라인(Fixed-Function), `glBegin`/`glEnd`, GLSL 셰이더 도입(2.0) |
| OpenGL 3.0 ~ 3.3 | 2008 ~ 2010 | 레거시 기능 폐기(Deprecation), Core Profile 도입, VAO/GLSL 330 확립 |
| OpenGL 4.0 ~ 4.4 | 2010 ~ 2013 | 테셀레이션 셰이더, 컴퓨트 셰이더(4.3), 디버그 출력(4.3), 영구 매핑 버퍼(4.4) |
| **OpenGL 4.5** | 2014 | **Direct State Access(DSA) 코어 편입** (`glCreateBuffers`, `glNamedBufferStorage` 등) |
| **OpenGL 4.6** | 2017 | SPIR-V 셰이더 바이트코드 지원, 이방성 필터링(Anisotropic Filtering) 코어 편입, `gl_BaseInstance` 등 |

> **참고**: OpenGL 4.6은 사실상 최종 버전이지만, 이 책에서 다루는 파이프라인 개념, GLSL 셰이더 수학, 텍스처 필터링, 깊이/스텐실, 프레임버퍼, 섀도우 맵, PBR 기법은 Direct3D 12, Vulkan, Metal, WebGPU에서도 거의 동일하게 통용됩니다.

### 이 책의 기술 스택

이 책은 구식 튜토리얼에서 흔히 볼 수 있는 레거시 스타일 대신, 현대 C++과 현대 OpenGL 관용구를 철저히 따릅니다.

- **OpenGL 4.6 Core Profile**: 폐기된 고정 기능 API를 배제하고 현대 GPU 파이프라인만 사용합니다.
- **Direct State Access (DSA)**: 4.5에서 코어화된 DSA 함수를 우선 사용하여 바인딩 실수로 인한 버그를 줄입니다.
- **GLSL 460 (`#version 460 core`)**: 명시적 위치 지정(`layout(location = ...)`)과 현대 셰이더 문법을 사용합니다.
- **C++20**: `std::span`, `std::string_view`, `std::filesystem`, RAII 래퍼, 스마트 포인터 등 안전한 현대 C++ 기능을 활용합니다.

## 1.2 Core Profile vs Compatibility Profile

OpenGL 3.2부터 컨텍스트를 생성할 때 **Core Profile**과 **Compatibility Profile** 중 하나를 선택할 수 있게 되었습니다.

### Compatibility Profile (레거시 포함)

Compatibility Profile은 OpenGL 1.x 시절의 고정 기능 파이프라인 API를 그대로 남겨 둔 모드입니다. 대표적으로 다음과 같은 코드가 동작합니다.

```cpp
// 레거시 OpenGL (OpenGL 1.x 스타일) — 이 책에서는 사용하지 않습니다!
glBegin(GL_TRIANGLES);
    glColor3f(1.0f, 0.0f, 0.0f);
    glVertex3f(-0.5f, -0.5f, 0.0f);
    glColor3f(0.0f, 1.0f, 0.0f);
    glVertex3f( 0.5f, -0.5f, 0.0f);
    glColor3f(0.0f, 0.0f, 1.0f);
    glVertex3f( 0.0f,  0.5f, 0.0f);
glEnd();
```

이 방식은 언뜻 보기엔 간단해 보이지만, 매 프레임마다 CPU가 정점 데이터를 하나씩 드라이버에 전송해야 하는 **즉시 모드(Immediate Mode)**이기 때문에 성능이 극도로 낮고, 현대 GPU 하드웨어의 동작 방식을 전혀 반영하지 못합니다.

### Core Profile (현대적 표준)

Core Profile은 `glBegin`/`glEnd`, 고정 행렬 스택(`glPushMatrix`, `glRotatef` 등), 내장 조명(`glLightfv`), 기본 VAO(0번 VAO) 사용 등 낡은 기능을 모두 제거한 모드입니다.

| 구분 | Compatibility Profile | Core Profile |
| --- | --- | --- |
| 정점 데이터 전송 | `glBegin`/`glEnd` 허용 | VBO/EBO + VAO 필수 |
| 변환 행렬 | `glMatrixMode` 등 내장 행렬 스택 | GLM 등으로 직접 계산 후 셰이더 전달 |
| 셰이더 | 선택 사항(고정 기능 파이프라인 사용 가능) | 필수 (최소 정점/프래그먼트 셰이더 필요) |
| 드라이버 최적화 | 호환성 유지 부담으로 오버헤드 존재 | 불필요한 레거시 검증 제거 |
| 학습 가치 | 현대 그래픽스/Vulkan 전환에 부적합 | D3D12·Vulkan·Metal과 직결되는 개념 학습 |

> **참고 (macOS 환경)**: Apple은 macOS에서 OpenGL을 **4.1 Core Profile**까지만 지원합니다(그 이후는 Metal 전용). Windows와 Linux(NVIDIA/AMD/Intel 최신 드라이버)에서는 OpenGL 4.6을 온전히 사용할 수 있습니다. 이 책은 4.6 DSA를 기준으로 설명하되, 17장에서 macOS 4.1 환경으로 포팅할 때의 차이점과 대응 팁도 정리합니다.

## 1.3 OpenGL의 상태 머신(State Machine) 모델

OpenGL을 처음 배울 때 가장 헷갈리기 쉬운 개념은 **상태 머신(State Machine)**입니다. OpenGL 컨텍스트는 현재 활성화된 수많은 설정 값(상태)을 내부에 보관하는 거대한 구조체라고 생각할 수 있습니다.

개념적으로 표현하면 다음과 비슷한 모습입니다.

```cpp
// 실제 OpenGL 내부 구현은 아니지만, 개념적 이해를 돕기 위한 의사 코드입니다.
struct OpenGLContextState {
    // 버퍼 바인딩 슬롯
    GLuint boundArrayBuffer = 0;        // GL_ARRAY_BUFFER
    GLuint boundElementArrayBuffer = 0; // GL_ELEMENT_ARRAY_BUFFER
    GLuint boundVertexArray = 0;        // VAO

    // 셰이더 및 텍스처
    GLuint activeProgram = 0;
    GLuint activeTextureUnit = 0;
    std::array<GLuint, 32> boundTextures2D{};

    // 파이프라인 상태
    bool depthTestEnabled = false;
    bool blendEnabled = false;
    bool cullFaceEnabled = false;
    std::array<float, 4> clearColor{0.0f, 0.0f, 0.0f, 1.0f};
    std::array<int, 4> viewport{0, 0, 800, 600};
};
```

전통적인 OpenGL 함수들은 크게 두 부류로 나뉩니다.

1. **상태 변경 함수(State-changing functions)**: 컨텍스트의 현재 상태를 바꿉니다. 예: `glUseProgram`, `glBindVertexArray`, `glEnable(GL_DEPTH_TEST)`, `glClearColor`.
2. **상태 사용 함수(State-using functions)**: 현재 컨텍스트에 설정된 상태를 바탕으로 실제 작업을 수행합니다. 예: `glDrawElements`, `glClear`.

### 전통적 "Bind-to-Edit" 방식의 함정

OpenGL 4.4 이전에는 버퍼나 텍스처 같은 GPU 객체의 속성을 수정하거나 데이터를 올릴 때 **먼저 전역 슬롯에 바인딩(Bind)한 뒤, 슬롯 이름을 대상으로 명령을 호출**해야 했습니다.

```cpp
// [전통적 방식: Bind-to-Edit]
GLuint vbo = 0;
glGenBuffers(1, &vbo);                      // 1. 이름(ID)만 생성 (실제 객체는 아직 미완성)
glBindBuffer(GL_ARRAY_BUFFER, vbo);         // 2. 전역 GL_ARRAY_BUFFER 슬롯에 바인딩
glBufferData(GL_ARRAY_BUFFER, size, data, GL_STATIC_DRAW); // 3. 슬롯을 통해 수정
glBindBuffer(GL_ARRAY_BUFFER, 0);           // 4. 다른 코드에 영향을 주지 않으려고 해제
```

이 방식은 코드가 커질수록 심각한 버그의 원인이 됩니다.

- **보이지 않는 부수 효과(Hidden Side Effect)**: 어떤 유틸리티 함수 안에서 버퍼를 수정하려고 `glBindBuffer`를 호출하면, 호출자가 이전에 바인딩해 둔 버퍼가 소리 없이 덮어씌워집니다.
- **순서 의존성**: `glBindBuffer`를 빠뜨리거나 잘못된 타깃(`GL_ARRAY_BUFFER` 대신 `GL_ELEMENT_ARRAY_BUFFER`)에 바인딩하면 엉뚱한 객체가 수정되거나 오류가 발생합니다.
- **디버깅 어려움**: "지금 이 시점에 어떤 텍스처 유닛에 어떤 텍스처가 바인딩되어 있는가?"를 코드만 보고 파악하기 어렵습니다.

## 1.4 Direct State Access (DSA)의 장점

이러한 전역 바인딩의 불편함을 해결하기 위해 OpenGL 4.5에 코어 편입된 기능이 바로 **Direct State Access(DSA)**입니다. 핵심 아이디어는 매우 단순합니다.

> **"수정할 객체의 핸들(ID)을 함수 인자로 직접 넘기자."**

앞서 본 전통적 VBO 생성 코드를 OpenGL 4.6 DSA 스타일로 바꾸면 다음과 같습니다.

```cpp
// [현대적 방식: OpenGL 4.6 DSA]
GLuint vbo = 0;
glCreateBuffers(1, &vbo); // 1. 생성과 동시에 버퍼 객체 초기화 완료
glNamedBufferStorage(vbo, size, data, 0); // 2. 바인딩 없이 vbo에 직접 불변(Immutable) 메모리 할당
```

두 코드의 차이를 비교해 보면 DSA의 장점이 명확히 드러납니다.

| 비교 항목 | 전통적 방식 (Bind-to-Edit) | DSA 방식 (OpenGL 4.5/4.6) |
| --- | --- | --- |
| 객체 생성 | `glGen*` (이름만 할당, 첫 바인딩 시 객체 타입 결정) | `glCreate*` (즉시 유효한 객체로 초기화) |
| 수정 대상 지정 | 전역 바인딩 슬롯 (`GL_ARRAY_BUFFER` 등) | 객체 핸들(`GLuint`) 직접 전달 |
| 전역 상태 오염 | 호출 시 기존 바인딩이 덮어씌워짐 | 기존 바인딩 상태를 전혀 건드리지 않음 |
| 불변 저장소 | `glBufferData` (재할당 가능한 가변 버퍼) | `glNamedBufferStorage` (명확한 사용 플래그, 불변 메모리) |
| 함수 이름 규칙 | `glBufferData`, `glTexImage2D` | `glNamedBufferStorage`, `glTextureStorage2D` |
| C++ 클래스 캡슐화 | 내부에서 이전 바인딩 저장/복원 필요 | 단순하고 안전한 메서드 구현 가능 |

DSA 함수들은 대부분 기존 함수 이름에 규칙적인 접두사/변형을 가집니다.

- 버퍼: `glCreateBuffers`, `glNamedBufferStorage`, `glNamedBufferSubData`
- 정점 배열(VAO): `glCreateVertexArrays`, `glEnableVertexArrayAttrib`, `glVertexArrayAttribFormat`, `glVertexArrayVertexBuffer`, `glVertexArrayElementBuffer`
- 텍스처: `glCreateTextures`, `glTextureStorage2D`, `glTextureSubImage2D`, `glTextureParameteri`, `glBindTextureUnit`
- 프레임버퍼(FBO): `glCreateFramebuffers`, `glNamedFramebufferTexture`, `glCheckNamedFramebufferStatus`

예를 들어 텍스처도 전통적 방식처럼 `glActiveTexture(GL_TEXTURE0); glBindTexture(GL_TEXTURE_2D, tex);`를 두 번 호출하는 대신, DSA에서는 `glBindTextureUnit(0, tex);` 한 줄로 특정 유닛에 바로 연결할 수 있습니다.

> **참고**: 모든 OpenGL 4.6 기능이 DSA를 쓰는 것은 아닙니다. 실제로 그리기 직전에 파이프라인을 구성할 때(`glUseProgram`, `glBindVertexArray`, `glBindTextureUnit`)는 여전히 바인딩 함수를 사용합니다. 즉, **리소스 생성·설정·업데이트는 DSA로**, **렌더링 시점 연결은 최소한의 바인딩으로** 처리하는 것이 가장 현대적인 OpenGL 4.6 패턴입니다.

### C++20 RAII와 DSA의 시너지

DSA는 C++의 RAII(Resource Acquisition Is Initialization) 패턴과 궁합이 아주 좋습니다. 다음은 3장과 5장에서 본격적으로 다룰 버퍼 래퍼의 미리보기입니다.

```cpp
#include <glad/gl.h>
#include <span>
#include <utility>

class Buffer {
public:
    Buffer() {
        glCreateBuffers(1, &id_);
    }

    ~Buffer() {
        if (id_ != 0) {
            glDeleteBuffers(1, &id_);
        }
    }

    // GPU 리소스 핸들의 중복 해제를 막기 위해 복사는 금지하고 이동만 허용합니다.
    Buffer(const Buffer&) = delete;
    Buffer& operator=(const Buffer&) = delete;

    Buffer(Buffer&& other) noexcept : id_(std::exchange(other.id_, 0)) {}
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            if (id_ != 0) glDeleteBuffers(1, &id_);
            id_ = std::exchange(other.id_, 0);
        }
        return *this;
    }

    template <typename T>
    void setStorage(std::span<const T> data, GLbitfield flags = 0) {
        // 바인딩 없이 직접 버퍼에 데이터를 업로드하므로 외부 OpenGL 상태를 오염시키지 않습니다.
        glNamedBufferStorage(id_, static_cast<GLsizeiptr>(data.size_bytes()), data.data(), flags);
    }

    [[nodiscard]] GLuint id() const noexcept { return id_; }

private:
    GLuint id_ = 0;
};
```

이 `Buffer` 클래스의 `setStorage` 메서드는 어느 시점에 호출하든 현재 바인딩된 VBO나 VAO에 전혀 영향을 주지 않습니다. 전통적 방식이었다면 이 짧은 메서드 안에서도 이전 상태를 망가뜨리지 않도록 주의해야 했을 것입니다.

## 1.5 Direct3D 12, Vulkan, Metal과의 비교

오늘날 PC와 모바일, 콘솔 환경에는 여러 그래픽스 API가 공존합니다. OpenGL 4.6의 장단점을 객관적으로 이해하기 위해 주요 경쟁 API들과 비교해 보겠습니다.

| 비교 항목 | OpenGL 4.6 (DSA) | Vulkan | Direct3D 12 | Metal |
| --- | --- | --- | --- | --- |
| 설계 철학 | 고수준 추상화, 드라이버 주도 관리 | 저수준 명시적 제어 | 저수준 명시적 제어 | 현대적 저수준/중간 수준 |
| 지원 플랫폼 | Windows, Linux (macOS는 4.1까지) | Windows, Linux, Android (macOS는 MoltenVK) | Windows, Xbox | macOS, iOS, iPadOS |
| 첫 삼각형 코드량 | 약 100~150줄 | 약 800~1,200줄 | 약 600~1,000줄 | 약 200~350줄 |
| 메모리/동기화 관리 | 드라이버가 대부분 자동 처리 | 개발자가 직접 할당 및 배리어 제어 | 개발자가 직접 힙 및 리소스 배리어 제어 | 비교적 간결한 명시적 제어 |
| 멀티스레드 커맨드 기록 | 제한적 (컨텍스트는 스레드 종속) | 네이티브 지원 | 네이티브 지원 | 네이티브 지원 |
| 셰이더 언어 | GLSL 460 (SPIR-V도 지원) | GLSL/HLSL → SPIR-V | HLSL → DXIL | MSL (Metal Shading Language) |
| 디버깅/학습 난이도 | 낮음~중간 (입문 최적) | 매우 높음 | 높음 | 중간 |

### 언제 OpenGL 4.6을 선택해야 할까요?

- **3D 그래픽스 이론과 파이프라인 학습**: 행렬 변환, 조명, 텍스처 매핑, 섀도우 맵, 후처리 같은 본질적인 렌더링 알고리즘을 API 보일러플레이트에 파묻히지 않고 빠르게 구현·실험할 수 있습니다.
- **시뮬레이션·CAD·과학 시각화·도구(Tool) 개발**: 수많은 3D 뷰어, 에디터, 연구용 도구가 크로스플랫폼 단순성 덕분에 여전히 OpenGL을 사용합니다.
- **Vulkan/D3D12로 가기 전 징검다리**: OpenGL 4.6에서 VAO/VBO/EBO, 셰이더, UBO/SSBO, FBO, 컴퓨트 셰이더, RenderDoc 디버깅을 한 번 완주해 두면, 이후 Vulkan이나 D3D12를 배울 때 "아, OpenGL 드라이버가 내부에서 자동으로 해주던 메모리 배리어와 스왑체인을 여기서 직접 적는구나"라고 단번에 이해할 수 있습니다.

반대로, 상용 AAA 게임 엔진처럼 수만 개의 드로우 콜을 멀티코어 CPU에서 병렬로 제출하고, GPU 메모리 배치와 비동기 컴퓨트를 극한까지 튜닝해야 하는 프로젝트라면 Vulkan이나 Direct3D 12(Apple 플랫폼은 Metal)가 적합합니다.

## 1.6 OpenGL 컨텍스트와 확장(Extension) 생태계

OpenGL은 OS와 직접 통신하지 않기 때문에, 실제 창(Window)을 만들고 그 안에 OpenGL 컨텍스트를 연결하는 작업은 별도의 플랫폼 계층(Windows의 WGL, Linux의 GLX/EGL, macOS의 CGL)이 담당합니다.

개발자가 운영체제마다 다른 저수준 코드를 일일이 작성하는 대신, 현대 C++ OpenGL 프로젝트에서는 보통 다음 두 라이브러리를 조합합니다.

1. **GLFW**: Windows/Linux/macOS에서 창 생성, OpenGL 컨텍스트 요청, 키보드/마우스 입력, 이벤트 루프를 공통 API로 제공합니다.
2. **GLAD**: 실행 시점에 현재 GPU 드라이버에서 OpenGL 4.6 Core Profile 함수들의 메모리 주소를 찾아와 함수 포인터로 연결해 주는 **함수 로더(Function Loader)**입니다.

이 구조 덕분에 우리는 2장에서 OS에 거의 의존하지 않는 깔끔한 C++20 코드 한 벌로 창을 띄우고 OpenGL 4.6 디버그 출력을 활성화할 수 있습니다.

또한 OpenGL은 **확장(Extension)** 메커니즘을 통해 하드웨어 제조사가 최신 GPU 기능을 빠르게 노출합니다.

- `GL_ARB_*`: Khronos Architecture Review Board가 승인한 표준 확장
- `GL_KHR_*`: OpenGL과 OpenGL ES, Vulkan 간 공유되는 Khronos 확장 (예: `GL_KHR_debug`)
- `GL_EXT_*`: 여러 벤더가 함께 구현한 확장
- `GL_NV_*`, `GL_AMD_*`: 특정 벤더 전용 확장

실제로 2장에서 사용할 `glDebugMessageCallback`은 OpenGL 4.3 코어에 편입된 `KHR_debug` 기반 기능이며, 1장에서 살펴본 DSA 역시 `ARB_direct_state_access` 확장이 4.5 코어에 편입된 결과입니다.

## 1.7 OpenGL 4.6에서 특히 주목할 핵심 기능

4.5에서 DSA가 들어온 데 이어, 4.6에서는 현대 렌더링 파이프라인에 꼭 필요한 기능들이 코어 사양으로 자리 잡았습니다. 이 책에서 앞으로 활용할 대표적인 기능들은 다음과 같습니다.

| 기능 | OpenGL 코어 편입 | 주요 역할 |
| --- | --- | --- |
| **DSA (Direct State Access)** | 4.5 | 바인딩 없는 안전한 리소스 생성·설정·데이터 업로드 |
| **불변 버퍼/텍스처 저장소** | 4.4 / 4.2 | `glNamedBufferStorage`, `glTextureStorage2D`로 재할당 없는 예측 가능한 메모리 관리 |
| **디버그 출력(`KHR_debug`)** | 4.3 | `glDebugMessageCallback`으로 오류·성능 경고 즉시 수신 |
| **컴퓨트 셰이더 & SSBO** | 4.3 | 범용 GPU 병렬 연산 및 대용량 쓰기 가능 버퍼 |
| **SPIR-V 바이트코드** | 4.6 | `glShaderBinary` / `glSpecializeShader`로 사전 컴파일된 셰이더 로드 가능 |
| **이방성 필터링(Anisotropic Filtering)** | 4.6 | 비스듬한 각도에서 바닥/도로 텍스처가 흐려지는 현상을 크게 완화 |
| **다중 간접 그리기(Multi-Draw Indirect)** | 4.3 / 4.6(`gl_BaseInstance`) | GPU 버퍼에 담긴 그리기 명령을 한 번의 드로우 콜로 대량 제출 |

### OpenGL 객체의 생명주기(Lifecycle) 한눈에 보기

앞으로 2~18장에서 다루는 모든 GPU 리소스(버퍼, VAO, 텍스처, 프레임버퍼, 샘플러)는 일관된 4단계 생명주기를 따릅니다.

```text
1. 생성 (Create)   : glCreateBuffers, glCreateVertexArrays, glCreateTextures ...
2. 할당 (Storage)  : glNamedBufferStorage, glTextureStorage2D ...
3. 사용 (Bind/Draw): glBindVertexArray, glBindTextureUnit, glDrawElements ...
4. 해제 (Delete)   : glDeleteBuffers, glDeleteVertexArrays, glDeleteTextures ...
```

이 4단계를 **C++20 RAII 클래스**(생성자에서 1단계, 소멸자에서 4단계)로 감싸 두면, 메모리 누수나 이미 삭제된 핸들을 참조하는 댕글링(Dangling) 버그를 구조적으로 막을 수 있습니다. 3장에서 버퍼와 VAO를, 4장에서 `Shader` 클래스를, 6장 이후에는 `Texture`와 `Framebuffer` 클래스를 같은 패턴으로 설계해 나갑니다.

### 학습 전에 알아두면 좋은 마음가짐

3D 그래픽스 디버깅이 처음에 까다롭게 느껴지는 이유는 "검은 화면" 하나가 수십 가지 서로 다른 원인(정점 좌표 범위 이탈, 셰이더 컴파일 오류, VAO 오프셋 실수, 깊이 테스트 미초기화, 뒷면 컬링 등)에서 발생할 수 있기 때문입니다. 따라서 이 책에서는 다음 세 가지 습관을 처음부터 지킵니다.

1. **디버그 콜백을 항상 켜 둔다** (2장): 조용한 실패를 즉시 텍스트 메시지로 바꿉니다.
2. **한 번에 한 단계씩 검증한다**: 창 → 단색 지우기 → 첫 삼각형 → uniform 애니메이션 → 텍스처 → 3D 카메라 순으로 작게 확인합니다.
3. **RenderDoc을 두려워하지 않는다** (17장): 눈으로 안 보이는 버퍼 내용과 셰이더 입출력을 프레임 단위로 직접 들여다봅니다.

## 요약

- OpenGL은 Khronos Group이 정의하는 크로스플랫폼 그래픽스 **명세**이며, 실제 구현은 GPU 드라이버에 있습니다.
- 이 책은 폐기된 고정 기능 API를 제외한 **OpenGL 4.6 Core Profile**, **GLSL 460**, **Direct State Access(DSA)**, **C++20**을 기준으로 합니다.
- 전통적인 OpenGL의 상태 머신(Bind-to-Edit) 모델은 전역 상태 오염과 순서 의존성 버그를 유발하기 쉽습니다.
- **DSA**(`glCreate*`, `glNamedBufferStorage`, `glTextureStorage2D`, `glVertexArray*` 등)는 객체 핸들을 인자로 직접 전달해 전역 상태를 건드리지 않으며 C++ RAII 캡슐화와 잘 맞습니다.
- OpenGL 4.6은 Vulkan/Direct3D 12보다 보일러플레이트가 훨씬 적어 그래픽스 파이프라인의 본질과 3D 수학·조명 기법을 빠르게 익히고 저수준 API로 넘어가는 최고의 발판이 됩니다.

## 연습문제

1. OpenGL 4.6이 "라이브러리"가 아니라 "명세(Specification)"라고 불리는 이유를 설명하고, 실제 OpenGL 함수 호출이 GPU에서 실행되기까지의 경로를 간단히 서술해 보세요.
2. Core Profile과 Compatibility Profile의 가장 큰 차이점 세 가지를 정리하고, 현대 3D 그래픽스 학습에서 Core Profile을 사용해야 하는 이유를 설명하세요.
3. 아래의 전통적(Bind-to-Edit) 코드와 동일한 동작을 수행하는 OpenGL 4.6 DSA 코드를 작성해 보세요.
   - 버퍼 ID를 하나 생성하고, `float` 배열 `vertices`의 내용을 불변 저장소(Immutable Storage)로 업로드합니다.
4. Direct State Access(DSA)를 사용했을 때 C++ 클래스(예: `Buffer`, `Texture`)의 캡슐화가 전통적 방식에 비해 왜 더 안전하고 단순해지는지 구체적인 예시와 함께 설명하세요.
5. OpenGL 4.6과 Vulkan(또는 Direct3D 12)을 비교했을 때, 각각 어떤 종류의 프로젝트나 학습 단계에 더 적합한지 자신의 언어로 정리해 보세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 창(GLFW/GLAD) ▶](ch02-개발환경설정과첫창.md)
