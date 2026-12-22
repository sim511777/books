# 부록

📖 [◀ 이전: 18장. 실전 프로젝트: Material 3 할 일 관리 앱](ch18-실전프로젝트할일앱.md) | [목차](00-목차.md)

---

이 부록에서는 Jetpack Compose로 Android 앱을 개발할 때 자주 찾아보게 되는 핵심 문법과 패턴을 한눈에 정리합니다. **Compose 치트시트**, **XML View ↔ Compose 비교표**, **주요 Modifier 요약**, 그리고 **공식 참고 자료**를 수록했습니다.

## A. Compose 핵심 치트시트

### A.1 상태 관리와 파생 상태

```kotlin
// 리컴포지션 간 값 유지
var count by remember { mutableIntStateOf(0) }

// 화면 회전·프로세스 재생성 간 값 유지 (Parcelable / 기본형)
var query by rememberSaveable { mutableStateOf("") }

// 특정 키가 바뀔 때만 재계산
val formatted = remember(count) { "총 ${count}건" }

// 자주 변하는 상태에서 드물게 바뀌는 값 파생
val showTopButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 2 }
}

// ViewModel의 StateFlow를 생명주기에 안전하게 구독
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

### A.2 부수 효과(Side-effect) API

| API | 실행 시점 | 대표 사용처 |
| --- | --- | --- |
| `LaunchedEffect(key)` | 최초 컴포지션 및 `key` 변경 시 코루틴 실행 | 스낵바 표시, 초기 데이터 요청, `Flow` 수집 |
| `DisposableEffect(key)` | 진입 시 실행, 이탈/키 변경 시 `onDispose` 실행 | 리스너·콜백·브로드캐스트 등록 및 해제 |
| `SideEffect` | 리컴포지션이 성공적으로 끝날 때마다 실행 | Compose 상태를 비-Compose 객체에 동기화 |
| `rememberCoroutineScope()` | Composable 생명주기에 묶인 코루틴 스코프 반환 | 버튼 클릭 등 이벤트 콜백에서 `suspend` 함수 호출 |
| `rememberUpdatedState(value)` | 장시간 코루틴이 항상 최신 람다/값 참조 | 타이머·스플래시 화면 콜백 |

### A.3 기본 레이아웃과 Material 3 골격

```kotlin
Scaffold(
    topBar = { TopAppBar(title = { Text("제목") }) },
    floatingActionButton = {
        FloatingActionButton(onClick = { /* 추가 */ }) {
            Icon(Icons.Default.Add, contentDescription = "추가")
        }
    },
    snackbarHost = { SnackbarHost(snackbarHostState) }
) { innerPadding ->
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(innerPadding)
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text("본문", style = MaterialTheme.typography.bodyLarge)
        Button(onClick = { /* 동작 */ }) {
            Text("확인")
        }
    }
}
```

### A.4 LazyColumn 기본 패턴

```kotlin
LazyColumn(
    contentPadding = PaddingValues(16.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    item(key = "header") {
        Text("목록 헤더", style = MaterialTheme.typography.titleMedium)
    }
    items(
        items = items,
        key = { it.id },
        contentType = { it.type }
    ) { item ->
        ItemRow(item = item)
    }
}
```

### A.5 Navigation Compose 기본 패턴

```kotlin
val navController = rememberNavController()

NavHost(navController = navController, startDestination = "home") {
    composable("home") {
        HomeScreen(onOpenDetail = { id -> navController.navigate("detail/$id") })
    }
    composable(
        route = "detail/{id}",
        arguments = listOf(navArgument("id") { type = NavType.IntType })
    ) { backStackEntry ->
        val id = backStackEntry.arguments?.getInt("id") ?: return@composable
        DetailScreen(id = id, onBack = { navController.popBackStack() })
    }
}
```

### A.6 UI 테스트 핵심 패턴

```kotlin
@get:Rule
val composeTestRule = createComposeRule()

@Test
fun verifyClick() {
    composeTestRule.setContent { MyScreen() }
    composeTestRule.onNodeWithText("저장").performClick()
    composeTestRule.onNodeWithText("저장 완료").assertIsDisplayed()
}
```

## B. XML View ↔ Jetpack Compose 비교

기존 Android View 시스템에서 Jetpack Compose로 넘어올 때 자주 대응되는 컴포넌트와 개념을 정리했습니다.

### B.1 레이아웃과 위젯

| XML View | Jetpack Compose | 비고 |
| --- | --- | --- |
| `LinearLayout (vertical)` | `Column` | 세로 배치 |
| `LinearLayout (horizontal)` | `Row` | 가로 배치 |
| `FrameLayout` | `Box` | 겹쳐 배치 |
| `ConstraintLayout` | `Column`/`Row`/`Box` 조합 (필요 시 `ConstraintLayout`) | Compose는 중첩 비용이 낮음 |
| `ScrollView` | `Column(Modifier.verticalScroll(rememberScrollState()))` | 소량 콘텐츠 스크롤 |
| `HorizontalScrollView` | `Row(Modifier.horizontalScroll(rememberScrollState()))` | 소량 가로 스크롤 |
| `RecyclerView` | `LazyColumn` / `LazyRow` / `LazyVerticalGrid` | `Adapter`/`ViewHolder` 불필요 |
| `TextView` | `Text` | `MaterialTheme.typography` 연동 |
| `EditText` | `OutlinedTextField` / `TextField` | 상태 호이스팅 필수 |
| `ImageView` | `Image` / Coil `AsyncImage` | 리소스/원격 이미지 |
| `Button` / `MaterialButton` | `Button` / `OutlinedButton` / `TextButton` | Material 3 기본 스타일 |
| `CheckBox` / `Switch` | `Checkbox` / `Switch` | `checked`, `onCheckedChange` |
| `ProgressBar` | `CircularProgressIndicator` / `LinearProgressIndicator` | 로딩 표시 |
| `AlertDialog` | `AlertDialog` | 상태 변수로 표시 여부 제어 |
| `Toast` / `Snackbar` | `SnackbarHost` + `snackbarHostState.showSnackbar()` | `Scaffold` 연동 |
| `Fragment` | `@Composable` 화면 + Navigation Compose | 단일 `Activity` 권장 |

### B.2 속성과 스타일링 개념

| XML View 방식 | Jetpack Compose 방식 |
| --- | --- |
| `android:layout_width="match_parent"` | `Modifier.fillMaxWidth()` |
| `android:layout_height="wrap_content"` | 기본 동작 (별도 지정 불필요) |
| `android:padding="16dp"` | `Modifier.padding(16.dp)` |
| `android:layout_margin="16dp"` | `padding()` 순서로 조절하거나 `Spacer` 사용 |
| `android:layout_weight="1"` | `Modifier.weight(1f)` (`Column`/`Row` 스코프) |
| `android:visibility="gone"` | `if (isVisible) { ... }` 조건부 컴포지션 |
| `android:background="..."` | `Modifier.background(...)` |
| `android:clickable="true"` | `Modifier.clickable { ... }` |
| `findViewById` / ViewBinding | 불필요 (함수 매개변수로 상태 직접 전달) |
| `styles.xml` / `themes.xml` | Kotlin 코드 기반 `MaterialTheme` |

> **참고**: Compose에는 별도의 `margin` Modifier가 없습니다. `background()`나 `border()` **이전에** `padding()`을 호출하면 바깥 여백(margin)처럼 동작하고, **이후에** 호출하면 안쪽 여백(padding)처럼 동작합니다.

## C. 주요 Modifier 요약

`Modifier`는 체이닝 순서가 곧 실행·레이아웃 순서입니다. 아래 표를 참고해 용도별로 조합하세요.

### C.1 크기와 여백

| Modifier | 설명 |
| --- | --- |
| `fillMaxSize()`, `fillMaxWidth()`, `fillMaxHeight()` | 부모가 허용하는 최대 크기(또는 비율 `fraction`) 채우기 |
| `size(48.dp)`, `width(120.dp)`, `height(56.dp)` | 고정 크기 지정 |
| `sizeIn(minWidth, minHeight, maxWidth, maxHeight)` | 최소/최대 크기 범위 제약 |
| `wrapContentSize()` | 콘텐츠 크기에 맞게 감싸고 정렬 옵션 지정 |
| `aspectRatio(16f / 9f)` | 가로·세로 비율 고정 |
| `padding(16.dp)` / `padding(horizontal = ..., vertical = ...)` | 상하좌우 여백 적용 |
| `weight(1f)` | `Row`/`Column` 내부에서 남은 공간 비율 배분 |
| `imePadding()`, `navigationBarsPadding()`, `statusBarsPadding()` | 키보드·시스템 바 인셋 여백 처리 |

### C.2 배경, 테두리, 모양

| Modifier | 설명 |
| --- | --- |
| `background(color, shape)` | 배경색 및 모양 채우기 |
| `border(width, color, shape)` | 테두리 그리기 |
| `clip(RoundedCornerShape(12.dp))` | 자식 콘텐츠와 리플을 지정한 모양으로 자르기 |
| `shadow(elevation, shape)` | 그림자 효과 부여 |
| `alpha(0.5f)` | 투명도 조절 (애니메이션에는 `graphicsLayer { alpha = ... }` 권장) |

### C.3 상호작용, 스크롤, 테스트

| Modifier | 설명 |
| --- | --- |
| `clickable { ... }` | 클릭 이벤트 및 리플 효과 추가 |
| `combinedClickable(onClick = ..., onLongClick = ...)` | 클릭·롱클릭 처리 |
| `pointerInput(key) { ... }` | 드래그·탭·핀치 등 저수준 제스처 감지 |
| `verticalScroll(state)` / `horizontalScroll(state)` | 일반 레이아웃 스크롤 활성화 |
| `animateContentSize()` | 자식 크기 변경 시 자동 애니메이션 |
| `offset { IntOffset(x, y) }` | Layout 단계에서 위치 이동 (성능 최적화) |
| `graphicsLayer { ... }` | Drawing 단계에서 확대·회전·투명도 조절 |
| `semantics { ... }` | 접근성 정보 커스터마이징 |
| `testTag("tag_name")` | UI 테스트에서 노드를 식별하기 위한 태그 지정 |

### C.4 Modifier 순서 주의 예시

```kotlin
// 올바른 예: 바깥 여백(16dp) -> 둥글게 자르기 -> 배경 -> 클릭 -> 안쪽 여백(12dp)
Box(
    modifier = Modifier
        .padding(16.dp)
        .clip(RoundedCornerShape(12.dp))
        .background(MaterialTheme.colorScheme.primaryContainer)
        .clickable { /* 클릭 리플이 둥근 모서리 안에 표시됨 */ }
        .padding(12.dp)
) {
    Text("클릭 영역이 깔끔한 카드")
}
```

## D. 참고 자료

### D.1 공식 문서 및 가이드

- **Android Developers — Jetpack Compose**: https://developer.android.com/compose
- **Compose 상태 관리 가이드**: https://developer.android.com/develop/ui/compose/state
- **Compose 성능 모범 사례**: https://developer.android.com/develop/ui/compose/performance
- **Compose 테스트 가이드**: https://developer.android.com/develop/ui/compose/testing
- **Material Design 3**: https://m3.material.io/

### D.2 라이브러리 공식 문서

- **Navigation Compose**: https://developer.android.com/develop/ui/compose/navigation
- **Room Persistence Library**: https://developer.android.com/training/data-storage/room
- **Retrofit**: https://square.github.io/retrofit/
- **Coil (Compose 이미지 로딩)**: https://coil-kt.github.io/coil/compose/
- **Kotlin Coroutines & Flow**: https://kotlinlang.org/docs/coroutines-overview.html

### D.3 함께 읽으면 좋은 이 저장소의 문서

- [Kotlin 기초부터 응용까지](../../Languages/Kotlin/Kotlin기초/00-목차.md) — 람다, 후행 람다, null 안전성, 코루틴, `Flow` 기초를 복습할 때 참고하세요.
- [목차로 돌아가기](00-목차.md) — 이 책의 전체 장 구성과 핵심 다이어그램 목록을 확인할 수 있습니다.

## 요약

- Compose 상태 API(`remember`, `rememberSaveable`, `derivedStateOf`, `collectAsStateWithLifecycle`)와 부수 효과 API(`LaunchedEffect`, `DisposableEffect`)의 역할을 구분해 사용합니다.
- XML View의 `RecyclerView`, `LinearLayout`, `FrameLayout`, `Fragment`는 각각 `LazyColumn`, `Column`/`Row`, `Box`, `@Composable` 화면으로 대응됩니다.
- `Modifier`는 체이닝 순서에 따라 여백(`margin`/`padding` 효과), 클릭 영역, 클리핑 모양이 달라지므로 의도한 순서대로 작성합니다.
- 최신 API와 변경 사항은 Android Developers 공식 Compose 문서와 Material 3 가이드를 수시로 확인합니다.

## 연습문제

1. 자주 쓰는 Compose 레이아웃(`Column`, `Row`, `Box`, `LazyColumn`) 중 하나를 골라 XML View 대응 컴포넌트와의 차이점 2가지를 정리해 보세요.
2. `Modifier.clickable`을 `Modifier.padding(16.dp)` 앞에 둔 경우와 뒤에 둔 경우, 실제 터치 영역이 어떻게 달라지는지 직접 확인해 보세요.
3. 이 책의 18장 할 일 관리 앱을 참고해, 부록의 치트시트 없이 `LaunchedEffect`와 `SnackbarHost` 기본 골격을 직접 작성해 보세요.
4. `derivedStateOf`와 `remember(key)`의 차이를 치트시트에 한 줄 요약으로 덧붙여 보세요.
5. Android Developers의 **Compose 성능 모범 사례** 문서에서 Strong Skipping Mode 또는 Baseline Profiles 항목을 찾아 팀/개인 프로젝트 적용 아이디어를 적어 보세요.

---

📖 [◀ 이전: 18장. 실전 프로젝트: Material 3 할 일 관리 앱](ch18-실전프로젝트할일앱.md) | [목차](00-목차.md)
