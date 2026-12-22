# 3장. @Composable 함수와 리컴포지션

📖 [◀ 이전: 2장. 개발 환경 설정(Android Studio)과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. Modifier 체이닝과 순서 규칙 ▶](ch04-Modifier체이닝과순서규칙.md)

---

Jetpack Compose의 모든 화면은 **`@Composable` 어노테이션이 붙은 Kotlin 함수**로 만듭니다. 겉보기에는 평범한 함수처럼 보이지만, Compose 컴파일러는 이 함수에 특별한 코드를 주입해 화면 트리를 만들고, 상태가 바뀔 때 필요한 부분만 골라 다시 실행(**리컴포지션, Recomposition**)할 수 있게 만듭니다.

이 장에서는 `@Composable` 함수의 본질과 명명 규칙, 반드시 지켜야 할 5가지 설계 원칙, 그리고 Compose가 한 프레임을 화면에 그리기까지의 **3단계 렌더링 파이프라인(Composition → Layout → Drawing)**을 살펴봅니다.

## 3.1 `@Composable` 함수란 무엇인가

`@Composable`은 Kotlin의 `suspend` 키워드와 닮은 점이 많습니다. `suspend` 함수는 코루틴 컨텍스트 안에서만 호출할 수 있는 것처럼, **`@Composable` 함수는 다른 `@Composable` 함수 안에서만 호출**할 수 있습니다. Compose 컴파일러가 컴파일 시점에 보이지 않는 `Composer` 매개변수를 함수에 자동으로 전달해 UI 트리(Composition)를 추적하기 때문입니다.

```kotlin
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun Greeting(name: String) {
    Text(text = "안녕하세요, ${name}님!")
}

// 컴파일 오류! @Composable 함수는 일반 함수 안에서 직접 호출할 수 없습니다.
fun normalFunction() {
    // Greeting("민수")  // @Composable invocations can only happen from the context of a @Composable function
}
```

### 값을 반환하는 대신 UI를 "방출(Emit)"합니다

대부분의 UI 컴포저블 함수는 반환 타입이 `Unit`입니다. `View` 객체를 만들어 반환하는 대신, 함수 내부에서 `Text`, `Row`, `Button` 같은 다른 컴포저블을 호출함으로써 현재 UI 트리에 노드를 **방출(Emit)**합니다.

### 명명 규칙 (Naming Conventions)

Compose 커뮤니티와 공식 가이드라인은 함수의 역할에 따라 대소문자 규칙을 엄격히 지킵니다.

| 구분 | 반환 타입 | 이름 규칙 | 예시 |
| --- | --- | --- | --- |
| UI를 방출하는 컴포저블 | `Unit` | **PascalCase** (명사/명사구) | `UserProfileCard()`, `LoginScreen()`, `PrimaryButton()` |
| 값을 계산/반환하는 컴포저블 | `Unit` 아님 | **camelCase** (일반 함수와 동일) | `rememberScrollState()`, `stringResource()`, `animateColorAsState()` |

```kotlin
// Good: UI를 그리는 함수는 PascalCase 명사형
@Composable
fun ProfileHeader(name: String) {
    Text(text = name)
}

// Bad: UI를 그리는데 camelCase 동사형 사용
@Composable
fun drawProfileHeader(name: String) {
    Text(text = name)
}
```

## 3.2 리컴포지션(Recomposition)의 원리

**리컴포지션**은 입력(매개변수)이나 관찰 중인 상태(`State`)가 변경되었을 때 Compose 런타임이 해당 `@Composable` 함수를 **다시 호출해 UI 트리를 최신 상태로 갱신하는 과정**입니다.

```kotlin
@Composable
fun ClickCounter(
    clicks: Int,
    onClick: () -> Unit,
) {
    Column {
        Text("정적인 제목입니다.") // clicks가 바뀌어도 건너뛸 수 있음
        Button(onClick = onClick) {
            Text("클릭 횟수: $clicks") // clicks를 읽으므로 다시 실행됨
        }
    }
}
```

위 코드에서 사용자가 버튼을 눌러 `clicks`가 `0`에서 `1`로 바뀌면 어떤 일이 일어날까요?

Compose는 화면 전체를 무작정 처음부터 다시 그리지 않습니다. 상태나 입력값이 바뀐 함수와 그 스코프만 정밀하게 골라 다시 실행하고, 값이 바뀌지 않은 부분은 **건너뜁니다(Skip)**. 이것을 **지능적 리컴포지션(Smart Recomposition)**이라고 합니다.

- `Text("정적인 제목입니다.")`는 `clicks`에 의존하지 않으므로 리컴포지션을 건너뜁니다.
- `Button` 내부의 `Text("클릭 횟수: $clicks")`는 `clicks`를 읽고 있으므로 새 값 `"클릭 횟수: 1"`로 갱신됩니다.

### 위치 기반 메모이제이션과 `key()`

Compose는 리컴포지션 시점에 UI 트리의 각 노드가 "이전과 같은 노드인지"를 **코드의 호출 위치(Call Site)**로 구분합니다. 그런데 리스트의 맨 앞이나 중간에 새 항목이 추가되면, 기존 항목들의 호출 순서가 밀리면서 Compose가 불필요하게 모든 항목을 다시 구성하거나 상태가 뒤섞일 수 있습니다.

이럴 때 **`key` 컴포저블**로 고유 식별자를 알려주면, 순서가 바뀌어도 Compose가 각 항목의 정체성을 정확히 기억합니다.

```kotlin
data class Movie(val id: Long, val title: String)

@Composable
fun MovieList(movies: List<Movie>) {
    Column {
        for (movie in movies) {
            key(movie.id) {
                MovieRow(movie = movie)
            }
        }
    }
}
```

> **참고**: 10장에서 배울 `LazyColumn`에서는 `items(items = movies, key = { it.id })`처럼 `key` 매개변수를 기본으로 제공합니다.

## 3.3 `@Composable` 함수가 지켜야 할 5가지 핵심 원칙

리컴포지션이 언제, 얼마나 자주, 어떤 순서로 일어날지는 Compose 런타임이 최적화하며 결정합니다. 따라서 `@Composable` 함수를 작성할 때는 아래 5가지 특성을 반드시 전제로 삼아야 합니다.

### 1. 임의의 순서로 실행될 수 있습니다

코드에 `Header()`, `Content()`, `Footer()` 순서로 적혀 있더라도 Compose가 우선순위가 높은 UI를 먼저 실행할 수 있습니다. 따라서 앞선 컴포저블이 수정한 전역/외부 변수에 뒤의 컴포저블이 의존해서는 안 됩니다.

### 2. 병렬(동시)로 실행될 수 있습니다

Compose는 멀티 코어를 활용해 여러 `@Composable` 함수를 동시에 실행할 수 있습니다. 따라서 컴포저블 내부에서 공유 가변 변수(예: 클래스 프로퍼티나 전역 리스트)를 직접 수정하면 경쟁 상태(Race Condition) 버그가 발생합니다.

```kotlin
// Bad! 리컴포지션마다 외부 리스트가 오염되고, 병렬 실행 시 충돌 위험이 있습니다.
@Composable
fun ListWithBug(items: List<String>) {
    val counter = 0 // 로컬 변수는 괜찮지만, 외부 변수 수정은 위험
    Row {
        Column {
            for (item in items) {
                Text("Item: $item")
            }
        }
        // 예: externalList.add(item) 같은 코드 금지!
    }
}
```

### 3. 변경되지 않은 스코프는 건너뜁니다

입력값이 바뀌지 않은 컴포저블은 아예 호출되지 않을 수 있습니다. 따라서 "화면을 그릴 때마다 실행되니 여기서 로그를 찍거나 API 호출 카운트를 올리자" 같은 코드는 **부수 효과(Side Effect)**이며, 기대한 횟수만큼 실행되지 않습니다.

### 4. 매우 자주 실행될 수 있습니다

애니메이션이 진행되는 동안에는 컴포저블이 **초당 60~120번(매 프레임)** 호출될 수 있습니다. 따라서 `@Composable` 본문에서 파일 읽기, 네트워크 요청, 데이터베이스 쿼리, 무거운 정렬 같은 비용 큰 작업을 직접 수행하면 프레임 드랍(버벅임)이 발생합니다.

### 5. 낙관적(Optimistic)이며 취소될 수 있습니다

Compose는 상태가 바뀌면 일단 리컴포지션을 시작하지만, 도중에 상태가 또 바뀌면 이전 리컴포지션을 취소하고 새 상태로 다시 시작합니다. 따라서 실행 도중 취소되더라도 앱이 망가지지 않도록 `@Composable` 함수는 **멱등성(Idempotent)**을 유지하고 부수 효과 없이 순수하게 작성해야 합니다.

> **핵심 원칙**: 네트워크 호출, DB 저장, 분석 로그 전송, 토스트 메시지 띄우기처럼 UI 트리 외부에 영향을 주는 모든 작업(부수 효과)은 9장에서 배울 `LaunchedEffect`, `DisposableEffect`, `SideEffect` 또는 버튼의 `onClick` 콜백 안에서만 수행하세요.

```kotlin
// Good: 부수 효과(API 호출, 클릭 로그 등)는 이벤트 콜백에 둡니다.
@Composable
fun SubscribeButton(onSubscribe: () -> Unit) {
    Button(onClick = onSubscribe) {
        Text("구독하기")
    }
}

// Bad: 화면을 그릴 때마다 API를 호출하는 최악의 패턴
@Composable
fun BrokenScreen(repository: UserRepository) {
    // val user = repository.fetchUser()  // 리컴포지션마다 네트워크 요청 폭발!
}
```

## 3.4 Compose의 3단계 렌더링 파이프라인

Jetpack Compose가 상태를 실제 화면의 픽셀로 바꾸기까지는 매 프레임마다 정확히 **3단계**를 거칩니다.

![Compose 3단계 렌더링 파이프라인](images/ch03-compose-phases.svg)

각 단계는 명확한 단일 책임을 가집니다.

### 1단계: Composition (구성) — *무엇을 보여줄까?*

`@Composable` 함수들을 실행해 UI 계층 구조를 나타내는 **트리(Slot Table)**를 만듭니다. 조건문(`if`/`else`), 반복문, `Text`, `Button`, `Card` 등 화면에 어떤 노드가 존재해야 하는지 결정하는 단계입니다.

### 2단계: Layout (배치) — *어디에, 어떤 크기로 놓을까?*

트리의 각 노드를 순회하며 **측정(Measure)**과 **배치(Place)**를 수행합니다. 모든 노드는 단 한 번 측정(Single-pass measurement)되는 것이 원칙이라 매우 빠릅니다. 각 노드의 너비(`width`), 높이(`height`), 그리고 부모 기준의 좌표(`x`, `y`)가 결정됩니다.

### 3단계: Drawing (그리기) — *어떻게 픽셀로 칠할까?*

측정과 배치가 끝난 노드를 실제 `Canvas` 위에 픽셀로 렌더링합니다. 배경색, 테두리, 그림자, 이미지, 텍스트 글리프, 투명도(`alpha`) 등이 이 단계에서 그려집니다.

## 3.5 단계 건너뛰기(Phase Skipping)와 성능 최적화

Compose가 3단계로 나뉘어 있는 가장 큰 이유는 **특정 상태(`State`)를 어느 단계에서 읽느냐에 따라 앞 단계를 통째로 건너뛸 수 있기 때문**입니다.

예를 들어 사용자가 스크롤할 때마다 배너의 Y 좌표를 조금씩 이동하거나 투명도를 바꾼다고 가정해 봅시다.

### 나쁜 예: Composition 단계에서 자주 바뀌는 상태 읽기

```kotlin
@Composable
fun ParallaxBannerBad(scrollState: ScrollState) {
    Image(
        painter = painterResource(R.drawable.banner),
        contentDescription = null,
        // Composition 단계에서 scrollState.value를 읽음!
        // 스크롤할 때마다 Composition → Layout → Drawing 3단계가 모두 다시 실행됨
        modifier = Modifier.offset(y = (scrollState.value / 2).dp),
    )
}
```

### 좋은 예: 람다 Modifier로 Layout/Drawing 단계로 미루기

```kotlin
@Composable
fun ParallaxBannerGood(scrollState: ScrollState) {
    Image(
        painter = painterResource(R.drawable.banner),
        contentDescription = null,
        // Layout 단계에서만 scrollState.value를 읽음!
        // Composition 단계를 완전히 건너뛰고 Layout → Drawing만 실행됨
        modifier = Modifier.offset {
            IntOffset(x = 0, y = scrollState.value / 2)
        },
    )
}
```

더 나아가 투명도(`alpha`), 회전(`rotationZ`), 확대/축소(`scaleX`/`scaleY`), 단순 이동(`translationY`)처럼 레이아웃 크기나 주변 배치에 영향을 주지 않는 시각 효과는 **`Modifier.graphicsLayer { ... }`**를 사용하면 **Composition과 Layout을 모두 건너뛰고 Drawing 단계에서만** 처리됩니다.

```kotlin
@Composable
fun FadingBanner(alphaProvider: () -> Float) {
    Image(
        painter = painterResource(R.drawable.banner),
        contentDescription = null,
        modifier = Modifier.graphicsLayer {
            // Drawing 단계에서만 alpha 값을 읽으므로 가장 빠름!
            alpha = alphaProvider()
        },
    )
}
```

| 읽는 단계 | 대표 API 예시 | 상태 변경 시 재실행되는 단계 |
| --- | --- | --- |
| Composition | `if (show) Text(...)`, `Modifier.offset(y = ...)` | Composition → Layout → Drawing |
| Layout | `Modifier.offset { IntOffset(...) }`, 커스텀 `layout { }` | Layout → Drawing (Composition 건너뜀) |
| Drawing | `Modifier.graphicsLayer { alpha = ... }`, `Modifier.drawBehind { }` | Drawing만 실행 (Composition/Layout 건너뜀) |

> **참고**: 처음부터 모든 코드를 최적화할 필요는 없습니다. 하지만 애니메이션이나 스크롤 연동 UI가 버벅인다면, "자주 바뀌는 상태를 **람다 버전의 `Modifier`** 안으로 옮겨 앞 단계를 건너뛸 수 있는가?"를 가장 먼저 점검해 보세요.

## 3.6 Layout Inspector로 리컴포지션 확인하기

리컴포지션은 눈으로 보이지 않기 때문에 "정말 필요한 부분만 다시 실행되고 있는지" 궁금해지기 마련입니다. Android Studio의 **Layout Inspector**는 각 컴포저블이 **몇 번 리컴포지션되었는지(Recomposition Count)**와 **몇 번 건너뛰었는지(Skip Count)**를 실시간으로 보여줍니다.

1. 에뮬레이터나 실제 기기에 앱을 디버그 모드로 실행합니다.
2. Android Studio 하단/측면의 **Layout Inspector**를 열고 실행 중인 앱 프로세스를 선택합니다.
3. Component Tree 상단에서 **Show Recomposition Counts** 옵션을 켭니다.
4. 화면의 버튼을 누르거나 스크롤해 보면서, 변하지 않는 헤더나 아이콘의 카운트는 올라가지 않고 실제로 바뀐 `Text`나 카드만 카운트가 올라가는지 확인합니다.

```kotlin
@Composable
fun RecompositionDemo() {
    var count by remember { mutableIntStateOf(0) }

    Column(modifier = Modifier.padding(16.dp)) {
        // count를 읽지 않으므로 버튼을 눌러도 Skip Count만 올라감
        HeaderTitle(text = "리컴포지션 관찰 예제")
        Spacer(modifier = Modifier.height(12.dp))
        // count를 읽으므로 버튼을 누를 때마다 Recomposition Count가 올라감
        Text(
            text = "현재 값: $count",
            style = MaterialTheme.typography.headlineMedium,
        )
        Button(onClick = { count++ }) {
            Text("증가")
        }
    }
}

@Composable
private fun HeaderTitle(text: String) {
    Text(text = text, style = MaterialTheme.typography.titleMedium)
}
```

이처럼 상태(`count`)를 읽는 범위를 좁게 유지하면 불필요한 리컴포지션이 자연스럽게 줄어듭니다. 반대로 화면 최상단에서 모든 상태를 읽어 하위 컴포넌트에 통째로 넘기는 구조가 습관이 되면 성능 병목이 생기기 쉽습니다. 상태의 위치와 수명 관리는 7장과 8장에서 집중적으로 다룹니다.

## 요약

- `@Composable` 함수는 Compose 컴파일러가 UI 트리를 추적할 수 있도록 변환한 함수이며, 다른 `@Composable` 함수 안에서만 호출할 수 있습니다.
- UI를 방출(`Unit` 반환)하는 컴포저블은 **PascalCase**, 값을 반환하는 컴포저블은 **camelCase**로 명명합니다.
- **리컴포지션**은 입력이나 상태가 바뀐 스코프만 다시 실행해 UI를 갱신하는 과정이며, 변경되지 않은 스코프는 건너뜁니다. 리스트 항목의 정체성을 유지해야 할 때는 `key(...)`를 사용합니다.
- `@Composable` 함수는 임의 순서·병렬 실행·취소·잦은 실행을 전제로 하므로, 내부에 직접 **부수 효과(네트워크 호출, 외부 변수 수정 등)**를 두어서는 안 됩니다.
- Compose는 **Composition → Layout → Drawing**의 3단계 파이프라인으로 프레임을 렌더링하며, 자주 바뀌는 상태를 람다 `Modifier`(`offset { }`, `graphicsLayer { }`)에서 읽으면 앞 단계를 건너뛰어 훨씬 부드럽게 동작합니다.

## 연습문제

1. `@Composable` 함수를 일반 Kotlin 함수에서 호출하면 컴파일 오류가 발생하는 이유를 Compose 컴파일러의 동작과 연결해 설명해 보세요.
2. 다음 컴포저블 이름 중 명명 규칙에 어긋나는 것을 고르고 올바르게 수정해 보세요:
   - `fun userAvatar(imageUrl: String)` (UI를 그림)
   - `fun RememberTimerState(): TimerState` (상태 객체를 반환)
   - `fun CheckoutSummaryCard(totalPrice: Int)` (UI를 그림)
3. 아래 코드가 왜 잘못되었는지 "리컴포지션"과 "부수 효과" 관점에서 2가지 이상의 문제점을 지적하고, 올바른 방향으로 리팩터링할 아이디어를 적어 보세요.
   ```kotlin
   var totalRendered = 0

   @Composable
   fun PriceTag(price: Int) {
       totalRendered++
       Text(text = "${price}원 (누적 렌더링: $totalRendered)")
   }
   ```
4. `Modifier.offset(y = scrollY.dp)`와 `Modifier.offset { IntOffset(0, scrollY) }`의 차이를 **Compose 3단계 파이프라인** 관점에서 비교 설명해 보세요.
5. `Modifier.graphicsLayer { alpha = ... }`가 애니메이션에서 특히 유리한 이유는 무엇인가요? `Composition`, `Layout`, `Drawing` 세 단계 중 어떤 단계들이 생략되는지 적어 보세요.

---

📖 [◀ 이전: 2장. 개발 환경 설정(Android Studio)과 첫 앱](ch02-개발환경설정과첫앱.md) | [목차](00-목차.md) | [다음: 4장. Modifier 체이닝과 순서 규칙 ▶](ch04-Modifier체이닝과순서규칙.md)
