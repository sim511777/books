# 1장. Jetpack Compose란 무엇인가

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정(Android Studio)과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)

---

수년간 Android UI 개발의 표준은 XML 레이아웃 파일과 `View` 계층 구조였습니다. 하지만 화면이 복잡해지고 상태 변화가 잦아질수록 XML과 Kotlin 코드 사이에 생기는 간극, `findViewById`나 `ViewBinding`을 통한 수동 갱신, 그리고 화면 상태와 UI가 어긋나는 버그는 개발자를 꾸준히 괴롭혀 왔습니다. **Jetpack Compose**는 이러한 문제를 근본적으로 해결하기 위해 Google이 만든 Android의 현대적 **선언적 UI 툴킷(Declarative UI Toolkit)**입니다.

이 장에서는 Jetpack Compose가 기존 XML View 시스템과 무엇이 다른지, 왜 선언적 패러다임이 현대 앱 개발에 적합한지, 그리고 Compose를 이루는 핵심 설계 철학과 기술 스택(Material 3, Kotlin, Gradle BOM 등)을 큰 그림에서 살펴봅니다.

## 1.1 명령형 UI에서 선언적 UI로

UI를 그리는 방식은 크게 **명령형(Imperative)**과 **선언적(Declarative)** 두 가지로 나뉩니다. 두 방식의 차이는 "어떻게 바꿀지"를 지시하는가, 아니면 "무엇을 보여줄지"를 기술하는가에 있습니다.

### 기존 XML View 시스템의 명령형 방식

전통적인 Android 앱에서는 XML로 UI의 초기 뼈대를 선언한 뒤, `Activity`나 `Fragment`의 Kotlin 코드에서 위젯 참조를 가져와 상태를 직접 변경합니다.

```xml
<!-- res/layout/activity_counter.xml -->
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <TextView
        android:id="@+id/countText"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="카운트: 0" />

    <Button
        android:id="@+id/incrementButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="증가" />
</LinearLayout>
```

```kotlin
class CounterActivity : AppCompatActivity() {
    private var count = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val binding = ActivityCounterBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.incrementButton.setOnClickListener {
            count++
            binding.countText.text = "카운트: $count"
            if (count >= 10) {
                binding.countText.setTextColor(Color.RED)
            }
        }
    }
}
```

이 코드가 지금은 간단해 보이지만, 화면에 "초기화" 버튼이 추가되거나, 10 이상에서 색을 바꿨다가 다시 0으로 돌아갈 때 색을 되돌리는 일을 깜빡하면 어떻게 될까요? **데이터(`count`)는 0인데 화면의 글자 색은 여전히 빨간색인 상태 불일치(State Desynchronization) 버그**가 발생합니다. 화면이 커질수록 이런 수동 동기화 코드는 기하급수적으로 늘어납니다.

### Jetpack Compose의 선언적 방식

Jetpack Compose는 UI를 **상태(State)의 함수**로 바라봅니다. 자주 인용되는 공식이 바로 `UI = f(state)`입니다. 개발자는 "지금 상태가 이럴 때 화면은 이런 모습이어야 한다"만 선언하면, 상태가 바뀔 때 어떤 UI 요소를 갱신할지는 Compose 런타임이 알아서 처리합니다.

```kotlin
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.material3.Button
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color

@Composable
fun CounterScreen() {
    var count by remember { mutableIntStateOf(0) }

    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Text(
            text = "카운트: $count",
            color = if (count >= 10) Color.Red else MaterialTheme.colorScheme.onSurface,
        )
        Button(onClick = { count++ }) {
            Text("증가")
        }
        Button(onClick = { count = 0 }) {
            Text("초기화")
        }
    }
}
```

`count`가 10에서 0으로 바뀌더라도 색상을 직접 되돌리는 명령을 따로 작성할 필요가 없습니다. `if (count >= 10) Color.Red else MaterialTheme.colorScheme.onSurface`라는 선언 자체가 항상 현재 상태를 반영하기 때문입니다.

> **핵심 포인트**: 선언적 UI에서는 "이 버튼을 눌렀을 때 저 텍스트의 색을 바꿔라"라고 명령하지 않습니다. 대신 "버튼을 누르면 상태(`count`)를 바꿔라. 그러면 UI는 새 상태에 맞게 다시 그려진다"라고 설계합니다.

## 1.2 XML View 시스템과 Jetpack Compose 비교

두 시스템의 차이를 핵심 관점별로 정리하면 다음과 같습니다.

| 비교 항목 | XML View 시스템 | Jetpack Compose |
| --- | --- | --- |
| UI 패러다임 | 명령형 (직접 View를 수정) | 선언형 (상태를 UI로 매핑) |
| 사용 언어 | XML + Kotlin/Java (이원화) | 순수 Kotlin (단일 언어) |
| 상태 동기화 | 개발자가 직접 `setText`, `visibility` 호출 | Compose가 상태 변화를 감지해 자동 갱신 |
| 재사용 단위 | Custom View, `<include>`, XML 스타일 | `@Composable` 함수 (일반 함수처럼 합성) |
| 목록 구현 | `RecyclerView` + `Adapter` + `ViewHolder` | `LazyColumn` / `LazyRow` / `LazyGrid` |
| 테마 시스템 | `themes.xml`, `styles.xml`, 속성 참조 | Kotlin 기반 `MaterialTheme` |
| 미리보기 | XML Design 탭 (정적 위주) | `@Preview` + Interactive Mode |
| 애니메이션 | `ObjectAnimator`, `MotionLayout` 등 분산 | 상태 기반의 일관된 Compose Animation API |

기존 `View` 시스템은 Android 초기부터 수십 년 동안 발전해 왔고, `TextView`, `ConstraintLayout`, `RecyclerView`처럼 방대한 기능을 제공합니다. 하지만 오래된 상속 계층(`View` → `ViewGroup` → `LinearLayout` 등) 때문에 **상속으로 인한 결합도**가 높고, 수만 줄짜리 `View.java` 파일처럼 유지보수 비용이 컸습니다.

Compose는 상속 대신 **합성(Composition)**을 택했습니다. 버튼 안에 텍스트만 넣을 수도 있고, 아이콘과 텍스트를 나란히 넣을 수도 있으며, 심지어 로딩 인디케이터를 넣을 수도 있습니다.

```kotlin
Button(onClick = { /* 클릭 처리 */ }) {
    Icon(
        imageVector = Icons.Default.Add,
        contentDescription = null,
    )
    Spacer(modifier = Modifier.width(8.dp))
    Text("새 할 일 추가")
}
```

XML의 `Button`은 기본적으로 `TextView`를 상속하므로 내부에 복잡한 레이아웃을 넣으려면 `FrameLayout`이나 커스텀 뷰로 우회해야 했습니다. Compose의 `Button`은 단순히 `content: @Composable RowScope.() -> Unit` 슬롯(Slot)을 받는 함수일 뿐이므로 무엇이든 자유롭게 조합할 수 있습니다.

## 1.3 Jetpack Compose의 4가지 핵심 장점

Google이 Jetpack Compose를 Android 개발의 공식 권장 UI 툴킷으로 내세우는 이유는 크게 네 가지로 요약됩니다.

### 1. 더 적은 코드

보일러플레이트 코드가 획기적으로 줄어듭니다. 대표적인 예가 목록 화면입니다. XML에서 `RecyclerView`를 쓰려면 아이템 레이아웃 XML, `ViewHolder`, `Adapter`, `DiffUtil.ItemCallback`을 모두 작성해야 합니다. Compose에서는 `LazyColumn` 몇 줄이면 충분합니다.

```kotlin
@Composable
fun TodoList(items: List<String>) {
    LazyColumn {
        items(items) { item ->
            Text(
                text = item,
                modifier = Modifier.padding(16.dp),
            )
        }
    }
}
```

코드량이 줄어들면 단순히 타이핑이 덜 힘들어지는 것을 넘어, **읽어야 할 코드와 버그가 숨어들 공간이 함께 줄어듭니다.**

### 2. 직관적인 Kotlin 기반 코드

UI와 로직이 모두 Kotlin으로 작성되므로 Kotlin의 강력한 기능을 그대로 활용할 수 있습니다.

- `if` / `else`, `when` 문으로 조건부 UI를 자연스럽게 표현합니다.
- `for` 루프나 `forEach`, `map` 같은 컬렉션 함수로 반복 UI를 생성합니다.
- 확장 함수와 기본 인자(Default Arguments)로 재사용 가능한 컴포넌트를 설계합니다.
- 컴파일러의 Null 안전성과 타입 검사를 UI 계층 전체에서 누릴 수 있습니다.

```kotlin
@Composable
fun StatusBadge(isOnline: Boolean) {
    val label = if (isOnline) "온라인" else "오프라인"
    val color = if (isOnline) Color(0xFF16A34A) else Color(0xFF64748B)

    Surface(
        color = color.copy(alpha = 0.15f),
        shape = RoundedCornerShape(999.dp),
    ) {
        Text(
            text = label,
            color = color,
            style = MaterialTheme.typography.labelMedium,
            modifier = Modifier.padding(horizontal = 10.dp, vertical = 4.dp),
        )
    }
}
```

XML에서는 조건에 따라 뷰를 보이거나 숨기려면 `android:visibility="gone"`과 Kotlin 코드를 오가야 했지만, Compose에서는 일반 Kotlin 코드 읽듯 위에서 아래로 읽힙니다.

### 3. 빠른 개발 속도

- **Android Studio `@Preview`**: 에뮬레이터나 실기기에 앱을 설치하지 않고도 여러 화면 크기, 다크 모드, 글꼴 배율로 UI를 즉시 확인할 수 있습니다.
- **Interactive Mode & Live Edit**: 프리뷰 화면에서 직접 버튼을 눌러 보거나, 코드를 수정하자마자 기기에 반영해 디자인을 미세 조정할 수 있습니다.
- **기존 View와의 완벽한 상호운용성**: 기존 앱을 한 번에 전부 갈아엎을 필요가 없습니다. `ComposeView`로 XML 레이아웃 안에 Compose UI를 넣을 수도 있고, `AndroidView`로 Compose 안에 기존 `WebView`나 `MapView` 같은 클래식 뷰를 넣을 수도 있습니다.

### 4. 강력한 성능과 현대적 기능

Jetpack Compose는 최신 디자인 시스템인 **Material Design 3(Material You)**를 1급 시민으로 지원합니다. 또한 상태 변화가 일어난 부분만 최소한으로 다시 실행하는 **지능적 리컴포지션(Recomposition)**과, 3장(리컴포지션) 및 17장(성능 최적화)에서 배울 다양한 최적화 기법 덕분에 부드러운 60fps/120fps 애니메이션을 쉽게 구현할 수 있습니다.

## 1.4 Compose의 계층 구조와 생태계

Jetpack Compose는 단일 라이브러리가 아니라 여러 계층으로 나뉜 모듈형 아키텍처로 구성되어 있습니다. 각 계층은 아래 계층을 기반으로 구축되며, 개발자는 보통 최상위 계층(Material 3, Foundation)을 주로 사용하지만 필요할 때는 더 낮은 계층으로 내려가 세밀하게 제어할 수 있습니다.

```text
+--------------------------------------------------+
|  Material 3 (Button, Card, Scaffold, Theme ...)  |  <- 디자인 시스템 계층
+--------------------------------------------------+
|  Foundation (Column, Row, LazyColumn, Gestures)  |  <- 기본 레이아웃/상호작용
+--------------------------------------------------+
|  UI (Modifier, Layout, Canvas, Text, Input)      |  <- 그리기/측정/입력 추상화
+--------------------------------------------------+
|  Runtime (Composable, State, remember, Snapshot) |  <- 상태 추적 및 트리 관리
+--------------------------------------------------+
|  Compose Compiler Plugin                         |  <- Kotlin 컴파일러 확장
+--------------------------------------------------+
```

각 계층의 역할을 간단히 짚고 넘어가겠습니다.

1. **Compose Compiler Plugin**: `@Composable` 함수를 일반 Kotlin 함수와 다르게 변환해, Compose 런타임이 상태 변화를 추적하고 트리를 관리할 수 있게 해줍니다. (Kotlin 2.0부터는 Kotlin 저장소와 통합된 Compose Compiler Gradle 플러그인을 사용합니다.)
2. **Runtime (`androidx.compose.runtime`)**: `@Composable` 어노테이션, `remember`, `mutableStateOf`, `LaunchedEffect` 등 UI와 무관한 핵심 트리 관리 및 상태 추적 엔진을 제공합니다.
3. **UI (`androidx.compose.ui`)**: `Modifier`, 측정/배치(`Layout`), 그리기(`Canvas`), 텍스트, 포인터 입력 등 화면 렌더링의 기본 도구를 담고 있습니다.
4. **Foundation (`androidx.compose.foundation`)**: 특정 디자인 시스템에 종속되지 않은 기본 컴포넌트(`Row`, `Column`, `Box`, `LazyColumn`, 스크롤, 클릭 등)를 제공합니다.
5. **Material 3 (`androidx.compose.material3`)**: Google의 최신 디자인 언어인 Material Design 3 규격을 구현한 `Button`, `Card`, `TopAppBar`, `NavigationBar`, `Scaffold`, `MaterialTheme` 등을 제공합니다.

> **참고**: 이 책에서는 특별한 이유가 없는 한 항상 **Material 3 (`androidx.compose.material3`)**를 기준으로 설명합니다. 오래된 블로그나 강의에서 `androidx.compose.material` (Material 2)을 사용하는 경우 패키지 이름과 일부 컴포넌트 명칭(예: `TopAppBar`, `SnackbarHost` API, `colorScheme` vs `colors`)이 다르니 주의하세요.

### Jetpack Compose BOM (Bill of Materials)

Compose는 여러 아티팩트로 나뉘어 있기 때문에 각 라이브러리의 버전을 일일이 맞추면 호환성 오류가 생기기 쉽습니다. 이를 해결하기 위해 Google은 **Compose BOM**을 제공합니다. BOM 버전 하나만 지정하면, 그 아래에 포함된 Compose 관련 라이브러리들의 호환되는 버전을 Gradle이 자동으로 선택해 줍니다.

```kotlin
// app/build.gradle.kts (예시)
dependencies {
    val composeBom = platform("androidx.compose:compose-bom:2025.02.00")
    implementation(composeBom)
    androidTestImplementation(composeBom)

    // 버전 번호를 적지 않아도 BOM이 호환 버전을 자동 지정합니다.
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
}
```

### Android를 넘어 멀티플랫폼으로

Compose의 핵심(`Runtime`과 `UI` 계층)은 Android `View` 시스템에 의존하지 않습니다. 덕분에 JetBrains가 주도하는 **Compose Multiplatform**을 통해 동일한 `@Composable` UI 코드를 Android뿐 아니라 iOS, 데스크톱(Windows/macOS/Linux), 웹(Wasm)으로 확장하는 흐름도 빠르게 확산되고 있습니다. 이 책에서는 Android 앱 개발에 집중하지만, 여기서 익히는 선언적 UI 사고방식과 상태 관리 패턴은 플랫폼을 넘어 오랫동안 활용할 수 있는 자산이 됩니다.

### 기존 View 기반 앱과의 상호운용성 맛보기

실무에서는 이미 운영 중인 XML 기반 앱에 Compose를 한 번에 모두 적용하기보다, 새 화면이나 일부 컴포넌트부터 점진적으로 도입하는 경우가 많습니다.

- **XML 레이아웃 안에서 Compose 쓰기 (`ComposeView`)**: XML에 `<androidx.compose.ui.platform.ComposeView>`를 배치한 뒤 Kotlin 코드에서 `setContent { ... }`로 Compose UI를 넣습니다.
- **Compose 안에서 기존 View 쓰기 (`AndroidView`)**: 아직 Compose 전용 대안이 없거나 기존 라이브러리를 재사용해야 할 때(예: `WebView`, 일부 지도 SDK) `AndroidView` 컴포저블로 감싸서 사용합니다.

```kotlin
import android.webkit.WebView
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.viewinterop.AndroidView

@Composable
fun SimpleWebView(
    url: String,
    modifier: Modifier = Modifier,
) {
    AndroidView(
        factory = { context ->
            WebView(context).apply {
                settings.javaScriptEnabled = true
            }
        },
        update = { webView ->
            webView.loadUrl(url)
        },
        modifier = modifier,
    )
}
```

이처럼 두 세계가 부드럽게 연결되므로 팀의 일정과 위험도를 조절하면서 안전하게 Jetpack Compose로 전환할 수 있습니다.

## 1.5 이 책의 학습 로드맵

이 책은 Kotlin 기본 문법(변수, 함수, 람다, 후행 람다, `null` 안전성, 클래스, 코루틴 기초)을 알고 있다는 가정하에 다음과 같은 순서로 진행됩니다.

1. **1부. 시작하기 (1~2장)**: Compose의 개념, Android Studio 개발 환경 설정, 첫 번째 Compose 앱 실행과 `@Preview`.
2. **2부. Composable과 레이아웃 (3~6장)**: `@Composable` 함수와 리컴포지션 3단계, `Modifier` 체이닝 순서 규칙, `Column`/`Row`/`Box`, 기본 Material 3 위젯.
3. **3부. 상태 관리와 부수 효과 (7~9장)**: `remember`와 `State`, 상태 호이스팅과 단방향 데이터 흐름(UDF), `LaunchedEffect`와 `DisposableEffect`.
4. **4부. 목록, 내비게이션과 상호작용 (10~13장)**: `LazyColumn`/`LazyGrid`, Navigation Compose, 입력 폼·다이얼로그·스낵바, 제스처와 애니메이션.
5. **5부. 아키텍처, 실무와 테스트 (14~18장)**: Material 3 테마와 다크 모드, `ViewModel` + `StateFlow`, 네트워킹(Retrofit)과 Room, UI 테스트와 성능 최적화, 그리고 실전 할 일 관리 앱 제작.

처음부터 모든 내부 동작을 완벽히 이해하려 하지 않아도 괜찮습니다. 2장에서 직접 프로젝트를 만들어 화면에 첫 문장을 띄워 보면서 하나씩 감각을 익혀 나가세요.

## 요약

- **Jetpack Compose**는 Android의 현대적 선언적 UI 툴킷으로, `UI = f(state)`라는 공식처럼 UI를 상태의 함수로 정의합니다.
- 기존 XML View 시스템은 명령형으로 UI를 수동 갱신해 상태 불일치 버그가 생기기 쉬웠지만, Compose는 상태 변화에 맞춰 UI를 자동으로 갱신합니다.
- Compose는 **상속 대신 합성**을 사용하며, `@Composable` 함수와 슬롯(Slot) 패턴으로 유연한 UI 재사용을 가능하게 합니다.
- 더 적은 코드, 순수 Kotlin 문법 활용, `@Preview`를 통한 빠른 개발 속도, Material 3의 기본 지원이 핵심 장점입니다.
- Compose는 Compiler → Runtime → UI → Foundation → Material 3 계층으로 나뉘며, Gradle에서는 **Compose BOM**으로 버전 호환성을 손쉽게 관리합니다.

## 연습문제

1. 명령형 UI와 선언적 UI의 차이를 "장바구니 배지(상품 개수 표시)" 기능을 예로 들어 3~5문장으로 설명해 보세요.
2. 기존 XML View 기반의 앱이 있을 때, Jetpack Compose를 점진적으로 도입하려면 어떤 두 가지 상호운용 클래스를 사용할 수 있는지 조사하고 각각의 용도를 적어 보세요.
3. 본문의 `CounterScreen` 코드에서 카운트가 10 이상일 때만 "최대 목표 달성!"이라는 `Text`를 버튼 위에 추가로 보여주려면 어떤 Kotlin 구문을 추가해야 할까요? 코드를 직접 작성해 보세요.
4. Compose의 5개 계층(Compiler, Runtime, UI, Foundation, Material 3) 중에서 `LazyColumn`과 `MaterialTheme`은 각각 어느 계층에 속하는지 정리해 보세요.
5. 프로젝트에 Compose BOM을 도입했을 때 얻을 수 있는 가장 큰 장점 한 가지와, `androidx.compose.material` 대신 `androidx.compose.material3`를 선택해야 하는 이유를 설명해 보세요.

---

📖 [◀ 목차](00-목차.md) | [다음: 2장. 개발 환경 설정(Android Studio)과 첫 앱 ▶](ch02-개발환경설정과첫앱.md)
