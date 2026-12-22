# 1장. Qt Quick과 QML이란 무엇인가

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

현대 소프트웨어의 사용자 인터페이스는 더 이상 고정된 창 안에 버튼과 텍스트 상자만 나열하는 수준에 머무르지 않습니다. 고해상도(HiDPI) 모니터, 터치 제스처, 부드러운 60fps/120fps 애니메이션, 다크 모드 전환, 그리고 데스크톱부터 임베디드 디스플레이와 모바일 기기까지 하나의 코드베이스로 대응하는 반응형 UI가 기본 요구 사항이 되었습니다.

Qt 6 생태계에서 이러한 요구를 정면으로 해결하는 핵심 기술이 **Qt Quick**과 **QML(Qt Modeling Language)**입니다. 이 장에서는 QML이 왜 탄생했는지, 기존의 명령형 UI(예: Qt Widgets)와 무엇이 다른지, 내부적으로 어떤 렌더링 아키텍처를 사용하는지, 그리고 실무에서 C++20과 어떻게 역할을 나누는지 차근차근 살펴봅니다.

---

## 1.1 명령형 UI vs 선언적 UI 패러다임

GUI 프로그래밍은 크게 **명령형(Imperative)** 방식과 **선언적(Declarative)** 방식으로 나눌 수 있습니다.

- **명령형 UI**: "버튼을 생성하고, 좌표를 `(20, 40)`으로 옮기고, 크기를 `120x40`으로 설정하고, 클릭되면 텍스트를 바꾸어라"처럼 **어떻게(How)** UI를 만들고 갱신할지를 단계별로 코드에 지시합니다.
- **선언적 UI**: "화면 중앙에 둥근 사각형이 있고, 그 안의 텍스트는 현재 `count` 값과 연동된다"처럼 UI가 **무엇이어야 하는지(What)**를 기술합니다. 상태(`count`)가 바뀌면 UI는 프레임워크가 알아서 갱신합니다.

### Qt Widgets(명령형)와 QML(선언적) 코드 비교

간단한 카운터 UI를 두 방식으로 작성해 비교해 보겠습니다. 먼저 Qt Widgets(C++20) 코드입니다.

```cpp
// 명령형 방식: Qt Widgets (C++20)
#include <QApplication>
#include <QLabel>
#include <QPushButton>
#include <QVBoxLayout>
#include <QWidget>

int main(int argc, char* argv[]) {
    QApplication app(argc, argv);

    QWidget window;
    window.setWindowTitle("카운터");
    window.resize(300, 180);

    auto* layout = new QVBoxLayout(&window);
    auto* label = new QLabel("현재 값: 0");
    label->setAlignment(Qt::AlignCenter);

    auto* button = new QPushButton("증가");
    layout->addWidget(label);
    layout->addWidget(button);

    int count = 0;
    QObject::connect(button, &QPushButton::clicked, [&]() {
        ++count;
        label->setText(QString("현재 값: %1").arg(count));
    });

    window.show();
    return app.exec();
}
```

이 코드에서는 `count`가 바뀔 때마다 개발자가 직접 `label->setText(...)`를 호출해야 합니다. 만약 `count`를 표시하는 위젯이 10개로 늘어난다면, 값이 바뀔 수 있는 모든 지점에서 10개의 위젯을 빠짐없이 갱신해야 합니다.

이제 같은 기능을 QML(선언적 방식)로 작성해 보겠습니다.

```qml
// 선언적 방식: Qt Quick / QML (Qt 6)
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts

ApplicationWindow {
    width: 300
    height: 180
    visible: true
    title: "카운터"

    property int count: 0

    ColumnLayout {
        anchors.centerIn: parent
        spacing: 12

        Label {
            text: `현재 값: ${count}`
            Layout.alignment: Qt.AlignHCenter
        }

        Button {
            text: "증가"
            Layout.alignment: Qt.AlignHCenter
            onClicked: count += 1
        }
    }
}
```

QML 코드에서 가장 눈에 띄는 점은 `text: \`현재 값: ${count}\`` 부분입니다. 이 코드는 단순한 초기값 대입이 아니라 **프로퍼티 바인딩(Property Binding)**입니다. `count`가 바뀌는 순간, 개발자가 별도로 `label.text = ...`을 호출하지 않아도 QML 엔진이 의존성을 추적해 화면의 텍스트를 자동으로 갱신합니다. 또한 UI의 계층 구조(들여쓰기)가 화면에 보이는 부모-자식 구조와 그대로 일치하므로 디자이너와 개발자 모두 구조를 직관적으로 파악할 수 있습니다.

> **참고**: Qt 6부터는 `import QtQuick`처럼 메이저·마이너 버전 번호(`2.15` 등)를 생략하는 것이 권장됩니다. 엔진이 현재 설치된 Qt 버전에 맞는 최신 모듈을 자동으로 선택합니다.

---

## 1.2 Qt Quick과 QML의 관계

입문자들이 가장 자주 혼동하는 용어가 **QML**과 **Qt Quick**입니다. 두 용어는 밀접하게 연결되어 있지만 서로 다른 계층을 의미합니다.

| 계층 | 이름 | 역할 |
| :--- | :--- | :--- |
| 언어 / 런타임 | **QML** (`QtQml`) | 객체 트리, 프로퍼티 바인딩, 시그널/슬롯, JavaScript 표현식을 지원하는 선언적 언어 및 엔진 |
| 시각적 UI 프레임워크 | **Qt Quick** (`QtQuick`) | `Item`, `Rectangle`, `Text`, `Image`, 앵커, 애니메이션, 입력 핸들러 등 GPU 기반 시각 타입 제공 |
| 표준 위젯 라이브러리 | **Qt Quick Controls 2** (`QtQuick.Controls`) | `Button`, `TextField`, `ComboBox`, `Slider`, `ApplicationWindow` 등 데스크톱/모바일용 기성 컨트롤 제공 |
| 레이아웃 유틸리티 | **Qt Quick Layouts** (`QtQuick.Layouts`) | `RowLayout`, `ColumnLayout`, `GridLayout` 등 자동 크기 조정 레이아웃 제공 |

정리하면 **QML은 언어**이고, **Qt Quick은 QML로 UI를 그리기 위해 Qt가 제공하는 표준 그래픽 라이브러리**입니다. QML 자체는 GUI가 없는 비시각적 객체(`QtObject`, `Timer`, 커스텀 C++ 백엔드 모델 등)를 조립하는 데에도 쓸 수 있습니다.

---

## 1.3 씬 그래프(Scene Graph)와 GPU 가속 렌더링

Qt Quick이 Qt Widgets보다 애니메이션, 투명도 블렌딩, 스케일링, 회전, 셰이더 효과에서 월등히 부드러운 이유는 렌더링 아키텍처의 근본적인 차이 때문입니다.

### QPainter 기반 vs 씬 그래프 기반

- **Qt Widgets (`QPainter`)**: 전통적으로 CPU가 매번 다시 그려야 하는 **즉시 모드(Immediate Mode)** 성격의 2D 래스터 엔진을 사용합니다. 화면 일부가 바뀔 때마다 위젯의 `paintEvent()`가 호출되어 픽셀을 다시 계산합니다.
- **Qt Quick (Scene Graph)**: UI 요소들을 GPU가 이해할 수 있는 트리 구조(노드 그래프)로 메모리에 유지하는 **리테인드 모드(Retained Mode)** 렌더링을 사용합니다. QML의 `Rectangle`, `Text`, `Image`는 내부적으로 씬 그래프 노드로 변환되며, 프레임이 바뀔 때 변경된 부분만 업데이트한 뒤 GPU에 일괄 드로우 콜(Batching)로 전송합니다.

### Qt 6 RHI(Rendering Hardware Interface)

Qt 5 시절에는 씬 그래프가 사실상 OpenGL에 강하게 의존했습니다. 하지만 Qt 6에서는 **RHI(Rendering Hardware Interface)** 추상화 계층이 도입되어, 동일한 QML 코드가 운영체제에 맞는 네이티브 GPU 백엔드로 렌더링됩니다.

| 운영체제 / 플랫폼 | 기본 Qt 6 RHI 백엔드 |
| :--- | :--- |
| Windows | Direct3D 11 (또는 Direct3D 12, Vulkan 선택 가능) |
| macOS / iOS | Metal |
| Linux / Android | Vulkan (또는 OpenGL 폴백) |
| 임베디드 Linux | OpenGL ES / Vulkan |

이 덕분에 개발자는 플랫폼별 그래픽 API 코드를 직접 작성하지 않고도 `NumberAnimation`, `Opacity`, `Scale`, `Rotation`, `ShaderEffect` 같은 효과를 GPU 하드웨어 가속으로 안정적인 프레임률에 실행할 수 있습니다.

### QML 앱이 화면에 그려지기까지의 흐름

애플리케이션이 시작되면 Qt Quick 엔진은 크게 네 단계를 거쳐 QML 코드를 실제 화면 픽셀로 바꿉니다.

```text
[1] .qml 파일 / 컴파일된 바이트코드
         │  (QQmlApplicationEngine 로딩)
         ▼
[2] QML 객체 트리 & 프로퍼티 바인딩 그래프 생성
         │  (QObject 기반 메모리 구조)
         ▼
[3] 씬 그래프(Scene Graph) 노드 동기화
         │  (GUI 스레드 → 렌더 스레드)
         ▼
[4] RHI(Direct3D / Metal / Vulkan / OpenGL) GPU 드로우 콜
```

여기서 눈여겨볼 점은 **GUI 스레드와 렌더 스레드의 분리**입니다(플랫폼에 따라 Threaded Render Loop 기본 활성). UI 요소의 프로퍼티 변경이나 이벤트 처리는 GUI 스레드에서 이루어지고, 실제 GPU 드로우 명령은 별도의 렌더 스레드에서 병렬로 실행됩니다. 따라서 짧은 JS 처리와 애니메이션이 겹쳐도 프레임 드롭을 최소화할 수 있습니다.

> **참고**: 그래픽 드라이버가 없거나 원격 헤드리스 서버 환경에서 테스트해야 할 때는 환경 변수 `QSG_RHI_BACKEND=software` 또는 `QT_QUICK_BACKEND=software`를 설정해 소프트웨어 렌더러로 실행할 수 있습니다.

---

## 1.4 QML과 C++20의 역할 분담

"QML을 쓰면 JavaScript만으로 전체 앱을 만들어야 하나요?"라는 질문을 자주 받습니다. 답은 **아니요**입니다. 실무에서 권장하는 Qt Quick 애플리케이션 아키텍처는 **QML과 C++20의 명확한 역할 분담**을 따릅니다.

### 권장 아키텍처 원칙

- **QML의 역할 (프레젠테이션 계층)**:
  - 화면 배치, 레이아웃, 반응형 크기 조정
  - 색상, 폰트, 테마(라이트/다크 모드)
  - 상태 전환 및 애니메이션
  - 사용자 입력을 받아 백엔드 메서드나 시그널로 전달
- **C++20의 역할 (도메인·비즈니스 로직 계층)**:
  - 네트워크 통신, 파일 입출력, 데이터베이스(SQLite 등)
  - 대량 데이터 가공, 시뮬레이션, 멀티스레딩(`QThread`, `QtConcurrent`)
  - 하드웨어/센서/시리얼 포트 제어
  - `QAbstractListModel` 기반의 고성능 데이터 모델 제공

QML 안에는 JavaScript 엔진이 내장되어 있어 간단한 조건문이나 문자열 포맷팅, 짧은 UI 보조 로직은 매우 편리하게 작성할 수 있습니다. 하지만 수천 건의 데이터를 정렬하거나 암호화·네트워크 파싱을 JavaScript로 처리하면 UI 스레드가 멈추고 메모리 사용량이 늘어나므로, 무거운 작업은 반드시 C++20 계층으로 내리는 것이 정석입니다.

```cpp
// 예시: C++20 백엔드에서 비즈니스 로직과 상태를 노출하는 개념 스케치
#include <QObject>
#include <QQmlEngine>
#include <QString>

class SensorController : public QObject {
    Q_OBJECT
    QML_ELEMENT
    Q_PROPERTY(double temperature READ temperature NOTIFY temperatureChanged)

public:
    explicit SensorController(QObject* parent = nullptr) : QObject(parent) {}
    double temperature() const noexcept { return m_temperature; }

    Q_INVOKABLE void reset() {
        m_temperature = 20.0;
        emit temperatureChanged();
    }

signals:
    void temperatureChanged();

private:
    double m_temperature{24.5};
};
```

위와 같이 `QML_ELEMENT` 매크로를 붙인 C++ 클래스는 별도의 복잡한 등록 코드 없이도 QML에서 일반 UI 타입처럼 바로 생성하고 바인딩할 수 있습니다. 이 기법은 4부(13장~14장)에서 깊이 다룹니다.

---

## 1.5 Qt Quick vs Qt Widgets vs Slint 비교

GUI 프로젝트를 시작할 때 가장 먼저 내리는 결정이 프레임워크 선택입니다. Qt 생태계 내부의 **Qt Widgets**와 **Qt Quick**, 그리고 최근 주목받는 선언적 Rust/C++ GUI 프레임워크인 **Slint**를 비교해 보겠습니다.

| 비교 항목 | Qt Quick / QML (Qt 6) | Qt Widgets (Qt 6) | Slint |
| :--- | :--- | :--- | :--- |
| UI 기술 방식 | 선언적(QML + JS 표현식) | 명령형(C++ 코드 또는 `.ui`) | 선언적(`.slint` DSL) |
| 렌더링 엔진 | GPU 씬 그래프(RHI) | CPU 래스터(`QPainter`) | GPU 또는 초경량 소프트웨어 렌더러 |
| 애니메이션·모던 UI | 매우 강력(기본 내장) | 제한적(별도 처리 부담) | 우수(선언적 애니메이션 내장) |
| 데스크톱 전통 컨트롤 | 양호(Controls 2 지속 강화) | 매우 성숙(수십 년간 검증) | 기본 위젯 중심(성장 중) |
| 메모리/바이너리 크기 | 중간(QML 엔진 포함) | 중간 | 매우 작음(MCU/임베디드 강점) |
| C++ 연동 성숙도 | 매우 높음(`QML_ELEMENT`, 모델/뷰) | 매우 높음(네이티브 C++) | 양호(C++·Rust·JS 지원) |
| 생태계·레퍼런스 | 매우 풍부(차량, 의료, 데스크톱) | 매우 풍부(레거시·CAD·IDE) | 빠르게 성장 중 |

### 언제 Qt Quick을 선택해야 하는가?

1. **터치 친화적 UI 또는 대시보드**: 키오스크, 차량용 인포테인먼트(IVI), 의료 장비, 산업용 HMI처럼 매끄러운 화면 전환과 시각적 완성도가 중요한 경우.
2. **크로스플랫폼 단일 UI**: 데스크톱(Windows/macOS/Linux)과 모바일(Android/iOS) 또는 임베디드 Linux를 하나의 코드로 지원해야 하는 경우.
3. **고빈도 데이터 시각화**: 실시간 센서 그래프, 커스텀 셰이더 효과, 투명 레이어가 겹쳐진 모던 디자인을 구현할 때.
4. **기존 Qt Widgets의 점진적 현대화**: `QQuickWidget`을 활용하면 기존 Qt Widgets 앱의 일부 영역만 Qt Quick으로 교체하는 하이브리드 전략도 가능합니다.

반면, 매우 복잡한 멀티도킹 패널과 수십 개의 전통적인 트리/테이블 편집 화면이 중심인 CAD·IDE류 데스크톱 도구는 여전히 Qt Widgets가 유리할 수 있습니다.

---

## 1.6 Qt 6에서의 현대적 개발 흐름

과거 Qt 5 자료를 보면 `qml.qrc`에 파일을 수동으로 나열하고, `main.cpp`에서 `qmlRegisterType<>()`를 길게 호출하며, `import QtQuick 2.15`처럼 버전을 일일이 적어 주던 방식이 흔했습니다. Qt 6에서는 이 과정이 대폭 현대화되었습니다.

- **CMake 표준화 및 `qt_add_qml_module`**: QML 파일, C++ 소스, 리소스를 하나의 CMake 명령으로 묶어 QML 모듈로 자동 빌드합니다.
- **버전 없는 `import`**: `import QtQuick`, `import QtQuick.Controls`처럼 간결하게 작성합니다.
- **선언적 타입 등록(`QML_ELEMENT`)**: 매크로 하나로 C++ 타입의 메타정보가 컴파일 타임에 자동 추출되어 `qmllint`와 QML Compiler가 타입을 정확히 검사할 수 있습니다.
- **QML Compiler(`qmlcachegen`)**: QML 코드와 타입이 명시된 바인딩 표현식을 빌드 타임에 C++ 코드로 컴파일(AOT)하여 런타임 성능과 시작 속도를 크게 높일 수 있습니다.
- **필수/읽기 전용 프로퍼티와 타입 안전성**: `required property`, `readonly property`, `pragma ComponentBehavior: Bound` 등 대규모 팀 프로젝트에 적합한 안전장치가 강화되었습니다.

아래 표는 인터넷에서 자주 보이는 Qt 5 예제와 이 책에서 사용하는 Qt 6 표준 방식의 차이를 한눈에 정리한 것입니다.

| 항목 | Qt 5 관례 (구형) | Qt 6 권장 방식 (현대적) |
| :--- | :--- | :--- |
| 빌드 시스템 | qmake (`.pro`) | CMake (`CMakeLists.txt`) + `qt_add_qml_module` |
| QML import | `import QtQuick 2.15` | `import QtQuick` (버전 생략) |
| 리소스 포함 | `qml.qrc` 수동 편집 | `qt_add_qml_module`이 자동 생성 |
| C++ 타입 등록 | `qmlRegisterType<T>(...)` | `QML_ELEMENT` 매크로 + `QML_SINGLETON` |
| 루트 QML 로딩 | `engine.load(QUrl("qrc:/main.qml"))` | `engine.loadFromModule("App", "Main")` |
| 그래픽 백엔드 | OpenGL 중심 | RHI (D3D11/12, Metal, Vulkan, OpenGL) |
| 정적 분석·포맷 | 제한적 | `qmllint`, `qmlformat`, `qmlls` 기본 제공 |
| 런타임 성능 최적화 | 인터프리터/캐시 중심 | `qmlcachegen` AOT C++ 컴파일 |

이 책의 모든 예제는 이러한 **Qt 6.x + CMake + C++20**의 최신 모범 사례를 기준으로 작성합니다.

---

## 요약

- **선언적 UI(QML)**는 UI의 최종 상태와 데이터 간의 관계를 기술하여, 상태가 바뀔 때 프레임워크가 자동으로 화면을 갱신하도록 합니다.
- **QML**은 선언적 언어이자 엔진이며, **Qt Quick**은 이를 기반으로 GPU 씬 그래프 위에서 동작하는 시각적 UI 프레임워크입니다.
- **Qt 6 씬 그래프**는 **RHI**를 통해 Direct3D, Metal, Vulkan, OpenGL을 추상화하여 고성능 크로스플랫폼 하드웨어 가속을 제공합니다.
- 실무에서는 **QML(UI·애니메이션·상태 표현)**과 **C++20(비즈니스 로직·데이터 모델·네트워크·스레드)**으로 역할을 명확히 분리하는 것이 핵심입니다.
- **Qt Quick**은 모던 대시보드, 임베디드 HMI, 크로스플랫폼 앱에 최적화되어 있으며, 전통적인 도킹/데스크톱 위젯 중심 앱은 Qt Widgets와 상호 보완적으로 선택할 수 있습니다.

---

## 연습문제

1. 명령형 UI와 선언적 UI의 차이를 "카운터 값이 10 이상일 때 경고 색상을 표시하는 라벨" 예제로 설명해 보세요. Qt Widgets 방식과 QML 방식에서 코드 수정 범위가 어떻게 달라지는지 정리해 보세요.
2. QML, `QtQuick`, `QtQuick.Controls`, `QtQuick.Layouts` 네 계층의 역할을 한 줄씩 정의하고, 각각 어떤 상황에서 `import`하는지 적어 보세요.
3. Qt 6 씬 그래프가 **리테인드 모드(Retained Mode)**와 **RHI**를 사용함으로써 얻는 장점 두 가지 이상을 `QPainter` 기반 방식과 비교해 서술해 보세요.
4. 실시간 주식 호가창 앱을 만든다고 가정할 때, QML 계층에 둘 기능 3가지와 C++20 계층에 둘 기능 3가지를 분류하고 그 이유를 설명해 보세요.
5. Qt 5 시절의 코드와 비교했을 때 Qt 6에서 새로 표준화된 현대적 QML 개발 방식(`import` 문, `qt_add_qml_module`, `QML_ELEMENT`, `qmlcachegen`) 중 실무 유지보수에 가장 도움이 된다고 생각하는 항목과 이유를 정리해 보세요.

---

📖 [목차](00-목차.md) | [다음: 2장. 개발 환경 설정과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
