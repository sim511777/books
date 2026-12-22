# 12장. QML 2D 그래픽: Canvas, Shapes와 셰이더

📖 [◀ 이전: 11장. QML 입력, 포커스와 단축키](ch11-QML입력포커스와단축키.md) | [목차](00-목차.md) | [다음: 13장. QML과 C++ 연동 기초(QML_ELEMENT) ▶](ch13-QML과Cpp연동기초.md)

---

`Rectangle`, `Text`, `Image` 같은 기본 QML 타입만으로도 대부분의 업무용 UI를 만들 수 있지만, 원형 게이지, 실시간 파형 그래프, 커스텀 벡터 아이콘, 블러와 그림자 효과, 글로우나 물결 같은 특수 시각 효과는 더 저수준의 그래픽 도구가 필요합니다.

Qt 6 Quick은 용도와 성능 특성에 따라 네 가지 강력한 2D 그래픽 도구를 제공합니다.
1. **`Canvas`**: HTML5 2D Canvas와 거의 동일한 명령형 JavaScript API로 자유로운 그림을 그립니다.
2. **`QtQuick.Shapes` (`Shape`, `ShapePath`)**: GPU가 직접 삼각형/커브로 렌더링하는 선언적 벡터 도형입니다.
3. **`MultiEffect` (`QtQuick.Effects`)**: Qt 6에서 도입된 통합 포스트프로세싱 효과(그림자, 블러, 채도, 마스크) 컴포넌트입니다.
4. **`ShaderEffect`**: Qt Shader Baker(`qsb`)로 컴파일한 커스텀 GLSL 프래그먼트/버텍스 셰이더를 GPU에서 직접 실행합니다.

이 장에서는 각 기술의 장단점과 선택 기준을 정리하고, 실전에서 바로 활용할 수 있는 Qt 6 코드를 살펴봅니다.

---

## 1. 어떤 그래픽 도구를 선택해야 할까?

| 도구 | 렌더링 방식 | 강점 | 주의점 |
|---|---|---|---|
| `Canvas` | 명령형 JS → 텍스처 래스터화 | HTML5 2D 경험 재활용, 복잡한 경로/차트 프로토타이핑 | 매 프레임 다시 그리면 CPU·메모리 비용이 큼 |
| `QtQuick.Shapes` | 선언적 QML → GPU 지오메트리 | 확대해도 깨지지 않는 벡터, 프로퍼티 애니메이션 친화적 | 안티앨리어싱을 위해 `layer.samples`나 CurveRenderer 고려 |
| `MultiEffect` | GPU 내장 셰이더 통합 | 그림자·블러·마스크를 단일 패스로 고성능 처리 | Qt 6.5+ `QtQuick.Effects` 모듈 필요 |
| `ShaderEffect` | 커스텀 GPU 셰이더 (`.qsb`) | 완전한 픽셀 제어, 최고 수준의 특수 효과·성능 | GLSL 및 CMake `qt_add_shaders` 빌드 설정 필요 |

---

## 2. `Canvas`: HTML5 스타일 2D 드로잉

`Canvas`는 `onPaint` 시그널 핸들러 안에서 `getContext("2d")`를 호출해 2D 컨텍스트를 얻은 뒤, `beginPath()`, `arc()`, `lineTo()`, `stroke()`, `fill()` 같은 익숙한 메서드로 그림을 그립니다.

다음 예제는 `value` 프로퍼티(0~100)에 따라 진행률이 바뀌는 원형 게이지입니다.

```qml
import QtQuick
import QtQuick.Controls

ApplicationWindow {
    width: 360
    height: 360
    visible: true
    title: "Canvas 원형 게이지"

    Column {
        anchors.centerIn: parent
        spacing: 20

        Canvas {
            id: gaugeCanvas
            width: 180
            height: 180
            anchors.horizontalCenter: parent.horizontalCenter

            property real value: 68   // 0 ~ 100
            onValueChanged: requestPaint()

            onPaint: {
                const ctx = getContext("2d")
                ctx.reset()

                const cx = width / 2
                const cy = height / 2
                const radius = Math.min(cx, cy) - 16
                const startAngle = -Math.PI / 2
                const endAngle = startAngle + (Math.PI * 2) * (value / 100)

                // 배경 트랙 원
                ctx.beginPath()
                ctx.arc(cx, cy, radius, 0, Math.PI * 2)
                ctx.lineWidth = 14
                ctx.strokeStyle = "#334155"
                ctx.stroke()

                // 진행률 아크
                ctx.beginPath()
                ctx.arc(cx, cy, radius, startAngle, endAngle)
                ctx.lineWidth = 14
                ctx.lineCap = "round"
                ctx.strokeStyle = value > 80 ? "#ef4444" : "#38bdf8"
                ctx.stroke()

                // 중앙 텍스트
                ctx.fillStyle = "#e2e8f0"
                ctx.font = "bold 28px sans-serif"
                ctx.textAlign = "center"
                ctx.textBaseline = "middle"
                ctx.fillText(Math.round(value) + "%", cx, cy)
            }
        }

        Slider {
            width: 220
            from: 0
            to: 100
            value: gaugeCanvas.value
            onMoved: gaugeCanvas.value = value
        }
    }
}
```

> **주의**: `Canvas`는 프로퍼티가 바뀌어도 자동으로 다시 그려지지 않습니다. 반드시 `onValueChanged: requestPaint()`처럼 변경 시점에 `requestPaint()`를 호출해야 하며, `onPaint` 첫 줄에서 `ctx.reset()` 또는 `ctx.clearRect(0, 0, width, height)`로 이전 프레임을 지워야 잔상이 남지 않습니다.

---

## 3. `QtQuick.Shapes`: GPU 가속 선언적 벡터 그래픽

`Canvas`와 달리 **`QtQuick.Shapes`**는 도형을 QML 객체 트리로 선언합니다. 덕분에 `PathAngleArc`의 `sweepAngle`이나 `ShapePath`의 `strokeColor`를 일반 QML 프로퍼티처럼 바인딩하고 `Behavior`나 `NumberAnimation`으로 직접 애니메이션할 수 있습니다.

Qt 6.6 이상에서는 **`preferredRendererType: Shape.CurveRenderer`**를 지정하면 확대하거나 곡선이 많아도 별도의 멀티샘플링 레이어 없이 매우 선명한 곡선 안티앨리어싱을 얻을 수 있습니다.

```qml
import QtQuick
import QtQuick.Shapes

Item {
    width: 320
    height: 220

    Shape {
        id: vectorGauge
        width: 180
        height: 180
        anchors.centerIn: parent
        preferredRendererType: Shape.CurveRenderer   // Qt 6.6+ 선명한 곡선 렌더러

        property real progress: 0.72

        Behavior on progress {
            NumberAnimation { duration: 400; easing.type: Easing.OutCubic }
        }

        // 배경 원호
        ShapePath {
            fillColor: "transparent"
            strokeColor: "#334155"
            strokeWidth: 14
            capStyle: ShapePath.RoundCap

            PathAngleArc {
                centerX: 90
                centerY: 90
                radiusX: 70
                radiusY: 70
                startAngle: 135
                sweepAngle: 270
            }
        }

        // 값 원호
        ShapePath {
            fillColor: "transparent"
            strokeColor: "#22c55e"
            strokeWidth: 14
            capStyle: ShapePath.RoundCap

            PathAngleArc {
                centerX: 90
                centerY: 90
                radiusX: 70
                radiusY: 70
                startAngle: 135
                sweepAngle: 270 * vectorGauge.progress
            }
        }
    }

    Text {
        anchors.centerIn: vectorGauge
        text: Math.round(vectorGauge.progress * 100) + "%"
        font.pixelSize: 28
        font.bold: true
        color: "#0f172a"
    }
}
```

### `Canvas` 대신 `Shape`를 쓰면 좋은 이유
- `progress`가 변할 때 `Canvas`처럼 JS 함수를 다시 실행하고 텍스처를 통째로 재업로드하지 않습니다.
- `ShapePath`는 `LinearGradient`, `RadialGradient`, `ConicalGradient`를 선언적으로 지원하며, 점선(`strokeStyle: ShapePath.DashLine`)도 간단히 적용할 수 있습니다.
- `QtQuick.Shapes`에서 지원하지 않는 복잡한 SVG 파일은 `Image`의 `source: "icon.svg"`와 `sourceSize`로 로드하거나 `svgtoqml` 도구를 활용해 QML `Shape`로 변환합니다.

---

## 4. `MultiEffect`: Qt 6 통합 그래픽 효과

Qt 5에서는 `QtGraphicalEffects` 모듈에서 `DropShadow`, `FastBlur`, `ColorOverlay` 등을 각각 별도로 중첩해 사용했습니다. Qt 6.5부터는 이 효과들을 단일 패스 셰이더로 통합한 **`QtQuick.Effects`의 `MultiEffect`**가 표준입니다. 여러 효과를 동시에 켜도 텍스처 렌더 패스가 한 번으로 합쳐지므로 모바일/임베디드에서 성능이 훨씬 뛰어납니다.

```qml
import QtQuick
import QtQuick.Effects

Rectangle {
    width: 420
    height: 300
    color: "#f1f5f9"

    // 원본 아이템 (직접 보이지 않게 하고 MultiEffect로 렌더링)
    Rectangle {
        id: cardSource
        width: 240
        height: 120
        anchors.centerIn: parent
        radius: 16
        color: "#ffffff"
        visible: false

        Text {
            anchors.centerIn: parent
            text: "Qt 6 MultiEffect 카드"
            font.pixelSize: 18
            font.bold: true
            color: "#0f172a"
        }
    }

    MultiEffect {
        source: cardSource
        anchors.fill: cardSource

        // 부드러운 그림자
        shadowEnabled: true
        shadowColor: "#40000000"
        shadowHorizontalOffset: 0
        shadowVerticalOffset: 8
        shadowBlur: 0.6

        // 필요 시 블러나 채도도 같은 객체에서 동시에 활성화 가능
        // blurEnabled: true
        // blur: 0.4
        // saturation: -1.0   // 흑백 처리
    }
}
```

> **참고**: `MultiEffect`의 `source`에 지정할 원본 아이템은 중복 렌더링을 피하기 위해 `visible: false`로 숨기는 것이 일반적입니다. `shadowEnabled`만 사용하는 경우에도 `MultiEffect`가 원본과 그림자를 함께 그려줍니다.

---

## 5. `ShaderEffect` 기초 (Qt 6 `.qsb` 파이프라인)

`MultiEffect`로 표현할 수 없는 독창적인 시각 효과(예: 물결 왜곡, 네온 글로우, 커스텀 노이즈 배경, 데이터 히트맵)는 **`ShaderEffect`**로 직접 GLSL 셰이더를 작성합니다.

Qt 5에서는 QML 파일 안에 GLSL 문자열을 인라인으로 적었지만, Qt 6은 Vulkan, Metal, Direct3D 11/12, OpenGL을 모두 지원하는 RHI(Rendering Hardware Interface) 아키텍처를 사용합니다. 따라서 Qt 6의 `ShaderEffect`는 **Qt Shader Baker(`qsb`)**로 컴파일된 `.qsb` 파일을 로드합니다.

### 5.1 Vulkan 스타일 GLSL 프래그먼트 셰이더 (`glow.frag`)

```glsl
#version 440

layout(location = 0) in vec2 qt_TexCoord0;
layout(location = 0) out vec4 fragColor;

layout(std140, binding = 0) uniform buf {
    mat4 qt_Matrix;
    float qt_Opacity;
    float time;
};

layout(binding = 1) uniform sampler2D source;

void main() {
    vec4 tex = texture(source, qt_TexCoord0);
    float pulse = 0.5 + 0.5 * sin(time * 3.0 + qt_TexCoord0.x * 6.2831);
    vec3 tint = mix(tex.rgb, vec3(0.22, 0.74, 0.97), pulse * 0.35);
    fragColor = vec4(tint, tex.a) * qt_Opacity;
}
```

### 5.2 CMake에서 `qt_add_shaders`로 자동 컴파일

```cmake
qt_add_shaders(my_app "app_shaders"
    PREFIX "/shaders"
    FILES
        shaders/glow.frag
)
```

CMake가 빌드 시점에 `glow.frag`를 자동으로 `.qsb` 파일로 변환해 리소스 경로 `qrc:/shaders/shaders/glow.frag.qsb`에 포함합니다.

### 5.3 QML에서 `ShaderEffect` 연결

```qml
import QtQuick

Item {
    width: 300
    height: 160

    Rectangle {
        id: sourceRect
        anchors.fill: parent
        radius: 16
        color: "#1e293b"
        visible: false

        Text {
            anchors.centerIn: parent
            text: "ShaderEffect"
            color: "white"
            font.pixelSize: 24
            font.bold: true
        }
    }

    ShaderEffect {
        anchors.fill: sourceRect
        property variant source: sourceRect
        property real time: 0.0

        NumberAnimation on time {
            from: 0
            to: 100
            duration: 100000
            loops: Animation.Infinite
        }

        fragmentShader: "qrc:/shaders/shaders/glow.frag.qsb"
    }
}
```

`ShaderEffect`의 QML 프로퍼티 이름(`source`, `time`)은 GLSL 셰이더의 유니폼/샘플러 이름과 정확히 일치해야 Qt가 자동으로 GPU 버퍼에 매핑합니다.

---

## 요약

- **`Canvas`**는 HTML5 2D 드로잉 API로 복잡한 커스텀 그림을 빠르게 프로토타이핑하기 좋지만, 프로퍼티 변경 시 `requestPaint()`와 `ctx.reset()`을 명시적으로 호출해야 합니다.
- **`QtQuick.Shapes`**는 선언적이고 GPU 친화적인 벡터 도형을 제공하며, Qt 6.6+에서는 `preferredRendererType: Shape.CurveRenderer`로 선명한 곡선을 얻을 수 있습니다.
- **`MultiEffect`**(`QtQuick.Effects`)는 Qt 6에서 그림자, 블러, 채도, 마스크를 단일 패스로 통합 제공하는 권장 포스트프로세싱 컴포넌트입니다.
- **`ShaderEffect`**는 Qt 6 RHI 환경에서 `qt_add_shaders`로 컴파일된 `.qsb` 셰이더를 로드해 GPU 픽셀 수준의 완전한 커스터마이징을 가능하게 합니다.

---

## 연습문제

1. `Canvas`를 이용해 실시간 CPU 사용률처럼 보이는 20개 데이터 포인트의 꺾은선 그래프를 그려 보세요. `Timer`로 500ms마다 새 값을 추가하고 `requestPaint()`로 갱신되도록 합니다.
2. 위 1장의 `Canvas` 원형 게이지와 동일한 디자인을 `QtQuick.Shapes`의 `Shape`와 `PathAngleArc`로 다시 구현하고, `Slider` 값을 움직일 때 `Behavior on progress`가 얼마나 부드럽게 동작하는지 비교해 보세요.
3. `MultiEffect`의 `shadowEnabled`, `blurEnabled`, `saturation`을 토글할 수 있는 체크박스 3개를 만들고, 하나의 이미지 위에 여러 효과를 동시에 켤 수 있음을 확인해 보세요.
4. `ShapePath`와 `LinearGradient`를 사용해 모던 대시보드에 어울리는 45도 그라데이션 리본 배지를 만들어 보세요.
5. `CMakeLists.txt`에 `qt_add_shaders`를 추가하고, `qt_TexCoord0`과 `time` 유니폼을 이용해 부드러운 그라데이션 색상이 물결치며 흐르는 `ShaderEffect` 배경을 구현해 보세요.

---

📖 [◀ 이전: 11장. QML 입력, 포커스와 단축키](ch11-QML입력포커스와단축키.md) | [목차](00-목차.md) | [다음: 13장. QML과 C++ 연동 기초(QML_ELEMENT) ▶](ch13-QML과Cpp연동기초.md)
