# 11장. Navigation Compose와 화면 전환

📖 [◀ 이전: 10장. LazyColumn, LazyRow와 LazyGrid](ch10-LazyColumn과LazyGrid.md) | [목차](00-목차.md) | [다음: 12장. 입력 폼, 다이얼로그와 스낵바 ▶](ch12-입력폼다이얼로그와스낵바.md)

---

실제 앱은 하나의 화면만으로 끝나지 않습니다. 목록 화면에서 항목을 누르면 상세 화면으로 이동하고, 하단 탭을 눌러 설정이나 검색 화면을 오가며, 시스템 뒤로 가기 버튼을 누르면 이전 화면으로 자연스럽게 돌아갑니다. Jetpack Compose에서는 **Navigation Compose** 라이브러리를 사용해 선언적인 방식으로 화면 전환과 백 스택(Back Stack), 인자 전달, 하단 내비게이션 바를 일관되게 관리합니다.

이 장에서는 최신 권장 방식인 **타입 안전(Type-safe) Navigation Compose**를 중심으로 `NavController`와 `NavHost`의 구조, 화면 간 인자 전달, 백 스택 제어(`popUpTo`, `launchSingleTop`), 하단 `NavigationBar` 연동, 그리고 중첩 내비게이션 그래프와 전환 애니메이션까지 다룹니다.

---

## 11.1 Navigation Compose의 핵심 3요소

Navigation Compose는 크게 세 가지 개념으로 이루어집니다.

1. **Route (목적지 식별자)**: 어떤 화면으로 이동할지 나타내는 고유한 경로입니다.
2. **`NavHost`**: 현재 목적지에 맞는 Composable 화면을 표시하는 컨테이너입니다.
3. **`NavController`**: 화면 이동(`navigate`), 뒤로 가기(`popBackStack`), 백 스택 상태를 관리하는 컨트롤러입니다.

### Gradle 의존성 설정

타입 안전 Navigation을 사용하려면 `navigation-compose` 2.8.0 이상과 `kotlinx-serialization` 플러그인을 추가합니다.

```kotlin
// build.gradle.kts (Module :app)
plugins {
    id("org.jetbrains.kotlin.plugin.serialization") version "2.0.21"
}

dependencies {
    implementation("androidx.navigation:navigation-compose:2.8.5")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
}
```

### 문자열 경로 vs 타입 안전 경로

예전에는 `"detail/{memoId}"` 같은 문자열 경로를 직접 조합하고 파싱했습니다. 하지만 오타가 나거나 인자 타입이 어긋나도 **컴파일 시점에 잡히지 않고 런타임에 크래시**가 난다는 단점이 있었습니다. 타입 안전 Navigation에서는 `@Serializable` `data object`와 `data class`를 사용해 컴파일 타임에 안전성을 보장받습니다.

| 구분 | 문자열 경로(기존) | 타입 안전 경로(권장) |
|---|---|---|
| 정의 방식 | `"detail/{memoId}"` 문자열 | `@Serializable data class Detail(val memoId: Long)` |
| 인자 타입 검사 | 런타임(실행 중 에러 가능) | 컴파일 타임(즉시 오류 발견) |
| 오타/리팩터링 안전성 | 취약함 | IDE 이름 변경·검색 완벽 지원 |
| 인자 추출 | `backStackEntry.arguments?.getLong(...)` | `backStackEntry.toRoute<Detail>()` |

---

## 11.2 Route 정의와 `NavHost` 기본 구성

간단한 메모 앱을 예로 들어 **홈(목록)**, **상세**, **설정** 세 화면을 연결해 보겠습니다.

```kotlin
import kotlinx.serialization.Serializable

// 인자가 없는 화면은 data object
@Serializable
data object HomeRoute

@Serializable
data object SettingsRoute

// 인자가 필요한 화면은 data class
@Serializable
data class MemoDetailRoute(
    val memoId: Long,
    val fromSearch: Boolean = false
)
```

이제 `rememberNavController()`로 컨트롤러를 만들고 `NavHost` 안에 각 목적지를 등록합니다.

```kotlin
@Composable
fun MemoAppNavHost(
    navController: NavHostController = rememberNavController(),
    modifier: Modifier = Modifier
) {
    NavHost(
        navController = navController,
        startDestination = HomeRoute,
        modifier = modifier
    ) {
        composable<HomeRoute> {
            HomeScreen(
                onMemoClick = { memoId ->
                    navController.navigate(MemoDetailRoute(memoId = memoId))
                },
                onSettingsClick = {
                    navController.navigate(SettingsRoute)
                }
            )
        }

        composable<MemoDetailRoute> { backStackEntry ->
            // 타입 안전하게 인자 추출
            val route = backStackEntry.toRoute<MemoDetailRoute>()
            MemoDetailScreen(
                memoId = route.memoId,
                fromSearch = route.fromSearch,
                onBackClick = { navController.popBackStack() }
            )
        }

        composable<SettingsRoute> {
            SettingsScreen(
                onBackClick = { navController.navigateUp() }
            )
        }
    }
}
```

### 주의: 전체 객체를 Route로 넘기지 마세요

`MemoDetailRoute`에 `Memo` 객체 전체(긴 본문, 이미지 URL, 작성자 정보 등)를 넣는 것은 권장하지 않습니다. Route는 Android 시스템 프로세스 종료 시 복원할 수 있도록 **가볍고 직렬화하기 쉬운 최소한의 ID(`memoId: Long`)**만 담고, 실제 데이터는 목적지 화면이나 `ViewModel`에서 ID로 조회하는 것이 **단일 진실 공급원(Single Source of Truth)** 원칙에도 맞습니다.

### `NavController`를 하위 화면에 직접 넘기지 마세요

`HomeScreen(navController: NavController)`처럼 컨트롤러를 직접 전달하면 화면이 Navigation 라이브러리에 강하게 결합됩니다. 대신 앞의 예제처럼 **`onMemoClick: (Long) -> Unit`**, **`onBackClick: () -> Unit`** 같은 이벤트 콜백으로 호이스팅하면:
- `@Preview`를 훨씬 쉽게 작성할 수 있습니다.
- UI 테스트에서 가짜 콜백만 넘겨 검증할 수 있습니다.
- 태블릿 2단 분할 화면 등 다른 레이아웃에서 화면을 재사용할 수 있습니다.

---

## 11.3 백 스택(Back Stack) 제어: `launchSingleTop`, `popUpTo`

단순히 `navigate()`만 호출하면 이동할 때마다 백 스택에 화면이 계속 쌓입니다. 상황에 맞는 `NavOptions` 옵션을 반드시 이해해야 합니다.

### 1. 중복 실행 방지: `launchSingleTop = true`

사용자가 버튼을 빠르게 두 번 누르면 같은 상세 화면이 백 스택에 두 장 쌓일 수 있습니다. `launchSingleTop = true`를 설정하면 스택 맨 위가 이미 같은 목적지일 때 새 인스턴스를 쌓지 않고 재사용합니다.

```kotlin
navController.navigate(SettingsRoute) {
    launchSingleTop = true
}
```

### 2. 이전 화면 제거: `popUpTo`와 `inclusive`

로그인 화면에서 로그인을 성공해 홈 화면으로 이동한 뒤, 사용자가 뒤로 가기를 눌렀을 때 다시 로그인 화면으로 돌아가면 어색합니다. 이때는 `popUpTo<LoginRoute> { inclusive = true }`를 사용해 로그인 화면 자체를 스택에서 제거합니다.

```kotlin
// 로그인 성공 후 홈으로 이동하며 로그인 화면을 백 스택에서 제거
navController.navigate(HomeRoute) {
    popUpTo<LoginRoute> {
        inclusive = true
    }
    launchSingleTop = true
}
```

- `inclusive = false`(기본값): 지정한 목적지 **위**의 화면들만 제거하고, 지정한 목적지 자체는 남깁니다.
- `inclusive = true`: 지정한 목적지**까지 포함해** 모두 제거합니다.

### 3. `popBackStack()`과 `navigateUp()`의 차이

- `popBackStack()`: 현재 앱의 백 스택에서 맨 위 화면을 꺼내고 이전 화면으로 돌아갑니다.
- `navigateUp()`: 일반 앱 내부 이동에서는 `popBackStack()`과 거의 같지만, 다른 앱에서 딥링크로 진입한 경우 **이전 앱(상위 계층)**으로 돌아가도록 처리할 수 있습니다. 보통 상단 앱 바(TopAppBar)의 뒤로 가기 버튼에는 `navigateUp()`을, 완료 후 되돌아가는 로직에는 `popBackStack()`을 많이 사용합니다.

---

## 11.4 하단 내비게이션 바(`NavigationBar`) 연동

탭이 있는 앱에서는 하단 `NavigationBar`의 탭을 눌러 최상위 화면을 전환합니다. 이때 다음 세 가지가 자연스럽게 동작해야 합니다.

1. 현재 어떤 탭이 선택되어 있는지 정확히 표시한다.
2. 탭을 여러 번 오가도 백 스택이 무한히 쌓이지 않는다.
3. 다른 탭에 갔다가 돌아와도 **스크롤 위치 같은 이전 상태가 유지**된다.

```kotlin
import androidx.navigation.NavDestination.Companion.hasRoute
import androidx.navigation.NavDestination.Companion.hierarchy
import androidx.navigation.NavGraph.Companion.findStartDestination
import androidx.navigation.compose.currentBackStackEntryAsState

data class TopLevelTab<T : Any>(
    val route: T,
    val label: String,
    val icon: ImageVector
)

val topLevelTabs = listOf(
    TopLevelTab(HomeRoute, "홈", Icons.Default.Home),
    TopLevelTab(SearchRoute, "검색", Icons.Default.Search),
    TopLevelTab(SettingsRoute, "설정", Icons.Default.Settings)
)

@Composable
fun MainScaffoldWithBottomBar() {
    val navController = rememberNavController()
    val backStackEntry by navController.currentBackStackEntryAsState()
    val currentDestination = backStackEntry?.destination

    Scaffold(
        bottomBar = {
            NavigationBar {
                topLevelTabs.forEach { tab ->
                    val selected = currentDestination?.hierarchy?.any {
                        it.hasRoute(tab.route::class)
                    } == true

                    NavigationBarItem(
                        selected = selected,
                        onClick = {
                            navController.navigate(tab.route) {
                                // 시작 목적지까지 스택을 정리하고 상태 저장
                                popUpTo(navController.graph.findStartDestination().id) {
                                    saveState = true
                                }
                                // 같은 탭을 다시 눌러도 중복 생성 방지
                                launchSingleTop = true
                                // 이전에 떠났던 탭의 상태(스크롤 등) 복원
                                restoreState = true
                            }
                        },
                        icon = { Icon(tab.icon, contentDescription = tab.label) },
                        label = { Text(tab.label) }
                    )
                }
            }
        }
    ) { innerPadding ->
        NavHost(
            navController = navController,
            startDestination = HomeRoute,
            modifier = Modifier.padding(innerPadding)
        ) {
            composable<HomeRoute> { HomeScreen(/* ... */) }
            composable<SearchRoute> { SearchScreen(/* ... */) }
            composable<SettingsRoute> { SettingsScreen(/* ... */) }
        }
    }
}
```

`popUpTo(findStartDestination().id) { saveState = true }`, `launchSingleTop = true`, `restoreState = true` 세 옵션의 조합은 Android 공식 문서가 권장하는 하단 탭 내비게이션의 표준 패턴입니다.

---

## 11.5 중첩 내비게이션 그래프(Nested Graph)

앱이 커지면 화면이 수십 개로 늘어납니다. 이때 인증 흐름(로그인, 회원가입, 비밀번호 찾기)이나 결제 흐름처럼 하나의 논리적 묶음을 `navigation<GraphRoute>`로 분리하면 코드가 깔끔해지고, 해당 흐름 전체를 한 번에 `popUpTo`로 정리할 수 있습니다.

```kotlin
@Serializable
data object AuthGraph

@Serializable
data object LoginRoute

@Serializable
data object SignUpRoute

NavHost(
    navController = navController,
    startDestination = AuthGraph
) {
    navigation<AuthGraph>(startDestination = LoginRoute) {
        composable<LoginRoute> {
            LoginScreen(
                onSignUpClick = { navController.navigate(SignUpRoute) },
                onLoginSuccess = {
                    navController.navigate(HomeRoute) {
                        // 인증 그래프 전체를 스택에서 한 번에 제거
                        popUpTo<AuthGraph> { inclusive = true }
                    }
                }
            )
        }

        composable<SignUpRoute> {
            SignUpScreen(onBackClick = { navController.popBackStack() })
        }
    }

    composable<HomeRoute> {
        HomeScreen(/* ... */)
    }
}
```

---

## 11.6 화면 전환 애니메이션

`NavHost` 또는 개별 `composable<Route>`에 `enterTransition`, `exitTransition`, `popEnterTransition`, `popExitTransition`을 지정하면 화면이 부드럽게 밀리거나 페이드되며 전환됩니다.

```kotlin
NavHost(
    navController = navController,
    startDestination = HomeRoute,
    enterTransition = {
        slideInHorizontally(initialOffsetX = { it }) + fadeIn()
    },
    exitTransition = {
        slideOutHorizontally(targetOffsetX = { -it / 3 }) + fadeOut()
    },
    popEnterTransition = {
        slideInHorizontally(initialOffsetX = { -it / 3 }) + fadeIn()
    },
    popExitTransition = {
        slideOutHorizontally(targetOffsetX = { it }) + fadeOut()
    }
) {
    // ...
}
```

탭 전환처럼 가로 슬라이드가 어색한 화면에서는 해당 `composable<Route>`에만 `fadeIn()` / `fadeOut()`을 개별 지정해 자연스러운 UX를 만들 수 있습니다.

---

## 요약

- Navigation Compose는 **Route**, **`NavHost`**, **`NavController`** 세 요소로 화면 전환과 백 스택을 선언적으로 관리합니다.
- 최신 프로젝트에서는 `@Serializable` `data object`/`data class` 기반의 **타입 안전 Navigation**을 사용해 컴파일 타임에 경로와 인자 타입을 검증하세요.
- Route에는 무거운 도메인 객체 전체가 아니라 **ID 같은 최소 식별자**만 전달하고, 실제 데이터는 목적지 화면/`ViewModel`에서 조회합니다.
- 하위 화면에는 `NavController`를 직접 넘기지 말고 **콜백 람다로 호이스팅**해야 테스트와 재사용이 쉽습니다.
- `launchSingleTop`, `popUpTo`, `inclusive`를 이용해 중복 화면과 로그인 화면 복귀 같은 백 스택 버그를 방지합니다.
- 하단 `NavigationBar`에서는 `saveState = true`, `launchSingleTop = true`, `restoreState = true` 조합으로 탭별 상태를 유지합니다.
- 중첩 그래프(`navigation<AuthGraph>`)는 관련 화면 흐름을 구조화하고 일괄 팝(pop)하는 데 유용합니다.

## 연습문제

1. **기본 2화면 이동**: `@Serializable` `HomeRoute`와 `DetailRoute(val itemId: Int)`를 정의하고, 목록 항목을 탭하면 상세 화면으로 이동해 전달받은 `itemId`를 표시하는 앱을 만들어 보세요.
2. **로그인 후 백 스택 정리**: `LoginRoute` → `HomeRoute` 이동 시 `popUpTo<LoginRoute> { inclusive = true }`를 적용하고, 시스템 뒤로 가기 버튼을 눌렀을 때 로그인 화면으로 돌아오지 않고 앱이 종료되는지 확인하세요.
3. **하단 3탭 내비게이션**: 홈, 검색, 설정 3개 탭이 있는 `NavigationBar`를 구현하고, 각 탭에 `LazyColumn`을 둔 뒤 스크롤한 상태로 다른 탭을 다녀와도 스크롤 위치가 유지되는지 검증하세요.
4. **중첩 그래프 설계**: `AuthGraph`(로그인·회원가입)와 `MainGraph`(홈·프로필)로 구성된 중첩 내비게이션 그래프를 작성하고, 콜백 호이스팅 원칙에 맞춰 화면 Composable이 `NavController`를 전혀 참조하지 않도록 분리해 보세요.
5. **전환 애니메이션 비교**: `NavHost` 기본 전환(페이드)과 가로 슬라이드 전환(`slideInHorizontally` / `slideOutHorizontally`)을 적용해 보고, 상세 화면 진입·뒤로 가기 시 방향이 자연스럽게 반전되도록 구현하세요.

---

📖 [◀ 이전: 10장. LazyColumn, LazyRow와 LazyGrid](ch10-LazyColumn과LazyGrid.md) | [목차](00-목차.md) | [다음: 12장. 입력 폼, 다이얼로그와 스낵바 ▶](ch12-입력폼다이얼로그와스낵바.md)
