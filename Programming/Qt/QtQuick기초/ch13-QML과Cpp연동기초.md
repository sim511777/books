# 13장. QML과 C++ 연동 기초(QML_ELEMENT)

📖 [◀ 이전: 12장. QML 2D 그래픽: Canvas, Shapes와 셰이더](ch12-QML2D그래픽Canvas와Shapes.md) | [목차](00-목차.md) | [다음: 14장. C++ 모델: QAbstractListModel ▶](ch14-Cpp모델QAbstractListModel.md)

---

지금까지 우리는 QML만으로 화면을 구성하고, 레이아웃과 애니메이션, 입력 핸들러, 2D 그래픽까지 다루어 보았습니다. 하지만 실제 상용 애플리케이션에서는 파일 입출력, 하드웨어 제어, 암호화, 대규모 데이터 처리, 외부 라이브러리 연동처럼 **C++의 성능과 시스템 접근성**이 반드시 필요한 영역이 존재합니다. Qt Quick의 진정한 강점은 바로 **선언적 UI(QML)**와 **고성능 백엔드(C++20)**를 깔끔하게 분리하면서도 매끄럽게 연결할 수 있다는 점에 있습니다.

이 장에서는 Qt 6의 현대적 타입 등록 방식인 `QML_ELEMENT`와 `QML_SINGLETON`을 중심으로, `Q_OBJECT`, `Q_PROPERTY`, `Q_INVOKABLE`, 시그널/슬롯, 그리고 CMake의 `qt_add_qml_module` 설정까지 C++과 QML을 연동하는 핵심 기술을 단계별로 익혀 보겠습니다.

## 1. 왜 UI는 QML, 로직은 C++로 나누는가

QML 엔진 내부의 JavaScript(V4) 런타임은 간단한 UI 상태 전환이나 포맷팅에는 충분하지만, 비즈니스 로직 전체를 QML에 작성하면 다음과 같은 한계가 생깁니다.

- **타입 안전성 부족**: 동적 타입 특성 때문에 리팩터링이나 컴파일 타임 오류 검출이 어렵습니다.
- **성능 제약**: 대량 반복 계산, 파싱, 바이너리 처리는 네이티브 C++ 코드에 비해 느립니다.
- **테스트와 재사용성 저하**: 핵심 도메인 로직을 UI 파일에 묶어 두면 단위 테스트(GoogleTest, Qt Test)나 CLI/서버 코드와의 재사용이 까다롭습니다.

따라서 실무에서는 **QML은 표현 계층(View)**에만 집중하고, **상태·도메인 로직·시스템 I/O는 C++**에 두는 아키텍처를 권장합니다.

![Qt Quick / QML과 C++ 백엔드 연동 구조](images/ch13-qml-cpp-bridge.svg)

위 구조처럼 C++ 클래스가 Qt의 메타 오브젝트 시스템(Meta-Object System, `moc`)을 통해 프로퍼티, 시그널, 메서드를 노출하면, QML 엔진은 이 클래스를 마치 네이티브 QML 타입처럼 생성하거나 참조하여 선언적 바인딩에 참여시킬 수 있습니다.

## 2. Qt 6 타입 등록 방식의 현대화

과거 Qt 5 시절에는 `main.cpp`에서 `qmlRegisterType<MyClass>("App", 1, 0, "MyClass")`를 직접 호출하거나, `engine.rootContext()->setContextProperty("backend", &backend)`로 전역 객체를 주입하는 방식이 널리 쓰였습니다. Qt 6에서는 선언적 매크로와 CMake 통합으로 이 과정이 크게 현대화되었습니다.

| 방식 | 특징 | Qt 6 권장 여부 |
| :--- | :--- | :--- |
| `setContextProperty()` | 전역 이름 공간 오염, 정적 분석(`qmllint`) 및 `qmlcachegen` AOT 컴파일 불리 | 비권장 (레거시) |
| `qmlRegisterType<T>()` | `main.cpp`에 수동 등록 코드가 쌓이고 타입 메타데이터가 CMake와 분리됨 | 비권장 (특수 동적 케이스 제외) |
| `QML_ELEMENT` + `qt_add_qml_module` | 헤더 매크로만으로 선언적 등록, `qmllint`·IDE 자동완성·AOT 컴파일 완벽 지원 | **강력 권장** |
| `QML_SINGLETON` + `qt_add_qml_module` | 전역 유일 서비스(설정, 테마, 앱 상태)를 타입 안전하게 QML에 제공 | **강력 권장** |
| `QML_UNCREATABLE` / `QML_ANONYMOUS` | QML에서 `new`처럼 생성할 수 없지만 프로퍼티 반환 타입 등으로 접근해야 할 때 사용 | 권장 |

> **참고**: Qt 6의 `qmlcachegen` 컴파일러는 QML이 C++ 타입 정보를 컴파일 타임에 알 수 있을 때만 빠른 C++ 코드로 변환할 수 있습니다. `setContextProperty()` 대신 `QML_ELEMENT`와 `QML_SINGLETON`을 사용하면 **런타임 안정성**과 **실행 성능**을 동시에 얻을 수 있습니다.

### CMakeLists.txt 기본 설정

`qt_add_qml_module`의 `SOURCES`에 C++ 헤더와 소스 파일을 함께 등록하면, Qt 빌드 시스템이 자동으로 `moc`과 `qmltyperegistrar`를 실행해 QML 모듈에 타입을 포함합니다.

```cmake
cmake_minimum_required(VERSION 3.21)
project(CppBridgeDemo VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 REQUIRED COMPONENTS Quick)

qt_standard_project_setup(REQUIRES 6.5)

qt_add_executable(appCppBridgeDemo
    main.cpp
)

qt_add_qml_module(appCppBridgeDemo
    URI BridgeDemo
    VERSION 1.0
    QML_FILES
        Main.qml
    SOURCES
        SensorController.hpp
        SensorController.cpp
        AppSettings.hpp
        AppSettings.cpp
)

target_link_libraries(appCppBridgeDemo
    PRIVATE Qt6::Quick
)
```

여기서 `URI BridgeDemo`로 선언한 모듈 이름은 QML 파일에서 `import BridgeDemo`로 불러올 수 있습니다.

## 3. `Q_OBJECT`, `Q_PROPERTY`, `Q_INVOKABLE` 핵심 해부

QML에서 C++ 클래스를 완벽하게 제어하려면 메타 오브젝트 시스템의 세 가지 핵심 매크로를 정확히 이해해야 합니다.

### 3.1 `Q_OBJECT`와 `QML_ELEMENT`

- `Q_OBJECT`: Qt의 메타 오브젝트 컴파일러(`moc`)가 이 클래스의 프로퍼티, 시그널, 슬롯, 인보커블 메서드를 메타데이터로 생성하도록 지시합니다. 반드시 `QObject`를 상속한 클래스의 `private` 영역(클래스 첫 줄)에 선언합니다.
- `QML_ELEMENT`: `#include <QtQmlIntegration>`(또는 `<QQmlEngine>`)를 포함한 뒤 선언하면, 현재 CMake 타깃의 QML 모듈에 해당 C++ 클래스가 동일한 이름으로 자동 등록됩니다.

### 3.2 `Q_PROPERTY`의 모든 구성 요소

QML의 프로퍼티 바인딩이 C++ 데이터 변화를 감지하려면 단순한 멤버 변수나 getter만으로는 부족합니다. `Q_PROPERTY`에 **`NOTIFY` 시그널**을 반드시 연결해야 합니다.

```cpp
Q_PROPERTY(double temperature READ temperature WRITE setTemperature NOTIFY temperatureChanged FINAL)
```

각 키워드의 역할은 다음과 같습니다.

- `READ`: QML에서 값을 읽을 때 호출하는 `const` 멤버 함수입니다.
- `WRITE`: QML에서 값을 대입할 때 호출하는 setter 함수입니다. (읽기 전용이면 생략)
- `NOTIFY`: 값이 실제로 변경되었을 때 방출하는 시그널입니다. **바인딩 갱신의 핵심**입니다.
- `CONSTANT`: 객체 수명 동안 절대 바뀌지 않는 값에 사용하며, `NOTIFY` 대신 지정합니다.
- `FINAL`: 파생 클래스에서 오버라이드되지 않음을 보장하여 `qmllint` 및 바인딩 최적화에 유리합니다.

> **주의**: `WRITE` 함수 내부에서는 반드시 **기존 값과 새 값이 다를 때만** 대입하고 `emit ...Changed()`를 호출해야 합니다. 값이 같을 때도 시그널을 방출하면 불필요한 바인딩 재평가가 일어나거나 양방향 바인딩에서 무한 루프에 빠질 수 있습니다.

### 3.3 `Q_INVOKABLE` vs `public slots`

QML에서 C++ 함수를 직접 호출할 수 있게 만드는 방법은 두 가지입니다.

1. **`Q_INVOKABLE`**: 일반 멤버 함수 앞에 붙이면 QML에서 호출할 수 있습니다. 의도가 명확하고 슬롯 연결 오버헤드 없이 호출 지점을 표현할 때 적합합니다.
2. **`public slots:`**: 시그널과 `connect()`로 연결할 수도 있고 QML에서도 호출할 수 있습니다.

Qt 6에서는 C++ 내부에서 `connect()`에 멤버 함수 포인터(`&Class::method`)를 쓰면 일반 멤버 함수도 슬롯으로 동작하므로, **QML에 명시적으로 노출할 API에만 `Q_INVOKABLE`**을 붙이는 스타일이 깔끔합니다.

## 4. 실전 예제: `SensorController` 연동하기

온도 센서를 제어하고 임계치 초과 여부를 알리는 `SensorController` 클래스를 C++20으로 작성하고 QML에서 인스턴스화해 보겠습니다.

### SensorController.hpp

```cpp
#pragma once

#include <QObject>
#include <QString>
#include <QTimer>
#include <QtQmlIntegration>

class SensorController : public QObject
{
    Q_OBJECT
    QML_ELEMENT

    Q_PROPERTY(QString sensorName READ sensorName WRITE setSensorName NOTIFY sensorNameChanged FINAL)
    Q_PROPERTY(double temperature READ temperature WRITE setTemperature NOTIFY temperatureChanged FINAL)
    Q_PROPERTY(double threshold READ threshold WRITE setThreshold NOTIFY thresholdChanged FINAL)
    Q_PROPERTY(bool isOverheated READ isOverheated NOTIFY isOverheatedChanged FINAL)
    Q_PROPERTY(bool running READ running NOTIFY runningChanged FINAL)

public:
    explicit SensorController(QObject *parent = nullptr);

    QString sensorName() const;
    void setSensorName(const QString &name);

    double temperature() const;
    void setTemperature(double value);

    double threshold() const;
    void setThreshold(double value);

    bool isOverheated() const;
    bool running() const;

    Q_INVOKABLE void startMonitoring();
    Q_INVOKABLE void stopMonitoring();
    Q_INVOKABLE void reset();
    Q_INVOKABLE QString formatTemperature(bool useFahrenheit) const;

signals:
    void sensorNameChanged();
    void temperatureChanged();
    void thresholdChanged();
    void isOverheatedChanged();
    void runningChanged();
    void alertTriggered(const QString &message);

private:
    void updateOverheatState();

    QString m_sensorName{"Chamber-A"};
    double m_temperature{22.5};
    double m_threshold{30.0};
    bool m_isOverheated{false};
    QTimer m_timer;
    int m_step{0};
};
```

### SensorController.cpp

```cpp
#include "SensorController.hpp"

#include <QtMath>

SensorController::SensorController(QObject *parent)
    : QObject(parent)
{
    m_timer.setInterval(500);
    connect(&m_timer, &QTimer::timeout, this, [this]() {
        // 사인파 기반으로 온도 변화 시뮬레이션
        ++m_step;
        const double simulated = 26.0 + 8.0 * qSin(m_step * 0.35);
        setTemperature(qRound(simulated * 10.0) / 10.0);
    });
}

QString SensorController::sensorName() const
{
    return m_sensorName;
}

void SensorController::setSensorName(const QString &name)
{
    if (m_sensorName == name)
        return;
    m_sensorName = name;
    emit sensorNameChanged();
}

double SensorController::temperature() const
{
    return m_temperature;
}

void SensorController::setTemperature(double value)
{
    if (qFuzzyCompare(m_temperature, value))
        return;
    m_temperature = value;
    emit temperatureChanged();
    updateOverheatState();
}

double SensorController::threshold() const
{
    return m_threshold;
}

void SensorController::setThreshold(double value)
{
    if (qFuzzyCompare(m_threshold, value))
        return;
    m_threshold = value;
    emit thresholdChanged();
    updateOverheatState();
}

bool SensorController::isOverheated() const
{
    return m_isOverheated;
}

bool SensorController::running() const
{
    return m_timer.isActive();
}

void SensorController::startMonitoring()
{
    if (m_timer.isActive())
        return;
    m_timer.start();
    emit runningChanged();
}

void SensorController::stopMonitoring()
{
    if (!m_timer.isActive())
        return;
    m_timer.stop();
    emit runningChanged();
}

void SensorController::reset()
{
    stopMonitoring();
    m_step = 0;
    setTemperature(22.5);
}

QString SensorController::formatTemperature(bool useFahrenheit) const
{
    if (useFahrenheit) {
        const double f = m_temperature * 9.0 / 5.0 + 32.0;
        return QString::number(f, 'f', 1) + QStringLiteral(" °F");
    }
    return QString::number(m_temperature, 'f', 1) + QStringLiteral(" °C");
}

void SensorController::updateOverheatState()
{
    const bool overheated = m_temperature >= m_threshold;
    if (m_isOverheated == overheated)
        return;
    m_isOverheated = overheated;
    emit isOverheatedChanged();

    if (m_isOverheated) {
        emit alertTriggered(
            QStringLiteral("%1 과열 경고: %2°C (임계치 %3°C)")
                .arg(m_sensorName)
                .arg(m_temperature, 0, 'f', 1)
                .arg(m_threshold, 0, 'f', 1));
    }
}
```

> **팁**: 부동소수점(`double`) 값을 비교할 때는 `m_temperature == value` 대신 Qt가 제공하는 `qFuzzyCompare()`를 사용하는 것이 안전합니다.

## 5. `QML_SINGLETON`: 전역 서비스 노출하기

앱 전역에서 단 하나만 존재해야 하는 설정 관리자, 테마 상태, 로거 등은 `QML_SINGLETON`으로 등록하는 것이 이상적입니다.

```cpp
// AppSettings.hpp
#pragma once

#include <QObject>
#include <QtQmlIntegration>

class AppSettings : public QObject
{
    Q_OBJECT
    QML_ELEMENT
    QML_SINGLETON

    Q_PROPERTY(bool useFahrenheit READ useFahrenheit WRITE setUseFahrenheit NOTIFY useFahrenheitChanged FINAL)
    Q_PROPERTY(bool darkMode READ darkMode WRITE setDarkMode NOTIFY darkModeChanged FINAL)

public:
    explicit AppSettings(QObject *parent = nullptr);

    bool useFahrenheit() const { return m_useFahrenheit; }
    void setUseFahrenheit(bool value);

    bool darkMode() const { return m_darkMode; }
    void setDarkMode(bool value);

signals:
    void useFahrenheitChanged();
    void darkModeChanged();

private:
    bool m_useFahrenheit{false};
    bool m_darkMode{true};
};
```

```cpp
// AppSettings.cpp
#include "AppSettings.hpp"

AppSettings::AppSettings(QObject *parent)
    : QObject(parent)
{
}

void AppSettings::setUseFahrenheit(bool value)
{
    if (m_useFahrenheit == value)
        return;
    m_useFahrenheit = value;
    emit useFahrenheitChanged();
}

void AppSettings::setDarkMode(bool value)
{
    if (m_darkMode == value)
        return;
    m_darkMode = value;
    emit darkModeChanged();
}
```

`QML_SINGLETON`을 붙이고 기본 생성자(또는 `parent = nullptr` 생성자)를 제공하면, Qt가 QML 엔진당 정확히 하나의 인스턴스를 생성해 주고 소유권을 관리합니다. 이미 C++에서 만든 기존 인스턴스를 싱글톤으로 노출해야 할 경우에는 정적 팩터리 함수 `static AppSettings *create(QQmlEngine *, QJSEngine *)`를 정의하고, C++이 계속 소유한다면 `QJSEngine::setObjectOwnership(instance, QJSEngine::CppOwnership)`을 지정해야 이중 해제를 막을 수 있습니다.

## 6. QML에서 C++ 타입 사용하기

이제 `Main.qml`에서 `import BridgeDemo`를 선언하고 `SensorController`와 `AppSettings`를 바로 사용해 보겠습니다.

```qml
import QtQuick
import QtQuick.Controls
import QtQuick.Layouts
import BridgeDemo

ApplicationWindow {
    id: root
    width: 480
    height: 360
    visible: true
    title: "QML + C++20 연동 데모"
    color: AppSettings.darkMode ? "#1E293B" : "#F8FAFC"

    property string lastAlert: "정상 동작 중"

    SensorController {
        id: sensor
        sensorName: "Reactor-01"
        threshold: thresholdSlider.value

        onAlertTriggered: (message) => {
            root.lastAlert = message
        }
    }

    ColumnLayout {
        anchors.fill: parent
        anchors.margins: 24
        spacing: 16

        RowLayout {
            Layout.fillWidth: true
            Label {
                text: sensor.sensorName
                font.pixelSize: 20
                font.bold: true
                color: AppSettings.darkMode ? "#F8FAFC" : "#0F172A"
                Layout.fillWidth: true
            }
            Switch {
                text: "°F"
                checked: AppSettings.useFahrenheit
                onToggled: AppSettings.useFahrenheit = checked
            }
            Switch {
                text: "다크"
                checked: AppSettings.darkMode
                onToggled: AppSettings.darkMode = checked
            }
        }

        Rectangle {
            Layout.fillWidth: true
            height: 110
            radius: 12
            color: sensor.isOverheated ? "#FEE2E2" : "#E0F2FE"
            border.color: sensor.isOverheated ? "#DC2626" : "#0284C7"
            border.width: 2

            Column {
                anchors.centerIn: parent
                spacing: 6
                Label {
                    anchors.horizontalCenter: parent.horizontalCenter
                    text: sensor.formatTemperature(AppSettings.useFahrenheit)
                    font.pixelSize: 36
                    font.bold: true
                    color: sensor.isOverheated ? "#B91C1C" : "#0369A1"
                }
                Label {
                    anchors.horizontalCenter: parent.horizontalCenter
                    text: sensor.isOverheated ? "과열 상태!" : "안정 범위"
                    color: sensor.isOverheated ? "#991B1B" : "#075985"
                }
            }
        }

        RowLayout {
            Layout.fillWidth: true
            Label {
                text: "임계치: " + thresholdSlider.value.toFixed(1) + " °C"
                color: AppSettings.darkMode ? "#E2E8F0" : "#334155"
            }
            Slider {
                id: thresholdSlider
                Layout.fillWidth: true
                from: 18.0
                to: 36.0
                value: 30.0
                stepSize: 0.5
            }
        }

        Label {
            Layout.fillWidth: true
            text: root.lastAlert
            color: sensor.isOverheated ? "#F87171" : "#94A3B8"
            elide: Text.ElideRight
        }

        RowLayout {
            Layout.alignment: Qt.AlignHCenter
            spacing: 12

            Button {
                text: sensor.running ? "정지" : "모니터링 시작"
                onClicked: sensor.running ? sensor.stopMonitoring() : sensor.startMonitoring()
            }
            Button {
                text: "초기화"
                onClicked: {
                    sensor.reset()
                    root.lastAlert = "정상 동작 중"
                }
            }
        }
    }
}
```

### 주목할 포인트

1. **시그널 인자 수신**: `onAlertTriggered: (message) => { ... }`처럼 Qt 6의 명시적 화살표 함수 파라미터 문법을 사용해야 `qmllint` 경고가 없고 가독성이 높습니다.
2. **메서드 내 바인딩 주의**: `sensor.formatTemperature(AppSettings.useFahrenheit)`는 QML 엔진이 `AppSettings.useFahrenheit` 의존성은 추적하지만, 함수 내부에서 읽는 C++ 멤버 `m_temperature`는 QML 표현식만 보고 자동 추적하지 못할 수 있습니다. `sensor.temperature` 변화를 확실히 반영하려면 `text: sensor.temperature, sensor.formatTemperature(...)`처럼 프로퍼티를 함께 참조하거나, 포맷된 문자열 자체를 `Q_PROPERTY`로 노출하는 것이 더 안전합니다.
3. **`main.cpp`의 단순함**: `main.cpp`는 `QQmlApplicationEngine::loadFromModule("BridgeDemo", "Main")` 한 줄로 깔끔하게 끝납니다.

```cpp
#include <QGuiApplication>
#include <QQmlApplicationEngine>

int main(int argc, char *argv[])
{
    QGuiApplication app(argc, argv);

    QQmlApplicationEngine engine;
    QObject::connect(
        &engine, &QQmlApplicationEngine::objectCreationFailed,
        &app, []() { QCoreApplication::exit(-1); },
        Qt::QueuedConnection);

    engine.loadFromModule("BridgeDemo", "Main");
    return app.exec();
}
```

## 7. C++ 열거형(`Q_ENUM`)과 값 타입(`Q_GADGET`)

모든 C++ 타입이 `QObject`일 필요는 없습니다. 간단한 상태 코드나 좌표/메타데이터 구조체는 가벼운 방식으로 노출할 수 있습니다.

- **`Q_ENUM(MyEnum)`**: 클래스 내부 `enum class`를 QML에서 `SensorController.Warning`처럼 이름으로 사용할 수 있게 합니다.
- **`Q_GADGET` + `QML_VALUE_TYPE`**: 시그널/슬롯이 필요 없는 복사 가능 값 타입(예: `SensorReading`)을 QML로 전달할 때 `QObject` 힙 할당 없이 효율적으로 사용할 수 있습니다.

```cpp
struct SensorReading {
    Q_GADGET
    QML_VALUE_TYPE(sensorReading)
    Q_PROPERTY(double celsius MEMBER celsius)
    Q_PROPERTY(qint64 timestamp MEMBER timestamp)

public:
    double celsius{0.0};
    qint64 timestamp{0};
};
```

> **참고**: `Q_PROPERTY`에 `MEMBER`를 사용하면 간단한 값 타입에서 getter/setter 보일러플레이트를 줄일 수 있습니다. 단, QML에서의 변경 알림이 필요한 `QObject` 기반 컨트롤러에는 반드시 `READ`/`WRITE`/`NOTIFY`를 사용하세요.

## 8. 자주 발생하는 실수와 점검 목록

1. **`Q_OBJECT` 추가 후 빌드가 실패할 때**: 헤더를 CMake `qt_add_qml_module(... SOURCES ...)`에 추가했는지 확인하고, CMake를 다시 구성(reconfigure)하세요.
2. **값이 바뀌는데 UI가 갱신되지 않을 때**: `Q_PROPERTY`에 `NOTIFY` 시그널을 지정했는지, setter에서 `emit`을 호출했는지 확인하세요.
3. **바인딩이 깨지는 문제**: QML에서 `threshold: thresholdSlider.value`로 바인딩해 둔 뒤, 다른 버튼 핸들러에서 `sensor.threshold = 25.0`을 직접 대입하면 선언적 바인딩이 끊어집니다.
4. **소유권 혼동으로 인한 크래시**: C++이 `new`로 생성한 `QObject*`를 `Q_INVOKABLE`로 QML에 반환할 때 `parent`가 `nullptr`이면 JavaScript 가비지 컬렉터가 객체를 삭제할 수 있습니다. C++이 소유하는 객체라면 반드시 `parent`를 지정하거나 `QJSEngine::CppOwnership`을 설정하세요.

---

## 요약

- QML은 표현 계층(UI), C++20은 도메인 로직과 시스템 I/O를 담당하도록 분리하면 성능, 타입 안전성, 테스트 용이성이 크게 향상됩니다.
- Qt 6에서는 레거시 `setContextProperty()` 대신 `qt_add_qml_module`과 `QML_ELEMENT` / `QML_SINGLETON` 매크로 기반의 선언적 타입 등록을 권장합니다.
- `Q_PROPERTY`의 `NOTIFY` 시그널은 QML 바인딩 그래프와 C++ 상태를 실시간으로 연결하는 핵심 메커니즘입니다.
- setter 내부에서는 기존 값과 새 값을 비교(`qFuzzyCompare` 등)한 뒤 실제로 변경되었을 때만 `emit`해야 무한 루프와 불필요한 UI 갱신을 방지할 수 있습니다.
- `Q_INVOKABLE`로 필요한 API만 명시적으로 QML에 노출하고, 상태 코드는 `Q_ENUM`, 가벼운 데이터 구조체는 `Q_GADGET`으로 효율적으로 전달합니다.

## 연습문제

1. `SensorController`에 `enum class Status { Idle, Running, Warning };`를 `Q_ENUM`으로 추가하고, QML에서 상태 배지 색상이 `status` 프로퍼티에 따라 바뀌도록 구현해 보세요.
2. `formatTemperature()` 메서드를 호출하는 대신, `Q_PROPERTY(QString displayTemperature ...)` 읽기 전용 프로퍼티를 C++에 추가해 온도나 단위(`°C`/`°F`)가 바뀔 때 자동으로 갱신되도록 리팩터링해 보세요.
3. `AppSettings` 싱글톤에 `double warningOffset` 프로퍼티를 추가하여 임계치보다 `warningOffset`만큼 낮을 때부터 "주의" 상태를 표시하도록 확장해 보세요.
4. QML에서 `sensor.threshold = 28.0`을 직접 대입할 때 `thresholdSlider.value`와의 바인딩이 왜 깨지는지 확인하고, 바인딩을 유지하는 올바른 패턴(`thresholdSlider.value = 28.0`)으로 수정해 보세요.
5. `Q_GADGET`과 `QML_VALUE_TYPE`을 이용해 `minTemp`, `maxTemp`, `avgTemp`를 담는 `SensorStats` 값 타입을 정의하고, `SensorController`가 `Q_INVOKABLE`로 통계 객체를 반환해 QML에 표시하도록 작성해 보세요.

---

📖 [◀ 이전: 12장. QML 2D 그래픽: Canvas, Shapes와 셰이더](ch12-QML2D그래픽Canvas와Shapes.md) | [목차](00-목차.md) | [다음: 14장. C++ 모델: QAbstractListModel ▶](ch14-Cpp모델QAbstractListModel.md)
