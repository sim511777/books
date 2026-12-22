# 4장. Modifier 체이닝과 순서 규칙

📖 [◀ 이전: 3장. @Composable 함수와 리컴포지션](ch03-Composable과리컴포지션.md) | [목차](00-목차.md) | [다음: 5장. 기본 레이아웃(Column, Row, Box) ▶](ch05-기본레이아웃.md)

---

기존 XML View 시스템에서는 `layout_width`, `padding`, `margin`, `background` 같은 속성을 태그 안에 적으면 **적는 순서와 상관없이** 항상 같은 결과가 나왔습니다. 하지만 Jetpack Compose의 **`Modifier`**는 다릅니다. Compose에서 `Modifier`는 메서드 체이닝을 통해 **바깥쪽에서 안쪽으로 한 겹씩 감싸는(Wrapping) 구조**로 동작하므로, **순서가 곧 결과**가 됩니다.

이 장에서는 `Modifier`의 개념과 자주 겪는 순서 함정들(`padding` vs `background`, `clickable` vs `padding`, `clip` vs `background`), 크기 제약 조건(Constraints)의 원리, 그리고 실무에서 꼭 지켜야 할 `modifier` 매개변수 설계 관례를 살펴봅니다.

## 4.1 `Modifier`란 무엇인가

`Modifier`는 컴포저블의 **크기, 여백, 배치, 배경, 테두리, 클릭/스크롤 같은 상호작용, 접근성 정보(Semantics)** 등을 꾸미거나 확장하는 불변(Immutable) 객체입니다.

```kotlin
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp

@Composable
fun NoticeBanner(onClick: () -> Unit) {
    Text(
        text = "새로운 업데이트가 준비되었습니다.",
        modifier = Modifier
            .fillMaxWidth()
            .background(Color(0xFFDBEAFE))
            .clickable(onClick = onClick)
            .padding(16.dp),
    )
}
```

각 메서드는 기존 `Modifier`에 새로운 요소를 연결(`then`)한 새 `Modifier`를 반환합니다. 체인은 **위에서 아래로(바깥쪽 → 안쪽)** 차례대로 적용됩니다.

## 4.2 순서가 만드는 결정적 차이 3가지

입문자가 Compose에서 가장 많이 헷갈리는 세 가지 순서 조합을 직접 비교해 봅시다.

### 1. `padding`과 `background` — Compose에는 `margin`이 따로 없습니다

XML에는 바깥 여백(`margin`)과 안쪽 여백(`padding`)이 따로 있었습니다. Compose에는 오직 **`padding()` 하나만 존재**하며, `background()`와의 순서로 바깥 여백과 안쪽 여백을 구분합니다.

```kotlin
// (A) background 먼저 → padding 나중: 배경 안쪽 여백 (XML의 padding 효과)
Text(
    text = "안쪽 여백",
    modifier = Modifier
        .background(Color(0xFFBFDBFE))
        .padding(16.dp),
)

// (B) padding 먼저 → background 나중: 배경 바깥 여백 (XML의 margin 효과)
Text(
    text = "바깥 여백",
    modifier = Modifier
        .padding(16.dp)
        .background(Color(0xFFBFDBFE)),
)
```

- **(A)의 결과**: 먼저 파란 배경을 전체에 칠하고, 그 안쪽으로 16dp 들어온 자리에 글자를 놓습니다. 글자 주변에 넉넉한 파란 배경이 보입니다.
- **(B)의 결과**: 먼저 바깥쪽으로 16dp 비워 두고, 남은 안쪽 영역에만 파란 배경을 칠해 글자와 배경이 딱 붙습니다.

둘을 모두 조합하면 `margin`과 `padding`을 동시에 표현할 수 있습니다.

```kotlin
Text(
    text = "바깥 16dp + 안쪽 12dp",
    modifier = Modifier
        .padding(16.dp)                 // 바깥 여백 (margin 역할)
        .background(Color(0xFFDCFCE7))  // 초록 배경
        .padding(12.dp),                // 안쪽 여백 (padding 역할)
)
```

### 2. `clickable`과 `padding` — 터치 영역과 리플 효과 범위

클릭 가능한 항목을 만들 때 `clickable`과 `padding`의 순서는 사용자 경험(UX)과 직결됩니다.

```kotlin
// (A) Good: 패딩 영역까지 모두 클릭 가능하고 리플(물결) 효과도 전체에 퍼집니다.
Text(
    text = "전체 영역 클릭",
    modifier = Modifier
        .fillMaxWidth()
        .clickable { /* 클릭 처리 */ }
        .padding(16.dp),
)

// (B) Bad: 글자 주변 16dp는 터치해도 반응하지 않습니다!
Text(
    text = "좁은 영역 클릭",
    modifier = Modifier
        .fillMaxWidth()
        .padding(16.dp)
        .clickable { /* 클릭 처리 */ },
)
```

Material 3 가이드라인은 버튼이나 목록 항목의 **최소 터치 영역을 `48.dp × 48.dp` 이상**으로 권장합니다. `padding`을 `clickable` 뒤에 두면 시각적 여백을 그대로 유지하면서도 손가락으로 누르기 편한 넓은 터치 영역을 확보할 수 있습니다.

### 3. `clip`과 `background` / `clickable` — 둥근 모서리와 리플 잘라내기

배경이나 리플 효과를 둥근 모서리로 만들고 싶다면 **`clip(shape)`을 `background`와 `clickable`보다 먼저** 호출해야 합니다.

```kotlin
// (A) Good: 먼저 둥글게 자른 뒤 배경과 리플을 적용 → 모서리가 깔끔하게 둥급니다.
Box(
    modifier = Modifier
        .clip(RoundedCornerShape(16.dp))
        .background(Color(0xFFE0E7FF))
        .clickable { /* 클릭 처리 */ }
        .padding(horizontal = 20.dp, vertical = 12.dp),
) {
    Text("둥근 버튼")
}

// (B) Bad: 네모난 배경을 이미 그린 뒤에 clip → 배경 모서리가 직각으로 튀어나옵니다.
Box(
    modifier = Modifier
        .background(Color(0xFFE0E7FF))
        .clip(RoundedCornerShape(16.dp))
        .padding(horizontal = 20.dp, vertical = 12.dp),
) {
    Text("네모난 배경이 남음")
}
```

> **팁**: 둥근 배경과 테두리를 한 번에 깔끔하게 주고 싶다면 `background(color, shape = RoundedCornerShape(16.dp))`나 `border(1.dp, color, shape = RoundedCornerShape(16.dp))`처럼 도형을 직접 전달할 수 있습니다. 다만 `clickable`의 **리플 효과까지 둥글게 자르려면** 반드시 `clickable` 앞에 `clip(shape)`을 두어야 합니다.

## 4.3 크기와 제약 조건(Constraints)의 규칙

Compose의 레이아웃 단계에서 부모는 자식에게 **최소/최대 너비와 높이 제약 조건(Constraints)**을 내려보냅니다. `size` 계열 Modifier도 체이닝 순서를 따릅니다.

```kotlin
Box(
    modifier = Modifier
        .size(120.dp)
        .background(Color(0xFFE2E8F0))
        .padding(10.dp)
        .size(60.dp) // 앞의 size(120.dp)와 padding(10.dp)이 이미 제약을 고정함!
        .background(Color(0xFF3B82F6)),
)
```

놀랍게도 위 코드에서 파란색 사각형의 크기는 `60.dp`가 아니라 **`100.dp × 100.dp`**가 됩니다! 왜 그럴까요?

1. 맨 앞의 `size(120.dp)`가 부모에게 "내 크기는 최소 120, 최대 120이다"라는 고정 제약을 만듭니다.
2. `padding(10.dp)`이 그 제약에서 상하좌우 10dp씩 빼서 `100.dp × 100.dp`의 고정 제약을 내려보냅니다.
3. 뒤에 있는 `size(60.dp)`는 이미 상위에서 내려온 `min=100, max=100` 제약을 **거역할 수 없기 때문에** `100.dp`로 결정됩니다.

### `requiredSize`로 제약 덮어쓰기

드물게 부모의 제약 조건과 상관없이 정확한 크기를 강제해야 할 때는 `requiredSize()`를 사용합니다.

```kotlin
Box(
    modifier = Modifier
        .size(100.dp)
        .background(Color(0xFFDBEAFE)),
    contentAlignment = Alignment.Center,
) {
    Box(
        modifier = Modifier
            .requiredSize(140.dp) // 부모(100dp)보다 크게 강제 지정
            .background(Color(0x66EF4444)),
    )
}
```

> **주의**: `requiredSize`는 부모 영역 밖으로 삐져나올 수 있으므로 꼭 필요한 경우(예: 특수 장식 요소, 오버플로우 효과)에만 사용하세요.

### 자주 쓰는 크기 Modifier 정리

| Modifier | 동작 |
| --- | --- |
| `fillMaxWidth(fraction = 1f)` | 부모가 허용하는 최대 너비를 채움 (`0.5f`면 절반) |
| `fillMaxHeight(fraction = 1f)` | 부모가 허용하는 최대 높이를 채움 |
| `fillMaxSize(fraction = 1f)` | 너비와 높이를 모두 최대로 채움 |
| `width(dp)` / `height(dp)` | 너비 또는 높이를 지정 (부모 제약 내) |
| `size(dp)` | 너비와 높이를 동시에 지정 |
| `widthIn(min, max)` / `heightIn(min, max)` | 최소·최대 크기 범위 지정 |
| `wrapContentSize(align)` | 콘텐츠 본연의 크기를 유지하도록 제약 완화 |
| `defaultMinSize(minWidth, minHeight)` | 다른 제약이 없을 때만 최소 크기 보장 (예: 버튼 48dp) |

## 4.4 핵심 `Modifier` 한눈에 보기

Compose의 `Modifier`는 매우 다양하지만, 실무 UI의 90%는 아래 분류 안의 메서드들로 만듭니다.

| 분류 | 주요 Modifier | 설명 |
| --- | --- | --- |
| **여백** | `padding(all)`, `padding(horizontal, vertical)`, `padding(start, top, end, bottom)` | 바깥/안쪽 여백 (`background` 순서에 따라 결정) |
| **배경/모양** | `background(color, shape)`, `border(width, color, shape)`, `clip(shape)` | 색상 채우기, 테두리, 영역 잘라내기 |
| **그림자/효과** | `shadow(elevation, shape)`, `alpha(f)`, `rotate(deg)`, `graphicsLayer { }` | 입체 그림자, 투명도, 회전, GPU 변환 |
| **상호작용** | `clickable { }`, `combinedClickable { }`, `selectable`, `draggable` | 클릭, 길게 누르기, 드래그 처리 |
| **스크롤** | `verticalScroll(state)`, `horizontalScroll(state)` | 일반 `Column`/`Row` 스크롤 가능하게 만들기 |
| **오프셋** | `offset(x, y)`, `offset { IntOffset(...) }` | 레이아웃 크기에 영향 없이 표시 위치만 이동 |
| **접근성** | `semantics { }`, `clearAndSetSemantics { }` | TalkBack 스크린 리더 및 UI 테스트 지원 |

### 스코프 전용 Modifier (Scope-Specific Modifiers)

일부 `Modifier`는 **특정 레이아웃 블록 안에서만** 호출할 수 있도록 Kotlin의 수신 객체 지정 람다(Scope)로 보호되어 있습니다. 이를 통해 "어디서나 쓸 수 있지만 실제로는 동작하지 않는" 잘못된 코드를 컴파일 시점에 막아줍니다.

- **`RowScope` (`Row { ... }` 내부)**: `Modifier.weight(1f)`, `Modifier.align(Alignment.CenterVertically)`, `Modifier.alignByBaseline()`
- **`ColumnScope` (`Column { ... }` 내부)**: `Modifier.weight(1f)`, `Modifier.align(Alignment.CenterHorizontally)`
- **`BoxScope` (`Box { ... }` 내부)**: `Modifier.align(Alignment.TopEnd)`, `Modifier.matchParentSize()`

이 스코프 전용 Modifier들은 다음 장(5장. 기본 레이아웃)에서 자세히 실습합니다.

## 4.5 `modifier` 매개변수 설계 관례 (Best Practice)

재사용 가능한 커스텀 `@Composable` 함수를 만들 때는 **외부에서 크기, 여백, 정렬을 자유롭게 지정할 수 있도록 `modifier: Modifier = Modifier` 매개변수를 열어두는 것**이 Compose의 공식 관례입니다.

반드시 지켜야 할 3가지 규칙이 있습니다.

1. **기본값을 `Modifier`로 지정**하고, **필수 매개변수 바로 뒤(첫 번째 선택 매개변수)**에 배치합니다.
2. 전달받은 `modifier`는 **함수 내부의 최상위(루트) 컴포저블에 딱 한 번만** 적용합니다.
3. 자식 컴포저블에는 전달받은 `modifier`를 재사용하지 말고, 새로운 **`Modifier`**에서 체이닝을 시작합니다.

```kotlin
// Good: 공식 권장 패턴
@Composable
fun ProfileCard(
    name: String,
    role: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier, // 첫 번째 선택 매개변수, 기본값 Modifier
) {
    Row(
        modifier = modifier // 루트 노드에 한 번만 적용!
            .fillMaxWidth()
            .clip(RoundedCornerShape(12.dp))
            .background(MaterialTheme.colorScheme.surfaceContainerLow)
            .clickable(onClick = onClick)
            .padding(16.dp),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Box(
            modifier = Modifier // 자식은 새 Modifier로 시작!
                .size(48.dp)
                .clip(CircleShape)
                .background(MaterialTheme.colorScheme.primaryContainer),
            contentAlignment = Alignment.Center,
        ) {
            Text(
                text = name.firstOrNull()?.toString().orEmpty(),
                style = MaterialTheme.typography.titleMedium,
                color = MaterialTheme.colorScheme.onPrimaryContainer,
            )
        }
        Spacer(modifier = Modifier.width(12.dp))
        Column {
            Text(
                text = name,
                style = MaterialTheme.typography.titleMedium,
            )
            Text(
                text = role,
                style = MaterialTheme.typography.bodyMedium,
                color = MaterialTheme.colorScheme.onSurfaceVariant,
            )
        }
    }
}
```

이렇게 설계하면 호출하는 쪽에서 아래처럼 카드 바깥 여백을 자유롭게 줄 수 있습니다.

```kotlin
ProfileCard(
    name = "김지민",
    role = "Android 개발자",
    onClick = { /* 상세 화면 이동 */ },
    modifier = Modifier.padding(horizontal = 16.dp, vertical = 8.dp),
)
```

만약 `ProfileCard` 내부에서 자식인 `Box`나 `Text`에까지 전달받은 `modifier`를 잘못 넘겼다면, 바깥 여백(`padding(horizontal = 16.dp, vertical = 8.dp)`)이 프로필 사진과 텍스트에도 중복으로 적용되어 화면이 완전히 망가졌을 것입니다.

## 4.6 실전 연습: 순서가 살아있는 알림 카드 만들기

지금까지 배운 모든 규칙(`margin`용 `padding`, `clip` → `background` → `border` → `clickable` → 내부 `padding`)을 한데 모은 완성 예제입니다.

```kotlin
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp

@Composable
fun HighlightAlertCard(
    title: String,
    body: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
) {
    val shape = RoundedCornerShape(16.dp)

    Column(
        modifier = modifier
            .fillMaxWidth()
            .padding(horizontal = 16.dp, vertical = 8.dp) // 1. 카드 바깥 여백 (margin)
            .clip(shape)                                   // 2. 둥근 모서리로 잘라내기
            .background(MaterialTheme.colorScheme.secondaryContainer) // 3. 배경 칠하기
            .border(                                       // 4. 같은 도형으로 테두리
                width = 1.dp,
                color = MaterialTheme.colorScheme.outlineVariant,
                shape = shape,
            )
            .clickable(onClick = onClick)                  // 5. 전체 카드 리플 & 클릭 영역
            .padding(20.dp),                               // 6. 카드 안쪽 여백 (padding)
    ) {
        Text(
            text = title,
            style = MaterialTheme.typography.titleMedium,
            color = MaterialTheme.colorScheme.onSecondaryContainer,
        )
        Spacer(modifier = Modifier.height(6.dp))
        Text(
            text = body,
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSecondaryContainer,
        )
    }
}

@Preview(showBackground = true)
@Composable
fun HighlightAlertCardPreview() {
    MaterialTheme {
        HighlightAlertCard(
            title = "Modifier 체이닝 완료",
            body = "바깥 여백, 둥근 클리핑, 배경, 테두리, 리플 영역, 내부 여백이 순서대로 적용되었습니다.",
            onClick = {},
        )
    }
}
```

위 체인의 1번부터 6번까지 순서가 얼마나 자연스럽게 읽히는지 느껴 보세요. 각 줄을 "카드 바깥을 16dp/8dp 띄우고 → 둥글게 자르고 → 배경을 칠하고 → 테두리를 두르고 → 클릭 가능하게 만든 뒤 → 안쪽을 20dp 띄운다"라고 한국어 문장처럼 그대로 읽을 수 있습니다.

## 요약

- **`Modifier`**는 불변 객체의 체이닝을 통해 컴포저블을 **바깥쪽에서 안쪽으로** 감싸며 꾸미므로, 호출 순서가 매우 중요합니다.
- `padding` → `background`는 바깥 여백(`margin`), `background` → `padding`은 안쪽 여백(`padding`)으로 동작합니다.
- 터치 영역과 리플 효과를 넉넉하게 확보하려면 `clickable`을 내부 `padding`보다 **앞에**, 모서리를 둥글게 자르려면 `clip(shape)`을 `background`·`clickable`보다 **앞에** 두세요.
- 상위 Modifier가 만든 고정 크기 제약은 하위 `size()`가 덮어쓸 수 없으며, 꼭 필요할 때만 `requiredSize()`를 사용합니다.
- 커스텀 컴포저블은 `modifier: Modifier = Modifier`를 첫 번째 선택 매개변수로 받아 **루트 노드에 딱 한 번만** 적용하고, 자식에는 항상 새 `Modifier`를 사용하세요.

## 연습문제

1. `Modifier.padding(16.dp).background(Color.Yellow)`와 `Modifier.background(Color.Yellow).padding(16.dp)`의 시각적 차이를 설명해 보세요.
2. 어떤 `Box` 버튼에서 사용자가 글자 바깥의 패딩 영역을 눌렀는데도 클릭 반응이 없고 리플 효과도 글자 주변에만 작게 나타났습니다. 원인이 무엇이며 어떻게 수정해야 할까요?
3. 다음 코드에서 안쪽 `Box`의 실제 렌더링 크기는 몇 dp가 될지 예측하고 그 이유를 제약 조건(Constraints) 관점에서 설명해 보세요.
   ```kotlin
   Box(
       modifier = Modifier
           .size(200.dp)
           .padding(20.dp)
           .size(80.dp)
           .background(Color.Green),
   )
   ```
4. 아래 컴포저블 함수에서 `modifier` 매개변수 설계 관례에 어긋난 부분을 2가지 이상 찾아 올바르게 수정해 보세요.
   ```kotlin
   @Composable
   fun TagChip(modifier: Modifier, label: String) {
       Box(modifier = modifier.background(Color.LightGray)) {
           Text(text = label, modifier = modifier.padding(8.dp))
       }
   }
   ```
5. `HighlightAlertCard` 코드를 참고해, 왼쪽에 `4.dp` 두께의 포인트 컬러 바가 있는 "경고 알림 배너" 컴포저블을 작성해 보세요. (힌트: `Row` + `Box(modifier = Modifier.width(4.dp)...)` 또는 `drawBehind` 활용)

---

📖 [◀ 이전: 3장. @Composable 함수와 리컴포지션](ch03-Composable과리컴포지션.md) | [목차](00-목차.md) | [다음: 5장. 기본 레이아웃(Column, Row, Box) ▶](ch05-기본레이아웃.md)
