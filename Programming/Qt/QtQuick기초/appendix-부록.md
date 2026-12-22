# 부록. Qt Quick / QML 빠른 참조

📖 [◀ 이전: 18장. 실전 프로젝트: 스마트 디바이스 모니터](ch18-실전프로젝트스마트디바이스모니터.md) | [목차](00-목차.md)

---

이 부록은 Qt 6 / C++20 프로젝트 개발 중 자주 확인하는 QML 핵심 타입, 레이아웃 규칙, `QML_ELEMENT`·CMake 템플릿, QWidgets와 Qt Quick 비교표를 한곳에 모은 빠른 참조표입니다.

---

## A.1 핵심 QML 타입 요약

| 모듈 | 타입 | 주요 용도 |
| --- | --- | --- |
| `QtQuick` | `Item` | 시각 요소가 없는 기본 컨테이너 / 좌표 기준점 |
| `QtQuick` | `Rectangle` | 배경색, 테두리(`border`), 둥근 모서리(`radius`) 사각형 |
| `QtQuick` | `Text` | 텍스트 표시 (`font`, `elide`, `wrapMode`) |
| `QtQuick` | `Image` | 이미지 표시 (`sourceSize`, `asynchronous`, `fillMode`) |
| `QtQuick` | `Loader` | 컴포넌트 지연 로딩 및 동적 교체 |
| `QtQuick` | `Repeater` | 모델 기반으로 소규모 정적 요소 반복 생성 |
| `QtQuick` | `ListView` / `GridView` | 대량 데이터용 가상화 스크롤 뷰 |
| `QtQuick` | `Flickable` | 관성 스크롤 가능 컨테이너 |
| `QtQuick` | `Timer` | 주기적/지연 작업 타이머 (`interval`, `repeat`, `running`) |
| `QtQuick` | `TapHandler` / `DragHandler` | Qt 6 권장 입력 핸들러 (멀티터치 친화적) |
| `QtQuick.Controls` | `ApplicationWindow` | `header`, `footer`, `menuBar`를 갖춘 최상위 창 |
| `QtQuick.Controls` | `Button`, `TextField`, `ComboBox`, `Slider` | 표준 입력 컨트롤 |
| `QtQuick.Controls` | `StackView`, `SwipeView`, `TabBar` | 화면 전환 및 내비게이션 |
| `QtQuick.Controls` | `Dialog`, `Popup`, `Drawer` | 모달·오버레이·사이드 패널 |
| `QtCore` | `Settings` | OS 표준 위치에 경량 사용자 설정 저장 |

---

## A.2 레이아웃 시스템 빠른 선택 가이드

| 레이아웃 방식 | 특징 | 권장 상황 |
| --- | --- | --- |
| `anchors` | 형제 또는 부모와의 상대 위치 고정 | 아이콘+텍스트 정렬, 배경 채우기(`anchors.fill: parent`) |
| `Row` / `Column` / `Grid` | 자식 크기를 바꾸지 않고 단순히 배치 | 고정 크기 버튼 묶음, 툴바 아이콘 나열 |
| `RowLayout` / `ColumnLayout` / `GridLayout` | 창 크기에 따라 자식 크기를 신축 조절 (`Layout.fillWidth`) | 반응형 데스크톱·대시보드 메인 화면 |
| `StackLayout` | 여러 자식 중 `currentIndex` 하나만 표시 | 탭 콘텐츠 전환 |

> **참고**: `RowLayout`/`ColumnLayout` 내부 자식에는 `anchors`를 사용하지 말고 `Layout.alignment`, `Layout.fillWidth`, `Layout.preferredWidth` 같은 **첨부 프로퍼티(attached property)**를 사용해야 충돌이 발생하지 않습니다.

---

## A.3 `QML_ELEMENT` 및 C++ 연동 치트시트

```cpp
// BackendController.h
#pragma once

#include <QObject>
#include <QQmlEngine>
#include <QString>

class BackendController : public QObject {
    Q_OBJECT
    QML_ELEMENT
    // 싱글톤으로 만들 경우 아래 매크로 추가:
    // QML_SINGLETON

    Q_PROPERTY(QString status READ status WRITE setStatus NOTIFY statusChanged)
    Q_PROPERTY(int count READ count CONSTANT)

public:
    explicit BackendController(QObject* parent = nullptr) : QObject(parent) {}

    QString status() const { return m_status; }
    void setStatus(const QString& s) {
        if (m_status == s) return;
        m_status = s;
        emit statusChanged();
    }

    int count() const { return m_count; }

    Q_INVOKABLE void reset() {
        m_count = 0;
        setStatus(QStringLiteral("Ready"));
    }

signals:
    void statusChanged();

private:
    QString m_status = QStringLiteral("Idle");
    int m_count = 0;
};
```

| 매크로 | 역할 |
| --- | --- |
| `QML_ELEMENT` | C++ 클래스를 현재 QML 모듈의 인스턴스화 가능 타입으로 자동 등록 |
| `QML_SINGLETON` | 모듈당 단 하나의 인스턴스만 생성하는 싱글톤 타입으로 등록 |
| `QML_UNCREATABLE("reason")` | QML에서 직접 생성 불가, C++에서 반환·전달하는 타입으로만 노출 |
| `QML_ANONYMOUS` | QML 타입 이름은 없지만 프로퍼티·시그널은 메타시스템으로 노출 |
| `Q_ENUM(MyEnum)` | C++ 열거형을 QML에서 `Type.EnumValue` 형태로 참조 가능하게 노출 |

---

## A.4 Qt 6 + C++20 표준 `CMakeLists.txt` 템플릿

새 Qt Quick 프로젝트를 시작할 때 그대로 복사해 사용할 수 있는 최소 표준 템플릿입니다.

```cmake
cmake_minimum_required(VERSION 3.21)
project(MyQtQuickApp VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 REQUIRED COMPONENTS Quick QuickControls2)

qt_standard_project_setup(REQUIRES 6.5)

qt_add_executable(appMyQtQuickApp
    src/main.cpp
)

qt_add_qml_module(appMyQtQuickApp
    URI MyApp
    VERSION 1.0
    QML_FILES
        qml/Main.qml
    SOURCES
        src/BackendController.h
        src/BackendController.cpp
)

target_link_libraries(appMyQtQuickApp
    PRIVATE Qt6::Quick Qt6::QuickControls2
)

include(GNUInstallDirs)
install(TARGETS appMyQtQuickApp
    BUNDLE  DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

qt_generate_deploy_qml_app_script(
    TARGET appMyQtQuickApp
    OUTPUT_SCRIPT deploy_script
    NO_UNSUPPORTED_PLATFORM_ERROR
)
install(SCRIPT ${deploy_script})
```

---

## A.5 QWidgets vs Qt Quick 비교표

| 비교 항목 | Qt Widgets (QWidgets) | Qt Quick / QML |
| --- | --- | --- |
| UI 작성 방식 | 명령형 C++ 또는 `.ui` 디자이너 | 선언적 QML + 프로퍼티 바인딩 |
| 렌더링 백엔드 | 소프트웨어(CPU) 중심 (`QPainter`) | GPU 가속 Scene Graph (RHI: Vulkan/Metal/D3D/OpenGL) |
| 애니메이션·전환 | 제한적 (`QPropertyAnimation` 수동 조합) | 네이티브 내장 (`Behavior`, `Transition`, 60fps+) |
| 터치·모바일·임베디드 | 데스크톱 위주 | 데스크톱 + 모바일 + 임베디드 최적화 |
| 복잡한 전통적 데스크톱 폼 | 매우 성숙 (`QMainWindow`, `QDockWidget`, `QTableWidget`) | Controls 2로 대응하나 매우 복잡한 표/도킹은 추가 작업 필요 |
| 디자인 커스터마이징 | QSS(CSS 유사) 또는 `QStyle` | QML 컴포넌트로 픽셀 단위 자유로운 커스터마이징 |
| 데이터 모델 | `QAbstractItemModel` | 동일한 `QAbstractItemModel` / `QAbstractListModel` 재사용 |
| 학습 곡선 | C++ 단일 언어로 익숙 | QML + 바인딩 + C++ 연동 개념 필요 |

> **선택 팁**: 전통적인 엔지니어링 툴·IDE 스타일의 복잡한 테이블/도킹 UI는 QWidgets가 빠르고, 모던 대시보드·터치스크린·브랜드 맞춤형 UI·임베디드 디스플레이는 Qt Quick/QML이 압도적으로 유리합니다.

---

## A.6 유용한 환경 변수 및 CLI 도구

| 항목 | 예시 | 용도 |
| --- | --- | --- |
| `QSG_VISUALIZE` | `overdraw`, `batches`, `clip` | Scene Graph 렌더링 디버깅 시각화 |
| `QSG_RHI_BACKEND` | `vulkan`, `d3d11`, `metal`, `opengl` | RHI 그래픽스 백엔드 강제 지정 |
| `QT_QUICK_CONTROLS_STYLE` | `Basic`, `Fusion`, `Material`, `Universal` | Qt Quick Controls 스타일 지정 |
| `QT_QPA_PLATFORM` | `offscreen`, `wayland`, `xcb` | 윈도우 시스템 플랫폼 플러그인 지정 |
| `qmllint` | `qmllint qml/Main.qml` | QML 정적 분석 및 AOT 컴파일 경고 검사 |
| `qmlformat` | `qmlformat -i qml/Main.qml` | QML 코드 자동 포맷팅 |
| `qml` | `qml qml/Preview.qml` | C++ 컴파일 없이 단일 QML 파일 즉시 미리보기 |

---

📖 [◀ 이전: 18장. 실전 프로젝트: 스마트 디바이스 모니터](ch18-실전프로젝트스마트디바이스모니터.md) | [목차](00-목차.md)
