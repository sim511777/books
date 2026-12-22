# 14장. Material 3 테마와 다크 모드

📖 [◀ 이전: 13장. 제스처와 애니메이션](ch13-제스처와애니메이션.md) | [목차](00-목차.md) | [다음: 15장. ViewModel과 StateFlow 아키텍처 ▶](ch15-ViewModel과StateFlow.md)

---

앱의 화면이 서너 개를 넘어가기 시작하면 버튼 색상이나 글꼴 크기를 개별 Composable마다 직접 지정하는 방식은 금세 한계에 부딪힙니다. 브랜드 색상을 바꾸거나 다크 모드를 지원하려 할 때 수십 개의 파일을 일일이 수정해야 하기 때문입니다.

Jetpack Compose의 **Material 3 테마 시스템**은 색상(`ColorScheme`), 타이포그래피(`Typography`), 도형(`Shapes`)을 하나의 중앙 규칙으로 묶어 하위 트리에 자동 전파합니다. 이 장에서는 Material 3의 핵심 설계 원리와 색상 역할(Color Role), 다크 모드 및 Android 12+ 동적 컬러(Dynamic Color), 커스텀 폰트, 그리고 `CompositionLocal`을 활용한 확장 테마 패턴을 살펴봅니다.

---

## 1. `MaterialTheme`의 3가지 축

`MaterialTheme`은 다음 세 가지 디자인 토큰을 Composition 트리에 공급합니다.

```kotlin
MaterialTheme(
    colorScheme = colorScheme,
    typography = AppTypography,
    shapes = AppShapes,
    content = content
)
```

하위 Composable에서는 어디서나 `MaterialTheme.colorScheme`, `MaterialTheme.typography`, `MaterialTheme.shapes`로 현재 테마 값을 읽어 올 수 있습니다.

| 구성 요소 | 역할 | 예시 토큰 |
| --- | --- | --- |
| `colorScheme` | 배경, 표면, 강조, 오류 등 색상 체계 | `primary`, `onPrimary`, `surface`, `error` |
| `typography` | 제목, 본문, 라벨 등의 글꼴·크기·행간 | `displaySmall`, `titleMedium`, `bodyLarge`, `labelSmall` |
| `shapes` | 버튼, 카드, 다이얼로그 등의 모서리 둥글기 | `extraSmall`, `small`, `medium`, `large`, `extraLarge` |

---

## 2. Material 3 Color Roles 이해하기

Material 3에서는 "파란색", "회색" 같은 **물리적 이름** 대신 **"어디에 쓰이는가"**를 나타내는 **역할(Role) 이름**을 사용합니다. 그리고 모든 배경 색상에는 그 위에 올라갈 글자/아이콘을 위한 `on*` 짝꿍 색상이 존재합니다.

| 배경 역할 | 대응 전경 역할 (`on*`) | 주요 사용처 |
| --- | --- | --- |
| `primary` | `onPrimary` | 핵심 강조 버튼, 활성 상태 아이콘, FAB |
| `primaryContainer` | `onPrimaryContainer` | 덜 강한 강조 카드, 선택된 필터 칩 |
| `secondary` | `onSecondary` | 보조 동작 버튼, 부가 배지 |
| `secondaryContainer` | `onSecondaryContainer` | 내비게이션 바 선택 표시, 보조 카드 |
| `tertiary` | `onTertiary` | 브랜드 포인트를 위한 제3 강조색 |
| `background` | `onBackground` | 화면 전체 기본 바탕 |
| `surface` | `onSurface` | 카드, 시트, 앱 바 등의 기본 표면 |
| `surfaceVariant` | `onSurfaceVariant` | 구분선, 비활성 아이콘, 보조 텍스트 |
| `error` | `onError` | 오류 메시지, 파괴적(삭제) 동작 |

> **중요**: `Color(0xFF333333)`이나 `Color.White`를 텍스트·배경에 직접 하드코딩하면 다크 모드로 전환했을 때 검은 배경 위에 검은 글씨가 출력되는 치명적인 가독성 버그가 생깁니다. 항상 `MaterialTheme.colorScheme.*` 역할을 사용하세요.

또한 `Surface` Composable에 `color = MaterialTheme.colorScheme.primaryContainer`를 지정하면, 내부의 `Text`나 `Icon`은 별도로 색상을 지정하지 않아도 `LocalContentColor`를 통해 자동으로 `onPrimaryContainer` 색상을 상속받습니다.

---

## 3. 라이트·다크 컬러 스킴과 동적 컬러(Dynamic Color)

Android Studio의 기본 Compose 템플릿은 `ui/theme/` 패키지에 `Color.kt`, `Type.kt`, `Shape.kt`, `Theme.kt` 파일을 생성합니다. 다음은 실무에서 바로 쓸 수 있는 테마 구성 예시입니다.

### `Color.kt`: 브랜드 팔레트 정의

```kotlin
package com.example.myapp.ui.theme

import androidx.compose.ui.graphics.Color

// Light 팔레트
val BrandPrimaryLight = Color(0xFF4F46E5)
val BrandOnPrimaryLight = Color(0xFFFFFFFF)
val BrandPrimaryContainerLight = Color(0xFFE0E7FF)
val BrandOnPrimaryContainerLight = Color(0xFF1E1B4B)

val BrandSecondaryLight = Color(0xFF0F766E)
val BrandOnSecondaryLight = Color(0xFFFFFFFF)
val BrandBackgroundLight = Color(0xFFF8FAFC)
val BrandSurfaceLight = Color(0xFFFFFFFF)
val BrandOnSurfaceLight = Color(0xFF0F172A)

// Dark 팔레트
val BrandPrimaryDark = Color(0xFFA5B4FC)
val BrandOnPrimaryDark = Color(0xFF1E1B4B)
val BrandPrimaryContainerDark = Color(0xFF312E81)
val BrandOnPrimaryContainerDark = Color(0xFFE0E7FF)

val BrandSecondaryDark = Color(0xFF5EEAD4)
val BrandOnSecondaryDark = Color(0xFF042F2E)
val BrandBackgroundDark = Color(0xFF0F172A)
val BrandSurfaceDark = Color(0xFF1E293B)
val BrandOnSurfaceDark = Color(0xFFF1F5F9)
```

### `Theme.kt`: 다크 모드와 Dynamic Color 분기

Android 12(API 31, `Build.VERSION_CODES.S`) 이상에서는 사용자의 배경화면 색상에서 팔레트를 자동 추출하는 **Dynamic Color**를 지원합니다. 브랜드 정체성을 강하게 유지해야 하는 앱이라면 기본값을 `dynamicColor = false`로 두고, 사용자 설정에서 선택하도록 만들 수도 있습니다.

```kotlin
package com.example.myapp.ui.theme

import android.os.Build
import androidx.compose.foundation.isSystemInDarkTheme
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.darkColorScheme
import androidx.compose.material3.dynamicDarkColorScheme
import androidx.compose.material3.dynamicLightColorScheme
import androidx.compose.material3.lightColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.ui.platform.LocalContext

private val LightColorScheme = lightColorScheme(
    primary = BrandPrimaryLight,
    onPrimary = BrandOnPrimaryLight,
    primaryContainer = BrandPrimaryContainerLight,
    onPrimaryContainer = BrandOnPrimaryContainerLight,
    secondary = BrandSecondaryLight,
    onSecondary = BrandOnSecondaryLight,
    background = BrandBackgroundLight,
    surface = BrandSurfaceLight,
    onSurface = BrandOnSurfaceLight
)

private val DarkColorScheme = darkColorScheme(
    primary = BrandPrimaryDark,
    onPrimary = BrandOnPrimaryDark,
    primaryContainer = BrandPrimaryContainerDark,
    onPrimaryContainer = BrandOnPrimaryContainerDark,
    secondary = BrandSecondaryDark,
    onSecondary = BrandOnSecondaryDark,
    background = BrandBackgroundDark,
    surface = BrandSurfaceDark,
    onSurface = BrandOnSurfaceDark
)

@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}
```

> **팁**: Material Theme Builder(웹 도구)에서 시드(Seed) 색상 하나만 고르면 접근성 명암 대비가 검증된 `lightColorScheme` / `darkColorScheme` Kotlin 코드를 한 번에 내보낼 수 있습니다.

---

## 4. 사용자가 직접 고르는 테마 모드

많은 앱이 설정 화면에서 **시스템 설정 따르기 / 라이트 / 다크** 세 가지 옵션을 제공합니다. 이를 `enum class`로 모델링하면 의도가 명확하고 확장이 쉽습니다.

```kotlin
enum class ThemeMode {
    SYSTEM, LIGHT, DARK
}

@Composable
fun resolveDarkTheme(themeMode: ThemeMode): Boolean {
    return when (themeMode) {
        ThemeMode.SYSTEM -> isSystemInDarkTheme()
        ThemeMode.LIGHT -> false
        ThemeMode.DARK -> true
    }
}
```

앱 최상위에서 `themeMode` 상태를 `DataStore` 등에 저장해 두고 `MyAppTheme(darkTheme = resolveDarkTheme(themeMode))`처럼 전달하면, 사용자가 옵션을 바꾸는 즉시 앱 전체 색상이 리컴포지션되며 전환됩니다.

---

## 5. 타이포그래피(`Typography`)와 커스텀 폰트

Material 3는 화면의 정보 계층을 표현하기 위해 5가지 역할(Display, Headline, Title, Body, Label) × 3가지 크기(Large, Medium, Small), 총 15개의 `TextStyle`을 정의합니다.

커스텀 글꼴 파일(예: `res/font/pretendard_regular.ttf`, `res/font/pretendard_bold.ttf`)을 추가한 뒤 `FontFamily`로 묶어 `Typography`에 연결할 수 있습니다.

```kotlin
package com.example.myapp.ui.theme

import androidx.compose.material3.Typography
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.Font
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.sp
import com.example.myapp.R

val AppFontFamily = FontFamily(
    Font(R.font.pretendard_regular, FontWeight.Normal),
    Font(R.font.pretendard_bold, FontWeight.Bold)
)

val AppTypography = Typography(
    headlineSmall = TextStyle(
        fontFamily = AppFontFamily,
        fontWeight = FontWeight.Bold,
        fontSize = 24.sp,
        lineHeight = 32.sp,
        letterSpacing = 0.sp
    ),
    titleMedium = TextStyle(
        fontFamily = AppFontFamily,
        fontWeight = FontWeight.Bold,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.15.sp
    ),
    bodyLarge = TextStyle(
        fontFamily = AppFontFamily,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.5.sp
    ),
    bodyMedium = TextStyle(
        fontFamily = AppFontFamily,
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.25.sp
    ),
    labelMedium = TextStyle(
        fontFamily = AppFontFamily,
        fontWeight = FontWeight.Bold,
        fontSize = 12.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp
    )
)
```

> **참고**: 글자 크기에는 `dp`가 아닌 `sp` 단위를 사용하세요. `sp`는 사용자가 기기 설정에서 조절한 글꼴 크기 배율을 존중하므로 시각적 접근성을 지킬 수 있습니다.

---

## 6. 도형(`Shapes`) 시스템 정의

앱의 전반적인 인상(부드러운 둥근 느낌 vs. 각지고 단단한 느낌)은 모서리 둥글기(`Shapes`)만 바꿔도 크게 달라집니다.

```kotlin
package com.example.myapp.ui.theme

import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Shapes
import androidx.compose.ui.unit.dp

val AppShapes = Shapes(
    extraSmall = RoundedCornerShape(4.dp),
    small = RoundedCornerShape(8.dp),
    medium = RoundedCornerShape(12.dp),
    large = RoundedCornerShape(20.dp),
    extraLarge = RoundedCornerShape(28.dp)
)
```

정의한 `Shapes`는 `Card(shape = MaterialTheme.shapes.medium)`처럼 명시적으로 사용하거나, Material 3 기본 컴포넌트 내부의 기본 도형으로 자동 반영됩니다.

---

## 7. 라이트/다크 `@Preview` 동시 확인하기

다크 모드 버그를 일찍 발견하려면 모든 주요 화면의 프리뷰에 라이트 모드와 다크 모드를 함께 붙여 두는 습관이 좋습니다. 멀티 프리뷰 어노테이션을 하나 만들어 두면 재사용하기 편리합니다.

```kotlin
import android.content.res.Configuration
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Button
import androidx.compose.material3.Card
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp

@Preview(name = "Light", showBackground = true)
@Preview(
    name = "Dark",
    showBackground = true,
    uiMode = Configuration.UI_MODE_NIGHT_YES
)
annotation class LightDarkPreviews

@Composable
fun ThemeSampleCard() {
    Surface {
        Card(
            modifier = Modifier.padding(16.dp),
            shape = MaterialTheme.shapes.medium
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                Text(
                    text = "월간 리포트",
                    style = MaterialTheme.typography.titleMedium
                )
                Text(
                    text = "이번 달 완료한 작업이 지난주보다 18% 늘었습니다.",
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant,
                    modifier = Modifier.padding(vertical = 8.dp)
                )
                Button(onClick = {}) {
                    Text("자세히 보기")
                }
            }
        }
    }
}

@LightDarkPreviews
@Composable
private fun ThemeSampleCardPreview() {
    MyAppTheme(dynamicColor = false) {
        ThemeSampleCard()
    }
}
```

---

## 8. `CompositionLocal`로 커스텀 디자인 토큰 확장하기

Material 3가 기본으로 제공하지 않는 의미 색상(예: "성공(success)", "경고(warning)")이나 앱 공통 간격(spacing) 체계가 필요하다면 `staticCompositionLocalOf`로 안전하게 확장할 수 있습니다.

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.runtime.Immutable
import androidx.compose.runtime.staticCompositionLocalOf
import androidx.compose.ui.graphics.Color

@Immutable
data class ExtendedColors(
    val success: Color = Color(0xFF16A34A),
    val warning: Color = Color(0xFFD97706)
)

val LocalExtendedColors = staticCompositionLocalOf { ExtendedColors() }

@Composable
fun ExtendedTheme(
    darkTheme: Boolean,
    content: @Composable () -> Unit
) {
    val extendedColors = if (darkTheme) {
        ExtendedColors(
            success = Color(0xFF4ADE80),
            warning = Color(0xFFFBBF24)
        )
    } else {
        ExtendedColors(
            success = Color(0xFF15803D),
            warning = Color(0xFFB45309)
        )
    }

    CompositionLocalProvider(LocalExtendedColors provides extendedColors) {
        MyAppTheme(darkTheme = darkTheme, content = content)
    }
}
```

`staticCompositionLocalOf`는 테마처럼 자주 바뀌지 않는 값을 전파할 때 적합합니다. 하위 Composable에서는 `LocalExtendedColors.current.success`로 현재 모드에 맞는 색상을 깔끔하게 꺼내 쓸 수 있습니다.

---

## 요약

- `MaterialTheme`은 `colorScheme`, `typography`, `shapes` 세 요소를 Composition 트리에 공급합니다.
- 색상을 직접 하드코딩하지 말고 `primary` / `onPrimary`, `surface` / `onSurface` 같은 **역할(Role) 토큰**을 사용해야 다크 모드가 자연스럽게 동작합니다.
- Android 12 이상에서는 `dynamicLightColorScheme` / `dynamicDarkColorScheme`으로 동적 컬러를 지원할 수 있습니다.
- `ThemeMode`(`SYSTEM` / `LIGHT` / `DARK`)를 두면 사용자가 직접 다크 모드를 제어하는 설정 화면을 쉽게 구현할 수 있습니다.
- 글꼴 크기는 항상 `sp`를 사용하고, `LightDarkPreviews` 멀티 프리뷰와 `staticCompositionLocalOf` 확장 토큰을 활용하면 실무 디자인 시스템 유지보수가 훨씬 수월해집니다.

---

## 연습문제

1. 자신의 앱 콘셉트에 맞는 `LightColorScheme`과 `DarkColorScheme`을 정의하고, `MyAppTheme`에 연결해 보세요.
2. `ThemeMode`(`SYSTEM`, `LIGHT`, `DARK`)를 선택할 수 있는 라디오 버튼 또는 세그먼트 버튼 설정 화면을 만들어 실시간 테마 전환을 확인해 보세요.
3. `Surface` 내부의 `Text`에 `color`를 지정하지 않았을 때와 `onSurfaceVariant`를 지정했을 때 다크 모드에서의 대비 차이를 프리뷰로 비교해 보세요.
4. `AppTypography`에 `displaySmall`과 `labelLarge` 스타일을 추가하고, 기존 `Text`에서 하드코딩된 `fontSize`를 모두 테마 스타일로 교체해 보세요.
5. `ExtendedColors`에 `info` 색상을 추가하고, 상태 배지(`Badge` 또는 `Surface`) Composable에서 라이트/다크 모드별 `info` 색상을 표시해 보세요.

---

📖 [◀ 이전: 13장. 제스처와 애니메이션](ch13-제스처와애니메이션.md) | [목차](00-목차.md) | [다음: 15장. ViewModel과 StateFlow 아키텍처 ▶](ch15-ViewModel과StateFlow.md)
