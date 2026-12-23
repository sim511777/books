# 2장. 개발 환경 설정과 Win32 창

📖 [◀ 이전: 1장. Direct3D 12란 무엇인가](ch01-Direct3D12란무엇인가.md) | [목차](00-목차.md) | [다음: 3장. DXGI, Device, Command Queue와 Swap Chain ▶](ch03-DXGIDeviceCommandQueue와SwapChain.md)

---

Direct3D 12를 학습할 때 가장 먼저 넘어야 할 문턱은 깔끔한 **C++20 빌드 환경**과 **Win32 창(Window)**을 준비하는 일입니다. Direct3D는 Windows 운영체제의 네이티브 창 핸들(`HWND`) 위에 화면을 출력하며, 대부분의 핵심 인터페이스가 **COM(Component Object Model)** 객체로 제공됩니다.

이 장에서는 Visual Studio 2022와 CMake 양쪽에서 사용할 수 있는 프로젝트 구성을 정리하고, `HRESULT` 오류 처리, `ComPtr` 스마트 포인터, `DirectXMath` 기초를 익힌 뒤, 실제 D3D12 렌더러를 올릴 수 있는 깔끔한 C++20 **Win32 창 클래스와 게임 루프**를 구현합니다.

---

## 2.1 필수 개발 도구 설치

### 1. Visual Studio 2022 및 Windows SDK

Direct3D 12 개발에는 **Visual Studio 2022**(Community 무료 버전 포함)를 권장합니다. 설치 프로그램(Visual Studio Installer)에서 다음 워크로드를 선택합니다.

- **C++를 사용한 데스크톱 개발 (Desktop development with C++)**
  - MSVC v143 빌드 도구
  - Windows 10 SDK 또는 Windows 11 SDK (최신 버전 권장, `10.0.22621.0` 이상)
  - Windows용 C++ CMake 도구 (CMake 프로젝트 사용 시)

### 2. 그래픽 도구(Graphics Tools) 선택적 기능 활성화

D3D12의 **디버그 레이어(`ID3D12Debug`)**는 Windows의 선택적 기능인 **그래픽 도구(Graphics Tools)**에 포함되어 있습니다. 이를 설치하지 않으면 3장에서 디버그 레이어를 활성화할 때 오류가 발생합니다.

Windows 설정에서 **시스템 → 선택적 기능 → 기능 보기/추가 → "그래픽 도구(Graphics Tools)"**를 검색해 설치하거나, 관리자 권한 PowerShell에서 다음 명령을 실행할 수 있습니다.

```powershell
Add-WindowsCapability -Online -Name Tools.Graphics.DirectX~~~~0.0.1.0
```

> **참고**: 그래픽 도구 패키지는 디버그 레이어뿐 아니라 Microsoft의 공식 GPU 캡처·분석 도구인 **PIX on Windows**를 사용할 때도 활용됩니다.

### 3. 유용한 외부 헤더: `d3dx12.h`

Windows SDK에는 핵심 `d3d12.h`와 `dxgi1_6.h`가 기본 포함되어 있지만, 구조체 초기화를 간편하게 도와주는 `CD3DX12_*` 헬퍼(`d3dx12.h`)는 별도의 **Microsoft/DirectX-Headers** 저장소에서 배포됩니다. vcpkg로 설치하거나 저장소에서 `d3dx12.h` 헤더만 프로젝트의 `include/` 폴더에 복사해 두면 매우 편리합니다. (이 책의 1부에서는 `d3dx12.h` 없이도 완전히 동작하는 순수 SDK 코드를 기준으로 설명하고, 필요한 경우 헬퍼의 대응 형태도 함께 소개합니다.)

---

## 2.2 프로젝트 구성: Visual Studio와 CMake

권장 폴더 구조는 다음과 같습니다.

```text
D3D12Starter/
├── CMakeLists.txt
├── src/
│   ├── main.cpp
│   ├── Core.h          // 공통 헤더, ThrowIfFailed, ComPtr 별칭
│   ├── Window.h        // Win32 창 래퍼
│   └── Window.cpp
└── shaders/            // 6장 이후 HLSL 파일 배치
```

### CMakeLists.txt 예제

Visual Studio 2022에서 폴더 열기(Open Folder)로 바로 빌드하거나 명령줄에서 빌드할 수 있는 현대적인 `CMakeLists.txt`입니다.

```cmake
cmake_minimum_required(VERSION 3.24)
project(D3D12Starter LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(D3D12Starter WIN32
    src/main.cpp
    src/Window.cpp
    src/Window.h
    src/Core.h
)

target_compile_definitions(D3D12Starter PRIVATE
    UNICODE
    _UNICODE
    WIN32_LEAN_AND_MEAN
    NOMINMAX
)

target_compile_options(D3D12Starter PRIVATE
    $<$<CXX_COMPILER_ID:MSVC>:/W4 /permissive- /utf-8>
)

target_link_libraries(D3D12Starter PRIVATE
    d3d12.lib
    dxgi.lib
    dxguid.lib
    d3dcompiler.lib
)
```

주요 설정의 의미는 다음과 같습니다.

- `WIN32`: 콘솔 창 없이 Win32 GUI 서브시스템(`wWinMain`)으로 실행 파일을 생성합니다.
- `UNICODE`, `_UNICODE`: Win32 API가 멀티바이트(ANSI) 대신 UTF-16(`W` 접미사) 버전을 사용하도록 지정합니다.
- `WIN32_LEAN_AND_MEAN`: `<Windows.h>`가 불필요한 레거시 헤더를 끌어오지 않게 하여 컴파일 속도를 높입니다.
- `NOMINMAX`: `<Windows.h>`의 `min`/`max` 매크로가 `std::min`/`std::max`와 충돌하는 고질적인 문제를 막습니다.
- `/utf-8`: MSVC에서 소스 코드와 실행 문자 집합을 UTF-8로 해석하게 해 한글 문자열 깨짐이나 경고(C4819)를 방지합니다.

Visual Studio 프로젝트(`.sln`/`.vcxproj`)로 직접 생성할 경우에도 **프로젝트 속성 → C/C++ → 언어 → C++ 언어 표준**을 `ISO C++20 표준(/std:c++20)`으로 설정하고, **링커 → 입력 → 추가 종속성**에 `d3d12.lib;dxgi.lib;dxguid.lib;d3dcompiler.lib`를 추가하면 동일합니다.

---

## 2.3 COM, `ComPtr`, 그리고 현대적 `HRESULT` 오류 처리

Direct3D 12의 모든 핵심 객체(`ID3D12Device`, `ID3D12CommandQueue`, `ID3D12Resource` 등)는 **COM 인터페이스**입니다. COM 객체는 C++의 `delete`로 직접 해제하지 않고, 내부 **참조 카운트(Reference Count)**가 0이 될 때 자동으로 메모리를 해제하도록 `Release()`를 호출해야 합니다.

### `Microsoft::WRL::ComPtr` 사용법

매번 `Release()`를 직접 호출하면 예외 발생 시나 조기 `return` 시 메모리 누수가 쉽게 일어납니다. 따라서 Windows SDK가 기본 제공하는 RAII 스마트 포인터 `Microsoft::WRL::ComPtr<T>`를 반드시 사용합니다.

| 메서드 | 용도 및 주의사항 |
| --- | --- |
| `ptr.Get()` | 원시 포인터 `T*` 반환 (참조 카운트 변경 없음) |
| `ptr.GetAddressOf()` | `T**` 반환 (**기존 포인터를 해제하지 않음**. 이미 값이 있으면 누수 주의!) |
| `ptr.ReleaseAndGetAddressOf()` | 기존 포인터를 `Release()`한 뒤 `T**` 반환 (출력 매개변수에 안전) |
| `&ptr` | `ReleaseAndGetAddressOf()`와 동일하게 동작 (내부 연산자 오버로딩) |
| `ptr.Reset()` | 참조 카운트를 1 줄이고 내부 포인터를 `nullptr`로 설정 |
| `ptr.As(&other)` | 내부적으로 `QueryInterface`를 호출해 다른 인터페이스로 안전하게 변환 |

> **주의**: `ComPtr`에 대해 `std::move`나 대입 연산을 사용하면 참조 카운트가 자동으로 관리되지만, `GetAddressOf()`를 이미 채워진 `ComPtr`에 다시 넘기면 이전 COM 객체가 해제되지 않아 누수가 발생합니다. 출력 매개변수로 넘길 때는 가급적 `ReleaseAndGetAddressOf()` 또는 `&`를 사용하세요.

### C++20 `std::source_location`을 활용한 `ThrowIfFailed`

대부분의 Direct3D 함수는 성공/실패 코드를 담은 `HRESULT`를 반환합니다. `FAILED(hr)` 매크로로 매번 `if` 문을 작성하는 대신, 실패 시 파일명·줄 번호·함수명을 함께 예외로 던지는 헬퍼를 만들어 두면 디버깅이 훨씬 빨라집니다.

```cpp
// src/Core.h
#pragma once

#include <Windows.h>
#include <wrl/client.h>

#include <d3d12.h>
#include <dxgi1_6.h>
#include <DirectXMath.h>

#include <cstdint>
#include <format>
#include <source_location>
#include <stdexcept>
#include <string>

using Microsoft::WRL::ComPtr;

class DxException : public std::runtime_error
{
public:
    DxException(HRESULT hr, const std::source_location& loc)
        : std::runtime_error(std::format(
              "DirectX 오류 발생: HRESULT = 0x{:08X}\n  파일: {}\n  줄: {}\n  함수: {}",
              static_cast<std::uint32_t>(hr),
              loc.file_name(),
              loc.line(),
              loc.function_name()))
        , m_hr(hr)
    {
    }

    [[nodiscard]] HRESULT ErrorCode() const noexcept { return m_hr; }

private:
    HRESULT m_hr;
};

inline void ThrowIfFailed(
    HRESULT hr,
    const std::source_location& loc = std::source_location::current())
{
    if (FAILED(hr))
    {
        throw DxException(hr, loc);
    }
}
```

매크로(`#define ThrowIfFailed(x) ...`) 대신 C++20 `std::source_location::current()` 기본 인자를 사용하면 디버거 추적과 타입 안전성이 훨씬 좋아집니다.

---

## 2.4 `DirectXMath` 기초 맛보기

3D 그래픽스에서는 위치, 방향, 법선, 변환 행렬을 다루기 위해 SIMD(SSE2/AVX) 가속 수학 라이브러리가 필수입니다. Windows SDK에 기본 포함된 **`DirectXMath`**는 외부 의존성 없이 바로 사용할 수 있습니다.

- **저장용 타입 (Storage Types)**: 구조체 멤버 변수, 정점 버퍼, 상수 버퍼에 안전하게 저장하는 일반 자료형입니다.
  - `XMFLOAT2`, `XMFLOAT3`, `XMFLOAT4`
  - `XMFLOAT4X4`
- **연산용 타입 (SIMD Types)**: 16바이트 정렬된 CPU 레지스터에 매핑되어 빠른 벡터·행렬 연산을 수행합니다.
  - `XMVECTOR`, `XMMATRIX`

기본 사용 패턴은 **저장용 타입 → `XMLoad*` → 연산 → `XMStore*` → 저장용 타입**입니다.

```cpp
using namespace DirectX;

XMFLOAT3 a{ 1.0f, 2.0f, 3.0f };
XMFLOAT3 b{ 4.0f, 5.0f, 6.0f };

XMVECTOR va = XMLoadFloat3(&a);
XMVECTOR vb = XMLoadFloat3(&b);
XMVECTOR vc = XMVectorAdd(va, vb);

XMFLOAT3 c{};
XMStoreFloat3(&c, vc); // c = (5.0f, 7.0f, 9.0f)
```

> **팁**: `XMVECTOR`나 `XMMATRIX`를 힙 할당되는 클래스 멤버 변수로 직접 넣으면 16바이트 정렬 문제로 충돌할 수 있습니다. 클래스 멤버에는 항상 `XMFLOAT3`, `XMFLOAT4X4`를 사용하고, 함수 내부 지역 변수로만 `XMVECTOR`/`XMMATRIX`를 쓰는 것이 안전한 관용구입니다. `DirectXMath`의 행렬·카메라 변환은 9장에서 본격적으로 다룹니다.

---

## 2.5 Win32 창 클래스 설계와 구현

이제 D3D12 렌더러를 올릴 Win32 창을 C++20 클래스로 깔끔하게 캡슐화해 보겠습니다. 좋은 창 클래스는 다음 조건을 만족해야 합니다.

1. `HWND`와 창 크기(클라이언트 영역 너비/높이)를 정확히 관리한다.
2. `GWLP_USERDATA`를 사용해 정적 콜백(`StaticWndProc`)을 멤버 함수(`HandleMessage`)로 연결한다.
3. `WM_SIZE`에서 창 크기 변경 이벤트를 외부 콜백이나 플래그로 전달할 수 있도록 열어둔다. (10장의 `ResizeBuffers`에서 활용)
4. `WM_QUIT`을 수신하면 깔끔하게 루프를 종료한다.

### `src/Window.h`

```cpp
// src/Window.h
#pragma once

#include "Core.h"
#include <functional>

class Window
{
public:
    using ResizeCallback = std::function<void(std::uint32_t width, std::uint32_t height)>;

    Window(HINSTANCE hInstance, std::uint32_t width, std::uint32_t height, std::wstring title);
    ~Window();

    Window(const Window&) = delete;
    Window& operator=(const Window&) = delete;

    [[nodiscard]] HWND GetHandle() const noexcept { return m_hwnd; }
    [[nodiscard]] std::uint32_t GetWidth() const noexcept { return m_width; }
    [[nodiscard]] std::uint32_t GetHeight() const noexcept { return m_height; }
    [[nodiscard]] bool IsMinimized() const noexcept { return m_minimized; }

    void SetTitle(const std::wstring& title) const;
    void SetResizeCallback(ResizeCallback callback);

    // 대기 중인 Win32 메시지를 모두 처리하고, 종료 요청 시 false를 반환합니다.
    [[nodiscard]] bool PumpMessages() const;

private:
    static LRESULT CALLBACK StaticWndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam);
    LRESULT HandleMessage(UINT msg, WPARAM wParam, LPARAM lParam);

    HINSTANCE m_hInstance{};
    HWND m_hwnd{};
    std::wstring m_className{ L"D3D12StarterWindowClass" };
    std::uint32_t m_width{};
    std::uint32_t m_height{};
    bool m_minimized{};
    ResizeCallback m_onResize;
};
```

### `src/Window.cpp`

```cpp
// src/Window.cpp
#include "Window.h"

Window::Window(HINSTANCE hInstance, std::uint32_t width, std::uint32_t height, std::wstring title)
    : m_hInstance(hInstance)
    , m_width(width)
    , m_height(height)
{
    WNDCLASSEXW wc{};
    wc.cbSize = sizeof(WNDCLASSEXW);
    wc.style = CS_HREDRAW | CS_VREDRAW;
    wc.lpfnWndProc = &Window::StaticWndProc;
    wc.hInstance = m_hInstance;
    wc.hCursor = LoadCursorW(nullptr, IDC_ARROW);
    wc.hbrBackground = static_cast<HBRUSH>(GetStockObject(BLACK_BRUSH));
    wc.lpszClassName = m_className.c_str();

    if (!RegisterClassExW(&wc))
    {
        throw std::runtime_error("Win32 창 클래스 등록에 실패했습니다.");
    }

    // 클라이언트 영역(실제 그리기 영역)이 정확히 width x height가 되도록 창 전체 크기 계산
    RECT rect{ 0, 0, static_cast<LONG>(m_width), static_cast<LONG>(m_height) };
    const DWORD style = WS_OVERLAPPEDWINDOW;
    AdjustWindowRect(&rect, style, FALSE);

    m_hwnd = CreateWindowExW(
        0,
        m_className.c_str(),
        title.c_str(),
        style,
        CW_USEDEFAULT,
        CW_USEDEFAULT,
        rect.right - rect.left,
        rect.bottom - rect.top,
        nullptr,
        nullptr,
        m_hInstance,
        this); // WM_NCCREATE에서 Window* 포인터를 꺼낼 수 있도록 전달

    if (!m_hwnd)
    {
        throw std::runtime_error("Win32 창 생성에 실패했습니다.");
    }

    ShowWindow(m_hwnd, SW_SHOW);
    UpdateWindow(m_hwnd);
}

Window::~Window()
{
    if (m_hwnd)
    {
        DestroyWindow(m_hwnd);
        m_hwnd = nullptr;
    }
    UnregisterClassW(m_className.c_str(), m_hInstance);
}

void Window::SetTitle(const std::wstring& title) const
{
    SetWindowTextW(m_hwnd, title.c_str());
}

void Window::SetResizeCallback(ResizeCallback callback)
{
    m_onResize = std::move(callback);
}

bool Window::PumpMessages() const
{
    MSG msg{};
    while (PeekMessageW(&msg, nullptr, 0, 0, PM_REMOVE))
    {
        if (msg.message == WM_QUIT)
        {
            return false;
        }
        TranslateMessage(&msg);
        DispatchMessageW(&msg);
    }
    return true;
}

LRESULT CALLBACK Window::StaticWndProc(HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam)
{
    Window* window = nullptr;

    if (msg == WM_NCCREATE)
    {
        auto* cs = reinterpret_cast<CREATESTRUCTW*>(lParam);
        window = static_cast<Window*>(cs->lpCreateParams);
        SetWindowLongPtrW(hwnd, GWLP_USERDATA, reinterpret_cast<LONG_PTR>(window));
        window->m_hwnd = hwnd;
    }
    else
    {
        window = reinterpret_cast<Window*>(GetWindowLongPtrW(hwnd, GWLP_USERDATA));
    }

    if (window)
    {
        return window->HandleMessage(msg, wParam, lParam);
    }
    return DefWindowProcW(hwnd, msg, wParam, lParam);
}

LRESULT Window::HandleMessage(UINT msg, WPARAM wParam, LPARAM lParam)
{
    switch (msg)
    {
    case WM_SIZE:
    {
        const auto newWidth = static_cast<std::uint32_t>(LOWORD(lParam));
        const auto newHeight = static_cast<std::uint32_t>(HIWORD(lParam));
        m_minimized = (wParam == SIZE_MINIMIZED) || (newWidth == 0) || (newHeight == 0);

        if (!m_minimized && (newWidth != m_width || newHeight != m_height))
        {
            m_width = newWidth;
            m_height = newHeight;
            if (m_onResize)
            {
                m_onResize(m_width, m_height);
            }
        }
        return 0;
    }
    case WM_KEYDOWN:
        if (wParam == VK_ESCAPE)
        {
            PostQuitMessage(0);
            return 0;
        }
        break;
    case WM_DESTROY:
        PostQuitMessage(0);
        return 0;
    default:
        break;
    }

    return DefWindowProcW(m_hwnd, msg, wParam, lParam);
}
```

### `AdjustWindowRect`를 사용하는 이유

`CreateWindowExW`에 바로 `1280, 720`을 넘기면 **제목 표시줄과 창 테두리 두께**가 포함된 전체 창 크기가 `1280×720`이 되어, 실제 렌더링 영역(클라이언트 영역)은 `1264×681` 같은 애매한 크기가 됩니다. `AdjustWindowRect`를 사용하면 정확히 `1280×720` 클라이언트 영역을 확보할 수 있습니다.

---

## 2.6 논블로킹 메시지 루프와 프레임 타이머

일반적인 업무용 GUI 앱은 메시지 큐가 비어 있으면 CPU를 쉬게 하는 `GetMessage()`를 사용합니다. 하지만 실시간 3D 애플리케이션은 사용자 입력이 없을 때도 **매 프레임 끊임없이 장면을 갱신하고 렌더링**해야 하므로, 메시지가 없어도 즉시 반환하는 **`PeekMessageW(..., PM_REMOVE)`**를 사용합니다.

아래 `src/main.cpp`는 고해상도 타이머(`std::chrono::steady_clock`)로 델타 타임과 FPS를 계산하여 창 제목에 표시하는 완성된 진입점입니다.

```cpp
// src/main.cpp
#include "Window.h"
#include <chrono>

int WINAPI wWinMain(HINSTANCE hInstance, HINSTANCE, PWSTR, int)
{
    // 고해상도 모니터(125%, 150% 배율)에서 창이 흐릿하게 확대되는 현상을 방지합니다.
    SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2);

    try
    {
        Window window(hInstance, 1280, 720, L"Direct3D 12 Starter");

        using Clock = std::chrono::steady_clock;
        auto prevTime = Clock::now();
        double elapsedSec = 0.0;
        std::uint32_t frameCount = 0;

        while (window.PumpMessages())
        {
            const auto now = Clock::now();
            const float deltaTime = std::chrono::duration<float>(now - prevTime).count();
            prevTime = now;

            // 1초마다 FPS와 평균 프레임 시간을 제목 표시줄에 출력합니다.
            elapsedSec += deltaTime;
            ++frameCount;
            if (elapsedSec >= 1.0)
            {
                const double fps = static_cast<double>(frameCount) / elapsedSec;
                const double msPerFrame = (elapsedSec * 1000.0) / static_cast<double>(frameCount);
                window.SetTitle(std::format(
                    L"Direct3D 12 Starter | {:.1f} FPS ({:.3f} ms)", fps, msPerFrame));
                elapsedSec = 0.0;
                frameCount = 0;
            }

            if (!window.IsMinimized())
            {
                // 3장·4장에서 여기에 D3D12 Render() 호출을 연결합니다.
            }
        }
    }
    catch (const std::exception& ex)
    {
        const std::string msg = ex.what();
        const std::wstring wmsg(msg.begin(), msg.end());
        MessageBoxW(nullptr, wmsg.c_str(), L"치명적 오류", MB_OK | MB_ICONERROR);
        return EXIT_FAILURE;
    }

    return EXIT_SUCCESS;
}
```

### 실행 결과 확인

프로젝트를 빌드하고 실행하면 검은색 배경의 `1280×720` 창이 열리며, 제목 표시줄에 약 1초마다 갱신되는 FPS와 프레임 타임(ms)이 표시됩니다. `Esc` 키를 누르거나 닫기 버튼을 클릭하면 `WM_QUIT`을 통해 안전하게 종료됩니다.

> **참고**: `Render()` 안에는 아직 아무 작업도 없고 VSync 대기도 걸려 있지 않기 때문에, CPU가 허용하는 최대 속도로 루프가 돌면서 FPS가 수십만 단위로 매우 높게 표시되는 것이 정상입니다. 3장에서 스왑 체인의 `Present(1, 0)`을 연결하면 모니터 주사율(60Hz/120Hz/144Hz 등)에 맞춰 자연스럽게 동기화됩니다.

---

## 요약

- D3D12 개발을 위해 **Visual Studio 2022**, 최신 **Windows SDK**, 그리고 디버그 레이어를 담은 **그래픽 도구(Graphics Tools)** 선택적 기능을 설치합니다.
- `WIN32_LEAN_AND_MEAN`, `NOMINMAX`, `UNICODE`와 **C++20** 설정으로 깔끔한 CMake/VS 프로젝트를 구성하고 `d3d12.lib`, `dxgi.lib`, `dxguid.lib`, `d3dcompiler.lib`를 링크합니다.
- COM 객체의 수명은 **`Microsoft::WRL::ComPtr`**로 자동 관리하고, `HRESULT` 오류는 C++20 `std::source_location`을 활용한 **`ThrowIfFailed`**로 즉시 포착합니다.
- **`DirectXMath`**에서는 클래스 멤버에 `XMFLOAT*`를 저장하고, 연산 시 `XMLoad*`/`XMStore*`로 `XMVECTOR`/`XMMATRIX`를 사용합니다.
- 실시간 렌더링 루프는 `GetMessage()` 대신 **`PeekMessageW()`** 기반의 논블로킹 방식으로 작성하며, `AdjustWindowRect`와 Per-Monitor DPI 인식을 적용해 정확한 클라이언트 영역을 확보합니다.

---

## 연습문제

1. `NOMINMAX` 매크로를 정의하지 않으면 `<Windows.h>`와 C++ 표준 라이브러리 `<algorithm>` 사이에서 어떤 컴파일 오류가 발생하는지 확인하고 설명해 보세요.
2. `ComPtr<T>`의 `GetAddressOf()`와 `ReleaseAndGetAddressOf()`의 차이점을 설명하고, 이미 유효한 객체를 가리키는 `ComPtr`에 `GetAddressOf()`를 전달할 때 발생하는 문제를 정리해 보세요.
3. 실시간 3D 게임 루프에서 `GetMessage()` 대신 `PeekMessage()`를 사용해야 하는 이유를 설명해 보세요.
4. `Window` 클래스에서 `WM_KEYDOWN` 이벤트가 발생할 때 `F11` 키로 테두리 없는 전체 화면(Borderless Fullscreen) 전환 토글을 요청할 수 있도록 `KeyCallback`을 추가해 보세요.
5. 창이 최소화되었을 때(`m_minimized == true`) CPU 점유율을 100%로 낭비하지 않도록 `main.cpp` 루프에 `std::this_thread::sleep_for` 또는 `WaitMessage()`를 적용해 보고, 창을 다시 복원했을 때 정상 동작하는지 확인해 보세요.

---

📖 [◀ 이전: 1장. Direct3D 12란 무엇인가](ch01-Direct3D12란무엇인가.md) | [목차](00-목차.md) | [다음: 3장. DXGI, Device, Command Queue와 Swap Chain ▶](ch03-DXGIDeviceCommandQueue와SwapChain.md)
